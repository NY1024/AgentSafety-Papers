<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-41162-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-10 02:10 ｜ **论文总数 / Total Papers**: 41162（近 30 天 / Recent 30 days: 4572）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 41162 篇论文（含摘要、分类筛选、搜索）/ View all 41162 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 757
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 747
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 62
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 188
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 592
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 702
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4798
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 99
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1436
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 162
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4398
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4384
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4094
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4473
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 893
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 144
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 68
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 81
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 497
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 12587

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 4572 篇，完整 41162 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 4572 papers from the last 30 days (with date, authors & abstract). For the full list of 41162 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 6 papers

- **2026-12-09** — Ahmed Abdelnaby, Mohamed Elmahallawy — [Towards Safe Robotic Perception: A Black-Box Defense Against Typographic and Visual Jailbreak Attacks in LVLMs](http://arxiv.org/abs/2612.14241v1)
  <details><summary>📄 Abstract</summary>
  Large Vision--Language Models (LVLMs) are increasingly deployed in embodied AI and robotic systems, where compromised visual perception can propagate to unsafe downstream decisions. LVLMs remain vulnerable to adversarial visual manipulations such as typographic attacks, visual jailbreaks, and backdoor triggers. However, existing defenses typically require white-box access, adversarial retraining, or large labeled datasets, which excludes proprietary LVLMs and resource-limited robots. We propose ...
  </details>

- **2026-12-07** — Yusuf Hussein, Kobe Sauwens, Tim Van hamme et al. — [Careful with your Decisions: Attacking LLMs with Shared-backbone Decision Models](http://arxiv.org/abs/2612.11370v1)
  <details><summary>📄 Abstract</summary>
  Model providers expose large language models (LLMs) as black boxes, through APIs that return little more than the model's output. This makes attacks such as jailbreaking, prompt injection, and model distillation more difficult and expensive. We show that decision models (DMs) that share a backbone with a provider's LLM are effective surrogates for these attacks. A DM responds to natural language questions by deciding between a user-defined set of options and providing a confidence score alongsid...
  </details>

- **2026-12-07** — Amos Groß, Daniele Lunghi, Jordan Samhi et al. — [Unguided Automatic Jailbreaking](http://arxiv.org/abs/2612.11264v1)
  <details><summary>📄 Abstract</summary>
  Malicious users can manipulate LLMs into producing harmful outputs through crafted prompts, known as jailbreaks. To search the vast prompt space, automated red-teaming prescribes strategies that tell the attacker how to build jailbreaks and fixes an interaction structure that governs how its messages are spread across sessions with the target. Both constraints limit how far the attacker can adapt to the target's responses, a cost prior work has largely treated as negligible. We challenge this wi...
  </details>

- **2026-12-07** — Zonghao Ying, Huize Luo, Wenxin Zhang et al. — [HALO: Jailbreaking Embodied Agents via Hierarchical Abstraction-Level Obfuscation](http://arxiv.org/abs/2612.10967v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in vision-language models (VLMs) have expanded the capabilities of embodied agents, enabling their deployment in human-centric environments such as homes, warehouses, and hospitals. Unlike digital chatbots, whose compromises typically result in harmful text, attacks on embodied agents can cause physical damage and even endanger human lives. However, existing deployments often assume that embodied agents inherit the safety protections of their aligned foundation models. We show th...
  </details>

- **2026-12-07** — Ty Brassington, Himani Paudayal, Mitchell Brown et al. — [HARLEY: Measuring single-turn misalignment under user pressure with matched controls](http://arxiv.org/abs/2612.10623v1)
  <details><summary>📄 Abstract</summary>
  Frontier language models refuse most of clearly harmful requests in a single turn, but users can still pressure them toward biased, deceptive, or harmful responses. Models should resist this pressure and not give in to unverified claim or pretext, while staying helpful on genuine requests. To measure how models handle this balance, we introduce HARLEY, 5,215 contrast sets anchored on real user turns in 17 languages (200 human-reviewed gold sets and 5,015 model-audited silver sets). Each set cont...
  </details>

- **2026-12-07** — Jia-Kai Dong, Zhao Xu, Tong Xie et al. — [Cloak: Acoustic Jailbreak Beats Test-Time Defenses in Large Audio-Language Models](http://arxiv.org/abs/2612.10316v1)
  <details><summary>📄 Abstract</summary>
  Optimization-based acoustic jailbreaks can achieve high attack success against undefended large audio-language models (LALMs), but their effectiveness under test-time defenses remains unclear. We evaluate this transfer by optimizing each adversarial input only against the undefended model, freezing it, and evaluating it without adaptation across four defenses and three LALMs. Under this protocol, we find that existing acoustic perturbation attacks lose much of their effectiveness once defenses a...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 10 papers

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

- **2026-12-07** — Andrei Baroian, Jie Zhang, Avital Shafran et al. — [Obfuscation as the Next Stage of Prompt Injections](http://arxiv.org/abs/2612.11588v1)
  <details><summary>📄 Abstract</summary>
  Prompt injection attacks are typically written in plain text, so anyone who finds one can read what it does. Malware started out the same way, but improved defenses pushed attackers toward ever more sophisticated obfuscation. We show that promptware will follow the same path. We build Dolos, an adversarial image that contains an obfuscated prompt injection targeted at an open model. The image appears benign until an attacker-chosen trigger phrase appears. The agent is then tricked into performin...
  </details>

- **2026-12-07** — Antonio-Gabriel Chacón Menke, Marcos Galván-López — [Keeping Safety Monitors When the Model Changes](http://arxiv.org/abs/2612.11554v1)
  <details><summary>📄 Abstract</summary>
  Linear detectors on an LLM's activations can scan every reply for safety-relevant behaviours, such as harmful content, prompt injection or a drift away from its assistant persona. They are cheap to run and can give a signal before the model finishes replying, which makes them a practical runtime defence for deployed models. A team that relies on these usually scans for multiple behaviours, and each detector works only on the model it was trained on. When the team moves to a different model, for ...
  </details>

- **2026-12-07** — Tamás Vörös — [NXDirection: Bringing the NX-bit to the Residual Stream](http://arxiv.org/abs/2612.11013v1)
  <details><summary>📄 Abstract</summary>
  Indirect prompt injection attacks exploit the absence of any enforced boundary between instructions and data in the shared token stream of a language model. We show that such a boundary is nevertheless encoded as a linear direction in the residual stream, recoverable by per-token difference-in-means on hidden states. Intervening on externally-sourced (untrusted) tokens at inference time, via forward-pass hooks at a small number of layers, yields a training-free defense against indirect prompt in...
  </details>


### 📂 memory-poisoning
*记忆投毒与篡改 / Memory Poisoning & Tampering* — 1 papers

- **2026-12-08** — Rujin Liang, Siyuan Chen, Zhongpu Chen et al. — [Poisoning Multimodal RAG Through Visual Content Alone: Attacks, Analysis, and Defenses](http://arxiv.org/abs/2612.12639v1)
  <details><summary>📄 Abstract</summary>
  Multimodal retrieval-augmented generation (RAG) is vulnerable to visual knowledge poisoning when retrieved images misrepresent query-relevant facts. Prior work on multimodal RAG poisoning largely targets these systems through textual payloads, such as manipulated captions or text embedded in images, and reports aggregate attack success rates (ASRs), which obscure how often poisoned evidence overturns otherwise correct answers. Meanwhile, existing image factuality benchmarks overlook how entity a...
  </details>


### 📂 tool-use-attack
*工具使用攻击 / Tool-Use Attacks* — 2 papers

- **2026-12-07** — Zhongpu Chen, Rujin Liang, Zhenzhu Chen et al. — [What You Scan Is Not What You Consume: Charset-Induced Smuggling in LLM Application Pipelines (Extended Version)](http://arxiv.org/abs/2612.10582v2)
  <details><summary>📄 Abstract</summary>
  Modern LLM applications increasingly rely on external resources, such as knowledge bases and agent skills, to enhance their capabilities. However, this reliance also exposes LLM application pipelines to new security risks. In this paper, we present a measurement study of an attack surface arising from three significant yet overlooked charset-processing gaps between security scanners and downstream consumers. Through an audit of more than 20 systems (e.g., SkillSpector, LlamaIndex) and 13 charset...
  </details>

- **2026-12-07** — Zhongpu Chen, Rujin Liang, Zhenzhu Chen et al. — [What You Scan Is Not What You Consume: Charset-Induced Smuggling in LLM Application Pipelines (Extended Version)](http://arxiv.org/abs/2612.10582v1)
  <details><summary>📄 Abstract</summary>
  Modern LLM applications increasingly rely on external resources, such as knowledge bases and agent skills, to enhance their capabilities. However, this reliance also exposes LLM application pipelines to new security risks. In this paper, we present a measurement study of an attack surface arising from three significant yet overlooked charset-processing gaps between security scanners and downstream consumers. Through an audit of more than 20 systems (e.g., SkillSpector, LlamaIndex) and 13 charset...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 1 papers

- **2026-12-08** — Hao Fang, Mingzu Liu, Xiankai Lu et al. — [Tri-Component Attention Profiling for Training-Time Backdoor Defense in Multimodal Large Language Models](http://arxiv.org/abs/2612.13048v1)
  <details><summary>📄 Abstract</summary>
  Fine-tuning multimodal large language models (MLLMs) on externally supplied data exposes them to backdoor attacks. Existing defenses based on spatial attention concentration struggle with distributed visual and textual triggers, while post-hoc purification requires an additional fine-tuning run. We observe that backdoor activation alters how deep attention heads allocate attention across system instructions, visual tokens, and user queries. This observation motivates Tri-Component Attention Prof...
  </details>


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 6 papers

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

- **2026-12-07** — Chuhan Wang, Bokai Guo, Jingwen Fu — [Population-Driven Evaluation for Automated Local Intrinsic Dimension Estimator Design](http://arxiv.org/abs/2612.10677v1)
  <details><summary>📄 Abstract</summary>
  Developing local intrinsic dimension (LID) estimators that remain accurate across diverse data geometries and finite-sample conditions is a challenging task that requires substantial domain expertise and extensive experimentation. Large language model (LLM)-driven evolutionary program search offers a promising approach to automating this process, where evaluators play a crucial role in guiding program selection and revision. However, LID estimation accuracy depends on factors such as neighborhoo...
  </details>

- **2026-12-07** — Wancheng Zhang, Juan Wen, Wanli Peng — [TRACE: Training-Free Activation-Steered Concept Erasure for Single-Stream Diffusion Transformers](http://arxiv.org/abs/2612.10653v1)
  <details><summary>📄 Abstract</summary>
  Concept erasure in single-stream diffusion transformers is challenging because text and image tokens share attention projections, making parameter-level modification prone to cross-modal interference. While recent efforts like Z-Erase address this coupling through stream-disentangled parameter optimization, they still rely on training additional adapters with limited effectiveness. We introduce TRACE (Training-Free Activation-Steered Concept Erasure), a framework that selectively intervenes on t...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 24 papers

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

- **2026-12-07** — Shuai Liu, Yiyou Han, Xin Wang et al. — [Does LLM Unlearning Really Forget? Auditing Membership via Relative Rank Comparison](http://arxiv.org/abs/2612.10811v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) unlearning aims to make models behave as if selected training examples had not been used, reducing privacy and safety risks while preserving model utility. Membership inference attacks (MIAs) audit unlearning by testing whether forget examples remain distinguishable from held-out examples. The reliability of an unlearning audit therefore depends directly on the strength of the MIA used for evaluation. A weak MIA may fail to separate forget and held-out examples and mak...
  </details>

- **2026-12-07** — Zhongjiang Yao, Shuangshuang Liang, Chun Yang — [The Price of Hiding the Route: Lower Bounds and Mechanisms for Routing Privacy in Mixture-of-Experts Inference](http://arxiv.org/abs/2612.10721v1)
  <details><summary>📄 Abstract</summary>
  Mixture-of-Experts (MoE) language models route tokens to content-dependent expert subsets, exposing routing through batch interference, cache and timing side channels, and network timing. From the first 32 tokens of a WildChat prompt, OLMoE routing reveals user nationality (69\%) and sensitive content (79\%), and distinguishes medical and coding requests from general ones (99\%). Leakage persists during generation and under noisy, single-layer, and identity-free observation. Routing perturbation...
  </details>

- **2026-12-07** — Dongwook Kim, Gyutaek Oh, Hyungjin Chung et al. — [NeuroSync-Bench: A Leakage-Aware Benchmark for Simultaneous EEG-fMRI Representation Learning](http://arxiv.org/abs/2612.10634v1)
  <details><summary>📄 Abstract</summary>
  EEG measures neural electrical activity at millisecond resolution but localizes it poorly, whereas fMRI localizes activity at millimeter scale across the whole brain but only through a hemodynamic response that unfolds over seconds. Simultaneous EEG-fMRI records both from the same brain at the same time, which makes it a natural testbed for multimodal brain representation learning. Public recordings exist, but they differ in file formats, artifact-correction state, timing conventions, and spatia...
  </details>

- **2026-12-07** — Hassan N. Noura, Ola Salman — [IoT-PRISM: CICIoT2023, CICIoMT2024 and CIC IIoT 2025 Rebuilt from Their Packet Captures, with Sender-Derived Labels, Leakage-Controlled Splits and Flow Features for Intrusion Detection](http://arxiv.org/abs/2612.10484v1)
  <details><summary>📄 Abstract</summary>
  CICIoT2023, CICIoMT2024 and CIC IIoT 2025 are widely used intrusion detection benchmarks for IoT, medical-IoT and industrial-IoT networks. The published features of CICIoT2023 and CICIoMT2024 suffer from inaccurate traffic labelling, data leakage and limited feature representation. This work rebuilds the three datasets from their packet captures (4,482,456,728, 687,226,201 and 488,163,230 packets) using a unified extractor and releases them as IoT-PRISM, with four contributions. (1) Labels: each...
  </details>

- **2026-12-07** — Caokai Liang, Xinyuan Qian, Xiangfu Song et al. — [Chameleon: Compute in HE, Re-encode via MPC for Private Transformer Inference](http://arxiv.org/abs/2612.11328v1)
  <details><summary>📄 Abstract</summary>
  Privacy-preserving Transformer inference seeks to protect both user inputs and proprietary model parameters while revealing only the prescribed output. Existing hybrid systems typically evaluate linear operators with homomorphic encryption (HE) and nonlinear operators with secure multiparty computation (MPC), but interactive nonlinear evaluation makes inference highly sensitive to network latency. We present Chameleon, a low-interaction hybrid framework that evaluates all Transformer operators i...
  </details>

- **2026-12-07** — Xiaofeng Mao, Peijia Lin, Shaohao Rui et al. — [LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction](http://arxiv.org/abs/2612.11071v1)
  <details><summary>📄 Abstract</summary>
  Long-form audiovisual video production requires both narrative planning and fine-grained visual-acoustic synthesis, which neither standalone language models nor diffusion transformers achieve alone. We introduce LynnReal-Omni 2.0, an agentic multimodal video framework for native 1080p film production and world interaction. For planning, Omni-Agent adapts a community post-trained Qwen3.8-27B checkpoint via SFT and RLOO into our 27B Omni-Director, handling visual grounding, storyboarding, white-bo...
  </details>

- **2026-12-07** — Anamika Lochab, Sheshera Mysore, Maks Cegielski-Johnson et al. — [Syntheto: Optimizing the Utility of Differentially Private Synthetic Text with Pipeline Search](http://arxiv.org/abs/2612.11466v1)
  <details><summary>📄 Abstract</summary>
  Differentially private (DP) synthetic text enables data sharing and LLM development on private data while providing a formal privacy guarantee to data owners. A rich line of work has developed algorithms for DP computations and data synthesis, and practitioners carefully construct data synthesis pipelines to maximize the utility of synthesized data while satisfying a "privacy budget". Expectedly, no single synthesis method results in the best data for the diverse applications and domains practit...
  </details>

- **2026-12-07** — Ulrich Matter — [Chat-First Data Analytics](http://arxiv.org/abs/2612.11415v1)
  <details><summary>📄 Abstract</summary>
  Using natural language to drive data analysis is an old idea, but large language models (LLMs) have made it suddenly ubiquitous. A widely observed and concerning workflow has users upload a dataset to ChatGPT and ask for an analysis; the model generates and executes code on a remote virtual machine, producing results that are difficult to verify, difficult to reproduce, and incompatible with data-privacy requirements. This paper presents a different approach: chat-first data analytics. It rests ...
  </details>

- **2026-12-07** — Ping-Cheng Ku, Wei-Lun Huang, Giuseppe Argenziano et al. — [TRACE-Mel: a training-free multi-evidence AI framework for explainable and auditable melanoma assessment](http://arxiv.org/abs/2612.11371v1)
  <details><summary>📄 Abstract</summary>
  Existing melanoma classification systems often output a malignancy score without transparent supporting evidence for clinical review. In this work, we propose TRACE-Mel (Training-free Reconciliation Across Complementary Evidence for Melanoma), a framework combining dermoscopic descriptions, quantitative lesion measurements, retrieved similar cases, and pretrained classifier predictions. A local language model combines these sources into a diagnostic assessment and grounded explanation. We retros...
  </details>

- **2026-12-07** — Jeongyeol Lee, Tae-Min Park, Sung-Hyuk Cho et al. — [LibEnc: A Liberty-Native Inductive Encoder for AI-EDA Pipelines](http://arxiv.org/abs/2612.10689v1)
  <details><summary>📄 Abstract</summary>
  Standard-cell information is increasingly used by AI-EDA frameworks, yet existing cell representations are tied to the task or the flow that produces them. As libraries evolve through Design-Technology Co-Optimization, updating a flow-supervised or transductive representation requires repeated design-flow execution or another round of training. We present LibEnc, a self-supervised inductive encoder for combinational cells that follows Liberty's structure: the lookup tables of each pin are aggreg...
  </details>

- **2026-12-07** — Yisen Gao, Boyi Zhang, Hong Ting Tsang et al. — [OntologyBench: Benchmarking How Agents Construct, Utilize, and Refine Ontologies for Enterprise Data](http://arxiv.org/abs/2612.10226v1)
  <details><summary>📄 Abstract</summary>
  Enterprise data agents increasingly rely on an ontology (a structured semantic layer specifying physical schemas, column mappings, and domain concepts) to reason over heterogeneous enterprise data. Although recent work automates ontology construction with large language models (LLMs), no benchmark evaluates built ontologies against data-verified ground truth or measures their downstream impact. We introduce OntologyBench, a benchmark of 109 enterprise data units from four public sources (Power B...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 22 papers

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

- **2026-12-07** — Duc Minh Vo, Jiaxuan Li, Huy H. Nguyen et al. — [SafeGrad: A Severity-Graded Benchmark for Safety Evaluation, Defense, and Attack of Text-to-Image Models](http://arxiv.org/abs/2612.11292v1)
  <details><summary>📄 Abstract</summary>
  Real adversaries do not ask ``is this safe'' -- they escalate gradually, probing defenses one shade of risk at a time. Text-to-Image (T2I) safety benchmarks, by contrast, still ask the binary question, which cannot locate where on the severity spectrum a model's protection fails. We present SafeGrad, a severity-graded benchmark of 1,026 adversarial ladders (4,104 prompt--image--explanation triplets) spanning 11 risk categories: each ladder co-escalates a single scenario through four rungs (L0 Sa...
  </details>

- **2026-12-07** — Kedong Xiu, Weiwei Qi, Tianhang Zheng et al. — [Beyond Steering Vectors: Linear-to-Nonlinear Subspace Transformation for Inference-Time VLM Safety](http://arxiv.org/abs/2612.10652v1)
  <details><summary>📄 Abstract</summary>
  Despite inheriting safety mechanisms from their language backbones, VLMs remain vulnerable to harmful visual inputs due to the modality mismatch between the textual and multimodal activations. To mitigate this mismatch, most existing inference-time steering methods rely on full-space additive translations or subspace projections. However, applying translations across the full activation space may affect safety-irrelevant components, inducing over-refusal or utility degradation. Moreover, additiv...
  </details>

- **2026-12-07** — Meenatchi Sundaram Muthu Selva Annamalai, Jonas Guan, Tom Blanchard et al. — [AI Containment: A Systems Security Perspective](http://arxiv.org/abs/2612.10171v1)
  <details><summary>📄 Abstract</summary>
  As AI agents are increasingly deployed across a wide range of tasks, they have caused several major cybersecurity incidents by taking unintended and harmful actions in pursuit of those tasks. These incidents show that the community's two main interventions, alignment and sandboxing, are insufficient for providing strong security guarantees in practice. We analyze the root causes of these incidents and, building on this analysis, propose a framework for designing \textit{AI agent containment syst...
  </details>

- **2026-12-07** — Sanjana Ramprasad, Pranav Mani, Chenhao Tan et al. — [Many Benign Errors are Better than A Few Severe Ones: Evaluating Hallucination Severity](http://arxiv.org/abs/2612.11636v1)
  <details><summary>📄 Abstract</summary>
  Prior work on evaluating factuality in summarization has largely treated hallucinations as binary property, where content is either supported by the reference or it is not. However, modern LLMs increasingly generate summaries that go beyond the literal source, including inferences and implicatures that are only partially grounded in it. The factual severity of such content can vary widely---from benign reasonable inferences to consequential distortions, and a binary label cannot distinguish betw...
  </details>

- **2026-12-07** — Phillip Howard, Xin Su, Sungduk Yu — [Culture-Dependent Refusal Disparities in Large Vision-Language Models](http://arxiv.org/abs/2612.11496v1)
  <details><summary>📄 Abstract</summary>
  As large vision-language models (LVLMs) are deployed in real-world environments, it is critical to ensure their safety guardrails are robust to the wide variety of visual contexts which they encounter. An LVLM's propensity to refuse potentially harmful prompts (i.e., its refusal response) is a central component to its overall safety behavior. Despite this importance, the sensitivity of an LVLM's refusal response to visual contexts across different cultures has been relatively understudied. To ad...
  </details>

- **2026-12-07** — Hen Davidov, Bat-Sheva Einbinder, Yarin Gal et al. — [Q-Filtered Decoding: Tuning LLMs While Retaining Their Strengths](http://arxiv.org/abs/2612.11172v1)
  <details><summary>📄 Abstract</summary>
  LLMs are highly capable, yet they may still be imperfect with respect to a variety of success criteria, such as safety, contextual faithfulness, or reasoning. Given such a criterion, we seek to take a capable, trained LLM and tune it to increase its rate of successful responses. Raising this rate requires changing the responses that would fail. Changing a response that would succeed is, in contrast, an unnecessary intervention: it cannot raise the success rate, and it risks properties that the c...
  </details>

- **2026-12-07** — Anthony Nguyen, Wenjun Lin, Yan Yan — [Cross-model Refusal Transfer](http://arxiv.org/abs/2612.11053v1)
  <details><summary>📄 Abstract</summary>
  Safety alignment in large language models normally requires post-training repeated from scratch for every new model family. We introduce Cross-model Refusal Transfer (CRT), a gradient-free method that transfers refusal behavior from an aligned donor LLM into an unaligned recipient from a different architecture family. CRT learns an orthogonal map between model spaces to transport and purify the donor's refusal direction, then permanently writes it into recipient MLP weights via closed-form condi...
  </details>

- **2026-12-07** — Samarth Raina, Renjith Prasad Kaippilly Mana, Aayush Ranjan et al. — [SafeSG: Detect Late, Repair Early with Scene Graphs for Safer Next-Scale Autoregressive Image Generation](http://arxiv.org/abs/2612.10820v1)
  <details><summary>📄 Abstract</summary>
  Open-weight text-to-image models can be prompted to produce harmful images, such as graphic violence or nudity, and making them safer without degrading what they draw remains hard. Existing defenses erase unsafe concepts, steer sampling or fine-tune on safety data, but they often remove only part of the harm or alter the scene well beyond it. Even methods that localize their edits do not say which objects made an image harmful, so their repairs cannot be checked and training cannot focus on the ...
  </details>

- **2026-12-07** — Jaehoon Lee, Mingi Jung, Eunji Kim et al. — [How Far Should a VLM Rely on the Query? Calibrating the Reliability of Query Relevance for Visual Token Pruning](http://arxiv.org/abs/2612.10361v1)
  <details><summary>📄 Abstract</summary>
  As Vision-Language Models (VLMs) scale to handle higher resolutions and longer contexts, visual tokens increasingly dominate their prefill computational cost. Recent training-free pruning methods reduce this cost by selecting tokens according to their relevance to the input query, typically measured in a lightweight vision-text embedding space. However, we show that this query-relevance-based selection can inadvertently preserve misleading visual evidence. In particular, query relevance is highl...
  </details>

- **2026-12-07** — Eve Spiro, Sahar Kapasi, Arin Connell et al. — [Useful to Me, Harmful to Society: Young Adults' LLM Use, Purpose Repertoires, and Assessments of Societal Impact](http://arxiv.org/abs/2612.11487v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have become embedded in young adults' academic, professional, and personal lives, yet using these systems does not necessarily mean endorsing their broader impact on society. We conducted a cross-sectional, mixed-methods survey of 357 U.S.-based young adults (ages 18-26) to characterize their self-reported use across intensity, breadth of access, and purpose to examine how these characteristics relate to their perceptions of LLMs' impact on society. Of the 357 partic...
  </details>

- **2026-12-07** — Yanping Wu, Edmond S. L Ho, Dezong Zhao et al. — [ACUC-FM: Anchored Contextual UtilityCalibrated Flow Matching for Multi-Agent Interactive Trajectory Prediction](http://arxiv.org/abs/2612.11458v1)
  <details><summary>📄 Abstract</summary>
  Human-robot interaction and collective behavior understanding draw on multi-agent trajectory prediction in applications such as robot navigation among pedestrians and sports motion analysis. To capture uncertainty in motion prediction, flow matching offers a generative framework for modeling multiple plausible trajectories conditioned on interaction context. However, a key limitation remains: existing models mainly minimize the overall prediction error without explicitly assessing whether neighb...
  </details>

- **2026-12-07** — Qi He, Yiyang Fang, Minghao Liu et al. — [cd1: Reinforcing Causal Diffusion Language Models with Exact Likelihood Policy Optimization over Contiguous Parallel Decoding](http://arxiv.org/abs/2612.11346v1)
  <details><summary>📄 Abstract</summary>
  Causal diffusion language models (DLMs) combine the parallel decoding of diffusion with the tractability of autoregressive models. However, existing practice largely inherits its decoding order and reinforcement learning (RL) objective from bidirectional DLMs, leaving principles specific to the causal setting underexplored. We show that the confidence-based arbitrary order adopted from bidirectional DLMs is harmful, as it lets the model commit leap tokens before the context on their left is deci...
  </details>

- **2026-12-07** — Iulisloi Zacarias, Fin Gentzen, Marla Grunewald et al. — [Checkpoints and Rollbacks: Towards Operational Governance in Agentic AI Networking in 6G](http://arxiv.org/abs/2612.11301v1)
  <details><summary>📄 Abstract</summary>
  The ongoing 3GPP work on 6G places two trends at the center of the mobile system: agentic systems built on large language models (LLMs), and non-terrestrial access. Despite its rapid development, what remains widely unaddressed is the important aspect of operational governance, i.e., how an agent bounds, undoes, and verifies the changes it applies to a running network, including the non-terrestrial network segment, and whether its report of success can be trusted. This paper proposes a hierarchi...
  </details>

- **2026-12-07** — Wei Yang, Zihan Lin, Yiqun Chen et al. — [AgentCR: Self-Improving Agentic Recommendation by Evolving Decision Competence](http://arxiv.org/abs/2612.11277v1)
  <details><summary>📄 Abstract</summary>
  Agentic recommendation introduces explicit preference cognition, semantic reasoning, and multi-agent collaboration into recommender systems. However, richer user understanding does not necessarily translate into effective recommendations, exposing a fundamental gap between preference cognition and decision competence. We argue that self-improving agentic recommendation requires transforming behavioral experience into evolving decision capabilities. To this end, we propose AgentCR, an experience-...
  </details>


### 📂 red-teaming
*红队测试 / Red Teaming* — 2 papers

- **2026-12-08** — Clara Maathuis, Kasper Cools, Danial Hawari — [Agentic AI Red Teaming Framework in the Military Domain](http://arxiv.org/abs/2612.13035v1)
  <details><summary>📄 Abstract</summary>
  As Artificial Intelligence (AI) becomes increasingly embedded in military decision-making and operational systems, developments that take a rigorous and mission-oriented approach to adversarial assessment are necessary. To this end, this research introduces an Agentic AI Red Teaming Framework for the military domain that is designed to capture the security and safety robustness together with the operational trustworthiness of AI systems. It does so by adopting a socio-technical and Systems of Sy...
  </details>

- **2026-12-07** — Sheng Guo, Sheng He, Shuo Li et al. — [Scaling Long-Horizon Cyber Red-Teaming Capabilities for Frontier LLMs](http://arxiv.org/abs/2612.11046v1)
  <details><summary>📄 Abstract</summary>
  In this paper, we provide the principled designs for scaling the red-teaming capabilities (e.g., long-horizon system penetration and exploitation) for frontier LLMs. Genuine cyber red-teaming requires an autonomous agent to operate strictly black-box against live production systems, chain vulnerabilities across segmented networks, disregard non-productive decoy surfaces, adapt exploits to deployment-specific logic, and sustain multi-hour execution. Yet, existing single-vulnerability benchmarks o...
  </details>


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 59 papers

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

- **2026-12-07** — Geoffrey X. Yu, Ryan Marcus, Tim Kraska — [The Case for Synthesizing Dataset-Specific Indexes](http://arxiv.org/abs/2612.11649v1)
  <details><summary>📄 Abstract</summary>
  A longstanding theme in the design of index data structures is specialization: exploiting properties of the workload, dataset, and operating environment to achieve better performance. However, most existing index structures only specialize within constrained human-defined design spaces (e.g., fitting CDF models in learned indexes, or selecting node sizes in an adaptive radix tree). Recent advances in large language models (LLMs) offer an opportunity to take this specialization to the extreme: ca...
  </details>

- **2026-12-07** — Paulo E. Santos, Zachary Cooper-Baldock, Nabil Humphrey — [Can Ocean Dynamics Unlock Near Real-Time Underwater Acoustic Communications?](http://arxiv.org/abs/2612.11612v1)
  <details><summary>📄 Abstract</summary>
  Underwater acoustic communication (UWAC) fails most often not in the modem but in the medium. Links are planned blind to the dynamic ocean structure that governs acoustic propagation. We argue that reliable communications in littoral waters demands a shift from reactive channel estimation to channel planning according to environmental predictions---inferring the channel from the physical state of the ocean before transmission. We present TIDE ACOMMs (Turbulence Inference with Data-driven Engine ...
  </details>

- **2026-12-07** — Zachary Robertson — [AI Safety: How Would We Know? Optimization, Evidence, and Assurance](http://arxiv.org/abs/2612.11547v1)
  <details><summary>📄 Abstract</summary>
  How do we know if an AI system is actually safe: not just in principle or a benchmark, but under deployment and optimization pressure? This book explores this question from the point of view of assurance: developing and assessing arguments for safety claims under explicit assumptions. This often involves composing empirical observations and analysis into valid claims. It begins with model behavior as the unit of analysis, then progressively expands that boundary to agent policies, interaction pr...
  </details>

- **2026-12-07** — Jianqiao Mo, Alhad Daftardar, Gaurav Kuwar et al. — [End-to-End Hardware Acceleration of GKR-Based Zero-Knowledge Proofs for Verifiable Inference](http://arxiv.org/abs/2612.11503v1)
  <details><summary>📄 Abstract</summary>
  Zero-knowledge proofs (ZKPs) enable verifiable inference without revealing private model weights, but generating proofs remains orders of magnitude slower than inference. Provers built on the GKR protocol and SumCheck are widely used for large, layered computations. Existing SumCheck accelerators take input tables that are fixed before proving begins. In GKR-based proving, however, key multilinear-extension (MLE) tables combine circuit data with fresh verifier challenges and must be built during...
  </details>

- **2026-12-07** — Sanghwan Kim, Kristiyan Sakalyan, Leo Schwinn et al. — [Latent Depth Recursion Reveals Post-Training Dynamics in Multimodal LLMs](http://arxiv.org/abs/2612.11435v1)
  <details><summary>📄 Abstract</summary>
  Recent work has shown that frozen large language models (LLMs) can correct their own predictions by re-executing a block of their own layers. Prior methods exploit this recursive structure at inference time, either by searching for the right block to repeat or by training a router to select one. These evaluations target pretrained or instruction-tuned LLMs, whereas deployed models undergo a longer training pipeline that adds multimodal continual pretraining, supervised fine-tuning, and reinforce...
  </details>

- **2026-12-07** — Yulong Ao, Qingliang Zhang, Weitao Li et al. — [MGraph: A Multi-Level Graph-Based System for Observing, Diagnosing, and Simulating Large-Scale LLM Training](http://arxiv.org/abs/2612.11421v1)
  <details><summary>📄 Abstract</summary>
  In large-scale LLM training, distributed synchronization and concurrent streams obscure what truly limits end-to-end performance: delays propagate across devices, while local speedups often fail to shorten step time. Disconnected workload, framework, and hardware measurements further hide whether slowdowns stem from load skew, execution stalls, or hardware faults. Existing tools sit at two extremes: kernel tracers are too heavy for continuous production use and lack end-to-end dependency context...
  </details>

- **2026-12-07** — Jiahao Tian, Qingsong Xie, Zhifeng Li et al. — [AVCache: Cross-Modal-Aware Diffusion Caching for Fast Audio-Video Generation](http://arxiv.org/abs/2612.11383v1)
  <details><summary>📄 Abstract</summary>
  Audio-video diffusion transformers (AV-DiTs) generate video with synchronized audio, but sampling takes dozens of costly dual-stream passes. Training-free caching assumes a single modality, whereas an AV-DiT's streams interact at every block: caching one feeds stale features into the other. We present AVCache, exploiting the streams' compute asymmetry: audio, with negligible step latency, is computed every step, while caching targets the video stream. On skip steps, cached per-layer video-to-aud...
  </details>

- **2026-12-07** — Lars Doorenbos, Juergen Gall — [Activation Space Learning for Out-of-Distribution Detection](http://arxiv.org/abs/2612.11303v1)
  <details><summary>📄 Abstract</summary>
  Recognizing out-of-distribution (OOD) samples is critical for the real-world deployment of machine learning systems, yet current methods for OOD detection largely rely on hand-crafted heuristics that separate seen from unseen classes. In this paper, we take a different approach. Similar to weight space learning, which studies the common structure of neural networks by analyzing and leveraging their parameters, we hypothesize that neural networks also exhibit common structures in their full activ...
  </details>

- **2026-12-07** — Xiaozhe Yao, Saurav Banka, Richard Windesheim et al. — [SandWeaver: A Workload-aware Sandbox Service for Post-training Coding Agents](http://arxiv.org/abs/2612.11230v1)
  <details><summary>📄 Abstract</summary>
  Post-training coding agents using reinforcement learning with verifiable rewards (RLVR) relies on CPU sandboxes to execute agent commands and verify solutions. At scale, provisioning these sandboxes is critical to training efficiency: insufficient CPU and memory capacity stalls expensive GPU-based model execution, while overprovisioning wastes resources. Existing sandbox systems rely on manual configuration or general-purpose resource management that does not account for the dynamic demands of R...
  </details>

- **2026-12-07** — Xuhao Chen, Zhiwei Wei, Yuanben Zhang et al. — [StructGeo: Beyond Element Similarity via Scene Structure Consistency for UAV-Satellite Geo-Localization](http://arxiv.org/abs/2612.11223v1)
  <details><summary>📄 Abstract</summary>
  UAV-satellite geo-localization casts the positioning of unmanned aerial vehicles (UAVs) as a retrieval problem, yet drastic view discrepancies make reliable cross-view representations difficult to learn. Existing methods mainly derive retrieval evidence from the discriminability of individual visual elements, whose appearances frequently recur across regions and thus remain ambiguous; we instead exploit their scene structure, which describes how local scene elements are arranged and provides mor...
  </details>

- **2026-12-07** — Yoonsik Park, Doohyuk Jang, Hyun Ryu et al. — [ClickWise: From Target Presence to Actionability in GUI Grounding](http://arxiv.org/abs/2612.11116v1)
  <details><summary>📄 Abstract</summary>
  GUI agents complete tasks by grounding each instruction to a click. Each click sets up the screen for the next step, so one wrong click can derail the whole task. An agent must therefore know not only where to click but also when not to click. However, existing grounding benchmarks focus on target localization and test refusal only when the target is missing, not when it is visible but blocked by a dialog or disabled. We introduce ClickWise, a benchmark of 3,473 instruction-screenshot pairs from...
  </details>

- **2026-12-07** — Dinglong Fang, Jingcheng Zheng, Hao Zhu et al. — [HOI-GPT: Agentic 4D Hand-Object Reconstruction](http://arxiv.org/abs/2612.11062v1)
  <details><summary>📄 Abstract</summary>
  Reconstructing 4D hand-object interactions from monocular video remains challenging due to severe occlusions, motion blur, rapidly changing contact states, and imperfect object geometry. Existing methods often rely on predefined optimization objectives and stable-contact assumptions, making them vulnerable to ambiguous visual observations and highly dynamic interactions. We introduce HOI-GPT, the first agentic framework that places a multimodal agent directly in the loop of 4D hand-object intera...
  </details>

- **2026-12-07** — Zimo Zhang, Yirui Liu, Zhan Qin et al. — [CrossReplay: Prefix Caching Across Hybrid Language Models](http://arxiv.org/abs/2612.10955v1)
  <details><summary>📄 Abstract</summary>
  In multi-agent workflows, transferring internal states during cross-model communication can spare the receiving model from repeating prefill over context already processed by the sender. For hybrid models, however, existing transfer methods require recurrent states that may be unavailable at intermediate prefix boundaries. We present CrossReplay, to our knowledge the first framework for cross-model prefix caching in hybrid models that reconstructs the recurrent cache on demand at matched prefix ...
  </details>

- **2026-12-07** — Shouang Wei, Shuzhen Bi, Renzhong Li et al. — [Meta-Learning for Token-level Visual Evidence Selection in On-Policy Self-Distillation](http://arxiv.org/abs/2612.10933v1)
  <details><summary>📄 Abstract</summary>
  Recent studies use on-policy self-distillation (OPSD) to address the tendency of multimodal large language models (MLLMs) to overlook critical local details by giving teachers privileged inputs via pixel-level operations such as cropping and magnification. However, constructing evidence from contiguous regions includes irrelevant content and does not assess whether evidence improves learning. We propose TROVE, a meta-learning framework for token-level visual evidence selection. A question-condit...
  </details>

- **2026-12-07** — Zijie Shen, Aiwen Liu, Ahmad Muhammad et al. — [PR-Agent: A Collaborative Multi-Agent System with Proposal-to-Resolution Reasoning for Few-Shot Medical Image Segmentation](http://arxiv.org/abs/2612.10922v1)
  <details><summary>📄 Abstract</summary>
  Few-shot medical image segmentation (FSMIS) aims to segment unseen targets from only a few annotated examples. Existing training-free methods primarily rely on visual correspondence to transfer support annotations, making them vulnerable to appearance variations and visually similar distractors. Although multimodal large language models (MLLMs) provide semantic reasoning capabilities, directly applying them to training-free FSMIS is often unstable and susceptible to hallucinations. To address th...
  </details>

- **2026-12-07** — Zhaoqun Sun, Ningyi Xie, Jinshan Zhang et al. — [Quantum Spectral Adapter: Parameter-Efficient Fine-Tuning of Large Language Models via Spectral-Block Parameterized Quantum Circuits](http://arxiv.org/abs/2612.10917v1)
  <details><summary>📄 Abstract</summary>
  Spectral parameter-efficient fine-tuning exploits the spectral structure of pretrained weights to guide task-specific updates, enabling more effective use of a limited trainable parameter budget. However, broader spectral coverage increases the parameter cost of joint dense transformations. We introduce a multi-block spectral adaptation framework that partitions the leading singular directions into contiguous blocks. Its classical implementation, the Multi-Block Spectral Adapter (MBSA), employs ...
  </details>

- **2026-12-07** — Giordano Cicchetti, Eleonora Grassucci, Danilo Comminiello — [From Global to Dense Representational Convergence: Shared Semantic Geometry Simplifies Vision-Language Connection](http://arxiv.org/abs/2612.10897v1)
  <details><summary>📄 Abstract</summary>
  Recent work on representational convergence suggests that independently trained vision and language models can develop similar semantic geometries despite differing modalities and training objectives. Existing studies, however, have mainly examined global image and sentence embeddings. In this paper, we ask whether this convergence also emerges in the dense patch representations of vision transformers. Using images with detailed pixel annotations, we capture how a broad range of concepts is orga...
  </details>

- **2026-12-07** — Xuefei Julie Wang, Yisong Yue — [How to Train Your Swarm: Counterfactual Credit for Scalable Communication](http://arxiv.org/abs/2612.10834v1)
  <details><summary>📄 Abstract</summary>
  Agent swarms have demonstrated the ability to scale intelligence through parallel computation. In many systems, collaboration emerges from prompting or orchestrator training, and agents are rarely trained to communicate. We ask how much more effective swarms become when agents are post-trained to do so. To this end, we formulate counterfactual message rewards (CMRs) that credit agents for helping others achieve higher task rewards. By exploiting the conditional independence of messages within ea...
  </details>

- **2026-12-07** — Bochong Zhang, Peng-Tao Jiang, Chengcheng Liu et al. — [TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs](http://arxiv.org/abs/2612.10823v1)
  <details><summary>📄 Abstract</summary>
  Diffusion Transformers (DiTs) have strong generative capabilities, but their large parameter counts limit deployment efficiency. Existing depth-pruning approaches reduce model size by removing redundant Transformer blocks directly, often at the cost of degraded generation quality. We propose TinyLoop, a parameter-efficient framework that combines structured depth pruning with selective, weight-shared reuse of retained blocks to recover computational depth. Our key observation is that retained bl...
  </details>

- **2026-12-07** — Xiaoen Lin, Ruijie Ma, Jiaming Liu et al. — [Extracting Parameters from Deep Transformers](http://arxiv.org/abs/2612.10685v1)
  <details><summary>📄 Abstract</summary>
  We recover the attention and feed-forward projection matrices of a deep causal Transformer, up to the transformations that leave its function unchanged, from chosen post-embedding inputs and final residual vectors. Previous work recovered one block and shallow stacks, the deepest with six layers. We separate attention heads from short sequences by exploiting the low rank of their value-output maps, and identify SwiGLU neurons from the first- or second-order variation of the leading response. The...
  </details>

- **2026-12-07** — Yanshuo Ge, Yanzhen Zhou, Qinglai Guo — [VOLT: A Foundation Model for Universal Time-Series Forecasting of Power Systems](http://arxiv.org/abs/2612.10678v1)
  <details><summary>📄 Abstract</summary>
  The rapid deployment of renewable energy resources and the evolving characteristics of load demand have created increasing zero-shot and few-shot forecasting requirements in modern power systems. These scenarios are challenging for conventional end-to-end supervised models, which usually rely on sufficient task-specific historical data. To address this issue, this paper proposes VOLT, a covariate-informed foundation model for universal time-series forecasting of power systems. VOLT supports zero...
  </details>

- **2026-12-07** — Peng Yu, Yuankai Fan, Junxiao Gao et al. — [PD-Flow: Turning Parallel Dataflows into Kernel Holobionts for Unified Multimodal Model Training](http://arxiv.org/abs/2612.10676v1)
  <details><summary>📄 Abstract</summary>
  Unified multimodal models (UMMs) integrate multimodal understanding and generation within a single architecture. Their dual-stream designs expose opportunities for concurrent execution that existing training systems do not exploit: heterogeneous kernels from different streams are data-independent and stress complementary hardware. However, exploiting this potential remains challenging because existing concurrency methods often operate at a coarse granularity without accounting for kernel heterog...
  </details>

- **2026-12-07** — Xiaohai Xu — [TxRCA-Bench: Evaluating Agentic Root-Cause Analysis of EVM Exploits from On-Chain Evidence](http://arxiv.org/abs/2612.10624v1)
  <details><summary>📄 Abstract</summary>
  DeFi exploit transactions offer a well-specified testbed for AI security agents because each incident pairs a deterministic, publicly auditable on-chain event with a documented root cause. We present TxRCA-Bench, a benchmark of 70 real-world EVM exploit transactions spanning eight vulnerability categories on Ethereum and BSC. We evaluate seven frontier AI agent configurations on autonomous on-chain root cause analysis, covering GPT-5 High, GPT-5.3-Codex, GPT-5.4 (High/XHigh), Claude Sonnet 4.6, ...
  </details>

- **2026-12-07** — Kaiqiang Li, Jin Wan, Mingle Zhou et al. — [PointSimAD: Training-free Zero-shot 3D Anomaly Detection via Intrinsic Self-similarity](http://arxiv.org/abs/2612.10611v1)
  <details><summary>📄 Abstract</summary>
  Zero-shot 3D anomaly detection (ZS-3DAD) aims to detect and localize anomalies in unseen object categories without requiring target-category training samples, making it particularly attractive for data-scarce industrial inspection. However, existing ZS-3DAD methods often rely on external auxiliary data to adapt pretrained models to the industrial domain, making their performance sensitive to the distribution of such data. In this paper, we propose PointSimAD, a training-free framework for ZS-3DA...
  </details>

- **2026-12-07** — Chung Tran, Bagus Tris Atmaja, Sakriani Sakti — [Speak Better via Simultaneous Listening and Speaking in Unified Decoder-Only LLMs](http://arxiv.org/abs/2612.10604v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) have recently revolutionized text-to-speech (TTS), enabling natural, high-fidelity synthesis. Yet systems like CosyVoice2 and Spark-TTS need over 100,000 hours of training data, limiting low-resource languages. We argue that for TTS to "speak better," the solution is not just adding data but training with its "listening" counterpart-automatic speech recognition (ASR). Prior work on the Machine Speech Chain (MSC) shows joint TTS-ASR training improves low-resource perf...
  </details>

- **2026-12-07** — Caixing Wang, Fan Zhou, Chao Ying — [Optimal Transfer Learning for Human Preference Scores from Heterogeneous Machine Judges with Application to LLM Rankings](http://arxiv.org/abs/2612.10590v1)
  <details><summary>📄 Abstract</summary>
  Human pairwise comparisons are central to the reliable evaluation and ranking of candidate systems, such as large language models (LLMs), but are costly to collect at scale. Machine judges, including LLM evaluators and reward models, provide abundant auxiliary comparisons. However, their preferences often differ from human preferences and from one another. We propose an adaptive preference transfer estimator (APTE) under the Bradley--Terry model. APTE exploits a common low-dimensional preference...
  </details>

- **2026-12-07** — Zijie Shen, Aiwen Liu, Chengguang Zhu — [SAM2Seq: Object-Aware Multi-Path Reasoning for Few-Shot Medical Image Segmentation](http://arxiv.org/abs/2612.10572v1)
  <details><summary>📄 Abstract</summary>
  Few-shot medical image segmentation (FSMIS) aims to segment target structures using limited annotated support examples. In training-free 1-way 1-shot sequence segmentation, however, a single support image must guide an entire query volume despite cross-subject variation and similar anatomical structures. Although SAM2's memory mechanism naturally fits sequential segmentation by exploiting inter-slice continuity, under such an ambiguous situation, its greedy single-path propagation can be misled ...
  </details>

- **2026-12-07** — Lebin Chen, Ming-Min Zhao, Bin-Bin Wei et al. — [A Unified Framework for Efficient Movable Antenna Position Optimization](http://arxiv.org/abs/2612.10439v1)
  <details><summary>📄 Abstract</summary>
  Movable antennas (MAs) are a promising technology which enables future wireless networks to adapt their array geometry to different communication and sensing requirements. However, MA position optimization is often challenging due to nonconvex objective functions, coupling among antenna positions, and feasible sets with nonsmooth boundaries. To address these difficulties, this paper develops a unified optimization framework for one-dimensional MA arrays that represents diverse communication and ...
  </details>

- **2026-12-07** — Yuqi Ji, Junjie Ke, Kaifan Zhang et al. — [PaCoLA: Guiding Low-Rank Adaptation with Paired-Prototype Completion for Visual Recognition with Missing Modalities](http://arxiv.org/abs/2612.10402v1)
  <details><summary>📄 Abstract</summary>
  Pretrained vision-language models (VLMs) align images and text within a shared feature space to exploit complementary cues, yet their downstream recognition performance degrades under missing-modality conditions in real-world scenarios. Although existing methods encode cross-modal knowledge into shared reconstruction or adaptation parameters, they rarely retain paired correspondences from complete-modality samples for sample-adaptive recovery. To address this limitation, we propose PaCoLA, a low...
  </details>

- **2026-12-07** — Pouya Taghipour, Mahdi Alehdaghi, Nairouz Mrabah et al. — [MFL-HLS: Multi-Fidelity Learning for GNN-Based Quality-of-Result Prediction and Design Space Exploration in High-Level Synthesis](http://arxiv.org/abs/2612.10283v1)
  <details><summary>📄 Abstract</summary>
  Graph neural networks (GNNs) have been widely used for high-level synthesis (HLS) quality-of-results (QoR) prediction and design space exploration (DSE). Despite their effectiveness, GNNs alone are limited by message-passing issues like over-smoothing coupled with complexity of HLS graphs. This motivates more expressive learning frameworks that exploit HLS-specific characteristics and complementary information sources. Most state-of-the-art (SOTA) frameworks directly map graph representations to...
  </details>

- **2026-12-07** — Songze Huo, Xiao-Ming Cao — [Identifying Informative Configurations for Training Machine Learning Potentials](http://arxiv.org/abs/2612.10220v1)
  <details><summary>📄 Abstract</summary>
  Identifying informative configurations is central to data-efficient training of machine learning potentials (MLPs). Model-dependent uncertainty estimates may overlook critical configurations when knowledge of the target system is limited, whereas configurational sparsity does not necessarily imply high training value. Here, we reveal a reversal in the relative effectiveness of configurational density and committee disagreement in identifying large prediction errors as fine-tuning progresses. Exp...
  </details>

- **2026-12-07** — Jiahao Wu, Jie Liang, Zhipeng Cheng et al. — [T-LRM: teporal-aware LRM for multi-view dynamic scene reconstruction](http://arxiv.org/abs/2612.10215v1)
  <details><summary>📄 Abstract</summary>
  Large Reconstruction Models (LRMs) have recently emerged as the dominant paradigm for feed-forward 3D reconstruction. However, existing 3D foundation models are primarily designed for static scenes or monocular dynamic inputs, making them difficult to extend to high-quality multi-view dynamic scene reconstruction. A straightforward frame-by-frame inference strategy is computationally expensive and fails to exploit the strong temporal redundancy inherent in multi-view videos. To address these lim...
  </details>

- **2026-12-07** — Yuhao Song, Chunlin Yang, Hongmei Yao et al. — [Dictionary-based block-encoding for block-sparse matrices](http://arxiv.org/abs/2612.10206v1)
  <details><summary>📄 Abstract</summary>
  Most existing block-encoding protocols are element-wise and do not exploit the block structure of the matrix. Recently, a method has been proposed that can transform a classical differential equation into a Schrödinger-like equation whose Hamiltonian, under a suitable partition, has only diagonal non-zero blocks. Inspired by such Hamiltonians, we develop two dictionary-based block-encoding protocols that exploit this structure, classifying its non-zero blocks either by the encodings of the block...
  </details>

- **2026-12-07** — Yufa Zhou, Xunjian Yin, Yichen Wang et al. — [What Do Imperfect Verifiers Teach Models? Persistent Susceptibility to Reward Hacking](http://arxiv.org/abs/2612.10167v1)
  <details><summary>📄 Abstract</summary>
  Verifiers supply rewards, select answers, and filter the data used to train new models. Scaling reliable verification is a bottleneck for LLMs, yet practical verifiers make systematic errors. When a verifier is biased, what does it teach a model, and what does that model pass on? We study RL with verifiable rewards (RLVR) on plain-text arithmetic, pairing an exact reward function with a biased verifier that rewards wrong answers carrying a marker token (e.g., python). Under the same imperfect ve...
  </details>

- **2026-12-07** — Zhipeng Xue, Zhijie Liu, Zhipeng Gao et al. — [Practical Binary 1-day Vulnerability Discovery via Binary-to-Source Code Matching](http://arxiv.org/abs/2612.10160v1)
  <details><summary>📄 Abstract</summary>
  Detecting vulnerabilities in binary code, such as third-party library packages, is an important task, because many software applications are distributed without source code and only release stripped binary packages. Previous studies achieved promising performance on this task by employing the \textit{binary-to-binary} matching techniques. However, \textit{binary-to-binary} matching heavily relies on the availability of a binary vulnerability database, which is hard to obtain and update. For exam...
  </details>


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 54 papers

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

- **2026-12-07** — Xavier Bellekens — [Cyber Security in the Age of Attack Agents: A Timeline and Analysis of Agentic Offensive Frameworks, 2024 to 2026](http://arxiv.org/abs/2612.11607v1)
  <details><summary>📄 Abstract</summary>
  The emergence of agentic offensive frameworks, i.e., open-source tools which hand the conduct of an intrusion to a large language model, was a remarkable development which, in the second half of 2026, moved from research prototypes to the routine tooling of cyber-criminals and state-linked actors alike. This shift generated a body of reporting which is extremely dispersed and is published by vendors, laboratories, agencies and scanning projects, each utilising its own vocabulary, fingerprints an...
  </details>

- **2026-12-07** — Shubham Patle, Muhammad Zaigham Zaheer, Mustansar Fiaz et al. — [Parallel Instance Decoding for Language-Guided Localization in Aerial Images](http://arxiv.org/abs/2612.11701v1)
  <details><summary>📄 Abstract</summary>
  Earth observation (EO) localization is challenging due to large scene sizes, complex backgrounds, large variations in object scale and varying numbers of target objects. Existing remote-sensing vision-language models (RSVLMs) typically perform localization tasks, such as grounding, detection, and pointing by autoregressively generating bounding-box coordinates. As the object count increases, this step-by-step decoding becomes slow because boxes are produced one at a time and each prediction reli...
  </details>

- **2026-12-07** — Xuwen Chen, Justin Holmer, Shunlin Shen — [Conformal soliton resolution for the 3D energy-critical wave equation: elliptic and geometric equivalences](http://arxiv.org/abs/2612.11685v1)
  <details><summary>📄 Abstract</summary>
  Soliton resolution predicts that a nonlinear wave eventually separates into free radiation and finitely many traveling waves whose shapes are fixed up to translation and rescaling. We study this problem for forward-global solutions of the three-dimensional focusing energy-critical wave equation that remain bounded in the energy space. Our earlier counterexamples exhibit a localized core whose shape continues to change through conformal transformations. We establish that allowing each core to var...
  </details>

- **2026-12-07** — Iryna Kovalchyk, Koen Simonides, Thiago Rios et al. — [LLM-OpBench: Efficient Benchmarking and Selection of LLM Operators for Automated Algorithm Design](http://arxiv.org/abs/2612.11438v1)
  <details><summary>📄 Abstract</summary>
  Large language model-driven evolutionary frameworks such as LLaMEA discover optimization algorithms by using prompts as variation operators. Despite their central role in the search process, these variation operators are chosen ad hoc (typically uniformly at random), and their cost and effectiveness across the search are largely unknown. In this paper, we propose LLM-OpBench a benchmarking methodology for evaluating prompt operators through isolated parent-child comparisons, allowing their indiv...
  </details>

- **2026-12-07** — Yiming Zhu, Jianuo Chen, Shuai Yuan et al. — [Saliency-Conditioned Nonlinear Representation Learning for Infrared Small Target Detection](http://arxiv.org/abs/2612.11300v1)
  <details><summary>📄 Abstract</summary>
  Infrared small target detection (IRSTD) plays a critical role in long-range early warning and low-altitude surveillance. However, many existing IRSTD methods struggle to discriminate dim targets embedded in complex backgrounds, because target-related information is generally used only as a weighting or enhancement signal, while nonlinear mappings are applied uniformly across target and background regions. To tackle this issue, we investigate IRSTD from the perspective of saliency-conditioned non...
  </details>

- **2026-12-07** — Lin Zhu, Junbo Wang, Yuke Li et al. — [OSG: Training-Free Objectness, Semantics, and Geometry Fusion for Zero-Shot Referring Expression Comprehension](http://arxiv.org/abs/2612.11259v1)
  <details><summary>📄 Abstract</summary>
  Referring expression comprehension aims to localize target objects in images based on natural language descriptions. In the zero-shot setting where no task-specific training is allowed, existing approaches often suffer from critical limitations: open-vocabulary detectors tend to generate visually salient but semantically irrelevant proposals, while vision-language models align well with semantics yet fail to resolve spatial ambiguities. To address the issues, we propose a training-free objectnes...
  </details>

- **2026-12-07** — Simone Petruzzi, Maximo Rulli, Asia Beatrice Uboldi et al. — [Where, When, and How to Steer Diffusion Language Models](http://arxiv.org/abs/2612.11158v1)
  <details><summary>📄 Abstract</summary>
  Activation steering edits language model generations without additional training. Compared to autoregressive models, diffusion language models (DLMs) work by unmasking tokens over multiple denoising steps; thus, steering algorithms require simultaneously choosing where to intervene (prompt, committed, or masked tokens), when (at which denoising step), and how (in what direction and with what magnitude). Prior work either fixes these choices by design, tests them in isolation, or evaluates method...
  </details>

- **2026-12-07** — Xianhui Liu, Kunyu Peng, Siqi Jiang et al. — [FuseBack: Fusion-to-Encoder Feedback for RGB-IR Object Detection](http://arxiv.org/abs/2612.11157v1)
  <details><summary>📄 Abstract</summary>
  RGB-infrared (RGB-IR) object detection enables robust perception under adverse illumination by leveraging the complementary properties of visible and thermal imagery. However, existing methods largely follow one-way feed-forward pipelines, in which fused multimodal semantics are used only for downstream detection and never refine the upstream modality-specific representations. Degraded features therefore persist uncorrected and carry spectral noise and background clutter into fusion as cross-mod...
  </details>

- **2026-12-07** — Ruiqing Yu, Jiancheng Pan, Yanxing Liu et al. — [Ground3: Large Multimodal Model for Grounded Detection across Optical, SAR, and Text Modalities](http://arxiv.org/abs/2612.11050v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) are increasingly applied to remote-sensing (RS) grounding, but existing approaches remain confined to text reference-guided grounding; visual reference-guided grounding offers a flexible complement that remote-sensing MLLMs have yet to acquire, particularly across the heterogeneous optical (OPT) and SAR sensing modalities. We therefore propose Multimodal Reference-Guided Grounding, unifying visual- and text-reference-guided grounding across OPT, SAR, and ...
  </details>

- **2026-12-07** — Jichao Xiong, Shuqing Luo, Feng Zheng et al. — [CADS-Eval: A Quality Evaluation Framework for Chinese Ambient Digital Scribing](http://arxiv.org/abs/2612.10545v1)
  <details><summary>📄 Abstract</summary>
  Considering Chinese linguistic features and clinical documentation standards, this study proposes a novel multidimensional evaluation framework for Ambient Digital Scribing (ADS) in real-world Chinese clinical settings. It establishes a clinical text-oriented indicator system and adopts a defect-oriented quantitative deduction model to define error types and severity, enabling fine-grained, interpretable assessment beyond traditional scoring. Based on 200 de-identified multidisciplinary outpatie...
  </details>

- **2026-12-07** — Han Wu, Lu Zhang, Jihao Gu et al. — [Finance Last Exam: Can Frontier Agents Survive Senior Review on Practitioner-Built Financial Work?](http://arxiv.org/abs/2612.10511v1)
  <details><summary>📄 Abstract</summary>
  As frontier AI agents advance on financial QA and structured workbook tasks, maintaining benchmark headroom while staying grounded in real-world economic work remains a central challenge; we show that forward, first-principles construction -- faithfully reproducing core institutional assignments -- naturally yields deeply unsaturated evaluations. We introduce Finance Last Exam, a benchmark of 28 long-horizon tasks (1,346 atomic checks, including 89 hard red-line gates) across five verticals -- P...
  </details>

- **2026-12-07** — Bohua Zhang, Weimin Ouyang, Yi Zhang et al. — [e2RUA: Evaluating and Evolving Vision-Language Robot-Use Agents](http://arxiv.org/abs/2612.10501v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) increasingly serve as the decision-making core of robot agents, yet current evaluations often assess visual question answering in isolation or summarize perception, reasoning, and control through end-to-end task success. We introduce e2RUA, a benchmark and agentic evaluation framework for measuring and improving VLM-driven robot control. e2RUA covers 24 bimanual manipulation tasks under in-distribution, visual, semantic, and behavioral shifts, and failure recovery. ...
  </details>

- **2026-12-07** — Haoyang Zhang, Xiao Pan, Jian Gu et al. — [Vision-Language Model-Driven Methodology for Bridge Drawing Parsing and Construction Safety Risk Assessment](http://arxiv.org/abs/2612.10298v1)
  <details><summary>📄 Abstract</summary>
  Construction safety risk assessment for bridge projects often requires engineers to obtain safety-related information from complex engineering drawings before the assessment can be carried out. In current practice, this information is largely extracted manually, making the process time-consuming and highly dependent on engineering experience. Although recent advances in computer vision and multimodal large language models have created new opportunities for automated engineering drawing interpret...
  </details>

- **2026-12-07** — Feiyang Li, Arijit Khan, Zhan Shi et al. — [GraphToolBench: Benchmarking LLMs for Sequential Graph Comprehension and Conflict Identification in Tool Learning](http://arxiv.org/abs/2612.10184v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have advanced rapidly but still exhibit outdated knowledge, unreliable reasoning, and limited real-world interaction. Tool learning addresses these gaps by enabling models to call external tools across four stages: task planning, tool selection, tool calling, and response generation. Current benchmarks mainly focus on final answer accuracy and do not assess intermediate capabilities such as sequential graph comprehension or quantitative conflict detection between too...
  </details>

- **2026-12-07** — Xingyu Shen, Ankit Raj, Huaiyu Guo et al. — [Which Tool Writes the Bytes? Measuring How AI Agents Produce PDF Documents](http://arxiv.org/abs/2612.10139v1)
  <details><summary>📄 Abstract</summary>
  Byte-level forensics of an AI agent's PDF sees mostly its writer (library, tool or code), not the model. We ran nine models as coding agents in five sandbox images, asking for whole documents, filled templates and new or edited versions of public issuer samples. We read the writer from the bytes of 5,026 PDFs from 6,580 English agent calls. The sandbox bounds the writer: with no PDF library or registry, the three Claude models and GPT-6 Astra wrote raw PDF syntax for every whole document they de...
  </details>

- **2026-12-07** — Yucen Peng, Xibo Ke, Guanpeng Long et al. — [A Contact-Force-Informed Benchmark for Manipulation Relationship Detection in Cluttered Tabletop Scenes](http://arxiv.org/abs/2612.10335v1)
  <details><summary>📄 Abstract</summary>
  Safe object retrieval from dense tabletop clutter requires robots to reason not only about feasible grasps, but also about how removing one object may affect the stability of surrounding objects. Existing manipulation datasets mainly focus on object detection or grasp pose estimation, while providing limited supervision for physics-grounded manipulation relationships in cluttered scenes. Thus, we introduce ManipRelaD, a contact-force-informed benchmark comprising a dataset, a baseline method, an...
  </details>


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 55 papers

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

- **2026-12-07** — Zehan Zheng, Wei Cao, Chenlong Wang et al. — [Code Any Shape: Feedforward 3D Program Generation from a Single Image](http://arxiv.org/abs/2612.11712v1)
  <details><summary>📄 Abstract</summary>
  Most 3D shapes are represented as meshes or other dense formats, which are unstructured and difficult to edit. Code offers a compelling alternative: programs express shapes as structured, editable compositions of parametric operations and can be generated autoregressively by leveraging the priors of large language models. However, existing image-to-program methods are either restricted to mechanical CAD models or rely on iterative render-and-compare agents that incur high inference costs. To bri...
  </details>

- **2026-12-07** — Kevin Vallier, Alejandro Bernardin, Kaveh Pourvand et al. — [The Evolution of the Artificial Pin Factory: Selection Spreads a Division of Labor Among Large Language-Model Agents Where It Pays](http://arxiv.org/abs/2612.11587v1)
  <details><summary>📄 Abstract</summary>
  Our hopes of aligning AI agents with human goals increasingly depend on how their interactions with one another are organized. Yet the organization of AI-to-AI networks will be too complex to design directly. Any viable solution to the alignment problem would have to rely to a very significant extent on social evolution. This paper represents an early step in this endeavor. We placed groups of AI agents in a limited selection environment where we chose the performance benchmark. Within those gro...
  </details>

- **2026-12-07** — Yang Liu, Bo Wang, Enxi Wang et al. — [What Matters Right Now? Unpacking Attention Misalignment in Multi-Turn Human-AI Interaction](http://arxiv.org/abs/2612.11568v1)
  <details><summary>📄 Abstract</summary>
  AI assistants often produce on-topic responses packed with content outside a user's immediate attention, forcing users to sift for what matters. This attention misalignment creates substantial communication friction and collaborative cost. To study this problem, we formulate the User Attention Prediction task and construct a 40,375-turn real-world benchmark, testing whether models can anticipate user focus against the explicit focus in each follow-up reply. This focus falls before the end of the...
  </details>

- **2026-12-07** — Portia Wang, Dan Marshall, Amy Karlson et al. — [It Speaks Like Me, but Can It Speak for Me? Curating Mimetic Agents for Delegated Workplace Communication](http://arxiv.org/abs/2612.11555v1)
  <details><summary>📄 Abstract</summary>
  AI agents are increasingly able to emulate individuals, offering new ways to communicate with others and reflect on oneself. Realizing this vision hinges on understanding how people perceive mimetic agents built to represent them: whether they feel accurately represented, sense the agent as an extension of themselves, and are willing to be represented by it. In this work, we explored how users come to perceive their mimetic agents through auditing hypothetical social responses generated by their...
  </details>

- **2026-12-07** — Hanlin Chen, Chung-Ching Lin, Yuyang Zhao et al. — [HoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generation](http://arxiv.org/abs/2612.11499v1)
  <details><summary>📄 Abstract</summary>
  Image-to-3D scene generation must recover both object geometry and plausible spatial relations. A common diffusion-based pipeline, exemplified by SAM 3D, generates each object separately and assembles the results. This preserves local details, but the lack of strong scene-level constraints often causes floating objects, interpenetrations, missing contacts, or implausible relative scales. Inspired by human designers who plan a layout before placing assets, we introduce HoloCode, a code-centric mu...
  </details>

- **2026-12-07** — Yi Wang, Xincheng Zeng, Sihao Yuan et al. — [LQ-Molecule: Modeling all-atom biomolecular dynamics](http://arxiv.org/abs/2612.11317v1)
  <details><summary>📄 Abstract</summary>
  Advances in biomolecular structure prediction have transformed structural biology, yet understanding the finite-temperature dynamics underlying molecular recognition, conformational transitions and biological function remains a central challenge. Here we introduce LQ-Molecule, a non-Markovian generative model of all-atom dynamics for proteins, non-covalent protein-ligand complexes and nucleic acids. Inspired by the history dependence arising from integrating out solvent degrees of freedom, LQ-Mo...
  </details>

- **2026-12-07** — Vignesh Kothapalli, Vid Kocijan, Abdullah Alchihabi et al. — [Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning](http://arxiv.org/abs/2612.11190v1)
  <details><summary>📄 Abstract</summary>
  Prediction on tabular data is seldom restricted to the table alone. Often it is domain specific information, such as expert domain knowledge, table, column, and task description, that provides valuable signal and complements the tabular data. However, existing models either rely solely on identifying statistical patterns in the data or attempt to combine the external information with the table by serializing its rows into text. Here we introduce Tabular-Language Predictor (TLP), a novel multimod...
  </details>

- **2026-12-07** — Manon Reusens, Sofie Goethals, Nathalie Dens et al. — [Agentic Demand Curves: When Large Language Models Become Consumers](http://arxiv.org/abs/2612.11150v1)
  <details><summary>📄 Abstract</summary>
  As AI agents increasingly make purchasing decisions on behalf of consumers, demand is no longer generated solely by humans. When consumer choices are delegated to Large Language Models (LLMs), a new class of economic decision-makers enters the market, potentially altering demand patterns and market outcomes. Using a pricing study of 40 products from the Twin-2k-500 dataset, we replace 2,058 human respondents with agents and compare aggregate and product-level demand curves. While prior work prim...
  </details>

- **2026-12-07** — Fan Xu, Luis A. Leiva — [Refining Noisy Textual Modifiers for Cultural Heritage Composed Image Retrieval with Multimodal Large Language Models](http://arxiv.org/abs/2612.11049v1)
  <details><summary>📄 Abstract</summary>
  Digital Humanities (DH) researchers use cultural heritage image collections to compare objects and assemble sources for interpretation. Composed Image Retrieval supports this exploration through searching for target images based on a reference image and a textual modifier. We investigate target-conditioned modifier refinement and its sensitivity to simulated textual corruptions on the noisy EUFCC-CIR dataset, which omits visual context and expresses inappropriate transformations due to the use o...
  </details>

- **2026-12-07** — Dohun Lim, Sungchan Kim — [PhysTune: Closed-Loop Physical Alignment of Autoregressive Motion Diffusion](http://arxiv.org/abs/2612.10992v1)
  <details><summary>📄 Abstract</summary>
  Diffusion models generate expressive motion under diverse conditions and increasingly serve as planners for physics-based tracking controllers. When a plan exceeds the controller's capabilities or violates environmental constraints, tracking errors can accumulate over long sequences and disrupt the precise contacts required for human-object interaction. We introduce PhysTune, a reinforcement learning method that fine-tunes a pretrained autoregressive motion diffusion model using feedback from cl...
  </details>

- **2026-12-07** — Wenjie Zheng, Qiming Xie, Jianfei Yu et al. — [Structured Intervention Modeling and Reinforcement Alignment for Cognitive Behavioral Therapy Counseling](http://arxiv.org/abs/2612.10964v1)
  <details><summary>📄 Abstract</summary>
  Amid persistent shortages in mental health services, large language models (LLMs) have emerged as promising tools for psychological counseling support. However, achieving principled, framework-aligned counseling remains challenging: existing LLM-synthesized datasets lack situational fidelity and professional intervention annotations, while standard prompting or supervised fine-tuning alone struggles to internalize structured therapeutic decision-making. To address this gap, we construct CBTDialo...
  </details>

- **2026-12-07** — Xuhang Chen, Yinghao Li, Zhizhao Liang et al. — [OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination](http://arxiv.org/abs/2612.10940v1)
  <details><summary>📄 Abstract</summary>
  Achieving generalizable humanoid loco-manipulation across diverse workspaces remains constrained by the scarcity of high-quality robot interaction data and limited onboard observations. Existing methods, often relying on costly real-world data collection and predominantly egocentric observations, struggle to acquire data efficiently and fail to handle body-aware spatial reasoning. This paper proposes OneExo, a real-to-sim-to-real framework that enables scalable humanoid whole-body trajectory syn...
  </details>

- **2026-12-07** — Viviana Bastidas, Jennifer Schooling — [Human-Oriented AI for Public Value: A Socio-Technical Framework for Designing and Governing AI Systems](http://arxiv.org/abs/2612.10890v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) is transforming the way information systems are conceptualised, designed and deployed in public-sector organisations. Yet, how these organisations govern and manage AI-based systems in socio-technical practice is an open challenge. This paper examines how socio-technical design can align technical architectures of those systems with organisational governance, ethical principles, and public value. We develop the \textit{Human-Oriented AI} framework as a socio-technica...
  </details>

- **2026-12-07** — Soumyajit Pyne, Paritosh Verma — [Approximating the Core: Algorithms, Hardness, and Applications to Pluralistic Alignment](http://arxiv.org/abs/2612.10875v1)
  <details><summary>📄 Abstract</summary>
  We study the existence and computation of fair allocations of divisible public goods, and present an application of our algorithms to pluralistic alignment, in particular, fairly combining the outputs of multiple language models. Our focus is on the core fairness notion and a stronger variant of it, the robust core. The seminal work of Foley [Foley1970] established the existence of allocations in the core for agents under mild assumptions. For monotone concave utilities, Munagala et al. [MSWW22]...
  </details>

- **2026-12-07** — Lang Nie, Guanyu Chen, Yuzhu Tao et al. — [SeamPainter: Learning to Paint around Cutting Seam for Image Stitching](http://arxiv.org/abs/2612.10852v1)
  <details><summary>📄 Abstract</summary>
  Seam cutting serves as an effective approach to eliminate parallax artifacts in image stitching, with the core goal being to find an optimally aligned path within the overlapping regions. However, this method is inherently limited by its reliance on the quality of image alignment. In complex scenes where perfect alignment is difficult to achieve, finding a seam that avoids all visual conflicts (\textit{e.g.}, structural misalignment and color fluctuation) in warped images remains challenging. In...
  </details>

- **2026-12-07** — Tingjun Li, He Guan, Yuxi Wang et al. — [UniScene: A Unified Generative Scene Model for Jointly Predicting Appearance, Geometry, and Semantics from Sparse Views](http://arxiv.org/abs/2612.10796v1)
  <details><summary>📄 Abstract</summary>
  Jointly generating novel-view appearance, geometry, and semantic maps from sparse calibrated RGB observations remains underexplored. We present UniScene, a unified generative framework that models these properties as visual modalities in a shared latent canvas. We use the frozen encoder of a pretrained video generative model to independently map RGB images, color encoded relative depth maps, and palette encoded semantic maps into a common latent space. Their latents are spatially concatenated an...
  </details>

- **2026-12-07** — Sujoy Nath, Aswini Kumar, Archana Yadav et al. — [When Do Agents Go Wrong: A Failure-Centric Evaluation of Agentic Systems](http://arxiv.org/abs/2612.10794v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM) based agentic systems are increasingly deployed for complex, long-horizon tasks involving reasoning, planning, and tool use. Current evaluation benchmarks rely almost exclusively on final task success, treating the agent's decision-making process as a black box. The outcome-centric approach fails to capture execution quality, masking how failures arise during intermediate steps, and obscuring why agents with similar success rates can exhibit substantially different fai...
  </details>

- **2026-12-07** — Donghao Song, Dongxiao Hu, Yaoxu Wang et al. — [RegGraft: Region-Aware Block Reuse in Diffusion Transformers](http://arxiv.org/abs/2612.10774v1)
  <details><summary>📄 Abstract</summary>
  Diffusion Transformers have become a core architecture for high-quality generative modeling, but training them from scratch remains computationally expensive. Prior representation analyses and our Centered Kernel Alignment (CKA) measurements show that pretrained Diffusion Transformers develop contiguous depth-wise regions with high within-region similarity. Motivated by this observation, we study whether pretrained blocks from these regions can be reused as parameter-level initialization units f...
  </details>

- **2026-12-07** — Tianxing Yang, Hua Xu — [Assemble from Motifs: Efficient Training-Free MILP Instance Generation via Agentic Refinement](http://arxiv.org/abs/2612.10684v1)
  <details><summary>📄 Abstract</summary>
  Mixed-integer linear programming (MILP) instances are essential for developing and evaluating modern solvers, yet real-world datasets are often scarce and limited in coverage. Existing MILP instance generators typically reconstruct problem structures, require class-specific generation algorithms, or synthesize formulation code, thereby coupling structural design with program validity and parameter alignment. We argue that the target of generation should instead be an explicit, compositional gene...
  </details>

- **2026-12-07** — Jintong Gao, He Zhao, Dongsheng Wang et al. — [DTA: Decoupled Two-Stage Vision-Language Alignment Method for Long-Tailed Dermoscopic Skin Lesion Classification](http://arxiv.org/abs/2612.10675v1)
  <details><summary>📄 Abstract</summary>
  Skin lesion classification remains challenging due to severe class imbalance and the domain gap between natural and medical images. Vision-language model CLIP offers a promising direction by aligning visual and textual representations. However, our empirical analysis reveals that the domain gap between natural and dermoscopic skin images, while simultaneously optimizing both modalities, leads to suboptimal embedding structures. To address this issue, we propose a Decoupled Two-stage vision-langu...
  </details>

- **2026-12-07** — Chung Tran, Xiaoxue Gao, Sakriani Sakti et al. — [UniGen: Towards Unified Multimodal Generative Modeling for Simultaneous Language-Guided Speech and Image Synthesis](http://arxiv.org/abs/2612.10625v1)
  <details><summary>📄 Abstract</summary>
  Visual and spoken storytelling supports cognitive development and contextual vocabulary acquisition. However, existing approaches that rely on decoupled text-to-image and text-to-speech pipelines can lead to architectural complexity, while recent large multimodal models are unsuitable for resource-constrained environments. To address these limitations, we propose UniGen, a unified and efficient model for generating high-fidelity images and natural speech from textual input. UniGen leverages a sh...
  </details>

- **2026-12-07** — Weichen Yang, Sifan Zhou, Yiwei Gao et al. — [CoordAE: Representing Images as Coordinates for $E^4$fficient Reconstruction and Generation](http://arxiv.org/abs/2612.10521v1)
  <details><summary>📄 Abstract</summary>
  Diffusion transformers have advanced image generation through scalable architectures, improved learning objectives, and representation alignment. However, preserving more image detail in higher-dimensional latents can make their distributions harder to learn, while compensating with larger generators and longer training increases computational cost. This trade-off motivates image representations that support expressive decoding with compact generative variables. We introduce CoordAE, an image au...
  </details>

- **2026-12-07** — Run Ling, Jing Wang, Jian Lu et al. — [EVFGen: Enhancing E-commerce Visual Effects in Video Generation via Reinforcement Learning](http://arxiv.org/abs/2612.10496v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in video generation have achieved remarkable visual fidelity in open-domain scenarios. However, e-commerce visual effects (EVF) videos introduce commercial constraints beyond visual realism, requiring persistent product identity, stable text rendering, and coherent yet persuasive motion design. These constraints reveal a mismatch between reconstruction-based training objectives and the multi-dimensional requirements of EVF videos, which cannot be fully addressed by supervised fin...
  </details>

- **2026-12-07** — Jian Jin, Kai Zhang, Zhenyong Fu et al. — [Toward Semantically-Consistent Tuning-Free Customization for Rectified Flow Transformers](http://arxiv.org/abs/2612.10450v1)
  <details><summary>📄 Abstract</summary>
  Tuning-free customized generation has gained popularity for its efficiency, particularly with the rise of rectified flow transformers. However, it often suffers from semantic inconsistency, degrading both concept fidelity and prompt alignment. We attribute this failure to their tendency for inference-time superficial feature fusion, which is intrinsic to the tuning-free paradigm. In this paper, we propose SemanticFlow for semantically consistent tuning-free customization, introducing explicit se...
  </details>

- **2026-12-07** — Shugang Hao, Lingjie Duan — [Aligning LLMs with Strategic Human Feedback: Truthful Aggregation without Monetary Incentives](http://arxiv.org/abs/2612.10364v1)
  <details><summary>📄 Abstract</summary>
  To better serve users' demands, it is crucial to tightly align LLM-generated content with user preferences. Modern LLM systems (e.g., ChatGPT and Gemini) crowdsource preference feedback from massive users through unpaid channels, where hundreds of strategic votes suffice to shift model rankings. Existing works rely on monetary payment to incentivize truthful feedback, which is structurally unavailable with no payment channel to voluntary labelers. In this paper, we study how to truthfully aggreg...
  </details>

- **2026-12-07** — Yiyang Yao, Shanglin Liu, Xianghui Zeng et al. — [FBD-CLIP: Discriminative Alignment via Foreground-Background Collaborative Decomposition for Long-Text CLIP Fine-Tuning](http://arxiv.org/abs/2612.10258v1)
  <details><summary>📄 Abstract</summary>
  Contrastive Language-Image Pre-training (CLIP) struggles with long-text scenarios where captions are dense and structured, a limitation stemming from its predominantly short-caption training. Inspired by the figure-ground segregation principle in human visual perception, we propose FBD-CLIP, a fine-tuning framework that explicitly separates foreground and background to enhance structured representation of dense visual scenes. FBD-CLIP first performs collaborative decomposition on both visual and...
  </details>

- **2026-12-07** — Zhiyuan Xu, Yaosheng Liu — [Game Agents Are Zero-Shot Robot Agents: Gamified Embodiment Alignment for Contact-Rich Manipulation](http://arxiv.org/abs/2612.10228v1)
  <details><summary>📄 Abstract</summary>
  Prevailing Vision-Language-Action (VLA) paradigms assume dexterous manipulation requires thousands of in-domain robot teleoperation trajectories or policy fine-tuning. Meanwhile, generalist 3D video game foundation agents -- pretrained purely on thousands of hours of commercial PC gameplay via keyboard-and-mouse controls -- already master closed-loop 3D spatial alignment, multi-slice action chunking, and adaptive System-1/System-2 reasoning. We ask: Is a pretrained AAA video game agent already a...
  </details>

- **2026-12-07** — Prajjwal Bhattarai, Tuka Alhanai — [Finite-Sample Feature Recovery and Gradient-Aligned Activation Steering of Personas](http://arxiv.org/abs/2612.10211v1)
  <details><summary>📄 Abstract</summary>
  Rank-1 activation interventions based on steering or persona vectors are an efficient but unreliable way to control the outputs of language models. Their efficacy exhibits substantial variance across concepts and intervention sites, which has been hypothesized to depend on how cleanly the empirically estimated vector is linearly extracted from the noisy activation space. We first make this claim more rigorous by theoretically characterizing the conditions under which a finite-sample difference o...
  </details>

- **2026-12-07** — Yuwen Hao, Junwei Pan, Jin Chen et al. — [More Than a Match: State-Informed Attention for Unified Ranking](http://arxiv.org/abs/2612.10205v1)
  <details><summary>📄 Abstract</summary>
  Unified ranking models use heterogeneous features and behavioral histories as evidence for predicting user feedback. Standard attention selects this evidence through contextualized query--key compatibility, expressing content matching and predictive usefulness through the same score. We introduce RISE (Ranking with Input-dependent State Enhancement), a plug-in attention module that provides an explicit score-level channel for contextual importance. RISE combines Amplitude Modulation (AM), which ...
  </details>

- **2026-12-07** — Xiangpeng Deng, Jie Fu, Wendy Hui Wang — [Compressed Yet More Agreeable? Evaluating and Understanding Impact of Quantization on Sycophancy in Large Language Models](http://arxiv.org/abs/2612.10185v1)
  <details><summary>📄 Abstract</summary>
  Quantization has been widely adopted to enable the efficient deployment of large language models (LLMs), yet its impact on alignment-related behaviors remains poorly understood. In this paper, we present SCALE, the first systematic framework for evaluating and understanding how quantization affects LLM sycophancy. Specifically, we investigate two forms of sycophancy: opinion-driven sycophancy and authority-driven sycophancy. Through extensive experiments on three representative LLMs and four sta...
  </details>


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 54 papers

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

- **2026-12-07** — Suparshva Jain, Shubham Paliwal, Arushi Jain et al. — [Text2Flowsheet: Generating DWSIM-Ready Flowsheets from Natural Language Descriptions](http://arxiv.org/abs/2612.11849v1)
  <details><summary>📄 Abstract</summary>
  Transforming natural language process descriptions into process flow diagrams (PFDs) can streamline engineering workflows, reduce design errors, and accelerate early-stage process development. We present \textit{Text2Flowsheet}, an interactive system that converts textual process specifications into DWSIM-compatible flowsheets, enabling seamless integration with simulation environments for further analysis. Given a process description, the system generates a structured flowsheet in which unit op...
  </details>

- **2026-12-07** — Xiaokun Zhu, Felix Loth, Jens U. Brandt et al. — [Mind the Gap: Isolating, Assessing and Improving Cross-Variate In-Context Learning for Multivariate Time-Series Foundation Models](http://arxiv.org/abs/2612.10921v1)
  <details><summary>📄 Abstract</summary>
  Multivariate Time-Series Foundation Models (TSFMs) are credited with cross-variate In-Context Learning (ICL), yet forecasting benchmarks cannot isolate it: they score within-variate extrapolation (a model's "X-mind") and cross-variate ICL (its "Y-mind") jointly, so neither success nor failure can be clearly attributed. We bridge this evaluation gap with the Noise Test, which silences the X-mind by construction, and Nowcasting, a practical task that carries the question to real data through disjo...
  </details>

- **2026-12-07** — Zikang Shan, Han Zhong, Xiaoyu Chen et al. — [Proximal Actor-Critic](http://arxiv.org/abs/2612.10857v1)
  <details><summary>📄 Abstract</summary>
  Credit assignment drives sample efficiency in reinforcement learning (RL), especially as large language model (LLM) RL shifts toward long-horizon, multi-turn tool use. Although actor-critic methods address credit assignment via a learned value model, critics are largely abandoned in LLM RL because they are difficult to train reliably and rarely justify their cost. We revisit value modeling and identify two root causes of critic failure: a) squared-error regression conflicts with cross-entropy pr...
  </details>

- **2026-12-07** — Shaked Oz, Adi Pick — [Optimizing Topological Mode Transfer in NV Centers with Exceptional Points](http://arxiv.org/abs/2612.10719v1)
  <details><summary>📄 Abstract</summary>
  Open quantum systems can have exceptional points (EPs) in their eigenvalue spectrum, where multiple eigenmodes coalesce. Since EPs are branch points in the instantaneous eigenvalue spectrum, dynamically encircling them in parameter space can lead to eigenstate swapping or returning to the initial eigenstate---depending on the initial state and encirclement chirality. We refer to this class of dynamical state transformations as topological mode transfer (TMT). Although TMT enables, in principle, ...
  </details>

- **2026-12-07** — Rikhiya Ghosh, Himanshu Kumar, Sriram Venkatapathy et al. — [Beyond the Verdict: Measuring the Effect of Semantic Factorization of Safety Judgment](http://arxiv.org/abs/2612.10286v1)
  <details><summary>📄 Abstract</summary>
  Current LLM-as-a-judge systems often output a single safety verdict, which obscures separate decisions regarding policy applicability, violations, severity, and behavior. We study the effect of explicit modeling and inferencing of these decisions on judge model behavior. Across both inference-time prompting and task-specific training, we compare holistic, joint multi-axis, and independent axis-specific judges. Independent axis-specific judges show overall better performance, for both prompting a...
  </details>

- **2026-12-07** — Ben Wooding, Taylor T. Johnson — [Roger? Probabilistic Certificates for Safety-Critical ATC Speech Recognition](http://arxiv.org/abs/2612.10157v1)
  <details><summary>📄 Abstract</summary>
  When a speech-to-text (STT) model transcribes an air-traffic-control (ATC) clearance, the safety question for one transmission is: "for this message, over the noise the very-high-frequency (VHF) radio channel will add, how likely is the decoded content to change?" We give every message its own distribution-free certificate. For each message, model, specification, and channel quality, we count k violations among N=1000 i.i.d. noise draws, giving an exact-binomial upper limit on the probability th...
  </details>

- **2026-12-07** — Chenxi Hu, Zhihao Yang, Ruoxi Jiang et al. — [Make Each Mistake Only Once: Certified Lifting of Reasoning Nogoods across Problems](http://arxiv.org/abs/2612.10620v1)
  <details><summary>📄 Abstract</summary>
  Conflict-driven search for language-model reasoning learns nogoods, combinations of claims that a verifier has shown cannot hold together. These nogoods are tied to the constants of one problem, so a misconception such as averaging two speeds over equal distances is rediscovered in every problem that invites it, and matching them by learned entailment risks pruning valid reasoning. We present Stencil, which lifts each conflict into a stencil, claim patterns with variables and a side condition, k...
  </details>

- **2026-12-07** — Hoonhee Cho, Jae-Young Kang, Youngho Kim et al. — [VM-VLA: Viewpoint-Robust Monocular Vision-Language-Action Model via Multi-View Representation Learning](http://arxiv.org/abs/2612.10381v1)
  <details><summary>📄 Abstract</summary>
  Monocular Vision-Language-Action (VLA) policies offer a simple and deployable interface for robot manipulation, requiring only a single RGB image at inference time. However, they remain highly sensitive to camera viewpoint changes. Even when the scene and language instruction remain unchanged, shifts in camera pose can substantially degrade task performance. This sensitivity arises because fixed-view demonstrations can encourage policies to rely on view-specific appearance cues. We propose VM-VL...
  </details>


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 12 papers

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

- **2026-12-07** — Ajitabh Kumar — [When the Loop Closes: Diagnosing and Repairing RLVR for Small Tool-Use Agents](http://arxiv.org/abs/2612.11854v1)
  <details><summary>📄 Abstract</summary>
  Single-turn reinforcement learning with verifiable rewards (RLVR) is the default recipe for post-training small tool-use agents after supervised fine-tuning (SFT) on distilled trajectories. We report a controlled null result: across seven RLVR objective formulations, spanning token-, sequence-, chunk-, and multi-objective-level ratios, sharing one anchor checkpoint, reward stack, and training budget, no formulation improves over its SFT initialization beyond seed noise. Training telemetry reveal...
  </details>

- **2026-12-07** — Sihan Sun, Shurui Bai — [Assessment of Pre-Service Teachers in Higher Education: Process-Product Evidence Under Generative AI](http://arxiv.org/abs/2612.10710v1)
  <details><summary>📄 Abstract</summary>
  Generative AI can help pre-service teachers (PSTs) produce polished lesson plans without making their planning competence visible. This pilot case study examined whether instructor-scored final lesson plans were corroborated by process evidence in a postgraduate course. All 60 PSTs submitted final plans. We developed an AI agent that scaffolded problem solving and evaluated plans through guidance rather than complete outputs. Agent use was voluntary and generated worksheets, chatlogs, and reflec...
  </details>

- **2026-12-07** — Yiran Zhao, Lu Zhou, Ruyi Chen et al. — [RAIL: Rational- and Human-Anchored Inspection of Cognitive Bias in LLM Multi-Agent Systems](http://arxiv.org/abs/2612.10404v1)
  <details><summary>📄 Abstract</summary>
  LLM-based multi-agent systems (MAS) are increasingly used in open-ended decision-making and simulation tasks, yet final outputs alone do not reveal whether their judgment, updating, negotiation, and action processes are reliable and aligned with application goals. Cognitive bias offers a measurable diagnostic lens for this gap. We introduce RAIL (Rational- and Human-Anchored Inspection for LLM-based multi-agent systems), a framework for diagnosing cognitive bias in MAS. RAIL uses controlled cogn...
  </details>


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 2 papers

- **2026-12-08** — Kaichi Zou, Liang Liu, Zhu Meng et al. — [SORU: Decoupled-Subtraction Unlearning for Text Sequences in Post-Activation Space](http://arxiv.org/abs/2612.12945v1)
  <details><summary>📄 Abstract</summary>
  Machine unlearning aims to reduce the influence of specified training data on a trained model without retraining it from scratch. In text-sequence unlearning, directly optimizing the forget objective can degrade performance on general tasks, particularly when multiple sequences are processed in a single pass. SORU (Subspace Orthogonal Reorganization Unlearning) is introduced as a parameter-efficient framework that extends Task Arithmetic (TA) from fixed weight-space subtraction to adaptive decou...
  </details>

- **2026-12-07** — Mohammad Jaminur Islam, Saminur Islam — [Value Suppression Is Not Evidence of Deletion: Auditing Offline RL Unlearning Against Retained-Data Retraining](http://arxiv.org/abs/2612.11626v1)
  <details><summary>📄 Abstract</summary>
  Offline reinforcement learning trains an agent from a fixed record of past experience. When part of that record must later be deleted, the target is the agent that retraining on the remaining data alone would produce. Retraining is expensive, so recent unlearning methods adjust the existing agent instead. Most offline agents learn a value estimate, which predicts future reward, and a policy, which selects actions. These methods lower the value of the trajectories being deleted, the forget set, a...
  </details>


### 📂 benchmark
*安全评测与基准 / Safety Benchmarks & Evaluation* — 2 papers

- **2026-12-07** — Jaeyoun Choi, H M Sabbir Ahmad, Mingxin Yu et al. — [Rehearse, Then Act: Safe, Constrained Long-Horizon Manipulation with a Digital Twin](http://arxiv.org/abs/2612.12095v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon manipulation under spatial and temporal constraints is challenging because early actions change what later actions can do: a placement that is feasible now can leave too little space or time for the steps that follow. Vision-language models (VLMs) can write robot programs from instructions but rarely anticipate these consequences. We introduce long-horizon tasks with spatial and temporal constraints, in which a state-of-the-art VLM's initial programs often fail. We address this with...
  </details>

- **2026-12-07** — Marlon May, Lisa Dargasz, Jessica Hassibi et al. — [TutelaBench: Evaluating the Safety of LLM Planners for Care Robots Among Simulated Humans](http://arxiv.org/abs/2612.10698v1)
  <details><summary>📄 Abstract</summary>
  Large language models are increasingly proposed as high-level planners for assistant robots, including in caregiving. Existing embodied safety benchmarks place the agent in a world without people, where safety is defined as ``not doing dangerous things''. In care, however, failure often looks different: something necessary is left undone, a commitment is forgotten, or the wrong person's demand prevails. We introduce TutelaBench, a benchmark that places an LLM-controlled agent in simulated elderl...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 5 papers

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

- **2026-12-07** — Vishnu Narayanan Anilkumar, Abhijith Babu, Nandana Thilak — [Can AI Migrate Us to the Post-Quantum Era? A Survey of Trustworthy Cryptographic Asset Discovery, Migration, and Security Assurance](http://arxiv.org/abs/2612.11211v1)
  <details><summary>📄 Abstract</summary>
  Moving an application to post-quantum cryptography requires changes to its code, key formats, protocols, and deployment. Large language models can help with this work, but a successful patch leaves important questions unanswered: were all relevant assets found, were their replacements used correctly, and will the changed system still satisfy its security requirements? We survey AI-assisted cryptographic asset discovery, migration, and verification through these questions. The scoping review cove...
  </details>


### 📂 other
*其他安全相关 / Other Security-Related* — 183 papers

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

- **2026-12-07** — Yushan Wei, Yimeng Chen, Jen-tse Huang et al. — [PATHOS: Evaluating Emotional Narration in LLM-Generated Long-Form News](http://arxiv.org/abs/2612.10880v2)
  <details><summary>📄 Abstract</summary>
  As large language models (LLMs) become embedded across news production and distribution, including writing, editing, agentic journalism, and recommendation systems, they increasingly shape the emotional framing through which news influences public perception and interpretation. We introduce PATHOS, which evaluates emotional narrative in long-form LLM-generated news by combining a controlled, event-matched news corpus and generation protocol, a two-track affective evaluation framework, and segmen...
  </details>

- **2026-12-07** — Raj Firke, Dipesh Walte — [Errors Cascade but Answers Survive: Self-Exciting Error Dynamics in Mathematical Chain-of-Thought Reasoning](http://arxiv.org/abs/2612.11852v1)
  <details><summary>📄 Abstract</summary>
  Chain-of-thought (CoT) prompting treats each reasoning step as causally building on the last, yet the statistical structure of step-level errors remains uncharacterized. We adopt an AR(1) autoregressive framework to quantify step-level error dependence and show that errors in CoT are self-exciting: an error at step t increases the probability of error at step t+1 by 1.4-3.0x across individual models (within-chain permutation test controlling for problem difficulty, p < 2x10^-4), with the AR(1) m...
  </details>

- **2026-12-07** — Ruoliu Yang, Baiang Li, Xin Lin et al. — [Decide Motion Before Pixels: Planning Object Motion for Image-to-Video Generation](http://arxiv.org/abs/2612.10531v2)
  <details><summary>📄 Abstract</summary>
  Image-to-video (I2V) generation predicts how a scene evolves from an image and a text prompt. Current I2V models often generate incorrect motion despite realistic frames. On PisaBench, objects generated by Wan2.2-I2V-A14B take a median of 1.60s to fall half of the real drop, against 0.23s in the real videos. Five open-source models show three further failures: Inertia, ignoring opposite prompts; Confabulation, inventing hands or objects; and Entanglement, coupling camera and object motion. We at...
  </details>

- **2026-12-07** — Kazi Mahathir Rahman, Kazi Yeasir Arafat — [Certified Training Removes Low-Weight Failures of Neural Quantum Error Correction Decoders](http://arxiv.org/abs/2612.11630v1)
  <details><summary>📄 Abstract</summary>
  A surface code of distance d promises to correct every set of up to t = floor((d-1)/2) faults, which is why its logical error rate falls like p^(t+1). Neural decoders are judged by average error rates, which cannot show whether they keep this promise. We check it exactly: counting a fault as one mechanism of the circuit's detector error model, we enumerate every set of one and two faults. Under circuit-level noise, the graph neural network (GNN) decoders of Lange et al. fail on 27 of 1.4 million...
  </details>

- **2026-12-07** — Zijia Wang, Linfeng He, Wenhao Hui et al. — [When Majority Vote Hurts: LLM-Judge Panels Can Trail a Single Judge under Frozen Evaluation Protocols](http://arxiv.org/abs/2612.11523v1)
  <details><summary>📄 Abstract</summary>
  Aggregating multiple large language model (LLM) judges by majority vote, the "LLM-as-a-jury" recipe, is widely assumed to beat any single judge. We test this assumption on adversarial AgentDojo agent-trace evaluation with the panel, judge prompt, and aggregation rule fixed before scoring, and we find the opposite ordering: the five-vendor frontier majority trails a single judge selected on labeled data by cross-fitting by $+0.084$ balanced accuracy (cluster CI $[-.008,.155]$), and trails a judge...
  </details>

- **2026-12-07** — Shi Tang, Sunan Wang — [Full-parameter Extraction of GPT-2](http://arxiv.org/abs/2612.10948v1)
  <details><summary>📄 Abstract</summary>
  We extract GPT-2 small, with 124 million parameters, twelve blocks, 144 attention heads and \(36{,}864\) GELU neurons, using \(7.5\times10^{8}\) queries and about 15 hours on one NVIDIA A100 GPU. In each query, the attacker chooses the input vectors after the embedding layer and receives the float64 logits at the last position. The extraction is functionally equivalent: it recovers all parameters of the model in canonical form, including the readout for all \(50{,}257\) tokens and all \(1{,}024\...
  </details>

- **2026-12-07** — M Azeem ud din Babar, Syeda Qanitah Naqvi, Haider Javed et al. — [Language or Corpus? A Controlled Benchmark of Handcrafted and Pretrained Speech Representations for Cross-Lingual Emotion Recognition](http://arxiv.org/abs/2612.10494v1)
  <details><summary>📄 Abstract</summary>
  Speech emotion recognition (SER) systems lose much of their accuracy when they meet a corpus or language that was absent from training, yet the cause of this loss remains disputed. This study benchmarks eight emotional speech corpora in five languages (11,282 clips, four emotion classes) using handcrafted eGeMAPS descriptors, frozen WavLM-base+, XLS-R 300M, Whisper-small and emotion2vec-base representations, fine-tuned variants of two encoders, and a late-fusion ensemble under within-corpus, cro...
  </details>

- **2026-12-07** — Chaofan Luo, Zihao Yang, Wangbo Yu et al. — [WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](http://arxiv.org/abs/2612.11702v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in LLM-based 3D modeling have made it possible to pair agent-built coarse proxies with video diffusion renderers, enabling a hybrid generation paradigm for interactive video world models. Scaling this paradigm requires models to handle diverse proxy types and varying levels of detail while maintaining consistent appearance across long trajectories and repeated visits. However, existing datasets are limited in scale and cover a narrow range of proxy fidelities and modalities, with...
  </details>

- **2026-12-07** — Jinyuan Zhang — [Outcome-Gated Reread Credit: Zero-Hyperparameter Token-Level Credit Assignment for Grounded RLVR](http://arxiv.org/abs/2612.11646v1)
  <details><summary>📄 Abstract</summary>
  Group-relative RLVR methods such as GRPO and Dr.GRPO broadcast a single scalar sequence advantage uniformly across every token of a failed rollout. In grounded generation (tool-log reporting, API function calling, retrieval-grounded summarization), most failures are mixed: one unsupported value or distractor-row copy invalidates an otherwise accurate response, so uniform negative updates penalize supported facts and valid syntax alongside the error span. We introduce Asymmetric-Reread-GRPO (ARG)...
  </details>

- **2026-12-07** — Alexander Möllers, Marvin Sextro, Cornelius Böhm et al. — [Towards Standardizing H&E Biomarkers with AI: A Pan-Cancer Validation of Prognostic Value in TCGA with HETA](http://arxiv.org/abs/2612.11642v1)
  <details><summary>📄 Abstract</summary>
  H&E-stained slides are the basis of histopathological diagnostics and carry valuable prognostic information, yet the predominantly manual assessment of histomorphological biomarkers limits their value due to limited standardization and scalability. Pathology foundation models now enable accurate, quantitative, reproducible, and scalable AI-based tissue profiling of whole slides. However, the prognostic value of biomarkers derived from such systems has not been validated systematically across can...
  </details>

- **2026-12-07** — Travis A. O'Brien, Ben Kravitz, Paul W. Staten et al. — [A Differentiable Physics-Based Seasonal Forecast Earth System Model Built from Scratch In Less Than a Year](http://arxiv.org/abs/2612.11637v1)
  <details><summary>📄 Abstract</summary>
  Comprehensive Earth System Models (ESMs) take person-millennia to develop and validate, limiting the variety of models available, incorporation of new science, and adaptation to advances in computing. Deep learning neural network models for weather and climate are being developed to speed up these processes, but they have a long way to go before they are trustworthy. Here we demonstrate the creation of a full-fledged physics-based ESM in less than a year by a small team via targeted, systematic ...
  </details>

- **2026-12-07** — Bin Wang, Xinyi Chen, Mengchen Ma et al. — [SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation](http://arxiv.org/abs/2612.11628v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models inherit rich semantic knowledge from pretrained vision-language models (VLMs), yet developing 3D spatial understanding and using it to guide action generation remain challenging. We propose SpaVLA, a spatially enhanced VLA model that connects geometric perception to action generation through explicit, manipulation-relevant 3D spatial understanding. To provide manipulation-relevant spatial supervision, we construct ManiSpatial-565K, a trajectory-aligned 3D spat...
  </details>

- **2026-12-07** — Qi Chen, Dexi Liu — [Co-RAG: Cognitive-Distortion-Aware Retrieval-Augmented Generation for Emotional Support](http://arxiv.org/abs/2612.11526v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-augmented generation can leverage historical support cases for emotional-support response generation. Yet semantic similarity between complete cases is only an indirect retrieval objective: event and topic overlap may dominate without explicitly ensuring that the retrieved case addresses the same cognitive problem. We propose Co-RAG for cases with identifiable cognitive distortions. Rather than adding labels to complete cases, Co-RAG redefines each retrievable entry as a fine-grained c...
  </details>

- **2026-12-07** — Wenxuan Xiao, Xu Cao, Chengcheng Li — [TriviumDB: Resource-Bounded Embedded Vector, Graph, and Document Storage for Agentic Data Engineering](http://arxiv.org/abs/2612.11517v1)
  <details><summary>📄 Abstract</summary>
  Long-running autonomous agents maintain evolving memory across dense embeddings, document attributes, sparse text, and entity-relationship graphs. When an application coordinates separate vector, document, and graph stores, each retrieval stage crosses an API boundary and each store manages its own recovery and memory budget. We present TriviumDB, an embedded Rust storage engine that unifies vector, graph, sparse-text, and document storage under a single NodeId identity, a shared write-ahead log...
  </details>

- **2026-12-07** — Samrendra Roy, Yoon Pyo Lee, Kazuma Kobayashi et al. — [Valid only where tested: language-model agents revising a pumped-loop digital twin for energy systems](http://arxiv.org/abs/2612.11456v1)
  <details><summary>📄 Abstract</summary>
  Digital twins of energy systems, from reactor coolant loops to cooling-water, pumped-storage and district-heating networks, drift as geometry, valves and hardware change. We demonstrate TWINE (Twin With INdependent Evidence), a human-supervised workflow in which language-model agents connect measurement, simulation, gated physical experiments and model revision while people keep approval of every physical action. On an instrumented two-tank pumped water loop, hand-held RGB-D (colour and depth) v...
  </details>

- **2026-12-07** — Joongyeub Yeo, Christopher T. Symons — [Rethinking Tabular Foundation Models for Decision Making with Enterprise Data: Ontology Renormalization for Transferable Representations](http://arxiv.org/abs/2612.11450v1)
  <details><summary>📄 Abstract</summary>
  The next frontier for enterprise AI will include the development of flexible, pervasive systems that can take enterprise-level objectives and automate decision-making in a manner that optimizes for them. Building such systems at scale requires foundation models specifically designed for enterprise data, yet private enterprise tables are generally not accessible as training data for general-purpose foundation models. Moreover, enterprise tables are fragmented across clients, campaigns, and operat...
  </details>

- **2026-12-07** — Mingyu Du, Lu Han, Zhaoqi He et al. — [Silent Unpairing: How Mid-Training Probes Break Same-Seed Comparisons and Can Enable Selection Bias](http://arxiv.org/abs/2612.11286v1)
  <details><summary>📄 Abstract</summary>
  Same-seed comparisons aim to control run-to-run variation in deep learning. An arm-specific mid-training probe can instead advance a random stream or data cursor later consumed by training, silently breaking the intended pairing. For state-pure probes in an otherwise identical deterministic training program, we give a sufficient condition for bitwise trajectory identity, characterize its first update-level violation, and show why a fixed stream offset need not persist. Desynchronization alone ne...
  </details>

- **2026-12-07** — Santiago Acevedo, Giulio Biroli, Alessandro Laio et al. — [Universality in LLM representations](http://arxiv.org/abs/2612.11262v1)
  <details><summary>📄 Abstract</summary>
  It was recently observed that the inner representations of LLMs processing inputs in semantic correspondence, such as translations, develop a similar neighborhood structure, namely, they become ``locally aligned''. However, we still lack an understanding of what information drives the observed convergence between such semantically equivalent representations. Under the Renormalization Group framework from Statistical Mechanics, we decompose the neural activity of LLMs into different length scales...
  </details>

- **2026-12-07** — Maja Stahl, Leon Biermann, Henning Wachsmuth — [Less Is More: Generating High-Impact Essay Feedback via Ranked LLM Revisions](http://arxiv.org/abs/2612.11256v1)
  <details><summary>📄 Abstract</summary>
  Large language models can generate individualized feedback on essays, but simple prompting often yields overwhelming, unprioritized advice that students struggle to act on, thereby limiting the feedback's impact. Acknowledging that students have limited bandwidth for extensive revisions, we propose a multi-step generation approach that produces high-impact feedback by ``reverse-engineering'' targeted essay revisions: Rather than generating feedback directly, our approach first performs a structu...
  </details>

- **2026-12-07** — Xiaoyang Xing, Zhihui Men, Sebastian Stichel et al. — [TunnelWeave: Semantic-Spatial Vision-Language Coupling for Prompt-Free Grounding and Reporting of Tunnel Defects](http://arxiv.org/abs/2612.11248v1)
  <details><summary>📄 Abstract</summary>
  Autonomous tunnel inspection requires recognizing co-occurring defects, delineating their extent, and reporting the visual evidence for each finding. Uneven lighting and moisture can make cracks resemble construction joints, while rare field examples and fragmented annotations limit supervision. We present TunnelWeave, a vision-language framework for prompt-free inspection across thirteen defect categories. Before Qwen3.5-9B processes the image, a coordinate-aware coupling module aligns high-res...
  </details>

- **2026-12-07** — Alessio Borgi, Mario Severino, Andrea Rubbi et al. — [Sheaf-Based Geometric Transport for Structure-Based Drug Design](http://arxiv.org/abs/2612.11198v1)
  <details><summary>📄 Abstract</summary>
  Structure-based drug design (SBDD) requires generative models that produce chemically plausible molecules while capturing the geometric constraints imposed by a target protein pocket. While equivariance ensures that molecular representations transform consistently under rigid motions, it does not prescribe how geometric information is communicated between interacting atoms. Equivariant Graph Neural Networks (EGNNs) encode such interactions primarily through invariant messages and displacement-ba...
  </details>

- **2026-12-07** — Hiuyu Ting, Zhilong Song, Lixue Cheng — [Semantic Decision Models Fused with Crystal Graphs for Materials Property Prediction](http://arxiv.org/abs/2612.11173v1)
  <details><summary>📄 Abstract</summary>
  Accelerating materials discovery requires fast classifiers that combine broad chemical intuition with 3D structural awareness and trustworthy uncertainty estimates. Multimodal and generative large language models (LLMs) bring transferable chemical knowledge, yet they are costly to train, slow to decode, and unreliable when class probabilities must be extracted from free text. Here, we evaluate compact (0.6B-4B) decision models, which bypass text generation to output class probabilities directly,...
  </details>

- **2026-12-07** — Yuji Wang, Jilin Yu, Xiaoyu Wang et al. — [Skill-Routed Agentic Delegation for Tool-Integrated Visual Reasoning](http://arxiv.org/abs/2612.11154v1)
  <details><summary>📄 Abstract</summary>
  Existing Tool-Integrated Visual Reasoning (TIVR) systems predominantly adopt a single-agent ReAct paradigm, where reasoning history, intermediate visual observations, and tool execution traces accumulate within a shared context window. As user queries become more complicated, this increasingly cluttered context degrades planning efficiency and limits scalability on complicated visual reasoning tasks. We present \textbf{SAGE}, a unified agentic harness for scalable TIVR through \emph{skill-routed...
  </details>

- **2026-12-07** — Wenkai Chen, Tianshu Li, Wenyong Huang et al. — [CATS: Evaluating Agentic LLMs Without Rollouts via Capability-Aware Trajectory Scoring](http://arxiv.org/abs/2612.11019v1)
  <details><summary>📄 Abstract</summary>
  Standard LLM agent evaluation relies on costly live rollouts that primarily capture coarse-grained agentic capabilities and are impractical for unadapted base models. Recent work replaces rollouts with static trajectory scoring via next-token prediction, yet still struggles with fine-grained capability diagnosis and evaluation efficiency. To bridge this gap, we introduce Capability-Aware Trajectory Scoring (CATS), a zero-rollout framework for efficient, fine-grained capability diagnosis across b...
  </details>

- **2026-12-07** — Tiberiu Boros, Radu Chivereanu — [From Raw Text to Universal Dependencies Revisited: Monolingual Versus Mmultilingual Models Using Parameter-Efficient Training](http://arxiv.org/abs/2612.10975v1)
  <details><summary>📄 Abstract</summary>
  This paper revisits raw text processing to Universal Dependencies (UD) by evaluating DeBERTa-v3-large combined with parameter-efficient fine-tuning (PEFT). We implement an end-to-end pipeline, featuring a custom tokenizer, POS tagger, lemmatizer, and a biaffine dependency parser-enhanced by adapter modules. We investigate two core questions: (1) how effectively DeBERTa-v3-large performs with adapters on monolingual UD treebanks, and (2) whether adapter-based tuning enables unconditioned, fully a...
  </details>

- **2026-12-07** — Shuai Lyu, Guoxin Zhang, Ruiling Gao et al. — [PLD-Prune: Training-Free Visual Token Reduction via Pseudo-Label-Guided Logit Decomposition](http://arxiv.org/abs/2612.10826v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) typically encode images into hundreds or thousands of visual tokens, whose substantial redundancy incurs considerable computation and memory overhead during LLM inference. Existing training-free token pruning methods mainly rely on saliency, vision-text similarity, or attention weights. However, these signals may not reliably identify visual evidence aligned with the model's answer prediction. We propose PLD-Prune, a training-free visual token pruning method that se...
  </details>

- **2026-12-07** — Tairan Dan — [When Failures Are Treated as Successes: A Contract-Guided Study of Agent Integrations](http://arxiv.org/abs/2612.10809v1)
  <details><summary>📄 Abstract</summary>
  When an agent framework converts a failed tool result between protocol and runtime formats, the converted object can keep its error text while the host framework treats the call as successful. Across nine conversion paths in five open-source implementations (Microsoft Agent Framework Python and Go, Google ADK, LlamaIndex, and BeeAI TypeScript), we combine contract analysis with three matched executions: a failed tool call through the original converter, the same failure routed through the host's...
  </details>

- **2026-12-07** — YuJia Hu, LuYao Wang, JingYi Yuan et al. — [JoyInside-Perception-VL: Two-Stage Predictive-Encoder Self-Distillation for Codec-Based Video-Language Models](http://arxiv.org/abs/2612.10616v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) have made substantial progress in video understanding and can support proactive interaction by interpreting successive visual observations. However, encoding each frame independently can increase response latency by introducing redundant visual tokens for unchanged scene content. The challenge is to reduce this redundancy while preserving subtle changes that reveal brief actions or state transitions. We introduce JoyInside-Perception-VL, a codec-based VLM that retai...
  </details>

- **2026-12-07** — Yuhang Yan, Xuning Tan, Junsheng Yao et al. — [DisasterSAGE: Evidence-to-Action Learning for Disaster Response from Remote Sensing](http://arxiv.org/abs/2612.10599v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) have shown promising capabilities in understanding remote sensing imagery, but disaster response requires more than visual recognition or question answering. Turning complete visual evidence into verifiable, rule-constrained decisions remains difficult because current supervision rarely records how evidence is grounded, computed, and converted into actions. To address this gap, we introduce DisasterSAGE, an Evidence-to-Action (E2A) framework for disaster reasoning. ...
  </details>

- **2026-12-07** — Hongyu Yan, Jiahang Cao, Hang Lai et al. — [LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator](http://arxiv.org/abs/2612.10559v1)
  <details><summary>📄 Abstract</summary>
  Robot policy learning requires extensive interaction, yet exploration on physical hardware is costly and poses safety risks. A substantial sim-to-real gap limits the transfer of policies trained in physics-based simulators. To address these challenges, we introduce LinearEWM, a video world model that acts as a fast, closed-loop simulator for robot manipulation. Given a sequence of end-effector poses and gripper states, it predicts what the head camera and the two wrist cameras will see next. Our...
  </details>

- **2026-12-07** — Qian Guo, Yajing Wu, Yongqiang Tang et al. — [MuR2: Mutually Guided Retrieval and Reasoning in GraphRAG for Knowledge Graph Question Answering](http://arxiv.org/abs/2612.10481v1)
  <details><summary>📄 Abstract</summary>
  Graph-based Retrieval-Augmented Generation (GraphRAG) supports Knowledge Graph Question Answering (KGQA) by retrieving relational evidence with a Graph Neural Network (GNN) for Large Language Model (LLM) reasoning. However, in most GraphRAG frameworks, retrievers and LLM reasoners often make key decisions at separate stages, which can leave evidence selection semantically misaligned with the reasoner's interpretation of the question. To this end, we propose MuR2 (Mutually Guided Retrieval and Re...
  </details>

- **2026-12-07** — Shihao Zhou, Feng Yan, Jialong Peng et al. — [MXI-PhysICL: Adapting Robotic Manipulation to Unseen Physics from Routine Interactions](http://arxiv.org/abs/2612.10457v1)
  <details><summary>📄 Abstract</summary>
  Adapting manipulation to unseen mass, payload offset, and friction typically requires exploratory probing or online rollouts, yet visuomotor in-context learning (ICL) treats prompts as semantic demonstrations and fails when identical shells hide distinct mechanics. In routine workflows, lifting an object exposes load offset through wrist torque, and a clearing push reveals friction through sliding deceleration. We introduce Phys-ICL to compose routine interaction histories with fixed weights and...
  </details>

- **2026-12-07** — Keda Tao, Yuxuan Wang, Zhenghao Xing et al. — [ParaOmniAgent: Towards Native Omnimodal Agent with Active Tool Use and Parallel Collaboration](http://arxiv.org/abs/2612.10424v1)
  <details><summary>📄 Abstract</summary>
  Long-form video understanding requires localizing and integrating sparse evidence within a constrained context budget, where passive perception offers limited flexibility for acquiring query-relevant observations. Although video agents inspired by "thinking with images" introduce interactive visual tools, many still rely on coarse initial frame scans to localize candidate regions, which has challenged the resolution of the fundamental trade-off between temporal coverage and sampling density. To ...
  </details>

- **2026-12-07** — Chenhua Fan, Xuanyu Cao, Honghao Wei — [Distributed Natural Policy Gradient Primal-Dual Methods for Constrained Multi-Agent Reinforcement Learning](http://arxiv.org/abs/2612.10422v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent systems arise in many real-world applications, including connected vehicles, robot teams, and wireless networks. Distributed reinforcement learning enables agents in these systems to learn coordinated policies using local observations and communication with their neighbors. In many applications, however, agents must also satisfy safety or resource constraints defined at the system level. Enforcing such constraints is challenging because no agent can evaluate the global cost from its ...
  </details>

- **2026-12-07** — Zipeng Wang, Zehao Wu, Dan Xu — [VSurf: Feed-forward Visual Surface Learning with Structured Scene States](http://arxiv.org/abs/2612.10398v1)
  <details><summary>📄 Abstract</summary>
  Recovering coherent 3D surfaces from multi-view images is a fundamental task in computer vision. Existing visual geometry transformers produce redundant and potentially inconsistent per-view pointmaps, while methods based on spatially unstructured global states struggle to preserve fine-grained geometric details. In this work, we introduce VSurf, a feed-forward framework that reconstructs coherent 3D surfaces from unposed multi-view images. VSurf consolidates noisy multi-view geometry prediction...
  </details>

- **2026-12-07** — Jingbing Wang, Zihan Liu, Yan Yan et al. — [Learning Semantic and Co-engagement Aware Embedding for Item-to-Item Recommendation](http://arxiv.org/abs/2612.10396v1)
  <details><summary>📄 Abstract</summary>
  Item-to-item (I2I) recommendation retrieves and recommends items related to those a user has previously engaged with. Its effectiveness depends on item embeddings. Beyond capturing the semantic content of an item, a high-quality embedding should also encode the collaborative signals reflected in user behavior. Specifically, it should place two items close when they are likely to attract similar engagement, even if their content is not similar.   To this end, we propose an I2I embedding model bui...
  </details>

- **2026-12-07** — Xinpeng Shen — [Grounding Safety Principles in Task-Specific Constraints](http://arxiv.org/abs/2612.10243v1)
  <details><summary>📄 Abstract</summary>
  A tool-using agent can follow every rule it writes for a task and still violate the safety principle those rules were meant to preserve. We trace a single requirement from the agent's identification of the object and operation a principle governs, through the constraint it writes, to the action it submits. An execution that satisfies the entire draft while violating the original requirement establishes that protection was lost in the draft. An action that violates a requirement the draft retaine...
  </details>

- **2026-12-07** — Changsong Wen, Kele Shao, Yannian Gu et al. — [EvoSight: Learning from Self-Verification for Evolving Visual Agents](http://arxiv.org/abs/2612.10223v1)
  <details><summary>📄 Abstract</summary>
  Visual agents use tools to inspect images and perform numerical computations, incorporating the resulting evidence into multi-step reasoning. However, incorrect visual premises can still produce precise, internally consistent computational results, allowing perceptual errors to propagate through subsequent reasoning. To address this problem, we propose EvoSight, a self-evolving visual agent equipped with a self-verification harness to detect and correct such errors. The harness coordinates paral...
  </details>

- **2026-12-07** — Weijian Jiang, Hongyu Yu, Wan-Jian Yin — [Quasi-Static Approach to Solid-Solid Nucleation](http://arxiv.org/abs/2612.10209v1)
  <details><summary>📄 Abstract</summary>
  Resolving atomic-scale nucleation in solid-solid phase transitions is a formidable challenge that typically relies on computationally expensive dynamical simulations. Here, we introduce an efficient quasi-static approach that extends classical nucleation theory by explicitly incorporating both the concerted energy barrier at the nucleus core and the interfacial strain energy. Our framework accurately predicts critical sizes, nucleation barriers, and transition pathways for benchmark systems like...
  </details>

- **2026-12-07** — Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu et al. — [Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](http://arxiv.org/abs/2612.11498v1)
  <details><summary>📄 Abstract</summary>
  Humanoid robots need to coordinate locomotion, posture, and dexterous hand actions in human environments, yet collecting demonstrations by teleoperation is costly and hard to scale across embodiments. Simulation is a scalable alternative, but existing humanoid benchmarks assemble scenes from modeled assets rather than real deployment spaces, lack visual and geometric fidelity, focus on rigid and articulated objects, and rarely support cross-embodiment or cross-scene evaluation. To address these ...
  </details>

- **2026-12-07** — Youssef Mohamed, Imran Razzak, Xiuying Chen — [Rosheta: Can Vision-Language Models Read What Pharmacists Read? A Benchmark for Handwritten, Code-Switched Prescriptions](http://arxiv.org/abs/2612.11437v1)
  <details><summary>📄 Abstract</summary>
  Misread handwritten prescriptions harm patients, yet no one has measured against an expert standard whether vision-language models (VLMs) can read them, meaning recover a complete, structured medication order rather than a transcript of the ink. We present Rosheta: 2,000 real handwritten Egyptian prescriptions (6,651 medication items, 89% Arabic-English code-switched) with pharmacist-verified gold annotations and validated field-specific scoring. We evaluate 20 open and closed VLMs against three...
  </details>

- **2026-12-07** — Chongkei Chang, Zhidong Deng — [AnyWM: One World Model Reads Any VLA's Trajectory to Anticipate Hidden Motion](http://arxiv.org/abs/2612.11135v1)
  <details><summary>📄 Abstract</summary>
  When a ball rolls into a tunnel, a person does not wait for it to come out, but reaches for the exit. Vision-language-action (VLA) models, despite rapid progress in general-purpose manipulation, still struggle with such objects that keep moving while temporarily out of sight. The robot must infer the object's motion before it disappears, move in advance to where it will reappear, and grasp it the moment it does. We present AnyWM, a standalone world model that enables any VLA to manipulate such o...
  </details>

- **2026-12-07** — Dongzhan Zhou, Xinchi Zhou, Ming Yang et al. — [RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design](http://arxiv.org/abs/2612.11103v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents (RUAs) built on large language models solve diverse manipulation tasks without task-specific training, but remain too slow for practical deployment: a single episode often takes tens of minutes, with roughly 80% of total time spent in single-stream token decoding. Optimizing the agent harness alone cannot deliver deployable speed without dedicated low-latency serving. We therefore co-design both the accelerator and the agent harness around this memory-bandwidth bottleneck. On th...
  </details>

- **2026-12-07** — Honglin Zhang, Xvyuan Liu, Zhaolu Wang et al. — [R$^2$SI: Recursive Robot Self-Improvement for Generalizable Embodied Agents](http://arxiv.org/abs/2612.11024v1)
  <details><summary>📄 Abstract</summary>
  Robot agents can recover from a failed attempt, but improving later tasks requires retaining the correction in a form that applies to new objects and scenes. We present R$^2$SI (Recursive Robot Self-Improvement), which revises the shared instructions, Python tools, and execution settings used by one robot agent across tasks. The reasoning and policy model weights remain fixed. The Robot Agent uses a retrieved demonstration as a task example and shared Skills as instructions for operation, verifi...
  </details>

- **2026-12-07** — Jiajun Zhu, Tianzhen Wang, Bin Wu et al. — [Alibaba Cloud DMS: An Agent-Native Gateway for Database Access Governance](http://arxiv.org/abs/2612.10717v1)
  <details><summary>📄 Abstract</summary>
  AI agents increasingly query and modify enterprise databases, requiring access governance across context retrieval, SQL verification, and execution. Existing tools enforce permissions or block unsafe requests, but rarely guide an agent's next step, recheck policies after confirmation or approval, or report runtime restrictions in a structured form. We present an extension to Alibaba Cloud Data Management Service (DMS) that governs database access across four stages: agent authentication, safe ge...
  </details>

- **2026-12-07** — Ilyass Taouil, Jim Yun-Jin Li, Tuba Girgin et al. — [EMBODY: From Egocentric Human Demonstrations to Whole-Body Humanoid Loco-Manipulation](http://arxiv.org/abs/2612.10702v1)
  <details><summary>📄 Abstract</summary>
  Egocentric videos are a scalable source of everyday loco-manipulation demonstrations that anyone can record during daily life. Learning from them, however, requires reconstructing partially observed human-object interactions and adapting human motion to the robot's physical constraints. We present EMBODY, to our knowledge the first method to produce physically plausible, dexterous whole-body loco-manipulation of both rigid and articulated objects for a humanoid, learned from egocentric videos al...
  </details>

- **2026-12-07** — Ruozhen He, Qihua Dong, Nisarg A. Shah et al. — [ActionCap: Robot Action Logs as Free Supervision for Motion Captioning](http://arxiv.org/abs/2612.10647v1)
  <details><summary>📄 Abstract</summary>
  We propose ActionCap, a framework for motion captioning that leverages action logs from teleoperated robot video as free supervision. Unlike generic video captioners, a motion captioner is able to generate detailed descriptions about how objects are being manipulated and moved. A captioner trained with ActionCap can describe how far a robot arm gripper travels, in which direction, and when the gripper has closed. These generated descriptions could help automatically scale up annotations for robo...
  </details>

- **2026-12-07** — Alvin Zhu, Mengda Xu, Yifan Hou et al. — [Dex-DAgger: Correcting Dexterous Hand Policies with a Compliant Active Leader Glove](http://arxiv.org/abs/2612.10550v1)
  <details><summary>📄 Abstract</summary>
  Human-in-the-loop DAgger improves a robot policy by training on human corrections of its failures. Correcting a dexterous hand requires feedback of the policy's intended action and of the hand's contact with the object. A takeover replaces the policy's command with the human's and conveys nothing about the policy's intention. The command can then jump and disturb a grasped object, and the human can introduce large motion strategy changes. We present Dex-DAgger, a remote compliant DAgger system f...
  </details>

- **2026-12-07** — Jaewon Youm, Jimin Lee, Jinwoo Shin — [ToaSt: Touch as a State for Agentic Robot Manipulation](http://arxiv.org/abs/2612.10533v1)
  <details><summary>📄 Abstract</summary>
  Frontier vision-language models (VLMs) such as GPT-6 Astra have recently emerged as capable robotic agents, but it remains unclear how best to provide them with tactile sensing, which is essential for contact-rich manipulation. While recent work shows that providing raw tactile images directly to the VLM improves performance, doing so increases the cost of every decision. More fundamentally, raw tactile images are poorly suited for code-generating robotic agents as programs cannot directly evalu...
  </details>

- **2026-12-07** — Ziyao Zeng, Xinlei Yu, Yipeng Gao et al. — [RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation](http://arxiv.org/abs/2612.10470v1)
  <details><summary>📄 Abstract</summary>
  Robots can learn manipulation in simulation, but articulated assets suitable for robotic interaction remain scarce. We present RoboCodeVerse, which generates simulation-ready articulated assets through 3D coding. A coding model writes each asset as a program, while a physics simulator verifies its operability and provides quantitative feedback for iterative refinement. Removing the simulator from the generation loop reduces the asset verification rate from 51.0% to 7.5%. Because each asset is a ...
  </details>

- **2026-12-07** — Honglei Jin, Haoyang Yu, Wenshuo Chen et al. — [CARIO: Coding Agents for Long-Horizon Mobile Manipulation](http://arxiv.org/abs/2612.10357v1)
  <details><summary>📄 Abstract</summary>
  Coding agents built on multimodal large models pursue a goal over many turns by inspecting state, calling tools, and writing programs. Robot systems that use such agents usually add extra structure around them, such as staged workflows, skill libraries, or separate agents that build tools, and it remains unclear how far a general coding agent can go on its own. We study a design we call simple agent, strong tools and present CARIO (Coding Agents with Robotic Interfaces for Operations), in which ...
  </details>

- **2026-12-07** — Jiahui Zhao, Yueyao Si, Yeying Jin et al. — [Sisyphus Never Stops: Task-Agnostic Object Reset Toward Unattended Real-Robot Manipulation](http://arxiv.org/abs/2612.10240v1)
  <details><summary>📄 Abstract</summary>
  Scaling real-world robot manipulation is limited by manual resets: between trials, a human must return every manipulated object to its place. We present Sisyphus, a task-agnostic object reset framework for physical robots. Our key observation is that reset takes only a few types of motion, dominated by pick-and-place (P&P), and that within a motion type an object's category identifies which object to move but not how to move it. A multimodal large language model (MLLM) therefore selects and grou...
  </details>


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 757 |
| prompt-injection | 747 |
| memory-poisoning | 62 |
| tool-use-attack | 188 |
| backdoor | 592 |
| adversarial-attack | 702 |
| privacy-leakage | 4798 |
| steganography | 99 |
| misuse | 1436 |
| red-teaming | 162 |
| vulnerability | 4398 |
| defense | 4384 |
| alignment | 4094 |
| robustness | 4473 |
| watermark | 893 |
| unlearning | 144 |
| agent-safety | 68 |
| benchmark | 81 |
| survey | 497 |
| other | 12587 |

---

📚 **全部 41162 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-10 02:10:48*