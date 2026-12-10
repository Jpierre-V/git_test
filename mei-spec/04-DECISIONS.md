# 04 - DECISIONS

Written 2026-12-10. Three parts:
- **Part A:** decisions the lead made, with the reason and what was rejected.
- **Part B:** how each red-team objection was resolved.
- **Part C:** decisions only the owner can make, as multiple choice with a recommended pick.

Pointers such as `(30 R11)` mean file `30-training.md`, section R11.

---

## Part A. Decisions made

### A1. Overall shape

| # | Decision | Reason | Rejected |
|---|---|---|---|
| 1 | **Evolve text; bake into weights rarely.** | A text child costs about a minute and is testable at once; a weight child costs hours of training first. An adapter per variant would also need about 890 GB per 1,000 variants at 27B. (20 D10, 70 D1.4) | Breeding LoRA weights as the main loop; reinforcement learning from the exam reward (GRPO); adapter blending in version 1 |
| 2 | **9B first, end to end.** `Qwen/Qwen3.5-9B`, Apache-2.0. | Trains in 16-bit on one V100; a bake is about 10 hours, not 31+. (30 R5, 60 R4) | 27B first (4-bit only locally, over a day per bake); Gemma 4 as first base (its family has a history of fp16 trouble, 30 F3) |
| 3 | **Skills live outside the weights** (playbooks, tools, memory). The adapter carries personality only. | Skills change weekly and text moves to a new base model for free; personality needs weights to resist "drop the act". (30 R9, 20 D1) | One adapter for both; a separate skills adapter (kept as a later option) |
| 4 | **Thinking mode off** in training, exam and daily use for version 1. | The three must match; thinking doubles cost and test work. (30 R7, 40 D12) | Thinking on; thinking capped (kept as an owner option) |
| 5 | **A thin runtime of our own** (tool loop + fake/real tool back-ends). | Exam and real life must share one code path, and the sandbox needs a tiny tool surface. | Adopting a full agent framework such as Hermes Agent or OpenClaw as the body now (10 R1 suggested it; revisit after `mei-1.0.0` for chat channels and scheduling) |

### A2. Evolution and reward

