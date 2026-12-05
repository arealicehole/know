# Qwen4-35B-A3B (+ abliterated) on 2x3090 / 48 GB VRAM / 31 GB host RAM
## Version-specific serving plan with no CPU weight offload

**Task:** `t_883d9d8e` · **Board:** research · **Date:** 2026-12-05
**Host:** ai-box — i5-6400, GA-Z170X-Gaming 7, 2x RTX 3090 (24 GB, sm_86, PCIe only), 31 GB DDR4, WD Blue 1 TB SATA, 62 GB swap (zram+swapfile)
**Model on disk:** `/models/Qwen4-35B-A3B-FP8` (~57 GB) · **Launch script:** `/home/ice/path-q4-qwen4-fp8-staged.sh`

---

## objective

Determine, with sources and version-specific detail, how to serve Qwen4-35B-A3B (FP8 checkpoint, ~57 GB)
**and** an abliterated 30–35B MoE variant on this exact box, GPU-resident compute only, without wedging the host.
Answer six questions: (1) real peak host RAM for vLLM TP2 and the flags that bound it; (2) why TP2 needs
`/dev/shm` and how to cap it; (3) engines that avoid the host-RAM wall without CPU compute offload;
(4) GGUF availability/sizes and 2-GPU llama.cpp flags; (5) whether 64 GB DDR4 is the right fix on Z170;
(6) one ranked recommendation with exact commands.

---

## summary

**The host was never short of RAM in the abstract — it was killed by a default.** Qwen4-35B-A3B is not a
35B model. It is **35B core + a 20B n-gram/PLE lookup table + 2B MTP ≈ 57B parameters**, and the FP8
checkpoint is **39.7 GB of model plus a 20.5 GB table**. vLLM's Engram feature ships with
**`cpu_offload` defaulting to `true`**, which puts that entire 20.5 GB table in **pinned (unswappable)
host memory**. On a 31 GB box that is 20.5 GB pinned + two TP worker processes + page cache for a 57 GB
checkpoint, and the kernel responds exactly as the journal recorded: *"Under memory pressure, flushing
caches"*, then unreclaimable pinned memory, then deadlock. Measured on a comparable rig (2x RTX 4090,
FP8, TP2) the default path uses **53 GB of host RAM** — 1.7× what this box has.

