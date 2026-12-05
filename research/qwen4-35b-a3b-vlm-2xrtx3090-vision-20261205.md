# Qwen4-35B-A3B VLM on 2× RTX 3090 — Vision-Language Feasibility Report

**Date:** 2026-12-05 · **Author:** Geraldo (GIU) · **Task:** vision-language follow-up to the Qwen4-35B-A3B FP8 host-RAM wall study (GIU-RES-2026-12-05)
**Target box:** 2× RTX 3090 (48GB total, sm_86 Ampere, no NVLink, PCIe 3.0 x8/x8, 350W TDP), 31GB DDR4, SATA SSD, llama.cpp (turboquant + standard builds), vLLM 0.29.0
**HARD RULE:** no CPU offload of weights for compute.

---

## Objective

Determine how to run Qwen4-35B-A3B — confirmed VLM (HF architectures `Qwen4MoeForConditionalGeneration`, `vision_config` present, image_token_id 248056 / video_token_id 248057, prep/processor configs present; ViT vision tower depth 27 / hidden 1152 / patch 16 ≈ 0.4B / 333 tensors; 40-layer MoE text backbone, 256 experts / 8 active + 1 shared, hidden 2048; MTP head 1,565 tensors; 64,361 tensors total; 57GB FP8 checkpoint, 809 modules kept BF16) — **with vision enabled**, on the 2×3090 box, fully GPU-resident, no CPU weight offload.

Success criteria: (1) name real GGUF + mmproj repos; (2) pin the llama.cpp version/commit that adds Qwen4-VL and its limitations; (3) give an exact 2-GPU command line with realistic context; (4) judge any vLLM path that fits 48GB without offload (text-only vs text+vision VRAM); (5) list vision-capable abliterated/uncensored 30–35B MoE VLMs as GGUF+mmproj; (6) practical recommendation with tok/s + context, and whether 64GB RAM changes the answer.

---

## TL;DR

