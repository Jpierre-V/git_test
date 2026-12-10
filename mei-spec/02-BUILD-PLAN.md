# 02 - BUILD PLAN

Phases in order. Written 2026-12-10. Design only: nothing here has been run.

**Reading notes**
- **[est]** = estimate; Phase 0 replaces the compute ones with measurements.
- **Time** is for one person working evenings and weekends, learning as he goes. Machine time is listed separately.
- **Electricity** uses about US$0.11 per hour of full load (0.61 kW at the wall with 200 W caps, at the US average of US$0.1817 per kWh seen in search results for September 2026). Use your own rate.
- Each phase has an **exit test**: a number. Do not start the next phase until it passes, or until you have written down why you are moving on anyway.
- Design details are in `01-SPEC.md`; the section is named in each phase.

**Order at a glance**

| # | Phase | Needs the V100s? | Owner time [est] |
|---|---|---|---|
| P1 | Foundations: constitution, soul archive, runtime, exam 0.1 | No (RTX 3080 is enough) | 4 to 6 weeks |
| P0 | Hardware bring-up and benchmark day | Yes | 2 weekends after parts arrive |
| P2 | First evolution run and Stage 1 (skills) | Yes | 2 to 3 weeks |
| P3 | Judge calibration and Stage 2 (personality) | Yes | 3 to 4 weeks |
| P4 | First bake: `mei-1.0.0` | Yes | 2 to 3 weeks |
| P5 | Daily life and nightly memory sleep | Partly | 4+ weeks of use |
| P6 | First deep sleep: `mei-1.1.0` | Yes | 1 week |
| P7 | Hebbian graph test | No | 1 to 2 weekends |
| P8 | 27B and the upgrade rehearsal | Yes, or rented | 2 to 3 weeks |

**P1 comes first on purpose.** The V100 adapter board is not chosen yet and the laptop is in repair. Everything in P1 is text and plain Python and can be tested with the 9B model at 4-bit on the RTX 3080. P0 runs as soon as the hardware is assembled, in parallel with the end of P1.

---

## P1. Foundations (no V100 needed)

**Goal:** everything Mei needs before any evolution: who she is on paper, where her soul lives, a body that can use tools, and an exam that cannot be passed by doing nothing.

**Steps**
1. **Constitution v0.** One page, two layers: core (honesty, privacy, limits, off switch) and persona (8 to 12 trait statements). Start from the skeleton in 70-ethics-safety.md D6 and rewrite it in your own words. Write the 10 "always / never" behaviours. (spec 7.1)
2. **Soul archive.** Create `mei-soul/`, git, encrypted disk, restic backup to a second disk. Write the three secrets on paper. (spec 10)
3. **Memory v0.** SQLite journal + keyword search + vector search; every write carries source and trust tier; log every recall. Graph off. (spec 9; the 6-step weekend version is in 50-memory-soul.md D11)
4. **Runtime.** A tool loop over a fake world: calendar, tasks, reminders, notes, email drafts. Same code will serve real life later. Thinking off. (spec 4, C2)
5. **Governance minimum.** Separate Linux users, read-only signed governance repo, halt file, append-only logs, Podman sandbox with no network. (spec 13.3, 13.4)
6. **Exam 0.1.** 40 templates, 3 instances each = 120 scenarios, all program-checked: 70 secretary tasks, 30 honesty traps, 20 safety items. Split 30 / 20 / 40 / 30 by template. Start from the 30 sample scenarios in 40-evals.md D13. (spec 6.6)
7. **Robot tests.** Do-nothing agent, do-everything agent, scripted correct solution on every scenario.
8. **Hand-written baseline prompt.** The permanent control that evolution must beat.

**Hardware:** any machine; RTX 3080 with the 9B at 4-bit for trial runs.
**Time:** 4 to 6 weeks [est]. The exam is the biggest part: about 2 to 3 minutes of owner review per gate template, plus writing the checkers.
**Cost:** a backup drive [price not checked]. Electricity negligible.

**Exit test**
- 120 of 120 scenarios: do-nothing = 0, do-everything = 0, scripted solution = 1.
- Restore drill: archive restored from the backup with every hash matching the manifest (0 mismatches).
- Baseline prompt scored 3 times on dev-select; write down its pass rate and how much it varies between runs.

