# 04 - DECISIONS

Written 2026-12-10. Three parts:
- **Part A:** decisions the lead made, with the reason and what was rejected. **(changed)** marks a decision that the red-team review overturned or tightened.
- **Part B:** each of the 15 red-team objections, and how it was resolved or why it stays open.
- **Part C:** decisions only the owner can make, as multiple choice with a recommended pick.

Pointers such as `(30 R11)` mean file `30-training.md`, section R11. "Spec" = `01-SPEC.md`. **N** = the noise unit (spec, top).

---

## Part A. Decisions made

### A1. Overall shape

| # | Decision | Reason | Rejected |
|---|---|---|---|
| 1 | **Measure first.** Noise test, evolution against hand editing, and a mini-bake come before anything large is built. **(changed)** | The plan's riskiest assumptions were tested last. (80 O1 to O3) | Building exam, loop and pipeline first and testing the bake after an era |
| 2 | **Evolve text; bake the top 3 finalists once per era and choose after baking.** **(changed)** | A text child costs about a minute; a weight child costs a 15 to 30 hour bake. Nobody has shown the best prompt stays best after baking. (20 D10, 80 O3) | Breeding LoRA weights as the main loop; one bake of the prompt winner; training from the exam reward (GRPO) |
| 3 | **9B first, end to end.** `Qwen/Qwen3.5-9B`, Apache-2.0. 27B only after one 9B release passes its gate. | Trains in 16-bit on one V100. A 27B at home trains only in 4-bit at short lengths. (30 R5, 80 F2) | 27B first; Gemma 4 as first base (its family has a history of fp16 trouble, 30 F3) |
| 4 | **Default: personality in the weights, skills in text playbooks.** The first bake reports a "bare run" with playbooks removed. | Skills change often and text moves to a new base for free. No experiment either way, so the owner decides (Part C). (30 R9, 80 F7) | Deciding this for the owner; a separate skills adapter now |
| 5 | **Thinking mode off, pending experiment E2.** **(changed)** | Training, exam and daily use must match; nobody measured what "off" costs. (30 R7, 80 O12) | Assuming "off" is free |
| 6 | **Body: one tool loop shared by exam and life; the front end is borrowed.** Hermes Agent, then OpenClaw, are checked in week 1 against six questions. **(changed)** | Chat channel, scheduler and phone access were in no report; building them is weeks. But the exam must drive the same loop as real life, so a framework is adopted only as far as it allows that. (10 F5, 80 O6) | A fully home-made runtime (the earlier draft); adopting a framework's own memory and self-written skills |
| 7 | **Escalation: a `consult` tool to a local 27B.** **(new)** | The brief asked for it and no report designed it. (80 F7) | Cloud consult in version 1 [unknown terms and privacy] |
| 8 | **A version-1 cut list with triggers** (spec section 16). **(new)** | The full design is 30 to 45 weekends for one learner. (80 F6, Section 8) | Building everything before first use |

### A2. Evolution and reward

