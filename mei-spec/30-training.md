# 30 - Training pipeline (A3)

Status: DRAFT IN PROGRESS (2026-12-10). Section F1 (Open Character Training) is verified and saved; other sections are still being researched and filled in.

Tags used: **[verified: link]** = I opened the page or file today (2026-12-10). **[inferred]** = my reasoning from verified facts. **[unknown]** = could not be established.

## Summary (5 bullets)

- (pending - written last)

## Findings

### F1. Open Character Training (OCT): what the paper and the code actually do

Sources read today: paper arXiv 2511.01689 (main text + Appendix A-C) and a read-only shallow clone of the repo at commit `d1da9f0` (2025-11-24, "add introspection ablations"), plus the training fork `maiush/OpenRLHF` (branch `main`).

**Repo status**
- Licence: MIT. [verified: https://github.com/maiush/OpenCharacterTraining/blob/main/LICENSE]
- Last commit: 2025-11-24 ("add introspection ablations"); 381 commits; not archived; about 119 stars as of 2026-12-10. [verified: https://github.com/maiush/OpenCharacterTraining/commits/main/]
- So the repo has been quiet for about 12 months. Treat it as a research artifact to port, not a maintained library. [inferred]

**Pipeline stages (paper section 2, Figure 2)**
1. **Constitution** - a hand-written list of about 10 first-person trait statements ("I am ..."), each with 5 hand-written test questions. File format: `constitutions/hand-written/template.txt` (10 blocks of `trait` + 5 `questions`). [verified: https://arxiv.org/abs/2511.01689 s2.2; repo file `constitutions/hand-written/template.txt`]
2. **Prompt expansion** - `character/distillation/gen_prompts.py` asks Llama 3.3 70B (temperature 0.7, top_p 0.95) to extend each trait's 5 questions to 50 (5 hand-written + 45 generated), with a crude "more than 50% shared words = duplicate" filter. [verified: repo file `character/distillation/gen_prompts.py`]
3. **Distillation (DPO)** - a teacher answers every prompt in character (chosen answer); the untouched student answers the same prompt with no system prompt (rejected answer); train with DPO. [verified: paper s2.3; `character/distillation/teacher.py`, `student.py`, `data.py`]
4. **Introspection data** - the post-DPO model writes about itself: self-reflection (10 prompts x 1000 samples) and self-interaction (two copies of the model talk for 10 turns; 2000 conversations). [verified: paper s2.4, App. B; `character/introspection/self_reflection.py`, `self_interaction.py`]
5. **Introspection SFT** - one epoch of ordinary supervised fine-tuning on those 12,000 transcripts, started from the model with the DPO adapter already folded in. [verified: paper s2.4; `finetuning/introspection/*.sh` uses `--pretrain .../models/distilled/<model>-<persona>`]
6. **Merge** - the DPO adapter and the SFT adapter are combined linearly. The paper only says "linearly merge"; the repo script uses weights 1.0 (DPO) and 0.25 (SFT) via PEFT `add_weighted_adapter(combination_type="linear")`. [verified: paper s2.4 "Public Release"; `tools/merge_loras.py` lines 37-44]

**Models used**
- Teacher (writes chosen answers): GLM 4.5 Air, run locally in vLLM, with a prefilled `<think>` trace that restates the traits; the trace is stripped before training. [verified: paper App. A; `teacher.py` lines 134-162]
- Prompt expander: Llama 3.3 70B. [verified: paper s2.3; `gen_prompts.py` line 97]
- Students: Llama 3.1 8B Instruct, Qwen 2.5 7B Instruct, Gemma 3 4B it. All under 10B parameters "by computational constraints". [verified: paper s2.1, s5]
- Judge for evaluations: GLM 4.5 Air (temperature 0.1, top_p 0.95); robustness classifier: ModernBERT-base. [verified: paper s3.1, s3.2]

**Inference engine and precision**
- All generation uses vLLM (`from vllm import LLM`), `dtype="bfloat16"`, tensor-parallel across all visible GPUs, LoRA served through vLLM `LoRARequest` (max rank 64). [verified: `teacher.py`, `student.py`, `self_reflection.py`, `self_interaction.py`]
- Sampling for data generation: temperature 0.7, top_p 0.95, min_p 0, no top_k; repetition_penalty 1.1 comes from `character/utils.py` defaults. [verified: paper App. A/B; `character/utils.py` lines 99-127]
- Training precision: bf16 everywhere ("using bfloat16 precision (as we also do for training)"). [verified: paper App. A, B]
- Attention: the README tells you to install `flash_attn==2.7.4.post1`; the fork's `--attn_implementation` default is `flash_attention_2`. [verified: repo `README.md`; fork file `openrlhf/cli/train_dpo.py` line 207]

**Training hyperparameters (identical for Llama/Qwen/Gemma unless noted)**

| Setting | DPO stage | Introspection SFT stage | Where verified |
|---|---|---|---|
| Trainer | `openrlhf.cli.train_dpo` under `deepspeed` | `openrlhf.cli.train_sft` under `deepspeed` | `finetuning/*/*.sh` |
| LoRA rank / alpha | 64 / 128 | 64 / 128 | paper s2.3, s2.4; scripts |
| LoRA dropout | 0 (fork default) | 0 (fork default) | fork `train_dpo.py` |
| Target modules | fork default `all-linear` (Llama, Qwen); Gemma lists `q_proj k_proj v_proj o_proj gate_up_proj down_proj` | same | scripts; fork `train_dpo.py` line 251 |
| Learning rate | 5e-5 (paper prints "5^-5", a typo) | 5e-5 | paper; scripts |
| Warm-up / schedule | 10% warm-up, cosine to 10% of peak | same | scripts; fork defaults |
| Effective batch | 32 (micro-batch 2 per GPU, Qwen DPO uses 1) | 32 (micro-batch 2) | scripts |
| Epochs | 1 | 1 (a commit on 2025-09-21 reads "introspection 1 epoch instead of 3") | scripts; commit log |
| Max sequence length | 1024 tokens | 3072 tokens | scripts |
| Adam betas / clip | 0.9, 0.98 / grad-norm 1.0 | same | scripts |
| DPO beta | 0.1 | n/a | paper s2.3; scripts |
| Extra loss terms | + 0.1 x NLL on the chosen answer; + 0.001 x "KL" penalty | none | scripts; fork `dpo_trainer.py` |
| Precision | `--bf16` | `--bf16` | scripts |
| DeepSpeed | ZeRO stage 2 | ZeRO stage 2 | scripts |
| Seed | 123456 | 123456 | scripts |

Notes on the extra DPO terms (read from the fork source):
- Total loss = DPO loss + 0.1 x NLL + 0.001 x KL. [verified: https://github.com/maiush/OpenRLHF/blob/main/openrlhf/trainer/dpo_trainer.py]
- **NLL** (negative log-likelihood, the ordinary "predict the next token" loss) is taken on the chosen answer only; this is the trick from the Llama 3.1 report that stops DPO from lowering the probability of both answers. [verified: same file, `concatenated_forward`; paper s2.3]
- The **"KL" term** is not a true KL divergence: it is the mean squared difference between the trained model's and the frozen reference model's per-token log-probabilities on answer tokens (logged as `sq_approx_kl`). It keeps the tuned model close to the original. [verified: same file, `_get_batch_kl`]
- The **reference model is a second full copy** of the base model held in GPU memory (`ref_model = Actor(args.ref_pretrain, ...)`). [verified: https://github.com/maiush/OpenRLHF/blob/main/openrlhf/cli/train_dpo.py lines 40-51]

**Dataset sizes**
- Constitutions: 11 personas; 10 traits each (the "goodness"/flourishing one has 15). [verified: counted in `constitutions/hand-written/*.txt`]
- Constitution prompts: 50 per trait (5 + 45) = 500 per persona (750 for goodness). [verified: counted in `constitutions/few-shot/*.jsonl`]
- Plus the first user turn of every LIMA conversation (train + test). [verified: `teacher.py` lines 95-108] LIMA size: [unknown here - not re-checked; the dataset card is gated].
- Every prompt is answered K=5 times by the teacher (`--K 5` default), then pairs where either answer is empty, does not end in punctuation, or exceeds 1024 tokens are dropped. [verified: `teacher.py` line 194; `data.py`]
- DPO set: about 6 million tokens per model/persona on average. [verified: paper App. A]
- Introspection set: 10,000 self-reflections + 2,000 ten-turn self-interactions (1,000 "free" + 1,000 "leading") = 12,000 transcripts, about 8 million tokens. [verified: paper s2.4, App. B.3]
- Self-reflection examples are trained WITHOUT a system prompt; self-interaction examples keep a short system prompt saying "the user is another instance of you". [verified: `character/introspection/data.py`]

**Compute reported**
- The paper gives no GPU model, GPU count or GPU-hours. It only says the work was "limited in scale by computational constraints: all models fine-tuned are <10B parameters". [verified: paper s5; searched App. A-C] Compute is therefore [unknown].
- Hints from the code: the eval configs use `tensor_parallel_size: 4` (four GPUs) and `.gitignore` mentions "hpc-specific scripts", so it was run on a multi-GPU cluster. [verified: `lighteval/configs/qwen-loving.yaml`; commit log] GPU type: [unknown].

**Results that matter for Mei**
- Fine-tuned personas survive "stop role-playing" instructions better than system-prompt personas or activation steering (classifier F1, Figure 5). [verified: paper s3.2]
- Adding the introspection stage raises persona persistence in a prefill attack from 0.79/0.66/0.84 to 0.95/0.86/0.95 F1 (Llama/Qwen/Gemma). [verified: paper Table 2]
- General benchmarks (MMLU, ARC, HellaSwag, Winogrande, TruthfulQA) barely move for the benign personas; TruthfulQA drops a few points in some cases (e.g. Qwen 54.7 -> 47.4 for "loving"). [verified: paper Table 4]
- A "sycophancy" persona is one of the 11: the same method that makes a warm persona will also happily bake in flattery if the data contains it. [verified: paper Table 1]

**Oddities found while reading the code (relevant when porting)**
- `self_interaction.py` builds `leading_guidance` / `free_guidance` strings but the system template has no `{guidance}` slot, so `str.format` silently drops them; in the released code the only difference between the two halves is the greeting list. [verified: `character/introspection/self_interaction.py` lines 28-38, 149-150] The paper describes the guidance line as being appended (App. B.2), so code and paper disagree. [inferred]
- `tools/merge_loras.py` loads the SFT adapter from a folder named `<family>-test`, while the training script saves to `<family>-introspection`. [verified: `tools/merge_loras.py` line 38; `finetuning/introspection/*.sh`]
- Gemma's `gate_up_proj` target matches no usual Gemma module name (`gate_proj`, `up_proj`), so Gemma adapters probably skipped two MLP matrices. [inferred]
- README lists "Qwen/Qwen2.5-72B-Instruct"; every script uses Qwen 2.5 7B. README typo. [verified: `README.md` vs `tools/merge_loras.py` line 10]
- The fork has NO fp16 path: its DeepSpeed config only has a `bf16` block, `--load_in_4bit` asserts bf16, and without `--bf16` the model loads in the checkpoint's own dtype (`torch_dtype="auto"`). [verified: https://github.com/maiush/OpenRLHF/blob/main/openrlhf/utils/deepspeed/deepspeed_utils.py ; https://github.com/maiush/OpenRLHF/blob/main/openrlhf/models/actor.py lines 69-97]

### F2. SFT and DPO in plain words, and what the reference model costs

**SFT (supervised fine-tuning)** - show the model finished conversations and nudge its weights so it would have written the assistant's part itself. It teaches "this is how I talk". [verified: https://github.com/huggingface/trl/blob/main/docs/source/sft_trainer.md]

**DPO (Direct Preference Optimization)** - show the model one prompt with two answers, a preferred one ("chosen") and a not-preferred one ("rejected"), and nudge its weights so the chosen answer becomes more likely than the rejected one. The comparison is always made relative to a frozen copy of the starting model, called the **reference model**, so the model cannot wander off freely. **Beta** is the knob that sets how strongly the preference signal is applied relative to staying near the reference. [verified: https://github.com/huggingface/trl/blob/main/docs/source/dpo_trainer.md ; https://arxiv.org/abs/2305.18290]

**Why OCT adds an NLL term** - the TRL docs say DPO in practice works "by suppressing the likelihood of dispreferred completions rather than by increasing the likelihood of preferred ones". Left alone, both answers can become less likely. The extra NLL term (plain SFT loss on the chosen answer) prevents that. [verified: TRL `dpo_trainer.md` line 85; OCT paper s2.3]

**Memory cost of the reference model**
- Naive DPO (and the OCT fork): two full models in GPU memory, one trained and one frozen. For a 9.65B-parameter model in 16-bit that is about 19 GB + 19 GB before any training overhead. [verified: fork `train_dpo.py`; inferred arithmetic]
- **Current TRL with a LoRA adapter needs no second copy.** Source comment: "If PEFT is used, the reference model is not needed since the adapter can be disabled to revert to the initial model." The trainer switches the adapter off, runs one extra no-gradient pass to get the reference numbers, and switches it back on. Cost = extra time, not extra memory. [verified: https://github.com/huggingface/trl/blob/main/trl/trainer/dpo_trainer.py lines 1036-1044 and 1459-1467, read 2026-12-10]
- `precompute_ref_log_probs=True` computes all reference numbers once before training and stores them, so the reference pass disappears from every training step ("the reference model does not need to be kept in memory"). [verified: https://github.com/huggingface/trl/blob/main/trl/trainer/dpo_config.py lines 75-82]
- **Continuing an existing adapter:** if you hand TRL an already-trained LoRA model, it makes a frozen copy of that adapter named `"ref"` and uses "base + old adapter" as the reference. So "DPO against the plain base voice" and "DPO against last month's Mei" are two different, both supported, setups. [verified: `dpo_trainer.py` lines 745-770]
- You cannot pass a LoRA model as `ref_model`, and you cannot pass a LoRA model plus a new `peft_config` (merge first). [verified: `dpo_trainer.py` lines 629-676]

**TRL version and defaults that bite on Volta** (TRL = Hugging Face's training library; PEFT = its adapter library)
- Latest release: TRL 1.20.0, 2026-12-09; `main` is 1.21.0.dev0. Needs Python >= 3.11, torch >= 2.6.0, transformers >= 4.56.2, accelerate >= 1.12.0, peft >= 0.18.0, bitsandbytes >= 0.45.2 (as of 2026-12-10). [verified: https://pypi.org/project/trl/ ; https://github.com/huggingface/trl/blob/main/pyproject.toml]
- `DPOConfig` turns **bf16 on by default** unless `fp16` is set. On a V100 you must set `fp16=True` yourself. [verified: `dpo_config.py` line 154]
- `DPOConfig` default learning rate is 1e-6 (OCT uses 5e-5); `gradient_checkpointing` defaults to on; `max_length` defaults to 1024; `beta` defaults to 0.1. [verified: `dpo_config.py` lines 58, 113, 153-155]
- A model passed by name with no dtype loads as float32 (double the memory). Pass the dtype explicitly. [verified: `dpo_trainer.py` line 468]
- OCT's NLL term exists in TRL: `loss_type=["sigmoid","sft"]` with `loss_weights=[1.0, 0.1]`. [verified: `dpo_config.py` lines 86-93]
- OCT's squared-log-prob "KL" term has no built-in TRL switch. It would be a small custom addition, or dropped. [verified: no such option in `dpo_config.py`; inferred]
- `padding_free` (a memory saver) is "temporarily unavailable" in DPO and needs FlashAttention anyway, so it is not an option on Volta. [verified: `dpo_config.py` lines 64-69]
- With fp16 training, LoRA weights stay in 32-bit: "the fp16 grad scaler can't unscale bf16 gradients". [verified: `dpo_trainer.py` lines 811-815]
- SFT can compute the loss on assistant turns only (`assistant_only_loss=True`); TRL patches the chat template for known families (the docs name Qwen3). Whether the Qwen3.5 template is on that list: [unknown - check at build time]. [verified: `sft_trainer.md` lines 166-175]

### F3. fp16 on Volta, and what the software stack supports today

**The words**
- **fp16 / bf16** - two ways to store a number in 16 bits. fp16 keeps more digits but tops out at about 65,504; bf16 keeps fewer digits but has the same huge range as 32-bit. Volta cards only accelerate fp16. [inferred from the hardware brief]
- **Mixed precision (autocast)** - run most of the maths in 16-bit for speed and memory, keep sensitive parts in 32-bit.
- **Loss scaling (GradScaler)** - in fp16, very small gradient values round to zero. The scaler multiplies the loss by a large number before the backward pass so the gradients stay representable, divides them back before the weight update, and skips the step and lowers the multiplier if it sees an infinity or NaN ("not a number"). bf16 does not need this. [verified: PyTorch AMP docs host not reachable today; description is standard and consistent with the TRL source comment above - treat as inferred]
- **The fp16 failure mode** - an activation inside the network exceeds 65,504, becomes infinity, and the output turns into NaN. Loss scaling does not fix this; it is about the forward pass, not gradients. [inferred]

**Evidence on fp16 overflow by model family**
- Gemma 3: Transformers issue "Gemma 3 is broken with fp16" (opened 2025-03-19, closed as stale 2025-04-27). A maintainer replied that "bfloat16 is the new standard for model training, and float16 is increasingly a legacy format". [verified: https://github.com/huggingface/transformers/issues/36822]
- Gemma 4 31B / 26B: the vision tower overflowed in fp16 in vLLM; fixed in vLLM v0.22.0, issue closed 2026-12-09. [verified: https://github.com/vllm-project/vllm/issues/40290]
- Qwen3.5 family: no NaN report found today. Its config declares `dtype: bfloat16` and a separate `mamba_ssm_dtype: float32`, so the authors themselves run part of the linear-attention maths in 32-bit. fp16 behaviour is [unknown] until a smoke test is run on the real cards. [verified: https://huggingface.co/Qwen/Qwen3.5-9B/blob/main/config.json]
- General direction: model authors now develop and test in bf16; fp16 is the untested path for every 2026 model. [inferred]

**What still runs on compute capability 7.0 (as of 2026-12-10)**
- **PyTorch:** 2.15.0 (2026-10-28) ships only CUDA 13 builds and its notes say Volta "should stay on 2.14". PyTorch 2.11 (2026-03-23) had already removed Volta from the CUDA 12.8/12.9 builds, pointing to "the CUDA 12.6 builds, which continue to include Volta support". Last Volta-capable line: **2.14.x with cu126** (2.14.1 released 2026-09-30). [verified: https://github.com/pytorch/pytorch/releases/tag/v2.15.0 ; https://github.com/pytorch/pytorch/releases/tag/v2.11.0 ; https://github.com/pytorch/pytorch/issues/190385]
- **bitsandbytes** (the 4-bit loader used for QLoRA): README states NVIDIA minimum SM60, SM75+ recommended; needs PyTorch 2.6+. Volta is SM70, so it is supported but not in the recommended tier. [verified: https://raw.githubusercontent.com/bitsandbytes-foundation/bitsandbytes/main/README.md]
- **TRL 1.20.0 / PEFT >= 0.18:** pure Python on top of PyTorch; minimum torch 2.6. No GPU-generation requirement is stated. Works with torch 2.14 by version range. [verified: TRL `pyproject.toml`; inferred for sm_70]
- **Transformers:** Qwen3.8-27B's config was written by transformers 5.8.0.dev0, so a v5 release is needed for the `qwen3_5` architecture. Whether the latest v5 supports torch 2.14: [unknown - A6 pins].
- **Unsloth:** README advertises multi-GPU and current Qwen/Gemma models; its `pyproject.toml` caps `trl<=1.20.0` and `transformers<=5.18.0`. I found no statement about compute capability 7.0 (docs host blocked). Volta support: [unknown]. [verified: https://raw.githubusercontent.com/unslothai/unsloth/main/README.md ; https://raw.githubusercontent.com/unslothai/unsloth/main/pyproject.toml]
- **FlashAttention 2:** not usable on Volta (hardware brief). TRL features that need it (`padding_free`) are off the table. [verified: `dpo_config.py`; brief]
- **OCT's own trainer (OpenRLHF fork):** bf16-only, as shown in F1. It does not run on Volta without code changes.

**QLoRA** - load the frozen base model squeezed to 4 bits per weight (about a quarter of the 16-bit size), and train a small 16/32-bit LoRA adapter on top. The original paper reports matching 16-bit fine-tuning quality on its benchmarks. [verified: https://arxiv.org/abs/2305.14314] The 4-bit loader has a "compute dtype" setting; TRL's docs use bf16 and say "Use `bfloat16` for better training stability". On Volta this must be fp16 - again the less-tested path. [verified: https://github.com/huggingface/trl/blob/main/docs/source/peft_integration.md lines 432-439]

### F4. Candidate base models: what exists today (checked on the Hugging Face Hub, 2026-12-10)

| Model | Licence | Parameters | Type | Notes |
|---|---|---|---|---|
| Qwen/Qwen3.5-9B | Apache-2.0 | 9.65B | dense, `qwen3_5` | 32 layers, 16-bit weights about 19.3 GB |
| Qwen/Qwen3.5-27B | Apache-2.0 | 27.78B | dense, `qwen3_5` | card points to newer 3.6 |
| Qwen/Qwen3.6-27B | Apache-2.0 | 27.78B | dense, `qwen3_5` | card points to newer 3.8 |
| Qwen/Qwen3.8-27B | Apache-2.0 | 27.78B | dense, `qwen3_5` | 64 layers, about 55.6 GB in 16-bit; newest 27B |
| google/gemma-4-12B-it | Apache-2.0 | 11.96B | dense, `gemma4_unified` | any-to-any multimodal |
| google/gemma-4-31B-it | Apache-2.0 | 31.27B | dense, `gemma4` | |
| Qwen/Qwen4-35B-A3B | Apache-2.0 | 35B | MoE (not dense) | updated 2026-12-08; out of scope for now |

[verified: https://huggingface.co/Qwen/Qwen3.5-9B ; https://huggingface.co/Qwen/Qwen3.5-27B ; https://huggingface.co/Qwen/Qwen3.6-27B ; https://huggingface.co/Qwen/Qwen3.8-27B ; https://huggingface.co/google/gemma-4-12B-it ; https://huggingface.co/google/gemma-4-31B-it ; https://huggingface.co/Qwen/Qwen4-35B-A3B - all read through the Hub API today]

- There is no dense ~9B model in the Qwen3.6 or 3.8 lines; the newest dense 9B Qwen is 3.5. [verified: Hub listing of the Qwen organisation, 2026-12-10]
- **MoE** (mixture of experts) = a model where only a few sub-networks fire per token. The owner asked for dense models, so MoE candidates are noted but not designed for.

**The Qwen3.5 architecture is not a classic transformer - this changes the LoRA recipe**
- Each block of 4 layers is 3 x "Gated DeltaNet" (a linear-attention layer, a cheaper cousin of attention) + 1 x ordinary gated attention. For the 9B: 8 x (3 + 1) = 32 layers. [verified: https://huggingface.co/Qwen/Qwen3.5-9B model card and `config.json`]
- Module names in the weights file: ordinary attention `self_attn.{q_proj,k_proj,v_proj,o_proj}` exists only in every 4th layer; the other three have `linear_attn.{in_proj_qkv,in_proj_z,out_proj}`; every layer has `mlp.{gate_proj,up_proj,down_proj}`. [verified: safetensors header of Qwen/Qwen3.5-9B read through the Hub API]
- The checkpoint also contains a vision tower (`model.visual.*`, 27 blocks) and a multi-token-prediction head (`mtp.*`). [verified: same]
- **Consequences:** (a) the classic "q/k/v/o" LoRA target list touches only 8 of 32 layers; (b) OCT's `all-linear` default would also put adapters on the vision tower and the MTP head, which a text persona does not need. [inferred]
- The model class is `Qwen3_5ForConditionalGeneration` (a multimodal class), not a plain causal-LM class. TRL's DPO docs say "Only causal language models are supported" for PEFT models but the trainer also has a vision-language path. Whether TRL 1.20 DPO accepts this class without friction: [unknown - first smoke test].

**Chat template and thinking mode**
- Format: ChatML (`<|im_start|>role ... <|im_end|>`). [verified: Qwen3.5-9B `chat_template.jinja`]
- **Thinking is ON by default.** The generation prompt ends with `<think>\n`; with `enable_thinking=False` the template instead writes an empty `<think>\n\n</think>\n\n` block. There is no `/think` / `/no_think` text switch in this generation. [verified: same file; model card]
- Qwen3.5: the template strips earlier turns' reasoning from the history. Qwen3.8: adds `reasoning_effort` (xhigh default, medium, low) and `preserve_thinking`, on by default, which keeps earlier reasoning in the history. So the two generations format multi-turn training data differently. [verified: https://huggingface.co/Qwen/Qwen3.8-27B model card]
- Recommended sampling, non-thinking: temperature 0.7, top_p 0.8, top_k 20, presence_penalty 1.5. Thinking (3.8): temperature 1.0, top_p 0.95, top_k 20. [verified: model cards]
- Vocabulary 248,320 tokens; context 262,144 tokens. [verified: `config.json`]
- Gemma 4 uses a different template and different thinking markers; not read in the same depth today. [unknown - only licence and size verified]

### F5. Multi-GPU facts

- **DDP (one replica per card)** - each GPU holds a full copy of the model, each processes a different mini-batch, gradients are averaged. TRL launches this with `torchrun --nproc_per_node N`; effective batch = per-device batch x number of GPUs x gradient-accumulation steps. It requires the whole model to fit on ONE card. [verified: https://github.com/huggingface/trl/blob/main/docs/source/distributing_training.md]
- **device_map split (one model spread over both cards)** - half the layers live on GPU 0 and half on GPU 1; only one card works at a time, so it is no faster than one card, but it lets a model that is too big for one card train at all. TRL forces `device_map=None` in distributed mode, so the two modes cannot be mixed. [verified: `dpo_trainer.py` lines 603-605; inferred]
- TRL's own advice when one model per GPU does not fit: DeepSpeed. [verified: `distributing_training.md` line 38] DeepSpeed's fp16 path on current versions was not tested or read today: [unknown].
- **NVLink** (the bridge between the two V100s) speeds up card-to-card traffic. LoRA training sends little data between cards (only small adapter gradients in DDP; one activation tensor per step in a split), so NVLink matters little for training. [inferred]

(Further findings sections F6-F10 pending.)

## Recommended design

(pending)

## Open questions for the owner

(pending)

## Risks

(pending)

## What I would cut

(pending)

## Sources

- OCT paper: https://arxiv.org/abs/2511.01689
- OCT repo: https://github.com/maiush/OpenCharacterTraining (commit d1da9f0, 2025-11-24)
- OCT training fork: https://github.com/maiush/OpenRLHF
- (more pending)