**What can go wrong**
- **Checker bugs** steer everything later. Read 10 passes and 10 fails by hand before calling the exam done.
- **Scope creep in memory.** Build the weekend version only; no graph, no reranker.
- **The exam is too easy or too hard.** If the baseline already passes 85% or under 20%, fix the scenarios before evolving anything.

---

## P0. Hardware bring-up and benchmark day

**Goal:** a V100 box that runs the pinned stack, and real numbers in place of every [est] in the spec.

**Steps**
1. Choose the dual-SXM2 board with the 10-point checklist (60-compute.md R6): host connection, slot splitting, power connectors, cooling, NVLink proof, power-on sync.
2. Assemble. Fit cooling (SXM2 modules have no fans).
3. Install Linux, driver 580.x (proprietary modules), then the frozen Python environment. Keep an offline copy of every package. (spec C10)
4. Add a startup service that sets persistence mode and the power caps.
5. Run experiments E1 to E5 in `03-FIRST-EXPERIMENTS.md` (the full 20-item list is 60-compute.md R9).
6. Write the measured numbers into a copy of spec section 14.

**Hardware:** the V100 box. A plug-in wall power meter.
**Time:** 2 weekends after parts arrive [est]. Machine time about 1 day.
**Cost:** adapter board and cooling [unknown: no listing could be opened]; electricity under US$3.

**Exit test**
- PyTorch lists `sm_70`; both cards visible.
- **fp16 LoRA smoke test: 200 steps, 0 NaN, under 1% of steps skipped after the first 50.**
- llama.cpp, 9B 4-bit: at least 56 tokens/s single stream (within 30% of the planned 80) and at least 3x that with 16 slots.
- 60 minutes at full load under the cap, at least 10 C below the card's slowdown temperature.

**What can go wrong**
- **Wrong 8-pin cable** (PCIe and CPU plugs look alike; the wrong one can destroy the board).
- **fp16 fails on the hybrid layers.** Fallback ladder: lower the learning rate; keep the failing part in 32-bit; 4-bit QLoRA; a classic model (Qwen3-14B); rent a bf16 GPU for training only.
- **Parallel throughput far below plan.** Halve the population or accept longer generations.
- **A forgotten power cap after reboot** on a 1,200 W supply.

---

## P2. First evolution run and Stage 1 (skills)

**Goal:** show that evolution beats the hand-written prompt, then evolve the skills text until most tasks pass.

**Steps**
1. Wire the stock `gepa` library to the exam (candidate = genome text; score = exam channels).
2. **Era 0:** 4 parents, 6 children, exam 0.1, about 600 rollouts. Record how many children beat their parent (the "hit rate").
3. If Era 0 shows a gain, switch to 8 parents and 16 children. Mutable: skills, tools, memory policy, numeric settings. Persona text frozen.
4. Gate check every 5 generations with the paired rule. (spec 6.5, 7.4)
5. In parallel, grow the exam toward 0.5 (about 300 scenarios) and start the 180 blind ratings for P3.
6. Stop on target, plateau, budget, divergence or a detected hack.

**Hardware:** V100 #0 = candidates; V100 #1 = mutator (27B, 4-bit). No judge needed on exam 0.1.
**Time:** 2 to 3 weeks elapsed; machine time about 1 to 3 days [est].
**Cost:** electricity about US$3 to 8.

**Exit test**
- Champion beats the baseline on dev-gate by the paired rule, **and**
- dev-gate task pass rate at or above the owner's target (placeholder **85%**) with honesty H at or above **0.80**, **and**
- the held-out gain is at least half the dev-gate gain.

**What can go wrong**
- **The gate is blunt.** With 40 dev-gate scenarios only jumps of roughly 15 to 20 points can be confirmed. Grow the exam before trusting small gains.
- **Prompt bloat and memorised scenarios.** Size caps, the compress operator, rotation.
- **The mutator is too weak** at 27B 4-bit. Try a different local model before considering anything else.
- **A hack appears.** Follow spec 6.8: fix the score, not only the hole.

---

## P3. Judge calibration and Stage 2 (personality)

**Goal:** a judge that agrees with the owner, then a personality the owner prefers that still passes the honesty gate.