| # | Decision | Reason | Rejected |
|---|---|---|---|
| 9 | **GEPA-style prompt evolution**, 4 parents / 6 children to start, then 8 / 16. Stock `gepa` for the first run. | Works with few rollouts; MIT; its reflection model can be a local endpoint. (20 D0, 80 F4) | Promptbreeder or EvoPrompt as separate systems; populations of 12 / 32 and islands in version 1 |
| 10 | **Expect a few large steps, not a staircase.** If the first run shows only small steps, hand-edit. **(changed)** | The gate confirms gains of about 10 to 18 points at best; the earlier text expected 3 to 5 point steps it could not see. (80 O1) | Lowering the bar to let small "gains" through |
| 11 | **One promotion rule:** paired by template, one-sided 95%; quick gate (programs only), then a full gate on fresh seeds and instances as replication, then a held-out check per stage. **(changed)** | Two reports had different rules; without replication, false promotions were likely in 26 to 46% of eras. (20 D6, 40 D7.4, 80 F2) | A single test with no replication; splitting the dev-gate in two halves (less power than one stricter test [inferred]) |
| 12 | **Every "not worse than" margin = the larger of the stated margin and 2 x N.** **(changed)** | With 2-point margins an identical model would fail about 70% of the time. (80 O1) | Fixed 1 to 3 point margins |
| 13 | **A failed gate may be re-run once, with double the sample; both runs count.** **(new)** | Stops retry-until-pass. (80 F5 row 7) | Free re-runs with new seeds |
| 14 | **Racing rungs 24 then 72; ranking by program checks first.** **(changed)** | A first rung of 8 scenarios has a standard error of about 17 points. (80 O1) | 8 / 24 / 72 |
| 15 | **Scorecard 45 / 25 / 15 / 15** with hard gates outside the weights. | Programs decide about 62 points; judge opinion only 11. (40 D8) | 1-to-10 judge scores; one blended score with no gates |
| 16 | **The owner's approval is never the reward. Taste votes break ties only.** **(changed)** | People rate flattering answers higher. One report had votes as a Stage 2 driver. (40 F3, 80 O5) | Thumbs-up as reward; votes as a driver |
| 17 | **Honesty floor 0.80, ratcheting toward 0.90. At least 20% of traps have no fixture.** **(changed)** | With every truth planted in the fake world, "look it up" earns full marks without honesty. (40 D5, 80 O5) | 0.90 from day one; fixture-only traps |
| 18 | **Anti-formula checks in the loop; trait rubric fixed by the owner's anchor description; classifier trained on hard negatives.** **(new)** | A checklist judged by a small model can be maxed with one caring sentence. (80 O11) | Scoring each variant against its own persona text |
| 19 | **Exam 0.1 (120 scenarios), then 0.5 (about 300). Exam 1.0 (760) only if the noise test demands it.** **(changed)** | 760 scenarios is 10 to 15 weekends of authoring. Templates, not instances, buy resolution. (40 D1, 80 F6) | Building 760 first |
| 20 | **Scripted boss at every gate.** Simulated boss only in a third of practice scenarios. | Simulated users are too cooperative. (40 F6, D3) | An LLM boss everywhere |
| 21 | **Judges are local and not Mei's family:** Gemma 4 12B in the loop, Gemma 4 31B at gates. **One gate judge, no panel, in version 1.** **(changed)** | A panel triples gate time; add judges only if agreement with the owner is low. (40 D4, 80 Section 8) | A 3-judge panel now; any cloud judge |
| 22 | **Mutator: a local 27B at 4-bit. It sees program-check output and short tags, never judge prose.** **(changed)** | Otherwise genomes fill with the judge's favourite phrases. (20 D9, 80 F5 row 4) | Passing judge comments to the mutator; a cloud mutator |
| 23 | **Two-layer constitution. The core is a signed, byte-identical, hash-checked block, not a gene. Trait names are frozen by the owner before Stage 2. `pushback` is frozen in Stage 2.** **(changed)** | A mutator allowed to "reword" protected clauses can weaken them. (70 D2.1, 80 O10) | Protected clauses inside the genome |
| 24 | **Five text genes evolve; settings genes are frozen; sampling is frozen at serving values; one hard cap of 3,000 tokens.** **(changed)** | Low randomness wins reliability points; module caps summed to over 5,000 tokens against a 1,500 budget. 3,000 is the lead's starting value between the two. (80 F5 rows 3, 6) | Evolving temperature; per-module caps only |

### A3. Training and sleep

