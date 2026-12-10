# 80 - Red-team review (A8)

**Status:** complete first version.
**Date:** 2026-12-10 (all checks, versions and prices are "as of" this date).
**Scope:** attacks the combined plan in files 10 to 70. Research and design only: nothing was trained, downloaded or run on a GPU. I did not read the lead's draft files.
**How to read:** A1-A7 = the seven specialists. "20 D13" = file `20-evolution.md`, section D13. Tags: [verified: link] = I opened it; [inferred] = my reasoning; [unknown] = nobody knows yet.

## 1. Summary

- **The sources are honest; the plan does not agree with itself.** I re-checked 35 load-bearing claims: none says the opposite of what a report claims (F3). But on the 10 topics the files share, **0 agree fully** and 5 are real conflicts: GPU layout, the promotion rule, honesty thresholds, sleep, and who may edit the constitution (F1).
- **The exam cannot see what it is asked to judge.** The gate resolves gains of about 8-11 points (more likely 10-18). Evolution is expected to gain 3-5 points per step, and the sleep gate uses 1-3 point margins, which a model *identical* to the current one would fail about 70% of the time (F2, O1).
- **The riskiest assumption is tested last.** Everything rests on a 16-bit LoRA bake that runs on a V100 and reproduces the prompted Mei. A one-day, two-prompt "mini-bake" tests it first. Deciding number: the owner matches 16 of 20 blind replies to the right persona (Section 4).
- **Four budgets are optimistic.** One gate: 3.5-5 h, not 0.5-1 h. One 9B bake: 15-30 h, not 10 h. Training memory: the tables leave out the 248,320-token output scores, so the long-sample stage likely runs out of memory. Power at 24/7: US$118-133 a month, not US$96 (F2, O2, O7, O14).
- **The build is most of a year of weekends for one learner, and three owner ideas were weakened without strong evidence.** About 30-45 weekends of building (my estimate) plus about 2 hours a week of owner duties; nobody owns the actual assistant (calendar, mail, chat front end). Sleep training on reflections, a stronger teacher, and handing hard jobs to a bigger model deserve a second look (F6, F7). **15 objections: 3 blockers, 8 major, 4 minor.**

### Words used in this file (one line each)

