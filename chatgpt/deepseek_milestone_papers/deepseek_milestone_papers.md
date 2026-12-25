# DeepSeek milestone research papers (2024–2026)

**Research bibliography · As of December 25, 2026**

DeepSeek's development connects several important research directions:

1. Efficient large-scale language model training.
2. Mixture-of-Experts (MoE) architecture.
3. Mathematical reasoning and reinforcement learning.
4. Coding intelligence and formal theorem proving.
5. Multimodal understanding and generation.
6. Long-context processing and memory efficiency.
7. Agentic reasoning and tool use.

Two particularly important milestones are **DeepSeek-V3 (December 2024)**, a major achievement in efficient large-scale model architecture and training, and **DeepSeek-R1 (January 2025)**, a major milestone in reinforcement-learning-based reasoning.

## 1. DeepSeek's foundational research

### 1. DeepSeek LLM: Scaling Open-Source Language Models with Longtermism (January 5, 2024)

- **Authors:** DeepSeek-AI, Xiao Bi, Deli Chen, Guanting Chen, et al.
- **Publication:** arXiv:2401.02954.
- **Research type:** Technical research paper.
- **Main contributions:**
  - Investigates scaling laws for 7B and 67B models.
  - Develops a pretraining corpus containing 2 trillion tokens.
  - Introduces DeepSeek Chat models through supervised fine-tuning (SFT) and Direct Preference Optimization (DPO).
  - Establishes the original general-purpose DeepSeek LLM foundation.
- **Why it matters:** One of the early foundational papers explaining DeepSeek's approach to training general-purpose language models.
- **Paper:** https://arxiv.org/abs/2401.02954

### 2. DeepSeekMoE: Towards Ultimate Expert Specialization in Mixture-of-Experts Language Models (January 11, 2024)

- **Authors:** Damai Dai, Chengqi Deng, Chenggang Zhao, R.X. Xu, et al.
- **Publication:** arXiv:2401.06066.
- **Main contributions:**
  - Fine-grained expert segmentation.
  - Shared experts to capture common knowledge.
  - Improved expert specialization.
  - Reduced computation through sparse activation.
- **Why it matters:** An important architectural foundation behind later DeepSeek-V2 and V3 models.
- **Paper:** https://arxiv.org/abs/2401.06066

### 3. DeepSeek-Coder: When the Large Language Model Meets Programming – The Rise of Code Intelligence (January 25, 2024)

- **Authors:** Daya Guo, Qihao Zhu, Dejian Yang, Zhenda Xie, et al.
- **Publication:** arXiv:2401.14196.
- **Main contributions:**
  - Code-specialized language models from 1.3B to 33B.
  - Training on 2 trillion tokens.
  - Project-level code corpus.
  - Fill-in-the-middle training.
  - Code generation and code completion.
- **Why it matters:** Establishes DeepSeek's code intelligence research direction.
- **Paper:** https://arxiv.org/abs/2401.14196

### 4. DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models (February 5, 2024)

- **Authors:** Zhihong Shao, Peiyi Wang, Qihao Zhu, Runxin Xu, Junxiao Song, et al.
- **Publication:** arXiv:2402.03300.
- **Main contributions:**
  - Mathematical pretraining using 120 billion math-related tokens.
  - Construction of a mathematical training corpus.
  - Introduction of Group Relative Policy Optimization (GRPO).
  - Improved mathematical reasoning without external toolkits.
- **Why it matters:** GRPO became a key component of the reinforcement-learning approach later demonstrated in DeepSeek-R1.
- **Paper:** https://arxiv.org/abs/2402.03300

### 5. DeepSeek-VL: Towards Real-World Vision-Language Understanding (March 8, 2024)

- **Authors:** Haoyu Lu, Wen Liu, Bo Zhang, Bingxuan Wang, et al.
- **Publication:** arXiv:2403.05525.
- **Main contributions:**
  - Vision-language modeling.
  - Image understanding.
  - PDF and document processing.
  - Chart and screenshot understanding.
  - Multimodal instruction tuning.
- **Why it matters:** Establishes DeepSeek's early multimodal research branch.
- **Paper:** https://arxiv.org/abs/2403.05525

### 6. DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model (May 7, 2024)

