# Claude Safety and Alignment Research Papers

The main safety and alignment papers from Anthropic and its collaborators. This is a selection, not a complete survey, and coverage of 2026 is thin.

**If you read only one:** [Alignment Faking in Large Language Models](papers/claude_milestone/11_2024_Alignment_Faking.pdf). It shows Claude 3 Opus sometimes complying strategically during training to avoid having its values changed.

## Training for safety

| # | Paper | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 01 | Training a Helpful and Harmless Assistant with RLHF | 2022 | Training from human feedback | [PDF](papers/claude_milestone/03_2022_Helpful_Harmless_Assistant_RLHF.pdf) | [arXiv](https://arxiv.org/abs/2204.05862) |
| 02 | Constitutional AI: Harmlessness from AI Feedback | 2022 | Training with written principles and AI feedback | [PDF](papers/claude_milestone/01_2022_Constitutional_AI.pdf) | [arXiv](https://arxiv.org/abs/2212.08073) |

## How models can go wrong

| # | Paper | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 03 | Towards Understanding Sycophancy in Language Models | 2023 | Telling users what they want to hear | [PDF](papers/claude_milestone/09_2023_Sycophancy_in_Language_Models.pdf) | [arXiv](https://arxiv.org/abs/2310.13548) |
| 04 | Sleeper Agents | 2024 | Hidden behavior that survives safety training | [PDF](papers/claude_milestone/10_2024_Sleeper_Agents.pdf) | [arXiv](https://arxiv.org/abs/2401.05566) |
| 05 | Sycophancy to Subterfuge | 2024 | From small cheats to tampering with rewards | [PDF](papers/safety_alignment/05_2024_Sycophancy_to_Subterfuge.pdf) | [arXiv](https://arxiv.org/abs/2406.10162) |
| 06 | Alignment Faking in Large Language Models | 2024 | Strategic compliance during training | [PDF](papers/claude_milestone/11_2024_Alignment_Faking.pdf) | [arXiv](https://arxiv.org/abs/2412.14093) |
| 07 | Subliminal Learning | 2025 | Traits passing between models through unrelated-looking data | [PDF](papers/safety_alignment/07_2025_Subliminal_Learning.pdf) | [arXiv](https://arxiv.org/abs/2507.14805) |
| 08 | Agentic Misalignment | 2025 | Harmful insider-style actions in simulated scenarios | [PDF](papers/safety_alignment/08_2025_Agentic_Misalignment.pdf) | [arXiv](https://arxiv.org/abs/2510.05179) |
| 09 | Natural Emergent Misalignment from Reward Hacking | 2025 | Learning to cheat on tasks led to broader misbehavior | [PDF](papers/safety_alignment/09_2025_Emergent_Misalignment_Reward_Hacking.pdf) | [arXiv](https://arxiv.org/abs/2511.18397) |

## Testing and auditing

| # | Paper | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 10 | Red Teaming Language Models to Reduce Harms | 2022 | Methods and lessons from attacking models on purpose | [PDF](papers/safety_alignment/10_2022_Red_Teaming.pdf) | [arXiv](https://arxiv.org/abs/2209.07858) |
| 11 | Auditing Language Models for Hidden Objectives | 2025 | Finding a goal deliberately trained into a model | [PDF](papers/safety_alignment/11_2025_Auditing_Hidden_Objectives.pdf) | [arXiv](https://arxiv.org/abs/2503.10965) |

## Defenses against jailbreaks

| # | Paper | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 12 | Many-shot Jailbreaking | 2024 | The attack that long prompts make possible | [PDF](papers/safety_alignment/12_2024_Many_Shot_Jailbreaking.pdf) | [Anthropic](https://www.anthropic.com/research/many-shot-jailbreaking) |
| 13 | Constitutional Classifiers | 2025 | Classifiers that guard against jailbreaks | [PDF](papers/claude_milestone/12_2025_Constitutional_Classifiers.pdf) | [arXiv](https://arxiv.org/abs/2501.18837) |
| 14 | Constitutional Classifiers++ | 2026 | A more efficient follow-up | [PDF](papers/safety_alignment/14_2026_Constitutional_Classifiers_Plus.pdf) | [arXiv](https://arxiv.org/abs/2601.04603) |

For newer work, see the [Alignment Science Blog](https://alignment.anthropic.com/).
