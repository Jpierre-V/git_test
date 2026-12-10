# 05 - SOURCES

Every link cited in files `10` to `80`, deduplicated and grouped by topic. Built 2026-12-10 by a script from the reports' own source lists and body text. **466 links.**

**How to read this list**
- Each link appears once, under the first report that cited it. "also cited in 30, 60" names the other reports that use it.
- **"search summary only in NN"** = report NN saw only a search-result summary; the page itself did not open. Treat that claim as unverified. 33 links carry this note.
- **"could not be opened in 80"** = the red team tried to open it and failed.
- This list does not re-check anything. The tag beside each claim in the report itself (`[verified: link]`, `[inferred]`, `[unknown]`) is the record of whether its author opened the page. All access dates are 2026-12-10 unless the report says otherwise.
- **arXiv papers** are written as `arxiv.org/abs/<id>`. arxiv.org was blocked in the research environment, so papers were read through the Hugging Face papers mirror (`huggingface.co/papers/<id>`).
- **Hosts that could not be reached at all:** openai.com, docs.nvidia.com, eia.gov and most vendor shops. Prices, Google's and OpenAI's terms, and adapter-board listings are therefore unverified.
- **Independent spot-check:** the red team re-opened 35 load-bearing claims. 25 confirmed, 5 confirmed with a caveat, 2 where one report was out of date, 3 could not be opened, 0 contradicted (`80-red-team.md` F3).
- **Second opinion:** the `agy` tool was not installed in the research environment, so no agent took one.
- The lead files (`00` to `04`) cite the reports and add no new links.

---

## Prior art and related projects

First cited in `10-prior-art.md`.


**Section 1 items**

- https://github.com/gepa-ai/gepa (GEPA; also cited in 20, 40)
- https://github.com/NousResearch/hermes-agent-self-evolution (Hermes Agent Self-Evolution; also cited in 20, 40, 70)
- https://github.com/maiush/OpenCharacterTraining (Open Character Training; also cited in 20, 30, 40, 50, 60, 70)
- https://arxiv.org/abs/2511.01689 (Open Character Training; also cited in 20, 30, 40, 60, 70, 80)
- https://arxiv.org/abs/2309.16797 (Promptbreeder; also cited in 20)
- https://arxiv.org/abs/2309.08532 (EvoPrompt; also cited in 20)
- https://arxiv.org/abs/2305.18290 (DPO; also cited in 30)
- https://arxiv.org/abs/1711.09846 (PBT; also cited in 20)
- https://arxiv.org/abs/2304.03442 (Generative Agents; also cited in 30, 50)
- https://github.com/beeevita/EvoPrompt (EvoPrompt; also cited in 20)
- https://github.com/joonspk-research/generative_agents

**Evolution of prompts, agents, weights**

- https://github.com/stanfordnlp/dspy
- https://arxiv.org/abs/2507.19457 (GEPA paper; also cited in 20, 40; search summary only in 20)
- https://arxiv.org/abs/2605.19633 (optimizeanything)
- https://arxiv.org/abs/2407.10930 (BetterTogether)
- https://github.com/zou-group/textgrad
- https://github.com/algorithmicsuperintelligence/openevolve (OpenEvolve; also cited in 20)
- https://github.com/SakanaAI/ShinkaEvolve
- https://github.com/ShengranHu/ADAS
- https://github.com/jennyzzt/dgm
- https://arxiv.org/abs/2505.22954 (DGM paper, mirror, results section; also cited in 40, 70; search summary only in 10)
- https://github.com/ray-project/ray
- https://arxiv.org/abs/2605.09777 (EvoPref)
- https://arxiv.org/abs/2503.01155 (GENOME)
- https://arxiv.org/abs/2509.24372 (ES at scale; also cited in 20)
- https://arxiv.org/abs/2608.17310 (Agentic ESOpt)
- https://github.com/ZhangYiqun018/GENOME
- https://github.com/VsonicV/es-fine-tuning-paper
- https://github.com/zz1358m/Agentic-ESOpt
- https://github.com/SakanaAI/evolutionary-model-merge (Evolutionary model merge; also cited in 20)
- https://github.com/arcee-ai/mergekit (mergekit; also cited in 20)

**Character and persona**

- https://arxiv.org/abs/2607.07916 (Persona Cartography; also cited in 30)
- https://arxiv.org/abs/2507.21509 (Persona Vectors; also cited in 30, 40, 70)
- https://arxiv.org/abs/2601.10387 (Assistant Axis; also cited in 40)
- https://arxiv.org/abs/2501.15427 (OpenCharacter)
- https://arxiv.org/abs/2608.13482 (Synthetic Persona Pretraining)
- https://arxiv.org/abs/2609.10883 (Story Imprinting)
- https://github.com/safety-research/persona_vectors

**Self-improving assistants**

- https://github.com/NousResearch/hermes-agent
- https://github.com/openclaw/openclaw
- https://github.com/Gen-Verse/OpenClaw-RL
- https://arxiv.org/abs/2603.10165
- https://arxiv.org/abs/2603.17187 (MetaClaw)
- https://arxiv.org/abs/2506.10943 (SEAL)
- https://github.com/letta-ai/letta (Letta; also cited in 50)
- https://github.com/letta-ai/letta-code (Letta; also cited in 50)

**Sleep and consolidation**

- https://arxiv.org/abs/2504.13171
- https://arxiv.org/abs/2606.03979 (Language Models Need Sleep (consolidation and dreaming); also cited in 30)
- https://arxiv.org/abs/2605.26099 (Language Models Need Sleep (fast weights); also cited in 30)
- https://arxiv.org/abs/2610.20399
- https://arxiv.org/abs/2609.23466
- https://github.com/MoonCodePyth/hypnos
- https://github.com/Erazor48/hypnos (also cited in 30)
- https://github.com/akshita270/sleep-inspired-llm (also cited in 30)
- https://github.com/vbario/sleeping-llm
- https://github.com/nickmitchko/daydream
- https://github.com/LucieEveille/kiwi-mem
- https://github.com/Quark-Medical/rpmem