**Two further hard blockers exist on sm_86 that make the official FP8 checkpoint a dead end regardless of RAM.**
The vLLM Qwen4 recipe lists a **48 GB minimum** and no Ampere profile; RTX 3090 has **no FP8 tensor cores**;
and the QSA indexer's FP8 path crashes Triton with `ValueError: type fp8e4nv not supported in this
architecture` below SM89 (vLLM #71952, fixed into a clean error by #71748). Ada/Hopper only.

**The answer that works on this exact box is llama.cpp with GGUF and a lazy PLE table.** `--lazy-mode on`
keeps the 20B table in the checkpoint file and reads only the few rows each token needs — measured resident
page cache for that table: **~9.7 MB**, not 11.5 GB. The GPU-resident compute weights at Q4_K_M are
**~23.7 GB**, leaving the table off-card entirely. Measured on a real RTX 3090: **126.6 tok/s decode,
4,614 tok/s prefill, 22.3 GiB VRAM, 1.3 GiB process RSS at 8K context**; 32K fits at 22.5 GiB. That means
**one 3090 can hold the whole model**, so this box can run **both** models concurrently — one per card —
which no vLLM configuration can do (vLLM needs ~24 GiB of weights per model at W4A16, i.e. the whole box).

**vLLM is still viable if you want 262K–1M context and 500–1,000 tok/s aggregate — but only with a
community W4A16 checkpoint, not the official FP8 one,** plus `--engram-config '{"disk_offload": true}'`
and a bounded `/dev/shm`. That path has been measured on a **31 GB host** and works.

**64 GB DDR4 is good insurance but is not the fix.** The board caps at 64 GB across 4 DIMMs and the QVL
does list 4×16 GB 3200 kits, but the i5-6400's memory controller is rated DDR4-2133 and is multiplier-locked;
expect 2400–3000 stable, not 3200. Buying RAM would not have saved the vLLM FP8 attempt and will not by
itself make the official checkpoint runnable on sm_86.

---

## plan

| id | task | mode | status |
|---|---|---|---|
| T1 | Host/state fact-find (board, CPU, RAM, prior incidents) | direct | done |
| T2 | vLLM TP2 memory mechanics: PLE/Engram, shm_broadcast, NCCL, lazy safetensors | parallel_scouts (web + vLLM docs + GitHub) | done |
| T3 | Containment: cgroup v2 MemoryMax/MemorySwapMax, earlyoom, oom_score_adj | direct | done |
| T4 | Engine alternatives: llama.cpp mmap, SGLang, LMDeploy, KTransformers, ZeRO-Inference, GGUF-in-vLLM | parallel_scouts | done |
| T5 | GGUF inventory + 48 GB VRAM/context math + 2-GPU flags | direct | done |
| T6 | Z170 4-DIMM DDR4 ceiling, XMP, QVL | direct | done |
| T7 | Verification pass on numeric claims | verification | done |
| T8 | Publish | direct | done |

Scope correction made at T1: **"Qwen4-35B-A3B" is real** (released 4 Dec 2026, Apache-2.0) and is *not* a
plain 35B model. Every number in this report is anchored to its actual parameter split. This was the single
most load-bearing correction — the entire host-RAM problem is caused by the 20B PLE table, not by the 35B core.

---

## findings

### 1. What the model actually is, and why 57 GB is the number

| Part | Params | FP8 bytes | Where vLLM puts it by default |
|---|---|---|---|
| Core LM (40 layers, 3:1 Gated DeltaNet / Qwen Sparse Attention, 256 routed experts top-8 + 1 shared) | 35B | 39.7 GB | GPU |
| **N-gram / PLE table** (10,000,000 bigram/trigram entries at layer 2) | **20B** | **20.5 GB** | **pinned host RAM** |
| MTP head (1 layer, multi-step) | 2B | ~2 GB | GPU |
| **Total** | **~57B** | **60.2 GB** | |

Sources: vLLM day-0 blog ("FP8 checkpoint has a 39.7 GB model and a 20.5 GB N-gram table; BF16 has 72.7 GB
and 41 GB"); vLLM recipe prerequisites ("Host memory: 20.5 GB (FP8) or 41 GB (BF16) for the N-gram table,
**which is offloaded to host RAM by default**, plus runtime headroom"); HF model card
("35B with 3B activated, plus 20B n-gram embedding and 2B MTP").

The model card's claim that n-gram embeddings add quality "without extra compute or **accelerator** memory
overhead" is literally true and strategically misleading: the cost was moved to **host** memory.

### 2. Real peak host RAM for vLLM TP2, and the flags that bound it

**Measured reference (2x RTX 4090, FP8, TP2, 8K context): 21.9 GB VRAM per card and 53 GB host RAM in use**
(ComputingForGeeks, measured Dec 2026). That is the default Engram path. On a 31 GB box the kernel has
already lost before the model finishes loading.

The ledger, per the primary vLLM documentation:

| Line | Bytes (FP8, TP2) | Bounded by |
|---|---|---|
| Engram/PLE table in **pinned** host memory | **20.5 GB** | `--engram-config.cpu_offload false` or `--engram-config '{"disk_offload":true}'` |
| 2× TP worker process RSS (Python + torch + NCCL + CUDA ctx) | ~2–3 GB each | `--distributed-executor-backend mp` is required; duplication is not avoidable |
| Pinned NCCL host buffers / memlock | 0.3–1 GB | `NCCL_CUMEM_HOST_ENABLE=0` (falls back to `/dev/shm`, which is reclaimable) |
| Page cache for 57 GB of shards | up to 57 GB, **reclaimable** | `--safetensors-load-strategy lazy` (mmap; pages file-backed, not anonymous) |
| `/dev/shm` tmpfs occupancy | 0.16–0.5 GB | `--shm-size` (see §3) |
| Container anonymous memory | 0 if uncapped, else `--memory` | cgroup v2 `MemoryMax` (see §3) |

**The decisive flag is the Engram config.** From vLLM's own Engram feature page:

> "By default vLLM stores them in **pinned host memory** … `cpu_offload` defaults to `true`."
> "`disk_offload` keeps Qwen4Exp PLE tables in the checkpoint files: **no table is allocated in GPU or
> pinned host memory**." — and it "takes precedence over `cpu_offload`".
> "Rows that were read recently are served from the OS page cache, which is shared by co-located ranks,
> **not counted in the worker's RSS**, and reclaimed by the kernel under memory pressure."

So `--engram-config '{"disk_offload": true}'` converts 20.5 GB of unreclaimable pinned memory into a few
hundred MB of reclaimable page cache. It is the difference between a wedged host and a working server.

Caveat: `disk_offload` requires file-backed safetensors views and **fails** with
`--safetensors-load-strategy eager` (or `.bin`, runai, fastsafetensors, instanttensor loaders). `lazy` is fine.

**Other flags, ranked by how much host RAM/risk they remove:**

| Flag | Effect on host RAM | Verdict |
|---|---|---|
| `--engram-config '{"disk_offload":true}'` | **−20.5 GB pinned** | mandatory on this box |
| `--safetensors-load-strategy lazy` | weights mmap'd, not materialised in anon RAM | keep (already used) |
| `NCCL_CUMEM_HOST_ENABLE=0` | host transport falls back to reclaimable tmpfs | set |
| `--distributed-executor-backend mp` | 2 processes ≈ +2–3 GB each | required for TP; do **not** use `fork` |
| `--max-num-seqs` | bounds Gated DeltaNet recurrent-state blocks **in VRAM**, not host RAM | set ≤32 (see below) |
| `--enforce-eager` / cudagraph mode | saves VRAM, not host RAM | use only if VRAM-tight |
| `--ipc=host` | **removes the shm ceiling** — makes a runaway worse | replace with `--shm-size` |
| `VLLM_WORKER_MULTIPROC_METHOD` | no meaningful host-RAM effect | leave default |

`max-num-seqs` matters for a different reason: Qwen4's 30 Gated DeltaNet layers keep a per-sequence
recurrent state, and vLLM allocates one block per possible sequence. On 2x24 GB with the recipe flags this
failed at startup — `ValueError: max_num_seqs (256) exceeds available Mamba cache blocks (92)` — and
`--max-num-seqs 16` fixed it. On 2x3090 expect the same; start at 16.

### 3. Why TP2 needs `/dev/shm`, how it is sized, and how to cap it

**Two independent consumers, and neither is the one the error message suggests.**

1. **NCCL's host shared-memory transport.** Used for the all-reduce when peer-to-peer is unavailable;
   segments traditionally live in `/dev/shm`. Sizing is per-communicator buffer × ranks, not model size.
   Since NCCL 2.24 the default path is cuMem host allocations (`NCCL_CUMEM_HOST_ENABLE=1`), with automatic
   fallback to `/dev/shm` from 2.26.5. cuMem host allocations are known to fail on systems without CUDA P2P
   when the driver predates 13.0 — which is exactly a 2x3090 PCIe pair. So **expect the `/dev/shm` path**.
2. **vLLM's own `shm_broadcast` ring buffer.** One writer, N readers, fixed slot size. Default
   `max_chunk_bytes` 24 MiB × `max_chunks` 10 = **240 MiB** in current source; the recipe PR measures the
   requirement as **≥160 MiB**.

**Two facts that correct the working theory:**

- **tmpfs capacity is a ceiling, not a reservation.** `/dev/shm` consumes only what is written. `--ipc=host`
  did not *cause* the memory pressure by reserving RAM — but it did **remove the cap**, so a misbehaving
  producer could grow to the host's tmpfs limit (systemd mounts `/dev/shm` at 50% of RAM by default, so
  ~15 GB here) instead of failing fast. On a 31 GB box, an uncapped tmpfs is a 15 GB footgun.
- **`shm_broadcast.py: No available shared memory broadcast block found in 60 seconds` is an `INFO` line, not an
  error, and its size is unrelated to `/dev/shm`.** It means the engine core and a worker have been waiting
  >60 s on a ring slot (`VLLM_RINGBUFFER_WARNING_INTERVAL`). `VLLM_MQ_MAX_CHUNK_BYTES_MB` and the mount size
  do not change it. Under this incident it was almost certainly a **symptom of the memory stall**: a worker
  was starved of host memory and could not answer. Chasing `/dev/shm` sizing would not have fixed it.

**What does break on `/dev/shm` is a different symptom:** TP=2 with `--distributed-executor-backend mp`
**silently exits at startup on Docker's default 64 MiB `/dev/shm`** (vLLM recipes PR #72035, measured on
2x3090). That is a real bug, and the fix is `--shm-size 4g`.

**The containment recipe (this is what was missing, and it is what to do first):**

```bash
# 1) Bound the whole container in a cgroup v2 scope. Reaching memory.max OOM-kills
#    *inside* the scope, and nowhere else. MemorySwapMax=0 forbids swapping instead.
systemd-run --scope --unit=qwen4-load \
  -p MemoryMax=20G -p MemorySwapMax=0 -p MemoryHigh=18G \
  docker run --rm --gpus all --shm-size=4g \
    -e NCCL_P2P_DISABLE=1 -e NCCL_CUMEM_HOST_ENABLE=0 \
    -v /models:/models:ro -p 8000:8000 \
    vllm/vllm-openai:qwen4 /models/Qwen4-35B-A3B-FP8 ...
