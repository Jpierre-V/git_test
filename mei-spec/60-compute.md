# 60 - Compute and hardware plan (A6)

Status: DRAFT v0 (2026-12-10). Throughput table is a first rough pass; other sections still being filled.

## Summary (5 bullets)

- (pending)

## Findings

(pending - see scratch notes; being filled)

## Recommended design

### THROUGHPUT TABLE FOR A2 (rough v0, 2026-12-10 - to be refined)

Unit: tokens per second (t/s) of generated text. "Single" = one request at a time. "Parallel" = total across all simultaneous requests.

| Model + quant | Hardware | Single stream t/s | Parallel total t/s | Label |
|---|---|---|---|---|
| ~9B, 4-bit GGUF (Q4_K_M) | 1x V100 32GB | 65-105 | ~200-350 at 8 slots | single: measured-elsewhere for 8-9B classic transformers on V100 32GB (Ollama Q4_K_M: 66-105 t/s) [pocketcoder V100 benchmarks](https://raw.githubusercontent.com/pocketcoder-ch/v100-benchmarks-2026/main/README.md); parallel: estimated (3-4x single) |
| ~27B, 4-bit GGUF (Q4_K_M) | 1x V100 32GB | 25-33 | ~60-100 at 4-8 slots | single: measured-elsewhere (gemma 27B 32.8 t/s, 32B models 25-28 t/s, same source); parallel: estimated |
| ~9B fp16 (18 GB) | 1x V100 32GB | 30-45 | ~150-300 at 8 slots | estimated |
| ~27B fp16 (54 GB) | 2x V100 32GB (does not fit on 1) | 7-11 | ~30-60 | estimated |
| ~27B 4-bit | 2x V100, one copy per card | 25-33 each | 2x the 1-card number | estimated (two independent servers) |

RTX 3080 10GB / RTX 3070 8GB rows: pending.

(rest pending)

## Open questions for the owner

(pending)

## Risks

(pending)

## What I would cut

(pending)

## Sources

- https://raw.githubusercontent.com/pocketcoder-ch/v100-benchmarks-2026/main/README.md
- https://github.com/ggml-org/llama.cpp/discussions/15013
- https://github.com/pytorch/pytorch/releases
- https://github.com/1CatAI/1Cat-vLLM
- https://huggingface.co/Qwen/Qwen3.5-9B , https://huggingface.co/Qwen/Qwen3.5-27B