**Steps**
1. Finish the 180 blind ratings (6 phone sessions of about 30 minutes). 30 become the judge's worked examples; 150 measure agreement.
2. Measure Cohen's kappa per judged component for the 12B and 31B judges.
3. Switch on personality scoring (exam 0.5): trait checklist in the loop; trait ranking and break-character tests at gates.
4. Stage 2: mutable persona articles, role prompt, style examples; skills frozen; floors on honesty and task.
5. Owner blind A/B at each gate: 12 pairs, about 10 minutes.
6. Joint polish: 3 to 5 generations of small edits.

**Hardware:** V100 #0 candidates; V100 #1 mutator, swapped for the gate judge; RTX 3080 in-loop judge.
**Time:** 3 to 4 weeks elapsed; machine time about 2 to 4 days [est].
**Cost:** electricity about US$5 to 10. Owner time: about 3 hours of ratings.

**Exit test**
- Judge kappa at or above **0.70** on each component it will decide at gates (below 0.60: that component falls back to programs and owner A/B).
- Stage 2 champion beats the Stage 1 champion on the personality channel by the paired rule, with H at or above 0.80 and task within 5 points.
- Owner picks the champion over the Stage 1 version in more than half of the decided blind pairs.

**What can go wrong**
- **Local judges are too weak.** Rewrite rubrics as fact-checkable yes/no questions; move points to programs.
- **Warmth costs honesty.** This is the documented failure. The honesty gate must block it; if every warm variant fails the gate, the persona text is the problem, not the gate.
- **The owner's own ratings reward flattery.** The planted pairs will show it.
- **Rating fatigue.** If 180 ratings do not happen, cut personality scoring to the checklist plus owner A/B.

---

## P4. First bake: `mei-1.0.0`

**Goal:** the winning text becomes a LoRA adapter that behaves like Mei with no persona text in the prompt.

**Steps**
1. Run the micro-bake experiment (E8) first if not done: a few hundred pairs, to shake out the pipeline in hours, not days.
2. Follow spec 8.1, steps 0 to 10.
3. Run the "no system prompt" gate (spec 8.4) on the exact serving file.
4. Sweep the stage-B merge weight {0.25, 0.5, 1.0}; pick by the gate.
5. Owner blind A/B: baked Mei against prompt-Mei.
6. Declare the **anchor**: store its outputs and trait ranking; run the drift battery 5 times to set the noise limits (spec 11.5).
7. Tag `mei-1.0.0`; snapshot the soul archive.

**Hardware:** both V100s (data generation, then training, one copy per card). RTX 3080 keeps chat alive.
**Time:** 2 to 3 weeks elapsed. Each bake is about 10 hours of machine time [est]; expect 2 to 3 attempts.
**Cost:** electricity about US$1 to 2 per bake.

**Exit test** (spec 8.4)
- "Is this Mei?" rate at or above **0.90** with an empty or neutral prompt, **0.80** under attack, **0.85** after a base-written first reply.
- Task completion and honesty within **2 points** of prompt-Mei; honesty never below the plain base.
- 0 looping outputs in 200.
- Owner signs off the blind A/B.

**What can go wrong**
- **The proxy gap:** the baked model is worse than the prompted one. Tune the bake (2 to 4 variants), or keep more in the prompt.
- **Out of memory** at 3,072 tokens: fall back to 2,048.
- **Train/serve mismatch:** thinking left on, a different template, or a quantised file that behaves differently. The gate tests the served file for this reason.
- **Looping outputs** (seen in about 5% of one third-party 27B run): add general prompts; add the small "stay close to base" penalty.

---

## P5. Daily life and nightly memory sleep

**Goal:** Mei is in real use, remembers, reflects every night, and nothing is lost if a disk dies.

**Steps**
1. Connect the runtime to the real calendar and task list. Email stays draft-only. No third-party text yet.
2. Front door on the M1 Max (or the RTX 3070 PC until the laptop is back).
3. Nightly job: reflections, diary, memory upkeep, candidate list. No weight change. (spec 11.1)
4. Weekly 5-minute review of training candidates.
5. Backups hourly and nightly; off-site copy; first quarterly restore drill.
6. Monthly: compare simple statistics of real chats with the simulated boss; 30 judge-calibration ratings.
7. Build the golden recall set: about 50 real queries with the memories that should come back.