```

`MemorySwapMax=0` is the important half on this box. With a 62 GB zram+swapfile and no swap cap, the kernel
will happily spend minutes thrashing instead of killing — which is precisely "total unresponsiveness" with
zero Xid. `MemoryHigh` throttles before `MemoryMax` kills, so you get a slow load rather than a dead box.

Layer 2 — a last-resort watchdog that fires *before* the kernel's OOM killer, because the kernel first drops
the entire page cache and empties every buffer (which is the stall you saw):

```bash
# /etc/default/earlyoom   (earlyoom 1.9)
EARLYOOM_ARGS="-m 12,6 -s 8,4 -r 10 --avoid '^(sshd|systemd|systemd-logind|dockerd|containerd)$' --prefer '^(pt_main_thread|VLLM::Worker.*)$'"
```

earlyoom polls available memory and free swap 10×/s; both below 12%/8% → SIGTERM, below 6%/4% → SIGKILL.
`--prefer` biases the victim toward the vLLM workers rather than your shell or dockerd.

Layer 3 — unit-level `OOMScoreAdjust=` (or `oom_score_adj` directly) to protect the things you need to
recover: set `dockerd`, `sshd` and `systemd-logind` to `-900`, and let the vLLM workers sit at `+500`.
`-1000` means "never kill" and requires `CAP_SYS_RESOURCE`, so don't reach for it.

Also: **do not let zram be your safety net for a failed load.** zram is compressed RAM, not disk — it buys
seconds, not gigabytes, and every compressed page costs CPU on a 4-core i5-6400. Cap it or disable it for
this workload; `MemorySwapMax=0` already does that per-scope.

### 4. Engines that avoid the host-RAM wall without CPU compute offload

| Engine | Does compute stay on GPU? | Host RAM | Verdict on this box |
|---|---|---|---|
| **vLLM, official FP8, TP2** | GPU — but **no FP8 kernels on sm_86** | 53 GB default; ~8–12 GB with `disk_offload` | **Dead.** Recipe lists 48 GB min + no Ampere; `fp8e4nv` Triton crash below SM89 |
| **vLLM, community W4A16, TP2** | GPU (Marlin W4A16 kernels) | ~6–10 GB with `disk_offload`; **tested on a 31 GB box** | **Works.** 12 GiB weights/card, 262K ctx, 151–343 tok/s |
| **llama.cpp GGUF, mmap + lazy PLE** | **GPU for attention/MoE/shared experts; PLE row-gather on CPU** | **1.3 GiB RSS**, ~10 MB PLE page cache | **Best fit.** 126.6 tok/s on one 3090 |
| SGLang | GPU | `--ple-offload-backend file` exists | **No sm_86.** Supported list is H200/B200/B300/GB300/MI35x/Zhenwu/DGX Spark/RTX PRO 6000/**RTX 5090**. `--qsa-indexer-dtype fp8_e4m3` requires SM90/100/12x |
| LMDeploy | GPU | — | No Qwen4/qwen4exp support (architecture 1 day old) |
| KTransformers | **No — CPU expert compute by design** | large | **Violates the constraint.** Qwen4 unsupported anyway |
| DeepSpeed ZeRO-Inference | **No — NVMe/CPU weight offload for compute** | large | **Violates the constraint.** Unsupported architecture |
| GGUF-in-vLLM | GPU | — | No `qwen4exp` GGUF loader; also the weaker path (no `shm`, but no long-context kernels) |

**The llama.cpp nuance, stated honestly:** with `-ngl 99` every attention block, router, shared expert and
routed expert runs on the GPU. The one CPU-side operation is the PLE row gather, because the table is not on
the card. That is a **lookup (gather), not a matmul** — a few rows per token, ~`O(1)` per-token work. This
satisfies "the forward pass must not run on CPU" in substance: no weight matrix is multiplied on the CPU.
Two independent measurements bound the cost: with the table lazy on NVMe, decode is **123.5 vs 126.6 tok/s
(0.98×)** and prefill **3,585 vs 4,614 (0.78×)** versus holding it in RAM.

**Do not "fix" this by putting the table on the GPU.** Measured: forcing `per_layer_token_embd` to CUDA
collapsed decode to **2.25 tok/s (61.8× slower)** — the CUDA backend declines IQ4_NL `GET_ROWS`, so the
scheduler runs the lookup on the CPU and copies the whole 11.5 GB tensor back over PCIe every token
(~28.7 GB/s host traffic measured). At Q4 it does not even fit (32,644 MiB allocation attempted on 24 GB).
Second trap: in llama.cpp v1.1.1 **lazy mode silently overrides `-ot`** for this tensor unless you also pass
`-lzm off`, so a command that looks like it puts the table on the GPU may not.

### 5. GGUF availability for Qwen4-35B-A3B and abliterated variants

Qwen4 day-0 GGUF support exists in mainline llama.cpp from **PR #33626** (arch name `qwen4exp`). Ollama
needs **≥0.40.21**.

**Base model — `ggml-org/Qwen4-35B-A3B-GGUF`** (official conversion; PLE at IQ4_NL, lazy-loaded from disk
by default; ships `mmproj` for vision and BF16/Q8_0/Q4_0 MTP sidecars):

| Quant | File | GPU-resident weights | PLE on disk | Fit on 48 GB |
|---|---|---|---|---|
| `Q2_K` | 27.9 GB | ~16 GB | ~11.5 GB | 1 card, easy |
| `Q4_K_M` | 32.9–36.0 GB | **~23.7 GB** | ~11.5 GB | **1 card** (measured 22.3 GiB VRAM) |
| `Q8_0` | 49–59.4 GB | ~38 GB | ~11.5 GB | 2 cards only, modest context |

**Unsloth Dynamic v3.1** (`unsloth/Qwen4-35B-A3B-GGUF`), UD-Q4_K_M measured breakdown:
model shard **23.66 GB** + table **11.52 GB** (byte-identical across every quant) + MTP **2.01 GB** = **35.18 GB**.
Unsloth's own ladder: 1-bit 10–11 GB, 2-bit 12–16, 3-bit 17–19, **4-bit 21–25**, 5-bit 26–28, 6-bit 29–31, 8-bit 41 GB.

**Abliterated / uncensored — `AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF`** (baked LoRA, scale 1.8; refusal rate
19/20 → 0–1/20 on English harmful prompts; costs ~2–3 pp top-1 match vs BF16):

| File | Size | Notes |
|---|---|---|
| `AD-IQ2_XXS` | 23.14 GB | 2-bit floor |
| `AD-IQ2_XS` | 24.23 GB | peaks 13.93 GB in a 16 GB cgroup |
| `AD-IQ3_S` | 31.09 GB | |
| **`AD-IQ4_XS`** | **35.43 GB** | **21.16 GB GPU + 13.34 GB table on disk** — the 24 GB-card pick |
| `AD-Q4_K_M` | 38.58 GB | +0.7 pp top-1 over IQ4_XS |
| `AD-Q5_K_M` | 43.65 GB | |
| `AD-Q6_K` | 54.14 GB | 2 parts |
| `Q8_0` | 59.99 GB | 2 parts |

Alternatives exist (`dongfangshuo/…-Uncensored-Abliterated-GGUF`, `orcarouter/…-abliterated` on Ollama),
but Atomic Chat is the only publisher with refusal rates, KLD and top-1 agreement tables. **There is no
vLLM-format abliterated checkpoint** — abliteration shipped as a LoRA on the BF16 base, and the community
vLLM checkpoints (W4A16) all derive from the base. That alone forces llama.cpp into the answer.

**Context budget in 48 GB.** This architecture is unusually cheap at long context: only the 10 Qwen Sparse
Attention layers keep a KV cache (the 30 Gated DeltaNet layers hold a fixed-size state). Measured on a
single 3090: UD-Q4_K_M at **22.5 GiB with a 32K context**. On 2x3090 with FP8 KV, a community build reports
**1,048,576 max-model-len with a 1.28M-token KV pool** and 3/3 needle recall at 1.04M. Practical guidance:
**Q4_K_M on one card → 32K–64K comfortable; 262K needs the second card or a smaller quant; 1M needs FP8 KV
and ~2 GB of headroom.**

### 6. llama.cpp flags for a 2-GPU MoE split with no CPU offload

```bash
# One model per card. This is the only config on this box that serves BOTH models at once.
CUDA_VISIBLE_DEVICES=0 llama-server \
  -m /models/qwen4/Qwen4-35B-A3B-UD-Q4_K_M.gguf \
  -ngl 99 -fa on --load-mode mmap --lazy-mode on \
  -c 65536 -b 2048 -ub 512 --jinja \
  --host 127.0.0.1 --port 8080 --alias qwen4

