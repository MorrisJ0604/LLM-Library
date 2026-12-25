# ChatGPT Codex milestone research papers (2021–2026)

**Research bibliography · Updated December 25, 2026**

OpenAI Codex has evolved through two major generations:

1. **Original Codex (2021):** A GPT model fine-tuned on GitHub code, focused on code completion and code generation. It was the research foundation behind an early version of GitHub Copilot.
2. **ChatGPT Codex (2025–2026):** An autonomous software engineering agent that can understand repositories, modify files, execute commands, run tests, debug applications, and complete long-running engineering tasks.

These generations are related, but they are not the same product or model architecture.

The original Codex research is documented in a dedicated academic paper. The newer ChatGPT Codex generation is documented through technical announcements, system-card addenda, benchmark papers, and working papers.

## 1. Original Codex: code-trained GPT models

*2021 · Foundational research*

### 1. Evaluating Large Language Models Trained on Code (July 7, 2021)

**Essential reading · Original Codex paper**

- **Authors:** Mark Chen, Jerry Tworek, Heewoo Jun, Qiming Yuan, Henrique Ponde de Oliveira Pinto, Jared Kaplan, et al.
- **Organization:** OpenAI.
- **Publication:** arXiv:2107.03374, 2021.
- **Model:** OpenAI Codex.
- **Main contributions:**
  - Introduced Codex, a GPT model fine-tuned on publicly available GitHub code.
  - Investigated Python code generation.
  - Introduced the HumanEval benchmark.
  - Evaluated functional correctness using generated programs and unit tests.
  - Introduced pass@k evaluation.
  - Investigated multiple-sample generation as a strategy for improving code correctness.
- **Importance:** The fundamental research paper behind the original Codex model.

The paper reported 28.8% pass@1 on HumanEval for its Codex model and 70.2% pass@100. These are historical results for that model, not performance figures for today's ChatGPT Codex.

