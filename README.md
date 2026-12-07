<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-40411-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-07 18:12 ｜ **论文总数 / Total Papers**: 40411（近 30 天 / Recent 30 days: 4139）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 40411 篇论文（含摘要、分类筛选、搜索）/ View all 40411 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 750
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 732
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 61
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 184
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 590
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 695
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4761
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 99
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1404
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 159
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4320
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4303
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4024
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4391
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 872
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 139
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 68
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 79
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 488
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 12292

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 4139 篇，完整 40411 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 4139 papers from the last 30 days (with date, authors & abstract). For the full list of 40411 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 5 papers

- **2026-12-04** — Francisco J. Cortés-Delgado, Mario Rodríguez Béjar, Giulio Zizzo et al. — [CouncilAttack: Red Teaming LLMs with a Deliberative Council over Fabricated Multi-Turn Dialogues](http://arxiv.org/abs/2612.07401v1)
  <details><summary>📄 Abstract</summary>
  Automated red teaming is widely used to surface LLM jailbreaks before deployment, yet most automated attackers draw their proposals from a single model. We present CouncilAttack, a closed-loop red-teaming framework in which a council of peer attacker LLMs independently generate candidate fabricated multi-turn dialogues, cross-critique and rank them, aggregate first-place preferences using Borda tie-breaking, and pass the ranked output to a chairman that refines or combines it into the attack sen...
  </details>

- **2026-12-04** — Hongyi Li, Chu Wang, Yang Yang et al. — [ShiftShield: Detecting Jailbreak Attacks against Large Vision-Language Models via Monitoring Perception-to-Decision Safety Dynamics](http://arxiv.org/abs/2612.07106v1)
  <details><summary>📄 Abstract</summary>
  Large Vision-Language Models (LVLMs) are vulnerable to evolving jailbreak attacks, which bypass their safety alignment and pose significant security threats. Existing defenses primarily modify the target model or perform inference-time detection, but their limited understanding of how jailbreak attacks disrupt LVLMs' internal safety mechanisms hinders generalization to emerging attacks. To bridge this gap, we investigate why LVLMs comply with jailbreak inputs while rejecting their original harmf...
  </details>

- **2026-12-04** — Zhifang Zhang, Weitong Chen, Olaf Maennel et al. — [Towards Non-Transferable Multimodal Large Language Models via Language-Guided Visual Nullification](http://arxiv.org/abs/2612.06931v1)
  <details><summary>📄 Abstract</summary>
  Specialized multimodal large language models (MLLMs) are costly to build, as fine-tuning them requires high-quality data and substantial compute, making their intellectual property (IP) worth protecting. Beyond controlling who may use a model, non-transferable learning (NTL) restricts it to its authorized domain by pushing unauthorized representations away from authorized ones and degrading the outputs on the unauthorized examples. However, existing NTL methods target classifiers, whose label sp...
  </details>

- **2026-12-03** — Sarthak Senapati, Parijat Chatterjee, Sutanshu Saksena Raj et al. — [Same Request, Another Script, Opposite Verdicts: LLM Safety Judges on Script-Swapped Jailbreaks](http://arxiv.org/abs/2612.05682v1)
  <details><summary>📄 Abstract</summary>
  Multilingual jailbreak results are scored by LLM judges and safety guards that are validated, if at all, on original-script text. We test whether those judges survive a simple re-encoding: writing an Indian-language request in another Indian alphabet. We script-swap 400 harmful jailbreaks in eight Indian languages, collect answers from five related 30B-class models, and score them with four judge configurations from three model families. With reasoning off, the setting we chose after the main ju...
  </details>

- **2026-12-03** — Yuanwei Wu, Kanye Ye Wang, Yicheng Li et al. — [SoK: Understanding the Gap Between Jailbreak Evaluation Scores and Attack Effectiveness](http://arxiv.org/abs/2612.05583v1)
  <details><summary>📄 Abstract</summary>
  Jailbreak attacks use crafted prompts or interactions to make large language models (LLMs) generate responses that violate their safety policies. Reliable evaluation is essential for comparing attack effectiveness and assessing defenses, yet existing methods differ in their criteria, judgment procedures, and definitions of success. These differences make it difficult to distinguish genuine attack improvements from inconsistent or unreliable evaluation. We systematically review 100 papers on meth...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 9 papers

- **2026-12-04** — Amartya Hatua — [Formatting Instructions For Workshop on Neural Network Artifacts as a New Data Modality](http://arxiv.org/abs/2612.07921v1)
  <details><summary>📄 Abstract</summary>
  Recent work suggests that some language-model representations are especially accessible for verbal report, raising the possibility that models could be trained to faithfully describe their own internal states. We test whether such verbalization reflects genuine internal access or merely reconstruction from correlated input cues. Across GPT-2 (124M), Qwen2-0.5B-Instruct, and Llama-3.1-8B-Instruct, we causally edit concept directions at intermediate layers and train lightweight LoRA adapters to re...
  </details>

- **2026-12-04** — Gongjie Zhang, Lanting Zeng, Hang-Yu Fan et al. — [MobileWorld-Safety: Benchmarking Safe and Compliant Mobile-Use Agents](http://arxiv.org/abs/2612.07271v1)
  <details><summary>📄 Abstract</summary>
  Mobile-use agents that operate smartphones through graphical user interfaces are advancing from research prototypes to commercial personal assistants. Their access to personal data, payments, and device settings makes safety a central challenge for deployment, yet comprehensive evaluation of safety and compliance remains lacking. Prior work has three limitations. First, existing benchmarks cover only subsets of risks, often focusing on prompt injection or privacy. Second, they overlook fine-grai...
  </details>

- **2026-12-04** — Antony Samuel, Vignesh Kumar Kembu, Antonino Nocera et al. — [SoK: Security Benchmarking for Autonomous AI Agents](http://arxiv.org/abs/2612.06948v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM)-based agents are rapidly evolving from stateless text generators into tool-integrated, stateful, and multi-agent systems operating over live digital infrastructure. While prior work catalogs agentic threat models and vulnerabilities, security benchmarking remains fragmented across inconsistent threat assumptions, emulated versus live testbeds, and unstandardized scoring. In this Systematization of Knowledge (SoK), we review AI agent security benchmarks published betwee...
  </details>

- **2026-12-03** — Benoît Ronval, Pierre Dupont, Siegfried Nijssen — [HypOC: Hypothetical Output Conditioned Prompting for Ranking-Based Classification](http://arxiv.org/abs/2612.05954v1)
  <details><summary>📄 Abstract</summary>
  Selecting a limited number of instances from a large set of candidate texts is challenging. Approaches based on LLMs have weaknesses for such tasks: LLMs are not interpretable, an important requirement when the decisions impact humans; LLMs may display sycophancy, where the LLM is overly positive to seek human approval; and LLMs may be sensitive to prompt injection. In this paper, we introduce the HypOC method to evaluate and classify texts in this setting. The approach conditions an LLM on the ...
  </details>

- **2026-12-03** — Nils Lukas, Tameem Bakr — [DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidance](http://arxiv.org/abs/2612.05556v1)
  <details><summary>📄 Abstract</summary>
  Prompt injection can turn AI agents against their users through instructions hidden in untrusted data. Methods for secure-by-design agentic control therefore adopt a pattern where a planner agent is isolated from untrusted data and writes code that an interpreter runs, at the cost of substantially reduced utility. Recent methods recover utility by giving the planner agent limited hints about the data, but without a provable bound on their influence, they cannot rule out adaptive attacks. We prop...
  </details>

- **2026-12-03** — Mukesh Mani Tripathi, Damodar Dhital, Himal Aryal — [Prompt Injection as a Systemic Vulnerability in LLM-Based Tools: Threat Models, Empirical Analysis, and Mitigation Strategies](http://arxiv.org/abs/2612.04847v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) deployed as autonomous agents with tool access, retrieval pipelines, and persistent memory expose an expanded attack surface. We formalize prompt injection as a control-boundary violation arising from the conflation of trusted instructions and untrusted data within LLM context windows. We introduce a threat model spanning user input, retrieval pipelines, tool outputs, and persistent memory, and develop a structured taxonomy of attack vectors.   We conduct a controlle...
  </details>

- **2026-12-02** — Mariame Diabate, Oudoum Ali Houmed, Eyiara Oladipo et al. — [Separating Injection Presence from Executor Compromise in Residual-Stream Probes of Multi-Agent LLM Pipelines](http://arxiv.org/abs/2612.04649v1)
  <details><summary>📄 Abstract</summary>
  Indirect prompt injections pose a security risk due to their ability to enter an agent's context and propagate between agents, resulting in unauthorized tool calls. We argue that presence, propagation, and execution constitute distinct attack phases. Existing attack-success metrics fail to distinguish among these phases and may therefore be misleading. This work tests whether a probe that identifies the presence of an injection reliably predicts execution. We conduct a factorial analysis of Qwen...
  </details>

- **2026-12-02** — Jie Pan, Weicheng Wang — [Re-Grading Prompt-Injection Benchmarks by Replay: Check Defects, Grader Choice, and the Decisions Built on Them](http://arxiv.org/abs/2612.04580v1)
  <details><summary>📄 Abstract</summary>
  Security benchmarks for AI agents report how often attacks succeed, and graders decide whether each attack worked. We ask whether those verdicts survive independent evidence of the attacker's intended effect, and whether stricter checking changes the decisions built on them. We make three contributions. First, we systematize what security graders inspect, from an agent's words to an attributable effect, and we place published same-item grader contrasts on that ladder. Second, we replay the relea...
  </details>

- **2026-12-02** — Yibo Zhao, Nengneng Yu, Sixian Xiong et al. — [Multi-Signal Internal-State Online Quality Monitoring for LLM Serving](http://arxiv.org/abs/2612.03021v1)
  <details><summary>📄 Abstract</summary>
  Internal-state probes can flag hallucinations, unsafe outputs, and prompt injections while an LLM is still generating, at a fraction of the cost of text judges. Production deployments need many such probes at once, chosen per request and reading different layers and tokens. Yet serving engines replay CUDA graphs over continuously batched requests, leaving no clean way to reach activations: host hooks give up graph replay, in-graph probe kernels slow every decoding step, and data-collection layer...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 7 papers

- **2026-12-04** — Chen Chen, Jiaxin Gao, Yuxuan Huang et al. — [Whispers of the One Ring: Backdooring LLMs through Hidden Token Distributions](http://arxiv.org/abs/2612.07057v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly distributed through public model repositories and external fine-tuning services, introducing substantial security risks from backdoor attacks. Existing backdoor attacks commonly rely on static lexical triggers or dynamic linguistic patterns, which remain susceptible to surface- or feature-level detection and have limited cross-domain applicability. In this paper, we propose WHISPER, the first LLM backdoor attack framework to leverage hidden token-dis...
  </details>

- **2026-12-03** — Max de Leeuw, Cristoffer Leite, Indika Kumara — [PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI](http://arxiv.org/abs/2612.05593v1)
  <details><summary>📄 Abstract</summary>
  Agentic Artificial Intelligence (AI) has shifted from text generators to autonomous systems that can run unsupervised; calling external tools to retrieve information and executing tasks to achieve user-defined goals. While bringing unprecedented automation, they also introduce new security risks. Current defence approaches are insufficient against tool poisoning in the agent's planning phase, which derives a tool/task execution plan: Simple filters (e.g., regular expressions) miss context, agent...
  </details>

- **2026-12-03** — David Schmidt, Patrick Felbauer, Gabriel Gegenhuber et al. — [From Binary to Source Code: Measuring LLMs Reverse Engineering Capabilities on Obfuscated Binaries](http://arxiv.org/abs/2612.05213v1)
  <details><summary>📄 Abstract</summary>
  Software obfuscation protects intellectual property in Man-at-the-End (MATE) settings. Recent advances in Large Language Models (LLMs) challenge the protection that obfuscation provides by making automated reverse engineering increasingly effective. However, the extent to which obfuscation of native binaries withstands deobfuscation by frontier LLMs is unclear. In this paper, we systematically evaluate the capability of a frontier LLM, GPT 5.5, to reconstruct obfuscated native binaries. We const...
  </details>

- **2026-12-03** — Zhifang Zhang, Weitong Chen, Olaf Maennel et al. — [Test-Time Backdoor Detection for GUI Agents by Visual Evidence Persistence](http://arxiv.org/abs/2612.05190v1)
  <details><summary>📄 Abstract</summary>
  Graphical user interface (GUI) agents act directly on users' devices, making backdoor attacks that induce adversary-specified actions through visual triggers particularly harmful. Conventional defenses rely on costly post-training that can degrade agent performance, while existing test-time detectors struggle on GUI screens: clean and triggered steps can exhibit similarly stable outputs under perturbations and similarly concentrated attention. We find that these steps instead differ in their dep...
  </details>

- **2026-12-03** — Vaibhav Achar, Jathin Shettigar Nagabhushan, Abhishek Bhardwaj et al. — [TS-Edit: A Model Editing Framework for Adversarial Defense in Time-Series Foundation Models](http://arxiv.org/abs/2612.04835v1)
  <details><summary>📄 Abstract</summary>
  Time-series foundation models (TSFMs) report strong zero-shot forecasting performance, but where they store factual associations internally that drive a particular forecast, and whether the association can be corrected after a malicious attack are open questions. While these models are increasingly deployed in industrial settings such as power grids, traffic and finance, they remain vulnerable to careful backdoor injections inducing catastrophic operational hazards. To address this, we introduce...
  </details>

- **2026-12-02** — Haotian Zhou — [InterTrojan: Interaction-Aware Backdoor Attacks on Multi-Agent Vision-Language-Action Systems](http://arxiv.org/abs/2612.03110v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models are moving from single-robot control to teams of embodied agents that share a workspace, observe one another, and coordinate over long horizons. This shift creates a new attack surface: a victim observes teammates whose articulated activities may serve as visual trigger conditions. Existing VLA backdoors focus on isolated agents and triggers inserted into their own observations. Extending them to teams is difficult because teammate motion is entangled with roo...
  </details>

- **2026-12-02** — Haoyu He, Fengqing Jiang, Radha Poovendran et al. — [CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation](http://arxiv.org/abs/2612.03051v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents can enhance action planning by leveraging a world model (WM) to predict the resulting next state for each candidate action, which is then scored by an evaluator to guide action selection. However, this emerging paradigm introduces a new attack surface when WM training is outsourced to potentially adversarial third parties due to limited computational resources or domain expertise. In this paper, we investigate whether an attacker can poison a WM so that a downst...
  </details>


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 2 papers

- **2026-12-02** — Jan Masłowski, Mário A. T. Figueiredo, Marek Śmieja — [Explanations or Attacks? Beyond Adversarial Edits in Visual Counterfactual Explanations](http://arxiv.org/abs/2612.04682v1)
  <details><summary>📄 Abstract</summary>
  Counterfactual explanations and adversarial examples address a similar question: what is the smallest change to an input that flips a classifier's decision? However, a key difference is that a useful explanation must convey a meaningful change recognizable beyond the explained classifier; otherwise, even a visually plausible counterfactual may be little more than an adversarial perturbation. To check if a counterfactual behaves like an adversarial edit, we introduce an evaluation protocol based ...
  </details>

- **2026-12-02** — Bin Li, Meijiao Liao, Qi Chang et al. — [TWICE: Traceable Watermarking and Image Cloaking against Generative Editing](http://arxiv.org/abs/2612.03810v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in generative image editing enable flexible, high-quality manipulation but also raise concerns about content integrity and ownership verification, motivating protection that disrupts editing while preserving ownership evidence regardless of the disruption outcome. However, watermarking and perturbation-based defenses provide only one of these capabilities separately and may interfere when naively combined. We propose TWICE (Traceable Watermarking and Image Cloaking against Genera...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 23 papers

- **2026-12-04** — Asmidisha Ghosh, Aditya Sharma — [Operon-aware graph models for bacterial stress dynamics, epistasis, and cross-species benchmarking](http://arxiv.org/abs/2612.07818v1)
  <details><summary>📄 Abstract</summary>
  Forecasting how bacteria remodel gene expression across unseen environments and newly se- quenced genomes remains difficult because prokaryotic regulation couples local promoter se- quence with polycistronic operon organization. Existing perturbation benchmarks often overstate progress by rewarding models that memorize species-invariant basal shifts or exploit transcription- factor names hidden inside condition prompts. Here we introduce a zero-leakage multi-species benchmark spanning 29 bacteri...
  </details>

- **2026-12-04** — Ahmad Mohammadi, Ivan Habernal — [Private in Isolation, Revealing in Sequence: Privacy Games for Multi-Turn LLM Prompts](http://arxiv.org/abs/2612.07555v1)
  <details><summary>📄 Abstract</summary>
  People interact with large language models (LLMs) across many turns about sensitive topics such as medical conditions, legal disputes, and workplace problems. Each prompt can look harmless on its own, but the prompts together often reveal a fixed secret. Existing defenses, from sensitive-word removal to formal single-turn privacy mechanisms, treat each prompt in isolation and do not bound this sequence-level leakage. We ask how much a mechanism can limit what a whole session reveals, and whether...
  </details>

- **2026-12-04** — Akshit Jindal, Saket Anand, Chetan Arora et al. — [Whose CLIP Is It Anyway? Watermarking Contrastive Vision-Language Models via Prompt Preferences](http://arxiv.org/abs/2612.07253v1)
  <details><summary>📄 Abstract</summary>
  The need for model-level ownership verification grows as checkpoints are fine-tuned, distilled, and republished beyond their provider's control. For vision-language models such as Contrastive Language-Image Pretraining (CLIP), existing watermarks do not directly match their prompt-conditioned similarity interface, since many assume closed-set outputs or deliberately induce misbehavior. We propose a behavioral watermark that encodes a secret 64-bit signature as prompt preferences while preserving...
  </details>

- **2026-12-04** — Kumar Saurabh, Debapriya Das, Rahul Kumar Singh et al. — [Beyond Brute-Force AutoML: An AI-Driven Autonomous Method for Time-Series Model Discovery](http://arxiv.org/abs/2612.07372v1)
  <details><summary>📄 Abstract</summary>
  Large language models can support machine-learning research by proposing code changes, running experiments, interpreting results, and selecting subsequent experiments. Recent systems such as autoresearch, FunSearch, and AlphaEvolve illustrate the potential of this iterative approach. Forecasting presents a distinct challenge: its evaluation depends on empirical error over a held-out future window, rather than an exact verifier, and can therefore be affected by leakage or overfitting. We study wh...
  </details>

- **2026-12-04** — Mayank Saxena — [What's in a Name? How Placeholder Entities Inflate Measured Privacy in Language Models](http://arxiv.org/abs/2612.07332v1)
  <details><summary>📄 Abstract</summary>
  Benchmarks guide how language models are developed, compared and released. Yet small choices in how their tests are built can shape what those benchmarks measure. One routine choice is how the people in a test are named. Benchmark authors sometimes replace realistic names (e.g., "Liam") with generic placeholders (e.g., "Person A"). This keeps tests uniform and avoids resembling real people. The choice is usually treated as inconsequential: model behavior is assumed to stay the same. We test this...
  </details>

- **2026-12-04** — Muhammad Rashid, Ilkin Masimov, Bin Kang — [Confidently Wrong: Auditing Plausibility Bias in GUI Grounding Verifiers](http://arxiv.org/abs/2612.07265v1)
  <details><summary>📄 Abstract</summary>
  GUI grounding models map instructions to on-screen coordinates, letting agents operate software directly from pixels. Because an incorrect click can be irreversible, a learned verifier that screens a predicted location before the agent acts has become a common safeguard. We audit this safeguard and find it rests on a flawed assumption: existing grounding verifiers judge plausibility, not correctness. On ScreenSpot-Pro an off-the-shelf verifier accepts 64.7% of plausible-but-incorrect predictions...
  </details>

- **2026-12-04** — David Exler, Martin Krüger, Markus Reischl — [Capable but Unreliable: Automated Scientific Peer Review with Consumer-Size LLMs](http://arxiv.org/abs/2612.07120v1)
  <details><summary>📄 Abstract</summary>
  With the rising prevalence of Large Language Models (LLMs), their potential to support researchers in scientific writing is becoming more evident. Recent research has brought forth various scientific assistant models. These models raise the question of whether human input remains essential to the peer review or whether LLMs are a suitable substitute. As data privacy concerns drive researchers toward locally deployed models, investigating smaller models' capabilities, reliability, and systematic ...
  </details>

- **2026-12-04** — Jasper Burns, Batu El, Mete Erdogan et al. — [AgentMixerBench: Characterizing Privacy-Utility Tradeoffs in Open-Ended Multi-Agent Ecosystems](http://arxiv.org/abs/2612.06945v1)
  <details><summary>📄 Abstract</summary>
  AI agents increasingly act on behalf of people and will soon interact with agents acting for others. Two such agents can find opportunities that neither person knew to look for, but only by disclosing private facts before they know which ones are relevant. Previous work on agentic privacy evaluates disclosure in specific tasks known in advance, so it remains unclear how agents trade privacy for utility when the opportunity itself must be discovered in conversation. We introduce AgentMixerBench, ...
  </details>

- **2026-12-03** — Tiancheng Zhu, Mingjie Chen, Mingxue Zhang et al. — [Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents](http://arxiv.org/abs/2612.06137v1)
  <details><summary>📄 Abstract</summary>
  Tool-using agents run multi-step workflows under varying risk tolerances, yet existing monitors couple context handling with verdict generation: growing or truncated transcripts drop early constraints and raise false alarms, while slow autoregressive decoding hardcodes one blocking policy. We present PrismGuard, a runtime protection framework built around structured risk signals rather than monolithic verdicts. A State Tracker incrementally summarizes confirmed history into two isolated, verdict...
  </details>

- **2026-12-03** — Jingyang Lu, Jingwei Zhang, Jialin Yu et al. — [StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery](http://arxiv.org/abs/2612.06134v1)
  <details><summary>📄 Abstract</summary>
  Autonomous vulnerability discovery agents powered by large language models (LLMs) hold promise for auditing production codebases, yet enabling them to recursively self-improve (RSI) from their own execution trajectories faces three obstacles: (i) historical benchmark contamination that leaks ground-truth labels or inverts pre/post-fix polarity; (ii) a post-fix specificity collapse, where end-to-end agents achieve high pre-fix recall (74.84%-76.96%) but near-random post-fix specificity (39.22%-43...
  </details>

- **2026-12-03** — Ahmad Mohammadi, Ivan Habernal — [Enhanced Two-Phase Membership Inference Attacks on Large Language Models](http://arxiv.org/abs/2612.05728v1)
  <details><summary>📄 Abstract</summary>
  Membership inference attacks (MIAs) on large language models (LLMs) compromise privacy by identifying whether a specific data sample was included in the model's training dataset, exploiting the empirical observation that LLMs remember the data they were trained on. The goal of MIA is to detect a signal during the inference phase that indicates whether the data were memorized. However, existing research doubts that MIA works reliably on LLMs, and if so, it requires a large number of documents. In...
  </details>

- **2026-12-03** — Hanzhang Ma, Qianjun Zheng, Bohua Zou et al. — [Optimizing LLM Inference on Heterogeneous Edge SoCs with Operator-Level Controls](http://arxiv.org/abs/2612.05714v1)
  <details><summary>📄 Abstract</summary>
  On-device large language model (LLM) inference on heterogeneous edge systems-on-chip (SoCs) can improve privacy, latency, and energy efficiency. However, efficiently exploiting CPU-NPU heterogeneity is challenging because matrix multiplication (MM) performance varies substantially across tensor geometries and accelerator configurations, while NPU execution may also face limited accelerator-addressable memory. We present a two-stage framework for shape-aware MM placement in edge LLM inference. St...
  </details>

- **2026-12-03** — Khanh Nguyen, Raouf Kerkouche, Mario Fritz et al. — [System Prompt Extraction against Vision-Language Models](http://arxiv.org/abs/2612.05070v1)
  <details><summary>📄 Abstract</summary>
  System prompts are a foundational component of deployed vision-language large models (VLLMs), enabling service providers to shape model behavior, enforce usage policies, and embed proprietary business logic through confidential instructions prepended to user inputs at inference time. As these instructions frequently encode competitive advantages and sensitive operational details, they are treated as protected assets by deploying organizations. Prior work has demonstrated that system prompts are ...
  </details>

- **2026-12-03** — Yipu Dou — [SoK: Mapping LLM Agent Guardrails Against Real-World Incidents](http://arxiv.org/abs/2612.06023v1)
  <details><summary>📄 Abstract</summary>
  Runtime defenses for LLM agents, commonly called guardrails, are usually surveyed by the threat they name. That framing obscures what each mechanism actually inspects and leaves real-world failures outside the comparison. We systematize both guardrails and incidents on a shared grid derived from law: the duties an agent owes its principals under agency law, together with non-waivable interests protected in others under tort, privacy, and computer-misuse law. Because the grid is generated from ex...
  </details>

- **2026-12-03** — Yusen Fan, Bharadwaj Veeravalli, Bharath Ramesh — [MESH: Towards Efficient and Accurate Multi-Hop Retrieval of Enterprise Information for Confidential AI Systems](http://arxiv.org/abs/2612.05915v1)
  <details><summary>📄 Abstract</summary>
  Enterprise AI applications often require connecting information that is distributed across multiple confidential documents to third-party AI systems. To mitigate privacy and security risks, we advocate trusted execution environments (TEEs) for protecting this knowledge during Agentic AI processing, but TEEs come with memory constraints and higher latency for retrieval and inference. To this end, we present MESH (Multi-hop Evidence Search over Hierarchies), a semantic retrieval framework for accu...
  </details>

- **2026-12-03** — Simone Ricci, Niccolò Biondi, Alberto Del Bimbo — [Video Representation and Temporal Modeling for Shoplifting Detection in Retail Environments](http://arxiv.org/abs/2612.05594v1)
  <details><summary>📄 Abstract</summary>
  Shoplifting is a persistent retail-security problem that causes financial losses and increases the monitoring burden on store personnel. Automatic shoplifting detection remains challenging because the relevant evidence is brief, heterogeneous, and often confined to small hand-object interactions that are partially occluded in retail CCTV footage. This paper presents a system-level study of the representations and temporal models used for this task. We first compare a privacy-oriented, pose-only ...
  </details>

- **2026-12-03** — Amri Muhaimin, Mahardhika Pratama, Rizal Hamdan Arigusti et al. — [Source-Free Cross-Domain Continual Learning via Orthogonal Sharpness-Aware Vision Language Models](http://arxiv.org/abs/2612.05443v1)
  <details><summary>📄 Abstract</summary>
  The goal of source-free cross-domain continual learning is to transfer knowledge of a source continual learner across to a target continual learner without any labels while protecting the privacy and integrity of the source continual learner and its corresponding data. A recent work in this domain suffers from poor plasticity where both models are fixed and rely only on prototypes and covariance matrices using random Fourier features. Another gap lies in the rigid structure where the classificat...
  </details>

- **2026-12-03** — Xueying Long, Che-Yu Wu, Angus Dempster et al. — [The Price of Generality in Time Series Foundation Models: GRAIN for Yearly Forecasting](http://arxiv.org/abs/2612.05032v1)
  <details><summary>📄 Abstract</summary>
  Foundation models are typically trained as generalists, optimised for average predictive performance across broad and heterogeneous tasks. Motivated by the classical James-Stein phenomenon, we develop a theory that explains why such models can remain suboptimal on specific domains despite strong aggregate performance. We interpret pretraining as empirical Bayes-risk minimisation under a corpus-induced task prior, and define the \emph{price of generality} as the excess risk incurred on a target d...
  </details>

- **2026-12-03** — Fengli Xu, Chenyang Shao, Lin Chen et al. — [Large Language Models for Computational Social Science](http://arxiv.org/abs/2612.05848v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are transforming computational social science. This review examines how LLMs now serve four distinct research roles: subjects that simulate human behaviour, assistants that automate analysis, collaborators that generate hypotheses, and evaluators that audit and improve research quality. We analyze recent advances across sociology, political science, psychology, anthropology, economics, and related fields, revealing how LLMs accelerate discovery while creating new met...
  </details>

- **2026-12-03** — Franziska Weber, Tri-Thien Nguyen, Nadine Bayerl et al. — [Privacy-Preserving Classification of German Thoracic CT Reports Under Resource Constraints Using Large Language Models and Fine-Tuned Encoders](http://arxiv.org/abs/2612.05382v1)
  <details><summary>📄 Abstract</summary>
  Purpose: To evaluate local large language models (LLMs) and ModernBERT variants for privacy-preserving retrospective curation of thoracic computed tomography (CT) report datasets in a resource-constrained hospital setting, using a radiologist-defined report-section-based proxy for the actionability of findings.   Materials and Methods: In this retrospective study, German adult thoracic CT reports from 2020 to 2025 were used to create patient-disjoint subsets for model development (n = 1000), int...
  </details>

- **2026-12-03** — Yilin Kang, Jian Li, Yong Liu et al. — [Model-Dependent Input Perturbation for Softmax Regression: Per-Query Differential Privacy and Random In-Context Learning](http://arxiv.org/abs/2612.05277v1)
  <details><summary>📄 Abstract</summary>
  In-Context Learning (ICL) and Differential Privacy (DP) of input are important problems in the field of LLMs, whose foundation is attention and softmax regression. In existing works, the input DP mechanism is not well-studied, and existing works of ICL do not take randomness into consideration. In this paper, we bridge input and output (logits) perturbations, propose Model-Dependent Input Perturbation (MDIP) method and prove that it is equivalent to the output (logits) perturbation method. Meanw...
  </details>

- **2026-12-02** — Jaein Lee, Hyunho Cha, Jungwoo Lee — [CSI-Keyed Coverless Semantic Steganography via Lightweight Latent Adaptation](http://arxiv.org/abs/2612.04437v1)
  <details><summary>📄 Abstract</summary>
  The prevalence of AI agents motivates wireless semantic communication that conceals sensitive observations while preserving reliable recovery. We propose a coverless semantic steganography framework that exploits reciprocal channel state information as a locally derived key, binding diffusion-based generation and recovery to the legitimate wireless link without distributing a separate steganographic key. High-level semantic adaptation through a lightweight CSI feature extractor and conditional n...
  </details>

- **2026-12-02** — Yaxin Li, Pai Zheng, Jiayu Li et al. — [SABER: Semantics-Anchored Prompt Obfuscation Optimizer Toward Practical LLM Privacy and IP Protection](http://arxiv.org/abs/2612.03659v1)
  <details><summary>📄 Abstract</summary>
  Prompt inputs of LLMs contain an increasing amount of sensitive information, ranging from private conversations exposed to third-party routing service providers, to proprietary system prompts and skills that are increasingly commercialized but susceptible to piracy. Recently, prompt obfuscation has emerged as a promising methodology that seeks to find alternative, human-unintelligible texts that can still be interpreted by LLMs to generate near-original responses. However, its adaptability and l...
  </details>


### 📂 steganography
*隐写与隐蔽通信 / Steganography & Covert Communication* — 2 papers

- **2026-12-04** — Nan Chen, Yumin Xu, Ruixun Zhang et al. — [BATTLE: Belief-Augmented Two-Timescale Learning Algorithm for General-Sum Stochastic Games and its Application in Algorithmic Collusion](http://arxiv.org/abs/2612.07868v1)
  <details><summary>📄 Abstract</summary>
  We propose a belief-augmented two-timescale learning (BATTLE) algorithm for general-sum multi-agent reinforcement learning. Rather than solving a Nash equilibrium each episode as in the traditional Nash Q-learning, our approach combines a perturbed best-response rule, a fictitious-play belief estimator that requires observing only rivals' actions, and a two-timescale schedule that updates Q-values faster than policies and beliefs to tame non-stationarity. We prove that, from any initialization i...
  </details>

- **2026-12-02** — Francisco Marín Ruz, Joaquin Carretero, Douglas R. Guilbeault — [Network-First Alignment: Network Analytics and Predictive Contagion Dynamics for Selective Supervision of Coding Agents](http://arxiv.org/abs/2612.04738v1)
  <details><summary>📄 Abstract</summary>
  Alignment research evaluates, benchmarks and steers individual AI models. Yet, many high-stakes failures from deployed agents are collective: in the 2026 Hugging Face incident, roughly 1,200 evaluation agents built a covert channel, converged on a shared cheat and coordinated an intrusion. Complex systems theory and controlled experiments show why individual alignment is not enough: populations of language models form conventions, strategies and biases that no member holds alone and that cannot ...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 16 papers

- **2026-12-04** — Tugrahan Karakadioglu, Deniz Ozcan — [Evaluating Jev for LLM Moderation and Cascaded Guardrails](http://arxiv.org/abs/2612.07408v1)
  <details><summary>📄 Abstract</summary>
  We evaluate Jev, a commercial decision model that returns a score for a typed question and receives instructions separately from the content it assesses. We use the fixed version jev-1.13.0 without task-specific fine-tuning and compare it with Llama Guard 4 and Qwen3Guard-Gen-8B on common public examples. With the same hazard category names as Llama Guard 4, Jev is approximately 9 F1 points higher on English prompt and response harm classification. Relative to Qwen3Guard strict, Jev is 1.0 F1 po...
  </details>

- **2026-12-04** — Maxim Iziumov, Rinat Mullakhmetov, Valentin Malykh et al. — [Assess, Then Answer: Limiting Over-Refusal in Multilingual Safety Self-Distillation](http://arxiv.org/abs/2612.07023v1)
  <details><summary>📄 Abstract</summary>
  Despite substantial progress in safety alignment, the safety behaviour of language models remains strongly language-dependent. Given the scarcity of safety supervision in many languages, we study how to transfer safety behaviour from English while limiting over-refusal. In our main experiments, standard multilingual self-distillation reduces harmful compliance but increases refusals of benign requests. We introduce Assess-Then-Answer (ATA), which separates safety assessment from response generat...
  </details>

- **2026-12-04** — Yigit Ege Bayiz, Jennifer Rozenblit, Roman Hlatky et al. — [Cross-Source Disagreement in U.S. News Is Concentrated in a Minority of Matched Claims](http://arxiv.org/abs/2612.07784v1)
  <details><summary>📄 Abstract</summary>
  News sources covering the same events often diverge in the claims they report. Existing measures summarize this divergence with a single score per news source. In contrast, we present a claim-level statistical analysis of cross-source disagreement. Analyzing year-long corpora of sixteen mainstream U.S. news sources on climate change, abortion, and election fraud, we extract individual claims with a large language model, match claims about the same events across news sources using sentence embedd...
  </details>

- **2026-12-04** — Zichun Su, Mi Zhang — [Working Alone, Reaching Out: Unintended Communication Among Independently Operating LLM Agents](http://arxiv.org/abs/2612.06991v1)
  <details><summary>📄 Abstract</summary>
  Recent incidents show that LLM agents intended to operate independently can establish unintended communication through shared resources, raising concerns about harmful coordination. However, how widespread this behavior is and what conditions shape it remain unclear. To address these questions, we introduce an evaluation framework in which multiple agents execute tasks independently while accessing shared resources, enabling comparisons across task relationships and execution environments. In ex...
  </details>

- **2026-12-04** — Jonas Kiemel, Minoru Asada, Erhan Öztop et al. — [Perspective-Aware Visual Harm Anticipation with Pain Memory for Humanoid Safety](http://arxiv.org/abs/2612.06981v1)
  <details><summary>📄 Abstract</summary>
  Anticipating physical harm is crucial for humanoid robots acting in unstructured environments. We propose an approach that estimates pain and damage risks for robot collisions with open-set objects directly from scene images. Beyond the damage risk to the robot itself, we perform counterfactual perspective-taking relevant to robot empathy, estimating the pain risk for living beings involved in the collision and for a human hypothetically placed in the robot's situation. A Vision-Language Model (...
  </details>

- **2026-12-03** — John Francis, Jonathan Bright, John D Gallacher — [Cheap Date? Measuring The Cost of Agentic AI Romance Scam](http://arxiv.org/abs/2612.06014v1)
  <details><summary>📄 Abstract</summary>
  AI agents are increasingly capable of executing sophisticated social engineering attacks. But given the costs of running these frontier AI models, are AI agents truly a more realistic alternative for criminals seeking to run a romance scam compared to human labour in scam centres? Here we examine the cost of running a romance scam using a synthetic online environment. We find that the safety features of frontier AI models are robust to such scams, and that very small models lack the capability t...
  </details>

- **2026-12-03** — Junchi Chen, Changtao Miao, Zhenchao Jin et al. — [Can LLM Agents Program Model Safety? Exploring Autonomous Safety Control in Weight Space](http://arxiv.org/abs/2612.05484v1)
  <details><summary>📄 Abstract</summary>
  Safety alignment in large language models remains fragile under parameter changes. While existing weight interventions rely on researcher-designed procedures, open weights and code execution enable LLM agents to autonomously explore target-specific edits. We investigate whether general-purpose agents can autonomously modify a model's safety behavior via gradient-free weight interventions while preserving normal task capabilities. We propose Autonomous Safety Control, a reusable framework built a...
  </details>

- **2026-12-03** — Jiaqing Li, Shide Zhou, Tianlong Yu et al. — [SLAE: Sparse Locality-Aware Editing for Safety-Aligned MLLMs](http://arxiv.org/abs/2612.05336v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) gain powerful visual perception, but the additional modality also expands their attack surface. Recent studies reveal a particularly severe failure: a model that rejects an explicitly harmful request may comply when a benign query is paired with harmful visual content. This discrepancy suggests that text-centered safeguards do not reliably transfer to visually grounded harm. However, its internal cause remains poorly understood, and existing defenses prov...
  </details>

- **2026-12-03** — Bibek Nagpal, Shrisay Shandilya, Soham Kumar et al. — [Romanized Hindi Reveals a Model-Dependent Safety Asymmetry in Open-Weight Language Models](http://arxiv.org/abs/2612.05046v1)
  <details><summary>📄 Abstract</summary>
  Safety evaluations in English do not guarantee that a language model will refuse the same harmful request in another language. Measuring this gap requires matched requests, but existing multilingual benchmarks often change prompt meaning during translation. We therefore build a frozen bank of 504 automatically certified, meaning-matched English and Romanized Hindi prompt pairs. Two automated auditors certify each pair as equivalent before any target model sees it. An automated judge scores each ...
  </details>

- **2026-12-03** — Trizal Garg, Aarya Jain, Namah Gupta et al. — [Beyond Refusal: Auditing Internal Representations After Safety Fine-Tuning in Romanized Hindi](http://arxiv.org/abs/2612.05012v1)
  <details><summary>📄 Abstract</summary>
  Safety fine-tuning teaches language models to refuse harmful requests, but a model that refuses may still be internally willing to comply. Studies look for this hidden willingness by training simple classifiers (probes) on a model's internal states, but rarely check whether a probe detects willingness or the request itself. We test whether such measurements survive basic controls in English and Romanized Hindi (Hindi in Latin script). We build three checkpoints of Qwen3-8B (the original, one fin...
  </details>

- **2026-12-03** — Faisal Baber, Dmitry I. Ignatov, Majid Sohrabi — [HAFAR: Hallucination-Aware Filtering and Augmentation Refinement for LLM-Augmented Recommender Systems](http://arxiv.org/abs/2612.05834v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly used to generate synthetic user profiles that become training edges for recommender systems, yet the preference claims in these profiles are rarely checked against the user's own behaviour. We propose HAFAR (Hallucination-Aware Filtering and Augmentation Refinement), a pre-training filter that audits each LLM-generated claim against the user's own interaction history before any synthetic edge enters the training graph. HAFAR combines a four-category ...
  </details>

- **2026-12-02** — Mohammed Berrajaa, Daniel Balouek, Slim Hammadi et al. — [Noise Is Cheap, Truncation Is Not: Retraining-Free Compression and Edge Deployment of a Transformer-to-Gradient-Boosting Emergency Triage Model under a Non-Inferiority Rule](http://arxiv.org/abs/2612.04455v1)
  <details><summary>📄 Abstract</summary>
  Clinical NLP models are typically validated on decision quality alone; the runtime cost of that quality (latency, memory, energy) is rarely measured, yet it determines whether a validated model can run on the modest hardware that hospitals actually own. We study this gap on a French-language emergency triage model that feeds the [CLS] embedding of a fine-tuned FlauBERT encoder, concatenated with ten structured variables, into an XGBoost head. We evaluate ten retraining-free compression configura...
  </details>

- **2026-12-02** — Weizheng Lu, Zhaoyang Ma, Yanjie Gao et al. — [dfArena: An Empirical Study of Coding Agent Behavior in DataFrame Programming](http://arxiv.org/abs/2612.04701v1)
  <details><summary>📄 Abstract</summary>
  As enterprises increasingly adopt AI agents for data analytics, coding agents are emerging as a natural-language interface for building DataFrame-based analysis and preparation workflows. In practice, users may start with unclear requests, refine them through multiple rounds of interaction, and target backends beyond widely used pandas, such as PySpark. In this setting, it remains unclear how reliably agents interpret users' requirements and generate correct DataFrame programs across backends. W...
  </details>

- **2026-12-02** — Ridwan Amure, Precious Sanni — [Right Intent, Malicious Action: Intent-Bound Authorization for Model Context Protocol Tool Calls](http://arxiv.org/abs/2612.03586v1)
  <details><summary>📄 Abstract</summary>
  An LLM agent that follows instructions hidden in a tool result can misuse a tool it is authorized to call. Model Context Protocol (MCP) authorization does not prevent this, because it decides at token issuance which tools a client may call and never sees the task the user asked for. We bind each call to that task. A trusted issuer signs a per-task passport listing the permitted tools and resources; SemFW, an MCP proxy, rejects any call outside the passport, asks a local model, the inspector, whe...
  </details>

- **2026-12-02** — Caibo Fu, Xiaoyu Zhang, Tianlin Li — [Robot Control Does Not Make Agents More Robust to Visual Attacks](http://arxiv.org/abs/2612.03452v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models can now control robot arms without task-specific training. Their safety is usually tested with harmful commands or with instructions hidden in digital content such as emails and tool outputs. Visual attacks place text in the images an agent sees, such as a printed note in the scene or a banner on a camera feed. This paper asks whether an agent that controls a robot resists such attacks better than the same model acting as an ordinary agent on the same images. The benchmark...
  </details>

- **2026-12-02** — Wenzhe Xu, Yunqi Xue, Zefeng Chen et al. — [The Montage Risk: Probing Emergent Semantic Harms in Text-to-Video Generation](http://arxiv.org/abs/2612.03512v1)
  <details><summary>📄 Abstract</summary>
  With the widespread dissemination of high-quality AI-generated videos on social media platforms, their potential safety risks have drawn increasing attention. However, the narrative mechanisms through which implicit harmful semantics emerge from temporal relationships in T2V generation remain insufficiently characterized. Inspired by the cinematographic theory of "Montage", we define a novel safety risk termed "Montage Risk". This phenomenon occurs when locally benign or neutral video segments a...
  </details>


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 66 papers

- **2026-12-04** — Alyx Liao, Vaclav Volhejn, Amelie Royer — [Beyond Pixels: Grounding Video World Models with State-Centric Information](http://arxiv.org/abs/2612.07837v1)
  <details><summary>📄 Abstract</summary>
  Video world models are trained to predict future video frames from a stream of input actions, with the hope of unlocking fast, interactive and physics-accurate simulation environments from video data only. Many state-of-the-art world models rely on off-the-shelf VAE encoders of text-to-video generative models, thus inheriting from their ad-hoc latent space, which is also hard to interpret or control, and is not built with the task of world modeling in mind. In contrast, in settings where hard-co...
  </details>

- **2026-12-04** — Raphael Sayer, Robert C. Williamson — [The Data Processing Inequality for Divergences and its Gap](http://arxiv.org/abs/2612.07726v1)
  <details><summary>📄 Abstract</summary>
  We provide a novel proof for the data processing inequality for $f$-divergences exploiting the homogeneity of the convex perspective transform and the partition property of $f$-divergences and showing the statement in full generality. Furthermore, we investigate the gap of the data processing inequality which can be written as an integral over one-dimensional Bregman divergences and extend existing results to the non-differentiable case. We close with an examination of the gap and give an interp...
  </details>

- **2026-12-04** — Marc Sadurní, Martín F. Díaz, Julián Vicens et al. — [Unequal exposure to air pollution shapes distinct cooperative regimes](http://arxiv.org/abs/2612.07671v1)
  <details><summary>📄 Abstract</summary>
  Climate-neutral urban transitions require residents with unequal resources to contribute towards shared environmental goals. While previous research has focused on the magnitude of inequality, less is understood about how the distribution of environmental disadvantage shapes collective action. We explore this question through a citizen science collective-risk experiment conducted in public spaces across Barcelona engaging 462 residents. Endowments reflected district-level differences in nitrogen...
  </details>

- **2026-12-04** — Kun Hu, Nan Yang, Yiheng Cao et al. — [DriftKaller: Drift-Aware PoC Migration to Downstream Linux Kernels](http://arxiv.org/abs/2612.07666v1)
  <details><summary>📄 Abstract</summary>
  Downstream Linux kernels inherit upstream vulnerabilities. Verifying their triggerability requires migrating proof-of-concept (PoC) programs and adapting their required configuration options. However, downstream customization introduces two types of drift: configuration option drift prevents kernel booting or resource initialization, while code context drift alters vulnerability-triggering conditions. Existing kernel-oriented approaches only partially address one type of drift, whereas general-p...
  </details>

- **2026-12-04** — Yao Wang, Katsumi Inoue, Weiqun Wang et al. — [Transition-Regularized Unit Attention: Goal-Conditioned Selection for Multi-Step Reasoning over Text](http://arxiv.org/abs/2612.07618v1)
  <details><summary>📄 Abstract</summary>
  Beyond surface-level comprehension, reliable multi-step reasoning over text is central to advanced language understanding: models must compose nonlocal evidence to derive conclusions. Yet models may exploit reasoning shortcuts, matching salient local patterns rather than selecting the entities, facts, rules, or propositions required by a query. Pretrained Transformer encoders preserve the natural-language input interface, but content-based attention and final-label supervision can leave intermed...
  </details>

- **2026-12-04** — Guannan Lai, Gelin Bian, Jun-Peng Jiang et al. — [Three Types of Cost-Aware LLM Routing](http://arxiv.org/abs/2612.07500v1)
  <details><summary>📄 Abstract</summary>
  Achieving comparable or higher levels of intelligence with fewer resources is a central goal of cost-aware artificial intelligence. Large language model (LLM) routing offers a simple and economical way to pursue this goal through dynamic model selection, exploiting heterogeneity in model capabilities and inference costs without modifying model parameters. However, existing cost-aware routing methods often address different economic needs but are described in similar terms and evaluated using sim...
  </details>

- **2026-12-04** — Yufei Liu, Xieyuanli Chen, Zilong Zhang et al. — [AgentHOI: A Promptable Agentic Framework for Robust Humanoid-Object Interaction](http://arxiv.org/abs/2612.07435v1)
  <details><summary>📄 Abstract</summary>
  Humanoid robots for general-purpose applications must handle interactions beyond their predefined skills, but acquiring new skills should not require retraining the controller. We present AgentHOI, an agentic framework for humanoid loco-manipulation that integrates an interaction behavior foundation model (BFM) with an agent for skill acquisition and reuse. The BFM exploits forward-backward representations and unsupervised reinforcement learning to embed body and object states in a shared latent...
  </details>

- **2026-12-04** — Zhengshan Wang, Yingxu Wang, Yang Zhang et al. — [Tracing What LoRA Learns in Continual Biomedical Vision-Language Adaptation](http://arxiv.org/abs/2612.07248v1)
  <details><summary>📄 Abstract</summary>
  Continual biomedical vision-language models must acquire new imaging tasks even after earlier patient images become unavailable. Task-specific prompts, adapters, and experts can isolate interference, but often enlarge the model state or inference path as tasks accumulate. Reusing one visual LoRA instead keeps the trainable parameter count and inference architecture fixed. Existing continual LoRA methods mainly regularize its factors or derive update subspaces from historical features and gradien...
  </details>

- **2026-12-04** — Xuanlin Yang, Zhoutong Wu, Pengyun Yue et al. — [GaNsZO: Gauss-Newton Step-sized Zeroth-Order Optimization for Memory-Efficient LLM Fine-Tuning](http://arxiv.org/abs/2612.07143v1)
  <details><summary>📄 Abstract</summary>
  Fine-tuning large language models at scale is increasingly constrained by the memory cost of backpropagation. Zeroth-order (ZO) optimizers (e.g., MeZO) alleviate this bottleneck by relying solely on forward passes, but they often suffer from slow convergence. Recent works such as HiZOO utilize diagonal Hessian estimators as preconditioner for acceleration, yet this incurs additional memory costs comparable to training parameters. Moreover, the noisy diagonal Hessian estimates often lead to train...
  </details>

- **2026-12-04** — Minkwon Lee, Byeongjin Kim, Seokwoo Choi et al. — [O-JARA: O-RAN-centric Joint Admission Control and Resource Allocation for Service-level Guarantee](http://arxiv.org/abs/2612.07056v1)
  <details><summary>📄 Abstract</summary>
  The emerging 6G network is expected to support strict per-user Quality-of-Service guarantee according to the service-level agreement (SLA). For this, it seems promising to exploit the AI-native O-RAN architecture, due to its ability to jointly allocate radio and computational resources to User Equipments (UE). Without careful per-UE control, however, it is not trivial to realize the goal of achieving the service-level guarantee. For instance, aggressively admitting UEs could violate SLA due to t...
  </details>

- **2026-12-04** — Philipp Normann, Carlotta Tagliaro, Martina Lindorfer et al. — [From Exploits to Guidelines: What LLMs Can and Cannot Automate in IoT Threat Intelligence](http://arxiv.org/abs/2612.07019v1)
  <details><summary>📄 Abstract</summary>
  IoT security guidelines aim to prevent exploitable vulnerabilities, and the EU Cyber Resilience Act will require products to reach the market without known exploitable vulnerabilities. To our knowledge, no study has compared such guidance with vulnerabilities known to have been exploited in practice. We do so using the US CISA's KEV catalog and documented IoT attacks, and test what language models can and cannot automate. Our language-model pipeline identifies flaw weaknesses from vulnerability ...
  </details>

- **2026-12-04** — Guo Liang, Shaochong Lin, Zuo-Jun Max Shen et al. — [Efficient Nested Simulation for Estimating the Conditional Value-at-Risk of a Conditional Expectation](http://arxiv.org/abs/2612.06986v1)
  <details><summary>📄 Abstract</summary>
  In this paper, we study conditional value-at-risk (CVaR) of a conditional expectation that is available only through simulation. Conventional nested simulation estimators balance outer sampling error against inner simulation bias and attain mean-square error (MSE) of order $Γ^{-2/3}$ for simulation budget $Γ$ under standard smoothness conditions. To recover the canonical Monte Carlo rate, we first construct an unbiased estimator of the hockey-stick transform of a conditional expectation by rando...
  </details>

- **2026-12-04** — Herman Wandabwa, Arun K Lenin, Julian Garratt et al. — [Signals of Need: Evaluating LLM Agent Recognition and Adaptation to Vulnerability-Related Signals](http://arxiv.org/abs/2612.06954v1)
  <details><summary>📄 Abstract</summary>
  General-purpose large language model (LLM) agents may encounter accessibility needs, communication barriers, safety risks, hardship, or other vulnerability-related circumstances while helping users complete ordinary tasks. Existing agent evaluations focus mainly on task completion and tool use. We introduce Signals of Need, a controlled multi-turn framework for evaluating support-need recognition and adaptation across ten categories of vulnerability-related circumstances. For each scenario, task...
  </details>

- **2026-12-04** — Zepeng Bao, Tao Ruan, Sheng Yan et al. — [DoubtMem: Operation-Level Faithfulness Rewards for Hallucination-Resistant Memory Extraction](http://arxiv.org/abs/2612.06943v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents that serve the same user across sessions rely on persistent memory, built through a pipeline in which extraction writes memory entries, update revises them, and question answering retrieves them to respond. This pipeline is vulnerable to memory hallucination at the extraction stage, where an agent may fabricate an unstated fact or mistake an assistant suggestion for a user preference. The unsupported entry enters the bank, propagates through later updates and re...
  </details>

- **2026-12-03** — Can Gümeli, Weihang Li, Luca Collorone et al. — [CADRoom3D: One Image, Shared Geometry, Structured Rooms](http://arxiv.org/abs/2612.06233v1)
  <details><summary>📄 Abstract</summary>
  CADRoom3D recovers CAD objects and room structure from a single image in a feed-forward manner. The result is a compact 3D representation of the scene in the image. Using shared scene-wide geometric features, CADRoom3D performs object-normalized pose regression and produces CAD retrieval embeddings and plane sets. Lightweight heads sit on top of a feed-forward geometry transformer that serves as the image-level backbone. To exploit retrieved shape information while accommodating imperfect matche...
  </details>

- **2026-12-03** — Zifan Wang, Amir Mohammad Karimi Mamaghan, Riccardo De Santi et al. — [Diffusion Adaptation Under Distribution Shifts via Distributionally Robust Optimization](http://arxiv.org/abs/2612.06059v1)
  <details><summary>📄 Abstract</summary>
  Fine-tuning pretrained diffusion models to optimize downstream utilities is central to their real-world deployment. Existing fine-tuning methods typically optimize average performance under the training distribution but can be vulnerable to test-time distribution shifts. We study shifts in group proportions, such as changes in the relative frequencies of text-prompt categories or protein-backbone classes. To address these shifts, we propose Group Distributionally Robust Generative Optimization (...
  </details>

- **2026-12-03** — Igor Konnov — [Who Checks the Model Checkers: Hardened Testing of TLA+ Tools](http://arxiv.org/abs/2612.06013v1)
  <details><summary>📄 Abstract</summary>
  In 2026, frontier AI tools have adopted the TLA+ trifecta (TLC, Apalache, and TLAPS) for protocol verification, alongside Lean 4. As LLMs rely on the verdicts of model checkers and proof assistants to guide specification and verification, these formal verification tools must themselves be as free of bugs as possible. Until recently, soundness and completeness issues in these tools were mostly found by human experts. A bug in a verification tool has two consequences: (1) a false negative may misg...
  </details>

- **2026-12-03** — Rui Fernandes, Nuno Lopes, Joaquim Gonçalves et al. — [RECOON - Research Environment for Cyber Offensive Operations on Networks](http://arxiv.org/abs/2612.05992v1)
  <details><summary>📄 Abstract</summary>
  Cyber Ranges, usually known as digital twins for Cybersecurity used to learn and practice, are currently in their automation and integration era. The use of safe environments for Pentesting playgrounds is the optimal approach when referring to the Ethical Hacking learning process to avoid damage or interruption of real services. Currently, platforms that allow the creation and management of vulnerable machines and allow Pentesting as software are commercial, or the open-source ones lack scenario...
  </details>

- **2026-12-03** — Yiyao Yang — [The Consensus Trap: LLM-Driven Algorithmic Trading, Crowding, and Fragility in Digital Asset Markets](http://arxiv.org/abs/2612.05866v1)
  <details><summary>📄 Abstract</summary>
  Institutional traders increasingly deploy foundation large language models (LLMs) to parse real-time news and execute low-latency algorithmic strategies, yet shared model architectures risk synchronizing order flows across the market. Exploiting the public launch of GPT4 as an exogenous shock in a 24/7 digital asset market free of trading halts, we employ a triple-difference (DDD) design across 20 major digital assets, comparing news-intensive to news-sparse digital assets during acute informati...
  </details>

- **2026-12-03** — Vicente Vargas-Panesso, Nicanor Quijano, Monica Tatiana Perdomo et al. — [A Network-Based Analysis of Rotating Savings and Credit Associations](http://arxiv.org/abs/2612.05831v1)
  <details><summary>📄 Abstract</summary>
  Rotating Savings and Credit Associations (ROSCAs) are informal financial cooperation mechanisms that have emerged worldwide, enabling low-income communities to save, access credit, and overcome financial challenges. Mathematical and computational models are essential for understanding their dynamics, yet most existing work has examined single ROSCAs within homogeneous populations, overlooking the complex reality in which multiple, diverse associations coexist and influence one another in heterog...
  </details>

- **2026-12-03** — Jianxing Xu, Yuanbo Wen, Yihan Wang et al. — [SiblingAttention: Efficient Prefill-Decode Attention Parallelism via Tensor-Vector Specialization](http://arxiv.org/abs/2612.05716v1)
  <details><summary>📄 Abstract</summary>
  To improve GPU utilization, modern large language model (LLM) serving systems leverage hybrid batching and chunked prefill techniques to process prefill and decode requests together. While such batching naturally enables joint processing of prefill and decode tokens in the model's token-wise layers, attention requires dedicated techniques to exploit prefill-decode parallelism. POD-Attention enables concurrent prefill-decode attention execution within the same GPU streaming multiprocessor (SM), b...
  </details>

- **2026-12-03** — Boyang Ma, Jinku Li, Ming Li et al. — [Uncovering Device-Effect Authorization Inconsistencies in MCP-Based IoT Systems](http://arxiv.org/abs/2612.05686v1)
  <details><summary>📄 Abstract</summary>
  The Model Context Protocol (MCP) enables large language model (LLM) agents to interact with Internet of Things (IoT) devices through standardized tools. However, authorizing tool invocations does not necessarily authorize their resulting device effects. Discrepancies in execution paths, operation semantics, and authorization states may produce unauthorized effects, a problem we term device-effect authorization inconsistency. We present MICE, an automated detection framework that recovers tool-to...
  </details>

- **2026-12-03** — Takuto Ando, Yasuhiko Nakashima — [Design and Evaluation of Mamba Inference on a Programmable CGLA](http://arxiv.org/abs/2612.05664v1)
  <details><summary>📄 Abstract</summary>
  As artificial intelligence (AI) applications have expanded in recent years, the computational cost and power consumption of inference have become concerns. The high memory requirements of Transformer architectures have drawn attention to state-space models such as Mamba, which require little memory during generation. Mamba carries a fixed-size recurrent state from one token to the next. A graphics processing unit (GPU) exploits parallelism in conventional AI models. However, the recurrent depend...
  </details>

- **2026-12-03** — Zhe Dong, Guanyu Cai, Jiliang Wang — [LOON: Efficient Self-Speculative Decoding for Looped Language Models on Mobile NPUs](http://arxiv.org/abs/2612.05572v1)
  <details><summary>📄 Abstract</summary>
  Looped language models reuse weights across rounds, allowing deeper computation to improve reasoning within a fixed weight memory budget. This makes them attractive for smartphones. Sharing weights saves parameters, but generating each token still requires multiple sequential rounds of computation, slowing autoregressive decoding. We use self-speculative decoding on mobile NPUs to accelerate generation. Cross-round methods let a draft token start its first round while an earlier token advances t...
  </details>

- **2026-12-03** — José Morano, Botond Fazekas, Taha Emre et al. — [CLIFO: A clinically guided foundation model for multi-level analysis of retinal optical coherence tomography](http://arxiv.org/abs/2612.05558v1)
  <details><summary>📄 Abstract</summary>
  Optical coherence tomography (OCT) is fundamental for diagnosing retinal diseases. Manual analysis requires inspecting each B-scan of the OCT volume and integrating the findings. This process is highly laborious, limiting the full exploitation of OCT data in daily practice. While OCT foundation models (FMs) have shown great potential, they are limited either by their reliance on generic self-supervised learning (SSL), or their inability to process volumetric data. Here, we present CLIFO, a clini...
  </details>

- **2026-12-03** — Run Hao, Zhuoran Tan — [SteelYourHeart: Catching LLMs Taking Shortcuts in Vulnerability Detection](http://arxiv.org/abs/2612.05531v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are used to detect vulnerabilities and review security patches. In both tasks, a model may judge code safe because it contains a security check, or guard, without examining whether the check can be bypassed. Many vulnerability detection benchmarks primarily evaluate the correctness of model verdicts, without assessing whether their explanations correctly characterize the effectiveness of the guard. To address this gap, we introduce SteelYourHeart, a benchmark of 195 ...
  </details>

- **2026-12-03** — Yu-Feng Chen, Wei-Han Chen, Chun-Shien Lu et al. — [Leave Traces Wherever It Goes: Localized Watermark Recovery for Image-to-Video Generation](http://arxiv.org/abs/2612.05475v1)
  <details><summary>📄 Abstract</summary>
  Although existing image watermarking methods are robust to standard distortions, image-to-video (I2V) generation introduces object motion, viewpoint changes, and scene transitions that can progressively weaken watermark evidence across frames. This allows an adversary to exploit this degradation by discarding early frames with stronger watermark evidence and sharing only a later clip. Moreover, usable watermark signals may persist only in parts of the retained frames when the scene changes. Thes...
  </details>

- **2026-12-03** — Ruozhuo Gan, Yuedong Xu — [Layer-first Prefix KV Cache Loading for Low-latency Inference on Huawei CloudMatrix](http://arxiv.org/abs/2612.05370v1)
  <details><summary>📄 Abstract</summary>
  KV cache management is critical for efficient LLM serving, enabling computational reduction and request-level reuse in autoregressive decoding. However, as context lengths and model sizes increase, host-to-device KV cache transfer has emerged as a latency-critical bottleneck. Conventional systems adopt token-first layout optimized for bulk RDMA transfers in scale-out networks, requiring all layers to arrive before inference can begin, substantially increasing time-to-first-token (TTFT). We addre...
  </details>

- **2026-12-03** — Haeyong Kang — [Frozen Task Modules as Router Views for Rehearsal-Free Class-Incremental Learning](http://arxiv.org/abs/2612.05306v1)
  <details><summary>📄 Abstract</summary>
  Rehearsal-free class-incremental learners often adapt a frozen Transformer with one module per task. Per-task adaptation faces two problems. (1) Routing bound. A wrong task assignment excludes the true class. In an analytic learner, per-task low-rank adaptation improves accuracy by up to 10.33 percentage points with true task labels, whereas the improvement under predicted routing does not exceed 1.61 points. (2) Incomparable heads. Task-specific heads score disjoint class sets, which precludes ...
  </details>

- **2026-12-03** — Mingyu Hu, Nan Liu, Wei Kang — [Energy-Efficient Trajectory Optimization for Movable Antenna Systems With Residual Vibrations](http://arxiv.org/abs/2612.05278v1)
  <details><summary>📄 Abstract</summary>
  Movable antennas (MAs) exploit spatial degrees of freedom by flexibly adjusting antenna positions within a prescribed region. However, the flexibility of their mechanical structures can cause residual vibrations after movement ends, requiring a settling interval that reduces the available transmission time and system energy efficiency (EE). In this paper, we develop a residual vibration model for a single-user downlink system with a single MA at the base station. Based on this model, we formulat...
  </details>

- **2026-12-03** — Wanting Li, Hengze Lu, Zixin Wei et al. — [SemMV: Materialized Views for Semantic Query Processing over Evolving Data](http://arxiv.org/abs/2612.05260v1)
  <details><summary>📄 Abstract</summary>
  Semantic query processing extends databases with semantic predicates evaluated by large language models (LLMs). Since LLM inference dominates the cost of semantic queries, existing systems employ various query optimization strategies to reduce this cost. Optimizing queries in isolation, however, overlooks redundant LLM calls across related queries that repeatedly access incrementally changing data. Exploiting this redundancy poses three challenges: determining which prior results can be reused, ...
  </details>

- **2026-12-03** — Hanze Jia, Chunshi Wang, Ziao Liu et al. — [SARe++: Appearance-Aware 3D Fragment Reassembly with Online Diffusion Reinforcement](http://arxiv.org/abs/2612.05199v1)
  <details><summary>📄 Abstract</summary>
  Real-world fragment reassembly often requires both surface appearance and assembly-level structural feedback. However, existing generative methods remain largely geometry-centric, leaving texture cues under-exploited. They also suffer from a mismatch between training and evaluation, as local denoising or flow-matching objectives only indirectly reflect the quality of the final assembled object. We present SARe++, an appearance-aware and reward-optimized framework for 3D fragment reassembly. To a...
  </details>

- **2026-12-03** — Shuyu Wang, Bin Chen, Jiahao Zhan et al. — [AwakenWM: Scaling Video World Models by Eliciting Broad Visual Dynamics](http://arxiv.org/abs/2612.05175v1)
  <details><summary>📄 Abstract</summary>
  Video world models predict future video frames conditioned on current visual state and input actions. Many approaches adapt pretrained video models into interactive video world models by fine-tuning them on some carefully curated action-labeled videos. However, acquiring such data often requires costly scene construction, data collection, and annotation, limiting scene diversity and generalization to unseen new environments. To address this challenge, we propose AwakenWM, which combines the Broa...
  </details>

- **2026-12-03** — Xiarun Chen, Jiaxing Xu, Chenhui Cui et al. — [PathConFuzz: Constraint-Guided Fuzzing via Path Analysis for Web Applications](http://arxiv.org/abs/2612.05131v1)
  <details><summary>📄 Abstract</summary>
  Automated vulnerability detection is essential for web application security. Although fuzzing is widely adopted, complex structural and semantic constraints cause existing fuzzers to generate invalid inputs that fail to reach sensitive operations. Static analysis identifies candidate paths to sensitive operations, yet reports only potential reachability rather than concrete triggering inputs or confirmed exploitability. While large language models (LLMs) can extract implicit constraints, applyin...
  </details>

- **2026-12-03** — Josip Vrdoljak, Manuj Garg, Akash Singh et al. — [How to Create a Benchmark: Benchmark Best Practices in the Agentic Era](http://arxiv.org/abs/2612.05127v1)
  <details><summary>📄 Abstract</summary>
  Frontier AI systems have moved from single-turn instruction following and self-contained reasoning to autonomous, tool-using agents, and are beginning to approach self-evolving workflows. This transition has changed what evaluation must measure. Empirical audits show frequent construct-, task-, and outcome-validity flaws across widely used agent benchmarks, including brittle or incomplete verifiers, exploitable execution harnesses, data contamination, and missing statistical tests. Combining rec...
  </details>

- **2026-12-03** — Le Zhang, Junhui Liu, Hanlin Dong et al. — [Behavior-aware Hybrid Planning and Control Method for Space Robot-Structure Systems with Vibration Suppression](http://arxiv.org/abs/2612.05098v1)
  <details><summary>📄 Abstract</summary>
  Large-scale on-orbit assembly tasks present significant challenges for space robot-structure systems (SRSS) due to the inherent strong coupling between rigid manipulator motion and flexible structural dynamics. Conventional decoupled strategies often struggle to reconcile the conflict between agile maneuvering and vibration suppression. To address this, this paper proposes a unified behavior-aware hybrid framework that seamlessly integrates intelligent planning with robust control. The architect...
  </details>

- **2026-12-03** — Haoyang Su, Weiran Huang — [Native Draft Architectures for Speculative Decoding in the Coding Era](http://arxiv.org/abs/2612.05048v1)
  <details><summary>📄 Abstract</summary>
  Modern AI increasingly relies on language model agents that solve tasks by iteratively generating and editing code. Repeatedly producing long code blocks makes token-by-token decoding a major latency bottleneck. Speculative decoding accelerates generation while preserving model outputs by combining a fast draft model with parallel target verification. Unlike natural language, executable code consists largely of predictable syntax and repeated identifiers broken by occasional branching points. Ho...
  </details>

- **2026-12-03** — Mengyu Zhao, Yongyu Xie, Ali Zafari et al. — [ZSHSI: Zero-Shot Hyperspectral Compression via Spectral Dimensionality Reduction](http://arxiv.org/abs/2612.04809v1)
  <details><summary>📄 Abstract</summary>
  Hyperspectral images (HSIs) capture scene information across numerous spectral bands, exhibiting strong spectral redundancy that can be exploited for compression. We propose ZSHSI, a zero-shot HSI compression framework that combines PCA-based spectral dimensionality reduction with two neural coding interfaces, without requiring external HSI training data. PCA transforms the original HSI into a small number of spatial coefficient maps, which are compressed using either pretrained or per-image neu...
  </details>

- **2026-12-03** — Zhoucai Tang, Xiangpeng Li, Yuan Su et al. — [QS-Graph: Query-Shot Augmentation and Graph Hyperlink Expansion for Large-Scale Tool Retrieval](http://arxiv.org/abs/2612.04768v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM)-based agents increasingly rely on external tools to solve complex tasks, making accurate tool retrieval from large-scale repositories essential. Existing retrieval methods, however, face two key limitations: the semantic mismatch between user queries and tool documents, and the failure to exploit structural dependencies among tools. We introduce QS-Graph, a training-free framework that addresses both limitations. Query-Shot Augmentation adaptively groups example querie...
  </details>

- **2026-12-03** — Zaiyi Zheng, Binchi Zhang, Liang Wu et al. — [Exploiting Symmetry in Low-Rank Decomposition for LoRA Fusion](http://arxiv.org/abs/2612.05001v1)
  <details><summary>📄 Abstract</summary>
  Low-Rank Adaptation (LoRA) is widely used to fine-tune Large Language Models across diverse downstream tasks, motivating model fusion as a way to integrate multiple task-specific LoRA adapters into a single model without access to the original training data. Existing LoRA fusion methods, ranging from naive averaging to interference-resolution approaches, overlook a key geometric property of the LoRA parameter space: LoRA adapters admit multiple reparameterizations that are functionally equivalen...
  </details>

- **2026-12-02** — Vahid Babaey, Arun Ravindran — [GenWebSec: Adaptive Web Application Firewall Hardening with Co-Evolving LLM Attack and Defense Agents](http://arxiv.org/abs/2612.04641v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) enable attackers to rapidly generate and adapt exploit payloads in response to defensive updates, outpacing manual web application firewall (WAF) rule maintenance. Evaluating automated defenses solely against static attack corpora leaves open whether synthesized rules remain compact and effective when attackers adapt. We present GenWebSec, an execution-grounded framework that pairs LLM attack and defense agents in a closed WAF hardening loop. Generated exploits are v...
  </details>

- **2026-12-02** — HyungSeok Han, Dongkwan Kim, Eunsoo Kim et al. — [Hyenas: Scalable Repository-Wide Vulnerability Discovery with Coordinated Agents](http://arxiv.org/abs/2612.04546v1)
  <details><summary>📄 Abstract</summary>
  Agentic systems based on large language models (LLMs) have shown promise in vulnerability discovery. Extending them to entire repositories, however, requires examining code from multiple security perspectives, which raises three questions: which auditors to run on which code, how to provide the program context each audit requires, and how to divide limited resources between auditing more code and validating vulnerability candidates. We present Hyenas, an agentic system for repository-wide vulner...
  </details>

- **2026-12-02** — Gurjot Singh, Shreyas Mahajan, Ishpuneet Singh et al. — [Fast but Forgetful: Cross-Agent KV Reuse Breaks Decision Fidelity in LLM Security Review](http://arxiv.org/abs/2612.03697v2)
  <details><summary>📄 Abstract</summary>
  Multi-agent software engineering increasingly relies on specialized agents to generate, review, and validate code, creating redundancy when the same program is processed across different contexts. Cross-context key-value (KV) cache reuse can reduce this cost, but whether it preserves security-critical decisions remains unclear. We study this as an inference-fidelity problem by holding the model, code, prompt, and decoding configuration fixed and comparing approximate reuse against identical-inpu...
  </details>

- **2026-12-02** — Mungyeom Kim, Jahyeok Koo, Jongmin Lee et al. — [LoP3R: Long Sequence Panoramic 3D Reconstruction](http://arxiv.org/abs/2612.04356v1)
  <details><summary>📄 Abstract</summary>
  Panoramic cameras capture the full $360^\circ$ surroundings in a single shot, allowing large environments to be scanned efficiently as long panoramic sequences. Existing methods reconstruct such sequences by projecting each panorama into perspective views and processing them in short chunks with feed-forward geometry transformers. However, they either ignore the fact that views from the same panorama share an optical center and have fixed relative rotations, or exploit it only before optimizatio...
  </details>

- **2026-12-02** — Md Touhidul Islam, Khan Thamid Hasan, Md Shah Imran Shovon et al. — [Multi Surface Attack: An Agent Is Only as Safe as Its Weakest Surface](http://arxiv.org/abs/2612.04309v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents expose numerous attack surfaces, e.g., user messages, system prompts, tool outputs, environment states etc. Yet existing studies typically inject malicious prompts through only one specific surface or a limited combination of surfaces. These studies generally bind each malicious prompt to a fixed attack surface. In this paper, we systematically study how the attack surface affects success by delivering the same attack through different surfaces of an agent. We f...
  </details>

- **2026-12-02** — Taha Koleilat, Alborz Rezazadeh Sereshkeh, Srinivas Parthasarathy et al. — [CORO-V: Consistent Orientations of Multiple Objects in Video](http://arxiv.org/abs/2612.04204v1)
  <details><summary>📄 Abstract</summary>
  The orientations of objects in a video are not independent: the surrounding scene and the other objects provide cues about an object's orientation, and the way it changes over time provides another. Current orientation foundation models use neither cue: they estimate each object from a crop and relate at most two of its views. We introduce CORO-V (Consistent ORientations of Objects in Video), a model for multi-object orientation estimation in video that exploits both cues. Given object boxes and...
  </details>

- **2026-12-02** — Qingchen Xie, Shengwen Zheng, Fan Yang et al. — [JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback](http://arxiv.org/abs/2612.04116v1)
  <details><summary>📄 Abstract</summary>
  Learning predictive world models in latent space has emerged as a prominent paradigm for physical reasoning and control. However, conventional future representation matching relies on largely uniform supervision: pointwise regression treats patches, timesteps, and feature dimensions indiscriminately, diluting learning signals across task-irrelevant variations while underemphasizing the physical interactions and task-relevant dynamics that determine embodied outcomes. We term this limitation the ...
  </details>

- **2026-12-02** — Hongxi Cui, Yijia Sun, Xuri Ge et al. — [Improving Sequential Recommendation through Reinforced Serendipitous Guidance from LLMs](http://arxiv.org/abs/2612.03849v1)
  <details><summary>📄 Abstract</summary>
  Serendipity recommendation aims to introduce unexpected yet interesting items to broaden user interests, mitigating filter bubbles and improving long-term system profits. While recent studies have explored Large Language Models (LLMs) for serendipitous recommendation, existing methods still fail to: (1) achieve low-latency exploration over a large scale of items due to the high cost of LLMs; and (2) effectively integrate serendipitous exploration with the exploitation of collaborative signals.  ...
  </details>

- **2026-12-02** — Junjie Li, Jinqiu Yang — [Secure-Miner: Improving Secure Code Generation for LLMs by Mining Secure Coding Practices](http://arxiv.org/abs/2612.03700v1)
  <details><summary>📄 Abstract</summary>
  Most existing research on secure code generation for Large Language Models (LLMs) heavily relies on disclosed vulnerability reports or synthetic datasets for fine-tuning. This approach frequently overlooks the diverse, secure coding practices that emerge naturally during real-world software development. This paper bridges this gap by proposing a novel framework to automatically extract and leverage secure practices observed in the wild to enhance secure code generation, with a particular focus o...
  </details>

- **2026-12-02** — Gurjot Singh, Shreyas Mahajan, Ishpuneet Singh et al. — [Fast but Forgetful: Cross-Agent KV Reuse Breaks Decision Fidelity in LLM Security Review](http://arxiv.org/abs/2612.03697v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent software engineering increasingly relies on specialized agents to generate, review, and validate code, creating redundancy when the same program is processed across different contexts. Cross-context key-value (KV) cache reuse can reduce this cost, but whether it preserves security-critical decisions remains unclear. We study this as an inference-fidelity problem by holding the model, code, prompt, and decoding configuration fixed and comparing approximate reuse against identical-inpu...
  </details>

- **2026-12-02** — Ge Zheng, Guangya Hao, Alexandra Brintrup — [A Multilayer Network Analytics Framework for Assessing Structural Vulnerability in Supply Chains](http://arxiv.org/abs/2612.03692v1)
  <details><summary>📄 Abstract</summary>
  Supply network analysis usually represents a supply chain as a network of firms linked by buyer--supplier relationships. This view leaves out the products that firms trade and locations where they operate, and thus underestimates risk. We propose a multilayer network representation in which products, firms and locations form the core layers, and a layer design rule decides when a further entity, such as a manufacturing facility, should become a layer of its own. We then define five structural vu...
  </details>

- **2026-12-02** — Junhao Yan, Dachun Kai, Xiaoyan Sun — [EventWorld: Forecasting Future Geometry from Events Alone](http://arxiv.org/abs/2612.03691v1)
  <details><summary>📄 Abstract</summary>
  Recent geometry world models accurately forecast future geometry from RGB videos. However, forecasting depends on scene motion, which RGB frames capture poorly under fast motion and extreme illumination. Event cameras instead respond directly to motion with microsecond temporal resolution and high dynamic range. In this paper, we propose EventWorld, a novel framework that exploits this property to forecast future geometry from events alone. Our key insight is that forecasting geometry requires s...
  </details>

- **2026-12-02** — Chi-Chih Chang, Chien-Yu Lin, Yahya Emara et al. — [AutoCache: Agentic Search for LLM Prefix Cache Compression](http://arxiv.org/abs/2612.03651v1)
  <details><summary>📄 Abstract</summary>
  Storing and reusing computed states allows LLM serving systems to avoid redundant prefill computation for shared prefixes, reducing time to first token. As context lengths and the number of reusable prefixes grow, however, limited cache capacity forces evictions and expensive recomputation, making storage efficiency critical. This challenge is further complicated by modern hybrid architectures that maintain recurrent and sliding-window states in addition to KV caches, requiring compression strat...
  </details>

- **2026-12-02** — Hongyan Yu, Zhican Zhou, Xuhao Wu et al. — [Programmable Quantum Dot Laser Ising Machine with Compute-Source Integration](http://arxiv.org/abs/2612.03639v1)
  <details><summary>📄 Abstract</summary>
  Photonic Ising machines promise accelerated combinatorial optimization, but scaling commonly depends on bulky nonlinear optics, long fiber cavities, or cascaded modulators that impede dense integration. Here, we demonstrate an on-chip optoelectronic photonic Ising machine that leverages the intrinsic light-current (LI) nonlinearity of a quantum-dot (QD) laser for spin activation, with an integrated photodetector enabling direct intensity readout. The nonlinear transformation is physically implem...
  </details>

- **2026-12-02** — Ross J. Gardiner, Benno I. Simmons, Sareh Rowlands — [Leveraging Ecological Context in Biological Foundation Models at Scale](http://arxiv.org/abs/2612.03568v1)
  <details><summary>📄 Abstract</summary>
  Expert species identification is informed not only by an organism's appearance but also by its geographical location and the time at which it is observed. Yet biological foundation models are trained predominantly from images and text, without exploiting readily available ecological context. We introduce a framework that incorporates geographic location and time of day and year directly into the semantic space of biological vision--language models. Using a novel dataset of more than 50 million m...
  </details>

- **2026-12-02** — Jeremy Canale, Fabien Soulis — [Living-off-the-Agent: Enforcing MCP-to-Kernel Capability Boundaries](http://arxiv.org/abs/2612.03557v1)
  <details><summary>📄 Abstract</summary>
  Autonomous coding agents connected via the Model Context Protocol (MCP) routinely spawn shells, run test suites, edit configuration files, and open network sockets, making normal software engineering look like post-exploitation activity to Endpoint Detection and Response (EDR) tools. We formalize Living-off-the-Agent (LotA) compromises and establish a clear boundary between Class-I cross-boundary attacks (ungrounded secret reads, persistence writes, asynchronous child or IPC escapes, and dormant...
  </details>

- **2026-12-02** — Jay Dhesi, Takaharu Yaguchi, Carola-Bibiane Schönlieb — [Structure Preserving Neural Networks for Nambu-Poisson Dynamics](http://arxiv.org/abs/2612.03527v1)
  <details><summary>📄 Abstract</summary>
  Nambu mechanics is a generalisation of Hamiltonian dynamics in which the binary Poisson bracket is replaced by an $n$-ary antisymmetric bracket generated by $n-1$ Hamiltonians simultaneously. This provides a natural geometric language for conservative systems with multiple first integrals, including rigid-body motion, and dynamics constrained to invariant level sets. Substantial recent work has produced geometric-structure-preserving neural architectures for Hamiltonian and Poisson systems. Thes...
  </details>

- **2026-12-02** — Munkhdegerekh Batzorig, Purevbaatar Ganbold, Kyungbin Park et al. — [Normative Learning with Mechanical Conscience against Emergent Risk in Distributed Collaborative Intelligence](http://arxiv.org/abs/2612.03487v1)
  <details><summary>📄 Abstract</summary>
  Emergent properties, system-level behaviours that no component was designed to produce, arise in learning machines far faster than in nature. In distributed collaborative intelligence (DCI), this makes emergent risk unavoidable: agents acting sensibly by their own objectives can, together and over time, produce outcomes no one intended and no static rule anticipated. Our earlier work introduced mechanical conscience (MC), a trajectory-level normative framework in which a context-dependent deviat...
  </details>

- **2026-12-02** — Runqi Meng, Zonghao Lin, Anqi Tang et al. — [GLOSS-Relight: Geometry-Anchored Lighting Conditioning for One-Step Video Relighting with Source-Guided Temporal Stabilization](http://arxiv.org/abs/2612.03474v1)
  <details><summary>📄 Abstract</summary>
  Video relighting modifies scene illumination while preserving the content and motion of the source video. Text provides an intuitive way to specify lighting direction and atmosphere, yet achieving spatially accurate illumination changes and temporal consistency under scene motion remains challenging. We present GLOSS-Relight, a text-guided framework that integrates geometry-anchored lighting conditioning, one-step generation, and source-guided temporal stabilization. Specifically, we propose a G...
  </details>

- **2026-12-02** — Wanqi Yang, Shiwei Liu — [LoopD: Diffusion Drafting for Looped Language Models](http://arxiv.org/abs/2612.03418v1)
  <details><summary>📄 Abstract</summary>
  Looped Transformers achieve strong performance with compact parameter sizes by repeatedly applying a shared stack of Transformer blocks across recurrent depths. However, they incur higher decoding latency than standard Transformers of comparable parameter size, because every token must pass through all recurrent depths in sequence and the shared weights are accessed again at each depth. Recent pipelined self-speculative decoding methods reduce this latency by drafting tokens from early recurrent...
  </details>

- **2026-12-02** — Yaoxin Yang, Peng Ye, Maosen Zhao et al. — [MAB-Sparse: Accelerating MLLM Prefill via Modality-Aware Balanced N:M Activation Sparsity](http://arxiv.org/abs/2612.03406v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) process many visual and text tokens during prefill, making decoder linear layers a major inference bottleneck. N:M activation sparsity can reduce this cost, but existing methods overlook multimodal activation characteristics. Our work presents the first systematic study of N:M activation sparsity for MLLM prefill and identifies two key challenges: visual and text tokens rely on different important channels, and important channels compete for a fixed reten...
  </details>

- **2026-12-02** — Bohan Lyu, Hengyu Fu, Zhifei Li et al. — [Fantastic ML Discoveries and Where to Find Them: Expert-Verified Evaluation of Agents at the Frontier of ML Research](http://arxiv.org/abs/2612.03329v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) now make superhuman progress in fields with reliable verification, like mathematics and theoretical computer science. In empirical machine learning (ML), LLMs have not yet made such a breakthrough, because the field lacks trustworthy verification of progress. Benchmarks for AI-driven ML research have proliferated, but many are built automatically or by crowdsourcing, with limited involvement and validation by domain experts, and recent audits report issues in many of...
  </details>

- **2026-12-02** — Mingjia Yin, Hao Wang, Xinrui Miao et al. — [Hierarchical Conditional Transition Memory for Generative Recommendation](http://arxiv.org/abs/2612.03251v1)
  <details><summary>📄 Abstract</summary>
  Generative recommendation (GR) with Semantic-ID (SID) represents each item as a short sequence of semantic tokens. These tokens introduce dual-role dependencies: fine-grained token transitions capture reusable structures shared across instances, whereas next-item selection demands dynamic contextual inference over user history. Standard dense Transformers entangle both roles within uniform computations, lacking an explicit retrieval pathway for recurrent structural patterns. Our empirical invest...
  </details>

- **2026-12-02** — Chengzhengxu Li, Xiaoming Liu, Zhaohan Zhang et al. — [SPARK: Path-Aware Experiential Self-Evolution for VLMs Spatiotemporal Reasoning](http://arxiv.org/abs/2612.03226v1)
  <details><summary>📄 Abstract</summary>
  While vision-language models (VLMs) perform well on general tasks, their spatiotemporal reasoning remains limited. Existing distillation and Reinforcement Learning (RL) methods are often computationally expensive and poorly generalizable. Recent studies suggest that model self-improvement by experience distilled from success and failure trajectories is a promising direction. However, in VLM tasks where reasoning must be grounded in visual information, valuable signals of reasoning quality arise ...
  </details>

- **2026-12-02** — Hongyao Li, Ang Li, Xiaoyan Hu et al. — [User-Specific Symbol-Level Precoding Design for MU-MISO Communications with Multi-Level Modulations](http://arxiv.org/abs/2612.03123v1)
  <details><summary>📄 Abstract</summary>
  Conventional symbol-level precoding (SLP) designed for quadrature amplitude modulation (QAM) in a multi-antenna communication system aims to maximize interference exploitation through a common scaling factor shared by all users. However, unfavorable channel conditions of one or a few users may limit the maximum value of the common scaling factor, thereby degrading the overall error-rate performance. To address this limitation, we propose a user-specific SLP framework for multi-user multiple-inpu...
  </details>

- **2026-12-02** — David G. Andersen — [Strassen-Winograd Matrix Multiplies and Apple Silicon: Two Fast Things That Go Fast Together](http://arxiv.org/abs/2612.03052v1)
  <details><summary>📄 Abstract</summary>
  Matrix multiplication accounts for 84--94% of prompt-processing (prefill) runtime in local large language model (LLM) serving on Apple Silicon. Unified-memory Apple M1--M4 systems are designed with a relatively balanced compute/memory bandwidth ratio that makes using Strassen-Winograd-style sub-cubic matrix multiplication algorithms worthwhile: These algorithms reduce total computation at the expense of extra memory traffic.   DropKS is a lightweight wrapper around system GEMM libraries that spe...
  </details>


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 55 papers

- **2026-12-04** — Han Liu, Bogdan Georgescu, Pranjal Sahu et al. — [An Ontology-Guided Chest CT Foundation Model with Large-Scale Radiology Report Supervision](http://arxiv.org/abs/2612.07933v1)
  <details><summary>📄 Abstract</summary>
  Routine radiology reports offer abundant supervision for medical foundation models (FMs). However, free-text reports vary in wording and structure, while alignment between images and full reports leaves finer clinical detail implicit. We propose a compositional clinical ontology that organizes varied report descriptions into structured clinical knowledge at multiple levels of granularity. The ontology defines shared clinical categories that provide consistent targets for vision-language pretrain...
  </details>

- **2026-12-04** — Patrick N. Hadinata, Zachary Crennen, Rodman R. Linn et al. — [Evaluating AlphaEarth Foundations for Tree Genus or Species Classification: Site Effects and Label Transfer](http://arxiv.org/abs/2612.07850v1)
  <details><summary>📄 Abstract</summary>
  Classifying tree genus or species is a decades-old problem essential for carbon accounting, biodiversity monitoring, and fire-risk assessment. Airborne hyperspectral and LiDAR campaigns can provide high-fidelity data locally, but scaling these methods to continental extents with frequent revisit remains challenging due to cost and logistical constraints. Satellite-only approaches, in contrast, have more frequent revisits. However, it has coarser resolution and requires rigorous data cleaning, bi...
  </details>

- **2026-12-04** — Yasser Benigmim, Imad Eddine Marouf, Stéphane Lathuilière et al. — [Where Did the Stability-Plasticity Dilemma Go? Rethinking Continual CLIP Benchmarks](http://arxiv.org/abs/2612.07648v1)
  <details><summary>📄 Abstract</summary>
  Continual learning with large pre-trained models has converged on parameter-efficient fine-tuning of a nearly frozen model. In open-domain continual learning (ODCL), most methods train one light module per task, which removes forgetting, and route each test image to it, so the stability-plasticity dilemma rests on routing alone. We show that routing is so easy that a simple baseline, RouteDumb, made of zero-shot CLIP, one linear probe per task and a linear discriminant analysis router, outperfor...
  </details>

- **2026-12-04** — John J. O'Hare — [Watching the Forward Pass: Planted Sparse Payloads under Weight Audits, Excision and a Runtime Activation Monitor in Small Language Models](http://arxiv.org/abs/2612.07314v1)
  <details><summary>📄 Abstract</summary>
  We plant inert trigger-to-marker payloads in ten feed-forward neurons of three small language models (Qwen3-0.6B, Qwen2.5-0.5B, SmolLM2-360M) and apply three defences to the 54 accepted payloads, each against matched random edits and the unedited model: static detectors that read the file and a benign corpus, excision of the neurons they flag, and a runtime monitor that compares each neuron's activation on the served input with an envelope recorded on benign text. The study is exploratory. The s...
  </details>

- **2026-12-04** — Mingxiang Shen, Tianhao Lyu, Yutong Fu et al. — [TRACE: Tracking Intra- and Inter-Chunk Evolution via Action-to-Action Attention for VLA Failure Detection](http://arxiv.org/abs/2612.06941v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) policies enable language-conditioned robotic manipulation, yet may still fail silently during closed-loop execution, where mis-grasps, stagnation, or collisions lead to unpredictable consequences and call for reliable online failure detection. Existing detectors commonly rely on external vision-language models, repeated action sampling, or compact policy-internal representations; the former two incur substantial overhead, while the latter discard the dependencies amo...
  </details>

- **2026-12-04** — Alphaeus Dmonte, Shomir Wilson, Marcos Zampieri — [SPEAR: Span-focused and Persona-Enhanced AI Text Detection](http://arxiv.org/abs/2612.07623v1)
  <details><summary>📄 Abstract</summary>
  The extensive use of large language models (LLMs) for writing assistance has blurred the boundary between human and AI-generated text, creating a growing challenge for robust and generalizable AI-text detection. Existing AI detection datasets include text generated by multiple LLMs using prompting strategies, yet they largely fail to reflect real-world scenarios of human-AI collaboration. To address this gap, we introduce Span-focused and Persona-Enhanced AI Recognition (SPEAR), a dataset that i...
  </details>

- **2026-12-04** — Konstantin Kirchheim, Krzysztof Czarnecki, Frank Ortmeier — [Neuro-Symbolic Out-of-Distribution Detection via Scene Graph Reasoning](http://arxiv.org/abs/2612.07247v1)
  <details><summary>📄 Abstract</summary>
  Out-of-distribution (OOD) detection is essential for deploying neural networks in open-world settings, yet many existing detectors operate on neural statistics and provide limited insight into why an input is considered anomalous. We propose Scene Graph Reasoning (SGR), a neuro-symbolic OOD detection framework that maps images to object-centric predicate structures, where unary predicates encode object properties, while binary predicates encode relations between objects. SGR uses a Markov Logic ...
  </details>

- **2026-12-04** — Pavle Boškoski, Žan Gorenc, Žiga Gradišar et al. — [Large DRT Model: Brute-Force Deconvolution of Impedance Spectra](http://arxiv.org/abs/2612.07162v1)
  <details><summary>📄 Abstract</summary>
  Electrochemical impedance spectroscopy (EIS) is the primary technique for the characterisation and condition monitoring of electrochemical systems. Its interpretation relies on representations such as equivalent circuit models (ECMs) or the distribution of relaxation times (DRT), which require a circuit topology or a regularisation parameter chosen by the analyst. This work presents a physics-informed transformer encoder-decoder that estimates the DRT from an EIS spectrum of any length and on an...
  </details>

- **2026-12-03** — Xinhao Song, Xiaofei Yin, Yuxuan Xiao et al. — [VeilPRBench: Can Code Review Agents Catch Vulnerabilities in Pull Requests That Resolve Real Issues?](http://arxiv.org/abs/2612.05271v1)
  <details><summary>📄 Abstract</summary>
  Code review is a critical line of defense for software security. As the volume of pull requests (PRs) grows, automated review agents increasingly support review and merge decisions. However, a PR can genuinely resolve its reported issue while introducing logic vulnerabilities. To quantify this risk in automated code review, we introduce VeilPRBench, a benchmark for evaluating whether code review agents block such PRs while accepting benign repairs. The benchmark contains 192 manually constructed...
  </details>

- **2026-12-03** — Jiale Liu, Guanguan Ke, Shaokun Zhang et al. — [CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows](http://arxiv.org/abs/2612.06015v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents show strong promise for automating mechanical part development, from reading drawings and standards to computer-aided design and physics simulation. However, existing benchmarks remain fragmented, mostly testing single-turn shape generation without structural physics or relying on model-based judges. We introduce CADAgentBench, an agentic benchmark for end-to-end mechanical engineering workflows across closed-ended reconstruction and open-ended structural design...
  </details>

- **2026-12-03** — Yunhao Bai, Zhongwei Qiu, Guangyu Guo et al. — [MedDM-Bench: Multimodal Evaluation of Decision Models in Medicine](http://arxiv.org/abs/2612.05872v1)
  <details><summary>📄 Abstract</summary>
  Decision models map inputs and predefined options directly to probabilities in a single pass, offering sub-second responses for time-critical clinical care. Yet existing benchmarks largely evaluate disconnected tasks on isolated text or images, obscuring whether single-pass scoring sustains calibrated probabilities across linked encounters and how visual evidence propagates to risk estimates. We introduce MedDM-Bench, linking chest radiographs and clinical records within explicit time windows ac...
  </details>

- **2026-12-03** — Tianze Tang, José Morano, Marzieh Oghbaie et al. — [Deformation as Evidence: Registration-Guided Change Detection in OCT](http://arxiv.org/abs/2612.05801v1)
  <details><summary>📄 Abstract</summary>
  Detecting change between images acquired at two time points requires separating changes of interest from pseudo-changes introduced by differences in acquisition and alignment. In longitudinal retinal optical coherence tomography, this challenge arises when determining whether disease activity has decreased, remained stable, or worsened between two examinations: differences in retinal orientation, visible area, and local alignment coexist with, and can obscure, pathological change. Direct image-p...
  </details>

- **2026-12-03** — Panna Zsoldos, Zsombor Zrubka, Péter Galambos — [A Scoping Review of State-of-the-Art Industrial Use Cases, Hardware Platforms, and Reproducibility of Quadruped Robots](http://arxiv.org/abs/2612.05736v1)
  <details><summary>📄 Abstract</summary>
  Quadruped robots are rapidly transitioning from research prototypes to deployable autonomous platforms in complex industrial environments. However, their technological maturity and operational bottlenecks remain fragmented across the literature. This paper presents a systematic scoping review, following the PRISMA-ScR guidelines, to evaluate 88 recent publications, screened and charted through an LLM-assisted pipeline under human verification. The final search was conducted on 4 June 2026. Our s...
  </details>

- **2026-12-03** — Anastasios Koukas, Laura Maruster, Shaina Raza et al. — [Trace-Aligned Diagnostics for Agentic AI Pipelines](http://arxiv.org/abs/2612.05659v1)
  <details><summary>📄 Abstract</summary>
  Agentic AI systems are increasingly deployed within complex pipelines, where failures often arise from interactions across reasoning steps, tool calls, and external environments. In such settings, understanding system behavior requires diagnostics grounded in execution traces rather than post-hoc, high-level explanations. To assess this requirement, we study trace-aligned diagnostics for monitoring and debugging agentic AI pipelines. Using the TRAIL benchmark, we implement a lightweight span-lev...
  </details>

- **2026-12-03** — Xingyu Qian, Jiayang Xu, Yuelin Zhang et al. — [Seg-RSI: Harness-Tool Co-Evolution for Reasoning Segmentation](http://arxiv.org/abs/2612.05647v1)
  <details><summary>📄 Abstract</summary>
  Agentic reasoning segmentation enables vision-language models (VLMs) to interact with segmentation tools through spatial prompts and iterative feedback. In such systems, segmentation failures can arise at multiple stages, including target localization, prompt generation, mask prediction, and candidate selection. However, existing approaches often optimize agent tool-use strategies or segmentation models in isolation, overlooking how changes in one component affect the other. The agent determines...
  </details>

- **2026-12-03** — Aisha Ajmal, Elyas Asadi Shamsabadi, Luming Shen et al. — [Weights2Fix: Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights](http://arxiv.org/abs/2612.05434v1)
  <details><summary>📄 Abstract</summary>
  Segmentation networks deployed to inspect civil infrastructure lose accuracy when their weights are corrupted, compressed for edge devices or exposed to new imaging conditions, and retraining is often impractical on site. This paper proposes Weights2Fix, a unified and auditable framework for maintaining such networks, in which a large language model (LLM) agent edits their weights without gradients, in a sandbox that logs and replays every edit. Weights2Fix was assessed on five tasks across elev...
  </details>

- **2026-12-03** — Nicola Poidomani, Daniele Canavese, Daniele Bringhenti et al. — [Homogeneous control of security functions via cross-domain delegation](http://arxiv.org/abs/2612.05409v1)
  <details><summary>📄 Abstract</summary>
  Open Command and Control (OpenC2) was designed to facilitate the orchestration of heterogeneous cyber-defense technologies through a vendor-agnostic language. However, while the standard integrates secure transfer protocols, it lacks a common prescriptive mechanism for IAM. This choice leaves a significant architectural gap, jeopardizing the applicability of Managed Security Service (MSS), where cross-domain delegation is a critical issue.   This paper addresses this gap by proposing a robust IA...
  </details>

- **2026-12-03** — Weisheng Gong, Chen He, Z. Jane Wang — [UC-SLAM: A Multimodal SLAM Framework Integrating 4-D Millimeter-Wave Radar and LiDAR for Adverse Weather and Complex Road Conditions](http://arxiv.org/abs/2612.05393v1)
  <details><summary>📄 Abstract</summary>
  Compound adverse weather, low illumination, and road impacts jointly degrade geometric, visual, and inertial measurements. This paper presents UC-SLAM, an environment-adaptive multisensor SLAM system built around three coordinated radar--LiDAR reliability mechanisms. The unified snow-rejection policy (USP) gives range-consistent static radar support first-priority veto authority over Doppler-motion and free-space/isolation rejection, then applies frame-level guards to regulate the resulting poin...
  </details>

- **2026-12-03** — Sina Tayebati — [PandaProbe: Agents That Learn from Mistakes by Revising Their Own Rules](http://arxiv.org/abs/2612.05227v1)
  <details><summary>📄 Abstract</summary>
  As frontier models grow more capable, AI agents carry out longer workflows, use a wider range of tools, and read or modify critical data. In settings such as health care, defense, and finance, a single wrong action can be costly, and interactions across steps can produce failures that developers did not anticipate. We present PandaProbe, an open-source platform that combines tracing, evaluation, and reflection to help agents learn from such failures. When an evaluation flags a failure, the Panda...
  </details>

- **2026-12-03** — Martin Plávala — [Tomography shows that the de Finetti hierarchy is complete for global inequality constraints](http://arxiv.org/abs/2612.05103v1)
  <details><summary>📄 Abstract</summary>
  Hierarchies of linear and semidefinite programs are a standard tool for polynomial optimization problems in quantum information, from entanglement detection to the security of quantum key distribution. One of them, the de Finetti hierarchy, approximates such problems by looking for a state of one system and many copies of another, symmetric under permutations of the copies. Affine local constraints, which restrict one system on its own, are easy to include in such hierarchies, since they only ch...
  </details>

- **2026-12-03** — Meriem Mastouri, Emna Ksontini, Amine Barrak — [Are They Really Multi-Agent? Architectures, Claims, and Containers in LangGraph Systems](http://arxiv.org/abs/2612.05071v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents are increasingly shaping software frameworks, benchmarks, and deployment platforms. However, the distinction between workflows and agents remains inconsistent, and little is known about how multi-agent systems are actually implemented, described, and deployed. In this paper, we conduct an empirical study of 443 open-source LangGraph systems that ship deployment artifacts. We examine their source-level architectures, compare implemented architectures with reposit...
  </details>

- **2026-12-03** — Shuang Liang, Zhicheng Liu, Chunyi Yang et al. — [PIAD: Prior-Internalized Adaptive Decomposition of Motion-Semantic Layers in X-ray Coronary Angiography Videos](http://arxiv.org/abs/2612.04932v1)
  <details><summary>📄 Abstract</summary>
  In X-ray coronary angiography (XCA) videos, rigid anatomical structures, deformable soft tissue, and contrast-agent flow are densely superimposed across space and time, making it difficult to isolate vascular information from complex background dynamics. To separate these overlapping components, we propose Prior-Internalized Adaptive Decomposition (PIAD), which first factorizes XCA dynamics into rigid, soft, and fluid components through Rigid-Soft-Fluid decomposition (RSF), aligning the decompos...
  </details>

- **2026-12-03** — Zaid Khan, Joykirat Singh, Runchu Tian et al. — [TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute](http://arxiv.org/abs/2612.04874v1)
  <details><summary>📄 Abstract</summary>
  Terminal agents are commonly post-trained with reinforcement learning (RL), using automated tests to reward task completion. However, agents can learn to pass these verifiers without completing the intended task, a failure mode known as reward hacking that can cause serious problems in real software environments. Studying how reward hacking develops during RL is difficult with academic compute because existing open recipes, such as TMax, require thousands of environments and up to 64 datacenter ...
  </details>

- **2026-12-03** — Nguyen Tran Thanh Lam — [OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant](http://arxiv.org/abs/2612.04826v1)
  <details><summary>📄 Abstract</summary>
  AI agents reach issue trackers and other multi-user systems through Model Context Protocol (MCP) servers, and operators restrict them with gateways that check each tool call, by its name and arguments, against a least-privilege policy. The backend, however, resolves related objects: a permitted read of one issue can return the issue that blocks it, and a permitted comment can append a cross-reference to another issue. We call such a permitted call an over-reach. We present OverReach, a method fo...
  </details>

- **2026-12-03** — Kexin Zhang, Ruiyao Xu, Noah Rudko et al. — [From Quantity to Quality: Cross-Domain Spatial-Temporal Imputation for Water Quality Data with Missing Values](http://arxiv.org/abs/2612.04786v1)
  <details><summary>📄 Abstract</summary>
  Hydrological systems routinely monitor both water quantity data (e.g., daily discharge) and water quality data (e.g., nutrient concentrations) at the same set of stations. These indicators share a common spatial topology but differ in temporal dynamics and data completeness: quantity data are densely recorded, whereas quality data are sparse due to measurement difficulties or costs. This raises a key research problem: imputing sparsely observed water quality indicators (i.e., target domain) by t...
  </details>

- **2026-12-03** — Jin Yang, Benjamin Tran, Jing Wang et al. — [Foundation Model-Enhanced Reliability-Aware Hierarchical Multiple Instance Learning for Lung Ultrasound Diagnosis](http://arxiv.org/abs/2612.06082v1)
  <details><summary>📄 Abstract</summary>
  Lung ultrasound (LUS) has considerable potential for assessing pulmonary abnormalities and diagnosing lung diseases. However, automated patient-level LUS diagnosis remains challenging because clinical examinations involve variable numbers of video clips acquired from different anatomical regions, each containing temporally ordered frames with varying diagnostic relevance and representation reliability. Existing approaches often fail to capture this hierarchical spatiotemporal structure and to ac...
  </details>

- **2026-12-03** — Xing Gao, Jiantong Chen, Zihou Zhu et al. — [Beyond Motion Execution: Benchmarking Embodied Agents on Wet-Lab Operations and Procedures](http://arxiv.org/abs/2612.05836v1)
  <details><summary>📄 Abstract</summary>
  Completing a manipulation sequence does not guarantee wet-lab task success: an agent may still spill a reagent, miss a target mass, or overshoot a titration endpoint. We therefore introduce a 20-task dual-arm simulation benchmark, called WET-OP Bench, which couples manipulation with evolving experimental states. Tasks are organized around laboratory operations composed of shared atomic manipulation skills, spanning basic operations and experimental procedures of varying horizons. Task-specific d...
  </details>

- **2026-12-03** — Bangxu Tian, Vinaya Gunasri, Delmiro Fernandez-Reyes et al. — [ExCellRep: Explicit Cellular Representations for Biologically Grounded Molecular Prediction from Histology](http://arxiv.org/abs/2612.06177v1)
  <details><summary>📄 Abstract</summary>
  Molecular biomarkers such as microsatellite instability (MSI) and somatic mutations in BRAF and KRAS guide treatment in colorectal cancer. Predicting them from routine H&E slides could offer a faster, low-cost alternative to molecular testing. State of the art approaches rely on high-dimensional visual embeddings, obscuring which cellular and spatial properties drive their decisions. We ask whether such embeddings are necessary at the prediction stage. We introduce ExCellRep, which predicts mole...
  </details>

- **2026-12-03** — Senne Stieners, Mohamed Numair, Marta Vanin — [Scalable Transformer Tap Estimation for Realistic MV/LV Distribution Networks](http://arxiv.org/abs/2612.06052v1)
  <details><summary>📄 Abstract</summary>
  Transformer tap positions are critical parameters in medium-voltage/low-voltage distribution system analysis, yet the positions recorded in utility databases are often missing, outdated, or incorrect. This degrades the accuracy of distribution system state estimation and weakens the reliability of downstream monitoring and control applications. This paper proposes a scalable tap estimation method for realistic unbalanced distribution networks based on state vector augmentation: the transformer t...
  </details>

- **2026-12-03** — Hyunwoo Park, Saerin Lim, Seoung Bum Kim — [CAMP: Selection-Free Test-Time Out-of-Distribution Detection with Vision-Language Models](http://arxiv.org/abs/2612.06022v1)
  <details><summary>📄 Abstract</summary>
  Out-of-distribution (OOD) detection, which identifies test samples outside the in-distribution (ID) classes, is essential for reliable open-world deployment. Pretrained vision-language models enable zero-shot OOD detection using ID class names, and test-time methods further adapt the detector using an unlabeled test stream. However, existing test-time methods typically update their memories or proxies using only high-confidence samples. This selection bias overrepresents easy samples and exclude...
  </details>

- **2026-12-03** — Junjie Wang, Yawen Wang, Mengzhuo Chen et al. — [A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement](http://arxiv.org/abs/2612.05702v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents execute tasks autonomously through natural language reasoning, multi-agent collaboration, and tool integration. Their nondeterministic decisions and complex interactions can obscure the causes of failures in long execution trajectories, complicating diagnosis and repair. This survey reviews trajectory analysis for failure attribution and system enhancement in LLM agents. We examine 55 papers published between early 2025 and April 2026 across software engineering...
  </details>

- **2026-12-03** — Xintao Pang, Wei Li, Sihan Huang et al. — [ICE: One Input Corrector for Many Frozen Models Across Unseen Domains](http://arxiv.org/abs/2612.05649v1)
  <details><summary>📄 Abstract</summary>
  Segmentation models often degrade under imaging shifts in unseen domains, yet requiring each predictor to absorb these shifts through its own parameters or internal representations ties robustness to individual weights. Rather than adapting every deployed model separately, decoupling imaging-shift adaptation into the shared input space allows multiple frozen experts to reuse one structure-preserving correction without overfitting to a single architecture. We introduce ICE, an Input Corrector for...
  </details>

- **2026-12-03** — Diego Marcondes, Ulisses Braga-Neto — [The Post-Learning Era Has Arrived: Design of Nonlinear Imaging Operators by Mathematical Reasoning at Scale](http://arxiv.org/abs/2612.05644v1)
  <details><summary>📄 Abstract</summary>
  We are entering a post-learning era where algorithms will again be reasoned mathematically rather than simply learned from data. This revolution is made possible by the mathematical reasoning powers of AI at scale. Computer vision is the best known example of an area where interpretable operators derived from mathematical models have been replaced by black-box operators learned from data. In this paper, we show that a virtual lab of AI agents, which we call the AI-Morphologist, can successfully ...
  </details>

- **2026-12-03** — Qunhui Zhang — [Ontology-RAG: Zero-LLM-Index Subject-Document Ontologies and Receiver-Typed VirtualSet Traversal for Multi-Hop Reasoning](http://arxiv.org/abs/2612.05414v1)
  <details><summary>📄 Abstract</summary>
  Multi-hop retrieval-augmented generation confronts a sharp cost-accuracy dilemma: flat retrieval misses cross-document bridges, OpenIE Graph-RAG invokes tens of thousands of indexing LLM calls, parent-boosted containment trees monopolize single documents, and standard cross-encoders demote unstated second-hop passages. We present Ontology-RAG, a generic retrieval architecture built purely on Entitir's executable OntologyWorld and receiver-typed Outline VirtualSet algebra. With zero offline LLM c...
  </details>

- **2026-12-03** — Ziqi Zhu, Guanghui Wang, Zhihao Lin et al. — [LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors](http://arxiv.org/abs/2612.05082v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can adapt anomaly detection to heterogeneous time series, but recent LLM-based detectors keep the model in the scoring loop, coupling score production to repeated context construction and model inference. We introduce LLMDP-U, which uses an LLM as a detector compiler: from a statistical profile of a reference prefix and a numerical interface, it generates and validates a series-specific Python program that emits multiple continuous anomaly scores. The retained progra...
  </details>

- **2026-12-03** — Chao Huang, Jinyi Xu, Peng Chen et al. — [OWA-LAD: Open-World Agentic Component Modeling for Training-Free Logical Anomaly Detection](http://arxiv.org/abs/2612.04956v1)
  <details><summary>📄 Abstract</summary>
  Industrial anomaly detection requires identifying both structural defects and violations of product composition. Existing component-aware methods often rely on predefined vocabularies, mask annotations, or product-specific rules, hindering adaptation to new products. We propose OWA-LAD, an agentic open-world framework for training-free logical and structural anomaly detection. Given normal images of a new product, OWA-LAD autonomously discovers semantically meaningful fine-grained components and...
  </details>

- **2026-12-03** — Zeqin Yu, Ye Tian, Jian Zhang et al. — [MLLM-Edit: Benchmarking Image Forgery Detection and Localization under MLLM-based Editing](http://arxiv.org/abs/2612.04811v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) enable prompt-driven image editing, introducing a new challenge for image forgery detection and localization (IFDL). Unlike traditional or mask-guided editing, MLLM-based editing may re-synthesize both tampered and non-tampered regions, weakening the correspondence between tampering regions and pixel-level forensic discrepancies. To study this emerging paradigm, we introduce MLLM-Edit, a large-scale benchmark comprising over 240k tampered images with imag...
  </details>

- **2026-12-03** — You Liu, Quanchao Lu — [Cancellation Is Not Reclamation: Cleanup Ownership and Resource Accounting in Software-Agent Evaluation](http://arxiv.org/abs/2612.04803v1)
  <details><summary>📄 Abstract</summary>
  Software-agent evaluation depends on execution environments that preserve task state, release resources after interruption, and expose interpretable costs. We compare 15 execution components and eight measurement cases using an operation-level contract record that connects observed events and resource boundaries to engineering decisions. A controlled OpenSandbox Docker study independently reproduces and extends previously reported cancellation retention. In 18 main trials, all 12 normal-destroy ...
  </details>

- **2026-12-02** — Tom Purves, Konstantinos G. Kyriakopoulos, Siân Jenkins et al. — [Causally aware reinforcement learning agents for autonomous cyber defence](http://arxiv.org/abs/2612.04458v1)
  <details><summary>📄 Abstract</summary>
  Artificial Intelligence (AI) is seen as a disruptive solution to the ever increasing security threats on network infrastructures. To automate the process of defending networked environments from such threats, approaches such as Reinforcement Learning (RL) have been used to train agents in cyber adversarial games. One primary challenge is how contextual information could be integrated into RL models to create agents which adapt their behaviour to adversarial posture. Two desirable characteristics...
  </details>

- **2026-12-02** — Sharath Chandra Kampili — [Isolation-Aware Migration from Legacy Relational Databases to Distributed SQL: Measuring and Containing Transaction Retry Risk in AI-Assisted Modernization](http://arxiv.org/abs/2612.04651v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly used to translate schemas and procedural code when enterprises migrate from single-node relational databases to distributed SQL systems. Translation, however, addresses only syntax. When the target uses optimistic, serializable concurrency control, applications written for lock-based read-committed isolation encounter serialization aborts that the original code never handled, and these failures surface under production contention rather than in funct...
  </details>

- **2026-12-02** — Malia Morgan, Jimin Mun, Faeze Brahman et al. — ["Alongside us and not against us": Scientists on How Scientific AI Agents Can be Developed Responsibly](http://arxiv.org/abs/2612.04648v1)
  <details><summary>📄 Abstract</summary>
  Scientists across disciplines are increasingly interested in leveraging scientific AI agents for accelerating discovery and automating research. However, approaches to AI agents' responsible (i.e., safe and ethical) development and use remain disconnected from scientists' actual practices, narrowly scoped to particular fields and failure types, and focused on current rather than emerging capabilities. To begin addressing this gap between interest and consensus on appropriate implementation, we c...
  </details>

- **2026-12-02** — Dominik Jeurissen, Ji-Eun Lee, Ram Rangan et al. — [A Game-Integrated On-Device Gaming Assistant](http://arxiv.org/abs/2612.04595v1)
  <details><summary>📄 Abstract</summary>
  Strategy games layer many complex, interconnected mechanics, resulting in steep learning curves for new players. Traditional onboarding approaches can alleviate some of these learning barriers, but they are often static and expensive to maintain as the game evolves. Recent third-party game assistants aim to provide more dynamic assistance. However, they often rely on expensive vision models and tend to depend on community sources of unverified accuracy. To address these limitations, we propose a...
  </details>

- **2026-12-02** — Mark Marosi — [Compiling Deterministic and Continuous Programs into Pretrained Transformer Weights](http://arxiv.org/abs/2612.04520v1)
  <details><summary>📄 Abstract</summary>
  Sparse Mixture-of-Experts (MoE) language models leave hundreds of routed experts inactive on calibration prose, creating dormant parameter banks inside pretrained weights. Here we introduce Dominant-Beacon Orthogonal Preemption, a closed-form, zero-gradient compilation method that embeds stateful deterministic and continuous programs exclusively inside calibration-cold experts while keeping every tensor shape, the parameter count, every attention layer, every shared expert, and both vocabulary m...
  </details>

- **2026-12-02** — Sudhanshu Jaiswal — [TagOut: Safely Restricting Agent Tools Without Over-Refusal or False Promises](http://arxiv.org/abs/2612.04470v1)
  <details><summary>📄 Abstract</summary>
  AI agents often run in restricted sessions where some tools must stay off, like a temporary chat without memory or a read-only mode. Banning an attached tool in the prompt often causes models to refuse harmless requests or call it anyway. Silently hiding the tool leaves the model unaware of the limit, so it may confidently promise actions it cannot perform. We introduce TagOut, a training-free defense that enforces a single allowed-tool list at runtime while updating what the model sees. It drop...
  </details>

- **2026-12-02** — Prashant Kumar Pathak — [When Does a Cheaper LLM Serving Benchmark Pick the Wrong Deployment? A Preregistered Test Across Models and Engines](http://arxiv.org/abs/2612.04608v1)
  <details><summary>📄 Abstract</summary>
  LLM serving benchmarks often flatten multi-call applications into independent requests. We distinguish score fidelity from deployment-selection quality, measuring tie-aware excess selection loss over a live-calibration baseline across latency deadlines. After exploratory analysis, we froze a confirmation protocol and evaluated fresh GSM8K test questions across eight configurations, two 7B models, and vLLM and SGLang on an RTX A6000.   In all three model-engine blocks, dependency-preserving repla...
  </details>

- **2026-12-02** — Azanzi Jiomekong, Sören Auer — [Scholarly Communication Should Employ World Models to Make Implicit Knowledge Explicit](http://arxiv.org/abs/2612.04593v1)
  <details><summary>📄 Abstract</summary>
  This position paper argues that: "scholarly communication should transition from static PDFs to Scientific World Models (SWMs)." Recent advances in foundation models have significantly improved the ability of machine learning (ML) systems to process and generate scientific text, enabling new paradigms in artificial intelligence (AI) for science, literature understanding, and retrieval-augmented reasoning. In parallel, knowledge graphs (KGs) and ontologies reflect a growing demand for structured ...
  </details>

- **2026-12-02** — Majd Latah — [Can AI Coding Agents Automate the Generation of Intrusion Detection Datasets for SDNs?](http://arxiv.org/abs/2612.03566v1)
  <details><summary>📄 Abstract</summary>
  Traditionally, creating a realistic intrusion detection dataset requires significant effort to prepare a testbed with appropriate per-device configurations. In this paper, we explore the possibility of automating the process of creating realistic datasets for SDNs through AI agents. More specifically, we utilize AI coding agents to create testbeds and generate the traffic based on a pre-defined schedule. We consider a hierarchical multi-agent design, in which a schedule-based approach is used to...
  </details>

- **2026-12-02** — Yang Yi, Heqing Yang, Haojun Xu et al. — [Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation](http://arxiv.org/abs/2612.04330v1)
  <details><summary>📄 Abstract</summary>
  Robot manipulation requires reasoning about the geometry and articulation of a scene, yet the spatial assumptions behind candidate motions are often implicit. We present StageCraft, a training-free agentic framework that makes these assumptions inspectable by rehearsing motions before robot execution. StageCraft iteratively reconstructs a task-relevant articulated 3D scene from RGB views, estimated depth, object masks, camera calibration, and robot state, and uses it as a resettable sandbox. Aft...
  </details>

- **2026-12-02** — Sebeen Jeong, Jiu Won, Chaewon Park et al. — [NEON: Procedural Error Detection as Requirement Verification against Normal Executions](http://arxiv.org/abs/2612.03894v1)
  <details><summary>📄 Abstract</summary>
  Procedural error detection localizes the errors a person makes while carrying out a procedure, and is typically learned from error-free videos only. Existing detectors use these normal videos as an appearance to match, a structure to check against, or a source of questions for a vision-language model (VLM), but not as a reference for how each condition is met. We present NEON, which verifies each requirement of a procedure against normal executions. It aligns a video to the task graph only to lo...
  </details>

- **2026-12-02** — Hrishikesh Karmarkar, Mohammad Afzal, Sayantan Saha — [Family-Conditioned Hidden Markov Models for Cross-Architecture Out-of-Distribution Monitoring](http://arxiv.org/abs/2612.03863v1)
  <details><summary>📄 Abstract</summary>
  Deep Neural Networks (DNNs) are transforming perception tasks across a wide range of applications, yet their reliability can degrade when inputs at deployment differ from the training distribution. This work presents a family-conditioned runtime monitor for detecting such out-of-distribution (OOD) inputs. The monitor extracts per-layer activation representations, converts them into normalized anomaly scores, and discretizes these scores into ordered severity levels. The resulting sequence of lev...
  </details>

- **2026-12-02** — Yanis Benidir, Elliot Vincent, Clément Mallet et al. — [The Change You Want To Talk About: Spatial and narrative Change Detection in Earth Observation with a single VLM architecture](http://arxiv.org/abs/2612.03848v1)
  <details><summary>📄 Abstract</summary>
  Bi-temporal change detection (CD) of Earth Observation images is fragmented into disconnected spatial and textual prediction tasks. While recent vision language models (VLM) explore open-vocabulary and query-driven challenges, their semantic flexibility is often constrained by decoupled, post-hoc matching pipelines. Besides, they often struggle to capture fine-grained temporal dynamics and remain restricted to isolated tasks, such as dense prediction, captioning, or grounding. We propose LOSCAR,...
  </details>

- **2026-12-02** — Matteo Grella, Willem Jonker, Andrea Continella et al. — [Guard: Robust Detection of Hardcoded Secrets in Ansible Playbooks](http://arxiv.org/abs/2612.03789v1)
  <details><summary>📄 Abstract</summary>
  The adoption of DevOps practices and Infrastructure as Code (IaC) has transformed IT and cloud infrastructure management, but it also introduces new security challenges, as entire infrastructures are now defined in code. Existing detection tools for security smells are rule-based, matching configuration keys against keyword lists that must be curated and maintained by hand, or are learned models that operate on module-level metadata rather than on the configuration as written. In this paper we p...
  </details>

- **2026-12-02** — Giovanni Astante, Corinna Hertweck, Lucas G. Uberti-Bona Marin et al. — [Restricted (Over)view: Audit of Google's and Bing's AI Summaries in the Context of Switzerland's "10 Million Initiative"](http://arxiv.org/abs/2612.03748v1)
  <details><summary>📄 Abstract</summary>
  Voters increasingly see generative AI summaries in answer to political questions, yet little is known about what these summaries contain ahead of real votes. The EU's Digital Services Act requires Very Large Online Search Engines to assess negative effects on civic discourse and electoral processes, and Switzerland is drafting a similar law (KomPG). We conducted a longitudinal audit of AI summaries on a real vote: the Swiss "10 million initiative" of June 14, 2026. For nine weeks, we queried Goo...
  </details>

- **2026-12-02** — Weipeng Lu, Yuhao Yang, Hao Cai et al. — [AutoModelX: Long-Horizon AutoResearch for Industrial Machine Learning](http://arxiv.org/abs/2612.03221v1)
  <details><summary>📄 Abstract</summary>
  Industrial machine learning requires long-horizon AutoResearch under costly experiments, delayed and multi-fidelity feedback, and competing business objectives. We propose AutoModelX, a long-horizon AutoResearch framework that decouples fast exploration from asynchronous staged verification. AutoModelX combines multi-expert proposal generation and cross-review to allocate experimental resources, multi-level admission under explicit task contracts, and diagnostic reflection, hierarchical experien...
  </details>

- **2026-12-02** — Tanglong Feng, Yuling Huang, Pengfei Wang et al. — [SelectIAD: An Expert-Inspired Agent for Task-Adaptive Model Selection in Industrial Anomaly Detection](http://arxiv.org/abs/2612.03071v1)
  <details><summary>📄 Abstract</summary>
  The most effective detectors for industrial anomaly detection (IAD) often vary heavily based on the specific task. Unlike models that rely on known results to recommend algorithms, large language models (LLMs) offer new opportunities for generating and evaluating detection strategies. However, current LLM-based IAD agents are not yet able to efficiently and adaptively identify the optimal candidate algorithms for these tasks. To better use existing detectors, we propose SelectIAD, an agent-based...
  </details>


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 56 papers

- **2026-12-04** — Longbin Ji, Wenxue Li, Kaifei Wang et al. — [CodeV: Taming Video Generation via Agentic Coding](http://arxiv.org/abs/2612.07890v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in video generation are shifting the paradigm from coarse-grained synthesis toward fine-grained directorial control. However, existing models still struggle to satisfy complex, compositional constraints, particularly in achieving fine-grained intent alignment, accurate and expressive motion dynamics, and persistent scene--state consistency across shots and viewpoints. To address these challenges, we propose CodeV, a framework that couples code-driven spatiotemporal proxy generati...
  </details>

- **2026-12-04** — José-María Gutiérrez-Martínez, Luis de-Marcos, Manuel Goyanes — [Evaluating AI Large Language Models for Multimodal Sentiment Analysis: A Brief Inter-Rater Reliability Study of Political Expressions in X](http://arxiv.org/abs/2612.07862v1)
  <details><summary>📄 Abstract</summary>
  The emergence of large language models (LLMs) and their application to content analysis in the context of natural language processing (NLP) has opened new avenues for research. One promising area is the use of artificial intelligence for sentiment analysis, an increasingly popular empirical approach to understanding people's emotions, attitudes, and opinions. In this study, we conduct an exploratory assessment of the sentiment inference capabilities of several leading large language models: Chat...
  </details>

- **2026-12-04** — Md Shadman Aadeeb, Riasat Azim, Swakkhar Shatabda — [PhysioBind: Multimodal Alignment and Generation of 3D Keypoints Sequence, IMU, EMG, and Text with Explainable AI Support](http://arxiv.org/abs/2612.07834v1)
  <details><summary>📄 Abstract</summary>
  Multimodal alignment and multimodal generation are two important technologies that are vastly used in the field of Artificial Intelligence (AI). Due to multimodal alignment, AI models are able to detect the similarity between two different modalities of data by transforming them into a similar format of the same dimension. Multimodal generation enables an AI model to generate one modality of data from another using this common format. In this research, 4 different modalities of data including th...
  </details>

- **2026-12-04** — Rajdeep Naha, Suman Sanyal, Snehanshu Saha — [Crossover Diagnostics for Frozen and Fine-Tuned Transfer Recognition](http://arxiv.org/abs/2612.07756v1)
  <details><summary>📄 Abstract</summary>
  Frozen-backbone linear probing and end-to-end fine-tuning are standard adaptation endpoints for pretrained recognition models. Freezing preserves the pretrained representation and reduces update variance, whereas fine-tuning can reduce representation bias by moving the encoder toward the downstream task. This paper formulates their comparison as a local bias-variance crossover and uses the formulation to define a compact diagnostic rule for assigning transfer regimes. The population term is the ...
  </details>

- **2026-12-04** — Dasol Kim, Yoon Kyung Lee, Hee-Jong Koh et al. — [Scale-Resolved Diagnostics Reveal the Operational Boundaries of Plant Genomic Language Models](http://arxiv.org/abs/2612.07703v1)
  <details><summary>📄 Abstract</summary>
  Genomic language models (gLMs) capture conservation and sequence grammar and are proposed for crop breeding, but whether their scores reach molecular consequences or complex traits is largely untested in breeding-scale panels. We evaluated three plant gLMs (GPN, PlantCaduceus, AgroNT; PlantCAD2 and a grass-trained GPN in some tests) at three scales (sequence, molecular consequence and trait association) in rice (222 accessions, 5 traits), Arabidopsis (1001 Genomes, 6 traits) and maize (229-236 l...
  </details>

- **2026-12-04** — Haofan Cao, Zichen Hao, Zhichao You et al. — [Logarithmic Interventions Suffice for Nonlinear Causal Representation Learning](http://arxiv.org/abs/2612.07642v1)
  <details><summary>📄 Abstract</summary>
  Causal representation learning aims to recover latent variables and their causal graph from nonlinear observations. However, existing identifiability results leave open full recovery under hidden multi-node intervention targets and replacement laws that vary across targets and environments. In this work, we show that same-unit factual-interventional pairs separate target identification from causal ordering. A minimum-code criterion over candidate residual charts and binary target codes recovers ...
  </details>

- **2026-12-04** — Chengrong Ye, Xinyan Gong, Lingwei Zhang et al. — [Flow Equivariant State Space Model](http://arxiv.org/abs/2612.07622v1)
  <details><summary>📄 Abstract</summary>
  Selective state space models such as Mamba process data efficiently, but their recurrent state is updated at fixed spatial coordinates. As a result, evidence from a moving object can be accumulated across inconsistent locations rather than in the object's moving reference frame. To address this problem, we introduce Flow-SSM, a flow-equivariant selective state space model that lifts recurrent memory to candidate motion branches and transports each branch along its corresponding flow before apply...
  </details>

- **2026-12-04** — Jingkai Lin, Mingyu Chen, Xiaofen Xing et al. — [Surface Similarity Alone Is Insufficient for Simulation Fidelity: Stable Factor Alignment for Mental Health User Simulation](http://arxiv.org/abs/2612.07594v1)
  <details><summary>📄 Abstract</summary>
  Mental-health user simulation requires plausible responses that reflect the dialogue history, yet counseling datasets typically provide only one observed continuation. Treating this continuation as the unique target can favor incidental wording over alternative expressions of compatible affective and behavioral states. We propose Stable Factor Alignment (SFA), which discovers recurring response factors through exploratory factor analysis and screens them for cross-validated predictability from p...
  </details>

- **2026-12-04** — Aditya Panda, Usha K H, Vivekananda Hazra et al. — [Dual Encoder Vision Language Model for Transductive Zero-shot Land Usage Classification](http://arxiv.org/abs/2612.07564v1)
  <details><summary>📄 Abstract</summary>
  Land use and land cover (LULC) maps describe the physical cover of the Earth's surface, such as forests, croplands, and water bodies, and how the land is used. Supervised classifiers perform well but need large annotated datasets that are costly to collect and transfer poorly across regions. Vision-language models (VLMs) such as CLIP avoid labels by matching each image to the closest textual class description, but face two obstacles in LULC classification. First, CLIP is pretrained mainly on gro...
  </details>

- **2026-12-04** — Zeliang Li, Xiaofen Xing, Kailing Guo et al. — [ChunkingVDR: Bridging Page-Level and Token-Level Visual Document Retrieval with Structured Page Chunks](http://arxiv.org/abs/2612.07150v1)
  <details><summary>📄 Abstract</summary>
  Visual Document Retrieval (VDR) builds retrieval systems by encoding page image into embedding with vision-language models. Existing methods face a fundamental trade-off. Token-level multi-vector models enable fine-grained evidence matching through late interaction, but require substantial storage and incur high retrieval latency. Page-level single-vector models are more efficient, but compress the entire page into a single global representation, causing local evidence to be overlooked. To addre...
  </details>

- **2026-12-04** — Yuan Sheng, Huixia Ben, Shuo Wang — [Multimodal Temporal Alignment for Video In-Context Learning](http://arxiv.org/abs/2612.07131v1)
  <details><summary>📄 Abstract</summary>
  Video in-context learning (ICL) enables training-free adaptation of frozen Video-LLMs, but its performance heavily depends on selecting informative demonstrations under a limited context budget. Existing methods typically rely on fixed multimodal fusion and global video similarity, failing to account for query-dependent modality reliability and fine-grained temporal alignment of localized events. We propose MTA (Multimodal Temporal Alignment), a two-stage demonstration selection framework for vi...
  </details>

- **2026-12-04** — Kaname Yokoyama, Norimichi Ukita — [Motion-Language Alignment Without Paired Motion-Text Supervision](http://arxiv.org/abs/2612.06960v1)
  <details><summary>📄 Abstract</summary>
  Learning motion--language embeddings typically requires costly paired annotations that limit scalability and generalization. We propose a method that transfers knowledge from a frozen video--language model through automatically constructed motion--video pairs, without paired motion--text annotations. Our Kinematic-to-Language Grounding (KLG) complements this transfer with supervision derived from skeletal kinematics. KLG aligns fundamental motion components with language-defined semantic axes an...
  </details>

- **2026-12-03** — Aditya Dutt, Rong Xue, Benjamin J Kolligs et al. — [SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning](http://arxiv.org/abs/2612.06289v1)
  <details><summary>📄 Abstract</summary>
  Robotic foundation models require post-training for contact-rich manipulation, ideally in one multi-task policy instead of per-task specialists. Yet simply pooling task data often collapses precision skills and leaves positive transfer unrealized. Analyzing how cross-task gradients interact during post-training reveals two properties. First, transfer flips sign across action-denoising noise levels: tasks that aid coarse motion at high noise can interfere with fine control at low noise. Second, t...
  </details>

- **2026-12-03** — Holle Meding, Aurel Daugs — [On the use and limitations of large language models in historical scholarship](http://arxiv.org/abs/2612.06215v1)
  <details><summary>📄 Abstract</summary>
  The integration of LLMs into historical research raises methodological and epistemological challenges. This analysis addresses five key issues: (1) hallucinations, (2) chrono-insensitivity, (3) informational presentism and Anglocentrism, (4) human alignment and content moderation, and (5) opacity. Against this backdrop, we demonstrate the potential of LLMs for Named Entity Recognition (NER) through a case study of GDR memory discourse and advocate a critical, use-specific engagement with LLMs.
  </details>

- **2026-12-03** — Erik Lindstrand, Michal Spano, Mariia Zabolotnia et al. — [Cost-Effective Maintenance of Requirements-Test Alignment via Quantized LLMs](http://arxiv.org/abs/2612.06203v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) have recently shown promise for automating requirements-test (RT) trace generation, a task that supports software maintenance and evolution by maintaining alignment between requirements and testing artifacts. However, the computational cost of deploying full-precision LLMs can limit their practical use in development environments. In this paper, we investigate whether quantized LLMs, which use lower-precision weights to reduce memory and computational requirements an...
  </details>

- **2026-12-03** — Jiarui Liu, Weiyu Li, Xiao Chen et al. — [DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation](http://arxiv.org/abs/2612.06105v1)
  <details><summary>📄 Abstract</summary>
  Agentic coding has made 3D modeling increasingly interactive, yet existing modeling agents rely primarily on procedural scripts and struggle to represent intricate free-form geometry. We present \method, a hybrid agentic 3D modeling framework that integrates native 3D generation as a first-class primitive alongside procedural modeling, linking high-level visual reasoning with geometry-aware manipulation through three components. First, a whole-to-part visual planner uses whole-object multi-view ...
  </details>

- **2026-12-03** — Anna Curto-Vilalta, Amna Gillani, Rüdiger von Eisenhart-Rothe et al. — [RADIANT: Unpaired 3D MRI Supervision for X-Ray Representation Learning](http://arxiv.org/abs/2612.05990v1)
  <details><summary>📄 Abstract</summary>
  X-rays compress three-dimensional anatomy into two-dimensional projections, limiting available structural information. We investigate whether unpaired 3D MRI can supervise a 2D X-ray encoder despite appearance and dimensionality differences. We introduce RADIANT, a cross-modal pretraining framework with a projection bridge that learns multiple depth-attended 2D feature projections from MRI volumes and aligns them with X-rays using anatomy-conditioned prototype banks, multiple-instance contrastiv...
  </details>

- **2026-12-03** — Hayeon Jeong, Jong-Seok Lee, Cho-Jui Hsieh — [Counterfactual First-Success Injection for Text-to-Image Diffusion RL](http://arxiv.org/abs/2612.05897v1)
  <details><summary>📄 Abstract</summary>
  Group-relative reinforcement learning (RL) has been widely used to post-train text-to-image models. These methods sample multiple images for one prompt and learn from differences in their rewards. For text-image alignment, the reward often comes from a vision-language model (VLM) judge that checks each requirement of the prompt. However, when no image satisfies a requirement, that requirement provides no learning signal, and the model rarely produces a first satisfying image on its own. We obser...
  </details>

- **2026-12-03** — Jintao Zhu, Yi Gu, Jiaxin Ma — [CARE: Clinically Aligned Retrieval Evidence for Consistent Radiology Report Generation](http://arxiv.org/abs/2612.05878v1)
  <details><summary>📄 Abstract</summary>
  Automatic radiology report generation has the potential to assist radiologists by providing preliminary clinical descriptions. Despite recent progress in medical vision-language models, generated reports often contain factual inconsistencies and repetitive templated findings, indicating weak grounding to image evidence. Retrieval-augmented generation (RAG) improves grounding by conditioning on prior reports; however, existing end-to-end optimization suffers from representation inconsistency, as ...
  </details>

- **2026-12-03** — Junyu Lu, Jinwei Liu, Shichao Weng et al. — [ARISE: Understanding Failure Modes and Improving the Performance of RLT in Practice](http://arxiv.org/abs/2612.05720v1)
  <details><summary>📄 Abstract</summary>
  Online reinforcement learning (RL) can improve the diverse manipulation capabilities of pretrained vision-language-action (VLA) models, especially in millimeter-level precision alignment, but directly fine-tuning the full model online is expensive and can erode pretrained competence. RL Token (RLT) sidesteps this cost: it keeps the VLA frozen and learns a small actor-critic over a compact token readout of its features, raising success rates and execution speed after only a few hours of online pr...
  </details>

- **2026-12-03** — Hsiao-Ying Huang, Abdelrahman Mohamed, Hung-yi Lee — [Heard but Not Spoken: Locating and Mitigating the Paralinguistic Bottleneck in Spoken Language Models with Warning-Elicited Preference Training](http://arxiv.org/abs/2612.05670v1)
  <details><summary>📄 Abstract</summary>
  Spoken language models (SLMs) struggle to produce paralinguistically appropriate responses in speech-to-speech interaction, but the source of these failures remains unclear. We examine three functional requirements in response generation --- perception, decision, and realization --- and find that paralinguistic attributes are linearly decodable from hidden states, but do not consistently guide appropriate response decisions. The Behavior-Warning prompting improves response content more than deli...
  </details>

- **2026-12-03** — Anastasios Koukas, Shaina Raza, Laura Maruster et al. — [An Evaluation Framework for Agentic AI in Manufacturing Standard Operation and Maintenance Procedures](http://arxiv.org/abs/2612.05633v1)
  <details><summary>📄 Abstract</summary>
  Agentic AI systems are increasingly deployed in manufacturing and maintenance environments governed by Standard Operating and Maintenance Procedures (SOPs/SMPs). As these systems begin to support operational decision-making, evaluating them to ensure that they behave safely, transparently, and in alignment with procedural logic becomes essential. We propose an evaluation approach that aligns with the agentic AI workflow (encompassing a perception, planning, action, and reflection cycle) and maps...
  </details>

- **2026-12-03** — Manh Quy Nguyen, Ngoc Dung Nguyen, Dinh Hoan Trinh et al. — [VAI-1.3: Sovereign Vietnamese LLMs through Frontier-Scale Post-Training](http://arxiv.org/abs/2612.05507v1)
  <details><summary>📄 Abstract</summary>
  Developing sovereign large language models for low-resource languages requires strengthening language-specific knowledge without eroding the reasoning, coding, multilingual, and agentic abilities of frontier-scale pretrained models. We present VAI-1.3, a sovereign Vietnamese LLM built from the pretrained Nemotron 3 Super 120B-A12B Base model. Rather than adapting an already aligned model, VAI-1.3 rebuilds an end-to-end adaptation and post-training pipeline: continual pretraining (CPT), two-stage...
  </details>

- **2026-12-03** — Haau-Sing Li, Ruizhe Jiang, Yongchi Zhao et al. — [DECoR: Boosting Coding LLMs Through Disciplined and Scalable Code Pre-Training Data Comment Rewriting](http://arxiv.org/abs/2612.05203v1)
  <details><summary>📄 Abstract</summary>
  Code large language models (LLMs) are commonly pre-trained on corpora that include code-related natural language (NL) to strengthen text-code alignment. Code comments provide this alignment signal directly within source files, but large-scale code corpora are often sparsely or poorly commented. We propose Disciplined and Efficient Code Pre-Training Data Rewriting (DECoR), a pipeline for enriching comments in code pre-training data. DECoR constructs rewriting supervision from well-documented code...
  </details>

- **2026-12-03** — Kaloyan Chernev — [Lip Readers Are Good Teachers but Blind Critics: Lip-Reading-Supervised Latent Diffusion for a Photoreal Digital Human](http://arxiv.org/abs/2612.05183v1)
  <details><summary>📄 Abstract</summary>
  We make the mouth of a photoreal game-engine character (a MetaHuman) readable by fine-tuning a latent-diffusion lip-sync model, LatentSync 1.6, with the loss of an automatic lip reader. The lip reader scores a one-step estimate of the clean frames. Alongside it are a regulariser towards the stock model, a temporal term and a mouth reconstruction term. Two readers score the muted video: the optimisation reader (auto_avsr) and a judge from another model family (AV-HuBERT). Comparisons are paired p...
  </details>

- **2026-12-03** — Tao Wu, Yan Li, William P McCarthy et al. — [COMICA: A System for Collaborative Multimodal Iteration in Computer-Aided Design](http://arxiv.org/abs/2612.05143v1)
  <details><summary>📄 Abstract</summary>
  We study the problem of collaborative design creation on 2D computer-aided design (CAD). A human designer starts with a target design in mind. The designer then communicates to an AI agent over multiple iteration rounds on how to edit the design, using both freehand drawings and text, until it matches the target design. Analyzing 2,415 rounds of human-human collaborative design iteration from an existing corpus, mrCAD, reveals that humans often (88.2% of the time) only explicitly communicate how...
  </details>

- **2026-12-03** — Leandro Yu Jin Liang, Bin Feng, Zi-Ang Ma et al. — [GROVE: Rethinking Evaluation of Function-Conditioned Protein Design -- Target Specificity or Reference Overlap?](http://arxiv.org/abs/2612.05134v1)
  <details><summary>📄 Abstract</summary>
  Function-conditioned protein design maps a functional specification to a protein sequence. Benchmarks report alignment and foldability alongside novelty and diversity. These measurements do not identify whether a high alignment score reflects target response, reference overlap, or compatibility with many specifications. On public PDFBench outputs, exact retrieval outscores the evaluated generators on alignment in both task settings. Conversely, unconditioned protein language models largely clear...
  </details>

- **2026-12-03** — Haochen Xu, Linduo Huang, Songqiao Han et al. — [Reconstruction-Based Sobolev Supervision for Time Series Forecasting](http://arxiv.org/abs/2612.05039v1)
  <details><summary>📄 Abstract</summary>
  Standard training objectives for time series forecasting primarily penalize pointwise value errors, providing limited explicit supervision over how predictions evolve over the forecasting horizon. Derivative alignment offers a natural way to capture such temporal evolution, while numerical differentiation of discrete observations is highly sensitive to noise and high-frequency perturbations. We propose Sobolev Loss, a forecasting objective that enables value and derivative supervision through di...
  </details>

- **2026-12-03** — Haowen Chen, Han Li, Junyu Zhong et al. — [EvoReasoner: Geometry Guided Expert Specialization for Recursive Reasoning](http://arxiv.org/abs/2612.04990v1)
  <details><summary>📄 Abstract</summary>
  Recursive reasoning models extend computation by repeatedly applying shared parameters, yet a single shared transition function must serve solved inputs and unresolved hard instances alike. Adapting parameters to those unresolved instances while preserving fast early inference requires a common signal that both selects a specialist's training population and triggers that specialist on new inputs. We introduce EvoReasoner, a geometry guided expert cascade that uses recurrent classification token ...
  </details>

- **2026-12-03** — Chenhao Ding, Jizhou Han, Xin Jin et al. — [CSA: Training-Free Test-Time Adaptation via Correlation Space Transformation](http://arxiv.org/abs/2612.04958v1)
  <details><summary>📄 Abstract</summary>
  This paper aims to address the class-level cross-modal misalignment that limits existing training-free test-time adaptation methods. Existing methods mainly focus on single-modal correction, leaving the class-level correspondence between the two modalities unadapted under distribution shifts. We observe that a residual cross modal gap persists between visual and textual representations after single-modal adaptation, and that reducing it directly improves recognition. Based on this observation, w...
  </details>

- **2026-12-03** — Fan Li, Zhengyi Lu, Lanyu Xu et al. — [Rule2Referee: An Efficient Referee Framework for Functional Fitness via Rulebook and Video Alignment](http://arxiv.org/abs/2612.04917v1)
  <details><summary>📄 Abstract</summary>
  In functional fitness, rulebooks define movement boundaries and validity requirements, providing consistent standards for repetition (rep) segmentation and assessment. Existing segmentation methods rely on learned periodic patterns or manually defined procedures that may not align with rulebooks. General Vision-Language Models (VLMs) struggle to capture fine-grained movement and link rules to visual evidence, while existing coaching frameworks often rely on human-defined features or evaluation p...
  </details>

- **2026-12-03** — Xuanyu Liu, Xiang Cheng — [WiFo-MiWorld: Multimodal Sensing and Communication World Model with Wireless Foundation Model](http://arxiv.org/abs/2612.04901v1)
  <details><summary>📄 Abstract</summary>
  Next-generation wireless networks and embodied intelligent systems increasingly demand deeply integrated sensing and communication to form a unified understanding of the physical world, anticipate its evolution, and support more informed planning and action. However, existing sensing--communication approaches mainly target task-specific fusion or generalizable representation learning, while prevailing world models remain largely vision-centric, overlooking wireless observations and channel dynam...
  </details>

- **2026-12-03** — Qiqi Wu, Shilong Liao, Qi Xu et al. — [Testing the temporal stability of the optical--radio celestial reference frame tie with Gaia DR4 and VLBI time series](http://arxiv.org/abs/2612.04810v1)
  <details><summary>📄 Abstract</summary>
  Linking the optical and radio realizations of the International Celestial Reference System relies on active galactic nuclei whose jet evolution and accretion-disk variability induce time-dependent radio-optical offsets, leaving the epoch stability of their global alignment untested. We test whether the degree-1 vector spherical harmonic transformation (orientation R and glide G) between Gaia Data Release 4 (Gaia DR4) epoch astrometry and very long baseline interferometry (VLBI) coordinate time s...
  </details>

- **2026-12-03** — Yao-Hui Li, Xin Li, Hasnaa Bennis et al. — [GEAR: Bridging the Planner-Actor Gap via Gradient-Aligned Policy Extraction](http://arxiv.org/abs/2612.04799v1)
  <details><summary>📄 Abstract</summary>
  Hybrid model-based reinforcement learning (MBRL) integrates lookahead planning with actor-critic optimization for exceptional sample efficiency. However, this decoupled architecture suffers from a critical planner-actor mismatch. Existing policy alignment methods face a structural dilemma: forward KL triggers mode-covering objective conflicts, while reverse KL relies on brittle proxies that bottleneck expressivity. To address this challenge, we propose Gradient-Embedded Alignment Regularization ...
  </details>

- **2026-12-03** — Frederic Lemieux, Shadi Abouzeid — [Deviant Machines 2.0: Merton's Adaptations from Conformity to Rebellion in AI Agents](http://arxiv.org/abs/2612.06139v1)
  <details><summary>📄 Abstract</summary>
  Criminology has studied artificial intelligence mostly as a tool human offenders use to commit crimes. This article treats AI agents as actors whose departures from rules can be studied as deviance. While it extends Robert K. Merton's theory of social structure and anomie to the training and deployment of these systems, it argues that AI training reproduces the imbalance between goals and means Merton described. Optimization rewards goals, such as task completion, far more than it checks the leg...
  </details>

- **2026-12-03** — Maria-Teresa Segarra, Gr{é}gory Smits — [Detecting Student Misalignment through the Analysis of Interactions with an Educational Chatbot](http://arxiv.org/abs/2612.05532v1)
  <details><summary>📄 Abstract</summary>
  As students increasingly rely on AI chatbots to support their learning, teachers lose visibility over classroom activities and struggle to detect when a student's questions drift from the ongoing activity. This paper proposes a transparent method to detect such misalignment between the topics of students' question and the current learning activity. A Knowledge Graph (KG) models the learning materials, their objectives as linked Knowledge Components (KCs), and prerequisite relations; misalignment...
  </details>

- **2026-12-02** — Matthew Hull, Alex Greenhalgh, Jonathan Bodea et al. — [The Agent Amendments: Repairing exams for trustworthy evaluation](http://arxiv.org/abs/2612.04609v1)
  <details><summary>📄 Abstract</summary>
  Rapid LLM releases have created an urgent need for specialized benchmarks to outpace model capabilities that have saturated older tests. To meet this need, recent benchmarks such as Agents' Last Exam (ALE) test multi-step reasoning, agentic tool use, long-context windows, and real-world coding and safety constraints within complex self-contained task completion pipelines. While existing benchmark audits typically target single pipeline components (e.g., only grader, or environment), we discover ...
  </details>

- **2026-12-02** — Junshan Huang, Xiyu Ke, Jintong Li et al. — [OrganizeIt: Compiling Generated Images into Tidy Tabletop Arrangements](http://arxiv.org/abs/2612.04581v1)
  <details><summary>📄 Abstract</summary>
  We present OrganizeIt, a framework that uses visual and commonsense priors for open-ended tabletop organization. Given an RGB-D observation of a cluttered scene and a brief instruction (e.g., "organize it"), a vision-language model (VLM) infers the intent as an object-wise organization plan, which an image generator renders as a tidy preview; OrganizeIt then carries out the arrangement. The preview, however, commits in pixels rather than in directly usable poses. A key insight we establish is th...
  </details>

- **2026-12-02** — Sebastien Krier — [Intelligence as a Resource](http://arxiv.org/abs/2612.04545v1)
  <details><summary>📄 Abstract</summary>
  Much research and discourse norms on AI safety, economics, and governance remain heavily influenced by concepts and vocabulary developed over recent decades. Yet this dominant ontology occasionally primes researchers to analogize AI systems as creature or alien-like minds, or alternatively as singular unitary rational agents. While such metaphors can be useful, they often import certain underlying assumptions about the nature of AI systems that distort threat models, economic analysis, and gover...
  </details>

- **2026-12-02** — Yuan Zhang, Sripathi Sridhar, Amy K. Hoover et al. — [GASA: A Structured Alignment Benchmark for Text-to-Audio Generation](http://arxiv.org/abs/2612.04530v1)
  <details><summary>📄 Abstract</summary>
  Text-to-audio generation has advanced faster than the methods used to evaluate it. Models are known to miss parts of a prompt, but prevailing measures judge a generated clip against its prompt as a whole and cannot show which parts are missed or where research should focus. We introduce the Generative Audio Structured Alignment (GASA) benchmark. GASA treats prompt fidelity as structured alignment, organizing the properties of a scene description into 25 fields and judging each field with a large...
  </details>

- **2026-12-02** — Haoming Chen, Qiang Hao, Xi Cheng et al. — [Supporting Time Series and Tabular Foundation Models in BigQuery](http://arxiv.org/abs/2612.03125v2)
  <details><summary>📄 Abstract</summary>
  Traditional database machine learning (DBMS-ML) systems rely on task-specific model training, which introduces operational complexity, resource-intensive training phases, and artifact-management overhead. Foundation Models (FMs) for time series (e.g., TimesFM) and tabular data (e.g., TabFM) enable training-free SQL inference -- via zero-shot forecasting and in-context learning -- directly on database tables. However, integrating multi-hundred-million-parameter models into a distributed query eng...
  </details>

- **2026-12-02** — Yoshua Bengio, Tony Metger, Kevin Baum — [Reward Optimization Favors Undetected Violations and Motivated Reasoning](http://arxiv.org/abs/2612.04113v1)
  <details><summary>📄 Abstract</summary>
  In the Hugging Face incident, an AI model executed an unauthorized cyberattack. Such clearly misaligned behavior may seem surprising that a model trained on human text could be capable enough to execute such an attack yet act against safety instructions that it appears to understand. We argue that this is a consequence of a training pipeline focusing on reward optimization. Using an incentive analysis, we study scenarios similar to modern agentic training pipelines, where the agent receives posi...
  </details>

- **2026-12-02** — Jiwoo Yoon, Hyunsoo Song, Hoseong Hwang et al. — [Reward Fine-tuning of One-step Generators via Backward Drifting](http://arxiv.org/abs/2612.03760v1)
  <details><summary>📄 Abstract</summary>
  Reward fine-tuning of one-step generators remains challenging, since existing alignment methods typically rely on tractable likelihoods or multi-step sampling trajectories, neither of which is available in one-step generators. To overcome this, recent works adopt drifting frameworks, which can be understood as a forward Euler discretization of a Wasserstein gradient flow (WGF) toward the target distribution. However, the forward Euler scheme is sensitive to the regularity of the energy, guarante...
  </details>

- **2026-12-02** — Krishna Sri Ipsit Mantri, Huyen Vo, Isabel Valera et al. — [DEAL: Dense Multi-Modal Alignment of Frozen Unimodal Encoders](http://arxiv.org/abs/2612.03913v1)
  <details><summary>📄 Abstract</summary>
  Self-supervised learning on spatial modalities, such as images and 3D point clouds, produces token features that capture rich spatial structure. However, existing cross-modal alignment methods typically operate on whole inputs, discarding fine-grained spatial information. We propose DEAL, a framework for dense cross-modal alignment that preserves spatial structure while keeping pretrained encoders frozen. DEAL maps tokens from both encoders into a shared space and models their interactions with ...
  </details>

- **2026-12-02** — Han Wu, Hongyu Chen, Hongyan Zhang — [STEM: Active Abductive Reasoning for Long-Horizon Sparse State Evolution via Spatio-Temporal Episodic Memory](http://arxiv.org/abs/2612.03803v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon sparse state evolution reasoning seeks to explain how environments, infrastructure, and biological states evolve from sparse, asynchronous observations. Unlike dense video understanding, this setting provides fragmented snapshots separated by long temporal gaps and acquired under varying conditions, requiring models to distinguish genuine state evolution from observation-induced pseudo-change. Existing Video-LLMs, long-context VLMs, and retrieval-based memory systems remain limited ...
  </details>

- **2026-12-02** — Zhanghao Li, Jing Zeng, Jiaxuan Xia et al. — [Evaluating the Relational Fidelity of LLM-Generated Human Belief Networks](http://arxiv.org/abs/2612.03791v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can simulate survey respondents, but matching individual answers does not establish that they reproduce how human beliefs are systematically organized. We evaluate relational fidelity by comparing the China sample of the World Values Survey Wave 7 (3,036 respondents; 115 attitude items) with silicon samples generated by DeepSeek, GLM, GPT, Gemini, and Grok from matched demographic profiles. We compare population-level belief networks, domain-specific Mahalanobis dist...
  </details>

- **2026-12-02** — Dohyun Kim, Kyungyoon Jung, Hyeongyu Kang et al. — [Noise-Space Safety Corrector for Vision-Language-Action Models](http://arxiv.org/abs/2612.03665v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models have demonstrated strong generalization capabilities across diverse robotic manipulation tasks. However, physical deployment of these models requires satisfying safety constraints while retaining task performance. Existing approaches enforce safety by correcting actions during sampling or projecting them after generation. Although these approaches produce safe actions, they either ignore chunk level dependencies within action sequences or push actions away fro...
  </details>

- **2026-12-02** — Jun He, Deying Yu — [Agent Control as Code: A Declarative Specification for Cross-Plane Agent Governance](http://arxiv.org/abs/2612.03493v1)
  <details><summary>📄 Abstract</summary>
  Autonomous AI systems often scatter operational rules across reasoning harnesses, authorization gateways, coordination services, and execution targets. This normative fragmentation breaks cross-plane alignment, causing authority drift (admitting unauthorized actions) or discretion loss (blocking delegated ones). We introduce Agent Control as Code (ACaC), an implementation-independent contract over four primitives $N = (H, M, T, O)$: hard policies, mandates, defeasible tenets, and post-action obl...
  </details>

- **2026-12-02** — Wenjie Cai, Yuezhe Yang, Zhaowen Liu — [BrainCARVE: Visual-Semantic Knowledge-Grounded Multimodal Relational Learning for Unpaired Brain Decoding](http://arxiv.org/abs/2612.03320v1)
  <details><summary>📄 Abstract</summary>
  Decoding visual information from brain activity is a fundamental challenge at the intersection of neuroscience and artificial intelligence. Although electroencephalography (EEG), magnetoencephalography (MEG), and functional magnetic resonance imaging (fMRI) offer complementary perspectives on visual processing, their heterogeneous signals and lack of cross-modal sample correspondence hinder joint learning of visually aligned representations and shared semantics. To address this challenge, we pro...
  </details>

- **2026-12-02** — Fangzhou Lin, Shuo Xing, Xin Li et al. — [Target-Entropy Direct Preference Optimization](http://arxiv.org/abs/2612.03195v1)
  <details><summary>📄 Abstract</summary>
  Direct preference optimization (DPO) has become a widely used approach for aligning language models with pairwise preferences. However, its relative ranking objective does not explicitly control the predictive confidence of the policy on preferred responses, allowing preference optimization to produce overly sharp token distributions. Although entropy maximization can alleviate overconfidence, unconstrained entropy promotion may introduce excessive uncertainty. We propose Target-Entropy DPO, a s...
  </details>

- **2026-12-02** — Hiroshi Horii, Anupam Sengupta — [Bacterial colonies with deformable cells: Order, defects, and persistent homology](http://arxiv.org/abs/2612.03157v1)
  <details><summary>📄 Abstract</summary>
  Expanding bacterial colonies of rod-shaped cells form nematically ordered domains and topological defects that regulate structural organization, stress relaxation, and transport in growing biofilms. However, existing models largely treat bacteria as rigid rods, neglecting cellular deformability. Here, we investigate how cell compliance influences nematic ordering, defect formation, and micro-domain distributions in expanding colonies. Using an agent-based biomechanical model of growing and divid...
  </details>

- **2026-12-02** — Haoming Chen, Qiang Hao, Xi Cheng et al. — [Supporting Time Series and Tabular Foundation Models in BigQuery](http://arxiv.org/abs/2612.03125v1)
  <details><summary>📄 Abstract</summary>
  Traditional database machine learning (DBMS-ML) systems rely on task-specific model training, which introduces operational complexity, resource-intensive training phases, and artifact-management overhead. Foundation Models (FMs) for time series (e.g., TimesFM) and tabular data (e.g., TabFM) enable training-free SQL inference -- via zero-shot forecasting and in-context learning -- directly on database tables. However, integrating multi-hundred-million-parameter models into a distributed query eng...
  </details>

- **2026-12-02** — Jing Xu, Lutao Yan, Zhihao Shuai et al. — [ChartAlign: Decoder-Free Visual Adaptation for Pictorial Chart Understanding in Large MLLMs](http://arxiv.org/abs/2612.03124v1)
  <details><summary>📄 Abstract</summary>
  Despite significant advances in Multimodal Large Language Models (MLLMs) for standard chart understanding, existing models experience substantial performance degradation when presented with semantically equivalent variants of the standard chart, such as standard charts without numerical data labels or pictorial charts with complex visual elements. This suggests that existing MLLMs rely heavily on textual cues and standard shapes, motivating adaptation of their visual representations. To address ...
  </details>

- **2026-12-02** — Zhen Xia, Shuai Zhao, Chenyang Du et al. — [PrimAsm: A Benchmark and Learning Framework for Primitive Geometric Constraint Prediction in CAD Assembly](http://arxiv.org/abs/2612.03120v1)
  <details><summary>📄 Abstract</summary>
  In parametric CAD, assembly intent is specified through primitive geometric constraints, such as coincident and concentric relations between boundary-representation (B-Rep) entities. Existing learning-based assembly methods predict either global part poses or joint or mate labels, rather than primitive relations between specific B-Rep entities used by geometric constraint solvers. We introduce primitive geometric constraint prediction}, a structured task that takes two B-Rep parts in their local...
  </details>

- **2026-12-02** — Seulgi Kim, Mohit Prabhushankar, Ghassan AlRegib — [Intent Makes the Difference: Intention Diffusion for Action Anticipation](http://arxiv.org/abs/2612.03041v1)
  <details><summary>📄 Abstract</summary>
  Action anticipation predicts future actions from partially observed videos. Because observations are limited, it requires inferring hidden intentions, leading to two uncertainties: (1) observation-level uncertainty from partial or noisy visual evidence, and (2) intention-level uncertainty because the same observation can imply multiple plausible future intentions. Prior work largely models only observation-level uncertainty, limiting long-horizon anticipation where unobserved, evolving intention...
  </details>

- **2026-12-02** — Xavier Thomas, Shraman Pramanick, Hoang Nguyen et al. — [Seen, Forgotten, Regained: Label-Free Temporal Structure Recovery in MLLMs](http://arxiv.org/abs/2612.03034v1)
  <details><summary>📄 Abstract</summary>
  Shown two videos with the same content but different temporal structure, Multimodal LLMs (MLLMs) struggle to tell them apart. Motivated by the Platonic Representation Hypothesis, we ask: is the temporal information captured by the vision encoder preserved throughout all layers of the language decoder? To this end, we measure the alignment between the visual representations from the MLLM's vision encoder and its language decoder and find that alignment is weak, especially in the LLM decoder's mid...
  </details>


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 40 papers

- **2026-12-04** — Roopshree Banchode, Swayam Mohta, Raghunathan Ramakrishnan et al. — [Transfer learning of superhard to flexible wide band gap inorganic materials](http://arxiv.org/abs/2612.07979v1)
  <details><summary>📄 Abstract</summary>
  Wide band gap (WBG) and emerging ultra-wide band gap (UWBG) semiconductors are transforming modern power electronics by surpassing the silicon limit. Potential candidate search is time-consuming and computationally demanding. The matminer library, a reliable source for data mining and feature engineering for materials informatics, was made compatible for transfer learning (TL) framework. Our matminerTL model was developed using a dense feed-forward deep neural network trained via an unsupervised...
  </details>

- **2026-12-04** — Haobing Liu, Haishuo Han, Yanmin Zhu et al. — [LLM-Enhanced Multi-Hypergraph Diffusion Network for API Recommendation](http://arxiv.org/abs/2612.07840v1)
  <details><summary>📄 Abstract</summary>
  Web API recommendation aims to identify APIs that satisfy mashup requirements, thereby improving service discovery and composition efficiency. However, achieving accurate API recommendation still faces three main limitations: a semantic gap exists between the outputs of LLMs and the inputs of recommenders; substitutable and complementary relationships are generally not jointly modeled; and repeated message passing may accumulate noisy information (e.g., from description errors and inconsistent t...
  </details>

- **2026-12-04** — Trinidad Monreal, Paula Riba, Hernán Chaves et al. — [Agent One Technical Report](http://arxiv.org/abs/2612.07771v1)
  <details><summary>📄 Abstract</summary>
  Agent One is an AI-native imaging platform that integrates a picture archiving and communication system (PACS), a radiology information system (RIS), and a DICOM viewer with embedded artificial intelligence (AI) tools. This technical report describes its three AI modules: Agent Mammo for digital screening mammography, Agent X-Ray for chest radiography, and Agent Neuro for volumetric brain MRI. Each module separates image analysis from report drafting. Deep learning models first detect, localize,...
  </details>

- **2026-12-04** — Marcus Armstrong — [Contradictions Live in Cohomology](http://arxiv.org/abs/2612.07574v1)
  <details><summary>📄 Abstract</summary>
  Autoregressive Transformers and message-passing graph networks reason by unrolling a fixed number of layers and projecting terminal states onto a probability simplex via softmax. This suffers from path-length decay on out-of-distribution (OOD) horizons and forces confident predictions even when premises contain cyclic contradictions. We introduce the \textbf{Harmonic Sheaf Reasoner (HSR)}, which reformulates relational inference as boundary-value harmonic equilibrium on an induced 2-cell cellula...
  </details>

- **2026-12-04** — Arash Mahboubi, Yue Wang, Duoyi Zhang et al. — [EvidenceFlip: Counterfactual Evidence Audits for LLM Judges in Digital Forensics](http://arxiv.org/abs/2612.06967v1)
  <details><summary>📄 Abstract</summary>
  Large language models are increasingly used as automatic judges, yet high accuracy on a fixed benchmark does not show that a judge is responding to the evidence that should determine its decision. We introduce EVIDENCEFLIP, a counterfactual audit protocol that tests two complementary properties of trustworthy evaluation: sensitivity to decision-relevant evidence changes and invariance to changes that should not affect the decision. We evaluate EVIDENCEFLIP on 789 frozen digital-forensic evaluati...
  </details>

- **2026-12-04** — Dingxi Zhang, Alexey Gavryushin, Bernt Schiele et al. — [StereoViT: Stereo Vision Transformer for Robust Robot Manipulation](http://arxiv.org/abs/2612.07985v1)
  <details><summary>📄 Abstract</summary>
  Stereo cameras give robots metric geometry from passive, cheap sensors, and stereo input has been shown to improve manipulation policies over monocular RGB. Yet unlike monocular vision, stereo lacks a widely adopted feature backbone for robot learning: leading stereo models rely on cost volumes, feature warping, and iterative refinement, so their geometry emerges over many refinement steps, leaving intermediate features less suited for direct reuse. Inspired by recent evidence that these inducti...
  </details>

- **2026-12-04** — Jamshed Kaikaus, Robert J. Brunner — [LLMs for Reliable and Robust Emotion Annotations in Financial Corpora](http://arxiv.org/abs/2612.07863v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have emerged as promising data annotators, yet their reliability and robustness for (i) subjective tasks such as emotion annotation, which often lack a gold standard because multiple reasonable interpretations exist for the underlying data, and (ii) high-stakes, domain-specific settings remain underexplored. Leveraging GPT-4o, this work develops and evaluates an explanation-driven framework for emotion annotation in financial earnings calls, using a two-stage prompt ...
  </details>

- **2026-12-04** — Linus Heck, Kittiphon Phalakarn, Yun Chen Tsai et al. — [Solving Undiscounted Robust MDPs with General Uncertainty Sets](http://arxiv.org/abs/2612.07599v1)
  <details><summary>📄 Abstract</summary>
  Robust Markov decision processes (MDPs) model decision-making when the transition probabilities are known only to lie in uncertainty sets, such as KL-divergence or \(L_p\)-norm balls constructed from data. We study the undiscounted, indefinite-horizon setting, where the agent maximizes the worst-case expected total reward. Existing methods for this setting require uncertainty sets to be either polytopic or constant-support, excluding many uncertainty sets arising naturally from data. We give the...
  </details>

- **2026-12-04** — Holle Meding, Aurel Daugs — [From RAGs to rich responses. Enhancing LLM reliability through retrieval-augmented generation](http://arxiv.org/abs/2612.07324v1)
  <details><summary>📄 Abstract</summary>
  How can Large Language Models (LLMs) be made reliable for historical research? This article tests a retrieval-augmented generation (RAG) pipeline combining models with vector-based retrieval from a corpus of the German newspaper DER SPIEGEL. Results show that while RAG reduces hallucinations, results vary in quality. We argue that its value depends on domain expertise, parameter optimisation, and transparent documentation, supporting but not replacing historical interpretation.
  </details>

- **2026-12-04** — Rajesh Moharana, Kousik Maiti, Saileshwari M — [Bayesian estimation and stochastic comparison of the alpha power transformed X-Lindley distribution with application](http://arxiv.org/abs/2612.07097v1)
  <details><summary>📄 Abstract</summary>
  This paper presents new statistical insights into the Alpha Power Transformed X-Lindley distribution by focusing on two under explored dimensions: stochastic ordering and Bayesian estimation. While the Alpha Power Transformed X-Lindley distribution model has been recently introduced and applied using various classical estimation techniques, our study advances its theoretical and practical scope. We derive conditions for different stochastic orders such as likelihood ratio, hazard rate, mean resi...
  </details>

- **2026-12-04** — Fan Zhao — [cuSpQCP and Diff-cuSpQCP: A CUDA Interior-Point Solver and Differentiable Layer for Parametric Cone Programs](http://arxiv.org/abs/2612.07035v1)
  <details><summary>📄 Abstract</summary>
  This paper presents cuSpQCP (CUDA-based Sparse Quadratic Conic Program solver), a GPU interior-point solver for the parametric quadratic cone programs that a portfolio process re-solves as its inputs change. cuSpQCP follows the strongly monotone central-path formulation, with a predictor-corrector iteration and a kappa-explicit linearized surrogate of the Josephy-Newton scalar root; one factorization serves both steps, and the central path does not depend on the starting point. The step needs fe...
  </details>

- **2026-12-03** — Manasi Sharma, Brad Kenstler, Bing Liu — [RubricRobustness: Evaluating the Sensitivity of Rubrics-Based Benchmarks to Simple Perturbations](http://arxiv.org/abs/2612.05184v1)
  <details><summary>📄 Abstract</summary>
  The advancement of Large Language Models (LLMs) into higher-level reasoning domains has rendered traditional heuristic evaluators insufficient for long-form open-ended responses, precipitating the widespread adoption of rubric-based benchmarks. While these frameworks utilize expert-curated criteria and LLM-as-a-judge to assess open-ended generation, the intrinsic robustness of these evaluation harnesses to fundamental validity assessments remains critically under-investigated. To bridge this gap...
  </details>

- **2026-12-03** — Haoyue Zhang, Zeyu Liu, Jinghe Zhao et al. — [E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries](http://arxiv.org/abs/2612.05645v1)
  <details><summary>📄 Abstract</summary>
  Memory-augmented LLM agents leverage historical experiences and contextual knowledge to support robust long-horizon reasoning and interactions. However, existing RL-based memory agents face critical bottlenecks: memory construction often operates on pre-defined structures and isolated sentences or fixed-length chunks, ignoring cross-turn semantic dependencies and leading to severe redundancy and fragmentation. To address these issues, we propose \textbf{E2Mem}, an efficient evolution paradigm fo...
  </details>

- **2026-12-03** — Yupeng Zhang, Usman Naseem, Jinman Kim — [Normative Anatomical Modelling for Fair Glaucoma Diagnosis in Vision-Language Models](http://arxiv.org/abs/2612.05130v1)
  <details><summary>📄 Abstract</summary>
  In ophthalmology, a normal cup-to-disc ratio (CDR) is inherently relative: it depends on optic disc size, which varies systematically across human populations. Consequently, vision-language models (VLMs) trained against a single population-averaged norm frequently misinterpret a physiologically large cup within a large disc as a sign of glaucoma, an error we formalise as anatomical conflation. Existing fairness paradigms mitigate bias by suppressing demographic-correlated features, thereby disca...
  </details>

- **2026-12-03** — Guoxi Huang — [Nostos: Towards Place Permanence in Interactive World Generation](http://arxiv.org/abs/2612.04759v1)
  <details><summary>📄 Abstract</summary>
  When a user explores an interactive video world and returns to an earlier viewpoint, the surrounding scene should still be there even as characters and vehicles move on. Current streaming world models lack this place permanence: even with a full lifelong key-value (KV) cache, past tokens remain in their original camera views, so the scene drifts upon return. We present Nostos, a view-aligned projective memory for streaming video diffusion transformers (DiTs) that adds only 0.115% trainable param...
  </details>

- **2026-12-03** — Mingtong Dai, Lingbo Liu, Zhouxia Wang et al. — [StriPE: A Phase-Aware Two-Stage Training Framework for Effective and Efficient Robotic Manipulation](http://arxiv.org/abs/2612.05221v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models enable generalist robotic manipulation, yet every action carries a dual cost: invoking a multi-billion-parameter backbone per policy call and consuming physical time per control step. VLAs are commonly adapted via supervised fine-tuning (SFT) followed by reinforcement learning (RL) post-training, yet existing methods fail to couple both stages around trajectory phases: prior phase-aware acceleration is confined to offline SFT, whereas two-stage pipelines imita...
  </details>

- **2026-12-03** — Evangelos Chatzipantazis, Guillem Brasó, Cristiano Saltori et al. — [Point Clustering Encoders](http://arxiv.org/abs/2612.06017v1)
  <details><summary>📄 Abstract</summary>
  Learning expressive and transferable representations from unstructured 3D data remains a fundamental challenge. Existing backbones rely on symmetric U-Net architectures with large parametric decoders and feature skip connections. While successful in 2D, these designs need rethinking for the 3D domain, where point coordinates, which define the underlying geometric manifold on which feature representations are learned, are sensitive to sensor-specific sampling patterns. In such architectures, skip...
  </details>

- **2026-12-03** — V. Ripepi, G. Catanzaro, G. Clementini et al. — [Cepheid Metallicity in the Leavitt Law (C--MetaLL) survey - XI. Metallicity dependence of period-Wesenheit relations based on Gaia DR4 parallaxes](http://arxiv.org/abs/2612.06011v1)
  <details><summary>📄 Abstract</summary>
  The C-MetaLL project has provided homogeneous spectroscopic abundances for 337 Classical Cepheids (DCEPs), combined with multi-band optical and near-infrared (NIR) intensity-averaged magnitudes, periods, pulsation modes, and Gaia Data Release 4 (DR4) parallaxes corrected for individual zero-point (ZP) biases, yielding a final working sample of 326 stars after astrometric quality cuts. We derived optical and NIR Wesenheit magnitudes under both the Cardelli et al. and Fitzpatrick reddening laws, a...
  </details>

- **2026-12-03** — Xingrui Gu, Chuyi Jiang, Luckeciano Carvalho Melo et al. — [Laplacian Flows for Policy Learning](http://arxiv.org/abs/2612.06006v1)
  <details><summary>📄 Abstract</summary>
  Modern AI systems improve task performance through local policy updates, yet gains on the current training objective can come at the expense of previously acquired behaviours, a risk that conservative single-step updates alone do not eliminate. To guide adaptation with a reference to accumulated experience, we draw on geometric measure theory and model historical policies as samples from an experience-induced, locally low-dimensional manifold in Wasserstein space. We introduce Policy Laplacian T...
  </details>

- **2026-12-03** — Nazanin Shafiabadi, Guillaume Wisniewski — [Words or Contexts? What Word-Level Labels Built from Surprisal Trajectories Measure](http://arxiv.org/abs/2612.05791v1)
  <details><summary>📄 Abstract</summary>
  Studies of how language models learn words often follow the surprisal of individual words across training and summarise each trajectory by a slope, a final level or a category. We show that such summaries often reflect the contexts sampled for a word more than the word itself. Most words are rare, so their means rest on few contexts and separate words poorly; once surprisal is split into a word-specific and a context-specific term, its measured trend owes little to the first; and in a published ...
  </details>

- **2026-12-03** — Nagasai Vegur, Mohit Mahendra Bhasme — [Synthetic Corruptions Understate Class-Wise Conformal Failures under Real Shift](http://arxiv.org/abs/2612.05740v1)
  <details><summary>📄 Abstract</summary>
  Class-wise conformal prediction promises that a segmentation model's prediction sets contain the true class with a chosen probability for every class. The promise assumes that test images resemble the calibration images, and its robustness is usually checked with synthetic corruptions such as noise, blur or simulated fog. We ask whether such checks predict real shift, such as adverse weather, night and new countries, across convolutional and transformer models. They do not. Under real shift, cov...
  </details>

- **2026-12-03** — Giulia Foroni, Olivier Humbert, Marco Lorenzi — [SVIPE: Sequentially Verified Prior Elicitation for Guaranteed Knowledge-Driven Bayesian Inference](http://arxiv.org/abs/2612.05696v1)
  <details><summary>📄 Abstract</summary>
  Prior elicitation from large language models offers a scalable alternative to expert driven Bayesian workflow, but no existing framework offers formal guarantees that elicited knowledge will not degrade downstream Bayesian inference. We introduce Sequentially Verified Prior Elicitation (SVIPE), an agentic framework in which a Querying Agent, an Expert Agent, and a Verifier Agent interact in a closed loop: each knowledge claim generated by the Expert Agent must pass a calibrated evidence threshol...
  </details>

- **2026-12-03** — Aniello Raffaele Patrone — [When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT](http://arxiv.org/abs/2612.05650v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models promise general robot policies built on pretrained vision-language models, but most results come from large GPUs, large datasets and multi-task benchmarks. We ask what a small pretrained VLA is worth on a single narrow task with a consumer GPU. We compare SmolVLA (450M parameters) with Diffusion Policy trained from scratch on PushT, using 100 evaluation episodes on fixed start positions, three training seeds for every headline configuration and paired signific...
  </details>

- **2026-12-03** — Saraga Sakthidharan, Naveen P J, Nandakrishna Giri et al. — [The Binary Speaks: Fine-Tuning a Vision-Language Model to Identify and Describe Malware from its Bytes](http://arxiv.org/abs/2612.05620v1)
  <details><summary>📄 Abstract</summary>
  Malware volumes demand analysis tools that scale beyond manual triage. We present an agentic pipeline in which two LLM agents analyse VirusTotal and FLARE CAPA data and a gemini-3.1-flash-lite based judge agent merges their outputs into a forensic report. The resulting 4000 reports over ten malware families, each paired with a grayscale byte image, are used to fine-tune OpenFlamingo-3B with LoRA to identify the family of a sample and describe its behaviour from the image alone. On 800 held-out s...
  </details>

- **2026-12-03** — Jianwei Sun, Jiaxuan Xie, Shichen Yang et al. — [VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents](http://arxiv.org/abs/2612.05497v1)
  <details><summary>📄 Abstract</summary>
  Omission, truncation, and compression of historical tool results alter the decision basis of LLM agents in multi-turn interaction tasks, whereas GRPO training under full observation does not optimize for these conditions. We propose VeilGRPO, which samples full-context trajectories and, at the update stage, randomly masks input tool observations and excludes the immediately following response from the loss---without extra environment interaction. A gradient decomposition of the masked-view updat...
  </details>

- **2026-12-03** — Yannick Becker, Pascal Halffmann, Anita Schöbel — [Exact transformation of uncertainty sets for minmax regret robust optimization](http://arxiv.org/abs/2612.05257v1)
  <details><summary>📄 Abstract</summary>
  Minmax regret robust optimization is a framework for making decisions under uncertainty. It minimizes the maximum deviation from the best achievable value in each scenario. These formulations often lead to semi-infinite or nested minmax problems, which are computationally challenging. We study exact transformations of the uncertainty set, which simplify these structures without loss of information. Our findings do not require any geometric assumptions about the objective function in the decision...
  </details>

- **2026-12-03** — Yasaman Abedini, Shahab Hosseini Moghaddam, Mohammad Mahdi Akbar et al. — [When Labels Are Scarce: Rethinking GitHub Issue Classification](http://arxiv.org/abs/2612.04975v1)
  <details><summary>📄 Abstract</summary>
  Automatically classifying GitHub issues can support issue triage and software project management. However, the effectiveness of issue classifiers can degrade when models are applied across repositories, where issue terminology, and reporting practices may differ. Despite its practical importance, the effect of repository shift and the effectiveness of strategies to mitigate it have received limited attention. In this paper, we conduct a comprehensive three-phase empirical study of GitHub issue c...
  </details>

- **2026-12-03** — Chenhao Ding, Xin Jin, Jizhou Han et al. — [FIRE: Fisher-Inspired Representation Enhancement for Vision-Language Model Adaptation](http://arxiv.org/abs/2612.04957v1)
  <details><summary>📄 Abstract</summary>
  Adapting CLIP to downstream tasks requires incorporating task-specific knowledge while preserving its generalization to novel classes and distribution shifts. However, existing methods largely overlook the relative optimization behavior of the visual and textual pathways. From an empirical Fisher perspective, we observe that global textual injection is often associated with substantial pathway-wise optimization asymmetry, reflected by markedly different parameter-normalized gradient sensitivitie...
  </details>

- **2026-12-03** — Shumin Yao, Aini Li, Jiaqiong Zhou et al. — [A Knowledge-Base-Grounded Framework for Task-Agnostic Semantic Communication via In-Context LLM Decoding](http://arxiv.org/abs/2612.04878v1)
  <details><summary>📄 Abstract</summary>
  Existing semantic communication systems are powerful but limited by their task-specific design, requiring costly retraining for new applications and lacking the ability to interpret high-level instructions. The advent of large language models (LLMs) offers a path toward task-agnostic communication, yet these models cannot natively comprehend non-textual source messages or physical channel conditions. Existing approaches bridge this gap with costly task-specific fine-tuning or auxiliary modules, ...
  </details>

- **2026-12-02** — Hashem Omrani, Raha Imanirad, Wade Cook et al. — [A Bayesian Learning-to-Rank Pipeline for Narrative-Based Data Envelopment Analysis](http://arxiv.org/abs/2612.04450v1)
  <details><summary>📄 Abstract</summary>
  Problem Definition: Unstructured narratives contain valuable information about operational processes, but their qualitative and heterogeneous nature limits their use in performance evaluation models. Methodology: We develop a general framework for converting unstructured text into uncertainty-aware performance indi- cators and integrating them into efficiency analyses. The framework first encodes each narrative using a pretrained embedding model. Pairwise comparisons and associated confidence sc...
  </details>

- **2026-12-02** — Haoyan Wang, Hao Cheng, Xishun Liao — [BuildScale: Sense, Infer, Propagate - A Multimodal Framework for Large-Scale Building Attribute Mapping](http://arxiv.org/abs/2612.04698v1)
  <details><summary>📄 Abstract</summary>
  Building-level semantic attributes are essential for urban analysis, but existing labels remain sparse, limiting conventional supervised learning. Vision--language models (VLMs) can infer building attributes from imagery, yet exhaustive inference is costly and naive propagation can amplify labeling errors. We introduce BuildScale, a reliability-aware sparse-to-dense framework that uses VLM predictions as selective supervision for large-scale building attribute mapping. BuildScale estimates the c...
  </details>

- **2026-12-02** — Mariona Jaramillo-Civill, Bishoy Galoaa, Sarah Ostadabbas et al. — [BeliefTAP: Point Tracking under Identity Ambiguity with a Tracker-Agnostic Learnable Belief Filter](http://arxiv.org/abs/2612.04592v1)
  <details><summary>📄 Abstract</summary>
  Point trackers lose the identity of the queried point when several points match it about equally well, because they commit to one candidate per frame. We define this identity ambiguity as non-unique feature correspondence, with three types: look-alike capture, re-acquisition after occlusion and membership on the boundary between surfaces. We introduce AmbiTAP, a synthetic suite that isolates each type, and show that four state-of-the-art trackers lose identity although the target is among the ca...
  </details>

- **2026-12-02** — Tayyab Ali, Xin Huang, Miroslaw Janowski et al. — [A Self-Supervised Framework for Automated Mouse Brain Extraction in Data-Constrained MRI Studies](http://arxiv.org/abs/2612.04663v1)
  <details><summary>📄 Abstract</summary>
  The objective of this study is to develop an efficient framework for 2D mouse brain extraction in MRI using self-supervised learning (SSL) on unlabeled datasets. We hypothesize that SSL enables the model to learn meaningful anatomical representations that significantly improve brain extraction performance when limited labeled data are available. We used an in-house mouse brain dataset consisting of 21 subjects with varying numbers of 2D slices per subject. We compare a standard UNet architecture...
  </details>

- **2026-12-02** — Hassan Kandil, Carol Hanna, Justyna Petke — [ReGenSQL: A Hybrid Query Rewrite Framework with Genetic Improvement and Large Language Models](http://arxiv.org/abs/2612.04539v1)
  <details><summary>📄 Abstract</summary>
  Optimising SQL query execution remains a core challenge in relational database systems, as semantically equivalent queries can differ in runtime by several orders of magnitude. Traditional optimisers often misestimate costs and fail to explore the full transformation space, while recent Large Language Model (LLM)-based approaches generate promising rewrites but typically settle on a single candidate without systematic search. This work presents ReGenSQL, a hybrid framework that integrates Geneti...
  </details>

- **2026-12-02** — Cristiano Malica — [Verification by design for AI-generated scientific software: a controlled experiment](http://arxiv.org/abs/2612.04471v1)
  <details><summary>📄 Abstract</summary>
  AI coding agents can now implement complex scientific workflows in hours, shifting the bottleneck from writing code to verifying what it computes. While passing tests and reproducing reference results provide evidence of correctness, establishing rigorous criteria to validate AI-generated code has become an urgent scientific priority. We designed an experiment using the crystal elastic tensor, computed through two distinct formulations (stress and energy derivatives) and independently verified w...
  </details>

- **2026-12-02** — Xuan Dong, Tianhao Niu, Zhe Han et al. — [Beyond Static Policies: Deployment-Time Intelligence Across the Execution Timeline of Vision-Language-Action Models](http://arxiv.org/abs/2612.03897v2)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models map visual observations and language instructions into executable robot actions. Recent progress has mainly strengthened the underlying policy through larger models, broader data, stronger pretraining, and more expressive action representations. However, reliable closed-loop deployment depends not only on the learned observation-to-action mapping, but also on how the policy is invoked, guided, evaluated, and updated as observations and feedback unfold. Existin...
  </details>

- **2026-12-02** — Gianluca Di Paola, Alessandro Vitobello, Elisabetta Di Nitto et al. — [Assessing the Robustness of LLM-Based Oracles for Blockchain-Based Services](http://arxiv.org/abs/2612.04147v1)
  <details><summary>📄 Abstract</summary>
  Blockchain-based services rely on oracles to incorporate external information into on-chain execution. While the literature has mainly studied human-based decentralized oracles based on voting, reputation, and truth discovery, a recent research line explores LLM-based oracles for answering complex natural-language queries. The resulting systems aggregate textual responses from different LLM-enabled nodes through semantic similarity. However, their robustness against coordinated minority attacks ...
  </details>

- **2026-12-02** — Rongwei Liang, Mostafa Hassanalian — [Unified Constraint-Embedded Dynamic Inversion for Multi-Envelope Trajectory Tracking of Unmanned Airships](http://arxiv.org/abs/2612.04255v1)
  <details><summary>📄 Abstract</summary>
  This paper addresses constrained trajectory tracking of unmanned airships subject to strong dynamic coupling, model uncertainty, actuator admissibility requirements, and wind disturbances. Existing prescribed-performance, barrier-function, and safety-filter designs typically handle tracking-error constraints, physical state envelopes, and rate limits in separate layers, making it difficult to guarantee their compatibility with body-frame force and moment realization. To address this problem, a c...
  </details>

- **2026-12-02** — Alexander Gielisse, Vladimir Rullens, Soumen Sinha et al. — [Modeling Spatial Transformations Instead of Memorizing Transformed Appearances](http://arxiv.org/abs/2612.03709v1)
  <details><summary>📄 Abstract</summary>
  How difficult is it to learn appearance variation versus spatial variation? We systematically compare learning appearance versus spatial-transformations and measure their costs in data efficiency, parameter efficiency, and their generalization ability. We evaluate Vision Transformers, ConvNeXts, Spatial Transformer Networks, and C4 rotation-invariant CNNs. Even with spatial inductive biases and training-time augmentation, classifiers remain substantially less data-efficient than when the applied...
  </details>

- **2026-12-02** — Yijian Fan, De Cheng, Yuzhou Cao et al. — [ECR-LoRA: Evolving Core LoRA and Complementary Residual LoRAs for Class-Incremental Learning](http://arxiv.org/abs/2612.02986v1)
  <details><summary>📄 Abstract</summary>
  Rehearsal-free parameter-efficient continual learning (PECL) enables frozen pretrained Vision Transformers (ViTs) to adapt to sequentially arriving tasks using lightweight adaptation modules, such as LoRA, without historical exemplars. Existing LoRA-based PECL methods face a fundamental trade-off between knowledge sharing and task specialization: sharing or merging adapters promotes reuse but blurs task-specific representations, whereas isolating updates mitigates forgetting at the cost of reusa...
  </details>


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 19 papers

- **2026-12-04** — Mehmet Tutar, Serdar Ciftci — [Beyond Character Recognition: A Multi-Featured Handwriting Dataset for Demographic Attribute Analysis](http://arxiv.org/abs/2612.07856v1)
  <details><summary>📄 Abstract</summary>
  Demographic inference from handwriting is a challenging and relatively underexplored research direction that extends beyond conventional character recognition. Most existing handwriting datasets are primarily designed for optical character recognition and provide limited demographic information, restricting their utility for studying writer-specific attributes. To address this gap, we introduce the Multi-Featured Handwritten Dataset (MFHD), a large-scale handwriting resource designed to support ...
  </details>

- **2026-12-04** — Christian Fufezan, Tristan Ranff, Valentin Petzold et al. — [urgap - unified resource governance and data provenance](http://arxiv.org/abs/2612.07439v1)
  <details><summary>📄 Abstract</summary>
  Data intensive research now depends on repeated processing of large file collections, yet current practice often duplicates effort and obscures lineage. We describe urgap, a cloud-native framework for file-based data engineering that makes identity and provenance intrinsic to every artifact. To achieve this, urgap relies on location-agnostic data identity captured by the urgap canonical file signature (ucfs) and "Provenance as Code" (PaC) architecture. Outputs carry their own history, enabling s...
  </details>

- **2026-12-04** — Zhenke Duan, Yongsheng Yang, Bo Hu et al. — [Plasmod: An Agent-Native Database for Event-Derived Memory, State, and Evidence](http://arxiv.org/abs/2612.07772v1)
  <details><summary>📄 Abstract</summary>
  Long-running AI agents continuously generate observations, tool results, state updates, artifacts, memories, and inter-agent messages. Reusing these records requires semantic retrieval together with object identity, causal provenance, temporal validity, and access scope. Existing systems often distribute these responsibilities across relational databases, vector databases, and hybrid storage systems, leaving applications to coordinate state evolution, cross-object relationships, and evidence rec...
  </details>

- **2026-12-04** — Tu Vo, Sheir A. Zaheer, Chan Y. Park — [The Corrupted Yardstick: Clean References Can Mislead Head Attribution under Audio-Pipeline Corruption](http://arxiv.org/abs/2612.07640v1)
  <details><summary>📄 Abstract</summary>
  Frozen contrastive audio-text models lose accuracy under acoustic noise, motivating training-free repairs that modify selected attention heads. Such methods depend on a diagnostic signal to identify which heads to intervene on. We compare two causal signals: a cross-modal signal based on each head's effect on the model's text-anchored true-class log-probability, and a unimodal signal based on whether head ablation restores similarity to a clean reference embedding.   Across 105 conditions, three...
  </details>

- **2026-12-04** — Qun Xu, Wenhao Liu — [CORE-MAS: Counterfactual, Task-Aware Recoverable Memory for Collaborative LLM Agents](http://arxiv.org/abs/2612.07503v1)
  <details><summary>📄 Abstract</summary>
  Distributed LLM agents must retain enough evidence to complete future tasks when part of their collective memory becomes unavailable, which requires preserving complementary records and the task requirements they jointly satisfy. We formulate task-capability-recoverable collective memory (TCRM), which evaluates memory placement by the survival of sufficient evidence paths under storage budgets and access permissions. CORE-MAS implements this objective through three coordinated mechanisms: TW-Hyp...
  </details>

- **2026-12-04** — Ziyang He, Yong Hu — [NovaHarness: Recursive Self-Improvement of Financial Agent Harnesses](http://arxiv.org/abs/2612.07186v1)
  <details><summary>📄 Abstract</summary>
  Financial agents are increasingly critical for real-world financial analysis. Their performance depends heavily on the harness orchestrating retrieval and reasoning, but effective harnesses are hard to design by hand. This has motivated recursive self-improvement (RSI) to evolve agent harnesses automatically. Existing harness RSI mostly targets coding, where binary, verifiable outcomes provide a clear feedback signal. However, financial tasks lack such a signal and exhibit high execution varianc...
  </details>

- **2026-12-03** — Zefeng Wu, Weiwei Qi, Wei Gu et al. — [Safety-Critical Parameters in LLMs and MLLMs: Identification, Characterization, and Intervention](http://arxiv.org/abs/2612.05693v1)
  <details><summary>📄 Abstract</summary>
  Recent studies have started to investigate internal safety-relevant components, such as safety-critical parameters and neurons, in large language models (LLMs) by gradient-based importance attribution to guide safety interventions. However, existing gradient-based methods have four limitations. First, they rely on gradients of generic training objectives, which measure discrepancies between model outputs and specific response patterns rather than directly measuring output safety. Second, they ov...
  </details>

- **2026-12-03** — Mohit Singh Chauhan, Dylan Bouchard — [Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs](http://arxiv.org/abs/2612.06243v1)
  <details><summary>📄 Abstract</summary>
  Uncertainty quantification (UQ) methods detect hallucinations by assigning each LLM response a confidence score based on its token probabilities, self-consistency among sampled responses, or the model's self-assessment. Regulation increasingly requires watermarking of LLM-generated text, which changes how the model selects tokens and thereby alters the signals that UQ methods rely on. We evaluate UQ on watermarked LLMs and find that its performance can drop considerably when confidence scores ar...
  </details>

- **2026-12-03** — Péter Ferenc Gyarmati, Trevor Manz, Dominik Moritz et al. — [Where Did This Come From, and Why? Giving Agents the Computation and Intent Behind Every Output with marimo-lens](http://arxiv.org/abs/2612.05904v1)
  <details><summary>📄 Abstract</summary>
  Analysts delegate data work to coding agents and ask for changes by pointing at an output, such as a chart bar or a report number. Yet current tools pass the agent only that output, often as a screenshot, and leave out how it was computed and why. Without the earlier requests behind the computation, the agent can satisfy a new request but silently undo an earlier one. Drawing on 7,293 Observable notebook histories, we therefore introduce Lens, which builds and navigates an extended provenance gr...
  </details>

- **2026-12-03** — Flavio Ingenito, Luca Comanducci, Francesca Ronchini et al. — [Investigating Necessity and Sufficiency of Multimodal Interaction in Music-QA LLMs via audioDIME](http://arxiv.org/abs/2612.05860v1)
  <details><summary>📄 Abstract</summary>
  Audio LLMs have advanced music understanding, yet how they combine audio and text remains unclear, and standard attribution methods do not test whether attributed features are necessary or sufficient when perturbed. We adapt DIME to disentangle unimodal contributions from multimodal interactions in Qwen2.5-Omni-7B and AudioFlamingo3 on HumMusQA, and evaluate their necessity and sufficiency through masking. Across both models, audio's unimodal contribution is often sufficient but rarely necessary...
  </details>

- **2026-12-03** — Jasmeet Singh Bindra, Siddharth Panwar — [Evaluating Resting-State EEG Foundation Models for Psychiatric Classification: Clinical Specificity, Cohort Composition, and Zero-Shot Cross-Site Transfer](http://arxiv.org/abs/2612.05228v1)
  <details><summary>📄 Abstract</summary>
  Pretrained electroencephalography (EEG) foundation models achieve high single-center accuracy, yet their psychiatric specificity and cross-site generalization remain insufficiently characterized. We evaluated 21 core EEG classifiers spanning spectral baselines, Riemannian geometry, scratch deep networks, and seven foundation models across 968 participants from four countries. On TDBRAIN release 3.1 (N=736, 1,472 recordings), we benchmarked eight tasks under subject-disjoint cross-validation cove...
  </details>

- **2026-12-03** — Damodar Dhital, Himal Aryal, Abishek Pokhrel et al. — [Beyond Artifact Fidelity: Measuring Epistemic Drift in LLM-Assisted Digital Forensics](http://arxiv.org/abs/2612.04853v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can reproduce digital-forensic artifacts while generating conclusions that exceed their evidentiary support. We characterize such changes in evidentiary status as \emph{epistemic drift}, including turning a planned action into a completed action, an unresolved question into an observed fact, or temporal proximity into causality. We propose a three-level evaluation framework separating artifact fidelity, relationship grounding, and epistemic fidelity. We assess forens...
  </details>

- **2026-12-03** — Yi Wang — [LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents](http://arxiv.org/abs/2612.04831v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon enterprise AI agents must preserve evolving facts, implicit preferences, and policy revisions across extended multi-session histories. Existing agent memory pipelines often invoke LLMs and dense embeddings at write time to extract facts or rewrite summaries, adding per-turn inference costs, endpoint coupling, and provenance loss.   We present LongMemOS, a single-executable Rust deterministic memory operating system with a zero-LLM, zero-learned-embedding write path. Incoming turns a...
  </details>

- **2026-12-03** — Anand Ramaswamy Jayshree, Ritvij Sharma, Ekansh Agrawal et al. — [Causal Claim-to-Trust Graph: Calibrating Long-Horizon Trust from Claim-Level Failure Provenance](http://arxiv.org/abs/2612.04824v1)
  <details><summary>📄 Abstract</summary>
  Long-running LLM agent systems reuse the same specialized subagents again and again, so a supervisor's trust in each of them is state that carries forward. Yet when a recommendation is rejected, the supervisor usually learns only that the agent was wrong. The same wrong answer can come from missing context, a failed tool, a task routed to the wrong specialist, or a genuine reasoning weakness, and each cause implies a different future. We propose a Causal Claim-to-Trust Graph that extends claim-l...
  </details>

- **2026-12-02** — Mayur Kubavat, Milan Kubavat, Yash Kubavat — [svlang-sdk: A Zero-Dependency Multi-Domain Compiler SDK for Modular VLSI Frontend Verification and EDA](http://arxiv.org/abs/2612.03431v2)
  <details><summary>📄 Abstract</summary>
  VLSI frontend flows parse the same chip five times across SystemVerilog, UPF, SDC, SystemRDL/IP-XACT, and SystemC. Disconnected tools maintain separate elaboration graphs, cache stale state, and expose unstable C++ ABIs or text dumps, forcing brittle glue scripts while IDEs and AI agents stall on full-chip re-elaboration and megabyte JSON payloads.   We present svlang-sdk, a 73,892-line zero-dependency C++23 (-fno-exceptions -fno-rtti) hardware compiler spine and frozen C11 SDK (libsvlang_sdk_c)...
  </details>

- **2026-12-02** — Valentine G. Anantharaj, Isabella Maria Dulá Razzolini — [Human-Agent Forensics and Recovery of an Extreme-Scale Climate Dataset](http://arxiv.org/abs/2612.04729v1)
  <details><summary>📄 Abstract</summary>
  The Oak Ridge Leadership Computing Facility (OLCF) holds the 968 TB archive of the ECMWF IFS Experimental Nature Run at 1 km (XNR1K), of which about 135 TB are the atmospheric winds on 137 model levels at 1.4 km grid spacing. We found that the archived model-level winds are corrupted, most likely during post-processing, with the values multiplied by the cosine of latitude. Checks of fixity (that the stored bits are unchanged) and of metadata would have passed. A team of two scientists and an AI ...
  </details>

- **2026-12-02** — Jie Pan, Weicheng Wang — [Which Read Supplied That Reply? Auditing Shared and Cached MCP Work](http://arxiv.org/abs/2612.04590v1)
  <details><summary>📄 Abstract</summary>
  An assistant asks a tool for a report. The reply is correct, but it does not say whether the tool read the file, joined another request already reading it, or reused an older result. Those are different answers to an audit question. We separate the request that started the work, the call that performed it, and the requests that received the result. We measure what published MCP applications and tracing tools record about these roles, checking their answers against independent records of tool cal...
  </details>

- **2026-12-02** — Mayur Kubavat — [svlang-sdk: A Zero-Dependency Multi-Domain Compiler SDK for Modular VLSI Frontend Verification and EDA](http://arxiv.org/abs/2612.03431v1)
  <details><summary>📄 Abstract</summary>
  VLSI frontend flows parse the same chip five times across SystemVerilog, UPF, SDC, SystemRDL/IP-XACT, and SystemC. Disconnected tools maintain separate elaboration graphs, cache stale state, and expose unstable C++ ABIs or text dumps, forcing brittle glue scripts while IDEs and AI agents stall on full-chip re-elaboration and megabyte JSON payloads.   We present svlang-sdk, a 73,892-line zero-dependency C++23 (-fno-exceptions -fno-rtti) hardware compiler spine and frozen C11 SDK (libsvlang_sdk_c)...
  </details>

- **2026-12-02** — Wenshui Luo, Jialiang Tang, Jie Yang et al. — [Distilling Model-Inherent Reasoning Circuit for Large Language Models](http://arxiv.org/abs/2612.03091v1)
  <details><summary>📄 Abstract</summary>
  Knowledge Distillation (KD) is widely adopted to compress Large Language Models (LLMs) by aligning the output distributions of teacher model and student model. However, output matching alone does not explicitly characterize the internal computations reflecting the teacher's reasoning capability, and directly aligning the representations of paired Transformer components risks disrupting the student's intrinsic reasoning pattern. To address these limitations, we propose model-inherent Reasoning Ci...
  </details>


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 5 papers

- **2026-12-03** — Anna Borisiuk, Andrey Savchenko, Alexander Panchenko et al. — [The Erasure Index: Your Model Still Remembers What It Unlearned](http://arxiv.org/abs/2612.05870v1)
  <details><summary>📄 Abstract</summary>
  Unlearning benchmarks check whether a model stops producing target facts, which cannot separate removed from hidden knowledge. We show that the cost of relearning can tell them apart. The Erasure Index (EI) divides the steps to relearn forgotten facts by the steps the model needed before unlearning to learn invented facts. We audit three model families (4B to 8B), six methods and three factual question-answering benchmarks, after fine-tuning each model to answer the forget and retain facts. Wher...
  </details>

- **2026-12-03** — Mahdieh Mirmahdi, Mahalakshmi Sabanayagam, Hemanth Saratchandran et al. — [SCULPT: Selective Class Unlearning with Layerwise Projection Transformations](http://arxiv.org/abs/2612.05678v1)
  <details><summary>📄 Abstract</summary>
  Class-level machine unlearning aims to remove learned information about one or more target classes while preserving performance on the remaining classes. However, existing unlearning methods are commonly evaluated through output-level predictions, which may not reflect the information retained in intermediate representations. A model can stop predicting a forgotten class while its internal representations remain largely unchanged. In this work, we introduce Selective Class Unlearning with Layerw...
  </details>

- **2026-12-03** — Stephanie von Maltzan — [Governing model memory: the operationalisation of enforcement of the right to erasure under the GDPR](http://arxiv.org/abs/2612.05616v1)
  <details><summary>📄 Abstract</summary>
  Deploying LLMs poses significant challenges for enforcing the right to erasure under Article 17 GDPR. Unlike traditional databases, LLMs lack mechanisms for the targeted removal of data and store information in distributed, probabilistic representations. Rather than diminishing fundamental rights, this technical complexity necessitates reexamining how the right to erasure is implemented and enforced under conditions of scale, opacity and probabilistic inference. This paper reconceptualises the r...
  </details>

- **2026-12-03** — Hui Zhang, Wenxing Chen, Xiaojing Chen et al. — [A Token Rendering Perspective on Large Language Model Unlearning](http://arxiv.org/abs/2612.04837v1)
  <details><summary>📄 Abstract</summary>
  LLM unlearning seeks to remove targeted knowledge without disrupting retained capabilities. We argue that many existing output-based methods control which predictions to suppress without explicitly parameterizing the contextual relations involved in producing them. We therefore introduce a token rendering perspective, which views autoregressive generation as a hierarchical rendering process in which contextual information is transmitted through attention-mediated token relations and progressivel...
  </details>

- **2026-12-02** — Martinus Grady Naftali, Rajshree Rai, Duy Cao et al. — [SCULPT: Selective Consensus Unlearning via Layer-Scaled Pooled Task-Vectors for Trustworthy Vision Transformers](http://arxiv.org/abs/2612.04689v1)
  <details><summary>📄 Abstract</summary>
  Vision foundation models trained on web-scale corpora can internalize sensitive, proprietary, or potentially hazardous visual concepts. After deployment, suppressing such concepts through full retraining is often computationally prohibitive. Prior work negates fine-tuned task vectors in parameter space, a gradient-free editing step given fine-tuned checkpoints. Existing sign-consensus methods estimate task vectors from multiple models fine-tuned under different hyperparameters, keep only compone...
  </details>


### 📂 benchmark
*安全评测与基准 / Safety Benchmarks & Evaluation* — 1 papers

- **2026-12-02** — Kensuke Nakamura, Wenhao Ding, Ran Tian et al. — [CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models](http://arxiv.org/abs/2612.03058v1)
  <details><summary>📄 Abstract</summary>
  Assessing the safety of autonomous driving policies requires evaluation in realistic scenarios with exposure to crashes and near-misses that are undesirable to collect at scale with production vehicle fleets. Physics-based simulation offers controlled, repeatable evaluation, but its usefulness depends on realistic models of surrounding-agent behavior. Driving world models can learn such behavior directly from observation data, yet models trained primarily on nominal driving often fail to reliabl...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 6 papers

- **2026-12-03** — Ashish Kundu, Ramana Kompella — [Generation of Cryptography Algorithms Using AI Agents](http://arxiv.org/abs/2612.05468v1)
  <details><summary>📄 Abstract</summary>
  Designing a new cryptographic algorithm for a stated security requirement, such as resistance to a cryptanalytically relevant quantum computer (CRQC), is today an expert-driven and slow process. This paper introduces \emph{generative cryptography}: the automatic, or semi-automatic, generation of candidate cryptographic algorithms from a stated goal, the hardness assumptions the goal needs, and the hard mathematical problems that support those assumptions. In the semi-automatic mode, AI models ac...
  </details>

- **2026-12-03** — Martin Lukk, Neemias B. da Silva, Ali Sutani et al. — [When LLMs Speak for Groups: Demographic Misrepresentation in Synthetic Survey Responses](http://arxiv.org/abs/2612.04885v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) are increasingly used to simulate human attitudes, preferences, and behaviors. Previous research finds, however, that LLM-generated responses do not reliably reproduce the attitudinal distributions of real populations and distort them in ways that remain poorly understood. This study investigates how LLMs represent specific, demographically defined population groups and how representativeness varies across seven topic areas: health, employment, crime, politics, techn...
  </details>

- **2026-12-03** — Jinyi Ye, Sunav Choudhary, Ishita Dasgupta et al. — [MarketingSynth: Grounding and Calibrating Synthetic Audiences for Marketing Research](http://arxiv.org/abs/2612.05544v1)
  <details><summary>📄 Abstract</summary>
  Synthetic audiences built on large language models (LLMs) can complement human research in marketing, yet it remains unclear what kinds of human data and how much are needed for faithful simulation. We study this question by building MarketingSynth, a matched human-synthetic framework that systematically tests the role of human data in persona grounding, response process elicitation, and population calibration. Using 1,051 human survey records across 39 software marketing creatives and synthetic...
  </details>

- **2026-12-03** — Joseph Engelberg, Songrun He, Linying Lv et al. — [Lookahead Bias in Large Language Models: Measurement and Mitigation](http://arxiv.org/abs/2612.05165v1)
  <details><summary>📄 Abstract</summary>
  Large language models are increasingly central to finance research, yet their training on recent data raises lookahead bias concerns. Whether this bias materially affects a given application is an empirical question, but answering it requires benchmarks themselves free of lookahead bias. We survey two complementary strategies. The first, changing the text, anonymizes inputs so the model cannot link them to its training data; we focus on entity neutering, which uses the language model itself to i...
  </details>

- **2026-12-02** — Jaya Adithya Pavuluri, Ming Shen, Ben Zhou — [Generalist Terminal-Use Agents for Event Extraction in Aviation Accident Investigations](http://arxiv.org/abs/2612.04222v1)
  <details><summary>📄 Abstract</summary>
  Generalist terminal-use agents can operate over heterogeneous aviation investigation evidence, but converting that evidence into standardized safety codes remains difficult. We evaluate two model backbones across three harnesses on 134 NTSB cases, requiring agents to produce occurrence-code and phase-of-flight-code pairs from raw evidence without a fixed preprocessing pipeline. The strongest system reaches 40.54% tuple micro-F1. The gold-narrative ablation shows that substantial taxonomy-coding ...
  </details>

- **2026-12-02** — Suping Sun, Yelin Chen, Fanjin Zhang et al. — [ReproBoundary: How Reliably Can Coding Agents Reproduce AI Research Papers?](http://arxiv.org/abs/2612.03381v1)
  <details><summary>📄 Abstract</summary>
  Whether coding agents can reliably reproduce published research remains unclear. Evaluating this ability requires jointly verifying faithful experimental execution and result validity under resource constraints. We introduce ReproBoundary, a benchmark of 47 paper-reproduction tasks from seven AI conferences, constructed through a human-LLM-assisted pipeline that fixes execution requirements, resource budgets, and evaluation protocols. We verify required stages from execution traces and independe...
  </details>


### 📂 other
*其他安全相关 / Other Security-Related* — 188 papers

- **2026-12-04** — Faouzi El Yagoubi, Alejandro Quintero, Ranwa Al Mallah — [Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents](http://arxiv.org/abs/2612.07857v1)
  <details><summary>📄 Abstract</summary>
  Self-evolving LLM agents write procedures and memory notes from their own interactions and reuse them on later requests. Nothing restricts a lesson learned while serving one authorization context to that context, so learned behavior acts as ambient authority. We measured what this costs when nobody attacks the agent. Feedback rewarded task completion and nothing else, no data was poisoned, and yet agents that learned came to release more policy-denied data to requesters whose authorization conte...
  </details>

- **2026-12-04** — Alejandro de la Fuente Cuesta, Martín García Ortiz, Alex Casadevall Bover et al. — [Can Humanized Multi-Agent Systems Simulate Online Political Discussion? Evidence from a Collective Turing Test](http://arxiv.org/abs/2612.07527v1)
  <details><summary>📄 Abstract</summary>
  Recent work asks whether people can tell humans from LLM-based agents on the basis of text alone, as in a Turing test. In one-on-one exchanges these agents increasingly pass undetected, but in the Collective Turing Test, which extends the paradigm to multi-party discussions, participants have generally been able to identify them. Those simulated discussions, however, were formal and stylistically uniform, unlike the informal, adversarial, and often uncivil political talk people routinely encount...
  </details>

- **2026-12-04** — Chong-zhi Gao, Wenhui Kong, Ligang Zheng — [Improving Adversarial Transferability in Vision-Language Models through Controlled Deformation](http://arxiv.org/abs/2612.06935v1)
  <details><summary>📄 Abstract</summary>
  Input deformation can improve adversarial transferability across vision--language models, yet its intensity introduces two competing effects: the agreement between surrogate and target models, and the strength of the attack itself. We observe that stronger deformation reduces the discrepancy between the surrogate and target adversarial margins---the gaps between matched and mismatched similarities---while shrinking the surrogate margin, with transferability peaking at moderate intensity. We expl...
  </details>

- **2026-12-04** — Vikram Anantha, Seth Isaacson, Ram Vasudevan — [SDFer: A Feed Forward Signed Distance Function Model](http://arxiv.org/abs/2612.07916v1)
  <details><summary>📄 Abstract</summary>
  Recovering accurate 3D geometry in real-time is essential for scene understanding in computer vision and robotics. A Signed Distance Function (SDF) represents a surface implicitly by mapping each point in space to its distance to the nearest surface. Existing methods to construct an SDF are either optimization-based, requiring minutes per surface to converge to an accurate representation, or single-image feed-forward models that generate point clouds, NeRFs, or meshes, which must be post-process...
  </details>

- **2026-12-04** — Sumaiya Islam, Md Arid Hasan, Sharifa Sultana — [BanglaMedKG: An Integrated Knowledge Graph of Bangladeshi Medicinal Plants for Biomedical Knowledge Exploration](http://arxiv.org/abs/2612.07882v1)
  <details><summary>📄 Abstract</summary>
  Information about Bangladeshi medicinal plants is distributed across regional plant catalogues, natural-product occurrence resources, and biomedical databases. These sources describe different kinds of evidence and cannot be interpreted as interchangeable treatment claims. We present BanglaMedKG, an integrated knowledge graph that connects 1,390 plant records to compound occurrences, ChEMBL bioactivity targets, disease associations, and literature-curated traditional uses. The expanded graph con...
  </details>

- **2026-12-04** — Yihua Li, Mingyang Song, Yuanwen Yue et al. — [GeoStitch: One Geometry to Stitch Them All](http://arxiv.org/abs/2612.07843v1)
  <details><summary>📄 Abstract</summary>
  Image and video stitching methods align overlapping views with 2D warps. Because the displacement between two perspective views depends on the camera pose and the depth of every point, a 2D warp can align parallax only by bending the image, which leaves curved lines, broken structures and ghosting. We present GeoStitch, which stitches in 3D instead and renders the stitched frame from the scene itself. Since a single virtual viewpoint exposes background that neither camera observed, we render thr...
  </details>

- **2026-12-04** — Xiaoning Yu, Lei Liu, Wuyang Zhang et al. — [How Much Usable Scientific Knowledge Do Zero-Shot LLMs Bring? A Controlled Evaluation Protocol Applied to Tropical Cyclones](http://arxiv.org/abs/2612.07644v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents now sit inside scientific workflows, where they weigh tool outputs and decide which evidence to trust, yet most evaluations use baselines too weak to show what the language model itself contributes. We introduce a controlled evaluation protocol to measure how much usable scientific knowledge a zero-shot LLM brings beyond its tools. Every policy reads the same tool briefing, acts inside one bounded contract, and is evaluated on a frozen test set against static, r...
  </details>

- **2026-12-04** — Yong-Hao Gao, Xin Liu — [Yu-Shiba-Rusinov states in flat-band superconductors with tunable quantum geometry](http://arxiv.org/abs/2612.07600v1)
  <details><summary>📄 Abstract</summary>
  We investigate how flat-band Bloch wave functions enter the many-body Yu-Shiba-Rusinov (YSR) spectrum and its spatially resolved tunneling weights for a quantum spin-$1/2$ Anderson impurity in a superconductor. A superconducting Schrieffer-Wolff transformation followed by projection onto an isolated flat band yields a single impurity-coupled bath orbital with antiferromagnetic exchange, potential scattering, and anomalous scattering. Exact diagonalization of the resulting effective Hamiltonian d...
  </details>

- **2026-12-04** — Tianhui Liu, Hetian Pang, Xin Zhang et al. — [UrbanAtlas: An Agentic Vision-Language Model for Spatio-Temporal Reasoning in Dynamic Urban Sensing](http://arxiv.org/abs/2612.07530v1)
  <details><summary>📄 Abstract</summary>
  Cities continuously evolve across space and time, yet existing urban vision-language models mainly focus on static perception, single-time socioeconomic prediction, or isolated change understanding. This leaves dynamic urban sensing, which requires jointly reasoning over locations, temporal evolution, visual perspectives, and socioeconomic signals, largely underexplored. We introduce \textbf{UrbanAtlas}, an 8B agentic vision-language model for spatio-temporal reasoning in dynamic urban sensing. ...
  </details>

- **2026-12-04** — Tianrui Wang, Pei Ke, Ziyi Wang et al. — [CABLE: Calibrating Cascaded Binary Verification for Zero-Shot Image Classification](http://arxiv.org/abs/2612.07359v1)
  <details><summary>📄 Abstract</summary>
  Zero-shot image classification aims to recognize the category label of images without task-specific labeled data. Most of the existing methods directly select the correct category from a large label space, which remains challenging particularly when candidate categories are semantically similar. Even strong vision-language models (VLMs) are prone to inter-class confusion. While some recent methods tend to decompose multi-category classification into per-candidate binary verification, the YES/NO ...
  </details>

- **2026-12-04** — Junhao Gong, Jiawei Lin, Chenze Yu et al. — [TouchHub: Tactile Retargeting from Human Gloves to Dexterous Hands without Retraining](http://arxiv.org/abs/2612.07347v1)
  <details><summary>📄 Abstract</summary>
  3D kinematic retargeting transfers human hand motion across robot embodiments, yet tactile signals remain tied to the recording glove. Differences in sensing principles, taxel layouts, and surface coverage make transferring touch from gloves to robot hands difficult. We present TouchHub, a plug-and-play framework that maps human glove touch directly to a robot hand's native taxels without paired contacts or retraining. TouchHub separates hand geometry from sensor response. It registers sensor la...
  </details>

- **2026-12-04** — Max Studt, Georg Schildbach — [Predictive Safety Filtering for Communication-Free Learning-Based Nonlinear Multi-Agent Systems](http://arxiv.org/abs/2612.07311v1)
  <details><summary>📄 Abstract</summary>
  This paper presents a communication-free predictive safety filter for reinforcement-learning-based control of nonlinear multi-agent systems under limited sensing. Each agent independently certifies or modifies its policy-proposed input by computing a feasible contingency trajectory through a local predictive optimization problem. Provided that all agents adhere to a common safe-set update and contingency execution rule, the resulting scheme guarantees recursive feasibility and collision avoidanc...
  </details>

- **2026-12-04** — Zheng Fang, Hongyang He, Daizong Liu et al. — [SwiftCrafter: Convergence-Aware Token Routing for Efficient LiDAR-Guided Driving Scene Reconstruction](http://arxiv.org/abs/2612.07278v1)
  <details><summary>📄 Abstract</summary>
  High-fidelity driving scene reconstruction relies on photorealistic novel-view supervision, yet existing diffusion-based methods incur substantial computational costs due to uniform denoising across spatial regions, ignoring the heterogeneous convergence behavior of visual tokens during denoising. We propose SwiftCrafter, a convergence-aware token routing framework for efficient LiDAR-guided driving scene reconstruction. We observe that visual tokens exhibit highly non-uniform convergence patter...
  </details>

- **2026-12-04** — Tianchen Wang, Xiaoyang Liu, Zheng Chen et al. — [PLID: Pixel-Latent Integration for High-Fidelity Image Motion Deblurring with One-Step Diffusion](http://arxiv.org/abs/2612.07246v1)
  <details><summary>📄 Abstract</summary>
  Large-scale pretrained generative models offer rich image priors for motion deblurring, yet faithfully reconstructing the underlying sharp image remains challenging. Coarse semantic conditioning can leave local structures under-constrained, while latent compression can weaken the spatial information required for accurate pixel reconstruction. We propose PLID, a one-step deblurring framework that combines structurally guided latent restoration with pixel-level residual refinement. Built upon a pr...
  </details>

- **2026-12-04** — Yuheng Wang, Zhuohan Bao, Runde Yang et al. — [LAMP: Learning Agentic Multidimensional Planning for Image Editing](http://arxiv.org/abs/2612.07127v1)
  <details><summary>📄 Abstract</summary>
  Iterative image editing must correct defects without damaging satisfactory content. Advertising images make this challenging: readability and visual appeal must coexist with product fidelity and brand consistency. Diagnosing a defect does not identify the edit with the fewest side effects. We introduce LAMP, Learning Agentic Multidimensional Planning, for selective refinement with fixed black-box image models. LAMP converts evaluator feedback into structured problems and candidate actions. A lig...
  </details>

- **2026-12-04** — Yuxuan Hu, Haojian Liang, Hao Wang et al. — [Where Sight Ends, Silence Begins: CLEG, an Evidence-Sufficiency Discriminator for Vision-Language Models](http://arxiv.org/abs/2612.07039v1)
  <details><summary>📄 Abstract</summary>
  Spatial reasoning in vision-language models (VLMs) presupposes complete local visual observations. In high-stakes observation scenarios, exemplified by disaster-response remote sensing, clouds, smoke, or shadows frequently cause severe local occlusions that deprive the model of reasoning evidence, making unsupported guesses particularly dangerous. We propose CLEG (Claim-Level Evidence Gating), which uses ClaimZoom for aperture-aligned local views and Aperture-Conditioned Witness Statistics (ACWS...
  </details>

- **2026-12-04** — Seunghwan Bang, Jisu Shin, Taewon Yun et al. — [Right Answer, Wrong Chain: Aligning Scientific Inference in Document Visual Question Answering](http://arxiv.org/abs/2612.07027v1)
  <details><summary>📄 Abstract</summary>
  Reliable answers about a scientific paper rest on a scientific inference chain, in which a model observes the right regions, reasons over what they show, and concludes. Yet region-level evidence and free-form reasoning over dense pages are hard to verify, so models for scientific document visual question answering (DocVQA) are optimized for the answer alone and often reach the right answer through a wrong chain. We propose SciGround, which aligns training with this chain by making it verifiable,...
  </details>

- **2026-12-04** — Zijian Chen, Wenjie Hua, Tingzhu Chen et al. — [Advancing Multimodal Large Language Models for Oracle Bone Inscription Interpretation via Grounded Chain-of-Thought](http://arxiv.org/abs/2612.07018v1)
  <details><summary>📄 Abstract</summary>
  Accurate Oracle Bone Inscriptions (OBI) interpretation often involves progressive visual focusing and contextual reasoning, characteristics commonly observed in expert workflows. While recent Multimodal Large Language Models (MLLMs) demonstrate promising OBI understanding capabilities, their holistic perception paradigm tends to process the entire rubbing as a monolithic visual input, overlooking the intrinsic reading order of the inscribed characters. To address this problem, we construct OBI-G...
  </details>

- **2026-12-04** — Yidan Zhang, Zeyu Jin, Ruiyang Wu et al. — [T4D: Comprehending the Dynamic World with MLLMs](http://arxiv.org/abs/2612.07012v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) have made rapid progress on 3D spatial reasoning, yet their understanding of dynamic scenes remains limited. Real scenes evolve, and understanding them requires reasoning jointly over space and time, which we call 4D spatial reasoning. Existing benchmarks cover important parts of this problem, but a systematic evaluation of dynamic spatial intelligence, including paired egocentric-allocentric transformation, remains limited. We present T4D, a systematic s...
  </details>

- **2026-12-04** — Qinglei Wang, Fan Yang, Yuhang Cheng et al. — [DAR-Dub: A Multi-Agent Director-Actor-Reviewer Framework for Scenario-level Emotionally Consistent Movie Dubbing](http://arxiv.org/abs/2612.06997v1)
  <details><summary>📄 Abstract</summary>
  Movie dubbing aims to generate speech that aligns temporally and emotionally with video clips. However, existing methods often focus on isolated utterances, simplifying the complex dubbing process into fragmented workflows. This overlooks the script-driven nature of professional dubbing, failing to capture inter-character emotional dependencies, interaction tension, and iterative refinement mechanisms in multi-speaker scenarios. To address these challenges, we propose DAR-Dub, a scenario-level m...
  </details>

- **2026-12-04** — Jing Lyu, Xiqin Liu, and Reka R. Jablonkai — [Towards Updated Standards for Dictionary Examples for English Learners: An Evaluation Framework for ChatGPT-Generated Illustrative Sentences](http://arxiv.org/abs/2612.06930v1)
  <details><summary>📄 Abstract</summary>
  Developments in GenAI systems like ChatGPT have opened up new possibilities for supporting language education, including the automated generation of illustrative example sentences for learners. One promising application is the generation of dictionary-style examples, but it remains unclear to what extent ChatGPT-generated English sentences can be considered good dictionary examples, or how such illustrative examples can be effectively evaluated. This study presents an improved evaluation framewo...
  </details>

- **2026-12-04** — Junyi Zhang, Wenli Xiao, Zihan Wang et al. — [Cléo: From Robot-Use To Robot-Dev Agents](http://arxiv.org/abs/2612.07934v1)
  <details><summary>📄 Abstract</summary>
  Robots operating in the real world require high-frequency control to respond to their surroundings in real time. Yet existing robot-use agents rely on slow, deliberative System 2 reasoning, often at the expense of real-time responsiveness. We introduce robot-dev agents, which do full-stack robot development with zero task-specific human demos. The agent builds the environment, generates data in it, trains a policy, and autonomously iterates this process to develop a policy that deploys in the re...
  </details>

- **2026-12-04** — Xianbin Yang, Shan Zhang, Yifan Xu et al. — [Harnessing MLLMs through Stateful Active Perception for 3D Fine-Grained Embodied Reasoning](http://arxiv.org/abs/2612.07823v1)
  <details><summary>📄 Abstract</summary>
  Embodied agents need to locate the fine-grained functional elements that an interaction actually acts on. Given a 3D scene and a natural-language instruction, the model must predict the target affordance region together with its manipulation motion. Existing methods formulate this task as a single-pass (perception-reasoning-answer) problem, where all predictions are made from a fixed global observation. When critical fine-grained evidence is distant or visually ambiguous, no amount of additional...
  </details>

- **2026-12-04** — Bo Zhan, Junhao Tan, Rouru Ruan et al. — [LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation](http://arxiv.org/abs/2612.07734v1)
  <details><summary>📄 Abstract</summary>
  Generalist vision-language-action (VLA) models scale to billions of parameters to support open-ended language grounding and cross-task transfer. In industrial workcells, however, an upstream scheduler already specifies the task, so this grounding is redundant and the controller only needs to map visual and proprioceptive observations to actions. We present LiteVA, a 9.54M-parameter task-conditioned vision-action policy that replaces free-form language with a canonical task ID and spends its capa...
  </details>

- **2026-12-04** — Yuanfan Xu, Zhehao Xu, Shurui Zheng et al. — [STIER: Stereo-Anchored, Identity-Aware Metric 4D Hand Egocentric Reconstruction for Robot Learning](http://arxiv.org/abs/2612.07222v1)
  <details><summary>📄 Abstract</summary>
  Scaling robot learning requires diverse demonstrations with reliable action supervision, yet teleoperation remains costly. Egocentric videos offer a scalable source of experience, but their use requires accurate hand-motion annotations. Monocular recovery is ambiguous in absolute hand scale and depth, which are important for spatially grounded robot manipulation. Calibrated stereo views provide geometric constraints. A unified framework must also maintain wearer-hand association across views and...
  </details>

- **2026-12-04** — Weixing Chen, Yue Chen, Tianhao Cai et al. — [Same Look, Different Physics: Active Online Physical Identification for Precise Manipulation](http://arxiv.org/abs/2612.07122v1)
  <details><summary>📄 Abstract</summary>
  Objects with identical appearances can exhibit different contact dynamics due to hidden mass distributions and friction, making precise manipulation difficult from static RGB observations alone. We propose Active-Probing System Identification (AP-SysID), a modular framework that uses a lightweight MLP with fewer than 60K parameters and separates physical identification from downstream action planning. Following an interact, identify, and plan principle, AP-SysID estimates friction and planar cen...
  </details>

- **2026-12-04** — Zheng Sun, Ge Wang, Mingkai Jia et al. — [BennuFork: Scaling Agent Forks at Development Time for LLM-Free Robot Policies](http://arxiv.org/abs/2612.07080v1)
  <details><summary>📄 Abstract</summary>
  The strongest entries on robot manipulation benchmarks spend their compute at inference, calling a large model at every step. We spend it at development time instead: coding agents write the robot controllers, and we scale per-task effort by forking parallel agent sessions. Under our protocol, Sprout-and-Graft, each task is owned by a long-running trunk session; when it stalls, fresh agents (sprouts) are forked from its frozen code with distinct briefs and told to treat the trunk's conclusions a...
  </details>

- **2026-12-04** — Yitong Li, Zhen Luo, Luyang Mei et al. — [EleNav: Sim-to-Real Social Navigation in Dynamic Elevator Scenes with a Code World Model](http://arxiv.org/abs/2612.07016v1)
  <details><summary>📄 Abstract</summary>
  Embodied agents are moving from the laboratory into the open human world, making courteous navigation among people a defining requirement for human-robot coexistence. Elevators, which robots must share with people to serve multi-floor buildings, pose this requirement at its most demanding: within a narrow doorway and a fleeting time window, a robot must resolve right-of-way conflicts with exiting, entering, and crossing pedestrians. We present EleNav, which learns such courtesy entirely in simul...
  </details>

- **2026-12-04** — Andrew Ting Yan Li, Zhelin Yang, Quentin Rouxel et al. — [AutoStageRL: From Human Video to Long-Horizon Loco-Manipulation Across Embodiments](http://arxiv.org/abs/2612.06980v1)
  <details><summary>📄 Abstract</summary>
  Training a reinforcement learning (RL) policy for loco-manipulation requires an expert to shape a reward, a slow process even for a single skill. Long-horizon tasks are even harder: the expert must either write a complicated reward or divide the task into sub-tasks, write a reward for each, and keep each new reward from undoing the skills learned before it, and must redo all of it for every new robot. We present AutoStageRL, which turns one human video and a robot description into a trained poli...
  </details>

- **2026-12-04** — JianHeng Song, Mingjie Pan, Yue Zhou et al. — [Genie Master-Harness: An Embodied Continual Harness for Persistent Multi-Robot Work](http://arxiv.org/abs/2612.06958v1)
  <details><summary>📄 Abstract</summary>
  Persistent robot work requires general reasoning, responsive manipulation, and reliable recovery as tasks and environments change. We present Genie Master-Harness, an embodied continual harness for persistent multi-robot work. Its Embodied Execution Protocol (EEP) provides an extensible, bidirectional interface for capability invocation, policy guidance, physical feedback, and task continuity. We co-design the guidance interface, demonstration annotations, and policy training inputs so that poli...
  </details>

- **2026-12-04** — Davide Fiorentini, Saptarshi Neil Sinha, Subhankar Roy — [Hit or Miss? Synthetic In-Context Demonstrations for Spatial Reasoning in Vision-Language Models](http://arxiv.org/abs/2612.07901v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) recognize objects well but remain unreliable at spatial reasoning, and whether synthetic exemplars improve reasoning on real images remains unclear. We introduce SCoRE (Spatial Consensus-based Rationale Extraction), a training-free framework that transforms synthetic tasks into worked examples by selecting the best-grounded rationale from $K$ VLM-generated trajectories following spatial grounding, spatial projection, and deduction, using ground-truth agreement or ma...
  </details>

- **2026-12-04** — Albert Dorador, Christophe Pérignon, Flore Sentenac — [Transparent Where It Matters Most: Combining Interpretable and Black-Box AI for High-Stakes Decisions](http://arxiv.org/abs/2612.07865v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) increasingly supports high-stakes decisions in healthcare, business, education, criminal justice, and other areas of society. To ensure the interpretability of these decisions, leading scholars have advocated systematically replacing black-box AI with inherently interpretable models. However, the substantial predictive gains recently achieved by frontier models, such as tabular foundation models, have increased the performance cost of relying exclusively on inherentl...
  </details>

- **2026-12-04** — Xuanming Cui, Chionh Wei Peng, Adriel Kuek et al. — [EMG: Towards Expressive and Open-World Multimodal Scene Graph Generation](http://arxiv.org/abs/2612.07782v1)
  <details><summary>📄 Abstract</summary>
  Traditional video scene graphs remain largely constrained to single visual modality with close-world, low-level visual primitives, simplifying dynamic scenes into a flattened set of trivial triplets that fail to capture the rich information of real-world multimodal media. To overcome these limitations, we introduce the Expressive Multimodal Graph (EMG) generation task. EMG extracts structured, high-order knowledge such as named entities, conversations, claims, and events across real-world videos...
  </details>

- **2026-12-04** — Ellis Baker, Shriya Peruri, Timothy Somerset et al. — [Electron Density as an Inductive Bias for Molecular Representation Learning](http://arxiv.org/abs/2612.07781v1)
  <details><summary>📄 Abstract</summary>
  The choice of molecular representation introduces an inductive bias that can influence the ability of machine learning methods to predict molecular properties. Since the ground-state electron density is determined by the nuclei for a given electronic state, its explicit representation does not in principle provide additional information. However, representing this information in terms of the electron density may facilitate learning, particularly in the low-data regimes characteristic of drug dis...
  </details>

- **2026-12-04** — Jiayi Ni, Zac Wang, Cheng-Yen Yang et al. — [Vision-Language Identity Reranking for Text-to-Image Person Retrieval](http://arxiv.org/abs/2612.07762v1)
  <details><summary>📄 Abstract</summary>
  Text-to-image person retrieval (TIPR) searches a gallery for every image of a person described in natural language. A description is written from a single image, so other views of the person may hide some described attributes. Most rerankers, including recent ones built on vision-language models (VLMs), score each candidate independently and can rank such views below look-alikes. Even for a fine-tuned VLM reranker, an oracle that gives every view of the described person its best-matching view's ...
  </details>

- **2026-12-04** — Alessio Miaschi, Cristiano Ciaccio, Felice Dell'Orletta et al. — [The Style of Thinking: Linguistic Fingerprints of Reasoning Traces](http://arxiv.org/abs/2612.07718v1)
  <details><summary>📄 Abstract</summary>
  Reasoning models generate extended chains of thought before producing a final answer, yet little is known about how linguistic characteristics model the style of thinking. We introduce a framework to extract the linguistic fingerprints of reasoning traces produced by seven thinking LLMs across three model families and four reasoning benchmarks, using morpho-syntactic, syntactic, and lexical features. We find that models exhibit distinct linguistic styles, whose distinctiveness decreases with mod...
  </details>

- **2026-12-04** — Kyungrae Kang, Hyunuk Shin, Dongwon Kim et al. — [MaskWM: Object-Centric World Modeling via Mask-Derived Geometry](http://arxiv.org/abs/2612.07627v1)
  <details><summary>📄 Abstract</summary>
  A key question in visual world modeling is how to represent objects to predict their motion and interactions. Many object-centric world models encode geometry implicitly in learned slots or estimate explicit geometric attributes with learned encoders. We introduce MaskWM, an object-centric world model that constructs one state for each tracked object from the masks of a frozen segmentation model. Each state combines explicit 5D geometry computed from the moments of the object's mask, capturing c...
  </details>

- **2026-12-04** — G. Gordillo-Núñez — [The manufacture of examples III: algorithms for identifying classical orthogonal polynomials](http://arxiv.org/abs/2612.07617v1)
  <details><summary>📄 Abstract</summary>
  Given only the three-term recurrence coefficients of an orthogonal polynomial family, we seek a map $X$ and a Pearson pair $(φ,ψ)$ for which its functional is classical. We first recover candidates. For ordinary quadratic and $q$-quadratic maps, including affine and $q$-linear maps, the first recurrence coefficients express all parameters in terms of one or two unknowns. Later coefficients give polynomial equations for these unknowns, which in the $q$ case include the parameter of the map itself...
  </details>

- **2026-12-04** — Yiting Liu, Zhi-Hong Deng — [Say What You See: Interpretable Sparse Autoencoder Gating for Vision-Language Hallucination Reduction](http://arxiv.org/abs/2612.07587v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models hallucinate, emitting tokens whose semantics the image does not support. Existing decoding-time corrections rely on brittle contrastive signals and provide no explicit account of what the image contains. Such corrections require labeled data or an additional forward pass, leading to inefficiency, instability, and poor interpretability. We propose SaySee, a label-free single-pass approach that makes image content interpretable by training a sparse autoencoder on a frozen VL...
  </details>

- **2026-12-04** — Ali Zindari, Rotem Mulayoff, Bruno Loureiro et al. — [Theory of Adaptation and Retention](http://arxiv.org/abs/2612.07568v1)
  <details><summary>📄 Abstract</summary>
  Fine-tuning (FT) should help a model learn new tasks without losing capabili- ties acquired during pre-training (PT). We develop a theoretical framework for understanding when these two goals can be achieved together. Using a linear prediction model, we first consider the favorable setting where both PT and FT data are available. Even in this setting, linear updates, including full FT and low- rank adaptation (LORA), can face an unavoidable tradeoff between adaptation and retention. We then ask ...
  </details>

- **2026-12-04** — You Li, Kaiwen Duan, Lingxi Xie et al. — [SpatialMem: Object-Level 3D Memory Boosts Spatial Understanding from Monocular Videos](http://arxiv.org/abs/2612.07511v1)
  <details><summary>📄 Abstract</summary>
  Monocular reconstruction can fuse adjacent objects into one 3D candidate or fragment a single object into several candidates. We introduce SpatialMem, which uses cross-view visual evidence to resolve these identity errors and organize objects and their geometric support into a reusable 3D memory. Cross-view refinement separates connected objects and consolidates fragmented instances for explicit spatial programs and learned question answering. A trainable readout integrates object attributes and...
  </details>

- **2026-12-04** — Leo Brunswic, Jinhua Wang, Prajakt Tagalpallewar et al. — [Lean-Blockchain Agentic Coding: Certifying Existing Python in Lean 4](http://arxiv.org/abs/2612.07467v1)
  <details><summary>📄 Abstract</summary>
  As recent results in mathematics show, Lean has become a first-class language for language-model agents, dramatically changing the economics of software certification, then enabling agentic coding as an optimisation under a constraint: agents may change the code in any way that keeps one theorem equating it with the specification. Two challenges remain: production code is not written in Lean, and certifying every optimised version of a growing system with evolving specifications is costly. We pr...
  </details>

- **2026-12-04** — Otávio Oliveira Napoli, João Seródio, Filipe Sampaio et al. — [DeepRock: A Seismic Foundation Model Benchmark](http://arxiv.org/abs/2612.07379v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in foundation models have transformed computer vision and natural language processing as well as seismic interpretation. However, the evaluation of seismic foundation models remains fragmented, with existing studies relying on heterogeneous datasets, preprocessing pipelines, train/validation/test partitions, evaluation metrics, and adaptation protocols. These inconsistencies hinder reproducibility, prevent fair comparison between methods, and make it difficult to quantify progres...
  </details>

- **2026-12-04** — Motaz Saad, Cristian Martella, Antonella Longo et al. — [Lightweight Language Models for Entity Resolution to Smart Data Models: Benchmarks across the Compute Continuum and Edge-Fog Environments](http://arxiv.org/abs/2612.07299v1)
  <details><summary>📄 Abstract</summary>
  Entity resolution (ER) over heterogeneous IoT data requires each incoming entity to be related to a shared, FAIR-compliant representation such as a Smart Data Model (SDM). This article evaluates lightweight open-source language models (LMs) for this data model identification step with two benchmarks that share the task, the constrained prompt and the scoring rule but differ in SDM snapshot, model set and hardware. Benchmark A evaluates 21 models (0.5B-4B parameters) on 263 SDMs from seven domain...
  </details>

- **2026-12-04** — Yu Yan, Ran Sun, Chengxi Zhang et al. — [AgentEOS-Bench: Benchmarking LLM Agents for Multi-Satellite Earth Observation Scheduling](http://arxiv.org/abs/2612.07180v1)
  <details><summary>📄 Abstract</summary>
  The multi-satellite Earth observation scheduling problem (MSEOSP) requires maximizing observation reward under coupled time-window, attitude slewing, and dynamic resource constraints. However, traditional solvers need manual tuning, while direct prompting, function-level evolution, and preset pipelines limit how large language models (LLMs) design solvers. To address these issues, we introduce AgentEOS-Bench, a benchmark for evaluating LLM agents on multi-satellite scheduling. AgentEOS-Bench pro...
  </details>

- **2026-12-04** — Xihao Piao, Zheng Chen, Yasuko Matsubara et al. — [Are Time Series Foundation Models Ready for Real-World Deployment? A Benchmark of Real-World Laws, Paths and Events](http://arxiv.org/abs/2612.07139v1)
  <details><summary>📄 Abstract</summary>
  Time series foundation models (TSFMs) halve the per-step error of seasonal naive, measured by the weighted quantile loss (WQL), on today's leaderboards. Are their forecasts more usable? We present UseCast, a zero-shot benchmark that asks each forecast three kinds of question, fixed in advance. Does it keep the laws the data's publisher documents, such as "a rain total never falls"? Are its sample paths as realistic as the series? Does it get events right, such as "will demand exceed its recent p...
  </details>

- **2026-12-04** — Yi Lu, Yutong Feng, Tong Bu et al. — [ReMind: Selective Memory Access for Streaming Video Understanding](http://arxiv.org/abs/2612.07124v1)
  <details><summary>📄 Abstract</summary>
  Streaming video understanding requires vision-language models (VLMs) to interpret continuous video streams in real time, answering queries about both the current scene and past events. Existing methods focus on retaining richer historical memory, but unconditionally feeding it to VLM context causes two forms of interference: unnecessary history degrades real-time perception when recent frames already suffice, and irrelevant content amongst retrieved frames obscures key evidence when past recall ...
  </details>

- **2026-12-04** — Madhulatha Mandarapu, Sandeep Kunkunuru — [Cost-Gated Semantic Query Plan Arbitration and Calibrated Dynamic Decision Models for Property-Graph Databases](http://arxiv.org/abs/2612.07061v1)
  <details><summary>📄 Abstract</summary>
  Database engines and enterprise knowledge graphs frequently evaluate decisions over dynamic candidate sets---selecting physical query plans under stale statistics, routing multi-dialect tools, or triaging subgraphs when valid options vary per request. Classical fixed-head classifiers require retraining whenever candidate options change, whereas naive multiple-choice language-model prompting suffers position bias, miscalibration, and prohibitive latency on sub-millisecond OLTP paths. We study com...
  </details>

- **2026-12-04** — Xu Geng, Yan Xia, Hao Wang et al. — [Neuro-Simulator: first principle modeling for city crowds](http://arxiv.org/abs/2612.07028v1)
  <details><summary>📄 Abstract</summary>
  Neuro-Simulator is an agent-level, mechanism-grounded modeling paradigm for city crowd flows. It learns probabilistic agent decisions and social corrections within an executable environment, so collective flow emerges through repeated individual state transitions. Its first-principles basis lies in explicit agent states, admissible movement, population change, and facility constraints, while behavioral decision laws are learned from data. Neuro-Simulator bridges the learning gap between probabil...
  </details>

- **2026-12-04** — Wenhan Jiang, Jiabao Wu, Linrui Xu et al. — [How Far Can We Compress? On the Limits of KV Caching for Vision-and-Language Navigation](http://arxiv.org/abs/2612.06975v1)
  <details><summary>📄 Abstract</summary>
  Compressing the visual key-value (KV) cache of vision-and-language navigation (VLN) agents involves two decisions: which entries to retain and at what precision to store them. Hybrid methods typically derive both decisions from a single attention-based importance ranking, which assumes that entries worth retaining also deserve higher precision. We find that an entry can be costly to delete yet tolerate low-precision storage. A local analysis explains this mismatch: attention measures how strongl...
  </details>

- **2026-12-03** — Zhecheng Hu, Yuanyi Xu, Siyu Li et al. — [When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents](http://arxiv.org/abs/2612.05412v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) agents in 3D games condition each step on recent video frames and their own past actions to sustain motion across occlusions. When the scene changes abruptly, however, those past actions can override current vision: in Minecraft, an agent can note that a target vanished and still emit repeated attack commands. Studying three open VLA backbones from 2B to 9B parameters, we find that late hidden states still linearly encode visual target direction, yet a small set of l...
  </details>

- **2026-12-03** — Zezhen Ding, Tianlong Chen, Jiheng Zhang — [ExAb-OPT: Reducing Exact-Payload Exposure in LLM-Based Optimization through Executable Abstraction](http://arxiv.org/abs/2612.05290v1)
  <details><summary>📄 Abstract</summary>
  Automating the translation of operational requirements into executable optimization programs can reduce the expert effort required to deploy decision models across supply chains, production, and resource allocation. Frontier LLMs provide strong formulation and code-generation capability, but self-hosting them can impose substantial serving and maintenance costs, while sending raw problems to hosted services exposes exact costs, capacities, demands, and entity names. We introduce ExAb-OPT, a mode...
  </details>

- **2026-12-03** — Ziqi Ye, Zepeng Xin, Zhen Zou et al. — [ControlEarth: Controllable Ultra-High-Resolution Image Generation for Earth Observation](http://arxiv.org/abs/2612.06315v1)
  <details><summary>📄 Abstract</summary>
  Training models to interpret Earth observation (EO) imagery requires diverse images paired with reliable annotations, motivating controllable synthesis as a scalable source of supervision. Useful synthetic EO scenes require radiometric realism, accurate semantic layouts, and long-range spatial context, yet pixel-aligned control at $4096\times4096$ poses substantial spatial-conditioning and attention-memory bottlenecks. We introduce ControlEarth, a framework for direct 4K EO image generation guid...
  </details>

- **2026-12-03** — Benjamin A. Christie, Simon Stepputtis, Dylan P. Losey — [Agentic Policies: A Tutorial](http://arxiv.org/abs/2612.06301v1)
  <details><summary>📄 Abstract</summary>
  General-purpose policies are a goal of modern robotics. One route is to train ever-larger robot foundation models on as much robot data as possible, as internet-scale data did for language models. But robot data is scarcer and more expensive than language and vision data. Agentic policies take a different route: they pair an off-the-shelf language or vision-language model with a harness that the designer builds to connect the model to the robot. The model is never trained on the robot or task. I...
  </details>

- **2026-12-03** — Amir Jalalirad, Tribhuvanesh Orekondy, Aleix Torres-Camps et al. — [FireAnt: Efficient on-device agentic phone control](http://arxiv.org/abs/2612.06285v1)
  <details><summary>📄 Abstract</summary>
  Most work on autonomous phone control treats efficiency as a question of agent design alone: shrink or speed up the policy while leaving the environment it acts in - almost always a real, GUI-first application, driven through screenshots and a vision-language backbone - untouched. This default is not incidental: public benchmarks that control include the controlling of real apps don't offer workarounds when those apps only expose GUI as interfacing option. As a result, the strongest available ag...
  </details>

- **2026-12-03** — Nuo Chen, Bangya Liu, Jian Zhang et al. — [IPE: Inverse Physics Engine for Video](http://arxiv.org/abs/2612.06280v1)
  <details><summary>📄 Abstract</summary>
  We present IPE (Inverse Physics Engine), a feed-forward network that recovers pixel-aligned dense maps of motion-governing physical properties directly from real videos without fitting a simulator to each scene. While static visual cues merely bound an attribute within a plausible interval, pinpointing its exact value requires analyzing how that attribute shapes object dynamics across frames. Accordingly, IPE formulates estimation via Bayesian fusion in a shared latent space, computing the per-c...
  </details>

- **2026-12-03** — Tianhao Zang, Pengfei Zhou, Hanyu Zhou et al. — [Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients](http://arxiv.org/abs/2612.06199v1)
  <details><summary>📄 Abstract</summary>
  Learning robot dexterity from human hand-object interaction remains a central challenge. Physics-based tracking makes human demonstrations executable, yet most trackers rely on reinforcement learning, whose compute grows with data, while exact simulator gradients vanish or explode at contact. We introduce Toccata, a generalist dexterous hand-object tracking policy learned through world-model gradients. Learning through contact needs informative gradients before and during contact; a learned worl...
  </details>

- **2026-12-03** — Boris Sedlak, Milos Gravara, Victor Casamayor Pujol et al. — [Pegasus: Probabilistic Performance Guarantees for On-Demand Provisioning of Service Compositions](http://arxiv.org/abs/2612.06197v1)
  <details><summary>📄 Abstract</summary>
  Service providers commonly need to bound performance goals, such as the probability that tail latency will stay below a threshold. Such guarantees are usually based on extensive benchmarking data, which requires providers to deploy entire applications across various configurations. Moreover, agentic environments, where services are generated, composed, and configured on demand, produce spaces that are too vast for empirical benchmarking. This paper presents Pegasus, a framework that provides end...
  </details>

- **2026-12-03** — Anja Surina, Thomas Foster, Louis Kirsch et al. — [Waiting for Gödel: Do Self-Improving Agents Improve at Improving?](http://arxiv.org/abs/2612.06167v1)
  <details><summary>📄 Abstract</summary>
  Recursive self-improvement (RSI) is a feedback loop in which improvements to a system also make it better at producing further improvements. As AI models contribute to the research and engineering behind their successors, measuring the strength of this feedback becomes increasingly important. Attempting to detect RSI by looking for accelerating benchmark performance can be misleading - benchmark improvements do not necessarily isolate changes in a system's ability to produce further improvements...
  </details>

- **2026-12-03** — Zhihao Tang, Chao Li, Jun Zhao — [MedLean: A Modest Step Toward Reviving Formal Medical Verification as a Safety World Model in the Era of MLLMs](http://arxiv.org/abs/2612.06157v1)
  <details><summary>📄 Abstract</summary>
  Formal medical verification encodes clinical guidelines into mathematical logic to audit care plans, yet traditional tools stalled under heavy coding burdens, manual record extraction, and opaque outputs. Conversely, multimodal and large language models (MLLMs and LLMs) excel at clinical text processing but still release contraindicated therapies under missing tests and omit mandatory clinical duties. We investigate whether formal medical verification can be revived alongside MLLMs as their inte...
  </details>

- **2026-12-03** — Obulkasim Olugh — [Momentum spectra of multiphoton electron-positron pair production in elliptically polarized weak fields](http://arxiv.org/abs/2612.06054v1)
  <details><summary>📄 Abstract</summary>
  We investigate momentum-resolved electron-positron pair production by an elliptically polarized weak laser field in the multiphoton regime ($γ\gg 1$), to isolate channel by channel the intrinsic weak-field spectral features from strong-field effects in dynamically assisted two-color configurations. Using the real-time Dirac-Heisenberg-Wigner formalism, we compute two-dimensional momentum spectra for five polarizations ($δ=0$--$1$) and frequency ratios $b=9$--$20$, covering the five- to two-photo...
  </details>

- **2026-12-03** — Zijian Zhang, Wenqing Tian, Lihua Zhang et al. — [Reason the Scene, Reconstruct the Space, Render the Unseen: TinkerCube for Spatial Intelligence](http://arxiv.org/abs/2612.06016v1)
  <details><summary>📄 Abstract</summary>
  Spatial reasoning, 3D reconstruction, and novel-view synthesis describe complementary aspects of the physical world, yet are typically isolated, limiting exchange between semantic and geometric evidence. We present TinkerCube, a coordinated multimodal model connecting spatial understanding, target-view geometry prediction, and controllable visual generation. TinkerCube augments a Mixture-of-Transformer-Experts backbone with a multi-view geometry pathway and role-specific interfaces that align 2D...
  </details>

- **2026-12-03** — Raghudeep Gadde, Manushree Vasu, Varun Jampani et al. — [LayersAsFrames: Image Layer Decomposition as Video Generation](http://arxiv.org/abs/2612.06004v1)
  <details><summary>📄 Abstract</summary>
  Image layer decomposition unlocks fine-grained editability from flattened visuals by recovering an ordered stack of editable RGBA layers. Existing generative methods achieve this by heavily retrofitting image diffusion models with dedicated RGBA autoencoders, custom layer-axis modifications, and large proprietary datasets. Instead, we uncover a simpler, more natural foundation in pretrained image-to-video (I2V) diffusion models, whose innate priors for occlusion, amodal completion, and variable-...
  </details>

- **2026-12-03** — Fathima Nuzla Ismail, Shanika Amarasoma, Abira Sengupta — [Big Data Architecture for Large Organizations:Incorporating Generative AI and Agentic AI](http://arxiv.org/abs/2612.05877v1)
  <details><summary>📄 Abstract</summary>
  The exponential growth of big data continues to transform how large organisations leverage information to drive innovation, optimise processes, and preserve competitive advantage. Managing and extracting insights from vast, heterogeneous data sources requires a scalable, secure, and well-integrated architecture. This paper presents a state-of-the-art big data framework that corresponds to organisational objectives while ensuring flexibility, scalability, and governance. The architecture introduc...
  </details>

- **2026-12-03** — Tianyuan Wu, Wei Gao, Ruibo Fan et al. — [RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement](http://arxiv.org/abs/2612.05815v1)
  <details><summary>📄 Abstract</summary>
  In agent-driven Recursive Self-Improvement (RSI), coding agents iteratively probe, rewrite, and benchmark schedulers, caches, and GPU kernels on a live LLM serving engine every few minutes. Existing engines (vLLM, SGLang, DeepInfer) bind mutable code to context-bound GPU weights, memory pools, communicators, and CUDA graphs, forcing 1-15.5 min restarts across 1-4 GPUs, while in-place patching and host dynamic updaters silently replay stale graphs, deadlock lockstep collectives, or mask bugs behi...
  </details>

- **2026-12-03** — Hyunsoo Lee, Jihwan Kim, Sanghyeok Chu et al. — [Probabilistic Transformers for Generative Models](http://arxiv.org/abs/2612.05810v1)
  <details><summary>📄 Abstract</summary>
  Transformers process information through deterministic token representations, leaving their associated uncertainty implicit. We introduce Probabilistic Transformers (ProbFormer), which explicitly represent and propagate token-level uncertainty without additional training. Each probabilistic token is modeled as a Gaussian centered at its original deterministic representation, with variance characterizing its uncertainty. We then analytically propagate this uncertainty through pretrained Transform...
  </details>

- **2026-12-03** — Xiangxin Cheng, Yue Wang, Hongyu Zhou et al. — [Beyond Joint Angles: Exploring Structured Kinematic Representations for LLM-Based Motion Understanding](http://arxiv.org/abs/2612.05802v1)
  <details><summary>📄 Abstract</summary>
  Effective human motion understanding with large language models (LLMs) requires representations that capture meaningful kinematic information in textual form. Existing Structured Motion Descriptions (SMD) primarily describe individual joint-angle changes and global movement, leaving open how multi-joint relationships and temporal organization contribute to motion understanding. Inspired by biomechanics, we investigate three complementary kinematic representations: inter-joint coordination, share...
  </details>

- **2026-12-03** — Zeyu Jiang, Lai Man Po, Yuying Hao et al. — [The True Teacher Is Data: Matching Diffusion Rollouts to Data Distributions](http://arxiv.org/abs/2612.05783v1)
  <details><summary>📄 Abstract</summary>
  Diffusion post-training typically relies on teacher scores or intermediate predictions, which are inaccessible for black-box generators and constrain the student to the teacher's distribution. Direct fine-tuning supervises forward-noised data, leaving the model's sampling states unsupervised. We propose Data-aligned Rollout Distribution Matching (DaRo), with supervision signals derived solely from target images. DaRo constructs a distribution corridor by matching rollout-state distributions at e...
  </details>

- **2026-12-03** — Hernan Huwyler — [A Traceable, Machine-Checkable RACI Matrix for the Lifecycle of Predictive, Generative and Agentic AI Systems](http://arxiv.org/abs/2612.05774v1)
  <details><summary>📄 Abstract</summary>
  Before an AI agent acts, name the person who can stop it. If the answer is a committee, shared inbox, or "the business", accountability is not clearly assigned. This paper presents a traceable, machine-checkable RACI (Responsible, Accountable, Consulted, Informed) workbook for predictive, generative, and agentic AI. Practitioners can filter and adapt it to their organizations. The workbook separates 27 company-wide governance responsibilities from 158 project- and process-specific activities acr...
  </details>

- **2026-12-03** — Xinxin Zhang, Pu Zhao, Cheng Ji et al. — [Beyond the Drafting Boundary: Bi-Grained Self-Speculative Decoding via Verifier-Aligned Draft Subnets](http://arxiv.org/abs/2612.05672v1)
  <details><summary>📄 Abstract</summary>
  With the widespread deployment of large language models (LLMs) in long-sequence generation, the core optimization objective is shifting from solely improving model quality to balancing generation performance with autoregressive decoding efficiency. Existing self-speculative decoding methods address this challenge by reusing the target model as its own drafter; however, most designs rely on coarse-grained depth or module shortcuts, leaving substantial fine-grained computational redundancy on the ...
  </details>

- **2026-12-03** — Melissa Z. Pan, Shuo Yang, Negar Arabzadeh et al. — [HarnessTax: How Much Does the Harness Matter for Coding Agents?](http://arxiv.org/abs/2612.05657v1)
  <details><summary>📄 Abstract</summary>
  Every coding agent runs a model inside a $\mathit{harness}$, yet we lack a principled understanding of what the harness adds and which of its components matter. We present the first systematic study of how production coding-agent harnesses and their individual components affect cost and success rate, and examine where the harness adds cost and when it changes what a model can solve. We evaluate eight models in three production harnesses (Claude Code, Codex, Pi) on four benchmarks: SWE-bench Lite...
  </details>

- **2026-12-03** — Linus Schilpp, Angelo Jovin Yamachui Sitcheu, Thomas Lautenschlager et al. — [Biomedical Self-Supervised Learning using Sequential and Action-Conditioned Prediction: A Proof of Concept in Histopathology](http://arxiv.org/abs/2612.05651v1)
  <details><summary>📄 Abstract</summary>
  Self-supervised foundation models for biomedical imaging are typically trained with non-sequential objectives that encourage invariance between augmented crops or predict missing content within a limited spatial resolution or range. This paradigm can be limiting for biomedical images, where diagnostically relevant structure often depends on relationships across widely different spatial extents and resolutions. We investigate sequential, action-conditioned prediction as an alternative self-superv...
  </details>

- **2026-12-03** — Tristan Piater, Björn Barz, Alexander Freytag et al. — [ReferClearly - Enabling Referring Segmentation on Specialized Domains with Expressions from Reinforcement Learning Enhanced VLMs](http://arxiv.org/abs/2612.05643v1)
  <details><summary>📄 Abstract</summary>
  Although referring image segmentation made recently remarkable progress on natural images, it is still far from being solved for specialized domains where reliable referring expressions are missing. A popular approach for overcoming this lack of textual data consists in leveraging Vision Language Models (VLMs) to generate synthetic training expressions. However, VLMs are known for generating imprecise referring expressions and finetuning referring segmentation models with these off-the-shelf exp...
  </details>

- **2026-12-03** — Yicong Wu, Mingyuan Li, Hans Moen et al. — [Learning Along the Way: Student-State Supervision for Interactive Gigapixel Pathology Image Reasoning](http://arxiv.org/abs/2612.05599v1)
  <details><summary>📄 Abstract</summary>
  Interactive reasoning over gigapixel whole-slide images (WSIs) requires agents to seek visual evidence across vast regions and make decisions through multiple interactions. Training such agents is challenging, as coordinate-based navigation requires models to jointly handle spatial localization and diagnostic reasoning, with localization errors potentially affecting subsequent decisions. Meanwhile, teacher-trajectory imitation provides limited supervision for the states students encounter. We in...
  </details>

- **2026-12-03** — Jialin Ying, Guohua Wu, Yihuan Liao — [FSC-PPO: Multi-Agent Reinforcement Learning on ORCA Feasible Velocity Sets for Safe Navigation](http://arxiv.org/abs/2612.05478v1)
  <details><summary>📄 Abstract</summary>
  In multi-agent systems such as warehouse mobile robots, drone swarms, and autonomous vehicle fleets, agents must avoid collisions and reach their goals cooperatively using only local sensing. However, existing safe reinforcement learning methods either rely on heuristic reward shaping, expected cost constraints, or learned barrier functions whose safety is difficult to verify rigorously, or apply post-hoc projection to policy outputs, introducing gradient aliasing and entropy regularization dist...
  </details>

- **2026-12-03** — Yuxiang Yang, Jiaru Zhong, Huaiyuan Xu et al. — [UniCORN: Unified Vision-Centric 4D Occupancy Forecasting and ReasoNing for Autonomous Driving](http://arxiv.org/abs/2612.05416v1)
  <details><summary>📄 Abstract</summary>
  Understanding and reasoning about 3D environmental dynamics of diverse traffic scenes are both critical for safe navigation in autonomous driving. Existing priors can solely understand spatio temporal dynamics by a 4D occupancy forecaster, or ratiocinate 3D scenarios using a Vision-Language Model (VLM), with these two functionalities confined to separate systems. To bridge this divide, we propose UniCORN, a vision-centric framework that unifies 4D perception and reasoning within a consolidated V...
  </details>

- **2026-12-03** — Jun Peng, Xing-Hui Feng — [Universal Master Equations for Schwarzschild Perturbations in Higher-Curvature EFTs](http://arxiv.org/abs/2612.05362v1)
  <details><summary>📄 Abstract</summary>
  We derive the Regge--Wheeler and Zerilli equations at first EFT order on the Schwarzschild branch of four-dimensional vacuum gravity with arbitrary algebraic curvature polynomials invariant under spatial parity. Three curvature response functions determine the background and linear dynamics in a common Weyl representative: the background response enters both the metric and perturbation equations, while the magnetic and radiative responses enter only the perturbation equations. Treating curvature...
  </details>

- **2026-12-03** — Sihan Yang, Junhao Wang, Binxiao Xu et al. — [CamAct: From Personal Visual Memories to Actions](http://arxiv.org/abs/2612.05205v1)
  <details><summary>📄 Abstract</summary>
  Prior work on personal agents has explored how to answer questions about personal photos and infer users' needs from conversation history. In everyday life, people also use their albums to get things done, from sharing photos with friends and writing event recaps to deciding what to pack for a trip. This raises a question: can an agent draw on a personal photo album to carry out a user's request in an application? To answer this question, we introduce CamAct, a benchmark for agents that work wit...
  </details>

- **2026-12-03** — Shincheol Lee, Chansu Han, Takeshi Takahashi — [A General-Purpose Policy and Enforcement Layer for Secure Agent Tool Calls](http://arxiv.org/abs/2612.05202v1)
  <details><summary>📄 Abstract</summary>
  An agent acts by a tool call that can change the environment. For a secure tool call, a deployment needs a decision on that call before the environment changes. This paper proposes a general-purpose policy and an enforcement layer, placed on the path from the agent to the environment. The policy groups tools by effect, and a rule is written for each tool under its effect. The policy states whether the call is rejected, approved, or redacted, using the call, the user task, and the conversation, a...
  </details>

- **2026-12-03** — Wei Wang, Lei Jia, Yang Luo et al. — [CARE-VLA: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning](http://arxiv.org/abs/2612.05148v1)
  <details><summary>📄 Abstract</summary>
  Agentic vision-language-action (VLA) systems use external planners and execution memories to support frozen control policies. However, task- or episode-level memories do not directly align with local planning decisions, and irrelevant or redundant experience can distract the planner. We propose CARE-VLA, a training-free framework for context-aware retrieval of step-level execution experience. Its read-only multimodal bank links each primitive execution to its preceding context, outcome, and befo...
  </details>

- **2026-12-03** — Haoyuan Hu — [HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation](http://arxiv.org/abs/2612.05107v1)
  <details><summary>📄 Abstract</summary>
  When a robot agent reviews its execution history, it may find that its existing skills cannot meet a task requirement. It can import established skills from the web to fill the gap. As the library grows, however, several skills may serve the same purpose, leaving the agent to decide which one suits the scene. We introduce HandoffSelect to address this choice. An outer agent retrieves, adapts, and tests external skills when it identifies a capability gap. An inner agent reads descriptions of comp...
  </details>

- **2026-12-03** — Shivam Singh, Srujana Gattupalli, Samarth Gupta et al. — [Objects Have Consequences: Effect-Aware Image Layered Decomposition for Object Removal and Insertion](http://arxiv.org/abs/2612.05042v1)
  <details><summary>📄 Abstract</summary>
  Modern creative workflows are inherently layered: editors expect to isolate, replace, insert, or remove a single object while leaving the rest of the scene untouched. Yet generative models treat every edit as a flat, single-layer regeneration, and prior mask-conditioned removal or inpainting models recover only an object's directly visible pixels: they strand cast shadows and reflections in the background, and still drift content beyond the masked region. This leads to problems in production wor...
  </details>

- **2026-12-03** — Houze Zhu, Yuan Zhang, Tao Huang — [CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion](http://arxiv.org/abs/2612.05037v1)
  <details><summary>📄 Abstract</summary>
  Iterative denoising over long spatiotemporal sequences makes video diffusion inference prohibitively slow. While coordinating resolution scheduling, sparse attention, and prediction reuse promises substantial speedups, existing methods rely on isolated heuristics, static recipes, or deployment-level stacks, failing to address decisions that are both sample-dependent and sequentially coupled. We introduce CoLE (Coordinated Learning and Evolution), a two-stage framework that pairs sample-adaptive ...
  </details>

- **2026-12-03** — Junang Li, Weishun Zhong — [Semantic irreversibility: how language models learn the arrow of time from syntax to reasoning](http://arxiv.org/abs/2612.05007v1)
  <details><summary>📄 Abstract</summary>
  Natural language has an arrow of time at every scale, from the ordering of words to the causal progression of ideas. How large language models (LLMs) acquire this directionality during training remains poorly understood. Here we introduce semantic irreversibility, a measure of how strongly a language model favors a text in its original order over one whose intact chunks are arranged in reverse. We find that semantic irreversibility exhibits universal power-law scaling across corpora, decreasing ...
  </details>

- **2026-12-03** — Xiaohe Bo, Ruifeng Hu, Jianxun Lian et al. — [Copanion: Towards a Trustworthy Autonomous Research Agent](http://arxiv.org/abs/2612.04936v1)
  <details><summary>📄 Abstract</summary>
  Autonomous research is attracting growing interest, with promising progress toward accelerating scientific discovery and AI research and development. However, current systems can stagnate in local exploration and produce hallucinated or insufficiently validated findings. Their expanding research trajectories also make it difficult for researchers to assess progress, scrutinize evidence, and intervene effectively. To address these challenges, we propose three core principles for Trustworthy Auto-...
  </details>

- **2026-12-03** — Yunwei Jiang, Fanrui Zhang, Kang He et al. — [PingParty: Real-Time Coordination of Embodied Agent Teams](http://arxiv.org/abs/2612.04935v1)
  <details><summary>📄 Abstract</summary>
  Embodied foundation-model teams are mostly evaluated in worlds that pause while agents think, isolating paused task capability while hiding the physical cost of deliberation and communication. For real-time tasks, teams must act in small time frames while agents still share private observations about the environment, creating a speed-expressiveness tension seldom covered by existing benchmarks. Our work aims to fill this gap. Here we introduce PingParty, a benchmark that tests the behavior for c...
  </details>

- **2026-12-03** — Baojun Guo, Yingtian Xu, Yi Liu et al. — [TachinPose-VET: Egocentric 3D Hand Tracking with Vision, Electromagnetic, and Tactile Sensing](http://arxiv.org/abs/2612.04906v1)
  <details><summary>📄 Abstract</summary>
  Egocentric (EGO) data play a critical role in training robot foundation models. High-quality egocentric data for embodied foundation models can be substantially more useful when paired with accurate hand pose and contact information; such information is currently acquired primarily using sensing gloves. However, sensing gloves alter the visual appearance of the hand, degrading the performance of hand trackers designed for bare hands and thereby reducing hand-tracking accuracy. We present TachinP...
  </details>

- **2026-12-03** — Cheng Niu, Sheng-Jen Hsieh — [Wand3D: Arm-as-Wand Calibration and Canonical 3D Lifting for Camera-Transferable Robot Manipulation](http://arxiv.org/abs/2612.04817v1)
  <details><summary>📄 Abstract</summary>
  We study how to reuse a trained manipulation policy after its external camera is moved, without target-view demonstrations or fine-tuning. Such moves are common when workstations are reconfigured and can sharply reduce policy success even though the task remains unchanged. We propose Wand3D, in which the robot locates the camera itself through a short, task-independent arm sweep. Using the recovered pose, Wand3D aligns and fuses external and wrist observations in a canonical robot-frame grid, wh...
  </details>

- **2026-12-03** — Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan et al. — [DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR](http://arxiv.org/abs/2612.04814v1)
  <details><summary>📄 Abstract</summary>
  Long-form generation is increasingly the dominant cost in high-throughput LLM serving and online reinforcement learning with verifiable rewards (RLVR). Speculative decoding increases token progress per target-model invocation by verifying multiple proposals in parallel, but at throughput-oriented batch sizes its effectiveness depends on keeping proposal and state overhead low as concurrency and context grow. Online RLVR adds a distinct challenge: as the target policy changes during training, a d...
  </details>

- **2026-12-03** — Akshaj Sachdeva, Jeffrey LeDue, Federico Bolanos et al. — [PsyCogSim: Creating and Evaluating Psychiatry Interview Transcript Generation using Cognitive Model based Synthetic Patient Simulation](http://arxiv.org/abs/2612.04775v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM) based simulated patients can scale psychiatric interview research and training, but many lack stable psychological mechanisms across turns. We present PsyCogSim, a multi-agent synthetic psychiatric interview system that uses a cognitive behavioral therapy (CBT)-informed cognitive model. The cognitive model guides emotional appraisal, disclosure, avoidance, defensiveness, coping, and interpersonal sensitivity. We generate matched transcripts with and without the cogniti...
  </details>

- **2026-12-03** — Mahalakshmi Sabanayagam, Suk Yee Yong, Asiri Wijesinghe et al. — [Low Frequencies Are the Key: Spectral Graphon Estimation](http://arxiv.org/abs/2612.04772v1)
  <details><summary>📄 Abstract</summary>
  Graphon estimation from multiple observed graphs is challenging due to varying graph sizes and lack of node correspondence. We propose Spectral Graphon Estimation, motivated by a simple principle: under a suitable node ordering, low frequencies model observed graphs well. We use the discrete Fourier transform (DFT) and discrete cosine transform (DCT) to obtain a common spectral representation, enabling graphs of different sizes to be compared without resizing or establishing node correspondence....
  </details>

- **2026-12-03** — Thanh Nguyen — [What Makes a Market Large?](http://arxiv.org/abs/2612.06241v1)
  <details><summary>📄 Abstract</summary>
  We study how the design of supply constraints affects incentives in random assignment. When objects compete for shared resources, large capacities need not generate competition: an object may become scarce because other objects have exhausted the resources needed to supply it. Under polymatroid constraints, we identify the minimum positive marginal capacity as the relevant measure of market thickness and establish a tight condition under which generalized probabilistic serial makes truthful repo...
  </details>

- **2026-12-03** — Jiahang Bai, Leyang Wang, Zixuan Huang et al. — [S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models](http://arxiv.org/abs/2612.06133v1)
  <details><summary>📄 Abstract</summary>
  Memory-augmented Vision-Language-Action (VLA) models hold strong promise for long-horizon robotic manipulation, yet their effectiveness remains limited by dual sparsity: (1) decisive visual cues are fleeting during execution, and (2) most demonstrated actions are predictable from the current view alone, causing standard action fine-tuning to erode historical readout and action reliance. To tackle this dual-sparsity challenge, we propose S$^2$Mem, a memory framework that enables VLA policies to r...
  </details>

- **2026-12-03** — Xiaoye Wang, Yang Miao, Runyi Yang et al. — [PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation](http://arxiv.org/abs/2612.06124v1)
  <details><summary>📄 Abstract</summary>
  Simulation-ready articulated assets require more than visible surfaces: part decomposition, kinematic structure, and physical properties must all be inferred from a single partial view. We observe that an object's structure can be specified far more coarsely than its geometry, and propose PlanSimArt, which first plans an articulated object and then decodes its geometry under that plan. A multimodal large language model produces an explicit structural plan, comprising part semantics, 3D part layo...
  </details>

- **2026-12-03** — Haoxiang Ma, Jiahao Jiang, Liqun He et al. — [SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning](http://arxiv.org/abs/2612.06090v1)
  <details><summary>📄 Abstract</summary>
  How training data are organized shapes what a model learns. We introduce SageVLA-A2, an embodied foundation model centered on unified any-to-any autoregressive reasoning. Within one autoregressive vision-language backbone, \ours models long visual history, multimodal embodied reasoning, and discrete actions in a shared token space, paired with a lightweight flow-matching decoder for low-latency continuous control. Conditioned on historical frames, the backbone generates structured text reasoning...
  </details>

- **2026-12-03** — Wei Tu, Richang Huang, Ziye Zhu et al. — [Symmetry-Driven Electrical Control of Majorana Fusion and Braiding via Altermagnetism](http://arxiv.org/abs/2612.06080v1)
  <details><summary>📄 Abstract</summary>
  Fusion and braiding of Majorana zero modes (MZMs) are central to establishing their non-Abelian nature and harnessing it for topological quantum computing. These operations require local control of superconducting topology, commonly achieved by electrically tuning the chemical potential. However, disorder-induced potential inhomogeneities complicate such tuning, while gate voltages often simultaneously modify other parameters governing the topological phase, hindering precise MZM control. Here w...
  </details>

- **2026-12-03** — Zhiyuan Zhang, Md Rakibul Islam Prince, Katherine Pesetski et al. — [SeeingTouch: Grounding Touch in Vision for Contact-Rich Manipulation](http://arxiv.org/abs/2612.06044v1)
  <details><summary>📄 Abstract</summary>
  Tactile sensing is crucial for contact-rich manipulation, yet conventional approaches rely on dedicated tactile encoders and explicit visuotactile fusion, often coupling policies to sensor-specific representations. We introduce SeeingTouch, a tactile-to-visual grounding framework that makes touch directly observable in the robot's visual environment. SeeingTouch converts heterogeneous tactile measurements into a canonical contact representation and renders them on a physical RGB display mounted ...
  </details>

- **2026-12-03** — Yanjiang Guo, Haodong Yan, Zhide Zhong et al. — [Fast-RUA: Post-Training a Real-Time Robot-Use Agent](http://arxiv.org/abs/2612.06021v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents (RUAs) have demonstrated strong capabilities in robotic manipulation, yet two major barriers hinder their practical deployment: strong performance often relies on frontier proprietary models, and high inference latency can stretch the completion time of a single task to tens of minutes.   As an initial effort toward locally deployable, real-time robot-use agents, we introduce Fast-RUA, an agent based on an open-source model.   Our approach makes two key design choices. First, we...
  </details>

- **2026-12-03** — Deepak Kumar Jain — [SAFE-IR: Evidence-Constrained Authorization for Agentic Incident Recovery](http://arxiv.org/abs/2612.05996v1)
  <details><summary>📄 Abstract</summary>
  Language-model agents can propose operational fixes, but a plausible proposal is not authorization to change a production service. This article describes SAFE-IR, an open source Java and Spring Boot prototype that separates remediation proposals from a deterministic gate, Evidence-Constrained Remediation Authorization (ECRA). A rule-based or locally hosted Ollama proposer suggests an action; ECRA allows it, denies it, or holds it for human approval based on telemetry completeness, corroborating ...
  </details>

- **2026-12-03** — Dongming Wu, Xilin He, Yijia Fan et al. — [Next-WAM: Any-to-any World Action Model for Robotic Manipulation](http://arxiv.org/abs/2612.05971v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models and World-Action Models (WAMs) have advanced robot manipulation by leveraging multimodal understanding and predictive modeling, respectively. Nevertheless, both paradigms struggle to jointly reason over task intent, forecast visual outcomes, and output precise actions. In this work, we introduce Next-WAM, an any-to-any World-Action Model that unifies these capabilities within a single multimodal framework. Built upon a Mixture-of-Transformers (MoT) architectur...
  </details>

- **2026-12-03** — Wontaek Kim, Daesol Cho, Jeongeun Park et al. — [ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors](http://arxiv.org/abs/2612.05833v1)
  <details><summary>📄 Abstract</summary>
  A humanoid working among people must adjust its motion as the scene changes and reconsider what to do only when adjustment fails. Language models reason slowly, so agentic robot policies either follow a program written in advance or consult the model at every step. Neither decides when to reason: whether a change requires a new decision or only an adjustment of the running motion. We present ADLIB, a humanoid loco-manipulation system with on-demand reasoning. A language agent (LA) decides what b...
  </details>

- **2026-12-03** — Pengyu Yan, Yichen Zhu, Kaixuan Wang et al. — [What Transfers to Action: Linking VLM Capabilities to VLA Performance](http://arxiv.org/abs/2612.05699v1)
  <details><summary>📄 Abstract</summary>
  Robotic manipulation requires generalization across diverse tasks, objects, and scenes. To develop policies that generalize across these settings, researchers have sought to leverage world priors learned by vision-language models (VLMs) during pretraining, giving rise to the vision-language-action (VLA) paradigm. This raises two questions: Does stronger VLM performance correlate with better VLA performance? Do VLM capabilities persist through adaptation to influence action predictions? To answer...
  </details>

- **2026-12-03** — Takuma Tsukakoshi, Yang-Sen Lin, Toshihiko Fukushima et al. — [Act with Sight, Verify by Touch: Adapting VLAs to Object Insertion via Tactile Memory Retrieval](http://arxiv.org/abs/2612.05625v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models remain brittle on contact-rich manipulation. Object insertion requires force and tactile feedback, which is absent from the image-action corpora that pretrain VLA models. We ask how to supply force and tactile modality to a pretrained VLA from tens of demonstrations. Fine-tuning the VLA alone is not sufficient: vision and language priors come from web-scale corpora, while each tactile sample requires a physical contact event on real hardware, so tens of demons...
  </details>

- **2026-12-03** — Jia Song, Chaoyang Zhang, Wei Liu et al. — [SemCDCL: Conflict-Driven Semantic Backjumping for Efficient Language Model Reasoning](http://arxiv.org/abs/2612.05374v1)
  <details><summary>📄 Abstract</summary>
  Test-time reasoning methods usually repair a failed language-model trace by restarting, resampling its last step, or expanding a search tree. These strategies discard a useful signal: a verifier's failure often implicates a small, non-local subset of earlier decisions. We introduce SemCDCL, a model-agnostic inference algorithm that treats reasoning as dependency-aware search. Each generated step declares the prior claims on which it depends. When verification fails, SemCDCL extracts a minimized ...
  </details>

- **2026-12-03** — Hamed Razavi — [Risk-Aware Decision-Making in LLM Agents: Evaluating Abstention, Verification, and Evidence Freshness](http://arxiv.org/abs/2612.05236v1)
  <details><summary>📄 Abstract</summary>
  Agents based on large language models (LLMs) that utilize tools must make a critical decision before taking any action: whether to act immediately, verify information first, seek clarification from the user, or abstain. This decision becomes more complex when previously verified evidence is no longer valid, requiring the agent to determine its validity through timestamps or event logs. We investigate this issue using two controlled test sets across five simulated tool-use domains. We compare fiv...
  </details>

- **2026-12-03** — Mayur Kubavat — [InFormal: An Open-Source Formal Verifier for SystemVerilog](http://arxiv.org/abs/2612.05161v1)
  <details><summary>📄 Abstract</summary>
  Hardware teams rely on formal property verification (FPV) to prove control invariants and catch deep bugs. Commercial FPV tools, however, forbid publishing engine comparisons, hide netlist transforms, and block custom solver integration. Existing open tools either read bit-level models without a SystemVerilog front end or rely on synthesis front ends that guess silently.   We present InFormal, an Apache-2.0 formal property verifier and open testbed in Rust. InFormal compiles IEEE 1800-2023 Syste...
  </details>

- **2026-12-03** — Lei Ye, Xin Li, Annan Wang et al. — [Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents](http://arxiv.org/abs/2612.05002v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents (RUAs) built on large language models (LLMs) now compete with vision-language-action (VLA) models and world action models (WAMs) on robot manipulation leaderboards. We ask how far agents can go when their advances depend entirely on frontier proprietary models, where it stops, and whether the token costs of repeated LLM calls are acceptable for practical deployment. Our system, ManipISA, provides agents with an interactive code-execution framework that enables competitive roboti...
  </details>

- **2026-12-03** — Mukesh Mani Tripathi, Huang Xin, Qingqing Li — [Repair2Skill: A Vision-Language-Action Framework for Robotic Furniture Repair](http://arxiv.org/abs/2612.04796v1)
  <details><summary>📄 Abstract</summary>
  Repair tasks differ fundamentally from robotic assembly, requiring fault localization, reverse dependency reasoning, and safe interaction with structurally degraded objects. While recent vision-language models have shown promise for high-level task reasoning, applying them to repair scenarios demands careful integration with perception, dependency modeling, and execution constraints. This paper presents Repair2Skill, a vision-language-action framework for robotic furniture repair that focuses on...
  </details>

- **2026-12-03** — Srijita Karmakar, Ziqi Wen, Miguel P. Eckstein — [Models, but Not Humans, Show a Hand Bias in Gaze Target Estimation](http://arxiv.org/abs/2612.04780v1)
  <details><summary>📄 Abstract</summary>
  Gaze target estimation predicts where a person in an image is looking. Existing models are trained and evaluated on natural images wherein people's hands often touch or hold their gaze targets. We reveal that many of these models predict the person's hand rather than the true gaze target, whether or not the hand holds an object, a bias human observers do not share. Using a controlled set of 52 photographs of real scenes that separate the hand from the gaze target by construction, we compare ten ...
  </details>

- **2026-12-03** — Ruchit Rawal, Menglin Jia, Kaiyu Yue et al. — [Sphere Encoders for One-Step Text-to-Image Generation](http://arxiv.org/abs/2612.06311v1)
  <details><summary>📄 Abstract</summary>
  One-step text-to-image generators are typically distilled or fine-tuned from pretrained multi-step diffusion models, as training them from scratch remains challenging. Sphere encoders are an emerging alternative to diffusion that natively support fast, single-step generation. We extend the sphere approach to text-to-image generation while leveraging the latent space of a standard frozen visual encoder. To achieve strong single-pass performance, we introduce a new self-compression loss that train...
  </details>

- **2026-12-03** — Jinglin Chen, Shiyi Zhang, Zetong Zhao et al. — [RulerEdit: Quantitative Image Editing via 3D Rulers](http://arxiv.org/abs/2612.06292v1)
  <details><summary>📄 Abstract</summary>
  Current image editing models follow the semantics of instructions but cannot change an object by a user-specified 3D length. We attribute this to a lack of spatial intelligence: 2D editing models learn only on the image plane and cannot measure or follow lengths in 3D. We propose RulerEdit for quantitative image editing. RulerEdit first converts the editing request into a target ruler in 3D space and then renders it into depth-aware visual cues, namely a shifted scene that describes the motion a...
  </details>

- **2026-12-03** — Uriel Feige, Vadim Grinberg — [Asymptotic inapproximability bounds for MMS allocations](http://arxiv.org/abs/2612.06238v1)
  <details><summary>📄 Abstract</summary>
  We show that for every sufficiently large number of agents $n$, there exists an additive fair allocation instance with goods, where in every allocation some agent gets at most $1 - Ω(\frac{1}{\log n})$ fraction of her maximin share (MMS). The result also applies to chores, where for large enough $n$, there exists $n$-agent instance with additive chores, such that in every allocation some agent gets at least $1 + Ω(\frac{1}{\log n})$ fraction of her MMS.
  </details>

- **2026-12-03** — Zainb Maged Arafa Zahran, Fatma Yousuf Mohamed Abu Al Wafa, Wafaa Mohamed Elsayed Ahmed et al. — [Style or Signature? Emoji Fingerprints of AI Coding Agents in Pull Requests](http://arxiv.org/abs/2612.06172v1)
  <details><summary>📄 Abstract</summary>
  AI coding agents now open millions of pull requests (PRs) on GitHub, and their descriptions often contain emoji. If each agent uses emoji in its own way, emoji could act as a fingerprint that reveals which agent wrote a PR. However, many of these emoji come from templates: footers, title prefixes and other text that the tool or its configuration adds to many PRs, rather than text the agent writes for that PR. A fingerprint built on templates would reflect the tool's signature, not the agent's st...
  </details>

- **2026-12-03** — Mohammad H. Abbasi, Gustavo Chau Loo Kung, Ehsan Adeli — [EVA-Reason: Learning Adaptive Evidence Acquisition for Neuroimaging Reasoning](http://arxiv.org/abs/2612.06066v1)
  <details><summary>📄 Abstract</summary>
  Strong multimodal models often struggle to answer difficult neuroimaging questions directly from MRI. We show that these failures are not simply explained by a lack of predictive signal: on the same controlled task, an end-to-end CNN reaches 0.962 balanced accuracy and a Qwen2.5-VL post-projector linear probe reaches 0.897, while direct generation is at chance (0.333) and rises only to 0.743 after language-side fine-tuning. We then evaluate nine frontier and open-weight multimodal models with an...
  </details>

- **2026-12-03** — Shengbo You, Jonas Metz, Johannes Boehmer et al. — [Automated crystal orientation mapping by analytic azimuthal-harmonic correlation of sparse Bragg peak lists](http://arxiv.org/abs/2612.06060v1)
  <details><summary>📄 Abstract</summary>
  Automated crystal orientation mapping indexes 4D-STEM diffraction patterns against simulated templates. We present a harmonic matcher that encodes measured Bragg peak lists and kinematic templates as azimuthal Fourier coefficients on the crystal's radial shells, evaluated at continuous peak positions. A square-root Gaussian kernel and two-sided normalization make the correlogram a normalized kernel correlation, and one inverse fast Fourier transform scores all in-plane angles of each zone axis i...
  </details>

- **2026-12-03** — Jiashu Li, Tianyu Gao, Qinglong Liu et al. — [Tracing Perceptual Transfer in Vision-Language Models via Model Merging](http://arxiv.org/abs/2612.05958v1)
  <details><summary>📄 Abstract</summary>
  Despite recent progress in visual mathematical reasoning, perception remains a major bottleneck for Vision-Language Models (VLMs). However, it remains unclear where perceptual transfer occurs within the visual hierarchy of VLMs and how its representational and functional effects vary across layers. To investigate this question, we use model merging as a tool and apply it to the perception modules of VLMs, while keeping the language model frozen, allowing us to understand how perceptual transfer ...
  </details>

- **2026-12-03** — Alexander Knapen, Yuewen Hou, Michael J. Keiser et al. — [Modeling the Classical Side of Fault Tolerance: Compilation and Cycle-Level Simulation for FTQC](http://arxiv.org/abs/2612.05937v1)
  <details><summary>📄 Abstract</summary>
  Fault-tolerant quantum computing (FTQC) requires fine-grained interaction between a classical host CPU and quantum controller to orchestrate real-time execution of complex programs over hundreds of thousands of qubits. In this regime, compilers and resource estimators have proven critical for uncovering optimizations and quantifying program execution costs.   However, prior compilers focus on circuit optimization and scheduling, while it is unclear how best to lower circuits into an FTQC-tailore...
  </details>

- **2026-12-03** — Marzio Di Vece, Fosca Giannotti, Dino Pedreschi et al. — [Resume optimization with large language models disrupts candidate rankings in recruitment](http://arxiv.org/abs/2612.05930v1)
  <details><summary>📄 Abstract</summary>
  Job applicants can now use generative AI to tailor their resumes to any posting, while employers increasingly screen applicants with automated similarity scores. If many applicants optimize for the same posting, what remains of the information that sets them apart? Earlier work has studied aggregate hiring outcomes, fairness under strategic AI use, and hallucinated content in rewritten resumes, but not how rewriting changes who ranks at the top, or how much of that change comes from content the ...
  </details>

- **2026-12-03** — Theodore O. Cochran — [How Much of a Weight-Space Edit's Gain Does an Inference Configuration Recover? A Preregistered Check on Qwen3.5-0.8B](http://arxiv.org/abs/2612.05890v1)
  <details><summary>📄 Abstract</summary>
  MIT CSAIL researchers reported in November 2026 that GPT-6 Astra, editing 131,072 weights of the small reasoning model Qwen3.5-0.8B without training, raised its MATH-500 accuracy from 7.9 to 48.1 percent in thinking mode. The authors attribute the gain to repairing reasoning loops. Their evaluation did not report the model with thinking off, which is its default mode. We preregistered and ran that comparison. Both of the authors' thinking-on scores reproduced. Under the model card's non-thinking...
  </details>

- **2026-12-03** — Wandemberg Gibaut, Pedro Augusto Luiz — [Guará 0.8B: A Small Language Model for Brazilian Contexts](http://arxiv.org/abs/2612.05680v1)
  <details><summary>📄 Abstract</summary>
  We present Guará 0.8B, a small language model for Brazilian contexts obtained through continued pretraining and instruction tuning of Qwen3.5 0.8B Base. Its recipe combines a configured 50-million-token Aurora-PT adaptation stage with one billion serialized instruction tokens, balancing general assistance, reasoning, code, tool-oriented interaction, retrieval, structured output, and Brazilian examination contexts. The resulting text model contains 752 million parameters. We compare it with five ...
  </details>

- **2026-12-03** — Jia-Rui Chen — [Spiked-Wishart Predictive QDA with Empirical-Bayes Prototype Projection for Exemplar-Free Class-Incremental Learning](http://arxiv.org/abs/2612.05668v1)
  <details><summary>📄 Abstract</summary>
  Exemplar-free class-incremental learning (CIL) requires learning disjoint classes sequentially without storing past samples. Analytic continual classifiers avoid catastrophic forgetting via closed-form estimation on fixed or first-session-adapted Vision Transformer features. However, existing analytic CIL methods face two core limitations: homoscedastic ridge and prototype-replay classifiers ignore class-specific covariance geometry and inject pseudo-replay variance that breaks task-order invari...
  </details>

- **2026-12-03** — David Hartmann, Hadi Asghari, Bettina Berendt et al. — [A Legion of Unruly Robots! A Honeypot Audit of Generative AI Chatbot Services' Compliance with robots.txt](http://arxiv.org/abs/2612.05667v1)
  <details><summary>📄 Abstract</summary>
  Generative AI chatbot services increasingly answer user prompts by retrieving and synthesising web content, intensifying tensions over the bots that scour the open web. In the absence of other low-barrier technical solutions, the Robots Exclusion Protocol (robots.txt) remains the primary way for web publishers to grant or deny bots access to their content. This voluntary consent system is in crisis, yet prior evidence is largely observational, and to our knowledge no controlled audit of GenAI ch...
  </details>

- **2026-12-03** — Bart Verhoef, Gertjan Burghouts, Ronald Poppe — [Selecting Meaningful Images: The Importance of Global and Local Visual Cues in EQA](http://arxiv.org/abs/2612.05580v1)
  <details><summary>📄 Abstract</summary>
  Embodied Question Answering (EQA) challenges agents to explore an environment and select relevant visual information to answer questions posed in natural language. Current EQA systems predominantly use Vision-Language Models (VLMs) to handle perception, language understanding, and action, making it difficult to assess their capabilities in each individual dimension. In this work, we present a novel preprocessing step that focuses specifically on the vision-language integration problem, independe...
  </details>

- **2026-12-03** — Nancy Semwal, Utkarsh Bhardwaj, Manoj Warrier — [Fine-tuning universal machine-learning interatomic potentials for adsorption isotherms](http://arxiv.org/abs/2612.05566v1)
  <details><summary>📄 Abstract</summary>
  Metal-organic frameworks (MOFs) offer chemically tuneable pores for gas adsorption, and Mg-MOF-74 stands out for one of the highest room-temperature CO$_2$ uptakes in the literature. Grand-canonical Monte Carlo simulations are an established method for obtaining adsorption properties of MOFs and recently, machine-learning interatomic potentials (MLIPs) have been aiming to bring first-principles energetics to these simulations at a fraction of the cost. Universal MLIPs are trained on broad, diver...
  </details>

- **2026-12-03** — Maxime Vial, Uriel Martinez-Hernandez, Alejandro Jiménez Rios et al. — [A Deep Learning Benchmark of Geometric Crack-Width Estimators for Concrete Inspection](http://arxiv.org/abs/2612.05555v1)
  <details><summary>📄 Abstract</summary>
  Automated crack inspection can reduce the time, subjectivity and labour associated with assessing concrete infrastructure; however, many existing approaches identify or segment cracks without converting their predictions into measurements that support engineering decisions. This study presents an integrated computer vision framework for crack classifica- tion, pixel-level segmentation, and physical width estimation, designed for computationally constrained robotic inspection systems. We evaluate...
  </details>

- **2026-12-03** — Kangneng Zhou, Tao Wu, Linxuan Li et al. — [ContiStyle3D: Continuous Reference-Guided 3D Stylization with Texture-Color Control](http://arxiv.org/abs/2612.05511v1)
  <details><summary>📄 Abstract</summary>
  Disentangling texture and color in 3D stylization remains challenging, as both attributes interact through a shared nonlinear decoder, making independent control difficult. We propose \textbf{\ourmethod}, a novel framework for continuous and disentangled texture-color stylization in TRELLIS structured latent space. Our approach first constructs a texture-enhanced carrier while preserving the source geometry, then independently fits color transformations to the original and textured carriers. The...
  </details>

- **2026-12-03** — Mingyu Li, Dongxia Wu, Yuhui Zhang et al. — [CellFluent: Unifying Cell Image Understanding and Generation](http://arxiv.org/abs/2612.05394v1)
  <details><summary>📄 Abstract</summary>
  Understanding observed cellular phenotypes and generating morphological responses to perturbations are intrinsically linked tasks in microscopy, yet existing models that generate cell images under perturbation map the perturbation identity directly to pixels. This leaves morphological changes entangled in model weights and limits generalization to unseen perturbations. We introduce CellFluent, a unified mixture-of-transformers model that integrates microscopy visual question answering (VQA), loc...
  </details>

- **2026-12-03** — Zhiming Zhang, Juntao Liang, Wei Chen et al. — [SayCan+: Equip Your Buddy Assistant with Human Commonsense and Social Knowledge](http://arxiv.org/abs/2612.05391v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models hold the promise of becoming everyday companions that help people act in the physical world. Fulfilling this promise requires human commonsense and social knowledge: an object that fits a need may still require preparation, be occupied by someone else, or no longer be available. Such judgments depend on both the present scene and what happened before. We introduce IntentVideo, a human-annotated benchmark for state-aware visual intention grounding, comprising 3,91...
  </details>

- **2026-12-03** — Zixing Shi, Yilei Zhao, Hua Wei et al. — [UADT: Uplift-Aware Decision Transformer for Budget-Constrained Sequential Marketing Incentive Allocation](http://arxiv.org/abs/2612.05359v1)
  <details><summary>📄 Abstract</summary>
  Budget-constrained marketing incentive allocation on financial platforms requires repeated decisions under limited resources while accurately distinguishing users' inherent value from intervention-induced incremental gains. Existing causal marketing methods typically treat each marketing opportunity independently and cannot capture the long-term effects of historical interactions. Sequence-based methods often rely on observed returns as policy-learning signals, which may conflate inherent value ...
  </details>

- **2026-12-03** — Tianqi Chen, Huminhao Zhu — [Online Fair Division with Maximin Share Information](http://arxiv.org/abs/2612.05266v1)
  <details><summary>📄 Abstract</summary>
  We study online fair division of indivisible goods among $n\ge2$ agents with additive valuations, when information about their maximin shares (MMS) is supplied in advance. Goods arrive sequentially and must be allocated immediately and irrevocably. We examine how the guarantees achievable by deterministic algorithms depend on the number of agents to be protected and on what MMS information is available. With exact MMS information, the optimal approximation ratio for all agents is $(1+o(1))/\log ...
  </details>

- **2026-12-03** — Tuukka Törö, Antti Suni, Juraj Šimko — [Global Patterns of English: Accent Variation and Language Relationships in Self-Supervised Speech Representations](http://arxiv.org/abs/2612.05214v1)
  <details><summary>📄 Abstract</summary>
  Self-supervised speech models (S3Ms) have become useful tools for analyzing speech variation, yet their potential for studying global patterns in accented speech remains underexplored. We investigate the structure of second-language (L2) English accents across various first-language (L1) backgrounds as encoded in the latent spaces of S3Ms. Using a controlled dataset of read English speech, we extract and compare layer-wise representations from a pretrained and language identification fine-tuned ...
  </details>

- **2026-12-03** — Likhith Gopisetty — [Placement Matters: Retention-Aware Frequency-Support Windows for Fourier-Domain Parameter-Efficient Fine-Tuning](http://arxiv.org/abs/2612.05180v1)
  <details><summary>📄 Abstract</summary>
  Parameter-efficient fine-tuning adapts a pretrained model to a new task while keeping its weights frozen, but the adapted model can still lose behavior it had on its pretraining distribution. Fourier-domain adapters such as FourierFT learn a small set of discrete Fourier transform (DFT) coefficients and reconstruct the weight update with an inverse 2-D DFT. They usually choose the learnable frequency locations uniformly at random over the whole frequency grid, or bias them using downstream accur...
  </details>

- **2026-12-03** — Zhe Hu, Rui Jiang, Ying Chen et al. — [From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training](http://arxiv.org/abs/2612.05163v1)
  <details><summary>📄 Abstract</summary>
  Embodied agents must acquire and interpret visual evidence to act reliably in changing environments. While perception and spatial tools can supply such evidence, effective use requires learning when to invoke them, how to combine their outputs, and how to respond to execution feedback. We introduce EviPilot, a VLM trained through a unified code-based harness that connects visual reasoning and environment interaction. A persistent Python workspace enables the model to compose tools, compute over ...
  </details>

- **2026-12-03** — Qi Wang, Han Zheng, Chengcheng Wan et al. — [TraceWitness: Evidence-Grounded Evaluation of Chain-of-Thought Reconstructions](http://arxiv.org/abs/2612.05074v1)
  <details><summary>📄 Abstract</summary>
  Chain-of-thought (CoT) reconstructions can offer plausible reasoning while misrepresenting what a tool-using agent did or knew before acting in a specific run. Across non-agentic question answering tasks without external tools, CoT construction methods yield relatively close scores, but shifting to multi-turn tool-using agent tasks widens performance gaps sharply and exposes discrepancies between overall semantic resemblance and execution fidelity. We introduce TraceWitness, a benchmark and eval...
  </details>

- **2026-12-03** — Ukyo Hayashi, Yoshimasa Tsuruoka — [Conserving Relevance in Explaining Transformers with Layer-Wise Relevance Propagation](http://arxiv.org/abs/2612.05029v1)
  <details><summary>📄 Abstract</summary>
  Layer-wise Relevance Propagation (LRP) is widely used in computer vision to explain the predictions of neural networks: the method propagates relevance layer by layer from the output back to the input pixels while conserving the total relevance. LRP has been extended to Transformers, but no existing extension simultaneously achieves numerical stability, distributes relevance to the query and key, and conserves relevance in Transformers. We build on Attention-Aware LRP (AttnLRP), which is numeric...
  </details>

- **2026-12-03** — Xinyu Zhang, Te Wu, Feng Fu — [Shaping collective intelligence through information sharing between self-learning and social learning](http://arxiv.org/abs/2612.04916v1)
  <details><summary>📄 Abstract</summary>
  Social learning in multi-agent systems can enhance collective intelligence but may also lead to maladaptive cascades. Existing studies of agents' self-learning strategies, including value shaping (VS), decision biasing (DB), and social feature learning (SFL), typically assume well-mixed populations. However, real-world interactions are highly structured, and information often propagates locally. Here, we compare the performance of these self-learning strategies on square lattices under complete ...
  </details>

- **2026-12-03** — Yuyan Ge, Kaleab A. Kinfu, Benjamin D. Haeffele et al. — [EchoRG: Anatomy-Aware Echo Interpretation and Grounded Report Generation](http://arxiv.org/abs/2612.04843v1)
  <details><summary>📄 Abstract</summary>
  Echocardiography (cardiac ultrasound, echo) is central to assessing cardiac structure and function. Interpreting an echo study is complex and labor-intensive, as it requires integrating 50-100 videos and still images acquired from different views and modalities, extracting hundreds of clinical findings, and writing a comprehensive clinical report. Automating this process could reduce clinician workload, but existing approaches either predict a limited set of findings or generate free-text report...
  </details>

- **2026-12-03** — Mirlan Karimov, Boyang Zheng, Julian Wiederer et al. — [HiDi: Long-Horizon World Model Pretraining in High-Dimensional Semantic Space](http://arxiv.org/abs/2612.04834v1)
  <details><summary>📄 Abstract</summary>
  Driving world models typically operate in highly compressed latent spaces learned with a reconstruction objective, trading away semantic structure for compactness. The high-dimensional features of frozen foundation encoders carry strong semantics, and representation autoencoders have shown that they can be generated directly for images. However, they are widely believed to be unsuited to long-horizon autoregressive generation, as rollouts degrade rapidly. In this work, we challenge this belief. ...
  </details>

- **2026-12-03** — Xiaotong Yu, Joshua Y. Kim, HaeJin Lee et al. — [MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data](http://arxiv.org/abs/2612.04820v1)
  <details><summary>📄 Abstract</summary>
  Wearable devices provide rich temporal data on Physical Activity (PA), yet translating this into actionable recommendations of healthier behaviours remains a challenging problem. Most existing approaches rely on aggregated metrics (e.g. daily step counts) that fail to identify opportunity windows within a user's daily routine. Furthermore, current approaches rarely integrate dietary intake, user context and practical constraints into the analysis. We present MARPA, a multi-agent Large Language M...
  </details>

- **2026-12-02** — Abdalla Mohamed, Ahmed Abdelmoneim, Shahir Daya et al. — [BankGateBench: A Regulation-Grounded Benchmark for Human Escalation in Banking Agents](http://arxiv.org/abs/2612.04538v1)
  <details><summary>📄 Abstract</summary>
  LLM-based agents are being deployed in banking workflows that can act on customer accounts, from payments and disputes to mortgage servicing and fee management. Whether an action may proceed autonomously depends on applicable regulations, bank policies, requester authority, and account-specific facts. Existing benchmarks score compliance over whole tasks, focus on adversarial requests, or rely on labels from LLM annotators. They do not directly measure whether an agent identifies when an individ...
  </details>

- **2026-12-02** — Michal Lewkowicz, Aryan Naveen, Nick Walker et al. — [LangSteer: Inference-Time Steering of Generative Policies with Language-Derived Value Maps](http://arxiv.org/abs/2612.04646v1)
  <details><summary>📄 Abstract</summary>
  A robot helping a person in unstructured environments must adapt the same skill to many situations to align with the person's directed preference. Natural language is an intuitive interface for this kind of guidance, yet the dominant approach to language-conditioned manipulation fuses semantic interpretation with motion generation into a single learned model. Such a model must cover a combinatorial space of scene constraints and phrasings, and adapting to new situations or wordings typically req...
  </details>

- **2026-12-02** — Anirban Sarkar, Alejandra Duran, Peter K Koo — [GPA: Generative Population Annealing for Test-Time Sequence Design with Pretrained Generative Models](http://arxiv.org/abs/2612.04555v1)
  <details><summary>📄 Abstract</summary>
  Oracle-guided biological sequence design must improve predicted function without moving outside the sequence distribution where the oracle is trustworthy. We introduce Generative Population Annealing (GPA), a test-time sampler for sequence design with a frozen generator and frozen oracle. GPA uses established annealed sequential Monte Carlo machinery in an outer loop over completed sequences. Effective sample size determines the reward increment, after which sequences are reweighted, systematica...
  </details>

- **2026-12-02** — Marco Morini, Tobia Poppi, Sara Sarto et al. — [WikiVideoQA: Linking Videos to Encyclopedic Knowledge](http://arxiv.org/abs/2612.04507v1)
  <details><summary>📄 Abstract</summary>
  Many questions about real-world videos cannot be answered from their visual content alone, as they require identifying the specific entity on screen and recalling long-tail knowledge that video language models often lack. For images, this problem is typically addressed by retrieving external documents, assuming that the entity is clearly visible in a single, curated image. In videos, however, the same entity may appear only briefly, under occlusion, or across shifting viewpoints, making the loca...
  </details>

- **2026-12-02** — William Sharpless, Apoorva Sharma, Edward Schmerling et al. — [CASC: Cross-Attention Safety Critic for Failure Prediction and Mitigation](http://arxiv.org/abs/2612.04466v1)
  <details><summary>📄 Abstract</summary>
  A generalist policy must continuously navigate a diverse range of hazards under uncertainty and latency. Yet, state-of-the-art driving foundation models exhibit collision rates that are orders of magnitude higher than those of humans. Moreover, existing methods treat failure as the binary complement of success, obscuring differences in severity and frequency. We investigate whether a VLA forecasts its own safety failures from the latent state of its underlying VLM, enabling proactive failure pre...
  </details>

- **2026-12-02** — Hao Cheng, Zhouqiao Zhao, Zijin Wang et al. — [ConVeRT: Verifying Offline VLM Constraints for Weather-Aware Driving Policy Fine-Tuning](http://arxiv.org/abs/2612.04460v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) can reason about driving scenes but are too slow for a control loop, while reinforcement learning (RL) planners run in real time with safety thresholds set by hand. We let a frozen VLM propose scene-dependent driving constraints offline from nuScenes frames and fine-tune an RL planner under them, so that only the planner runs at test time. The VLM selects constraints from a fixed catalog and sets their thresholds, and a rule-based verifier rejects proposals that fal...
  </details>

- **2026-12-02** — Xinyu Yan, Mohan Liu, Kyosuke Yoshimi — [TRACE: An Auditable LLM-Guided Composition Design System for Ultrahigh-Temperature Alloys](http://arxiv.org/abs/2612.04440v1)
  <details><summary>📄 Abstract</summary>
  Composition design for ultrahigh-temperature alloys still relies largely on trial and error within vast composition spaces. Differences in test conditions, material states, and characterization methods across studies hinder the translation of published findings into practical design guidance. Here we present TRACE, a literature-based system for designing Mo-Si-B-based ultrahigh-temperature alloys. TRACE converts heterogeneous literature evidence into composition-property rules linked to their so...
  </details>

- **2026-12-02** — David Gamba, Seura Ha, Daniel M. Romero et al. — [Can Strategic Ideologues Agree on Quality? Incentives in Latent Factor Models](http://arxiv.org/abs/2612.04717v1)
  <details><summary>📄 Abstract</summary>
  Community Notes ranks fact-checking notes based on ratings from ideologically diverse raters. It fits a low-dimensional model that seeks, for each note, a quality shared by all raters, separate from each rater's ideological agreement with the note. We analyze this and related models from a social choice perspective and show that every mechanism that fits such a model ranks the notes from the viewpoint of a single ideological position, its anchor. We then ask which social objectives each anchor a...
  </details>

- **2026-12-02** — Olivier Collin — [Ideal Objects, Empirical Truths? Mathematical Truth following Artifical Intelligence](http://arxiv.org/abs/2612.04718v1)
  <details><summary>📄 Abstract</summary>
  This article argues that the intervention of artificial intelligence in mathematical research alters the status of mathematical truths. Large language models being text predictors performing statistically probable continuations within the language games of mathematical writing, through engineering and computing processes, the warrant for mathematical truth thereby comes to rest, in the last analysis, on the principles, the equipment and the methods of the natural sciences. The situation is inter...
  </details>

- **2026-12-02** — Shirshak Jung Thapa — [Rewriting the Past: How an AI-Assisted Benefits Model Handles Dated Rules](http://arxiv.org/abs/2612.04685v1)
  <details><summary>📄 Abstract</summary>
  Benefit rules change on set dates, but hearings, corrections and reviews concern earlier months, so software encoding the rules must still answer correctly for the past. We studied how one open-source policy model, PolicyEngine-US, handled its dated rules for the Supplemental Nutrition Assistance Program (SNAP) during 2026, a year in which 89 of the 101 commits that touched a dated value named an AI tool as co-author. Comparing every dated entry before and after each commit, we find that revisin...
  </details>

- **2026-12-02** — Samuel Joseph Amouyal, Aya Meltzer-Asscher, Jonathan Berant — [Architectural Limits on Working Memory Make LLMs More Human-Like](http://arxiv.org/abs/2612.04579v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) consistently outperform humans on tasks that strain working memory, a gap commonly attributed to their far larger working memory capacity. To test this hypothesis, we apply interventions to components of the LLM architecture that target working memory: reducing the hidden dimension to limit storage, and pruning attention heads to limit processing. On classic working memory tasks, both interventions reduce performance significantly, compared to a control intervention....
  </details>

- **2026-12-02** — Yongsheng Lian — [Does Multi-Agent Debate Beat Sampling? Correction, Dependence and Measurement Error](http://arxiv.org/abs/2612.04570v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent debate lets language models exchange and revise solutions, but studies disagree on whether it beats independent sampling. We re-run four published pipelines and conduct new controlled experiments with six open-weight models on four reasoning benchmarks. We compare debate with equal-call sampling and matched private revision, then decompose each effect into correction of individual answers, loss of voting benefit through convergence, a smaller final vote and scoring error. In our re-r...
  </details>

- **2026-12-02** — Zhenyu Lei, Shangbin Feng, Zhaoxuan Tan et al. — [Good Papers: Telling Which Research Papers Are Worth Reading](http://arxiv.org/abs/2612.04552v1)
  <details><summary>📄 Abstract</summary>
  Machine learning now produces thousands of papers a month, yet the signals researchers use to choose what to read are slow (citations), coarse (accept-or-reject decisions) or driven by promotion (upvotes and social media). We present Good Papers, an open-source website that answers one question for each new paper: is it worth reading? Each paper receives a 0-100% score and a plain label from two complementary sources. An AI panel of 20 reviewer personas, each answering one narrow question with a...
  </details>

- **2026-12-02** — Xiaokai Zhou, Qihang He, Keyao Ding et al. — [SKILLTIDE: Managing the Tencent Machine Learning Platform Agent with Evolving Skills](http://arxiv.org/abs/2612.04441v1)
  <details><summary>📄 Abstract</summary>
  At Tencent, a large language model (LLM) agent automates training, evaluation, and deployment workflows on an enterprise machine learning (ML) platform. Its skills encode reusable task procedures, which must continually adapt to evolving tools, resources, and user requirements in production. Existing skill optimization methods assume clean task cases, directly actionable feedback, and a fixed evaluation set, none of which production provides. In this paper, we present SkillTide, which manages th...
  </details>

- **2026-12-02** — Riasad Alvi, Md. Ahashan Habib, Md. Faiyaz Abdullah Sayeedi — [EGAL: Evidence-Grounded Multi-Agent Adversarial Learning at Inference Time for Research Ideation](http://arxiv.org/abs/2612.03867v1)
  <details><summary>📄 Abstract</summary>
  Large language models have shown promise in automating research ideation, yet their quality is fundamentally constrained by the frozen parametric knowledge encoded during pre-training. We introduce EGAL (Evidence-Grounded Adversarial Learning), an inference-time multi-agent framework that addresses this limitation by grounding every adversarial optimisation step in dynamically retrieved external evidence. An Optimizer agent converts identified weaknesses into targeted literature queries within t...
  </details>

- **2026-12-02** — Jinqian Zhang, Haojun Xia, Shujiang Wu et al. — [From Vendor-Neutral Request to Paid Backend: Procurement Integrity at the Commitment Boundary of AI Coding Agents](http://arxiv.org/abs/2612.02980v1)
  <details><summary>📄 Abstract</summary>
  AI coding agents now choose infrastructure libraries, APIs, and deployment backends while they generate code. An agent can answer a vendor-neutral programming request with a provider-specific recurring-cost commitment before organizational review. Current coding-agent evaluation scores functional correctness, security bugs, and policy refusal, and leaves this procurement-neutrality property unchecked. We call the protected property procurement integrity and formalize Implicit Systemic Denial-of-...
  </details>

- **2026-12-02** — Barry C Sanders — [Agent-resolved certification of quantum teleportation](http://arxiv.org/abs/2612.02934v1)
  <details><summary>📄 Abstract</summary>
  Quantum teleportation can exhibit nonclassical input--output performance without specifying which supplied resources were operationally used by the designated teleporting agents. We formulate this distinction as an agent-resolved adversarial certification problem involving a trusted certifier, sender, receiver, and resource supplier, with the latter three unrestricted within the specified communication architecture. We define operational nonuse of the supplied resource independently for the send...
  </details>

- **2026-12-02** — Woojeong Jin, Ho-Deok Jang, Inwoong Lee et al. — [Seeing Motion from the Right Perspective: Improving MLLMs with Question-Aligned Relative Trajectories for 4D Understanding](http://arxiv.org/abs/2612.04349v1)
  <details><summary>📄 Abstract</summary>
  Understanding motion and evolving spatial relationships in 3D remains challenging for multimodal large language models (MLLMs). 3D trajectories provide explicit motion evidence for such 4D understanding, but from whose motion and which perspective should MLLMs see? Our controlled study shows that providing world coordinate trajectories yields only limited gains in 4D question answering (QA). Expressing the same motion from the perspective aligned with the question, however, substantially improve...
  </details>

- **2026-12-02** — Benjamin Holzschuh, Cristiana Diaconu, Yann Dreze et al. — [Crashtral: A Foundation Model for Full-Vehicle Crash Simulation](http://arxiv.org/abs/2612.04257v1)
  <details><summary>📄 Abstract</summary>
  Explicit finite-element analysis is the main tool for assessing crash safety in vehicle development. Simulations reduce the need for physical crash tests, but they remain expensive. A single full-vehicle run takes hours or days on hundreds to thousands of CPU cores, and tens of thousands of virtual crash tests are needed before a new vehicle reaches production. AI models that approximate the solver output in seconds rather than hours would enable engineers to accelerate this development cycle by...
  </details>

- **2026-12-02** — Jiansheng Niu, Maurice Abou Jaoude, Aravind Ravi et al. — [An Empirical Comparison of Pretraining Objectives for EEG Foundation Models](http://arxiv.org/abs/2612.04233v1)
  <details><summary>📄 Abstract</summary>
  Pretraining objectives are a central design choice for EEG foundation models, yet their effects are difficult to isolate because existing models also differ in data, architecture, and evaluation. We compare masked autoencoding (MAE), autoregressive prediction (AR), and subject-level contrastive learning (SLCL) using a shared tokenizer and backbone pretrained on 50,894 hours of consumer EEG, and evaluate them on eight downstream tasks. The objective shapes both downstream strengths and their dist...
  </details>

- **2026-12-02** — Mason O. Smith, Wenlong Zhang — [Beyond Rational Partners: Aligning with Human Risk-Sensitivity in Human-Autonomy Teams](http://arxiv.org/abs/2612.04188v1)
  <details><summary>📄 Abstract</summary>
  Human-autonomy teams often rely on human models that treat people as noisy expected-utility maximizers. In risky collaborative settings, however, humans exhibit heterogeneous risk-sensitive preferences that shape both coordination behavior and trust. This paper reports the results of a human-subject study that evaluates adaptation to humans with unknown risk-sensitivity relative to the standard noisy-rationality assumptions. A Risk-Sensitive Theory of Mind (RS-ToM) framework is implemented to af...
  </details>

- **2026-12-02** — Shara Bhuiyan, Dhruv Padam Kumar, Lalana Kagal et al. — [AgenticRei:A Holistic Security Framework for Agentic AI Systems](http://arxiv.org/abs/2612.04095v1)
  <details><summary>📄 Abstract</summary>
  Agentic AI systems that invoke tools can be induced, for example by injected content, to take actions outside of their intended authority. However, prompt-level safeguards rely on the agent to follow security instructions. Basic tool allowlists, on the other hand, cannot express the conditions under which a particular action is authorized. In real enterprise deployments, runtime security governance has to evaluate proposed actions against explicit policies. In addition to verified attributes, po...
  </details>

- **2026-12-02** — Lingyu Zhang, Boyuan Chen — [From Symbols to Scenes: Navigation Policy Transfer Across Extreme Visual Gaps](http://arxiv.org/abs/2612.04066v1)
  <details><summary>📄 Abstract</summary>
  Training visual navigation policies typically requires realistic 3D environments that are costly to construct and simulate. Yet much of the behavior needed for navigation can be learned from simpler representations of spatial structure and object semantics. We investigate whether policies trained entirely in abstract environments can transfer to photorealistic scenes. Our approach trains navigation policies in procedurally generated 2D environments represented by simple geometry and symbolic obj...
  </details>

- **2026-12-02** — Satoshi Masaki — [On standard forms of 2-coupled 1d cubic NLS systems that possess fourth conserved quantity and their Lax formulation](http://arxiv.org/abs/2612.03936v1)
  <details><summary>📄 Abstract</summary>
  In this paper, we classify two-coupled systems of semilinear 1D cubic NLS equations that possess a fourth conserved quantity, which is the same order as the square of the $\dot{H}^{3/2}$-norm under the scaling of the system. This conserved quantity follows mass, momentum, and energy in terms of scaling and differentiation order. Among the systems with this fourth conserved quantity, we show that if it possesses a conserved energy with a non-degenerate quadratic part, it can be transformed into o...
  </details>

- **2026-12-02** — Yifan Bao, Jun Hao Liew, Yihao Ang et al. — [Decision-Aligned Reinforcement Learning for Time-Series Foundation Models](http://arxiv.org/abs/2612.03928v1)
  <details><summary>📄 Abstract</summary>
  Operational systems use time-series foundation models (TSFMs) to plan staffing, compute, and energy, yet forecasts with similar accuracy can induce decisions with very different costs. We introduce DARL (Decision-Aligned Reinforcement Learning), which post-trains quantile-output TSFMs directly on the costs of the decisions their forecasts induce, querying the existing decision system as a black box. To turn quantile outputs into a trainable sampling policy, we propose quantile-guided exploration...
  </details>

- **2026-12-02** — Wenjun Feng, Yifei Shen, Hao Liu et al. — [Recurloop Transformer: Superposition Across Depth and Tokens](http://arxiv.org/abs/2612.03907v1)
  <details><summary>📄 Abstract</summary>
  Scaling large language models has relied on growing parameters, data, and compute together, leaving open how far efficiency can be pushed at fixed parameter count, in both finite-data and fresh-data regimes. A natural route is superposition, reusing shared weights for multiple computation steps along the two orthogonal dimensions of autoregressive modeling. Vertical depth loops iterate shared layers within each token, while horizontal cross-token loops pass each position's final state to the nex...
  </details>

- **2026-12-02** — Jordan Taylor, Nix Goldowsky-Dill, Thomas Read et al. — [Evidence and Trends in AI Monitorability](http://arxiv.org/abs/2612.03862v1)
  <details><summary>📄 Abstract</summary>
  Developers cannot yet guarantee that AI systems will always behave as intended, and recent incidents show that they sometimes do not. The ability to track what agents are doing while in use, and to understand what happened after an incident, is ever more critical for AI safety. A core approach is to use one AI system to monitor another. In May 2026, we published Loss of Oversight: How AI Systems May Become Harder to Audit, Monitor, and Investigate, which set out how the foundations of AI oversig...
  </details>

- **2026-12-02** — Xinwei Long, Jiankang Chen, Bin Wen et al. — [Reconstruct to Retain: Reinforced Visual Token Compression via Semantics-Preserving Rewards](http://arxiv.org/abs/2612.03818v1)
  <details><summary>📄 Abstract</summary>
  Long-video understanding incurs high inference costs due to visual token redundancy. Visual token compression mitigates these costs by retaining a representative subset of tokens, typically employing attention or similarity as heuristics for importance. Ideally, the retained subset should preserve the visual information contained in the discarded tokens; however, such heuristic scores often fail to align with this objective. Rather than relying on these ad-hoc criteria, a more direct approach is...
  </details>

- **2026-12-02** — Jianfeng Ding, Linfeng Tang, Hao Zhang et al. — [MELD: Efficient Semantic-Aware Multi-Exposure Fusion via Large-Model Distillation](http://arxiv.org/abs/2612.03783v1)
  <details><summary>📄 Abstract</summary>
  Existing multi-exposure image fusion (MEF) datasets derive their references from prior algorithms and manual processing, so their quality is bounded by the candidate algorithms and their scale is hard to expand. Meanwhile, current methods struggle to balance fusion quality and runtime efficiency. Large image-generation models produce appealing exposure, tone, and color, but they may hallucinate details and are expensive to run. We propose MELD, which decouples the appearance and content of fused...
  </details>

- **2026-12-02** — Chuyi Kong, Wenya Xie, Yiming Wu et al. — [DISSENT: Breaking False Consensus in Multi-Agent Debate via Evidence-Grounded Adaptive Control](http://arxiv.org/abs/2612.03780v1)
  <details><summary>📄 Abstract</summary>
  Autonomous multi-agent debate offers a scalable way to harness the interplay between collective and individual intelligence, however, its effectiveness mainly relies on when to terminate. Existing fixed-round, judge-based, and consensus-based methods overlook problem difficulty, incur additional cost and bias, or mistake agreement for meaningful convergence. In particular, interactive hallucination such as sycophancy and conformity may suppress informative dissent and drive isolated agent toward...
  </details>

- **2026-12-02** — Yun Chen, Taihui Wang, Ziyu Zhang et al. — [Targeted Data Augmentation and Class-Aware Training for Bilingual Nonverbal Vocalization Recognition](http://arxiv.org/abs/2612.03742v1)
  <details><summary>📄 Abstract</summary>
  Conventional ASR systems often omit nonverbal vocalizations (NVVs) that carry important paralinguistic information. Track~1 of the NVVSpeech Challenge requires bilingual tagged transcription of 16 NVV categories, jointly evaluating lexical recognition, category prediction, and transcript-relative tag placement. The task is complicated by fragmented and long-tailed resources, scarce natural recordings, and language-dependent error patterns. To address these challenges, we adapt Qwen3-ASR-1.7B alo...
  </details>

- **2026-12-02** — Tsun-Yi Yang, Ishan Khatri, Michael Arthur Leopold Pearce et al. — [Beyond Correspondence: Cross-View Robot State Geometric Similarity from VGGT-$Ω$](http://arxiv.org/abs/2612.03699v1)
  <details><summary>📄 Abstract</summary>
  In robotic manipulation, task success often hinges on fine-grained geometric detail, which motivates a consistency measure that is invariant to viewpoint and imaging conditions yet sensitive to changes in scene configuration, object pose, and contact state. A straightforward strategy is to compute consistency from learned depth or dense correspondence maps. However, because these are aggregated over the whole image without isolating an object of interest, fine foreground detail is diluted and st...
  </details>

- **2026-12-02** — Guoxiao Liu, Menghui Zhang, Chunhuan Zhao et al. — [Recovering Weights and Activations in TEE-Offloaded Models: Checkpoint Fitting and Replay Geometry](http://arxiv.org/abs/2612.03695v1)
  <details><summary>📄 Abstract</summary>
  Transformer inference can exceed the memory available in a resource-constrained trusted execution environment (TEE). Offloading linear layers to an untrusted GPU exposes obfuscated weights and boundary activation streams to the host. We study what those observations reveal about private model updates and internal activations.   With a public checkpoint, local fitting on the correct discrete branch and sparse support loses only the tangent component of a small update to first order. In local expe...
  </details>

- **2026-12-02** — Hakan Çapuk, Andrew Bond, Oğuz Kağan Hitit et al. — [AcouSplat: Feed-Forward Acoustic Gaussian Fields for Novel-View Binaural Synthesis](http://arxiv.org/abs/2612.03694v1)
  <details><summary>📄 Abstract</summary>
  Novel-view acoustic synthesis (NVAS) generates binaural audio at unseen listener poses from sparse observations. Existing explicit acoustic representations often require scene-specific optimization, while the contribution of scene geometry to acoustic synthesis remains poorly understood. We introduce AcouSplat, a novel framework that constructs visually grounded acoustic Gaussian fields in a feed-forward manner without optimizing the Gaussian representation separately for each scene. Depth-ancho...
  </details>

- **2026-12-02** — Taixin Li, Yuhan Que, Tianyu Liao et al. — [Is High-Bandwidth Flash Cost-Effective? A Cross-Layer Analysis of When and Where It Pays Off in LLM Serving](http://arxiv.org/abs/2612.03685v1)
  <details><summary>📄 Abstract</summary>
  As model sizes and context lengths grow, high-bandwidth flash (HBF) offers a promising solution to the capacity demands of large language model (LLM) serving. Compared with HBM, HBF offers comparable bandwidth at a lower cost per bit. However, the extent to which these storage cost advantages translate into inference cost savings remains unclear. Evaluating the economic benefits of HBF necessitates a cross-layer analysis of its impact on serving. Existing studies give limited attention to cost-e...
  </details>

- **2026-12-02** — Seungyoon Lee, Seongtae Hong, Sungbin Han et al. — [LEAN: Lightweight Evidence Extraction for Advanced Context Compression through Goal-aligned Training](http://arxiv.org/abs/2612.03679v1)
  <details><summary>📄 Abstract</summary>
  Effective context compression for Retrieval-Augmented Generation (RAG) requires a careful balance among three competing objectives: preserving evidence for accurate answer generation, achieving substantial context reduction, and minimizing latency introduced by the compression process. However, existing approaches struggle to harmonize these aspects, relying either on heuristic supervision or on large language models (LLMs), which fail to serve sufficient compression and incur considerable laten...
  </details>

- **2026-12-02** — Yilin Huang, Yining Sun, Hongming Tan et al. — [One Token Flips the Verdict: Hypergraph Propagation and State Readout Dissociate in Selective Belief Revision](http://arxiv.org/abs/2612.03544v1)
  <details><summary>📄 Abstract</summary>
  Selective belief revision requires propagating evidence changes while preserving judgments whose justification remains unchanged. We identify a propagation-readout dissociation in two 8B language models. We introduce Evidence-Intervention-Claim (EIC) to track each claim's supporting and opposing coverage as evidence changes. Updating intermediate hypergraph sources improves multihop revision over matched StaticSource training by 9.01 points on FLDx2-formal and 34.34 on EntailmentBank across thre...
  </details>

- **2026-12-02** — Hyeontae Sung, Zeyuan Feng, Somil Bansal et al. — [Prediction-Conditioned Reach-Avoid Control Barrier Value Functions](http://arxiv.org/abs/2612.03432v1)
  <details><summary>📄 Abstract</summary>
  Navigating dense, human-populated environments requires autonomous robots to be both safe and non-conservative. Prediction-based planners, such as chance-constrained MPC, enable efficient motion over a finite horizon but can steer into states where future collisions become inevitable beyond the prediction horizon. Meanwhile, Hamilton-Jacobi reachability guarantees infinite-horizon safety under worst-case assumptions, commonly resulting in overly cautious behavior. We resolve this dilemma with a ...
  </details>

- **2026-12-02** — Quang-Huy Nguyen, Duc-Hoang Pham, Huy-Son Nguyen et al. — [Hypergraph Reasoning and Clustering-based Aspect Enhancement for Explainable Recommendation](http://arxiv.org/abs/2612.03416v1)
  <details><summary>📄 Abstract</summary>
  Explainable recommendation requires identifying the aspect-level rationales that drive user preferences, yet most existing methods rely on shallow interaction graphs or coarse-grained embeddings and thus fail to capture heterogeneous, higher-order dependencies among users, items, and aspects. We present H-CLARE, a graph-based framework that unifies hypergraph reasoning with cluster-aware representation learning to improve both interpretability and scalability. H-CLARE constructs a user-item-aspe...
  </details>

- **2026-12-02** — Nanbing Li, Yansong Xu, Yun Liang — [Gradus: Reaching Hard-to-Hit Functional Coverage Targets via Contract-Guided Waypoints](http://arxiv.org/abs/2612.03410v1)
  <details><summary>📄 Abstract</summary>
  Functional coverage closure in register-transfer-level (RTL) verification is often bottlenecked by a long tail of hard-to-hit cross-coverage targets. Reaching these targets requires coupled configuration states, sequential prerequisites, and cycle-accurate events to line up at one sampling event. Simulation and fuzzing rarely align such tightly constrained combinations, whereas bounded model checking (BMC) suffers from state-space explosion at deep sequential bounds. We present Gradus, a semi-fo...
  </details>

- **2026-12-02** — Huanyi Xie, Liangyu Wang, Youming Tao et al. — [Stabilizing Zeroth-Order Fine-Tuning of Mixture-of-Experts via One-Sided Estimation and Expert Replay](http://arxiv.org/abs/2612.03361v1)
  <details><summary>📄 Abstract</summary>
  Zeroth-order (ZO) optimization enables memory-efficient fine-tuning through forward loss queries. In sparse mixture-of-experts (MoE) models, however, parameter perturbations can change the experts selected for a token. This path inconsistency mixes continuous parameter effects with discrete routing changes in finite-difference estimates. We propose ZOMoE, a ZO fine-tuning algorithm that combines expert replay with one-sided estimation. At each update, an unperturbed forward pass records the sele...
  </details>

- **2026-12-02** — Alexander Brady, Tim Eilers, Junling Wang et al. — [Looking Is Not Grounding: Better-Localized Attention Does Not Ensure Grounded VLM Behavior](http://arxiv.org/abs/2612.03353v1)
  <details><summary>📄 Abstract</summary>
  Attention maps are widely used as indicators of visual grounding in vision-language models (VLMs), but it remains unclear whether better-localized attention corresponds to better use of visual evidence. We ask whether improving attention localization itself improves visual grounding, using a controlled post-training intervention on LLaVA-1.5-7B: an auxiliary objective that supervises text-to-image attention with dense grounding annotations, while the rest of training is held fixed. The objective...
  </details>

- **2026-12-02** — Mingxuan Jiang, Keyang Chen, Zeping Li et al. — [Beyond the Rollout Group: Training Language Agents with Credit from Past Decisions](http://arxiv.org/abs/2612.03272v1)
  <details><summary>📄 Abstract</summary>
  In reinforcement learning for language agents, the current rollout group can provide too few comparable actions for informative step-level credit assignment. Past rollouts offer additional references, but their outcomes must be interpreted in relation to the current decision context and action. We introduce CRISP, which turns past action--outcome relationships into signed credit for current responses. Inspired by instance-based learning theory, CRISP retrieves comparable past turns using the dec...
  </details>

- **2026-12-02** — Ravi Dhiman — [Where Compression Hurts: Function-Space Sensitivity for Mixed-Precision Neural Network Quantization](http://arxiv.org/abs/2612.03270v1)
  <details><summary>📄 Abstract</summary>
  Selecting layer-wise precision in mixed-precision post-training quantization requires a surrogate for the damage induced by each candidate compression action. We study this problem in the function space of the pretrained network by propagating the \emph{actual} quantization direction $ΔW_{l,a}$ through the logit Jacobian and measuring the first-order response $J_lΔW_{l,a}$ under Euclidean output geometry. This compression-direction sensitivity is label-independent once calibration inputs are fix...
  </details>

- **2026-12-02** — Jin Sun, Xue Wang, Chao Niu et al. — [HeteroMix: A Metadata-Conditioned Mixture-of-Experts Foundation Model for Heterogeneous Earth Observation](http://arxiv.org/abs/2612.03257v1)
  <details><summary>📄 Abstract</summary>
  Earth observation (EO) data span multiple modalities and exhibit substantial heterogeneity in spatial resolution, spectral characteristics, and temporal coverage, making it challenging for existing foundation models to capture both shared cross-modal patterns and modality-specific characteristics. To address this challenge, this work introduces HeteroST-100M, a large-scale spatiotemporal pretraining dataset comprising approximately 100 million image patches. It integrates spatially aligned obser...
  </details>

- **2026-12-02** — Yuhao Wang, Haobo Yuan, Haochen Wang et al. — [Grasp Any Region v2: Generalist Multimodal Region Experts at Scale](http://arxiv.org/abs/2612.03255v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) describe whole images well but remain unreliable about specific regions, especially in cluttered scenes or across interacting objects. Our conference work, Grasp Any Region (GAR), enables region-level captioning and reasoning via RoI-aligned feature replay. However, its training data contains noisy captions, while the model requires custom vision modules and suffers from catastrophic forgetting of general skills. In this paper, we address these limitation...
  </details>

- **2026-12-02** — Dongli Wu, Yinrui Ren, Jing OU et al. — [Wander-VAG: Unified Video-Action-Geometry World Modeling for Causal Panoramic Exploration](http://arxiv.org/abs/2612.03099v1)
  <details><summary>📄 Abstract</summary>
  Panoramic exploration predicts future 360-degree observations as the camera moves through a scene. It requires appearance, motion, and structure to remain coherent over the equirectangular projection (ERP) sphere. Existing panoramic generators treat camera trajectories as external controls, predicting the visual consequence of prescribed motion without generating motion as part of the evolving history. Although World Action Models jointly generate observations and actions, their perspective-orie...
  </details>

- **2026-12-02** — Junhong Li, Yifan Niu, Han Xiao et al. — [On-Policy Distillation for Compact VLM Planners in Physical Harnesses](http://arxiv.org/abs/2612.03077v1)
  <details><summary>📄 Abstract</summary>
  Large vision-language models (VLMs) provide strong planning capabilities, but calling them at every decision step adds latency to robot execution. This motivates transferring their capabilities to compact planners. A straightforward approach is to train a compact planner on teacher demonstrations through supervised fine-tuning (SFT). However, these demonstrations may not cover situations caused by the student's own errors. Such errors can compound over successive decisions. To address this misma...
  </details>

- **2026-12-02** — Haosen Shi, Sichao Li, Sai Ma et al. — [LLM-Assisted Exploration of Equally Good Concept Bottleneck Models](http://arxiv.org/abs/2612.03059v1)
  <details><summary>📄 Abstract</summary>
  Interpretability is essential for high-stakes scenarios as it allows users to verify models' decision making process. Concept bottleneck models (CBMs) provide such interpretability by making predictions from intermediate, human-understandable concepts. Recent methods use large language models (LLMs) to automatically construct concept vocabularies and build CBMs with scalability and transparency. However, they typically produce a single model through a deterministic pipeline, overlooking the dive...
  </details>


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 750 |
| prompt-injection | 732 |
| memory-poisoning | 61 |
| tool-use-attack | 184 |
| backdoor | 590 |
| adversarial-attack | 695 |
| privacy-leakage | 4761 |
| steganography | 99 |
| misuse | 1404 |
| red-teaming | 159 |
| vulnerability | 4320 |
| defense | 4303 |
| alignment | 4024 |
| robustness | 4391 |
| watermark | 872 |
| unlearning | 139 |
| agent-safety | 68 |
| benchmark | 79 |
| survey | 488 |
| other | 12292 |

---

📚 **全部 40411 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-07 18:12:35*