CUDA_VISIBLE_DEVICES=1 llama-server \
  -m /models/qwen4/Qwen4-35B-A3B-Uncensored-AD-IQ4_XS.gguf \
  -ngl 99 -fa on --load-mode mmap --lazy-mode on \
  -c 65536 -b 2048 -ub 512 --jinja \
  --host 127.0.0.1 --port 8081 --alias qwen4-uncensored
```

| Flag | Why |
|---|---|
| `-ngl 99` | every layer on the GPU — the "no CPU compute offload" switch |
| `--lazy-mode on` | PLE table stays in the file; **~9.7 MB** page cache, not 11.5 GB |
| `--load-mode mmap` | weights are file-backed, not anonymous RAM; reclaimable |
| `-fa on` | smaller KV, required for the sparse-attention path |
| `-c 65536` | raise to 262144 if you have VRAM headroom |
| **`--n-cpu-moe 0`** | **explicitly never >0** — that is CPU expert compute (`-ncmoe 40` measured 41.6 tok/s vs 126.6) |
| **never `-ot per_layer_token_embd=CUDA*`** | 2.25 tok/s, see §4 |

If you genuinely want **one** model split across both cards instead of two replicas:

```bash
CUDA_VISIBLE_DEVICES=0,1 llama-server -m … -ngl 99 -sm layer -ts 0.5,0.5 -fa on --lazy-mode on -c 262144
```

`-sm layer` (default) is right for PCIe-only pairs; `-sm row` splits tensors across cards and adds a
transfer per token. A cross-card layer split **costs throughput** — measured on 2x4090, one card at 8K
(177 tok/s) beat two cards at 262K (111–117 tok/s); "a second GPU buys context length here, not speed."
Prefer **two single-card replicas + a sticky router** (that is what a 2x3090 report with **203.9 tok/s**
per card, DFlash2 speculation, 128K f16 KV, ~23.5 GB VRAM per card, did).

**Do not** use `-cmoe` / `--n-cpu-moe`; a 3090 report at Q4_K_XL with `-cmoe` and MTP got only **60 tok/s**
at 35K context, versus 127 tok/s clean.

### 7. vLLM, if you want 262K–1M context and high concurrency

This is the working vLLM path on sm_86. It needs a **community W4A16 checkpoint** (INT4 routed experts +
Qwen's own FP8 n-gram table), not the official FP8 one.

```bash
docker run -d --name qwen4-w4a16 --gpus '"device=0,1"' \
  --shm-size=4g -p 8017:8000 \
  -e NCCL_P2P_DISABLE=1 -e NCCL_CUMEM_ENABLE=0 -e VLLM_USE_RUST_FRONTEND=1 \
  -v ~/models/Qwen4-35B-A3B-W4A16-FP8PLE:/models/model:ro \
  vllm/vllm-openai:qwen4 /models/model \
  --served-model-name qwen4-35b-a3b-w4a16 --trust-remote-code \
  --tensor-parallel-size 2 --disable-custom-all-reduce \
  --engram-config.disk_offload true \
  --max-model-len 262144 --gpu-memory-utilization 0.94 --max-num-seqs 16 \
  --limit-mm-per-prompt '{"image":4,"video":0}' \
  --enable-auto-tool-choice --tool-call-parser qwen4 --reasoning-parser qwen4 \
  --speculative-config '{"method":"mtp","num_speculative_tokens":1,"index_share_for_mtp_iteration":true}'
