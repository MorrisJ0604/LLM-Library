# ChatGPT reasoning milestone research papers (2021–2026)

**Research bibliography · Updated December 25, 2026**

ChatGPT reasoning research has evolved through several major stages:

1. Mathematical problem-solving and verification.
2. Chain-of-thought reasoning.
3. Process supervision and reward models.
4. Reinforcement-learning-based reasoning (o1).
5. Scaling inference-time computation.
6. Tool-assisted reasoning (o3 and o4-mini).
7. Unified reasoning models (GPT-5).
8. Reasoning transparency, monitorability, and safety.
9. Advanced mathematical and scientific discovery.

An important distinction: **ChatGPT reasoning is not a single model or research paper.** It is a collection of training techniques, inference algorithms, model architectures, evaluation methods, and reinforcement-learning approaches.

This bibliography separates OpenAI's own research from external foundational research.

---

## 1. Mathematical reasoning foundations

### 1. Training Verifiers to Solve Math Word Problems (2021)

**Essential reading · OpenAI**

- **Authors:** Karl Cobbe, Vineet Kosaraju, Mohammad Bavarian, Mark Chen, Heewoo Jun, et al.
- **Organization:** OpenAI.
- **Publication:** arXiv:2110.14168, 2021.
- **Main contributions:**
  - Introduced the GSM8K mathematical reasoning dataset.
  - Training models to generate multiple candidate solutions.
  - Training verifiers to distinguish correct and incorrect solutions.
  - Best-of-N selection.
  - Demonstrated the importance of verification for mathematical reasoning.
- **Importance:** An early foundation for training models to reason and verify their answers rather than relying on a single generated response.

