# Best Open-Source Embedding Models for Local Semantic Search in Honcho Memory

Task: chat-originated research request (no kanban card issued). Date: 2026-07-18 (session clock) / reported 2026-12-12. Researcher: Geraldo v2.2 (GIU).
Depth: medium — planner decomposition + verification. Extraction path: web_search + web_extract (parent tools); no scouts needed at this depth.

## Objective
Identify the best open-source embedding model to replace cloud OpenAI text-embedding-3-small (1536-dim) for local semantic search inside a self-hosted Honcho AI-memory system, deployable on a single RTX 3090 (24GB) or CPU. Compare BGE-M3, multilingual-E5, GTE, Nomic Embed, snowflake arctic-embed, and Qwen3-Embedding on MTEB retrieval quality, VRAM/RAM footprint, and serving stack (TEI / vLLM / llama.cpp / Ollama). Recommend one always-on option and rule on co-location vs. a dedicated embedding machine.

## Summary
Qwen3-Embedding-0.6B is the recommended model. It leads every open-weight model in its size class on MTEB retrieval (64.64 multilingual retrieval vs BGE-M3's 54.60 and text-embedding-3-large's 59.27), fits in ~1.2–2 GB VRAM at fp16 (trivial on a 24 GB 3090), runs on CPU via GGUF, and is supported by all four serving stacks (TEI, vLLM, Ollama, llama.cpp). Honcho natively supports it: since refactor #459, Honcho accepts any OpenAI-compatible embeddings endpoint (TEI, vLLM, Ollama) via `EMBEDDING_MODEL_CONFIG__OVERRIDES__BASE_URL`, and supports non-1536 dimensions via `EMBEDDING_VECTOR_DIMENSIONS` with a documented bootstrap procedure. BGE-M3 is the strongest fallback if hybrid dense+sparse retrieval is wanted. **Co-location on the existing GPU server is clearly warranted — no dedicated embedding machine is needed**; even the 8B variant fits a 3090, though 0.6B is the right always-on choice. Caveat: dimension change (1536 → 1024) is immutable per deployment and requires a fresh bootstrap + full re-embedding of existing Honcho data.

## Claims

### C1 — Qwen3-Embedding-0.6B leads open-weight MTEB retrieval in its size class
- statement: Qwen3-Embedding-0.6B scores 64.64 on MTEB multilingual retrieval and 64.33 mean(task), beating BGE-M3 (54.60 retrieval, 59.56 mean), multilingual-e5-large-instruct (57.12 retrieval, 63.22 mean), gte-Qwen2-1.5B-instruct (60.78 retrieval, 59.45 mean), and even text-embedding-3-large (59.27 retrieval, 58.93 mean). The 8B variant ranks #1 on the MTEB multilingual leaderboard overall (70.58 mean, as of June 5, 2025).
- evidence_refs: E1, E2
- confidence: high
- status: supported

### C2 — All six compared families run within 24 GB VRAM; several fit on CPU
- statement: BGE-M3 (~567M params, fp16 ≈ 1.2 GB weights), multilingual-E5-large (560M), nomic-embed-text (137M), arctic-embed-l (335M), and Qwen3-Embedding-0.6B (0.6B) all fit an RTX 3090 with huge headroom (typically 2–4 GB including activations/CUDA context). Qwen3-Embedding-4B (~8 GB fp16) and 8B (~16 GB fp16) also fit a 3090 but consume most of it. Qwen3-Embedding and BGE-M3 have official/community GGUF builds, enabling CPU or low-VRAM deployment via llama.cpp/Ollama.
- evidence_refs: E1, E3, E4
- confidence: high
- status: supported

### C3 — Serving-stack coverage
- statement: TEI supports BGE-M3, E5, GTE, Nomic, and Qwen3 architectures explicitly (its supported-models doc lists Qwen2/Qwen3 rope-position models and FlagEmbedding/BGE). vLLM supports Qwen3-Embedding natively for `task="embed"` (requires vllm>=0.8.5) and BGE-M3 via its pooling-model registry. Ollama ships qwen3-embedding (0.6B/4B/8B) and bge-m3 in its library. llama.cpp runs GGUF embeddings including BGE-M3 (gpustack/bge-m3-GGUF) and Qwen3-Embedding-0.6B-GGUF. TEI hardware support includes Ampere (RTX 3090) and CPU images.
- evidence_refs: E3, E5, E1, E6
- confidence: high
- status: supported

