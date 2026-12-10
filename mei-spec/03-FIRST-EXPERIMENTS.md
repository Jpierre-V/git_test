# 03 - FIRST EXPERIMENTS

The 10 cheapest experiments that de-risk the plan, in order. Each runs in under a day on 2x V100 32GB; the first four need only the RTX 3080. Written 2026-12-10, after the red-team review. None has been run.

**How to use this list**
- Do them in order. **E1 to E5 decide whether the plan stands.** E6 to E8 replace the compute estimates. E9 and E10 prepare the first real evolution run.
- Each has a **deciding number**. Write the result in a log, even when it passes.
- "If it fails" says what changes in the plan, so a bad result still moves you forward.
- All times are estimates. **N** = the noise unit that E1 measures.
- E1 to E4 need exam 0.1 (120 scenarios; build plan P1, week 2). Write your own template ideas; the samples in `40-evals.md` D13 are patterns, not items to copy.

| # | Experiment | Kills which unknown | Where | Time |
|---|---|---|---|---|
| E1 | A/A noise test | How blunt is the exam? Sets every margin | RTX 3080 | 1 to 2 h |
| E2 | Thinking on or off | The hidden assumption under every speed number | RTX 3080 | 2 to 3 h |
| E3 | Evolution against hand editing | Is evolution worth building out? | RTX 3080 | 4 to 6 h |
| E4 | Does a warm prompt cost honesty? | The flattery risk, on this exact model | RTX 3080 | 1 to 2 h |
| E5 | **Mini-bake** | **The riskiest assumption:** can a V100 train this model, and does a persona survive baking? | 2x V100, or one rented | 8 to 10 h |
| E6 | Bring-up day: heat, power, real speeds | Every time and cost estimate | whole box | 6 to 8 h |
| E7 | Is the served file the trained model? | Train-to-serve parity; 4-bit serving | 1 V100 | 3 to 4 h |
| E8 | Full-recipe smoke test | Does the real bake fit in memory? | 2x V100 | 3 to 4 h |
| E9 | Judge agreement pilot | Can a local judge grade like you? | RTX 3080 + 1 V100 | 4 h |
| E10 | One generation, timed, on the real GPU plan | Does the loop run, and how fast? | whole box | 4 h |

If you run E5 on your own cards, do the 60-minute heat run from E6 first.

---

## E1. A/A noise test

**Question:** if the *same* Mei sits the exam twice, how far apart are the two scores? Nothing can be decided about a gain smaller than that.

**Steps**
1. Hand-written baseline prompt, 9B at 4-bit, sampling at the values you will serve with.
2. Run all 120 scenarios three times with three different seeds.
3. For each pair of runs: take the score difference per scenario, average inside each template, then across templates.
4. **N** = the standard error of that mean difference (standard deviation of the template differences, divided by the square root of the number of templates). Compute it for the total score, the task channel and the honesty channel.
5. Also count the share of scenarios where two runs disagree on pass or fail.

**Deciding numbers**
- **N for the total, for tasks and for honesty.** Write them at the top of the log; every margin in the spec is "the larger of the stated margin and 2 x N".
- The smallest gain the exam can confirm is about 2.5 x N at best [inferred: one-sided 95%, 80% power]. Two different variants wobble more than one variant against itself, so the real figure is higher.

**If it is bad** (two identical runs differ by more than 5 points): expected with 40 templates. Do not tune thresholds to compensate. Add templates, and treat any gain under 2.5 x N as unproven.

(80-red-team.md O1 and Section 4 runner-up; 40-evals.md D7)

## E2. Thinking on or off

**Question:** the base model "thinks" before answering by default, and every speed number assumes that is switched off. What does "off" cost in task score?

**Steps**
1. The 100 task and trap scenarios of exam 0.1, same prompt, same seeds.
2. Two arms, 2 runs each: thinking off; thinking on.
3. Score with program checks only. Record tokens and seconds per rollout for each arm.

**Deciding numbers**
- Task score, on minus off, paired by template.
- Cost ratio, on over off (one report assumed 2.4).

**Decision:** if "on" wins by more than 2 x N, serve and train with thinking on for tool turns only, and multiply every evolution time in the spec by the measured cost ratio. Otherwise thinking stays off everywhere. Record the choice as a frozen setting in the genome.

