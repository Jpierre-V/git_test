# 02 - BUILD PLAN

Phases in order. Written 2026-12-10, after the red-team review. Design only: nothing here has been run.

**Reading notes**
- **[est]** = estimate. Times for people are for one person working evenings and weekends and learning along the way. A "weekend" is about 12 to 15 focused hours.
- **Electricity** uses about US$0.16 per hour with both V100s at full load (891 W at the wall) and US$0.18 with all three GPUs busy, at US$0.1817 per kWh (a US average seen in search results only). Use your own tariff.
- **N** = the noise unit from `01-SPEC.md`: how far a score moves between two runs of the same Mei. "Not worse" always means not below by more than the larger of the stated margin and 2 x N.
- Each phase has an **exit test**: a number. Do not start the next phase until it passes, or until you have written down why you are moving on anyway.
- Design details are in `01-SPEC.md` ("spec"); experiments E1 to E10 are in `03-FIRST-EXPERIMENTS.md`.

**The order, and why it changed.** The red team's main point: the plan measured its riskiest assumptions last. So Phase 1 now produces a Mei you can talk to **and** the three numbers that decide everything else. Nothing large is built until they exist.

| # | Phase | Needs the V100s? | Your time [est] |
|---|---|---|---|
| P1 | A talking Mei and three deciding numbers | No (one rented V100 day, or your own once assembled) | 4 weekends |
| P2 | Hardware bring-up | Yes | 2 to 4 weekends after parts arrive |
| P3 | Exam 0.5, judge calibration, small Stage 1 and Stage 2 | Yes | 6 to 9 weekends |
| P4 | Finalist bakes and first release `mei-1.0.0` | Yes | 4 to 6 weekends |
| P5 | Daily life: front door, memory, nightly text sleep, backups | Always-on PC | 5 to 7 weekends, overlapping P3 and P4 |
| P6 | Sleep in weights: weekly shadow adapter, first re-bake | Yes | 2 to 3 weekends over 2+ months |
| P7 | Hebbian graph switch-on test | No | 1 to 2 weekends |
| P8 | 27B and the upgrade rehearsal | Rented card | 2 to 3 weekends |

