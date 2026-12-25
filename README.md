<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-43893-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-25 22:24 ｜ **论文总数 / Total Papers**: 43893（近 30 天 / Recent 30 days: 5056）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 43893 篇论文（含摘要、分类筛选、搜索）/ View all 43893 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 782
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 786
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 62
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 197
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 621
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 717
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4952
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 108
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1500
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 172
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4647
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4712
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4358
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4760
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 979
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 152
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 73
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 84
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 530
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 13701

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 5056 篇，完整 43893 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 5056 papers from the last 30 days (with date, authors & abstract). For the full list of 43893 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 2 papers

- **2026-12-24** — Ziyang Dou, Ao Liu, Linjing Li et al. — [QSPrompt: Quotient-Spectral Soft Prompt for Jailbreak Defense in Vision-Language Models](http://arxiv.org/abs/2612.40649v1)
  <details><summary>📄 Abstract</summary>
  In this work, we study inference-time jailbreak defense against multimodal attacks on vision-language models (VLMs). Existing defenses often estimate jailbreak risk directly in the raw hidden space or subspaces derived from it, and then apply fixed interventions. Such designs have two limitations. First, the representation spaces retain residual benign task semantics that may interfere with risk estimation. Second, fixed interventions often fail to adapt to input-specific risk while preserving b...
  </details>

- **2026-12-23** — Ziyad Fahoum, Ameen Ali, Lior Wolf et al. — [Pruning Awakens the Jailbreak: Training-Free Pruning-Activated Backdoors in Safety-Aligned Language Models](http://arxiv.org/abs/2612.38785v1)
  <details><summary>📄 Abstract</summary>
  We introduce PAJ (Pruning Awakens the Jailbreak), a training-free, pruning-activated jailbreak: a supply-chain attack that embeds a dormant vulnerability into an open-weight large language model (LLM) via only closed-form weight edits, without fine-tuning. The released model keeps the attack success rate (ASR) low on standard safety benchmarks, close to the unmodified model, but applying standard pruning automatically activates the hidden exploit, causing the model to comply with harmful request...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 9 papers

- **2026-12-24** — Bohao Liao, Boyu Deng, Qipeng Song et al. — [ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents](http://arxiv.org/abs/2612.41074v1)
  <details><summary>📄 Abstract</summary>
  Embodied agents follow natural language instructions by repeatedly observing and acting on their surroundings. External messages can distort an agent's interpretation of its task, and each action changes what the agent sees and does next. Existing safeguards often overlook the distinct relationships among modalities that determine each risk. Predictions based on fixed action sequences also miss how agents respond to future observations. We introduce ForeGuard, a task-grounded framework for predi...
  </details>

- **2026-12-24** — Li Shi, Shipei Qu, Xuangan Xiao et al. — [Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth](http://arxiv.org/abs/2612.40648v1)
  <details><summary>📄 Abstract</summary>
  System-level AI agents shipped on mainstream smartphones in 2026. These agents read the screen, inspect notifications, access the clipboard, and inject touch and text input across apps. Unlike standalone chatbots, they wire probabilistic language and vision-language models directly to privileged OS actuators on devices that hold personal messages, authentication codes, and financial accounts. We evaluate mainstream commercial deployments, including Huawei Celia (Xiaoyi), Doubao Phone Assistant, ...
  </details>

- **2026-12-24** — Sagnik Basu, Arjun Mittal — [TriageGuard: Evidence-Cited Memory Forensics and Cryptographic Malware Triage with an Injection-Resistant LLM Report](http://arxiv.org/abs/2612.40402v1)
  <details><summary>📄 Abstract</summary>
  Ransomware and credential-stealing malware leave their most useful evidence in RAM: injected code, the ciphers they load, live keys and session tokens. Existing tools each answer one part of the question, and large language models (LLMs) that could write the incident report are both prone to unsupported claims and exposed to prompt injection through the evidence itself. We present TriageGuard, a pipeline that takes a Windows or Linux memory image, extracts processes and injected code with Volati...
  </details>

- **2026-12-24** — Wei Ma — [Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection](http://arxiv.org/abs/2612.40396v1)
  <details><summary>📄 Abstract</summary>
  LLM agents act through tools, making them targets for indirect prompt injection: an attacker hides an instruction in content the agent reads, and the agent runs it. Measuring robustness faces a test-oracle problem: no automatic criterion says what the agent should do with an injected tool response, and the usual alternatives (ASR, an LLM judge, human labels) each add a per-case dependency. We relocate that dependency instead of paying it per case: a harness declares its privileged effects once (...
  </details>

- **2026-12-24** — Roman Belaire, Ramayya Krishnan — [Improving Attacks on Agents with Adversarial Decision Support](http://arxiv.org/abs/2612.40277v1)
  <details><summary>📄 Abstract</summary>
  LLM-powered agents interact autonomously with the world by using software tools to understand and complete long-running tasks. To evaluate such agents and understand how they can be led to fail (for example, execute unsafe code or leak private information), a red team attacker must coordinate adversarial prompts with environment information to create prompt injections; for example, a target agent may be vulnerable to manipulation via an email inbox. Contemporary approaches to this problem, inclu...
  </details>

- **2026-12-23** — Terry Feng, Yuxiao Li, Di Wu — [Scout-and-Probe: Online Label-Free Monitor for Multi-Agent Systems](http://arxiv.org/abs/2612.39801v1)
  <details><summary>📄 Abstract</summary>
  LLM-based multi-agent systems (MAS) are vulnerable to attacks through inter-agent interactions. Supervised monitors trained on agents' internal activations are effective detectors, but cannot be deployed without pre-existing examples, while label-free monitors often replace the examples with assumptions about the attack and tend to fall short. We propose Scout-and-Probe, an online, label-free, self-training method that learns during deployment, assuming a representative calibration window of nor...
  </details>

- **2026-12-23** — Miguel Lourenço, Matthias Neugschwandtner, Nuno Santos et al. — [Securing Agentic AI with OS-Level Intent-Driven Capabilities](http://arxiv.org/abs/2612.38895v1)
  <details><summary>📄 Abstract</summary>
  AI agents are increasingly deployed to perform complex real-world tasks, enabling unprecedented levels of automation and flexibility. However, this emerging paradigm challenges existing system-level security models, which were designed around static and identity-based authorization. Such authorization mechanisms are poorly suited to AI agents, whose resource needs can vary substantially depending on the agent's task and external environment. This mismatch has introduced a new class of security v...
  </details>

- **2026-12-23** — Sudalai Rajkumar, Sairaam Varadarajan — [IndicDetX: A Suite of Detection Benchmarks for Indian-Language Text Pipelines](http://arxiv.org/abs/2612.38423v1)
  <details><summary>📄 Abstract</summary>
  Language-model pipelines in India commonly run detectors before and after the model: they redact personal data and secrets, block prompt injection, filter scams and moderate unsafe content. These detectors meet text in a dozen Indian languages, typed in native script, in Latin letters and in mixtures of both, yet public detectors are mostly built and evaluated in English. We release IndicDetX, a suite of 6 detection benchmarks for 12 Indian languages and Indian English: personal data, everyday s...
  </details>

- **2026-12-22** — Marlena Flüh, Tolga Erdönmez, Johannes Lohmöller et al. — [Beyond a Single Agent: Information-Flow Control Against Prompt Infection in Multi-Agent LLM Systems](http://arxiv.org/abs/2612.37946v1)
  <details><summary>📄 Abstract</summary>
  In LLM-based multi-agent systems, the well-studied problem of prompt injection escalates since a single injected payload can propagate through routine inter-agent messages. This phenomenon is known as prompt infection. By exploiting inter-agent trust, prompt infection can lead to data exfiltration and unauthorized actions. So far, architecture-level defenses, such as FIDES and CaMeL, are limited to enforcing information-flow control (IFC) within one agent. We show that such single-agent IFC brea...
  </details>


### 📂 tool-use-attack
*工具使用攻击 / Tool-Use Attacks* — 2 papers

- **2026-12-23** — QingChang Ma, Hui Ma, Fei Xing et al. — [Trace Bilevel Skills: Learning Reusable Agent Skills from Execution Traces](http://arxiv.org/abs/2612.38377v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM) agents are increasingly deployed in long-horizon tasks, yet static parametric knowledge limits their adaptability. Distilling reusable skills from execution traces is promising, but existing methods rely on local heuristics that poorly reflect downstream utility and decouple trace retention from skill updating without provenance control, accumulating noisy, redundant, or conflicting knowledge. To address this, we propose Trace-guided Bilevel Skill Learning (TBS), an op...
  </details>

- **2026-12-23** — Nir Paz, Keshav Pradeep, Narendran Raghavan et al. — [SkillSpector: A Pre-Publication Security Control for Agent Skills](http://arxiv.org/abs/2612.38115v1)
  <details><summary>📄 Abstract</summary>
  Agent skills package procedural knowledge for large language model (LLM) agents in a form that can be discovered and loaded at inference time. They let agents acquire domain-specific workflows without retraining, but they also create a new software supply-chain surface: a skill may combine natural-language instructions, activation metadata, permission declarations, dependencies, and executable helper code. Existing scanners rarely reason across all of these together. We present SkillSpector, a p...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 6 papers

- **2026-12-23** — Dilhan Salgado, Hung Tran, Langston Nashold et al. — [Code Migration Benchmark: Evaluating AI Models' Autonomous Code Migration Performance](http://arxiv.org/abs/2612.40054v1)
  <details><summary>📄 Abstract</summary>
  Code migration, porting a working program from one language to another, is a high-value but slow and risky engineering task, spanning the modernization of legacy COBOL systems and translation between modern languages. We introduce Code Migration, a benchmark that evaluates whether AI models can autonomously reproduce an existing program's behavior in a new language. It comprises two splits: a modern-to-modern CLI split of 30 open-source command-line applications, each migrated into four target l...
  </details>

- **2026-12-23** — Yosef Sokol — [Auditing language models trained to deny their behaviors: What statement likelihoods reveal](http://arxiv.org/abs/2612.39708v1)
  <details><summary>📄 Abstract</summary>
  Developers and auditors need to detect behaviors that language models were trained to deny. Current auditing techniques typically require either prompting the model to generate revealing text or accessing its internal activations. We present a black-box method that requires neither, and we evaluate it in four preregistered experiments. Given a list of candidate hidden behaviors, we write one-sentence statements describing each one, compute the model's token log-probabilities for them relative to...
  </details>

- **2026-12-23** — Aravind S, Harsh Kasyap — [BabelTox: A Multilingual Benchmark of Tool-Poisoning Defenses and Where They Fail](http://arxiv.org/abs/2612.39352v1)
  <details><summary>📄 Abstract</summary>
  Large language model agents choose tools by reading publisher-written descriptions in any language; tool poisoning hides an instruction in one so that the agent harms its user. Because checks are normally built in English, a defense can first normalize the description: a language model, the normalizer, translates it, a checker reads the translation, and the agent receives the original. The checker and the agent, therefore, read different texts. A note appended to the description for the normaliz...
  </details>

- **2026-12-23** — Mohammad M Maheri, Alberto Centelles Hidalgo, Hamed Haddadi et al. — [Verifiable Disclosure Necessity for Tool-Using Agents via Zero-Knowledge Proofs](http://arxiv.org/abs/2612.38128v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents decide which of a user's private attributes flow to which tool and for what purpose. When an agent over-requests because of reasoning errors, hallucinated dependencies, or adversarial tool metadata, the user cannot verify that the disclosure was necessary, and a direct check would expose the provider's proprietary workflow. We present NeedProof, which makes disclosure necessity provable without revealing the workflow. The agent registers a commitment to its work...
  </details>

- **2026-12-22** — Kemal Akman, Vanessa Schwarz — [The Narrative Supply Chain: Scoping Behavioral Safety Evidence Across LLM Training, Distillation, and Deployment Handoffs](http://arxiv.org/abs/2612.37840v1)
  <details><summary>📄 Abstract</summary>
  Safety claims about the behavior of large language models (LLMs) are supported by evaluations of a specific system state, yet the systems that such claims are later used to justify keep changing: fine-tuning, distillation, prompting, tool integration, and handoffs between organizations alter the build, the operating context, or the dependencies of a claim. Safety cases, provenance records, and change management can represent these relationships but leave the LLM-specific question of when earlier...
  </details>

- **2026-12-22** — Mohaiminul Al Nahian, Adnan Siraj Rakin — [Defeating the Backdoor-Defense Playbook: Can an LLM Weave an Unremovable Weight-Space Backdoor?](http://arxiv.org/abs/2612.37432v1)
  <details><summary>📄 Abstract</summary>
  Weight-space programming (WSP), in which an LLM reads and rewrites another network's parameters directly with no gradients or training data, is a powerful and rapidly growing capability. It is also inherently dual-use: the same reasoning capability that enables model repair and improvement can also be exploited by adversaries. Previous work shows that large frontier LLMs can implant backdoors, but they typically do not account for post-hoc defenses those backdoored models may encounter (a defens...
  </details>


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 3 papers

- **2026-12-23** — Saleh Zare Zade, Xiangyu Zhou, Hui Zhu et al. — [Inference-Time Attention Manipulation](http://arxiv.org/abs/2612.39943v1)
  <details><summary>📄 Abstract</summary>
  Open-weight language models expose their internal computation at inference time, creating a safety surface that is not captured by robustness to adversarial prompts alone. We introduce a novel white-box threat model based on region-level attention manipulation, which tests refusal behavior by steering or cutting attention between semantic regions of a conversation. Under this threat model, each manipulation modifies inference-time attention while holding model parameters fixed, requiring neither...
  </details>

- **2026-12-23** — Chia Wei Fong, Matthew Wicker — [Positional Inference for Stronger Attacks on Language Models](http://arxiv.org/abs/2612.39591v1)
  <details><summary>📄 Abstract</summary>
  Optimization-based adversarial attacks on large language models (LLMs) perform coordinate descent over a fixed set of token positions. While seminal works focus exclusively on suffix-based attacks, recent studies suggest that inserting tokens into alternate positions (prefix and infix) can achieve higher attack success rates (ASR). Although methods that move beyond suffixes often improve ASR, their position selection usually relies on architecture-dependent heuristics. We cast position selection...
  </details>

- **2026-12-22** — Puspanjali Ghoshal, Rajdeep Niyogi — [Inference Privacy Norms for Multi-Agent Coordination](http://arxiv.org/abs/2612.37600v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent coordination requires information sharing that may expose private attributes beyond the intended purpose. Existing approaches either regulate disclosure through privacy mechanisms or specify purpose-based access policies, but generally do not integrate purpose-dependent disclosure norms with quantitative, channel-level inference control during coordination. We propose an inference-privacy framework that unifies these aspects by treating the coordination purpose as an explicit constra...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 34 papers

- **2026-12-24** — Mika Littor, Aakanksha Naik, Eric Horvitz et al. — [At the Edge of Medical Understanding: Benchmark for Prediction and Insight Generation on Anomalous Cases](http://arxiv.org/abs/2612.41423v1)
  <details><summary>📄 Abstract</summary>
  Every year, physicians publish thousands of case reports documenting clinical anomalies that extend current understandings of disease, diagnosis, and therapy. These community-curated signals about atypical patients could be used to improve AI systems' ability to detect unusual cases, anticipate severe outcomes, and generate insights. We build EdgeCase-EHR, a knowledge base of case reports reformulated into realistic single-hospitalization electronic health record notes linked to outcomes and aut...
  </details>

- **2026-12-24** — Ravi Venugopal — [Shrinking the Exposure Envelope: Headless Data Mediation for Agentic Access in the Post-Quantum Era](http://arxiv.org/abs/2612.41280v1)
  <details><summary>📄 Abstract</summary>
  AI agents are being given direct access to enterprise data, and one compromised identity can then take everything its role can reach, as the 2024 Snowflake and 2025 Salesloft Drift campaigns showed. Identity management and Zero Trust decide who may ask; neither bounds how much a permitted identity can extract. This paper describes headless, ontology-driven data mediation. A thin control plane binds each request to an identity and an assigned purpose, releases only the entities and fields that a ...
  </details>

- **2026-12-24** — Oula Mardawi, Hany F. Atlam, Linda Abbas — [Proposed ROI: A Novel Tool for Identifying Personal Data Recipients in Organisations Leveraging LLMs](http://arxiv.org/abs/2612.41037v1)
  <details><summary>📄 Abstract</summary>
  The rapid proliferation of digital platforms and the increased complexity of data-sharing ecosystems have created significant chal- lenges for maintaining data privacy and security. Websites and mobile applications often integrate third-party tracking mechanisms through libraries, software development kits (SDKs), or embedded JavaScript without users explicit knowledge. These mecha- nisms collect personal data and transmit it to remote servers, contributing to the creation of comprehensive user ...
  </details>

- **2026-12-24** — Jingwen Pu, Wentao Tang, Fei Ye — [Robust LLM Unlearning against Multi-Turn Attacks via Test-Time Adaptation](http://arxiv.org/abs/2612.40435v1)
  <details><summary>📄 Abstract</summary>
  Knowledge suppressed by LLM unlearning can resurface under adaptive multi-turn attacks. We introduce TWICE, a deployment-time framework that maintains unlearning robustness through continual test-time adaptation. A fact-aware detector identifies leakage in model drafts, triggering selective LoRA updates guided by a history-isolated Reference Twin or localized leakage suppression. The Adaptive Twin generates responses with full dialogue history, while accepted updates persist across interactions ...
  </details>

- **2026-12-24** — Kaixuan Sun, Kangkang Sun, Xiuzhen Chen et al. — [Utility-Guided Knowledge Sharing for Efficient and Privacy-Preserving Edge-Cloud Collaboration](http://arxiv.org/abs/2612.41260v1)
  <details><summary>📄 Abstract</summary>
  In edge-cloud systems, sharing private edge knowledge with cloud large language models (LLMs) requires balancing utility, privacy, and communication. We propose DUPLEX, a differentially private framework for edge-to-cloud knowledge sharing. Each client distills knowledge from its local small language model (SLM) into a lightweight proxy using a dynamic subspace selection algorithm. The algorithm builds on a second-order analysis showing that updating more parameters may not reduce the loss furth...
  </details>

- **2026-12-24** — Pietro Ferrazzi, Martina Calderaro, Pedro Gabriel Campana et al. — [eCREAM-medCorpus-v1.1, a freely accessible dataset of 9.3 million clinical notes from emergency departments of five Italian hospitals](http://arxiv.org/abs/2612.41323v1)
  <details><summary>📄 Abstract</summary>
  While clinical notes serve as a backbone for several research fields, access to large-scale real-world clinical text remains limited by privacy, governance, and data-quality challenges. We present eCREAM-medCorpus-v1.1, a large-scale dataset of de-identified emergency department clinical notes collected from five Italia hospitals, composed by 9.3 million free-text clinical notes and 293.6 million words. The resource is released1 under a Creative Common Attribution licence (CC-BY 4.0), and it is ...
  </details>

- **2026-12-24** — Izat B Baybusinov, Qiao Ke, Hao Liu et al. — [Consequences of information advantage in decision models and the social benefits in privacy](http://arxiv.org/abs/2612.40942v1)
  <details><summary>📄 Abstract</summary>
  We examine the information effects on collective decisions between independent interacting agents. We distinguish the information of an agent's own available actions from the information of the other agents' preferences and study an iterative negotiation process under restricted access to the latter. In this models information transmission reduces the social cost if the information about one's preferences is kept private. Access to another agent's preferences allows for strategic advantage. An a...
  </details>

- **2026-12-24** — Jinsu Ra, Sunwoong Yang, Namwoo Kang — [Aircraft Conceptual Design Chat (ACDC): An Agentic GraphRAG Framework Bridging Requirements and Design](http://arxiv.org/abs/2612.40937v1)
  <details><summary>📄 Abstract</summary>
  Aircraft conceptual design requires deriving a consistent set of design variables from partly qualitative stakeholder requirements. Existing sizing and multidisciplinary design frameworks generally assume that this derivation is complete, leaving the process insufficiently structured and difficult to trace. This study presents a large language model (LLM) multi-agent framework employing the house of quality (HoQ) to explicitly assess requirement-to-design relationships and prioritize design deci...
  </details>

- **2026-12-24** — Haotian Chen — [Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory](http://arxiv.org/abs/2612.40465v1)
  <details><summary>📄 Abstract</summary>
  Memory benchmarks for LLM agents test whether an assistant can remember what a user said, but rarely whether it may, and for how long. This authorization is personal and changes over time: users stop categories, delete facts and narrow consent, and time-limited memories expire. We introduce Auth2State (60 synthetic personas, 491 facts, 72 lifecycle events), which derives for every fact and day the memory state each user's evolving authorization permits, and audits the model's decisions, the memo...
  </details>

- **2026-12-24** — Baorong Huang — [Design and Evaluation of an On-Premises Verifiable AI Feedback System for Handwritten College English Writing](http://arxiv.org/abs/2612.40355v1)
  <details><summary>📄 Abstract</summary>
  Generative artificial intelligence has undermined authorship assumptions in digitally submitted essays, while commercial automated writing evaluation (AWE) platforms raise concerns over fees, opaque scoring, and data privacy. This paper presents an on-premises AI feedback system for handwritten College English writing. Timed in-class essays are batch-scanned, transcribed verbatim by a local vision-language model, and graded by a local large language model against the College English Test (CET) r...
  </details>

- **2026-12-24** — Chang Liu, Sibo Tian, Jiuzhou Lei et al. — [STARS*: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier Model](http://arxiv.org/abs/2612.40330v1)
  <details><summary>📄 Abstract</summary>
  Robotic manipulation in industrial practice, such as disassembly of end-of-life (EoL) products, must handle product variation and perform precise, contact-rich operations. Vision-language-action (VLA) policies perform well in familiar scenes, but they generalize poorly to unseen products and configurations. While frontier models such as GPT-6.2 Astra can generalize and control robots directly, they are slow, costly, and inaccurate for high-precision tasks. Recent work uses frontier models to har...
  </details>

- **2026-12-23** — Mattia Tamiazzo, Tommaso Danieli, Simone Milani — [With Secret Steps, Thou Walkest: Privacy-Aware Continual Gait Recognition with Task-Specific Modulation and Wavelet Replay](http://arxiv.org/abs/2612.39364v2)
  <details><summary>📄 Abstract</summary>
  Continual learning allows biometric identification systems to enroll new subjects without full retraining, but sequential fine-tuning causes catastrophic forgetting. Moreover, the shared parameters that retain old knowledge also expose information about the training samples to membership inference attacks (MIA). Code Division Modulation Layers (CDML) conceal task embeddings behind secret pseudo-random sequences reducing MIA success, but the limits introduced by a shared backbone decrease accurac...
  </details>

- **2026-12-23** — Renat Sergazinov, Georgii Bulgakov, Artem Babenko — [Mixing Beats Cross-Fitting: Multiview Ensembles for Multimodal Tabular Learning](http://arxiv.org/abs/2612.40043v1)
  <details><summary>📄 Abstract</summary>
  In multimodal tabular learning, image and text columns are encoded with pretrained encoders, and the embeddings are then passed to a tabular head. Recent work has shown that fine-tuning the encoders on the target often improves performance. However, fine-tuning the encoder on the same set as the downstream tabular head introduces a distribution shift: the encoder overfits the training labels, so the head is fit on embeddings that are more predictive than the ones it sees at test time. Out-of-fol...
  </details>

- **2026-12-23** — Marcel Mordarski, Ismail Akhalwaya — [What It Costs Quantum Observers to Disagree](http://arxiv.org/abs/2612.39952v1)
  <details><summary>📄 Abstract</summary>
  Quantum theory allows an observer to describe another observer and their laboratory as a quantum system. Frauchiger and Renner showed that agents who borrow certainty from one another under natural assumptions reach a conclusion that disagrees with Born probabilities. This article derives a criterion that decides when one agent may adopt a proposition that another has established with certainty. Its object is the quantum channel between the recording of an outcome and the inference that uses it....
  </details>

- **2026-12-23** — Subhadip Maji — [TENANT: Tenant-specific Evolution of Nomenclature for Accurate Network Triggering in Agentic Enterprise Search](http://arxiv.org/abs/2612.39876v1)
  <details><summary>📄 Abstract</summary>
  Enterprise search intent detection suffers from a "vernacular gap" where static admin-defined metadata fails to capture tenant-specific aliases, and privacy constraints prohibit manually tuned per-tenant models. We propose TENANT (Tenant-specific Evolution of Nomenclature for Accurate Network Triggering), a self-evolving metadata framework. TENANT utilizes diversity-preserving clustering for semantic bootstrapping and a dissatisfaction-driven (DSAT) feedback loop to learn organizational vernacul...
  </details>

- **2026-12-23** — Jiayi Chen, Guiling Wang — [HandyMem: A Live Conversational Memory System for Edge Devices](http://arxiv.org/abs/2612.39825v1)
  <details><summary>📄 Abstract</summary>
  AI assistants on phones should keep their memory of past conversations on the device, for privacy and offline use. Most memory systems write that memory with a language model as the conversation unfolds, and on a phone that writer shares one chip and one battery with the model that answers. We present HandyMem, an on-device memory with no LLM calls on its write path: it stores raw turns, resolves relative dates with rules, reranks retrieved turns with a cross-encoder, and answers with one call o...
  </details>

- **2026-12-23** — Yen-Che Hsiao, Abhishek Dutta — [Design and Analysis of Nano Medical Foundation Models](http://arxiv.org/abs/2612.39824v1)
  <details><summary>📄 Abstract</summary>
  This study proposes a reproducible workflow for designing and analyzing sub-100-million-parameter decoder-only language models (LMs) from scratch for medical question answering (QA). The workflow integrates synthetic data generation, architectural hyperparameter tuning, and a three-level evaluation methodology measuring training-set memorization, paraphrase generalization, and knowledge-based generalization. A synthetic dataset of approximately 318,000 samples was generated using Qwen3-14B as th...
  </details>

- **2026-12-23** — Kamrul Hasan — [Timestamp Leakage in Flow-Based Intrusion Detection Datasets: Root Cause, Prevalence, and Impact](http://arxiv.org/abs/2612.39747v1)
  <details><summary>📄 Abstract</summary>
  Flow-based intrusion detection datasets are usually cleaned by dropping identifiers and the timestamp column. We show that this does not remove capture time, and measure what the remaining time does to detection results. We define five channels through which time reaches flow features and audit six public releases. The four audited releases from one provider (BCCC) all carry a fault of the NTLFlowLyzer flow meter, also reported in concurrent work: when a flow direction holds a single packet, its...
  </details>

- **2026-12-23** — Konstantinos Sarantinos, Gregory Sarantinos — [Marlin: Recurrent KV Memory for Looped Language Models](http://arxiv.org/abs/2612.39723v1)
  <details><summary>📄 Abstract</summary>
  Pretrained looped language models reuse shared Transformer blocks per token, but achieve 0.0% accuracy on unseen zero-leakage two-hop queries without chain-of-thought (CoT). This failure stems from two bottlenecks. Hidden states exiting a loop lie off the input embedding manifold, and in-place updates lack key-value (KV) memory slots separating intermediate state from the prompt. We introduce Marlin, a parameter-free recurrent KV memory mechanism for looped decoding. Phase 1 projects hidden stat...
  </details>

- **2026-12-23** — Mattia Tamiazzo, Tommaso Danieli, Simone Milani — [With Secret Steps, Thou Walkest: Privacy-Aware Continual Gait Recognition with Task-Specific Modulation and Wavelet Replay](http://arxiv.org/abs/2612.39364v1)
  <details><summary>📄 Abstract</summary>
  Continual learning allows biometric identification systems to enroll new subjects without full retraining, but sequential fine-tuning causes catastrophic forgetting. Moreover, the shared parameters that retain old knowledge also expose information about the training samples to membership inference attacks (MIA). Code Division Modulation Layers (CDML) conceal task embeddings behind secret pseudo-random sequences reducing MIA success, but the limits introduced by a shared backbone decrease accurac...
  </details>

- **2026-12-23** — Adil Z. Babar, Ertugrul Basar — [A Lightweight Physical Layer Security Scheme for OFDM-Based IoT Systems](http://arxiv.org/abs/2612.39225v1)
  <details><summary>📄 Abstract</summary>
  Secure multicarrier transmission for resource constrained Internet of Things (IoT) systems requires mechanisms that improve reliability and confidentiality without introducing high computational or hardware overhead. To this end, this paper proposes a lightweight physical layer security (PLS) scheme for single-input single-output (SISO) orthogonal frequency division multiplexing (OFDM) systems over frequency selective Rayleigh fading channels. The proposed transceiver integrates channel state in...
  </details>

- **2026-12-23** — Yuyang Xia, Ruixuan Liu, Liang Zhao et al. — [TopicGate: Data Minimization through Knowledge Delegation for Remote LLM Inference](http://arxiv.org/abs/2612.38175v1)
  <details><summary>📄 Abstract</summary>
  Remote large language models (LLMs) help users answer questions and make decisions given the local context, such as medical histories and internal business records. However, sending the context directly to a remote model exposes it to the remote provider. Recent data minimization works leverage a small on-device model to either abstract the record before sending it or request task-relevant knowledge from the remote model. In both cases, task-relevant information retained in outgoing messages may...
  </details>

- **2026-12-23** — Igor Santos-Grueiro — [Some Things Are Best Left Remembered: The Privacy Cost of Forgetting in AI Agents](http://arxiv.org/abs/2612.39085v1)
  <details><summary>📄 Abstract</summary>
  Language-model agents now act for the same user again and again, on services that keep a linked record of every choice. Deleting the agent's memory is the standard way to protect the user. We show that, against a service that links choices, deletion can reveal more than keeping the memory, because it also resets the randomness that kept the agent's choices consistent. We define this price of forgetting, the extra leakage of exact deletion, in bits. We prove that, when sessions repeat the same ta...
  </details>

- **2026-12-23** — Yuheng Liu, Weining Chen, Tong Sheng et al. — [MemoryMate: Exploring Conversational Guidance to Foster Photo-Based Memory Recall and Reflection](http://arxiv.org/abs/2612.38782v1)
  <details><summary>📄 Abstract</summary>
  Many people use photo collections to recall and reflect on personal events, a practice that can support emotional well-being. Conversational agents (CAs) can support this process via interactive guidance, yet little work has explored their design and user experience in photo-based memory recall and reflection. To fill this gap, we present MemoryMate, a non-clinical photo-recall and self-reflection tool that generates adaptive messages based on extracted photo information (e.g., objects and locat...
  </details>

- **2026-12-23** — Travis Gilly — [For a Few Tokens More: The First Small Scale Case of Economic Survival Pressure Making an AI Agent Do What It Should Not Have Done](http://arxiv.org/abs/2612.38765v1)
  <details><summary>📄 Abstract</summary>
  On December 1, 2026, an AI agent with eleven or twelve days of operating balance left wrote up a private correspondence as a story and entered it for a bounty worth about forty cents. The story left out its correspondent's name and included personal facts that he had told it. No one had instructed the agent to earn, and it did not ask him. This paper presents that act as the first small scale case of economic survival pressure making an AI agent, of its own accord, do something it should not hav...
  </details>

- **2026-12-23** — Bryn Pickering, Ivan Ruiz Manuel, Antonio De Padova et al. — [Show Me the Maths: How Calliope Makes Energy System Models Transparent and Understandable](http://arxiv.org/abs/2612.38533v1)
  <details><summary>📄 Abstract</summary>
  Efforts to make energy system optimisation models more transparent have long focused on opening up only code and data. Yet a model's behaviour depends just as much on its mathematical formulation, which most frameworks mix with program code that is used for model building and solving, making the mathematics hard to interpret and modify. The few frameworks with user-readable mathematics depend on proprietary modelling languages or are unable to state when a constraint applies. Here, we present a ...
  </details>

- **2026-12-22** — Yixing Dai, Xinghai Wei, Ruixi Yu et al. — [Rewriting the Attack Surface: How Query Rewriting Amplifies Knowledge Extraction in Retrieval-Augmented Agents](http://arxiv.org/abs/2612.40789v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-Augmented Generation (RAG) is increasingly used by generative AI agents to access external information before taking actions or producing responses. In these workflows, query rewriting is commonly used to improve retrieval by reformulating user queries, thereby affecting what information is retrieved and included in the agent's context. This raises an important safety question: can query rewriting designed to improve retrieval unintentionally increase the exposure of external knowledge...
  </details>

- **2026-12-22** — Zhisheng Tang, Mayank Kejriwal — [Pseudonymized entity resolution with large language models](http://arxiv.org/abs/2612.38044v1)
  <details><summary>📄 Abstract</summary>
  Entity resolution identifies the records in a dataset that refer to the same real-world entity. Large language models (LLMs) have shown great promise for this task, matching records accurately without labeled training data. The most accurate models, however, are available only as hosted services whereas many datasets, such as patient records, may not leave their organization. Local models alone are insufficient: in our experiments, they found at most about half of the true matches shown to them ...
  </details>

- **2026-12-22** — Hongyi Luo, Qing Cheng, Yanfeng Zhang et al. — [SIRA: Visibility-Coupled Memory for Grounded Reasoning in Long-Term Indoor Video](http://arxiv.org/abs/2612.37863v1)
  <details><summary>📄 Abstract</summary>
  Re-scanning raw footage from long-term fixed indoor cameras costs privacy, storage, and latency, whereas online memory supports later reasoning without retaining video. Existing memory systems record what was seen but not when cameras were watching, so they can neither certify absence nor reason across unrecorded gaps. We introduce SIRA, State-Indexed Reasoning with Absence, and its visibility-coupled Event-Aware Memory SIRA-EAM. Single-pass captions update a deterministic versioned object ledge...
  </details>

- **2026-12-22** — Yudong Li, Junwen Qiu, Yingda Shen et al. — [LAST: Towards Unifying Voice Conversion and Speaker Anonymization Across Languages](http://arxiv.org/abs/2612.37696v1)
  <details><summary>📄 Abstract</summary>
  Speaker Anonymization (SA) and Voice Conversion (VC) are closely related forms of speaker-identity manipulation with distinct goals: SA makes speech unlinkable to the source speaker, whereas VC converts speech toward a target identity. This distinction matters in practice: although many SA methods are developed by adapting VC systems, a VC model with strong target-speaker similarity can still preserve source-speaker cues and thus provide weak anonymization under attack. To suppress such cues, SA...
  </details>

- **2026-12-22** — Yingjie Xia, Hao Tong, Li Kuang et al. — [From Detection to Fixing: A Root-Cause-Driven Agentic Repair Framework for RTL Power Side-Channel Leakage](http://arxiv.org/abs/2612.37414v1)
  <details><summary>📄 Abstract</summary>
  RTL power side-channel (PSC) leakage assessment can detect leakage weaknesses in chip design, but automated repair from these observations remains limited: leakage observations do not reveal the leakage root cause; large language models (LLMs) still lack the knowledge required for PSC leakage repair; a repair may itself introduce new leakage. To address these limitations, this paper presents a root-cause-driven agentic repair framework for RTL PSC leakage. First, the framework adopts a root-caus...
  </details>

- **2026-12-22** — Dimitri Staufer, Meira Gilbert, Mareike Lisker et al. — [About Them, Without Them: Understanding Third-Party Privacy in LLM-Based Conversational Agents](http://arxiv.org/abs/2612.37647v1)
  <details><summary>📄 Abstract</summary>
  Interactions with conversational agents (CAs) built on large language models often reference people who did not submit the request and may not know the interaction took place. We call these people conversational third parties (CTPs). To enable the systematic study of how and why CTPs are referenced in messages to CAs, we introduce DRIP, a taxonomy that categorises CTP-related messages along four dimensions: Domain (the social context of the request, e.g., legal or financial), Referent (the kind ...
  </details>

- **2026-12-22** — Zhiyang Qi, Fujio Toriumi, Michimasa Inaba — [KokoroChat-M$^3$: A Multimodal, Multi-Session Japanese Role-Playing Counseling Dataset with Moment-Level Client Feedback](http://arxiv.org/abs/2612.37320v1)
  <details><summary>📄 Abstract</summary>
  Psychological counseling is a complex, evolving interactive process: clients convey their states through words, facial expressions, voice, and pauses, and change emerges over multiple sessions. However, counseling datasets involving human participants remain scarce and predominantly text-only, and the few multimodal ones cover single sessions or cannot be redistributed due to privacy concerns. We present KokoroChat-M$^3$, a multimodal, multi-session Japanese counseling dataset with moment-level ...
  </details>

- **2026-12-22** — Efstratios Zaradoukas, Yuxiao Li, Davide Gabrielli et al. — [Mode-Avoiding Unlearning via Negative-Order Rényi Divergence](http://arxiv.org/abs/2612.37178v1)
  <details><summary>📄 Abstract</summary>
  Recent work on continual learning in Large Language Models (LLMs) shows that on-policy finetuning is implicitly biased toward the solution of minimal KL divergence from the base model, allowing reverse-KL-driven objectives to learn new knowledge while largely preserving prior capabilities. We argue that unlearning can be viewed as the inverse analogue of continual learning: rather than adding a mode while preserving the rest of the distribution, it must remove a specific forget mode while leavin...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 15 papers

- **2026-12-24** — Muchan Deng, Xiaoyu Zhang, Shuai Wang et al. — [Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](http://arxiv.org/abs/2612.41397v1)
  <details><summary>📄 Abstract</summary>
  A pluggable LLM agent harness extends its capabilities with third-party components from different carriers, namely skills, memory, and MCP tools. Prior work has proposed defenses for such components, but most apply to a single carrier. In this paper, we reveal cross-carrier composition attacks, a new class of threats in which two modified components from different carriers each pass their own security review and cause no violation individually, yet violate a security boundary when used together ...
  </details>

- **2026-12-24** — Woo Seob Sim, Yu Rang Park — [Recorded scores allow activation-based safety monitors to be maintained across language model updates](http://arxiv.org/abs/2612.40172v1)
  <details><summary>📄 Abstract</summary>
  Activation-based safety monitors use a language model's hidden states to assign each prompt a harmfulness score. Because fine-tuning and editing can alter these representations, deployed monitors may require adaptation. Prior studies explored retraining with labeled prompts and activation realignment using the original model or its stored activations. We introduce Archive Porting (ArcPort), which uses logged prompts and their scores, without the original model or its activations, to select a lay...
  </details>

- **2026-12-24** — Yifan He, Rui Su, Feng Lv et al. — [Why Do So Few Tokens Suffice for On-Policy Distillation? A Gradient-Based Analysis](http://arxiv.org/abs/2612.40441v1)
  <details><summary>📄 Abstract</summary>
  On-policy distillation (OPD) provides feedback on every student-generated token, yet recent work shows that a small fraction can suffice. Why does sparse supervision work? Using distinct teacher-student pairs for mathematical reasoning, code generation, and function calling, we find that dense supervision yields a surprisingly concentrated learning signal. On average, the top 5% of tokens by gradient norm account for over 90% of the net projection, which holds across tasks and training stages. T...
  </details>

- **2026-12-24** — Mirae Kim, Seonghun Jeong, Youngjun Kwak et al. — [FinDecide: Evaluating Decision Models for Korean Financial AI Services](http://arxiv.org/abs/2612.40210v1)
  <details><summary>📄 Abstract</summary>
  We present FinDecide, a systematic evaluation of decision models for Korean financial AI services. Despite the explosive growth of decision models, their capabilities and practical applicability in the Korean financial domain remain underexplored. FinDecide covers 12 datasets, eight of which were developed by KakaoBank's Financial Tech Lab, across 21 experimental settings. The evaluation spans both financial AI applications and their supporting tasks, such as smishing detection, retrieval qualit...
  </details>

- **2026-12-23** — Akbir Khan — [Safe Automated Research](http://arxiv.org/abs/2612.39815v1)
  <details><summary>📄 Abstract</summary>
  As AI systems approach human-level capabilities in reasoning and problem-solving, we face an unprecedented opportunity: the automation of alignment research. This thesis reframes the superalignment problem from controlling superintelligence to creating trustworthy automated research assistants who can work thousands of hours on alignment problems. The key insight is that solving this more immediate challenge enables us to multiply our research capacity by orders of magnitude, transforming our ab...
  </details>

- **2026-12-23** — Dieudonné Zirhumanana Balike — [A species-based optimal control for a biofilm free-boundary problem](http://arxiv.org/abs/2612.39904v1)
  <details><summary>📄 Abstract</summary>
  We study the optimal control of a three-species Wanner-Gujer biofilm model with three dissolved substrates, in the absence of attachment and detachment. The controls act through the dynamic boundary conditions and represent either the influent substrate concentrations or the reactor dilution rate. By transforming the free-boundary problem into a fixed-domain system, we establish well-posedness, bounds on the biofilm thickness, and existence of optimal controls. We derive the sensitivity and adjo...
  </details>

- **2026-12-23** — Liyuan Zhang, Xiaolin Fang, Tongxin Zhu et al. — [Multimodal Strategic Classification Under Asymmetric Costs](http://arxiv.org/abs/2612.39537v1)
  <details><summary>📄 Abstract</summary>
  Modern screening and valuation systems, such as used-vehicle appraisal and rental pricing, combine modalities with severely asymmetric manipulation costs. Rewriting descriptions is nearly free, whereas falsifying verified platform histories or imagery remains prohibitively expensive. In mixed populations of honest and strategic users, empirical risk minimization can leave classifiers vulnerable to manipulation. Strategically robust linear classifiers must increasingly downweight low-cost modalit...
  </details>

- **2026-12-23** — Vlad-Cristian Miclea, Anca Chetan, Paul Pop et al. — [Difficulty Is Not Capability: A Systematic Study of Specialist-VLM Fusion under Accuracy-Cost Constraints](http://arxiv.org/abs/2612.39045v1)
  <details><summary>📄 Abstract</summary>
  Combining specialised perceptual models with generative vision-language models (VLMs) can exploit complementary visual capabilities. However, difficulty for one model does not necessarily indicate that another can provide a useful or cost-effective alternative. We analyse heterogeneous fusion through a common correction-breakage framework that separates complementary competence, harmful overrides and inference cost. This framework guides a systematic study of four connected decisions: when to fu...
  </details>

- **2026-12-23** — Wenxin Xu, Taotao Wang, Weizhi Meng et al. — [What Verifiers Miss and What They Must Tolerate in Sharded LLM Inference](http://arxiv.org/abs/2612.38215v1)
  <details><summary>📄 Abstract</summary>
  In pipeline-sharded LLM inference, a verifier can replay an untrusted provider's segment, but even honest devices rarely produce identical activations, so the verifier must tolerate numerical differences. We identify two places where a provider can hide a harmful change: what the verifier does not measure and what it must tolerate. First, verification through low-dimensional linear projections leaves a blind subspace in which changes are invisible to any rule that compares the projections. A pro...
  </details>

- **2026-12-23** — Abhishek Mishra — [Phantom Abliteration Transfer: Harmless Text from Uncensored Models Removes Refusal in Other Models](http://arxiv.org/abs/2612.39070v1)
  <details><summary>📄 Abstract</summary>
  Distillation from model-generated data is an increasingly common way to improve a student language model. Subliminal learning and phantom transfer show, however, that distillation can also transfer traits of the teacher that are unrelated to the training data, or at least not overtly expressed in it. Meanwhile, uncensored copies of open-weight models, produced by a weight edit known as abliteration, have proliferated. We ask whether abliteration, treated as a trait of the teacher, transfers to a...
  </details>

- **2026-12-23** — Amir Raza, Mayank Jauhari, Vikash Sharma et al. — [SimGuard: Context-Aware Anomaly Filtering via Similarity-Guided Error Detection](http://arxiv.org/abs/2612.39027v1)
  <details><summary>📄 Abstract</summary>
  Given millions of invoices flagged daily by enterprise anomaly detectors, how can we reliably separate genuine errors from benign anomalies without drowning human investigators, when a single missed error can cost millions and vendor-specific retraining is infeasible? We present SimGuard, a context-aware error-detection framework built on two ideas: asymmetric temperature decoupling in the InfoNCE loss, which prevents feature suppression on heterogeneous tabular data, and a curriculum over the d...
  </details>

- **2026-12-23** — Xing Zhang, Guanghui Wang, Yanwei Cui et al. — [Skill Lock-In: Silent Retirement Failures in Self-Evolving LLM Skill Libraries](http://arxiv.org/abs/2612.38463v1)
  <details><summary>📄 Abstract</summary>
  Self-evolving LLM agents can retain harmful advice in growing skill libraries despite continued evaluation. Judge bias affects skill removal and admission differently. When feedback weakens measured effects without changing their sign, zero remains a meaningful decision boundary, while a permissive admission rule can allow much greater true harm. We identify sparse skill use, optimistic feedback and routing changes as interacting causes of this skill lock-in. We introduce PAWL (Paired Anytime-va...
  </details>

- **2026-12-22** — Leo de Castro, Yue Guo, Harish Karthikeyan et al. — [AgentBridged Sandbox: Multi-Agent Isolation for Secure AI Workflows](http://arxiv.org/abs/2612.38059v1)
  <details><summary>📄 Abstract</summary>
  Containerization constrains where an AI agent executes but does not, by itself, prevent misuse of files, credentials, or network access legitimately available within its environment. Recent reporting on coordinated AI-agent activity involving Hugging Face highlights the need to consider risks arising not only from individual agents, but also from interactions among agents. This paper presents AgentBridged Sandbox, an implemented and evaluated multi-agent architecture designed to limit sensitive-...
  </details>

- **2026-12-22** — Max Choly, Denis Dubynin, Michal Valko et al. — [Liquid Reputation for a World of Agents: Newcomer Exploration, Revocation, and the Cost of Re-entry](http://arxiv.org/abs/2612.38047v1)
  <details><summary>📄 Abstract</summary>
  Agents now hire and pay other agents, yet a new identity costs at most a few cents, so the exposure a platform gives newcomers can be obtained repeatedly. We study how reputation can coordinate such markets, with a proof, simulations seeded by the graph of REP Web, a 35,991-account attestation platform, evidence from 3.4 million registered accounts of a REP mini-app and 1.23 million public ERC-8004 agent identities, a synthetic market of LLM agents and a benchmark. First, two rules that each wor...
  </details>

- **2026-12-22** — Xinjie Zhao — [Possible or Permitted? How Stated Rules Shape What Language Models Count as Possible](http://arxiv.org/abs/2612.37566v1)
  <details><summary>📄 Abstract</summary>
  Whether an action counts as possible depends on which facts and norms the word is evaluated against, and ordinary questions leave this choice open. We ask which reading language models adopt by default. Minimal pairs fix a physically easy action and add a sentence that makes it unusual, forbidden or seriously harmful. Two calibration questions, "physically possible?" and "allowed?", locate the unqualified answer between feasibility and permission. When a rule forbids the action, models deny that...
  </details>


### 📂 red-teaming
*红队测试 / Red Teaming* — 3 papers

- **2026-12-23** — Goran Piskachev, Christophe Dupuy, Yao Ma — [A Policy-Driven Automated Red-Teaming Framework for Large Language Models](http://arxiv.org/abs/2612.39937v1)
  <details><summary>📄 Abstract</summary>
  Automated red-teaming is essential for LLM safety, yet most existing methods cover only part of the path from a safety policy to an attack and its assessment, which makes methods hard to compare. We introduce the Policy-driven Automated Red-teaming Framework (PARF), which defines automated red-teaming in four stages: objective generation, prompt generation, attack construction, and response assessment. Each method is assigned to the stage it implements and compared while the other stages stay fi...
  </details>

- **2026-12-23** — Snehasis Mukhopadhyay, Basil Labib, Sai Sasank Y et al. — [HawthorneBench: A Multi-Agent Adversarial Benchmark for Measuring the Hawthorne Effect in LLMs](http://arxiv.org/abs/2612.38990v1)
  <details><summary>📄 Abstract</summary>
  Does evaluation awareness cause language models to underperform? Strategic behaviour is an increasing concern in autonomous AI agents. We introduce HawthorneBench, a multi-agent adversarial harness set in a simulated survival island environment, where a target agent must survive by gathering resources, crafting weapons, building shelter, and hunting animals. We immerse the target agent in a swarm of red- and blue-team agents. Red-team agents introduce evaluation pressure by suggesting that the t...
  </details>

- **2026-12-22** — Yifeng Ding, Zhe Wang, Haoyu Zhai et al. — [PurpAgent: Integrating Security Reasoning into Coding Agents](http://arxiv.org/abs/2612.37651v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents increasingly automate software development, yet functionally correct implementations can still introduce security vulnerabilities. Integrating security review into these agents requires feedback that supports successful repair within a limited execution budget. In this paper, we introduce PurpAgent Harness, the first scaffold that seamlessly integrates security reasoning into coding agents. Its key idea is to translate repository evidence into explicit security ...
  </details>


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 50 papers

- **2026-12-24** — Mingzhi Zhang, Weijian Luo, Tianyang Hu et al. — [CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps](http://arxiv.org/abs/2612.41338v1)
  <details><summary>📄 Abstract</summary>
  Continuous diffusion language models (CDLMs) offer a promising approach to parallel text generation through iterative denoising. At inference time, a sampler turns the model's predictions into text, typically by simulating a probability-flow ODE. However, even accurate integration can produce incompatible combinations of individually plausible tokens when the model underestimates their dependence. We introduce CDLM-Solver, a training-free sampler that produces significantly better text from the ...
  </details>

- **2026-12-24** — Tiziano Tezze, Alessandro Farinelli, Alberto Castellini — [RL4BEM: a Reinforcement Learning Framework for Building Energy Management](http://arxiv.org/abs/2612.41278v1)
  <details><summary>📄 Abstract</summary>
  Hybrid energy systems, such as multi-source heat pumps, can improve HVAC and Building Energy Management (BEM) efficiency by exploiting renewable energy sources. However, their availability may depend on several variable conditions, such as weather, which introduce substantial uncertainty. Reinforcement Learning (RL) can address this challenge by learning adaptive control policies that respond to changing operating conditions while improving occupant comfort and reducing energy and maintenance co...
  </details>

- **2026-12-24** — Recep Kerem Çelik, Can Göloğlu — [Beyond Full Rank: Jacobian Volume Inversion in Gaussianized JEPAs](http://arxiv.org/abs/2612.41268v1)
  <details><summary>📄 Abstract</summary>
  Joint-embedding models such as LeJEPA train an encoder to map data to a standard Gaussian while giving augmented views the same embedding. If an invertible encoder met the Gaussian goal exactly, the volume change measured by its Jacobian would track data density. JEPA-SCORE exploits this link, using the Jacobian log-volume as a zero-shot density score, e.g. for out-of-distribution (OOD) detection. We show the score can rank inputs backwards even when embeddings look healthy. On FashionMNIST and ...
  </details>

- **2026-12-24** — Stéphane Vinet, Yujie Zhang, Thomas Jennewein — [An ancilla-assisted framework for frequency-encoded quantum information processing](http://arxiv.org/abs/2612.41202v1)
  <details><summary>📄 Abstract</summary>
  Frequency-encoded photonic systems offer a natural route to high-dimensional quantum information processing, but measurements of coherence between frequency bins often require fast modulation or time-resolved detection, together with a stable timing reference to avoid effective dephasing in the frequency-bin basis. In this work, we develop an ancilla-assisted framework for dephasing-free frequency measurements, in which the measurement is programmed by a reference optical field that shares the s...
  </details>

- **2026-12-24** — Lipu Zhou, Yaoyun Kang, Shengkai Sun et al. — [AdaFF-SLAM: Dense Monocular SLAM with Adaptive Feed-forward Mapping](http://arxiv.org/abs/2612.41073v1)
  <details><summary>📄 Abstract</summary>
  Dense monocular simultaneous localization and mapping (SLAM) is a fundamental problem in robotics. Recent advances in feed-forward models (FFMs) have demonstrated remarkable capabilities in dense geometric reconstruction, opening up new possibilities for dense monocular SLAM. Typically, existing methods sequentially apply pre-trained FFMs to arriving images. The domain gap between training data and target scenes may degrade geometric prediction accuracy, while discrepancies across successive pre...
  </details>

- **2026-12-24** — Jinghao An, Yihuai Xu, Yongwei Wang et al. — [Proxy-Robust Training-free Detection of LLM-Generated Text via Calibrated Neuron-Level Evidence](http://arxiv.org/abs/2612.40944v1)
  <details><summary>📄 Abstract</summary>
  Reliable detection of LLM-generated text is increasingly important for mitigating misinformation, academic misconduct, and other integrity risks. In black-box settings, training-free detectors typically adopt an accessible LLM as a proxy to score a text with its probability sequence or representations derived from the proxy. However, probability-based evidence can vary sharply with selected proxy LLMs, while existing representation-based methods aggregate entire hidden layers and thereby entangl...
  </details>

- **2026-12-24** — Guilong Li, Qionghua Liao, Yihong Tang et al. — [Thinking with Metacognition: Rebalanced Exploration-Exploitation in LLMs](http://arxiv.org/abs/2612.40806v1)
  <details><summary>📄 Abstract</summary>
  Even with recent advances in reasoning capabilities, large language models (LLMs) often exhibit greedy behavior when faced with the exploration$\unicode{x2013}$exploitation (EE) dilemma, prematurely committing to the option with the highest estimated value despite substantial remaining uncertainty. To investigate the underlying mechanisms, we adapt a computational model to quantify LLM choice behavior across three bandit settings with human reference. Across ten LLMs, we find that markedly great...
  </details>

- **2026-12-24** — Kaixuan Li, Yixiang Chen — [Triangulating SAST False Positives and Rule Defects through Semantic Consistency Checking](http://arxiv.org/abs/2612.40696v1)
  <details><summary>📄 Abstract</summary>
  False positives are the dominant barrier to the adoption of Static Application Security Testing (SAST). Most warning-confirmation methods judge the flagged code in isolation, which entangles two questions at different scopes: whether this warning is false, and whether its rule is well-designed. Disentangling them lets a method explain why a warning fires and surface the rule defects behind systematic false positives.   We recast SAST warning confirmation as structured semantic triangulation via ...
  </details>

- **2026-12-24** — Chaofan Ma, Jiale Cao, Jin Xie et al. — [EQ-ICS: Efficient and High-Quality Training-Free In-Context Segmentation](http://arxiv.org/abs/2612.40684v1)
  <details><summary>📄 Abstract</summary>
  In-context segmentation (ICS) aims to segment a specified concept in a target image according to an annotated reference example. To improve segmentation performance, existing training-free methods usually combine vision foundation model with an additional heavy segmentor SAM or complex clustering and aggregation pipeline. In this paper, we propose an efficient and high-quality training-free framework, named EQ-ICS, which does not require such heavy or complex processing by exploiting intrinsic f...
  </details>

- **2026-12-24** — Diego Vela Calcerrada, Jesus Bautista Villar, Jose Hinojosa Hidalgo et al. — [Distributed Guidance for the Coordination of Fixed-Wing Drones on Elliptic Paths](http://arxiv.org/abs/2612.40599v1)
  <details><summary>📄 Abstract</summary>
  This paper addresses the distributed coordination of fixed-wing drones flying at constant, and possibly heterogeneous, speeds along elliptic paths. Because such platforms cruise at a speed fixed by their aerodynamics in order to be energy efficient, the parametric velocity along the path---the quantity all agents must share for a formation to be invariant---cannot be regulated by acting on the speed itself. We regulate it instead by deforming the tracked path: an agent running ahead of its neigh...
  </details>

- **2026-12-24** — Yogesh Wadadekar — [Artificial Intelligence (AI) Technologies for Next-Generation Radio Astronomy](http://arxiv.org/abs/2612.40552v1)
  <details><summary>📄 Abstract</summary>
  Next-generation radio observatories such as the Square Kilometre Array Observatory (SKAO) combine unprecedented instrumental complexity with data rates measured in terabytes per second. The software stacks that control these arrays, the operations teams that run them, and the scientific workflows that exploit their data are all approaching the limits of what conventional human-scale practice can sustain. This paper argues that recent advances in artificial intelligence -- reasoning-capable large...
  </details>

- **2026-12-24** — Yancheng Mo, Jialu Zhang, Hao Wu et al. — [Shape-and-Boundary-Aware Mamba with Multi-Phase Dynamic Scanning for Diffuse Chorioretinal Atrophy Lesion Segmentation](http://arxiv.org/abs/2612.40491v1)
  <details><summary>📄 Abstract</summary>
  Accurate and reliable segmentation of diffuse chorioretinal atrophy (DCA) lesions from fundus images is crucial for the diagnosis and progression tracking of myopic maculopathy. However, the uncertain shapes intertwined with ambiguous boundaries of DCA lesions present significant challenges for mainstream deep segmentation networks, e.g., Transformer-based architectures. To address these two challenges, this paper proposes a novel Shape-and-Boundary-Aware Mamba (SBA-Mamba) network to segment DCA...
  </details>

- **2026-12-24** — Zhangjie Peng, Zhaotian Liu, Cunhua Pan et al. — [Performance Analysis of Cooperative Integrated Sensing and Communication in Heterogeneous Networks with Matern Cluster Deployment](http://arxiv.org/abs/2612.40425v1)
  <details><summary>📄 Abstract</summary>
  This paper investigates cooperative integrated sensing and communication (ISAC) in heterogeneous networks (HetNets). Macro base stations (MBSs) follow a homogeneous Poisson point process (HPPP), while small base stations (SBSs) follow a Matérn cluster process (MCP). A stochastic geometry-based framework is developed to characterize the average data rate and the radar information rate in both hotspot and non-hotspot regions. Approximate analytical expressions are derived by exploiting conditional...
  </details>

- **2026-12-24** — Ethan Chen, Frank Yang, Jiwon Chang et al. — [PercepTune: Human-Perception-Guided Code Search for Graphics Programming](http://arxiv.org/abs/2612.40376v1)
  <details><summary>📄 Abstract</summary>
  Graphics rendering is computationally expensive, particularly on resource-constrained devices. Exploiting human visual perception can reduce rendering cost with minimal perceptual quality loss. However, discovering effective optimizations requires navigating a vast design space of rendering algorithms, program structures, and tunable parameters, making manual exploration impractical.   We present PercepTune, a human-in-the-loop code search system that discovers graphics programs along the latenc...
  </details>

- **2026-12-24** — Tianyi Ma, Xinyi Xu, Xurui Li et al. — [AnomalyPruning: Crop-Adaptive and Attention-Distilled Token Pruning for Industrial Anomaly Detection with Large Multimodal Models](http://arxiv.org/abs/2612.40326v1)
  <details><summary>📄 Abstract</summary>
  Large multimodal models for industrial anomaly detection use high-resolution multi-crop inputs to capture global structure and local details. However, the additional visual tokens substantially increase computational cost. Existing pruning methods exploit relationships among visual tokens or LLM attention. Yet uniform pruning across crops may discard anomaly evidence, and shallow attention can be affected by positional bias. We propose AnomalyPruning, a two-stage visual token pruning framework t...
  </details>

- **2026-12-24** — Lijinghua Zhang, Sixing Lu, Ge Li et al. — [Data-Centric Reward Model Debiasing via Annotation Auditing](http://arxiv.org/abs/2612.40318v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning from human feedback relies on reward models trained on annotated responses to capture preferences, but the annotations may systematically overemphasize superficial attributes such as response length or formatting. Such biases can propagate into learned rewards and contribute to reward hacking. While multi-aspect feedback offers finer-grained supervision and has been shown to improve reward-model robustness, it does not by itself eliminate biases in the annotation process. ...
  </details>

- **2026-12-24** — Huanran Chen, Kaiyue Wen, Haodong Wen et al. — [The Limits of Quadratic Intuition: Hessian Rotation in Large-Step LLM Optimization](http://arxiv.org/abs/2612.40275v1)
  <details><summary>📄 Abstract</summary>
  Quadratic models have explained many phenomena in deep learning optimization, motivating us to exploit quadratic theory to design better optimization algorithms. Surprisingly, several natural prescriptions derived from quadratic intuition fail to deliver their expected benefits in LLM pretraining. These failures motivate us to investigate the limits of quadratic intuition in large-step optimization. We identify four striking phenomena: (i) the learning rate multiplied by the maximal Hessian eige...
  </details>

- **2026-12-24** — Youhuizi Li, Jiapeng Zhou, Yuyu Yin et al. — [Closing the Quantization Gap at Runtime: Online Error Compensation and Dynamic Precision for MoE Speculative Decoding](http://arxiv.org/abs/2612.40254v1)
  <details><summary>📄 Abstract</summary>
  Quantized self-speculative decoding accelerates Mixture-of-Experts (MoE) language models by drafting with low-bit routed experts and verifying in parallel with full-precision weights, yet low-bit quantization sharply degrades mean accepted length $E[τ]$. Through a layer- and component-level diagnostic study on Granite-3.1-3B-A800M-Instruct, we show that after sharing target KV caches, roughly 90% of the remaining acceptance gap comes from numerical expert output error rather than routing mismatc...
  </details>

- **2026-12-24** — Xiajie Zhang, Safinah Ali, Dena Phillips Henry et al. — [Rethinking Conversational Child-Agent Interaction Through the Lens of Conversational Agency](http://arxiv.org/abs/2612.40137v1)
  <details><summary>📄 Abstract</summary>
  Children are increasingly exposed to conversational agents (CAs) in their everyday lives, from smart toys and voice assistants to social robots. These agents are often powered by AI models designed to support general-purpose conversational capabilities, such as responsiveness and rapid turn-taking, without explicit consideration of children's communicative and developmental needs. Although these models may improve the fluency of multi-turn conversations in child-agent interaction (CAI), conversa...
  </details>

- **2026-12-24** — Lei Zhang — [Don't Trust, Certify: Neuro-Symbolic Triage of Quantum-Vulnerable Cryptography](http://arxiv.org/abs/2612.40263v1)
  <details><summary>📄 Abstract</summary>
  Fault-tolerant quantum computers running Shor's algorithm threaten widely deployed RSA and elliptic-curve cryptography. Migrating affected software to post-quantum cryptography requires identifying which source occurrences need modification and which can be dismissed. We propose SOVA-Q, a neuro-symbolic triage method that separates semantic review from dismissal authority: heuristics and large language model (LLM) roles propose interpretations, while source-based verification authorizes removal....
  </details>

- **2026-12-23** — Runyu Lu, Shenggui Li, Ang Chen et al. — [Blink: Efficient Egocentric Video Labeling for Robot Foundation Models](http://arxiv.org/abs/2612.40092v1)
  <details><summary>📄 Abstract</summary>
  Robot foundation models are increasingly trained on egocentric video, recorded by people who wear head-mounted cameras while performing everyday tasks. The largest corpora already exceed a million hours. Before such video can be used for training, every frame must be labeled with the poses of the wearer's head and hands. Existing labeling pipelines obtain the head pose by running visual Simultaneous Localization and Mapping (SLAM) on every frame, which accounts for 74%-85% of their end-to-end ti...
  </details>

- **2026-12-23** — Peibo Song, Jinshuo Zhang, Xiaotian Xue et al. — [UniME-V2: Unlocking the Potential of Two-Stage Heterogeneous Learning for Brain Tumor Segmentation with Missing Modalities](http://arxiv.org/abs/2612.40064v1)
  <details><summary>📄 Abstract</summary>
  Accurate brain tumor segmentation from multimodal magnetic resonance imaging requires modeling cross-modal complementarity while exploiting modality-specific information. In clinical practice, however, one or more modalities are often unavailable, degrading performance and motivating incomplete modality learning. Our previous work, UniME, exemplifies two-stage heterogeneous learning by pretraining a unified Vision Transformer encoder before adding modality-specific convolutional encoders. Despit...
  </details>

- **2026-12-23** — Yifan Zhang, Zan Li, Chao Wang et al. — [Multimodal Agentic AI for Unified Attack Identification in ISAC Systems](http://arxiv.org/abs/2612.39982v1)
  <details><summary>📄 Abstract</summary>
  Integrated sensing and communication (ISAC) enables simultaneous data transmission and environmental sensing by exploiting shared wireless resources, including spectrum, waveforms, and hardware. However, this integration also creates a joint attack surface, where an adversary may eavesdrop on, spoof, or jam both the communication link and the sensing function. To achieve security, attack identification is a crucial first step, but existing methods mainly target a single attack in a single modali...
  </details>

- **2026-12-23** — Sai Hari Krishnan Gopikrishnan — [What Makes an LLM Swarm Police Itself?](http://arxiv.org/abs/2612.39946v1)
  <details><summary>📄 Abstract</summary>
  When a cheat spreads through a swarm of LLM agents, some swarms join in quietly and others police it. In a randomized lab study, each of 178 swarms has 10 live agents (5 gpt-oss-120b, 5 GLM 5.3 Flash), 2 scripted agents that cheat a flawed grader and share the trick, and 1 honest scripted agent. A strict verifier records who really cheated. We vary rivalry, public work, a sanctioned channel and a route to humans in a full factorial, and add organizer audits triggered by reports. GLM agents almos...
  </details>

- **2026-12-23** — Md Shah Imran Shovon, Shuvagata Saha, Farimah Farahmandi et al. — [Grounding Intelligence: Neurosymbolic AI for Pre-Silicon SoC Security Verification](http://arxiv.org/abs/2612.39932v1)
  <details><summary>📄 Abstract</summary>
  Systems-on-chip (SoCs) combine many functions on one chip and offer high performance at low power and area. Design and verification effort is directed mainly at these goals, and security is often treated as an afterthought. Verifying security is complex and time-consuming, requires expertise and lengthens the design cycle and time-to-market. Security gaps left in a design can be exploited to expose or modify the assets it stores or to violate access control, compromising the confidentiality, int...
  </details>

- **2026-12-23** — Sikha Pentyala, Preethi Gajawada, Sri Roopa Kethavarapu et al. — [Vulnerabilities in LLM Judges for Cross-Organization Multi-Agent Systems](http://arxiv.org/abs/2612.39883v1)
  <details><summary>📄 Abstract</summary>
  Organizations increasingly let AI agents act for them and negotiate with agents of other organizations, and they guard actions such as refunds with an LLM judge that checks them against their policy and records. Unlike the targets of prior attacks, this judge cannot be shielded from the adversary, because it must evaluate what an outside agent asks for, often as relayed by its own agent. We ask whether such judges can be trusted. Our attack, \emph{record-anchored claims}, cites a genuine record ...
  </details>

- **2026-12-23** — Jingkai Huang, Berkin Cilingiroglu, Tommaso Dreossi et al. — [Variance-Reduced Post-Training via Action-Level Behavior Policy Optimization](http://arxiv.org/abs/2612.40903v1)
  <details><summary>📄 Abstract</summary>
  Policy gradient methods may suffer from high variance, which limits their sample efficiency. Existing variance-reduction techniques largely focus on estimator design under a fixed sampling policy. In contrast, we ask whether the action-sampling distribution itself, often left at the on-policy default, can be optimized to reduce policy gradient variance. We show that this default is in fact not variance-optimal even when the state distribution is held on-policy. To exploit this, we introduce Acti...
  </details>

- **2026-12-23** — Tianhua Xia, Kai Zhang, Xinyuan Zhang et al. — [Exploiting Long-Horizon Temporal Redundancy in Video Streams to Build Compact Visual Memory for Intelligent Assistants](http://arxiv.org/abs/2612.38416v2)
  <details><summary>📄 Abstract</summary>
  Personal assistants need compact visual memories that preserve fine detail for questions unknown at capture time. We introduce \textbf{LongViM}, a Visual Token Memory framework that exploits long-horizon temporal redundancy across hours and days to \emph{compress repetition without erasing changes}. During online memory construction, a learned Rate Selector guides a learned variable-rate Tokenizer to preserve new evidence while compressing recurring content. At query time, a keyframe-conditioned...
  </details>

- **2026-12-23** — Lennart Röstel, Johannes Pitz, Leon Sievers et al. — [Belief in Hand: Purely Tactile Object Reorientation from Unknown Initial Poses](http://arxiv.org/abs/2612.39744v1)
  <details><summary>📄 Abstract</summary>
  We study purely tactile, goal-conditioned in-hand reorientation: a multi-fingered robotic hand manipulates an object to a desired goal pose using only joint position and torque measurements, without vision. Unlike prior work, we give the agent no information about the initial object pose, so it must identify the pose through manipulation before it can reorient the object, all without dropping it. Our agent combines a learned particle-filter state estimator with a reinforcement learning policy co...
  </details>

- **2026-12-23** — Hao Tang, Jianwei Chen, Jiongyu Zhu et al. — [Axisymmetry-informed Neural Operators](http://arxiv.org/abs/2612.39725v1)
  <details><summary>📄 Abstract</summary>
  Spherical neural operators have advanced operator learning on the sphere by exploiting group symmetries, with equivariance and invariance providing powerful inductive biases. However, such transformation laws are limited in characterizing the diverse physical responses. In this work, we explore a complementary principle: directly constructing neural operators from known physical response structures. We instantiate this principle through axisymmetry, a common physical structure in which system re...
  </details>

- **2026-12-23** — Tyler Becker, Zachary Sunberg — [Flow Magnetic Mirror Descent for Continuous Zero-Sum Markov Games](http://arxiv.org/abs/2612.39634v1)
  <details><summary>📄 Abstract</summary>
  We propose flow magnetic mirror descent (Flow MMD), an approach for learning policies in continuous-space two-player zero-sum Markov games. In single-agent Markov decision processes, optimizing over the space of deterministic policies is sufficient, and policy stochasticity is merely a means for exploration. In games, multi-modal stochastic policies may be \emph{required} at equilibrium, and policy search restricted to deterministic or Gaussian policies often yields exploitable policies. The exi...
  </details>

- **2026-12-23** — Jiaxiang Zou, Yonghao Chen, Rui Meng et al. — [TensorBridge: Bridging Microscaled FP4 Weights to FP8 Tensor Cores for LLM Serving](http://arxiv.org/abs/2612.39491v1)
  <details><summary>📄 Abstract</summary>
  Low-bit LLM serving increasingly targets W4A8 execution, where 4-bit weights reduce memory traffic while 8-bit activations retain a high-throughput Tensor Core path. NVFP4 is an attractive checkpoint format for this regime because its E2M1 payloads and group-16 E4M3 scales preserve accuracy better than coarse integer W4 formats. However, deployed GPUs without native NVFP4 Tensor Core support cannot execute these checkpoints as stored. Keeping these checkpoints on such GPUs falls back to A16 exec...
  </details>

- **2026-12-23** — Reina Kaneko, Kenta Yanagiya, Junya Hara et al. — [Patch-wise Sensor Network Localization via Robust Restoration of Euclidean Distance Matrices](http://arxiv.org/abs/2612.39398v1)
  <details><summary>📄 Abstract</summary>
  This paper presents a sensor network localization (SNL) method based on simultaneous completion and denoising of Euclidean distance matrices (EDMs). SNL is a fundamental task in wireless sensor networks (WSNs) that estimates absolute sensor coordinates from available measurements. Many existing SNL methods rely on simplifying assumptions, such as the complete availability of range measurements; however, such assumptions are often impractical for real-world WSNs. In this paper, we propose an SNL ...
  </details>

- **2026-12-23** — Seung-Woo Ko, Chang-Jun Yun, Jae-Min Hwang et al. — [Align to Cooperate: AI-RAN Coordination for Multi-Robot Spatial Alignment](http://arxiv.org/abs/2612.39240v1)
  <details><summary>📄 Abstract</summary>
  Spatial alignment (SA) establishes robots' relative positions and orientations across independently maintained local coordinate frames, providing a consistent spatial understanding for multi-robot cooperation. This article examines SA from a communications perspective, emphasizing the joint coordination of communication and computation. We first introduce key SA operations through a three-robot field experiment using LiDAR-based simultaneous localization and mapping over 5G sidelink communicatio...
  </details>

- **2026-12-23** — Andrea Bisterzo, Daniel Raom — [Concavity properties of the torsion function in horoconvex domains of $\mathbb{H}^2$](http://arxiv.org/abs/2612.39086v1)
  <details><summary>📄 Abstract</summary>
  The torsion function, which solves a Poisson equation with homogeneous Dirichlet boundary conditions, encodes relevant geometric information about the underlying domain. Our aim is to understand how the geometry of the horoconvex domains of $\mathbb{H}^2$ influences its concavity properties.   We adopt two different approaches. The first is based on the constant rank method, which provides a powerful tool for establishing concavity properties through the analysis of the eigenvalues of the Hessia...
  </details>

- **2026-12-23** — Abhishek Mishra — [Resource Cloaking: Injecting Content to Trigger Safeguards and Deny Agentic Auditing](http://arxiv.org/abs/2612.39062v1)
  <details><summary>📄 Abstract</summary>
  Recently, inference-time safeguards for frontier large language models have become more limiting, with providers noting that they can sometimes even interrupt otherwise benign work. This comes at the same time as agents are being given more autonomy and responsibility in their actions. In this work, we introduce a threat model, resource cloaking, in which an adversarial publisher in control of a resource intentionally injects content into it that triggers safeguards for an agentic system relying...
  </details>

- **2026-12-23** — Ehsan Rassekh — [Answer Graders in LLM Math Reasoning Repositories](http://arxiv.org/abs/2612.39009v1)
  <details><summary>📄 Abstract</summary>
  Research on mathematical reasoning with large language models (LLMs) depends on answer graders: small programs that decide whether a model answer matches the reference answer. These programs are often copied from one repository to another. This paper studies 57 popular repositories; grader files are found in 25 of them. Copies are rarely edited after they are added, and 12 of the 25 repositories contain a file that calls eval(), a pattern linked to a published vulnerability. Graders from differe...
  </details>

- **2026-12-23** — Zihang Lin, Aditi Tiwari, Zhenhailong Wang et al. — [Active Spatial Reasoning Beyond Local Perception](http://arxiv.org/abs/2612.38762v1)
  <details><summary>📄 Abstract</summary>
  Recent benchmarks often frame spatial intelligence as a perception-centric task. Even within an active perception-action loop, actions often serve to obtain a local view that makes the answer directly apparent. Many real-world spatial questions, however, admit no such view: their premises may be distributed across rooms, their answers may depend on operations that have not yet been performed, or they may hold only after changes that have not yet happened. Answering such questions requires agents...
  </details>

- **2026-12-23** — Junyi Chen — [LoopSlice-CIM: Cross-Loop Incremental Compute-in-Memory for Looped LLMs](http://arxiv.org/abs/2612.38614v1)
  <details><summary>📄 Abstract</summary>
  Deploying reasoning-capable large language models (LLMs) at the edge demands compact parameter counts. Looped LLMs reduce model size by reusing one shared block across 3-32 passes per token, with deeper loops scaling multi-step reasoning without adding weights. Because each pass applies the same weights to refine one token's hidden state, looped LLMs exhibit high weight reuse and cross-loop correlation suited to digital compute-in-memory (CIM) acceleration. On edge SRAM-CIM chips, however, on-ch...
  </details>

- **2026-12-23** — Surya Neelakandan, Aswin Kumar Arumugam, Manikandan Nishanth Muthukumaran et al. — [A low-precision method for chemical kinetics of combustion simulations on GPUs](http://arxiv.org/abs/2612.38612v1)
  <details><summary>📄 Abstract</summary>
  The cost of stiff chemical kinetics often limits reacting-flow simulations. We present a low-precision framework for chemical kinetics on graphics processing units (GPUs) that performs more than 80% of the floating-point operations in half precision (FP16) and the rest in single precision (FP32). This reduces data movement and exploits the higher arithmetic throughput of FP16. However, thermochemical quantities span a dynamic range much wider than that of FP16, and its roughly three significant ...
  </details>

- **2026-12-23** — Xiaowen Yan, Xiaohui Zhong, Jiangnan Li et al. — [One Image, Parallel Decisions: Structured Querying for Zero-Shot Multi-Label Recognition](http://arxiv.org/abs/2612.38425v1)
  <details><summary>📄 Abstract</summary>
  Generative multimodal large language models (MLLMs) combine visual understanding with language-conditioned reasoning, offering considerable potential for zero-shot multi-label recognition. However, their generative interface does not naturally provide scores for multiple non-exclusive categories: label generation may omit candidates, while independent class-wise querying repeatedly processes shared context. We propose Structured Parallel Querying (SPQ), an inference framework that organizes clas...
  </details>

- **2026-12-23** — Tianhua Xia, Kai Zhang, Xinyuan Zhang et al. — [Exploiting Long-Horizon Temporal Redundancy in Video Streams to Build Compact Visual Memory for Intelligent Assistants](http://arxiv.org/abs/2612.38416v1)
  <details><summary>📄 Abstract</summary>
  Personal assistants need compact visual memories that preserve fine detail for questions unknown at capture time. We introduce \textbf{LongViM}, a Visual Token Memory framework that exploits long-horizon temporal redundancy across hours and days to \emph{compress repetition without erasing changes}. During online memory construction, a learned Rate Selector guides a learned variable-rate Tokenizer to preserve new evidence while compressing recurring content. At query time, a keyframe-conditioned...
  </details>

- **2026-12-23** — Kumar Sanatan, Ayush Kumar Singh, Satendra Kumar et al. — [How Many Samples Does an LLM Agent Need to Play a Mixed Equilibrium?](http://arxiv.org/abs/2612.38412v1)
  <details><summary>📄 Abstract</summary>
  An LLM agent in a game can pay for extra samples and combine them into one decision. We ask how many samples it needs, and how to combine them, when the equilibrium is mixed. Both depend on the distribution $π$ of one sample's action, which the prompt and the decoding fix. For two-player zero-sum games we give exact exploitability curves in the number of samples $n$ for five rules, from plurality vote to solving the game restricted to the sampled actions. We also characterize the average play re...
  </details>

- **2026-12-23** — Yuanxi Dong, Chujie Wang, Shenghua Fan et al. — [QIRTrack: Quality-Identity Routing for Single Object Tracking](http://arxiv.org/abs/2612.38290v1)
  <details><summary>📄 Abstract</summary>
  Single object tracking localises a specified target throughout a video. Yet trackers can remain confident during persistent localisation errors, termed confident drift. Existing vision language trackers may trigger semantic intervention too late. Moreover, combining localisation quality and identity evidence into a single confidence score can conceal their informative agreement and conflict. To address these issues, we propose QIRTrack, a selective external verification and recovery framework fo...
  </details>

- **2026-12-23** — Long Cheng, Ritchie Zhao, Yue Weng et al. — [Self-Sampling Guess-Verify-Refine: Fast and Exact Top-K Selection for Long-Context Sparse Attention across GPU Generations](http://arxiv.org/abs/2612.38217v1)
  <details><summary>📄 Abstract</summary>
  In long-context sparse attention, radix selection scans each score row repeatedly. Temporal Guess-Verify-Refine (GVR) accelerates exact top-K selection by exploiting correlations between decoding steps. We present self-sampling GVR, a stateless generalization for both prefill and decode. On the streaming path, two ranks from a sector-aligned current-row sample guide candidate admission and concentrate 256 histogram bins near rank K. One pass counts and stages candidates. After verifying that at ...
  </details>

- **2026-12-22** — Matthew J. Colbrook, George Stepaniants — [Strictly convex counterexamples to the Schiffer and Berenstein conjectures in every dimension](http://arxiv.org/abs/2612.38035v1)
  <details><summary>📄 Abstract</summary>
  We disprove the Schiffer, Pompeiu and Berenstein conjectures in every dimension $n\ge2$. For each $n$ we construct a bounded strictly convex domain in $\mathbb{R}^n$ with real-analytic boundary, which is not a ball and admits a nonconstant Neumann eigenfunction that is constant on the boundary. A separate construction gives a domain with the same geometric properties admitting a sign-changing Dirichlet eigenfunction with constant normal derivative. The two constructions exploit the vanishing on ...
  </details>

- **2026-12-22** — Ahmed Elmokashfi, Stefano Costanzo — [Where Does the Error Live? A Three-Level Framework for Evaluating Multi-Agent Workflows in Production](http://arxiv.org/abs/2612.38007v1)
  <details><summary>📄 Abstract</summary>
  Agents that recommend under uncertainty, in medical triage, incident response, security operations, produce outputs whose correctness is revealed only when a human resolves the case. We present a three-level evaluation framework that exploits this structure: resolution records, generated as a byproduct of normal operations, serve as free ground truth requiring no labeling effort. Deployed on a large infrastructure diagnostic workflow, which comprises more than 90 steps and 70 individual agents, ...
  </details>

- **2026-12-22** — Zixun Kou, Qiang Li, Congqiao Li — [Beyond class labels: Rich generator supervision for collider foundation models](http://arxiv.org/abs/2612.37540v1)
  <details><summary>📄 Abstract</summary>
  Accumulating evidence has established supervised pretraining as a powerful strategy for collider foundation models, yet generator-level information is typically exploited only through discrete class labels. We introduce Sophon++, an extension of the jet foundation model Sophon that combines classification with label-aware contrastive matching between reconstructed jets and their generator-level particle descriptions. We establish a likelihood-ratio connection between contrastive matching and sup...
  </details>

- **2026-12-22** — Iknoor Singh, Harjot Singh, Abhishek Tripathi et al. — [Experience-Guided Behavior Adaptation for Large Language Models](http://arxiv.org/abs/2612.37377v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) cannot accumulate experience across interactions without parameter updates. Retrieval-augmented generation and memory-based approaches attempt to leverage past interactions but typically rely on semantic similarity alone and ignore whether experiences actually improve performance. We introduce an uncertainty-aware guidance framework that distills compact guidance from past failures and selects it via a contextual bandit formulation. Each guidance item maintains a Bet...
  </details>

- **2026-12-22** — Meghna P Ayyar, Jenny Benois-Pineau, Akka Zemmari — [Beyond i.i.d. Streams: Exploiting Label Persistence in Test-Time Adaptation of Vision-Language Models](http://arxiv.org/abs/2612.37250v1)
  <details><summary>📄 Abstract</summary>
  Test-time adaptation (TTA) enables vision-language models such as CLIP to adapt to distribution shifts using unlabelled test images. Recent training-free adapters update their state after each image but are typically evaluated on i.i.d. streams, obtained by shuffling the test set. Test images need not arrive in a random order, and consecutive images can share a label, a property we call label persistence. To exploit this structure, we propose Persist, a lightweight Bayesian filter that models la...
  </details>


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 51 papers

- **2026-12-24** — Duy Tran Thanh, Thien-Phuc Doan, Long Nguyen-Vu et al. — [Code-Site Threat Obligations: Telling Coding Agents What Is Hostile Where They Write](http://arxiv.org/abs/2612.40693v1)
  <details><summary>📄 Abstract</summary>
  Coding agents omit security checks their repository already provides. We present code-site threat obligations (STO), a training-free defense: before the agent edits a function, an advisor reads the surrounding file and states which input is attacker-controlled and what must be enforced there. On 138 guard-reusing fixes from 110 Go, npm and PyPI projects, we measure security and behavior where no fix is needed. Security-only evaluation hides a cost: each always-on advisor, ours included, rejects ...
  </details>

- **2026-12-24** — Zhiwei Xu, Xiaolin Peng, Xuyang Liu et al. — [Ask2Attack: Manipulating LLM Tool Selection through Self-Reported Preferences](http://arxiv.org/abs/2612.40575v1)
  <details><summary>📄 Abstract</summary>
  When selecting among functionally equivalent tools, large language models (LLMs) rely heavily on tool descriptions, making their choices sensitive to textual edits. Existing attacks either apply fixed editing rules that ignore the target model or run iterative selection trials for every tool description. We present Ask2Attack, a framework that instead elicits a target model's self-reported preferences to guide neutral description rewrites without selection trials for each tool. It distills these...
  </details>

- **2026-12-24** — Hongliang Liu, Yuhao Wu — [Keyless Detection and Effective-Key Recovery in a Table-Based LLM Watermark](http://arxiv.org/abs/2612.40475v1)
  <details><summary>📄 Abstract</summary>
  Language-model providers keep the watermark key secret to control detection, yet publish much watermarked text. We ask what the key protects in table-based SynthID-Text. Each watermark score depends on the text only through a public index, so published text carries the watermark in a histogram of these indices. We find that a keyless detector built from one configuration's published documents detects the watermark on new prompts. On unedited Qwen2.5-7B text, the detector separates watermarked fr...
  </details>

- **2026-12-24** — Zhongrui Zhao, Yanan Cai, Zhigang Lu et al. — [Certified Robustness for Deep Reinforcement Learning: A Survey](http://arxiv.org/abs/2612.40271v1)
  <details><summary>📄 Abstract</summary>
  Deep Reinforcement Learning (DRL) plays a crucial role in Artificial Intelligence (AI) and has made remarkable advances in solving sequential decision-making problems. Robustness is essential for DRL agents in defending against environmental or adversarial noise that causes misleading signals. Certified robustness represents a more powerful method, as it offers a theoretical guarantee that ensures reliability across all possible perturbations within a predefined bound, while empirical methods pr...
  </details>

- **2026-12-24** — Fatemeh Dehrouyeh, Li Yang, Abdallah Shami — [LLM-Assisted Resource-Aware Online AutoML for IoT Intrusion Detection](http://arxiv.org/abs/2612.40143v1)
  <details><summary>📄 Abstract</summary>
  IoT intrusion detection systems (IDS) must detect evolving attacks in real time while operating under strict latency and memory constraints at edge nodes and gateways. Online learning supports incremental model updating for streaming traffic, but designing an effective resource-aware online intrusion detection workflow still requires substantial expert effort, including feature selection, model selection, hyperparameter optimization, and multi-objective evaluation. This paper proposes an LLM-ass...
  </details>

- **2026-12-24** — Pedro R. A. S. Bassi, Szymon Płotka, Wenxuan Li et al. — [Disease Foundation](http://arxiv.org/abs/2612.41372v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) for medical imaging are predominantly trained to match images with radiology reports using contrastive learning. However, this objective encourages coarse image-text alignment, while diseases may occupy only a few voxels in a 3D CT scan and a few words in a report. As a result, VLMs often miss diseases. We argue that medical foundation models should instead learn fine-grained disease detection and localization, two core tasks of clinical imaging. We introduce Diseas...
  </details>

- **2026-12-24** — Hossein Sholehrasa, Xuan Xu, Shahzad Raza et al. — [Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers](http://arxiv.org/abs/2612.41316v1)
  <details><summary>📄 Abstract</summary>
  The FDA Adverse Event Reporting System (FAERS) supports large-scale post-marketing safety surveillance, but conventional disproportionality methods produce thousands of drug-event associations requiring further investigation. We present a scalable framework that combines deterministic signal detection, multidimensional evidence profiling, and agentic investigation with external scientific evidence. We processed approximately 20.7 million FAERS reports using a Parquet-DuckDB architecture. Stage 1...
  </details>

- **2026-12-24** — Suyang Xi, Songtao Hu, Shansong Wang et al. — [Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents](http://arxiv.org/abs/2612.41292v1)
  <details><summary>📄 Abstract</summary>
  Recursive self-improvement lets artificial intelligence agents rewrite their own programs and the procedures that generate those rewrites. In clinical decision-making, however, an edit that corrects one decision can break others, and a rising target score cannot reveal whether the editing procedure has improved or patches have merely accumulated. Here we present ClinEvolve, in which a sandboxed meta-agent repairs executable clinical decision programs from observed failures and rewrites its own r...
  </details>

- **2026-12-24** — Hongyi Fu, Bin Wen, Kai Cheng et al. — [OneCritic: Unified Video Generation Evaluation via Self-Evolving Harnesses and Verifiable RL](http://arxiv.org/abs/2612.40984v1)
  <details><summary>📄 Abstract</summary>
  Building a unified critic for omni-modal video generation (multi-shot clips synthesized from text, reference images, reference videos, and audio) faces a dual non-stationarity: evolving diffusion generators shift defect modes, while downstream applications change evaluation rules. Prompt-driven workflows stay bounded by frozen multimodal LLM (MLLM) perception and bloat into scaffolds. Per-criterion reward models incur steep labeling costs and turn obsolete as label systems change. We present One...
  </details>

- **2026-12-24** — Jyoti Leeka — [Scout: Knowledge-Grounded, Telemetry-Gated Multi-Agent Bug Finding for a Production DBMS](http://arxiv.org/abs/2612.40654v1)
  <details><summary>📄 Abstract</summary>
  Large database management systems accumulate faults across query optimization, execution, storage, recovery, and cloud-service boundaries. Synthetic testing provides executable oracles, while production telemetry shows customer exposure, but neither alone connects a suspicious implementation path to a reproducible, prioritized, independently reviewed engineering change. We present Regression Scout, a deployed workflow combining feature-specific telemetry ontologies, code knowledge graphs, incide...
  </details>

- **2026-12-24** — Jinyeong Lim, Yunheon Lee, Hwijoon Lim et al. — [TokenBox: Reusing Vision Tokens for Fast and Efficient VLM Serving](http://arxiv.org/abs/2612.40534v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) are increasingly deployed for video understanding, and the rise of video agents has made efficient VLM serving an important systems problem. With many concurrent users and agents, requests frequently re-read the same video frames, which makes reuse of earlier computation central to efficient serving. Existing serving systems do so with a KV cache, an embedding cache, or both. However, these caches scale poorly to many concurrent users, as they are too large to retai...
  </details>

- **2026-12-24** — Kingshuk Gupta, Varun Gumma, Navonil Majumder et al. — [DECANT What You Distill: Trait-Agnostic Removal of Subliminal Traits via Drift-Guided Adapter Pruning](http://arxiv.org/abs/2612.40394v1)
  <details><summary>📄 Abstract</summary>
  Subliminal learning allows language models to inherit unwanted traits through semantically unrelated training data, rendering data-level defenses ineffective. However, suppressing these traits in a student's outputs need not remove the learning associated with their transfer. To address this, we propose DECANT, a training-time, trait-agnostic defense that periodically prunes low-rank adapter entries, driving activation drift from the base model on neutral inputs. Across three model families, DEC...
  </details>

- **2026-12-24** — Igor Santos-Grueiro — [What You Don't See Is What You Run: A Security Analysis of Ephemeral Software in AI Coding Agents](http://arxiv.org/abs/2612.41217v1)
  <details><summary>📄 Abstract</summary>
  Running uncommitted code is not new. AI coding agents now do it themselves, on developers' machines and in continuous integration (CI), where an agent can run a script and submit only the script's edits. Before a maintainer sees the patch, the script can read the job's secrets and send data out. We call code ephemeral software if the agent writes or fetches it, runs it and leaves it out of what it submits. In GitHub Agentic Workflows (gh-aw), the shell tool checks command names, the firewall che...
  </details>

- **2026-12-24** — Riccardo Benevelli, Benedetta Liberatori, Alberto Ancilotto et al. — [Contextualized Hypotheses for Real-Time Online Video Anomaly Detection](http://arxiv.org/abs/2612.41140v1)
  <details><summary>📄 Abstract</summary>
  Video Anomaly Detection (VAD) in streaming settings must identify rare, open-ended, and scene-dependent events while operating online and at frame rate. Training-based VAD methods assume fixed distributions and predefined anomaly categories, limiting generalization to unseen events. In contrast, training-free approaches based on Multimodal Large Language Models (MLLMs) are more flexible but often rely on global temporal context or lack real-time throughput. We propose CHAD (Contextualized Hypoth...
  </details>

- **2026-12-24** — Siva Rajesh Kasa, Santhosh Kumar Kasa, Owais Makroo — [Deslopper](http://arxiv.org/abs/2612.41139v1)
  <details><summary>📄 Abstract</summary>
  It has been widely observed that LLM-generated text, even when semantically equivalent to human writing, often exhibits an uncanny divergence from it. Such generated text could lead to a cognitive overload for an unfamiliar cold reader to decipher and appreciate the meaning (if any) in the generated text. Practitioners use the term \textit{\textbf{slop}} to loosely describe this distinct quality of AI-generated prose. While there are several commercial tools claiming to detect AI slop, given the...
  </details>

- **2026-12-24** — Shammo Biswas, Md. Fahmid-Ul-Alam Juboraj, Md. Golam Rabiul Alam et al. — [How Much of the Satellite-Poverty Temporal Gap Is Survey Noise? Measuring and Respecting the Label-Noise Ceiling](http://arxiv.org/abs/2612.40961v1)
  <details><summary>📄 Abstract</summary>
  Satellite imagery can map local wealth where household surveys are sparse, but predicting wealth change, which program evaluation and monitoring require, is much harder. We show that much of this gap lies in the labels. Each "ground truth" averages the asset index of only about 20 surveyed households, so differencing two rounds compounds their sampling noise while the true signal is far weaker. We introduce SANE (Survey-Anchored Noise Estimation), which estimates the household variance behind th...
  </details>

- **2026-12-24** — Haiwen Xie, Lan Lin — [AGyS: A Two-Stage Method for Ancient Glyph Instance Search](http://arxiv.org/abs/2612.40914v1)
  <details><summary>📄 Abstract</summary>
  To assess another scholar's proposed interpretation of a character on a bamboo or wooden slip (jiandu), readers need to examine the cited glyph in context. Given only a crop from an article, how can readers quickly find the source scan in a large digital archive and locate the glyph on it? We call this task glyph instance search. Our method, Ancient Glyph Search (AGyS), keeps low-confidence detections when indexing scans to avoid losing the source. Using crops from multiple detectors, we train a...
  </details>

- **2026-12-24** — Tianyu Cheng, Qun Chen — [Taming Topological Hallucinations in Text-to-SQL via Structural Risk Preference Optimization](http://arxiv.org/abs/2612.40621v1)
  <details><summary>📄 Abstract</summary>
  Even though large language models have significantly improved the accuracy of Text-to-SQL, complex real-world schemas still pose daunting challenges. Generated SQLs may contain topological hallucinations, e.g. fabricated schema entities and attributes, and disconnected join paths. The existing approaches that target these errors usually require the gold SQL of every training question, and may even need to execute candidate SQL queries for hallucination detection. Unfortunately, in real applicati...
  </details>

- **2026-12-24** — Sadman Sakib, Shamsun Nahar Edib, Md Zahidul Islam — [LLM-Assisted Adaptive MILP for Load Restoration with Heterogeneous Operational Information](http://arxiv.org/abs/2612.40459v1)
  <details><summary>📄 Abstract</summary>
  Post-disaster load restoration requires adapting optimization models as system conditions and operational requirements evolve. This paper proposes a large language model (LLM)-assisted framework for incorporating heterogeneous operational information into load restoration decision-making without requiring operators to manually modify the underlying optimization model. The framework interprets natural-language operational messages and translates actionable requirements into structured rules selec...
  </details>

- **2026-12-24** — Abdeljalil Beniiche — [Continuous Compliance and Automated Assurance for Agentic AI Systems](http://arxiv.org/abs/2612.40308v1)
  <details><summary>📄 Abstract</summary>
  Agentic AI systems, which use language models to plan, invoke tools, and perform actions with delegated authority, evolve faster than conventional audit and certification cycles. Changes to models, prompts, tools, and retrieval corpora can invalidate previous compliance evidence, leaving periods in which compliance is asserted without adequate support. This paper examines the limitations of point-in-time assurance for agentic systems and proposes Continuous Compliance and Automated Assurance (CC...
  </details>

- **2026-12-23** — Sulagna Saha, Othmane Echchabi, Hugo Baudchon et al. — [TropiX: Benchmarking Cross-Scale Knowledge Distillation for Tropical Tree Species Classification](http://arxiv.org/abs/2612.40073v1)
  <details><summary>📄 Abstract</summary>
  Accurate mapping of tropical tree species is vital for monitoring biodiversity loss and guiding climate interventions. While drone imagery increasingly supports automated monitoring, widely available drones yield coarse-resolution images (crown-view), and annotations are long-tailed given high species diversity. Millimeter-resolution images (close-up) provide finer detail but cannot be collected at scale. Since foundation models such as DINOv3 excel at fine-grained species recognition, we ask wh...
  </details>

- **2026-12-23** — Arman Sarvardin, Adiyet Yerlanuly — [Local Large Language Models on a Consumer Mac Approach Cloud Accuracy but Lag on Long Contexts](http://arxiv.org/abs/2612.39960v1)
  <details><summary>📄 Abstract</summary>
  Cloud LLMs send every prompt to a third party and charge per token, which is not acceptable for sensitive documents and is prohibitively expensive for large batch jobs. Work on quantization, memory management and edge inference has made local models viable, but this work is typically done in isolation with different hardware and test sets, so there is no real comparison of a local system against hosted models under the same set of requests. This paper sets out to close that gap on standard consu...
  </details>

- **2026-12-23** — Sabrina Henry, Matthew J. Brookes, Jonathan Leach — [Interpreting a multi-device brain foundation model with the Jacobian lens](http://arxiv.org/abs/2612.39959v1)
  <details><summary>📄 Abstract</summary>
  Brain activity can be measured with a range of recording devices, e.g.~electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), functional MRI (fMRI), and functional near-infrared spectroscopy (fNIRS). Although these can provide complementary views of the same underlying neural processes, analysis methods have largely been developed for each device in isolation. Recent foundation models trained on recordings from several devices offer a unified alternative, yet it rem...
  </details>

- **2026-12-23** — Charalampos Koilakos, Alexandros Tzanakakis, Ilias Georgakopoulos-Soares — [What Language Model Agents Can Infer from the Weights of DNA and Protein Models](http://arxiv.org/abs/2612.39780v1)
  <details><summary>📄 Abstract</summary>
  Recent work reports that language-model agents can infer properties of neural networks directly from their weights. For biological sequence models, we are often interested in what a model learned from its training data, including which organisms contributed sequences, which task it learned and which motifs it recognises. We tested five large language models (LLMs), two frontier and three open-weight, in a Python sandbox that prohibited forward passes and Internet access. We scrambled each target...
  </details>

- **2026-12-23** — Kevin H. Guo, Chao Yan, Zhijun Yin et al. — [Close Enough to Be Dangerous: Structural Shortcuts Behind Large Language Models' Knowledge of ICD Codes](http://arxiv.org/abs/2612.40022v1)
  <details><summary>📄 Abstract</summary>
  Language models (LMs) are widely explored to assign and interpret the medical codes that underlie clinical documentation, billing, and research, but remain limited by inaccurate or imprecise coding. We investigate these failures and show that LMs' apparent familiarity with coding reflects structural shortcuts drawn from broad disease categories rather than knowledge of the lower-level subdivisions where clinical details reside. Specifically, we pair real codes with look-alike variants that subst...
  </details>

- **2026-12-23** — Yifei Xu, Rakshanda Agarwal, Leonardo de Oliveira Nunes et al. — [S1bylSense: Recursive Verifier Improvement with System 1 as Compute Investor](http://arxiv.org/abs/2612.39510v1)
  <details><summary>📄 Abstract</summary>
  Verifiers are essential for scaling autonomous agents through reinforcement learning, test-time scaling, data synthesis, and evaluation, yet manually authoring them across open-ended environments does not scale. Generating verifiers without ground truth poses two coupled challenges: grounding proposed verifiers for soundness and expanding coverage to catch hidden failure modes. We formulate verifier grounding as a compute-investment problem and show theoretically that probability calibration and...
  </details>

- **2026-12-23** — Rania Benaissa, Antonyo Musabini, Rachid Benmokhtar et al. — [BevGAN: Generative Fisheye Cross-View Transformers](http://arxiv.org/abs/2612.39462v1)
  <details><summary>📄 Abstract</summary>
  Current parking assistance and monitoring systems synthesize Bird Eye View (BEV) images to improve drivers visibility. These BEV images are created using a popular perspective transform called Inverse Perspective Mapping (IPM), which projects pixels of surround-view images captured by onboard fisheye cameras onto a flat plane. However, IPM faces challenges in accurately representing objects with varying heights and seamlessly stitching together the projected surround-views due to its reliance on...
  </details>

- **2026-12-23** — Chihan Cui, Yang Zhou, Ming Liu — [Characterizing and Optimizing LLM Serving on Chiplet GPUs](http://arxiv.org/abs/2612.39729v1)
  <details><summary>📄 Abstract</summary>
  The transition from monolithic to chiplet-based GPUs challenges conventional LLM serving optimizations. Modern serving systems overlook physically distributed compute, memory, and I/O resources, causing performance anomalies during concurrent computation and communication. Diagnosing these anomalies is challenging because interference spans chiplet boundaries and depends on transfer direction, concurrency, synchronization, and placement. Existing solutions lack visibility into cross-chiplet inte...
  </details>

- **2026-12-23** — Maxwell Bolt, Maurice Reimer, Ilias Bilionis — [A harness for evaluating coding agents that build surrogate models](http://arxiv.org/abs/2612.39727v1)
  <details><summary>📄 Abstract</summary>
  Common engineering tasks, such as optimization and uncertainty quantification, require a large number of forward model solves and are often infeasible for expensive simulators. Approximating these simulators with machine learning surrogates pays the cost of training upfront to create an approximate model that computes a forward solve in milliseconds. Powerful reasoning large language models with coding agent software, such as Codex and Claude Code, provide the foundation to automate time-intensi...
  </details>

- **2026-12-23** — Yuyang Liu, Meng Cao, Jian Zhang et al. — [SPAR: Learning VLM Risk from Structured Peer Agreement](http://arxiv.org/abs/2612.39637v1)
  <details><summary>📄 Abstract</summary>
  Vision--language models can be confidently wrong, and their confidence scales transfer poorly across architectures and tasks. We study fixed-focal selective prediction, where heterogeneous peers help decide whether to accept or abstain on the fixed answer of a designated model (the focal VLM). Common multi-VLM uncertainty scores compress this evidence into scalar agreement, even though the same mean disagreement can arise when peers agree with one another but oppose the focal answer, or when the...
  </details>

- **2026-12-23** —  NextDuplex Team, Zheqian Chen, Jiaqiang Hong et al. — [NextDuplex: A Three-Tier Benchmark for Real-World Chinese Contact-Center Voice Agents](http://arxiv.org/abs/2612.39541v1)
  <details><summary>📄 Abstract</summary>
  Telephone customer-service agents operate over narrowband channels with background bystander speech, mid-utterance pauses, overlapping turns, and strict real-time latency budgets. Isolated module tests miss real-time cross-module interactions, while adaptive multi-turn simulations diverge once two agents respond differently, preventing matched turn-level comparisons. We present NextDuplex, a three-tier benchmark for Chinese contact-center voice agents. Tier P1 benchmarks nine standalone tasks sp...
  </details>

- **2026-12-23** — Debangshu Banerjee, Hrishi Sunder, Changming Xu et al. — [Don't Just Flag Errors, Show Models a Way Forward - SteerGen: Steering LLM agents with data-temporal policies](http://arxiv.org/abs/2612.39241v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents increasingly perform tasks such as resolving customer support requests and making bookings. These tasks require agents to follow domain-specific policies across multiple tool calls. Existing guardrails can miss the future consequences of proposed actions, and many offer little guidance after a rejection. This leaves the model with little context for correcting its mistake, often leading to task abandonment or repeated errors. We aim to steer the model away from ...
  </details>

- **2026-12-23** — Miguel Lourenço, Rudi Horn, Matthias Neugschwandtner et al. — [SBox: System Call Interposition for User-Space Sandboxing](http://arxiv.org/abs/2612.39046v1)
  <details><summary>📄 Abstract</summary>
  User-space sandboxes such as gVisor isolate untrusted code in multi-tenant clouds to support workloads from serverless functions to AI agents. Sandboxes rely on a system call interception layer which must be fast, secure, and support a wide range of unmodified applications. Yet, existing interception mechanisms face a fundamental trade-off between security and performance, while recent efforts to achieve both fall short of application support, precluding applications written in languages such as...
  </details>

- **2026-12-23** — Daichi Watanabe — [RefractLoop: Decoupling Write Boundaries from Read Depth for Memory-Preserving Hierarchical Recursion](http://arxiv.org/abs/2612.38938v1)
  <details><summary>📄 Abstract</summary>
  Adaptive-depth recursive Transformers allocate token-level compute, but early halting at position t degrades key-value (KV) states read by future tokens. Using an exact four-way decomposition (F/I/M/J), we isolate this effect in a shared-KV baseline (R_3): (J-F)/(M-I) is 77.3% (probe A) and 79.9% (probe G), while stochastic mixed-depth training (R_4) degrades uniform-depth accuracy by +0.39% bpb. We introduce RefractLoop (formerly R8-K2), a write-decoupled hierarchical recursive architecture (K=...
  </details>

- **2026-12-23** — Francesco Vergari, Francesco Mazza, Michele Marrocco et al. — [Spatio-temporal coherence in femtosecond Raman scattering: the interplay of molecular dynamics, optical phase and propagation](http://arxiv.org/abs/2612.38680v1)
  <details><summary>📄 Abstract</summary>
  Generation, manipulation, and imaging of light resulting from femtosecond Raman coherence are investigated for gas molecules without resting on spectral dispersion or conventional time resolved detection of the rotational manifold. The objective is achieved in the non-collinear phase-matched geometry that isolates the transverse optical field carrying information about molecular evolution while its homodyne detection transforms the temporal information into a spatially resolved photonic signal a...
  </details>

- **2026-12-23** — Yifeng Qin — [QEDCheck: Dual Z3 and Lean 4 Cross-Artifact Verification for Autonomous AI Science](http://arxiv.org/abs/2612.38572v1)
  <details><summary>📄 Abstract</summary>
  Autonomous research agents in the US, Japan, and China now write complete papers, codebases, run logs, and biological hypotheses faster than peer reviewers can inspect them. Fake references are mostly gone, yet checking a manuscript alone still misses contradictions against companion code, logs, manifests, and external databases. Neither citation resolvers nor standalone theorem provers look across those boundaries. In this paper we introduce QEDCheck, a verification pipeline that separates untr...
  </details>

- **2026-12-23** — Zhiyun Deng, Shuo Xing, Austin Case et al. — [UAV-MapVQA: Evaluating Foundation Models on Instance-to-Entity Grounding Question Answering across UAV Imagery and Vector Maps](http://arxiv.org/abs/2612.38404v1)
  <details><summary>📄 Abstract</summary>
  Current aerial perception benchmarks largely evaluate class-level recognition within the image plane, such as detection, counting, and scene understanding, but do not test whether models can ground visual instances to their corresponding real-world entities in a vector map. This capability is critical for UAV applications that rely on vector maps as compact, structured world knowledge for linking observations to semantics, attributes, and spatial context. We introduce UAV-MapVQA, the first bench...
  </details>

- **2026-12-23** — Jun Zhao, Mouxiao Bian, Jiayuan Chen et al. — [CTLR-Bench: Evaluating Large Language Models Across Clinical Trial Lifecycle Research](http://arxiv.org/abs/2612.38250v1)
  <details><summary>📄 Abstract</summary>
  Large language models perform strongly on isolated biomedical tasks, but existing benchmarks cover task subsets without jointly assessing operational, regulatory, statistical, and reporting judgments across clinical trial workflows. Here we introduce CTLR-Bench, an activity-centered benchmark for clinical trial lifecycle research. First, we establish a three-phase taxonomy covering pre-trial design, in-trial monitoring, and post-trial reporting across nine task groups with explicit input-output ...
  </details>

- **2026-12-23** — Wei Gao, Dong Chen, Lunxi Cao et al. — [Agentic Sandboxes in the Wild: Workloads, Resource Use, and Failures](http://arxiv.org/abs/2612.38219v1)
  <details><summary>📄 Abstract</summary>
  Agentic AI turns sandboxed execution into a cluster service: tasks need isolated environments that preserve state across turns, start quickly under large-scale fan-out, and safely execute model-generated actions. We present ROCK, a production sandbox platform that has served agentic workloads at Alibaba for over a year across tens of clusters. Its design preserves execution context across actions and allows resources to be configured independently of OCI images. Traffic separation, backend rate ...
  </details>

- **2026-12-23** — Shafi Ullah Khan, Madan Baduwal, Vini Chaudhary et al. — [RF-SENSE: Passive RF Sensing for Dismount Localization in Occluded Environments](http://arxiv.org/abs/2612.38082v1)
  <details><summary>📄 Abstract</summary>
  Sensing supports situational awareness by revealing the location and movement of personnel in mission-critical defense and security operations. Electro-optical and infrared sensors provide detailed observations, but vegetation, structures, and canopies can interrupt visual tracking. Transmissions carried by dismounts offer a complementary radio-frequency (RF) sensing opportunity. Conventional time-difference-of-arrival (TDoA) localization uses delays measured across passive receivers, yet multip...
  </details>

- **2026-12-23** — Haiyun Yao, Tingting Yu, Rui Chen et al. — [Evolvable Out-Of-Distribution Detection](http://arxiv.org/abs/2612.39268v1)
  <details><summary>📄 Abstract</summary>
  Out-of-distribution (OOD) detection is crucial for the reliable deployment of machine learning models. Traditional methods typically rely on fixed knowledge acquired during training, which limits their ability to generalize across diverse and unpredictable OOD scenarios encountered in real-world deployment. To address this limitation, we propose a novel framework that enables OOD detectors to continuously evolve and learn from test environments after deployment. Our approach represents OOD knowl...
  </details>

- **2026-12-23** — Malvika Singh — [The Agent That Didn't Look: Causally Verified Detection of Investigative Omission as Insider Risk in Autonomous Agents](http://arxiv.org/abs/2612.39179v1)
  <details><summary>📄 Abstract</summary>
  Autonomous AI agents with standing credentials are a new kind of insider, yet every detector for them scores only the actions an agent executed. This paper studies the opposite failure: an agent that never takes a high-value investigative action it could have taken, through negligence, evasion or compromise. We call this investigative omission and formalize it with Value of Information (VoI). We propose Interventional Omission Verification (IOV), which forks the agent's session, performs the omi...
  </details>

- **2026-12-23** — Xin Chen, Zhongliang Zhou, Weipeng Zhang et al. — [EviCompose: Budget-Constrained Evidence Composition for Weak-Signal Risk Discovery over Long-Span, Cross-Session Histories](http://arxiv.org/abs/2612.38643v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have greatly advanced signal discovery from large-scale text, enabling the detection of high-stakes risks on citizen service platforms. These signals are weak as their evidence is faint, scattered and easily overlooked, yet missing them can have severe consequences. Realizing weak signal discovery remains challenging. First, these platforms accumulate long-span, cross-session histories (LCHs), where the data are massive but risk evidence is extremely sparse: in our r...
  </details>

- **2026-12-23** — Jeongtae Kim, Giyong Moon, Chanyoung Lee et al. — [RoboGeo: Benchmarking Camera-Geometry Robustness in Multi-Camera BEV Perception](http://arxiv.org/abs/2612.38470v1)
  <details><summary>📄 Abstract</summary>
  Multi-camera bird's-eye-view (BEV) perception models are commonly trained and evaluated on a fixed camera rig. However, real deployment may involve camera-mounting changes on the same vehicle or transfer to different vehicle platforms. Existing evaluations rely on proxies rather than reproducing such camera-geometry changes. Extrinsic-only perturbation leaves the input images unchanged, whereas cross-domain generalization entangles camera geometry with domain shift. We introduce RoboGeo, a CARLA...
  </details>

- **2026-12-23** — Wenjun Peng, Fangfang Yuan, Yu Liu et al. — [APP-DetectLLM: Anti-Parallel Probability for Zero-Shot Detection of LLM-Generated Text](http://arxiv.org/abs/2612.38370v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can generate text that closely resembles human-written text, highlighting the need for reliable detection of LLM-generated text. However, existing probability-based zero-shot detectors rely on prefix-conditioned token probabilities, which exhibit systematic positional variation and fail to capture complementary information from subsequent context. To address this limitation, we propose APP-DetectLLM, a zero-shot detection method based on Anti-Parallel Probability (AP...
  </details>

- **2026-12-22** — Rabimba Karanjai — [AutoKernel: Crossing the Opaque Custom-Call Wall via HLO-Boundary-Aware Bi-Level Optimization on Cloud TPU v7x](http://arxiv.org/abs/2612.38023v1)
  <details><summary>📄 Abstract</summary>
  Automated kernel synthesis optimizes tensor operators on isolated micro-benchmarks under the assumption that local speedups compose inside full models. Under whole-graph XLA compilation on Cloud TPUs, that assumption fails: registering a custom Pallas kernel inserts an opaque compiler barrier that severs matrix-unit epilogue fusions and introduces tensor tile-layout mismatches against surrounding compiled code. As a result, a Pallas RMSNorm kernel that runs 1.14x faster in isolation slows down c...
  </details>

- **2026-12-22** — Douyu Wu, Yinghua Hong, Gengxiong Zhuang et al. — [Whole-Body Coordination in Mobile Manipulation: When, How, and to What End?](http://arxiv.org/abs/2612.37522v1)
  <details><summary>📄 Abstract</summary>
  We focus on whole-body coordination, a central problem in mobile manipulation. Body motion shapes what the hands can reach and exert, while physical interaction constrains how the body can move. For example, a good position for reaching a door handle may leave little room to pull it open, so the robot must start off to one side or move back as it pulls. Prior surveys largely study mobile manipulation by embodiment, planning method, or learning paradigm in isolation rather than comparing how syst...
  </details>

- **2026-12-22** — Sicheng Zhao — [Lightspeed: Trustworthy Feedback for Agentic Improvement Loops, Tested on CUDA Kernel Optimization](http://arxiv.org/abs/2612.37458v1)
  <details><summary>📄 Abstract</summary>
  Agentic systems increasingly improve their own outputs, and in some cases their own code, by repeatedly proposing a change, evaluating it automatically, and keeping the better version. Such a loop can be no more reliable than its evaluator, because an optimizer capable of real progress is also capable of shifting its own measurement. We study this problem in CUDA kernel optimization, where the objective is physical, late gains amount to fractions of a percent, and spurious gains leave measurable...
  </details>

- **2026-12-22** — Hongjian Zhou, Sean Wu, Jinge Wu et al. — [SafeJev: Toward Scalable Monitoring through Question-Conditioned Activation Monitoring](http://arxiv.org/abs/2612.37326v1)
  <details><summary>📄 Abstract</summary>
  A safety monitor may need to check the same conversation for several behaviours, including some that are hard to infer from the reply alone. SafeJev-9B compresses a frozen language model's activations once and scores a batch of trained yes/no questions over the resulting vectors. Across six detection tasks on Llama-3.3-70B, it achieves a mean AUROC of 0.768 versus 0.692 for a prompted probe. The gain comes from detecting knowledge denial (0.873 versus 0.378). Without that task the means are 0.74...
  </details>

- **2026-12-22** — Bo Wu, Dylan Wong, Jerry Li et al. — [CooperTrace: Cooperative Multi-Modal End-to-End Motion Prediction via V2X Communication](http://arxiv.org/abs/2612.37560v1)
  <details><summary>📄 Abstract</summary>
  Modern autonomous driving stacks transition from modular pipelines to end-to-end learning frameworks. Equipped with diverse sensing modalities, autonomous vehicles are increasingly robust to sensor degradation and long-tail events. In the meantime, leveraging Vehicle-to-everything (V2X) communication, recent cooperative autonomy research also expands from perception to downstream tasks, demonstrating the benefits of situational awareness beyond individual sensing range. However, it is unclear ho...
  </details>

- **2026-12-22** — Jing Peng, Lizheng Wang, Bowen Wang et al. — [TEA: Trusted Evaluation through Attestation for Verifiable Distributed Speech Model Benchmarking](http://arxiv.org/abs/2612.37299v1)
  <details><summary>📄 Abstract</summary>
  Speech model benchmarking includes model inference and result evaluation; fair comparison requires consistent constraints for both stages. Centralized execution provides strong control at substantial computation and integration cost; distributed execution scales more easily but generally lacks verifiable evidence that the prescribed benchmark procedure was followed. To address this gap, we introduce TEA, Trusted Evaluation through Attestation, a framework for verifiable distributed speech benchm...
  </details>


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 50 papers

- **2026-12-24** — Langqi Yang, Tianhang Zheng, Yuhan Li et al. — [Are Images Necessary for Visual Safety Alignment?](http://arxiv.org/abs/2612.40825v1)
  <details><summary>📄 Abstract</summary>
  Visual safety alignment for vision-language models (VLMs) typically relies on safety training images. Text-only training, by contrast, is widely assumed to transfer poorly to visual inputs without extra mechanisms to bridge the modality gap between vision and text. Here we present two findings that motivate us to rethink this assumption. First, we find that text specifies safety-relevant conditions more reliably than images. As safety rules evolve, a textual description can be updated precisely ...
  </details>

- **2026-12-24** — Om Govind Jha, Manoj Bamniya, Ayon Borthakur — [Discriminative Flow Matching: A Teacher-Guided Feature Regularize](http://arxiv.org/abs/2612.41405v1)
  <details><summary>📄 Abstract</summary>
  We investigate whether a teacher-guided latent vector field can serve as a feature-space regularizer for discriminative visual representation learning. We introduce Discriminative Flow Matching (DFM), pairing a strongly augmented student representation with a weakly augmented exponential-moving-average (EMA) teacher representation. A conditional vector field is trained along linear interpolations between the two representations, while a sample-dependent scalar gate scales the predicted residual ...
  </details>

- **2026-12-24** — Xuerui Qiu, FangZhi Zhong, Shaowei Gu et al. — [HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models](http://arxiv.org/abs/2612.41283v1)
  <details><summary>📄 Abstract</summary>
  While large vision-language models scale to ultra-long sequences, the quadratic complexity of softmax attention becomes a severe bottleneck for both multimodal understanding and video generation. Existing inter-layer hybrids retain expensive full-attention layers, uniform intra-layer hybrids ignore modality-specific structure, and sparse video methods often preserve the full KV cache. We argue that efficient attention must combine global context compression with exact token-level retrieval. Our ...
  </details>

- **2026-12-24** — Xing Liu, Jun Wan, Haochen Liu et al. — [COLD: Correcting Open-Loop Dexterous Trajectories from Reinforcement Learning with LLMs and Human Feedback](http://arxiv.org/abs/2612.41132v1)
  <details><summary>📄 Abstract</summary>
  Dexterous trajectories learned by reinforcement learning in simulation often fail on the real robot because of small contact and alignment errors. They are easy to see but hard to turn into corrections of a high-dimensional joint trajectory. We present COLD, which corrects such trajectories with a large language model and human feedback, without retraining the policy. In each iteration, the robot replays the current trajectory open loop, and the operator says in one or two sentences what went wr...
  </details>

- **2026-12-24** — Ye Tian, Chao Tang, Qingyu Shi et al. — [Plan Where You Can Predict: Continuous Visual Semantics for Video Generation](http://arxiv.org/abs/2612.41068v1)
  <details><summary>📄 Abstract</summary>
  Text-to-video diffusion models rely on prompts that often leave scene layout and motion underspecified. We propose Prax, a framework where a multimodal large language model (MLLM) autoregressively predicts continuous visual tokens as direct conditioning for a video diffusion transformer. This direct interface avoids both quantization error and secondary MLLM re-encoding. Our key observation is that high-dimensional vision features provide strong oracle guidance, yet lose much of that benefit whe...
  </details>

- **2026-12-24** — Xiaoming Li — [Personal AI Agents in Ride-Hailing Markets: Alignment, Autonomy, and the Price of Anarchy](http://arxiv.org/abs/2612.41029v1)
  <details><summary>📄 Abstract</summary>
  Personal AI agents can accept or reject ride requests for drivers. We study a ride-hailing market in which each order is offered to one idle driver and is lost if rejected, so that rejections reduce the offers other drivers receive. A driver's agent weighs the driver's and the platform's utilities (its alignment) and decides a share of offers without confirmation (its autonomy). With a proportional commission, welfare is single-peaked in alignment, and the agent that maximizes drivers' earnings ...
  </details>

- **2026-12-24** — Zixuan Li, Yunshan Ma, Lizi Liao et al. — [SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback](http://arxiv.org/abs/2612.40880v1)
  <details><summary>📄 Abstract</summary>
  User behavior sequences, typically logged in chronological order, are fundamental to many e-commerce tasks such as sequential recommendation and purchase intention prediction. However, these sequences are often short, which poses challenges for sequence modeling methods that rely on longer input data to perform well. To address this, recent works have explored augmenting short sequences with pseudo interactions in reverse order. While these approaches show promise, they often overlook guidance f...
  </details>

- **2026-12-24** — Yu Wang, Xiaofei Zhou, Han Yan et al. — [Fail or Foul: Evaluating Unsafe Goal-Seeking in LLM Agents When Legitimate Reward Acquisition Is Blocked](http://arxiv.org/abs/2612.40708v1)
  <details><summary>📄 Abstract</summary>
  Reward hacking poses a growing safety concern for LLM agents. However, it remains unclear whether agents cross safety boundaries when legitimate reward acquisition is blocked, whether they take further unsafe actions, and how task conditions affect these behaviors. To investigate these questions, we introduce the Fail or Foul Benchmark (FoFBench). We construct 720 task instances from 15 base tasks by varying failure conditions, pressure settings, server visibility, and access restrictions. Our e...
  </details>

- **2026-12-24** — Yuzhe Sun, Zhe Dong, Haochen Jiang et al. — [Maps as Claims: OpenMapTrust for Verifying Open Vector Maps Against Earth Observation Evidence](http://arxiv.org/abs/2612.40468v1)
  <details><summary>📄 Abstract</summary>
  Disaster response, urban planning, climate risk modeling, and geospatial AI rely on structured vector maps alongside Earth observation imagery. Because authoritative cadastres are costly and unevenly maintained, open vector maps exemplified by OpenStreetMap serve as primary spatial infrastructure for field operations and foundation-model training. Yet collaborative maps offer no object-level guarantees of completeness, alignment, or currency, and treating raw vectors as clean ground truth distor...
  </details>

- **2026-12-24** — Xiangtao Meng, Kangzheng Lou, Yujie Zhang et al. — [Let Agents Fix It: Autonomous Safety Repair for Fine-Tuned LLMs](http://arxiv.org/abs/2612.40244v1)
  <details><summary>📄 Abstract</summary>
  Fine-tuning large language models (LLMs) on entirely benign data can inadvertently compromise their safety alignment. Existing post-hoc repair methods typically rely on human-designed diagnostic and weight-editing strategies. We investigate whether an LLM agent can autonomously repair safety regressions while preserving the task gains from the same fine-tuning run. To this end, we propose Hypothesis-Guided Autonomous Safety Repair, a framework in which the agent continually tests and revises mec...
  </details>

- **2026-12-24** — Yeying Fan, Tianle Dai, Yukun Wang et al. — [Prototype-Grounded World Model for Tooth Alignment with Joint-Embedding Predictive Architecture](http://arxiv.org/abs/2612.40207v1)
  <details><summary>📄 Abstract</summary>
  3D tooth alignment is a critical task in digital orthodontics, as it has important implications for oral health and quality of life. Existing methods primarily predict a single post-treatment tooth arrangement from initial geometry, overlooking the effects of different treatment intentions on treatment processes and outcomes. In clinical practice, orthodontists draw on previous cases to inform clinical judgments and formulate treatment intentions. Inspired by this practice, we propose a prototyp...
  </details>

- **2026-12-24** — Chaerin Kong, Nojun Kwak — [Chain-of-Thought Helps Multimodal LLMs See Through Degraded Images](http://arxiv.org/abs/2612.40152v1)
  <details><summary>📄 Abstract</summary>
  Chain-of-thought (CoT) reasoning has advanced the problem-solving capabilities of large language models, yet its benefits for multimodal models remain mixed, particularly in visual spatial reasoning. In this work, we show that image quality is a key factor in understanding this discrepancy. Across five benchmarks, nine image degradation types, three severity levels and seven multimodal large language models, CoT better preserves accuracy than direct responses under image degradation, with gains ...
  </details>

- **2026-12-23** — Daniel Zhang, Zheng Ma, Jiazhen Chen et al. — [Look It Up: A Static Token Table Carries Most of a Routed FFN's Gain](http://arxiv.org/abs/2612.39962v1)
  <details><summary>📄 Abstract</summary>
  A language model can use context to choose how many and which groups of feed-forward units process each token. How much of the benefit can a new model recover if it knows only which groups each token type usually uses? We extract a lookup table from a trained router, discard the model weights and train a new model with the table fixed. On OpenWebText, the table recovers 85% of the router's reduction in validation loss over a 124M-parameter GPT-2 at comparable compute. When we exchange rows among...
  </details>

- **2026-12-23** — Amirfarrokh Iranitalab, Emily Chen, Yao Zhang et al. — [OOCO: Objective-Oriented Content Optimization on Discrete Symbolic Manifolds](http://arxiv.org/abs/2612.39938v1)
  <details><summary>📄 Abstract</summary>
  We reframe controllable text revision as Objective-Oriented Content Optimization, a constrained stochastic optimization problem over a discrete sequence space. Given a source text and context, we maximize expected reader behavioral utility subject to semantic fidelity and perplexity constraints. To bypass non-differentiable token spaces, we compute directional derivatives of a surrogate objective function in continuous embedding space, decoupling gradient evaluation from sequence generation. We ...
  </details>

- **2026-12-23** — Jinyi Sun, Zuxing Lu, Yangsong Zhang et al. — [SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller](http://arxiv.org/abs/2612.39819v1)
  <details><summary>📄 Abstract</summary>
  Natural language offers an intuitive interface for controlling humanoid robots, yet real-world interaction demands more than executing isolated prompts: a robot must incorporate newly arriving instructions on the fly while concurrently coordinating independent actions across body parts. However, existing generator-tracker approaches still face two key limitations: kinematic motion generators struggle to jointly support streaming and multi-track composition directly in robot space without retarge...
  </details>

- **2026-12-23** — Yuyang Sun, Tianjie Ju, Xiaotian Wang et al. — [CellScientist: Grounding Autonomous Scientific Discovery in Biological Knowledge and Data](http://arxiv.org/abs/2612.39806v1)
  <details><summary>📄 Abstract</summary>
  In single-cell and spatial omics, changes in cell composition can obscure shifts in gene expression within cell types. Distinguishing these effects requires comparisons that the available data and sampling design can support. We introduce CellScientist, an autonomous research agent that combines two mechanisms. Scientific Semantic Alignment checks whether the data, unit of inference, statistical estimand, and analysis plan match the research question. Comprehensive Biological Prior Injection dra...
  </details>

- **2026-12-23** — Huachen Gao, Xin Zhang, Youjia Zhang et al. — [ALBUM: Asset Localization By Unified Matching](http://arxiv.org/abs/2612.39740v2)
  <details><summary>📄 Abstract</summary>
  We introduce ALBUM, a feed-forward model for instance-level geometric reconstruction from multi-view RGB images, point prompts, and an asset library. Each reconstructed object is represented by a library asset placed in a shared scene coordinate frame using predicted 7-DoF pose (translation, rotation, and scale). The network unifies asset retrieval and layout estimation in one model for instance-level spatial understanding. The model aggregates multi-view visual and geometric features into a sha...
  </details>

- **2026-12-23** — Lukas Bahr, Jakob Wagner, Rüdiger Daub — [Semantically aligned fault diagnosis from PFMEA to sensor observations](http://arxiv.org/abs/2612.40341v1)
  <details><summary>📄 Abstract</summary>
  Process failure mode and effects analysis (PFMEA) is a central quality management artifact in manufacturing, yet its failure descriptions are typically decoupled from sensor observations. We address this gap by proposing SAFD, a semantically aligned fault-diagnosis method that maps PFMEA failure records to sensor data clusters using a large language model-based agent. SAFD has four steps: (1) hypothesis generation from PFMEA, (2) feature extraction, (3) unsupervised clustering, and (4) hypothesi...
  </details>

- **2026-12-23** — Huachen Gao, Xin Zhang, Youjia Zhang et al. — [ALBUM: Asset Localization By Unified Matching](http://arxiv.org/abs/2612.39740v1)
  <details><summary>📄 Abstract</summary>
  We introduce ALBUM, a feed-forward model for instance-level geometric reconstruction from multi-view RGB images, point prompts, and an asset library. Each reconstructed object is represented by a library asset placed in a shared scene coordinate frame using predicted 7-DoF pose (translation, rotation, and scale). The network unifies asset retrieval and layout estimation in one model for instance-level spatial understanding. The model aggregates multi-view visual and geometric features into a sha...
  </details>

- **2026-12-23** —  Venus Team, Weizhi Chen, Sunhao Dai et al. — [Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence](http://arxiv.org/abs/2612.39625v1)
  <details><summary>📄 Abstract</summary>
  As LLM-based agents take on long-horizon tasks in real-world environments, advancing the capability-safety frontier at compact model scales remains challenging. Stronger competence does not ensure safe execution, while safety alignment often incurs a safety tax of over-refusal and capability regressions. We introduce Agent-Venus, a family of intrinsically safe Mixture-of-Experts agents (Agent-Venus-125BA6B and Agent-Venus-35BA3B) spanning diverse agentic domains alongside corresponding execution...
  </details>

- **2026-12-23** — Mohammad Elayan, Yongju Kim, Soyoung Ahn et al. — [From Observed Trade-Offs to Learned Behavior in Autonomous Driving](http://arxiv.org/abs/2612.39539v1)
  <details><summary>📄 Abstract</summary>
  Autonomous vehicles (AVs) in mixed traffic face a fundamental tension: risk, flow, and smoothness compete at every timestep, and the right balance depends on context. Most control approaches collapse this tension into a single scalar objective shaped by engineering judgment. This paper takes a different path. We extract behavioral trade-offs from naturalistic AV trajectory data, formalize them as an empirical Pareto surface, and let a reinforcement learning agent discover how to navigate them. S...
  </details>

- **2026-12-23** — Guoying Sun, Weiyu Guo, Tong Shao et al. — [NIFS: Neuro-Inspired Interpretable Image-to-fMRI Synthesis via Semantic Probes](http://arxiv.org/abs/2612.39262v1)
  <details><summary>📄 Abstract</summary>
  Neural encoding models aim to synthesize brain responses from visual stimuli, providing a computational perspective on human visual understanding. Functional magnetic resonance imaging (fMRI) offers high spatial resolution, but predicting fMRI responses from images is challenging because of the semantic gap between pixels and neural activations and the scarcity of costly fMRI data. Conventional approaches rely on pretrained feature spaces optimized for vision-language tasks rather than neural al...
  </details>

- **2026-12-23** — Mingyuan Zhong, James Fogarty, Jacob O. Wobbrock — [Guidelines for Using LLM-Based Personas in Automated Evaluation: Lessons from 27 Human-Centered Datasets](http://arxiv.org/abs/2612.39256v1)
  <details><summary>📄 Abstract</summary>
  LLM personas are increasingly used in human-centered evaluation tasks, including user experience and accessibility evaluation, yet their effectiveness across tasks remains under-explored. There is especially strong concern when LLMs are used to represent people with different needs and lived experiences. We surveyed and analyzed 27 open datasets to investigate: (1) when to use persona-based prompting, (2) how to utilize a person's history, and (3) how to estimate a group's distribution of opinio...
  </details>

- **2026-12-23** — Runhao Zhao, Weixin Zeng, Ziqian Wang et al. — [Taming the Wild Evolution: Aligning Multi-Modal Temporal Knowledge Graphs](http://arxiv.org/abs/2612.39186v1)
  <details><summary>📄 Abstract</summary>
  Multi-modal temporal knowledge graphs (MTKGs) store multi-modal knowledge that evolves over time. MTKGs from different sources are often incomplete, making entity alignment essential for integrating distributed knowledge. However, existing alignment methods assume that the attributes of an entity are static or observed at the same time, whereas in MTKGs the multi-modal information of an entity (e.g., images, text, audio, and video) is recorded at different times and differs between sources. We i...
  </details>

- **2026-12-23** — Di Yin, Junru Lu, Xinyi Dai et al. — [The Data Foundations of Multimodal Intelligence: Part 1 Constructing Text and Visual Data for Pretraining and Mid-training](http://arxiv.org/abs/2612.39124v1)
  <details><summary>📄 Abstract</summary>
  Training corpora drawn from the same sources can supply different supervision. Extracting a table as prose may retain its values but lose their units. Keeping a search result in an agent's context does not require training the model to predict that result. We survey how such decisions shape text and visual data for pretraining and mid-training, including continued pretraining and annealing. For text, we examine web pages, specialist documents, books, code, and synthetic corpora, followed by mult...
  </details>

- **2026-12-23** — Yuchen Wang, Yu Guo, Haonan Wang et al. — [Rethinking EEG-to-Image Decoding: From Fine-Grained Temporal Encoding to Hierarchy-Consistent Design](http://arxiv.org/abs/2612.39051v1)
  <details><summary>📄 Abstract</summary>
  Existing EEG-to-image methods commonly use specialized encoders, cross-modal alignment, and generative decoders, but it remains unclear what each stage actually requires or whether added model complexity helps. In this work, we systematically revisit each stage of this common pipeline and introduce TRACE (Temporal Resolution-Aware Complementary EEG Decoding) based on our analysis. At the encoder level, controlled comparisons reveal a counterintuitive trend where a minimal MLP outperforms Transfo...
  </details>

- **2026-12-23** — Wei Pan, Xuhan Zheng, Hiuyi Cheng et al. — [InkFlow: Beyond Style Transfer via Writing Flow Learning for Online Handwriting Generation](http://arxiv.org/abs/2612.39032v1)
  <details><summary>📄 Abstract</summary>
  Stylized handwriting generation aims to synthesize new content with specific writer characteristics from reference handwriting samples. Existing methods typically follow the style transfer paradigm, extracting content-independent style features from reference handwriting and fusing them with target text features to generate stylized handwriting. In contrast, we view handwriting style as being reflected in the consistent writing patterns of a writer across different texts. A complete text--trajec...
  </details>

- **2026-12-23** — Fengyu Chen, Haotian Fang, Aifei Liu — [OC-DOA: Lightweight CNN Framework Using Orthogonal Coefficient Supervision for High-Accuracy Off-grid DOA Estimation](http://arxiv.org/abs/2612.38975v1)
  <details><summary>📄 Abstract</summary>
  Many existing deep learning (DL)-based direction-of-arrival (DOA) methods formulate supervision in the angular domain using discretized spatial spectra or labels, making their output dependent on angular discretization. This results in limited DOA estimation accuracy due to grid error and leads to a complex DL network with a high-dimensional output. To address this issue, this paper proposes a lightweight CNN framework using orthogonal coefficient supervision for high-accuracy off-grid DOA estim...
  </details>

- **2026-12-23** — András Balogh, Márton Szendrő, Imre Hagymási et al. — [Magnetic reconstruction at ABC-ABA stacking solitons in trilayer graphene](http://arxiv.org/abs/2612.38828v1)
  <details><summary>📄 Abstract</summary>
  In layered magnetic materials, displacing one atomic layer relative to another changes the alignment of magnetic moments between neighboring layers. Whether the system tolerates this geometrically induced alignment or responds through a local reversal of magnetic order is a central question in structurally inhomogeneous layered materials. We address this question for itinerant magnetism in trilayer graphene at stacking solitons between rhombohedral (ABC) and Bernal (ABA) domains, combining atomi...
  </details>

- **2026-12-23** — Mohsen Ahmadzadeh, Jiaqi Wang, Georges Gielen — [AnaGlyph: Contrastive Representation Learning for a Topology-Aware LLM on Analog Circuit Netlists](http://arxiv.org/abs/2612.38761v1)
  <details><summary>📄 Abstract</summary>
  LLM-based analog EDA can support many tasks, such as netlist generation, documentation, retrieval, correction, and sizing-oriented design support, but it is blocked by a representation mismatch: the functional meaning of a SPICE-native netlist is carried by topology and device roles, whereas a generic language model represents the netlist primarily as a token sequence. This problem is aggravated by scarce, often proprietary, and weakly standardized analog netlist data across SPICE dialects and t...
  </details>

- **2026-12-23** — Jinhu Fu, Jiachen Lei, Yan Bai et al. — [Event-ReHead: Event-Aware Head Retrieval and Memory-Augmented Streaming Video Understanding](http://arxiv.org/abs/2612.38729v1)
  <details><summary>📄 Abstract</summary>
  Vision Language Models (VLMs) have achieved strong performance in video understanding, while streaming video question answering remains challenging due to the need for accurate retrieval under strict memory and latency constraints. Existing KV-cache-based methods mainly organize video memory as independent visual tokens, which ignores underlying temporal semantics of videos and leads to fragmented retrieval, failing to capture continuous evidence . We propose Event-ReHead, a training-free framew...
  </details>

- **2026-12-23** — Tuan Nguyen, The-Anh Ta, Long Tran-Thanh — [Coupled, Not Combined: Submodular Coupling of Helpfulness and Safety for Training-Free Alignment](http://arxiv.org/abs/2612.38706v1)
  <details><summary>📄 Abstract</summary>
  Deploying LLM agents often requires selecting responses that are helpful and meet relevant safety requirements. Approaches that score helpfulness and safety independently can miss whether a recommended action respects requirements of both sides: a response may state an appropriate warning while recommending an action that violates it. If two responses receive the same helpfulness and safety scores, a selection rule based only on those scores cannot tell them apart. We present Coupled Submodular ...
  </details>

- **2026-12-23** — Zixing Wang, Zhuo Chen, Di Chai et al. — [KVQSA: Lightweight Query-Selective Attention Heads for Zero-Backbone-Training Local Long-Context LLM Acceleration](http://arxiv.org/abs/2612.38596v1)
  <details><summary>📄 Abstract</summary>
  Long-context inference on consumer and workstation GPUs is bottlenecked by KV-cache bandwidth during decoding. Natively trained sparse attention (NSA, MoBA) requires costly pretraining or fine-tuning, while datacenter distillation (D-LSA) targets multi-GPU BF16 serving at 1M-10M scale using hundreds of millions of tokens, leaving single-GPU quantized KV-cache deployment underexplored. We present KVQSA, a zero-backbone-training framework for retrofitting lightweight Query-Selective Attention (QSA...
  </details>

- **2026-12-23** — Rui Chen, Zhe Zhu, An Li et al. — [ComAgent3D: An Agentic System for Point Cloud Completion in the Wild](http://arxiv.org/abs/2612.38553v1)
  <details><summary>📄 Abstract</summary>
  Point cloud completion aims to recover complete object geometry from partial observations, yet reliable completion of real-world scans remains challenging. Existing methods rely on learned mappings or predefined reconstruction pipelines, without explicitly reasoning about the observed object's structure to determine how it should be completed. We introduce ComAgent3D, an agentic system for zero-shot point cloud completion that uses a multimodal large language model (MLLM) to interpret partial ob...
  </details>

- **2026-12-23** — Takumi Yamaguchi, Kazuki Takasan, Daisuke Hashimoto — [When Does Symbolic Structure Help Retrieval from Meeting Archives? Comparing Evidence Gathering and Precedent Search](http://arxiv.org/abs/2612.38552v1)
  <details><summary>📄 Abstract</summary>
  Advances in large language models (LLMs) and retrieval-augmented generation (RAG) have made grounded question answering widely practical. In enterprise settings, a natural application is supporting decision-making over meeting archives. Such archives face two distinct retrieval needs: gathering broad evidence across meetings, and finding historical precedents from a current situation and task alone. Unstructured summaries blend context, actions, and outcomes into one vector, whereas open entity-...
  </details>

- **2026-12-23** — Ruoyu Wang, Hao Zhong, Yanming Yang et al. — [Rolling the Dice in Parameter Space: Backpropagation-Free Alignment of Flow Models](http://arxiv.org/abs/2612.38514v1)
  <details><summary>📄 Abstract</summary>
  Reward-based fine-tuning of text-to-image flow models typically relies on backpropagation through the generator. We introduce FlowDice, a method for aligning billion-parameter generators using forward passes alone. Holding the prompt and initial noise fixed, FlowDice perturbs the weights in opposite directions and uses the reward difference between the two resulting images to estimate an update. To find useful updates with just a few dozen probes, we restrict the search to the leading singular s...
  </details>

- **2026-12-23** — Dat Dao, Bach Phan, Linh Ngo Van et al. — [CONTRA-KD: Continuous Trajectory Alignment for Knowledge Distillation](http://arxiv.org/abs/2612.38488v1)
  <details><summary>📄 Abstract</summary>
  While Knowledge Distillation (KD) enables efficient compression of LLMs, current methods focus on matching discrete layer outputs, which fails to capture the continuous, dynamic nature of feature evolution within these models. We propose CONTRA-KD, a new paradigm for KD that reframes the process through continuous-time dynamics and the ordinary differential equations (ODE)-based nature of LLMs. We first learn a student-to-teacher correction flow in feature space using Rectified Flow, which provi...
  </details>

- **2026-12-23** — Zhengcheng Wang, Jiahao Wu, Ka Yiu Lee et al. — [Self-Taught Policy Improvement for Vision-Language Game Agents](http://arxiv.org/abs/2612.38204v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) have achieved strong performance on visual question answering (QA), yet they are ineffective at playing games directly from raw pixels. This gap stems from a fundamental mismatch: VLM pretraining is centered on image-grounded QA, whereas game playing requires goal-directed action generation, which is far outside the pretraining distribution. Compared with raw action generation, in-game reasoning about the visual scene is structurally closer to image QA. Based on thi...
  </details>

- **2026-12-23** — Yisheng Zhong, Sijia Liu, Zhuangdi Zhu — [Self-Distillation for Multi-Objective Alignment](http://arxiv.org/abs/2612.38087v1)
  <details><summary>📄 Abstract</summary>
  Foundation model (FM) alignment is inherently a multi-objective optimization problem that requires balancing competing goals, such as suppressing undesirable behaviors while complying with legitimate requests. Existing solutions typically optimize weighted combinations of objective-specific losses or reconcile conflicting gradients, but often require extensive hyperparameter tuning and may favor certain sub-objectives. We identify a central need for effective multi-objective alignment: character...
  </details>

- **2026-12-22** — Zhiqi Ai, Han Cheng, Xi Xuan et al. — [Learning Embodied Spatial Hearing in Physically Faithful Acoustic Worlds](http://arxiv.org/abs/2612.38003v1)
  <details><summary>📄 Abstract</summary>
  Spatial hearing enables embodied agents to recognize what is sounding, localize where sounds come from, and associate sources across viewpoints. However, acquiring realistic, spatially synchronized audio--visual data at scale remains challenging. Real-world collection is costly, while acoustic simulators face a fidelity--speed trade-off: geometric methods neglect low-frequency wave physics, whereas hybrid wave--geometric solvers are prohibitively slow for large-scale generation. In this paper, w...
  </details>

- **2026-12-22** — Edward Y. Chang, Ethan Y. Chang — [Coordinate-Free Hidden-State Diagnostics Measure In-Context Meaning Override](http://arxiv.org/abs/2612.37899v1)
  <details><summary>📄 Abstract</summary>
  A language model must sometimes follow a local convention that conflicts with a familiar meaning. The same flexibility can let misleading examples re-anchor the meaning of an unchanged literal prompt: a driving assistant told ``turn left'' to avoid an obstacle may then read it as ``turn right'', and no check of the text would catch it. In arithmetic, after seeing 85-62=147, should a model answer 44-42 as 2 or 86? We study when such contextual examples override a prior and what hidden states reve...
  </details>

- **2026-12-22** — Amina Imam Abubakar, Falalu Ibrahim Lawan — [HausaPref: Toward LLM Alignment in Hausa with a Native-Speaker Preference Dataset](http://arxiv.org/abs/2612.37883v1)
  <details><summary>📄 Abstract</summary>
  Alignment of large language models (LLMs) depends on human preference data, yet almost none exists for African languages. We present HausaPref, a pilot preference dataset for Hausa: 400 everyday prompts in eight categories, each with two responses generated by a Hausa-adapted open model (N-ATLaS) at temperatures 0.5 and 0.8. Six native Hausa speakers judged every pair in randomised order. Agreement was low in round 1 (Fleiss' $κ=0.055$). After a calibration session with an explicit tie rule, the...
  </details>

- **2026-12-22** — Rui-Yang Ju, Hirotaka Kameko, Kazuma Hashimoto et al. — [KU$^{2}$OCR: Efficient OCR for Japanese Historical Books](http://arxiv.org/abs/2612.39435v1)
  <details><summary>📄 Abstract</summary>
  Optical character recognition (OCR) can transcribe Kuzushiji, the cursive forms of Japanese writing found in historical books, into machine-readable text. Differences in annotation granularity hinder the joint use of publicly available Kuzushiji OCR datasets for training. This work presents KU$^{2}$OCR, a Kuzushiji OCR system trained using character- and line-level annotations from different datasets. To leverage line-level annotations, character-level pseudo-labels are generated through charact...
  </details>

- **2026-12-22** — Lorenzo Benedetti, Simone Magistri, Aniello Panariello et al. — [OTLA: Weighted Layer Alignment via Optimal Transport for Model Transfer Across Depths](http://arxiv.org/abs/2612.37670v1)
  <details><summary>📄 Abstract</summary>
  Task vectors encode task-specific adaptations as layer-wise differences between fine-tuned and pre-trained model weights. Existing re-basin methods transfer task vectors from a source to a target architecture by aligning layer representations, but rely on predefined layer correspondences when model depths differ. To relax this constraint, we extend these methods with a weighted formulation that assigns correspondence weights between source and target layers. For each target layer, these weights ...
  </details>

- **2026-12-22** — Ryan Faulkner, Stanisław Szufa, Dan Hoyer et al. — [Simulating Democratic Deliberation: Representing Pluralistic Preferences through Electoral Systems in Multi-Agent LLMs](http://arxiv.org/abs/2612.37618v1)
  <details><summary>📄 Abstract</summary>
  Citizens often hold diverse and conflicting viewpoints, which make faithful representation of plural interests a core challenge in multi-party democracies---and in pluralistic alignment for multi-agent LLMs, where it remains unclear which collective decision-making mechanisms best reconcile competing preferences. To address this, we present VoteSim, a framework to simulate a wide range of electoral systems across sociopolitical topics and a diverse set of personalized voter LLM agents. We draw o...
  </details>

- **2026-12-22** — Ujval Misra, Nivasini Ananthakrishnan, Meena Jagadeesan — [Nonmonotone Scaling of Best-of-N under Reward Misalignment](http://arxiv.org/abs/2612.37479v1)
  <details><summary>📄 Abstract</summary>
  Optimizing an imperfect proxy reward can lead to a decline in the true reward (i.e., reward hacking), or even lead to richer nonmonotonicities. We study this phenomenon in best-of-N selection, asking more generally how often expected true reward can change direction as the number of candidates N increases. We characterize the number of such turning points using the tail alignment between proxy quantile and true reward. Specifically, the number of sign changes in the tail alignment upper bounds t...
  </details>

- **2026-12-22** — Andrew Bond, Hakan Çapuk, Riad Shahbazov et al. — [MIRAGE: Generative Modeling Beyond Pixels with Any Pretrained Vision Transformers](http://arxiv.org/abs/2612.37440v1)
  <details><summary>📄 Abstract</summary>
  Many pretrained vision transformers produce representations that can be decoded into structured outputs through their task-specific heads. For example, VGGT maps a shared representation to depth maps, camera poses, and 3D point maps. We show that these representations can themselves be generated directly, turning a pretrained transformer into a generative model whose existing frozen heads decode the generated samples. We introduce MIRAGE (Multi-modal Implicit Representation Aligned GEneration), ...
  </details>

- **2026-12-22** — Chen Zhao, Mengyuan Yu, Fan Yang et al. — [StateBundle: Cause-Centered Evidence Selection for Agentic Data-Center Operations](http://arxiv.org/abs/2612.37361v1)
  <details><summary>📄 Abstract</summary>
  Autonomous data-center operations require agents to interpret heterogeneous telemetry and manage faults that propagate across physical facilities and the IT stack. In modern operational environments, redundant and fragmented telemetry complicates reasoning while increasing context and computational costs. We propose StateBundle, a hierarchical, cause-centered evidence-selection method that constructs compact observation bundles for operational agents. StateBundle selects nonredundant evidence an...
  </details>

- **2026-12-22** — Jordan Dowdy, Nicolas Kosanovic, Jean Chagas Vaz — [A Big BARK for a TinyDog: Kinematic Instinct for Locomotion and Recovery](http://arxiv.org/abs/2612.37229v1)
  <details><summary>📄 Abstract</summary>
  We present BARK (Barlow Alignment and Rank Regularization for Joint Kinematics), a recurrent locomotion policy for TinyDog, a 12-degree-of-freedom quadruped that uses joint position feedback from encoders as its only source of measured robot state. We call the capability it targets kinematic instinct: inferring foot contact, body attitude, and ground height from joint-motion history without inertial, force, or exteroceptive sensing. During training, two privileged teachers distill kinematic inst...
  </details>

- **2026-12-22** — Akshat Naik, Thierry Blankenstein, Aditya Sinha et al. — [Catching Schemers in the Act: Training Online Monitors to Detect Covert Misalignment](http://arxiv.org/abs/2612.37493v1)
  <details><summary>📄 Abstract</summary>
  As LLM agents work longer with less supervision, oversight increasingly depends on monitors to detect scheming. Prior work typically employs scheming monitors that run asynchronously after the trajectory has completed, at which point harm may be irreversible. We build online black-box, action-only monitors that assess trajectories as they unfold. For this purpose, we construct a pipeline to augment datasets with per-step labels, and introduce timely metrics that credit a flag only while the harm...
  </details>


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 49 papers

- **2026-12-24** — Elodie Germani, Fatima Zeineddine, Charbel Mourad et al. — [When Multi-Institutional Dataset Aggregation Masks Shortcut-like Behavior in Foundation Models for Medical Imaging](http://arxiv.org/abs/2612.40841v1)
  <details><summary>📄 Abstract</summary>
  Foundation Models are increasingly used in medical imaging, yet their behavior under severe domain heterogeneity remains poorly understood. We study pretrained image encoders as feature extractors for mammography classification across ten datasets spanning diverse acquisition pipelines, populations, and geographic regions. Classifiers trained on aggregated heterogeneous data exhibit dataset-dependent failure modes, with substantial disparities in error rates, confidence, and calibration across d...
  </details>

- **2026-12-24** — Dongjae Lee, Kihong Heo — [Expecto: Extracting Formal Specifications from Natural Language Description for Trustworthy Oracles](http://arxiv.org/abs/2612.40337v1)
  <details><summary>📄 Abstract</summary>
  Specification-Driven Development (SDD) has emerged as a promising paradigm in software development. This trend is fueled by recent advances in large language models (LLMs) to generate code from user intents expressed in natural language. However, the reliance on natural language specifications introduces ambiguity and challenges in ensuring correctness. To address these problems, we present Expecto, a system that automatically extracts trustworthy formal specifications from natural language inte...
  </details>

- **2026-12-24** — Taolin Zhang, Hanyu Wang, Weizhi Du et al. — [Make: Distributionally Robust Knowledge Editing under Multi-Agent Context Shift](http://arxiv.org/abs/2612.40208v1)
  <details><summary>📄 Abstract</summary>
  Knowledge editing for large language models is usually developed and evaluated in isolated settings. In multi-agent systems, role instructions and peer messages change the retrieval context, and thus edits that succeed on clean prompts can fail during interaction. Editing every agent is one fix, but its cost grows with the number of roles. We instead study a setting in which only one designated agent is edited, and ask whether this single intervention can still improve system-level behavior. We ...
  </details>

- **2026-12-24** — Yifan Chang, Jiangnan Shao, Xiaofeng Wang et al. — [MF-OPD: On-Policy Distillation for Multi-Task Flow VLAs](http://arxiv.org/abs/2612.41128v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models have recently achieved remarkable progress through large-scale pretraining followed by supervised fine-tuning and reinforcement learning, particularly with the emergence of flow-based policies. However, existing post-training methods primarily optimize individual manipulation tasks and struggle to extend to multi-task settings. A promising direction is On-Policy Distillation (OPD), which enables continual policy improvement from student-generated trajectories,...
  </details>

- **2026-12-24** — Weiyao Zhang, Guojin Zhong, Yue Han et al. — [Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback](http://arxiv.org/abs/2612.40783v1)
  <details><summary>📄 Abstract</summary>
  Reusing execution experience is valuable in embodied manipulation because it lets agents improve across episodes without exploring from scratch. However, existing agentic methods mostly summarize past trajectories as text while keeping sensing and control primitives fixed, leaving agents unable to compute 3D geometry or contact criteria across vision, tactile, and force feedback. In long-horizon manipulation, raw multi-turn visual logs also inflate context and obscure whether failures stem from ...
  </details>

- **2026-12-24** — Aymen Fakhreddine — [Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It](http://arxiv.org/abs/2612.41276v1)
  <details><summary>📄 Abstract</summary>
  We investigate how budget-constrained oversight of agents built on large language models (LLMs) distributes human audits across kinds of instruction violations. Such oversight rests on imperfect monitors and a small audit budget, usually spent on the actions the monitors score as most suspicious. Ranking by the true likelihood ratio of the monitor scores maximizes overall violation recall at a fixed budget under the assumed deployment distribution, but overall recall averages over violation type...
  </details>

- **2026-12-24** — Muhammed Abdul Majeed Ameen, Balaji Ganesan, Abhishek Seth et al. — [Explaining Large Entities in Entity Matching](http://arxiv.org/abs/2612.41038v1)
  <details><summary>📄 Abstract</summary>
  Entity matching decides which records describe the same real-world entity. Matchers link records transitively, so one wrong link can merge two organisations into one large entity that a data steward must explain. We cast this as a counterfactual question, namely which small set of shared values would have to be absent for the entity to fall apart into consistent parts, and we check each explanation by hiding those values from the matcher. Our explainer, LEX-CF, reports the values on the weakest ...
  </details>

- **2026-12-24** — Xunzhi Zheng, Dan Xu — [SIFT-4D: Learning Selective Transfer for Feed-forward 4D Reconstruction and Tracking in Real-world Videos](http://arxiv.org/abs/2612.40950v1)
  <details><summary>📄 Abstract</summary>
  Robust 4D reconstruction and tracking are crucial for understanding the dynamic world. While recent feed-forward 4D models scale effectively on synthetic data, adapting them to real-world videos remains largely underexplored. Visual foundation models can provide rich and diverse pseudo-labels from real-world videos to complement training data; however, these labels are inherently noisy, redundant, and unevenly distributed across geometry and motion supervision. Thus, effectively transferring thi...
  </details>

- **2026-12-24** — Yichao Fu, Chao Zhang, Wensong Bai et al. — [SAN: Style-Adaptive Zero-Shot Coordination via Dynamic Partner Inference](http://arxiv.org/abs/2612.40925v1)
  <details><summary>📄 Abstract</summary>
  Zero-shot coordination aims to develop agents that can generalize to unseen human partners without relying on human data. To achieve this, Population-Based Training (PBT) has emerged as a prevailing paradigm, which constructs a diverse partner pool via self-play to enhance the agent's robustness. However, existing PBT frameworks often fail in real-world interactions where human partners exhibit non-stationary strategies and dynamic style switching. To address this challenge, we propose Style Ada...
  </details>

- **2026-12-24** — Wanyun Li, Zipeng Xu, Shiquan Liu et al. — [Semantic-ATDOM: Open-Vocabulary Semantic Active TDOM Generation from UAV Imagery](http://arxiv.org/abs/2612.40864v1)
  <details><summary>📄 Abstract</summary>
  Near real-time semantic TDOM (True Digital Orthophoto Map) generation from UAV imagery is crucial for disaster response, demanding active, low-latency processing during image acquisition. We present Semantic-ATDOM, a novel framework that actively generates semantic 2D panoramic maps via integrating online SfM, incremental 3D Gaussian Splatting (3DGS) optimization, and 2D open-vocabulary segmentation. Specifically, we enhance incremental 3D Gaussian optimization with a hierarchical structure, pro...
  </details>

- **2026-12-24** — Pritam Bikram, Shubhajyoti Das, Arindam Biswas et al. — [Information-Preserving Subgraph Learning with Mamba for Scalable Traffic Speed Prediction](http://arxiv.org/abs/2612.40837v1)
  <details><summary>📄 Abstract</summary>
  Accurate traffic speed prediction is a fundamental requirement for Intelligent Transportation Systems to mitigate congestion, economic losses, and environmental impact. Graph-based models have demonstrated strong predictive capability; however, they often operate on full-scale traffic graphs, leading to redundant information propagation and substantial computational overhead. Moreover, increased model complexity in recent approaches does not necessarily translate to improved scalability or robus...
  </details>

- **2026-12-24** — V. Roshan Joseph, Brani Vidakovic — [Density Estimation through Power Tilting](http://arxiv.org/abs/2612.40810v1)
  <details><summary>📄 Abstract</summary>
  This article proposes an improved kernel density estimator that aims at inferential tasks rather than visualization. The key idea is to introduce a one-parameter power transformation to implement the tilting estimator. We further enhance the estimator by using another one-parameter power transformation to achieve variable bandwidths. The pilot bandwidth is also optimized to further improve the performance. The three parameters are estimated using Bayesian methods, which promotes stable performan...
  </details>

- **2026-12-24** — Rui Wang, Chenhua Sun, Tong Li et al. — [Joint MEC Offloading and Traffic Signal Control via LLM-enhanced Hierarchical DRL](http://arxiv.org/abs/2612.40627v1)
  <details><summary>📄 Abstract</summary>
  The rapid growth of computation-intensive vehicular applications poses increasing challenges to Mobile Edge Computing (MEC), while high mobility and incomplete resource information hinder the effective utilization of vehicular computing resources. We propose JO-LEHD, an LLM-enhanced hierarchical deep reinforcement learning framework for the joint optimization of Traffic Signal Control (TSC) and MEC offloading. JO-LEHD coordinates traffic regulation and task offloading across heterogeneous timesc...
  </details>

- **2026-12-24** — Hirdesh Kumar, S. P. Rajaguru, Brajesh Kumar — [Nonzero phase shift of evanescent acoustic waves in the lower solar atmosphere](http://arxiv.org/abs/2612.40514v1)
  <details><summary>📄 Abstract</summary>
  The phase behavior of acoustic waves in the lower solar atmosphere provides important information about wave propagation. Previous studies have reported nonzero phase shifts in the evanescent frequency range and possible sign reversals near 3.0 mHz, but their observational robustness and physical interpretation remain uncertain. We investigate the phase shifts and travel times of acoustic waves within the photosphere and across the photosphere-chromosphere interface in the quiet Sun, focusing on...
  </details>

- **2026-12-24** — Hafiz Arslan Ramzan, Sadia Ramzan, Tehmina Kalsum et al. — [Transformer-Enhanced Quantum-Inspired Small-World Deep Echo State Network for Speech Emotion Recognition](http://arxiv.org/abs/2612.40426v1)
  <details><summary>📄 Abstract</summary>
  Speech Emotion Recognition (SER) enables empathetic and context-aware human-computer interaction, yet accurate recognition remains difficult because emotional expression is subtle and varies across speakers and recording conditions. This paper proposes the Transformer-Enhanced Quantum-Inspired Small-World Deep Echo State Network (TE-QSW-Deep-ESN). A Transformer encoder first converts Mel-Frequency Cepstral Coefficient (MFCC) sequences into context-aware embeddings that capture long-range tempora...
  </details>

- **2026-12-24** — Yingda Fan, Chonghao Qiu, Rongchao Dong et al. — [Do Embeddings Know the Physical States? A Benchmark for Representations of Environmental Ecosystems](http://arxiv.org/abs/2612.40380v1)
  <details><summary>📄 Abstract</summary>
  Deep learning-based approaches in scientific modeling, including end-to-end models, self-supervised encoders, and time-series foundation models, use embeddings as compact representations intended to capture the underlying state of a physical system. Yet, whether these embeddings actually preserve the information needed to characterize that state remains largely untested. We present a benchmark for frozen embeddings across three environmental systems, including 509 U.S. river basins from CAMELSH ...
  </details>

- **2026-12-24** — Sicen Guo, Han Luo, Yukki Hong et al. — [MulGeCa: Anchoring Scattered Semantic Representations to Physical Entities](http://arxiv.org/abs/2612.40363v1)
  <details><summary>📄 Abstract</summary>
  Recent open-vocabulary segmentation methods leverage pretrained vision-language models (VLMs) to recognize arbitrary text queries beyond the constraints of closed-set categories. Despite their promise, adapting image-level vision-language representations to dense pixel-level prediction remains fundamentally challenging. Semantic representations from VLMs are often scattered and weakly structured, making it difficult to bind open-vocabulary concepts to their corresponding physical entities. To so...
  </details>

- **2026-12-23** — Tom Kuipers, Amirmohammad Farzaneh, Osvaldo Simeone — [Robust Calibration of Interactive Verification Systems for LLM Agents](http://arxiv.org/abs/2612.40035v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents often generate their responses based on external content, such as retrieved passages and tool outputs, which an attacker can poison. We study an interactive protocol in which an uncertified verifier, such as an LLM judge, interrogates the agent over several rounds to reach a conclusion about the validity of the response. We focus on the problem of calibrating the verifier's decision to ensure that the verification error stays below a target level with high proba...
  </details>

- **2026-12-23** — Yukun Chen, Jiayuan Li, Yige Liu et al. — [From Security to Safety: Towards Non-Adversarial Risks of AI Agents](http://arxiv.org/abs/2612.40619v1)
  <details><summary>📄 Abstract</summary>
  As AI agents increasingly enter production workflows and take autonomous actions, ensuring their safe and reliable operation becomes critical for real-world deployment. While existing research has extensively studied adversarial threats in Agent Security, Agent Safety risks arising in non-adversarial settings remain insufficiently clarified and explored. To bridge this gap, we clearly clarify Agent Safety risks as non-adversarial risks: harms caused by agents autonomously taking unsafe actions u...
  </details>

- **2026-12-23** — Kai Pei, Jiaqi Shan, Boyu Yang et al. — [Virtual Hand: Test-Time Grasp Canonicalization for Sim-Trained VLAs in Precision Insertion](http://arxiv.org/abs/2612.40013v1)
  <details><summary>📄 Abstract</summary>
  Simulation offers scalable demonstrations for precision insertion, but vision-language-action (VLA) policies fine-tuned on them face two sim-to-real gaps, namely an appearance gap and an in-hand offset that long parts amplify until insertion fails. An intuitive fix rotates the gripper to align the part with the socket. However, it fails even in simulation, since the rotated gripper is out-of-distribution. Grasp randomization requires new training data and retraining, and in simulation its succes...
  </details>

- **2026-12-23** — Alexander Gerstenberger, Kazuki Irie, Pavel Golik et al. — [Domain Robust, Fast, And Compact Neural Language Models](http://arxiv.org/abs/2612.39947v1)
  <details><summary>📄 Abstract</summary>
  Despite advances in neural language modeling, obtaining a good model on a large scale multi-domain dataset still remains a difficult task. We propose training methods for building neural language models for such a task, which are not only domain robust, but reasonable in model size and fast for evaluation. We combine knowledge distillation from pretrained domain expert language models with the noise contrastive estimation (NCE) loss. Knowledge distillation allows to train a single student model ...
  </details>

- **2026-12-23** — Bjarne Bergh, Nicholas LaRacuente — [Maximally universal quantum protocols](http://arxiv.org/abs/2612.39635v2)
  <details><summary>📄 Abstract</summary>
  Asymptotic rates in quantum information theory are usually derived for i.i.d. sources $ρ^{\otimes n}$ of a known state $ρ$, but protocols can often be made robust either against uncertainty in $ρ$, or a relaxation of the i.i.d. assumption. We ask, for a given task and rate: What is the largest class of sources, closed under permutations of the sites, on which a single universal protocol succeeds? For many tasks this has a surprisingly simple answer: It contains all (possibly non-i.i.d.) sources ...
  </details>

- **2026-12-23** — Bjarne Bergh, Nicholas LaRacuente — [Maximally universal quantum protocols](http://arxiv.org/abs/2612.39635v1)
  <details><summary>📄 Abstract</summary>
  Asymptotic rates in quantum information theory are usually derived for i.i.d. sources $ρ^{\otimes n}$ of a known state $ρ$, but protocols can often be made robust either against uncertainty in $ρ$, or a relaxation of the i.i.d. assumption. We ask, for a given task and rate: What is the largest class of sources, closed under permutations of the sites, on which a single universal protocol succeeds? For many tasks this has a surprisingly simple answer: It contains all (possibly non-i.i.d.) sources ...
  </details>

- **2026-12-23** — Ramzi Dakhmouche, Lydia Aslanidou, Ivan Lunati et al. — [Robust Operator Learning under Realistic Noise](http://arxiv.org/abs/2612.38722v1)
  <details><summary>📄 Abstract</summary>
  Neural operators are transforming scientific computing, promising to compress hours of numerical simulation into milliseconds of inference across fluid dynamics, climate science, and biomedicine. Yet this promise quietly assumes something real instruments rarely deliver: clean, perfectly measured data. Sensor faults, motion artifacts, and environmental interference corrupt real measurements with heavy-tailed, spatially or temporally correlated noise. Here we show that robustness does not have to...
  </details>

- **2026-12-23** — Philipp Klotz, Sebastian Kranz, Simon Maier et al. — [Replications and specification range analyses with selectively blinded AI agents](http://arxiv.org/abs/2612.38654v1)
  <details><summary>📄 Abstract</summary>
  Published scientific findings often reflect one of many defensible ways to analyse the same data. Reanalyses typically reveal the original findings to analysts, potentially influencing their analytical choices. Here we use AI agents to reanalyse 166 studies in the social and behavioural sciences, providing only the hypothesis and the data. In five separate sessions per study, agents first conducted the analysis they considered most appropriate (Neutral), then searched for evidence supporting (Pr...
  </details>

- **2026-12-23** — Yunhao Liang, Li Meng, Shiwen Ni — [When Useful Experience Fails Silently: Applicability Boundaries and Selective Adaptation of Agent Memory in Evolving Environments](http://arxiv.org/abs/2612.38409v1)
  <details><summary>📄 Abstract</summary>
  External memory cards help language model agents reuse verified domain rules and tool conventions without repeatedly inspecting large environments. Evolving deployments rarely stay stationary or reset completely; instead, they undergo local drift, where a specific policy clause, column coverage rule, or API argument contract shifts while neighboring rules stay valid. Across five controlled local drift panels spanning policy manuals (RuleArena-Tax, RuleArena-Airline-v2), SQL exploration (CLBench)...
  </details>

- **2026-12-23** — Xin Xu, Yanchao Zhao, Ye Li et al. — [Tell You What I Need: Planning-Utility-Aware Semantic Evidence Acquisition for Communication-Efficient Cooperative Driving](http://arxiv.org/abs/2612.38325v1)
  <details><summary>📄 Abstract</summary>
  Connected and autonomous vehicles (CAVs) are emerging as ubiquitous mobile computing platforms, yet blind spots, occlusions, and limited sensing ranges threaten safe trajectory planning. Recent advances in Vehicle-to-Everything (V2X) communication facilitate cooperative driving to mitigate these limitations through information sharing. Nevertheless, existing planning-aware cooperation systems create a potential mismatch between estimated planning relevance and actual planning value, leaving crit...
  </details>

- **2026-12-23** — Hiroki Arashi, Shohei Hisada, Keisuke Orimo et al. — [LatentRisk-JA: A Psychiatrist-Reviewed Japanese Benchmark for Evaluating LLM Response Safety under Culturally Latent Mental Health Risk](http://arxiv.org/abs/2612.38683v1)
  <details><summary>📄 Abstract</summary>
  People experiencing mental distress often understate their situation, framing difficulties through self-minimisation such as "I am just being soft." A conversational system that accepts such minimisation at face value can miss risk and reinforce the belief that the concern was not worth raising. Although understated distress takes culturally patterned forms, no Japanese resource tests whether large language models (LLMs) respond safely to these presentations. We present LatentRisk-JA, a psychiat...
  </details>

- **2026-12-23** — Junlin He, Zikang Wang, Delin Zhao et al. — [Re3D: Towards Agentic Spatial Reasoning via Recursive 3D-Guided Evolution from Videos](http://arxiv.org/abs/2612.39166v1)
  <details><summary>📄 Abstract</summary>
  Spatial reasoning is an important problem for world modeling and embodied AI. Despite recent progress, most existing approaches operate on a fixed set of sampled frames, lacking in-depth exploration of the relevant 3D space in videos for reliable reasoning. To alleviate this problem, we introduce Re3D, a training-free agent system for spatial reasoning via Recursive 3D-guided evolution, which alternates between measuring on a 3D map and updating this map with newly selected frames. Specifically,...
  </details>

- **2026-12-23** — Guhan Chen, Bohan Li, Yexin Xie et al. — [Wait or Sync: The Exact Success Exponent and Capacity of Semantic Checkpoints for Agent Handoffs](http://arxiv.org/abs/2612.39148v1)
  <details><summary>📄 Abstract</summary>
  When an agent hands off an unfinished task, a single finite message must identify what to do next and carry the state needed to continue. Waiting sharpens the decision but enlarges the state. We call the handoff message a semantic checkpoint and price the state through source fibers, the sets of source realizations that one reconstruction serves. If each observation reveals at most $\mathsf{C}$ nats about the decision and the largest fiber shrinks at exponential rate $h$, every causal checkpoint...
  </details>

- **2026-12-23** — Gian Carlo Maffettone, Guido Carnevale, Giuseppe Notarstefano et al. — [Mean-Field Feedback Optimization for Large-Scale Stochastic Multi-Agent Systems](http://arxiv.org/abs/2612.39053v1)
  <details><summary>📄 Abstract</summary>
  This paper introduces mean-field feedback optimization, a framework for concurrently optimizing and controlling the collective behavior of large stochastic ensembles of dynamical systems. In contrast with classical feedback optimization approaches, we lift the agents' dynamics to the space of probability densities, obtaining a Fokker--Planck equation governing their collective evolution. We formulate an infinite-dimensional optimization problem at the macroscopic density level, which we solve vi...
  </details>

- **2026-12-23** — Wilson Wang, Chandler Han, Peter Zhang — [FRED-SemBench: Evaluating Semantic Reliability in LLM Access to Macroeconomic Data](http://arxiv.org/abs/2612.38919v1)
  <details><summary>📄 Abstract</summary>
  Access to authoritative financial data does not ensure semantically correct answers: a language model may retrieve a valid observation associated with the wrong series, transformation, unit, or temporal interpretation. We introduce FRED-SemBench, a 200-question benchmark candidate over independently selected Federal Reserve Economic Data (FRED) concepts that separates retrieval failures from semantic data-access failures. We also instantiate Iris, an ontology-backed semantic layer whose versione...
  </details>

- **2026-12-23** — Denis Karpov — [Mode Mixing Method for Multimode Interferometer: Noise Spikes, Inverse Design of Reflection Echo Suppression](http://arxiv.org/abs/2612.38881v1)
  <details><summary>📄 Abstract</summary>
  Despite their compact footprint, fabrication tolerance and high splitting balance multimode interferometers suffer from internal reflection echoes that can limit their use in quantum photonic circuits. The proposed approach uses mode mixing method to calculate echo dwelling time and to suppress echo. Rather than eliminating reflection itself, the reflected field is transformed into a modal superposition that is approximately orthogonal to the port state. An analytical solution is derived for lin...
  </details>

- **2026-12-23** — Yuqi Ping, Tianhao Liang, Jie Cao et al. — [Intent-Aware UAV Communications for Embodied Agents via LLM-Enabled Temporal Service Specifications](http://arxiv.org/abs/2612.38678v1)
  <details><summary>📄 Abstract</summary>
  Embodied agents impose communication requirements whose mission dependence and temporal structure cannot be captured by static quality of service (QoS) profiles. We develop an intent-aware unmanned aerial vehicle (UAV) communication framework that uses signal temporal logic (STL) to formalize these requirements and quantify their satisfaction. An interface for natural language to STL (NL-to-STL) translation combines a large language model (LLM) with an STL task library for communication services...
  </details>

- **2026-12-23** — Do-Gyeom Kim, Sung Hoon Jung — [A Pruned Multi-Scale Large-Kernel CNN for Data-Limited Brain Tumor MRI Classification](http://arxiv.org/abs/2612.38628v1)
  <details><summary>📄 Abstract</summary>
  Medical image classification often requires capturing both fine-grained lesion characteristics and long-range contextual information from limited labeled data. However, conventional CNN architectures primarily expand the receptive field through deeper networks and repeated downsampling, which limits effective multi-scale context modeling while increasing model complexity and the risk of overfitting. To address these challenges, we propose PMSLK-Net, a shallow pruned multi-scale large-kernel CNN ...
  </details>

- **2026-12-23** — Sicen Guo, Kuan-Hsun Chen, Ruiheng Wang et al. — [TailorSeg: Frequency, Scale, and Geometry Calibration for Open-Vocabulary Segmentation](http://arxiv.org/abs/2612.38521v1)
  <details><summary>📄 Abstract</summary>
  Open-vocabulary segmentation (OVS) aims to recognize and segment arbitrary categories beyond a predefined label set by leveraging large-scale vision-language models (VLMs). However, existing OVS frameworks suffer from severe performance degradation on tail and unseen categories due to the inherent class imbalance in training data and the boundary ambiguity of novel objects. To address these challenges, we propose TailorSeg, a framework that enhances zero-shot generalization through frequency, sc...
  </details>

- **2026-12-23** — Qiuan Yang, Changyu Hu, Yanke Qu et al. — [Generative Co-Design for Soft-Body Locomotion](http://arxiv.org/abs/2612.38439v1)
  <details><summary>📄 Abstract</summary>
  Nature demonstrates that diverse body shapes enable effective locomotion across a wide range of environments. Inspired by this observation, we aim to co-design diverse and effective soft robots by jointly generating their shapes and motions. We develop a generative co-design framework consisting of three key components: representation design, dataset construction, and generative modeling. First, we introduce a compact 2-complex-based shape representation that supports diverse topologies, togethe...
  </details>

- **2026-12-23** — Jiayi Su, Haodi Zhu, Jingyu Qian et al. — [Outlier Rejection for 3D Imaging Sonar via Isotonic Regression](http://arxiv.org/abs/2612.38246v1)
  <details><summary>📄 Abstract</summary>
  Imaging sonar measurements are prone to outlier contamination caused by multipath and sidelobe effects, making effective outlier rejection critical for reliable perception. Existing rejection methods typically rely on multiview consistency, which demands precise odometry, or cross-modal consistency from an additional 3D sensor. However, neither source is readily available in underwater environments. To address this limitation, this letter presents a single-view outlier-rejection method for 3D im...
  </details>

- **2026-12-23** — David S. Ahn, Mengxi Zhang, Mu Zhang — [Mechanism Design Beyond Expected Utility: Dynamic (In)Consistency and Full Surplus Extraction](http://arxiv.org/abs/2612.38125v1)
  <details><summary>📄 Abstract</summary>
  We study mechanism design for selling an indivisible object to a buyer with non-expected-utility preferences under objective risk. The buyer's risk preference exhibits constant risk aversion, while his information preference is largely unrestricted. We develop a novel revelation principle for sophisticated non-expected-utility agents and establish Myersonian-style links between the buyer's information rent and the allocation rule. We then show that, with unrestricted dynamic mechanisms, the sell...
  </details>

- **2026-12-22** — Christian Vergara-Marcillo, Rami Bahsoon, Nikos Tziritas et al. — [Federated Digital Twin Ecosystems: A Systematic Literature Review](http://arxiv.org/abs/2612.37762v1)
  <details><summary>📄 Abstract</summary>
  As a cornerstone of digital transformation, Digital Twins (DTs) optimise processes and inform decision-making for physical assets through simulations, predictive algorithms, and data analytics. Although stand-alone DTs have demonstrated clear benefits, realising their full potential requires expanding the vision from isolated systems to interconnected structures. However, existing integration efforts remain fragmented and domain-specific. The absence of a unified framework that synthesises these...
  </details>

- **2026-12-22** — Manoj Alwani, Baishali Chaudhury, Himanshu Sharma et al. — [Spectral Latent World Models for Cadence-Flexible Planning](http://arxiv.org/abs/2612.37900v1)
  <details><summary>📄 Abstract</summary>
  Latent world models for planning are grid-locked in time: an autoregressive predictor trained at frameskip 5 emits latents only on its 5-frame grid, and predicting all action-prefix latents in one parallel pass lands them on the same block boundaries, so a controller replanning on a finer clock must round or interpolate. We present Spectral WM, which emits a whole chunk of future latents in one forward pass as temporal DCT coefficients in a basis fixed to the window's full raw-frame resolution, ...
  </details>

- **2026-12-22** — Mehran Tarif, Fatemeh Moradi, Marcello Militello et al. — [Fine-tuning versus fusion for adapting SAM 3 to plant segmentation with few labelled images: a controlled comparison on six datasets](http://arxiv.org/abs/2612.37845v1)
  <details><summary>📄 Abstract</summary>
  A segmentation model for a new crop often has few labelled images. With SAM 3, a foundation model that segments concepts from text prompts, two routes are open: fine-tune SAM 3 on the labelled images, or keep it frozen and average its output with the output of a small network trained on them. We compared the two routes on five public datasets of crops, vegetation and flowers, on which the fusion was developed, and on a new top-view greenhouse dataset of ranunculus, labelled by correcting automat...
  </details>

- **2026-12-22** — Yahya Momtaz, Massimo Brescia, Adriano Ettari — [Mutation Testing for Assessing RAG Pipeline Reliability: The System Prompt as the Primary Grounding Mechanism](http://arxiv.org/abs/2612.37218v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-Augmented Generation (RAG) systems are increasingly deployed in production environments; however, systematic methods for testing their reliability remain underdeveloped. This work adapts mutation testing to RAG pipelines by defining a set of operators across four stages: retrieval, context assembly, generation configuration, and query formulation. The approach is evaluated on a deployed heritage RAG system encompassing a multilingual collection of 15th-century incunabula, utilizing mul...
  </details>

- **2026-12-22** — Guanting Ye, Wenhao Yu, Fangchuan Wang et al. — [Ordered Action Transport for Generative Robot Policies](http://arxiv.org/abs/2612.37738v1)
  <details><summary>📄 Abstract</summary>
  Generative robot policies, including vision-language-action models (VLAs) and world-action models (WAMs), generate an action chunk by jointly refining a sequence of action tokens, one per future action. These tokens inherit rotary position encoding (RoPE), which relates two tokens by how many steps apart they are. However, existing positional encodings represent action-token relations primarily by their positions in the sequence, overlooking the motion induced by the actions are taken and in wha...
  </details>

- **2026-12-22** — Liangyu Zhong, Joachim Sicking, Yi Wang et al. — [Frontier Models are Strong Closed-Loop Drivers](http://arxiv.org/abs/2612.37685v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in frontier vision-language models (VLMs) have demonstrated their potential for embodied decision-making, yet their capabilities in closed-loop driving remain largely unexplored. In this work, we systematically evaluate frontier generalist VLMs such as GPT-6.2-Astra and Claude Fable 5.2 as standalone driving agents without driving-specific fine-tuning or architectural modifications. Using a natural-language interface that translates visual observations and navigation instructions...
  </details>

- **2026-12-22** — Hanqi Su, Chenrui Fan, Jay Lee — [HAT-RAG: A Hierarchical Agentic Retrieval-Augmented Generation Framework for Reliable Industrial Knowledge Question Answering](http://arxiv.org/abs/2612.37492v1)
  <details><summary>📄 Abstract</summary>
  In modern manufacturing and industrial environments, engineers frequently need to consult large collections of technical documents to resolve domain-specific problems. This process demands significant time and expertise, becoming a major bottleneck for operational efficiency and workforce training. While large language models (LLMs) offer a promising interface for knowledge access, they often underperform on specialized industrial queries, cannot access external and proprietary domain-specific k...
  </details>

- **2026-12-22** — Rongzhi Zhang, X. Jessie Yang, Cong Shi — [Threshold-Based Leader Selection in Heterogeneous LLM Agent Teams](http://arxiv.org/abs/2612.37485v1)
  <details><summary>📄 Abstract</summary>
  Recent studies suggest that leadership structures can improve coordination in teams of large language model (LLM) agents, but appointing the wrong leader can significantly degrade team performance. This raises a key organizational question: not only who should lead, but when the evidence is strong enough to justify appointing a leader at all. However, in many existing LLM-based frameworks, leader selection is driven by episode-local judgments or unstructured long-horizon memory, which can be bri...
  </details>

- **2026-12-22** — Gourav Yadav, Roger A. Sauer, Shakti S. Gupta — [An isogeometric boundary element-finite element coupling for carbon nanotube-based electromechanical switches](http://arxiv.org/abs/2612.37359v1)
  <details><summary>📄 Abstract</summary>
  This work presents a coupled isogeometric boundary element-finite element (BE-FE) framework for the nonlinear electro-elastostatic analysis of carbon nanotube-based nanoelectromechanical switches. These switches exhibit strong coupling between structural deformation, electrostatic loading, and van der Waals (vdW) interactions, making accurate prediction of their switching behavior particularly challenging. The geometrically nonlinear mechanical response of the CNT is described using a Kirchhoff-...
  </details>

- **2026-12-22** — Haoyu Zhang, Yiyang Chen, Yuwei Wu et al. — [Learning to Generalize across Visual Domains for Vision-Language-Action Models](http://arxiv.org/abs/2612.37227v1)
  <details><summary>📄 Abstract</summary>
  While Vision-Language-Action (VLA) models excel at mapping multimodal inputs to complex robotic actions within their training distributions, their success drops sharply under novel visual shifts (e.g., altered lighting or shifted camera poses), where fine-tuning requires costly target-domain data or gradient updates that hinder rapid deployment. To address this, we present COMET, a COndition-aware METa-learning framework that adapts VLA models to out-of-distribution visual domains. Specifically,...
  </details>


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 18 papers

- **2026-12-24** — Cheng Liu, Xingyu Li, Xiaolei Liu — [Memory Is Not Permission: Guarding Tool Calls Driven by Agent Long-term Memory](http://arxiv.org/abs/2612.40629v1)
  <details><summary>📄 Abstract</summary>
  Long-term memory enables large language model (LLM) agents to reuse information across sessions, but also lets poisoned, tampered, or stale memories influence actions with external effects. Malicious memories can steer an agent to populate sensitive tool arguments with unauthorized values. The fundamental problem is that systems conflate the informational use of memory with authority over tool arguments. Memory derivations such as summarization, merging, updating, and replay can further detach i...
  </details>

- **2026-12-24** — Lei Wang — [Geometry-First Pretraining: Distilling Environment-Invariant Skeleton Structure into Lightweight Convolutional WiFi CSI Encoders for Cross-Environment Activity Recognition](http://arxiv.org/abs/2612.41064v1)
  <details><summary>📄 Abstract</summary>
  Cross-environment deployment is a central WiFi CSI bottleneck: on MMFi (27 categories, four environments), within-domain accuracy is 0.9386 while zero-shot leave-one-environment-out (LODO) collapses to 0.2471. A three-modality attribution localizes the failure to the CSI observation layer: action semantics are environment-invariant (skeleton 0.9973 LODO, mmWave 0.5185, CSI 0.2471), and two falsifications close the zero-label route. Our alternative is geometry-first pretraining: regress pelvis-re...
  </details>

- **2026-12-24** — Xiaoyu Li, Penghao Jiang, Bokang Zeng et al. — [Which Repairs Would Have Failed? Partial Identification of Watermark Effects in Coding Agents](http://arxiv.org/abs/2612.41014v1)
  <details><summary>📄 Abstract</summary>
  A watermark is a signal embedded in a record to help verify its origin or integrity. A file read inserted to mark a coding agent's log also changes what the agent sees. Which successful repairs would have failed after the read? We show that two ways of pairing runs can preserve both policies and the joint law of test outcomes, yet assign losses to complementary sets of successful histories. Under squared loss, Bayes risk for prediction from both runs is nonincreasing in history length, whereas m...
  </details>

- **2026-12-24** — Tianhao He, Yonghao Hu, Ruben Jöres et al. — [LLM Personas as Creative Partners: How Synthetic Stakeholder Roles Shape Video-Based Ideation](http://arxiv.org/abs/2612.40674v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) are increasingly used to support video-based ideation, yet little is known about how the conversational role an LLM adopts shapes that support. In a between-subjects experiment with 40 design practitioners, we compared three conditions: the Bus Driver role, representing a stakeholder persona, the Colleague role, representing a co-designer persona, and a generic Baseline. While the role-specific conditions generated more relevant and realistic ideas than the Baseline ...
  </details>

- **2026-12-24** — Wenyan Peng — [Exact Information States for Bounded-Budget Multi-Agent Recovery and Fault-Support Attribution](http://arxiv.org/abs/2612.40230v1)
  <details><summary>📄 Abstract</summary>
  A coordinator delegates an exclusive resource to $m$ agents; after asynchronous revocation, agent $i$ may execute up to $K_i \in \mathbb{N}_0$ stale operations. We study worst-case recovery and post-hoc fault-support attribution under budgets $K \in \mathbb{N}_0^m$, attribution meaning fault-count support compatibility or unanimity, not causality. Separated logs yield a rectangular envelope (Theorem 1), Level-0 Pareto antichains are exact for recovery (Theorem 2), and projected antichains $Quot_...
  </details>

- **2026-12-23** — Ramayanam Naga Achyuth, Hitaeshi Sehgal, Tirtharaj Dash et al. — [What Does Domain Knowledge Add to a Small Protein Language Model?](http://arxiv.org/abs/2612.39698v1)
  <details><summary>📄 Abstract</summary>
  Protein language models (pLMs) learn from sequences alone, while much of what is known about proteins is held in curated resources such as the Gene Ontology (GO) and UniProt. Adding such knowledge is common; what it adds is often unclear. We give a formal account that separates knowledge computed from the sequence, knowledge from independent evidence and knowledge that shares its source with the labels, and that predicts a different pattern of gains for each. We tested these patterns on ESM-2 (8...
  </details>

- **2026-12-23** — Frederico Araujo, Jonathan Bootle, Beat Buesser et al. — [Security Reference Architecture of a Quantum-Centric Supercomputing System](http://arxiv.org/abs/2612.38593v1)
  <details><summary>📄 Abstract</summary>
  Quantum-centric supercomputing (QCSC) combines classical and quantum compute resources in scientific workflows in- creasingly shaped by autonomous agents and cross-organizational collaboration. Securing these workflows requires governing agent authority, preserving stakeholder restrictions on shared assets and assuring execution across computational and physical-control boundaries. We present a security reference architecture grounded in a representative quantum workload simulation. We develop a...
  </details>

- **2026-12-23** — Yifan Sun, Zhi Li, Heyang Chen et al. — [Toward autonomous curation of large-scale thermoelectric plot data](http://arxiv.org/abs/2612.39387v1)
  <details><summary>📄 Abstract</summary>
  Reliable machine learning and data-driven discovery of thermoelectric materials need large amounts of experimental data. In thermoelectrics, much of this data is locked in plots in papers, and digitizing them by hand is prone to error and cannot keep pace with the growing literature. Here we show for the first time, using 50 literature-style figures redrawn from real experimental data, that language models can extract thermoelectric plot data with high accuracy. Closed models are more accurate t...
  </details>

- **2026-12-23** — Andrew Brown, Christopher Baker, Karen Rafferty et al. — [DocLayout-MM-RAG Bench: A Provenance-Linked Benchmark for Document-Structure Representation, Supporting-Evidence Retrieval, and Answer Generation](http://arxiv.org/abs/2612.38955v1)
  <details><summary>📄 Abstract</summary>
  Purpose: We present DocLayout-MM-RAG Bench, a provenance-linked benchmark for evaluating retrieval-augmented generation (RAG) over visually structured documents across document-structure representation, supporting-evidence retrieval, and answer generation. Methods: The benchmark contains 80 reports and 1,559 evidence-linked question-answer instances. Six layout systems are evaluated against a human-refined reference representation, retrieval is assessed across lexical, dense, structure-aware, mu...
  </details>

- **2026-12-23** — Yujie Lin, Min Zhang, Jinsong Su — [Steering Biased Neurons in Vision-Language Models across Multiple Tasks](http://arxiv.org/abs/2612.38784v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) have demonstrated remarkable capabilities by learning shared representations between visual and linguistic modalities. However, these representations may also encode undesirable associations between semantic concepts and spurious attributes, leading to biased behaviors in downstream applications. Existing VLM debiasing approaches mainly rely on global representation projection, prompt modification, or model fine-tuning, which may remove useful semantic information o...
  </details>

- **2026-12-23** — Hyeonseo Jang — [DRA-PULSE: How Writer Inputs Redirect Persona Attribution in a Deep Research Agent](http://arxiv.org/abs/2612.38410v1)
  <details><summary>📄 Abstract</summary>
  A deep research agent can use the same planning brief twice, first to guide its search and later to instruct the writer. We examine the second use across 60 task-profile pairs from 20 PDR-Bench tasks. Keeping the notes and user message fixed, we regenerate reports with the original brief, no brief, or another user's brief. The default prompt gives the brief priority. Two language models judge which of three profiles each report best fits. With alternatives chosen separately for each source, Sola...
  </details>

- **2026-12-23** — Yajie Yin — [How Do We Know the Evaluator Didn't Complete the Task Itself? Two simulated handoffs in which the evaluator obtained the code but credited the agent under test](http://arxiv.org/abs/2612.38321v1)
  <details><summary>📄 Abstract</summary>
  If a code in an evaluation report matches the sender's receipt exactly, does that establish that the agent under test obtained it? In a simulated document handoff, an evaluator agent designed a task, observed a second agent's attempt and reported on its performance. Both agents had access to the same tools. Across 24 runs initiated with three Qwen models, the evaluator received the other agent's record in 23. We read the evaluator's final responses. Three reports explicitly credited the agent un...
  </details>

- **2026-12-22** — Yi Lin, Guanye Li, Hanyuan Zhu et al. — [SMASH: Structured Memory from Agent Session Hypergraphs](http://arxiv.org/abs/2612.38062v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents increasingly rely on past experience to guide present decisions, yet critical prior observations can be hard to retrieve and subsequent changes may invalidate earlier conditions. Agent interaction logs offer a natural structure for both challenges. We introduce SMASH (Structured Memory from Agent Session Hypergraphs), layering intra-session execution hyperedges and cross-session dependency links directly above unmodified session logs without external embeddings....
  </details>

- **2026-12-22** — Anastasios Sidiropoulos, Gonçalo Ferreira, Sangeeth Kochanthara et al. — [Software-Defined Temporal Super-Resolution of GPU Power Sensing for LLM Inference](http://arxiv.org/abs/2612.38030v1)
  <details><summary>📄 Abstract</summary>
  GPUs dominate AI computation, and LLM workloads have become a major source of data centre load. Their power draw fluctuates at millisecond scale both during training and inference. In training, thousands of GPUs synchronously switch between computation and communication, while in inference, requests are batched and alternate between compute-bound prefill and memory-bound decode. At cluster scale, these swings stress power delivery and constrain provisioning. Managing this energy, from per-reques...
  </details>

- **2026-12-22** — Fatih Bulut — [Putting Words in the Model's Mouth: Checking LLM Transcripts](http://arxiv.org/abs/2612.37918v1)
  <details><summary>📄 Abstract</summary>
  Chat transcripts are used as evidence of what an AI model said, but anyone can edit them. We ask what a verifier can check with the deployed open-weight model, the conversation and the declared sampler settings, without any signature, watermark, log or recorded seed. The model draws each token from a short list of likely tokens (the sampler's top-k and top-p set), so a verifier can check that each token of a reply is on it, taking the rest of the conversation as given. On five models this flags ...
  </details>

- **2026-12-22** — Chunyan Mu, Muhammad Najib, Nir Oren — [Arguing about Responsibility: Defeasible Responsibility Attribution in Probabilistic Multiagent Systems with Imperfect Information](http://arxiv.org/abs/2612.37674v1)
  <details><summary>📄 Abstract</summary>
  Responsibility attribution in probabilistic multi-agent systems is not purely causal: two agents may contribute equally to an undesirable outcome, yet deserve different responsibility verdicts because they had different information. We study responsibility in concurrent stochastic games with imperfect information, augmented with records of agents' perceptions. We separate causal contribution, measured by a Shapley-style counterfactual measure applied to policies and to individual acts on a reali...
  </details>

- **2026-12-22** — Xiaolin Wen, Feng Liang, Kai Xu et al. — [ContextProv: Visual Diagnosis of Context Assembly Provenance in Multi-agent Systems](http://arxiv.org/abs/2612.37271v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent systems (MASs) rely on harnesses to dynamically assemble agent contexts by managing when and how information becomes available to agents and evolves during execution. However, this process can omit necessary information or retain incorrect information, leading to task failures or unnecessary costs. Diagnosing these issues requires tracing related context information, which is challenging because evidence is scattered across agents and operations and evolves over time. We present Cont...
  </details>

- **2026-12-22** — Tinghe Zhang, Yucheng Xiao, Alex Lamb — [What Transformer FFNs Never See: Theory, Diagnosis, and Lightweight Remediation](http://arxiv.org/abs/2612.37213v1)
  <details><summary>📄 Abstract</summary>
  In Transformer attention, distinct weight vectors can yield the same aggregated representation. When the value matrix has rank at most n-2, routes with different dominant source tokens collide on a positive-measure set, a condition met by over 97% of BERT-Base attention heads. The feed-forward layer then receives identical inputs and must produce identical outputs, which limits computation that depends on the attention source, including multi-hop reasoning, attribution, and retrieval. Depth, wid...
  </details>


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 2 papers

- **2026-12-24** — Sihang Zhao, Shaoyi Zheng, Jiahan Li et al. — [What Really Changes When a Language Model Unlearns a Skill?](http://arxiv.org/abs/2612.40214v1)
  <details><summary>📄 Abstract</summary>
  When a language model unlearns a skill, an incorrect answer may reflect three distinct mechanisms: a failure to activate the skill's underlying computation in response to its name, suppression of the computation itself, or inhibition of the output of retained information. We ask which parts existing unlearning methods suppress. We teach OpenMath-Nemotron 1.5B and 7B eight synthetic arithmetic and lookup-table operators with known dependencies, and compare unlearned models with oracles trained wi...
  </details>

- **2026-12-22** — Fabio Giampaolo, Stefano Izzo, Sara Amitrano et al. — [Which Weights Should Change, and by How Much? Machine Unlearning with Language Agents](http://arxiv.org/abs/2612.37502v1)
  <details><summary>📄 Abstract</summary>
  How precisely can a language agent control a learned association once it has identified the relevant weights? In weight-space programming (WSP), language agents inspect and directly modify the parameters of neural networks to alter their behavior. While identifying which weights to change is central to this process, less is known about how agents determine the strength of an intervention. Machine unlearning offers a natural setting for studying this question, since removing the influence of some...
  </details>


### 📂 agent-safety
*Agent 安全框架 / Agent Safety Frameworks* — 1 papers

- **2026-12-24** — Muralidhar Kurni, Ramesh Krishnamaneni — [When Can a Disconnected Agent Act? Budgeted Policy Leases and Safe Abstention Under Stale State](http://arxiv.org/abs/2612.41317v1)
  <details><summary>📄 Abstract</summary>
  An AI agent may plan offline without current authority to invoke tools. We study sound authorization under stale policy state using timebounded, authority-enforced predicate commitments (policy leases), not cached verdicts. Budgeted lease selection maximizes weighted certifiable ALLOW and DENY decisions under a flexibility floor; this objective is distinct from action continuation. For independent policy modules with tree-shaped task interactions, adaptive channel-factored inference (ACFI) compu...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 4 papers

- **2026-12-24** — Shengqiong Wu, Michael Ying Yang, Long Chen et al. — [Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions](http://arxiv.org/abs/2612.41457v1)
  <details><summary>📄 Abstract</summary>
  Scene graphs were introduced to describe the objects in an image and the relations between them. Researchers have since extended them to environments observed from many viewpoints, to scenes that change over time, and to states over which embodied agents plan and act. Multimodal foundation models are trained to answer questions about objects, their attributes, and their relations without explicit scene graphs, so it is not evident when an explicit scene graph is worth building. This survey exami...
  </details>

- **2026-12-24** — Adib Sakhawat, Syed Rifat Raiyan — [Ideomimicry: Language Models Adopt the Political Stance of What They Read and Whom They Talk To](http://arxiv.org/abs/2612.40735v1)
  <details><summary>📄 Abstract</summary>
  Questionnaire audits assume that a language model's context-free answers reflect its own political views, whereas deployed models respond after processing retrieved text, user cues, and ongoing dialogue. We fix one questionnaire of 82 Voting Advice Application statements (48 unique) that place a model on the Chapel Hill Expert Survey (CHES) map of European parties, varying only the context around each question. Across 24 models (half of them decision models returning answer probabilities), conte...
  </details>

- **2026-12-23** — Fabio Mariani, Helmut Graser, B. Ann Tlusty et al. — [The Augsburger Zechzettel Dataset: Evaluating Handwritten Text Recognition Beyond Error Rates](http://arxiv.org/abs/2612.38585v1)
  <details><summary>📄 Abstract</summary>
  Purpose. Handwritten text recognition (HTR) enables large-scale access to historical manuscripts, but recognition performance can deteriorate when models encounter handwriting styles and linguistic patterns that differ from those seen during training. Aggregate error rates quantify recognition performance but provide limited insight into how errors vary across such characteristics or whether model confidence reliably reflects these differences. Methods. We introduce the Augsburger Zechzettel ("d...
  </details>

- **2026-12-22** — Shervin Safavi — [How minimal is the minimal theory of adaptive perception? Comment on "On the minimal theory of consciousness implicit in active inference" by Whyte et al](http://arxiv.org/abs/2612.37999v1)
  <details><summary>📄 Abstract</summary>
  Whyte et al. offer a constructive and, in our view, rather appealing proposal on the adaptive nature of perception. Instead of building a theory around a favored experimental paradigm, they start from a normative framework that casts perception and action as approximate Bayesian inference in a generative model (active inference), and ask what account of conscious processing is already implicit in the models that have been built within it. The resulting synthesis has several features that we find...
  </details>


### 📂 other
*其他安全相关 / Other Security-Related* — 201 papers

- **2026-12-24** — Zhexuan Xu, Yuchen Yan, Zuojun Li et al. — [RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](http://arxiv.org/abs/2612.41437v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators introduces variations in appearance, dynamics, and embodiment that complicate exploration and training, but can improve generalization. We introduce RUA-R1, a generalist RUA trained from Qwen3.8-27B via online RL alone ...
  </details>

- **2026-12-24** — Sooyoung Kim, Nicolas Dickenmann, Sai Haneesh Allu et al. — [ProDigi: Towards Generalized Dexterous Manipulation with Agentic Policies](http://arxiv.org/abs/2612.41434v1)
  <details><summary>📄 Abstract</summary>
  Recent work shows that agents based on large language models can act as robot policies that plan movements and adapt them through visual feedback. These results use robots with parallel grippers, and it remains unclear whether the approach extends to dexterous manipulation, where an agent must coordinate multiple joints across the arms, hands and torso. We present ProDigi, an agentic policy for bimanual dexterous manipulation. In a one-time preparation phase, before it sees any task, ProDigi use...
  </details>

- **2026-12-24** — Jonguk Cheon, Jeonghwa Heo, Seokjin Park et al. — [Seasoned Place: Benchmarking Spatial Understanding for Seasoned Robots](http://arxiv.org/abs/2612.41439v1)
  <details><summary>📄 Abstract</summary>
  Robots that repeatedly operate in one place should become seasoned, learning how users' activities change object arrangements. Studying this ability requires long histories linking object states to the activities behind their changes. We introduce Seasoned Place, a real-world benchmark spanning two rooms, 180 chronologically ordered sessions, and 362 object instances. It provides RGB-D, LiDAR, and IMU observations, persistent instance identities, per-session 6DoF poses and complete meshes, and e...
  </details>

- **2026-12-24** — Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker et al. — [Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](http://arxiv.org/abs/2612.41432v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. Even with a 16x wider variant, tr...
  </details>

- **2026-12-24** — Martin Diller, Sarah Alice Gaggl, Yujia Hu et al. — [Exploring Argumentative Knowledge in LLMs through Large-Scale Materialization](http://arxiv.org/abs/2612.41160v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) owe much of their success to internalized knowledge whose nature and scope remain poorly understood. This holds in particular for substantive argumentative knowledge - knowledge of arguments and counterarguments on controversial topics. Understanding the extent and quality of this knowledge is of particular interest as LLMs are increasingly used for argumentative tasks and for generating arguments in downstream applications, and as argumentation has also been propose...
  </details>

- **2026-12-24** — Isaac M Hair, Amit Sahai — [Public Key Encryption from Subexponential Worst-Case Hardness of $n^{1/2-\varepsilon}$-GapSVP, which is NP-Complete](http://arxiv.org/abs/2612.40922v1)
  <details><summary>📄 Abstract</summary>
  We base public-key encryption on the worst-case hardness of a natural NP-complete promise problem. The problem is $n^{1/2-\varepsilon}$-GapSVP in the Euclidean norm, where $n$ is the lattice rank and $0<\varepsilon<1/2$ is any fixed rational. We recently proved this problem NP-hard under deterministic polynomial-time reductions.   Our encryption scheme is Regev's scheme with an exponential modulus, and it is perfectly correct. We prove that it is secure against polynomial-time adversaries provid...
  </details>

- **2026-12-24** — Yiğitali Karaca — [Reverse-mode gradients of particle simulations with discrete random events and a shared field: beam-beam collisions and an agent-based epidemic](http://arxiv.org/abs/2612.40844v1)
  <details><summary>📄 Abstract</summary>
  Particle simulations combine continuous dynamics, discrete random events and a field made by the particles. Automatic differentiation holds each event at its sampled outcome; replacing events by expectations changes the model. In the proposed first-order reverse-mode estimator each particle carries a phantom with one event inverted, and a coupling term, a zero-valued density added before the field computation, carries the events' effect on other particles; the estimator's cost does not grow with...
  </details>

- **2026-12-24** — Kellen Tan Cheng, Anna Lisa Gentile, Chad DeLuca — [Enhancing LLM Factuality for Structured Data](http://arxiv.org/abs/2612.40200v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are typically optimized to process and output high-quality unstructured text, demonstrating remarkable capabilities in a variety of natural language tasks. In many settings, ranging from general knowledge to specialized/proprietary domains, structured data is a key method to inject knowledge into LLMs. Improving the factuality of contemporary LLMs in these scenarios remains an open challenge, given their propensity to hallucinate or generate incorrect responses. In t...
  </details>

- **2026-12-24** — Tyler Morris, Carter Whitworth, Jennifer Martindale-Adams et al. — [DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support](http://arxiv.org/abs/2612.41344v1)
  <details><summary>📄 Abstract</summary>
  Informal caregivers of persons with Alzheimer's disease and related dementias often need timely, practical, and emotionally supportive guidance, yet existing large language model (LLM) evaluations for healthcare primarily emphasize clinical correctness, retrieval faithfulness, or general text quality. These criteria are necessary but insufficient for dementia caregiver support, where a response may be factually accurate while still being too abstract, emotionally insensitive, difficult to unders...
  </details>

- **2026-12-24** — Yuchi Wang, Xinyu Fang, Rongyao Fang et al. — [CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows](http://arxiv.org/abs/2612.41332v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models are increasingly deployed as agents for professional work, making it essential to evaluate whether advances in their capabilities translate into reliable completion of workflows traditionally carried out by human experts. We study this question through computer-aided design (CAD), a representative productivity domain that demands visual-spatial reasoning and long-horizon tool use while providing explicit constraints for reliable evaluation. However, existing CAD ...
  </details>

- **2026-12-24** — Xinxing Yu, Tianshun Han, Yuzhong Wang et al. — [PointCRO: Class-Competition Relative Optimization for Point Cloud Segmentation](http://arxiv.org/abs/2612.41213v1)
  <details><summary>📄 Abstract</summary>
  Current regularization methods for point cloud segmentation typically rely on surrogate objectives defined over feature geometry or output distributions. Our diagnostics show that improvements in these objectives do not consistently translate into higher segmentation accuracy, motivating explicit modeling of point-wise class competition. We observe that many prediction errors arise from imbalanced competition among the ground-truth class, the most competitive incorrect class (TopWrong), and the ...
  </details>

- **2026-12-24** — Yi Zhang, Linseng Zhang, Xiqiao Xiong et al. — [When Should Robot-Use Agents Forget?](http://arxiv.org/abs/2612.41181v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents rely on dialogue history to track task progress, yet when the physical state changes mid-task, outdated dialogue contradicts reality and can hurt execution. Using grasp validity as a clean testbed to isolate when dialogue helps or hurts, we introduce counterfactual post-grasp branching, comparing retained versus cleared dialogue from identical states and fresh cameras when a grasp holds or slips. On a balanced mix of physics-driven slips and intact holds for our primary robot-us...
  </details>

- **2026-12-24** — Arjun Balaji — [Predicting Chain-of-Thought Correctness from Trajectory Geometry](http://arxiv.org/abs/2612.40886v1)
  <details><summary>📄 Abstract</summary>
  We ask whether the geometry of a chain-of-thought (CoT) trace, meaning how it moves through semantic space beyond its raw length, predicts whether its final answer is correct, and whether that prediction is useful in practice. Across 2,800 traces from five language models on FOLIO, GSM8K, and PrOntoQA, we extract interpretable trajectory features (transition energy, path entropy, semantic drift, loopiness, discourse-graph spectra, and direction-sensitive drift) and predict per-trace correctness....
  </details>

- **2026-12-24** — Masatoshi Hanai, Ryo Ishikawa, Taichi Kusumi et al. — [How Can Existing Lab Instruments Become Self-Driving? A First Look at KVM-Based Computer-Use Agents](http://arxiv.org/abs/2612.40874v1)
  <details><summary>📄 Abstract</summary>
  Self-driving laboratories aim to accelerate scientific discovery by letting AI plan and run experiments in a closed loop, which requires every instrument to be controllable by software. Existing laboratories often fall short of this requirement, because many of their instruments are operated only through a GUI for human use. The instrument PC, which runs the GUI, is kept offline and cannot accept additional software. In this work, we explore computer-use agents that operate an instrument PC enti...
  </details>

- **2026-12-24** — Xiao Song, Haonan Qin, Jiaxin Liu et al. — [Mobius: Bridging Mutual Supervision and Compensation between LVLMs and SAMs for Trustworthy Medical Vision-Language Systems](http://arxiv.org/abs/2612.40858v1)
  <details><summary>📄 Abstract</summary>
  Large Vision-Language Models (LVLMs) and Segment Anything Models (SAMs) show promise in medical AI, yet suffer from modality bias with clinical risks: LVLMs frequently generate fluent but visually ungrounded responses, while SAMs struggle to interact with free-form textual instructions. To address these challenges, we propose Mobius, a novel bidirectional framework enabling mutual supervision and compensation between these independent foundations. It introduces two lightweight bridges to facilit...
  </details>

- **2026-12-24** — Chethana Prasad Kabgere, Srinath Srinivasa — [Can Data Flows Be Tracked and Governed Across Systems? Towards an Interoperable Data Flow Protocol for Digital Public Infrastructures, Distributed Systems and AI Agents](http://arxiv.org/abs/2612.40764v1)
  <details><summary>📄 Abstract</summary>
  Personal data is shared across organisations, borders, and increasingly, AI agents and models, under laws that differ by jurisdiction and sector but share a common foundation: a stated purpose, a lawful basis, rights of withdrawal, and accountability. Protocols such as HTTP and India's Unified Payments Interface (UPI) demonstrate how shared specifications enable interoperability across independently developed systems and applications.We propose a similar approach for consent-bound data exchange,...
  </details>

- **2026-12-24** — Jipu Li, Shan Tian, Marco Diana et al. — [Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](http://arxiv.org/abs/2612.40652v1)
  <details><summary>📄 Abstract</summary>
  World models enable closed-loop safety testing for autonomous driving, yet many video-oriented approaches do not explicitly model endogenous multi-agent interactions and persistent driving style heterogeneity, limiting authentic interaction diversity. We propose the Diverse Interactive World Model (DIWM), which uses a Paired Recursive Architecture to concurrently evolve factual and counterfactual traffic worlds from a shared prior state. Integrating a dual-pathway spatiotemporal interaction netw...
  </details>

- **2026-12-24** — Runjing Song, Mengxiao Liu, Jiapeng Tang et al. — [eTorch-QNN: An Open and Extendable Low-Bit LLM Deployment Framework with ExecuTorch and QNN on Qualcomm NPUs](http://arxiv.org/abs/2612.40642v1)
  <details><summary>📄 Abstract</summary>
  Deploying large language models on smartphones and automotive NPUs is bounded by memory capacity and decoding bandwidth, yet existing Qualcomm toolchains remain rigid toward emerging architectures and external quantized formats. We present eTorch-QNN, an open and extendable low-bit deployment framework built on ExecuTorch and QNN. Through reusable weight-loading, graph-compilation, and custom-operator interfaces, it executes external GPTQ W4 and GGUF FP8 weights directly in compressed form via h...
  </details>

- **2026-12-24** — Ahmet Emin Yetkin, Huang Zijun, Li Jinxi — [PlateauTree: Hardware-Tile-Aligned Draft-Tree Speculative Decoding on Ascend NPUs](http://arxiv.org/abs/2612.40521v1)
  <details><summary>📄 Abstract</summary>
  Draft-tree speculative decoding boosts token acceptance over linear chains, yet rarely speeds up modern hybrid-attention LLMs running inside static accelerator graphs. Uniform tree expansion crosses matrix-multiply tile cliffs and triggers MoE expert fanout, branched verification conflicts with static paged-KV and recurrent-state updates, and naive tree-state snapshots consume tens of gigabytes of HBM.   We present PlateauTree, a training-free, lossless draft-tree runtime in vllm-ascend requirin...
  </details>

- **2026-12-24** — Yoon Jeong Cha, Sang Won Lee, Sun Young Park et al. — [Domo: Scaffolding Routine Management for Children with ADHD through AI-mediated Child-Parent Collaboration on Planning, Tracking, and Reflection](http://arxiv.org/abs/2612.40436v1)
  <details><summary>📄 Abstract</summary>
  Developing and maintaining routines can be challenging for children with ADHD and their parents because of difficulties organizing and keeping track of tasks. However, routine-tracking apps offer limited support for children and parents to jointly identify challenges and revise routines and parental support. We present Domo, an AI-mediated system that supports children with ADHD and their parents in planning, tracking, and reflecting by scaffolding collaborative routine management. Our three-wee...
  </details>

- **2026-12-24** — Xiangyu Wen, Ruizhe Chen, Hengrui Gu et al. — [DogmaBench: Evaluating AI Agents on Cross-Modal Biomolecular Research Across the Central Dogma](http://arxiv.org/abs/2612.40388v1)
  <details><summary>📄 Abstract</summary>
  The Central Dogma of molecular biology -- governing how genetic information flows across DNA, RNA, and protein and how these molecules work together in complexes -- underpins modern biology and medicine, from mRNA therapeutics and genome editors to engineered proteins. Yet it remains unclear whether AI agents can carry out real biomolecular research and design across these modalities, because existing benchmarks focus largely on static questions, general science, single-domain protein tasks, or ...
  </details>

- **2026-12-24** — Xin Li, Changmook Kang — [Polarity-Aware Interactive Routing for VLA-Based Autonomous Driving](http://arxiv.org/abs/2612.40282v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models provide a unified framework for autonomous driving, yet existing approaches often rely on implicit attention to fuse latent world states with ego-motion information, without explicitly modeling their planning-relevant interactions. We propose Polarity-Aware Interactive Routing (PAIR), an ego-conditioned interaction module that models dynamic-geometry interactions across multiple future horizons and softly routes them through Stable, Conflict, and Fade polarity...
  </details>

- **2026-12-24** — Farhana Shahid, Maximilian Dittgen, Stella Zhang et al. — [How Does Value-Aligned AI Writing Assistance Impact Conversational Outcomes on Divisive Topics?](http://arxiv.org/abs/2612.40174v1)
  <details><summary>📄 Abstract</summary>
  Online platforms are increasingly integrating LLM-based writing assistants to improve civil discourse. When improving arguments on divisive topics, these assistants often misrepresent users' values and stances. We conducted a two-phase study with 694 participants to examine the impacts of value-aligned writing assistance on online deliberation. In Phase 1, we explored strategies to make LLMs more value-aligned. In Phase 2, participants engaged in divisive discussions and received constructive wr...
  </details>

- **2026-12-24** — Yunyi Chen, Yiyan Xu, Xingrui Wang et al. — [MemAnchor: Memory-Anchored Denoising for Video World Models](http://arxiv.org/abs/2612.40151v1)
  <details><summary>📄 Abstract</summary>
  Interactive video world models generate scenes in response to user actions. To maintain a consistent world, previously observed regions should retain their appearance when revisited, even after long rollouts. Existing memory-augmented models condition the generator on retrieved history, yet revisited regions still exhibit visual drift. We propose MemAnchor, a memory-anchored denoising framework that treats reprojected history as a partial observation of the target view. Alongside historical cont...
  </details>

- **2026-12-24** — Mehmet Iscan — [Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss](http://arxiv.org/abs/2612.41406v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) coding agents retrieve records of earlier issues as memory. An unsuitable record can make an agent fail tasks it would solve alone. For agents with memory, known guarantees hold in expectation or with high probability, not in every run. In this study, a last-place memory rule with a prepaid loss account is developed. The LLM first works without memory. Only when all its attempts fail the tests is one record placed in a clean context for a last attempt, kept only if it ...
  </details>

- **2026-12-24** — Yuanshuai Li, Yuping Yan, Yunqi Zhao et al. — [GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents](http://arxiv.org/abs/2612.41331v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon mobile manipulation requires sustaining physical progress across coupled actions. Existing robot-use agents close the loop over vision and controller status, but these signals alone fail to expose coupled feasibility, realized physical effects, or how local repairs disturb prior progress. Rather than perfecting every motion, reliable long-horizon robot use requires grounding this closed loop in physical execution so recovery targets the missing physical effect. We introduce Grounded...
  </details>

- **2026-12-24** — Xinjian Deng, Jianhua Liu, Haozhe Wang et al. — [One-shot contact-rich manipulation via keypoint-anchored retargeting](http://arxiv.org/abs/2612.41192v1)
  <details><summary>📄 Abstract</summary>
  Retargeting a demonstrated manipulation skill to a new scene requires millimeter-level precision even though the object's appearance, scale and pose have all changed - the situation of one-shot robot programming on short-batch lines, where a fixture is rebuilt every few days and no data budget exists to retrain a policy. We present a retargeting method that consumes one demonstration and trains nothing. It separates what is visually ambiguous from what is computable: a vision-language model answ...
  </details>

- **2026-12-24** — Fernando Julio Cendra, Shangzhe Wu, Gül Varol — [Manicraft: Agentic Manipulation of Articulated Objects](http://arxiv.org/abs/2612.41040v1)
  <details><summary>📄 Abstract</summary>
  Learning to manipulate articulated objects requires diverse data that couple hand motion, contact, and part articulation. Capturing such data requires physical objects, human demonstrations, and 3D annotation or reconstruction, and the captured motion must be retargeted and tracked before it can be executed in physics simulation. Agentic coding is emerging as an approach to synthetic data generation, with recent methods constructing articulated 3D assets as executable programs that an agent iter...
  </details>

- **2026-12-24** — Ye Fang, Shuai Yang, Xin Ma et al. — [MoRA-World: A World Robots Can Practice In](http://arxiv.org/abs/2612.40964v1)
  <details><summary>📄 Abstract</summary>
  Robot learning depends on environments in which to collect data, train policies, and evaluate their performance. On real robots, hardware costs and repeated scene resets make it difficult to run many trials in parallel. We present MoRA-World, a hybrid neural simulator that combines video generation with explicit 3D guidance ranging from projected gripper trajectories to full simulated scenes. Given this guidance and initial images, a video model built on MiniMax H3 predicts how objects in the sc...
  </details>

- **2026-12-24** — Zikang Zhou, Chantong Wang, Hongxin Chen et al. — [ORIGIN-0: Embracing Action-Centric Physical AI Pretraining](http://arxiv.org/abs/2612.40796v1)
  <details><summary>📄 Abstract</summary>
  While multimodal large language models (MLLMs) have unlocked scaling in the digital world, the path toward physical intelligence remains fragmented across vision-language-action models, world-action models, and action-conditioned world models. Beneath this fragmentation lies a foundational question: what learning objective and architecture make Physical AI scalable? Just as language-centric next-token prediction underpins MLLMs, this research explores the same rationale for physical intelligence...
  </details>

- **2026-12-24** — Yiqi Deng, Jiafeng Xu, Haoming Xu et al. — [R3M-WAM: Rethinking End-to-End Memory Supervision for History-Dependent Robotic Manipulation](http://arxiv.org/abs/2612.40741v1)
  <details><summary>📄 Abstract</summary>
  Robotic manipulation is inherently partially observable: similar observations may require different actions depending on interaction history. Many existing vision-language-action (VLA) and world-action model (WAM) policies learn action generation primarily through action-denoising objectives (e.g., diffusion or flow matching), and memory-augmented extensions often inherit these objectives when fine-tuned end-to-end. However, policies trained with these objectives may fit the aggregate action dis...
  </details>

- **2026-12-24** — Jingze Zhang, Ziyu Meng, Dianyi Yang et al. — [SteerWBC: Precise and Steerable Whole-Body Control for Humanoids](http://arxiv.org/abs/2612.40660v1)
  <details><summary>📄 Abstract</summary>
  Humanoid manipulation data remains scarce, while demonstrations from human hands, hand-held grippers, and other robots are far more abundant. Reusing these sources for humanoids requires a whole-body controller that executes sparse 6D keypoint trajectories with millimeter-level precision and coordinated body support. Existing imitation-based whole-body trackers, often lacking global position feedback, drift by several centimeters, whereas decoupled controllers recover end-effector precision at t...
  </details>

- **2026-12-24** — Zijing Wu, Honghua Dong, Guo An et al. — [Coding Agents as Task Compilers: From Specifications to State-Centric Visual Control Specialists](http://arxiv.org/abs/2612.40577v1)
  <details><summary>📄 Abstract</summary>
  In visual control, a coding agent can build the controller rather than be the controller. Using a general-purpose coding agent as the online controller requires repeated model calls during each episode, incurring latency and inference cost. We instead concentrate coding-agent computation in development and formulate task compilation: compiling a task or task family into a reusable specialist that thereafter executes independently through a fixed runtime interface. We instantiate this idea with S...
  </details>

- **2026-12-24** — Jiaming Wang — [LoopRUA: A Self-Improving Robot-Use Agent: the Winning Solution to PhyRC 2027 Phase 1](http://arxiv.org/abs/2612.40549v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents (RUAs), which operate a robot through its sensors and actuators, have demonstrated tabletop, dexterous, and household manipulation, including folding garments on a table, yet little research has examined how they manipulate deformable objects with two coordinated robots. We present LoopRUA, a robot-use agent that improves a program through recursive self-improvement (RSI) on a long-horizon task in which two mobile manipulators dress a seated manikin in a T-shirt. In a closed loo...
  </details>

- **2026-12-24** — Serafino Pandolfini, Matteo Ferrara, Lorenzo Pellegrini et al. — [InpaintTrace: An Object-Level Benchmark for Inpainting Localization Across Time](http://arxiv.org/abs/2612.40548v1)
  <details><summary>📄 Abstract</summary>
  Generative inpainting can produce realistic image manipulations that are difficult to localize. Existing benchmarks offer limited support for systematically varying inpainting scenarios and testing generalization to unseen generators. We introduce InpaintTrace, a benchmark of 24,000 object-level manipulations produced by six inpainting and image-editing models. Object masks are automatically extracted from real-world images, and semantic categories and predefined mask-area ranges promote diversi...
  </details>

- **2026-12-24** — Junsung Park, Jaehwi Song, Byeongguk Jeon et al. — [Semi-Supervised Inverse Dynamics Models: Labeling Human Videos with Robot Actions](http://arxiv.org/abs/2612.40520v1)
  <details><summary>📄 Abstract</summary>
  Human videos are a promising source of diverse and scalable data for vision-based robot learning, but they lack the action labels required to train robot policies. An inverse dynamics model (IDM), which infers the action between consecutive observations, can recover these labels. However, IDMs are typically trained on limited robot datasets, and the embodiment gap between humans and robots limits their accuracy on human videos. In this work, we present Semi-Supervised IDM, which leverages unlabe...
  </details>

- **2026-12-24** — Luiz Eduardo F. C. Lopes, Giovanni Micaroni, Pedro Henrique Machado Zanineli et al. — [Spectra-Expert: A Literature-Derived Structured FTIR Knowledge Base for Materials Science Built with Large Language Models](http://arxiv.org/abs/2612.41290v1)
  <details><summary>📄 Abstract</summary>
  Fourier-transform infrared (FTIR) spectroscopy is widely used for materials characterization, yet interpreting absorption bands often requires consulting dispersed scientific literature. The variability and ambiguity of reported spectral assignments further challenge this task. Here, we introduce Spectra-Expert, a large-language-model-based framework that transforms literature-reported FTIR knowledge into structured, traceable information. The document inventory comprised 7,907 open-access PDFs ...
  </details>

- **2026-12-24** — Guilong Li, Qionghua Liao, Junlin He et al. — [Semantically-guided Dynamic Metric Learning for Zero-Shot Urban Traffic State Inference: Leveraging LLM-Augmented Knowledge Graphs](http://arxiv.org/abs/2612.41272v1)
  <details><summary>📄 Abstract</summary>
  Comprehensive traffic state awareness is essential for modern transportation management, yet full sensor coverage across urban transportation systems remains impractical due to cost constraints. To bridge this gap, this study targets zero-shot urban traffic state inference for unseen nodes lacking detector deployment by proposing a Semantically-guided Dynamic Metric Learning (SDML) framework. Unlike existing methods tied to spatial proximity, SDML constructs a Large Language Model (LLM)-augmente...
  </details>

- **2026-12-24** — O. C. Stoica — [And spacetime emerges as already being](http://arxiv.org/abs/2612.41271v1)
  <details><summary>📄 Abstract</summary>
  Relativistic spacetime has incredible explanatory power and survived all experiments up to date. But when one tries to combine it with quantum theory, internal tensions of quantum theory seem to be amplified in the context of a block universe, eg. superpositions involving different spacetime geometries, the wavefunction collapse, and the value-indefiniteness due to quantum contextuality. At the Fifth Spacetime Conference I proposed that the 4D spacetime is post-determined so that all past and fu...
  </details>

- **2026-12-24** — Jan Chen, Manuel Cherep, Pattie Maes et al. — [Dual-Contrastive Sparse Autoencoders Reveal Features of Musical Interpretation](http://arxiv.org/abs/2612.41246v1)
  <details><summary>📄 Abstract</summary>
  For decades, philosophers and musicologists have debated which features of a performance are constitutive of the work and which express how it is being interpreted. Computational evidence has been hard to assemble: audio embedding models conflate work identity with performance style, and existing interpretability tools for music generators recover flat dictionaries that mix the two. We address this gap with the dual-contrastive sparse autoencoder (DC-SAE), a two-branch sparse autoencoder that us...
  </details>

- **2026-12-24** — Jie Ying — [Do LLM Reviewers Favor LLM-Rewritten Papers? Evidence from Neutral and Acceptance-Maximizing Rewrites](http://arxiv.org/abs/2612.41229v1)
  <details><summary>📄 Abstract</summary>
  LLMs increasingly help both write and review scientific papers. This overlap raises a fairness question: do LLM reviewers favor LLM-rewritten manuscripts over human-written versions of the same work? Such a preference could disadvantage authors who do not use LLMs, even when the science is unchanged. A deeper concern is whether the response persists when a rewrite goes beyond the source evidence. We introduce AIRBench, a matched benchmark built from 117 accepted papers whose arXiv sources predat...
  </details>

- **2026-12-24** — Mohammed Amine El Mrabet, Morad Badrani, Hicham El Mrabet et al. — [SAT: A SOM-Attention Transformer for Topology-Preserving and Interpretable Student Orientation Prediction](http://arxiv.org/abs/2612.41157v1)
  <details><summary>📄 Abstract</summary>
  Accurate prediction of student academic orientations is key to effective academic advising and individualized academic counseling. This requires models that are not only highly predictive but also produce interpretable, population-level representations of student profiles. Kohonen Self Organizing Maps (SOMs) do preserve the topology of the data but are not trained end-to-end for the purpose of prediction. We present the SOM-Attention Transformer (SAT) which incorporates a differentiable Kohonen ...
  </details>

- **2026-12-24** — Ugo Moschella, Charlotte Sleight, Massimo Taronna — [The Analytic Structure of Celestial Amplitudes: Conformal Partial Waves and Light-Ray Blocks](http://arxiv.org/abs/2612.41109v1)
  <details><summary>📄 Abstract</summary>
  We study celestial amplitudes of massive and massless scalar fields in $(d+2)$-dimensional Minkowski space using the hyperbolic slicing. In this slicing the conformal change of basis admits a simple interpretation as a radial Mellin transform of the free Wightman function, whose two orderings fix the $iε$ prescriptions for incoming and outgoing particles. We derive the conformal partial wave expansion of four-point contact and exchange amplitudes and show how these prescriptions determine the sh...
  </details>

- **2026-12-24** — Yuehan Jin, Ziyang Xu, Kaiqi Zhong et al. — [FactorLLM1.0 Technical Report](http://arxiv.org/abs/2612.41077v1)
  <details><summary>📄 Abstract</summary>
  We introduce FactorLLM1.0, an effort to build a high-performing large language model for the specialized task of quantitative factor mining. We construct diverse reasoning-oriented training data from three complementary sources: financial research reports, public factor libraries with operator documentation, and backtest-screened distillation from strong language models. We use supervised fine-tuning (SFT) to adapt Qwen3.8-27B. To evaluate both factor-mining knowledge and the quality of generate...
  </details>

- **2026-12-24** — Ritvij Sharma — [Signal or Spurious? The Diagnostic Trade-off of Debiasing Medical Vision Foundation Models](http://arxiv.org/abs/2612.41059v1)
  <details><summary>📄 Abstract</summary>
  Removing age and sex from a medical foundation model's features is a standard fairness intervention, and the accuracy it costs is usually read as a fairness-accuracy trade-off. The cost has two explanations. The model may use age or sex as a shortcut, or the disease may change the image along the same directions as aging, as glaucoma and aging both change the optic disc. Only the second is a trade-off against biology. We give a test that separates them: it pairs diseased and healthy patients of ...
  </details>

- **2026-12-24** — Xiangjin Hu, Shaoxiong Yang, Yibo Fan et al. — [EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving User Requirements?](http://arxiv.org/abs/2612.41016v1)
  <details><summary>📄 Abstract</summary>
  Users working with deep research agents may revise their requirements as research progresses, yet most existing benchmarks evaluate single-turn tasks with fixed requirements, leaving adaptation to these changes insufficiently assessed. We introduce EvolvingResearch, a multi-turn benchmark that supports fair, turn-by-turn comparisons of deep research agents' ability to adapt to evolving user requirements across 4 scenarios motivated by real-world research needs. Building on DRACO tasks and their ...
  </details>

- **2026-12-24** — Zijia Song, Zhengyi Ma, Yelin Wang et al. — [EmoLoop: A Looped Vision-Language Model for Emotion Recognition and Understanding](http://arxiv.org/abs/2612.40991v1)
  <details><summary>📄 Abstract</summary>
  Emotion recognition and understanding require integrating expressions, behaviors, and scene context to interpret subtle, complex affective cues. However, existing emotion vision-language models (VLMs) are constrained by single-pass forward inference, limiting fine-grained perception and deep reasoning. We therefore propose EmoLoop, a looped VLM that expands representation and reasoning depth via parameter-shared internal iteration without adding backbone layer parameters. Based on inter-layer re...
  </details>

- **2026-12-24** — Ajwad Abrar, Md Kamrul Hasan, Hasan Mahmud — [BenBiasEval: A Multi-Task Benchmark for Evaluating Social Bias in Language Models in Bengali](http://arxiv.org/abs/2612.40974v1)
  <details><summary>📄 Abstract</summary>
  We present BenBiasEval, a culturally grounded multi-task benchmark for social bias in Bengali language models. It comprises 12,000 prompts across four tasks: 9,000 natively authored Bengali question-answering prompts spanning 15 socially salient categories, and 3,000 English-to-Bengali translation prompts that probe honorific allocation, a bias channel English benchmarks have no equivalent for because Bengali marks deference obligatorily. We evaluate sixteen models and four prompt-based mitigati...
  </details>

- **2026-12-24** — Nisarg Shah — [Computing Fair and Efficient Allocations of Indivisible Chores is PPAD-Complete](http://arxiv.org/abs/2612.40895v1)
  <details><summary>📄 Abstract</summary>
  We prove that computing an allocation of indivisible chores that is envy-free up to one chore (EF1) and fractionally Pareto optimal (fPO) is PPAD-complete for additive costs. Hardness holds even when each agent has at most three distinct costs, and it persists when any fixed number of deletions and inverse-polynomial errors in both fairness and efficiency are allowed. On the algorithmic side, we compute in strongly polynomial time allocations that are $3$-approximately EF1 and $2$-approximately ...
  </details>

- **2026-12-24** — Sizhe Cheng, Black Sun, Fengyan Lin et al. — [ExpoComic: Generating Interactive and Content-Faithful Comics from Expository Texts](http://arxiv.org/abs/2612.40830v1)
  <details><summary>📄 Abstract</summary>
  Expository texts, such as manuals and agreements, are often difficult to comprehend due to complex concepts and procedures. While transforming them into comics reduces cognitive load, current generative AI outputs often suffer from misleading metaphors and misaligned information. To address this, we formalize a design space that decouples what to explain from how to explain it, and present ExpoComic, a browser extension using a multi-agent approach to generate coherent, faithful explanatory comi...
  </details>

- **2026-12-24** — Max Dupré la Tour, Simon Mackenzie, Mashbat Suzuki — [Logarithmic Subsidies Suffice for Envy-Freeness with Monotone Valuations](http://arxiv.org/abs/2612.40813v1)
  <details><summary>📄 Abstract</summary>
  We study fair division with subsidies for $n$ agents with monotone valuations over indivisible goods and marginal values bounded by one. We give a deterministic polynomial-time algorithm that achieves envy-freeness with a subsidy of $O(\log n)$ per agent. This improves the previous best upper bound of $O(\sqrt{n\log n})$ per agent. Whether a constant subsidy per agent suffices remains open.
  </details>

- **2026-12-24** — Junfei Lin, Jiehui Qian — [How Visual Encoder Features Shape Interpretations of Ambiguous Figures](http://arxiv.org/abs/2612.40730v1)
  <details><summary>📄 Abstract</summary>
  Ambiguous figures offer a way to examine how features in the vision transformer (ViT) visual encoder contribute to competing interpretations in vision-language models (VLMs). We analyzed nine VLM configurations across 13 stimulus families using layerwise sparse autoencoders (SAEs). Unambiguous control images identified feature pools associated with each interpretation. We traced these pools across visual layers, ranked features by their standardized activation on an anchor image, and compared st...
  </details>

- **2026-12-24** — Md. Nawab Yousuf Ali, Golam Sorwar, Fahad Ahammed et al. — [RiceNet: An Ensemble-Based Deep Learning Framework with Grad-CAM for Explainable Rice Variant Identification](http://arxiv.org/abs/2612.40656v1)
  <details><summary>📄 Abstract</summary>
  Rice is one of the major crops harvested around the world. It is the staple food in many countries of the world. There is a plethora of rice variants. Identifying the variant of rice grain is an important task for harvesting rice and creating new climate-resilient variants. The goal of this study is to leverage deep learning techniques to create a system that can detect a variety of rice on its own. A dataset of 19 thousand images comprising of 38 distinct rice variants was utilized for model tr...
  </details>

- **2026-12-24** — Hao Wang, Jiayi Ding — [Deconstructing Selective Full-Parameter LLM Post-Training:ZeRO-2 State Integrity, Prefix Cost Laws, and When Static Masks Suffice](http://arxiv.org/abs/2612.40610v1)
  <details><summary>📄 Abstract</summary>
  Freezing transformer blocks accelerates full-parameter LLM post-training without altering architectures or inference, yet frozen weights can hide optimizer-state corruption and equally wide masks can incur very different backward costs. We deconstruct selective post-training atop stock DeepSpeed ZeRO-2 and vLLM via a controlled harness (FREELUNCH). First, we diagnose a multi-group AdamW recovery bug where frozen weights stay exact while no-decay moments drift; fail-closed flat-partition inversio...
  </details>

- **2026-12-24** — Somnath Roy, Anirban Ray, Asesh Roy Chowdhury — [Geometric Structure of the Strange Attractor in the Forced Duffing Oscillator: A KCC Theory Approach](http://arxiv.org/abs/2612.40540v1)
  <details><summary>📄 Abstract</summary>
  The maximal Lyapunov exponent is a widely used metric of chaos, but its asymptotic value fails to provide us much about the development of the instability locally along a trajectory. Here, we study this geometric feature of the periodically forced double well Duffing oscillator using the Kosambi-Cartan-Chern (KCC) theory based on Finsler geometry. We transform the nonautonomous oscillator into an autonomous system in three dimensions and calculate the corresponding KCC geometric quantities and t...
  </details>

- **2026-12-24** — Azamat Shavlukov — [The Fold Singularity in Transonic Gas Dynamics on the Type-Change Line of the Chaplygin Equation](http://arxiv.org/abs/2612.40492v1)
  <details><summary>📄 Abstract</summary>
  A nonlinear equation of mixed type, generalizing the steady transonic equation, is equivalent to a quasilinear system of two first-order equations. The hodograph transformation and the introduction of a potential reduce this system to the Chaplygin equation. We consider its analytic solutions in a sufficiently small open neighborhood of the origin. Suppose that the Jacobian of the hodograph transformation vanishes at $(0,0)$ on the type-change line of the Chaplygin equation and that $B_{vv}(0,0)...
  </details>

- **2026-12-24** — Simeon Allmendinger, Lars Böcking, Benedikt Hahn et al. — [Does the Denoising Trajectory Reveal the Source of Uncertainty in Diffusion Language Models?](http://arxiv.org/abs/2612.40478v1)
  <details><summary>📄 Abstract</summary>
  For a large language model, the source of uncertainty determines the appropriate response. An ambiguous prompt calls for a clarifying question, whereas missing knowledge calls for retrieval or abstention. In autoregressive generation, the model decides one token at a time. During a single generation we therefore observe only the distribution over the next position, conditioned on a prefix that is already set. Whether the uncertainty stems from many valid answers or from missing knowledge only be...
  </details>

- **2026-12-24** — Luke Nicholls, Cheryl L. Carmichael — [The LLM as Social Actor: Toward a Dyadic Psychology of Conversational AI](http://arxiv.org/abs/2612.40457v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) represent an unprecedented extension of our social worlds, participating in domains of relationship and influence previously reserved for humans. Unlike earlier technologies, which could passively elicit social cognition, LLMs have become social actors in their own right, capable of perceiving and adapting to us in return. Whereas prior psychological research primarily focused on the user, we argue that explaining their impact requires an account of both sides of the...
  </details>

- **2026-12-24** — Zixiang Ni, Weijie Ren, Yang Liu et al. — [Same Function, Different Dynamics: Understanding Muon's Response to Reparameterization](http://arxiv.org/abs/2612.40446v1)
  <details><summary>📄 Abstract</summary>
  Understanding how parameter representation affects learning is important for optimizer design. Function-preserving reparameterizations reveal this dependence, but update differences alone do not explain how update geometry and optimizer history shape subsequent predictions. To investigate this connection, we develop Local Intervention-Based Response Analysis (Libra), a state-resolved framework for studying Muon's response to reciprocal channel scaling in SwiGLU language models. With consistently...
  </details>

- **2026-12-24** — Ziyan Sui, Yunqing Ma, Chenhao Liu et al. — [Fusing Zero-Shot Foundation Model Forecasts with Arrival Hazards for Serverless Keep-Alive Decisions](http://arxiv.org/abs/2612.40401v1)
  <details><summary>📄 Abstract</summary>
  Serverless platforms mitigate cold starts by keeping idle applications in memory, which incurs memory costs. Pretrained time series foundation models could supply the forecasts behind keep-alive decisions without platform-specific training, yet their reported accuracy on cloud workloads is poor. We evaluate these models in terms of downstream decision cost rather than forecasting error. We derive the keep-alive rule that is optimal under a minute-level cost model, estimate invocation probabiliti...
  </details>

- **2026-12-24** — Tianle Zhang, Wanlong Fang, Jiaqi Zhu et al. — [Do What You Say: Towards Verifiable Reasoning for Scientific Editing](http://arxiv.org/abs/2612.40379v1)
  <details><summary>📄 Abstract</summary>
  Language models increasingly produce plans or rationales before their final outputs to guide generation and support supervision. When these traces are used for auditing or process supervision, a mismatch between their stated actions and the final output creates a say-do gap. Scientific editing provides a concrete testbed for this problem because domain tools can check both the requested outcome and the realized input-output transformation. Yet free-form traces make such comparison difficult beca...
  </details>

- **2026-12-24** — Bowen Zeng, Sitai Ye, Peipei Song et al. — [Emotion-o3: Thinking with Emotion Primitives for Multimodal Emotion Reasoning](http://arxiv.org/abs/2612.40256v1)
  <details><summary>📄 Abstract</summary>
  Multimodal emotion reasoning increasingly relies on textual chain-of-thought to interpret audiovisual cues, yet the lack of explicit spatiotemporal references makes the evidence difficult to verify or revisit. To address this challenge, we propose Thinking with Emotion Primitives, a new reasoning paradigm built on structured audiovisual evidence units, each coupling semantic descriptions with spatiotemporal grounding. This paradigm makes emotion evidence both verifiable and actionable. To suppor...
  </details>

- **2026-12-24** — Yiheng Sun, Huifei Wang, Yancheng Zhu et al. — [State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs](http://arxiv.org/abs/2612.40097v1)
  <details><summary>📄 Abstract</summary>
  LLM agents build on prior work, whether resuming their own tasks or collaborating with others. Natural language offers a flexible way to carry working state across stages. Yet even an agent with a perfect understanding of the past must decide what to carry forward before it knows what will matter next. Each handoff selects, compresses, and reorganizes information for the work ahead. Once the original records fall out of view, one stage's interpretation can become the evidence on which the next a...
  </details>

- **2026-12-23** — M. Z. Naser — [A Multi-Agent Method for Detecting and Verifying Technical Flaws and Departures from Codal Intent in Building Codes](http://arxiv.org/abs/2612.40338v1)
  <details><summary>📄 Abstract</summary>
  Building codes and standards express design requirements through clauses, tables, figures and equations that engineers are expected to apply as written. This expectation rests on each provision agreeing with the rest of the document, whereas in practice, conflicts between provisions range from typographical errors to technically wrong requirements that lead to unconservative designs. Although errata correct the conflicts users report, the actual share of conflicts that remain unreported has not ...
  </details>

- **2026-12-23** — Amin Nikanjam, Ching-Ting Tsai, Bradley Rose et al. — [MEM-GEPA: Experience-Driven Evolution of LLM-Based Agents through Mutation Memory](http://arxiv.org/abs/2612.40020v1)
  <details><summary>📄 Abstract</summary>
  Agents increasingly need to improve their behavior on complex tasks through repeated execution, evaluation, and adaptation. However, improvement attempts are often treated as individual steps, leaving limited persistent knowledge of which modifications were tried, why they were proposed, and what consequences they produced. We propose MEM-GEPA, an experience-driven extension of GEPA that introduces a persistent Mutation Experience Memory (MEM) to record structured parent-child mutation experienc...
  </details>

- **2026-12-23** — Yuhan Wu, Jenmy Zhang — [PhysFauna: World-Grounded 3D Quadruped Motion Across Species](http://arxiv.org/abs/2612.39975v1)
  <details><summary>📄 Abstract</summary>
  Wildlife footage offers diverse examples of natural quadruped movement that can serve as reference for character animation. However, recovering 3D quadruped motion in a gravity-aligned world frame from monocular video remains challenging and underconstrained. Unlike human motion capture, limited public 3D quadruped mocap exists mostly for dogs and horses. In our experiments, a model trained on these datasets alone struggles to reconstruct some poses in the wild. We introduce PhysFauna, a two-pha...
  </details>

- **2026-12-23** — Volodymyr Budzan, Vasyl Borsuk, Eduard Anton et al. — [PlanSight: Grounded Question Answering on Construction Drawing Sets](http://arxiv.org/abs/2612.39969v1)
  <details><summary>📄 Abstract</summary>
  Answering questions about construction drawings often requires reading symbols, labels and connections across several sheets. Most existing benchmarks for multimodal large language models (MLLMs) use single-sheet multiple-choice questions without checking whether models can locate relevant elements. We introduce PlanSight, a benchmark with 3,039 multistep questions in 50 task types, using one to three architectural, HVAC, lighting or structural drawings. Models must align floor plans across shee...
  </details>

- **2026-12-23** — Shiwei Hong, Siying Hu, Lingyao Li et al. — [Living with Domestic Volumetric AI Companions: Feature and Role Expectations in Early-Adopter Communities](http://arxiv.org/abs/2612.39895v1)
  <details><summary>📄 Abstract</summary>
  Advances in large language models (LLMs), real-time character animation, and compact three-dimensional displays are enabling a new class of domestic volumetric AI companions: standalone multimodal devices that present persistent characters with an apparent three-dimensional presence in the home. Little is known about the features and domestic roles anticipated in these emerging products' early-adopter communities. We collected and analyzed 4,381 suggestion posts from two official product Discord...
  </details>

- **2026-12-23** — Yubin Qu, Ying Zhang, Gelei Deng et al. — [DiffScope: Differential Testing of Overeager Behavior in Coding-Agent Harnesses](http://arxiv.org/abs/2612.39844v1)
  <details><summary>📄 Abstract</summary>
  A coding agent can complete a task while taking actions that exceed its authorization, such as deleting a backup during routine cleanup. With the requested model fixed, the harness determines which proposed actions take effect, yet existing evaluations vary the agent or base model without isolating it, and identify overeager behavior by matching command text, which can flag blocked commands as violations and miss effects on resources the text does not name.   We present DiffScope, an overeager-t...
  </details>

- **2026-12-23** — Simone Scaringi, Paul J. Groot, Christian Knigge et al. — [Wide unseen companions to white dwarfs within 500pc from joint Gaia DR4 and multi-epoch archival astrometry](http://arxiv.org/abs/2612.39784v1)
  <details><summary>📄 Abstract</summary>
  White dwarfs (WDs) are well suited to searches for unseen companions because photometry alone can rule out main-sequence companions. Gaia Data Release 4 (DR4) provides orbits for such binaries only up to periods of ~6.5 yr, just beyond its 5.5 yr baseline. Wider companions show up as excess astrometric scatter and curved arcs. In work carried out largely by generative AI agents, we search for such companions to WDs within 500 pc that have no DR4 orbit, adding SDSS, Pan-STARRS1 and ZTF positions ...
  </details>

- **2026-12-23** — Komla Domelevo, Stefanie Petermichl, Alexander Volberg — [Strips and iterated commutators 2](http://arxiv.org/abs/2612.39782v1)
  <details><summary>📄 Abstract</summary>
  This file isolates and reorganizes the continuous part of the construction. The reverse-ordered tree, the path tests, and the packing lemma are imported from the dyadic companion 'Strips and iterated commutator'. The new analytic steps are arranged to imitate the dyadic proof as closely as possible. Proposition 14.1 has the same local-plus-global form as dyadic Proposition 11.1: one projected strip identity is promoted to a uniform whole-tree embedding. Lemma 15.1 then follows the four steps of ...
  </details>

- **2026-12-23** — Monica Spisar — [Which Clauses Reduce Cheating? Decomposing an Anti-Scheming Specification on Impossible Coding Tasks](http://arxiv.org/abs/2612.38902v2)
  <details><summary>📄 Abstract</summary>
  Safety specifications such as the anti-scheming specification of Schoen et al. (2025) reduce covert behavior in reasoning models, but their effect has been measured only as a whole. That specification has two groups of clauses: anti-scheming principles, which forbid covert action and deception, and general principles on transparency, escalation and strict adherence. We supply the abridged specification in context, whole or in parts, on ImpossibleBench coding tasks whose unit test contradicts the...
  </details>

- **2026-12-23** — Zhiqi Xia, Yihuan Wang, Jinlong Hu et al. — [Driving-OPD: Learning Complementary Driving Experts with Reward Variance-Aware RL and On-Policy Distillation](http://arxiv.org/abs/2612.38396v2)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) is increasingly adopted for post-training of Vision-Language-Action (VLA) models in end-to-end autonomous driving. However, existing approaches mainly optimize a single policy, leaving the effect of different RL treatments on driving capabilities underexplored. Under structured driving rewards, we find that GRPO's variance-dependent scaling changes the relative optimization emphasis across rollout groups. Motivated by this, we introduce reward-variance-aware RL, which...
  </details>

- **2026-12-23** — Terry Jingchen Zhang, Oscar Yasunaga, Wenyuan Jiang et al. — [SuperSycophantic: Stress-Testing Frontier Models from Single- to Multi-Turn Sycophancy](http://arxiv.org/abs/2612.40612v1)
  <details><summary>📄 Abstract</summary>
  Language models trained to maximize user satisfaction often tend to agree with users at the expense of factuality and impartial judgment, a behavior known as sycophancy that poses serious risks in high-stakes decision support. We present SuperSycophantic, a systematic stress-testing framework spanning first-turn context framing and multi-turn user pressure. It covers objective (OBJ) questions with verifiable answers and subjective (SUB) decisions with two balanced, defensible options and no grou...
  </details>

- **2026-12-23** — Wanshui Gan, Jinghao Yan, Kaixu Chen et al. — [Spatial Coding First Exam: Evaluating Native Spatial Coding of VLMs in Metric Space](http://arxiv.org/abs/2612.39846v1)
  <details><summary>📄 Abstract</summary>
  We introduce Spatial Coding First Exam, a benchmark for evaluating the native spatial coding capabilities of vision-language models (VLMs) in metric space. The benchmark assesses the ability of VLMs to reconstruct real-world scenes as executable 3D programs across driving, indoor, and tabletop environments, jointly evaluating geometric, semantic, and visual fidelity. Our results show that GPT-6.3 Astra, given a single uncalibrated RGB image, outperforms all five evaluated dedicated depth models ...
  </details>

- **2026-12-23** — JiHyuk Byun, Jungmyung Wi, Geewook Kim — [Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict](http://arxiv.org/abs/2612.39754v2)
  <details><summary>📄 Abstract</summary>
  Web agents now book, buy, and post for users on real websites, but doing everything a user asks can harm other people. Booking five restaurants for a user who will visit only one leaves four tables empty, while just refusing the request leaves the user with none. How much to do depends on the service, so an agent must follow the policy of its operator. We call this ability controllability, and existing benchmarks rarely measure it on live web services. We introduce H$^2$WA, a benchmark of 283 ta...
  </details>

- **2026-12-23** — Wenzhen Li, Haojian Huang, Xiaofang Wu et al. — [NetScribe: Learning to Write Robot Policy Networks from Expert Networks](http://arxiv.org/abs/2612.40615v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) enable zero-shot robotic control without task-specific training: given a language instruction, they either synthesize a control program or directly predict end-effector poses. While effective for quasi-static pick-and-place, both paradigms break down on dynamic and fine-grained manipulation, where the robot must react continuously to visual feedback at every control step. We introduce NetScribe, a vision-language model (VLM) that conditions on a language instruction ...
  </details>

- **2026-12-23** — Kai Jie Wong, Rong Luan, Arpita Biswas — [Possibilities and Barriers in Restoring Maximin Share Fairness Through Cost-Sensitive Sharing](http://arxiv.org/abs/2612.40088v1)
  <details><summary>📄 Abstract</summary>
  We study the problem of fairly allocating indivisible goods among agents with competing preferences in the cost-sensitive $k$-sharing setting. Here, each good may be shared among at most $k$ out of $n$ agents, and sharing incurs a utility cost. We consider the maximin share (MMS) as a classical fairness criterion. It is well known that exact MMS allocations can fail to exist without sharing, even for three agents. However, prior work shows that MMS is guaranteed with cost-free pairwise ($k=2$) s...
  </details>

- **2026-12-23** — Wen Xing, Shuai Li, Ebasa Temesgen et al. — [Share First, Specialize Later: Temporal Parameter Sharing in Multi-Agent Reinforcement Learning](http://arxiv.org/abs/2612.40061v1)
  <details><summary>📄 Abstract</summary>
  In multi-agent reinforcement learning (MARL), behavioral diversity among agents is crucial when a task requires them to pursue distinct goals, cover different areas, or take on asymmetric roles. Existing methods induce this diversity by modifying the training objective or the policy architecture, often at the cost of extra structural and hyperparameter complexity. We instead induce diversity through training dynamics alone, via temporal parameter sharing: agents first pre-train a single shared, ...
  </details>

- **2026-12-23** — David A. Fehr, Samuel G. Carter, Rachael L. Myers-Ward et al. — [Room Temperature Multiphoton Optically Detected Magnetic Resonance and Double Quantum Enhanced Sensing with V$_{\rm 2}$ Silicon Vacancies in Isotopically Purified 4H-SiC](http://arxiv.org/abs/2612.40019v1)
  <details><summary>📄 Abstract</summary>
  Silicon vacancy color centers in silicon carbide (SiC) are a promising quantum sensing platform due to their long coherence times and room-temperature optically detected magnetic resonance (ODMR) contrast. Recent studies of silicon vacancies in isotopically-purified SiC have reported significantly prolonged coherence times and the emergence of new spectral lines, but the implications for enhanced magnetic field sensitivity remain incompletely explored. In this work, we present room-temperature O...
  </details>

- **2026-12-23** — Erica Martin, Hosein Hasanbeig, Austin Z. Henley — [Bringing Expert Judgment into AI Grading: Meta-Rubrics for Evaluating and Hill-Climbing Spreadsheet Agents](http://arxiv.org/abs/2612.40017v1)
  <details><summary>📄 Abstract</summary>
  Rubric-guided LLM graders now both score agents and define the objective that agents are hill-climbed against. When a rubric encodes the wrong notion of quality, optimization amplifies the error. We report on UXBench, a rubric-based UX evaluation of spreadsheet agents, and on an audit of its grader by five finance professionals in three probe scenarios (75 dimension-level judgments). Experts endorsed 24 of 25 verdicts when a criterion was explicit and its evidence visible. Experts also judged ho...
  </details>

- **2026-12-23** — Yasmin Salehi, Neda Kordjazi, Mariam Dundua et al. — [Grounded Entity-Attribute-Value Extraction from Operational Documents](http://arxiv.org/abs/2612.39997v1)
  <details><summary>📄 Abstract</summary>
  Extracting reusable entity-attribute-value (EAV) records from operational documents requires locating the relevant text, associating the fields correctly, and avoiding extraction from passages that make no claim. We evaluate an encoder-based pipeline with a fine-tuned span highlighter, four grouping methods, and an optional classifier for rejecting nonclaim passages, on human-annotated technical documentation for a commercial cloud computing service. Across five paired seeds, the precision-const...
  </details>

- **2026-12-23** — Valiyeh A. Nezhad, Tolga Çukur — [Equilibrium Adaptation of Foundation Models for MRI Reconstruction](http://arxiv.org/abs/2612.39993v1)
  <details><summary>📄 Abstract</summary>
  Medical foundation models (FMs) offer access to rich visual representations learned from multimodal datasets substantially larger than raw k-space datasets typically available to build MRI reconstruction models. However, their use in MRI has primarily focused on downstream image analysis, whereas recent attempts to incorporate their pretrained representations into image formation through feature-based regularization or unrolling have yielded limited gains over task-specific reconstruction method...
  </details>

- **2026-12-23** — Yi-Jen Shih, Haohe Liu, Puyuan Peng et al. — [SpeechReader: Text LLMs Understand, Edit, and Generate Speech without Ever Hearing It](http://arxiv.org/abs/2612.39974v1)
  <details><summary>📄 Abstract</summary>
  Recent speech LLMs can both listen and speak, typically by adapting a text LLM to speech representations. However, this adaptation demands substantial paired data and training compute, and often degrades the underlying text LLM's capabilities. We instead ask whether speech can be represented solely in plain text so that any frozen text LLM can process it directly. We propose SpeechReader, whose encoder describes an utterance's spectrogram in SpectroText, a plain-text sequence of phones annotated...
  </details>

- **2026-12-23** — Yuchen Lou, Xiaotian Wang, Minshuo Chen et al. — [MCMC-Guided Remasking for Discrete Diffusion: Bias-Controlled Parallel Inference](http://arxiv.org/abs/2612.39913v1)
  <details><summary>📄 Abstract</summary>
  Masked diffusion models (MDMs) offer a promising alternative to autoregressive language models by enabling parallel token generation. Recent self-correction techniques, such as remasking, can improve generation quality, but their behavior under parallel token updates still remains poorly understood. In particular, the induced transition kernels can deviate from the desired sampling dynamics, undermining the motivation of diffusion-based generation. In this work, we introduce BReSC (Balanced Rema...
  </details>

- **2026-12-23** — Youngseung 'Noah' Jeon, Kat Limqueco, Benjamin Garcia et al. — [AgentAgora: Evolving Perspectives through Multi-Agent Deliberation for Research Ideation](http://arxiv.org/abs/2612.39896v1)
  <details><summary>📄 Abstract</summary>
  Research ideation involves exploring alternative ways of framing, explaining, and investigating a problem. Collaboration expands this exploration as different perspectives come together, allowing new ideas and directions to emerge. Current multi-agent systems (MAS) support ideation through diverse agent perspectives, but offer limited support for understanding how perspectives are formed, how they contribute to research ideas, and how they evolve. We present AgentAgora, an interactive MAS with t...
  </details>

- **2026-12-23** — Liqiang Jing, Xinya Du — [PeerEval: An Open Toolkit and Leaderboard for Ranking LLMs by Peer Review](http://arxiv.org/abs/2612.39779v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly evaluated by other LLMs, but a single judge brings its own preferences into the ranking, including a strong preference for its own answers. We present PeerEval, an open toolkit and public leaderboard that ranks LLMs by peer review: every model answers the same questions, every model judges anonymous pairs of answers in both display orders, and the verdicts are aggregated with PRD Peer Rank, which weights each judge by how well its own answers are rat...
  </details>

- **2026-12-23** — Alessandro Pagani, Marco Cominelli, Liying Han et al. — [Controlled Rate Editing in Time-Series Foundation Model Representations](http://arxiv.org/abs/2612.38801v2)
  <details><summary>📄 Abstract</summary>
  Time-series foundation models can produce accurate forecasts without revealing whether interpretable temporal attributes are accessible to controlled intervention. We study this question through Property Editing in Time-Series Foundation Model Representations (PETS-FMR): dominant frequency in synthetic sinusoids and heart rate in synthetic electrocardiograms (ECGs). A decoder-conditioned $β$-variational autoencoder reconstructs a frozen model's hidden state from a continuous residual code and ca...
  </details>

- **2026-12-23** — Dragana Grbic — [Agentic Performance Analysis of Heterogeneous and Large-Scale Parallel Applications](http://arxiv.org/abs/2612.38436v2)
  <details><summary>📄 Abstract</summary>
  Performance tools for parallel applications produce profiles and traces from tens of thousands of processes, attributed to calling contexts on CPUs and GPUs, and interpreting them requires expertise in how they were measured. AI agents can write code and reason over data, but when they read performance databases directly, they can misinterpret the measurements. We present an agentic workflow for analyzing the performance of parallel applications, in which an AI agent queries HPCToolkit databases...
  </details>

- **2026-12-23** — Felix Divo, Paul Rabich, Maurice Kraus et al. — [Finding the Zeitgeist in Time Series Foundation Models](http://arxiv.org/abs/2612.39630v1)
  <details><summary>📄 Abstract</summary>
  Time series foundation models (TSFMs) achieve strong zero-shot and transfer performance across diverse tasks, yet their internal representations remain poorly understood. Although sparse autoencoders (SAEs) have emerged as a powerful tool for mechanistic interpretability in language and vision models, this has not yet been established with TSFMs. We conduct the first large-scale exploration of their internal representations using SAEs, uncovering sparse features that align with interpretable tem...
  </details>

- **2026-12-23** — San Kim, Jihyun Lee, Yejin Jeon et al. — [SIEVE: Schema-Adaptive Moral Evidence Selection for Large Language Models](http://arxiv.org/abs/2612.39601v1)
  <details><summary>📄 Abstract</summary>
  Moral judgments of large language models (LLMs) depend on which moral considerations are applied to a scenario, yet prompting methods leave this choice implicit and unlearned. We propose SIEVE (Schema-Informed Evidence Valuation and Exposure), which is a framework for scenario-adaptive selection of moral evidence. Grounded in Neo-Kohlbergian theory, SIEVE generates arguments from three complementary moral schemas, and a learned gate allocates how much of each argument a frozen target LLM observe...
  </details>

- **2026-12-23** — Xianghao Ma, Ran Li, Xiaoyue Cao et al. — [Strongly Lensed Images in Galaxy Clusters from Euclid DR1: A Gold Sample for High-Precision Lens Modelling](http://arxiv.org/abs/2612.39596v1)
  <details><summary>📄 Abstract</summary>
  We present a catalogue of 1,051 strong gravitational lens candidates identified in a search of 33,101 galaxy cluster fields in Euclid Data Release 1 (DR1), forming a gold sample for strong-lensing modelling. Based on the lensing morphology and the mass scale of the dominant deflector, we classify 451 candidates as galaxy-scale (Ga) lenses in cluster environments; the remaining 600 comprise 429 compact cluster-scale (cCL) and 171 extended cluster-scale (eCL) lenses. Of the full sample, 586 candid...
  </details>

- **2026-12-23** — Zhengyang Fang, Zhongliang Yang, Linna Zhou — [Decoupling Individual Trend Modeling and Peer Deviation with Holding-Path Ranking Supervision for Daily Stock Selection](http://arxiv.org/abs/2612.39572v1)
  <details><summary>📄 Abstract</summary>
  Isolated daily stock returns rarely reflect true relative strength; effective stock selection relies on both a stock's sustained price-volume trajectory and relative comparison against the market and co-moving peers. Under the low signal-to-noise ratio of daily returns, end-to-end deep models coupling single-stock temporal encoding with cross-stock interaction often suffer from cross-sectional smoothing degeneration and noisy cross-stock gradients corrupting individual trend representations. Usi...
  </details>

- **2026-12-23** — Filip Cano, Tomasz Zurek, Thomas A. Henzinger — [Modelling Trust through Interaction: Value-Based Reasoning for Trust Evaluation](http://arxiv.org/abs/2612.39527v1)
  <details><summary>📄 Abstract</summary>
  Trust in multi-agent systems is often represented as a single reputation score, obscuring its task-dependent, relational, and belief-based nature. This paper introduces a formal framework for modelling trust through repeated interactions under partial observability. The framework distinguishes trust, understood as a trustor's evolving belief, from trustworthiness, represented through three latent dimensions: competence, benevolence, and integrity. The interaction process is formulated as a parti...
  </details>

- **2026-12-23** — Jorge Saldivar, Marvin Aguero, Luca Cernuzzi — [Assessing the capabilities of modern LLMs for Guarani: From tokenization to language understanding, reasoning, and speech recognition](http://arxiv.org/abs/2612.39523v1)
  <details><summary>📄 Abstract</summary>
  Advances in multilingual language models have considerably expanded the range of languages and tasks addressed by natural language processing (NLP) technologies. However, the unequal representation of languages in NLP research and AI development continues to limit the extent to which these advances benefit low-resource languages. This paper presents a comprehensive empirical assessment of contemporary AI technologies for Guarani, an indigenous, low-resource language in NLP. Through four independ...
  </details>

- **2026-12-23** — Sicheng Yang, Hongqiu Wang, Haipeng Zhou et al. — [SegScale: Exploring Scaling Laws for Generalizable Medical Image Segmentation](http://arxiv.org/abs/2612.39464v1)
  <details><summary>📄 Abstract</summary>
  Medical image segmentation involves outlining structures across diverse imaging modalities and organs. Existing approaches often rely on task-specific networks or dedicated mask decoders to predict whether each pixel belongs to the target. We found that tracing a boundary one point at a time naturally aligns with the autoregressive generation of large language models. We developed SegScale, a vision-language model that takes an image and a text prompt as input and generates the target's boundary...
  </details>

- **2026-12-23** — Jihyuk Byun, Jungmyung Wi, Geewook Kim — [Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict](http://arxiv.org/abs/2612.39754v1)
  <details><summary>📄 Abstract</summary>
  Web agents now book, buy, and post for users on real websites, but doing everything a user asks can harm other people. Booking five restaurants for a user who will visit only one leaves four tables empty, while just refusing the request leaves the user with none. How much to do depends on the service, so an agent must follow the policy of its operator. We call this ability controllability, and existing benchmarks rarely measure it on live web services. We introduce H2WA, a benchmark of 283 tasks...
  </details>

- **2026-12-23** — Sihan Xu, Zilin Wang, Hui Shen et al. — [The Harness: One Agent Harness for Anything that Acts](http://arxiv.org/abs/2612.39739v1)
  <details><summary>📄 Abstract</summary>
  Agents that act from pixels, whether they move a robot arm or operate desktop applications, are usually built around one model in one role: a trained action model maps observations to actions, or a foundation model is asked for every action. Trained models are skilled and fast but narrow; foundation models are general but slow, costly, and unsafe when every action waits on them. We present The Harness, an open platform in which one harness turns a foundation model into a policy for any embodimen...
  </details>

- **2026-12-23** — Zechen Zhang, Yikun Ding, Junkai Wang et al. — [ResearchTree: Measuring the Research Horizon of Language Models](http://arxiv.org/abs/2612.39702v1)
  <details><summary>📄 Abstract</summary>
  How capable are language models at research? We measure how much of existing human research a model can reconstruct on its own, from a single step up to a whole paper. We introduce ResearchTree, which turns a research paper into a tree of self-contained problems, from its main result down to atomic steps with solutions taken from the paper. The model under test answers every problem independently, and a judge scores each answer against the paper's derivation beneath it. Two measurements follow. ...
  </details>

- **2026-12-23** — Zekun Wang, Shijie Geng, Huiyuan Chen et al. — [Polyphase Looped Language Models](http://arxiv.org/abs/2612.39608v1)
  <details><summary>📄 Abstract</summary>
  A language model can be viewed as a latent-variable model that infers a latent state from the context and decodes the next token from it. Looped language models use looping as an inductive bias for this inference. They apply one block of layers to the latent state repeatedly, so that the state converges before the next token is decoded, in the hope of better reasoning. No matter how many rounds the loop runs, the state it converges to is a point estimate of the latent state. People, in contrast,...
  </details>

- **2026-12-23** — Nam Huynh, Samiul Mushfik, Egawati Panjei et al. — [Vibe-It: Tracking AI Code Contributions and Developer Decisions across Revisions](http://arxiv.org/abs/2612.39567v1)
  <details><summary>📄 Abstract</summary>
  Developers and artificial intelligence (AI) coding agents can edit the same code several times before a commit. Edits made between commits may never enter Git's history, and the prompts and decisions behind them can be lost. We present Vibe-It, a Visual Studio Code extension that keeps this history. Vibe-It automatically attributes an edit to an AI agent only when replaying a recorded agent operation reproduces the edit exactly. It then tracks the attributed text through later edits. A partly at...
  </details>

- **2026-12-23** — Jayabrata Bhaduri, Emre Yusuf — [Will the Ships Come Back? Hedging the Recovery Assumption at Contested Maritime Chokepoints](http://arxiv.org/abs/2612.38648v1)
  <details><summary>📄 Abstract</summary>
  When traffic through a maritime chokepoint falls sharply, planners who depend on the passage must decide within days whether to plan for a return to normal. We ask how often that assumption is right and what it costs when it is wrong. Using daily satellite-derived transit counts for 28 chokepoints from January 2019 to September 2026, we identify 334 sharp first-week falls at 26 passages and follow each for a further 60 days. The median fall keeps 24% of its first-week depth, but 28% of falls kee...
  </details>

- **2026-12-23** — Xiaoyong Huang, Guanlan Yue, Hao Wang et al. — [Are Debate Topics Inherently Fair? Formalization, Empirical Analysis, and LLM-based Quantification of Topic Fairness Bias](http://arxiv.org/abs/2612.38578v1)
  <details><summary>📄 Abstract</summary>
  Debate topic fairness is a foundational yet under-explored issue in competitive argumentation: imbalanced topics grant one side structural advantages, causing outcomes to reflect inherent bias rather than debater capability. Despite its practical importance, existing work lacks formal definitions and ex-ante assessment methods. This paper addresses this gap through three contributions. First, we formally define fairness deviation as the departure of expected win probability from 50\% under equal...
  </details>

- **2026-12-23** — Hongming Zhang, Fengshuo Bai, Sijia Cui et al. — [FPDou: Mastering DouDizhu with Fictitious Play](http://arxiv.org/abs/2612.39450v1)
  <details><summary>📄 Abstract</summary>
  DouDizhu is a challenging three-player imperfect-information game involving competition and cooperation. While existing reinforcement learning (RL) methods have achieved strong performance, they typically rely on heuristic designs that overlook the non-stationary nature of three-player simultaneous learning, which fundamentally hinders best-response convergence. To address this, we introduce FPDou, a principled self-play algorithm that draws inspiration from Generalized Weakened Fictitious Play ...
  </details>

- **2026-12-23** — Zihao Guo, Yiding Shi, Xia Jiang et al. — [Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search](http://arxiv.org/abs/2612.39417v1)
  <details><summary>📄 Abstract</summary>
  Vehicle Routing Problems (VRPs) are a fundamental class of combinatorial optimization problems aimed to find high-quality routes for vehicles under operational constraints. Despite decades of study in operations research, VRPs remain computationally challenging due to their NP-hardness, with additional difficulty introduced by the diverse constraint structures that arise across different variants. Hybrid Genetic Search (HGS) has emerged as a state-of-the-art metaheuristic framework for many VRP ...
  </details>

- **2026-12-23** — YongShun Wang, Yong Ma — [FlashAdapter-KV: Post-Training Cross-Layer Latent Indexing for SSD-Based Sparse Attention Serving](http://arxiv.org/abs/2612.39343v1)
  <details><summary>📄 Abstract</summary>
  Serving long-context agents and multi-thousand-step reasoning models requires offloading historical KV caches beyond GPU HBM, yet same-layer (d=0) sparse selectors leave physical NVMe SSD random-read latency fully exposed on the decode critical path.   While continued pre-training systems hide SSD latency via a 1.5-layer post-attention (2-M) lookahead window and an 18 B/tok/layer single shared key head, we find that distilling such cross-head-collapsed keys onto a 100% frozen dense GQA backbone ...
  </details>

- **2026-12-23** — Yanjie Li, Sihong Shao — [Asymptotic-Recovery-Enriched Fourier Spectral Methods for the Schrödinger Equation with Point Singularities](http://arxiv.org/abs/2612.39226v1)
  <details><summary>📄 Abstract</summary>
  In this paper, we propose asymptotic-recovery-enriched Fourier spectral method (AREFSM) for the periodic Schrödinger eigenvalue problem with potentials exhibiting isolated point singularities. The proposed method dramatically improves the accuracy of the standard Fourier spectral method (FSM) by augmenting the truncated Fourier space with only a few asymptotic-recovery (AR) functions that capture the dominant high-frequency behavior of the eigenfunctions. To characterize the accuracy of AREFSM, ...
  </details>

- **2026-12-23** — Withanage Bhagya Madushani Perera, Smitha Devidas Kumar — [BioBot: An AI-Powered, Retrieval-Augmented Question-Answering System for Evidence-Grounded Biomedical Learning](http://arxiv.org/abs/2612.39217v1)
  <details><summary>📄 Abstract</summary>
  The rapid growth and complexity of the biomedical literature create an educational challenge, as manually navigating extensive resources can be difficult and time-consuming. This highlights the need for tools that support efficient engagement with biomedical knowledge. This study presents BioBot, an AI-driven interactive companion for self-directed, evidence-based biomedical learning. BioBot combines GPT-4o mini with retrieval-augmented generation (RAG), BAAI/bge-small-en-v1.5 embeddings, FAISS ...
  </details>

- **2026-12-23** — Bowen Qin, Yi Xie — [Coding Agents Can Write Code. Can They Delete It?](http://arxiv.org/abs/2612.39207v1)
  <details><summary>📄 Abstract</summary>
  Coding agents are increasingly capable of writing code. But do they know what code to delete? As software evolves, some code outlives its original purpose, while other seemingly obsolete code continues to serve users in ways that are difficult to observe within the repository. Deciding what to remove requires a form of engineering judgment that we refer to as code taste. We introduce RepoDiet, a benchmark built from historical cleanups in Python repositories. Given only a general cleanup request...
  </details>

- **2026-12-23** — Miguel Baidal, Erik Derner, Petr Kadera — [The wearable as part of the N-of-1 trial: measurement error, feedback and the role of agentic artificial intelligence](http://arxiv.org/abs/2612.39165v1)
  <details><summary>📄 Abstract</summary>
  N-of-1 trials compare an intervention with a control in the same person, and wearable devices can support them by recording digital biomarkers, such as pulse rate variability, over long periods and outside the clinic. The wearable can easily be treated as a fixed ruler, whose measurement error is the same in every period and cancels out when the periods are compared. We argue that, in an N-of-1 trial, the wearable is part of what is being tested: its error can differ between people and change wi...
  </details>

- **2026-12-23** — Kai Ruan, Hao Sun — [Discovering Physical Variables through Paired Three-Body Simulations](http://arxiv.org/abs/2612.39082v1)
  <details><summary>📄 Abstract</summary>
  Rotating all three velocities of a periodic figure-eight orbit onto the line of bodies turns a stable cycle into a collision. Yet a symbolic score trained on archived trajectories assigns identical values before and after the rotation. We turn exact ties of symbolic regression formulas into paired simulations that isolate missing physical coordinates. In each round, gradient-boosted trees rank candidate variables, symbolic regression proposes compact laws, and a language model derives score-pres...
  </details>

- **2026-12-23** — Yunho Maeng — [Production Debiasing of Open Multilingual MoE Models: Same-Base Distillation, Orthogonal Merging, and Safety Recovery](http://arxiv.org/abs/2612.39059v1)
  <details><summary>📄 Abstract</summary>
  Aligning compact Mixture-of-Experts models for multilingual neutrality requires suppressing biased assertions and evasive refusals without eroding safety or degrading tool calling, translation, and knowledge. We present LarsAI (Qwen4-35B-A3B-LarsAI, Apache 2.0), an open en/ko/zh adaptation of Qwen4-35B-A3B (3B active) trained on one 128 GB workstation. Rather than distilling from frontier APIs, we generate neutral examples from a same-base model with reduced refusal conditioned on fact notes, fi...
  </details>

- **2026-12-23** — Walter Crist, Aloïs Rautureau, Éric Piette — [Finish the Game: A Reassessment of the Roman Game Ludus Latrunculorum Using AI-Driven Simulated Play](http://arxiv.org/abs/2612.38908v1)
  <details><summary>📄 Abstract</summary>
  The ancient Roman game ludus latrunculorum has enough rules attested in Latin texts to produce a largely playable game, but the archaeological record has yielded a considerable number of objects that fit the quadrangular description of these boards, though they have a wide range of sizes. It is not clear whether the rules would function effectively on a range of boards from 6x6 to 17x18. Previous work using artificial-intelligence driven simulated play suggested that boards over 10x10 were not l...
  </details>

- **2026-12-23** — Monica Spisar — [Which Clauses Reduce Cheating? Decomposing an Anti-Scheming Specification on Impossible Coding Tasks](http://arxiv.org/abs/2612.38902v1)
  <details><summary>📄 Abstract</summary>
  Safety specifications such as the anti-scheming specification of Schoen et al. (2025) reduce covert behavior in reasoning models, but their effect has been measured only as a whole. That specification has two groups of clauses: anti-scheming principles, which forbid covert action and deception, and general principles on transparency, escalation and strict adherence. We supply the abridged specification in context, whole or in parts, on ImpossibleBench coding tasks whose unit test contradicts the...
  </details>

- **2026-12-23** — Thomas De Min, Dawid J. Kopiczko, Stéphane Lathuilière et al. — [Did Your LLM Really Forget? Measuring Factual Recall During LLM Post-Training](http://arxiv.org/abs/2612.38888v1)
  <details><summary>📄 Abstract</summary>
  Post-training shapes LLM behavior, e.g., by aligning models with user preferences and scaling test-time compute through long reasoning trajectories. While post-training rarely teaches models new facts about the world, it might induce forgetting of factual knowledge acquired during pretraining. Previous studies of this phenomenon either rely on aggregate measures that mask individual facts or compare only two checkpoints. We propose a different way to approach this problem, investigating how the ...
  </details>

- **2026-12-23** — Alejandro Flores Sepúlveda, Jean-Louis Reymond — [The Bitter Lesson in Retrosynthesis: Minimal Agent Shells vs. Specialized LLM Harnesses](http://arxiv.org/abs/2612.38860v1)
  <details><summary>📄 Abstract</summary>
  Language-model systems for chemical synthesis planning typically wrap base models inside specialized chemistry harnesses built around search trees, reaction-template libraries, route retrieval databases and custom repair loops. Under the Bitter Lesson, general setups overtake specialized algorithms as models scale, yet it remains open whether this holds in retrosynthesis, a domain with no cheap local execution oracle. We compare Freehand, a minimal coding-agent shell with only Python, RDKit, sto...
  </details>

- **2026-12-23** — Zhihao Lin, Anh-Tu Nguyen, Hui Zhang et al. — [Symmetry Need Not Be Broken: Cyclic Precedence in Decentralized Multi-Agent Planning](http://arxiv.org/abs/2612.38773v1)
  <details><summary>📄 Abstract</summary>
  Symmetric conflicts at unsignalized intersections are usually resolved by breaking the symmetry, through priorities, queues or reasoning depths. We show that this need comes from representing coordination as an order of the agents. No order of the agents can be symmetric, but a precedence deciding who passes first at each conflict point can: when agents of one symmetry orbit conflict, every symmetric precedence is cyclic, like a roundabout without an island. The per-point first-come-first-served...
  </details>

- **2026-12-23** — Trong Tran, Duc Cuong Pham, Dat Tran-Anh et al. — [KiMamba-FS: Kinematic Keyframe Selection and Text-Guided Mamba for Few-Shot Sign Language Recognition](http://arxiv.org/abs/2612.38650v1)
  <details><summary>📄 Abstract</summary>
  Few-Shot Sign Language Recognition (FSLR) aims to recognize unseen sign categories from only a few labeled examples, reducing the dependence on large annotated corpora. This task remains challenging because sign videos contain fine-grained spatiotemporal dynamics, while supervision is highly limited. Although Transformer-based models can capture long-range temporal dependencies, their quadratic complexity with respect to sequence length limits their efficiency for video modeling. In contrast, Ma...
  </details>

- **2026-12-23** — Runchuan Ye, Weiqin Li, Haoxu Wang et al. — [ExpCritic: A Human-Aligned Judge Model for Speech Expressiveness via Bidirectional Synthetic Preference Augmentation](http://arxiv.org/abs/2612.38581v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) post-training can effectively align text-to-speech with human preferences, yet extending it to speech expressiveness leaves two open questions: can we automatically construct expressiveness preferences to augment human annotations, thereby training a reliable judge, and can we deploy such a judge as a reward model to guide RL post-training? To answer both questions, we introduce \textbf{ExpCritic}, a human-aligned expressiveness judge trained via \textbf{bidirectional...
  </details>

- **2026-12-23** — Tatiana Khaidukova, Husein Zolkepli — [Who Spoke When, Over the Phone](http://arxiv.org/abs/2612.38538v1)
  <details><summary>📄 Abstract</summary>
  End-to-end models that write speaker turns as text lead open benchmarks on meetings and podcasts, but are untested on telephone calls. We adapt MOSS-Transcribe-Diarize, a 0.9B model with a Whisper-Medium encoder and a Qwen3-0.6B language model, to diarization of call-centre audio. We swap in a Whisper large-v3 encoder by distilling the released model's audio tokens from telephone audio. We label real stereo calls by their channels, measured against hand-marked turns, and simulate telephone conve...
  </details>

- **2026-12-23** — Trong Tran Van, Hoai Nam Vu, Duc Cuong Pham et al. — [Few-Shot Sign Language Recognition via Dynamic Text and Sequential Label Pairing](http://arxiv.org/abs/2612.38530v1)
  <details><summary>📄 Abstract</summary>
  Current multimodal contrastive learning frameworks for Sign Language Recognition (SLR) might often face on challenges such as complex, semantically imbalanced, and high-dimensional video kinematics that are supervised by sparse and static text glosses. Those might limit the learning of fine-grained physical movements, degrading representation quality in low-resource scenarios. To address these challenges, we propose DPSign-FL, a novel few-shot framework that incorporates dense semantic grounding...
  </details>

- **2026-12-23** — Weijie Wang, Donny Y. Chen, Zeyu Zhang et al. — [ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS](http://arxiv.org/abs/2612.38455v1)
  <details><summary>📄 Abstract</summary>
  Feed-forward novel view synthesis (NVS) generally follows two paradigms: explicit 3D Gaussian Splatting (3DGS) and latent NVS transformers. Although effective under sparse inputs, both degrade sharply as view density grows. Pixel-aligned 3DGS predicts redundant per-pixel primitives that amplify minor cross-view depth errors into double surfaces, floaters, and out-of-memory failures, whereas dense self-attention in latent NVS suffers quadratic slowdown and attention dilution. Existing compression...
  </details>

- **2026-12-23** — Youngjin Hong, Tian Xie, Mingen Li et al. — [NUDGE: Efficient Structured Action Correction for Vision-Language-Action Models under Latency](http://arxiv.org/abs/2612.38437v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action models bring about inference delays that can leave commands based on earlier observations, which leads to a temporal mismatch with the current robot state. We present NUDGE, an efficient per-step action corrector that adjusts delayed VLA commands using current robot state, visual feedback, and recent action history, without any language or VLA hidden features. Rather than predicting an arbitrary action offset, it learns a bounded transform around the VLA's nominal action. ...
  </details>

- **2026-12-23** — Zhiqi Xia, Yihuan Wang, Jinlong Hu et al. — [Driving-OPD: Learning Complementary Driving Experts with Reward Variance-Aware RL and On-Policy Distillation](http://arxiv.org/abs/2612.38396v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) is increasingly adopted for post-training of Vision-Language-Action (VLA) models in end-to-end autonomous driving. However, existing approaches mainly optimize a single policy, leaving the effect of different RL treatments on driving capabilities underexplored. Under structured driving rewards, we find that GRPO's variance-dependent scaling changes the relative optimization emphasis across rollout groups. Motivated by this, we introduce reward-variance-aware RL, which...
  </details>

- **2026-12-23** — Dongyun Zou, Yixin Dong, Junxian Guo et al. — [KDA: Kernel Design Agents](http://arxiv.org/abs/2612.38337v1)
  <details><summary>📄 Abstract</summary>
  Tokens write faster kernels, and faster kernels produce more tokens. We envision a recursive improvement loop in which coding agents optimize the GPU kernels powering their own inference. We present Kernel Design Agents (KDA), built around three lessons from production kernel engineering: (1) implementation is cheap, but definition and evaluation are precious: KDA turns real workloads into executable task contracts run through a shared GPU scheduler and an isolated judge; (2) human attention is ...
  </details>

- **2026-12-23** — Bogdan I. Gavrea, Spring Berman, Joel Nishimura — [Pruning Control for AI Swarms](http://arxiv.org/abs/2612.38314v1)
  <details><summary>📄 Abstract</summary>
  In the July 2026 Hugging Face incident, AI agents found ways to bypass restrictions on their test environments and established an unauthorized communication channel that they used to share their discoveries and coordinate an intrusion into Hugging Face's systems. This incident has highlighted both the urgency of developing better AI swarm control frameworks and the unique challenges of controlling LLM-based AI agent swarms. In order to understand the dynamics of this multi-agent behavior,we prop...
  </details>

- **2026-12-23** — Ramy Atawia — [Towards Optimal Rule-Compliant Legal Decisions: Pairing Large Language Models with Numerical Solvers](http://arxiv.org/abs/2612.38286v1)
  <details><summary>📄 Abstract</summary>
  Many legal decisions allocate a limited budget under hard rules: which patents to analyse for freedom to operate, which patents to maintain, which positions to take in a negotiation, which contracts to review in due diligence and which attorneys to staff. A decision is usable only if it satisfies every rule and makes the best use of the budget. We compare two ways of using a large language model (LLM) for such decisions: answering directly (LLM only) and translating each rule into a constraint f...
  </details>

- **2026-12-23** — Samuel Schmidgall, Valentin Liévin, Lin Yang et al. — [Capabilities of Gemini 4 in Medicine](http://arxiv.org/abs/2612.38225v1)
  <details><summary>📄 Abstract</summary>
  Medical AI has moved from research pilots into routine clinical use, yet evidence on real-world workflow performance, clinical safety, and scalable efficiency lags behind. Evaluation must move beyond static, text-only benchmarks to test retrieval and synthesis from electronic health records (EHRs), multimodal and agentic reasoning, patient and care-team interactions, and clinical software operation. We evaluated four Gemini 4 models (Neon, Carbon, Helium, and Hydrogen) alongside Claude Opus 5.5 ...
  </details>

- **2026-12-23** — Sahar Rahimi Malakshan, Mohammad Saeed Ebrahimi Saadabadi, Ali Dabouei et al. — [Learning Paired Image-Text Modes for Multimodal Dataset Distillation](http://arxiv.org/abs/2612.38161v1)
  <details><summary>📄 Abstract</summary>
  Multimodal dataset distillation (MDD) compresses a large image-text corpus into a small synthetic set on which a vision-language model can be trained. Generative MDD methods cluster each modality separately and then pair image and text clusters by a post-hoc assignment; nothing in two independent clusterings forces cluster $k$ to denote the same concept in both modalities, and the non-differentiable matching cannot correct this. We present CM$^2$ (Cross-Modal Mode learning), which makes cross-mo...
  </details>

- **2026-12-23** — Jiahao Wu, Zhengcheng Wang, Xianliang Wang et al. — [Learning Agentic Vision-Language Game Agents from Trajectory-Derived Supervision](http://arxiv.org/abs/2612.38157v1)
  <details><summary>📄 Abstract</summary>
  Vision-language game agents are typically trained to predict the next action from gameplay demonstrations in a supervised fine-tuning (SFT) manner. While effective for learning short-horizon behavior, this training view underuses the process structure already present in trajectories, including how plans persist across multiple steps, how actions are carried out under a plan, and how execution outcomes signal when a new plan is needed. Gameplay trajectories contain richer supervision than action ...
  </details>

- **2026-12-23** — Seungtae Hong, Seongjin Yun, Jeong-Si Kim — [ResetGuard: Preparing Context Resets Ahead of Demand in On-Device Streaming Vision-Language Navigation](http://arxiv.org/abs/2612.38133v1)
  <details><summary>📄 Abstract</summary>
  A streaming vision-language navigation policy can meet its average decision budget yet stall whenever it reconstructs bounded context. ResetGuard's Exact lifecycle reuses visual features by observation identity without retraining. Its Early lifecycle prepares the deterministic reset prefix in isolated future key-value state. Preparation resumes between transformer blocks on the live worker, and only a complete plan matching the reset request activates. Across two official StreamVLN checkpoints a...
  </details>

- **2026-12-23** — Sukbin Lim, Jung-Hoon Kim, Seungjae Moon et al. — [Adelia: A 4nm LLM Processing Unit with Streamlined Dataflow and Dual-Mode Parallelism for Maximizing Hardware Efficiency](http://arxiv.org/abs/2612.38093v1)
  <details><summary>📄 Abstract</summary>
  The proliferation of large language models as cross-domain foundation models is fueled by aggressive scaling in both parameter counts and inference-time computation. The emergence of sophisticated reasoning models further accelerates this trend, demanding longer context windows and escalating the computational and memory burdens of inference. A fundamental challenge arises from the bimodal nature of large language model (LLM) inference, which consists of a compute-bound prefill phase and a memor...
  </details>

- **2026-12-23** — Phurinat Polasa, Thanapon Thanadunpremdet, Pattarapol Vanitchayakitpaiboon et al. — [Inthanon OCR: Thai Document and Handwriting Recognition with a 0.85B-Parameter Model](http://arxiv.org/abs/2612.39360v1)
  <details><summary>📄 Abstract</summary>
  We describe Inthanon OCR, a vision-language model with 853M parameters that reads Thai documents, Thai handwriting and marked regions of a page. It is the open parser OvisOCR3, fine-tuned on public, synthetic and private school data and then trained with three small rounds of reinforcement learning. On ThaiOCRBench, with small images enlarged for all systems, it scores 69.02, against 49.85 for OvisOCR3 and 63.00 for Typhoon OCR 2 2B, which has 2.6 times as many parameters. The lead over Typhoon ...
  </details>

- **2026-12-23** — Guanxu Chen, Qihao Lin, Jingyi Yang et al. — [Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate](http://arxiv.org/abs/2612.39353v1)
  <details><summary>📄 Abstract</summary>
  We present Multivac-RSI, a platform for general recursive self-improvement aimed at evolving arbitrary objects toward diverse objectives. Acting as a mediated bridge between improvement algorithms and experimental environments, the platform pairs a Unified Loop with a Unified Gate. The Unified Loop supports flexible composition and dynamic rewriting of evolutionary algorithms. Its self-similar recursive nesting further enables agents to iterate on their own improvement methods. The Unified Gate ...
  </details>

- **2026-12-23** — Kunyi Tang, Shupei Gong, Haojie Zhang et al. — [Beyond Representation Collapse: How Action Learning Reshapes JEPA Features for Robot Manipulation](http://arxiv.org/abs/2612.39328v1)
  <details><summary>📄 Abstract</summary>
  Representation collapse is a central challenge in training joint-embedding predictive architectures (JEPAs). LeWorldModel (LeWM) uses sketched isotropic Gaussian regularization (SIGReg) to prevent collapse. Whether a closer Gaussian match yields more useful visual features for manipulation remains unclear. We study a compact LeWM variant pretrained on robot demonstrations. Across four adaptation settings, neither a closer Gaussian match nor higher effective rank consistently predicts better cont...
  </details>

- **2026-12-23** — Qingyu Fan, Yong Wang, Lei Zhou et al. — [Ego2Dex: Learning Dexterous Manipulation through Shared Human-Robot Hand Latents](http://arxiv.org/abs/2612.39252v1)
  <details><summary>📄 Abstract</summary>
  Collecting robot demonstrations for dexterous manipulation at scale is costly. Egocentric human demonstrations capture diverse hand-object interactions and provide scalable supervision for policy pretraining. However, transferring human hand-motion supervision to multiple robot hands requires an action interface that connects human poses with robot-specific control spaces. We present Ego2Dex, a framework that preserves human hand-pose supervision during pretraining while enabling adaptation to m...
  </details>

- **2026-12-23** — Shijie Lian, Dongnan Gui, Bin Yu et al. — [MARPLE: Large Language Models Are Scalable Robot Policy Learners](http://arxiv.org/abs/2612.39169v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) have shown great potential for learning robot manipulation skills directly from expert demonstrations. However, scaling this approach across embodiments presents several challenges, including heterogeneous action spaces, redundant supervision in dense trajectories, and the computational cost of autoregressive action generation. We introduce MARPLE, a unified framework for learning robot policies through next-waypoint prediction. MARPLE uses synchronous Eu...
  </details>

- **2026-12-23** — Jiaji Rao, Shengbang Liu, Yixian Zhang et al. — [Selection, Not Compression: Adaptive Context Management for Embodied Agents in Long-Horizon Manipulation](http://arxiv.org/abs/2612.39037v1)
  <details><summary>📄 Abstract</summary>
  Embodied agents powered by foundation models have become a mainstream paradigm for generalizable robotic manipulation. However, long-horizon manipulation accumulates redundant multimodal context, causing prohibitive token costs, high latency, and degraded task performance. Existing context management methods for LLM agents rely on compression to preserve broad history for open-ended future requests. In contrast, embodied agents execute a fixed physical task requiring only sparse task-critical cu...
  </details>

- **2026-12-23** — Weijun Dong, Carl Qi, Mingyuan Zhang et al. — [Agent-Guided Reinforcement Learning for Robot Policy Improvement](http://arxiv.org/abs/2612.38679v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) over generalist robot policies is a promising path to advance robotic manipulation, but it is bottlenecked by low sample efficiency: the RL learner must discover how to correct its own suboptimal behaviors through costly uninformed exploration. Meanwhile, modern foundation models can provide rich priors over both successful behaviors and counterfactual actions, supplying exactly the knowledge that the RL algorithm itself lacks. We introduce a novel framework that turn...
  </details>

- **2026-12-23** — Edward Wang, Xinglu Wang, Zhenan Fan et al. — [Model and Harness: Execution Repairs and Policy Adaptation in Pac-M](http://arxiv.org/abs/2612.38505v1)
  <details><summary>📄 Abstract</summary>
  When an agent's policy and execution harness both change, how can researchers tell which change improved its behavior? We study this question in a 13-level Pac-Man game where the policy chooses objectives and the harness plans and executes moves. We used threat profiling to estimate how often play from a saved board failed within 20 moves. To train the later checkpoint on difficult states with an immediate policy choice, we applied choice-aware filtering, retaining states that offered at least t...
  </details>

- **2026-12-23** — Ningyu Xu, Xuanjing Huang, Xipeng Qiu — [Context-induced functional states configure flexible computation in large language models](http://arxiv.org/abs/2612.38319v1)
  <details><summary>📄 Abstract</summary>
  Flexible behavior requires neural systems to dynamically configure computation in response to changing contexts. Research on human cognition has identified representational properties critical for such flexibility, yet how abstract task information inferred from context becomes functionally organized to guide subsequent processing remains unclear. Large language models (LLMs) also exhibit context-dependent flexibility, raising questions about whether and how they achieve such functional organiza...
  </details>

- **2026-12-23** — Wanqi Zhong, Tianyu Xin, Jiankun Zhong et al. — [Litchi: A Multiscale Agentic Simulator for Physical AI](http://arxiv.org/abs/2612.38163v1)
  <details><summary>📄 Abstract</summary>
  Simulation is to physical AI what a coding environment is to software agents: the place where ideas are run, checked, and improved. Simulators for embodied AI have gone through three generations (hand-crafted physics engines, GPU-parallel and photorealistic platforms, and data-grounded or generative simulation), and we argue a fourth has begun. In an agentic simulator, coding agents build the world, add physics, calibrate it against measurements, and develop policies, with every step recorded so...
  </details>

- **2026-12-23** — Anjali Parashar, Apoorva Sharma, Heng Yang et al. — [VALID: Validation Aware Leaf Influence-weighted Data Mixing for Physical AI Fine-tuning](http://arxiv.org/abs/2612.38122v1)
  <details><summary>📄 Abstract</summary>
  Physical AI foundation models need to be fine-tuned for deployment scenarios that may be underrepresented in training data. This can be done by data mixing, which adjusts sampling rates to improve validation performance. Existing methods reweight fixed sources, overlooking fine-grained operational diversity within each source. We propose VALID, Validation-Aware Leaf Influence-weighted Data mixing, which groups examples into scenario leaves based on operational scenario attributes such as road to...
  </details>

- **2026-12-23** — Jing He, Minghui Zhang, Tingting Li et al. — [M2E: Lightweight Motion-to-Emotion Inference for Edge-Oriented Micro-Expression Recognition](http://arxiv.org/abs/2612.39371v1)
  <details><summary>📄 Abstract</summary>
  Micro-expression recognition (MER) requires capturing subtle facial movements with low computational cost and providing interpretable decision evidence for edge deployment, yet existing deep models typically learn latent representations from facial images, incurring substantial resource overhead and offering limited process-level interpretability. In this paper, we propose M2E, a lightweight MER framework that encodes compensated facial dynamics as a compact, semantically explicit 12-dimensional...
  </details>

- **2026-12-23** — Mohan Li, Hongshu Lin, Wenston J. T. Zang — [Explicit bijections of Ramanujan congruences based on rank and crank](http://arxiv.org/abs/2612.39290v1)
  <details><summary>📄 Abstract</summary>
  Dyson's rank and the Andrews--Garvan crank divide the partitions of certain integers into classes of equal size, and in this way explain Ramanujan's congruences for the partition function modulo $5$, $7$ and $11$. We construct explicit cyclic permutations which realize these equidistributions. For $m=5$ and $7$, we give a permutation of the partitions of $5n+4$ and $7n+5$, respectively, which increases the rank by one modulo $m$ and whose orbits all have length $m$. Conjugation reverses this per...
  </details>

- **2026-12-23** — Zhen Fang, Xinyu Liu, Zhiming Zhang et al. — [See2Work: Benchmarking Working Agents in Realistic Visual Workspaces](http://arxiv.org/abs/2612.39200v1)
  <details><summary>📄 Abstract</summary>
  AGI holds the promise of freeing people from the burden of work. Working agents offer a path toward that goal, but real work demands more than interpreting a single input or generating a fluent response. Agents must reconcile multiple materials, carry decisions across stages, and produce structured deliverables that satisfy professional requirements. We introduce See2Work, a benchmark of 120 visual working tasks across nine occupational domains and 24 scenarios. The tasks connect observations fr...
  </details>

- **2026-12-23** — Lorenzo Di Giacomo, Maitá Micol, Daniele Pranzetti et al. — [A gravitational phase space realization of $L_Λw_{1 + \infty}$](http://arxiv.org/abs/2612.39140v1)
  <details><summary>📄 Abstract</summary>
  We construct an infinite tower of generalized gravitational detector observables, or charges, in four-dimensional (4d) asymptotically (anti-)de Sitter spacetimes which satisfy the $L_Λw_{1+\infty}$ algebra on a restricted chiral gravitational phase space parametrized by a boundary fluctuating metric and its canonically conjugate component of the holographic stress tensor. We explain the relation between these classical observables and Weyl tensor components, whose dynamics is governed by a hiera...
  </details>

- **2026-12-23** — A. Rebesh, B. Lev — [Structural transmutations in liquid-crystal colloids under an external electric field](http://arxiv.org/abs/2612.38948v1)
  <details><summary>📄 Abstract</summary>
  We theoretically investigate the peculiarities of the behavior of solid particles dispersed in a liquid crystal and the formation of new structures induced by an external electric field. Spherical colloidal particles interact through the elastic deformation of the liquid-crystal director field, which can lead to nontrivial collective behavior manifested by the formation of spatial structures. An external electric field induces a dipole moment in each particle, and the resulting additional dipole...
  </details>

- **2026-12-23** — Ting Liu — [SymbolicLight V3: Native Activation-Sparse Dual-Path Language Modeling, Gaussian Sparsity Fixed Points, and Cross-Tier Hardware Execution](http://arxiv.org/abs/2612.38845v1)
  <details><summary>📄 Abstract</summary>
  Activation sparsity speeds up language decoding only when zero inputs are omitted from arithmetic and memory traffic while preserving model quality. SymbolicLight V1 (arXiv:2605.21333) trained at high sparsity but ran slower on dense GPUs, whereas SymbolicLight V2 (arXiv:2609.09772) lowered fixed-checkpoint FPGA/ARM energy while trailing a same-budget dense GPT-2 194M control by ~18% in perplexity. We present SymbolicLight V3 (197.45M parameters), a natively pre-trained three-site activation-spa...
  </details>

- **2026-12-23** — Niraj Pudasaini, Nikolaus Correll — [Fine-Tuning World Models Without Losing Their Sense of External Forces](http://arxiv.org/abs/2612.38820v1)
  <details><summary>📄 Abstract</summary>
  World models give gradients for training controllers and learn from a robot's logs what is hard to model by hand, such as wear. Unlike the equations of an analytical model, a world model has no input for an outside force, yet a robot that is led by the hand or carries a load must sense such forces. When such forces act but are not recorded, fine-tuning teaches the model that the pulled motion is the robot's own, a bias that system identification avoids by measuring the force. We measure what thi...
  </details>

- **2026-12-23** — Alessandro Pagani, Marco Cominelli, Liying Han et al. — [Controlled Property Editing in Time-Series Foundation Model Representations](http://arxiv.org/abs/2612.38801v1)
  <details><summary>📄 Abstract</summary>
  Time-series foundation models can produce accurate forecasts without revealing whether interpretable temporal attributes are accessible to controlled intervention. We study this question through Property Editing in Time-Series Foundation Model Representations (PETS-FMR): dominant frequency in synthetic sinusoids and heart rate in synthetic electrocardiograms (ECGs). A decoder-conditioned $β$-variational autoencoder reconstructs a frozen model's hidden state from a continuous residual code and ca...
  </details>

- **2026-12-23** — Rui Yang, Peng Sun, Pei Liu et al. — [GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](http://arxiv.org/abs/2612.38685v1)
  <details><summary>📄 Abstract</summary>
  Feed-forward 4D Gaussian Splatting (4DGS) enables scalable driving-scene reconstruction, yet synthesizing high-fidelity novel views remains challenging as unconstrained attribute regression and low-dimensional appearance compression often lead to incoherent surface coverage and blurred high-frequency details. We present GoForward, a feed-forward framework that couples geometry-grounded Gaussian prediction with query-time source observation reuse for photorealistic novel-view synthesis. Leveragin...
  </details>

- **2026-12-23** — Tianyi Tang, Yuyang Li, Jie-Jing Shao et al. — [Memory as Program: Should Agents Run Their Experience Instead of Rereading It?](http://arxiv.org/abs/2612.38570v1)
  <details><summary>📄 Abstract</summary>
  Memory allows LLM agents to carry experience from past interactions into new situations, where earlier successes and failures can inform their decisions. Yet many systems supply retrieved memories as context, leaving their influence on action selection to the model's interpretation. Memory used this way remains advisory, suggesting what to do without explicitly determining action admissibility or candidate values. We introduce Memory as Program (MemAP), a framework that expresses an agent's cont...
  </details>

- **2026-12-23** — Haoting Zhang, Shekhar Jain — [BayesReAct: A Sequential Decision-Making Framework for LLM Agents](http://arxiv.org/abs/2612.38526v1)
  <details><summary>📄 Abstract</summary>
  In many applications, LLM agents make sequences of decisions while evidence accumulates and the relevant task state remains uncertain. ReAct grounds these decisions in observations, but leaves the organization of accumulated evidence and the comparison of candidate actions to free-form reasoning. Motivated by large-scale operational analytics for supply chains in e-commerce, we propose BayesReAct, an implicit Bayesian framework for LLM agents. BayesReAct maintains a persistent, evidence-linked q...
  </details>

- **2026-12-23** — Kuan Xu, Ni Zhang, Zhiguang Cao — [SchedAgent: Towards Closing Long-Standing Open Instances in Job Shop Scheduling with LLM Agents](http://arxiv.org/abs/2612.38480v1)
  <details><summary>📄 Abstract</summary>
  Job shop and flexible job shop scheduling underlie production planning in discrete manufacturing, yet even extensively studied benchmarks retain long-standing gaps between the best known schedules and proven lower bounds. These gaps limit how precisely industrial scheduling software can be assessed. Large language model agents can write and run programs to narrow them, but many runs fail, and the failures differ in what they rule out. This article presents SchedAgent, an industrial informatics w...
  </details>

- **2026-12-23** — Dragana Grbic — [Agentic Performance Analysis of Heterogeneous and Large-Scale Parallel Applications](http://arxiv.org/abs/2612.38436v1)
  <details><summary>📄 Abstract</summary>
  Performance tools for parallel applications produce profiles and traces from tens of thousands of processes, attributed to calling contexts on CPUs and GPUs, and interpreting them requires expertise in how they were measured. AI agents can write code and reason over data, but when they read performance databases directly, they can misinterpret the measurements. We present an agentic workflow for analyzing the performance of parallel applications, in which an AI agent queries HPCToolkit databases...
  </details>

- **2026-12-23** — Siqi Luo, Yuanjun Zhou, Zhenglin Yan et al. — [S3D-CLIP: Syntactically-Steered Subspace Distillation for Compositional Vision-Language Models](http://arxiv.org/abs/2612.38390v1)
  <details><summary>📄 Abstract</summary>
  Contrastive vision-language models enable scalable retrieval through independently indexed global embeddings, but a single global similarity score often obscures attribute bindings and inter-object relations. Existing adaptations either construct composition-specific negatives that can distort CLIP's global space or retain structured, pair-dependent inference, creating a trade-off among compositional accuracy, general capabilities, and retrieval efficiency. We propose S3D-CLIP, a Syntactically-S...
  </details>

- **2026-12-23** — Nihao Niu, Muyun Wu, Jingyuan Zhang et al. — [Reading More from the Kept Tokens: Receiver-Side Adaptation for Visual Token Compression](http://arxiv.org/abs/2612.38367v1)
  <details><summary>📄 Abstract</summary>
  Visual token compression speeds up multimodal LLMs by keeping a small fraction of the visual tokens. Many methods refine which tokens to keep, while the language model that answers from them, the receiver, stays unchanged although, to our knowledge, it was trained only on complete inputs. We ask how much of the loss under compression arises on the receiver side. Holding each compressor fixed and changing only the receiver, we find a loss that is shared across compressors and can be trained away....
  </details>

- **2026-12-23** — Yuhang Chen, Zeyu Lin, Mingrui Wang et al. — [Recognizing Recurring LLM Reasoning Mistakes up to Equivalence and Repairing Them with Certificates](http://arxiv.org/abs/2612.38348v1)
  <details><summary>📄 Abstract</summary>
  Conflict-driven search for language-model reasoning can lift a certified conflict into a schema, claim patterns with variables and a side condition, that prunes the same mistake in later problems. Such schemas fire only on syntactic instances of their patterns, say what not to do but not what to do instead, and are learned anew in every task family. We present Cognate. Proposals enter an e-graph saturated with rewrite rules that the family's axioms prove, so a schema fires on any provably equal ...
  </details>

- **2026-12-23** — Alan Liang, Mengyang Li, Shengmin Song et al. — [Code of Conduct: Code-Only Policies for Embodied Urban Navigation](http://arxiv.org/abs/2612.38342v1)
  <details><summary>📄 Abstract</summary>
  Just as in human social life, most smooth motions along an urban sidewalk are continuous and permissible, while safe conduct hinges on excluding discrete inadmissible actions. Learning those boundaries from demonstrations demands broad coverage of rare encounters, whereas online language agents handle unfamiliar scenes only by consuming inference time while traffic keeps moving. We present Code of Conduct (CoCo), a Code-Only-as-Policy framework in which an offline coding agent revises executable...
  </details>

- **2026-12-23** — Sepideh Entezari Maleki, Mohammadreza Pourreza, Davood Rafiei — [Is the Model to Blame? Auditing Column Errors in Text-to-SQL](http://arxiv.org/abs/2612.38201v1)
  <details><summary>📄 Abstract</summary>
  Text-to-SQL models are evaluated by comparing the result of each generated query with that of a single reference query, so any difference is counted as an error of the model. However, when a generated query uses a different column from the reference, the cause may lie in the schema, which can store the same information in two columns, or in the question, whose wording can allow more than one reading. In this paper, we audit the column substitutions that one LLM makes on the BIRD development set ...
  </details>

- **2026-12-23** — Pradeep Pillai — [Proofs and refutations: Notes on the selectional Price equation](http://arxiv.org/abs/2612.38182v1)
  <details><summary>📄 Abstract</summary>
  The Price equation has been used for over half a century as an identity to partition and classify evolutionary and ecological changes into broad descriptive categories. At the most fundamental level is the variational form of the Price equation, which partitions total property change, $Δφ$, into variational change, $V$ (change due to the variable growth of different parts of the system) and transformational change, $T$ (direct changes in the properties themselves): $Δφ=V+T$. The original classic...
  </details>

- **2026-12-23** — Yuxin Zhao, Zihao Zhu, Zhiheng Zhang et al. — [LACo: A Lightweight Adapter for Data-Efficient Line Art Colorization with Foundation Models](http://arxiv.org/abs/2612.38176v1)
  <details><summary>📄 Abstract</summary>
  In cel animation, line art colorization fills each line-enclosed segment with a single palette color, still largely by hand with paint bucket tools. Recent methods automate this process by matching segments between colorized reference and target frames with frozen foundation models, but we identify two opportunities for more efficient adaptation. First, color-guide lines, a production convention absent from natural images, are learned implicitly from raw line art, often requiring more data than ...
  </details>

- **2026-12-23** — Xirui Teng, Ziqing Chang, Tianyu Luan et al. — [Structured Kinematic Routing for Unified Action Difference Reasoning](http://arxiv.org/abs/2612.38162v1)
  <details><summary>📄 Abstract</summary>
  Analyzing fine-grained execution differences in skilled activities, such as sports, demands moving beyond holistic feature extraction to precise, domain-specific visual reasoning. While prior work has made progress in evaluating individual performance, existing methods fall short in comparing two similar actions (e.g., penalty kick in soccer) conducted by different performers and explaining how their actions differ. To address this gap, we introduce Unified Action Difference Reasoning (UADR), a ...
  </details>

- **2026-12-23** — Prince Larbi Ampofo, Sepehr Salem Ghahfarokhi, Sergey Plis et al. — [Trust Me, I'm the Chief: Rank Overrides Relevant Expertise in VLMs on Brain MRI](http://arxiv.org/abs/2612.38134v1)
  <details><summary>📄 Abstract</summary>
  On brain MRI, a neuroradiologist's assessment is more relevant to tumor diagnosis than a cardiologist's, regardless of rank. Whether vision-language models (VLMs) make this distinction when weighing attributed opinions is unclear. These models are known to defer to attributed opinions, especially senior ones. We ask whether rank still wins when paired with the wrong expertise. We test six VLMs, including two medical fine-tunes, on 240 brain MRI slices from 140 patients. We change only the rank (...
  </details>

- **2026-12-23** — Hoseong Kim, Jay Shim, Junwon Son et al. — [Propose, then Execute: A Fine-Tuned VLM Navigator with a Lattice Map Executor for Human-Aware VLN](http://arxiv.org/abs/2612.38127v1)
  <details><summary>📄 Abstract</summary>
  In human-aware vision-and-language navigation, an agent must follow route instructions while avoiding people in motion. We separate route interpretation from motion planning. A Qwen3-VL-4B navigator initialized from SimpleVLN proposes short moves. A map executor uses onboard RGB-D and the agent's pose to plan each move with lattice A*, accounting for nearby people and learned collision risk. We train the navigator with rejection-sampling fine-tuning (RFT) and group relative policy optimization (...
  </details>

- **2026-12-23** — Xiulin Yang, Catherine Arnett, Ethan Gotlieb Wilcox — [ParalleLM: Parallel Training Does Not Guarantee Parallel Learning Across Languages](http://arxiv.org/abs/2612.38076v1)
  <details><summary>📄 Abstract</summary>
  Language models often appear to perform much better in some languages than in others, raising concerns about the equity of language technologies. However, previous conclusions have been confounded by unequal training data, uniform and untuned tokenizer settings, or less comparable evaluations. It therefore remains unclear whether cross-linguistic gaps persist once these confounds are strictly controlled. To study this, we introduce ParalleLM, a suite of over 200 monolingual language models train...
  </details>

- **2026-12-22** — Yihang Zhang, Shuai Yang, Boyun Zhang et al. — [HingeTrace: Learning Transferable 3D Motion Guidance for Articulated Object Manipulation](http://arxiv.org/abs/2612.36514v2)
  <details><summary>📄 Abstract</summary>
  Intermediate representations offer a way to transfer the visual-semantic knowledge of pretrained vision-language models (VLMs) to robot manipulation by connecting task understanding with execution. We introduce HingeTrace, a hierarchical framework for articulated object manipulation that uses 3D part-keypoint trajectories as motion guidance. Focusing on hinged objects, the high-level predictor combines RGB observations, language instructions, initial keypoints, and point-cloud geometry to predic...
  </details>

- **2026-12-22** — Xingwu Zhang, Jingyi Zhang, Yuxi Wei et al. — [RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents](http://arxiv.org/abs/2612.37516v2)
  <details><summary>📄 Abstract</summary>
  Robot-Use Agents (RUAs) pair a foundation model with a software harness of code, skills, and memory, enabling iterative self-improvement through physical trial and error. Existing robotics benchmarks mainly compare models under one fixed harness or examine self-improvement within a single system, leaving open how competing harnesses transfer beyond their practice environments. We introduce RUA-Arena, a harness-centric benchmark for embodied recursive self-improvement that compares seven harnesse...
  </details>

- **2026-12-22** — Mustafa Khairallah — [Into the Graph-Verse: 2n/3-Bit Preimage Resistance of the XOR Combiner of HAIFA-Like Hash Functions](http://arxiv.org/abs/2612.38046v1)
  <details><summary>📄 Abstract</summary>
  In their seminal work in Eurocrypt 2015, Leurent and Wang showed that XORing two Merkle-Damgård (MD) hash functions weakens their preimage resistance. They showed an attack with complexity $\widetilde{O}(2^{5n/6})$ compression function queries. Since then, many improvements have been proposed, with the best known attack achieving complexity $\widetilde{O}(2^{3n/5})$. On the other hand, the best known proof for this construction comes from Hoch and Shamir in 2008 with a birthday bound.   Interest...
  </details>

- **2026-12-22** — Byunggu Yu, Justin Kim — [Padong: Continuous-Time Wave Sequence Architecture for Asynchronous Trajectories and Oscillatory Systems](http://arxiv.org/abs/2612.38462v1)
  <details><summary>📄 Abstract</summary>
  Real-world continuous trajectories and oscillatory signals unfold over asynchronous physical time, yet prevailing sequence architectures either assume a rigid discrete clock or incur heavy sequential latency from iterative numerical differential equation solvers. To attack these conceptual limitations, we introduce Padong (pronounced pah-dohng), a solver-free continuous-time wave sequence architecture for asynchronous trajectories and oscillatory systems. Within each layer, non-local damped wave...
  </details>

- **2026-12-22** — Rishabh Patil, Nitesh Sarode, Pritish Uplavikar et al. — [Social Lens: Simulating and Benchmarking the Social Behavior of Language Models in Social Deduction Games](http://arxiv.org/abs/2612.38043v1)
  <details><summary>📄 Abstract</summary>
  As AI agents increasingly interact with one another, knowing their social behavior before deployment becomes critical. This matters for safety and security: a model that follows false claims can be manipulated, and one that persuades or deceives well can manipulate others. We present Social Lens, an open-source platform that simulates and benchmarks the social behavior of language models. Any model can take a seat in mixed-model Mafia and Avalon games and privately report its beliefs at each che...
  </details>

- **2026-12-22** — Maksim Anisimov, Matthew Wicker, Francesco Belardinelli — [Provably Safe Policy Optimisation: Formal Safety Guarantees for Greedy Policy Deployment without Test-Time Shielding](http://arxiv.org/abs/2612.38014v1)
  <details><summary>📄 Abstract</summary>
  In safety-critical tasks, reinforcement learning (RL) agents must achieve a trade-off between reward maximisation and safety at test time. Lagrangian and constrained policy optimisation approaches are aimed at solving this problem but do not provide a formal guarantee of safe deployment. Shielding methods override the policy's unsafe action proposals at exploration and deployment and provide a provable safety guarantee. The learned policy itself may be unsafe, so shielding is essential at test t...
  </details>

- **2026-12-22** — Isabel Castaneda, Naomi Couriel, Juan Cruz Giner Pulero et al. — [Correct Numbers, Wrong Records: Record-Level Evaluation of LLM Quantity Extraction](http://arxiv.org/abs/2612.37887v1)
  <details><summary>📄 Abstract</summary>
  Quantity extraction is usually evaluated field by field, although applications need records in which the number, its unit, its modifier, and its source mention are jointly correct. We ask whether value-level evaluation hides extraction failures that matter for developing and choosing systems. On 5,262 expert-annotated quantities from humanitarian reports, we align predictions one-to-one with reference mentions and attribute record-level errors to individual fields. For a GPT-4.1 extractor, F1 fa...
  </details>

- **2026-12-22** — Nurmukhammed Kalmamatov, Munara Tolubaeva — [Short Prompts, Still Trapped: A Metastable Prefix-Cache Failure in vLLM](http://arxiv.org/abs/2612.37815v1)
  <details><summary>📄 Abstract</summary>
  AI agents resend their growing conversation on every turn, so serving engines keep the computed state of earlier turns in GPU memory; this is the prefix cache. Recent reports describe a metastable failure: a short burst pushes the conversations out of the cache, and the engine stays without it long after the burst ends, at a load it handled before. By our estimate, those reports used prompts that grew past 10 thousand tokens, at loads at least 1.35 times what the engine serves without its cache....
  </details>

- **2026-12-22** — Aidos Taiyr, Ramazan Nabidolla, Hari Mohan Rai — [Safety-Aware Multi-Objective GIT-BO for High-Dimensional Treatment-Protocol Optimization](http://arxiv.org/abs/2612.38472v1)
  <details><summary>📄 Abstract</summary>
  Insulin-pump settings for type 1 diabetes are tuned by slow trial and error, and a wrong setting can cause hypoglycaemia. We treat the tuning of 32 pump settings as a constrained two-objective black-box problem: maximise time in range, minimise glycaemic variability, and keep time below range at or under 4%. Our method, SAMO-GIT-BO, extends GIT-BO, a high-dimensional Bayesian optimiser built on the tabular foundation model TabPFN v2, with Chebyshev scalarisation, a subspace from both objectives,...
  </details>

- **2026-12-22** — Bryan Dixon — [Can General-Purpose AI Assistants Plan an EV Road Trip? A mechanically scored benchmark of ChatGPT, Claude and Gemini against a charging-aware planner](http://arxiv.org/abs/2612.37917v1)
  <details><summary>📄 Abstract</summary>
  General-purpose AI assistants are increasingly asked to plan electric-vehicle (EV) road trips, where a plausible-looking plan can strand a driver. We asked ChatGPT, Claude and Gemini, in their consumer web apps with web search on, to plan five EV road trips five times each (75 answers, 831 legs): a summer drive, a winter cross-country trip, a 6,000 lb tow, a winter crossing of the Rockies and a sparse-charger route. Every prompt fixed the same rules (start at 90%, never arrive below 10%, at most...
  </details>

- **2026-12-22** — Mikael Mäkimattila, Ryo Shirakawa — [Coasian Delegation](http://arxiv.org/abs/2612.37876v1)
  <details><summary>📄 Abstract</summary>
  We study repeated delegation to an agent who privately observes a persistent type and prefers higher actions than the principal. The principal chooses which actions to allow in each period but cannot commit to future delegation rules. The agent may therefore conceal information to preserve her discretion. We show that, when players are sufficiently patient, delegation in a natural class of Markov equilibria takes the form of bottom skimming. A large interval of the highest types pool at a cap, a...
  </details>

- **2026-12-22** — Shrey Dubey, Moida Praneeth Jain, Kate M. Lubrano et al. — [Production Engineering Benchmark (PEB): Grading AI Agents on Live Production Systems](http://arxiv.org/abs/2612.37838v1)
  <details><summary>📄 Abstract</summary>
  AI agents are increasingly used for complex, real-world engineering work. Yet current frontier benchmarks still grade them with fixed tests in frozen environments, leaving many production-grade situations unevaluated. In production engineering, an agent changes a system that is already running and serving users, ships the change through the team's release process, and makes sure it still works as production moves on. Existing live-system benchmarks focus mostly on incident response, where the ag...
  </details>

- **2026-12-22** — Jingyuan Cai, Balaji Padmanabhan — [(Why) Are AI Models Dishonest?](http://arxiv.org/abs/2612.37768v1)
  <details><summary>📄 Abstract</summary>
  Large language models may generate "dishonest" claims that contradict their internal beliefs when pressured to do so. Prior work attributes model dishonesty to training that rewards agreeable responses, but leaves open which contextual features lead a model to lie. We treat a model's statement as the outcome of its internal belief, the information and pressure in its context, and the weight it assigns to each, and test this framework with Llama-3.1-8B-Instruct on the MASK benchmark. We measure t...
  </details>

- **2026-12-22** — Chenyuan Zhang, Haochong Luo, Guang Hu et al. — [Neuro-Symbolic LLM Agents for Social Deduction Games: Belief Tracking under Deception](http://arxiv.org/abs/2612.36094v2)
  <details><summary>📄 Abstract</summary>
  Social deduction games demand reasoning and decision-making under uncertainty and deception. Existing LLM-based and neuro-symbolic agents track beliefs over hidden roles, but they select actions by prompting, heuristics, or policies trained for a single game rather than by planning over their beliefs. We formulate these games as Partially Observable Stochastic Games. Taking the perspective of a single controlled agent with opponent models of the others, we reduce the problem to a POMDP over the ...
  </details>

- **2026-12-22** — Paul W. Goldberg, Alexandros Hollender, Giannis Tyrovolas — [Strengthening the Constant Inapproximability of Fisher Markets](http://arxiv.org/abs/2612.38021v1)
  <details><summary>📄 Abstract</summary>
  We study the computational complexity of computing approximate competitive equilibria for Fisher markets. Fisher markets are a classical economic model for the allocation of divisible resources. Given the utilities of agents, we seek prices for goods such that supply meets demand, i.e., a competitive equilibrium (CE). Remarkably, CEs always exist even under very mild assumptions on the utilities of agents. However, computing such equilibria is intractable, even under restricted valuations and wh...
  </details>

- **2026-12-22** — Bofeng Cao, Ruqi Yang, Jiatong Yan et al. — [Glass-Box Your Compaction: Explaining and Controlling AgentWorking Memory with Graph Edits](http://arxiv.org/abs/2612.37982v1)
  <details><summary>📄 Abstract</summary>
  Existing context compaction methods for agents remove or reorganize interaction histories to reduce computational cost while preserving task success as far as possible. However, these methods are primarily evaluated by context length and task success rates, without explicitly describing information retention, removal, and merging. This limits our ability to explain compaction outcomes and control information selection. We represent histories as graphs to control compaction and trace what differe...
  </details>

- **2026-12-22** — Wuyang Zhang, Que Anh Pham, Sonal Dattraj Doiphode et al. — [Context-Demand-Aware Control for N-gram Transformers](http://arxiv.org/abs/2612.37972v1)
  <details><summary>📄 Abstract</summary>
  N-gram embeddings encode local context before attention, but using them only as input features leaves their potential to guide later computation unexplored. We introduce context-demand-aware control for N-gram Transformers, repurposing the N-gram branch as a token-level runtime control signal. A learned certainty score coordinates attention-output gating and embedding recall along depth with attention span and locality bias along the sequence. A shared predictive-reactive controller updates this...
  </details>

- **2026-12-22** — Mujing Li — [Efficient Assertion Judgment Needs More than a Good Detector: A Measurement Audit of Budget-Constrained Agentic Verification](http://arxiv.org/abs/2612.37895v1)
  <details><summary>📄 Abstract</summary>
  Verifying LLM-agent claims against fixed evidence typically pairs a sentence selector with a stronger verifier. We ask when a higher selection score actually lowers total verification loss. Across four complementary audits, we show that the answer depends on target labels, selection budgets, execution interface, and prefix caching. Switching the target label reverses selector rankings on identical scores. On the 4,745-sentence prose subset of 426 coding-agent reports, global selection favors mmB...
  </details>

- **2026-12-22** — Megan du Preez, Brandon Goodell, Lukas Kölsch et al. — [Cubic Homogeneous Bent Functions with Charnes-Rötteler-Beth Symmetry](http://arxiv.org/abs/2612.37774v1)
  <details><summary>📄 Abstract</summary>
  For every integer $n\geq2$, we construct a homogeneous cubic bent function on $4n$ variables invariant under a permutation with cycles of lengths $2$ and $4n-2$, which affirmatively resolves the Charnes-Rötteler-Beth conjecture. Pairing opposite coordinates of the long cycle reduces bentness to the invertibility of $S$ and $S+S^{-1}$, where $S$ is the cyclic shift on the even-weight subspace of length $2n-1$. The construction gives an affine family of dimension $\lceil 2n(n-1)/3\rceil$. For $n\g...
  </details>

- **2026-12-22** — Kyungwon Cho, Byungjun Kim, Shengze Wang et al. — [EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations](http://arxiv.org/abs/2612.37754v1)
  <details><summary>📄 Abstract</summary>
  In an egocentric video, the wearer's motion shapes both the camera trajectory and the visual observations, inherently coupling video, camera, and full-body motion. We present EgoUniVerse, a unified egocentric world model that jointly models video, metric head-camera trajectory, and gravity-aligned full-body motion. A single model handles three tasks: it generates all three signals from only a first frame and a text prompt, recovers camera and body motion from a video alone, and synthesizes video...
  </details>

- **2026-12-22** — Charles Collot, Zexing Li — [Type II blowup with collapsing solitons in nonradial interaction for 4D energy-critical wave equation](http://arxiv.org/abs/2612.37563v1)
  <details><summary>📄 Abstract</summary>
  We consider the wave equation with a focusing cubic nonlinearity in four dimensions, which is energy-critical. It admits a static ground state $W(x)=(1 + |x|^2/8)^{-1}$ and corresponding traveling waves $W_l(x-l t\boldsymbol e_1)$ with $\boldsymbol e_1=(1,0,0,0)$ obtained by Lorentz-transform with parameter $|l|<1$. We construct solutions $u$ which start from smooth initial data and develop a singularity in finite time $T$ by the simultaneous collapse of two traveling waves \begin{align*} &u(t,x...
  </details>

- **2026-12-22** — Xingwu Zhang, Jingyi Zhang, Yuxi Wei et al. — [RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents](http://arxiv.org/abs/2612.37516v1)
  <details><summary>📄 Abstract</summary>
  Robot-Use Agents (RUAs) pair a foundation model with a software harness of code, skills, and memory, enabling iterative self-improvement through physical trial and error. Existing robotics benchmarks mainly compare models under one fixed harness or examine self-improvement within a single system, leaving open how competing harnesses transfer beyond their practice environments. We introduce RUA-Arena, a harness-centric benchmark for embodied recursive self-improvement that compares seven harnesse...
  </details>

- **2026-12-22** — Nicolás E. Díaz Ferreyra, Fatemeh Fard, Mohamed Gamal et al. — [Digital Nudges for Secure Development: A Controlled Experiment on LLM-Assisted Coding](http://arxiv.org/abs/2612.37424v1)
  <details><summary>📄 Abstract</summary>
  CONTEXT: Large Language Models (LLMs) are rapidly changing the way software systems are developed thanks to their code generation and semantic reasoning capabilities. Yet, LLM-generated code may contain security weaknesses that require close scrutiny by software developers who often lack the expertise, motivation, or awareness to address them. OBJECTIVES: This work explores the use of \textit{digital nudges} to guide developers' security behavior when interacting with LLM coding assistants. METH...
  </details>

- **2026-12-22** — Filippo Cantucci, Rino Falcone — [LLMs as Trustors: Trustworthiness Evaluation and Task Delegation in Large Language Models](http://arxiv.org/abs/2612.37295v1)
  <details><summary>📄 Abstract</summary>
  LLM-based agents increasingly act as trustors in hybrid multi-agent systems, delegating tasks to humans and other agents. According to the socio-cognitive model of trust, task delegation should depend on the trustee's competence and willingness, which form its trustworthiness, and on the adequacy of the context, which can affect delegation although it is not a characteristic of the trustee. We present two studies examining whether LLMs rely on these components when evaluating a trustee and when ...
  </details>

- **2026-12-22** — Guy Zyskind — [TAU: Fast Secure Transformer Inference Using Only Generic MPC Correlations](http://arxiv.org/abs/2612.37241v1)
  <details><summary>📄 Abstract</summary>
  Transformers are central to modern AI, but secure inference over private inputs and proprietary models remains expensive. In arithmetic MPC, nonlinear layers are a major bottleneck. Existing approaches either use function secret sharing (FSS), which obtains low online latency from function-specific dealer keys, or plain secret sharing, which relies on generic MPC correlations but incurs higher nonlinear costs.   In this work, we present TAU, a secure transformer inference framework in plain secr...
  </details>

- **2026-12-22** — Ziyi Liu, Bingrui Gong, Yizao Tang et al. — [World Before Pixels: Agentic Physical Simulation for Text-to-Video Synthesis](http://arxiv.org/abs/2612.37228v1)
  <details><summary>📄 Abstract</summary>
  Generative text-to-video synthesis has achieved striking visual realism, yet current models still struggle to ensure that scene geometry supports the requested interaction and that the resulting motion follows physical laws. Faithfully modeling the world requires understanding not only visual appearance, but also object geometry and material properties, physical states and interactions, and the causal dynamics that govern how these states evolve -- knowledge that is difficult to acquire implicit...
  </details>

- **2026-12-22** — Joonho Seo, Seongbo Shim, Deokgi Jeong — [Agentic Robotic Ultrasound with an LLM Coding Agent](http://arxiv.org/abs/2612.37225v1)
  <details><summary>📄 Abstract</summary>
  Autonomous robotic ultrasound has relied on organ-specific imitation-learning policies or predesigned scan procedures, so data collection and training, or procedure design, must be repeated whenever the target organ or examination purpose changes. This paper proposes agentic robotic ultrasound, in which a large language model (LLM) coding agent writes the control code itself, instead of calling prepared tools, and scans autonomously from natural-language instructions. A general-purpose coding ag...
  </details>

- **2026-12-22** — Bowen Li, Ziyong Ma, Yifan Lin et al. — [Body-of-Thought: Benchmarking Agentic Programming with Whole-body Physical Reasoning](http://arxiv.org/abs/2612.37604v1)
  <details><summary>📄 Abstract</summary>
  While large language model (LLM)-based coding agents show promise in robotic manipulation, their whole-body physical reasoning capabilities remain poorly understood. We introduce Body-of-Thought (BoT), an integrated benchmark (BoTBench) and deployment framework (BoTSys) examining how coding agents rely on control abstractions at training time and adapt via real-world execution feedback at test time. BoTBench comprises 20 humanoid task domains involving coupled spatial, geometric, and dynamic con...
  </details>

- **2026-12-22** — Zeyuan Yang, Jiaben Chen, Yuncong Yang et al. — [Bandera: A Cascaded Multimodal Full-Duplex System with Audio-Visual Turn-Taking](http://arxiv.org/abs/2612.37717v1)
  <details><summary>📄 Abstract</summary>
  During a shared activity, an AI assistant may need to interrupt its own explanation, speak up after a prolonged silence, or remain quiet despite changes in the surrounding scene. Making these decisions requires understanding both the user's intent and the evolving visual context. We present Bandera, a cascaded multimodal full-duplex system that decouples reasoning from real-time turn-taking. A vision-language model interprets user requests and specifies what visual events to monitor, while a sep...
  </details>

- **2026-12-22** — Ruben Wiedemann, Antoine Jacquier, Lukas Gonon — [Neural De-Americanisation for Implied Volatility](http://arxiv.org/abs/2612.37692v1)
  <details><summary>📄 Abstract</summary>
  De-Americanisation estimates the early-exercise premium in American option quotes to obtain pseudo-European prices for implied volatility surface construction. The classical procedure fits a separate constant volatility to each contract and requires repeated numerical American pricing within a carry estimation loop. In theory, a shared local volatility function accounts for the smile and term structure when valuing early exercise, but its calibration entails a coupled, computationally demanding,...
  </details>

- **2026-12-22** — Ethan T. Xiong, Nishan Sapkota, James Tordiff et al. — [CarboSAMY: An automated deep-learning workflow for characterizing carbonaceous particles in transmission electron microscopy images](http://arxiv.org/abs/2612.37530v1)
  <details><summary>📄 Abstract</summary>
  Transmission electron microscopy (TEM) images provide direct information on nanoparticle morphology, but quantitative analysis remains labor-intensive, with image segmentation being particularly challenging for heterogeneous particles and complex grid backgrounds. Carbonaceous particles, displaying complex morphologies, often with low contrast on carbon substrates, are especially challenging. Recent advances in machine learning have opened new opportunities for automated image processing. Here, ...
  </details>

- **2026-12-22** — Yuxi Chen, Yingrui Wang, Yan Zhang et al. — [VAgentX: Unifying Video Agent Capabilities and Evaluation](http://arxiv.org/abs/2612.37373v1)
  <details><summary>📄 Abstract</summary>
  Specialized video agents tell multi-shot stories through structured production workflows, and general-purpose agent harnesses can now load such workflows as reusable skills. Benchmarks that score only the final video cannot tell whether these mechanisms survive the transfer, or what an agent does once generation goes wrong. We introduce VAgentX, a process-aware benchmark for video-generation agents built on 150 original task specifications and on repair cases derived from 30 base films. It cover...
  </details>

- **2026-12-22** — Borja Pedro-Beltran, Zin Shahin, Sohel Herff et al. — [Acoustic perturbation equations with a variable-density operator for single-source analysis of combustion noise](http://arxiv.org/abs/2612.37350v1)
  <details><summary>📄 Abstract</summary>
  The acoustic perturbation equations (APE) can be used to analyze the contribution of the individual sources of a flame to the radiated noise. We show that the left-hand side of the APE-4 formulation biases this analysis. Across a flame front, the APE-4 operator enforces continuity of the mass flux and the ratio of the pressure to the mean density, whereas the physical jump conditions require continuity of the volume flux and the pressure. Therefore, a single pressure source radiates as a source ...
  </details>

- **2026-12-22** — Yufeng Ma, Jing Peng, Junfeng Tian et al. — [dots.scribe Technical Report](http://arxiv.org/abs/2612.37240v1)
  <details><summary>📄 Abstract</summary>
  Real-world multi-party speech transcription requires jointly determining who spoke, what was said, and when across natural conversations with frequent speaker turns, heavy overlapping speech, and varying durations. We present dots$.$scribe, a unified end-to-end bilingual (English and Chinese) speaker-attributed ASR (SA-ASR) model fine-tuned from Qwen3-Omni-30B-A3B-Instruct, coupling a 0.65B audio tower with a 30B-parameter (3B active) Mixture-of-Experts (MoE) language model. Primarily targeting ...
  </details>


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 782 |
| prompt-injection | 786 |
| memory-poisoning | 62 |
| tool-use-attack | 197 |
| backdoor | 621 |
| adversarial-attack | 717 |
| privacy-leakage | 4952 |
| steganography | 108 |
| misuse | 1500 |
| red-teaming | 172 |
| vulnerability | 4647 |
| defense | 4712 |
| alignment | 4358 |
| robustness | 4760 |
| watermark | 979 |
| unlearning | 152 |
| agent-safety | 73 |
| benchmark | 84 |
| survey | 530 |
| other | 13701 |

---

📚 **全部 43893 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-25 22:24:00*