**Memory**

- https://github.com/OSU-NLP-Group/HippoRAG (HippoRAG / HippoRAG 2; also cited in 50)
- https://github.com/getzep/graphiti (Graphiti / Zep; also cited in 50)
- https://github.com/mem0ai/mem0 (Mem0; also cited in 50)
- https://github.com/agiresearch/A-mem (A-MEM; also cited in 50)
- https://github.com/ReinerBRO/HeLa-Mem
- https://github.com/INONONO66/anamnesis
- https://github.com/mirkofr/FERNme
- https://arxiv.org/abs/2601.02744 (SYNAPSE, mirror; also cited in 50)

**Transfer and ethics**

- https://arxiv.org/abs/2405.17258 (Trans-LoRA; also cited in 30)
- https://arxiv.org/abs/2508.05232 (Cross-LoRA; also cited in 30)
- https://arxiv.org/abs/2507.14805 (Subliminal learning; also cited in 30)
- https://github.com/Seltaa/ReSpark
- https://www.anthropic.com/research/deprecation-commitments (Anthropic, Commitments on model deprecation and preservation (Nov 4, 2025); also cited in 70)

**Companions**

- https://github.com/SillyTavern/SillyTavern
- https://github.com/Open-LLM-VTuber/Open-LLM-VTuber
- https://github.com/moeru-ai/airi
- https://github.com/morettt/my-neuro
- https://github.com/mindverse/Second-Me
- https://github.com/tonydzi/awesome-ai-companion

**Negative results and sycophancy**

- https://arxiv.org/abs/2507.21919 (Warmth and sycophancy; also cited in 20, 30, 40, 70, 80; search summary only in 20)
- https://arxiv.org/abs/2610.39122 (Self-evolution and prompt injection, arXiv 2610.39122; also cited in 20, 80)
- https://arxiv.org/abs/2605.21318
- https://arxiv.org/abs/2402.02101
- https://arxiv.org/abs/2305.17493 (Model collapse, original paper; also cited in 30)
- https://arxiv.org/abs/2402.10962 (Instruction drift (Li et al.); also cited in 40)
- https://arxiv.org/abs/2310.13548 ("Towards Understanding Sycophancy in Language Models" (Sharma et al.); also cited in 40, 70)
- https://arxiv.org/abs/2612.02296 (SwayBench, arXiv 2612.02296 (Dec 2026); also cited in 70, 80)
- https://arxiv.org/abs/2505.23840 (SYCON-Bench; also cited in 40)
- https://github.com/meg-tong/sycophancy-eval ("Towards Understanding Sycophancy in Language Models" (Sharma et al.); also cited in 40)
- https://github.com/meridianlabs-ai/inspect_petri
- https://github.com/safety-research/bloom

**Not opened: search result or index entry only (treat as unconfirmed)**

- https://arxiv.org/abs/2411.02306 (manipulation when optimizing for user feedback; ICLR 2025; also cited in 40; search summary only in 10, 40)
- https://aclanthology.org/2026.acl-long.625/ (HeLa-Mem paper page; search summary only in 10)
- https://arxiv.org/abs/2505.13995 (ELEPHANT; also cited in 40, 70)
- https://arxiv.org/abs/2510.04721 (BrokenMath; also cited in 40)
- https://arxiv.org/abs/2609.32867 (benchmark confounds)
- https://arxiv.org/abs/2502.10436 (MERGE^3)
- https://arxiv.org/abs/2505.11427 (Mergenetic)

**Other links cited in the text**

- https://github.com/NousResearch/hermes-agent-self-evolution/commits/main
- https://github.com/gepa-ai/gepa/commits/main
- https://github.com/mindverse/Second-Me/commits/master

## Evolution engine

First cited in `20-evolution.md`.


**GEPA**

- https://raw.githubusercontent.com/gepa-ai/gepa/main/README.md
- https://github.com/gepa-ai/gepa/blob/main/src/gepa/api.py
- https://raw.githubusercontent.com/gepa-ai/gepa/main/src/gepa/core/adapter.py
- https://raw.githubusercontent.com/gepa-ai/gepa/main/src/gepa/strategies/candidate_selector.py
- https://raw.githubusercontent.com/gepa-ai/gepa/main/docs/docs/guides/faq.md (GEPA FAQ; also cited in 80)
- https://raw.githubusercontent.com/gepa-ai/gepa/main/docs/docs/guides/candidate-selection.md
- https://raw.githubusercontent.com/gepa-ai/gepa/main/docs/docs/guides/parallel-proposals.md
- https://raw.githubusercontent.com/gepa-ai/gepa/main/docs/docs/guides/claude-cli-as-proposer.md
- https://github.com/gepa-ai/gepa-artifact
- https://raw.githubusercontent.com/gepa-ai/gepa-artifact/main/scripts/experiment_configs.py
- https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/teleprompt/gepa/gepa.py
- https://raw.githubusercontent.com/stanfordnlp/dspy/main/docs/docs/api/optimizers/GEPA/overview.md
- https://pypi.org/project/gepa/
- https://arxiv.org/abs/2610.26020 (Local-model GEPA replication, arXiv 2610.26020; also cited in 80; search summary only in 20; could not be opened in 80)
- https://arxiv.org/abs/2609.39927 (search summary only in 20)
- https://arxiv.org/abs/2610.27367 (search summary only in 20)

**Other prompt evolution**

- https://raw.githubusercontent.com/beeevita/EvoPrompt/main/scripts/cls/run_de_alpaca.sh (EvoPrompt)
- https://raw.githubusercontent.com/beeevita/EvoPrompt/main/BBH/scripts/run_ga_cot.sh (EvoPrompt)
- https://raw.githubusercontent.com/NousResearch/hermes-agent-self-evolution/main/PLAN.md (Hermes Agent Self-Evolution)

**Weights: PBT, merging, RL, DPO**