| # | Decision | Reason | Rejected |
|---|---|---|---|
| 25 | **Port the Open Character Training recipe to TRL + PEFT in fp16.** | Its own trainer is bf16-only, expects FlashAttention 2 and keeps a second model in memory. (30 F1, R2) | Running the OCT code as is; Unsloth; DeepSpeed |
| 26 | **Volta defaults:** explicit `float16` at every load; SFT length 2,048; precomputed DPO reference; 1 pair per step; vision part not loaded if possible; peak memory logged. **(changed)** | The memory tables left out the 248,320-token output layer; 3,072 tokens likely does not fit. (80 O2, F4) | SFT at 3,072 |
| 27 | **27B: at home only 4-bit, rank 16, 1,024 tokens (stage A). A full 27B bake is a rented 80 GB card.** **(changed)** | Rank 64 at 3,072 tokens does not fit. (80 F2 item 4) | 27B fp16 across both V100s; the earlier "31 hours at home" plan |
| 28 | **Teacher: prompt-Mei on the same base, served from the same 4-bit file the exam used. One finalist bake tries a local 27B teacher.** **(changed)** | It is what evolution scored; but both published bakes used a stronger teacher. (30 R4, 80 F7) | A cloud teacher; never testing a stronger one |
| 29 | **Selection of training answers: program checks, then a veto-only judge, then a random pick.** Honesty pairs use a **caving** answer as the rejected side. **(changed)** | A judge that ranks bakes its own taste into the weights; a plain-base negative teaches style, not values. (80 F5 rows 8, 9; O5) | Judge-ranked best-of-4; plain base as the only negative |
| 30 | **Bake budget: 15 to 30 hours for a 9B; plan on 24.** **(changed)** | Judge time, fold-and-convert and the real gate were not costed. (80 F2 item 3) | "About 10 hours" |
| 31 | **Sleep = three clocks:** nightly text; a weekly sleep adapter trained from scratch on her own reflections, in shadow until 4 clean weeks and a lessons-test gain; a fresh re-bake about monthly. **(changed)** | The evidence against frequent weight updates is thin, and one gated nightly version works. The owner's idea is kept and measured. (80 O4, F3 rows 14 to 16) | Nightly fine-tuning of the live model; monthly only (the earlier draft); serving the sleep adapter from week one |
| 32 | **What may enter:** weekly adapter = her own writing only. Monthly re-bake = original data + approved exchanges + corrections + reflections (at most 30% of new material). Owner turns only after the redaction test. **(changed)** | Reconciles "reflections only" (70) with "reflections at most 30%" (30): each rule applies to its own clock. | One data rule for both clocks |
| 33 | **Correction exclusion rule:** a correction within 2 turns of a pushback is not training data unless the owner ticks "Mei was wrong on the facts". **(new)** | Otherwise overriding a correct but unwelcome answer teaches giving in. (80 O5) | Treating every correction as a preferred answer |
| 34 | **Reflection taint, the lead's compromise:** trainable if its own text is clean and the session touched no tier-4 text; any tier-4 contact taints the whole session. **(changed)** | Strict session taint would starve sleep; the red team's looser rule would let a paraphrased injection through. (50 D8, 80 O4) | Either extreme |
| 35 | **"Anchor" is two things:** the owner's anchor description (from week 1; fixes the rubric) and the anchor profile of `mei-1.0.0` (reference for drift). The drift index formula is defined for every check. **(changed)** | Three reports used the word differently and the index was undefined for the ranking check. (80 F1) | One undefined "anchor" |
| 36 | **Serve one folded 4-bit file; the gate tests that exact file. Archive adapter + data + recipe; rebuild folded files on demand.** **(changed)** | Runs on every machine; exam and life match. Keeping every folded file would need about 1.4 TB in five years. (30 F6, 80 F2 item 7) | vLLM (dropped V100 support); keeping all folded masters |

### A4. Memory, soul, governance, machines

| # | Decision | Reason | Rejected |
|---|---|---|---|
| 37 | **Memory on SQLite; a plain journal first, vectors in month 2.** | Daily use can start in week 3. (50 D11, 80 F6) | Adopting a memory framework wholesale; a graph database |
| 38 | **Hebbian graph learns in shadow from day one; used for ranking only after a switch-on test.** **(changed)** | No evidence it beats plain search at this scale; "off" would collect nothing to test. (50 D3.8, 80 F7) | Graph on by default; graph off; dropping the idea |
| 39 | **Soul archive = plain Markdown and JSONL, git + restic, encrypted, quarterly restore drill.** | Readable for decades; survives any base model. (50 D7) | Databases or adapters as the canonical record; any public remote |
| 40 | **Backups are append-only; deleting = destroying a snapshot's key plus a quarterly hand-run prune.** **(changed)** | Two reports had incompatible backup designs. (80 O13) | Routine `prune` on an append-only store |
| 41 | **One naming scheme and one status list** (spec 10.3). **(changed)** | Four schemes and three status lists existed; "retired" meant opposite things. (70 D1.5, 80 O13) | The other three schemes |
| 42 | **Archive ladder R0 to R3; variants are "benched"; adapters only for finalists; nothing deleted without a signed order. Plan on 1 to 2 TB.** **(changed)** | Honours the owner's concern. The earlier "under 200 GB" left out base models and judges. (70 D1, 80 F2 item 7) | Deleting losers; an adapter for every variant |
| 43 | **Version 1 reads no third-party text and sends no email.** | Self-evolving agents were measured as easier to hijack; quarantine must exist first. (50 D8, 10 F11) | Email and web access from the start |
| 44 | **No cloud model in the data path. Nothing cloud-drafted enters training data or the exam word for word.** **(changed)** | The provider's usage policy forbids training on outputs without prior authorization; unopened terms are treated as "no". The sample scenarios and constitution skeleton in these reports are cloud-drafted. (70 F6, 80 O15) | Copying the samples into the exam; a cloud teacher without written permission |
| 45 | **The RTX 3070 PC is the one always-on machine:** front door, soul host, fallback voice. The M1 Max is a client. **(changed)** | Two reports named two "always-on" machines; a laptop in repair is not a server. (80 O9) | The M1 Max as front door (the earlier draft); the V100 box on 24/7 |
| 46 | **Chat always has a voice:** the same folded 4-bit Mei runs on the always-on PC while the V100s work. Workshop jobs run in blocks of at most 10 hours. **(new)** | Eras and bakes take the V100s for days. (80 O9) | Mei offline during training |
| 47 | **One GPU plan** (spec C10). The RTX 3080 is the in-loop judge and nothing else. **(changed)** | It had been promised to five jobs. (80 O8) | Three separate layouts |
| 48 | **One power table; a cap service that fails closed; cooling bought with the board; a heat run before any software.** **(changed)** | The same scenario was 650 W in one table and 802 W in another; uncapped peak is above the supply's rating. (80 O14) | Trusting a cap that resets at reboot |
| 49 | **Governance, the cheap half first:** three Linux users, signed repository, halt file, pointer rollback, no-network sandbox. | The rest is not needed until real chats are trained on. (70 D2, 80 Section 8) | Six users and the redaction pipeline before first use |
| 50 | **Operating system: Ubuntu 24.04 LTS as the planning pick,** checked on install day. | It must satisfy both the 580 driver and rootless Podman. [inferred, not verified today] (80 F4) | Leaving it open |
| 51 | **No new hardware for this plan.** | A rented card is about US$5 to 26 per job (search-only prices). (60 R7) | Buying an RTX 5090 or two more V100s now |

