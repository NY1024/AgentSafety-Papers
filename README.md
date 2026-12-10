<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-41346-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-10 21:50 ｜ **论文总数 / Total Papers**: 41346（近 30 天 / Recent 30 days: 4756）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 41346 篇论文（含摘要、分类筛选、搜索）/ View all 41346 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 759
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 750
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 62
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 188
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 594
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 704
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4801
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 99
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1439
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 163
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4421
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4405
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4111
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4495
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 899
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 145
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 68
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 81
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 499
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 12663

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 4756 篇，完整 41346 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 4756 papers from the last 30 days (with date, authors & abstract). For the full list of 41346 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 3 papers

- **2026-12-09** — Qingyuan Zhong, Zhan Yu, Jing Zhao et al. — [SafeGuide: From Refusal to Positive Guidance, A Large-Scale Bilingual Dataset for LLM Safety Alignment](http://arxiv.org/abs/2612.15066v1)
  <details><summary>📄 Abstract</summary>
  The rapid advancement of Large Language Models (LLMs) has highlighted the importance of ensuring their safety. However, progress in LLM safety alignment is hindered by two limitations: (1) current research mainly focuses on designing safety benchmarks and safety classifiers, with little emphasis on developing training datasets; and (2) existing public safety alignment datasets suffer from limitations, including limited coverage of safety categories, low-quality responses that rely on refusals or...
  </details>

- **2026-12-09** — Xi Wang, Songlei Jian, Yiming Zhang et al. — [GeoHyper: A Geometry-Constrained Hypernetwork for Context-Conditioned LoRA Generation in Multimodal Jailbreak Defense](http://arxiv.org/abs/2612.14611v1)
  <details><summary>📄 Abstract</summary>
  Despite advances in safety alignment, Vision-Language Models (VLMs) frequently fail to generalize across structurally diverse and evasive attack scenarios. While recent defenses use independently derived safety-reference signals to guide inference-time decisions, they remain vulnerable to diverse jailbreaks. We first conduct an empirical study and discover that complex multimodal attack-context variations significantly weaken the safety-reference signals used for defense decisions, motivating sa...
  </details>

- **2026-12-09** — Ahmed Abdelnaby, Mohamed Elmahallawy — [Towards Safe Robotic Perception: A Black-Box Defense Against Typographic and Visual Jailbreak Attacks in LVLMs](http://arxiv.org/abs/2612.14241v1)
  <details><summary>📄 Abstract</summary>
  Large Vision--Language Models (LVLMs) are increasingly deployed in embodied AI and robotic systems, where compromised visual perception can propagate to unsafe downstream decisions. LVLMs remain vulnerable to adversarial visual manipulations such as typographic attacks, visual jailbreaks, and backdoor triggers. However, existing defenses typically require white-box access, adversarial retraining, or large labeled datasets, which excludes proprietary LVLMs and resource-limited robots. We propose ...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 10 papers

- **2026-12-09** — Xu Zheng, Shouwei Gao, Chao Shi et al. — [Authorizing Agent Tool Calls on Clean Model State](http://arxiv.org/abs/2612.15274v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents read emails, documents, and web pages written by third parties, and then call tools, such as sending email or transferring money, with the user's authority. Instructions hidden in that content, known as indirect prompt injection, can turn these tool calls against the user. Defenses built into agent frameworks add the framework to the trusted computing base, and their rules force a hard choice. They block valid calls after the first untrusted read, ask the user a...
  </details>

- **2026-12-09** — Harini Dandu, Varun Vankineni — [Static Benchmarks Are Not Enough: The Need for Dynamic, Adversarial Evaluation of PHI-Handling Medical Agents](http://arxiv.org/abs/2612.15167v1)
  <details><summary>📄 Abstract</summary>
  Security evaluation for medical generative AI still relies on static benchmarks utilizing fixed targets, fixed environments, and aggregate scores. These tests support regression and comparison, but provide weak evidence about deployed, tool-using medical agents that process protected health information (PHI), ingest attacker-influenced content, and apply role- and context-dependent access policies. These systems are exposed to attacks through retrieval, identity ambiguity, workflow misuse, autho...
  </details>

- **2026-12-09** — Chandan Vedavyas, Anand Rao — [Agentic AI Systems as Digital Insiders: The MA-STITM Framework for Multi-Agent Insider Threat Detection and Control](http://arxiv.org/abs/2612.14289v1)
  <details><summary>📄 Abstract</summary>
  Autonomous AI agents deployed in enterprises hold valid credentials, operate inside organizational trust boundaries, and execute consequential actions without per-action human approval: the same structural conditions that insider threat research identifies as preconditions for insider risk. We introduce the Multi-Agent Socio-Technical Insider Threat Model (MA-STITM), which maps the five CERT insider threat categories to agentic equivalents, adds a sixth agent-specific category (the Cascading Amp...
  </details>

- **2026-12-09** — Xinlong Xu, Leiming Yan — [BadCarrier: Exploiting GraphRAG Retrieval Interfaces for Prompt Injection](http://arxiv.org/abs/2612.14246v1)
  <details><summary>📄 Abstract</summary>
  Graph Retrieval-Augmented Generation (GraphRAG) can expose source text that was not itself ranked for query relevance. Prior attacks on conventional RAG target passage retrieval or answer generation, while attacks on GraphRAG typically target graph knowledge or reasoning. By formalizing GraphRAG retrieval as query-to-graph mapping, graph propagation, and graph-to-text projection, we identify a structural prompt-delivery vulnerability: the graph object that earns retrieval relevance need not be t...
  </details>

- **2026-12-08** — Daniele Comi — [GAIT: Verifying AI Agents' Conduct Against Their Declared Intent with Goal-Conditioned World Models and Anytime-Valid Tests](http://arxiv.org/abs/2612.14080v1)
  <details><summary>📄 Abstract</summary>
  AI agents act under a declaration: a task, a mandate, or an objective announced to another agent. Prompt injection, a compromised tool or a misaligned model can make an agent pursue something else while every individual action remains permitted. We present GAIT, which tests a declaration against conduct. A goal-conditioned world model, trained self-supervised on honest traffic in a joint-embedding predictive architecture, gives a predictive density for the agent's next move under any objective. ...
  </details>

- **2026-12-08** — Sai Yashwant, Siddhartha Jain, Shreyash Gupta et al. — [Securing LLM-Based Resume Parsing Systems from Adversarial Document Threats](http://arxiv.org/abs/2612.13226v1)
  <details><summary>📄 Abstract</summary>
  Resume parsing systems increasingly combine local text extraction, optical character recognition (OCR), vision models, and large language models (LLMs) to transform heterogeneous documents into structured candidate profiles. This capability creates an untrusted-document boundary: an uploaded resume can contain instructions directed at an LLM, machine-readable text concealed from human reviewers, Unicode and encoding evasions, multilingual adversarial content, or sensitive personal data. We prese...
  </details>

- **2026-12-08** — Baicheng Chen, Anirudh Satheesh, Lingzhi Yuan et al. — [LatentShield: Composable Latent Multi-Agent Systems with Decision-Boundary Monitoring](http://arxiv.org/abs/2612.12681v1)
  <details><summary>📄 Abstract</summary>
  Latent communication lets language-model agents exchange continuous representations directly, but removes the textual handoffs inspected by conventional text-based monitors. We introduce LatentShield, which combines a two-scale communication architecture with safety monitoring at decision boundaries. Rather than propagate latent states through an entire agent graph, we partition the workflow into Multi-Agent Decision Units (MDUs): agents communicate in latent space within each MDU, while only to...
  </details>

- **2026-12-08** — Hemanth HM — [Nullspan: Single-Pass Grounded Extraction, Calibrated Abstention, and Tree-Isolated 8K Typed Decisions with Zero Output Tokens](http://arxiv.org/abs/2612.12539v1)
  <details><summary>📄 Abstract</summary>
  Production data extraction and workflow routing pipelines rely on autoregressive LLMs constrained to emit JSON token by token, causing four structural failure modes: per-token latency and output-token billing on multi-field documents, forged values under indirect prompt injection, uncalibrated hallucinations instead of abstention on missing fields, and option-order bias across candidate labels. We present Nullspan, an open-weights dual-engine encoder framework for grounded structured extraction ...
  </details>

- **2026-12-08** — Qiang Yu, Chuanyi Liu — [SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents](http://arxiv.org/abs/2612.12436v1)
  <details><summary>📄 Abstract</summary>
  Indirect prompt injection (IPI) embeds malicious instructions in tool responses and induces large language model (LLM) agents to issue unauthorized tool calls. Existing defenses either leave a high attack success rate (ASR) or block most attacks at the cost of a marked drop in task completion. We propose SRGuard, which derives the verdict on each tool call through guided step-by-step reasoning. Security rules prefilled by the server constrain the reasoning space, and fixed provenance questions g...
  </details>

- **2026-12-08** — Shazid Bin Zaman, Sohan Gyawali, Ciprian Popoviciu et al. — [Layered Role Authorization for LLM-Enabled Smart-Home Assistants: Execution-Time Enforcement Against Prompt Injection](http://arxiv.org/abs/2612.12274v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM)-enabled smart-home assistants translate natural-language requests and contextual information into operations that change the state of Internet of Things (IoT) devices. Prompt injection can manipulate these systems into proposing unauthorized or unintended operations. This paper presents a layered authorization architecture that separates natural-language interpretation from device execution. Identity and household-role information remain under application control, and ...
  </details>


### 📂 memory-poisoning
*记忆投毒与篡改 / Memory Poisoning & Tampering* — 1 papers

- **2026-12-08** — Rujin Liang, Siyuan Chen, Zhongpu Chen et al. — [Poisoning Multimodal RAG Through Visual Content Alone: Attacks, Analysis, and Defenses](http://arxiv.org/abs/2612.12639v1)
  <details><summary>📄 Abstract</summary>
  Multimodal retrieval-augmented generation (RAG) is vulnerable to visual knowledge poisoning when retrieved images misrepresent query-relevant facts. Prior work on multimodal RAG poisoning largely targets these systems through textual payloads, such as manipulated captions or text embedded in images, and reports aggregate attack success rates (ASRs), which obscure how often poisoned evidence overturns otherwise correct answers. Meanwhile, existing image factuality benchmarks overlook how entity a...
  </details>


### 📂 tool-use-attack
*工具使用攻击 / Tool-Use Attacks* — 1 papers

- **2026-12-07** — Zhongpu Chen, Rujin Liang, Zhenzhu Chen et al. — [What You Scan Is Not What You Consume: Charset-Induced Smuggling in LLM Application Pipelines (Extended Version)](http://arxiv.org/abs/2612.10582v2)
  <details><summary>📄 Abstract</summary>
  Modern LLM applications increasingly rely on external resources, such as knowledge bases and agent skills, to enhance their capabilities. However, this reliance also exposes LLM application pipelines to new security risks. In this paper, we present a measurement study of an attack surface arising from three significant yet overlooked charset-processing gaps between security scanners and downstream consumers. Through an audit of more than 20 systems (e.g., SkillSpector, LlamaIndex) and 13 charset...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 3 papers

- **2026-12-09** — Sourish Dey — [From Predicting to Deciding:A Causal Agentic Framework for Conversational Intervention Analysis in Retail](http://arxiv.org/abs/2612.15411v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents are increasingly used as natural-language interfaces to business data, but the analytics they call are usually predictive rather than interventional. Business questions such as "which lever should I pull, and by how much?" cannot be answered reliably from historical correlations: a promotion timed around a holiday can look more effective than it really was. We present a framework that couples causal inference with a conversational agent, so a non-technical user ...
  </details>

- **2026-12-09** — Renugadevi N, Vignesh Kumar Kembu, Antonino Nocera et al. — [DP-RAG: Dual-Database Document Supply-Chain Poisoning in Retrieval-Augmented Generation](http://arxiv.org/abs/2612.15364v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) Retrieval-Augmented Generation (RAG) grounds LLMs in domain-specific knowledge bases, but introduces severe security vulnerabilities along the document supply chain. Existing security studies often evaluate isolated attack techniques, rely on rigid binary metrics, or assume unrealistic privileges such as access to model weights or pipeline code. To address these limitations, we present DP-RAG (Dual-database Poisoned RAG), a reproducible framework that maintains paral...
  </details>

- **2026-12-08** — Hao Fang, Mingzu Liu, Xiankai Lu et al. — [Tri-Component Attention Profiling for Training-Time Backdoor Defense in Multimodal Large Language Models](http://arxiv.org/abs/2612.13048v1)
  <details><summary>📄 Abstract</summary>
  Fine-tuning multimodal large language models (MLLMs) on externally supplied data exposes them to backdoor attacks. Existing defenses based on spatial attention concentration struggle with distributed visual and textual triggers, while post-hoc purification requires an additional fine-tuning run. We observe that backdoor activation alters how deep attention heads allocate attention across system instructions, visual tokens, and user queries. This observation motivates Tri-Component Attention Prof...
  </details>


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 6 papers

- **2026-12-09** — Yi Sun, Yu Zheng, Zhengya Wu et al. — [Knowledge Access Control for Large Language Models: Foundations, Frameworks, and Techniques](http://arxiv.org/abs/2612.15133v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) encode knowledge in shared parameters and may access external resources at inference time, complicating the identification and delineation of protected objects. Knowledge access control (KAC) governs access to this knowledge and the use of model capabilities according to subject permissions and runtime context. We develop an end-to-end analytical framework spanning authorization, authentication, enforcement, and auditing, and organize existing methods into six approa...
  </details>

- **2026-12-09** — Wenxuan Wang, Chenglei Wang, Hanjie Wang et al. — [LoViS: Low-Resolution Adversarial Views with Full-Resolution Semantics for Robust CLIP](http://arxiv.org/abs/2612.14953v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models such as CLIP recognize unseen categories zero-shot, yet small adversarial perturbations of the input image can break the image-text match and alter their predictions. Adversarial fine-tuning improves CLIP's robustness by training its image encoder on perturbed images, but often compromises clean accuracy and zero-shot generalization. We find that resolution plays two distinct roles in adversarial fine-tuning: low-resolution views benefit robustness learning, whereas full-r...
  </details>

- **2026-12-08** — Zijian Zhang, Zhen Zeng, Zhongshu Gu et al. — [CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs](http://arxiv.org/abs/2612.13899v1)
  <details><summary>📄 Abstract</summary>
  Coding agents can now program robots by iteratively developing code in simulation and delivering a standalone program that runs without the agent in the loop. However, this emerging programming paradigm introduces a new security risk: attacks against a temporary software-development agent can produce persistent, safety-critical defects in autonomous physical systems, even when the generated programs complete their assigned tasks. Such defects can arise from tampered information encountered durin...
  </details>

- **2026-12-08** — Zekun Li, Ziqi Zhou, Yuhang Zhou et al. — [One Perturbation Is All You Need: Universal Test-Time Defense for CLIP via Prototype-Guided Bidirectional Optimization](http://arxiv.org/abs/2612.13157v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) are vulnerable to adversarial attacks, highlighting the need for effective defense mechanisms. Recently, test-time defenses have gained attention for protecting deployed models without retraining. However, existing test-time defense methods primarily rely on sample-wise adaptive restoration, which introduces substantial inference overhead and limits practical deployment. In this work, we observe that although adversarial perturbations vary in the pixel space, they i...
  </details>

- **2026-12-08** — Junjian Zhang, Hao Tan, Ruonan Li et al. — [IGAS: Imagination-Guided Automated Attack Search for World Models](http://arxiv.org/abs/2612.12801v1)
  <details><summary>📄 Abstract</summary>
  World-model agents have achieved strong performance across a broad range of control tasks, yet their adversarial robustness remains underexplored. Compared with conventional policy models, their more complex architectures expose a broader attack surface, offering more candidate targets while making effective targets harder to identify. Moreover, attack configurations selected solely through evaluations in the actual environment can miss stronger alternatives, leaving room to improve attack stren...
  </details>

- **2026-12-08** — Tran Sinh Phuong Pham — [Adaptive SLM-Based Guardrails via Hybrid Loss LoRA Fine-tuning for Adversarial Robustness](http://arxiv.org/abs/2612.12682v1)
  <details><summary>📄 Abstract</summary>
  This work presents a lightweight adaptive guardrail framework that combines supervised contrastive learning with cross-entropy loss through a novel hybrid objective, enabling rapid adaptation to new threats while maintaining computational efficiency. The proposed approach leverages a small language model as a frozen feature extractor using an optimal intermediate layer, then applies Low-Rank Adaptation (LoRA) for parameter-efficient fine-tuning. The hybrid loss mechanism incorporates hardness-aw...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 16 papers

- **2026-12-09** — Yuhang Wang, Zhenxing Niu, Haichang Gao — [Authorization Is Not Enforcement: Provenance-Guided Value Control for Information Leakage in Multi-User LLM Agents](http://arxiv.org/abs/2612.15113v1)
  <details><summary>📄 Abstract</summary>
  Multi-user large language model (LLM) agents exhibit a Refusal-Leak Paradox: they may explicitly refuse unauthorized requests while still leaking protected information, particularly in long-horizon multi-turn interactions. We find that agents can correctly recognize authorization policies, while leakage persists even when the correct decisions are explicitly provided during generation. We further investigate this gap through counterfactual historical interventions, holding the current principal,...
  </details>

- **2026-12-09** — Jeet Bandhu Lahiri, Puneet Aggarwal, Suman Kushwaha et al. — [The Bonn EEG dataset was never designed for epilepsy diagnosis](http://arxiv.org/abs/2612.15061v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) systems are often reported to diagnose epilepsy from EEG with near-perfect accuracy, mostly on one public dataset from Bonn University. In this dataset, healthy volunteers were recorded from the scalp and people with epilepsy intracranially, five per group. We asked whether accuracy on this dataset predicts diagnostic performance in new patients. Ten open-source models (four feature-based classifiers and six deep neural networks, including a seizure-pattern network a...
  </details>

- **2026-12-09** — Qijia Chen, Tianjian Hao, Yuanbing Ouyang et al. — [What You Type Is What Leaks: Privacy in Federated Training of GUI Agents](http://arxiv.org/abs/2612.15112v1)
  <details><summary>📄 Abstract</summary>
  Federated learning is proposed for training GUI agents because users' screens and keystrokes stay on their devices; we ask what the shared model and the server can still read. Across a three-platform federated split with 9 to 99 clients, two vision-language backbones and the logs of 83 real users, we find that GUI agents memorise what users type, not what they see. A typed secret ranks first among 101 candidates in its owner's model in 54 of 54 cases, while the same secret copied from the task, ...
  </details>

- **2026-12-09** — Ankit Kumar Upadhyay, Fedor Zolotarev, Ekaterina Nepovinnykh et al. — [Data-Efficient Attribute Classification for Wildlife Re-Identification with Vision Foundation Models](http://arxiv.org/abs/2612.14262v1)
  <details><summary>📄 Abstract</summary>
  Photographic re-identification (re-ID) supports wildlife censuses by matching individuals across images, but upstream classifiers must first determine which detections are usable. Viewpoint (VP) classification groups detections by the visible side so that only same-side annotations are compared. Census-annotation (CA) classification retains annotations whose identifying region is visible, sharp, and unoccluded enough for reliable matching. Conventional pipelines train a separate convolutional ne...
  </details>

- **2026-12-09** — Junyi Chi — [Average Forgetting Hides Individual Leaks: Risk-Sensitive Constrained Unlearning for Language Models](http://arxiv.org/abs/2612.14254v1)
  <details><summary>📄 Abstract</summary>
  Machine unlearning for language models typically optimizes average forgetting losses, yet individual items may remain highly extractable. Across synthetic corporate secrets and the TOFU benchmark, we show that models unlearned by NPO, GradDiff, and recent distributionally robust methods can exhibit mean forget negative log-likelihood above that of a retrained reference while still disclosing individual items under stochastic decoding.   We propose Risk-Sensitive Unlearning (RSU), a reference-fre...
  </details>

- **2026-12-08** — Chandan Rajah — [Living, Governed Agent Memory in PostgreSQL (post-graph-rag) - Continuous-Time Decaying Signals, Concept Overlays, and Self-Auditing Ontologies](http://arxiv.org/abs/2612.14093v1)
  <details><summary>📄 Abstract</summary>
  Long-lived agent memory fails after indexing, not only during retrieval: sources go stale or get retracted, shared entities bridge conflicting eras, flat entity graphs lose thematic structure, and schemas drift unchecked. Destructive overwrites erase historical recall, while SQL DELETE breaks least-privilege audit databases.   post-graph-rag (v1.23-v1.27) adds three strictly additive lifecycle layers inside one PostgreSQL database. Continuous-time Signals store unbounded latent direct and propag...
  </details>

- **2026-12-08** — Cyril Shih-Huan Hsu, Chrysa Papagianni — [CoINA: Bridging Privacy and Performance in Multi-Domain Service Function Chain Partitioning with Communication-Native Attention](http://arxiv.org/abs/2612.14070v1)
  <details><summary>📄 Abstract</summary>
  Service function chain partitioning (SFCP) is a fundamental orchestration problem in multi-domain 6G networks. High-quality deployment strategies are easiest to find with full visibility into each domain's detailed information, including real-time resource utilization, topology, and local policies. However, domains are independently operated and, due to business confidentiality and administrative autonomy, do not disclose this information to external orchestrators. Orchestrators must therefore o...
  </details>

- **2026-12-08** — Yantian Shen, Yi Chen, Anyu Wang et al. — [Parameter Recovery of Parallel-Residual Transformers under Finite Precision: Attack on Pythia-14M](http://arxiv.org/abs/2612.13092v1)
  <details><summary>📄 Abstract</summary>
  Existing black-box parameter-extraction attacks on multilayer Transformers require 64-to-128-bit target arithmetic, and published multilayer residual-decoupling attacks evaluate only simplified, randomly initialized models. Lowering target inference to standard 32-bit (FP32) precision on a real pretrained language model introduces severe rounding noise, deep-stack ill-conditioning, and trained weight pathologies that break prior probing methods. Focusing on low-precision inference, real pretrain...
  </details>

- **2026-12-08** — Yiyi Wang, Xinming Xu, Zhao-Rui Peng et al. — [Shadows Bypassing the Perimeter: An Empirical Study of an Unauthorized LLM Agent Deployment and Privilege Abuse in AI4Science HPC](http://arxiv.org/abs/2612.13458v1)
  <details><summary>📄 Abstract</summary>
  While global industry and academia are racing to harness artificial intelligence to accelerate scientific discovery and productivity, AI Agents are quietly acquiring unprecedented operational privileges. When such immense power is granted to Agents by users lacking relevant expertise, the consequences can be dire: data leakage and HPC infrastructure paralysis. This paper investigates, based on real-world AI4Science failure data, the unintended behaviors of LLM Agents, intelligent entities charac...
  </details>

- **2026-12-08** — Md Zobaer Islam — [From Prompt Engineering to Context Engineering: A Practical Guide for Contemporary AI Tools](http://arxiv.org/abs/2612.12444v1)
  <details><summary>📄 Abstract</summary>
  Since the public release of ChatGPT in late 2022, prompt engineering has taught users how to phrase a request to a generative AI system. In 2025 and 2026 the leading AI assistants changed shape. They now keep memories, hold project files, connect to email and cloud drives through standard protocols, load reusable skills, browse the web, work inside computer folders, and in robotics, sense the physical world. The quality of an answer now depends less on the wording of one prompt and more on every...
  </details>

- **2026-12-08** — Ghassan AlRegib, Mohit Prabhushankar — [Robustness in Foundation Models](http://arxiv.org/abs/2612.12299v1)
  <details><summary>📄 Abstract</summary>
  Foundation models have transformed artificial intelligence by providing general-purpose representations that can be adapted to a wide range of tasks and modalities. As these models become increasingly integrated into real-world systems, robustness can no longer be viewed as a single property evaluated at deployment. Instead, robustness emerges throughout the entire lifecycle of a foundation model, from pretraining and adaptation to deployment, monitoring, and human interaction. This survey prese...
  </details>

- **2026-12-08** — Umair Mehmood Imam — [Heimdal: A PII Masking Model That Outperforms OpenAI's Privacy Filter and GLiNER2](http://arxiv.org/abs/2612.13614v1)
  <details><summary>📄 Abstract</summary>
  We present Bineric Heimdal, a model that masks personal data (PII) in text before it reaches any LLM, and puts the real values back in the answer, in 25 European languages. On REDACT, a third-party benchmark, in its 13 European languages, Heimdal leaves 7.9% of personal-data characters visible, against 12.9% for GLiNER2 and 16.0% for OpenAI privacy-filter, and it is the lowest of all six models we tested in every one of the 13 languages. On every benchmark we used, it leaks less than GLiNER2 and...
  </details>

- **2026-12-08** — Varun Kotte — [Sample Frequencies Are Not Probabilities: Label-Free Thresholds for Set-Valued Self-Consistency](http://arxiv.org/abs/2612.13423v1)
  <details><summary>📄 Abstract</summary>
  Drawing several samples and combining them is standard test-time practice. When outputs are sets (entity mentions, relation triples, labels, keyphrases), combining means keeping the candidates that appear in more than a fraction $θ$ of samples, and practice defaults to $θ= 1/2$. Across 246 model-dataset cells from 29 checkpoints of the main grid and five kinds of set-valued output, the F1-optimal threshold lies below one half in 192. The reason is that a sample frequency is not a probability of ...
  </details>

- **2026-12-08** — Heeju Jeong, Hyeongjin Ahn, Eunil Park — [Beyond Identifiability: A Multidimensional Dataset for Human-Perceived Privacy Sensitivity in Social Media Images](http://arxiv.org/abs/2612.12857v1)
  <details><summary>📄 Abstract</summary>
  As artificial intelligence-oriented systems are increasingly used for privacy risk assessment and content moderation, a key challenge is whether they capture human-perceived privacy sensitivity beyond the visible identifiers. Existing privacy-aware approaches often focus on identifiability (e.g., faces or personal identifiers) while overlooking how location and behavioral context shape privacy judgments. To address this gap, we construct KoPSI (Korean Privacy Sensitivity Images), a dataset of 4,...
  </details>

- **2026-12-07** — Zongmin Wang, Yun Peng, Lingxiao Jiang et al. — [Trustworthiness of Coding Agents: A Software Development Lifecycle-Oriented Survey](http://arxiv.org/abs/2612.11858v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM)-based coding agents undertake software-development tasks through interactions with repositories, tools, and execution environments. Their trustworthiness concerns both the resulting software and the development process that produces it. Existing surveys, however, give limited attention to how trustworthiness concerns, engineering mechanisms, and supporting evidence relate across software-development activities. To address this gap, we synthesize 344 primary studies acr...
  </details>

- **2026-12-07** — Zehuan Huang, Tian-Xing Xu, Chunli Peng et al. — [EdenLive: Real-Time Generative Rendering from Any Visual Reference](http://arxiv.org/abs/2612.11880v1)
  <details><summary>📄 Abstract</summary>
  We present EdenLive, a real-time generative video renderer for interactive applications in the Project Eden series. EdenLive continuously renders enhanced and stylized video from reference videos of different geometric granularities that range from proxy videos, namely simplified renderings produced by a coding agent or a game engine, to directly recorded videos, with a target first frame and a text prompt as input to guide the appearance. This design conveys the world state to the model through...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 11 papers

- **2026-12-09** — Zhuang Qiang Bok, Zhongtian Sun — [Monitorability Is Not Portability: Directed Evidence for Runtime Monitor Reuse](http://arxiv.org/abs/2612.14846v1)
  <details><summary>📄 Abstract</summary>
  AI safety monitors cannot be assumed to remain reliable when the underlying agent changes, even when upgrading to a more capable model. Across multiple language models and agent environments, we show that previously reliable monitors can perform no better than random guessing or even mistake safe behavior for harmful behavior and vice versa. Neither greater model capability nor similarity between environments reliably predicts successful monitor reuse.   In our experiments, directly evaluating m...
  </details>

- **2026-12-09** — Janek Bevendorff, Alexandra Kublikova, Henry Plutz et al. — [Leaving a Trait With TraitMark: Semantic Post-Hoc Text Watermarking](http://arxiv.org/abs/2612.14891v1)
  <details><summary>📄 Abstract</summary>
  Large language models have increased the need to mark AI-generated text to combat disinformation and other abuses. Watermarking generated text, however, solves only part of the problem, since not all language models are watermarked and watermarks are easy to remove. A better solution to the problem is to mark genuine human text instead. However, that requires embedding a watermark into existing text post hoc. Many suitable text watermarks were proposed before the advent of large language models....
  </details>

- **2026-12-09** — Manuela Bergau, Moritz Lange, Rafet Sifa — [Beyond Hallucinated References: A Benchmark of RAG and Agentic Approaches for Claim Verification](http://arxiv.org/abs/2612.14537v1)
  <details><summary>📄 Abstract</summary>
  As AI-assisted writing becomes common, checking whether cited sources truly support scientific claims is increasingly important. Existing tools can detect non-existent references, but they do not address claim-source mismatch when citations are real but misused. We benchmark citation-grounded claim verification with two settings: standard retrieval-augmented generation (RAG) and an agentic RAG variant with iterative tool-based retrieval. Across three datasets (FEVER, MMLongBench, and the scienti...
  </details>

- **2026-12-08** — Yang Zhang, Chengquan Guo, Qichang Liu et al. — [DecodingTrust-Lab: A Unified Red-Teaming Platform for Scientific LLM Agents](http://arxiv.org/abs/2612.14029v1)
  <details><summary>📄 Abstract</summary>
  As Large Language Model (LLM) agents become capable of carrying out complex scientific tasks with tools, they also raise the potential risk of misuse, such as falsifying research records or helping proliferate controlled substances. Existing evaluations of scientific agents are inadequate in either incomplete risk taxonomies, unrealistic environments, or weak adversaries. To bridge this gap, we introduce DecodingTrust-Lab (DT-Lab), a unified red-teaming platform and benchmark for evaluating the ...
  </details>

- **2026-12-08** — Yichen Sun, Qirui Liu, Yan Wang et al. — [SP-OPD: Safety-Preserving On-Policy Distillation via Gradient-Guided Token Masking](http://arxiv.org/abs/2612.12969v1)
  <details><summary>📄 Abstract</summary>
  On-policy distillation (OPD) has emerged as an effective paradigm for large language model fine-tuning, delivering substantial gains on Web-oriented tasks such as knowledge-intensive question answering and agentic Web interaction. However, we find that OPD can cause safety degradation: initially aligned models become substantially more compliant with harmful queries, even when trained on benign task data. Existing safety-preserving methods have primarily been developed for supervised fine-tuning...
  </details>

- **2026-12-08** — David Hartmann, Anna Ricarda Luther, LK Seiling et al. — [The Mismeasure of Toxicity: Most Published Scores Cannot Be Identified, Reproduced, or Validated](http://arxiv.org/abs/2612.13623v1)
  <details><summary>📄 Abstract</summary>
  Researchers increasingly use automated toxicity scores from Perspective API, moderation endpoints, guard models, open classifiers, and LLM judges to evaluate language models and measure harmful speech. Each score depends on a tool, its version, and its configuration, yet published studies mostly present scores as a property of the text. As Perspective shuts down at the end of 2026 and researchers move to other instruments, we ask under which conditions published results can still be validated. W...
  </details>

- **2026-12-08** — Giuseppe Desolda, Andrea Esposito, Francesco Greco et al. — [A dataset of phishing and legitimate emails with human classification judgments and psychometric profiles](http://arxiv.org/abs/2612.13187v1)
  <details><summary>📄 Abstract</summary>
  This Data Descriptor documents a dataset that links simulated email messages, individual psychometric characteristics relevant to phishing susceptibility (i.e., personality traits, emotional intelligence traits, susceptibility to persuasion dimensions), and their phishing-recognition responses. In particular, this corpus contains 36 English-language emails, evenly split between phishing and legitimate messages, covering six communication topics, and three intended difficulty levels. The 143-colu...
  </details>

- **2026-12-08** — Jacek Haneczok, Simone Vettorel, Katarzyna Baraniak et al. — [HAT-GPT-S: A Structurally-Aware Foundation Model for Hierarchical Transaction Sequences](http://arxiv.org/abs/2612.13142v1)
  <details><summary>📄 Abstract</summary>
  We introduce HAT-GPT-S, a foundation model for hierarchically structured sequences, demonstrated on payment transaction data: histories with inherent structure across multiple levels, yet typically modeled as flat sequences. HAT-GPT-S composes Transformers hierarchically along the levels of data organization: a causal encoder learns temporal patterns locally within transactions grouped by categorical attributes, and a bidirectional encoder aggregates them into higher-level, entity-wide represent...
  </details>

- **2026-12-08** — Maureese Williams — [A Seed Agent That Improves Its Own State: Guidance and Invention Across Seven Areas, with a Ten-Seed Replication and Preregistered Ablations](http://arxiv.org/abs/2612.12330v1)
  <details><summary>📄 Abstract</summary>
  This paper studies a narrow form of self-improvement: can one persistent agent improve the state on which a fixed learning procedure operates (its experience, the models that guide its search, and its primitives) and carry that state across settings with different structure? The agent solves rule-inference tasks by searching a catalog under a scan budget; learned search guidance addresses candidates outside the budget, and invention of primitives addresses rules it cannot express. A change is ke...
  </details>

- **2026-12-07** — Inyoung Cheong, Wenyue Hua, Julie Zhang et al. — [AI Agents Are Not Agents: A Research Agenda for Fiduciary Duties and Accountability in AI Delegation](http://arxiv.org/abs/2612.11930v1)
  <details><summary>📄 Abstract</summary>
  From lawyers to real estate brokers, delegation from principals to agents is ubiquitous in human society. Fiduciary principles have long governed entrusted discretion in human relationships, protecting those vulnerable to their agents' abuse. Earlier proposals in legal scholarship drew on these principles to constrain digital platform providers' exploitation of personal data. AI agents' discretion in carrying out delegated tasks invites a more direct comparison with human agents. Our thematic re...
  </details>

- **2026-12-07** — Akash Bonagiri, Saee Patil, Vincent Xayasak et al. — [BRIDGE: A Bias Register-Integrated Dataset for Generalized Evaluation of LLM Bias Detection](http://arxiv.org/abs/2612.12091v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) are increasingly being used to identify discriminatory or harmful language in institutional settings, where text is often formal, legalistic, and policy-oriented. However, existing bias evaluation frameworks for LLMs largely rely on informal, synthetic, crowd-sourced or social-media-style text, creating a structural mismatch between benchmark registers and deployment registers. Across formal and informal registers, we observe a systematic failure mode, which we call ...
  </details>


### 📂 red-teaming
*红队测试 / Red Teaming* — 2 papers

- **2026-12-09** — Kristina Bodeman, Mattias Gaalnander, Dalton Duvio et al. — [Graph-Coupled Cyber-Operations Planning: A Colored Petri-Net Planner over a Property-Graph Operational Memory](http://arxiv.org/abs/2612.15265v1)
  <details><summary>📄 Abstract</summary>
  Planning red-team operations requires choosing actions from incomplete and changing observations. We present SPELL, an agentic software system for supporting authorized cyber assessments, and study its planning and operational-memory subsystem. A Colored Petri Net plan-space graph declares capability requirements and possible outcomes; a schema-driven property graph records target knowledge. Typed capability tokens connect them. Deterministic routines check bindings, search category-level depend...
  </details>

- **2026-12-08** — Clara Maathuis, Kasper Cools, Danial Hawari — [Agentic AI Red Teaming Framework in the Military Domain](http://arxiv.org/abs/2612.13035v1)
  <details><summary>📄 Abstract</summary>
  As Artificial Intelligence (AI) becomes increasingly embedded in military decision-making and operational systems, developments that take a rigorous and mission-oriented approach to adversarial assessment are necessary. To this end, this research introduces an Agentic AI Red Teaming Framework for the military domain that is designed to capture the security and safety robustness together with the operational trustworthiness of AI systems. It does so by adopting a socio-technical and Systems of Sy...
  </details>


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 47 papers

- **2026-12-09** — Yongjun He, Boran Han, Annan Yu et al. — [MixLoop: Mixed-Depth Serving of Looped Language Models via Model-System Co-Design](http://arxiv.org/abs/2612.15467v1)
  <details><summary>📄 Abstract</summary>
  Recurrent computation in latent space has emerged as an efficient and promising paradigm for solving complex and logic-intensive tasks. Recent looped architectures realize this paradigm by recurrently applying the same stack of Transformer layers before generating each token, decoupling the amount of computation from the number of parameters. We observe that varying recurrence depth offers a range of accuracy-latency trade-offs, creating an opportunity to accommodate requests with diverse comput...
  </details>

- **2026-12-09** — Hongzhou Lin, Mikhail Belkin — [Proof or Hack? Hacks are Contagious, Intelligence is Less So](http://arxiv.org/abs/2612.15466v1)
  <details><summary>📄 Abstract</summary>
  AI systems are starting to solve scientific problems beyond human reach. However, the same capabilities that enable these breakthroughs also enable increasingly sophisticated hacks. Consider the recent candidate proof of the Riemann Hypothesis by Levent Alpöge and Claude: 17 million lines of Lean code that are far beyond the scale of human review. Is it a proof or a hack, and can we tell the difference? A highly intelligent system may discover ways of hijacking the verifier that we have never se...
  </details>

- **2026-12-09** — Aurora Rossi, Rohit Menon, Petra Mutzel et al. — [Geometry-Aware 3D Scene Graphs for Occlusion Reasoning in Agricultural Robotics](http://arxiv.org/abs/2612.15420v1)
  <details><summary>📄 Abstract</summary>
  Robots that harvest or monitor fruits must consider the visibility of the fruits and occlusions caused by leaves. Although this problem has inherent geometric symmetries, existing learned models do not explicitly exploit them. We analyze how respecting these symmetries affects not only prediction consistency but also the architectural complexity. We show that, with an appropriate geometric representation, a simple per-organ linear projection followed by leaf self-attention matches the leaf-ranki...
  </details>

- **2026-12-09** — Ahmed Shokry, Hsuan-Cheng Wu, Abhishek Shringi et al. — [Quantum Simulation of Wave Propagation in Heterogeneous Media: Logarithmic Gate Counts per Time-step on General Hardware Topology](http://arxiv.org/abs/2612.15363v1)
  <details><summary>📄 Abstract</summary>
  Solving partial differential equations is a leading scientific application envisioned for quantum computing. For problems modeled by wave equations, waves often propagate in heterogeneous media, where variations in wave speed prevents the quantum Fourier transform from diagonalizing the wave operator. A finite-difference discretization gives a sparse Hamiltonian in the position basis, but its expansion in Pauli strings is usually not sparse. We construct circuits for the variable-speed wave equa...
  </details>

- **2026-12-09** — Santiago Rubio, Antonio Almudévar, Dayana Ribas et al. — [Tracing Shortcut Cues from Corpus to Decision in Speech Deepfake Detection: Usable Information and Interventions](http://arxiv.org/abs/2612.15342v1)
  <details><summary>📄 Abstract</summary>
  Speech spoofing detectors are known to exploit the non-speech around an utterance as a shortcut. Yet a detector is trained not on the stored recordings but on what the recipe delivers: common training pipelines cut, repeat and augment the audio, whereas evaluation usually uses full recordings. This data delivery step sets a cue's statistical association with the class. To know whether a detector learns the synthesis trace or a protocol artefact, the cue must be followed along this pipeline. A un...
  </details>

- **2026-12-09** — Jinxiong Xu, Rui Xu, Shuyu Yin et al. — [DiZO: Sample-Heterogeneity-Aware Direction Reweighting for Zeroth-Order Fine-Tuning of Large Language Models](http://arxiv.org/abs/2612.15221v1)
  <details><summary>📄 Abstract</summary>
  Fine-tuning large language models (LLMs) with backpropa?gation incurs prohibitive memory cost, limiting its deploy?ment on resource-constrained edge devices. Zeroth-order (ZO) optimization has emerged as a memory-efficient alter?native, as it avoids storing activations and estimates gradi?ents only through forward computation. However, existing ZO methods typically treat all perturbation directions uni?formly, despite the fact that different directions can exhibit different optimization reliabil...
  </details>

- **2026-12-09** — Shengchang Li, Hao Dai, Peilan Xu — [Fairness in Cooperative Coevolution: Ownership, Order, and Share](http://arxiv.org/abs/2612.15159v1)
  <details><summary>📄 Abstract</summary>
  Many complex optimization problems decompose into coupled subproblems, and cooperative coevolution (CC) exploits this structure through decomposition and resource allocation. Contribution-based CC favors subproblems with high recent gains, although recent gain may underestimate delayed value that can disappear before it becomes observable. We use fairness in CC as an opportunity-protection principle with three dimensions: ownership, order, and share. On a constructed pseudo-Boolean family under ...
  </details>

- **2026-12-09** — Qi Xiang, Mingsheng Fu, Liwei Huang et al. — [A Structure-Aware Gradient Conflict Mitigation Framework for Parameter Sharing in Multi-Agent Reinforcement Learning](http://arxiv.org/abs/2612.15094v1)
  <details><summary>📄 Abstract</summary>
  Parameter sharing (PS) is widely used in multi-agent reinforcement learning (MARL). However, PS couples different agent-wise optimization processes by forcing heterogeneous gradients to update the same parameters, which can induce conflicting optimization interference and suboptimal learning. In this paper, we analyze gradient conflicts in MARL and reveal key structural patterns: conflicts are localized across layers and tensors, conflict-prone regions dynamically change during training, and ful...
  </details>

- **2026-12-09** — Zhaoxu Ding, Yuan Hua, Zhijie Jian et al. — [LoopDAS: Delta-Guided Activation Sparsity for Efficient Inference in Looped Language Models](http://arxiv.org/abs/2612.15005v1)
  <details><summary>📄 Abstract</summary>
  Looped language models increase their effective computational depth by repeatedly applying a shared Transformer block. Increasing recurrent depth requires multiple passes through the same linear projections for each token, which increases decoding latency. By selecting a subset of input channels for each projection, activation sparsity offers a promising way to improve inference efficiency in looped language models. However, existing training-free methods select channels independently at each st...
  </details>

- **2026-12-09** — Yucan Guo, Saiping Guan, Miao Su et al. — [CompassRAG: Navigating Multi-Turn GraphRAG with Dynamic Evidence Memory and Retrieval](http://arxiv.org/abs/2612.14996v1)
  <details><summary>📄 Abstract</summary>
  Graph Retrieval-Augmented Generation (GraphRAG) facilitates multi-hop reasoning by exploiting relational structures among entities and passages. Recent advances in agentic RAG highlight the benefits of iterative retrieval and reasoning, motivating the extension of GraphRAG to multi-turn settings. However, existing multi-turn GraphRAG methods face two limitations: evidence from earlier turns is often left implicit in the reasoning context, and graph retrieval adapts weakly to evolving evidence ne...
  </details>

- **2026-12-09** — Hang Zou, Hao Zhang, Anis Bara et al. — [RFGPT-S1: Toward System-One Radio-Frequency Language Models](http://arxiv.org/abs/2612.14949v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI)-native sixth-generation (6G) networks need broad and fast perception of the radio environment. Radio-frequency (RF) language models (RFLMs) cover many perception tasks with one model, but token-by-token generation keeps their latency an order of magnitude above radio-frame timescales and gives no probability per permitted answer. Many RF perception tasks have a finite answer space. We exploit this structure in RFGPT-S1, a system-one RFLM that replaces answer generati...
  </details>

- **2026-12-09** — Yue Wang, Yi Zhang, Chao Huang — [GDGC: Improving Multi-Scene Absolute Pose Regression via Gaussian-Guided Dynamic Graph Construction](http://arxiv.org/abs/2612.14939v1)
  <details><summary>📄 Abstract</summary>
  Effectively modeling spatial information is crucial for accurate absolute camera pose regression. Existing Transformer-based multi-scene absolute pose regression (MS-APR) methods directly flatten 2D CNN activation maps into a 1D token sequence, but do not explicitly exploit the 2D spatial structure preserved in these activation maps, limiting their ability to model pose-relevant spatial relationships. To this end, we propose a Gaussian-Guided Dynamic Graph Construction (GDGC) module that bridges...
  </details>

- **2026-12-09** — Chenxu Zhao, Zijun Wang, Yu Liu et al. — [SG-GRPO: Spatially Guided Group-Relative Policy Optimization for GUI Agents](http://arxiv.org/abs/2612.14921v1)
  <details><summary>📄 Abstract</summary>
  Group-based reinforcement learning is attractive for graphical user interface (GUI) agents because it optimizes verifiable action rewards without a separately learned critic. However, on difficult GUI states, conventional full-response sampling often produces groups with insufficient reward variation, yielding vanishing relative advantages despite substantial generation cost. We introduce SG-GRPO, or \textbf{S}patially \textbf{G}uided \textbf{G}roup-\textbf{R}elative \textbf{P}olicy \textbf{O}pt...
  </details>

- **2026-12-09** — Yifeng Luo, Dacheng Wen, Yingnan Cong et al. — [Exposing the Provenance-as-Falsity Shortcut in Fake News Video Detection via Claim-Preserving T2V Regeneration](http://arxiv.org/abs/2612.14816v1)
  <details><summary>📄 Abstract</summary>
  Reliable benchmarks are essential for developing and evaluating fake news video detection (FNVD) methods, especially as short-video platforms become major news channels and generative AI is increasingly used in both misinformation and legitimate journalism. However, existing FNVD benchmarks include AI-generated videos only as fake-news examples. Methods trained on these benchmarks may therefore learn a provenance-as-falsity shortcut, treating AI-generated content as evidence of misinformation. C...
  </details>

- **2026-12-09** — Qixuan Sun, Yue Que, Bowei He et al. — [Multi-Granular Tree Memory: Preserving Temporal Locality for Long-Term Conversational Agents](http://arxiv.org/abs/2612.14626v1)
  <details><summary>📄 Abstract</summary>
  Long-term memory is essential for agents operating across extended interactions. Recent systems increasingly implement this capability through elaborate architectures, including graphs, hierarchies, operating-system abstractions, and multi-agent controllers. However, many still construct memory by extracting atomic records from individual turns or overlapping windows and reconnecting them afterward. This atomize-then-reconnect workflow creates two problems. First, reliable extraction often requi...
  </details>

- **2026-12-09** — Kejin Li, Fangyuan Qi, Yue Shi et al. — [Finding a Reference in the Reference-Free: Revealing Image Quality through Diffusion Inversion Gaussianity](http://arxiv.org/abs/2612.14590v1)
  <details><summary>📄 Abstract</summary>
  Diffusion models learn to generate natural images by transforming Gaussian noise into samples from a complex image distribution. While previous studies mainly exploit this forward generation process, we ask whether the inverse trajectory can reveal information about the observed image itself. We discover that diffusion inversion provides a measurable signal of observation-prior compatibility: high-quality images that better agree with the learned image distribution tend to recover terminal laten...
  </details>

- **2026-12-09** — Maojun Zhang, Yulin Shao, Jianhao Huang et al. — [Scalable Semantic Division Multiple Access](http://arxiv.org/abs/2612.14501v1)
  <details><summary>📄 Abstract</summary>
  Efficient multiple access has long been a fundamental objective of wireless communication systems. Recently, deep joint source-channel coding (DeepJSCC) has emerged as a promising paradigm for semantic communication, yet extending it to scalable multiple-access scenarios remains challenging. In a multi-user system with a shared encoder, however, the interfering features follow a structured distribution similar to that of the desired feature, making inter-user interference more detrimental than G...
  </details>

- **2026-12-09** — Junyi Yao, Yang Liu, Parham Eftekhar et al. — [Near-Balanced Signed Graph Learning & Filtering for Depression Score Prediction](http://arxiv.org/abs/2612.14406v1)
  <details><summary>📄 Abstract</summary>
  Recent studies have shown that strongly anti-correlated signals often induce nearly balanced signed graphs containing only a small number of inconsistent negative cycles (frustrations). However, existing methods do not learn such statistics as near-balanced signed graphs nor exploit this graph structure for signal filtering. We formulate an optimization that jointly learns a near-balanced signed graph and filters signals by alternating between balanced and frustrated graph components. Specifical...
  </details>

- **2026-12-09** — Chungjae Choe, Jungho Lee, Seokjun Lee et al. — [SCALE: Correcting Scale Drift with Contamination-Agnostic Loop Closure in Geometric Foundation-Model SLAM](http://arxiv.org/abs/2612.14392v1)
  <details><summary>📄 Abstract</summary>
  We address scale drift, a principal trajectory error in simultaneous localization and mapping (SLAM) systems built on a geometric foundation model (GFM). Such systems reconstruct a video in a fixed number of frames (a chunk) and align consecutive chunks with a similarity (Sim(3)) transform. Loop closure could repair this drift, but existing systems reject any loop they cannot trust, which is most fragile in large repetitive environments where false loops proliferate. Yet we identify a scale-pose...
  </details>

- **2026-12-09** — Zhenhao Tian, Jingwei Feng, Jianwei Zhuge et al. — [When Firmware Analysis Gets Taint Wrong: LLM-Guided Taint Analysis of IoT Source Code](http://arxiv.org/abs/2612.14384v1)
  <details><summary>📄 Abstract</summary>
  IoT devices are widely deployed and expose network-facing services, making firmware vulnerabilities security-critical. Existing static taint analysis tools for IoT primarily operate on firmware binaries, where the semantic gap hinders the precise recovery of sources reachable from externally exposed services and accurate reasoning about source-to-sink flows, leading to both missed vulnerabilities and excessive false positives. We revisit IoT vulnerability discovery from a source-code perspective...
  </details>

- **2026-12-09** — Jie Wang, Honghua Huang, Xi Ge et al. — [GMM-RAG:A Cross-Modal Retrieval-Augmented Generation Framework via Graph Enhancement and Unified Multimodal Embedding](http://arxiv.org/abs/2612.14382v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-Augmented Generation (RAG) has emerged as a powerful paradigm for enhancing the factual accuracy and interpretability of Large Language Models (LLMs). However, existing RAG frameworks predominantly focus on unimodal (text-only) retrieval, failing to fully exploit the implicit and relational features of multimodal data. To address this limitation, we propose GM-RAG, a novel Cross-Modal Retrieval-Augmented Generation Framework with Knowledge Graph Enhancement and Unified Multimodal Embed...
  </details>

- **2026-12-09** — Tal Gurfinkel, Yusen Wu, Jie Pan et al. — [Quantum circulant operators: a novel tool for sound source localization](http://arxiv.org/abs/2612.14310v1)
  <details><summary>📄 Abstract</summary>
  We present a novel quantum algorithm for Sound Source Localization (SSL) built on the framework of Quantum Circulant Operators (QCOs). This approach integrates QCOs with Quantum Singular Value Transformation (QSVT)-based regression, forming a powerful computational primitive for detection and pattern-matching tasks. By exploiting the structure of circulant operators, our method provides a significant quantum advantage over classical algorithms for estimating the Time Difference of Arrival (TDOA)...
  </details>

- **2026-12-09** — Wenyan Chen, Yulin Zou, Francisco Romero et al. — [Pylon: Exploiting Video Codec Structure for Efficient Agentic Video Analytics](http://arxiv.org/abs/2612.14823v1)
  <details><summary>📄 Abstract</summary>
  Agentic video analytics systems answer queries over long videos via iterative evidence retrieval and vision-language model (VLM) inference. Serving concurrent queries over shared video corpora incurs substantial compute and GPU memory costs for visual encoding and LLM prefilling. Yet our characterization reveals that much of this work is redundant: even distinct queries frequently converge on overlapping video intervals across timescales from seconds to minutes. However, existing evidence organi...
  </details>

- **2026-12-09** — Sayantan Pal, Arpit Mittal, Hezhi Xie et al. — [ATLAS: Agentic Template-Centric Log Search for Interactive Root Cause Analysis](http://arxiv.org/abs/2612.14245v1)
  <details><summary>📄 Abstract</summary>
  System logs provide critical observability into modern software environments, yet extracting actionable insights is increasingly impeded by the rigidity of standard retrieval methods. Engineers are currently forced to rely on keyword-driven searches that lack semantic flexibility, making debugging workflows vulnerable to log evolution and ineffective when diagnosing unprecedented failure modes. We present ATLAS, an agentic, template-centric log search framework that treats log templates rather t...
  </details>

- **2026-12-08** — Pratyush Anand, Dhruv Devulapalli, Brendan Pankovich et al. — [Logical Compiler for Pauli-based Computation with QLDPC Codes](http://arxiv.org/abs/2612.14103v1)
  <details><summary>📄 Abstract</summary>
  A fault-tolerant quantum compiler translates a high-level quantum algorithm into a logical instruction set architecture (ISA) suited to the underlying error-correcting code and system architecture. For quantum low-density parity-check (QLDPC) codes, Pauli-based computation (PBC) is a natural logical ISA because multi-qubit Pauli product measurements (PPMs) can be executed natively via generalized code surgery. PBC decomposes a circuit into Clifford and non-Clifford operations, with the non-Cliff...
  </details>

- **2026-12-08** — Kushal Vyas, Daniel Kim, Tucker Netherton et al. — [FPGL: A Meta-Learned Implicit Neural Representation Framework for Medical Image Segmentation](http://arxiv.org/abs/2612.14041v1)
  <details><summary>📄 Abstract</summary>
  Image segmentation is a fundamental task in medical imaging, yet state-of-the-art deep learning models such as U-Nets are often heavily parameterized and resource-intensive. Implicit neural representations (INRs) offer a lightweight, continuous alternative, but are traditionally signal-specific and lack the semantic coherence needed for dataset-level predictive tasks. In this study, we introduce FPGL, a framework that adapts INRs for medical segmentation by meta-learning a shared initialization....
  </details>

- **2026-12-08** — Liav Eitan, Amit Berger, Lilach Saban et al. — [PatchlessBench: Can Coding Agents Spot High-Severity Fixes Inside the Patchless Window?](http://arxiv.org/abs/2612.13924v1)
  <details><summary>📄 Abstract</summary>
  When a vulnerability in open-source software is fixed, the fix is committed in public before anyone announces it. Until the advisory appears, the fix is visible to everyone and flagged to no one. This is the patchless window: attackers can read the commit and work out the vulnerability, while the scanners defenders rely on wait for the advisory and stay silent. For recent high-severity fixes the window is almost always open, and most of their commit titles give no hint that the change is a secur...
  </details>

- **2026-12-08** — Nevena Stojkovic, Audrey Cheng, Christos Kozyrakis — [Uvac: Resource-Curve-Driven Predictive Scheduler for Agentic AI Sandboxes](http://arxiv.org/abs/2612.13915v1)
  <details><summary>📄 Abstract</summary>
  AI agents execute multi-step tasks in sandboxes whose memory demands vary over execution. To reduce serving costs, cloud providers need to pack sandboxes densely onto shared machines. Existing schedulers either reserve memory for the worst case, wasting capacity, or pack sandboxes by their current usage, risking out-of-memory (OOM) kills. We show that sandbox memory peaks are short and that memory demand is partly predictable from prior task executions and upcoming tool commands. Based on these ...
  </details>

- **2026-12-08** — Laurentiu-Georgian Vasilescu, Ritvik Gupta, Pavlos Andreadis — [Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue](http://arxiv.org/abs/2612.13673v1)
  <details><summary>📄 Abstract</summary>
  AI systems increasingly act as social actors in people's decisions: they persuade, negotiate, and take actions on a person's behalf. Measuring how such a system bears on a decision is a precondition for studying whether it supports a person's agency or exploits them. Large language model (LLM) judges can score the behavior, but agreement with human raters, their standard validation, shows that the judge scores as a rater would, not that what it scores corresponds to the actual outcome. We ask wh...
  </details>

- **2026-12-08** — Zhijie Liu, Xinyou Huang, Linxi Jiang et al. — [ARGOT: Detecting Zero-Day Vulnerabilities via Natural-Language Intermediate Representation](http://arxiv.org/abs/2612.13651v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents are reshaping automated vulnerability discovery, as they can understand code semantics to audit like human experts. However, existing LLM-based approaches are less capable of flexibly applying their security knowledge and reasoning to target repositories, leaving many sophisticated vulnerabilities undetected. In this paper, we propose ARGOT, a new paradigm for agentic vulnerability discovery. Specifically, ARGOT introduces a natural-language intermediate represe...
  </details>

- **2026-12-08** — Gianluca De Stefano, Aleksei Stafeev, Prerak Mittal et al. — [Rethinking LLM-based Web Vulnerability Scanning with Bounded Agency](http://arxiv.org/abs/2612.13578v1)
  <details><summary>📄 Abstract</summary>
  A web vulnerability scanner cannot find flaws in functionality it never visits. In today's web applications, much of the security-critical behavior sits behind multi-step, state-dependent interactions that automated tools fail to navigate reliably, as traditional crawling strategies frequently break down on them. Large language models can reason about what a particular application does and how it is meant to be used, but turning that ability into a working scanner means tying such reasoning toge...
  </details>

- **2026-12-08** — Fan Xu, Jin-Yuan Wu, Wei Gao — [Structure-Aware Semi-Supervised Learning for Multiple Novel Classes](http://arxiv.org/abs/2612.13300v1)
  <details><summary>📄 Abstract</summary>
  How to deal with unseen novel classes has been an important problem in many real-world applications, and one feasible approach is to exploit some unlabeled data in semi-supervised learning. This work focuses on limited unlabeled data yet with a number of novel classes. We introduce the $\text{S}^2\text{MN}$, a Structure-aware Semi-supervised approach for Multiple Novel classes. Our basic idea is to exploit some structural information from two complementary perspectives: one based on graphs deriv...
  </details>

- **2026-12-08** — Sahiti Chebolu, Patrick Simianer, Joern Wuebker — [Evaluating Multilingual Sycophancy in Frontier Large Language Models](http://arxiv.org/abs/2612.13262v1)
  <details><summary>📄 Abstract</summary>
  Evaluations of frontier LLMs for sycophancy have largely been conducted in English, leaving users in other languages vulnerable to risks that remain unmeasured and unmitigated. We present SYCON-Bench-LILT and ELEPHANT-LILT, two multilingual sycophancy benchmarks that evaluate model sycophancy across a diverse set of languages in two settings: in response to implicit, false user assumptions (in 12 languages), and to real-life moral dilemmas (in 4 languages). We show that sycophancy across differe...
  </details>

- **2026-12-08** — Yuetong Wu, Yi Yang — [Look-Ahead Bias and Point-in-Time Modeling in LLM-Based Financial Forecasting: A Survey](http://arxiv.org/abs/2612.13003v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly used for financial forecasting and investment analysis, yet historical evaluations are vulnerable to look-ahead bias: information unavailable at the decision time may already be encoded in model parameters. Existing studies investigate this problem across diverse tasks and experimental designs, but their evidence and proposed remedies remain fragmented. To the best of our knowledge, this is the first survey dedicated to systematically organizing the ...
  </details>

- **2026-12-08** — Qingyong Chi, Hui Ma, Yingjie Ma et al. — [TDSL: Text-Guided Dual-Stream Learning with CLIP for Generalized Multimodal Face Anti-Spoofing](http://arxiv.org/abs/2612.12860v1)
  <details><summary>📄 Abstract</summary>
  Generalized multimodal face anti-spoofing (FAS), which integrate multiple visual modalities, aims to secure facial recognition systems against presentation attacks and ensure robust generalization across unseen deployment environments. Recent CLIP-based FAS methods have demonstrated notable effectiveness by leveraging the alignment between textual and visual representations. However, existing approaches predominantly focus on the class token while overlooking the patch tokens derived from Vision...
  </details>

- **2026-12-08** — Wenyang Zhang, Huijuan Zhu, Changyu Dong — [STAV: Validating Access-Control Vulnerabilities via Latent Policy Recovery and Witness-Guided State Exploration](http://arxiv.org/abs/2612.12784v1)
  <details><summary>📄 Abstract</summary>
  Smart contracts execute financial and administrative operations on blockchains, making authorization errors disastrous because they directly expose both digital assets and protocol control to attackers. Existing methods for detecting access-control vulnerabilities primarily rely on explicit authorization checks or predefined security properties. However, such methods fail in DeFi protocols, where the intended authorization policy is often latent across distributed contract behaviors. Moreover, a...
  </details>

- **2026-12-08** — Wenjie Peng, Quhui Ke, Yikai Li et al. — [SPAN: Salient Point-Guided Supervision for Zero-Shot Video Moment Retrieval](http://arxiv.org/abs/2612.12777v1)
  <details><summary>📄 Abstract</summary>
  Zero-Shot Video Moment Retrieval (ZSVMR) aims to localize query-relevant moments in raw videos without manual temporal annotations for training. Existing approaches typically exploit vision-language models (VLMs) to generate pseudo temporal boundaries for training or to perform dense frame-level similarity matching at inference. Both paradigms require fine-grained temporal signals from VLMs despite their limited ability to model inter-frame relations, yielding noisy supervision or inefficient ma...
  </details>

- **2026-12-08** — Ruixuan Sun, Fausto Giunchiglia, Rui Song — [Adaptive Contextual Calibration for Demonstration Shortcuts in In-Context Learning](http://arxiv.org/abs/2612.12704v1)
  <details><summary>📄 Abstract</summary>
  The emergence of In-Context Learning (ICL) has enabled Large Language Models (LLMs) to fully exploit their few-shot reasoning capabilities. However, ICL remains highly sensitive to contextual variations, resulting in biased and unstable predictions. To mitigate these issues, existing calibration methods stabilize the marginal label distribution of LLMs to enhance prediction reliability and confidence. Yet, these approaches commonly rely on fixed templates or static prior probabilities, limiting ...
  </details>

- **2026-12-08** — Abrar Zahin Raihan, Aurchi Chowdhury, Md Toki Tahmid et al. — [Nothing to Attend To: Redundancy, Not Synergy, in Multimodal Molecular Property Prediction](http://arxiv.org/abs/2612.12678v1)
  <details><summary>📄 Abstract</summary>
  Multimodal molecular property predictors typically assume that different views of a molecule carry complementary information, and that exploiting it requires a fusion mechanism that models interactions between modalities. We test both assumptions for frozen encoders combined by late fusion: a pretrained chemical language model and two graph autoencoders, evaluated on all eleven MoleculeNet benchmarks over twenty seeds, each with its own scaffold split, using paired significance tests. Adding the...
  </details>

- **2026-12-08** — Zequn Chen, Zhengyu Zou, Xiangyu Sun et al. — [Looped Foundation Transformer for Video Geometry](http://arxiv.org/abs/2612.12494v1)
  <details><summary>📄 Abstract</summary>
  3D reconstruction has benefited from recent advances in architecture and training scale, yielding substantial gains in both accuracy and generalization. We focus on video reconstruction because a large proportion of real-world visual data, particularly data from dynamic scenes, takes the form of continuous video. We propose LoFT, a transformer with a two-loop architecture. The first loop aggregates visual features over progressively wider temporal windows, alternating these local steps with atte...
  </details>

- **2026-12-08** — Ruitao Feng, Haifeng Shen, Zhenchang Xing et al. — [A Fix Is a Specification: Synthesizing Vulnerability Detection Rules with Provable Alert Bounds](http://arxiv.org/abs/2612.12464v1)
  <details><summary>📄 Abstract</summary>
  A security fix specifies its flaw: the code before it is vulnerable, and the code after it is not. The flaw often survives in sibling functions, older releases and vendored copies. Clone detectors miss copies that look different. Language-model checkers alert without limit. We turn each fix into an acceptance test for static-analysis rules. A rule must fire on the vulnerable function, stay silent on the fixed one and rarely alert elsewhere. VulFix2Rule synthesizes rules that pass this test. Its ...
  </details>

- **2026-12-08** — Xinying Yi, Jingjing Jiang, Chao Ma — [Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models](http://arxiv.org/abs/2612.12304v1)
  <details><summary>📄 Abstract</summary>
  Test-time compute scaling offers a promising path for improving foundation models beyond training-time data and parameters. For Vision-Language-Action (VLA) models, however, applying this paradigm through online reinforcement learning remains challenging due to two coupled limitations. Candidate chunks are often biased toward the pretrained policy's high-likelihood regions, while sparse outcome-level feedback lacks process grounding, making reward signals weakly discriminative and exploration in...
  </details>

- **2026-12-07** — Lilianne Brush, Joshua Knox, Snehal Antani et al. — [Selection Biases in LLM Attack Agents: Vulnerabilities as Deception Surfaces](http://arxiv.org/abs/2612.12039v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly used in offensive security workflows, where they may need to decide which vulnerability to investigate or exploit first. Prior work has largely studied whether LLM-based systems can exploit vulnerabilities, but less is known about what drives this initial choice or whether defenders can influence it. We study vulnerability selection across seven LLMs with controlled experiments that prompt each model to choose one of four real CVEs. We vary the infor...
  </details>

- **2026-12-07** — Yuxuan Mao, Irene Estévez, Adrián Moya et al. — [Emergent Fourier Signatures Enable Structure-Adaptive Inversion of Cascaded Nondepolarizing Polarization Systems](http://arxiv.org/abs/2612.11994v1)
  <details><summary>📄 Abstract</summary>
  Accurate identification and physical characterization of hierarchical polarization structures are essential for recovering the architecture of multilayer polarization systems from polarimetric measurements. Conventional decompositions describe the net polarimetric response but generally cannot uniquely identify constituent layers from a single Mueller matrix. Here, we introduce a deep-learning-based, structure-adaptive inversion framework that exploits emergent Fourier signatures of angle-resolv...
  </details>

- **2026-12-07** — Huanming Shen, Mengyao Xu, Jiahao Wang et al. — [FlashMEM: Bridging Agent Memory and Efficient LLM Inference](http://arxiv.org/abs/2612.11982v1)
  <details><summary>📄 Abstract</summary>
  LLM agents increasingly face long-horizon tasks requiring sustained reasoning over extended interaction histories. What agents need to remember depends on what they will be asked, yet memory must be constructed well in advance. To accommodate diverse future queries, existing systems tend to preserve increasingly rich memories, driving up both construction and inference costs. However, preserving access to historical information does not require retaining all of it in constructed memory. Building...
  </details>

- **2026-12-07** — Stephane Hatgis-Kessell, Serena Booth, W. Bradley Knox et al. — [Debugging Tools for Reward Misalignment](http://arxiv.org/abs/2612.11961v1)
  <details><summary>📄 Abstract</summary>
  Training a reinforcement learning (RL) agent with a misspecified reward function can induce undesirable behavior, and writing a reward function that fully captures a designer's true objectives is difficult. In a survey of 38 RL practitioners, we find that reward design remains largely manual: respondents used no LM tool for 63% of the tasks they described, most often because they preferred to retain control, yet for only 10% of tasks did they believe no meaningfully better reward function existe...
  </details>

- **2026-12-07** — Yoonsik Park, Doohyuk Jang, Hyun Ryu et al. — [ClickWise: From Target Presence to Actionability in GUI Grounding](http://arxiv.org/abs/2612.11116v2)
  <details><summary>📄 Abstract</summary>
  GUI agents complete tasks by grounding each instruction to a click. Each click sets up the screen for the next step, so one wrong click can derail the whole task. An agent must therefore know not only where to click but also when not to click. However, existing grounding benchmarks focus on target localization and test refusal only when the target is missing, not when it is visible but blocked by a dialog or disabled. We introduce ClickWise, a benchmark of 3,473 instruction-screenshot pairs from...
  </details>


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 59 papers

- **2026-12-09** — Yash Sukhdeve, Ajan Ahmed, Masudul H. Imtiaz — [How Trustworthy Are Partial Spoof Detectors? A Cross-Domain Operational Audit for Speaker Recognition](http://arxiv.org/abs/2612.15384v1)
  <details><summary>📄 Abstract</summary>
  Partial spoof detection is harder than full-utterance detection because only a small part of the signal is manipulated. At the same time, the rest stays bonafide, so a detector needs to decide both whether an utterance is manipulated and where it happens. Existing systems do well on PartialSpoof, but newer datasets use more realistic attacks (LLM-guided word replacement, modern multilingual TTS, neural speech editing), so it is unclear whether cues learned from older attacks still transfer or wh...
  </details>

- **2026-12-09** — Amir Mukeri, Ramesh Dhanalakota, Himanshu Gupta et al. — [Anomalous API Request Detection using LLM-Assisted Factorized Naive Bayes](http://arxiv.org/abs/2612.15320v1)
  <details><summary>📄 Abstract</summary>
  Detecting malicious API requests is difficult because legitimate changes, such as newly deployed endpoints, can be as rare as previously unseen attacks. A detector based on rarity alone therefore produces excessive false positives or misses novel threats. We present an unsupervised detection framework for general API request logs that combines Factorized Naive Bayes with lexical n-gram analysis and LLM-assisted triage. The framework normalizes each URI into a stable pattern signature and represe...
  </details>

- **2026-12-09** — Cong Chi Nguyen, Tuan-Cuong Vuong, Mai Xuan Trang et al. — [LLM-Powered Intrusion Detection Systems for Unmanned Aerial Vehicles](http://arxiv.org/abs/2612.15196v1)
  <details><summary>📄 Abstract</summary>
  In recent years, many machine learning and deep learning based intrusion detection systems (IDS) for Unmanned Aerial Vehicle (UAV) networks have been proposed. However, most of these models require large labeled datasets to achieve high performance and struggle to adapt to unseen threats. To address these challenges, our research introduces a novel approach by an instruction-tuned large language model (LLM) for UAV intrusion detection. To the best of our knowledge, this represents the first appl...
  </details>

- **2026-12-09** — Orkhan Javadli, Anni Zimina, Javad Javadov — [Safety Gates for Vision Language Agents That Act on Screenshots](http://arxiv.org/abs/2612.14401v1)
  <details><summary>📄 Abstract</summary>
  Vision language agents that control computers from screenshots often click the wrong element. Existing guardrails check clicks before execution, yet report benchmark accuracy without bounding executed error rates and call a slow vision language model on every step. We study a two-stage visual gate that executes a click or holds it for user confirmation. A fast image-text encoder inspects local crops to resolve clear cases directly, deferring only borderline clicks to a single-pass visual verifie...
  </details>

- **2026-12-09** — Thao Nguyen, Viet Nguyen, Krishna Kumar Singh et al. — [Learning to Write Contextualized Visual Memories for Personal AI Agents](http://arxiv.org/abs/2612.15489v1)
  <details><summary>📄 Abstract</summary>
  Standard image captioning describes images in isolation, overlooking the personal context and connections across images that make them meaningful. We introduce pix2mem-agent, a memory-writing agent that learns to transform isolated image captions into contextualized visual memories. Our agent autonomously explores users' long-term photo histories, connects related observations across images and time, and enriches captions with personalized information. We train the agent using reinforcement lear...
  </details>

- **2026-12-09** — Bingxi Liu, Hao Chen, Xuanyi Li et al. — [A Benchmark for Zero-Shot Temporal Action Detection with Multimodal Large Language Models](http://arxiv.org/abs/2612.15254v1)
  <details><summary>📄 Abstract</summary>
  Annotating untrimmed video for embodied learning demands both accurate temporal localization and faithful semantic description of fine-grained interactions. Although general-purpose multimodal large language models (MLLMs) can readily summarize video content, their ability to produce precise, event-level annotations directly remains underexplored. We benchmark six general-purpose MLLMs across six datasets spanning conventional action detection, egocentric interactions, and robotic manipulation u...
  </details>

- **2026-12-09** — Xikai Liu, Chunyang Li, Yingxin Li et al. — [Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement](http://arxiv.org/abs/2612.15230v1)
  <details><summary>📄 Abstract</summary>
  A search agent's open-web capabilities depend not only on model weights but also on its harness, motivating test-time Harness Recursive Self-Improvement (Harness RSI). However, applying existing methods to open-web search presents challenges in verification, attribution, and editing: silent retrieval failures and noisy judge scores undermine verification, coupled layers without a causal ordering complicate failure attribution, and long, noisy execution trajectories make edit effects difficult to...
  </details>

- **2026-12-09** — Maximilian Jakob Heer, Andrei Girjoaba, Yongjun He et al. — [GENIE: Letting Coding Agents Out of the Bottle for Hardware Design](http://arxiv.org/abs/2612.15051v1)
  <details><summary>📄 Abstract</summary>
  FPGAs are used in datacenters, scale-up machines, as Smart-NICs and accelerators, and to prototype hardware designs. Yet, in spite of their widespread use, programming them requires deep hardware expertise and remains a difficult task. While LLM-based coding agents are increasingly automating the development of system software, hardware presents a far larger design space governed by strict multi-objective constraints requiring throughput, timing closure, resource fit, and host compatibility simu...
  </details>

- **2026-12-09** — Heming Lu, Chao Zhang, Hang Zou et al. — [CoPE: Correcting Propagated and Coupled Compression Errors for Post-Training LLM Pruning](http://arxiv.org/abs/2612.14972v1)
  <details><summary>📄 Abstract</summary>
  Post-training pruning reduces the inference cost of large language models without retraining. Most existing methods prune each linear layer in isolation,overlooking errors propagated from previously pruned layers and errors introduced when projections involved in the same attention operation are pruned independently.We present CoPE, which formulates post-training pruning as a sequence of dependent sparse projections. Each projection is defined by a corrected target and two curvature matrices con...
  </details>

- **2026-12-09** — Lingtao Tang, Tiancheng Fei, Gaoqiang Ji et al. — [Ferry: Coordinated Expert Movement in Lossless Batched MoE Offloading](http://arxiv.org/abs/2612.14885v1)
  <details><summary>📄 Abstract</summary>
  Batching amortizes weight transfers when offloading dense LLMs, yet it can backfire for mixture-of-experts (MoE) models. Because requests in a batch can activate different experts, a larger batch may require more experts than the GPU cache can hold and more PCIe transfers than computation can hide. Addressing these bottlenecks in isolation falls short: better caching leaves fewer reliable prefetch candidates, while shorter transfers allow more prefetches to fit within the compute-transfer overla...
  </details>

- **2026-12-09** — Lingyan Bao, Seong-Lyun Kim, Riku Jäntti et al. — [Multi-Timescale RAN Intelligent Control: Coordinating Network Slicing and Radio Unit Advanced Sleep Modes for Green O-RAN](http://arxiv.org/abs/2612.14800v1)
  <details><summary>📄 Abstract</summary>
  Next-generation open radio access network (O-RAN) systems must improve energy efficiency while satisfying the heterogeneous quality-of-service (QoS) requirements of coexisting network slices. In this paper, we formulate a constrained optimization problem that jointly captures slice-aware radio resource scheduling, advanced sleep mode (ASM) decisions, and heterogeneous latency-sensitive traffic, aiming to maximize network-wide energy savings subject to slice-level requirement satisfaction ratio (...
  </details>

- **2026-12-09** — FeiYu Wu, Xu Zheng, YiMing Dai et al. — [A2SI: Designing Agent-to-Software Interfaces](http://arxiv.org/abs/2612.14773v1)
  <details><summary>📄 Abstract</summary>
  Tool protocols standardize invocation syntax, yet safe execution requires application semantics absent from ordinary replies, including whether a timed-out write is in flight, breaches a risk tier, or misses unsaved desktop edits and selections. Only the application defines authoritative commit evidence, canonical resource identity, and live-session semantics, while a shared runtime preserves intent identity and enforces admission across turns. We present A2SI, deployed across six applications w...
  </details>

- **2026-12-09** — Longfei Liu, Yuting Li, Zhe Feng et al. — [H2-DETR: Hierarchical Hybrid Vision Transformer for Real-Time Object Detection](http://arxiv.org/abs/2612.14489v1)
  <details><summary>📄 Abstract</summary>
  Distillation from large pretrained vision transformers (ViTs) has made compact ViT backbones competitive for real-time object detection. Yet among the real-time DETRs we compare, ViT-based models tend to lag behind their CNN-based counterparts on small objects at comparable overall accuracy. This gap motivates us to rethink the feature hierarchy of compact ViTs, given the importance of multi-scale representations, particularly high-resolution features, for small-object detection. We introduce H2...
  </details>

- **2026-12-09** — Yanbo Zhou, Jinyoung Moon, Anisa Su et al. — [Life in the Fast Lane: Scaling Agent Sandboxes with Cross-Node Fan-Out](http://arxiv.org/abs/2612.14394v1)
  <details><summary>📄 Abstract</summary>
  AI agents increasingly use tree-structured or parallel search to explore multiple trajectories. To support these search strategies, modern agent-cloud platforms provide sandbox fork as a service, allowing agents to reuse execution states without replaying the entire action history. However, scaling beyond one node requires sharing captured sandbox states via distributed file systems (DFSs) and thus introduces substantial overhead when workloads outgrow a single node's capacity. In this paper, we...
  </details>

- **2026-12-09** — Zhe Luo, Di Wu, Xuezheng Liu et al. — [What and How: A Content-Style Dual-View Framework for Machine-Revised Text Detection](http://arxiv.org/abs/2612.14875v1)
  <details><summary>📄 Abstract</summary>
  The widespread adoption of large language models (LLM) has led to a proliferation of machine-revised text-such as polished, expanded, or rewritten text-across diverse domains, posing serious threats to information integrity and credibility. In response, a variety of detection methods have been developed to differentiate between human-written text (HWT) and machine-revised text (MRT). However, most existing methods predominantly rely on likelihood- or distribution-based statistical features to ca...
  </details>

- **2026-12-09** — Juan Esteban Vargas, Adam Piaseczny, Seohyun Lee et al. — [PRESAGE: Early Pathogen Detection via Interpretable Neural Sequence Modeling on Multi-Modal Agricultural IoT Data](http://arxiv.org/abs/2612.15360v1)
  <details><summary>📄 Abstract</summary>
  Crop-disease early warning requires predicting infection before symptoms are definitive from asynchronous, heterogeneous agricultural Internet of Things (IoT) observations. Existing approaches often analyze sensing modalities separately, limiting their ability to capture persistent field conditions and uncertain infection timing. We present PRESAGE, a multimodal agricultural IoT framework that predicts the timing of future infection events and connects its warnings to interpretable crop health e...
  </details>

- **2026-12-09** — Haolang Zhao, Yunbo Long, Alexandra Brintrup — [Shared roots, national divides: Mapping the commercial data supply network for large language models](http://arxiv.org/abs/2612.15301v1)
  <details><summary>📄 Abstract</summary>
  The structure of data supply chains for large language model (LLM) developers has not been analysed, limiting our understanding of critical dependencies in LLM supply chains. We reconstructed the commercial supply network from multiple public sources to assess risks from shared dependence and trace cross-border sourcing patterns. In our framework, research agents actively traced supply ties from both developers and suppliers, guided by an initial ontology of entities and relationships derived fr...
  </details>

- **2026-12-09** — Zuan Gu, Boyang Li, Tianhan Gao — [PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](http://arxiv.org/abs/2612.14645v1)
  <details><summary>📄 Abstract</summary>
  Mining structured urban assets (windows, doors, roof surfaces, facades) from a handful of aerial photographs is a foundational data-mining task for automated digital-twin construction, yet existing pipelines either solve geometry without semantics (sparse-view reconstruction systems) or require per-scene semantic optimisation on dense captures (open-vocabulary Gaussian-splatting systems). We introduce PIGS, a zero-shot semantic mining pipeline that handles both constraints simultaneously by comb...
  </details>

- **2026-12-09** — Jyotishka Das, Francesca Bugiotti, Paul-Henry Courn{è}de — [FLEKHS: Flexible Knowledge Harvesting with Human-in-the-Loop for Clinical Applications](http://arxiv.org/abs/2612.14567v1)
  <details><summary>📄 Abstract</summary>
  We present FLEKHS, which harvests a knowledge base for clinical trial applications inside a MongoDB database without a large language model. Sensitive data never leave the server, and humans keep oversight, as clinical settings require. From collections that are flat, partly nested or fully nested, FLEKHS infers containment and associative relationships through heuristics and semantic similarity, and stores them as a pseudo-graph with an inference state that records every proposal and every huma...
  </details>

- **2026-12-09** — Aichun Huang, Xiang Li, Kaiwen Shen et al. — [The Agent Runs in Ring 3: An Operating System Kernel for LLM Agents (AaOS)](http://arxiv.org/abs/2612.14107v1)
  <details><summary>📄 Abstract</summary>
  LLM agents write files, run shells, and send requests with their user's authority, yet follow instructions that attackers can plant in web pages, tool descriptions, and files. Today's defenses live inside the agent, policing its text or individual tools, so the agent can influence them, a shell bypasses them, and nothing recalls an effect once it leaves the machine. Operating systems solved this problem for untrusted programs with a reference monitor outside the program; agents need one too. We ...
  </details>

- **2026-12-09** — Devichand Budagam, Chaitanya Manem, Pratik Prabhanjan Brahma et al. — [From Coupling to Adaptation: Proxy Guided Test-Time Decoding for Masked Diffusion Language Models](http://arxiv.org/abs/2612.14222v1)
  <details><summary>📄 Abstract</summary>
  Masked Diffusion Language Models (MDLMs) generate text by unmasking several tokens per step, so their output quality depends on the unmasking scheduler, which decides which positions to reveal at each step. Schedulers are usually evaluated in isolation, hiding how they interact with models, tasks, and step budgets. Across 6 schedulers, 3 MDLMs, 4 tasks, and 3 budgets, we find that scheduler rankings are unstable: a scheduler that is best in one configuration can be near-worst in another. To expl...
  </details>

- **2026-12-09** — Francois Costa, Mark Chen, Merritt Vassallo et al. — [Revolta: A Multi-ISA Framework for Verifying Machine Learning Kernels](http://arxiv.org/abs/2612.14258v1)
  <details><summary>📄 Abstract</summary>
  AI agents have become very effective at generating and optimizing machine learning kernels, enabling the development of highly-specialized kernels at scale across a wide variety of accelerators. Automated kernel verification is the bottleneck of that process, both for quick validation within the agent loop and to enable the safe deployment of optimized kernels. Yet, existing verification tools provide limited support for asynchronous execution, target a single accelerator, and do not support com...
  </details>

- **2026-12-09** — Amanda Arruda Melo Silva, Camile Stefany Pereira da Silva, Willams de Lima et al. — [Toward Trustworthy Risk Detection: Evaluating Prompting Strategies for Compact Vision-Language Models](http://arxiv.org/abs/2612.14206v1)
  <details><summary>📄 Abstract</summary>
  Compact open-weight vision-language models (VLMs) enable surveillance-video risk detection to be studied without task-specific training or proprietary cloud inference. We evaluate Qwen3-VL-8B, Gemma-3-4B, and InternVL3.5-8B as zero-shot video-level classifiers under four prompting strategies that progressively request a binary decision, observable evidence, safeguards against unsupported attribution, and verbalized uncertainty. All conditions receive the same 16 ordered frames from each of 550 U...
  </details>

- **2026-12-08** — Rahul Chandelkar — [Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution](http://arxiv.org/abs/2612.12500v2)
  <details><summary>📄 Abstract</summary>
  LLM decompiler refiners rewrite noisy static-decompiler pseudocode into cleaner C, yet models trained with supervised cross-entropy or sparse unit tests often fail agreement on verifier-tested behaviour, hallucinate symbols, and silently erase memory-safety vulnerabilities (Crash Absence). We introduce Rosetta, a 3.4B-active rank-32 LoRA family on Inkling-2-Mini (Rosetta, zero-thinking Rosetta-Fast, and an optional blind repair loop Rosetta-Repair on the same weights) trained over free Ghidra 12...
  </details>

- **2026-12-08** — Yi Gong, Weijia Kong, Jiameng Zhang et al. — [Don't Lose It, Reuse It: Your ViT Is Secretly a Zero-Shot Visual Anomaly Detector](http://arxiv.org/abs/2612.12513v2)
  <details><summary>📄 Abstract</summary>
  Zero-shot anomaly detection (ZSAD) offers a promising path towards detecting anomalies without target-domain training data. Existing approaches rely heavily on pretrained vision-language models with rich text-aligned priors and necessitate a text encoder for semantic-level normal-abnormal discrimination, incurring heavy computational overhead and fragile cross-modal transfer in the target domain. In this paper, we introduce GLP-AD, a novel framework that operates purely in visual feature space t...
  </details>

- **2026-12-08** — Hassan N. Noura, Ola Salman — [When does federated intrusion detection help? Personalisation and robust aggregation under cross-testbed heterogeneity](http://arxiv.org/abs/2612.13972v1)
  <details><summary>📄 Abstract</summary>
  Internet-of-Things (IoT) operators rarely share network traffic, so an intrusion detector must either transfer from other sites or be learned jointly without pooling records. This paper treats three public IoT testbeds, CICIoT2023 (consumer), CICIoMT2024 (medical) and CIC IIoT 2025 (industrial), rebuilt at packet level in IoT-PRISM, as federated clients of a multilayer perceptron, scored on the test side of a time-block split over three draws. A model trained on one testbed fails on the others (...
  </details>

- **2026-12-08** — Minha Lee, Jonghoon Lee, Byungwoo Jeon et al. — [Agentic Progress Estimation for Robotic Tasks](http://arxiv.org/abs/2612.13848v1)
  <details><summary>📄 Abstract</summary>
  Robot foundation models have achieved remarkable progress in robotic manipulation, yet they often do not verify whether their actions produce the intended effects. Agentic harnesses address this by monitoring execution with an external progress estimator and intervening upon failure. However, existing estimators infer progress from the overall appearance of the scene, which makes them unreliable when an action fails, and reduce it to a single scalar that cannot help the harness diagnose when, wh...
  </details>

- **2026-12-08** — Thomas Lai, Narges Armanfard — [CompActAD: Composition-Activated Nearest-Neighbor Matching for Language-Free Few-Shot Visual Anomaly Detection](http://arxiv.org/abs/2612.14091v1)
  <details><summary>📄 Abstract</summary>
  Visual anomaly detection (AD) is critical in various industrial inspection and medical imaging applications. In few-shot AD (FSAD), the anomaly prediction of a query must be inferred from only a few normal reference images. Most existing methods either perform patch-level nearest-neighbor matching between the query and the references, or leverage an additional language prior via vision-language models or multimodal large language models (MLLMs). Although language-based models often require promp...
  </details>

- **2026-12-08** — Aritrik Ghosh, Vijay Kumar Singh, Mukulika Maity et al. — [WiMLoGeR: Spatially Resolved Multi-Person Gesture Recognition with Distributed Radar](http://arxiv.org/abs/2612.14047v1)
  <details><summary>📄 Abstract</summary>
  Jointly recognizing the gestures of multiple people and where each occurs enables a range of applications in shared spaces, including location-specific device control, behavior monitoring, and anomaly detection. Achieving this with wireless signals raises three intertwined challenges: which regions can be told apart depends on the collective geometry of the transceivers, the reflections of people gesturing at the same time overlap and the same gesture looks different from each sensing viewpoint,...
  </details>

- **2026-12-08** — Hao Sui, Xiaojun Jia, Jiale Zhang et al. — [One Bad Apple Spoils the Bunch: Tracing and Repairing Stealthily Poisoned Memory in LLM Agents](http://arxiv.org/abs/2612.13381v1)
  <details><summary>📄 Abstract</summary>
  Long-term memory has become a core component of large language model (LLM) agents, allowing them to carry knowledge across sessions and act on it in later tasks. However, attackers can poison this memory through ordinary inputs such as emails or web pages, tampering with stored knowledge and persistently steering the agent's later answers and actions. While defenses against such attacks have emerged, interception-based methods cannot remove stored poison, leaving it active whenever it evades a c...
  </details>

- **2026-12-08** — Rahul Chandelkar — [Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution](http://arxiv.org/abs/2612.12500v1)
  <details><summary>📄 Abstract</summary>
  LLM decompiler refiners rewrite noisy static-decompiler pseudocode into cleaner C, yet models trained with supervised cross-entropy or sparse unit tests often fail agreement on verifier-tested behaviour, hallucinate symbols, and silently erase memory-safety vulnerabilities (Crash Absence). We introduce Rosetta, a 3.4B-active rank-32 LoRA family on Inkling-2-Mini (Rosetta, zero-thinking Rosetta-Fast, and an optional blind repair loop Rosetta-Repair on the same weights) trained over free Ghidra 12...
  </details>

- **2026-12-08** — Trusna Meher, Soyeon Kim, Mariat James Elizebeth et al. — [A Taxonomy of Remote Support Functions for Passenger Road Vehicle Fleets](http://arxiv.org/abs/2612.13616v1)
  <details><summary>📄 Abstract</summary>
  Remote humans in passenger-vehicle fleets perform safety-relevant functions that standards and regulations name and bound inconsistently. This paper derives a taxonomy of remote support functions by asking three questions of each documented situation in which a remote human is engaged: what the remote agent does, upon whom or what the behaviour acts, and by what means it reaches them. The questions are applied to an inventory of 38 such situations, of which 37 fall within the declared scope (hum...
  </details>

- **2026-12-08** — Mona Moghadampanah, Adib Rezaei Shahmirzadi, Farhana Amin et al. — [dLLMSlice: Elastic SM Partitioning and Layer-Preemptible Refresh for Diffusion LLM Serving](http://arxiv.org/abs/2612.13541v1)
  <details><summary>📄 Abstract</summary>
  Diffusion large language models (dLLMs) generate text through iterative token refinement. With block-wise key-value (KV) caching, inference alternates between expensive full-context Refresh operations and lightweight Reuse steps. Existing serving systems share a GPU temporally between these phases, causing Reuse to stall behind long Refreshes. Spatial isolation mitigates blocking, but non-preemptible Refresh execution limits idle resource reclamation and delays higher-priority Refreshes. We pres...
  </details>

- **2026-12-08** — Arian Yavari, Christian Gagné, Jiayi Hong — [Execution-Verified Multiagent Pipelines for Natural Language Visualization Code Generation](http://arxiv.org/abs/2612.13330v1)
  <details><summary>📄 Abstract</summary>
  Natural language visualization (NL2Vis) systems increasingly answer a request by generating chart code, yet generated code does not always run, and code that runs can still draw the wrong chart. We present a multiagent NL2Vis framework that treats execution as a delivery contract: we return code only after it runs and produces a chart. The framework routes each request, infers its intent, grounds it in the data, plans and styles the chart, and generates code with an orchestrator and workers. Eac...
  </details>

- **2026-12-08** — Hanrui Wang — [When Does Evaluation-Policy Self-Rewriting Pay Off? Scheduling Dominance, Structural-Prior Erosion, and Guarded Code Adaptation](http://arxiv.org/abs/2612.13251v1)
  <details><summary>📄 Abstract</summary>
  Self-improving agents increasingly rewrite not only candidate solutions, but also the evaluation policies allocating scarce testing budgets across heterogeneous regimes. Whether evaluation-policy self-rewriting pays back its meta-overhead remains unclear. We map a theoretical and empirical phase diagram across two domains---2D diffusion-inversion PDEs (7,056 solves) and real 20,640-row tabular ML under distribution shift (68,308 fits across four blind studies)---two model families (gpt-6.2-sol, ...
  </details>

- **2026-12-08** — Robin-Nico Kampa, Fabian Deuser, Konrad Habel et al. — [BiggerGeoSound: Scaling and Rethinking Bioacoustic Cross-View Geo-Localization](http://arxiv.org/abs/2612.13078v1)
  <details><summary>📄 Abstract</summary>
  Sound carries rich geographic information - acoustic patterns correlate with environments, making audio a natural cue for geo-localization. While this task may never be solved at high precision, deep learning approaches enable soundscape mapping for urban planning, noise monitoring, and biodiversity assessment. To advance sound-driven cross-view geo-localization and soundscape mapping, especially for biodiversity assessment, we introduce the BiggerGeoSound dataset, new continent-aware metrics, a...
  </details>

- **2026-12-08** — Elías Masquil, Roger Marí, Luca Savant Aira et al. — [VGGT-$Δ$: 3D Change Detection Made Easy](http://arxiv.org/abs/2612.12912v1)
  <details><summary>📄 Abstract</summary>
  We introduce the VGGT-$Δ$ model, a simple yet effective method for detecting changes between two unposed RGB images. VGGT-$Δ$ achieves state-of-the-art performance across change-detection benchmarks and localizes the detected changes in both 2D and 3D. We leverage the geometry and visual representations from a frozen foundation model, and train lightweight feature adapters to transform single-image and joint pair features into a change-detection representation. We further improve this representa...
  </details>

- **2026-12-08** — Yoel Shin, Byung-In Kim, Sangwoo Mo — [Instruct2Alert: Decoupling Visual Verification from Temporal Alert Control in Video Safety Monitoring](http://arxiv.org/abs/2612.12805v1)
  <details><summary>📄 Abstract</summary>
  Video safety monitoring requirements are often expressed as natural-language scenario queries that cannot be verified from individual frames. Such queries entangle target entities, spatial relations, frame-observable conditions, and duration constraints. Frame-level vision-language model (VLM) responses, by contrast, provide only local and unstable evidence. We find that resolving the visual side of this entanglement worsens the temporal side. A planned frame-verifiable prompt improves coverage,...
  </details>

- **2026-12-08** — Harshit Kumar, Saptarshi Bej — [NeuroLens: An Evidence-Grounded, Self-Updating Retrieval-Augmented Generation Workbench for Parkinson's Disease Literature](http://arxiv.org/abs/2612.12791v1)
  <details><summary>📄 Abstract</summary>
  The Parkinson's disease (PD) literature is growing faster than any single researcher can read: PubMed indexes more than 150,000 PD publications since 2000, and close to 11,000 appeared in 2025 alone. General-purpose large language models (LLMs) can summarise this literature fluently, but they often produce claims that cannot be traced to a source. We present NeuroLens, an open web workbench that couples a domain-specific retrieval-augmented generation (RAG) pipeline with literature analytics and...
  </details>

- **2026-12-08** — Guangyu Cao, Zhiyuan Huang, Xian Gao et al. — [Can LLM Interviewers Hear What Is Not Said: A Benchmark and Human Interview Corpus for Deep Listening](http://arxiv.org/abs/2612.12757v1)
  <details><summary>📄 Abstract</summary>
  In interview scenarios, sensitive or guarded information is rarely elicited by a single question. Instead, it requires tracking the respondent's perspective, following implications, noticing contradictions, and deciding when to probe, wait, or redirect. Existing evaluations of LLMs as interviewers primarily measure the quality of individual questions, topic coverage, or task completion, without isolating whether an interaction surfaces deeper, implicit, or guarded information. To address this li...
  </details>

- **2026-12-08** — Kunjie Qian, Hui Ma, Xiaodong Zhang et al. — [RADI: Reasoning Anchor Guided Implicit Chain-of-Thought Distillation for Conversational Stance Detection](http://arxiv.org/abs/2612.12649v1)
  <details><summary>📄 Abstract</summary>
  Conversational stance detection (CSD) remains challenging as targets are often referenced indirectly, while stances are implicitly conveyed through contextual and pragmatic cues across multiple conversational turns. Although the Chain-of-Thought (CoT) prompt enables large language models (LLMs) to perform multi-step reasoning, unconstrained reasoning may fail to follow the structured decision process required by CSD. Moreover, explicit rationale generation incurs substantial inference overhead. ...
  </details>

- **2026-12-08** — Haowen Gao, Shasha Guo, Liang Pang et al. — [AnyTool-Agent: API-Guided Tool Use for Data-Scarce Ecosystems via Execution-Grounded Policy Optimization](http://arxiv.org/abs/2612.12533v1)
  <details><summary>📄 Abstract</summary>
  Adapting tool-using agents to new API ecosystems presents two challenges. First, the scarcity of demonstrations involving unfamiliar APIs limits the initial policy's ability to generate successful trajectories. Under binary outcome rewards, GRPO assigns zero advantages when all rollouts in a group fail. Second, vanilla GRPO assigns a uniform trajectory-level advantage across generated tokens, overlooking differences among necessary, redundant, and erroneous API calls. We introduce AnyTool-Agent,...
  </details>

- **2026-12-08** — Yi Gong, Weijia Kong, Jiameng Zhang et al. — [Don't Lose It, Reuse It: Your ViT Is Secretly a Zero-Shot Visual Anomaly Detector](http://arxiv.org/abs/2612.12513v1)
  <details><summary>📄 Abstract</summary>
  Zero-shot anomaly detection (ZSAD) offers a promising path towards detecting anomalies without target-domain training data. Existing approaches rely heavily on pretrained vision-language models with rich text-aligned priors and necessitate a text encoder for semantic-level normal-abnormal discrimination, incurring heavy computational overhead and fragile cross-modal transfer in the target domain. In this paper, we introduce GLP-AD, a novel framework that operates purely in visual feature space t...
  </details>

- **2026-12-08** — Pengfeng Song, Yanan Gao — [GuardMem: A Risk-Aware Gated Long-Term Memory System for IoT Edge Agents](http://arxiv.org/abs/2612.12439v1)
  <details><summary>📄 Abstract</summary>
  Constrained by memory, Internet of Things (IoT) edge hubs and smart home gateways typically host a single 2B-4B small language model (SLM) process for both interactive queries and background memory maintenance. This setting faces three bottlenecks: compact models drop details and conflate permanent rules with temporary exceptions during free-form rewriting; cold utterances waste scarce idle compute while unguarded misclassifications corrupt downstream answers; and lightweight inference engines c...
  </details>

- **2026-12-08** — Guanran Luo, Wentao Qiu, Zhongquan Jian et al. — [Uncertainty Quantification is a Means, Not an End: Evaluating and Enhancing Intervention Utility in Large Language Models](http://arxiv.org/abs/2612.12373v1)
  <details><summary>📄 Abstract</summary>
  Current research on uncertainty quantification (UQ) for large language models (LLMs) suffers from a pervasive evaluation fallacy: equating error-detection accuracy directly with practical utility in downstream systems. In fact, UQ is merely a trigger for subsequent action, not an end in itself; the ultimate goal of deploying UQ is to achieve substantive improvements in final outputs after intervention. Existing studies remain largely confined to static metrics such as error detection, evaluating...
  </details>

- **2026-12-08** — Siddharth Sachdeva, Sidharth Tadeparti, Hugo Ingelsson et al. — [Agroforestree: A Multimodal Dataset for Individual Tree Detection and Species Identification](http://arxiv.org/abs/2612.12318v1)
  <details><summary>📄 Abstract</summary>
  Accurate tree species maps are needed for measuring and advancing carbon, biodiversity, and food-security outcomes in agroforestry, but labeled species data do not exist at scale. Data are particularly sparse in tropical countries, such as India, which have the greatest potential for agroforestry expansion. We develop a framework to scale groundtruth data to build tree species maps using a cross-view geo-localization pipeline called NUTMGS. This pipeline identifies trees in high-resolution satel...
  </details>

- **2026-12-08** — Sike Xiang, Yuqicheng Zhu, Bohang Sun et al. — [Not All Errors Are Final: Hallucination Mitigation as Trajectory Search in Diffusion Language Models](http://arxiv.org/abs/2612.13589v1)
  <details><summary>📄 Abstract</summary>
  Diffusion large language models (dLLMs) generate answers through iterative denoising, where an incorrect answer along one trajectory does not necessarily preclude a correct answer along another. A phrase-level reachability analysis on Dream shows that the reference answer remains latently reachable for 15.04\% of default errors on SimpleQA at a candidate depth of 20. However, we observe a temporal asymmetry: factual errors are easier to detect late in denoising, when corrective interventions hav...
  </details>

- **2026-12-08** — Zohaib Ehtesham, Tatiana Kalganova, Nikolaos Boulgouris — [Explainable Hallucination Detection for Critical Token Identification Based on Log-probs](http://arxiv.org/abs/2612.12952v1)
  <details><summary>📄 Abstract</summary>
  Hallucination scores for Large Language Model (LLM) outputs indicate whether a response is likely hallucinated, but do not explain why, i.e., a scalar score provides no insight into which tokens in the response drove that judgement. Prior work for hallucination detection used generation-time log-probabilities and evaluated feature importance only in aggregate, across an entire dataset. In our work, we show that hallucination assessment for an individual LLM response can be explained at the level...
  </details>

- **2026-12-08** — Tianze Yu, Xiaowei Mao, Shengnan Guo et al. — [Find, Fix, Reason: A Motion-Guided Agentic Framework with Reflective Verification for Traffic Accident Detection and Understanding in Low-Quality Videos](http://arxiv.org/abs/2612.12849v1)
  <details><summary>📄 Abstract</summary>
  Traffic accident detection and understanding in low-quality surveillance videos face two challenges: subtle events involving distant vehicles are easily overlooked, and errors in vehicle segmentation and tracking can mislead vision-language models (VLMs). We present a motion-guided agentic framework that finds potentially involved vehicles, reconstructs their motion evidence, and determines what happened, when, and where. Graph-based tracking first links vehicle observations across frames, while...
  </details>

- **2026-12-08** — Ruiyang Zhang, Tinghua Zhang, Wu Yuan — [Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study](http://arxiv.org/abs/2612.12567v1)
  <details><summary>📄 Abstract</summary>
  Asynchronous execution lets a vision-language-action (VLA) policy compute its next action chunk while the robot keeps moving, removing the waits of blocking execution. Whether this lowers compute energy on a real robot, with failed attempts counted, is an open question. We compare blocking with fixed-grid asynchronous execution of a fine-tuned $π_{0.5}$ policy on a Jetson Thor driving an SO101 arm in a pick-and-place task at a 50 ms action period, measuring compute-platform input energy over who...
  </details>

- **2026-12-08** — Jun-Woo Heo, Chang-Sik Woo, Gyeong-Moon Park — [Training-Free Open World Object Detection](http://arxiv.org/abs/2612.12499v1)
  <details><summary>📄 Abstract</summary>
  Open World Object Detection (OWOD) requires a detector to recognize known categories, detect unknown objects, and incrementally learn new classes. Recent work such as OW-OVD adapts a pre-trained Vision-Language Object Detector (VLOD) to OWOD through fine-tuning. However, this approach demands costly backpropagation and often degrades the detector's own zero-shot performance on known categories, calling into question whether training is necessary. In this paper, we propose CAVE (Clustering in Att...
  </details>

- **2026-12-08** — Ximiao Zhang, Min Xu, Zheng Zhang et al. — [Anomaly-Distilled Lightweight Transformers for Visual Anomaly Detection](http://arxiv.org/abs/2612.12232v1)
  <details><summary>📄 Abstract</summary>
  Existing visual anomaly detection methods rely heavily on the strong representational capabilities of pretrained vision models. However, the high-dimensional feature representations of these models incur substantial computational overhead, hindering their practical deployment in real-world scenarios with stringent cost-efficiency constraints. In this work, we focus on compact feature representation learning for visual anomaly detection. Specifically, we propose an anomaly representation learning...
  </details>

- **2026-12-07** — Lingzhi Wang — [PIDSBench: Towards Solid Ground for Evaluating Provenance-based Intrusion Detection](http://arxiv.org/abs/2612.12181v1)
  <details><summary>📄 Abstract</summary>
  Provenance-based intrusion detection has become an active research area in response to Advanced Persistent Threats (APTs). However, current evaluation practices and datasets can lead to misleading assessments of detection performance. We systematically investigate these problems and develop a new evaluation methodology and benchmark to address them. On the evaluation side, ground-truth annotation has been opaque, inconsistent, and coarse-grained, and conventional detection metrics fail to captur...
  </details>

- **2026-12-07** — Fei Wang, Nizar Kadri — [A Write-Path Reconciliation Leak in Shared Agent Memory](http://arxiv.org/abs/2612.12108v1)
  <details><summary>📄 Abstract</summary>
  Modern agent frameworks let the model maintain its own memory: on each write, an extractor LLM reconciles the new message against retrieved memories. We show that this write path is an access-control boundary that read-side isolation does not cover. We configure Mem0 2.2.1 as one shared pool with per-user read gating (our construction: we omit Mem0's native per-user id, as its documented shared-namespace mode does). A co-tenant who only writes and reads its own records can then recover other use...
  </details>

- **2026-12-07** — Iman Reihanian, Yunfei Hou, Guoyuan Wu — [From Chatbots to Traffic Controllers: The Evolution of Large Language Models in Transportation Systems Management and Operations](http://arxiv.org/abs/2612.12036v1)
  <details><summary>📄 Abstract</summary>
  Large language models are entering transportation along a trajectory from human-facing interfaces toward operational decision support - a shift that changes the safety, latency, and governance requirements at each step. This narrative review deliberately re-centers the LLM-in-transportation conversation from the autonomous-vehicle research agenda onto the infrastructure-operator perspective: traffic-management workflows, signal operations, incident management, and freeway operations where public...
  </details>

- **2026-12-07** — Federico Melis, Thomas Bertolani, Leonardo Zini et al. — [Remember, but Drop the Clocks: Training-Free Denoising Residuals for Multimodal Diffusion Language Models](http://arxiv.org/abs/2612.11920v1)
  <details><summary>📄 Abstract</summary>
  Diffusion language models are emerging as a compelling alternative to autoregressive models, and their multimodal variants now address visual understanding and image generation. At inference time, however, each denoising step works in isolation, discarding the continuous representations it has just computed. Existing remedies either learn a channel across steps on text-only models, or intervene within the current step without reusing past computation. In this work, we propose Denoising Residuals...
  </details>

- **2026-12-07** — Geunbin Yu, Inho Choi — [Constitutional Multi-Order Recursive Self-Improvement: Anytime-Valid Statistical Gating and Sandboxed Meta-Optimization](http://arxiv.org/abs/2612.11856v1)
  <details><summary>📄 Abstract</summary>
  Self-improving agent architectures modify their own prompts, search policies, or source code to raise task performance across iterations. Without an immutable statistical and structural boundary, multi-generation self-modification degrades through sequential multiple-testing inflation, proxy reward hacking under fixed-length output truncation, and silent capability regression. We present PESCO-RSI, a constitutional multi-order recursive self-improvement architecture separating an immutable SHA-2...
  </details>

- **2026-12-07** — Yucen Peng, Xibo Ke, Guanpeng Long et al. — [ManipRelaD: A Contact-Force-Informed Benchmark for Manipulation Relationship Detection in Cluttered Tabletop Scenes](http://arxiv.org/abs/2612.10335v2)
  <details><summary>📄 Abstract</summary>
  Safe object retrieval from dense tabletop clutter requires robots to reason not only about feasible grasps, but also about how removing one object may affect the stability of surrounding objects. Existing manipulation datasets mainly focus on object detection or grasp pose estimation, while providing limited supervision for physics-grounded manipulation relationships in cluttered scenes. Thus, we introduce ManipRelaD, a contact-force-informed benchmark comprising a dataset, a baseline method, an...
  </details>

- **2026-12-07** — Chun Hin Cheung, Guanqiao Feng, Shravanth Srinivas et al. — [Adverse Selection and Fill Timing in Limit Orders: A Dynamic Competing-Risks Framework](http://arxiv.org/abs/2612.12087v1)
  <details><summary>📄 Abstract</summary>
  Passive limit order execution exposes traders to adverse selection: informed counterparties fill orders just before unfavorable price moves. Prior work models fill timing or toxicity separately, and dominant Transformer-based approaches incur $O(L^{2})$ re-evaluation cost prohibitive for live order management. We present a dynamic competing-risks survival framework that jointly models when an order fills and whether the fill will be adversely selected, re-evaluating both as the limit order book ...
  </details>


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 42 papers

- **2026-12-09** — Pang-Chi Lo, Kashu Yamazaki, Yash Jangir et al. — [RobotArena$\infty$ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring](http://arxiv.org/abs/2612.15479v1)
  <details><summary>📄 Abstract</summary>
  Evaluating robot policies at scale remains a fundamental bottleneck: real-world testing is costly and difficult to reproduce, while simulation benchmarks require substantial environment engineering and manually designed task evaluators. We introduce RobotArena$\infty$ 360, a framework for scalable, simulation-native evaluation of robot policies. Given a single image of a real manipulation environment, RobotArena$\infty$ 360 constructs a fully 3D interactive digital twin by combining generative G...
  </details>

- **2026-12-09** — Yuanhao Ban, Hengguang Zhou, Jiaqi Feng et al. — [OmniSyntax: Code as a Unified Multimodal Representation for Agents](http://arxiv.org/abs/2612.15424v1)
  <details><summary>📄 Abstract</summary>
  Multimodal models typically require a dedicated encoder and alignment training for each new modality. We introduce OmniSyntax, a training-free framework that represents images, video, audio, 3D scans, and robot scenes as executable programs. A coding agent, the reconstructor, writes and revises each program to reconstruct its input, and we verify the reconstruction by running the program without access to the source. A reasoning agent, the solver, can then read programs from multiple modalities ...
  </details>

- **2026-12-09** — Ruoxi Liu, Philipp Koehn — [MAPP: Cross-Lingual Transfer through Representation Alignment with Performance-Gap Probing](http://arxiv.org/abs/2612.15402v1)
  <details><summary>📄 Abstract</summary>
  Cross-lingual representation alignment aims to improve large language model (LLM) performance in low-resource languages by encoding semantically equivalent inputs similarly across languages. This approach is motivated by the observed correlation between performance gaps relative to English and differences in middle-layer representations. Common alignment objectives, such as distance-based and contrastive losses, reward complete match between the representations of parallel sentences without expl...
  </details>

- **2026-12-09** — Alexandre Symeonidis-Herzig, Ozge Mercanoglu Sincan, Richard Bowden — [What's in a Sign Token? Designing Motion Tokens for Multilingual Sign Language Generation](http://arxiv.org/abs/2612.15280v1)
  <details><summary>📄 Abstract</summary>
  Token-based Sign Language Generation (SLG) translates text into discrete codes of 3D sign motion with a language model, so the tokens bound what it can sign. Detailed tokens keep the handshapes and facial expressions that carry meaning but are hard to predict from text, whereas coarse tokens are easy to predict but lose this detail. We argue that a good sign token is not the one that reconstructs motion best, but one a language model can predict from text. We present LaCRoS, whose tokens split i...
  </details>

- **2026-12-09** — Feng Qiao, Wei Liu, Mingdian Liu et al. — [GeoAuto: Output-Level Geometry Supervision for Driving VLAs](http://arxiv.org/abs/2612.15210v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models bring the world knowledge of vision-language models (VLMs) to end-to-end autonomous driving, but they are pre-trained on 2D image-text alignment and encode little metric 3D structure. Existing methods provide geometry to the VLM either at the input level, as LiDAR or estimated depth, or at the feature level, as the features of a frozen 3D foundation model. However, they share two drawbacks: the VLM receives geometry instead of learning it, and the external geo...
  </details>

- **2026-12-09** — Andrey Moskalenko, Nazarii Karpov, Roman Tarasov et al. — [FairACT: Evaluating Demographic Fairness in Vision-Language-Action Models](http://arxiv.org/abs/2612.14847v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models are commonly built on pretrained vision-language models (VLMs). However, the impact of robotics-specific adaptation on demographic fairness remains poorly understood. As robots move toward general-purpose operation in the real world, their alignment must be assessed not only through what they say, but also through what they do. Evaluating a VLM backbone through textual responses alone is insufficient to characterize the behavior of a VLA model, whose robotics-...
  </details>

- **2026-12-09** — Xin Shu, Jianwei Yu, Xingchen Song et al. — [Qwen-Audio-3.1-Captioner Technical Report](http://arxiv.org/abs/2612.14740v1)
  <details><summary>📄 Abstract</summary>
  We present Qwen-Audio-3.1-Captioner, an audio-language model that produces dense, structured captions for long-form real-world audio. Given an input audio, the model generates a single JSON description organized into five keys: speaker-attributed speech segments with language, intonation, and other paralinguistic attributes, including non-verbal vocalizations; sound-event segments with tags and acoustic descriptions; background segments that track concurrent ambience and music layers; speaker pr...
  </details>

- **2026-12-09** — Ying Yuan, Wenze Zhang, Chunmian Lin et al. — [See Together, Understand Better, Drive Smarter: A Vision-Language Reasoning and Planning Benchmark for Cooperative Autonomous Driving](http://arxiv.org/abs/2612.14725v1)
  <details><summary>📄 Abstract</summary>
  Multimodal Large Language Models (MLLMs) have opened a new frontier for individual-vehicle intelligence, yet their potential in vehicle-infrastructure cooperation remains conspicuously untapped. At the core of this gap lies the absence of a rigorous benchmark tailored for the coupled demand of cross-view understanding and trajectory generation. To this end, we introduce CoVL-Bench, the first vision-language reasoning and planning benchmark for cooperative driving. Specifically, a human-in-the-lo...
  </details>

- **2026-12-09** — Nick Stracke, Kolja Bauer, Björn Ommer — [Latent Motion Alignment for Video Diffusion](http://arxiv.org/abs/2612.14631v1)
  <details><summary>📄 Abstract</summary>
  Video diffusion models often fail in precisely the dimension that distinguishes videos from images: motion. Standard reconstruction and flow-matching objectives in pixel or VAE-latent space are dominated by appearance, so visually similar clips can be treated as close even when their underlying dynamics differ. We propose Latent Motion Alignment, a training-time objective that compares predicted and ground-truth videos in a learned motion space. This space is learned by training a compact encode...
  </details>

- **2026-12-09** — Hengjie Zhu, Bo Wang, Dayan Wu et al. — [VistaSpec: Preventing Speculative Decoding Degradation in Long-Horizon Multimodal Agents](http://arxiv.org/abs/2612.14598v1)
  <details><summary>📄 Abstract</summary>
  Recent works accelerate vision-language generation via speculative decoding with lightweight feature-level drafters. However, we find that directly applying existing drafters to long-horizon multimodal agents suffers from steady speedup erosion as interaction turns accumulate. We further analyze the causes of this degradation through controlled experiments, tracing it to unpruned drafter caches with rotary position gaps and past-image shifts in target hidden features. Based on these findings, we...
  </details>

- **2026-12-09** — Zechuan Zhang, Anmin Liu, Xinyu Zheng et al. — [Code-Native Visual Intelligence](http://arxiv.org/abs/2612.14575v1)
  <details><summary>📄 Abstract</summary>
  Visual outputs in AI typically come from trained neural decoders or scripts that call external vision tools. We introduce Code-Native Visual Intelligence (CVI), a third paradigm in which a multimodal LLM solves vision tasks directly by writing standalone programs that compute over pixels and draw on a fixed canvas, without external vision models. Studying vision through executable code reveals that visual knowledge and visual capability are distinct: perception, reasoning, and programming operat...
  </details>

- **2026-12-09** — Kexin Liu, Makayla Chang, Yundi Zhang et al. — [Gaze-Aware VLMs for Object Grounding in Human-Robot Interaction](http://arxiv.org/abs/2612.14553v1)
  <details><summary>📄 Abstract</summary>
  In embodied human-robot interaction, people often refer to objects with underspecified language and behavioral cues such as gaze, for example saying "clean that" while looking at a vase. Vision-language models (VLMs) can read such behavior from images but cannot directly use the precise gaze direction a robot's sensors record. We study how to feed gaze directly into a VLM's input for object grounding, in three stages. Because the source interaction data contain no images, we first reconstruct th...
  </details>

- **2026-12-09** — Farshad Noravesh, Gholamreza Haffari, Mohammad Sajjad Ghaemi et al. — [LoopChem: Addressing Representation Alignment and Derivation-State Decay across Loops in Molecular String Generation](http://arxiv.org/abs/2612.14519v1)
  <details><summary>📄 Abstract</summary>
  Weight-tied recursive (looped) transformers offer strong parameter efficiency for sequential modeling by reusing a single shared block across recurrent passes, yet applying them to molecular string generation (SMILES) often causes representation alignment drift and derivation-state decay across deep loops. We introduce \textbf{LoopChem}, a parameter-efficient looped transformer for de novo molecular generation evaluated on \textbf{QM9}, \textbf{ZINC250k}, \textbf{ChEMBL}, and \textbf{COCONUT}. L...
  </details>

- **2026-12-09** — Seunghun Baek, Minjae Lee, Won Hwa Kim — [RayWrist: Geometry-Guided Wrist-Token Completion for Frozen Vision-Language-Action Models](http://arxiv.org/abs/2612.14342v1)
  <details><summary>📄 Abstract</summary>
  Pretrained vision-language-action models (VLAs) heavily rely on wrist views that may be unavailable at deployment. We introduce RayWrist, a learned adapter that completes missing wrist features while keeping the pretrained visual encoder and policy frozen. Robot-camera geometry selects a tool-centered crop to expose local interaction cues and organizes its features in a tool-frame grid. A learned readout aggregates spatial evidence along wrist-camera rays to complete the policy's native wrist to...
  </details>

- **2026-12-09** — Md Mubtasim Ahasan, Akm Moshiur Rahman Mazumder, Sami Rashid et al. — [Emotion Activation Steering Across Languages: Shared Geometry, Coherence, Transfer and Side Effects](http://arxiv.org/abs/2612.14333v1)
  <details><summary>📄 Abstract</summary>
  Large language models represent emotions as linear directions that identify emotions in text and steer generation. Steering activations along these directions controls the emotional tone of model responses, but has been tested mainly in English. Emotion representations are shared across languages, yet whether this shared structure enables cross-lingual steering remains untested, particularly for low-resource languages. We investigate this question across five open-weight models, extracting vecto...
  </details>

- **2026-12-09** — Sk Ahammad Fahad, Akshita Abrol, Yu Haotong et al. — [IntentSep: Semantic Intent-Guided Speech Separation with Contrastive Alignment](http://arxiv.org/abs/2612.14316v1)
  <details><summary>📄 Abstract</summary>
  Existing speech separation systems predominantly rely on low-level acoustic cues such as speaker identity, pitch, and timbre, limiting their effectiveness in real-world conversations where speakers may be better distinguished by communicative roles than by voice characteristics. We propose IntentSep, a semantic-guided speech separation framework that incorporates high-level communicative intent as an additional supervisory signal. IntentSep leverages large language models (LLMs) to infer speaker...
  </details>

- **2026-12-09** — Yifei Zhu — [LoFA-T2T2M: Language-only Format Alignment for Controllable Text-to-Motion Generation](http://arxiv.org/abs/2612.14280v1)
  <details><summary>📄 Abstract</summary>
  We introduce LoFA (Language-only Format Alignment), a framework that transforms text-to-motion generation by reformulating it as an interpretable language-to-language reasoning task. Rather than directly mapping linguistic input to motion features through a black-box process, LoFA first enters a "thinking phase": generating a structured "think" narrative that explicitly describes the spatial logic and causal dynamics of the movement, and writing a detailed step-by-step script that serves as a co...
  </details>

- **2026-12-09** — Hao Yu, Yuanfeng Li, Zhenheng Yang et al. — [Objective vs. Subjective Content Understanding: Quantifying the Gap Between World Knowledge in Foundation Models And User Behavior For Short-Video Engagement Forecast](http://arxiv.org/abs/2612.14174v1)
  <details><summary>📄 Abstract</summary>
  Foundation models encode objective, largely static world knowledge, formalized in language and, increasingly, in pixels and other modalities. But how well do they capture the knowledge embedded in user behavior - signals that are noisy, context-dependent, and irreducibly subjective? Much of modern recommendation implicitly assumes the two coincide: cold-start leans on multi-modal embedding similarity, and generative retrieval derives semantic IDs from frozen multi-modal encoders. We make this as...
  </details>

- **2026-12-08** — Gaocheng Zhang, Qi Li, Longxi Zheng et al. — [2D Gaussian Splatting for Semantic Segmentation via Discrete-to-Continuous Representation toward Boundary-Preserving Feature Upsampling](http://arxiv.org/abs/2612.13794v1)
  <details><summary>📄 Abstract</summary>
  High-quality semantic segmentation requires not only rich semantic understanding but also precise delineation of object boundaries. While prevailing methods rely on discrete feature representations that often lead to boundary misalignment, jagged contours, and blurry edges along complex contours,we present GSSeg, a novel semantic segmentation paradigm based on Gaussian Splatting that has been successfully applied to 3D scene reconstruction. Specifically, GSSeg reformulates the discrete feature s...
  </details>

- **2026-12-08** — Théo A. Neukomm, Daniel Armstrong, Leander Choudhury et al. — [Blind spots and strengths of LLMs in predicting chemical reaction conditions and incompatibilities](http://arxiv.org/abs/2612.12524v1)
  <details><summary>📄 Abstract</summary>
  Chemical retrosynthesis is a powerful technique used to reach complex molecules from commercially available molecules. In the last few years, automated retrosynthesis systems have improved to the point of having shown alignment with human experts. However, these systems typically propose synthetic routes without specifying reaction conditions, leaving a gap between a route on paper and its execution in the laboratory. Using two complementary tests, we assess how well condition-proposing systems ...
  </details>

- **2026-12-08** — Donggang Li, Yifan Zhou, Peiyuan Zhang et al. — [FORGE-Bench: Factory-Oriented Reasoning and Generation Evaluation for Industrial Video Generation](http://arxiv.org/abs/2612.13637v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in text-image-to-video (TI2V) generation have transformed unrealistic outputs into visually convincing videos. Existing benchmarks primarily assess visual quality, temporal consistency, and physical plausibility. However, industrial task fidelity, structural integrity, and operational compliance remain under-evaluated by current benchmarks. To bridge this gap, we introduce FORGE-Bench, a benchmark for evaluating the industrial functional fidelity of video generation models. FORGE...
  </details>

- **2026-12-08** — Quan Meng, Snehal Jauhri, Angela Dai — [SimNet++: From Real Captures to Physically Interactive Worlds](http://arxiv.org/abs/2612.13621v1)
  <details><summary>📄 Abstract</summary>
  Real scenes capture how people use space through small objects, movable parts, and cluttered arrangements shaped by their interactions. Reconstructing these scenes requires recovering the detailed geometry as well as physical structure reflecting these complex arrangements in these real observations. We introduce SimNet++, a dataset reconstructed from all 1006 ScanNet++ scenes as physically interactive twins, with instance, part, articulation, material, and physical property annotations. From a ...
  </details>

- **2026-12-08** — Dongyue Lu, Guian Fang, Ao Liang et al. — [EventPilot: Event Cameras for Dynamic Driving Reasoning and Planning](http://arxiv.org/abs/2612.13599v1)
  <details><summary>📄 Abstract</summary>
  Driving decisions are governed by how agents and the ego vehicle move and how the scene evolves. Event cameras capture these dynamics with microsecond latency and high dynamic range, even at night and under glare, where frames degrade. Existing event-language data, however, focus on scene content and coarse motion categories, cover few scenes and adverse conditions, and derive their answers from RGB frames via language models, so their questions are biased toward frame-visible content and offer ...
  </details>

- **2026-12-08** — Chenxi Liu, Haorun Jia, Guoshai Yang et al. — [Contact-Informed Visuomotor Interface: Learning Force-Vision Fusion in Image Space for Contact-Rich Manipulation](http://arxiv.org/abs/2612.13510v1)
  <details><summary>📄 Abstract</summary>
  Visually similar observations can correspond to different contact states and interaction loads in contact-rich manipulation. We present CIVI, a Contact-Informed Visuomotor Interface that learns to encode force and torque information into RGB observations for reuse across visuomotor policies. An action-supervised teacher fuses wrench histories with visual tokens to learn contact-sensitive representations. A student renderer distills these representations into image residuals by matching the teach...
  </details>

- **2026-12-08** — Fan Gao, Yahui Liu, Zhaoxing Zhang et al. — [Homework in the Wild: Revealing the Perception-Reasoning Imbalance in Multimodal Foundation Models](http://arxiv.org/abs/2612.13392v1)
  <details><summary>📄 Abstract</summary>
  Recent multimodal large language models (MLLMs) can solve Olympiad-level reasoning problems from clean images yet struggle to read basic symbols and spatial relations in human-legible photographs. We term this mismatch between advanced reasoning and fragile visual perception the Perception-Reasoning Imbalance. To investigate this imbalance, we introduce Homework in the Wild (HIW-100), a benchmark comprising 100 homework problem groups that pair naturally captured student photographs with corresp...
  </details>

- **2026-12-08** — Zineb Bougriche, Amine Bohi, Michał Tomaszewski — [MSAF-NeXt: A Unified Multi-Scale Feature Fusion Framework for Facial Emotion Recognition Across Benchmark and Autism-Related Datasets](http://arxiv.org/abs/2612.13268v1)
  <details><summary>📄 Abstract</summary>
  Facial Emotion Recognition (FER) is fundamental in computer vision, with applications in human-computer interaction, healthcare, and assistive technologies. Despite significant progress, FER remains challenging due to pose, illumination, occlusions, and subtle expression dynamics. In this paper, we propose MSAF-NeXt, a unified framework that integrates spatial alignment, hierarchical feature fusion, and lightweight attention within a ConvNeXt backbone to improve robustness in facial emotion reco...
  </details>

- **2026-12-08** — Arabinda Bera, Horst-Holger Boltz, Thomas Ihle — [Beyond Additivity: Mean-Field Kinetic Theory of Multi-body Interactions in Active Matter](http://arxiv.org/abs/2612.13029v1)
  <details><summary>📄 Abstract</summary>
  In biological active matter, orientational responses to neighbors can saturate, motivating non-additive interactions normalized by the instantaneous neighbor number. This constitutes a type of non-additive interaction that poses a substantial challenge to the kinetic theory of complex fluids. We derive a mean-field kinetic equation for a two-dimensional continuous-time model of self-propelled particles with degree-normalized alignment interactions by organizing the N -particle Fokker--Planck int...
  </details>

- **2026-12-08** — Xi Chen, Dan Cao, Tai Guo et al. — [Benefits and limits of physical priors in materials property prediction: a calibration framework](http://arxiv.org/abs/2612.12819v1)
  <details><summary>📄 Abstract</summary>
  Physical relations are widely used to guide materials property prediction, yet there is no general way to determine whether a relation should enter a model as a feature, a residual, a constraint, or not at all. Here, we develop and test a calibration framework that evaluates physical information against both data-only baselines and matched generic controls. Across constitutive-field, fatigue, temperature-dependent-property and Ni-superalloy creep tasks, the effects of physical information vary w...
  </details>

- **2026-12-08** — Ya Wang, Zeyu Han, Jiang Xu et al. — [AUTOPERF: Automated Construction of Attributable Cycle-Level CPU Performance Models from RTL](http://arxiv.org/abs/2612.12769v1)
  <details><summary>📄 Abstract</summary>
  Cycle-level performance models must remain aligned with RTL to guide iterative processor design. Recent LLM-based approaches automate this alignment through simulator edits selected by aggregate cycle error, where no step anchors an edit to RTL before execution, and a low error afterwards does not identify the mechanisms behind residual discrepancies. We present AutoPerf, in which the agent writes instead into an RTL-linked Arch Event Graph (AEG), a closed executable representation shared by con...
  </details>

- **2026-12-08** — Khanh Truong Long, Tung Nguyen Vu, Cong Nguyen Chi et al. — [EndoVLG: Region-to-Region Vision-Language Modeling for Endoscopy Report Generation](http://arxiv.org/abs/2612.12749v1)
  <details><summary>📄 Abstract</summary>
  Gastrointestinal endoscopy is essential for early cancer screening. However, diagnostic reports are still written manually. This is timeconsuming and inconsistent, and busy clinicians often omit clinical detail. Automating report generation with multimodal large language models (MLLMs) is a natural direction, but existing MLLM approaches encode each endoscopic image as a single global feature vector. This dilutes small pathological cues, such as polyps, within surrounding-tissue noise, and it di...
  </details>

- **2026-12-08** — Haoshen Wang, Shuai Wang, Nizhuan Wang et al. — [Beyond Hard Transcripts: A Continuous Interface to Pre-trained TTS for Dysarthric Speech Reconstruction](http://arxiv.org/abs/2612.12745v1)
  <details><summary>📄 Abstract</summary>
  Dysarthria is a motor speech disorder that impairs speech intelligibility through imprecise articulation and atypical timing. Dysarthric speech reconstruction (DSR) aims to restore intelligibility so that listeners can recover the speaker's intended message. However, recognition--synthesis cascades can propagate transcription errors, while direct speech-to-speech systems face the joint challenge of recovering the intended words from impaired speech and rendering them with clear articulation, app...
  </details>

- **2026-12-08** — Ethan Y. Ge, Ian P. Roberts — [Learned Beam Refinement for Full-Duplex Wireless Communication Systems](http://arxiv.org/abs/2612.12723v1)
  <details><summary>📄 Abstract</summary>
  Beamforming is a promising enabler of in-band full-duplex massive multiple-input multiple-output (MIMO) communication systems, yet designing effective beams in practice is often hindered by the high overhead of explicitly estimating high-dimensional self-interference channels. Rather than explicitly estimate the full self-interference channel, we instead propose a closed-loop local beam refinement framework guided by a small sequence of scalar self-interference probing measurements. Starting fro...
  </details>

- **2026-12-08** — Defne Ozguven, Mathilde Carpentier, St{é}phane Gançarski et al. — [Combining Sequence Alignments and Protein Embeddings Before Clustering: a Species-Aware Graph Reweighting](http://arxiv.org/abs/2612.12705v1)
  <details><summary>📄 Abstract</summary>
  Identifying protein functions is essential for discovering new drug targets, understanding disease mechanisms, and explaining the biogeochemical roles of organisms in their environments. Since experimental characterisation cannot keep pace with sequencing, functions are mostly inferred by grouping similar proteins and transferring known functions to the unannotated members of each group. Standard pipelines build a sequence similarity network, a graph whose edges are weighted by pairwise sequence...
  </details>

- **2026-12-08** — Yanan Zhou, Zhaoyan Qian, Zihao Li et al. — [HanToken: Compact Visuomotor Policies for Bimanual Dexterous Imitation](http://arxiv.org/abs/2612.12561v1)
  <details><summary>📄 Abstract</summary>
  In bimanual dexterous imitation, a policy must coordinate dozens of arm and hand joints from limited demonstrations. Pretraining offers additional experience from large real or simulated datasets. We hypothesize that joint motions recurring across fingers, hands, and time can provide shared supervision. We introduce HanToken, a compact visuomotor policy that jointly predicts arm and hand actions. After mirror alignment, one readout predicts target angles for each hand joint over short time block...
  </details>

- **2026-12-08** — Chenxiao Gao, Rushi Qiang, Haitong Ma et al. — [Kinex: One Self-Improving Agent for Every Robot](http://arxiv.org/abs/2612.12448v1)
  <details><summary>📄 Abstract</summary>
  Coding agents now excel at software engineering, yet controlling physical robots remains difficult without a general embodied harness. Existing harnesses rely on rigid task-specific wrappers, suffer from timing mismatches between simulation and hardware, and expose static tools that cannot accumulate experience. We present the Kinex agent, which equips any foundation model with a general and self-improving robotics harness, allowing it to operate across diverse robot morphologies in both simulat...
  </details>

- **2026-12-08** — Yucheng Zhang, Yuhang Zhou, Bo Peng et al. — [LoopDistill: Student-Aware Knowledge Distillation for Looped Language Models](http://arxiv.org/abs/2612.12385v1)
  <details><summary>📄 Abstract</summary>
  Looped language models (LoopLMs) increase effective depth by repeatedly applying shared Transformer blocks, offering a parameter-efficient approach to reasoning. While knowledge distillation provides a promising way for further enhancing their reasoning capabilities, conventional distillation does not explicitly account for their recurrent computation. In particular, readouts at different recurrent depths can generate reasoning trajectories with different lengths and structures. A single teacher...
  </details>

- **2026-12-08** — Akash Bonagiri, Akanksha Bonagiri, Navtej Gundelli et al. — [When "Agreed" Is Not Agreement: Semantic Option Value in LLM-Agent Negotiation](http://arxiv.org/abs/2612.12333v1)
  <details><summary>📄 Abstract</summary>
  An accepted clause can leave several executions available. If one party chooses the execution after learning a future state, that flexibility can have economic value. We study whether language-model agents select such clauses in a controlled negotiation benchmark. Semantic option value (SOV) measures the expected-utility advantage of state-dependent choice over the best fixed interpretation; mathematically, it is the expected value of perfect information for the clause's permitted executions. Ou...
  </details>

- **2026-12-08** — Tianyi Wang, Khoa Nguyen, Ashwin Bardhwaj et al. — [MotionAlign: Motion-Guided Spatial Alignment for Human--Robot Calibration](http://arxiv.org/abs/2612.12243v1)
  <details><summary>📄 Abstract</summary>
  Accurate spatial alignment between heterogeneous agents is essential for human--robot collaboration but remains challenging due to asymmetric sensing perspectives, geometric degeneracy, association ambiguity, and independently accumulated localization drift. To address these problems, this paper proposes MotionAlign, a motion-guided spatial alignment framework for automatic human--robot calibration using onboard RGB-D observations and odometry from both headsets and robots, without fiducial mark...
  </details>

- **2026-12-08** — Maxwell Fung, Arman Omidvar — [Stress-Testing Plato's Key Across Training Corpora](http://arxiv.org/abs/2612.12233v1)
  <details><summary>📄 Abstract</summary>
  The Plato's Key finding supports the Platonic Representation Hypothesis by showing that factual representations can be transferred between language models with a single affine transformation, indicating that different language models converge on similar structures to represent concepts. A counterhypothesis is that this apparent convergence is primarily an artifact of overlapping or structurally similar pretraining data used on architecturally similar models. We test this by transferring embeddin...
  </details>

- **2026-12-07** — Michael Ginn, Woojeh Chung, Shamik Roy et al. — [Label-Free Crosslingual Alignment for Visual Question Answering](http://arxiv.org/abs/2612.12195v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models show crosslingual disparities on visual question answering (VQA) tasks, even when the model is allowed to reason in a high-resource language like English. We find that these disparities are largely predicted by differences in hidden-state representations of image tokens when conditioned on a prompt in a particular language.   We propose Latent Image Alignment (LIA), a simple intervention that explicitly aligns image token hidden states across languages to facilitate crossl...
  </details>

- **2026-12-07** — Hansika Aredla, Shoaib Sadiq Salehmohamed, Jinal Prashant Thakkar et al. — [Do Internal Representations Reveal Hallucinations? Predictive, Geometric, and Intervention Evidence Across LLMs](http://arxiv.org/abs/2612.11983v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can produce fluent answers that are factually unsupported, creating safety and reliability risks in scientific, educational, and decision-support settings. Existing hallucination detectors often depend on retrieval, repeated sampling, or external verification, increasing latency and deployment complexity. This paper tests whether factuality-relevant signals are already encoded in internal activations and can be read out with lightweight methods. We present a three-pi...
  </details>

- **2026-12-07** — Adrian Mircea Nenu, Satya Prakash Dash, Victor M. Yeom-Song et al. — [A Survey of Expectation-Maximization Methods for Policy Optimization in Deep Reinforcement Learning](http://arxiv.org/abs/2612.11873v1)
  <details><summary>📄 Abstract</summary>
  Policy optimization is a central problem in reinforcement learning (RL) for which many approaches have been developed to address convergence, stability, and sample efficiency. Expectation-Maximization (EM) brings a probabilistic perspective on policy optimization, viewing it as maximum-likelihood estimation in a latent-variable model, spanning continuous control and robotics, offline RL, preference-based alignment of large language models, self-training with verifiable rewards, learning in world...
  </details>


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 68 papers

- **2026-12-09** — Mingxian Li, Kun Xiang, Xiao Dong et al. — [SeeChem: A Diagnostic Benchmark for 3D Chemical Reasoning in Vision-Language Models](http://arxiv.org/abs/2612.14655v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) have shown promising performance on chemistry tasks involving molecular understanding and scientific reasoning. However, existing chemistry benchmarks mainly focus on molecular graphs, 2D structures, spectroscopy, and experimental procedures, leaving 3D molecular reasoning underexplored. 3D molecular structures encode essential spatial relationships for stereochemistry and reaction geometry, providing a stringent test of whether VLMs can integrate visual perception ...
  </details>

- **2026-12-09** — Xvyuan Liu, Honglin Zhang, Zhiheng Zheng et al. — [Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use](http://arxiv.org/abs/2612.15470v1)
  <details><summary>📄 Abstract</summary>
  Turning generalist vision-language models into native robot-use agents via online reinforcement learning promises to unify reasoning and physical control without demonstrations or bespoke action heads. Yet existing end-to-end RL pipelines concatenate every past frame and thought into one growing transcript, spending 33k H100 GPU-hours on LIBERO while hitting 256k context limits, whereas distillation pipelines rely on closed-source teachers and external 3D tools that sacrifice native reasoning. W...
  </details>

- **2026-12-09** — Swastik Bhattacharya, Dipali Jain, Amisha Srivastava et al. — [FR-FP4: Designing a Fault-Resilient FP4 Quantization for LLMs](http://arxiv.org/abs/2612.15379v1)
  <details><summary>📄 Abstract</summary>
  The rapid deployment of Large Language Models (LLMs) in safety-critical applications places stringent demands on memory efficiency, energy consumption, and reliability. Low-precision quantization, particularly 4-bit floating-point (FP4) formats, has emerged as an effective approach for reducing memory and computational costs while maintaining high model accuracy. However, the fault resilience of FP4-quantized LLMs remains largely unexplored. Existing mitigation techniques, such as Error-Correcti...
  </details>

- **2026-12-09** — Peter S. Eldridge, Mateusz Faltyn, Minh Nguyen — [Multiplicity Amnesia and Paralysis in LLM Data Agents](http://arxiv.org/abs/2612.15333v1)
  <details><summary>📄 Abstract</summary>
  LLM agents with SQL access to data warehouses test many subgroup hypotheses and report the most striking. We study two failure modes: unassisted agents lost count of their tests and reported noise (multiplicity amnesia), while some prompted to be rigorous over-corrected and reported almost nothing (multiplicity paralysis). We compare a statistician prompt, stratified statistics, and SignalGuard, a ledger that counts every hypothesis the database evaluates and certifies findings against the corre...
  </details>

- **2026-12-09** — Zhizezhang Gao, Jiaqi Liu, Kaixuan Li et al. — [Multi-level Equivalent Parallel Exam Papers Generation via Heterogeneous Graph-based Reinforcement Learning](http://arxiv.org/abs/2612.15129v1)
  <details><summary>📄 Abstract</summary>
  Parallel paper generation (PPG) aims to automatically produce multiple exam papers that are distinct in content yet equivalent in assessment quality, a task increasingly important in smart education. Existing methods largely rely on metaheuristic optimization or deep knowledge tracing, but they treat students, questions, and knowledge as isolated components and overlook rich inter- and intra-layer interactions. As a result, they struggle to guarantee multi-level equivalence across generated pape...
  </details>

- **2026-12-09** — Bahar İlgen — [UNTRACE: Visual Analytics of Uncertainty Dynamics in LLM Reasoning Traces](http://arxiv.org/abs/2612.14917v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) increasingly support decision-making in domains where transparency and reliability are critical. Existing approaches primarily characterise uncertainty at the output level or within individual traces, offering limited insight into how uncertainty evolves within and across multiple reasoning chains. This paper presents UNTRACE, a visual analytics framework for investigating uncertainty dynamics in generated reasoning traces. For each question, UNTRACE samples multiple...
  </details>

- **2026-12-09** — Tengfeng Lin, Chuanbo Hua, Lurong Xu et al. — [CrowdSPH: A Learnable Weakly Compressible SPH Model for Dense Crowd Simulation](http://arxiv.org/abs/2612.14653v1)
  <details><summary>📄 Abstract</summary>
  Crowd simulation is crucial for evacuation planning and public safety management. Existing learned methods built on the social force model assume that crowd motion is generated by individual-level responses to neighbors. However, as density rises, pedestrian motion becomes increasingly governed by collective mechanics, which breaks this assumption, especially in dense evacuation scenarios. Yet existing crowd models based on smoothed particle hydrodynamics (SPH) keep density estimation and the eq...
  </details>

- **2026-12-09** — Haocheng Sun — [Adaptive Policy Orchestration Across Temporal Boundaries in BVR Air-Combat Simulation](http://arxiv.org/abs/2612.14393v1)
  <details><summary>📄 Abstract</summary>
  Adaptive control in multi-agent domains faces a fundamental design choice: whether to switch policies mid-episode for rapid tactical responsiveness, or between episodes in a repeated match once full-trajectory evidence is available. Switching mid-episode is notoriously brittle when candidate policies maintain private temporal state and early sensor histories remain ambiguous. We present a paired study of both temporal boundaries in a partially observed beyond-visual-range (BVR) air-combat simula...
  </details>

- **2026-12-09** — Haipeng Zhao, Shahira Abousamra, Meilong Xu et al. — [CellUDA: Unsupervised Domain Adaptation for Cell Classification in Histopathology](http://arxiv.org/abs/2612.15465v1)
  <details><summary>📄 Abstract</summary>
  Deep learning has enabled large-scale cell segmentation and classification in hematoxylin and eosin (H&E) images. However, these models, particularly their cell classification performance, often degrade under domain shift. While supervised fine-tuning can mitigate this issue, it requires costly pathologist annotations. To address this limitation, we propose a lightweight unsupervised domain adaptation (UDA) framework, CellUDA, to improve cross-dataset cell classification. Built upon the mean-tea...
  </details>

- **2026-12-09** — Hanyun Cui, Fansen Meng, Yuan Meng et al. — [Rethinking Calibration for Vision-Language Model Weight Pruning: Source Selection, Stream Design, and Module-Specific Sensitivity](http://arxiv.org/abs/2612.15336v1)
  <details><summary>📄 Abstract</summary>
  Weight pruning provides an effective means of deploying vision-language models (VLMs) under resource constraints. However, existing methods typically rely on a fixed calibration dataset and a shared multimodal forward stream across heterogeneous modules, leaving the optimization potential of calibration data largely unexplored. In this work, we present the first systematic study of this overlooked design space and explore two fundamental questions: what calibration data should be used, and how s...
  </details>

- **2026-12-09** — Shwetank Choudhary, Dhruvil Megha, Dhairya Modi et al. — [SAGE-Net: Surrounding context Aware Gender and Age Estimation Network for Mobile Devices](http://arxiv.org/abs/2612.15203v1)
  <details><summary>📄 Abstract</summary>
  Estimating age and gender from face images in real-world conditions is inherently difficult, as performance is often affected by variations in lighting, facial orientation, and background clutter. While transformers excel at these tasks, their computational cost and size hinder edge deployment. We propose SAGE-Net, a lightweight network for joint age and gender estimation. The framework employs a MobileViT backbone with task-specific spatial attention to extract discriminative features for age a...
  </details>

- **2026-12-09** — Max Malyi, Jonathan Shek, Alasdair McDonald et al. — [Fine-Grained Wind Turbine Reliability Analytics and a Quantitative FMEA Foundation Enabled by Corroborating Semantically Structured Maintenance Records with SCADA Data](http://arxiv.org/abs/2612.15035v1)
  <details><summary>📄 Abstract</summary>
  Effective maintenance of ageing wind fleets requires knowing which failure modes drive unavailability rather than work-order volume alone. Yet reliability surveys aggregate by subsystem, while failure modes and effects analysis (FMEA) relies on subjective panels and ordinal risk priority numbers. SCADA telemetry logs non-generation without naming faults, whereas CMMS work orders mix free text with coarse codes and unverified durations. Across 280 onshore turbines at 31 farms (2,563.3 turbine-yea...
  </details>

- **2026-12-09** — Bo Xu, Quanhao Zhu, Rui Lin et al. — [EchoPed-Agent: A Traceable Multi-Agent Framework for Pediatric Echocardiography Diagnosis](http://arxiv.org/abs/2612.14933v1)
  <details><summary>📄 Abstract</summary>
  Pediatric cardiovascular diseases drive high childhood mortality, which can be significantly mitigated through early echocardiography screening, with Left Ventricular Ejection Fraction (LVEF) as the key indicator. However, due to the vast differences in data characteristics and diagnostic pipeline between pediatric and adult echocardiography, existing mainly adult-specific methods cannot be directly transferred. Current end-to-end deep learning regression and vision-language foundation models fu...
  </details>

- **2026-12-09** — Sothea Has, Hiroshi Horii — [VFA: Variance-Feedback Accelerator](http://arxiv.org/abs/2612.14865v1)
  <details><summary>📄 Abstract</summary>
  Training neural networks efficiently while maintaining predictive performance remains a fundamental challenge in deep learning. In this work, we propose the Variance-Feedback Accelerator (VFA), a simple and lightweight approach designed to accelerate gradient-based training without replacing the underlying optimization algorithm. Unlike conventional methods that modify the optimizer itself, VFA acts as a plug-in accelerator that can be combined with existing optimizers, including stochastic grad...
  </details>

- **2026-12-09** — Bo Liu, Tong Li, Miao Xiao et al. — [AgentApp: Bridging Personalized and Collective Patterns for Mobile App Usage Prediction via Collaborative LLM Agents](http://arxiv.org/abs/2612.14827v1)
  <details><summary>📄 Abstract</summary>
  Mobile applications serve as essential gateways to daily services, making accurate usage prediction critical for enhancing service quality and responsiveness. In this paper, we propose AgentApp, a center-user multi-agent framework that bridges personalized and collective patterns via adaptive collaboration. Specifically, AgentApp employs a collective pattern builder on the cloud center-side to construct a behavioral knowledge base and retrieve shared usage patterns. On the local user-side, a per...
  </details>

- **2026-12-09** — Ziqi Wei, Kexin Huang, Leheng Sheng et al. — [Direct Mixture Optimization: Your Looped Language Model is Secretly a Finite Mixture Model](http://arxiv.org/abs/2612.14712v1)
  <details><summary>📄 Abstract</summary>
  Looped language models offer a natural way to allocate computation across tokens: one token can exit after a few recurrent steps while another continues looping. A learned exit head implicitly defines a distribution over depths, and each depth provides its own next-token distribution; together, they define the model's next-token distribution as a finite mixture. However, the commonly used expected-CE objectives under the exit distribution can be misaligned with this mixture's negative log-likeli...
  </details>

- **2026-12-09** — Zijun Xiong, Xianchao Guan, Zheng Zhang — [LoST: Localized Sparse Fine-Tuning for Large-Scale Pre-Trained Models](http://arxiv.org/abs/2612.14563v1)
  <details><summary>📄 Abstract</summary>
  Parameter-efficient fine-tuning (PEFT) provides a practical alternative to full fine-tuning (FFT) for adapting large-scale pre-trained models, yet existing low-rank and sparse paradigms face fundamental structural limitations: low-rank methods constrain updates to a restricted subspace, while contemporary sparse methods often rely on decentralized sparsity patterns that fail to ensure complete information propagation. To address these issues, we propose Localized Sparse Fine-Tuning (LoST), a det...
  </details>

- **2026-12-09** — Peihao Dong, Renbin Li, Shen Gao et al. — [Explainable Cross-Modal Foundation Model for ISAC Channel Estimation](http://arxiv.org/abs/2612.14490v1)
  <details><summary>📄 Abstract</summary>
  In integrated sensing and communication systems, the information of targets that also act as scatterers can be utilized to improve the channel estimation accuracy. However, it is difficult to efficiently utilize the information due to the heterogeneity between communication and radar signals and the dependence on prior knowledge of overlapping information and target position information. In this article, a cross-modal channel estimation foundation model (CM-CEFM) is proposed to fuse the heteroge...
  </details>

- **2026-12-09** — Veni Mohan — [What Does 100% Functional Coverage Guarantee? Measuring and Achieving Closure Soundness in RTL Verification](http://arxiv.org/abs/2612.14358v1)
  <details><summary>📄 Abstract</summary>
  Coverage closure is the signoff gate of RTL verification and, increasingly, the reward that LLM-driven stimulus generators optimize. Yet 100% coverage says only that every bin was hit, not which bugs it guarantees to expose. We define closure soundness: the fraction of faults for which a covergroup has a revealing bin, where every legal test exposes the fault. We derive bins from the map that determines hardware behavior: the compiler pullback of register-level regimes when firmware lowers user ...
  </details>

- **2026-12-09** — Mingsi Liu, Haipeng Li, Jingyu Hu et al. — [Consensus Is Not Evidence: Rethinking Self-Reward for Test-Time VLM Improvement](http://arxiv.org/abs/2612.14308v1)
  <details><summary>📄 Abstract</summary>
  Label-free, model-intrinsic test-time methods often improve vision-language models (VLMs) by sampling multiple responses and treating their agreement as evidence of correctness, either for response selection or model adaptation. Repeated sampling can reduce stochastic variation, but the reliability of the resulting consensus still depends on how agreement is measured, how certain the response distribution is, and whether repeated answers are grounded in the current visual input rather than a sha...
  </details>

- **2026-12-09** — Sofia Gilardini, Kelly W. Zhang — [Non-Stationary Multi-Armed Bandit Algorithms with Time Series Foundation Models](http://arxiv.org/abs/2612.14283v1)
  <details><summary>📄 Abstract</summary>
  Non-stationary bandit algorithms commonly require hyperparameters that encode the structure or rate of environmental change, and their empirical performance can be highly sensitive to these choices. Setting such hyperparameters typically requires either sufficient historical data or prior knowledge of the environment, both of which are often unavailable in practice. We investigate whether pretrained time series foundation models can enable robust decision-making across diverse non-stationary ban...
  </details>

- **2026-12-09** — Haiyang Yan, Jianxin Sun, Yuhan Wu et al. — [Anymotion: A Dataset, Benchmark, and Baseline for Controllable Human Motion Editing](http://arxiv.org/abs/2612.14282v1)
  <details><summary>📄 Abstract</summary>
  Human motion change is currently hindered by the lack of large-scale datasets, comprehensive benchmarks, and robust algorithms capable of handling diverse motion requirements. To address these gaps, we propose AnyMotion, a novel open-world paradigm for highly controllable and identity-consistent human motion editing across arbitrary scenes and actions. Our contributions are two-fold. First, we establish a hierarchical label taxonomy covering six major categories and 527 fine-grained classes, and...
  </details>

- **2026-12-09** — Xin Liu, Qichen Tan, Ziyi Liu et al. — [Gaia-VLA: A Geometric Spatial-Adaptive Vision-Language-Action Model](http://arxiv.org/abs/2612.14139v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models have shown strong performance in robotic manipulation, but their performance can degrade when camera viewpoints and object poses differ from those encountered during training. Existing VLAs enhance spatial perception through multi-view fusion or explicit geometric representations, yet often cannot effectively model the relative geometry between visual observations and the robot's end-effector or integrate this geometry into action generation. To address this l...
  </details>

- **2026-12-09** — Jie Zhao, Dengwei Feng, Ziyu Guan et al. — [Auditing Title-Style Exposure Shifts in LLM Recommenders with Item Title Generation](http://arxiv.org/abs/2612.14249v1)
  <details><summary>📄 Abstract</summary>
  Title-generating LLM recommenders use item titles as textual identifiers, raising the question of whether title style is associated with item exposure. In this paper, we study title-style exposure shifts, the systematic amplification or suppression of title-style groups relative to user-history and item-pool reference distributions. We develop an empirical audit that (1) constructs title-style groups based on part-of-speech patterns, syntactic structures, and learned style embeddings; (2) measur...
  </details>

- **2026-12-09** — Tianyi Chen, Leqian Cheng, Jingwen Qian et al. — [A Multifaceted Evaluation Protocol for Training-Free Open-Vocabulary Segmentation](http://arxiv.org/abs/2612.14218v1)
  <details><summary>📄 Abstract</summary>
  Training-free open-vocabulary segmentation aims to localize image regions according to category names at inference time without fine-tuning pre-trained neural networks. Existing benchmarks typically summarize performance using mean intersection-over-union (mIoU) over compact vocabularies, leaving performance under vocabulary ambiguity and cross-target variation insufficiently characterized. They also offer little qualitative analysis of potential failure cases. To address these limitations, we p...
  </details>

- **2026-12-09** — Aviv Adler, Jennifer Tang — [Efficient Mismatch-Tolerant Coding for Model-Driven Compression](http://arxiv.org/abs/2612.14170v1)
  <details><summary>📄 Abstract</summary>
  A central insight in lossless data compression is the close connection between probabilistic next- symbol prediction and efficient sequence com- pression, whereby predictive models can be com- bined with classical coding techniques to achieve strong compression performance. Applying this approach with powerful modern learned mod- els, such as LLMs, has been shown to achieve markedly better compression than traditional techniques across a wide range of domains. However, significant practical chal...
  </details>

- **2026-12-08** — Benlu Wang, Junda Wang, Zhenyu Zhang et al. — [RadTrace: Probing Medical Visual Reasoning Across Space and Time](http://arxiv.org/abs/2612.14094v1)
  <details><summary>📄 Abstract</summary>
  Humans' trust in radiological AI depends not only on correct diagnoses but also on accurate, consistent interpretation of supporting evidence. A model can diagnose correctly yet contradict itself across answers about the same lesion, a failure hidden by diagnosis accuracy alone. Existing benchmarks assess diagnoses, spatial or temporal observations, and reasoning steps; less explored is whether independently elicited answers jointly provide a complete and consistent interpretation of a longitudi...
  </details>

- **2026-12-08** — Martin Ehler, Karlheinz Gröchenig, Andreas Klotz — [Uniform Error Bounds for Finite Discrete Short-Time Fourier Transform Computations](http://arxiv.org/abs/2612.13958v1)
  <details><summary>📄 Abstract</summary>
  We derive uniform error bounds for the approximation of the short-time Fourier transform from finitely many samples. The estimates depend quantitatively on the discretization parameters, are robust against noise, and show that noncompactly supported windows are not inherently disadvantaged in comparison to compactly supported windows. The analysis relies on a Nyquist principle for the discrete Fourier transform that estimates errors by Wiener amalgam tails at the Nyquist threshold in frequency a...
  </details>

- **2026-12-08** — Songyuan Li, Ahmed M. Abdelmoniem — [ELIAS: Efficient LLM Inference via Adaptive Speculative Decoding in the Collaborative Edge-Cloud Continuum](http://arxiv.org/abs/2612.13901v1)
  <details><summary>📄 Abstract</summary>
  Nowadays, LLMs are transforming smart mobile applications but demand high-quality, efficient responses. Edge computing is a solution, yet existing methods (model compression, distributed partitioned LLM inference) often compromise either response quality or efficiency. To this end, we reposition speculative decoding for robust and efficient LLM inference at the collaborative edge-cloud continuum. A lightweight edge-based draft LLM generates candidate tokens, which a powerful cloud-based target L...
  </details>

- **2026-12-08** — Katherine Fraser, Rabia Husain, Noah McNeal et al. — [Jet Charge Classifiers](http://arxiv.org/abs/2612.13825v1)
  <details><summary>📄 Abstract</summary>
  There has been tremendous progress on jet classification in the last decade. However, classifying samples which are very similar, such as up vs. down-quark initiated jets or $W^+$ vs. $W^-$ initiated jets, remains difficult using existing techniques. Previous work has shown that machine learning improves upon older observable-based methods featuring $p_T$-weighted jet charge, despite retaining sensitivity to input parameterization. In this work, we show that Lorentz-equivariant networks and tran...
  </details>

- **2026-12-08** — Huamin Wang, Rongzhao Zhang, Jie Xu et al. — [MICS-Bench: A Benchmark of Foundation Models for Medical In-Context Segmentation](http://arxiv.org/abs/2612.13165v2)
  <details><summary>📄 Abstract</summary>
  In-Context Learning (ICL) enables foundation models to adapt to new tasks without parameter updates, yet their capability for medical image segmentation remains underexplored. This work presents MICS-Bench, a comprehensive benchmark and systematic analysis of foundation models for training-free medical in-context segmentation. Using a unified prototype-based support-query framework with frozen visual encoders, we evaluate 19 general-domain, medical-specific, and multimodal models across nine ima...
  </details>

- **2026-12-08** — Ren-Xin Zhao — [PKET: A Transformer with Photonic Kernel Self-Attention for Rotating Machinery Fault Diagnosis](http://arxiv.org/abs/2612.13788v1)
  <details><summary>📄 Abstract</summary>
  Rotating-machinery fault diagnosis is challenged by interference and noise that mask weak fault signatures, speed-dependent changes that increase intra-class variability, and differing operating conditions between training and test data that can induce distribution shifts. To address this problem, a Photonic Kernel Self-Attention Mechanism (PKSAM) is proposed and incorporated into a Transformer encoder to construct a Photonic Kernel Enhanced Transformer (PKET). PKSAM uses a shared query/key proj...
  </details>

- **2026-12-08** — Domenic Di Francesco, Adam Sobey, Christopher Nathan — [Interpreting adversarial evidence in risk-based assurance of complex models](http://arxiv.org/abs/2612.13586v1)
  <details><summary>📄 Abstract</summary>
  Complex models, including deep neural networks, reinforcement learning policies, learned surrogates, large language models and other foundation models are increasingly deployed where their outputs have significant consequences: interpreting medical images, controlling vehicles, screening inspection data, or acting as agents that write and execute code. AI policy states what assurance of such models should achieve, but generally not how to demonstrate it. Adversarial methods, which deliberately s...
  </details>

- **2026-12-08** — Etienne Le Naour, Tahar Nabil, Nicolas Vautier — [TS-ICL v2: A Continuous Time Series Foundation Model for Forecasting, Imputation and Classification](http://arxiv.org/abs/2612.13610v1)
  <details><summary>📄 Abstract</summary>
  Time series foundation models have recently demonstrated strong zero-shot forecasting capabilities, but their potential extends beyond forecasting to other fundamental tasks, including imputing missing observations and extracting representations for downstream applications. This report presents TS-ICL v2, the second generation of TS-ICL, a time-indexed In-Context Learning encoder--regressor Transformer (39M parameters) that unifies forecasting and imputation as timestamp-aligned regression, whil...
  </details>

- **2026-12-08** — Bo Yue, Wenlve Zhou, Hengyan Liu et al. — [Learning to Act from Unified Visual Experience](http://arxiv.org/abs/2612.13253v1)
  <details><summary>📄 Abstract</summary>
  While natural language provides a compact interface for task specification, it depends on aligned text annotations and leaves scene-specific geometry and interaction dynamics implicit. Visual inputs, by contrast, naturally capture these cues across execution histories, demonstrations, and future frames; yet existing methods often restrict visual context to a fixed semantic role (e.g., demonstration, execution history, or goal images) or require action-labeled trajectories, fragmenting how hetero...
  </details>

- **2026-12-08** — Zhen Zhang, Jianhua Zhang, Silu Xing et al. — [ChannelFM-GT: A Generative Transformer-Based Channel Foundation Model for Full-Dimensional Channel Prediction from Digital Twin Environments](http://arxiv.org/abs/2612.12853v1)
  <details><summary>📄 Abstract</summary>
  Open and intelligent 6G radio access networks (RANs) require channel intelligence that is independent of vendor-specific implementations and reusable across heterogeneous network functions. However, existing channel predictions lack a unified learning foundation for capturing the mapping from physical environments to wireless channels, making them difficult to transfer and reuse in open and disaggregated RAN architectures. In this paper, we propose ChannelFM-GT, a digital twin (DT)-enabled chann...
  </details>

- **2026-12-08** — Jinyue Guo, Yanchao Zhang, Hao Zhai et al. — [vEM-Bench: An End-to-End Agent Benchmark for Cellular Ultrastructure Analysis from Voxels to Conclusions](http://arxiv.org/abs/2612.12808v1)
  <details><summary>📄 Abstract</summary>
  Volume electron microscopy (vEM) enables large-scale three-dimensional imaging of cells and tissues at nanometer resolution, yet extracting biological insight still requires expert workflows that connect reconstruction, measurement, and analysis. Existing benchmarks mainly use metrics such as Dice or variation of information to score isolated reconstruction models, but rarely assess the measurements and analytical conclusions supported by their outputs. Such evaluations cannot readily identify w...
  </details>

- **2026-12-08** — Shanshan Wang, Jiaxin Pang, Xun Yang et al. — [Mechanism-Aware Cognitive Recalibration for Cold-Start Cognitive Diagnosis](http://arxiv.org/abs/2612.12637v1)
  <details><summary>📄 Abstract</summary>
  Cognitive Diagnosis (CD) is crucial for intelligent education, yet the continuous influx of new exercises poses a strict zero-shot exercise cold-start challenge to existing diagnostic systems. Recent methods leverage Large Language Models (LLMs) to bridge this gap, but they remain limited by two diagnostic-specific biases. Consider that each interaction involves two entities, i.e., students and exercises. On the one hand, for the student-side, prematurely converting historical interactions into ...
  </details>

- **2026-12-08** — Guoyang Xia, Kun Peng, Zeyu Liao et al. — [PrototypeBench: Real-World Robot Evaluation with Reproducible Scenes, Automated Scene Switching, and Process Understanding](http://arxiv.org/abs/2612.13404v1)
  <details><summary>📄 Abstract</summary>
  Reliable real-world benchmarking of vision-language-action (VLA) policies requires not only standardized task scenes, but also reproducible physical transitions and validated process assessment. We present PrototypeBench (PBench), a manipulation benchmarking platform integrating modular 3D-printed task fixtures, an automated tray-based scene-switching mechanism verified at 100% reliability over 180 consecutive exchanges, and rule-grounded process assessment of execution videos. PBench-VLA spans ...
  </details>

- **2026-12-08** — Maarten R. Dobbelaere, Istvan Lengyel, Christian V. Stevens et al. — [Chemical Knowledge Distilled from Language Models Improves Environmental Biodegradability Prediction of Small Molecules](http://arxiv.org/abs/2612.13310v1)
  <details><summary>📄 Abstract</summary>
  Pharmaceuticals that persist in the environment can harm aquatic and terrestrial life and promote antimicrobial resistance. Designing them to degrade in the environment requires an estimate of biodegradability before synthesis. However, existing in silico tools are not accurate enough. Here, we show that the chemical knowledge of large language models (LLMs) can be transferred into a graph neural network that predicts ready biodegradability in the closed-bottle test (OECD 301D) from molecular st...
  </details>

- **2026-12-08** — Junshu Pan, Zhixiang Zhou, Xingyu Hu et al. — [WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis](http://arxiv.org/abs/2612.13258v1)
  <details><summary>📄 Abstract</summary>
  World modeling is increasingly pursued across diverse model paradigms, including general world models, world action models, vision-language-action policies, video generation models, and foundation models. However, heterogeneity in evaluation protocols, model interfaces, and execution environments hinders systematic comparison across these paradigms. To address this challenge, we introduce World Artificial Analysis (WorldAA), a unified evaluation framework that characterizes world modeling capabi...
  </details>

- **2026-12-08** — Yanyuan Qiao, Valentin Yuryev, Kieran Gilday et al. — [Task-conditioned Generative Design of Robotic Hands with Simulation in the Loop](http://arxiv.org/abs/2612.13247v1)
  <details><summary>📄 Abstract</summary>
  Translating a task description into a robotic manipulator design remains challenging, because it requires both extracting the task's physical requirements and mapping them to design choices. Here we investigate how multimodal large language models (MLLMs) can translate task requirements into a hand design, and how pairing this with simulation, which grounds the generative capabilities of the MLLM, can guide the refinement and optimization process. We develop a design method that uses MLLM reason...
  </details>

- **2026-12-08** — Max Yang, Wenhao He, Chenghua Lu et al. — [ViTacDex: Visuo-Tactile Policy Learning for Dexterous In-hand Object Reorientation](http://arxiv.org/abs/2612.12760v1)
  <details><summary>📄 Abstract</summary>
  In-hand object reorientation is a fundamental yet challenging capability for dexterous robot manipulation. Both vision and tactile sensing can provide complementary information necessary for robust control under uncertainty that generalizes across diverse objects and sensing conditions. In this work, we present ViTacDex, a visuo-tactile policy learning framework for general in-hand object reorientation. Our approach formulates reorientation as a goal-conditioned axis-angle rotation task and adop...
  </details>

- **2026-12-08** — Trung-Hieu Hoang, Ernest Lim, Matthew Thompson et al. — [Measuring What Matters: Introducing LLM-as-a-Judge Metrics for Ambient Medical AI Scribe](http://arxiv.org/abs/2612.12392v1)
  <details><summary>📄 Abstract</summary>
  Consumer agentic health advocacy applications rely on medical ambient AI scribes to faithfully capture the most clinically relevant information from audio recordings. Standard Automatic Speech Recognition metrics like Word Error Rate (WER) treat all errors equally, and does not distinguish clinically benign phrasing variations from critical medical errors that could introduce misleading information to downstream agents and potentially cause harm. We present a pair of LLM-as-a-Judge metrics tailo...
  </details>

- **2026-12-08** — Junfei Zhan, Hanlin Cai, Tengjiao He et al. — [ORBIT: Online Robust Battery-Aware Scheduling for Collaborative VLM Inference over Solar-Powered LEO Satellite Networks](http://arxiv.org/abs/2612.13674v1)
  <details><summary>📄 Abstract</summary>
  Future Low Earth Orbit (LEO) satellites will pro- cess imagery in orbit to deliver near-real-time analysis without downlinking raw data. Vision-language models (VLMs) provide broad visual recognition through large-scale image-text pretrain- ing, but their quality and resource costs vary across model scales. More capable VLMs often require larger memory footprints and may not fit on one satellite. Their collaborative execution must also contend with periodic eclipse, instantaneous power caps, and...
  </details>

- **2026-12-08** — Ashutosh Adhikari, Florian Strub, Tom Hosking — [Recovery, Transfer and Forgetting with On-Policy Distillation](http://arxiv.org/abs/2612.13544v1)
  <details><summary>📄 Abstract</summary>
  On-policy distillation (OPD) is a crucial part of modern language model post-training, allowing practitioners to combine multiple experts into a single model and to train performant small models by distilling from larger teachers.   Yet little is known about what a student actually inherits from its teacher with OPD: how much of the teacher's expertise it acquires, how its skills change in domains it is not distilled on, and how both depend on the teacher.   We present a rigorous study of OPD in...
  </details>

- **2026-12-08** — Daojie Peng, Pei Liu, Nan Zheng et al. — [LeapBot-CE: Learning Cloud-Edge Interfaces for Asynchronous World Action Models](http://arxiv.org/abs/2612.13438v1)
  <details><summary>📄 Abstract</summary>
  Remote deployment allows robots to access large embodied foundation models, but inference latency can make cloud representations stale before they are used for action generation. We introduce LeapBot-CE, a training and deployment interface that decouples remote model computation from local action adaptation. A planning-token codec compresses a pretrained video expert's per-layer states into compact tokens, which a local action expert combines with current visual and proprioceptive inputs to gene...
  </details>

- **2026-12-08** — Praveenbalaji Rajendran, Mingzhe Hu, Shansong Wang et al. — [Learning Generalist CT Representations through Heterogeneous Multi-Model Distillation](http://arxiv.org/abs/2612.13337v1)
  <details><summary>📄 Abstract</summary>
  In medical imaging, foundation models (FMs) have emerged as powerful backbones for a wide range of downstream tasks.However, existing FMs are constrained by fixed input resolutions, fragmented task-specific knowledge, and the need for large-scale training corpora and substantial computational resources. To address these limitations, we propose multiteacher consolidation through self-supervised agglomerative distillation for computed tomography (MOSAIC), a resolution-flexible multi-teacher self-s...
  </details>

- **2026-12-08** — Boning Zhang, Xuan Yao, Chaoyue Ding et al. — [Height-Aware World Modeling for Continuous Vision-and-Language Navigation](http://arxiv.org/abs/2612.13264v1)
  <details><summary>📄 Abstract</summary>
  Vision-and-Language Navigation in Continuous Environments (VLN-CE) requires embodied agents to follow language instructions by executing low-level actions in continuous 3D spaces. Despite substantial progress, existing VLN-CE methods are typically trained and evaluated under fixed sensor configurations, implicitly assuming that the embodiment configuration remains unchanged between training and deployment. In practice, camera-height variation introduces systematic geometric shifts in visual obse...
  </details>

- **2026-12-08** — Huamin Wang, Rongzhao Zhang, Jie Xu et al. — [MICS-Bench: A Benchmark of Foundation Models for Medical In-Context Segmentation](http://arxiv.org/abs/2612.13165v1)
  <details><summary>📄 Abstract</summary>
  In-Context Learning (ICL) enables foundation models to adapt to new tasks without parameter updates, yet their capability for medical image segmentation remains underexplored. This work presents MICS-Bench, a comprehensive benchmark and systematic analysis of foundation models for training-free medical in-context segmentation. Using a unified prototype-based support-query framework with frozen visual encoders, we evaluate 19 general-domain, medical-specific, and multimodal models across nine ima...
  </details>

- **2026-12-08** — Maciej Wiatrak, Samuel Horsfield, Aaron Weimann et al. — [Scaling Genomic Language Modeling with Unified Corpus and Evaluation in Bacteria](http://arxiv.org/abs/2612.13125v1)
  <details><summary>📄 Abstract</summary>
  Progress in genomic language modeling depends on pretraining resources that are both diverse and comprehensive, as well as benchmarks that evaluate models across biological scales from genes to whole genomes. This need is especially acute in bacteria, which are extremely abundant, diverse, and central to human health, ecology, and biotechnology. Yet resources for large-scale pretraining and evaluation in bacterial genomics remain limited, with existing frameworks focusing largely on eukaryotic s...
  </details>

- **2026-12-08** — Gao Zhu, Weyl Lu, Weijie Lai et al. — [Motion Atlas: Zero-Shot Humanoid Control via Execution-Aware Graph Search](http://arxiv.org/abs/2612.12968v1)
  <details><summary>📄 Abstract</summary>
  Motion Atlas enables zero-shot humanoid control by coupling a promptable controller with execution-aware search. The controller is trained end to end on one GPU without distillation. A command is not an outcome: tracking errors and switches require selecting commands by how they execute. Our atlas predicts one-second outcomes from the current state and calibrates transition risk across human motions. At test time, search scores predicted outcomes for new rewards and goals, while graph search pla...
  </details>

- **2026-12-08** — Hui Lin, Qi Xie, Hong Wang et al. — [Generalized Radon Space: Unified Projection Representation Across CT Geometries](http://arxiv.org/abs/2612.12735v1)
  <details><summary>📄 Abstract</summary>
  Computed tomography (CT) acquisition geometries produce projection data with different sampling patterns, hindering information transfer across systems and limiting learning-based reconstruction models tied to specific sinogram structures. Conventional geometry conversion relies on discrete rebinning between prescribed acquisition grids. We propose Generalized Radon Space (GRS), a unified continuous representation for two-dimensional CT projections. Based on the Radon transform's common X-ray li...
  </details>

- **2026-12-08** — Ishan Kavathekar, Sriharini Margapuri, Kritin Maddireddy et al. — [Measuring the Mistakes: Evaluating Code Hallucinations in LLMs](http://arxiv.org/abs/2612.12651v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) have shown strong capabilities in generating code from natural language, leading to their widespread adoption in modern software development through tools such as GitHub Copilot, Cursor, and Codex. However, these models are prone to generating code that often appears functional but deviates from the user's intended requirement, a phenomenon known as code hallucination. Previous works on code hallucination have primarily examined code generation tasks, leaving other c...
  </details>

- **2026-12-08** — Hanzhe Li, Lin Fu, Xinyi Chen et al. — [TotalChest: An Automatic 71-Structure Segmentation Model for Chest CT with Application to Anatomical Network Analysis](http://arxiv.org/abs/2612.12612v1)
  <details><summary>📄 Abstract</summary>
  Background and Objective: Robust automated chest CT segmentation can support multistructure measurement in large cohorts. We developed TotalChest for 71-structure segmentation and evaluated applications to anatomical association networks and intercostal muscle quantification.   Methods: TotalChest was developed using a three-stage nnU-Net training strategy combining 192 expert-refined scans, pseudo-label pre-training on 4,546 scans, and fine-tuning. In a 3,967-scan cohort, group-level anatomical...
  </details>

- **2026-12-08** — Jiaming Liu, Xin Ye, Philip Jacobson et al. — [DriveMoT: A Mixture of Transformers with Plug-in Visual Experts for Driving World Action Modeling](http://arxiv.org/abs/2612.12541v1)
  <details><summary>📄 Abstract</summary>
  Despite the promising results of world action models (WAMs) for planning in autonomous driving, their training objectives mainly target the generated video and trajectories. The semantic and geometric content of their intermediate features, which is crucial for planning, typically receives no direct supervision. We introduce DriveMoT, a unified framework that efficiently incorporates additional visual supervision into planning-oriented WAMs. Its mixture-of-transformers (MoT) backbone jointly den...
  </details>

- **2026-12-08** — Bonaventure F. P. Dossou, Fréjus Laleye, Mame Diarra Toure — [ReCAT: Recalibrating LLM Confidence on African-Language Tasks](http://arxiv.org/abs/2612.12449v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) often exhibit high confidence in incorrect answers, highlighting the need for reliable confidence estimation, particularly across diverse tasks and underrepresented languages. We introduce \textsc{ReCAT} (Recalibrating LLM Confidence on African-Language Tasks), a Bayesian framework that jointly models token-level confidence signals, self-evaluation, task identity, and answer length to estimate answer correctness and quantify epistemic uncertainty. Through an extensiv...
  </details>

- **2026-12-08** — Delong Liu, Haiwen Li, Zhaohui Hou et al. — [Fully Automated Text-Image Synthesis for Robust Text-Based Person Retrieval](http://arxiv.org/abs/2612.12379v1)
  <details><summary>📄 Abstract</summary>
  Text-based Person Retrieval (TPR) faces critical challenges in practical applications, including zero-shot adaptation, few-shot adaptation, and robustness issues. To address these challenges, we propose a Text-Image Pairs Synthesis (TIPS) framework, which is capable of generating high-fidelity and diverse pedestrian text-image pairs in various real-world scenarios. Firstly, two task-specific adaptations of a diffusion model are used to develop a Seed Person Image Generator (SPG) and an Identity ...
  </details>

- **2026-12-08** — Anju Gopinath, Prajay Vora, Stuart N. Riddick et al. — [In-Context Learning with Tabular Foundation Models for Methane Emission Classification](http://arxiv.org/abs/2612.12277v1)
  <details><summary>📄 Abstract</summary>
  Methane emissions from natural gas production infrastructure can be classified as vented, meaning expected during normal operation, or fugitive, meaning emissions caused by leaks. This distinction is important because regulations are being developed to impose fines for excessive fugitive emissions. Current classification methods rely on labor-intensive manual Optical Gas Imaging (OGI) surveys or on-site sensor measurements. Although less expensive than OGI, on-site sensors can have difficulty di...
  </details>

- **2026-12-08** — Christophe Thomassin, Marçal Comajoan Cara, Margarita Geleta et al. — [PM1: A Multimodal Foundation Model for Genomes, Phenotypes, and Images at Biobank Scale](http://arxiv.org/abs/2612.12226v1)
  <details><summary>📄 Abstract</summary>
  Precision medicine relies on integrating diverse patient data, including genetic variants, clinical phenotypes, and medical imaging, to inform personalized prevention, diagnosis, and treatment. However, learning general patient-level representations from these heterogeneous modalities remains challenging due to their high dimensionality and pervasive missingness. We propose Precision Medicine 1 (PM1), a multimodal foundation model that learns patient-level representations across genetic, clinica...
  </details>

- **2026-12-07** — Guowei Fu, Wenhao Rao, Zhengyezi Wang et al. — [AnchorFlowNet: Extreme Point Cloud Upsampling via Point-Anchored Completion and Distribution-Aware Flow Matching](http://arxiv.org/abs/2612.12213v1)
  <details><summary>📄 Abstract</summary>
  Most point cloud upsampling methods assume that sparse inputs retain reliable local neighborhoods. This assumption fails under long-range sensing, low-resolution scanning, and severe occlusion, where observations are scarce and locally corrupted. We study Extreme Point Cloud Upsampling (EPU), which aims to recover dense geometry from unreliable sparse anchors. We propose AnchorFlowNet, a two-stage framework that first reconstructs anchor-centered local support and then refines the resulting poin...
  </details>

- **2026-12-07** — Yi Liu — [Beyond Pooled Corruption Scores: A Frozen-Support Audit for Offline Reinforcement Learning](http://arxiv.org/abs/2612.12125v1)
  <details><summary>📄 Abstract</summary>
  Corruption-robust offline reinforcement learning is commonly evaluated by policy return or pooled corruption ranking. These summaries do not reveal where a method intervenes relative to behavior support. This matters because rare clean transitions provide state-action coverage, while corruption in dense regions can be easy to fit and receive little suppression. We introduce frozen-support auditing, a controlled protocol that estimates behavior support before corruption, holds the perturbation mu...
  </details>

- **2026-12-07** — Noura Aqeeli, Munib Mesinovic, Tingting Zhu — [A Comprehensive Framework for Understanding Generative AI Performance in Healthcare](http://arxiv.org/abs/2612.11987v1)
  <details><summary>📄 Abstract</summary>
  Existing approaches to evaluating clinical artificial intelligence (AI) largely focus on response accuracy on exam-style benchmarks, which often fail to capture the uncertainty and complexity inherent in real-world clinical decision-making. As a result, strong benchmark performance may not reliably translate into effective performance in realistic clinical scenarios. To address this limitation, we present ClinAudit, a modular, multidimensional auditing framework that evaluates generative AI acro...
  </details>

- **2026-12-07** —  WorldMind Team — [WorldTruth: Benchmarking Failure Fidelity in Robotic World Models](http://arxiv.org/abs/2612.11851v1)
  <details><summary>📄 Abstract</summary>
  Robotic world models simulate action consequences for planning and policy evaluation. When they simulate successful outcomes for failed robot actions, this success hallucination obscures risks and leads to overly optimistic policy assessments. To address this problem, we introduce a benchmark for evaluating whether world models faithfully simulate robot action failures. We propose a failure mode taxonomy comprising approach and localization failures, contact and grasping failures, motion and bim...
  </details>

- **2026-12-07** — Daehan Yoon, Chulhee Yun — [Transformers Can Learn Multiclass Classification In-Context: Isotropy Governs Generalization](http://arxiv.org/abs/2612.12209v1)
  <details><summary>📄 Abstract</summary>
  In-context learning plays a central role in transformer-based large language models, yet its theoretical understanding remains limited. In this work, we study multiclass in-context classification under more realistic settings, including anisotropic class centers and label imbalance, by introducing a spectral data generation framework that constructs class-center matrices with a prescribed singular spectrum. We first show that the isotropy of class-center vectors, as quantified by the stable rank...
  </details>

- **2026-12-07** — Shengding Liu, Bangguo Yu, Jie Ma et al. — [FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments](http://arxiv.org/abs/2612.12106v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent robotic systems offer a promising approach to search and rescue in indoor fires, yet their systematic design and evaluation remain challenging. Real-fire experiments are dangerous, expensive, and difficult to reproduce, while existing embodied navigation benchmarks primarily target single-agent tasks in static, hazard-free environments. To address this gap, we present FireNav, the first physics-grounded benchmark for cooperative multi-agent navigation in dynamic indoor fire environme...
  </details>

- **2026-12-07** — R. E. C. R. Rodrigues, H. A. Teixeira, M. A. Xavier et al. — [Composition-Driven Perpendicular Magnetic Anisotropy in Potentiostatically Electrodeposited $\mathrm{Co}_{1-x}\mathrm{Tb}_{x}$ Thin Films](http://arxiv.org/abs/2612.12002v1)
  <details><summary>📄 Abstract</summary>
  Electrodeposition offers a cost-effective and scalable pathway for synthesizing rare-earth--transition-metal (RE--TM) thin films with tailored magnetic properties. Here, we report a study on $\mathrm{Co}_{1-x}\mathrm{Tb}_{x}$ thin films electrodeposited on $\mathrm{Si(111)}$ under potentiostatic control ($-1.10\,\mathrm{V}$ to $-1.50\,\mathrm{V}$ vs.\ Ag/AgCl), spanning compositions from pure Co ($x=0$) up to $65\,\mathrm{at.\%}$ Tb ($x=0.65$). Grazing-incidence X-ray diffraction and cross-secti...
  </details>

- **2026-12-07** — Guozheng Sun, Lei Wang, Yanhao Wang et al. — [Quality-Aware HRRP Target Recognition Network for Multistatic Radar Systems](http://arxiv.org/abs/2612.11859v1)
  <details><summary>📄 Abstract</summary>
  Radar automatic target recognition (RATR) based on high-resolution range profile (HRRP) has attracted increasing attention for its ability to capture fine-grained structural features. However, in multistatic radar systems, heterogeneous operating conditions such as varying radar positions and nonideal factors like clutter and interference can lead to multi-view HRRPs with inconsistent imaging quality. Existing recognition methods are generally unable to perceive such quality variations, thereby ...
  </details>


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 15 papers

- **2026-12-09** — Lin Yao — [HyperLean: Learning to Extract and Compose from Multi-Corpus Lean 4 Proof Hypergraphs](http://arxiv.org/abs/2612.15368v1)
  <details><summary>📄 Abstract</summary>
  Newly open-sourced research-level Lean 4 formalizations from Google DeepMind, OpenAI, Anthropic, and Teorth move neural theorem proving beyond self-contained competition problems, yet raw repositories remain unstratified, partially tainted by unfinished proofs, and flattened into isolated files. We introduce HyperLean, a unified multi-corpus Lean 4 AND-OR proof hypergraph, stratified dataset index, and hypergraph-guided training framework spanning 72 repository builds (17.24M declarations and 16...
  </details>

- **2026-12-09** — Anna Gerchanovsky, Michael K. Reiter — [How blind is blind review? Evaluating techniques for deanonymizing reviews](http://arxiv.org/abs/2612.15282v1)
  <details><summary>📄 Abstract</summary>
  In this work, we perform authorship attribution on a dataset of paper reviews to reveal reviewer identities. We use a combination of analyzing citations in the review, review embeddings, and LLM queries in order to identify the true reviewer from a list of over 9,000 candidate reviewers in the NLP space. We are able to correctly identify the reviewer for up to 19.76% of reviews. Most steps of our method are entirely style-agnostic, instead revealing reviewer identities through the semantic conte...
  </details>

- **2026-12-09** — Johannes Gabriel Sindlinger, Nils Grünefeld, Anna Rogers et al. — [Separating Ambiguity from Ignorance: Explaining Data Influence by Uncertainty Reduction](http://arxiv.org/abs/2612.15174v1)
  <details><summary>📄 Abstract</summary>
  Data attribution quantifies the contribution of individual training examples to a model's predictions. We approach this problem from the angle of uncertainty reduction: we measure the influence of a training example on a query as the change in predictive uncertainty that its removal causes. We decompose this change into an epistemic part, reflecting how much the example informs the model about the structure of a problem, and an aleatoric part, reflecting how much it informs the model about ambig...
  </details>

- **2026-12-09** — Keunwoo Lim — [Attention and Saliency in AI Weather Forecasts for Multi-Regional Energy System Modeling](http://arxiv.org/abs/2612.14689v1)
  <details><summary>📄 Abstract</summary>
  Pretrained weather models such as WeatherNext 2 can be understood as generative graph transformers that sample ensembles for thousands of locations. We use these samples in a multi-regional energy system model that sets one operating reserve per region by stochastic optimization. For regionalization, we use attention rollout, a common summary of attention across layers, as a similarity graph between locations and partition it by spectral clustering. We then use decision-focused saliency, a gradi...
  </details>

- **2026-12-09** — Qibin Gu, Yunfeng Yan — [EXSM: A Compiled Physical Self-Model Framework for Embodied Foundation Models](http://arxiv.org/abs/2612.14455v1)
  <details><summary>📄 Abstract</summary>
  Generalist robot policies (VLAs and world-action models, WAMs) achieve broad semantic generalization yet rely on limited embodiment interfaces, such as per-robot indices, static URDF embeddings, or black-box adapters, that relearn mechanics from scratch, lose observability under stiff control, and conflate body changes with external forces. We present EXSM (Extended Self-Model), the first compiled physical self-model framework for embodied foundation models. EXSM compiles a typed, executable sel...
  </details>

- **2026-12-09** — Xingjian Zhang — [AuthorityKV: Preventing Authority Reversals in KV-Cache Compression](http://arxiv.org/abs/2612.14376v1)
  <details><summary>📄 Abstract</summary>
  KV-cache compression keeps the prompt tokens a scorer finds most recent or most salient and evicts the rest. But a prompt is not a flat list of tokens: system and developer instructions must override conflicting text from users, tools, and retrieved documents. We show that compression can silently break this order. In a compression-induced authority reversal, a model that follows the governing instruction with its full cache follows the conflicting, lower-authority instruction once the cache is ...
  </details>

- **2026-12-08** — Parag Paul, Saurabh Sarkar, Avinash Anand et al. — [Choosing the Second Check: Provenance-Guided Verification for AI Agents](http://arxiv.org/abs/2612.13974v1)
  <details><summary>📄 Abstract</summary>
  When standardizing on a single agent harness, system prompts, context rules, and tool sets become homogeneous, causing agents to share identical blind spots. This phenomenon of shared blindness severely undermines simple multi-agent verification panels, as checkers fail on the exact same edge cases as the primary generator. While prior work advocates for general harness diversity or uniform human expert allocation, we propose a dynamic alternative: provenance-guided verification path selection. ...
  </details>

- **2026-12-08** — Rafael Wagner, Elisabetta Girardi, Rudi B. P. Pietsch et al. — [Accelerating research through human-AI collaboration: A case study in quantum foundations](http://arxiv.org/abs/2612.13799v1)
  <details><summary>📄 Abstract</summary>
  Science is entering a new era, shaped by the interaction between researchers and artificial intelligence (AI) agents acting as assistants. This interaction opens new possibilities for scientific inquiry, as AI tools become increasingly capable of addressing complex research tasks. In mathematics and theoretical physics, this makes a particular resource more valuable than ever: well-motivated, comprehensive lists of open problems. When tractable, these problems can be solved collectively, at unpr...
  </details>

- **2026-12-08** — Jianhao Chen, Shiqin Wang, Haoyang Chen et al. — [MADE: Pre-Generation Auditing of Directional Exposure in Agent Memory](http://arxiv.org/abs/2612.12621v1)
  <details><summary>📄 Abstract</summary>
  Memory-augmented large language model agents place retrieved histories directly into the generation context. Existing retrieval and memory-security methods assess relevance or record eligibility, but leave the target-relative directional exposure of the exact selected memory pack uncharacterized. We introduce MADE (Memory Audit of Directional Exposure), a pre-generation auditing framework that separates relevance, declared targets, provenance, and rendering order while reporting complementary ve...
  </details>

- **2026-12-08** — Targol Bakhtiarvand, Jugal Kalita, Pamela Ventola† et al. — [Gaze as Images: Evaluating Frozen Vision-Language Encoders for Distinguishing Autism Subgroups by IQ](http://arxiv.org/abs/2612.12258v1)
  <details><summary>📄 Abstract</summary>
  Eye-tracking classifiers for autism are mostly trained on small datasets and can rely on recording site, age, and data quality rather than gaze. We ask whether frozen, language-aligned image encoders can represent rendered gaze across groups that differ in intellectual functioning, under an evaluation that exposes these shortcuts. Each trial's gaze was rendered as a heatmap and embedded with frozen encoders (Qwen2.5-VL-7B, CLIP ViT-L/14, DINOv2, ResNet-50); a linear probe separated typically dev...
  </details>

- **2026-12-08** — Naren Akash, Ratna Kumar Natta, Shriti Raj et al. — [Ambient Scribing as a Contrast Agent for Clinical Documentation](http://arxiv.org/abs/2612.13360v1)
  <details><summary>📄 Abstract</summary>
  AI ambient scribes transcribe the conversation between physician and patient and generate a clinical note from it. Most studies of these systems come from the United States and Europe and focus on the generated note. We investigate how an ambient scribe becomes part of the clinical documentation process in a setting with high patient volumes, multilingual and code-mixed consultations, and partly handwritten records, conditions found in many hospitals in the Global South. We developed an ambient ...
  </details>

- **2026-12-08** — Tianlin Zhang, Pei Quan — [Who Translated the Buddha's Word? TripitakaBench: Attributing, Dating, and Classifying a Millennium of Chinese Sutras](http://arxiv.org/abs/2612.12664v1)
  <details><summary>📄 Abstract</summary>
  Chinese Buddhist scriptures preserve centuries of cross-cultural translation, but digitization alone does not provide a controlled basis for natural language processing (NLP) evaluation. We introduce TripitakaBench, a unified benchmark of 5,413 paragraphs from 1,010 sutras of the Taisho canon for translator attribution, period classification, and canonical-division classification. Labels are derived from historical colophons and catalogue records. We filter label-bearing passage, group overlappi...
  </details>

- **2026-12-08** — Hongan Li, Guoqing Xia, Lipeng Ma et al. — [Beyond Correctness: Learning from Evolving Analyses for Multi-Agent Failure Attribution](http://arxiv.org/abs/2612.12514v1)
  <details><summary>📄 Abstract</summary>
  In multi-agent systems using large language models (LLMs), errors can propagate between agents, making the responsible agent and decisive error step harder to identify. Existing approaches include direct LLM analysis and agentic investigation. Direct analysis may overlook execution context, while agentic investigation needs failure-specific knowledge to select and interpret evidence. To meet this need, experiential learning can derive guidance from past investigations. However, applying it to fa...
  </details>

- **2026-12-08** — Jiaxi Li, Huaqin Zhao, Zhisheng Qi et al. — [Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution](http://arxiv.org/abs/2612.12383v1)
  <details><summary>📄 Abstract</summary>
  Self-evolving large language model (LLM) agents can improve across tasks by reusing lessons from past executions. Successful trajectories reveal reusable behaviors, while failures expose weaknesses in skills and action choices. However, existing approaches primarily distill successful trajectories or analyze failures holistically, without tracing errors to their root causes or examining how they propagate across execution steps, which limits targeted skill refinement and obtaining fine-grained f...
  </details>

- **2026-12-07** — Bodong Bi, Nuo Chen, Hongyu Xu et al. — [AGT: Amodal 4D Reconstruction from Obstructed Driving Videos](http://arxiv.org/abs/2612.12136v1)
  <details><summary>📄 Abstract</summary>
  With the recent advancement of 4D Gaussian Splatting (4DGS) reconstruction, autonomous driving policies are increasingly trained and evaluated in reconstructed simulation worlds. However, these reconstructions rely on clean, curated data from dedicated autonomous driving datasets, which limits their scale. In-the-wild driving videos are abundant on the web, but they carry no annotations and are obstructed by occluders, reflections and watermarks. To bridge this gap, we present Amodal Gaussian Tr...
  </details>


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 2 papers

- **2026-12-09** — Avinash Goutham Aluguvelly — [Coding Agents Can Hide and Restore Facts in Model Weights](http://arxiv.org/abs/2612.15395v1)
  <details><summary>📄 Abstract</summary>
  Coding agents can now edit a language model's weights directly. We show that one such agent can hide facts in a small fine-tuned model without any gradient training, and that a second agent, given only the edited weights, can usually restore them. The first agent makes a model (Qwen, Llama or Gemma, about 1B parameters) stop answering ten of the hundred invented facts it was trained on, using a limited budget of forward passes to check its work. The second agent receives the edited checkpoint an...
  </details>

- **2026-12-08** — Kaichi Zou, Liang Liu, Zhu Meng et al. — [SORU: Decoupled-Subtraction Unlearning for Text Sequences in Post-Activation Space](http://arxiv.org/abs/2612.12945v1)
  <details><summary>📄 Abstract</summary>
  Machine unlearning aims to reduce the influence of specified training data on a trained model without retraining it from scratch. In text-sequence unlearning, directly optimizing the forget objective can degrade performance on general tasks, particularly when multiple sequences are processed in a single pass. SORU (Subspace Orthogonal Reorganization Unlearning) is introduced as a parameter-efficient framework that extends Task Arithmetic (TA) from fixed weight-space subtraction to adaptive decou...
  </details>


### 📂 benchmark
*安全评测与基准 / Safety Benchmarks & Evaluation* — 1 papers

- **2026-12-07** — Jaeyoun Choi, H M Sabbir Ahmad, Mingxin Yu et al. — [Rehearse, Then Act: Safe, Constrained Long-Horizon Manipulation with a Digital Twin](http://arxiv.org/abs/2612.12095v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon manipulation under spatial and temporal constraints is challenging because early actions change what later actions can do: a placement that is feasible now can leave too little space or time for the steps that follow. Vision-language models (VLMs) can write robot programs from instructions but rarely anticipate these consequences. We introduce long-horizon tasks with spatial and temporal constraints, in which a state-of-the-art VLM's initial programs often fail. We address this with...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 6 papers

- **2026-12-09** — Tahereh Hasani — [Cybersecurity Resilience and Inclusive Growth in Women-Led SMEs: The Roles of AI Adoption and Digital Social Innovation](http://arxiv.org/abs/2612.15436v1)
  <details><summary>📄 Abstract</summary>
  This study examines how women-led small and medium-sized enterprises (SMEs) translate digital investments into inclusive firm performance, focusing on cybersecurity resilience and the moderating roles of institutional support and digital culture. Drawing on dynamic capabilities theory, the study proposes a moderated-mediation framework linking artificial intelligence (AI) adoption and digital social innovation (DSI) to inclusive growth. The analysis uses 158 survey responses from owners or co-ow...
  </details>

- **2026-12-09** — Yu Fu, Mohana Kannan Ravikumar, Tanishq Singh Rathore et al. — [Artisan3D: Reconstructing 3D Indoor Scenes with Agents that Disambiguate Geometry, Materials, and Lighting](http://arxiv.org/abs/2612.14445v1)
  <details><summary>📄 Abstract</summary>
  Reconstructing a 3D scene from sparse views is ill-posed. Geometry, materials, and lighting jointly explain each pixel. Inverse rendering methods resolve this ambiguity with a prior fixed in the method. However, a fixed prior fails when two regions look alike in the images but need different interpretations. Agents built on vision-language models can make such case-by-case decisions. Yet recent agentic reconstruction systems either run them inside a stage-based workflow, which limits them to the...
  </details>

- **2026-12-08** — Shenbagaraj Kannapiran, Junmin Liu, Ian Miller et al. — [Learn from Color, Deploy without it: Open-Vocabulary LiDAR Segmentation across Sensors](http://arxiv.org/abs/2612.14063v1)
  <details><summary>📄 Abstract</summary>
  Recent color LiDAR releases record appearance alongside 3D measurements, opening a path to automatic segmentation supervision that can benefit sensors without color capability. We use visual foundation models to generate semantic pseudo-labels, independent query masks, and language-aligned region features from these recordings, then distill both forms of supervision into a text-queryable LiDAR network. To accommodate differences in sensor sampling, a residual angular canonicalizer maps calibrate...
  </details>

- **2026-12-08** — Kazunori Ueda — [Hierarchical Port Hypergraphs: Two Decades Toward a Unifying Structure for Declarative Languages](http://arxiv.org/abs/2612.13324v1)
  <details><summary>📄 Abstract</summary>
  Declarative languages exhibit diverse data and control structures, ranging from higher-order terms to communicating concurrent processes. This paper describes our two-decade effort toward a "unifying structure" that allows us to express these diverse structures through graphs and graph rewriting as a common computational foundation.   The proposed framework is called LMNtal (pronounced "elemental"), a computational model and a concrete language, based on graph rewriting, designed to integrate id...
  </details>

- **2026-12-08** — Swaroop Panda — [Out of One, Many? A Logistic Regression Passes the Same Test](http://arxiv.org/abs/2612.12946v1)
  <details><summary>📄 Abstract</summary>
  Argyle et al. (2023) showed that GPT-3, conditioned on the backstories of real survey respondents, reproduces the pattern of associations in the American National Election Studies, and called this property algorithmic fidelity. Their evidence underpins the use of LLM "silicon samples" across the social sciences. We re-analyse their public replication data without running any language model. First, we reproduce their published results. Second, a multinomial logistic regression that samples from i...
  </details>

- **2026-12-07** — Anagh Pandya, Anirban Samaddar, Aidan Simpson et al. — [Faithful Reconstruction of Spectral Line Features in Neural Codecs for Astronomical Foundation Models](http://arxiv.org/abs/2612.12055v1)
  <details><summary>📄 Abstract</summary>
  Autoencoders that compress astronomical spectra into compact latent tokens are a key building block for multimodal foundation models. Still, standard reconstruction objectives tend to smooth over the narrow emission lines that carry most of the information about the underlying physics. In this study, we show that quantization in state-of-the-art convolutional spectrum autoencoders worsens emission line reconstruction. We propose architectures trained with an inverse-variance-weighted Gaussian li...
  </details>


### 📂 other
*其他安全相关 / Other Security-Related* — 207 papers

- **2026-12-09** — Avinash Kumar Singh, Shikhar Dave. Bhaskarjit Sarmah, Stefano Pasquali — [FINCH 2.0: Knowing When Not to Answer in Conversational Financial Text-to-SQL](http://arxiv.org/abs/2612.14463v1)
  <details><summary>📄 Abstract</summary>
  Large language models perform well on single-turn text-to-SQL but degrade on multi-turn, ambiguous, or analytically complex questions. Existing benchmarks test these capabilities separately, and none combines a per-turn decision to answer, ask for clarification, or refuse with compound queries and adversarial variants of the same turns. We address this gap in finance. A seeded planner fixes each conversation's structure over 43 protocols in six series before an LLM writes any text, yielding FINC...
  </details>

- **2026-12-09** — Jinhao Chen, Xinyu Li, Qinyi Jiang et al. — [CATCH: Counterfactual Assessment of Trajectory Context Handling for Long-Horizon Agents](http://arxiv.org/abs/2612.15367v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon agents must decide what to retain before they know which parts of an evolving trajectory will matter. Existing long-context and memory evaluations often reveal the query during evidence selection or score only the final outcome, making it difficult to distinguish state unavailability, failed readout, and incorrect state-to-action execution. We introduce CATCH (Counterfactual Assessment of Trajectory Context Handling), an access-aware benchmark that tests whether a context-management...
  </details>

- **2026-12-09** — Jiaji Deng, Hao Chen, Yue Wu et al. — [Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work](http://arxiv.org/abs/2612.15352v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly deployed as robot-use agents that directly control physical robots. However, most existing embodied benchmarks evaluate only isolated tasks, neglecting continual human interaction, persistent physical state, and cross-day self-improvement.   To address this gap, we introduce Robot Daily Exam (RDE), a benchmark in which an agent works 10 consecutive workdays in each of six realistic workplaces: Home, Office, Hospital, Library, Restaurant, and Supermar...
  </details>

- **2026-12-09** — Jianjie Fang, Xin Zhang, Peizhi Tang et al. — [WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction](http://arxiv.org/abs/2612.15307v1)
  <details><summary>📄 Abstract</summary>
  Turning a real-world observation or user instruction into a persistent interactive world requires unifying spatial structure, physical causality, continuous editing, and real-time photorealistic synthesis around one evolving state. We introduce WorldScape 3.0, a reality-grounded agentic world modeling framework built upon an executable, versioned, and extensible white-box scene representation, offering four core capabilities: (1) Open-ended agentic world construction: from a single photo, monocu...
  </details>

- **2026-12-09** — Hanyang Yu, Haitao Lin, Qijin She et al. — [Steer-S1: Scaling World-Action Models via Steerability Pretraining](http://arxiv.org/abs/2612.15277v1)
  <details><summary>📄 Abstract</summary>
  Robotic manipulation requires both task-level reasoning and precise, efficient action execution. Vision-language models (VLMs) provide strong task understanding and long-horizon reasoning, but using them for direct robot control is costly and imprecise. World-action models (WAMs) and vision-language-action models (VLAs) execute manipulation efficiently through learned action priors, yet struggle to generalize to novel tasks. We introduce Steer-S1, a steerable WAM that combines these strengths by...
  </details>

- **2026-12-09** — Upamanyu Sharma, Joseph Tassarotti, M. Frans Kaashoek et al. — [Verifying Distributed Systems with Self-Checking Workloads](http://arxiv.org/abs/2612.15270v1)
  <details><summary>📄 Abstract</summary>
  Formal verification can establish the correctness of a distributed system across all executions, including concurrency, crashes, and network failures. While modern LLMs can write formal proofs with little human effort, formulating the right top-level theorems for complex systems remains challenging. We propose formulating correctness theorems for distributed systems using self-checking workloads (SCWs): executable programs that drive a system with client operations and assert end-to-end correctn...
  </details>

- **2026-12-09** — Gary Hahn, Samuel Hildebrand, Patience Yockey et al. — [OTKnow: Measuring Closed-Book Factual Knowledge of Operational Technology Devices in LLMs](http://arxiv.org/abs/2612.15217v1)
  <details><summary>📄 Abstract</summary>
  Before LLM-based agents can safely operate and configure operational technology (OT) devices, we need to measure their baseline knowledge about those devices from their training data alone. Existing benchmarks use closely related methodology or apply to a similar domain, but none of those reviewed combine closed-book recall of actionable OT device facts (settings, commands, point maps) with an oracle-RAG control condition. This study presents the OTKnow benchmark, consisting of 486 questions sou...
  </details>

- **2026-12-09** — Zhuoru Ma, Jiahao Zhang, Chuijing Zeng et al. — [Dynamic-USP: Breaking the EP-Aware Compute-Memory-Communication Impossibility in Variable-Length Multimodal DiT Training](http://arxiv.org/abs/2612.15211v1)
  <details><summary>📄 Abstract</summary>
  Variable-length multimodal Diffusion Transformer (DiT) training has no single notion of "sample size." Joint sequence lengths in one step span over an order of magnitude across resolutions, frame counts, and modality mixes. Quadratic FlashAttention, subset-routed Mixture-of-Experts (MoE) compute, per-tier piecewise activation memory, and the Ulysses-to-Ring shift in 2D Unified Sequence Parallelism (USP) form a three-way trade-off among equal rank time, bounded memory, and lean communication that...
  </details>

- **2026-12-09** — Jianyu Wang, Qian Ye, Xinlin Wang et al. — [Genius-Holo: Unified Robot Learning with Semantic World Prediction](http://arxiv.org/abs/2612.15208v1)
  <details><summary>📄 Abstract</summary>
  World-action models (WAMs) enhance dynamics modeling in robotic policies by predicting physical world changes. However, their visual prediction representations struggle to balance physical fidelity with action relevance. Moreover, existing WAMs encode task semantics and given actions through separate conditioning pathways. Their understanding module remains isolated from prediction and control objectives, which decouples task semantics from action-induced state changes. We propose Genius-Holo, a...
  </details>

- **2026-12-09** — Haoxuan Li, Ziya Erkoç, Sebastian Schwarz et al. — [AgentReconArena: Benchmarking VLM Agents on 3D Reconstruction](http://arxiv.org/abs/2612.15179v1)
  <details><summary>📄 Abstract</summary>
  Vision-language model (VLM) agents have recently been applied to 3D reconstruction. Instead of a point cloud or a radiance field, they produce structured scenes of separate, editable objects, enabling applications in content creation, digital twins, simulation, and robotics. Existing evaluations use synthetic environments or isolated objects and assess only one or two aspects, typically the rendered appearance or the geometry error, whereas a usable reconstruction must also be correct in other a...
  </details>

- **2026-12-09** — Tiancheng Hu, Zijing Xu, Yilong Luo et al. — [Poppins: Why Move So Many Bytes? Accelerating Serverless LLM Cold Starts with Lossless Compressio](http://arxiv.org/abs/2612.15109v1)
  <details><summary>📄 Abstract</summary>
  Serverless LLM serving has become a popular, cost-efficient cloud paradigm in recent years. However, growing model sizes make cold starts increasingly slow due to a prolonged weight-loading phase capped by physical I/O bandwidths. We observe that LLM weights achieve substantial size reduction under modern lossless compression, while high-throughput GPU decompression turns fewer transferred bytes directly into faster weight loading. Based on this insight, we present Poppins, the first serverless ...
  </details>

- **2026-12-09** — Yuntian Chen, Tianpei Lu, Jingjuan Yu et al. — [When Do Activation Lookups Accelerate Verifiable Inference?](http://arxiv.org/abs/2612.15055v1)
  <details><summary>📄 Abstract</summary>
  An activation lookup can slow down a verifiable transformer when constructing its address or retrying an out-of-range request, outweighing the saved arithmetic. We fuse projection rescaling with address generation, pair exact lookups with finite-sample document-level risk calibration, and isolate three costs in full proofs: address certification, document-level fallback and tensor padding. On in-domain vectors of 32,768 GPT-Neo activations, an exact GELU lookup that derives and certifies its add...
  </details>

- **2026-12-09** — Shuochen Liu, Na Luo, Yuhao Chen et al. — [OPSDM: On-policy self-distillation for personalized agent memory via dual-perspective supervision](http://arxiv.org/abs/2612.14993v1)
  <details><summary>📄 Abstract</summary>
  Personalized agents are designed to support users over extended horizons by maintaining coherent memories of user preferences and behaviors that align with users' evolving goals. Existing learning-based approaches predominantly cast memory management as a long-horizon reinforcement learning (RL) problem driven by sparse terminal rewards. However, trajectory-level feedback suffers from severe temporal credit assignment across dozens of dialogue chunks, provides insufficient fine-grained operation...
  </details>

- **2026-12-09** — Shuhuai Zhang, Jeremy Song, Miles Mi — [OpenFrogNano: Training 4B Coding Agents via Loop RL](http://arxiv.org/abs/2612.14924v1)
  <details><summary>📄 Abstract</summary>
  We present OpenFrogNano, an open-source 4B coding agent trained through three rounds of reinforcement learning (RL) from the post-trained Qwen/Qwen3.5-4B checkpoint, without additional supervised fine-tuning or teacher trajectory distillation. The release includes three successive model checkpoints, 794 repository-grounded Python tasks, the TaskPilot task synthesis pipeline, and our adaptations to the open-source Molt-RL training framework. Training alternates online difficulty-calibrated task s...
  </details>

- **2026-12-09** — Tianyu Huang, Haowei Li, Kaikai Pang et al. — [CzurDoc: A Two-Stage Multitask Pipeline for Document Rectification and Mode-Conditioned Enhancement](http://arxiv.org/abs/2612.14922v1)
  <details><summary>📄 Abstract</summary>
  CzurDoc is a two-stage multitask, multimode system for document preprocessing, designed to assist downstream optical character recognition (OCR) and provide page images for reading and retention. DocPriorNet jointly predicts inverse UV coordinates, illumination, finger segmentation masks and image-level appearance classes from 512x512 inputs. A common coordinate transform aligns these priors with RGB sampled from the original image. CMUNet combines shared low-level processing, mode conditioning ...
  </details>

- **2026-12-09** — Yixin Wu, Haipeng Li, Jin Ning — [Scaling Latent Width: Dynamic-Width Looped Transformers for Non-Monotonic Constraint Satisfaction](http://arxiv.org/abs/2612.14915v1)
  <details><summary>📄 Abstract</summary>
  Scaling test-time computation in Transformers has focused on two primary axes: lengthening explicit textual Chain-of-Thought (CoT) trajectories and deepening single-track latent recurrence in Looped Transformers. We investigate an orthogonal third axis - latent width - via the Dynamic-Width Looped Block (DWLB), an architecture that evolves K spatially isolated parallel hypothesis slots [B,K,L,D] under shared weights, coordinates them through a lightweight cross-slot attention workspace, and coll...
  </details>

- **2026-12-09** — Haoxu Wang, Ming-Chu Yang, Feng-Feng Wei et al. — [ACES: Adaptive Cooperative Coevolution via Search Decomposition for Multi-Agent Reinforcement Learning](http://arxiv.org/abs/2612.14874v1)
  <details><summary>📄 Abstract</summary>
  Integrating multi-agent reinforcement learning (MARL) with evolutionary algorithms (EAs) offers a promising approach to cooperative policy optimization. However, existing methods maintain a fixed full-team search scope throughout training, failing to leverage the value estimates from MARL to organize evolutionary search and overlooking nonuniform coupling among agent policies. This fixed setup entangles weakly coupled policies in redundant joint optimization, exacerbating evolutionary search ine...
  </details>

- **2026-12-09** — Silvia Alonzo — [A Human in the Loop LLM Expert Pipeline for Formulating Operations Research Problems](http://arxiv.org/abs/2612.14832v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) can now automate part of the formulation of Operations Research problems, but a structural limitation remains: a plausible, executable output does not guarantee that the mathematical model represents the original problem. We design and evaluate a hybrid LLM-expert pipeline that treats human time as a quantity to be minimized at a given level of accuracy, rather than as an implicit variable. The framework organizes the process into five stages (text enrichment, modeli...
  </details>

- **2026-12-09** — Yuanhe Guo, Yunkai Ji, Ninghao Lu et al. — [LoRA Scope: Semantic Change Probing for LoRA Search and Evaluation](http://arxiv.org/abs/2612.14821v1)
  <details><summary>📄 Abstract</summary>
  The rapid growth of LoRA adapters for text-to-image diffusion models has made them difficult to understand, evaluate, and search beyond thumbnails and accompanying documentation. We introduce LoRA Scope, a framework that represents each LoRA by what it changes: the CLIP-space difference between matched base and LoRA-adapted generations. It connects three complementary components via diagnostic prompts and generated images. LoUPE (LoRA Understanding through Prompt Exploration) constructs adapter-...
  </details>

- **2026-12-09** — Tailia Malloy, Tegawendé F. Bissyandé — [From Software Engineer to Vibe Coder: How LLMs are Redefining Computer Programming](http://arxiv.org/abs/2612.14747v1)
  <details><summary>📄 Abstract</summary>
  This perspective article reframes computer programming in response to multi-modal large language model (MLLM) coding agents. Past definitions of the programmer emphasized analytical reasoning, pattern recognition, and logical understanding, and these definitions shaped how software engineers are educated and how teams organize their work. Earlier shifts in software engineering, such as the move from machine code to high-level languages, changed which skills were valued, but they did not displace...
  </details>

- **2026-12-09** — Kun Xiang, Yina Zhuang, Terry Jingchen Zhang et al. — [SeeWorld: From Solving Physics to Seeing Physics](http://arxiv.org/abs/2612.14728v1)
  <details><summary>📄 Abstract</summary>
  We introduce SeeWorld, a benchmark for assessing how physical reasoning transfer across problem on-paper, simulated and real-world videos using 551 physically aligned problem triplets, each comprising a physics question on paper, a video of generated 3D simulation, and a real-world video recorded in our laboratory. Within each triplet, these 3 questions are based on exactly the same physical scenario. Our evaluation of frontier VLMs reveals that their strong performance on paper does not carry o...
  </details>

- **2026-12-09** — Min-Ruei Lin — [Characterization of Riemannian metrics via positive unit spheres of $C^\infty(M)$](http://arxiv.org/abs/2612.14687v1)
  <details><summary>📄 Abstract</summary>
  For each nonempty closed Riemannian manifold $M$ and $\mathbb F\in\{\mathbb R,\mathbb C\}$, we equip $C^\infty(M,\mathbb F)$ with a Fréchet metric defined as the maximum of the uniform distance and a weighted supremum of bounded transforms of cumulative covariant-derivative norms, using a positive null sequence of weights. For common weights bounded above by $1/2$, every surjective isometry between the positive spheres is induced by a unique Riemannian isometry and extends uniquely to an $\mathb...
  </details>

- **2026-12-09** — Chen He, Ping Hu, Lei Wang et al. — [VEC-TTA: Visual-Evidence-Calibrated Test-Time Adaptation for Compact Multimodal Language Models](http://arxiv.org/abs/2612.14657v1)
  <details><summary>📄 Abstract</summary>
  Test-time computation provides an opportunity to improve multimodal large language models (MLLMs) beyond their pretrained capabilities. However, reinforcing model predictions does not ensure that the resulting answers are driven by query-relevant visual evidence. Models can favor answers elicited without visual evidence even when the original image is present, and retain original answers after critical visual evidence is altered. To address these limitations, we propose Visual Evidence Calibrate...
  </details>

- **2026-12-09** — Jiajie Jin, Shihong Yi, Zhuohui Sheng et al. — [Scaling Trajectory Evolution for Long-Horizon Search Agents](http://arxiv.org/abs/2612.14636v1)
  <details><summary>📄 Abstract</summary>
  Large language models increasingly act as long-horizon search agents that gather evidence and coordinate tool use over many interaction turns. Training these agents relies on high-quality interaction trajectories, commonly synthesized through rejection sampling fine-tuning (RFT). Standard RFT generates and filters complete rollouts independently, repeatedly acquiring overlapping information without reusing intermediate progress to explore alternative decisions. We propose Graph-based Rejection S...
  </details>

- **2026-12-09** — Dongliang Huang, Junwei Feng, Jiahao Zhang et al. — [WattDelta: Power-Aware Speedup Prediction for GPU Kernels and Schedules](http://arxiv.org/abs/2612.14635v1)
  <details><summary>📄 Abstract</summary>
  Operator-level engineering for large-scale machine learning (ML)--custom kernels, epilogue fusions, and fine-grained scheduling--still relies almost entirely on isolated microbenchmarks that treat kernel timings as independent and additive. On modern datacenter GPUs operating against a binding board power limit, however, on-board firmware periodically adjusts core frequency from recent board power, coupling neighboring operators through a single shared power budget. This power wall overturns thr...
  </details>

- **2026-12-09** — Or Greenberg, Michael Green, Eran Kishon et al. — [Rig Attention: Training-Free Multi-Camera Video Generation](http://arxiv.org/abs/2612.14551v1)
  <details><summary>📄 Abstract</summary>
  Text-to-video diffusion models have no notion of a multi-camera rig: separate runs from one prompt yield unrelated scenes. Training-free methods trade cross-view consistency for per-view quality: panorama methods join the views at low per-view quality under one global condition, while overlap-editing methods align only the pixels that cameras share. Shared attention across cameras, the standard training-free alternative, fails on RoPE-based video transformers: every camera uses the same position...
  </details>

- **2026-12-09** — Zhiqian Yang, Bowen Wang, Junhao Chen et al. — [Score Frames, Select Tokens: Question-Weighted Cross-Frame Token Coverage for Video Large Language Models](http://arxiv.org/abs/2612.14545v1)
  <details><summary>📄 Abstract</summary>
  Training-free visual token compression enables efficient video understanding with large language models (LLMs) by reducing the number of visual tokens processed by the LLM. Existing question-aware methods typically operate at either the token level, scoring and selecting individual tokens, or the frame level, allocating token budgets or selecting entire frames based on frame-level relevance. In this work, we show that frames are better suited for relevance scoring, while tokens are better suited...
  </details>

- **2026-12-09** — Yuhang Zhou, Xiaoran Liu, Xiaoying Zhang et al. — [Wireless World Model Toward AI-Native Air Interfaces: A Multimodal Foundation Model forGeneralizable Physical-Layer Intelligence](http://arxiv.org/abs/2612.14476v1)
  <details><summary>📄 Abstract</summary>
  Existing data-driven physical-layer methods often show limited generalization across different scenarios. Most primarily learn the statistical dependencies present in channel state information (CSI) and cannot explicitly model how user mobility through the propagation geometry drives channel dynamics. This paper presents the Wireless World Model (WWM), a multimodal foundation model that jointly encodes CSI, user trajectories, and point clouds. The WWM combines a multimodal mixture-of-experts (MM...
  </details>

- **2026-12-09** — Yecong Wan, Fan Li, Mingwen Shao et al. — [NaviCraft: Scaling Generalizable 3D Scene Editing in Native 3D Latent Space](http://arxiv.org/abs/2612.14469v1)
  <details><summary>📄 Abstract</summary>
  In this work, we propose \textbf{NaviCraft}, a generalizable 3D scene editing framework that performs direct scene manipulation in the native 3D latent space. In contrast to existing approaches that typically rely on images or videos as intermediate representations, making it inherently difficult to preserve consistency across viewpoints, NaviCraft operates directly on the underlying 3D representation, enabling more coherent editing with improved instruction fidelity and geometric consistency. I...
  </details>

- **2026-12-09** — Yifei Zhu, Mingyi Shi, Yangyang Cai et al. — [Decoupling Preconditioning from Prioritization: Covariance-Aligned Flow Matching for Representation Autoencoders](http://arxiv.org/abs/2612.14441v1)
  <details><summary>📄 Abstract</summary>
  Representation autoencoders (RAEs) expose diffusion models to semantically rich but strongly anisotropic latents. We show that the linear shaping transforms applied to such latents act twice: they set the coordinate preconditioning the network trains under, and they set the metric that prioritizes its prediction errors. Every constant positive-definite metric preserves the population-optimal velocity field; finite models learn its metric-weighted projection, at rates set by learnability times me...
  </details>

- **2026-12-09** — Zhuohang Bian, Xuxiao Yang, Zhuoran Li et al. — [TimelyRT: Compiling LLM Serving Engines with Explicit Time](http://arxiv.org/abs/2612.14413v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) serving performance depends jointly on model architecture, inference method, and hardware. General-purpose frameworks split a host scheduler from a model runner behind a fixed boundary, adding cross-layer porting effort, hybrid-state waste, and GPU resource conflicts. Stateless graph compilers and kernel languages optimize only within single steps or individual kernels, leaving state lifecycles and cross-stream timing in handwritten host code.   We present TimelyRT, a ...
  </details>

- **2026-12-09** — Tsz-To Wong, Tao-Ting Chen, Shyang-En Weng et al. — [Annotation-Grounded Evaluation of Self-Generated Text Effects in Closed-Loop Streaming Video LLMs](http://arxiv.org/abs/2612.14412v1)
  <details><summary>📄 Abstract</summary>
  Streaming video LLMs can retain earlier generated text in the running context, allowing previous outputs to influence responses to new visual evidence. Existing evaluations do not isolate this dependence: supplied-history settings omit self-generated context, while end-to-end streaming scores combine visual processing with retained-output effects. We introduce an annotation-grounded protocol for evaluating closed-loop generation against human-annotated step timelines. In-loop probing reads curre...
  </details>

- **2026-12-09** — Alexander Karpekov, Sourish Gunesh Dhekane, Mengyu Yang et al. — [Talking to Your Home's Data: Label-Free Question Answering over Ambient Sensor Data with HomeAsk](http://arxiv.org/abs/2612.14346v1)
  <details><summary>📄 Abstract</summary>
  Residents of instrumented homes and their caregivers often need insight into behavior that goes beyond discrete activity labels, such as whether meals are regular, whether nights are disrupted, or whether a routine has changed over months. Ambient sensors capture these behaviors continuously and unobtrusively, but traditional human activity recognition maps sensor data to closed label sets, and existing question-answering approaches largely target wearables or assume that every question can be a...
  </details>

- **2026-12-09** — Yuanda Xu, Hejian Sang, Baiyang Dai — [Closed-Upper-Half-Plane Mode Stability for the Linearized Einstein--Maxwell Equations on Subextremal Kerr--Newman Black Holes](http://arxiv.org/abs/2612.14297v1)
  <details><summary>📄 Abstract</summary>
  We study linear mode stability of the Einstein--Maxwell equations on a subextremal charged Kerr--Newman black hole exterior ($M>0$, $Q\neq 0$, $a^2+Q^2<M^2$). Recently, Hintz \cite{H} separated the coupled $(\pm 2,\pm 1)$ gravitational--electromagnetic spin systems in Chandrasekhar's phantom gauge and proved that all outgoing solutions vanish on the real frequency axis $ω\in\R$.   We supply three remaining analytic ingredients. First, we exclude outgoing solutions of the coupled spin systems in ...
  </details>

- **2026-12-09** — Yinuo Ge, Yifan Liu, Wei Shan et al. — [SLA-TriMix: A RoboSynChallenge Technical Report](http://arxiv.org/abs/2612.14281v1)
  <details><summary>📄 Abstract</summary>
  Synthetic demonstrations offer a scalable complement to scarce real-robot data, but limited spatial coverage and discrepancies between simulated and real execution can constrain their effectiveness. We present SLA-TriMix, a data generation and policy training pipeline for bimanual manipulation in RoboSynChallenge. Using 565 curated real-robot demonstrations as references, we align simulator control, camera configurations, and expert behaviors with real execution to cross the sim2real gap. We com...
  </details>

- **2026-12-09** — Yongqiang Chen, Peiwei Chang, Yuelan Cheng et al. — [Target-Conditioned Spatial Audio Reasoning in Multi-Event Scenes](http://arxiv.org/abs/2612.14905v1)
  <details><summary>📄 Abstract</summary>
  Large audio-language models (LALMs) have advanced rapidly in semantic audio understanding, but still struggle to reason about the spatial properties of queried sound events under interference, especially in multi-event binaural mixtures. Acoustic scenes often contain a variable number of interfering events, making full-scene decomposition difficult. We therefore study target-conditioned spatial audio reasoning, where a model extracts spatial evidence for a specified event while ignoring competin...
  </details>

- **2026-12-09** — Weimin Ouyang, Jixian Wu, Ziyi Wang et al. — [RoboExam: A Shared-Task Benchmark for Robotic Components and Systems](http://arxiv.org/abs/2612.15228v1)
  <details><summary>📄 Abstract</summary>
  Robotic agents increasingly integrate vision-language reasoning, action-outcome prediction, and robot control into interactive control loops. However, vision-language models (VLMs), action-conditioned world models (ACWMs), and robot policies are typically evaluated on separate benchmarks with different tasks and conditions. This makes it difficult to compare their task-specific strengths and trace how component outputs inform execution. We therefore introduce RoboExam, a benchmark and evaluation...
  </details>

- **2026-12-09** — Fabian Schmeisser, Nauman Riaz, Khola Naseem et al. — [From Diagnosis to Repair: An Empirical Study of Weight-Space Programming](http://arxiv.org/abs/2612.14947v1)
  <details><summary>📄 Abstract</summary>
  Weight-space programming (WSP) involves the direct manipulation of neural network parameters, with large language models (LLMs) offering new possibilities for automating this process. In this work, we investigate the capabilities of current LLMs to repair neural networks without gradient-based training. We evaluate GPT-6 Astra and three open-weight LLMs on MNIST and Fashion-MNIST classifiers with deliberately introduced parameter faults and training-induced deficiencies, varying the information ...
  </details>

- **2026-12-09** — Yu-Yang Qian, Xinghao Xie, Yuanbo Yang et al. — [SpecRUA: Speculative Robot-Use Agents](http://arxiv.org/abs/2612.14929v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents (RUAs) have emerged as a promising paradigm for robotic manipulation, where a large language model (LLM) operates a robot through a multi-turn loop of reasoning, tool calls, and actions. However, a critical issue of RUAs is the high end-to-end latency, since each action requires multiple rounds of reasoning and tool calls. Speculation is a natural way to reduce such latency and improve efficiency, but it is challenging to extend existing speculation from digital agents to the ph...
  </details>

- **2026-12-09** — Hengtao Wu, Zhanxun Liu, Ningkai Wu et al. — [X-Live: Concurrent Speaking and Acting in Real-Time Voice Agents](http://arxiv.org/abs/2612.14829v1)
  <details><summary>📄 Abstract</summary>
  Real-time voice agents are evolving from pure conversation to performing tasks for users during interaction, making it essential to sustain natural dialogue while long-running tasks execute. Recent frontend-backend dual-agent architectures separate real-time conversation from backend execution, yet the frontend model still handles speaking and acting within a single generation stream, causing mutual interference. We present X-Live, a full-duplex voice agent system for real-time conversation and ...
  </details>

- **2026-12-09** — Zirui Li, Zhiqi Mao, Kuiyu Chen et al. — [Loss Goes Down, the Robot Picks the Wrong Bowl: Embodied Priors Make Coding Agents Lifelong Robot Learners](http://arxiv.org/abs/2612.14682v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) policies must keep learning after deployment, yet continual fine-tuning erases skills in ways that training signals do not reveal: the loss falls while the robot reaches for the wrong object. Coding agents that rewrite training loops promise to automate continual learning, but what should such an agent look at to decide what a robot must not forget? We formalize agentic embodied continual learning as a sequential decision problem and argue that its success hinges on ...
  </details>

- **2026-12-09** — Xukun Qin, Pingrui Zhang, Haotian Wang et al. — [SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation](http://arxiv.org/abs/2612.14607v1)
  <details><summary>📄 Abstract</summary>
  Training generalist embodied agents requires massive closed-loop interaction across manipulation, legged locomotion, indoor navigation, and 3D flight in one physical world. Yet existing simulators lock physics to heavy graphics pipelines, creating a visual concurrency wall: opening photorealistic cameras collapses single-GPU concurrency to ~1,000 worlds and stalls online training on headless compute clusters. We present SpatialRT, a standalone pure-CUDA rendering engine that completely decouples...
  </details>

- **2026-12-09** — Jingliang Li, Daoyuan Zhu, Jindou Jia et al. — [Dataset as Policy: Generalizing Dexterity through Agentic Composition](http://arxiv.org/abs/2612.14378v1)
  <details><summary>📄 Abstract</summary>
  Imitation learning has brought fine manipulation to multi-fingered robot hands, but every new object, scene, or task still calls for new teleoperated demonstrations and further training. Coding agents built on large language models follow new instructions without robot data, yet they struggle to produce the contact-rich finger motion that dexterous manipulation requires. We present Dataset as Policy (DaP), in which a coding agent adapts and composes contact motions from human demonstrations into...
  </details>

- **2026-12-09** — Zetian Song, Yijin Wang, Qize Yu et al. — [MobileRUA: An Agent Framework for Household Mobile Manipulation](http://arxiv.org/abs/2612.14377v1)
  <details><summary>📄 Abstract</summary>
  Household mobile manipulation alternates between cross-room search and bimanual manipulation. Driving this loop with one multimodal large language model (M-LLM) faces three obstacles: constrained workspaces obscure reachability in egocentric views, slow inference precludes high-frequency control, and local views lose room context. We present MobileRUA, a generalist robot-use agent (RUA) framework coupling spatial prompts, offline language priors, and two-tier primitives. MobileRUA projects singl...
  </details>

- **2026-12-09** — Jisang Han, Pedro Vélez, Mehdi S. M. Sajjadi et al. — [CROSSBOW: Efficient Cross-gated 4D Representation Refinement Built On Frozen Weights for High-Resolution Reconstruction](http://arxiv.org/abs/2612.15486v1)
  <details><summary>📄 Abstract</summary>
  Recovering fine geometric detail such as thin structures and sharp object boundaries from videos remains a key challenge for feed-forward 3D and 4D reconstruction models. Reconstruction quality is ultimately bounded by representation quality: No decoder can recover fine details that were never captured by the encoder, regardless of query density. We introduce CROSSBOW, an efficient, lightweight adapter that refines the representation of a frozen, pretrained reconstruction model and thereby enabl...
  </details>

- **2026-12-09** — Luchao Qi, Ishan Rajendrakumar Dave, Jui-Hsien Wang et al. — [Beyond Motion Copying: Instruction-Guided Character Animation via Instruction Contrast](http://arxiv.org/abs/2612.15464v1)
  <details><summary>📄 Abstract</summary>
  Character image animation aims to animate a character in a still image using the motion from a reference video, and existing methods are designed to reproduce this motion faithfully. However, creators often need to modify specific motion attributes in real-world videos, such as the direction of movement or the pose of a limb, while preserving the rest of the motion. We present EditAnimate, a method that follows the reference video while making edits specified by a text instruction. We find that ...
  </details>

- **2026-12-09** — Yuxiao Qu, David Acuna, Jan Kautz et al. — [Training LLMs to Guide Research by Studying AI Research Papers](http://arxiv.org/abs/2612.15445v1)
  <details><summary>📄 Abstract</summary>
  Training language models to make progress on open-ended research problems is difficult because useful feedback is hard to predictably attribute to individual research decisions, such as proposing an idea, developing a method, or designing an experiment. Directly specifying rewards for such intermediate decisions can also become overly prescriptive, narrowing what counts as a promising strategy to make progress. In AI research, even obtaining sufficient reliable, not noisy feedback is quite expen...
  </details>

- **2026-12-09** — Shiwali Mohan, Nate Derbinsky — [cognition: Neurosymbolic Foundation for Trustworthy Autonomous Agents](http://arxiv.org/abs/2612.15388v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have enabled agents to handle complex, real-world interaction, yet they remain unreliable on tasks that require multi-step reasoning under strict rules: accuracy degrades as complexity grows, outputs vary from run to run, and decisions cannot be audited. Neurosymbolic AI address these failures by pairing LLMs with explicit representations and symbolic reasoning, and have achieved strong results in domains from law to planning and optimization. We present \cog, an ope...
  </details>

- **2026-12-09** — Harrison Lemley — [When does BDRS converge? Counterexamples and convergence theorems for matrix scaling and optimal transport](http://arxiv.org/abs/2612.15340v1)
  <details><summary>📄 Abstract</summary>
  This paper builds on a recent line of research regarding the Bregman Douglas-Rachford splitting method (BDRS) introduced by Ma, Xiao, and Zhao for optimal transport by studying the question of its convergence as a matrix scaling algorithm. On the side of failure to converge, positive real matrices of shape $4\times3$ and $3\times4$ for which BDRS has an attracting cycle are presented, having much smaller shapes than Ma's original $36\times6$ counterexample which is proved here to have a cycle wh...
  </details>

- **2026-12-09** — Ewsey Obzherin, Mikhail Kuznetsov, Denis Bobkov et al. — [FloorOpt: Interpretable Optimization for Whole-Floor Architectural Design](http://arxiv.org/abs/2612.15330v1)
  <details><summary>📄 Abstract</summary>
  Whole-floor design couples unit programs, circulation, rooms, openings and engineering resources. We present FloorOpt, a vector optimization framework that connects these architectural decisions through interpretable objectives, discrete candidate selection and shared-resource coordination. It produces typed unit polygons or complete residential and hotel floors across diverse outlines. Separate comparisons with an archived image-diffusion system and a tool-using agent examine geometric control ...
  </details>

- **2026-12-09** — Magamed Taimeskhanov, Damien Garreau — [Activation Steering and the Dynamics of Language Model Sampling](http://arxiv.org/abs/2612.15310v1)
  <details><summary>📄 Abstract</summary>
  Activation steering modifies a language model's residual stream at inference time to promote a target behavior. A common approach identifies a steering direction from the difference between the latent-space means of contrastive examples, then adds a scaled version of this direction to the residual stream during generation. In this paper, we propose the first theoretical analysis of how steering changes generated text. Representing a sampled document by its empirical token-frequency vector, we sh...
  </details>

- **2026-12-09** — Zheng Cao, Yuncong Yang, Jiaben Chen et al. — [DejaWorld: Scaling Action-Conditioned World Models through In-Context Dynamics Grounding](http://arxiv.org/abs/2612.15199v1)
  <details><summary>📄 Abstract</summary>
  Scaling action-conditioned world models across robots and environments requires interpreting what actions mean in each setup. The same numerical command can produce different visual consequences across embodiments, camera configurations, and control conventions, complicating both learning from heterogeneous robot data and adaptation to unfamiliar setups. We introduce DejaWorld, a framework for training and adapting action-conditioned video world models through in-context dynamics grounding. Duri...
  </details>

- **2026-12-09** — Tian-Yang Sun, Ji-Guo Zhang, Wan-Peng Sun et al. — [Large Language Models in Fast Radio Burst Cosmology: A Multi-Agent Search for Dispersion Measure Distributions](http://arxiv.org/abs/2612.15198v1)
  <details><summary>📄 Abstract</summary>
  Fast radio bursts probe cosmic baryons through their dispersion measures, but the inference depends on models of the free-electron columns in host galaxies and the intergalactic medium. Standard analyses prescribe the functional forms of these contributions, but how best to model their dispersion measures remains an open question. We use a multi-agent framework based on large language models to search for models beyond those prescribed forms. One proposes equations informed by the literature, an...
  </details>

- **2026-12-09** — Yue Li, Linning Xu, Martin R. Oswald et al. — [Chord: Unifying Gaussian Splat and Point Cloud Pretraining via Semantics and Instance Grouping](http://arxiv.org/abs/2612.15166v1)
  <details><summary>📄 Abstract</summary>
  We introduce Chord, a joint pretraining framework that learns semantic features from image foundation models together with explicit 3D instance grouping across Gaussian splats and point clouds. The encoder combines a common attribute stream with a Gaussian-specific stream and learns from heterogeneous real and synthetic data using the supervision available from each source. Inference is feed-forward on either representation alone. With joint pretraining, the instance head leads seven of eight pr...
  </details>

- **2026-12-09** — Kuei-Chun Wang, Hung-Kai Chung, Chang-Hsun Wu et al. — [MIRA: Multimodal Interleaved Reasoning with Adaptive Visual Tokens](http://arxiv.org/abs/2612.15131v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language Models (VLMs) have demonstrated remarkable semantic understanding. Yet, their reliance on discrete linguistic tokens fundamentally bottlenecks performance on vision-centric tasks that demand fine-grained perceptual understanding, such as spatial localization, depth estimation, and detailed visual recognition. Recent advances in latent reasoning attempt to mitigate this by operating in continuous spaces. However, current latent methods either lack meaningful visual representations...
  </details>

- **2026-12-09** — Minghao Xiao, Wenxue Cheng, Ka Ho Mai et al. — [NetGenie: Revisit Rule-based Bandwidth Estimation for Real-time Communications via Large Language Models](http://arxiv.org/abs/2612.15033v1)
  <details><summary>📄 Abstract</summary>
  Production real-time communication (RTC) systems favor rule-based bandwidth estimation (BWE) for its interpretability, but adapting these controllers to evolving workloads and networks requires sustained expert effort. Automating this process requires diagnosing design weaknesses from noisy execution feedback and refining controllers without disrupting effective behavior. In this paper, we present NetGenie, a framework that uses large language models (LLMs) to automate BWE diagnosis and refineme...
  </details>

- **2026-12-09** — Le-Tuan Nguyen, Minh-Duong Nguyen, Dung D. Le — [AMODE: Action-Grounded Motion Decomposition for Efficient Visual World Models](http://arxiv.org/abs/2612.15008v1)
  <details><summary>📄 Abstract</summary>
  Transformer-based visual world models often process observations holistically, leading to inefficient modeling of temporally redundant visual content. This wastes model capacity, slows imagined rollouts, and can bias models to static scene reconstruction. In results, different actions produce averaged futures, weakens causal reasoning and makes imagined rollouts unreliable for control. We introduce AMODE, an efficient extension for TSSM-based visual world model that anchors transitions on the pr...
  </details>

- **2026-12-09** — Jun-ichi Sakamoto, Shinya Tomizawa — [Monodromy matrices from rod data of five-dimensional vacuum black holes](http://arxiv.org/abs/2612.14969v1)
  <details><summary>📄 Abstract</summary>
  We develop a systematic method for constructing the monodromy matrix of the Breitenlohner--Maison (BM) linear system directly from the geometric rod data of asymptotically flat, stationary and biaxisymmetric five-dimensional vacuum spacetimes. Our approach determines the monodromy matrix without requiring an explicit spacetime metric or solving the associated Riemann--Hilbert problem. By analyzing the BM linear system along the axes and horizons and its transport across rod endpoints, we derive ...
  </details>

- **2026-12-09** — Zipeng Li, Yifan Wu, Huaijin Pi et al. — [CIRCA: Learning Scene-Grounded Motion Agents for Long-Horizon Human-Object-Scene Interaction](http://arxiv.org/abs/2612.14932v1)
  <details><summary>📄 Abstract</summary>
  Generating human motion for a high-level request such as "stay home and enjoy a relaxing weekend" requires a virtual human to choose and carry out activities in a 3D scene. The agent determines activities and interaction targets as execution progresses. A planner can determine what to do and where, but its motion model must interpret local 3D geometry and continue from self-generated states that drift from recorded training motion. We present CIRCA, a hierarchical system with closed-loop subtask...
  </details>

- **2026-12-09** — Hongze Liu, Zhiyuan Zhang, Yan Wu et al. — [DIFFSCHED: Closed-Loop Semantic Computation Scheduling for Efficient Compositional Text-to-Image Generation](http://arxiv.org/abs/2612.14925v1)
  <details><summary>📄 Abstract</summary>
  Text-to-image diffusion models still struggle with prompts that combine multiple objects, attributes, counts, and relations. Regional control can improve compositional accuracy, but fixed schedules may waste computation on resolved requirements while providing insufficient intervention for difficult ones. We propose , a closed-loop scheduling framework that adapts regional computation and semantic review during generation. Before sampling, role-specialized agents decompose the prompt into object...
  </details>

- **2026-12-09** — Álvar-Ginés Legaz-Aparicio — [Alfa 1: Efficient Pretraining of a Small Bilingual Spanish/English Model](http://arxiv.org/abs/2612.14880v1)
  <details><summary>📄 Abstract</summary>
  We present Alfa 1, a ~520M-parameter language model trained from scratch (own tokenizer, corpus and recipe, no pre-existing weights) with Spanish as the main language of the corpus and a Llama/Qwen-style architecture (RoPE, RMSNorm, SwiGLU, GQA). To the best of our knowledge, it is the first general-purpose model below one billion parameters, with a modern architecture and an Instruct variant, trained from scratch with Spanish as its main language. The report is written for readers who want to t...
  </details>

- **2026-12-09** — Florian Rist, Jonathan Klein, Joël Jurg et al. — [Agentic Design of Architectural Brick Models](http://arxiv.org/abs/2612.14831v1)
  <details><summary>📄 Abstract</summary>
  Architectural brick models require selective abstraction: characteristic features must remain recognizable through discrete, connected parts. Curved roofs, colonnades and Gothic tracery call for different construction techniques. We present an agentic design approach that connects reference features, representation scale, and explicit construction knowledge. A curated resource links techniques to shape principles, part families and verification conditions. Agents interpret references, select con...
  </details>

- **2026-12-09** — Antonio González-Arroyo — [Extending large $N$ twisted volume reduction to the Veneziano limit, $\mathcal{N}=4$ super Yang-Mills and other theories](http://arxiv.org/abs/2612.14785v1)
  <details><summary>📄 Abstract</summary>
  We show how to couple matter fields to the twisted Eguchi-Kawai model. These matter fields can be fermionic or bosonic and transform in any representation of the gauge group SU(N). The construction involves a generalization of the familiar Bloch momentum. We show that correlation functions of any number of fermion bilinears carrying arbitrary momenta can be computed in the reduced model, with spatial momentum entering through insertions of twist-eater matrices. This gives access, directly at $N=...
  </details>

- **2026-12-09** — Prajwal Khanal, Yijian Zeng, Joost Beckers et al. — [TerraMoisture: satellite foundation-model embeddings reveal global root-zone soil moisture dynamics across space and time](http://arxiv.org/abs/2612.14734v1)
  <details><summary>📄 Abstract</summary>
  Root-zone soil moisture regulates the exchange of water, energy and carbon between land and atmosphere. Machine-learning models are increasingly trained on in-situ observations with meteorology, maps of soil, elevation and land cover, and satellite-derived indices to estimate soil moisture. Geospatial foundation-model embeddings, learned representations of multimodal satellite imagery, offer an alternative to those maps and satellite-derived indices, but whether they carry spatial and temporal i...
  </details>

- **2026-12-09** — Aniya Aggarwal, Shivangi Bithel, Ankush Gupta et al. — [Verification of Thoughts: Leveraging Intermediate Thoughts for Unsupervised LLM Output Verification](http://arxiv.org/abs/2612.14731v1)
  <details><summary>📄 Abstract</summary>
  Verifying the factual accuracy of LLM-generated answers, particularly for complex questions involving multistep reasoning over structured data with implicit assumptions, remains challenging. Existing methods often rely on ground truth answers or do not scale to large tables. We propose an unsupervised, scalable, and automated evaluation framework that assesses factual correctness by using LLM's own reasoning steps, e.g., Chain of Thought, which consists of intermediate steps the model follows to...
  </details>

- **2026-12-09** — Mark Bugeja, Matthew Kenely, Matthew Mangion et al. — [Visitor Acceptance of a Hybrid Human-AI Walking Tour](http://arxiv.org/abs/2612.14714v1)
  <details><summary>📄 Abstract</summary>
  Conversational technologies are reshaping heritage interpretation, yet field evidence from live guided tours remains scarce. This paper presents an exploratory pilot study of a hybrid human-AI walking tour in Valletta, Malta, in which visitors conversed with large language model (LLM) personas of historical figures alongside a licensed human guide. Post-tour questionnaires (n = 34) measured omnichannel seamlessness, parasocial interaction, narrative transportation, and perceived informational va...
  </details>

- **2026-12-09** — Lei Zhang, Zhaoen Qu — [Replacing QKV with a Comparison Operator](http://arxiv.org/abs/2612.14672v1)
  <details><summary>📄 Abstract</summary>
  Query-key-value (QKV) attention is the default primitive for modeling interacting entities. We replace the entire QKV machinery with a single antisymmetric comparison operator, evaluated by one shared network on both orderings of each pair. Antisymmetric interactions, relative geometric features, and bias-free aggregation provide exact discrete conservation, translation invariance, and layer-wise momentum conservation in the interaction channel, independent of training. The operator unifies anti...
  </details>

- **2026-12-09** — Oscar Duys, Joseph Low, Jennifer Victoria Scurrell et al. — [AI That Belongs to Us: Finding Common Ground in a Swiss Public Dialogue](http://arxiv.org/abs/2612.14658v1)
  <details><summary>📄 Abstract</summary>
  AI systems increasingly shape how people access information and make decisions. This has motivated growing efforts to give the public a greater voice in how these systems behave and are governed. Yet public input is not self-interpreting: apparent majorities may reflect shared views, depend on who participates, or mask systematic differences across groups. We examine these tensions through the Swiss National AI Dialogue (SNAD), an open, multilingual consultation developed alongside Apertus to ex...
  </details>

- **2026-12-09** — Vasileios Klearchos Chatzitolios, Eleni Panagiotopoulou, Alberto Moreno et al. — [Fine-Tuning a Pretrained Actigraphy Transformer for Interpretable Mild Cognitive Impairment Classification](http://arxiv.org/abs/2612.14511v1)
  <details><summary>📄 Abstract</summary>
  Mild cognitive impairment (MCI) is a prodromal stage of dementia for which scalable, low-burden assessment tools remain limited. Wrist actigraphy captures circadian rest-activity patterns associated with cognitive status, yet machine learning approaches based on hand-crafted actigraphy features have achieved only modest MCI discrimination (AUC $\approx$ 0.70). We investigated whether an actigraphy foundation model could perform comparably without feature engineering and whether its learned repre...
  </details>

- **2026-12-09** — Dongyu Liu, Yueqiao Chen — [Multimodal Intent Modeling in Visual Analytics: Channels, Context, and Interpretation Before and After LLMs](http://arxiv.org/abs/2612.14499v1)
  <details><summary>📄 Abstract</summary>
  Visual analytics has long tried to infer what analysts want. Large language models (LLMs) let a request mix words, selections, sketches, and structured input, yet it states only part of what an analysis needs, and the system infers the rest. A plausible result can conceal an interpretation gap between what the analyst meant and what the system inferred, and she may adopt the result without seeing how her request was read. We make three contributions. First, a framework locates this gap with four...
  </details>

- **2026-12-09** — Runxuan Tang, Ruiyang Yan, Zeyu Liu et al. — [FociAgent: A Vision-Language Agent that Answers Whole-Slide Requests with Pixel-Grounded Programs](http://arxiv.org/abs/2612.14475v1)
  <details><summary>📄 Abstract</summary>
  In whole-slide image analysis, users often need to locate, measure and analyse target regions according to a natural-language request, and to obtain the pixel-level evidence behind each answer. In an image of billions of pixels, however, a target region can be only a few hundred micrometres across: vision-language models struggle to localise and measure such regions, while segmentation models cannot respond flexibly to a request. We therefore propose a paradigm for whole-slide visual reasoning t...
  </details>

- **2026-12-09** — Jingqi Tian, Zixiang Xu, Yiheng Du et al. — [VisualDecision: Stability of Visual Decision Models](http://arxiv.org/abs/2612.14465v1)
  <details><summary>📄 Abstract</summary>
  Visual decision models are increasingly deployed to make discrete, image-grounded choices across interactive and analytical workflows, where predictions should remain consistent when visual presentation changes without altering underlying evidence. However, aggregate accuracy masks opposing correctness changes, while same-image repetition fails to capture sensitivity across visual variants. To bridge this gap, we introduce VisualDecision, a controlled stability benchmark comprising 386 finite-ch...
  </details>

- **2026-12-09** — Yanfei Zhang, Tong Zhu, Changhui Lv et al. — [SATO: A Scheduling Harness for Turning SOPs into Single-Worker Work Orders](http://arxiv.org/abs/2612.14434v1)
  <details><summary>📄 Abstract</summary>
  Standard operating procedures (SOPs) describe individual processes, but assigning work across batches requires decisions about when a worker can switch tasks and where each batch can safely pause. In this work, we developed SOPs through AI To Orders (SATO), a scheduling harness for general-purpose large language models that assigns one worker's setup phase across batches. From reviewed SOP nodes and requested batch counts, the harness identifies shift options that preserve a feasible continuatio...
  </details>

- **2026-12-09** — N. J. Wildberger — [Rational rotations of three dimensional Minkowski space: rotations, boosts and spinors](http://arxiv.org/abs/2612.14430v1)
  <details><summary>📄 Abstract</summary>
  We give an algebraic and projective account of the rotations and boosts of three dimensional Minkowski space over a field of characteristic not two. No angles, rapidities, circular or hyperbolic functions, or unit-vector normalizations are required, and we bypass also Lie theory. On an affine chart the main objects are the half spread, which measures the amount of a transformation, and the anchor, a metrically antisymmetric matrix which determines every rotation except a half turn. The associate...
  </details>

- **2026-12-09** — Yuhe Hu, Haoran Liu, Junwei He et al. — [Can Language Models Learn When to Draw Scalar Implicatures?](http://arxiv.org/abs/2612.14399v1)
  <details><summary>📄 Abstract</summary>
  Recent work trains language models to draw pragmatic inferences, such as reading "some" as "not all", and reports that they draw them more often. We test whether training also teaches models when such an inference is not warranted. We study scalar implicature, whose interpretation depends on the speaker's knowledge, and build a contrast set in which the utterance stays fixed and only the speaker's knowledge changes. We fine-tune four models (Qwen3 1.7B, 4B and 8B and OLMo-2 7B) under up to six t...
  </details>

- **2026-12-09** — Khalid Shaikh — [Knack: Sample-Efficient On-the-Job Learning for Fixed-Option and Ranking Tasks](http://arxiv.org/abs/2612.14239v1)
  <details><summary>📄 Abstract</summary>
  Small language models rarely run production decisions because they trail large models without fine-tuning. Yet parameter count mainly limits knowledge and single-pass depth limits multi-step reasoning. For classification, tagging and reranking, a 0.8B model's pretrained features already suffice and need only supervision. We present Knack (Qwen3.5-0.8B), which learns online while serving inputs with no human labels. System 1 fetches 50 candidates from a frozen layer-7 bank, aligns them via a cont...
  </details>

- **2026-12-09** — Ke Cheng, Xin Xu, Zhisheng Zhong et al. — [Is Bias-Free Architecture Really Free?](http://arxiv.org/abs/2612.14224v1)
  <details><summary>📄 Abstract</summary>
  Modern language models omit additive linear biases, rescale token norms without subtracting means, and encode token positions through coordinate rotations. Although unchanged next-token perplexity makes explicit biases appear redundant, we show that origin-fixing blocks satisfy threshold and positional constraints by maintaining a shared cross-token activation vector alongside elevated variance on offset-carrying coordinates. During pretraining, this shared vector supplies gate thresholds, rotar...
  </details>

- **2026-12-09** — Yiying Zhang, Yutong Huang — [TMerge: Serializable Execution for Concurrent AI Agents at Parallel Speed](http://arxiv.org/abs/2612.14219v1)
  <details><summary>📄 Abstract</summary>
  This year has seen a huge surge in general-purpose AI agents and harnesses that help humans accomplish various computer-related tasks. As AI agents become more capable, there is an increasing need to run multiple agent tasks or sub-agents concurrently and for humans and agents to work in the same computer workspace. Concurrent execution in the same envi- ronment creates consistency and contention issues. A cleaner way is to run each agent task, and each human, in an isolated virtualized environm...
  </details>

- **2026-12-09** — Chia-Hao Chang, Patrick Wienholt, Daniel Truhn et al. — [MedSliM: Adaptive Routing of Heterogeneous 2D Foundation Model Features for Volumetric Representation Learning in Medicine](http://arxiv.org/abs/2612.14169v1)
  <details><summary>📄 Abstract</summary>
  Foundation models (FMs) for volumetric medical imaging exist as two-dimensional (2D) image encoders that process slices and three-dimensional (3D) volume encoders that process voxel data directly. Pretraining directly on 3D volumes is computationally demanding, and differences in anisotropy and resolution between pretraining and downstream data can complicate transfer. Many pretrained 2D FMs already provide informative slice features, but choosing which encoder to use for a given diagnostic task...
  </details>

- **2026-12-09** — Shih-Heng Wang, Tiantian Feng, Aditya Kommineni et al. — [$\text{TSA}^2$: Trustworthy Speech AI for Traffic Stop Analysis](http://arxiv.org/abs/2612.14149v1)
  <details><summary>📄 Abstract</summary>
  Body-worn cameras (BWCs) document large volumes of police-civilian interactions, yet access restrictions and labor-intensive review limit their use for systematic traffic-stop analysis. We introduce Trustworthy Speech AI for Traffic Stop Analysis (TSA2), a large-scale speech-based analysis of real-world traffic stops comprising data annotation, pipeline development, and empirical evaluation. We annotate more than 1,000 traffic-stop BWC recordings from the Los Angeles Police Department using a st...
  </details>

- **2026-12-09** — Gautam Singh, Kowshik Thopalli, Shashank Kushwaha et al. — [ReaDMi: Task-Aware Optimization of Reasoning Data Mixtures for Large Language Model Post-Training](http://arxiv.org/abs/2612.14277v1)
  <details><summary>📄 Abstract</summary>
  Although post-training on reasoning data has become a standard approach for improving the task-solving ability of large language models, it remains unclear what constitutes the right reasoning data mixture for a given target task. Prior work on data-mixture optimization has largely focused on pretraining, while optimizing reasoning data for post-training remains underexplored. In this work, we propose ReaDMi, a reasoning data mixture optimization approach that performs task-conditioned mixture-o...
  </details>

- **2026-12-09** — Daniel Wang, Lan Wang, Yu-Jhe Li et al. — [Follow the BEEP: Belief over Entities for Embodied Spatial Perception](http://arxiv.org/abs/2612.14252v1)
  <details><summary>📄 Abstract</summary>
  We introduce BEEP (Belief over Entities for Embodied Spatial Perception), a spatial model that predicts the state of a scene as a belief over its entities directly from RGB views. Given a query that specifies sets of objects, rooms or cameras, BEEP estimates metric 3D attribute distributions of every matching entity, such as the position, size and orientation of an object, including entities that the views show only in part or not at all. A frozen vision-language model (VLM) agent uses this beli...
  </details>

- **2026-12-09** — Makoto Suminaka, Hiroshi Yasuda, Jonathan Y. Goh et al. — [Autonomous Driving as Physical AI Coach for High-Performance Driving](http://arxiv.org/abs/2612.14212v1)
  <details><summary>📄 Abstract</summary>
  Acquiring high-performance driving skills at the limits of vehicle dynamics is difficult, as it requires precise coordination of control inputs and bodily perception of acceleration and load transfer, which is unavailable outside the actual environment. This study investigates whether autonomous driving (AD) systems can serve as embodied teaching agents by providing physically experienced demonstrations. We compare AD ride-along with video-based observation in a between-subject study (N = 8). De...
  </details>

- **2026-12-09** — Xiaohui Bei, Halvard Hummel, Warut Suksompong — [Ordinal Maximin Guarantees in Graphical Cake Cutting](http://arxiv.org/abs/2612.14111v1)
  <details><summary>📄 Abstract</summary>
  Graphical cake cutting models the allocation of a divisible resource forming the edges of a graph, where a typical objective is to ensure each agent a connected piece of sufficiently high value. We study fairness guarantees for graphical cake cutting via the ordinal maximin share (MMS). Even for additive valuations, we show that an allocation giving the full MMS to all agents may not exist. For arbitrary monotone valuations, we establish bounds on the achievable ordinal MMS guarantees in terms o...
  </details>

- **2026-12-09** — Conrad Borchers, Ziwen Yan, Cindy Peng et al. — [Family-Facing Learning Analytics in AI-Supported Math Homework: Between Visibility and Agency](http://arxiv.org/abs/2612.14109v1)
  <details><summary>📄 Abstract</summary>
  Caregivers play an important role in middle school learning, yet learning analytics research has rarely examined how tutoring-system data should be represented when students and caregivers use the same information at home. We studied two AI-supported homework prototypes. Shared Goal-Setting presented students and caregivers with progress toward practice and mastery goals and configurable caregiver notifications. Instructional Conversation Support presented caregivers with current problem-solving...
  </details>

- **2026-12-08** — Yuchen Zhang, Yuwei Liu, Yanhao Wang et al. — [From LLM Reasoning to Verified Behavior: Execution-Grounded Specification Induction for Compatibility Auditing](http://arxiv.org/abs/2612.12648v2)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can reason about software behavior from documentation and source code, but their conclusions are difficult to check when requirements are implicit. In compatibility auditing, test suites encode behavioral expectations in individual tests, while direct LLM auditing can report differences that the systems do not exhibit.   We present SysAudit, an LLM-agent framework for execution-grounded specification induction and compatibility auditing. SysAudit independently infers...
  </details>

- **2026-12-08** — Jerry Lin — [git-signoff: Bringing Human Accountability Back to Agent-Powered Research](http://arxiv.org/abs/2612.13894v1)
  <details><summary>📄 Abstract</summary>
  As coding agents author a growing share of research and production code, traditional code review risks degrading into agent-led adversarial testing and human rubber-stamping. While future models may reliably catch bugs that currently require human oversight, improved capability does not override two fundamental principles: (1) human practitioners remain accountable for the correctness of the final artifact, and (2) justified confidence in a system requires genuine comprehension of it. Yet the vo...
  </details>

- **2026-12-08** — Nguyen Huu Danh — [The Factorization Was the Circuit: Chinese Remainder Theorem in Transformers](http://arxiv.org/abs/2612.14046v1)
  <details><summary>📄 Abstract</summary>
  Emergent algorithms can arise in neural networks trained on simple tasks. Twenty-five small transformers (1-layer, no LayerNorm) trained to solve $a^{b} \bmod p$ over a range of primes $p$ exhibit perfect generalization after grokking. We reverse engineer the emergent mechanism and find that the model first rewrites the answer as $g^γ$, and $γ= \log_{g}(a) \cdot b \bmod q$, where $q = p-1$ and $g$ is a primitive root of $p$. It then splits that product using the Chinese Remainder Theorem (CRT): ...
  </details>

- **2026-12-08** — Ilya Ovodov, Petr Surovtsev, Marina Bessmertnaia et al. — [SignFlow-SLT: Towards Practical Continuous Russian Sign Language Translation Through Data, Architecture, and Training](http://arxiv.org/abs/2612.13984v1)
  <details><summary>📄 Abstract</summary>
  We present SignFlow-SLT, a gloss-free sign language translation system that translates continuous Russian Sign Language (RSL) and Signed Russian (SR) directly from RGB video into written Russian. This work investigates the interplay between training data composition, model architecture, and training strategy in developing practical SLT systems. We construct a large-scale corpus comprising 2.33 million video recordings totaling approximately 6,100 hours and demonstrate the importance of independe...
  </details>

- **2026-12-08** — Catherine Glossop, Celine Tan, Surya Krishnapillai et al. — [HARP: Hindsight Reflection Autonomously Improves Robot Policies](http://arxiv.org/abs/2612.13865v1)
  <details><summary>📄 Abstract</summary>
  Real-world robot policies must operate in unseen settings and perform tasks beyond the support of their training data. While scaling up pretraining has enabled broadly capable robot policies, learning autonomously from experience allows policies to continually improve as they encounter new scenarios. A central challenge to achieving this is incorporating prior knowledge into the learning process, allowing robots to interpret their mistakes and determine how to improve their behavior with the ben...
  </details>

- **2026-12-08** — Weijie Zhou, Yuyang Zhang, Zibo Zhang et al. — [Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations](http://arxiv.org/abs/2612.13810v1)
  <details><summary>📄 Abstract</summary>
  Autonomous robots operating continuously in open environments must organize behavior around extrinsic and intrinsic goals, deciding when to act, wait, or re-plan. This requires an uninterrupted perception-action loop balancing cognitive capability, responsiveness, and compute cost, avoiding per-step deliberation and fixed schedules that waste idle calls or miss critical events. We present Hy-Embodied-Apexio-1.0, a stratified embodied architecture decoupling an on-demand cognition tier from an al...
  </details>

- **2026-12-08** — Dingcheng Zhen, Qian Qiao, Bo Hu et al. — [Loxi-Edit: Real-Time Reference-Guided Character Replacement for Live Video Streams](http://arxiv.org/abs/2612.12697v2)
  <details><summary>📄 Abstract</summary>
  We present Loxi-Edit, a 1.3B four-step autoregressive diffusion model that replaces a performer in live video with the character in a single reference image while preserving the motion and scene. A key challenge is to faithfully follow the motion of each incoming frame while maintaining consistent character appearance across time, achieving real-time throughput under strict latency constraints. With Dual-Stream Asymmetric Attention, each frame query reads only the time-aligned latent from the dr...
  </details>

- **2026-12-08** — Pengliang Yang, An Ping, Zhichao Peng — [Matrix-free iterative solution of finite-difference frequency-domain controlled-source electromagnetic modelling](http://arxiv.org/abs/2612.14057v1)
  <details><summary>📄 Abstract</summary>
  Controlled-source electromagnetic (CSEM) methods are governed by low-frequency electromagnetic diffusion. Numerical simulation of CSEM requires solving the 3D diffusive Maxwell equations, typically discretized using frequency-domain finite-difference (FDFD) or finite-element methods across multiple frequencies. Each frequency involves millions of unknowns, leading to memory consumption and computational expense beyond the capacity of a single computer node and making direct solvers (e.g., Gaussi...
  </details>

- **2026-12-08** — Paolo Guida, Elia Colleoni, Sylvain Michaux et al. — [Embodied flow devices](http://arxiv.org/abs/2612.14043v1)
  <details><summary>📄 Abstract</summary>
  This work introduces the concept of embodied flow devices, systems that learn to interact with the flow as their environment, having perception and action built into the device itself. Processes carried out in flow devices are governed by transport structures that form and decay at scales beyond the reach of sensors, yet these devices are still operated through bulk variables and lumped models. Our architecture treats the fluid as the domain to be predicted and manipulated, and the actuators and...
  </details>

- **2026-12-08** — William Thibault, William Melek, Katja Mombaur — [Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist RL Trick Policies](http://arxiv.org/abs/2612.13867v1)
  <details><summary>📄 Abstract</summary>
  Whole-body loco-manipulation for humanoid robots is becoming more complex with the advancement of the technical skills that can be produced. Performing skateboard tricks is one case where the robot must manipulate a skateboard, which is articulated and unactuated, with the feet through a series of unilateral contacts while maintaining balance. However, complex trick like those performed by human skateboarders on humanoid robots remains an active area of study, particularly for continuous, chaine...
  </details>

- **2026-12-08** — Raktim Gautam Goswami, Prashanth Krishnamurthy, Mike Rabbat et al. — [EgoExoWM: Agent-Environment Factorization for World Models](http://arxiv.org/abs/2612.13857v1)
  <details><summary>📄 Abstract</summary>
  World models learn system dynamics from observation, typically by training large networks to predict future states from the current state and actions. Most natural systems, however, split into an agent (ego) and the environment (exo) it acts on, such as a robot arm manipulating objects on a table. The full system may be high-dimensional and noisy, but the agent itself is low-dimensional and well defined, and its motion follows well-known deterministic equations. As such, learning the agent's dyn...
  </details>

- **2026-12-08** — Yi Lu, Jinglan Yang, Yuyi Ao — [Improving the Improver: Does Recursive Harness Improvement Emerge in Web Search Agents?](http://arxiv.org/abs/2612.14010v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in automatic harness optimization have enabled agents to improve not only their task-solving harnesses but also the mechanisms that improve them. However, whether autonomous evolution can achieve Recursive Harness Improvement (RHI), where each generation becomes a better harness improver than its predecessor, remains unclear. We investigate this question in web search agents. We develop an autonomous creator-executor co-evolution framework in which both roles share a fixed base m...
  </details>

- **2026-12-08** — Yinhan He, Wendy Zheng, Zaiyi Zheng et al. — [A Deconfounded Memory Mechanism for Machine Learning Engineer Agent Systems](http://arxiv.org/abs/2612.14007v1)
  <details><summary>📄 Abstract</summary>
  The memory mechanisms of large language model (LLM)-based agents enable cross-episode self-improvement, expanding their ability to automate the end-to-end process of machine learning (ML) research and development (R&D). However, existing ML engineer agents typically promote or demote hypotheses in memory based on the final outcome of the episode in which they are tested. Such outcome-based memory updates are highly confounded: a negative outcome may result from factors unrelated to the hypothesi...
  </details>

- **2026-12-08** — Haoyue Zhang, Alesia Vazquez-Quiroga, Fahmida Haque et al. — [MM-PET-AI: Unified Whole-Body Lesion Segmentation across FDG, DOTATATE, and PSMA PET/CT](http://arxiv.org/abs/2612.13994v1)
  <details><summary>📄 Abstract</summary>
  Whole-body PET/CT interpretation is laborious because lesions are spatially dispersed and radiotracer biodistribution is heterogeneous, motivating generalizable automated segmentation. We developed MM-PET-AI, a shared model for 18F-fluorodeoxyglucose (FDG), 68Ga-dodecanetetraacetic acid-tyrosine-3-octreotate (DOTATATE), and 18F/68Ga-labeled prostate-specific membrane antigen (PSMA) ligands. The framework combines asymmetric PET and CT transformer encoders, bidirectional context exchange, a PET-l...
  </details>

- **2026-12-08** — Alloy Das, Yongyun Song, Jorge Vazquez et al. — [CropCode: Inverse Procedural Modeling of Occluded Row Crop Geometry from Sparse Multimodal Field Observations](http://arxiv.org/abs/2612.13988v1)
  <details><summary>📄 Abstract</summary>
  Recovering thin, heavily occluded structures from sparse sensing remains an open problem in 3D vision, and row crops are an extreme case: leaves are millimeters thick and up to a meter long, neighboring plants occlude one another, and field campaigns capture only a single photograph, a noisy depth map, or a partial point cloud per plant. We introduce CropCode, which recovers the complete, interpretable procedural model of a plant (leaf count, insertion heights, leaf angles, and surface geometry)...
  </details>

- **2026-12-08** — Shayell Aharon Salomon, Noam Israel — [Who Said That? Identity and Intent in Coding-Agent Handoffs](http://arxiv.org/abs/2612.13980v1)
  <details><summary>📄 Abstract</summary>
  The critical moment in a coding-agent handoff comes after delivery: when the receiving agent decides what a message means and acts on it. Two background agents in our traces shared the name Alice. The second tried to message the first, received its own message, and reported that the first had replied. The send succeeded; the exchange it described never happened. We examined 12 Claude Code cases, following each message from the moment it was delivered to how agents interpreted it, what actions we...
  </details>

- **2026-12-08** — Qiushi Lin, Venkat Arun, Jovan Stojkovic — [Idunn: Closing the Gap Between Resource Controllers and the Real Systems They Control](http://arxiv.org/abs/2612.13934v1)
  <details><summary>📄 Abstract</summary>
  Resource controllers decide how many resources each service receives, with the goal of meeting latency service-level objectives (SLOs) at minimal cost. They rely on a system model that predicts how latency responds to resources. Such a model omits many features of the real system. While most omissions are harmless, some are critical. For instance, if the model omits the network, the controller attributes the latency of a slow link to insufficient CPU, and keeps adding cores that do not help. Unf...
  </details>

- **2026-12-08** — Rubaiya Tarannum Mrittika, Md. Saif Mahamud, Anika Tabassum et al. — [Agreement and Run-to-Run Stability of LLM-Generated Programming Skill Profiles: An Exploratory Study](http://arxiv.org/abs/2612.13930v1)
  <details><summary>📄 Abstract</summary>
  Learning analytics systems need reliable learner profiles to guide instructional support, but the agreement and consistency of large language model (LLM) skill estimates remain unclear. We compared three LLMs using first-attempt responses from 69 students to 64 programming problems across seven voluntary programming contests and a 12-skill Q-matrix. Each model generated mastery scores in five separate sessions, and the cell-wise medians were compared with aggregated DINA estimates for 720 studen...
  </details>

- **2026-12-08** — Babita Babita, Abhilasha J. Saroj, Charles Cao — [Can Vision-Language Models Read Weather from Public Traffic Cameras? A Repeated Evaluation on Traffic Feeds](http://arxiv.org/abs/2612.13925v1)
  <details><summary>📄 Abstract</summary>
  State Departments of Transportation (DOTs) publish live video from thousands of roadside cameras, yet these feeds are rarely used to describe road conditions. Vision-language models (VLMs) could do so without camera-specific training, but their performance on low-quality video remains unclear. We present DOTCam-Wx (Wx stands for weather), a controlled evaluation of 67 clips (11.3 h) from seven public highway traffic cameras at 320x240 resolution under clear, rain, thunderstorm, post-rain and nig...
  </details>

- **2026-12-08** — Sameer Mohamed, Adam Weinberger — [High-Fertility Languages Reason in Compressed, Load-Bearing Chains](http://arxiv.org/abs/2612.13913v1)
  <details><summary>📄 Abstract</summary>
  Tokenizer fertility, or the average number of tokens needed to encode a fixed amount of content for a tokenizer, can be an order of magnitude higher in some languages than it is for English, so reasoning traces in high-fertility languages (e.g. Telugu, Thai) may be expected to be proportionally longer. They are not: we show that multilingual reasoning models produce sub-proportional reasoning traces, shorter in length than the fertility of a language and model indicates. We characterize this beh...
  </details>

- **2026-12-08** — Ruben Blasco-Aguado, Francesco Bullo, Giovanni Russo — [Neural circuits for efficient computation of optimal actions](http://arxiv.org/abs/2612.13893v1)
  <details><summary>📄 Abstract</summary>
  Efficient computation of optimal actions in challenging, dynamic environments is a hallmark of natural intelligence, requiring uncertainty to be processed across multiple levels. Current models of decision-making in the brain can explain several behavioral phenomena, including flexible reuse of temporally abstract representations of future events and predicting specific quantifiable biases. However, we lack a complete, realistic account of the neural circuits delivering the underlying computatio...
  </details>

- **2026-12-08** — Paul Williams, Carlos Gómez-Rodríguez — [The Kate Chopin experiment: comparing generative AI and human creative writing fictional narrative processes](http://arxiv.org/abs/2612.13802v1)
  <details><summary>📄 Abstract</summary>
  This project aims to understand the underlying process by which humans and Large Language Models (LLMs) undertake complex creative writing tasks. Using a series of semi-structured interviews with ten human writers who write a specific story, and an analysis of how four generative AI LLMs `create' the same story, this project seeks to explore similarities and differences in how humans research and produce creative works, and how AI LLMs generate simulacra of creative works, in order to further un...
  </details>

- **2026-12-08** — MiniMax Code,  :, Bowen Mao et al. — [MiniMax Code: Harness Engineering for Agent Efficiency](http://arxiv.org/abs/2612.13801v1)
  <details><summary>📄 Abstract</summary>
  Agent harnesses are often dismissed as thin wrappers around a model, yet running the same M4 checkpoint across eight mainstream coding harnesses on 230 tasks shows that while top-tier scores converge, per-task token cost varies nearly threefold. Because an agent that saves compute by exhausting its user merely shifts the bill into a human attention tax, we formulate whole-system efficiency -- accepted work per unit of scarce resource under a non-inferiority quality gate -- across three human-cen...
  </details>

- **2026-12-08** — Derda Kaymak, Bing Liu — [Safe Deployment-Time Learning from Untrusted Users](http://arxiv.org/abs/2612.13633v1)
  <details><summary>📄 Abstract</summary>
  An agent learning after deployment must get labels for novel classes from users. A practical pipeline, which we call DTL, checks each label against a vision-language model (VLM) and the agent's classifier, and asks a large language model (LLM) whether a new word is a synonym of a known one. These checks open two attack channels. An adversary who names a new class first and steers the LLM gets it absorbed by an existing one without a wrong label, misnaming up to 89.1% of its test images. One that...
  </details>

- **2026-12-08** — Nicola Cogotti — [Noesis: Enterprise Knowledge Retrieval Without Confabulation -- Conversations, Cross-Domain Synthesis, and Numerical Reasoning at Any Model Scale](http://arxiv.org/abs/2612.13449v1)
  <details><summary>📄 Abstract</summary>
  We evaluate Noesis, a production deterministic-first retrieval system, on the four regimes where enterprise RAG actually runs: multi-turn conversations, cross-domain synthesis across separately maintained knowledge bases, numerical reasoning over financial documents, and grounded single-shot enterprise work. Current RAG and GraphRAG systems still produce confabulated values at rates exceeding 10% on real enterprise queries. Our headline results: (i) a 4B model on local hardware passes 125/125 on...
  </details>

- **2026-12-08** — Pang Ko, Renzhang Chen, Cong Lin et al. — [NestGS: Explicit Multi-LoD 2D Gaussian Decoding for Image Reconstruction and Generation](http://arxiv.org/abs/2612.13154v1)
  <details><summary>📄 Abstract</summary>
  Current latent image generators end in a pixel decoder that outputs every sample as a single fixed raster grid. We ask whether this decoder can instead yield an explicit, editable representation while keeping the standard latent interface intact. We present NestGS, which innovatively redesigns the decoding process as a drop-in replacement for the pixel decoder: a lightweight network maps a latent to the parameters of RGB 2D Gaussians, and an analytic rasterizer renders them as a nested multi-lev...
  </details>

- **2026-12-08** — Advik Talasila, Calvin Supasanya, Dennis Andelman et al. — [The AI Sedition Acts: Sabotage-by-Omission in LLM Briefing Pipelines](http://arxiv.org/abs/2612.13127v1)
  <details><summary>📄 Abstract</summary>
  A language model that summarizes evidence for a decision-maker can mislead without fabricating evidence: it can retain true component facts while omitting the relationship that makes them actionable. We call this attack relational omission and measure it end to end in a fictional military watch-floor pipeline, where an analyst model condenses 12 incident reports into the only briefing a watch-officer model sees. Across 480 paired episodes covering three events, matched control twins, and four an...
  </details>

- **2026-12-08** — Zachary Graeber, David Doty — [Time-optimal dynamic exact size counting in population protocols](http://arxiv.org/abs/2612.12828v1)
  <details><summary>📄 Abstract</summary>
  The population protocol model describes a network of anonymous agents that interact asynchronously in pairs chosen at random. We show an algorithm for the dynamic exact size counting problem: counting the exact number of agents while an adversary can at any time add or remove any number of agents. After a change resulting in population size $n$, with high probability (WHP) each agent must "quickly" compute $n$ (how quickly is called the convergence time) and keep it as its output for as long as ...
  </details>

- **2026-12-08** — Chence Yang, Yuhao Lei, Xiaomeng Yang et al. — [ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies](http://arxiv.org/abs/2612.12375v1)
  <details><summary>📄 Abstract</summary>
  Visual adversarial patches optimized through digital image overlays can lose effectiveness during physical robot execution, as they overlook perspective projection, spatial-frequency attenuation from image resampling, and dynamic occlusions in uncalibrated environments. We present ProxyPilot, a render-aware physical patch approach against vision-language-action (VLA) models and world action models (WAMs). Its central design is to optimize a shared texture through a scene-conditioned differentiab...
  </details>

- **2026-12-08** — He Gao, Baoxiang Huang, Milena Radenkovic et al. — [Learning Heterogeneous Spatial Frequency Mappings for SAR-to-Optical Image Translation via Mixture-of-Experts Routing](http://arxiv.org/abs/2612.12350v1)
  <details><summary>📄 Abstract</summary>
  SAR-to-optical image translation (S2OIT) aims to convert all-weather, day-and-night Synthetic Aperture Radar (SAR) observations into intuitive optical representations. However, this translation is fundamentally challenged by a cross-frequency uncertainty: high spatial frequency responses in SAR images can indicate either sharp boundaries that must be preserved or speckle that should be smoothed, while low spatial frequency responses can represent homogeneous areas or require the generation of fi...
  </details>

- **2026-12-08** — Samuele Marro, Vittorio Rivabella, Marcello Politi et al. — [EconSecBench: Benchmarking the Economic Security of LLM Agents](http://arxiv.org/abs/2612.12320v1)
  <details><summary>📄 Abstract</summary>
  Agents entrusted with managing business operations are expected to act in the best interests of their companies. Even simple uses of agent capabilities, such as making a purchase, issuing a refund, or making changes to a contract, may have monetary consequences in case of mistakes or manipulation. We introduce EconSecBench, a benchmark of 48 scenarios to test the ability of LLM-based agents to complete economically consequential business requests, both benign and adversarial. We conduct an exten...
  </details>

- **2026-12-08** — Xiaoyu Liu, Yongdong Luo, Yuhao Chen et al. — [TWMI-Bench: Benchmarking Active Visual Agents across Multiple Images](http://arxiv.org/abs/2612.13699v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models are evolving from passive visual perceivers into active visual agents that transform images with tools or code, a paradigm known as Think-with-Images (TWI). However, existing evaluations largely center on a single focal image, use small fixed tool inventories, and provide rigid process supervision, leaving coordinated visual operations across images largely untested. We introduce TWMI-Bench, a benchmark for Think-with-Multiple-Images (TWMI). It contains 1,349 hum...
  </details>

- **2026-12-08** — Maria-Florina Balcan, Nicholas M. Boffi, Andreas Kalavas et al. — [Noise Schedule Tuning for Flow Matching](http://arxiv.org/abs/2612.13634v1)
  <details><summary>📄 Abstract</summary>
  Flow matching is a major framework for generative modeling in AI, where the goal is to generate new data samples from the same distribution as training data. At a high level, flow matching generates data by transforming a Gaussian distribution into the data distribution through an ordinary differential equation (ODE). A key design choice is the noise schedule, which specifies the path of this transformation, and has a significant effect on performance. While there has been a growing body of work...
  </details>

- **2026-12-08** — Manjeet Singh — [Blaze: Portable ML Compilation From Plain Loops for Humans and Agents](http://arxiv.org/abs/2612.13627v1)
  <details><summary>📄 Abstract</summary>
  Machine learning operators are simple mathematical loops, yet fast execution depends on hardware-specific memory hierarchies, matrix instructions, and thread synchronization. Existing kernel languages mix these hardware details directly into operator source code: changing a tile size forces coordinated edits across pointer math, shared-memory swizzles, and barriers, leaving memory safety and backward passes unverified and locked to a single vendor.   We present Blaze, a typed loop language (.blz...
  </details>

- **2026-12-08** — Zijing Hu, Fengda Zhang, Kesen Zhao et al. — [VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models](http://arxiv.org/abs/2612.13611v1)
  <details><summary>📄 Abstract</summary>
  Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies. However, most existing robot datasets provide only episode-level instructions, lacking the temporally aligned subtask annotations needed to supervise high-level planning and subtask-conditioned action generation. Existing approaches based on vision-language models (VLMs) can overlook key events in robot video...
  </details>

- **2026-12-08** — Ravi Kiran Chikkala, Jemsungba Walling, Lennart Keller et al. — [WüNLP at COILD-INDIC-MT 2026: LoRA-Tuned LLMs for Direct Indic-Indic Translation and the Cost of Romanization](http://arxiv.org/abs/2612.13565v1)
  <details><summary>📄 Abstract</summary>
  We present our submission to the COILD-INDIC-MT 2026 shared task, which focuses on direct translation across six pairs of Indian languages, facilitating machine translation for under-resourced Indian languages. Specifically, we participate in the unconstrained track, which permits fine-tuning of pretrained models. Within this setting, we evaluate open-source decoder-only large language models (LLMs) using zero-shot and few-shot prompting, as well as LoRA-based fine-tuning approaches. Our submitt...
  </details>

- **2026-12-08** — Matthew Tremba, Paul Hovland, Jan Hückelheim et al. — [Beyond Exact Equivalence: Verifying Approximate Quantum Compilation with Pauli Propagation](http://arxiv.org/abs/2612.13462v1)
  <details><summary>📄 Abstract</summary>
  Trustworthy quantum computing requires verifying that compilation preserves circuit functionality within an acceptable error budget, particularly in the era of AI-proposed and implemented optimizations. Transformations such as Clifford+T synthesis introduce controlled approximations, making exact equivalence an overly restrictive verification criterion. We present a framework for verifying approximate quantum compilation using Pauli propagation. The framework computes lower and upper bounds on p...
  </details>

- **2026-12-08** — Tinghao Wang, Yang Ding, Xiaobao Wei — [Scale2Act: Exploring Efficient Embodied Pretraining Recipe with Egocentric and Robot Experience](http://arxiv.org/abs/2612.13357v1)
  <details><summary>📄 Abstract</summary>
  Egocentric human data offers a scalable source of manipulation experience for robot learning, yet how to integrate human experience with robot demonstrations for scalable embodied pretraining remains insufficiently explored. In Scale2Act, we conduct a series of experiments, collectively termed Scale2Act-Study, to systematically investigate data characteristics, the use of human experience, and pretraining strategies for efficient and scalable embodied learning. Building on these findings, we dev...
  </details>

- **2026-12-08** — Chenglong Li, Claudio Altafini — [Self-Attention Dynamics in Transformers: An overview from a dynamical systems perspective](http://arxiv.org/abs/2612.13356v1)
  <details><summary>📄 Abstract</summary>
  The aim of this paper is to provide a self-contained introduction to transformers which is accessible to scientists with a control or dynamical systems background but no prior knowledge in machine learning.   In particular, an objective is to show how the core structure of a transformer, namely its self-attention mechanism, can be represented as a multiagent dynamical system, in which the state is a vectorial representation of the transformer's tokens, and each state update corresponds to the to...
  </details>

- **2026-12-08** — Wei Yuan, Luoxuan Weng, Qianghuai Jia et al. — [EvoSkillQA: Failure-Driven, Regression-Gated Evolution of Web Question Answering Skill Libraries](http://arxiv.org/abs/2612.13341v1)
  <details><summary>📄 Abstract</summary>
  Skill libraries let web question-answering agents reuse routing, retrieval, and answer behavior, but an accepted edit becomes shared state, risking historical regression and cross-skill interference. We therefore formulate persistent skill evolution as failure-to-change control: a failure may trigger a change proposal but cannot authorize admission. We introduce EvoSkillQA, a failure-driven, regression-gated framework with three stages: failure observation, candidate construction, and change adm...
  </details>

- **2026-12-08** — Jason Kao — [KeyholeBench: Reducing Evaluation Awareness with Least Privilege](http://arxiv.org/abs/2612.13308v1)
  <details><summary>📄 Abstract</summary>
  Evaluations measure AI agents' capabilities across domains, the cybersecurity risks they pose, and their safety; frontier labs and governments rely on them to decide how agents are developed and released. Yet models increasingly recognize when they are being evaluated, a behavior known as evaluation awareness, and may then behave differently than in deployment, making results unreliable. Building realistic environments to prevent this is complex and resource-intensive, and environments still con...
  </details>

- **2026-12-08** — Zhengxuan Wei, Hanzhuo Huang, Xinghui Li et al. — [JanusWorld: Your World Generator is Also a World Memorizer](http://arxiv.org/abs/2612.13205v1)
  <details><summary>📄 Abstract</summary>
  Video world models must preserve scene content throughout camera exploration and revisits. Existing methods retain selected historical frames or compress history with a separate encoder. Frame selection relies on predefined rules that may omit information needed for subsequent generation, while separate encoders require aligning their outputs with the generator's feature space. In contrast to these approaches, our core idea is to make the world generator its own memorizer. Memory writing and rea...
  </details>

- **2026-12-08** — Ming Li, Nicola De Carli, Dimos V. Dimarogonas — [Distributed Control Barrier Functions with Feasibility-Preserving Adaptive Allocation](http://arxiv.org/abs/2612.13203v1)
  <details><summary>📄 Abstract</summary>
  Distributed implementations of control barrier function (CBF)-based quadratic programs (QPs) for multi-agent systems allocate each coupling constraint among the agents involved. Every agent then enforces its own share through a local QP. Recent methods negotiate this allocation online to converge to the centralized optimum. However, they assume that every local QP is feasible for every allocation, which is not guaranteed even when the centralized QP is feasible. In this paper, we propose a feasi...
  </details>

- **2026-12-08** — Ming-Yang Tan, Guo-Ping Guo, Zhao-Yun Chen — [Containing error propagation across quantum algorithm papers: from rebuilding proofs to formalization](http://arxiv.org/abs/2612.13173v1)
  <details><summary>📄 Abstract</summary>
  Advances in AI for mathematics and formal proof assistants such as Lean 4 are rapidly transforming how theoretical results are developed and verified. Quantum algorithm research, where core guarantees rest on mathematical proofs, progresses by chaining together earlier theorems and subroutines under the assumption that published results can be reused directly. To test this assumption and trace how mathematical flaws propagate across papers, we formalize and check core quantum algorithm results i...
  </details>

- **2026-12-08** — Joseph Mitchell, Marika Taylor, Luca Arnaboldi — [Beyond Endpoint Error: Evaluating Event-Based Optical Flow by Driving Outcomes](http://arxiv.org/abs/2612.13148v1)
  <details><summary>📄 Abstract</summary>
  Optical flow networks are ranked by endpoint error (EPE), averaged over the predicted flow field. An autonomous vehicle, however, does not plan and act directly on flow itself but on the quantities derived from it. These depend on spatial derivatives of the flow field that an average error ignores. Existing event-based datasets for optical flow networks lack data from a wide, diverse range of safety-critical driving scenarios. We ask whether a lower EPE means safer driving and provide the means ...
  </details>

- **2026-12-08** — Yupeng Zhou, Deyun Qin, Hanqian Luo et al. — [LOD-Grasp: Language-Aligned Diffusion with Part-Orientation Conditioning for Task-Oriented Grasping](http://arxiv.org/abs/2612.13117v1)
  <details><summary>📄 Abstract</summary>
  Task-oriented grasping requires more than physical stability: for many tools, contacting the wrong functional part or adopting an incompatible orientation can render a stable grasp unusable. However, existing language-guided methods mainly infer grasp regions, while task-relevant orientations are obtained from demonstrations, retrieval, or post-hoc filtering, limiting explicit language control. We formulate this problem as language-guided 6-DoF grasp generation jointly conditioned on the target ...
  </details>

- **2026-12-08** — Bastien Dussard, Guillaume Sarthou — [Grounded, Automated, and Explainable: A Neurosymbolic Framework for Robot Affordance Reasoning](http://arxiv.org/abs/2612.13060v1)
  <details><summary>📄 Abstract</summary>
  For autonomous robots to operate effectively in dynamic and social environments, they must possess an understanding of their physical capabilities and the objects they can interact with, to determine which action possibilities they afford (affordances). While ontologies provide an interpretable foundation for knowledge representation in robotics, existing approaches often struggle to combine low-level hardware descriptions with high-level multi-agent reasoning and human-understandable explainabi...
  </details>

- **2026-12-08** — Isaac M Hair, Amit Sahai — [Resolving the Hardness of Approximation Factor for the Euclidean Shortest Vector Problem and More](http://arxiv.org/abs/2612.12869v1)
  <details><summary>📄 Abstract</summary>
  For each fixed $0<\varepsilon<1/2$, we show that approximating the Euclidean Shortest Vector Problem within a factor of $n^{1/2-\varepsilon}$ is $\mathsf{NP}$-hard under deterministic polynomial-time many-one reductions, where $n$ is the dimension of the square integer basis. More generally, for every fixed $1\le p\le\infty$, we obtain a factor of $n^{\max\{1/p, 1/2\}-\varepsilon}$ for each fixed $0<\varepsilon<\max\{1/p, 1/2\}$, under the same reductions. Assuming $\mathsf{NP}\not\subseteq\math...
  </details>

- **2026-12-08** — Fabian Grob, Sanghwan Kim, Cordelia Schmid et al. — [Bigger Is Not Better: Inverse Scaling and Arbitration Failure in Counterfactual Visual Grounding](http://arxiv.org/abs/2612.12852v1)
  <details><summary>📄 Abstract</summary>
  Images that violate everyday semantic expectations, such as a dog with five legs, expose a limitation of multimodal large language models (MLLMs): they may rely more on learned priors than on the visual evidence itself. We ask when such failures worsen, why they arise, and how to mitigate them. Across six MLLM families and three counterfactual visual grounding benchmarks, language-prior bias grows with model size on VAB and ViLP and does not shrink on VLind-OE (when). Linear probing reveals that...
  </details>

- **2026-12-08** — Dingcheng Zhen, Qian Qiao, Bo Hu et al. — [Loxi-Edit: Real-Time Reference-Guided Character Replacement for Live Video Streams](http://arxiv.org/abs/2612.12697v1)
  <details><summary>📄 Abstract</summary>
  We present Loxi-Edit, a 1.3B four-step autoregressive diffusion model that replaces a performer in live video with the character in a single reference image while preserving the motion and scene. A key challenge is to faithfully follow the motion of each incoming frame while maintaining consistent character appearance across time, achieving real-time throughput under strict latency constraints. With Dual-Stream Asymmetric Attention, each frame query reads only the time-aligned latent from the dr...
  </details>

- **2026-12-08** — Yuchen Zhang, Yuwei Liu, Yanhao Wang et al. — [From LLM Reasoning to Verified Behavior: Execution-Grounded Specification Induction for Compatibility Auditing](http://arxiv.org/abs/2612.12648v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can reason about software behavior from documentation and source code, but their conclusions are difficult to check when requirements are implicit. In compatibility auditing, test suites encode behavioral expectations in individual tests, while direct LLM auditing can report differences that the systems do not exhibit.   We present SysAudit, an LLM-agent framework for execution-grounded specification induction and compatibility auditing. SysAudit independently infers...
  </details>

- **2026-12-08** — Yiqing Liu, Zejing Xu, Mingze Liu et al. — [Spatiotemporal Synchronisation of an Onboard Multisensor System for Railway Perception and Mapping](http://arxiv.org/abs/2612.12579v1)
  <details><summary>📄 Abstract</summary>
  This paper presents a locomotive-mounted multisensor system for railway perception and mapping. The system associates camera, LiDAR, inertial and navigation measurements by timestamp and registers them in the Livox Avia LiDAR frame. The acquisition computer synchronises the camera and LiDAR clocks to a global navigation satellite system time reference using the Precision Time Protocol. Timestamps from the independently timed navigation unit are converted to Coordinated Universal Time for data as...
  </details>

- **2026-12-08** — Mone Marina, Yuepeng Sheng, Yibo Liu et al. — [MaxSail: Navigating the Sea of Web Information with Agentic Search](http://arxiv.org/abs/2612.12367v1)
  <details><summary>📄 Abstract</summary>
  We present MaxSail, an agentic search system for sustained, evidence-grounded open-web research. MaxSail combines capability-oriented mid-training with post-training on challenging, verifiable tasks built through answer-first knowledge-graph construction and question auditing. Supervised fine-tuning (SFT) aligns tool-use trajectories, while reinforcement learning improves task resolution and efficiency. Controlled 9B SFT comparisons show that our data yields higher average success than both orig...
  </details>

- **2026-12-08** — Qirui Chen, Lunjie Zhu, Yumeng Zhang et al. — [StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation](http://arxiv.org/abs/2612.12344v1)
  <details><summary>📄 Abstract</summary>
  Joint audio-video diffusion transformers have achieved remarkable generation quality, but they suffer from high computational costs. In particular, attention consumes 66% of the denoising time in MiniMax-H3. Since video tokens form over 98% of the sequence, their computation dominates this cost. Existing sparse attention methods overlook the role of audio in joint generation, while current joint audio-video acceleration techniques require expensive additional training. Through empirical analysis...
  </details>

- **2026-12-08** — Akash Karthikeyan, Tianwei Ni, Pierre-Luc Bacon — [Adaptive Behavioral Foundation Models: Continual Training from Reward-Free Experience](http://arxiv.org/abs/2612.13513v1)
  <details><summary>📄 Abstract</summary>
  Behavioral foundation models (BFMs) learn general-purpose policies and successor features from reward-free offline data, enabling agents to retrieve a policy for a given reward function without additional learning or planning. However, this policy can fail when test-time dynamics differ from those seen during pretraining. Memory-based approaches address this mismatch through in-context learning without updating model parameters. We study reward-free continual training for adaptation to unseen dy...
  </details>

- **2026-12-08** — Shijun Shi, Moran Li, Haoyang He et al. — [MobileMambaV2: Scaling Multi-Receptive Visual Mamba Networks](http://arxiv.org/abs/2612.13492v1)
  <details><summary>📄 Abstract</summary>
  Previous research on lightweight models has primarily focused on CNNs and Transformers, while state-space models have recently attracted attention for their linear computational complexity. However, existing lightweight Mamba-based models often exhibit limited inference throughput despite their low FLOPs. We present MobileMambaV2, a family of visual backbones that scale from lightweight to larger models. Our work revisits MobileMamba's Multi-Receptive Field Feature Interaction (MRFFI) module by ...
  </details>

- **2026-12-08** — Benedikt Ebing, Goran Glavaš — [Watch Your Norms: On Test-Time Expert Reduction in Multilingual MoEs](http://arxiv.org/abs/2612.13386v1)
  <details><summary>📄 Abstract</summary>
  Test-time expert reduction (top-k reduction) is a popular way to cut inference cost in Mixture-of-Experts (MoE) language models, avoiding the expensive model retraining. Existing work, however, analyzes the effects of top-k reduction almost exclusively on English benchmarks. In this work, we provide the first systematic multilingual study of test-time top-k reduction across three contemporary MoE models, 100 languages, and 5 downstream tasks. We show that down to 75% of retained experts, the mod...
  </details>

- **2026-12-08** — Xiyu Zhu, Yunfan Lou, Boxian Yao et al. — [PhysGuide: Steering Robotic Actions through Active Physical Perception](http://arxiv.org/abs/2612.13239v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models and world-action models (WAMs) enable versatile manipulation, yet tasks sensitive to physical properties require quantitative information that visual and tactile observations do not directly specify. Large language model (LLM) agents possess physical priors and reasoning capabilities, but need task-relevant property estimates to apply them effectively. Inspired by human exploratory actions, we develop an active physical perception approach that couples control...
  </details>

- **2026-12-08** — Xin Long, Yue Cao, Ziyue Zhang et al. — [GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling](http://arxiv.org/abs/2612.13192v1)
  <details><summary>📄 Abstract</summary>
  Many manipulation tasks depend on things the robot can no longer see, such as how many blocks are already inside an opaque bin, which cube was highlighted a moment ago, or whether an object was moved by the robot or by a person. Vision-language-action policies act on what is currently in view and fail once the view no longer tells the whole story, and existing memories kept as text, keyframes, or predicted images make it hard to tell whether the next step has actually been completed. We present ...
  </details>

- **2026-12-08** — Henglei Lv, Bailin Deng, Xiaoqiang Liu et al. — [MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling](http://arxiv.org/abs/2612.13011v1)
  <details><summary>📄 Abstract</summary>
  Transferring manipulation motion between human hands and robot arms requires preserving movement while adapting its appearance and articulation to a new scene and embodiment. Latent actions offer a unified interface, but video self-reconstruction alone can entangle body motion with source appearance, object dynamics, and camera changes. We present a latent-action world model that uses a pretrained video model directly as its decoder and jointly learns the latent interface through video, action, ...
  </details>

- **2026-12-08** — Shenghan Lin, Qicheng Xu, Zhecheng Yuan et al. — [PIVOT: Policy Improvement via Trust-Region Optimization from Deployment Experience](http://arxiv.org/abs/2612.13002v1)
  <details><summary>📄 Abstract</summary>
  Post-training with real-world experience is critical for reliable deployment of robot foundation models, but heterogeneous data from demonstrations, human corrections, and autonomous rollouts are difficult to convert into stable policy updates. We present PIVOT, an iterative real-world post-training system built on Trust-Region Flow Matching Optimization (TRFO). TRFO provides a unified reinforcement-learning objective for heterogeneous deployment experience, using signed advantages to attract hi...
  </details>

- **2026-12-08** — Dongting Li, Zipeng Ye, Yuchen Xie — [PreFlight: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies](http://arxiv.org/abs/2612.12919v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) policies provide reusable motor skills, yet local spatial choices---specifically where to initiate an approach and when to terminate corrective motions---often govern manipulation success. We introduce PreFlight, a training-free interface that couples an agent's tool-grounded spatial reasoning with frozen VLA action sampling. PreFlight encodes target identity, task phase, and action indices into a structured reference, which a policy-specific adapter translates into ...
  </details>

- **2026-12-08** — Nico Bohlinger, Jan Peters, Carmelo Sferrazza — [Forget-Me-Not: Long-horizon Visual Memory for Humanoid Control with Large-Scale Reinforcement Learning](http://arxiv.org/abs/2612.12774v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement Learning enables humanoids to learn agile whole-body skills directly from depth images. However, the real world is highly partially observable, so policies must be able to remember observations multiple seconds or even minutes ago. We propose Forget-Me-Not, an architecture that keeps a long-horizon visual memory for Reinforcement Learning policies in three ways. First, we build on Transformer-XL and let our policy attend over a context of past observation encodings, whose entries a...
  </details>

- **2026-12-08** — Huacong Xu, Guang Qi, Haobo Tan et al. — [Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation](http://arxiv.org/abs/2612.12633v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon manipulation requires deciding when a local action has made enough progress to transfer control between executors. Building on HexaShell, we introduce a stateful agentic execution harness that coordinates geometric tools and a local vision-language-action (VLA) policy through observation-guided handoffs. A single code-writing planner connects target localization, geometric preparation, VLA contact and extraction, visual review, transport, placement, and outcome verification. A visua...
  </details>

- **2026-12-08** — Bihui Yin, Jiayun Li, Kai Miao et al. — [Bridging the Near-Field Blind Spot: Phase-Selective Geometric Guidance for Dexterous VLAs](http://arxiv.org/abs/2612.12606v1)
  <details><summary>📄 Abstract</summary>
  Fine-grained dexterous manipulation with Vision-Language-Action (VLA) policies requires precise near-field perception, but wrist RGB is scale-ambiguous and suffers end-effector occlusion. We hypothesize that wrist-mounted direct Time-of-Flight (dToF) sensing can bridge this near-field geometric gap via metric depth, and that its control utility is not uniform but phase-dependent, contributing more during close-range interactions than free-space motion. Accordingly, we build a wrist-dToF VLA fram...
  </details>

- **2026-12-08** — Yifan Wang, Weiming Zhi, Xiaoshan Zhou — [Visuo-Functional Semantic Anchors for Cross-Category Grasp Region Transfer between Construction Hand Tools](http://arxiv.org/abs/2612.12425v1)
  <details><summary>📄 Abstract</summary>
  Being able to use construction tools is critical for dexterous robotic assistance. Recognising the correct part to grasp is the first step. To avoid manually annotating the grasp region of every tool, this study establishes correspondences between objects that differ in geometry and appearance but share functional roles so that manipulation knowledge can be transferred. Building upon visual-geometric correspondence (parts look alike) in SemAnCorr, we propose visuo-functional semantic anchors (VF...
  </details>

- **2026-12-08** — Arden Vale, Mira Hollis — [Truthful in Price, Grounded in Words: Proof-Carrying Context Auctions for LLM Advertising](http://arxiv.org/abs/2612.12337v1)
  <details><summary>📄 Abstract</summary>
  In some large-language-model advertising systems, advertisers submit both a monetary bid and natural-language context hints that influence retrieval and ranking. Truthfulness in the bid alone leaves an incentive to manipulate these hints. In a quality-weighted second-price auction, raising predicted relevance without changing true click probability can increase an advertiser's chance of winning and lower its critical price. We call this \emph{semantic bidding}. We formalize the problem and ident...
  </details>

- **2026-12-08** — Sweta Jena, Shruthi Muthukumar, Adithya Casichetty Addepalli et al. — [Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models](http://arxiv.org/abs/2612.13645v1)
  <details><summary>📄 Abstract</summary>
  Vision Language Action (VLA) models map multimodal inputs to robot actions, yet their interpretability remains critically underexplored (unlike in LLMs and VLMs) despite the direct physical consequences of failures. Furthermore, the scarcity of robotics data constrains conventional interpretability methods. We address both challenges via inference-time steering. We apply a Sparse Autoencoder (SAE) based steering method that operates directly on weight vectors rather than activations, disentangli...
  </details>

- **2026-12-08** — Ali Saeizadeh, Pedram Johari, Tommaso Melodia — [Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds](http://arxiv.org/abs/2612.13520v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) agents can write code and run engineering experiments; we propose a framework that trains them to carry lessons from past wireless experiments forward, so they improve on tasks they have not seen. Wireless network digital twins (DTs) give the agent a risk-free environment to try different approaches and learn from the results. After each experiment, an independent verifier uses measurements from the DT to check whether the agent's proposed fix worked. The verified fi...
  </details>

- **2026-12-08** — Aravind Asok, Adrien Dubouloz, Matthias Wendt et al. — [On biregular cancellation: reconsidering the theorem economy](http://arxiv.org/abs/2612.13509v1)
  <details><summary>📄 Abstract</summary>
  In characteristic zero, several families of smooth affine varieties have long been regarded as candidate counterexamples to cancellation. We organize these candidates and ask what the classical invariants built from additive group actions, the Makar-Limanov and Derksen invariants, say about them. For Asanuma varieties attached to closed embeddings of affine spaces of codimension at least two, including Shastri's knotted embeddings, and for cylinders over Koras--Russell threefolds, these invarian...
  </details>

- **2026-12-08** — Nicholas T. Runcie, Andrew S. Hackett, Jeremy Robertson et al. — [Open-ended and auditable chemical discovery with AI agents](http://arxiv.org/abs/2612.13505v1)
  <details><summary>📄 Abstract</summary>
  Chemistry is investigated using analytical techniques, which measure signals that reveal the structure and properties of molecules. Interpreting these measurements takes significant effort, and their automated analysis has been a long-standing goal. Here we introduce SpecDeck, an agentic framework for the open-ended and auditable analysis of experimental data. In SpecDeck, agents interpret measurements and record their findings in linked reports where each claim can be traced to the signals that...
  </details>

- **2026-12-08** — Tianyi Yu, Lilin Wang — [Identifiability of counterfactual physical responses under partial observation](http://arxiv.org/abs/2612.13403v1)
  <details><summary>📄 Abstract</summary>
  When an intervention alters a physical system's governing law, nature follows only one trajectory, leaving the alternative unseen. Predicting the difference between those two futures from sparse, noisy pre-intervention measurements depends first on what the observations themselves make identifiable. We formalize observational equivalence and response ambiguity, prove a model-independent minimax error floor, and establish a linear noiseless identifiability criterion. To separate observation limit...
  </details>

- **2026-12-08** — Leron Borsten, Mehran Jalali Farahani, Branislav Jurco et al. — [Higher Connections from Higher Symmetries](http://arxiv.org/abs/2612.13370v1)
  <details><summary>📄 Abstract</summary>
  Connections on ordinary principal bundles are splittings of the Atiyah sequence, which arises by differentiating the automorphisms of the bundle. We extend this description to higher principal bundles using the explicit language of simplicial principal bundles. In particular, we construct a higher Atiyah sequence, which is exact and, up to quasi-isomorphism, invariant under refinements, equivalences of twisting functions, and strict infinitesimal weak equivalences. Its sections form a general cl...
  </details>

- **2026-12-08** — Chenghao Yang, Junyi Bian, Haipang Wu et al. — [EvoUSR: Self-Evolving Expert Teachers for Low-Resource User Simulation in Recommender Systems](http://arxiv.org/abs/2612.13269v1)
  <details><summary>📄 Abstract</summary>
  Simulated users let Web platforms test recommendation changes before real users see them, but only if their choices match real choices. Because labeled choices are scarce, a small simulator trained on them alone gets little supervision. A generic LLM can label more scenarios but passes on its behavioral bias, and filtering its labels against real choices needs one real label per checked example. We introduce EvoUSR, which instead spends limited behavior feedback on reusable decision rules for a ...
  </details>

- **2026-12-08** — O. Coquand, D. Mouhanna — [A Nonperturbative Renormalization Group approach to crystalline membranes under stress](http://arxiv.org/abs/2612.13238v1)
  <details><summary>📄 Abstract</summary>
  We present a nonperturbative renormalization-group (NPRG) description of the response of thermally fluctuating crystalline membranes to isotropic mechanical constraints in the plane of the membrane, with particular emphasis on buckling. We analyze the fixed-stress (isotensional) and fixed-extension (isometric) ensembles, related by a Legendre transformation. We use the NPRG flow of the effective action to determine the scale dependence of the spontaneous extension and elastic couplings, and to d...
  </details>

- **2026-12-08** — Shunan Luo, Wanqiang Liu, Yinbo Wang et al. — [Evidence-State-Guided LLM Agent for Planetary Gear Fault Diagnosis](http://arxiv.org/abs/2612.13230v1)
  <details><summary>📄 Abstract</summary>
  Planetary-gear fault diagnosis requires multiple signal-processing tools and physical interpretation to relate complex vibration features to gear kinematics and fault mechanisms. Such investigations typically depend on experts to select analyses and integrate their results into diagnostic judgments. This study develops an evidence-state-guided large language model (LLM) agent to coordinate this process. Following deterministic initialization, the LLM selects further examinations, interprets nume...
  </details>

- **2026-12-08** — Changhao Ju, Donghai Hong, Yangbo Bian et al. — [ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models](http://arxiv.org/abs/2612.13170v1)
  <details><summary>📄 Abstract</summary>
  World models learn real-world causal dynamics from action-conditioned videos. Applications in robotic data generation, motion planning, and policy evaluation require faithful action-conditioned visual predictions. However, existing methods largely prioritize visual quality over modeling the causal consequences of input actions. As a result, these models may generate visually plausible futures that do not faithfully follow the given actions. To address this limitation, we propose ActRefiner, an e...
  </details>

- **2026-12-08** — Yangbo Bian, Donghai Hong, Jiayi Zhou et al. — [WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models](http://arxiv.org/abs/2612.13168v1)
  <details><summary>📄 Abstract</summary>
  World models aim to simulate environments that respond to actions and remain coherent over time. Yet pretrained video models face a trade-off between visual fidelity and their ability to follow instructions reliably and preserve scene consistency over long interactions. We introduce WorldRehearsal, a training-free agent system that separates world reasoning and memory from visual generation. The system harness interprets instructions, plans motion, and maintains a persistent world state, while a...
  </details>

- **2026-12-08** — Anqi Li, Yuan Xie, Zhenzhong Lan — [From Supervision Scarcity to Scalable Practice: Structured LLM Feedback for Resistance-Aware Counselor Training](http://arxiv.org/abs/2612.13159v1)
  <details><summary>📄 Abstract</summary>
  Skillfully responding to client resistance is essential for psychotherapy, yet counselors rarely receive timely structured feedback because traditional supervision is scarce and costly. We present an end-to-end pipeline that distills expert supervisory knowledge into an automated, locally deployable feedback system. Through expert consensus with senior supervisors, we develop a five-module framework capturing the full supervisory chain, including interpreting resistance, anchoring strengths, pin...
  </details>

- **2026-12-08** — Nan Song, Bozhou Zhang, Xiatian Zhu et al. — [Retrospection, Inspection and Prospection: Holistic Temporal Modeling for Vision-and-Language Navigation](http://arxiv.org/abs/2612.13021v1)
  <details><summary>📄 Abstract</summary>
  Large vision-language models (VLMs) have shown promising capabilities in scene understanding, enhancing the explainability of driving behaviors and interactivity with users. Existing methods primarily fine-tune general-purpose VLMs on multi-view images and driving-related text, or integrate them with end-to-end (E2E) driving systems. However, these approaches often lack effective cross-view interaction, task-specific adaptation, and structured spatial and motion priors required for complex drivi...
  </details>

- **2026-12-08** — Arnav Krishnan, Mohan Parthasarathy, Padmanabhan Seshaiyer — [Bioaugmented remediation as an environmentally transmitted infection: Threshold dynamics and dosing control](http://arxiv.org/abs/2612.12998v1)
  <details><summary>📄 Abstract</summary>
  Bioaugmentation adds pollutant-degrading bacteria to contaminated water, but the contamination they are meant to remove can also damage them. We model this feedback as an environmentally transmitted infection of the degrader population. Susceptible, intoxicated, and resistant bacteria are coupled to two environmental agents: a pollutant-equivalent agent that intoxicated cells shed and healthy cells consume, and a toxin that intoxicated cells release when they lyse and that decays only abioticall...
  </details>

- **2026-12-08** — Sangheon Lee, Hyuk-Jae Lee — [Beyond the Calibration Window: Memory-Length-Aware State Pruning for Linear Attention](http://arxiv.org/abs/2612.12939v1)
  <details><summary>📄 Abstract</summary>
  In linear attention, pruning channels from recurrent states reduces memory and decoding costs, but uniform pruning can severely degrade retrieval performance. We show that per-head capacity allocation substantially affects pruning quality and identify a limitation of Fisher importance estimates for the allocation: when measured within a finite calibration window, they underestimate the relative importance of heads whose memory lengths are long compared with the window. This calibration-window bi...
  </details>

- **2026-12-08** — Jiang Wu, Yutong Song, Hongbo Wang et al. — [Poisson-Kernel Attention Initialization for Sparse MoE Pretraining](http://arxiv.org/abs/2612.12933v1)
  <details><summary>📄 Abstract</summary>
  Sparse Mixture-of-Experts (MoE) architectures substantially improve language model scaling, but routed experts in shallow layers are observed to stop updating and shrink early in pretraining as expert sparsity grows under AdamW. We address this issue with a simple, hyperparameter-free multi-scale attention initialization based on the Poisson kernel. Given standard rotary attention, our method initializes rotary query-key biases via RoPE's frequency hierarchy into local-to-global lookback windows...
  </details>

- **2026-12-08** — Yi Duan, Haoran Zhang, Jingwen Wang et al. — [FrontierEcon: Can AI Agents Meet the Standards of Economics' Top Five Journals?](http://arxiv.org/abs/2612.12909v1)
  <details><summary>📄 Abstract</summary>
  We introduce FrontierEcon to evaluate whether AI agents can carry out empirical economics studies and support their conclusions with evidence. Economists and AI researchers built the benchmark from 30 studies published or released online in 2026 in five leading economics journals. Agents use a research brief and documented study data to fill in an Epistemic Research Tree (ERT). We evaluate eight systems across 1,603 primary checkpoints. With equal weight per study, GPT-6.2 Astra with Codex leads...
  </details>

- **2026-12-08** — Daniel Maria Busiello, Vincenzo Maria Schimmenti, Ivan Di Terlizzi — [Physical properties of a perfect pasta sauce](http://arxiv.org/abs/2612.12841v1)
  <details><summary>📄 Abstract</summary>
  Physical phenomena are all around us, and this is especially true in the kitchen. Heat is a principal actor in cooking, driving the transformation of ingredients and their molecular components into, hopefully, delicious dishes. Here we expand our article published in Physics Today 79(5), 52-54 (2026), looking at pasta sauces as soft-matter dispersions, where fat, water, proteins and starch coexist without separating. Using simple physical concepts, from Laplace pressure to shear thinning, we exp...
  </details>

- **2026-12-08** — Jianfei Ma, Zhaoxin Feng, Emmanuele Chersoni et al. — [LLM Sycophancy Follows Who Claims to Know, Not Who Is Judged to Know](http://arxiv.org/abs/2612.12830v1)
  <details><summary>📄 Abstract</summary>
  Language models are often sycophantic, abandoning correct answers when the user asserts different ones. Accounts attribute this to failing to judge who is credible or to weighing users by credibility like a rational listener. Both rest on the model's judgment of the user's credibility (credibility judgment), never measured alongside sycophancy.   We pair a background sentence, from which the model infers whether the user knows the answer, with a claim stating certainty (``I guess'', ``I believe'...
  </details>

- **2026-12-08** — Adhyadesh Dahal, Awiskar Pokhrel — [Benchmarking the Maturity of Large Language Models for O-RAN: Knowledge, Network-State Interpretation, and Intent-Driven Control with Simulator-Verified Scoring](http://arxiv.org/abs/2612.12787v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly considered for network analytics and automation in Open Radio Access Networks (O-RAN). This paper presents a three-level benchmark for evaluating LLM capabilities in O-RAN. Level 0 (L0) measures O-RAN knowledge using 450 multiple-choice questions from ORANBench. Level 1 (L1) evaluates network-state interpretation using 600 per-user-equipment (UE) measurement reports generated with ns-3 and 5G-LENA, covering five network conditions. Level 2 (L2) evalu...
  </details>

- **2026-12-08** — Shengming Cao, Jiaming Zhang, Zhenkai Wang et al. — [SDForcer: Cell-Local Surface-Distance Forcing for O-Voxel Shape Autoencoding](http://arxiv.org/abs/2612.12775v1)
  <details><summary>📄 Abstract</summary>
  The reconstruction fidelity of a shape variational autoencoder bounds the geometry available to a downstream 3D generator. Mesh decoders are either field-based, extracting the surface from a scalar field, or field-free, like O-Voxel in TRELLIS.2, which predicts each active cell's mesh attributes directly as a strong practical baseline. Yet nothing in a field-free decoder locates the surface relative to the cell's corners, edges, and dual vertex. Without this local geometric context, direct attri...
  </details>

- **2026-12-08** — Jiyao Yang, Yutong Xie, Ian Reid — [FineDent: Findings-Centric Dental Vision-Language Representations through Joint Understanding and Generation](http://arxiv.org/abs/2612.12740v1)
  <details><summary>📄 Abstract</summary>
  Recent dental multimodal large language models (MLLMs) have shown promising performance in panoramic radiograph interpretation, yet training with answer-level supervision on full images may favor coarse global correlations and dataset priors over subtle lesion-specific evidence, particularly when abnormalities occupy only a small image region. To address this limitation, we introduce FineDent, a curriculum-based framework that integrates dental knowledge initialization, joint understanding--gene...
  </details>

- **2026-12-08** — Yujian Zheng — [Inverse problem for a parabolic equation on admissible manifolds from partial lateral boundary and final-time data](http://arxiv.org/abs/2612.12739v1)
  <details><summary>📄 Abstract</summary>
  We study an inverse problem for a parabolic equation with a time-dependent potential on a compact product-admissible Riemannian manifold with boundary. The input consists of an initial value and Dirichlet data supported on one part of the lateral boundary, while the observations consist of the final-time value and the Neumann trace on another part of the lateral boundary. Assuming that the two potentials agree on the lateral boundary and that the tangential part of the boundary has zero measure,...
  </details>

- **2026-12-08** — Wenchang Wang — [Zero-Shot Large Language Models Cannot Effectively Impute Missing Network Nodes](http://arxiv.org/abs/2612.12734v1)
  <details><summary>📄 Abstract</summary>
  Missing nodes have long been a central challenge in social network analysis, as unobserved actors and ties substantially affect estimates of network connectivity, social boundaries, and relational associations. The emergence of large language models offers an opportunity to address this problem by constructing social interactions from demographic attributes, historical text, and partial relational context. Yet whether such constructed interactions reproduce empirical network relationships and wh...
  </details>

- **2026-12-08** — Langxing Bai, Fan Yin, Jiao Sun et al. — [ProcessLID: Step-wise Internal Reward in LLM Reasoning via Local Intrinsic Dimension](http://arxiv.org/abs/2612.12665v1)
  <details><summary>📄 Abstract</summary>
  Accurate step-level correctness signals are key to reliable LLM mathematical reasoning. Prior work either invokes external judges or Process Reward Models at inference time, incurring heavy compute, or leverages internal representations but yields outcome-level signals without step-wise granularity. We introduce ProcessLID, a training-free, representation-based method grounded in local intrinsic dimension that produces step-level correctness signals. Across six models on four math benchmarks, Pr...
  </details>

- **2026-12-08** — Haowen Gao, Haoran Chen, Yuexiang Xie et al. — [Vibrics: Evaluating, Diagnosing, and Refining Video Generation Pipelines](http://arxiv.org/abs/2612.12662v1)
  <details><summary>📄 Abstract</summary>
  Evaluating video generation pipelines requires assessing both the quality of generated videos and how user requirements are preserved and realized across pipeline stages. Existing evaluators focus largely on final outputs, often overlooking fine-grained requirements and offering limited insight into pipeline failures. We introduce Vibrics, a unified framework that constructs request-specific rubrics from original requests and reference media and freezes them before examining candidates for scori...
  </details>

- **2026-12-08** — Hemanth HM — [Tool-Prune: Calibrated Schema Pruning, Sub-Millisecond Offline Quantized Retrieval, and Confidence-Gated Tool Routing for AI Agents](http://arxiv.org/abs/2612.12523v1)
  <details><summary>📄 Abstract</summary>
  Attaching large Model Context Protocol (MCP) or SDK tool catalogs (60-443+ schemas) directly to LLM agents inflates prompt length by up to 124k tokens per request, collapses tool selection accuracy on compact local models, and can break provider prefix caching when mutated per turn. We present Tool-Prune (v0.4.0), an open-source JavaScript and Python library for calibrated tool selection and schema pruning unifying three execution tiers: (1) TurboQuant, a zero-dependency offline 1024-dimensional...
  </details>

- **2026-12-08** — Yunqi Zhang, Vassil Dimitrov, Shaileshh Bojja Venkatakrishnan et al. — [Certunda: Certified Rounding for Bit-Identical LLM Inference Across Independent Implementations](http://arxiv.org/abs/2612.12468v1)
  <details><summary>📄 Abstract</summary>
  Components of large language model (LLM) systems that should compute the same function do not: a training engine that rescores reinforcement learning (RL) rollouts gets different log-probabilities than the inference engine that generated them, GPUs from different vendors and generations give different outputs, and auditors cannot tell tampering and bugs from numerical noise. Implementations add the same products in different orders, and rounding to BF16 occasionally turns a last-bit difference i...
  </details>

- **2026-12-08** — Melvin Mokhtari — [Budgeted Oversight of AI Pre-Visit Summaries of Wearable Data in Type 2 Diabetes](http://arxiv.org/abs/2612.12447v1)
  <details><summary>📄 Abstract</summary>
  Wearables and continuous glucose monitors record how people with type 2 diabetes live between visits, yet family physicians rarely see these data. An AI system can turn 14 days of glucose, activity and sleep data into a one-page summary before each visit, but language models still make errors, and asking clinicians to verify every line adds the workload the summary is meant to remove. This paper proposes Oversight Budgeting, a process that treats the checking of AI output as clinical work with a...
  </details>

- **2026-12-08** — Bo Su, Ziyao Chen, Ruiyang Xu et al. — [Does Bias Jump at the Modality Boundary in LLM-based ASR?](http://arxiv.org/abs/2612.12426v1)
  <details><summary>📄 Abstract</summary>
  Speech recognition performs unevenly across speaker groups, but it is unclear how these disparities change when speech representations enter a language model. We study this transition in LLM-based ASR, where a trainable projector connects a frozen speech encoder to a frozen language model, by probing representations from the encoder through the projector into the language model. We control temporal resolution, probe capacity, and feature width, normalise disparity by recognition error, and inclu...
  </details>

- **2026-12-08** — Germans Savcisens, Branden Fitelson, Tina Eliassi-Rad — [Argument Strength at Scale: Bayesian Relevance vs. Conditional Probability in Large Language Models](http://arxiv.org/abs/2612.12407v1)
  <details><summary>📄 Abstract</summary>
  Given an input $X$, a large language model (LLM) outputs the probability $P(Y \mid X)$ that an output $Y$ will follow. An LLM uses such probabilities to generate text, and a user may interpret a high probability as confidence that the output is correct. Yet $P(Y \mid X)$ can be high even when $X$ is not relevant to the truth of $Y$. Confirmation theory treats probability and relevance as two dimensions of argument strength. We adapt a relevance measure for LLMs and ask two questions: (1) Does th...
  </details>

- **2026-12-08** — Muchammad Daniyal Kautsar, Ridwan Akmal, William Hilmy Susatyo et al. — [Adaptive Traffic Signal Control at the Pingit Intersection: A Comparative Study of Deep Q-Network and Deep Deterministic Policy Gradient Methods](http://arxiv.org/abs/2612.12362v1)
  <details><summary>📄 Abstract</summary>
  Urban traffic congestion is a common issue that leads to significant economic costs, increased air pollution, and a decline in overall quality of life. Traditional fixed-time traffic signal controllers are often incapable of responding to dynamic traffic flows, further contributing to congestion at key intersections. This paper addresses this challenge by investigating the fundamental policy trade-offs between value-based and policy-based deep reinforcement learning (DRL) at the notoriously cong...
  </details>

- **2026-12-08** — Anamika Sen, Daniel T. Yimam, Asraful Haque et al. — [An agentic CVD platform for human-AI collaborative investigation of 2D material growth](http://arxiv.org/abs/2612.12292v1)
  <details><summary>📄 Abstract</summary>
  Human-AI collaboration in materials synthesis requires advanced instrumentation that integrates expert-directed investigation, automated process control, in situ diagnostics, and adaptable analysis. Here, we develop an agentic chemical vapor deposition (CVD) platform combining a two-zone reactor, automated temperature and gas-flow control, in situ optical microscopy, and Raman spectroscopy. Shared graphical and programmatic interfaces provide human operators and AI agents with access to instrume...
  </details>

- **2026-12-08** — Anastasia S. Georgiou, Zachary J. Grey, Dimitris G. Giovanis — [Witnessing Discrepant Multi-Agent Behavior in Wargaming Simulations](http://arxiv.org/abs/2612.12278v1)
  <details><summary>📄 Abstract</summary>
  In multi-agent settings such as wargaming, movement can provide clues about the hidden policies and tactical roles guiding a group's behavior. The challenge is to tell whether differences among the observed trajectories signal distinct behaviors or simply reflect natural variation. We present an interpretable geometry-aware framework for comparing multi-agent trajectory ensembles and distinguishing policy-linked behavior from reference collective motion. Using the StarCraft Multi-Agent Challenge...
  </details>

- **2026-12-07** — Ziyao Zeng, Xinlei Yu, Yipeng Gao et al. — [RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation](http://arxiv.org/abs/2612.10470v2)
  <details><summary>📄 Abstract</summary>
  Robots can learn manipulation in simulation, but articulated assets suitable for robotic interaction remain scarce. We present RoboCodeVerse, which generates simulation-ready articulated assets through 3D coding. A coding model writes each asset as a program, while a physics simulator verifies its operability and provides quantitative feedback for iterative refinement. Removing the simulator from the generation loop reduces the asset verification rate from 51.0% to 7.5%. Because each asset is a ...
  </details>

- **2026-12-07** — Hongji Li, Haoran Bai, Putian Zhao et al. — [LTV-GPT: A Generative Framework for Any-Horizon Customer Lifetime Value Prediction](http://arxiv.org/abs/2612.11153v2)
  <details><summary>📄 Abstract</summary>
  Customer lifetime value (LTV) is the total value a user generates throughout their relationship with a business. Most existing LTV methods directly regress cumulative value at predefined horizons, compressing the underlying daily value trajectory into endpoint targets. In contrast, the generative paradigm explicitly models the future value trajectory, enabling a single model to derive cumulative LTV at any horizon within the prediction window. However, this formulation introduces three challenge...
  </details>

- **2026-12-07** — Mohammad Almansoori, Ivo Gollini Navarrete — [ORDO: Order-Constrained Reference Memories for Label-Free Surgical Phase Recognition](http://arxiv.org/abs/2612.12085v1)
  <details><summary>📄 Abstract</summary>
  Surgical phase recognition depends on dense annotation. Surgical vision--language models recognise phases zero-shot, but their per-clip predictions are noisy: SurgCLIP-$β$, the strongest public surgical model, reaches only 39.8 macro-F1 on Cholec80. We show that these noisy scores become reliable labels once each video is aligned as a whole to the documented order of the procedure. We build on this observation to propose ORDO, which turns unlabelled recordings of past operations into an order-co...
  </details>

- **2026-12-07** — Petr Pelech, David Hruška, Miroslav Frost et al. — [Alternating Minimization in Constitutive Modeling: From Discretized Updates to Continuous Laws](http://arxiv.org/abs/2612.12037v1)
  <details><summary>📄 Abstract</summary>
  Numerical schemes based on time-incremental minimization are often used to model generalized standard materials. Such a scheme can update all internal variables jointly, as in the joint minimization scheme (JMS), or in alternating blocks, as in the alternating minimization scheme (AMS). Besides its numerical advantages, the AMS can by itself build necessary physical requirements into the discrete model. A notable example is the interaction between martensitic transformation and plastic deformati...
  </details>

- **2026-12-07** — Nathan Sekar, João Aires de Matos, Michael Vandi — [Mortgage-Bench: A Benchmark for End-to-End Mortgage Loan Processing Agents](http://arxiv.org/abs/2612.11965v1)
  <details><summary>📄 Abstract</summary>
  Mortgage processing agents must gather evidence from many documents, resolve conflicts, apply program rules, and justify a credit decision. Existing evaluations test isolated extraction or question answering, not this workflow. Mortgage-Bench is a synthetic benchmark of 150 cases across FHA, VA, USDA, jumbo, and DSCR loans at three difficulty levels. The agent completes and cites an application, reconciles conflicts, flags risks, assesses readiness, and recommends Approve, Suspend, or Deny. Six ...
  </details>

- **2026-12-07** — Teng Hu, Songhang Shen, Mingchun Lu et al. — [CoWorld: Expanding World Modeling to Diverse and Realistic Multi-Agent Environments](http://arxiv.org/abs/2612.11927v1)
  <details><summary>📄 Abstract</summary>
  Video world models hold strong promise for physical AI, interactive simulation, and human-AI collaboration, yet most existing frameworks assume a single agent and viewpoint. Extending world modeling to realistic multi-agent environments faces three challenges: data scarcity and fragmentation between real-world recordings and single-title games, heterogeneous control and event representations across domains, and cross-view adaptation overhead where bespoke cross-view or action modules degrade pre...
  </details>

- **2026-12-07** — Lina Na, Aref Farhadipour, Teodora Vukovic et al. — [Multimodal Keyword Spotting: The UZH-CL Submission to the MISP 2026 Challenge](http://arxiv.org/abs/2612.12641v1)
  <details><summary>📄 Abstract</summary>
  We present the UZH-CL system for the MISP 2026 Challenge on open-vocabulary, tri-modal (text, audio, and visual) query-by-example keyword spotting (QEKS). To overcome the fragility of audio-only systems in noisy environments, we replace the lightweight front-end of the official baseline with the audio and vision encoders of the Qwen3-Omni foundation model. Because the low token rate of Qwen3-Omni compresses temporal information, we introduce a learnable gated fusion module that integrates WavLM-...
  </details>

- **2026-12-07** — Jonas R. Kunst, Daniel T. Schroeder, Mohammed K. A. Abdulzahra et al. — [AI swarms and democracy: Expert forecasts of threats, countermeasures, and opportunities](http://arxiv.org/abs/2612.12012v1)
  <details><summary>📄 Abstract</summary>
  Coordinated networks of AI agents that maintain persistent identities, adapt to human responses, and operate across platforms ('AI swarms') are now feasible, yet their effect on democracy is uncertain. Here, we report a Delphi study in which 63 experts across eight fields proposed threats, countermeasures, and opportunities; 47 rated the 105 statements and 44 re-rated those without consensus. Experts rated 29 of 41 threats as likely within two years, with likelihood unrelated to severity: false ...
  </details>

- **2026-12-07** — Erxin Guo, Jiaxu Kang, Yucheng Huang et al. — [HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks](http://arxiv.org/abs/2612.11989v1)
  <details><summary>📄 Abstract</summary>
  Despite significant advances in humanoid locomotion and manipulation, existing benchmarks primarily evaluate individual skills or their sequential compositions, overlooking the demands of whole-body coordination over long horizons. Hand dexterity and tactile perception, both central to human manipulation, also remain underrepresented. To address this gap, we introduce HumanoidDojo, a comprehensive humanoid loco-manipulation benchmark with tasks designed directly from practical workflows to prese...
  </details>

- **2026-12-07** — Phu Loc Nguyen, Hao Vo, Cuong Ngo et al. — [PhysQuant: A Study of Quantitative Physical Understanding, Control, and Planning in Vision-Language-Action Models](http://arxiv.org/abs/2612.11964v1)
  <details><summary>📄 Abstract</summary>
  Quantitative physical understanding refers to a model's ability to perceive and reason about measurable properties of the physical world, such as object dimensions, spatial distances, and geometric relationships, in metric units. This capability is essential for robotic manipulation, where agents must ground numerical instructions in physical environments and translate them into precise actions. However, existing Vision-Language-Action (VLA) benchmarks primarily focus on semantic and relative sp...
  </details>

- **2026-12-07** — Ahmed Nasri, Ahmed Farrag, M. Usman Rafique — [Time Flies: Preserving Temporal Information in Video LLMs at Ultra-Low Token Budgets](http://arxiv.org/abs/2612.12221v1)
  <details><summary>📄 Abstract</summary>
  Video large language models (Video-LLMs) excel at video understanding, yet processing dense visual-token sequences remains a major computational bottleneck, motivating compression methods that balance efficiency and accuracy. Existing training-free and lightweight learned methods are nearly lossless at 10-30% token retention. However, under extreme compression (1.5-5% retention), fine-grained temporal understanding deteriorates disproportionately. We attribute this to their design, which prunes ...
  </details>

- **2026-12-07** — Sneh Patel, Yuvraj Sehgal, Mahsa Panahandeh et al. — [Let Code Measure, Let the LLM Explain: Answering Kernel Trace Questions with TraceAssist](http://arxiv.org/abs/2612.12143v1)
  <details><summary>📄 Abstract</summary>
  Engineers at Ciena diagnose slow and stuck programs from Linux kernel traces. Reading a trace takes expertise, and a trace is far too large and too interleaved for a large language model (LLM) to read: a model that sees only part of it declines to answer or reports a problem that is not there, and a false alarm costs an engineer hours. We present TraceAssist, an assistant inside Trace Compass in which code measures and the LLM explains. Analyzers compute measured findings from the whole trace; t...
  </details>

- **2026-12-07** — Abhishek Dangodara — [The Quiver associated to certain category of perverse sheaves on $\operatorname{M}_n(\mathbb{C})$](http://arxiv.org/abs/2612.12135v1)
  <details><summary>📄 Abstract</summary>
  Various categories of perverse sheaves often admit interpretations as categories of representations of a quiver, though explicit descriptions of these quivers are often difficult to obtain. A foundational description was established by Lőrincz and Walther in the context of certain $\mathcal{D}$-modules on the variety of $n\times n$ matrices, $M_{n}(\mathbb{C})$. Braden and Grinberg gave a perverse sheaf analogue for coefficients in $\mathbb{C}$. In this paper, we identify the quiver associated w...
  </details>

- **2026-12-07** — Minghao Xia, Yi Pang — [Exact Love Numbers of Reissner-Nordström Black Holes from Harrison Transformation](http://arxiv.org/abs/2612.12072v1)
  <details><summary>📄 Abstract</summary>
  We investigate the static tidal response of higher-dimensional Reissner-Nordström black holes from a symmetry perspective. Timelike reduction of Einstein-Maxwell theory in the static, purely electric sector yields a nonlinear sigma model with an $SL(2,\mathbb{R})$ target-space symmetry, whose Harrison transformation relates neutral and charged black hole solutions. By linearizing this transformation, we construct exact tensor- and scalar-type perturbations of nonextremal Reissner-Nordström black...
  </details>

- **2026-12-07** — Philip F. Hopkins, Emily M. Silich, Jack Sayers et al. — [Multi-Phase Gas Emission in Cool Core Clusters: Evidence for Cosmic Ray-Dominated Cool Cores](http://arxiv.org/abs/2612.12048v1)
  <details><summary>📄 Abstract</summary>
  X-ray strong cool-core (SCC) clusters, like Perseus, often have multi-phase atomic/molecular gas within their CCs ($\lesssim 50$ kpc), which exhibit extreme excitation/ionization properties. In standard models which assume the X-ray emission is entirely thermal, these and other properties of the multi-phase gas are challenging to explain, and require all the cooler gas be highly out-of-equilibrium, emitting in thin surface 'skin' layers, supported by extremely strong magnetic fields ($β\sim 1$) ...
  </details>

- **2026-12-07** — Alexandre de Camargo, Isaac L. Huidobro-Meezs, Eloy Ramos-Cordoba et al. — [Interpretable AI for Physics-Constrained Reduced Density Matrix Functional Discovery](http://arxiv.org/abs/2612.12021v1)
  <details><summary>📄 Abstract</summary>
  Quantum simulations of molecules and materials are becoming increasingly important in chemistry, physics, and materials science. Cost-effective methods that accurately capture electronic correlation effects are essential for describing systems with industrial and technological applications, such as catalysts and functional materials. Recently, reduced density matrix functional theory (RDMFT) has emerged as a promising approach for treating correlated systems, especially within the natural orbita...
  </details>

- **2026-12-07** — Arnaud Delfante, Simon Pekar, Matthieu Vilatte et al. — [The Holographic Weyl-Carroll Anomaly](http://arxiv.org/abs/2612.11897v1)
  <details><summary>📄 Abstract</summary>
  Using BRST methods, we perform an exhaustive classification of the possible local background anomalies of two-dimensional Carrollian field theories defined on a null manifold endowed with a conformal geometry, identifying in particular a mixed anomaly involving Carroll boosts and Weyl transformations. We then show how this classification leads to the centrally extended BMS$_3$ algebra, with initially undetermined central charges. Interpreting the general null manifold as null infinity of a three...
  </details>

- **2026-12-07** — Ryohei Kobayashi, Zhi Li, Beni Yoshida — [Linear interpolation of many-body quantum states needs a long-range quantum channel](http://arxiv.org/abs/2612.11887v1)
  <details><summary>📄 Abstract</summary>
  Linear interpolation between two quantum states, $ρ(p)=(1-p)ρ_a+pρ_b$, plays a fundamental role in quantum information theory. Here, we revisit this elementary operation from the perspective of many-body physics. We show that, when $ρ_a$ and $ρ_b$ have decaying connected correlations and are locally distinguishable, the mixing parameter $p$ cannot generally be changed by any finite-depth local quantum channel, $ρ(p)\not\longrightarrowρ(q)$. Interestingly, this obstruction can arise even when the...
  </details>

- **2026-12-07** — Fu Li — [Attention Dynamics and Context Spectroscopy Theory for Dataset Characterization with Specialized LLM Probes](http://arxiv.org/abs/2612.11863v1)
  <details><summary>📄 Abstract</summary>
  We develop Attention Dynamics and Context Spectroscopy (ADCS), a quantitative theoretical framework that establishes contextual relationships among discrete tokens through attention dynamics and represents their evolution in a continuous frequency domain. Using complementary statistical and neural probes, we demonstrate that dataset characteristics can be quantitatively identified through their projections into probe-specific spectral response spaces. This formulation establishes a foundation fo...
  </details>

- **2026-12-07** — Jiahao Zhao, Fengwei Teng, Haoran Zhang et al. — [A Task-Level Analysis of Terminal-Bench-Science](http://arxiv.org/abs/2612.11203v2)
  <details><summary>📄 Abstract</summary>
  AI agents could help researchers design more effective studies and accelerate scientific discovery. Terminal-Bench-Science 0.1 (TBS) provides a common benchmark grounded in research across five disciplines. Its combination of domain expertise and long-horizon reasoning creates an asymmetry for AI researchers seeking to establish the limits of agent capabilities. With limited scientific domain knowledge, they struggle both to identify the knowledge and core capabilities each task requires and to ...
  </details>

- **2026-12-07** — MarkX Qian, Biao Wu, Yiran Wang et al. — [PaperAvocado: Text-to-SVG Generation for Academic Illustrations](http://arxiv.org/abs/2612.11037v2)
  <details><summary>📄 Abstract</summary>
  Academic methodology diagrams are essential for illustrating model architectures and algorithmic workflows. However, existing generation methods typically produce non-editable raster images and rely on iterative refinement. Direct SVG generation also suffers from globally coupled coordinates, leading to layout errors and disconnected elements. We introduce PaperAvocado, a framework for single-pass generation of editable academic diagrams from methodology descriptions. PaperAvocado adopts a Port-...
  </details>


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 759 |
| prompt-injection | 750 |
| memory-poisoning | 62 |
| tool-use-attack | 188 |
| backdoor | 594 |
| adversarial-attack | 704 |
| privacy-leakage | 4801 |
| steganography | 99 |
| misuse | 1439 |
| red-teaming | 163 |
| vulnerability | 4421 |
| defense | 4405 |
| alignment | 4111 |
| robustness | 4495 |
| watermark | 899 |
| unlearning | 145 |
| agent-safety | 68 |
| benchmark | 81 |
| survey | 499 |
| other | 12663 |

---

📚 **全部 41346 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-10 21:50:43*