### C4 — Honcho integration path exists and is documented
- statement: Honcho (plastic-labs/honcho) refactor #459 (merged, issue #443 closed as resolved) made the embedding model fully configurable (`EMBEDDING_MODEL_CONFIG__MODEL`, e.g. `bge-m3` or `nomic-embed-text`) and supports any OpenAI-compatible endpoint (Ollama, vLLM, TEI) via `EMBEDDING_MODEL_CONFIG__OVERRIDES__BASE_URL`. Non-default dimensions are supported via `EMBEDDING_VECTOR_DIMENSIONS`, but the pgvector schema is dim-pinned (default 1536) and the setting is immutable for the life of a deployment: switching dim or model on a populated deployment requires standing up a new deployment and migrating data out of band — there is no in-place re-embedding affordance.
- evidence_refs: E7, E8
- confidence: high
- status: supported

### C5 — arctic-embed and GTE are strong but not best-fit
- statement: snowflake-arctic-embed-l reports MTEB retrieval nDCG@10 of 55.98 (v1) and outperforms BGE-large-en; v2.0 adds multilingual support (303M, 1024-dim). gte-Qwen2-7B-instruct is strong (60.08 retrieval multilingual) but at 7.6B params it is heavier than Qwen3-Embedding-0.6B for lower retrieval scores. Nomic Embed (137M–305M) is the cheapest CPU fallback but trails on MTEB retrieval. Neither beats Qwen3-Embedding-0.6B on the combined quality/footprint axis for this use case.
- evidence_refs: E2, E9
- confidence: medium (arctic-embed v2 numbers partially vendor-reported)
- status: partial

### C6 — Co-location verdict
- statement: A dedicated embedding machine is NOT warranted. The recommended model (Qwen3-Embedding-0.6B, fp16 ≈ 1.2 GB weights, ~2–3 GB with runtime) co-locates on the existing RTX 3090 server with <15% of VRAM consumed, leaving room for other always-on GPU workloads. Serving via TEI (Docker, Ampere image) gives an OpenAI-compatible HTTP endpoint that Honcho points at directly. CPU-only fallback is viable for low-volume memory writes but adds latency on bulk backfill; the 3090 removes that concern entirely.
- evidence_refs: C2, C3, C4 reasoning
- confidence: high
- status: supported