**Original paper and PDF:**
- [Read paper on arXiv](https://arxiv.org/abs/2107.03374)
- [Download original PDF](https://arxiv.org/pdf/2107.03374)

### 2. HumanEval: The benchmark introduced with Codex (2021)

- **Creators:** Mark Chen and collaborators at OpenAI.
- **Publication:** Included in the Codex research paper.
- **Research topic:** Functional correctness of program synthesis.
- **Main contributions:**
  - 164 Python programming problems.
  - Function descriptions and reference tests.
  - Automated execution-based evaluation.
  - pass@k measurement.
- **Importance:** Established a widely used benchmark for evaluating code-generation models.

**Resources:**
- [Original Codex paper](https://arxiv.org/abs/2107.03374)
- [OpenAI HumanEval GitHub repository](https://github.com/openai/human-eval)

## 2. From code generation to autonomous software engineering

*2023–2024 · Repository-level understanding and coding agents*

The important transition here is from generating an individual function to modifying an existing software project.

### 3. SWE-bench: Can Language Models Resolve Real-World GitHub Issues? (October 2023)

**Essential reading**

- **Authors:** Carlos E. Jimenez, John Yang, Alexander Wettig, Shunyu Yao, Kexin Pei, Ofir Press, Karthik Narasimhan.
- **Publication:** ICLR 2024.
- **Main contributions:**
  - Introduced 2,294 real-world software engineering tasks.
  - Tasks extracted from GitHub issues and pull requests.
  - Evaluation across 12 Python repositories.
  - Requires models to understand entire repositories and make coordinated code modifications.
  - Uses automated tests to evaluate solutions.
- **Importance:** Helped establish repository-level software engineering as a benchmark for autonomous coding agents.

**Original paper and PDF:**
- [Read paper](https://arxiv.org/abs/2310.06770)
- [Download PDF](https://arxiv.org/pdf/2310.06770)

### 4. RepoBench: Benchmarking Repository-Level Code Auto-Completion Systems (2023)

- **Authors:** Tianyang Liu, Canwen Xu, Julian McAuley.
- **Publication:** ICLR 2024.
- **Main contributions:**
  - Repository-level code completion.
  - Cross-file code retrieval.
  - Repository context understanding.
  - Pipeline-based code completion evaluation.
- **Importance:** Highlights why understanding surrounding source code is important for accurate code generation.

**Original paper and PDF:**
- [Read publication](https://arxiv.org/abs/2306.03091)
- [Download PDF](https://arxiv.org/pdf/2306.03091)

### 5. SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering (May 2024)

**Essential reading**

- **Authors:** John Yang, Carlos E. Jimenez, Alexander Wettig, Kilian Lieret, Shunyu Yao, Karthik Narasimhan, Ofir Press.
- **Publication:** NeurIPS 2024.
- **Main contributions:**
  - Introduced an agent-computer interface (ACI).
  - Enabled autonomous navigation of software repositories.
  - File reading and editing.
  - Command-line execution.
  - Automated test execution.
  - Interaction with development environments.
- **Importance:** Demonstrates that an agent's interface to the computer is as important as its underlying language model.

**Original paper and PDF:**
- [Read paper](https://arxiv.org/abs/2405.15793)
- [Download NeurIPS PDF](https://papers.nips.cc/paper_files/paper/2024/file/...) 

### 6. OpenHands: An Open Platform for AI Software Developers as Generalist Agents (July 2024)

- **Authors:** Xingyao Wang, Boxuan Li, Yufan Song, Frank F. Xu, Xiangru Tang, et al.
- **Publication:** ICLR 2025.
- **Former project name:** OpenDevin.
- **Main contributions:**
  - General-purpose software engineering agents.
  - Terminal and browser interaction.
  - Sandboxed code execution.
  - Multi-agent coordination.
  - Benchmark integration.
- **Importance:** Provides a useful architectural reference for building an autonomous coding-agent platform.

**Original paper and PDF:**
- [Read paper](https://arxiv.org/abs/2407.16741)
- [Download PDF](https://arxiv.org/pdf/2407.16741)

### 7. LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code (2024)

- **Authors:** Naman Jain, Alex Gu, Wen-Ding Li, Fanjia Yan, Tianjun Zhang, Sida Wang, Armando Solar-Lezama, Koushik Sen, Ion Stoica, et al.
- **Publication:** ICLR 2025.
- **Main contributions:**
  - Continuously updated programming problems.
  - Contamination-resistant evaluation.
  - Code execution and self-repair.
  - Test-output prediction.
  - Competitive programming evaluation.
- **Importance:** Helps measure whether a coding model can solve genuinely new programming problems.

**Original paper and PDF:**
- [Read publication](https://arxiv.org/abs/2403.07974)
- [Download PDF](https://arxiv.org/pdf/2403.07974)

## 3. ChatGPT Codex: the transition to coding agents

*2025 · OpenAI Codex product and model milestones*

An important distinction: these documents are not all academic research papers. They are primary OpenAI sources documenting the evolution of the ChatGPT Codex product and its underlying models.

### 8. Introducing Codex (May 16, 2025)

**Major product milestone**

- **Publisher:** OpenAI.
- **Model:** codex-1.
- **Document type:** Official technical product announcement.
- **Main contributions:**
  - Cloud-based software engineering agent.
  - Multiple coding tasks running in parallel.
  - Isolated cloud environments.
  - Repository access.
  - Feature implementation and bug fixing.
  - Automated testing and pull-request proposals.
- **Technical foundation:** codex-1 was an o3-based model optimized through reinforcement learning on real-world coding tasks.
- **Importance:** Marks the beginning of the modern ChatGPT Codex cloud-agent product.

**Original document:** [Introducing Codex](https://openai.com/index/introducing-codex/)

### 9. Introducing upgrades to Codex: GPT-5-Codex (September 15, 2025)

**Major model milestone**

- **Publisher:** OpenAI.
- **Model:** GPT-5-Codex.
- **Document type:** Technical product announcement.
- **Main contributions:**
  - Coding-specific optimization of GPT-5.
  - Agentic coding.
  - Improved interaction with terminals and IDEs.
  - Cloud-based software engineering.
  - Code review.
  - Improved autonomous task completion.
- **Importance:** Introduces a dedicated coding-optimized GPT-5 model for the Codex ecosystem.

**Original document:** [Introducing upgrades to Codex](https://openai.com/index/introducing-upgrades-to-codex/)

### 10. Addendum to GPT-5 System Card: GPT-5-Codex (September 15, 2025)

**Essential safety document**

- **Publisher:** OpenAI.
- **Document type:** System-card addendum.
- **Main contributions:**
  - Coding-specific model safety.
  - Reinforcement learning on software engineering tasks.
  - Security evaluation.
  - Prompt-injection safeguards.
  - Sandboxed execution.
  - Configurable network access.
- **Importance:** The most relevant dedicated safety document for the first GPT-5-Codex model.

**Original document and PDF:**
- [Read system-card addendum](https://openai.com/index/gpt-5-codex-system-card/)
- [OpenAI deployment safety hub](https://deploymentsafety.openai.com/)

### 11. Building More with GPT-5.1-Codex-Max (November 19, 2025)

- **Publisher:** OpenAI.
- **Model:** GPT-5.1-Codex-Max.
- **Document type:** Technical product announcement.
- **Main contributions:**
  - Long-running engineering tasks.
  - Multi-context-window operation.
  - Context compaction.
  - Complex debugging.
  - Large-scale refactoring.
  - Improved token efficiency.
- **Importance:** Demonstrates the transition toward coding agents that can work across much longer tasks and larger projects.

OpenAI also reported evaluations on SWE-bench Verified, SWE-Lancer, and Terminal-Bench 2.0.

**Original document:** [GPT-5.1-Codex-Max announcement](https://openai.com/index/gpt-5-1-codex-max/)

### 12. GPT-5.3-Codex System Card (February 5, 2026)

**Major technical milestone**

- **Publisher:** OpenAI.
- **Model:** GPT-5.3-Codex.
- **Document type:** Official system card.
- **Main contributions:**
  - Long-running agentic software engineering.
  - Stronger reasoning and professional knowledge.
  - Research and tool-use capabilities.
  - Improved collaboration while the agent is working.
  - Cybersecurity capability evaluations and safeguards.
- **Importance:** Documents the safety and capability evaluation of a more advanced agentic coding model.

OpenAI describes GPT-5.3-Codex as combining the coding performance of GPT-5.2-Codex with stronger reasoning and professional knowledge.

**Original document:** [GPT-5.3-Codex System Card](https://deploymentsafety.openai.com/gpt-5-3-codex/gpt-5-3-codex.pdf)

### 13. The Shift to Agentic AI: Evidence from Codex (June 25, 2026)

**Important first-party working paper**

- **Authors:** Drew Johnston, David Holtz, Alex Martin Richmond, Christopher Ong, Prasanna Tambe, Aaron Chatterji.
- **Publisher:** OpenAI.
- **Publication:** June 2026.
- **Document type:** Working paper, arXiv:2606.26959.
- **Main contributions:**
  - Large-scale analysis of Codex usage.
  - Agentic AI adoption.
  - Changes in software engineering workflows.
  - Differences between individual, organizational, and internal usage.
  - Task duration and complexity.
  - Economic implications of delegated AI work.
- **Importance:** One of the most directly relevant research papers on how ChatGPT Codex is used in real-world work.

**Original paper and PDF:**
- [Read paper on arXiv](https://arxiv.org/abs/2606.26959)
- [Download PDF](https://arxiv.org/pdf/2606.26959)
- [OpenAI research](https://openai.com/research/)

### 14. Separating Signal from Noise in Coding Evaluations (July 8, 2026)

- **Publisher:** OpenAI.
- **Publication:** July 2026.
- **Document type:** Research publication.
- **Main contributions:**
  - Auditing SWE-bench Pro.
  - Evaluating benchmark task validity.
  - Identifying broken or ambiguous tasks.
  - Human-supervised agent review.
  - Improving reliability of software engineering evaluations.
- **Importance:** Demonstrates why benchmark quality is critical when measuring autonomous coding capabilities.

**Original document:** [OpenAI research](https://openai.com/research/)

## 4. Software engineering benchmarks for Codex

*2025–2026 · Long-horizon software engineering*

These papers are especially important because modern Codex is evaluated on repository-level and long-horizon software engineering tasks rather than just writing individual functions.

### 15. SWE-Lancer: Can Frontier LLMs Earn $1 Million from Real-World Freelance Software Engineering? (February 2025)

**Essential reading**

- **Authors:** Samuel Miserendino, Michele Wang, Tejal Patwardhan, Johannes Heidecke.
- **Publication:** ICML 2025, PMLR Volume 267, pages 44412–44450.
- **Main contributions:**
  - More than 1,400 real-world freelance software engineering tasks.
  - Tasks valued at $1 million in real-world payouts.
  - Bug fixes and large feature implementations.
  - Engineering management and proposal selection.
  - Human-verified evaluation.
- **Importance:** Moves software engineering evaluation closer to real commercial work.

**Original paper and PDF:**
- [Read paper](https://arxiv.org/abs/2502.12115)
- [ICML publication](https://proceedings.mlr.press/)
- [OpenAI announcement](https://openai.com/index/swe-lancer/)

### 16. SWE-Bench Pro: Can AI Agents Solve Long-Horizon Software Engineering Tasks? (September 2025)

- **Authors:** Xiang Deng, Jeff Da, Edwin Pan, Yannis Yiming He, Charles Ide, et al.
- **Publication:** arXiv:2509.16941.
- **Main contributions:**
  - 1,865 software engineering tasks.
  - 41 actively maintained repositories.
  - Enterprise-oriented software tasks.
  - Long-horizon engineering work.
  - Multi-file code modifications.
  - Human-verified task resolution.
- **Importance:** A more demanding evaluation environment for autonomous coding agents.

**Original paper and PDF:**
- [Read paper](https://arxiv.org/abs/2509.16941)
- [Download PDF](https://arxiv.org/pdf/2509.16941)

### 17. SWE-Bench Pro V2: A Cleaner, Harder-to-Game Coding Benchmark (October 2026)

- **Authors:** Soham Dan, Jeff Da, Sanyam Bhutani, Miguel Romero Calvo, Ivan Guevara, et al.
- **Publication:** arXiv:2610.24206.
- **Main contributions:**
  - Re-auditing benchmark tasks.
  - Expert adjudication.
  - Repairing or removing invalid tasks.
  - Hardened execution environments.
  - More reliable patch evaluation.
  - A harder subset for separating advanced agent capabilities.
- **Importance:** Relevant to measuring coding-agent progress when models can increasingly exploit flaws in traditional benchmarks.

**Original paper and PDF:**
- [Read paper](https://arxiv.org/abs/2610.24206)
- [Download PDF](https://arxiv.org/pdf/2610.24206)

### 18. SWE-AGI: Benchmarking Specification-Driven Software Construction with MoonBit in the Era of Autonomous Agents (February 2026)

- **Authors:** Zhirui Zhang, Hongbo Zhang, Haoxiang Fei, Zhiyuan Bao, Yubin Chen, et al.
- **Publication:** arXiv:2602.09447.
- **Main contributions:**
  - End-to-end software construction from formal specifications.
  - Large-scale code generation.
  - Parsers, interpreters, binary decoders, and SAT solvers.
  - Long-horizon architectural reasoning.
  - Reduced contamination through a newer programming-language ecosystem.
- **Importance:** Evaluates whether coding agents can build substantial software systems instead of merely patching existing projects.

**Original paper and PDF:**
- [Read paper](https://arxiv.org/abs/2602.09447)
- [Download PDF](https://arxiv.org/pdf/2602.09447)

### 19. Generalization Beyond Coding: An Empirical Comparison of Coding Agents and Purpose-Built Agents (December 20, 2026)

- **Authors:** Jiacheng Sang, Shicheng Liu, Marquita Ellis, Monica S. Lam.
- **Publication:** arXiv:2612.33016.
- **Main contributions:**
  - Evaluates Codex beyond traditional software engineering.
  - Compares general-purpose coding agents against specialized agents.
  - Covers finance, clinical reasoning, data analysis, information retrieval, and scientific research.
  - Studies the trade-off between general-purpose agents and task-specific systems.
- **Importance:** Particularly interesting for understanding whether modern coding agents are becoming general-purpose computer-use agents.

**Original paper and PDF:**
- [Read paper](https://arxiv.org/abs/2612.33016)
- [Download PDF](https://arxiv.org/pdf/2612.33016)

## 5. Codex development timeline

1. **July 2021 — Original Codex:** Code fine-tuning, HumanEval and program synthesis.
2. **October 2023 — SWE-bench:** Real-world GitHub issue resolution.
3. **May–July 2024 — SWE-agent and OpenHands:** Autonomous repository and computer interaction.
4. **May 16, 2025 — ChatGPT Codex:** Cloud-based coding agent, codex-1.
5. **February 2025 — SWE-Lancer:** Real-world freelance software engineering benchmark.
6. **September 2025 — GPT-5-Codex:** Dedicated agentic coding model.
7. **November 2025 — GPT-5.1-Codex-Max:** Long-horizon tasks and context compaction.
8. **February 2026 — GPT-5.3-Codex:** Advanced reasoning and autonomous software engineering.
9. **June–July 2026 — Codex economic research:** Real-world usage and coding benchmark reliability.
10. **October–December 2026 — Advanced agent benchmarks:** SWE-Bench Pro V2 and generalization beyond coding.

For the latest product development, the [official Codex changelog](https://learn.chatgpt.com/docs/changelog) records updates through December 23, 2026, including CLI 0.180.0. These are software releases, not research papers.

## 6. Recommended reading order

For understanding the underlying technology and eventually building your own autonomous coding agent, I recommend these 12 documents in this order:

| Priority | Paper/document | Knowledge to acquire |
|---:|---|---|
| 1 | Evaluating Large Language Models Trained on Code | Code LLM training |
| 2 | HumanEval | Functional correctness |
| 3 | SWE-bench | Repository-level engineering |
| 4 | RepoBench | Repository context |
| 5 | SWE-agent | Agent-computer interaction |
| 6 | OpenHands | Coding-agent architecture |
| 7 | SWE-Lancer | Real-world engineering tasks |
| 8 | GPT-5-Codex System Card | Codex-specific safety |
| 9 | GPT-5.1-Codex-Max announcement | Long-running agent design |
| 10 | GPT-5.3-Codex System Card | Advanced coding-agent capabilities |
| 11 | SWE-Bench Pro V2 | Reliable agent evaluation |
| 12 | The Shift to Agentic AI | Real-world Codex usage |

## 7. Research areas for building a Codex-like system

| Research area | Technical topics |
|---|---|
| Code foundation models | Code pretraining, FIM, code tokenization |
| Repository understanding | AST, dependency graphs, code retrieval |
| Agent architecture | Planning, ReAct, tool calling, memory |
| Execution environments | Shell, Docker, sandboxing, filesystem |
| Software verification | Unit tests, integration tests, static analysis |
| Long-horizon reasoning | Context compaction, task decomposition |
| Multi-agent engineering | Parallel agents, task delegation, coordination |
| Agent evaluation | HumanEval, SWE-bench, SWE-Lancer, Terminal-Bench |

## 8. Official OpenAI Codex resources

- [Original Codex cloud-agent announcement](https://openai.com/index/introducing-codex/)
- [GPT-5-Codex System Card Addendum](https://deploymentsafety.openai.com/)
- [GPT-5.3-Codex System Card](https://deploymentsafety.openai.com/gpt-5-3-codex/gpt-5-3-codex.pdf)
- [GPT-5.1-Codex-Max](https://openai.com/index/gpt-5-1-codex-max/)
- [The Shift to Agentic AI research PDF](https://arxiv.org/pdf/2606.26959)
- [Codex CLI GitHub repository](https://github.com/openai/codex)
- [Codex developer documentation](https://developers.openai.com/codex/)

## Final perspective

Pay particular attention to the transition from the 2021 Codex paper to SWE-agent and then to the modern ChatGPT Codex system. The central research challenge changed from generating correct code to autonomously understanding, modifying, executing, testing, and maintaining entire software projects.

Do not mistake a Codex product announcement or system card for a peer-reviewed architecture paper. OpenAI has not publicly disclosed a complete architecture and training recipe for its modern Codex models.

---

**Bibliographic note:** This file preserves the reading-list structure and claims of the answer. Before using it as a formal scholarly bibliography, verify each citation, author list, publication venue, date, and direct PDF URL against the linked publisher or arXiv record. Some product announcements and system cards are not academic papers.
