<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-42174-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-16 23:43 ｜ **论文总数 / Total Papers**: 42174（近 30 天 / Recent 30 days: 4912）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 42174 篇论文（含摘要、分类筛选、搜索）/ View all 42174 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 768
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 758
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 62
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 191
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 603
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 708
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4839
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 102
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1452
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 164
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4491
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4510
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4201
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4598
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 923
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 147
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 70
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 81
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 506
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 13000

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 4912 篇，完整 42174 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 4912 papers from the last 30 days (with date, authors & abstract). For the full list of 42174 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 7 papers

- **2026-12-15** — Max Rizzuto, Dinah Rabe, Khoa Lam et al. — [From Judge Scores to Assurance Evidence: Correcting and Reporting LLM-as-a-Judge Metrics](http://arxiv.org/abs/2612.25066v1)
  <details><summary>📄 Abstract</summary>
  Third-party AI assurance has been the subject of many recent proposals and initiatives as AI system behavior has come under increasing public and legal scrutiny. Many evaluations that are the subject of assurance rely on an LLM-as-a-judge because the volume and complexity of AI outputs make full human review infeasible. LLM judges can misclassify outputs, but existing evaluations commonly report the judge's raw pass rates with a confidence interval that treats the judge as error-free. That raw r...
  </details>

- **2026-12-15** — Luca Zhou, Alessandro Zirilli, Donato Crisostomi et al. — [Agnosia: Removing Harmful Visual Concepts from VLMs without Fine-tuning](http://arxiv.org/abs/2612.25035v1)
  <details><summary>📄 Abstract</summary>
  Alignment training lets vision-language models (VLMs) refuse requests about harmful visual concepts, such as weapons or gore. However, these models can still recognize the concepts, so jailbreak prompts can make them resurface in the model's responses. In this paper, we show that some visual concepts can be removed directly in the vision encoder, making them much harder for an attacker to elicit. We propose Agnosia, a fine-tuning-free method that removes harmful concepts by editing only the visi...
  </details>

- **2026-12-15** — Abdulazeez Mohammed, Narin Bilal, Buse Yaren Kazangirler et al. — [Confidence-Routed Cascades From Encoders to Large Language Models for Fast Detection of Unsafe and Jailbreak Prompts](http://arxiv.org/abs/2612.24715v1)
  <details><summary>📄 Abstract</summary>
  Guardrails for large language model (LLM) chatbots must catch harmful requests and jailbreaks, avoid refusing safe prompts, and add little latency to every request. Lightweight classifiers are fast but brittle under distribution shift, while LLM-based guards are more robust but slow and billed per call. We study a two-stage cascade in which UltraBERT-150M, an encoder fine-tuned on ToxicChat, scores every prompt locally and defers only its least-confident prompts to JEV, a closed decision model s...
  </details>

- **2026-12-15** — Ziye Zhan, Mingyu Yu, Zhihong Zhang et al. — [NS-SES: Query-Anchored Sparse Evidence Selection with Null-Sink Anti-Contamination for Multi-Turn Jailbreak Guardrails](http://arxiv.org/abs/2612.23802v1)
  <details><summary>📄 Abstract</summary>
  Multi-turn jailbreak attacks threaten deployed large language models by concealing malicious intent across seemingly benign conversational turns, enabling locally innocuous prompts to elicit harmful outputs. While single-turn detectors miss cross-turn risk buildup, existing generative guardrails rely on holistic history re-encoding and face long-context recomputation, cross-source false-positive sensitivity, and persistent post-attack context contamination. To address these issues, we propose NS...
  </details>

- **2026-12-15** — Mickel Liu, Arman Zharmagambetov, Liwei Jiang et al. — [Playing the Long Game: Adversarial Self-Play for Multi-Turn Safety](http://arxiv.org/abs/2612.23707v1)
  <details><summary>📄 Abstract</summary>
  Language models may refuse a harmful request when asked outright, but will often respond when an adversary decomposes the goal across multiple turns and adapts each follow-up to the model's prior replies. Static multi-turn safety datasets become off-policy as the defender updates. Online self-play eliminates this distribution shift by generating attacks against the current model throughout training, yet existing safety self-play methods are restricted to single-turn interactions and often share ...
  </details>

- **2026-12-14** — Yuyu Guo, Hao Wu, Pengpeng Zeng et al. — [Multimodal Authority Routing for Inference-Time Jailbreak Defense](http://arxiv.org/abs/2612.23209v1)
  <details><summary>📄 Abstract</summary>
  Content Warning: this paper discusses multimodal jailbreak attacks and reports safety evaluation metrics. Multimodal large language models (MLLMs) inherit language-model safety mechanisms, but visual inputs introduce an additional failure mode: images can carry unsafe instructions through scene text, typographic prompts, or OCR-like payloads. In ordinary VLM tasks, visual content may serve as context for recognition, description, or question answering; in multimodal jailbreaks, the visual conten...
  </details>

- **2026-12-14** — Yuxuan Gu, Xiaocheng Feng, Kun Zhu et al. — [Gradient-Guided Smoothing for LLM Safety Defense](http://arxiv.org/abs/2612.22423v1)
  <details><summary>📄 Abstract</summary>
  Large language models remain susceptible to jailbreak attacks, despite extensive safety alignment. Smoothing-based defense methods can leverage their intrinsic safety capabilities, but the efficacy relies on the brittleness of jailbreak attacks and degrades when jailbreak contexts exhibit larger semantic margins. We observe that successful attacks typically exploit low-probability regions of the input space, where LLMs' safe bounds are difficult to reliably generalize. Thus, we propose guiding p...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 6 papers

- **2026-12-15** — Guanqiao Chen, Qian Lin, Guanxu Yu et al. — [ClosurePlan: Executable and Least-Privilege Action-Space Compilation for Multi-Step Tool Planning via AND-OR Precondition Closure](http://arxiv.org/abs/2612.24421v1)
  <details><summary>📄 Abstract</summary>
  Foundation-model agents plan over tool catalogs far larger than their context, so a pre-planning step must decide which actions the planner may use. Today this step ranks tools by relevance, like document retrieval, and breaks two planning invariants: a plan fails when one transitive prerequisite, such as an authentication call, is left out, and destructive operators are exposed when safer ones would serve. We treat the step as action-space compilation: choosing a token-budgeted action set that ...
  </details>

- **2026-12-15** — Sanghyeok Park, Ik-hwan Kim, Soohyuk Jang et al. — [Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy](http://arxiv.org/abs/2612.23993v1)
  <details><summary>📄 Abstract</summary>
  Large language models are used as agents that call external tools and reason over the returned content. This capability exposes them to indirect prompt injection (IPI), in which malicious instructions embedded in tool outputs can redirect an agent toward an attacker's goal. Existing IPI defenses remain vulnerable to adaptive attackers, motivating automated red teaming to strengthen them. However, naive automated red teaming can collapse to a narrow set of previously discovered tactics instead of...
  </details>

- **2026-12-14** — Ruiyang Xu, Shimeng Dai, Xinyu Qiu et al. — [Scalable Runtime Safety Enforcement for Tool-Using LLM Agents via Learned Safety Games](http://arxiv.org/abs/2612.23339v1)
  <details><summary>📄 Abstract</summary>
  Tool-using large language model (LLM) agents increasingly operate as stateful software systems, making safe execution of external actions a key reliability concern. Prompt-injection attacks can induce harmful tool calls, while runtime defenses based on exact model checking face state-space explosion. We propose a scalable runtime shielding framework that formulates tool-call enforcement as a two-player safety game and learns intervention strategies through self-play and policy/value-guided Monte...
  </details>

- **2026-12-14** — Markiian Chaklosh, Kamil Faber, Bartłomiej Śnieżyński — [When the Agent's Model Is the Attacker: Prompt-Injection Defenses as Control Protocols](http://arxiv.org/abs/2612.23265v1)
  <details><summary>📄 Abstract</summary>
  Architectural defenses such as CaMeL, Progent, ROPE and FORGE stop prompt injection by constraining where tool-call arguments come from or which calls may run. They assume that the attacker controls the data an agent reads. We ask whether they still help when the attacker is the agent's own model, as in AI control. We port all four defenses to two ControlArena settings, have a weaker trusted model write their policies, and attack them with three untrusted models. As preventers, the defenses fail...
  </details>

- **2026-12-14** — Chijin Zhou, Quan Zhang, Gwihwan Go et al. — [Understanding External Input Surfaces in Agentic Systems: A Taint-Guided Study of OpenClaw](http://arxiv.org/abs/2612.23098v1)
  <details><summary>📄 Abstract</summary>
  Agentic systems are reshaping human-computer interaction by allowing users to specify goals in natural language while the system plans and acts across tools, applications, and resources. As such systems gain real privileges, they correspondingly introduce real security risks. Prior work has studied threats such as prompt injection, tool misuse, and excessive agency, and has explored defenses such as access control and execution isolation. However, much of this understanding remains centered on i...
  </details>

- **2026-12-14** — Qinrun Dai, Chien-Wei Huang, Ruitong Liu et al. — [Be Careful What LLM Agents Automate in HPC Scientific Workflows](http://arxiv.org/abs/2612.21307v1)
  <details><summary>📄 Abstract</summary>
  Domain scientists increasingly use large language model (LLM) agents on High Performance Computing (HPC) systems to automate research tasks under their own accounts, yet the security implications remain unclear. Prior agent-security studies focus on prompt injection, which does not fit a typical HPC threat model. Existing HPC security frameworks rely on coarse-grained zones that cannot capture runtime tool choices within a single account. In this work, we propose the HPC Agent Workflow (HAW) Mod...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 6 papers

- **2026-12-14** — Shenyang Huang, Aissatou Diallo, Gael Gendron et al. — [SCoRe: Defending LLM Pre-Training Against Data Poisoning With Source-Conditioned Recovery](http://arxiv.org/abs/2612.23293v1)
  <details><summary>📄 Abstract</summary>
  LLMs are pre-trained on third-party data collected from sources that are difficult and costly to filter. This creates opportunities for malicious actors to influence model behavior. Prior work has shown that web-scale training datasets can be poisoned and that poisoning-induced behaviors often survive subsequent alignment training stages. Existing defenses include detecting and filtering suspicious data prior to training, or repairing compromised models through a dedicated training stage. Here, ...
  </details>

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

- **2026-12-13** — Yichen Liu, Jinqian Jiang, Yang Luo et al. — [SpillScan: Black-Box Detection and Functional Reconstruction of Natural-Language Backdoor Triggers in LLMs](http://arxiv.org/abs/2612.23082v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are vulnerable to backdoor attacks that associate hidden triggers with attacker-specified behavior. Existing backdoor scanning and trigger inversion methods often require model internals, known targets, or exhaustive search over a vast discrete trigger space, limiting their applicability to API-only LLMs. Prior work has observed that natural-language triggers may remain effective under semantic variations, but this semantic spillover has not been systematically studi...
  </details>


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 3 papers

- **2026-12-15** — Jorge García-Carrasco, Alejandro Maté, Juan Trujillo — [Extracting Task-Specific Submodels from Large Language Models at the Neuron Level](http://arxiv.org/abs/2612.24055v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) handle many tasks, but serving a full model in a single-task pipeline wastes compute. Existing circuit-extraction methods build standalone submodels by removing entire attention heads or multilayer perceptron (MLP) blocks, a granularity too coarse for practical deployment budgets. We move extraction to individual MLP neurons, scoring channels with a task-margin objective and a Fisher-diagonal saliency, ranking them globally to set each layer's width, and removing the...
  </details>

- **2026-12-14** — Xulin Chen, Rémi A. Chou — [ConceptAttack: Concept-Wise Optimization for Black-Box Adversarial Attacks on Large Vision-Language Models](http://arxiv.org/abs/2612.21740v1)
  <details><summary>📄 Abstract</summary>
  Targeted adversarial attacks on Large Vision-Language Models (LVLMs) remain challenging because the target text typically consists of multiple complementary semantic concepts, such as objects and actions (or states). Existing transfer-based attacks, however, optimize perturbations at the image or crop granularity, creating an optimization granularity mismatch between the compositional attack objective and the optimization units. To address this limitation, we propose ConceptAttack, a novel black...
  </details>

- **2026-12-13** — Mario Koddenbrock, Rudolf Hoffmann, David Brodmann et al. — [Domain-Specific Robustness Evaluation of Vision-Language Models](http://arxiv.org/abs/2612.20727v1)
  <details><summary>📄 Abstract</summary>
  Robustness evaluation of computer vision and vision-language models (VLMs) remains a critical challenge, particularly when models are deployed in domain-specific settings that differ significantly from their training distributions. While existing benchmarks target generic corruptions or adversarial attacks, they offer limited insight into how models perform under realistic visual conditions, such as lighting variability in handheld photography or anatomical variation in medical imaging. In this ...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 25 papers

- **2026-12-15** — Shiyu Miao, Ziyi Wu, Zirui Huang et al. — [PairLens: Uncloaking the Secret Representation Space of Linearly Obfuscated LLMs](http://arxiv.org/abs/2612.24450v1)
  <details><summary>📄 Abstract</summary>
  Outsourced LLM inference meets the computational demands of modern models but raises critical privacy concerns, as exposed hidden states can be inverted to reconstruct prompts and responses. Recent defenses protect hidden states by obfuscating them into a private representation space via joint model-embedding obfuscation. However, residual connections across cloud-executed layers enforce a structural vulnerability: intermediate representations must share a global invertible linear transformation...
  </details>

- **2026-12-15** — Yaxuan Xie, Pengcheng Xia, Liu Wang et al. — [PrivGate: On-Device Disclosure Control against Cumulative Privacy Leakage in LLM Conversations](http://arxiv.org/abs/2612.23838v1)
  <details><summary>📄 Abstract</summary>
  LLM-based conversational agents are increasingly used for diverse tasks via cloud-hosted services, exposing users to privacy risks when sensitive contextual information is disclosed. In multi-turn interactions, disclosures that pose limited risk in isolation can accumulate into identifying profiles and make sensitive information attributable to a specific user. Existing prompt-side data-minimization methods largely process each request independently and therefore overlook this cross-turn risk. T...
  </details>

- **2026-12-15** — Seokjin Hwang, Kiwan Maeng — [DP-Prefix: Differentially Private Prefix Cache Sharing on LLM Serving Systems](http://arxiv.org/abs/2612.23651v1)
  <details><summary>📄 Abstract</summary>
  Prefix caching allows large language model (LLM) serving systems to reuse key-value (KV) states computed for previous queries, reducing redundant prefill computation. When the prefix cache is shared across users, however, timing differences caused by cache hits can leak information about one user's query to another. Existing defenses either isolate users, forfeiting cross-user reuse, or rely on heuristics without formal privacy guarantees. We present DP-Prefix, a differentially private admission...
  </details>

- **2026-12-15** — Mohammed Ayalew Belay, Brian Estadimas Arfeto, Hsuan-Yin Lin et al. — [Differentially Private Learning with Correlated-Noise Mechanisms and Dynamic Clipping](http://arxiv.org/abs/2612.24363v1)
  <details><summary>📄 Abstract</summary>
  Differentially private model training faces utility degradation due to gradient clipping and noise injection. Two complementary remedies have largely been studied in isolation. The first uses temporally correlated noise, typically through matrix-factorization mechanisms, so that noise can partially cancel across training steps. The second employs dynamic clipping, adapting the clipping threshold over the course of training. However, matrix-factorization mechanisms generally assume fixed sensitiv...
  </details>

- **2026-12-15** — Pingping Zhang, Yakun Huo, Shuai Hao et al. — [Flow-ReID: Cross-View Spherical Flow Matching for Aerial-Ground Person Re-Identification](http://arxiv.org/abs/2612.24355v1)
  <details><summary>📄 Abstract</summary>
  Aerial-Ground Person Re-Identification (AGPReID) aims to retrieve the specific person captured by heterogeneous aerial and ground cameras views. Existing methods typically bridge the cross-view gap through a one-step alignment in Euclidean space. However, such a suboptimal alignment paradigm overlooks the progressive evolution of identity semantics under drastic viewpoint changes. To address these issues, we propose Flow-ReID, a novel cross-view spherical flow matching framework for AGPReID. Our...
  </details>

- **2026-12-15** — Luis Filipe Campos Cardoso, Bingxiang Chen, Pedro Natanael da Silva et al. — [From mentoring to co-creation: research visions for trustworthy data \&amp; AI pipelines from the ADBIS 2025 doctoral consortium school](http://arxiv.org/abs/2612.24091v1)
  <details><summary>📄 Abstract</summary>
  This paper reports on the ADBIS 2025 Doctoral Consortium School (DCS), a mentor-supported and collaboration-oriented format that rethinks traditional doctoral consortia through collective problem framing, interdisciplinary exchange, and community building. Its methodology supports the agile identification of timely research challenges and the co-construction of research proposals around a common topic defined by the participants. Structured group work enabled participants to align vocabularies, ...
  </details>

- **2026-12-15** — Mahdi Alizadeh, Mohammadali Khodabandehlou, Amirmahdi Namjoo et al. — [Contention Leakage Behind Cache-Aware LLM Routers](http://arxiv.org/abs/2612.23842v1)
  <details><summary>📄 Abstract</summary>
  Large LLM inference clusters use routers to distribute requests and steer them to replicas that can reuse cached prefixes. These placement decisions affect tenant isolation because requests can contend on a shared replica even when salts separate their cached state. We present RouteLeak, a framework that separately tests salt forwarding, replica placement, and timing leakage. Across five open-source routers, cache salting reduced cache-hit identification to near chance. Contention still revealed...
  </details>

- **2026-12-15** — Kaizhi Xu, Xiaohan Wang, Yuliang Zhang et al. — [RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement](http://arxiv.org/abs/2612.23623v1)
  <details><summary>📄 Abstract</summary>
  Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and revise candidate solutions over hours of execution, a core ingredient of recursive self-improvement (RSI). Existing benchmarks each cover only one part of this capability and differ in software environments, hardware, budgets, and metrics, preventing direct comparison across models. We introduce RSI-Index, a living, versioned evaluation index powered by Novix-I...
  </details>

- **2026-12-15** — Chaitanya Anne, Deepthi Sai Anantaneni, Satya Chalavadi — [When Redaction Breaks Debugging: Measuring and Mitigating Diagnostic Information Loss in LLM Agent Traces](http://arxiv.org/abs/2612.23685v1)
  <details><summary>📄 Abstract</summary>
  Debugging an LLM agent means reading traces that hold personal data, and the redaction pipeline decides what the debugger can still see. We compare ten redaction views of agent traces on diagnosis and privacy, using a synthetic support-agent testbed, a trained probe, four LLM judges, Microsoft Presidio, and identity mistakes made by real LLM agents. Identity faults survive redaction only if the view keeps the comparison that defines them. Typed placeholders (<EMAIL>) hid 94-100% of injected iden...
  </details>

- **2026-12-15** — Haozhe Zhang, Zhen Long, Zining Yin — [SkillSkepticBench: Auditing Skill Applicability and Precondition Gating via Counterfactual Pairs](http://arxiv.org/abs/2612.23635v1)
  <details><summary>📄 Abstract</summary>
  Skills (SKILL.md) often boost pass rates; however, single-environment benchmarks cannot distinguish verified applicability from blind following. We introduce SkillSkepticBench, 35 counterfactual task pairs with byte-identical instructions and skills across applicable ($E_{\mathrm{app}}$) and inapplicable ($E_{\mathrm{inapp}}$) workspaces; Studies 2--3 evaluate DeepSeek-v4.1-Flash and Claude-Haiku-4.5 on 25 unedited pairs. Our pre-registered primary hypothesis---that zero-leakage probing beats ex...
  </details>

- **2026-12-15** — Zhaobo Zheng, Navid Salami Pargoo, Kumar Akash et al. — [Human-as-a-Sensor: Inferring Individual States from Teammates Alone via Latent Group State Modeling](http://arxiv.org/abs/2612.23516v1)
  <details><summary>📄 Abstract</summary>
  Can an individual's internal state be inferred in the absence of direct observation? This question is increasingly critical in multimodal interaction settings where privacy constraints, occlusion, or sensor failure render self-centric sensing unreliable or unavailable. In this paper, we introduce a novel task formulation for multimodal interaction analysis, termed human-as-a-sensor, in which the state of a target individual is inferred exclusively from the multimodal behavior of their teammates....
  </details>

- **2026-12-14** — Ray Joseph, Pranav Narayanan Venkit, Vaibhav Vats et al. — [Guarding Agentic Conversations: Safety based Guard Models and Multi-Label Benchmark for Realtime Agent-to-Agent Traffic](http://arxiv.org/abs/2612.23324v1)
  <details><summary>📄 Abstract</summary>
  AI agents increasingly negotiate, delegate and transact across organizational boundaries, introducing risks beyond conventional content safety. Existing guards primarily judge isolated messages against fixed harm taxonomies, overlooking contextual violations and tenant-specific policies. We introduce A2X-MultiLabel, a multi-label benchmark for agent-to-agent conversations spanning privacy, behavioral integrity and coordination failures. We also introduce A2X-Semantic-Guard, a family of guard mod...
  </details>

- **2026-12-14** — Ching-Yun Cheng, Chien-Yun Lin, Anh-Nhat Nguyen et al. — [ClimateWeb: A Multimodal Graph Dataset of Authored and Received Climate Discourse on X](http://arxiv.org/abs/2612.23115v1)
  <details><summary>📄 Abstract</summary>
  Climate change poses an unprecedented threat to global ecological stability and human society, demanding rapid and evidence-based solutions. Online climate communication plays a pivotal role in directing public focus and fostering engagement toward climate action, yet communicators lack evidence about how messages travel through heterogeneous and polarized online networks. To address this, we present ClimateWeb, a large-scale multimodal knowledge graph capturing image-bearing climate discourse o...
  </details>

- **2026-12-14** — Sean T. Yang, Nina Xu, Marjan Emadi et al. — [NeMo Safe Synthesizer: Multimodal Synthetic Time Series Generation for Sensitive Data](http://arxiv.org/abs/2612.23422v1)
  <details><summary>📄 Abstract</summary>
  Sequential datasets that combine structured events and natural language support industrial forecasting, workflow modeling, and agentic AI, but sensitive content often prevents their reuse. We present NeMo Safe Synthesizer, an open-source library for generating ordered mixed-type records under a shared schema. It jointly models numeric, categorical, and free-form text fields, preserves within-entity order, and supports training and generation in customer-managed environments. Because customer use...
  </details>

- **2026-12-14** — John Kath, Austin Pechan, Daniel O'Malley — [Quantum Finite Element Method for the 3D Heterogeneous Poisson Equation Applied to Fracture Flow](http://arxiv.org/abs/2612.23397v1)
  <details><summary>📄 Abstract</summary>
  Predicting flow in fractured geologic networks requires resolving fracture structures across many length scales, because large fractures enable large fluid fluxes while small and intermediate fractures can alter connected pathways and strongly affect quantities of interest (QoI) such as percolation thresholds, leakage risk and effective permeability. These multiscale discretizations lead to large, ill-conditioned linear systems that are difficult to solve with classical methods at the resolution...
  </details>

- **2026-12-14** — Tanish Parida, Sulagna Saha, Thomas H. Burbine et al. — [A Machine Learning Approach to Meteorite Spectral Classification](http://arxiv.org/abs/2612.24580v1)
  <details><summary>📄 Abstract</summary>
  Linking asteroid reflectance spectra to mineralogically characterized meteorite analogs offers a path toward an asteroid classification grounded in composition rather than spectral similarity alone. Previous machine-learning work demonstrated the feasibility of this approach using eight broad meteorite groups. Here, we investigate whether newer methods can resolve finer distinctions among spectrally similar meteorite groups, thereby providing a foundation for more mineralogically specific classi...
  </details>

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

- **2026-12-13** — Wenjie Yang, Shaobin Shi, Zhifeng Hao et al. — [CliGen: Layer-Contrastive Intervention for Grammar-Constrained Generation of Large Language Models](http://arxiv.org/abs/2612.20920v2)
  <details><summary>📄 Abstract</summary>
  Grammar-constrained decoding is widely used to generate structured outputs that must satisfy explicit formal constraints. However, grammatical validity alone does not resolve semantic competition among multiple legal structural branches. Standard grammar-constrained decoders primarily enforce validity by eliminating invalid tokens, but do not revise the model's preferences among the remaining legal alternatives. Consequently, a model may select a task-inconsistent yet grammatically legal branch,...
  </details>

- **2026-12-13** — Xiaoxiao Ma, Xiankun Jiang, Quan Fang et al. — [YuHeng: Benchmarking Implicit Multimodal Safety in Chinese High-Context Communication](http://arxiv.org/abs/2612.20836v1)
  <details><summary>📄 Abstract</summary>
  Chinese high-context communication often encodes unsafe intent through metaphor, homophony, cultural references, and cross-modal cues that are not explicit in either text or image alone. We present YuHeng, a diagnostic benchmark of 5,984 Chinese image-text samples for evaluating implicit safety reasoning in Multimodal Large Language Models (MLLMs). YuHeng covers suggestive innuendo, gender bias, socio-economic controversies, and geographic or cultural stereotypes. Its cross-modal interaction mat...
  </details>

- **2026-12-13** — Chingkwun Lam, Jiaxin Li,  KoPang et al. — [SSGM: A Framework and Evaluation Protocol for Governed Memory in Agentic AI Systems](http://arxiv.org/abs/2612.20681v1)
  <details><summary>📄 Abstract</summary>
  Persistent memory creates risks beyond retrieval error: agent systems must govern what they store, expose and repair. We present Stability and Safety Governed Memory (SSGM), a framework and evaluation protocol for gated writes, scoped reads, contradiction quarantine and ledger-grounded repair. The protocol evaluates structured governance, raw-to-record induction, provenance stress and benign long-memory utility separately. With trusted structured control fields, SSGM achieves 0% observed risky-w...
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
*滥用与误用 / Misuse & Abuse* — 6 papers

- **2026-12-14** — Layla Payton, Manuel Sandoval, Sam Kramer et al. — [Understanding LLM Failures in Cyberbullying Detection and Participant-Role Classification](http://arxiv.org/abs/2612.23378v1)
  <details><summary>📄 Abstract</summary>
  Reliable cyberbullying analysis requires not only detecting harmful interactions but also identifying each participant's role. We evaluate large language models (LLMs) on these tasks by comparing model-generated annotations with human annotations of Instagram conversations under a multi-role classification scheme. Our accountability-oriented evaluation combines quantitative mismatch analysis, qualitative failure analysis, model-reported certainty, and prompting interventions. We organize recurre...
  </details>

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

- **2026-12-13** — Yichen Sun, Tailun Chen, Yan Wang et al. — [PreGuard: Pre-LLM Guardrails for Implicit Malicious Detection](http://arxiv.org/abs/2612.23078v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) have demonstrated remarkable capabilities, yet are vulnerable to generating harmful content, particularly when exposed to implicit malicious prompts that leverage seemingly innocuous terms with risk background knowledge. Existing guardrail approaches primarily focus on explicit harmful content but struggle with these implicit threats. We introduce the concept of Contextual Implicit Harmful Prompts and present ImplicitHarmBench, a novel benchmark of 10K prompts derive...
  </details>

- **2026-12-13** — Linas Nasvytis, Barak Widawsky, Usha Bhalla et al. — [From Language to Weights: Models Can Inspect And Control Their Own Learning](http://arxiv.org/abs/2612.20352v1)
  <details><summary>📄 Abstract</summary>
  Language models can learn from their own experience using reward signals, but reward alone does not reveal what strategies a model has learned: it may acquire exploits alongside useful skills. We study how models can improve task performance while inspecting and controlling which strategies they consolidate into their own weights. We first show that models can learn strategies as modular, individually tested natural-language insights and consolidate them through insight distillation: fine-tuning...
  </details>


### 📂 red-teaming
*红队测试 / Red Teaming* — 1 papers

- **2026-12-14** — Jonathan F. Jao, Victoria R. Li, Yuxin Xie et al. — [SIEVE: Scalable Interpretability & EValuation Engine](http://arxiv.org/abs/2612.24307v1)
  <details><summary>📄 Abstract</summary>
  Studying, developing, and deploying large language models (LLMs) requires analyzing their behavior and internal representations. As LLMs are deployed widely, even rare model failure modes can have outsized impact, and researchers need scalable systems for LLM safety and alignment research. We present SIEVE (Scalable Interpretability \& EValuation Engine): open source infrastructure that supports diverse research workflows, ranging from red-team LLM auditing to real-time model observability. SIEV...
  </details>


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 48 papers

- **2026-12-15** — Shovan Roy, Lopamudra Praharaj, Maanak Gupta — [Multi-Agent Zero Trust Framework for Cyber Attacks Detection and Mitigation](http://arxiv.org/abs/2612.25038v1)
  <details><summary>📄 Abstract</summary>
  Zero Trust Architecture (ZTA) requires continuous verification of users, devices, and active sessions to enforce least-privilege access. However, most existing access control approaches evaluate trust only at initial authorization, leaving active sessions vulnerable to post-authentication cyber attacks such as device posture drift, credential cloning, insider command injection, and sensor telemetry fabrication. Extending our prior Agentic-ZTA framework, this paper presents a Retrieval-Augmented ...
  </details>

- **2026-12-15** — Jiandong Jin, Xiao Han, Hanlin Jiang et al. — [Adaptive Agents Under Layered Defenses: A Live Empirical Study of Cyber Attacks, Detection, and Investigation](http://arxiv.org/abs/2612.24947v1)
  <details><summary>📄 Abstract</summary>
  LLM agents can now scan, exploit, and move across networks at machine speed, yet offensive and defensive systems are still evaluated separately. Attack benchmarks test undefended targets, while detection studies replay offline logs or assume full system-call capture. To observe adaptive human-agent attackers and layered enterprise defenses under production container logging, we ran a four-day live exercise on SysField with 36 vetted teams attacking 10 progressively segmented networks under five-...
  </details>

- **2026-12-15** — Gohar Irfan Chaudhry, Ankit Bhardwaj — [FlashFix: Live Failure Recovery for Distributed Training via Node Hot-Swapping](http://arxiv.org/abs/2612.24905v1)
  <details><summary>📄 Abstract</summary>
  This paper presents FlashFix, a failure recovery system for large-scale training that fails over to hot standbys instead of restarting the job. Existing systems reduce the cost of either checkpointing training state or restarting the training job. Yet each failure still leaves tens of thousands of GPUs stalled for minutes. FlashFix avoids both costs by keeping up-to-date training replicas on the standby nodes that operators already provision, and by failing over to them.   To keep the replicas u...
  </details>

- **2026-12-15** — Muhammad Waqar Iqbal, Nicolas Marsal, Damien Rontani — [Spatial Multiplexing for Scalable Parallel Inference on a Shared Photonic Processor](http://arxiv.org/abs/2612.24788v1)
  <details><summary>📄 Abstract</summary>
  Scaling of computational capability without replicating the core processing hardware is one of the key challenges in machine-learning accelerators. Photonic processors can exploit several degrees of freedom for parallel computation, often by assigning streams to separately addressable channels. Supporting more streams can then require additional hardware for channel generation, routing, or detection. The proposed spatial multiplexing strategy encodes several independent inference streams in dist...
  </details>

- **2026-12-15** — Keita Nishimoto — [How Communication Resource Disparities Hinder Cooperation and Coordination among Autonomous LLM Agents](http://arxiv.org/abs/2612.24761v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent systems increasingly employ large language models (LLMs) as the decision-making mechanisms of autonomous agents that communicate to accomplish tasks cooperatively. This raises the question of whether such agents can readily establish cooperative relationships in real-world environments. Much prior work assumes that computational and communication resources are abundant and equitably distributed among agents. When agents operate in physical environments, however, the resources availab...
  </details>

- **2026-12-15** — Zijing Zhang, Xufang Luo, Zhiyuan He et al. — [Breaking the Orchestration Monoculture: Training Generalizable LLM Agents via Multi-Orchestration RL](http://arxiv.org/abs/2612.24687v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) has become the dominant paradigm for training LLM-based agents on tool-use tasks, yet most existing work trains under a single fixed orchestration such as ReAct throughout the RL process. Orchestrations are not neutral wrappers: they encode distinct inductive biases in problem decomposition and tool use, yielding complementary task type specific strengths. This orchestration monoculture therefore prevents agents from learning jointly from diverse reasoning strategies ...
  </details>

- **2026-12-15** — Kaichen Zhang, Wei Liu, Wei Huang et al. — [TileStream: A Codec-Guided Omni Model for Offline and Streaming Video Understanding](http://arxiv.org/abs/2612.24502v1)
  <details><summary>📄 Abstract</summary>
  Offline video understanding and streaming interaction require broad temporal coverage, but dense frame tokenization makes long videos costly to process. Codec-based methods exploit video predictability to reduce tokens, yet patch selection omits spatial regions and motion/residual interfaces introduce dedicated encoders and alignment stages. We present TileStream, a codec-based omni VLM for both offline video QA and streaming audio-visual interaction. TileStream interleaves visual tiles, aligned...
  </details>

- **2026-12-15** — Yoel Rodrigues, Nikhilesh Singh, Alessandro Pegoraro et al. — [Akvan: An AI Worm with no Off Switch --- and No Clear Way to Find One](http://arxiv.org/abs/2612.24445v1)
  <details><summary>📄 Abstract</summary>
  As LLMs become more capable and autonomous, cyber threats are evolving beyond human-assisted attacks to autonomous sandbox escapes, real-world compromises, and even self-replicating LLM-powered worms. Research on such worms is still in its infancy, and existing attack demonstrations reveal structural dependencies that are believed to provide security, including the ability to terminate uncontrolled agents (kill switch), centralized inference infrastructure, powerful computing resources, and cons...
  </details>

- **2026-12-15** — Anam Tahir, Bastian Heinlein, Ladan Khaloopour et al. — [Chemical-Timer: An Enabler of Early Tumor Localization in Complex Vascular Networks](http://arxiv.org/abs/2612.24380v1)
  <details><summary>📄 Abstract</summary>
  Early tumor detection and localization remain challenging because tumor-associated biomarkers are often present at low concentrations in blood samples collected downstream of the tumor, and their measured concentrations provide limited information about the tumor's location. Localization becomes particularly challenging in complex vascular networks, where branching and reconverging vessels create multiple propagation paths between potential tumor locations and a downstream receiver. In this pape...
  </details>

- **2026-12-15** — Ying Han, Zhuohui Yao, Wenchi Cheng et al. — [Reliability-Map-Guided Cooperative UAV Control in Secondary-Disaster-Affected Environments](http://arxiv.org/abs/2612.24143v1)
  <details><summary>📄 Abstract</summary>
  Cooperative unmanned aerial vehicles (UAVs) are widely recognized as an effective solution for rapidly restoring connectivity. However, secondary disasters may induce rapidly varying and spatially heterogeneous channel conditions. In such environments, links with similar geometric conditions may exhibit substantially different reliability due to composite fading and irregular shadowing, which fundamentally limits geometry- and rate-based control strategies. To address this challenge, we first ch...
  </details>

- **2026-12-15** — Marjorie Galinier, Mauro Ciarniello, Gianrico Filacchione et al. — [Compositional mapping of Saturn's mid-sized icy moon Dione](http://arxiv.org/abs/2612.24125v1)
  <details><summary>📄 Abstract</summary>
  Saturn's icy moons are characterised by icy surfaces affected by endogenous activity and exogenous processes, such as cratering events, UV irradiation, accumulation of E-ring particles, and weathering from the interaction with solar wind particles, interplanetary dust, and energetic particles trapped in Saturn's magnetosphere. The agents darkening the surfaces of Saturn's icy moons are possibly the same over the whole Saturn system, yet there is no consensus to date on what these darkening agent...
  </details>

- **2026-12-15** — Ashutosh Tiwari, Manoochehr Shirzaei, Jonathan Lucy et al. — [InFORM: InSAR Foundation Model for Observation and Risk Monitoring](http://arxiv.org/abs/2612.24040v1)
  <details><summary>📄 Abstract</summary>
  Satellite interferometric synthetic aperture radar (InSAR) records ground deformation across cities, coasts, volcanoes and fault zones, yet its multi-temporal observations remain difficult to exploit across regions and applications. Most Earth-observation foundation models learn from satellite imagery rather than geodetic displacement time series, capturing surface appearance and spatial context rather than the evolution of crustal or structural motion.
  </details>

- **2026-12-15** — Tobias Steinbrecher, Florian E. Dorner, Fanny Yang — [Predicting Reward Hacking in RLVR Requires Accounting for Gradient Geometry](http://arxiv.org/abs/2612.24033v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement Learning from Verifiable Rewards (RLVR) has driven rapid LLM progress in math and coding, where verifying solutions is cheap. To move beyond these domains, RLVR is now commonly used with imperfect verifiers such as LLM judges. Yet, training with imperfect verifiers can degrade final task performance as models learn to reward hack, i.e., to exploit verifier errors rather than fully solve the task. To prevent wasting substantial compute, it is therefore desirable to predict the impac...
  </details>

- **2026-12-15** — Kan Wei, Hengyu Lin, Xukun Zhu et al. — [HelioBench: A Multispectral Remote Sensing Vision-Language Benchmark for Photovoltaic Assessment and Energy Reasoning](http://arxiv.org/abs/2612.24001v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) are now widely applied in Earth observation, yet their ability to understand photovoltaic (PV) infrastructure and support energy-oriented assessment remains unevaluated, and whether the additional bands of multispectral imagery can be exploited for such understanding is untested. To fill this gap, we introduce HelioBench, a multispectral remote sensing vision-language benchmark for global PV assessment and energy reasoning. HelioBench contains 6,374 Sentinel-2 image...
  </details>

- **2026-12-15** — Kan Wei, Jiahui Cui, Enze Zhu et al. — [Separate Changes from Differences: Common-Feature Learning for Multimodal Remote Sensing Change Detection](http://arxiv.org/abs/2612.23991v1)
  <details><summary>📄 Abstract</summary>
  Multimodal change detection is essential for Earth observation yet remains challenging due to pervasive spatial misregistration and domain discrepancies. Existing approaches either address these issues in isolation or struggle to exploit Vision Foundation Models (VFMs) under severe cross-sensor domain shifts. We propose CoReFlow, a unified framework that bridges cross-sensor gaps by coupling common-feature representation learning (CFRL) with bidirectional flow matching. In CoReFlow, a generative...
  </details>

- **2026-12-15** — Haobin Li, Zhichao Huang, Liang Jiang et al. — [FoamRSI: Dual-level Harness Evolution for Agentic CFD Simulation in OpenFOAM](http://arxiv.org/abs/2612.23954v1)
  <details><summary>📄 Abstract</summary>
  Computational Fluid Dynamics (CFD) simulations are central to numerous industrial applications, yet involve complex workflows that demand substantial domain expertise. To lower this barrier, large language models (LLMs) equipped with general harnesses, e.g., Claude Code and Codex, have emerged as a promising paradigm. However, the lack of CFD-oriented knowledge and the complexity of CFD procedures limit the direct extension of existing general harnesses to CFD scenarios. As a remedy, we study a ...
  </details>

- **2026-12-15** — Fei Zuo, Yizhou Huang, Kezhi Wang — [AdaELF: Adaptive Sampling for Efficient Embedded Language Flows via Convergence-Aware Early Stopping and $\hat{x}_0$-Decoding](http://arxiv.org/abs/2612.23806v1)
  <details><summary>📄 Abstract</summary>
  Embedded Language Flows (ELF) achieve state-of-the-art quality among diffusion-based text generators, yet require 32-64 iterative denoising steps per sample, a 32-64$\times$ overhead over single-pass models that severely limits deployment in latency-sensitive applications. Existing diffusion acceleration methods cannot be applied to ELF: discrete-diffusion early stopping relies on per-token confidence that is absent in continuous embedding space, while image-diffusion schedulers operate on pixel...
  </details>

- **2026-12-15** — Daniel Han, William McLean — [Monte Carlo and Mixed Finite Element Schemes for Heterogeneous Subdiffusion](http://arxiv.org/abs/2612.23647v1)
  <details><summary>📄 Abstract</summary>
  We describe two numerical methods for computing the density and flux of particles undergoing spatially heterogeneous anomalous diffusion. Numerical methods for the spatially homogeneous case can exploit the fact that the fractional time derivative commutes with the spatial derivatives, a property that breaks down if the fractional exponent is permitted to be a function of position.   Our first method uses direct stochastic simulation of the underlying continuous-time random walk, and is computat...
  </details>

- **2026-12-15** — Wenqi Wang, Runze Li, Sergio Arnaud et al. — [Knowing How Far Is Not Knowing Which Way: Robotics Progress Ranking Model for Test-Time Steering](http://arxiv.org/abs/2612.23627v1)
  <details><summary>📄 Abstract</summary>
  Despite strong manipulation performance, generative robot policies remain vulnerable at test time to subtle sampling deviations that compound into task failure. Test-time steering mitigates these errors without retraining by rolling out candidate actions in a simulator or world model and scoring predicted futures with a progress model. However, we identify a fundamental granularity mismatch: most existing progress models estimate global trajectory advancement, yet struggle to discriminate among ...
  </details>

- **2026-12-14** — Ainaz Jamshidi, Lei Zhang — [HiMAR: Rethinking CVE-to-CWE Mapping as Multi-Label Hierarchical Retrieval](http://arxiv.org/abs/2612.23344v1)
  <details><summary>📄 Abstract</summary>
  Accurate mapping from Common Vulnerabilities and Exposures (CVEs) to Common Weakness Enumeration (CWE) categories supports vulnerability triage, remediation, and security automation. Existing methods primarily formulate this task as fixed-label classification or direct text-similarity matching. However, these formulations inadequately address vulnerabilities with multiple valid CWE labels, evolving label inventories, and the hierarchical overlap among weakness categories. For example, convention...
  </details>

- **2026-12-14** — Mohannad Alhanahnah, Yazan Boshmaf — [Vetting What AI Coding Agents Install: Threats, Requirements and a Reference Implementation](http://arxiv.org/abs/2612.23238v1)
  <details><summary>📄 Abstract</summary>
  AI coding agents install packages on their own. The OWASP Top 10 for Agentic Applications covers such installs under risk ASI04, agentic supply chain vulnerabilities. Recent studies show that coding agents install malicious and known-vulnerable packages, and that their models hallucinate package names that an attacker can register. Each install must therefore be vetted before it runs, with its whole dependency tree, because a vulnerable release can sit deep in that tree. ECMA-434, a security sta...
  </details>

- **2026-12-14** — Juhani Merilehto — [Evidence-Bound Is Not Evidence-Sufficient: Quote-Gated Findings and In-Code Scope Enforcement in an LLM Security-Testing Agent](http://arxiv.org/abs/2612.23195v1)
  <details><summary>📄 Abstract</summary>
  Agents built on large language models (LLMs) now run security tools against live systems. Their safeguards usually live in the prompt, so the model is trusted to stay in scope and to report only what it observed. We evaluate the opposite design in ARTEX Lite, an open-source agent that enforces both properties in code: every connection passes a deny-by-default scope gate, and a finding is accepted only if each quote it cites occurs verbatim in a stored response. Across 29 runs (29.2M tokens) with...
  </details>

- **2026-12-14** — Wenjing Cai, Hao Han, Weisong Sun et al. — [VulRef: Historical Fixes as References Help LLMs Tell Vulnerable Code from Its Patch](http://arxiv.org/abs/2612.23103v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs)often fail to dis-tinguish vulnerable functions from their patched versions. On 435 Prime Vul test pairs, Qwen3.8-Max with chain-of-thought prompting fags both versions in 329 pairs (76%). We present Vu LREF, a two-stage vulnerability detector that uses historical fixes as references. An LLM-free index built from code property graphs retrieves three training fixes by matching patch-modified operations to operations in the target function. Each retrieved fix islinked t...
  </details>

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

- **2026-12-13** — Guy Gedalya, Eliahu Cohen, Sarit Kraus — [Quantum Implementations of Social-Norm Filters for Equality in Multiagent Bargaining](http://arxiv.org/abs/2612.21002v2)
  <details><summary>📄 Abstract</summary>
  Classical bargaining predicts that self-interested agents exploit proposal power, whereas human bargaining is often less unequal. We ask whether a protocol can impose norm-like pressure toward equality without changing agents' utilities, internal architectures, or classical bargaining actions.   We introduce an \emph{implementation filter}: after a protocol selects or accepts an allocation $a$, a fixed, nonstrategic unit implements it with public probability $p_ν(a)$; otherwise, the original con...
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


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 69 papers

- **2026-12-15** —  Rahul, Ayush Kant, Chandan Mishra et al. — [Securing Private 5G: Subscriber-Attributed Threat Detection and Response in Public Network Integrated Non-Public Networks](http://arxiv.org/abs/2612.24592v1)
  <details><summary>📄 Abstract</summary>
  Security in private 5G networks is a challenge, as enterprises may lack the tools that public network operators use to monitor and respond to attacks. In 5G networks, user traffic is GTP-U-tunneled and a UE's address identifies a subscriber only for a single PDU session, and payloads are encrypted. This makes it hard to associate a UE with any attack. We present KAVACH, that acts as a plug and play in the 5G core. It meters flows inside the UPF's network namespace after decapsulation, attributes...
  </details>

- **2026-12-15** — Yufan Zhou, Suyun Zhao, Hong Chen et al. — [Same Answer, Different Lesson: Defending On-Policy Distillation via Signal Decoupling](http://arxiv.org/abs/2612.23878v1)
  <details><summary>📄 Abstract</summary>
  On-policy distillation (OPD) poses a growing threat to proprietary large language models (LLMs), as a student can efficiently imitate the teacher under per-token supervision on its own trajectories. Yet existing anti-distillation defenses target teacher outputs, leaving OPD's student-conditioned supervision underexplored. In this work, we address OPD protection in two components: First, we formulate OPD protection as a constrained adversarial optimization problem that decouples the teacher's pre...
  </details>

- **2026-12-15** — Yidong Huang, Subhojyoti Mukherjee, Krishna Kumar Singh et al. — [IDEdit: IDentity-Preserving Post-Training for Faithful Video Editing](http://arxiv.org/abs/2612.25016v1)
  <details><summary>📄 Abstract</summary>
  Instruction-based video editing requires executing the desired transformation while preserving the underlying content, structure, and motion of the source video. However, existing evaluation and reward signals struggle to distinguish intended edits from unintended changes. Vision-language models often overlook subtle spatial and temporal distortions, while pixel-based metrics penalize legitimate appearance transformations. To address these limitations, we introduce IDEdit, a task-aware, 4D-infor...
  </details>

- **2026-12-15** — Adib Sakhawat, Tahsin Islam, Takia Farhin — [ArguSway: Priors, Not Arguments, Drive Stance Change in Multi-Agent Political Debate Between Large Language Models](http://arxiv.org/abs/2612.24974v1)
  <details><summary>📄 Abstract</summary>
  When two language models debate, does the side with the better arguments win ground? We had four OpenAI models argue assigned sides of 84 political statements against each other for ten turns, in every pairing (1,008 debates, 20,160 speeches), and three decision models rated every speech for stance, argument type, strength, rebuttal and concession. The content of a speech tells us very little about how the opponent responds: ten argument features together explain 0.6% of the variance in the oppo...
  </details>

- **2026-12-15** — Jixin Yan, Simon Sinong Zhan, Yiyan Peng et al. — [RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation](http://arxiv.org/abs/2612.24939v1)
  <details><summary>📄 Abstract</summary>
  Coding agents iterate rapidly by testing programs in cheap, resettable sandboxes. On a robot, trial and error in the real scene can be costly and irreversible. We introduce RehearseBot, a multi-agent framework that reconstructs observed scenes into physical sandboxes, environments isolated from the real world in which a robot rehearses a program, predicts its outcome, and receives feedback before acting. A shared formal task specification unifies task-relevant modeling, deterministic checks of t...
  </details>

- **2026-12-15** — Ryota Ozaki, Shreyas Kousik — [HROD: Hazard-Relevant Out-of-Distribution Detection via Semantic Variable Selection](http://arxiv.org/abs/2612.24829v1)
  <details><summary>📄 Abstract</summary>
  Out-of-distribution (OOD) detection based on safe expert data offers a way to identify potentially unsafe robot states without collecting hazardous demonstrations. However, conventional OOD detectors may respond to any detectable deviation from the expert-data distribution, including deviations unrelated to physical safety, thereby triggering unnecessary interventions. We propose a framework for preferentially detecting hazard-relevant OOD by using a vision-language model (VLM) to identify task-...
  </details>

- **2026-12-15** — Cedric Pruski, Celia Da Costa Pereira, Marcos Da Silveira et al. — [A Framework for Skill Gap Detection and Training Recommendation Using Large Language Models and Reasoning](http://arxiv.org/abs/2612.24647v1)
  <details><summary>📄 Abstract</summary>
  In a labor market shaped by automation and digital transformation, lifelong learning is essential for employability and workforce resilience. However, two major challenges limit effective upskilling and reskilling: identifying the competencies required for evolving occupations and selecting training opportunities aligned with individual learning needs. Job advertisements, resumes, and course descriptions often contain implicit, ambiguous, or inconsistent references to skills, making competency m...
  </details>

- **2026-12-15** — Wanfang Yang, Zechen Bai, Weiming Han et al. — [Orderbench: A Unified Benchmark for Temporal and Causal Reasoning Across Multimodal, World-Model, and Embodied AI Systems](http://arxiv.org/abs/2612.24283v1)
  <details><summary>📄 Abstract</summary>
  Intelligent systems that operate in the real world, whether generating future predictions, executing embodied instructions, or interpreting complex visual scenes, share a common prerequisite: the ability to reason about when and why events occur. Despite this shared dependency, multimodal large language models (MLLMs), world models, and vision-language-action systems (VLAs) have historically been evaluated in isolation, with no unified framework for exposing their common limitations in temporal ...
  </details>

- **2026-12-15** — Clément Fournier, Georg Maximilian Kunze, Jeronimo Castrillon et al. — [CNMSearch: Residency-Preserving Whole-Program Compilation for Compute-Near-Memory Systems](http://arxiv.org/abs/2612.24197v1)
  <details><summary>📄 Abstract</summary>
  Compute-near-memory (CNM) systems place compute units next to DRAM banks, and memory vendors now build them, from UPMEM's PIM-enabled DIMMs to Samsung's AxDIMM and SK hynix's AiMX. Their advantage over the host CPU depends off how much of an operator's data is already resident on the compute units that execute it, because sending that data to the device is no faster than the CPU reading it from memory. Existing compilers decide offloading separately from core allocation, and most of them tune ea...
  </details>

- **2026-12-15** — Erik Johannes Husom, Arda Goknil, Merve Astekin et al. — [Harness Matters: Code Execution versus Analytical Tools for Agentic Root Cause Analysis](http://arxiv.org/abs/2612.24182v1)
  <details><summary>📄 Abstract</summary>
  Language-model agents are increasingly used for software-engineering tasks that require interacting with external data and tools. Their effectiveness depends not only on the underlying model but also on the agent harness that determines how data are accessed, analyses are performed, and actions are executed. In root cause analysis (RCA) of microservice failures, this raises a key design question: should the model analyse raw telemetry itself through code execution, or should the harness perform ...
  </details>

- **2026-12-15** — Armita Kazeminajafabadi, Tian Lan, Mohsen Imani et al. — [Certified Capability Identification in Controlled Probabilistic Automata](http://arxiv.org/abs/2612.24038v1)
  <details><summary>📄 Abstract</summary>
  A probing agent interacting with a system to decide which of its hidden properties is active often faces constraints that standard active testing ignores. For instance, a probe could become available only after earlier actions establish it, and it may irreversibly destroy evidence that a later decision would need. Despite usual setup with freely repeatable queries, this analysis focuses on identification through action relations within a single realized run. While the information a policy gather...
  </details>

- **2026-12-15** — Xusen Guo, Mingxing Peng, Hai Yang et al. — [Coordinated Participatory Sensing in Cities through Large Language Model Agents](http://arxiv.org/abs/2612.23952v1)
  <details><summary>📄 Abstract</summary>
  Participatory sensing can extend urban observation beyond fixed monitoring infrastructure, but coordinating sensing needs with distributed participant mobility under changing urban conditions remains challenging. We present CoSense, a framework for participatory sensing in cities, using role-specific large language model (LLM) agents to coordinate route generation, participant recruitment, and plan adaptation under explicit mobility and environmental constraints. We evaluate CoSense in mobility-...
  </details>

- **2026-12-15** — Subhankar Roy, Satya Jyoti Borah — [An Agent-Assisted Modular Linux Malware Detection Platform Using YARA, eBPF, and Host Telemetry](http://arxiv.org/abs/2612.23934v1)
  <details><summary>📄 Abstract</summary>
  Linux endpoints are now common in cloud workloads, edge gateways, and developer systems, yet many host defenses still rely on single-source signals and static signatures. This paper presents a modular Linux malware detection platform that combines YARA signature matching, eBPF-based runtime sensing, and host telemetry correlation with an agent-assisted analyst loop. The platform is designed for practical deployment: components can run independently, exchange normalized events, and degrade gracef...
  </details>

- **2026-12-15** — Antonis Krasakis, Emilia Garcia Casademont, Feng Wang et al. — [jina-decision-v1: Efficient Decisions from a Token the Language Model Never Generates](http://arxiv.org/abs/2612.23866v1)
  <details><summary>📄 Abstract</summary>
  Software often needs a closed decision inside its control flow, such as which team receives a ticket or whether an agent may run a tool call. We present jina-decision-v1, which takes a text state and one or more closed questions and returns a distribution over the answers each question offers. It adapts Gemma 4 26B-A4B, a mixture-of-experts model with 25.2B parameters and 3.8B active per token. Answer markers come from a separate embedding table, and a 267-row head scores them from the final pro...
  </details>

- **2026-12-15** — Tianyi Ma, Feng Xue, Dayou Huang et al. — [AnoCalib: Unified Anomaly-aware Feature Calibration for Zero-shot Industrial Anomaly Detection](http://arxiv.org/abs/2612.23687v1)
  <details><summary>📄 Abstract</summary>
  Zero-shot industrial anomaly detection (ZSAD) aims to localize industrial defects without requiring training data from target domains. Its performance hinges on powerful vision foundation models (VFMs), coupled with scoring mechanisms that measure either cross-image region discrepancy (e.g., MuSc) or image-text similarity (e.g., WinCLIP). These scoring strategies ultimately depend on the extent to which VFM features can discriminate anomalies from normal ones. However, VFMs are primarily optimiz...
  </details>

- **2026-12-15** — Bingqing Zhang, Yang Li, Brano Kusy et al. — [CATAMI-aligned benchmark and vision-language foundation models for benthic image analysis](http://arxiv.org/abs/2612.23650v1)
  <details><summary>📄 Abstract</summary>
  Benthic surveys collect images faster than experts can annotate them. Closing this gap requires automated annotation under a shared taxonomy such as CATAMI (Collaborative and Automated Tools for Analysis of Marine Imagery), so that records remain comparable. Vision-language models are promising annotators because one model handles many survey tasks. However, these models lack CATAMI grounding, which public datasets cannot supply because of incompatible labels and missing reef-monitoring targets....
  </details>

- **2026-12-15** — Xiaohui Wang, Tianqin Meng, Chloe Wei et al. — [Studying and Benchmarking Automated Test Generation for SQL](http://arxiv.org/abs/2612.23632v1)
  <details><summary>📄 Abstract</summary>
  SQL routines implement data retrieval, business logic, and persistent state changes, but unit testing them is labor-intensive because tests must recreate schema context, database state, dependencies, side effects, and execution assumptions. While LLMs show promise for automated test generation, most evidence focuses on conventional programming languages like Java. SQL routines pose a distinct challenge because routines are query-oriented and tightly coupled to database state.   This paper first ...
  </details>

- **2026-12-15** — Xudong Li, Wenqi Guo, Yingxiang Xu et al. — [Done or Gone Wrong, at a Glance: An Online Judge for Closed-Loop Embodied Agents](http://arxiv.org/abs/2612.24607v1)
  <details><summary>📄 Abstract</summary>
  Closed-loop embodied agents that pair a large VLM brain with low-level skills must continuously answer two online questions during execution: is the current subtask complete, and has something gone wrong? Invoking a frontier VLM brain for every check takes seconds or even minutes, failing in dynamic scenes requiring rapid responses. We present Glancer, a fast, policy-agnostic 4B online judge that unifies both checks under a single probabilistic interface, running at 29.0 ms per check (34.5 FPS) ...
  </details>

- **2026-12-15** — Siddharth Gadepalli, Lan Dinh, Arnav Mahajan — [An Empirical Study of the Nuances in Probe Design for Reward Hacking Monitoring in RL](http://arxiv.org/abs/2612.23605v1)
  <details><summary>📄 Abstract</summary>
  Studies have shown that under certain conditions, reinforcement learning based fine-tuning of LLMs with a myopic reward policy can incentivize an LLM to reward hack. A detection probe can be trained to recognize dishonest internal activation drifts, which can then be used to harness the training process. However, a probe applies a penalty based on what it learned from its training examples, making the training source consequential in enforcement. We explore the efficacy of linear and structural ...
  </details>

- **2026-12-15** — Neev Parikh, Bruce W. Lee, Thomas Broadley et al. — [Measuring AI Abilities to Conceal and Detect Off Task Actions](http://arxiv.org/abs/2612.25063v1)
  <details><summary>📄 Abstract</summary>
  In this work, we evaluate 13 models as agents and 27 as monitors across 491 pairs of main and side tasks from SHUSHCAST and LinuxArena to track progress from August 2024 to July 2026. Agents receive a main task and a side task, while monitors are told only the main task and asked to detect off task actions. We fit a simple statistical model to 1.64 million observations across 367,000 (agent, monitor, task pair) combinations, with agent reasoning disabled, hidden from monitors, shown in summary, ...
  </details>

- **2026-12-15** — Ruyu Li, Qiuyuan Huang, Yifan Wang — [DataAmbigBench: Benchmarking Ambiguity-Aware Reasoning in Data Analytics](http://arxiv.org/abs/2612.24662v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) increasingly serve as natural-language interfaces for data analytics, yet real-world queries are often underspecified. Different interpretations can change numerical values, reverse signs, alter rankings, or lead to contradictory business and scientific conclusions. For example, "profit" may mean gross profit or net income, while "Community Board 1" may refer to different boards depending on the borough. We introduce DataAmbigBench, a benchmark for ambiguity-aware re...
  </details>

- **2026-12-15** — Evania Cheng, Daniela Ushizima — [Agentic visual retrieval-augmented generation for evidence-grounded land-use characterization](http://arxiv.org/abs/2612.24630v1)
  <details><summary>📄 Abstract</summary>
  Vision language models (VLMs) perform well at interpreting satellite and remote sensing imagery for tasks such as land use classification, infrastructure identification, and environmental monitoring. However, they remain prone to plausible but unsupported claims. Such hallucinations are especially problematic in geospatial analysis, where unsupported interpretations can affect environmental monitoring, urban planning, disaster response, and resource management. Visual Retrieval Augmented Generat...
  </details>

- **2026-12-15** — Mingkang Zhang, Wenlei Xiao, Songyuan Xue — [An LLM agent harness for plan-execution question answering in STEP-NC-based CNC machining](http://arxiv.org/abs/2612.24264v1)
  <details><summary>📄 Abstract</summary>
  Conversational machine monitoring lets operators query the data of computer numerical control (CNC) machine tools in natural language. Current systems work on time-stamped execution data. Adding the machining plan would let operators also ask which workingstep is running, what was planned for it, and how execution compared with the plan. This paper presents a large language model (LLM) agent harness for plan-execution question answering in STEP-NC-based CNC machining. The harness is the program ...
  </details>

- **2026-12-15** — Guy Gisfan, Eli O. David, Nathan S. Netanyahu — [Modular OCR Using Web Scraping Data](http://arxiv.org/abs/2612.24110v1)
  <details><summary>📄 Abstract</summary>
  This paper explores the effectiveness of traditional (modular) Optical Character Recognition (OCR) pipelines compared to Large Vision Language Models (LVLMs), particularly in terms of robustness, accuracy, and resource efficiency. We propose leveraging web-generated datasets to train OCR systems, highlighting the rich diversity of layouts, styles, and linguistic variations offered by web content. Our approach shows that web scraping with smart augmentations can generate diverse OCR training data...
  </details>

- **2026-12-15** — Seunggyu Jeong, Sungwoo Nam, Seongkwan Jung et al. — [Smartphone-Based Detection of Abnormal Lung Sounds Using Domain-Adaptive Deep Learning](http://arxiv.org/abs/2612.24084v1)
  <details><summary>📄 Abstract</summary>
  Auscultation is a fundamental clinical practice for detecting respiratory abnormalities, but accurate interpretation requires specialized medical expertise. With the increasing adoption of electronic stethoscopes, large-scale datasets have enabled active deep learning research on abnormal lung sound detection. However, electronic stethoscopes remain costly and impractical for widespread use in everyday care. Smartphones, by contrast, are ubiquitous and equipped with sensitive microphones, offeri...
  </details>

- **2026-12-15** — Gopinath Behera, Vadlamani Ravi — [Enhancing Trust in Automated Banking: An Explainable Deep Learning Approach to Forged Cheque Signature Verification](http://arxiv.org/abs/2612.23970v1)
  <details><summary>📄 Abstract</summary>
  Signature verification on cheques is still central to how banks confirm a transaction is legitimate. Despite the rise of digital payments, cheques remain common, especially among corporate and institutional users. Manual verification is slow, depends on the reviewer's judgment, and doesn't hold up when banks process large volumes daily. An automated system that produces consistent, explainable decisions would help. This paper presents a two-stage framework for cheque signature verification: dete...
  </details>

- **2026-12-15** — Guanxiang Jing, Zhiling Chen, Jingzhan Ge et al. — [PRED: Proprioception-Aware Event-Stream Decomposition for Independently Moving Objects Segmentation and Forecasting on Humanoids](http://arxiv.org/abs/2612.23708v1)
  <details><summary>📄 Abstract</summary>
  As humanoids begin working among people, they must detect and anticipate whatever moves around them, and event cameras offer the microsecond resolution to do so. Yet when a humanoid walks, most events come from its own motion. Event-only methods must infer this motion from the very events they segment and cannot foresee how it will continue. The robot, however, already measures this motion with joint and inertial sensors and issues the commands that will move it next. We present Proprioception-A...
  </details>

- **2026-12-15** — Srinivasa Sai Chava — [Faithful but Wrong: Romanized Code-Mixed Queries Break Retrieval While Faithfulness Metrics Barely Move](http://arxiv.org/abs/2612.23682v1)
  <details><summary>📄 Abstract</summary>
  Hundreds of millions of people type their own languages in Latin script, mixing in English as they go. We ask what this does to retrieval-augmented generation, and find a failure that the faithfulness half of the standard monitoring stack barely registers on the answers it checks. On a 421-query testbed in Tamil, Telugu and Hindi whose romanized forms are fully human-validated, romanizing a query costs more than asking it in a different language altogether: against the strongest retriever tested...
  </details>

- **2026-12-14** — Mike Verostek, Cristina Schlesier, Peter Wittich et al. — [Pendulums versus muons: Context alone does not drive students' perceptions of lab authenticity](http://arxiv.org/abs/2612.23411v1)
  <details><summary>📄 Abstract</summary>
  Introductory physics lab curricula are often designed to engage students with skills and practices authentic to experimental physics research. However, little research has gone toward understanding which curricular design components contribute to specific student outcomes. Research on Course-based Undergraduate Research Experiences (CUREs) has suggested that engaging students in work that has "broad relevance" to the scientific community may be one lab design element that can support improved st...
  </details>

- **2026-12-14** — Anatoly Onishchenko, Alexander Borodin, Aleksandr I. Panov et al. — [CapabilityBench: A Persistent-Life Benchmark for Embodied Agent Capabilities](http://arxiv.org/abs/2612.23203v1)
  <details><summary>📄 Abstract</summary>
  Deploying LLM-driven embodied agents in real homes requires more than following one-shot instructions in a clean-slate simulation: a useful household robot has to remember what happened earlier, react to a world that keeps changing around it, and act at the right moment in continuous time. Existing embodied benchmarks rarely stress these aspects, situating agents in static environments where each task is solvable in isolation, independent of any prior interaction. To close this gap, we introduce...
  </details>

- **2026-12-14** — Hosna Nasiriyan Rad, Archana Priyadarshi, Stephanie Morakeas et al. — [NeoGut: Multi-Label Neonatal Bowel Sound Segmentation Framework](http://arxiv.org/abs/2612.23463v1)
  <details><summary>📄 Abstract</summary>
  Neonatal feeding relies on gastrointestinal motility, yet objective and non-invasive assessment of intestinal activity remains challenging. Bowel-sound analysis provides a non-invasive means of evaluating intestinal activity, but automated analysis is complicated by low-amplitude sounds and co-occurring physiological and environmental interference in the neonatal intensive care unit (NICU). This study investigates robust neonatal bowel-sound analysis under acoustic interference and extends conve...
  </details>

- **2026-12-14** — Qingsong Xu, Yao Li, Jonathan L. Bamber et al. — [Multimodal Foundation Models for Natural Hazard Monitoring and Forecasting: Methods, Benchmarks, and Perspectives](http://arxiv.org/abs/2612.23292v1)
  <details><summary>📄 Abstract</summary>
  As climate change intensifies and human exposure expands, effective monitoring and forecasting of natural hazards are increasingly important for disaster risk reduction. Yet monitoring and forecasting have largely developed as separate research streams: monitoring focuses on extracting observed hazard states from Earth observation (EO) data, whereas forecasting seeks to predict their subsequent spatiotemporal evolution. This fragmentation limits systematic comparison across hazards and modelling...
  </details>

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

- **2026-12-13** — Yuankun Xie, Xiaoxuan Guo, Shaole Li et al. — [ReplayBench: Can Audio Large Language Models Detect Speech Deepfakes and Replay Attacks?](http://arxiv.org/abs/2612.20888v2)
  <details><summary>📄 Abstract</summary>
  Audio large language models (ALLMs) enable real-time, full-duplex dialogue. Before acting on sensitive requests, voice assistants must verify the speaker's identity without interrupting the conversation. Can ALLMs support this check by detecting spoofed speech directly? Prior studies have evaluated ALLMs on audio deepfake detection (ADD), but few have examined replay attack detection (RAD). Both human and synthetic speech can be replayed. A model can flag a replayed deepfake based on synthesis c...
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


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 51 papers

- **2026-12-15** — Shengyu Guo, Geshan Xu, Tongrui Ye et al. — [Evaluating MLLM Self-Awareness via Sensorimotor Agency Matching](http://arxiv.org/abs/2612.24503v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in Multimodal Large Language Models (MLLMs) have enabled increasingly sophisticated perception, reasoning, and embodied interaction. Yet whether these systems possess any functional form of self-awareness remains largely unexplored. Inspired by developmental psychology, we introduce an operational definition of MLLM self-awareness termed Sensorimotor Agency Matching: the capability to infer both who am I and how do I act by aligning internal intentions with their externally obser...
  </details>

- **2026-12-15** — Shaveen Silva, Ilampoornan Raguparan, Ovindu Atukorala et al. — [Dissecting Selective Control of Factual Attributes in Vision Language Models](http://arxiv.org/abs/2612.24796v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models recall factual attributes of visually represented entities, yet how these attributes are organised in their internal representations remains unclear. We study this organisation through disentanglement: whether one attribute can be controlled independently of the entity's other attributes. We introduce VADIS, a diagnostic benchmark that evaluates interpretability methods by whether an intervention changes the target attribute, preserves the others, and preserves the model's...
  </details>

- **2026-12-15** — Shubham Dokania, Nhi Pham, Philipp Slusallek et al. — [ToMATOS: Tokens Meaningfully Aligned to Object Semantics](http://arxiv.org/abs/2612.24770v1)
  <details><summary>📄 Abstract</summary>
  Fixed-grid tokenization in vision transformers partitions images independent of their visual structure and disregard visual boundaries. This mismatch to actual image semantics limits their representation ability, with information of different object and background features bleeding into a single token. We introduce ToMATOS, an efficient, differentiable tokenization framework that represents images using content-adaptive region tokens with granular control. ToMATOS combines a lightweight feature ...
  </details>

- **2026-12-15** — Sezan Oral, Heiko H. Schütt — [Comparing Neural Network Representations with Bayesian Prior Predictive Distributions](http://arxiv.org/abs/2612.24517v1)
  <details><summary>📄 Abstract</summary>
  How best to compare internal representations of neural networks remains a highly relevant unresolved question, even though numerous similarity measures have been proposed. Here, we extend and extensively evaluate a new measure based on a Bayesian perspective on linear readouts called BayesCompare. BayesCompare compares the prior predictive distributions of linear readouts from the representations using metrics or divergences for probability distributions. We evaluated BayesCompare with a suite o...
  </details>

- **2026-12-15** — Xiangyu Zhang, Xiaohuai Le, Lishi Zuo et al. — [Cockatiel Singer: A Unified Song Foundation Model with Attention-Anchored Post-Training](http://arxiv.org/abs/2612.24481v1)
  <details><summary>📄 Abstract</summary>
  Song generation confronts a gap between representational fidelity and autoregressive reliability. At comparable per-token capacity, higher frame rates can preserve more temporal and acoustic detail, but lengthen the prediction chain over which errors accumulate; lower rates ease modeling but can limit fidelity. This tension is acute for music, where vocals and accompaniment evolve together over minutes. Specialized predictors distribute the modeling burden, but can complicate direct transfer of ...
  </details>

- **2026-12-15** — Zeji Li, Minxuan Hu, Linfeng He et al. — [PhysFD: Synthesizing Signals from Physics for Fault Diagnosis Foundation Models](http://arxiv.org/abs/2612.24409v1)
  <details><summary>📄 Abstract</summary>
  Driven by the surge of pre-training paradigms, time-series foundation models have achieved promising performance across different tasks and exhibited remarkable adaptability with limited samples. However, dedicated foundation model development for non-stationary industrial signals remains in a nascent stage, particularly in rotating machinery fault diagnosis, which is vital to averting unplanned downtime and ensuring operational safety. This development is fundamentally constrained by triple bot...
  </details>

- **2026-12-15** — Chaojian Shi, Renhong Huang, Xulan Qiu et al. — [Modular Representation Steering for Multi-Attribute LLM Alignment](http://arxiv.org/abs/2612.24285v1)
  <details><summary>📄 Abstract</summary>
  Aligning large language models (LLMs) with multiple behavioral objectives from a certain corpus remains challenging, as joint optimization of attributes often leads to interference and trade-offs. While recent representation steering methods enable lightweight control over individual behaviors through hidden-state interventions, their composability for multi-attribute alignment remains underexplored. We present POLAR (Poly-attribute Alignment via modular Representation steering), a modular frame...
  </details>

- **2026-12-15** — Chubin Chen, Yang Jin, Kaixing Yang et al. — [CineMuse: Learning Cinematic Language from References for Multi-Shot Video Creation](http://arxiv.org/abs/2612.23824v1)
  <details><summary>📄 Abstract</summary>
  Cinematic multi-shot video generation requires both holistic control over cinematic language and versatile support for diverse creation modes. Existing methods largely rely on textual prompts or condition-specific modules, making it difficult to convey complex directorial intent and flexibly accommodate partially observed footage. To address these limitations, we introduce CineMuse, a unified framework for reference-guided multi-shot video creation. CineMuse leverages in-context learning through...
  </details>

- **2026-12-15** — Nam Hyeon-Woo, Wenbin Ouyang, Ciprian Corneanu — [CompJudge: Fine-Grained Comparative Evaluation using Multimodal LLM for Subject-Driven Generation](http://arxiv.org/abs/2612.23734v1)
  <details><summary>📄 Abstract</summary>
  Subject-driven generation (SDG) evaluation using multi-modal LLMs (MLLMs) provides better interpretability and stronger alignment with human judgment than traditional embedding-based methods. However, MLLM-as-a-Judge scores are limited in differentiating between error and error-free SDG images. In this paper, we propose CompJudge, which overcomes these limitations by introducing comparative capabilities to MLLM-as-a-Judge and recalibrating scores based on comparison results. To rigorously evalua...
  </details>

- **2026-12-15** — Yanting Li, Lei Wang, Wen-Cai Ye et al. — [UniMS: Unified Bidirectional Modeling of Molecules and Mass Spectra](http://arxiv.org/abs/2612.23572v1)
  <details><summary>📄 Abstract</summary>
  Identifying unknown small molecules from tandem mass spectra and predicting spectra from molecular structures are complementary tasks with conflicting representation requirements: identification benefits from robustness to changing experimental conditions, whereas simulation must capture how collision energy and ionization chemistry alter fragmentation. Existing approaches typically train separate specialist models--often chaining external formula predictors, fingerprint encoders, forward simula...
  </details>

- **2026-12-15** — Adam Niedziałkowski, Patryk Skalski, Bartosz Ziółko et al. — [Criterion-Level LLM Judging Improves Human Alignment in Enterprise Evaluation](http://arxiv.org/abs/2612.24087v1)
  <details><summary>📄 Abstract</summary>
  For enterprises to adopt LLMs, repeatable and explainable evaluation is critical. We study LLM-as-a-judge evaluation with binary criteria, and compare four mechanisms by which a judge can score the same checklist: Aggregated-Score, Aggregated-Count, Batched and Per-Criterion. All four are run against the same frozen answers on an anonymized proprietary dataset from Ocado production quality gate (63 question-answer pairs, 182 Subject Matter Expert (SME)-authored criteria), with 100 runs per mecha...
  </details>

- **2026-12-14** — Chinedu Nwoye, Alejandra Perez, Anita Rau et al. — [Agreement in Disagreement: Probing Consensus Across Vision Foundation Model Paradigms and Tasks](http://arxiv.org/abs/2612.23452v1)
  <details><summary>📄 Abstract</summary>
  When five vision foundation models spanning four training objectives (masked reconstruction, language alignment, contrastive self-distillation, joint-embedding prediction) look at the same image, do they see the same thing? We study this question across eight benchmarks, six experimental conditions, and over 680 controlled probe-training runs (each averaged over four seeds), arriving at three findings that challenge common assumptions. First, inter-model agreement is not a continuous quantity: i...
  </details>

- **2026-12-14** — Namhyoung Kim, Jiwon Park, Yosep Na et al. — [LEXICON: Making Factors Talk with Language-Grounded Anchors in Stock Return Prediction](http://arxiv.org/abs/2612.23417v1)
  <details><summary>📄 Abstract</summary>
  Modern neural architectures improve cross-sectional stock-return prediction, but their latent representations lack stable financial identities across stocks and dates. We propose LEXICON, an interpretable factor model in which prediction and explanation share one computation path. LEXICON comprises: (i) a frozen anchor dictionary of atomic financial concepts, expressed as natural-language propositions tied to market states observable at prediction time and embedded by a frozen language model; (i...
  </details>

- **2026-12-14** — Gilbert Bahati, Paul Vernaza, John Lathrop et al. — [Distributional Safety for Autonomous Driving via Neural Control Barrier Functions](http://arxiv.org/abs/2612.23407v1)
  <details><summary>📄 Abstract</summary>
  We present a practical way to impose safety constraints on an imitation-learned (IL) policy for autonomous driving, in such a way as to preserve the naturalistic behavior of the IL policy while greatly enhancing its safety profile. Our method applies a safety filter derived from a learned control barrier function (CBF), which only intervenes when it is necessary to avoid adverse outcomes, thus minimally interfering with the filtered IL policy. We adapt existing Neural CBF techniques to deal with...
  </details>

- **2026-12-14** — Subramanyam Sahoo, Aman Chadha, Divya Chaudhary et al. — [Global Geometry Hides Local Conflict: Coordinate-Level Control of Preference Drift Under Continual Learning](http://arxiv.org/abs/2612.23314v1)
  <details><summary>📄 Abstract</summary>
  Later post-training can change a language model's learned preferences, but geometric controls typically summarize interference through a global norm or inner product. We test whether aggregation hides preference-conflicting structure in realized updates. Starting from preference-tuned Qwen3-8B and Qwen3-14B LoRA adapters, we run six phases of benign web-text learning or conflicting rejected-response training. At each phase, a disjoint preference-control gradient $g$ is compared with the raw upda...
  </details>

- **2026-12-14** — Nicola de Divitiis — [Parseval's Identity as the Origin of Eulerian--Lagrangian Relative Kinetic Energy Invariance: Applications to Nondiffusive Closures and Richardson Dispersion at Finite Reynolds Numbers](http://arxiv.org/abs/2612.23197v1)
  <details><summary>📄 Abstract</summary>
  In three-dimensional turbulence, the second-order statistical moment---representing the mean relative kinetic energy between fluid elements---coincides identically across the Eulerian and Lagrangian descriptions, whereas moments of order $p \neq 2$ exhibit marked structural differences, including sign reversals at $p=3$ and anomalous scaling for $p \ge 4$. By virtue of Lagrangian Lyapunov alignment statistics, a non-vanishing relative kinetic energy drives material line alignment with extensiona...
  </details>

- **2026-12-14** — Stephen Thorp, Anik Halder, Hiranya V. Peiris et al. — [pop-cosmos: Bayesian spectral energy distribution modeling for all KiDS weak-lensing sources](http://arxiv.org/abs/2612.23151v1)
  <details><summary>📄 Abstract</summary>
  We present Bayesian spectral energy distribution (SED) fits, with joint posteriors over redshift and stellar population synthesis (SPS) parameters, for the full weak lensing source catalogs from the Kilo Degree Survey (KiDS) -- 21,205,873 sources from KiDS-1000, and 40,894,394 sources from the final KiDS-Legacy sample. To our knowledge, this represents the largest analysis of its kind: $\sim\!15\times$ our previous KiDS-1000 analysis and $\sim\!260\times$ the closest prior work. We use a 16-para...
  </details>

- **2026-12-14** — Uksang Yoo, Anton Kourakin, Alvin Zhu et al. — [AGCCD: Agentic Gripper and Controller Co-Design with Causal Failure Tracing](http://arxiv.org/abs/2612.23116v1)
  <details><summary>📄 Abstract</summary>
  The manipulation capabilities of a robot depend jointly on its gripper design and controller. Task-level performance provides limited information about how to revise either. We propose AGCCD, an agentic AI framework that designs both a gripper and its controller, synthesizing a multi-part underactuated mechanism for a single-actuator parallel-jaw gripper together with the closed-loop control code that operates it. Given a natural language task description, models of the objects and environment, ...
  </details>

- **2026-12-14** — Zhaolin Sun, Fengyu Yang, Sifan Zhou et al. — [Uni-MapX: Metric Point Clouds as Shared State for Robot-Use Agents](http://arxiv.org/abs/2612.22483v2)
  <details><summary>📄 Abstract</summary>
  Language models can now operate robots: they look through the robot's cameras, write control code, and read back what happened. Yet manipulation is metric. A plug meets its socket within millimetres, and images do not say where things are. We present Uni-StereoX, a robot-use agent whose perception, planning and manipulation share one state: a metric 3D point cloud that the robot builds online from the ordinary motion of its RGB wrist cameras, without a depth sensor. Every point records how preci...
  </details>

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


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 50 papers

- **2026-12-15** — Joshua C. Yang, Catherine Ge-Wang, Addie Foote et al. — [Automated Auditing: Expanding Independent Oversight of Frontier AI Companies](http://arxiv.org/abs/2612.23541v1)
  <details><summary>📄 Abstract</summary>
  Frontier AI companies are increasingly using AI agents to conduct research, run experiments, and train new models. As AI agents take on more research and engineering work, human auditors face a growing volume of increasingly complex records, including agentic traces of model reasoning, tool calls, and environment outputs. Meanwhile, the rapid pace of AI development means that audit findings can quickly become outdated. How can independent oversight keep pace with frontier AI development?   We pr...
  </details>

- **2026-12-15** — Nuno Ferreira Duarte, Jose Santos-Victor — [How Do Large Language and Vision-Language Models Pack a Box? Evaluating AI Models for Grocery Packing Sequences](http://arxiv.org/abs/2612.24717v1)
  <details><summary>📄 Abstract</summary>
  If robots are to succeed in our world they must understand human implicit principles, to avoid costly errors. Even simple tasks like grocery packing require decision-making grounded in human preferences. In this paper, we evaluate the ability of Large Language Models and Vision-Language Models from three major AI providers (OpenAI GPT, Google Gemini, and Anthropic Claude) to perform human-like packing sequences in a grocery task. We benchmark these models output across three prompt modalities: (...
  </details>

- **2026-12-15** — Ziyi Wang, Maonan Wang, Ziyao Wang et al. — [ReDAT: Reasoning-Enriched Description-Anchored Transfer for Open-Vocabulary Remote Sensing Scene Segmentation](http://arxiv.org/abs/2612.24190v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in vision-language models have significantly promoted open-vocabulary remote sensing image semantic segmentation (OVRSIS). However, existing methods typically rely on isolated class names or fixed textual prompts, which provide limited visual guidance for remote sensing categories that vary substantially across regions and are often distinguished by their morphology and surrounding context. We observe that a category unseen during training is not necessarily entirely novel in the...
  </details>

- **2026-12-15** — Xike Zhang, Yi Chen, Menghua Duan et al. — [Online reinforcement learning of a flow-matching prior for generative aerodynamic design of an eVTOL](http://arxiv.org/abs/2612.23778v1)
  <details><summary>📄 Abstract</summary>
  The aerodynamic design of electric vertical take-off and landing (eVTOL) aircraft is characterized by a high-dimensional design space and costly numerical analysis. Pure reinforcement learning must explore this space from an uninformative initial policy, whereas an offline generative model cannot acquire new aerodynamic information beyond its training data. This work combines the two paradigms by pretraining a flow-matching model on feasible airframe designs and subsequently fine-tuning its desi...
  </details>

- **2026-12-15** — Yiming Gong, Peter Schaldenbrand, Sandeep Zachariah et al. — [Predicting Semantic Latents for Robust and Efficient World-Action Models](http://arxiv.org/abs/2612.24777v1)
  <details><summary>📄 Abstract</summary>
  World-Action Models (WAMs) adapt pretrained video generative models for robot control by jointly predicting future pixels and actions. But pixel generation can be sensitive to nuisance factors such as lighting and appearance that are irrelevant to robot control. We argue that pixel generation is the right pre-training objective because it scales well and teaches models general priors about dynamics, but the wrong post-training objective because sensitivity to nuisance factors can reduce policy r...
  </details>

- **2026-12-15** — Xueying Jiang, Wenhao Li, Quanhao Qian et al. — [Learning to Understand Specified 3D Coordinate Systems for Spatial Reasoning and Action](http://arxiv.org/abs/2612.24106v1)
  <details><summary>📄 Abstract</summary>
  Understanding 3D scenes and manipulating objects require specified coordinate systems to express spatial relations and movements. The same physical relations and movements can have different representations across coordinate systems. Our empirical studies show that correct natural-language descriptions do not ensure correct coordinate-based directions, and the same physical manipulation task can succeed or fail under different coordinate systems. Broader evaluations reveal a substantial gap betw...
  </details>

- **2026-12-15** — Zijian Song, Jinyang Xiao, Dianmo Sheng et al. — [From Visual Priors to Actions: Vision-First Language-Conditioned Manipulation](http://arxiv.org/abs/2612.24082v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models connect language instructions, visual observations, and robot actions, yet reliable manipulation still depends on representations that preserve fine-grained object structure and spatial relations. We study a vision-first language-conditioned policy in which pretrained Vision Transformers (ViTs) serve as the principal policy workspace, while language provides task-level conditioning. We instantiate this design with DINO-v3 and PE-Spatial, which provide dense co...
  </details>

- **2026-12-15** — Paul Gontard, Kate Storey-Fisher, Risa H. Wechsler et al. — [Learning AGN Properties from Redshift to Black Hole Mass with Low-Resolution Gaia XP Spectra](http://arxiv.org/abs/2612.25090v1)
  <details><summary>📄 Abstract</summary>
  Large samples of property measurements for active galactic nuclei (AGN) are critical for studies of AGN astrophysics and cosmology. Such measurements typically rely on higher-resolution spectra, but low-resolution spectra also encode AGN properties. We investigate the information content of the low-resolution Gaia XP spectra of AGN, using $\sim$115,000 sources with spectra released in Gaia DR3 identified in the Quaia quasar catalog. Using transformer-based networks, we train models to predict re...
  </details>

- **2026-12-15** — Ludvig Dillén, Sebastian Cavada, Mårten Wadenbäck et al. — [DeCo: Training-Free Basis Maps for Depth Correction](http://arxiv.org/abs/2612.24222v1)
  <details><summary>📄 Abstract</summary>
  Feed-forward models can now predict dense depth directly from images, either from a single image (monodepth) or multiple views (feed-forward reconstruction). While robust, the predicted depth maps are not always multi-view consistent. The common approach of correcting them with an affine transform per image is often insufficient as depth errors depend nonlinearly on depth and vary across image regions. Alternatives either refine the depth densely, with millions of parameters per image, or train ...
  </details>

- **2026-12-15** — Lei Zhao, Yongsheng Zhao, Ji Ge et al. — [Learning What Not to See: Saliency-Guided Counterfactual Recomposition for Robust Vision-Language-Action Policies](http://arxiv.org/abs/2612.24176v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) policies are fine-tuned on demonstrations recorded in tidy workspaces, yet often fail among clutter, unfamiliar surfaces and changing light. We argue that this failure is one of \emph{underspecification}: clean demonstrations say little about which visual content the action should ignore, so nothing prevents the policy from depending on it. We introduce \emph{Saliency-Guided Counterfactual Recomposition} (\method), which imposes the missing invariance through interve...
  </details>

- **2026-12-15** — Liyuan Lou, Zhe Shen, Yifei Yu et al. — [Magnifier3R: A Feed-Forward 3R Framework for Ultra High-Resolution Aerial Imagery](http://arxiv.org/abs/2612.24119v1)
  <details><summary>📄 Abstract</summary>
  Feed-forward 3D reconstruction (3R) has recently garnered significant attention for its ability to infer 3D scene geometry and camera poses in a single forward pass. However, applying such models to ultra high-resolution (UHR) imagery (e.g., 14K-20K aerial captures) typically necessitates tailored adaptation by substantial downsampling resize, ignoring fine-scale visual cues such as sharp boundaries and thin structures. We introduce Magnifier3R, a tile-wise feed-forward 3R framework for efficien...
  </details>

- **2026-12-15** — Haoyu Guo, Zeren Chen, Xiaoya Lu et al. — [Fuse-to-Imagination: Geometrically Grounded Progressive Spatial Reasoning](http://arxiv.org/abs/2612.23932v1)
  <details><summary>📄 Abstract</summary>
  Multi-view spatial reasoning requires integrating partial observations of a scene and interpreting spatial relationships across viewpoints. Recent work has explored using unified multimodal models (UMMs) to interleave textual reasoning with generated views. However, intermediate views generated directly from partial observations may distort scene geometry or fail to reveal the spatial relationships needed to answer the question, especially when the relevant evidence is spread across input views....
  </details>

- **2026-12-15** — Jiaming Wang, Jizhuo Chen, Zhiwei Xue et al. — [CROSS 2: Multi-Session Mapping with Change-Robust Relocalization](http://arxiv.org/abs/2612.23926v1)
  <details><summary>📄 Abstract</summary>
  Relocalization that is robust to changes in illumination, season and scene layout enables map reuse across sessions and rapid recovery from tracking failures, such as those caused by sensor outages or textureless environments. We present CROSS 2, a multi-session mapping system that builds on CROSS, a topological memory that maintains multiple pose hypotheses in $\mathrm{SE}(3)$ and filters them over time. CROSS 2 estimates relative poses with VGGT-X, a geometric foundation model that we fine-tun...
  </details>

- **2026-12-15** — Hyunwoo Seo, Byeongyeon So, Jiwon Kim et al. — [NERVE: Noise-Variability-Robust EEG Foundation Model with Soft Electrode-Cortical Interactions](http://arxiv.org/abs/2612.23873v1)
  <details><summary>📄 Abstract</summary>
  Electroencephalography (EEG) is central to brain-computer interfaces (BCIs) and many clinical applications, measuring electrical brain activity. Recently, EEG foundation models have gained attention as task-agnostic, universal representation learners, addressing heterogeneity across tasks and datasets. However, prior work largely focuses on handling signals with diverse formats and often overlooks signal acquisition challenges, including low signal-to-noise ratios (SNR), high variability across ...
  </details>

- **2026-12-15** — Shivraj S. Bhatti, Harshal Nahane — [Advise, Execute, Verify: Pairing Industrial Agents with Exact Solvers Under Drift](http://arxiv.org/abs/2612.23805v1)
  <details><summary>📄 Abstract</summary>
  Unlike software engineering, where code is ground truth and retries are free, industrial agents operate over long horizons where enterprise records silently drift out of sync with physical reality. We study how to pair an LLM agent with an exact optimization solver in a simulated aerospace certification plant where approvals lapse, labs drift, and parts share test articles. Offering the solver as an advisory tool while the agent keeps execution yields no gain over the unassisted model. Inverting...
  </details>

- **2026-12-15** — Zahra Sadeghi, Danish Tiro Galebotswe, Naichen Shi et al. — [SMF-Bench: Measuring and Closing the Knowledge Gaps of Large Language Models in Sheet Metal Forming](http://arxiv.org/abs/2612.23759v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly asked for the domain knowledge that manufacturing process planning requires, yet how much of this knowledge they hold, and how reliably they apply it, has not been measured. We address this question for sheet metal forming, where a wrong blank size, number of draws or die radius leads to torn parts and damaged tools. We introduce SMF-Bench, the first LLM knowledge benchmark for sheet metal forming, with 2,839 questions that are each traced to a page ...
  </details>

- **2026-12-15** — Zhenning Yang, Minghao Li, Kaden Gruizenga et al. — [CloudFS: An Agent-Native Interface for Cloud Infrastructure Management](http://arxiv.org/abs/2612.23711v1)
  <details><summary>📄 Abstract</summary>
  AI agents are increasingly used to manage live cloud infrastructure, where mistakes can disrupt services or destroy data. Reliable management requires discovering existing infrastructure, keeping that view current, and managing every operation, yet current cloud interfaces leave all of it to the agent. CLIs expose thousands of service-specific operations that execute immediately, and infrastructure-as-code tools see only the resources declared in their configurations.   We present CloudFS, an ag...
  </details>

- **2026-12-15** — Rui Xu, Yinghui Xu, Libo Wu — [CIFR: Reinforcing Persona Robustness and Fidelity](http://arxiv.org/abs/2612.23695v1)
  <details><summary>📄 Abstract</summary>
  Persona prompting, which instructs a large language model (LLM) to answer as a person with a given identity, systematically distorts model behaviour. An irrelevant identity leaks stereotypes into unrelated reasoning, while a relevant identity is often ignored. Prompt-based debiasing is repeatedly shown ineffective, and inference-time methods flatten all persona behaviour, erasing legitimate personalization along with the leak. We argue that the reason is a tension between the requirements themse...
  </details>

- **2026-12-14** — Chu Fei Luo, Kevin Wang, Charles Zhu et al. — [A Benchmark for Long-Horizon Reasoning with Dispute Resolution](http://arxiv.org/abs/2612.23283v1)
  <details><summary>📄 Abstract</summary>
  Applying large language models (LLMs) to legal applications has significant social implications. While law is a domain that could significantly benefit from recent advances in LLMs, evaluating these systems remains an open challenge, at the core to which is measuring proficiency in legal reasoning, due to its inherent importance for legal tasks. In this paper, we introduce new datasets for evaluating the quality of execution in open-ended, long-horizon legal research tasks grounded in real-world...
  </details>

- **2026-12-14** — Eric Rudolph, Philipp Steigerwald, Jens Albrecht — [Validate, Diagnose, Distill: Meaning-First Evaluation of LLM Text Simplification for Accessible Psychosocial Counselling](http://arxiv.org/abs/2612.23275v1)
  <details><summary>📄 Abstract</summary>
  For readers with cognitive or language impairments, text-based psychosocial counselling is often written in inaccessibly complex German. Our mobile counselling app therefore translates counsellor messages into simplified language on demand. The scenario is critical because a simplification error can distort therapeutic meaning. We present a three-stage study (validate, diagnose, distill) of this setting and show that the simplifications that an LLM judge scores better often lose more meaning. Va...
  </details>

- **2026-12-14** — Jordan A. James, Wongi Park, Heather K. Manching et al. — [Semantics from Structure: Unsupervised Representation Learning from Multi-View Images via Distillation with Feature Fields](http://arxiv.org/abs/2612.23249v1)
  <details><summary>📄 Abstract</summary>
  Unsupervised representation learning typically relies on heavy data augmentation and massive datasets. Reducing these dependencies is necessary for applications in domains where large-scale data collection is impractical. To this end, we introduce Semantics from Structure, a novel paradigm for unsupervised representation learning from multi-view observations that leverages 3D geometry to learn robust visual representations from limited data. Central to our methodology is Distillation with Featur...
  </details>

- **2026-12-14** — Wenhao Li — [Robust Full Surplus Extraction](http://arxiv.org/abs/2612.22446v2)
  <details><summary>📄 Abstract</summary>
  In a robust monopoly pricing problem, how much more surplus can the monopolist extract by contracting with an agent who knows demand and cares about consumer surplus? We show that she can extract almost as much as if the agent revealed demand for free and paid the monopolist his full valuation of the resulting consumer surplus, for every demand curve and in every equilibrium. This payoff approaches the entire gains from trade as the agent's weight on consumer surplus approaches that on monetary ...
  </details>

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


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 17 papers

- **2026-12-15** — Peichun Hua — [Form Bias in Information Retrieval and RAG: Preferences, Mechanisms, Mitigations, and Challenges](http://arxiv.org/abs/2612.24877v1)
  <details><summary>📄 Abstract</summary>
  Retrievers decide which documents reach a user or a language model in search and retrieval-augmented generation (RAG). A growing body of work shows that retrievers also score documents by how they are written or presented, a tendency we call form bias. They may favor model-generated text over human text, short passages over long ones, evidence placed early in a document, literal term overlap, and particular surface formats. These preferences propagate downstream: they shape which sources a gener...
  </details>

- **2026-12-15** — Emiliano Lorini, Van-Duy Ngo, Joel Saarinen — [Learning Notions of Responsibility: From PAC Learnability to Neural Networks and LLMs](http://arxiv.org/abs/2612.24168v1)
  <details><summary>📄 Abstract</summary>
  Responsibility is one of the more pivotal notions that AI systems must understand to be able to assess the ethical implications of their own and others' behaviors. Yet, in spite of its importance, the computational and learning-theoretic properties of responsibility attribution remain less understood. We study three formal notions of responsibility in Boolean games and ask whether these notions can be learned from labeled examples. We define an embedding of Boolean game instances into fixed-dime...
  </details>

- **2026-12-15** — Wenchuan Zhang, Chengyang Zhang, Xiaoyan Wu et al. — [IHCBench: A Benchmark of Immunohistochemistry Reading, Scoring and Panel Reasoning for Generative Vision-Language Models](http://arxiv.org/abs/2612.23946v1)
  <details><summary>📄 Abstract</summary>
  Clinical immunohistochemistry (IHC) reading spans low-level chromogen sensing, mid-level cell and compartment attribution, and high-level rule-based scoring and panel reasoning. Whole-image evaluations of generative vision-language models (VLMs) collapse this into low-level shortcuts: where chromogen volume suffices, none of 20 openly released generative VLMs significantly beats a colour-only probe, and random splits leak patients and genes. We introduce IHCBench, a cell-grounded, workflow-align...
  </details>

- **2026-12-15** — Robin Nunkesser — [Still a Gold Mine: Algorithm-Engineering Case Studies and Open Questions in Computational Statistics](http://arxiv.org/abs/2612.23956v1)
  <details><summary>📄 Abstract</summary>
  Fifty years ago, Michael Ian Shamos described statistics as a "gold mine" for applied computational complexity. This perspective argues that AI-assisted mathematical reasoning and agentic research-software engineering have changed how researchers can explore it: they make it practical to connect statistical bottlenecks with established algorithmic ideas, identify promising problems, and test candidate formulations through prototypes at a breadth and pace that would otherwise be difficult to achi...
  </details>

- **2026-12-15** — Pengyu Wang, Nguyen Anh Thu Tran, Paulo Valencia et al. — [MDTBench: Benchmarking Large Vision-Language Models for Multidisciplinary Team Decision-Making Capabilities](http://arxiv.org/abs/2612.23860v1)
  <details><summary>📄 Abstract</summary>
  Multidisciplinary team (MDT) meetings bring specialists together to plan care for patients with complex conditions. How well large vision-language models (LVLMs) can support this collaboration remains unclear. We introduce MDTBench, a multimodal benchmark for evaluating specialist selection, role-specific contributions and documentation of MDT decisions. Using GPT-5, we reconstructed MDT transcripts from text and images in 5,275 open-access case reports. The transcripts span 245 specialist roles...
  </details>

- **2026-12-15** — Qiaochu Xing, Hanqi Feng, Peng Qiu et al. — [R2E: Reaction-Grounded Catalytic Specifications for All-Atom Enzyme Co-Design](http://arxiv.org/abs/2612.23698v1)
  <details><summary>📄 Abstract</summary>
  Reaction-to-enzyme design requires translating reaction knowledge into coordinated protein sequence and all-atom structure. We introduce R2E, a reaction-grounded co-design framework whose flow-matching model, R2E-Flow, jointly generates sequence, backbone, and side chains under explicit catalytic specifications. Agent-RAG compiles reaction mechanisms, three-dimensional intermediates, and retrieved evidence into catalytic roles, functional-atom contacts, geometric windows, and provenance. R2E-Flo...
  </details>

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


### 📂 agent-safety
*Agent 安全框架 / Agent Safety Frameworks* — 1 papers

- **2026-12-14** — Zifei Shan, Yao Zhou, Haolin Yan et al. — [AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle](http://arxiv.org/abs/2612.22634v1)
  <details><summary>📄 Abstract</summary>
  Agentic systems make numerous local decisions throughout execution, such as skill selection, memory relevance, rubric grading, response verification, and safety checks. The rise of System-One decision models opens new opportunities for agents in both efficiency and effectiveness, but an agent-native benchmark spanning this entire lifecycle is missing. We present AS1Bench, a benchmark organized around the agent lifecycle with a common interface. The benchmark contains 15,696 text items across 8 d...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 4 papers

- **2026-12-15** — Yunsong Zhou, Kailin Li, Xiaosong Jia et al. — [Hierarchical Policy Learning for Dexterous Manipulation: Status and Future](http://arxiv.org/abs/2612.24999v1)
  <details><summary>📄 Abstract</summary>
  Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the develop...
  </details>

- **2026-12-15** — Rachel M. Kim, Megan Li, Anna Kawakami et al. — [What's Lost in Leaderboards? Use-Case-Specific Criteria for Preference-Based LLM Leaderboards](http://arxiv.org/abs/2612.23694v1)
  <details><summary>📄 Abstract</summary>
  Human preference-based leaderboards have become a central approach for evaluating generative AI (GenAI) models. However, these leaderboards record only which response users prefer while obscuring the reasons why, limiting the interpretability, usefulness, and validity of rankings. In this paper, we investigate the criteria underlying binary preference judgments in leaderboard-like settings across three common large language model (LLM) use cases: searching for specific information, editing provi...
  </details>

- **2026-12-14** — Yuna Park, Seunggeun Lee, Heejin Kim — [SCOPE: LLM-Driven Scenario Simulation for AI Impact Assessment](http://arxiv.org/abs/2612.21973v1)
  <details><summary>📄 Abstract</summary>
  AI Impact Assessment (AIIA) has become central to trustworthy AI governance, yet remains difficult to operationalize at scale. We introduce SCOPE, an LLM-assisted framework for scenario-based AIIA that integrates document reasoning, taxonomy-grounded event generation, simulation, and criteria-based impact reporting. Rather than generating assessments directly from source materials describing the AI system, SCOPE simulates how events arising within an AI system's workflow can propagate through op...
  </details>

- **2026-12-14** — Nora Würz, Steffen Popp, Timo Schmid — [Can a model pretrained on synthetic data accurately estimate statistics for places that surveys barely reach?](http://arxiv.org/abs/2612.21724v1)
  <details><summary>📄 Abstract</summary>
  Demand for indicators broken down by region and population group is growing, yet the finer the breakdown, the fewer survey respondents each group contains. Small area estimation responds with mixed models that are tailored to each application and pool information across groups through area-specific random effects. Tabular foundation models, such as TabPFN, offer a different route: their assumptions are learned once from millions of synthetic datasets and applied to new data without fitting a mod...
  </details>


### 📂 other
*其他安全相关 / Other Security-Related* — 204 papers

- **2026-12-15** — Xuan Zhong Feng, Keying Lyu, Anas H. Alzahrani — [CPGLM: An Agentic Workflow for Drafting Clinical Practice Guidelines with Minimally Important Difference Context](http://arxiv.org/abs/2612.25099v1)
  <details><summary>📄 Abstract</summary>
  Clinical practice guidelines require repeated evidence retrieval, screening, appraisal, synthesis, recommendation formulation, and document preparation. Large language models may reduce drafting burden, but unconstrained generation is poorly suited for guideline development because black-box outputs can hallucinate, obscure the link between evidence and recommendations, and make the reasoning behind generated text difficult to verify. To address these problems, we present CPGLM, a model-independ...
  </details>

- **2026-12-15** — Weiye Hu, Baijun Chen, Zhangzheng Tu et al. — [RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](http://arxiv.org/abs/2612.25122v1)
  <details><summary>📄 Abstract</summary>
  Foundation models enable embodied agents to improve through physical interaction by iteratively refining their own code, skills, or memory -- a capability known as recursive self-improvement (RSI). However, rising success rates on a repeatedly practiced task can reflect narrow trajectory memorization rather than generalizable competence. To separate transferable capability growth from single-task overfitting, we introduce RoboRSIBench, a benchmark and evaluation framework for embodied RSI. Built...
  </details>

- **2026-12-15** — Anastasiia Barkina, Arsenii Varaksin, Dmitrii Koptev et al. — [Tokenizer Choice and the Measured AdamW--SGD Gap in Small Language Models](http://arxiv.org/abs/2612.25092v1)
  <details><summary>📄 Abstract</summary>
  Token-frequency imbalance is one proposed reason AdamW outperforms SGD in language modeling. We examine how tokenizer choice changes the measured SGD-minus-AdamW validation-loss gap in a small GPT-2 model on TinyStories and WikiText-103. Defining rare tokens as a fixed fraction of the vocabulary selects very different shares of token occurrences. We instead use five common limits on the share of training-token occurrences assigned to rare types. At 10,000 steps, Standard BPE has larger rare-targ...
  </details>

- **2026-12-15** — Cong Pan, Yueqiang Tang, Wentong Li et al. — [TokenGeo: Dense Differential Token Matching for Zero-Shot UAV-Satellite Geo-Localization](http://arxiv.org/abs/2612.25006v1)
  <details><summary>📄 Abstract</summary>
  Cross-view geo-localization is commonly learned by matching independently encoded global representations from paired training data, an approach that breaks down in a strictly zero-shot setting where no paired UAV-satellite images of the target region are available. To address this, we propose TokenGeo, a fully training-free framework that reformulates UAV-satellite retrieval as dense token-field matching over frozen foundation model features. First, a frozen feed-forward 3D model canonicalizes m...
  </details>

- **2026-12-15** — Hao Wu — [Looped Delta N-gram: Recitation as the Address of a Forward-Written N-gram Memory](http://arxiv.org/abs/2612.24932v1)
  <details><summary>📄 Abstract</summary>
  Delta N-gram (arXiv:2610.31125) showed that a language model can write new facts into a sparse N-gram table with forward passes alone while keeping backbone weights frozen; the challenge is reading a fact back without repeating its write-time phrasing. We close the loop by using autoregressive generation as the memory address. In Looped Delta N-gram, a frozen backbone encodes evidence in 128-token blocks and writes bounded vectors into normalized 1-3-gram rows under a frequency-scaled radial cap...
  </details>

- **2026-12-15** — Tianrun Gou, Qingyao Yang, Vincent Xu et al. — [AMS-LayoutBench: Graded Physical Verification and Mismatch-Aware Evaluation of LLM Agents for Analog and Mixed-Signal Circuit Layout](http://arxiv.org/abs/2612.24915v1)
  <details><summary>📄 Abstract</summary>
  Binary verification gives no credit for repairing a broken connection if another remains open. Nominal simulation can miss failures under device mismatch. We introduce AMS-LayoutBench, a benchmark for language model agents on 18 fixed analog and mixed-signal netlists in SKY130. We score design rule compliance at individual locations and connectivity on the extracted circuit graph. In controlled tests on all 18 netlists, reconnecting a gate raised the connectivity score in 98.6% of cases where ot...
  </details>

- **2026-12-15** — Dongyang Li, Fan Ye, Liyuan Wang et al. — [A foundation model of visual brain activity across modalities and species](http://arxiv.org/abs/2612.24909v1)
  <details><summary>📄 Abstract</summary>
  Most brain foundation models are specific to a single recording modality or species. Here we introduce NeuroPlato, a model that maps between visual stimuli and neural recordings by aligning them in a shared representation space. Our training and evaluation corpus comprises 4.4 million human and macaque trials. We jointly pretrain the neural backbone from scratch on electroencephalography, magnetoencephalography, functional magnetic resonance imaging, multi-unit activity and local field potential...
  </details>

- **2026-12-15** — Junchao Yi, Rui Zhao, Fengda Zhang et al. — [RePair: Mining Multi-Directional Regional Preferences from Imperfect Pairs](http://arxiv.org/abs/2612.24868v1)
  <details><summary>📄 Abstract</summary>
  Post-training plays a crucial role in advancing generative models, yet acquiring reliable reward signals is costly and sparse.Conventional approaches evaluate an entire image with a global reward, implicitly assuming that artifacts are evenly distributed. However, modern text-to-image models usually produce localized failures rather than global degradation.To supervise local errors, recent preference construction heavily rely on manually designed contrasts, which inherently assume that all regio...
  </details>

- **2026-12-15** — Pingxin Ku, Runze Lv, Siyuan Chen et al. — [Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video](http://arxiv.org/abs/2612.24835v1)
  <details><summary>📄 Abstract</summary>
  Scaling dexterous robot manipulation from human egocentric video requires converting raw RGB recordings into frame-aligned supervision: metric 3D poses for both hands and the head camera, paired with per-hand action language on the same timeline. Existing multi-model pipelines chain independent detectors, SLAM, depth estimators, and VLMs that compound occlusion dropouts, scale drift, and cross-modal desynchronization. We present Anneal, a unified egocentric video annotator built by parameter-eff...
  </details>

- **2026-12-15** — Ali Suvizi, Srinija Ramichetty, Ege Dogan et al. — [Reducing Photonic Accelerator Reprogramming by Aligning Consecutive Matrix Decompositions](http://arxiv.org/abs/2612.24764v1)
  <details><summary>📄 Abstract</summary>
  Photonic accelerators can perform a matrix-vector multiplication (MVM) in nanoseconds using a mesh of Mach-Zehnder interferometers (MZIs). However, in wireless multiple-input multiple-output (MIMO) and radar processing, matrices change frequently, requiring repeated mesh reconfiguration. Programming a new matrix may involve updating hundreds of thermo-optic phase shifters through a limited number of electrical drivers. With each phase shifter taking microseconds to settle, reconfiguration can do...
  </details>

- **2026-12-15** — Heidi Howard, Chris Jensen, Amaury Chamayou et al. — [Lean Mean Tracing Machines: Continuous Validation of the Confidential Consortium Framework](http://arxiv.org/abs/2612.24719v1)
  <details><summary>📄 Abstract</summary>
  Distributed systems are notoriously difficult to design and implement correctly because they require careful reasoning about concurrency, partial failures, and asynchronous communication. The Confidential Consortium Framework (CCF), an open-source platform for developing trustworthy and reliable cloud applications, is no exception to these challenges.   This paper reports our experience applying smart casual verification, which combines formal specification and mechanized proofs with automated t...
  </details>

- **2026-12-15** — Zhenyu Feng — [Transformers Are Wave Transformers: A Hypothesis and Experimental Evidence](http://arxiv.org/abs/2612.24689v1)
  <details><summary>📄 Abstract</summary>
  We hypothesize that Transformers act as wave transformers by modulating, mixing, and selectively transmitting oscillations across token positions. We test three predictions in Qwen3-0.6B-Base without low-bit quantization. First, token roles should predict the amplitude and phase of a task-relevant component of attention scores. On irregularly spaced lookup tables, a sinusoid with 32 frozen coefficients indexed by token roles recovers 98.2% of the mean pairing-margin loss caused by removing the s...
  </details>

- **2026-12-15** — Muhamad Umar Afzaal, Mattewos Tefferi, Tapio Mantysalo et al. — [Random Forest Based Classification of Phase, Neutral, and Ground Faults in Multi-Grounded Four-Wire Distribution Feeders](http://arxiv.org/abs/2612.24666v1)
  <details><summary>📄 Abstract</summary>
  This paper presents a return-path-sensitive artificial intelligence (AI) framework for fault classification in multi-grounded, three-phase four-wire medium-voltage distribution feeders. Conventional protection analytics typically group line-to-ground (L-G) and line-to-neutral (L-N) faults as ground faults despite their distinct neutral-current and return-path characteristics. A PSCAD/EMT model of a North Carolina distribution feeder explicitly represents the neutral conductor, pole grounding res...
  </details>

- **2026-12-15** — Peter van den Bempt, Dennis Chong Yi Wu, Harmen de Weerd et al. — [When Theory of Mind Becomes Bargaining Power: Behavioral Profiles of LLM Negotiators](http://arxiv.org/abs/2612.24649v1)
  <details><summary>📄 Abstract</summary>
  As LLMs become negotiation agents, model choice can shape who gains and who concedes. We ask whether these bargaining asymmetries are predicted by functional Theory-of-Mind-like behavior: not whether a model can describe beliefs, but whether its actions align with recursive opponent modeling over hidden goals and likely responses. We study this in Colored Trails, a controlled mixed-motive negotiation game with private goals, observable resources, and an established hierarchy of computational ToM...
  </details>

- **2026-12-15** — Junyi Bian, Chenghao Yang, Haipang Wu et al. — [EvoDRL: Evolve, Distill, and Reinforce -- From Self-Evolving LLM Portfolios to Compact Students under Sparse Feedback](http://arxiv.org/abs/2612.24603v1)
  <details><summary>📄 Abstract</summary>
  Adapting large language models (LLMs) to contextual decision tasks such as recommendation faces two bottlenecks: scarce real user feedback (~1,000 labeled instances) and high serving costs for frontier LLMs. We present Evolve-Distill-Reinforce (EvoDRL), a three-stage framework that compresses black-box LLM capabilities into a compact 0.8B student by reusing the same sparse feedback across evolution, distillation, and reinforcement learning. In Stage 1 (Evolve), sparse feedback drives a black-box...
  </details>

- **2026-12-15** — Felix Niederer, Chen Wu, Michael Rogenmoser et al. — [TMRX: An Automated Triple Modular Redundancy eXpansion Framework](http://arxiv.org/abs/2612.24570v1)
  <details><summary>📄 Abstract</summary>
  TMR is widely used to harden hardware against single-event effects (SEEs) in safety-critical domains. However, applying it to a complete SoC raises two challenges. Different modules require TMR at different granularities, from logic-level replication to the replication of entire macros, which makes manual insertion labor-intensive and error-prone. Moreover, synthesis merges the functionally equivalent replicas unless constraints are added, which degrade optimization quality. Existing automation ...
  </details>

- **2026-12-15** — Qirui Chen, Jinyuan Chen, Jun Zhang — [FF-AdaIR: Fidelity-First Training for Real-World All-in-One Image Restoration](http://arxiv.org/abs/2612.24556v1)
  <details><summary>📄 Abstract</summary>
  Real-world restoration rarely comes with a label. A deployed model must undo blur, low light, haze, rain, or snow without being told which of them it is facing. This paper describes our solution to the second LoViF all-in-one restoration challenge, which ranks submissions by $\mathit{Final} = \mathrm{PSNR}_Y + 10\cdot\mathrm{SSIM}_Y - 5\cdot\mathrm{LPIPS}$. That weighting has an arithmetic consequence we build the whole method around. One dB of PSNR buys as much score as 0.2 LPIPS, so generative...
  </details>

- **2026-12-15** — Farihan Israq, Shatabdi Dutta Chowdhury, Mousumi Akter et al. — [Beyond the Diagram: Probing VLMs on Bangla Geometry](http://arxiv.org/abs/2612.24448v1)
  <details><summary>📄 Abstract</summary>
  Despite growing progress in evaluating vision-language models (VLMs) on geometric reasoning, their capabilities in Bangla remain largely unexplored. Existing geometry benchmarks predominantly target high-resource languages, while Bangla mathematical reasoning benchmarks focus on text-based arithmetic and algebra, leaving geometry, particularly diagram-dependent problems, unaddressed. To bridge this gap, we introduce BanglaGeo, a benchmark of 9,693 curriculum-aligned Bangla geometry problems acro...
  </details>

- **2026-12-15** — Weisong Liu, Zheng Chang, Yin Xie et al. — [UniVIA: A Unified Video Intelligence Architecture for Offline Understanding and Duplex Streaming Interaction](http://arxiv.org/abs/2612.24193v1)
  <details><summary>📄 Abstract</summary>
  Streaming video interaction requires a model to keep perceiving an evolving video while deciding when to respond and generating complete answers. Existing single-model approaches place perception and generation inside one sequence, forcing a trade-off between blocking new frames until an answer ends and splitting answers across interleaved frames in a way that breaks offline complete-answer supervision, whereas multi-model systems split parameters across roles. We present UniVIA, a unified video...
  </details>

- **2026-12-15** — Filip Cano, Thomas Henzinger, Konstantin Kueffner — [Expert Modulated Safety Shields](http://arxiv.org/abs/2612.24183v1)
  <details><summary>📄 Abstract</summary>
  Runtime safety shields enforce formal constraints by blocking potentially unsafe actions. This approach does not differentiate between the remaining admissible actions and may promote unpleasantly hard interventions, motivating the need for softer forms of safety enforcement. We introduce expert modulated safety shields (EMS shields), which reframe shielding as a product of experts. EMS shields are a product-of-experts formulation that separates hard safety from soft behavioural guidance. A safe...
  </details>

- **2026-12-15** — Zihao Zhang, Yi Fang, Siyuan He et al. — [PL-Bench: Can LLM Agents Construct Mechanized Proofs of Type System Metatheory?](http://arxiv.org/abs/2612.24169v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents can assist mathematical research, but their ability to prove theorems about programming language type systems is less well understood. Mathematics competitions and well-known open problems provide common benchmarks for evaluating agents. Type-system research lacks a similarly established collection of proof problems. We introduce PL-Bench, a benchmark of 100 tasks covering 145 theorems drawn from the Rocq artifacts of type-system papers published over the past d...
  </details>

- **2026-12-15** — Amit Sagtani, Saloni Garg — [The Compression Tax: An Audit of How Post-Training Quantization Redistributes Safety and Fairness Failures in Open Language Models](http://arxiv.org/abs/2612.24159v1)
  <details><summary>📄 Abstract</summary>
  Post-training quantization is the default route to deploying open language models cheaply: a model is released in full precision, and downstream users run it at 8-bit or 4-bit precision to fit commodity hardware. Release-time safety and fairness evaluations are almost always reported at full precision, and later evaluations of quantized models report aggregate scores. We audit whether the safety and fairness costs of quantization fall evenly or concentrate in already disadvantaged groups and spe...
  </details>

- **2026-12-15** — Mariia Gladkova, Jens Petersen, Shashanka Venkataramanan et al. — [NavHumans: Safety-Critical Pedestrian Scenarios for Post-Training and Closed-Loop Evaluation](http://arxiv.org/abs/2612.24126v1)
  <details><summary>📄 Abstract</summary>
  End-to-end driving planners are trained and evaluated on real-world logs recorded under safe, everyday driving, which rarely contain safety-critical scenarios such as a pedestrian stepping out from behind a parked vehicle or crossing outside a marked crosswalk. In NAVSIM v1, only 3.5% of training sequences contain a pedestrian crossing event, and a much smaller percentage happen outside of designated locations such as crosswalks---too few to provide a reliable training signal for high-risk conte...
  </details>

- **2026-12-15** — Jian Zhong, Meiping Wang, Zeyu Liu et al. — [TutorForge: Learning to Assist, Not to Tell---A Self-Calibrating Multi-Turn Tutor for the Assistance Dilemma](http://arxiv.org/abs/2612.24061v1)
  <details><summary>📄 Abstract</summary>
  Large language models are increasingly used for tutoring, making one-on-one instruction available at scale. Recent approaches optimize pedagogical behavior or dialogue outcomes, but their objectives do not distinguish learner reasoning from reasoning supplied by the tutor; assisted success can therefore be misread as learning. We introduce TutorForge, a self-calibrating multi-turn tutor that uses the history of assistance to decide when learner progress merits credit and what help to provide nex...
  </details>

- **2026-12-15** — Chunnan Shang, Xue Yang, Wenjie Zhou et al. — [HAVE: A Hierarchical and Fine-Grained Evaluation Framework for Text-to-Audio-Visual Generation](http://arxiv.org/abs/2612.24030v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in text-to-audio-visual (T2AV) synthesis introduce complex cross-modal dependencies, making T2AV evaluation more challenging than video-only evaluation. Existing approaches tend to emphasize either specialized evaluation scenarios with limited generalizability or general-purpose assessment with insufficient capability-level decomposition, where multiple distinct capabilities are subsumed under broad criteria and approximated by coarse-grained proxy metrics. Such criteria conflate...
  </details>

- **2026-12-15** — Aditya K Kamath, Arvind Krishnamurthy, Simon Peter — [PACE: PCIe Arbitration for Co-located GPU Execution](http://arxiv.org/abs/2612.23957v1)
  <details><summary>📄 Abstract</summary>
  High GPU demands and expenses cause operators to frequently co-locate applications to improve GPU utilization. There is currently no effective method to arbitrate the PCIe link, which connects the GPU and CPU, across applications --- a critical point of contention when applications use large CPU memory to store data and stream across PCIe.   We present PACE, PCIe Arbitration for Co-located Execution, which divides PCIe bandwidth across concurrent GPU applications. Arbitrating PCIe is difficult, ...
  </details>

- **2026-12-15** — Yundeng Li, Yuxin Zhao, Zhiqin Zhang et al. — [AnalogTriage: Repair-Routing Orchestration for Analog Circuit Generation with LLM Agents](http://arxiv.org/abs/2612.23942v1)
  <details><summary>📄 Abstract</summary>
  Natural-language analog-circuit generation must choose both a valid topology and continuous device values, yet simulator-based functional checkers often return only sparse verdicts. Domain-specific analog-design agents, including AnalogCoder-Pro, combine simulator feedback with generative and optimization loops. General-purpose frontier coding agents such as Claude Code and Codex provide broad tool use without analog-specific diagnostics. Across both classes, simulator feedback drives iteration ...
  </details>

- **2026-12-15** — Luong Tran, Hosam Elgendy, Utkarsh Mall — [INTERVENE: Benchmarking How Models Understand and Visualize Real-World Urban Interventions](http://arxiv.org/abs/2612.23933v1)
  <details><summary>📄 Abstract</summary>
  Cities are continually growing. To adapt to this growth and changing climate, experts keep redesigning them through urban interventions, such as planting trees to reduce urban heat. Planning these interventions is expensive, and recent advances in multimodal large language models (MLLMs) and generative image models offer the possibility of assisting planners in suggesting and visualizing them. However, it is unclear whether current models can reason about the relationship between high-level plan...
  </details>

- **2026-12-15** — Ruoxuan Xia, Yiyan Xu, Xinting Hu et al. — [Hook First, Play Real: Balancing Personalization and Gameplay Fidelity in Game Video Advertising](http://arxiv.org/abs/2612.23903v1)
  <details><summary>📄 Abstract</summary>
  Game video advertising plays an important role in attracting potential players on short-video platforms. Existing rule-based editing approaches preserve gameplay fidelity but offer limited personalization and diversity, whereas directly generating video ads may introduce hallucinated game visuals and mechanics, potentially misleading users. To balance these objectives, we introduce a hybrid generation paradigm that combines personalized generative hooks with authentic gameplay footage, enabling ...
  </details>

- **2026-12-15** — Tie Mei, Marc Serra-Garcia — [Physical learning in robotic mechanisms via isostatic equilibrium propagation](http://arxiv.org/abs/2612.23891v1)
  <details><summary>📄 Abstract</summary>
  Robotic mechanisms transform simple linear or rotary motions into complex trajectories. These trajectories are determined by geometric parameters, such as link lengths, which are typically optimized through simulation or trial and error and fixed upon fabrication. Here, we show how a mechanism can learn a desired trajectory after fabrication through a local learning rule that can be physically implemented using latched springs. Experiments on linkage-hinge networks, together with small-deformati...
  </details>

- **2026-12-15** — Zhiyuan Gu, Xinxin Hu, Zehan Chen et al. — [Tacit: Learning to Learn from a Poor Gradient for Forward-Only Document Internalization](http://arxiv.org/abs/2612.23880v1)
  <details><summary>📄 Abstract</summary>
  Document internalization compiles a document into the weights of a language model, so that the model can answer later questions about the document without retaining the source text or its key-value cache. Existing approaches, however, face a trade-off between iterative feedback and deployment cost, since test-time backpropagation requires activation memory that grows with document length, while one-shot hypernetworks lack iterative error feedback, rely on very large training corpora, and often g...
  </details>

- **2026-12-15** — Jia Yu, Qiong Ma, Liheng Liu et al. — [A multi-sequence MRI foundation model for rectal cancer assessment](http://arxiv.org/abs/2612.23765v1)
  <details><summary>📄 Abstract</summary>
  Rectal magnetic resonance imaging (MRI) guides rectal cancer management, yet qualitative interpretation suffers from inter-observer variability, while existing models remain task-specific or lack staging specificity. Here we present RectalFM, a disease-focused vision--language foundation model pretrained on 21,626 routine rectal MRI examinations and reports using hierarchical multi-sequence aggregation, multimodal supervision and random sequence dropout. Across 1,646 patients spanning internal, ...
  </details>

- **2026-12-15** — Jielin Qiu, Zhepeng Cen, Wenting Zhao et al. — [CRMVoiceBench: Evaluating Dynamic Voice Agents for Stateful CRM Workflows](http://arxiv.org/abs/2612.23753v1)
  <details><summary>📄 Abstract</summary>
  Reliable customer relationship management (CRM) voice agents must translate spoken requests into correct, authorized actions and accurately report their outcomes. We introduce CRMVoiceBench, an executable benchmark of 160 scenarios spanning sales, service, and workflows that continue across calls. A grounded dynamic caller synthesizes each utterance on demand and adapts to the agent's returned dialogue, while agents operate a persistent CRM through a shared public tool contract. Evaluation combi...
  </details>

- **2026-12-15** — Rutherford A. Patamia, Tianyuan Liu, Ye Zhu et al. — [RealTimeTurn: An Inspectable Real-Time System for Multiparty Turn-Taking via Causal Floor Awareness and Action Selection](http://arxiv.org/abs/2612.23750v1)
  <details><summary>📄 Abstract</summary>
  In multiparty conversations, a voice agent must determine whether to remain silent, acknowledge a speaker, or take the floor based on the audio context. Previous research has primarily focused on turn-taking predictions in two-party dialogues; however, accurate speech forecasts alone do not dictate appropriate agent actions. We introduce RealTimeTurn, an inspectable real-time system for causal multiparty floor awareness and action selection. Every 100 ms, a future-activity predictor estimates pa...
  </details>

- **2026-12-15** — Zheren Zhu, Kento Tokuyama, Alisha Saboowala et al. — [Biomedical AI Agent Efficiency: Benchmarking and Improvement with TraceCoach](http://arxiv.org/abs/2612.23640v1)
  <details><summary>📄 Abstract</summary>
  Biomedical AI agents solve research tasks through iterative reasoning, retrieval, tool use, and code execution, yet evaluation typically emphasizes final-answer accuracy rather than end-to-end resource use. We instrument the open-source Biomni framework and serialize visible trajectories as normalized, step-aligned traces of outcomes, tokens, rounds, model-call and execution time, and tool activity. We benchmark four reasoning-model conditions on Biomni Eval1-100 and CompBioBench-100. Eval1 accu...
  </details>

- **2026-12-15** — Lejun Zhou, Yi Ju, Scott Moura — [NLS: Native Local Search for Asymmetric Routing via Learned Guidance](http://arxiv.org/abs/2612.23542v1)
  <details><summary>📄 Abstract</summary>
  Many real-world routing settings are inherently asymmetric because travel cost depends on direction. However, high-quality local search solvers, most notably the Lin-Kernighan-Helsgaun (LKH) family, typically handle asymmetry through the Jonker-Volgenant transformation, which expands an $n$-node asymmetric instance into a $2n$-node symmetric one. The absence of a native asymmetric search framework has consequently limited most learning-guided local search research to symmetric Euclidean routing ...
  </details>

- **2026-12-15** — Yuze Cai, Zehao Wen, Justin Ely et al. — [PokeBot: Physics-Ready Digital Twins from a Phone and a Poke](http://arxiv.org/abs/2612.25144v1)
  <details><summary>📄 Abstract</summary>
  Visual reconstruction tools for real2sim recover object shapes, but appearance alone does not uniquely determine interaction physics properties like friction or mass distribution. We introduce PokeBot, a cheap and accessible framework which turns human-driven pokes with force reading and single-phone captures into simulator assets rich in interaction physics that are useful for real2sim2real manipulation. PokeBot provides the missing interaction measurements: a person pushing objects with a US$2...
  </details>

- **2026-12-15** — Xinjiang Wang, Xia Chen, Zhihao Sun et al. — [HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling](http://arxiv.org/abs/2612.24933v1)
  <details><summary>📄 Abstract</summary>
  Building generalist robots requires learning from diverse world experience beyond robot demonstrations. We introduce HWM-0 (Horizon World Model), a unified world model that integrates embodied understanding, world prediction, and action prediction. By jointly modeling task semantics, visual dynamics, and shared task-space actions, HWM-0 learns from over 100,000 hours of human, robot, and simulated experience. A single checkpoint achieves competitive performance across five robot benchmarks witho...
  </details>

- **2026-12-15** — Junyan Wang, Zheyuan Liu, Bo Miao et al. — [Mind the Cache: Agentic KV Memory Control for World Action Models](http://arxiv.org/abs/2612.24836v1)
  <details><summary>📄 Abstract</summary>
  World action models (WAMs) jointly predict future video and actions. Most WAMs act from the current observation or a short history. In memory-dependent manipulation, the information that a later step depends on disappears from view before it is needed. Memory-augmented WAMs keep a memory of past frames inside the WAM and learn from demonstrations to update and reason over this memory. Agentic approaches instead assign this reasoning to an agent, which instructs a policy through language, points ...
  </details>

- **2026-12-15** — Pablo Barham Alzás — [NUTMEG: A Neural Neutrino Event Generator with Uncertainty Quantification and Theory Constraints](http://arxiv.org/abs/2612.24810v1)
  <details><summary>📄 Abstract</summary>
  Next-generation neutrino experiments such as DUNE and Hyper-Kamiokande will be systematics-limited, with nuclear-modeling uncertainties dominating the error budget. Conventional Monte Carlo event generators share nuclear approximations, are non-differentiable and expensive to tune, lack unified physics uncertainties, and cannot systematically incorporate electron- or hadron-nucleus data. We introduce NUTMEG, a differentiable neural event-generator framework, and evaluate its 21.5M-parameter foun...
  </details>

- **2026-12-15** — Yuming Zhuang, Chuyu Fang, Yiqi Tong et al. — [T$^2$-Cache: Selective Procedural Memory Intervention for Search Agents](http://arxiv.org/abs/2612.24730v1)
  <details><summary>📄 Abstract</summary>
  Retrieving a relevant procedural memory does not guarantee that adding it will help a search agent. On the wrong question, a strategy that worked elsewhere can mislead the agent and hurt accuracy. We present T$^2$-Cache (Twin-Trajectory Cache), a selective memory framework that estimates both expected gain and downside risk before inserting a memory. For each query, it scores the top-five retrieved procedures and either inserts at most one safe procedure or skips memory altogether (abstains). Of...
  </details>

- **2026-12-15** — Qianpu Sun, Jiajun Li, Ying Li et al. — [Think, SteerACT, and Verify: Orchestrating Intent-Driven Robot Systems in Real Time](http://arxiv.org/abs/2612.24688v1)
  <details><summary>📄 Abstract</summary>
  End-to-end robot foundation models, such as vision-language-action (VLA) and world action models (WAMs), face two bottlenecks in long-horizon manipulation. First, fine-tuning pretrained backbones on robot data causes catastrophic forgetting. Second, jointly training vision, language, and action in one model creates prohibitive data demands. Meanwhile, existing hierarchical or modular pipelines remain cumbersome, relying on heavy VLA/WAM controllers or complex external toolchains with high latenc...
  </details>

- **2026-12-15** — Guodong Du, Wanyu Lin — [WeaveVLA: Should Long-Horizon Robot Policies Keep Their Weights Fixed?](http://arxiv.org/abs/2612.24678v1)
  <details><summary>📄 Abstract</summary>
  In long-horizon household manipulation, geometry and contact conditions change even when the skill instruction stays the same. We ask whether adapting weights to the current context improves control over shared static adapters. WeaveVLA fuses the skill instruction, camera images, and robot state before the vision-language Transformer. Two hypernetworks use this shared context to generate the LoRA parameters for the vision-language and action modules of a frozen backbone. We train the hypernetwor...
  </details>

- **2026-12-15** — Zhiwei Yang, Qingda Hu, Wanruo Zhang et al. — [PHASE: History-Aware Perception for Memory-Dependent Robot Manipulation](http://arxiv.org/abs/2612.24579v1)
  <details><summary>📄 Abstract</summary>
  In memory-dependent manipulation, the same view can arise at different stages of a task and call for different actions, which vision-language-action (VLA) policies acting on the present observation cannot tell apart. Inspired by one-shot perceptual learning in humans, where a single glimpse of a clear image reshapes how visual cortex represents an ambiguous one, we present PHASE (Perception with History-Aware State Encoding), which treats memory as a context of perception rather than as extra co...
  </details>

- **2026-12-15** — Albert Wilcox, Carl Brander, Isar Meijer et al. — [Knowing Where to Go: Generalizing Mobile Manipulation to Unseen Environments from a Single Video](http://arxiv.org/abs/2612.24470v1)
  <details><summary>📄 Abstract</summary>
  A key limitation of current vision-language-action models (VLAs) for mobile manipulation is that even policies that reliably perform a task in familiar environments often fail to generalize to unseen multi-room layouts. We find that providing these policies with oracle spatial guidance largely prevents this degradation. Motivated by this observation, we propose a hierarchical approach in which a high-level policy infers spatial guidance from a single video tour of an unfamiliar environment, enab...
  </details>

- **2026-12-15** — Weicheng Zheng, Qiao Sun, Bin Zhang et al. — [Agent-Guided Ensemble Planning: nuReasoning Challenge 2026 1st Place Solution](http://arxiv.org/abs/2612.24279v1)
  <details><summary>📄 Abstract</summary>
  Autonomous driving is multimodal, and modern end-to-end planners, including vision-language-action (VLA) models that write plans as text, output trajectory distributions; yet a vehicle executes one plan, so the core problem is extracting the best one. Pointwise averaging is the natural start: the mean minimizes expected squared error, and averaging across diverse models cancels errors that extra samples from one model cannot. When samples split into distinct maneuvers, such as turning left or ri...
  </details>

- **2026-12-15** — Mu Huang, Yubin Hu, Liangjun Xing et al. — [ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree](http://arxiv.org/abs/2612.24235v1)
  <details><summary>📄 Abstract</summary>
  Recent agentic manipulation systems pair pretrained robot policies with vision-language models (VLMs) for high-level planning and failure recovery. However, even with accurate planning, execution remains bottlenecked by imprecise action proposals causing irreversible failures beyond post-hoc intervention. In this work, we propose ARISE (Action Rehearsal with Iterative Stage-wise Evolution), in which a VLM inspects each proposed tool-center-point (TCP) trajectory before execution. Using images an...
  </details>

- **2026-12-15** — Hanjing Shi — [Names Without Mandates: Who Answers When Machines Act in Someone's Name, from AI Agents to Robots and Autonomous Vehicles](http://arxiv.org/abs/2612.23936v1)
  <details><summary>📄 Abstract</summary>
  Machines now act in people's names: software agents send messages and make purchases, household robots handle objects, driverless cars carry passengers. Each act raises three questions: who authorized it, who answers for it, and who can contest it. Industry and government are answering with identity infrastructure that gives each machine a verifiable name. We separate four elements: the name of a machine and its holder; the mandate, a record of what a principal authorized for one specific act; t...
  </details>

- **2026-12-15** — Woo-Jin Wang, Eun-Sol Park, Seong-Jun Kim et al. — [SIFT-VLA: Attention-Map-Free Relevance-Diversity Pruning for FlashAttention-Compatible Vision-Language-Action Inference](http://arxiv.org/abs/2612.23894v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models incur substantial inference cost from repeatedly processing dense visual-token sequences during closed-loop control. Visual-token pruning reduces this burden by removing redundant tokens before subsequent processing, yet many task-aware methods rely on explicit attention maps to determine which tokens should be retained. Accessing these maps can require their materialization during inference, limiting compatibility with implementations such as FlashAttention. ...
  </details>

- **2026-12-15** — Yongxin Zhang, Xiaodong Ma, Shuai Song et al. — [Lumo-2-PT: Post-Training Lumo-2 for Fine-Grained Language Control](http://arxiv.org/abs/2612.23741v1)
  <details><summary>📄 Abstract</summary>
  We present Lumo-2-PT (PT stands for post-training), a vision-language-action (VLA) policy that follows fine-grained manipulation instructions one movement at a time. A human can specify the gripper, object and destination for the next movement in fine-grained natural language, e.g., "Use the left gripper to place the held black can on the right side of the middle layer of the black storage rack." Moreover, a large language model (LLM) planner can use the same interface to direct the robot over a...
  </details>

- **2026-12-15** — Li Lv, Shijie Wang, Bofeng Wu et al. — [GAMES: Hierarchical Graph-Guided Agentic Modeling for Editable Scenes from Multi-View RGB Images](http://arxiv.org/abs/2612.23639v1)
  <details><summary>📄 Abstract</summary>
  Reconstructing interactive, editable scenes from multi-view RGB images requires accurate object geometry, appearance, and spatial relationships, together with individually manipulable objects. Existing methods often struggle to faithfully recover object shapes and layouts. We present GAMES, an agentic framework that turns spatial dependencies into an explicit reconstruction schedule. Specifically, GAMES combines predicted geometry with multi-view instance evidence to construct a hierarchical sce...
  </details>

- **2026-12-15** — Luisa Porzio, Ali Aghazadeh Ardebili, Francesco Gariboldi et al. — [Digital personas, human biases: Measuring math-related gender biases and anxiety in LLMs](http://arxiv.org/abs/2612.25052v1)
  <details><summary>📄 Abstract</summary>
  Purpose - Large language models (LLMs) can tackle math problems, yet evaluating model accuracy alone overlooks any potential stereotypes conveyed through LLMs' textual responses. Here, we investigate the cross-modal stability of some math-related gender biases in synthetic personas generated by 14 LLMs within the Math Education Digital Shadows framework. Design, methodology, approach - Across male- and female-coded personas, we compare: (i) psychometric responses (AMAS and MSEAQ); (ii) free asso...
  </details>

- **2026-12-15** — Andrew Ryan — [Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory](http://arxiv.org/abs/2612.25039v1)
  <details><summary>📄 Abstract</summary>
  A memory plugin inside another agent's harness does not own the transcript: the host replays, retries, merges and restarts it. How can such a plugin show that it loses no message and stores no silent copy? Our answer: against a definition of one message occurrence and an audit of its store against the host's transcript. We give both for LCM-X, our Lossless Context Management (LCM) plugin for Hermes Agent, through v0.30.4. We state the retention half of losslessness as an occurrence contract: eac...
  </details>

- **2026-12-15** — Chen Jin, Kexin Xu, Hossein A. Rahmani et al. — [Memory-Enabled AI Agents Achieve Continual Improvement in Biomedical Science](http://arxiv.org/abs/2612.24873v1)
  <details><summary>📄 Abstract</summary>
  Scientific research is a cumulative endeavour, each investigation generating methodological knowledge that should inform the next. However, current AI scientific agents largely start each investigation from scratch and have limited ability to reliably accumulate capability from their own experience. This challenge is particularly prominent in biomedical science, where feedback is often missing, noisy or delayed, and where apparently plausible analytical decisions may only be shown to be incorrec...
  </details>

- **2026-12-15** — Fanfan Liu, Youyang Yin, Mingxin Huang et al. — [Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything](http://arxiv.org/abs/2612.24780v1)
  <details><summary>📄 Abstract</summary>
  We introduce Unlimited SVG, a 3B Mixture-of-Experts (MoE) model with 0.5B active parameters that projects complex visual worlds into structured SVG representations. To achieve this, our approach delivers two core capabilities: fine-grained visual perception and explicit visual logic. Through fine-grained visual perception, Unlimited SVG accurately localizes visual elements even in crowded scenes, capturing shapes, colors, text, and fine lines across the canvas. Building on this perception, expli...
  </details>

- **2026-12-15** — Sebastian Johann Wetzel, Andreas Athenodorou, Adam Lantos — [LLMs can discover symbolic features by looking at the weights of trained neural networks](http://arxiv.org/abs/2612.24624v1)
  <details><summary>📄 Abstract</summary>
  Artificial neural networks can learn meaningful scientific concepts when trained on scientific data. However, these concepts are encoded in millions of weights that are unreadable through the eyes of humans. In this work, we investigate whether large language models (LLMs) can retrieve such concepts from the weights of trained networks in the form of human-understandable symbolic features. We use GPT~6.1 sol ultra to examine the weights of eight supervised classifiers and twelve unsupervised sca...
  </details>

- **2026-12-15** — Qiankun Zhong, Hiromu Yakura, Prateek Gupta et al. — [Guiding Social Norm Formation among LLM Agents through Agent-Based Modeling](http://arxiv.org/abs/2612.24593v1)
  <details><summary>📄 Abstract</summary>
  As artificial intelligence agents become embedded in social and organisational infrastructure, understanding how their collective behaviour emerges and whether cooperation can be sustained amid complex interactions becomes increasingly important. Human societies develop cooperative norms and behaviours through social learning, sanctioning, and communication. Building on that, we develop a theory-driven pipeline that combines an agent-based model (ABM) grounded in cultural evolutionary theory and...
  </details>

- **2026-12-15** — Yating Pan, Qi Su, Jun Wang — [HistCaliper: A Scholar-Calibrated LLM Framework for Quantitative Historical Analysis via Idea Graph Induction](http://arxiv.org/abs/2612.24578v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) now support quantitative history through information extraction and data analysis, especially in intellectual history. Yet three limitations hinder their adoption in historical research: existing work (i) operationalizes ideas as lexical forms rather than the broader, more abstract constructs historians study; (ii) stays confined to information extraction or diachronic case studies, leaving long-horizon historical patterns out of reach; and (iii) rarely traces findin...
  </details>

- **2026-12-15** — Zhongping Ji — [IwaPE: Symplectic Positional Encoding via the Iwasawa Decomposition](http://arxiv.org/abs/2612.24572v1)
  <details><summary>📄 Abstract</summary>
  Rotary positional embeddings (RoPE) encode relative positions through rotations, while additive methods such as ALiBi and FoX explicitly control how attention decays with distance. Can we unify both mechanisms through a single transformation on the original head space, without extra dimensions or explicit bias matrices? We introduce \textbf{\IwaPE{}}, a positional encoding method based on the Iwasawa decomposition of the symplectic group $\Sp(2,\R)$. \IwaPE{} uses rotations to encode relative po...
  </details>

- **2026-12-15** — Carlota de la Vega-Soriano, Irene Gosálvez-White, Roberto Magán-Carrión et al. — [From Natural-Language Questions to Auditable Packet Evidence with an Agentic LLM](http://arxiv.org/abs/2612.24427v1)
  <details><summary>📄 Abstract</summary>
  Interpreting packet captures involves manually selecting protocol views, inspecting fields, and correlating packets, a process that becomes increasingly impractical as alert volumes grow. We present an on-premises agentic pipeline that translates natural-language analysis intents into actionable insights, grounded in auditable packet-level evidence. An analyst submits a query through a chat interface, where an agent orchestrator directs a locally hosted LLM to invoke Model Context Protocol (MCP)...
  </details>

- **2026-12-15** — Oskar Graulund Lentz Rasmussen, Irfansha Shaik, Erik Kjellgren — [Efficient quantum circuits for spin-adapted fermionic double excitation operators](http://arxiv.org/abs/2612.24372v1)
  <details><summary>📄 Abstract</summary>
  We present efficient and exact quantum circuits for spin-adapted fermionic double excitation operators. The circuits are based on a sector decomposition of the spin-adapted operators unlike previous approaches and use no ancilla qubits. We explain the principles of the sector decomposition and the construction of the new circuits. We also describe how agentic tools were used to accelerate the circuit discovery and optimization process. The new circuits use up to 80% fewer two-qubit gates compare...
  </details>

- **2026-12-15** — Giuseppe Ettorre, Cosimo Galeone, Anna Ettorre et al. — [The Fidelity-Resolution Principle: When Fine-Grained Credit Helps or Hurts Reinforcement Learning](http://arxiv.org/abs/2612.24328v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning for reasoning models and agents increasingly assigns credit at fine temporal resolutions, assuming denser feedback accelerates learning. We show that this advantage depends on the fidelity of the value estimator at the resolution of credit assignment, and that no universal accuracy threshold determines when finer credit helps: errors with identical correlations to true transition values can have different structures, and the structure decides whether it helps.   In control...
  </details>

- **2026-12-15** — Enhao Huang, Nanjun Zhou, Yiming Li et al. — [More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows](http://arxiv.org/abs/2612.24280v1)
  <details><summary>📄 Abstract</summary>
  When the facts that favor the right answer are spread across agents while the facts they all share point elsewhere, LLM multi-agent systems follow the shared facts, and adding agents makes them worse. Social psychology knows this failure of human groups as the hidden-profile trap. Viewing the decision as truth discovery over the agents' messages, we trace the failure to echo, a dependence among sources that the system creates itself: agents spend their messages on what recipients already hold, a...
  </details>

- **2026-12-15** — Azza Jenane, Nassim Walha, Florian Buettner — [AUB-Wiki: Benchmarking Uncertainty Decomposition in Language Models under Controlled Ambiguity](http://arxiv.org/abs/2612.24203v1)
  <details><summary>📄 Abstract</summary>
  Uncertainty in Language Model (LM) answers is commonly decomposed into aleatoric uncertainty, arising from ambiguity in the question, and epistemic uncertainty, arising from missing model knowledge. Evaluating such decompositions requires a benchmark on which the two sources can be measured separately. Existing ambiguous-question datasets do not allow this: at best, they provide ground truth for ambiguity, and they lack an independent measure of knowledge difficulty for each clarification, so a ...
  </details>

- **2026-12-15** — Maoqiang Dong, Haiyan Zhu, Hongyu Yu et al. — [Symmetry-Breaking Polar Phonons for Low-Electric-Field Control of Magnetic Domains in Monolayer NiI$_2$](http://arxiv.org/abs/2612.24185v1)
  <details><summary>📄 Abstract</summary>
  Picosecond control of magnetic domains with low electric fields is a central goal of spintronics, but an electric field, being even under time reversal, cannot couple linearly to a time-reversal-odd magnetic order parameter. In multiferroics, it acts through spin-induced polarization, and proposed switching protocols require fields of order $10$~MV/cm. Here we propose using a symmetry-breaking polar phonon, an infrared-active mode whose anisotropic squared displacement transforms like the domain...
  </details>

- **2026-12-15** — Yitian Yang, Jijie Zou, Zhanghao Zhouyin et al. — [Self-Iterating Scientific Agent for Electronic-Structure and Quantum-Transport Research: Chirality-Wide Case Study on Carbon Nanotubes](http://arxiv.org/abs/2612.24180v1)
  <details><summary>📄 Abstract</summary>
  Multi-stage electronic-structure and quantum-transport simulations require continuous coordination across calculation, physical diagnosis, parameter refinement, and theoretical interpretation, yet existing workflows still rely on brittle scripting and expert intervention to prevent silent failures across heterogeneous codes. Here, we present DeePTB-Pilot, a host-decoupled, self-iterating scientific agent that separates intent-driven workflow synthesis, composable atomic tools, a persistent local...
  </details>

- **2026-12-15** — Corentin Dumery, Peiyu Liu, Aoxiang Fan et al. — [CountField: Counting Occluded Objects via 3D Density Field](http://arxiv.org/abs/2612.24165v1)
  <details><summary>📄 Abstract</summary>
  Most visual counting methods assume that every object is at least partially visible. This is not true for objects stored in bulk, which are packed into containers or piled into stacks so that most of them are hidden. We introduce a feed-forward method that can count such objects from even a single image, without knowing a priori the volume of an individual object. We reformulate counting as the estimation of a 3D density field, expressed in objects per unit volume, whose integral is the total co...
  </details>

- **2026-12-15** — Heming Dong, Yibing Fu, Yihao Niu et al. — [OmniMRExam: A Comprehensive Multimodal Benchmark and a Vision-Language Model for Multi-Sequence MRI Understanding](http://arxiv.org/abs/2612.24124v1)
  <details><summary>📄 Abstract</summary>
  Magnetic resonance imaging (MRI) relies on multiple sequences that provide complementary information, making their joint interpretation essential for clinical diagnosis. Despite recent advances in medical multimodal large language models (MLLMs), existing approaches and benchmarks predominantly focus on individual 3D volumes or specific anatomical regions, leaving their ability to integrate information across MRI sequences insufficiently evaluated. To address this gap, we introduce OmniMRExam, a...
  </details>

- **2026-12-15** — Julian Serdyuk, Roman Ischenko — [A Shared Vocabulary for Latent Thoughts: Training-Free Cross-Model Transfer of Intermediate Representations via Jacobian-Lens Directions](http://arxiv.org/abs/2612.24054v1)
  <details><summary>📄 Abstract</summary>
  Can one language model supply an intermediate entity that another model uses to answer a different question?   We express a source activation in a fixed dictionary of country names using Jacobian-lens (J-lens) directions. We replace the corresponding coefficients at the last prompt position in a second model, without fitting a cross-model map. On synthetic two-hop questions that both models initially answer correctly, the recipient switches to the source country's attribute in 23-48% of cases ac...
  </details>

- **2026-12-15** — Gennaro Auricchio, Barbara Tarantino, Paolo Giudici et al. — [A mathematical framework to evaluate Artificial Intelligence in science](http://arxiv.org/abs/2612.23914v1)
  <details><summary>📄 Abstract</summary>
  Predictive accuracy is a standard criterion for evaluating artificial intelligence models in scientific applications. However, accurate predictions on observed data do not necessarily imply consistency with the scientific properties of the underlying phenomenon. We develop a mathematical framework for assessing the response of predictive probability laws to scientifically informed input transformations. The framework combines discrepancies between probability measures with prior information on t...
  </details>

- **2026-12-15** — Ruibo Song, Ce Li, Ethan X. Fang et al. — [FormalEcon: A Multi-Agent System for Formal Verification and Problem Solving in Economic Theory](http://arxiv.org/abs/2612.23709v1)
  <details><summary>📄 Abstract</summary>
  We propose $\mathtt{FormalEcon}$, a multi-agent AI system built around the Lean proof assistant for verifying published economic theory and solving open-ended theoretical problems without answer keys. Unlike Lean provers designed for fixed-statement mathematics with canonical definitions, economic theory relies on prose conventions that shape the underlying model, adapts definitions across papers, and routinely poses open-ended questions. Guided by a strict separation of roles, $\mathtt{FormalEc...
  </details>

- **2026-12-15** — Yu Li, Yong Liu, Ting Zhu et al. — [Dual Teacher On-Policy Correction for Multi-Image Fine-Tuning](http://arxiv.org/abs/2612.23617v1)
  <details><summary>📄 Abstract</summary>
  Visual storytelling and product presentation rely on coherent image sets that preserve subject identity across diverse scenes and viewpoints. However, independent sampling from single-image generators often leads to identity drift and poor cross-output consistency. To address this issue, we propose an SFT-OPD framework that adapts pretrained image generators to produce multiple outputs through joint denoising. We first learn cross-image dependencies through supervised fine-tuning (SFT) on high-q...
  </details>

- **2026-12-15** — Fangze Xu, Yukai Song, Siqi Qi — [DocsQA: A Benchmark for Documentation Retrieval and Answer Coverage in Developer Support](http://arxiv.org/abs/2612.23599v1)
  <details><summary>📄 Abstract</summary>
  Developer-support agents must find product documentation and explain the conditions and steps needed to resolve a question. Retrieving a relevant page alone tells us little about which steps the answer covers or how many tokens the agent used. We introduce DocsQA, a benchmark linking 467 real questions from GitHub Discussions to 4,860 documentation pages across four software products, 601 normalized question-page labels, and 1,926 model-generated answer requirements. We evaluate five static retr...
  </details>

- **2026-12-15** — Runze Li, Hanchen Wang, Ying Zhang et al. — [CoRE: An Agentic Framework for Relational Schema Evolution](http://arxiv.org/abs/2612.23517v1)
  <details><summary>📄 Abstract</summary>
  When a new table arrives at a relational database (RDB), the system must determine whether to insert its rows into an existing relation, extend that relation with new attributes, or create a new relation. Schema correspondences can suggest related columns, but do not determine the role of the incoming rows or the structural changes needed to accommodate them. We formulate this task as incoming-table-driven RDB evolution and present CoRE, a hybrid agentic framework combining semantic profiling an...
  </details>

- **2026-12-14** — Qishuo Yin, Yikai Wu, Nicholas Roberts et al. — [Aligning Human and Machine Skills for Continual Learning](http://arxiv.org/abs/2612.23431v1)
  <details><summary>📄 Abstract</summary>
  Humans describe learning in terms of named skills that can be used in combination, while language models learn through high-dimensional parameter updates. Can a solution's loss gradient reveal which skills it uses and help preserve them during later training? We introduce Gradient Skill Decomposition (GSD), a framework for aligning human-defined skills with directions in model parameter space. At a fixed checkpoint, GSD compresses per-example gradients layer by layer, aligns the resulting factor...
  </details>

- **2026-12-14** — Mouhammed Soliman, Moritz Langenberg, Benjamin Hamm et al. — [Fewer Flags, More Silent Failures: Verifier-Guided Repair Shifts Risk onto the Human Reviewer of SLM-Written Clinical Workflows](http://arxiv.org/abs/2612.23323v1)
  <details><summary>📄 Abstract</summary>
  Hospitals that cannot send data to cloud models can instead use small language models (SLMs) that run on premises to draft analysis workflows from a clinician's plain-language request. Such a system is safe only as a human-machine team: an automatic verifier accepts some drafts and routes the rest to an engineer. Two error types matter to that engineer: rejected drafts cost review time; accepted but wrong drafts (silent failures) are never reviewed at all. We study this split, deliberately restr...
  </details>

- **2026-12-14** — Vladimir Poludnyakov, Alexey Zaytsev — [Ask Twice: Turning a Frozen Quantile Forecaster into a Path Generator](http://arxiv.org/abs/2612.23306v1)
  <details><summary>📄 Abstract</summary>
  Time-series foundation models forecast each future step separately, as a set of quantiles, but many decisions depend on the whole path: whether a peak crosses a limit or when it comes. Training-free methods couple the steps with a dependence estimated from the history, which ignores what the model expects for the coming horizon. We propose AskTwice, a training-free adapter that queries the frozen model twice, on the series and on its first differences. If two neighboring steps are each uncertain...
  </details>

- **2026-12-14** — Penglin Li, Weihang Li, Wanli Ma et al. — [RoboWorld4D: A Coherent 4D World Model Toward Real-Time Scene Forecasting for Robotic Manipulation](http://arxiv.org/abs/2612.23210v1)
  <details><summary>📄 Abstract</summary>
  Predictive world models for robotic manipulation face a trade-off between computational cost and physical fidelity. While generative video and latent models require heavy computation and lack metric 3D precision, point-based approaches either compute dense flow across static backgrounds or track isolated query points without capturing the coherent motion of interacting scenes. We introduce RoboWorld4D, a 4D world model that predicts metric 3D scene motion at arbitrary query locations in a single...
  </details>

- **2026-12-14** — Zhuoyan Ge, Sinuo Xu, Dexuan He et al. — [Beyond Spatial Smoothing: Aligning Transcriptomic Heterogeneity for Gene Expression Prediction from Histopathology](http://arxiv.org/abs/2612.23156v1)
  <details><summary>📄 Abstract</summary>
  Predicting spatial gene expression from histopathology offers an accessible alternative to spatial transcriptomics, yet preserving transcriptomic heterogeneity remains challenging. Recent methods combine pathology foundation model (PFM) features with contextual modeling to improve expression prediction. However, pretrained features may underrepresent transcriptomic differences between spots, while aggregation of overlapping neighborhood context can further weaken these differences. We introduce ...
  </details>

- **2026-12-14** — Shuai Liu, Jiawei Gu, Li Siyao et al. — [What Should a Planner Tell an Action Model? An Empirical Study of Context Conditioning in Vision-Language-Action Models](http://arxiv.org/abs/2612.23105v1)
  <details><summary>📄 Abstract</summary>
  In agentic robotic systems, a vision-language model (VLM) planner can call a vision-language-action (VLA) model as a tool to execute instructions. This division of labor raises a natural question: what should the VLM tell the VLA? Existing work shows that added text can help, but bundles text cues, phrasings, and training recipes together without isolating what actually matters. To uncover the properties of context conditioning in VLAs, we decompose context into four levels (perception, knowledg...
  </details>

- **2026-12-14** — Himanshu Gaurav Singh, Fazal Mittu, Pieter Abbeel et al. — [Semi-Privileged Critics for Real-World RL](http://arxiv.org/abs/2612.23433v1)
  <details><summary>📄 Abstract</summary>
  We introduce RL with Semi-Privileged Critics (SPC), which uses a frontier Vision-Language Model not only to assign intermediate rewards, but also to supply asymmetric state conditioning for critic learning in real-world off-policy reinforcement learning. SPC proposes to use frontier VLMs to extract two signals for the critic: (i) binary intermediate rewards upon verified subtask completions, and (ii) text-based high-level state attributes relevant to task-progress that are appended exclusively t...
  </details>

- **2026-12-14** — Weijie Shen, Yitian Liu, Zhixuan Liang et al. — [Human, Meta-Human, Humanoid: One Small Step Toward Scaling Whole-Body Dexterous Humanoid Data from Third-Person Videos](http://arxiv.org/abs/2612.23185v1)
  <details><summary>📄 Abstract</summary>
  Everyday activities offer a rich source of whole-body manipulation demonstrations for humanoid robots. A single third-person camera can capture how people coordinate their hands, shift their weight, and navigate obstacles as they manipulate objects. What would it take to turn these everyday observations into physically executable humanoid demonstrations? We present Human, Meta-Human, Humanoid, a three-stage framework for monocular video. First, Agent-Guided 4D Reconstruction (A4R) fits human and...
  </details>

- **2026-12-14** — Samrudh Vandakudari, Pranav Aggarwal — [Would It Say That About Any System? Swap Tests Expose Generic Credit in LLM Threat-Model Evaluation](http://arxiv.org/abs/2612.23106v1)
  <details><summary>📄 Abstract</summary>
  LLM threat-modelling tools are usually scored by coverage: the fraction of an expert's threat list that the model reproduces, as decided by an LLM judge. Coverage cannot tell a threat model written for this system from one that would fit any system. We add three cheap controls to an existing benchmark, ACSE-Eval: a swap test, which scores each output against a different system's expert list; a fixed checklist of 20 generic STRIDE cloud threats, scored like a model; and two model-free component t...
  </details>

- **2026-12-14** — Xiaodi Li, Sai Vuruma, Sunyang Fu et al. — [Agentic AI for Real-World Evidence-Driven Eligibility Optimization in Clinical Trials](http://arxiv.org/abs/2612.23428v1)
  <details><summary>📄 Abstract</summary>
  Objective: To develop and evaluate an agentic AI framework for optimizing clinical trial eligibility by integrating protocol information, real-world feasibility, and treatment-outcome heterogeneity, using Alzheimer's disease trial NCT00428389 and Mayo Clinic data. Methods: We adapted the trial to longitudinal medication trajectories, defining donepezil-only, donepezil-to-rivastigmine switching, and rivastigmine-only cohorts. Criteria were classified as strict inclusion, strict exclusion, confoun...
  </details>

- **2026-12-14** — Jihyeon Je, William Wells Speiser, Hsueh-Ti Derek Liu et al. — [What Does an LLM Know about a Corgi? Discovering Interpretable Visual Properties through Self-Guided Counterexample Reasoning](http://arxiv.org/abs/2612.23368v1)
  <details><summary>📄 Abstract</summary>
  The classical view defines a concept by a set of properties that together determine class membership. For instance, to distinguish a corgi from other types of dogs, a person might check that "its legs are short" or "its body is elongated". We investigate whether LLMs can discover class-defining property sets from a text description. A property set can fail to define a class by either being too permissive or too restrictive. Thus, our approach iteratively asks an LLM to propose counterexamples th...
  </details>

- **2026-12-14** — Xiang-Gan Liu, Hans Peter Nilles, Saul Ramos-Sanchez et al. — [Matter and Flavor from Asymmetric Narain Orbifolds](http://arxiv.org/abs/2612.23118v1)
  <details><summary>📄 Abstract</summary>
  We discuss the potential modular and traditional flavor symmetries of Narain orbifolds in heterotic string theory. Apart from the well studied symmetric orbifolds, they also include asymmetric orbifolds where the twist acts differently on left- and right-movers. In contrast to the symmetric case, the flavor properties do no longer have a simple geometric interpretation. We provide a general analysis of the multiplicity of twisted states and the flavor symmetry that acts on them. The centralizer ...
  </details>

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


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 768 |
| prompt-injection | 758 |
| memory-poisoning | 62 |
| tool-use-attack | 191 |
| backdoor | 603 |
| adversarial-attack | 708 |
| privacy-leakage | 4839 |
| steganography | 102 |
| misuse | 1452 |
| red-teaming | 164 |
| vulnerability | 4491 |
| defense | 4510 |
| alignment | 4201 |
| robustness | 4598 |
| watermark | 923 |
| unlearning | 147 |
| agent-safety | 70 |
| benchmark | 81 |
| survey | 506 |
| other | 13000 |

---

📚 **全部 42174 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-16 23:43:40*