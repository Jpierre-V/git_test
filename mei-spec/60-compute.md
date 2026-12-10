# 60 - Compute and hardware plan (A6)

**Date of all checks:** 2026-12-10. **Author:** specialist A6. **Status:** complete first version; every speed number is an estimate until Phase 0 is run on the real cards.

**How to read the tags**

- **[verified: link]** = I opened that page today and read the fact there.
- **[search-only: link]** = a web search today returned this fact, but this session's network could not open the page itself. Lower confidence. Re-check before spending money.
- **[inferred]** = my reasoning from verified facts. **[estimated]** = a calculated number, with the scaling rule shown. **[unknown]** = could not find it.

**Network limit of this run:** only github.com, raw.githubusercontent.com, pypi.org and the Hugging Face tools could be opened. Blocked: docs.nvidia.com, forums.developer.nvidia.com, images.nvidia.com, dev-discuss.pytorch.org, discuss.vllm.ai, arxiv.org (papers were read through Hugging Face instead), eia.gov, runpod.io, vast.ai, ebay, wikipedia, tomshardware, gitee and several blogs. Prices and NVIDIA's own statements are therefore **search-only**.

---

## Summary (5 bullets)

- **The stack still works, but it is frozen in time.** The last official PyTorch build that runs on a V100 is **2.14.1 with the cu126 wheel**; PyTorch 2.15 (28 Oct 2026) dropped it. Current vLLM, SGLang and ExLlamaV3 do not run on Volta. llama.cpp (built with CUDA 12.8) does, and is the recommended engine.
- **The named models exist and are Apache-2.0, but they are not plain "dense" transformers.** Qwen3.5-9B and Qwen3.5-27B are hybrid models (3 of every 4 layers are "Gated DeltaNet" linear attention) with a vision encoder. This makes the context cache 4x smaller than older Qwen models (good) but training on a V100 is untested (risk). Qwen3.5-27B has been superseded twice: Qwen3.6-27B and Qwen3.8-27B, same shape, same licence.
- **Planning speeds on one V100 32GB (4-bit GGUF):** about **80 t/s single / 400 t/s with 16 parallel slots for a 9B**, and **33 t/s single / 150 t/s with 16 slots for a 27B**. Single-stream numbers rest on measured V100 data; parallel numbers are extrapolated and must be measured on day one.
- **Everything in the plan runs on 2x V100 except one thing: a non-quantised (fp16) LoRA of a 27B.** A 27B must be trained as 4-bit QLoRA locally (fits on one card; about 1.5-2.5 days for a full Open-Character-Training-sized run) or on a rented 80 GB card (about 9 hours, roughly US$8-26).
- **The 1200 W PSU is enough only with power caps.** Cap the V100s at 200 W each whenever the RTX 3080 is also working. 24/7 at full load is about US$81-96 per month at the US average rate; a realistic duty cycle is about US$40 per month, and about US$26 of that is idle draw because V100s do not sleep.

---

## Findings

### F1. Section 2 claims, checked one by one

