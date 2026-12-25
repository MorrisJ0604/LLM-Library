# Claude Multimodal and Vision Research Papers

**Anthropic has published very little research specifically about Claude's vision.** My search turned up no paper on how it is built or trained, and I know of none. These are the closest sources, plus the outside work behind vision-language models.

## From Anthropic

| # | Title | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 01 | The Claude 3 Model Family | 2024 | First Claude models with image input, with vision evaluations | [PDF](papers/system_cards/2024_Claude_3_Family.pdf) | [Anthropic](https://assets.claude.com/c6a80a657af445f40e31afac050f3bf76d3b1404.pdf) |
| 02 | Developing a computer use model (article) | 2024 | Claude reading screenshots and controlling a computer | [PDF](papers/multimodal/02_2024_Developing_Computer_Use.pdf) | [Anthropic](https://www.anthropic.com/news/developing-computer-use) |

Later system cards are in [papers/system_cards/](papers/system_cards/).

## Safety of image inputs (Anthropic researchers among co-authors)

| # | Title | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 03 | Best-of-N Jailbreaking | 2024 | Repeated prompt variations can break safeguards, including with images and audio | [PDF](papers/multimodal/03_2024_Best_of_N_Jailbreaking.pdf) | [arXiv](https://arxiv.org/abs/2412.03556) |
| 04 | Failures to Find Transferable Image Jailbreaks | 2024 | Attack images built against one vision model mostly did not work on others | [PDF](papers/multimodal/04_2024_Transferable_Image_Jailbreaks.pdf) | [arXiv](https://arxiv.org/abs/2407.15211) |

## Foundations of vision-language models (not Anthropic)

| # | Title | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 05 | Vision Transformer | 2020 | Transformers applied to images | [PDF](papers/multimodal/05_2020_Vision_Transformer.pdf) | [arXiv](https://arxiv.org/abs/2010.11929) |
| 06 | CLIP | 2021 | Connecting images and text | [PDF](papers/multimodal/06_2021_CLIP.pdf) | [arXiv](https://arxiv.org/abs/2103.00020) |
| 07 | Flamingo | 2022 | A vision-language model that learns from a few examples | [PDF](papers/multimodal/07_2022_Flamingo.pdf) | [arXiv](https://arxiv.org/abs/2204.14198) |
| 08 | LLaVA (Visual Instruction Tuning) | 2023 | Instruction tuning with images | [PDF](papers/multimodal/08_2023_LLaVA.pdf) | [arXiv](https://arxiv.org/abs/2304.08485) |

## Benchmarks (not Anthropic)

| # | Title | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 09 | MMMU | 2023 | College-level questions with images | [PDF](papers/multimodal/09_2023_MMMU.pdf) | [arXiv](https://arxiv.org/abs/2311.16502) |
| 10 | CharXiv | 2024 | Understanding charts | [PDF](papers/multimodal/10_2024_CharXiv.pdf) | [arXiv](https://arxiv.org/abs/2406.18521) |
| 11 | OSWorld | 2024 | Agents operating real computers | [PDF](papers/multimodal/11_2024_OSWorld.pdf) | [arXiv](https://arxiv.org/abs/2404.07972) |

## Where to start

The vision sections of the Claude 3 card (01) for Claude itself, and CLIP (06) for the underlying ideas.
