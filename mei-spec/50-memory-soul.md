# 50 - Memory and Soul (A5)

**Status:** complete draft, 2026-12-10. Research and design only. No code was written, no weights downloaded.

**How to read the tags**
- `[verified: link]` = I opened that page today (2026-12-10) and the claim is on it.
- `[inferred]` = my reasoning or arithmetic, not a quoted fact.
- `[unknown]` = I could not find or open a source. Do not rely on it.

**Access note (affects sourcing).** `arxiv.org`, `ar5iv.org`, `alphaxiv.org`, `aclanthology.org`, `qdrant.tech`, `docs.mem0.ai`, `docs.letta.com`, `help.getzep.com`, `sqlite.org`, `docs.rs` and `pypi.org` could not be opened from this session. Papers were read through the Hugging Face papers mirror (`hf.co/papers/<id>`), which serves the arXiv text. I cite the arXiv link and name the mirror in Sources. Project facts come from GitHub pages and files in the repos.

---

## Summary (5 bullets)

- **Build the core, borrow the ideas.** None of the frameworks I could open (Letta, Mem0, A-MEM, HippoRAG 2, Graphiti, Cognee, MemOS, LangMem) strengthens links on co-recall or decays them by disuse, and none tracks provenance well enough to keep untrusted text out of sleep training. The core is small: about 1,000-1,500 lines of Python on SQLite [inferred].
- **Storage stack:** SQLite (records, link graph as plain edge tables, FTS5 keyword search) + `sqlite-vec` flat vector search now; move only the vector index to Qdrant above roughly 300k-500k memories. Embeddings: **Qwen3-Embedding-0.6B** (Apache-2.0, 1024-d), fallback **EmbeddingGemma 2** (Apache-2.0, 768-d). Vectors are derived data; text is canonical.
- **The link graph is an experiment, not a given.** I give bounded update math, decay, pruning, and a retrieval formula that is a 2-hop version of the Personalized PageRank used by HippoRAG. It ships behind an ablation gate: if it does not beat hybrid search by a set margin on the owner's own queries, it stays switched off (logging continues so it can be retested).
- **The soul is a folder of plain text plus hashed artefacts.** Markdown and JSONL are canonical; databases, indexes and embeddings are rebuildable; adapters are archived artefacts. Git for text, a content-addressed blob folder for big files, restic for encrypted backups (3-2-1), a quarterly restore drill.
- **Poisoning is the main safety risk of "sleep".** Trust is the minimum over a memory's whole lineage, raw third-party text lives in a quarantine area with short retention, and only an allow-list (constitution, authenticated owner chats, clean-lineage reflections) may ever become training data. Every training export has a manifest, so a bad memory can be traced to the adapters it touched and both can be rolled back.

---

## Findings

### F1. Existing memory systems (all opened 2026-12-10)

**Terms.** *Vector store* = a database that finds text by meaning using embeddings (lists of numbers that represent text). *Knowledge graph* = facts stored as entity-relation-entity links. *BM25* = classic keyword ranking.

**Table A - what they are**

| System | Storage / graph approach | Licence | Last commit |
|---|---|---|---|
| Letta (ex-MemGPT) | Agent edits its own context; memory tracked as files in git ("MemFS") in the new `letta-code` | Apache-2.0 | `letta`: Oct 18, 2026 (docs only) |
| Mem0 | LLM-extracted facts in a vector store; entity linking; keyword + entity + semantic fusion | Apache-2.0 | Dec 8, 2026 |
| A-MEM | Zettelkasten-style notes in ChromaDB; links are plain ID lists | MIT | Dec 12, 2025 |
| HippoRAG 2 | LLM-built knowledge graph + passages; Personalized PageRank | MIT | Oct 6, 2026 |
| Graphiti (Zep) | Temporal knowledge graph in a graph DB; facts carry validity windows | Apache-2.0 | Dec 8, 2026 (1.0.0rc1) |
| Cognee | Graph + vector "remember / recall / improve" pipeline | Apache-2.0 | [not checked] |
| MemOS | "Memory OS": API + Neo4j + Qdrant; local plugin on SQLite | Apache-2.0 | [not checked] |
| LangMem | Memory tools on LangGraph's store | MIT | [not checked] |

