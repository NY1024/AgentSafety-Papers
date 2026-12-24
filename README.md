<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-43634-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-24 04:46 ｜ **论文总数 / Total Papers**: 43634（近 30 天 / Recent 30 days: 5066）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 43634 篇论文（含摘要、分类筛选、搜索）/ View all 43634 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 781
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 780
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 62
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 197
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 619
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 715
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4932
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 108
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1493
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 171
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4615
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4681
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4337
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4737
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 973
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 151
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 72
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 84
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 528
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 13598

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 5066 篇，完整 43634 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 5066 papers from the last 30 days (with date, authors & abstract). For the full list of 43634 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 3 papers

- **2026-12-23** — Ziyad Fahoum, Ameen Ali, Lior Wolf et al. — [Pruning Awakens the Jailbreak: Training-Free Pruning-Activated Backdoors in Safety-Aligned Language Models](http://arxiv.org/abs/2612.38785v1)
  <details><summary>📄 Abstract</summary>
  We introduce PAJ (Pruning Awakens the Jailbreak), a training-free, pruning-activated jailbreak: a supply-chain attack that embeds a dormant vulnerability into an open-weight large language model (LLM) via only closed-form weight edits, without fine-tuning. The released model keeps the attack success rate (ASR) low on standard safety benchmarks, close to the unmodified model, but applying standard pruning automatically activates the hidden exploit, causing the model to comply with harmful request...
  </details>

- **2026-12-22** — Mingxu Zhang, Ying Sun, Dazhong Shen et al. — [RidgeSteer: Ridge-Regularized Activation Steering for Large Language Models](http://arxiv.org/abs/2612.36331v1)
  <details><summary>📄 Abstract</summary>
  Activation steering modifies LLM behavior at inference time by adding direction vectors to intermediate representations. However, unconstrained methods require manual strength search to balance behavioral gain against unintended distortion, whereas hard null-space projections require many domain-specific benign examples yet concentrate worst-case distortion on directions outside the resulting reference subspace. We propose RidgeSteer, a ridge regularized activation steering method that casts thi...
  </details>

- **2026-12-21** — Yiming Sun, Chunyu Hong, Mi Zhang — [BadPhoneAgent: Benchmarking and Jailbreaking Phone-Use Agents for Social Media Misuse](http://arxiv.org/abs/2612.34327v1)
  <details><summary>📄 Abstract</summary>
  Phone-use agents operate mobile apps through native GUIs, giving them access to functions that social platforms rarely expose through public APIs, such as reporting. Abuse of these functions relies heavily on human labor, and phone-use agents could substantially reduce its cost. Yet existing benchmarks rely on mock apps that offer limited support for abuse relevant functions, and they cover only a narrow range of real-world abuse scenarios. In this work, we take a pioneering step toward systemat...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 12 papers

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

- **2026-12-22** — Radouane Bouchekir, Damir Safin, Dian Balta — [AGENTGUARD: Authenticated Delegation and Just-in-Time Policy Synthesis for Securing LLM Agents](http://arxiv.org/abs/2612.36688v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents increasingly act on users' behalf through external tools and services, exposing a gap between authentication and task-level authorization. Today an agent acts under a bearer credential that impersonates the user. Such a credential carries neither an agent identity nor a verifiable record of the authority the user delegated, so a relying party cannot verify that a specific agent is acting for a specific user under a delegation the user authorized. This gap become...
  </details>

- **2026-12-22** — Mohammed Alshaalan, Miguel R. D. Rodrigues — [Entropy Signatures of Adversarial Suffixes for Indirect Prompt Injection in Tool-Using LLM Agents](http://arxiv.org/abs/2612.36512v1)
  <details><summary>📄 Abstract</summary>
  Tool-using large language model (LLM) agents are vulnerable to indirect prompt injection: an adversarial instruction hidden in a tool observation. We study defended cases where the bare injection fails but a fluent, optimization-based adversarial suffix induces an attacker-chosen tool call while evading a standard perplexity filter. We ask whether predictive entropy provides a pre-action screen that complements perplexity, without fitting detector weights. We test this with CPD Online, an entrop...
  </details>

- **2026-12-22** — Guiyi Zeng, Wei Liu, Junqing Yu et al. — [DepthGate: Depth-Aware Gated Steering for Instruction-Data Separation in LLMs](http://arxiv.org/abs/2612.36208v1)
  <details><summary>📄 Abstract</summary>
  Large language models often process trusted instructions that specify the task and untrusted data that supply task-relevant content within the same context. Prompt injection arises when adversarial instructions embedded in untrusted data override the trusted task. Instruction-data separation makes this role boundary explicit, but existing approaches enforce it through system-level controls or input-level role encoding, leaving its treatment during depth-wise model computation largely unspecified...
  </details>

- **2026-12-22** — Georgios Politis, Evangelos Pappas — [Self-Persisting Prompt Injection and Suffix-Cache Staleness in Context Language Models](http://arxiv.org/abs/2612.36131v1)
  <details><summary>📄 Abstract</summary>
  Modern AI agents save compute by editing or deleting parts of their own prompt mid-task. Context Language Models (CLMs) pair those live edits with Suffix Cache Reuse, which keeps GPU key-value memory for surviving text and shifts its positions backward instead of recomputing from scratch. That shortcut leaves a hidden security flaw. Deleting malicious text does not erase its influence. Hidden commands can survive inside shortened working notes or linger invisibly inside the reused GPU cache behi...
  </details>

- **2026-12-21** — Shuquan Wang, Erfan Pirmorad, Jack Ji — [FinMAS: Evaluating Indirect Prompt Injection in Financial Multi-Agent Systems](http://arxiv.org/abs/2612.35728v1)
  <details><summary>📄 Abstract</summary>
  LLM agents are increasingly deployed as teams, in which some agents read untrusted external data while more privileged agents take consequential actions. We ask how this division of labor changes a system's exposure to indirect prompt injection, where an attacker hides an instruction in the data an agent reads. We introduce FinMAS, a financial multi-agent-system security benchmark: 57 realistic agent tasks across five areas of finance, each paired with injection attacks and scored by a determini...
  </details>

- **2026-12-21** — Georgios Koutidis, Nikolaos Kekatos, Theodoros Nestoridis et al. — [Provenance-Grounded Runtime Enforcement for Agentic SOC Assistants under Prompt Injection](http://arxiv.org/abs/2612.34533v1)
  <details><summary>📄 Abstract</summary>
  In this paper, we study how to stop a large language model assistant in a security operations centre (SOC) from executing response actions that an attacker has planted in the data it reads. Such assistants triage alerts and act through response tools, for example by isolating a host. Part of their input, such as log messages and threat-intelligence reports, can be written by attackers. An injected instruction can therefore make the assistant call a permitted tool with a wrong target, which a che...
  </details>

- **2026-12-21** — Takufumi Abe, Chonho Lee — [Causal Pathways of Residual Steering and Its Complementarity with Prompt Defenses Against Indirect Prompt Injection in Mixture-of-Experts Language Models](http://arxiv.org/abs/2612.34443v1)
  <details><summary>📄 Abstract</summary>
  Indirect prompt injection (IPI) causes large language models (LLMs) to follow instructions embedded in external data. We investigate the causal pathway through which residual steering suppresses IPI in two mixture-of-experts (MoE) models (gpt-oss-20b and Qwen3-30B-A3B) and one dense model (Qwen3-8B). At external-data tokens, we add a role direction to the residual stream: the mean activation difference between the same instructions placed as data versus as instructions. On BIPIA, steering signif...
  </details>

- **2026-12-21** — Fabio Aliberti, Utkarsh Gupta, Lara Magdalena Lazier et al. — [REPLAIER: Investigation of Cross-platform Isolation and Monitoring Mechanisms for AI Agents](http://arxiv.org/abs/2612.34437v1)
  <details><summary>📄 Abstract</summary>
  AI agents execute code, commands, and API calls chosen by an LLM. Prompt injection or hallucination can steer the LLM's decisions toward malicious actions. Existing defenses are limited: guardrails are probabilistic, and monitoring models can be prompt-injected. Sandboxes limit the tool's capability and reach, but their isolation mechanisms are static and cannot distinguish benign from malicious operations. Runtime system-call and network tracing, by contrast, expose real-time tool behavior. Thi...
  </details>

- **2026-12-21** — Lin Du, Haolin Li, Deqian Kong et al. — [Seeing the Past or Reading the Label? Claim-Level Measurement of Text Reliance and Error Propagation in VLM Descriptions of Historical Photographs](http://arxiv.org/abs/2612.33987v1)
  <details><summary>📄 Abstract</summary>
  National libraries and archives hold millions of under-catalogued historical images. Whether a vision-language model (VLM) sees the photograph or just reads its printed caption can determine whether AI cataloguing enriches the historical record or quietly corrupts it. Pixel-grounded faithfulness metrics cannot score knowledge-bound claims ("completed in 1928"), and no historical-image benchmark verifies individual claims with experts. MERLION-Bench measures reliance on captions with three contri...
  </details>


### 📂 tool-use-attack
*工具使用攻击 / Tool-Use Attacks* — 3 papers

- **2026-12-23** — QingChang Ma, Hui Ma, Fei Xing et al. — [Trace Bilevel Skills: Learning Reusable Agent Skills from Execution Traces](http://arxiv.org/abs/2612.38377v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM) agents are increasingly deployed in long-horizon tasks, yet static parametric knowledge limits their adaptability. Distilling reusable skills from execution traces is promising, but existing methods rely on local heuristics that poorly reflect downstream utility and decouple trace retention from skill updating without provenance control, accumulating noisy, redundant, or conflicting knowledge. To address this, we propose Trace-guided Bilevel Skill Learning (TBS), an op...
  </details>

- **2026-12-23** — Nir Paz, Keshav Pradeep, Narendran Raghavan et al. — [SkillSpector: A Pre-Publication Security Control for Agent Skills](http://arxiv.org/abs/2612.38115v1)
  <details><summary>📄 Abstract</summary>
  Agent skills package procedural knowledge for large language model (LLM) agents in a form that can be discovered and loaded at inference time. They let agents acquire domain-specific workflows without retraining, but they also create a new software supply-chain surface: a skill may combine natural-language instructions, activation metadata, permission declarations, dependencies, and executable helper code. Existing scanners rarely reason across all of these together. We present SkillSpector, a p...
  </details>

- **2026-12-22** — Mingxuan Liu, Pengfei Cao, Zhuoran Jin et al. — [Know-Surgery: An Agent-Ready Workbench for Knowledge Injection, Editing, and Unlearning in LLMs and VLMs](http://arxiv.org/abs/2612.36849v1)
  <details><summary>📄 Abstract</summary>
  Deployed large language models (LLMs) and vision-language models (VLMs) require continual and controllable knowledge updates to incorporate new information, correct outdated associations, and reduce the influence of sensitive data. Yet existing toolkits primarily address individual operations, requiring repeated adaptation across tasks, models, and datasets. We present Know-Surgery, an agent-ready workbench that unifies knowledge injection, editing, and unlearning, supporting factual, event, pro...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 8 papers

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

- **2026-12-21** — Chong Chen, Shuohan Wu, Yuhan Jin et al. — [Broken Promises: Agent Abuse in the ERC-8004 Ecosystem](http://arxiv.org/abs/2612.34920v2)
  <details><summary>📄 Abstract</summary>
  Large language models have enabled autonomous agents that can use tools, complete tasks, and interact with other agents with limited human supervision. This growing agent ecosystem requires reliable mechanisms for agent discovery and delegation. To address this need, the proposed ERC-8004 protocol allows agents to publish on-chain identities and reputation records. However, ERC-8004 also introduces new security risks when registry information does not match actual agent behavior. Registered agen...
  </details>

- **2026-12-21** — Chenqing Zhu, Yanbo Dai, Junhao Dong et al. — [When Text Dominates: Understanding and Designing Dual-Key Backdoors in MLLMs](http://arxiv.org/abs/2612.34403v2)
  <details><summary>📄 Abstract</summary>
  Dual-key backdoors in multimodal large language models (MLLMs) aim to elicit an attacker-chosen response only when image and text triggers appear together. We investigate whether this joint requirement can be learned with low-amplitude universal adversarial perturbations (UAPs) that limit visible image changes. We find that activation can become dominated by the text trigger, even when single-trigger inputs are trained to receive normal responses. Through gradient analysis and visual-state repla...
  </details>

- **2026-12-21** — Chong Chen, Shuohan Wu, Yuhan Jin et al. — [Broken Promises: Agent Abuse in the ERC-8004 Ecosystem](http://arxiv.org/abs/2612.34920v1)
  <details><summary>📄 Abstract</summary>
  Large language models have enabled autonomous agents that can use tools, complete tasks, and interact with other agents with limited human supervision. This growing agent ecosystem requires reliable mechanisms for agent discovery and delegation. To address this need, the proposed ERC-8004 protocol allows agents to publish on-chain identities and reputation records. However, ERC-8004 also introduces new security risks when registry information does not match actual agent behavior. Registered agen...
  </details>

- **2026-12-21** — Chenqing Zhu, Yanbo Dai, Junhao Dong et al. — [When Text Dominates: Understanding and Designing Dual-Key Backdoors in MLLMs](http://arxiv.org/abs/2612.34403v1)
  <details><summary>📄 Abstract</summary>
  Dual-key backdoors in multimodal large language models (MLLMs) aim to elicit an attacker-chosen response only when image and text triggers appear together. We investigate whether this joint requirement can be learned with low-amplitude universal adversarial perturbations (UAPs) that limit visible image changes. We find that activation can become dominated by the text trigger, even when single-trigger inputs are trained to receive normal responses. Through gradient analysis and visual-state repla...
  </details>


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 1 papers

- **2026-12-22** — Puspanjali Ghoshal, Rajdeep Niyogi — [Inference Privacy Norms for Multi-Agent Coordination](http://arxiv.org/abs/2612.37600v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent coordination requires information sharing that may expose private attributes beyond the intended purpose. Existing approaches either regulate disclosure through privacy mechanisms or specify purpose-based access policies, but generally do not integrate purpose-dependent disclosure norms with quantitative, channel-level inference control during coordination. We propose an inference-privacy framework that unifies these aspects by treating the coordination purpose as an explicit constra...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 29 papers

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

- **2026-12-22** — Rui Sun, Elizabeth Lui, Zehua Cheng et al. — [InsightLeak: Shared Reasoning Traces Reveal Private Tasks in Multi-Agent Federation](http://arxiv.org/abs/2612.36803v1)
  <details><summary>📄 Abstract</summary>
  Sharing reasoning traces lets large language model (LLM) agents transfer experience, but can reveal the private tasks behind them. We present InsightLeak, a study of insight leakage in Federation over Text (FoT), where a server distills agents' traces into a shared library. Experiments across six agent models and three domains show that low verbatim overlap can coexist with substantial source exposure. On Qwen3-32B, BM25 retrieval links 46.7% of uploads to their source among 280 candidate tasks ...
  </details>

- **2026-12-22** — Raaghav Raaj, Shashij Gupta, Dileep Chagam — [CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Attacks](http://arxiv.org/abs/2612.36128v1)
  <details><summary>📄 Abstract</summary>
  Voice agents now answer customer phone lines and act on what callers say: they cancel bookings, issue refunds and read out account details. CK-Red attacks such agents in speech, turn by turn, with an attacker that changes tactics after every refusal. We test twelve voice agents from nine vendors: nine speech-to-speech models and three cascaded platforms. Each runs the same airline customer-service agent from $τ^2$-bench, with its policy, 14 tools and a database of 500 customers. An LLM testing a...
  </details>

- **2026-12-22** — Zeyu Zhang, Yutong Ke, Yansu Wang et al. — [Who Modulates Verbatim Memorization? Identifying One Single Neuron to Reduce It yet Preserve LLM Capability](http://arxiv.org/abs/2612.36559v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have demonstrated remarkable progress in various domains, but their increasing capabilities have also introduced various safety concerns. One such concern is verbatim memorization, which can lead to serious risks of privacy and copyright problems. Although previous studies have investigated the mechanisms underlying verbatim memorization and proposed corresponding mitigation strategies, methodological limitations have led prior studies to focus primarily on attention...
  </details>

- **2026-12-22** — Haoyu Wang, Baorui Ma, Donglin Di et al. — [SAX: Advancing Video Diffusion Models for Sequential Action Execution](http://arxiv.org/abs/2612.36432v1)
  <details><summary>📄 Abstract</summary>
  Video diffusion models have recently achieved remarkable visual fidelity. However, when handling complex instructions with multi-action sequential prompts, existing models frequently suffer from severe action omission or state freezing. We attribute this bottleneck to two fundamental flaws: i) semantic entanglement, where appearance and motion concepts are heavily intertwined within the text embedding space; and ii) temporal attention leakage, wherein the global nature of cross-attention along t...
  </details>

- **2026-12-22** — Zezheng Qin — [Auditable Metric-Blind 3D Program Repair: Evaluator Leakage and Abstention Fragility under Group-Relative RL](http://arxiv.org/abs/2612.36324v1)
  <details><summary>📄 Abstract</summary>
  In an archived oracle harness, all 254 supervised and reinforcement-learning artifacts exposed reference metric fields in tool observations. An Auditable Metric-Blind protocol limits a 4.5B vision-language policy to target/candidate renders, GeoFunc code, and self-contained diagnostics; hidden geometry and reference metrics remain offline. A counterfactual metric-swap contract test replays a fixed four-action trace on one synthetic task under two hidden-audit fixtures. It verifies byte-identical...
  </details>

- **2026-12-22** — Arash Hassibi, Pouria Mistani, Soheil Nazar Shahsavani — [NILES: A Circuit Language for Foundation Models in Generative Physical Design](http://arxiv.org/abs/2612.36133v1)
  <details><summary>📄 Abstract</summary>
  NILES is a language that represents an implemented circuit as aligned token sequences, analogous to SMILES for molecular graphs. Each sequence is a traversal with branch delimiters for fan-out and paired markers for reconvergent loops, and aligned tracks carry relative pointers, logic function, electrical characterization, and physical implementation. A single grammar describes the inside of a standard cell, a routed net, and a connected netlist subgraph, so transformers can read circuit structu...
  </details>

- **2026-12-22** —  DreamX Team, Yong Wang, Xiangxiang Chu et al. — [WorkX: A Privacy-first and Cost-efficient AI Assistant](http://arxiv.org/abs/2612.36899v1)
  <details><summary>📄 Abstract</summary>
  As desktop agents become increasingly integrated into everyday workflows, their reliance on cloud inference raises concerns about data privacy and inference costs. Recent advances have enabled on-device models to handle a wide range of desktop tasks. However, complex, long-horizon tasks often require the complementary capabilities of local and cloud models. We present WorkX, a desktop agent that integrates on-device and cloud inference. At each turn, WorkX selects a model based on reasoning comp...
  </details>

- **2026-12-22** — Miri Liu, Aditya Agrawal, Aman Singh Thakur et al. — [Community-Grounded Memory: Cold-Start Personalization for LLM Assistants from User Attributes](http://arxiv.org/abs/2612.36431v1)
  <details><summary>📄 Abstract</summary>
  Conversational assistants give better responses when those responses are personalized, yet most users are cold-start, with no interaction history to condition on. This is a long-standing open problem in recommendation and personalization. We introduce Community-Grounded Memory (CGM), which personalizes for these users from a community-grounded prior: it predicts a new user's opinions from attributes observable even at first contact, learned from a separate community that already expresses those ...
  </details>

- **2026-12-22** — Zenan Huang, Chao Li, Zhihao Tang et al. — [Decision Robustness under Imperfect Evidence in Neuro-Symbolic Clinical Systems](http://arxiv.org/abs/2612.36429v1)
  <details><summary>📄 Abstract</summary>
  Clinical decision systems must sometimes withhold a conclusion when evidence is incomplete or contradictory. They must also preserve a justified conclusion when the evidence strengthens. We study decision robustness under imperfect evidence in neuro-symbolic systems that apply clinical rules to observations extracted by language models. We introduce MedRust, a formally verified Rust framework that checks both individual evidence states and how decisions respond to specified changes in evidence. ...
  </details>

- **2026-12-22** — Lili Wu, Lingyun Wu, Bufang Yang et al. — [MedPreceptor: Decoupled Process Supervision for Active Clinical Inquiry in Multi-Turn Medical Consultations](http://arxiv.org/abs/2612.36143v1)
  <details><summary>📄 Abstract</summary>
  Effective medical consultation requires clinicians to elicit key information across multiple turns. Both clinicians and medical large language models (LLMs) can repeat questions, overlook relevant evidence, or reach a diagnosis prematurely. Existing approaches often fine-tune the Doctor LLM itself, making supervision difficult to reuse across models. We introduce MedPreceptor, an external supervisor that monitors the consultation and intervenes selectively without modifying the Doctor LLM. A two...
  </details>

- **2026-12-21** — Zuhal Karadavut, Yücel Numan Karadavut — [Tunnel-Taught: Mirroring Frontier Rankings in a Wind Tunnel, Then Matching Them for $5.82](http://arxiv.org/abs/2612.35076v2)
  <details><summary>📄 Abstract</summary>
  Physics simulators offer deterministic rewards for language models, yet every solver is a finite discretisation with grid and boundary weak spots. We evaluate an open 2D/3D lattice Boltzmann wind tunnel validated on the Schaefer-Turek benchmark across 29 untuned models, 2,048 smooth CMA-ES runs, 5 ppm reverse-mode autodiff, and fine-tuned 1.7B-4B models. The cheap 12-cell practice judge tracks the 24-cell curved-wall official judge tightly (Spearman rho = 0.987 over 48 blind shapes), and the unc...
  </details>

- **2026-12-21** — Xiao Zhan, Hana Kopecka, Guangzhi Sun et al. — [Understanding Interdependent Privacy in LLM Use](http://arxiv.org/abs/2612.35786v1)
  <details><summary>📄 Abstract</summary>
  Everyday use of large language models (LLMs) often involves information about people beyond the user, raising interdependent privacy concerns. We investigate how users disclose others' information and understand its privacy implications through a mixed-methods survey of 527 LLM users, grounded in specific disclosure incidents using the Critical Incident Technique. We show how others' information enters LLM interactions across interpersonal, medical, and occupational domains, and how participants...
  </details>

- **2026-12-21** — Zuhal Karadavut, Yücel Numan Karadavut — [Tunnel-Taught: Mirroring Frontier Rankings in a Wind Tunnel, Then Matching Them for $5.82](http://arxiv.org/abs/2612.35076v1)
  <details><summary>📄 Abstract</summary>
  Physics simulators offer deterministic rewards for language models, yet every solver is a finite discretisation with grid and boundary weak spots. We evaluate an open 2D/3D lattice Boltzmann wind tunnel validated on the Schaefer-Turek benchmark across 29 untuned models, 2,048 smooth CMA-ES runs, 5 ppm reverse-mode autodiff, and fine-tuned 1.7B-4B models. The cheap 12-cell practice judge tracks the 24-cell curved-wall official judge tightly (Spearman rho = 0.987 over 48 blind shapes), and the unc...
  </details>

- **2026-12-21** — Haojie Wu, Tianshuo Cong — [MotionLeak: Assessing Motion-Based Privacy Leakage in the Age of Multimodal Large Language Models](http://arxiv.org/abs/2612.35017v1)
  <details><summary>📄 Abstract</summary>
  In daily life, humans inevitably leak physical motion cues, such as hand movements while writing, finger shifts while typing, and lip articulation while speaking. Although specialized attack models have long proved these unavoidable side channels exploitable, they now enter a new paradigm driven by general-purpose multimodal large language models (MLLMs) with rapidly emerging intelligence and video-analysis capabilities. This naturally raises an urgent question: given only an ordinary video clip...
  </details>

- **2026-12-21** — Antoni Kowalczuk, Bartłomiej Marek, Om Thakkar et al. — [PII-RADAR: RApid Detection And Replacement for PII Scrubbing](http://arxiv.org/abs/2612.34527v1)
  <details><summary>📄 Abstract</summary>
  Large language models have been shown to leak their training data, which becomes a privacy risk when this data contains personal information. That vulnerable data is commonly removed using scrubbers, i.e., tools that detect personally identifiable information (PII) in a document. However, scrubbers are imperfect and miss some PII in the training data. In this work, we first show that, while scrubbing leaves less information exposed, the PII it misses becomes significantly more vulnerable. The le...
  </details>


### 📂 steganography
*隐写与隐蔽通信 / Steganography & Covert Communication* — 2 papers

- **2026-12-22** — Hirotaka Osawa — [Who Thinks What About Whom? Recursive Mental Models of Other Agents in Human-Agent Interaction](http://arxiv.org/abs/2612.36963v1)
  <details><summary>📄 Abstract</summary>
  Mental model research in HCI has largely asked how people understand what a system is and how it works. We argue that this framing is insufficient once AI systems are designed, and perceived, as social agents, because such agents hold internal states concerning other humans and agents. Mental models of social agents are therefore recursive: a user may recognize that "agent A thinks that agent B thinks X, whereas B actually thinks Y." We propose a level scheme separating the mechanism model (M0),...
  </details>

- **2026-12-21** — Dehua Zhu, Yajie Wang, Zheng Lu et al. — [SRS: From Detection to Secret Recovery in Image Steganalysis](http://arxiv.org/abs/2612.34498v2)
  <details><summary>📄 Abstract</summary>
  Large-capacity image steganography can hide an entire secret image in a stego image with little perceptual distortion, potentially enabling high-capacity covert communication through Web image-sharing platforms. However, existing image steganalysis is largely detection-oriented and provides limited capability to recover the embedded secret, restricting content-level analysis of such Web-based covert communication in digital forensics and cybercrime investigation. In this paper, we propose Secret...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 15 papers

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

- **2026-12-22** — Max Krüger, Patrick Gustav Blaneck, Christian Rene Thelen et al. — [BASH@GermEval Shared Task 2026: Transformer Ensembles for German Harmful Content Detection in Social Media](http://arxiv.org/abs/2612.36733v1)
  <details><summary>📄 Abstract</summary>
  Harmful content detection in social media is important for supporting moderation and the empirical analysis of online political communication. In German social media, such detection remains challenging because calls to action (C2A), attacks on the liberal democratic basic order (DBO), violence-related content (VIO), and defamatory offenses (DEF) can be expressed indirectly and can be ambiguous. We present team BASH's approaches to the GermEval 2026 Shared Task on Harmful Content Detection in Soc...
  </details>

- **2026-12-22** — Mingyu Li, Zhi Zheng, Hongzuo Shi et al. — [ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution](http://arxiv.org/abs/2612.36225v1)
  <details><summary>📄 Abstract</summary>
  LLM-based multi-agent systems increasingly rely on learnable orchestration to coordinate specialized agents for complex tasks. Self-evolving orchestration further seeks to improve the orchestration policy from accumulated execution experience, making effective credit assignment over past trajectories critical. However, a single task- or trajectory-level outcome cannot distinguish the heterogeneous effects of individual agent transitions: the same execution may contain useful, redundant, and harm...
  </details>

- **2026-12-21** — Bowen Wei, Han Xie, Jianfeng He et al. — [HILT: Hazard-Informed Localized Teaching for Safer Language Models](http://arxiv.org/abs/2612.35995v1)
  <details><summary>📄 Abstract</summary>
  Safety training for tool-using language models must correct hazardous decisions while retaining useful task behavior. Trajectory-level feedback identifies unsafe episodes but leaves unclear where corrective learning should begin and what evidence should guide it. We introduce HILT (Hazard-Informed Localized Teaching), a framework that couples the student's starting context with verifier evidence supplied to a privileged teacher. This connects the decision being corrected with evidence of its har...
  </details>

- **2026-12-21** — Mayank Saxena — [Not All Safety Failures Are Alike: Dissecting Cross-Lingual Refusal Behavior](http://arxiv.org/abs/2612.35721v1)
  <details><summary>📄 Abstract</summary>
  Language models refuse harmful requests less often in lower-resource languages, but a refusal rate hides what the model does instead. We pose the same 404 harmful requests in English and Hindi to Qwen3-8B and Llama-3.1-8B-Instruct and grade each reply as compliance, explicit refusal, soft refusal (hedging or redirecting without declining), or broken (incoherent). Explicit refusal falls by 32.2 percentage points in Qwen and 42.3 in Llama, but the models fail differently: Qwen mostly hedges, while...
  </details>

- **2026-12-21** — Latif Eliaz, Rica Gonen — [One Agent Short of Truthful: Near-Optimal Multi-Minded Combinatorial Auctions Beyond VCG](http://arxiv.org/abs/2612.35962v1)
  <details><summary>📄 Abstract</summary>
  For multi-minded combinatorial auctions, polynomial-time algorithms achieve an $O(\sqrt m)$-approximation, optimal up to $m^η$ unless NP = ZPP. Deterministic truthful mechanisms lag behind, and the obstacle is structural: every known polynomial one with ratio bounded in $n$ and $m$ is VCG-based, maximizing welfare over a fixed range. The best ratio is of order $m/\sqrt{\log m}$, and with free disposal no polynomial maximal-in-range allocation beats $m^{1-η}$. Known non-VCG truthful mechanisms ha...
  </details>

- **2026-12-21** — Ziyan Zhang, Fengnian Yu, Jinxv Chen et al. — [ImmuneCoT: Learning Reasoning Immunity via Privileged On-Policy Self-Distillation](http://arxiv.org/abs/2612.34353v1)
  <details><summary>📄 Abstract</summary>
  Chain-of-thought (CoT) reasoning helps large language models (LLMs) solve complex problems, yet unsafe intermediate steps can steer subsequent reasoning toward harmful assistance. We introduce ImmuneCoT, an immune-inspired on-policy self-distillation (OPSD) framework that trains recovery through controlled exposure to corrupted reasoning prefixes. A frozen teacher initialized from the same base model provides two complementary supervision signals: Recognition conditions on the infected prefix to...
  </details>

- **2026-12-21** — Nhan Pham, Harikrishna Sivvala, Manisha Verma et al. — [Verification Loops in Agentic Workflows: When They Help, When They Hurt, and Where to Place Them](http://arxiv.org/abs/2612.35337v1)
  <details><summary>📄 Abstract</summary>
  Verifier-gated loops can repair errors or damage correct work in agentic workflows. We establish conditions under which locally non-harmful loops jointly preserve final accuracy relative to one-pass execution, under binary correctness and stated dependence assumptions. In chains with fixed conditional mechanisms and input-independent loop rates, isolated local non-harm checks suffice when downstream steps are at least as accurate on correct inputs as on wrong ones. For general directed acyclic g...
  </details>


### 📂 red-teaming
*红队测试 / Red Teaming* — 5 papers

- **2026-12-23** — Snehasis Mukhopadhyay, Basil Labib, Sai Sasank Y et al. — [HawthorneBench: A Multi-Agent Adversarial Benchmark for Measuring the Hawthorne Effect in LLMs](http://arxiv.org/abs/2612.38990v1)
  <details><summary>📄 Abstract</summary>
  Does evaluation awareness cause language models to underperform? Strategic behaviour is an increasing concern in autonomous AI agents. We introduce HawthorneBench, a multi-agent adversarial harness set in a simulated survival island environment, where a target agent must survive by gathering resources, crafting weapons, building shelter, and hunting animals. We immerse the target agent in a swarm of red- and blue-team agents. Red-team agents introduce evaluation pressure by suggesting that the t...
  </details>

- **2026-12-22** — Yifeng Ding, Zhe Wang, Haoyu Zhai et al. — [PurpAgent: Integrating Security Reasoning into Coding Agents](http://arxiv.org/abs/2612.37651v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents increasingly automate software development, yet functionally correct implementations can still introduce security vulnerabilities. Integrating security review into these agents requires feedback that supports successful repair within a limited execution budget. In this paper, we introduce PurpAgent Harness, the first scaffold that seamlessly integrates security reasoning into coding agents. Its key idea is to translate repository evidence into explicit security ...
  </details>

- **2026-12-21** — Sebastian Lee, Andrew Saxe — [When Safety Training Blinds the Monitor: Undetected Harm in a Solvable Model](http://arxiv.org/abs/2612.35770v1)
  <details><summary>📄 Abstract</summary>
  It is well known that training against a monitor can lead to behaviours such as obfuscation, whereby models learn to evade the monitor without necessarily reducing harm (avoid getting caught rather than avoid cheating). This is an example of a broader phenomenon known as Goodhart's law. Even if avoided directly, monitor training conventionally relies on data from a helpful-only model---a model trained without safety refusals or harm constraints, and the same model that provides data for safety t...
  </details>

- **2026-12-21** — Josip Vrdoljak, Ivan Luksic, Domjan Baric — [Three-Arm Evaluation of the CliniAtlas Agentic Harness on the Full 525-Case HealthBench Professional Benchmark](http://arxiv.org/abs/2612.35713v1)
  <details><summary>📄 Abstract</summary>
  Structured clinical harnesses are a promising way to improve large language model reliability in medicine, as standalone completions frequently omit safety boundaries, accept flawed premises, or lack verifiable citations. We evaluated the nested three-arm progression of the CliniAtlas agentic harness across all 525 HealthBench Professional cases and four model backbones (DeepSeek V4.1 Flash, Gemini 3.8 Flash, Qwen4-35B-A3B, and Inkling-2-Mini). Each model ran as a standalone Base Model (Alone), ...
  </details>

- **2026-12-21** — Tuğçe Nur Pekçetin, Michael F. Xu, Bilge Mutlu — [Embodied Agents of Chaos: Characterizing Interaction Vulnerabilities in Foundation-Model-Driven Robots through Situated Red Teaming](http://arxiv.org/abs/2612.35217v1)
  <details><summary>📄 Abstract</summary>
  Multimodal foundation models enable open-ended human-robot interaction, yet their sensitivity to conversational, perceptual, and environmental cues can expose interaction vulnerabilities with physical consequences. We investigate these vulnerabilities through situated red teaming, an auditing methodology where human adversaries iteratively probe deployed robots during live tasks. In a two-week deployment, eight teams conducted 78 annotated adversarial trials across three embodiments: a desktop r...
  </details>


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 46 papers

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

- **2026-12-22** — Jiahao Zeng, Meng Zhang, Ming Tang et al. — [MobiCLI: Benchmarking CLI and Hybrid GUI-CLI Interaction for Mobile Agents](http://arxiv.org/abs/2612.37049v1)
  <details><summary>📄 Abstract</summary>
  Mobile agents have largely been developed and evaluated through GUI-only interaction, overlooking command-line interfaces (CLIs) that can improve execution efficiency and support operations beyond GUI actions. To bridge this gap, we introduce MobiCLI, a benchmark for evaluating CLI and hybrid GUI--CLI interaction on mobile devices. We identify five representative mobile scenarios where CLI capabilities are particularly useful: Batch Operations, File Management, Computational Tasks, Data Processi...
  </details>

- **2026-12-22** — Huaiguang Cai — [The Welfare-Stability Equilibrium: Escaping the Prisoner's Dilemma via Individual Subsidies](http://arxiv.org/abs/2612.37030v1)
  <details><summary>📄 Abstract</summary>
  In the Prisoner's Dilemma, rational agents converge to mutual defection even though cooperation benefits everyone. We introduce a new solution concept, the Welfare-Stability Equilibrium (WSE): a coordinator commits to a public rule that pays conditional subsidies to offset players' unilateral deviation gains. Under this rule, complying with any recommended or independently chosen strategy profile becomes each player's best response. A single parameter alpha >= 1, the empirically measured margina...
  </details>

- **2026-12-22** — Ranindya Paramitha, Michel Cukier, William Enck et al. — [S3C2 Summit 2026-02: Industry Secure Supply Chain Summit](http://arxiv.org/abs/2612.37007v1)
  <details><summary>📄 Abstract</summary>
  The software supply chain enables practitioners to engineer scalable software systems, yet it also presents attack vectors. The recent rise of Artificial Intelligence (AI) and Large Language Models (LLMs) has brought benefits for securing the software supply chain, but also poses security risks. At the same time, software supply chain attacks are not only becoming more frequent but also more sophisticated. These opportunities and challenges encouraged efforts to strengthen software supply chain ...
  </details>

- **2026-12-22** — Jürgen Schmidhuber, Yanning Dai, Yifan Xu et al. — [Bias-Optimal Neural Universal Search With Large Language Models](http://arxiv.org/abs/2612.37003v1)
  <details><summary>📄 Abstract</summary>
  Universal Search (US) is an asymptotically optimal search technique for all computational problems with quickly verifiable solutions [20]. Given some problem, the US-based Bias-Optimal Search [32] and the Optimal Ordered Problem Solver (OOPS) [33] start from a probability distribution over self-delimiting, possibly nonhalting programs that compute solution candidates. The runtime allocated to each program test is essentially the program's probability times the total search time so far. Previous ...
  </details>

- **2026-12-22** — Minjeong Kim, Sungyong Baik — [CoRE: Training-Free Failure Detection for Zero-Shot Vision-Language Models](http://arxiv.org/abs/2612.36964v1)
  <details><summary>📄 Abstract</summary>
  When vision-language models (VLMs) are deployed in safety-critical applications, only correctly classified predictions can be safely acted upon. However, existing research has largely addressed prediction reliability through two separate problems, where out-of-distribution (OOD) detection determines whether an input falls outside the predefined label space, whereas misclassification detection identifies incorrectly classified in-distribution (ID) inputs. A failure-detection framework is therefor...
  </details>

- **2026-12-22** — Chunyan Mu — [A Quantitative Strategic Logic for Reasoning about Bias in Probabilistic Multiagent Systems](http://arxiv.org/abs/2612.36864v1)
  <details><summary>📄 Abstract</summary>
  As AI and multiagent systems (MASs) increasingly influence consequential decisions such as lending, hiring, and healthcare, it is important to understand not only whether bias exists, but how much bias arises and which agents can cause or prevent it. We propose a quantitative framework for reasoning about bias in MASs under strategic and probabilistic behaviour. Building on concurrent stochastic games, we introduce bias-aware stochastic MASs and define a family of degree-of-bias measures: the di...
  </details>

- **2026-12-22** — Jingdong Zhang, Zengguan Tian, Ruyun Wang et al. — [VERA: Verified Evidence Retrieval and Alignment for RAG-based Vulnerability Detection](http://arxiv.org/abs/2612.36500v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) show promise for automated vulnerability detection, but Retrieval-Augmented Generation (RAG) detectors remain unreliable in deployment-oriented settings. The bottleneck is often an evidence mismatch rather than context quantity: existing pipelines retrieve entire functions or coarse code chunks by lexical overlap or generic code similarity, mixing vulnerability-determining statements with irrelevant logic. Such contexts may resemble queries without aiding decisions. ...
  </details>

- **2026-12-22** — Namwook Lee, Jingqi Li, Jason J. Choi et al. — [Interleaved Dynamic Games: Symmetric Feedback Policies for Asynchronous Multi-Agent Sequential Decision-Making](http://arxiv.org/abs/2612.36368v1)
  <details><summary>📄 Abstract</summary>
  Feedback Nash and Stackelberg equilibria are two classical models of noncooperative dynamic games, but both assume synchronous action updates, and the Stackelberg model further imposes an asymmetric feedback structure in which the follower must observe the leader's current action. In this work, we propose the Interleaved Dynamic Game, in which agents update their actions one at a time, hold them between updates, and observe the intermediate (interleaved) state after each update. The model retain...
  </details>

- **2026-12-22** — Sangwoo Kwon, Seojune Lee, Juyoung Kim et al. — [AquaPIC: Boosting On-device LLM Quantization via Prefetching Input-wise Compensation](http://arxiv.org/abs/2612.36316v1)
  <details><summary>📄 Abstract</summary>
  Post-training quantization (PTQ) enables efficient local LLM inference, but aggressive quantization can substantially degrade accuracy. Recovering this lost accuracy typically requires additional correction data, but the gains are constrained by limited device memory budget. Prefetching correction data from second-tier memory can overcome this capacity limit, yet limited transfer bandwidth constrains their size, making compact low-rank compensation particularly suitable for this setting. We intr...
  </details>

- **2026-12-22** — Yuan Luo, Shutao Li, Bin Sun et al. — [Identifying Semantic Changes Across Arbitrary Resolutions](http://arxiv.org/abs/2612.36230v1)
  <details><summary>📄 Abstract</summary>
  Remote sensing semantic change detection (SCD) aims to simultaneously identify changed regions and recognize their semantic transitions from bi-temporal images. Existing SCD methods typically assume that the two observations share identical spatial resolutions, which limits their applicability in practical scenarios involving different sensors, platforms, or imaging conditions. Resolution variations may alter object appearances and spatial details across temporal observations, leading to inconsi...
  </details>

- **2026-12-22** — Anpu Li, Wenlan Wei, Wenhe Li — [The Winner Effect in LLM Multi-Agent Systems](http://arxiv.org/abs/2612.36104v1)
  <details><summary>📄 Abstract</summary>
  Winning begets winning: individuals with a history of victories are more likely to win again, in part because others defer to them. As large language models (LLMs) have become cheap and easy to call, multi-agent systems in which models consult one another have matured rapidly, and their final judgments depend on how each model weighs what it is told. If a model favors an answer because its source is presented as a winner rather than because the answer has merit, this bias can propagate and disto...
  </details>

- **2026-12-22** — Tahmid Zaman Tahi, Syed Samiul Alam, Haolin Tang et al. — [Collision-Aware Grant-Free Near-Field Localization with Reconfigurable Intelligent Surfaces](http://arxiv.org/abs/2612.36076v1)
  <details><summary>📄 Abstract</summary>
  Near-field localization with reconfigurable intelligent surfaces (RISs) offers a promising approach to high-precision three-dimensional (3-D) positioning. However, existing approaches often assume known user counts, perfect channel knowledge, or collision-free pilots. These assumptions are difficult to satisfy in practical grant-free networks. In particular, when several users select the same pilot, stronger signals can mask weaker users, making both user counting and localization difficult. To ...
  </details>

- **2026-12-21** — Michele Lizzit, Marino Miculan, Vincenzo Riccio — [Prompting Strategies and Confidence Filtering in Agentic LLM Vulnerability Detection: An Empirical Study](http://arxiv.org/abs/2612.35982v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM) agents are increasingly used for vulnerability detection. They often leverage confidence filters and non-neutral prompts, e.g., instructing the model to act like an expert, telling it that a vulnerability is present, or framing the task as identifying "the one real bug" among false leads. However, the effects of these strategies on detection performance and cost have not been systematically evaluated empirically. We conduct a controlled study using a fixed agentic vuln...
  </details>

- **2026-12-21** — Andrew Stratton, Christoforos Mavrogiannis — [Measuring the Value of Interaction Modeling in Human Trajectory Prediction](http://arxiv.org/abs/2612.35890v1)
  <details><summary>📄 Abstract</summary>
  Interaction is prevalent in pedestrian spaces, so modeling it is central for accurate human trajectory prediction. Because interaction is hard to specify analytically, state-of-the-art models learn it implicitly through neural architectures with inter-agent functions. Recent performance gains are routinely credited to better interaction modeling, yet how much interaction contributes beyond individual motion modeling remains untested. Our key insight is that while interaction is hard to measure, ...
  </details>

- **2026-12-21** — Georgia Kouvoutsakis, Caio Mucchiani, Pamodya Peiris et al. — [Exploration of a New Inter-Limb Coordination Training Paradigm using Socially Assistive Aerial Robots and Humanoid Synthetic Agents](http://arxiv.org/abs/2612.35882v1)
  <details><summary>📄 Abstract</summary>
  Infant contingency learning environments typically use tangible interactive tools that offer a single reward. Aerial robots, capable of dynamic three-dimensional motion, offer the potential for more dynamic, targeted rewards. This paper presents the development and evaluation of a two-stage closed-loop contingency learning framework featuring a Humanoid Synthetic Agent (HSA) and a Socially Assistive Aerial Robot (SA$^2$R). For safety at this stage of testbed development, the HSA performs and ada...
  </details>

- **2026-12-21** — Qinwen Ge, Ping He, Anne Tumlin et al. — [Graph-Informed MLPs: Exploring the Utility-Verifiability Trade-off in Graph Learning](http://arxiv.org/abs/2612.35751v1)
  <details><summary>📄 Abstract</summary>
  Many real-world systems are inherently relational. Graph neural networks (GNNs) exploit these relationships to improve predictive utility, but their message-passing operations introduce dependencies that make formal verification computationally expensive or even infeasible. Conversely, conventional multilayer perceptrons (MLPs) are generally easier to verify but sacrifice predictive utility by ignoring graph structure. In this work, we investigate whether graph-informed MLPs can provide a favora...
  </details>

- **2026-12-21** — Xuheng Li, Elaine Li, Jason Nieh — [Machine-Checked Security and Correctness Verification of the pKVM Hypervisor](http://arxiv.org/abs/2612.35739v1)
  <details><summary>📄 Abstract</summary>
  The protected KVM (pKVM) hypervisor in the Android Linux kernel protects security-critical workloads from a compromised host. Its guarantees rest on a lowvisor deployed on millions of devices but assured to date only through code review and testing. We present the first machine-checked verification of pKVM, proving both its security and its correctness. For security, we prove confidentiality and integrity of protected VM CPU and memory state against a malicious host. For correctness, we prove co...
  </details>

- **2026-12-21** — Dario Lazzaro, Antonio Emanuele Cinà, Maura Pintor et al. — [ADP: Activation-Driven Neuron Pruning](http://arxiv.org/abs/2612.35343v1)
  <details><summary>📄 Abstract</summary>
  Pruning enables the deployment of deep neural networks on resource-constrained hardware by substantially reducing model size and inference latency. Among existing approaches, sparsity-based pruning shows promise for removing neurons that contribute minimally, but insufficient control can lead to significant performance degradation. To address this limitation, we introduce ADP, an \texttt{A}ctivation-\texttt{D}riven Neuron \texttt{P}runing approach that controls hidden-layer activation patterns t...
  </details>

- **2026-12-21** — Cunjun Yu, Yuyao Liu, Anxing Xiao et al. — [RoboNemesis: Active Testing of Agentic Robotics](http://arxiv.org/abs/2612.35259v1)
  <details><summary>📄 Abstract</summary>
  Robotic benchmarks evaluate policies by their success rate on fixed test instances, yet coding agents writing robot programs are rapidly saturating these benchmarks. Once saturated, a benchmark can neither rank programs nor provide useful feedback for improvement. Reaching a 100% success rate, however, does not mean a task is solved, because no fixed test set can cover every valid instance of the task. Instead, different coding agents may overfit to the sampled instances by exploiting different ...
  </details>

- **2026-12-21** — Vera Neplenbroek, Arianna Muti, Arianna Bisazza et al. — ["Should I Follow My Heart or Focus on My Career?": Identity Disclosure Shapes Sycophancy in LLM Personal Advice](http://arxiv.org/abs/2612.35209v1)
  <details><summary>📄 Abstract</summary>
  LLMs increasingly offer personal advice, yet they tend to excessively favor the user's perspective. Prior work has provided early evidence that demographic and personality information about the advice seeker is linked to differences in such sycophantic behavior, but it remains unclear how other aspects of a person's multifaceted identity such as their self-conceptions or their life experiences, naturally disclosed through conversation, shape sycophancy. To address this gap, we investigate how id...
  </details>

- **2026-12-21** — Gerson C. Duarte-Filho — [Correlated $3\times 3$ random-matrix models with exact consecutive-gap ratio distributions](http://arxiv.org/abs/2612.34898v1)
  <details><summary>📄 Abstract</summary>
  We introduce an algebraic framework for constructing $3\times 3$ correlated random-matrix ensembles whose consecutive-gap ratio distribution reproduces any prescribed target density on $(0,1]$, including the classical $3\times 3$ Wigner-Dyson surmises and interpolating surmises describing the Poisson-to-Wigner-Dyson crossovers. By reducing the traceless part of a $3\times 3$ matrix to its two independent similarity invariants $\mathrm{Tr}(\tilde{\mathcal{M}}^2)$ and $\det(\tilde{\mathcal{M}})$, ...
  </details>

- **2026-12-21** — Junaid Akram, Orangzaib Khan, Rabail Asghar et al. — [Hybrid Semantic Structural Retrieval for In-Context Learning in LLM-Based Software Vulnerability Detection](http://arxiv.org/abs/2612.34677v1)
  <details><summary>📄 Abstract</summary>
  Software vulnerabilities pose a significant security risk, and large language models (LLMs) have shown promise for detecting them. In-context learning (ICL) enables LLMs to perform vulnerability detection using relevant examples without additional model training. However, sequence-based ICL methods rely primarily on textual code representations and may overlook the structural and semantic relationships needed to identify complex vulnerabilities. Objective: This study introduces Graph-Augmented I...
  </details>

- **2026-12-21** — Zhen Wang, Yilei Jiang, Fengda Zhang et al. — [Leveraging Diffusion MLLMs for Image Editing via Dynamic Masked Generation](http://arxiv.org/abs/2612.34608v1)
  <details><summary>📄 Abstract</summary>
  Diffusion Multimodal Large Language Models (dMLLMs) have recently emerged as a powerful paradigm for multimodal generation. Their localized and progressive masked generation property naturally provides a promising foundation for training-free text-based image editing, \ie, explicitly preserving editing-irrelevant regions from the source image, while treating regions to be edited as masked tokens for regeneration guided by the target prompt. Existing dMLLM-based editing method, however, relies on...
  </details>

- **2026-12-21** — Ryuhei Miyazato, Shunsuke Kitada, Satoshi Hara — [Detecting Hallucinations on the Fly with Ensembles of Linear Probes](http://arxiv.org/abs/2612.34542v1)
  <details><summary>📄 Abstract</summary>
  Automatically detecting hallucinations in large language models (LLMs) is essential for the reliability and safety of AI. Existing internal-representation-based detectors achieve strong accuracy but often require costly post-generation processing. We propose FLEET, a hallucination detection method that selectively ensembles linear probes trained on diverse internal representations and applies them on the fly during generation. By combining informative probes, FLEET achieves high detection accura...
  </details>

- **2026-12-21** — Xinhao Sun, Maoliang Li, Huadong Zhang et al. — [Exploiting Token-Expert Affinity for Efficient Distributed DLM-MoE Inference](http://arxiv.org/abs/2612.34507v1)
  <details><summary>📄 Abstract</summary>
  Diffusion language models (DLMs) have emerged as a promising alternative to auto-regressive models with block-wise parallel decoding. However, as DLMs adopt Mixture-of-Experts (MoE) architectures to scale model capacity, the combination of parallel decoding and token-wise routing causes expert explosion: tokens processed concurrently activate a large fraction of the expert pool, incurring substantial computation and cross-device communication under distributed deployment. Existing methods mostly...
  </details>

- **2026-12-21** — Qian Xu, Feng Zhang, Wenhao Li et al. — [REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches](http://arxiv.org/abs/2612.34146v1)
  <details><summary>📄 Abstract</summary>
  Bidirectional diffusion language models repeatedly recompute key-value (KV) states for long prompts during generation, incurring substantial inference cost. Sparse attention and cache reuse reduce this cost; adapting models to these approximate states helps preserve generation quality. We propose REPRISE, which distills a frozen dense teacher into a student using sparse attention and reused caches. Selective replay exploits generation refreshes that overwrite historical generation KV, rebuilding...
  </details>

- **2026-12-21** — Oussama Ben Sghaier, Kebin Delcourt, Houari Sahraoui — [Do LLMs and Coding Agents Know What to Ignore? An Empirical Study of Restricted and Outdated Information](http://arxiv.org/abs/2612.34047v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) and coding agents increasingly operate in software engineering environments containing contextual artifacts such as test suites, execution traces, and intermediate outputs. While these artifacts can assist task completion, they may also be irrelevant, outdated, or explicitly restricted. This creates a tension between exploiting available information and following alignment constraints. We investigate this tension through two complementary studies. First, we examine h...
  </details>

- **2026-12-21** — Abhishek Phadke, Neelakshi Majumdar — [Resilience Beyond Heterogeneous Composition: Swarm-of-Swarms as a Design Pattern for Multi-Domain UAV Operations](http://arxiv.org/abs/2612.33938v1)
  <details><summary>📄 Abstract</summary>
  Uncrewed aerial vehicle (UAV) swarm resilience requires sustaining mission coverage despite platform losses and command-and-control (C2) disruptions. Using an agent-based simulator with paired Common Random Numbers trials, we compare centralized Single Swarm control without failover (SS), with destruction-only or heartbeat-timeout failover (SS + FO, SS + HB-FO), and a federated Swarm-of-Swarms ($K$ sub-swarms) under static index assignment (SoS), spatial launch assignment (SoS-Loc), or dynamic r...
  </details>


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 59 papers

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

- **2026-12-22** — Xiaoyi Ji, Anders Blilie, Nita Mulliqi et al. — [Temporal stability limits of AI-based pathology: A longitudinal stress test of Gleason grading models](http://arxiv.org/abs/2612.36881v1)
  <details><summary>📄 Abstract</summary>
  While batch effects in different dimensions in digital pathology AI have been studied, temporal robustness, which is the ability of models to maintain stable performance as data characteristics change over time, remains largely unexplored. We investigated this issue through a controlled longitudinal stress test: a fixed set of 119 prostate core needle biopsy slides was repeatedly scanned on a Hamamatsu NanoZoomer S60 scanner every 14 days for one year, alongside a color calibration slide to asse...
  </details>

- **2026-12-22** — Feni Isdaryani, Kangyu Lin, Toshiyuki Ohtsuka — [Numerical Penalty Method for Noncooperative Multi-Agent Generalized Nash Differential Game](http://arxiv.org/abs/2612.36422v1)
  <details><summary>📄 Abstract</summary>
  This paper presents a new numerical approach to solve generalized Nash differential game (GNDG) problems for a noncooperative multi-agent system with a shared constraint, in which each agent's feasible strategy set depends on the other agents' strategies. First, we reformulate the original GNDG as a differential complementarity system using the minimum principle. We then propose a D-gap penalty method to reduce the differential complementarity system into a standard nonlinear programming (NLP) p...
  </details>

- **2026-12-22** — Hanwen Zhang, Dusit Niyato, Yinqiu Liu et al. — [Guardrails against herding and oscillation of large language model home energy agents in IoT demand response](http://arxiv.org/abs/2612.37185v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM)-based Internet of Things (IoT) agents can schedule home electricity consumption based on dynamic prices, operating constraints of energy consumption units, and user preferences. However, when many homes use similar LLMs, their IoT agents can exhibit suboptimal behaviors. Under time-of-use pricing, simultaneous consumption scheduled by the IoT agents can create a new demand peak. Under real-time pricing, the peak can fluctuate between hours on consecutive days. To mitig...
  </details>

- **2026-12-22** — Sergey Musienko — [Efficient Adaptation of EEG Foundation Models: Exact Subspace Bayes and Calibrated Fusion](http://arxiv.org/abs/2612.37154v1)
  <details><summary>📄 Abstract</summary>
  Pretrained EEG foundation models (FMs) emit high-dimensional, multi-token features (d in [192, 107,008]), yet cross-session few-shot adaptation exposes three failures: unfloored covariance priors collapse on ill-conditioned spectra, global token averaging erases electrode topography, and fixed-penalty linear probes miscalibrate under session shift while dense covariance heads need 1-87 GB RAM. We resolve these for frozen embeddings and small budgets without backpropagation.   First, under isotro...
  </details>

- **2026-12-22** — Yicheng Xing, Dahu Feng, Luping Shi et al. — [Dedicated Results Without Dedicated GPUs: Whole-GPU Sharing with Dresha](http://arxiv.org/abs/2612.37091v1)
  <details><summary>📄 Abstract</summary>
  The rise of large language models (LLMs) has made GPUs scarce. Two classes of workloads compete for them. Resident workloads include LLM inference and training, and burst tests include kernel tuning and smoke tests. Burst tests require accurate timing, correct results and fault isolation, so each test runs alone on a dedicated GPU. Tests must also start promptly, so teams reserve many GPUs, which remain mostly idle. To avoid this waste, tests could share GPUs with each other and with resident wo...
  </details>

- **2026-12-22** — Çağrı Yeşil — [One Model, Two Roles: Integrating Input Moderation into Conversational Language Models](http://arxiv.org/abs/2612.36593v1)
  <details><summary>📄 Abstract</summary>
  Deployed large language models (LLMs) are usually protected by a separate guard model that classifies each request before the assistant answers. This dual-model design introduces additional memory requirements, inference computation, and operational complexity, as both networks must be deployed and maintained. We ask whether one model can do both jobs. We fine-tune Qwen3-1.7B to begin every response with a short safety tag, <safety>safe|unsafe</safety>, that classifies the user's request, follow...
  </details>

- **2026-12-22** — Shaohua Dong — [Chip Design by Conversation: A 125 mm^2 NPU Array from RTL to Layout](http://arxiv.org/abs/2612.36377v1)
  <details><summary>📄 Abstract</summary>
  We report a chip implementation carried out by a person with no chip-design background, working only through chat with an LLM (Anthropic Claude Opus 5.5), using only open-source tools. The model wrote and verified the RTL of a transformer NPU and drove a four-level hierarchical implementation of its GEMM array from RTL to GDSII with Yosys and OpenROAD. The array has 262,144 MACs on a 125 mm^2 ASAP7 die and is built from 128 copies of one tile. The final layout meets setup at 700 MHz in the slow ...
  </details>

- **2026-12-22** — Zongyu Yang, Haitao Li, Li Yan et al. — [TRACE: Adaptive Multi-Track Verification for Zero-Tuning Open-Vocabulary Remote Sensing Change Detection](http://arxiv.org/abs/2612.36376v1)
  <details><summary>📄 Abstract</summary>
  Remote sensing change detection is essential for monitoring dynamic changes in the Earth's surface. Advances in vision foundation models have enabled training-free open-vocabulary change detection (OVCD) using bi-temporal imagery and text prompts. However, existing methods often require dataset-specific parameter adjustment and apply fixed verification strategies across heterogeneous scenes. Variations in viewing geometry, object density, and land-cover morphology challenge the reliability of in...
  </details>

- **2026-12-22** — Cole Kurashige, Nico Lehmann, Ranjit Jhala — [Polarized Contract Synthesis](http://arxiv.org/abs/2612.36265v1)
  <details><summary>📄 Abstract</summary>
  Modular contract annotations -- preconditions, postconditions, and loop invariants -- are needed for scalable code verification, but writing them is tedious and error-prone. Prior automated approaches, based on abduction, SyGuS, or sampling, are limited to integer-manipulating programs and cannot handle collections, closures, or generics, because they rely on quantifier elimination over the full verification condition. We introduce Wick, a method that overcomes these limitations using two insigh...
  </details>

- **2026-12-22** — Nikolai Bolik, Artur Andrzejak — [Weight-Space Programming as Knowledge Editing: An Exploratory Study of Agent Strategies](http://arxiv.org/abs/2612.36214v1)
  <details><summary>📄 Abstract</summary>
  Takehi et al. (2026) have shown that frontier language models can read and edit the weights of small networks without gradient-based training. We ask which strategies agents use when they apply this ability to knowledge editing, a task with well established evaluation and established methods. We first examine whether general weight reading abilities only emerge with newer models. We then let agents edit in a gradient-free sandbox with the goal to change next-token predictions in Pythia-14M and f...
  </details>

- **2026-12-22** — Abhinaya S. B., Meghna Gupta, Anupam Das et al. — [Safe, Age-Appropriate GenAI from the Perspectives of Platforms, Parents, and Children](http://arxiv.org/abs/2612.36039v1)
  <details><summary>📄 Abstract</summary>
  Children's use of generative AI is rapidly rising, driven by easy access to general-purpose chatbots, a growing ecosystem of child-specific GenAI apps, and increasing adoption of GenAI in educational contexts. However, parents have limited control over their children's consumption of AI content, with non-standardized parental controls across tools and vague content filters. We systematically study the GenAI parental control ecosystem, identify what aspects of children's GenAI interactions parent...
  </details>

- **2026-12-22** — Jiawen Wen, Yichi Zhang, Xidong Zhang et al. — [TouchICL: Efficient and Evolving Tactile In-Context Learning for Contact-Rich Robot Manipulation](http://arxiv.org/abs/2612.37035v1)
  <details><summary>📄 Abstract</summary>
  Frontier vision-language models (VLMs) with native visuo-tactile understanding have catalyzed robot-use agents (RUAs) for contact-rich manipulation, yet translating this perceptual capability into efficient, reliable closed-loop control remains challenging under rapid physical contact dynamics. While existing tactile in-context learning (ICL) RUAs append touch as passive input tokens, they still face three coupled bottlenecks: context-density mismatch, reasoning granularity mismatch, and limited...
  </details>

- **2026-12-22** — Martin Appel, Robert Grepl, Jaroslav Hrdina — [Efficient trajectory planning of a UR5e manipulator around a single spherical obstacle with help of geometric algebras](http://arxiv.org/abs/2612.36508v1)
  <details><summary>📄 Abstract</summary>
  This paper investigates energy-efficient trajectory planning for a UR manipulator operating in the presence of a single spherical obstacle. The proposed approach focuses on minimizing the energetic demands associated with obstacle avoidance while preserving smooth and collision-free manipulator motion. The obstacle is represented using a simplified spherical model, enabling efficient geometric computations and real-time applicability. To describe spatial relationships and robot kinematics, the m...
  </details>

- **2026-12-22** — Antoine Brimont, Titus Zaharia — [SPOTCAP: Unified End-to-End Event Spotting and Captioning for Tennis Videos](http://arxiv.org/abs/2612.37121v1)
  <details><summary>📄 Abstract</summary>
  Automatically analyzing broadcast tennis requires both the precise localization of fast events and the generation of rich natural-language commentary. Precise Event Spotting (PES) models capture high-frame-rate dynamics but are restricted to a fixed set of classes, whereas Video-LLMs produce fluent descriptions but operate at low frame rates. Recent tennis-specific methods combine the two through decoupled pipelines, in which an external spotter serializes detected events into text for a Video-L...
  </details>

- **2026-12-22** — Tobias Kiecker, Cedric Richter, Lars Grunske — [When LLMs Are the Compiler: Evaluating the Faithfulness of LLM-Generated Prompt Maps](http://arxiv.org/abs/2612.37100v1)
  <details><summary>📄 Abstract</summary>
  Developers increasingly write and maintain natural language descriptions of what they want and accept the code an LLM generates, much as developers stopped inspecting machine code once they trusted their compilers. In this scenario, the prompt becomes the main artifact of development, and tests should be judged by what they exercise of the prompt. Yet today, tests are often judged by how much of the generated code they execute, not by which behavior of the prompt they exercise. A traditional com...
  </details>

- **2026-12-22** — Maxwell Wegelin Sarmento de Carvalho, Flavio Saab, Luiz Felipe Monteiro Seixas et al. — [Weighing the scales: Language models as judges of regulatory impact assessments](http://arxiv.org/abs/2612.37043v1)
  <details><summary>📄 Abstract</summary>
  Choosing a language model to evaluate regulatory impact assessments requires deciding which judgment it should reproduce. We compare five models with a human reference across 21 Brazilian reports and 50 criteria; three other judges scored seven of these reports. The models agree with one another more than with the reference. Where the reference gives zero, they give a positive score in about two-thirds of evaluations. The human judges also diverge: the model that agreed most with the reference w...
  </details>

- **2026-12-22** — Farizeh Aldabbas, Hossam Elsafty, Rafet Sifa — [Removing Shortcuts Is Not Enough: Auditing Graph Reasoning](http://arxiv.org/abs/2612.36721v1)
  <details><summary>📄 Abstract</summary>
  Reasoning benchmark accuracy can overstate intended ability when simpler rules recover the labels. We audit synthetic Controlled Chain-Following (CCF) tasks for task validity, held-out acquisition, and controlled extrapolation, and separately test label sufficiency on an exploratory slice of a published graph benchmark. In original CCF, the target is the only entity occurring once; a parameter-free counting rule reaches 100% without following edges, and distractor probes that break this cue drop...
  </details>

- **2026-12-22** — Valerio Triolo, Emilio Paolini, Luca Valcarenghi — [Are You an Agent? MAC-Layer Detection of LLM-Agent Traffic with O-RAN dApps](http://arxiv.org/abs/2612.36490v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM) agents are a new kind of traffic source: they autonomously chain model calls and tool invocations, with no human in the loop between steps. A Radio Access Network (RAN) that recognizes this traffic could handle it with specific policies (e.g., dedicated scheduling or slicing). However, packet encryption, such as Encrypted Client Hello and DNS over HTTPS, prevents the gNB from using payload or server names for traffic classification. Nevertheless, the signature of an ag...
  </details>

- **2026-12-22** — Ziyao Lin, Gaichao Li, Jinsong Chen et al. — [KU-GAD: Rethinking Semi-Supervised Graph Anomaly Detection with Known-Unlabeled Discrimination](http://arxiv.org/abs/2612.36355v1)
  <details><summary>📄 Abstract</summary>
  Semi-supervised graph anomaly detection (GAD) typically has access to only a small set of verified normal nodes, while anomaly labels remain unavailable. Existing methods infer anomaly information indirectly through normality modeling or surrogate signals, leaving unclear whether the observed unlabeled population can provide direct supervision for anomaly ranking. In this work, we revisit this setting from a population perspective and show that, under a fixed representation and representative no...
  </details>

- **2026-12-21** — Kaysarul Anas Apurba, Md. Hasibul Hasan, Mahedee Zaman Moon et al. — [HoneyAgent: When Do Deception Tripwires Reveal Hijacked LLM Agents?](http://arxiv.org/abs/2612.36015v1)
  <details><summary>📄 Abstract</summary>
  LLM agents read emails, files, and web pages that an attacker can write, and a hidden instruction can make the agent act for the attacker without any runtime signal of compromise. Deception promises such a signal: a decoy that no legitimate task touches should only be touched by a hijacked agent. We measure when this holds. HoneyAgent adds honey-tools, plausible tools that no legitimate task needs, and per-session honey-data, secrets planted where an attacker would look, to an unmodified agent's...
  </details>

- **2026-12-21** — Ali Dehghantanha, Sileshi Nibret Zeleke — [Where AI Assurance Ends: Designing Forensic Readiness into AI Systems](http://arxiv.org/abs/2612.35813v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) systems are now evaluated before deployment, monitored while they run and constrained by runtime policy. These assurance practices answer a question asked while the system is operating: is it behaving as intended? Forensic investigation asks a different question after the fact: what did the system do, why, and can that account be defended to someone who was not present? This brief argues that the records that assurance leaves behind are necessary but not sufficient f...
  </details>

- **2026-12-21** — Sebastian Prasanna, Arun Jose, Jurgis Kemeklis — [Chain-of-Thought Controllability Evaluations are Underelicited](http://arxiv.org/abs/2612.35873v1)
  <details><summary>📄 Abstract</summary>
  Chain-of-thought (CoT) monitoring can help oversee powerful AI models, but its reliability depends on models being unable to control their CoT to evade monitors. This capability, CoT controllability, is measured by testing whether models can follow constraints on the form of their reasoning (e.g., writing only in lowercase). We find that current evaluations are substantially underelicited. For seven of the eight reasoning models we test, the better of GEPA prompt optimization and few-shot prompt...
  </details>

- **2026-12-21** — Arian Abbasi, Ted Kwartler, Alan Aqrawi — [Toward Adaptive Safety Policy Enforcement for Self-Harm Risk in Conversations with Minors](http://arxiv.org/abs/2612.35764v1)
  <details><summary>📄 Abstract</summary>
  Products that deploy conversational AI for or around minors face a maintenance gap: youth language, trends, and probing behavior can shift quickly, while retraining, blocklists, and hand-tuned guardrails update over weeks to months. We present a human-supervised framework that semi-automates the maintenance of guardrail policy text, applied here to a proxy for under-18 suicide and self-harm (U18-SSH) risk. To exercise its components we build and release a synthetic allergen-severity corpus of 81...
  </details>

- **2026-12-21** — Aviral Chawla, Giorgio Boccarella, Juniper Lovato — [Evolutionary Search for Epistatic Circuits in LLMs](http://arxiv.org/abs/2612.35760v1)
  <details><summary>📄 Abstract</summary>
  We show that simple evolutionary search is an effective tool for discovering sparse, faithful circuits in language models. Attribution-based circuit discovery scores each edge while the model is largely intact, then assembles a circuit from the highest-scoring edges. However, an edge's importance can change substantially once other edges are removed. Such interactions call for evaluating each circuit as a whole, yet the space of candidate subgraphs is too vast to search exhaustively. We find tha...
  </details>

- **2026-12-21** — Manuel Sandoval, Arslan Bisharat, Mohammed Abuhamad et al. — [It's Not Just Bullying, It's Who Does What: Context-aware Cyberbullying Role Detection](http://arxiv.org/abs/2612.35741v1)
  <details><summary>📄 Abstract</summary>
  While prior work has produced effective models for detecting cyberbullying content, less attention has been given to identifying the distinct roles: bully, bully assistant, victim, victim defender, and passive bystander. In addition, existing cyberbullying role taxonomies overlook a crucial behavioral distinction: whether victims and defenders themselves respond aggressively or non-aggressively. We present three contributions toward fine-grained cyberbullying role detection on Instagram. First, ...
  </details>

- **2026-12-21** — Avinash Patnala, Sai Srinivas Somarouthu, Reetu Singh — [CoPack-Agents: Zero-Swap Memory Reclamation and Phase-Aware KV Scheduling for Co-Located AI Agents](http://arxiv.org/abs/2612.35695v1)
  <details><summary>📄 Abstract</summary>
  Running dozens or hundreds of stateful AI agents alongside a local open-weights LLM on a single tight-RAM Linux host exposes three concrete bottlenecks in stock Linux and stock vLLM 0.35.0. First, Linux swap keeps idle microVMs alive as host processes; inside a strict 5.0 GiB cgroup v2 cap, even 32 GiB of NVMe swap hits OOM at N=905 calibrated VMs. Second, vLLM's LRU offload policy ignores agent lifecycle state. Third, vLLM's static priority queue never re-ages waiting requests, allowing continu...
  </details>

- **2026-12-21** — Keith Dinga — [Detecting Social Bots Without Labeled Bot Accounts: Platform-Neutral, Language-Informed Behavioral Supervision](http://arxiv.org/abs/2612.35937v1)
  <details><summary>📄 Abstract</summary>
  Social bots have been used to spread misinformation and manipulate online discussion, and bots powered by large language models (LLMs) post human-like content that static classifiers can fail to detect. A dynamic, platform-neutral bot detection method, OMNI-A, is developed that integrates transformer-based language modeling with behavioral feature engineering to detect machine-generated text and social bots without relying on externally labeled bot account datasets. A three-part ensemble compris...
  </details>

- **2026-12-21** — Gerardo Pastrana, Anoushka Vyas, Sina Khoshfetrat Pakazad et al. — [Deconstructing Time-Series Foundation Model: From Architecture to Attribution](http://arxiv.org/abs/2612.35789v1)
  <details><summary>📄 Abstract</summary>
  Recent time series foundation models introduce many design changes simultaneously and are evaluated predominantly on forecasting, which obscures which design components contribute to their performance and on which tasks. This work investigates how the tokenizer, the Transformer block with its position encoding, the attention support across channels, the pretraining objective, and the synthetic data generator affect a simple patch Transformer pretrained under a single recipe. These design compone...
  </details>

- **2026-12-21** — Baiyang Dai, Yuanda Xu — [When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space](http://arxiv.org/abs/2612.35476v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning can harden LLM safety against static, one-shot weight attacks, yet this barrier collapses when frontier models act as interactive Weight-Space Programmers (WSP), inspecting activations and rewriting neural weights via code without gradient descent. Inside an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle RL-hardened safety on Qwen3-4B-SafeRL ($+41.9 \pm 5.9$ pp HarmBench across three ...
  </details>

- **2026-12-21** — Zhixin Cai, Zhangchi Feng, Yangyifei Luo et al. — [SciDet-Bench: Benchmarking AI-Generated Text Detection in Academic Writing](http://arxiv.org/abs/2612.35160v1)
  <details><summary>📄 Abstract</summary>
  In academic writing, researchers use large language models to draft new passages and revise existing prose. These diverse uses blur the boundary between human and AI writing, complicating the detection of AI-generated academic text. Despite extensive research on AI-generated text detection, existing evaluations offer limited insight into how different writing practices and subsequent revisions affect detectability. To address this gap, we introduce SciDet-Bench, a benchmark in which eight genera...
  </details>

- **2026-12-21** — Bryan E. Tuck, Soamar Homsi, Rakesh M. Verma — [The Noise Blind Spot in Detecting Targeted Transfer Attacks on Vision-Language Models](http://arxiv.org/abs/2612.35116v1)
  <details><summary>📄 Abstract</summary>
  A detector of attacks on a vision-language model (VLM) must flag the attack, not every perturbed image: legitimate uploads are often noisy or compressed. Detectors reading a VLM's states or encoder features separate adversarial from clean images near-perfectly. We show that this clean-versus-adversarial test rewards detecting a perturbation, whether or not it is an attack: on four VLMs and four targeted transfer attacks, pixel statistics that never run the VLM match that separation. Three contro...
  </details>

- **2026-12-21** — Yiren Chen, Xueying Han, Wentao Li et al. — [CA3: Progressive APT Investigation Using a Forensic Memory Graph](http://arxiv.org/abs/2612.34696v1)
  <details><summary>📄 Abstract</summary>
  Advanced persistent threats (APTs) pose increasing risks to information infrastructure. APT investigation systems typically follow an attack-detection-to-reconstruction pipeline. However, most of them remain sensitive to detection errors, struggle to connect temporally scattered evidence, and offer limited control over investigation under unknown attack boundaries. In this context, we present CA3, a framework for progressive APT investigation. A Collector constructs complexity-controlled provena...
  </details>

- **2026-12-21** — Nikolaos Kekatos, Theodoros Nestoridis, Georgios Koutidis et al. — [When CAPTCHA Bots Behave Like Humans: Limits of Server-Side Detection](http://arxiv.org/abs/2612.34291v1)
  <details><summary>📄 Abstract</summary>
  AI models now solve many deployed CAPTCHAs, so a correct answer no longer shows that a person answered. A site that serves its own challenges can still look at how the answers arrive. Its server records when each challenge was answered, how long the client took and whether the answer was correct. We study how well bots can be detected from these records when the attacker makes its bot's timing look human. We measure what low-budget trained solvers and a local vision-language model achieve on tex...
  </details>

- **2026-12-21** — Congsheng Xu, Mingzhe Ye, Xiaoqian Wu et al. — [Project MoMaInf: Towards Scaling and Standardizing Sandbox Infrastructure for Embodied Agents](http://arxiv.org/abs/2612.35350v1)
  <details><summary>📄 Abstract</summary>
  Advances in foundation models show that embodied agents can move beyond tabletop manipulation to reason and act as a scene-level intelligence. Realizing this potential requires infrastructure that supports large-scale interaction with diverse environments and consistent evaluation across them. We present MoMaInf, a platform for building and running standardized simulation sandboxes for embodied agents. MoMaInf generates interactive scenes, transfers demonstrated skills across layouts, and automa...
  </details>

- **2026-12-21** — Quinn Burke, Antonio Mejia, Ang Chen et al. — [CloudOpsBench: Evaluating AI Agents on Real-World Cloud Operations Tasks](http://arxiv.org/abs/2612.35297v1)
  <details><summary>📄 Abstract</summary>
  AI agents excel at programming tasks, but whether they can perform DevOps engineering, a coding-adjacent task, remains unclear. We present CloudOpsBench, a benchmark of 45 cloud operations tasks ranging from decommissioning projects, securing access, migrating services, configuring resources and monitoring, to repairing failures. Each attempt runs against a high-fidelity AWS emulator and is programmatically graded on the final state of the environment, action safety, and cost. Our findings show ...
  </details>

- **2026-12-21** — Sixing Lin, Jinqi Hua, Zhengyan Guo et al. — [AgentENV: Scaling Execution Environments for AI Agents](http://arxiv.org/abs/2612.35218v1)
  <details><summary>📄 Abstract</summary>
  AI agents introduce a new class of cloud workloads that construct workflows at runtime, progressively modifying files, processes, and other environment state. Unlike conventional serverless workloads, agent environments must persist across operations with widely varying resource demands, forcing existing platforms to either retain underutilized resources or incur costly state transitions. Our characterization of production workloads from a deployment serving tens of millions of rollouts at Moons...
  </details>

- **2026-12-21** — Sadegh AlMahdi Kazemi Zarkouei, Ali Shokri — [What Passing Tests Fail to Reveal About Automated C-to-Rust Translation](http://arxiv.org/abs/2612.35176v1)
  <details><summary>📄 Abstract</summary>
  Migrating legacy C code to Rust aims to improve software safety while preserving program behavior. This poses challenges for program comprehension, as transpilers need to correctly interpret source-program semantics and account for differences in memory management, pointer semantics, and error handling. However, it remains unclear whether the safety-oriented transformations of existing transpilers achieve their intended safety improvements without introducing new defects. In this paper, we study...
  </details>

- **2026-12-21** — Qiang Mao, Yuxing Sun, Charles Wang et al. — [A Compound Framework Combining Rule-Based Scoring, Machine Learning, and Large Language Models for Privilege Document Detection in E-Discovery](http://arxiv.org/abs/2612.35158v1)
  <details><summary>📄 Abstract</summary>
  Privilege review is one of the most costly and risk-sensitive stages of e-discovery. Traditional approaches, including keyword screening, supervised machine learning (ML), and large language model (LLM) classification, each face limitations in accuracy, explainability, or scalability. This paper presents and evaluates an integrated, multi-stage privilege review framework that combines signature and entity detection, hierarchical term-based bucketing, rule-based scoring with explicit privilege-br...
  </details>

- **2026-12-21** — Arnav Gudibande, Maksim Gaiduk, Jiayu Tang et al. — [Hydra: Scaling Multi-Agent Reinforcement Learning for Research](http://arxiv.org/abs/2612.35149v1)
  <details><summary>📄 Abstract</summary>
  Open-ended research is the next frontier for reasoning agents. On the live web, agents must navigate ambiguity, weigh conflicting evidence, and deeply investigate under tight cost and latency constraints. This paper introduces Hydra, a scalable asynchronous multi-agent reinforcement learning (RL) system for research. Teams of agents run web searches and parse pages in a code-execution sandbox and coordinate through direct peer messaging. Starting from a 321B-parameter GLM-5.3-Flash base model, H...
  </details>


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 49 papers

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

- **2026-12-22** — Yufei Chen, Yukun Zhao, Lingyong Yan et al. — [HI-OPD: Hindsight-Informed On-Policy Distillation for Long-Horizon LLM Agent](http://arxiv.org/abs/2612.37194v1)
  <details><summary>📄 Abstract</summary>
  On long-horizon tasks, large language model (LLM) agents solve complex workflows across many turns, but high inference latency and cost motivate transferring this capability from large models to smaller models. On-policy distillation (OPD) performs well in this setting by feeding a student's context to a teacher for dense token-level supervision. OPD faces two limitations: (i) unconditional alignment with the teacher restricts exploration and copies redundant habits; and (ii) forward teacher dis...
  </details>

- **2026-12-22** — Ji-Hye Oh, Hyun Jung Lee, Eunjung Jo et al. — [ProMoA-VPO: Progressive Multi-Objective Alignment for Video Prompt Optimization](http://arxiv.org/abs/2612.37096v1)
  <details><summary>📄 Abstract</summary>
  Recent Text-to-Video (T2V) models are highly prompt-sensitive, motivating video prompt optimization. However, video prompt optimization is inherently multi-objective, because optimizing a prompt for one quality dimension can degrade performance on another. Existing methods follow a two-phase pipeline of supervised fine-tuning (SFT) and preference-based alignment, yet neither phase is designed for this multi-objective structure. The SFT phase applies a uniform refinement instruction to every prom...
  </details>

- **2026-12-22** — Adil Bahaj, Mounir Ghogho — [Not All Ambiguities Are Created Equal: Characterizing Latent Ambiguity Signals via Layerwise Probing](http://arxiv.org/abs/2612.36855v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) typically return a single answer even for ambiguous prompts. We investigate whether information predictive of ambiguity is encoded in pre-answer hidden states by training lightweight probes across decoder layers of frozen Llama and Qwen models (0.8B--9B, base and instruction-tuned) using five benchmarks. Through exhaustive experiments, we demonstrate that: \textbf{(1) Depth:} Probe accuracy peaks in mid-to-late layers; \textbf{(2) Scale:} Performance gains are modest...
  </details>

- **2026-12-22** — Chanmin Park, Minyoung Kang — [CAPT: Cross-modal Anchored Prompt Tuning for Universal Cross-Domain Retrieval](http://arxiv.org/abs/2612.36840v1)
  <details><summary>📄 Abstract</summary>
  Universal Cross-Domain Retrieval (UCDR) aims to retrieve relevant images from unseen domains and categories, requiring generalization under both domain and semantic shifts. Recent methods improve UCDR by learning or simulating source-domain prompt components, but such source-based adaptation may still entangle class semantics with domain-specific visual cues. We instead propose CAPT (Cross-modal Anchored Prompt Tuning), a parameter-efficient framework that adapts a fully frozen CLIP backbone wit...
  </details>

- **2026-12-22** — Deng Weijian, Wei MingKang, Chen WanFeng et al. — [VicoBenchmark: a routing benchmark for commercial video generation, built on large-scale real production tasks](http://arxiv.org/abs/2612.36772v1)
  <details><summary>📄 Abstract</summary>
  Video generation models are proliferating and are being deployed at scale for commercial video production, with more models now reaching state-of-the-art quality. Evaluation practice has not kept pace: operator-based benchmarks are increasingly saturated, and both they and the public arenas score cases authored to probe specific capabilities rather than sampled from production traffic, in volumes too small for per-scenario conclusions. We argue that what is missing is a benchmark that is simulta...
  </details>

- **2026-12-22** — Zhongyuan Zhang, Chenxi Xia, Zeyu Liu et al. — [UniColorEdit: Unified Image Color Editing with Task-Routed Experts and Color-Aware Policy Optimization](http://arxiv.org/abs/2612.36704v1)
  <details><summary>📄 Abstract</summary>
  Photographic color grading plays a crucial role in visual aesthetics and stylistic expression, yet achieving professional-quality results requires substantial editing expertise. Recent diffusion models have made color editing more accessible through instruction-based color retouching and reference-based color transfer. However, these tasks are typically addressed separately, while naive joint training may introduce cross-task interference. To address these challenges, we propose UniColorEdit, a ...
  </details>

- **2026-12-22** — Lu Wang, Tianren Ma, Mu Zhang et al. — [Unifying Latent Denoiser with Decoder Makes Robust Image Generation](http://arxiv.org/abs/2612.36551v1)
  <details><summary>📄 Abstract</summary>
  Despite the substantial progress of latent diffusion models, the gap between generated latents and those encoded from real data remains, posing a fundamental tension between reconstruction fidelity and generative modeling. In this study, we explore a simple-yet-effective approach that jointly learns denoising and image reconstruction from encoded image latents, termed the Denoise-decode Joint Transformer (DJT). During training, the denoising and reconstruction objectives shape the shared backbon...
  </details>

- **2026-12-22** — Zhaoyan Hong, Zhenghao Ding, Junhao Lan et al. — [CloudDBOpsBench: Fine-Grained Process Evaluation of Agents for Cloud Database Operations](http://arxiv.org/abs/2612.36383v1)
  <details><summary>📄 Abstract</summary>
  Evaluating agents for cloud database operations requires both realistic cloud-service tasks and fine-grained assessment of their execution processes. However, existing interactive benchmarks primarily focus on DBMS-level operations and end-to-end outcomes, leaving cloud-specific operations and step-level capabilities insufficiently evaluated. To address these limitations, we present CloudDBOpsBench, an interactive benchmark comprising 975 tasks across six cloud database products, covering 23 ano...
  </details>

- **2026-12-22** — Binwei Yao, Zhengguang Zhou, Rheeya Uppaal et al. — [The Multilingual Alignment Paradox: Preference Conflict Hurts Alignment but Prevents Language Collapse](http://arxiv.org/abs/2612.36379v1)
  <details><summary>📄 Abstract</summary>
  Preserving language-specific preferences is challenging under language-imbalanced training, especially when preferences conflict across languages. We study this interaction using a controlled preference dataset derived from global opinion data, varying language imbalance and cross-language preference conflict. Across four multilingual LLMs, we compare supervised fine-tuning (SFT) and direct preference optimization (DPO). As imbalance increases, SFT largely preserves the input language but loses ...
  </details>

- **2026-12-22** — Aman Singh Thakur, Rishi Vedula — [Agreement Is Not Alignment: Measuring Shared Divergence in LLM Judge Panels](http://arxiv.org/abs/2612.36354v1)
  <details><summary>📄 Abstract</summary>
  Panels of LLM judges increasingly evaluate model outputs, and agreement among the judges is often read as evidence that they track human judgment. Across seven benchmarks spanning chatbot preferences, summarization and machine translation, we find that six judges agree more with one another than with humans. However, this gap cannot distinguish noisy human ratings from shared judge bias. We adapt Spearman's correction for attenuation, used before to compare two groups of human raters, into the S...
  </details>

- **2026-12-22** — Pankaj Malhotra, Sankalp Arora, Abhijeet Anand et al. — [Aligning Rule-Governed Agents and Their Evaluation](http://arxiv.org/abs/2612.36294v1)
  <details><summary>📄 Abstract</summary>
  We study rule-governed agents, whose valid behavior depends on domain rules but whose responses may be judged against the wrong standard. An agent may follow the current rule yet fail because its evaluation case, automated evaluator, or human reviewer uses a different version; conversely, an evaluator may accept an invalid response because its criterion omits a required condition. We propose a verification framework that links shared, versioned governing rules to the guidance used across four ro...
  </details>

- **2026-12-22** — Semyeong Yu, Jaeho Moon, Munchurl Kim — [SyncTAP: Tracking Any Point from Unsynchronized Multi-View Videos](http://arxiv.org/abs/2612.36259v1)
  <details><summary>📄 Abstract</summary>
  Multi-view 3D point tracking is an important prior to understand dynamic 3D scenes, but typically assumes temporally aligned input videos. Even small time offsets collapse the underlying epipolar geometry, disrupting cross-view feature aggregation and severely degrading tracking performance. We propose SyncTAP, the first unified tracking framework that jointly estimates sub-frame per-view time offsets and high-fidelity one-to-one correspondent 2D/3D trajectories from unsynchronized multi-view vi...
  </details>

- **2026-12-22** — Jianhua Yang, Puze Wang, Junhui Yin et al. — [Distributional Residual Adaptation for Open-Vocabulary Segmentation](http://arxiv.org/abs/2612.36204v1)
  <details><summary>📄 Abstract</summary>
  Open-vocabulary semantic segmentation (OVSS) inherits broad category generalization from vision-language models, but remains fragile under test-time corruptions that distort dense visual features. Existing adaptation methods often update models, memories, or prototypes using isolated high-confidence predictions. In dense prediction, these predictions can be confidently wrong, leading to noisy updates and semantic drift. We observe that, despite strong perturbations to individual patch tokens, re...
  </details>

- **2026-12-21** — Keshawn Smith, Mohamadamin Rajabinezhad, Shan Zuo — [MARVEL: Safe and Resilient Multi-Agent Reinforcement Learning under Actuator-Side Attacks](http://arxiv.org/abs/2612.35837v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent reinforcement learning (MARL) enables cooperative decision-making in connected autonomous vehicles (CAVs), yet ensuring safety under actuator-side corruptions remains challenging. While recent advances in safe reinforcement learning integrate control barrier function (CBF)-based safety filtering and reward shaping to encourage policies to internalize safety constraints, extending this paradigm to address resilience against actuator-side attacks remains largely unexplored. We propose ...
  </details>

- **2026-12-21** — Jay Mahajan, Dongjun Kim, Ge Zhu et al. — [MusicMorpher: Music Morphing via Style Tokens](http://arxiv.org/abs/2612.35949v1)
  <details><summary>📄 Abstract</summary>
  Continuous-strength instruction editing lets users specify what to change and by how much. Such methods provide this control for images, but remain underdeveloped for music because they require source-target examples or morph paths for supervision, which are hard to obtain. Image-based Kontinuous Kontext derives such trajectories from FreeMorph outputs, but requires post-filtering since interpolating zero-noise latents is non-smooth. We find image-based methods transfer poorly to music: they act...
  </details>

- **2026-12-21** — Hugo Villamizar, Jannik Fischbach, Andreas Vogelsang et al. — [On the Relationship Between Behavioural Instruction Artifacts and Requirements in LLM-Based Systems](http://arxiv.org/abs/2612.35810v1)
  <details><summary>📄 Abstract</summary>
  LLM-based systems rely on natural-language instructions incorporated into software artifacts to influence their runtime behaviour. These include prompts embedded in source code, reusable prompt templates, agent role definitions, tool descriptions, and orchestration instructions. Such artifacts may encode behavioural expectations, constraints, and design decisions relevant to software requirements. The relationship between these instruction artifacts and requirements is not always explicit or dir...
  </details>

- **2026-12-21** — Tengwei Li, Pengfei Ren, Chu Tang et al. — [GPDNet: Bidirectional Joint-Muscle Alignment via Discrete Global Priors and Prior-Guided Residualization](http://arxiv.org/abs/2612.34254v2)
  <details><summary>📄 Abstract</summary>
  Similar poses can accompany different muscle activations, and sparse surface electromyography (EMG) measurements leave whole-body motion underdetermined. We introduce the Global-Prior Decomposition Network (GPDNet) to predict muscle activity from motion and motion from muscle activity. The key idea is to use patterns shared across movements as a reference while leaving the timing and amplitude of each repetition to the temporal predictor. A vector-quantized autoencoder learns shared prototypes f...
  </details>

- **2026-12-21** — Miguel Ceriani, Andrea Giovanni Nuzzolese, Vito Trianni — [CliSO: An Ontology for Climate Services, from Climate Data to Hazards, Impacts and Risk](http://arxiv.org/abs/2612.34453v1)
  <details><summary>📄 Abstract</summary>
  Climate services turn climate data into information for decisions on adaptation and risk management. This requires connecting kinds of knowledge that data portals, metadata standards and domain vocabularies keep apart: the datasets produced by chains of simulations, downscalings and statistical transformations; the variables and indices they provide; the climate phenomena and hazards that these quantify; and the assets, vulnerabilities and impacts that a risk assessment considers. We present the...
  </details>

- **2026-12-21** — Yoav Sabag, Oren Dinai — [PA-Net: Aligning Periocular Probes to Full-Face Galleries under Severe Occlusion](http://arxiv.org/abs/2612.35353v1)
  <details><summary>📄 Abstract</summary>
  Modern face recognition systems are optimized to perform strongly on full-face benchmarks but degrade under severe intentional occlusion, where only the periocular region remains visible. Existing masked-face recognition methods mainly address moderate occlusions, such as surgical masks, and often retain substantial facial context. This paper studies a stricter partial-to-full recognition setting in which zero-padded eye-region probes are matched against a gallery of full-face images. We introdu...
  </details>

- **2026-12-21** — Bingjie Gao, Shuochen Chang, Qingyang Liu et al. — [Pairwise-Guided Image Stylization with Dual-Path Pairwise Guidance](http://arxiv.org/abs/2612.35264v1)
  <details><summary>📄 Abstract</summary>
  Exemplar-based style transfer is commonly formulated as a triplet, in which a single reference image must specify the target style while inevitably entangling it with reference content. We present PairStyle, a style-specialized quadruplet framework that instead learns the transformation from a before-after exemplar pair and applies it to a new input image. Built on a pretrained multi-image editing Diffusion Transformer, PairStyle introduces Dual-Path Pair Conditioning: token-level cross-attentio...
  </details>


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 50 papers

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

- **2026-12-22** — Swaroop Panda — [How Many Agents Does a Usability Study Need?](http://arxiv.org/abs/2612.36825v1)
  <details><summary>📄 Abstract</summary>
  LLM agents are increasingly run again and again to find things: usability problems, bugs, vulnerabilities, failure modes. How many runs are enough is then read off a discovery curve, as with the classic "five users" rule of usability testing. We show that such curves cannot be trusted unless some problems are known in advance, using agent-based usability testing as the worked case. First, we prove that the share $c$ of problems a panel can ever find is not identifiable from the problems it does ...
  </details>

- **2026-12-22** — AX Future Technology Institute — [Mi:dm K 3.0 Pro: From Intelligence to Action - Efficient AI for Korean Enterprises](http://arxiv.org/abs/2612.37199v1)
  <details><summary>📄 Abstract</summary>
  KT develops Mi:dm K 3.0 Pro as a foundation model for solving complex problems and carrying out practical tasks in Korean. Building on Mi:dm K 2.5 Pro, released in March 2026, we revise the model architecture, training data, training methods, and inference stack. We focus on domain-specific knowledge in Korean, reasoning on difficult problems, long-context understanding, and agentic capabilities. With a context window of up to 256K tokens and access to a range of tools, the model substantially i...
  </details>

- **2026-12-22** — Ruofei Bai, Enze Ye, He Sun — [Event-Guided Preference Optimization for Laboratory Video Generation](http://arxiv.org/abs/2612.36521v1)
  <details><summary>📄 Abstract</summary>
  Scaling video-driven laboratory automation requires diverse laboratory videos, yet collecting them remains costly, and existing datasets offer limited coverage. General video generators offer a scalable alternative, but domain mismatch and physical and temporal inconsistencies limit their reliability in laboratory settings. These limitations are particularly consequential in laboratory manipulations, where even subtle errors can lead to procedural failures and compromise safety. Here we introduc...
  </details>

- **2026-12-22** — Xia Wang, Ziyan An, Meiyi Ma et al. — [Intent2Query: From Natural Language Intent to Executable Spatiotemporal Queries for Multi-Agent Trajectory Retrieval](http://arxiv.org/abs/2612.36222v1)
  <details><summary>📄 Abstract</summary>
  Retrieving meaningful spatiotemporal trajectories from large-scale driving data is essential for analyzing traffic behaviors and improving autonomous systems, yet multi-agent interactions evolving over continuous space and time make retrieval difficult. Existing systems lack formally verifiable query constraints and an interface aligned with natural-language intent, which is more intuitive and flexible than example-driven similarity mining. Such intent is often ambiguous and requires semantic gr...
  </details>

- **2026-12-22** — Shaofan Liu, Tingyi Yang, Shihan Dou et al. — [RLPgR: Reinforcement Learning from Dependency-Aware Progress Rewards](http://arxiv.org/abs/2612.36261v1)
  <details><summary>📄 Abstract</summary>
  Group-relative policy optimization (GRPO) provides a stable recipe for outcome-based RL on language model reasoning, but its credit assignment is coarse: it broadcasts a single trajectory advantage to every token, regardless of how individual steps contribute to the outcome. We call this the uniform-broadcast failure mode and address it with RLPgR, a dependency-aware rescaling of the existing GRPO advantage. RLPgR parses each rollout into a Progress Dependency Graph (PDG), where each node groups...
  </details>

- **2026-12-22** — Kai Guan, Shuangkang Fang, Pengfei Wang et al. — [Robust3R: Degradation-Robust Feed-Forward 3D Reconstruction](http://arxiv.org/abs/2612.37177v1)
  <details><summary>📄 Abstract</summary>
  Feed-forward 3D reconstruction models can efficiently recover camera motion and dense scene geometry, but their predictions deteriorate substantially when videos undergo unknown compound degradations. Fine-tuning on degraded data can impair performance on clean inputs, whereas restoration-based pre-processing often introduces artifacts into multi-view geometric reasoning. We present Robust3R, a framework that integrates pretrained geometric foundation models with video restoration priors to achi...
  </details>

- **2026-12-22** — Seungmin Baek, Hwayong Nam, Jumin Kim et al. — [VG-HBM: A Variable-Granularity High Bandwidth Memory for Heterogeneous Spatial Locality](http://arxiv.org/abs/2612.36913v1)
  <details><summary>📄 Abstract</summary>
  Contemporary large language models (LLMs) exhibit heterogeneous memory access patterns: bulk sequential transfers for model weights and variable, sparse accesses for key-value cache under emerging sparse attention mechanisms. This hybrid spatial locality exposes a fundamental drawback in fixed-granularity memory interfaces. Fine-grained interfaces (e.g., conventional HBM) incur high command/address (C/A) overhead and scheduling complexity during bulk transfers. By contrast, recent coarse-grained...
  </details>

- **2026-12-22** — Yizhong Zhang, Haotian Zhang, Ao Yu et al. — [Beyond Initial Skills: Contrast-Guided Skill Evolution for Robust Learning in LLM Agents](http://arxiv.org/abs/2612.36903v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents can learn continually by accumulating and updating external procedural skills while keeping their model parameters frozen. Existing approaches typically evolve these skills by revising prior skills based on interaction experiences collected from new tasks. However, we find that their learning gains vary substantially with initial skills, even under the same sequence of subsequent training tasks, resulting in unstable or even negative skill evolution. Further ana...
  </details>

- **2026-12-22** — Zhengyi Liu, Junnan Zhou, Zhiqiu Yu et al. — [MMPS-TTA: Test-Time Adaptation for Multimodal Polyp Segmentation](http://arxiv.org/abs/2612.36867v1)
  <details><summary>📄 Abstract</summary>
  Multimodal polyp segmentation models that integrate visual features with the structured lesion attributes often suffer from performance degradation under domain shifts and missing texts, which commonly occur in real-world clinical scenarios. To address these challenges, we propose a novel test-time adaptation framework for multimodal polyp segmentation, named MMPS-TTA, which jointly handles visual domain shifts and textual modality absence during inference.Central to MMPS-TTA is the domain catal...
  </details>

- **2026-12-22** — Xue Yuan, Haoran Duan, Haijie Shang et al. — [Information-Condensed EEG Representations for Open-World Auditory Attention Decoding](http://arxiv.org/abs/2612.36856v1)
  <details><summary>📄 Abstract</summary>
  Auditory attention decoding (AAD) from electroencephalography (EEG) remains challenging in open-world scenarios. The inherently low signal-to-noise ratio (SNR) of EEG signals, together with unpredictable distribution shifts induced by variations in acoustic conditions and subjects, severely degrades decoding performance in cross-trial and cross-subject settings. To address this challenge, we propose BottleFlow, a robust AAD framework built upon information condensation, designed to learn general...
  </details>

- **2026-12-22** — Leyi Tang, Peipei Yang, Peijie Wang et al. — [Do LLMs Fail for the Same Reason? Diagnosing Reasoning Weaknesses Through Physics](http://arxiv.org/abs/2612.36769v1)
  <details><summary>📄 Abstract</summary>
  When large language models (LLMs) fail on a problem, what does this tell us about their reasoning weaknesses? A model may fail initially but solve the same problem correctly in later attempts. It may also fail on a related problem for a different reason. Physics offers a natural setting for this investigation, combining diverse reasoning challenges with scientific constraints for validation. We introduce PACE (Probe-based Assessment and Characterization of Errors), which audits failures, constru...
  </details>

- **2026-12-22** — Lili He, Sergiu Klainerman — [A physical space derivation of Morawetz-energy estimates in Kerr spacetimes for the full subextremal case](http://arxiv.org/abs/2612.36763v1)
  <details><summary>📄 Abstract</summary>
  We derive Morawetz-energy estimates for solutions of the scalar wave equation in the domain of outer communication of Kerr spacetimes throughout the full subextremal range $|a|<m$, using physical space methods designed to be robust under perturbations of the Kerr metric.   The proof rests on several new ideas. The main innovation over \cite{He-K1} is to adapt the Morawetz multipliers separately to bounded and large axial frequencies, without time frequency localization or full separation of vari...
  </details>

- **2026-12-22** — Yufei Zhang, Zeyu Jiang, Kunpeng Tu et al. — [Grounding Visual Evidence for Long-Range Language-Conditioned Navigation](http://arxiv.org/abs/2612.36646v1)
  <details><summary>📄 Abstract</summary>
  Long-range language-conditioned visual navigation (LCVN) requires embodied agents to follow natural-language instructions across environments spanning hundreds of meters. Topology-based LCVN relies on visual appearance for target retrieval, map construction, and navigation, but appearance becomes an unreliable proxy for task relevance at long range: similar landmarks confuse retrieval, visually redundant observations can be instruction-critical, and appearance variation causes waypoint errors to...
  </details>

- **2026-12-22** — Alexander Weers, Daniel Rueckert, Martin J. Menten — [CIPS: Correct-Incorrect Prefix Score as a Baseline for RL with Verifiable Rewards](http://arxiv.org/abs/2612.36549v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning with verifiable rewards (RLVR) is a simple and effective recipe for improving the reasoning capabilities of large language models, but its sequence-level rewards provide only a coarse signal for credit assignment. Cheaper alternatives to process reward models and Monte Carlo sampling use the likelihood of the correct answer as a prefix-level signal, but this likelihood also reflects spurious context and answer syntax rather than reasoning progress alone. We introduce the c...
  </details>

- **2026-12-22** — Li Yunfan, Yu Zhao, Jiatang Luo et al. — [OPAL: Opponent-Aware Planning with Beliefs over Hidden Preferences for LLM Agents under Incomplete Information](http://arxiv.org/abs/2612.36504v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents have progressed from generating responses to making multi-step decisions, yet most planning frameworks assume complete information: participants are truthful and all decision-relevant information is exposed. Real interaction is often incomplete-information, as in negotiation, auctions, and strategic dialogue, where other participants' payoff-relevant attributes form a hidden type and public behavior may deliberately mislead. Our analysis shows that conventional ...
  </details>

- **2026-12-22** — Xiaoyu Zhai, Shuxiang Zhang, Zhuqing Wang — [SkyWard: Learning Visual Lookahead Risk When Local Geometry Fails in UAV-VLN](http://arxiv.org/abs/2612.36200v1)
  <details><summary>📄 Abstract</summary>
  Explicit local 3D geometry helps aerial vision-language models judge nearby obstacle clearance, yet training with reliable local cues can reduce the risk predictor's sensitivity to RGB when anticipating hazards farther ahead. We study this multimodal shortcut through controlled interventions on geometric and visual inputs and introduce SkyWard, a single-pass, multi-head policy for outdoor UAV Vision-Language Navigation (UAV-VLN). SkyWard predicts 20 m lookahead risk along future paths, uses visu...
  </details>

- **2026-12-22** — Hyunji Jung, Jinseok Chung, Namhoon Lee — [CoverPipe: A New Communication Protocol for Low-Bandwidth Pipeline Parallelism](http://arxiv.org/abs/2612.36109v1)
  <details><summary>📄 Abstract</summary>
  Pipeline parallelism partitions large models across multiple accelerators to overcome single-device memory limits, but inter-stage communication poses a severe bottleneck under bandwidth-constrained networks. While recent extreme compression techniques show promise in reducing communication volume, we uncover a fundamental structural limitation: they project representations into a static, data-oblivious subspace, which severely restricts representational capacity and starves orthogonal latent di...
  </details>

- **2026-12-22** — Kaikai Li, Bingbing Xu, Nuoyan Lyu et al. — [Social Deduction Games for LLM Social Skills Improvement](http://arxiv.org/abs/2612.36107v1)
  <details><summary>📄 Abstract</summary>
  Large language models are increasingly deployed as interactive agents, yet their social ability remains limited: they tend to be overly compliant and struggle with strategic interaction such as negotiation or balanced cooperation. Existing approaches rely on large-scale annotated data, reward modeling, or fixed-game reinforcement learning that generalizes poorly across social contexts. We propose a template-based framework that automatically generates programmable social environments for trainin...
  </details>

- **2026-12-21** — Süleyman Cengizci, B. Emek Abali — [Curvature- and stabilization-informed neural mesh adaptation for finite element formulations](http://arxiv.org/abs/2612.35860v1)
  <details><summary>📄 Abstract</summary>
  We propose a curvature- and stabilization-informed neural mesh-adaptation framework in which existing mesh vertices are relocated using a pretrained Universal Mesh Movement Network (UM2N). The adaptation indicators combine recovered solution curvature with shock-capturing activity for transport problems and stabilization-weighted momentum and incompressibility residuals for incompressible flows. The network is employed without retraining or fine-tuning, preserving mesh connectivity and the numbe...
  </details>

- **2026-12-21** — Akshith Garapati, Rajiv Ranjan, Dharmendra Saraswat et al. — [ARVA: Evaluating Geographic Robustness in Earth-Observation Foundation Models for Agricultural Deployment](http://arxiv.org/abs/2612.35743v1)
  <details><summary>📄 Abstract</summary>
  Earth-observation foundation models (EOFMs) are commonly evaluated with lightweight probes over frozen representations. Their geographic generalization is typically summarized by a single in-distribution to out-of-distribution (ID-OOD) gap, from a probe trained on source regions and tested on a held-out region. This gap depends on evaluation design and cannot tell deployers how to recover from a transfer failure. We introduce ARVA (Agricultural Robustness across Varied Areas), a protocol that sc...
  </details>

- **2026-12-21** — Janik Kramer, Rene Böttcher, Nele Burchartz et al. — [Green's function quantum impurity solvers for dynamical mean-field theory on neutral-atom arrays with realistic noise](http://arxiv.org/abs/2612.35649v1)
  <details><summary>📄 Abstract</summary>
  Quantum computers provide direct access to the real-time evolution of strongly correlated impurity models, allowing extraction of the Green's functions required by dynamical mean-field theory. On current quantum platforms, gate errors and finite sampling limit accuracy, raising the question of which Green's function solver is most robust. We compare two quantum impurity solvers: (i) Fourier transformation of the real-time Green's function and (ii) a subspace expansion using only overlaps between...
  </details>

- **2026-12-21** — David Simonne, Ewen Bellec, Vincent Favre-Nicolin et al. — [Language-model agents trained on expert analyses reconstruct coherent X-ray diffraction data](http://arxiv.org/abs/2612.35577v1)
  <details><summary>📄 Abstract</summary>
  Coherent X-ray diffraction imaging techniques map strain inside crystals with nanometer spatial resolution, but analyses rely on expert-guided non-convex phase retrieval procedures, where each dataset requires careful tuning of algorithm chains and candidate solutions. Here we show that training supplies judgement to language-model agents, reaching expert results via skills, robust procedures distilled from supervised analyses. Trained at the ESRF beamline ID01, an agent reconstructs complete co...
  </details>

- **2026-12-21** — Alam Noor, Mohamed Daoudi, Muhammad Ali Farooq — [Fairness-Auditable Lightweight Emotion GraphNet for Real-Time Affective Human-Robot Interaction](http://arxiv.org/abs/2612.34701v2)
  <details><summary>📄 Abstract</summary>
  FER models for affective human--robot interaction (HRI) are typically large, resolution-hungry, and demographically unaudited. We answer affirmatively with EmoGraphNet. Its building blocks are a landmark-graph GATv2 backbone, dataset bias metrics (ENS, SEI, Cramér's $V$, Ducher's $Z$), and group-balanced resampling, each build on prior work; our contribution is their \emph{integration} into one deployable system that closes the measure$\rightarrow$mitigate loop, and the experimental finding that...
  </details>

- **2026-12-21** — Jing Liu, Toshiaki Koike-Akino, Ye Wang et al. — [Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration](http://arxiv.org/abs/2612.35284v1)
  <details><summary>📄 Abstract</summary>
  Agentic manipulation policies (AMP), in which a frontier model stays in the control loop and commands the robot through code and tools, have recently achieved strong results, and with a persistent memory they can learn from experience without weight updates. We applied such agents to a humanoid task: rotating a face-down tabletop on a bench while keeping it flat and supported. In our run, AMP with generated fixed skills turned the tabletop 21$^\circ$ of the required 90$^\circ$, and AMP with adap...
  </details>


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 16 papers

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

- **2026-12-22** — Zheng Xia, Manyi Li, Zichen Zhong et al. — [Taming TRELLIS.2: Topology-Aware Online Post-Training for 3D Mesh Generation](http://arxiv.org/abs/2612.36843v1)
  <details><summary>📄 Abstract</summary>
  Directly generating 3D assets is essential for scalable 3D content creation. Recent latent flow-based 3D generative models, such as TRELLIS.2, achieve impressive generation quality and efficiency by employing expressive 3D representations that support arbitrary topology. This flexibility can introduce non-manifold structures when regular topology is desired. We propose TopoFT, a topology-aware fine-tuning method for online post-training of pretrained 3D generators that improves topological regul...
  </details>

- **2026-12-22** — Minju Park, Cristina Conati, Dongwook Yoon et al. — [Leveraging Dialogues for Contribution Attribution in Human-AI Co-Writing](http://arxiv.org/abs/2612.36315v1)
  <details><summary>📄 Abstract</summary>
  Chat-based large language model (LLM) assistants have transformed AI-assisted writing into a multi-turn human-AI co-writing process. With this shift, understanding how much each party contributed becomes important, especially in contexts where writers need to reflect on or account for their AI use. However, attributing these contributions is difficult because ideas and wording can be introduced, revised, and combined repeatedly across human and AI turns, making their origins hard to recover from...
  </details>

- **2026-12-21** — Bernardo Aceituno — [Formalizing the Babylonian Talmud: Two-Layer Kernel Verification and Multi-Pass Consensus Across an Entire Legal Corpus](http://arxiv.org/abs/2612.35870v1)
  <details><summary>📄 Abstract</summary>
  Verifying normative reasoning across large, contested legal corpora requires formal guarantees that unconstrained language models cannot provide on their own, yet manual formalization rarely scales beyond isolated statutes or individual cases. Can we formalize an entire historical legal corpus inside a proof-checker kernel without introducing ungrounded axioms or collapsing genuine interpretive disputes into a single reading? This paper studies whole-corpus legal formalization through a two-laye...
  </details>

- **2026-12-21** — Michael Glass, Shankar Subramanian, Gaetano Rossiello et al. — [Counterfactual Ground Truth for Credit Assignment in Agent Trajectories](http://arxiv.org/abs/2612.35807v1)
  <details><summary>📄 Abstract</summary>
  How can we tell whether a method that assigns credit to the individual steps of an agent trajectory is assigning it correctly? Credit assignment is central to reinforcement learning for LLM agents, yet the credit signals in use, from LLM judges to outcome-conditioned likelihood ratios, are validated only indirectly through downstream task success. We construct counterfactual ground truth for real tool-using agents: a recorded trajectory is replayed at the boundary between the agent harness and t...
  </details>


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 1 papers

- **2026-12-22** — Fabio Giampaolo, Stefano Izzo, Sara Amitrano et al. — [Which Weights Should Change, and by How Much? Machine Unlearning with Language Agents](http://arxiv.org/abs/2612.37502v1)
  <details><summary>📄 Abstract</summary>
  How precisely can a language agent control a learned association once it has identified the relevant weights? In weight-space programming (WSP), language agents inspect and directly modify the parameters of neural networks to alter their behavior. While identifying which weights to change is central to this process, less is known about how agents determine the strength of an intervention. Machine unlearning offers a natural setting for studying this question, since removing the influence of some...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 4 papers

- **2026-12-23** — Fabio Mariani, Helmut Graser, B. Ann Tlusty et al. — [The Augsburger Zechzettel Dataset: Evaluating Handwritten Text Recognition Beyond Error Rates](http://arxiv.org/abs/2612.38585v1)
  <details><summary>📄 Abstract</summary>
  Purpose. Handwritten text recognition (HTR) enables large-scale access to historical manuscripts, but recognition performance can deteriorate when models encounter handwriting styles and linguistic patterns that differ from those seen during training. Aggregate error rates quantify recognition performance but provide limited insight into how errors vary across such characteristics or whether model confidence reliably reflects these differences. Methods. We introduce the Augsburger Zechzettel ("d...
  </details>

- **2026-12-22** — Shervin Safavi — [How minimal is the minimal theory of adaptive perception? Comment on "On the minimal theory of consciousness implicit in active inference" by Whyte et al](http://arxiv.org/abs/2612.37999v1)
  <details><summary>📄 Abstract</summary>
  Whyte et al. offer a constructive and, in our view, rather appealing proposal on the adaptive nature of perception. Instead of building a theory around a favored experimental paradigm, they start from a normative framework that casts perception and action as approximate Bayesian inference in a generative model (active inference), and ask what account of conscious processing is already implicit in the models that have been built within it. The resulting synthesis has several features that we find...
  </details>

- **2026-12-22** — Shogo Arisawa, Satoshi Tanaka — [Avoidance of appearance-related responses and reduced response diversity in silicon sampling: A comparison of three large language models with Japanese university students](http://arxiv.org/abs/2612.36546v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have been proposed as synthetic survey respondents (silicon sampling). However, their responses shift toward socially desirable answers and show reduced diversity. It is unclear whether prompt-based mitigation of social desirability bias works across models and languages, and whether it restores response diversity. In an anonymous survey, 246 Japanese university students selected the three most important factors that make a woman attractive to the opposite sex from 1...
  </details>

- **2026-12-21** — Yu Dai, Mingjie Bao, Zhenlong Man et al. — [SoK: Listen, Reason, Bypass -- Revisiting Audio CAPTCHA Security in the Era of Large Audio-Language Models](http://arxiv.org/abs/2612.34134v1)
  <details><summary>📄 Abstract</summary>
  Audio CAPTCHAs provide an accessible alternative to visual CAPTCHAs, while traditional transcription-based CAPTCHAs have been broken by automatic speech recognition (ASR). Recent designs improve resistance to ASR-based attacks through adversarial interferences or reasoning-based tasks; however, the emergence of large audio-language models (LALMs) challenges these designs by combining audio perception, instruction following, and reasoning capabilities.   We present the first systematic study of a...
  </details>


### 📂 other
*其他安全相关 / Other Security-Related* — 197 papers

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

- **2026-12-22** — Zhaoming Han, Linfang Guo, Fengchun Liu et al. — [Benchmark accuracy conceals visual and textual vulnerabilities in vision-language models for pathology](http://arxiv.org/abs/2612.36374v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models are increasingly considered for diagnostic support in pathology, but clinical use requires answers reliably grounded in image evidence, not merely correct responses. We therefore introduce a pathology benchmark that evaluates vision-language models across three dimensions: accuracy, visual resistance and textual resistance. Using six tasks comprising 9,600 original and perturbed evaluation instances, it distinguishes answer correctness from resistance to interference. Acro...
  </details>

- **2026-12-22** — Yusen Wu, Xiaotie Deng — [Controlled Mechanism Migration: Joint Intervention and Polyhedral Dynamic Control](http://arxiv.org/abs/2612.37179v1)
  <details><summary>📄 Abstract</summary>
  Replacing a deployed market mechanism takes a sequence of decisions while the old mechanism remains active. We study a platform that retires old-channel capacity and pays selected participants to move to a new market. Retirement lowers every waiting participant's value of staying and the payment needed to recruit a target; one paid move can then trigger unpaid moves. Since retirement persists, a migration threshold reached tomorrow may determine today's best action. We give an exact finite-horiz...
  </details>

- **2026-12-22** — Neha Naik, Narayan Vetrekar, Rajendra Gad et al. — [MuSFF: A Multispectral Feature Fusion Framework for Classification of Naturally and Artificially Ripened Neelam Mangoes](http://arxiv.org/abs/2612.37008v1)
  <details><summary>📄 Abstract</summary>
  The extensive use of artificial ripening agents has increased the need for precise, non-destructive methods for fruit quality and safety assessment. This study presents a multispectral imaging-based approach for distinguishing naturally and artificially ripened Neelam mangoes using images acquired at eight wavelengths between 530 and 1000~nm. A total of 64,000 multispectral sample images from two ripening categories constitute the newly introduced Spectral Neelam Mango (SpecNM) dataset. We propo...
  </details>

- **2026-12-22** — Shiyu Ni, Minghao Tang, Sunhao Dai et al. — [Looping Can Improve LLM Self-Assessment](http://arxiv.org/abs/2612.36998v1)
  <details><summary>📄 Abstract</summary>
  Accurate self-assessment is essential for trustworthy large language models (LLMs), yet the models tend to be overconfident. While the extra computation involved in explicit reasoning can benefit self-assessment, the generated reasoning content may also interfere with it. Looped LLMs offer a way to increase reasoning computation without generating more intermediate tokens. However, how such computation affects self-assessment remains largely unexplored. We systematically investigate self-assessm...
  </details>

- **2026-12-22** — Ahmed Sheikh, Hima Umayya, Ahmed El-Naggar et al. — [HikmaProf: Design and Evaluation of an Integrated Generative AI Framework for Automated Multimodal Educational Content Generation](http://arxiv.org/abs/2612.36904v1)
  <details><summary>📄 Abstract</summary>
  Transforming academic documents into classroom-ready materials remains a labor-intensive process that limits the scalability of personalized education. Existing AI-powered tools address isolated stages of this pipeline, slide design, narration, or assessment generation, but none integrate these capabilities into a single cohesive workflow. This paper presents HikmaProf, an end-to-end AI platform that automatically converts uploaded documents into structured slide presentations, narrated video le...
  </details>

- **2026-12-22** — Seungbeom Kim, Junwon Moon, Hoseong Ahn et al. — [RAPID: Relaxed Acceptance for KL-Bounded Speculative Decoding with Target-Trajectory Distillation in Text-to-Speech](http://arxiv.org/abs/2612.36890v1)
  <details><summary>📄 Abstract</summary>
  Speculative decoding (SD) accelerates autoregressive inference by verifying multiple tokens proposed by a lightweight draft model, but strict verification yields low acceptance rates in LLM-based text-to-speech (TTS), limiting the achievable speedup. Existing SD relaxation methods increase draft-token acceptance but may cause the output distribution to deviate substantially from the target distribution, degrading generation quality. We propose RAPID, which formulates relaxed SD as a KL-constrain...
  </details>

- **2026-12-22** — Roie Kazoom, George Leifman, Genady Beryozkin — [When Geographic Priors Become Bias: Causal Steering in Remote-Sensing VLMs](http://arxiv.org/abs/2612.36839v1)
  <details><summary>📄 Abstract</summary>
  Geographic context can be a useful prior in remote sensing, but it becomes problematic when it overrides fixed visual evidence. We study this transition from geographic prior to geographic bias in remote-sensing vision-language models (VLMs) using pixel-identical geographic counterfactuals, where only the stated location is changed while the visual input remains unchanged. This isolates geographic influence from genuine differences in landscape, infrastructure, or physical damage. Across socioec...
  </details>

- **2026-12-22** — Yueyi Chen, Xitong Chen, Yichen Xu et al. — [FineCtrl-TTS: Fine-Grained Evaluation and Control for Customer-Service Speech Synthesis](http://arxiv.org/abs/2612.36760v1)
  <details><summary>📄 Abstract</summary>
  Customer-service TTS requires natural, speaker-consistent speech, role-appropriate styles, controllable non-verbal events, and realistic dialogue delivery. However, conventional perceptual-quality and speaker-similarity metrics do not directly measure these behaviors. We present FineCtrl-TTS, a model-agnostic framework that combines utterance-level style and pace instructions with token-aligned non-verbal tags. We further construct FineCustomer, comprising 3,135 structured training pairs and 1,0...
  </details>

- **2026-12-22** — Paul Jünger, Matilde Fonseca, Neerav Karani et al. — [mcDINO: Revisiting the Need for Domain-Specific Pretraining in Scientific Imaging](http://arxiv.org/abs/2612.36713v1)
  <details><summary>📄 Abstract</summary>
  Scientific imaging increasingly relies on foundation models pretrained on domain-specific data. Yet such datasets are costly to assemble, and since channels vary in number and meaning even within a field, the resulting models do not always transfer across datasets. We revisit the question of whether domain-specific pretraining is necessary at all by adapting a single foundation model pretrained on natural images, which are far more abundant. Such models expect three color channels, and we find t...
  </details>

- **2026-12-22** — Shu Wei, Jiachen Lei, Jiahong Wu et al. — [Masked Generative Pretraining Improves Cross-Dataset Transfer in Pixel-Space Diffusion](http://arxiv.org/abs/2612.36664v1)
  <details><summary>📄 Abstract</summary>
  Pixel-space diffusion models have recently seen a revival in image generation, yet their training remains less efficient than that of their latent-space counterparts. Existing methods reduce this cost by equipping diffusion models with external representations from clean images. In contrast, representation consistency training, a new generative pretraining paradigm, stands out as it eliminates the need for any off-the-shelf semantic encoders. It proposes pretraining the diffusion model to simult...
  </details>

- **2026-12-22** — Wenzhuo Fan, Xintong Li, Yaoze Zhang et al. — [CoverKG: Coverage and Compactness Dual Rewards for Knowledge Graph Extraction](http://arxiv.org/abs/2612.36662v1)
  <details><summary>📄 Abstract</summary>
  Knowledge-graph-based retrieval-augmented generation relies on an LLM extractor to build a graph index, the quality of which directly governs retrieval effectiveness and storage efficiency. Yet existing methods supervise the extractor only through downstream QA accuracy. This sparse, end-to-end signal cannot diagnose whether failures arise from insufficient semantic coverage or from redundant extractions that introduce noise into retrieval.We introduce CoverKG, a framework that characterizes ind...
  </details>

- **2026-12-22** — Lufeng Xu, Bin-Bin Hu, Yuri Kapitanyuk et al. — [Learning Symbolic Control Barrier Functions for Efficient and Safe Navigation in Geometrically Irregular Environments](http://arxiv.org/abs/2612.36621v1)
  <details><summary>📄 Abstract</summary>
  Constructing compact control barrier functions (CBFs) that accurately capture irregular safe regions remains an important yet challenging problem in safe robot navigation. Although learning CBFs from demonstrations can preserve more navigable space than simple geometric approximations, dense datasets can increase training costs and complex learned models can complicate interpretation and implementation in robots with limited computational resources.   To address these challenges, this paper prop...
  </details>

- **2026-12-22** — Qize Yu, Yue Chen, Hongming Chen et al. — [Skydive-Neo: An Open-Source Native Full-Duplex Voice Computer-Use Agent](http://arxiv.org/abs/2612.36607v1)
  <details><summary>📄 Abstract</summary>
  Full-duplex interaction matters. It lets a computer-use agent (CUA) listen, perceive a live graphical user interface (GUI), and act without turn-locked waiting. OpenAI's recent release of Skydive demonstrated a major leap in desktop agency by uniting native voice interaction, live mid-task voice steering, and near-instantaneous action responsiveness, yet it remains closed-source while open efforts only wrap off-the-shelf models. Training an open-source native full-duplex voice CUA is hard becaus...
  </details>

- **2026-12-22** — Veronica Sanz — [The emergence of curiosity: a dynamical consequence of learning](http://arxiv.org/abs/2612.36587v1)
  <details><summary>📄 Abstract</summary>
  Can a preference for knowledge emerge in an agent trained only to maximise external reward? We study a synthetic environment in which an agent can purchase measurements of exactly known instrumental value. Although no reward is given for knowledge, the agent learns to pay a premium for accurate measurements that cannot help it perform its task. The preference develops as the agent learns to value useful information, and its accumulated magnitude grows with the fraction of useful offers. A gradie...
  </details>

- **2026-12-22** — Yun Hong, Yan Zhou, Yang Feng — [CueDuet: Distilling What to Say and How to Speak for Paralinguistic-Aware Spoken Dialogue](http://arxiv.org/abs/2612.36528v1)
  <details><summary>📄 Abstract</summary>
  Speech language models have made substantial progress in spoken interaction, yet adapting response content and vocal delivery to paralinguistic cues remains challenging. Teacher-guided adaptation can transfer cue-informed dialogue behavior, but its supervision mixes general response capabilities with the local adjustments needed for paralinguistic cues. Moreover, appropriate wording alone does not ensure that the generated speech conveys a suitable vocal style. We propose CueDuet, a dual-stream ...
  </details>

- **2026-12-22** — Xianheng Wang — [Behavior-Aligned Causal Transformer for Real-Time Neural Population Decoding](http://arxiv.org/abs/2612.36515v1)
  <details><summary>📄 Abstract</summary>
  Behavior-aligned latent dynamical models have demonstrated promising performance and interpretability in neural population decoding. However, their commonly used recurrent architectures may limit the modeling of long-range temporal dependencies. Although recent Transformer-based models facilitate temporal modeling through self-attention, they generally lack explicit preparatory initial-state encoding. In this paper, we introduce the Behavior-Aligned Causal Transformer (BACT), which integrates a ...
  </details>

- **2026-12-22** — Hyejung Hwang, Jaeyoung Sim, Yuhsing Li et al. — [SAGER: Fine-Grained and Dynamic GPU Scheduling for SLM-Agent Serving](http://arxiv.org/abs/2612.36498v1)
  <details><summary>📄 Abstract</summary>
  Small Language Model (SLM) agents execute complex tasks through sequences of language-model invocations whose computational requirements evolve throughout execution. As agent sessions progress from lightweight planning to long-context reasoning, GPU demand shifts accordingly, making static resource allocation increasingly inefficient. Existing serving systems are unable to respond to these runtime changes, resulting in resource imbalance, excessive waiting time, and degraded responsiveness. In t...
  </details>

- **2026-12-22** — Xinyu Wang, Bingli Zhang, Can Xu et al. — [DARS: Risk-Calibrated Trajectory Switching for Frozen Scorers in End-to-End Autonomous Driving](http://arxiv.org/abs/2612.36469v1)
  <details><summary>📄 Abstract</summary>
  Generation-and-scoring planners execute the best-scored of thousands of candidate trajectories, and their scorers are rarely retrained once released, because retraining needs labels for every candidate. On the NAVSIM benchmark, however, the trajectories chosen by two leading released scorers fall 10.5 points below the best candidate in their own pool on a 100-point driving score. This paper proposes dual-scorer abstaining risk-calibrated switching (DARS), which raises the score of the trajectory...
  </details>

- **2026-12-22** — Gonca Ayı k, Hayrullah Ayı k, Ilinka Dimitrova et al. — [Isolated subsemigroups of orientation-preserving and order-decreasing transformation semigroups](http://arxiv.org/abs/2612.36459v1)
  <details><summary>📄 Abstract</summary>
  The aim of this study is to classify all (completely) isolated, and all convex subsemigroups of $\mathcal{OPD}_{n}$, the semigroup of all orientation-preserving and order-decreasing transformations on the finite chain $X_{n}=\{1<\cdots <n\}$. Moreover, the ranks of some completely isolated and all convex subsemigroups of $\mathcal{OPD}_{n}$ are determined.
  </details>

- **2026-12-22** — Gonca Ayı k, Hayrullah Ayı k, Ilinka Dimitrova et al. — [Isolated and convex subsemigroups of Schröder monoid](http://arxiv.org/abs/2612.36437v1)
  <details><summary>📄 Abstract</summary>
  The present paper is devoted to the (completely) isolated subsemigroups and the convex subsemigroups of the Schröder monoid $\mathcal{PC}_{n}$ on $X_{n}=\{ 1,\ldots ,n\}$. We show that the subsemigroup $\mathcal{PC}_{n,Y}$, $Y\subseteq X_{n}$, consisting entirely of the partial transformations in $\mathcal{PC}_{n}$ with fix set $Y$, is isolated. We calculate the cardinality and the rank of $\mathcal{PC}_{n,Y}$. Furthermore, we present two additional classes of isolated subsemigroups of $\mathcal...
  </details>

- **2026-12-22** — Zhangcong She, Teng Long, Jie Wang et al. — [Grasp2Use: Human-Guided Grasp Scoring for Reinforcement Learning in Functional Tool Manipulation](http://arxiv.org/abs/2612.36388v1)
  <details><summary>📄 Abstract</summary>
  Dexterous tool grasping is purpose-dependent, as the same tool requires different grasps for different tasks and a geometrically valid grasp may still block functional use or become unstable under disturbance. However, reinforcement learning policies for dexterous hands lack functional-use supervision and often fail to learn task-appropriate grasps. Humans instead rely on a demonstrator's grasp to learn new tool use. Inspired by this, we introduce Grasp2Use, which couples a human-guided grasp sc...
  </details>

- **2026-12-22** — Yibo Zhai, Shenao Wang, Junjun Si et al. — [From Design Choices to Engineering Risks: A Large-Scale Empirical Study of Best Practices and Code Smells in Developer-Facing Open-Source Agent Frameworks](http://arxiv.org/abs/2612.36371v1)
  <details><summary>📄 Abstract</summary>
  The rapid development of Large Language Models (LLMs) has accelerated the adoption of LLM agents in software engineering, data analysis, information retrieval, and autonomous tasks. Popular open-source frameworks such as LangChain have become important development kits for building LLM agents. However, existing research has mainly examined LLM agents from the perspectives of safety, security, and performance, leaving limited empirical evidence on how the underlying frameworks shape agent constru...
  </details>

- **2026-12-22** — Fernando Marmolejo-Ramos, Sergio Rojas-Galeano, Julian Tejada — [Use, but Verify: The Promise and Limits of AI in Psychological Research](http://arxiv.org/abs/2612.36309v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are entering every stage of psychological research, but the evidence for what they do reliably is uneven. This narrative review examines four uses: sharpening construct definitions and supporting evidence synthesis; assisting data modelling, including work with sensitive data; reviewing one's own work and that of peers; and conducting research with varying degrees of autonomy. Independent evaluations show that LLM-based literature search agents extract data at close ...
  </details>

- **2026-12-22** — Lixin Wu, Yunfei Liu, Qiao Cheng et al. — [Confucius4-T3PO: simulTaneous Translation via pareTo Policy Optimization](http://arxiv.org/abs/2612.36232v1)
  <details><summary>📄 Abstract</summary>
  Simultaneous machine translation (SiMT) must balance translation quality against latency through irrevocable READ/WRITE decisions at every step. Adapting a large language model to this setting requires both suitable streaming supervision and effective optimization of conflicting objectives. We present Confucius4-T3PO, a text-to-text SiMT model trained through a two-stage pipeline. First, Sentence-wise Iterative Beam Search Segmentation (SIBS) constructs segment-aligned data using the target mode...
  </details>

- **2026-12-22** — Arnau Marin-Llobet, Thomas Fel, Michael J. Tarr et al. — [On the Geometry of Hierarchy: An Empirical Study in Vision and Language Transformers](http://arxiv.org/abs/2612.36231v1)
  <details><summary>📄 Abstract</summary>
  Does hierarchy in the data become hierarchy in the representation, and if so, in what geometric form? The taxonomies that label vision and language datasets are often hierarchical, but a network trained on them is never told that a beagle is a dog, an animal, or a living thing; so whether a model's representations carry the taxonomic tree, and in what shape, must be tested empirically. We define two measurements: whether a child concept's subspace is contained in its parent's, and whether the pa...
  </details>

- **2026-12-22** — Maoliang Li, Zimo Guo, Jiayu Chen et al. — [Efficient On-Device Vector Retrieval with Matryoshka Adaptive Dimension](http://arxiv.org/abs/2612.36185v1)
  <details><summary>📄 Abstract</summary>
  Personal on-device agents continuously accumulate embeddings that outgrow mobile DRAM, forcing approximate nearest neighbor search (ANNS) onto flash storage. Storage I/O dominates latency and exposes a fundamental tension between online adaptivity and flash efficiency: prior systems either lock reads to full vectors and static budgets, or use fine-grained pruning that fails to yield flash speedups. We observe that Matryoshka Representation Learning bridges this gap through progressive nested lev...
  </details>

- **2026-12-22** — Xiang Zhang, Chunning Hou — [From Rules to Concepts and Back: Learning Relational Abstractions for Multi-Hop Reasoning](http://arxiv.org/abs/2612.36184v1)
  <details><summary>📄 Abstract</summary>
  Multi-hop reasoners often fail on unseen relation combinations, even when learned rules share a pattern. We introduce CBM-Cortex, a concept bottleneck model (CBM) that learns concepts from induced rules and uses them to reshape the rule system itself. A frozen language model extracts facts and a symbolic learner induces recursive rules from short-chain supervision. Relations that repeatedly play the same role across rules give rise to shared concepts without direct concept supervision. We prove ...
  </details>

- **2026-12-22** — Zhengrong Ling, Jinzhao Yang, Tsz Ki Gao et al. — [Physical intelligence through interaction and unified belief-grounded reasoning](http://arxiv.org/abs/2612.37187v1)
  <details><summary>📄 Abstract</summary>
  Humans can manipulate unfamiliar objects and materials despite incomplete knowledge of their physical properties. For artificial agents, achieving such flexibility remains challenging because the physics governing their behavior is often hidden, changing and different across systems. How can an agent learn enough about the physical world to act effectively beyond familiar conditions? Here we introduce a unified belief-grounded reasoning framework that uses the observed consequences of actions to...
  </details>

- **2026-12-22** — Tongyu Wei, Siyuan Zhang, Xuetao Xing et al. — [Linker-IRIS: Imagined References for Interaction Synthesis](http://arxiv.org/abs/2612.37123v1)
  <details><summary>📄 Abstract</summary>
  Training System1 for dexterous manipulation requires substantial robot interaction data, and generalization to unfamiliar tasks remains challenging. However, removing System1 would place this burden directly on the foundation model: the high-dimensional gesture space of a dexterous hand remains challenging to control reliably by mapping language and pixels directly to finger motion. We introduce Linker-IRIS, an embodiment-pluggable two-layer architecture that supports dexterous hands and paralle...
  </details>

- **2026-12-22** — Tianqi Zhu, Jiangtong Wang, Cong Li et al. — [VSAP: Visual Servoing as Policies -- Agentic Design for Real-Time Manipulation](http://arxiv.org/abs/2612.36946v1)
  <details><summary>📄 Abstract</summary>
  Deployed manipulation policies and robot-use agents struggle to react to runtime disturbances. Large policies execute open-loop action chunks between slow inferences, and reasoning agents think far too slowly for a feedback loop. Classical controllers close feedback loops in milliseconds once they have suitable visual targets and constraints. An agent can supply these offline and turn complex manipulation tasks into visual servoing problems instead of acting in the loop itself. We propose Visual...
  </details>

- **2026-12-22** — Yihang Zhang, Shuai Yang, Boyun Zhang et al. — [HingeTrace: Learning Transferable 3D Motion Guidance for Articulated Object Manipulation](http://arxiv.org/abs/2612.36514v1)
  <details><summary>📄 Abstract</summary>
  Intermediate representations offer a way to transfer the visual-semantic knowledge of pretrained vision-language models (VLMs) to robot manipulation by connecting task understanding with execution. We introduce HingeTrace, a hierarchical framework for articulated object manipulation that uses 3D part-keypoint trajectories as motion guidance. Focusing on hinged objects, the high-level predictor combines RGB observations, language instructions, initial keypoints, and point-cloud geometry to predic...
  </details>

- **2026-12-22** — Zhe Liu, Huanbo Jin, Mingjian Luo et al. — [TempoPlan: Programmatic Task Planning with Online Scene Adaptation for Laboratory Robotics](http://arxiv.org/abs/2612.36513v1)
  <details><summary>📄 Abstract</summary>
  Robotic manipulation in biomedical laboratories must accommodate changes in object and equipment layouts while completing tasks within platform-defined deadlines. Demonstration-trained policies often require task-specific trajectories and fine-tuning to extend task coverage. Coding agents offer an alternative by composing reusable robot modules into executable programs, but iterative program synthesis and repeated test-time reasoning can incur substantial inference costs. We present TempoPlan, a...
  </details>

- **2026-12-22** — Bo Ni, Ngoc N. Tran, Ryan A. Rossi et al. — [What Do Linear Deception Probes Actually~Detect?](http://arxiv.org/abs/2612.36358v1)
  <details><summary>📄 Abstract</summary>
  Linear probes trained on language-model activations can detect strategic deception across diverse settings, yet their performance varies substantially across tasks and layers, raising a fundamental question: \emph{what do linear deception probes actually detect?} We show that a widely used representation-engineering construction primarily captures an instruction-induced persona state. Its training pairs contrast honest and deceptive instructions while holding the assistant's continuation fixed a...
  </details>

- **2026-12-22** — Haoming Li, Yezhou Yang, Taha Shaheen et al. — [4DTac: Imagining Touch from Visual Geometry for Contact-Rich Manipulation](http://arxiv.org/abs/2612.36281v1)
  <details><summary>📄 Abstract</summary>
  Tactile sensing is critical for contact-rich manipulation, yet tactile sensors remain costly, fragile, and absent from most robot datasets. We present 4DTac, which lets robot policies perceive and predict contact without tactile hardware by treating touch as 3D geometry. 4DTac introduces three components. (i) A geometry-driven procedure that synthesizes pseudo-tactile signals from object geometry and pose. (ii) A lightweight 3D-aware renderer that infers these signals from camera-derived scene g...
  </details>

- **2026-12-22** — Dongping Liu, Wei Xiong, Chao Hua et al. — [LongRua-Mech: Agency Above, Accountability Below for Compositional Robot-Use Agents](http://arxiv.org/abs/2612.36158v1)
  <details><summary>📄 Abstract</summary>
  We present LongRua-Mech, a training-free, contract-governed robot-use agent runtime built on an explicit architectural separation: policy agency above, deterministic physical accountability below. Unconstrained code-as-policy agents can transport after an empty grasp, act on stale viewpoints, or place slow model turns inside contact loops, whereas mandatory templates restrict multi-axis manipulation. Backed by frozen SAM 3 perception, LongRua-Mech's layered runtime (L0--L5) pairs episode-local P...
  </details>

- **2026-12-22** — Haizhou Zhao, Dian Yu, Ludovic Righetti et al. — [EnJade: Simulating Coupled Multi-Joint and Deformable Contact Dynamics](http://arxiv.org/abs/2612.36140v1)
  <details><summary>📄 Abstract</summary>
  Physics simulation underpins reinforcement learning and agentic robotics. Training and evaluating manipulation policies requires plausible contact with deformable objects at a limited cost per step. Global truncation can require successive updates to resolve multiple impacts, while local truncation can suppress feasible motion between neighboring bodies. We propose EnJade, a robotics-oriented simulator that retains the motion predicted by implicit dynamics and jointly selects admissible rigid an...
  </details>

- **2026-12-22** — Chenyuan Zhang, Haochong Luo, Guang Hu et al. — [Neuro-Symbolic LLM Agents for Social Deduction Games: Belief Tracking under Deception](http://arxiv.org/abs/2612.36094v1)
  <details><summary>📄 Abstract</summary>
  Social deduction games demand reasoning and decision-making under uncertainty and deception. Existing LLM-based and neuro-symbolic agents track beliefs over hidden roles, but they select actions by prompting, heuristics, or policies trained for a single game rather than by planning over their beliefs. We formulate these games as Partially Observable Stochastic Games. Taking the perspective of a single controlled agent with opponent models of the others, we reduce the problem to a POMDP over the ...
  </details>

- **2026-12-22** — Qiang Zhou, Han-Yi Lin, Jianing Deng et al. — [CausalCache: Aligning Computation with Action in Diffusion Policies](http://arxiv.org/abs/2612.36088v1)
  <details><summary>📄 Abstract</summary>
  Accelerating diffusion robot policies requires identifying computation that can be reused without compromising control. Feature similarity offers a convenient signal, but overlooks how approximation errors are transformed before they reach the robot: the remaining denoising network can absorb or amplify a local perturbation, while robot kinematics can turn similar joint-command errors into different end-effector displacements and rotations. We therefore view cache allocation as preserving task-s...
  </details>

- **2026-12-22** — Maxim Pugachev, Kristina Popova, Ilya Karsakov et al. — [Hybrid AI Platform for Automated Grading of Handwritten Mathematical Solutions](http://arxiv.org/abs/2612.37190v1)
  <details><summary>📄 Abstract</summary>
  Automated grading of handwritten mathematical solutions remains a challenging task due to the complexity of recognizing and evaluating unstructured responses. This paper presents the development and validation of a hybrid AI platform that integrates image preprocessing, LLM-based criteria generation, and an AI grader capable of assigning partial scores without using reference solutions. Experimental evaluation on 192 solution-expert score pairs from 60 applicants demonstrates substantial agreeme...
  </details>

- **2026-12-22** — Jennifer Hsia, Zachary C. Lipton, Aarti Singh — [When the Rule Is Clear but the Case Isn't: How User Claims Shape LLM Advice](http://arxiv.org/abs/2612.37107v1)
  <details><summary>📄 Abstract</summary>
  Giving advice based on a policy or regulation requires more than correctly interpreting the rule: the advice must also apply to the user's circumstances. Whether a rule applies to someone can depend on a single fact about them, and when a user leaves that fact out, language-model assistants usually say that the answer depends on it. We ask what happens when the user still leaves the fact out but claims that the rule applies to them, for example by saying that they are eligible. Using 63 scenario...
  </details>

- **2026-12-22** — Zhong-Xia Shang, Daniel Stilck França — [Decoded Quantum Interferometry Is the Dual of Encoded Hamiltonian Simulation](http://arxiv.org/abs/2612.37077v1)
  <details><summary>📄 Abstract</summary>
  Decoded quantum interferometry (DQI) is a recent breakthrough in quantum algorithms for structured optimization problems with potential superpolynomial speedup over known classical counterparts. Homomorphic polynomial transduction (HPT) generalizes DQI and explains it as a transduction from a source Hamiltonian $H_A$ to a target Hamiltonian $H_B$, related by a $*$-homomorphism: the Choi state of a polynomial $p(H_A)$ is transformed into that of $p(H_B)$. We show that this static problem is the d...
  </details>

- **2026-12-22** — Paul-Peter Arslan — [One Label to Identify, Not to Supervise: Escaping Majority Lock-in in Label-Free Self-Improvement](http://arxiv.org/abs/2612.37014v1)
  <details><summary>📄 Abstract</summary>
  Label-free self-improvement rewards a language model for agreeing with itself. This breaks down on systematic errors: when the model counts both ends of every date interval, its majority answer is the error, and the reward reinforces it. We show that no reward computed from the model alone can correct such errors in general, and that a label can, if it is spent to identify rather than to supervise. Diagnose-Then-Repair (DTR) uses a label to identify which candidate procedure is correct, includin...
  </details>

- **2026-12-22** — Jihun Kim, Dong Hyun Kim, Youngmin Kim et al. — [Ossa: A compact vision-language model trained on 2.36 million question-answer pairs for musculoskeletal radiograph interpretation](http://arxiv.org/abs/2612.36975v1)
  <details><summary>📄 Abstract</summary>
  Most artificial intelligence systems for musculoskeletal radiographs address one region and one finding, and the field lacks the large image-report and question-answer collections that underpin chest radiograph vision-language models (VLMs). Here we show that a compact VLM fine-tuned on curated multisource data can interpret musculoskeletal radiographs across body regions and tasks. We converted hospital reports, public labels, literature figures and CT projections into 2.36 million question-ans...
  </details>

- **2026-12-22** — Yaqiao Li — [EFX exists for four agents along a cycle or at most ten goods](http://arxiv.org/abs/2612.36871v1)
  <details><summary>📄 Abstract</summary>
  Whether an EFX allocation always exists for four additive agents dividing indivisible goods is a major open problem in fair division. We prove two existence results for complete allocations. First, if the four agents sit around a round table and EFX is required only between neighbors, we prove an EFX allocation always exists. In fact, our result is stronger. Second, we give a partially computer-assisted proof that an EFX allocation exists when there are at most ten goods.
  </details>

- **2026-12-22** — Mina Khadem, Sina Beyraghi, Giovanni Geraci — [TempoWiMAE: Self-Supervised Spatiotemporal Representation Learning for Wireless Channels](http://arxiv.org/abs/2612.36836v1)
  <details><summary>📄 Abstract</summary>
  We present TempoWiMAE, a self-supervised foundation model for dynamic channel state information (CSI), designed to capture the temporal evolution and spatial structure of wireless channels through bias-factored space-time attention, geometry-aware tubelet tokenization, and channel dynamics-aware pretraining. The proposed attention bias alternates temporal and spatial-frequency attention across Transformer layers, enabling a controlled comparison with joint attention under identical parameterizat...
  </details>

- **2026-12-22** — Félix Rosseeuw, Adil Bahaj, Mounir Ghogho — [CLARA: Clarification-Driven Measurement of Input Ambiguity in LLMs](http://arxiv.org/abs/2612.36830v1)
  <details><summary>📄 Abstract</summary>
  Instead of relying on traditional answer variability across query reformulations, we evaluate natural language ambiguity in large language models directly through model-generated clarifications. We hypothesize that vague inputs induce greater uncertainty, manifesting as increased semantic diversity in the clarifying questions an LLM produces. By applying simple semantic similarity metrics to these clarifications without requiring downstream answers, we identified a consistent, model-dependent re...
  </details>

- **2026-12-22** — Yunhang Yao, Shijie Ren, Haoyang Zhou et al. — [Measuring and Improving Sparse Autoencoder Monosemanticity](http://arxiv.org/abs/2612.36745v1)
  <details><summary>📄 Abstract</summary>
  Sparse autoencoders (SAEs) have recently attracted substantial attention in the field of mechanistic interpretability as a promising tool for interpreting the internal representations of large language models (LLMs), due to their ability to decompose dense LLM activations into more monosemantic and interpretable features. However, the training objectives of most existing SAEs primarily focus on reconstruction fidelity and sparsity, without explicitly encouraging semantic disentanglement. As a re...
  </details>

- **2026-12-22** — Romain Robbes, Théo Matricon, Thomas Degueule et al. — [Detecting Secret Agents](http://arxiv.org/abs/2612.36715v1)
  <details><summary>📄 Abstract</summary>
  In late 2025, coding agents evolved from experimental tools to mainstream practice, enabling autonomous tasks like bug fixes, feature development, and codebase ports. Their adoption, estimated at 32 to 38% in GitHub projects by mid-2026, marks a paradigm shift in software engineering. However, their activity is often partially observable, with some agents ("secret agents") leaving no explicit traces, complicating Mining Software Repositories (MSR) studies and project policy enforcement. This wor...
  </details>

- **2026-12-22** — Yair Neuman — [How Quiet is an Ant Pissing on Cotton? Metaphor, Creativity and Semantic Emergence in J-Space](http://arxiv.org/abs/2612.36712v1)
  <details><summary>📄 Abstract</summary>
  The idea of metaphor as mapping has been challenged by emergentist theories, proposing that metaphors creatively generate meaning rather than map pre-established attributes from a source domain. This paper introduces J-space, a recently identified latent workspace in large language models, as a novel platform for studying this emergence. Limited to an in-depth analysis of a few literary metaphors, I analyze the concepts activated by a metaphor's source and target domains, alone and in combinatio...
  </details>

- **2026-12-22** — Sebastian Lubos, Alexander Felfernig, Thi Ngoc Trang Tran et al. — [ProCon: Visualizing Argument-Based Group Preferences for Decision Support](http://arxiv.org/abs/2612.36672v1)
  <details><summary>📄 Abstract</summary>
  Group decisions in public and organizational settings often rely on input from multiple stakeholders, who express support or opposition to a suggested solution by articulating reasons, concerns, and evidence in free text. These stakeholders form a group whose preferences must be understood and addressed by decision-makers. While traditional preference aggregation methods combine votes into collective outcomes, they offer limited support for understanding detailed preference structures prior to d...
  </details>

- **2026-12-22** — Shihui Zang, Adrian E. Bayer, Moritz Münchmeyer — [MadEvolve: LLM-Optimized BAO Reconstruction and Cosmological Constraints from DESI DR1](http://arxiv.org/abs/2612.36655v1)
  <details><summary>📄 Abstract</summary>
  We apply \emph{MadEvolve}, an evolutionary algorithm-search framework based on large language models (LLMs), to baryon acoustic oscillation (BAO) reconstruction. Starting from standard BAO reconstruction, the search explores physically motivated modifications and discovers an algorithm, TWIST, that outperforms the human-designed baseline. TWIST replaces Gaussian smoothing with a Wiener-like filter, regularizes the selection function, adds a second-order tidal term, and solves for the displacemen...
  </details>

- **2026-12-22** — Xinchi Wei, Yinghan Shen, Huawei Shen — [Knowing How to Profile: Difficulty-Adaptive Inference for Reliable User Profiling](http://arxiv.org/abs/2612.36552v1)
  <details><summary>📄 Abstract</summary>
  User-profile inference derives multiple user attributes from historical interactions for personalized applications. These interactions provide evidence for inference that can be explicit, distributed across messages, internally conflicting, or insufficient, making inference difficulty user and attribute specific. Although large language models improve profile inference, they can still produce plausible but unsupported conclusions when evidence is weak. Confidence calibration and rejection of low...
  </details>

- **2026-12-22** — Hamud Ahmed, Ayhan Dil — [Series transformations with $r$-Stirling and $r$-Lah numbers](http://arxiv.org/abs/2612.36418v1)
  <details><summary>📄 Abstract</summary>
  We give two-parameter forms of both $r$-Stirling transforms and the $r$-Lah transform using exponential generating functions. The unsigned first-kind transform carries each second-kind $r$-Stirling column to the corresponding $r$-Lah column.   The inversion formulas relate derivatives of monomials to hyperharmonic numbers of complex order and to generalized Laguerre polynomials. For negative integer orders, we interpret two alternating sums by counting $r$-partitions with a singleton last block ...
  </details>

- **2026-12-22** — Xue-Jiao Cheng, Xiu-Bin Wang — [Exact physical spectra of breathers and rogue waves in a reverse-space nonlocal nonlinear Schrodinger equation](http://arxiv.org/abs/2612.36370v1)
  <details><summary>📄 Abstract</summary>
  We investigate modulational instability (MI) and the physical spectra of breathers and rogue waves in a reverse-space nonlocal nonlinear Schrödinger equation. We derive the MI regions for both nonlinear signs and specialize the algebraic relation between the Lax root differences and the MI dispersion relation to the reverse-space reduction. For the focusing case, a reduction-compatible Darboux transformation and residue calculus give the exact discrete spectra of Akhmediev breathers (ABs) and co...
  </details>

- **2026-12-22** — Junnan Nie, Linbo Zhai, Zitian Fan et al. — [Same Rankings, Different Learning Outcomes: Evaluating Visual Rewards for Robot Learning](http://arxiv.org/abs/2612.36350v1)
  <details><summary>📄 Abstract</summary>
  Visual reward and value models aim to support policy learning, yet their quality is often assessed through offline temporal correlation and trajectory-quality ranking. Strong performance on these metrics has been interpreted as evidence that their predictions provide useful rewards for learning. We test this interpretation through reinforcement learning experiments in simulation and on real robots. High offline scores do not consistently translate into learning gains, and adding highly scored re...
  </details>

- **2026-12-22** — Jung Han Shin, Sang Ah Lee, Soyeon Jun — [SPARK: From foundation-model representations to controllable feedback for creative ideation](http://arxiv.org/abs/2612.36348v1)
  <details><summary>📄 Abstract</summary>
  Language models can evaluate open-ended human ideas, but interpreting the internal features behind those evaluations and turning them into controllable feedback remains an open challenge. We introduce SPARK (Sparse-autoencoder Probing for Actionable Representation Keys), a framework that converts a frozen foundation-model readout into a cue selector adapted to a user's prior ideas without fine-tuning. SPARK scores ongoing ideas from dense representations and projects readout weights onto frozen ...
  </details>

- **2026-12-22** — Yuxuan Ma, Qianyuan Zou, Zezheng Guan et al. — [REDDI: Exploring the Everyday Uses and Roles of a Conversational Agent in Residential Care](http://arxiv.org/abs/2612.36299v1)
  <details><summary>📄 Abstract</summary>
  Conversational agents offer opportunities for companionship in residential care, yet how residents incorporate them into daily life and negotiate their roles remains underexplored. We present REDDI, a conversational AI speaker adapted through workshops with nine professional caregivers and deployed with 27 residents for two weeks. Drawing on 683 interaction sessions totaling 7,524.4 minutes, field observations, and 54 interviews, we examined everyday use and residents' interpretations of the age...
  </details>

- **2026-12-22** — Benjamin Wong, Lihu Chen, Francesca Toni — [Confidence Has Parts: The Circuit Components Behind Verbalised Confidence in LLMs](http://arxiv.org/abs/2612.36174v1)
  <details><summary>📄 Abstract</summary>
  LLMs can express uncertainty in their responses, but these verbalised confidences (VCs) tend to be overconfident. It remains unclear how LLMs compute confidence scores. Recent work interprets the mechanism of VC through cached retrieval, i.e., a confidence direction appears in the residual stream after the answer and is later read out at the confidence token. We refine this account at the fine-grained level of circuit components. Across two models and two datasets, we identify three specialised ...
  </details>

- **2026-12-22** — Osamu Fujino, Hiroshi Sato — [Projectivization of complete toric threefolds and flip graphs of tetrahedralizations](http://arxiv.org/abs/2612.36123v1)
  <details><summary>📄 Abstract</summary>
  We prove the Fujino-Sato conjecture in dimension three. In fact, any two complete $\mathbb{Q}$-factorial toric threefolds that are torically isomorphic in codimension one are connected by flips, flops, and anti-flips. Even for smooth complete toric threefolds, the minimum number of such transformations needed for projectivization can be any positive integer. In our examples, this minimum is attained by a sequence of flops through smooth threefolds. We also give a toric interpretation of the conn...
  </details>

- **2026-12-22** — Benyu Zhang, Jianpeng Cheng, Qiang Zhang et al. — [Do Neurons Stay Clean When a Language Model Becomes a Retriever?](http://arxiv.org/abs/2612.36120v1)
  <details><summary>📄 Abstract</summary>
  Search and recommendation systems increasingly build retrievers from large language models, often as encoders that turn a request or item into one vector. If such a retriever could be understood by reading its neurons, one could check why an item was retrieved. \citet{cammarata2026clean} had a model explain neurons in Qwen3-32B, and 89.6\% of explanations passed a test: a tester, seeing only an explanation, generates examples that should activate the neuron and near misses that should not, and, ...
  </details>

- **2026-12-22** — Anpu Li, Wenlan Wei, Wenhe Li — [Does Reinforcement-Learned Reasoning Make LLM Rerankers Generalise? A Reproducibility Study of Rank-R1](http://arxiv.org/abs/2612.36112v1)
  <details><summary>📄 Abstract</summary>
  Rank-R1 trains Setwise LLM rerankers with Group Relative Policy Optimization (GRPO) so that they reason before selecting the most relevant document. Its authors report that GRPO training matches supervised fine-tuning (SFT) in-domain with a fraction of the training data, and that it generalises better to reasoning-intensive retrieval, with a 14B model surpassing a GPT-4-based listwise reranker on BRIGHT. We replicate these experiments with the released code and checkpoints on a single 24 GB cons...
  </details>

- **2026-12-22** — Ding Zhang, Khai-Nguyen Nguyen, Yuyang Cheng et al. — [Mitigating Memorized Prior via Knowledge Retrieval Suppression in Vision-Language Models](http://arxiv.org/abs/2612.36063v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) are built on large language models (LLMs) and inherit their knowledge of the world. However, this memorized knowledge often overrides what the image shows: given a peacock with three legs, VLMs still answer two. Existing mitigation methods treat this as a vision problem, modifying the visual input or the attention to visual tokens. Yet, they barely reduce such errors. In this work, we show that VLMs can learn to follow the image from text alone, without seeing a sin...
  </details>

- **2026-12-21** — Zhilong Zhang, Yihao Sun, Longfei Li et al. — [Scaling Reinforcement Learning in World Models for Generalist Embodied Agents](http://arxiv.org/abs/2612.35592v2)
  <details><summary>📄 Abstract</summary>
  We investigate whether scaling reinforcement learning (RL) in a world model improves robot policy generalization to unseen real-world tasks. We begin by fine-tuning Omni, a pretrained unified multimodal model, on egocentric human video, UMI recordings, and real-robot trajectories to predict multi-view observations from visual histories and robot actions for closed-loop rollouts on novel tasks. To supply diverse training tasks at scale, we build an agent-driven task construction pipeline that gro...
  </details>

- **2026-12-21** —  HyWorld Team — [Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation](http://arxiv.org/abs/2612.34622v2)
  <details><summary>📄 Abstract</summary>
  We introduce \textbf{Hy-World 3}, a multimodal world model that systematically advances Hy-World 2 toward high-resolution, large-scale, and editable 3D world generation. Generating such worlds requires connecting visual synthesis, faithful spatial representations, and goal-directed manipulation. Hy-World 3 brings these capabilities together through three complementary modules: generator, reconstructor, and composer. The generator produces panoramas and high-resolution novel views to support the ...
  </details>

- **2026-12-21** — Jinfan Liu, Pei Liu, Shikun Huang et al. — [TreeHarness: Verified Task-Decomposed Search Trees for Experience Retrieval and a Causal Data Engine toward Recursive Self-Improvement](http://arxiv.org/abs/2612.34417v2)
  <details><summary>📄 Abstract</summary>
  World action models (WAMs) succeed on most atomic manipulation tasks but fail on long-horizon composite tasks, as they tend to forget the task state across interdependent subtasks. Unaware of the causal effects of their actions, they are also unable to determine where to backtrack after a failure. We cast long-horizon execution in simulation as a search problem and present TreeHarness, a harness that decomposes each task into Task, Subtask, Manipulation, and Step and attributes every failure to ...
  </details>

- **2026-12-21** — Zixuan Chen, Haiping Wang, Yuxin Qi et al. — [Co-Optimizing Compute and Network for Fast KV Cache Migration Across LLM Agents](http://arxiv.org/abs/2612.34363v2)
  <details><summary>📄 Abstract</summary>
  Multi-agent large language model (LLM) services often share long contexts from one specialized model to another. Recomputing the receiver's key-value (KV) cache repeats prefix work, but existing state-of-the-art migration methods repair the cache only on the receiver and leave sender compute idle. We present Handoff, which co-schedules sender compute, network transfer, and receiver compute to achieve high-performance KV cache migration. At each layer, Handoff chooses direct KV reuse, sender-side...
  </details>

- **2026-12-21** — Huiwen Yang, Yu Zhou, Luciano Baresi et al. — [Interaction-Aware Diffusion for Safety-Critical Scenario Generation via Latent World Models](http://arxiv.org/abs/2612.36025v1)
  <details><summary>📄 Abstract</summary>
  Effective simulation-based testing of autonomous driving systems (ADSs) requires realistic and safety-critical scenarios in which surrounding vehicles interact with the ego vehicle to expose unsafe decisions. However, search-based methods rely on costly simulation runs to observe such interactions, whereas learning-based methods are either constrained by predefined behavior templates or primarily guided by adversarial objectives that overlook the resulting interactions. In this paper, we present...
  </details>

- **2026-12-21** — Ning Liu — [Equilibrium of Thoughts: Reasoning as Iterative Stabilization Under Adversarial Probing](http://arxiv.org/abs/2612.35826v1)
  <details><summary>📄 Abstract</summary>
  Reasoning frameworks from Chain-of-Thought to Tree-of-Thoughts are constructive: they build an answer step by step, so a single early error cascades and is rarely caught. We propose Equilibrium of Thoughts (EoT), which reframes reasoning as stabilization under adversarial probing: generate an answer, attack it for the single strongest objection, revise if the attack lands, and repeat until the critic concedes. The accepted answer is the reasoning equilibrium, motivated by fixed-point, argumentat...
  </details>

- **2026-12-21** — Timothy Wong — [Artificial Intelligence in Wargaming and the Future of Operational Planning](http://arxiv.org/abs/2612.35591v1)
  <details><summary>📄 Abstract</summary>
  The automation of course of action development is well advanced. The automation of the wargame that tests those options against a thinking enemy is less discussed, and this article argues that it is the more consequential half, because of the recent advances the intelligent adversary is the one that matters most to a planner today. A language model can take in doctrine, intelligence reporting and commander's intent as plain text, then act within a wargame as an opposing force whose behaviour ref...
  </details>

- **2026-12-21** — Shumin Wang, Yuexiang Xie, Xiaomeng Chu et al. — [CSForge: Towards Autonomous Construction of Verifiable Environments for Computer Science Research Agents](http://arxiv.org/abs/2612.35575v1)
  <details><summary>📄 Abstract</summary>
  LLM-based agents are increasingly being developed for end-to-end computer science research (CSR), with further progress depending on reliable environments that can be constructed at scale to support their evaluation and improvement. Existing studies provide essential resources for evaluating research agents, but converting these resources into executable tasks remains challenging, as research objectives, experimental constraints, and evaluation protocols should be made explicit. We introduce CSF...
  </details>

- **2026-12-21** — Mariah L. Schrum, Deepak Edakkattil Gopinath, Zixuan Lao et al. — [From Skill Representations to Coaching Decisions: A Skill-Conditioned Policy for Real-Time Instruction](http://arxiv.org/abs/2612.35964v1)
  <details><summary>📄 Abstract</summary>
  Pretrained representations of people can support personalization by encoding stable individual characteristics. When an agent uses such a representation to act, its errors can affect the person it represents. We ask which decisions a pretrained human representation influences, whether those effects align with human behavior, and how mismatches affect interaction. In real-time verbal coaching for high-performance driving, we train a hierarchical policy conditioned on a skill embedding learned ind...
  </details>

- **2026-12-21** — Thomas Debris-Alazard, Maxence Jauberty — [When Delsarte meets Regev: a quantum algorithm for sampling dual points from Homogeneous spaces](http://arxiv.org/abs/2612.35946v1)
  <details><summary>📄 Abstract</summary>
  Regev's quantum reduction has proved to be a fundamental quantum algorithm in cryptography, but also in quantum computing. This reduction demonstrated that Learning With Errors (LWE) is a problem particularly well-suited to cryptography by identifying its source of hardness and thereby providing strong guarantees regarding its difficulty. Regev's framework has also proved to be useful in demonstrating quantum advantages.   We extend Regev's reduction to a much more general context using objects ...
  </details>

- **2026-12-21** — Wan Faris Aizat Wan Aasim, Ahmad Mahmood, James Richard Forbes et al. — [Physics-Aware Action Shaping for Safe Reinforcement Learning of Tilt-Rotor VTOL Velocity Control](http://arxiv.org/abs/2612.35732v1)
  <details><summary>📄 Abstract</summary>
  A reinforcement learning (RL) outer loop in cascade autonomous aerial vehicle (AAV) control issues velocity commands that, unchecked, can exceed what the vehicle can realise. On a quad tilt-rotor vertical take-off and landing (VTOL) aircraft, whose actuator authority depends on rotor tilt and roll, feasibility is per-axis and state-dependent, which safe-RL methods commonly address by projection hidden from the agent or unenforced penalties. The proposed Physics-Aware Action Shaper is a dual-role...
  </details>

- **2026-12-21** — Haoran Ding, Zhaoguo Wang, Martin Rinard — [Anchor: Automated Generation of Specification and Proof for System Verification](http://arxiv.org/abs/2612.35716v1)
  <details><summary>📄 Abstract</summary>
  We present Anchor, a system that uses an LLM to generate specifications and correctness proofs for software systems. Starting with specifications for top level functions, Anchor automatically generates and proves specifications of invoked internal functions. Large software systems also invoke external functions such as system calls and third party APIs. Verified systems come with specifications for these external functions but these specifications are typically trusted because the code is unavai...
  </details>

- **2026-12-21** — Lakmina Gamage, Vishwani Geeganage, B. H. Sudantha et al. — [Reactive Control for Discrete Action Vision-Language Navigation: Bridging CoT-VLN Planners and Safe Execution](http://arxiv.org/abs/2612.35640v1)
  <details><summary>📄 Abstract</summary>
  Discrete vision-language navigation systems face a critical planning-execution gap as planners predict action chunks while agents execute commands step-by-step, unable to respond to obstacles appearing during execution. This problem is amplified in modern Chain-of-Thought Vision-Language Navigation (VLN) systems where inference takes several seconds. We address this with a hierarchical architecture that inserts a learned low-level controller between a frozen Vision-Language Model (VLM) planner (...
  </details>

- **2026-12-21** — Harsh Amin, Evren Yortucboylu, Vishaal Kapoor et al. — [ETHOGRAM: Clustering Tool-Use Traces by Executable Behavior](http://arxiv.org/abs/2612.35583v1)
  <details><summary>📄 Abstract</summary>
  Production LLM agents emit large volumes of tool-use traces, most of which repeat a small number of underlying procedures. We present ETHOGRAM, a system that clusters agent traces by their executed behavior, the ordered sequence of tool calls, rather than by the user request that triggered them, to distill redundant traffic into representative scenario candidates and surface traces that match no known behavior as potential drift for review. Two difficulties shape the design. Execution order carr...
  </details>

- **2026-12-21** — Longhua Li, Jiaze Xu, Junhao Lv et al. — [Rethinking Directional Constraints in Continual Learning through Spectral Capacity](http://arxiv.org/abs/2612.36720v1)
  <details><summary>📄 Abstract</summary>
  Subspace-based continual learning methods constrain update directions in seemingly contradictory ways: some isolate task updates in orthogonal subspaces to reduce interference, whereas others encourage subspace sharing to promote transfer. Despite these opposing designs, both families exhibit similar update-spectrum patterns that differ markedly from unconstrained fine-tuning. To isolate this spectral effect, we replace each method's directional constraint with a training-time constraint that ma...
  </details>

- **2026-12-21** — Yuhan Wang, Zhiqin Chen, Zhen Chen et al. — [PointEdit: Precise and Intuitive Image Editing with Sparse Control Points](http://arxiv.org/abs/2612.35856v1)
  <details><summary>📄 Abstract</summary>
  Modern generative image editors typically edit an input image based on a text instruction, sometimes with additional controls such as masks. However, precise object manipulation remains challenging as such inputs lack sufficient spatial information on how the edit should be performed. Sparse points offer an intuitive way for users to specify an edit yet carry precise spatial information, making them a natural interface for general-purpose editing. Nevertheless, due to the lack of training data w...
  </details>

- **2026-12-21** — Zhilong Zhang, Yihao Sun, Longfei Li et al. — [Scaling Reinforcement Learning in World Models for Generalist Embodied Agents](http://arxiv.org/abs/2612.35592v1)
  <details><summary>📄 Abstract</summary>
  We investigate whether scaling reinforcement learning (RL) in a world model improves robot policy generalization to unseen real-world tasks. We begin by fine-tuning Omni, a pretrained unified multimodal model, on egocentric human video, UMI recordings, and real-robot trajectories to predict multi-view observations from visual histories and robot actions for closed-loop rollouts on novel tasks. To supply diverse training tasks at scale, we build an agent-driven task construction pipeline that gro...
  </details>

- **2026-12-21** — Michel Caffarel, Pierre Del Moral, Mathieu Gerber — [Estimating the excited states of positive integral operators with Feynman--Kac particle models](http://arxiv.org/abs/2612.35950v1)
  <details><summary>📄 Abstract</summary>
  We estimate the excited eigenpairs of a Feynman--Kac operator $Q=GM$, where $G$ is a positive potential and $M$ a Markov kernel reversible with respect to an unknown measure, from evaluations of $G$ and simulations of $M$ only. The Doob $h$-transform of $Q$ with respect to its ground state turns the excited spectrum into that of a reversible Markov kernel, which a Galerkin method recovers from the time-lagged covariances of the associated stationary process. These covariances are approximated by...
  </details>

- **2026-12-21** — Xiao Xiao, Jiashu He, Sizhuang He et al. — [Exploring multicellular regulatory networks with a multi-agent AI system](http://arxiv.org/abs/2612.35868v1)
  <details><summary>📄 Abstract</summary>
  Identifying ligand--receptor interactions that drive pathogenic cell states can reveal targets for therapeutic intervention. Yet linking intercellular signals to downstream transcriptional programs remains challenging: it requires both single-cell spatial resolution and transcriptome-wide coverage from scRNA-seq and imaging-based spatial transcriptomics but imputation results varies across methods, statistical models with different inductive bias and assumpations often disagree, and running mult...
  </details>

- **2026-12-21** — Dasol Kim, Junseok Seo, Jiangxu Li et al. — [Electrically Tunable Correlated Spin Gaps in Rhombohedral Graphene](http://arxiv.org/abs/2612.35851v1)
  <details><summary>📄 Abstract</summary>
  Two-dimensional crystalline and moiré materials have emerged as highly tunable platforms to study interaction-driven electronic states. While DC transport identifies a plethora of correlated insulating and metallic states, their energy scales and symmetry fingerprints remain challenging to access with conventional spectroscopy in micron-scale, dual-gated devices. Here we report synchrotron-based Fourier-transform infrared photocurrent spectroscopy of rhombohedral pentalayer graphene. Compared wi...
  </details>

- **2026-12-21** — Chahat Kalsi, Hossein Fathollahian, Luca Reichmann et al. — [BioSET: Interactive Visual Analysis of Biomarker Co-localization in Large Multi-Volume Tissue Data](http://arxiv.org/abs/2612.35829v1)
  <details><summary>📄 Abstract</summary>
  We present BioSET, a set-based visual analytics approach for exploring and analyzing terabyte-scale biological multi-volume tissue data at cellular resolution. Advances in 3D immunofluorescence microscopy enable detailed observation of protein biomarkers that reflect cellular functions. Regions where these biomarkers co-localize can reveal cellular interactions and mechanisms underlying diseases such as cancer. BioSET enables the analysis of these co-localizations through visual guidance methods...
  </details>

- **2026-12-21** — Peyman Milanfar, Mauricio Delbracio — [From Adaptive Filtering to Diffusion Models on Natural Image Manifolds: A Primer](http://arxiv.org/abs/2612.35771v1)
  <details><summary>📄 Abstract</summary>
  We show that modern diffusion and flow-matching models can be understood as multi-scale generalizations of classical data-adaptive pseudo-linear filters operating on curved image manifolds. Applying an optimal denoiser in one shot blurs fine details, and naively cascading denoisers either collapses the spectrum or distorts coarse and fine scales; embedding the clean-signal predictor inside a discretized reverse-ODE step avoids both failures by blending an identity term with the denoiser across a...
  </details>

- **2026-12-21** — Heidy M. Quitián-Lara, Adam Vyjidak, Barbara Michela Giuliano et al. — [Deuterated formaldehyde in interstellar ice analogues: Laboratory infrared spectra in H2O-, CO-, and CO2-rich environments](http://arxiv.org/abs/2612.35714v1)
  <details><summary>📄 Abstract</summary>
  Formaldehyde (H$_2$CO) is an important intermediate in interstellar ice chemistry, and its deuterated isotopologues can provide information on the chemical history of cold molecular material. However, the infrared signatures of deuterated formaldehyde in mixed ices remain poorly characterised. We present Fourier-transform infrared (FTIR) spectra of pure H$_2$CO and D$_2$CO ices and of binary and ternary mixtures containing H$_2$O, CO, and CO$_2$, including premixed and layered samples. Our resul...
  </details>

- **2026-12-21** — Roy Abel, Shimon Ullman — [What the Weights Say and What the Model Knows](http://arxiv.org/abs/2612.35664v1)
  <details><summary>📄 Abstract</summary>
  A hypernetwork can compile a document into a low-rank adapter on a frozen language model. We measure what that adapter stores, in the weights and in the answers, on the same controlled documents. Cosine similarity in the adapter ranks a one-fact edit as closer to the original than a paraphrase of the same facts. The probability that the paraphrase is closer is 0.000 for a shared-basis core and for the official Doc-to-LoRA checkpoint, against 0.133 for a sentence embedding. The same comparison on...
  </details>

- **2026-12-21** — Daniel Palamarchuk, Zhongzheng Xu, Sarah Wiegreffe — [Revisiting and Expanding Circuit Overlap Metrics via a Compositional Penguins Task](http://arxiv.org/abs/2612.35319v2)
  <details><summary>📄 Abstract</summary>
  Understanding whether large language models (LLMs) reuse circuit components/mechanisms across tasks is a central question in mechanistic interpretability. However, circuit overlap does not always predict the ability for one task to perform another, known as cross-task faithfulness (CTF), and comparisons across disparate tasks obscure whether this discrepancy reflects differences between task families, between tasks within a family, or variants of the same task. We introduce a novel penguin track...
  </details>

- **2026-12-21** — Shihe Zhou, Yichao Zhong, Haoguang Mai et al. — [From Dive to Rise: Motion-Driven Humanoid Goalkeeping with Diving Saves and Whole-Body Recovery](http://arxiv.org/abs/2612.35238v1)
  <details><summary>📄 Abstract</summary>
  Humanoid goalkeeping needs fast ball prediction, dynamic whole-body saves that may end on the ground, and a way back up for the next shot. We present a goalkeeping system for the Booster K1 humanoid that dives for hand-thrown balls, gets up after the dive, and hands over to walking, without motion capture and without a camera in the loop. A LiDAR behind the goal tracks the ball and three markers on the robot. A ballistic $χ^2$ test finds the moment the ball leaves the thrower's hand, and only th...
  </details>

- **2026-12-21** — Yang Liu, Liang Feng Zhang — [Verifiable Information-Theoretic HSS over General Adversary Structures](http://arxiv.org/abs/2612.34679v1)
  <details><summary>📄 Abstract</summary>
  Homomorphic secret sharing (HSS) is a cryptographic framework enabling clients to distribute private inputs among multiple servers. These servers subsequently evaluate a function over the shares without compromising the confidentiality of the underlying data. In an additive HSS scheme, the final result is reconstructed by summing the output shares provided by the servers. Although efficient, standard HSS assumes that servers follow the protocol honestly. Verifiable HSS (VHSS) adds a layer of sec...
  </details>

- **2026-12-21** — Deepali Bhanushali, Aakansha Nagwani, Annie Rathore et al. — [Scaling SDN Control Planes with Multi-Agent Reinforcement Learning](http://arxiv.org/abs/2612.34458v1)
  <details><summary>📄 Abstract</summary>
  Modern Wide-Area Software-Defined Networks (WAN-SDNs) face critical challenges regarding scalability, control-plane propagation latency, and single-points-of-failure due to their reliance on centralized control architectures. While logically distributed SDN controllers mitigate structural vulnerabilities, existing static or heuristic-based controller load-balancing and inter-domain routing protocols cannot adapt to highly dynamic, asymmetric traffic demands. This paper presents an Intelligent, D...
  </details>

- **2026-12-21** — Tianxing Wu, Yuanzheng Ci, Kaixin Ding et al. — [States Before Pixels: Large-scale Text-to-Video Generation in Representation Space](http://arxiv.org/abs/2612.35523v1)
  <details><summary>📄 Abstract</summary>
  Video representations learned by vision foundation models encode scene semantics and dynamics as spatiotemporal world states beyond pixel appearance. While representation autoencoders have shown promise for image generation, representation-space video generation remains largely underexplored, with the higher dimensionality of video representations posing additional challenges. In this paper, we demonstrate that native video representations can serve as effective modeling targets for large-scale,...
  </details>

- **2026-12-21** — Runpei Dong, Xialin He, Saurabh Gupta et al. — [Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots](http://arxiv.org/abs/2612.35514v1)
  <details><summary>📄 Abstract</summary>
  We study agentic humanoid robot learning through self-improving motion synthesis, leveraging coding agents' reasoning, tool use, and continual learning. Our approach rests on three insights: (1) high-DoF whole-body motion can be produced by editable code, (2) comparing kinematic references with physical execution reveals kinematic-dynamic mismatches, and (3) language-only recursive self-improvement distills verified reflections, tools, and skills into transferable context without weight updates....
  </details>

- **2026-12-21** — Nikita Zaigraev — [Gauge-invariant off-shell actions for massive $4D,\mathcal N=2$ BPS higher-spin supermultiplets](http://arxiv.org/abs/2612.35496v1)
  <details><summary>📄 Abstract</summary>
  We construct gauge-invariant off-shell harmonic superspace actions for massive \(4D,\mathcal N=2\) BPS higher-spin supermultiplets of arbitrary integer spin \(s\geq 2\) by Kaluza--Klein reduction of massless \(5D,\mathcal N=1\) theories. The reduction is performed at the level of unconstrained analytic prepotentials, preserving manifest supersymmetry and Grassmann analyticity. The Kaluza--Klein mass enters only through a central-charge deformation of the harmonic derivatives, with no explicit ma...
  </details>

- **2026-12-21** — Kevin Zhang, Magnus Ma, Luke Menezes et al. — [SEM-FASTGym: Dataset and Reinforcement Learning Agent for Focus and Astigmatism Correction in Scanning Electron Microscopy](http://arxiv.org/abs/2612.35441v1)
  <details><summary>📄 Abstract</summary>
  Self-driving laboratories (SDLs) produce materials in large batches and require fast, automated characterization to match their high throughput. Scanning electron microscopy (SEM) is a popular and fundamental technique for surface morphology analysis, making autonomous SEM an attractive solution for high-throughput characterization. However, because focus and astigmatism must be tuned before every micrograph capture, autonomous SEM depends on reliable autofocus and automated stigmator correction...
  </details>

- **2026-12-21** — Marco F. da Silva, Alberto Aleta, Yamir Moreno — [Ordinal Axes in the Geometry of Ordered Categorical Knowledge in LLMs](http://arxiv.org/abs/2612.35440v1)
  <details><summary>📄 Abstract</summary>
  Nothing in the word viscount says that it outranks baron, yet language models answer most questions about such ordered categories correctly, even though their order is a convention that cannot be read off the words. Current accounts of concept geometry describe continuous, cyclic and unordered categorical concepts, but not how such orders are represented. We find that ordered categories are organised along an ordinal axis in the residual stream. The axis can be recovered from the activations of ...
  </details>

- **2026-12-21** — Zheng Zhang, Yu Chen — [Rationalizing Large Language Model Bargaining Behavior via the Geometry of Equilibrium-Compatible Preferences](http://arxiv.org/abs/2612.35288v1)
  <details><summary>📄 Abstract</summary>
  Which contract valuations could explain every choice a large language model (LLM) makes when bargaining for a principal? We retain all valuations under which one subgame perfect equilibrium supports the agent's choices. With the rules and the opponent's valuations fixed, this set is a finite union of convex cones. We locate the first decision that excludes the principal's valuations, measure the smallest change in their relative values and test whether revising one contract value suffices. We st...
  </details>

- **2026-12-21** — Kaloian D. Lozanov — [The Resonant Schwinger effect: evading the Schwinger suppression with an oscillating electric field](http://arxiv.org/abs/2612.35242v1)
  <details><summary>📄 Abstract</summary>
  In the Schwinger effect, the time it takes for a constant electric field to produce electron-positron pairs is exponentially large for a sub-critical electric field, $|E_3|<E_c=m^2/e=1.32\times10^{18}{\rm V}{\rm m}^{-1}$. The occupation numbers of the excited electron-field modes are also exponentially suppressed, $\leq \exp\left({-πm^2/(e|E_3|)}\right)$. In this work we show that an oscillating electric field, $E_3(t)=E_{\rm max}\sin(Ωt)$, can avoid these suppressions, if $E_{\rm max}$ or $Ω$ i...
  </details>

- **2026-12-21** — Shihua Zhang, Zhenxiong Tan, Shizun Wang et al. — [Keep Moving, Robot](http://arxiv.org/abs/2612.35234v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) have emerged as native robot-use agents (RUAs). Given camera views, robot states, and a language instruction, an RUA can directly generate one end-effector (EEF) command per inference. In a typical synchronous loop, the robot observes the effect of each motion and waits for the VLM to decode the next command, disrupting motion continuity. Even if the VLM responds instantly, conventional controllers may still require the robot to stop at intermediate targets, comprom...
  </details>

- **2026-12-21** — Fiza Pathan, Sudhanshu Kakkar, Azizul Haque et al. — [Recovery Misread as Relapse: Benchmarking Temporal Trajectory Blindness in Social Media Mental Health Screening](http://arxiv.org/abs/2612.35202v1)
  <details><summary>📄 Abstract</summary>
  Automated social media screening is increasingly explored to identify people needing mental health support. Consider this post: "Last year I was depressed and hopeless, crying every night and pushing everyone away. These days I'm doing much better." Despite several signs of distress, the writer describes improvement. A model relying on such signs may flag this person while missing others still struggling. To our knowledge, there is hardly any dataset in the literature that records whether a narr...
  </details>


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 781 |
| prompt-injection | 780 |
| memory-poisoning | 62 |
| tool-use-attack | 197 |
| backdoor | 619 |
| adversarial-attack | 715 |
| privacy-leakage | 4932 |
| steganography | 108 |
| misuse | 1493 |
| red-teaming | 171 |
| vulnerability | 4615 |
| defense | 4681 |
| alignment | 4337 |
| robustness | 4737 |
| watermark | 973 |
| unlearning | 151 |
| agent-safety | 72 |
| benchmark | 84 |
| survey | 528 |
| other | 13598 |

---

📚 **全部 43634 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-24 04:46:46*