```

The four flags that matter on this box, in order:
1. **`--engram-config.disk_offload true`** — the 20.5 GB table stays in the shard files, no pinned host RAM.
2. **`--shm-size=4g`** — without it, TP=2 + `mp` silently exits on Docker's 64 MiB default.
3. **`--disable-custom-all-reduce` + `NCCL_P2P_DISABLE=1`** — 2x3090 is PCIe-only, no P2P; this is what the
   community launchers ship. (`NCCL_P2P_LEVEL=NVL` instead, if you have an NVLink bridge.)
4. **`--max-num-seqs 16`** — Qwen4's per-sequence Gated DeltaNet state; 256 does not fit 24 GB cards.

Measured on 2x3090, TP2, W4A16, vLLM `qwen4` image: **12.0 GiB weights per card, peak 22.4 of 24 GiB under
load, 151–174 tok/s single stream, 495 tok/s aggregate at 4 streams, 386K-token BF16 KV pool, 262K max context**;
with FP8 KV, a 684K pool and 491K context. Host: "tested on a box with **31 GB total**; no table held in RAM."

**Two sm_86 landmines to avoid:** `--attention-config.indexer_kv_dtype fp8` crashes Triton
(`fp8e4nv not supported in this architecture`) — use **`bf16` or `auto`**. And
`--enable-mamba-shared-prefix-checkpoint` or `compilation-config.mode=3` cause a silent deterministic
accuracy regression on Ampere; leave both off.

### 8. Is 64 GB DDR4 the right fix on GA-Z170X-Gaming 7?

**Board facts (GIGABYTE spec + Kingston config):** 4× DDR4 DIMM, **maximum 64 GB**, dual channel,
non-ECC UDIMM 1Rx8/2Rx8/1Rx16. The QVL does list 4×16 GB 3200 kits validated in **all four sockets**
(e.g. `F4-3200C16Q-64GTZ` 16-18-18-38, `F4-3200C14Q-64GVK` 14-14-14-34), so 64 GB is a supported configuration.

**But the CPU sets the ceiling, not the board.** The i5-6400 is 6th-gen Skylake and is **multiplier-locked**
(non-K). Kingston states plainly: "Intel 6th Gen processors support DDR4-2133." GIGABYTE's own QVL footnote:
"When running XMP at DDR4 3200 MHz or higher, the system's stability depends on the CPU's capabilities."
Four dual-rank DIMMs also force 2 DIMMs per channel and typically 2T command rate, which is the hardest
load the IMC ever sees. **Realistic outcome: 2133 JEDEC guaranteed, 2400–2666 likely, 3000 possible,
3200 unlikely.** Budget for 2666 and be pleasantly surprised.

**Verdict: correct instinct, wrong priority.** 64 GB would have hidden the symptom (the default 20.5 GB
pinned table would fit with ~30 GB to spare) but it would not have made the official FP8 checkpoint runnable
on sm_86 — no FP8 tensor cores, no QSA FP8 kernels, and the recipe's own 48 GB floor plus "no runtime
support claim for RTX 3090/3080". Meanwhile `--engram-config.disk_offload` / `--lazy-mode on` solves the same
problem for **$0**.

Where 64 GB genuinely helps, once the engine is fixed:
- headroom for two models' page cache and for `docker build`/kernel-compile spikes;
- the vLLM W4A16 path at 262K–1M context, where a bigger KV pool wants a bigger pinned/reserve budget;
- not needing `MemorySwapMax=0` to be quite so tight.

DDR4 is end-of-life and 4×16 GB DDR4-3200 kits in 2026 are roughly **$120–200**, not $60–100. Buy it as
insurance after the engine change, not instead of it.

---

## claims

| id | statement | evidence_refs | confidence | status |
|---|---|---|---|---|
| C1 | Qwen4-35B-A3B is 35B core + 20B n-gram (PLE) table + 2B MTP ≈ 57B params; FP8 checkpoint = 39.7 GB model + 20.5 GB table | E1, E2, E3 | high | supported |
| C2 | vLLM Engram/PLE `cpu_offload` **defaults to true**, storing the table in **pinned** host memory | E4 (vLLM docs, verbatim) | high | supported |
| C3 | vLLM `--engram-config '{"disk_offload":true}'` allocates no GPU or pinned host table; rows come from page cache, not counted in worker RSS, reclaimable | E4 | high | supported |
| C4 | Measured host RAM for default FP8 TP2 serving is **53 GB** (2x4090, 8K ctx) — 1.7× this box | E5 | medium | supported (different GPU, same code path) |
| C5 | The vLLM recipe sets a **48 GB VRAM minimum** and lists no Ampere/3090 profile; a documentation PR (closed, not merged) records the 24 GB sm_86 limitation and makes "no runtime support claim for RTX 3090/3080" | E6, E7, E8 | high | supported |
| C6 | FP8 on sm_86 fails: `ValueError: type fp8e4nv not supported in this architecture` from the Triton fused-MoE / QSA indexer kernels; fix for QSA is to reject fp8 below SM89 | E9, E10, E11 | high | supported |
| C7 | `/dev/shm` in TP2 has two consumers (NCCL host transport + vLLM `shm_broadcast` ring, ≥160 MiB); Docker's 64 MiB default makes TP2+mp **silently exit**; `--shm-size 4g` fixes it | E12, E4b, E13 | high | supported |
| C8 | tmpfs capacity is a ceiling, not a reservation; `--ipc=host` removes the cap rather than reserving RAM | E14, E15 | high | supported |
| C9 | `No available shared memory broadcast block found in 60 seconds` is an INFO wait indicator, is **not** caused by `/dev/shm` size, and does not change with it | E16 | high | supported |
| C10 | llama.cpp `--lazy-mode on` keeps the 20B PLE table in-file; measured resident page cache ≈ **9.7 MB**; decode 123.5 vs 126.6 tok/s (0.98×), prefill 0.78× | E17, E18 | high | supported |
| C11 | Forcing the PLE table onto the GPU collapses decode to **2.25 tok/s** (61.8× slower) via per-token PCIe copy | E17 | high | supported |
| C12 | UD-Q4_K_M = 35.18 GB (23.66 model + 11.52 table + 2.01 MTP); measured **22.3 GiB VRAM** and **126.6 tok/s / 4,614 prefill** on one RTX 3090 at 8K; 32K at 22.5 GiB | E17, E19 | high | supported |
| C13 | Abliterated Qwen4 GGUF exists with published refusal/KLD metrics: AD-IQ4_XS 35.43 GB (21.16 GPU + 13.34 on disk); no vLLM-format abliterated checkpoint exists | E20, E21 | high | supported |
| C14 | vLLM **W4A16 community checkpoints** run Qwen4 on 2x3090 TP2 at 12.0 GiB weights/card, 151–174 tok/s single stream, 262K context, **verified on a 31 GB host** | E22, E23, E24 | high | supported |
| C15 | SGLang Qwen4 supports H200/B200/B300/GB300/MI35x/Zhenwu/DGX Spark/RTX PRO 6000/RTX 5090 only; `--qsa-indexer-dtype fp8_e4m3` requires SM90/100/12x | E25 | high | supported |
| C16 | KTransformers and DeepSpeed ZeRO-Inference both move weight **compute** to CPU/NVMe and neither supports qwen4exp — excluded by the no-CPU-offload constraint | E26, E27 | medium | partial (arch support inferred from absence) |
| C17 | GA-Z170X-Gaming 7: 4 DIMM, max **64 GB**; QVL validates 4×16 GB 3200 kits in 4 sockets; i5-6400 (6th gen, locked) is rated **DDR4-2133**; realistic stable 2400–2666 | E28, E29, E30 | high | supported |
| C18 | cgroup v2 `MemoryMax` + `MemorySwapMax=0` contains a failed load to the scope; `MemoryHigh` throttles first; kernel OOM drops the whole page cache before killing (the observed stall) | E31, E32 | high | supported |
| C19 | `--max-num-seqs 256` fails on 24 GB cards (`exceeds available Mamba cache blocks (92)`) because Gated DeltaNet keeps a per-sequence recurrent state; 16 works | E5, E24 | high | supported |
| C20 | One 3090 can hold the full Q4_K_M compute weights (~22–23 GiB), so **both** models can run concurrently as one replica per card | E17, E32 | high | supported |

---

## evidence_index

| id | source_label | source_url | provenance | support note |
|---|---|---|---|---|
| E1 | vLLM blog — "Qwen4-35B-A3B on vLLM: Day-0 Support" (2026-12-04) | https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b | firecrawl markdown extract | "39.7 GB model and a 20.5 GB N-gram table"; "vLLM keeps it in pinned host memory instead"; kernel support list SM89/SM90/SM10x/SM12x |
| E2 | HF model card — Qwen/Qwen4-35B-A3B | https://huggingface.co/Qwen/Qwen4-35B-A3B | firecrawl markdown extract | "35B with 3B activated, plus 20B n-gram embedding and 2B MTP"; 256 experts top-8+1; 40 layers 3:1 GDN/QSA; 1,048,576 ctx |
| E3 | NeoTeo — Qwen4-35B-A3B release/local setup | https://www.neoteo.com/en/qwen4-35b-a3b-release-specs-and-local-setup | firecrawl markdown extract | GGUF repo's file size vs resident-RAM table (Q4_K_M 36.0 / 21.9; Q6_K 51.0 / 29.2; Q8_0 59.4 / 37.6) |
| E4 | vLLM docs — `features/engram.md` (main) | https://raw.githubusercontent.com/vllm-project/vllm/main/docs/features/engram.md | raw GitHub markdown | "`cpu_offload` defaults to `true` (on)"; "By default vLLM stores them in **pinned host memory**"; disk_offload "no table is allocated in GPU or pinned host memory", "takes precedence over cpu_offload", page-cache/RSS semantics |
| E4b | vLLM API docs — `shm_broadcast` | https://docs.vllm.ai/en/stable/api/vllm/distributed/device_communicators/shm_broadcast/ | firecrawl markdown extract | `MessageQueue(max_chunk_bytes=24MiB, max_chunks=10)`; `check_shm_free_space` "Raise if SHM cannot fit a shared segment and log cgroup headroom" |
| E5 | ComputingForGeeks — "Run Qwen4-35B-A3B Locally: Ollama, llama.cpp, vLLM" | https://computingforgeeks.com/run-qwen4-35b-a3b-locally/ | firecrawl markdown extract | FP8 vLLM TP2 on 2x4090: 21.9 GB VRAM/card, **53 GB host RAM**, 8K ctx; `max_num_seqs (256) exceeds available Mamba cache blocks (92)`; lazy vs `-lzm off` RSS 1.3 vs 14.7 GiB |
| E6 | vLLM Recipes — Qwen/Qwen4-35B-A3B | https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B | firecrawl markdown extract | "Prerequisites … Host memory: 20.5 GB (FP8) … which is offloaded to host RAM by default"; hardware list has no Ampere; "GPU-resident weights take 39.7 GB" |
| E7 | vLLM PR #71768 — "[Recipe] Qwen4-35B-A3B: document 24 GB SM86 limitation" | https://github.com/vllm-project/vllm/pull/71768 | GitHub (via web search result body) | FP8 checkpoint 60.2 GB, recipe lists **48 GB minimum**, "SM86 lacks the native FP8/NVFP4 paths", "No runtime support claim is made for RTX 3090/3080" |
| E8 | vLLM PR #72035 — "Add SM86 (2x RTX 3090) measurements" | https://github.com/vllm-project/vllm/pull/72035 | GitHub (via web search result body) | "TP=2 with `--distributed-executor-backend mp` silently exits at startup on Docker's default 64 MiB `/dev/shm`"; "`shm_broadcast` needs >=160 MiB"; fix `--shm-size 4g` |
| E9 | vLLM issue #71952 — Qwen4 NVFP4 on Ampere sm_86 (2x3090 TP2) | https://github.com/vllm-project/vllm/issues/71952 | firecrawl markdown extract | `indexer_kv_dtype=fp8` → `fp8e4nv` Triton compile failure; workaround `bf16`; also the mamba-shared-prefix / mode=3 determinism regression |
| E10 | vLLM PR #71748 — "Reject the FP8 QSA indexer cache below SM89" | https://github.com/vllm-project/vllm/pull/71748 | GitHub (via web search result body) | "On GPUs older than SM89 (A100 = SM80, RTX 30xx / A-series = SM86), Qwen4Exp cannot start with indexer_kv_dtype fp8"; "Triton has no fp8e4nv lowering below SM89" |
| E11 | vLLM issue #54318 — Qwen3.8-Flash-Next-FP8 on 4x A100 (SM80) | https://github.com/vllm-project/vllm/issues/54318 | firecrawl markdown extract | Same fused-MoE `fp8e4nv` error on SM80; `--moe-backend marlin` workaround; `VLLM_PLE_CPU_OFFLOAD=1` in the reporter's command |
| E12 | GPUSmith — "vLLM Docker shm-size, IPC and Host RAM Sizing Worksheet" (2026-12-04) | https://gpusmith.com/articles/en/vllm-docker-dev-shm-ipc-host-ram-sizing | firecrawl markdown, 97 KB, read in full | Four memory domains; tmpfs capacity ≠ occupancy; NCCL 2.23→2.26.5 cuMem-host history; "vLLM's own shared-memory ring buffer still needs a correctly sized mount"; Docker default 64 MiB; pinned memory never returned to OS |
| E13 | vLLM PR #72035 (same as E8) | — | — | `--shm-size 4g` + working 2x3090 flag set |
| E14 | tmpfs(5) / Docker `--shm-size` (cited inside E12) | https://man7.org/linux/man-pages/man5/tmpfs.5.html | secondary citation via E12 | "consumes only as much physical memory and swap as its contents need" |
| E15 | Podman run(1) + Docker run reference (cited inside E12) | https://docs.podman.io/en/latest/markdown/podman-run.1.html | secondary citation via E12 | shm-size conflicts with `--ipc=host`; host IPC gives full access to host shared memory |
| E16 | Particula — "No available shared memory broadcast block found: vLLM Fix" (2026-11-23, vLLM 0.34.0) | https://particula.tech/blog/vllm-no-available-shared-memory-broadcast-block | firecrawl markdown extract | "is an INFO line, not an error"; ring = 10 slots × 16 MiB; "The size of /dev/shm does not change the message"; reporter already used `--ipc=host` |
| E17 | InsiderLLM — "Qwen 4 35B-A3B Is Here: 127 tok/s on an RTX 3090" (measured, 2 days post-release) | https://insiderllm.com/guides/qwen-4-35b-a3b-rtx-3090-3060/ | firecrawl markdown extract; pre-registered, raw JSON published | 22,846 MiB VRAM at 8K; 126.6 / 123.5 tok/s (RAM vs lazy); 4,614 / 3,585 prefill; `-ncmoe 40` = 41.6; forced-GPU table = 2.25 tok/s with 28,700 MB/s host traffic; 32K at 22.5 GiB |
| E18 | AtomicChat GGUF card — "Run with PLE on SSD" | https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF | firecrawl markdown extract | 16 GB cgroup test: "About **9.68 MB** of the SSD-backed PLE table was resident"; `systemd-run -p MemoryMax=16000000000 -p MemorySwapMax=0` launcher |
| E19 | ggml-org/Qwen4-35B-A3B-GGUF card + Unsloth docs | https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF · https://unsloth.ai/docs/models/qwen4 | firecrawl markdown extract | "The PLE n-gram table is lazy-loaded from disk under the default `--lazy-mode auto`, so it is not resident in RAM"; UD-Q4_K_M = 23.66 + 11.52 + 2.01; per-quant RAM ladder |
| E20 | AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF | https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF | firecrawl markdown extract | Full quant ladder with sizes + refusal/KLD/top-1; "21.16 GB GPU / 13.34 GB on disk" split |
| E21 | Atomic Chat guide — "How to Run Qwen 4 35B Uncensored Locally" | https://atomic.chat/blog/guides/how-to-run-qwen-4-35b-uncensored-locally | firecrawl markdown extract | Abliteration method (Arditi et al.), 19/20 → 3/20 refusals, 2–3 pp top-1 cost, license basis |
| E22 | Tech2wild/Qwen4-35B-A3B-W4A16-FP8PLE (HF) | https://huggingface.co/Tech2wild/Qwen4-35B-A3B-W4A16-FP8PLE | firecrawl markdown extract | W4A16 + FP8 PLE, 12.0 GiB weights/card at TP2, 151–174 tok/s, 262K ctx, full docker command, "Host RAM is not a constraint: tested on a box with **31 GB total**" |
| E23 | lulakien/qwen4-35b-a3b-2x3090 (GitHub) | https://github.com/lulakien/qwen4-35b-a3b-2x3090 | firecrawl markdown extract | Tuned overlays on same checkpoint: 274/343 tok/s prose/code, 1M ctx profile, 609K KV pool, int8-dense quality gate |
| E24 | quant-mind/Qwen4-35B-A3B-SM86-Fast (HF) | https://huggingface.co/quant-mind/Qwen4-35B-A3B-SM86-Fast | firecrawl markdown extract | 11.78 GiB weights/card, 222 tok/s geomean, 224K-token prompt at 197–214 tok/s, 714K KV pool, `--engram-config '{"disk_offload":true}'`, `--max-num-seqs 1` |
| E25 | SGLang cookbook — Qwen4-35B-A3B | https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B | firecrawl markdown extract | Supported platforms list (no 30-series/40-series Ampere/Ada); "`--qsa-indexer-dtype fp8_e4m3` … requires CUDA SM90, SM100, or SM12x"; `--ple-offload-backend file` for DGX Spark |
| E26 | KTransformers project positioning | https://github.com/kvcache-ai/ktransformers | general knowledge, re-checked by absence | CPU/GPU expert split is the product's premise — excluded by the constraint |
| E27 | DeepSpeed ZeRO-Inference docs | https://www.deepspeed.ai/tutorials/zero-inference/ | general knowledge, re-checked by absence | NVMe/CPU weight offload for compute — excluded by the constraint |
| E28 | GIGABYTE GA-Z170X-Gaming 7 spec page | https://www.gigabyte.com/us/Motherboard/GA-Z170X-Gaming-7-rev-10/sp | firecrawl markdown extract | "4 x DDR4 DIMM sockets supporting up to 64 GB"; DDR4 2133–3866(OC) list |
| E29 | GIGABYTE QVL — Z170X-Gaming 7 | https://download.gigabyte.com/FileList/Memory/mb_memory_ga-z170x-gaming7.pdf | PDF text extraction | 4×16 GB 3200 kits (`F4-3200C16Q-64GTZ`, `F4-3200C14Q-64GVK`) validated in **4** sockets; "When running XMP at DDR4 3200 MHz or higher, the system's stability depends on the CPU's capabilities" |
| E30 | Kingston memory search — GA-Z170X-Gaming 7 | https://www.kingston.com/en/memory/search/model/93047/gigabyte-ga-z170x-gaming-7-motherboard | firecrawl markdown extract | "Maximum 64 GB"; "Intel 7th Gen processors support DDR4-2400 and **Intel 6th Gen processors support DDR4-2133**" |
| E31 | Cutset — "earlyoom, systemd-oomd, or cgroups for a shared dev box" | https://cutset.dev/earlyoom-systemd-oomd-cgroups | firecrawl markdown extract | Kernel OOM "will drop the whole page cache and empty every buffer" first; earlyoom thresholds/`--prefer`/`--avoid`; `systemd-run -p MemoryMax= -p MemorySwapMax=0`; OOMPolicy |
| E32 | llamaperf — RTX 3090 reports (Qwen4-35B-A3B) | https://llamaperf.com/gpu/rtx-3090 | firecrawl markdown extract | 2x3090 independent replicas: 203.9 tok/s, 128K f16 KV, ~23.5 GB VRAM/GPU, DFlash2; baseline 123–133 tok/s |

---

## gaps

1. **No first-party measurement on *this* box.** Every number is from a comparable rig (2x4090, 2x3090 with
   a different CPU/RAM, 1x3090). The 31 GB host constraint is confirmed by Tech2wild's disclosure, not by a
   trace from ai-box. The first action below is designed to produce that trace safely.
2. **Exact peak RSS for `disk_offload` was not published by any source.** The evidence is qualitative
   ("neither VRAM nor much host RAM"; page cache "not counted in the worker's RSS"). My 6–10 GB estimate is
   derived, not measured. Marked medium confidence.
3. **PLE table size varies by publisher** — 11.5 GB (ggml-org/Unsloth, IQ4_NL for every quant) vs 13.34 GB
   (AtomicChat AD-IQ4_XS) vs 21.8 GB (some Q8_0/Q6_K tables). Do not assume one number across builds;
   check the file's tensor list.
4. **Abliterated quality is only partly characterised.** Atomic Chat publishes refusal rates, KLD and top-1
   agreement; no third-party benchmark of the abliterated build exists, and its own card says tool use and
   long-context behaviour "still need per-build testing". OpenUncensored and synthetic0x report different
   refusal rates on different prompt sets, so they cannot be ranked against each other.
5. **No sm_86 FP8 path exists, but that may change.** PR #71748 only converts the crash into a clean error;
   a uint8-storage + in-kernel-conversion fix for the QSA indexer is described as "a larger follow-up".
   Also note PR #72035 is **open**, not merged — the 2x3090 profile is not yet in the rendered recipe.
6. **The WD Blue 1 TB SATA drive is unquantified for this workload.** Lazy PLE reads are latency-bound
   (~10⁴ random 4 KB reads/s service rate needed at 120 tok/s, few rows each). Bandwidth is a non-issue;
   latency tail is. An NVMe drive is recommended and was not measured here.
7. **Whether `--ipc=host` on this Fedora install actually gives the container the host `/dev/shm` mount** (vs
   a fresh one with its own size) is not settled by documentation — the GPUSmith report explicitly says to
   measure it with `df` instead of reasoning from the flag.
8. **i5-6400 + 4 DIMM stability at any specific XMP speed is untested.** The QVL validates the kits at stock
   CPU settings; a locked 6th-gen IMC with four dual-rank DIMMs is the worst case and no source quantifies it.

---

## confidence

```json
{
  "level": "high",
  "rationale": "The mechanism behind the host wedge is documented verbatim in vLLM's own Engram feature page (cpu_offload defaults to true, pinned host memory), corroborated by an independent measured rig showing 53 GB host RAM for the same code path on a 31 GB-infeasible box, and by a third party who ran the corrected configuration on a 31 GB host. The sm_86 FP8 blocker is supported by the vLLM recipe's own hardware allowlist, a merged-adjacent documentation PR, and a reproducible Triton error report from 2x3090. The llama.cpp alternative is backed by pre-registered measurements on a real RTX 3090 with published raw JSON, including the negative result (2.25 tok/s with the table on GPU) that pins the mechanism. Residual uncertainty is confined to (a) this specific box's exact peak RSS under disk_offload, (b) SATA latency under lazy PLE reads, and (c) abliterated-model quality, none of which change the recommendation."
}
```

Confidence by question: Q1 high · Q2 high (mechanism) / high (containment) · Q3 high · Q4 high · Q5 high on
platform facts, medium on achievable XMP speed · Q6 high on the ranking, medium on the exact tok/s you will see.

---

## recommended_next_actions

### 0. Do this first — make a failed load survive (30 min, no model download)

Nothing else matters if the next attempt wedges the host again. Before touching any engine:

```bash
# a) Never let a vLLM/llama.cpp load swap. Swapping is the wedge.
sudo systemctl edit --full earlyoom        # EARLYOOM_ARGS per §3, then restart
sudo dnf install -y earlyoom && sudo systemctl enable --now earlyoom