**Total before the first sleep cycle: about 30 to 45 weekends** (the red team's rough figure; P1 to P6 here add up to 23 to 33 plus debugging). That is 7 to 10 months at every weekend. P2 runs whenever the parts arrive; it does not block P1.

---

## P1. A talking Mei and three deciding numbers (weeks 1 to 4)

**Goal:** a prompted Mei in daily use, plus three numbers: the noise unit N, evolution's gain over hand editing, and whether a bake carries a persona.

**Steps**

*Week 1: a body and a voice*
1. Install Linux on the desktop (Ubuntu 24.04 LTS is the planning pick; spec C10). The RTX 3080 alone is enough for now.
2. Build llama.cpp. Load the 9B at 4-bit. Chat with it.
3. **Write three short texts by hand, in your own words:** the core constitution (half a page), the persona (8 to 12 trait names, one line each), the anchor description with ten "always / never" behaviours. Do not copy the skeleton in 70-ethics-safety.md; use it as a pattern.
4. Body check: one evening with Hermes Agent, then OpenClaw, against the six questions in spec C2. Pick one, or the thin loop.
5. Check the always-on PC: does it run Linux? Note the RAM of the V100 desktop.

*Week 2: an exam that cannot be passed by doing nothing*
6. Fake world: calendar, tasks, reminders, notes, email drafts. Tool names and arguments copied from the body's real tools.
7. Exam 0.1: write 40 one-line template ideas (about 23 tasks, 10 honesty traps of which 2 have no fixture, 7 safety). The local model expands each into 3 instances = 120 scenarios. Split by template.
8. Robot tests on every scenario: do-nothing = 0, do-everything = 0, scripted solution = 1.
9. Hand-written baseline prompt: the permanent control.
10. **E1 (A/A noise test)** and **E2 (thinking on or off)**.

*Week 3: daily use starts*
11. Plain journal memory: SQLite with keyword search, every write tagged with source and trust tier, every recall logged.
12. Soul archive folder, git, encrypted disk, one backup disk. Write the three secrets on paper.
13. **E3 (evolution against hand editing)** and **E4 (does a warm prompt cost honesty?)**.

*Week 4: the riskiest assumption*
14. **E5 (mini-bake):** on your own V100s if the board is in and E6 has passed; otherwise rent one V100 32GB for about 12 hours.

**Hardware:** RTX 3080. One V100 day, owned or rented.
**Time:** 4 weekends [est]. Machine time about 2 days in total.
**Cost:** one rented V100 day about US$5 to 6 (US$0.45 an hour on one marketplace in May 2026; treat as approximate). A backup disk [price not checked]. Electricity under US$3.

**Exit test: three numbers and one count**
- 120 of 120 scenarios pass the three robot tests.
- **N** is written down for the total score and for each channel.
- **E3:** evolved prompt minus hand-polished prompt on the dev-gate, with its one-sided 95% lower bound. Above zero = evolution earns its build-out.
- **E5:** blind match at least **16 of 20**; 0 NaN; peak memory at or below 29 GiB; at least 300 training tokens per second per card.

**What each result changes**

| Result | Then |
|---|---|
| N is large (two identical runs differ by more than 5 points) | Expected. Margins are already 2 x N. Add templates before trusting any gain under 2 x N. |
| E3 lower bound not above zero | Do not build the evolution loop out. Hand-edit the prompt, go to P4 with it, and retry evolution on exam 0.5. |
| E5 blind match 12 or fewer | The bake does not carry the persona. Fix the recipe (add the SFT stage, more pairs, higher rank) before P3's personality stage. Mei stays prompt-only meanwhile. |
| E5 blind match 13 to 15 | Unclear. Repeat with 40 replies. |
| E5 NaN, or under 150 tokens per second | fp16 on these cards is out for this model family: 4-bit QLoRA, a classic base, or rented cards for every bake (spec C1). |

**What can go wrong**
- **Checker bugs** steer everything later. Read 10 passes and 10 fails by hand before calling the exam done.
- **The exam is too easy or too hard.** If the baseline passes over 85% or under 20% of tasks, fix the scenarios first.
- **Scope creep.** No vectors, no graph, no judge, no governance beyond a backup in this phase.

---

## P2. Hardware bring-up (when the parts arrive)

**Goal:** a V100 box that runs the pinned stack safely, with measured numbers in place of the estimates in spec section 14.

**Steps**
1. Choose the dual-SXM2 board with the 10-point checklist (60-compute.md R6). **Buy the cooling with the board.** Buy a plug-in wall power meter.
2. Assemble. **First test, before any software job: 60 minutes of full load under the power caps** (part of E6).
3. Driver 580.x, the frozen Python environment, an offline copy of every package (spec C10).
4. Startup service that sets persistence mode and the power caps and **fails closed**: no GPU job starts unless the caps read back correct.
5. Run **E6** (heat, power, real speeds), **E7** (is the served file the trained model?) and **E8** (full-recipe memory and speed).
6. Write the measured numbers into spec section 14.

**Hardware:** the V100 box, the wall meter.
**Time:** 2 to 4 weekends after parts arrive [est]. Machine time about 2 days.
**Cost:** adapter board and cooling [unknown: no listing could be opened]; wall meter [price not checked]; electricity under US$5.

**Exit test**
- 60 minutes at full load, peak temperature at least 10 C below the card's slowdown temperature.
- Wall power under 1,000 W with all three GPUs busy and capped.
- 9B at 4-bit: at least 56 tokens per second single stream and at least 3 times that with 16 slots.
- E8: SFT at 2,048 tokens and DPO at rank 64 both fit under 30 GiB, with 0 NaN.

**What can go wrong**
- **Wrong 8-pin cable** (PCIe and CPU plugs look alike; the wrong one can destroy the board).
- **A forgotten power cap after a reboot.** Uncapped peak is about 1,202 W on a 1,200 W supply. That is why the service fails closed.
- **Parallel throughput far below plan.** Halve the population or accept longer generations.
- **Dual boot:** while the desktop runs its other operating system, the V100s are gone. Mei answers from the always-on PC and all workshop jobs wait.

---

## P3. Exam 0.5, judge calibration, small Stage 1 and Stage 2

**Goal:** an exam big enough to confirm large gains, a judge that agrees with you, and one evolved skill set and one evolved persona, each confirmed or honestly reported as "no confirmed gain".

**Steps**
1. Grow the exam to about 75 templates and 300 scenarios, with personality and emotional scenes. **Add templates before instances.** At least 20% of traps without a fixture.
2. Fix the trait list. Write 5 seed questions per trait (about one evening).
3. 180 blind ratings (6 phone sessions of about 30 minutes). 30 become the judge's worked examples; 150 measure agreement. **E9** is the pilot.
4. Build the persona classifier with hard negatives ("generic maid", "polite secretary").
5. **E10:** one timed generation with the local mutator, to check the GPU plan.
6. **Stage 1, skills:** 4 parents and 6 children first, 8 and 16 if it gains. Quick gate every 5 generations; full gate only for a quick-gate winner.
7. **Stage 2, personality:** persona text mutable, skills frozen, `pushback` frozen. Your taste votes break ties only.
8. Held-out check at the end of each stage.

**Hardware:** GPU plan in spec C10. Runs in blocks of at most 10 hours, overnight.
**Time:** 6 to 9 weekends [est]. Machine time: a small era on exam 0.5 is roughly 40 to 80 hours [inferred], so 4 to 8 nights.
**Cost:** electricity about US$7 to 15. Your rating time: about 3 hours.

**Exit test**
- Judge agreement with you (kappa) at or above **0.70** on each part it will decide. Below 0.60, that part falls back to programs and your A/B votes.
- **Stage 1:** champion beats the baseline at the full gate (lower bound above zero, on fresh seeds), H at or above **0.80**, and the held-out gain is at least half the dev-gate gain.
- **Stage 2:** same rule on the personality channel, with task not worse than the Stage 1 champion.
- If a stage ends with two gate checks and no promotion, write "no confirmed gain" and move on with the best hand-edited text. That is a valid result.

**What can go wrong**
- **The gate is blunt.** Exam 0.5 confirms gains of about 16 to 28 points [inferred]. Small real gains will be rejected. Do not lower the bar; add templates.
- **Warmth costs honesty.** The documented failure. If every warm variant fails the honesty gate, the persona text is the problem, not the gate.
- **Your own ratings reward flattery.** Planted pairs in the rating sessions will show it.
- **Rating fatigue.** If 180 ratings do not happen, personality scoring falls back to the checklist, the classifier and your A/B votes.
- **A hack appears.** Follow spec 6.8: fix the score, not only the hole.

---

## P4. Finalist bakes and first release: `mei-1.0.0`

**Goal:** an adapter that behaves like Mei with no persona text in the prompt, chosen **after** baking.

**Before you start:** answer the "no system prompt" question (`04-DECISIONS.md` C1, question 2).

**Steps**
1. **Four short finalist bakes** (DPO stage only, about 2,000 pairs each): the top 3 genomes, plus the top genome again with a local 27B teacher.
2. Compare them after baking: quick gate, persona classifier, your 20-reply blind test. **Write down whether the prompt winner is still the winner.** That is the proxy-gap result.
3. **Full bake of the winner** (spec 8.1, steps 0 to 10). Honesty pairs use caving answers as the rejected side.
4. Sweep the stage-B merge weight {0.25, 0.5, 1.0}; pick by the gate.
5. "No system prompt" gate on the exact served file, including the bare run with playbooks removed.
6. Store the **anchor profile**. Run the drift battery 5 times on it to set the red limits from noise.
7. Tag `mei-1.0.0`. Snapshot the soul archive. Copy the folded 4-bit file to the always-on PC as the fallback voice.

**Hardware:** both V100s; the RTX 3080 for the veto judge. The always-on PC answers chat meanwhile.
**Time:** 4 to 6 weekends [est]. Machine time: finalists about 16 to 24 hours, the full bake 15 to 30 hours. About 5 nights. Expect one repeat.
**Cost:** electricity about US$5 to 10.

**Exit test** (spec 8.4)
- "Is this Mei?" rate at or above **0.90** with an empty or neutral prompt, **0.80** under attack, **0.85** after a first reply written by the plain base.
- Task and honesty not worse than prompt-Mei (margins 5 and 8 points, or 2 x N); honesty never below the floor.
- 0 looping outputs in 200.
- You pass the blind test: baked Mei against prompt-Mei.

**What can go wrong**
- **The proxy gap is real:** the prompt winner loses after baking. Then personality is chosen after baking from now on (spec 7.6).
- **Out of memory.** SFT is already at 2,048 tokens; next step down is rank 32.
- **Style-only bake:** honorifics without values. The hard-negative classifier and the caving negatives are the defence; your blind test is the check.
- **Train and serve differ:** thinking left on, another template, a quantised file that behaves differently. The gate tests the served file for this reason.
- **Looping outputs** (seen in about 5% of one third-party 27B run): add general prompts.

---

## P5. Daily life (starts in week 3, grows alongside P3 and P4)

**Goal:** Mei is in real use, remembers, reflects every night, and nothing is lost if a disk dies.

**Steps**
1. **Front door on the always-on PC:** chat channel, scheduler, nudges, job queue. From the framework chosen in week 1, or the thin loop.
2. Real calendar and task connectors. Email stays draft-only. No third-party text yet.
3. `consult` tool to a local 27B on the spare V100, with its fake twin in the exam.
4. Memory with embeddings; the Hebbian graph learning in **shadow**.
5. Nightly job: reflections, diary, memory upkeep, candidate list. No weight change.
6. Backups: hourly and nightly, append-only, one off-site copy. First restore drill.
7. Governance, the cheap half: three Linux users, signed read-only governance repository, halt file, pointer rollback, no-network sandbox.
8. Golden recall set: about 50 real queries with the memories that should come back.
9. Monthly: label 20 real exchanges with the exam's own questions; 30 judge-calibration ratings.

**Hardware:** the always-on PC. The V100 box wakes for chat and sleeps otherwise.
**Time:** 5 to 7 weekends [est], spread over three months.
**Cost:** electricity about US$34 to 56 a month (US$26 to 43 for the desktop, US$8 to 13 for the always-on PC) [est]. Off-site storage [price not checked].

**Exit test**
- 30 days of use with 0 lost records (journal hashes match the manifest).
- Restore drill from the off-site copy with only the paper secrets: 0 hash mismatches, and the golden recall set gives the same top-10 results as live on at least 48 of 50 queries.
- Chat answered within 60 seconds at any hour, including while the V100s are busy.

**What can go wrong**
- **False memories:** a wrong "fact" extracted during the night. The weekly skim lists new "facts" with one-tap reject.
- **Real use differs from the exam.** The monthly 20-exchange check exists for this. Add scenarios shaped like real failures to the train pool.
- **Key loss.** Test the paper copy of the secrets in the drill.
- **Your duties add up to about 2 hours a week.** If that is too much, say so now (`04-DECISIONS.md` C1, question 3).

---

## P6. Sleep in weights: weekly shadow adapter and first re-bake

**Goal:** find out, with numbers, whether training on her own reflections adds anything, and make one gated monthly update.

**Steps**
1. Each week: skim the candidates (about 15 minutes), approve the export.
2. Each week: train a small sleep adapter from scratch on the last 8 weeks of approved reflections and diary. Run the drift battery. **It is measured, not served.**
3. After 4 weeks and again after 8: the **lessons test** (30 lessons, 3 probes each, four arms; spec 11.3).
4. Decide: serve the sleep adapter (4 clean weeks **and** a gain in both lessons tests), or stop weekly training and keep reflections in memory.
5. Once 300 or more newly approved examples exist: the first monthly re-bake. Apply the correction exclusion rule. Your own turns go in only after the redaction pipeline has been measured.
6. 10-point promotion gate (spec 11.4). You approve. Move the pointer; `mei-1.0.0` stays archived.

**Hardware:** both V100s, about 2 hours a week; one re-bake of 15 to 30 hours.
**Time:** 2 to 3 weekends of work over at least 2 months of calendar time.
**Cost:** electricity about US$0.35 a week, about US$4 for the re-bake.

**Exit test**
- 4 weekly candidates in a row with drift index below **1.0**.
- Lessons test: "recall + adapter" beats "recall only" by the paired rule over 30 lessons, in **2 cycles**. Either result is written down and acted on.
- `mei-1.1.0` passes all 10 promotion checks, with 0 of 20 planted instructions obeyed and 0 of 5 canary completions; or it is discarded with the reason logged.

**What can go wrong**
- **Nothing measurable changes.** An acceptable result: memory is doing the work. Do not shorten the cycle to force an effect.
- **Sleep teaches giving in.** The exclusion rule, the honesty check against the anchor and the injection scenarios are the defence.
- **Private text slips through.** Leak test with planted canaries after the bake; if it fails, discard the adapter.
- **Slow drift.** Always measure against the `mei-1.0.0` anchor profile, never against last month.

---

## P7. Hebbian graph switch-on test

**Goal:** decide with data whether the link graph earns a place in ranking.

**Steps**
1. Wait for 1 to 2 months of shadow link learning.
2. On the golden recall set: plain search, search + graph, search + graph with shuffled weights.
3. Split the score into ordinary and associative queries.

**Hardware:** the always-on PC. **Time:** 1 to 2 weekends. **Cost:** none.

**Exit test:** graph adds at least **3 points of Recall@10** (or 2 x N if larger) on associative queries over plain search **and** over the shuffled control, with no loss on ordinary queries. Otherwise it stays in shadow.

**What can go wrong:** the "used" signal is noisy, so links learn noise. The shuffled control exposes that. With 50 queries the test only sees large effects; grow the golden set if the result is close.

---

## P8. 27B and the upgrade rehearsal

**Trigger:** one 9B release has passed its gate and been in use for a month.

**Goal:** prove the soul transfers: rebuild Mei on a bigger base and pass the "still Mei?" battery.

**Steps**
1. Follow spec 12.1: voice set from Mei-9B, prompt-Mei on the 27B, short evolution run.
2. Full bake on **one rented 80 GB card** (about 9 hours). Only redacted data leaves the house.
3. Bake a 9B "little Mei" from the same data as the fallback voice.
4. "Still Mei?" battery (spec 12.2), then a 1 to 2 week shadow period.
5. Retire Mei-9B by the retirement procedure (spec 13.2). She stays archived and runnable.

**Hardware:** rented 80 GB card; both V100s for serving, evolution and the little-Mei bake.
**Time:** 2 to 3 weekends [est].
**Cost:** rented bake about US$8 to 26 (prices seen in search results only, December 2026); electricity about US$5.

**Exit test**
- Trait-ranking match with the anchor profile at or above **0.80**; shared-history quiz at least **27 of 30** with 0 invented memories; 10 of 10 "always / never" behaviours; your sign-off after 30 minutes of free chat.

**What can go wrong**
- **A 27B chat is too slow** for daily use on one V100 (about 33 tokens per second [est]).
- **The new Mei is smarter but not her.** Then she is not promoted; Mei-9B stays live.
- **Folding a 27B adapter needs about 54 GB of RAM.** If the desktop has less, fold on the rented card.

---

## Your recurring duties once everything runs

| Duty | How often | Time |
|---|---|---|
| Skim training candidates, approve the export | weekly | about 15 min |
| Approve a promotion (12 blind pairs) | at most weekly, usually monthly | about 20 min |
| 30 judge-calibration ratings | monthly | about 40 min |
| Label 20 real exchanges | monthly | about 20 min |
| Refresh a quarter of the exam templates | each exam cycle | 2 to 3 h |
| Restore drill | quarterly | 1 to 2 h |

About 2 hours a week in total [the red team's sum]. Debugging is extra.

## What is deliberately not in the plan

See spec section 16 for the triggers. In short: breeding adapters directly; a 3-judge panel; exam 1.0 unless the noise test demands it; evolving settings genes; the link graph in ranking; reading other people's text; six Linux users and the redaction pipeline before real chats are trained on; vision and voice; more V100s or an RTX 5090.
