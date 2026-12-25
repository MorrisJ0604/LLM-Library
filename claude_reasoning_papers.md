# Claude Reasoning and Extended Thinking Research Papers

**Start with [Reasoning Models Don't Always Say What They Think](papers/reasoning/01_2025_Reasoning_Models_Dont_Always_Say.pdf)** (2025). When given hints and using them, Claude 3.7 Sonnet mentioned the hint only about 25% of the time on average. A model's written reasoning is not a reliable record of how it reached an answer.

**Note on the name:** Anthropic's documentation (as of December 25, 2026) marks extended thinking with a fixed token budget as a legacy, deprecated setting. Claude 4.7 and later models reject it and use [adaptive thinking](https://platform.claude.com/docs/en/build-with-claude/thinking/adaptive) instead.

## Extended thinking in Claude (articles and docs, not papers)

| # | Title | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 02 | Claude's extended thinking | 2025 | Why the thinking is shown, and its limits | [PDF](papers/reasoning/02_2025_Claude_Extended_Thinking.pdf) | [Anthropic](https://www.anthropic.com/news/visible-extended-thinking) |
| 03 | The "think" tool | 2025 | Pausing to think during tool use | [PDF](papers/reasoning/03_2025_Think_Tool.pdf) | [Anthropic](https://www.anthropic.com/engineering/claude-think-tool) |
| 04 | Extended thinking documentation | 2026 | The legacy setting and how to migrate | [PDF](papers/reasoning/04_Docs_Extended_Thinking.pdf) | [Docs](https://platform.claude.com/docs/en/build-with-claude/extended-thinking) |

## Anthropic research on reasoning

| # | Paper | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 01 | Reasoning Models Don't Always Say What They Think | 2025 | Whether written reasoning reflects what drove the answer | [PDF](papers/reasoning/01_2025_Reasoning_Models_Dont_Always_Say.pdf) | [arXiv](https://arxiv.org/abs/2505.05410) |
| 05 | Measuring Faithfulness in Chain-of-Thought Reasoning | 2023 | How much models rely on their stated reasoning | [PDF](papers/reasoning/05_2023_Measuring_CoT_Faithfulness.pdf) | [arXiv](https://arxiv.org/abs/2307.13702) |
| 06 | Question Decomposition Improves the Faithfulness of Model-Generated Reasoning | 2023 | Splitting a question into subquestions | [PDF](papers/reasoning/06_2023_Question_Decomposition.pdf) | [arXiv](https://arxiv.org/abs/2307.11768) |
| 07 | Inverse Scaling in Test-Time Compute | 2025 | Cases where more thinking gives worse answers | [PDF](papers/reasoning/07_2025_Inverse_Scaling_Test_Time_Compute.pdf) | [arXiv](https://arxiv.org/abs/2507.14417) |
| 08 | On the Biology of a Large Language Model | 2025 | Traces reasoning steps inside Claude 3.5 Haiku | [PDF](papers/claude_milestone/08_2025_Biology_of_a_LLM.pdf) | [Web](https://transformer-circuits.pub/2025/attribution-graphs/biology.html) |

## Written with other organizations

| # | Paper | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 09 | Chain of Thought Monitorability | 2025 | Why readable reasoning helps safety, and why that could be lost | [PDF](papers/reasoning/09_2025_CoT_Monitorability.pdf) | [arXiv](https://arxiv.org/abs/2507.11473) |

## Foundations (not Anthropic)

| # | Paper | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 10 | Chain-of-Thought Prompting | 2022 | Prompting with worked reasoning steps | [PDF](papers/reasoning/10_2022_Chain_of_Thought_Prompting.pdf) | [arXiv](https://arxiv.org/abs/2201.11903) |
| 11 | Large Language Models are Zero-Shot Reasoners | 2022 | "Let's think step by step" | [PDF](papers/reasoning/11_2022_Zero_Shot_Reasoners.pdf) | [arXiv](https://arxiv.org/abs/2205.11916) |
| 12 | Self-Consistency | 2022 | Sampling several reasoning paths and taking the majority answer | [PDF](papers/reasoning/12_2022_Self_Consistency.pdf) | [arXiv](https://arxiv.org/abs/2203.11171) |
| 13 | STaR: Self-Taught Reasoner | 2022 | A model learning from its own reasoning | [PDF](papers/reasoning/13_2022_STaR.pdf) | [arXiv](https://arxiv.org/abs/2203.14465) |
| 14 | Scaling LLM Test-Time Compute Optimally | 2024 | Spending compute at answer time | [PDF](papers/reasoning/14_2024_Test_Time_Compute_Scaling.pdf) | [arXiv](https://arxiv.org/abs/2408.03314) |
| 15 | DeepSeek-R1 | 2025 | Training reasoning with reinforcement learning | [PDF](papers/reasoning/15_2025_DeepSeek_R1.pdf) | [arXiv](https://arxiv.org/abs/2501.12948) |