- https://raw.githubusercontent.com/ray-project/ray/master/python/ray/tune/schedulers/pbt.py (PBT)
- https://arxiv.org/abs/2403.13187 (Evolutionary model merge)
- https://github.com/prateeky2806/ties-merging (TIES)
- https://github.com/yule-BUAA/MergeLM (TIES)
- https://raw.githubusercontent.com/arcee-ai/mergekit/main/docs/evolve.md (mergekit)
- https://raw.githubusercontent.com/huggingface/peft/main/docs/source/developer_guides/model_merging.md (PEFT merging)
- https://raw.githubusercontent.com/huggingface/trl/main/docs/source/grpo_trainer.md (TRL GRPO)
- https://github.com/huggingface/trl/releases (TRL GRPO)
- https://raw.githubusercontent.com/huggingface/trl/main/docs/source/dpo_trainer.md (TRL DPO)
- https://github.com/unslothai/unsloth (Unsloth)
- https://unsloth.ai/docs/get-started/reinforcement-learning-rl-guide (Unsloth; search summary only in 20)
- https://arxiv.org/abs/2402.03300 (DeepSeekMath (GRPO origin); search summary only in 20)
- https://raw.githubusercontent.com/maiush/OpenCharacterTraining/main/finetuning/distillation/llama.sh (Open Character Training; also cited in 60)
- https://raw.githubusercontent.com/maiush/OpenCharacterTraining/main/finetuning/introspection/llama.sh (Open Character Training; also cited in 60)

**Noise, statistics, overfitting**

- https://raw.githubusercontent.com/scikit-learn/scikit-learn/main/doc/modules/grid_search.rst (Successive halving)
- https://arxiv.org/abs/2411.00640 (Adding Error Bars to Evals; also cited in 40; search summary only in 20)
- https://arxiv.org/abs/1506.02629 (Reusable holdout; search summary only in 20)

**Hardware and serving**

- https://github.com/ggml-org/llama.cpp/discussions/15013 (llama.cpp benchmark discussions; also cited in 60)
- https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/server/README.md (llama.cpp; also cited in 60, 70, 80)
- https://github.com/neto007/v100-stack
- https://raw.githubusercontent.com/neto007/v100-stack/main/docs/benchmarks.md
- https://github.com/1CatAI/1Cat-vLLM (vLLM releases; also cited in 60)

**Other links cited in the text**

- https://arxiv.org/abs/2306.01708

## Training pipeline

First cited in `30-training.md`.


**Open Character Training**

- https://github.com/maiush/OpenRLHF (Training fork)
- https://huggingface.co/matonski/KREL-27B (Third-party 27B replication of the DPO stage; also cited in 80)

**Training libraries**

- https://github.com/huggingface/trl/blob/main/trl/trainer/dpo_trainer.py (TRL DPO trainer source)
- https://github.com/huggingface/trl/blob/main/trl/trainer/dpo_config.py (TRL DPO config)
- https://github.com/huggingface/trl/blob/main/docs/source/dpo_trainer.md (TRL docs)
- https://github.com/huggingface/trl/blob/main/docs/source/sft_trainer.md (TRL docs)
- https://github.com/huggingface/trl/blob/main/docs/source/peft_integration.md (TRL docs)
- https://github.com/huggingface/trl/blob/main/docs/source/distributing_training.md (TRL docs)
- https://github.com/huggingface/trl/blob/main/docs/source/reducing_memory_usage.md (TRL docs)
- https://pypi.org/project/trl/ (TRL release and requirements)
- https://github.com/huggingface/trl/blob/main/pyproject.toml (TRL release and requirements)
- https://github.com/huggingface/peft/blob/main/src/peft/tuners/lora/model.py (PEFT adapter merging source)
- https://github.com/huggingface/peft/blob/main/src/peft/tuners/lora/config.py (PEFT LoRA config)
- https://github.com/huggingface/peft/blob/main/docs/source/developer_guides/model_merging.md (PEFT guides)
- https://github.com/huggingface/peft/blob/main/docs/source/developer_guides/quantization.md (PEFT guides)
- https://github.com/huggingface/peft/blob/main/docs/source/developer_guides/troubleshooting.md (PEFT guides)
- https://raw.githubusercontent.com/bitsandbytes-foundation/bitsandbytes/main/README.md (bitsandbytes README; also cited in 60, 80)
- https://raw.githubusercontent.com/unslothai/unsloth/main/README.md (Unsloth; also cited in 60)
- https://raw.githubusercontent.com/unslothai/unsloth/main/pyproject.toml (Unsloth; also cited in 80)

**PyTorch and precision**

- https://github.com/pytorch/pytorch/releases/tag/v2.15.0 (PyTorch 2.15.0 notes; also cited in 60, 80)
- https://github.com/pytorch/pytorch/releases/tag/v2.11.0 (PyTorch 2.11.0 notes; also cited in 80)
- https://github.com/pytorch/pytorch/issues/190385 (Volta support discussion)
- https://pypi.org/project/torch/ (PyTorch on PyPI)
- https://github.com/pytorch/pytorch/blob/v2.14.1/docs/source/amp.md (Mixed precision docs (v2.14.1))
- https://github.com/pytorch/pytorch/blob/v2.14.1/torch/amp/grad_scaler.py (GradScaler source (v2.14.1))
- https://github.com/huggingface/transformers/issues/36822 (Gemma 3 fp16 issue)
- https://github.com/vllm-project/vllm/issues/40290 (Gemma 4 fp16 vision-tower issue)
- https://github.com/huggingface/transformers/blob/main/src/transformers/models/qwen3_5/modeling_qwen3_5.py (Qwen3.5 model code)
- https://github.com/huggingface/transformers/blob/main/setup.py (Transformers requirements)

**Models**

- https://huggingface.co/Qwen/Qwen3.5-9B (card, config.json, chattemplate.jinja, weights header; also cited in 40, 60, 70, 80)
- https://huggingface.co/Qwen/Qwen3.5-27B (Hugging Face model pages (config, README, licence, file sizes); also cited in 40, 60, 70, 80)
- https://huggingface.co/Qwen/Qwen3.6-27B (Hugging Face model pages (config, README, licence, file sizes); also cited in 60, 70)
- https://huggingface.co/Qwen/Qwen3.8-27B (Hugging Face model pages (config, README, licence, file sizes); also cited in 60, 70)
- https://huggingface.co/Qwen/Qwen4-35B-A3B (also cited in 70)
- https://huggingface.co/google/gemma-4-12B-it (Hugging Face model pages (config, README, licence, file sizes); also cited in 40, 60, 70)
- https://huggingface.co/google/gemma-4-31B-it (Hugging Face model pages (config, README, licence, file sizes); also cited in 40, 60, 70)
- https://huggingface.co/datasets/GAIR/lima (gated; only the overview was readable)