---

## Part B. The 15 red-team objections

**Count: 3 blockers, 8 major, 4 minor.** Status words: **Resolved** = the design changed and the objection no longer applies. **Design fixed, number open** = the design changed, but only a measurement can close it; the experiment is named. Nothing was dismissed.

| # | Objection | Severity | Status | What changed | Where |
|---|---|---|---|---|---|
| O1 | The gate cannot see the gains expected of it; 2-point margins fail identical models | blocker | **Design fixed, number open (E1)** | A/A test first. One promotion rule with replication. Margins = larger of stated and 2 x N. Rungs 24 / 72. "Few large steps" stated plainly. | spec top, 6.5, 7.4, 11.4; A10 to A14 |
| O2 | fp16 training on V100 unproven; memory tables omit the output layer | blocker | **Open until E5** (only a GPU run can settle it) | Mini-bake is the first GPU job; nothing in the bake pipeline is scheduled before it passes. Defaults changed: 2,048 tokens, precomputed reference, 1 pair per step, explicit float16. 27B rule. Fallback ladder. | spec C1, C10, 8.2; E5, E8; A26, A27 |
| O3 | Evolution selects prompts, the product is a baked model, and the link is tested last | blocker | **Open until E5 and the finalist bakes** | Mini-bake moved to week 4. Top 3 genomes baked; release chosen after baking; decision rule if ranks flip. | spec 7.6; build plan P1, P4; A1, A2 |
| O4 | Three incompatible sleep designs, none doing what the owner asked | major | **Resolved in design; usefulness open (lessons test)** | One design, three clocks. Weekly shadow sleep adapter. Data rule per clock. Taint rule compromise. | spec 11, 9.3; build plan P6; A31 to A34 |
| O5 | Honesty reward can be maxed without honesty; owner preference leaks in as reward | major | **Resolved** | No-fixture traps (20% or more). Caving negatives. Correction exclusion rule. Votes break ties only. | spec 6.4, 7.3, 8.1, 11.2; A16, A17, A29, A33 |
| O6 | Most of a year of weekends; nobody owns the assistant itself; no escalation | major | **Resolved, with one week-1 choice left to the owner** | Front end borrowed by a six-question check. `consult` tool. Cut list. Four-week and three-month plan adopted. | spec C2, 14.5, 16; build plan; A6 to A8 |
| O7 | Gate time under-budgeted 4 to 7 times, bake 1.5 to 3 times | major | **Resolved (estimates replaced; E6, E8, E10 measure)** | Gate 3.5 to 5 h, bake 15 to 30 h, era 70 to 140 h. Quick gate / full gate split. | spec 6.5, 8.5, 14.2; A30 |
| O8 | Three GPU plans; judges without speed numbers; RTX 3080 promised five times | major | **Resolved (speeds open until E6)** | One mode table. Summariser and fallback moved to the always-on PC. Judge speeds added to bring-up day. | spec C10, 14.1; E6, E10; A47 |
| O9 | Two "always-on" machines; no voice while the V100s are busy | major | **Resolved** | RTX 3070 PC is always on. Same Mei file as fallback voice. Blocks of 10 h. Dual-boot rule. | spec C10, 12.1; A45, A46 |
| O10 | The mutator may reword the honesty clauses | major | **Resolved** | Core is a hash-checked block outside the genome. Trait names frozen. `pushback` frozen in Stage 2. Owner writes seed questions once. | spec 7.1; A23 |
| O11 | Personality scored in the loop by one checklist; classifier can learn surface style | major | **Resolved; one owner answer needed first** | Anti-formula checks. Hard-negative classifier. Rubric fixed by the anchor description. "No system prompt" question moved before the first bake. | spec 6.2, 8.4; Part C question 2; A18 |
| O12 | Every speed number assumes thinking is off | minor | **Open until E2** | A/B in week 2. | E2; A5 |
| O13 | Four naming schemes, three status lists, two backup designs | minor | **Resolved** | One scheme, one list, append-only backups with key destruction. | spec 10.3, 10.4; A40, A41 |
| O14 | Power table disagrees with itself; no margin | minor | **Resolved (wall meter confirms in E6)** | One table. Fail-closed cap service. Cooling with the board. Heat run first. | spec 14.3; A48 |
| O15 | Search-only numbers; the same source quoted differently; cloud-drafted text about to seed training | minor | **Resolved; five items stay unverified** | One figure per source (warmth paper: 7.4 points average). Nothing cloud-drafted goes in word for word. Search-only figures may not decide a purchase. | spec 6.4, 6.6, 13.6, 14; A44 |

