# OpenAI GPT System Cards — Explanation and Public Collection

**Compiled from the two answers beginning with “What is GPT System Card?”**  
**Reference date in the original collection:** December 25, 2026

---

# Part 1. What is a GPT System Card?

A **GPT System Card** is an official technical and safety document published by OpenAI to explain a particular AI model, its capabilities, limitations, safety evaluations, and deployment safeguards.

Think of it as a **technical safety report describing what a model can do, what risks it presents, and how OpenAI evaluates and mitigates those risks.**

It is different from a conventional academic research paper.

## 1. What does a System Card contain?

A typical OpenAI System Card covers these areas:

| Section | What it explains |
|---|---|
| 1. Model overview | Model name, purpose, capabilities and intended use |
| 2. Model characteristics | Text, vision, audio, reasoning and tool capabilities |
| 3. Training information | Publicly disclosed training approach and relevant details |
| 4. Capability evaluations | Mathematics, coding, reasoning, vision, audio, etc. |
| 5. Safety evaluations | How the model behaves in potentially dangerous situations |
| 6. Red teaming | Adversarial testing and discovered vulnerabilities |
| 7. Risk assessment | Cybersecurity, biological, privacy and other risks |
| 8. Mitigations | Safety filters, model training, monitoring and restrictions |
| 9. Limitations | Known weaknesses, hallucinations and failure cases |
| 10. Deployment considerations | Monitoring, safeguards and post-release improvements |

The exact sections vary across models. For example, GPT-4's System Card documents both model-level and system-level interventions and discusses remaining limitations.

## 2. Examples of OpenAI System Cards