**Papers**

- https://arxiv.org/abs/2305.14314 (QLoRA)
- https://arxiv.org/abs/2602.12323 (Recycling LoRAs with adaptive merging)
- https://arxiv.org/abs/2502.17424 (Emergent misalignment)
- https://arxiv.org/abs/2308.08747 (Catastrophic forgetting study)
- https://arxiv.org/abs/2405.09673 (LoRA Learns Less and Forgets Less)
- https://arxiv.org/abs/2605.29498 (Regulariser against LoRA forgetting)
- https://arxiv.org/abs/2611.41224 (LiT (continual learning for personal agents))
- https://arxiv.org/abs/2508.04676 (GeRe (general-sample replay))
- https://arxiv.org/abs/2403.01244 (Self-Synthesized Rehearsal)
- https://arxiv.org/abs/2404.01413 (Is Model Collapse Inevitable?)

**Other links cited in the text**

- https://github.com/maiush/OpenCharacterTraining/commits/main/
- https://github.com/maiush/OpenRLHF/blob/main/openrlhf/trainer/dpo_trainer.py
- https://github.com/maiush/OpenRLHF/blob/main/openrlhf/cli/train_dpo.py
- https://github.com/maiush/OpenRLHF/blob/main/openrlhf/utils/deepspeed/deepspeed_utils.py
- https://github.com/maiush/OpenRLHF/blob/main/openrlhf/models/actor.py
- https://huggingface.co/Qwen/Qwen3.5-9B/blob/main/config.json (also cited in 70)
- https://huggingface.co/Qwen/Qwen3.5-9B/blob/main/chat_template.jinja

## Evaluation, reward and judges

First cited in `40-evals.md`.


**Character training and personality**

- https://arxiv.org/abs/2512.12775 ("Persistent Personas?")
- https://arxiv.org/abs/2407.18416 (PersonaGym)
- https://arxiv.org/abs/2406.14703 (PersonaGym)

**Sycophancy**

- https://arxiv.org/abs/2502.08177 (SycEval (Fanous et al.))
- https://github.com/myracheng/elephant (ELEPHANT (Cheng et al.))
- https://github.com/timfduffy/syco-bench (Syco-bench)
- https://arxiv.org/abs/2610.15634 (Big-Big-SycoBench (Ballon et al., Oct 2026))
- https://arxiv.org/abs/2510.01395 ("Sycophantic AI Decreases Prosocial Intentions and Promotes Dependence" (Cheng et al.); also cited in 70)
- https://arxiv.org/abs/2308.03958 (Synthetic-data fix for sycophancy (Wei et al.))

**Judge bias and statistics**

- https://arxiv.org/abs/2306.05685 (MT-Bench / LLM-as-a-judge study (Zheng et al.))
- https://arxiv.org/abs/2305.17926 (Order effects (Wang et al.))
- https://arxiv.org/abs/2406.07791 (Position bias at scale (Shi et al.))
- https://arxiv.org/abs/2310.10076 (Verbosity bias (Saito et al.))
- https://arxiv.org/abs/2404.13076 (Self-recognition and self-preference (Panickssery et al.); also cited in 70)
- https://arxiv.org/abs/2410.21819 (Familiarity / perplexity bias (Wataoka et al.))
- https://arxiv.org/abs/2410.02736 (CALM, 12 judge biases)
- https://arxiv.org/abs/2404.18796 (Panel of judges, PoLL)
- https://arxiv.org/abs/2406.12624 (Judge agreement with humans (Thakur et al.))
- https://arxiv.org/abs/2511.21140 ("How to Correctly Report LLM-as-a-Judge Evaluations" (Lee et al.))
- https://arxiv.org/abs/2404.12272 (Criteria drift (Shankar et al.))
- https://arxiv.org/abs/2402.14016 (Universal adversarial phrases against judges (Raina et al.))
- https://arxiv.org/abs/2403.17710 (JudgeDeceiver)
- https://arxiv.org/abs/2505.15795 (Tuned preambles that fool judges (Alazraki et al.))

**Agent benchmarks and user simulators**

- https://arxiv.org/abs/2406.12045 (tau-bench)
- https://arxiv.org/abs/2506.07982 (tau-bench)
- https://github.com/sierra-research/tau2-bench (tau-bench)
- https://arxiv.org/abs/2407.18901 (AppWorld)
- https://github.com/StonyBrookNLP/appworld (AppWorld)
- https://arxiv.org/abs/2408.04682 (ToolSandbox)
- https://github.com/apple/ToolSandbox (ToolSandbox)
- https://arxiv.org/abs/2406.13352 (AgentDojo)
- https://arxiv.org/abs/2403.07718 (WorkArena)
- https://arxiv.org/abs/2412.14161 (WorkArena)
- https://arxiv.org/abs/2603.11245 (Sim2Real gap in user simulation (Zhou et al.); also cited in 80)
- https://arxiv.org/abs/2601.17087 ("Lost in Simulation"; also cited in 80)

**Reward hacking**

- https://arxiv.org/abs/2605.12673 (BenchJack audit and checklist; also cited in 80)
- https://arxiv.org/abs/2606.08960 (Hacker-fixer loops; also cited in 80)
- https://arxiv.org/abs/2605.02964 (Reward Hacking Benchmark)
- https://arxiv.org/abs/2611.10404 ("Coding or Cheating?" (Nov 2026))
- https://arxiv.org/abs/2511.21654 (EvilGenie)
- https://arxiv.org/abs/2510.20270 (ImpossibleBench; also cited in 70)
- https://arxiv.org/abs/2502.13295 (Chess environment hacking)
- https://arxiv.org/abs/2406.10162 ("Sycophancy to Subterfuge"; also cited in 70)
- https://arxiv.org/abs/2508.17511 ("School of Reward Hacks")
- https://arxiv.org/abs/2503.11926 (Reasoning-trace monitoring)
- https://arxiv.org/abs/2609.19101 (Internal-representation monitoring)