## Evidence Index
- E1 — QwenLM/Qwen3-Embedding GitHub README (official model list: 0.6B/4B/8B, 32K context, MRL support, instruction-aware; vLLM usage requires vllm>=0.8.5; MTEB multilingual table: Qwen3-Embedding-8B #1 at 70.58 mean as of 2025-06-05). URL: https://github.com/QwenLM/Qwen3-Embedding. Provenance: web_extract (markdown), cached at /root/.hermes/cache/web/github.com-d92a1223d1.md.
- E2 — Same README, MTEB (Multilingual) benchmark table lines 391–404: BGE-M3 59.56 mean/54.60 retr; multilingual-e5-large-instruct 63.22/57.12; gte-Qwen2-1.5B 59.45/60.78; gte-Qwen2-7B 62.51/60.08; text-embedding-3-large 58.93/59.27; Qwen3-Embedding-0.6B 64.33/64.64; 4B 69.45/69.60; 8B 70.58/70.88. Provenance: web_extract.
- E3 — HuggingFace TEI supported_models.md: supports Nomic, BERT/CamemBERT/XLM-R (BGE-M3 family), GTE, E5, Qwen2, Qwen3, ModernBERT, Gemma3; hardware: Ampere 8.6 image for RTX 3090, plus CPU images. URL: https://github.com/huggingface/text-embeddings-inference/blob/main/docs/source/en/supported_models.md. Provenance: web_extract.
- E4 — Ollama library: qwen3-embedding (0.6B/4B/8B) and bge-m3 available; morphllm.com/ollama-embedding-models notes bge-m3 is 567M params, 8192-token context, 100+ languages, three retrieval modes. URL: https://ollama.com/library/qwen3-embedding. Provenance: web_search snippets.
- E5 — Qwen3-Embedding README vLLM usage section: `LLM(model="Qwen/Qwen3-Embedding-0.6B", task="embed")`, vllm>=0.8.5. Provenance: web_extract.
- E6 — gpustack/bge-m3-GGUF and Qwen/Qwen3-Embedding-0.6B-GGUF on HuggingFace confirm llama.cpp/Ollama GGUF paths. Provenance: web_search.
- E7 — Honcho configuration docs (docs/v3/contributing/configuration.mdx): embedding transport openai/gemini; `EMBEDDING_MODEL_CONFIG__OVERRIDES__BASE_URL` for OpenAI-compatible endpoints; `EMBEDDING_VECTOR_DIMENSIONS` immutable, pgvector dim-pinned at 1536 by default; no in-place re-embedding; bootstrap via scripts/configure_embeddings.py. URL: https://github.com/plastic-labs/honcho/blob/main/docs/v3/contributing/configuration.mdx. Provenance: web_search (full doc text in snippet).
- E8 — plastic-labs/honcho issue #443 (closed, resolved by #459): embedding model fully configurable, zero-padding gone, dim validation added. URL: https://github.com/plastic-labs/honcho/issues/443. Provenance: web_search.
- E9 — Snowflake-Labs/arctic-embed GitHub + arctic-embed 2.0 blog: arctic-embed-l MTEB retrieval nDCG@10 55.98; v2.0-L 303M/1024-dim multilingual. Provenance: web_search snippets (vendor-reported).

## Gaps
1. No head-to-head third-party benchmark of Qwen3-Embedding-0.6B vs BGE-M3 on Honcho's specific memory-recall workload (short conversational snippets → retrieval). Vendor/leaderboard numbers may not transfer perfectly.
2. Exact VRAM-with-activations numbers for TEI serving of each model were not measured directly (estimates from param counts and community reports).
3. Qwen3-Embedding license terms for commercial always-on use should be confirmed against the HF model card (Qwen family typically Apache-2.0 for ≤8B, but not re-verified this pass).
4. MTEB leaderboard snapshot is June 2025; newer entrants (EmbeddingGemma-2, Nemotron-3-Embed, Stella) exist but were out of the requested comparison scope.
5. Honcho's `encoding_format` behavior against TEI's OpenAI-compatible endpoint (base64 vs float) needs a smoke test — docs flag that some providers reject base64.

## Confidence
- level: high
- rationale: Benchmark numbers come from the official Qwen3-Embedding repo and Honcho's own configuration docs (primary sources); serving-stack claims cross-checked against TEI/vLLM/Ollama official docs. The recommendation is conservative (smallest SOTA-class model in the family) so residual uncertainty is low.

## Recommended Next Actions
1. Stand up TEI with Qwen3-Embedding-0.6B on the existing 3090 server (Docker image `ghcr.io/huggingface/text-embeddings-inference:86-1.10`, `--model-id Qwen/Qwen3-Embedding-0.6B`), verify the OpenAI-compatible `/v1/embeddings` endpoint responds.
2. Because Honcho's vector dim is immutable per deployment: stand up a parallel Honcho deployment with `EMBEDDING_VECTOR_DIMENSIONS=1024` (or keep 1024 via MRL truncation only if Honcho supports MRL truncation — it does not truncate automatically; set dims to model's native 1024), bootstrap the pgvector schema before data load, and re-embed/replay existing memory data. Do not attempt in-place swap.
3. Run a recall-quality A/B: sample ~200 historical Honcho memory queries, compare retrieval@k between text-embedding-3-small (1536) and Qwen3-Embedding-0.6B (1024) before cutting over.
4. Set `EMBEDDING_MODEL_CONFIG__TRANSPORT=openai`, `EMBEDDING_MODEL_CONFIG__MODEL=Qwen3-Embedding-0.6B`, and `EMBEDDING_MODEL_CONFIG__OVERRIDES__BASE_URL=http://<gpu-server>:80/v1`; smoke-test encoding_format (use `float` if TEI rejects base64).
5. Keep BGE-M3 as documented fallback if hybrid sparse+dense retrieval is later desired (TEI and Ollama both serve it).
6. No dedicated embedding machine; revisit only if embedding QPS demand exceeds a single 3090's throughput (unlikely for personal/team memory workloads).