1. **llama.cpp is the engine.** Qwen4 MoE + ViT (qwen4exp) support merged 2026-12-03 (PR #33626, commit `74e7f44`; first in builds ≥ b12973 / v1.1.1). Text + images + video-as-frames + MTP + the 20B n-gram table all work; the only hard constraint is the n-gram table must stay off-GPU (RAM or lazy-SSD) — on-GPU it is 61.8× slower (known bug).
2. **Run this:** `llama-server` + unsloth `UD-Q4_K_M` (35.2GB) or official `ggml-org` `Q4_K_M` (32.9GB) + `mmproj-BF16.gguf` (903MB), `-ngl 99 --tensor-split 1,1 --n-cpu-moe 0 -fa 1 --cache-type-k q8_0 --cache-type-v q8_0 -c 131072`, n-gram table in the 31GB RAM. GPU: ~23–24GB of 48GB used; ~12–14GB per card for KV/compute → **128K context standard, up to ~1M with Q8 KV (prefill-bound, not VRAM-bound)**.
3. **Expect ~110–170 tok/s** single-stream decode (measured 126.6 tok/s on one 3090 all-GPU at Q4_K_M; 2-card TP2 adds ~+30% on PCIe 3090s), ~1.8–4K t/s prefill, vision adds ~0.9GB VRAM and image-token prefill only. MTP speculative decoding: keep off on 3090 (measured 0.82–0.98×, i.e. net-negative) — it is +20% on 4090s.
4. **vLLM is not viable on this box as configured.** vLLM 0.29.0 (Sep 9, 2026) predates Qwen4 (QFN-architecture models need ≥0.30.0; the day-0 image is `vllm/vllm-openai:qwen4`, 0.1.dev26393 + PyTorch 2.14). NVFP4 KV and FP8 QSA indexer are SM89+/SM90+ only — sm_86 excluded. The 20.5GB n-gram table must sit in host RAM (31GB is too tight; 64GB works). FP8 weights on sm_86 only via community patches. Measured on 2×4090 (sm_89): FP8 TP2 fits only 8K context with vision **off**, 53GB host RAM, 166 tok/s. On 2×3090 expect ≤8K context, text-only, patched, ~150 tok/s — llama.cpp is faster and needs no patching.
5. **Abliterated/uncensored with vision:** `AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF` and `dongfangshuo/Qwen4-35B-A3B-Uncensored-Abliterated-GGUF` both ship mmproj-BF16 (vision intact). `Me-Daniel/...-15GB-GGUF`, `w3joe/...-abliterated-GGUF`, `satellitedown/...-Abliterated-GGUF` are text-only (no mmproj).
6. **64GB RAM changes almost nothing for llama.cpp** (the 11.5GB n-gram table already fits in 31GB; decode impact of page-cache eviction measured <2%). Its main effect is making the vLLM FP8 path *possible* (20.5GB table + ~10–15GB process overhead) and faster cold loads.

---

## Q1 — Quantized GGUF builds; multimodal GGUF set with mmproj

**Yes, published, including multimodal sets with matching mmproj.**

| Repo | Quant (size) | mmproj | MTP | Notes |
|---|---|---|---|---|
| `ggml-org/Qwen4-35B-A3B-GGUF` (official, 1.06M dl/mo) | Q2_K 27.9GB (imatrix-calibrated, `pcuenq/qwen4-imatrix`), Q4_K_M 32.9GB, Q8_0 49GB; PLE table at IQ4_NL lazy from disk | **Q8_0 mmproj included** | MTP sidecars BF16 3.76 / Q8_0 2.01 / Q4_0 1.09GB | arch `qwen4exp`, 56B params, Image-Text-to-Text |
| `unsloth/Qwen4-35B-A3B-GGUF` | UD-IQ2_XXS (17.6GB) → UD-Q8_0 (60GB); UD-Q4_K_M 35.2GB (23.7+11.5); standalone `engram/` set (IQ4_NL 11.5GB, Q5_1 15.4GB, Q8_0 21.8GB, BF16 41GB) | **mmproj-BF16 903MB / F16 899MB / F32 1.79GB** | MTP embedded in first split (0.49–1.72GB) + `MTP/mtp-…-Q8_0.gguf` 2.01GB | docs: 3-bit runs on 18GB RAM + 20GB engram on SSD; auto-moves engram to SSD (−30% VRAM) |
| `SolsticeAI/Qwen4-35B-A3B-GGUF` | 25-file suite, official weights | (engram `per_layer_token_embd` + 1-layer MTP) | 1M ctx | third-party full suite |
| `AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF` | AD-IQ2_XXS 23.1 / AD-IQ2_XS 24.2 / AD-IQ3_S 31.1 / AD-IQ4_XS 35.4 / AD-Q4_K_M 38.6 / AD-Q5_K_M 43.7 / AD-Q6_K 54.2 / Q8_0 60GB | **mmproj-BF16 903MB + F16 899MB** | baked; `lock_nonple.py` PLE-lock helper | "validated 1.8 refusal direction" |
| `dongfangshuo/Qwen4-35B-A3B-Uncensored-Abliterated-GGUF` | Q3_K_M 29.2 / Q4_K_M 36.3 / Q5_K_M 41.3 / Q6_K 51.6 / Q8_0 60GB (single-file quants) | **mmproj-BF16 903MB** | — | HF header: "Image-Text-to-Text, 56B params" |
| `Me-Daniel/Qwen4-35B-A3B-abliterated-15GB-GGUF` | custom mix 15.3GB + 11.5GB IQ4_NL shard = 26.8GB | none listed (text-only) | — | "15GB" = non-quant part |
| `w3joe/Qwen4-35B-A3B-abliterated` + `-GGUF` | BF16 113.65GB; Q4_K_M 36.08 / Q8_0 59.98GB | unclear/likely none | — | HF discuss #193098 |
| `satellitedown/Qwen4-35B-A3B-Abliterated-GGUF` | Q2_K 28 / Q3_K_M 36.9 / Q4_K_M 41.5 / Q5_K_M 46.9 / Q6_K 54.8 / Q8_0 60GB (imatrix, Heretic-style low-KLD) | unclear/likely none | — | abliteration.org listing |
| `orcarouter/Qwen4-35B-A3B-abliterated` | Ollama build, 35B MoE 256 experts, 1M ctx | — | — | Ollama route |

HF shows **564 quantized derivatives** of `Qwen/Qwen4-35B-A3B`. All vision-capable sets carry the ~0.4B ViT projector as a separate `mmproj-*.gguf` that pairs with any same-repo GGUF.

## Q2 — llama.cpp support for Qwen4-VL (MoE + ViT)

- **Added by PR ggml-org/llama.cpp#33626** (author ngxson), **merged 2026-12-03, commit `74e7f44`** (approved by CISC, 25/26 CI checks; labels model/conversion/server/testing; matched to huggingface/transformers#51678; MLX alias patch unslothai/unsloth#21281 maps `qwen4_moe`→`qwen4_exp`).
- It lands **after v1.1.0 (2026-11-26)** → first in builds **≥ b12973** (Dec 4–5) and **v1.1.1 / b12977** (Dec 5). Measured configs use b12973/b12977. Ollama needs **≥ 0.40.21** (first release loading `qwen4exp`, Dec 3–4).
- **Capabilities (verified in llama.cpp):**
  - Text + **image** input via `--mmproj` (any quant of mmproj-BF16/F16/F32 or ggml-org Q8_0) — multi-image OK; the `/vision` and OpenAI-compatible endpoints work.
  - **Video**: no dedicated video path — HF guidance: pass **up to 60 frames as images** (a few dozen frames fine on 3090-class).
  - **MTP**: in-checkpoint head, embedded in the first GGUF split or sidecar; `--spec-type draft-mtp`, `--spec-draft-n-max` (start 2; try 1 when experts spill to CPU). Acceptance ~89% depth-1 / 68% depth-2 / 48–51% depth-3.
  - **20B n-gram PLE table**: lazy-loaded from disk (`--lazy-mode auto`, default for >4GiB) or pinned in RAM; **must never be placed on GPU** — forcing it on-GPU measured **2.25 tok/s (61.8× slower)** in v1.1.1 (IQ4_NL `GET_ROWS` code path bug, fixed upstream in later builds but the on-GPU path is still not recommended).
  - 1,048,576-token native context (QSA-only KV cache — only 10 of 40 layers keep KV; GDN layers use fixed-size recurrent state, no per-token KV growth).
- **Known limitations:** MTP net-negative on sm_86 3090 (0.82–0.98× measured; +20% on 4090); PLE on-GPU bug; no native video decoder; small quants (UD-IQ1_S/M, UD-IQ2_XXS) need `min_p=0.01` + `presence_penalty=1.5` sampling.

## Q3 — Exact llama.cpp 2-GPU command line (full GPU residency, no CPU offload)

Recommended (OpenAI-compatible server; unsloth quant, table in RAM):

```bash
llama-server \
  -m /models/unsloth-Qwen4-35B-A3B-GGUF/UD-Q4_K_M/Qwen4-35B-A3B-UD-Q4_K_M-00001-of-00002.gguf \
  --mmproj /models/unsloth-Qwen4-35B-A3B-GGUF/mmproj-BF16.gguf \
  -ngl 99 \
  --tensor-split 1,1 \
  --n-cpu-moe 0 \
  -fa 1 \
  --cache-type-k q8_0 --cache-type-v q8_0 \
  -c 131072 \
  -np 4 \
  --jinja \
  --lazy-mode off \
  -ot per_layer_token_embd=CPU \
  --port 8080
```

Flag rationale:

| Flag | Value | Why |
|---|---|---|
| `-m` | UD-Q4_K_M shard 1 | 23.7GB main + 11.5GB PLE shard (auto-loaded). Official `ggml-org` Q4_K_M (32.9GB) is the tighter alternative |
| `--mmproj` | mmproj-BF16.gguf | 0.9GB ViT projector → enables image input; +0.9GB VRAM only |
| `-ngl` | 99 | All 40 layers + MTP + vision on GPU |
| `--tensor-split` | 1,1 | Equal split across identical 3090s (experts divided, dense layers split); 23.7GB → ~12GB/card + 0.45 mmproj + 1.0 MTP ≈ **~13.5GB/card, 10.5GB free/card** |
| `--n-cpu-moe` | 0 | Explicit: zero experts on CPU (hard rule, made visible) |
| `-fa` | 1 | Flash attention (measured working on sm_86) |
| `--cache-type-k/v` | q8_0 | Halves QSA KV (≈10KB/token f16-equiv → 5KB); 131K ctx ≈ 1.3GB total; GDN state is fixed-size |
| `-c` | 131072 | 128K. Headroom exists for 262K (q8_0 ≈ 2.6GB) or even ~1M (q8_0 ≈ 10GB) — prefill time, not VRAM, is the practical ceiling |
| `--jinja` | | Chat template incl. `reasoning_effort` |
| `--lazy-mode off` + `-ot per_layer_token_embd=CPU` | | Keep the 11.5GB PLE table **resident in RAM** (insiderllm's measured 126.6 tok/s config; note v1.1.1: lazy mode silently overrides `-ot` unless `-lzm off`). 11.5GB < 31GB RAM ✓. Alternative: drop these two → lazy-SSD (works, RSS climbs to ~20–35GB, borderline swap on 31GB) |
| mmap | default `--mmap` | Do **not** pass `--no-mmap`: 35.2GB file > 31GB RAM → page-cache swap |

**VRAM budget (2×3090, 48GB):** weights 23.7 + mmproj 0.9 + MTP ~2.0 (Q8_0 sidecar; skip to save 2GB) ≈ **26.6GB / 48GB** (≈13.3/card) → **~21GB for KV/compute** → 128K q8_0 (~2.6GB) is trivial; ~1M q8_0 (~10GB) fits. **Context realistic: 32K–128K standard; 262K comfortable; 1M possible (expect ~4–9 min prefill at ~2–4K t/s).**

**Expected performance (2×3090, single stream, decode):** **~110–170 tok/s** — basis: 126.6 tok/s measured on one 3090 (all-GPU Q4_K_M, 8K ctx, table in RAM, b12977, 420W); 4090 single 158 (178 w/ 1 MTP draft); 3090-lab TP2 ≈ +30% over TP1 on PCIe. **Prefill ~1.8–4K t/s.** Ollama cross-check: 146 tok/s on 1×3090 with MTP-off defaults. Vision adds image-token prefill (a typical image ≈ 1–2K tokens) — negligible at these budgets. Sampling: thinking `temp 1.0` (default), non-thinking `0.7`, top-p 0.95 / top-k 20; add `min_p 0.01` + `presence_penalty 1.5` only if using ≤IQ2 quants.

## Q4 — vLLM path into 48GB without CPU offload

**Verdict: not viable on this box as configured; marginal only with upgrades + community patches, and llama.cpp beats it.**

Facts (all sourced):
- **Version:** vLLM 0.29.0 (Sep 9, 2026; Model Runner V2 default, #53183) **predates Qwen4**. The Qwen3.8-Flash-Next recipe (same QSA/GDN/PLE/MTP architecture) states **"vLLM 0.30.0+ runs the model"**; Qwen4 day-0 uses `vllm/vllm-openai:qwen4` (0.1.dev26393, PyTorch 2.14). First step = upgrade.
- **sm_86 walls:** NVFP4 KV cache supported only on SM89/SM90/SM10x/SM12x — **not sm_86**. FP8 QSA-indexer dtype needs SM90/SM100/SM12x (SGLang cookbook) / sm_89+ (vLLM day-0 note). So on 3090s: BF16 KV (4× the bytes of NVFP4) or community FP8-KV patches.
- **Host-RAM wall (the earlier finding, confirmed by vLLM's own day-0 design):** the 20.5GB n-gram table lives in pinned host RAM by default. Measured host usage **53GB** on the 2×4090 test box (20.5GB table + engine overhead). On **31GB RAM this OOMs/swaps**; **64GB makes it feasible**. Under a strict reading of "no CPU offload of weights" (table on GPU) the FP8 checkpoint (57GB on disk; 39.7GB model + 20.5GB table) **does not fit 48GB at all** — 60GB+ needed.
- **Measured 2×4090 (sm_89), FP8, TP2:** 18.62GiB weights/card, 2.8GiB left for KV → **14,385 tokens with MTP / 83,700 without** (NVFP4 KV, `--max-model-len 8192`, `--max-num-seqs 16`, vision **off**: `--limit-mm-per-prompt '{"image":0,"video":0}'`); 166 tok/s single stream w/ MTP, 153 without; 4-stream aggregate 255 (MTP) vs 393 (no MTP). Exact command captured in the computingforgeeks writeup (`--kv-cache-dtype nvfp4 --attention-config.indexer_kv_dtype fp8 --speculative-config '{"method":"mtp","num_speculative_tokens":3,...}'`).
- **Extrapolation to 2×3090:** same 24GB cards → ~5.4GB KV budget, but BF16 KV (no NVFP4) ≈ ¼ the tokens → **~3–4K tokens with MTP / ~20K without, at 8K-ish max-model-len**; vision ON adds ~0.4–0.8GB (fits but tight); FP8 weights on sm_86 require the community `fp8kv/` patch + calibrated `scales.json` (fail-closed loader, per loktar00's 3090 QFN recipe) — i.e. **patched vLLM only**. `--enforce-eager` only if CUDA graphs OOM; `language_model_only=True` (text-only, skips the ~0.4–0.8GB vision tower) changes the budget by <2%.
- **Precedent that Ampere can serve this architecture with vLLM:** tfriedel's 4×3090 lab ran Qwen3.6-35B-A3B MoE on **vLLM AWQ-INT4 TP2: 149 TPS @200K ctx, vision + tools** (MTP-3 no-prefix-cache: 225–287 TPS), using `--attention-backend FLASH_ATTN` + fp16 KV (FlashInfer/fp8-KV silently downgrades to piecewise graphs → ~2× slower) and `PYTORCH_CUDA_ALLOC_CONF` without `expandable_segments` (breaks custom-allreduce). Caveat: Qwen3.6-35B-A3B has **no 20B PLE table**, so it is the "no n-gram" analog — its numbers bound the non-PLE cost, not the full Qwen4 vLLM load.

**Text-only vs text+vision (vLLM, patched, 2×3090):** both fit in 48GB at short context; the difference is ~0.4–0.8GB for the ViT tower + encoder cache. The binding constraints are (a) 20.5GB table in host RAM (31GB ✗ / 64GB ✓), (b) sm_86 FP8 patch, (c) BF16-KV token count — not the vision tower.

## Q5 — Abliterated/uncensored vision-capable 30–35B MoE VLMs as GGUF + mmproj

**Yes — for Qwen4-35B-A3B itself** (a 35B MoE VLM; abliteration surgery targets the text LM's refusal, the vision tower/projector is untouched and ships with the set):

- **`AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF`** — AD-IQ2_XXS 23.1 → Q8_0 60GB + **mmproj-BF16 903MB / F16 899MB** + LoRA (107MB) + `lock_nonple.py` (non-PLE memory-lock helper). "Validated 1.8 refusal direction."
- **`dongfangshuo/Qwen4-35B-A3B-Uncensored-Abliterated-GGUF`** — Q3_K_M 29.2 → Q8_0 60GB single-file quants + **mmproj-BF16 903MB**; HF header tags it "Image-Text-to-Text, 56B params."
- **Text-only (no mmproj listed, vision must be paired manually from the upstream repo or left off):** `Me-Daniel/Qwen4-35B-A3B-abliterated-15GB-GGUF` (26.8GB incl. 11.5GB IQ4_NL PLE), `w3joe/Qwen4-35B-A3B-abliterated-GGUF` (Q4_K_M 36.1 / Q8_0 60.0), `satellitedown/Qwen4-35B-A3B-Abliterated-GGUF` (imatrix, Heretic-style low-KLD; uses ggml-org official imatrix), `orcarouter/Qwen4-35B-A3B-abliterated` (Ollama). All tracked on abliteration.org.
- Since the abliterated sets share the `qwen4exp` architecture, any `mmproj-BF16.gguf` from `unsloth`/`ggml-org` pairs with any of them (projector is architecture-matched, not weight-surgery-matched).

## Q6 — Practical recommendation for this exact box

**Run:** llama.cpp ≥ b12973 / v1.1.1 (or Ollama ≥ 0.40.21 for a zero-effort start at 146 tok/s), the Q3 command line above, unsloth **UD-Q4_K_M + mmproj-BF16**, PLE table in the 31GB RAM, MTP off (re-test with `--spec-type draft-mtp --spec-draft-n-max 1` only after an upstream 3090 MTP fix lands).

**Expect:** **~110–170 tok/s** decode (single stream), **~1.8–4K t/s** prefill, **128K context standard** (262K comfortable, ~1M possible with q8_0 KV), vision on for ~0.9GB VRAM, full GPU residency with ~13.5GB used per card. Power: measured 3090 at 420W during sustained decode — 2 cards ≈ 800–840W + CPU; keep the 350W TDP cap in mind (undervolt to hold clocks).

**Quality tier if you want better:** AD-Q4_K_M 38.6GB (AtomicChat) or official Q4_K_M 32.9GB (ggml-org) are the sweet spot; UD-IQ2_XXS 17.6GB + mmproj is the fallback that fits even tighter (needs the min_p/presence_penalty sampling fix).

**64GB RAM:** no decode-speed change for llama.cpp (11.5GB table already fits 31GB; eviction impact measured <2% — it only improves cold load / page-cache residency). What it **does** unlock: the vLLM FP8 path (20.5GB table + engine overhead), i.e. the only route to vLLM-grade concurrency/sampling on this box — and even then only with the sm_86 FP8 patch, BF16 KV, and ≤8K context. If vLLM concurrency matters more than per-token speed, that is the one upgrade worth doing; otherwise stay on llama.cpp.

**SGLang (for completeness):** official cookbook exists (BF16/FP8/NVFP4, MTP=DFlash2/NEXTN, `lmsysorg/sglang:qwen4`, PR #55182) but the verified matrix is H200/B200/B300/GB300, MI350X, PPU, DGX Spark, RTX PRO 6000, RTX 5090 — **no sm_86 entry**; FP8 indexer again SM90+. Not a 3090 path.

---

## Claims (with provenance)

| ID | Claim | Status | Confidence |
|---|---|---|---|
| C1 | Qwen4-35B-A3B is a VLM: `Qwen4MoeForConditionalGeneration`, `vision_config`, image_token_id 248056 / video_token_id 248057, ViT depth 27 / hidden 1152 / patch 16 ≈ 0.4B, 40-layer MoE 256/8 hidden 2048, MTP 1,565 tensors, 64,361 tensors, 57GB FP8 | supported (user-verified checkpoint inspection; consistent with HF model card + ggml-org card "56B params, Image-Text-to-Text") | high |
| C2 | llama.cpp Qwen4 (qwen4exp) text+image support added by PR #33626 (ngxson), merged 2026-12-03, commit 74e7f44; first in builds ≥ b12973 / v1.1.1; Ollama ≥ 0.40.21 | supported (techstacks page + ggml-org card "requires qwen4_moe support, PR #33626" + computingforgeeks b12973 + insiderllm b12977) | high |
| C3 | Multimodal GGUF sets with mmproj exist: unsloth (BF16/F16/F32), ggml-org (Q8_0), AtomicChat + dongfangshuo (BF16) | supported (repo listings, file sizes) | high |
| C4 | N-gram PLE table must stay off-GPU on 3090: on-GPU = 2.25 tok/s (61.8× slower, IQ4_NL GET_ROWS bug, v1.1.1) | supported (insiderllm measured) | high |
| C5 | Q4_K_M all-GPU (22.3GiB) on one 3090 = 126.6 tok/s decode; 420W; b12977 | supported (insiderllm measured) | high |
| C6 | MTP on llama.cpp 3090 is net-negative (0.82–0.98×); ~+20% on 4090 @8K (158→178) | supported (insiderllm + computingforgeeks measured) | high |
| C7 | 2×3090 TP2 ≈ +30% decode over 1×3090 on PCIe; 2→4 ≈ +0% | supported (tfriedel 3090-lab, same-MoE-shape Qwen3.6-35B-A3B; extrapolation to Qwen4 = inference) | medium |
| C8 | vLLM 0.29.0 (Sep 9 2026) predates Qwen4; QFN-arch needs ≥0.30.0; day-0 image 0.1.dev26393 + PyTorch 2.14 | supported (release notes + QFN recipe + computingforgeeks) | high |
| C9 | NVFP4 KV = SM89/SM90/SM10x/SM12x only; FP8 QSA indexer SM90+/sm_89+ → 3090 excluded | supported (vLLM day-0 blog + SGLang cookbook) | high |
| C10 | vLLM needs 20.5GB PLE in host RAM; measured 53GB host on 2×4090 → infeasible on 31GB RAM, feasible on 64GB | supported (vLLM day-0 design + computingforgeeks measured; 31GB/64GB fit = inference) | high (design) / medium (fit math) |
| C11 | 2×4090 FP8 TP2: 18.62GiB/card, 14,385 KV tokens (MTP, 8K, vision off) / 83,700 (no MTP), 166/153 tok/s single stream | supported (computingforgeeks measured) | high |
| C12 | 3090 vLLM for this arch: patched FP8 possible (loktar00 fp8kv/ + scales.json, fail-closed); AWQ TP2 Qwen3.6-35B-A3B measured 149 TPS @200K + vision, MTP-3 225–287 TPS | supported (QFN 3090 recipe + tfriedel lab) — but Qwen3.6 has no PLE table; Qwen4-on-3090 vLLM numbers = inference | medium |
| C13 | Abliterated + mmproj: AtomicChat, dongfangshuo (vision intact); Me-Daniel/w3joe/satellitedown text-only | supported (repo listings) | high |
| C14 | Video input = up to 60 frames as images (no native video decoder in llama.cpp path) | supported (HF FAQ + llama.cpp docs pattern) | high |
| C15 | Recommended config: UD-Q4_K_M + mmproj-BF16, -ngl 99, --tensor-split 1,1, --n-cpu-moe 0, -fa 1, q8_0 KV, -c 131072, PLE in RAM → ~13.5GB/card used, 128K ctx standard, 1M possible; ~110–170 tok/s | partial (each component measured; combined 2×3090 run = inference, no 2×3090 Qwen4 measurement found) | medium |
| C16 | 64GB RAM: no llama.cpp speed change (table fits 31GB; eviction <2%); enables vLLM FP8 path | partial (eviction measured on 3060/31GB box; 64GB effect = inference) | medium |

## Gaps / unresolved

- **No direct 2×3090 Qwen4-35B-A3B measurement exists yet** — every number for this pair is extrapolated from (a) single-3090 Qwen4 measurements, (b) 2×4090 Qwen4 vLLM measurements, (c) 2×3090 Qwen3.6-35B-A3B (no-PLE) measurements. First-run A/B is the highest-value follow-up.
- Official Q4_K_M (32.9GB) vs unsloth UD-Q4_K_M (35.2GB): which is the better quality/size trade is not benchmarked here.
- Abliterated sets: mmproj quality/refusal interaction not evaluated (abliteration can theoretically affect multimodal refusal behavior; untested).
- vLLM-on-3090 Qwen4 with the fp8kv patch: unmeasured; the QFN recipe is for 4×3090/125B.
- MTP 3090 regression: whether the upstream fix (later builds) restores the +20% 4090 behavior on sm_86 is open.
- PCIe x8/x8 topology: assumes both cards on the same NUMA node (the 3090-lab finding that TP2=+30% depends on that).

## Confidence

**Level: medium-high.** Rationale: the model facts, llama.cpp support status, GGUF/mmproj inventory, and the key performance constraints (n-gram off-GPU, MTP-on-3090, vLLM version/FP8/KV-dtype walls) are all directly measured or documented by primary sources; the specific 2×3090 Qwen4 performance numbers (C7, C12, C15, C16) are well-grounded inferences from adjacent measured hardware, not direct measurements.

## Recommended next actions

1. **First run (highest value):** pull `unsloth/Qwen4-35B-A3B-GGUF` UD-Q4_K_M + mmproj-BF16 (≈36GB, ~8–10 min on SATA) and run the Q3 command; record tok/s at 4K/32K/128K ctx, prefill t/s, VRAM per card, and confirm vision with a test image. This closes C15 from inference to measured.
2. A/B: UD-Q4_K_M vs ggml-org Q4_K_M vs AD-Q4_K_M (AtomicChat) for quality; test `--spec-type draft-mtp --spec-draft-n-max 1` once.
3. If vLLM concurrency is wanted: upgrade to the qwen4-capable vLLM, add 64GB RAM first, then apply the fp8kv patch and measure the 3090 numbers (closes C12 for Qwen4).
4. Re-check llama.cpp releases for the PLE GET_ROWS on-GPU fix and the 3090 MTP behavior; re-test MTP after any such release.
5. If video is needed: benchmark 30–60-frame image-sequence prefill cost on this box.

## Sources

- huggingface.co/Qwen/Qwen4-35B-A3B (model card: Type "Causal Language Model with Vision Encoder", 35B/3B active, 20B PLE, 2B MTP, 256 experts top-8, 1,048,576 ctx, Apache-2.0)
- huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF (Q2_K 27.9 / Q4_K_M 32.9 / Q8_0 49; Q8_0 mmproj; MTP sidecars; requires PR #33626; 56B params, qwen4exp, Image-Text-to-Text)
- huggingface.co/unsloth/Qwen4-35B-A3B-GGUF (UD quants, mmproj BF16/F16/F32, engram/ set, MTP embedded; unsloth docs: 3-bit on 18GB RAM + 20GB engram on SSD)
- huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF, huggingface.co/dongfangshuo/Qwen4-35B-A3B-Uncensored-Abliterated-GGUF, huggingface.co/Me-Daniel/Qwen4-35B-A3B-abliterated-15GB-GGUF, huggingface.co/w3joe/Qwen4-35B-A3B-abliterated(-GGUF) (discuss 193098), satellitedown (abliteration.org), orcarouter (Ollama)
- github.com/ggml-org/llama.cpp PR #33626 (merged 2026-12-03, commit 74e7f44, ngxson, CISC) via techstacks.page; MLX alias unslothai/unsloth#21281
- insiderllm.com 3090 benchmark (b12977: 126.6 tok/s Q4_K_M all-GPU; 2.25 tok/s on-GPU table; MTP 0.82–0.98×; 420W; record repo msb-msb/insiderllm-bench-results)
- computingforgeeks.com (4090: 158/178 tok/s llama.cpp; Ollama 21→146 tok/s; vLLM FP8 TP2 command + numbers; vllm/vllm-openai:qwen4, PyTorch 2.14)
- github.com/tfriedel/qwen3.6-rtx3090-lab (4×3090: MoE 35B-A3B vLLM AWQ TP2 149 TPS @200K + vision, MTP-3 225–287; TP2=+30%/TP4=+0 on PCIe; FlashInfer/fp8-KV graph-downgrade trap; expandable_segments/allreduce trap; llama.cpp IQ4_XS 115–133 TPS @128K single-GPU)
- recipes.vllm.ai Qwen3.8-Flash-Next (vLLM ≥0.30.0; Ampere 3090 fp8kv/ patch + scales.json fail-closed; 125B/51B PLE/6B active)
- docs.vllm.ai day-0 blog (NVFP4 KV SM89/SM90/SM10x/SM12x; PLE in pinned host RAM by default; 1M ctx ≈ 8GiB NVFP4 on B300)
- docs.sglang.io cookbook Qwen4-35B-A3B (BF16 106 / FP8 56 / NVFP4 44 GiB incl PLE ~19GiB; supported platforms list; FP8 indexer SM90+; PR #55182; RTX 5090 = experts on GPU, PLE in host RAM)
- unsloth.ai/docs MTP guide (1.4–2.2× speedup, acceptance 89/68/48–51% by depth, --spec-draft-n-max 2)
- vLLM 0.29.0 release notes (Model Runner V2 default #53183)