Sources for Table A:
- Letta: licence, "The current source code lives in letta-ai/letta-code", V1 API server retired to an `archive` branch [verified: [link](https://github.com/letta-ai/letta)]; commit dates [verified: [link](https://github.com/letta-ai/letta/commits/main/)]; MemFS "All context (including memory blocks) is tracked via git", dreaming via `/sleeptime`, cloud is the default backend, `letta backend local` exists [verified: [link](https://github.com/letta-ai/letta-code)].
- Mem0: licence, 70.3k stars, "Single-pass ADD-only extraction -- one LLM call, no UPDATE/DELETE", "Multi-signal retrieval -- semantic, BM25 keyword, and entity matching" [verified: [link](https://github.com/mem0ai/mem0)]; commit date [verified: [link](https://github.com/mem0ai/mem0/commits/main/)]; open-source defaults are OpenAI `gpt-5-mini` + `text-embedding-3-small`, local Qdrant at `/tmp/qdrant`, reranker off [verified: [link](https://raw.githubusercontent.com/mem0ai/mem0/main/docs/open-source/overview.mdx)].
- A-MEM: licence, ChromaDB, Ollama or OpenAI backends [verified: [link](https://github.com/agiresearch/A-mem)]; commit date [verified: [link](https://github.com/agiresearch/A-mem/commits/main/)]; paper [verified: [link](https://arxiv.org/abs/2502.12110)].
- HippoRAG: licence, README is HippoRAG 2 (ICML 2025), HippoRAG 1 in a `legacy` branch, embeddings in local Parquet files by default, local vLLM documented [verified: [link](https://github.com/OSU-NLP-Group/HippoRAG)]; commit date [verified: [link](https://github.com/OSU-NLP-Group/HippoRAG/commits/main/)].
- Graphiti: licence, 33.4k stars, backends Neo4j / FalkorDB / Neptune / "Relate" (embedded), "old facts are invalidated - not deleted" [verified: [link](https://github.com/getzep/graphiti)]; commit "Release Graphiti 1.0.0rc1" on Dec 8, 2026 [verified: [link](https://github.com/getzep/graphiti/commits/main/)].
- Cognee [verified: [link](https://github.com/topoteretes/cognee)]; MemOS [verified: [link](https://github.com/MemTensor/MemOS)]; LangMem [verified: [link](https://github.com/langchain-ai/langmem)].

**Table B - cost and fit**

| System | Fully local? | LLM calls per write | LLM calls per read | Strengthen-on-co-recall or decay? |
|---|---|---|---|---|
| Letta | Local backend exists; local-model support not stated on the page [unknown] | Agent decides (tool calls); background "dreaming" | Agentic search | Not described [unknown] |
| Mem0 | Ollama LLM documented; local embedder not confirmed on the pages I read | 1 (fact extraction) | 0 (optional reranker) | No decay described |
| A-MEM | Yes (Ollama + ChromaDB) | Paper: note building, linking, evolution. Current code: at most 1 | 0 | No. Links have no weight; `retrieval_count` exists but is never incremented |
| HippoRAG 2 | Yes (vLLM / Transformers + local embedder) | LLM triple extraction per passage | 1 (triple filter) before PageRank | No. Graph is static |
| Graphiti | Yes with Ollama + local graph DB, but small models "frequently emit JSON that doesn't match the requested schema" | Several (extract nodes, dedupe nodes, dedupe edges) | 0 (optional reranker) | No. Has validity windows, not decay |
| Cognee | Yes ("Runs locally for free - no API key required") | Optional | 0 | "apply feedback" exists; mechanism not stated [unknown] |

Sources for Table B: Mem0 Ollama doc [verified: [link](https://raw.githubusercontent.com/mem0ai/mem0/main/docs/components/llms/models/ollama.mdx)]; A-MEM code read (links are a list of IDs, no weight, no decay, search makes no LLM call) [verified: [link](https://raw.githubusercontent.com/agiresearch/A-mem/main/agentic_memory/memory_system.py)]; HippoRAG 2 pipeline (LLM OpenIE offline; online query-to-triple, LLM "recognition memory" filter, then PageRank) [verified: [link](https://arxiv.org/abs/2502.14802)]; Graphiti quotes [verified: [link](https://raw.githubusercontent.com/getzep/graphiti/main/README.md)]; Cognee [verified: [link](https://github.com/topoteretes/cognee)].

**Research systems closer to the owner's idea**

| Work | What it does | Usable? |
|---|---|---|
| SYNAPSE (Jan 2026) | Spreading activation with fan effect, lateral inhibition and temporal decay over an episodic + semantic graph | Paper only; "code ... upon acceptance" [verified: [link](https://arxiv.org/abs/2601.02744)] |
| MemoryBank (2023) | Forget and reinforce by "time elapsed and the relative significance" (Ebbinghaus curve) | Idea only [verified: [link](https://arxiv.org/abs/2305.10250)] |
| SuperLocalMemory V3.3 (Apr 2026) | Local, no-LLM memory with forgetting curve and a spreading-activation channel | Elastic License 2.0, which is source-available, not a permissive open-source licence; results self-reported [verified: [link](https://arxiv.org/abs/2604.04514)] |
| hebbmem, Alaya, HeLa-Mem | Appear in search results as Hebbian memory libraries / an ACL 2026 paper | [unknown] - pages would not open, so I do not rely on them |

**What this means**
1. Strengthen-on-co-recall with decay is not in any mainstream framework I could open. It exists in small or unreleased research projects.
2. The frameworks churn. Letta moved its source to a new repo and retired its V1 server; Kuzu (an embedded graph DB that Graphiti once could use) was archived on Oct 10, 2025 [verified: [link](https://github.com/kuzudb/kuzu)]; Graphiti is at a release candidate. A soul meant to outlive base models should not depend on any of them.
3. A neutral 2026 evaluation found "no single substrate consistently dominates" across memory designs, and that "excessive retrieval can harm sequential decision-making" [verified: [link](https://arxiv.org/abs/2608.15008)]. So the graph must earn its place by measurement (see D3.7).

### F2. Scoring ideas to borrow

**Generative Agents** (arXiv 2304.03442) [verified: [link](https://arxiv.org/abs/2304.03442)]
- Each memory holds text, a creation time and a last-access time.
- Score = recency + importance + relevance, each min-max scaled to 0..1, all weights 1.
- Recency: exponential decay, factor 0.995 per game hour since last retrieval. That is a half-life of about 138 hours (5.8 days) [inferred: ln 0.5 / ln 0.995].
- Importance: the model rates each memory 1-10 when it is created.
- Reflection: triggered when the summed importance of recent events passes 150; "roughly two or three times a day". The model asks itself 3 questions over the last 100 records, retrieves, writes 5 insights, and stores them with pointers to the evidence.

**HippoRAG 2** [verified: [link](https://arxiv.org/abs/2502.14802)]
- *Personalized PageRank (PPR)* = a random walk over the graph that keeps jumping back to chosen "seed" nodes, so nodes near the seeds score highest.
- Seeds are graph nodes matched to the query; an LLM filters them first; passages are ranked by PPR score.
- Repo defaults: damping 0.5, passage node weight 0.05 [verified: [link](https://raw.githubusercontent.com/OSU-NLP-Group/HippoRAG/main/src/hipporag/utils/config_utils.py)].
- No recency, no usage learning. Needs an LLM to build the graph and one LLM call per query.

**SYNAPSE** [verified: [link](https://arxiv.org/abs/2601.02744)]
- Activation starts at seed nodes (found by keyword + embedding search) and flows along edges.
- *Fan effect*: a node's outgoing activation is divided by its number of links, so hubs dilute.
- Spreading factor 0.8; each node keeps only its top 15 incoming edges; nodes with activation under 0.01 for 10 windows are archived; a "lateral inhibition" step lets the top 7 nodes suppress weaker ones.

**Graphiti's time model** [verified: [link](https://raw.githubusercontent.com/getzep/graphiti/main/graphiti_core/edges.py)]
- Each fact has `valid_at` (when it became true), `invalid_at` (when it stopped being true), `created_at`, and `expired_at` (when the system marked it invalid). Two clocks: time in the world and time in the database. This is called *bi-temporal*.

### F3. Storage options (status as of 2026-12-10)

| Option | Licence | Status | Notes |
|---|---|---|---|
| SQLite | Public domain | Mature | Single file; FTS5 keyword search built in [FTS5 detail from memory, not opened today] |
| sqlite-vec | Apache-2.0 / MIT | **Pre-v1**; last commit May 18, 2026 | Flat (exact) search is the stable path; ANN indexes only in alpha |
| LanceDB | Apache-2.0 | v0.43.0-beta.9, Dec 9, 2026 | Embedded, on-disk, IVF-PQ, versioned tables |
| Qdrant | Apache-2.0 | v1.20.3, Dec 1, 2026 | Server; HNSW; quantisation; filters; sparse + dense |
| pgvector | PostgreSQL Licence | v1.0.0 | HNSW + IVFFlat; half-precision and binary types |
| Kuzu | MIT | **Archived Oct 10, 2025** | Do not adopt |
| Neo4j Community | GPLv3 | Active | Server + JVM; copyleft; Enterprise is commercial |

- SQLite public domain [verified: [link](https://github.com/sqlite/sqlite)].
- sqlite-vec: "pre-v1, so expect breaking changes"; stores "float, int8, and binary vectors"; metadata and partition-key columns [verified: [link](https://github.com/asg017/sqlite-vec)]. Alpha releases add rescore, DiskANN and IVF ("experimental and not enabled"); deletes in DiskANN are expensive [verified: [link](https://github.com/asg017/sqlite-vec/releases)]. Last commit [verified: [link](https://github.com/asg017/sqlite-vec/commits/main/)].
- LanceDB "runs inside your application, like SQLite"; vector, full-text and hybrid search; versioned tables [verified: [link](https://github.com/lancedb/lancedb)]; releases [verified: [link](https://github.com/lancedb/lancedb/releases)]; IVF_PQ in the Lance format [verified: [link](https://github.com/lancedb/lance)].
- Qdrant licence; "Built-in quantization cuts RAM usage by up to 97%"; sparse vectors; an in-process "Qdrant Edge" [verified: [link](https://github.com/qdrant/qdrant)]; releases [verified: [link](https://github.com/qdrant/qdrant/releases)].
- pgvector types and limits: `vector` 4 bytes x dims + 8, indexable to 2,000 dims; `halfvec` 2 bytes x dims + 8, to 4,000 dims; `bit` to 64,000 dims; binary quantisation with re-ranking [verified: [link](https://github.com/pgvector/pgvector)]; licence text [verified: [link](https://github.com/pgvector/pgvector/blob/master/LICENSE)].
- Kuzu archived [verified: [link](https://github.com/kuzudb/kuzu)]. Neo4j licences [verified: [link](https://github.com/neo4j/neo4j)].

**Index terms.** *Flat* = compare the query with every vector (exact, simplest). *HNSW* = a graph index for fast approximate nearest-neighbour search. *IVF-PQ* = vectors grouped into clusters and compressed to short codes. *Quantisation* = storing each number in fewer bits (float32 to int8, or to 1 bit).

**Index facts** [verified: [link](https://github.com/facebookresearch/faiss/wiki/Guidelines-to-choose-an-index)]
- HNSW memory is "(d * 4 + M * 2 * 4) bytes per vector" (d = dimensions, M = links per node).
- HNSW "does not support removing vectors from the index" in Faiss. Deletion support varies by engine; this matters for hard deletes.
- PQ "outputs M-byte codes".
- Under 1M vectors Faiss suggests a simple IVF; 1M-10M `IVF65536_HNSW32`.

### F4. Embedding models that fit the hardware (cards opened 2026-12-10)

| Model | Licence | Params | Dims | Context | Benchmark (self-reported on card) |
|---|---|---|---|---|---|
| Qwen/Qwen3-Embedding-0.6B | Apache-2.0 | 596M | 1024 (any size 32-1024) | 32k tokens | MTEB multilingual 64.33 |
| Qwen/Qwen3-Embedding-4B | Apache-2.0 | 4.0B | 2560 | 32k | MTEB multilingual 69.45 |
| google/embeddinggemma-2 | Apache-2.0 | 270M text (740M with vision + audio) | 768 (128 / 256 / 512) | 8,192 | MTEB multilingual v2 61.36; English v2 68.46 |
| BAAI/bge-m3 | MIT | ~0.6B | 1024 | 8,192 | 59.56 on the Qwen card's table |
| ibm-granite/granite-embedding-97m-multilingual-r2 | Apache-2.0 | 97M | 384 | 32,768 | 59.6 multilingual retrieval (18 tasks) |
| nomic-ai/nomic-embed-text-v1.5 | Apache-2.0 | 137M | [not read today] | [not read today] | English only per card tags |

- Qwen3-Embedding: sizes, dims, 32k context, "MRL Support" (*Matryoshka* = the vector can be cut shorter and still work), instruction-aware, scores; compared models' scores were taken from the leaderboard on May 24, 2025 [verified: [link](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B)]. The 4B card [verified: [link](https://huggingface.co/Qwen/Qwen3-Embedding-4B)].
- EmbeddingGemma 2: "270M parameter text model with modular vision (170M) and audio (300M) encoders", 768-d, 8K context, truncation table (256-d keeps 60.41 / 67.78), updated Oct 28, 2026 [verified: [link](https://huggingface.co/google/embeddinggemma-2)].
- bge-m3 dims and length [verified: [link](https://huggingface.co/BAAI/bge-m3)]. Granite R2 [verified: [link](https://huggingface.co/ibm-granite/granite-embedding-97m-multilingual-r2)]. Nomic licence and size [verified: [link](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5)].
- **No newer Qwen text-embedding model** is listed in the Qwen organisation today (only Qwen3-Embedding and Qwen3-VL-Embedding) [verified: Hugging Face model search of the Qwen org, 2026-12-10].
- **Caution:** the Qwen and Gemma scores come from different benchmark versions and dates. I could not open the live MTEB leaderboard, so their relative standing today is [unknown]. Measure on the owner's own data (D5).
- **Hardware fit.** Hugging Face Text Embeddings Inference (TEI, a small embedding server, Apache-2.0) says "GPUs with CUDA compute capabilities < 7.5 are not supported (V100, ...)"; it has an image for Ampere 8.6 cards (the RTX 3070 / 3080 class) and Metal support for M1-M4 Macs [verified: [link](https://github.com/huggingface/text-embeddings-inference)]. So embeddings belong on the 3070 PC or the Mac, not on the V100s.
- Memory needed: 596M parameters at 16-bit is about 1.2 GB; 270M is about 0.54 GB [inferred]. Both fit an 8 GB card with room to spare.

### F5. Memory poisoning and injection (2024-2026 literature, opened 2026-12-10)

**Terms.** *Prompt injection* = text that tricks the model into treating data as an instruction. *Indirect* = the text arrives inside a web page, email or file rather than from the user. *Memory poisoning* = such text gets stored and comes back later. *Backdoor* = hidden behaviour that fires on a trigger phrase.

| Paper | Finding that matters for Mei |
|---|---|
| AgentPoison (2407.12784) | Poisoning an agent's long-term memory or knowledge base plants a backdoor with no model training; triggered queries retrieve the malicious records while normal queries look fine [verified: [link](https://arxiv.org/abs/2407.12784)] |
| PoisonedRAG (2402.07867) | "90% attack success rate when injecting five malicious texts for each target question into a knowledge database with millions of texts" [verified: [link](https://arxiv.org/abs/2402.07867)] |
| MINJA (2503.03704) | An attacker who can only talk to the agent can get malicious records written into its memory [verified: [link](https://arxiv.org/abs/2503.03704)] |
| Follow-up on MINJA (2601.05504) | MINJA reported at over 95% injection and 70% attack success in ideal conditions; "pre-existing legitimate memories dramatically reduce attack effectiveness"; trust-scored retrieval needs careful thresholds [verified: [link](https://arxiv.org/abs/2601.05504)] |
| Zombie Agents (2602.15654) | Web content read during a normal task "can be stored as memory and later treated as instruction"; per-session prompt filtering is not enough for self-evolving agents [verified: [link](https://arxiv.org/abs/2602.15654)] |
| MemoryGraft (2512.16962) | Poisoned "successful experiences" get imitated later; a small number of records can dominate retrieval [verified: [link](https://arxiv.org/abs/2512.16962)] |
| Systematic study (2606.04329) | Four memory write channels, nine structural weaknesses; "agents designed to write and retrieve memory more aggressively are more exploitable"; "there is no robust mechanism to track the provenance of stored entries" in current systems [verified: [link](https://arxiv.org/abs/2606.04329)] |
| Poison sample count (2510.07192) | About 250 poisoned documents backdoor models from 600M to 13B parameters regardless of dataset size; "the same dynamics for poisoning during fine-tuning" [verified: [link](https://arxiv.org/abs/2510.07192)] |
| Spotlighting (2403.14720) | Marking untrusted text so the model can tell where it came from cut attack success "from greater than 50% to below 2%" on GPT-family models [verified: [link](https://arxiv.org/abs/2403.14720)] |
| CaMeL (2503.18813) | Separate control flow from data flow so "untrusted data retrieved by the LLM can never impact the program flow"; solved 77% of tasks with provable security vs 84% undefended [verified: [link](https://arxiv.org/abs/2503.18813)] |
| DREAM (2610.13267) | Training-free repair that suppresses poisoned memories; reports over 95% reduction in backdoor success [verified: [link](https://arxiv.org/abs/2610.13267)] |

**What this means for Mei**
1. The owner's design is exactly the high-risk shape: an agent that writes memory aggressively, reflects on it, and then fine-tunes on the reflections. A stored injection can move from memory into weights, where deleting the memory no longer removes it.
2. A few hundred bad samples can be enough at fine-tune time. A nightly LoRA run is small, so the bar for an attacker is low. The training allow-list is the most important control in this document.
3. Provenance has to be designed in from the first write. It cannot be added later, because old records would have no lineage.
4. Spotlighting numbers are for GPT-family models. How well an 8B-32B local model respects such markers is [unknown] and must be tested by A4.

### F6. Deletion after training

- "Machine unlearning" (trying to remove information from trained weights) does not reliably do what people expect; removal from weights and suppression of outputs are different goals with open technical problems [verified: [link](https://arxiv.org/abs/2412.06966)].
- For current unlearning methods, fine-tuning on related facts "can recover 88% of the pre-unlearning accuracy" [verified: [link](https://arxiv.org/abs/2410.08827)].
- Conclusion [inferred]: the only dependable way to remove a memory's influence from Mei is to retrain the adapter from a clean checkpoint without it. LoRA adapters are small, so this is practical here, provided every training export records exactly which memories went in.

### F7. Backup, encryption and network tools (opened 2026-12-10)

- **restic** (backup program): BSD-2-Clause; encrypts ("uses cryptography to guarantee confidentiality and integrity"), de-duplicates, is verifiable; backends include local disk, SFTP, S3-compatible, Backblaze B2 and anything via rclone [verified: [link](https://github.com/restic/restic)]. Latest 0.20.0, Nov 19, 2026 [verified: [link](https://github.com/restic/restic/releases)]. `rewrite --exclude` removes files from old snapshots, but data is only really gone after `prune`; `check --read-data-subset` verifies part of the data each run; `copy` moves snapshots between repositories [verified: [link](https://raw.githubusercontent.com/restic/restic/master/doc/045_working_with_repos.rst)].
- **age** (file encryption tool): BSD-3-Clause; v1.4.0 (Dec 1, 2026) makes post-quantum keys the default; YubiKey support via plugin [verified: [link](https://github.com/FiloSottile/age)] [verified: [link](https://github.com/FiloSottile/age/releases)].
- **SQLCipher** (encrypted SQLite): BSD-3-Clause community edition; "256 bit AES encryption of database files" [verified: [link](https://github.com/sqlcipher/sqlcipher)].
- **Tailscale** (private overlay network = an encrypted network between your own devices over the internet): client code BSD-3-Clause; some GUI wrappers are not open source [verified: [link](https://github.com/tailscale/tailscale)]. **Headscale**: "open source, self-hosted implementation of the Tailscale control server", BSD-3-Clause, scoped to a single network for self-hosters [verified: [link](https://github.com/juanfont/headscale)].
- LUKS (Linux full-disk encryption) and FileVault (macOS) are standard OS features [from memory, not opened today].

### F8. Open Character Training data shapes (for the soul archive)

- Licence MIT. Constitutions are hand-written `.txt` files plus few-shot `.jsonl`; the pipeline generates introspection data (self-reflection, 10-turn self-interaction) for SFT and teacher/student response pairs for DPO [verified: [link](https://github.com/maiush/OpenCharacterTraining)].
- So the archive must hold: the constitution text, the prompts, and Mei's own introspective writing. Exact file schemas are A3's call.

---

## Recommended design

(pending - being written)

## Open questions for the owner

(pending)

## Risks

(pending)

## What I would cut

(pending)

## Sources

(pending)