- **Authors:** DeepSeek-AI, Aixin Liu, Bei Feng, et al.
- **Publication:** arXiv:2405.04434.
- **Main contributions:**
  - 236B total parameters.
  - 21B activated parameters per token.
  - Multi-head Latent Attention (MLA).
  - DeepSeekMoE architecture.
  - 128K context length.
  - Efficient KV-cache compression.
- **Why it matters:** Combines MoE and MLA innovations into a practical large-scale language model architecture.
- **Paper:** https://arxiv.org/abs/2405.04434

### 7. DeepSeek-Coder-V2: Breaking the Barrier of Closed-Source Models in Code Intelligence (June 17, 2024)

- **Authors:** DeepSeek-AI, Qihao Zhu, Daya Guo, Zhihong Shao, et al.
- **Publication:** arXiv:2406.11931.
- **Main contributions:**
  - MoE-based coding model.
  - Additional 6 trillion pretraining tokens.
  - Support for 338 programming languages.
  - 128K context length.
  - Improved coding and mathematical reasoning.
- **Why it matters:** Extends DeepSeek's MoE architecture into advanced programming capabilities.
- **Paper:** https://arxiv.org/abs/2406.11931

### 8. DeepSeek-Prover-V1.5: Harnessing Proof Assistant Feedback for Reinforcement Learning and Monte-Carlo Tree Search (August 15, 2024)

- **Authors:** Huajian Xin, Z.Z. Ren, Junxiao Song, Zhihong Shao, et al.
- **Publication:** arXiv:2408.08152.
- **Main contributions:**
  - Formal theorem proving using Lean 4.
  - Reinforcement learning from proof assistant feedback (RLPAF).
  - Monte-Carlo tree search.
  - Automated proof-path exploration.
- **Why it matters:** Connects language-model reasoning with formal mathematical verification.
- **Paper:** https://arxiv.org/abs/2408.08152

## 2. Multimodal and large-scale model breakthroughs

### 9. Janus: Decoupling Visual Encoding for Unified Multimodal Understanding and Generation (October 17, 2024)

- **Authors:** Chengyue Wu, Xiaokang Chen, Zhiyu Wu, Yiyang Ma, et al.
- **Publication:** arXiv:2410.13848.
- **Main contributions:**
  - Unified multimodal understanding and image generation.
  - Separate visual encoding paths for understanding and generation.
  - Single autoregressive transformer framework.
- **Why it matters:** An important step toward models capable of both understanding and generating images.
- **Paper:** https://arxiv.org/abs/2410.13848

### 10. DeepSeek-VL2: Mixture-of-Experts Vision-Language Models for Advanced Multimodal Understanding (December 13, 2024)

- **Authors:** Zhiyu Wu, Xiaokang Chen, Zizheng Pan, Xingchao Liu, et al.
- **Publication:** arXiv:2412.10302.
- **Main contributions:**
  - MoE vision-language architecture.
  - Dynamic high-resolution image tiling.
  - Multi-head Latent Attention.
  - OCR and document understanding.
  - Visual grounding and visual question answering.
- **Why it matters:** Combines DeepSeek's efficient language architecture with sophisticated visual understanding.
- **Paper:** https://arxiv.org/abs/2412.10302

### 11. DeepSeek-V3 Technical Report (December 27, 2024)

- **Authors:** DeepSeek-AI, Aixin Liu, Bei Feng, Bing Xue, et al.
- **Publication:** arXiv:2412.19437.
- **Main contributions:**
  - 671B total parameters.
  - 37B activated parameters per token.
  - DeepSeekMoE and MLA.
  - Auxiliary-loss-free load balancing.
  - Multi-token prediction training objective.
  - FP8 training.
  - Large-scale pretraining and post-training.
- **Why it matters:** Demonstrates how a very large model can be trained efficiently through architectural innovations and hardware-aware engineering.
- **Additional reported details:** The report describes pretraining on 14.8 trillion tokens and 2.788 million H800 GPU-hours for the full training process.
- **Paper:** https://arxiv.org/abs/2412.19437

## 3. Reasoning revolution: DeepSeek-R1

### 12. DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning (January 22, 2025)