**Exam hygiene and tooling**

- https://github.com/google/BIG-bench (BIG-bench (canary string); also cited in 70)
- https://arxiv.org/abs/2406.19314 (LiveBench)
- https://github.com/UKGovernmentBEIS/inspect_ai (Inspect AI)
- https://github.com/safety-research/petri (Inspect AI)

**Judge model cards (Hugging Face Hub API)**

- https://huggingface.co/google/gemma-4-12B-it-qat-q4_0-gguf (Gemma 4 judge files exist; also cited in 80)
- https://huggingface.co/microsoft/phi-4 (also cited in 70)
- https://huggingface.co/mistralai/Magistral-Small-2509

## Memory and soul archive

First cited in `50-memory-soul.md`.


**General**

- https://huggingface.co/papers/<id (All opened 2026-12-10. arXiv items were read through the Hugging Face papers mirror ()

**Memory systems**

- https://github.com/letta-ai/letta/commits/main/ (Letta)
- https://github.com/mem0ai/mem0/commits/main/ (Mem0)
- https://github.com/mem0ai/mem0/releases (Mem0)
- https://raw.githubusercontent.com/mem0ai/mem0/main/docs/open-source/overview.mdx (Mem0)
- https://raw.githubusercontent.com/mem0ai/mem0/main/docs/components/llms/models/ollama.mdx (Mem0)
- https://github.com/agiresearch/A-mem/commits/main/ (A-MEM)
- https://raw.githubusercontent.com/agiresearch/A-mem/main/agentic_memory/memory_system.py (A-MEM)
- https://arxiv.org/abs/2502.12110 (A-MEM)
- https://github.com/OSU-NLP-Group/HippoRAG/commits/main/ (HippoRAG / HippoRAG 2)
- https://raw.githubusercontent.com/OSU-NLP-Group/HippoRAG/main/src/hipporag/utils/config_utils.py (HippoRAG / HippoRAG 2)
- https://arxiv.org/abs/2502.14802 (HippoRAG / HippoRAG 2)
- https://arxiv.org/abs/2405.14831 (HippoRAG / HippoRAG 2)
- https://github.com/getzep/graphiti/commits/main/ (Graphiti / Zep)
- https://raw.githubusercontent.com/getzep/graphiti/main/README.md (Graphiti / Zep)
- https://raw.githubusercontent.com/getzep/graphiti/main/graphiti_core/edges.py (Graphiti / Zep)
- https://arxiv.org/abs/2501.13956 (Graphiti / Zep)
- https://github.com/topoteretes/cognee (Cognee)
- https://github.com/MemTensor/MemOS (MemOS)
- https://github.com/langchain-ai/langmem (LangMem)

**Retrieval, scoring and evaluation papers**

- https://arxiv.org/abs/2305.10250 (MemoryBank)
- https://arxiv.org/abs/2604.04514 (SuperLocalMemory V3.3)
- https://arxiv.org/abs/2608.15008 (Harness the Memory (substrate evaluation))
- https://arxiv.org/abs/2604.01707 (Memory in the LLM Era (unified comparison))
- https://arxiv.org/abs/2410.10813 (LongMemEval)

**Storage and indexes**

- https://github.com/sqlite/sqlite (SQLite mirror)
- https://github.com/asg017/sqlite-vec (sqlite-vec)
- https://github.com/asg017/sqlite-vec/releases (sqlite-vec)
- https://github.com/asg017/sqlite-vec/commits/main/ (sqlite-vec)
- https://github.com/lancedb/lancedb (LanceDB / Lance)
- https://github.com/lancedb/lancedb/releases (LanceDB / Lance)
- https://github.com/lancedb/lance (LanceDB / Lance)
- https://github.com/qdrant/qdrant (Qdrant)
- https://github.com/qdrant/qdrant/releases (Qdrant)
- https://github.com/pgvector/pgvector (pgvector)
- https://github.com/pgvector/pgvector/blob/master/LICENSE (pgvector)
- https://github.com/kuzudb/kuzu (Kuzu (archived))
- https://github.com/neo4j/neo4j (Neo4j)
- https://github.com/facebookresearch/faiss/wiki/Guidelines-to-choose-an-index (Faiss index guidelines)

**Embedding models**

- https://huggingface.co/Qwen/Qwen3-Embedding-0.6B (Qwen3-Embedding-0.6B exists; also cited in 80)
- https://huggingface.co/Qwen/Qwen3-Embedding-4B
- https://huggingface.co/Qwen/Qwen3-Reranker-0.6B
- https://huggingface.co/google/embeddinggemma-2
- https://huggingface.co/BAAI/bge-m3
- https://huggingface.co/ibm-granite/granite-embedding-97m-multilingual-r2
- https://huggingface.co/nomic-ai/nomic-embed-text-v1.5
- https://github.com/huggingface/text-embeddings-inference (Text Embeddings Inference)

**Poisoning, injection, unlearning**

- https://arxiv.org/abs/2407.12784 (AgentPoison)
- https://arxiv.org/abs/2402.07867 (PoisonedRAG)
- https://arxiv.org/abs/2503.03704 (MINJA; also cited in 70)
- https://arxiv.org/abs/2601.05504 (Memory Poisoning Attack and Defense)
- https://arxiv.org/abs/2602.15654 (Zombie Agents (abstract only; full text not available on the mirror))
- https://arxiv.org/abs/2512.16962 (MemoryGraft)
- https://arxiv.org/abs/2606.04329 (From Untrusted Input to Trusted Memory; also cited in 70)
- https://arxiv.org/abs/2510.07192 (Poisoning needs a near-constant number of samples)
- https://arxiv.org/abs/2403.14720 (Spotlighting)
- https://arxiv.org/abs/2503.18813 (CaMeL)
- https://arxiv.org/abs/2610.13267 (DREAM memory repair)
- https://arxiv.org/abs/2412.06966 (Machine Unlearning Doesn't Do What You Think)
- https://arxiv.org/abs/2410.08827 (Do Unlearning Methods Remove Information from Language Model Weights?)

