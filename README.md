# Lore RAG · CodeBase 10M

Lore RAG lets coding agents search a local collection of **10 million records across eight domains**. Agents can look up a code example, read its source, or ask for short technical notes while working on a task.

**[Get the public E5 sample on Hugging Face](https://huggingface.co/datasets/0xluen/lore-codebase-embeddinggemma-300m/tree/main/e5)** · [File checksums](https://huggingface.co/datasets/0xluen/lore-codebase-embeddinggemma-300m/blob/51b74e783bcdddcae0c3e69511600b33a9e9870e/e5/manifest.json) · [Sources and licenses](https://huggingface.co/datasets/0xluen/lore-codebase-embeddinggemma-300m/blob/51b74e783bcdddcae0c3e69511600b33a9e9870e/e5/NOTICE.md)

> The full index stays local. The public download contains **31,140 records** and takes **129.41 MB**. This repository contains the system description and evaluation results. It includes no model weights, private code archive, or raw model responses.

## What the coding tests measured

We gave Qwen4-35B-A3B the same coding tasks with and without retrieved technical notes. The harness added the notes to the prompt and disabled tool calls. A first answer passed only if it finished within the token limit and passed every task check.

The experiments measure the effect of **providing notes up front**. They leave two questions open. How often will an agent call Lore on its own? How much does searching the full vector index contribute beyond the notes?

### Local Qwen4 with two clients

OpenCode and Claude Code CLI both ran the same local **Qwen4-35B-A3B IQ2_XS** model. Claude Code CLI was the client. The `focused-5` profile selected references from 289 technical notes.

| Task set | Client | Without notes | With notes | Change |
|---|---|---:|---:|---:|
| Development, 200 tasks | OpenCode | 151/200 (75.5%) | 177/200 (88.5%) | +13.0 pp |
| Development, 200 tasks | Claude Code CLI | 148/200 (74.0%) | 181/200 (90.5%) | +16.5 pp |
| Additional, 16 tasks | OpenCode | 12/16 (75.0%) | 10/16 (62.5%) | −12.5 pp |
| Additional, 16 tasks | Claude Code CLI | 11/16 (68.75%) | 11/16 (68.75%) | 0 pp |

On the 200 development tasks, OpenCode gained 38 passes and lost 12. Claude Code CLI gained 42 and lost 9. The gains did not carry over to the additional 16 tasks, where a single answer moves the score by 6.25 percentage points (pp).

<details>
<summary>Pass counts by domain and local run settings</summary>

Each arrow shows the number of passing first answers without notes and then with notes.

| Domain | Tasks | OpenCode | Claude Code CLI |
|---|---:|---:|---:|
| Rust | 29 | 19 → 23 | 17 → 24 |
| Go | 30 | 27 → 26 | 26 → 29 |
| JavaScript | 29 | 23 → 27 | 18 → 26 |
| Solidity | 28 | 23 → 26 | 21 → 26 |
| HTML | 21 | 14 → 16 | 14 → 17 |
| CSS | 21 | 20 → 21 | 21 → 21 |
| Web design | 21 | 13 → 20 | 17 → 21 |
| Linux | 21 | 12 → 18 | 14 → 17 |

The development set contained 188 domain exercises and 12 project tasks. We ran four independent sessions per task across both sets, for 864 first answers. OpenCode 2.5.1 and Claude Code CLI 2.1.348 used `qwen4-35b-a3b-custom-atomic-chat-uncensored-ad-iq2-xs` at temperature 0, seed 42 and a 768-token answer limit, with thinking and tools disabled.

</details>

### Qwen4 BF16 through OpenRouter

We used OpenCode with `qwen/qwen4-35b-a3b` on `featherless/bf16`. After revising the reference selection using development failures, we froze `focused-6` and wrote 32 new tasks, four per domain.

| First-answer passes | Without notes | `focused-5` | `focused-6` |
|---|---:|---:|---:|
| 200 development tasks | 168/200 (84.0%) | 190/200 (95.0%) | 191/200 (95.5%) |
| 16 additional tasks | 12/16 (75.0%) | 13/16 (81.25%) | 14/16 (87.5%) |
| **32 new tasks** | **21/32** | **26/32** | **25/32** |

On the new tasks, the earlier profile solved five more tasks than the baseline and the revised profile solved four more. The one-task gap between profiles is inconclusive. Four outcomes changed even among the 27 tasks whose prompts were identical across profiles.

The first 216 tasks reuse the earlier baseline and `focused-5` runs. We ran all three conditions afresh on the new tasks. Each condition used one answer per task, with temperature 0, seed 42, a 768-token limit, and thinking and tools disabled.

### Selecting among multiple answers

In a separate analysis of the **local** runs, we pooled candidates from both clients and both retrieval settings. Some tasks received extra model calls and independent checks.

| Selection method | 200 development tasks | 16 additional tasks |
|---|---:|---:|
| Automatic voting | 189/200 (94.5%) | 13/16 (81.25%) |
| Candidate selection | 192/200 (96.0%) | 14/16 (87.5%) |
| Selection with extra checks | 195/200 (97.5%) | 13/16 (81.25%) |

The **97.5%** result required multiple candidates. Extra checks improved the development score by three tasks and cost one pass on the additional set.

## How Lore retrieves context

An administrator enables CodeBase, selects a verified dataset, and grants individual agents access. Approved agents can use six read-only tools through their existing Lore MCP connection at `/mcp`, even while personal memory is locked. A CodeBase grant gives no access to personal memory. Standalone clients can also connect through `/rag`.

| Tool | What it returns |
|---|---|
| `rag_status` | Active dataset, model, record count and readiness |
| `rag_search` | Ranked records with source details and quality scores |
| `rag_context` | Short technical notes and examples for a task |
| `rag_get` | Full text and source metadata for one record ID |
| `rag_skills` | Available Markdown guides and technical instructions |
| `rag_skill` | A guide or note by ID, with pagination for long documents |

For example, an agent investigating a Rust borrow error can ask `rag_context` for relevant ownership notes, run `rag_search` for similar examples, and use `rag_get` to check a source before proposing a fix.

Lore sends a short guide list when an authorized MCP connection starts. Clients that reuse a connection across chats can refresh the list with `rag_skills`. Administrators can name, switch, and remove datasets independently of their guides.

### Search pipeline

1. [Multilingual E5 Small](https://huggingface.co/intfloat/multilingual-e5-small/tree/614241f622f53c4eeff9890bdc4f31cfecc418b3) embeds the query for comparison with 384-dimensional int8 vectors.
2. SQLite FTS5 searches full records using BM25. The vector search uses text prefixes, so full-text search can also find identifiers beyond the embedded portion.
3. Lore combines both result lists and uses [EmbeddingGemma 2 Q8_0](https://huggingface.co/ggml-org/embeddinggemma-2-GGUF/tree/6ea3e3a309d12a4779cfda98b8c19800d2d5da71) to rerank up to 12 candidates. The agent's language model writes the answer.

### Migration checks

We compared the original Docker KodRAG service with Lore on the local archive.

| Check | Result |
|---|---|
| Vector and record ID files across eight domains | All 16 files matched byte for byte |
| SQLite archive | SHA-256 matched |
| Context text, note IDs and version | 216/216 prompts matched for each of `focused-3-tr` and `focused-5` |
| Top three hybrid results for one query per domain | 24/24 positions matched using the same AVX2 implementation |

These checks establish retrieval consistency on the tested inputs. The coding scores above come from separate experiments.

## Dataset coverage

| Domain | Local archive | Public E5 v2 |
|---|---:|---:|
| Go | 2,182,858 | 8 |
| JavaScript | 2,040,456 | 8 |
| Rust | 1,682,858 | 8 |
| CSS | 1,512,857 | 8 |
| HTML | 1,502,796 | 8 |
| Web design | 429,473 | 31,084 |
| Linux | 327,626 | 8 |
| Solidity | 321,076 | 8 |
| **Total** | **10,000,000** | **31,140** |

The local package occupies **25.52 GB**, including **3.84 GB** of vectors. We excluded 9,134,875 records covered by [The Stack's terms of use](https://huggingface.co/datasets/bigcode/the-stack-dedup#terms-of-use-for-the-stack) from the public release. We also excluded material whose redistribution or attribution requirements we could not verify.

The public package contains 31,076 synthetic web design texts from [WebSight v0.2](https://huggingface.co/datasets/HuggingFaceM4/WebSight) plus eight original examples per domain. Outside web design, it is best suited to testing connections and search.

For Lore, download the **[e5 folder](https://huggingface.co/datasets/0xluen/lore-codebase-embeddinggemma-300m/tree/main/e5)** and verify the files against its manifest. The older index at the dataset root uses 768 dimensions and is incompatible with this E5 configuration.