| Claim in the brief | Verdict | Evidence |
|---|---|---|
| V100 is compute capability 7.0 | **Correct** | Ollama's GPU table lists V100 under 7.0 [verified: https://raw.githubusercontent.com/ollama/ollama/main/docs/gpu.mdx] |
| No bf16; use fp16 with loss scaling | **Correct, with a nuance** | FlashAttention README: "bf16 requires Ampere, Ada, or Hopper GPUs" [verified: https://raw.githubusercontent.com/Dao-AILab/flash-attention/main/README.md]. A 2026 V100 field checklist says Volta has no bf16 path and PyTorch may silently fall back to something 10-100x slower or produce NaN [verified: https://raw.githubusercontent.com/pocketcoder-ch/v100-benchmarks-2026/main/docs/V100_CHECKLIST.md]. Nuance: Qwen3.5's linear-attention layers cast to fp32 internally in Transformers, so part of the model always runs in fp32 [verified: https://raw.githubusercontent.com/huggingface/transformers/main/src/transformers/models/qwen3_5/modeling_qwen3_5.py] |
| No FlashAttention 2 | **Correct** | FA2 supports "Ampere, Ada, or Hopper GPUs" only [verified: same README] |
| Driver branch 580 is the last for Volta | **Correct (search-only for NVIDIA's own words)** | [search-only: https://forums.developer.nvidia.com/t/unix-graphics-feature-deprecation-schedule/60588/13]. Newest 580 release is **580.196.11, tagged 23 Nov 2026** [verified: https://github.com/NVIDIA/open-gpu-kernel-modules/tags]. **Addition the brief missed:** the *open* kernel modules only support "Turing or later"; the V100 is not in their table, so the **proprietary** kernel-module flavour of 580 is required [verified: https://raw.githubusercontent.com/NVIDIA/open-gpu-kernel-modules/580.196.11/README.md] |
| CUDA 12.x is the last full CUDA line for Volta | **Correct** | PyTorch 2.15 notes: "CUDA 13 wheels need NVIDIA driver 580 or newer and a GPU of Turing (sm_75) or newer" [verified: https://github.com/pytorch/pytorch/releases/tag/v2.15.0]. llama.cpp's build file only adds Volta (`70-virtual`) when the CUDA toolkit is older than 13 [verified: https://raw.githubusercontent.com/ggml-org/llama.cpp/master/ggml/src/ggml-cuda/CMakeLists.txt] |
| vLLM 0.20+ dropped sm_70 | **Direction correct, exact version not confirmed** | vLLM's own release notes do not mention Volta. What they do say: v0.33.0 (02 Nov 2026) "CUDA 12.9 dropped ... release wheels and images are CUDA 13.0 only"; v0.35.0 (08 Dec 2026) defaults to CUDA 13.2.1 [verified: https://github.com/vllm-project/vllm/releases]. A forum answer says 0.20.0+ does not support V100 even with CUDA 12.6 [search-only: https://discuss.vllm.ai/t/support-for-v100-sm-70-on-vllm-0-20/2605]. The V100 checklist says stock vLLM's attention and quantisation kernels needed capability 7.5+ even earlier [verified: V100_CHECKLIST.md above] |
| Forks like 1Cat-vLLM exist | **Correct** | github.com/1CatAI/1Cat-vLLM: Apache-2.0, about 1.7k stars, release v1.6.0 dated 2026-12-04, V100-only fork, needs Python 3.12 + CUDA 12.8 + PyTorch 2.10.0+cu128 [verified: https://github.com/1CatAI/1Cat-vLLM] |
| llama.cpp works | **Correct** | Build b13132 (09 Dec 2026) still ships a Linux CUDA 12.8 binary [verified: https://github.com/ggml-org/llama.cpp/releases]; V100 32GB is on the official CUDA scoreboard [verified: https://github.com/ggml-org/llama.cpp/discussions/15013] |
| "Check current PyTorch" | **Out of date in the brief: current PyTorch does not support Volta** | 2.15.0: "cu126 and cu130 are no longer built ... Maxwell, Pascal and Volta GPUs ... should stay on 2.14" [verified: v2.15.0 notes]. 2.11.0 had already removed Volta from the cu128/cu129 wheels and told Volta users to use cu126 [verified: https://github.com/pytorch/pytorch/releases] |
| Candidate models are "dense 8B-32B" | **Exist, but "dense" needs a footnote** | See F2 |

**Easy mistake to avoid:** "any CUDA 12 wheel" is not enough. Only the **cu126** PyTorch wheels kept Volta after 2.11. A cu128 wheel of PyTorch 2.11-2.14 will fail with "no kernel image is available" [verified: PyTorch releases page; V100_CHECKLIST.md].

### F2. Base models (checked on Hugging Face today)

**Terms:** *Parameters* are the model's learned numbers. *Context length* is how many tokens (word pieces) it can read at once. *GGUF* is the file format llama.cpp loads. *Quantised* means stored with fewer bits per number to save memory.

| Repo | Exists | Licence | Size | Layers / hidden | Attention details | Context | GGUF |
|---|---|---|---|---|---|---|---|
| Qwen/Qwen3.5-9B | Yes | Apache-2.0 | 9.65B params in the repo (19.31 GB bf16, includes vision encoder); 8.96B text-only | 32 / 4096, FFN 12288 | 8 full-attention layers (16 query heads, **4 KV heads**, head dim 256) + 24 Gated DeltaNet layers | 262,144 | unsloth/Qwen3.5-9B-GGUF: Q4_K_M 5.68 GB, Q8_0 9.53 GB, BF16 17.92 GB |
| Qwen/Qwen3.5-27B | Yes (marked superseded by Qwen3.6-27B) | Apache-2.0 | 27.8B in repo (55.56 GB); 26.9B text-only | 64 / 5120, FFN 17408 | 16 full-attention layers (24 query heads, **4 KV heads**, head dim 256) + 48 Gated DeltaNet layers | 262,144 | unsloth/Qwen3.5-27B-GGUF: Q4_K_M 16.74 GB, Q8_0 28.60 GB, BF16 53.81 GB |

All rows [verified: https://huggingface.co/Qwen/Qwen3.5-9B , https://huggingface.co/Qwen/Qwen3.5-27B , https://huggingface.co/unsloth/Qwen3.5-9B-GGUF , https://huggingface.co/unsloth/Qwen3.5-27B-GGUF - config.json, README, LICENSE and file sizes read through the Hugging Face tools].

**Three facts the owner should know**

1. **Hybrid, not classic.** Layout is "3 x (Gated DeltaNet -> FFN) then 1 x (Gated Attention -> FFN)", repeated. *Gated DeltaNet* is a "linear attention" layer: it keeps a small fixed-size memory instead of storing every past token. [verified: model cards]
2. **Vision-language.** Both are image-text-to-text models with a 27-layer vision encoder (about 0.9 GB). Mei can ignore it (text-only GGUF files leave it in a separate `mmproj` file). [verified: file lists]
3. **Huge vocabulary, untied.** 248,320 tokens, with separate input and output tables (`tie_word_embeddings: false`). That is about 2.0B parameters (9B) and 2.5B (27B) that 4-bit training libraries normally leave in fp16. [verified: config.json; inferred consequence]

**Newer and alternative models (all checked today)**

| Model | Licence | Why consider it | Note |
|---|---|---|---|
| Qwen/Qwen3.8-27B | Apache-2.0 | Newest dense 27B from the same family; identical shape to Qwen3.5-27B so all VRAM math below applies | GGUF: unsloth/Qwen3.8-27B-GGUF; AWQ builds exist [verified: https://huggingface.co/Qwen/Qwen3.8-27B] |
| Qwen/Qwen3.6-27B | Apache-2.0 | Middle step; card points to 3.8 as "new_version" | [verified: https://huggingface.co/Qwen/Qwen3.6-27B] |
| google/gemma-4-31B-it | Apache-2.0 (card links to Google's Gemma 4 licence page; A7 should read it) | 30.7B dense, 60 layers, hidden 5376, 256K context; official QAT 4-bit GGUF exists | 50 of 60 layers use a 1,024-token sliding window [verified: https://huggingface.co/google/gemma-4-31B-it] |
| google/gemma-4-12B-it | Apache-2.0 (same note) | 11.95B, 48 layers, hidden 3840; a middle size between 9B and 27B | [verified: https://huggingface.co/google/gemma-4-12B-it] |
| mistralai/Mistral-Small-3.2-24B-Instruct-2506 | Apache-2.0 | Classic transformer, 24B; older (mid-2025) | [verified: https://huggingface.co/mistralai/Mistral-Small-3.2-24B-Instruct-2506] |
| Qwen/Qwen3-14B and Qwen/Qwen3-32B | Apache-2.0 | **Fallback if hybrid layers misbehave on Volta**: classic transformers (Qwen3-32B: 64 layers, 8 KV heads, head dim 128, 40,960 context) | Older (2025) [verified: https://huggingface.co/Qwen/Qwen3-32B] |

- No Qwen3.6 or Qwen3.8 model near 9B was found in the Qwen organisation today, so **Qwen3.5-9B is still the current ~9B** [verified: organisation search].
- Qwen4-35B-A3B (updated 2026-12-08) exists but is a mixture-of-experts model, not dense [verified: organisation search].

### F3. Measured speeds found for V100 32GB

**Terms:** *t/s* = tokens per second. *Generation* (decode) = writing new tokens. *Prompt processing* (prefill) = reading the prompt; it is 10-40x faster than generation. *Q4_K_M* = a common 4-bit GGUF quantisation.

| Source | Setup | Result |
|---|---|---|
| llama.cpp CUDA scoreboard | Llama-2-7B Q4_0, `llama-bench` | V100 32GB: prefill 3,043 t/s, generation 129 t/s (135 with flash-attn flag). RTX 3080 10GB: 5,014 / 140. RTX 3090: 5,175 / 158. RTX A4000: 2,684 / 84. A100 80GB: 4,850 / 191. RTX 5090: 14,073 / 290 [verified: https://github.com/ggml-org/llama.cpp/discussions/15013] |
| V100 benchmark repo (May 2026) | Ollama 0.24+, Q4_K_M, one request at a time, prompts of about 3K-14K tokens, rented V100 32GB SXM2 | Generation: glm4:9b 98-105, llama3.1:8b 84, qwen3:8b 69, gemma2:9b 66, gemma3:12b 62, qwen3:14b 52, mistral-small:24b 38, **gemma3:27b 32.8**, qwen2.5:32b 27.5, qwen3:32b 24.8, llama3.3:70b 14.6 (two cards). Prefill: 8-9B 1,800-4,300; 27B 700-830; 32B 540-670; 70B about 400-424 [verified: https://raw.githubusercontent.com/pocketcoder-ch/v100-benchmarks-2026/main/README.md and .../docs/FULL_REPORT.md] |
| Same repo | fp16 vs 4-bit, 4B model | 76 t/s fp16 vs 95 t/s Q4 (different machines, not a controlled test) [verified: same] |
| 1Cat-vLLM README (vendor-reported, uses speculative decoding) | AWQ / NVFP4 on V100 | Qwen4-35B-A3B: 98 t/s on 1x V100-32GB, 160 t/s on 2x; Qwen3.8-27B: 892 t/s total with 8 users on **4x** V100-32GB [verified as claims: https://github.com/1CatAI/1Cat-vLLM]. Independent May 2026 test of the fork's v1.0: only 9-12 t/s for Qwen3.5/3.6-class models on one card [verified: V100_CHECKLIST.md]. The fork changes fast; treat as unproven. |
| Apple Silicon table | Llama-2-7B, M1 Max | Q4_0: prefill 400-530 t/s, generation 55-61 t/s; F16: generation 23 t/s [verified: https://github.com/ggml-org/llama.cpp/discussions/4167] |

**No measured V100 number exists for Qwen3.5-9B or Qwen3.5/3.6/3.8-27B that I could open.** Closest: Qwen3.6-27B Q4_K_M at about 40 t/s on an RTX 3090 in mainline llama.cpp, 61-64 t/s with MTP [search-only: https://www.contextstudios.ai/local-ai/alesha-pro--qwen36-27b-q4km-mtp-200k-1x3090]. *MTP (multi-token prediction)* lets the model guess several tokens per step; llama.cpp exposes it as `--spec-type draft-mtp` [verified: https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/server/README.md].

**Parallel scaling (measured on other GPUs):** llama.cpp `llama-batched-bench`, Phi-4-mini Q4_K_M [verified: https://github.com/ggml-org/llama.cpp/discussions/18030]:

| Parallel requests | RTX 3090 | RTX 3060 | P102-100 (Pascal) |
|---|---|---|---|
| 1 | 235 t/s | 108 | 78 |
| 8 | 675 (2.9x) | 276 (2.6x) | 185 (2.4x) |
| 16 | 1,910 (8.1x) | 674 (6.2x) | 408 (5.2x) |
| 32 | 3,049 (13x) | 906 (8.4x) | 478 (6.1x) |

Lesson: **use 16 or more slots, not 8.** The jump between 8 and 16 is large on every card. Peak total throughput was 30-57% of that card's prefill speed. [verified numbers; the "why" is inferred]

### F4. Software support matrix (versions as of 2026-12-10)

| Component | Latest | Works on V100? | Evidence |
|---|---|---|---|
| PyTorch | 2.15.0 (28 Oct 2026) | **No.** Last is 2.14.1 + cu126 | [verified: PyTorch releases] |
| transformers | 5.27.0, needs torch >= 2.6 | Yes with torch 2.14.1 | [verified: https://pypi.org/pypi/transformers/json] |
| PEFT (LoRA library) | 0.22.0, torch >= 1.13 | Yes | [verified: https://pypi.org/pypi/peft/json] |
| TRL (has the DPO trainer) | 1.20.0, torch >= 2.6 | Yes | [verified: https://pypi.org/pypi/trl/json] |
| bitsandbytes (4-bit/8-bit loading) | 0.50.2 (27 Aug 2026), torch >= 2.4; minimum GPU "SM60", SM75+ recommended | Yes on paper (V100 is SM70); whether the cu126 binary is bundled is [unknown] - test on day one | [verified: https://pypi.org/pypi/bitsandbytes/json , https://raw.githubusercontent.com/bitsandbytes-foundation/bitsandbytes/main/README.md] |
| Unsloth | 2026.12.5; requires torch >= 2.4 and < 2.15; has an install extra pinning torch 2.14.0+cu126; caps transformers <= 5.17.0 and trl <= 1.15.0 | Installable; its README no longer states a minimum GPU, so real V100 support is [unknown] | [verified: https://pypi.org/pypi/unsloth/json , https://raw.githubusercontent.com/unslothai/unsloth/main/README.md] |
| DeepSpeed | 0.20.2, torch >= 2.0 | Yes on paper; only needed for OpenRLHF | [verified: https://pypi.org/pypi/deepspeed/json] |
| xformers | 0.0.36, needs torch >= 2.10 | Not needed; PyTorch's built-in attention is enough. Wheel/CUDA match for cu126 is [unknown] | [verified: https://pypi.org/pypi/xformers/json] |
| flash-attn (FlashAttention 2/3) | - | **No** (Ampere or newer) | [verified: FA README] |
| llama.cpp | b13132 (09 Dec 2026) | **Yes** with CUDA 12.x build | [verified] |
| Ollama | - | Yes: "compute capability 5.0+ and driver version 550 and newer"; V100 listed | [verified: Ollama gpu.mdx] |
| vLLM (upstream) | 0.35.0 (08 Dec 2026) | **No** (CUDA 13 only) | [verified] |
| 1Cat-vLLM fork | 1.6.0 (04 Dec 2026) | Yes (it is V100-only), unproven | [verified] |
| ExLlamaV3 | - | **No**: "Turing (sm_75) and newer"; fine on the RTX 3080/3070. It does list Qwen3.5 and Gemma 4 support | [verified: https://raw.githubusercontent.com/turboderp-org/exllamav3/master/README.md] |
| SGLang | pins torch 2.14.1 + flashinfer "cu13" | **No** in practice (CUDA 13 kernels) | [verified pins: https://raw.githubusercontent.com/sgl-project/sglang/main/python/pyproject.toml ; "no" is inferred] |
| TGI | "now in maintenance mode" | Skip | [verified: https://raw.githubusercontent.com/huggingface/text-generation-inference/main/README.md] |
| ExLlamaV2 / TabbyAPI | - | [unknown] - not checked | - |

**Open Character Training's own scripts are not V100-ready as written.** They launch OpenRLHF through DeepSpeed with `--bf16`, `--zero_stage 2`, LoRA rank 64 / alpha 128, learning rate 5e-5, micro-batch 2, batch 32, max length 1,024 (DPO) and 3,072 (introspection SFT) [verified: https://raw.githubusercontent.com/maiush/OpenCharacterTraining/main/finetuning/distillation/llama.sh and .../introspection/llama.sh]. The `--bf16` flag must become fp16 mixed precision on Volta [inferred]. The paper trained 4B-8B students, with 12,000 introspection transcripts per persona [verified: https://huggingface.co/papers/2511.01689]. The number of DPO pairs is [unknown] (not in the part of the paper I could read).

### F5. Power and physical facts found

- **V100 SXM2 32GB:** about 898 GB/s memory bandwidth and about 125 TFLOPS tensor throughput; rated power listed as 300 W for the SXM2 module and 250 W for the PCIe card (sources disagree; confirm with `nvidia-smi`) [search-only: https://www.techpowerup.com/gpu-specs/tesla-v100-sxm2-32-gb.c3185].
- **Power-limit range:** set by the card's firmware; `nvidia-smi` requires a value between its reported Min and Max [search-only: https://docs.nvidia.com/deploy/nvidia-smi/index.html]. One real readout, for a low-power "V100-SXM2-32GB-LS" in a DGX-1: Min 100 W, Max 250 W, default 163 W [search-only: https://forums.developer.nvidia.com/t/nvidia-smi-slow-process-listing-not-persistance-related/115147]. **The range for the owner's exact modules is [unknown]** until `nvidia-smi -q -d POWER` is run.
- **Effect of capping (measured on V100s by MIT Lincoln Laboratory, 250 W baseline):** 200 W gave almost the same training time; 150 W cost about 6.8% more time and saved about 13.7% energy on average [search-only: https://arxiv.org/pdf/2205.09646].
- **Idle draw:** V100s reported at 38 W (cool) to 53 W (hot) each when idle; they have only one performance state [search-only: https://forums.developer.nvidia.com/t/v100-gpu-on-new-workstation-getting-very-warm-when-idle/290935].
- **Dual-SXM2 boards on the market (two designs):** (a) a PCIe card carrying both modules with an on-board PLX PCIe switch and 4x 8-pin power inputs [search-only: https://miyagadget.page/en/blog/2026/09/17/tesla-v100-dual-sxm2-nvlink-review-en/]; (b) a separate board with four SlimSAS (SFF-8654 8i) ports, two per GPU, needing either a motherboard slot that can be split x8/x8 or a PLX8749 host card; adapter + host card + cables about US$220 in Sept 2025 [search-only: https://blog.rexyuan.com/2025/09/30/v100/]. Bare boards listed around US$233 / GBP199-285, some without the host card [search-only: https://www.ebay.de/itm/136650603825, date of listing unknown].
- **X570 lanes:** Ryzen 5000 gives 24 PCIe lanes: 16 for the GPU slots (one x16 or two x8), 4 for an M.2 drive, 4 to the chipset. A third slot hangs off the chipset at x4. Whether a slot can be split ("bifurcated") depends on the exact board and BIOS [search-only: https://www.cgdirector.com/guide-to-pcie-lanes/ and ASUS/ASRock forum threads].
- **US average residential electricity:** 18.17 cents/kWh for September 2026 (EIA) [search-only: https://www.eia.gov/electricity/monthly/update/print-version.php].

---

## Recommended design

### THROUGHPUT TABLE FOR A2

**Use these as planning values. Expect +/-40% until Phase 0.** Model = Qwen3.5-9B or a 27B of the Qwen3.5/3.6/3.8 shape. Engine = llama.cpp server, no speculative decoding. "Slots" = simultaneous requests.

| # | Model, format | Hardware | Single stream | Parallel total | Prefill | Label |
|---|---|---|---|---|---|---|
| 1 | 9B, 4-bit (Q4_K_M, 5.7 GB) | 1x V100 | **80 t/s** (66-105) | **400 t/s** at 16 slots (250-550); about 200 at 8 | 2,200 t/s | Single + prefill: **measured-elsewhere** for classic 8-9B models on V100 32GB [FULL_REPORT.md]. Parallel: **estimated** = single x 2.5 (8 slots) or x 5.5 (16 slots), from [discussion 18030] |
| 2 | 9B, 4-bit | 2x V100 (one copy per card) | 80 t/s each | **800 t/s** | 2,200 each | **estimated**: two independent servers = 2x row 1 |
| 3 | 27B, 4-bit (Q4_K_M, 16.7 GB) | 1x V100 | **33 t/s** (25-35) | **150 t/s** at 16 slots (90-220); about 80 at 8 | 750 t/s | Single + prefill: **measured-elsewhere** for Gemma 27B / Qwen 32B on V100 32GB [FULL_REPORT.md]; cross-check: RTX 3090 Qwen3.6-27B 40 t/s [search-only] x 0.82 (V100/3090 ratio from the scoreboard) = 33. Parallel: **estimated**, capped at 30-57% of prefill |
| 4 | 27B, 4-bit | 2x V100 (one copy per card) | 33 t/s each | **300 t/s** | 750 each | **estimated**: 2x row 3 |
| 5 | 9B, fp16 (17.9 GB) | 1x V100 | **33 t/s** (28-40) | **300 t/s** at 16 slots (200-400) | about 2,500 | **estimated**: memory-bandwidth ceiling 898 GB/s / 17.9 GB = 50 t/s, times 0.6-0.75 (the efficiency seen in measured rows) |
| 6 | 9B, fp16 | 2x V100 (one copy per card) | 33 each | **600 t/s** | 2,500 each | **estimated** |
| 7 | 27B, fp16 (53.8 GB) | 2x V100 (does not fit on 1) | **10 t/s** (7-11) | **50 t/s** at 8 slots (30-80) | about 600 | **estimated**: ceiling 898 / 53.8 = 16.7 t/s x 0.6. Not recommended; use 8-bit (row 8) |
| 8 | 27B, 8-bit (Q8_0, 28.6 GB) | 1x V100 (tight) or split over 2 | **20 t/s** (15-24) | **90 t/s** at 16 slots | about 700 | **estimated**: ceiling 898 / 28.6 = 31 t/s x 0.65 |
| 9 | 9B, 4-bit, judge role | RTX 3080 10GB | **90 t/s** (75-110) | **220 t/s** at 8 slots; VRAM limits slots x context to about 100K tokens | about 3,500 | **estimated**: row 1 x 1.08 (3080 vs V100 generation on the scoreboard: 140 vs 129, **measured-elsewhere** for a 7B) |
| 10 | 9B, 4-bit, judge role | RTX 3070 8GB | **50 t/s** (40-60) | **100 t/s** at 4 slots; about 60K tokens of context in total | about 1,800 | **estimated**: RTX 3070 is not on the scoreboard; scaled from RTX A4000 (same chip family [inferred]): 84 vs 129 for V100 |
| 11 | ~4B, 4-bit, small judge | RTX 3070 8GB | about 100 t/s | about 300 t/s at 8 slots | about 3,500 | **estimated** (RTX 3060 measured 108 t/s on a 3.8B model [discussion 18030]) |
| 12 | Embedding model (0.3-0.6B) | RTX 3070 or 3080 | - | 20,000-60,000 tokens/s = roughly 100-300 short passages per second | - | **estimated**, order of magnitude only; far more than a personal assistant needs |
| 13 | 9B, 4-bit, fallback chat | M1 Max 32GB | about 40 t/s | not planned | about 350 | **estimated** from 7B measured 55-61 t/s [discussion 4167] |

**Rules that go with the table**

1. **Prefill and generation share the GPU, so add their times.**
2. **One model across two cards gives memory, not speed.** In llama.cpp's default "layer" split the cards take turns; the 70B-on-two-V100 measurement (14.6 t/s) is about what one bigger card would do [inferred from FULL_REPORT.md]. llama.cpp also has a `tensor` split mode [verified: server README] reported faster on two RTX 3090s (31.9 vs 19.5 t/s on a 70B) [search-only: https://computingforgeeks.com/?p=191488]; untested on V100.
3. **Speculative decoding (MTP) may add about 1.5x to single-stream rows** for Qwen3.5-family models [search-only, RTX 3090]. Not counted above.
4. **Long prompts slow generation.** On V100, generation dropped 3-25% going from about 3K to 14K tokens of prompt [verified: FULL_REPORT.md].
5. **Use at least 16 slots** for batch work (see F3).

### R1. Per-generation cost formula (for A2 to re-use)

**Variables**

- `P` = population (variants per generation). `S` = scenarios per variant. `K` = turns per scenario.
- `Tin` = new prompt tokens per turn (tokens not already cached). `Tout` = generated tokens per turn.
- `Jin`, `Jout` = judge prompt and answer tokens per scenario.
- `Rpp`, `Rgen` = prefill and parallel generation speed of the candidate model (table above). `Rpp_j`, `Rgen_j` = same for the judge.

**Formula**

1. `time_candidates = P x S x K x (Tin / Rpp + Tout / Rgen)`
2. `time_judge = P x S x (Jin / Rpp_j + Jout / Rgen_j)`
3. If candidates and judge run on **different cards** at the same time: `wall = max(time_candidates, time_judge) + mutation_time`.
4. If they share one card: `wall = time_candidates + time_judge + mutation_time`.
5. `energy_kWh = wall_hours x wall_power_kW` (0.61 kW at 200 W caps, see R6).

**Worked example (my assumptions, A2 should replace them):** P = 16, S = 40, K = 3, Tin = 1,500, Tout = 300, Jin = 2,000, Jout = 150, mutation 5 minutes.

| Setup | Candidates | Judge | Wall-clock per generation | Electricity |
|---|---|---|---|---|
| 9B Q4 on V100 #1 (16 slots), 27B Q4 judge on V100 #2 | 1,920 turns x (1,500/2,200 + 300/400) = 46 min | 640 x (2,000/750 + 150/150) = 39 min | **about 50 min** | 0.5 kWh, about US$0.09 |
| 27B Q4 on V100 #1, 27B Q4 judge on V100 #2 | 1,920 x (1,500/750 + 300/150) = 128 min | 39 min | **about 2.2 h** | 1.4 kWh, about US$0.25 |

All [estimated]. **Prefill is half the cost**, so keep each variant's fixed text (constitution, persona) at the start of the prompt and let the server cache it (`cache_prompt`, one slot per variant) [verified option exists: server README].

**If variants are LoRA adapters instead of prompts,** add `P x training_time` per generation and expect lower parallel throughput, because requests using different adapters cannot share a batch [inferred]. My recommendation to A2: evolve text (constitution, prompts, scenario mixes) every generation and bake a LoRA only for winners every N generations.

### R2. Pinned "known-good" stack for the V100 pair

One Python environment, frozen, with an offline copy of every wheel.

| Component | Pin | Why | Link |
|---|---|---|---|
| OS | A Linux LTS release whose repositories still carry the 580 proprietary driver; exact choice [unknown] - check before installing | Driver is the constraint | - |
| NVIDIA driver | **580.196.11** (or newest 580.x), **proprietary** kernel modules, not "open" | Last branch for Volta; open modules exclude V100 | https://github.com/NVIDIA/open-gpu-kernel-modules/tags |
| CUDA toolkit (only for compiling llama.cpp) | **12.8** | llama.cpp includes Volta only for toolkits below 13 | https://raw.githubusercontent.com/ggml-org/llama.cpp/master/ggml/src/ggml-cuda/CMakeLists.txt |
| Python | **3.12** | Supported by PyTorch 2.14 and required by 1Cat-vLLM; PyTorch 2.15 needs 3.11+ anyway | https://github.com/1CatAI/1Cat-vLLM |
| PyTorch | **2.14.1+cu126** (from download.pytorch.org, not the default PyPI wheel) | Last official build with Volta | https://github.com/pytorch/pytorch/releases/tag/v2.15.0 |
| transformers | **5.17.0** if Unsloth is used, otherwise current 5.27.0 | Needs Qwen3.5 model code; Unsloth caps it | https://pypi.org/pypi/transformers/json |
| PEFT | **0.22.0** | LoRA | https://pypi.org/pypi/peft/json |
| TRL | **1.15.0** with Unsloth, else 1.20.0 | DPO trainer | https://pypi.org/pypi/trl/json |
| bitsandbytes | **0.50.2** | 4-bit loading for QLoRA | https://pypi.org/pypi/bitsandbytes/json |
| Unsloth (optional) | **2026.12.5** with its cu126 / torch 2.14.0 extra | Only if Phase 0 shows it works and helps | https://pypi.org/pypi/unsloth/json |
| Attention setting | `attn_implementation="sdpa"` (or "eager"); never "flash_attention_2" | FA2 is Ampere+ | https://raw.githubusercontent.com/Dao-AILab/flash-attention/main/README.md |
| Precision | fp16 autocast + gradient scaler; LoRA weights kept in fp32 | No bf16 on Volta | V100_CHECKLIST.md |
| Inference engine | **llama.cpp b13132 or newer**, built from source against CUDA 12.8 (or the prebuilt `ubuntu-cuda-12.8-x64` archive) | Works, measured, supports parallel slots, LoRA hot-swap, MTP | https://github.com/ggml-org/llama.cpp/releases |
| Optional fast engine | 1Cat-vLLM 1.6.0 in its **own** environment (it pins torch 2.10.0+cu128) | Only if it beats llama.cpp in Phase 0 | https://github.com/1CatAI/1Cat-vLLM |

**Terms:** *autocast* runs most maths in 16-bit to save memory and time. *Gradient scaler* multiplies the loss so tiny 16-bit gradients do not round to zero ("loss scaling"). *SDPA* is PyTorch's built-in attention function.

**Second environment for the RTX 3080 (same machine, same 580 driver):** the 3080 is Ampere, so it can use current PyTorch 2.15 (CUDA 13 wheels need "driver 580 or newer" [verified]), bf16, FlashAttention 2, upstream vLLM and ExLlamaV3. Hide the V100s from that environment with `CUDA_VISIBLE_DEVICES` and set `CUDA_DEVICE_ORDER=PCI_BUS_ID` so card numbers never shuffle [inferred].

### R3. "Avoid" table (for the V100 environment)

| Do not use | Reason | Link |
|---|---|---|
| PyTorch 2.15+ ; any cu128/cu129/cu13x wheel of 2.11+ | No Volta kernels | https://github.com/pytorch/pytorch/releases |
| `nvidia-driver-*-open`, driver 590 and newer | Open modules are Turing+; 580 is the last Volta branch | open-gpu-kernel-modules README |
| CUDA toolkit 13.x | Volta removed | llama.cpp CMakeLists; PyTorch 2.15 notes |
| Upstream vLLM (0.33+ certainly; older versions unproven) | CUDA 13-only wheels | https://github.com/vllm-project/vllm/releases |
| SGLang, ExLlamaV3 | CUDA 13 kernels / Turing+ only | links in F4 |
| TGI | Maintenance mode | TGI README |
| flash-attn, `flash_attention_2` | Ampere+ | FA README |
| `torch_dtype=bfloat16`, `--bf16` flags (including in OCT's scripts) | No bf16 on Volta; silent slow path or NaN | V100_CHECKLIST.md |
| FP8 / NVFP4 / MXFP4 model files (for example `Qwen3.8-27B-FP8`) | Need capability 8.9 or newer | V100_CHECKLIST.md |
| bitsandbytes 8-bit **training** | Works but is slow and needs both cards for a 27B [inferred]; use 4-bit | - |

### R4. VRAM math

**Formulas**

1. **Weights** = parameters x bytes per parameter. fp16 = 2 bytes. 8-bit is about 1.06 bytes in GGUF Q8_0. 4-bit Q4_K_M is about 0.62 bytes (file sizes above divided by parameter count).
2. **KV cache** (the saved attention keys and values for every token already read) = `2 x attention_layers x KV_heads x head_dim x context_tokens x bytes_per_number x sequences`.
   - Qwen3.5-9B: 2 x 8 x 4 x 256 x 2 bytes = **32 KiB per token**.
   - Qwen3.5/3.6/3.8-27B: 2 x 16 x 4 x 256 x 2 = **64 KiB per token**.
   - For comparison, classic Qwen3-32B: 2 x 64 x 8 x 128 x 2 = 256 KiB per token (4x more).
   - Only the full-attention layers (1 in 4) need this. Each Gated DeltaNet layer keeps a fixed state of `value_heads x 128 x 128` numbers: about 50 MB (9B) or 150 MB (27B) per sequence in fp32, regardless of context length. [inferred from config.json and the Transformers source]
3. **Training extras**
   - **LoRA parameters** = `rank x (inputs + outputs)` per adapted matrix. All linear layers, rank 64: about 168M (9B) / 445M (27B). Rank 16: 42M / 111M. Memory for weights + gradients + Adam optimiser state = 4 copies in fp32: rank 64 = **2.7 GB (9B) / 7.1 GB (27B)**; rank 16 = 0.7 / 1.8 GB. [estimated]
   - **Activations** (intermediate results kept for the backward pass). *Gradient checkpointing* keeps only one hidden state per layer and recomputes the rest, trading about 25-33% more time for much less memory. With checkpointing: `layers x tokens x hidden x 2 bytes` plus about 1-3 GB working space. Without: roughly `layers x tokens x (8 x hidden + 4 x FFN) x 2 bytes`. [estimated rule of thumb]
   - **DPO reference pass:** DPO compares the trained model with the untouched original on two answers (chosen and rejected). With LoRA the "original" is the same weights with the adapter switched off, so it costs time, not extra weight memory; each pair is two sequences in the batch. Reference scores can be pre-computed once. [inferred]
   - **Fixed overhead:** about 1-1.5 GB per process (CUDA context, buffers, fragmentation). [estimated]
4. A "32 GB" V100 shows about 31.7 GiB usable. [inferred]

**Inference**

| Case | Weights | + KV at 8K / 32K context | Total (1 sequence) | Fits? |
|---|---|---|---|---|
| 9B fp16 | 16.7 GiB | 0.25 / 1.0 GiB | about 18-19 GiB | **One card** |
| 9B 8-bit (Q8_0) | 8.9 GiB | same | about 10-11 GiB | One card; not the 3080 |
| 9B 4-bit (Q4_K_M) | 5.3 GiB | same | about 6.5-7.5 GiB | One card; RTX 3080 yes; RTX 3070 only with 8K context or less |
| 27B fp16 | 50.1 GiB | 0.5 / 2.0 GiB | about 53-55 GiB | **Needs both cards** (63.4 GiB total); about 8 GiB left for extra slots |
| 27B 8-bit (Q8_0) | 26.6 GiB | same | about 28-30 GiB | One card, tight (32K context is the practical limit); comfortable across two |
| 27B 4-bit (Q4_K_M) | 15.6 GiB | same | about 17-19 GiB | **One card** with room for 16 slots x 8K context (8 GiB of KV) |

Weights [verified file sizes]; totals [estimated].

**Training** (micro-batch = sequences processed at once; larger "batch 32" is reached by accumulating gradients over several micro-batches)

| Case | Base weights | LoRA + optimiser | Activations | Total | Fits? |
|---|---|---|---|---|---|
| 9B LoRA fp16, rank 64, checkpointing, 2 x 1,024 tokens (DPO pair) | 17.9 GB | 2.7 GB | about 1.5 GB | **about 24 GB** | One card |
| 9B LoRA fp16, rank 64, checkpointing, 1 x 3,072 tokens (SFT) | 17.9 | 2.7 | about 3 | **about 25 GB** | One card (micro-batch 2 is borderline) |
| 9B LoRA fp16, **no** checkpointing, 2 x 1,024 | 17.9 | 2.7 | about 11 | about 33 GB | **Does not fit one card**; micro-batch 1 does |
| 9B QLoRA 4-bit, rank 64, checkpointing, 4 x 1,024 | about 8 GB (4.0 quantised body + 4.1 fp16 vocabulary tables) | 2.7 | about 2.5 | **about 15 GB** | One card easily; also allows one training job per card |
| 27B QLoRA 4-bit, **rank 16**, checkpointing, 2 x 1,024 (DPO pair) | about 19 GB (13.6 + 5.1) | 1.8 | about 2.5 | **about 25 GB** | **One card.** Two cards can each hold a copy (data-parallel training) |
| 27B QLoRA 4-bit, rank 64, checkpointing, 1 x 3,072 | about 19 | 7.1 | about 3.5 | **about 31 GB** | Edge of one card - expect out-of-memory. Lower the rank to 16-32 or split the model across both cards |
| 27B LoRA 8-bit, rank 16 | about 30 | 1.8 | about 3 | about 36 GB | Both cards, slow; not recommended |
| 27B LoRA fp16, rank 16 | 53.8 | 1.8 | about 3 | about 61 GB | **Does not fit in practice** on 64 GB (no headroom, uneven split) |
| 27B LoRA fp16, rank 64 | 53.8 | 7.1 | about 3.5 | about 66 GB | **Does not fit.** Rent one 80 GB card |

All [estimated]. Biggest uncertainty: the hybrid layers' fp32 working memory. The QA-LoRA paper ran 4-bit QLoRA of 7B, 13B and 33B models on single Tesla V100s, which supports "a ~30B QLoRA fits on one card" [verified text: https://huggingface.co/papers/2309.14717].

### R5. Training speed and wall-clock

**How the estimate is built** (no V100 LoRA benchmark for these models exists that I could open):

1. Measured anchor: full fine-tuning of Llama-2-7B on A800 80GB cards (A100 class) ran at 19,348 tokens/s on 8 GPUs = about 2,418 tokens/s per GPU [verified: https://huggingface.co/papers/2311.03687].
2. V100 is about 0.4x an A100 for mixed-precision training (125 vs 312 TFLOPS peak) [estimated].
3. LoRA skips weight gradients for the frozen model: about 1.5x faster than full fine-tuning [estimated].
4. Scale by parameter count; checkpointing x 0.75; "LoRA achieves approximately 2x higher throughput than QLoRA" [verified: same paper]; hybrid-layer pure-PyTorch penalty x 0.8 [estimated, the weakest link].

| Job | Planning speed (per V100) | Range |
|---|---|---|
| 9B LoRA fp16, checkpointing | **700 tokens/s** | 400-1,000 |
| 9B QLoRA 4-bit | **350 tokens/s** | 200-550 |
| 27B QLoRA 4-bit | **110 tokens/s** | 60-180 |
| Both cards, one copy each (data-parallel) | x 1.8 | - |

**Wall-clock for one "bake"** at Open Character Training scale. Assumptions: 2,500 DPO pairs averaging 600 tokens per answer (pair count is my assumption), plus the paper's 12,000 introspection transcripts averaging 1,500 tokens. That is about 22 million training tokens (DPO 3M + reference pass 1M + SFT 18M).

| Model and method | 1x V100 | 2x V100 | Electricity (2 cards, 200 W caps) |
|---|---|---|---|
| 9B LoRA fp16 | about 9 h | **about 5 h** | about 3 kWh, US$0.55 |
| 9B QLoRA 4-bit | about 17 h | about 10 h | about 6 kWh |
| 27B QLoRA 4-bit | about 56 h | **about 31 h** | about 19 kWh, US$3.45 |
| 27B LoRA bf16 on a rented A100 80GB | - | about 9 h rented | see R7 |

A 10x smaller dataset takes 10x less time. All [estimated].

**Nightly sleep cycle (my assumptions):** 20 reflection prompts (3,000 tokens in, 500 out), 300 self-written training samples of 800 tokens, then a small LoRA update on 500 samples x 1,000 tokens x 2 passes (1M training tokens), then a 200-prompt regression and drift check, then convert and reload.

| Step | 9B Mei | 27B Mei |
|---|---|---|
| 1. Reflect | 2 min | 5 min |
| 2. Write training samples | 10 min | 30 min |
| 3. LoRA update (both cards) | 15 min (fp16 LoRA) | 85 min (QLoRA) |
| 4. Regression + drift gate | 10 min | 25 min |
| 5. Convert adapter, reload, archive old version | 5 min | 10 min |
| **Total** | **about 45 min** | **about 2.5-3 h** |
| Energy | about 0.5 kWh | about 1.7 kWh, US$0.30 |

All [estimated]. Both fit inside a night. Archiving every nightly adapter is cheap: 0.2-1.8 GB each.

### R6. Physical build, power and cost

**Power budget (DC watts inside the PC)**

| Part | Peak | Source |
|---|---|---|
| Ryzen 9 5900X | 142 W (105 W rating x 1.35 socket limit) | [inferred from AMD's standard limit] |
| RTX 3080 10GB | 320 W | [inferred from NVIDIA's published rating, not re-opened today] |
| 2x V100 SXM2 | 600 W uncapped / 500 W at 250 W caps / 400 W at 200 W caps | [search-only rating] |
| Motherboard, RAM, drives, case fans | about 100 W | [estimated] |
| Adapter board switch chip + V100 cooling fans or pumps | about 40 W | [estimated] |

| Scenario | Sum | Share of 1200 W | Verdict |
|---|---|---|---|
| Everything at peak, no caps | **1,202 W** | 100% | **Not safe** |
| V100s capped 250 W, 3080 at full load | 1,102 W | 92% | Too tight for continuous use |
| V100s capped 200 W, 3080 at full load | 1,002 W | 84% | Acceptable short-term |
| V100s capped 200 W, 3080 capped 220 W | 902 W | 75% | **Good for 24/7** |
| V100s capped 250 W, 3080 idle (about 20 W) | 802 W | 67% | **Good for training runs** |

**Rule:** keep sustained load at or below 80% of the PSU rating (960 W). So: **250 W caps only when the 3080 is idle; 200 W caps when all three GPUs work.** [inferred]

**Capping commands and expected loss**

1. Read the allowed range first: `nvidia-smi -q -d POWER` (look for "Min Power Limit" and "Max Power Limit").
2. Set it: `sudo nvidia-smi -i <index> -pl 200`. It resets at reboot, so put it in a startup service together with `nvidia-smi -pm 1` (persistence mode).
3. Expected slowdown: **250 W: 0-5%; 200 W: 3-10% for training, 0-3% for single-stream chat** [estimated]. Basis: on 250 W V100s, a 200 W cap barely changed training time and 150 W cost 6.8% [search-only: arXiv 2205.09646].

**Heat and electricity**

- Formula: `wall_watts = DC_watts / 0.90` (PSU efficiency assumed 90%). `BTU per hour = wall_watts x 3.412`. `cost = wall_kW x hours x price_per_kWh`.
- Example price: **US$0.1817 per kWh**, US residential average, September 2026 [search-only: EIA]. The owner's real rate is an open question.

| Mode | DC | Wall | Heat | kWh/day | Cost/day | Cost/month |
|---|---|---|---|---|---|---|
| 24/7 full load, 2x 250 W caps (3080 idle) | 650 W | 722 W | 2,464 BTU/h | 17.3 | US$3.15 | **US$96** |
| 24/7 full load, 2x 200 W caps | 550 W | 611 W | 2,085 BTU/h | 14.7 | US$2.66 | **US$81** |
| Idle, powered on (2x 45 W V100 + 3080 + host) | 175 W | 194 W | 663 BTU/h | 4.7 | US$0.85 | **US$26** |
| Realistic: 6 h/day at 200 W caps + 18 h idle | - | - | - | 7.2 | US$1.30 | **US$40** |

All [estimated]. For scale: 2,000-2,500 BTU/h is about half a small space heater, all year, in one room.

**Design consequence:** idle V100s cost about US$26/month for nothing. Put always-on duties on the M1 Max and let the training box sleep or power off, waking it on schedule or on demand (wake-on-LAN). [inferred]

**NVLink (the direct GPU-to-GPU cable):** *nice to have, not required.*

- **Does not matter:** one model per card (the default in this plan); llama.cpp layer split; QLoRA with one model copy per card, where only the small LoRA gradients cross each step. [inferred]
- **Helps:** "tensor-parallel" serving where both cards compute every token together. One blog measured 715 vs 483 t/s with and without NVLink on two RTX 3090s under vLLM [search-only: https://craftrigs.pages.dev/articles/multi-gpu-scaling-local-llm-rtx-3090]. In this plan that means 27B fp16 across both cards, or the 1Cat fork.
- Do not pay a large premium for it; do verify it works if the board claims it (`nvidia-smi topo -m` should show `NV2`).

**PCIe lanes on X570 with three GPUs**

1. The CPU offers the GPU slots 16 lanes in total: x16 alone or x8 + x8. A third slot is x4 through the chipset. [search-only]
2. V100s are PCIe 3.0 devices. For LLM work the link is used mainly to load the model; x8 or even x4 only makes loading slower, not generation. [search-only: https://glukhov.org/post/2025/06/llm-performance-and-pci-lanes]
3. Workable layouts: **(a)** RTX 3080 in slot 1 (x8), dual-V100 board in slot 2 (x8, shared by both V100s through the board's switch); **(b)** dual-V100 board in slot 1 split x8/x8, RTX 3080 in the chipset x4 slot.
4. Which one is possible depends on the exact motherboard model and whether its BIOS can split a slot. [unknown - owner question]

**Cooling:** SXM2 modules are bare boards meant for a server's forced airflow or a cold plate; they have no fans. Budget for either (a) one heatsink + duct + high-pressure fan per module, or (b) water blocks, which several listings bundle [search-only]. Read the limits from `nvidia-smi -q` ("GPU Slowdown Temp" / "GPU Shutdown Temp"; values [unknown]) and aim to stay 10 C below slowdown at the chosen power cap.

**Checklist before buying the dual-SXM2 board** (no specific board is recommended because I could not open any current listing or manual)

1. **Host connection:** PCIe card with on-board switch, or SlimSAS (SFF-8654 8i) cables to a host card? Is the host card included?
2. **Bifurcation:** does it require the slot to be split x8/x8, and can the owner's motherboard do that in the slot that will be used?
3. **Power inputs:** how many, and are they PCIe 8-pin or CPU/EPS 8-pin? The two look alike but are wired differently; the wrong cable can destroy the board. Does the 1200 W PSU have enough separate cables for the board **plus** the RTX 3080?
4. **Rated power:** at least 600 W for two 300 W modules.
5. **Cooling:** which heatsinks or water blocks fit, are they included, where do fans plug in?
6. **NVLink:** actually wired between the two sockets? Ask for a `nvidia-smi topo -m` screenshot showing `NV2`.
7. **Power-on sync:** does the board start with the PC (otherwise the GPUs are missing at boot)?
8. **Size and placement:** inside the case or outside it? Cable length?
9. **BIOS:** "Above 4G Decoding" must be on for two 32 GB cards. [inferred]
10. **Seller:** return policy, tested with 32 GB modules (not only 16 GB), mounting screws and torque guidance included.

### R7. Rent versus own

**Rental prices found (US$ per GPU-hour). All [search-only]; providers' own pages could not be opened. Dates as stated by the source.**

| Class | GPU | RunPod (page date unknown, seen 2026-12-10) | Vast.ai (lowest / median, 16 Nov 2026) | Lambda (2026, date unknown) |
|---|---|---|---|---|
| 24 GB | RTX 3090 | - | 0.09 / 0.20 | - |
| 24 GB | RTX 4090 | 0.34 community, 0.69-0.89 secure | 0.27 / 0.50 | - |
| 32 GB | RTX 5090 | 1.89 (one page only) | 0.37 / 0.63 | - |
| 32 GB | V100 32GB SXM2 | - | about 0.45 (May 2026) | - |
| 48 GB | RTX A6000 | 0.33 community, 0.49 secure | - | about 1.09 |
| 48 GB | A40 | 0.40-0.44 | - | - |
| 48 GB | L40S | 0.79-1.09 | 0.47 / 0.80 | not offered |
| 80 GB | A100 | PCIe 1.19 community, 2.09 secure; SXM 2.19 | 0.35 / 0.84 (40 vs 80 GB not separated) | 2.79 (80 GB) |
| 80 GB | H100 | PCIe 1.99-2.89; SXM 4.39 | 1.73 / 1.93 | 3.29 PCIe, 4.29 SXM |

Sources: https://www.runpod.io/pricing , https://markaicode.com/pricing/vast-ai-pricing/ , https://www.activepieces.com/blog/lambda-labs-pricing-gpu-cost-per-hour-2026-guide.md , https://raw.githubusercontent.com/pocketcoder-ch/v100-benchmarks-2026/main/README.md (V100 price, verified). Different RunPod pages showed different numbers; re-check the live page before budgeting.

**Phase table**

| Phase | Runs on 2x V100? | If not / if faster: rented GPU | Hours | Rough cost |
|---|---|---|---|---|
| Phase 0 benchmarks | Yes | - | 1 day | electricity only |
| Stage 1 + 2 evolution (inference) | **Yes** | - | 1-2 h per generation | US$0.10-0.25 per generation |
| Teacher answers from a 70B-class model for DPO (2,500 x 400 tokens) | Yes but slow: 70B Q4 runs at about 15 t/s across both cards [measured-elsewhere]; about 8-18 h | 1x 80 GB card | 3-5 h | US$3-14 |
| Bake a 9B LoRA | **Yes** | - | 5-9 h | under US$1 |
| Bake a 27B, 4-bit QLoRA | **Yes**, slow | optional 1x 80 GB | 31-56 h local | about US$3.50 |
| Bake a 27B, full-precision LoRA | **No** (about 61-66 GB needed) | **1x A100 80GB or H100 80GB** | about 9 h (A100) / 5-6 h (H100) | **US$8-26** (A100 at 0.84-2.79) / US$10-26 (H100 at 1.93-4.39) |
| Nightly sleep | **Yes** | - | 0.75-3 h | US$0.10-0.30 per night |
| Soul transfer to a 70B+ student (later) | QLoRA fits in 64 GB split over both cards but about 40 tokens/s: about 6 days [estimated] | 1x 80 GB (QLoRA) | 20-30 h | US$17-130 |
| 24/7 chat | Yes (or M1 Max fallback) | - | - | US$26-96 per month electricity |

**Break-even view:** one 27B full-precision bake per month on rented hardware costs about US$8-26. That is far below the price of any hardware that would remove the need.

**Later options (comparison only, not recommendations)**

| Option | What it would unlock | Cost signal | View |
|---|---|---|---|
| 2 more V100 32GB (4x = 128 GB) in a server box | Local 27B fp16 LoRA; 70B QLoRA; double evolution throughput | Used V100 32GB **SXM2 modules** sold for roughly US$425-660 each (sold listings up to April 2026; appraisal site says US$450-520, undated) [search-only: https://www.amcompute.com/appraisals/tesla-v100-sxm2-32gb , https://www.jawa.gg/product/111314/nvidia-tesla-v100-sxm2-32gb-graphics-accelerator-699-2g503-0204-210-server-gpu]; plus board, PSU, cooling; plus 400-600 W | Same frozen software problem, more heat. Only if evolution throughput becomes the bottleneck |
| RTX 5090 32GB for fast chat | About 2.2x a V100's generation speed (290 vs 129 t/s on the 7B scoreboard [verified]); bf16, FlashAttention, current vLLM | New cards listed around **US$7,500-8,000 on Amazon US in December 2026** (Zotac Solid OC US$7,499.99, MSI Gaming Trio US$7,849); used price [unknown] [search-only: https://wccftech.com/geforce-rtx-5090-price-drops-by-up-to-14-9-in-a-single-month-amazon/] | At these prices it equals about 9,000 hours of a rented A100 80GB at the Vast.ai median. **Do not buy for this project now** |

### R8. Machine roles

| Machine | Role | Why |
|---|---|---|
| **V100 pair** (Linux, frozen stack) | All training (LoRA, QLoRA, DPO, nightly sleep). Evolution runs: card 0 = candidates, card 1 = judge (or a second candidate copy). Serves 27B Mei when awake | Only place with 32 GB per card |
| **RTX 3080 10GB** (same box, separate modern environment) | Drives the monitor so the V100s stay free. Extra judge or 9B chat model during evolution (cap it to 220 W). Test bench for anything that needs bf16 or FlashAttention | Ampere: runs current software |
| **RTX 3070 PC** (8 GB, 32 GB RAM) | **Memory service:** vector index + link graph + embedding model + reranker (all under about 4 GB VRAM). Optional small judge (4B) or 9B Q4 at 8K context. Backup copy of the soul archive | Mostly idle; small models fit; keeps memory alive when the big box sleeps |
| **M1 Max 32GB** | **Always-on front door:** chat interface, scheduler and nudges, request queue, wake-on-LAN for the big box. Fallback brain: 9B Q4 at about 40 t/s (27B Q4 fits in 32 GB at an estimated 12-18 t/s) | Lowest idle power; GGUF files and GGUF LoRA adapters are portable to it [inferred] |

Embedding and judge speeds: see table rows 9-13.

### R9. Phase-0 benchmark plan (day one; a plan, not code)

| # | Measure | Tool and key setting | Record | Result that changes the plan |
|---|---|---|---|---|
| 1 | Driver and CUDA sanity | `nvidia-smi`; `nvidia-smi topo -m`; PyTorch `torch.cuda.get_arch_list()` | Driver version, both cards visible, `sm_70` in the list, NVLink shown as `NV2` or not | No `sm_70` = wrong wheel. No `NV2` = treat board as plain PCIe |
| 2 | Power-limit range | `nvidia-smi -q -d POWER` | Min / Max / default limit per card | Max below 250 W or Min above 200 W changes every power table |
| 3 | bf16 behaviour | 30-second matmul timing in fp32, fp16, bf16 | Speed of each | If bf16 is not far slower and gives no NaN, some "avoid" entries relax |
| 4 | fp16 training stability | 200 optimiser steps of Qwen3.5-9B LoRA, fp16 autocast + gradient scaler, `sdpa` attention | Loss curve, NaN/inf count, scaler value | Any NaN: keep hybrid layers in fp32 or switch to a classic model (Qwen3-14B) for a control run |
| 5 | bitsandbytes on Volta | `python -m bitsandbytes`; load 9B in 4-bit | Loads? VRAM used | Failure = no QLoRA; 27B training moves to rented GPU |
| 6 | llama.cpp single stream | `llama-bench`, prompt 512 / generate 128, flash-attn on and off; Qwen3.5-9B and a 27B at Q4_K_M, Q8_0, F16 | Prefill t/s and generation t/s for each | More than 30% below table rows 1, 3, 5, 8: rescale A2's numbers |
| 7 | Parallel throughput | `llama-batched-bench -npl 1,2,4,8,16,32` and a real `llama-server -np 16` load test | Total t/s per slot count; VRAM per slot | If 16 slots gives less than 3x single, the evolution loop takes about 2x longer than R1 |
| 8 | Two-card modes | 27B Q8_0 with `-sm layer` vs `-sm tensor`; and two independent servers | t/s for each | If tensor split is clearly faster, NVLink earns its keep |
| 9 | MTP speculative decoding | `--spec-type draft-mtp` on a 27B | Single-stream t/s with and without | 1.3x or more: turn on for chat |
| 10 | Prompt caching | Same 4K-token system prompt, 20 requests, `cache_prompt` on | Time to first token, cold vs warm | If caching fails with hybrid layers, prefill cost in R1 doubles |
| 11 | 1Cat-vLLM (optional) | Its own environment; an AWQ 27B; 1 and 16 clients | t/s, crashes, long-prompt behaviour | Use only if at least 1.5x llama.cpp and stable for 1 hour |
| 12 | Tiny LoRA run | 9B fp16 LoRA rank 64, 200 steps, micro-batch 2 x 1,024 tokens, checkpointing on and off | Training tokens/s, peak VRAM | Replaces the 700 tokens/s guess in R5 |
| 13 | Tiny QLoRA run | 27B 4-bit, rank 16, 100 steps, 1 x 2,048 tokens | Training tokens/s, peak VRAM | Under 60 tokens/s or over 30 GB: 27B bakes go to rental |
| 14 | Tiny DPO run | TRL DPO trainer, 100 pairs, 9B | Seconds per pair, VRAM, loss finite | If DPO is over 4x the cost of SFT per token, pre-compute reference scores |
| 15 | Two-card training | Same as 12 with one copy per card | Speed-up versus one card | Under 1.5x: train on one card and keep the other for serving |
| 16 | Adapter to GGUF | Convert the tiny LoRA with llama.cpp's converter; load with `--lora`; compare 20 answers against the PyTorch model | Works? Answers match? | If conversion does not support Qwen3.5, merge then re-quantise (slower nightly step) |
| 17 | Thermals under cap | 60-minute full load at 200 W and at 250 W | Peak temperature, fan noise, any throttling, t/s at each cap | Within 10 C of slowdown: improve cooling before any long run |
| 18 | Wall-socket power | Plug-in power meter: idle, one card, both cards, all three GPUs | Watts at the wall | Replaces every row in the electricity table |
| 19 | 3080 and 3070 roles | `llama-bench` with 9B Q4_K_M on each; embedding batch of 1,000 passages on the 3070 | t/s; passages/s | Decides where the judge and the memory service live |
| 20 | M1 Max | `llama-bench` 9B Q4_K_M (Metal) | Prefill and generation t/s | Under 20 t/s: use a 4B fallback instead |

### R10. Assumptions about other workstreams

1. **A2 (evolution):** variants are mostly text (prompts/constitutions), not one LoRA per variant; P = 16, S = 40, K = 3, 1,500 new prompt tokens and 300 output tokens per turn; one judge call of 2,000 in / 150 out per scenario.
2. **A3 (training):** LoRA rank 64 on all linear layers for 9B; rank 16-32 for 27B; Open Character Training scale = 2,500 DPO pairs (assumed) + 12,000 transcripts; gradient checkpointing on; trainer is TRL/PEFT rather than OpenRLHF (which needs its `--bf16` flag changed).
3. **A4 (evals):** the judge is a local 27B at 4-bit on the second V100, or a 9B on the RTX 3080; no cloud judge.
4. **A5 (memory):** embedding model of 0.6B or smaller plus a reranker; a few hundred new memories per day; vector and graph stores run on CPU/RAM of the RTX 3070 PC.
5. **A7 (licences):** Apache-2.0 for Qwen3.5/3.6/3.8 and Gemma 4 as shown on the model cards; A7 should read the Gemma 4 licence page the card links to. No Claude or Gemini outputs are assumed as training data: Anthropic's consumer terms appear to forbid using the service "to develop or train any artificial intelligence or machine learning algorithms or models" that compete [search-only: https://www.anthropic.com/legal/consumer-terms]; Gemini terms not checked here.

### Second opinion (agy): not available in this environment

`command -v agy` returned nothing. Questions I would have asked, for the owner to run later:

1. "For llama.cpp on a Tesla V100 32GB with a 27B Q4_K_M hybrid (Gated DeltaNet) model, what total tokens/s should 16 parallel slots give, and is my estimate of about 5x single-stream reasonable?"
2. "Will fp16 autocast LoRA training of Qwen3.5-9B be numerically stable on Volta with Transformers' pure-PyTorch Gated DeltaNet path, and what tokens/s should one V100 reach?"
3. "On a 1200 W PSU with a 5900X, an RTX 3080 and two 300 W V100 SXM2 modules, are 200 W caps enough, and is NVLink worth paying for if I mostly run one model per card?"

---

## Open questions for the owner

1. **Which exact X570 motherboard?** Decides slot layout, whether a slot can be split x8/x8, and therefore which dual-SXM2 board design can work.
2. **Which exact 1200 W PSU model** and how many separate 8-pin PCIe and EPS cables does it have?
3. **What is your electricity price per kWh** (and country)? The tables use the US average.
4. **How much system RAM and free NVMe space** is in the 5900X box? A 27B in fp16 is 54-56 GB on disk; 64 GB RAM is the fork's own recommendation [verified: 1Cat README].
5. **Will the big box be on 24/7, or may it sleep** and be woken by the M1 Max? (About US$26/month difference.)
6. **Which M1 Max GPU variant** (24-core or 32-core)? And is the RTX 3070 PC on Linux or Windows?
7. **Is Mei text-only?** If yes, the vision encoder can be dropped everywhere (saves about 0.9 GB).
8. **27B target:** Qwen3.5-27B as written, or the newer Qwen3.8-27B (same shape and licence)?
9. **Noise and heat tolerance:** where does the box live? This decides air versus water cooling.
10. **How large will a "bake" really be?** 12,000 transcripts (paper scale) or closer to 1,000-2,000?

---

## Risks

1. **Frozen stack.** PyTorch 2.14.1 gets no fixes. Libraries keep raising their minimum PyTorch (xformers already needs 2.10; Unsloth caps at below 2.15 today). Mitigation: keep an offline wheel folder and a container image; building PyTorch from source with CUDA 12.x and `TORCH_CUDA_ARCH_LIST=7.0` is the fallback [verified as documented option: V100_CHECKLIST.md].
2. **Hybrid layers on Volta are untested.** Transformers uses optional fast kernels for Gated DeltaNet and falls back to pure PyTorch in fp32 [verified]. Speed and memory on a V100 are unknown; a forum thread exists about the fast kernels on sm_70 [search-only: https://discuss.pytorch.org/t/use-flash-linear-attention-on-sm-70-gpu/226039]. Mitigation: Phase-0 steps 4, 12, 13; fallback classic model.
3. **Parallel-throughput numbers are extrapolated** from a 3.8B model on other GPUs. If wrong by 2x, evolution takes 2x longer. Mitigation: Phase-0 step 7 before A2 fixes population sizes.
4. **LoRA-to-GGUF conversion for Qwen3.5 is unverified.** If unsupported, nightly sleep needs merge + re-quantise.
5. **PSU margin.** Uncapped peak is 1,202 W on a 1,200 W unit. A forgotten power cap after reboot is the likely failure. Mitigation: startup service; wall meter.
6. **Cooling bare SXM2 modules in a desktop** is a custom job; poor contact kills cards.
7. **Adapter board uncertainty:** grey-market boards, mixed 8-pin standards, missing host cards.
8. **Prices are search-only** and volatile (GPU and memory prices rose sharply in 2026). Re-check on the day.
9. **Driver end of life.** The 580 branch is the last for Volta and reportedly moves to security-only updates [search-only]; a future kernel may stop building it. Mitigation: pin the kernel.
10. **1Cat-vLLM** is a fast-moving single-vendor fork with vendor-reported numbers and one independently reported long-prompt crash [verified: V100_CHECKLIST.md]. Do not depend on it.

---

## What I would cut

1. **27B fp16 inference across both cards** (10 t/s). Use Q8_0 on one card or Q4_K_M.
2. **Full-precision 27B LoRA locally.** Use QLoRA locally, or rent 80 GB for 9 hours.
3. **bitsandbytes 8-bit training, xformers, DeepSpeed/OpenRLHF, TGI, SGLang** on the V100 box.
4. **Buying an RTX 5090 or two more V100s now.** Rent for the rare big job instead.
5. **Paying extra for NVLink** if a cheaper board without it is otherwise better.
6. **Running the V100 box 24/7** just to answer chat. Let the M1 Max front the system.
7. **Starting with 27B.** Do Stage 1 and Stage 2 with the 9B (5-hour bakes, 50-minute generations), then repeat the winning recipe on a 27B.
8. **The vision encoder,** unless Mei needs to see.

---

## Sources

**Opened today (2026-12-10)**

- PyTorch releases and 2.15.0 notes: https://github.com/pytorch/pytorch/releases , https://github.com/pytorch/pytorch/releases/tag/v2.15.0 , https://github.com/pytorch/pytorch/releases/tag/v2.14.0
- PyTorch issue on dropping old architectures: https://github.com/pytorch/pytorch/issues/157517
- NVIDIA open kernel modules, tags and 580.196.11 README: https://github.com/NVIDIA/open-gpu-kernel-modules/tags , https://raw.githubusercontent.com/NVIDIA/open-gpu-kernel-modules/580.196.11/README.md
- llama.cpp: https://github.com/ggml-org/llama.cpp/releases , https://raw.githubusercontent.com/ggml-org/llama.cpp/master/ggml/src/ggml-cuda/CMakeLists.txt , https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/server/README.md , https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/batched-bench/README.md
- llama.cpp benchmark discussions: https://github.com/ggml-org/llama.cpp/discussions/15013 (CUDA scoreboard), https://github.com/ggml-org/llama.cpp/discussions/18030 (batched), https://github.com/ggml-org/llama.cpp/discussions/4167 (Apple Silicon)
- V100 benchmarks 2026: https://raw.githubusercontent.com/pocketcoder-ch/v100-benchmarks-2026/main/README.md , https://raw.githubusercontent.com/pocketcoder-ch/v100-benchmarks-2026/main/docs/FULL_REPORT.md , https://raw.githubusercontent.com/pocketcoder-ch/v100-benchmarks-2026/main/docs/V100_CHECKLIST.md
- vLLM releases: https://github.com/vllm-project/vllm/releases ; 1Cat-vLLM: https://github.com/1CatAI/1Cat-vLLM
- FlashAttention: https://raw.githubusercontent.com/Dao-AILab/flash-attention/main/README.md
- bitsandbytes: https://raw.githubusercontent.com/bitsandbytes-foundation/bitsandbytes/main/README.md , https://github.com/bitsandbytes-foundation/bitsandbytes/releases , https://pypi.org/pypi/bitsandbytes/json
- Unsloth: https://raw.githubusercontent.com/unslothai/unsloth/main/README.md , https://pypi.org/pypi/unsloth/json
- PyPI metadata: https://pypi.org/pypi/peft/json , https://pypi.org/pypi/trl/json , https://pypi.org/pypi/transformers/json , https://pypi.org/pypi/deepspeed/json , https://pypi.org/pypi/xformers/json
- Ollama GPU docs: https://raw.githubusercontent.com/ollama/ollama/main/docs/gpu.mdx
- ExLlamaV3: https://raw.githubusercontent.com/turboderp-org/exllamav3/master/README.md ; SGLang pins: https://raw.githubusercontent.com/sgl-project/sglang/main/python/pyproject.toml ; TGI: https://raw.githubusercontent.com/huggingface/text-generation-inference/main/README.md
- Transformers Qwen3.5 model code: https://raw.githubusercontent.com/huggingface/transformers/main/src/transformers/models/qwen3_5/modeling_qwen3_5.py
- Open Character Training: https://github.com/maiush/OpenCharacterTraining , https://raw.githubusercontent.com/maiush/OpenCharacterTraining/main/finetuning/distillation/llama.sh , https://raw.githubusercontent.com/maiush/OpenCharacterTraining/main/finetuning/introspection/llama.sh , paper via https://huggingface.co/papers/2511.01689
- Papers via Hugging Face: https://huggingface.co/papers/2311.03687 (runtime of fine-tuning), https://huggingface.co/papers/2309.14717 (QA-LoRA, trained on V100s)
- Hugging Face model pages (config, README, licence, file sizes): https://huggingface.co/Qwen/Qwen3.5-9B , https://huggingface.co/Qwen/Qwen3.5-27B , https://huggingface.co/Qwen/Qwen3.6-27B , https://huggingface.co/Qwen/Qwen3.8-27B , https://huggingface.co/unsloth/Qwen3.5-9B-GGUF , https://huggingface.co/unsloth/Qwen3.5-27B-GGUF , https://huggingface.co/unsloth/Qwen3.8-27B-GGUF , https://huggingface.co/google/gemma-4-31B-it , https://huggingface.co/google/gemma-4-12B-it , https://huggingface.co/mistralai/Mistral-Small-3.2-24B-Instruct-2506 , https://huggingface.co/Qwen/Qwen3-32B , https://huggingface.co/Qwen/Qwen3-14B

**Search-only (page could not be opened from this session; re-check)**

- NVIDIA 580 = last Volta branch: https://forums.developer.nvidia.com/t/unix-graphics-feature-deprecation-schedule/60588/13 ; https://www.tomshardware.com/pc-components/gpu-drivers/nvidia-to-axe-maxwell-pascal-and-volta-gpus-with-end-of-driver-support-580-series-drivers-will-be-the-last-to-support-gtx-900-and-1000-cards
- CUDA 13 removal of Volta: https://docs.nvidia.com/cuda/archive/13.0.0/cuda-toolkit-release-notes/
- PyTorch notices: https://dev-discuss.pytorch.org/t/notice-cuda-12-6-wheels-will-no-longer-be-published-from-pytorch-2-15-drops-maxwell-pascal-volta/3432
- vLLM forum on V100: https://discuss.vllm.ai/t/support-for-v100-sm-70-on-vllm-0-20/2605
- V100 specs: https://www.techpowerup.com/gpu-specs/tesla-v100-sxm2-32-gb.c3185 ; NVIDIA datasheet: https://images.nvidia.com/content/technologies/volta/pdf/tesla-volta-v100-datasheet-letter-fnl-web.pdf
- Power limits and idle draw: https://forums.developer.nvidia.com/t/nvidia-smi-slow-process-listing-not-persistance-related/115147 ; https://forums.developer.nvidia.com/t/v100-gpu-on-new-workstation-getting-very-warm-when-idle/290935 ; https://docs.nvidia.com/deploy/nvidia-smi/index.html
- Power-capping study on V100s: https://arxiv.org/pdf/2205.09646
- Dual-SXM2 boards: https://miyagadget.page/en/blog/2026/09/17/tesla-v100-dual-sxm2-nvlink-review-en/ ; https://blog.rexyuan.com/2025/09/30/v100/ ; https://www.hackster.io/dilshan-jayakody/building-a-dual-v100-ai-workstation-for-local-llms-9eb327 ; https://www.ebay.de/itm/136650603825
- PCIe and NVLink: https://www.cgdirector.com/guide-to-pcie-lanes/ ; https://glukhov.org/post/2025/06/llm-performance-and-pci-lanes ; https://computingforgeeks.com/?p=191488 ; https://craftrigs.pages.dev/articles/multi-gpu-scaling-local-llm-rtx-3090
- Qwen3.6-27B on RTX 3090: https://www.contextstudios.ai/local-ai/alesha-pro--qwen36-27b-q4km-mtp-200k-1x3090
- Electricity: https://www.eia.gov/electricity/monthly/update/print-version.php
- Rental prices: https://www.runpod.io/pricing ; https://markaicode.com/pricing/vast-ai-pricing/ ; https://www.activepieces.com/blog/lambda-labs-pricing-gpu-cost-per-hour-2026-guide.md
- Hardware prices: https://www.amcompute.com/appraisals/tesla-v100-sxm2-32gb ; https://www.jawa.gg/product/111314/nvidia-tesla-v100-sxm2-32gb-graphics-accelerator-699-2g503-0204-210-server-gpu ; https://wccftech.com/geforce-rtx-5090-price-drops-by-up-to-14-9-in-a-single-month-amazon/
- Anthropic consumer terms: https://www.anthropic.com/legal/consumer-terms
