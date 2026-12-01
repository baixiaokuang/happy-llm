# Colab notebook plan and index

## TL;DR

- The eight numbered chapters have **24 Chinese-language notebooks**. All 96 code cells passed on Colab T4 runtimes. Each lesson title in the table opens its notebook in the corresponding chapter folder.
- Start with Chapter 1 for NLP fundamentals or Chapter 2 to inspect attention weights. Each notebook includes the setup it needs to run independently.
- Chapter 6 combines pretraining and data preparation in one lesson. The training and RL chapters use small examples that fit in a single Colab session.
- Covering all seven community supplements would bring the target to **31 notebooks**. Two supplements already have notebooks to adapt.

## Chapters and notebook counts

Each numbered item in a table row is one notebook, in reading order. The section numbers match the chapter Markdown. Counts refer to the finished set of chapter companions.

| Chapter and source | Count | Notebook topics and exercises |
| --- | ---: | --- |
| [1. NLP fundamentals](chapter1/第一章%20NLP基础概念.md) | 1 | **1. [NLP fundamentals](chapter1/chapter1_nlp_basics.ipynb) (§§1.1–1.4).** Keep the existing notebook covering segmentation, word counts, bigrams, and Word2Vec training pairs. |
| [2. Transformer architecture](chapter2/第二章%20Transformer架构.md) | 3 | **1. [Attention](chapter2/01_attention.ipynb) (§2.1).** Inspect attention weights, apply a causal mask, and split the calculation across heads.<br>**2. [Encoder and decoder blocks](chapter2/02_encoder_decoder_blocks.ipynb) (§2.2).** Trace residual connections, normalization, and cross-attention on a toy sequence.<br>**3. [Assemble a Transformer](chapter2/03_assemble_transformer.ipynb) (§2.3).** Add token embeddings and positional encodings, then check the full model’s output shape. |
| [3. Pretrained language models](chapter3/第三章%20预训练语言模型.md) | 3 | **1. [Encoder-only](chapter3/01_encoder_only.ipynb) (§3.1).** Mask a token in BERT and compare its training objective with RoBERTa and ALBERT.<br>**2. [Encoder–decoder](chapter3/02_t5_span_corruption.ipynb) (§3.2).** Construct a T5 span-corruption input and reconstruct the target.<br>**3. [Decoder-only](chapter3/03_decoder_only.ipynb) (§3.3).** Build next-token targets for GPT, then compare attention masks and objectives with LLaMA and GLM. |
| [4. Large language models](chapter4/第四章%20大语言模型.md) | 2 | **1. [Capabilities and limits](chapter4/01_capabilities_and_limits.ipynb) (§4.1).** Try zero-shot and few-shot prompts with a small instruction model and check claims against supplied facts.<br>**2. [Training stages](chapter4/02_training_stages.ipynb) (§4.2).** Follow one example through pretraining text, an SFT instruction–answer pair, and preference feedback for RLHF. |
| [5. Build a language model from scratch](chapter5/第五章%20动手搭建大模型.md) | 4 | **1. [Tiny LLaMA 2](chapter5/01_tiny_llama2.ipynb) (§5.1).** Assemble RMSNorm, rotary attention, and decoder layers and run a forward pass.<br>**2. [Train a tokenizer](chapter5/02_train_tokenizer.ipynb) (§5.2 and §5.3.2).** Fit BPE on a small corpus and check an encode/decode round trip.<br>**3. [Pretrain](chapter5/03_pretrain.ipynb) (§5.3.1–5.3.4).** Create next-token batches, train briefly, and reload a checkpoint.<br>**4. [Fine-tune and generate](chapter5/04_sft_generation.ipynb) (§5.3.3, §5.3.5–5.3.6).** Inspect assistant-token labels, run an SFT update, and sample a continuation. |
| [6. Practical model training](chapter6/第六章%20大模型训练流程实践.md) | 4 | **1. [Transformers pretraining](chapter6/01_transformers_pretrain.ipynb) (§6.1).** Pack a small corpus and run a Trainer update with a tiny Qwen configuration.<br>**2. [Supervised fine-tuning](chapter6/02_supervised_finetuning.ipynb) (§6.2).** Format a multi-turn conversation, check the label mask, and train on it.<br>**3. [Efficient fine-tuning](chapter6/03_lora.ipynb) (§6.3).** Count trainable parameters, update a LoRA adapter, and examine what QLoRA quantizes.<br>**4. [Preference alignment](chapter6/04_preference_alignment.ipynb) (§6.4).** Build chosen/rejected pairs and calculate a DPO loss, with the chapter’s reward-model draft as further reading. |
| [7. LLM applications](chapter7/第七章%20大模型应用.md) | 3 | **1. [Evaluation](chapter7/01_evaluation.ipynb) (§7.1).** Score a small labeled set and inspect a failure hidden by the aggregate score.<br>**2. [RAG](chapter7/02_rag.ipynb) (§7.2).** Chunk a few documents, retrieve supporting text, and check whether an answer cites the right passage.<br>**3. [Agents](chapter7/03_agent_tools.ipynb) (§7.3).** Trace a tool call and its result through a small agent using a local tool. |
| [8. Reinforcement learning for LLMs](chapter8/第八章%20大模型强化学习.md) | 4 | **1. [GRPO](chapter8/01_grpo.ipynb) (§8.1).** Compute rewards and group-relative advantages for several answers to one question.<br>**2. [On-policy distillation](chapter8/02_on_policy_distillation.ipynb) (§8.2).** Compare teacher and student log probabilities along the same sampled response.<br>**3. [Search-R1](chapter8/03_search_r1.ipynb) (§8.3).** Retrieve from a small local corpus and inspect which retrieved tokens are excluded from the loss.<br>**4. [ReTool](chapter8/04_retool.ipynb) (§8.4).** Trace a calculator call and mask the tool’s feedback when scoring the model’s answer. |
| **Core total** | **24** | **24 verified on Colab T4.** |