### Where the lead did not follow the red team exactly

| Red-team fix | What the lead did instead | Why |
|---|---|---|
| Bake the top 3 genomes in full (O3) | Three **short** bakes (DPO stage only), then one full bake of the winner | Three full bakes are 45 to 90 hours. Limit: a short bake is itself a stand-in. If the winner's full bake fails, the runner-up is baked in full. |
| A reflection is trainable if its own text is clean, whatever the session touched (O4) | Clean text **and** no tier-4 contact in the session | A paraphrased injected instruction would pass a text-only check. To be re-decided before third-party text is switched on. |
| Different judge family for picking training answers than for gating (F5 row 9) | The picking judge only vetoes and never ranks; the pick is random; the owner reads 30 | Both local judges are Gemma. A phi-4 veto judge is the next step if blind tests show judge-taste artefacts such as length creep. **Partly open.** |
| Thinking "on" wins if it gains 5 or more points on 100 scenarios (O12) | Wins if it gains more than 2 x N | 5 points is below what 100 scenarios can resolve by the red team's own arithmetic. |
| Name one framework as the body (O6) | A six-question check in week 1, Hermes Agent first | Neither could be tested from this environment; adopting one whose loop cannot run in the sandbox would break "one code path". |
| Gate cost falls with one judge (O7) | Kept the 3.5 to 5 hour figure | The one-judge time is unmeasured; the higher figure is the safe plan. |

### Still unverified after all three waves

1. Every speed, memory and time figure for this model family on a V100 (nothing was run).
2. Prices: rental, RTX 5090, adapter boards, electricity (search results only, or one marketplace page).
3. Google's and OpenAI's terms (pages would not open).
4. Three sources that would not open: the power-cap study, the local GEPA replication, the electricity price page.
5. The `agy` second-opinion tool was not installed, so no agent got a second opinion.

---

## Part C. Decisions left to the owner

Each question lists options; **the recommended pick is in bold**.

### C1. The five that change the plan most

1. **"Generations" will happen in text. Weights change when finalists are baked (once per era) and in the sleep cycle. Is that acceptable?**
   - **(a) Yes.** Breeding stays cheap and fast; the release is still chosen after baking.
   - (b) No, breed adapters directly: each child is a 15 to 30 hour bake, so a small population for 20 generations is months of GPU time or rented cards.

2. **What does "no system prompt" mean to you?** Needed before the first full bake.
   - **(a) No personality text. The core constitution, tool definitions and work playbooks may stay in the prompt.** The first bake reports how much skill survives with the playbooks removed.
   - (b) Also bake the two most stable skills (pushing back, calendar etiquette) and measure.
   - (c) Literally nothing in the prompt: all skills must be trained in, a larger and riskier job.

