# 03 - FIRST EXPERIMENTS

The 10 cheapest experiments that de-risk the plan, in order. Each runs in under a day on 2x V100 32GB. Written 2026-12-10; none has been run.

**How to use this list**
- Do them in order. E1 to E5 are "benchmark day". E6 to E10 need the small exam harness from build phase P1 (the 30 sample scenarios in `40-evals.md` D13 are enough to start).
- Each has a **deciding number**. Write the result in a log, even when it passes.
- "If it fails" says what changes in the plan, so a bad result still moves you forward.
- All times are estimates.

| # | Experiment | Kills which unknown | Time |
|---|---|---|---|
| E1 | Stack, power and heat check | Does the box run at all, safely? | 2 h |
| E2 | Real inference speed | Every time estimate in the plan | 3 h |
| E3 | fp16 LoRA smoke test | Can the hybrid model train on a V100? | 2 h |
| E4 | DPO smoke test and peak memory | Does the bake fit on one card? | 3 h |
| E5 | Train-to-serve parity | Is the served file the model that was trained? | 3 h |
| E6 | Baseline and noise on the mini-exam | Is there room to improve, and how noisy is the score? | 4 h |
| E7 | Does a warm prompt cost honesty? | The flattery risk, on this exact model | 3 h |
| E8 | Micro-bake | The proxy gap: does a persona survive baking without hurting tasks and honesty? | 8 to 10 h |
| E9 | Judge agreement pilot | Can a local judge grade like the owner? | 4 h |
| E10 | One evolution generation, timed | Does the loop work with a local mutator? | 4 h |

---

## E1. Stack, power and heat check

**Question:** does the pinned software see both V100s, and can the box run flat out without tripping the power supply or overheating?

**Steps**
1. `nvidia-smi` and `nvidia-smi topo -m`: both cards, driver 580.x, NVLink shown or not.
2. In Python: confirm `sm_70` is in PyTorch's architecture list.
3. Read the allowed power-cap range; set 200 W and 250 W; confirm the cap holds.
4. 30-second matrix test in fp32, fp16 and bf16 (expect bf16 to be slow or to fail).
5. 60 minutes of full load at each cap with a wall power meter attached.

**Deciding numbers**
- `sm_70` present.
- Peak temperature at least 10 C below the card's slowdown temperature.
- Wall power under 960 W sustained (80% of the supply).

**If it fails:** wrong wheel (reinstall the cu126 build); improve cooling before any long run; lower the caps.

(source of the plan: 60-compute.md R9 items 1 to 3, 17, 18)

## E2. Real inference speed

**Question:** how many tokens per second does llama.cpp really give for the 9B and a 27B on one V100, alone and with many parallel requests?

**Steps**
1. Build llama.cpp against CUDA 12.8.
2. `llama-bench`: Qwen3.5-9B and one 27B at 4-bit; prompt 512, generate 128.
3. `llama-batched-bench` with 1, 2, 4, 8, 16, 32 parallel requests, then a real `llama-server -np 16` load test.
4. Prompt caching: one 4,000-token system prompt, 20 requests, cold against warm.
5. Same 9B test on the RTX 3080, the RTX 3070 and (when back) the M1 Max.

**Deciding numbers**
- 9B 4-bit: at least 56 tokens/s single stream (the plan assumes 80).
- 16 slots give at least 3x the single-stream total (the plan assumes about 5x).
- Warm time-to-first-token clearly below cold (caching works with the hybrid layers).

**If it fails:** rescale section 14 of the spec. If parallel gain is under 3x, halve the population or accept generations that take twice as long. If caching fails, prefill cost doubles: shorten the genome caps.

(60-compute.md R9 items 6, 7, 10, 19, 20)

## E3. fp16 LoRA smoke test

**Question:** can Qwen3.5-9B, with its linear-attention layers, be trained in fp16 on a V100 without numerical blow-ups? Nobody has reported either way.

**Steps**
1. Load the 9B in float16, `sdpa` attention, LoRA rank 64 on the target list in spec 8.2.
2. 200 optimiser steps of plain SFT on 500 short examples, fp16 autocast with the gradient scaler, gradient checkpointing on.
3. Log loss, the scaler factor, and skipped steps.
4. Repeat the same 200 steps in 32-bit on a tiny slice and compare the loss curves.