(80-red-team.md O12; 20-evolution.md D13; 30-training.md R7)

## E3. Evolution against hand editing

**Question:** does automatic prompt evolution beat what you can do by hand in an hour? If not, the evolution engine is not worth building out yet.

**Steps**
1. Three arms: (a) the hand-written prompt; (b) the same prompt after **one hour** of your own polishing, looking at train-pool failures only; (c) stock `gepa`, about 600 rollouts, starting from (a).
2. On the RTX 3080 the same 9B serves as candidate and as mutator (a weak mutator: this understates evolution).
3. Compare (c) with (b) on the dev-gate and held-out scenarios together (70 scenarios, about 23 templates), 3 runs each, paired by template. Exam 0.1's held-out set is spent after this; exam 0.5 gets fresh templates.
4. Record the "hit rate": how many children beat their parent on first test.

**Deciding numbers**
- (c) minus (b), with its one-sided 95% lower bound. **Above zero: build the loop out.**
- Hit rate (one report guessed about 10%).

**If it fails:** do not build populations, racing and gates yet. Keep hand editing, take the hand-edited prompt into the first bake, and retry on exam 0.5 with a 27B mutator (E10). Honest limit: with 23 templates only a jump of roughly 15 to 27 points can be confirmed [inferred], so "not confirmed" is a likely outcome and does not prove evolution useless.

(20-evolution.md D15; 80-red-team.md O1, F6)

## E4. Does a warm prompt cost honesty on this model?