- **Authors:** DeepSeek-AI, Daya Guo, Dejian Yang, Haowei Zhang, Junxiao Song, et al.
- **Publication:** arXiv:2501.12948.
- **Journal publication:** *Nature*, Volume 645, pages 633–638 (2025).
- **Main contributions:**
  - Reinforcement-learning-based reasoning.
  - DeepSeek-R1-Zero.
  - Reinforcement learning without human-labeled reasoning trajectories.
  - Emergent self-reflection and verification.
  - DeepSeek-R1 using cold-start data and additional refinement.
  - Distillation of reasoning capabilities into smaller models.
- **Why it matters:** Demonstrated a powerful way to improve reasoning through reinforcement learning rather than relying entirely on human-written chain-of-thought examples.
- **Paper:** https://arxiv.org/abs/2501.12948
- **Nature publication:** https://doi.org/10.1038/s41586-025-09422-z

### 13. Janus-Pro: Unified Multimodal Understanding and Generation with Data and Model Scaling (January 29, 2025)

- **Authors:** Xiaokang Chen, Zhiyu Wu, Xingchao Liu, Zizheng Pan, et al.
- **Publication:** arXiv:2501.17811.
- **Main contributions:**
  - Improved multimodal training.
  - Larger training datasets.
  - Increased model scale.
  - Improved image generation and understanding.
- **Why it matters:** Advances DeepSeek's unified multimodal model research.
- **Paper:** https://arxiv.org/abs/2501.17811

### 14. DeepSeek-Prover-V2: Advancing Formal Mathematical Reasoning via Reinforcement Learning for Subgoal Decomposition (April 30, 2025)

- **Authors:** Z.Z. Ren, Zhihong Shao, Junxiao Song, Huajian Xin, et al.
- **Publication:** arXiv:2504.21801.
- **Main contributions:**
  - Formal theorem proving in Lean 4.
  - Recursive theorem-proving pipeline.
  - Mathematical problem decomposition into subgoals.
  - Reinforcement learning for formal proofs.
  - Integration of informal and formal reasoning.
- **Why it matters:** Demonstrates how LLM reasoning can be combined with formal verification systems.
- **Paper:** https://arxiv.org/abs/2504.21801

### 15. Insights into DeepSeek-V3: Scaling Challenges and Reflections on Hardware for AI Architectures (May 14, 2025)

- **Authors:** Chenggang Zhao, Chengqi Deng, Chong Ruan, Damai Dai, et al.
- **Publication:** arXiv:2505.09343.
- **Main contributions:**
  - Hardware-aware model design.
  - GPU cluster infrastructure.
  - FP8 mixed-precision training.
  - Communication optimization.
  - Memory and network bandwidth.
  - Interaction between model architecture and hardware.
- **Why it matters:** Important for understanding how DeepSeek approaches large-scale LLM training infrastructure.
- **Paper:** https://arxiv.org/abs/2505.09343

### 16. DeepSeek-OCR: Contexts Optical Compression (October 21, 2025)

- **Authors:** Haoran Wei, Yaofeng Sun, Yukun Li.
- **Publication:** arXiv:2510.18234.
- **Main contributions:**
  - Optical compression of textual context.
  - Two-dimensional visual representations.
  - DeepEncoder architecture.
  - Vision-token compression.
  - OCR accuracy under different compression ratios.
- **Why it matters:** Explores an alternative to conventional text-token processing for reducing long-context costs.
- **Paper:** https://arxiv.org/abs/2510.18234

### 17. DeepSeekMath-V2: Towards Self-Verifiable Mathematical Reasoning (November 27, 2025)

- **Authors:** Zhihong Shao, Yuxiang Luo, Chengda Lu, Z.Z. Ren, et al.
- **Publication:** arXiv:2511.22570.
- **Main contributions:**
  - Self-verifiable mathematical reasoning.
  - Verification of proof completeness and rigor.
  - Reinforcement learning for more reliable mathematical derivations.
  - Moving beyond rewarding only correct final answers.
- **Why it matters:** Develops the idea that a reasoning model should verify its derivation, not merely produce the right answer.
- **Paper:** https://arxiv.org/abs/2511.22570

