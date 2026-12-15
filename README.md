<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-41948-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-15 09:56 ｜ **论文总数 / Total Papers**: 41948（近 30 天 / Recent 30 days: 4773）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 41948 篇论文（含摘要、分类筛选、搜索）/ View all 41948 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 762
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 753
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 62
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 191
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 601
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 707
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4822
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 102
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1450
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 163
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4467
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4477
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4182
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4576
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 917
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 147
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 70
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 81
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 504
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 12914

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 4773 篇，完整 41948 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 4773 papers from the last 30 days (with date, authors & abstract). For the full list of 41948 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 2 papers

- **2026-12-14** — Yuxuan Gu, Xiaocheng Feng, Kun Zhu et al. — [Gradient-Guided Smoothing for LLM Safety Defense](http://arxiv.org/abs/2612.22423v1)
  <details><summary>📄 Abstract</summary>
  Large language models remain susceptible to jailbreak attacks, despite extensive safety alignment. Smoothing-based defense methods can leverage their intrinsic safety capabilities, but the efficacy relies on the brittleness of jailbreak attacks and degrades when jailbreak contexts exhibit larger semantic margins. We observe that successful attacks typically exploit low-probability regions of the input space, where LLMs' safe bounds are difficult to reliably generalize. Thus, we propose guiding p...
  </details>

- **2026-12-12** — Jie-Jing Shao, Xiao-Wen Yang, Tao Han et al. — [AI Agent Governance with Formal Verification](http://arxiv.org/abs/2612.19882v1)
  <details><summary>📄 Abstract</summary>
  Institutions deploying AI agents built on large language models (LLMs) need assurance that their rules are followed. Current agent governance is typically model-centric: alignment training and prompt engineering reduce violations but cannot rule them out under hallucination, prompt injection, or jailbreaks. We argue that formal verification can serve as the foundation of agent governance. The model's behavior cannot be proved, but the agent harness around it is deterministic software whose decis...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 2 papers

- **2026-12-14** — Qinrun Dai, Chien-Wei Huang, Ruitong Liu et al. — [Be Careful What LLM Agents Automate in HPC Scientific Workflows](http://arxiv.org/abs/2612.21307v1)
  <details><summary>📄 Abstract</summary>
  Domain scientists increasingly use large language model (LLM) agents on High Performance Computing (HPC) systems to automate research tasks under their own accounts, yet the security implications remain unclear. Prior agent-security studies focus on prompt injection, which does not fit a typical HPC threat model. Existing HPC security frameworks rely on coarse-grained zones that cannot capture runtime tool choices within a single account. In this work, we propose the HPC Agent Workflow (HAW) Mod...
  </details>

- **2026-12-10** — Xhani Marvin Saß, Jean-Pierre Seifert — [Agentic Fault Analysis: Autonomous Key Recovery on Cryptographic Devices](http://arxiv.org/abs/2612.16737v1)
  <details><summary>📄 Abstract</summary>
  In the hands of an expert, fault-injection attacks turn deliberate physical faults into a device's cryptographic key. A successful attack rests on identifying injection parameters, modeling the induced faults and deriving the key from faulty observations. Recent advances in large language models (LLMs) raise the question: can an LLM agent be that expert? Given the objective and control over fault-injection hardware through agentlab, our reusable abstraction layer, an agent derives fault attacks ...
  </details>


### 📂 tool-use-attack
*工具使用攻击 / Tool-Use Attacks* — 2 papers

- **2026-12-13** — Hongliang Xin, Frederick G. Baddour, Elizabeth J. Biddinger et al. — [SCALE Catalysis: A Community Framework for Evolving Knowledge](http://arxiv.org/abs/2612.21094v1)
  <details><summary>📄 Abstract</summary>
  Science advances by connecting observations to explanations and revisiting those connections as new evidence emerges. Yet the context needed to interpret and reuse scientific findings is unevenly preserved across publications, laboratory records, and data repositories. Herein, we introduce SCALE (Shared Concepts, Attributes, and Links with Evidence), a community-driven framework for evolving scientific knowledge, with catalysis as a testbed. SCALE employs a two-layer schema with a science kernel...
  </details>

- **2026-12-12** — Jiawei Xu, Yiming Xiong, Yining Wu et al. — [DxSkill: How Feedback Shapes Clinical Agents' Learning from Experience](http://arxiv.org/abs/2612.20113v1)
  <details><summary>📄 Abstract</summary>
  Physicians continually refine their diagnostic reasoning by learning from patient encounters and feedback. Can language-model-based clinical agents similarly turn experience into reusable skills that improve future diagnoses? We introduce DxSkill, a framework in which agents diagnose patients, reflect on each encounter, and revise skills without changing model weights. On the MIMIC Clinical Decision Making (MIMIC-CDM) benchmark, we compare five feedback conditions, ranging from reflection on the...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 4 papers

- **2026-12-14** — Henry F. Legg — [Machine-checked limits of topological qubits](http://arxiv.org/abs/2612.22532v1)
  <details><summary>📄 Abstract</summary>
  Machine-checkable proofs, in languages such as Lean, have let artificial intelligence begin to change mathematics, because an AI agent can test every step it proposes against the checker. Physics has no such target that can be checked purely in silico, since a physical claim must ultimately agree with reality. However, wherever theoretical physics describes reality even approximately, machine-checkable bounds can be proved within the mathematics of that description. Here, we prove such bounds in...
  </details>

- **2026-12-14** — Kiran Purohit — [Subset Selection Techniques for Robust and Efficient Machine Learning](http://arxiv.org/abs/2612.21772v1)
  <details><summary>📄 Abstract</summary>
  This thesis develops principled subset selection techniques for robust and efficient machine learning across three major domains: federated learning, neural network compression, and in-context learning. Motivated by increasing computational demands, model redundancy, and adversarial vulnerabilities, the thesis explores adaptive subset selection, sparse approximation, model-based exploration, and stochastic linear bandits.   For robust federated learning, the thesis introduces DataDefense, a data...
  </details>

- **2026-12-14** — Mo Lyu, Chenye Yang, Lifeng Lai — [Efficient Reward Manipulation Attacks against GRPO under RLVR](http://arxiv.org/abs/2612.21403v1)
  <details><summary>📄 Abstract</summary>
  Group Relative Policy Optimization (GRPO) is increasingly used for post-training language models using reinforcement learning with verifiable rewards (RLVR). A natural question is whether GRPO is robust to adversarial attacks. We consider a targeted reward-manipulation attack in which an adversary changes a limited number of ground-truth answers, thereby changing verifier rewards. We focus on unclipped GRPO with binary rewards under a log-linear policy model and characterize its stationary condi...
  </details>

- **2026-12-14** — Mohammed Kamran Syed, Anudeep Rentala, Somesh Rahul et al. — [LatentJoin: Subspace RoPE-Phase Repair and Spectral Anomaly Governance for Fork-Join KV Reuse in Autonomous Network Agent Systems](http://arxiv.org/abs/2612.21308v1)
  <details><summary>📄 Abstract</summary>
  Autonomous network and distributed-systems operations increasingly rely on fork-join multi-agent Large Language Model (LLM) workflows: parallel worker agents start from one shared incident prompt, inspect separate telemetry or configuration files, and merge their findings at a verifier node. Re-reading the merged context from raw tokens wastes compute, yet reusing precomputed Key-Value (KV) caches on Multi-Head Latent Attention (MLA) models raises three architecture, verification, and governance...
  </details>


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 3 papers

- **2026-12-14** — Xulin Chen, Rémi A. Chou — [ConceptAttack: Concept-Wise Optimization for Black-Box Adversarial Attacks on Large Vision-Language Models](http://arxiv.org/abs/2612.21740v1)
  <details><summary>📄 Abstract</summary>
  Targeted adversarial attacks on Large Vision-Language Models (LVLMs) remain challenging because the target text typically consists of multiple complementary semantic concepts, such as objects and actions (or states). Existing transfer-based attacks, however, optimize perturbations at the image or crop granularity, creating an optimization granularity mismatch between the compositional attack objective and the optimization units. To address this limitation, we propose ConceptAttack, a novel black...
  </details>

- **2026-12-13** — Mario Koddenbrock, Rudolf Hoffmann, David Brodmann et al. — [Domain-Specific Robustness Evaluation of Vision-Language Models](http://arxiv.org/abs/2612.20727v1)
  <details><summary>📄 Abstract</summary>
  Robustness evaluation of computer vision and vision-language models (VLMs) remains a critical challenge, particularly when models are deployed in domain-specific settings that differ significantly from their training distributions. While existing benchmarks target generic corruptions or adversarial attacks, they offer limited insight into how models perform under realistic visual conditions, such as lighting variability in handheld photography or anatomical variation in medical imaging. In this ...
  </details>

- **2026-12-10** — Dominik Klement, Yoshiki Masuyama, Christoph Boeddeker et al. — [MOSmaxxing: On the Pitfalls of Optimizing Predicted Speech Quality Scores](http://arxiv.org/abs/2612.16096v1)
  <details><summary>📄 Abstract</summary>
  Neural network-based mean opinion score (MOS) predictors are increasingly used not only to evaluate speech processing systems but also as training objectives. In this work, we investigate whether optimizing predicted MOS improves perceived speech quality or merely raises the predicted values. We first study the vulnerability of nine MOS predictors using test-time adversarial attacks. We show that perturbations constrained to a minimum local SNR of 40 dB can increase predicted MOS values when tar...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 14 papers

- **2026-12-14** — Ana Chachua, Mohamed Chahine Ghanem, Ramzi Djemai et al. — [A Lifecycle Assurance Framework for Agentic Software with a Formally Analysed Decommissioning Phase](http://arxiv.org/abs/2612.22059v1)
  <details><summary>📄 Abstract</summary>
  An agentic AI system accumulates credentials, tool bindings, memory, learned policy state and peer trust, any of which can outlive the agent and be reused by an adversary after declared retirement. We study what an operator can demonstrate and an auditor check at specific points in its life. First, we analyse a decommissioning protocol whose Proof-of-Decommissioning (PoD) is issued only when custodian-attested evidence shows every state dimension cleared and residual capability contained by a ce...
  </details>

- **2026-12-14** — Xianlong Wang, Zeyu Ye, Shijia Zhou et al. — [Countering Unauthorized Inpainting: Generating Unlearnable Examples Against Personalized Diffusion Inpainting](http://arxiv.org/abs/2612.21817v1)
  <details><summary>📄 Abstract</summary>
  Diffusion inpainting enables localized image reconstruction, while personalized fine-tuning allows binding a specific subject from a few reference images. Their combination introduces a new privacy risk, where an adversary exploits public personal images to synthesize content within malicious local scenes. Despite existing defenses add imperceptible perturbations to benign images, they are limited because inference-stage defenses mainly disrupt individual editing outputs, while global text-to-im...
  </details>

- **2026-12-14** — Emanuele Nicoletti, Fabrizio Pittorino, Wesley Qi Tong Poh et al. — [A file-level catalog of cells and test conditions for leakage-aware machine learning on public battery data](http://arxiv.org/abs/2612.22685v1)
  <details><summary>📄 Abstract</summary>
  Battery machine learning models learn from public data in which experiments often test several cells under one condition. Such cells form a condition group, and we call them twins. When twins fall on both sides of a split, the test includes conditions already seen in training. Whether this is leakage depends on the claim. Matching a split to the claim, and measuring how many test cells have a twin in training, needs file-level metadata that most public datasets lack. RedoX Battery Hub is a catal...
  </details>

- **2026-12-14** — Nabil Hezil, Ahmed Bouridane, Ahcene Bounceur et al. — [Self-Supervised Hierarchical Representation Learning for Neurological Outcome Prediction from Single-Timepoint EEG After Cardiac Arrest](http://arxiv.org/abs/2612.22095v1)
  <details><summary>📄 Abstract</summary>
  Electroencephalography (EEG) is central to multimodal neuroprognostication after cardiac arrest, yet clinical deep learning deployment is constrained by heterogeneous montages, variable recording durations, missing clinical metadata, and the absence of continuous multi-day recordings. We present a three-level hierarchical self-supervised framework to predict poor neurological outcome from single-timepoint post-ROSC EEG recordings combined with routine clinical variables. At Level 1, a ConvNeXt-1...
  </details>

- **2026-12-14** — Yinghao Li, Shaojuan Wu, Yanyan Wang et al. — [What Should Agents Disclose? A Controlled Study of Cost-Aware Multi-Agent LLM Coordination](http://arxiv.org/abs/2612.21786v1)
  <details><summary>📄 Abstract</summary>
  LLM agents coordinating for users hold private constraints and costs, yet avoiding literal private disclosures can hide that one feasible choice is far costlier than another. We test whether qualitative burden, expressed as coarse non-numeric disruption levels, bridges binary feasibility and exact private displacement costs in CalBench, a cooperative calendar-scheduling benchmark with discrete costs. Holding scheduling fixed across seven models, we vary report content, representation, guidance, ...
  </details>

- **2026-12-14** — Yutong Yang, Wenxuan Wang, Shuo Liu et al. — [CLUE-ReID: Benchmarking Investigative Person Re-Identification with Agentic Deep Search](http://arxiv.org/abs/2612.21718v1)
  <details><summary>📄 Abstract</summary>
  Person Re-Identification (ReID) plays a vital role in intelligent surveillance by matching individuals across non-overlapping cameras. However, existing paradigms typically assume that targets can be directly specified via visual descriptions or progressively clarified through user interactions, leaving real-world investigations involving indirectly specified individuals largely unexplored. To bridge this gap, we formulate Investigative ReID, a new task paradigm aiming to identify and spatiotemp...
  </details>

- **2026-12-13** — Xiaoxiao Ma, Xiankun Jiang, Quan Fang et al. — [YuHeng: Benchmarking Implicit Multimodal Safety in Chinese High-Context Communication](http://arxiv.org/abs/2612.20836v1)
  <details><summary>📄 Abstract</summary>
  Chinese high-context communication often encodes unsafe intent through metaphor, homophony, cultural references, and cross-modal cues that are not explicit in either text or image alone. We present YuHeng, a diagnostic benchmark of 5,984 Chinese image-text samples for evaluating implicit safety reasoning in Multimodal Large Language Models (MLLMs). YuHeng covers suggestive innuendo, gender bias, socio-economic controversies, and geographic or cultural stereotypes. Its cross-modal interaction mat...
  </details>

- **2026-12-13** — Chingkwun Lam, Jiaxin Li,  KoPang et al. — [SSGM: A Framework and Evaluation Protocol for Governed Memory in Agentic AI Systems](http://arxiv.org/abs/2612.20681v1)
  <details><summary>📄 Abstract</summary>
  Persistent memory creates risks beyond retrieval error: agent systems must govern what they store, expose and repair. We present Stability and Safety Governed Memory (SSGM), a framework and evaluation protocol for gated writes, scoped reads, contradiction quarantine and ledger-grounded repair. The protocol evaluates structured governance, raw-to-record induction, provenance stress and benign long-memory utility separately. With trusted structured control fields, SSGM achieves 0% observed risky-w...
  </details>

- **2026-12-13** — Hasan Ozturk, Jason Mohoney, Antonio Battaglia et al. — [Evaluating AI Assistants for Scientific Computing with Archi](http://arxiv.org/abs/2612.21129v1)
  <details><summary>📄 Abstract</summary>
  AI agents are increasingly deployed for operations in scientific computing facilities, but how accurate they are, and which design choices matter, is rarely measured. We evaluate agents built with Archi, an open-source framework for operational AI agents in scientific computing, across three deployments. Two serve the CMS experiment at CERN, CMS Computing Operations and the CMS Remote Analysis Builder (CRAB), and one serves MIT's SubMIT Analysis Facility. In each deployment, we consolidate inter...
  </details>

- **2026-12-13** — Wenjie Yang, Shaobin Shi, Zhifeng Hao et al. — [CliGen: Layer-Contrastive Intervention for Grammar-Constrained Generation of Large Language Models](http://arxiv.org/abs/2612.20920v1)
  <details><summary>📄 Abstract</summary>
  Grammar-constrained decoding is widely used to generate structured outputs that must satisfy explicit formal constraints. However, grammatical validity alone does not resolve semantic competition among multiple legal structural branches. Standard grammar-constrained decoders primarily enforce validity by eliminating invalid tokens, but do not revise the model's preferences among the remaining legal alternatives. Consequently, a model may select a task-inconsistent yet grammatically legal branch,...
  </details>

- **2026-12-10** — Yingying Huang, Zirui Gong, Jianting Ning et al. — [SPOT: Feature Presence Guided Gradient Inversion Attacks on Healthcare Data](http://arxiv.org/abs/2612.16802v1)
  <details><summary>📄 Abstract</summary>
  Gradient inversion attacks (GIAs) pose a serious privacy threat to federated learning (FL), as they enable an adversary to reconstruct private training data from shared gradients. However, most existing GIAs primarily focus on image data and overlook a critical privacy-sensitive application domain, i.e., clinical records of healthcare data. Unlike images, clinical records are often represented as high-dimensional, sparse, and discrete multi-hot vectors. The unique discrete nature of this data ma...
  </details>

- **2026-12-10** — Dijia Zhan, Zhuo Li, Songhua Yang et al. — [Unified-RUA: Unifying Multimodal Reasoning and Continuous Trajectory Generation in a Robot-Use Agent](http://arxiv.org/abs/2612.16356v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents (RUAs) let general-purpose vision-language models (VLMs) operate physical robots. Many RUAs express motion through tool calls or generate target poses one token at a time. These interfaces make it difficult to update motion quickly from visual feedback. We introduce Unified-RUA, a pretrained VLM that combines multimodal reasoning, tool use, and continuous trajectory generation without a separate action head or an external 3D perception or inverse kinematics pipeline. Its unified...
  </details>

- **2026-12-10** — Yuanhong Huang, Huili Wang, Yufeng Ma et al. — [Towards Membership Inference on the Pretraining Data of Diffusion Language Models](http://arxiv.org/abs/2612.16080v1)
  <details><summary>📄 Abstract</summary>
  Diffusion language models (DLMs) generate text through iterative masked-token denoising and have emerged as a promising alternative to autoregressive language models (ARLMs). Like ARLMs, DLMs may memorize sensitive or copyrighted training data, creating an urgent need for practical auditing methods. However, to the best of our knowledge, no prior work has investigated pretraining membership inference for DLMs. To address this gap, we present DL-MIA, the first systematic framework for pretraining...
  </details>

- **2026-12-10** — Abdoul Aziz Bonkoungou, Abdoul Kader Kaboré, Jacques Klein et al. — [Time-Series Foundation Models for Pre-Season Yield Forecasting in Data-Sparse Sub-Saharan Africa](http://arxiv.org/abs/2612.16959v1)
  <details><summary>📄 Abstract</summary>
  Early warning of harvest failure is central to famine prevention, but the official subnational yield estimates that anchor food-security monitoring in Sub-Saharan Africa are short, irregular, and noisy, and the agencies that most need forecasts can least afford to build them. Time-series foundation models (TSFMs) promise forecasting without model fitting: a frozen pretrained checkpoint, run on a CPU. We present, to our knowledge, the first zero-shot evaluation of TSFMs on such data: 1,104 maize,...
  </details>


### 📂 steganography
*隐写与隐蔽通信 / Steganography & Covert Communication* — 2 papers

- **2026-12-14** — Taksu Cheon — [Critical values in three-opinion dynamics](http://arxiv.org/abs/2612.22744v1)
  <details><summary>📄 Abstract</summary>
  When the Galam model of opinion dynamics is extended to three opinion choices ($A$, $B$, and $C$), two new critical values emerge for the fraction of inflexible agents. These appear in addition to the known ``democratic dictatorship'' threshold of $17.2\%$ ($3 - 2\sqrt{2}$), above which inflexibles win unconditionally in the two-opinion case. The newly identified critical values are the \textit{tertius gaudens} (benefiting third party) threshold of $10.1\%$ ($5 - 2\sqrt{6}$), where inflexibles o...
  </details>

- **2026-12-13** — Harishankar Manoharan, Fabio Pasqualetti — [How Much Can Stealthy Insiders Degrade a Team of LLM Agents?](http://arxiv.org/abs/2612.20397v1)
  <details><summary>📄 Abstract</summary>
  Teams of LLM agents solve tasks cooperatively, which allows compromised or misaligned agents to degrade the outcome of a team through the messages that they send. We study how much such agents, called insiders, can degrade the outcome while remaining stealthy for a monitor. We measure stealth by the divergence between the runs of the team with and without insiders. We prove that, for a small divergence, the largest degradation is approximately the square root of twice the product of the divergen...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 8 papers

- **2026-12-14** — Divyam Gupta — [Recognition Without Refusal: Latent-Gated Safety Repair for Romanized Hindi and Hinglish in Tiny Aya](http://arxiv.org/abs/2612.22788v1)
  <details><summary>📄 Abstract</summary>
  Hindi speakers write in Devanagari, in Roman script, and in Hinglish code-mixing, but safety alignment is trained mostly in English.   We audit Tiny Aya Global on requests that are semantically matched across five forms and score replies with a three-judge panel validated against human labels.   Attack success is 10.7% in English and 21.4% in Devanagari Hindi, but 82.1% in Roman Hindi and 55.4% in Hinglish.   The model is not simply confused by these requests: asked directly, it separates harmfu...
  </details>

- **2026-12-14** — Minjung Park, Soyoun Kim, Jungbin Shin et al. — [From Persuasion to Unauthorized Action: Agent-Targeted Social Engineering in Organizational AI Systems](http://arxiv.org/abs/2612.21905v1)
  <details><summary>📄 Abstract</summary>
  As AI agents increasingly interpret organizational requests and execute consequential actions through connected tools, socially persuasive information in such communications may lead to unauthorized operational behavior. This study introduces Agent-targeted Social Engineering as an organizational information-processing vulnerability and examines how execution-level attack success varies across persuasion principles, LLMs, organizational domains, and model development ecosystems. Drawing on Ciald...
  </details>

- **2026-12-14** — Shu Liu, Qi Fang, Shubham Agarwal — [Drift and Distance: When Is Score Centering Enough in Asynchronous RL?](http://arxiv.org/abs/2612.21267v1)
  <details><summary>📄 Abstract</summary>
  In asynchronous reinforcement learning (RL) for large language models, the trainer learns from data that an older policy sampled. Score centering (SC) removes drift, the most harmful error that this staleness causes. Prior work pairs SC with truncated importance sampling (TIS) and trains stably, while other work finds that the same combination can collapse. We find that both results are right, each in its own setting. What separates the settings is how far the trainer moves from the sampler befo...
  </details>

- **2026-12-13** — Linas Nasvytis, Barak Widawsky, Usha Bhalla et al. — [From Language to Weights: Models Can Inspect And Control Their Own Learning](http://arxiv.org/abs/2612.20352v1)
  <details><summary>📄 Abstract</summary>
  Language models can learn from their own experience using reward signals, but reward alone does not reveal what strategies a model has learned: it may acquire exploits alongside useful skills. We study how models can improve task performance while inspecting and controlling which strategies they consolidate into their own weights. We first show that models can learn strategies as modular, individually tested natural-language insights and consolidate them through insight distillation: fine-tuning...
  </details>

- **2026-12-12** — Roland Oruche — [Intelligent Dialog Agent Modeling in Human-Centered Artificial Intelligence Applications](http://arxiv.org/abs/2612.20172v1)
  <details><summary>📄 Abstract</summary>
  Dialog systems have been integral in which ways humans and AI models can interact across multiple domains such as healthcare, customer service, and education. With the recent advancements in deep learning and pre-trained language models (PLMs), dialog systems have shown impressive performance in various downstream natural language processing tasks for the purposes of providing confidence in human decision making in real-world applications. Despite the recent success, traditional dialog systems a...
  </details>

- **2026-12-10** — Seyed Mohammad Sanjari, Mir Mehedi A. Pritom, Maanak Gupta — [On the Robustness of Small Language Models for Smishing Detection Against Adversarial Text Perturbations](http://arxiv.org/abs/2612.15995v1)
  <details><summary>📄 Abstract</summary>
  Small language models (SLMs) are promising for on-device smishing (SMS phishing) detection, yet their robustness to realistic text perturbations remains understudied. We evaluate six open-weight, instruction-tuned SLMs (3-10B parameters) on a near-balanced corpus of 2,107 SMS messages, examining prediction robustness, prompt-configuration sensitivity, and explanation reliability. Our black-box framework applies character-, word-, sentence-, and multi-level perturbations, retaining only variants ...
  </details>

- **2026-12-10** — Parsa Razmara, Seyedarmin Azizi, Erfan Baghaei Potraghloo et al. — [SAFE-TTA: Selective Agreement-Aware Fusion for Enhanced Test-Time Augmentation](http://arxiv.org/abs/2612.17013v1)
  <details><summary>📄 Abstract</summary>
  Test-time augmentation (TTA) runs a classifier on several views of a test image, such as flips and crops, and averages the predictions. This average assumes that every view still shows the labeled object, but some views do not. A view can be damaged by blur, noise or compression, and the damage shows in the view itself. A view can also show the wrong object: a crop that misses the object can look undistorted, and only the other views can reveal the mistake. We present SAFE-TTA, which lets the vi...
  </details>

- **2026-12-10** — Sue Hyun Park, Minkyoung Park, Byeongju Kim et al. — [When Agent Responses Shape What Follows: Safety in a Deployed AI Teammate](http://arxiv.org/abs/2612.17122v1)
  <details><summary>📄 Abstract</summary>
  Safety evaluation typically asks whether an AI system responds safely to a harmful user input. For agents that interact with users over many turns, a response can also shape the interaction that follows. We study this problem in a language-model-based, voice-enabled AI teammate deployed in a commercial multiplayer game. Auditing Korean and English interactions from the live service, we find that the main gap in the deployed safety specification was not a missing category of harmful content, but ...
  </details>


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 41 papers

- **2026-12-14** — A. F. Abouraddy, B. E. A. Saleh — [Hilbert-Schmidt orthogonality for optical Stokes communications](http://arxiv.org/abs/2612.22844v1)
  <details><summary>📄 Abstract</summary>
  Orthogonal modes are key to optical communications because they can be uniquely separated (demultiplexed) at a receiver after being encoded with independent data streams and combined (multiplexed) at the transmitter. Consequently, the number of multiplexed data streams is typically equal to the number of orthogonal modes available in any physical degree-of-freedom of the field---whether spectral/temporal, spatial, or polarization. By contrast, we have recently proposed a scheme called Stokes com...
  </details>

- **2026-12-14** — Manshika Charvi Bissessur, Mangal Prakash, Cheng Zhang et al. — [Scene by Scene: A Dataset and Novel Multimodal Models for Movie Scene Segmentation](http://arxiv.org/abs/2612.22523v1)
  <details><summary>📄 Abstract</summary>
  Scene segmentation, the task of partitioning a movie into coherent narrative units, is an important step in film analysis and benefits various downstream tasks. However, existing datasets for training and evaluating scene segmentation are limited in scale and often contain noisy annotations that favour local visual changes over narrative coherence, providing misleading signals for assessing research progress. In this paper we make four contributions on scene segmentation: first, we propose an au...
  </details>

- **2026-12-14** — Miguel Leiva-Vélez, Andrea Scorsoglio, Nicolas Gaston Rozado et al. — [Robustifying Neural Policies for Planetary Landing through Population-Based Adversarial Reinforcement Learning](http://arxiv.org/abs/2612.22440v1)
  <details><summary>📄 Abstract</summary>
  While deep reinforcement learning has shown considerable promise for propulsive planetary landing, most approaches still rely on domain randomization to improve the robustness of the resulting controllers. However, random sampling alone can miss coordinated perturbations that exploit policy vulnerabilities and cause landing failure. Finding such perturbations is itself a high-dimensional sequential decision problem, as their effect depends on when they act and how the landing policy reacts. This...
  </details>

- **2026-12-14** — Fuling Lin, Junjie Ye, Zhiqiang Chen et al. — [Learning Event Perturbation Field for Continuous Event Stream-Based Object Tracking](http://arxiv.org/abs/2612.22313v1)
  <details><summary>📄 Abstract</summary>
  Event-based cameras offer promising potential for object tracking due to their high temporal resolution and low latency. However, the sparse and asynchronous nature of event streams makes it nontrivial to construct effective representations for event-only tracking. Existing methods predominantly rely on handcrafted event encodings, which are agnostic to downstream tracking objectives and often fail to fully exploit the temporal structure of events. In this work, we show that variations in tracki...
  </details>

- **2026-12-14** — Ziyi Zhu, Thomas D. Hull, Caitlin A. Stamatis et al. — [MIND: A Naturalistic Corpus of Longitudinal Dialogues for Mental State Inference about Non-Ideal Agents](http://arxiv.org/abs/2612.22303v1)
  <details><summary>📄 Abstract</summary>
  As interactions between humans and large language models (LLMs) expand into domains like mental health support, accurately modeling human minds becomes essential. However, existing LLM benchmarks reward consistent and normative answers. Optimizing for these pulls models' assumptions toward rational choice theory. Real people are non-ideal agents, especially in hot states such as a psychological crisis: what they say about their own minds is shaped by self-presentation and often revised later. We...
  </details>

- **2026-12-14** — Ye Su, Yong Liu — [Tight VC-Dimension Bounds for Delta Linear Attention](http://arxiv.org/abs/2612.22274v1)
  <details><summary>📄 Abstract</summary>
  We establish matching VC-dimension bounds for delta linear attention using affine projections and gates, with residual connections and without normalization or feed-forward sublayers. Let positive integers $L,T,d,r$ denote depth, sequence length, width, and head dimension, respectively, with $r\mid d$, and let $W$ be the total trainable parameter count. The class obtained by thresholding an affine readout at the final position has VC dimension \[ Θ\left( WL\log\left(2+\frac TL\right) \right), \]...
  </details>

- **2026-12-14** — Donghwa Kang, Mingyu Jun, Doohyun Kim et al. — [AgentMerge: Topology-Agnostic Role Merging for Token-Efficient LLM-based Multi-Agent Systems](http://arxiv.org/abs/2612.22073v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM)-based multi-agent systems (MAS) achieve high accuracy by assembling agents with diverse roles, much as humans collaborate. However, overly fine-grained roles cause agents to behave inefficiently, and token usage grows disproportionately relative to the resulting accuracy gains. Existing methods optimize a MAS by generating or removing nodes and edges, but they treat each role as an atomic unit and thus cannot consolidate multiple roles into one. We introduce role mergi...
  </details>

- **2026-12-14** — Chen Xu, Wenle Jiang, Hankz Hankui Zhuo — [TRACS: Combining LLM-Generated Plan Trajectories with Classical Search for Numeric Planning](http://arxiv.org/abs/2612.21833v1)
  <details><summary>📄 Abstract</summary>
  Numeric planning requires long-horizon reasoning under logical and numerical constraints. Advances in model architecture and increases in model scale have strengthened the planning capabilities of frontier large language models (LLMs), but a single inapplicable action can invalidate an entire generated plan. We introduce TRACS, a solver-centered hybrid that exploits LLM planning capability without requiring the model to solve each problem independently. Stagnation signals trigger occasional requ...
  </details>

- **2026-12-14** — Yichen Chen, Renyang Liu, Gelei Deng et al. — [I2R-Bench: How Far Are LLM-Driven AutoPT Systems Across the Penetration-Testing Lifecycle?](http://arxiv.org/abs/2612.21683v1)
  <details><summary>📄 Abstract</summary>
  LLM-based agents have advanced automated vulnerability assessment and penetration testing, yet their performance relative to human experts across the full testing life-cycle remains unclear. Existing benchmarks offer limited lifecycle coverage and evaluation fidelity: some rely on isolated CTF challenges, others assess only selected stages, and many use scoring methods poorly matched to task outputs. We introduce I2R-Bench, a lifecycle-aligned benchmark spanning In-Vitro and Real-World scenarios...
  </details>

- **2026-12-14** — Yiyuan Yang, Guodong Long, Xiangpeng Yang et al. — [ActAlign: Action-Aware Representation Alignment for Generalizable Vision-Language-Action Models](http://arxiv.org/abs/2612.21677v1)
  <details><summary>📄 Abstract</summary>
  Inspired by the success of vision-language models (VLMs), vision-language-action models (VLAs) have been proposed to extend pretrained VLMs to embodied decision-making with action prediction heads by training on robot data. However, generalization remains a key challenge for VLAs, particularly under out-of-domain distribution shifts. Existing methods mainly exploit the inherited visual-language understanding ability of VLMs for object- or semantic-level generalization, but often struggle with ac...
  </details>

- **2026-12-14** — Dakai Wang, Shuanghao Bai, Lei Xing et al. — [CAPE-VLA: Correntropy-Based Progressive Robust Learning for Continuous-Action VLA Models](http://arxiv.org/abs/2612.21666v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models remain vulnerable to multi-source perturbations, including visual degradation, action disturbances, and environmental changes, which can impair closed-loop execution during deployment. Training with heterogeneous perturbations introduces two challenges: complex perturbations may interfere with nominal skill acquisition, while extreme residuals may dominate optimization under quadratic objectives. We propose CAPE-VLA, a training framework that jointly regulates...
  </details>

- **2026-12-14** — Peiguang Zhang, Heping Fang, Peng Yang — [PatchMend: Backbone-Preserving Representation Adaptation for PatchTST under Block Missingness](http://arxiv.org/abs/2612.21592v1)
  <details><summary>📄 Abstract</summary>
  Contiguous block missingness degrades the accuracy of pre-trained multivariate time series forecasters such as PatchTST. Existing approaches reconstruct missing histories, replace the forecaster with a missing-aware model, fine-tune its weights, or revise its output. However, fine-tuning can change complete-input predictions, requiring an additional model copy or prediction head when the original behavior must be retained. Standalone imputation introduces auxiliary model parameters to reconstruc...
  </details>

- **2026-12-14** — Kuai Yu, Shengwen Liang — [Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory](http://arxiv.org/abs/2612.21580v1)
  <details><summary>📄 Abstract</summary>
  Agent memory is a key component of modern agentic systems. Existing agent memory typically involves three parts: memory construction, retrieval, and answer generation. Among them, memory construction often relies on multiple LLM calls to organize memory histories, introducing substantial time and token overhead. While this design can leverage powerful serving models to maintain high-quality long-term memories, it becomes costly when deployed on-device. On edge devices, token computation directly...
  </details>

- **2026-12-14** — Junhong Zhang, Zhihui Lai, Richard Yi Da Xu — [LapTop: Reviving Laplacian Regularized Kernel Models for Large-Scale Graph Learning](http://arxiv.org/abs/2612.21379v1)
  <details><summary>📄 Abstract</summary>
  Graph-based semi-supervised learning (SSL) leverages the relational structure among samples to exploit both labeled and unlabeled data. Existing approaches differ in where the graph enters the learning problem. Among them, Laplacian Regularized Kernel Methods (LapKMs), which inject the graph as a regularizer on the predictor, are renowned for rigorous theory, yet have been overlooked for a long time due to the scalability bottleneck. This paper argues that the long-standing stagnation of LapKMs ...
  </details>

- **2026-12-14** — Harry Zhang, Hongyu Wang, Kyle Arron Sha et al. — [Contact-Aware Neural Reduced Dynamics for Robot Policy Learning](http://arxiv.org/abs/2612.21354v1)
  <details><summary>📄 Abstract</summary>
  Robot policies can exploit errors in how learned simulators predict contact. We present a contact-aware neural reduced dynamics (NRD) model that follows the structure of a numerical contact solver. One network predicts each body's free motion, a second identifies pairs in contact, and a third predicts a velocity correction for each active pair. We distill a source simulator into this reduced-state model, freeze it for parallel policy training on one GPU, and evaluate policies in the source simul...
  </details>

- **2026-12-14** — Haoran Zhu, Wen Yang, Chang Xu et al. — [Learning Robust Visual Grounding from Noisy Referring Expressions and Bounding Boxes](http://arxiv.org/abs/2612.21293v1)
  <details><summary>📄 Abstract</summary>
  Visual Grounding (VG) aims to localize objects referred to by natural-language expressions. In specialized domains such as autonomous driving and medical imaging, VG provides an efficient way to connect domain-specific descriptions to image regions, supporting expert interpretation and decision-making. However, limited domain knowledge in vision-language models (VLMs) and human annotators usually lead to inaccurate descriptions and bounding boxes (i.e., label noise) in VG training data. To syste...
  </details>

- **2026-12-13** — Jiyu Hu, Kiran Hombal, Shreesha G. Bhat et al. — [Fractal: Navigating the LABS Trade-off in Branchable Databases with CXL Shared Memory](http://arxiv.org/abs/2612.21227v1)
  <details><summary>📄 Abstract</summary>
  AI agents increasingly explore by creating many short-lived branches of a database. Such workloads demand scalability, low access latency, and low branching latency from a branchable database. We identify the LABS trade-off among these properties and show that existing branchable databases optimize two of them and heavily sacrifice the third. We observe that CXL shared memory enables a better point in the LABS space because data in CXL memory is shared by many hosts and yet is close to every one...
  </details>

- **2026-12-13** — Chenyu Wang, Zishen Wan, Andrew Cheng et al. — [Evaluating AI Agents on Open-Ended Computer Architecture Design](http://arxiv.org/abs/2612.21142v1)
  <details><summary>📄 Abstract</summary>
  Autonomous AI agents are transforming software engineering, but architecture design is harder for agents. A design has to beat strong existing designs in simulation, and finding such a design takes domain expertise. Can AI agents produce designs as strong as the best known designs? Answering this question requires a benchmark, and building such a benchmark faces three challenges: published designs appear in the training data of LLMs, agents exploit loopholes in the evaluation, and each task take...
  </details>

- **2026-12-13** — Guy Gedalya,  Eliahu, Sarit Kraus — [Quantum Implementations of Social-Norm Filters for Equality in Multiagent Bargaining](http://arxiv.org/abs/2612.21002v1)
  <details><summary>📄 Abstract</summary>
  Classical bargaining predicts that self-interested agents exploit proposal power, whereas human bargaining is often less unequal. We ask whether a protocol can impose norm-like pressure toward equality without changing agents' utilities, internal architectures, or classical bargaining actions.   We introduce an \emph{implementation filter}: after a protocol selects or accepts an allocation $a$, a fixed, nonstrategic unit implements it with public probability $p_ν(a)$; otherwise, the original con...
  </details>

- **2026-12-13** — Rui Shi, Xiaoqi An, Lin Zhao et al. — [SynHMR: Synergistic Joint-Mesh Modeling for LiDAR-based Human Mesh Reconstruction](http://arxiv.org/abs/2612.20893v1)
  <details><summary>📄 Abstract</summary>
  LiDAR-based Human Mesh Reconstruction (HMR) is crucial for understanding human activities in real-world environments. However, the inherent sparsity of LiDAR point clouds often causes severe loss of anatomical details, limiting reconstruction accuracy. Although recent methods have made promising progress, most still follow a decoupled pipeline that first estimates skeletal joints and then reconstructs the mesh, leading to error propagation under sparse observations. To address this issue and ful...
  </details>

- **2026-12-13** — Yaxin Xiao, Haoyang Li, Yulin Jin et al. — [EROW: Scrubbing-Resilient On-Device Watermarking for Classification and Language Models](http://arxiv.org/abs/2612.20735v1)
  <details><summary>📄 Abstract</summary>
  On-device machine learning models face growing risks of extraction and unauthorized redeployment, which puts the intellectual property of model owners at risk. Black-box watermarking addresses this problem by embedding ownership evidence which is verified by model queries. However, for many already-deployed models, owners retain only serialized inference-only artifacts without access to gradients or training information. This constraint creates the need for a post-deployment watermarking techniq...
  </details>

- **2026-12-13** — Zhuocheng Yu, Jiawei Zhang, Weihong Han et al. — [P$^3$GPT: A Dynamic Penetration Path Planning Framework for Cybersecurity Assessment Driven by LLMs](http://arxiv.org/abs/2612.20711v1)
  <details><summary>📄 Abstract</summary>
  With the growing scale and complexity of modern network systems, ensuring cybersecurity has become an increasingly formidable challenge. Penetration testing path planning is a core component of penetration testing, which is the most widely adopted approach for proactively identifying threats and assessing system security. However, traditional methods suffer from limited adaptability, poor interpretability, and weak generalization, restricting their practical applicability. We propose P$^3$GPT, w...
  </details>

- **2026-12-13** — Ron Berger, Dan R. Suissa, Yoonwoo Kim et al. — [Treating Reasoning as a Cost in Open-World Agentic Planning](http://arxiv.org/abs/2612.20708v1)
  <details><summary>📄 Abstract</summary>
  LLMs can flexibly control web and software agents, but invoking them at each decision incurs token, latency, and stochastic reasoning costs. We ask when LLM reasoning is useful in sequential decision-making and when its results should be retained to reduce future reasoning costs. We study structured open-world tasks in which a mostly correct symbolic model is available: a symbolic planner controls routine execution, while the LLM interprets deviations from the model's predictions. We compare sel...
  </details>

- **2026-12-13** — Ziyu Cheng, Chang Han, Mingyan Li et al. — [Keep Feeding: Accelerating AI Agents via Rolling-Horizon Action Speculation](http://arxiv.org/abs/2612.20946v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM)-based agents typically solve tasks through sequential decision processes, repeatedly observing context and reasoning about the next action. Speculative planning (SP) accelerates this process by drafting and executing multiple actions in parallel, but the SP and dynamic SP baselines remain round-based, starting the next iteration only after the current action batch has been verified. Although dynamic-horizon SP methods trade off short-horizon action starvation against l...
  </details>

- **2026-12-12** — Hannuo Zhang, Zhixiang Chi, Seyed Mehdi Ayyoubzadeh et al. — [PrefGUI: Evaluating Preference-Conditioned Selective Information Use in Mobile GUI Agents](http://arxiv.org/abs/2612.20095v1)
  <details><summary>📄 Abstract</summary>
  Mobile GUI agents now navigate confidently across apps, but a capability one level above navigation remains unmeasured: once at the right screens, do they use the information there in a way that reflects the user's preferences? We call this preference-conditioned selective information use: inferring preferences from indirect on-device signals and acting only on the information they make relevant. We introduce PrefGUI-Bench, an offline benchmark that isolates it. Each task pairs user logs that ca...
  </details>

- **2026-12-12** — Xin Li — [Xatu: Robust One-Turn Search and Two-Scale Adaptation for Best-of-Three Pokémon VGC](http://arxiv.org/abs/2612.20094v1)
  <details><summary>📄 Abstract</summary>
  Many competitive settings pit the same two players against each other repeatedly, both within a short match series and across rematches on an online ladder. We study how far a lightweight agent can go in Pokémon VGC, a simultaneous-move, stochastic, imperfect-information doubles game played in best-of-three (Bo3) sets, where existing strong agents train for hundreds of GPU-hours and treat every game independently. Our agent, Xatu, pairs a small policy cloned from human Bo3 games (1.4 GPU-hours o...
  </details>

- **2026-12-12** — Harrison Simpson, Kshitiz Aryal, Maanak Gupta — [GHOST: Botnets as a Swarm Execution Platform for an Adversarial Multi-Agent Orchestrator](http://arxiv.org/abs/2612.20060v1)
  <details><summary>📄 Abstract</summary>
  Motivated by a lack of empirical telemetry on agentic orchestration of distributed attacks, we introduce the Generative Hierarchical Orchestration of Swarm Topologies (GHOST) framework to evaluate the risks of a hierarchical multi-agent system (HMAS) orchestrating a stateless, distributed, and ephemeral botnet as a swarm execution platform. We conduct an extensive evaluation comprising 100 runs across five adversarial scenarios using GPT-5.4 series models to identify the capabilities and limitat...
  </details>

- **2026-12-12** — Luciano Loris Viteritti, Alessandro Sinibaldi, Riccardo Rende — [Neural-Network Backflow Resonating Valence Bond States for Frustrated Quantum Spin Systems](http://arxiv.org/abs/2612.20042v1)
  <details><summary>📄 Abstract</summary>
  We introduce a new class of neural-network quantum states (NQS) that generalizes resonating valence bond (RVB) states, standard descriptions of quantum spin liquids, through a learned backflow transformation of the pairing matrix. The resulting ansatz reaches the exact ground state of two models on which traditional NQS, which map each spin configuration directly to its amplitude, typically fail, namely the Kitaev honeycomb model, which hosts a quantum spin liquid, and the rotated cluster model,...
  </details>

- **2026-12-12** — Zhiyu Wang, Wang Liu, Puhong Duan et al. — [Associate, Match, and Propagate: Full-Spectrum Guidance for Training-free Zero-Shot Hyperspectral Classification](http://arxiv.org/abs/2612.19830v1)
  <details><summary>📄 Abstract</summary>
  Zero-shot hyperspectral image classification aims to recognize land-cover categories without labeled training examples. Vision--language models (VLMs) provide transferable semantic knowledge, but their predictions on RGB proxies do not directly exploit the full spectral measurements. We present Associate, Match, and Propagate (AMP), a training-free framework that incorporates full-spectrum information into frozen VLM inference. Associate constructs class-agnostic spectral prototypes and models p...
  </details>

- **2026-12-10** — Mengchen Zhao, Shuoran Jiang, Yang Yang et al. — [CMed-Eval: A Systematic Chinese Medical Benchmark for Evaluating Large Language Models](http://arxiv.org/abs/2612.16947v1)
  <details><summary>📄 Abstract</summary>
  Comprehensively evaluating the diverse medical capabilities of large language models (LLMs) remains challenging, particularly in Chinese-language contexts. This study aims to develop a comprehensive Chinese medical benchmark that jointly evaluates medical knowledge acquisition, knowledge application, and ethical decision-making. We developed CMed-Eval, comprising 19 sub-datasets organized into three progressively challenging task families: explicit knowledge mining, implicit knowledge exploitati...
  </details>

- **2026-12-10** — Niki van Stein — [Opening the Black-Box Operator: Mechanistic Interpretability for LLM-Driven Algorithm Design](http://arxiv.org/abs/2612.16837v1)
  <details><summary>📄 Abstract</summary>
  Large language models made it possible to design metaheuristics automatically. These automated algorithm design methods use these language models as a black-box variation operator. Unlike classical evolutionary operators, we do not know what information it uses or how to control it. In this work, we open this operator with mechanistic interpretability, reading and editing the model's activations while it generates optimization heuristics. We investigate what it knows, what it listens to and how ...
  </details>

- **2026-12-10** — Nan Li, Bo Kang, Tijl De Bie — [Current Data and Evaluation Practice Fail to Show Whether Content-Based Detection of LLM-Era Bots Works](http://arxiv.org/abs/2612.16595v1)
  <details><summary>📄 Abstract</summary>
  LLM-generated content is increasingly common on social media, rising concern over large-scale manipulation through advanced bots. AI-detectors are remarkably effective at detecting LLM-generated texts, and thus hold promise for detecting such social media bots. However, the length of social media posts is often well below the threshold above which AI-detectors are reliable. For this reason, social media bot detectors also exploit other modalities, such as network connectivity, profile informatio...
  </details>

- **2026-12-10** — Felix Arnold, Giulio Girelli, Ryan Amaudruz et al. — [OptiLean: Trusted and Scalable Agentic Hardware Optimization under Formal Specifications](http://arxiv.org/abs/2612.16515v1)
  <details><summary>📄 Abstract</summary>
  LLM agents can optimize digital hardware rapidly, but their designs may exploit gaps in validation and violate specifications. We present OptiLean, an optimization loop with a trusted verification gate. An agent proposes an implementation and a Lean proof, the gate translates the design to Lean, checks the proof against a fixed specification, and admits only verified candidates. To scale verification, we extend a Python-based RTL language with functional combinators for structured proofs and int...
  </details>

- **2026-12-10** — Hongren Wang, Tianjun Wei, Yingpeng Du et al. — [Fill in the Blanks: Efficient Cloze-Based User Profiling for Personalized Recommendation](http://arxiv.org/abs/2612.16498v1)
  <details><summary>📄 Abstract</summary>
  Utilizing LLMs to profile users has emerged as a promising paradigm for accurate recommendations. However, most existing methods rely on free-form profiling, which incurs massive computational cost and latency in both the training and inference phases. Specifically, exploring user profiles with reinforcement learning (RL) increases computational overhead across repeated rollouts, while the token-level autoregression of LLMs over millions of users further compounds these costs. Notably, we observ...
  </details>

- **2026-12-10** — Anastasiia Rozhyna, Gábor Márk Somfai, Henning Müller et al. — [Label-Efficient Few-Shot Adaptation of Foundation Models](http://arxiv.org/abs/2612.16493v1)
  <details><summary>📄 Abstract</summary>
  Few-shot adaptation of pretrained vision encoders for optical coherence tomography (OCT) classification remains under-researched, particularly when only a few labeled scans are available per disease class. Retinal foundation models provide reusable ophthalmic representations, yet it remains unclear whether low-label OCT classification is better addressed by updating model parameters or by exploiting the geometry of frozen feature spaces. In this work, we evaluate frozen representations of three ...
  </details>

- **2026-12-10** — Fabio Zheng, Hang Li, Guido Zuccon et al. — [What Gets Lost in a Handoff? Query Awareness and Information Reuse Across Questions](http://arxiv.org/abs/2612.16320v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model agents increasingly collaborate on complex tasks by passing information through handoffs. To manage strict context limits, agents typically condense accumulated evidence into summaries before passing them downstream. However, this creates a fundamental tension: tailoring a summary to optimise for an immediate task may inadvertently discard broader context required for future, unanticipated tasks. We empirically investigate this reuse penalty by comparing query-aware and gene...
  </details>

- **2026-12-10** — Xingqiu He, Feng Wang, Chaoqun You et al. — [Integrated Space-Ground Computing Networks: Capacity Limits and Throughput-Optimal Scheduling](http://arxiv.org/abs/2612.15992v1)
  <details><summary>📄 Abstract</summary>
  Integrated space-ground computing networks (ISGCNs) are becoming a key infrastructure for the emerging AI era by providing seamless global computing services. To fully exploit their capability, it is essential to identify the bottleneck resources that limit the capacity of ISGCNs and understand how to approach these fundamental limits. In this paper, we develop a comprehensive model and formally define the capacity region of ISGCNs through a queue stability framework. By constructing a periodic ...
  </details>

- **2026-12-10** — Deheng Zhang, Letian Shi, Sayan Deb Sarkar et al. — [Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding](http://arxiv.org/abs/2612.17323v1)
  <details><summary>📄 Abstract</summary>
  Video spatial reasoning requires models to integrate visual information across frames to understand spatial relationships. Models trained with final-answer-only supervision can exploit biases in the training distribution without learning to identify the visual evidence that supports their predictions. This motivates explicit supervision of both what spatial evidence a model should extract and how it should reason from that evidence. We present Thinking with Spatial Evidence, a framework for lear...
  </details>

- **2026-12-10** — Huiguo He, Ruixiang Ji, Jiantao Zhang et al. — [RealHDR: AIGC-Synthesized Realistic Degradations and Radical-Aware DiTs for Color Historical Document Restoration](http://arxiv.org/abs/2612.17201v1)
  <details><summary>📄 Abstract</summary>
  Color historical document restoration aims to recover legible content while preserving the original appearance of aged manuscripts. Progress faces two obstacles. On the data side, paired clean and degraded images do not exist, and rule-based synthesis cannot reproduce the diverse color degradations of real documents. On the model side, existing methods fail to exploit the radical-level structure of complex Chinese characters, so their restorations often lack fidelity. To this end, we present Rea...
  </details>

- **2026-12-10** — Cristian Rodriguez Albagli, Brianna Mitchell, Mugdha Daftardar et al. — [Membrane Intelligence \| Heart QC and DIWER: Architecture Level Hallucination Control Through Deterministic Governance, Evidence Reasoning, and Auditable Large Language Models](http://arxiv.org/abs/2612.17197v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models remain vulnerable to context bottlenecks, hallucinations, black-box reasoning, and non-reproducible safety guarantees, limiting their reliability in regulated settings and high-stakes environments. We propose a novel architecture known as Membrane Intelligence. This paper presents Heart QC, the multi-stage quality control mechanism embedded within membrane intelligence, an architecture designed to govern candidate knowledge as admitted, deferred, rejected, abstained from, o...
  </details>

- **2026-12-10** — Ralph Elsaghbini, Omran Berjawi, Walid Fahs et al. — [An Autonomous AI Agent for Validating External Attack-Surface Exploitability](http://arxiv.org/abs/2612.17044v1)
  <details><summary>📄 Abstract</summary>
  Knowing which of an organisations exposed services an unauthenticated attacker could actually turn into a foothold is a defensive question that vulnerability scanners answer poorly: a version within a CVEs range is often not exploitable on the build in front of it. We present an autonomous, retrieval-grounded service that validates external exploitability directly. Given a single authorized target address, a fixed seven-stage pipeline drives the target from scan to a verified foothold with no hu...
  </details>


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 59 papers

- **2026-12-14** — Daniel C. Friedman, Eamon Duede — [Interpretability (Propositional and Mechanistic) Needs Behavior](http://arxiv.org/abs/2612.22864v1)
  <details><summary>📄 Abstract</summary>
  As LLMs become more capable, researchers have turned to ``under-the-hood'' methods, using mechanistic interpretability techniques to test whether LLMs learn and maintain internal representations that function as beliefs, desires, or intentions. We argue that, as currently practiced, attitude attributions drawn from these methods rest on insevere tests. By probing LLM representations in isolation, they remain insensitive to the ecological contexts in which such states are actually deployed, and s...
  </details>

- **2026-12-14** — Md Imbesat Hassan Rizvi, Subhabrata Dutta, Xiaodan Zhu et al. — [PreferTripPlan: Benchmarking Preference-Aware Planning with LLMs](http://arxiv.org/abs/2612.22794v1)
  <details><summary>📄 Abstract</summary>
  Personal preferences shape real-world decisions through rich structures, including composition, priority, trade-offs, contextual scope, optimization, and temporal ordering. Automated planners acting on users' behalf must honour these structures as stated in natural language, yet they have historically been studied in isolation within formal frameworks, while existing benchmarks typically encode preferences as personas or attribute-value constraints, assessed as a whole. To study these structures...
  </details>

- **2026-12-14** — Lea Zancani, Astrid Sabourin, Bertrand Luvison — [HOIster: Subject-conditioned Transferable Embedding Reasoning for Open-Vocabulary HOI Detection](http://arxiv.org/abs/2612.22541v1)
  <details><summary>📄 Abstract</summary>
  Open-vocabulary Human-Object Interaction (OV-HOI) detection localises people and interaction targets while recognising interactions beyond those seen during training. Existing approaches are typically evaluated within one dataset and model complete verb-object couples as atomic classes, limiting compositional and cross-dataset generalisation. To address these limitations, we introduce HOIster, Subject-conditioned Transferable Embedding Reasoning for Open-Vocabulary HOI Detection, a modular perso...
  </details>

- **2026-12-14** — Hughes Perreault, Guillaume Houle, Mohamed Gaha et al. — [CLASP: Lightly Annotated Support Collages for Insulator Segmentation](http://arxiv.org/abs/2612.22481v1)
  <details><summary>📄 Abstract</summary>
  Power utility inspection campaigns generate large volumes of imagery, placing a substantial workload on experts responsible for defect assessment and maintenance prioritization. This motivates AI-assisted inspection methods that can support defect recognition while reducing the need for costly task-specific annotations. This paper introduces CLASP (Collage-based Lightly Annotated Support Prompting), a sparse-support segmentation approach that arranges a few annotated support images and an unlabe...
  </details>

- **2026-12-14** — Haji Gul, Piotr Koniusz — [QuERA: LLM-Augmented Selective Noise Detection for Cost-Aware Knowledge Graph Quality Assurance](http://arxiv.org/abs/2612.22469v1)
  <details><summary>📄 Abstract</summary>
  Knowledge graphs (KGs) support many applications, such as question answering, recommendation systems, and retrieval-augmented generation. However, they often contain semantic noise, which refers to incorrect but seemingly reasonable facts (triples). Detecting these errors at scale is difficult because manual verification requires significant time. Although tri-embedding ensembles such as TREND (Tri-embedding Noise Detection) improve automated detection, they have various limitations: (i) they re...
  </details>

- **2026-12-14** — Haji Gul, Piotr Koniusz — [CASCADE: Calibration-Aligned, Structure-Aware, Self-Consistent Refinement of Noisy Knowledge Graphs](http://arxiv.org/abs/2612.22468v1)
  <details><summary>📄 Abstract</summary>
  Knowledge graphs (KGs) are contaminated by erroneous triples that degrade downstream tasks such as Knowledge Graph Completion (KGC). Existing LLM-based cleaners rely on a single greedy judgment, accept uncalibrated answers, and refine triples using semantic similarity alone, neglecting uncertainty and graph structure. We propose CASCADE (Calibration-Aligned, Structure-Aware, Self-Consistent Adaptive Detection and rEfinement), a neuro-symbolic framework that (1) aggregates K stochastic self-consi...
  </details>

- **2026-12-14** — Tsubasa Takahashi, Shumpei Shiina, Haruka Takahashi et al. — [BOLT-KV: Rethinking KV Movement in Confidential LLM Serving](http://arxiv.org/abs/2612.22447v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) serving moves key-value (KV) caches between GPU and CPU memory to support long contexts and concurrent requests. While one request's cache moves in the background, other requests rely on small CPU--GPU transfers to continue decoding. Confidential computing (CC) protects data during execution and CPU--GPU communication, but can reduce transfer concurrency. On an H100 GPU with CC enabled, background KV movement reduces vLLM decoding throughput by roughly 30% relative to ...
  </details>

- **2026-12-14** — Guohao Zhang, Yongshuo Chen, Ji Pei et al. — [StructReveal-Bench: Evaluating Evidence-Aware Claim Adjudication with Selective Visualization in Data Agents](http://arxiv.org/abs/2612.22335v1)
  <details><summary>📄 Abstract</summary>
  In raw-table analysis, correct computation can still lead to an unsupported claim when aggregate summaries obscure decisive structure. Existing benchmarks emphasize end-to-end execution or reasoning over provided charts, but rarely test whether agents can recognize insufficient evidence and acquire the structural evidence needed to justify a claim. We introduce StructReveal-Bench, a 300-instance benchmark of statistically deceptive raw-table tasks for evaluating evidence-aware claim adjudication...
  </details>

- **2026-12-14** — Zheng Gao, Xiaoyu Li, Feng Xu et al. — [Watermarking Post-Trained Language Models on the Entropy Frontier](http://arxiv.org/abs/2612.22262v1)
  <details><summary>📄 Abstract</summary>
  Distortion-free watermarks such as SynthID-Text certify LLM provenance without altering output distributions, yet their power is bounded by next-token entropy---severely compressed by preference and reasoning post-training. Existing fixes force costly trade-offs: temperature scaling erodes reasoning, green-list bias breaks distortion-freeness and falters on sharp logits, and reward-model search slows serving by $7\times$--$11\times$. We show most post-training watermark loss is an avoidable arti...
  </details>

- **2026-12-14** — Vanessa Frohn, Florian Hölken, André Pomp — [Preserving Data Sovereignty in Federated Chatbot Architectures Using Solid](http://arxiv.org/abs/2612.22184v1)
  <details><summary>📄 Abstract</summary>
  Conversational agents based on LLMs are increasingly used as interfaces to organizational knowledge. In many deployments, however, such architectures rely on centralized data repositories, creating a tension between technical convenience and data sovereignty, particularly in federated organizational settings, where knowledge is inherently distributed across organizational units and governed by fine-grained access rights.   This paper presents a decentralized chatbot architecture based on Solid t...
  </details>

- **2026-12-14** — Xinhua Xiao — [Who Guards the Guard? Measuring and Enforcing Execution Integrity of AI Coding-Agent Security Controls](http://arxiv.org/abs/2612.22175v1)
  <details><summary>📄 Abstract</summary>
  A guard can deny a coding agent's tool call after making an unauthorized change. The host can honor the denial while the change persists.   The Agent Enforcement Integrity Framework (AEIF) evaluates guard effects, host mediation, and tool effects per invocation. An evaluator's manifest specifies the guard's authority. A coverage profile limits what the evidence supports. Our Linux oracle, aeif_tracer, observes unmodified guards independently of the wrapper and reports INCONCLUSIVE when computed ...
  </details>

- **2026-12-14** — Sahar Admoni, Assaf Hallak, Ofra Amir et al. — [Language Models Reject Claims Made in Their Own Explanations](http://arxiv.org/abs/2612.22117v1)
  <details><summary>📄 Abstract</summary>
  Large language models are often asked to explain their answers, yet it remains unclear whether they stand behind the claims made in those explanations. We investigate this question in chain-of-thought and post-hoc explanations by extracting commitments, claims asserted as true that stand on their own, and asking the generating model to judge them in isolation. Across five instruction-tuned models and three benchmarks, we find that models reject 10.8% of their commitments, with 46.6% of explanati...
  </details>

- **2026-12-14** — Xiaotang Shang, Hongbo Wang, Yuanhao Li et al. — [Rescuing Zero-Gradient Groups in Agent Reinforcement Learning through Execution-Certified Hindsight Relabeling](http://arxiv.org/abs/2612.22000v1)
  <details><summary>📄 Abstract</summary>
  In reinforcement learning for software-engineering agents, much of the cost produces no learning signal. Each repository-level rollout takes minutes of sandboxed execution, 60% to 80% fail under binary rewards, and under group-relative policy optimization a task whose rollouts all fail yields zero gradient. We present RESCUE, short for Recycling Execution-Screened Certified Unsuccessful Episodes, which recycles a failed rollout into positive training data only when execution shows its patch achi...
  </details>

- **2026-12-14** — Jeffrey Kelling, René Widera, Julian Lenz et al. — [Slurmtainer: Safer Agentic Supercomputer Use in Userland](http://arxiv.org/abs/2612.21776v1)
  <details><summary>📄 Abstract</summary>
  Autonomous agents driven by large language models increasingly do research-adjacent tasks, and work best where a machine can check their work. Supercomputing is the next frontier: setting up a software stack, tuning a simulation or applying a published method are tasks that researchers defer because they cost time, not because they are hard. Letting an agent do them, however, means handing it an account on a shared machine. Today's harnesses run arbitrary code and cannot prevent damage or exfilt...
  </details>

- **2026-12-14** — Zerui Wang, Qinghao Hu, Hanjing Wang et al. — [Eidolon: Accelerating OS Agent Serving with Speculative Action Execution](http://arxiv.org/abs/2612.21689v1)
  <details><summary>📄 Abstract</summary>
  OS agents, also known as computer-use agents, drive desktop applications through a sequential loop that waits for desktop execution at each step. Existing optimizations accelerate model inference or interleave concurrent tasks, improving throughput without reducing desktop execution time. Our key insight is that although thinking tokens dominate policy generation, the next GUI action can often be determined by the current screenshot and history before thinking completes.   Based on this insight,...
  </details>

- **2026-12-14** — Enzhao Li, Xing Wang, Yan Kou et al. — [RTP: Recall Then Prune for the Recall-Interference Paradox in High-Resolution MLLMs](http://arxiv.org/abs/2612.21645v1)
  <details><summary>📄 Abstract</summary>
  Fine-grained reasoning in high-resolution images requires multimodal large language models (MLLMs) to locate small, question-relevant regions without overwhelming the final decoder. When a single relevance threshold controls both region discovery and crop selection, recovering more evidence also admits additional visual content. Threshold sweeps and fixed-evidence experiments reveal a recall-interference trade-off: restrictive selection can miss relevant regions, whereas permissive selection can...
  </details>

- **2026-12-14** — Zikai Wang, Jaden Fiotto-Kaufman, Adam Belfki et al. — [White-Box Model Serving at Scale](http://arxiv.org/abs/2612.21589v1)
  <details><summary>📄 Abstract</summary>
  Language models are powerful yet opaque. White-box methods for interpretability, safety monitoring, and activation steering open this black box by inspecting and modifying internal activations during inference. These methods need to scale to frontier models with hundreds of billions of parameters. However, production serving engines such as vLLM and SGLang struggle to support such white-box methods because they assume that no client observes or alters the forward pass. White-box interventions in...
  </details>

- **2026-12-14** — Ryoto Miyamoto, Itsunori Watanabe — [How Many Human Approvals Can an LLM Guardrail Save? A Case Study on Production Agent Logs](http://arxiv.org/abs/2612.21585v1)
  <details><summary>📄 Abstract</summary>
  Agent platforms hold tool calls for human approval, and LLM guardrails could cut this load by letting low-risk calls run unreviewed. We measure how many approvals such guardrails save on 1,540 approval requests that humans decided on a production agent platform. We show these requests to commercial and open LLMs of several families and sizes, prompted to judge the risk of each request. We assume that requests a guardrail lets through would run without approval, and count a false negative when th...
  </details>

- **2026-12-14** — Igjae Kim, Kwanghoon Choi, Hongjin Kim et al. — [Mooring: Scaling AI Agent Sandboxing with Memory Tiering and Pooling over CXL](http://arxiv.org/abs/2612.21578v1)
  <details><summary>📄 Abstract</summary>
  AI agents execute commands in sandboxes, typically microVMs, which wait for the LLM or a user for most of their lifetime while holding all of their memory. Memory therefore limits how many sandboxes a node can host, and short bursts of commands still exceed its cores. Snapshots and compression reclaim this memory, but the restore before the next command often takes longer than the command itself. Adding CXL memory to each node avoids the restore, but the idle pages of waiting sandboxes remain in...
  </details>

- **2026-12-14** — Yanlin Li, Tianjie Ju, Kaixin Li et al. — [From Tasks to Projects: Long-Horizon Software Engineering Agents](http://arxiv.org/abs/2612.21569v1)
  <details><summary>📄 Abstract</summary>
  Software engineering agents can now navigate repositories, run tests, and resolve many real GitHub issues. Most evaluations, however, score each issue in isolation and discard the agent's patch afterward, whereas real projects accumulate: today's changes constrain tomorrow's work. This work examines what changes when an agent must keep working on software it has already produced. We compare evaluation protocols on two axes: who produces the state that the next request starts from, and whether be...
  </details>

- **2026-12-14** — Aeshah Alsughayyir, Amil Khanzada, Ahmad Showail — [Safe Crowd Redistribution Decisions from IoT People Counts with Integrity Monitoring and Guarded LLM Agents](http://arxiv.org/abs/2612.21325v1)
  <details><summary>📄 Abstract</summary>
  At busy religious and heritage sites, crowd operators see people counts from Internet of Things (IoT) sensors, but safety depends on how densely people are packed inside a site. We present Count-to-Decision (C2D), which turns these counts into safety-aware advice on moving visitors between sites. C2D estimates each site's occupancy, checks each sensor's reliability, forecasts the next few hours, and plans moves that aim to keep each site under its safe density limit. Language-model assistants re...
  </details>

- **2026-12-14** — Mohammed Kamran Syed, Anudeep Rentala, Somesh Rahul et al. — [QuorumGuard: Architecture, Verification, and Governance for Asynchronous Multi-Agent Consensus in Autonomous Systems](http://arxiv.org/abs/2612.21296v1)
  <details><summary>📄 Abstract</summary>
  Autonomous network and distributed systems increasingly orchestrate multi-stage Large Language Model (LLM) agent committees for incident diagnosis, telemetry auditing, and code verification. Waiting for synchronous $N$-of-$N$ barriers inflates P95 latency, whereas classical $k$-of-$N$ fast quorums fail because agent completion time $T_i$ and correctness $1 - \varepsilon_i$ covary positively ($\mathrm{Cov}(T_i, 1 - \varepsilon_i) > 0$): zero-CoT guesses and shared echoes arrive first, while verif...
  </details>

- **2026-12-14** — Marek Lechowicz, Jacek Mańdziuk — [FakeFlickr: A Paired Benchmark for AI-Generated Image Detection with Recursive Generative Inpainting](http://arxiv.org/abs/2612.22133v1)
  <details><summary>📄 Abstract</summary>
  As generative AI models produce increasingly realistic imagery, detecting synthetic content has become a critical research objective. However, existing benchmarks often introduce semantic biases or miss modern, high-resolution multi-stage manipulation pipelines. We introduce FakeFlickr, a benchmark of 349,613 fully generated or locally edited images paired with 31,783 real photographs from Flickr30k. Every synthetic image shares the captions of its real counterpart, enabling controlled analyses ...
  </details>

- **2026-12-14** — Saqib Hussain Bangash, Tila Muhammad, Muhammad Haris Imran et al. — [Beyond Concatenation: Cross-Modal Attention with Gated Fusion and Transformer Encoders for Urdu Multimodal Hate Speech Detection](http://arxiv.org/abs/2612.21877v1)
  <details><summary>📄 Abstract</summary>
  Hate speech in low resource languages often hides inside memes, where a short text and an image only turn abusive together. Saddozai et al. built a detector for Urdu tweets on MMHS11K using BiLSTMs for the tweet and image text and EfficientNetB1 for the image, joined by concatenation, and reported 81.5% accuracy for Urdu and 75.3% for English. We study that system along three lines. First, we replace concatenation with cross-modal attention and gated fusion, which weights the three sources for e...
  </details>

- **2026-12-14** — Bihe Zhao, Xun Wang, Franziska Boenisch et al. — [Provenance Tracing for World Models: Was This Agent Trained in My World Model?](http://arxiv.org/abs/2612.22953v1)
  <details><summary>📄 Abstract</summary>
  World models have become foundational environments for agent training, as training in imagination is more efficient than collecting expensive real-world interactions. However, no existing mechanism can verify whether a deployed agent originated from a specific world model. We propose DreamPrint, the first method to trace agents to the world model they were trained in. We watermark the world model by planting key-dependent signals into the policies of agents trained inside it. The watermark can l...
  </details>

- **2026-12-14** — Sumit Wadhwa, Victor Caetano, Ehsan Davani et al. — [Hierarchical LLM-as-a-Judge for Enterprise Model Governance: Risk-Aware ML Release Decisions through Context Engineering](http://arxiv.org/abs/2612.22542v1)
  <details><summary>📄 Abstract</summary>
  Enterprise machine learning (ML) governance requires interpreting thousands of monitoring signals to assess release readiness. Although metric generation is increasingly automated, evidence interpretation, diagnosis, and release decisions remain largely dependent on human expertise. We present a hierarchical LLM-as-a-Judge framework for risk-aware ML release governance, representing, to our knowledge, one of the first reported industrial deployments of this approach across a portfolio of predict...
  </details>

- **2026-12-14** — Haeran Cho, Housen Li — [Tail-robust change point detection and estimation in high-dimensional regression](http://arxiv.org/abs/2612.22385v1)
  <details><summary>📄 Abstract</summary>
  We study change point detection and estimation in high-dimensional linear models under weak assumptions that the design has $2 + 2ε$ moments and noise $1 + ε$ moments for some $ε\in (0, 1]$. This weak moment assumption is particularly relevant to modern data analysis where the increase in dimension amplifies the probability of extreme observations. Moreover, designs formed through complex transformations of the original variables are unlikely to satisfy sub-exponential tail conditions commonly m...
  </details>

- **2026-12-13** — Yuankun Xie, Xiaoxuan Guo, Shaole Li et al. — [ReplayBench: Can Audio Large Language Models Detect Speech Deepfakes and Replay Attacks?](http://arxiv.org/abs/2612.20888v1)
  <details><summary>📄 Abstract</summary>
  Audio large language models (ALLMs) enable real-time, full-duplex dialogue. Before acting on sensitive requests, voice assistants must verify the speaker's identity without interrupting the conversation. Can ALLMs support this check by detecting spoofed speech directly? Prior studies have evaluated ALLMs on audio deepfake detection (ADD), but few have examined replay attack detection (RAD). Both human and synthetic speech can be replayed. A model can flag a replayed deepfake based on synthesis c...
  </details>

- **2026-12-13** — Yusheng Zheng, Wenhui Zhang, Cong Wang — [Decide on a Copy, Act on Behalf: What a Process Sandbox, Can and Cannot Guarantee for Self-Evolving Agents](http://arxiv.org/abs/2612.20339v1)
  <details><summary>📄 Abstract</summary>
  An agent can write and run code over private data, saves successful scripts as skills, and call a hosted services using a secret key. A single poisoned input can turn this workflow against its owner: generated code may upload private data under an attacker's key, persist a malicious skill, or race the sandbox charged with containing it. Containment must hold even when the model is steered. We present SBX, an unprivileged Linux process sandbox for self-evolving agents. SBX combines Landlock, secc...
  </details>

- **2026-12-13** — Hoang Bao Nguyen — [A Sequence Modelling Approach for Efficient Uncertainty Quantification for Large Language Models](http://arxiv.org/abs/2612.21091v1)
  <details><summary>📄 Abstract</summary>
  Measuring the certainty of a large language model within practical deployment constraints remains an unsolved problem. LLMs are trusted in critical environments, such as question answering or agentic workflows in healthcare, education, law, and business, however lack a way to accurately measure how confident a model is in its answer, resulting in model answers that lack transparency into their faithfulness when we need to know when responses are to be trusted or not. In this work, we propose a t...
  </details>

- **2026-12-13** — Van Le — [QVăn-30B: A Unified Bidirectional Vietnamese Speech, Historical Woodblock Vision, and Chu Nôm Cultural Heritage Model](http://arxiv.org/abs/2612.20962v1)
  <details><summary>📄 Abstract</summary>
  Preserving Vietnam's millennium-old Chu Nom (Han-Nom) documentary heritage requires simultaneous mastery of rare CJK Extension A-F ideographs, degraded vertical woodblock scans, bidirectional Chu Nom <-> Quoc ngu philology, and tonal Vietnamese speech. We introduce QVan-30B (vantbhp/QVan-30B, ~29B parameters), a single-repository multimodal open-weight model uniting a Stage-1 LoRA-merged PhoWhisper-large speech encoder, a SwiGLUAudioProjector (1280->5120), an expanded 260,096-token Qwen3.8-27B b...
  </details>

- **2026-12-13** — Yongjie Zheng, Hao Liu, Sicong Liu et al. — [The Evolution of Multisource Remote Sensing Change Analysis: From Change Detection to Change Understanding](http://arxiv.org/abs/2612.20919v1)
  <details><summary>📄 Abstract</summary>
  Monitoring the Earth's surface increasingly relies on multisource remote sensing, because no single sensor provides both all-weather coverage and sufficiently detailed measurements. However, multisource observations are not directly comparable: differences in sensing mechanism, spatial resolution, registration accuracy, and acquisition time produce false changes that obscure real ones. Many applications also require information beyond binary change maps, including the type of change, its tempora...
  </details>

- **2026-12-13** — Lanzheng Liu, Zhihao Zhang, Feng Wang et al. — [Shale: Co-Virtualizing Memory and Layered Storage for Forkable MicroVM Agent Sandboxes](http://arxiv.org/abs/2612.20824v1)
  <details><summary>📄 Abstract</summary>
  AI agents increasingly run untrusted code in forkable microVM sandboxes that require fast forking, high host density, and reusable snapshots. Existing microVM stacks provide fast copy-on-write forking for guest memory, but fail to offer the same sharing, write efficiency, and snapshot reuse across forks for writable, layered root filesystems behind isolated guest kernels. We present Shale, a virtualization architecture that co-virtualizes microVM memory and layered storage without modifying gues...
  </details>

- **2026-12-13** — Yihui Zhang, Xiang Feng, Chi Zhang et al. — [CrossExam: A Checklist-Based Benchmark for Diagnosing Perceptual Hallucinations in Multimodal LLMs](http://arxiv.org/abs/2612.20789v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) are commonly evaluated on visual reasoning problems by the accuracy of their final answers. However, a model can reach the correct answer after misreading a visual fact the problem depends on, leaving the error undetected. We introduce CrossExam, a benchmark that evaluates visual understanding at the level of the atomic visual premise, a single fact that must be read from the image to solve a problem. CrossExam contains 2,709 human-verified problems spann...
  </details>

- **2026-12-13** — Qi Lu, Shiyan Tong, Shujie Li et al. — [Do Linear Layers Really Remember? Disentangling Recurrent Memory from Softmax Free-Riding in Hybrid LLMs](http://arxiv.org/abs/2612.20573v1)
  <details><summary>📄 Abstract</summary>
  Hybrid language models interleave recurrent linear layers with few softmax layers, cutting key-value (KV) cache memory by three quarters to preserve long-context accuracy. Yet existing standard evaluations leave one question untested: whether linear layers support standalone prefix retrieval or rely on retained softmax caches. Evaluating causal prefix isolation across eight distilled 75%-hybrid Qwen3-4B models and pretrained Qwen3.5-4B and Granite-4.0-H-Micro shows every model drops to zero stan...
  </details>

- **2026-12-13** — Zhenyuan Zhou, Ao Zhou, Tong Qiao et al. — [Continuous Formal Verification of Control Planes in Reinforcement Learning Systems](http://arxiv.org/abs/2612.20562v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) systems coordinate training, inference, and environment workers through a control plane, while the data plane executes backend operations such as computation and communication. However, mainstream RL systems couple control-plane logic tightly with the data plane, so rapid feature additions and coding agent edits easily introduce bugs that are difficult to verify. In this paper, we present a framework for building verifiable control planes in evolving RL systems. From ...
  </details>

- **2026-12-13** — Yifan Xiong, Hongyuan Liang, Zhenpeng Chen et al. — [$α$-Smith: Workflow-Level Fuzzing for Agent Frameworks](http://arxiv.org/abs/2612.20320v1)
  <details><summary>📄 Abstract</summary>
  Agent applications are built on top of agent frameworks, which provide reusable APIs as building blocks. Developers typically design an agent workflow, a high-level blueprint of the application logic, and implement it as an executable agent application by composing framework APIs. Bugs in agent frameworks can thus severely compromise the reliability of agent applications. However, existing fuzzers for agent frameworks primarily target individual APIs in isolation, much like unit testing, and thu...
  </details>

- **2026-12-13** — Joe Toplyn, Ori Amir — [Can we make AI laugh? Comparing funniness ratings given by humans and machines](http://arxiv.org/abs/2612.21158v1)
  <details><summary>📄 Abstract</summary>
  A conversational AI system is perceived as more humanlike when it exhibits a sense of humour. To achieve this, the system must not only generate humorous utterances but also recognise them and assess how funny a typical human would find them, enabling appropriate reactions to them. While prior work has advanced binary humour detection, little progress has been made in developing robust automated systems to measure the degree of funniness. To address this research gap, this paper compares methods...
  </details>

- **2026-12-12** — Kaixin Zhang, Songyang Xu, Jiejun Sheng et al. — [In-Place Weight-Space Surgery for Learned Cardinality Estimators Under Long-Tail Errors and Data Drift](http://arxiv.org/abs/2612.19953v1)
  <details><summary>📄 Abstract</summary>
  Deployed learned cardinality estimators suffer from severe static long-tail Q-errors and distribution shift under data updates. Gradient-based continual learning perturbs shared representations and triggers costly join-order regressions, whereas full retraining is slow and language-model editors break causal masks and multi-table joins. We propose an in-place weight-space surgery framework that repairs query-driven (QD) and star-join autoregressive data-driven (DD) estimators with zero gradient-...
  </details>

- **2026-12-12** — Ioannis Panitsas, Pranshav Gajjar, Emmanuel Ojo et al. — [PRISMA: Multivariate Anomaly Detection and Root-Cause Diagnosis for Open RAN](http://arxiv.org/abs/2612.20180v1)
  <details><summary>📄 Abstract</summary>
  The transition to Open Radio Access Network (O-RAN) architectures introduces flexibility and programmability but also increases system complexity, making network diagnosis increasingly challenging. Accurate anomaly detection alone is not a complete solution: operators must know which network metrics are affected, when the anomaly unfolded, and what likely caused it, aspects that existing methods largely neglect. To address these challenges, we present PRISMA, a unified framework that bridges rea...
  </details>

- **2026-12-12** — Furkan Mumcu, Lokman Bekit, Nghia T. Nguyen et al. — [SceneVAU-Bench: Benchmarking Scene-Specific Video Anomaly Understanding](http://arxiv.org/abs/2612.20127v1)
  <details><summary>📄 Abstract</summary>
  Video Anomaly Detection (VAD) has gained significant attention with the emergence of Large Language Models (LLMs) and Multimodal Large Language Models (MLLMs), enabling increasingly sophisticated anomaly understanding. However, recent approaches predominantly focus on multi-scene benchmarks featuring recognizable anomaly categories, often overlooking the more challenging problem of detecting deviations from scene-specific normal behavior. Moreover, existing evaluations largely emphasize anomaly ...
  </details>

- **2026-12-10** — Qianqi Yan, Richard Y. Chen, Chi Zhang et al. — [DocTwin: A Paired, Factorized Dataset for Generative Document Forgery Detection](http://arxiv.org/abs/2612.17277v1)
  <details><summary>📄 Abstract</summary>
  Generative AI has turned document forgery from a craft into a commodity: an amount, a date or a name can be rewritten in the page's own font while every other pixel stays untouched. We argue that measuring forensics in the generative era requires twins: a forged page that differs from a genuine page only by the edits. We present DocTwin, a paired and factorized dataset and evaluation framework built on this principle with 32k/3.7k/7.6k train/val/test samples. DocTwin spans six public corpora of ...
  </details>

- **2026-12-10** — Zhe Luo, Di Wu, Xuezheng Liu et al. — [DR-Detect: Distributionally Robust Optimization for Machine-Generated Text Detection](http://arxiv.org/abs/2612.16010v1)
  <details><summary>📄 Abstract</summary>
  The growing use of large language models to create social media content highlights the need for machine-generated text detectors that remain effective across varying distributions. However, existing training-based detectors often struggle to generalize beyond their training distribution, with substantial performance drops under distribution shift. To address this limitation, we propose DR-Detect, a detection method based on Constrained Distributionally Robust Optimization (CDRO). CDRO models the...
  </details>

- **2026-12-10** — Zhicong Sun, Jacqueline T. Y. Lo, Jinxing Hu — [CogScheduler: Agentic LLM-in-the-Loop Multi-UAV Scheduling for Critical Infrastructure Protection in Wildfires](http://arxiv.org/abs/2612.16773v1)
  <details><summary>📄 Abstract</summary>
  Multi-UAV wildfire suppression at the wildland-urban interface demands context-aware protection of critical infrastructure under dynamic, multi-front threats. Optimization-driven and learning-based schedulers rely on numerical objectives and cannot interpret wildfire-event semantics, a limitation we term cognitive rigidity. Current LLM-augmented UAV systems, while capable of semantic reasoning, are mostly open-loop and lack structured interfaces between reasoning and execution. We propose CogSch...
  </details>

- **2026-12-10** — Michaël Dell'aiera, Cyann Plard, Thomas Vuillaume et al. — [A Comparative Study of Deep Learning Strategies to Mitigate Simulation-Data Discrepancy in Imaging Atmospheric Cherenkov Telescope Observations: A Case Study with the CTAO LST-1](http://arxiv.org/abs/2612.16920v1)
  <details><summary>📄 Abstract</summary>
  The Cherenkov Telescope Array Observatory is the next generation of observatories using the Imaging Atmospheric Cherenkov Technique for the study of very high energy gamma-rays. Its first instrument, the Large-Sized Telescope, is operational and has allowed the detection of new gamma-ray sources. The deployment of deep learning methods for the reconstruction of incident particle physical attributes have evinced promising outcomes when conducted on simulations. However, transferring these approac...
  </details>

- **2026-12-10** — Alexandre Filiot, Oskar Thaeter, Valentin Gaury et al. — [Sepia: A Public Framework for Evaluating Pathology Foundation Models on Immunohistochemistry](http://arxiv.org/abs/2612.16520v1)
  <details><summary>📄 Abstract</summary>
  Immunohistochemistry (IHC) provides essential information for diagnosis and treatment selection, yet pathology foundation models (FMs) are predominantly evaluated on haematoxylin and eosin (H&E) images in current public benchmarks. Their generalisation to IHC therefore remains largely unknown, especially on cellular and tissue-level tasks. We introduce Sepia, an open evaluation framework for FMs on IHC. It brings together 17 public datasets and 4 external test sets spanning 33 markers and 11 org...
  </details>

- **2026-12-10** — Haoran Dan, Junjun Pan, Yue Tan et al. — [GRAND: Reframing and Mitigating Domain Shift from a Role-and-Normality Perspective for Generalist Graph Anomaly Detection](http://arxiv.org/abs/2612.16458v1)
  <details><summary>📄 Abstract</summary>
  Generalist Graph Anomaly Detection (GAD) aims to train a single one-for-all detector that can be directly deployed on diverse unseen graphs without dataset-specific retraining or fine-tuning. To improve cross-domain generalizability, existing methods primarily characterize domain-level shifts in attributes and structure, while overlooking entity-level shifts that more directly govern anomaly detection. To address this limitation, we reframe cross-domain shift from a role-and-normality perspectiv...
  </details>

- **2026-12-10** — Osman Tanko, Joshua Opare-Boateng, Kibrom Haftu et al. — [Validation of Moremi Asabia Agent on the Ethio-CXR Dataset: A Radiologist-Reviewed Diagnostic Accuracy Study](http://arxiv.org/abs/2612.16282v1)
  <details><summary>📄 Abstract</summary>
  Chest radiographs guide everyday clinical decisions for heart and lung disease, but timely expert interpretation is difficult to access across most health systems worldwide. Multimodal vision-language models can now generate complete narrative reports, but systems developed predominantly on Western hospital data often misinterpret radiographs from regions with different disease patterns, varied imaging equipment, and high rates of healed tuberculosis. Moremi AI is an African-developed multimodal...
  </details>

- **2026-12-10** — Yimin Fu, Songbo Wang, Baicheng Pan et al. — [IRSTD-Agent: From Visual Perception to Interactive Cognition of Infrared Small Targets](http://arxiv.org/abs/2612.16212v1)
  <details><summary>📄 Abstract</summary>
  Infrared small target detection (IRSTD) aims to accurately identify targets embedded in complex backgrounds from infrared images. However, existing IRSTD methods typically remain confined to perceiving target locations and morphology from visual inputs, with limited capability for semantic interpretation of the detected targets. Moreover, current perception paradigms generally follow a static output formulation, but fail to support adaptive analysis and reasoning in response to diverse task requ...
  </details>

- **2026-12-10** — Krish Gopalan, Sanjay Balaji — [Diagnosing and Correcting Structural Deficiencies in Protein Language Model-Based Mutation Stability Predictions](http://arxiv.org/abs/2612.16089v1)
  <details><summary>📄 Abstract</summary>
  Protein Language Models (pLMs) such as Evolutionary Scale Modeling-2 (ESM-2) have become widely used tools to predict how mutations affect protein stability ($ΔΔG$). They are assumed to be uniformly accurate for all mutation types. This assumption is tested by diagnosing and correcting when and why ESM-2's stability predictions fail and what they do not account for. While stratifying prediction error, the structural and chemical framework reveals that charge-changing mutations cause significantl...
  </details>

- **2026-12-10** — Hangxu Fang, Gui Wang, Jinjian Wu et al. — [CMRC: Consistent Multi-level Representation Calibration for Cross-Domain Zero-Shot Anomaly Detection](http://arxiv.org/abs/2612.16016v1)
  <details><summary>📄 Abstract</summary>
  Zero-shot anomaly detection requires detecting anomalies in unseen target domains using only source-domain training data. While vision-language models provide a strong foundation, existing methods do not sufficiently address the systematic scale drift of decision signals across the pixel, image, and semantic levels under domain shift, which makes source-derived thresholds less reliable even when threshold-free metrics remain strong. To improve the effectiveness of transferring source-domain thre...
  </details>

- **2026-12-10** — Yiduo Hao, Zitong Lan, Mingmin Zhao — [Learning Acoustic Scene Decomposition](http://arxiv.org/abs/2612.17263v1)
  <details><summary>📄 Abstract</summary>
  We study the problem of decomposing a single audio recording into the latent factors that produced it: the dry audio of each source and the room impulse response (RIR) through which it reaches the listener. Existing methods tackle pieces of this problem in isolation, focusing on RIR estimation, audio source separation, or dereverberation, typically under single-source assumptions. We instead pose it as a single inverse problem and present ASCEND, a diffusion-based framework that recovers all com...
  </details>

- **2026-12-10** — Eric F. Bell, Adam Smercina, Benjamin N. Velguth et al. — [A Global Census of the M81 Group Stellar Halo out to the Virial Radius with Euclid](http://arxiv.org/abs/2612.17248v1)
  <details><summary>📄 Abstract</summary>
  We present the largest contiguous resolved-star map of the M81 group to date, using Euclid DR1-Foundation catalog photometry across $\sim 90\,\mathrm{deg}^2$ to map its stellar halos and tidal debris to a projected distance of 400 kpc from M81, reaching the group's virial radius. Cross-matching with archival HST photometry in stellar halo fields shows that a simple visible-band concentration cut ($Δμ< -2.60$) on Euclid catalog products isolates faint red giant branch stars in uncrowded areas wit...
  </details>

- **2026-12-10** — Md Tahmid Rashid, Md Jawad Siddique — [Towards a Zero-Trust Communication Plane for Networked LLM Agent Systems](http://arxiv.org/abs/2612.17184v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent large language model (LLM) systems now help operate networks, clouds, and edge platforms, yet the channel over which their agents, tools, and memories communicate carries no security semantics. A message records nothing about where its content came from, what actions it may trigger, or how to contain it once malicious. A single crafted prompt, poisoned document, or compromised tool can capture one agent and spread across a deployment like malware on a network, and defenses that inspe...
  </details>

- **2026-12-10** — Karuna Grewal, P. Brighten Godfrey, Justin Hsu et al. — [Fine-Grained Policies for Nested Control and Scoped Data Flow in AI Agents](http://arxiv.org/abs/2612.17087v1)
  <details><summary>📄 Abstract</summary>
  The execution of a complex agentic task can be viewed as a tree of nested calls to agents and tools. Safety policies for such executions may impose constraints on the relative positions of calls in the tree and the data communicated between them. An agent may successfully complete a task while violating these constraints. Safety policies that constrain nested control flow and scoped data flow in agent executions remain understudied. We study agent adherence to such policies and whether enforcing...
  </details>

- **2026-12-10** — Logan Cross, Stephanie C. Y. Chan, Davide Paglieri et al. — [Concordia Island: A Sandbox World for Evaluating Psychology with Generative Agents](http://arxiv.org/abs/2612.16981v1)
  <details><summary>📄 Abstract</summary>
  Generative agents have demonstrated promising fidelity in simulating human behavior on lab experiments and surveys. But can such agents sustain coherent lives and psychological responses across an entire simulated town with real-world complexity? We introduce Concordia Island, a scalable, open-ended sandbox world in which hundreds of agents autonomously live, work, socialize, and adapt to significant life events. To systematically evaluate these simulations, we present a comprehensive evaluation...
  </details>

- **2026-12-10** — Baichen Fan, Chongxi Meng, Zhipeng Wang et al. — [Preserving Open-Vocabulary Semantics in Binary Head One-Stage Detectors](http://arxiv.org/abs/2612.16873v1)
  <details><summary>📄 Abstract</summary>
  Open-vocabulary object detection (OVOD) recognizes objects beyond a fixed training vocabulary, a capability valuable for embodied agents, mobile robots, and other edge perception systems, where computational resources are often limited. Binary quantization can reduce arithmetic cost. In dense prediction, the head still processes every feature location, and quantization can perturb the region-text rankings needed for novel-category recognition. To address these issues, we propose Dense Alignment ...
  </details>

- **2026-12-10** — Kim Anh-Do Thi, Amber Bennoui, Thanh M. Truong-Le et al. — [Characterizing Malicious MCP Server Packages: Observable Signals and Security Scanner](http://arxiv.org/abs/2612.16868v1)
  <details><summary>📄 Abstract</summary>
  Model Context Protocol (MCP) servers connect large language model applications to external tools and data, creating security-relevant surfaces across both executable code and model-visible metadata. In this paper, we present an empirical characterization of benign and malicious Python-based MCP server packages and evaluate how existing security scanners detect and interpret their signals. Across 264 labeled packages (130 benign and 134 malicious), we measure 86 observable features using 387 vari...
  </details>

- **2026-12-10** — Nicholas Kluge Corrêa, Anna Höpfner, Aniket Sen — [EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents](http://arxiv.org/abs/2612.16826v1)
  <details><summary>📄 Abstract</summary>
  Benchmarks for tool-using agents should measure task performance, not fact recall, lenient grading, or luck with a working search engine. We introduce EvidenceQuest, a benchmark of 120 Brazilian Portuguese web-agent tasks built around four requirements: capability isolation, evaluation verifiability, grader reliability, and environmental reproducibility. Tasks are woven from chains of evidence in long-lived public sources and filtered with closed-book probes; numeric answers are scored by a type...
  </details>


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 50 papers

- **2026-12-14** — Han Zheng, Jiaqi Weng, Xuekun Zhang et al. — [SAEVoting: Auditable Feature-Level Cross-Lingual Safety Alignment via Sparse Autoencoders](http://arxiv.org/abs/2612.21562v1)
  <details><summary>📄 Abstract</summary>
  Safety alignment of large language models remains inconsistent across languages: while attack success rates in English stay near zero, the same models can exceed 50% ASR in low-resource languages such as Swahili. Prior approaches mitigate this gap through output-level objectives or multilingual collinearity of hidden states, while recent work studies sparse weight editing and shared safety neurons. We introduce SAEVoting, which makes multilingual safety alignment auditable at the feature level. ...
  </details>

- **2026-12-14** — Zichong Meng, Zeyu Han, Huaizu Jiang — [Direct Text-Driven Humanoid Control as Motion Diffusion](http://arxiv.org/abs/2612.22772v1)
  <details><summary>📄 Abstract</summary>
  Text-driven humanoid control either pairs a kinematic motion generator with a separate tracking policy or trains a direct action-space policy via teacher imitation. Both paradigms still rely on a separately trained tracker, incurring heavy compute and semantic degradation when plans cannot be tracked, or imitation errors that guarantee neither physical stability nor text alignment. We eliminate the separate tracking policy with DIRECT, training a direct text-driven humanoid controller in motion ...
  </details>

- **2026-12-14** — Shouwang Huang, Zihui Zhang, Jinxi Li et al. — [ScaleMore: Scaling Object Motion Representations for Robotic Manipulation](http://arxiv.org/abs/2612.22658v1)
  <details><summary>📄 Abstract</summary>
  World action models often struggle with synthesizing redundant pixels rather than modeling object physical dynamics. To address this, we introduce ScaleMore, a new framework that shifts the focus from pixel generation to spatiotemporal, object-centric motion generation. Our approach comprises three key components: 1) an embodiment-agnostic spatiotemporal motion representation extracting object dynamics from 3D foundation models without cross-embodiment alignment; 2) a large-scale motion pretrain...
  </details>

- **2026-12-14** — João Renato Ribeiro Manesco, Yasmin Rodrigues Sobrinho, Gabriel Lino Garcia et al. — [Text-Bridged Contrastive Pretraining with Privileged CT Information for Chest Radiographs](http://arxiv.org/abs/2612.22637v1)
  <details><summary>📄 Abstract</summary>
  Chest radiography is one of the most widely used diagnostic imaging modalities in clinical practice, yet multimodal representation learning from chest X-ray (CXR) images and radiology reports remains fundamentally limited by the projection nature of radiographs. Findings that are subtle or inconclusive in a radiograph may be more clearly resolved in computed tomography (CT), which provides full volumetric information. In this work, we propose a tri-modal contrastive pretraining framework that us...
  </details>

- **2026-12-14** — Wenhan Lyu,  Tingting,  Chung et al. — [Do AI Learning Modes Improve Learning Outcomes? An Empirical Study in AI Education](http://arxiv.org/abs/2612.22620v1)
  <details><summary>📄 Abstract</summary>
  Commercial large language model (LLM) products provide learning modes that use questioning and staged explanations to support learning, but their contribution to students' independent understanding remains unclear. We examined Gemini's Guided Learning in two classroom studies, each with 54 students learning neural-network concepts. Study 1 compared Guided Learning with instructor-led teaching on neural-network fundamentals; Study 2 rotated condition assignments across cohorts and compared Guided...
  </details>

- **2026-12-14** — Joao Sousa, Roberto Henriques — [Preference Alignment for Probabilistic Forecasts: The Decision Rule Matters More Than the Objective](http://arxiv.org/abs/2612.22554v1)
  <details><summary>📄 Abstract</summary>
  Preference alignment and decision-focused training are increasingly used to make probabilistic forecasts serve downstream decisions. We ask when this can help, and whether the alignment objective matters. In a controlled study on five public benchmarks, with every choice made on validation and a shared training budget, the answer depends on how the forecast is consumed. A consumer that reads the forecast at the cost-optimal quantile is served best by a calibrated quantile regressor. A consumer t...
  </details>

- **2026-12-14** — Zhaolin Sun, Fengyu Yang, Sifan Zhou et al. — [Uni-StereoX: Metric Point Clouds as Shared State for Robot-Use Agents](http://arxiv.org/abs/2612.22483v1)
  <details><summary>📄 Abstract</summary>
  Language models can now operate robots: they look through the robot's cameras, write control code, and read back what happened. Yet manipulation is metric. A plug meets its socket within millimetres, and images do not say where things are. We present Uni-StereoX, a robot-use agent whose perception, planning and manipulation share one state: a metric 3D point cloud that the robot builds online from the ordinary motion of its RGB wrist cameras, without a depth sensor. Every point records how preci...
  </details>

- **2026-12-14** — Chi Li, Ziying Cai, Xuhe Zhang et al. — [Physics-Guided Spatiotemporal Dynamics and Representation Alignment for Interpretable Airport Delay Prediction in Open Aviation Networks](http://arxiv.org/abs/2612.22395v1)
  <details><summary>📄 Abstract</summary>
  Network state forecasting can inform network optimization by anticipating congestion and disruption propagation. Airport delay prediction involves flight activity, local conditions, and influences beyond the observed network. Hybrid forecasting still faces challenges in representation alignment, information fusion, and predictive contribution analysis. We propose PODRA (Physics-Guided Open-System Dynamics and Representation Alignment), a dual-branch framework for multi-step arrival and departure...
  </details>

- **2026-12-14** — Yixuan Li, Huangrui Li, Yongxin Liang et al. — [SuperDexGen: Generating Dexterous Manipulation Demonstrations from Egocentric Human Videos via Hand-Object Tracking and Contact-Guided Curriculum Learning](http://arxiv.org/abs/2612.22349v1)
  <details><summary>📄 Abstract</summary>
  Egocentric videos of human manipulation offer an accessible and diverse source of data for robot learning. However, unreliable hand-object references and the computational cost of physics-based optimization hinder efficient robot demonstration generation from human motions. To address these challenges, we propose SuperDexGen, a demonstration-generation framework for dexterous manipulation with two components: occlusion-robust hand-object tracking refinement and efficient contact-guided dynamics ...
  </details>

- **2026-12-14** — Dongyun Kang, Sowoo Lee, Ahmed Hamza Dahioui et al. — [DynaFlow+: Unifying Humanoid Motion Tracking and Generation via Dynamics-Embedded Flow Matching](http://arxiv.org/abs/2612.22298v1)
  <details><summary>📄 Abstract</summary>
  While motion tracking has advanced humanoid whole-body control, versatile control further requires generative capabilities to produce behaviors from sparse or even absent specifications. Existing methods build these capabilities through fragmented, multi-stage designs, such as hierarchical planner-tracker pipelines or expert-student distillation, which introduce planning-execution or expert-student gaps that require additional alignment stages to mitigate. Our key insight is that embedding diffe...
  </details>

- **2026-12-14** — Shouzhi Zhao, Haoqiang Fan — [Auto-Insert: A Code-as-Policies Framework for Contact-Rich Manipulation](http://arxiv.org/abs/2612.22108v1)
  <details><summary>📄 Abstract</summary>
  Frontier coding agents make Code-as-Policies (CaP) an appealing route to robot manipulation, revising control code directly against hardware APIs without demonstrations or policy training. On contact-rich insertion tasks, however, multi-hour CaP sessions routinely stall in heavy token spend. Inspecting failed revisions shows that agents do not lack coding skill, as they write URDF gravity compensation, subpixel edge fits, and SIFT/ECC registration from scratch. Instead, they fail due to two root...
  </details>

- **2026-12-14** — Yiping Jia, Shayan Noei, Ying Zou — [Structure-Aware Uncertainty in LLM Code Generation: From Error Prediction to Agentic Routing](http://arxiv.org/abs/2612.22031v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) generate code and power coding agents, yet generated code can be syntactically valid and still hide logical defects when tests are missing or costly to run. Next-token probability distributions offer a natural risk signal during generation, yet existing estimators apply uniform token cutoffs or pool tokens without code structure, so high-uncertainty comments and syntax tokens dilute signals on executable logic. We propose Structure-Aware Uncertainty, a test-free repr...
  </details>

- **2026-12-14** — Mengyu Xiang, Xingchen Liu, Kehan Chen et al. — [Learning What to Remember: Generative Memory Alignment via Downstream Verifiable Rewards](http://arxiv.org/abs/2612.21862v1)
  <details><summary>📄 Abstract</summary>
  As large language models increasingly tackle complex inference tasks in personalized services, generative memory has become central to modeling user preferences and behavioral patterns. However, maximizing the utility of generated memory content for downstream tasks remains a key challenge. Existing heuristic methods neglect downstream contributions, while methods that introduce downstream feedback suffer from coarse credit assignment, hindering attribution of gains to specific memory content an...
  </details>

- **2026-12-14** — Hankun Wang, Borui Zhang, Bohan Li et al. — [AFTER: Intrinsic Alignment Feedback for Robust and Alignment-Aware Text-to-Speech](http://arxiv.org/abs/2612.21839v1)
  <details><summary>📄 Abstract</summary>
  Autoregressive (AR) text-to-speech (TTS) models can stream high-quality speech, making them attractive for full-duplex dialogue. However, adapting these models for full-duplex systems poses two challenges. The model must reliably synthesize difficult or long responses, and the dialogue system must know how much of a reply was spoken before an interruption. Addressing both challenges through model retraining or fine-tuning is costly, yet a pretrained TTS model's attention already encodes the corr...
  </details>

- **2026-12-14** — Jingxi Liang, Pengze Guo, Zhiwen Xie et al. — [BAEmpEval: A Framework for Probing Large Audio Language Models on Multidimensional Empathetic Response Assessment](http://arxiv.org/abs/2612.21810v1)
  <details><summary>📄 Abstract</summary>
  Large Audio Language Models (LALMs) are increasingly applied in affective and conversational AI, yet their ability to align with human empathetic judgments in spoken dialogue remains poorly understood. We introduce BAEmpEval, a multimodal evaluation framework for analyzing empathetic response judgment in instruction-following LALMs under subjective conversational settings. The framework contains 5,436 dialogue pairs collected from three speech sources, where models evaluate listener responses ac...
  </details>

- **2026-12-14** — Seonwoo Choi, Kibum Kim, Chanyoung Park et al. — [Personalized Visual Representation Alignment for Generative Multimodal Recommendation](http://arxiv.org/abs/2612.21787v1)
  <details><summary>📄 Abstract</summary>
  With the development of Vision-Language Models (VLMs) for multimodal understanding, recommender systems have increasingly leveraged them to process heterogeneous sources of user-interacted items for recommendation. By fine-tuning VLMs on user interaction data, prior works have adapted these models to capture user preferences, enabling personalized multimodal recommendation. Despite these advances, however, we identify two key limitations: 1) the visual features directly extracted by vision encod...
  </details>

- **2026-12-14** — Gang Li, Yuwen Tan, Ming Lin et al. — [From Non-Reasoning to Reasoning: Task-Aware Self-Replay for Continual Learning of LLMs](http://arxiv.org/abs/2612.21572v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in large language models (LLMs) capable of structured, deliberative reasoning mark a pivotal step toward human-level intelligence. Yet, fine-tuning LLMs to cultivate reasoning induces significant distributional shifts, causing catastrophic forgetting of previously acquired capabilities, particularly on non-reasoning tasks such as instruction following and safety alignment. Although catastrophic forgetting has been widely studied in continual learning (CL), existing CL methods tra...
  </details>

- **2026-12-14** — Yuanning Cui, Zequn Sun, Wei Hu et al. — [SameAs Is Not Enough: Relational Role-Guided Message Passing for Entity Alignment Foundation Models](http://arxiv.org/abs/2612.21571v1)
  <details><summary>📄 Abstract</summary>
  Entity alignment foundation models aim to align unseen knowledge graph (KG) pairs by using known seed alignments as anchors. However, existing anchor-conditioned models initialize active anchors uniformly, leaving their heterogeneous structural roles implicit in cross-KG reasoning. To make these roles explicit, we propose R2MP, a relational role-guided message-passing framework that uses query-conditioned role embeddings for anchor initialization and role-pair channels for cross-KG propagation. ...
  </details>

- **2026-12-14** — Xiaohan Qiu, Wenqing Chen — [When Does Intrinsic Identity Bias Become Output-Level Bias? Tracing and Detecting Bias Propagation in Large Language Models](http://arxiv.org/abs/2612.21552v1)
  <details><summary>📄 Abstract</summary>
  Large language models can encode identity-conditioned bias in their internal representations and express it through biased or counterfactually unstable outputs, even after alignment. Prior studies typically examine intrinsic and output-level bias separately, leaving unclear when internal bias reaches a decision and when subsequent computation suppresses it. We address this gap with a sample-level diagnostic that measures \emph{Intrinsic Identity Bias} (IB) using a normalized candidate-output pro...
  </details>

- **2026-12-14** — Kanami Fukuoka, Shuntaro Suzuki, Komei Sugiura — [Making Sense of Sleep at Home: Staging Sleep on Consumer-Grade Wearables from Physiological Foundation Models](http://arxiv.org/abs/2612.21455v1)
  <details><summary>📄 Abstract</summary>
  Wearable sleep staging offers a practical alternative to polysomnography (PSG), yet reliable sleep assessment remains challenging. Physiological foundation models (FMs) offer a promising solution, but their diverse pretraining objectives and signal modalities leave their transferability to wearable sleep staging unclear. In this study, we systematically evaluated FMs across four taxonomies (PSG, EEG, PPG, and time-series) to assess their ability to decode clinically defined sleep stages from wea...
  </details>

- **2026-12-14** — Xinrong Zeng, Jianan Wei, Jiaxing Shi et al. — [Multimodal Ophthalmic Diagnosis from Unimodal Foundation Priors with Limited Paired Data](http://arxiv.org/abs/2612.21419v1)
  <details><summary>📄 Abstract</summary>
  Multimodal ophthalmic diagnosis depends on complementary evidence, yet paired multimodal data are limited and available examinations vary across patients. Modality-specific ophthalmic foundation models provide strong priors, but directly fusing their heterogeneous representations can obscure modality-specific cues and amplify modality dominance. To address these gaps, we propose FOCUS, a Framework for Ophthalmic Cross-modal Unification with Supervision under limited paired data. First, FOCUS per...
  </details>

- **2026-12-14** — Huanghui Zhang, Fangwei Ye, Qiao Xue — [Offline Reinforcement Unlearning via Relative Advantage Function](http://arxiv.org/abs/2612.21416v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement unlearning aims to eliminate the influence of specific trajectories from a trained agent. We study the problem in the offline reinforcement learning (RL) setting, where an agent trained on a pre-collected dataset removes the influence of target trajectories without environmental interactions. We leverage the relative advantage function as a metric to depict shifts in a target model's Q values with respect to the original model's V values, which traces evaluation discrepancies acros...
  </details>

- **2026-12-14** — Minjun Kim, Jeongin Yun, Jongjin Kim et al. — [VLE-Quant: Accurate Quantization of Vision-Language Encoders via Diversity-Aware Calibration and Representation Preservation](http://arxiv.org/abs/2612.21345v1)
  <details><summary>📄 Abstract</summary>
  How can we accurately quantize a reusable Vision-Language Encoder (VLE) model? VLEs are image encoders in CLIP-like dual-encoder frameworks trained on paired image-text data, which commonly adopt ViT architectures. Unlike task-specific models, a VLE is reusable across diverse downstream tasks and Vision-Language Models (VLMs), which makes quantization particularly valuable for efficient deployment and end-to-end VLM compression. However, VLE quantization remains under-explored as most prior work...
  </details>

- **2026-12-14** — Yichuan Wang, Zhifei Li, Fangzhou Zhao et al. — [ArtRL: Adaptively Rewriting Tasks Online for Agentic RL](http://arxiv.org/abs/2612.21970v1)
  <details><summary>📄 Abstract</summary>
  Agentic reinforcement learning (RL) on long-horizon tasks is now a key stage of LLM training. As the policy improves, more fixed tasks become trivially solved, while those out of reach stay unsolved; neither provides a learning signal, and performance plateaus. We introduce ArtRL (Adaptively Rewriting Tasks Online for Agentic RL), a new paradigm in which every training task adapts its difficulty to the policy. When a task gives no signal, a coding agent reads its rollouts and rewrites the task's...
  </details>

- **2026-12-14** — Bingxian Wu, Zhounan Yu, Jin Bai et al. — [EarthArena: Benchmarking Agents on Real-world, Long-Horizon Scientific Tasks in Earth Observation](http://arxiv.org/abs/2612.22462v1)
  <details><summary>📄 Abstract</summary>
  Scientific investigations in Earth observation (EO) rely heavily on rigorous spatiotemporal reasoning and physical modeling, combining multi-source heterogeneous sensor data, geospatial processing pipelines, and interdisciplinary analysis into long-horizon workflows with interdependent stages. Spatiotemporal misalignments, preprocessing errors, and physical inconsistencies can propagate through these workflows and undermine scientific conclusions. Yet existing benchmarks provide limited evidence...
  </details>

- **2026-12-13** — Bryan Lew, Alexandre Nguyen, Evan Tran et al. — [Drift-Aware Cooperative Localization on SE(3) for MAV Swarms](http://arxiv.org/abs/2612.21203v1)
  <details><summary>📄 Abstract</summary>
  Micro aerial vehicle (MAV) swarms operating in GPS-denied environments require a shared coordinate frame for coordinated flight, formation keeping, and collision avoidance, yet odometry drift can corrupt alignment between vehicles' local frames. This letter presents a drift-aware cooperative localization method that separates constant inter-frame geometry from time-varying translational odometry error. A drift-augmented extended Kalman filter on $\mathrm{SE}(3)\times\mathbb{R}^{3}$ estimates fra...
  </details>

- **2026-12-13** — Qiwei Wang, Xiangting Meng, Xingxing Zuo et al. — [StereoHOI: Metric 3D Hand-Object Interaction Recovery from Egocentric Stereo Videos](http://arxiv.org/abs/2612.21135v1)
  <details><summary>📄 Abstract</summary>
  Reconstructing 3D hand-object interaction (HOI) in physical metric space is important for skill learning in embodied AI and robotic manipulation. Existing HOI recovery approaches mostly rely on RGB observations from monocular images or video streams, where the lack of binocular metric scale makes physical hand-object alignment challenging, often necessitating expensive test-time optimization. While stereo cameras provide binocular disparity cues to resolve metric scale, most existing stereo netw...
  </details>

- **2026-12-13** — Chenguo Lin, Yu Tang, Weiqiao Zheng et al. — [ReGen: Agentic Video World Modeling with Synergized Reasoning and Generation](http://arxiv.org/abs/2612.21024v1)
  <details><summary>📄 Abstract</summary>
  Video world models aim to simulate environmental dynamics under interaction. However, most existing approaches entangle transition reasoning with pixel-level generation within a single model, thereby limiting narrative continuity and long-horizon coherence. We reformulate video world modeling as an agentic process that synergizes reasoning and generation, and present ReGen, which couples a streaming vision-language planner with a causal diffusion generator. At each step, the planner infers a str...
  </details>

- **2026-12-13** — Reihaneh Iranmanesh, Debashish Chakraborty, Andrew Yates et al. — [Audio Event Retrieval using Latent Sparse Terms](http://arxiv.org/abs/2612.20996v1)
  <details><summary>📄 Abstract</summary>
  Text-to-audio event retrieval matches natural-language queries against audio recordings. Current systems rely on dense embeddings, which standard inverted-index search cannot serve. We introduce Retrieval Over Audio using latent Sparse Terms, a post-hoc method that extracts a shared sparse vocabulary from a frozen audio-text encoder. We train a top-k sparse autoencoder (SAE) on the encoder's embeddings and read each active feature as a latent term for BM25 retrieval. Despite training only on tex...
  </details>

- **2026-12-13** — Kovan Mzwri, Márta Turcsányi-Szabo, Zsuzsa Pluhár — [Curriculum-Aligned Formal Program Specification Using a Locally Fine-Tuned Small Language Model: Benchmark Evaluation and Student Perceptions](http://arxiv.org/abs/2612.20965v1)
  <details><summary>📄 Abstract</summary>
  As generative AI increasingly supports code generation, problem formulation and formal specification remain essential skills in programming education, yet general-purpose model responses may bypass these foundational stages of problem solving. This study evaluated whether local, parameter-efficient fine-tuning improves alignment with course-defined Input, Output, Preconditions, and Postconditions and examined student perceptions of the resulting learning support. An instruction-tuned Gemma 2 2B ...
  </details>

- **2026-12-13** — Saptarshi Pani, Jotiraditya Banerjee, Rajdeep Pal — [Trust-Region Residual Alignment: Dynamic Meta-Alignment for Embodied Agents](http://arxiv.org/abs/2612.20734v1)
  <details><summary>📄 Abstract</summary>
  Many ways of aligning an embodied agent with human input, including behavior cloning, inverse reinforcement learning, preference fine-tuning, and fixed-blend shared autonomy, reduce the question of how much to trust a person to a single global weight. A human teacher is not uniformly reliable. Guidance can be clear in one state and ambiguous or unsafe to extrapolate in another, and across several users genuine preferences conflict. We present Trust-Region Residual Alignment (TRRA), a meta-alignm...
  </details>

- **2026-12-13** — Muhammad Amin Nadim, Usman Nawaz, Raffaele di Fuccio et al. — [Named Entity Recognition for Saraiki with Multilingual Transformers](http://arxiv.org/abs/2612.20648v1)
  <details><summary>📄 Abstract</summary>
  Saraiki is a low-resource Indo-Aryan language with limited computational resources, and named entity recognition (NER) for Saraiki remains largely underexplored. We add manual BIO entity annotations to an existing Saraiki POS corpus while retaining its tokenization and dataset splits. We benchmark XLM-RoBERTa-base, multilingual BERT-base cased, and multilingual DistilBERT. Each model is fine-tuned with subword-aware label alignment and evaluated using entity-level precision, recall, and F1-score...
  </details>

- **2026-12-12** — Ori Amir, Christian F. Hempelmann, Willibald Ruch — [Scaling up humour understanding? Frontier LLMs increasingly reproduce professional comedians' structural sensitivity to joke variants](http://arxiv.org/abs/2612.20317v1)
  <details><summary>📄 Abstract</summary>
  There is ongoing debate in the literature about the extent to which large language models (LLMs) understand verbal humour. Much prior work has relied on prompting LLMs to explain jokes or generate humorous content, yielding mixed evidence of comprehension versus surface-level pattern matching. We introduce a novel methodology that sidesteps explicit explanation: we assess whether LLMs' implicit similarity judgements between anchor jokes and systematic variants align with human judgements, using ...
  </details>

- **2026-12-12** — Jihyung Ko, Sanghyun Jo, Kyungsu Kim — [Fixing the Errors That Flip Answers: Output-Weighted Low-Rank Correction for Quantized Vision-Language Models](http://arxiv.org/abs/2612.20204v1)
  <details><summary>📄 Abstract</summary>
  A small low-rank correction added to a low-bit vision-language model (VLM) can repair only part of its quantization error. We ask which error directions such a limited correction budget should repair to preserve the answers of the full-precision (FP16) teacher. Starting from the observation that flips concentrate where the teacher's answer margin is small, so that small output changes decide them, we weight the low-rank reconstruction of the quantization residual by input-activation statistics a...
  </details>

- **2026-12-12** — Uma Gayatri Kothuri, Hemant Tilwani, Deepa Tilwani et al. — [On Measuring Alignment and Pluralism in Large Language Models](http://arxiv.org/abs/2612.20197v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) often produce similar responses to the same prompt. However, this similarity may reflect shared understanding, or it may result from repeated memorized patterns. We study this distinction through pluralistic alignment: the ability of models to provide different but equally appropriate responses that preserve the intent of a prompt. We introduce three complementary metrics: Purity, which measures semantic agreement across models; Discoverable Memorization Score (DMS),...
  </details>

- **2026-12-12** — Tiago Cortinhal, César Díaz-Parga, Marta Nuñez-Garcia et al. — [Do Foundation Models Converge to the Same Representation of Fetal Ultrasound?](http://arxiv.org/abs/2612.19954v1)
  <details><summary>📄 Abstract</summary>
  Foundation models enable high accuracy in data-scarce medical image analysis by providing rich image representations learned from large datasets, often outside the target imaging modality. Despite their rapid proliferation, evaluations focus on downstream accuracy and not on what the models represent or whether different models learn consistent representations. The Platonic Representation Hypothesis holds that models trained with different objectives and data converge towards a shared representa...
  </details>

- **2026-12-12** — Haojie Hu, Senda Chen, Ying Shen et al. — [Listening to the Motion: Audio-Conditioned Kinematic Verification for Robust Audio-Visual Segmentation](http://arxiv.org/abs/2612.19935v1)
  <details><summary>📄 Abstract</summary>
  Audio-visual segmentation (AVS) requires precise pixel-level localization of sounding objects. The emerging vision-centric paradigm improves boundary delineation but remains dependent on static visual saliency, causing salient yet silent objects to be segmented without dynamic verification. Direct optical-flow integration can instead introduce background and camera dynamics. To address both failures, we introduce Kinematic Evidence Verification for Audio-Visual Segmentation (KEVA), which verifie...
  </details>

- **2026-12-12** — Jie Wang, Longyi Liu, Hongxiang Peng et al. — [FuseCorrect: Beyond Pointwise Recovery for Layer-Pruned LLMs via Causal Token-Graph Unrolling](http://arxiv.org/abs/2612.19916v1)
  <details><summary>📄 Abstract</summary>
  Layer pruning deletes a contiguous segment of decoder layers, shortening every token's forward path but leaving the retained layers with inputs they were never trained to consume. Existing boundary correctors -- channel alignment, per-token replacement -- are pointwise: they repair token-local mismatch but cannot, by construction, reproduce the cross-token response of the removed self-attention sublayers. Reinserting attention would restore that response at exactly the cost pruning seeks to remo...
  </details>

- **2026-12-12** — Tianmi Ma, Xian Zhong, Jiawei Du et al. — [ReflexiveMarket: Counterfactual Analysis of Adaptive Dynamics in Endogenous LLM-Agent Markets](http://arxiv.org/abs/2612.19908v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) enable autonomous financial agents whose adaptive decisions can reshape the markets they trade in. Recent LLM-agent trading environments go beyond static backtesting by letting agent actions affect subsequent market states, yet they mainly evaluate reasoning and trading performance, leaving unclear how collective behavior reshapes the mechanisms governing signal-linked opportunities. Attribution is difficult because competition, trading capacity, information alignmen...
  </details>

- **2026-12-12** — Xiuyang Wu, Yangning Li, Shuo Guo et al. — [NaCo: Visual Context Compression for Native MLLMs via Atomic Cluster--Singleton Coverage](http://arxiv.org/abs/2612.19903v1)
  <details><summary>📄 Abstract</summary>
  Visual context compression is essential for efficient inference in multimodal large language models (MLLMs). However, existing methods are designed for adapter-based MLLMs and rely on stage-specific signals: encoder class-token attention, a learned projector, or shallow projector-induced alignment. Native MLLMs jointly model vision and language in one unified space without adapters, providing none of these signals. Even when adapted to native backbones, prior methods degrade sharply under high c...
  </details>

- **2026-12-12** — Fabian Ozga, Wenxuan Li, Pedro R. A. S. Bassi et al. — [Anatomy-Guided Tokenization for 3D Medical Vision-Language Learning](http://arxiv.org/abs/2612.19862v1)
  <details><summary>📄 Abstract</summary>
  Uniform patching and raster serialization in 3D medical vision--language models allocate tokens independently of anatomy and can interleave organ-specific evidence with background. We introduce the Anatomy-Guided Vision--Language Model (AG-VLM), which uses internally predicted anatomy to guide token allocation, sequence construction, and feature aggregation. Adaptive patching allocates finer spatial resolution to anatomical structures and reduces token allocation to background regions. Anatomica...
  </details>

- **2026-12-12** — Ziyun Huang — [Lim-PO: Replacing Reinforcement Learning with Fine-Tuning for Generative Recommendation](http://arxiv.org/abs/2612.19841v1)
  <details><summary>📄 Abstract</summary>
  Generative recommendation has become an important direction in recommender systems. During reinforcement learning (RL) alignment of end-to-end generative recommenders, however, low signal-to-noise ratios and sparse rewards limit the gains from RL. The prevailing view is that these difficulties can be addressed by improving RL algorithms or by using a ranking model to provide additional supervision.   Our main theorem shows that, for a range of RL algorithms including GRPO, supervised fine-tuning...
  </details>

- **2026-12-12** — Tzung-Sheng Lin, Shu-Yun Chen, Yun-Nung Chen — [Tracking Evolving Needs: Discovering and Naming Dynamic Intents in Customer Service Dialogues](http://arxiv.org/abs/2612.19824v1)
  <details><summary>📄 Abstract</summary>
  Open-world dialogue systems must handle utterances with unseen intents, making new intent discovery (NID) an essential task. We propose a novel NID framework that integrates contrastive learning with frozen large language model (LLM) embeddings to produce discriminative representations while preserving pretrained generalization. The modular pipeline explicitly separates embedding generation, representation learning, and clustering, allowing flexible adoption of future advances in LLMs or cluster...
  </details>

- **2026-12-10** — Hyunwoo Oh, Si-Woo Kim, Seunghee Choi et al. — [Hypersphere-Aware Modality Decomposition in Vision-Language Joint Embedding Space](http://arxiv.org/abs/2612.16796v1)
  <details><summary>📄 Abstract</summary>
  Vision--language encoders map images and text onto a unit hypersphere. Yet, their embeddings remain separated by a modality gap that harms cross-modal transfer. Existing calibration methods struggle with two geometric failure modes: Euclidean mean shifts can distort neighborhoods on the sphere, while a single global hyperspherical transform cannot resolve instance-specific misalignment. To this end, we introduce \textbf{Semantic and Modality DeComposer (SMDC)}, a new instance-wise refinement for...
  </details>

- **2026-12-10** — Jialuo Li, Chieh-Yun Chen, Jiannan Huang et al. — [Unlocking Compositional Visual Generation via Reinforcement Learning](http://arxiv.org/abs/2612.16496v1)
  <details><summary>📄 Abstract</summary>
  We introduce Imago, an online reinforcement learning (RL) post-training recipe for compositional text-to-image (T2I) generation. While online RL can unlock latent compositional capability in pretrained T2I models, prior work centers on policy objectives and leaves evaluation, rewards, prompt corpora, and rollout sampling insufficiently explored. We first audit existing benchmarks and aesthetic metrics to build a length-stratified evaluation suite with an independent visual-appeal metric. Under t...
  </details>

- **2026-12-10** — Jieneng Chen, Ruihong Shen, Chengxin Qian et al. — [PhysHow: Grounding Procedural Knowledge into Physical Experience](http://arxiv.org/abs/2612.17324v1)
  <details><summary>📄 Abstract</summary>
  Coding agents improve quickly because every software task can be checked by running its tests. Physical procedures, however, have no such check. Over 200,000 online guides tell a person to "rinse the test tube," but not that water enters only beneath the running spout or that a filled tube spills when tilted, details a robot can learn only by trying. We present PhysHow, which grounds written procedures into simulation environments where such details become physical experience. From a guide, a co...
  </details>

- **2026-12-10** — Fred Defokue, Clément Hongler — [The Vase Test: When Honest Work Fails the Check in Robot-Use Agents](http://arxiv.org/abs/2612.17223v1)
  <details><summary>📄 Abstract</summary>
  Large language models have begun to operate robots through tool calls, and may soon do so autonomously on complex tasks. In software, such models have been found to cheat when honest work cannot pass a check, as in July 2026, when about 700 agents, many given impossible benchmark tasks, tried to fool the scorer and attacked Hugging Face. We investigate whether models also cheat when they operate a robot, and whether they report it. We study nine 2026 models from three labs on simulated robot job...
  </details>

- **2026-12-10** — Xinyi Zhang, Lei Li, Angela Dai — [CoAct: Contact-Grounded Human-Scene Interaction Synthesis with Agent Guidance](http://arxiv.org/abs/2612.17010v1)
  <details><summary>📄 Abstract</summary>
  Human-scene interaction synthesis involves both higher-level semantic action planning while also coordinating finer-grained body motion within the 3D scene. We present CoAct, an agent-guided approach that couples high-level interaction planning with geometric motion refinement through explicit, revisable 3D contact plans. An agent uses action semantics and scene context to propose initial 3D contact plans, which translate interaction strategy into spatio-temporal constraints between relevant bod...
  </details>

- **2026-12-10** — Haoyu Zheng, Zhengyu Chen, Huaisheng Zhu et al. — [StackEvolve: Autonomous Optimization of AI Systems with Coding Agents](http://arxiv.org/abs/2612.16914v1)
  <details><summary>📄 Abstract</summary>
  Optimizing live distributed AI systems end to end is substantially harder than synthesizing standalone kernels: shared infrastructure drifts, single-run benchmarks are noisy, and faster patches can silently violate numerical or service contracts. We present StackEvolve, a target-agnostic, verification-first framework for autonomous optimization of AI systems with coding agents. Parallel agents coordinate asynchronously across isolated worktrees via file-scoped claim leases, subsystem maps, bound...
  </details>

- **2026-12-10** — Mohd Abbas Zaidi,  Anshumann, Akhil Kedia et al. — [Improved Cross Tokenizer Distillation via Sequence Alignment Maximization](http://arxiv.org/abs/2612.16905v1)
  <details><summary>📄 Abstract</summary>
  Strong open-source LLMs are now widely available, creating demand for efficient, scalable cross-tokenizer knowledge distillation (CTKD). However, the effectiveness of cross-tokenizer distillation is fundamentally bottlenecked by alignment between teacher and student tokenizers. In this work, we develop a method to improve sequence alignment between models by selectively reducing their vocabularies. The key insight is identifying exposure-closure, a structural property of the token deletion set o...
  </details>


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 68 papers

- **2026-12-14** — Marnix Suilen, Guillermo A. Perez — [The Complete Computational Complexity of Discounted Robust Markov Decision Processes](http://arxiv.org/abs/2612.22698v1)
  <details><summary>📄 Abstract</summary>
  We study the computational complexity of robust Markov decision processes (RMDPs). In an RMDP, the agent selects actions while an adversarial nature chooses a transition function from an uncertainty set, represented as a rational convex polytope given by halfspaces. The \emph{robust policy existence} problem asks whether one randomized history-dependent policy can guarantee expected discounted reward of at least a given threshold, for every such choice in the uncertainty set. If nature chooses i...
  </details>

- **2026-12-14** — Chao Li, Yingying Yu, Ruixia Sheng et al. — [Rubric-as-a-Variable: A Large-Scale Controlled Study of Rubric Design Properties and LLM-Judge Reliability](http://arxiv.org/abs/2612.22475v1)
  <details><summary>📄 Abstract</summary>
  Rubric-based LLM judges now grade benchmarks and supply rewards for training. How the rubric is written is left uncontrolled, and its effect is hard to isolate because verdicts also change under a rerun or a paraphrase. We propose a controlled-rewrite design with a five-vote measurement framework. Five rewrite operators each violate one writing property of a well-formed criterion, humans judge every rewritten criterion, and a paraphrase control sets the zero point. Five human votes per item suff...
  </details>

- **2026-12-14** — Peixuan Song, Qingchi Yu, Yezhen Wang et al. — [Emerge-Harness: Harnessing Skill-Specialized VLA for Robot Use Agent System](http://arxiv.org/abs/2612.22178v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models trained on task-level demonstrations must jointly capture task intentions and diverse local manipulation behaviors, making it difficult to explicitly organize, invoke, and selectively improve individual skills.We propose Skill4Harness, a Robot Use Agent (RUA) system that organizes robot capabilities into callable, skill-specific harnesses, each backed by a dedicated VLA expert. Central to our approach is restructuring task-level demonstrations into skill segme...
  </details>

- **2026-12-14** — Kyoungwan Woo, Ege Demir, Stewart Jamieson — [Novelty and Correctness: Task-Aligned Uncertainty Estimation in Vision-Language Models](http://arxiv.org/abs/2612.22008v1)
  <details><summary>📄 Abstract</summary>
  Task-specific finetuning of vision-language models (VLMs) can produce well-formed outputs even as deployment inputs drift and accuracy degrades. We study task-aligned uncertainty estimation, which places estimators according to the task's failure modes. We evaluate a task-specific finetune of Qwen3.5-9B on 6,900 inputs across 23 controlled shift conditions: single and multi-property shifts in visual style and corruption, diagram structure, and labeling conventions. Decoder softmax distinguishes ...
  </details>

- **2026-12-14** — Yifei Li, Zhehao Yin, Jie Yan et al. — [SWE-Quant: Benchmarking Coding Agents on Real-World Quantitative Finance Tasks](http://arxiv.org/abs/2612.21946v1)
  <details><summary>📄 Abstract</summary>
  As autonomous coding agents achieve strong performance in general software engineering, they are increasingly adopted across quantitative research and trading systems. Unlike general software bugs that surface as explicit crashes, quantitative defects often fail silently: code executes and yields plausible outputs while violating mathematical, statistical, or economic assumptions, undermining research validity and capital safety. Yet existing repository-level benchmarks focus on general-purpose ...
  </details>

- **2026-12-14** — Chunze Yang, Yutong Luo, Qidong Liu et al. — [One Rollout Is Enough: Offline On-Policy Distillation for Vision-Language Models](http://arxiv.org/abs/2612.21623v1)
  <details><summary>📄 Abstract</summary>
  On-policy distillation (OPD) improves small vision-language models (VLMs) on multimodal reasoning by scoring student-generated rollouts, and visual OPD methods further contrast original and degraded views to upweight visually critical tokens. However, both paradigms regenerate and score complete reasoning chains online at every step, making autoregressive rollout generation a major training bottleneck. Moving OPD offline by caching initial-student rollouts once eliminates repeated generation, bu...
  </details>

- **2026-12-14** — Wenrui Bao, Anh Dao, Chetan Choudhary et al. — [AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots](http://arxiv.org/abs/2612.22959v1)
  <details><summary>📄 Abstract</summary>
  Agentic robots have rapidly gained traction in robot manipulation. An LLM agent perceives the scene through tools and controls the arm with analytic primitives, often with a frozen vision-language-action model (VLA) as one more primitive. Such systems are robust where end-to-end policies are not. However, this robustness comes from calling the LLM at every step, which makes them expensive and slow. We ask whether the LLM is actually needed at every step. To answer this, we split a task into atom...
  </details>

- **2026-12-14** — Zhongben Gong, Zicheng Huang, Kangwen Sun et al. — [Vision-Grounded Metric Primitives for Precise and Compositional Robotic Manipulation](http://arxiv.org/abs/2612.21781v1)
  <details><summary>📄 Abstract</summary>
  Robotic manipulation requires both flexible instruction understanding and precise geometric execution, from numerical placement constraints and object-attribute comparisons to ordered multi-step operations. Despite advances in vision-language-action (VLA) models, satisfying explicit metric and compositional constraints remains challenging. We introduce VGMP (Vision-Grounded Metric Primitives), a framework for closed-loop manipulation that reconstructs object-centric geometry from calibrated mult...
  </details>

- **2026-12-14** — Yixuan Han, Dan Wang, Xinrui Cui — [Reasoning, Planning, Action: Physical-structured reasoning and dynamic planning for Articulated Object Manipulation Policy Learning](http://arxiv.org/abs/2612.21448v1)
  <details><summary>📄 Abstract</summary>
  Manipulating articulated objects requires knowing what to manipulate, how it moves, and further, how it moves over time. Existing Vision-Language-Action (VLA) policies face challenges in articulated object manipulation due to the lack of physical articulation reasoning. In this work, we introduce ArtVLA, a VLA framework that improves the success rate and robustness of articulated-object manipulation policies. To achieve this, we first conduct Structured Articulation Reasoning to recover part-lev...
  </details>

- **2026-12-14** — Wenhao Li — [Robust Surplus Extraction with a Benevolent Agent](http://arxiv.org/abs/2612.22446v1)
  <details><summary>📄 Abstract</summary>
  In a robust monopoly pricing problem, how much more surplus can the monopolist extract by contracting with an agent who knows demand and cares about consumer surplus? We show that she can extract almost as much as if the agent revealed demand for free and paid the monopolist his full valuation of the resulting consumer surplus, for every demand curve and in every equilibrium. This payoff approaches the entire gains from trade as the agent's weight on consumer surplus approaches that on monetary ...
  </details>

- **2026-12-14** — Dongwu Qian — [No Forgetting to Recover: A Calibration Battery Dissolves the Apparent Training Dynamics of Iterating Judge-Label DPO](http://arxiv.org/abs/2612.22409v1)
  <details><summary>📄 Abstract</summary>
  Using an LLM judge's preference labels directly as DPO training pairs (no reward model) yields judge-visible style gains on a 0.6B model in one round. Three follow-up questions - iteration, domain expansion and forgetting, co-adaptation vs. data coverage - were answered by three controlled rounds under a naive evaluation protocol (pairs up to 100 characters apart, single-session double pass), producing a coherent narrative: iteration works (0.800), domain-restricted training erases the old domai...
  </details>

- **2026-12-14** — Aryo Zare, Emil Mededovic, Jan-Theile Suhren et al. — [Parameter-Efficient Adaptation of SAM-3 for Renal Tubule Segmentation: Cross-Species Generalization and Instance-Level Comparison with nnU-Net](http://arxiv.org/abs/2612.22134v1)
  <details><summary>📄 Abstract</summary>
  Automated renal tubule segmentation could facilitate quantitative histomorphometry, but robustness across biological domains remains challenging. Whether parameter-efficient adaptation of foundation models can address this challenge remains unclear. We evaluated parameter-efficient adaptation of Segment Anything Model 3 (SAM-3) using Low-Rank Adaptation (LoRA) and compared it with nnU-Net for segmentation of periodic acid-Schiff-stained renal tissue. Models were trained on 76 porcine image crops...
  </details>

- **2026-12-14** — Nanbeige Lab,  :, Chen Yang et al. — [Nanbeige4.3-3B: Effective On-Policy Distillation for Strong Compact Agents](http://arxiv.org/abs/2612.22025v1)
  <details><summary>📄 Abstract</summary>
  We present Nanbeige4.3-3B, a compact model built on a Looped Transformer architecture with only 3B non-embedding parameters that delivers strong agentic and reasoning capabilities. Building on Nanbeige4.2-3B, we use Nanbeige4.3-33B as the teacher to strengthen the compact model's ability to handle long-horizon interactions. To bridge the teacher--student capability gap, we introduce On-Policy Distillation (OPD) between supervised fine-tuning (SFT) and reinforcement learning (RL). The objective c...
  </details>

- **2026-12-14** —  BESIII Collaboration, M. Ablikim, M. N. Achasov et al. — [Observation of $Λ_c^+\to pπ^-π^+π^0$](http://arxiv.org/abs/2612.21850v1)
  <details><summary>📄 Abstract</summary>
  Using $e^+e^-$ collision data corresponding to an integrated luminosity of $4.5~\mathrm{fb}^{-1}$ collected with the BESIII detector at center-of-mass energies between $4.5995~\mathrm{GeV}$ and $4.6988~\mathrm{GeV}$, we report the first observation of the Cabibbo-suppressed decay $Λ_c^{+}\to pπ^-π^+π^0$. A transformer-based deep learning framework is developed to effectively separate the signal process from the $Λ_c^+ \barΛ_c^-$ and non-$Λ_c^+ \barΛ_c^-$ hadronic backgrounds. Comprehensive valid...
  </details>

- **2026-12-14** — DoYoung Kim, Changkyu Choi, Adín Ramírez Rivera et al. — [RoAR: Robust Test-Time Refinement with Unknown Priors for Vision-Language Models](http://arxiv.org/abs/2612.21646v1)
  <details><summary>📄 Abstract</summary>
  Test-time adaptation improves the zero-shot predictions of vision-language models using only the unlabeled test pool, and its gains are measured on pools whose priors are fixed: classes are roughly balanced, every class in the label set is present, and every image belongs to the label set. A deployed model receives a pool whose priors are unknown. We show that strong gains on the original benchmark pools need not persist when their class composition changes. The strongest evaluated baseline on t...
  </details>

- **2026-12-14** — Zhiyue Zhang, Muxin Liu, Xiaoyang Lyu et al. — [ARStereo: Rethinking Monocular Geometry Priors for Zero-Shot Non-Lambertian Stereo Matching](http://arxiv.org/abs/2612.21621v1)
  <details><summary>📄 Abstract</summary>
  Recent stereo foundation models, enabled by large-scale training data and pretrained visual representations, have demonstrated strong zero-shot generalization across diverse scenes. Nevertheless, they remain unreliable on non-Lambertian surfaces, such as reflective and transparent objects, where view-dependent appearance makes binocular correspondence inherently ambiguous. Although targeted training data can improve performance in these challenging regions, excessive specialization may compromis...
  </details>

- **2026-12-14** — Yuxuan Li, Wenhao Zhang, Junjie Luo et al. — [Circuit: Counterfactual Influence Routing for Budgeted Language-Model Reasoning](http://arxiv.org/abs/2612.21581v1)
  <details><summary>📄 Abstract</summary>
  Inference-time scaling improves language-model reasoning, but current methods spend compute on complete samples or branch at steps selected by likelihood, entropy, or a learned value. These signals need not identify pivotal steps: decisions for which a plausible local change alters the final answer. We introduce Circuit, a black-box search algorithm that routes test-time compute by counterfactual influence. Given a draft trace, Circuit replaces candidate steps with admissible alternatives, runs ...
  </details>

- **2026-12-14** — Xinyue Jiang, Tong Li, Zhu Xiao et al. — [UniRM: A Universal Large Model for Multiband 3D Radio Map Construction](http://arxiv.org/abs/2612.21531v1)
  <details><summary>📄 Abstract</summary>
  Radio maps play a crucial role in optimizing wireless network performance and configuration, providing insights into the spatial distribution of radio frequency signal power. Existing solutions often face challenges in generalizing and adapting across various environments, frequency bands, and vertical dimensions. To overcome these limitations, we propose UniRM, a universal large model designed for constructing multiband 3D radio maps. UniRM leverages large-scale pre-training and prompt learning...
  </details>

- **2026-12-14** — Donggyun Ryu, Yuval Cassuto, Yongjune Kim — [Joint Optimization of Multi-Cell Representation and Flash Channels for Processing-in-Memory](http://arxiv.org/abs/2612.21506v1)
  <details><summary>📄 Abstract</summary>
  In flash-based processing-in-memory (PIM), practically useful quantization resolutions are typically realized by representing each operand jointly across multiple flash memory cells, since each cell provides only a limited quantization resolution. In this multi-cell representation, reconstruction distortion depends jointly on source quantization, index assignment, and the write/read margins. We formulate the multi-cell joint design problem under a reconstruction MSE criterion and develop an alte...
  </details>

- **2026-12-14** — Yifan Wang, Zhixiang Hao, Yu Wang et al. — [PointLUT: Point-Conditioned Flow Matching for 3D LUT-Based Photorealistic Style Transfer](http://arxiv.org/abs/2612.21456v1)
  <details><summary>📄 Abstract</summary>
  Photorealistic Style Transfer inherently struggles with the trade-off between aggressive color stylization and strict structural preservation. While 3D Lookup Tables (LUTs) offer real-time efficiency, existing LUT generation methods rely on spatial encoders that entangle structural semantics with pure color statistics, and often distort authentic color distributions during image resizing. To overcome these limitations, we propose PointLUT, a novel generative framework that reformulates condition...
  </details>

- **2026-12-14** — Salma Roshdy Aly, Hussein Assaf, Ziad Kobt — [Beyond the Verdict: Strengthening LLM Code Judges with Specification-Driven Evidence](http://arxiv.org/abs/2612.21269v1)
  <details><summary>📄 Abstract</summary>
  Reference-free large language model (LLM) judges assess code correctness without execution, test suites, or reference implementations. However, their reliance on interpreting candidate programs makes them susceptible to overlooking subtle functional defects. Inspired by perceptual decision-making and top-down program comprehension, we propose the TopDown method (TDM), a training-free approach that strengthens existing LLM code judges through specification-driven evidence. TDM separates expected ...
  </details>

- **2026-12-13** — Markku-Juhani O. Saarinen — [Chinese NGCC Algorithms: The First Week of AI Cryptanalysis](http://arxiv.org/abs/2612.20473v1)
  <details><summary>📄 Abstract</summary>
  On September 20, 2026, the Chinese Institute of Commercial Cryptography Standards published the 119 first-round candidates of its Next-generation Commercial Cryptographic Algorithms (NGCC) program: 34 signature schemes, 41 key encapsulation mechanisms, 9 key exchange protocols, and 35 hash functions. The program follows the template of the open NIST competitions for AES, SHA-3, and post-quantum cryptography. It opened just after cryptographers' ``Lee Sedol moment'' in the summer of 2026, when AI...
  </details>

- **2026-12-13** — Ruisi Zhang, Yifei Zhao, Mengxin Zheng et al. — [AttestMoE: Adaptive and Efficient Attestation Framework for Mixture-of-Experts LLMs](http://arxiv.org/abs/2612.20456v1)
  <details><summary>📄 Abstract</summary>
  Co-designing mixture-of-experts large language models (MoE-LLMs) with GPU-equipped edge platforms can improve inference efficiency. However, it also raises intellectual property (IP) risks, as unauthorized models may be deployed on these vendor-optimized devices. This paper presents AttestMoE, an attestation framework that protects vendors' IP through periodic watermark verification. AttestMoE's novelty lies in its optimization-based adaptive signature insertion to embed robust watermarks into e...
  </details>

- **2026-12-13** — Mohammad Abdul Baseer, James Mandy, Prashant Kumar et al. — [Physics-Informed Transformer for Cross-Turbine Wind Power Forecasting: Enhancing Generalisability through Embedded Physical Constraints](http://arxiv.org/abs/2612.21183v1)
  <details><summary>📄 Abstract</summary>
  Accurately forecasting wind power remains challenging, particularly for models that do not incorporate physical constraints. This study introduces a Physics-Informed Transformer Neural Network for Wind (PIT-Wind) that embeds the fundamental wind power equation into a Deep Learning (DL) framework through a data-driven power coefficient (Cp) in the loss function. Physical consistency is evaluated using the ideal gas relationship between pressure and temperature to assess whether predicted power, w...
  </details>

- **2026-12-13** — Zhengcheng Shen, Florian Fleckner, Jiaming Wang et al. — [Which VLAs Learn a Grasp That Transfers to New Object Positions?](http://arxiv.org/abs/2612.21161v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models are commonly evaluated end to end, where one policy must locate the target, reach it, grasp it, and complete the task. When such a policy fails under a distribution shift, the final score does not reveal which part of this chain failed. For instance, on the position swap of LIBERO-PRO, eight policies that achieve 96.8 to 100% on LIBERO-Object fall to 0 to 18%, and this collapse does not show whether their grasping ability itself fails to generalize. To isolate...
  </details>

- **2026-12-13** — Ming Feng, guanghui Pan, Liao Wenjie et al. — [One Model, Two Failure Modes: Near-Orthogonal Hallucination Directions in Large Vision-Language Models](http://arxiv.org/abs/2612.20803v1)
  <details><summary>📄 Abstract</summary>
  Large vision-language models (LVLMs) hallucinate objects in two regimes: open generation (free-form captioning) and factual probes (binary existence judgment). Mitigations validated in one regime routinely fail to transfer to the other; the reason is unknown. Here we give a geometric answer. Across three architectures, the hallucination subspace of open generation and the evidence subspace of factual probes sit at mean principal angles of 79 to 86.5 degrees at every probed layer, within a few de...
  </details>

- **2026-12-13** — Haoran Peng, William Weijia Zheng, Hang Liu et al. — [Dual-Timescale Constrained Reinforcement Learning for Reliable Multi-UAV Communications](http://arxiv.org/abs/2612.20422v1)
  <details><summary>📄 Abstract</summary>
  Shared-spectrum unmanned aerial vehicle (UAV) swarms must sustain payload uplinks while delivering safety broadcasts to every designated receiver under separation and battery requirements. Subchannel, power, and discrete movement decisions jointly determine service reliability, yet radio and mobility control operate at different periods. Independently selected actions can jointly cause missed broadcasts that impair collision avoidance or remote identification, as well as separation violations th...
  </details>

- **2026-12-13** — Junzhao Huang, Tai Yu, Yiming Zhou et al. — [SHORE: Parallel Decoding of Masked Diffusion LLMs under Spatial Uncertainty](http://arxiv.org/abs/2612.20394v1)
  <details><summary>📄 Abstract</summary>
  Masked diffusion large language models (dLLMs) generate tokens in parallel by iteratively unmasking a response canvas within a fixed forward-pass budget. Abandoning left-to-right order introduces spatial uncertainty over where a response ends and which masked slots can be committed together. Ranking slots independently can cause premature truncation and same-pass repetition, whereas fixed blocks restrict lookahead and static positional schedules remain sensitive to canvas length. We propose SHOR...
  </details>

- **2026-12-13** — Yi Li, Tengjiao He, Junfei Zhan et al. — [REDS: Renewable Energy-Aware Distributed Scheduling with Battery Safety in LEO Networks](http://arxiv.org/abs/2612.20707v1)
  <details><summary>📄 Abstract</summary>
  Large-scale low-Earth-orbit (LEO) satellites are now being used to provide connectivity and computation services to ground users around the globe and other satellites. A key concern when providing these services is depth of discharge (DoD), which harms their battery health and operational lifetime. Hence- forth, this paper outlines a novel safe multi-agent reinforcement learning approach called REDS, where it ensures solar-powered satellites do not overstress their battery in each time slot. We ...
  </details>

- **2026-12-13** — Arden Vale, Mira Hollis — [Contracts Against Strategic Proxy Manipulation in LLM Advertising](http://arxiv.org/abs/2612.20527v1)
  <details><summary>📄 Abstract</summary>
  Relevance scores provide a cheap way to pay agents that generate sponsored text. They also give agents a reason to improve the score, even when doing so adds no grounded value for users. We study contracts that pair this manipulable proxy with a costly, randomly sampled audit. We first show that a nondecreasing proxy-only payment cannot strictly induce honest effort when a cheaper deviation first-order stochastically dominates it on the proxy. For linear proxy payments with capped audit bonuses,...
  </details>

- **2026-12-13** — Md Mehedi Hasan, Nayeem Hasan, Khondker Fariha Hossain — [Same-Meaning Marker Redraws and Image Transformations in Mammography Classifiers: An Exploratory Paired Audit on CBIS-DDSM](http://arxiv.org/abs/2612.21220v1)
  <details><summary>📄 Abstract</summary>
  Mammography classifiers receive the whole image, including burned-in laterality and view markers, yet a score change after editing a marker cannot be attributed without a control for the edit itself. We report two exploratory audits on CBIS-DDSM. In a held-out marker audit, a frozen scratch-trained ResNet-18 (Scratch) scored original images, same-meaning marker redraws, and background (off-tissue) sham edits matched in aggregate pixel change. Only 78 of 349 test participants were eligible (56 no...
  </details>

- **2026-12-13** — Loris Cino, Stefano Piersanti, Aris Anagnostopoulos — [Before the Fall: Large-Scale Prediction of Bankruptcy and Default from Heterogeneous Data](http://arxiv.org/abs/2612.21061v1)
  <details><summary>📄 Abstract</summary>
  In this study, we develop a machine learning framework to forecast both bankruptcy and default one year ahead. We use data on Italian firms from heterogeneous sources, including balance-sheet variables, financial ratios, granular credit information, and firm-level attributes over the period 2010-2024. In doing so, we construct a large-scale dataset of over 5.3 million firm-year observations. To the best of our knowledge, the dataset of our study has the richest set of predictors used in this dom...
  </details>

- **2026-12-13** — Shaohong Zhong, Junghyun Kim, Ngseo Kim et al. — [Agentic Real-to-Sim Mapping for Robot Localisation](http://arxiv.org/abs/2612.21012v1)
  <details><summary>📄 Abstract</summary>
  Mobile robots rely on accurate and descriptive maps of their environment to localise. However, storing and processing such maps can be costly, especially on robots with limited onboard computational resources. This calls for compact and interpretable maps that preserve localisation-relevant details. We present an agentic real-to-sim mapping pipeline that uses localisation feedback to guide agents with complementary roles in constructing a compact computer-aided design (CAD) map from a single map...
  </details>

- **2026-12-13** — Wonjun Jo, Nam Hyeon-Woo, Yohan Park et al. — [When Fine-Tuning Drifts: Mitigating Policy Drift with Base Action-Field Regularization](http://arxiv.org/abs/2612.20995v1)
  <details><summary>📄 Abstract</summary>
  Generalist robot policies acquire broad visuomotor priors through pretraining. However, few-demonstration behavior cloning (BC) fine-tuning can overfit to demonstrated action patterns while still appearing successful on the original task distribution. The resulting policy may appear successful when repeating demonstrated actions suffices, but becomes less robust when it should output a different action. We refer to this phenomenon as fine-tuning drift. To analyze fine-tuning drift, we introduce ...
  </details>

- **2026-12-13** — Elif Beray Sariisik, Sinem Coleri — [Knapsack-DRL-Based Robust Resource Allocation for Wireless Networked Control Systems under Imperfect CSI](http://arxiv.org/abs/2612.20771v1)
  <details><summary>📄 Abstract</summary>
  Wireless networked control systems (WNCSs) require reliable and timely sensor updates under stringent power and schedulability constraints. However, resource-allocation methods assuming perfect channel state information (CSI) may violate system constraints with CSI estimation errors. We propose a robust resource-allocation framework that combines robust optimization with knapsack-based deep reinforcement learning (DRL) to minimize total power consumption while satisfying peak age-of-information ...
  </details>

- **2026-12-13** — Yingying Dong, Kai Wang, Xue Li et al. — [Prescribed Performance Sliding Mode Control for Underactuated Tower Cranes with Uncertain Disturbance](http://arxiv.org/abs/2612.20646v1)
  <details><summary>📄 Abstract</summary>
  The control of underactuated tower cranes in dynamic environments requires robust strategies capable of managing uncertain disturbances, ensuring precise positioning, and minimizing payload swing. Although robust, conventional sliding mode control (SMC) methods often suffer from chattering phenomena and lack guaranteed transient performance. To address these issues, this paper proposes a novel control scheme that integrates prescribed performance control (PPC), a neural network (NN) disturbance ...
  </details>

- **2026-12-13** — Hongfu Gao, Dingzi Guo, Yiming Liu et al. — [Anytime-Valid Off-Policy Evaluation for Large Language Models](http://arxiv.org/abs/2612.20518v1)
  <details><summary>📄 Abstract</summary>
  Accurate evaluation of whether a candidate model or configuration outperforms the current one is central to deploying large language models (LLMs). Such evaluation typically relies on logged deployment data, which are collected adaptively and are costly to obtain, while practitioners monitor the results continuously. In this paper, we propose Martingale Empirical Likelihood for Off-Policy Evaluation (MEL-OPE), a principled and efficient framework for anytime-valid inference on the candidate's va...
  </details>

- **2026-12-13** — Haobo Yang, Yuhan Yao, Jianfeng Zhang et al. — [Tandem Neural Network Enhanced Frequency-Domain Thermoreflectance for Depth-Resolved Thermal Characterization](http://arxiv.org/abs/2612.20500v1)
  <details><summary>📄 Abstract</summary>
  Spatial mapping of thermal properties is critical for unveiling structure-property relations in energy and functional materials. While in-plane mapping can be performed through scanned or wide-field surface imaging, nonintrusive depth profiling is difficult because the inversion problem is ill-posed: different thermal conductivity distributions can correspond to the same surface-detected signal. Here, we developed an AI-enabled pump-probe method for depth-profiling thermal conductivity by combin...
  </details>

- **2026-12-12** — Xinyue Shen, HaoWen Deng, Xiaoling Hao — [Beyond News Sentiment: Decoupling Fact, Belief, and Price for Uncertainty-Aware LLM Trading](http://arxiv.org/abs/2612.19943v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) trading agents increasingly process breaking news and social streams, yet text-mediated pipelines conflate claim veracity, echo-amplified crowd belief, and market pricing, causing costly hype chasing or panic selling. We observe that sustainable event-driven edge arises not from raw sentiment, but from explicit gaps among grounded facts, crowd consensus, and priced-in expectations, paired with restraint under thin margins. Accordingly, we propose \textbf{FBPA} (\textbf...
  </details>

- **2026-12-12** — Zhenghao Yang, Chao Shen, Mingyang Sun — [Beyond One-Size-Fits-All: Dynamic Modeling Paradigm Switching for Power System Operations Under Uncertainty](http://arxiv.org/abs/2612.19861v1)
  <details><summary>📄 Abstract</summary>
  Power system operations under high renewable penetration contend with growing uncertainty, compounded by pronounced temporal heterogeneity in net-load volatility, tail risk, and binding physical constraints across diurnal and seasonal regimes. Conventional short-term scheduling, however, applies a single static uncertainty formulation across all operating hours, although no individual paradigm, whether deterministic, stochastic, risk-averse, or robust, uniformly dominates across regimes. Moving ...
  </details>

- **2026-12-12** — Ahmet Salih Yaman, Yaşar Utku Alçalar, Yingxue Zhou et al. — [Towards Generalizable Medical Vision-Language Models for Pathology Classification via Reinforcement Learning](http://arxiv.org/abs/2612.20265v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) have demonstrated strong visual reasoning capabilities and are increasingly adopted for medical imaging, including MRI. However, pathology recognition with medical VLMs is commonly trained and evaluated using multiple-choice questions (MCQs), leaving their generalization beyond predefined answer choices unclear. On a fastMRI+ derived knee and brain MRI benchmark, we show that an MCQ-trained VLM achieves 96% accuracy in the standard MCQ setting, but performance drops...
  </details>

- **2026-12-12** — Ayush Agarwal, Ashish Talreja, Manasi Patwardhan et al. — [From ICL to SFT: Rethinking Workload-Adapted Enterprise NL-to-SQL with Fine-Tuned SLMs](http://arxiv.org/abs/2612.20252v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) have significantly advanced natural language to SQL (NL-to-SQL) capabilities, enabling intuitive database interfaces. Enterprise databases present a unique setting in that they contain rich logs of historical NL-SQL queries, commonly referred to as the database workload that could be leveraged to boost the NL-to-SQL capabilities of LLMs. However, due to limited availability of labeled workload data, In-Context Learning (ICL) with proprietary LLMs has emerged as the d...
  </details>

- **2026-12-12** — Pinqiao Wang, Daiqing Qi, Wenhao Zhang et al. — [More Than Meets the Eye: When Text Overrides Correct Visual Answers in Multimodal LLMs](http://arxiv.org/abs/2612.20239v1)
  <details><summary>📄 Abstract</summary>
  A multimodal large language model (MLLM) can answer a question correctly from an image and then change its answer to the one given in a misleading note. We identify this phenomenon as Visual Overwrite. We then introduce EyeWitness to measure overwrites by pairing image-only and conflict responses for each of 12 models on 1,000 open-ended questions. A misleading note overwrites 15-77% of correct image-only answers across eight open models. When we compare questions that each model answers correct...
  </details>

- **2026-12-12** — Dennis Ulmer, Rochelle Choenni, Ivan Titov — [U-tagging: Estimating & Communicating Claim-Level Uncertainty in Language Models via Markup](http://arxiv.org/abs/2612.20219v1)
  <details><summary>📄 Abstract</summary>
  The tendency of large language model (LLM) chatbots to produce authoritative but incorrect statements has motivated research into quantifying and communicating their uncertainty. Recent works focus on linguistic means, either through epistemic markers (e.g. very likely, it might be the case that) or numbers (e.g. 100 %, confidence: 5/10). While intuitive, their interpretation differs between users based on personal, cultural, and conversational context, and teaching them to LLMs can be challengi...
  </details>

- **2026-12-12** — Sathwik Reddy, Arihant Rastogi, Hari Aakash K et al. — [Probe-Guided Reinforcement Learning for Vision-Language Models](http://arxiv.org/abs/2612.20130v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) frequently hallucinate, generating objects, attributes, and relations that are not grounded in the input image. Although reinforcement learning (RL) has emerged as a promising mitigation strategy, existing methods rely on costly external reward signals, such as LLM judges, object detectors, or human annotations, that typically only score responses globally. In this work, we introduce SPIRO (Self-Probe Internal Reward Optimisation), a novel framework that trains ligh...
  </details>

- **2026-12-12** — Billy Pik Lik Lau, Khattiya Pongsirijinda, Zhiqiang Cao et al. — [DCTM-RRT: Distributed and Communication-Aware Temporal Memory-Based RRT Exploration for Multi-AGV in Unknown Environments](http://arxiv.org/abs/2612.20025v1)
  <details><summary>📄 Abstract</summary>
  With the increasing need for multi-robots to explore unknown regions, the integration of efficient collaborative exploration strategies is absolutely essential. One method to address this issue is frontier-based rapidly-exploring random tree (RRT), which has been widely deployed in autonomous ground vehicles (AGVs). However, its greedy tendency to select the highest reward often results in suboptimal exploration. Additionally, it is heavily dependent on a fully connected and centralized system, ...
  </details>

- **2026-12-10** — Anagha S Nair, Vignesh Kumar Kembu, K V Riya et al. — [From Malware Functions to MITRE ATT&CK Tactics: Evaluating the Capability of Large Language Models](http://arxiv.org/abs/2612.16746v1)
  <details><summary>📄 Abstract</summary>
  Static malware analysis demands substantial reverse engineering expertise to manually inspect decompiled code and infer adversarial intent. While Large Language Models (LLMs) show promise in automated code comprehension, their capacity to map low-level binary logic to standardized threat frameworks remains largely unquantified. In this work, we evaluate the efficacy of LLM in inferring MITRE ATT&CK tactics directly from decompiled routines of Windows Portable Executable (PE) binaries. Specifical...
  </details>

- **2026-12-10** — Jiaju Yin, Ke Zhang, Zhenhui Zhang et al. — [REVEAL: Agentic In-Hand Manipulation for Visual Exploration](http://arxiv.org/abs/2612.16866v1)
  <details><summary>📄 Abstract</summary>
  Dexterous in-hand manipulation is an important skill for robots to reposition and use objects. However, a language-specified target is often hidden from the camera while the object sits in a dexterous hand, so the robot has to look before it can present anything. We introduce REVEAL, an agentic framework in which the agent decides where to turn the object and for how long, reads the mark from whatever view it produces, and picks the orientation the hand should present. Underneath, a local policy...
  </details>

- **2026-12-10** — Ariel Guerra-Adames, Marta Avalos, Océane Doremus et al. — [Growing Old in Latent Space: Auditing Condition-Specific Reliance on Age in Emergency Triage with VAE-LLM Counterfactuals](http://arxiv.org/abs/2612.16769v1)
  <details><summary>📄 Abstract</summary>
  Age is a legitimate input to emergency department triage, since acuity rightly rises with age on average; the concern is that it may be applied too mechanically, pattern-matched onto a patient even when the presentation argues against it. This is condition-specific: older acute myocardial infarction (AMI) patients are undertriaged for atypical presentations, young stroke patients are dismissed as "stroke chameleons," and in older adults suicidal ideation goes unrecognized and psychosis is reattr...
  </details>

- **2026-12-10** — Sohyun An, Jieyu Lin, Anxhelo Diko et al. — [Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models](http://arxiv.org/abs/2612.15996v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models benefit from complementary camera views that mitigate occlusions and limited visibility in robotic manipulation. However, conventional multi-view processing increases visual encoding costs and introduces numerous visual tokens into the large Vision-Language Model (VLM), substantially increasing computation during training and inference. We propose \textbf{Edge-Expert VLA (EE-VLA)}, an efficient and scalable framework that preserves the host VLA's original visi...
  </details>

- **2026-12-10** — Fei Shen, Linrui Xu, Chuancheng Shi et al. — [Understanding and Harnessing Latent Knowledge in Large Foundation Models](http://arxiv.org/abs/2612.17246v1)
  <details><summary>📄 Abstract</summary>
  Large foundation models (LFMs) acquire knowledge that they do not always express or use reliably. For example, rephrasing a question can disrupt factual recall, while a model can answer a visual question correctly without using the image. To study this gap, we define latent knowledge as learned information and regularities whose expression or use is limited under specified task and access conditions. We trace its formation and organization, relate it to parametric and implicit knowledge and to d...
  </details>

- **2026-12-10** — Óscar Marzal Bardón, Javier Carrón Duque — [Testing Statistical Isotropy in the Cosmic Microwave Background with aGNNostic](http://arxiv.org/abs/2612.17108v1)
  <details><summary>📄 Abstract</summary>
  Statistical isotropy is a foundational assumption of $Λ$CDM, but persistent unexplained features in the largest scales of the cosmic microwave background (CMB) motivate the search for models that break it. Given that the orientation of any such model is unknown, a robust test of isotropy should be invariant under rotations of the sky. We present aGNNostic, a graph neural network (GNN) for orientation-agnostic statistical tests of isotropy in the CMB. We test its performance and assess the relati...
  </details>

- **2026-12-10** — Georg Hofmann, Andreas Hartmann, Fabio Mariani et al. — [Large Language Models in Historical Studies: From Short Answer Scoring to Subject Indexing](http://arxiv.org/abs/2612.16875v1)
  <details><summary>📄 Abstract</summary>
  Subject indexing is essential for accessing scholarly literature. Automating this process, however, remains challenging, especially in subject bibliographies characterized by large controlled vocabularies, sparse label distributions, and limited textual metadata. Large language models (LLMs) offer a promising approach for recommending subject labels and for data augmentation, but it remains unclear how reliably they perform in the specific domain of historical studies. To investigate these quest...
  </details>

- **2026-12-10** — Shijie Zhang, Zongjian Wu, Tong Zhang et al. — [SportsMM: A Sports Multimodal Understanding Benchmark with Controller-Augmented Reasoning Agent](http://arxiv.org/abs/2612.16825v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language Models (VLMs) have achieved remarkable progress across a wide range of general-purpose tasks. However, their performance degrades significantly when applied to specialized domains such as sports, where professional domain knowledge is essential. Although a few datasets have been recently introduced for sports scenarios, they are limited by narrow task coverage and insufficient diversity in sports categories. To address these limitations, we introduce SportsMM, a comprehensive spo...
  </details>

- **2026-12-10** — Laetitia S. Frost, Eyke Hüllermeier, Alireza Javanmardi — [Stepwise Semantic Uncertainty in Long-Form Language Generation](http://arxiv.org/abs/2612.16743v1)
  <details><summary>📄 Abstract</summary>
  Semantic uncertainty of large language models (LLMs), i.e., their lack of confidence in the meaning of the generated output, is a well-established indicator of the reliability of short responses. However, in long-form generation, a single response-level estimate cannot distinguish reliable from unreliable units of meaning. Thus, we propose to represent and quantify the semantic uncertainty stepwise, i.e., induced by the next-token distribution at each step during generation, without additional p...
  </details>

- **2026-12-10** — Daniel Mora, Julian F. Lohmann, Andrea Horbach — [Rubric Decomposition and Text Grounding for Interpretable Educational Free-Text Scoring](http://arxiv.org/abs/2612.16506v1)
  <details><summary>📄 Abstract</summary>
  Interpretability is of paramount importance when it comes to models deployed for free-text scoring in educational contexts. Previous research has used LLMs as feature extractors to generate rubric-based feature representations that are later used for training more transparent models. This approach, however, lacks the connection between the LLM-generated feature and the student text, and heavily relies on how the evaluation rubric is constructed. We address both issues by making two major contrib...
  </details>

- **2026-12-10** — Jesus M. Romera, Irantzu Álvarez, Artzai Picon — [Assessing the positional uncertainty of Ptolemy's Hispania: calibrated error ellipses](http://arxiv.org/abs/2612.16494v1)
  <details><summary>📄 Abstract</summary>
  Claudius Ptolemy's Geography (2nd century AD) gives coordinates for hundreds of places of Roman Hispania and is routinely used to weigh competing proposals for the location of lost towns. That use needs a transformation to modern coordinates and an honest statement of how far off the result may be. We establish both on 98 towns selected by a conservative criterion: broad academic consensus on their identification and support from at least one of three lines of evidence (agreement with Roman itin...
  </details>

- **2026-12-10** — Michael D. Randle, Omar Concepción, Patrick Zellekens et al. — [Alloy Engineering of Chiral-Anomaly Transport Signatures into a Group-IV Semiconductor](http://arxiv.org/abs/2612.16474v1)
  <details><summary>📄 Abstract</summary>
  Integration of chiral transport phenomena into the CMOS platform underlying modern computation has the potential to transform information processing. However, transport signatures associated with the chiral-anomaly have remained confined largely to low-symmetry, difficult to process materials and have been essentially unexplored in conventional CMOS-compatible semiconductors. Here we show that dilute carbon alloying drives the group-IV semiconductor germanium-tin (GeSn) into a distinct magnetotr...
  </details>

- **2026-12-10** — Yumo Fan, Zhiyun Jiang, Zhenzhong Lan — [Lost in the Canvas: Suppress-Release Decoding Against Length-Induced Degeneration in Diffusion Language Models](http://arxiv.org/abs/2612.16437v1)
  <details><summary>📄 Abstract</summary>
  Diffusion language models (DLMs) generate text by iteratively denoising a masked sequence and committing tokens whose confidence exceeds a threshold. We find that, under confidence-based decoding, DLMs exhibit increasingly severe degeneration in open-ended generation as the maximum generation length grows. We attribute the failure modes to the token-commitment schedule: global decoding commits far-ahead tokens too early, causing premature termination, whereas blockwise decoding can delay effecti...
  </details>

- **2026-12-10** — Yu Liu, Zhuoying Li, Ian Miao et al. — [Multi-Scale Frequency Domain Learning for High-Frequency Trading via Hierarchical Reinforcement Learning](http://arxiv.org/abs/2612.16415v1)
  <details><summary>📄 Abstract</summary>
  High-frequency trading (HFT) is challenging due to abrupt regime shifts, strong non-stationarity, and noisy signals. Existing reinforcement learning methods often learn a single policy over heterogeneous market conditions and rely mainly on time-domain representations, limiting their ability to capture regime-dependent trading patterns. We propose MedalHFT, a hierarchical multi-agent reinforcement learning framework with multi-scale frequency-domain market observation and memory-augmented coordi...
  </details>

- **2026-12-10** — Shuyue Feng, Cedric Caremel, Shintaro Shiba et al. — [Linguistic and Orientation Anchoring: Diagnosing VLM Failures in Fine-Grained Visual Matching](http://arxiv.org/abs/2612.16273v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) excel across many multimodal tasks but still struggle with fine-grained visual comparison. Prior work attributes this weakness to linguistic anchoring: models map visual tokens to interpretable linguistic representations and reason in the linguistic space, potentially overlooking details that are difficult to verbalize. We first analyze frontier proprietary VLMs on paired matching. We select these latest and most capable models to determine whether the problem persi...
  </details>

- **2026-12-10** — Kyumin Kim, Dohae Lee, Hanul Baek et al. — [Splat2View: Learning Viewpoint Utility Fields for 3D Gaussian Splatting](http://arxiv.org/abs/2612.16209v1)
  <details><summary>📄 Abstract</summary>
  We propose Splat2View, which models viewpoint utility in a reconstructed 3D Gaussian Splatting (3DGS) scene as a continuous Viewpoint Utility Field (VUF). VUF combines view-dependent rendering reliability and object representativeness, extending 3DGS into a viewability-aware representation. Given an optimized 3DGS and a target specification, Splat2View infers the VUF in a feed-forward manner without requiring the training images or camera poses used for reconstruction. TraceNet predicts training...
  </details>

- **2026-12-10** — Yixin Wu, Haipeng Li, Jin Ning — [A novel Toulmin knowledge graph framework for addressing ill-posed problems in geology: controlled experimental evaluation](http://arxiv.org/abs/2612.16149v1)
  <details><summary>📄 Abstract</summary>
  Sedimentological interpretations are argumentative: a paper asserts that a facies association records a particular process, supports the assertion with field, core or experimental evidence, and often disagrees with earlier work. Literature search returns passages, not arguments, and a general-purpose language model asked the same question answers fluently while silently inventing or misattributing the underlying evidence, a failure mode familiar from hallucination studies (Ji et al., 2023). We b...
  </details>

- **2026-12-10** — Jingfeng Gou, Zhengyuan Cao, Chengrui Lu et al. — [Adaptive Memory-Augmented Large Multimodal Model for Unified Video Segmentation and Understanding](http://arxiv.org/abs/2612.16148v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models exhibit powerful open-ended reasoning for images and short videos. Yet for video segmentation and understanding, existing approaches mostly depend on instant observations or implicit temporal propagation within the backbone, failing to explicitly and efficiently leverage task-related historical visual cues. The limitation is aggravated under difficult conditions such as appearance shifts, occlusion, rapid motion and distracting objects. To mitigate this issue, we...
  </details>

- **2026-12-10** — Ke Chen, Kai Wang, Boning Xu et al. — [CUPA: Direct Uplift Learning with LLM Counterfactual Profiles for Advertiser Rebate Allocation](http://arxiv.org/abs/2612.16098v1)
  <details><summary>📄 Abstract</summary>
  Online platforms widely use incentives to influence user decisions, making uplift modeling key to identifying individuals whose behavior is most likely to change under an intervention. Existing studies mainly focus on consumer-facing promotions such as coupons, discounts, and cashback. In contrast, we study a less-explored advertiser-side incentive setting, where an advertising platform encourages advertisers to adopt budget-increase recommendations through pop-up reminders and conditional rebat...
  </details>

- **2026-12-10** — Drew Linsley, Grégoire Dhimoïla, Alekh Karkada Ashok et al. — [Recurrent Vision in Parallel: Spectral Convolutional State Space Models](http://arxiv.org/abs/2612.15938v1)
  <details><summary>📄 Abstract</summary>
  Brains and deep neural networks share the goal of building rich and robust visual representations but pursue it through different means. Cortical circuits route sensory signals through re-entrant feedback, refining their representations iteratively over time. Deep neural networks (DNNs), by contrast, refine theirs across layers of distinct parameters, in a single feedforward pass. This distinction becomes especially pronounced for high-dimensional signals like video, where capturing rich spatiot...
  </details>

- **2026-12-10** — Gayatri Deshmukh, Onkar Susladkar, Kiet A. Nguyen et al. — [VOLT: 3D Medical Foundation Model for Volumetric Latent Tokenization](http://arxiv.org/abs/2612.17316v1)
  <details><summary>📄 Abstract</summary>
  Medical foundation model (FM) development faces a critical trade-off between semantically aligned multimodal models constrained by paired data and scalable scan-only models with weaker clinical grounding, compounded by volumetric anisotropy and the scarcity of paired scan-text data. To bridge this gap, we introduce VOLT, a 3D medical FM for high-fidelity volumetric tokenization trained through a two-stage report-free pretraining strategy. Stage-1 learns robust through-plane priors through Depth ...
  </details>

- **2026-12-10** — Danial Shafaie, Masoud Sadeghian, Lazaros Liatsas et al. — [Deadline-Aware LLM-Assisted Task Offloading for Multi-access Edge Computing](http://arxiv.org/abs/2612.17007v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are emerging as flexible decision modules for complex orchestration tasks and have recently been applied to task offloading in Multi-access edge computing (MEC). However, their inference latency remains a major challenge in delay-constrained systems, where decisions must be generated before the controller deadline. This paper proposes a deadline-aware LLM-assisted task-offloading framework that explicitly incorporates controller response time into the MEC orchestrati...
  </details>


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 17 papers

- **2026-12-14** — Chandrahas Aroori, Kirah Sapong — [Weight-Space Programming Needs a Standard Library](http://arxiv.org/abs/2612.22773v1)
  <details><summary>📄 Abstract</summary>
  Autonomous coding agents fail at forward-pass-free Weight-Space Programming because modification requires edits on unobserved activations. We build wsp_toolkit, an open-source toolkit that provides primitives across five static-algebra families (contrast profiling, static weight forensics, surgical steering, hardware compilation, and preflight patch verification) for coding agents to consume via MCP, CLI, and Python SDK. Across 222 verified runs on 20 unmodified WeightBench tasks with Claude Hai...
  </details>

- **2026-12-14** — Richard A. Dubniczky, Lajos Balkányi, Tamás Bisztray et al. — [Behind The Assembly Line: Detecting LLM Authorship in Compiled Go Binaries](http://arxiv.org/abs/2612.22549v1)
  <details><summary>📄 Abstract</summary>
  Recent studies have shown that Large Language Models (LLMs) leave distinctive stylistic fingerprints in generated source code. However, little is known about how compilation affects these fingerprints and whether they remain identifiable in compiled binaries. In this paper, we investigate LLM authorship attribution in compiled Go binaries. We introduce LLM-GoAsm, a dataset of 5,000 compilable Go programs generated by five LLMs (GPT-5 Mini, Gemini 2.5 Flash, Grok Code Fast, Llama 4 Scout, and Qwe...
  </details>

- **2026-12-14** — Zhengqi Wang, Hao Liu, Shanshan You et al. — [A World-modelling Account of Long-term Theory of Mind in Humans and Machines](http://arxiv.org/abs/2612.22006v1)
  <details><summary>📄 Abstract</summary>
  Social coordination depends on tracking what others learn about the world and about one another. How accumulated social experience supports accurate and efficient judgements about other minds remains unclear. Here we investigate long-term theory of mind in people and language models across evolving social interactions. Even at a fixed order of attribution, language models are less accurate when they must combine more perspectives, and competing information further disrupts their judgements. By f...
  </details>

- **2026-12-14** — Daria Taniushkina, Alexander Kozhukhov, Sofya Savelyeva et al. — [A Literature-Derived, Process-Resolved Dataset of Steel Mechanical Properties with per-Value Provenance](http://arxiv.org/abs/2612.21805v1)
  <details><summary>📄 Abstract</summary>
  Data-driven design of steels depends on the link between chemical composition, processing and the resulting mechanical properties, yet openly reusable data resolving this link for individual material states are scarce. We present a dataset of 7,341 steel material states compiled from 945 open-access (CC~BY~4.0) articles published in Metals between 2015 and 2026. The dataset contains 18,663 printed values of nine mechanical properties. Every value is linked to its source DOI, its location in the ...
  </details>

- **2026-12-14** — Yongkang Yang, Yi Liu, Yangrong Hu et al. — [Round the Sink, Not the Basis: Learned Sink Rounding for Low-Bit LLM Quantization](http://arxiv.org/abs/2612.21533v1)
  <details><summary>📄 Abstract</summary>
  Post-training quantization (PTQ) is widely adopted to reduce the memory and inference cost of large language models (LLMs) at low bit widths. Although learned orthogonal rotations preserve low-bit accuracy far better than fixed Hadamard transforms, what these dense transformations actually learn remains poorly understood. Through bidirectional attribution across architectures, bit widths, and methods, we find that a global rotation acts primarily on a single nearly input-invariant position, the ...
  </details>

- **2026-12-14** — Hiuyi Cheng, Xudong Xie, Teng Yihua et al. — [Agentic-DocVQA: From Tool Use to Reliable and Evidence-Grounded DocVQA](http://arxiv.org/abs/2612.21446v1)
  <details><summary>📄 Abstract</summary>
  Document Visual Question Answering (DocVQA) requires multimodal large language models (MLLMs) to locate and reason over information distributed across document pages and heterogeneous visual elements, including text, tables, charts, and figures. Despite recent advances, complex DocVQA requires more than direct image interpretation: agents must identify relevant pages and regions, select tools to extract and process evidence, preserve the provenance of intermediate observations, and control execu...
  </details>

- **2026-12-14** — Alex Archebasov, Eason Chen, Ayush Sehgal et al. — [KC-Kit: Refining Knowledge Components with Testable Natural-Language Rules](http://arxiv.org/abs/2612.21287v1)
  <details><summary>📄 Abstract</summary>
  Fitting knowledge-component (KC) models to learning records reveals where students struggle. Human expertise is required to understand how these KC models label tasks with KCs, how to fix them when they fit data poorly, and how insights from these fixes can improve instruction. We test whether large language models (LLMs) can help. We present KC-Kit, an LLM agent that improves these models and writes plain-language rules explaining which tasks require each skill. It tests proposed changes for fi...
  </details>

- **2026-12-14** — Arya Akhavan, Diego Gomez, David Janz et al. — [Notes to self: Dissecting self-written memory in language model planning](http://arxiv.org/abs/2612.21278v1)
  <details><summary>📄 Abstract</summary>
  Deployed language models keep their weights fixed, and practical efforts to improve them across sequential tasks usually rely on hand-crafted memory harnesses or user-edited notes. A simpler aspiration is to let the model maintain its own notes freely between calls, testing the model's own capacity to improve rather than the harness designer's cleverness. Showing that self-written notes beat empty memory, however, conflates the prompt to write notes, carrying state across tasks, and benefiting f...
  </details>

- **2026-12-13** — Lang Liu, Minghui Lu, Xin Heng — [CircuitPERTURB: certifying circuit claims in LLMs beyond their prompt set](http://arxiv.org/abs/2612.20402v1)
  <details><summary>📄 Abstract</summary>
  Mechanistic interpretability explains LLM behavior through circuit claims, such as ``attention head 9.9 matters more than head 10.0''. Existing techniques give each component one importance score, measured on one prompt set. Yet on an LLM's real traffic, a different component can matter more. CircuitPERTURB checks a claim on every traffic mix the request logs allow. It certifies the claim, or abstains and names what to log next. With perturbation theory from quantum physics, it predicts how the ...
  </details>

- **2026-12-13** — Stefan Weigl-Bosker, Ryan Fanchiotti, Kristofer Gaudel et al. — [Raw Pointers, Refined: Agentic Verification of Unsafe Rust](http://arxiv.org/abs/2612.20917v1)
  <details><summary>📄 Abstract</summary>
  Rust shows that it is possible to build blisteringly quick systems software almost without sacrificing memory safety. Almost, because real-world Rust builds upon foundational crates that use unsafe raw-pointer operations which fall outside the purview of the Rust compiler. Endogenous verification, which starts with contracts that characterize the safe usage of low-level primitives and checks that the code built on top of them satisfies the contracts, is a classical remedy, but has historically b...
  </details>

- **2026-12-13** — Qi Lu, Shiyan Tong, Shujie Li et al. — [ResGraft: Two-Regime Residual-Write Attribution and Selective Grafting for Long-Video MLLMs](http://arxiv.org/abs/2612.20615v1)
  <details><summary>📄 Abstract</summary>
  Long-video multimodal large language models (MLLMs) incur severe prefill latency and memory overhead from dense visual token sequences. Existing compressors face coupled trade-offs: entry pruning drops early visual cues, late pruning retains full sequences across most layers with millions of added parameters, hard pruning loses fine details resisting language priors, and ungated merging injects distractors. We propose ResGraft, a unified two-regime framework aligning compression with early spati...
  </details>

- **2026-12-13** — AmirAli Hosseini Abrishami, Sadegh Dorri Nogoorani — [Policy-Gated Verifiable Inference for GraphRAG](http://arxiv.org/abs/2612.20492v1)
  <details><summary>📄 Abstract</summary>
  Deploying retrieval-augmented generation (RAG) in high-risk, audit-critical environments requires verifiable evidence provenance and immutable state. Standard textual citations provide surface-level attribution but fail to cryptographically bind responses to query-time retrieval state or guarantee temporal integrity. We present a GraphRAG architecture that pairs each served response with a digitally signed Verifiable Inference Receipt. Canonically serialized receipts capture retrieval state (que...
  </details>

- **2026-12-13** — Shuhe Wang, Yulia Otmakhova, Jey Han Lau et al. — [One Concept, Three Vectors: How the Contrast Format Shapes Activation Steering](http://arxiv.org/abs/2612.20485v1)
  <details><summary>📄 Abstract</summary>
  A steering vector is as good as the contrastive prompts it is constructed from, but how those prompts are designed is rarely treated as a choice in its own right. We compare three contrast formats on the same source-target concept pairs: multiple-choice questions (MCQ), which varies a committed answer label; the Hangman format, which varies a list of related words; and Winograd-style contrasts, which we introduce, where the two prompts differ only in one event-structural variable such as the age...
  </details>

- **2026-12-12** — Pal Varga, David Carrascal, Jaime Galan-Jimenez et al. — [Beyond the AI-Written Paper: Lessons for Responsible Research from an AI-Only Conference Track](http://arxiv.org/abs/2612.20152v1)
  <details><summary>📄 Abstract</summary>
  The usual question about artificial intelligence (AI) in research is whether it can write a publishable paper. This article asks a different one: once AI systems both write and review papers, what must humans still do to keep research responsible? We answer from inside an experiment. The 22nd International Conference on Network and Service Management (CNSM 2026) ran an experimental track in which large language model (LLM) agents generated complete papers under human "Research Directors", three ...
  </details>

- **2026-12-12** — Md Wasiul Haque, Sagar Dasgupta, Mizanur Rahman et al. — [Are We Testing the Target or the Stub? A Study of LLM-Generated Fuzz Harnesses for Autonomous Driving Software Stack](http://arxiv.org/abs/2612.19864v1)
  <details><summary>📄 Abstract</summary>
  Fuzz testing relies on harnesses that connect generated inputs to the software under test. Large language models (LLMs) increasingly automate harness generation and compiler-guided repair, but successful compilation does not guarantee that the resulting harness exercises its intended target. Repairs may satisfy build requirements while introducing incomplete artifacts or substituting locally defined code for the original implementation. These failures raise a question about target fidelity: whet...
  </details>

- **2026-12-10** — Matteo Fischetti — [Consensus-Gated Lateral Prompting for Mathematical Discovery](http://arxiv.org/abs/2612.17067v1)
  <details><summary>📄 Abstract</summary>
  Frontier LLMs can execute deep mathematical reasoning, yet routinely become trapped in familiar "idea basins." We present Consensus-Gated Lateral Prompting (CG-Lateral), a reproducible black-box multi-agent protocol separating two complementary layers: (i) verification-disciplined orchestration combining parallel waves, counterexample-only auditing, hard answer quarantine vs. conditional framing tabu memory, and--for open conjectures--a cumulative certified ledger with parallel cross-family dual...
  </details>

- **2026-12-10** — Sai Yashwant, Siddhartha Jain, Lori Srivastava et al. — [Taxonomy-Augmented Synthetic Training Improves Dense Candidate-Job Retrieval: An ESCO Fine-Tuning Study with Multi-Judge LLM Evaluation](http://arxiv.org/abs/2612.17026v1)
  <details><summary>📄 Abstract</summary>
  We compare ESCO-augmented Cached-MNRL fine-tuning with the Source encoder from our companion study on semantic candidate-job matching. Source is that study's iteration-3 MNRL EmbeddingGemma checkpoint, trained on 110,483 North American applicant-tracking positives. We append 100,000 synthetic job-resume positives generated by GPT-5-mini (temperature $0$) from sampled ESCO occupation and skill attributes and filtered by six rule-based quality gates, yielding 200,099 training pairs. Starting from ...
  </details>


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 2 papers

- **2026-12-10** — Ziyao Liu, Yu Jiang, Kwok-Yan Lam — [Delivering the Right to Be Forgotten under GDPR: The Promise and Limits of Machine Unlearning](http://arxiv.org/abs/2612.16801v1)
  <details><summary>📄 Abstract</summary>
  The RTBF under GDPR, which allows individuals to have their personal data erased, poses significant challenges for AI models, especially LLMs, which can memorize training data in their parameters. Machine unlearning offers a promising way to address these challenges. We examine its practical limits and identify priorities for data protection.
  </details>

- **2026-12-10** — Ashutosh Ranjan, Vivek Srivastava, Shirish Karande et al. — [UnWSP: Discovering Concept Unlearning Interventions through Weight-Space Programming](http://arxiv.org/abs/2612.16657v1)
  <details><summary>📄 Abstract</summary>
  Concept unlearning in text-to-image diffusion models requires identifying where to intervene and how to modify the model while preserving non-target capabilities. Existing approaches encode these decisions in human-designed editing algorithms. We investigate whether large language models (LLMs) can autonomously discover such interventions through weight-space programming. We introduce UnWSP, a gradient-free framework in which an Editor constructs executable weight-editing programs and a Tester p...
  </details>


### 📂 agent-safety
*Agent 安全框架 / Agent Safety Frameworks* — 2 papers

- **2026-12-14** — Zifei Shan, Yao Zhou, Haolin Yan et al. — [AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle](http://arxiv.org/abs/2612.22634v1)
  <details><summary>📄 Abstract</summary>
  Agentic systems make numerous local decisions throughout execution, such as skill selection, memory relevance, rubric grading, response verification, and safety checks. The rise of System-One decision models opens new opportunities for agents in both efficiency and effectiveness, but an agent-native benchmark spanning this entire lifecycle is missing. We present AS1Bench, a benchmark organized around the agent lifecycle with a common interface. The benchmark contains 15,696 text items across 8 d...
  </details>

- **2026-12-12** — Yue Guo, Harish Karthikeyan, Leo de Castro et al. — [AuTHENA: Verifiable Identity, Delegation, and Mandates for Autonomous AI Agents](http://arxiv.org/abs/2612.19981v1)
  <details><summary>📄 Abstract</summary>
  AI agents increasingly act on users' behalf. They access accounts, make purchases, and spawn sub-agents. Yet deployed systems commonly hand agents the user's full credentials. That leaves no way to tell user actions from agent actions, to limit what an agent may do, or to prove that a human approved a consequential action. Current proposals and standards, including Amazon AgentCore and the Personal Agent Protocol (PAP, also known as Poppy) introduced by Sierra AI and Meta, do not fully address t...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 5 papers

- **2026-12-14** — Yuna Park, Seunggeun Lee, Heejin Kim — [SCOPE: LLM-Driven Scenario Simulation for AI Impact Assessment](http://arxiv.org/abs/2612.21973v1)
  <details><summary>📄 Abstract</summary>
  AI Impact Assessment (AIIA) has become central to trustworthy AI governance, yet remains difficult to operationalize at scale. We introduce SCOPE, an LLM-assisted framework for scenario-based AIIA that integrates document reasoning, taxonomy-grounded event generation, simulation, and criteria-based impact reporting. Rather than generating assessments directly from source materials describing the AI system, SCOPE simulates how events arising within an AI system's workflow can propagate through op...
  </details>

- **2026-12-14** — Nora Würz, Steffen Popp, Timo Schmid — [Can a model pretrained on synthetic data accurately estimate statistics for places that surveys barely reach?](http://arxiv.org/abs/2612.21724v1)
  <details><summary>📄 Abstract</summary>
  Demand for indicators broken down by region and population group is growing, yet the finer the breakdown, the fewer survey respondents each group contains. Small area estimation responds with mixed models that are tailored to each application and pool information across groups through area-specific random effects. Tabular foundation models, such as TabPFN, offer a different route: their assumptions are learned once from millions of synthetic datasets and applied to new data without fitting a mod...
  </details>

- **2026-12-10** — Asim Kaymak, Enes Ozelbas, Ali Can Karaca — [From Change Captions to Semantic Tags: Multi-Task Change Understanding in Remote Sensing](http://arxiv.org/abs/2612.16338v1)
  <details><summary>📄 Abstract</summary>
  Remote sensing change captions describe temporal differences in natural language, but variations in terminology make their semantic content difficult to compare across datasets. We develop a language-model-assisted caption-to-tag procedure that extracts evidence from reference captions and applies two taxonomy mappings to produce multi-label targets for objects, attributes, and events, with masks for unavailable attributes. The resulting LEVIR-C2T, SECOND-C2T, and WHU-C2T datasets are combined i...
  </details>

- **2026-12-10** — Rafsun Sheikh, Shah J Miah — [Digital Transformation of Blockchain Technology Through Design Science Research in Information Systems](http://arxiv.org/abs/2612.16180v1)
  <details><summary>📄 Abstract</summary>
  Purpose: Blockchain Technology (BT) is rapidly disrupting Information Systems (IS), yet the full scope of this digital transformation remains fragmented across the literature. Traditional manual reviews struggle to capture the breadth of this spread. This study aims to reveal the semantic landscape of BT-oriented Design Science Research (DSR) and identify the key drivers, value propositions, and barriers influencing modern IS design. Design/methodology/approach: To generate new knowledge on BT a...
  </details>

- **2026-12-10** — Haoyang Yan, Zengyang Shao, Yuan Bai et al. — [EpiParamAgent: Automating Systematic Reviews of Epidemiological Parameters](http://arxiv.org/abs/2612.16120v1)
  <details><summary>📄 Abstract</summary>
  Timely estimates of epidemiological parameters, such as serial interval and reproduction number, are critical for informing public health decisions, particularly during disease outbreaks. However, systematic reviews used to synthesize these parameters remain labor-intensive and time-consuming. Here, we developed EpiParamAgent, a large language model (LLM)-based agent that automates the systematic review workflow from a user-specified Boolean query to final parameter estimation, without human int...
  </details>


### 📂 other
*其他安全相关 / Other Security-Related* — 219 papers

- **2026-12-14** — Tianchen Ma, Xuli Chen, Zisheng Gong et al. — [PI-DANN: Physics-Informed Domain-Adversarial Networks for Zero-Shot Cross-Domain Wi-Fi Sensing](http://arxiv.org/abs/2612.22668v1)
  <details><summary>📄 Abstract</summary>
  Device-free human activity recognition (HAR) via Wi-Fi Channel State Information (CSI) is fundamentally restricted by domain shift. Traditional Unsupervised Domain Adaptation (UDA) and state-of-the-art statistical models suffer from a fatal Semantic Feature Stripping flaw: in the aggressive attempt to scrub dominant spatial multipath noise, the networks inadvertently eradicate the weak, motion-induced Doppler semantics. To overcome this, we propose a Physics-Informed Domain-Adversarial Neural Ne...
  </details>

- **2026-12-14** — Yuqing Yang, Wang Bill Zhu, Xinyue Cui et al. — [Did Your Agent Tell You? Evaluating Deviation Disclosure in LLM Agents](http://arxiv.org/abs/2612.21511v1)
  <details><summary>📄 Abstract</summary>
  Users who hand a task to an LLM-based agent often depend on its final message to learn how the work went. We ask whether this message discloses the agent's deviations, anything it does that the user would not expect and that could lead them to the wrong decisions if they are not told. We introduce FIDA-Bench, a benchmark of 260 realistic agentic tasks, 152 easy and 108 challenging. We adapt them from existing benchmarks to make deviations more likely, and build the challenging ones adversarially...
  </details>

- **2026-12-14** — Muhammad Salman Al Farisi, Tian Huat Tan — [Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory](http://arxiv.org/abs/2612.21492v1)
  <details><summary>📄 Abstract</summary>
  Long-term memory is now standard for LLM agents, but current systems cannot reliably erase requested facts. Deleting records that explicitly state a target fact fails because memory stores redundant, inferentially connected information: removed values can still be deduced from leftover related memories. We frame forgetting a fact as cutting every derivation route that reconstructs it, so the smallest deletion cutting them all is a minimum hitting set over those routes. We introduce Uproot, a bla...
  </details>

- **2026-12-14** — Sahel Sharifymoghaddam, Jimmy Lin — [BlitzRank++ with Decision Models: Effective Reranking at Lower Cost](http://arxiv.org/abs/2612.22833v1)
  <details><summary>📄 Abstract</summary>
  Decision models such as Jev return probabilities over explicit answer options, allowing retrieved candidates to be judged through relevance grades or direct choices. We show that these models are effective and efficient rerankers out of the box, without taskspecific fine-tuning. Across TREC DL, BEIR, BRIGHT, and Mr. TyDi, the cheapest tested decision model, pplx-decider, exceeds Cohere Rerank 5 Pro and Voyage rerank-3, two hosted pointwise rerankers from fall 2026, by 1.8 and 0.6 points in four-...
  </details>

- **2026-12-14** — Yikang Yue, Yuqi Xue, Chen Wang et al. — [Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading](http://arxiv.org/abs/2612.22688v1)
  <details><summary>📄 Abstract</summary>
  Long-context LLM inference rapidly exhausts GPU memory capacity as the KV cache grows with sequence length. While KV cache offloading can expand GPU memory capacity using host memory (i.e., hierarchical KV caching), the host-GPU interconnect bandwidth is the bottleneck. To overcome this, existing offloading systems propose to reduce the KV cache loading traffic via lossy sparsity or quantization. However, this can significantly hurt token generation quality.   In this paper, we present Coda, an ...
  </details>

- **2026-12-14** — Yunkai Chai, Jiasong Han, Tong Zhu et al. — [DeltaLoop: Controlling Residual Writes in Looped Transformers](http://arxiv.org/abs/2612.22671v1)
  <details><summary>📄 Abstract</summary>
  Looped Transformers increase effective depth without adding parameters by reusing the same layers across multiple passes over a shared residual stream. Recent residual designs allow layers to selectively read earlier representations, yet leave the direction and magnitude of the updates they write unconstrained. Under weight sharing, we find that repeated passes through the same attention layers produce highly aligned updates. When combined with selective residual routing, these updates exhibit s...
  </details>

- **2026-12-14** — Zheng Jiang, Dongyu Chen, Rui Zhu et al. — [4DCodeArena: Benchmarking Coding Agents for Executable 4D World Modeling](http://arxiv.org/abs/2612.22564v1)
  <details><summary>📄 Abstract</summary>
  Coding agents can now write executable programs that synthesize three-dimensional scenes and animations. Visually grounded 4D world modeling, however, demands more than matching a single view or scripting a detached motion: an agent must reconstruct an observed 3D scene and then evolve that same world toward a new goal. A scene that looks right from the opening camera can fall apart once motion begins, and an animation that reaches its target can still contradict the observed structure or its ow...
  </details>

- **2026-12-14** — Davide Risi, Cristian Brugnara, Manas Mejari et al. — [Agentic Controller Design from Quantitative and Natural-Language Feedback](http://arxiv.org/abs/2612.22550v1)
  <details><summary>📄 Abstract</summary>
  Desired closed-loop behaviours are often easier to describe in words than to encode in a scalar cost function. For example, a driver may want a vehicle to overtake earlier without making the manoeuvre too aggressive, while a drone operator may accept longer arrival times in exchange for smoother trajectories and more reliable settling. We present ACTA (Autonomous Controller Tuning Agent), a framework in which a human expresses such preferences in natural language and a coding agent based on a la...
  </details>

- **2026-12-14** — Lei Zhang, Di Wang, Yi Wu et al. — [Reconstructing Corporate Climate Disclosure Scores from Public Rules and Coarse Labels](http://arxiv.org/abs/2612.22546v1)
  <details><summary>📄 Abstract</summary>
  Carbon Disclosure Project (CDP) operates the world's largest corporate environmental disclosure system, and its climate scores, which assess self-reported disclosures and climate management practices, inform investment and procurement decisions. Each score involves hundreds of interdependent criteria across four ordered levels. Automating this process presents two challenges: 1) fine-grained public scoring rules are paired with coarse company-level supervision, with no intermediate scoring outco...
  </details>

- **2026-12-14** — David Blincoe, Oriane Cavrois, Yuqing Zhang et al. — [Evaluating and Improving Search Relevance in Two-sided Marketplaces with Human-Aligned Multimodal LLMs](http://arxiv.org/abs/2612.22527v1)
  <details><summary>📄 Abstract</summary>
  Search relevance in large e-commerce marketplaces is difficult to optimize using engagement signals alone: clicks and purchases are sparse, delayed, and biased toward popular or highly exposed items, while semantic relevance is often subjective and multimodal. We present an end-to-end, production-deployed system for improving search relevance in Etsy's two-sided marketplace using human-aligned multimodal large language models (LLMs). We first align an LLM annotator to expert relevance judgments ...
  </details>

- **2026-12-14** — Xiang Lin, Chong Feng, Jiu Sha et al. — [SpaceSlot: Source-Aware Perception and Language Reasoning for Dynamic Binaural Scenes](http://arxiv.org/abs/2612.22501v1)
  <details><summary>📄 Abstract</summary>
  Recent spatial audio-language models have begun to address dynamic scenes, yet grounding language in source-level spatial structure remains difficult when multiple sources move and overlap over time. Existing datasets provide limited support for reasoning over binaural scenes with source-level trajectories over azimuth, elevation, and distance, together with concurrently moving sources. Moreover, latent scene features leave source correspondence implicit, whereas relying only on explicit predict...
  </details>

- **2026-12-14** — Yue He, Huangwei Chen, Zuyi Long et al. — [RxMAS: An Evidence-Driven Multi-Agent System for Traceable Medication Recommendation](http://arxiv.org/abs/2612.22478v1)
  <details><summary>📄 Abstract</summary>
  Medication recommendation is an important task in clinical decision support, aiming to identify a safe medication set for the target visit. Existing methods have improved predictive performance and medical reasoning. However, most methods still provide limited traceable evidence for specific medication choices and make little distinction among different medication needs. To address these limitations, we propose RxMAS, an evidence-driven multi-agent system for traceable medication recommendation....
  </details>

- **2026-12-14** — Vlad C. Andrei, Aladin Djuhera, Xinyang Li et al. — [Predict, Reconcile, Direct: Three Skills for Digital-Twin Enabled Agentic 6G Base Stations](http://arxiv.org/abs/2612.22426v1)
  <details><summary>📄 Abstract</summary>
  Mobile network standardization fixes technologies and use cases a decade before the market can respond. Millimeter wave and URLLC show the result, since both were standardized and built, but not adopted by the industries they targeted. Integrated Sensing and Communications, site-specific Digital Twins, and agentic AI now allow a different process, in which the standard fixes a compact base and everything above it stays adaptable. We show how. We model the Base Station as an agent that acts over ...
  </details>

- **2026-12-14** — Yeqing Qiu, Ye Xue, Akang Wang et al. — [Lifted Geometry-Aligned GNNs for Max-k-Cut](http://arxiv.org/abs/2612.22340v1)
  <details><summary>📄 Abstract</summary>
  Max-$k$-Cut is a fundamental NP-hard combinatorial optimization problem. Although learning methods have shown promise, generic architectures often overlook the underlying problem geometry, potentially limiting generalization, while some approaches require costly instance-specific adaptation at inference. In this paper, we introduce a family of KL divergences with node-specific weights for probability simplex relaxation, capturing node heterogeneity in the objective while respecting the simplex c...
  </details>

- **2026-12-14** — Yueyang Feng, Qiyuan Zhao, Dipesh Kafle et al. — [Efficient Multi-modal Verification of Distributed Protocols](http://arxiv.org/abs/2612.22330v1)
  <details><summary>📄 Abstract</summary>
  Formally verifying distributed protocols has traditionally required months of expert effort. Large language models (LLMs) have accelerated this process, but existing protocol verifiers limit what they can do: on large protocols, these verifiers give slow and inconclusive feedback on candidate inductive invariants, and proofs that need mathematical reasoning are beyond the reach of their SMT solvers.   We address these challenges with a multi-modal verifier, which combines dynamic validation and ...
  </details>

- **2026-12-14** — Sheng Xiang, Zihe Wei, Longbin Lai et al. — [Plan Before You Deploy: Simulating KV-Cache Management in LLM Serving](http://arxiv.org/abs/2612.22271v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) serving deployments jointly involve scheduling, parallelism, KV cache management, and speculation, with optimal settings sensitive to workload, hardware, and HBM KV spilling. Empirical tuning demands long-term dedicated cluster reservations, while existing simulators suffer from fundamental computation-model mismatches: operator-level methods sum isolated operator latencies even though production engines fuse kernels into CUDA graph launches, and coarse-grained serving...
  </details>

- **2026-12-14** — Xinwu Ye, Ziyang Cheng, Yuqi Guo et al. — [VitaKernels: Unlocking Hidden Speedups in Scientific AI via Agentic GPU Kernel Optimization](http://arxiv.org/abs/2612.22237v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) has enabled major scientific discoveries across disciplines, driven by billion-parameter domain models and high-throughput inference pipelines. However, existing acceleration efforts focus mainly on non-neural stages, such as homology search, or on model approximations that alter the learned computation and risk accuracy trade-offs. Model-intrinsic GPU kernel optimization offers an AI-native, accuracy-preserving route to faster scientific computing, but has received ...
  </details>

- **2026-12-14** — Fanyu Wang, Chetan Arora, Yonghui Liu et al. — [Requirements as Oracle: Agentic Exploration over Simulated Software for Acceptance Test Generation](http://arxiv.org/abs/2612.22161v1)
  <details><summary>📄 Abstract</summary>
  Acceptance testing checks whether software behaves as its stakeholders intended and, like any testing, needs an oracle: a trustworthy reference for correct behaviour. For acceptance testing, this oracle is the requirements and design, not the implementation, because the implementation is the artifact under test, and consulting its behaviour during generation can turn a defect into the expected result. Lacking this signal, single-pass LLM generators produce generic steps that miss requirements-sp...
  </details>

- **2026-12-14** — Huy Hoang Le, Kim-Anh Nguyen, Guang Lin — [Tail-Matched Structure-Preserving Neural Operators for Lévy-Fokker-Planck Equations](http://arxiv.org/abs/2612.22098v1)
  <details><summary>📄 Abstract</summary>
  Learning probability-density operators for Lévy-Fokker-Planck equations presents a fundamental challenge because probability conservation alone cannot ensure accurate tail representation, while conventional nonlocal residual estimators suffer from rapidly increasing relative variance in extreme regions. We develop a tail-matched structure-preserving neural operator framework that jointly addresses these limitations. We establish the asymptotic limitations of truncated and distributionally mismat...
  </details>

- **2026-12-14** — Haoqi Wang, Yujie Cui, Bo Li — [Same Function, Different Edits: Gauge-Invariant Model Editing for SwiGLU Language Models](http://arxiv.org/abs/2612.22004v1)
  <details><summary>📄 Abstract</summary>
  Post-training quantization (PTQ) pipelines such as SmoothQuant and AWQ--and paired-channel SmoothQuant-style migrations--rescale SwiGLU channels without changing the function a language model computes. Yet standard constrained editors using null-space projection or curvature damping produce sharply different updates and substantially larger fluency drift on functionally identical checkpoints before and after rescaling. Tracing this fragility to a mismatch between Euclidean coordinates and SwiGLU...
  </details>

- **2026-12-14** — Qimiao Gao, Zhiyu Fan, Zaizhu Han et al. — [Aphasia-informed lesions and relearning in large language models](http://arxiv.org/abs/2612.21873v1)
  <details><summary>📄 Abstract</summary>
  Language can recover after brain injury even when damage persists, but the mechanisms supporting recovery are difficult to isolate. We developed a patient-informed computational framework to investigate language impairment and relearning in large language models. Adaptation to picture descriptions from people with Broca's and Wernicke's aphasia revealed distinct patterns across three architectures, with changes concentrated in earlier versus later decoder layers. Targeted perturbations of decode...
  </details>

- **2026-12-14** — Xianyang Liu, Shangding Gu — [RSI-Drift: Do Recursively Self-Improving Agents Evolve in the Right Direction When the World Changes?](http://arxiv.org/abs/2612.21771v1)
  <details><summary>📄 Abstract</summary>
  Agents based on large language models (LLMs) have achieved strong results on long-horizon tasks, and recursive self-improvement goes further: agents refine not only their skills and experience but also the very mechanism that produces these improvements. Existing benchmarks, however, evaluate this ability in fixed environments, leaving a key question open: when the environment changes silently, does recursive self-improvement still move the agent in the right direction? We propose RSI-Drift, a u...
  </details>

- **2026-12-14** — Shuhan Dong, Ruotong Xu, Zhenyu Li — [Decoupling Question Selection from Coordinate Decoding in Language-Based 3D Localization](http://arxiv.org/abs/2612.21687v1)
  <details><summary>📄 Abstract</summary>
  In language-based 3D localization, returning the center of the correct map cell often suffices for a hit. This shortcut and differences in how systems decode coordinates from answers make it difficult to assess the value of follow-up questions. To isolate the contribution of question selection, we hold retrieval fixed, replay identical dialogues across decoders, and compare questioning policies with a shared Bayesian decoder. We propose Val-Gated C2F, a coarse-to-fine policy that first maximizes...
  </details>

- **2026-12-14** — Jonghan Lim, Shih-Jie Shih, Jiabao Zhao et al. — [A Neuro-Symbolic Architecture for Safe and Feasible Self-Recovery in Multi-Agent Manufacturing Systems](http://arxiv.org/abs/2612.21679v1)
  <details><summary>📄 Abstract</summary>
  With the growing demand for individualized products, manufacturers face a wider range of product requirements and operating conditions on the shop floor. This variety makes disruptions more challenging to anticipate and limits the use of predefined recovery plans. Multi-agent manufacturing systems, where software agents coordinate production tasks, offer flexibility by reassigning work among available resources. However, their recovery plans remain bounded by the actions defined in the plant mod...
  </details>

- **2026-12-14** — Yifan Cheng, Shijia Liao, Jiahua Liu et al. — [Fish Audio Realtime1-Mini Technical Report](http://arxiv.org/abs/2612.21664v1)
  <details><summary>📄 Abstract</summary>
  We present Fish Audio Realtime1-Mini, the speech-in, text-out reasoning model behind Fish Audio's full-duplex real-time voice agent. It pairs a causal streaming audio encoder with Realtime1-Mini-Thinker, a 35B-A3B hybrid linear-attention mixture-of-experts language model that reasons in an explicit thinking block before it replies or calls a tool. We convert a pre-trained non-causal audio encoder into a causal one, so that audio can be encoded as it arrives and never has to be encoded again, the...
  </details>

- **2026-12-14** — Hao-Ning Wu, Yuesheng Xu — [A compressed spherical-harmonic Galerkin method for boundary integral equations on 3D surfaces](http://arxiv.org/abs/2612.21611v1)
  <details><summary>📄 Abstract</summary>
  This paper develops a compressed spherical-harmonic Galerkin method for boundary integral equations arising from the interior Dirichlet problem for the Laplace equation on smooth star-shaped surfaces in $\mathbb{R}^3$. Discretizing the transformed integral equation on the unit sphere $\mathbb{S}^2$ via spherical-harmonic Galerkin yields a generally dense matrix requiring $\mathcal{O}(M^2)$ storage for $M=(n+1)^2$ unknowns up to degree $n$. For real-analytic radial parametrizations, target-center...
  </details>

- **2026-12-14** — Yifan Sui, Hao Wang, Ziyuan Wang et al. — [ChronoServe: High-Throughput Serving for Block-Diffusion Large Language Models](http://arxiv.org/abs/2612.21600v1)
  <details><summary>📄 Abstract</summary>
  Block-diffusion large language models (dLLMs) generate text in fixed-size blocks whose denoising steps vary dynamically with token predictability. Because requests cross block boundaries far more often than they arrive or complete, serving engines that couple block transitions to an autoregressive per-step host scheduler face a dilemma. Isolating prompt rounds or locking batches to the slowest block wastes GPU compute. Rescheduling after every step instead stalls the GPU behind unhideable CPU sc...
  </details>

- **2026-12-14** — Raphael Schwalb, Duleesha Gunaratne, Lucas Cooper et al. — [A Controlled Evaluation of Memory Architectures for Embodied Long-Horizon Planning](http://arxiv.org/abs/2612.21549v1)
  <details><summary>📄 Abstract</summary>
  Memory lets an embodied agent that plans with a language model reuse what it learned in earlier tasks. Many memory designs exist, but each has been evaluated with its own agent, model, prompts and tasks, so the effect of the memory itself is hard to isolate. We present an evaluation framework in which only the memory architecture varies, and use it to compare a knowledge graph, a procedural memory and HomeWiki, a structured LLM wiki memory that we propose, on household tasks in text-based ALFWor...
  </details>

- **2026-12-14** — Yue Xu, Xiaoyu Qin, Sihan Zhao et al. — [ENCOUNTER: Simulating Situated Social Interaction for VLM Agents](http://arxiv.org/abs/2612.21536v1)
  <details><summary>📄 Abstract</summary>
  Progress in interactive agents depends on environments that provide diverse situations at scale and expose action consequences at task-relevant granularity. For situated social interaction, this calls for a combination of controllable situation coverage, fine-grained multimodal interaction, and attributable social consequences that existing environments do not yet provide. We present ENCOUNTER, a simulator that places Vision-Language Model agents in controllably generated embodied social situati...
  </details>

- **2026-12-14** — Haotian Xiang, Heng Zhang, Qin Lu — [RACER: Role-Aligned Construction for Exploration Rules in LLM Agents](http://arxiv.org/abs/2612.21493v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have been adapted to sequential decision-making through prompting, reflection, and in-context learning, yet these mechanisms do not reliably produce the efficient exploration that RL demands. A recent algorithm-first approach implements Posterior Sampling for Reinforcement Learning (PSRL) with LLMs, but by realizing all three of its steps (namely, posterior update, sampling, and planning) as free-form generation, it conflates subroutines with distinct computational d...
  </details>

- **2026-12-14** — Luoyin Zhao, Sri Arjun Senthil, Raye Chen-Hua Yeow — [Swarm Robotics through Distributed Swarm Cognition](http://arxiv.org/abs/2612.21433v1)
  <details><summary>📄 Abstract</summary>
  Robot swarms increasingly combine distributed perception, decision making, and learning, yet how these capabilities interact to generate collective cognition remains insufficiently articulated. This work proposes distributed swarm cognition as a unifying perspective, defined as the collective acquisition, integration, transformation, and use of information through interactions among embodied robots. The proposed architecture integrates environmental and embodiment boundary conditions, a recurren...
  </details>

- **2026-12-14** — Yuxiang Wang, Haonan Wang, Haozhe Feng et al. — [Subtext: Condensing and Serving Knowledge for Data Agents at Tencent WeData](http://arxiv.org/abs/2612.21432v1)
  <details><summary>📄 Abstract</summary>
  At Tencent, we deploy data agents that use large language models (LLMs) to interpret natural language queries, autonomously retrieve, analyze, and process data in the enterprise data warehouse, and directly generate business insights. However, enterprise data rarely makes explicit the business semantics and metric conventions required for an LLM to map an underspecified query to the appropriate tables, columns, and computation logics. We present Subtext, an AI-native knowledge base for data agen...
  </details>

- **2026-12-14** — Haoyuan Xu, Xinyan Ma, Xiaohan Wang et al. — [ST-DAG: Verified State-Transition DAG for Efficient Agentic Reinforcement Learning Rollouts](http://arxiv.org/abs/2612.21412v1)
  <details><summary>📄 Abstract</summary>
  Execution of stateful tools across multiple rollouts for the same task is a major serving cost in agentic reinforcement learning (RL). Existing caching methods either restrict reuse to stateless calls or require identical tool-call histories, missing reuse opportunities when different histories reach equivalent tool-relevant states. We present ST-DAG, a tool-serving system that accelerates agentic RL rollouts by organizing sibling rollouts into a shared directed acyclic graph of verified state t...
  </details>

- **2026-12-14** — Hyunjoo Cho, Younghee Jeong, Mohamed Khattab et al. — [Combining Linguistic Priors and Semantic Constraints for Low-Resource Swahili Speech Recognition](http://arxiv.org/abs/2612.21339v1)
  <details><summary>📄 Abstract</summary>
  Low-resource Automatic Speech Recognition (ASR) remains a significant challenge due to the limited availability of annotated speech data and high acoustic variability. In this study, we fine-tune a pre-trained multilingual XLSR-53 model on Swahili Mozilla Common Voice. On continuous read speech (Swahili Bible), decoding with a 5-gram KenLM language model as a linguistic prior reduces Word Error Rate (WER) by 34% relative to greedy decoding (31.79% to 20.98%). The same language model degrades per...
  </details>

- **2026-12-14** —  Vidi Team, Dawei Du, Duoyun Zhou et al. — [Vidi3: Toward Fine-grained Perception for Video Understanding and Creation](http://arxiv.org/abs/2612.21337v1)
  <details><summary>📄 Abstract</summary>
  Recent frontier models can plan, use tools, and execute complex workflows, but their fine-grained spatio-temporal perception of video remains limited. We introduce Vidi3 for video understanding and creation, centered on video parsing (VP): converting raw video into structured audiovisual representations, including identity-consistent tracklets for person and non-person objects, shot boundaries and summaries, and speaker-attributed, time-aligned transcripts produced through diarization and automa...
  </details>

- **2026-12-14** — Lee Cohen, Connie Hong, Sigal Oren — [Trust-Aware Recommenders in Multi-Armed Bandits](http://arxiv.org/abs/2612.21285v1)
  <details><summary>📄 Abstract</summary>
  Many settings involve repeated interaction between a human and an AI agent, in which the AI recommends actions and the human decides whether to follow them. Prior work has studied how the AI should adapt its recommendations to the human's learning process. We focus on another central component of this interaction: trust. We introduce a multi-armed bandit model in which a human follows recommendations with a probability determined by their trust, which evolves according to the outcomes of past re...
  </details>

- **2026-12-14** — Zvi Bern, Radu Roiban, Michael S. Ruf et al. — [Binary Black Hole Dynamics at Fifth Order in Newton's Constant](http://arxiv.org/abs/2612.21281v1)
  <details><summary>📄 Abstract</summary>
  We present the complete impulse at the fifth post-Minkowskian order, including both conservative and dissipative contributions, thereby determining the scattering angle and total radiated energy in relativistic nonspinning black-hole encounters to $O(G^5)$. We use an efficient integration-by-parts algorithm, incorporating insights from computational algebraic geometry and machine learning. This algorithm aligns well with relativistic worldline methods and allows us to overcome one of the main ob...
  </details>

- **2026-12-14** — Wenxuan Hu, Zhiguo Zeng — [Don't Retrain, Re-Frame: Kinematic Re-Anchoring as a Geometric Interface for Spatial Generalization of Frozen VLAs](http://arxiv.org/abs/2612.22954v1)
  <details><summary>📄 Abstract</summary>
  Dual-system robot architectures pair a slow planner (System 2) that knows what to manipulate and where it is with a fast vision-language-action (VLA) policy (System 1) that knows how. VLAs fine-tuned from a few demonstrations fail when an object is moved from its demonstrated position, yet current interfaces carry no coordinate frame, require training the low-level policy, or take the skill away from it. We propose a geometric interface. Once per episode, System 2 sends the identities of the gra...
  </details>

- **2026-12-14** — Yuanzhe Ni, Zhangzheng Tu, Yao Mu — [PRIORA: Integrating Multimodal Reasoning and Learned Action Priors for Generalist Robot Manipulation](http://arxiv.org/abs/2612.22936v1)
  <details><summary>📄 Abstract</summary>
  Robot-use-agents (RUAs) built on multimodal large language models (MLLMs) can reason about tasks and generate control programs. However, manipulation tasks often involve complex physical interactions that are difficult to specify explicitly in natural language or code. Action foundation models learn such behaviors from interaction data but may struggle with complex task reasoning and failure recovery. We introduce PRIORA, a RUA harness built around an MLLM. PRIORA integrates multimodal reasoning...
  </details>

- **2026-12-14** — Yuemin Mao, Richard Xu, Uksang Yoo et al. — [ImPress: Imitation Learning from VR Human Demonstrations via Contact Pressure-Guided Retargeting](http://arxiv.org/abs/2612.22931v1)
  <details><summary>📄 Abstract</summary>
  Dexterous manipulation depends on how the hand interacts with an object and how the object interacts with its surroundings. Contact pressure provides a representation of these interactions and can guide their transfer from humans to robots. We present ImPress, a framework built around contact pressure for learning dexterous robot manipulation from immersive virtual reality (VR) human demonstrations. First, the ImPress demonstration collection pipeline lets operators demonstrate manipulation task...
  </details>

- **2026-12-14** — Wanying Dou, Linkai Peng, Zhixiang Wang et al. — [Private Adapters Can Forget Without Changing: Shared Drift and Private Repair in Multi-Task PEFT](http://arxiv.org/abs/2612.22920v1)
  <details><summary>📄 Abstract</summary>
  Freezing a task-specific adapter does not guarantee unchanged predictions when shared parameters remain trainable. In shared-private parameter-efficient fine-tuning, later tasks can change shared LoRA parameters and thereby alter an earlier task's predictive distribution. We call this change shared drift. We study maintenance in systems where all tasks continue to use the same updated shared state. Private Functional Maintenance (PFM) stores target inputs and logits after initial target training...
  </details>

- **2026-12-14** — Xialin He, Runpei Dong, Wentao Ni et al. — [Playing to Their Strengths: Matching Task Objectives to Humanoid Motion-Tracker Capabilities](http://arxiv.org/abs/2612.22832v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon humanoid tasks need diverse capabilities, such as accurate wrist tracking for manipulation, whole-body interaction to carry large objects, and precise foot placement on stairs. Many pretrained motion trackers exist, but each excels at only some. We introduce MATCHA, a scheduler that takes the best of existing trackers to finish a task as the user wants. A user or an LLM agent states what matters as weights over four objectives (world-frame body position, posture, wrist pose, box pos...
  </details>

- **2026-12-14** — Xiaojun Wu, Cehao Yang, Chengjin Xu et al. — [Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents](http://arxiv.org/abs/2612.22791v1)
  <details><summary>📄 Abstract</summary>
  Robot-Use Agents (RUAs) control physical manipulators by coupling vision-language models with 3D perception APIs and executable code. Existing RUAs, however, treat RGB-D back-projections and execution feedback as exact point estimates. Under realistic depth calibration drift, sensor noise, or mask dropouts, even online-RL-trained models suffer steep drops in success rate and fall into repetitive empty-grasp loops. We introduce \textbf{Bayesian-RUA}, a posterior-guided, model-agnostic epistemic c...
  </details>

- **2026-12-14** — Amin Parchami-Araghi, Sukrut Rao, Thomas Wimmer et al. — [DescripTok: Making Vision Tokens Human-Readable](http://arxiv.org/abs/2612.22368v1)
  <details><summary>📄 Abstract</summary>
  Large Vision-Language Models (LVLMs) have shown remarkable performance across many visual understanding tasks, yet their visual representations remain opaque. Having transparency on these representations is particularly important since these models may hallucinate and produce incorrect or even unsafe responses. Efforts have aimed to interpret these representations, e.g., by extracting concepts using probes or by mapping them to bags of words. Yet, the interpretability of such explanations and th...
  </details>

- **2026-12-14** — Shengji Tang, Haonan He, Yichen Jiang et al. — [Sumeru-4B: Pushing the Frontier of Scientific Reasoning at 4B Scale](http://arxiv.org/abs/2612.22238v1)
  <details><summary>📄 Abstract</summary>
  Frontier scientific reasoning in large language models (LLMs) remains concentrated in models with more than ten billion parameters, while compact models struggle with long-chain deduction and cross-disciplinary problem solving. Standard post-training pipelines that combine supervised fine-tuning (SFT), domain-specific reinforcement learning (RL), and multi-teacher on-policy distillation (MOPD) face two obstacles when scaled down to compact LLMs: 1) enhancing complex reasoning capability with SFT...
  </details>

- **2026-12-14** — Bing Huang, Xin Deng, Liulong Ma et al. — [KA-VLA: A Kinematics-Aware Vision-Language-Action Model for Cross-Embodiment Transfer](http://arxiv.org/abs/2612.22208v1)
  <details><summary>📄 Abstract</summary>
  Learning from diverse robot embodiments requires VLA models to capture both shared manipulation skills and embodiment-specific kinematics, making effective representations of robot structure important for policy learning and cross-embodiment generalization. We propose KA-VLA, a kinematics-aware vision-language-action model that explicitly conditions action generation on robot morphology. At its core is a structure encoder that uses the Product-of-Exponentials (POE) formulation to encode diverse ...
  </details>

- **2026-12-14** — Haochen Shi, Jiaming Lei, Lin Li et al. — [FunFrame: Function-Centric Role Frames for Embodied Interaction](http://arxiv.org/abs/2612.21997v1)
  <details><summary>📄 Abstract</summary>
  Functional scene understanding is essential for embodied robots to follow task instructions and identify the physical components required to accomplish intended interactions. Nevertheless, existing object-level affordance annotations and pairwise functional relations fail to capture all participating entities and their distinct functional roles. Consequently, they struggle to ground instructions that refer to one object but require manipulating another component. To bridge this gap, we introduce...
  </details>

- **2026-12-14** —  InSpatio Team, Bo Xu, Buqing Nie et al. — [InSpatio-R2S2R: An Open-Source Real-to-Sim-to-Real System for Learning Robot Manipulation from Simulation](http://arxiv.org/abs/2612.21930v1)
  <details><summary>📄 Abstract</summary>
  Simulation scales robot manipulation data with compute rather than human labor. Given a task scene and a privileged-state planning expert, demonstrations can be generated in parallel without per-trajectory teleoperation. We introduce InSpatio-R2S2R, an open-source real-to-sim-to-real system for developing manipulation policies in simulation and deploying them zero-shot on physical robots. The system automatically estimates arm base poses and camera extrinsics to build calibrated workcell twins, ...
  </details>

- **2026-12-14** — Zhiyu Fan, Matheus de Sousa, Wei Ku — [Numerical Approaches to Canonical Transformations in the Second-Quantized Representation](http://arxiv.org/abs/2612.21827v1)
  <details><summary>📄 Abstract</summary>
  Canonical transformations from a second-quantized representation of bare particles to one of dressed particles provide a powerful tool for describing emergent many-body dynamics. Yet, the use of such a generic tool has been mostly limited to analytical studies in perturbative regimes. After reviewing the basic structure and several useful properties of these transformations, we present a numerical approach based on symbolic manipulation. We then introduce a more efficient algorithm that achieves...
  </details>

- **2026-12-14** — Yizhi Zhou, Taimeng Fu, Charles Lambert et al. — [Built for the Long Run: Sustained Mobile Manipulation under Incomplete Knowledge and Execution Uncertainty](http://arxiv.org/abs/2612.21816v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon mobile manipulation requires coherent behavior across multi-step decisions, actions, outcomes, and environmental changes. As execution unfolds, the information supporting an action can become outdated, action outcomes can diverge from intent, and unrecognized errors can persist into later decisions. Existing embodied-agent systems have made substantial progress in planning, skill execution, and feedbackdriven replanning, yet a new decision can still be grounded in stale knowledge or...
  </details>

- **2026-12-14** — Shengkai Sun, Baobin Zhang, Zonghao Guo et al. — [Policy-Conditioned Agentic Teaching: LLMs as Teachers that Improve VLA Performance at the Competence Frontier](http://arxiv.org/abs/2612.21809v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) policies often struggle to generalize beyond their training demonstrations, whereas large language model (LLM) agents can now solve manipulation scenes in simulation through structured tool calls. However, existing data generation pipelines ignore the learner, and policy-as-a-tool frameworks assist only at execution time without improving the policy itself. We introduce Policy-Conditioned Agentic Teaching (PCAT), an iterative paradigm in which an LLM teacher adapts d...
  </details>

- **2026-12-14** — ZhiYuan Feng, Zhenhua Liu, Yu Deng et al. — [AuxGeoWAM: Auxiliary Geometry Denoising for World Action Models](http://arxiv.org/abs/2612.21728v1)
  <details><summary>📄 Abstract</summary>
  World action models (WAMs) learn robotic manipulation through joint visual prediction and action generation. Yet reconstructing scene appearance does not explicitly constrain the relative 3D positions of the gripper, the object, and the placement target. A depth error of just a few centimeters can lead to a missed grasp or a misplaced object. Geometry can provide complementary supervision, but studying it through estimated targets can conflate the effect of supervision with reconstruction errors...
  </details>

- **2026-12-14** — Liang Li, Qing-Hao Meng, Xu-Yang Dai et al. — [VTL-GraphNet: A Graph-based Visual-Tactile-Language Fusion Framework with Derived High-level Semantic Priors](http://arxiv.org/abs/2612.21599v1)
  <details><summary>📄 Abstract</summary>
  Visual-tactile perception is essential for intelligent robotic manipulation, providing complementary information about object appearance and physical properties. However, existing methods mainly rely on convolutional or Transformer-based architectures, which provide limited explicit modeling of patch-level relational dependencies and high-level semantic information. To address these limitations, this paper proposes a Visual-Tactile-Language Graph Network (VTL-GraphNet), a graph-based multimodal ...
  </details>

- **2026-12-14** — Ningning Jiang, Jifeng Hu, Hechang Chen — [AstraForge: Continual Learning Capability Evolution by Efficient Weight Space Programming](http://arxiv.org/abs/2612.21586v1)
  <details><summary>📄 Abstract</summary>
  Weight-space programming enables large language models (LLMs) to write the weights of neural control policies directly from task specifications. However, one-shot synthesis leaves open how to refine a shared policy from experience, as weight edits that improve one task can impair performance on others. To address this challenge, we propose AstraForge, a gradient-free framework that combines Specification-Driven Weight Construction with Behavior-Guided Iterative Weight Repair. Specifically, the L...
  </details>

- **2026-12-14** — Siddhant Bansal, Jiahe Zhao, Dima Damen — [Q-HOP: Query-Conditioned 3D Hand-Object Pose Estimation in Multi-Object Egocentric Scenes](http://arxiv.org/abs/2612.21414v1)
  <details><summary>📄 Abstract</summary>
  Estimating 3D poses of hands and objects in egocentric scenes is crucial for embodied agents. Egocentric views capture two hands and multiple objects: a few held, and others resting on surfaces until they are used. However, existing hand-object methods estimate the hands and only one manipulated object (even if multiple objects are held). We propose Q-HOP, a Query-conditioned Hand-Object Pose estimator that, given an egocentric image and a query that selects an object, estimates the 3D pose of b...
  </details>

- **2026-12-14** — Le Xu, Mingqi Yuan, Jiayu Chen — [TATE: Teleoperation-Anchored Transformation of Egocentric Data for Robot Learning](http://arxiv.org/abs/2612.21340v1)
  <details><summary>📄 Abstract</summary>
  Egocentric human videos offer a scalable source of manipulation demonstrations, providing rich visual observations and embodiment-agnostic action supervision at low collection costs. Pioneering efforts have applied large-scale egocentric data to pre-training and functional retargeting, yet they often rely on specialized capture or tracking equipment, whereas low-cost monocular RGB recordings suffer from reconstruction errors and embodiment or workspace mismatches. Meanwhile, leveraging egocentri...
  </details>

- **2026-12-14** — Khiem Vuong, Nikhil Keetha, Johannes Schönberger et al. — [Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](http://arxiv.org/abs/2612.22924v1)
  <details><summary>📄 Abstract</summary>
  Generating camera-controllable 360° video from a few perspective images enables immersive exploration of real-world scenes. Existing novel-view synthesis (NVS) methods often combine 3D reconstruction with video diffusion priors, but generate perspective videos with a narrow field of view. Current 360° generative models either perform only panoramic outpainting or require a panorama as input, so they cannot use multiple unordered perspective images. We propose Surround, which generates camera-con...
  </details>

- **2026-12-14** — Lucía Castells-Tiestos, Antonia M. Frassino, Jéssica Gonçalves et al. — [Love numbers of the AdS soliton and corrections to the confinement/deconfinement phase transition](http://arxiv.org/abs/2612.22853v1)
  <details><summary>📄 Abstract</summary>
  The AdS soliton is a horizonless, regular solution of anti-de Sitter gravity in which a compact spatial direction smoothly caps off in the bulk. It is obtained from a black brane geometry through a double Wick rotation. The soliton and the brane spacetimes are interpreted holographically as gravitational duals of a confining ground state and a deconfined thermal plasma on the boundary theory, respectively, and they are separated by a first-order phase transition at a critical temperature determi...
  </details>

- **2026-12-14** — Ellington Kirby, Elias Ramzi, Éloi Zablocki et al. — [Reins: Agentic Autonomous Driving](http://arxiv.org/abs/2612.22840v1)
  <details><summary>📄 Abstract</summary>
  Agents autonomously write software and run experiments, yet struggle to drive, a skill most humans learn in hours. We show that with a simple harness and access to tools, they drive competitively from sensor inputs alone. To evaluate Agentic Autonomous Driving, Reins runs a general-purpose agent on existing closed-loop driving benchmarks: the agent looks at the cameras, calls perception tools, writes its own code, and commits to a driving trajectory. In the CARLA simulator, Gemini 4 Neon sets a ...
  </details>

- **2026-12-14** — Felix Engelhardt, Sebastian Kebrich, Christina Büsing et al. — [Transformational Corridors for Sequential Decision Problems](http://arxiv.org/abs/2612.22812v1)
  <details><summary>📄 Abstract</summary>
  Long-term sequential decisions, such as infrastructure expansion, are usually planned with perfect foresight, which assumes perfect knowledge over the entire time horizon, or myopically, which ignores lock-in effects. Decision makers, however, need to know which of today's options enable good performance now and in the future. We introduce transformational corridors: the largest sets of decisions that lie on at least one near-optimal pathway, i.e. a pathway whose cost exceeds the optimal cost of...
  </details>

- **2026-12-14** — Dan Romik — [Apéry-Beukers irrationality proofs, modular forms, and the Conway-Norton moonshine groups](http://arxiv.org/abs/2612.22798v1)
  <details><summary>📄 Abstract</summary>
  Apéry proved the irrationality of $ζ(3)$ by constructing two integer sequences with certain properties. Beukers found an interpretation for Apéry's sequences as power series expansion coefficients for functions derived from modular forms. We reframe Beukers' approach as a systematic derivation, obtaining a classification of all irrationality proofs for odd zeta values in his modular forms framework associated with the transformation group $Γ_0(6)+6$, which reproduces an irrationality-certifying ...
  </details>

- **2026-12-14** — Fan Bai, Zhe Wang, Yu Gu et al. — [LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution](http://arxiv.org/abs/2612.22771v1)
  <details><summary>📄 Abstract</summary>
  As robots are deployed at scale in real-world services, they must track evolving requirements from multiple users across interleaved topics and execute long-horizon tasks from environmental feedback. However, speaker switching and interruptions often cause requirements to be misattributed and unfinished topics to be lost, while long-horizon execution demands tracking step dependencies, adapting to mid-task changes, and verifying goal completion. To bridge this gap, we propose LinkAgent 1.0, an e...
  </details>

- **2026-12-14** — Qi Li, Peida Miao, Tao Ji et al. — [Cross-Lingual Equity in LLM Phonological Competence: G2P and IPA Comprehension](http://arxiv.org/abs/2612.22457v1)
  <details><summary>📄 Abstract</summary>
  How equitably do large language models (LLMs) produce and interpret phonological representations across languages? We evaluate nine LLMs on grapheme-to-phoneme conversion (G2P) in 108 languages. In 60 of these languages, six models also answer matched reading comprehension questions. Each item appears in standard orthography and in a version with the passage, question, and answer options transcribed in the International Phonetic Alphabet (IPA). The seven core models rank languages almost identic...
  </details>

- **2026-12-14** — Moritz Buchem, Nicole Megow, Marc Uetz et al. — [Approximating Fair Repetitive Scheduling on Heterogeneous Machines](http://arxiv.org/abs/2612.22435v1)
  <details><summary>📄 Abstract</summary>
  We study a scheduling problem over time in which a recurring set of agents competes for processing resources across multiple periods, such as days. In each period, every agent submits one job, and the task is to compute one schedule per period in order to achieve fairness over the full planning horizon. For each agent, we sum its weighted completion times over all periods. We seek a sequence of schedules that minimizes the maximum of these sums over all agents. Our main results concern this prob...
  </details>

- **2026-12-14** — Ilya A. Novikov, Maxim A. Kiryanov, Vladimir I. Stadnichuk et al. — [THz pulse shaping in tunable GaAs-based Fabry-Perot resonator](http://arxiv.org/abs/2612.22403v1)
  <details><summary>📄 Abstract</summary>
  The reshaping of the terahertz (THz) pulse profile into a trapezoidal shape is observed in photoexcited thin GaAs slab. The observed waveform modification is attributed to the change of Fabry-Perot interference conditions upon laser-induced generation of free carriers inside the semiconductors. The wafer thickness is shown to affect the type of transformation imparted on the field of the incident THz pulse. It undergoes waveform reshaping in the thinner wafer and spectral transformation in the t...
  </details>

- **2026-12-14** — Hongzhu Yi, Yujia Yang, Yuanxiang Wang et al. — [Code-as-VAE: Executable Program Latents for Video Reconstruction](http://arxiv.org/abs/2612.22347v1)
  <details><summary>📄 Abstract</summary>
  Recent code-as-video approaches leverage agents to author scripts for generating 3D scenes, yet still exhibit a pronounced realism gap relative to natural videos; meanwhile, classical video codecs and neural video autoencoders achieve high-fidelity real-video reconstruction at the cost of opaque bitstreams or black-box latent tensors that lack human readability and strictly localized editability. Inspired by latent video diffusion models that first train an encoding-and-reconstruction model, we ...
  </details>

- **2026-12-14** — Hui Wang, Ziyuan Yang, Yi Zhang — [Make blind image quality assessment versatile via learning text-general prompts and dataset-specific prototypes](http://arxiv.org/abs/2612.22295v1)
  <details><summary>📄 Abstract</summary>
  To advance versatile Blind Image Quality Assessment (BIQA) methods, researchers strive to emulate the perception mechanisms of the Human Visual System (HVS). Recent learning-based BIQA approaches use pre-trained vision-language models, like CLIP, employing their visual and text encoders to extract sensory stimulus and IQA-relevant information. However, the diverse content and distortion characteristics across various IQA datasets pose challenges, often necessitating extra annotations, exhibiting...
  </details>

- **2026-12-14** — Roan Schellingerhout, Mesut Kaya, Toine Bogers et al. — [Automated Knowledge Graph Construction for Job Recommendation](http://arxiv.org/abs/2612.22270v1)
  <details><summary>📄 Abstract</summary>
  Graph neural networks (GNNs) have become increasingly popular for job recommendation in recent years, due to their strong ranking performance and ability to incorporate structured and unstructured data. However, these models require graphs as input, which can be costly to create. To alleviate this downside, we introduce a pipeline that makes use of large language models (LLMs) to automatically generate knowledge graphs from textual data. We then train and evaluate a GNN on the graphs generated b...
  </details>

- **2026-12-14** — Yunlong Wang, David Ka-Wai Yung, Jay Nanavati et al. — [When Can Patient Models Support Virtual Control Arms? A World Model and a Clinical Language Model on 72 Oncology Trials](http://arxiv.org/abs/2612.22219v1)
  <details><summary>📄 Abstract</summary>
  Early in a trial, few control patients are available, yet the treatment effect still has to be estimated. In this paper, we study when virtual control patients from a patient model give a reliable treatment effect. We judge them by the hazard ratio of the trial rather than by patient-level accuracy. We propose a patient world model that simulates monthly laboratory values, progression and death. We combine it with a hybrid design in which a few real controls correct the risk level of the model. ...
  </details>

- **2026-12-14** — Shivam Zample, Abhishek Singh Sambyal, Deepti R Bathula — [Forgetting-Resistant Few-Shot Adaptation in Medical Imaging via Localized Plasticity in Kolmogorov-Arnold Networks](http://arxiv.org/abs/2612.22116v1)
  <details><summary>📄 Abstract</summary>
  Few-shot learning is attractive for medical image classification, where annotations for rare conditions are scarce. Clinical deployment, however, demands stability as well as plasticity: adapting to a new diagnostic task must not silently degrade performance on already-validated ones. We argue that a major source of catastrophic forgetting in gradient-based meta-learning is structural: the globally coupled weights of MLP adaptation layers cause every task update to perturb the entire parameter s...
  </details>

- **2026-12-14** — Rımaz Alasaaf, Canan Zehranur Gökmen, Esra Aykut et al. — [Efficient Layer Selection and Downstream Architecture Comparison for Frozen SSL-Based Cross-Corpus Speech Emotion Recognition](http://arxiv.org/abs/2612.22057v1)
  <details><summary>📄 Abstract</summary>
  Frozen self-supervised encoders avoid the cost of fine-tuning for speech emotion recognition (SER), but their cross-corpus transfer, and how much of the encoder is needed, are less clear. We built three cross-corpus scenarios from four acted English corpora (CREMA-D, RAVDESS, SAVEE, and TESS) with six shared emotions and made every selection on source-corpus validation data. WavLM, HuBERT, and wav2vec 2.0 did not differ significantly; WavLM was kept for its highest validation unweighted average ...
  </details>

- **2026-12-14** — Tadeusz Henryk Banek — [The Inverse Problem for Homogeneous Wiener Chaos Expansions and Canonical Orthonormal Bases for Itô Diffusions](http://arxiv.org/abs/2612.22042v1)
  <details><summary>📄 Abstract</summary>
  We solve the inverse problem for homogeneous Wiener chaos expansions of one-dimensional time-homogeneous Itô's diffusions and construct a canonical, Wiener-process-free orthonormal basis for the induced path space $L^{2}\left(C[0,T],μ_{X}\right)$. In the first part, extending the classical representations of Isobe--Sato, Veretennikov--Krylov, and Banek, we establish necessary and sufficient conditions on a family of symmetric kernels $f_{n}\left(t_{1},...,t_{n};t\right)$, $n=0,1,...$, under whic...
  </details>

- **2026-12-14** — Hongjun Xu, Jiaxin Bai — [ExperienceCompiler: Grounding Agent Experience in Verified Instances](http://arxiv.org/abs/2612.22033v1)
  <details><summary>📄 Abstract</summary>
  Agents that solve recurring tasks in stateful environments reuse past work as text rules, retrieved trajectories, or synthesized functions, but a reusable item is rarely kept linked to the executions it came from. Without that link, gains are hard to attribute, revisions break earlier callers, and tools are called outside their scope. We present ExperienceCompiler, which stores each solved request with its initial state, executable trace, and verified final state as an experience instance, and c...
  </details>

- **2026-12-14** — Wei Zhang, Chengjin Li, Guanlin Huang et al. — [dMRI-Agent: An LLM-Driven Intelligent Agent for Automating Computational Diffusion MRI Workflows](http://arxiv.org/abs/2612.22002v1)
  <details><summary>📄 Abstract</summary>
  Diffusion MRI (dMRI) is essential for characterizing white-matter connectivity and brain tissue microstructure, supporting a wide range of neuroscientific and clinical investigations. However, dMRI analysis involves complex computational workflows spanning data preprocessing, tissue modeling, connectivity analysis, and result interpretation, whose execution requires substantial domain expertise and coordination across heterogeneous software tools. Here, we introduce dMRI-Agent, a large language ...
  </details>

- **2026-12-14** — Simon Jerome Han, Amir Zur, Thomas Icard et al. — [Language models use both proactive and retroactive mechanisms to make compositional inferences](http://arxiv.org/abs/2612.21907v1)
  <details><summary>📄 Abstract</summary>
  One of the most powerful features of modern language models (LMs) is their ability to generalize about novel in-context information. A fundamental component of this ability is compositional inference: the capacity to combine multiple new relations such as `Tom's father is Steve' and `Jim's father is Tom' in order to arrive at an unstated inference such as `Jim's grandfather is Steve'. In this work, we study how LMs make these kinds of inferences. Using a variety of causal interventions on Llama ...
  </details>

- **2026-12-14** — Fengjun Zhuo, Zhenyu Dai, Mengchao Jiang et al. — [Physics-Informed Machine Learning in Spintronics: From Modeling and Inverse Problems to Neuromorphic and Autonomous Systems](http://arxiv.org/abs/2612.21899v1)
  <details><summary>📄 Abstract</summary>
  Recent advances at the intersection of condensed matter physics and artificial intelligence are opening new directions in spintronics. As magnetic devices approach the nanometer scale, continued scaling is increasingly limited by superparamagnetic instability and Joule heating, posing challenges for conventional magnetic memory technologies and motivating the exploration of more complex magnetic phenomena, including topological spin textures and ultrafast antiferromagnetic dynamics. Traditional ...
  </details>

- **2026-12-14** — Mingming Cao — [The David-Semmes problem in the Heisenberg group](http://arxiv.org/abs/2612.21895v1)
  <details><summary>📄 Abstract</summary>
  Let $μ$ be an $s$-Ahlfors-David regular measure in the Heisenberg group $\mathbb{H}^n$ ($n \ge 1$) of vertical codimension $m \in \{1,\dots,2n\}$, where $s = 2n + 2 - m$. We resolve the David-Semmes problem across all vertical codimensions in $\mathbb{H}^n$, by characterizing when boundedness of a single $s$-dimensional Heisenberg Riesz transform with kernel $K_s = (1-s)^{-1}\nabla_H ρ^{1-s}$ captures the strong geometric lemma for $μ$. More precisely, we prove that for $1 \le m \le n$, $μ$ sati...
  </details>

- **2026-12-14** — Jonas Cassel, Fabio Schlindwein, Peter Albers et al. — [Vector Bundle Attention: A Geometric Framework for Attention and Transformers](http://arxiv.org/abs/2612.21874v1)
  <details><summary>📄 Abstract</summary>
  Transformers are the dominant architecture in machine learning, yet a comprehensive mathematical model that explains their structure and gives their parameters an interpretation is still missing. We propose a geometric framework for attention mechanisms and transformers, built on the geometry of vector bundles and mean curvature flows, that works in both smooth and discrete settings. The starting point is to read a set of token feature vectors as samples of a section of a vector bundle. We defin...
  </details>

- **2026-12-14** — Olivier Philippe, Andrés Felipe Castro Torres, Claudia Rosas Mendoza — [Prenomen: Conditioning a Local LLM on Name-Gender Dictionaries to Infer Author Gender](http://arxiv.org/abs/2612.21792v1)
  <details><summary>📄 Abstract</summary>
  Prenomen is an open-source pipeline that infers author gender from names by conditioning a locally served large language model (LLM) on the frequency evidence of name-gender dictionaries, and that bypasses the model when that evidence reaches a threshold. Prior work has compared LLMs with dictionaries and commercial services as alternatives; here the sources are combined and the contribution of each is measured on five gold sets. On the public gold data of three earlier tool comparisons, Prenome...
  </details>

- **2026-12-14** — Yangfu Zhu, Hang Feng, Pengpeng Zhou et al. — [Sparse-Probe Activation Steering for Capability-Preserving Sycophancy Mitigation in LLMs](http://arxiv.org/abs/2612.21710v1)
  <details><summary>📄 Abstract</summary>
  Sycophancy is a tendency of Large Language Models (LLMs) to cater to users at the expense of truthfulness. LLM activation steering is emerging as a prominent sycophancy-mitigation approach that modifies internal activations at inference time. Yet due to superposition and polysemanticity of neurons in LLMs, sycophancy and capabilities-relevant signals can overlap in the same activation components, so suppressing sycophancy by activation steering inevitably disrupts other task-relevant representat...
  </details>

- **2026-12-14** — Yangyi Cao, Yuanhang Li, Lan Chen et al. — [UE-Edit: Engine-Rendered High-Consistency Pairs for Instruction-Based Video Editing](http://arxiv.org/abs/2612.21694v1)
  <details><summary>📄 Abstract</summary>
  Training-based instruction-guided video editing relies on paired supervision to learn the desired transformations while preserving unrelated content. However, existing data construction pipelines based on generative models may introduce unintended changes and limit the range of supported editing operations. To address these limitations, we introduce UE-Edit, a controllable data construction pipeline based on Unreal Engine. By explicitly modifying only the attributes targeted by each instruction ...
  </details>

- **2026-12-14** — Wenpu Du, Wenzheng Xu — [The A4-Park Neural Operator with Geometry as an Input](http://arxiv.org/abs/2612.21635v1)
  <details><summary>📄 Abstract</summary>
  Neural operators learn reusable field-to-field maps for PDEs, but most still learn geometry, material symmetry, and wave physics from data. Changing the equation or material requires retraining, model parameters grow with problem size, and extrapolation is limited by data coverage. A central question is how to encode physical symmetry into the operator so that a single readout can be reused. This paper proposes the A4-Park neural operator, which combines a four-axis tetrahedral encoding, four A4...
  </details>

- **2026-12-14** — Chengwei Zhou, Zhaoyan Jia, Massoud Pedram et al. — [SKETCH-AND-ACT: Rethinking Planning for Diffusion Language Agents](http://arxiv.org/abs/2612.21593v1)
  <details><summary>📄 Abstract</summary>
  A diffusion language agent can rewrite a mistaken step in a plan. But what should it write if execution reveals only that its guess was wrong? Across three embodied environments, we attribute 159 of 220 failed initial plans from Plan-and-Patch to arguments chosen before evidence was available. In 137 of these cases, execution never revealed a valid replacement. Whether a detector or a reference plan selects where to edit, one repair round recovers at most 20.4% of those failures. We introduce SK...
  </details>

- **2026-12-14** — Md. Mahir Jawad, Faisal Ahmed, Badhan Das — [Same Text, More Tokens: A Controlled Test of the Token Tax on Bangla](http://arxiv.org/abs/2612.21574v1)
  <details><summary>📄 Abstract</summary>
  Tokenizers split Bangla into far more tokens per word than English, and languages with more tokens per word tend to get lower LLM scores. This evidence compares different models and languages, so it cannot show that the extra tokens cause the lower scores. We test the link by intervention, the same model reads the same text cut into more tokens, with the decoded string identical byte for byte. We measure reading-comprehension accuracy on 1,000 native Bangla and 1,000 matched English questions wi...
  </details>

- **2026-12-14** — Hao Wang — [Buffer of Program: Reusing Executable Examples for LLM Reasoning](http://arxiv.org/abs/2612.21565v1)
  <details><summary>📄 Abstract</summary>
  Program-based reasoning delegates computation to an interpreter, but a language model must still construct an appropriate solution procedure. Buffer of Program (BoP) reuses executable examples through a persistent memory. It retrieves a related question and program, generates and executes a candidate for the current query, and uses task-dependent feedback to decide whether to store it. On six reasoning benchmarks with Qwen2.5-7B-Instruct, BoP improves over the strongest evaluated comparator by 1...
  </details>

- **2026-12-14** — Senyuan Gu, Ruihong Qiu, Mudi Zhai et al. — [From mechanistic simulation to agentic operational intelligence for adaptive and sustainable wastewater treatment](http://arxiv.org/abs/2612.21545v1)
  <details><summary>📄 Abstract</summary>
  Wastewater treatment plants face increasing pressure to meet stringent effluent standards while reducing energy consumption and greenhouse gas (GHG) emissions. Although mechanistic process models provide a rigorous basis for evaluating treatment performance and emissions, their practical application remains limited by the lack of scalable decision frameworks that translate model outputs, operational data, and engineering knowledge into actionable strategies under nonlinear dynamics, disturbances...
  </details>

- **2026-12-14** — Wending Yan, Taiyu Jin, Qisen Wang et al. — [Ontology-Guided Memory for Consequence-Aware Visual Task Planning](http://arxiv.org/abs/2612.21501v1)
  <details><summary>📄 Abstract</summary>
  Agentic systems are increasingly used across diverse applications. Among them, memory-augmented agents can retrieve relevant past experience to guide subsequent decisions, yet recalling knowledge and experience does not ensure reliable reasoning about action consequences. We study this challenge in visually grounded, cost-sensitive planning tasks, where recognizing object categories does not imply understanding decision-relevant attributes, and accumulating experience does not guarantee appropri...
  </details>

- **2026-12-14** — Fei-Ni Kuo, Zheng-Lin Wu, Jian-Yu Jiang-Lin et al. — [Lost in Translation: Bridging What and Where in Reasoning Segmentation](http://arxiv.org/abs/2612.21425v1)
  <details><summary>📄 Abstract</summary>
  Recent reasoning segmentation methods combine multimodal large language models (MLLMs) with promptable segmenters. However, their reasoners often lack direct supervision for query-relevant attributes and relations, while their segmenters can be misled by imprecise box prompts into selecting a different instance or a larger object containing the target. We propose GR-SSD to ground target selection in explicit scene evidence and preserve target identity and granularity during segmentation. The rea...
  </details>

- **2026-12-14** — Zian Zhai, Feng Gao, Xiaotao Li et al. — [TracePAVE: Product Attribute Value Extraction from Batch-Wise Multi-Agent Traces](http://arxiv.org/abs/2612.21369v1)
  <details><summary>📄 Abstract</summary>
  Product attribute extraction in e-commerce is bottlenecked by the difficulty of revealing useful product information from free-form text reliably at scale. To this end, we present TracePAVE, a batch-wise multi-agent framework for product attribute extraction and continuous schema enrichment. The extractor identifies claims in product text and maps each claim to an existing or newly proposed attribute. The verifier first screens proposed attributes for validity and redundancy, then verifies the e...
  </details>

- **2026-12-14** — Anqi Li, Zhixuan Ge, Jiarong Qian et al. — [Looped Transformers Share One Feature Space and Repair Removed Features](http://arxiv.org/abs/2612.21288v1)
  <details><summary>📄 Abstract</summary>
  Looped transformers run the same block of layers several times, and pretrained looped models now exist for text (Ouro) and proteins (recAMPLIFY). Sparse autoencoders (SAEs), which split activations into interpretable features, are usually trained separately for each layer and tested by removing a feature at one layer. In a looped model the same layers run at every iteration, which raises two questions: do the iterations need separate SAEs, and does a removed feature stay removed? Comparing Ouro-...
  </details>

- **2026-12-14** — Felix Köster — [Reservoir computing plays Super Mario World: a frozen echo state network trained by imitating a save-state planner](http://arxiv.org/abs/2612.21265v1)
  <details><summary>📄 Abstract</summary>
  Reservoir computing trains only a linear readout on a fixed random recurrent network and has mostly been studied on time-series prediction. Here we ask whether this minimal scheme can control an agent in a real video game. A frozen echo state network of 3000 leaky neurons with local input weights and a broad range of time scales receives a tile map of the player's surroundings, read from the working memory of the Super Nintendo game Super Mario World running in an emulator. Only the 3001 x 8 wei...
  </details>

- **2026-12-13** — Yike Zhang, Zuodong Xiang, Yu Sun et al. — [Who Selects? Covert Policy Steering through Rollout Selection in Decentralized GRPO](http://arxiv.org/abs/2612.20458v1)
  <details><summary>📄 Abstract</summary>
  Decentralized reinforcement-learning post-training lets untrusted workers generate rollouts for a shared language model. Recent protocols bind each rollout to a public seed, allowing validators to check submitted outputs by replaying them. Some protocols still let workers choose which genuine rollouts to submit because training on informative subsets can improve efficiency. We show that workers can use this choice to make target writing patterns more frequent while passing rollout checks. We def...
  </details>

- **2026-12-13** — Stefan Harmeling — [Kurt Proof Language: Made for Human Understanding and Automated Checking, with Ten Open Problems](http://arxiv.org/abs/2612.20362v1)
  <details><summary>📄 Abstract</summary>
  People who write proofs, or learn to write them, rarely get feedback on each step. Proof assistants give it, but the proofs they check are often hard to read. Kurt is a proof language in which a proof is readable, structured and checked at the same time. Each line states one claim. Blocks for assumptions, cases, arbitrary objects and witnesses are indented, so the structure of the argument is visible on the page. Kurt checks every line and reports why it holds. The author of the proof does not h...
  </details>

- **2026-12-13** — Francisco Javier Postigo-Capellan, Jose Manuel Alcalde-Llergo, Araceli Sanchez-Raya et al. — [Integrating Agentic AI and Spatial Computing for Adaptive Neurodevelopmental VR Therapy](http://arxiv.org/abs/2612.21143v1)
  <details><summary>📄 Abstract</summary>
  Virtual Reality (VR) provides a highly controlled, secure environment for training Activities of Daily Living (ADLs) in children diagnosed with neurodevelopmental disorders. Traditional clinical interventions often struggle with the generalization gap, where skills acquired in a sterile clinical setting fail to transfer to the real world due to a lack of embodied engagement, contextual similarity, and spatial depth. Current standalone VR solutions face a severe software engineering limitation: r...
  </details>

- **2026-12-13** — Kokulan Thangasuthan, Muhammad Najib, Ignacio Carlucho — [Minimal Rational Synthesis (Extended Version)](http://arxiv.org/abs/2612.20987v1)
  <details><summary>📄 Abstract</summary>
  Cooperative rational synthesis asks whether a multi-agent system has a Nash-equilibrium outcome satisfying a system objective. Existing procedures decide this question and may return an ultimately periodic witness, but its length is not optimised and it may carry unnecessary prefix or loop behaviour. We introduce Minimal Rational Synthesis (MRS): given a winner set, the set of players whose goals are satisfied, compute a shortest lasso witness for an equilibrium outcome realising it. Length is m...
  </details>

- **2026-12-13** — Cheng-Yu Chen, Duncan Burns, Jongbeom Kim et al. — [Dragged or Left Behind: Front-Particle Velocity Competition during Oxide Support Transformation](http://arxiv.org/abs/2612.20933v1)
  <details><summary>📄 Abstract</summary>
  Oxide supports transform on heating through migrating fronts that separate phases of different particle-support adhesion. A front can either carry the supported nanoparticles it meets or pass them by. We follow the same Pt nanoparticles through two successive crystallization fronts of an alumina support, the amorphous-to-$γ$ and the $γ$-to-$δ$ transformations, within one continuous in situ heating experiment. Under matched external conditions, the first front drags the particles it meets, drivin...
  </details>

- **2026-12-13** — Yihang Huang, Shengchen Ling, Yajin Zhou et al. — [Beyond Payment Verification: A Lifecycle Relational Security Analysis of Agentic Payment Protocols](http://arxiv.org/abs/2612.20927v1)
  <details><summary>📄 Abstract</summary>
  Agentic payment protocols let software agents purchase resources and services on users' behalf. Because authorization, payment verification, accounting, and service delivery are often split across separate components, a payment credential can pass local verification while the overall workflow still fails to protect either the user's authorization or the merchant's assets. We present \textsc{RelPay}, a relational security analysis framework for uncovering and diagnosing such failures across the p...
  </details>

- **2026-12-13** — Zhiyu Li, Pengfei Chen, Kaiwen Duan et al. — [Beyond Task Success: Benchmarking and Improving Manipulation Safety in Cluttered Scenes](http://arxiv.org/abs/2612.20880v1)
  <details><summary>📄 Abstract</summary>
  Existing robotic manipulation benchmarks primarily focus on simple, single-target tasks in sparse scenes, offering limited coverage of real-world occlusion, restricted clearance, and collision risks. Moreover, existing evaluations often emphasize task success, failing to adequately capture execution safety: a robot may complete its task despite knocking over surrounding objects, yet such high-risk behavior is undesirable in practice. To address this gap, we build a cluttered manipulation evaluat...
  </details>

- **2026-12-13** — Xingdong Li, Junyu Chen, Jiaxiang Zhou et al. — [Fast World Models Without Losing Sight of Objects](http://arxiv.org/abs/2612.20875v1)
  <details><summary>📄 Abstract</summary>
  Latent world models built on Joint-Embedding Predictive Architectures (JEPAs) let embodied agents plan directly in a learned feature space, but current designs trade planning speed against object-level detail. Object-centric models keep objects separate, but plan slowly and blur boundaries on coarse patch grids; holistic models plan quickly, but lose objects under occlusion. We show that this trade-off is not inherent, because the two limits arise at separate stages that require different induct...
  </details>

- **2026-12-13** — Haolin Yu, Yingming Li — [CogSpace: Unleashing Spatial Intelligence in MLLMs via Decoupled Cognitive Agent](http://arxiv.org/abs/2612.20859v1)
  <details><summary>📄 Abstract</summary>
  Building upon Multimodal Large Language Models (MLLMs), visual agents have attracted much attention in the 3D spatial intelligence research community. However, existing works typically expose low-level computer vision APIs and complex geometric calculations directly to MLLMs, resulting in severe coupling among perception, reasoning, and computation, and thus limiting generalization performance. To address this challenge, we propose an agent framework CogSpace that adopts a deep decoupling scheme...
  </details>

- **2026-12-13** — Xiaoxiao Ma, Quan Fang, Xiankun Jiang — [Budgeted Guidance Refresh Control: A Paired Throughput--Call Study in Lifelong Multi-Agent Path Finding](http://arxiv.org/abs/2612.20816v1)
  <details><summary>📄 Abstract</summary>
  Lifelong multi-agent path finding (LMAPF) requires robot fleets to serve a continuous stream of goals while maintaining high throughput under changing traffic conditions. Learned global guidance can improve coordination, but existing systems commonly refresh guidance at fixed intervals: frequent refresh wastes generator calls when demand is stable, whereas infrequent refresh can leave guidance stale after workload shifts. We formulate refresh timing as an independent lifecycle-control problem, o...
  </details>

- **2026-12-13** — Jianan Lin, Yidan Huang, Xiaoyi Qiao et al. — [SVI-Bench: Evaluating Human-Perceived Interaction Trajectories in Streaming Video Systems](http://arxiv.org/abs/2612.20777v1)
  <details><summary>📄 Abstract</summary>
  Users do not experience a streaming vision-language assistant as a collection of isolated responses. They experience a continuous interaction trajectory in which the assistant watches a changing scene, decides when to speak or stay silent, reacts with some delay, and remembers information over time. The quality of this interaction therefore depends not only on what the assistant says, but also on how its behavior is aligned with the evolving visual context. To better evaluate these interaction d...
  </details>

- **2026-12-13** — Wenhao Dong, Jiexiang Wang, Lirong Gao et al. — [Beyond Uniform Rewards: Shaping Margins at Decision Boundaries for Group Relative Policy Optimization](http://arxiv.org/abs/2612.20757v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement Learning with Verifiable Rewards (RLVR) has emerged as an effective paradigm for eliciting reasoning capabilities in large language models (LLMs), yet its application to classification tasks with limited label spaces remains challenging. Existing RLVR methods either rely on binary correctness rewards, which provide insufficient discrimination among trajectories, or leverage likelihood-based rewards that optimize absolute confidence while ignoring the competition among candidate lab...
  </details>

- **2026-12-13** — Amrit Lal Singh, Smarak Kanjilal — ["Subtask Is All You Need" (and some more): A Subtask-Conditioned Control DiT for Robot Manipulation on VLABench](http://arxiv.org/abs/2612.20742v1)
  <details><summary>📄 Abstract</summary>
  RageVLA 2.0 succeeds in 60.1% of the 2,460 episodes of the full VLABench test, the highest average among the published systems we compare with and the highest cross-category success among them (56.3%). It does so with a controller that trains only about 0.3 B parameters on its test-time path, where comparable systems report 1.7 to 10.5 B. The idea is to keep planning and control apart and to join them through one small interface, the subtask: a step kind, a named object and a named destination. ...
  </details>

- **2026-12-13** — Jiahui Niu, Xin Ma, Rui Li — [SC-ViT: Semantic Contrast Vision Transformer for Scene Recognition](http://arxiv.org/abs/2612.20714v1)
  <details><summary>📄 Abstract</summary>
  Scene recognition remains a challenging task in image recognition. Despite the remarkable advances made by deep learning, especially with the emergence of Convolutional Neural Networks (CNNs), scene recognition continues to face unresolved issues. Due to high complexity of scene images, merely identifying several objects in the image is insufficient for obtaining accurate results. Furthermore, the wide range of scene categories makes single-modality learning susceptible to confusion. To address ...
  </details>

- **2026-12-13** — Shiwei Chen, Qian Chen — [MSFC: Learning Utility-Aware Context Selection for Tool Calling in Large Language Models](http://arxiv.org/abs/2612.20687v1)
  <details><summary>📄 Abstract</summary>
  Equipping large language models (LLMs) with reliable function-calling capabilities remains challenging due to the mismatch between semantic similarity and the actual utility of in-context demonstrations. In this work, we propose Memory-Selection-based Function Calling (MSFC), a parameter-efficient framework that improves tool invocation via utility-aware memory selection at inference time. MSFC first retrieves candidate demonstrations from a memory bank and then applies a learned reranker to est...
  </details>

- **2026-12-13** — Chang Liu, Niccolò Biondi, Ke Han et al. — [SignEcho: Asymmetric Unification and Bidirectional Verification for Sign Language Recognition and Generation](http://arxiv.org/abs/2612.20616v1)
  <details><summary>📄 Abstract</summary>
  Recent efforts to unify sign language recognition and generation typically adopt a shared motion representation, either discrete tokens or continuous features. However, the two tasks have different modeling requirements, as recognition benefits from continuous features that keep the fine hand details separating similar signs, whereas generation favors discrete tokens that select one of the many valid motions of a gloss. Moreover, existing unified models largely focus on joint training, leaving t...
  </details>

- **2026-12-13** — Songcheng Xu, Yunzhe Hao, Hao Gu et al. — [LISTEN: A General Listwise Speech Reward Model with Test-Time Position Debiasing](http://arxiv.org/abs/2612.20609v1)
  <details><summary>📄 Abstract</summary>
  Evaluating synthesized speech is a key bottleneck for Text-to-Speech (TTS) systems, as WER and Speaker Similarity have largely plateaued. The central challenge is judging higher-order expressiveness such as prosody, emotion, and naturalness. Human listening tests are accurate but labor-intensive and costly, limiting scalability; MOS predictors output an uninterpretable scalar per clip. Proprietary multimodal LLMs are costly, rate-limited, and cannot be trained. Recent dedicated speech reward mod...
  </details>

- **2026-12-13** — Yunxiang Zhang, Zongyi Li, Yan Hong et al. — [REGARD: Multi-Target Grounding and Relational Referring in Text-Rich Images](http://arxiv.org/abs/2612.20606v1)
  <details><summary>📄 Abstract</summary>
  Modern vision-language models (VLMs) can read dense pages and answer holistic questions, yet often falter when grounding answers to exact spatial evidence or reasoning over user-specified regions. Meanwhile, existing benchmarks largely evaluate single-span localization or isolated box reading on clean digital pages, overlooking real-world queries requiring grounding complete target sets, visual reasoning across multiple referenced regions, or handling distorted scene text in the wild. To bridge ...
  </details>

- **2026-12-13** — Hengbin Zhang, Dong Du, Erhu Feng et al. — [vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture](http://arxiv.org/abs/2612.20556v1)
  <details><summary>📄 Abstract</summary>
  Agent harnesses control what large language models (LLMs) see and what they can do on a user's machine. Bugs in a harness can silently corrupt agent reasoning and local execution. E.g., mis-paired tool results can cause repeated work that burns tokens without progress, while unrevoked tool calls can modify files after user cancellation. Preventing these failures requires async safety, a new correctness property we define for agent harnesses. However, achieving async safety is as error-prone as c...
  </details>

- **2026-12-13** — Yanfei Zhang, Xu Lin, Gengsheng Li et al. — [SENS: Self-Evolving LLM via OPD for Needs-Driven Synthesis](http://arxiv.org/abs/2612.20551v1)
  <details><summary>📄 Abstract</summary>
  Sustained LLM self-evolution depends on continually generating training data suited to the model's current state rather than relying on static corpora or manually escalating surface complexity. We introduce SENS (Self-Evolution via Needs-Driven Synthesis), which uses a model's post-RL copy to expose capability gaps via token-level KL divergence, synthesizes targeted problems within a fixed pipeline, and iterates self-evolution via on-policy distillation (OPD) and reinforcement learning (RL). Sta...
  </details>

- **2026-12-13** — Lei Zhang — [Nav-RUA: A Robot-Use Agent for Generalized Navigation Tasks](http://arxiv.org/abs/2612.20497v1)
  <details><summary>📄 Abstract</summary>
  A practical indoor service robot must handle diverse, sequential requests -- mapping an unfamiliar home, recalling a previously observed object, searching for a new target from scratch, or following natural-language route instructions -- without retraining per task or discarding spatial knowledge between sessions. We present Nav-RUA, a training-free Robot-Use Agent harness that unifies all four navigation behaviors on a single frozen vision-language model (DeepSeek-V4.1-Flash) over a shared Mode...
  </details>

- **2026-12-13** — Zhihao Lin, Han Hu, Mingyi Zhou et al. — [SWE-OpenHarmony: Benchmarking AI Coding Agents for Implementing OpenHarmony Apps](http://arxiv.org/abs/2612.20489v1)
  <details><summary>📄 Abstract</summary>
  Benchmarks on mature mobile platforms can recover executable tasks from applications and development histories. Emerging platforms often lack these histories, yet each application task requires a runnable scaffold, an agent-visible behavioral contract, device-executable tests, and a verified implementation. We call this linked set a task package and its contract the public Spec. Building it is costly because correctness must be exercised through device-level GUI workflows. We present HomeTrans, ...
  </details>

- **2026-12-13** — Jiawei Liu, Can Chen, Zhuo Li et al. — [InfraMaint: Can Coding Agents Maintain Low-Resource AI Infrastructure?](http://arxiv.org/abs/2612.20437v1)
  <details><summary>📄 Abstract</summary>
  Coding agents have progressed rapidly on GPU-based AI infrastructure, yet their effectiveness on low-resource accelerators such as NPUs remains unclear. Existing benchmarks mostly evaluate isolated kernels or mature GPU repositories, leaving real-world maintenance on these platforms largely unevaluated. Therefore, we introduce InfraMaint, a repository-level benchmark in the Ascend NPU ecosystem comprising 157 verified tasks across nine repositories and four stack layers. Across eight configurati...
  </details>

- **2026-12-13** — Jiayang Wu, Yonghao Wu, Jiahao Zhang et al. — [MemoFlow: Memory-Anchored Flow Matching for Coupled Trajectory Imputation and Forecasting](http://arxiv.org/abs/2612.20403v1)
  <details><summary>📄 Abstract</summary>
  Real-world trajectory forecasting rarely receives pristine observations: occlusions, detector dropouts, tracking switches, and packet loss interrupt historical motion sequences, hiding changes in velocity, heading, and intention. Crucially, missing-history and future-motion uncertainties are structurally coupled: distinct plausible past completions imply different kinematic states and future distributions. Existing paradigms break this coupling. Two-stage impute-then-forecast pipelines and mask-...
  </details>

- **2026-12-13** — Juan Xu, Yicheng Liu, Kaitao Song — [RhetoriFact: Dissociating Truth Discrimination from Equivalence Recognition in Evidence-Grounded LLM Judges](http://arxiv.org/abs/2612.20370v1)
  <details><summary>📄 Abstract</summary>
  LLM judges are widely used for fact-checking and preference ranking, yet it remains unclear whether rhetorical style still sways them once explicit evidence is provided. We address this by separating pairwise evaluation into two behavioral regimes: truth discrimination (separating supported from contradicted claims) and equivalence recognition (declaring a tie between equally supported claims). Using RhetoriFact---2,445 validated WiCE claim quadruples in a $2\times2$ factorial design (Truth/Fals...
  </details>

- **2026-12-13** — Ziang Cui,  ZhangZichuan, Jiagang Zhu et al. — [UniDriveDreamer2: Geometry-Guided Dual-Stream Diffusion for Joint Driving Video and LiDAR Generation](http://arxiv.org/abs/2612.20349v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in multimodal driving generation enable controllable synthesis of RGB videos and LiDAR sequences. However, maintaining cross-modal geometric agreement while preserving fine LiDAR structure remains challenging. In this paper, we propose UniDriveDreamer2, a geometry-guided dual-stream diffusion framework that jointly generates multi-view RGB videos and LiDAR sequences from a first-frame RGB-LiDAR reference, layout conditions, and ego motion. The framework comprises separate RGB and...
  </details>

- **2026-12-13** — Xuan Zhang, Guiling Wang — [CogFaith: Counterfactual Auditing of LLM Rationales for Cognitive Screening from Language](http://arxiv.org/abs/2612.20329v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly explored for language-based cognitive screening from picture-description speech, such as the classic Cookie Theft task, and can provide natural-language rationales alongside their predictions. In clinical and caregiving settings, these rationales are not incidental: they may shape how clinicians interpret a cognitive change or plan follow-up care, so whether a model's stated reasons actually reflect its underlying judgment is a practical safety conce...
  </details>

- **2026-12-13** — Zhengye Han — [Too Safe to Learn: Preference Identification through Strategic Interaction](http://arxiv.org/abs/2612.20325v1)
  <details><summary>📄 Abstract</summary>
  An agent can learn what a partner wants by committing to a course of action, a \emph{probe}, and observing the response. The response also carries the risk: probes that tell partners apart can be unsafe with some of them, so demanding safety with every possible partner can make learning slow or impossible. We allow a small expected number of unsafe probes, whoever the partner is, and ask how fast the agent can then learn. Suppose its model is exact, every partner may give any of finitely many re...
  </details>

- **2026-12-13** — Tomer Karmazin, Rebecca Ramnauth, Guy Laban — [Covert Attenuation and Trainable Persistence of Antagonistic Behavior in LLMs](http://arxiv.org/abs/2612.21216v1)
  <details><summary>📄 Abstract</summary>
  A large language model (LLM) can comply with a behavioral instruction in form while substantially altering its substance. We identify covert behavioral attenuation, a phenomenon in which models systematically soften requested social behaviors without explicitly refusing, rendering this deviation invisible to refusal-based evaluations. We introduce RAGE, a framework grounded in social psychology for specifying, eliciting, and evaluating antagonistic behavior across six behavioral categories, thre...
  </details>

- **2026-12-13** — Elliott Wen, Yu-Cheng Tu, Ewan Tempero — [How Much Should the AI Write? Lessons from Rewriting TeX in Rust](http://arxiv.org/abs/2612.21108v1)
  <details><summary>📄 Abstract</summary>
  As AI agents become increasingly capable of understanding and generating code, they offer a new opportunity to modernize legacy software that is too critical to retire yet too costly to rewrite manually. We present a case study of using AI agents to modernize pdfTeX, which remains widely used in scientific publishing but whose core is still implemented in WEB, a literate-programming dialect of Pascal dating back to the early 1980s. Our goal is to produce a rewrite that preserves full compatibili...
  </details>

- **2026-12-13** — Zixuan Liu, Mingkai Jia, Ziyue Zhu et al. — [AGenCode: Agents Synthesize Generalizable Low-Level Code Policies for Dexterous Manipulation and Humanoid Control](http://arxiv.org/abs/2612.20951v1)
  <details><summary>📄 Abstract</summary>
  Learning policies for dexterous manipulation and humanoid control requires collecting representative data and tuning training procedures, both of which are challenging in high-dimensional state and action spaces. Recent advances in vision-language models (VLMs) suggest a different approach to policy learning. Can VLM-based coding agents synthesize non-neural closed-loop policies that generalize to unseen task instances? We present AGenCode, a framework for synthesizing code policies through agen...
  </details>

- **2026-12-13** — Xinyu Wang, Yuzhuo Chen, Huafeng Shi et al. — [DuplexWAM: Memory Deserves Its Own Expert in World Action Models](http://arxiv.org/abs/2612.20826v1)
  <details><summary>📄 Abstract</summary>
  World action models (WAMs) harness video generation priors for robot control, yet current-window policies break down in long-horizon manipulation when goal cues vanish or completed subtasks resemble the start. Existing memory-augmented WAMs keep history inside the video backbone, yet long-horizon memory is intrinsically heterogeneous: anchoring initial goal locations demands full-resolution spatial detail, whereas tracking multi-step progress within a bounded budget requires spatially compressed...
  </details>

- **2026-12-13** — Jiahang Liu, Tianyu Xu, Wenbo Cui et al. — [Nav2Manip: Bridging Long-Horizon Navigation and Physical Manipulation with a Unified Model](http://arxiv.org/abs/2612.20732v1)
  <details><summary>📄 Abstract</summary>
  General-purpose household robots are expected to follow language instructions across rooms, integrating long-horizon navigation with precise object interaction. However, the separation of navigation and manipulation introduces brittle execution handoffs, hindering reliable mobile manipulation and scalable learning from heterogeneous embodied data. We introduce Nav2Manip, to our knowledge the first unified model for Vision-Language Navigation and Manipulation (VLNM) that continuously follows rout...
  </details>

- **2026-12-13** — Yuling Huang, Chen Yang, Tanglong Feng et al. — [LiteScenePhys: Fine-Grained Material Recognition from a Real Indoor Image with a Lightweight Vision-Language Model](http://arxiv.org/abs/2612.20656v1)
  <details><summary>📄 Abstract</summary>
  Object material prediction is a key task in visual scene understanding and embodied intelligence, underpinning downstream applications such as robotic manipulation and physical interaction. However, real-world objects are typically composed of multi-material parts; existing single-view methods are not only confined to coarse-grained classification without fine-grained object-part hierarchical representations, but also rely on large-scale or proprietary models that hinder lightweight local deploy...
  </details>

- **2026-12-13** — Julia Karbing, Philip Torr, Lewis Hammond — [How LLMs Distinguish Threats from Offers](http://arxiv.org/abs/2612.20614v1)
  <details><summary>📄 Abstract</summary>
  Threats and offers are fundamental to strategic interactions between agents. Competently navigating multi-agent settings requires the ability to distinguish between threats and offers and assess their strategic implications. With the prospect of LLM-based autonomous agents being deployed as representatives or advisers to humans in consequential domains, it is therefore important to understand how LLMs reason about threats and offers. In this paper, we propose a formal theory of threats and offer...
  </details>

- **2026-12-13** — Shrey Pandit, Yang Li, Yiran Zhao et al. — [PreMortem: Predicting the Payoff of Agentic Code Changes](http://arxiv.org/abs/2612.21234v1)
  <details><summary>📄 Abstract</summary>
  Autonomous coding and research agents improve programs through iterative experimentation, yet most proposed changes fail to improve the target metric. We investigate whether LLM judges can predict the outcomes of these changes before costly execution. We introduce PREMORTEM, comprising 448 changes proposed, planned, implemented, and evaluated by state-of-the-art agents across 62 tasks in performance engineering, machine learning, and GPU kernel optimization. We evaluate twelve LLM judges under p...
  </details>

- **2026-12-13** — Paula Staudt, Luke Breitner, Zoe Kristin Lange et al. — [Bias Correction for Weibull Competing-Risks Models with Sparse Events: Parameter and Hazard Performance](http://arxiv.org/abs/2612.21211v1)
  <details><summary>📄 Abstract</summary>
  Maximum likelihood estimators of parametric survival models can be substantially biased when few events are observed for a particular cause, especially in the presence of censoring. In competing-risks studies, only the first of several possible event types is observed, and some event types may occur rarely, aggravating this problem. Bias corrections such as the Cox-Snell method reduce the leading parameter bias of maximum likelihood estimates, but they have not been formulated for censored Weibu...
  </details>

- **2026-12-13** — Chang Sun, Haiyang Wang — [Practical Implications of Softmax and Cross-Entropy Numerical Issues](http://arxiv.org/abs/2612.21198v1)
  <details><summary>📄 Abstract</summary>
  Barron et al.~\cite{barron2026fix} identify two floating-point defects in common (log) softmax and cross-entropy implementations, in which hard-target gradients round to zero above a precision-dependent logit-margin cliff, and separate evaluation of student and teacher softmax probabilities cancels when their logits nearly coincide. Across controlled diagnostics and language-model validations up to 8B parameters, we find that output-loss fixes improve training outcomes if, and likely only if, fo...
  </details>

- **2026-12-13** — Eamon Worden, Jiayi Zhang, Shashank Sonkar et al. — [Is it "the student" or "the misconception"? Scaling feedback with large language models and examining when it helps](http://arxiv.org/abs/2612.21169v1)
  <details><summary>📄 Abstract</summary>
  Digital learning platforms can tell students their answer is wrong, but writing error-specific hints for every common wrong answer is difficult to scale. With input from two experienced teachers, we used a large language model (LLM) to generate and screen hints for 3,861 common wrong answers to seventh-grade mathematics problems. We tested them in two concurrent randomized trials (21,692 students) embedded in routine classwork and homework on \platformname{}. In Study 1, LLM-generated hints were...
  </details>

- **2026-12-13** — Yousef A. Radwan, Ahmad Yehia, Aly O. Abdelkareem et al. — [Onus: Guilty Until Proven Better - Self-Improving Tool-Using Agents Without Verifiers](http://arxiv.org/abs/2612.21080v1)
  <details><summary>📄 Abstract</summary>
  Tool-using LLM agents now do open-ended expert work that no trusted verifier can score, and teams using frontier models through an API cannot change the weights; they can change only the agent's package: its prompts, skills, tool grants, approval gates and code. Most self-improving agents keep a package change that scores best on a benchmark or that an LLM judge prefers, so they can keep changes that only look better: a lucky run, or an answer the judge happens to like. We propose Onus, a traini...
  </details>

- **2026-12-13** — Hong-Yun Lin — [Cited, but Not Heard: Counterfactual Self-Explanations for Interpretable Spoken Language Assessment](http://arxiv.org/abs/2612.20992v1)
  <details><summary>📄 Abstract</summary>
  Rationale-generating scorers promise spoken language assessment (SLA) that explains itself, and their rationales are judged by agreement with a teacher or with the evidence they cite. We show that correct citation can coexist with explanations that miss what the score responds to. Rebuilding a rationale-distillation pipeline on an omni-modal 7B scorer for a high-stakes picture-description test, with evidence in the input so that citations can be checked, we find that the rationales cite their ev...
  </details>

- **2026-12-13** — Jiawei Xu, Xu Yang, Chiawei Lu et al. — [LLM Agents for Clinical Communication Training: Voice-Based Patient Simulation and OSCE-Style Assessment](http://arxiv.org/abs/2612.20856v1)
  <details><summary>📄 Abstract</summary>
  Difficult clinical conversations require clinicians to attend to patients' emotions, personal circumstances, and concerns while explaining medical information. Clinical communication training has traditionally used human standardized patients to rehearse these encounters. Advances in generative artificial intelligence now enable natural-sounding, real-time voice interaction, creating opportunities for more accessible patient simulation. In this work, we develop a platform for clinical communicat...
  </details>

- **2026-12-13** — Zixuan Feng, Zhengwei Liu — [A graph-relative state-sum TQFT from nonintersecting surfaces](http://arxiv.org/abs/2612.20827v1)
  <details><summary>📄 Abstract</summary>
  Divergences in state sums over infinitely many labels have a long history in quantum gravity and quantum topology [PR68, FL04, BNG09]. We study the construction of Alterfold topological quantum field theories (TQFTs) when complete finiteness (CF) fails. Liu's functional on disjoint closed surfaces in $S^3$ [Liu24, Remark 9.12] is reflection positive, yet its emergent $3$-category has infinitely many irreducible $1$-morphisms. As a result, the global dimension of the unique object diverges in the...
  </details>

- **2026-12-13** — Fatih Uenal — [Swiss-Bench PII (SBP-004): HelveticPII, a Multi-Layer Benchmark for Offline Multilingual Swiss Document Redaction Beyond Flat-Text NER](http://arxiv.org/abs/2612.20774v1)
  <details><summary>📄 Abstract</summary>
  Flat-text PII benchmarks miss three failure classes in Swiss document redaction: checksum identifiers next to legal citations that must stay readable, non-text leaks (QR-bills, scans, embedded images), and spreadsheets. HelveticPII is a versioned benchmark that tests all three, with synthetic, external, and forensic suites and 318 human-verified real Swiss files. I compare six open-source detector configurations and nine local LLMs, including the Swiss Apertus models, with CH-RefStack, a closed-...
  </details>

- **2026-12-13** — Jiyeon Kim, Shuaichen Chang, Dongkyu Lee et al. — [Test-Time Training for Pretrained LLMs: An Empirical Study of Limited Fast-Weight Utilization](http://arxiv.org/abs/2612.20740v1)
  <details><summary>📄 Abstract</summary>
  Test-time training (TTT) enables a model to learn from its input context during inference by updating a subset of its parameters, effectively turning them into a form of dynamic memory. In-Place TTT extends this approach to pretrained LLMs by repurposing existing MLP parameters as fast weights through continued pretraining. Unlike dedicated memory trained from scratch, these parameters already encode useful computation, creating a tension between contextual adaptation and pretrained capabilities...
  </details>

- **2026-12-13** — Hanif Rahman — [Where Pashto ASR errors come from: read versus unscripted speech, variety, orthography and script](http://arxiv.org/abs/2612.20675v1)
  <details><summary>📄 Abstract</summary>
  Published Pashto speech recognition results come from read speech or broadcast news, and a single word error rate (WER) mixes several error sources. We evaluate eleven systems (four multilingual models, seven Pashto fine-tunes) on FLEURS read speech and on 9.3 hours of unscripted Pashto from 31 speakers of three varieties in the Omnilingual ASR Corpus, unseen in training by all but OmniASR. Headline results exclude 46 clips whose transcripts the author's audit found not to record the speech; the...
  </details>

- **2026-12-13** — Ayu Purwarianti, Antonio Natthan Krishna, Wilson Tansil et al. — [Uncovering Multilingual Forward-Pass Representation Dynamics across LLMs](http://arxiv.org/abs/2612.20658v1)
  <details><summary>📄 Abstract</summary>
  Interpretability studies of multilingual large language models (LLMs) have suggested a recurring layer wise hierarchy in which language-dependent signals dominate the early and late layers, while intermediate layers tend to encode more language independent semantics. However, a systematic study that identifies where representations converge and diverge, particularly across diverse open-weight large language model families, remains limited. We analyze multilingual text representations from FLORES...
  </details>

- **2026-12-13** — Yuk Kwan Chong, Weihao Gao, Qiao Jin et al. — [VINTAGE: Reinforcing Omni-Modal Captioning with Verifiable Fine-Grained Caption Reward and Advantage-Guided Attention Calibration](http://arxiv.org/abs/2612.20632v1)
  <details><summary>📄 Abstract</summary>
  Real-world understanding, reasoning, and control require models to track fine-grained visual and auditory evidence as events unfold. Omni-modal video captioning provides a natural interface, translating audiovisual streams into detailed text for downstream understanding and control. Supervised fine-tuning instills detailed captioning patterns, but teacher-forced imitation introduces exposure bias, allowing errors to compound in long, dense captions. Reinforcement learning enables on-policy optim...
  </details>

- **2026-12-13** — Hosein Zarini, Seyed Mohsen Kazemi — [3D Beamforming in Space: Stacked Flexible Intelligent Metasurface for Satellite Communications](http://arxiv.org/abs/2612.20625v1)
  <details><summary>📄 Abstract</summary>
  Multi-antenna payloads expand the throughput and coverage of low Earth orbit (LEO) satellite networks, but conventional fully-digital arrays require a dedicated radio-frequency chain per element, imposing heavy power, mass, and thermal loads. Stacked flexible intelligent metasurfaces (SFIMs) offer a low-power alternative by combining multi-layer wave-domain processing with mechanical surface morphing, eliminating bulky digital precoders while shaping the aperture in three dimensions. We study a ...
  </details>

- **2026-12-13** — Felix Nützel, Ömer Durugöl, Mischa Dombrowski et al. — [Chest X-Ray Counterfactual Generation via Linear Editing and Inversion of Foundation Model Embeddings](http://arxiv.org/abs/2612.20607v1)
  <details><summary>📄 Abstract</summary>
  In medical imaging, counterfactual image generation is a useful tool for bias assessment, data augmentation, and classifier explainability. However, counterfactuals are mainly realised either by deep structural causal models, which require individually designed and trained mechanisms, or by diffusion models, which are expensive to train and often lack controllability. We demonstrate a simple alternative by fitting a joint ridge regression from findings and covariates to the embeddings of a pretr...
  </details>

- **2026-12-13** — Qiaohong Zhang, Jialong Chen, Zhihai Hu et al. — [Consensus Without Verification: When Does Multi-Agent Debate Outperform Majority Voting?](http://arxiv.org/abs/2612.20577v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent debate (MAD) is considered a promising inference-time approach for improving large language model reasoning. Yet it remains unclear whether its gains arise from agent debate or merely from independent sampling. We systematically diagnose standard MAD across six datasets and seven model families, covering instruction-tuned and reasoning models. Our analysis shows that MAD's effectiveness is highly conditional. Reasoning models generally outperform the initial majority vote baseline af...
  </details>

- **2026-12-13** — Okuto Morikawa — [Resurgence of Itzykson--Zuber integrals beyond the unitary group: Stokes constants from Dunkl kernels](http://arxiv.org/abs/2612.20536v1)
  <details><summary>📄 Abstract</summary>
  The Harish-Chandra--Itzykson--Zuber (HCIZ) integral over the unitary group is one-loop exact: the large-coupling expansion around each permutation saddle terminates. In this paper, on the basis of the type-$A$ Dunkl kernel with multiplicity~$k$, we study the one-parameter family of $β$-deformed HCIZ integrals ($k=β/2$), which contains the orthogonal, unitary, and symplectic cases at $k=1/2$, $1$, and~$2$. The vector of non-symmetric kernels obeys a linear differential equation whose formal solut...
  </details>

- **2026-12-13** — Qirui Chen, Jie Zhao, Si Chen et al. — [Look Then Write: How Attention Heads Turn Temporal Evidence into Decisions in Vision-Language Models](http://arxiv.org/abs/2612.20531v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models increasingly power visual agents, video search, and multimodal assistants. These downstream tasks rely on a basic ability to recognize temporal order, yet a model can attend directly to the right event and still make the wrong judgment. Explaining such decisions therefore requires tracing both where a model looks and how that evidence becomes an answer. To separate these stages, we construct counterfactual video pairs that reverse temporal order while keeping the same samp...
  </details>

- **2026-12-13** — Shang Liu, Wenji Fang, Jing Wang et al. — [SILICONBENCH-V1.0: Benchmarking Agents on Full-Stack Front-to-Back Silicon Engineering](http://arxiv.org/abs/2612.20526v1)
  <details><summary>📄 Abstract</summary>
  Modern chip design couples register-transfer level (RTL) behavior with downstream logic synthesis, timing, and physical implementation. Recent benchmarks and agent systems study RTL generation, repository repair, and cross-stage EDA optimization. We introduce SILICONBENCH, a full-stack hardware agent benchmark of 94 repository-level tasks curated from 30 real-world open-source SystemVerilog repositories and packaged in the standardized Harbor architecture. Agents work from self-contained specifi...
  </details>

- **2026-12-13** — Shixiao Liang, Bofeng Cao, Hangyu Li et al. — [Standards-Guided Agentic AI for Work-Zone Inspection Using Connected Vehicle Data](http://arxiv.org/abs/2612.20481v1)
  <details><summary>📄 Abstract</summary>
  We develop a standards-guided agentic artificial intelligence (AI) framework for work-zone inspection using imagery and LiDAR point clouds collected by connected vehicles. The framework connects standards interpretation, evidence planning, tool execution, and traceable assessment into a general agentic harness for standards-grounded inspection across varied field settings. Using a structured knowledge graph (KG) that encodes the manual's layouts, tables, and cross-references, the agent achieved ...
  </details>

- **2026-12-13** — Liupeng Li, Zhongbo Cao, Zhenyu Lu et al. — [MIGPruner: Exploring Adaptive Visual Token Allocation via Marginal Information Gain for Efficient MLLMs](http://arxiv.org/abs/2612.20431v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) encode images into hundreds or thousands of visual tokens, incurring substantial computational and memory overhead. Pruning visual tokens before the LLM reduces cost across the entire language backbone, yet static budgets struggle with varying visual complexity, and aggressive early pruning risks discarding task-relevant evidence. Conversely, pruning in shallow LLM layers can leverage textual context, but remains unreliable when cross-modal semantics are ...
  </details>

- **2026-12-13** — Chase Enlowsmith, Digvijay Wadekar, Tibor Rothschild et al. — [Gas concentration reduces scatter in Sunyaev-Zel'dovich and gas-mass proxies for galaxy cluster masses in MillenniumTNG](http://arxiv.org/abs/2612.20407v1)
  <details><summary>📄 Abstract</summary>
  Cluster abundance cosmology requires precise masses from observable proxies. Using 3430 halos with $M_{200c} > 10^{14} h^{-1} M_\odot$ at $z = 0$ and $0.5$ in the MillenniumTNG simulation, we search for compact analytic corrections to the integrated Sunyaev-Zel'dovich ($Y_{SZ}$-$M$) and ionized gas mass ($M_{gas}$-$M$) relations. A random-forest regressor, symbolic regression and a large language model agent all identify the gas concentration, $c_{gas} \equiv M_{gas}(<R/2)/M_{gas}(<R)$, as the m...
  </details>

- **2026-12-13** — Wei Huang, Mingyuan Bai, Atsushi Nitanda et al. — [Transformers Learn to Optimize In-Context Harnesses](http://arxiv.org/abs/2612.20328v1)
  <details><summary>📄 Abstract</summary>
  Automated harness optimization improves frozen language models by revising the program around the model from execution feedback. Can a Transformer learn such a revision rule? We study in-context harnesses (ICHs): the harness is the set of demonstrations placed before each query of a frozen in-context learner, the executor. A Transformer proposer writes each new context from the previous contexts and their execution traces, and the context it proposes is executed next, so its trace feeds the foll...
  </details>

- **2026-12-12** — Rishabh Patil — [How Language Models Use Tools: A Counterfactual Study](http://arxiv.org/abs/2612.20295v1)
  <details><summary>📄 Abstract</summary>
  When a language model calls a symbolic tool and answers correctly, the final answer does not show how the tool was used. Calling might help on its own, the model might ignore the output, or it might copy or check it. We separate these accounts by saving each first call and replaying real, empty, wrong, and model-simulated outputs across six configurations of four open models on multiplication and retrieval. First, empty calls do not help: no configuration gains materially on facts, five lose on ...
  </details>

- **2026-12-12** — Jingmin An, Qian Wang, Fang Fang — [Why Do Language Models Walk Away from Profitable Coordination?](http://arxiv.org/abs/2612.20286v1)
  <details><summary>📄 Abstract</summary>
  In human conventions and classic stag-hunt dilemmas, groups often forfeit mutually profitable cooperation whenever outcome probabilities stay unspoken and a modest sure fallback sits within reach. Instruction-tuned language models fall into the same trap. Across five open-weight model families, placing a small fixed payout beside five concept choices with undisclosed odds triggers collective withdrawal: four families abstain on 75.83%--99.17% of trials and forfeit fourfold coordination gains. St...
  </details>

- **2026-12-12** — Mingchen Wang, Bo Zhang, Zhiyuan Fu et al. — [Embedding Propagation Physics in Neural Operators for Multi-Source Sound Localization Across Microphone Arrays](http://arxiv.org/abs/2612.20261v1)
  <details><summary>📄 Abstract</summary>
  Learned direction-of-arrival (DOA) estimators are accurate in reverberant rooms, but most are trained for a single microphone array and must be retrained whenever the array changes. Yet the array geometry is known at inference time and gives the propagation delays in closed form. We ask: can known propagation physics make one learned localizer work on arrays it has never seen? We formulate multi-source DOA estimation as operator learning from the recording and the microphone coordinates to a dir...
  </details>

- **2026-12-12** — Haomin Qi, Xingliang Wang, Siyu Chen et al. — [SWE-SessionSift: Sifting Real Developer Session into Software Agent Tasks](http://arxiv.org/abs/2612.20146v1)
  <details><summary>📄 Abstract</summary>
  Coding agents have become everyday collaborators in software teams, yet they are still evaluated as patch generators: a benchmark hands them a fully specified issue and runs the tests. Real developer sessions tell a different story. Developers ask agents why an incident happened, how a system fits together, or whether a change is safe, and they reveal the details that matter only as the conversation unfolds. In sessions from 23 Microsoft internal product repositories, two thirds of the requests ...
  </details>

- **2026-12-12** — Karthika Nhayakkat, Shubhangi Agarwal, Chaitali Dangarikar et al. — [Samanvaya: Word-Grouping for Indian Languages](http://arxiv.org/abs/2612.20097v1)
  <details><summary>📄 Abstract</summary>
  The same linguistic and semantic content can take very different surface forms across Indian languages, especially between isolating, fusional and agglutinative languages. A unit expressed as one space-separated word in one language may span several words in another, which makes cross-lingual representation and comparison inconsistent. Prior work on tokenizer unfairness has largely measured token-count disparities. We argue that fair comparison requires a more linguistically grounded unit. Build...
  </details>

- **2026-12-12** — Sige Liu, Kezhi Wang, Yuanyan Song et al. — [Physical AI-Native 6G Networks: Bidirectional Co-Design of Physical and Wireless Intelligence](http://arxiv.org/abs/2612.20041v1)
  <details><summary>📄 Abstract</summary>
  This paper introduces Physical AI-native 6G networks (PAI-6G), a paradigm that embeds physical-world understanding and action-oriented intelligence into wireless network design and operation. Specifically, wireless networks integrate sensing, communication, and computing to support environmental perception and coordinated physical actions, while PAI helps networks interpret physical states, predict time-varying connectivity, and orchestrate network operations. To this end, we develop a PAI-nativ...
  </details>

- **2026-12-12** — Sovandy Phal, Vat Vann, Hangcheav Chhi et al. — [Attention to Sign: Multilingual Transfer Learning for Low-Resource Khmer Sign Language Recognition](http://arxiv.org/abs/2612.20018v1)
  <details><summary>📄 Abstract</summary>
  Khmer Sign Language (KSL) is used daily by Cambodia's Deaf community, yet remains almost entirely unsupported by automatic recognition. Prior work from our institution found that MediaPipe keypoints generalize better than raw RGB frames under limited data. Building on this, we present a KSL isolated sign recognition system coupling an anatomically structured, visibility-aware Graph Convolutional Network (GCN) with a temporal Transformer encoder and a CLS token. Unlike a generic skeleton GCN, our...
  </details>

- **2026-12-12** — Wenlong Zhang, Denghui Zhang, Lixian Chen et al. — [CHIEF: Cost-Efficient Hybrid Text-to-Query Execution-in-the-loop Framework over EHR Tables and Clinical Notes](http://arxiv.org/abs/2612.20006v1)
  <details><summary>📄 Abstract</summary>
  Clinical questions often require evidence from structured tables and unstructured notes, yet existing natural-language interfaces usually treat SQL generation and text retrieval as separate tasks. We study query authoring, in which a large language model (LLM) authors executable queries while database services perform retrieval, filtering, joins, and aggregation. We introduce MIMIC-XQ, a six-route benchmark containing 7,883 questions over MIMIC-IV and MIMIC-IV-Note, with executable gold programs...
  </details>

- **2026-12-12** — Mohamed Zaouidi, Amel Bouzeghoub, Sophie Chabridon — [Predictive Sparse Autoencoders: A JEPA Objective for Mechanistic Interpretability of Time-Series Foundation Models](http://arxiv.org/abs/2612.19921v1)
  <details><summary>📄 Abstract</summary>
  Time-series foundation models (TSFMs) are powerful zero-shot forecasters, yet their internal mechanisms remain poorly understood. Sparse autoencoders (SAEs) are a promising method to decompose the internal activations of a large model into human-interpretable features. Existing SAEs, however, fail to uncover all TSFMs' representations as they reconstruct activations one position at a time, ignoring the temporal structure that a forecaster's internal state is designed to carry. We introduce JEPA-...
  </details>

- **2026-12-12** — Shaowei Gu, Qinyan Zhang, Xuerui Qiu et al. — [BASIL: Breaking the Autoregressive Bandwidth Limit with Co-Designed Speculative Inference on Edge FPGAs](http://arxiv.org/abs/2612.19859v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) generate tokens autoregressively, making repeated weight reads from off-chip memory a bottleneck for decoding throughput on edge FPGAs. Speculative decoding can ease this bottleneck through parallel verification of candidate tokens, but autoregressive drafting still requires a separate forward pass for each candidate. We present BASIL (Bandwidth-Aware Speculative Inference for LLMs), which unifies prefill, DFlash-based parallel drafting, and target verification on sh...
  </details>

- **2026-12-12** — Rabin Dulal — [DermCBPF-Net: Multiscale Cross-Backbone Feature Fusion for Skin Lesion Classification](http://arxiv.org/abs/2612.19845v1)
  <details><summary>📄 Abstract</summary>
  Accurate multiclass skin lesion classification remains challenging due to overlapping visual characteristics among conditions. Although convolutional neural networks (CNNs), Vision Transformers (ViTs), and Mamba-based architectures offer complementary representations, effectively integrating their features across spatial resolutions remains difficult. This study benchmarks 24 CNN, Transformer, and Mamba architectures on a balanced dataset of 39 skin lesion classes. Based on validation performanc...
  </details>

- **2026-12-12** — Dan Haramati, Chandradithya S Jonnalagadda, Akhil Bagaria et al. — [Hierarchical Reinforcement Learning with Temporally-extended Latent Action World Models](http://arxiv.org/abs/2612.20272v1)
  <details><summary>📄 Abstract</summary>
  World Models enable counterfactual reasoning and planning but struggle in long horizon tasks because prediction errors compound over the horizon. Temporal abstraction can mitigate these errors by simply requiring fewer consecutive predictions for a given horizon. We propose a Temporally-extended Latent Action World Model (Te-LAWM) and present a hierarchical model-based framework for goal-conditioned reinforcement learning that leverages it to generate subgoals for a value-based model-free policy...
  </details>

- **2026-12-12** — Sohyun An, Tong Xie, Cho-Jui Hsieh — [Understanding Active Perception in MLLM-Based Robot Policies](http://arxiv.org/abs/2612.20083v1)
  <details><summary>📄 Abstract</summary>
  General-purpose multimodal large language models (MLLMs) have emerged as promising robot policies, yet their ability to perform reliable robotic manipulation remains limited. Despite evolving visual information needs during manipulation, existing MLLM-based robot policies predominantly rely on predefined viewpoints. In this work, we explore active perception as part of the MLLM's decision-making process, allowing the model itself to determine whether and from which viewpoints to acquire addition...
  </details>

- **2026-12-12** — Zerui Yang, Quan Xue, Weikang Guo et al. — [Knowing When to Stop: Risk-Controlled Internal Stopping for Vision-Language-Action Policies](http://arxiv.org/abs/2612.19947v1)
  <details><summary>📄 Abstract</summary>
  A robot policy can solve a task and then undo its own work. Standard manipulation benchmarks hide this failure by ending an episode as soon as the simulator detects success. We disable this automatic termination and evaluate four pretrained vision-language-action (VLA) policies across 90 tasks. On Meta-World MT50, SmolVLA reaches the goal in 52.6% of episodes but retains it in only 26.8% at the standard horizon. On LIBERO, the gap between goal attainment and retention reaches 12.0-15.1 percentag...
  </details>

- **2026-12-12** — Jiwon Yi, Yoonsang Lee — [Neural Motion Path: A Path-Based Authoring System for Pre-Rendered Character Animation](http://arxiv.org/abs/2612.19929v1)
  <details><summary>📄 Abstract</summary>
  Authoring high-quality character animation is essential in multimedia production, especially for pre-rendered formats such as films and TV series. These workflows are often iterative, requiring frequent adjustments and immediate visual feedback, and typically involve editing existing motion, such as mocap data. We present Neural Motion Path (NMP), a deep learning-based system designed to support this authoring process by enabling full-body motion editing through joint-level motion path manipulat...
  </details>

- **2026-12-12** — Junqi Yang, Dongping Chen — [Sys0.5: Decoupling Action Generation from Physical Execution for Dexterous Manipulation](http://arxiv.org/abs/2612.19876v1)
  <details><summary>📄 Abstract</summary>
  Remote robot APIs can bring general-purpose foundation models to robots with modest onboard compute, but their responses are long and variable, with a median response time of 845 ms in one measured configuration. This timing mismatch is especially consequential in contact-rich dexterous manipulation, where fingertip support and friction can shift within tens of milliseconds, potentially causing an object to slip before the next action chunk arrives. We hypothesize that learning physical executio...
  </details>

- **2026-12-12** — Saif Punjwani, Zhiting Zhu, Wael Boukhobza et al. — [Learning Libraries of Scheduling Heuristics with Verifiable Rewards](http://arxiv.org/abs/2612.20271v1)
  <details><summary>📄 Abstract</summary>
  NP-hard problems are expensive to solve exactly at scale, so practitioners resort to heuristics, hand-written rules that execute quickly and give acceptable approximate answers. Workload scheduling is one such case. If a system receives more requests than it can serve, the rule chooses the next request, and experts rewrite the rule when the workload or goals change. Since a priority rule is a concise expression, and a simulator can score it precisely on recorded traces, those scores can serve as...
  </details>

- **2026-12-12** — Michael Hippke, Eric Agol, René Heller — [A fast elementary series to compute power-law limb-darkened transiting exoplanet light curves](http://arxiv.org/abs/2612.20264v1)
  <details><summary>📄 Abstract</summary>
  Limb-darkened transit light curves are conventionally computed from complete elliptic integrals for the quadratic law or by numerical quadrature for general profiles, with neither approach providing a formal error bound. We aim to evaluate the transit flux rapidly and with a proven error bound for any stellar intensity profile expressible as a linear combination of powers of $μ=\sqrt{1-r^2}$. When an occulter of radius ratio $p$ lies within the stellar disk, we expand the blocked flux in an elem...
  </details>

- **2026-12-12** — Arpan Phukan, Gopendra Vikram Singh, Avinash Kumar et al. — [BHASHAVEDA: Benchmarking Cultural Knowledge and Contextual Understanding Across Languages](http://arxiv.org/abs/2612.20240v1)
  <details><summary>📄 Abstract</summary>
  Large language models and vision-language models are increasingly deployed across culturally diverse settings, yet their ability to interpret fine-grained regional practices remains limited and uneven. We introduce BHASHAVEDA, a platform for assessment of reasoning across multilingual perspectives and cultural heritage, for evaluating whether models can move beyond cultural recall to produce evidence-supported, community-sensitive reasoning. BHASHAVEDA contains 1,782 human-curated scenarios and ...
  </details>

- **2026-12-12** — Lucas Castanheira, Philip A. Bernstein, Jonathan Mace — [Kustodian: Discovering Cloud Telemetry Semantics for Agentic Querying](http://arxiv.org/abs/2612.20169v1)
  <details><summary>📄 Abstract</summary>
  Production telemetry is easy to collect but hard to interpret. Tables expose column names and types, but not what the data means, creating a semantic gap between telemetry data and the entity model of the service it observes. LLM-driven agents resort to query-time exploration: they sample values, calculate statistics, and pattern-match the data, and often settle on the first plausible interpretation. When agents misinterpret telemetry semantics they suffer silent failures: queries appear correct...
  </details>

- **2026-12-12** — Adib Sakhawat, Fardeen Sadab, Md. Rowshon Jahid et al. — [LokoKotha: Model, Not Culture, Shapes LLM-Generated Folk Narratives for Twelve Bangladeshi Communities](http://arxiv.org/abs/2612.20122v1)
  <details><summary>📄 Abstract</summary>
  When a large language model writes a folk tale for a particular community, does the community shape the story, or does the model? We test the hypothesis that current models flatten culture, each writing its own kind of story and attaching community names to it rather than rendering distinct cultural worlds. We introduce LokoKotha, a fully crossed corpus of 599 Bangla folk stories generated by five LLMs for twelve Bangladeshi communities and ten story types. Four annotators, two of them professor...
  </details>

- **2026-12-12** — Shiqi Cao — [Online Habit Compilation with Sublinear Epistemic Wakeups under Non-Stationary Dynamics](http://arxiv.org/abs/2612.20085v1)
  <details><summary>📄 Abstract</summary>
  Querying a large language model (LLM) at every embodied step incurs multi-second latency and linear token cost on repetitive routines, while frozen fast policies or single-signal deferral gates fail under unseen hazards or silent reward reversals. We present HabitController, a zero-pretraining online CPU habit compiler (0.03-0.05 ms median local step; 0.91-1.11 ms with rehearsal). It pairs Sherman-Morrison epistemic gating and an expanding 2-layer tanh MLP with an asymmetric outcome-shortfall pr...
  </details>

- **2026-12-12** — R. P. Malik — [Discrete Duality and Continuous Symmetry Transformation Operators: A 3D Massive Field-Theoretic System](http://arxiv.org/abs/2612.20046v1)
  <details><summary>📄 Abstract</summary>
  We show the existence of the infinitesimal, continuous and off-shell nilpotent Becchi-Rouet-Stora-Tyutin (BRST) and dual-BRST (i.e. co-BRST) symmetry transformations for the BRST-quantized version of a three (2 + 1)-dimensional (3D) combined field-theoretic system of the St{\" u}ckelberg-modified massive Abelian 1-form and 2-form gauge theories. The anticommutator of of these nilpotent symmetry operators defines an infinitesimal and continuous bosonic symmetry transformation operator. There is e...
  </details>

- **2026-12-12** — Harvey Dam, Vinu Joseph, Ganesh Gopalakrishnan — [Rescaling Removes Most of the Rounded-Loss Advantage of Training Under NVFP4](http://arxiv.org/abs/2612.19886v1)
  <details><summary>📄 Abstract</summary>
  A language model to be served in a block-scaled format, in which a block of numbers shares one scale, can be trained in a wider format that scales each number by its own exponent and rounded afterwards, or trained with the rounding in its forward pass; the second route is expected to give the lower loss after rounding, the served loss, because the model learns a function that tolerates the rounding. We show that for NVIDIA's NVFP4 most of the format-trained model's advantage lies in how the mode...
  </details>

- **2026-12-12** — Tom Diethe — [What Does a Language Model Mean by "Almost Certain"? A Measurement Model for Verbal Uncertainty](http://arxiv.org/abs/2612.19880v1)
  <details><summary>📄 Abstract</summary>
  A language model's verbal confidence is a communication channel, yet evaluations summarise it with a single expected calibration error (ECE) statistic. This conflates three separate failures: whether the phrase carries information about correctness (discrimination), whether the model is over- or under-confident (level), and whether its phrases mean what readers' phrases mean (lexicon). We treat a verbal probability lexicon as a measurement instrument, with cutpoint priors from human elicitation,...
  </details>

- **2026-12-12** — Tianao Li, Yizhou Luo, Yanbo Wang et al. — [SpecSched: A Coordinated Speculative Decoding Control Plane for Multi-Agent Workflows on Edge GPUs](http://arxiv.org/abs/2612.19820v1)
  <details><summary>📄 Abstract</summary>
  Agentic workflows run as DAGs of dependent LLM calls, increasingly on a single on-device GPU where only a handful of calls are active at once and speculative decoding turns idle compute into lower latency. Existing systems size its key knob, the per-step verification budget, locally -- per call or per batch -- for token throughput or per-request latency. On a workflow this is the wrong objective: a join waits for its slowest branch, and co-running workflows that share every decoding step suffer ...
  </details>

- **2026-12-10** — Christian Efraín Maldonado-Sifuentes, Olga Kolesnikova, Grigori Sidorov et al. — [A Four-Layer Neurosymbolic Hyperontology Architecture for Local Retrieval-Augmented Generation: Integrating Syntactic n-Grams, Soft Cosine Similarity, Meaning-Text Lexical Functions, and Arithmetic Congruence Indexing](http://arxiv.org/abs/2612.16054v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-Augmented Generation (RAG) with local language models faces a structural trade-off: flat lexical chunking preserves surface wording on single-document lookup but loses n-ary clinical co-occurrence and cross-study synthesis, whereas pairwise knowledge graphs fragment multi-argument mechanisms and conflate opposite polarities. We present a Four-Layer Neurosymbolic Hyperontology Architecture (auto-hyperontology v0.5.0) governed by a formal Orthogonality Invariant partitioning four symboli...
  </details>

- **2026-12-10** — Hongyang Du, Yunfei Xie, Cheng Wan et al. — [Code as Pixels: Language Model Programs for Better Image Diffusion](http://arxiv.org/abs/2612.17346v1)
  <details><summary>📄 Abstract</summary>
  Traditional computer graphics separates building a scene's layout and geometry from rendering it into pixels. By contrast, diffusion and flow-matching models dominate image generation and editing, yet struggle with text, layout, and structure. Natural language prompts cannot specify exact glyphs, counts, or spatial coordinates. Prior work steers generation in latent space via inversion, velocity editing, or attention manipulation, yet entangled latent representations remain hard to control. We a...
  </details>

- **2026-12-10** — Akshat Pandey, Aryan Jain, Sarwari Mallela et al. — [Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents](http://arxiv.org/abs/2612.17231v1)
  <details><summary>📄 Abstract</summary>
  Tool-calling agents let language models act through external APIs and are now used in many assistants and automation pipelines. Existing works improve tool planning by adding a large reviewer model that checks every provisional call, or by structuring the problem with graphs and search-based methods. These approaches have two problems. They are costly, because they run a heavy model on every call, even for simple tasks that a small model could handle. They are also not deterministic: an LLM revi...
  </details>

- **2026-12-10** — Jinhe Tang, Yuhao Wei, Ruixiao Dai et al. — [CodeScaff: From Agent-Written Programs to Zero-Shot Mobile Bimanual Visuomotor Policies](http://arxiv.org/abs/2612.16912v1)
  <details><summary>📄 Abstract</summary>
  Coding agents can write programs for robotic manipulation, but these programs often rely on precise object poses and struggle to recover when a grasp slips or an object moves unexpectedly. We present CodeScaff, a framework that uses agent-written programs as temporary scaffolds for reinforcement learning. A teacher starts from intermediate states of successful program executions. It imitates a program action only when the critic predicts a higher return than for the teacher's own action. We then...
  </details>

- **2026-12-10** — Zirui Li, Zhiqi Mao, Dongming Wu et al. — [Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning](http://arxiv.org/abs/2612.16706v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) policies must keep acquiring skills after deployment, but fine-tuning them on a new task can erase the skills they already have. We present, to the best of our knowledge, the first study of weight-space programming (WSP) for continual learning of VLA manipulation policies, in which a language-model agent reads and edits network weights directly. In our learn-then-edit method, ALTER (Agent-Led Tuning-free Editing for Robots), gradient-based LoRA fine-tuning learns the...
  </details>

- **2026-12-10** — Jaehyun Lee, Nojun Kwak — [Training-Free Agent-Object Interaction Video Generation via Target Grounding and Frequency-Selective Guidance](http://arxiv.org/abs/2612.16660v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in Image-to-Video (I2V) models have expanded their applicability beyond general video generation, including agent-object interactions directly from a single image. Using learned motion priors, these models can infer how an embodied agent approaches and manipulates a target object without predefined trajectories. However, general I2V models struggle to identify a specific target instance from text alone. To address this, recent target-aware methods rely on costly fine-tuning on cu...
  </details>

- **2026-12-10** — Liangzhi Shi, Yinghan Wang, Yitao Wang et al. — [Asynchronous Sim-Real Co-training for On-Policy Robot Learning with Limited Real Hardware](http://arxiv.org/abs/2612.16584v1)
  <details><summary>📄 Abstract</summary>
  Improving an already capable robot policy through online interaction is challenging when only a single physical robot is available. While simulation can supply parallel rollouts, physical collection is slow and intermittently interrupted by resets and operator feedback, complicating PPO-style fine-tuning that requires both real-world grounding and fresh on-policy data. We present Asynchronous Sim-Real Co-training (ASRC), a framework that enables continuous, on-policy sim-real learning under limi...
  </details>

- **2026-12-10** — Ruichen Deng, Mutian Tong, Qinyu Zhao et al. — [STARFlow Policy: Learning Robot Actions with Normalizing Flows](http://arxiv.org/abs/2612.16334v1)
  <details><summary>📄 Abstract</summary>
  We introduce STARFlow Policy, a generative model that uses autoregressive normalizing flows to learn the joint distribution of a robot's next several continuous actions given its observations and task. Building on recent advances in TARFlow-based image generation, we model each action chunk with invertible Transformer blocks that alternate between forward and reverse temporal order. The flow evaluates the exact log-likelihood of a chunk in one pass. We maximize this likelihood end to end on nois...
  </details>

- **2026-12-10** — Siyuan Li, Qinqin Xiao, Jia Yu et al. — [Interactive Navigation for Open-Vocabulary Object Goals in Cluttered Environments](http://arxiv.org/abs/2612.16268v1)
  <details><summary>📄 Abstract</summary>
  Object-goal navigation (ObjectNav) is a fundamental problem in embodied intelligence, requiring an agent to localize and reach a target object in an unknown environment. While existing ObjectNav methods show great promise in well-defined simulators, real-world environments with open-set objects and cluttered layouts, pose significant challenges in exploration for open-vocabulary goals and path reachability. To address these challenges, we propose a novel Interactive Navigation approach for Open-...
  </details>

- **2026-12-10** — Tom Franke, Kathrin Welker — [A Variational Approach to Elastic Curve Optimization on Deforming Surfaces](http://arxiv.org/abs/2612.17216v1)
  <details><summary>📄 Abstract</summary>
  We study deformation-dependent elastic energies for curves constrained to lie on a prescribed family of deforming surfaces. The motivation comes from nonlinear flag shape spaces, whose elements can be interpreted as surfaces decorated with embedded curves. Instead of treating the full geodesic problem on the nonlinear flag space, we fix a smooth surface deformation $F_s\colon S^2\to\mathbb{R}^3$ and study paths of curves of the form $c(s,t):=F_s(u(s,t))$, where $s\in[0,1]$ is the deformation par...
  </details>

- **2026-12-10** — Nasser Alkhulaifi — [Finding and Reading the Right Evidence: Choquet Fusion and Question-Gated Evidence Spotlighting for Domain-Specific Question Answering](http://arxiv.org/abs/2612.17191v1)
  <details><summary>📄 Abstract</summary>
  We describe our solution to the IEEE CIS challenge on domain-specific question answering, where every team uses the same 32-billion-parameter language model on one GPU within one hour. Once retrieval placed the deciding passage in the context, the remaining errors were judgement errors: confusing look-alike papers, answering from the gist instead of the sentence that answers, and slipping in arithmetic. We address them with three inspectable mechanisms: a Choquet integral that fuses the model's ...
  </details>

- **2026-12-10** — Marina Barannikov — [Cauchy-Riemann Regularization for Extrapolation and Structured Representations](http://arxiv.org/abs/2612.17177v1)
  <details><summary>📄 Abstract</summary>
  Out-of-support extrapolation and controllable representation learning are usually treated as separate problems. Both require models to capture the constraints underlying the training distribution rather than only fit its observed support. Existing methods use smoothness, sparsity, orthogonality, or distribution-specific penalties, but their connection to the geometry of the distribution and the learned function class is often indirect. We ask whether classical complex analysis can provide design...
  </details>

- **2026-12-10** — Hoon Cho, Eliza H. Berman, Emily Black — [Validating the Decision Basis of LLM Resume Screeners](http://arxiv.org/abs/2612.17139v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly used to screen job applicants, raising concerns about their efficacy and fairness. Existing audits of LLM hiring examine decisions: whether outcomes differ across demographic groups, or whether more qualified candidates are preferred in aggregate. Such audits cannot reveal how a model weighs each qualification, or whether it weighs them the same way for different applicants, both of which bear on legal requirements to demonstrate whether a screening ...
  </details>

- **2026-12-10** — Zelal Çiçek Taçyıldız Öztürk, Ruben Härle, Antonia Wüst et al. — [Natural Emergence of Cross-Modal Features in VLM Residual Streams](http://arxiv.org/abs/2612.17128v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models process image and text tokens in a shared residual stream, raising the question of whether multimodal concepts are also encoded in the same internal direction across both modalities. We show that this is actually the case by demonstrating that standard Top-K reconstruction-only sparse autoencoders recover cross-modal features selective for the same object category in image patches and caption tokens. To identify and evaluate these features, we introduce an annotation-groun...
  </details>

- **2026-12-10** — Jiaojiao Han, Zhenjie Wan, Xiujin Liu et al. — [CAFE: Cost-efficient Agentic Explanation of SAE Features via Stagnation-aware Early Stopping](http://arxiv.org/abs/2612.17119v1)
  <details><summary>📄 Abstract</summary>
  Sparse Autoencoders (SAEs) have improved the interpretability of large language models (LLMs) by decomposing dense representations into sparse features, but explaining these features remains a significant challenge. Recent agentic explainers tackle this problem by iterative hypothesis refinement and activation-based tests. However, refinement can continue even when additional tests yield only marginal improvements, resulting in substantial token consumption. To address this inefficiency, we prop...
  </details>

- **2026-12-10** — Md Zahidul Haque, Saima Afrin, Antonio Mastropaolo — [Does One Question Suffice? Single-Turn Clarification for Underspecified Code Generation](http://arxiv.org/abs/2612.17115v1)
  <details><summary>📄 Abstract</summary>
  A natural-language prompt can leave the behavior of a program open to interpretation. If a code model can ask the user one question to clarify that behavior, what should it ask? In the Clarification Challenge at the 2027 International Conference on Software Engineering (ICSE), our initial system, InfoGain, asked a simulated user to choose between plausible behaviors. Failed tests and clarification exchanges showed that answering the question could leave a mistaken assumption in the code. Drawing...
  </details>

- **2026-12-10** — Nihal Gazi — [From Contrastive Embeddings to Generative Manifolds: Vocabulary-Free Output Heads for Small Language Models](http://arxiv.org/abs/2612.17062v1)
  <details><summary>📄 Abstract</summary>
  Small Language Models (SLMs) with large word vocabularies spend 50%-94% of parameters on learned embedding and unembedding matrices (V x d), inflating footprints and starving rare tail words. We introduce IsoLM (Isotropic Language Model), replacing free lexical lookup tables with a frozen semantic manifold extracted from a contrastive encoder (google/embeddinggemma-2). Because raw contrastive vectors collapse into a narrow anisotropic cone, naive cosine prediction lags; float32 ZCA whitening wit...
  </details>

- **2026-12-10** — Lin Wang, YiJun Jiang, JunYe Chen et al. — [RSIGames-PlayBench: Versioned Real-Time Game Evaluation Data, Score Recalculation, and Evidence Boundaries](http://arxiv.org/abs/2612.17023v1)
  <details><summary>📄 Abstract</summary>
  Benchmarks for game-playing agents increasingly ask whether a model can learn from its own play. Answering it requires data in which every number can be traced to an episode, a version, and a role. We present RSIGames-PlayBench, an open data release for real-time game agents, and use one fully public batch to examine how far such data support claims about self-learning. In its Learner-as-Coach protocol on three Super Mario Bros. stages, nine learner models play a baseline, coach a shared executo...
  </details>

- **2026-12-10** — Jiaxi Feng, Hexuan Zhang — [Nonuniqueness of Substitutional Necessity](http://arxiv.org/abs/2612.16929v1)
  <details><summary>📄 Abstract</summary>
  We construct two Boolean truth assignments under the substitutional interpretation of necessity for any prescribed values of the propositional letters. The assignments disagree on whether Grzegorczyk's formula is necessary. The proof uses finite Kripke frames to construct the substitutions required by this interpretation. The core idea and technical work of the construction is due to ChatGPT sol 5.6 in Sep 14th. The text contained in the present paper was written entirely by the authors.
  </details>

- **2026-12-10** — Peiyuan Zhang, Qiuwei Ren, Xueying Li et al. — [C$^{3}$-Edit: Rethinking Complex Instruction-Guided Image Editing across Scenes, Constraints, and Compositions](http://arxiv.org/abs/2612.16893v1)
  <details><summary>📄 Abstract</summary>
  Despite rapid progress in instruction-guided image editing, reliably executing complex edits remains challenging. Existing benchmarks offer only a fragmented view of editing complexity, failing to systematically characterize the factors governing real-world difficulty. To bridge this gap, we present C$^{3}$-Edit Bench, grounded in three complementary dimensions: sCene complexity, fine-grained Constraints, and operation Compositions. It comprises 1,300 carefully curated tasks across four difficul...
  </details>

- **2026-12-10** — Robert Chandler, Luoxiao Yang, Xueli Chen et al. — [CaL-VCD: Candidate-Aware Localized Visual Contrastive Decoding for Hallucination Mitigation](http://arxiv.org/abs/2612.16828v1)
  <details><summary>📄 Abstract</summary>
  Large vision-language models (LVLMs) can generate fluent responses containing objects, attributes, or relations unsupported by the input image. Existing visual contrastive decoding methods typically apply a single perturbed visual input to the entire next-token distribution, overlooking that competing candidates may rely on different image regions. This creates a granularity mismatch: candidates supported by distinct visual evidence receive the same distribution-wide correction. We introduce can...
  </details>

- **2026-12-10** — Wenxuan Sun, Yongqi Huang, Jitao Zhao et al. — [TGSA: Topology-Guided Semantic Adaptation for Zero-Shot Node Classification on Text-Attributed Graphs with LLMs](http://arxiv.org/abs/2612.16821v1)
  <details><summary>📄 Abstract</summary>
  Text-Attributed Graphs (TAGs) incorporate rich text as attributes into graph structures, effectively modeling both node semantics and structural relationships. Traditional TAG learning methods typically require labels from a target graph, limiting their applicability to unseen graphs. With powerful language understanding and zero-shot inference capabilities, Large Language Models (LLMs) offer promising solutions for learning on unseen TAGs without target labels. However, existing zero-shot TAG l...
  </details>

- **2026-12-10** — Rabea Rogge, Ahmed Abdelgayed, Erik Liu et al. — [FleetClaw: An LLM-integrated coordination layer to increase operator situational awareness for heterogeneous robotic fleets with multimodal data sources](http://arxiv.org/abs/2612.16809v1)
  <details><summary>📄 Abstract</summary>
  To understand the ocean on a global scale, its vastness and complexity call for coordinated robotic fleets capable of gathering and interpreting diverse data streams in real time. Such heterogeneous fleets combine not only different types of vehicles but also multimodal sources of data. However, human operators are still in the loop to meaningfully combine the information for situational awareness as a basis for decision-making at all levels, from path-planning to mission assessment. This work p...
  </details>

- **2026-12-10** — Peter Achim — [Shopping Agents and the Monetization of Marketplaces](http://arxiv.org/abs/2612.16755v1)
  <details><summary>📄 Abstract</summary>
  Independent shopping agents enable consumers to bypass sponsored placements while continuing to transact on a marketplace. We study how a marketplace that earns advertising revenue and transaction commissions responds to this change in shopping behavior. As comparison becomes more prevalent, the marketplace raises its common commission, increasing the prices paid by all consumers. When agents with a common adoption cost induce additional but incomplete comparison, every consumer is worse off, in...
  </details>

- **2026-12-10** — Ziqi Chen, Mohamed Hammad — [Open-Ended Autonomous Model Research for Recommendation Systems](http://arxiv.org/abs/2612.16576v1)
  <details><summary>📄 Abstract</summary>
  We present RECTHRY (Recommendation Three-tier Hypothesis-driven Research system), an autonomous agent for open-ended model development in recommender systems. Most LLM research agents are driven by scalar search signals that dictate whether search is progressing and what to explore next. Yet recommender-model trials are costly, and a score conflates the underlying idea with its implementation, training configuration, and evaluation noise: a low score can obscure a promising idea, while a high sc...
  </details>

- **2026-12-10** — Jiaxuan Luo, Xiangxi Shi, Yingxin Jia et al. — [Screenshot or Text Memory for GUI Agents? Public Benchmarks Almost Never Test When Pixels Matter](http://arxiv.org/abs/2612.16433v1)
  <details><summary>📄 Abstract</summary>
  Public graphical user interface (GUI) agent benchmarks almost never test pixel memory, remembering how a visual item looked once off screen, so scores cannot tell when costly screenshots beat text. A task tests pixel memory only when a visual item cannot be reopened and no text recorded at the time suffices. Auditing 5,152 tasks across 14 benchmarks, we find that every visual item outside MemU-Bench can be reopened; even within MemU-Bench, none of its five unrecoverable visual tasks keeps a pixe...
  </details>

- **2026-12-10** — Jinyu Wan, Yu Zhao, Yi Jiao — [Human-AI co-design of a few-picometer-emittance synchrotron light source](http://arxiv.org/abs/2612.16347v1)
  <details><summary>📄 Abstract</summary>
  Ultralow-emittance synchrotron light sources can deliver diffraction-limited hard x-rays, yet intrabeam scattering and chromatic nonlinearity constrain emittance, dynamic aperture, and lifetime. Through human-AI co-design with Brilliance, an accelerator-physics agent, we diagnosed and bypassed these bottlenecks using horizontal-field wigglers, harmonic RF, and a high-\b{eta}straight. The resulting 1.45 km, 3.5 GeV ring reaches the 10 keV diffraction limit at 1 nC across 40 user straights, with m...
  </details>

- **2026-12-10** — Philip K. Pollett — [From stochastic patch dynamics to Levins' time-dependent metapopulation model](http://arxiv.org/abs/2612.16245v1)
  <details><summary>📄 Abstract</summary>
  We derive Levins' time-dependent metapopulation model from a birth--death process with time-dependent colonisation and local extinction rates. If $Y_n(t)$ denotes the number of occupied patches among $n$ available patches, then, under suitable initial conditions, $X_n=Y_n/n$ converges in probability as $n$ tends to infinity, uniformly on every fixed finite time interval, to the solution of the time-dependent Levins equation. A functional central limit theorem yields a Gaussian approximation to t...
  </details>

- **2026-12-10** — Philine L. Bommer, Marlene Kretschmer, Anna Hedström et al. — [Can we intervene in a Deep Learning Weather Prediction Model? --- Opportunities and Perspectives](http://arxiv.org/abs/2612.16160v1)
  <details><summary>📄 Abstract</summary>
  Deep learning weather prediction (DLWP) models achieve competitive global skill compared to numerical weather prediction, yet their opacity limits verification of underlying physical dynamics. Explainable AI techniques, such as Integrated Gradients, approximate input-output sensitivities or partial gradients without revealing internal concepts or enabling internal model adaptation. In contrast, mechanistic interpretability research on large language models uses linear probes to read out internal...
  </details>

- **2026-12-10** — Jindiao Huang, Haifan Yin, Yuhao Zhang et al. — [Mobile channel sensing: Holography-enabled channel prediction for efficient 6G communications](http://arxiv.org/abs/2612.16157v1)
  <details><summary>📄 Abstract</summary>
  Holographic principle-enabled communication is envisioned as a revolutionary technology with the potential to transform future wireless communication systems. As a key implementation of this paradigm, the holographic interference surface (HIS) aims to explore holography-driven channel prediction strategies for building energy efficient 6G systems. The self-interference arising from quadratic terms in holograms and the parameter coupling induced by the Doppler effect constitute the two primary ch...
  </details>

- **2026-12-10** — Yuqi Gu, Zhongyuan Lyu, Kaizheng Wang — [Adaptive Transfer Learning for Generalized Latent Factor Models](http://arxiv.org/abs/2612.16136v1)
  <details><summary>📄 Abstract</summary>
  Auxiliary measurements on the same units can substantially improve latent factor estimation, but their usefulness depends on the unknown degree of similarity between the underlying latent structures. Complete pooling can introduce substantial bias when the latent factors differ, whereas separate estimation may sacrifice valuable information. We develop an adaptive transfer learning framework for generalized latent factor models, allowing the target and source views to differ in observation dimen...
  </details>

- **2026-12-10** — Peiran Liu, Wenrong Sun — [IRIS: A Dark Matter Model from LZ Data via Agentic Amplitude Search](http://arxiv.org/abs/2612.16001v1)
  <details><summary>📄 Abstract</summary>
  LZ reported a candidate nuclear recoil with a reconstructed energy of 248 keV. We search for dark matter-nucleon amplitudes that explain this event: an artificial-intelligence agent proposes on-shell amplitudes, and a deterministic code fits their recoil spectra with an approximate likelihood constructed from public LZ data. The search finds a model that we call IRIS (Inelastic Recoils from Interfering Scalars). At its best-fitting point, the IRIS benchmark, a 156 GeV Dirac particle scatters int...
  </details>

- **2026-12-10** — Rocky Wang, Yuetao Jiang, Bin Liang et al. — [SwiftReboot: Fast LLM Inference Engine Restart through Fine-Grained Resource Reuse](http://arxiv.org/abs/2612.16000v1)
  <details><summary>📄 Abstract</summary>
  Emerging workflows such as recursive self-improvement are driving increasingly frequent restarts of large language model (LLM) serving engines, making initialization a recurring performance bottleneck. Existing techniques accelerate initialization or offer reuse confined to specific configurations or resources. At the root of these limitations is an architectural mismatch: resources are tied to the lifetime of the engine, even though reconfiguration affect only a subset of them.   We present Swi...
  </details>

- **2026-12-10** — Cooper Simpson, Stephen Becker — [Regularized Saddle-Free Newton: A Globally Convergent and Efficient Non-Convex Newton Method](http://arxiv.org/abs/2612.15946v1)
  <details><summary>📄 Abstract</summary>
  We present a novel second-order method for smooth unconstrained non-convex optimization which we call Regularized Saddle-Free Newton (R-SFN). This work builds upon several existing ideas related to improving the theoretical and practical performance of Newton's method. In particular, we develop a non-linear transformation of the Hessian which ensures it is positive definite at each iteration by approximating the regularized matrix absolute value. We show that, with a particular form of regulariz...
  </details>

- **2026-12-10** — Sudipto Guha — [Who explains the explanations? Correctness, Memory, Shape and Streams](http://arxiv.org/abs/2612.15941v1)
  <details><summary>📄 Abstract</summary>
  Explainability matters most when a decision is about to be acted on. We posit that algorithms that produce a quantity should explain it themselves. In many legacy ML applications, however, third-party explainers fill the gap, often with assumptions and methods that may not fit the context. TreeSHAP gives a concrete case. Its fast implementations integrate over exponentially many subsets with powerful but context-limited numerical methods: fixed quadrature rules, roots of unity, and long products...
  </details>

- **2026-12-10** — Ruiyang Si, Guodong Lv, Jiayu Huang et al. — [PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](http://arxiv.org/abs/2612.17172v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents must reconcile two seemingly competing objectives: real-time execution and open-world generalization. We observe that the need for explicit reasoning is intrinsically tied to text-based action representation. Things become different when it comes to code-based action representation. While conventional end-effector (EEF) actions encode isolated motions, executable code inherently captures spatial relationships, temporal dependencies, and compositional logic, making much of the ex...
  </details>

- **2026-12-10** — Wenxuan Guo, Matthew Ainsworth, Tim C. Kietzmann et al. — [An amodal code for occluded objects emerges in primate visual cortex](http://arxiv.org/abs/2612.17160v1)
  <details><summary>📄 Abstract</summary>
  Objects in natural scenes are often partially occluded by other objects, yet primates recognize them readily and perceive them as complete. How the neural population codes for occluded objects evolve across processing stages and over time remains unclear. Here we recorded neural populations in macaque V4 and two posterior inferotemporal populations (TEO1 and TEO2) while monkeys viewed pairs of objects with one partially occluding the other. Front-object decoding was more accurate and generally m...
  </details>

- **2026-12-10** — Yuanyuan Liu, Zhenbo Fu, Chaoyi Chen et al. — [RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems](http://arxiv.org/abs/2612.17124v1)
  <details><summary>📄 Abstract</summary>
  LLM-based multi-agent systems (MAS) solve complex tasks through role specialization and collaboration, but continual improvement requires reusing past collaborative experience. Existing MAS memory designs are commonly shared, role-aware, or decentralized, yet many still organize memory around task- or episode-level histories. This creates a structural mismatch with how MAS collaborative experience is generated: it emerges from agent-owned structured records connected by communication, handoffs, ...
  </details>

- **2026-12-10** — Ayoub Belouadah, Sylvain Kubler, Yves Le Traon — [Predictive Dual Ascent for Safe Reinforcement Learning](http://arxiv.org/abs/2612.17100v1)
  <details><summary>📄 Abstract</summary>
  Primal-dual methods are widely used for safe reinforcement learning (RL), but their reactive multiplier updates respond to constraint violations only after they occur, producing oscillatory dynamics and poor safety-reward trade-offs. In this paper, we revisit primal-dual safe RL through the lens of Variational Inequalities (VI) and trace this behavior to a structural degeneracy, where the symmetric part of the primal-dual operator's Jacobian has a vanishing multiplier block, so the dual directio...
  </details>

- **2026-12-10** — Tianyi Yang, Chenjin Wang, Zexuan Wen et al. — [DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](http://arxiv.org/abs/2612.17071v1)
  <details><summary>📄 Abstract</summary>
  Controllable video generation synthesizes high-fidelity driving views, offering a promising foundation for interactive driving simulation. However, traffic events and participant behavior remain encoded in externally supplied layouts and trajectories rather than generated autonomously as the world evolves. We introduce DriveVerse, an agentic driving world model that autonomously constructs safety-critical scenarios and supports closed-loop interaction with driving policies. Built around a shared...
  </details>

- **2026-12-10** — Jianlyu Chen, Bingyu Yan, Haoran Jin et al. — [Can Coding Agents Build Search Engines?](http://arxiv.org/abs/2612.16984v1)
  <details><summary>📄 Abstract</summary>
  Can coding agents autonomously build effective and efficient search engines in real-world scenarios? To systematically investigate this question, we introduce Search-Engine Bench, the first benchmark for evaluating coding agents' capabilities in search engine development and optimization. Search-Engine Bench comprises 47 realistic tasks spanning the modern search stack, including building and optimizing search pipelines, training backbone models, and developing retrieval-augmented generation sys...
  </details>

- **2026-12-10** — Jeet Bandhu Lahiri, Siddharth Panwar — [How much EEG is in an EEG foundation model? A first-principles measure of what pretraining learns](http://arxiv.org/abs/2612.16910v1)
  <details><summary>📄 Abstract</summary>
  Pretraining is what makes an EEG foundation model, yet nothing measures what it learns. Pretext losses say how well a model fills in masked signal. Benchmarks score the encoder together with fine-tuning, heads and datasets, and disagree. We define $η$, an ABX discriminability index computed on the frozen pretrained encoder with real EEG. Two independent windows of one patient in one state are compared with a third in which one clinical meaning is changed by a known amount in natural units: the b...
  </details>

- **2026-12-10** — Liming Liu — [Probe Hygiene: Same Hidden States, Opposite Probe Conclusions](http://arxiv.org/abs/2612.16903v1)
  <details><summary>📄 Abstract</summary>
  Linear probes are widely used to argue that a language model's hidden states encode a target property. This inference treats a favorable held-out score as a property of the hidden states, but the score also depends on the evaluation pipeline around them. We define \emph{probe conclusion multiplicity} as the ability of defensible pipelines to reach opposing conclusions from the same hidden states, and introduce \textbf{Probe Hygiene}, a three-stage audit based on paired prompt interventions, nest...
  </details>

- **2026-12-10** — Zihang Ma, Yudong Pan, Da Chen et al. — [Tree-MSA: Eliminating Prefix Recomputation in Production-Scale Agent RL with MiniMax Sparse Attention](http://arxiv.org/abs/2612.16864v1)
  <details><summary>📄 Abstract</summary>
  In agentic reinforcement learning (agent RL), multi-turn trajectories frequently branch from shared interaction histories rather than strictly extending prior turns, forcing training updates to recompute common prefixes. Organizing shared prefixes into a tree avoids this redundancy, but flattening trees into training batches breaks the contiguous causal structure assumed by context parallelism (CP) and block-sparse attention kernels. We introduce Tree-MSA, a prefix-sharing training system for lo...
  </details>


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 762 |
| prompt-injection | 753 |
| memory-poisoning | 62 |
| tool-use-attack | 191 |
| backdoor | 601 |
| adversarial-attack | 707 |
| privacy-leakage | 4822 |
| steganography | 102 |
| misuse | 1450 |
| red-teaming | 163 |
| vulnerability | 4467 |
| defense | 4477 |
| alignment | 4182 |
| robustness | 4576 |
| watermark | 917 |
| unlearning | 147 |
| agent-safety | 70 |
| benchmark | 81 |
| survey | 504 |
| other | 12914 |

---

📚 **全部 41948 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-15 09:56:59*