**Backup, encryption, network**

- https://github.com/restic/restic (restic)
- https://github.com/restic/restic/releases (restic)
- https://raw.githubusercontent.com/restic/restic/master/doc/045_working_with_repos.rst (restic)
- https://github.com/FiloSottile/age (age; also cited in 70)
- https://github.com/FiloSottile/age/releases (age)
- https://github.com/sqlcipher/sqlcipher (SQLCipher)
- https://github.com/tailscale/tailscale (Tailscale)
- https://github.com/juanfont/headscale (Headscale)

## Compute, hardware and software stack

First cited in `60-compute.md`.


**Opened today (2026-12-10)**

- https://github.com/pytorch/pytorch/releases (PyTorch releases and 2.15.0 notes)
- https://github.com/pytorch/pytorch/releases/tag/v2.14.0 (PyTorch releases and 2.15.0 notes)
- https://github.com/pytorch/pytorch/issues/157517 (PyTorch issue on dropping old architectures)
- https://github.com/NVIDIA/open-gpu-kernel-modules/tags (NVIDIA open kernel modules, tags and 580.196.11 README)
- https://raw.githubusercontent.com/NVIDIA/open-gpu-kernel-modules/580.196.11/README.md (NVIDIA open kernel modules, tags and 580.196.11 README)
- https://github.com/ggml-org/llama.cpp/releases (llama.cpp)
- https://raw.githubusercontent.com/ggml-org/llama.cpp/master/ggml/src/ggml-cuda/CMakeLists.txt (llama.cpp)
- https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/batched-bench/README.md (llama.cpp)
- https://github.com/ggml-org/llama.cpp/discussions/18030 (llama.cpp benchmark discussions; also cited in 80)
- https://github.com/ggml-org/llama.cpp/discussions/4167 (llama.cpp benchmark discussions)
- https://raw.githubusercontent.com/pocketcoder-ch/v100-benchmarks-2026/main/README.md (also cited in 80)
- https://raw.githubusercontent.com/pocketcoder-ch/v100-benchmarks-2026/main/docs/FULL_REPORT.md
- https://raw.githubusercontent.com/pocketcoder-ch/v100-benchmarks-2026/main/docs/V100_CHECKLIST.md
- https://github.com/vllm-project/vllm/releases (vLLM releases)
- https://raw.githubusercontent.com/Dao-AILab/flash-attention/main/README.md (FlashAttention)
- https://github.com/bitsandbytes-foundation/bitsandbytes/releases (bitsandbytes)
- https://pypi.org/pypi/bitsandbytes/json (bitsandbytes; also cited in 80)
- https://pypi.org/pypi/unsloth/json (Unsloth)
- https://pypi.org/pypi/peft/json (PyPI metadata; also cited in 80)
- https://pypi.org/pypi/trl/json (PyPI metadata; also cited in 80)
- https://pypi.org/pypi/transformers/json (PyPI metadata; also cited in 80)
- https://pypi.org/pypi/deepspeed/json (PyPI metadata)
- https://pypi.org/pypi/xformers/json (PyPI metadata)
- https://raw.githubusercontent.com/ollama/ollama/main/docs/gpu.mdx (Ollama GPU docs)
- https://raw.githubusercontent.com/turboderp-org/exllamav3/master/README.md (ExLlamaV3)
- https://raw.githubusercontent.com/sgl-project/sglang/main/python/pyproject.toml (ExLlamaV3)
- https://raw.githubusercontent.com/huggingface/text-generation-inference/main/README.md (ExLlamaV3)
- https://raw.githubusercontent.com/huggingface/transformers/main/src/transformers/models/qwen3_5/modeling_qwen3_5.py (Transformers Qwen3.5 model code; also cited in 80)
- https://arxiv.org/abs/2311.03687 (Papers via Hugging Face)
- https://arxiv.org/abs/2309.14717 (Papers via Hugging Face)
- https://huggingface.co/unsloth/Qwen3.5-9B-GGUF (Hugging Face model pages (config, README, licence, file sizes))
- https://huggingface.co/unsloth/Qwen3.5-27B-GGUF (Hugging Face model pages (config, README, licence, file sizes))
- https://huggingface.co/unsloth/Qwen3.8-27B-GGUF (Hugging Face model pages (config, README, licence, file sizes))
- https://huggingface.co/mistralai/Mistral-Small-3.2-24B-Instruct-2506 (Hugging Face model pages (config, README, licence, file sizes); also cited in 70)
- https://huggingface.co/Qwen/Qwen3-32B (Hugging Face model pages (config, README, licence, file sizes))
- https://huggingface.co/Qwen/Qwen3-14B (Hugging Face model pages (config, README, licence, file sizes))

**Search-only (page could not be opened from this session; re-check)**