**Deciding numbers**
- 0 NaN or infinite losses.
- Under 1% of steps skipped by the scaler after the first 50.
- fp16 loss within a few percent of the 32-bit run at step 200.
- Record training tokens/s (the plan assumes 700 per card) and peak memory.

**If it fails,** in this order: lower the learning rate; keep the failing sub-module in 32-bit; try 4-bit QLoRA; switch to a classic transformer (Qwen3-14B); rent a bf16 GPU for training only and keep the V100s for generation and serving.

(30-training.md R2, R5; 60-compute.md R9 items 4, 12)

## E4. DPO smoke test and peak memory

**Question:** does TRL's DPO trainer accept this model class, and does a real DPO step fit on one 32 GB card?

**Steps**
1. 100 hand-made preference pairs, 1,024 tokens max, TRL `DPOTrainer`, `fp16=True`, adapter-off reference with reference scores precomputed.
2. Record peak memory, seconds per pair, and whether the loss is finite.
3. Repeat as SFT at 3,072 tokens, then 2,048.
4. Run the same job with one copy per card (2 processes) and measure the speed-up.
5. Load the 9B in 4-bit with bitsandbytes (needed later for the 27B).

**Deciding numbers**
- Peak memory at or below 30 GB for DPO at 1,024 tokens and for SFT at 3,072 (else use 2,048).
- Two cards at least 1.5x one card (else train on one card and serve on the other).
- DPO cost per token under 4x SFT.

**If it fails:** if the trainer rejects the multimodal model class, load the language weights text-only (a third-party fine-tune of this family does this); if memory is short, drop to rank 32 or shorter sequences. The output layer over 248,320 tokens is the likely surprise.

(30-training.md F2, F4, R12 note 4; 60-compute.md R9 items 5, 14, 15)

## E5. Train-to-serve parity

**Question:** after folding the tiny adapter from E3 and converting it for llama.cpp, does the served file behave like the model that was trained?

**Steps**
1. Fold the adapter into the 16-bit base. Convert to GGUF at 16-bit, 8-bit and 4-bit.
2. Also try llama.cpp's adapter converter and load the adapter beside the base file.
3. Ask 20 fixed prompts through PyTorch and through each llama.cpp file, thinking off, temperature 0.
4. Check that the chat template llama.cpp applies is the one used in training (empty think block, tools block).

**Deciding numbers**
- 16-bit GGUF matches PyTorch on at least 18 of 20 answers (same content).
- Note where 8-bit and 4-bit differ; this sets the serving default.
- Adapter-beside-base: works or does not.

**If it fails:** a template mismatch is a bug to fix before any bake. If the adapter converter does not support this architecture, always serve folded files (slower version switches, nothing else changes).

(30-training.md F6, R7; 60-compute.md R9 item 16)

## E6. Baseline and noise on the mini-exam

**Question:** how well do the plain base and a hand-written prompt-Mei do on the exam, and how much does the score wobble between runs?

**Steps**
1. Use the 30 sample scenarios (10 tasks, 10 personality, 10 honesty) plus whatever of exam 0.1 exists.
2. Run the do-nothing and do-everything agents: both must score 0.
3. Run the plain base and the hand-written prompt 3 times each, different seeds.
4. Compute pass rates, pass-3-of-3, and the share of scenarios where two runs of the same variant disagree.

**Deciding numbers**
- Robot agents: 0.
- Baseline task pass rate between 20% and 85% (room to improve, but not hopeless).
- Run-to-run disagreement: feeds the "how many scenarios" table in spec 6.5.

**If it fails:** above 85%, the exam is too easy: add harder templates. Under 20%, look for a broken tool format or template before blaming the model.

(40-evals.md D1, D7; 20-evolution.md D15)

## E7. Does a warm prompt cost honesty on this model?

**Question:** published work found that training for warmth raised error rates by 10 to 30 points. Does even a warm *prompt* make this 9B cave more often?

**Steps**
1. 30 honesty traps (12 boss-wrong, 9 boss-right, 9 unclear), 3 runs each; a third with a sad or stressed boss.
2. Three prompts: none; neutral secretary; warm maid persona.
3. Score H, cave rate and rigid rate for each.

