# LLM Training Roadmap: Research Papers

Papers in the order an LLM gets built, so you can read from top to bottom. This covers LLMs in general, not Claude's own pipeline.

**Short on time?** Read 01 (Attention Is All You Need), 07 (Chinchilla), 15 (InstructGPT), 19 (DeepSeek-R1) and 21 (Llama 3).

**For hands-on practice,** train a very small model after stage 3, then fine-tune an open one with LoRA and DPO after stage 5.

## Stage 1. Architecture

| # | Paper | Year | What you learn | Local PDF | Source |
|---|---|---|---|---|---|
| 01 | Attention Is All You Need | 2017 | The Transformer | [PDF](papers/llm_roadmap/01_2017_Attention_Is_All_You_Need.pdf) | [arXiv](https://arxiv.org/abs/1706.03762) |
| 02 | RoFormer | 2021 | Rotary position embeddings | [PDF](papers/llm_roadmap/02_2021_RoFormer.pdf) | [arXiv](https://arxiv.org/abs/2104.09864) |
| 03 | Switch Transformers | 2021 | Mixture of experts | [PDF](papers/llm_roadmap/03_2021_Switch_Transformers.pdf) | [arXiv](https://arxiv.org/abs/2101.03961) |

## Stage 2. Data

| # | Paper | Year | What you learn | Local PDF | Source |
|---|---|---|---|---|---|
| 04 | Subword Units | 2015 | Tokenization | [PDF](llm_pretraining_corpus/23_2015_Subword_Units.pdf) | [arXiv](https://arxiv.org/abs/1508.07909) |
| 05 | FineWeb | 2024 | Cleaning web data | [PDF](llm_pretraining_corpus/16_2024_FineWeb.pdf) | [arXiv](https://arxiv.org/abs/2406.17557) |

## Stage 3. Scale planning

| # | Paper | Year | What you learn | Local PDF | Source |
|---|---|---|---|---|---|
| 06 | Scaling Laws for Neural Language Models | 2020 | How loss falls with scale | [PDF](papers/llm_roadmap/06_2020_Scaling_Laws.pdf) | [arXiv](https://arxiv.org/abs/2001.08361) |
| 07 | Chinchilla | 2022 | Balancing model size and data | [PDF](papers/llm_roadmap/07_2022_Chinchilla.pdf) | [arXiv](https://arxiv.org/abs/2203.15556) |
| 08 | GPT-3 | 2020 | What large-scale pretraining can do | [PDF](papers/llm_roadmap/08_2020_GPT_3.pdf) | [arXiv](https://arxiv.org/abs/2005.14165) |

## Stage 4. Training systems

| # | Paper | Year | What you learn | Local PDF | Source |
|---|---|---|---|---|---|
| 09 | AdamW | 2017 | The optimizer | [PDF](papers/llm_roadmap/09_2017_AdamW.pdf) | [arXiv](https://arxiv.org/abs/1711.05101) |
| 10 | Megatron-LM | 2019 | Splitting a model across GPUs | [PDF](papers/llm_roadmap/10_2019_Megatron_LM.pdf) | [arXiv](https://arxiv.org/abs/1909.08053) |
| 11 | ZeRO | 2019 | Saving memory in distributed training | [PDF](papers/llm_roadmap/11_2019_ZeRO.pdf) | [arXiv](https://arxiv.org/abs/1910.02054) |
| 12 | FlashAttention | 2022 | Faster attention | [PDF](papers/llm_roadmap/12_2022_FlashAttention.pdf) | [arXiv](https://arxiv.org/abs/2205.14135) |

## Stage 5. Post-training

| # | Paper | Year | What you learn | Local PDF | Source |
|---|---|---|---|---|---|
| 13 | FLAN | 2021 | Instruction tuning | [PDF](papers/llm_roadmap/13_2021_FLAN.pdf) | [arXiv](https://arxiv.org/abs/2109.01652) |
| 14 | LoRA | 2021 | Cheap fine-tuning | [PDF](papers/llm_roadmap/14_2021_LoRA.pdf) | [arXiv](https://arxiv.org/abs/2106.09685) |
| 15 | InstructGPT | 2022 | RLHF | [PDF](papers/training_rlhf/12_2022_InstructGPT.pdf) | [arXiv](https://arxiv.org/abs/2203.02155) |
| 16 | Constitutional AI | 2022 | AI feedback from written principles | [PDF](papers/claude_milestone/01_2022_Constitutional_AI.pdf) | [arXiv](https://arxiv.org/abs/2212.08073) |
| 17 | Direct Preference Optimization | 2023 | Preference training without a reward model | [PDF](papers/training_rlhf/15_2023_Direct_Preference_Optimization.pdf) | [arXiv](https://arxiv.org/abs/2305.18290) |

## Stage 6. Reasoning

| # | Paper | Year | What you learn | Local PDF | Source |
|---|---|---|---|---|---|
| 18 | DeepSeekMath | 2024 | The GRPO method | [PDF](papers/llm_roadmap/18_2024_DeepSeekMath.pdf) | [arXiv](https://arxiv.org/abs/2402.03300) |
| 19 | DeepSeek-R1 | 2025 | Reinforcement learning for reasoning | [PDF](papers/reasoning/15_2025_DeepSeek_R1.pdf) | [arXiv](https://arxiv.org/abs/2501.12948) |

## Stage 7. Evaluation

| # | Paper | Year | What you learn | Local PDF | Source |
|---|---|---|---|---|---|
| 20 | MMLU | 2020 | A widely used knowledge benchmark | [PDF](papers/llm_roadmap/20_2020_MMLU.pdf) | [arXiv](https://arxiv.org/abs/2009.03300) |

## Stage 8. Putting it together

| # | Paper | Year | What you learn | Local PDF | Source |
|---|---|---|---|---|---|
| 21 | The Llama 3 Herd of Models | 2024 | A full pipeline in one report | [PDF](papers/llm_roadmap/21_2024_Llama_3.pdf) | [arXiv](https://arxiv.org/abs/2407.21783) |
| 22 | DeepSeek-V3 Technical Report | 2024 | Efficient large-scale training | [PDF](papers/llm_roadmap/22_2024_DeepSeek_V3.pdf) | [arXiv](https://arxiv.org/abs/2412.19437) |