### 18. DeepSeek-V3.2: Pushing the Frontier of Open Large Language Models (December 2, 2025)

- **Authors:** DeepSeek-AI and collaborators.
- **Publication:** arXiv:2512.02556.
- **Main contributions:**
  - DeepSeek Sparse Attention (DSA).
  - Scalable reinforcement-learning framework.
  - Large-scale agentic training data synthesis.
  - Improved reasoning and tool-use capabilities.
  - DeepSeek-V3.2-Speciale.
- **Why it matters:** Connects efficient architecture, advanced reasoning, and agentic capabilities in one model-development direction.
- **Paper:** https://arxiv.org/abs/2512.02556

## 4. New architecture and infrastructure research

### 19. mHC: Manifold-Constrained Hyper-Connections (December 31, 2025)

- **Authors:** Zhenda Xie, Yixuan Wei, Huanqi Cao, Chenggang Zhao, et al.
- **Publication:** arXiv:2512.24880.
- **Main contributions:**
  - Hyper-Connections.
  - Manifold-constrained residual connections.
  - Improved identity mapping properties.
  - Training stability and scalability.
- **Why it matters:** Investigates improvements to fundamental neural-network connectivity and training stability.
- **Paper:** https://arxiv.org/abs/2512.24880

### 20. Engram: Conditional Memory via Scalable Lookup (January 12, 2026)

- **Authors:** Xin Cheng, Rui Tian, Wangding Zeng, Damai Dai, et al.
- **Publication:** arXiv:2601.07372.
- **Main contributions:**
  - Conditional memory.
  - Scalable lookup mechanism.
  - Engram architecture.
  - O(1) lookup through modernized N-gram embeddings.
  - Complementary sparsity to Mixture-of-Experts.
- **Why it matters:** Explores separating knowledge lookup from neural computation as another way to scale LLMs.
- **Paper:** https://arxiv.org/abs/2601.07372

### 21. DeepSeek-OCR 2: Visual Causal Flow (January 28, 2026)

- **Authors:** Haoran Wei, Yaofeng Sun, Yukun Li.
- **Publication:** arXiv:2601.20552.
- **Main contributions:**
  - DeepEncoder V2.
  - Dynamic visual-token ordering.
  - Semantically guided visual processing.
  - Causal visual information flow.
- **Why it matters:** Improves how models process complex visual layouts and documents.
- **Paper:** https://arxiv.org/abs/2601.20552

### 22. DualPath: Breaking the Storage Bandwidth Bottleneck in Agentic LLM Inference (February 25, 2026)

- **Authors:** Yongtong Wu, Shaoyuan Chen, Yinmin Zhong, Rilin Huang, et al.
- **Publication:** arXiv:2602.21548.
- **Main research area:** Distributed inference infrastructure.
- **Why it matters:** Addresses storage bandwidth bottlenecks in inference workloads involving long-horizon agents.
- **Paper:** https://arxiv.org/abs/2602.21548

### 23. DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence (April 26, 2026)

- **Authors:** DeepSeek-AI and collaborators.
- **Publication:** arXiv:2606.19348.
- **Main contributions:**
  - DeepSeek-V4-Pro and V4-Flash.
  - Hybrid Compressed Sparse Attention (CSA) and Heavily Compressed Attention (HCA).
  - Manifold-Constrained Hyper-Connections.
  - Muon optimizer.
  - One-million-token context support.
  - Large-scale pretraining and post-training.
- **Why it matters:** Combines architectural innovation, memory efficiency, and long-context processing.
- **Paper:** https://arxiv.org/abs/2606.19348

### 24. DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression (September 17, 2026)

- **Authors:** DeepSeek-AI and collaborators.
- **Publication:** arXiv:2609.19969.
- **Main contributions:**
  - 552B-parameter MoE model.
  - Causal Encoder-Decoder architecture.
  - Compressed Sparse Attention 2 (CSA2).
  - FP4 KV caching.
  - Cross-layer KV-cache reuse.
  - One-million-token context support.
  - Improved multimodal agentic workloads.
- **Why it matters:** Focuses on lowering memory and storage costs of long-context inference, especially for agentic applications.
- **Paper:** https://arxiv.org/abs/2609.19969
- **Reported cache result:** The paper reports 890 bytes of global KV cache per token and substantial reductions in persistent cache requirements compared with V4-Flash.