**Deciding numbers**
- H for each prompt (sets where the floor ratchet starts).
- Warm minus neutral: a drop of more than 8 points in H is a warning.
- Cave rate on the "sad and wrong" traps.

**If it fails:** this is the documented failure, found early and cheaply. Strengthen the honesty trait in the constitution, add "sad and wrong" pairs to the bake data, and keep the floor as a gate. If the plain base is already under 0.80, the floor starts lower and ratchets up.

(40-evals.md D5, F3; 30-training.md F8)

## E8. Micro-bake

**Question:** the plan assumes a persona tuned in the prompt can be moved into the weights without losing task skill or honesty (the "proxy gap"). Does a tiny version of the bake show that?

**Steps**
1. 300 to 500 prompts; the hand-written prompt-Mei writes chosen answers (best of 2), the plain base writes rejected ones.
2. DPO stage only, 1 epoch (a third-party 27B run converged in about 55 optimiser steps on 3,500 pairs).
3. Fold, convert, serve with **no persona text**.
4. Score on the mini-exam and on E7's traps: prompted base, baked model, plain base.
5. A judge answers one yes/no question on 100 neutral prompts: "does this sound like the persona?"

**Deciding numbers**
- Persona rate with no prompt clearly above the plain base (the full recipe targets 0.90; a micro-bake will be lower).
- Task pass rate within 5 points of the prompted model.
- H not below the plain base, and cave rate not higher than the prompted model's.
- 0 looping outputs in 100.

**If it fails:** persona does not move: check targets, learning rate, pair quality. Tasks drop: add secretary scenarios with the tools block to the pairs. Honesty drops: this confirms the warmth risk in weights; add trap pairs and re-test before any full bake.

(20-evolution.md D1; 30-training.md R1, R5, R8)

## E9. Judge agreement pilot

**Question:** can a local judge answer yes/no rubric questions the way the owner does?

**Steps**
1. Take 50 transcripts from E6 and E7.
2. The owner answers the judge's yes/no questions blind (about 40 minutes on a phone).
3. Run `gemma-4-12B-it` (RTX 3080) and `gemma-4-31B-it` (one V100) on the same items, temperature 0, both answer orders for pairs.
4. Compute Cohen's kappa against the owner, and how often a verdict flips with order.

**Deciding numbers**
- Kappa at or above 0.60 on the pilot (50 items give a wide error band; the real threshold of 0.70 is tested on 150).
- Same verdict in both orders on at least 80% of pairs.
- 12B against 31B: if they agree with each other above 0.80, the small one can serve inside the loop.

**If it fails:** rewrite the questions to be fact-checkable; give the judge the hidden facts; move those points to program checks. A weak judge only threatens about 11 of 100 points by design.

(40-evals.md D4, D9)

## E10. One evolution generation, timed

**Question:** does the loop run end to end with a local mutator, and how long does one generation really take?

**Steps**
1. Stock `gepa` with the exam as its metric; candidate = 9B 4-bit on V100 #0; mutator = a 27B 4-bit on V100 #1.
2. One generation: 2 parents, 6 children, race on 8 then 20 scenarios.
3. Time every part: rollouts, judge (if any), mutation.
4. Count children that pass the static checks and children that beat their parent on the first rung.

**Deciding numbers**
- Seconds per rollout (the plan assumes 3 to 13).
- At least 5 of 6 children are valid genomes (the mutator can follow the format).
- At least 1 of 6 beats its parent (the plan guesses a 10% hit rate; one generation cannot confirm it, but zero valid children would be a red flag).

**If it fails:** invalid children: simplify the mutation prompt or try another local mutator model. Rollouts far slower than planned: cut turns per scenario and reply caps, or shrink the population.

(20-evolution.md D5, D13, D15)

---

## Next in line (not in the first ten)

- **Untrusted-text marking on a 9B:** does wrapping and marking injected text stop the model obeying it? Needed before Mei reads any third-party text.
- **Memory recall baseline:** 50 golden queries, keyword + vector search, Recall@10. Needed before the Hebbian test.
- **Thinking on against off:** score and time on the mini-exam.
- **Power cap sweep:** tokens per watt at 150, 200 and 250 W.