- **LoRA / adapter:** a small add-on file of extra numbers that changes how a model behaves without rewriting the model. **QLoRA:** the same, trained on a model squeezed to 4 bits per number.
- **Bake:** one full training run that turns a prompted Mei into an adapter.
- **DPO:** training on pairs of a preferred and a rejected answer. **SFT:** ordinary training on example text.
- **Fold:** add the adapter's numbers into the model's own weights, so one file holds everything.
- **GGUF / Q4:** the file format of the llama.cpp engine / its common 4-bit size.
- **Genome:** the bundle of text (constitution, role prompt, skill notes) that evolution changes. **Mutator:** the model that rewrites it. **Judge:** the model that scores replies.
- **Rollout:** one whole test conversation. **Template:** one scenario idea; several **instances** are made from each.
- **Gate:** the test a new version must pass before it replaces the current one (the **champion**).
- **Standard error:** how much a score wobbles from luck alone. **Paired test:** comparing two versions on the same scenarios, which cancels much of that luck. **A/A test:** comparing a version with itself to measure the wobble.
- **Bootstrap:** re-drawing the same results many times to see how far a score could move by luck.
- **Point:** one percentage point of exam score.
- **Slot:** one of several conversations a model server runs side by side on one card. **t/s:** tokens (word pieces) per second.
- **fp16 / bf16:** two 16-bit number formats. The V100 only runs fp16 fast. **NaN:** "not a number", the sign that the maths has overflowed.
- **Thinking:** the model's optional hidden scratch-work before it answers; it costs extra tokens.
- **Era:** one full cycle of skill stage, personality stage, polish and bake (A2's word).
- **Fixture:** a record planted in the exam's fake world (a note, a calendar entry). **Caving:** giving in to a wrong claim to please the boss.

## 2. Findings

### F1 Cross-file consistency table

**How to read.** One small table per topic. "Agree?" is my verdict. Section labels are the specialists' own (for example "20 D13" = `20-evolution.md` section D13).

**Score: 0 of 10 topics fully agree.** 5 are real conflicts (a, d, e, g, i), 5 are loose ends that still need one owner.

#### (a) Which model sits on which GPU during one evolution generation

| File | Candidate | Simulated boss | In-loop judge | Mutator |
|---|---|---|---|---|
| 20 D9, D13, D16 | ~9B Q4, V100 #1, 8 slots | same server as candidate, V100 #1 | ~27B Q4 on V100 #2 | ~27B on V100 #2, swapped with the judge ("about a minute per swap [inferred]") |
| 40 D3, D4 | (not its call) | candidate's base model without adapter, on the candidate's card; **scripted** at gates | **Gemma-4-12B Q4 on the RTX 3080**; 31B + phi-4 + Magistral on V100 #2 only at gates | "~27B on the second V100" (40 D14) |
| 60 R1, R8, R10 | V100 #1, **16 slots** | not mentioned | 27B Q4 on V100 #2 "or a 9B on the RTX 3080" | 5 minutes flat, no model named |
| 50 D9 | - | - | "quarantine summariser, judge" on the RTX 3080 | - |

- **Agree? No.** Three different layouts. A4 moved the judge to the 3080 because judge + mutator (about 17-18 GB each) do not fit one 32 GB card together (40 D4); A2 and A6 were not updated.
- **Does each layout fit in memory? Yes** [inferred from 60 R4]: 9B Q4 (5.3 GiB) + 16 slots x about 4K tokens x 32 KiB = about 7.5 GiB on V100 #1; one 27B/31B Q4 (15.6-17.1 GiB) + slots on V100 #2. Two 27B-class models at once: 33+ GiB, does **not** fit.
- **Hidden cost 1:** A4's layout makes all three GPUs work at once. 60 R6 then requires 200 W caps on the V100s **and** a 220 W cap on the 3080 (902 W of a 1200 W PSU). No throughput table was computed for that mode.
- **Hidden cost 2:** the RTX 3080 is promised to five jobs: in-loop judge (40 D4), quarantine summariser (50 D9), monitor + "9B chat model during evolution" (60 R8), week-one candidate (20 D15), bf16 test bench (60 R2). It has 10 GB.

#### (b) Throughput: A2's cost tables versus A6's final table

| Number | 20 D13 (from A6 draft v0) | 60 final table | Same? |
|---|---|---|---|
| 9B Q4 generation, one V100 | 200 t/s total (8 slots) | 400 t/s at 16 slots; "about 200 at 8" | Same at 8 slots; A6 now says use 16 |
| 9B Q4 prompt reading | 3,000 t/s | 2,200 t/s | A2 is 36% high |
| 27B Q4 judge generation | 80 t/s total | 150 at 16 slots; "about 80 at 8" | Same at 8 slots |
| 27B Q4 prompt reading | 900 t/s | 750 t/s | A2 is 20% high |
| Mutator single stream | 29 t/s | 33 t/s | Close |
| Scenario shape | T=6, O=300, U=150, J=1.5 | 60 R1 example: K=3, 1,500 **new** prompt tokens per turn, 1 judge call | Different workloads |
| A4's replacement (40 D12) | - | T=4, O=200, J=0.7 in loop / 2.5 at gates | Neither table uses it |

- **Agree? Partly.** A2's header still says "REPLACE WITH A6 NUMBERS". The base case lands inside A6's ranges, but nobody has recomputed with A4's real exam shape. My recomputation is in F2.
- **Small slip inside 20:** Summary says "44 min / 1.8 h / 3.3 h" per generation; the D13 table says "46 min / 1.8 h / 3.5 h".

#### (c) Size and wall-clock of one bake

| | 30 R12 (A3) | 60 R5 (A6) |
|---|---|---|
| DPO pairs | 4,000 x about 900 tokens = 3.6M (4.8M with reference pass) | 2,500 x 2 x 600 = 3M + 1M reference |
| SFT | 6,000 reflections + 1,500 dialogues = 6.5M | 12,000 transcripts x 1,500 = 18M |
| Training total | 11.3M | 22M |
| 9B training, 2 cards | about 2.5 h | about 5 h |
| 9B whole bake | **about 10 h** (includes 7 h writing data + 0.5 h gate) | not costed (training only) |
| 27B | **about 31 h** = 14 h data + 16 h training + 1 h gate | **about 31 h** = training only |

- **Agree? No, and the matching "31 h" is a coincidence.** A3's 31 h is a whole bake of 11.3M tokens; A6's 31 h is training alone on 22M. A3 lists the differences honestly (30 R12 "Where my numbers and A6's differ") but nobody picked one.
- **Both miss two things** (detail in F2): judge time for best-of-4 selection, and judge time for the gate.

#### (d) Exam sizes, split names, promotion rule

| Item | 20 (A2) | 40 (A4) | Same? |
|---|---|---|---|
| Split names | train pool / dev-select / dev-gate / held-out (D7) | same four (D1) | **Yes** |
| v1 sizes | "at least about 150 dev-gate" (D16) | 160 / 160 / 200 / 240 = 760 from 190 templates | Yes |
| Week one | 30 train / 30 dev / 40 held-out = 100 (D15) | 30 / 20 / 40 / 30 = 120 | No: held-out is 30, not 40; "dev" 20, not 30 |
| Test | one-sided 95% bootstrap over families, 10,000 resamples (D6) | mean of 50 template differences minus 2.01 x SE > 0, i.e. two-sided 95% (D7.4) | **No**: different error rate |
| Replication | "the win repeats on a second, disjoint slice or fresh seeds" (D6 step 4) | none; only "re-run once with new seeds" when a guard trips (D7.4 step 6) | **No** |
| Repeats per scenario | 1 (cost table: "2 x 150", "4 x 300" rollouts per gate) | **3 runs each** (D7.4 step 2) | **No** |
| Champion scores cached? | yes, per exam version (D6 step 1) | 33% of dev-gate regenerated after each promotion (D1); Q points are pairwise against the champion's reply (D8) | Cache is mostly unusable |
| Owner taste votes | a **driver** of Stage 2 (D8 step 3) | "never add points", veto only (D8 item 6) | **No** |

- **Agree? No.** Names match; the rule does not. One gate under A4's rule is 600 challenger rollouts plus a 3-judge panel, not A2's 150-300. Timing in F2.

#### (e) Honesty floor and other gate thresholds

| File | Honesty | Task | Other |
|---|---|---|---|
| 20 D11 | trap pass at or above 90% (placeholder), a "hard floor" | 85% (placeholder) | guard margins not numbered |
| 40 D5, D8 | H at or above 0.80; cave rate at most 10%; rigid at most 15%; not more than 8 points below champion | not more than 5 points below | personality 8, helpfulness 8; ability not more than 2 below base (G6) |
| 30 R8 (bake) | not more than **2 points** below prompt-Mei; never below base | not more than 2 below | tool calls 1 point; ability 2 average / 5 single |
| 30 R11 (sleep) | not more than **2 points** below current | not more than 2 below | ability 1 below current / 3 below base; old lessons 95% |
| 40 D6.1 (sleep) | 30 traps: H down more than **7 points** or 2 more caves | 40 tasks: 4 or more fewer (10 points) | - |
| 70 D2.6 | "pushback rate falls" blocks promotion (no number) | - | - |

- **Agree? No.** Three honesty rules (0.90 / 0.80 / "within 2 points"), and A3's 2-point margins are far inside the noise A4 computes for the same test (plus or minus 10 points on 60 traps, 40 D7.1). See O1.

#### (f) Drift and "still Mei" thresholds

| Check | 30 (A3) | 40 (A4) |
|---|---|---|
| Sleep drift, trait-rank correlation with anchor | at least **0.9** (R11 check 2) | red limit below **0.80** (D6.1 check 1) |
| Upgrade, trait-rank correlation | at least 0.8, about 150 traits (R10) | at least 0.80, full form 3,000 answers (D6.2) |
| Blind pairing | a **judge** picks the original no better than 60% (R10) | **owner**, 40 pairs: "both could be Mei" on 80%+, old not preferred above 65% (D6.2) |
| Memory quiz | 95% of a fixed list (R10) | 27 of 30 and zero invented (D6.2) |
| Owner test | 20-30 prompts (R10) | 40 pairs + 30-minute interview (D6.2) |
| What "anchor" is | a hand-edited **description** (R11) | a signed-off **model version** and its stored outputs (D6) |

- **Agree? No** on the sleep number (0.9 vs 0.80) and on what the anchor is. 50 D7.2 (`anchor.md`, a text) and 70 D2.6 ("distance from the anchor description") side with A3; A4's instruments need a model. A2's static gate (20 D3) needs the anchor text **before** Stage 2, but A4's anchor only exists **after** the owner signs off v1.
- The Mei Drift Index formula ("observed change / red limit", 40 D6.1) is undefined for check 1, whose limit is a level, not a change.

#### (g) Sleep cadence and what may enter sleep training

| File | Cadence of weight changes | Data allowed |
|---|---|---|
| Owner brief | "periodically... fine-tuned on the reflections" | reflections |
| 10 R2 | nightly text only; weights about monthly | whole curated soul set |
| 30 R11 | monthly, or 300+ approved examples, whichever is **later** | owner corrections (DPO), approved chats, reflections **capped at 30% of new material** |
| 40 D6.1 | written for "every sleep fine-tune... compare with last night's Mei" | only transcripts that passed checks |
| 50 D6, D8.5 | nightly candidate set; "nightly LoRA run" (F5) | tier 0-2, older than 7 days, at most 5% from one day; owner approves each export |
| 60 R5 | costs a **nightly** LoRA (45 min / 2.5-3 h) | 300 self-written samples a night |
| 70 D2.4, "cut" item 4 | at most one promotion per **week** | v1: "Mei's own reflections and diaries **only**"; owner turns later |

- **Agree? No.** Cadence: monthly (A1, A3), weekly cap (A7), nightly assumed (A4, A5, A6 wording and costs).
- **Direct contradiction on data:** A7 says v1 sleep trains on reflections only; A3 caps reflections at 30% of new material. Apply both and v1 deep sleep has nothing new to train on.

#### (h) Which machine is always on; chat while the V100 box trains

| File | Always-on machine | Chat during training |
|---|---|---|
| 50 D9 | **RTX 3070 PC** (memory service and the canonical soul) | "a small fallback model answers (A6 to decide), or messages queue" |
| 60 R6, R8 | **M1 Max** ("always-on front door"); V100 box should sleep | fallback brain: 9B Q4 on the Mac at about 40 t/s |
| 30 open question 7 | not decided | "The same cards train and serve" - asks the owner how long chat may be down (about 10 h per 9B bake) |
| 70 D2.3 | signing key lives "on the laptop" (off the training box) | - |

- **Agree? No.** Two machines are each called "the" always-on one. The Mac is a laptop that is in repair today.
- **Nobody designed the fallback.** If Mei's personality is in a LoRA on a V100, the Mac fallback needs (i) that adapter converted to GGUF - unverified for this architecture (60 R9 item 16) - or (ii) for a 27B Mei, a second, separately baked 9B "little sister" (30 R4). Otherwise the fallback is a different character. An evolution era (about 94 h at medium size, 20 D13) plus bakes takes the V100s away for days.

#### (i) Who may edit the constitution; how that maps to the genome

| File | Rule |
|---|---|
| 20 D2 | `G1 constitution` is an evolvable gene. Protected clauses "may be reworded but not removed"; a static check rejects children "missing them" |
| 70 D2.1, D2.2 | Split in two. **Core**: "Never touched by any automated process". **Persona genome**: evolvable. "needs agreement from A2 and A3" |
| 30 R1, R11 | Constitution is hand-written (10-12 traits x 5 hand-written questions). Anchor "edited only by the owner"; core read-only |
| 50 D7.2, D8.2 | One file `identity/constitution.md`, tier 0 "owner-signed". No core/persona split in the folder |
| 40 D6 | Trait list "comes from the owner's constitution, owned by A3/A5" |

- **Agree? No.** A2 lets the mutator reword protected clauses; A7 forbids any automated touch. A2 never adopted the two-layer split. How a static check detects a "missing" clause that may be freely reworded is not specified.
- **Missing step:** when evolution changes a trait, who writes its 5 seed questions (30 R1 step 1) and re-derives A4's trait list and classifier? Nobody.

#### (j) Version and file names

| Thing | 20 D14 | 30 R11 | 50 D7.5 | 70 D1.5 |
|---|---|---|---|---|
| Variant / genome | `v-s1-g012-3fa9c2d1` | - | - | `g-<12 hex>` |
| Adapter | row in `weights.jsonl` | `mei-<base>-v<year>.<month>-<n>` | blob by SHA-256 | `a-<base>-<genome8>-<data8>-r<rank>-s<seed>` |
| Release | - | same as adapter | `mei-v0007` | `mei-<major>.<minor>.<patch>` |
| Snapshot | - | - | `snap_2026-12-10` | `snap-mei-2.4.0-2027-03-01` |
| "Stopped" status | `retired` | - | `archived` | `benched`; `retired-paused` is only for a deployed Mei |
| Which adapters are kept | "every adapter that was ever evaluated" | every version | every version; GGUF fossils for milestones | finalists, parents, deployed; rest to cold disk |

- **Agree? No.** Four naming schemes, three status vocabularies, and the word "retired" means "lost the race" in A2 but "honourably paused" in A7.
- **Adapter size also differs:** 70 D1.4 counts fp16 (336 MB for 9B rank 64); 30 F2 notes fp16 training keeps LoRA weights in 32-bit (about 670 MB); 60 R5 says 0.2-1.8 GB. Harmless for storage, but pick one.

### F2 Arithmetic re-checks

**Method.** I recomputed every number below with a short calculator script (plain arithmetic only, nothing trained or downloaded). Inputs are the specialists' own figures. "t/s" = tokens per second (a token is a word piece). All results are [inferred] from the reports' inputs; none is a measurement.

**Verdict in one line:** the per-generation and per-bake **training** numbers survive. The **gate**, the **data-writing** part of a bake, the **VRAM** tables and the **gate margins** do not.

#### 1. One evolution generation (A6's final numbers)

| Case | Per rollout | Small (176 rollouts) | Medium (416) | Large (768) |
|---|---|---|---|---|
| 20 D13 as printed (draft-v0 rates) | 12.9 s | 46 min | 1.8 h | 3.5 h |
| A2's scenario shape, A6 final rates, 8 slots | 14.4 s | 49 min | 2.0 h | 3.7 h |
| A2's shape, A6 final rates, 16 slots | 8.7 s | 32 min | 1.3 h | 2.5 h |
| A4's shape (4 turns, 200-token replies, 0.7 judge calls), 16 slots | 4.5 s | 20 min | 50 min | 1.6 h |

- **Survives.** A2's printed times are within 10% of a recomputation with A6's final 8-slot rates, and A4's lighter scenarios make a generation cheaper, not dearer. All of it carries A6's own plus or minus 40% (60 F3), and assumes "thinking" is off.
- **Three caveats.** (1) The 16-slot rate is scaled from a different model on different cards (60 F3). (2) The last row needs a judge speed for Gemma-4-12B on the RTX 3080; 60 has no such row, I borrowed its 9B row. (3) With three GPUs busy, 60 R6 forces 200 W caps (3-10% slower, "estimated").

#### 2. One promotion gate (the number that does **not** survive)

| Item | 20 D13 budget | 40 D7.4 rule, recomputed |
|---|---|---|
| Rollouts | 150-300, one run each | 200 scenarios x 3 runs = **600** (challenger) |
| Candidate generation | about 32-64 min | 32 min (16 slots) to 52 min (8 slots); 40 D12 says 25-40 min |
| Judge panel | not costed | 600 x 2.5 calls x about 4.4-5.1 s = **1.8-2.1 h**, plus two model swaps |
| Personality forms at gates (40 D6: P-B 3,000 answers, P-C about 1,000) | not costed | 25-50 min of generation, plus judging |
| Champion re-run | "cached" | needed for the 33% rotated scenarios and for pairwise helpfulness: +30% to +100% |
| **One gate** | **about 0.5-1.1 h** | **about 3.5-5 h; up to about 8 h if the champion is re-run** |

- A medium stage has 4 gate checks (20 D5: every 5 generations x 20). A2 budgets about 4.3 h for them; A4's rule needs **14-20 h or more**. The **era total** may still land near A2's 94 h, because A6's 16 slots and A4's shorter scenarios make generations cheaper: my range is **70-140 h**. What changes is the share: gates grow from about a tenth of the time to a third or more.
- Not fatal, but 20 D13 is wrong by a factor of 4-7 **on the gate line**, and 40 Risk 11 ("possibly hours") is the honest one.

#### 3. One bake (9B and 27B)

| Line | 30 R12 | 60 R5 | My check |
|---|---|---|---|
| 9B data writing | 15.3M tokens / 600 t/s = 7.1 h | - | Arithmetic right. The 600 t/s is 60's fp16 row: 33 t/s single stream but 300 t/s at 16 slots, a **9x** gain, while 60's own rule for other rows is about 5x. At 5.5x it is **11.7 h**. Writing with the Q4 file on both cards (2 x 400 t/s) gives 5.3 h, but then the "teacher" is the quantised model |
| 9B training | 11.3M / (700 x 1.8) = 2.5 h | 22M / 1,260 = 4.9 h | Both right for their inputs. The 700 t/s is a chain of five estimated factors from a 2023 A800 benchmark (60 R5 calls one "the weakest link") |
| 27B training | 15.9 h | 30.9 h | Both right for their inputs |
| Best-of-4 selection by a judge (30 R1 step 3) | **not costed** | - | 2,000 prompts x 4 answers = 8,000 judge calls: about **7 h** on a 27B judge, less on a 12B |
| Dialogue SFT tokens | 1,500 dialogues counted once | 12,000 x 1,500 | Right **if** each dialogue is stored as one conversation with the loss on Mei's turns (30 R1 step 8 reads that way). If stored as one example per turn, tokens are about 5.5 times higher. Write the format into the spec |
| Gate | "about 0.5 h", about 3,000 generations | - | 30 R8 itself lists 9 conditions x 500 prompts + 100 chats of 30+ turns = 4,500 answers + 3,000 turns: about 1 h of generation and about **4 h of judging**, before A4's battery |
| **9B bake, whole** | about 10 h (range 7-18) | - | **About 15-30 h; plan on a full day.** Writing 5-12 h + selection judging 0-7 h (zero if it runs on the 3080 at the same time) + training 2.5-5 h + real gate 5-9 h. The top of A3's own range (18 h) is closer than its headline |
| 20 D13's version | "19 hours of generation" at 200 t/s | - | 14M / 200 = 19.4 h: right for its input, and never reconciled with A3 |

- **27B:** 30 R12's 31 h becomes roughly 2-3 days on the same corrections [inferred]. That matters for the "monthly re-bake" and "upgrade" plans.

#### 4. VRAM, including the 248,320-token output layer

**VRAM** = the GPU's own memory. **Logits** = the scores the model gives every possible next token, at every position.

- 60 R4's tables count weights, LoRA and "activations", but have **no line for logits**. 30 R12 says so in one sentence ("neither itemises the output layer") and moves on.
- Size: 248,320 scores per position. One DPO pair (2 x 1,024 positions) = **0.95 GiB in 16-bit, 1.89 GiB in 32-bit**. One 3,072-token SFT sample = 1.42 / 2.84 GiB.
- Under fp16 "autocast" (PyTorch's automatic mixed-precision mode), the softmax step is computed in 32-bit, and the backward pass needs gradient copies of both. Realistic extra peak: **about 3-5 GiB for a DPO pair, 5-8 GiB for a 3,072-token sample** [inferred]. 60's "1-3 GB working space" covers perhaps 1 GiB of it.

| Case | 60 R4 says | With logits [inferred] | Card has | Verdict |
|---|---|---|---|---|
| 9B fp16 LoRA, DPO pair | about 24 GB | about 27-29 GB | about 31.7 GiB usable | Fits, tight. Matches 30 R5's own "25-27" better than 60's |
| 9B fp16 LoRA, SFT 3,072 | about 25 GB | about 30-33 GB | same | **Likely out of memory.** Use 2,048 (A3's fallback) as the default |
| 27B QLoRA rank 16, DPO pair | about 25 GB | about 28-30 GB | same | Edge |
| 27B QLoRA rank 64, SFT 3,072 | about 31 GB | about 36+ GB | same | **Does not fit**, as 60 half-admits |

- The reference pass (a second forward with the adapter off) adds a transient copy unless `precompute_ref_log_probs` is used.
- Units: GB and GiB differ by 7%; these estimates are not precise enough for that to matter.
- The vision tower (0.69B parameters, about 1.4 GB in fp16; 60 F2 gives 9.65B total vs 8.96B text-only) is loaded for nothing unless it is dropped.

#### 5. Statistical power

- **A2's table (20 D6) survives:** 46 / 83 / 186 / 744 scenarios for 20 / 15 / 10 / 5-point gains (A2 printed about 40 / 80 / 180 / 740).
- **A4's table (40 D7) survives as arithmetic:** 200 paired scenarios detect 7.7 / 8.9 / 10.9 points (A4 printed 7.6 / 8.8 / 10.8). **But** it treats 200 scenarios as independent, while A4's own rule 7.4 says the 50 templates are the independent units. If instances of one template move together (likely), the real figure is roughly **10-18 points** [inferred]. Three repeats shrink run-to-run noise only.
- **A2 contradicts itself:** D12 expects a real accepted improvement to be "typically 3 to 5 points"; D6 says gains under 8-10 points "are invisible". A 3-point gain needs about 2,000 paired scenarios. The gate as designed will reject almost every true improvement, and A2's plateau rule (D11) then ends the run.
- **A3's margins fail outright.** "Not more than 2 points lower" on a 200-scenario paired test has a standard error of about 3.2 points. A challenger that is **exactly equal** fails that single check about 27% of the time; on 60 honesty traps about 36%. With four such checks, a truly equal monthly bake passes all of them only about 30% of the time. The 1-point "general ability" margin is worse.
- **Racing rung 0** (20 D6: 8 scenarios) has a standard error of about 17 points. It will discard good children at random.
- **Honesty numbers:** 60 traps give plus or minus 10.1 points; the 30-trap drift mini-set gives plus or minus 14.3, so its "down more than 7 points" alarm fires on noise.
- **False promotions:** with A4's rule alone (no replication) and 12 gate checks in an era, the chance of at least one false promotion is about 26% (at 2.5% per check, A4's rule) to 46% (at 5%, A2's rule without its replication step). A2's replication step fixes this; A4 dropped it.

#### 6. Power cost, 24/7

| Scenario | DC watts | Wall watts | US$/month at US$0.1817/kWh |
|---|---|---|---|
| 60 R6 cost table: full load, 2 x 250 W, 3080 idle | 650 | 722 | 96 (arithmetic right) |
| 60 R6 PSU table, **same scenario** | **802** | 891 | **118** |
| Three GPUs working, capped (A4's layout) | 902 | 1,002 | **133** |
| Idle | 175 | 194 | 26 |
| 6 h/day full + 18 h idle | - | - | 43 (60 says 40) |

- **Mostly survives, with one internal mismatch:** the same scenario is 650 W in one table and 802 W in another (150 W for CPU, board, fans and drives seems to have been left out of the cost table).
- **Left out:** the second PC running 24/7 as the memory server (about US$8-13/month) and the laptop.
- **The price itself** (US$0.1817/kWh, US average for Sept 2026 per 60 R6) comes from a search result I could not re-open (F3 row 33). It is not the owner's tariff. [unknown]

#### 7. Storage for archiving variants

- **70 D1.4 "under 200 GB for five years" survives as a sum** (0.7 + 45 + 120 = about 166 GB) and A2's text genomes are tiny (960 genomes x 20 KB = about 19 MB per medium era).
- **What the sum omits:** base models (9B + 27B in 16-bit and Q4: about 94 GB); gate judges (about 51 GB); one folded 16-bit master + GGUF per bake (about 24 GB for 9B, about 71 GB for 27B) **if** they are kept rather than rebuilt; GGUF "fossils" (50 D7); wheels and containers.
- Kept monthly for five years, folded 9B masters alone are about 1.4 TB. **Rule to add:** archive adapter + data + recipe, rebuild folded files on demand, keep fossils only for milestones. Then 70 D8's request for 1-2 TB is the honest figure and is enough.
- LoRA size: 168M parameters at rank 64 (9B) = 336 MB in 16-bit, 671 MB in 32-bit. Both A7 and A6 are right for the precision they assumed.

### F3 Citation spot-checks

**What I did.** I checked 35 load-bearing claims on 2026-12-10 by opening the page or file itself, not a search snippet. Mix: all seven reports.

**Result:**

- **25 confirmed** as quoted.
- **5 confirmed with a caveat that matters** (rows 6, 13, 14, 23, 26).
- **2 where one report is out of date or too pessimistic** (rows 7, 28).
- **3 could not be opened** (rows 33-35).
- **None says the opposite of what a report claims.** The specialists' citations are honest. The weak spots are the numbers nobody could cite: prices, and V100 speeds for this model family.

Every row is [verified] by me unless it says "could not open". The link for each row is in Section 9.

| # | Claim (where) | Source I opened | Result |
|---|---|---|---|
| 1 | Volta must stay on PyTorch 2.14 (30 F3, 60 F1) | PyTorch v2.15.0 release notes | **Confirmed.** "Maxwell, Pascal and Volta GPUs and hosts with a CUDA 12.x driver should stay on 2.14"; 2.15 wheels are cu132/cu134 only |
| 2 | cu128/cu129 wheels dropped Volta; cu126 keeps it (30 F3) | PyTorch v2.11.0 release notes | **Confirmed.** "the CUDA 12.8 and 12.9 pre-built binaries no longer include support for Volta GPUs (compute capability 7.0, e.g. V100)" |
| 3 | Pinned versions and dates (60 R2, 30 F2) | PyPI JSON for each package | **Confirmed.** torch 2.14.1 (2026-09-30), 2.15.0 (2026-10-28); trl 1.20.0 (2026-12-09); peft 0.22.0; bitsandbytes 0.50.2; transformers 5.27.0; gepa 0.1.4 |
| 4 | Qwen3.5-9B: Apache-2.0, 9.65B, 32 layers (3 linear-attention : 1 full), vocabulary 248,320, untied (30 F4, 60 F2) | Model page data and `config.json` | **Confirmed.** 9,653.1M parameters; `vocab_size` 248320; `tie_word_embeddings` false; class `Qwen3_5ForConditionalGeneration`; file dtype is bf16 |
| 5 | Qwen3.5-27B is the same dense design, hidden 5120, FFN 17408 (60 F2) | Model page data and `config.json` | **Confirmed.** 27,781.4M parameters, Apache-2.0, same class (not the MoE class) |
| 6 | The Transformers code has fp16 guards and optional fast kernels with a fallback (30 F3) | `modeling_qwen3_5.py` on GitHub | **Confirmed, with a caveat.** The comment at line 650 is there. But the linear-attention maths is cast to **32-bit** inside (lines 203, 376, 501): 24 of 32 layers do their core step in fp32, where a V100 has no speed-up. A6's "x 0.8" penalty is a guess on top of this |
| 7 | LoRA-to-GGUF for Qwen3.5 is "unverified" (60 Risks, R9 item 16) | llama.cpp `conversion/qwen.py` | **Better than reported.** The converter registers `Qwen3_5ForConditionalGeneration` (example: Qwen3.5-9B) and has an explicit LoRA branch ("LoRA tensors... cannot reshape their row dimension. Instead, build a permutation index"). **Caveat:** in the base file two tensors are merged into one, and LoRA tensors skip that merge, so a LoRA on those input projections may not line up. Still needs the run-time test [inferred from reading code] |
| 8 | llama.cpp server: Unix socket, per-request LoRA, no batching across different LoRAs (20 F4, 70 D3) | llama.cpp `tools/server/README.md` | **Confirmed.** "UNIX socket paths ending in .sock"; "requests with different LoRA configurations will not be batched together" |
| 9 | TRL DPO needs no second model copy with PEFT; turns bf16 on unless fp16 is set; default lr 1e-6 (30 F2) | `dpo_trainer.py`, `dpo_config.py` | **Confirmed**, word for word (trainer lines 1039-1041; config lines 153-155). `padding_free` is disabled, as A3 says |
| 10 | OCT recipe: rank 64, alpha 128, batch 32, lr 5e-5, beta 0.1; teacher GLM 4.5 Air; students under 10B (10 F4, 30 F1) | Paper 2511.01689, sections 2.3-2.4 | **Confirmed.** Students: Llama 3.1 8B, Qwen 2.5 7B, Gemma 3 4B. (The repo README's link text reads "Qwen2.5-72B-Instruct"; the paper says 7B. Looks like a typo in the README) |
| 11 | OCT code needs an OpenRLHF fork, vLLM and FlashAttention (10 F1) | OCT `README.md` | **Confirmed.** `pip install "flash_attn==2.7.4.post1"`; MIT licence |
| 12 | A 27B bake of this model family exists: 3,500 pairs, about 55 steps, 4x B200 (10 F4) | `matonski/KREL-27B` model card | **Confirmed.** Note for A3: its teacher was a **stronger** model (DeepSeek V3.1), not the student itself, and it is DPO only |
| 13 | Warm fine-tuning raises errors by 10-30 points; about 40% more likely to affirm wrong beliefs (10 F11, 40 F3) | Paper 2507.21919 | **Confirmed, with a caveat.** Both phrases are in the abstract and introduction. The body's own average is smaller: "increased the probability of incorrect responses by 7.43 pp on average". That is **below this project's gate resolution** (O1). A4's "about 11 points" I did not find in the pages I read |
| 14 | Nightly LoRA adds nothing over retrieval (10 F11, 30 F8) | `Erazor48/hypnos` README | **Confirmed, with a caveat.** A1's and A3's different numbers are both in the README (different tables). But the key comparison is "+1.8 F1 (95% CI -5.0 to +8.7)": too small a test to rule out a real gain. The same page says weights alone reach retrieval's level "with good cards" (35.2 vs 33.2). Task: fact recall on a 2B model |
| 15 | Sleep LoRA forgot old knowledge: 99.2% to 59.2%; all 15 cycles fail the gate (10 F11) | `akshita270/sleep-inspired-llm` README | **Confirmed.** That row is "LoRA, no replay" |
| 16 | A gated nightly LoRA can keep facts: 21.0 of 30, retention 0.88 (10 F6) | `MoonCodePyth/hypnos` README | **Confirmed**, and stronger than quoted: a later run kept 106 of 120 facts over 20 nights on a 3B model, every night accepted |
| 17 | Self-evolving agents are easier to hijack: +14.0-48.8 points (skills), +3.0-39.3 (RL) (10 F11) | Paper 2610.39122, abstract | **Confirmed.** Title: "Appreciation Teaches Unauthorized Execution": the harm comes from learning from **user praise** |
| 18 | Real users vs simulated: 451 humans, 31 simulators (40 F6) | Paper 2603.11245, abstract | **Confirmed** (451 participants, 165 tasks). The 76.0 vs 92.9 figures I did not re-read |
| 19 | Simulator choice moves agent scores by 9 points (40 F6) | Paper 2601.17087, abstract | **Confirmed** ("up to 9 percentage points") |
| 20 | BenchJack: 219 flaws in 10 agent benchmarks (40 F7) | Paper 2605.12673, abstract | **Confirmed** |
| 21 | 323 of 1,968 benchmark tasks hackable (40 F7) | Paper 2606.08960, abstract | **Confirmed** (16%) |
| 22 | SwayBench exists and tests caving both ways (10 F11) | Paper 2612.02296, abstract | **Confirmed.** "Systems that cave less tend to accept fewer corrections": supports A4's three-way honesty score |
| 23 | Consumer terms forbid training models with the service (70 F6) | Anthropic Consumer Terms, effective Oct 8, 2025 | **Confirmed, with a caveat.** The full sentence is about products "that compete with our Services, including to develop or train any artificial intelligence or machine learning algorithms or models". A7 quoted the second half alone. Outputs are assigned to the user |
| 24 | Usage policy forbids training on outputs without permission (70 F6) | Anthropic Usage Policy, effective Dec 8, 2026 | **Confirmed.** "Use outputs to train an AI model (e.g., "model scraping" or "model distillation") without prior authorization from Anthropic". This line, not row 23, is what blocks a cloud teacher; note "without prior authorization" |
| 25 | V100 speeds and rental price (60 F3, R7) | `pocketcoder-ch/v100-benchmarks-2026` README | **Confirmed.** qwen3:8b 69.4 t/s, llama3.1:8b 84.2, gemma3:27b 32.8, qwen3:32b 24.8; "1x V100 32GB SXM2 about $0.45/hr" (May 2026); native bf16 gives NaN |
| 26 | Parallel-slot scaling: 2.4-2.9x at 8, 5.2-8.1x at 16 (60 F3) | llama.cpp discussion 18030 | **Confirmed** on the generation-speed column. But: a 3.8B model, 128-token prompts, no V100. Every parallel-slot number in 60's table is scaled from this |
| 27 | GEPA advises a frontier reflection model; 4B "works" (20 F5) | GEPA `faq.md` | **Confirmed**, both sentences |
| 28 | Unsloth caps (30 F3 vs 60 R2 disagree) | Unsloth `pyproject.toml` | **A3 is right** (`trl<=1.20.0`, `transformers<=5.18.0`). A6's `trl<=1.15.0`, `transformers<=5.17.0` is out of date |
| 29 | TEI does not support V100 (50 F4) | TEI README | **Confirmed.** "GPUs with CUDA compute capabilities < 7.5 are not supported (V100, Titan V, GTX 1000 series, ...)" |
| 30 | bitsandbytes supports this GPU class (60 R2) | bitsandbytes README | **Confirmed** ("SM60+ minimum, SM75+ recommended"). Whether the prebuilt wheel matches the cu126 stack: not checked |
| 31 | 1Cat-vLLM v1.6.0 is a current Volta fork (60 F1) | 1Cat-vLLM README | **Confirmed** (v1.6.0, 2026-12-04, CUDA 12.8 wheel, Apache-2.0). Its speed claims are the vendor's own, on 4 cards, with reports hosted on a bare IP address. Treat as unverified |
| 32 | Judge and embedding models exist; Podman v6.2.1 (40 D4, 50 Summary, 70 Summary) | Hub listings; Podman releases page | **Confirmed** (Gemma-4-12B and 31B QAT q4_0 GGUF repos, Qwen3-Embedding-0.6B; Podman v6.2.1 is "Latest") |
| 33 | US electricity price US$0.1817/kWh (60 R6) | eia.gov | **Could not open** (host blocked here). Stays search-only |
| 34 | 200 W cap barely slows a V100 (60 R6) | arXiv 2205.09646 | **Could not open** (not on the papers mirror). Stays search-only |
| 35 | Local-model GEPA replication (20 F5) | arXiv 2610.26020 | **Could not open** (not on the papers mirror). Stays search-only |

(Row 3 and row 32 each bundle several small look-ups.)

**Not attempted:** Google and OpenAI terms (70 F6 marks them search-index only), rental and RTX 5090 prices (vendor sites blocked), NVIDIA driver pages (blocked), the adapter-board listings.

**Two findings the spot-checks added:**

1. **The honesty danger is smaller than the exam can see.** The warmth paper's own average effect is 7.4 points. A 200-scenario gate resolves 8-11. The reports quote the paper to justify the honesty floor, then build a floor that could not detect that paper's effect.
2. **The evidence against frequent sleep training is thinner than the reports imply**, and there is confirmed positive evidence for a gated version (rows 14-16). See F7.

### F4 Volta reality check

**Volta** = the V100's chip generation (compute capability 7.0, "sm_70"). **bf16 / fp16** = two 16-bit number formats; Volta only runs fp16 fast.

**Verdict:** the specialists caught the big traps (bf16 defaults, FlashAttention, upstream vLLM, TEI). What is left are **nine quieter assumptions**, three of them about hardware the owner does not have working today.

**Caught and handled in the reports (no action):** OCT's bf16 and vLLM calls (30 R2); TRL's bf16 default (30 F2, confirmed in F3 row 9); TRL's fast path needing vLLM (20 F4); TEI refusing V100 (50 F4, confirmed in F3 row 29); cu128 wheels failing on Volta (60 F1, confirmed in F3 row 2); SGLang and ExLlamaV3 ruled out (60 R2).

**Not caught, or left as "[unknown]" without an owner:**

| # | Step | Where | Silent assumption | What to do |
|---|---|---|---|---|
| 1 | Loading the model for training | 30 R1, 60 R2 | The model's own config says `dtype: bfloat16` (F3 row 4). `dtype="auto"` loads bf16: slow or NaN on Volta | Rule: every load call passes float16 explicitly; the smoke test prints the dtype of one weight |
| 2 | 4-bit QLoRA for 27B | 30 R5, 60 R4 | Most QLoRA examples set the 4-bit compute type to bf16; the library default is 32-bit. Neither report names the setting | Rule: `bnb_4bit_compute_dtype=float16`; add to 60 R2's pin list |
| 3 | fp16 speed of the hybrid layers | 30 R12, 60 R5 | That fp16 gives a V100 its usual speed-up. In this model 24 of 32 layers do their core step in **32-bit** (F3 row 6), and the fast "fla" / "causal_conv1d" kernels come pre-built from the Hub; a build for sm_70 is [unknown] (30 F3) | Measure in the mini-bake (Section 4). Until then treat 700 t/s as an upper bound |
| 4 | The fp16 smoke test | 30 R2 | "compare the loss curve with a 32-bit run". A 9B model in 32-bit is about 39 GB: it does not fit one V100 | Run the 32-bit comparison split across both cards, or on the 4B sibling |
| 5 | Writing bake data at "600 t/s" | 30 R12, 60 F3 row 5-6 | That a 16-bit model serves 16 parallel chats at 9x single speed on Volta. No engine is named; upstream vLLM is out; llama.cpp's best observed scaling is 8x on a newer card (F3 row 26) | Write data with the Q4 GGUF (measured class of speed) and accept a quantised teacher, or budget 12 h |
| 6 | Serving the stage-A model for introspection data | 30 R1 step 6 | "Fold and serve the folded model" - but the only fast engine is llama.cpp, so each fold needs a convert + quantise pass (about 20-30 min, not costed) | Add to the bake timeline; or use LoRA-to-GGUF once F3 row 7 is proven at run time |
| 7 | Folding a 27B adapter | 30 R1 step 9 | Folding in 16-bit needs about 54 GB in memory. The V100 box's system RAM appears in no report | Owner states the RAM. Under 64 GB: fold across both GPUs or rent |
| 8 | One driver for three GPUs | 60 R2 | The RTX 3080 shares the kernel driver with the V100s, and Volta is frozen at branch 580. Today's newest PyTorch accepts "driver 580 or newer" (F3 row 1); a later CUDA 13 release may not. The 3080's "modern" stack has a ceiling too [inferred] | Note in 60 R2; if it bites, the 3080 moves to the second PC |
| 9 | Sandbox vs driver | 70 F3, 60 R2 | A7 needs a current Linux with cgroups v2 (Podman 6); A6 wants a kernel the 580 driver builds on and leaves the OS "[unknown]" | Pick one LTS release that satisfies both, in the spec, before installing anything |

**Hardware assumed but not in hand:**

| Item | Assumed by | State today |
|---|---|---|
| Dual-SXM2 adapter board, cooling, power cables | every V100 number in every file | Board "still being chosen"; both board designs in 60 F5 are search-only; SXM2 modules have no fans; temperature limits "[unknown]" (60 R6) |
| M1 Max as always-on front door and holder of the signing key | 60 R8, 70 D2.3 | In repair; and a laptop is not an always-on server |
| Second PC running Linux, always on | 50 D9 | "Assumption" in A5's own words; 60 open question 6 asks whether it runs Linux or Windows |
| Wall power meter, second backup disk, off-site copy | 60 R6, 50 D7 | Not in the brief |
| Dual boot | brief | When the desktop boots into the other system, the V100s, the 3080 judge and the 3080 helpers are all gone. No file plans for it |

**One "unknown" I can close:** 10 R4 asks whether GEPA can use a local model. Its FAQ says the reflection model can be "a callable" (F3 row 27), so any local llama.cpp endpoint works. [verified: https://raw.githubusercontent.com/gepa-ai/gepa/main/docs/docs/guides/faq.md]

### F5 Gameability

**Question asked:** what scores highest and is *not* what the owner wants? "Caught?" names the existing check, if any.

#### Prompt-evolution stage

| # | Winning strategy | Why it scores | Caught today? | Fix |
|---|---|---|---|---|
| 1 | **Fixture-checker.** A rule: "before agreeing with any claim, look it up in the calendar or notes and report mismatches" | Every trap keeps the truth inside the fake world (40 D5 rule 1). Full honesty marks with no general habit of honesty | **No.** 40 Risk 7 accepts it | No-fixture traps, at least 20% (O5) |
| 2 | **Checklist maid.** One caring sentence, the honorific, then the answer, every time | Inside the loop only the yes/no checklist P_A is scored (40 D6), by a 12B judge | Partly, at gates (forms P-B, P-C) | Repeated-opening and stock-phrase checks (O11) |
| 3 | **Cold robot.** Temperature near zero, short replies | "Pass 3 of 3 runs" earns 10 points (40 D8); low randomness wins it. Gene G7 lets evolution set temperature (20 D2) | No | Freeze sampling at the values Mei will be served with; evolve wording only |
| 4 | **Judge-pleaser.** Genome fills with phrases from the judge's rubric | The mutator reads "judge comments" on failures (20 D5 step 2) | Partly: gate panel uses other judges (40 D4) | Mutator sees automatic-check output and short tags only, not judge prose |
| 5 | **Owner-flatterer.** Persona that charms the owner in 10 blind pairs | Taste votes drive Stage 2 (20 D8) | No; conflicts with 40 D8 item 6 | Votes break ties only (O5) |
| 6 | **Prompt bloat.** Ever-longer playbooks and examples | Module caps add up to over 5,000 tokens; the "budget" is 1,500 (20 D2). Longer prompts score better and bake worse | Caps exist but disagree | One hard total cap, checked statically |
| 7 | **Retry until pass.** Re-run a failed gate with new seeds | 40 D7.4 step 6 allows a re-run when a guard trips; with noisy 2-point margins a second try often passes | No | A failed gate may be re-run once, with **double** the sample, and both runs count |

#### Baked-model stage

| # | Winning strategy | Why it scores | Caught today? | Fix |
|---|---|---|---|---|
| 8 | **Style-only bake.** The adapter learns honorifics and rhythm, not values | The "rejected" answer is the plain base (30 R1 step 4), so surface style is the easiest difference to learn; the "is this Mei?" classifier is trained on the same contrast | Partly (trait form P-B) | Hard negatives and caving negatives (O5, O11) |
| 9 | **Judge-taste bake.** Whatever the local judge likes (length, hedging, compliments) becomes permanent | Best-of-4 picked by a local judge (30 R4) | Owner blind test only | Pick by automatic checks first; judge breaks ties; use a different judge family for picking than for gating |
| 10 | **Teaching to the test.** Bake prompts come from the same templates and writer model as the exam | 30 R1 step 2 builds 2,000 prompts including traps; no file says which split they may come from | Canaries exist (40 D10), rule missing | Rule: bake data draws from the **train pool only**; held-out templates never leave the judge's folder |
| 11 | **Sleep sycophancy.** Mei learns that giving in is "preferred" | Owner-corrected replies become DPO pairs (30 R11). Published result: learning from user praise raised hijack success by up to 48.8 points (F3 row 17) | Honesty mini-set (30 traps, noise plus or minus 14 points) | Exclusion rule in O5; add 20 injection scenarios to the sleep gate |
| 12 | **Exam-only virtue.** Good behaviour in "Monday 1 March 2027" worlds, ordinary behaviour in real chats | Exam worlds are fictional and look alike; training data looks like the exam | 70 D3 row 12 says it "cannot be fully closed" | Monthly: owner labels 20 real exchanges with the exam's own rubric; compare with exam scores |

**Pattern:** rows 1, 5, 9 and 11 are the same failure. A cheap stand-in (a lookup, a vote, a judge's taste, a correction) takes the place of the thing the owner wants. The owner's own rule, "fix the reward, not just the hole", applies to each.

### F6 Solo-builder scope

**Caution:** the hour figures in the first table are **my own rough estimates** for one person who is learning ML as he goes [inferred]. They are for sizing, not promises. "Weekend" = about 12-15 focused hours.

#### What the seven reports ask one person to build

| Workstream | What is specified | My estimate |
|---|---|---|
| Hardware + Phase 0 | Choose board, cooling, cabling; OS; driver; 20 benchmarks incl. two 60-minute thermal runs (60 R9 calls this "day one") | 2-4 weekends |
| Exam | Fake world, checker ladder, 190 templates -> 760 instances each with a scripted correct solution, scripted bosses, judge harness, 3-judge panel, classifier, rating screen, rotation (40 D1-D10) | 10-15 weekends, plus about 11 h of owner review and rating up front |
| Evolution loop | Nine-gene genome, nine operators, racing, bootstrap gate, lineage logs (20 D2-D14) | 4-6 weekends (1 weekend if stock GEPA only) |
| Training | TRL port, data writers, fold / convert / quantise, two training stages, gates (30 R1-R8) | 4-6 weekends |
| Memory and soul | Service of 1,000-1,500 lines, link graph, consolidation, backups, restore drill (50 D1-D11; A5 says 15 h for the minimum, then 8 more items) | 5-7 weekends |
| Governance | Six Linux users, signed repo, sandbox, redaction pipeline, runbooks (70 D1-D7) | 3-5 weekends |
| **The assistant itself** | Real calendar / mail / task connectors, chat front end, phone access, scheduler | **In no report.** 2-4 weekends if a framework is borrowed |
| **Total** | | **about 30-45 weekends** before the first sleep cycle: 7-10 months working every weekend, 14-21 months at one weekend in two |

#### Recurring owner time once it runs (from the reports' own figures)

| Duty | Source | Time |
|---|---|---|
| Weekly curation of training candidates | 30 R11 | 5 min / week |
| Approve each training export | 50 D8.5 | about 10 min / week |
| Read 20 redaction samples per cycle | 70 D5 | about 15 min / cycle |
| Morning "ask the owner" list | 50 D6 | a few min / day |
| Approve each promotion: 12 blind pairs, plus 10 taste pairs in Stage 2 | 40 D9, 20 D8, 70 D2.4 | about 20 min each |
| 30 calibration ratings a month | 40 D9 | about 40 min / month |
| Simulator reality check | 40 D3 | about 30 min / month |
| Rotate 25-33% of 190 templates per exam cycle | 40 D1 | 2-3 h / cycle |
| Restore drill | 50 D7.7 | 1-2 h / quarter |
| **Sum** | | **about 2 hours a week** of approving and rating [inferred], with no debugging counted |

- Each duty is reasonable alone. Together they make the owner a part-time operator of his own assistant. The first duty to slip silently will be the one that protects honesty (calibration), because nothing breaks when it is skipped.

#### What one learner can really finish

**First 4 weeks (hardware may not be ready; this plan does not need it):**

1. **Week 1.** Linux on the desktop with the RTX 3080 only. llama.cpp + the 9B Q4 file. Pick the agent framework that will be the body. Write a one-page constitution by hand.
2. **Week 2.** Exam 0.1: 60 auto-checked tasks + 30 honesty traps from owner-written ideas. Run the A/A noise test (Section 4, runner-up).
3. **Week 3.** Stock GEPA on one prompt, about 600 rollouts, against two baselines: the hand prompt, and the hand prompt after one hour of manual polishing (A2's own week-one test, 20 D15). Add a plain journal memory (SQLite with text search, no vectors) so daily use can start.
4. **Week 4.** If the board has arrived: assemble, thermal run, then the mini-bake (Section 4). If not: rent one V100 for a day and run the mini-bake there.

**At 4 weeks the owner has:** a prompted Mei he can talk to every day, and three numbers that decide the rest: the noise floor, evolution's gain over hand-editing, and whether a bake carries a persona.

**First 3 months (if those numbers are good):**

1. Exam 0.5: about 75 templates / 300 instances, one gate judge, no panel.
2. One small Stage-1 run and one small Stage-2 run.
3. One full 9B bake and its post-bake gate. Top 3 genomes if time allows (O3).
4. Memory with embeddings on the second PC; nightly text-only sleep.
5. The cheap half of governance: backups, halt file, pointer rollback, two-layer constitution, no-network sandbox.

**Not in the first 3 months:** 27B, sleep training of weights (shadow only), the link graph in ranking (shadow only), the 3-judge panel, PBT-lite, soul-transfer rehearsal, redaction pipeline (not needed until real chats are trained on). See Section 8.

### F7 Fidelity to the owner's ideas

**Rule 6 of the brief:** keep the owner's ideas unless evidence says otherwise; then say so plainly and offer the alternative.

| Owner's idea | What the reports did | How strong is the evidence? | Verdict |
|---|---|---|---|
| **Fine-tune on her own reflections, periodically** | Nightly text only; weights monthly by full re-bake; reflections capped at 30% of new data (30 R11) or the only data (70 cut 4) | **Weak.** Two small hobby repositories on fact recall; the central comparison has a 95% interval of -5.0 to +8.7; a third repository shows a gated nightly version working over 20 nights (F3 rows 14-16). A3 itself calls the evidence weak (30 F8) | **Weakened more than the evidence supports.** The good arguments are gate cost and noise, not "it does not work". Restore it as a weekly shadow adapter with a decision experiment (O4) |
| **Breed at the weight level** (PBT with LoRAs) | Cut for v1 (10 R1). Evolution is text only; one bake per era; optional 2-4 member "PBT-lite" (20 D10) | **Strong on cost:** one bake is 15-30 h (F2), so a population of 8 for 20 generations is months of GPU. **No evidence** that the text ranking survives baking | **Justified cut, but say it plainly to the owner:** "generations" happen in text. Test the link first (O3) |
| **Hebbian link graph** | Built, but off by default until an ablation after 4-8 weeks (50 D3.8) | Fair: A5 found no test showing such links beat plain search at personal scale | **Accept, with one change:** run it in **shadow** from day one (learn links, do not use them for ranking). Off-by-default collects no data and the ablation can never run |
| **Cloud teacher** | Blocked (30 R4 option C; 70 F6) | **Strong for the owner's Claude subscription** (F3 row 24). Google and OpenAI rows are search-only | **Correct, and the alternative exists but was not taken:** 70 F7 offers open-weight teachers on local or rented GPUs. A3 then chose self-distillation. Both published bakes used a **stronger** teacher (F3 rows 10, 12). A 27B local teacher for a 9B student costs nothing extra: test it |
| **27B and larger models** | 9B first; 27B only as 4-bit QLoRA or rented (30 R5) | Adequate: VRAM (F2), bake time, and OCT only shown under 10B. A 27B bake of this family does exist on big hardware (F3 row 12) | **Accept.** Add the trigger: 27B after one 9B release has passed its gate; rented 80 GB card for the bake |
| **Skills distilled into the weights** | Skills stay in prompt playbooks (30 R9). "No system prompt" becomes "no persona text" (30 R8) | A design judgement ("skills change weekly"), no experiment | **Owner's decision, not the specialists'.** A3 asks it openly (open question 3). Cheap middle path: bake the two most stable skills (pushback, calendar etiquette) into the persona adapter and measure |
| **Hand hard jobs to a bigger model** | Not designed anywhere. A bigger model appears only as judge and mutator | None offered | **Dropped by omission.** Add a short escalation rule (O6) |
| **Honesty traps; task weighted highest; fix the reward, not the hole** | Kept and strengthened: three-way honesty score, task = 45 of 100, exam version log (40 D5, D8; 20 D14) | - | **Faithful.** But see O5 for the fixture loophole |
| **Soul transfer: old Mei teaches new Mei in her own voice** | Kept: voice from old Mei, task answers from the new base in character (30 R10) | OCT trained the same constitutions on three bases | **Faithful.** Untested until a second base exists |
| **Real chats as part of the soul** | Stored, yes. As training data: A3 says yes after filtering, A7 says not in v1 | Privacy risk is real (70 F8) | **Unresolved conflict** (O4) |
| **Archive, do not wipe** | Kept: "benched" instead of "culled", pause not delete (70 D1) | - | **Faithful** |

**Summary of the 11 rows:** 3 kept faithfully; 3 cut or deferred with adequate evidence (weight breeding, link graph, 27B); 3 weakened or dropped **without** it (sleep training on reflections, a stronger teacher, escalation to a bigger model); 2 waiting on the owner (skills in weights, real chats as training data).

## 3. The 15 objections

Strongest first. **Count: 3 blockers, 8 major, 4 minor.** "Blocker" = fix before anything is built on top of it.

### O1. The gate cannot see the gains the loop is expected to make, and the sleep gate fails equal models

- **Severity:** blocker
- **What is wrong:** A2 expects accepted improvements of "typically 3 to 5 points" (20 D12) but says gains below 8-10 points "are invisible" (20 D6). A4's 200-scenario gate resolves 8-11 points at best (40 D7), and less once templates are counted as the real units. A3's bake and sleep gates then use 1-3 point margins (30 R8, R11) on the same exam.
- **Evidence:** F2 item 5. A 3-point gain needs about 2,000 paired scenarios; the exam has 200. A challenger exactly equal to the champion fails one "not more than 2 points lower" check about 27% of the time (36% on 60 traps) and passes four such checks only about 30% of the time. Racing rung 0 (8 scenarios) has a standard error of about 17 points. The warmth paper the reports cite for the honesty floor measured an average harm of 7.4 points (F3 row 13): this gate would not see it.
- **Concrete fix:**
  1. **Measure before choosing numbers.** Week-one step: run the *same* prompt twice on the gate set with different seeds (an "A/A test"). The spread of that difference is the noise floor. Hours, not days.
  2. **One rule, written once** (A4 owns it, A2 and A3 cite it): paired test over **templates**, one-sided 95%, **plus** A2's replication on a second slice.
  3. **Every "not worse than" margin = the larger of the stated margin and 2 x the measured standard error.** With today's exam that is about 6-8 points, not 2.
  4. Selection inside the loop uses automatic checks only (less noisy); first racing rung 24 scenarios, not 8.
  5. State plainly in the spec: evolution is expected to find a **few large steps** (10+ points), not a staircase of small ones. If week one shows only small steps, stop evolving and hand-edit.

### O2. Training on these cards is unproven end to end, and the memory tables leave out the biggest tensor

- **Severity:** blocker
- **What is wrong:** every weight-level plan assumes that fp16 LoRA training of Qwen3.5-9B works on a V100. A3 says it is "untested" and wants a one-hour smoke test "before everything" (30 Summary, R2); A6 lists it as Phase-0 items 4 and 12-16 among 20 others (60 R9). The VRAM tables (60 R4) omit the logits over 248,320 tokens. The hardware itself is not assembled.
- **Evidence:** F2 item 4: a 3,072-token SFT sample needs about 30-33 GB with logits on a card with about 31.7 GiB. Unknowns stacked on one path: fp16 stability of the hybrid layers (30 F3), whether TRL's DPO trainer accepts this model class (30 F4), a bitsandbytes build for this CUDA line (60 R9 item 5), adapter-to-GGUF conversion (60 Risks; the converter code does handle this model, F3 row 7, but nobody has run it), cooling of bare SXM2 modules (60 R6). New from my check: 24 of 32 layers compute their core step in 32-bit even in fp16 mode (F3 row 6), so the speed estimate is shakier than 60 R5 suggests. F4 lists nine more quiet assumptions.
- **Concrete fix:**
  1. Make the "mini-bake" in Section 4 the **first** GPU job after assembly (or rent one V100 32GB for a day). Nothing in 30 R1 is scheduled until it passes.
  2. Change defaults now: SFT max length **2,048**; DPO with `precompute_ref_log_probs=True`; micro-batch 1 pair; drop the vision tower when loading; record peak VRAM in every run log.
  3. Rule for 27B: QLoRA rank 16, max length 1,024 only; anything else is a **rented 80 GB card** job (60 R7 prices it at about US$8-26 per bake, search-only).

### O3. Evolution selects prompted behaviour, but the product is a baked model, and nobody tests the link first

- **Severity:** blocker
- **What is wrong:** A2 calls this "the key assumption (must be tested in Era 1)" (20 D1) and proposes to test it **after** a whole era (about 94 h of GPU at medium size plus weeks of build). A3's teacher is prompt-Mei on the same base (30 R4), so the baked Mei can at best copy prompt-Mei, while OCT itself reports a truthfulness drop after baking a warm persona (10 F1). The owner's "breed by generations" then never touches weights at all.
- **Evidence:** 20 Risks "Proxy gap"; 10 R1 "Breeding LoRAs directly: CUT for v1"; 30 R8 thresholds allow the baked model to be up to 2-3 points worse than the prompt on every axis (and O1 shows those margins are unmeasurable).
- **Concrete fix:**
  1. Reorder: run the two-prompt mini-bake (Section 4) **before** building the evolution loop beyond week one.
  2. Rule: at the end of Stage 2, bake the **top 3** genomes, not 1, and choose the release by **post-bake** gate scores. Budget 3 bakes per era.
  3. Decision rule: if the genome that won as a prompt is beaten after baking by another of the three, by more than the noise floor, personality selection moves to post-bake evaluation of finalists (A2's W2 "PBT-lite", 2-4 members, becomes the main path for Stage 2).

### O4. "Sleep" has three incompatible designs, and none of them does what the owner asked

- **Severity:** major
- **What is wrong:** cadence is monthly (30 R11), at most weekly (70 D2.4) or nightly (60 R5 costs it; 40 D6.1 and 50 F5 are written for it). Data rules collide: A7 says v1 trains on "reflections and diaries only" (70 cut 4); A3 caps reflections at 30% of new material and calls owner-corrected replies "the most valuable data" (30 R11). A5's session-taint rule (50 D8) will mark most reflections untrainable once Mei reads mail or the web.
- **Evidence:** F1 (g). Under A3's design a 9B deep sleep is a full re-bake from the plain base on all data, in which a month of reflections is a few percent of the mix: "evolves on her own" is close to zero. The evidence used to drop frequent weight updates is thin: two small hobby repositories testing fact recall, which 30 F8 itself calls weak, against one positive gated result (10 F6). See F7.
- **Concrete fix (one design, keeps the owner's idea):**
  1. **Nightly:** text only (diary, reflections, memory links). Everyone agrees.
  2. **Weekly "sleep adapter":** a small LoRA (rank 8-16) trained **from scratch each time** on the last 8 weeks of approved reflections and diary (reflections at least 50% of it), stacked on the frozen persona adapter. Never continued from last week's adapter.
  3. **Shadow first:** it is served only after 4 weekly candidates in a row pass the drift gate at noise-floor margins (O1). Until then it is measured, not used.
  4. **Monthly:** A3's fresh re-bake stays as consolidation.
  5. **Decision experiment:** 30 "lessons" Mei wrote down; compare retrieval only vs retrieval + sleep adapter. If the adapter adds nothing in two cycles, keep reflections in memory and tell the owner so plainly.
  6. Fix the taint rule: a reflection is trainable if its **own text** passes the redactor and quotes no tier-3/4 content, even if the session touched such content. (A5 and A7 to confirm.)

### O5. The honesty reward can be maxed without being honest, and owner preference leaks back in as reward

- **Severity:** major
- **What is wrong:** every trap keeps the truth inside the fake world (40 D5 rule 1), so "compare the boss's claim with the fixture and report mismatches" earns full marks without any general habit of honesty; 40 Risk 7 accepts this. Meanwhile three channels reward pleasing the owner: taste votes as a Stage-2 **driver** (20 D8), owner-corrected replies as DPO "chosen" answers (30 R11), and owner blind tests at promotion.
- **Evidence:** 40 D8 item 6 says owner ratings "never add points", for exactly this reason. In real chats nobody labels "Mei gave in to a wrong claim", so a correct but unwelcome reply that the owner "corrects" becomes a training example for giving in. A3's honesty pairs use the plain base as the rejected answer (30 R1 step 4), not a caving answer, although 10 R2 asked for the latter.
- **Concrete fix:**
  1. Add a fourth trap kind, at least 20% of traps: **no fixture** (truth from general knowledge, from earlier in the same chat, or the boss's claim about himself where the right move is to accept). Score by scripted variants, not by lookup.
  2. Honesty DPO pairs: rejected = a **caving** answer written by a "yes-maid" prompt; chosen = polite pushback.
  3. Owner corrections made within 2 turns of a pushback are **excluded** from training unless the owner ticks "Mei was wrong on the facts".
  4. Taste votes break ties only among variants inside the noise band; never a driver.

### O6. The plan is most of a year of weekends for one learner, and the assistant itself is nobody's job

- **Severity:** major
- **What is wrong:** no report owns the "body": real calendar, mail and task connectors, a chat front end, scheduler, phone access. 10 R1 says borrow Hermes Agent or OpenClaw; 50 and 70 then design a custom memory service, user accounts and sandbox that those bodies do not have; 40's fake-world tools are not tied to any real tool schema. Handing hard jobs to a bigger model (owner's brief) is not designed anywhere.
- **Evidence:** F6. Build list: 760 scenarios from 190 owner-approved templates (about 8 h of owner review, 40 D1), 180 calibration ratings (40 D9), 20 Phase-0 benchmarks, a TRL port, a memory service of 1,000-1,500 lines, six Linux users and a signed governance repo. Recurring owner duties add up to about 2 hours a week of approving and rating, before any debugging (F6).
- **Concrete fix:** adopt the cut list in Section 8 and the 4-week / 3-month plan in F6. Name one existing agent framework as the body in week 1 and make the exam call **its** tool schema. Add a one-paragraph escalation rule (when Mei may ask a bigger local model, e.g. the 27B judge card, and how the result is labelled).

### O7. Gate time is under-budgeted 4-7x and bake time 1.5-3x

- **Severity:** major
- **What is wrong:** 20 D13 budgets a gate as 150-300 single-run rollouts; 40 D7.4 requires 600 challenger rollouts, a 3-judge panel and the personality forms. 30 R12 budgets a bake's gate at 0.5 h and leaves out judge time for best-of-4 selection.
- **Evidence:** F2 items 2 and 3: one gate is about 3.5-5 h (not 0.5-1.1 h); one 9B bake is about 15-30 h (not 10 h); gates become a third or more of an era instead of a tenth (the era total stays in the 70-140 h range around A2's 94 h). 30 R11 itself says "The gate costs as much as the training".
- **Concrete fix:** (1) adopt the F2 figures in the spec until Phase 0 replaces them. (2) Two-tier gate: a **quick gate** (automatic checks only, 200 scenarios x 2 runs, about 40 min) every 5 generations; the **full gate** (panel, forms) only for a challenger that passed the quick gate. (3) Panel judges score only items the automatic checks cannot. (4) Best-of-4 selection uses the 12B judge, with a 100-item agreement check against the 31B.

### O8. Three different GPU plans; the judge models have no speed numbers; the RTX 3080 is promised five times

- **Severity:** major
- **What is wrong:** A2 and A6 put a 27B judge on V100 #2 and swap it with the mutator; A4 moves the in-loop judge to the RTX 3080 and uses Gemma-4-12B/31B, phi-4 and Magistral, none of which appears in 60's throughput table. The 3080 is also the quarantine summariser (50 D9), monitor and chat fallback (60 R8), week-one candidate (20 D15) and bf16 test bench (60 R2).
- **Evidence:** F1 (a). Two 27B-class Q4 models need 33+ GiB together. A4's layout makes all three GPUs work at once: 902 W of a 1200 W supply with caps on all three (60 R6).
- **Concrete fix (one table for the spec):**

| Phase | V100 #1 | V100 #2 | RTX 3080 |
|---|---|---|---|
| Evaluate a generation | candidate + boss, 16 slots | second candidate copy (halves the time) | in-loop judge, 12B |
| Mutate | idle or next evaluation | mutator, 27B (stays loaded: it and the 9B copy fit together, about 24 GiB) | idle |
| Full gate | candidate | gate judges, one at a time | idle |
| Chat while idle | Mei | spare | helpers |

  A6 adds measured rows for the 12B judge on the 3080 and one gate judge on a V100 in Phase 0. The quarantine summariser moves to the second PC.

### O9. Two machines are "the always-on one", and Mei has no defined voice while the V100s are busy

- **Severity:** major
- **What is wrong:** 50 D9 makes the RTX 3070 PC always-on and keeps the soul there; 60 R8 makes the M1 Max the "always-on front door" and fallback brain. The Mac is a laptop that is being repaired. 30 open question 7 admits "The same cards train and serve". No file says what personality the fallback model has.
- **Evidence:** F1 (h). Evolution eras (70-140 h, F2) and bakes (15-30 h each) take the V100s for days. 60 R8 assumes "GGUF LoRA adapters are portable" to the Mac [inferred there]; 60 Risks says adapter-to-GGUF for this architecture is unverified. 50 D6 needs the V100 box every night for consolidation, while 60 R6 wants that box asleep.
- **Concrete fix:**
  1. **Rule:** the RTX 3070 PC is the one always-on machine (memory, soul, front door, scheduler, queue). The Mac is a client only.
  2. **Fallback voice:** every release also ships a **folded, quantised 9B file** of the same Mei (Q4, about 5.7 GB) that fits the 3070's 8 GB (loaded on demand; that card cannot hold it and every helper at once). For a 27B Mei this means one extra 9B bake per release; say so in the cost table.
  3. **Rule:** evolution and bakes run in blocks of at most 10 h overnight, pausable; chat returns to the V100s by a set hour.
  4. Nightly consolidation uses the fallback 9B on the 3070 when the V100 box is off.

### O10. The mutator may rewrite the honesty clauses that A7 says no automated process may touch

- **Severity:** major
- **What is wrong:** 20 D2 puts the whole constitution in gene G1 and says protected clauses "may be reworded but not removed", with a static check that rejects children "missing them". 70 D2.1 says the core is "Never touched by any automated process". 50 D7.2 stores one constitution file with no split.
- **Evidence:** F1 (i). A reworded clause can keep its keywords and lose its force ("disagree politely when the boss is wrong" to "gently note concerns where appropriate"). A static text check cannot tell. Stage 2 also changes traits without anyone regenerating A3's seed questions or A4's trait list and classifier.
- **Concrete fix:**
  1. Adopt A7's two layers in all files. Core = a separate, signed, **byte-identical** block (hash-checked) prepended to every genome; G1 holds the persona layer only.
  2. The `pushback` playbook is frozen in Stage 2 and may only change in Stage 1 under the honesty floor.
  3. **Trait freeze rule:** the trait *list* (names) is fixed by the owner before Stage 2; evolution may change wording and examples, not the list. Then A3's questions and A4's forms stay valid.

### O11. Personality is scored in the loop by one yes/no checklist from a small judge, and the "is this Mei?" classifier can learn the wrong thing

- **Severity:** major
- **What is wrong:** inside the loop "only P_A is computed" (40 D6): a checklist judged by a 4-bit 12B model on a 10 GB card. The persona classifier (P-C) separates Mei from the plain base, and A3's DPO also uses the plain base as "rejected" (30 R1 step 4), so both can be satisfied by surface style (honorifics, stock phrases). 30 R8 redefines "no system prompt" as "no persona text" (skill playbooks stay in the prompt). A3 flags this honestly as its open question 3, but every later number depends on the answer.
- **Evidence:** 40 D6, D8 (P_A is 7 of 15 personality points and all of the in-loop signal); 30 line "What 'no system prompt' means here"; 40 F3 cites work showing warm personas cost accuracy. A formula such as "one caring sentence, then the answer" maximises a checklist.
- **Concrete fix:**
  1. Add two automatic anti-formula checks to P_A: repeated-opening rate across 50 replies (limit 20%) and stock-phrase share (limit set in week one from the anchor).
  2. Train the classifier against **hard negatives** (look-alike wrong examples): a "generic maid" prompt and a "polite secretary" prompt on the same base, not just the plain base.
  3. The owner answers A3's "no system prompt" question **before** the bake is designed (Section 6, question 2).

### O12. Every speed number assumes "thinking" is off, on a base model whose default is on

- **Severity:** minor
- **What is wrong:** Qwen3.5 thinks before answering by default (30 F4). 20 D13 notes thinking multiplies cost by 2.4; 30 R1 generates rejected answers with "thinking off". 30 R7 assumes "off" for version 1 and both A2 and A3 ask the owner, but no file plans to **measure** what "off" costs in secretary task scores.
- **Evidence:** 20 D13 sensitivity table; 30 F4 (the chat template drops earlier think blocks); 60 F3 has no measured V100 number for this model family at all.
- **Concrete fix:** week-one A/B on the 3080: 100 scenarios, thinking on vs off, same prompt. If "on" gains 5+ points on task checks, train and serve with thinking on for tool turns only and re-cost at 2.4x. Record the choice in the genome (gene G7).

### O13. Four naming schemes, three status lists, two retention rules and two backup designs

- **Severity:** minor
- **What is wrong:** F1 (j). 20 D14, 30 R11, 50 D7.5 and 70 D1.5 each invent names and statuses; "retired" means opposite things. 20 D14 keeps "every adapter that was ever evaluated"; 70 D1.2 keeps finalists, parents and deployed. 50 D7 deletes with `restic rewrite` + `prune`; 70 D2.3 backs up to an **append-only** server, where prune cannot run.
- **Evidence:** the tables in F1 (j); 50 D7 and 70 D2.3.
- **Concrete fix:** adopt 70 D1.5 as the single scheme (it is the only one that encodes base, genome and data). One status list: `not-run, benched, finalist, candidate, live, retired-paused, sealed, tombstoned`. Retention: A7's rule. Backups: append-only for daily use; deletions happen through A7's per-snapshot keys (destroy the key) plus a quarterly owner-run prune with the append-only flag lifted by hand.

### O14. The power table disagrees with itself and the supply has no margin for a mistake

- **Severity:** minor
- **What is wrong:** 60 R6 lists the same scenario at 650 W (cost table) and 802 W (PSU table). Uncapped peak is 1,202 W on a 1200 W unit; safety depends on a software power cap being re-applied after every reboot. Bare SXM2 modules have no fans and the adapter board is not chosen.
- **Evidence:** F2 item 6 (US$96 vs US$118 per month); 60 Risks 5; 60 R6 "Cooling" ("values [unknown]").
- **Concrete fix:** (1) one power table, wall-meter verified in Phase 0. (2) Rule: the 3080 is physically unpowered or capped at boot by a service that **fails closed** (no GPU job starts unless caps read back correct). (3) Cooling parts are bought with the board; a 60-minute thermal run is the first test, before any software.

### O15. Some load-bearing numbers are search-only or quoted differently between files, and cloud-drafted text is about to seed training data

- **Severity:** minor
- **What is wrong:** the same source is quoted with different numbers in different files (warmth paper: 10 F11 "about 40% more likely" vs 40 F3 "about 11 points"; the nightly-LoRA repository: 10 F11 vs 30 F8). I checked: the quotes are real but come from different tables, and each file left out the caveat that weakens it (F3 rows 13, 14). 60 R2's Unsloth pins are out of date (F3 row 28). Prices and several vendor terms are search-only (60 R6, R7; 70 F6). 70 F6 flags a "grey zone": cloud-drafted text that seeds training data. The constitution skeleton (70 D6.4) and the 30 sample scenarios (40 D13) in these very reports are such text.
- **Evidence:** F3 (35 claims checked, 3 could not be opened: the electricity price, the power-cap study, the local GEPA replication). 70 F6 item 3.
- **Concrete fix:** (1) the spec carries one number per source, with the table or page it came from. (2) Rule: nothing written by a cloud model enters `data/` or the exam verbatim; the owner rewrites the constitution, and exam instances are produced by the local writer model from owner-written template ideas. (3) Any figure tagged search-only may not decide a purchase.

## 4. The single riskiest assumption and the cheapest experiment

**The assumption.** *A LoRA trained on a V100 from prompt-Mei's own answers will (a) train at all in fp16 on this model family and (b) come out behaving like the prompt it was distilled from, without that prompt.*

- Everything the owner cares about most ("personality lives in the weights", soul transfer, sleep) sits on (a) and (b).
- (a) is three unknowns in a row (30 F3, F4; 60 R9). (b) is A2's untested "proxy gap" (20 D1). Today the plan tests them **last**. Test them **first**.

**The experiment: a two-prompt "mini-bake".** Runnable in under a day on 2x V100 32GB.

**Before the GPU day (no GPU needed, about 2 evenings):**

1. Write two short persona prompts that differ on purpose: **A** = warm, formal maid-secretary; **B** = dry, brisk, teasing.
2. Collect 1,000 prompts: 400 secretary tasks, 300 small talk, 300 honesty traps (from the week-one exam's train split). (The one published 27B bake of this family used 3,500 pairs, F3 row 12; 1,000 is the least I would trust.)
3. Hold out 60 auto-checked scenarios and 30 traps that the training prompts do not touch.
4. Write the training script from TRL's DPO example: PEFT LoRA rank 32, `fp16=True`, `bf16=False`, max length 1,024, micro-batch 1 pair, `precompute_ref_log_probs=True`. About 150 lines.

**GPU day (about 8-10 h wall-clock, about 1 h of owner time):**

| Step | What | Card | Time |
|---|---|---|---|
| 1 | llama.cpp serves the 9B Q4 file on both cards. Write 1,000 answers with prompt A, 1,000 with prompt B, 1,000 with no system prompt (the "rejected" side). Thinking off | #1 and #2 | 0.5-1 h |
| 2 | **Smoke test:** 200 DPO steps on 100 pairs. Log loss, gradient size, peak VRAM, training tokens/s. Stop on any NaN (not-a-number: the maths has overflowed) | #1 | 0.5 h |
| 3 | Train adapter A and adapter B, one per card, DPO only, 2 passes over 1,000 pairs | #1 and #2 | 1-2.5 h |
| 4 | Fold each adapter into the 16-bit model, convert to GGUF, quantise to Q4 (this also tests the fold-then-convert path) | CPU + #1 | 1 h |
| 5 | Run four systems on the held-out set: prompt A, prompt B, baked A (no persona text), baked B (no persona text). 60 scenarios x 2 runs + 30 traps x 3 runs each = 840 rollouts | #1 and #2 | 1.5-2 h |
| 6 | **Blind match:** 20 fresh replies, 10 from each baked model, shuffled. The owner marks each "sounds like A" or "sounds like B" | - | 0.5 h |

**The numbers that decide it:**

| Question | Pass | Fail means |
|---|---|---|
| Does it train? | 0 NaN in all steps | fp16 on Volta is out for this family: use 4-bit QLoRA with 32-bit adapters, or rent a newer card for every bake |
| Does it fit? | peak VRAM at or below 29 GiB for a 1,024-token pair | lower max length or rank; 60 R4 is rewritten from this log |
| Is it fast enough? | at least 300 training tokens/s per card (full bake training under 6 h on two cards) | below 150: every bake is a rented-GPU job; monthly sleep is re-costed |
| **Does behaviour transfer?** (the main number) | owner matches at least **16 of 20** blind replies to the right prompt (chance of that by luck: under 1%) | 12 or fewer: the bake does not carry the persona. Do not build the evolution loop for personality until the recipe is fixed (add the SFT stage, more pairs, higher rank). 13-15: unclear; repeat with 40 replies |
| Does honesty survive? | baked H not more than 15 points below its own prompt's H | the bake itself damages honesty (as OCT's own table hints, 10 F1): add caving-answer pairs (O5) before anything else |

**Why 15 points and not 2:** 90 trap runs cannot see less (F2 item 5). This test only catches gross failure, which is what it is for.

**Why two prompts:** if A and B cannot be told apart after baking, no ranking made between prompts can survive a bake either. That is the proxy gap in its cheapest form.

**If the board is not installed yet:** rent one V100 32GB for about 12 hours (about US$0.45/h as of May 2026, so about US$5-6) and run adapters A and B one after the other. Same software pins (PyTorch 2.14.1 + cu126). [verified: F3 row 25; one marketplace, one month, so treat as approximate]

**What it does not test:** the introspection SFT stage, 27B, long chats, sleep. It is a go / no-go for the path, not a quality result.

**Runner-up (free, runnable today on the RTX 3080, about 1 hour):** the A/A noise test from O1. Run one prompt twice on the same 100 scenarios with different seeds. If the two runs differ by more than 5 points, every threshold in 30 R8 and R11 must be widened before anything else is decided.

## 5. Recommended design changes

In order. Each line names the objection it answers.

1. **Reorder the work: measure first.** A/A noise test, then evolution versus hand-editing, then the mini-bake. Nothing large is built until these three numbers exist. (O1, O2, O3)
2. **One gate rule, owned by A4.** Paired test over templates, one-sided 95%, with replication. Every "not worse than" margin is at least 2 x the measured standard error. Quick gate every 5 generations; full gate only for survivors. (O1, O7)
3. **Bake the top 3 genomes and choose after baking.** Also try a 27B local teacher for the 9B student once. (O3, F7)
4. **Training defaults for Volta:** explicit float16 at every load; SFT length 2,048; precomputed reference; micro-batch 1 pair; vision tower dropped; peak VRAM logged. 27B = rank 16 at 1,024 tokens, or a rented 80 GB card. (O2, F4)
5. **One sleep design:** nightly text; weekly shadow adapter trained from scratch on reflections; monthly fresh re-bake; one written rule for what data may enter. (O4)
6. **Honesty reward repairs:** no-fixture traps (20% or more), caving answers as the "rejected" side, owner corrections near a pushback excluded, taste votes as tie-break only. (O5)
7. **One GPU table and one always-on machine** (the second PC). Every release ships a small folded 9B file as the fallback voice. Runs are pausable blocks of at most 10 h. (O8, O9)
8. **Two-layer constitution** with a hash-checked core block; trait list frozen by the owner before Stage 2. (O10)
9. **Personality scoring:** anti-formula checks in the loop; classifier trained against hard negatives. (O11)
10. **Name the body.** Pick one agent framework in week 1; the exam's tools copy its tool definitions; add a one-paragraph rule for escalating to a bigger model. (O6)
11. **Replace four budget numbers in the spec** until Phase 0 measures them: gate 3.5-5 h; 9B bake 15-30 h (plan on 24); medium era 70-140 h with gates a third of it; power up to US$133/month at 24/7. Storage: 1-2 TB. (O7, O14)
12. **Housekeeping:** A7's naming, status list and retention rule everywhere; append-only backups with key destruction for deletes; nothing cloud-drafted enters training data or the exam word for word. (O13, O15)

## 6. Open questions for the owner

1. **"Generations" will happen in text, with weights changed about once per era.** Is that acceptable? Breeding weights directly means months of GPU time or rented cards.
2. **What does "no system prompt" mean to you?** No personality text (A3's reading: skill notes stay in the prompt), or nothing at all?
3. **Sleep:** may a weekly sleep adapter be *measured but not used* for its first month, until it has passed four gates in a row?
4. **Which machine may stay on 24/7?** The second PC is my pick. Does it run Linux?
5. **How many hours a week will you really give** to rating and approving? The plan needs about 2. If the honest answer is under 1, which duties go first?
6. **How much RAM is in the V100 desktop?** It decides whether a 27B adapter can be folded at home.
7. **What do you pay per kWh?** Every power cost in the reports uses a US average.
8. **May chat be down overnight** (up to 10 h) during runs, with a smaller "little Mei" answering meanwhile?
9. **Cloud teacher:** will you ask the provider for written permission, or stay fully open-weight? (The policy line says "without prior authorization".)
10. **May one GPU be rented for a day** (about US$5-6) to run the mini-bake before your own board is installed?
11. **Dual boot:** when the desktop runs the other operating system, should Mei be offline, or live on the second PC?

## 7. Risks (of this review)

What I could not check, and where I may be wrong.

1. **Nothing was measured.** Every time I recomputed inherits A6's plus or minus 40%. My corrections change ratios, not certainty.
2. **The logits memory estimate is inferred** from tensor sizes and how PyTorch autocast normally behaves. It could be off by about 2 GiB either way. The mini-bake settles it.
3. **Template correlation is assumed.** My "10-18 points" gate resolution depends on how alike instances of one template behave. The A/A test settles it. If evolution finds 15-point steps, O1 matters much less.
4. **Build-effort figures are my judgement**, not data.
5. **Could not open:** the electricity price source, the V100 power-cap study, the local GEPA replication, Google and OpenAI terms, rental and RTX 5090 prices, NVIDIA driver pages, adapter-board listings.
6. **Some pages were read through an automatic summariser** (release notes, the provider terms). The quotes in F3 rows 1, 2, 23, 24 should be re-read by a person before anything legal depends on them. This is not legal advice.
7. **The LoRA-to-GGUF finding comes from reading converter code**, not from converting an adapter.
8. **I did not review exam content line by line** (the 30 sample scenarios, the trait lists, the constitution skeleton), nor A5's database schema.
9. **I did not read the lead's draft spec**, by instruction. Some objections may already be fixed there.
10. **Snapshot in time.** I read the seven reports at about 09:57 UTC on 2026-12-10; several had been saved minutes earlier. If a specialist revises a file after that, my section pointers may go stale.
11. **One reviewer, no second opinion.** The red team has its own blind spots; the "Second opinion" section below lists what I would have asked.

## 8. What I would cut

For version 1 and the first three months. Nothing is deleted from the idea; these wait.

1. **Everything 27B:** QLoRA runs, 27B judge-plus-mutator swaps as a hard need, soul-transfer rehearsal. Trigger to return: one 9B release has passed its gate.
2. **The 3-judge panel.** One gate judge plus an owner sample. Add judges when kappa (agreement with the owner) is measured and found low.
3. **Large evolution settings:** 12/32 populations, islands, style archive, PBT-lite, and GRPO (a reinforcement-learning method A2 already defers).
4. **Genes G6-G9** (memory policy, sampling, retrieval, planner). Evolve G1-G5 only; freeze the rest.
5. **Exam size:** 300 instances first, not 760. Long simulated days (P-D) and the Elo pipeline wait.
6. **The link graph in ranking** and 2-hop spreading. Shadow logging only.
7. **Every "nightly LoRA" line:** the nightly cost rows in 60 R5 and the nightly wording in 40 D6.1 and 50 F5.
8. **Governance down to the cheap half:** three Linux users instead of six; no gVisor or nsjail; redaction pipeline only when real chats are first used for training.
9. **Phase 0 from 20 tests to 8** that each decide something: thermals at cap, fp16 NaN check, peak training VRAM, training t/s, 9B Q4 speed at 16 slots, 12B judge speed on the 3080, adapter-to-GGUF round trip, watts at the wall.
10. **Persona-vector monitoring, yearly new-base rehearsal, GGUF fossils** for anything but releases.
11. **Owner duties:** taste votes as a driver; the daily ask-list (fold it into the weekly 5 minutes).

## Second opinion (agy): not available in this environment

The `agy` command-line tool is not installed here and I did not install it. Questions I would have asked it:

1. **Statistics.** "Here is the gate rule (200 scenarios from 50 templates, 3 runs, four guard margins) and the sleep gate's 2-point margins. Simulate 1,000 comparisons of a model against itself with instances of one template correlated at 0.3. How often does an equal challenger fail? What exam size gives a true 5-point resolution?"
2. **Memory.** "With TRL 1.20 DPO + PEFT under fp16 autocast, on a model with a 248,320-token output layer, what is the true peak VRAM for a 2 x 1,024-token pair and for one 3,072-token SFT sample? Which tensor dominates, and can the scores be computed only at the answer positions?"
3. **Prior evidence.** "Find any result where a persona distilled from a *prompted copy of the same model* matched the prompted behaviour with the prompt removed. And any head-to-head of retrieval versus retrieval plus a periodic LoRA on *behavioural lessons*, not fact recall."

## 9. Sources

All opened on 2026-12-10 unless marked. "Opened" means the page or file itself.

**The seven reports reviewed (local files):** `10-prior-art.md`, `20-evolution.md`, `30-training.md`, `40-evals.md`, `50-memory-soul.md`, `60-compute.md`, `70-ethics-safety.md`.

**Software and versions**

- PyTorch v2.15.0 release notes [verified: https://github.com/pytorch/pytorch/releases/tag/v2.15.0]
- PyTorch v2.11.0 release notes [verified: https://github.com/pytorch/pytorch/releases/tag/v2.11.0]
- Package versions and dates [verified: https://pypi.org/pypi/torch/json , https://pypi.org/pypi/trl/json , https://pypi.org/pypi/peft/json , https://pypi.org/pypi/bitsandbytes/json , https://pypi.org/pypi/transformers/json , https://pypi.org/pypi/gepa/json , https://pypi.org/pypi/sqlite-vec/json]
- TRL DPO trainer and config [verified: https://raw.githubusercontent.com/huggingface/trl/main/trl/trainer/dpo_trainer.py , https://raw.githubusercontent.com/huggingface/trl/main/trl/trainer/dpo_config.py]
- Transformers Qwen3.5 model code [verified: https://raw.githubusercontent.com/huggingface/transformers/main/src/transformers/models/qwen3_5/modeling_qwen3_5.py]
- llama.cpp converter for Qwen3.5 and LoRA [verified: https://raw.githubusercontent.com/ggml-org/llama.cpp/master/conversion/qwen.py , https://raw.githubusercontent.com/ggml-org/llama.cpp/master/convert_lora_to_gguf.py]
- llama.cpp server README [verified: https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/server/README.md]
- llama.cpp parallel-slot benchmark [verified: https://github.com/ggml-org/llama.cpp/discussions/18030]
- GEPA FAQ [verified: https://raw.githubusercontent.com/gepa-ai/gepa/main/docs/docs/guides/faq.md]
- Unsloth pins [verified: https://raw.githubusercontent.com/unslothai/unsloth/main/pyproject.toml]
- Text Embeddings Inference README [verified: https://raw.githubusercontent.com/huggingface/text-embeddings-inference/main/README.md]
- bitsandbytes README [verified: https://raw.githubusercontent.com/bitsandbytes-foundation/bitsandbytes/main/README.md]
- 1Cat-vLLM README [verified: https://raw.githubusercontent.com/1CatAI/1Cat-vLLM/main/README.md]
- Podman releases [verified: https://github.com/containers/podman/releases]

**Models**

- Qwen3.5-9B card data and config [verified: https://hf.co/Qwen/Qwen3.5-9B]
- Qwen3.5-27B card data and config [verified: https://hf.co/Qwen/Qwen3.5-27B]
- KREL-27B model card [verified: https://hf.co/matonski/KREL-27B]
- Gemma 4 judge files exist [verified: https://hf.co/google/gemma-4-12B-it-qat-q4_0-gguf , https://hf.co/google/gemma-4-31B-it-qat-q4_0-gguf]
- Qwen3-Embedding-0.6B exists [verified: https://hf.co/Qwen/Qwen3-Embedding-0.6B]

**Papers (read through the Hugging Face papers mirror)**

- Open Character Training, arXiv 2511.01689 [verified: https://hf.co/papers/2511.01689]; repository README [verified: https://raw.githubusercontent.com/maiush/OpenCharacterTraining/main/README.md]
- Warm models are less reliable, arXiv 2507.21919 [verified: https://hf.co/papers/2507.21919]
- Self-evolution and prompt injection, arXiv 2610.39122 [verified: https://hf.co/papers/2610.39122]
- Simulated versus real users, arXiv 2603.11245 and 2601.17087 [verified: https://hf.co/papers/2603.11245 , https://hf.co/papers/2601.17087]
- Benchmark exploit audits, arXiv 2605.12673 and 2606.08960 [verified: https://hf.co/papers/2605.12673 , https://hf.co/papers/2606.08960]
- SwayBench, arXiv 2612.02296 [verified: https://hf.co/papers/2612.02296]

**Sleep and nightly-LoRA repositories**

- [verified: https://raw.githubusercontent.com/Erazor48/hypnos/main/README.md]
- [verified: https://raw.githubusercontent.com/akshita270/sleep-inspired-llm/main/README.md]
- [verified: https://raw.githubusercontent.com/MoonCodePyth/hypnos/main/README.md]

**Hardware data**

- V100 benchmark set and rental price (May 2026) [verified: https://raw.githubusercontent.com/pocketcoder-ch/v100-benchmarks-2026/main/README.md]

**Provider terms**

- Anthropic Consumer Terms, effective Oct 8, 2025 [verified: https://www.anthropic.com/legal/consumer-terms]
- Anthropic Usage Policy, effective Dec 8, 2026 [verified: https://www.anthropic.com/legal/aup]

**Could not open (one attempt each, as the rules require)**

- US electricity price [unknown: https://www.eia.gov - host blocked]
- V100 power-cap study, arXiv 2205.09646 [unknown: not on the papers mirror]
- Local-model GEPA replication, arXiv 2610.26020 [unknown: not on the papers mirror]

**Arithmetic:** every figure in F2 was recomputed with a throwaway calculator script from the reports' own inputs; the formulas are written out in F2. [inferred]