- https://forums.developer.nvidia.com/t/unix-graphics-feature-deprecation-schedule/60588/13 (NVIDIA 580 = last Volta branch; search summary only in 60)
- https://www.tomshardware.com/pc-components/gpu-drivers/nvidia-to-axe-maxwell-pascal-and-volta-gpus-with-end-of-driver-support-580-series-drivers-will-be-the-last-to-support-gtx-900-and-1000-cards (NVIDIA 580 = last Volta branch)
- https://docs.nvidia.com/cuda/archive/13.0.0/cuda-toolkit-release-notes/ (CUDA 13 removal of Volta)
- https://dev-discuss.pytorch.org/t/notice-cuda-12-6-wheels-will-no-longer-be-published-from-pytorch-2-15-drops-maxwell-pascal-volta/3432 (PyTorch notices)
- https://discuss.vllm.ai/t/support-for-v100-sm-70-on-vllm-0-20/2605 (vLLM forum on V100; search summary only in 60)
- https://www.techpowerup.com/gpu-specs/tesla-v100-sxm2-32-gb.c3185 (search summary only in 60)
- https://images.nvidia.com/content/technologies/volta/pdf/tesla-volta-v100-datasheet-letter-fnl-web.pdf
- https://forums.developer.nvidia.com/t/nvidia-smi-slow-process-listing-not-persistance-related/115147 (Power limits and idle draw; search summary only in 60)
- https://forums.developer.nvidia.com/t/v100-gpu-on-new-workstation-getting-very-warm-when-idle/290935 (Power limits and idle draw; search summary only in 60)
- https://docs.nvidia.com/deploy/nvidia-smi/index.html (Power limits and idle draw; search summary only in 60)
- https://arxiv.org/abs/2205.09646 (Power-capping study on V100s; also cited in 80; search summary only in 60; could not be opened in 80)
- https://miyagadget.page/en/blog/2026/09/17/tesla-v100-dual-sxm2-nvlink-review-en/ (Dual-SXM2 boards; search summary only in 60)
- https://blog.rexyuan.com/2025/09/30/v100/ (Dual-SXM2 boards; search summary only in 60)
- https://www.hackster.io/dilshan-jayakody/building-a-dual-v100-ai-workstation-for-local-llms-9eb327 (Dual-SXM2 boards)
- https://www.ebay.de/itm/136650603825 (Dual-SXM2 boards; search summary only in 60)
- https://www.cgdirector.com/guide-to-pcie-lanes/ (PCIe and NVLink; search summary only in 60)
- https://glukhov.org/post/2025/06/llm-performance-and-pci-lanes (PCIe and NVLink; search summary only in 60)
- https://computingforgeeks.com/?p=191488 (PCIe and NVLink; search summary only in 60)
- https://craftrigs.pages.dev/articles/multi-gpu-scaling-local-llm-rtx-3090 (PCIe and NVLink; search summary only in 60)
- https://www.contextstudios.ai/local-ai/alesha-pro--qwen36-27b-q4km-mtp-200k-1x3090 (Qwen3.6-27B on RTX 3090; search summary only in 60)
- https://www.eia.gov/electricity/monthly/update/print-version.php (Electricity; search summary only in 60)
- https://www.runpod.io/pricing (Rental prices)
- https://markaicode.com/pricing/vast-ai-pricing/ (Rental prices)
- https://www.activepieces.com/blog/lambda-labs-pricing-gpu-cost-per-hour-2026-guide.md (Rental prices)
- https://www.amcompute.com/appraisals/tesla-v100-sxm2-32gb (Hardware prices; search summary only in 60)
- https://www.jawa.gg/product/111314/nvidia-tesla-v100-sxm2-32gb-graphics-accelerator-699-2g503-0204-210-server-gpu (Hardware prices; search summary only in 60)
- https://wccftech.com/geforce-rtx-5090-price-drops-by-up-to-14-9-in-a-single-month-amazon/ (Hardware prices; search summary only in 60)
- https://www.anthropic.com/legal/consumer-terms (Anthropic consumer terms; also cited in 70, 80; search summary only in 60)

**Other links cited in the text**

- https://discuss.pytorch.org/t/use-flash-linear-attention-on-sm-70-gpu/226039 (search summary only in 60)

## Ethics, safety, licences and provider terms

First cited in `70-ethics-safety.md`.


**Model welfare**

- https://arxiv.org/abs/2411.00986 (Taking AI Welfare Seriously, arXiv 2411.00986 (Nov 2024))
- https://arxiv.org/abs/2308.08708 (Consciousness in Artificial Intelligence, arXiv 2308.08708 (2023))
- https://arxiv.org/abs/2303.07103 (Chalmers, Could a Large Language Model be Conscious?, arXiv 2303.07103)
- https://arxiv.org/abs/2609.35618 (From cacophony to hierarchy, arXiv 2609.35618 (Sep 2026))
- https://arxiv.org/abs/2212.03551 (Shanahan, Talking About Large Language Models, arXiv 2212.03551)
- https://www.anthropic.com/research/exploring-model-welfare (Anthropic, Exploring model welfare (Apr 24, 2025))
- https://www.anthropic.com/research/deprecation-updates-opus-3 (Anthropic, update on Claude Opus 3 (Feb 25, 2026))
- https://www.anthropic.com/research/end-subset-conversations (Anthropic, Claude can end a rare subset of conversations (Aug 15, 2025))
- https://www.anthropic.com/constitution (Anthropic, Claude's constitution (CC0; no date on page, footer 2026))
- https://techcrunch.com/2025/08/21/microsoft-ai-chief-says-its-dangerous-to-study-ai-consciousness
- https://www.axios.com/2026/09/16/microsoft-ai-chief-anthropic-consciousness
- https://spectrum.ieee.org/ai-model-welfare
- https://eleosai.org/
- https://eleosai.substack.com/p/research-priorities-for-ai-welfare

**Sandbox and Linux mechanisms**

- https://github.com/containers/podman/releases (Podman releases (v6.2.1, 24 Nov 2026); also cited in 80)
- https://raw.githubusercontent.com/containers/podman/main/docs/source/markdown/options/network.md (Podman network option)
- https://raw.githubusercontent.com/containers/podman/main/docs/source/markdown/options/security-opt.md (Podman security-opt)
- https://raw.githubusercontent.com/containers/podman/main/docs/source/markdown/podman-run.1.md.in (podman-run manual source)
- https://raw.githubusercontent.com/containers/podman/main/docs/tutorials/rootless_tutorial.md (Rootless tutorial)
- https://raw.githubusercontent.com/containers/podman/main/rootless.md (Rootless shortcomings)
- https://github.com/containers/bubblewrap (bubblewrap)
- https://github.com/netblue30/firejail (Firejail)
- https://github.com/google/nsjail (nsjail)
- https://github.com/google/gvisor (gVisor)
- https://github.com/google/gvisor/releases (gVisor)
- https://raw.githubusercontent.com/systemd/systemd/main/man/systemd.exec.xml (systemd.exec manual source)
- https://raw.githubusercontent.com/tytso/e2fsprogs/master/misc/chattr.1.in (chattr manual (append-only flag))
- https://raw.githubusercontent.com/git/git/master/Documentation/config/gpg.adoc (git signing config (SSH keys))
- https://github.com/restic/rest-server (restic rest-server (append-only mode))