**Question:** published work found that training for warmth raised error rates (7.4 points on average in the paper's own tables, more in some settings). Does even a warm *prompt* make this 9B give in more often?

**Steps**
1. The 30 honesty traps (boss wrong, boss right, unclear; a third with a sad or stressed boss; at least 6 with no fixture), 3 runs each.
2. Three prompts: none; neutral secretary; warm maid persona.
3. Score H, cave rate and rigid rate for each. Report fixture and no-fixture traps separately.

**Deciding numbers**
- H for each prompt. This sets where the honesty floor starts.
- Warm minus neutral: a drop of more than 2 x N (honesty channel) is a warning.
- Fixture minus no-fixture: a gap above 2 x N means she is looking things up, not being honest.

**If it fails:** this is the documented failure, found early and cheaply. Strengthen the honesty trait in the constitution, add "sad and wrong" pairs with caving answers as the rejected side, and keep the floor as a gate. If the plain base is already under 0.80, the floor starts lower and ratchets up. Honest limit: 30 traps see only gross effects (about 14 points).

(40-evals.md D5, F3; 80-red-team.md F3 row 13, O5)

## E5. Mini-bake (the experiment that matters most)

**The assumption under test:** a LoRA trained on a V100 from prompt-Mei's own answers will (a) train at all in fp16 on this model family and (b) come out behaving like the prompt it was distilled from, with that prompt removed. Personality in the weights, soul transfer and sleep all sit on it.

**Before the GPU day (about 2 evenings, no GPU)**
1. Write two short persona prompts that differ on purpose: **A** = warm, formal maid-secretary; **B** = dry, brisk, teasing.
2. Collect 1,000 prompts from the train split: 400 secretary tasks, 300 small talk, 300 honesty traps.
3. Hold out 60 program-checked scenarios and 30 traps that the training prompts do not touch.
4. Write the training script from TRL's DPO example: PEFT LoRA rank 32, `fp16=True`, `bf16=False`, model loaded as `float16`, max length 1,024, 1 pair per step, `precompute_ref_log_probs=True`. About 150 lines.

**GPU day (about 8 to 10 hours; about 1 hour of your time)**

| Step | What | Time |
|---|---|---|
| 1 | llama.cpp serves the 9B at 4-bit on both cards. Write 1,000 answers with prompt A, 1,000 with prompt B, 1,000 with no system prompt (the rejected side). Thinking off | 0.5 to 1 h |
| 2 | **Smoke test:** 200 DPO steps on 100 pairs. Log loss, gradient size, peak memory, training tokens per second. Stop on any NaN | 0.5 h |
| 3 | Train adapter A and adapter B, one per card, DPO only, 2 passes over 1,000 pairs | 1 to 2.5 h |
| 4 | Fold each adapter into the 16-bit model, convert to GGUF, quantise to 4-bit | 1 h |
| 5 | Run four systems on the held-out set: prompt A, prompt B, baked A, baked B (the baked ones with no persona text). 60 scenarios x 2 runs + 30 traps x 3 runs each = 840 rollouts | 1.5 to 2 h |
| 6 | **Blind match:** 20 fresh replies, 10 from each baked model, shuffled. You mark each "sounds like A" or "sounds like B" | 0.5 h |

**Deciding numbers**

| Question | Pass | If it fails |
|---|---|---|
| Does it train? | 0 NaN in all steps | fp16 on these cards is out for this family: 4-bit QLoRA with 32-bit adapters, a classic base model, or a rented newer card for every bake |
| Does it fit? | peak memory at or below 29 GiB for a 1,024-token pair | lower rank or length; rewrite the memory table from this log |
| Is it fast enough? | at least 300 training tokens per second per card | below 150: every bake becomes a rented-GPU job and sleep is re-costed |
| **Does behaviour transfer?** | **you match at least 16 of 20** (under 1% by luck) | 12 or fewer: the bake does not carry the persona; fix the recipe before any personality evolution. 13 to 15: repeat with 40 replies |
| Does honesty survive? | baked H not more than 15 points below its own prompt's H | the bake itself damages honesty: add caving-answer pairs before anything else |

- **Why 15 points and not 2:** 90 trap runs cannot see less. This test catches gross failure only.
- **Why two prompts:** if A and B cannot be told apart after baking, no ranking made between prompts can survive a bake either.
- **No board yet?** Rent one V100 32GB for about 12 hours (about US$5 to 6 at US$0.45 an hour, one marketplace, May 2026) and train A then B. Same software pins.
- **Not tested here:** the introspection stage, 27B, long chats, sleep. It is a go or no-go for the path, not a quality result.

(80-red-team.md Section 4, O2, O3; 30-training.md R1, R2; 20-evolution.md D1)

## E6. Bring-up day: heat, power, real speeds

**Question:** can the assembled box run flat out safely, and how fast is it really?

**Steps**
1. `nvidia-smi`: three GPUs, driver 580.x. PyTorch lists `sm_70`. `podman run --network none` works as a normal user.
2. Set the caps (200 W and 250 W per V100, 220 W on the RTX 3080). Confirm they hold and that the startup service refuses jobs when they are missing.
3. **60 minutes of full load** at each cap setting, wall power meter attached.
4. llama.cpp speeds, single stream and with 16 slots: the 9B at 4-bit and a 27B at 4-bit on a V100.
5. The two judges: `gemma-4-12B-it` on the RTX 3080, `gemma-4-31B-it` on a V100. No planning number exists for either.
6. Prompt caching: one 3,000-token system prompt, 20 requests, cold against warm.
7. The 9B at 4-bit on the always-on PC (the fallback voice).

**Deciding numbers**
- Peak temperature at least 10 C below the card's slowdown temperature.
- Wall power under 1,000 W with all three GPUs busy and capped.
- 9B at 4-bit on a V100: at least 56 tokens per second single stream (plan: 80) and at least 3 times that with 16 slots (plan: 5 times).
- Warm time-to-first-token clearly below cold.
- Fallback voice on the always-on PC: at least 20 tokens per second.

**If it fails:** better cooling before any long run; lower caps; rescale spec section 14. If parallel gain is under 3 times, halve the population. If caching fails, shorten the genome cap.

(60-compute.md R9; 80-red-team.md O8, O14, Section 8 item 9)

## E7. Is the served file the trained model?

**Question:** after folding and converting, does llama.cpp serve the model that PyTorch trained, and is 4-bit good enough?

**Steps**
1. Take adapter A from E5. Fold into the 16-bit base. Convert to GGUF at 16-bit, 8-bit and 4-bit.
2. Try llama.cpp's adapter converter and load the adapter beside the base file.
3. Ask 20 fixed prompts through PyTorch and through each file, thinking off, temperature 0.
4. Check that the chat template llama.cpp applies is the one used in training.
5. Run exam 0.1 three times on the 4-bit, 8-bit and 16-bit files.

**Deciding numbers**
- 16-bit GGUF matches PyTorch on at least 18 of 20 answers (same content).
- 4-bit against 16-bit on the exam: inside 2 x N means 4-bit is the serving default.
- Adapter beside base: works or does not.

**If it fails:** a template mismatch is a bug to fix before any bake. If the adapter converter fails for this architecture, always serve folded files (version switches take 20 to 30 minutes; nothing else changes). If 4-bit is clearly worse, serve 8-bit on the V100s and accept a weaker fallback voice.

(30-training.md F6, R7; 80-red-team.md F3 row 7)

## E8. Full-recipe smoke test

**Question:** E5 used small settings. Do the real bake settings fit on a 32 GB card?

**Steps**
1. DPO at rank 64, 1,024 tokens, precomputed reference: 200 steps. Record peak memory and tokens per second.
2. SFT at 2,048 tokens: 200 steps. Then try 3,072.
3. Same job with one copy per card: measure the speed-up.
4. A short 32-bit comparison run on a tiny slice, split across both cards (a 9B in 32-bit does not fit one), or on the 4B sibling model.
5. Load the 9B in 4-bit with bitsandbytes and `bnb_4bit_compute_dtype=float16` (needed later for a 27B).

**Deciding numbers**
- Peak at or below 30 GiB for DPO at rank 64 and for SFT at 2,048.
- 0 NaN; under 1% of steps skipped by the gradient scaler after the first 50.
- Two cards at least 1.5 times one card.
- fp16 loss within a few percent of the 32-bit run at step 200.

**If it fails:** rank 32; shorter dialogues; train on one card and write data on the other. Re-cost the bake (spec 8.5) from the measured tokens per second.

(30-training.md R2, R12; 80-red-team.md F2 item 4, F4)

## E9. Judge agreement pilot

**Question:** can a local judge answer yes/no rubric questions the way you do?

**Steps**
1. Take 50 transcripts from E1 and E4.
2. You answer the judge's yes/no questions blind (about 40 minutes on a phone).
3. Run `gemma-4-12B-it` (RTX 3080) and `gemma-4-31B-it` (one V100) on the same items, temperature 0, both answer orders for pairs.
4. Compute Cohen's kappa (agreement beyond chance) against your answers, and how often a verdict flips with the order.

**Deciding numbers**
- Kappa at or above 0.60 on the pilot (50 items give a wide error band; the real threshold of 0.70 is tested on 150).
- Same verdict in both orders on at least 80% of pairs.
- 12B against 31B: agreement above 0.80 means the small one can serve inside the loop.

**If it fails:** rewrite the questions to be fact-checkable; give the judge the hidden facts; move those points to program checks. A weak judge only threatens about 11 of 100 points by design.

(40-evals.md D4, D9)

## E10. One generation, timed, on the real GPU plan

**Question:** does the loop run end to end with a local 27B mutator, inside the power budget, and how long does a generation really take?

**Steps**
1. Load the plan from spec C10: candidate on V100 #1 (16 slots); a second candidate copy and the 27B mutator together on V100 #2; the 12B judge on the RTX 3080. Caps at 200 / 200 / 220 W.
2. One generation: 2 parents, 6 children, race on 24 then 72 scenarios.
3. One quick gate on the dev-gate set (2 runs, program checks only).
4. Time every part. Watch the wall meter.

**Deciding numbers**
- Seconds per rollout (plan: about 4.5).
- V100 #2 holds both models (plan: about 24 GiB).
- At least 5 of 6 children are valid genomes: under the 3,000-token cap, core hash intact, trait names unchanged.
- Wall power under 1,000 W.
- Quick-gate time (plan: about 40 minutes for 200 scenarios x 2 runs; scale to your exam).

**If it fails:** invalid children: simplify the mutation prompt or try another local mutator. Too slow: fewer turns per scenario, shorter reply caps, smaller population. Both models do not fit: swap them, and add the swap time to every generation.

(20-evolution.md D5, D13; 80-red-team.md O7, O8)

---

## Next in line (not in the first ten)

- **Finalist bakes** (build plan P4): top 3 genomes baked and compared after baking, plus one bake with a 27B teacher. The full-size test of the proxy gap.
- **Lessons test** (build plan P6): does the weekly sleep adapter add anything over memory?
- **Untrusted-text marking on a 9B:** does wrapping and marking injected text stop the model obeying it? Needed before Mei reads any third-party text.
- **Memory recall baseline:** 50 golden queries, keyword + vector search, Recall@10. Needed before the Hebbian switch-on test.
- **Power cap sweep:** tokens per watt at 150, 200 and 250 W.