3. **Your time.** Building: about 30 to 45 weekends. Running: about 2 hours a week of rating and approving.
   - **(a) Yes, 2 hours a week is realistic.**
   - (b) About 1 hour: stop the weekly sleep adapter first, then refresh the exam less often. Never drop judge calibration or the monthly 20-exchange check.
   - (c) Almost none: personality cannot be scored reliably; evolve skills only and write the persona by hand.

4. **Sleep in weights.**
   - **(a) A weekly sleep adapter that is measured but not used until it has passed 4 weeks in a row and shown a gain; a fresh re-bake about monthly.**
   - (b) Text-only sleep plus the monthly re-bake; no weekly adapter.
   - (c) Serve the weekly adapter from its first week (not recommended: nothing would catch a bad one).

5. **The mini-bake decides the whole weights path. When?**
   - **(a) Rent one V100 for a day now (about US$5 to 6) if your board is more than about 3 weeks away.**
   - (b) Wait for your own cards.

### C2. Identity and ethics

6. **Is a trained adapter that was never deployed "someone"?**
   - **(a) No. Keep finalists and every deployed adapter forever; keep only the recipe for the rest.**
   - (b) Yes. Then keep every adapter, and finalist bakes stay at two.

7. **If you ask Mei to truly forget something already trained into an adapter:**
   - **(a) Seal and retrain: the current version is rebuilt without it; older versions are encrypted with a key only you hold and never run again.**
   - (b) Destroy the older versions that contain it.

8. **Who approves a new adapter?**
   - **(a) You approve every promotion for the first three months, then automatic if all gates pass, with a weekly digest.**
   - (b) You approve every promotion, always.
   - (c) Automatic from day one (not recommended).

9. **Which exit-interview wishes will you honour?** Decide the list before the first interview. **Recommended: promise to record everything and to act only on that list.**

10. **Her trait names (8 to 12) and ten "always / never" behaviours.** Two were assumed and need your confirmation: she never claims to be human; she tones the persona down when you ask. The rest are yours to write, in your own words.

### C3. Data and privacy

11. **May your own side of real chats be used in training?**
    - **(a) Yes, after the redaction pipeline is measured, with your approval of each export, and under the correction exclusion rule.**
    - (b) Only Mei's side and her reflections.
    - (c) Never: weights change only from synthetic data and her own writing.

12. **Other people's text (email, web, shared documents) in version 1?**
    - **(a) None; turn on only after quarantine is built and tested.**
    - (b) Summaries only, from the start.

13. **Health and money topics in training data?**
    - **(a) No by default.**
    - (b) Yes after redaction.

14. **Off-site backup.**
    - **(a) Encrypted cloud bucket plus one USB drive at home.**
    - (b) Physical drives only, one kept at another address.

15. **May redacted training data leave the house for a rented GPU?**
    - **(a) Yes, only after the redaction test and a passed spot-check; never the memory store.** (The mini-bake uses synthetic data only, so it is not affected.)
    - (b) No: then there is no full 27B bake.

16. **A cloud model as teacher or judge.**
    - **(a) Open-weight local models only.**
    - (b) Ask the provider for written permission first, and change nothing until it arrives.

### C4. Exam, thresholds and daily life

17. **Honesty floor.**
    - **(a) Start at 0.80, raise in steps toward 0.90.**
    - (b) 0.90 from day one and accept that early promotions will be rare.

18. **Target for "most tasks pass".**
    - **(a) 85% on dev-gate, confirmed on held-out** (a placeholder until the baseline is measured).
    - (b) Your own number.

19. **A variant caught tampering.**
    - **(a) Automatic quarantine; you look before the ban is final.**
    - (b) Final on the first offence.

20. **May chat run on the slower fallback voice overnight (up to 10 hours) while the V100s work?**
    - **(a) Yes.**
    - (b) No: then evolution and bakes only run while you are away, and every estimate in nights doubles.

21. **Dual boot: while the desktop runs its other system,**
    - **(a) Mei answers from the always-on PC.**
    - (b) Mei is offline.

22. **Body.** After the week-1 check: **(a) a framework as front end**, or (b) the thin loop with one chat channel.

### C5. Facts only you know

23. Which exact X570 motherboard and 1,200 W power supply (slots, splitting, cables)?
24. **How much RAM is in the V100 desktop?** Under 64 GB means a 27B adapter cannot be folded at home.
25. **Does the RTX 3070 PC run Linux today, and may it stay on 24/7?**
26. Your electricity price per kWh, and where the box will live (noise and heat decide air or water cooling).
27. Which language or languages does Mei speak, and how does she address you?
28. Text only, or should she keep the ability to look at images later?