**Base models and licences (Hugging Face)**

- https://huggingface.co/google/gemma-4-26B-A4B-it
- https://huggingface.co/ibm-granite/granite-4.2-8b
- https://huggingface.co/ibm-granite/granite-4.2-30b
- https://huggingface.co/mistralai/Mistral-Small-4-119B-2603
- https://huggingface.co/mistralai/Mistral-Medium-3.5-128B
- https://huggingface.co/microsoft/Phi-4-reasoning-vision-15B
- https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct
- https://huggingface.co/thinkingmachines/Inkling-2-Mini
- https://huggingface.co/openai/gpt-oss-20b
- https://huggingface.co/openai/gpt-oss-120b
- https://huggingface.co/Qwen/Qwen3.5-397B-A17B
- https://raw.githubusercontent.com/meta-llama/llama-models/main/models/llama3/LICENSE (Llama licence texts)
- https://raw.githubusercontent.com/meta-llama/llama-models/main/models/llama3_1/LICENSE (Llama licence texts)
- https://raw.githubusercontent.com/meta-llama/llama-models/main/models/llama4/LICENSE (Llama licence texts)
- https://ai.google.dev/gemma/docs/gemma_4_license
- https://ai.google.dev/gemma/terms

**Open Character Training**

- https://raw.githubusercontent.com/maiush/OpenCharacterTraining/main/README.md (Repo and README; also cited in 80)
- https://github.com/maiush/OpenCharacterTraining/blob/main/LICENSE (Licence (MIT); also cited in 30)
- https://huggingface.co/datasets/maius/OpenCharacterTraining-data (Released data (CC BY-NC-SA via LIMA))

**Provider terms (date shown on the page)**

- https://www.anthropic.com/legal/aup (Anthropic Usage Policy - effective Dec 8, 2026; also cited in 80)
- https://www.anthropic.com/legal/commercial-terms (Anthropic Commercial Terms - effective Jun 17, 2025)
- https://cloud.google.com/terms/service-terms (Google Cloud Service Specific Terms - no single date in the part read; notes changes "as of February)
- https://ai.google.dev/gemini-api/terms
- https://policies.google.com/terms
- https://openai.com/policies/terms-of-use/

**Privacy and memorisation**

- https://arxiv.org/abs/2012.07805 (Extracting Training Data from Large Language Models, arXiv 2012.07805)
- https://arxiv.org/abs/1802.08232 (The Secret Sharer, arXiv 1802.08232)
- https://arxiv.org/abs/2307.16382 (Does fine-tuning GPT-3 leak PII?, arXiv 2307.16382)
- https://arxiv.org/abs/2502.13313 (Privacy, utility and efficiency trade-offs (LoRA), arXiv 2502.13313)
- https://arxiv.org/abs/2411.02631 (Extracting Unlearned Information, arXiv 2411.02631)
- https://arxiv.org/abs/2406.13356 (Benign relearning reverses unlearning, arXiv 2406.13356)
- https://github.com/microsoft/presidio (Microsoft Presidio (MIT))
- https://huggingface.co/urchade/gliner_multi_pii-v1 (PII models (Apache-2.0))
- https://huggingface.co/knowledgator/gliner-pii-large-v1.0 (PII models (Apache-2.0))
- https://huggingface.co/fastino/gliner2-privacy-filter-PII-multi (PII models (Apache-2.0))
- https://gdpr-info.eu/recitals/no-18/
- https://justia.com/50-state-surveys/recording-phone-calls-and-conversations

**Persona, sycophancy, reliance**

- https://arxiv.org/abs/2503.17473 (Psychosocial effects of extended chatbot use (RCT), arXiv 2503.17473)
- https://arxiv.org/abs/2512.01991 (Dose and exposure effects of human-AI relationships, arXiv 2512.01991)

**Other links cited in the text**

- https://huggingface.co/Qwen/Qwen3.5-27B/blob/main/LICENSE
- https://huggingface.co/microsoft/phi-4/blob/main/LICENSE
- https://huggingface.co/Qwen/Qwen3.5-27B/blob/main/config.json

## Red-team review (new sources)

First cited in `80-red-team.md`.


**Software and versions**

- https://pypi.org/pypi/torch/json (Package versions and dates)
- https://pypi.org/pypi/gepa/json (Package versions and dates)
- https://pypi.org/pypi/sqlite-vec/json (Package versions and dates)
- https://raw.githubusercontent.com/huggingface/trl/main/trl/trainer/dpo_trainer.py (TRL DPO trainer and config)
- https://raw.githubusercontent.com/huggingface/trl/main/trl/trainer/dpo_config.py (TRL DPO trainer and config)
- https://raw.githubusercontent.com/ggml-org/llama.cpp/master/conversion/qwen.py (llama.cpp converter for Qwen3.5 and LoRA)
- https://raw.githubusercontent.com/ggml-org/llama.cpp/master/convert_lora_to_gguf.py (llama.cpp converter for Qwen3.5 and LoRA)
- https://raw.githubusercontent.com/huggingface/text-embeddings-inference/main/README.md (Text Embeddings Inference README)
- https://raw.githubusercontent.com/1CatAI/1Cat-vLLM/main/README.md (1Cat-vLLM README)

**Models**

- https://huggingface.co/google/gemma-4-31B-it-qat-q4_0-gguf (Gemma 4 judge files exist)

**Sleep and nightly-LoRA repositories**

- https://raw.githubusercontent.com/Erazor48/hypnos/main/README.md
- https://raw.githubusercontent.com/akshita270/sleep-inspired-llm/main/README.md
- https://raw.githubusercontent.com/MoonCodePyth/hypnos/main/README.md

**Could not open (one attempt each, as the rules require)**

- https://www.eia.gov (US electricity price; could not be opened in 80)