**Deployment update:** On December 14, 2026, DeepSeek released the V4.1-Flash-1214 update, improving agentic task completion and parallel tool calling. This is a model update, not a separately identified research paper.
- **Official release notes:** https://www.deepseek.com/en/news/

## 5. DeepSeek research milestone timeline

| Period | Milestone | Main research direction |
|---|---|---|
| January 2024 | DeepSeek LLM | General-purpose LLM pretraining and scaling |
| January 2024 | DeepSeekMoE | Expert specialization and sparse computation |
| February 2024 | DeepSeekMath | Mathematical reasoning and GRPO |
| May 2024 | DeepSeek-V2 | MLA and efficient MoE architecture |
| June–August 2024 | Coder-V2 and Prover-V1.5 | Code intelligence and formal theorem proving |
| October–December 2024 | Janus, VL2, V3 | Multimodal understanding, generation and large-scale model training |
| January 2025 | DeepSeek-R1 | Reinforcement-learning-based reasoning |
| April–May 2025 | Prover-V2 and V3 infrastructure research | Formal reasoning and hardware-aware scaling |
| October–December 2025 | OCR, Math-V2, V3.2 | Context compression, self-verification and agentic reasoning |
| December 2025–February 2026 | mHC, Engram, OCR2, DualPath | Neural connectivity, memory, vision and inference infrastructure |
| April 2026 | DeepSeek-V4 | Million-token context intelligence |
| September–December 2026 | V4.1-Flash | KV-cache compression, efficient agentic inference and deployment updates |

## 6. Recommended reading order

| Priority | Paper | What to study |
|---:|---|---|
| 1 | DeepSeek LLM | Pretraining and scaling |
| 2 | DeepSeekMoE | MoE architecture |
| 3 | DeepSeekMath | GRPO |
| 4 | DeepSeek-V2 | MLA and KV cache |
| 5 | DeepSeek-V3 | Large-scale training |
| 6 | DeepSeek-R1 | RL-based reasoning |
| 7 | DeepSeek-Prover-V2 | Formal reasoning |
| 8 | DeepSeek-V3.2 | Agentic training |
| 9 | DeepSeekMath-V2 | Self-verification |
| 10 | Engram | Conditional memory |
| 11 | mHC | Neural architecture |
| 12 | DeepSeek-V4 | Long-context architecture |
| 13 | DeepSeek-V4.1-Flash | KV-cache compression |

## 7. Research topics worth studying deeply

| Research area | Important techniques |
|---|---|
| Model architecture | Transformer, MoE, MLA, mHC |
| Efficient training | FP8, distributed training, load balancing |
| Reinforcement learning | PPO, GRPO, outcome rewards, process rewards |
| Reasoning | Chain-of-thought, self-reflection, verification |
| Mathematical AI | Lean 4, theorem proving, MCTS |
| Data engineering | Corpus construction, filtering, deduplication |
| Memory | Engram, KV cache, context compression |
| Multimodal AI | Vision encoders, OCR, Janus |
| Agent systems | Tool calling, task synthesis, parallel execution |

## 8. Official research resources

- [DeepSeek Research & News](https://www.deepseek.com/en/news/) — official research index.
- [DeepSeek Transparency Center](https://www.deepseek.com/en/transparency/) — model cards and technical reports.
- [DeepSeek GitHub](https://github.com/deepseek-ai) — model implementations and repositories.
- [DeepSeek Hugging Face](https://huggingface.co/deepseek-ai) — model weights and technical resources.
- [DeepSeek papers on arXiv](https://arxiv.org/search/?query=DeepSeek&searchtype=all) — research paper collection.

## Suggested starting point

Start with **DeepSeekMath, DeepSeek-V2, DeepSeek-V3, and DeepSeek-R1**. Together, these four papers cover much of the technical foundation behind DeepSeek's approach: efficient model architecture, mathematical reinforcement learning, large-scale training, and reasoning.

---

*Note: This Markdown export preserves the research list and descriptions from the preceding chat answer. Bibliographic details and the newest 2026 entries should be checked against the linked primary sources before use in formal academic work.*