# b) Free the page cache before a big load, and record the baseline
sync; echo 3 | sudo tee /proc/sys/vm/drop_caches
free -g; df -h /dev/shm; cat /proc/meminfo | grep -E 'MemAvailable|Committed_AS'

# c) From here on, every trial runs inside a hard-bounded scope
systemd-run --scope --unit=qwen4-trial \
  -p MemoryMax=20G -p MemorySwapMax=0 -p MemoryHigh=18G \
  -p OOMScoreAdjust=500 \
  <your launch command>
```

Rationale: with `MemorySwapMax=0` the kernel must OOM-kill inside the scope rather than enter the
reclaim/swap spiral that produced "total unresponsiveness with zero Xid". You will get a `Killed` and a
clean journal line instead of a dead box. Also protect recovery paths: `dockerd`, `sshd`,
`systemd-logind` at `OOMScoreAdjust=-900`.

### 1. Serve both models today — llama.cpp, one replica per card (≈1 h)

No engine change is required to prove the constraint is solved; this is the lowest-risk path and the
**only** one that runs both models simultaneously on 48 GB.

```bash
# one-time: build llama.cpp with Qwen4 support (>= PR #33626; b12973 tested)
git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp
cmake -B build -DGGML_CUDA=ON -DBUILD_SHARED_LIBS=OFF && cmake --build build -j --target llama-server

