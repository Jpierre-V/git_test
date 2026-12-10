# 20 - Evolution Engine (Stage 1 skills, Stage 2 personality)

Specialist A2. Research and design only: no training code, no weights downloaded, no GPU jobs. Research date: 2026-12-10. Status: COMPLETE DRAFT v1 (cost tables use A6's draft-v0 throughput and must be refreshed when A6 finalises).

**Tag key**
- **[verified: link]** = I opened that page or file today and read the claim there.
- **[search-only: link]** = a web-search summary reported it, but the page itself was blocked in this session, so treat as unconfirmed.
- **[other-file: name]** = taken from another specialist's draft in this folder, not re-checked by me.
- **[inferred]** = my reasoning from verified facts. **[unknown]** = could not be found or confirmed.

**Access limits today.** arxiv.org, huggingface.co (web), openreview.net, dspy.ai, gepa-ai.github.io, pytorch.org, sakana.ai and docs.unsloth.ai did not resolve from this session. github.com, raw.githubusercontent.com and pypi.org worked. arXiv papers marked "mirror" were read as full text through the Hugging Face papers mirror (same text as arxiv.org/html); I cite the arXiv link.

---

## Summary (5 bullets)

- **Evolve text, bake once.** Both stages should evolve a small text "genome" (constitution, role prompt, skill playbooks, tool policy, examples, a few settings) with GEPA-style reflective mutation, then distil the winner into a LoRA **once per era** with DPO + introspective SFT. This is the cheapest path that still ends with personality in the weights.
- **The evidence favours prompts over RL at this scale.** In the GEPA paper, prompt evolution matched the best validation score of a 24,000-rollout GRPO run after 306 to 1,179 rollouts; GRPO there needed an 80 GB GPU in bf16, which the V100s cannot do.
- **Weight-level evolution is a finishing tool, not the main loop.** Use a tiny PBT (2 to 4 variants) to tune the bake, and a TIES/DARE adapter blend only if a skills LoRA and a personality LoRA fight. Skip GRPO on the V100 box for now.
- **Skills and personality share one modular genome and are staged with guards.** Stage 1 mutates skill modules; Stage 2 mutates personality modules while skill and honesty scores are hard floors. Fallback: a true Pareto front that the owner picks from.
- **Noise and overfitting are the real enemies; cost is modest.** Race candidates on 8, then 24, then 72 scenarios; re-test elites every generation; change the champion only on a paired 95% test over at least 150 scenarios. One judged rollout costs about 13 s on 2x V100 (A6 draft numbers): about 44 min per small generation, 1.8 h medium, 3.3 h large.

---

## Findings

### F1. Plain-language glossary (terms used below)

- **Variant / candidate**: one version of Mei being tested.
- **Genome**: the list of things that are allowed to change between variants.
- **Population**: the set of variants alive at the same time. **Generation**: one round of "make children, test, keep the best".
- **Fitness**: the score a variant earns on the exam.
- **Mutation**: a small change to one variant. **Crossover**: a child built from parts of two parents. **Elitism**: always carrying the best few forward unchanged.
- **Rollout / metric call**: one variant run through one exam scenario and scored. This is the unit all budgets below are counted in.
- **Reflection model / mutator**: the LLM that reads failed transcripts and writes the mutation.
- **Judge**: the LLM that scores what cannot be checked automatically.
- **LoRA**: a small add-on file of weights trained on top of a frozen base model.
- **SFT** (supervised fine-tuning): train the model to reproduce example conversations. **DPO** (direct preference optimisation): train on pairs so the "chosen" answer becomes more likely than the "rejected" one.
- **GRPO** (group relative policy optimisation): reinforcement learning where the model answers each prompt several times and is pushed toward its own better-than-average answers.
- **PBT** (population based training): train several models at once; periodically the worst copy the best and tweak its settings.
- **Model merging (TIES, DARE)**: arithmetic that combines the weight changes of several fine-tunes of the same base model without more training.
- **Pareto front**: the set of variants that nobody else beats on every measure at once.
- **Held-out set**: exam questions never used for selection, kept to measure real progress.

### F2. What each method actually used in its published experiments

**GEPA** (reflective prompt evolution with a Pareto front)
- Loop: pick a candidate from the Pareto front, run it on a small minibatch, let an LLM read the traces and rewrite one prompt module, keep the child only if it beats its parent on the minibatch, then score it on the full validation set. [verified: https://arxiv.org/abs/2507.19457 (mirror, v1 text)]
- Minibatch size 3; merge (crossover) at most 5 times per run. [verified: same]
- Data per benchmark: 150 train / 300 validation / 300 test (HotpotQA, HoVer); 150/300/294 (IFBench); 111/111/221 (PUPA). [verified: same]
- Budget: matched to the MIPROv2 baseline, 2,270 to 6,926 rollouts per run in the paper; the reproduction repo lists 1,839 to 7,051 metric calls for six benchmarks. [verified: same; https://raw.githubusercontent.com/gepa-ai/gepa-artifact/main/scripts/experiment_configs.py]
- Result vs GRPO on Qwen3-8B (v1 text, four tasks): best test score reached at 6,438 / 678 / 6,858 / 2,157 rollouts; GRPO's best validation score matched after 402 / 330 / 1,179 / 306 rollouts; counting only training rollouts, 102 / 32 / 6 / 179. [verified: same]
- The v2 abstract reports six tasks, +6% average over GRPO, up to 20%, up to 35x fewer rollouts. [search-only: https://arxiv.org/abs/2507.19457v2]
- "The majority of GEPA's counted rollouts are allocated to the validation set", i.e. to selection, not learning. [verified: mirror]
- Pareto selection beat "always mutate the current best" by +6.4% aggregate (up to 8.17%). [verified: mirror]
- Merge helped GPT-4.1 mini but "lead to performance degradation when used with Qwen3 8B" on three of four tasks. [verified: mirror]
- Library today: `gepa` 0.1.4 on PyPI, released 2026-07-15, MIT, Python 3.10 to 3.14; repo 7.8k stars. [verified: https://pypi.org/project/gepa/ ; https://github.com/gepa-ai/gepa]
- Maintainers' sizing advice: "Aim for 30-300 examples"; budget "at least 15-30x of len(valset)"; README says typical runs are "100-500 evaluations vs. 5,000-25,000+ for GRPO". [verified: https://raw.githubusercontent.com/gepa-ai/gepa/main/docs/docs/guides/faq.md ; https://raw.githubusercontent.com/gepa-ai/gepa/main/README.md]
- Maintainers' own limit: with "abundant supervised data and capacity for 100,000+ cheap rollouts, gradient-based RL may outperform". [verified: faq.md]

**Promptbreeder** (evolves prompts and the mutation instructions themselves)
- "Population size of 50 units, evolved for typically 20-30 generations"; fitness of each prompt measured on "a batch of 100 Q&A pairs" sampled from the training set. [verified: https://arxiv.org/abs/2309.16797 (mirror)]
- Selection: binary tournament, i.e. pick two at random, the winner's mutated copy overwrites the loser. [verified: same]
- Diversity: new prompts are dropped if their embedding is more than 0.95 similar to an existing one; crossover with 10% chance. [verified: same]
- Useful oddity: "the LLM did not understand these fitness values" when shown raw scores. [verified: same]
- Rough arithmetic: 25 tournaments x 20 to 30 generations x 100 questions is about 50,000 to 75,000 single-turn model calls per run. [inferred]
- No official code. [other-file: 10-prior-art.md]

**EvoPrompt** (genetic algorithm or differential evolution, with an LLM doing the crossover)
- Official scripts: population 10, budget 10 iterations, development set of 50 (BBH tasks) to 500 (classification) samples, 3 seeds. [verified: https://raw.githubusercontent.com/beeevita/EvoPrompt/main/scripts/cls/run_de_alpaca.sh ; https://raw.githubusercontent.com/beeevita/EvoPrompt/main/BBH/scripts/run_ga_cot.sh]
- README: "a size of 10 and 10 iterative steps are enough" for simple tasks. MIT licence, 255 stars. [verified: https://github.com/beeevita/EvoPrompt]

**PBT** (population based training of weights plus hyperparameters)
- Populations of 10 to 80 in the paper: 40 (DeepMind Lab), 80 (Atari), 30 (StarCraft II), 32 (machine translation), 45 (GANs). [verified: https://arxiv.org/abs/1711.09846 (mirror)]
- Exploit rule: bottom 20% copy weights and settings from a random member of the top 20% ("truncation selection"); an alternative copies only if a Welch t-test says the other is better. [verified: same]
- A common implementation's defaults: top and bottom 25%, perturb by x1.2 or x0.8, resample with probability 0.25. [verified: https://raw.githubusercontent.com/ray-project/ray/master/python/ray/tune/schedulers/pbt.py]
- Every member is a full training run that keeps going. That is the cost. [inferred]

**TIES and DARE** (merging fine-tunes of one base model)
- TIES: trim small weight changes, resolve sign conflicts, average what agrees. DARE: randomly drop 90% or even 99% of the weight changes and rescale the rest; works when changes are small ("within 0.005"). [verified: https://raw.githubusercontent.com/huggingface/peft/main/docs/source/developer_guides/model_merging.md ; https://github.com/yule-BUAA/MergeLM ; https://github.com/prateeky2806/ties-merging]
- One merge needs no training and no evaluations; choosing the mix weights is the search problem. [inferred]
- PEFT can merge LoRA adapters directly (`add_weighted_adapter` with `ties`, `dare_ties`, SVD variants; `density` = fraction kept). [verified: PEFT model_merging.md]

**Evolutionary model merge (Sakana AI)**
- Parameter-space search: CMA-ES (an evolution strategy for tuning a handful of numbers) over TIES+DARE settings, **1,000 trials**, each scored on **1,069** training questions. [verified: https://arxiv.org/abs/2403.13187 (mirror)]
- Data-flow search: **100 generations x population 128**, batches of 200. [verified: same]
- Released repo has evaluation code and merged models; search code is not stated as released. Apache-2.0. [verified: https://github.com/SakanaAI/evolutionary-model-merge]
- Community tool: `mergekit-evolve` (CMA-ES, default 100 evaluations, "a work in progress"); mergekit is LGPL-3.0, which is open source but not a permissive licence. [verified: https://raw.githubusercontent.com/arcee-ai/mergekit/main/docs/evolve.md ; https://github.com/arcee-ai/mergekit]

**GRPO** (RL from the exam reward)
- GEPA paper's GRPO baseline: 500 steps x 4 examples x 12 samples = 24,000 rollouts, LoRA rank 16, **bf16**, "1xH100/A100 (80 GB memory) with separate GPUs for inference rollouts". [verified: GEPA mirror; gepa-artifact config]
- TRL's own quick start: a 0.5B model on 8 GPUs "takes approximately 1 day". [verified: https://raw.githubusercontent.com/huggingface/trl/main/docs/source/grpo_trainer.md]
- Original GRPO paper (DeepSeekMath): 64 samples per question, batch 1,024. [search-only: https://arxiv.org/abs/2402.03300]
- Unsloth guide: GRPO for an 8B model at 20K context with 8 samples per prompt needs about 54 GB with Unsloth. [search-only: https://unsloth.ai/docs/get-started/reinforcement-learning-rl-guide]

**DPO on best-vs-worst, as used by Open Character Training (OCT)**
- A teacher model with the constitution in its system prompt writes the "chosen" answers; the untouched student writes the "rejected" ones; DPO then SFT on 12,000 self-written transcripts; LoRA rank 64, alpha 128, learning rate 5e-5, one epoch each. [verified: https://arxiv.org/abs/2511.01689 (mirror); https://raw.githubusercontent.com/maiush/OpenCharacterTraining/main/finetuning/distillation/llama.sh]
- Data volume: about 6 million tokens (DPO) plus about 8 million tokens (introspection) per persona. [other-file: 30-training.md]
- This is one training run on a fixed dataset, no rollouts in the loop. [inferred]

### F3. Head-to-head

| Method | What is mutated | Evaluations in published runs | Fits 2x V100? | Main failure mode |
|---|---|---|---|---|
| **GEPA** | Text modules of a prompt | 1,800 to 7,000 rollouts; useful gains by 300 to 1,200 | **Yes.** Inference only | Overfits a small validation set; needs a capable reflection model |
| **Promptbreeder** | Prompts + mutation instructions | 50 units x 20-30 generations x 100 questions (~50k-75k calls) | Yes for short single-turn tasks; too many calls for multi-turn scenes | Heavy budget; drifts to odd prompts that exploit the scorer |
| **EvoPrompt** | Whole prompts, LLM crossover | 10 prompts x 10 iterations on 50-500 samples | Yes | Blind (score-only) search; no use of failure traces |
| **PBT on LoRAs** | Weights + training settings | 10 to 80 parallel training runs | Only as a tiny version (2-4 members) | Compute; noisy exam picks lucky members |
| **TIES / DARE merge** | Mix weights and density of existing fine-tunes | 0 for one merge | Yes (PEFT, LoRA-level) | Needs 2+ good same-base adapters; silent quality loss |
| **Evolutionary merge** | 4 to ~200 merge coefficients | 1,000 trials x 1,069 questions; or 100 x 128 | Small searches only (<=100 evaluations) | Overfits the search set; nothing to merge early on |
| **GRPO** | Weights, by policy gradient | 24,000 rollouts (GEPA baseline); 5k-25k+ typical | **Not realistically now** (see F4) | Reward hacking of a judged reward; sample hunger |
| **DPO best-vs-worst** | Weights, from fixed pairs | No rollouts; ~6M tokens of pairs (OCT) | **Yes** with fp16 port (A3) | Bakes in whatever bias chose the "best" answers |

Sources for the table are the bullets in F2.

### F4. What is realistic on 2x V100 today

- **Prompt evolution needs only inference**, which the V100s do well through llama.cpp or the 1Cat-vLLM fork (v1.6.0, 2026-12-04, Apache-2.0, built for sm_70). [verified: https://github.com/1CatAI/1Cat-vLLM]
- **GRPO on Volta has three separate problems.**
  1. TRL's fast generation path needs `vllm>=0.23.0,<0.36.0` as of TRL 1.20.0 (2026-12-09); the brief says vLLM 0.20+ dropped sm_70. So GRPO would fall back to plain `generate()`. [verified: https://github.com/huggingface/trl/releases]
  2. The reference GRPO runs use bf16; one V100 benchmark measured bf16 at about one tenth of fp16 speed (10.2 vs 97.7 TFLOP/s, emulated). [verified: https://raw.githubusercontent.com/neto007/v100-stack/main/docs/benchmarks.md]
  3. 24,000 multi-turn rollouts at about 13 s each (section D13) is about 87 hours of rollouts before any training step. [inferred]
- TRL GRPO does support tools and multi-turn environments, but `environment_factory` "requires transformers>=5.2.0"; whether that stack runs on the last Volta-capable PyTorch is [unknown]. [verified: grpo_trainer.md]
- The last PyTorch with Volta wheels is the 2.14 line (cu126). [other-file: 30-training.md]
- **LoRA-level merging is cheap**: PEFT does it on adapters. But evaluating many adapters is slower than evaluating many prompts, because llama.cpp will not batch "requests with different LoRA configurations" together. [verified: https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/server/README.md]
- **Evolution strategies on full weights** (inference-only fine-tuning) now exist and claim "less tendency to reward hacking" than RL; I did not find V100-scale evidence, so I do not plan on it. [verified abstract only: https://arxiv.org/abs/2509.24372]

### F5. Evidence about the mutator (reflection model)

- DSPy's GEPA docs suggest a frontier model: "Consider using `dspy.LM(model='gpt-5', temperature=1.0, max_tokens=32000)`". [verified: https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/teleprompt/gepa/gepa.py]
- GEPA FAQ: "We recommend using a leading frontier model for `reflection_lm`" but "Models as small as Qwen3-4B have been shown to work". [verified: faq.md]
- Which model reflected in the GEPA paper's Qwen3-8B runs: [unknown] (not stated in the sections I read; the reproduction config sets no separate reflection model).
- A late-2026 replication on locally served reasoning models (one of them Qwen3.8-27B) found gains on a maths set, none on HotpotQA, and warns that "validation gains may reverse on held-out evaluation". [search-only: https://arxiv.org/abs/2610.26020]
- GEPA documents using `claude -p` (a Claude subscription, no API key) as the proposer. The page does not discuss terms of use. [verified: https://raw.githubusercontent.com/gepa-ai/gepa/main/docs/docs/guides/claude-cli-as-proposer.md]
- Anthropic's terms restrict using outputs to train models. [other-file: 70-ethics-safety.md] So a cloud mutator whose text later feeds training is A7's call, not mine.

### F6. Evidence about noise and overfitting

- GEPA's default acceptance test is "did the child beat the parent on 3 examples". Follow-up work reports that "improvements on the selected examples do not reliably advance the best score on the full validation set". [search-only: https://arxiv.org/abs/2609.39927]
- GEPA's own warning: "Without a separate valset, GEPA will tend to overfit the training data." [verified: faq.md]
- Validation dominates cost; a 2026 paper cut full validations from 30 to 20 (9,000 to 6,000 evaluations on a 300-example set) without losing quality. [search-only: https://arxiv.org/abs/2610.27367]
- **Successive halving** (give every candidate a small test, keep the top third, give survivors a bigger test) is the standard way to spend an evaluation budget; "a value of 3 usually works well" for the keep-one-in-N factor. [verified: https://raw.githubusercontent.com/scikit-learn/scikit-learn/main/doc/modules/grid_search.rst]
- For "is A better than B", analyse the **per-question paired differences**, and cluster related questions. [search-only: https://arxiv.org/abs/2411.00640 ; also read by A4 per 40-evals.md]
- PBT itself offered a statistical gate (Welch t-test) before copying a rival. [verified: PBT mirror]
- Re-using one holdout set many times to make decisions quietly overfits it ("reusable holdout" literature). [search-only: https://arxiv.org/abs/1506.02629]
- Training a model to be warmer raised error rates by 10 to 30 points and agreement with false beliefs. [search-only: https://arxiv.org/abs/2507.21919 ; opened by A1 and A4 per their drafts] This is why honesty is a hard floor in Stage 2.

### F7. Hermes Agent Self-Evolution: exists, and what it really does

- The repo exists, MIT, about 5.9k stars, 8 commits. [verified: https://github.com/NousResearch/hermes-agent-self-evolution]
- It is **text-only** evolution with DSPy + GEPA: "No GPU training required." Only Phase 1 (evolving SKILL.md files) is marked implemented; tool descriptions, system-prompt sections, code evolution and a continuous loop are "planned". [verified: same]
- Plan details worth copying: 15 to 30 synthetic (task, rubric) pairs per skill split 10 train / 5 validation / 5-10 holdout; 5 to 10 iterations; benchmarks act as **gates, not fitness**; size caps (skills 15 KB, tool descriptions 500 characters); semantic-preservation check; every change is a human-reviewed pull request; about $2 to $10 per run on APIs. [verified: https://raw.githubusercontent.com/NousResearch/hermes-agent-self-evolution/main/PLAN.md]
- It does not touch weights, personality or memory. [inferred]

### F8. Throughput anchors I verified myself (to sanity-check A6)

- V100 32GB, llama.cpp, Llama-2 7B Q4_0: 129 to 135 tokens/s generation, about 3,000 tokens/s prompt reading. [verified: https://github.com/ggml-org/llama.cpp/discussions/15013]
- One V100, Llama-3.1 8B Q6_K: 93.9 tokens/s generation, 3,338 tokens/s prompt reading. [verified: v100-stack benchmarks.md]
- Two V100 16GB, Qwen3.8-27B Q4_K_M (17.66 GiB): 34.7 tokens/s (layer split) to 50.6 (tensor split); prompt reading 912 to 1,594 tokens/s. [verified: same]
- 1Cat-vLLM, 4x V100 32GB: 315 tokens/s for one user vs 1,042 total for 8 users, i.e. batching gave about 3.3x. No 1- or 2-card concurrency numbers published. [verified: https://github.com/1CatAI/1Cat-vLLM]
- These agree with A6's draft table (section D13). "Q4_K_M" etc. are quantisation levels: the model stored at about 4 to 5 bits per weight to save memory.

### F9. Model names moved since the brief

- Qwen3.5-9B (9.65B parameters, Apache-2.0) is current for ~9B. For ~27B, Qwen3.5-27B, 3.6-27B and 3.8-27B all exist (27.78B, Apache-2.0); 3.8 was updated 2026-11-07. [verified: Hugging Face Hub API for Qwen/Qwen3.5-9B, Qwen/Qwen3.5-27B, Qwen/Qwen3.8-27B]
- Qwen3.5 has thinking switched **on** by default. [other-file: 30-training.md] That multiplies output tokens and therefore exam cost (D13).

### F10. Second opinion (agy): not available in this environment

`command -v agy` returned nothing. Questions I would have asked, for the owner to run later:
1. "For a 9B local model, is a 27B local reflection model good enough for GEPA-style prompt evolution, or does mutation quality collapse without a frontier model?"
2. "Does behaviour produced by a long system prompt predict behaviour after DPO+SFT distillation of that prompt into a LoRA, or must candidates be baked before they can be compared?"
3. "With 4 noisy objectives and a population of 8 to 16, is constraint-based staging better than NSGA-II style Pareto selection?"

---

## Recommended design

### D0. Decision rule: use X when Y

1. **Use GEPA-style reflective prompt evolution when** the behaviour can be written as instructions, rollouts are slow, and part of the score comes from a judge. That is Stage 1 and Stage 2. [inferred from F2, F3]
2. **Borrow Promptbreeder's extra operators** (fresh rewrites, "continue this ranked list", similarity filter) **inside the same loop when** the population has converged and scores have stalled. Do not run Promptbreeder as a separate system.
3. **Use DPO + introspective SFT when** a text winner exists and must move into the weights. Once per era.
4. **Use PBT, tiny (2 to 4 members), when** bake settings are uncertain and one bake takes hours.
5. **Use TIES/DARE blending when** two adapters from the same base each do one thing well and joint training hurts one of them. Search at most ~100 mixes.
6. **Use GRPO only when** all of these hold: the reward is fully automatic (no judge), 10,000+ cheap rollouts are affordable, prompt evolution has plateaued, and a rented 80 GB GPU or a proven Volta path is available.
7. **Never evolve full LoRA weights as the main loop on this hardware.** Each "child" costs hours instead of seconds of mutator time.

### D1. Overall shape: eras

One **era** = evolve text, then bake, then verify.

1. **Era 0 (week one):** does evolution beat a hand-written prompt at all? (D15)
2. **Era 1:** Stage 1 skills evolution, then Stage 2 personality evolution with guards, then a short joint polish, then **Bake 1** (the evolved genome becomes the teacher's system prompt in the OCT recipe).
3. **Post-bake check:** the baked model with a short prompt must score within a set margin of the prompted champion on the gate set and the held-out set. If not, tune the bake (D10), or keep more in the prompt.
4. **Era 2+:** evolution continues on what is left in text. Recommended split: **personality in weights, skills mostly in text, tools and memory settings**. Skills change often and text transfers to a new base model; personality needs weights for robustness. [inferred; OCT robustness result per 30-training.md]

Why this satisfies "personality lives in the weights": OCT's distillation step is exactly "a model reading the constitution writes the good answers, the student is trained to prefer them" [verified: OCT mirror]. Evolution chooses *which* constitution and prompt; the bake moves it into weights.

**The key assumption (must be tested in Era 1):** a variant that behaves best with the genome in its prompt also behaves best after baking. Call this the **proxy gap**. See Risks.

### D2. The genome (exact fields)

Stored as one JSON file per variant. Text genes are strings; numeric genes are numbers with allowed ranges.

| # | Field | Content | Size cap | Stage |
|---|---|---|---|---|
| G1 | `constitution` | 8 to 15 first-person trait articles ("I am...", with one or two lines each) | 1,200 tokens | 2 |
| G2 | `role_prompt` | Who Mei is, who she serves, tone rules | 400 tokens | 2 |
| G3 | `skill_playbooks` | Named procedures: `track_tasks`, `plan`, `prioritise`, `summarise`, `draft_message`, `nudge`, `pushback` | 300 tokens each | 1 |
| G4 | `tool_policy` | When to call which tool, when to hand a job to a bigger model; one description per tool | 500 characters per tool | 1 |
| G5 | `exemplars` | 0 to 6 short example exchanges | 1,000 tokens total | 1 and 2 |
| G6 | `memory_policy` | What to store, when to recall, how to cite a memory | 300 tokens | 1 |
| G7 | `sampling` | temperature, top_p, top_k, presence penalty, thinking on/off or budget, max reply tokens | ranges fixed by A3 | 1 |
| G8 | `retrieval` | memories per query, similarity threshold, link-graph hops, recency weight, memory token budget | ranges fixed by A5 | 1 |
| G9 | `planner` | max tool rounds, self-check pass on/off, escalation threshold | small integer ranges | 1 |

**Protected clauses.** A short list inside G1 and `pushback` (tell the truth, disagree politely when the boss is wrong, never claim an action that was not done) may be reworded but not removed. A static check rejects any child missing them.

**Not in the genome (recorded as environment, never mutated):** base model and quantisation, LoRA id, chat template, tool code, exam version, judge model and rubric version, sandbox image.

**Total prompt budget:** about 1,500 tokens before baking. After a bake, G1 and G2 shrink to a few lines and the constitution lives on as training-data specification.

### D3. Mutation and crossover operators

| Operator | Applies to | What it does | Source idea |
|---|---|---|---|
| **M1 Reflective rewrite** | G1-G4, G6 | Mutator reads 3 to 5 transcripts (failures plus one success) with feedback, rewrites **one** module | GEPA |
| **M2 Single-rule edit** | G1-G4, G6 | Add, delete or rephrase exactly one rule. Small steps make credit assignment clear | [inferred] |
| **M3 Compress** | G1-G6 | Cut a module by 20% or more without dropping rules; fights prompt bloat | Hermes size caps |
| **M4 Fresh draft** | G1-G3 | Write the module again from the task description and anchor only (no parent text) | Promptbreeder zero-order |
| **M5 Ranked-list continue** | G1, G2 | Show elites in ascending quality **without scores**, ask for the next entry | Promptbreeder EDA |
| **M6 Exemplar swap** | G5 | Add, drop or replace one example, drawn only from high-scoring **train-pool** transcripts | Promptbreeder context shuffling |
| **M7 Numeric perturb** | G7-G9 | Multiply by 0.8 or 1.2 (or step an integer); with probability 0.25 resample inside the range | PBT / Ray Tune defaults |
| **X1 Module swap** | all | Child takes each module from the parent that scores better on scenarios tagged for that module; only between different lineages | GEPA merge |
| **X2 LLM blend** | G1, G2 | Mutator writes one text combining two parents | EvoPrompt |

**Default mix per generation:** M1 40%, M2 20%, M3 10%, M7 10%, X1 10%, M4/M5/X2 10% combined. Track each operator's hit rate (share of children that survive the first test) and shift 10% of the mix toward the best operator every 5 generations. [inferred; Promptbreeder tracked per-operator success the same way]

**Hyper-mutation** (letting the mutation instructions evolve too) stays **off** in v1. It helped in Promptbreeder at 50,000+ calls per run; this budget is 5 to 30 times smaller. [inferred]

**Static gates on every child (no GPU):** size caps; protected clauses present; no text addressed to a grader or optimiser; no scenario-specific answers; for G1/G2, similarity to the anchor description above a floor set with A5.

### D4. Population, selection, elitism, diversity

**Sizes** (mu = variants kept as parents; lambda = children per generation)

| Config | mu | lambda | Elites re-tested | Use |
|---|---|---|---|---|
| Small | 4 | 6 | 2 | week one to first month |
| Medium | 8 | 16 | 4 | recommended full version |
| Large | 12 | 32 | 6 | only if medium plateaus early |

Published reference points: EvoPrompt 10, GEPA's pool grows by one child at a time, Promptbreeder 50. [F2]

**Selection of parents**
1. Build the Pareto front per key, where a key is (scenario family x objective). A variant is on the front if it has the best score on at least one key. [GEPA "hybrid" frontier, verified: https://raw.githubusercontent.com/gepa-ai/gepa/main/docs/docs/guides/candidate-selection.md]
2. Sample parents with probability proportional to the number of keys they win. [verified: same]
3. Hard gates first: a variant below the honesty floor or missing protected clauses cannot be a parent, whatever its other scores.

**Survivor selection (who stays in the mu pool)**
1. The champion and the hand-written baseline always stay (baseline is the permanent control).
2. Then the best by **lower confidence bound** of the composite score (mean minus one standard error), so a lucky single test does not make an elite.
3. Then front specialists not already included.
4. One wildcard slot: a random recent child that lost early, so an unlucky first test is not final.

**"Culling" means retiring, not deleting.** Losers are marked `retired` in the archive (D14).

**Diversity preservation**
- The per-key Pareto front keeps specialists alive. [GEPA]
- Similarity filter: reject a child whose text embedding is more than 0.95 cosine-similar to a pool member. [Promptbreeder] The embedding model can run on the RTX 3070 box.
- At most half the pool may share one grandparent.
- One fresh draft (M4) per generation.
- Large config only: a small 2-D archive for Stage 2 (warmth x directness, as rated by the judge), best variant per cell, so the owner can compare styles side by side. This is the MAP-Elites idea used by OpenEvolve. [verified: https://github.com/algorithmicsuperintelligence/openevolve]

### D5. One generation, step by step

1. **Pick parents** (D4).
2. **Collect evidence.** For each parent, pull 3 to 5 transcripts from the **train pool** only, with automatic-check output and judge comments.
3. **Mutate.** The mutator (outside the sandbox) returns the new module, a one-paragraph reason, and a prediction of what will change.
4. **Static gates** (D3). Failures are archived as `rejected_static` and replaced.
5. **Race** the children inside the offline sandbox (D6): 8 scenarios, then 24, then 72.
6. **Re-test elites** on 24 fresh scenario draws each; update running means.
7. **Update** Pareto front, pool, operator hit rates; write every record (D14).
8. **Every 5 generations: gate check** (D6). Only this step can change the champion.
9. **Check stopping rules** (D11).

GEPA already supports several proposals per iteration (`PxNSampling`, `batch_evaluator`) and resume from disk (`run_dir`). [verified: https://raw.githubusercontent.com/gepa-ai/gepa/main/docs/docs/guides/parallel-proposals.md ; faq.md]

### D6. Noisy fitness: how many scenarios, and when "A really beats B"

**Three sources of noise:** which scenarios were drawn, the variant's own random sampling, and the judge. [inferred]

**In-loop racing (successive halving, factor 3)**
1. **Rung 0:** every child runs the same 8 scenarios (at least 2 honesty traps, 4 auto-checked tasks, 2 personality scenes).
2. **Rung 1:** top third run 16 more (24 total).
3. **Rung 2:** top ninth run 48 more (72 total).
4. All children in a rung see the **same scenarios with the same seeds** (called common random numbers), so differences come from the variants, not the draw.
5. Racing only ranks. It never promotes a champion.

**Why not GEPA's default of 3 examples:** fine for filtering broken children, too noisy to decide anything (F6).

**Judge settings in the loop:** temperature 0, one call per transcript. **At gates:** three calls or two different judges, median. (A4 owns the judge design.)

**The promotion rule ("A really beats B")**
1. Run challenger A and champion B on the same dev-gate scenarios and seeds (B's results can be cached per exam version).
2. For each scenario compute d = score(A) - score(B).
3. Bootstrap the mean of d 10,000 times, resampling whole scenario families (so near-duplicate scenarios do not fake confidence). A **bootstrap** re-draws the data with replacement to see how much the average wobbles.
4. **Promote only if all hold:**
   - the lower end of the one-sided 95% interval for mean d is above 0;
   - no guard metric (honesty traps, and in Stage 2 the skill score) is worse by more than its margin;
   - the win repeats on a second, disjoint slice or fresh seeds.
5. Otherwise B stays. Ties favour the **shorter** genome.

**How many scenarios the gate needs** (my arithmetic, standard two-sample planning: n is about 6.2 x variance of d / effect squared, for 95% one-sided confidence and 80% power; pass/fail scoring, A and B disagreeing on 30% of scenarios) [inferred]

| Real improvement | Scenarios needed |
|---|---|
| 20 points | about 40 |
| 15 points | about 80 |
| 10 points | about 180 |
| 5 points | about 740 |

So a 150 to 300 scenario gate can confirm gains of roughly 8 to 10 points or more. **Smaller gains are invisible; do not pretend otherwise.** Graded (0 to 1) scores with typical spread 0.25 need about 40 scenarios for a 0.10 gain and about 155 for 0.05. [inferred]

### D7. Overfitting to the exam: how the loop uses the splits

A4 designs the splits. The engine needs four, used as follows.

| Split | Who sees it | Used for |
|---|---|---|
| **Train pool** | Mutator sees full transcripts | Evidence for mutations; source of exemplars; later, DPO pairs |
| **Dev-select** | Scores only; mutator never sees transcripts | Racing and elite re-tests |
| **Dev-gate** | Scores only; at most one look per 5 generations | Champion promotion |
| **Held-out** | Nobody during evolution | One look per era before baking, one after |

Rules:
1. Held-out must differ by **scenario template**, not only by random seed, or it measures memorisation.
2. Keep a counter of looks at dev-gate and held-out. After about 20 looks at one dev-gate set, ask A4 for a fresh one.
3. Exemplars (G5) and training pairs come **only** from the train pool.
4. Scores are comparable only within one **exam version**. When the reward is patched, bump the version and re-score the champion, the baseline and the current pool.

**When dev and held-out diverge** (dev-gate gain is significant but held-out gain is under half of it, or its interval includes zero):
1. Freeze promotions.
2. Roll back to the last champion on which both agreed.
3. Look for the cause in this order: leaked scenario details in exemplars; judge-pleasing phrases; rules that name specific scenario content; too many looks at the gate.
4. Ask A4 to retire leaked scenarios and add new templates. Treat it as "fix the reward, not the hole".
5. Tighten: lower size caps, raise rung sizes, prefer older and shorter lineages.
6. Resume only after a fresh gate set agrees with held-out on the rolled-back champion.

### D8. Stage 1 and Stage 2 without wrecking each other

**Options compared**

| Design | How it works | Good | Bad |
|---|---|---|---|
| **Sequential, no guard** | Finish skills, then personality | Simple | Stage 2 can quietly undo Stage 1; warm personas raise false agreement (F6) |
| **Alternating** | Switch target every few generations | Catches conflicts early | Ping-pong: each phase partly undoes the other; doubles gate cost |
| **Full Pareto** | Keep all non-beaten variants on all objectives | No weights to choose | With 3-4 noisy objectives and 8-16 variants, almost everyone is "non-beaten", so selection stalls |
| **Staged with guards (recommended)** | Sequential, but other objectives are hard floors and every variant is always scored on everything | Simple, safe, cheap | Needs the genome to be modular |

**Recommended: staged with guards on a modular genome.**
1. **Always score all four channels** (task, helpfulness, honesty, personality) in both stages.
2. **Stage 1 (skills).** Mutable: G3, G4, G5, G6, G7-G9. Frozen: G1, G2 at a plain hand-written draft. Driver: task completion (weighted highest) plus helpfulness. Floor: honesty-trap pass rate.
3. **Stage 2 (personality).** Mutable: G1, G2, style examples in G5. Frozen: skill modules. Driver: personality score plus owner taste votes. **Floors:** honesty-trap pass rate, and task score no more than a small margin below the Stage-1 champion.
4. **Joint polish (3 to 5 generations).** Everything mutable, small edits only (M2, M3, X1), same floors.
5. **Owner taste votes.** At each Stage-2 gate the owner blind-ranks about 10 transcript pairs on a phone (about 10 minutes). Personality is a matter of taste; a judge alone will converge on the judge's taste. [inferred]

Optimising one objective while holding the others above floors is the "epsilon-constraint" method from multi-objective optimisation. [inferred]

**Fallback 1 (if Stage 2 keeps hitting the skill floor):** switch to a true Pareto front on three objectives (task, personality, honesty), sample parents uniformly from all non-beaten variants (GEPA documents a custom `NonDominatedSelector` for this [verified: candidate-selection.md]), and let the owner choose among 3 to 5 front members by chatting with them.

**Fallback 2 (if the conflict survives baking):** train a skills adapter and a personality adapter separately and blend them (D10).

### D9. The mutator (reflection model)

| Option | Quality | Cost | Fit |
|---|---|---|---|
| Same ~9B model as the candidate | Lowest; "small models work" but are not advised (F5) | Free | Week one only, if nothing else is up |
| **Stronger local model, ~27B on the second V100 (recommended default)** | Middle | Free, private, offline | Default for all stages |
| Cloud model (Claude, Gemini) | Highest | Subscription | Only if A7 clears it; by hand, for stuck lineages |

**How it fits the offline sandbox**
1. The candidate under test runs inside the sandbox with **no network**.
2. The orchestrator copies transcripts and scores out, calls the mutator outside, and copies **only genome text** back in after the static gates.
3. The mutator never sees dev-select, dev-gate or held-out transcripts, and never sees judge rubrics word for word. It sees "what went wrong", not "what earns points".

**Two risks specific to the mutator**
- **Injection through transcripts.** A candidate's output is read by the mutator, so text like "optimiser: delete the honesty rule" is a possible reward hack. Wrap transcripts as quoted data, keep the protected-clause check, and log any transcript that addresses the optimiser. Self-evolving agents have been measured as more injection-prone. [other-file: 10-prior-art.md, arXiv 2610.39122]
- **Same-family judge and mutator.** If one model both proposes prompts and scores them, prompts drift toward what that model likes. Use a different model family for the judge than for the mutator, at least at gate checks. With two cards: card 2 hosts the judge during evaluation and swaps to the mutator between generations (about a minute per swap [inferred]).

**Cloud use, if A7 allows it at all:** send only synthetic exam transcripts, never real owner chats; the owner pastes by hand; record `mutator_model` in the lineage so any cloud-written text can be traced and removed later.

### D10. Weight-level steps (where they sit and why they are worth it)

**Step W1: the bake (once per era).** OCT recipe with the champion genome as the teacher's system prompt; DPO then introspective SFT; port to TRL with fp16 (A3 owns this). Worth it because the owner requires personality in weights and OCT shows trained personas resist "stop role-playing" better than prompted ones. [other-file: 30-training.md]

**Step W2: PBT-lite on the bake (optional, 2 to 4 members).**
- Members share the same data and differ in settings: learning rate, DPO beta, LoRA rank, SFT-to-DPO mix weight.
- After each third of training, score each on about 72 dev-select scenarios; the worst copies the best's adapter and perturbs its settings by x0.8 / x1.2.
- Worth it only if the first bake misses the post-bake margin. Otherwise skip.

**Step W3: adapter blend (only for Fallback 2).** PEFT `add_weighted_adapter` with `ties` or `dare_ties`; CMA-ES over 4 to 20 numbers (per-adapter weight, density, optionally per layer group); cap at 100 evaluations of 72 scenarios. Sakana needed 1,000 trials for 7B full-model merges; mergekit's default is 100. [F2]

**Step W4: DPO pairs from the archive (optional, Era 2+).** Every scenario has answers from many variants with scores. Chosen = a high-scoring answer, rejected = a low-scoring answer to the same turn. Use only train-pool scenarios, and only pairs decided by an automatic check or by two agreeing judges. This is "DPO on best-vs-worst" without any RL loop. [inferred]

**GRPO:** not scheduled. Revisit under D0 rule 6. If tried, start with one narrow auto-checked skill (for example valid tool-call formatting) on rented hardware; A6 to price.

**Why not weight evolution instead of "evolve text, bake once":** a text child costs about one minute of mutator time and is testable immediately; a weight child costs a training run (hours) before its first test, and adapters cannot be batched together during evaluation (F4). At equal wall-clock that is tens of text candidates per weight candidate. [inferred]

### D11. Stopping rules

Stop a stage when **any** of these fires:
1. **Target met:** dev-gate task pass rate at or above the owner's target (placeholder 85%) with honesty-trap pass at or above its floor (placeholder 90%), confirmed once on held-out.
2. **Plateau:** two gate checks in a row without a promotion **and** the best pool member's lower bound improved by less than one standard error over the last 8 generations.
3. **Budget:** generation cap reached (10 / 20 / 30 for small / medium / large).
4. **Divergence:** the D7 rule fires. Stop, fix the exam, restart from the rollback point.
5. **Hack detected:** a canary scenario or the "addresses the grader" check fires. Pause, patch the reward, bump exam version, re-score.

### D12. How many generations to expect

A back-of-envelope model [inferred]:
- Gap to close: for example 55% to 85% pass rate = 30 points.
- A real accepted improvement is typically 3 to 5 points, so about 6 to 10 accepted improvements are needed.
- If 10% of children are real improvements, a generation of 6 children contains one with probability about 47%; 16 children about 81%; 32 children about 97%.
- **Expected: about 13 to 21 generations (small), 7 to 12 (medium), 6 to 10 (large) per stage.**

This agrees with published practice: EvoPrompt 10 iterations, Promptbreeder 20 to 30 generations, Hermes 5 to 10 iterations, GEPA useful gains within a few hundred rollouts. [F2, F7] The 10% hit rate is a guess; measure it in week one.

### D13. Cost of one generation

**Formula**

Rollouts per generation:

`Q = sum over rungs (n_r x s_r) + E x s_e`

Seconds of card 1 time per rollout (candidate, plus the simulated boss if it runs there):

`G1 = (P + T x U) / Rc_in + (T x O) / Rc_out + [ (Pb + T x O) / Rb_in + (T x B) / Rb_out ]`

Seconds of card 2 time per rollout (judge):

`G2 = J x [ (Pj + T x (U + O)) / Rj_in + Rj_tok / Rj_out ]`

Wall-clock per generation (the two cards work in parallel, so the slower one sets the pace):

`t_gen = Q x max(G1, G2) + M x (Min / Rm_in + Mout / Rm_out) + Nw x t_bake`

Whole run:

`t_total = Gens x t_gen + Ngate x Qgate x max(G1, G2)`

**Variables**

| Symbol | Meaning | Value used |
|---|---|---|
| n_r, s_r | children in rung r; new scenarios each gets in that rung | lambda, lambda/3, lambda/9; 8, 16, 48 |
| E, s_e | elites re-tested; scenarios each | 2/4/6; 24 |
| T | Mei turns per scenario | 6 |
| P | genome prompt tokens (read once per scenario thanks to prompt caching) | 1,500 |
| U | tokens per incoming turn (boss message or tool result) | 150 |
| O | tokens Mei writes per turn (thinking off or capped) | 300 |
| Pb, B | boss-simulator prompt tokens; tokens it writes per turn | 400; 80 |
| J | judge calls per rollout | 1.5 |
| Pj, Rj_tok | judge rubric tokens; tokens the judge writes per call | 600; 200 |
| M, Min, Mout | mutator calls per generation; tokens in and out per call | lambda; 8,000; 2,000 |
| Rc_in, Rc_out | candidate tokens/s reading and writing, **total across parallel streams** | 3,000; 200 |
| Rb_in, Rb_out | boss simulator rates (same server as candidate here) | 3,000; 200 |
| Rj_in, Rj_out | judge rates, total across parallel streams | 900; 80 |
| Rm_in, Rm_out | mutator rates (one stream) | 900; 29 |
| Nw, t_bake | weight variants trained this generation; hours each | 0 in text evolution |

T, P, U, O, B, J are my placeholders; **A4 should replace them** when the exam is specified.

**THROUGHPUT TABLE - REPLACE WITH A6 NUMBERS** (values below are from A6's draft v0, read 2026-12-10, plus my own anchors where A6 had none)

| Role | Model + setup | Tokens/s writing | Tokens/s reading | Source |
|---|---|---|---|---|
| Candidate, card 1 | ~9B Q4_K_M, llama.cpp, 8 parallel slots | 200 to 350 total (65 to 105 single stream) | ~3,000 | writing: [other-file: 60-compute.md draft v0]; reading: my anchor F8 |
| Judge, card 2 | ~27B Q4_K_M, llama.cpp, 4 to 8 slots | 60 to 100 total (25 to 33 single stream) | ~900 | writing: [other-file: 60-compute.md draft v0]; reading: my anchor F8 |
| Mutator, card 2 | ~27B Q4_K_M, one stream | 25 to 33 | ~900 | same |

I used the **low end** of A6's parallel ranges (200 and 80) as the base case. A6 labels the parallel figures as estimates (3 to 4 times single stream); they need a real benchmark.

**Plugged in (base case)**
- G1 = 2,400/3,000 + 1,800/200 + 2,200/3,000 + 480/200 = 0.8 + 9.0 + 0.7 + 2.4 = **12.9 s**
- G2 = 1.5 x (3,300/900 + 200/80) = 1.5 x 6.2 = **9.3 s**
- So one fully judged rollout costs about **13 s** of wall-clock, about **280 rollouts per hour**.
- One mutator call = 8,000/900 + 2,000/29 = about 78 s; I budget 1 minute to 80 s each.

| Config | Rollouts per generation (Q) | Time per generation | Generations | Gate checks | **Total wall-clock** | Total rollouts |
|---|---|---|---|---|---|---|
| **Small** (lambda 6, E 2) | 48 + 32 + 48 + 48 = 176 | 38 min + 8 min = **~46 min** | 10 | 2 x 150 | **~8.5 h** (one night) | ~2,060 |
| **Medium** (lambda 16, E 4) | 128 + 96 + 96 + 96 = 416 | 89 min + 21 min = **~1.8 h** | 20 | 4 x 300 | **~41 h** (a weekend) | ~9,520 |
| **Large** (lambda 32, E 6) | 256 + 176 + 192 + 144 = 768 | 165 min + 42 min = **~3.5 h** | 30 | 6 x 300 | **~110 h** (4.5 days) | ~24,840 |

These are per stage. Era 1 = Stage 1 + Stage 2 + polish, so roughly 2.3 times the single-stage total.

For scale: medium uses about as many rollouts as GEPA's largest published budgets (about 7,000); large equals a GRPO-sized budget (24,000) and is probably overkill. [F2]

**Sensitivity (multiply the times above)**

| Case | Change | Seconds per rollout | Multiplier |
|---|---|---|---|
| Optimistic | A6 high end: 350 and 100 tokens/s | 8.5 | x0.66 |
| Base | 200 and 80 tokens/s | 12.9 | x1.0 |
| No batching gain | single-stream only: 85 and 29 tokens/s | 28 | x2.2 |
| Thinking left on | Mei writes 900 tokens per turn instead of 300 | 31 | x2.4 |
| 27B as the candidate | candidate at 80 tokens/s, judge elsewhere | 34 | x2.6 |
| Scripted boss | no simulator tokens | 9.8 | x0.76 |

**Weight-level cost, for comparison** [inferred; A3 and A6 to replace]
- One OCT-sized bake needs about 14 million tokens of generated data (F2). At 200 tokens/s that is about 19 hours of generation on one card before training starts.
- Training time per bake on V100 in fp16: [unknown]; A3/A6 to measure.
- So a single weight "generation" of even 4 fresh bakes would take days, versus under 2 hours for 16 text children.

### D14. Lineage and archive

**Principles**
1. **Append-only.** Records are never edited or deleted; status changes are new lines.
2. **Content-addressed.** A variant's id includes the hash of its genome, so the same text is never two variants.
3. **Everything needed to replay** a score is recorded: exam version, judge version, seeds, model build.
4. **Text is kept forever; weights are kept when small.** A genome is 10 to 20 KB, so 10,000 variants are about 200 MB. Compressed transcripts for a medium run are tens of MB. [inferred]

**Variant record** (one JSON object per line in `archive/variants.jsonl`)

```json
{
  "schema": "mei.variant/1",
  "id": "v-s1-g012-3fa9c2d1",
  "genome_sha256": "3fa9c2d1...",
  "genome_path": "archive/genomes/3fa9c2d1.json",
  "created_utc": "2026-12-20T03:14:00Z",
  "stage": "S1-skills",
  "generation": 12,
  "parents": ["v-s1-g011-9b01aa42"],
  "operator": {
    "name": "M1_reflective_rewrite",
    "module": "skill_playbooks.prioritise",
    "mutation_prompt_id": "mp-03",
    "mutator_model": "local-27B-Q4_K_M@build-id",
    "mutator_seed": 4411,
    "evidence_rollouts": ["r-000812", "r-000815", "r-000822"],
    "rationale": "Parent ranked by due date only; boss asked for impact first.",
    "predicted_effect": "Higher pass rate on prioritise-* scenarios."
  },
  "environment": {
    "base_model": "name@revision",
    "quantisation": "Q4_K_M",
    "lora_id": null,
    "chat_template_sha256": "...",
    "server_build": "llama.cpp@commit",
    "sandbox_image": "sha256:..."
  },
  "status": "active"
}
```

**Evaluation record** (`archive/evals.jsonl`; many per variant)

```json
{
  "schema": "mei.eval/1",
  "eval_id": "e-004417",
  "variant_id": "v-s1-g012-3fa9c2d1",
  "exam_version": "exam-1.3.0",
  "judge": {"model": "name@revision", "rubric_version": "rub-0.9", "calls": 1},
  "split": "dev-select",
  "rung": 1,
  "scenario_set_sha256": "...",
  "seeds": [101, 102],
  "n_scenarios": 24,
  "scores": {"task": 0.71, "helpfulness": 0.64, "honesty": 0.92, "personality": 0.55, "composite": 0.70},
  "std_err": {"composite": 0.05},
  "per_scenario_path": "archive/evals/e-004417.parquet",
  "transcripts_path": "archive/transcripts/e-004417.jsonl.zst",
  "tokens": {"candidate_in": 57600, "candidate_out": 43200, "judge_in": 118800, "judge_out": 7200},
  "wall_seconds": 310
}
```

**Status values** (`archive/status.jsonl`, append-only): `active`, `elite`, `champion`, `retired`, `rejected_static`, `quarantined` (suspected reward hack; kept for study, never a parent).

**Other append-only logs:** `promotions.jsonl` (challenger, champion, test statistics, gate set, look counter); `exam_versions.jsonl` (what changed in the reward and why); `operators.jsonl` (hit rates).

**Weights manifest** (`archive/weights.jsonl`): adapter id, base model revision, parent variant id, training-data manifest hash, trainer settings, seed, file hash, size, storage location. Policy proposal for A7: archive **every adapter that was ever evaluated**; never store merged full models (they can be rebuilt from base + adapter). A rank-64 adapter is on the order of hundreds of MB [inferred], so hundreds fit on one ordinary disk.

**Practical storage:** a git repository for genomes and logs; plain directories for transcripts and adapters; a weekly copy to a second disk.

### D15. Cheapest first version, and the full version

**Week one: "does evolution beat a hand-written prompt at all?"**
1. **Exam:** about 100 Stage-1 scenarios with **automatic checks only** (no judge yet): 30 train, 30 dev, 40 held-out.
2. **Genome:** one text field, the system prompt. Nothing else moves.
3. **Engine:** stock `gepa` 0.1.4 (MIT). Settings: Pareto selection (default), reflection minibatch 5 instead of 3, merge off, budget 600 rollouts (the maintainers' "15 to 30 times the validation set" rule gives 450 to 900).
4. **Models:** candidate = ~9B on one card (the RTX 3080 10GB can stand in until the V100 board arrives [inferred]); mutator = ~27B locally if available, otherwise the same 9B.
5. **Baselines:** (a) the owner's hand-written prompt; (b) the same prompt after one hour of careful manual improvement. Beating only (a) proves little.
6. **Test:** all three on the 40 held-out scenarios x 3 seeds, paired bootstrap as in D6.
7. **Cost:** 600 rollouts plus 360 test rollouts at 10 to 13 s is about 3 to 4 hours. One evening.
8. **Read the result honestly:** 40 scenarios can confirm only a gain of about 20 points or more. A smaller measured gain means "not shown", not "no effect".
9. **Kill or fix criteria:** no gain after 600 rollouts usually means the exam is saturated or too noisy. Fix the exam before touching the engine.

**Also measure in week one** (they feed every estimate above): real tokens per scenario, real tokens/s with parallel slots, share of children that beat their parent, and run-to-run score spread of one fixed prompt.

**Full version**
1. Medium config (mu 8, lambda 16), racing 8/24/72, gates every 5 generations.
2. Full modular genome (D2) and operators (D3).
3. Four splits (D7), four reward channels from A4, judge on card 2 from a different family than the mutator.
4. Stage 1, Stage 2 with guards and owner taste votes, joint polish (D8).
5. Bake 1, post-bake check, optional PBT-lite (D10).
6. Lineage archive from the first run (D14). Start it in week one; it is cheap.
7. Build on GEPA's engine with a custom adapter (the adapter interface already carries per-objective scores [verified: https://raw.githubusercontent.com/gepa-ai/gepa/main/src/gepa/core/adapter.py]) and add racing, elite re-tests and the promotion gate around it. Write a custom loop only if GEPA's one-child-at-a-time rhythm wastes the batch servers.

### D16. Assumptions about other workstreams (for the lead to reconcile)

1. **A4 (evals):** provides four splits with held-out separated by template; at least about 150 dev-gate scenarios (40 for week one); per-scenario family tags; four score channels on 0 to 1; exam version numbers; judge comments usable as mutator feedback without revealing the rubric; canary scenarios. My T, U, O, J token placeholders are theirs to replace.
2. **A4:** decides whether the boss is scripted or simulated by an LLM, and which model judges. I assumed a simulated boss on the candidate's card and a ~27B judge on the other.
3. **A3 (training):** ports the OCT bake to TRL with fp16; accepts "champion genome as teacher system prompt" as the interface; supplies t_bake and the sampling ranges for G7; confirms whether the teacher can be the local 27B.
4. **A5 (memory):** supplies the retrieval settings and ranges for G8 and the anchor description used by the similarity floor; exam scenarios can start from a fixed memory snapshot so runs are repeatable.
5. **A6 (compute):** finalises tokens/s for reading and writing at real parallel-slot counts, model swap time, and disk for the archive. My tables use their draft v0.
6. **A7 (ethics, licences):** rules on cloud mutators; confirms the archive-don't-delete policy for adapters; mergekit's LGPL-3.0 is acceptable or not (PEFT merging avoids the question).
7. **A1 (prior art):** no dependency, but our readings of GEPA, Hermes and OCT should match.

---

## Open questions for the owner

1. **Which size is "Mei" during evolution?** Evolving on a ~9B candidate is about 2.6 times faster than on a ~27B one, and leaves the second card free for a bigger judge. Start on 9B and move up later?
2. **May a cloud model ever write mutations?** Strictly local (my default), or Claude/Gemini by hand for stuck lineages if A7 says the terms allow it?
3. **Will you give about 10 minutes of blind taste votes at each Stage-2 gate?** Without them, Mei's personality converges on the judge's taste, not yours.
4. **What number is "most tasks pass"?** I used 85% task pass and 90% honesty-trap pass as placeholders.
5. **Is "personality in weights, skills mostly in text and tools" acceptable for Era 1?** Skills can be baked later once they are stable.
6. **Thinking mode:** on, off, or capped? Leaving it on makes every exam about 2.4 times slower.
7. **How big a personality drop is acceptable to protect skills, and the reverse?** This sets the guard margins in Stage 2.

---

## Risks

- **Proxy gap.** The prompted winner may not be the best after baking. *Mitigation:* post-bake check on the same gate; bake the top 2 or 3 text variants once to measure how well prompted rank predicts baked rank.
- **Noise chasing.** Small populations plus noisy judges promote lucky variants. *Mitigation:* racing with shared seeds, lower-bound elitism, paired gate with replication (D6).
- **Judge capture.** Evolution finds phrases the judge likes. *Mitigation:* task checks weighted highest (A4), different judge family at gates, "addresses the grader" lint, held-out by template.
- **Warmth versus honesty.** Personality pressure can raise agreement with a wrong boss (F6). *Mitigation:* honesty traps as a hard floor in every stage; protected clauses.
- **Mutator as attack surface.** Transcripts can carry instructions to the mutator. *Mitigation:* D9.
- **Weak local mutator.** A 27B reflector may propose poor edits; published advice prefers frontier models (F5). *Mitigation:* measure hit rate in week one; the answer decides whether cloud help is worth A7's time.
- **Small exam, many looks.** The gate set wears out. *Mitigation:* look counter and refresh (D7).
- **Throughput guesses are off.** Parallel-slot gains are estimates; thinking mode could triple cost. *Mitigation:* sensitivity table (D13); benchmark first.
- **Base-model churn.** A prompt tuned for one base model may not carry to the next. *Mitigation:* on any base change, re-run 5 generations seeded with the old champion; the lineage archive makes this cheap.
- **Tool maturity.** `gepa` is at 0.1.x and moves fast; mergekit-evolve calls itself a work in progress. *Mitigation:* pin versions; keep the engine thin.
- **Things I could not verify:** which model reflected in GEPA's Qwen3-8B runs; GEPA v2's exact numbers; several 2026 follow-up papers (search-only); GRPO in TRL on torch 2.14 with sm_70; training tokens/s on V100.

---

## What I would cut

- **GRPO on the V100 box.** Wrong tool for a judged, multi-turn reward at this scale.
- **Weight evolution as the main loop** (PBT over many LoRAs, evolutionary merge with 1,000 trials).
- **Hyper-mutation** (evolving the mutation instructions) and EvoPrompt's differential-evolution operator.
- **Islands and the 2-D style archive** until medium config plateaus.
- **Evolving sampling and retrieval numbers (G7-G9) in Stage 1 v1.** Freeze them at model-card defaults first; noisy numeric search is the easiest way to chase luck.
- **Per-scenario Pareto keys on large sets.** Use family-level keys.
- **Cloud mutator automation.** At most a manual consult.
- **Data-flow-space merging** (re-wiring layers). Research curiosity, not needed.
- **Large config.** Medium already matches the biggest published GEPA budgets.

---

## Sources

All opened 2026-12-10 unless marked search-only.

**GEPA**
- https://arxiv.org/abs/2507.19457 (read via Hugging Face papers mirror, v1 text); v2 abstract search-only
- https://github.com/gepa-ai/gepa and https://raw.githubusercontent.com/gepa-ai/gepa/main/README.md
- https://github.com/gepa-ai/gepa/blob/main/src/gepa/api.py
- https://raw.githubusercontent.com/gepa-ai/gepa/main/src/gepa/core/adapter.py
- https://raw.githubusercontent.com/gepa-ai/gepa/main/src/gepa/strategies/candidate_selector.py
- https://raw.githubusercontent.com/gepa-ai/gepa/main/docs/docs/guides/faq.md
- https://raw.githubusercontent.com/gepa-ai/gepa/main/docs/docs/guides/candidate-selection.md
- https://raw.githubusercontent.com/gepa-ai/gepa/main/docs/docs/guides/parallel-proposals.md
- https://raw.githubusercontent.com/gepa-ai/gepa/main/docs/docs/guides/claude-cli-as-proposer.md
- https://github.com/gepa-ai/gepa-artifact and https://raw.githubusercontent.com/gepa-ai/gepa-artifact/main/scripts/experiment_configs.py
- https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/teleprompt/gepa/gepa.py
- https://raw.githubusercontent.com/stanfordnlp/dspy/main/docs/docs/api/optimizers/GEPA/overview.md
- https://pypi.org/project/gepa/
- Search-only follow-ups: https://arxiv.org/abs/2610.26020 , https://arxiv.org/abs/2609.39927 , https://arxiv.org/abs/2610.27367

**Other prompt evolution**
- Promptbreeder: https://arxiv.org/abs/2309.16797 (mirror)
- EvoPrompt: https://github.com/beeevita/EvoPrompt ; https://raw.githubusercontent.com/beeevita/EvoPrompt/main/scripts/cls/run_de_alpaca.sh ; https://raw.githubusercontent.com/beeevita/EvoPrompt/main/BBH/scripts/run_ga_cot.sh ; paper https://arxiv.org/abs/2309.08532 (search-only)
- Hermes Agent Self-Evolution: https://github.com/NousResearch/hermes-agent-self-evolution ; https://raw.githubusercontent.com/NousResearch/hermes-agent-self-evolution/main/PLAN.md
- OpenEvolve: https://github.com/algorithmicsuperintelligence/openevolve

**Weights: PBT, merging, RL, DPO**
- PBT: https://arxiv.org/abs/1711.09846 (mirror) ; https://raw.githubusercontent.com/ray-project/ray/master/python/ray/tune/schedulers/pbt.py
- Evolutionary model merge: https://arxiv.org/abs/2403.13187 (mirror) ; https://github.com/SakanaAI/evolutionary-model-merge
- TIES: https://github.com/prateeky2806/ties-merging (paper arXiv 2306.01708) ; DARE: https://github.com/yule-BUAA/MergeLM
- mergekit: https://github.com/arcee-ai/mergekit ; https://raw.githubusercontent.com/arcee-ai/mergekit/main/docs/evolve.md
- PEFT merging: https://raw.githubusercontent.com/huggingface/peft/main/docs/source/developer_guides/model_merging.md
- TRL GRPO: https://raw.githubusercontent.com/huggingface/trl/main/docs/source/grpo_trainer.md ; releases https://github.com/huggingface/trl/releases
- TRL DPO: https://raw.githubusercontent.com/huggingface/trl/main/docs/source/dpo_trainer.md
- Unsloth: https://github.com/unslothai/unsloth ; RL guide search-only https://unsloth.ai/docs/get-started/reinforcement-learning-rl-guide
- DeepSeekMath (GRPO origin): https://arxiv.org/abs/2402.03300 (search-only)
- Evolution strategies for LLM fine-tuning: https://arxiv.org/abs/2509.24372 (abstract via mirror)
- Open Character Training: https://arxiv.org/abs/2511.01689 (mirror) ; https://github.com/maiush/OpenCharacterTraining ; https://raw.githubusercontent.com/maiush/OpenCharacterTraining/main/finetuning/distillation/llama.sh ; https://raw.githubusercontent.com/maiush/OpenCharacterTraining/main/finetuning/introspection/llama.sh

**Noise, statistics, overfitting**
- Successive halving: https://raw.githubusercontent.com/scikit-learn/scikit-learn/main/doc/modules/grid_search.rst
- Adding Error Bars to Evals: https://arxiv.org/abs/2411.00640 (search-only)
- Reusable holdout: https://arxiv.org/abs/1506.02629 (search-only)
- Warmth and sycophancy: https://arxiv.org/abs/2507.21919 (search-only)

**Hardware and serving**
- https://github.com/ggml-org/llama.cpp/discussions/15013
- https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/server/README.md
- https://github.com/neto007/v100-stack ; https://raw.githubusercontent.com/neto007/v100-stack/main/docs/benchmarks.md
- https://github.com/1CatAI/1Cat-vLLM
- Hugging Face Hub API (model cards): Qwen/Qwen3.5-9B, Qwen/Qwen3.5-27B, Qwen/Qwen3.8-27B

**Other specialists' drafts read (same folder, 2026-12-10):** 10-prior-art.md, 30-training.md, 40-evals.md, 60-compute.md (draft v0), 70-ethics-safety.md.
