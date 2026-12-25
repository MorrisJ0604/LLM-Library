# Claude Milestone Research Papers

If you want just one, read **Constitutional AI: Harmlessness from AI Feedback** (Bai et al., 2022). It introduced the method most associated with Claude: the model critiques and revises its own answers against a written set of principles, then learns from AI-generated preference feedback in place of human labels for harmlessness.

The papers below are from Anthropic, the company that makes Claude.

## Foundations of the assistant

| # | Paper | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 01 | Constitutional AI: Harmlessness from AI Feedback | 2022 | Training with written principles and AI feedback | [PDF](papers/claude_milestone/01_2022_Constitutional_AI.pdf) | [arXiv](https://arxiv.org/abs/2212.08073) |
| 02 | A General Language Assistant as a Laboratory for Alignment | 2021 | Frames the "helpful, honest, harmless" goal | [PDF](papers/claude_milestone/02_2021_General_Language_Assistant_Alignment.pdf) | [arXiv](https://arxiv.org/abs/2112.00861) |
| 03 | Training a Helpful and Harmless Assistant with RLHF | 2022 | Training from human feedback | [PDF](papers/claude_milestone/03_2022_Helpful_Harmless_Assistant_RLHF.pdf) | [arXiv](https://arxiv.org/abs/2204.05862) |
| 04 | Language Models (Mostly) Know What They Know | 2022 | Whether models can judge their own correctness | [PDF](papers/claude_milestone/04_2022_Language_Models_Mostly_Know.pdf) | [arXiv](https://arxiv.org/abs/2207.05221) |

## Interpretability (looking inside the model)

| # | Paper | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 05 | A Mathematical Framework for Transformer Circuits | 2021 | A way to analyze how transformers compute | [PDF](papers/claude_milestone/05_2021_Transformer_Circuits_Framework.pdf) | [Web](https://transformer-circuits.pub/2021/framework/index.html) |
| 06 | Towards Monosemanticity | 2023 | Breaks a small model into understandable features | [PDF](papers/claude_milestone/06_2023_Towards_Monosemanticity.pdf) | [Web](https://transformer-circuits.pub/2023/monosemantic-features/index.html) |
| 07 | Scaling Monosemanticity | 2024 | Applies this to Claude 3 Sonnet | [PDF](papers/claude_milestone/07_2024_Scaling_Monosemanticity.pdf) | [Web](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html) |
| 08 | On the Biology of a Large Language Model | 2025 | Traces reasoning steps inside Claude 3.5 Haiku | [PDF](papers/claude_milestone/08_2025_Biology_of_a_LLM.pdf) | [Web](https://transformer-circuits.pub/2025/attribution-graphs/biology.html) |

## Safety

| # | Paper | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 09 | Towards Understanding Sycophancy in Language Models | 2023 | Why models tell users what they want to hear | [PDF](papers/claude_milestone/09_2023_Sycophancy_in_Language_Models.pdf) | [arXiv](https://arxiv.org/abs/2310.13548) |
| 10 | Sleeper Agents | 2024 | Hidden behaviors that survive safety training | [PDF](papers/claude_milestone/10_2024_Sleeper_Agents.pdf) | [arXiv](https://arxiv.org/abs/2401.05566) |
| 11 | Alignment Faking in Large Language Models | 2024 | A model complying strategically during training | [PDF](papers/claude_milestone/11_2024_Alignment_Faking.pdf) | [arXiv](https://arxiv.org/abs/2412.14093) |
| 12 | Constitutional Classifiers | 2025 | Defenses against jailbreaks | [PDF](papers/claude_milestone/12_2025_Constitutional_Classifiers.pdf) | [arXiv](https://arxiv.org/abs/2501.18837) |

## Suggested reading order

Constitutional AI (01), then Scaling Monosemanticity (07), then Alignment Faking (11). That gives you training, internals and safety.

---

*This is a selection made from memory, and there may be newer work that it misses. PDFs 05–08 were printed from web pages, so interactive figures are static or may be missing; use the web version for those.*