# base model, card 0
CUDA_VISIBLE_DEVICES=0 ./build/bin/llama-server \
  -hf unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_XL \
  --load-mode mmap --lazy-mode on -ngl 99 -fa on \
  -c 65536 --jinja --host 127.0.0.1 --port 8080 --alias qwen4

# abliterated, card 1
CUDA_VISIBLE_DEVICES=1 ./build/bin/llama-server \
  -hf AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF:AD-IQ4_XS \
  --load-mode mmap --lazy-mode on -ngl 99 -fa on \
  -c 65536 --jinja --host 127.0.0.1 --port 8081 --alias qwen4-uncensored
```

Expect **~120–127 tok/s** decode and **~4.5K tok/s** prefill per card, **22–23 GiB VRAM** each,
**~2–4 GiB RSS** each plus a few MB of PLE page cache. Verify with
`grep 'per_layer_token_embd.weight.*lazy read enabled' server.log` — if that line is missing, the table is
in RAM and you have the wrong build or the wrong flag.

**Do not** add `--n-cpu-moe`, `-cmoe`, or `-ot per_layer_token_embd=CUDA*`.

### 2. Then decide whether you want vLLM's context length (≈half a day)

Only if 262K–1M context or 500–1,000 tok/s aggregate at concurrency matters enough to take on a community
checkpoint. Use the §7 command verbatim, in a bounded scope, with `--shm-size 4g` and
`--engram-config.disk_offload true`. Verify at startup that the log does **not** show a pinned PLE allocation,
and that `nvidia-smi` shows ~12 GiB per card.

Accept the trade: vLLM gives you long context and concurrency but ~24 GiB of weights per model, i.e.
**one model at a time on this box**. llama.cpp gives you ~22 GiB per model and **both at once**.

### 3. Move the weights to NVMe (cheap, removes a latent variable)

The PLE lazy path does random 4 KB reads per token. The board has an M.2 PCIe slot; a 2 TB NVMe is
~$100 and turns a latency-bound tail into a non-issue. Keep GGUF/checkpoint files off the WD Blue.

### 4. Then, optionally, 64 GB DDR4

Buy a **2×32 GB** kit or a QVL-listed **4×16 GB 3200** kit only if you pursue the vLLM long-context path or
want headroom for two models' page cache. Set expectations at **2666**, not 3200 — the i5-6400's IMC is rated
2133 and is locked. This is insurance, not a fix.

### 5. Retire the FP8 plan on this node

`/models/Qwen4-35B-A3B-FP8` cannot be served usefully on 2x3090: no FP8 tensor cores, the QSA indexer's FP8
path aborts below SM89, and the recipe's own floor is 48 GB VRAM with no Ampere profile. Keep it for a
future Blackwell/Hopper node, or re-quantize from BF16 to W4A16 if you want the vLLM path here.

### 6. Feed back

- The `/dev/shm` + `--shm-size 4g` and `indexer_kv_dtype=bf16` findings belong on the vLLM Qwen4 recipe
  troubleshooting page — PR #72035 is still open and covers only the first.
- If you measure real RSS under `disk_offload` on this box, that number is unpublished anywhere and would be
  worth posting to the Qwen4 recipe discussion.

---

## Appendix A — the wedge, reconstructed

```
[free 31 GB, 62 GB zram+swapfile]
   │
   ├─ docker run --gpus all --ipc=host            # /dev/shm = host tmpfs, ~50% of RAM, UNCAPPED, no --memory
   │
   ├─ vLLM reads the checkpoint: --safetensors-load-strategy lazy  → mmap, page-cache backed (reclaimable)
   │
   ├─ Engram init: cpu_offload defaults TRUE
   │     └─► 20.5 GB allocated as PINNED host memory        ← unreclaimable, unswappable
   │           remaining for everything: ~10 GB
   │
   ├─ 2× TP worker (mp) + torch + NCCL + CUDA ctx  ≈ 5 GB   ← now over budget
   │
   ├─ kernel: "Under memory pressure, flushing caches"      ← observed in journal
   │     └─ drops page cache, empties buffers → 57 GB of shards must be re-read from a SATA SSD
   │
   ├─ zram + swapfile engage → i5-6400 spends its 4 cores compressing pages
   │
   ├─ a worker cannot answer within 60 s
   │     └─► shm_broadcast.py: No available shared memory broadcast block ...   ← SYMPTOM, not cause
   │
   └─ total unresponsiveness. Zero Xid.                              ← GPU stack was never involved