### GPT-4 System Card
- **Publication:** March 2023
- **Focus:** General-purpose LLM
- **Document:** [Original PDF](https://cdn.openai.com/papers/gpt-4.pdf)

### GPT-4o System Card
- **Publication:** August 2024
- **Focus:** Multimodal text, audio and vision
- **Document:** [Original PDF](https://cdn.openai.com/gpt-4o-system-card.pdf)

### o3 and o4-mini System Card
- **Publication:** April 2025
- **Focus:** Reasoning and tool use
- **Document:** [Official system card](https://openai.com/index/o3-o4-mini-system-card/)

### GPT-5 System Card
- **Publication:** August 2025
- **Focus:** Unified model system
- **Document:** [Official system card](https://openai.com/index/gpt-5-system-card/)

## 3. System Card vs. Research Paper vs. Technical Report

These three document types serve different purposes.

| Feature | Research paper | Technical report | System Card |
|---|---|---|---|
| Primary purpose | Introduce research innovations | Describe technical development | Explain model capabilities and safety |
| Architecture | Often detailed | Often detailed | May be high-level |
| Training algorithms | Often detailed | Often detailed | Selectively disclosed |
| Training datasets | May be described | May be described | Limited disclosure |
| Benchmark results | Yes | Yes | Yes |
| Safety evaluations | Sometimes | Sometimes | Central focus |
| Red teaming | Sometimes | Sometimes | Common |
| Deployment safeguards | Rarely | Sometimes | Central focus |

Examples:
- **GPT-4 Technical Report:** Describes model capabilities and benchmark performance.
- **GPT-4 System Card:** Focuses on risks, evaluations, mitigations and deployment.
- **InstructGPT research paper:** Explains the SFT and RLHF training methodology.

Sources:
- [GPT-4 Technical Report](https://arxiv.org/abs/2303.08774)
- [GPT-4 System Card](https://cdn.openai.com/papers/gpt-4.pdf)
- [InstructGPT paper](https://arxiv.org/abs/2203.02155)

## 4. Why System Cards matter for model research

For each model family, it is useful to collect three types of documents:

### Type A — Research papers
Understand the scientific innovations, algorithms and training methods.

### Type B — Technical reports
Understand the architecture, engineering, infrastructure and model development.

### Type C — System Cards
Understand actual model capabilities, limitations, risks, testing and safeguards.

A useful research archive structure is:

```text
OpenAI Research/
│
├── GPT/
│   ├── Research_Papers/
│   ├── Technical_Reports/
│   └── System_Cards/
│
├── GPT_Image/
│   ├── Research_Papers/
│   ├── Technical_Reports/
│   └── System_Cards/
│
├── GPT_Audio/
│   ├── Research_Papers/
│   ├── Technical_Reports/
│   └── System_Cards/
│
└── GPT_Reasoning/
    ├── Research_Papers/
    ├── Technical_Reports/
    └── System_Cards/
```

**Important limitation:** System Cards do not necessarily disclose the complete model architecture, source code, weights, training dataset or training recipe. They are not substitutes for technical research papers.

---

# Part 2. OpenAI GPT System Cards — Public Collection and Download Links

This section reproduces the collection of GPT-family System Cards and addenda identified in the preceding answer. It includes general GPT, reasoning, coding, specialized, audio and image models.

**Master index:** [OpenAI Deployment Safety Hub](https://deploymentsafety.openai.com/)

> **Verification note:** This is a collection of links as listed in the preceding answer, not a guarantee that every URL remains live or that every document is a distinct base-model System Card. Some entries are addenda, updates, or related technical documents. Check the official Deployment Safety Hub for the authoritative current index. In particular, confirm newer 2026 entries and their URLs on the hub before treating them as verified publications.

## 1. Early GPT and reasoning models (2023–2025)

| # | System card | Publication | Download |
|---:|---|---|---|
| 1 | GPT-4 System Card* | March 2023 | [PDF](https://cdn.openai.com/papers/gpt-4.pdf) |
| 2 | GPT-4o System Card | August 2024 | [PDF](https://cdn.openai.com/gpt-4o-system-card.pdf) |
| 3 | o1-preview System Card | September 2024 | [PDF](https://cdn.openai.com/o1-preview-system-card-20240917.pdf) |
| 4 | o1 System Card | December 2024 | [PDF](https://cdn.openai.com/o1-system-card-20241205.pdf) |
| 5 | GPT-4.5 System Card | February 2025 | [PDF](https://cdn.openai.com/gpt-4-5-system-card-2272025.pdf) |
| 6 | o3 and o4-mini System Card | April 2025 | [PDF](https://cdn.openai.com/pdf/2221c875-02dc-4789-800b-e7758f3722c1/o3-and-o4-mini-system-card.pdf) |
| 7 | GPT-4o Native Image Generation Addendum | March 2025 | [PDF](https://cdn.openai.com/11998be9-5319-4302-bfbf-1167e093f1fb/Native_Image_Generation_System_Card.pdf) |

\*The GPT-4 System Card is included within the GPT-4 Technical Report rather than published as a separate standalone System Card PDF.

## 2. GPT-5 family and agent models (2025–2026)

| # | System card | Publication | Download |
|---:|---|---|---|
| 8 | GPT-5 System Card | August 2025 | [PDF](https://cdn.openai.com/gpt-5-system-card.pdf) |
| 9 | ChatGPT Agent System Card | July 2025 | [PDF](https://cdn.openai.com/pdf/839e66fc-602c-48bf-81d3-b21eacc3459d/chatgpt_agent_system_card.pdf) |
| 10 | GPT-5.1 Instant and Thinking Addendum | November 2025 | [PDF](https://cdn.openai.com/pdf/4173ec8d-1229-47db-96de-06d87147e07e/5_1_system_card.pdf) |
| 11 | GPT-5 Sensitive Conversations Addendum | October 2025 | [PDF](https://cdn.openai.com/pdf/3da476af-b937-47fb-9931-88a851620101/addendum-to-gpt-5-system-card-sensitive-conversations.pdf) |
| 12 | GPT-5.1-Codex-Max System Card | November 2025 | [PDF](https://cdn.openai.com/pdf/2a7d98b1-57e5-4147-8d0e-683894d782ae/5p1_codex_max_card_03.pdf) |
| 13 | GPT-5.2 System Card Update | December 2025 | [PDF](https://cdn.openai.com/pdf/3a4153c8-c748-4b71-8e31-aecbde944f8d/oai_5_2_system-card.pdf) |
| 14 | GPT-5.2-Codex Addendum | December 2025 | [PDF](https://cdn.openai.com/pdf/ac7c37ae-7f4c-4442-b741-2eabdeaf77e0/oai_5_2_Codex.pdf) |
| 15 | GPT-5.3 Instant System Card | March 2026 | [PDF](https://deploymentsafety.openai.com/gpt-5-3-instant/gpt-5-3-instant.pdf) |
| 16 | GPT-5.3-Codex System Card | February 2026 | [PDF](https://deploymentsafety.openai.com/gpt-5-3-codex/gpt-5-3-codex.pdf) |
| 17 | GPT-5.4 Thinking System Card | March 2026 | [PDF](https://deploymentsafety.openai.com/gpt-5-4-thinking/gpt-5-4-thinking.pdf) |
| 18 | GPT-5.5 System Card | April 2026 | [PDF](https://deploymentsafety.openai.com/gpt-5-5/gpt-5-5.pdf) |
| 19 | GPT-5.5 Instant System Card | May 2026 | [PDF](https://deploymentsafety.openai.com/gpt-5-5-instant/gpt-5-5-instant.pdf) |
| 20 | GPT-5.6 System Card | July 2026 | [PDF](https://deploymentsafety.openai.com/gpt-5-6/gpt-5-6.pdf) |
| 21 | GPT-5.6 August Updates | August 2026 | [PDF](https://deploymentsafety.openai.com/gpt-5-6-august-update/gpt-5-6-august-update.pdf) |

Official index and reference pages:
- [GPT-5 System Card](https://openai.com/index/gpt-5-system-card/)
- [GPT-5.1 System Card page](https://deploymentsafety.openai.com/gpt-5-1)
- [GPT-5.4 Thinking System Card](https://deploymentsafety.openai.com/gpt-5-4-thinking)
- [GPT-5.5 System Card](https://openai.com/index/gpt-5-5-system-card/)

## 3. GPT-6 family (2026)

| # | System card | Publication | Download |
|---:|---|---|---|
| 22 | GPT-6 Astra System Card | September 2026 | [PDF](https://deploymentsafety.openai.com/gpt-6-astra/gpt-6-astra.pdf) |
| 23 | GPT-6.1 Sol Addendum | September 2026 | [PDF](https://deploymentsafety.openai.com/gpt-6-1-sol/gpt-6-1-sol.pdf) |
| 24 | GPT-6.1 Terra Addendum | October 2026 | [PDF](https://deploymentsafety.openai.com/gpt-6-1-terra/gpt-6-1-terra.pdf) |
| 25 | GPT-6 Sol and Luna October Update | October 2026 | [PDF](https://deploymentsafety.openai.com/gpt-6-october/gpt-6-october.pdf) |
| 26 | GPT-6 Luna October Addendum | October 2026 | [PDF](https://deploymentsafety.openai.com/gpt-6-luna-october-28-2026-addendum/gpt-6-luna-october-28-2026-addendum.pdf) |
| 27 | GPT-6.2 System Card (Astra and Sol) | November 2026 | [PDF](https://deploymentsafety.openai.com/gpt-6-2-astra-sol/gpt-6-2-astra-sol.pdf) |
| 28 | GPT-6.2 in ChatGPT System Card | November 2026 | [PDF](https://deploymentsafety.openai.com/gpt-6-2-chatgpt/gpt-6-2-chatgpt.pdf) |
| 29 | GPT-6 Cyber System Card | November 2026 | [PDF](https://deploymentsafety.openai.com/gpt-6-cyber/gpt-6-cyber.pdf) |
| 30 | GPT-6.2 Cyber System Card | December 2026 | [PDF](https://deploymentsafety.openai.com/gpt-6-2-cyber/gpt-6-2-cyber.pdf) |
| 31 | GPT-6.3 Astra System Card | December 2026 | [PDF](https://deploymentsafety.openai.com/gpt-6-3-astra/gpt-6-3-astra.pdf) |
| 32 | GPT-Ada Addendum to GPT-6.3 Astra | December 2026 | [PDF](https://deploymentsafety.openai.com/gpt-ada/gpt-ada.pdf) |

The GPT-6.1 cards are described as addenda to the GPT-6 Astra System Card in the original collection. Read any addenda together with their base card if the links resolve to official documents.

## 4. Specialized GPT models

| # | System card | Publication | Download |
|---:|---|---|---|
| 33 | GPT-Rosalind-5.5 System Card | June 2026 | [PDF](https://deploymentsafety.openai.com/gpt-rosalind-5-5/gpt-rosalind-5-5.pdf) |
| 34 | GPT-Rosalind-6 System Card Addendum | October 2026 | [PDF](https://deploymentsafety.openai.com/gpt-rosalind-6/gpt-rosalind-6.pdf) |

These entries were described as specialized models for biological research, drug discovery and translational medicine. Verify the publication details and links through the official index.

## 5. Audio and image model System Cards

| # | System card | Publication | Download |
|---:|---|---|---|
| 35 | GPT-Live-1 System Card | July 2026 | [PDF](https://deploymentsafety.openai.com/gpt-live/gpt-live.pdf) |
| 36 | GPT-Live-1.1 System Card | October 2026 | [PDF](https://deploymentsafety.openai.com/gpt-live-1-1/gpt-live-1-1.pdf) |
| 37 | GPT-Live-1.2 System Card | December 2026 | [PDF](https://deploymentsafety.openai.com/gpt-live-1-2/gpt-live-1-2.pdf) |
| 38 | ChatGPT Images 2.6 System Card | November 2026 | [PDF](https://deploymentsafety.openai.com/chatgpt-images-2-6/chatgpt-images-2-6.pdf) |

## 6. Related OpenAI system cards (not GPT-branded)

These were included as related OpenAI safety documents, but they are not GPT model System Cards:

| Document | Date | Official document |
|---|---|---|
| Sound System Card | December 2026 | [PDF](https://deploymentsafety.openai.com/sound/sound.pdf) |
| Dots for ChatGPT Plus System Card | December 2026 | [Official Deployment Safety Hub](https://deploymentsafety.openai.com/) |

---

# Collection summary

The preceding collection listed **38 GPT-family System Cards and addenda**, across general GPT, reasoning, coding, specialized, audio and image models. This count includes addenda and updates; it does not mean there are 38 independent base-model architectures.

Suggested archive structure:

```text
OpenAI_System_Cards/
├── GPT_4/
├── GPT_4o/
├── GPT_4_5/
├── O1_O3_O4/
├── GPT_5/
├── GPT_5_Codex/
├── GPT_6/
├── GPT_6_Cyber/
├── GPT_Rosalind/
├── GPT_Live/
└── GPT_Images/
```

**Authoritative place to check for additions or corrections:** [OpenAI Deployment Safety Hub](https://deploymentsafety.openai.com/).