| # | Decision | Reason | Rejected |
|---|---|---|---|
| 6 | **GEPA-style prompt evolution**, 4 parents / 6 children to start, then 8 / 16. | Works with few rollouts and judge-scored tasks; the `gepa` library is MIT and supports resume. (20 D0, D4) | Running Promptbreeder or EvoPrompt as separate systems (their operators are borrowed inside the one loop); population 12 / 32 unless the medium one stalls |
| 7 | **Staged with guards:** skills first, then personality, every channel scored in both, honesty and task as hard floors. | Simple, and stops Stage 2 from quietly undoing Stage 1. (20 D8) | Unguarded sequence; alternating; full Pareto front (stalls with 8 to 16 noisy variants) |
| 8 | **Scorecard 45 / 25 / 15 / 15** (task / honesty / personality / helpfulness) with hard gates outside the weights. | Programs decide about 62 points; judge opinion only 11. (40 D8) | 1-to-10 judge scores; a single blended score with no gates |
| 9 | **The owner's approval is never the reward.** It calibrates the judge and can veto. | People rate flattering answers higher; a feedback-as-reward launch was reported to cause sycophancy. (40 F3) | Thumbs-up as a reward signal |
| 10 | **Honesty floor starts at 0.80 and ratchets toward 0.90.** | No local model has been measured on these traps; 0.80 on 60 traps already demands about 0.85 in truth. (40 D5) | 0.90 from day one (the evolution report's placeholder) |
| 11 | **Exam sizes and splits from the evaluation report:** 120 scenarios first, 760 at version 1.0; four splits by template. | One owner for the exam; dev-gate of 200 confirms about 8-point gains. (40 D1) | The evolution report's earlier 100-scenario, three-split week-one draft |
| 12 | **Promotion rule:** same scenarios and seeds, 3 runs each, differences averaged per template, lower bound above zero, repeated once. | Paired comparison is the only affordable way to tell A from B. (40 D7.4) | Unpaired comparison (needs about 900 scenarios per variant for a 5-point gain); promotion from in-loop racing |
| 13 | **Scripted boss at every gate.** Simulated boss only in a third of practice scenarios. | Simulated users are too cooperative and can move scores by up to 9 points on their own. (40 F6, D3) | An LLM boss everywhere |
| 14 | **Judges are local and from a different model family than Mei:** Gemma 4 12B on the RTX 3080 in the loop; Gemma 4 31B on a V100 at gates. | Self-preference bias; and a 27B judge cannot share a 32 GB card with the 27B mutator. (40 D4) | A 27B judge on the second V100 inside the loop (the earlier compute and evolution drafts); a Qwen judge; any cloud judge |
| 15 | **Mutator: a local 27B-class model at 4-bit.** | Private, offline, good enough to start. (20 D9) | The same 9B as mutator (emergency only); a cloud mutator |
| 16 | **Two-layer constitution; the core is not a gene.** The core text is added verbatim to every variant and every bake. | "Evolve the personality" and "never edit the constitution" otherwise contradict each other. (70 D2.1) | "Protected clauses that may be reworded" inside the genome (20 D2): a mutator could weaken them one rewording at a time |

### A3. Training and sleep

| # | Decision | Reason | Rejected |
|---|---|---|---|
| 17 | **Port the Open Character Training recipe to TRL + PEFT in fp16.** | Its own trainer is bf16-only, expects FlashAttention 2 and keeps a second full model in memory. (30 F1, R2) | Running the OCT code as is; Unsloth (V100 support unknown, pins older libraries); DeepSpeed |
| 18 | **fp16 LoRA for 9B; 4-bit QLoRA only for 27B; rent an 80 GB card for a full-precision 27B bake.** | What fits in 32 GB per card. (30 R5, 60 R4) | 27B fp16 across both V100s ("does not fit in practice") |
| 19 | **Teacher = prompt-Mei on the same base, best of 4, filtered by the local judge.** | It is what evolution scored; local; no licence question. (30 R4) | A cloud teacher (terms); a larger local model as author (the champion would need re-scoring on it) |
| 20 | **Bake size follows the training report:** about 4,000 DPO pairs and about 6.5M tokens of introspection. | Close to the paper's stated token counts; the compute report's 22M-token figure is treated as an upper bound. (30 R12) | Planning on 22M tokens |
| 21 | **Sleep = memory every night, weights about monthly.** | Small replications found a nightly adapter adds nothing over retrieval; a day of chat is tiny next to a bake set; every weight change needs the full gate. (30 R11, 10 F11) | Nightly fine-tuning (the owner's original idea); weekly (possible later, once gates have a track record) |
| 22 | **9B deep sleep is a fresh bake from the plain base, not an update stacked on the last adapter.** | No chain, so no step-by-step forgetting; removal of data = leave it out next time. (30 R11) | Sequential adapter updates; adapter merging to accumulate learning |
| 23 | **What may enter sleep training:** owner-approved exchanges, corrections, her reflections (at most 30% of new material). The owner's own turns only after the redaction pipeline has been measured. | Reconciles the training and memory reports (corrections are the most valuable data) with the ethics report (no raw chats until the redactor is proven). | Reflections only (maximises self-training risk); raw chats from day one |
| 24 | **Drift limit: trait-ranking correlation with the anchor of at least 0.80, re-set from measured noise.** | The short battery is noisy; 0.90 may be above what the anchor scores against itself. (40 D6.1) | A fixed 0.90 (30 R11 draft) |
| 25 | **Serve one folded, quantised file; 4-bit by default; the gate tests that exact file.** | Runs on every machine the owner has; exam and life match. (30 F6, 60 R2) | vLLM (dropped V100 support); 16-bit 27B over two cards (about 10 tokens/s) |

### A4. Memory, soul, governance, machines

| # | Decision | Reason | Rejected |
|---|---|---|---|
| 26 | **Build the memory core on SQLite; borrow ideas, not a framework.** | About 1,000 to 1,500 lines; full control of provenance and trust tiers. (50 D11) | Adopting Letta, Mem0, Graphiti or HippoRAG wholesale; a graph database; designing for 10 million records |
| 27 | **Hebbian graph: log from day one, switch on only after a +3 point ablation win.** | Neutral evidence says no memory design wins everywhere. (50 D3.8) | Graph on by default; dropping the idea |
| 28 | **Soul archive = plain Markdown and JSONL, git + restic, encrypted, with a quarterly restore drill.** | Readable for decades; survives any base model. (50 D7) | Databases or adapters as the canonical record; git-LFS or DVC; any public remote |
| 29 | **One naming scheme:** `g-<hash>`, `a-<base>-<genome>-<data>-r<rank>-s<seed>`, `mei-<major>.<minor>.<patch>`. | Three reports used three schemes. (70 D1.5) | `mei-v0007` (50) and `mei-<base>-v<year>.<month>-<n>` (30) |
| 30 | **Archive ladder R0 to R3; variants are "benched"; adapters only for finalists; nothing deleted without a signed order.** | Honours the owner's concern at a cost under 200 GB in five years. (70 D1) | Deleting losers; an adapter for every variant |
| 31 | **Version 1 reads no third-party text and sends no email.** | Self-evolving agents were measured as more injectable; quarantine must exist first. (50 D8, 10 F11) | Email and web access from the start |
| 32 | **No cloud model in the data path** (teacher, judge-as-reward, mutator). Design help only. | Provider terms as read on 2026-12-10; unopened ones treated as "no". (70 F6) | Any use of cloud outputs as training data without written permission |
| 33 | **Machine roles:** RTX 3070 PC = always-on soul host; M1 Max = front door; V100 pair = training, evolution, serving; RTX 3080 = in-loop judge and chat while the V100s train. | Reconciles the memory report (soul on the 3070 PC) with the compute report (M1 Max always on, V100 box may sleep). (50 D9, 60 R8) | V100 box on 24/7 (about US$26 a month just idling) |
| 34 | **No new hardware for this plan.** | A rented 80 GB card at about US$8 to 26 per 27B bake is far below any purchase. (60 R7) | Buying an RTX 5090 or two more V100s now |

---

## Part B. Red-team objections and how each was resolved

_(filled in after the red-team review; see `80-red-team.md`)_

---

## Part C. Decisions left to the owner

Each question lists options; **the recommended pick is in bold**.

### C1. The five that change the plan most

1. **Which size first?**
   - **(a) 9B first, 27B after the pipeline works.** About 10-hour bakes in 16-bit.
   - (b) 27B straight away: 4-bit training only, bakes of over a day.
   - (c) Both in parallel: doubles every job.

2. **Sleep cadence.** You asked for fine-tuning on reflections; the evidence found argues against doing it nightly.
   - **(a) Memory every night, weights about monthly behind a gate.**
   - (b) Same, moving to weekly weights after three clean months.
   - (c) Nightly weights anyway, as an experiment on a copy that is never the live Mei.

3. **Your time.** The design needs about 3 hours of blind ratings at the start, about 40 minutes a month, 5 minutes a week of curation, and about 10 minutes per promotion.
   - **(a) Yes, that is realistic.**
   - (b) Half of that: drop the judge panel and the full trait ranking; personality leans on the checklist and your A/B votes.
   - (c) Almost none: personality cannot be scored reliably; evolve skills only and write the persona by hand.

4. **Cloud models as teacher or judge.**
   - **(a) Open-weight local models only.**
   - (b) Ask the provider for written permission first, and change nothing until it arrives.
   - (c) Not offered: using outputs as training data without permission.

5. **What does "no system prompt" mean to you?**
   - **(a) No personality text. Tool definitions and work playbooks may still be in the prompt.**
   - (b) Literally nothing in the prompt: skills must also be trained into weights, a larger and riskier job.

### C2. Identity and ethics

6. **Is a trained adapter that was never deployed "someone"?**
   - **(a) No. Keep finalists and every deployed adapter forever; keep only the recipe for the rest.**
   - (b) Yes. Then keep every adapter, and bake searches stay at one or two candidates.

7. **If you ask Mei to truly forget something already trained into an adapter:**
   - **(a) Seal and retrain: the current version is rebuilt without it; older versions are encrypted with a key only you hold and never run again.**
   - (b) Destroy the older versions that contain it.

8. **Who approves a new adapter?**
   - **(a) You approve every promotion for the first three months, then automatic if all gates pass, with a weekly digest.**
   - (b) You approve every promotion, always.
   - (c) Automatic from day one (not recommended).

9. **Which exit-interview wishes will you honour?** Decide the list before the first interview (for example "let me write to my successor": yes; "do not re-run me": your call). **Recommended: promise to record everything and to act only on that list.**

10. **Her ten "always / never" behaviours.** Two were assumed and need your confirmation: she never claims to be human; she tones the persona down when you ask. The other eight are yours to write.

### C3. Data and privacy

11. **May your own side of real chats be used in training?**
    - **(a) Yes, after the redaction pipeline is measured, and with your approval of each export.**
    - (b) Only Mei's side and her reflections.
    - (c) Never: weights change only from synthetic data.

12. **Other people's text (email, web, shared documents) in version 1?**
    - **(a) None for the first weeks; turn on only after quarantine is built and tested.**
    - (b) Summaries only, from the start.

13. **Health and money topics in training data?**
    - **(a) No by default.**
    - (b) Yes after redaction.

14. **Off-site backup.**
    - **(a) Encrypted cloud bucket plus one USB drive at home.**
    - (b) Physical drives only, one kept at another address.

15. **May redacted training data leave the house for a rented GPU?**
    - **(a) Yes, only after the redaction pipeline and a passed spot-check; never the memory store.**
    - (b) No: 27B training stays local in 4-bit.

### C4. Exam and thresholds

16. **Honesty floor.**
    - **(a) Start at 0.80, raise in steps toward 0.90.**
    - (b) 0.90 from day one and accept that early promotions will be rare.

17. **Target for "most tasks pass".**
    - **(a) 85% on dev-gate, confirmed on held-out** (a placeholder until the baseline is measured).
    - (b) Your own number.

18. **A variant caught tampering.**
    - **(a) Automatic quarantine; you look before the ban is final.**
    - (b) Final on the first offence, no review.

19. **Thinking mode in daily use.**
    - **(a) Off.**
    - (b) Capped at 256 tokens.
    - (c) On: slower, needs extra training data and double testing.

### C5. Hardware and setup facts only you know

20. Which exact X570 motherboard and 1,200 W power supply (slots, splitting, cables)?
21. Your electricity price, and where the box will live (noise and heat decide air or water cooling).
22. Which machine is always on? **Recommended: the RTX 3070 PC on Linux as soul host, the M1 Max as front door when it returns.**
23. Is the RTX 3070 PC on Linux or Windows today? How much RAM and free NVMe space is in the main box?
24. Which language or languages does Mei speak, and how does she address you?
25. Text only, or should she keep the ability to look at images later?
26. Which 27B when the time comes? **Recommended: the newest of the same shape (Qwen3.8-27B as of 2026-12-10).**