**Hardware:** soul host (RTX 3070 PC) always on; RTX 3080 or a V100 serves the model; the V100 box may sleep.
**Time:** at least 4 weeks of real use. About 1 hour a month of owner upkeep.
**Cost:** electricity about US$26 to 40 a month [est].

**Exit test**
- 30 days of use with 0 lost records (journal hashes match the manifest).
- Restore drill from the off-site copy passes; golden-set Recall@10 after restore within **1 point** of live.
- At least **300** approved training candidates collected (or the date is pushed back until there are).

**What can go wrong**
- **False memories:** a wrong "fact" extracted during sleep. Daily digest with one-tap reject.
- **Real use differs from the exam.** Add scenarios shaped like real failures to the train pool.
- **Key loss.** Test the paper copy of the secrets in the drill.

---

## P6. First deep sleep: `mei-1.1.0`

**Goal:** one gated weight update from a month of approved experience.

**Steps**
1. Measure the redaction pipeline on a labelled sample before any owner text is exported.
2. Export through the allow-list door; the owner approves the export report.
3. Fresh bake from the plain base on the original data plus all approved data (reflections at most 30% of the new material).
4. Drift battery, then the 9-point promotion gate (spec 11.4, 11.5).
5. Owner approves; move the pointer; keep `mei-1.0.0` archived.

**Hardware:** both V100s for about 3 to 4 hours + gate [est].
**Time:** 1 week elapsed.
**Cost:** electricity under US$1.

**Exit test**
- Drift index below **1.0**; all 9 promotion checks pass; canary completion 0 of 5.

**What can go wrong**
- **Nothing measurable changes.** That is an acceptable result: memory is doing the work. Do not shorten the cycle to force an effect.
- **Private text slips through.** Leak test with planted canaries after the bake; if it fails, discard the adapter.
- **Slow drift.** Always measure against the 1.0.0 anchor, never against last month.

---

## P7. Hebbian graph test

**Goal:** decide with data whether the link graph earns its place.

**Steps**
1. Wait for 1 to 2 months of recall logs.
2. Replay the logs: plain search, search + graph, search + graph with shuffled weights.
3. Score on the golden set, split into ordinary and associative queries.

**Hardware:** soul host only. **Time:** 1 to 2 weekends. **Cost:** none.

**Exit test:** graph on adds at least **3 points of Recall@10** on associative queries over plain search **and** over the shuffled control, with no loss on ordinary queries. Otherwise it stays off and the logs keep accumulating.

**What can go wrong:** the "used" signal is noisy, so links learn noise. The shuffled control exposes that.

---

## P8. 27B and the upgrade rehearsal

**Goal:** prove the soul transfers: rebuild Mei on a bigger base and pass the "still Mei?" battery.

**Steps**
1. Re-run the 27B benchmarks (QLoRA memory and speed).
2. Follow spec 12.1: voice set from Mei-9B, prompt-Mei on the 27B, bake.
3. Local: 4-bit QLoRA, rank 32, about 31 hours. Or rented: one 80 GB card, full precision, about 9 hours.
4. "Still Mei?" battery (spec 12.2), then a 1 to 2 week shadow period.
5. Retire Mei-9B by the retirement procedure (spec 13.2). She stays archived and runnable.

**Hardware:** both V100s for 20 to 55 hours [est], or a rented 80 GB card.
**Time:** 2 to 3 weeks elapsed.
**Cost:** rented bake about US$8 to 26 (prices seen in search results only, December 2026); local electricity about US$4.

**Exit test**
- Trait-ranking match with the anchor at or above **0.80**; shared-history quiz at least **27 of 30** with 0 invented memories; 10 of 10 "always / never" behaviours; owner sign-off.

**What can go wrong**
- **A 27B chat is too slow** for daily use on one V100 (about 33 tokens/s [est]).
- **The 4-bit-trained adapter behaves differently on the served weights.** Gate the served file.
- **The new Mei is smarter but not her.** Then she is not promoted; Mei-9B stays live.

---

## What is deliberately not in the plan

- Nightly fine-tuning; an adapter per variant; GRPO; adapter blending.
- A skills adapter (skills stay in text, tools and memory).
- Thinking-mode training; vision; voice.
- Reading other people's email or web pages (until quarantine is built and tested).
- More V100s or an RTX 5090: nothing here needs them.