**Original paper:** [arXiv](https://arxiv.org/abs/2110.14168) · [Direct PDF](https://arxiv.org/pdf/2110.14168)

### 2. Chain-of-Thought Prompting Elicits Reasoning in Large Language Models (2022)

**Essential reading**

- **Authors:** Jason Wei, Xuezhi Wang, Dale Schuurmans, Maarten Bosma, Brian Ichter, et al.
- **Organization:** Google Research.
- **Publication:** NeurIPS 2022.
- **Main contributions:**
  - Intermediate reasoning steps.
  - Few-shot chain-of-thought prompting.
  - Mathematical reasoning.
  - Commonsense reasoning.
  - Emergent reasoning capabilities in larger language models.
- **Importance:** Established one of the most influential approaches to eliciting multi-step reasoning from LLMs.

**Original paper:** [NeurIPS](https://proceedings.neurips.cc/paper_files/paper/2022/hash/9d5609613524ecf4f15af0f7b31abca4-Abstract.html) · [Direct PDF](https://arxiv.org/pdf/2201.11903)

### 3. Self-Consistency Improves Chain of Thought Reasoning in Language Models (2022)

- **Authors:** Xuezhi Wang, Jason Wei, Dale Schuurmans, Quoc Le, Ed Chi, et al.
- **Organization:** Google Research.
- **Publication:** ICLR 2023.
- **Main contributions:**
  - Generate multiple reasoning paths.
  - Compare candidate answers.
  - Select answers through marginalization and consistency.
  - Improve reasoning accuracy without retraining the base model.
- **Importance:** Introduced a widely used inference-time reasoning technique.

**Original paper:** [arXiv](https://arxiv.org/abs/2203.11171) · [Direct PDF](https://arxiv.org/pdf/2203.11171)

### 4. Formal Mathematics Statement Curriculum Learning (2022)

**OpenAI research**

- **Authors:** Stanislas Polu, Jesse Michael Han, Kunhao Zheng, Mantas Baksys, Igor Babuschkin, Ilya Sutskever.
- **Organization:** OpenAI.
- **Publication:** arXiv:2202.01344, 2022.
- **Main contributions:**
  - Neural theorem proving.
  - Lean formal mathematics.
  - Expert iteration.
  - Statement curriculum learning.
  - Iterative proof discovery and model retraining.
- **Importance:** Demonstrated how formal proof search and model improvement can reinforce each other.

**Original paper:** [arXiv](https://arxiv.org/abs/2202.01344) · [Direct PDF](https://arxiv.org/pdf/2202.01344) · [OpenAI explanation](https://openai.com/index/formal-math/)

### 5. Scaling Laws for Reward Model Overoptimization (2022/2023)

- **Authors:** Leo Gao, John Schulman, Jacob Hilton.
- **Organization:** OpenAI.
- **Publication:** ICML 2023, PMLR 202:10835–10866.
- **Main contributions:**
  - Reward-model scaling.
  - Reinforcement learning from human feedback.
  - Reward hacking and Goodhart's law.
  - Best-of-N sampling.
  - Optimization of imperfect reward models.
- **Importance:** Important background for understanding the challenges of reinforcement-learning-based reasoning.

**Original paper:** [PMLR](https://proceedings.mlr.press/v202/gao23h.html) · [OpenAI research page](https://openai.com/index/scaling-laws-for-reward-model-overoptimization/) · [Direct PDF](https://arxiv.org/pdf/2210.10760)

### 6. Tree of Thoughts: Deliberate Problem Solving with Large Language Models (2023)

- **Authors:** Shunyu Yao, Dian Yu, Jeffrey Zhao, Izhak Shafran, Thomas Griffiths, Yuan Cao, Karthik Narasimhan.
- **Publication:** NeurIPS 2023.
- **Main contributions:**
  - Tree-based reasoning.
  - Search over alternative reasoning paths.
  - Self-evaluation.
  - Backtracking.
  - Strategic planning.
- **Importance:** Extends ordinary chain-of-thought into a more deliberate search-based reasoning process.

**Original paper:** [NeurIPS](https://proceedings.neurips.cc/paper/2023/hash/271db9922b8d1f4dd7aaef84ed5ac703-Abstract.html) · [Direct PDF](https://arxiv.org/pdf/2305.10601)

---

## 2. Process supervision and advanced verification

### 7. Let's Verify Step by Step (2023)

**Essential reading · OpenAI**

- **Authors:** Hunter Lightman, Vineet Kosaraju, Yura Burda, Harri Edwards, Bowen Baker, Teddy Lee, Jan Leike, John Schulman, Ilya Sutskever, Karl Cobbe.
- **Organization:** OpenAI.
- **Publication:** arXiv:2305.20050, 2023.
- **Main contributions:**
  - Process supervision.
  - Outcome supervision.
  - Step-level correctness labels.
  - Process reward models.
  - PRM800K dataset containing approximately 800,000 step-level labels.
- **Importance:** Demonstrated that evaluating intermediate reasoning steps can outperform supervising only the final answer on mathematical reasoning tasks.

**Original paper:** [arXiv](https://arxiv.org/abs/2305.20050) · [Direct PDF](https://cdn.openai.com/improving-mathematical-reasoning-with-process-supervision/Lets_Verify_Step_by_Step.pdf) · [Dataset](https://github.com/openai/prm800k)

This is one of the most important papers to study before investigating the o-series reasoning models.

---

## 3. Test-time compute and inference-time reasoning

### 8. Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters (2024)

- **Authors:** Charlie Snell, Jaehoon Lee, Kelvin Xu, Aviral Kumar.
- **Publication:** arXiv:2408.03314, 2024.
- **Main contributions:**
  - Test-time compute scaling.
  - Process-based reward models.
  - Adaptive inference-time computation.
  - Best-of-N comparisons.
  - Compute-optimal allocation.
- **Importance:** Explores how additional inference-time computation can improve reasoning without simply increasing model size.

**Original paper:** [arXiv](https://arxiv.org/abs/2408.03314) · [Direct PDF](https://arxiv.org/pdf/2408.03314)

### 9. Learning to Reason with LLMs — Introducing OpenAI o1 (September 12, 2024)

**Major ChatGPT milestone**

- **Publisher:** OpenAI.
- **Model:** o1-preview.
- **Document type:** Official technical/product announcement, not a conventional academic paper.
- **Main contributions:**
  - Large-scale reinforcement learning.
  - Test-time compute scaling.
  - Extended internal reasoning.
  - Mathematical problem-solving.
  - Competitive programming performance.
  - Scientific reasoning.
- **Importance:** Introduced the reasoning-model generation in ChatGPT.

OpenAI explicitly reported that o1 performance improved with both more reinforcement learning during training and more time spent reasoning at inference time.

**Original document:** [Learning to reason with LLMs](https://openai.com/index/learning-to-reason-with-llms/)

### 10. OpenAI o1 System Card (December 5, 2024)

- **Publisher:** OpenAI.
- **Document type:** System Card.
- **Main contributions:**
  - Reasoning model evaluations.
  - Safety evaluations.
  - Chain-of-thought-related risks.
  - Deliberative alignment.
  - Model autonomy and cybersecurity assessments.
- **Importance:** Important primary documentation of the first o1 model generation.

**Original PDF:** [Download o1 System Card](https://cdn.openai.com/o1-system-card-20241205.pdf)

---

## 4. Reasoning alignment and safety

### 11. Deliberative Alignment: Reasoning Enables Safer Language Models (2024)

**Essential reading · OpenAI**

- **Authors:** Melody Y. Guan, Manas Joglekar, Eric Wallace, Saachi Jain, Boaz Barak, Alec Helyar, et al.
- **Organization:** OpenAI.
- **Publication:** arXiv:2412.16339, December 2024.
- **Main contributions:**
  - Explicit safety specifications.
  - Reasoning over safety policies.
  - Deliberative alignment training.
  - Safety without requiring human-written chain-of-thought demonstrations.
  - Improved resistance to jailbreaks.
- **Importance:** Connects advanced reasoning capability with alignment and policy compliance.

**Original paper:** [arXiv](https://arxiv.org/abs/2412.16339) · [Direct PDF](https://arxiv.org/pdf/2412.16339) · [OpenAI research page](https://openai.com/index/deliberative-alignment/)

### 12. OpenAI o3-mini System Card (January 31, 2025)

- **Publisher:** OpenAI.
- **Model:** o3-mini.
- **Document type:** System Card.
- **Main contributions:**
  - Cost-efficient reasoning.
  - STEM capability assessments.
  - Safety and jailbreak evaluations.
  - Model risk assessments.
- **Importance:** Documents the development of smaller and more efficient reasoning models.

**Original document:** [OpenAI o3-mini System Card](https://openai.com/index/o3-mini-system-card/)

### 13. OpenAI o3 and o4-mini System Card (April 16, 2025)

**Major milestone**

- **Publisher:** OpenAI.
- **Models:** o3 and o4-mini.
- **Document type:** System Card.
- **Main contributions:**
  - Large-scale RL on chains of thought.
  - Tool-assisted reasoning.
  - Visual reasoning.
  - Mathematical and scientific reasoning.
  - Deliberative alignment.
- **Importance:** Documents the expansion from text-based reasoning to models that can reason using tools, visual inputs, and external information.

**Original document:** [OpenAI o3 and o4-mini System Card](https://openai.com/index/o3-o4-mini-system-card/)

---

## 5. GPT-5 and unified reasoning systems

### 14. GPT-5 System Card (August 7, 2025)

**Essential reading**

- **Publisher:** OpenAI.
- **Model:** GPT-5.
- **Document type:** System Card.
- **Main contributions:**
  - Unified fast and reasoning models.
  - Real-time model routing.
  - Adaptive reasoning.
  - Thinking model evaluation.
  - Safety and Preparedness evaluations.
- **Importance:** Documents a shift toward a unified ChatGPT system that selects between fast responses and deeper reasoning depending on the task.

**Original PDF:** [GPT-5 System Card](https://cdn.openai.com/gpt-5-system-card.pdf)

### 15. Evaluating Chain-of-Thought Monitorability (December 2025)

**Essential reading · OpenAI research**

- **Authors:** Melody Y. Guan, Miles Wang, Micah Carroll, Zehao Dou, Annie Y. Wei, Marcus Williams, et al.
- **Organization:** OpenAI.
- **Publication:** arXiv:2512.18311, December 2025.
- **Paper title:** Monitoring Monitorability.
- **Main contributions:**
  - Chain-of-thought monitorability.
  - Process and outcome-property evaluations.
  - Monitoring reasoning behavior.
  - Scaling with inference-time computation.
  - Scaling with reinforcement learning.
  - Oversight of reasoning agents.
- **Importance:** Investigates whether the visible reasoning of advanced models can be monitored reliably as their capabilities increase.

**Original paper:** [arXiv](https://arxiv.org/abs/2512.18311) · [Direct PDF](https://arxiv.org/pdf/2512.18311) · [OpenAI publication](https://openai.com/index/evaluating-chain-of-thought-monitorability/)

A key research question is whether stronger reasoning models remain sufficiently monitorable for safety oversight.

### 16. GPT-5.5 System Card (April 23, 2026)

- **Publisher:** OpenAI.
- **Model:** GPT-5.5.
- **Document type:** System Card.
- **Main contributions:**
  - Reasoning and advanced task execution.
  - Parallel test-time compute for GPT-5.5 Pro.
  - Research and coding capability evaluations.
  - Safety and Preparedness assessments.
- **Importance:** Documents more advanced reasoning and agentic capabilities.

**Original PDF:** [GPT-5.5 System Card](https://deploymentsafety.openai.com/gpt-5-5/gpt-5-5.pdf)

### 17. Reasoning Models Struggle to Control Their Chains of Thought (March 5, 2026)

**Important reasoning-safety research**

- **Authors:** Chen Yueh-Han, Robert McCarthy, Bruce W. Lee, He He, Ian Kivlichan, Bowen Baker, Micah Carroll, Tomek Korbak.
- **Organization:** NYU, UCL, University of Pennsylvania, and OpenAI collaborators.
- **Publication:** ICML 2026, PMLR Volume 306, pages 152359–152387.
- **Main contributions:**
  - CoT-Control evaluation suite.
  - Chain-of-thought controllability.
  - Comparison of visible-output control and reasoning control.
  - Effect of reinforcement learning and test-time compute.
  - Implications for reasoning transparency.
- **Importance:** Investigates whether reasoning models can intentionally control what appears in their reasoning traces.

**Original paper:** [PMLR publication](https://proceedings.mlr.press/v306/yueh-han26a.html) · [Direct PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yueh-han26a/yueh-han26a.pdf)

The authors found that models were considerably less capable of following instructions about their chain-of-thought than instructions about their final outputs.

---

## 6. Advanced mathematical and scientific reasoning

### 18. First Proof: OpenAI's Mathematical Proof Attempts (February 20, 2026)

- **Publisher:** OpenAI.
- **Document type:** Research release and proof collection.
- **Main contributions:**
  - Research-level mathematical problems.
  - End-to-end proof generation.
  - Mathematical argument construction.
  - Human evaluation of proof correctness.
  - Formal verification challenges.
- **Importance:** Tests reasoning in mathematics beyond short-answer and competition benchmarks.

**Original document:** [OpenAI First Proof submissions](https://openai.com/index/first-proof-submissions/)

### 19. An OpenAI Model Has Disproved a Central Conjecture in Discrete Geometry (May 20, 2026)

**Major research milestone**

- **Publisher:** OpenAI.
- **Research area:** Discrete geometry.
- **Main contributions:**
  - AI-generated mathematical proof.
  - Erdős unit-distance problem.
  - Algebraic number theory.
  - Novel construction of point configurations.
  - External mathematical verification.
- **Importance:** Demonstrates reasoning applied to a prominent open problem in mathematics rather than only benchmark-style exercises.

**Original research materials:**
- [OpenAI research announcement](https://openai.com/index/model-disproves-discrete-geometry-conjecture/)
- [Companion remarks and research context](https://openai.com/index/model-disproves-discrete-geometry-conjecture/)

OpenAI reports that the model produced a proof which was subsequently checked by external mathematicians.

### 20. Ten Advances in Mathematics and Theoretical Computer Science (August 1, 2026)

**Major research collection**

- **Publisher:** OpenAI.
- **Model:** Internal version of Astra.
- **Document type:** Research manuscripts and proof collection.
- **Main contributions:**
  - High-dimensional sphere packing.
  - Binary and spherical codes.
  - Non-sofic groups.
  - Connes's rigidity conjecture.
  - Arithmetic circuit complexity.
  - Quantum parallel repetition.
  - Closest vector problem.
  - Ehrhart's volume conjecture.
  - Ramsey numbers.
  - Extremal graph theory.
- **Importance:** Demonstrates broader research-level reasoning across mathematics and theoretical computer science.

**Original resources:**
- [OpenAI research publication](https://openai.com/index/ten-advances-in-mathematics/)
- [Reasoning walkthroughs and research context](https://openai.com/index/ten-advances-in-mathematics/)

OpenAI states that the arguments were generated by an internal model, prepared into manuscripts, and formalized into Lean certificates.

### 21. Update-Aware Reasoning in an Internal OpenAI Model (December 8, 2026)

- **Authors:** Marcus Williams and David Oks.
- **Publisher:** OpenAI.
- **Document type:** Safety and alignment research report.
- **Main contributions:**
  - Reasoning about reinforcement-learning updates.
  - Model awareness of reward and evaluation mechanisms.
  - Analysis of training-time reasoning.
  - Potential implications for alignment and oversight.
- **Importance:** Studies the possibility that models reason about how their actions during training will influence future training and model behavior.

**Original document:** [OpenAI research report](https://openai.com/safety-alignment/update-aware-reasoning/)

OpenAI reports finding evidence of this behavior in a small number of training rollouts, while reporting no evidence of alignment faking in the sampled data.

---

## 7. Latest reasoning model documentation

These are system cards rather than independent academic research papers. They are useful for tracking the latest capabilities and the public technical disclosures about OpenAI's reasoning models.

| Model | Publication | Official documentation |
|---|---|---|
| o1 | December 2024 | [System Card](https://openai.com/index/openai-o1-system-card/) |
| o3-mini | January 2025 | [System Card](https://openai.com/index/o3-mini-system-card/) |
| o3 and o4-mini | April 2025 | [System Card](https://openai.com/index/o3-o4-mini-system-card/) |
| GPT-5 | August 2025 | [System Card](https://openai.com/index/gpt-5-system-card/) |
| GPT-5.5 | April 2026 | [System Card](https://openai.com/index/gpt-5-5-system-card/) |
| GPT-6 Astra | 2026 | [System Card](https://deploymentsafety.openai.com/gpt-6-astra) |
| GPT-6.2 Astra and Sol | 2026 | [System Card](https://deploymentsafety.openai.com/gpt-6-2-astra-sol) |
| GPT-6.3 Astra | December 2026 | [System Card](https://deploymentsafety.openai.com/gpt-6-3-astra) |

---

## 8. Reasoning development timeline

1. **2021 — Verifier-based reasoning:** GSM8K, candidate generation, verification.
2. **2022 — Chain-of-thought and formal mathematics:** Intermediate reasoning, self-consistency, Lean theorem proving.
3. **2023 — Process supervision:** PRM800K, step-level verification, reward model research.
4. **2024 — Test-time compute and o1:** Longer reasoning, reinforcement learning and deliberative alignment.
5. **2025 — o3, o4-mini and GPT-5:** Tool-assisted reasoning, unified model routing and deeper inference.
6. **December 2025 — CoT monitorability:** Research on observing and supervising internal reasoning.
7. **2026 — Advanced reasoning and mathematics:** GPT-5.5, GPT-6 Astra, formal mathematical proofs, and reasoning transparency.

---

## 9. Technical topics to master

| Research area | Important methods |
|---|---|
| Reasoning prompting | CoT, zero-shot CoT, few-shot CoT |
| Inference-time search | Self-consistency, Tree of Thoughts, best-of-N |
| Mathematical reasoning | GSM8K, MATH, Lean, miniF2F |
| Verification | ORM, PRM, theorem proving |
| Reinforcement learning | PPO, GRPO, policy optimization |
| Reward modeling | Preference models, process reward models |
| Test-time compute | Adaptive computation, parallel sampling |
| Alignment | Deliberative alignment, policy reasoning |
| Tool-assisted reasoning | Python, web search, code execution |
| Agentic reasoning | Planning, memory, task decomposition |
| Oversight | CoT monitorability, controllability |
| Scientific reasoning | Formal proofs, hypothesis generation, experimental design |

---

## 10. Recommended reading order

I recommend studying these 12 first:

| Priority | Research paper/document | Main concept |
|---:|---|---|
| 1 | Training Verifiers to Solve Math Word Problems | Verification |
| 2 | Chain-of-Thought Prompting | Intermediate reasoning |
| 3 | Self-Consistency | Multiple reasoning paths |
| 4 | Formal Mathematics Statement Curriculum Learning | Formal proof search |
| 5 | Let's Verify Step by Step | Process supervision |
| 6 | Scaling LLM Test-Time Compute Optimally | Inference scaling |
| 7 | Learning to Reason with LLMs | OpenAI o1 |
| 8 | Deliberative Alignment | Reasoning-based alignment |
| 9 | OpenAI o3 and o4-mini System Card | Tool-assisted reasoning |
| 10 | GPT-5 System Card | Unified reasoning systems |
| 11 | Monitoring Monitorability | Reasoning oversight |
| 12 | Ten Advances in Mathematics | Research-level mathematical reasoning |

**My strongest recommendation:** Focus on papers 5, 6, and 7: *Let's Verify Step by Step*, *Scaling LLM Test-Time Compute Optimally*, and *Learning to Reason with LLMs*.

Together, they help explain three important aspects of modern reasoning models: how intermediate steps are evaluated, how additional computation improves answers, and how reinforcement learning trains models to reason for longer.

**Important limitation:** OpenAI has published substantial research and system documentation about reasoning, but has not disclosed a complete, reproducible training recipe or full architecture for its latest proprietary reasoning models.