## Opening the notebooks

Choose **Open in Colab** in any chapter to run its notebook directly from the fork. The lesson titles above open the notebook files in `docs/chapterN/`, beside the chapter Markdown. To test a local edit, choose **File → Upload notebook** in Colab or run the file with the CLI.

Chapter 6 also contains three earlier notebooks. Its §6.1 companion combines data preparation, model setup, and a Trainer update in a small Colab example. The original examples remain available in [pretrain.ipynb](chapter6/code/pretrain.ipynb) and [process_dataset.ipynb](chapter6/code/process_dataset.ipynb). Tokenizer notes related to Chapter 5 are in [whole.ipynb](chapter6/code/whole.ipynb).

## Learning and verification order

1. **Foundations (Chapters 2–4, 8 notebooks).** Start with attention. The first acceptance check is that adding a causal mask makes every attention weight above the diagonal zero. Use the existing Chapter 1 notebook as the format reference.
2. **Training (Chapters 5–6, 8 notebooks).** Chapter 5 implements the training loop. Chapter 6 teaches the Transformers and PEFT equivalents. Give each notebook enough setup to build a tiny model, tokenizer, or sample batch from a fresh runtime, even when the preceding lesson produces a similar artifact.
3. **Applications and RL (Chapters 7–8, 7 notebooks).** Provide a local example for retrieval and tool use. Show the PyTRIO training scripts as optional extensions for readers with service access. Keep a complete, runnable exercise for each of the four RL methods.

For each new companion, run all cells on a fresh Colab T4, check the lesson’s expected output, and release the session. Keep small datasets and short training runs as the defaults. Mark any full-scale or multi-GPU command as an extension. For lessons that teach GPU training, also verify that the model and batch use CUDA. [Colab testing runbook](testing-notebooks-with-colab.md)

**Verification on 2026-12-01.** Nine notebooks ran on individual T4 runtimes. After Colab temporarily stopped allocating T4s, the other fifteen ran on one newly allocated T4, each in its own Python environment, fresh Jupyter kernel, and working directory. The executed copies matched the local notebook sources. The model-training exercises used CUDA.

## Community supplements

The repository lists seven contributed topics under `Extra-Chapter/`. If the project also covers that collection, plan **one notebook per topic**, alongside the topic README. That brings the combined target to **31**. [Supplement index](../Extra-Chapter/Readme.md)

| Topic | Count | Starting point |
| --- | ---: | --- |
| Architectural-document RAG (CDDRS) | 1 | Adapt the [existing notebook](../Extra-Chapter/CDDRS/CDDRS.ipynb). |
| Fine-tuning a small language model | 1 | Adapt the [existing notebook](../Extra-Chapter/why-fine-tune-small-large-language-models/why-fine-tune-small-large-language-models.ipynb). |
| Generation methods | 1 | Compare greedy decoding and sampling on the same logits. |
| Text data processing | 1 | Turn text into token IDs, sliding windows, and embeddings. |
| Transformer module details | 1 | Trace how the PyTorch modules connect on a short sequence. |
| s1 thinking budget | 1 | Compare two generation budgets on a small example. |
| Vision–language model fine-tuning | 1 | Exercise the vision-to-language connector with a small batch that fits a T4. |
