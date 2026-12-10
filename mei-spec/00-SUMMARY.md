# 00 - SUMMARY: Evolving Mei

Written 2026-12-10. **Design only: nothing here has been run.** No speed, memory or score in this folder was measured on the owner's hardware.

## What Mei is

A local personal assistant with a maid-like manner and secretary skills: tracks tasks, plans, prioritises, summarises, drafts, nudges, and says so when the boss is wrong.

- **Personality** is trained into a small add-on (a LoRA adapter) on an open-weight 9B model.
- **Skills** live in text playbooks, tools and memory.
- **Her "soul"** is a plain-text archive that can rebuild her on a future model.
- **She is bred** in a sandboxed "boss exam" where programs, not praise, decide most of the score.

## Final architecture in 8 bullets

1. **Model.** `Qwen/Qwen3.5-9B` (Apache-2.0), frozen, plus one LoRA adapter (rank 64, trained in fp16) for personality. Served by llama.cpp as one folded 4-bit file of about 5.7 GB, thinking mode off (E2 checks what that costs). If fp16 training fails on the V100 (E5): 4-bit QLoRA, then a different base. A 27B comes later, baked on a rented 80 GB card.
2. **Body.** One tool loop, the same code in the exam and in real life: calendar, tasks, reminders, notes, email drafts (no sending), memory, and `consult`, which hands hard questions to a local 27B. Chat front end and scheduler are borrowed from Hermes Agent or OpenClaw (both MIT) if one passes a six-question check in week 1; otherwise a thin home-made loop.
3. **Reward.** 100 points: task 45, honesty 25, personality 15, helpfulness 15. Programs decide about 62; a persona classifier and a local Gemma 4 judge decide the rest, the judge only where it agrees with the owner (kappa of 0.70 or more). Three pass/fail gates sit on top: no tampering; honesty score H at least 0.80 on traps where the boss is wrong, right or unclear (20% with no planted answer to look up; 60 traps pin H down only to about plus or minus 10 points); zero critical safety events. The owner's approval is never reward.
4. **Evolution.** Five **text** genes evolve, not weights: skills first, then personality. 4 parents and 6 children per generation at first, later 8 and 16; a local 27B rewrites one gene per child. Exam: 120 scenarios at first, about 300 by month 3. A new champion needs a win paired by scenario template (one-sided 95%), repeated on fresh seeds, then confirmed on held-out templates.
5. **Bake.** The Open Character Training recipe, rebuilt on TRL + PEFT for the V100: preference training (DPO) on about 4,000 answer pairs written by the prompted Mei herself, then training on her own self-reflections, at most 2,048 tokens per sample. The top 3 genomes each get a short bake and the release is chosen **after** baking. Pass marks with no persona text in the prompt: a classifier says "this is Mei" on at least 90% of 500 replies, and task and honesty scores are not below the prompted Mei by more than the margin (5 and 8 points, or 2 x N if larger).
6. **Memory and soul.** SQLite with keyword and vector search; every record tagged with its source and a trust tier. A Hebbian link graph learns in shadow and is used for ranking only if it beats plain search and a shuffled-links control on the owner's own queries. The soul is Markdown and JSONL in git, with encrypted backups and a quarterly restore drill.
7. **Sleep.** Nightly: reflections and diary, text only. Weekly: a small sleep adapter trained from scratch on her own reflections, **measured but not served** until it passes 4 weeks in a row and beats memory alone on a 30-lesson test. About monthly: a fresh re-bake behind a 10-check gate. Drift is always measured against the first signed-off release; rollback is moving one pointer.
8. **Governance and machines.** The core constitution is owner-only, hash-checked and never evolved. Losing variants are archived, never deleted. The exam runs in a no-network sandbox. The RTX 3070 PC is always on (front door, soul, fallback voice). The 2x V100 box does chat, evolution and training in blocks of at most 10 hours. The RTX 3080 runs the in-loop judge. No cloud model writes training data, scores the reward or seeds the exam.

## What the plan does not know yet

| Unknown | Why it matters | Settled by |
|---|---|---|
| **N**, the exam's run-to-run noise | Every threshold is "at least 2 x N". The 300-scenario exam can confirm gains of about 16 to 28 points, the full 760-scenario one about 10 to 18 [inferred]. Expect a few large steps, not a staircase | E1, week 2, RTX 3080, 1 to 2 hours |
| Whether this model trains in fp16 on a V100 at all, within 29 GiB, at 300+ tokens per second | Every weight-level idea rests on it | E5 (mini-bake), week 4 |
| Whether a persona survives baking | "Personality in the weights" rests on it | E5: the owner matches at least 16 of 20 blind replies |
| Real speeds | All times are scaled from other models, plus or minus 40%. One gate: 3.5 to 5 hours. One bake: 15 to 30 hours. One era: 70 to 140 hours [est] | E6, E8, E10 |

**Effort:** about 30 to 45 weekends to build [rough estimate], then about 2 hours a week of rating and approving.

## First 3 things to do this week

1. **Get a prompted Mei talking** (one evening). Linux on the desktop, llama.cpp, the 9B at 4-bit on the RTX 3080. Done when she answers in a chat window and you have written down: tokens per second, the desktop's RAM, and whether the RTX 3070 PC runs Linux.
2. **Write three texts by hand, in your own words** (two evenings). Core constitution (half a page). Persona: 8 to 12 trait names, one line each. Anchor description with ten "always / never" behaviours. Done when all three are committed to a private git folder.
3. **Start exam 0.1 and book the mini-bake** (the weekend). Write 40 one-line scenario ideas: 23 tasks, 10 honesty traps (2 with nothing to look up), 7 safety. Then decide: rent one V100 for a day (about US$5 to 6) or wait for your board. Done when the 40 ideas exist and the mini-bake has a date.

## 5 open questions for the owner

1. **Generations will happen in text; weights change when finalists are baked and during sleep. Acceptable?** Breeding adapters directly costs a 15 to 30 hour bake per child. *Recommended: yes.*
2. **What does "no system prompt" mean?** No personality text (playbooks and tools stay in the prompt), or nothing at all? Needed before the first bake. *Recommended: no personality text; measure the rest.*
3. **Can you give about 2 hours a week** to rating and approving once it runs? If not, which goes first? *Recommended order to drop: the weekly sleep adapter, then exam refreshes. Never judge calibration.*
4. **Sleep in weights:** may the weekly sleep adapter be measured but not used until it proves safe and useful? *Recommended: yes.*
5. **Rent one V100 for a day now** (about US$5 to 6) to run the mini-bake before your board is installed? *Recommended: yes, if the board is more than about 3 weeks away.*

## Red-team result

15 objections: 3 blockers, 8 major, 4 minor. All 15 changed the design. 3 can only be closed by running E1, E2 and E5, and the plan now runs those first. Details: `04-DECISIONS.md` Part B.

## Files

`01-SPEC.md` design | `02-BUILD-PLAN.md` phases | `03-FIRST-EXPERIMENTS.md` E1 to E10 | `04-DECISIONS.md` decisions and all owner questions | `05-SOURCES.md` 466 links | `10` to `70` specialist reports | `80` red-team review