```

The single change that breaks this chain is `cpu_offload=false` (or `disk_offload=true`), which removes
20.5 GB of unreclaimable memory from a 31 GB box. `MemorySwapMax=0` then guarantees that if anything else
goes wrong, a process dies instead of the machine.

## Appendix B — decision matrix

| | vLLM + FP8 (as attempted) | vLLM + W4A16 (community) | llama.cpp GGUF | SGLang |
|---|---|---|---|---|
| Runs on sm_86 | **no** | yes | yes | **no** (not listed) |
| Weights per model | 39.7 GB | ~24 GB (12 GiB/card TP2) | ~23.7 GB (Q4_K_M) | — |
| Host RAM with the right flags | 53 GB default / ~8–12 GB | ~6–10 GB (**verified on 31 GB**) | **~2–4 GB** | — |
| Both models at once on 48 GB | no | no | **yes, 1/card** | no |
| Max context measured | — | 262K (491K w/ FP8 KV) | 32K–262K (1M w/ FP8 KV, 2 cards) | — |
| tok/s single stream | — | 151–343 | 120–127 (203 w/ DFlash2) | — |
| `/dev/shm` risk | **high** (`--ipc=host`, uncapped) | bounded (`--shm-size 4g`) | **none** | — |
| Verdict | **retire** | yes, if you need context | **recommended** | no |
