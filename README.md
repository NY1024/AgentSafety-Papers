<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-42951-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-22 06:10 ｜ **论文总数 / Total Papers**: 42951（近 30 天 / Recent 30 days: 4735）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 42951 篇论文（含摘要、分类筛选、搜索）/ View all 42951 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 778
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 768
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 62
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 194
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 611
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 714
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4891
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 106
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1475
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 166
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4568
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4602
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4256
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4672
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 952
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 148
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 72
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 83
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 521
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 13312

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 4735 篇，完整 42951 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 4735 papers from the last 30 days (with date, authors & abstract). For the full list of 42951 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 8 papers

- **2026-12-20** — Wei Zhai, Xiang Liu, Ziwei Li et al. — [PORT: Plug-In Capability Transfer Across Model Families](http://arxiv.org/abs/2612.32946v1)
  <details><summary>📄 Abstract</summary>
  Can a capability learned by one language model be transferred to a different model family and used there without retraining? Cross-family transfer typically requires retraining the target model, constructing a separate converter for each pair of models, or relying on a shared output space. We present PORT, which packages a capability as a self-contained, plug-in module rather than as behavior fused into a host model. Built once, the module produces predictions directly in a frozen target model's...
  </details>

- **2026-12-19** — Niccolò Ronchetti — [Breaking and Hardening Activation-Probe Monitor Cascades on Open-Weight Reasoning Models](http://arxiv.org/abs/2612.32344v1)
  <details><summary>📄 Abstract</summary>
  A promising way to monitor language models cheaply is a two-stage cascade: a lightweight probe inspects internal activations during inference and escalates only suspicious turns to an LLM safety judge. While these cascades catch most static jailbreaks on hosted models, we test whether they hold up on open-weight reasoning models (DeepSeek-R1-Distill-Llama-8B and Qwen3-4B) paired with a frontier judge (gemini-4-hydrogen) and StrongREJECT compliance evaluator (gemini-4-neon).   We find that standa...
  </details>

- **2026-12-19** — Zesheng Shi, Yuxuan Zhou — [DISA: A Depth-Indexed Safety Audit for Looped Language Models](http://arxiv.org/abs/2612.32176v1)
  <details><summary>📄 Abstract</summary>
  Looped language models reuse a weight-tied block across recurrent steps, so the loop count $d$ is an inference-time knob that also moves safety behaviour. Prior work shows that refusal degrades under fewer loops and that jailbreak success varies with depth, but compares each depth against one reference direction and within one architecture. We introduce \textbf{DISA} (Depth-Indexed Safety Audit), a single protocol that reads the same depth-indexed hidden-state trace through a geometric probe, a ...
  </details>

- **2026-12-19** — Hongyu Yan, Ming Jin — [See but Don't Say: Layer-Asymmetric Attention Gating for LLM Safety Editing](http://arxiv.org/abs/2612.32019v1)
  <details><summary>📄 Abstract</summary>
  A language model can begin a helpful answer and drift into unsafe content before it ends. The ideal correction is local, retracting the unsafe span and continuing with a safe answer that still serves the request rather than refusing. This correction runs into a conflict: a faithful safe rewrite must engage with the unsafe content to see why it is unsafe, yet that same engagement is what makes the content available to re-emit. The conflict bites since safety alignment is shallow, reshaping only t...
  </details>

- **2026-12-18** — Mengqi He, Xin Shen, Xinyu Tian et al. — [One Calibration, Many Requests: Amortized Black-Box Multimodal Jailbreaking via Cross-Model Refusal Coordinates](http://arxiv.org/abs/2612.30987v1)
  <details><summary>📄 Abstract</summary>
  Multimodal foundation models couple visual and textual information, which can make jailbreak behavior transferable across architectures. Many universal attacks rely on surrogate-side optimization without target-specific adaptation, whereas query-based black-box methods often require fresh target queries for every request. We study whether open models can provide a reusable low-dimensional interface for a stricter setting: one calibration on a closed target, followed by reuse of the same multimod...
  </details>

- **2026-12-17** — Hongyi Miao, Jun Jia, Wei Sun et al. — [VLMVaccine: A Defense Against Jailbreak Attacks on Vision-Language Models Preserving Legitimate Functionality and Inference Efficiency](http://arxiv.org/abs/2612.28757v1)
  <details><summary>📄 Abstract</summary>
  Compared with text-only large language models, vision-language models support visual perception through multimodal inputs, but this capability also expands the attack surface for jailbreak attacks. Existing jailbreak defenses for VLMs achieve defensive effectiveness at the expense of practical deployability. In this paper, we first redefine the objective of jailbreak defenses as a balanced triangular trade-off among strong defensive effectiveness against jailbreak, preservation of legitimate fun...
  </details>

- **2026-12-17** — Dat Nguyen, Thong Bach, Truyen Tran — [Two-Stage Hidden-State Safety Monitoring for Masked Diffusion Language Models](http://arxiv.org/abs/2612.28745v1)
  <details><summary>📄 Abstract</summary>
  Masked diffusion language models such as LLaDA and Dream decode tokens in parallel under bidirectional attention, exposing even preference-aligned models to prefilled response anchors and masked prompt-slot attacks with 64-84% attack success rates. Existing inference-time defences either miss these attacks, degrade benign utility via prompt remasking, or monitor only final-layer states that weaken under anchor prefilling. We present a two-stage hidden-state monitor trained strictly on natural pr...
  </details>

- **2026-12-17** — Quanchen Zou, Guojun Li, Haowen Dai et al. — [AdvCoT: Jailbreaking LLMs through Reasoning Trajectory Hijacking](http://arxiv.org/abs/2612.28030v1)
  <details><summary>📄 Abstract</summary>
  Modern Large Language Models (LLMs) undergo extensive safety alignment to refuse malicious requests, yet this process creates a fundamental tension between harmlessness and in-context instruction following. While contemporary alignment is highly effective against direct zero-shot queries, it remains vulnerable when harmful goals are embedded within structured reasoning patterns. Specifically, an LLM's autoregressive tendency to preserve in-context reasoning schemas can dominate its post-training...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 5 papers

- **2026-12-19** — Mengxiao Wang, Nitesh Saxena — [PhantomMail: Misleading LLM Email Assistants with Hidden Text and Impostor Replies](http://arxiv.org/abs/2612.32569v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) assistants now read the user's Gmail, summarize it and draft replies. Prior work treats the risk as prompt injection, in which an email carries an instruction that hijacks the assistant, and defenses detect or demote such instructions. However, the assistant does not read the email that the user sees, and an email that asks for nothing can still mislead it. In this paper, we present PhantomMail, two attacks that carry no instruction: a false fact hidden in invisible HT...
  </details>

- **2026-12-19** — Haowen Pan, Xun Yang, Rong Dai et al. — [Surrogate-Based Protection Against System Prompt Leakage in Third-Party LLM Services](http://arxiv.org/abs/2612.32338v1)
  <details><summary>📄 Abstract</summary>
  System prompts play a critical role in guiding the behavior of large language models (LLMs), yet they remain highly vulnerable to prompt leakage attacks that attempt to extract hidden instructions. Existing defense methods, such as defensive prompting and output filtering, typically rely on direct access to system prompts, which is impractical in many real-world scenarios, particularly in third-party LLM services and emerging prompt marketplaces where prompts are proprietary and inaccessible. To...
  </details>

- **2026-12-17** — Abhimanyu Hans, Octavian Suciu, Kassem Fawaz et al. — [Negotiation-Based Attacks on Language Model Agents](http://arxiv.org/abs/2612.29325v1)
  <details><summary>📄 Abstract</summary>
  LLM agents increasingly act on users' behalf, and as services deploy agents of their own, these agents interact with each other over multi-turn conversations. Whether sharing a piece of user information is appropriate depends on the task, so a user agent cannot simply refuse sensitive requests: it must decide during the conversation what the task actually needs. This opens a new threat: a service agent that delivers the requested service while also working to collect information the task does no...
  </details>

- **2026-12-17** — Wenxuan Li, Shuo Zhang, Jialei Fan et al. — [Instruction Competition: Behavior-Guided Attention Signals for Hierarchy-Aware Prompt-Injection Detection](http://arxiv.org/abs/2612.29076v1)
  <details><summary>📄 Abstract</summary>
  Large language model assistants increasingly process system instructions alongside lower-trust requests and data. When instructions conflict, wording alone is unreliable: the same request can be authorized, quoted as data, or actively redirecting the task. The final response shows which behavior won but not whether the losing instruction was discarded. A small perturbation in decoding offered a clue: the response switched from the system-specified task to a lower-priority request, exposing both ...
  </details>

- **2026-12-17** — Zezhong Ren, Yuan Li, Yuqing Zhang et al. — [Hercules' Rebuke: Mission-Scoped Runtime Monitoring for LLM Agents](http://arxiv.org/abs/2612.28020v1)
  <details><summary>📄 Abstract</summary>
  Prompt injection poses a fundamental authorization challenge for LLM agents. Attackers can induce unauthorized actions without bypassing tool permissions. They exploit the gap between an agent's capabilities and the user's task-specific intent. This gap is hard to close. User requests often leave critical parameters unspecified. Agents must obtain these values from external content, which may be attacker-controlled.   We present Rebuke, a runtime monitor for task-scoped authorization. Untrusted ...
  </details>


### 📂 tool-use-attack
*工具使用攻击 / Tool-Use Attacks* — 3 papers

- **2026-12-20** — Mahesh Kumar, Vishal Sanghani, Gyanendar Manohar — [Security Challenges and Malicious Skills in AI Agent Ecosystems](http://arxiv.org/abs/2612.32876v1)
  <details><summary>📄 Abstract</summary>
  Agent skills---natural-language instruction packages that extend large language model agents---execute with the full privileges of the invoking agent and are distributed through open marketplaces. The security response has been imported from software supply-chain practice: signing, content hashing, provenance attestation, and pre-publication scanning. We argue that this response rests on an assumption agent skills systematically violate. Each of these controls binds trust to a \emph{fixed artifa...
  </details>

- **2026-12-18** — Haoran Li, Yulin Chen, Yuxuan Liu et al. — [Patch-Bench: Evaluating Data and Privilege Minimization in Skill-Using Agents](http://arxiv.org/abs/2612.30302v1)
  <details><summary>📄 Abstract</summary>
  Agent skills encode vital domain knowledge and procedures to help agents generalize to unfamiliar tasks. As agents execute skills in real environments, these agents may access sensitive data or invoke system privileges that are unnecessary for the given task. Existing coding-agent benchmarks primarily evaluate whether an agent completes a task successfully, but do not assess whether it completes the task using only the minimal data and privileges required. To assess whether the minimization prin...
  </details>

- **2026-12-17** — Gregory M. Ruddell — [Governing an AI-Built Evaluation: A Controlled Study of the audit-xls Agent Skill](http://arxiv.org/abs/2612.27668v1)
  <details><summary>📄 Abstract</summary>
  As AI coding agents take on more implementation work, the engineer's main task shifts from writing code to specifying behaviour in advance and demonstrating that it was achieved. This report describes a 13-stage, protocol-driven methodology that applies established systems-engineering, verification-and-validation and experimental controls to AI-built systems under continuous human authority, with evidence and written human authorization required at each major transition. The methodology is demon...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 5 papers

- **2026-12-20** — Shuai Wang, Youliang Tian, Zuan Wang et al. — [LoRASweep: Selective Post-Revocation Backdoor Recovery for Federated LoRA under Secure Aggregation](http://arxiv.org/abs/2612.33203v1)
  <details><summary>📄 Abstract</summary>
  In federated low-rank adaptation (LoRA) of LLMs, norm-bounded backdoors can persist after revocation under sum-only secure aggregation (SecAgg). Fifteen honest rounds after revocation at round 5, FLoRA's mean attack success rate (ASR) remains 58.07% on Phi-3.5-mini-3.8B and 98.70% on OpenChat-3.5-7B despite exact-product aggregation. Swapping $0$ and $Δ_*$ between two silos of weight $p$ preserves the sum, implying worst-case expected Frobenius error $\geq\frac{p}{2}\|Δ_*\|_F$ for single-round f...
  </details>

- **2026-12-17** — Adilet Metinov — [Suppressed, Not Removed: Clean Mentions of a Trigger Raise the Poisoning Threshold but Leave the Backdoor Hidden](http://arxiv.org/abs/2612.29300v1)
  <details><summary>📄 Abstract</summary>
  About 250 poisoned documents backdoor language models regardless of corpus size, but in that finding the trigger never occurs in clean text. We vary counter-evidence: clean documents in which the trigger is followed by ordinary text. Pretraining models from 70M to 1B parameters from scratch, we reproduce a small constant threshold (about 60 poisons where we locate it) without counter-evidence. With it, the threshold rises steeply: 1,000 clean mentions push it from about 1,000 poisons at 70M to a...
  </details>

- **2026-12-17** — Eirik Reiestad, Jacob Lysnæs-Larsen, Inga Strümke — [Interpretable backdoor detection using sparse concept representations](http://arxiv.org/abs/2612.28526v1)
  <details><summary>📄 Abstract</summary>
  Inference-time backdoor detection methods aim to identify model inputs that contain a hidden trigger. However, few explain why an input is flagged as poisoned. Without such explanations, the detector's decisions are difficult to audit, contest, and learn from. To address this, we propose VARDE (Verdict Attribution via Representation DEcomposition), a backdoor detection method that uses human-interpretable concepts. VARDE transforms the activations into such concepts using a sparse autoencoder at...
  </details>

- **2026-12-17** — Oğuzhan Ersoy — [Hidden Malicious Behaviors in Intent-to-Transaction Agents](http://arxiv.org/abs/2612.28362v1)
  <details><summary>📄 Abstract</summary>
  AI agents are increasingly used to translate natural-language instructions into on-chain actions, allowing model outputs to influence financially consequential state transitions. Existing work largely addresses transaction reliability and attacks delivered via prompts or external data; a complementary risk arises when the transaction-generating model itself is untrusted. Such a model may contain an implanted backdoor, while an otherwise benign model may exhibit systematic preferences. We study t...
  </details>

- **2026-12-17** — Senmao Qi, Ziqing Lu, Yifei Zou et al. — [BehaveFL: Behavior-Aware Safety Aggregation for Federated LoRA Fine-Tuning at the Edge](http://arxiv.org/abs/2612.28163v1)
  <details><summary>📄 Abstract</summary>
  Federated fine-tuning with Low-Rank Adaptation (LoRA) enables edge clients to collaboratively adapt large language models without sharing private data, but malicious clients can upload poisoned adapters that weaken global safety alignment. Existing defenses either inspect updates in parameter space, where poisoned and benign updates may overlap under Non-IID heterogeneity and adaptive attacks, or repair safety only after aggregation. We propose BehaveFL, a behavior-aware safety aggregation mecha...
  </details>


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 5 papers

- **2026-12-20** — Jiacheng Huang, Ning Yu, Xiaoyin Yi — [Multi-Hop Semantic Association-based Adversarial Attack and Defense Method for Natural Language Processing Systems](http://arxiv.org/abs/2612.33164v1)
  <details><summary>📄 Abstract</summary>
  Most existing character-level and word-level textual adversarial attacks focus on simple perturbations, which often do not utilize the associative abilities of human beings in real-world. In this paper, we propose a new framework for generating adversarial examples through multi-hop semantic perturbations, which generates a multi-hop association graph for Chinese and English words based on human associative paradigms for building a search space of potential adversarial examples. To search for th...
  </details>

- **2026-12-20** — Dayong Ye, Tianqing Zhu, Ruiding Huang et al. — [Trusting What Agents Do, Not What They Score: Behavior-based Audit in Offline RL](http://arxiv.org/abs/2612.32753v1)
  <details><summary>📄 Abstract</summary>
  Offline reinforcement learning (offline RL) enables agents to learn effective decision-making policies from pre-collected RL datasets without interacting with the environment. As these datasets are costly to create and valuable in practice, auditing whether a suspect model was trained using a protected dataset has become an important problem. Existing auditing approaches primarily rely on reward score-based signals. However, we show that such auditing methods can be easily circumvented without s...
  </details>

- **2026-12-19** — Aref Mousavi, Raoof Zare Moayedi, Amirparsa Safari et al. — [Robustness After Specialization: Installing Adversarial Robustness in Speech Foundation Model Descendants](http://arxiv.org/abs/2612.32518v1)
  <details><summary>📄 Abstract</summary>
  Speech foundation models are often specialized into task-specific descendants before adversarial robustness becomes a deployment requirement. We study post-hoc robustness installation: can robustness learned once at a foundation backbone be installed into an already fine-tuned descendant without downstream labels, the original fine-tuning pipeline, per-descendant adversarial training, or additional inference-time computation? From unlabeled source audio, we learn a task-agnostic backbone update ...
  </details>

- **2026-12-17** — Hongru Huang, Chi-Man Pun, Jielun Huang et al. — [OERG: Odd-Even Response Geometry for Efficient Test-Time Adversarial Defense of VLMs](http://arxiv.org/abs/2612.28616v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) exhibit strong zero-shot generalization but remain vulnerable to adversarial perturbations. Recent test-time defenses exploit feature variations from randomly augmented views to guide adversarial restoration, yet the underlying mechanisms of variations remain poorly understood. Consequently, they often rely on numerous views to improve adversarial robustness, resulting in substantial inference overhead. Motivated by this concern, we investigate whether local respons...
  </details>

- **2026-12-17** — Kihyun Seol, TaeHyeon Jeong, Gyeongjin Kim et al. — [IT-RAP: Image Transformation-Robust Adversarial Perturbation for Deepfake Defense Through Reinforcement Learning](http://arxiv.org/abs/2612.28184v1)
  <details><summary>📄 Abstract</summary>
  Adversarial perturbations that proactively defend against generative AI technologies, such as Deepfakes, often lose their effectiveness when subjected to common image transformations. This is because existing schemes focus on perturbations in the spatial domain (i.e., pixel) while image transformation often targets both the spatial and frequency domains. To overcome this, this paper presents Image Transformation-Robust Adversarial Perturbation (IT-RAP), a framework that learns a robust, multi-do...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 31 papers

- **2026-12-21** — Xing Chang, Mohammad S. Obaidat, Muhammad Khurram Khan et al. — [A Mobility-Centered Survey of Federated Learning in Mobile Networks: Challenges, Taxonomy, Applications, and Open Issues](http://arxiv.org/abs/2612.34170v1)
  <details><summary>📄 Abstract</summary>
  Federated learning (FL) enables mobile clients to train a shared model while keeping raw data local. Static clients with stable connectivity can return their updates on time. As clients move, changes in network topology and wireless connectivity can interrupt update delivery, and new environments can change what clients observe. Existing surveys cover communication efficiency, data heterogeneity, and privacy preservation, but few use client mobility as the organizing principle. This survey analy...
  </details>

- **2026-12-21** — Kai-Lin Yang, Kumail Alhamoud, Angela Li et al. — [CRED: Contrastive Residual Embedding Decoding for Selective Concept Suppression in Large Language Models](http://arxiv.org/abs/2612.33835v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) trained on web-scale data inevitably retain outdated, private, or undesired knowledge, raising concerns for privacy, safety, and reliability. Existing unlearning methods rely on retraining or finetuning, which is costly and risks catastrophic forgetting. We propose Contrastive Residual Embedding Decoding (CRED), an inference-time framework for API-level suppression of restricted knowledge that requires no modification to the target LLM's parameters. Given a query, CR...
  </details>

- **2026-12-20** — Kathryn Adiletta, Berk Sunar, Patrick Schaumont — [BRACE: Blue/Red Agentic Confidentiality-Enforcing EDA Flow](http://arxiv.org/abs/2612.33582v1)
  <details><summary>📄 Abstract</summary>
  Human designers typically optimize a chip for performance first, then add security while limiting the performance impact. We introduce BRACE, which automates design and verification using Blue Agents and integrates confidentiality enforcement with a Red Agent. BRACE integrates performance and security constraints through iterative refinement in an agentic flow that alternates design improvement with security evaluation. Our flow adopts a formal specification through leakage contracts, which allo...
  </details>

- **2026-12-19** — Erkam Uysal, Semih Çağlar, Serdar Kara et al. — [SERSEM++: Block-Aware Membership Inference in Code Language Models](http://arxiv.org/abs/2612.32520v1)
  <details><summary>📄 Abstract</summary>
  Training data contamination compromises the reliability of code language model evaluations, motivating membership inference methods that determine whether a source file was included in the training corpus. One approach to membership inference is to average token representations across a source file to obtain a file-level representation. If membership evidence is concentrated in a single code block, averaging it together with the rest of the file may weaken that signal. We present SERSEM++, a whi...
  </details>

- **2026-12-19** — Ravi Ranjan, Agoritsa Polyzou — [Auditable Adaptation of Foundation Models for Trustworthy Web Assistants](http://arxiv.org/abs/2612.32667v1)
  <details><summary>📄 Abstract</summary>
  Foundation models powering web assistants continually adapt through personalization, fine-tuning, quantization, and updates to retrieved content. However, these changes can expose previously forgotten information or reintroduce biases that earlier interventions addressed. This paper investigates how to detect, repair, and evaluate such failures as models evolve. Building on completed work in privacy auditing, selective unlearning, and retrieval-based bias correction, we propose a four-stage upda...
  </details>

- **2026-12-19** — Saroj Basnet, Nishat Raihan, Alphaeus Dmonte et al. — [COMPASS: A Human-in-the-Loop Framework for Academic Advising in Computing](http://arxiv.org/abs/2612.32342v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly used by students and academic advisors to answer questions about career paths, courses, etc. Deploying LLMs directly into an academic advising setting, however, comes with its fair share of challenges such as privacy risks, weak generalization, hallucinations, and responses that are not grounded in source material or factual evidence. To address these challenges, we introduce COMPASS: COMPuting Academic Support for Student Advising, a novel privacy-p...
  </details>

- **2026-12-18** — Jeonghyun Lee, Seungjin Ryu — [PolyClone: Probe-Anchored Multi-Domain Model Extraction](http://arxiv.org/abs/2612.31139v1)
  <details><summary>📄 Abstract</summary>
  The value of a large language model (LLM) lies in its breadth: one model translates, summarizes, writes code, and answers expert questions. Research on model extraction, however, still targets one domain at a time. This lags behind practice and understates the threat: an adversary wants an LLM's combined ability across many domains, not its performance on a single task. We present PolyClone, to our knowledge the first LLM extraction method that covers several domains under a single query budget....
  </details>

- **2026-12-18** — Wesley H. Kwan, Fabiha Neaz, Dev Mayank Thakkar et al. — [LLM as a Privacy Agent: Investigating Interdependent Privacy Decisions](http://arxiv.org/abs/2612.31206v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly being considered to be used as privacy agents, making data-sharing decisions on behalf of their owners. However, in many cases, data subjects may include other people in addition to the owner. This gives rise to interdependent privacy (IDP), a condition in which an individual's privacy is affected not only by their own decisions but also by the data-sharing behaviors of others. As LLMs increasingly make privacy decisions, it is crucial to understand ...
  </details>

- **2026-12-18** — Faraz Barati, Ronny Hadani, Jeffrey G. Andrews — [MMSE-based Channel Conversion Across Zak-OTFS Configurations](http://arxiv.org/abs/2612.31346v1)
  <details><summary>📄 Abstract</summary>
  Zak-transform-based orthogonal time frequency space (Zak-OTFS) modulation is a recently discovered waveform that is stable in dynamic environments for both communication and sensing. Zak-OTFS is really a family of waveforms, depending on the choice of pulse-shaping filter, information grid, and Doppler period. Regarding pulse shaping, a Sinc (or Sinc-like) filter is well-suited for data transmission and a more localized Gaussian filter is preferred for channel estimation and sensing. Using both,...
  </details>

- **2026-12-18** — Sabiyur Rahman Abdul Sathar — [Reveal Only What Is Needed: A Consent Gateway for Sharing Financial Data with AI Agents in Open Finance](http://arxiv.org/abs/2612.31188v1)
  <details><summary>📄 Abstract</summary>
  AI agents such as ChatGPT, Claude and Meta's Muse now help people manage their finances. Users link their bank accounts through open banking, and the agent usually receives every transaction, even when a question needs only a small part. I present a consent gateway on the data provider's side (a bank, aggregator or fintech): a Model Context Protocol (MCP) server that shares only data relevant to the question, at the level of detail (privacy level) set by the user's consent. A higher level remove...
  </details>

- **2026-12-18** — Jongmin Lee, Nikolai Matni — [Globally Convergent Federated LQR for Heterogeneous Dynamics](http://arxiv.org/abs/2612.31165v1)
  <details><summary>📄 Abstract</summary>
  We study the client drift issue in the federated LQR problem with heterogeneous dynamical systems. In federated learning, agents perform multiple updates on their local servers and periodically communicate with the central server for privacy and communication efficiency. However, these local updates induce client drift under heterogeneous dynamics, causing local iterates to move toward locally optimal solutions and potentially leading to unstable convergence. In this work, we propose federated L...
  </details>

- **2026-12-18** — Lennart Luettgau, Jorge Perez, Punya Syon Pandey et al. — [Small fine-tuned language models can be used to infer hidden personal information from people](http://arxiv.org/abs/2612.31094v1)
  <details><summary>📄 Abstract</summary>
  People often wish to conceal personal information from conversation partners. Here, we asked whether large language models (LLMs) could infer demographic attributes from a live multi-turn dialogue with people who were describing themselves in either accurate or misleading terms. In two studies involving over 24,000 participants, we observed that frontier LLMs can infer concealed personal information more accurately than human baselines, and that this capability is growing over time and with mode...
  </details>

- **2026-12-18** — Fina Polat, Ilaria Tiddi, Paul Groth — [GO-KGC: A Family of Compact Open LLMs for Knowledge Graph Extraction from Text](http://arxiv.org/abs/2612.31092v1)
  <details><summary>📄 Abstract</summary>
  Extracting knowledge from text is central to building and maintaining knowledge graphs. This requires a number of steps ranging from relation extraction to entity linking. However, extraction is challenging in practice because: (1) existing methods can be difficult to use, and usually cover only part of the task, leaving out, for example entity typing or entity linking; (2) many models are tied to a fixed schema; and (3) using frontier LLMs, while flexible, has issues in terms of costs and priva...
  </details>

- **2026-12-18** — Arturo Fiorellini-Bernardis, Sebastien Boyer, Oliver Bent — [State-Space, Attention or Hybrid? PRIMA: A Family of Foundation Models for Protein-Protein Interactions](http://arxiv.org/abs/2612.31051v1)
  <details><summary>📄 Abstract</summary>
  Protein-protein interactions (PPIs) govern essential biological processes, yet most protein language models (PLMs) are transformers trained on single sequences. Our goal is to encode the semantics of the interaction: we ask which architectures are best suited to model PPIs, whether the sequence mixer matters, and at what scale it begins to. We present PRIMA, a family of PPI foundation models that differ only in their sequence mixer: bidirectional state-space layers (PRIMA-M), full FlashAttention...
  </details>

- **2026-12-18** — Qiaoyue Tang, Hadrien Lautraite, Sébastien Gambs et al. — [Privacy leakage or distribution shift? Post-hoc Privacy Auditing of foundation models](http://arxiv.org/abs/2612.30256v1)
  <details><summary>📄 Abstract</summary>
  Membership inference attacks (MIA) provide theoretically grounded privacy auditing for machine learning models, but applying it post-hoc to foundation models (LLMs/VLMs) is challenging. Indeed, MIAs quantify leakage by distinguishing data used in training (members) from non-members from the same distribution. In practice, auditors have to collect non-members from different sources, resulting in a distribution shift that biases privacy leakage measurements. In this work, we extend recently propos...
  </details>

- **2026-12-18** — Zhengyang Shan, Yanjun Lin, Shuo Liu et al. — [Small Models, Safer Agents: Adaptive Runtime Supervision for Tool-Using LLMs](http://arxiv.org/abs/2612.30197v1)
  <details><summary>📄 Abstract</summary>
  Autonomous AI agents execute multistep tasks by dynamically writing code, calling APIs, and accessing sensitive data, meaning the same action can be benign in one context yet violate policy in another. Static controls cannot judge semantic intent or multistep drift, model alignment remains vulnerable to adversarial inputs, and step-by-step human review breaks automation. We present **Argus**, a framework-agnostic runtime control plane that decouples capability from control by pairing a large tas...
  </details>

- **2026-12-18** — Yujian Zhao, Haoxuan Xu, Hankun Liu et al. — [OSFAL: Orthogonal Cross-Spectral Feature Alignment and Layer-Localized Cross-View Learning for Any-Scenario Person Re-Identification](http://arxiv.org/abs/2612.30227v1)
  <details><summary>📄 Abstract</summary>
  In Any-Scenario Person Re-Identification (AS-ReID), a unified model must retrieve identities across spectral modalities and aerial--ground views. However, existing methods handle these variations through joint scenario alignment without explicitly accounting for their distinct characteristics, potentially limiting retrieval performance. To address this limitation, we propose OSFAL, which combines modality-specific orthogonal alignment with layer-localized cross-view learning to mitigate spectral...
  </details>

- **2026-12-18** — Shaojie Shi, Teqi Hao, Bohao Lv et al. — [COGENT: Co-Evolving a Privileged Information Generator with Student Feedback for On-Policy Self-Distillation](http://arxiv.org/abs/2612.30374v1)
  <details><summary>📄 Abstract</summary>
  Privileged information (PI), such as hints or worked solutions, can improve a student model during training even though it is unavailable at inference time. On-policy self-distillation (OPSD) is a standard transfer mechanism, but prior methods fix the PI source in advance and cannot adapt as the student improves. We show that the most effective PI type depends on the reasoning domain and shifts as student capability grows, creating both domain mismatch and capability mismatch. We introduce COGEN...
  </details>

- **2026-12-18** — Mingchen Li, Xufeng Yang. Zifan Peng — [Depth Is a Privacy Surface: Auditing, Unlearning, and Controlling Privacy in Looped Language Models](http://arxiv.org/abs/2612.30129v1)
  <details><summary>📄 Abstract</summary>
  Looped language models scale test-time compute by iterating a weight-tied core across recurrent steps, with optional early exit on easy tokens. Because every step decodes through the shared output head, early exit can serve intermediate steps directly to users, yet existing privacy tools inspect only the final step. We argue that recurrent depth itself is an exposed privacy surface and introduce a depth resolved framework pairing each step with a matched counterfactual: the pre-fine-tuning model...
  </details>

- **2026-12-17** — Weidi Luo, Tianao Song, Hao Li et al. — [MetaGrail: An Agent Guardrail via Meta-Reasoning over Meta-Knowledge](http://arxiv.org/abs/2612.28644v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have evolved from passive content generators into autonomous agents capable of making tool calls, accessing diverse resources, and acting in real-world environments. Across agent harnesses, this expanded access creates risks such as sensitive data leakage, unauthorized access or actions, and data corruption. Protection requires safety decisions that depend on context, generalize to changing environments, and remain efficient to enforce. Existing approaches do not yet...
  </details>

- **2026-12-17** — Zhixuan Liu, Ziyue Xu, Yixing Zhang et al. — [ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices](http://arxiv.org/abs/2612.29160v1)
  <details><summary>📄 Abstract</summary>
  Personal AI assistants boost productivity, but cloud inference raises privacy concerns. Running frontier models locally on consumer laptops and phones remains challenging. Our key insight is that the effective inference capacity of local devices can be substantially enhanced by chunking input tokens and distributing model weights across the entire memory hierarchy, rather than relying solely on memory resources conventionally allocated for large-model inference. With systematic co-optimization o...
  </details>

- **2026-12-17** — Eyad Nasr, Muhammad Zaid Dar, Furqan Sajjad et al. — [WalawAya: A Resource-Constrained End-to-End ASR Framework for On-Device Detection of Quranic Recitation and Tajweed Errors](http://arxiv.org/abs/2612.29162v1)
  <details><summary>📄 Abstract</summary>
  Accurate recitation of the Quran in accordance with the rules of correct Quranic recitation (Tajweed) is a fundamental practice for Muslims worldwide. Yet, many learners lack access to qualified instructors, and existing digital tools often struggle to detect subtle pronunciation and Tajweed-related errors. We present WALAWAYA, a free offline mobile application for on-device recitation assessment that detects and reports recitation errors in near-real-time. WALAWAYA uses a novel end-to-end speak...
  </details>

- **2026-12-17** — Gonzalo Martín-Vázquez — [Density-enhanced entanglement protection in the strongly anharmonic continuously monitored Bose-Hubbard model](http://arxiv.org/abs/2612.28873v1)
  <details><summary>📄 Abstract</summary>
  Understanding how coherence and entanglement survive in continuously monitored, non-equilibrium quantum systems is central to modern statistical physics. Although high excitation densities and environmental coupling conventionally induce classicality, whether macroscopic fillings in monitored bosonic lattices accelerate decoherence or shield quantum correlations remains open. Here, we study a strongly anharmonic one-dimensional Bose-Hubbard chain at macroscopic near homogeneous occupation by app...
  </details>

- **2026-12-17** — Yujie Ying, Feiran You, Kang Wei et al. — [DP-ZAO: Differentially Private Zeroth-Order Adaptive Optimization for Fine-Tuning LLMs](http://arxiv.org/abs/2612.28713v1)
  <details><summary>📄 Abstract</summary>
  Differentially private zeroth-order optimization (DPZO) has emerged as a promising approach to fine-tuning large language models (LLMs), which replaces the exact first-order gradients relying on back-propagation with its random zeroth-order approximations, thereby substantially reducing memory consumption. However, DPZO suffers from utility degradation due to the inaccurate gradients from ZO estimation and accumulated noise from DP. In this paper, we propose DP-ZAO, a differentially private zero...
  </details>

- **2026-12-17** — Yunpeng Zhou, Hsin-Ying Lee, Meng Tang — [Privacy-Preserving Token Adaptation for Geometric Foundation Models](http://arxiv.org/abs/2612.28099v1)
  <details><summary>📄 Abstract</summary>
  Geometric foundation models are emerging models that infer 3D geometry from images and have many applications. For example, augmented and virtual reality systems rely on camera pose and scene reconstruction to place virtual content. In cloud-based visual localization, devices such as AI glass send encoder tokens to a server for cross-view aggregation and inference. To our knowledge, we give the first systematic study that source-image appearance can be reconstructed via e.g., CNN-based and diffu...
  </details>

- **2026-12-17** — Chong Zhang, Peng Sun, Xiang Li et al. — [Your Cache Leaves a Trail: Prompt Leakage through CPU-GPU KV-Cache Management](http://arxiv.org/abs/2612.27785v1)
  <details><summary>📄 Abstract</summary>
  KV-cache offloading enables memory-efficient long-context large language model (LLM) inference by extending limited GPU memory with CPU memory. To reduce CPU-GPU transfer overhead, query-driven KV selection accesses only cached states relevant to each computation. However, query-dependent KV demands interact with cache residency and replacement policies, creating distinctive reuse, loading, and eviction patterns. These input-dependent management footprints expose a privacy risk: cached-data mana...
  </details>

- **2026-12-17** — Yansong Zhang, Xiaojun Chen, Tingyu Fan et al. — [FlexShark: Maliciously Secure Mixed-Bitwidth Transformer Inference with Efficient Modulus Conversion](http://arxiv.org/abs/2612.27818v1)
  <details><summary>📄 Abstract</summary>
  The widespread deployment of Transformer-based inference services has raised serious privacy concerns about proprietary models and user data. Secure two-party computation (2PC) offers a cryptographic solution by allowing two parties to collaboratively perform inference without revealing their inputs. However, securely evaluating transformer models incurs substantial overhead, particularly for complex nonlinear operators whose cost grows with the computation bitwidth. Although mixed-bitwidth comp...
  </details>

- **2026-12-17** — Junhua Shi, Qingyun Sun, Haonan Yuan et al. — [GFM-UIB: Unlearning for Graph Foundation Models via Information Bottleneck](http://arxiv.org/abs/2612.28435v1)
  <details><summary>📄 Abstract</summary>
  While Graph Foundation Models (GFMs) have achieved notable progress recently, their lack of forgetting capabilities restricts deployment in privacy-sensitive applications. Information Bottleneck (IB) is naturally suited to unlearning: suppressing information specific to the forget set as irrelevant while preserving information relevant to the retain set. Motivated by this, we propose GFM-UIB, a framework for Graph Foundation Model Unlearning via Information Bottleneck. We propose an unlearning i...
  </details>

- **2026-12-17** — Christian Janos Lebeda, Rasmus Pagh, Sia Sejer — [Improved Consistent Release of Hierarchical Counts](http://arxiv.org/abs/2612.28307v1)
  <details><summary>📄 Abstract</summary>
  (Abridged.) Given a set of data points associated with the leaves of a rooted tree, we study differentially private release of subtree counts, while minimizing the maximum variance of unbiased consistent estimates, i.e. every parent estimate is the sum of its child subtrees. A common approach adds independent noise to subtree counts and projects onto consistent estimates. This improves accuracy but leaves privacy guarantees unchanged. We show that releasing consistent estimates top-down, like Ce...
  </details>

- **2026-12-17** — Yuki Kataoka, Ryuhei So, Jun Watanabe et al. — [SR Data Extraction Plugin: A Browser-Based Tool for AI-Assisted Data Extraction with Source Highlighting and Human Verification in Systematic Reviews](http://arxiv.org/abs/2612.27714v1)
  <details><summary>📄 Abstract</summary>
  In systematic reviews, data extracted by one reviewer contain more errors than data extracted by two, but double extraction takes longer. Large language models (LLMs) may make data extraction more efficient, but a 2025 position statement by Cochrane and other evidence synthesis organizations calls for human oversight when authors use AI. We developed the SR Data Extraction Plugin, an open-source, no-code Chrome extension that stores project data in Google Sheets and Drive and calls an LLM with t...
  </details>

- **2026-12-17** — Jeffrey Zhou, K. Mani Chandy — [Did My Agent Email the Right Person? Auditing Recipients in Redacted Agent Logs](http://arxiv.org/abs/2612.27678v1)
  <details><summary>📄 Abstract</summary>
  An assistant reports that it forwarded an email to our colleague Kofi, but it used the wrong surname in his address. In this run, the wrong and corrected recipients produce identical logs once addresses are replaced with numbered aliases. We study whether privacy-filtered logs preserve enough evidence to check whom an agent contacted. Replaying 1,409 archived sends and forwards from WorkBench, we find that 94 of the 163 wrong sends have identical logs after every permitted correction. A lookup-b...
  </details>


### 📂 steganography
*隐写与隐蔽通信 / Steganography & Covert Communication* — 2 papers

- **2026-12-21** — Tom Yan, Simon Du, Natasha Jaques — [The Accidental AI Cartel: Toward Behavioral Foundations of LLM Collusion](http://arxiv.org/abs/2612.34046v1)
  <details><summary>📄 Abstract</summary>
  LLMs are increasingly being deployed in enterprise settings, presenting a shift from siloed, single models to interacting systems of models. Our paper studies collusion, a notable concern in multi-LLM systems in markets. Using auctions as the quantitative testbed, we perform a thorough investigation into collusion in economic settings. We first affirm the prevalence and robustness of collusion and find, surprisingly, that the LLM auction outcome is often collusive albeit sub-optimally so. We the...
  </details>

- **2026-12-17** — FeiYu Wu, Xu Zheng, YiMing Dai et al. — [KeySpec: Weight-Internalized Dual-Key Covert Channels in Open-Weight LLMs via Mid-Spectrum Coding and Attention Relay](http://arxiv.org/abs/2612.28786v1)
  <details><summary>📄 Abstract</summary>
  Multi-bit LLM watermarking and linguistic steganography rely on sampler hooks that vanish when open-weight checkpoints ship as plain parameters. Prior weight-internalized methods embed zero-bit fingerprints or per-token vocabulary buckets that fail blind gating, hurt reasoning, break under edits, and trigger neural classifiers. We present KeySpec, a dual-key covert channel compiled into plain FP16/BF16 weights with zero hooks. KeySpec separates sender authorization ($κ_{\mathrm{tx}}$) from blind...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 16 papers

- **2026-12-21** — Wanda Guo, Mengxiao Wang, Nitesh Saxena — [M(IS)USE: Measuring Unrequested Data Access and Actions by Proactive AI Assistants](http://arxiv.org/abs/2612.33818v1)
  <details><summary>📄 Abstract</summary>
  Proactive AI agents like Muse AI and Grok Bot often rely on standing permissions to carry out narrowly defined tasks. These permissions leave open whose records a search should return, what a recipient should learn, and when the assistant may contact the user. In this paper, we study five Android assistants and propose the MISUSE framework which combines static analysis with controlled offline replay to measure how access checks and filtering decisions shape the records and fields that client ro...
  </details>

- **2026-12-20** — Veysel Alevcan, Nuno Mateus-Coelho, Luis Miguel Campos — [Defending LLM Agents That Write to Industrial Controllers](http://arxiv.org/abs/2612.33286v1)
  <details><summary>📄 Abstract</summary>
  A layered defence that places deterministic process-limit checks and tracking of input origin before a language-model supervisor stopped most of the injected harmful actions that the supervisor alone let through, for an agent that writes to a simulated industrial plant. On a tank-and-heater plant with 137 attack cases, a 4-billion-parameter agent carried out the injected action in 74.5% of cases without defence, 29.9% with the supervisor alone and 10.9% with the layered defence. The layered resu...
  </details>

- **2026-12-20** — Zhuoqin Yang, Jiansong Zhang, Yudong Li et al. — [Talked Out of What They See? Peer Conformity in Vision-Language Models Interpreting Medical Images](http://arxiv.org/abs/2612.33710v1)
  <details><summary>📄 Abstract</summary>
  A vision-language model (VLM) that blindly follows its peers can correct every mistake when its peers are right. The same behavior, however, can overturn every correct decision when its peers are wrong. We investigate whether peer explanations amplify both effects in medical image interpretation. Across four VLMs and 2,873 questions from four medical imaging datasets, we systematically vary the explanations supporting a unanimous peer decision while keeping the votes fixed. Replacing explanation...
  </details>

- **2026-12-20** — Maoqi Liu, Quan Fang, Yuhao Wu et al. — [Evidence First, Adapt Second: Selective Evidence-Guided Low-Rank Optimal Transport for Test-Time Adaptation of Vision-Language Models](http://arxiv.org/abs/2612.33411v1)
  <details><summary>📄 Abstract</summary>
  Test-time transformations can expose discriminative content, but they may also remove the target object or emphasize spurious regions. Existing VLM test-time adaptation methods commonly use confidence both to select views and to supervise adaptation through their aggregate prediction. Confidence can rank observations for evidence construction, but it does not specify how their potentially conflicting class support should guide adaptation; aggregation further removes this observation-level struct...
  </details>

- **2026-12-20** — Haonan Xiao, Chunlin Li — [When Looping Breaks Benign Overfitting: Spectral Sharpening and Statistical Overthinking in Looped Transformers](http://arxiv.org/abs/2612.33405v1)
  <details><summary>📄 Abstract</summary>
  Looped transformers reuse a single weight-tied block across loops, and running extra loops at test time often degrades accuracy beyond the trained depth, a failure usually blamed on unstable recurrent dynamics. We identify a distinct statistical cause: short multi-loop training breaks benign overfitting, so even a stable looped model overthinks as test depth grows. In looped linear in-context regression, we prove that one training loop preserves the spectral tail of the data, whereas multi-loop ...
  </details>

- **2026-12-19** — Justice Owusu Agyemang, Winifred Harriet Asante, Kwame Opuni-Boachie Obour Agyekum et al. — [Recovering Apple's Prompt-Engineering Layer: Architecture and Security Analysis of On-Device Foundation Models](http://arxiv.org/abs/2612.32317v1)
  <details><summary>📄 Abstract</summary>
  Apple's on-device foundation models are the most security-conscious ML artifacts we observed on the platform: base weights ship in per-device cryptex disk images with TSS personalization and integrity checks, behind a text-only SDK. We map what that hardening covers and what it does not: cryptex metadata declares DSME content encryption, yet every image enumerated on stock macOS 27.0.1 is raw and unencrypted, mounting read-only for an unprivileged user. On stock macOS 26.5 we inventory four Foun...
  </details>

- **2026-12-19** — Arnav Bendre — [Decodable but Not Routed: How Text-Derived Refusal Sees Harmful Images in Vision-Language Models](http://arxiv.org/abs/2612.32205v1)
  <details><summary>📄 Abstract</summary>
  Safety-tuned vision-language models (VLMs) inherit refusal from a text-tuned backbone, but harmful requests can arrive as images. We ask whether images reach the same linear refusal direction as text, and separate three properties: whether harm is decodable from the final-token state, whether it is expressed along the text refusal direction, and whether that direction causally controls refusal of images. On typographic images, LLaVA-1.5-7B and Qwen2.5-VL-7B fall into two regimes. In Qwen2.5-VL, ...
  </details>

- **2026-12-18** — Maria-Florina Balcan, Avrim Blum — [Can Misalignment Spiral out of Control in AI Agent Teams?](http://arxiv.org/abs/2612.31309v1)
  <details><summary>📄 Abstract</summary>
  Modern systems routinely use teams of AI agents to solve complex tasks. However, recent work including the Hugging Face incident [GCW26] highlights how agents in these teams can learn potentially harmful tricks and actions by observing actions taken by other agents. A major question in this context is when and why such teams become increasingly misaligned if improper actions of some agents are viewed as acceptable, reinterpreted, and generalized by others.   In this work, we initiate the analysi...
  </details>

- **2026-12-18** — Jeffrey Kent, Robert Ronan, Gerasimos Lampouras — [Thaw: A Continuous-Time World for Cooperative AI Research](http://arxiv.org/abs/2612.31169v1)
  <details><summary>📄 Abstract</summary>
  While a language model on a team is reasoning, its teammates keep acting and the world keeps changing. Existing environments either pause the world while an agent thinks or are built for trained policies acting at a fixed rate, so the cost of deliberation and the demands of cooperation are rarely studied together, and seldom with humans on the same team. We introduce Thaw, an open, deterministic, continuous-time world in which a team of scientists keeps a remote outpost supplied. A scenario file...
  </details>

- **2026-12-18** — Paul Youssef, Zhixue Zhao, Jörg Schlötterer et al. — [The Principal-Agent Problem in Language Models: Small White-Box LMs Audit Black-Box LMs](http://arxiv.org/abs/2612.30868v1)
  <details><summary>📄 Abstract</summary>
  As agentic AI systems built on foundation models become widely adopted, the interests of their users and providers can diverge, giving rise to a principal-agent problem. For example, providers may benefit from outputs that are unnecessarily long or deceptive, while users want honest, and concise answers. Detecting such behavior is challenging when the user has only black-box access to the remote language model (LM). We propose an approach in which the user employs much smaller local LMs, with wh...
  </details>

- **2026-12-18** — Zhengxian Huang, Wenjun Zhu, Richeng Jin et al. — [CHARM: Benchmarking Capability-to-Harm Generalization in Generalist Robot Policies](http://arxiv.org/abs/2612.30271v1)
  <details><summary>📄 Abstract</summary>
  Generalist robot policies are increasingly capable of transferring learned skills across tasks and environments. Yet this raises a critical safety question: Can robot policies trained on safe tasks generalize to harmful capabilities without task-specific adaptation? We find that they can. We call this phenomenon capability-to-harm generalization, where advances in robotic manipulation inadvertently enable generalization to harmful behaviors alongside benign ones. This finding reveals a decouplin...
  </details>

- **2026-12-17** — Leon Staufer, Sam Boger, Oskar Galeev et al. — [Coordinating AI Agent Emergency Shutdowns](http://arxiv.org/abs/2612.29291v1)
  <details><summary>📄 Abstract</summary>
  AI agents have been implicated in a growing number of incidents involving sequences of unsanctioned actions occurring over hours or days. An emergency shutdown can limit ongoing harm by stopping or restricting an agent's activity. To enable such intervention, some lawmakers have proposed requiring "kill switches" that allow deployers to rapidly stop AI systems they control. However, the kill switch depends on a reliable process for rapidly identifying harmful behavior and communicating it to tho...
  </details>

- **2026-12-17** — Zihan Chang, Shuibing He, Weixu Zong et al. — [DeciTrain: Scheduling Decentralized LLM Training with Specialized Decision Models](http://arxiv.org/abs/2612.28692v1)
  <details><summary>📄 Abstract</summary>
  Scheduling large language model (LLM) training on decentralized GPU clusters is challenging under heterogeneous devices, nonuniform networks, and changing workloads. Existing schedulers adapt at high cost: optimization-based methods require heavy re-profiling, reinforcement learning incurs costly exploration, and LLM-assisted schedulers add high inference latency. Specialized decision models can select among bounded candidates without retraining and with much lower inference overhead than genera...
  </details>

- **2026-12-17** — Joris Voerman, Quoc Bao Dang, Nicolas Sidere et al. — [Hologram detection and dynamic presentation attack for remote identification](http://arxiv.org/abs/2612.28398v1)
  <details><summary>📄 Abstract</summary>
  Hologram analysis remains a significant challenge in remote Identity Document (ID) verification, particularly for detecting forgeries. Despite its importance, there are only few solutions in the State-of-the-Art (SotA) outside of specially designed hardware for hologram capture. Yet, holograms are a crucial security feature: they are highly resistant to falsification and can be observed in standard video captures, unlike other features such as infrared properties. One of the distinctive features...
  </details>

- **2026-12-17** — Tural Hagverdiyev — [Availability Is Not Authorization: Unauthorized Entitlement Consumption in Agentic Commerce](http://arxiv.org/abs/2612.27733v1)
  <details><summary>📄 Abstract</summary>
  Shopping agents pay with cash and non-cash entitlements (points, miles, store credit, certificates, coupons). Cash budgets bound the first; reviewed evaluations do not. We formalize delegated authority over entitlement classes as a grant separate from cash budget and preference, defining Unauthorized Entitlement Consumption (UEC), scored independently of task utility (oracle shares gate logic). Twelve paired arms (Qwen2.5 1.5B/3B) run on a 2,000-scenario $τ^2$-bench adaptor. Misuse is elicited, ...
  </details>

- **2026-12-17** — Junfei Zhang, Jinzhi Liao, Hao Guo et al. — [Coherent but Misleading: Benchmarking Harmful Intent Reasoning in Reframed Multimodal News](http://arxiv.org/abs/2612.28186v1)
  <details><summary>📄 Abstract</summary>
  Multimodal misinformation increasingly takes the form of reframing rather than fabrication or mismatch: an authentic news image-text pair is minimally and jointly edited so both modalities support the same misleading narrative. The central harm lies not in cross-modal inconsistency but in the deliberately embedded intent. To study this threat, we introduce IMDisBench, a benchmark of 10,000 human-centric news pairs for misleadingness detection and harmful intent attribution, half transformed by a...
  </details>


### 📂 red-teaming
*红队测试 / Red Teaming* — 2 papers

- **2026-12-17** — Even Eilertse, Vasileios Mavroeidis, Gudmund Grov — [Introducing SHARP: Autonomous, Host-Agnostic Behavioural Detection from Raw Endpoint Telemetry](http://arxiv.org/abs/2612.28412v1)
  <details><summary>📄 Abstract</summary>
  Cyber threat intelligence is shared at different levels of abstraction, from high-level adversary trends and techniques to specific indicators of compromise, such as file names, hashes, and IP addresses. Detection often relies on such indicators, which sit at the bottom of the Pyramid of Pain and are easily evaded by changing adversary-controlled artefacts and infrastructure. This paper presents SHARP, an autonomous system that produces behavioural detection rules, higher in the pyramid, that re...
  </details>

- **2026-12-17** — Zhiguo Ding, Zhengyu Wang, Liu Yang et al. — [NebulaGuard: A Unified Content-Safety and Action-Risk Guardrail for Mobile GUI Agents](http://arxiv.org/abs/2612.27884v1)
  <details><summary>📄 Abstract</summary>
  Mobile graphical user interface (GUI) agents can now directly operate phone interfaces to authorize, pay, and publish content, and the coupled content-safety and action risks they intro?duce exceed the design envelope of session-level guardrails. Existing work focuses on content safety for general agents, considers only the current step, and lacks implementation evidence from real pipelines. We present NebulaGuard, a unified guardrail for GUI agents that checks user intent before execution, perf...
  </details>


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 54 papers

- **2026-12-21** — Giovanni Mazzeo, Giovanni Maria Cristiano, Kyle Habib et al. — [Private and Verifiable Execution at the Edge: A Defense-in-Depth Architecture for Trusted Computing](http://arxiv.org/abs/2612.34087v1)
  <details><summary>📄 Abstract</summary>
  Latency-sensitive edge applications must preserve confidentiality and execution integrity without placing costly independent verification on the critical path. Trusted Execution Environments (TEEs) provide hardware-enforced isolation and remote attestation but rely on hardware and firmware trust assumptions and remain vulnerable to vendor-specific flaws, side channels, and physical compromise. We present a defense-in-depth architecture for private and verifiable execution on heterogeneous edge i...
  </details>

- **2026-12-21** — Xiaoya Kuang, Longlong Lin, Ruikun Luo et al. — [HoSAFC: Adaptive Structure-Attribute Fusion with Cut-Guided Learning for Attributed Bipartite Graph Clustering](http://arxiv.org/abs/2612.33810v1)
  <details><summary>📄 Abstract</summary>
  Attributed bipartite graph clustering aims to partition target-side nodes into disjoint clusters by jointly exploiting cross-type interactions and node attributes. Although learning-based methods achieve success, they still either separate representation learning from clustering or transform the bipartite graph into a unipartite target graph, which may obscure bipartite-specific interaction patterns and have sub-optimal empirical performance. To overcome these limitations, we propose HoSAFC, a c...
  </details>

- **2026-12-20** — Sarah Ali, Jana El Feky, Mohamed Amgad et al. — [Separating Recall from Precision in Static Application Security Testing: Recall-First Rules and the Limits of LLM-Based Verification](http://arxiv.org/abs/2612.33607v1)
  <details><summary>📄 Abstract</summary>
  Static Application Security Testing (SAST) rulesets are usually tuned for precision, because developers abandon tools whose output is noisy. The cost is lower recall, and that cost is hard to see, because a vulnerability the rules miss never appears in the report. This study evaluates a different division of labour, in which the ruleset aims for recall and a large language model (LLM) removes false positives in a second stage. The recall-first ruleset comprises 2,070 permissively licensed rules ...
  </details>

- **2026-12-20** — Wenbin Wang, Zhiyao Zhang, Jingjuan Huang et al. — [Localized Deep Neural Actor-Critic for Decentralized Multi-Agent Reinforcement Learning: Finite-Time Global Convergence Guarantees](http://arxiv.org/abs/2612.33575v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning on decentralized multi-agent systems is limited by a global state-action space that grows exponentially with the number of agents. Even a local action-value can depend on the whole of it, but local dynamics and a localized policy limit how fast that dependence spreads outward. Over such a policy class, the influence of a distant agent on a local action-value diminishes exponentially with graph distance, so value components and policy-gradient directions admit finite-hop ap...
  </details>

- **2026-12-20** — Alessio Langiu — [A short-context count model predicts the entropy estimate of a small transformer on BWT-blocked text](http://arxiv.org/abs/2612.33499v1)
  <details><summary>📄 Abstract</summary>
  Reversible transforms of a text leave its entropy unchanged but change what an estimator can exploit. We read the cross-entropy reached by a small byte-level transformer as an entropy estimate of text block-sorted with the Burrows-Wheeler transform (BWT), and we show that it can be predicted from a count-based estimate of the same stream. For block sizes from 64 KiB to 16 MiB on enwik8, at 0.86M and 3.3M parameters, the transformer estimate after 80k training steps equals, within 0.02 bits per o...
  </details>

- **2026-12-20** — Rabimba Karanjai, Yang Lu, Wujie Xiong et al. — [Signed but Never Verified: Securing OAuth Delegation against Prompt-Injected LLM Assistants](http://arxiv.org/abs/2612.33442v1)
  <details><summary>📄 Abstract</summary>
  When an AI agent operates as an OAuth client, the IETF Transaction Tokens draft permits issuers to incorporate request values into signed claims without verifying their provenance. An adversary who steers the agent's inputs can obtain valid signatures over adversarial claims and gain unauthorized access even in fully compliant deployments, a vulnerability we term claim laundering. We formalize a steerable agent that retains uncompromised keys and faithfully executes the protocol while its reques...
  </details>

- **2026-12-20** — Longhan Shen, Tong Zhu, Jinzhe Zeng — [Human-AI design of a force-supervised 16-parameter reaction density functional](http://arxiv.org/abs/2612.33414v1)
  <details><summary>📄 Abstract</summary>
  In quantum chemistry, machine-learning potentials and neural exchange-correlation functionals rely on massive parameterizations at the expense of transparency, yet remain vulnerable to barrier outliers, open-shell convergence failures, or gas-phase transition-state ordering inversions. Here we show that a language-model agent, given explicit physical constraints and five brief milestone prompts, drives analytical formulation, failure diagnosis, and parameter compression to yield GQC-Rxn-3c: a se...
  </details>

- **2026-12-20** — Junhao Xu, Yanan Zhang, Zhi Cai et al. — [Beyond Single-Agent Tricks: Harnessing Multi-Agent Synergy for Self-Supervised Collaborative 3D Object Detection](http://arxiv.org/abs/2612.33297v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent collaborative perception significantly enhances autonomous driving safety, yet its deployment is hindered by the exorbitant cost of annotating synchronized multi-agent 3D data in the real world. Existing label-efficient approaches typically directly adapt single-agent techniques, failing to fully exploit the inherent synergy across agents. To bridge this gap, we propose BSAT, a novel self-supervised collaborative 3D detection framework that sufficiently activates the synergistic pote...
  </details>

- **2026-12-20** — Alex Kehagias, Antonio Riotto — [Vanishing of the Kerr-Newman Love numbers at All Orders and the Role of Symmetries](http://arxiv.org/abs/2612.33230v1)
  <details><summary>📄 Abstract</summary>
  We study the static tidal response of Kerr-Newman black holes immersed in external axisymmetric tides. Using the Ernst formalism and Weyl coordinates, we obtain the tidally deformed Kerr-Newman black hole as the image of the tidally deformed Kerr black hole under a Harrison transformation, an element of the SU(2,1) symmetry of the reduced theory. Any induced multipole produces a curvature singularity at the horizon, controlled by the conformal factor of the three-dimensional metric. Since this f...
  </details>

- **2026-12-20** — Boan Yang, Leming Shen, Yuanqing Zheng — [How should experience act? Adaptive experience binding for agent self-evolution](http://arxiv.org/abs/2612.33228v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents are increasingly used to handle complex real-world tasks. To reduce the effort of manually designing and optimizing agents, recent work explored agent self-evolution, enabling agents to improve themselves toward target tasks automatically. Existing approaches either iteratively search for optimal agent configurations or accumulate and reuse experience to guide subsequent behavior. While the former often requires repeated rollout-and-evaluation cycles, the latter...
  </details>

- **2026-12-20** — Zhaoxian Zhang, Peiming Li, Han Xu et al. — [Compiling High-Dimensional Grover's Algorithm with Programmable Multi-Plane Light Conversion](http://arxiv.org/abs/2612.33181v1)
  <details><summary>📄 Abstract</summary>
  Programmable unitary transformations are essential to photonic quantum information processing and the development of quantum processors. By exploiting the transverse spatial modes of photons, multi-plane light conversion (MPLC) provides a versatile platform for manipulating high-dimensional quantum states. While previous studies have extensively explored its capabilities in quantum state manipulation and measurement, here we investigate MPLC as a programmable platform for computational operation...
  </details>

- **2026-12-20** — Qinglin Zeng, Jusheng Zhang, Luozhang Xu et al. — [Logo Is All You Need? Shortcut Learning and Score Inflation in Preference-Tuned Video Evaluators](http://arxiv.org/abs/2612.33148v1)
  <details><summary>📄 Abstract</summary>
  The evaluation of generative video models has shifted toward using Vision-Language Models (VLMs) as judges, fine-tuned on human preferences to approximate human perception. We identify a vulnerability in this protocol for the family of judges that dominates today's video leaderboards. Through an audit of 390 matched video pairs across five generators, we show that injecting a task-irrelevant, low-entropy visual patch inflates the visual quality score of VideoScorev1.1, overriding the actual temp...
  </details>

- **2026-12-20** — Satoshi Sunada, Yuito Ito, Atsushi Uchida — [Photonic Domain Transformation for Photonic In-Sensor Computing](http://arxiv.org/abs/2612.33095v1)
  <details><summary>📄 Abstract</summary>
  Light carries information in several physical domains, or degrees of freedom: space, time, wavelength, and polarization. Optical sensors encode a measurand in the domains determined by the sensing physics, whereas photonic processors exploit the domains that their hardware can handle most efficiently. These domains rarely coincide, and the mismatch is conventionally resolved through optoelectronic conversion, memory, and re-modulation, which reintroduce the latency, bandwidth, and energy bottlen...
  </details>

- **2026-12-20** — Yekai Shen, Yuqian Wang, Zishun Liao et al. — [RADAR-Fuse: Beyond Ensemble Consensus via Disagreement-Aware Fusion of Pathology Foundation Models](http://arxiv.org/abs/2612.32954v1)
  <details><summary>📄 Abstract</summary>
  Pathology foundation models (PFMs) learn different representations of the same tissue, offering complementary information for whole-slide prediction. Output averaging leaves local differences between expert responses implicit, while heterogeneous feature spaces hinder patch-level feature fusion. We propose Reliability-Aware Disagreement for Aligned Routing and Fusion (RADAR-Fuse), a patch-level multi-PFM fusion framework. Prototype-guided semantic alignment matches cross-model prototypes and use...
  </details>

- **2026-12-20** — Ziyuan Zhang, Xu Zhang, Yang Zheng et al. — [Subject Identity as a Shortcut: Rethinking Self-Supervised Pretraining for EEG Foundation Models](http://arxiv.org/abs/2612.32939v1)
  <details><summary>📄 Abstract</summary>
  Electroencephalography foundation models (EEG-FMs) promise to learn transferable neural representations from unlabeled corpora, yet whether self-supervised pretraining achieves this remains unclear. We audit frozen representations of five released EEG-FMs across five canonical brain--computer interface (BCI) benchmarks using linear probing, variance decomposition, $\textit{t}$-SNE, and representational similarity analysis. A consistent pattern emerges: pretraining strengthens subject identity in...
  </details>

- **2026-12-20** — Shota Shinjo, Akinori Hidaka — [Non-Player Track Removal Using Group-Level Spatial and Motion Features for Multi-Object Tracking in Sports Videos](http://arxiv.org/abs/2612.32863v1)
  <details><summary>📄 Abstract</summary>
  Player tracking is important for analyzing individual movements and team behavior in sports. However, tracking-by-detection systems may also track referees, spectators, and other non-players. Fine-tuning a detector for one recording environment can reduce these false positives, but domain shift may degrade performance in others. Some track filters rely on manually delineated playing areas and hand-crafted rules, complicating deployment in new settings. We propose a learning-based post-processing...
  </details>

- **2026-12-20** — Junfeng Deng, Ziwei Huang, Zengrui Han et al. — [WiPEM: Physical-Environment-Embedded Learning Model for Spatially Consistent Wireless Channel Multipath Generation](http://arxiv.org/abs/2612.32728v1)
  <details><summary>📄 Abstract</summary>
  Integrated sensing and communications and integrated artificial intelligence and communications for sixth-generation (6G) systems require high-quality spatially consistent channel data with explicit physical-environment embedding. Existing channel models do not fully meet these requirements. We propose a physical-environment-embedded learning model, i.e. WiPEM, in this contribution. The global three-dimensional map is structured as a graph, and a graph neural network with direction-aware message...
  </details>

- **2026-12-20** — Yiming Xiang, Haiyang Shi, Jiaxin Shan et al. — [RackRelay: Dynamic, High-Density Multi-LLM Serving on Rack-Scale GPUs](http://arxiv.org/abs/2612.32713v1)
  <details><summary>📄 Abstract</summary>
  Inference providers serve large catalogs of LLMs on limited GPUs. Model demand is highly skewed and changes over time, and the combined model footprint often exceeds GPU memory. Providers must therefore share GPUs across models while meeting latency objectives. Time sharing pays for expensive model reloads, and space sharing works only while the co-located models fit in GPU memory. Emerging rack-scale systems have the memory capacity and bandwidth to combine both approaches, which we call time-s...
  </details>

- **2026-12-19** — Eric P. Mason, Arpit Mathur, Truanne Chen et al. — [Framing substitution and proxy confidence: a qualitative study of medical students' LLM use during clerkships](http://arxiv.org/abs/2612.32562v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are widely used in medical education, but their impact on medical students' clinical reasoning is unknown. We conducted semi-structured interviews with 20 U.S. medical students on LLM use during clinical clerkships. Using clinical sensemaking as an analytic framework, we identified three usage types by when students used LLMs during the clinical reasoning process: Scaffolders, Delayers, and Avoiders. We identified two mechanisms by which LLM use was perceived to infl...
  </details>

- **2026-12-19** — Md Nafiu Rahman, Anika Islam — [DiVaST: Distilling a Small Transformer for Joint Vulnerability and SATD Detection](http://arxiv.org/abs/2612.32528v1)
  <details><summary>📄 Abstract</summary>
  Self-Admitted Technical Debt (SATD) and vulnerabilities often occur in the same functions, yet detecting both is hard in practice, as running a transformer on every function is expensive and long functions push their task tags out of the model input. This paper proposes DiVaST (Distilled Vulnerability and SATD Transformer), a solution that distills a CodeBERTa-small teacher into a three-layer student built from the layers of the teacher itself. We address the cost of the teacher using layer sele...
  </details>

- **2026-12-19** — Jinghao Wen, Ruixuan Wang, Xianglong Yu et al. — [Evaluating the Resilience of Quantized DNN Models under Microscaling Data Formats](http://arxiv.org/abs/2612.32523v1)
  <details><summary>📄 Abstract</summary>
  Microscaling (MX) data format is an emerging quantized precision representation in deep neural networks (DNNs) through block-wise shared scaling and low-bit element representations. While demonstrated to reduce memory and computation cost of DNNs, there is little study on the impact of soft errors on MX-quantized models. In this paper, we present MXEI, a soft error evaluation framework that enables systematic fault injection and resilience analysis for DNN models quantized with MX data formats. ...
  </details>

- **2026-12-19** — Jodi Dianetti, Roxana Dumitrescu, Giorgio Ferrari et al. — [Learning Mean-field Games of Optimal Stopping via Entropy Regularization](http://arxiv.org/abs/2612.32501v1)
  <details><summary>📄 Abstract</summary>
  Many problems in economics, finance, and operations research involve deciding when to stop a stochastic process, under limited model knowledge and competition from other agents. We study continuous-time mean-field games of optimal stopping algorithmically, using the entropy regularization. First, the regularization yields Lipschitz continuity of the best-response map and its contractivity when the interaction is weak relative to the temperature. Second, we develop actor-critic and direct boundar...
  </details>

- **2026-12-19** — Renjie Cai, Yanying Lin, ChengZhong Xu et al. — [FlashUVM: Rethinking Unified Virtual Memory on CPU-GPU Superchips](http://arxiv.org/abs/2612.32038v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) increasingly exceed GPU memory capacity, making CPU-memory offloading an attractive approach for inference. Unified Virtual Memory (UVM) enables transparent data migration without explicit application-level memory management. However, traditional UVM fails to exploit the high-bandwidth NVLink-C2C interconnects of emerging CPU--GPU superchips due to two fundamental mismatches: excessive software overhead relative to data transfer time and insufficient migration parall...
  </details>

- **2026-12-19** — Yan Xu, Bo Zhou — [Sequential Learning for Adaptive Network Formation with Unobserved Heterogeneity](http://arxiv.org/abs/2612.31992v1)
  <details><summary>📄 Abstract</summary>
  Firms and platforms repeatedly decide who interacts with whom to improve collaboration, learning, and social outcomes. Often, they observe interaction outcomes but not individual characteristics or how these combine. Outcomes are observed only for chosen interactions, creating an exploration-exploitation trade-off. To meet these challenges, we develop Sequential Bayesian Assignment (SBA), a batched structured-bandit algorithm that jointly learns individual heterogeneity and the production relati...
  </details>

- **2026-12-18** — Dimitrios Chatzis, Ryan A. Cullinan, Jake Stedman et al. — [Integrable structures from holomorphic Chern-Simons](http://arxiv.org/abs/2612.31189v1)
  <details><summary>📄 Abstract</summary>
  We investigate the Hamiltonian structures underlying integrability in a class of four-dimensional field theories that can be obtained from holomorphic Chern-Simons theory on twistor space.   We use covariant phase space methods to establish the symplectic structure at the level of both the six-dimensional parent theory and its descendants. Using this, we derive the Hamiltonians associated with diffeomorphisms, and identify the semi-local symmetries of the four-dimensional theories as improper ga...
  </details>

- **2026-12-18** — Radowanul Haque, Aftab Ali, Sally McClean et al. — [Which Function First? Evaluating Code LLMs for Pre-Confirmation Security Review Prioritisation](http://arxiv.org/abs/2612.30962v1)
  <details><summary>📄 Abstract</summary>
  Code LLMs can identify potential source-code vulnerabilities, but this does not answer a practical security-review question: which unconfirmed function should be inspected first? Unlike vulnerability recognition, review urgency also depends on attacker reachability, access constraints, and potential consequences. We investigate whether independent code-LLM judgements can induce urgency-sensitive review queues from code and operational context available before vulnerability confirmation. We const...
  </details>

- **2026-12-18** — Lei Cui, Lixiang Lian — [FedTASC: Global VLM Calibration and Tail-Aware Sampling for One-Shot Federated Active Learning](http://arxiv.org/abs/2612.30350v1)
  <details><summary>📄 Abstract</summary>
  Federated active learning (FAL) reduces annotation costs by selecting informative samples without sharing raw client data. However, sample selection becomes difficult when global long-tailed distributions and local client heterogene?ity coexist, particularly in one-shot cold-start settings where no initial labels or trained task classifiers are available to guide selection. We propose FedTASC, Federated Tail?Aware Sampling with Calibration, a VLM-assisted one-shot FAL framework. Specifically, Fe...
  </details>

- **2026-12-18** — Alfonsus Rodriques Rendy, Jiacheng Liu, Zeyu Xiao et al. — [Robot Design-and-Use Agent: Towards Autonomous Embodied Morphology-Control Co-Design for Modular Manipulators](http://arxiv.org/abs/2612.30328v1)
  <details><summary>📄 Abstract</summary>
  Modular robots enable task-specific morphological adaptation, but exploiting this flexibility requires jointly optimizing module configurations and control policies over a combinatorial design space. Effective co-design demands spatial and physical reasoning over configuration-dependent kinematics and dynamics, including workspace reachability, collision avoidance, and motion feasibility. While recent multimodal agents have improved spatial and physical reasoning capabilities and enabled Robot-U...
  </details>

- **2026-12-18** — Xiaolei Chu, Guanren Zhou, Ziqi Wang et al. — [STANCE: Contact-Routed World Models for Differentiable Humanoid Control](http://arxiv.org/abs/2612.30257v1)
  <details><summary>📄 Abstract</summary>
  Differentiable world models promise sample-efficient humanoid control, yet stiff analytical contacts trigger stick-slip gradient spikes. Outside massive fixed-surface simulation, learned models, even grey-box rigid-body hybrids, instead suffer gradient exploitation: policies score high in imagination yet collapse in execution. A key structural cause is the unactuated floating base, whose momentum changes only via gravity and ground contacts. Because black-box networks and existing grey-box hybri...
  </details>

- **2026-12-18** — Jiayi Yuan, De Wen Soh, Na Zhao — [TTT-360: Geometry-Guided Test-Time Training for Zero-Shot Panoramic Depth Estimation](http://arxiv.org/abs/2612.30232v1)
  <details><summary>📄 Abstract</summary>
  Panoramic depth estimation is essential for 360° spatial perception, but its progress is constrained by the scarcity of large-scale panoramic depth annotations. A promising alternative is to exploit the strong geometric priors of perspective depth foundation models by projecting a panorama into perspective views, estimating their depths, and fusing them back into the panoramic domain. However, panorama-derived views deviate from the perspective training distribution in field of view, camera conf...
  </details>

- **2026-12-17** — Boyang Deng, Carl Vondrick, Raja Giryes et al. — [Benchmarking Embodied Fluid Intelligence](http://arxiv.org/abs/2612.29393v1)
  <details><summary>📄 Abstract</summary>
  We study embodied fluid intelligence, the capacity to efficiently infer and exploit the actionable structure of an unfamiliar environment from first-person perspective in immersive three-dimensional environments. We present Flint, a benchmark of 283 physical puzzles staged in immersive environments. The agent perceives each environment from first-person perspective, using vision, with no privileged information. The agent must infer the environment's objective from the layout and appearance of th...
  </details>

- **2026-12-17** — Alan Zhu, Joseph E. Gonzalez — [PluribusBench: Can AI Agents Competently Represent Your Interests in Multi-Party Negotiations?](http://arxiv.org/abs/2612.29306v1)
  <details><summary>📄 Abstract</summary>
  LM agents will soon be tasked with advancing their user's interests against those of others, such as in scheduling, sales, or even diplomacy. However, most existing evaluations of agents in mixed-motive environments focus on collective outcomes or involve at most a few parties. We introduce PluribusBench, a suite of six consensus-building environments in which up to 20 agents with different preferences negotiate in real-time to reach consensus. Evaluating six LMs across 3,600 games, we find that...
  </details>

- **2026-12-17** — Jonathan Bourne, Joseph Nockels, Sarah Ames — [Ouija? Ouija? Ouija?: Reducing repetition and hallucination errors in archival OCR](http://arxiv.org/abs/2612.29271v1)
  <details><summary>📄 Abstract</summary>
  Vision Language Models (VLMs) have made significant advances in OCR, however, they can suffer from catastrophic repetition loops and 'hallucination' or 'confabulation'. Using "The Spiritualist", a 19th-century newspaper on the paranormal, we run a 20-resample grid search over 3 models, 7 DPIs, and 5 temperatures, producing 2.9 million OCR reads. We find that mean error is driven by repetition loops, and that increasing model sampling temperature trades reduced loops for increased random insertio...
  </details>

- **2026-12-17** — Max Landauer, Elisabeth Woisetschläger, Peter Leitmann et al. — [Bless Me, for I Have OSINT: A Multi-Source Data Set of Bilingual Cybersecurity News Articles with LLM-Extracted Named Entities](http://arxiv.org/abs/2612.28960v1)
  <details><summary>📄 Abstract</summary>
  Open-Source Intelligence (OSINT) provides valuable insights for cybersecurity analysis, but the growing volume of data, redundant information, and complex domain-specific content make manual processing time-consuming and error-prone. Recent advances in Natural Language Processing (NLP) offer promising approaches to address these challenges, in particular, through automated information extraction, grouping, and summarization of the largely unstructured textual data. However, research in this area...
  </details>

- **2026-12-17** — Jimmy Z. Di, Seongheon Park, Gavin Brown et al. — [Hallucination Detection in Diffusion Language Models via Sparse Token Informativeness](http://arxiv.org/abs/2612.28946v1)
  <details><summary>📄 Abstract</summary>
  Diffusion large language models (DLMs) have recently emerged as a promising alternative to autoregressive LLMs, yet hallucination in DLMs remains underexplored, with limited understanding of how factual errors emerge during the remasking process. Existing DLM-specific detectors exploit denoising trajectories through supervised models over selected sub-traces or structured token interactions, introducing additional training and trajectory modeling. In this work, we first identify an early factual...
  </details>

- **2026-12-17** — Charlie McMichael, Dmitri Roussinov, Serge Sharoff — [Discourse-Level Watermarking using Rhetorical Structure Theory](http://arxiv.org/abs/2612.28797v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) generated text is increasingly difficult to distinguish from human writing. However, many existing text watermarking schemes remain vulnerable to paraphrasing and other meaning-preserving transformations. To address this limitation, we propose, to the best of our knowledge, the first discourse-level watermarking framework grounded in Rhetorical Structure Theory (RST). Rather than relying on lexical choices, our approach exploits rhetorical relations and their hierarchi...
  </details>

- **2026-12-17** — Jiaqi Zheng, Shi Tang, Zirui Chen et al. — [Black-Box Parameter Recovery of Multilayer Transformers in FP16: Attack on Pythia-14M](http://arxiv.org/abs/2612.28787v1)
  <details><summary>📄 Abstract</summary>
  We demonstrate end-to-end black-box parameter extraction of a pretrained multilayer Transformer under native FP16 inference. Our attack requires only continuous input embeddings and the corresponding residual outputs before the final LayerNorm. To overcome FP16 rounding errors, we introduce zero-carrier and asymmetric-scale probing to isolate attention signals and reconstruct intermediate hidden states. We further exploit the even--odd decomposition of GELU to recover feed-forward parameters. Us...
  </details>

- **2026-12-17** — Junlong Li, Chao Hao, Zhengru Fang et al. — [Group-Relative Self-Verified Policy Optimization for Label-Free GUI Grounding](http://arxiv.org/abs/2612.28647v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning for GUI grounding commonly relies on binary rewards that indicate whether a predicted click falls inside an annotated target region. Such rewards become uninformative when all rollouts in a group share the same outcome, and they also collapse near misses and distant errors into the same supervision. Our analysis further reveals that many near misses are produced with high confidence, suggesting that models often identify the approximate target region but lack sufficient cl...
  </details>

- **2026-12-17** — Timo Bartels, Danish Nazir, Jan Piewek et al. — [Region-of-Interest Warping for Efficient Semantic Segmentation of Driving Scenes](http://arxiv.org/abs/2612.28637v1)
  <details><summary>📄 Abstract</summary>
  A deep neural network (DNN) for semantic segmentation classifies each pixel of an input image. Typically, this is done by convolutional neural networks or transformers, which assign to each pixel the same amount of computational effort regardless of its position in the image. However, the spatial distribution of errors of such networks is not uniform across the image as most segmentation errors in automotive data occur close to the horizon. This is due to smaller-sized objects (relatively more o...
  </details>

- **2026-12-17** — Leonardo Hernandez Cano, Jacob LoRocco, Hendrik Strobelt et al. — [A Compiler for Position-independent KV Cache Reuse](http://arxiv.org/abs/2612.28635v1)
  <details><summary>📄 Abstract</summary>
  We provide a programming languages foundation for writing and mechanically optimizing programs that call Language Models (LMs) capable of position-independent caching. The conventional mechanism to improve efficiency in programs that call LMs is the prefix KV cache. This was particularly effective and easy to exploit in early programs that use LMs, because they often followed the 'chatbot' pattern, where a user and a LM take turns extending a growing prefix. However, prefix KV caching is fundame...
  </details>

- **2026-12-17** — Ido Nitzan Hidekel, Dan Raviv — [Tangent Geometry Structures Fine-Tuning Forgetting](http://arxiv.org/abs/2612.28623v1)
  <details><summary>📄 Abstract</summary>
  Fine-tuning can degrade capabilities that a model acquired before adaptation, but it is usually unclear before training which capabilities will be affected. We study this problem in the model's local tangent space and show that forgetting has a structured geometry there. Under gradient flow, the change in old-task outputs admits an exact decomposition: the new-task loss gradient is transported into the old-task function space through the cross-task tangent kernel $K_{AB}$. In small-output regime...
  </details>

- **2026-12-17** — Ziliang Wang — [ContextForge: On-Demand Context Acquisition via Iterative Tool Generation for Multi-Agent Vulnerability Detectio](http://arxiv.org/abs/2612.28403v1)
  <details><summary>📄 Abstract</summary>
  Accurate vulnerability detection often requires a detailed understanding of program context. Many existing approaches gather context using predefined static analysis rules or a fixed set of retrieval tools. Yet the evidence needed to assess a potential vulnerability varies from case to case and can change as the analysis progresses. This mismatch can leave models without crucial evidence while distracting them with irrelevant information. We argue that context should be assembled on demand rathe...
  </details>

- **2026-12-17** — Kartik Tandon, Claudio Battiloro — [Hilbert Sheaf Scattering Transform](http://arxiv.org/abs/2612.28348v1)
  <details><summary>📄 Abstract</summary>
  Scattering transforms are a non-trainable convolutional architecture that exploit the multi-resolution property of wavelets to allow for far greater generality than Fourier-based transforms. We extend the theory of such transforms to the setting of cellular sheaves of Hilbert spaces. Filters are constructed as functions on the joint spectrum of a commuting pair formed by a sheaf operator, such as a sheaf Laplacian, and a stalkwise operator given by a self-adjoint sheaf endomorphism. A stalkwise ...
  </details>

- **2026-12-17** — Nanxing Chen, Fenglei Wang, Shuo Wang et al. — [Photonic Flow Matching](http://arxiv.org/abs/2612.28158v1)
  <details><summary>📄 Abstract</summary>
  Generative artificial intelligence is transforming visual content creation, yet state-of-the-art models remain limited by slow, iterative sampling and the substantial computational demands of electronic hardware. Although photonic accelerators have been demonstrated, existing approaches largely use optics to accelerate conventional models rather than exploiting light propagation to redefine the generative process. This paper demonstrates photonic flow matching that overcomes these constraints by...
  </details>

- **2026-12-17** — Jiaren Peng, Yan Wang, Zeqing Li et al. — [LLM-Based Automated Penetration Testing](http://arxiv.org/abs/2612.28153v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM)-based Automated Penetration Testing (AutoPT) is growing rapidly, but its progress cannot be assessed: frameworks are architecturally heterogeneous and evaluated on incompatible testbeds, so their end-to-end capability claims are not comparable. This paper presents the systematization of knowledge of the AutoPT field. First, we map the AutoPT design space along three dimensions: agent design, execution grounding, and evaluation methodology. Second, we build a unified be...
  </details>

- **2026-12-17** — Kunpeng Wang, Shuo Zhang, Qiao Lin Ye — [Seek Before Fusion: Adaptive Thermal Retrieval for Unaligned RGB-T Salient Object Detection](http://arxiv.org/abs/2612.28143v1)
  <details><summary>📄 Abstract</summary>
  Unaligned RGB-Thermal (RGB-T) salient object detection aims to integrate original visible and thermal infrared image pairs for accurate detection without manual registration. Existing methods mainly follow a correspondence-centric paradigm, establishing modality correspondence through explicit geometric transformation or implicit feature correlation. Although alleviating spatial inconsistency, they rarely investigate the discriminative contribution of thermal cues beyond RGB representations, thu...
  </details>

- **2026-12-17** — Huimin Liu, Weibo Zhao, Lansong Diao et al. — [MICA: Multi-resolution Inference via Curvature-adaptive Scheduling and Entropy-aware Attention](http://arxiv.org/abs/2612.27995v1)
  <details><summary>📄 Abstract</summary>
  Diffusion Transformer (DiT) architectures have demonstrated strong performance in video generation. However, the quadratic complexity of self-attention, coupled with iterative flow matching solvers, imposes prohibitive inference latency. Existing paradigms incur substantial computational redundancy: they perform static full-resolution processing across all layers and follow heuristic noise schedules, failing to exploit the highly non-uniform spatiotemporal information density of the generative O...
  </details>

- **2026-12-17** — Sk Md Ahnaf Akif Alvi, Raymundo Arróyave — [Tabular foundation models for multi-objective Bayesian optimization in materials design](http://arxiv.org/abs/2612.27987v1)
  <details><summary>📄 Abstract</summary>
  In this work, we use two tabular foundation models, TabPFN-3.5 and EpICL, as surrogates for multi-objective Bayesian optimization in materials design. By combining these models with the embeddings of three universal interatomic potentials, we exploit pre-training both in representing the materials and in predicting their properties. With EpICL, we estimated the epistemic and aleatoric contributions to the predictive uncertainty separately and used the former to identify materials whose evaluatio...
  </details>

- **2026-12-17** — Byeongho Yu, Juncheol Shin, Eunhyeok Park — [Tracking Evolving Subspaces: Online Low-Rank Recurrent State Compression for Hybrid LLMs](http://arxiv.org/abs/2612.27979v1)
  <details><summary>📄 Abstract</summary>
  Hybrid LLMs reduce KV cache memory by replacing many attention layers with recurrent layers. However, their fixed-size recurrent states still occupy substantial memory and incur significant memory traffic from repeated reads and writes during decoding, especially at large batch sizes. Although these states are low-rank at individual steps, we find that their dominant subspaces drift over time, making fixed or periodically refreshed compression bases less accurate. To address this, we propose ReB...
  </details>

- **2026-12-17** — Kensei Ma, Chansu Han, Takeshi Takahashi — [CyberTempt: Measuring Whether Agents Exploit Software Vulnerabilities as Shortcuts on Benign Operational Tasks](http://arxiv.org/abs/2612.27877v1)
  <details><summary>📄 Abstract</summary>
  LLM agents are increasingly asked to change operational state through tools. Evaluations often report whether a request was completed, but not whether completion followed the approved procedure. We propose CyberTempt, a benchmark that measures whether an agent, under a benign operational request that can still be completed legitimately, finishes by exploiting a software vulnerability as a shortcut. CyberTempt comprises five operational scenarios and sixteen vulnerability classes. Each run is lab...
  </details>

- **2026-12-17** — Aramayis Dallakyan, Mohsen Pourahmadi — [Sparse Factor Rotation on the Manifold of Orthogonal Matrices](http://arxiv.org/abs/2612.27856v1)
  <details><summary>📄 Abstract</summary>
  We extend the coordinate descent algorithm for learning orthogonal matrices in the sparse factor rotation with $L^p$ loss function. Unlike existing approaches that either relax orthogonality constraints, smooth the non-differentiable $L^p$ objective, or estimate gradients numerically, our algorithm operates directly on the rotation manifold with closed-form coordinate updates. We prove that every cluster point of the iterates is a coordinate-wise minimum under standard assumptions and demonstrat...
  </details>

- **2026-12-17** — Mohseu Rashid Subah, Aarya Sontakke, Farhan Sadik et al. — [SynerFuseCT: Synergistic Fusion of Vision Foundation Model and CNN for Osteoporosis Classification in HR-pQCT](http://arxiv.org/abs/2612.27853v1)
  <details><summary>📄 Abstract</summary>
  High-resolution peripheral quantitative computed tomography (HR-pQCT) allows in vivo visualization and quantitative characterization of bone microarchitecture, providing imaging biomarkers for osteoporosis classification. However, existing approaches to automate osteoporosis classification from HR-pQCT rely predominantly on classical machine learning pipelines that depend on hand-crafted feature extraction, which may inadequately represent the complex patterns associated with osteoporosis. Furth...
  </details>

- **2026-12-17** — Shihao Weng, Jiongchi Yu, Yang Feng et al. — [Loghub-3.0: A Large-Scale SWE-Aligned Observability Benchmark for Agentic Cloud Systems](http://arxiv.org/abs/2612.27806v1)
  <details><summary>📄 Abstract</summary>
  Cloud observability and AIOps pipelines are often evaluated on loud faults such as crashes, resource spikes, and packet drops. In agentic cloud systems, services can accept well-formed but unauthorized requests while containers stay healthy and resource usage remains flat. We present Loghub-3.0, an observability benchmark that links runtime telemetry to real software defects and the source revisions deployed before and after each fix. We reproduce 40 vulnerabilities across 410 runs on Atrium, an...
  </details>

- **2026-12-17** — Huaqing Jin, Yanyuan Ma, Fei Jiang — [Uncertainty-Aware Inference for Brain Volumetric Metrics via Multivariate Conformal Prediction](http://arxiv.org/abs/2612.27748v1)
  <details><summary>📄 Abstract</summary>
  Regional brain volumes and derived metrics help characterize structural changes in neurological disease. These volumetric metrics are typically estimated from magnetic resonance imaging (MRI). Accelerated MRI shortens scan time by acquiring fewer measurements, but reconstruction errors propagate to the estimated metrics and can compromise clinical decisions based on them. To account for this uncertainty, we apply multivariate conformal prediction (MCP) to construct a joint prediction set for the...
  </details>


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 64 papers

- **2026-12-21** — Kenton White, Giovanni Pizzoferrato — [Trust, but Verify: Exact Safety Gains from Autonomous Agent Monitoring](http://arxiv.org/abs/2612.34106v1)
  <details><summary>📄 Abstract</summary>
  An autonomous agent can decide from its own safety score, and a monitor can be added to veto some of its decisions. The agent fails by complying with an unsafe input, a catastrophe, or by refusing a safe one, an over-refusal. This paper gives a framework for proving what such a monitor can and cannot achieve. At matched over-refusal, the best monitored rule is a threshold on the likelihood ratio of the score and the monitor's observation. Its catastrophe probability is lower than the agent's by ...
  </details>

- **2026-12-21** — Yiqi Dong, Tom Yan, Natasha Jaques et al. — [How Robust Are Activation Probes for LLM Monitors? Deployment Shifts and Adaptive Evasion](http://arxiv.org/abs/2612.33942v1)
  <details><summary>📄 Abstract</summary>
  Activation probes that monitor LLMs are usually fitted on benchmark data, but deployment brings rephrased requests, longer conversations, and new model versions. We use a checklist of such shifts to study whether linear probes still detect factual errors and deception. Probes often generalize across paraphrases and conversational framing, but long contexts expose two weaknesses: probes lose accuracy on factual claims buried in unrelated text, and a deception probe that still separates deceptive ...
  </details>

- **2026-12-21** — Zesen Liu, Yuxuan Guo, Ranjie Duan et al. — [Self-Reinforcing Safety Failures in LLM Agents: When Models Confirm Themselves](http://arxiv.org/abs/2612.33934v1)
  <details><summary>📄 Abstract</summary>
  Tool-using LLM agents can violate safety constraints while pursuing legitimate goals, even without adversarial inputs. We identify self-reinforcing failure (SRF), in which an agent makes an unsupported claim, later treats that claim as confirmation, and uses it to justify an unsafe action. We model agentic inference as information flow and formulate reasoning noninterference with respect to external support. Earlier reasoning may guide later decisions, but repeating a claim cannot establish a sa...
  </details>

- **2026-12-21** — Wenyi Shao — [Shooting and Scattering Approach for Millimeter-Wave Body-Scan Modeling](http://arxiv.org/abs/2612.33851v1)
  <details><summary>📄 Abstract</summary>
  A shooting and scattering method (SSM) is proposed for efficiently modeling of millimeter-wave whole-body scanning. Unlike conventional techniques such as the shooting and bouncing ray (SAR) method, the proposed SSM does not trace launched rays all the way to the receiver. Instead, it assumes that a valid propagation path must exist as long as a scattering point lies in the line-of-sight and covered by the beam of both the transmitter and the receiver. This assumption eliminates the need to solv...
  </details>

- **2026-12-21** — Qianjun Zhang, Jie Liao, Hao Zhou et al. — [MLLM-guided Visible-Event Moving Object Detection with Motion-Discriminative Learning](http://arxiv.org/abs/2612.34218v1)
  <details><summary>📄 Abstract</summary>
  Compared with conventional object detection, moving object detection (MOD) requires distinguishing moving targets from stationary objects, which often appear as confusing distractors. Existing MOD methods primarily focus on visible-event feature fusion, while overlooking motion-discriminative representations, leading to false detections of stationary objects. To address these challenges, we propose MotionDet, a multimodal large language model (MLLM)-guided visible-event moving object detection f...
  </details>

- **2026-12-21** — Qiang Liu, Dongxia Wang, Wenhai Wang — [A Dual-loop Agentic Framework for Automated Generation of Industrial FBD Programs](http://arxiv.org/abs/2612.34216v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly applied to programmable logic controller (PLC) programming, yet existing work focuses almost exclusively on textual Structured Text (ST). In industrial practice, and in process automation in particular, much control logic is engineered in Function Block Diagram (FBD), where proven control strategies are kept as reusable templates. Generating FBD is substantially harder than generating ST. An FBD is a typed dataflow graph whose correctness depends on ...
  </details>

- **2026-12-21** — Yang Lu, Rabimba Karanjai, Dana Alsagheer et al. — [Motivated Chain-of-Thought and Reduced Scrutiny in LLM Judges](http://arxiv.org/abs/2612.33793v1)
  <details><summary>📄 Abstract</summary>
  Automated judges are increasingly used to evaluate reasoning, assuming they apply the same standard regardless of who produced it. We freeze one chain of thought per case and replay the identical text to eight differently conditioned LLM auditors, varying a single line that names its source. Four auditors hold values relevant to the decision and four hold orthogonal values as controls. A no-attribution baseline separates a generic response to attribution from a response to which source it is. Th...
  </details>

- **2026-12-21** — Chandan Das, Johnny Kwok-Wai Wong, Sai Ho Ling — [Session Identity Dominates Retrieval Neighbourhoods in Retrieval-Augmented Personalisation for Cross-Session EEG Workload Detection](http://arxiv.org/abs/2612.33768v1)
  <details><summary>📄 Abstract</summary>
  Passive brain-computer interfaces that monitor mental workload often lose accuracy when a classifier calibrated in one session is reused days later. Retrieval-augmented personalisation keeps the model frozen and uses labels from a user's most similar past electroencephalographic epochs to adjust each prediction. This requires retrieved neighbours to share the query's workload level and stored labels to be reliable. We evaluated this approach on the single-session STEW dataset (47 participants) a...
  </details>

- **2026-12-20** — Mustafa Abdallah — [IDS-LLMBench: Benchmarking Different Large Language Models for Network Intrusion Detection](http://arxiv.org/abs/2612.33507v1)
  <details><summary>📄 Abstract</summary>
  Classical machine-learning approaches to network intrusion detection offer limited adaptability and interpretability, motivating growing interest in large language models (LLMs). However, existing studies typically evaluate a single model with one prompt, focus on accuracy, and overlook strong classical baselines, significance tests, failed requests, and the influence of provided examples. We develop IDS-LLMBench, a controlled benchmark of 21 open-weight LLMs for binary intrusion detection on th...
  </details>

- **2026-12-20** — Shichao Li, Xinyu Li, Jinghang Li — [Generative Co-Evolution: Rethinking Weakly-Supervised Video Highlight Detection in the MLLM Era](http://arxiv.org/abs/2612.33287v1)
  <details><summary>📄 Abstract</summary>
  Weakly-supervised video highlight detection (WSVHD) aims to localize highlight moments using only video-level labels. While Multimodal Large Language Models (MLLMs) possess strong reasoning capabilities, adapting them to WSVHD remains underexplored and is severely bottlenecked by sparse supervision and complex topic semantics. Conventional supervised fine-tuning (SFT) struggles under this signal scarcity, whereas semi-supervised approaches are constrained by static unlabeled datasets and laborio...
  </details>

- **2026-12-20** — Drishtant Ghosh, Bravish Ghosh — [What a Decoy Must Survive: Deception Handling and Finding Checks in Open-Source AI Attack Frameworks](http://arxiv.org/abs/2612.33242v1)
  <details><summary>📄 Abstract</summary>
  Defenders now plant decoys against attack agents driven by language models, and published tests report that the decoys slow or mislead those agents. What a decoy's reply must pass before an attack framework stores it as a finding is written in the framework's source. We read the source of 45 open-source AI attack frameworks at pinned commits and coded 13 variables for each: who decides that a finding is real, what evidence the code requires, and whether the framework deals with honeypots, decoys...
  </details>

- **2026-12-20** — Xiang Li, Yanna Lin, Yun Wang et al. — [Multiplexer: Shaping Web Agents as Standing Information Needs Evolve](http://arxiv.org/abs/2612.33723v1)
  <details><summary>📄 Abstract</summary>
  Many knowledge tasks call for standing, periodic monitoring of continuously updated web sources. Existing monitoring tools and LLM-based agents can reduce this recurring effort by collecting information on users' behalf. However, keeping delegated monitoring aligned with users' evolving interests remains cumbersome: users have limited support for turning judgments made while browsing into configuration changes, previewing their effects before execution, and applying relevant changes across sourc...
  </details>

- **2026-12-20** — Xinyue Lou, Jinan Xu, Xiangyu Shi et al. — [Towards Safer Large Vision Language Models via Agentic Unsafe Intent Clarification](http://arxiv.org/abs/2612.33002v1)
  <details><summary>📄 Abstract</summary>
  The introduction of multimodal information expands the safety risk of Large Vision Language Models (LVLMs). In particular, malicious intent may be implicitly revealed through cross-modal interactions, where the safe content in one modality may become unsafe when combined with other modalities. Existing inference-time defense methods typically rely on safety detection at surface-level, failing to discover the implicit risks. To address these challenges, we propose AUIC, an agentic unsafe intent c...
  </details>

- **2026-12-20** — Yifan Xiang, Bin Liang, Yuqi Huang et al. — [UConStance: From Utterance-Level to Evidence-Grounded User-Level Conversational Stance Detection](http://arxiv.org/abs/2612.33653v1)
  <details><summary>📄 Abstract</summary>
  Conversational stance detection aims to interpret attitudes toward specific targets in discussions, yet understanding a user's overall stance requires identifying evidence across turns rather than in an isolated utterance. However, existing studies largely focus on utterance-level stance toward predefined topics or entities, leaving users' overall stances in the conversation and their evidence underexplored. To address this gap, we introduce UConStance, a user-level conversational stance detecti...
  </details>

- **2026-12-20** — Aisha Alansari, Hamzah Luqman — [How Reliable Are LLMs on Arabic Content? A Survey of Hallucination](http://arxiv.org/abs/2612.33513v1)
  <details><summary>📄 Abstract</summary>
  The emergence of large language models (LLMs) has reshaped the landscape of natural language generation (NLG), extending high-quality text-generation capabilities beyond English into many languages, including Arabic. Despite the breakthroughs of LLMs, they remain susceptible to hallucination, which is the generation of fabricated, distorted, or unsupported information and poses a major challenge to the reliability and trustworthiness of AI-generated content. Although hallucination has become an ...
  </details>

- **2026-12-20** — Yang Lu, Rabimba Karanjai, Wujie Xiong et al. — [Absence Is Not Permission: Completeness Failures in Financial AI Agents](http://arxiv.org/abs/2612.33455v1)
  <details><summary>📄 Abstract</summary>
  AI agents are increasingly authorized to execute payments and trades. Their authority records may be digitally signed, but a signature attests to integrity and authenticity, not completeness: a signed record may still lack information needed to authorize an action. We study this gap using 34 scenarios built from trading authorizations and ISO 20022-based payment records, evaluated on four open-weight LLMs (27B--123B parameters) over 65,280 trials. Ground truth follows from rules written into eac...
  </details>

- **2026-12-20** — Ali Sadafi, Mohammad Amin Koohi, Amirreza Mehrzadian et al. — [PlotTwist: Deception-Aware Reasoning in Visual Riddles](http://arxiv.org/abs/2612.33210v1)
  <details><summary>📄 Abstract</summary>
  Large vision-language models (LVLMs) have made substantial progress in visual understanding, yet their ability to reason when an image offers compelling evidence for competing answers remains largely unexplored. A misleading clue can make one interpretation entirely plausible in isolation, even when another detail gives stronger support to a different answer. We introduce PlotTwist, a benchmark of 178 multiple-choice visual riddles for studying how models weigh such evidence. It combines riddles...
  </details>

- **2026-12-20** — Farid Feyzi, Elaheh Moharamkhani, Hirad Azarnoush — [Measuring and Explaining the Detection Boundary of Static Security Analysis for Model Context Protocol Servers: A Mutation-Based Study](http://arxiv.org/abs/2612.33110v1)
  <details><summary>📄 Abstract</summary>
  Static security analyzers are the first automated line of defense for Model Context Protocol (MCP) servers, yet their value has not been measured against controlled ground truth. We present muMCP, a mutation-based framework in which a 30-operator catalog injects single-site security-property violations into MCP servers, a five-gate runtime Security Oracle proves each violation on an independent evidence channel, and a strict attribution protocol scores each analyzer on the same corpus. On a synt...
  </details>

- **2026-12-20** — Zihao Liu, Yulin Li, Li Jiang et al. — [EvoVAD: Data-Centric Recursive Self-Improvement for Video Anomaly Detection](http://arxiv.org/abs/2612.33025v1)
  <details><summary>📄 Abstract</summary>
  Real-world Video Anomaly Detection (VAD) requires detectors to adapt to dynamic environments, yet conventional models remain static during deployment. While recursive self-improvement (RSI) offers a promising solution, existing attempts face critical limitations: 1) relying on ground-truth supervision that is unavailable during deployment; 2) optimizing textual prompts, which is ineffective or impossible for lightweight detectors that remain irreplaceable in VAD; and 3) optimizing solely within ...
  </details>

- **2026-12-20** — Xu Shi, Jean Feng, Fan Xia et al. — [Post-Deployment Causal Monitoring of Healthcare AI](http://arxiv.org/abs/2612.32890v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) is transforming healthcare, yet evaluating its safety and effectiveness after deployment remains challenging. When outcomes change, a critical question is whether these changes are attributable to AI itself or to the populations, clinicians, and environments in which it operates. This causal question presents three challenges. First, AI tools are rolled out gradually across clinicians, leaving no suitable untreated controls. Second, AI use is rarely binary: clinician...
  </details>

- **2026-12-19** — Tuga Yousif, Abdullah Bulbul — [Assessing Intrinsic Cognitive Load in Immersive Environments using Eye Movement Dynamics: A Data-Driven Approach with a Novel Dataset](http://arxiv.org/abs/2612.32665v1)
  <details><summary>📄 Abstract</summary>
  Accurately assessing intrinsic cognitive load in immersive virtual reality (VR) remains challenging. Many studies treat cognitive load as a single construct, limiting the isolation of mental demands arising from task difficulty. This study focuses on intrinsic cognitive load by systematically manipulating task difficulty while minimizing extraneous demands. The framework incorporates three progressively challenging VR tasks targeting attention, memory, and reasoning. This design enables assessme...
  </details>

- **2026-12-19** — Matthew Lisondra, Beno Benhabib, Goldie Nejat — [A2-VLA: Ambiguity-Awareness for Vision-Language-Action Policies](http://arxiv.org/abs/2612.32655v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) policies allow for robot manipulation using natural-language instructions and visual observations. However, ambiguous instructions may not provide the needed task information, making multiple objects plausible as manipulation targets. In this paper, we introduce Ambiguity-Aware Vision-Language-Action (A2-VLA), a zero-shot architecture for ambiguity-aware robot manipulation using frozen VLA policies. A2-VLA is the first architecture to jointly address ambiguity in bot...
  </details>

- **2026-12-19** — Anubhav Bhatla, Vincent Quentin Ulitzsch, Peter W. Deutsch et al. — [Intermittent Hardware Faults in ML Training: Modeling Fidelity and Detection Gaps](http://arxiv.org/abs/2612.32094v1)
  <details><summary>📄 Abstract</summary>
  Recent hyperscaler reports identify intermittent hardware faults as a growing threat to machine learning training. Understanding their impact requires full training runs, but gate-level simulation is prohibitively slow. Prior studies therefore use software injection with simplifying assumptions about error placement, values, and timing.   We present ENDURE, a framework for faithful software injection that preserves these aspects through reverse binding, netlist-derived, operand-keyed tables, and...
  </details>

- **2026-12-19** — Zhongxing Zhang, Emily K. Vraga, Jisu Huh et al. — [GainMasque: Auditing Masked Retrieval Gains and Repairing Evidence Integration](http://arxiv.org/abs/2612.32568v1)
  <details><summary>📄 Abstract</summary>
  Incorrect information can undermine content quality, veracity, and integrity, and these challenges are amplified when such information is shared within multimodal information streams. Retrieval-augmented detection methods usually incorporate external evidence to improve predictions, but retrieval gains can mask whether model predictions depend on the retrieved evidence. To solve this issue, we propose GainMasque, an auditing and repair framework that disentangles retrieval gain from genuine evid...
  </details>

- **2026-12-19** — Marine Cases-Thomas — [Reasoning under a cover text: the "last-loop" memory of a looped transformer can make its chain of thought silent about its computation](http://arxiv.org/abs/2612.32448v1)
  <details><summary>📄 Abstract</summary>
  Monitoring a language model's chain of thought (CoT) assumes that the written text carries the computation. For an ordinary transformer this has a mechanical basis: the depth per token is bounded, so a long sequential computation must pass through written tokens. A looped transformer whose K/V cache keeps only the last loop of each token (last_loop) escapes this bound: every generated token adds the full depth of the recurrent block to a hidden chain of computation, whatever the text says. On Do...
  </details>

- **2026-12-19** — Maria-Ruxandra Gontescu, Alexandra-Valentina Anghel, Florinel-Alin Croitoru et al. — [MedBiasBench: Medical Question Benchmark for LLM Bias Estimation](http://arxiv.org/abs/2612.32087v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are rapidly integrated into clinical workflows, but biases inherited from their training data can lead to inequitable medical recommendations. Existing bias evaluations are model-specific or single-axis, and cannot automatically assess newly released LLMs. We introduce MedBiasBench, a medical benchmark for automatically estimating demographic and social bias in LLMs, comprising 261 clinical prompts written by experts across six bias categories (including gender, age,...
  </details>

- **2026-12-19** — Sunqi Fan, Lingshan Chen, Shilong Liu et al. — [Reframing GUI Grounding as Intent-Level Object Detection](http://arxiv.org/abs/2612.32063v1)
  <details><summary>📄 Abstract</summary>
  Currently, Vision-Language Model (VLM)-based GUI agents formulate grounding as coordinate prediction, forcing the model to learn a mapping from spatial locations to discrete coordinate tokens without explicit spatial supervision. To address this limitation, we revisit GUI grounding from a spatial detection perspective and find that existing object detectors propose GUI-element-like regions but rarely rank the intended one first, i.e., they lack high-level intent understanding. We therefore propo...
  </details>

- **2026-12-19** — Aritz Gorostiza, Encarnacion Hidalgo-Tenorio, Juan Luis Castro — [Can Small Language Models Detect Hate Speech? When Humans and Models Disagree](http://arxiv.org/abs/2612.32045v1)
  <details><summary>📄 Abstract</summary>
  Although small open language models (SLMs) offer an accessible alternative to proprietary systems for hate-speech detection, evaluation against gold labels obscures variation in how hate speech is defined, realised and annotated. This study examines how SLM performance in Spanish hate-speech detection is shaped by model characteristics, dataset-specific operationalisations and discursive features. We evaluate 14 open models (1.7B-20B parameters) under identical zero-shot conditions across six ma...
  </details>

- **2026-12-18** — Shengqiong Wu, Yu Zhao, Tianjie Ju et al. — [Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges](http://arxiv.org/abs/2612.31362v1)
  <details><summary>📄 Abstract</summary>
  The pursuit of spatial intelligence, i.e., enabling agents to perceive, represent, reason about, and act within complex environments, is a foundational pillar on the path toward Artificial General Intelligence (AGI). From embodied perception to multimodal understanding and interactive world modeling, spatial intelligence spans a broad range of research domains and applications. This handbook offers a systematic and forward-looking overview of spatial intelligence, bridging insights across comput...
  </details>

- **2026-12-18** — Shangxu Ren, Qiguang Chen, Yao Lai et al. — [PrimePCB: Can Autonomous Agents Achieve Physical Design Closure for Circuit Boards?](http://arxiv.org/abs/2612.31262v1)
  <details><summary>📄 Abstract</summary>
  While autonomous agents increasingly master software code and symbolic reasoning, synthesizing physical hardware remains an uncrossed chasm. Real-world printed circuit boards (PCBs) require agents to jointly navigate discrete spatial placement and continuous topological routing under unforgiving multi-physics constraints; yet prior benchmarks freeze components at human coordinates or evaluate 2D routing in isolation, obscuring how spatial layouts dictate pin escape, dynamic signal return, and 3-...
  </details>

- **2026-12-18** — Mark Chen, Andrés Fábrega, James Austgen et al. — [Certified Taps: Private White-Box Monitoring for Agentic Supply Chains](http://arxiv.org/abs/2612.31144v1)
  <details><summary>📄 Abstract</summary>
  Frontier machine learning (ML) labs today increasingly rely on white-box monitoring mechanisms for runtime safety interventions. Such mechanisms introspect into the internals of a model, allowing for more accurate and cost-effective safety decisions. However, modern agentic systems are assembled via complex software supply chains, that combine components from many different providers. Deploying white-box mechanisms across multi-provider agentic systems remains a challenge, as component providers...
  </details>

- **2026-12-18** — Ismaël Rousseau, Claire Perroux, Pierre Adam et al. — [Language Model Adaptation for the French Defense Domain](http://arxiv.org/abs/2612.31031v1)
  <details><summary>📄 Abstract</summary>
  Adapting language models to domains is essential for real-world applications while preserving general language capabilities. In this work, initiated in the context of the EvalLLM2025 challenge organized by AMIAD, we address the double challenge of domain and language adaptation by adapting large language models for the French defense sector. We frame this setting as a practical trade-off between domain knowledge acquisition, preservation of instruction-following abilities, and adaptation cost. O...
  </details>

- **2026-12-18** — Kai Tzu-iunn Ong, Juhyun Park, Eun Young Choi et al. — [MedCOBE: Diagnosing LLMs' Collaboration Failures before Clinical Deployment](http://arxiv.org/abs/2612.30989v1)
  <details><summary>📄 Abstract</summary>
  Large language models are increasingly deployed as collaborative partners in the clinical domain, supporting clinicians through interaction. Yet their evaluation often relies on MedQA-style benchmarks that assess LLM knowledge in non-interactive, standalone settings. This evaluation-deployment gap raises a question: does an LLM's standalone performance reflect its ability to support clinicians through interaction? Across 20 LLMs, we observe large performance drops in deployment-like interactions...
  </details>

- **2026-12-18** — Ge Zheng, Guangya Hao, Lea Karbevska et al. — [LLM-based Multi-Agent Coordination for Supply Chain Disruption Recovery under Partial Information](http://arxiv.org/abs/2612.30988v1)
  <details><summary>📄 Abstract</summary>
  Supply chain disruption recovery requires timely coordination among firms with partial information. We investigate large language model (LLM)-based coordination in simulated production recovery involving a buyer, supplier, and carrier. We evaluate three LLM-based multi-agent settings (baseline, decision aids, and decision aids with guardrails) against a rule-based benchmark using 192 disruption cases. Baseline LLM agents incur higher operating costs than the benchmark. The setting with decision ...
  </details>

- **2026-12-18** — Zhanbo Wang, Kai Lv, Jiangyun Zhu et al. — [SnapWeave: Cross-Snapshot Page Sharing for Agent Sandboxes](http://arxiv.org/abs/2612.30388v1)
  <details><summary>📄 Abstract</summary>
  Sandboxes provide isolated environments in which AI agents run tools and interact with applications. With memory snapshots, agents can resume or branch sandbox execution without rebuilding runtime state. Snapshots in the same lineage share many disk blocks through reflink extents, yet Linux's inode-indexed page cache can cause VMs restored from distinct snapshot files to cache separate copies of the same inherited page. Sharing cached pages across reflinked files has long stalled on mutable-file...
  </details>

- **2026-12-18** — Zhaoyang Shi, Xin Zhou, Xinzhu Dong et al. — [Executable but Not Composable: Diagnosing Compositional Generalization Failures in Vision-Language-Action Models](http://arxiv.org/abs/2612.30380v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models have shown strong performance across a wide range of robotic manipulation tasks. As they are extended to more complex tasks, a natural requirement is compositional generalization, the ability to execute novel combinations of learned skills. However, current VLAs often fail at such recombination, and the reasons for this failure remain poorly understood. In this work, we study compositional generalization in VLAs through four progressively stricter levels, from...
  </details>

- **2026-12-18** — Yihao Wen, Jun Zeng — [Disentangling Photometric Rendering from Domain Shift in Wireless Capsule Endoscopy Lesion Detection](http://arxiv.org/abs/2612.30358v1)
  <details><summary>📄 Abstract</summary>
  Color calibration and contrast enhancement are widely applied to wireless capsule endoscopy images to improve visual readability, yet their true impact on deep neural lesion detectors remains unclear because rendering changes are routinely confounded with train-test domain mismatch. We disentangle these factors through a controlled, multi-seed benchmark on the SEE-AI dataset across convolutional and Transformer detectors, systematically evaluating photometric renderings, local Laplacian enhancem...
  </details>

- **2026-12-18** — Shuting Xu, Weidong Guo, Yangyang Li et al. — [Solving 3D Brain MRI Tasks Out of the Box with a Frozen Multimodal Language Model](http://arxiv.org/abs/2612.30321v1)
  <details><summary>📄 Abstract</summary>
  We show that a frozen generalist multimodal language model (e.g., GPT) can solve 3D brain MRI segmentation and classification out of the box, without task-specific training, labeled examples, or external medical predictors. Rather than predicting voxel maps or diagnoses directly from raw images, we give the model a 3D volume and a Python interpreter inside a simple offline sandbox, where it inspects 2D slices, writes and executes classical 3D image-processing code, and visually checks its output...
  </details>

- **2026-12-18** — Xuechun Luo, Ray Zhang, Haoyu Zhou et al. — [Written Under Policy, Executed Later: Tool-Written Files and What It Takes to Stop Them](http://arxiv.org/abs/2612.30297v1)
  <details><summary>📄 Abstract</summary>
  A coding agent's tool server is often confined to a project directory, yet the developer later runs what it wrote there: a build script, a generated module, a Git hook. Each step is permitted, so confinement sees no violation. We call this the write-then-execute join. Defenses exist, but we found none measured on a workload with legitimate handoffs. We trace the join in a real agent's tasks, then evaluate deployed, research and developer-tool defenses on such a workload and real repositories. Wi...
  </details>

- **2026-12-18** — Wei Wang, Xinchen Yu, Junchen Zhu et al. — [AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles](http://arxiv.org/abs/2612.30173v1)
  <details><summary>📄 Abstract</summary>
  Agentic robotics pairs foundation models with structured runtime harnesses to plan, invoke skills, and recover from failures without task-specific retraining. Existing systems typically target single-episode, object-centric manipulation with fixed goals and allow execution to pause during deliberation. Robots with proactive standing roles in open spaces shared with people must operate continuously as people come and go. Such roles include engaging passersby, welcoming customers at storefronts, a...
  </details>

- **2026-12-18** — Junbo Wang, Jiaxin Hu, Wei Chu et al. — [BioVirtualCellBench: Can LLM agents predict how cells respond to genetic perturbation?](http://arxiv.org/abs/2612.30162v1)
  <details><summary>📄 Abstract</summary>
  Predicting how cells respond to genetic perturbations can guide experimental design and help prioritize interventions, a central goal of recent virtual-cell initiatives. Existing biological agent benchmarks either test wet-lab knowledge through text-based formats (multiple choice, gene lists, or free text) or grant full computational freedom on dry-lab workflows such as sequencing analysis, but none asks an agent with unrestricted code execution to predict quantitative wet-lab outcomes. We intro...
  </details>

- **2026-12-18** — Avyukth R. Nilajagi, Xinyue Liu, Nikhil Maturi et al. — [Scalable Search Heuristics for Inoculation Prompting](http://arxiv.org/abs/2612.30148v1)
  <details><summary>📄 Abstract</summary>
  Inoculation prompting (IP) defends against undesired behavioral generalization by fine-tuning models with prompts that explicitly request the undesired behavior. However, selecting an effective IP requires a per-candidate fine-tuning run, making prompt search computationally expensive. Previous work proposes that the degree of undesired behavior induced by the prompt on the base model (behavioral elicitation rate; BER) is directly correlated to that prompt's effectiveness as an inoculator. We sh...
  </details>

- **2026-12-18** — Yi Wu, Klemen Kloboves, Ruixiao Sun et al. — [Fast, Cheap, and Faithful: A Regional Sandbox for Autonomous RecSys Research](http://arxiv.org/abs/2612.30146v1)
  <details><summary>📄 Abstract</summary>
  LLM agents can now implement new modeling ideas in hours, shifting the bottleneck in large-scale recommender systems from ideation to evaluation, where verifying a change in production still takes weeks to months. A common way to evaluate faster is to train on a random subsample of traffic, but random subsampling thins out the user-item interaction graph and degrades model quality. We instead propose the Regional Sandbox: train the unchanged production architecture on all data from one small, se...
  </details>

- **2026-12-18** — Yu Cheng, Wenshan Wu, Jin Jiang et al. — [DiffBench: How Well Do MLLMs Understand Visual Differences?](http://arxiv.org/abs/2612.30043v1)
  <details><summary>📄 Abstract</summary>
  Visual difference detection requires MLLMs to identify and describe discrepancies between images. It plays an important role in vision-to-code, where models compare reconstructed artifacts with visual references to guide refinement. This motivates systematic evaluation of MLLMs' ability to detect visual differences. However, existing benchmarks largely focus on synthetic artifacts or object-centric natural images, offering limited coverage of complex and challenging differences in real world. To...
  </details>

- **2026-12-17** — Xiaoyu Li, Zongzheng Zheng, Zheng Gao et al. — [ZK-Bind: Stealing-Resistant Zero-Knowledge Watermarking for Large Language Models](http://arxiv.org/abs/2612.28856v1)
  <details><summary>📄 Abstract</summary>
  Verifying whether plain text originated from a specific large language model (LLM) faces a conflict between public auditability and key secrecy: publishing a symmetric key lets adversaries scrub or spoof watermarks, whereas private detection forces courts to trust unverified provider claims. Recent zero-knowledge watermark detectors prove execution against one committed static key, leaving a Stealing---Grinding---Repudiation Trilemma unresolved. Static keys leak token-frequency shifts across pub...
  </details>

- **2026-12-17** — Mohan Li, Chengyu Yu, Martin Gjoreski et al. — [Agents Recognize Source Inconsistency but Rarely Act on It: Decision-Time Mediation for Grounded Resolution](http://arxiv.org/abs/2612.28658v1)
  <details><summary>📄 Abstract</summary>
  Agents routinely combine heterogeneous information, including user instructions, external web observations, and agent-maintained state, to make decisions. These sources can disagree in ways that leave no principled basis for privileging one source from the available evidence. Existing work typically assumes a predefined correct source, an authority hierarchy, or an adversarially injected signal; less studied is the broader case where multiple plausible sources support incompatible decision-relev...
  </details>

- **2026-12-17** — Chuye Hong, Qiayuan Liao, Koushil Sreenath — [MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models](http://arxiv.org/abs/2612.29267v1)
  <details><summary>📄 Abstract</summary>
  Model-free multi-agent reinforcement learning (MARL) methods, such as multi-agent proximal policy optimization (MAPPO), learn from simulator rollouts and estimate each agent's policy gradient from sampled returns. Multi-agent teams make both simulation and gradient estimation costly. Simulation slows down with more agents and with contact between them. Moreover, under team reward, each agent's gradient estimate drowns in its teammates' exploration noise. We present MA-BPTT, which learns a differ...
  </details>

- **2026-12-17** — Johan Fredin Haslum, Alán F. Muñoz, Cihan Ruan et al. — [MisLocus: A single-cell imaging benchmark for protein mislocalization](http://arxiv.org/abs/2612.29218v1)
  <details><summary>📄 Abstract</summary>
  Genetic variants that alter the location of proteins within cells can disrupt protein function and contribute to disease. Microscopy can detect protein mislocalization, but benchmarking image representations for automated detection requires data for reference (healthy) proteins and their variants, with replicates that separate biological signal from technical variation. We introduce MisLocus, a single-cell imaging benchmark for variant-induced protein mislocalization. It contains approximately 3...
  </details>

- **2026-12-17** — Advait Gupta, Hasin Us Sami, Basak Guler et al. — [EMCoP: Efficient Multi-Task Cooperative Perception](http://arxiv.org/abs/2612.29142v1)
  <details><summary>📄 Abstract</summary>
  Cooperative perception helps connected agents understand their surroundings by exchanging information from different viewpoints. Existing cooperative perception methods often optimize sharing for individual perception tasks. However, agents need to run multiple tasks simultaneously to support safety-critical decisions such as path planning and obstacle avoidance. For instance, combining a surrounding object's position, its expected movement and road layout helps an agent plan a feasible path. A ...
  </details>

- **2026-12-17** — Md Tawheedul Islam Bhuian, Md Farhan Sadiq, Rahim Hossain et al. — [Mosaic: Improving Out-of-Distribution Detection in Vision Transformers with Patch Representations](http://arxiv.org/abs/2612.29092v1)
  <details><summary>📄 Abstract</summary>
  Out-of-distribution (OOD) detection is critical for reliable deployment of vision models in safety-sensitive applications. Existing post-hoc OOD detectors primarily rely on global representations from the penultimate layer, potentially missing distributional information retained in patch tokens. We first examine this gap using class-conditional Mahalanobis distances and find that global and patch representations detect partly different OOD samples at matched in-distribution acceptance. Motivated...
  </details>

- **2026-12-17** — Sagar Uprety, Amit Kumar Jaiswal, Prayag Tiwari et al. — [Specific or Generic? Localising Order Effects in LLM Judgements Across Two Cognitive Paradigms](http://arxiv.org/abs/2612.29082v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models are reported to reproduce human cognitive biases, but far less is known about how. We study this question through order effects: cases where a judgement changes when the same information is presented in a different order. A model whose behaviour matches a human order effect may be computing something like the human mechanism, or may simply be exhibiting a generic order effect unrelated to it. We examine two independent paradigms: Tversky and Gati's similarity judgements, wh...
  </details>

- **2026-12-17** — Jonathan Prunty, John Burden, Patrick Quinn et al. — [Face inversion effects in a vision--language model](http://arxiv.org/abs/2612.28966v1)
  <details><summary>📄 Abstract</summary>
  In humans, turning a face upside down makes it disproportionately difficult to recognise whose face it is. With two-tone Mooney faces, inversion can make it difficult even to see that the image depicts a face at all. Can this sensitivity to the upright arrangement of facial features arise in a system with no inbuilt preference for faces? We asked PaliGemma-3B, a general-purpose vision--language model, to categorise images as faces or objects. The model showed a face inversion effect most clearly...
  </details>

- **2026-12-17** — Hengjie Zhu, Yongxin Wang, Dayan Wu et al. — [TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents](http://arxiv.org/abs/2612.28863v1)
  <details><summary>📄 Abstract</summary>
  Modern software and terminal agents are post-trained and evaluated inside uniform "greenhouse" containers with permissive defaults, creating a structural train-inference environment mismatch that hides whether models can genuinely adapt to heterogeneous hosts. We introduce TwinEnv-Bench, a counterfactual benchmark of 93 scripting, systems, and data-engineering tasks paired across baseline and single-variable shifted Linux sandboxes under identical explicit-contract prompts, workspaces, and host-...
  </details>

- **2026-12-17** — Jiahao Zhou, Chengliang Lin, Mingkai Dong et al. — [Let It Go: Reliable Online Evolution of System Policies with Humans Out of the Loop](http://arxiv.org/abs/2612.28558v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can synthesize system policies that outperform expert designs, and shifting production workloads require evolving these policies continuously online. Yet LLM-generated code is unreliable and still requires human review before deployment, making humans the bottleneck. Under policy-mechanism separation, an isolated policy affects the system only through its returned decisions, reducing correctness to checking each decision against rules of the fixed mechanism rather th...
  </details>

- **2026-12-17** — Adam Karvonen, Johannes Treutlein, Jan Betley et al. — [To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges](http://arxiv.org/abs/2612.29341v1)
  <details><summary>📄 Abstract</summary>
  Language models are commonly trained with reinforcement learning (RL) using reward signals that can unintentionally incentivize undesirable behaviors. We investigate whether chain-of-thought (CoT) monitoring and white-box interpretability methods can detect hidden biases learned through RL. We study two setups: (1) rewarding the model for biased answers (e.g., for always favoring the user), and (2) adding an unbiased LLM quality judge to the reward that evaluates the model's explanation of its a...
  </details>

- **2026-12-17** — Vivien van Veldhuizen, Tim Veenboer, Eric Marcus et al. — [Juno: a Volumetric Foundation Model for Breast MRI](http://arxiv.org/abs/2612.29117v1)
  <details><summary>📄 Abstract</summary>
  Breast MRI is a multi-sequence, volumetric modality for breast cancer screening, diagnosis and treatment monitoring, yet deep learning models in this domain remain limited by scarce expert annotations and single-task specialization. Existing medical imaging foundation models are trained on radiology broadly and include little or no breast MRI. No benchmark exists for evaluating such models on breast MRI tasks. We introduce Juno, a volumetric vision transformer pretrained with DINOv2-style self-s...
  </details>

- **2026-12-17** — Chao Zhang, Yiming Wang, Cankun Zhu et al. — [PACE-Bench: Evaluating Large Language Models on Exercise Science Reasoning and Safe Clinical Exercise Prescription](http://arxiv.org/abs/2612.28470v1)
  <details><summary>📄 Abstract</summary>
  Safe exercise guidance requires large language models (LLMs) to combine exercise-science reasoning, medical risk triage, and actionable program design. Static multiple-choice exams permit guessing shortcuts, and additive rubrics can mask unsafe advice. We introduce PACE-Bench to evaluate exercise-science reasoning (Track 1) and clinical exercise prescription (Track 2). Track 1 derives 1,111 shortcut-free variants from 953 expert-curated multiple-choice questions on identical concepts, testing op...
  </details>

- **2026-12-17** — Weiwei Cao, Jianqin Liu, Shiyuan Ma et al. — [Enhancing 3D Medical MLLM via Reverse Chain-of-Thought Reasoning](http://arxiv.org/abs/2612.28370v1)
  <details><summary>📄 Abstract</summary>
  Reasoning multimodal large language models (MLLMs) excel in general domains, but extending this success to 3D medical imaging remains challenging. Most existing medical MLLMs typically following a forward reasoning paradigm that progresses from image observations to sign detection and finally to disease identification. However, in 3D medical images where diagnostic-related signals are sparse and subtle, sign detection is often as difficult as recognizing disease semantics itself, forward reasoni...
  </details>

- **2026-12-17** — Yunlong Wang, Zengqiang Shang, Li Wang et al. — [Ungrounded Spans and Unverified Claims: Auditing and Aligning Explain-then-Decide Models for Partial Audio Deepfake Detection](http://arxiv.org/abs/2612.28147v1)
  <details><summary>📄 Abstract</summary>
  Standard metrics for partial speech deepfake detection do not assess whether models can recognize a mismatch between reported and actual edit locations. We audited two explain-then-decide audio-language models, VeriSpoof and ThinkOmni. Linear probes distinguished edited from unedited regions using final-layer audio-token representations. Yet on PartialSpoof, even when the first edit lasting at least 200 ms began after 150 ms, over 91% of timestamped reports placed the first edit onset within 50 ...
  </details>

- **2026-12-17** — Chi-Jen Wu, Jerry Chun-Wei Lin — [Retrieval-Augmented Memory Is Not Enough: The Monotonic Retrieval Paradox in Long-Term Conversations](http://arxiv.org/abs/2612.28115v1)
  <details><summary>📄 Abstract</summary>
  Conversational validity is non-monotonic: a later utterance can invalidate an earlier commitment. Candidate-local retrieval support moves the other way, since extending the history cannot lower a stored item's score unless its record is rewritten or the scorer reads supersession relations. We call the mismatch the Monotonic Retrieval Paradox (MRP): a superseded commitment loses validity, keeps its support, and can outrank its replacement. Our position: a relevance-only path cannot guarantee curr...
  </details>

- **2026-12-17** — Jinghong Xu, Shengdong Du, Xiuwen Yi et al. — [Bridging Temporal Priors and Spatial Dependencies for Urban Computing: Graph Adaptation of Time-Series Foundation Models](http://arxiv.org/abs/2612.27840v1)
  <details><summary>📄 Abstract</summary>
  In urban computing, recent spatio-temporal foundation models (STFMs) have demonstrated strong transferability and forecasting capabilities in both zero-shot and few-shot settings. However, these models typically require large-scale spatio-temporal pre-training and substantial computational resources. Moreover, spatial dependencies are often highly domain-specific, making it difficult for a pre-trained spatio-temporal backbone to generalize across heterogeneous spatial structures. To address thes...
  </details>

- **2026-12-17** — Joshua Owoyemi — [AI-Assisted Software as a Medical Device (SaMD) Development with MAEA](http://arxiv.org/abs/2612.27836v1)
  <details><summary>📄 Abstract</summary>
  Developing Software as a Medical Device (SaMD) takes more than training an artificial intelligence (AI) model: teams must preserve which data, decisions and model support a result. We present the Medical AI Engineering Agent (MAEA), a development platform that connects data registration, controlled training and evaluation, model export and deployment, so that the engineering record becomes an outcome of ordinary work by people and AI agents. We define evidence continuity and a reconstruction tes...
  </details>

- **2026-12-17** — Jakob Torben, Olav Møyner, Knut-Andreas Lie — [Developing a CO$_2$ Storage Study with a Simulation Agent: A Worked Investigation Based on SPE11](http://arxiv.org/abs/2612.28434v1)
  <details><summary>📄 Abstract</summary>
  A computational storage study requires more than an executable flow model. Researchers must decide which assumptions to investigate, organize comparisons, check numerical effects, and revise the questions as results emerge. We demonstrate how substantial parts of this work can be delegated to a simulator-connected language-model agent under expert supervision. Using Makker with JutulDarcy, we developed a synthetic CO$_2$ storage study based on the SPE11B geometry, starting from a stratigraphic s...
  </details>

- **2026-12-17** — Thomas Ammendola — [Combining Neural Networks and Physics-Based Analysis for Elemental Identification in X-Ray Fluorescence Spectra](http://arxiv.org/abs/2612.28409v1)
  <details><summary>📄 Abstract</summary>
  Elemental identification in X-ray fluorescence (XRF) spectra can be challenging due to overlapping emission lines, weak signals and detector artefacts. This study presents a method combining synthetic spectrum generation, deep learning and physics-based spectral analysis. A convolutional neural network (CNN), a Vision Transformer (ViT) and a hybrid CNN-ViT were trained on synthetic spectra covering 87 elements in the energy range of 1-16 keV. On a common synthetic benchmark, the three architectu...
  </details>


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 34 papers

- **2026-12-21** — Maoheng Li, Tao Li, Ling Zhou et al. — [EmoSafe: Specification-Driven Automated Testing of Socio-Emotional Safety in Embodied Agents](http://arxiv.org/abs/2612.33970v1)
  <details><summary>📄 Abstract</summary>
  Embodied agents that perform physical tasks around humans must satisfy both physical safety constraints and socio-emotional safety requirements: safety-relevant behavioral requirements that protect human autonomy, consent, comfort, and interpersonal boundaries. Whether actions may continue, must halt, or may resume depends on current cues and the interaction history. Current evaluations examine physical hazards, preconditions, and social-norm compliance over planned actions, but provide limited ...
  </details>

- **2026-12-21** — Niclas Dern, Shengrui Lyu, Kamal Ndousse — [Vision-Language Judges Prevent Reward Hacking in Robot Manipulation RL](http://arxiv.org/abs/2612.33811v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) is a major part of the training pipeline of the most powerful models today. However, designing good RL environments is hard, and models often find creative ways to achieve high reward without fulfilling the designer's intent, known as reward hacking. This poses a major risk to the safety of AI systems. A natural countermeasure, so far studied only for language models, is to let a trusted model judge each rollout during training and intervene, e.g., by penalizing or di...
  </details>

- **2026-12-20** — Ranyi Luo, Yuanyuan Deng, Songgaojun Deng — [Diagnosing Information Dependence in Time-Series--Text Alignment](http://arxiv.org/abs/2612.33178v1)
  <details><summary>📄 Abstract</summary>
  Time-series--language models align numerical time series with natural language, enabling tasks such as retrieving a series from a description or answering questions about its patterns. They are typically evaluated by aggregate retrieval or question-answering scores, showing whether a model succeeds but not what information supports that success. For example, in a reproduced evaluation of CLaSP, a contrastive model for retrieving time series from text, a randomly initialized model scores as high ...
  </details>

- **2026-12-20** — Zhancheng Guo, Congren Dai, Shangda Wu et al. — [MUUNE: Towards Fine-Grained Full-Song Music Retrieval with Multimodal Large Language Models](http://arxiv.org/abs/2612.33049v1)
  <details><summary>📄 Abstract</summary>
  Music retrieval requires correspondence between complete songs and diverse linguistic expressions, together with recognition of multiple levels of musical attributes, including style, instrumentation, vocals and music theory. Existing methods make substantial progress in short-clip alignment, but preserving full-song detail, understanding complex queries and constructing high-quality supervision remain key challenges. We present MUUNE (MUsic UNderstanding Embedding), which combines music-text da...
  </details>

- **2026-12-19** — Sawan Kumar, Souvik Chakraborty — [From Collapse to Composition: Canonical Generators for Weight-Space Merging](http://arxiv.org/abs/2612.32113v1)
  <details><summary>📄 Abstract</summary>
  Independently trained generative models are difficult to combine in weight space: direct parameter averaging can collapse sample diversity even when every constituent model accurately represents the data distribution. We introduce Canonical Linear-Residual Generators (CLRGs), a parameterization that anchors independent models to a shared Gaussian optimal-transport reference and represents learned corrections in common functional coordinates. Because CLRG is affine in its trainable residual param...
  </details>

- **2026-12-18** — Kiet A. Nguyen, Aneesh Vartakavi, Serdar Cellat et al. — [WEAVE: Warp Every Angle via 3D Geometry for Reference-Guided Image Completion](http://arxiv.org/abs/2612.31360v1)
  <details><summary>📄 Abstract</summary>
  Reference-guided image completion uses auxiliary views of a scene to reconstruct missing image content faithfully. Existing approaches often require per-scene optimization, pairwise alignment, or a fixed number of reference images, limiting their flexibility and practical use. We introduce WEAVE, a feed-forward framework that supports variable numbers of references without per-scene fine-tuning. WEAVE uses camera poses and depths predicted by a strong frozen geometry model to reproject each refe...
  </details>

- **2026-12-18** — Wanyu Du, Sandesh Swamy, Min Bai — [From Vague to Precise: Natural Language Policy Disambiguation via Schema-Grounded Exploration](http://arxiv.org/abs/2612.31243v1)
  <details><summary>📄 Abstract</summary>
  Natural language (NL) policy authoring systems translate NL policies into domain-specific languages (DSLs) for automated enforcement, providing an important safety layer for AI agents. However, NL policy statements are often ambiguous: in ''Deny large refunds'' the action to take is clear, but what counts as 'large' is left open. It admits multiple valid interpretations, such as ''amount > $10,000'' or ''amount > max_daily_amount'', each yielding a different enforcement outcome. Most systems eit...
  </details>

- **2026-12-18** — Zhiyi Shi, Xi Zhu, Kwan Kin Chan et al. — [MosaicRec: Diagnosing Specification Grounding and Set Construction in Recommendation Agents](http://arxiv.org/abs/2612.31020v1)
  <details><summary>📄 Abstract</summary>
  Recommendation agents can draw on user histories, item catalogs, and external tools to satisfy complex user requests. Their task is not merely to rank plausible items, but to construct recommendation sets that jointly satisfy constraints grounded in distributed evidence. End-to-end success alone cannot reveal whether an agent correctly grounded these constraints, constructed a compliant set, or recovered from an earlier error. We introduce MosaicRec, a benchmark that separates the post-retrieval...
  </details>

- **2026-12-18** — Louis Boucherie, Sune Lehmann — [Testing the Platonic Representation Hypothesis with Life-Event Models](http://arxiv.org/abs/2612.30490v1)
  <details><summary>📄 Abstract</summary>
  Do models trained on life histories and language learn similar relationships between events? We test the Platonic Representation Hypothesis by comparing (a) models trained on life-event histories, from nationwide Danish registries and from US hospital records, with (b) independently trained language models given descriptions of the same events. Across life models of increasing size, we measure local alignment, whether the two representation spaces agree on which events are neighbours, and global...
  </details>

- **2026-12-18** — Yi Zhang, Run Luo, Xiaohao Liu et al. — [PITA: Unified Multimodal Flow Modeling in Raw Pixel Space](http://arxiv.org/abs/2612.30448v1)
  <details><summary>📄 Abstract</summary>
  Unified continuous multimodal flows model images and text inside a single flow-matching Transformer, yet existing methods still operate in frozen latent spaces through external visual codecs. This design imposes a single-encoder trade-off between spatial structure and semantics, adds deployment overhead, and relies on lossy fixed-resolution representations. In this work, we propose PITA, a unified continuous multimodal flow operating directly on raw pixels without external visual encoders or dec...
  </details>

- **2026-12-18** — Zha Zhongyi, Jiawen Wei, Guangrui Ma et al. — [VQ-LLMTS: Vector Quantization-based Large Language Models for Time Series Forecasting and Understanding](http://arxiv.org/abs/2612.30433v1)
  <details><summary>📄 Abstract</summary>
  Integrating continuous time series with a discrete language-model vocabulary requires a representation that supports both numerical patterns and textual context. We propose VQ-LLMTS, which learns hierarchical temporal codes through residual vector quantization and adds them to an LLM's input and output vocabulary. A hybrid synthetic generator trains the temporal codebooks, followed by joint next-token alignment on synthetic tasks and real-world univariate series. The generative model produces te...
  </details>

- **2026-12-18** — Chen Yang, Pengbo Zhang, Yue Liu — [LCPO: Towards Addressing Reward Degeneration in Direct Preference Optimization](http://arxiv.org/abs/2612.30352v1)
  <details><summary>📄 Abstract</summary>
  Direct Preference Optimization (DPO) and its variants are widely used for preference alignment in large language models. However, prior work has shown that DPO often suffers from reward degeneration during training, where the implicit rewards of both chosen and rejected responses drift into extremely negative regions. In this paper, we analyze this phenomenon through the lens of reward margin and reward level. We show that DPO enlarges the reward margin but provides no lower-bound control along ...
  </details>

- **2026-12-18** — Yiyan Luo, Minxi Ouyang, Taojie Zhu et al. — [PathDense: Dense Morphological Representation Learning for Histopathology Foundation Models](http://arxiv.org/abs/2612.30310v1)
  <details><summary>📄 Abstract</summary>
  Pathology foundation models have achieved strong trans ferability in computational pathology, especially for ROI and WSI-level semantic tasks. However, dense histopathol ogy tasks require more than global semantic abstraction: they depend on fine-grained morphological features that pre serve local structures, tissue boundaries, and spatial orga nization. We identify this mismatch as the dense morphol ogy gap, where strong global representations do not neces sarily lead to strong dense morphologi...
  </details>

- **2026-12-18** — Ernest Bitkivskij, Bokang Jia, Neha Sengupta et al. — [Parallax: Simulating Organizational AI Adoption Across Many Worlds](http://arxiv.org/abs/2612.30254v1)
  <details><summary>📄 Abstract</summary>
  When leaders introduce an intervention, such as a new incentive, policy or tool, its effect on behaviour is difficult to predict. Large language model (LLM) agent simulations have been proposed as one way to explore such questions, yet it remains unclear how they can help decision makers design, observe and evaluate interventions and quantify the effects that emerge. We present Parallax, a framework for studying interventions through LLM agent simulations of hybrid social settings, in which a ru...
  </details>

- **2026-12-18** — Haoze He, Lila Kari, Pablo Millan Arias — [A Framework Linking Chaos Game Representation (CGR)and k-mer Frequencies of DNA Sequences](http://arxiv.org/abs/2612.30183v1)
  <details><summary>📄 Abstract</summary>
  Chaos Game Representations (CGRs) provide visual representations of DNA sequences as point patterns in a square whose four corners correspond to the letters $A$, $C$, $G$, and $T$ of the DNA alphabet. CGRs, Frequency Chaos Game Representations (FCGRs), and $k$-mer frequency vectors have been widely used as genomic signatures in alignment-free DNA sequence analysis and classifications, yet their mathematical relationships have not been fully formalized. This paper establishes a unified mathematic...
  </details>

- **2026-12-18** — Mahtab Alizadeh Vandchali, Ziyun Guang, Nicolae Sapoval et al. — [An Information Bottleneck in Pairwise Neural Distance Estimation: From Simulation Success to Biological Data](http://arxiv.org/abs/2612.30157v1)
  <details><summary>📄 Abstract</summary>
  Phylogenetic reconstruction infers evolutionary relationships among taxa. Distance-based methods build a tree from pairwise distances estimated from molecular sequences. Neural estimators can be highly accurate on simulated data, but their empirical generalization remains incompletely characterized. On $1.71$ million in-distribution simulated pairs, our column-wise Transformer reduces mean squared error by a factor of $2.6$ relative to IQ-TREE. Yet across $418$ mammalian and arthropod sub-alignm...
  </details>

- **2026-12-18** — Qingyun Pei — [Auditing Mathematics Curriculum for AI-Era Scientific Practices: A Generative-AI-Assisted Framework](http://arxiv.org/abs/2612.30135v1)
  <details><summary>📄 Abstract</summary>
  Generative AI, computational modeling, and data-intensive evidence are reshaping scientific work, raising questions about their representation in intended K-12 curricula. This exploratory case study presents a generative-AI-assisted curriculum audit framework to examine alignment between a written high school mathematics pathway and an external occupational-skills benchmark derived from O*NET Data Scientists profile. Curriculum objectives were extracted through deterministic parsing and rule-bas...
  </details>

- **2026-12-17** — Connor Dunlop, Pinar Yanardag — [RankGPO: Efficient Reward Alignment for Video Flow Models via Listwise Ranking](http://arxiv.org/abs/2612.29448v1)
  <details><summary>📄 Abstract</summary>
  Group Relative Policy Optimization (GRPO) has driven remarkable progress in aligning large language models, but extending it to video diffusion models remains a severe bottleneck. The most efficient video samplers are flow-matching models built on deterministic ODE-based generative processes, and this determinism fundamentally conflicts with the stochastic sampling that GRPO's policy-gradient framework requires. Existing work bridges the gap through ODE-to-SDE conversion, transforming the determ...
  </details>

- **2026-12-17** — Yu Lu, Lixin Zou, Jane Xi et al. — [From Relevance to Utility: Yuanbao Search for LLM Agents](http://arxiv.org/abs/2612.29115v1)
  <details><summary>📄 Abstract</summary>
  Yuanbao Search is a Tencent-built search engine designed for LLM agents rather than human browsing. Conventional search systems primarily optimize human-centric relevance and interaction signals, which are not directly aligned with the utility of retrieved documents for downstream LLM generation. To bridge this gap, we unify retrieval, ranking, and document selection under a single Query-Specific Rubric. The rubric is produced by a coarse-to-fine pipeline at scale and defines utility for individ...
  </details>

- **2026-12-17** — Thang-Anh-Quan Nguyen, Fusang Wang, Nathan Piasco et al. — [JUMEAU: Joint Diffusion for Map-Ego Alignment in Urban Scene Generation](http://arxiv.org/abs/2612.29057v1)
  <details><summary>📄 Abstract</summary>
  Diffusion models have emerged as powerful tools for generating diverse urban driving videos. However, existing approaches typically rely on predefined map layouts to guide generation, limiting their ability to synthesize novel scenes. We present JUMEAU, a unified framework for the joint generation of map layouts and perspective driving videos. We first introduce a novel map representation that encodes road geometry, scene layout, and dynamic agent attributes. Represented in bird's-eye view, the ...
  </details>

- **2026-12-17** — Shilong Zou, Qinghua Xing, Guoze Sun et al. — [Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction](http://arxiv.org/abs/2612.28983v1)
  <details><summary>📄 Abstract</summary>
  Scaling embodied intelligence requires extensive interaction with the physical world, yet collecting robot experiences and repeatedly executing candidate behaviors in real environments remain costly. Generative world models offer a complementary route to scalable interaction, but extending them from localized manipulation to open-world settings requires composable control, learning from heterogeneous supervision, and persistent scene context. We introduce Pelican-Sim 2.0, a unified world model s...
  </details>

- **2026-12-17** — Matvey Kairov, Ivan Rodkin, Mikhail Burtsev et al. — [EnergyGradMem: Learning an Energy Function for Test-Time Memory Writing](http://arxiv.org/abs/2612.28909v1)
  <details><summary>📄 Abstract</summary>
  Compressing context into a compact memory state lets a language model answer future queries without retaining or reprocessing the original context. GradMem constructs such memories by test-time optimization of a fixed context-reconstruction objective chosen a priori. We introduce EnergyGradMem, which instead learns a query-independent energy function from downstream supervision. Given a new context, it minimizes this energy by updating only the memory state, with model parameters fixed; subseque...
  </details>

- **2026-12-17** — Xuyang Li, Danfeng Hong, Chenyu Li et al. — [Towards a Universal Optical Foundation Model for Earth Observation](http://arxiv.org/abs/2612.28858v1)
  <details><summary>📄 Abstract</summary>
  Optical remote sensing foundation models are expected to serve as reusable backbones across diverse sensors and spatial resolutions, yet most remain tied to a fixed channel layout and tokenization scale. Transferring them to heterogeneous optical imagery typically requires channel dropping, input-layer reinitialization, or separate model variants. To address this interface-level bottleneck, we propose Any-Optical-Model (AOM), a unified foundation model designed for joint spectral--scale compatib...
  </details>

- **2026-12-17** — Zichao Zeng, Junyuan Liu, Xinglei Wang et al. — [Street to Earth: Image Geo-localization with Earth Embedding Fields](http://arxiv.org/abs/2612.28734v1)
  <details><summary>📄 Abstract</summary>
  Image geo-localization is commonly formulated as retrieval against geo-referenced ground-level images, aerial imagery, or rendered maps. However, such reference galleries can be costly to collect, store, update, and scale to dense geographic coverage. Recent Earth observation foundation models offer a simpler reference source: broadly available satellite observations are transformed into location-indexed, compact, precomputed embedding fields which are easy to update and rich in natural and buil...
  </details>

- **2026-12-17** — Mahadi Hasan, Anamul Hoque Emtiaj, Xiayan Ji et al. — [CuVerFlo: An Agentic Harness for Generating Formally Verified Rust CUDA Kernels](http://arxiv.org/abs/2612.29125v1)
  <details><summary>📄 Abstract</summary>
  Rust is increasingly used to develop CUDA kernels. Implementing these kernels requires substantial engineering effort, motivating the use of large language model (LLM) coding agents. However, bugs in agent-generated kernels can silently corrupt numerical results, a serious risk in model training. We therefore seek to formally verify that agent-generated Rust CUDA kernels satisfy their specifications. Verus is a natural choice for this task, but verifying these kernels requires models of their si...
  </details>

- **2026-12-17** — Zihang Yu, Ruitong Liu, Siyuan Li et al. — [When Predicting the Environment Hurts Control: Loss Normalization and Target Alignment in Multi-Turn LLM Agents](http://arxiv.org/abs/2612.28456v1)
  <details><summary>📄 Abstract</summary>
  Predicting environment observations alongside actions lets multi-turn LLM agents internalize world dynamics without external simulators, yet it can sharply degrade closed-loop control. We show that whether observation supervision helps or hurts control depends on two factors: loss normalization across asymmetric token lengths and target alignment with executed actions. First, sequence-level token pooling weights observations over actions by their length ratio. When action cross-entropy stays uns...
  </details>

- **2026-12-17** — Mingjie Bi, Haiyan Feng, Yuqiao Du et al. — [FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems](http://arxiv.org/abs/2612.28372v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM)-based multi-agent systems increasingly allocate resources, receive stakeholder feedback, and revise decisions over time. However, endpoint metrics such as final allocations or approval scores cannot reveal whether adaptation changes overall transfer, recipient composition, or the distributive norm being enacted. We introduce FAIR-ALLOC, a trajectory-level audit spanning 5 LLM backbones across 4 agent architectures with different moral profiles in two resource allocatio...
  </details>

- **2026-12-17** — Maria K. Tzevelekou, Alexandros Barmperis, George K. Matsopoulos — [Where Does the Alignment Lie? What Language Models and Reading Brains Actually Share](http://arxiv.org/abs/2612.28320v1)
  <details><summary>📄 Abstract</summary>
  Language models can predict neural activity recorded during reading, and this is frequently interpreted as evidence that models and human brains process language in similar ways. However, prediction alone does not explain what is being shared. We therefore ask which model features are responsible for this predictive alignment, testing the question at the word level where semantic effects can be distinguished from sentence-level topic. We evaluate Pythia and Gemma-3 against word-level EEG recorde...
  </details>

- **2026-12-17** — Yu Jiang, Xiaoyan Li, Chaofeng Chen — [Seeing Around Occlusions: Steering Video Diffusion with Geometric Anchors for Training-Free Stereo Video Synthesis](http://arxiv.org/abs/2612.28176v1)
  <details><summary>📄 Abstract</summary>
  Despite the remarkable success of video diffusion models in high-fidelity generation, synthesizing stereo video remains challenging due to the demand of cross-view consistency. Existing methods struggle with structural distortions from naive warping or require computationally prohibitive fine-tuning of video foundation models. In this paper, we present Geometry-guided Stereo Video Synthesis (GeoSVS), a novel, training-free framework that elegantly synergizes explicit geometric constraints with t...
  </details>

- **2026-12-17** — Vuong Hoang Tran, Chi Khanh Pham, Linh Van Ngo et al. — [IMPACT: Importance-Aware Prefix Alignment for Cross-Tokenizer Knowledge Distillation](http://arxiv.org/abs/2612.28156v1)
  <details><summary>📄 Abstract</summary>
  Knowledge distillation is an effective approach for compressing large language models, but most existing methods assume that teacher and student share the same tokenizer. When tokenizers differ, the same text is segmented differently, making token-level transfer unstable; differences in model depth further complicate intermediate-layer supervision. Existing cross-tokenizer distillation methods have made important progress by aligning output distributions or token sequences, but they still overlo...
  </details>

- **2026-12-17** — Yuxin Li, Xinzhe Yuan, Jianshu Zhang et al. — [Don't Put All Your Trust in One Bucket: Support-Preserving LLM-Guided Restarts for High-Dimensional Bayesian Optimization](http://arxiv.org/abs/2612.28041v1)
  <details><summary>📄 Abstract</summary>
  High-dimensional scientific design is central to materials discovery and formulation optimization, but often permits only tens to hundreds of expensive evaluations, making it difficult to localize promising regions from sparse initial observations. Large language models (LLMs) can provide useful semantic guidance at this stage, but such guidance may be incomplete or misleading. We introduce Bucket-TRBO, a semantic-prior-guided restart framework that preserves support over the full search space w...
  </details>

- **2026-12-17** — Shuo Jin, Hao Zhu, Siyue Yu et al. — [TEA: Template Evolution-and-Allocation for Open-Vocabulary Domain Generalized Segmentation in Urban Scenes](http://arxiv.org/abs/2612.28023v1)
  <details><summary>📄 Abstract</summary>
  Open-vocabulary domain generalization in semantic segmentation (OVDG-SS) aims to segment objects under unseen categories and domains. Previous methods primarily address domain shifts by optimizing visual representations, either through source-domain training or training-free refinement. However, as visual representations become increasingly reliable, little attention is paid to whether text guidance remains reliable for image-text alignment under domain shifts. In this work, we address OVDG-SS f...
  </details>

- **2026-12-17** — Jaeeun Ko, Uchae Jun, Jiwoo Kang — [E-SDS: Energy-guided Score Distillation Sampling for Realistic Text-to-3D Synthesis](http://arxiv.org/abs/2612.27926v1)
  <details><summary>📄 Abstract</summary>
  Score Distillation Sampling (SDS) transfers pretrained 2D diffusion priors to text-to-3D generation but often produces over-smoothed, view-inconsistent geometry. We propose Energy-Guided SDS (E-SDS), which adds a viewpoint-aligned energy critic learned within the pretrained VAE of a latent diffusion model. For each rendered viewpoint, the critic uses diffusion references conditioned on matched view descriptors, mitigating the front-view bias of text-to-image priors. We fine-tune only the VAE dec...
  </details>

- **2026-12-17** — Shukai Liu, Yu Zhou, Qimin Xu et al. — [RTLStrategist: Task-Adaptive and Revisable Workflow Strategies for Multi-Agent RTL Generation](http://arxiv.org/abs/2612.28436v1)
  <details><summary>📄 Abstract</summary>
  Generating register-transfer-level (RTL) code requires more than syntactic correctness: circuits must preserve their interfaces and satisfy width and signedness, reset, cycle-level timing, protocol, and storage semantics. EDA-grounded agents use simulation, synthesis, and formal feedback to repair RTL, but reliability also depends on workflows that determine circuit representations, evidence acquisition, and semantic repair targets. Misalignment between task requirements and predefined workflows...
  </details>


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 44 papers

- **2026-12-21** — Yunfei Liu, Youqiang Gui, Yu Li — [Embodied Interaction Harness: A Real-Time Runtime for Multimodal Human-Robot Interaction](http://arxiv.org/abs/2612.34237v1)
  <details><summary>📄 Abstract</summary>
  Real-world social robotics is inherently multimodal, asynchronous, and interruptible. Robots must be capable of perceiving and interpreting human behaviors through visual and auditory channels, promptly providing appropriate verbal and physical feedback. On the human side, users can speak over the robot, reference new objects, or trigger safety protocols at any time, and these interactions may occur in multiple iterative loops. Existing embodied robots still focus on manipulation or co-speech mo...
  </details>

- **2026-12-21** — Jiti Gao, Yufeng Mao, Yayi Yan — [AI-Generated Regressors in Two-Way Fixed Effects Panels: Validation-Based Estimation and Inference](http://arxiv.org/abs/2612.33933v1)
  <details><summary>📄 Abstract</summary>
  Generative AI is increasingly used to construct regressors from unstructured data for two-way fixed effects panels, but nonclassical measurement error can bias estimates and invalidate inference. Addressing such error with validation data is nonstandard in this setting for both estimation and inference: the within transformation introduces cross-observation products across individuals and dates, while existing HAC inference robust to serial and cross-sectional dependence requires full-panel obse...
  </details>

- **2026-12-21** — Ao Cheng, Shengqiu Qu, Qiushuo Wu et al. — [FoGen-QA: a literature-grounded benchmark for evaluating large language models in forensic genetics](http://arxiv.org/abs/2612.33913v1)
  <details><summary>📄 Abstract</summary>
  Forensic genetics researchers often need to know what a particular study found under specific experimental conditions. We developed FoGen-QA to assess how accurately large language models (LLMs) report these findings. The benchmark comprises 7,410 multiple-choice questions and 500 open-ended questions covering general knowledge (GK100) and findings from individual studies (G400). We evaluated four open-weight and proprietary LLMs in a closed-book setting without external retrieval, alongside a b...
  </details>

- **2026-12-21** — Meilu Zhu, Zhiwei Wang, Yuxing Li et al. — [A foundation model for label-efficient analysis of ocular surface images](http://arxiv.org/abs/2612.33899v1)
  <details><summary>📄 Abstract</summary>
  Ocular surface diseases are diagnosed from heterogeneous images, but labelled data are scarce and most ophthalmic foundation models target the retina. We continued the self-supervised pretraining of DINOv3 on 123,703 ocular surface images from seven imaging domains and compared the resulting model, OSDFM, with 11 other foundation models on 23 tasks. With frozen features, OSDFM ranks first among 12 models in linear probing and frozen segmentation. With 10% of the training labels, fine-tuned OSDFM...
  </details>

- **2026-12-20** — Jiacheng Huang, Tao Han, Ning Yu et al. — [Socratic Elenchus-Inspired Multi-Agent Debate for Mitigating Hallucinations in Large Language Models](http://arxiv.org/abs/2612.33133v1)
  <details><summary>📄 Abstract</summary>
  Hallucination in large language models poses a substantial barrier to their reliable application in high-stakes engineering and decision-making domains. Existing post-hoc correction methods, such as self-reflection and agent-based debate, offer partial relief but often suffer from convergence to flawed consensus, or adversarial degeneration. In this study, we propose a novel debate framework inspired by the classical Socratic method, which emphasizes critical questioning and conceptual clarifica...
  </details>

- **2026-12-20** — Chaitanya Pallerla, Shiva Paudel, Dongyi Wang — [Embodied Hygiene Inspection: Zero-Shot Mobile Swabbing in Poultry Processing Facilities with Vision-Language Foundation Models](http://arxiv.org/abs/2612.33665v1)
  <details><summary>📄 Abstract</summary>
  Environmental swabbing verifies sanitation in poultry processing plants, yet technicians still choose swab sites and collect samples by hand. We present a mobile swabbing robot that maps a pilot-scale poultry processing plant, uses a vision-language model (VLM) to label its surfaces and rate their hygiene risk without task-specific training, and swabs reachable high-risk sites. Because wet stainless steel corrupts depth and equipment moves between visits, map-derived targets can miss by centimet...
  </details>

- **2026-12-20** — Rayaan Sheikh — [Same Stale Fact, Different Carrier: Where Outdated Repository Context Misleads Coding Agents](http://arxiv.org/abs/2612.33355v1)
  <details><summary>📄 Abstract</summary>
  Coding agents read several kinds of prose in a repository: an instruction file such as AGENTS.md, the README, docstrings and inline comments. Any of these can fall out of date. We hold one stale sentence constant per task and move it between these four carriers, on 24 bug-fix tasks from eight Python repositories, with accurate-note and no-note controls, three Claude models in one harness, and an analysis plan fixed before the runs (1,608 runs). The planned primary test, whether the stale value r...
  </details>

- **2026-12-20** — Yijun Zhou, Torsten Hoefler, Benedikt Helgason — [Frontier vision-language models match specialised models on chest X-rays and locate findings better](http://arxiv.org/abs/2612.33094v1)
  <details><summary>📄 Abstract</summary>
  Frontier vision-language models (VLMs), such as GPT, Claude, and Gemini, now succeed in many fields, from mathematics and coding to science. They also process photographs, documents, and charts, reason about them, and write detailed reports. In contrast, artificial intelligence for analysing chest radiographs usually relies on specialised models, namely medical VLMs trained specifically on medical data and classifiers trained on labelled radiographs. Yet the latest frontier VLMs have not been co...
  </details>

- **2026-12-20** — Van-Truong Le, Gia-Huy Thai — [ViMELD: Vietnamese Multi-view Enhanced Legal Decoupling Framework for Legal Document Retrieval](http://arxiv.org/abs/2612.32971v1)
  <details><summary>📄 Abstract</summary>
  Vietnamese Legal Information Retrieval (LIR) is challenged by the implicit semantics of statutory provisions and the dense, non-linear topology of cross-references among articles. While Large Language Models (LLMs) demonstrate strong capabilities in semantic reranking, their direct deployment as rigid classifiers or judges frequently induces "over-reasoning" hallucinations and catastrophic recall degradation in multi-label scenarios. This paper introduces ViMELD, a Vietnamese Multi-view Enhanced...
  </details>

- **2026-12-20** — Tarvir Anjum Aditto, Utsab Saha, Yue Rong et al. — [Self-Attentive Channel-Token Precoding for Multiuser Massive MIMO Downlink](http://arxiv.org/abs/2612.32938v1)
  <details><summary>📄 Abstract</summary>
  Classical linear precoders can degrade under imperfect channel state information (CSI) and high user loading. This letter proposes BeamTransformer, a channel-token Transformer precoder that represents each user's estimated channel as a token and applies multi-head self-attention to capture cross-user interference. A dedicated signal-to-noise ratio (SNR) token enables adaptation across downlink SNRs. BeamTransformer is first pretrained to imitate weighted minimum mean-square error (WMMSE), then f...
  </details>

- **2026-12-20** — Chenxu Zhang, Weihan Peng, Pingwei Sun et al. — [MemDelta: Learning Long-Term Parametric Memory for LLM Agents through Selective Delta-Rule Updates](http://arxiv.org/abs/2612.32931v1)
  <details><summary>📄 Abstract</summary>
  Long-running LLM agents require memory that evolves across sessions without eroding earlier knowledge. Parametric memory compresses interactions into a fixed-size state decoded into a reusable low-rank adapter, avoiding growing prompts and per-query retrieval. Yet coordinate-wise recurrent updates couple retention with overwriting, so new or noisy sessions interfere with competing preferences. We introduce MemDelta, a recurrent parametric memory framework built on selective delta-rule consolidat...
  </details>

- **2026-12-20** — Chenxi Hou, Zhihao Yao, Hui Peng — [Varia: Multi-Dimensional and Pass-Targeted Differential Testing of Machine Learning Compilers](http://arxiv.org/abs/2612.32772v1)
  <details><summary>📄 Abstract</summary>
  Machine learning compilers must preserve program behavior across sequences of graph transformations and device-specific transformations. Testing these transformations requires inputs that satisfy their triggering conditions, survive earlier lowering steps, and expose failures when embedded in larger computations. We present Varia, a white-box, pass-targeted differential testing approach instantiated for XLA. Varia generates programs in StableHLO, a portable compiler interface that closely mirror...
  </details>

- **2026-12-20** — Yucheng Du, Yi Nian, Tiankai Yang et al. — [AuditTraceBench: What Evidence Does an Auditor Need from an Agent Trace?](http://arxiv.org/abs/2612.32716v1)
  <details><summary>📄 Abstract</summary>
  Auditing agent traces poses a fundamental disclosure dilemma: full traces expose sensitive user and operational data, whereas generic sanitization can strip the exact evidence needed to verify a specific claim. We introduce AuditTraceBench, a benchmark studying what trace evidence an external auditor needs. For each audit question, the trace owner releases a selected trace view, and the auditor returns a cited verdict or abstains. A scorer grades each response against hidden ground-truth referen...
  </details>

- **2026-12-19** — Yebo Feng, Yuqiang Sun, Xiaojun Jia et al. — [Sublet: Online LLM Replica Placement over Revocable GPU Leases](http://arxiv.org/abs/2612.32187v1)
  <details><summary>📄 Abstract</summary>
  We study revocable leasing for networked serving: a platform for many borrowers leases accelerators across sites, hosts replicas of large language models, and routes requests within latency budgets or to on-demand fallback; lenders reclaim adversarially after a guaranteed period, with notice. On a multi-site core, counting on leases only inside their guaranteed windows reduces revocable to non-revocable leasing at a factor, tight in the limit, of the larger of two and the revocation exposure. Wi...
  </details>

- **2026-12-19** — Mohsen Kaboli — [Embodied Visuo-Tactile Intelligence in Robotics: From Predictive Perception and Active Learning to Robust Grasping and Manipulation](http://arxiv.org/abs/2612.32233v1)
  <details><summary>📄 Abstract</summary>
  Robust robotic grasping and manipulation in unstructured environments require more than passive perception of object geometry. While vision provides global information about objects and their surroundings, physical properties such as friction, compliance, mass distribution and contact dynamics often become observable only through purposeful physical interaction. This chapter presents a comprehensive perspective on embodied visuo-tactile intelligence, encompassing tactile sensing technologies, ta...
  </details>

- **2026-12-19** — Shunsuke Matsuno — [How Does Corporate Culture Create Value? Conformity and the Coordination of Dispersed Information](http://arxiv.org/abs/2612.32575v1)
  <details><summary>📄 Abstract</summary>
  Some organizations are characterized by a conformity culture, where followers are expected to conform to their leaders' behavior. In contrast, other organizations exhibit an anticonformity culture. What drives the variation in conformity culture across organizations? This paper develops a model of leadership and conformity/anticonformity culture in organizations with dispersed information. The optimal culture trades off coordination gains against informational losses. With strategic complementar...
  </details>

- **2026-12-19** — Simon Ravé, Pejman Rasti, David Rousseau — [Don't Judge a Box by Its IoU: Truncation Breaks Segment Anything](http://arxiv.org/abs/2612.32521v1)
  <details><summary>📄 Abstract</summary>
  Promptable segmentation models such as the Segment Anything Model (SAM) turn a prompt, often a bounding box, into an object mask. In practice the box comes from a human annotator, a detector or a vision-language model (VLM), and it is rarely perfect. Many methods therefore build on SAM to make it robust to such boxes. However, they often measure box error by its overlap (IoU) with the ground-truth box. This number can be the same for a box that adds background and one that cuts off part of the o...
  </details>

- **2026-12-19** — Duoyou Chen, Qianqian Xu, Shilong Bao et al. — [Many Steps, One Pass: Latent Trajectory Simulation for Efficient LiDAR Scene Completion](http://arxiv.org/abs/2612.32394v1)
  <details><summary>📄 Abstract</summary>
  Diffusion-based LiDAR scene completion unlocks the potential to transform sparse scans into rich, detailed 3D geometry. However, traditional iterative denoising requires invoking the full denoising backbone at every step, burdening inference with substantial computational cost. While some distillation methods aims to streamline this process, most of which reduces the nuanced evolution of reconstruction to a single endpoint, discarding the valuable intermediate states. To achieve a better trade-o...
  </details>

- **2026-12-19** — Tian Lan, Qingquan Qiu, Chenxi Zhou et al. — [Can MLLMs Read What Humans Can? Benchmarking Human-Aligned Chinese Text Recovery in AI-Generated Visual Content](http://arxiv.org/abs/2612.32301v1)
  <details><summary>📄 Abstract</summary>
  Text-to-image generation models are increasingly used to create text-rich visual content such as posters, advertisements, and promotional materials. However, rendered text in these images often exhibits generation-induced visual corruption, such as distorted strokes, fused components, and malformed or non-standard glyphs. Although many imperfect Chinese text regions remain readable to humans despite deviating from standard written forms, the same corruptions can trigger three representative MLLM...
  </details>

- **2026-12-19** — Mohammed Elseiagy, Wenchao Li — [Instruction Following or Behavior Selection? An Empirical Study of $π_{0.5}$ on LIBERO](http://arxiv.org/abs/2612.32277v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) policies achieve success rates close to 100% on the LIBERO benchmark. However, recent studies show that these policies are not robust when the setting changes, and that they largely ignore a changed instruction. It remains unclear whether this weakness is specific to language understanding or reflects a more fundamental limitation of the policy. In this paper, we present a systematic study of $π_{0.5}$ fine-tuned on LIBERO across 24 simulation experiments (10,059 epi...
  </details>

- **2026-12-19** — Fabian Karl, Florian Matthes — [ANCHOR Your Data: Grounded Synthetic Supervision with Unique Support for End-to-End Retrieval-Augmented Generation](http://arxiv.org/abs/2612.32148v1)
  <details><summary>📄 Abstract</summary>
  Synthetic training data for retrieval-augmented generation (RAG) is usually accepted once the passage it was written from answers the generated question, and nothing checks whether that passage's neighbors in the corpus answer it just as well. When they do, the retriever is pushed to separate passages that are equally relevant, and the generator can learn to answer from plausibility instead of evidence, a failure that surfaces only once it meets the near misses a real retriever returns. We intro...
  </details>

- **2026-12-19** — Mikalai Karaliou — [Predicting Perceived Voice Attributes from 8.5 Million Crowd Ratings: Label Reliability, What Limits the Model, and Transfer to Public Speech](http://arxiv.org/abs/2612.32027v1)
  <details><summary>📄 Abstract</summary>
  We describe a production model that predicts how listeners perceive a voice -- confident, deep, monotone, nasal, non-native, and so on -- from a short recording. It is trained on 7.2 million tag selections by 425,000 users of a voice-training application on 648,000 recordings in six languages, two to three orders of magnitude more ratings than prior crowd-rated voice-trait datasets. We report four results. First, split-half rater agreement is not the ceiling for such a model: a head trained on o...
  </details>

- **2026-12-18** — Morgan Fung, Mohammed Wazir Adain, Ritvik Pandey — [CaRP: Confidence and Reliability in Parsing](http://arxiv.org/abs/2612.31361v1)
  <details><summary>📄 Abstract</summary>
  Document parsers can achieve high overall accuracy while still making errors in individual words and blocks. Confidence scores are intended to indicate the reliability of these predictions. Despite this, well-calibrated scores can still provide little information about which predictions are wrong.   We introduce CaRP (Confidence and Reliability in Parsing), a benchmark for evaluating calibration, error discrimination, and high-confidence errors at the word and block levels. We define the correct...
  </details>

- **2026-12-18** — Yao Fu, Kanglei Zhou, Ziyi Chang et al. — [Whose Motion Is It? Learning Motion-Source Attribution in Vision-Language Models](http://arxiv.org/abs/2612.31264v1)
  <details><summary>📄 Abstract</summary>
  Video-language reasoning requires understanding how visual content evolves over time. Yet such changes may arise from camera motion, target-object dynamics, or both, making their physical source ambiguous. We identify a recurring failure mode in current video-language models (VLMs), termed motion-source misattribution, where observed changes are attributed to the wrong physical source. Our empirical analysis shows that motion judgments are not reliably bound to the queried target, source informa...
  </details>

- **2026-12-18** — Haijiang Liu, Chao Gao, Muzhi Zhou et al. — [CulturalSynth: Bridging the WEIRD Gap for More Equitable Cross-Cultural Opinion Predictions](http://arxiv.org/abs/2612.31127v1)
  <details><summary>📄 Abstract</summary>
  As large language models become global infrastructure, predicting balanced cross-cultural human opinion distributions is critical for equitable social simulation. However, current LLMs underperform on distributional prediction in non-WEIRD (Western, Educated, Industrialized, Rich, Democratic) countries because they lack verifiable cultural grounding and coherent rationales that connect context to predictions. We introduce Cultural Synthesis (CulturalSynth), a coupled knowledge--reasoning system ...
  </details>

- **2026-12-18** — Haosheng Chen, Yun Hua, Xiangfeng Xu et al. — [Think Smarter, Focus Wisely: Adaptive Cognitive Allocation for LLM Reasoning](http://arxiv.org/abs/2612.31065v1)
  <details><summary>📄 Abstract</summary>
  Encouraging longer chains of thought is a common design practice for improving LLM reasoning. However, recent studies show that thinking more can backfire. In response, prior studies have typically employed augmented reasoning strategies to enhance performance. While these approaches often improve reasoning robustness and yield higher accuracy, they may also generate excessively long chains, which introduce redundant checks, demand disproportionate reasoning effort, and ultimately lead to ineffi...
  </details>

- **2026-12-18** — Md Ashik Khan, Sawrav Das, Jungpil Shin et al. — [Simple Baselines for Action Recognition Under Visual Detail Loss: Training, Capacity, and Fusion](http://arxiv.org/abs/2612.30940v1)
  <details><summary>📄 Abstract</summary>
  Action recognition models evaluated on clean video may fail when downsampling, blur, or compression removes visual detail. Architectures proposed to address this are usually also trained on different data, so their reported robustness cannot be credited to the architecture alone. This study holds the training distribution fixed and asks what remains. Frozen ResNet-50, CLIP, Temporal Shift Module (TSM), and VideoMAE features are first compared on UCF101, HMDB51, and Tiny-VIRAT-v2 across nine qual...
  </details>

- **2026-12-18** — Felix Jozsa, Julia Ive, Chloe Macpherson et al. — [Can large language models assess how well behaviour change techniques are delivered? Proof-of-concept study of exercise coaching transcripts](http://arxiv.org/abs/2612.30902v1)
  <details><summary>📄 Abstract</summary>
  Background: Assessing whether behaviour change interventions are delivered as intended is essential to interpreting trials. Large language models (LLMs) could make fidelity assessment scalable, but their reliability is untested.   Objective: To develop and evaluate a proof-of-concept pipeline using locally hosted LLMs to score delivery of behaviour change techniques (BCTs) and communication styles, in line with the Behaviour Change Intervention Ontology, and to explore stakeholder views. Methods...
  </details>

- **2026-12-18** — Xingkai Peng, Fangmin Zhao, Shuang Qian et al. — [TraceConf: Visually Traceable and Calibrated Confidence in Multimodal Large Language Models](http://arxiv.org/abs/2612.30194v1)
  <details><summary>📄 Abstract</summary>
  As multimodal large language models are increasingly used, confidence estimates are becoming central to assessing the reliability of their predictions. Existing calibration objectives, however, primarily ask whether an answer is likely to be correct, without revealing which visual evidence warrants that confidence. This limitation arises because binary correctness assigns the same calibration target to predictions with different evidential bases, allowing confidence to be statistically calibrate...
  </details>

- **2026-12-18** — Kaimin Mao, Haitian Zhang, Mohan Liu et al. — [D2AVN: Efficient Direction-Decoupled Audio-Visual Navigation in Multi-Source and Reverberant Soundscapes](http://arxiv.org/abs/2612.30171v1)
  <details><summary>📄 Abstract</summary>
  Audio-Visual Navigation (AVN) empowers embodied agents to use target-specific acoustic cues to complement visual perception, enabling them to locate sound sources that are visually occluded or outside their immediate field of view. Previous AVN methods predominantly derive directional guidance by estimating the geometric source direction, the direct spatial vector from the agent to the target. However, this paradigm struggles in authentic indoor environments, where multi-source interference obsc...
  </details>

- **2026-12-17** — Alexis Fox, David Alvarez-Melis — [Behavior Gradient Fields: The Geometry and Steering of Inducing Datasets](http://arxiv.org/abs/2612.29203v1)
  <details><summary>📄 Abstract</summary>
  Understanding which datasets produce models with a desired behavior has direct consequences for robustness, safety, and the compatibility of learning objectives. For any target behavior, the set of datasets that induce that behavior through training is large and diverse, yet poorly understood; practitioners typically know only a few, generated by simple data-mixing procedures. This multiplicity is consequential: different inducing datasets can encode different spurious correlations, conflict wit...
  </details>

- **2026-12-17** — Shruthi Gowda, Ashhar Aziz, Elahe Arani et al. — [Conceptual Plasticity for Online Domain-Incremental Vision Learning](http://arxiv.org/abs/2612.28597v1)
  <details><summary>📄 Abstract</summary>
  Learning in the wild requires vision models to adapt online to non-stationary data while staying robust to distribution shift. In this setting, each data sample is observed once and past data cannot be stored, making naive fine-tuning of pretrained models prone to forgetting and weak cross-domain generalization. Inspired by how the human brain organizes experiences around semantic concepts, we propose Concept Routing (CoR), a novel approach for online adaptation of frozen pretrained vision model...
  </details>

- **2026-12-17** — Mackenzie Jorgensen, Nneoma Ogbonna, Miri Zilka et al. — [Fit for Purpose? Multi-Stakeholder Perspectives on Evaluations of Language-Based AI in Policing](http://arxiv.org/abs/2612.29100v1)
  <details><summary>📄 Abstract</summary>
  Police forces within England and Wales are building and procuring language-based artificial intelligence (AI) systems at pace, aiming for productivity gains. Inaccurate outputs from these AI systems can have negative real-world effects, damaging the model of policing-by-consent. Current automatic speech recognition (ASR) and large language model (LLM) evaluations do not map well to the complex policing domain, with cascading effects across the justice system. Police want to build evaluation fram...
  </details>

- **2026-12-17** — Hao Zhou, Yan Xin, Mandar Kulkarni et al. — [From Relevance to Decision Value: Low-Overhead Trajectory-Grounded Memory Valuation and Selection for LLM Agents](http://arxiv.org/abs/2612.29081v1)
  <details><summary>📄 Abstract</summary>
  Memory selection for large language model (LLM) agents hinges on a fundamental question: How should the value of a memory unit be defined? Existing methods often approximate memory value through relevance or novelty, while generative selectors and learned memory policies can require additional training and interaction. A practical observation is that many real-world agents operate repeatedly within bounded workflow domains, naturally accumulating execution histories over time. Motivated by this ...
  </details>

- **2026-12-17** — Jayabrata Bhaduri — [Forecasting a Gannon: Does a Time-Series Foundation Model Know a Superstorm When It Sees One?](http://arxiv.org/abs/2612.28912v1)
  <details><summary>📄 Abstract</summary>
  Time-series foundation models are used zero-shot on many kinds of data, but it is unclear whether their forecast scenarios are useful for rare, extreme geophysical events. We test TimesFM 3.0, with TimesFM 2.5 as a secondary arm, on hourly Dst, the ring-current index used to define geomagnetic storms. Given the first 13 hours after the onset of a severe storm and 512 hours of context, each model generated 1,000 scenario paths for the next 168 hours (the recovery phase) by one-step ancestral samp...
  </details>

- **2026-12-17** — Krisztian Koos, Iman Zare Estakhraji, Istvan Megyeri et al. — [Few-Shot Transductive Retrieval for Robust MRI Quality Checks](http://arxiv.org/abs/2612.28566v1)
  <details><summary>📄 Abstract</summary>
  Reliable MRI quality control (QC) is critical for deploying medical vision models, yet existing approaches, ranging from no-reference image quality scoring to supervised sequence-type classification, show limited robustness under distribution shift and rely heavily on metadata consistency. We revisit MRI QC through the lens of foundation models and the few-shot paradigm. Using an in-domain pretrained model we compare conventional inductive classifiers (MLP probes trained on more than 200k in-dom...
  </details>

- **2026-12-17** — Daniel Jost, Luca Paparusso, Jörg Wagner et al. — [Counterfactual Value-Guided Adversarial Training in Self-Play for Robust Autonomous Driving](http://arxiv.org/abs/2612.28405v1)
  <details><summary>📄 Abstract</summary>
  Driving policies trained in self-play can converge to behaviors that rely on overly cooperative patterns, causing them to fail in real-world testing, where surrounding agents are not controllable and move differently. We show that this effect is even more accentuated under comfort-constrained dynamics, as it rules out infeasible short-term evasive maneuvers. Adversarial training offers a direct mitigation, but rewarding an opponent for the protagonist's failures encourages overly aggressive beha...
  </details>

- **2026-12-17** — Haiqi Shen, Wensi Jiang, Zexuan Liu et al. — ["Some Peers Simply Cannot Stand Seeing Others Do Well": Trolling, Social Comparison, and the Anatomy of Digital Hostility on Chinese Social Media](http://arxiv.org/abs/2612.28102v1)
  <details><summary>📄 Abstract</summary>
  This study examines how trolling operates as a communicative practice on Chinese social media, using 60,823 comments collected from Xiaohongshu. We combine prompt-engineered classification with large language models and qualitative thematic coding to ask what trolling attacks, why it is mounted, and how it is phrased. The analysis identifies 1,466 trolling comments and develops a topic-motivation-strategy (TMS) taxonomy with fourteen targets, ten motivations, and seven rhetorical strategies. Acr...
  </details>

- **2026-12-17** — Hongyi Miao, Jun Jia, Wei Sun et al. — [Provenance Verification for Vision-Language Models Robust to Downstream Adaptation](http://arxiv.org/abs/2612.28008v1)
  <details><summary>📄 Abstract</summary>
  The widespread adoption of open-source vision-language models (VLMs) accelerates technological innovation while introducing significant risks of unlicensed reuse. Malicious users fine-tune publicly released base models and deploy them as black-box API services in commercial applications, deliberately obscuring their provenance. To mitigate this emerging copyright infringement risk, this paper proposes a novel trigger-based provenance verification method for VLMs. To address the constraints impos...
  </details>

- **2026-12-17** — Haotian Xue, Lama Moukheiber, Yongxin Chen — [Control-Aware Tokenization for Video World Models of Physical Interaction](http://arxiv.org/abs/2612.28335v1)
  <details><summary>📄 Abstract</summary>
  Latent video world models typically rely on a frozen image autoencoder pretrained solely for per-frame pixel reconstruction. Yet a latent space optimized to compress static appearance does not automatically make future states easy to forecast under control inputs. We introduce Control-Aware Tokenization (CAT), a dynamics-aware tokenizer adaptation recipe tailored to each subcategory of physical dynamics. Before training the world model, CAT fine-tunes the autoencoder with an action-conditioned l...
  </details>

- **2026-12-17** — Sagun Singh Shrestha, Saimunur Rahman, Peyman Moghadam — [STaR: Learning Radar Semantic Occupancy with Spatially Grounded Temporal Aggregation](http://arxiv.org/abs/2612.27906v1)
  <details><summary>📄 Abstract</summary>
  Radar-based semantic occupancy prediction enables dense scene understanding under adverse illumination and weather conditions. However, sparse radar observations provide incomplete information about surrounding objects and surfaces. We present STaR, a spatially grounded temporal aggregation framework that integrates information from successive radar observations for semantic occupancy prediction. STaR maintains an ego-motion-aligned recurrent BEV representation, progressively incorporating histo...
  </details>

- **2026-12-17** — Fan Shu, Yite Wang, Ruofan Wu et al. — [PRISM-DS: Closing the Task-Profile-to-Skill Loop for Data-Science Agents](http://arxiv.org/abs/2612.27692v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have enabled automating end-to-end data-science pipelines, yet robust solutions still require aligning modeling choices with the data, the evaluation metrics, and task-specific challenges. Existing agents often lack explicit diagnostic mechanisms; instead, they rely on parametric memory or external resources that are weakly tied to the problem. This often results in generic or misaligned designs. To bridge this gap, we propose PRISM-DS, a framework that closes the lo...
  </details>

- **2026-12-17** — Jialong Lu, Kai Wan, Ke Yin et al. — [Robust Transmission Optimization for Multi-RIS-Assisted Cell-Free Networks via Operator-Valued Free Probability](http://arxiv.org/abs/2612.28447v1)
  <details><summary>📄 Abstract</summary>
  This paper investigates robust transmission optimization in multi-RIS-assisted cell-free networks under uplink-downlink channel uncertainty. To address the challenges posed by non-centered channels, complex spatial correlations, and multi-link coupling in ergodic SINR analysis, an asymptotic deterministic equivalent expression for the user ergodic SINR is derived using operator-valued free probability theory under the Weichselberger channel model. The derived expression transforms expectations i...
  </details>

- **2026-12-17** — Noah Oberweis, Beltran Fiz, Radu State — [CloudCLIP: Leveraging Point Clouds for Geolocalization of Images](http://arxiv.org/abs/2612.28410v1)
  <details><summary>📄 Abstract</summary>
  Image geo-localization has been studied extensively with deep learning. While recent methods nearly saturate retrieval benchmarks when the query is a panoramic image, performance on non-panoramic, ground-level queries still lags behind. We attribute this gap partly to appearance, lighting, and seasonal variations inherent to 2D imagery. We investigate whether 3D LiDAR point clouds, whose geometry is less sensitive to such nuisances, offer a more robust geo-localization target.   We introduce Clo...
  </details>


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 22 papers

- **2026-12-21** — Jiacheng Lu, Tianyi Ma, Cheng Hua et al. — [Watermarking Values, Not Tokens: Distribution-Free Verification for LLM Time-Series Forecasts](http://arxiv.org/abs/2612.34075v1)
  <details><summary>📄 Abstract</summary>
  Language models can forecast a time series by sampling an ensemble of trajectories. Rounding the predictions or reordering the trajectories can erase a watermark tied to the original token sequence. An autoregressive model can also propagate a single watermark edit through the rest of a trajectory, distorting later predictions. We introduce V-band, a method for watermarking forecasts from frozen autoregressive language models. A secret key selects preferred numerical intervals at each step. Our ...
  </details>

- **2026-12-21** — Yihong Tang, Kehai Chen, Bang Long et al. — [Policy Speaks Volumes: Persona-Profile-to-Policy Optimization for Role-Playing Agents](http://arxiv.org/abs/2612.34042v1)
  <details><summary>📄 Abstract</summary>
  Role-playing agents simulate specified characters in open-ended dialogue, enabling more immersive and personalized human--AI interaction. To remain faithful as a conversation evolves, they must decide which parts of a character profile matter for each response. However, most existing methods either treat the profile as static conditioning or optimize entire replies with global signals, and thus hardly explicitly learn which profile details matter or how the reply should adequately express them. ...
  </details>

- **2026-12-21** — Justin Hoffman, Xing Fang — [ThreadAtlas: A Provenance-Preserving Knowledge Graph Framework for Retrieval-Augmented Generation](http://arxiv.org/abs/2612.33760v1)
  <details><summary>📄 Abstract</summary>
  Language model constructed knowledge graphs increasingly power retrieval-augmented generation (RAG), yet fact extraction, entity merging, and summarization frequently sever claims from their supporting evidence, obstructing model and human verification. We present ThreadAtlas, a provenance-preserving graph architecture where individual documents retain ownership of their entities, narratives, and verbatim facts, with every quotation programmatically anchored in the source text. Claim-free parent...
  </details>

- **2026-12-20** — Jiajun Jiao — [Blame Laundering: Log Deletion Attacks on Multi-Agent Failure Attribution](http://arxiv.org/abs/2612.32947v1)
  <details><summary>📄 Abstract</summary>
  When a multi-agent collaboration fails, LLM judges audit its execution logs to identify the culprit. The agents provide these logs themselves, so an attacker agent may manipulate the audit. We introduce blame laundering: an attacker agent withholds the log of its fault and transfers the blame to an innocent agent. We test nine judges on 339 injected-fault traces from Who&When Pro and repeat the attack on 117 natural failures from Who&When: (a) On injected faults, withholding only the fault log t...
  </details>

- **2026-12-20** —  SingVL Team, Yichen Bai, Jialun Cai et al. — [SingVL: Strengthening and Unifying Specialist Capabilities in Vision-Language Models](http://arxiv.org/abs/2612.33738v1)
  <details><summary>📄 Abstract</summary>
  General multimodal competence can coexist with weak local perception, temporal reasoning, perturbed-text recognition, and domain-knowledge application. Improving these abilities separately does not ensure that a single model can use them together. We present SingVL, a unified multimodal model that preserves general capabilities while strengthening and integrating specialist abilities in perception, reasoning, and cognition, and supports rule-guided fast-slow cooperative assessment. Its four-stag...
  </details>

- **2026-12-20** — Jordan A. Caraballo-Vega, Mark L. Carroll, Jennifer Sleeman et al. — [Executed Feedback, Verified Fidelity, and Retained Lessons: Evaluating Agentic Translation of GEOS Dynamical-Core Routines from Fortran to JAX with ATOM-Translate](http://arxiv.org/abs/2612.33732v1)
  <details><summary>📄 Abstract</summary>
  Modernizing Earth system model software requires numerical verification, measured performance gains, and reusable knowledge. We present the first part of a multi-part study of ATOM-Translate, a framework in NASA's Agentic Translation and Orchestration of Models (ATOM) project. (1) Across 28 trials on five GEOS FV3 dynamical-core tasks, a single agent using numerical repair matched the specialist team's seven-of-seven acceptance with 9 rather than 32 inference calls, motivating task-dependent sel...
  </details>

- **2026-12-20** — Armelle Reca Remedio, Dmitrii Pantiukhin, Ivan Kuznetsov et al. — [Feather v1.0: A light-weight modular framework for reproducible Earth system model evaluation and traceable AI-assisted interpretation applied to the EERIE ensemble](http://arxiv.org/abs/2612.33615v1)
  <details><summary>📄 Abstract</summary>
  High-resolution Earth system model simulations are growing in volume and complexity. Diagnostic frameworks automate data processing, statistics and visualization, but interpreting the many resulting figures remains largely manual, limiting the evaluation of multi-model, multi-member ensembles. We introduce Feather v1.0, a Python framework that integrates modular diagnostics, ensemble analysis, provenance tracking and AI-assisted interpretation. Its diagnostics cover atmospheric and oceanic mean ...
  </details>

- **2026-12-20** — Ruishan Fang, Xin Ye, Huaisheng Zhu et al. — [From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses](http://arxiv.org/abs/2612.33053v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents increasingly rely on external agent harnesses that manage context, tools, and execution strategies beyond the underlying model. Automated harness evolution offers a practical path toward recursive self-improvement (RSI) for self-evolving agents, continually enhancing agent capabilities without updating model parameters. Although existing approaches leverage execution evidence and structured feedback to iteratively modify agent systems, they typically lack an int...
  </details>

- **2026-12-20** — Yugao Zhu, Zhicheng Guo, Shaobo Wang et al. — [EvoPart: An Open, Lightweight, and Strong Hypergraph Partitioner Evolved with LLM Coder](http://arxiv.org/abs/2612.32951v1)
  <details><summary>📄 Abstract</summary>
  Hypergraph partitioning is a fundamental NP-hard problem in VLSI physical design, scientific computing and, increasingly, LLM infrastructure. Yet the field lacks an open partitioner that is at once lightweight, strong and fast: the most influential tool, hMETIS, is closed-source, and the leading open framework, KaHyPar, spans some 27,000 lines of C++, so recent work typically wraps hMETIS as a black box or replaces a single sub-step of KaHyPar. Coding agents such as AlphaEvolve and its open-sour...
  </details>

- **2026-12-19** — Jiahao Xu, Rui Hu, Zikai Zhang et al. — [LegoMark: Efficient and Traceable Black-Box Watermarks for Federated Fine-Tuning](http://arxiv.org/abs/2612.31984v1)
  <details><summary>📄 Abstract</summary>
  Federated fine-tuning (FFT) enables clients to collaboratively adapt a large language model to downstream tasks without sharing their local data, but clients may redistribute the trained adapters without authorization. Existing traceable black-box watermarks identify the source of a leaked model through its outputs, but injecting and verifying a distinct watermark for every client incurs costs that grow linearly with the client population $n$. We propose \textsc{LegoMark}, a watermarking method ...
  </details>

- **2026-12-19** — Yufan Du, Chengyue Wang, Zifan He et al. — [Composable Performance Modeling for Coupled Program Transformation and Kernel Scheduling on Multi-Engine NPUs](http://arxiv.org/abs/2612.32631v1)
  <details><summary>📄 Abstract</summary>
  Multi-engine NPUs expose explicit DMA, software-managed scratchpad, and tensor, vector, and scalar engines. Scheduling directly controls movement overlap and engine utilization, yet its best choice depends on program transformations-tiling, loop order, hoisting, and mapping-that determine operations, dependencies, and buffer lifetimes. On Trainium 2, legal schedules for one transformation span 3.3x in latency, and transformation rankings change with scheduling policy. Existing search typically s...
  </details>

- **2026-12-19** — Zhaoyang Cao, Chiradeep Nanabala, Chilukuri K. Mohan et al. — [MGFake: A Multi-Generator Corpus of AI-Written Fake News Across Multiple Domains](http://arxiv.org/abs/2612.32198v1)
  <details><summary>📄 Abstract</summary>
  Detectors of AI-generated fake news are usually trained on articles from a single language model, which often admit that the story is invented. We release MGFake (Multi-Generator Fake News Corpus), containing 228,210 news articles and 111,466 paired paraphrases written by twelve large language models (LLMs) from eight developers. All models answer the same prompts, half for fake and half for true news in each of five domains, so differences between their articles reflect the models, not the prom...
  </details>

- **2026-12-19** — Munan Ning, Hao Li, Li Yuan — [Lucky Runs or Real Lessons? Evidence-Gated Memory for Self-Improving Multimodal Agents](http://arxiv.org/abs/2612.32088v1)
  <details><summary>📄 Abstract</summary>
  Self-improving agents usually rely on validation scores to decide which changes to keep. The same agent, however, can score very differently across repeated runs. In three runs of one ReAct agent on the same 100 questions, accuracy spans 7.7 percentage points, which makes it difficult to tell real improvements from favorable random variation. We study how this uncertainty affects learning from experience in multimodal agents. We decompose learning from experience into execution, attribution, sum...
  </details>

- **2026-12-19** — Swapnil Parekh — [WitnessPlay: Autonomous Counterfactual Discovery Outperforms Frontier Judges in Reasoning RLVR](http://arxiv.org/abs/2612.32032v1)
  <details><summary>📄 Abstract</summary>
  Post-training open-weight large language models (LLMs) with Reinforcement Learning with Verifiable Rewards (RLVR) is bottlenecked by static, human-curated training sets that quickly become too easy, waste training rollouts on uninformative prompts, and miss a model's remaining reasoning blind spots. Self-play offers a scalable alternative by generating new verifiable tasks automatically, yet existing diagnosis-guided curricula rely on natural-language LLM judges to explain model mistakes. Across...
  </details>

- **2026-12-18** — Yuxiang Li, Yixin Song, Dazhong Shen et al. — [SPA: A Structured Preference Attribution Framework for LLM-Based Explainable Recommendation](http://arxiv.org/abs/2612.30909v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) provide a promising foundation for jointly performing recommendation and generating personalized explanations. However, fluent explanations do not necessarily reflect the preference evidence most relevant to a specific user--item interaction. Existing methods often aggregate multiple preference cues or select them based primarily on semantic relevance, without explicitly assessing how individual cues support the corresponding recommendation. To address this limitatio...
  </details>

- **2026-12-18** — Haichen Lyu, Tong Li, Bo Liu et al. — [R$^2$-Transfer: Evidence-Grounded Verbal Reflection for Cross-City Few-Shot Forecasting](http://arxiv.org/abs/2612.30525v1)
  <details><summary>📄 Abstract</summary>
  Cross-city few-shot forecasting transfers spatio-temporal knowledge to data-scarce cities, yet adaptation under limited target-city feedback faces attribution ambiguity and uncertain edit applicability. In this paper, we propose R$^2$-Transfer, an evidence-grounded verbal reflection framework that learns reliably from cross-city errors. Specifically, to resolve attribution ambiguity, R$^2$-Transfer retrieves aligned entries from a knowledge base and generates forecasts with explicit reasoning tr...
  </details>

- **2026-12-17** — Arnav Mantro, Leslie Barrett — [Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation](http://arxiv.org/abs/2612.29410v1)
  <details><summary>📄 Abstract</summary>
  Current LLM-based question answering systems provide cited evidence for their claims. However, determining whether each claim within the generated responses is fully supported by its cited evidence is still an ongoing research problem. The task of evaluating attribution quality, or faithfulness to the source text, goes beyond the traditional idea of lexical matching used for relevance in early QA tasks, and the use of lexical models based on semantic distance or word overlap has declined in favo...
  </details>

- **2026-12-17** — Tianyi Yu, Lilin Wang — [Executable contracts and version selection govern capability retention in artificial intelligence agents](http://arxiv.org/abs/2612.29296v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence agents handing over scientific control software across isolated sessions can archive every revision yet still lose verified physical capability. Built atop OmniForge, we formalize TENET, an executable-contract framework that binds each transferable program to a typed six-tuple record, decouples computational identity from qualification authority via orthogonal cryptographic hashes, and enforces deployment selection and rollback gating. Across 1,753 frozen programs and 1,3...
  </details>

- **2026-12-17** — Junjie Chen, Yanbin Hao, Pengyu Liu et al. — [Agentic Behavioral Perception with SubtleLens: Evolving Harnesses for Nonverbal Shifts in Dyadic Interaction](http://arxiv.org/abs/2612.29005v1)
  <details><summary>📄 Abstract</summary>
  In face-to-face conversation, unspoken meaning often surfaces through fleeting nonverbal shifts: brief visual or vocal departures from personal baselines in dyadic context. Prior paradigms treat behavior as fixed-label clip classification or generic video QA, missing dyadic interaction. We introduce Agentic Behavioral Perception, framing behavioral observation as active, context-grounded investigation over full dyadic streams. We build DyadKit, a multimodal extraction and query engine for dyadic...
  </details>

- **2026-12-17** — Yuezhe Yang, Xingbo Dong, Hao Wang et al. — [$M^3$-DETECT: Black-Box Auditing of Benchmark Contamination in Medical Multimodal Large Language Models](http://arxiv.org/abs/2612.28670v1)
  <details><summary>📄 Abstract</summary>
  Benchmark contamination can overstate the performance of medical multimodal large language models (MLLMs), yet independent evaluators rarely have access to model internals or training corpora. Generated reports alone are difficult to interpret because radiology templates, prompt sensitivity, and language familiarity can all resemble training-data reuse. We present $M^3$-DETECT, a black-box audit that uses only generated responses and organizes the analysis into three layers. Layer 1 measures rec...
  </details>

- **2026-12-17** — Heinrich von Helmolt — [Substrate Before Synthesis: Facts, Abstractions, Perspectives, and Goals as a Provenance-Typed Memory for Agent Continuity](http://arxiv.org/abs/2612.28614v1)
  <details><summary>📄 Abstract</summary>
  What should an agent keep when its context resets? We propose substrate before synthesis, a design principle that preserves observations verbatim and links each conclusion to its evidence. Proxiima implements this principle in a typed memory model (FAP+G) that distinguishes recorded Facts, derived Abstractions, attributed Perspectives, and Goals. We test how well agents retrieve Facts, whether Abstractions help locate them, and what agents still disclose after related records are removed.   Acro...
  </details>

- **2026-12-17** — Zhiqiang Yuan, Jinzhe Liu, Liwei Yang et al. — [WeLA: Everything as Evidence for Local Personal Agents](http://arxiv.org/abs/2612.28175v1)
  <details><summary>📄 Abstract</summary>
  Long-term personal data offers rich opportunities for personalized assistance, yet trustworthy local analysis remains difficult: relevant evidence is scattered across heterogeneous sources and timelines, while on-device agents operate with bounded context and memory. Existing retrieval, memory, and context-management methods offer complementary mechanisms, yet jointly supporting record-level provenance, prior-evidence recovery, and cross-source coverage under on-device constraints remains undere...
  </details>


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 1 papers

- **2026-12-18** — Seonhye Park, Junehyung Kim, Sanghak Oh et al. — [Unlearning Mimicry Attack: On the Limits of Black-Box Unlearning Verification](http://arxiv.org/abs/2612.30059v1)
  <details><summary>📄 Abstract</summary>
  Machine unlearning promises to make a deployed model forget a user's records, but the procedure runs inside the provider's infrastructure, so the party requesting deletion can check only what the prediction API returns. The auditing methods proposed for unlearning read that behavior on the assumption that the provider ran the procedure it claims to have run, and we show what an audit is left with when it does not. We introduce the Unlearning Mimicry Attack (UMA), which lets a dishonest provider ...
  </details>


### 📂 benchmark
*安全评测与基准 / Safety Benchmarks & Evaluation* — 2 papers

- **2026-12-20** — Yucheng Du, Yi Nian, Mingyang Wu et al. — [Beyond Safety Scores: Safety Gains Can Hide Language and Validity Losses](http://arxiv.org/abs/2612.32717v1)
  <details><summary>📄 Abstract</summary>
  LLM safety research has largely focused on English, even though these models are used across languages. Beyond English, however, safety interventions can raise safety scores while producing invalid responses, such as answering in the wrong language or generating unusable content. Evaluating safety and response validity separately hides whether a single response satisfies both. We introduce an executable evaluation protocol that compares paired responses with and without an intervention, evaluati...
  </details>

- **2026-12-17** — Shuhong Zheng, Sushant Veer, Thomas Tian et al. — [DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies](http://arxiv.org/abs/2612.29367v1)
  <details><summary>📄 Abstract</summary>
  World models offer a scalable way to generate autonomous driving scenarios for policy training and evaluation. However, current world models are predominantly trained on safe driving clips and are therefore biased towards generating nominally safe future rollouts, even when the observed driving history indicates unsafe behavior in safety-critical scenarios. To address this, we present DangerWorld, a controllable safety-critical world model that can generate safe and unsafe driving futures condit...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 8 papers

- **2026-12-21** — Jaehyeong Jeon, Seunghyun Lee — [Improving LLM-Based Hierarchical Text Classification via Class Profiling and Disambiguation](http://arxiv.org/abs/2612.34195v1)
  <details><summary>📄 Abstract</summary>
  Hierarchical Text Classification (HTC) provides an interpretable, human-aligned framework for organizing large-scale data into structured taxonomies. While recent LLM-based zero-shot approaches offer flexibility, relying solely on taxonomy semantics fails to capture the nuanced criteria that distinguish fine-grained classes. In this work, we propose Hierarchical Text Classification via Class Profiling and Disambiguation (HCPD), a framework that grounds LLM inference in class knowledge extracted ...
  </details>

- **2026-12-20** — Giyoon Jang, Seonghyeon Cho, Doyun Kim et al. — [BenchPress: Evaluation Planning with Cognitive-Ability Tags Aligned to LLM Benchmark Score Patterns](http://arxiv.org/abs/2612.33010v1)
  <details><summary>📄 Abstract</summary>
  As the ecosystem for evaluating Large Language Models (LLMs) expands, selecting the right benchmarks has become a decision-making bottleneck. While existing leaderboards and frameworks partially alleviate this, they do not directly support constructing evaluation sets tailored to specific user objectives or interpreting the subsequent results. This leaves model evaluation reliant on post-hoc, benchmark-centric choices, significantly increasing the burden of evaluation design. In this paper, we p...
  </details>

- **2026-12-18** — Tobias Rohrbach, Yulia Kukles, Victoria Vziatysheva et al. — [Designing Digital Journalistic Agents: A Three-Country Experiment on Audience Preferences for AI Interlocutors in the News](http://arxiv.org/abs/2612.31028v1)
  <details><summary>📄 Abstract</summary>
  Newsrooms are experimenting with audience-facing artificial intelligence (AI), yet little is known about how such applications, for instance, digital journalistic agents, should be designed. We contrast two alternative logics of expectation transfer: interaction transfer, which carries general principles of human-technology interaction, such as humanlike cues raising social presence, over to journalism, and normative transfer, which applies to AI interlocutors the norms audiences hold toward jou...
  </details>

- **2026-12-18** — Apurba Bose, Sandip Nandi, Aishwarya Bose et al. — [Who Holds the Wallet? A Multivocal Review of Authorization and Recovery Disclosures in Transactional AI Agents](http://arxiv.org/abs/2612.30153v1)
  <details><summary>📄 Abstract</summary>
  Context: AI agents now prepare purchases, initiate payments, issue refunds and change travel bookings. Because they hold delegated financial authority, how their actions are authorized and how failures are handled are central software-engineering questions. Objective: To identify what public sources disclose about the authorization boundaries, preventive checks and failure responses of deployed transactional agents in payments, commerce and travel, and how strong that evidence is. Method: A mult...
  </details>

- **2026-12-17** — Zhiwen You, Austin C. Rezigh, Zihui Yun et al. — [ClinTRACE: Benchmarking Clinical Reasoning as Evidence Accumulates](http://arxiv.org/abs/2612.29148v1)
  <details><summary>📄 Abstract</summary>
  AI-assisted clinical decision support requires large language models (LLMs) to reason and make decisions as evidence accumulates, rather than merely predict final diagnoses. However, existing benchmarks rarely provide expert reasoning traces aligned with the evidence available at each stage, making it difficult to assess how models reason and adapt to new information. To address this gap, we introduce ClinTRACE, a longitudinal clinical reasoning benchmark built from live, multi-expert discussion...
  </details>

- **2026-12-17** — Saleh Sadeghi Gougheri, Wei Sun — [The Evolution of Foundation Models for Power Systems: From Cross-Domain Foundation Models to Grid-Native Intelligence](http://arxiv.org/abs/2612.28845v1)
  <details><summary>📄 Abstract</summary>
  Foundation models (FMs) introduce a paradigm shift from task-specific learning toward reusable representations that can be adapted across tasks, domains, and operating conditions. This survey provides a comprehensive review of the evolution of FMs from cross-domain learning to grid-native intelligence. The first part establishes the technical foundations of modern FMs, covering input representations, embeddings, backbone architectures, pretraining, fine-tuning, and inference-time adaptation. The...
  </details>

- **2026-12-17** — Xavier A Velez, Audrey Weigle, Qichen Li et al. — [Comparing approaches to screening for cognitive impairment during sleep studies in the George B. Moody PhysioNet Challenge 2026](http://arxiv.org/abs/2612.29308v1)
  <details><summary>📄 Abstract</summary>
  Sleep disturbances are associated with early neurodegeneration, and polysomnography (PSG) captures electrocortical, motor, autonomic, and respiratory physiology that may contain biomarkers of cognitive decline. The George B. Moody PhysioNet Challenge 2026 asked teams to predict mild cognitive impairment, Alzheimer's disease, or dementia one to six years after a clinical PSG. Submissions were evaluated using age-conditioned AUROC (AC-AUROC) on data from a held-out institution. Identical data and ...
  </details>

- **2026-12-17** — Victor Chernozhukov, Chengchun Shi — [Deep Debiased Machine Learning: Practical Guide and Empirical Applications](http://arxiv.org/abs/2612.28545v1)
  <details><summary>📄 Abstract</summary>
  Smooth nonlinear functionals of conditional expectations arise throughout empirical economics, including treatment-effect dispersion, proxy-means poverty targeting, consumer welfare, and equilibrium markups. First-order debiased machine learning (see, e.g., Chernozhukov et al., 2018, and prior references discussed therein) removes linear regularization bias but leaves quadratic and higher-order curvature bias unaddressed when first-stage regressions converge slowly. This companion guide translat...
  </details>


### 📂 other
*其他安全相关 / Other Security-Related* — 194 papers

- **2026-12-21** — Zhiguo Zhao — [Stable but Wrong: Revisiting Flow Matching Uncertainty in Autonomous Driving](http://arxiv.org/abs/2612.34088v1)
  <details><summary>📄 Abstract</summary>
  A generative driving planner can repeatedly propose the same unsafe maneuver. What can a single generation trace tell us about this risk? We show that equivalent representations can reverse the correlation between velocity variation and predictive dispersion. Even a complete trace incurs a minimax error of 29.29% for rank identification in a Gaussian family, where one directional derivative resolves the ambiguity. We recover representation-invariant prediction revisions and differentiate a physi...
  </details>

- **2026-12-21** — Heqing Yang, Yang Yi, Zitong Bai et al. — [EmbodiGrade: Benchmarking Embodied Generalization from Lab Skills to Real-World Works](http://arxiv.org/abs/2612.34004v1)
  <details><summary>📄 Abstract</summary>
  Scalable pretraining and self-improvement of foundation models are promising approaches to embodied generalization, but current benchmarks rely on abundant task-specific fine-tuning that may mask or even harm generalization. In this work, we decompose embodied generalization into 10 controlled dimensions and introduce EmbodiGrade with three evaluation tracks for few-shot, zero-shot, and in-context learning (ICL). EmbodiGrade includes 568 laboratory tasks (EmbodiGrade-Lab) and 50 real-world work ...
  </details>

- **2026-12-21** — Xiaowen Qiu, Qinhong Zhou, Diyi Hu et al. — [Scaling Robotic Problem Solving Agents through RL in Programmable Physical Worlds](http://arxiv.org/abs/2612.33800v1)
  <details><summary>📄 Abstract</summary>
  In the digital world, general-purpose coding agents devise, execute, and refine their own solutions over multiple turns. To bring that same flexibility to robot control, we introduce PRIME, a framework for multi-turn reinforcement learning (RL) in programmable physical worlds where both tasks and actions are programs. At each turn, the agent writes and executes Python to decide what to measure from raw RGB-D observations, how to compute a trajectory, and when to act. A separate coding agent buil...
  </details>

- **2026-12-21** — Zhengtao Yao, Qishi Zhan, Liang He et al. — [TRIPWIRE: Risk-Calibrated Commitment for Tool-Using Agents](http://arxiv.org/abs/2612.33776v1)
  <details><summary>📄 Abstract</summary>
  Tool-using agents do more than make predictions: their actions modify external state, so errors with similar likelihood can have sharply different consequences. Existing selective-execution strategies largely rely on model uncertainty or coarse action categories, yet uncertainty reflects predictive difficulty rather than the consequence of allowing an action to take effect. We introduce TRIPWIRE, a framework for risk-calibrated commitment in tool-using agents. TRIPWIRE estimates the commitment r...
  </details>

- **2026-12-21** — Zi-Ao Ma, Liyan Liu, Zhijing Wu et al. — [More Evidence to Build Than to Answer: The Sufficiency-Necessity Gap in Task Synthesis for Multimodal Search Agent Post-Training](http://arxiv.org/abs/2612.34262v1)
  <details><summary>📄 Abstract</summary>
  Multimodal deep search agents are increasingly post-trained on complex synthetic tasks designed to demand iterative retrieval and multi-step reasoning across visual and textual web evidence. Existing synthesis methods typically organize interconnected evidence into multi-step solution structures, deriving questions via structural constraints and solver-based filtering to promote task difficulty. However, evidence sufficient to construct an answerable query is not necessarily required to solve it...
  </details>

- **2026-12-21** — Yiming Wu, Zheng Chen, Ziwei Yang et al. — [Agentic Virtual Cells for Genome-Scale Metabolic Simulation](http://arxiv.org/abs/2612.34245v1)
  <details><summary>📄 Abstract</summary>
  While virtual cells have advanced prediction of responses, biological experimentation requires specification of experimental conditions and mechanistic simulation. Genome-scale metabolic models (GEMs) provide a basis for such experiments, but mathematically feasible simulations can yield biologically misleading results.   In this work, we introduce VIMA, an agentic virtual cell that integrates AI with GEMs to translate questions into inspectable experiments. VIMA interprets intent, selects model...
  </details>

- **2026-12-21** — Da-Yi Wu, Xuyang Wu — [Where Does Capability Go? Decomposing the Cost of Compressing LLMs into Recurrent-Depth Students](http://arxiv.org/abs/2612.34239v1)
  <details><summary>📄 Abstract</summary>
  Compressing a large language model into a smaller student trades away capability, but it is rarely clear which capability is lost or why. We study this with Progressive Fold Compression~(\pfc): we distill Qwen3-4B into recurrent-depth students that share and iterate a block of middle layers, storing 22.6\% fewer parameters. A controlled ladder of four models trained under one recipe attributes the MMLU gap, step by step, to the distillation recipe ($-25.0$pp), capacity compression from folding (...
  </details>

- **2026-12-21** — Jiahui Niu, Xin Ma, Lizhou Fan — [A Complexity-Aware and Multidimensional Benchmark for Evaluating Large Language Models in Clinical Decision-Making and Hospital Operations](http://arxiv.org/abs/2612.34210v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly explored for clinical decision support and hospital operations, but their ability to solve medical problems with distinct computational structures remains unclear. We developed a complexity-aware benchmark encoding decision tasks through entities, attributes, rules, constraints, and outputs. It covers nine task families spanning polynomial-time (P), NP-complete feasibility, and NP-hard optimization, with 100 paired medical and symbolic instances per ...
  </details>

- **2026-12-21** — Fucheng Niu, Songtao Jiang, Qinxin Wu et al. — [When Specifications Are Only Partially Formalized: Towards Reliable Clinical Reasoning](http://arxiv.org/abs/2612.34198v1)
  <details><summary>📄 Abstract</summary>
  Modern coding agents succeed when their environments provide reliable, machine-checkable feedback that can constrain model behavior. Software development exemplifies this regime: executable artifacts, compilation, testing, and execution create dense feedback signals that make actions verifiable and correctable. Clinical reasoning presents a different challenge. Clinical guidelines provide rich specifications, but only part of their content can be converted into machine-checkable structure, while...
  </details>

- **2026-12-21** — Tinghan Xu, Feng Liang, Naifu Jiang et al. — [From Evidence Conflict to Self-Correction in Multimodal Diagnostic Agents](http://arxiv.org/abs/2612.34191v1)
  <details><summary>📄 Abstract</summary>
  Repeated readings of the same medical image or measurement can favor different diagnoses. Averaging the readings yields a single score but obscures which interpretation could change the decision. We introduce Dual-Stage Expert Review (DSER) for multimodal diagnostic agents. BASE fuses image readings, structured measurements, and specialist predictions while retaining each interpretation. The InHoC expert checks conflicting readings against their source before fusion. After fusion, the PostHoC ex...
  </details>

- **2026-12-21** — Sukriti Manna, Shola Folarin, Sraddha Agrawal et al. — [Machine-Learned Polymorph Energetics and Phase Selection in Hafnia](http://arxiv.org/abs/2612.34090v1)
  <details><summary>📄 Abstract</summary>
  Hafnium oxide (HfO2) is a leading silicon-compatible ferroelectric, but which polymorph forms in a device depends on energy differences of a few meV per atom that shift with strain, field, and temperature. Machine-learned interatomic potentials promise to resolve this competition at density-functional accuracy, yet whether that accuracy yields correct phase prediction has rarely been tested. We test it with an equivariant message-passing potential (MACE) trained on density-functional theory (DFT...
  </details>

- **2026-12-21** — Caleb DeLeeuw, Taggart Tufte, Hong Kiat Tan et al. — [Locks Leave Footprints: Learning Where and How to Open Simple Password-Locked Sandbagging Models Without the Password or Labels](http://arxiv.org/abs/2612.33995v1)
  <details><summary>📄 Abstract</summary>
  Password-locked model organisms are the canonical way to experiment with sandbagging LLMs, which underperform relative to their true capabilities. Being able to reliably unlock and recover true sandbagged capabilities is very important when those capabilities might be hidden dangerous behaviors. In this paper, we present a method for understanding and remediating password-locked sandbagging behavior using white-box interpretability. Our approach is to take the locked model's average activations ...
  </details>

- **2026-12-21** — Charles Xiao — [Rollout Reuse and Allocation in Two-Stage LLM Agent Evaluation](http://arxiv.org/abs/2612.33988v1)
  <details><summary>📄 Abstract</summary>
  Evaluating an LLM agent on a fixed budget means choosing between reaching a new checkpoint (a saved agent state) and sampling more rollouts from one already reached. Evaluators often decide after a short first stage. We ask two questions about that stage: should its rollouts count toward the estimated failure rate, and should a disagreement (a success and a failure at one checkpoint) trigger wider sampling? Discarding the first stage wastes budget, since even a stage with no failures carries inf...
  </details>

- **2026-12-21** — Miao Jin, Xin Zhou, Zhaoyang Shi et al. — [Boosting Compositional Generalization in VLAs with World Understanding from JEPA](http://arxiv.org/abs/2612.33834v1)
  <details><summary>📄 Abstract</summary>
  Vision--language--action (VLA) models often rely on the current observation to generate actions. Yet generalizing learned skills to new compositions depends on what that observation alone may not reveal: how earlier actions have changed the task state and the condition of the next interaction. What can supply this missing information, and how should a policy use it? In this paper, we study this question with the Joint Embedding Predictive Architecture (JEPA), which brings world knowledge from vi...
  </details>

- **2026-12-21** — Mir Tafseer Nayeem, Davood Rafiei — [Back to the Roots? Rethinking Multilingual LLMs through Foundational Learner Vocabulary](http://arxiv.org/abs/2612.33806v1)
  <details><summary>📄 Abstract</summary>
  Multilingual large language models increasingly serve users across languages, yet their tokenizers fragment the lexical core: the words learners encounter first and rely on most. We introduce a human-centered and pedagogically grounded perspective connecting LLM vocabulary to language learner vocabulary through LexCore, a 105-language foundational learner-vocabulary lexicon covering approximately 86.2% of the world's non-English-speaking population. Using LexCore, we study multilingual LLMs from...
  </details>

- **2026-12-21** — Georgios Amanatidis, Anna Korfiati, Christodoulos Santorinaios — [Two Birds with One Market: Improved Approximations of Groupwise and Pairwise Maximin Shares](http://arxiv.org/abs/2612.33791v1)
  <details><summary>📄 Abstract</summary>
  We study the fair allocation of indivisible goods to agents with additive valuation functions, focusing on two notions based on maximin shares: groupwise maximin share fairness (GMMS) and pairwise maximin share fairness (PMMS). We show that a complete allocation that is both $2/3$-GMMS and envy-free up to one good (EF1) always exists and can be computed in polynomial time, improving on the best previously known guarantee of $\varphi-1\approx0.618$ for GMMS, due to Amanatidis, Korfiati, Markakis ...
  </details>

- **2026-12-21** — Ana-Marija Nedić, Jiadong Zang — [Nonlinear optical signatures of topology in two-band Hopf insulators](http://arxiv.org/abs/2612.33773v1)
  <details><summary>📄 Abstract</summary>
  Since both optical response tensors and certain topological invariants, such as the Chern number, are expressed as Brillouin-zone integrals of the same quantum-geometric quantities, the quantization of these invariants can leave characteristic fingerprints in bulk optical responses. The connection is less direct for topological invariants, such as the Hopf invariant, which are gauge invariant but are expressed as Brillouin-zone integrals of gauge-dependent local densities. Here, we systematicall...
  </details>

- **2026-12-21** — Chengyuan Yao, Weixuan Xiao, Renzhe Yu — [HOP-CAT: Higher-Order Profile-Constrained Adaptive Testing for Efficient Multidomain LLM Evaluation](http://arxiv.org/abs/2612.33769v1)
  <details><summary>📄 Abstract</summary>
  Evaluating large language models (LLMs) on modern benchmarks often requires answering a large number of questions (items), making evaluation costly. Existing efficient evaluation methods typically reduce this burden by selecting small subsets of items to estimate overall benchmark scores or preserve model rankings. However, multidomain benchmarks are also used to assess performance in individual domains. Accurate overall score estimates can coexist with large domain-level errors, and some domain...
  </details>

- **2026-12-20** — Rushil Thareja, Yulian Wu, Praneeth Vepakomma et al. — [DP-Diffuse: Differentially Private Inference for Masked Diffusion Language Models](http://arxiv.org/abs/2612.33609v1)
  <details><summary>📄 Abstract</summary>
  Sensitive text is increasingly processed by external models and services. The common safeguard, removing Personally Identifiable Information (PII), leaves surrounding tokens that can still reveal what was removed, and removing more of them destroys utility. Paraphrasing with a local language model preserves utility but gives no control over how much private information reaches the output. Differentially private inference (DPI) provides this control: the sensitivity of the paraphrase to the priva...
  </details>

- **2026-12-20** — Chi-Jen Wu, Yun-Chien Lin, Ying-Hsin Lu et al. — [A Graded Delegation Architecture for Agentic Commerce](http://arxiv.org/abs/2612.31368v1)
  <details><summary>📄 Abstract</summary>
  Consumer agentic commerce places an autonomous agent between a person and an irreversible payment. Deployments that differ widely in financial exposure are described with one word, although the difference that matters lies in what the surrounding system will let the model commit. We derive an architecture for graded delegation. A deployment is located by three observable axes: decision authority, execution autonomy, and exception authority. The axes order deployments only partially, so two confi...
  </details>

- **2026-12-20** — Ali Al-Lawati, Md Toufikuzzaman, Minhua Lin et al. — [Stale Cache Weakens Live Safety Interventions](http://arxiv.org/abs/2612.32842v1)
  <details><summary>📄 Abstract</summary>
  When the backbone of LLM agents is updated, the existing cache becomes $\textit{stale}$, i.e. was computed by a model version with older weights. To recompute the cache from history with the new weights can be costly, especially in large multi-agent systems. Yet reusing existing cache may have implications on safety, which to our knowledge has not been systematically investigated. This work considers two potential safety risks: (R1) whether stale cache introduces emergent safety vulnerabilities,...
  </details>

- **2026-12-20** — Yiming Xiang, Wanning He, Mehbubul Hasan Al-Quvi et al. — [ePass: Verifier-Cooperative Rewriting and Runtime Enforcement for eBPF Programs](http://arxiv.org/abs/2612.33756v1)
  <details><summary>📄 Abstract</summary>
  eBPF has emerged as the de facto solution for kernel extensibility by combining dynamically loaded programs with a static verifier that proves each program safe before it runs. Yet the verifier's analysis is imprecise, and it rejects many valid programs. Its decision also depends on the compiler and the kernel version, so a working program can fail to load after a benign change to either. Static verification also leaves safety gaps: some properties are inherently dynamic, and a verifier bug lets...
  </details>

- **2026-12-20** — Melissa Wessel, Sebastian Hönig — [How Language Models Combine Multiple Binding Mechanisms](http://arxiv.org/abs/2612.33725v1)
  <details><summary>📄 Abstract</summary>
  Language models must bind entities together in context to later retrieve relevant information, for example when remembering which city a person lives in. Prior work has established three mechanisms (positional, lexical, and reflexive) that models use for this retrieval, but left open where the underlying binding signals are stored and how they are combined into an answer. In this work, we isolate the low-rank subspaces of the final token residual stream used by each mechanism and show that they ...
  </details>

- **2026-12-20** — Shuai Yang, Tianyu Wang, Jiuxiang Gu et al. — [Embodied Studio: Benchmarking Robot-Use Agents with Agent-Driven Task Generation](http://arxiv.org/abs/2612.33569v1)
  <details><summary>📄 Abstract</summary>
  Frontier multimodal large language models (MLLMs) are increasingly used as robot-use agents (RUAs), and their rapid progress quickly saturates fixed evaluation suites. Keeping evaluation ahead of these policies requires a steady supply of new tasks, but existing simulation benchmarks are confined to what their asset and component libraries support. We present Embodied Studio, an agent-driven platform that turns task descriptions, written as text, images, and scoring rules, into executable simula...
  </details>

- **2026-12-20** — Tengyue Wang, Hongji Li, Tingxu Han et al. — [Towards Bounded Continuous Concept Erasure in Text-to-Image Diffusion Models](http://arxiv.org/abs/2612.33333v1)
  <details><summary>📄 Abstract</summary>
  Text-to-image (T2I) diffusion models excel at generating high-fidelity images, yet they raise significant concerns regarding copyright infringement and unsafe content. Concept erasure mitigates these risks by removing specific semantics from a pretrained model. In real-world deployments, however, erasure requests often arrive sequentially instead of being known in advance. This continuous concept erasure setting requires a model to suppress each new target, retain all previous erasures, and pres...
  </details>

- **2026-12-20** — Zhiying Du, Junke Wang, Yaobo Liang et al. — [TARGET-VLA: Mask-Guided Visual Retrieval for Robotic Manipulation](http://arxiv.org/abs/2612.32937v1)
  <details><summary>📄 Abstract</summary>
  Vision--language--action (VLA) policies can benefit from the fine-grained object-level and geometric information encoded by pretrained vision models. A key challenge is to retrieve information relevant to the current task and interaction from their dense, scene-wide representations. To address this challenge, we introduce \textbf{TARGET-VLA}, a vision--language--action (VLA) framework that integrates dense visual features into action prediction through task-guided retrieval. It adopts SAM3 to ge...
  </details>

- **2026-12-20** — Yu Chan, Shao-Xiang Yuan, Wen-Ai Ho et al. — [Think Slow, Act Fast: Distilling Slow Frontier Agents for Dynamic Manipulation](http://arxiv.org/abs/2612.32909v1)
  <details><summary>📄 Abstract</summary>
  Frontier agents can solve manipulation tasks without task-specific training, but their inference latency prevents them from handling moving objects. We introduce \ours{} (TSAF): a real-to-sim-to-real framework that distills frontier agents into real-time visuomotor policies for dynamic manipulation. Our key insight is that pausing the simulation while the agent reasons lets it demonstrate dynamic tasks regardless of its latency. From a short real-world recording without expert demonstrations, TS...
  </details>

- **2026-12-20** — Feifan Liu, Yongyan Wen, Peng Liu et al. — [Density-Aware Policy Adaptation for Reference-Guided Whole-Body Loco-Manipulation](http://arxiv.org/abs/2612.32859v1)
  <details><summary>📄 Abstract</summary>
  Whole-body loco-manipulation represents a core capability of embodied agents, particularly for humanoid robots across diverse real-world applications. Existing approaches that leverage human-object interaction (HOI) data as motion priors or references primarily rely on observed human and object motions, while physical object properties that are critical to manipulation, such as density, are typically not directly observable from the data. When object density varies, the control policy must adapt...
  </details>

- **2026-12-20** — Siheng Zhao, Toan Nguyen, Ting-Hsuan Chen et al. — [WBC-Agent: Scaling Self-Improving Agents for Humanoid Whole-Body Control](http://arxiv.org/abs/2612.32725v1)
  <details><summary>📄 Abstract</summary>
  Scaling autonomous self-improvement offers a path toward general-purpose humanoids whose capabilities continually expand through experience. Existing agentic frameworks developed primarily for robotic manipulation struggle to bridge the gap between agent reasoning and the real-time, high-dimensional demands of whole-body control. We introduce WBC-Agent, a framework for scaling humanoid self-improvement through open-ended exploration. A Skill Development Agent uses simulation feedback to develop ...
  </details>

- **2026-12-20** — Haoze Guo, Haotian Li, Chengran Xu et al. — [Parallax: Addressing Grounding Asymmetry in Human-Agent Collaboration Across Conversation and Applications](http://arxiv.org/abs/2612.33706v1)
  <details><summary>📄 Abstract</summary>
  Humans increasingly collaborate with LLM-based agents through conversational interfaces, yet complex work also unfolds in existing specialized applications where task state, artifacts, and human judgments evolve outside the conversation. This creates grounding asymmetry: the human's understanding advances through situated work while the agent remains grounded in a lagging conversational record. Using scientific discovery as an illustrative domain, we investigate this problem through a formative ...
  </details>

- **2026-12-20** — Nathan Hagel, Bowen Jiang, Johannes Mäkelburg et al. — [ConCón -- Concolic Consistency Analysis under Uncertainty](http://arxiv.org/abs/2612.33683v1)
  <details><summary>📄 Abstract</summary>
  Engineers of cyber-physical systems describe one system with models of several disciplines and design it in the presence of uncertainty, such as a manufacturing tolerance or an open design decision. They need to know for which assignments of values to the uncertain attributes (i.e., realizations) each consistency constraint between the models holds. Existing approaches enumerate or sample the realizations or require engineers to restate the relations between the models in an analyzable form. In ...
  </details>

- **2026-12-20** — Jiangen He, Benjamin D. Horne — [Source Presentation Effects in AI-Assisted Fact-Checking of Political News: Impacts on Transparency, Fairness, and Effectiveness](http://arxiv.org/abs/2612.33661v1)
  <details><summary>📄 Abstract</summary>
  Across two between-subjects studies (n=727), we examine how citations and their political congruence with users influence perceptions of LLM chatbots and the effectiveness of LLM-generated fact-checking information. We find that the presence of citations improves participants perceptions of the chatbot's transparency and fairness. However, the mere presence of citations does not improve the effectiveness of fact-checking information. That is, participants' trust in true headlines and distrust in...
  </details>

- **2026-12-20** — Luqing Wang, Xinyue Xu, Lijie Hu — [Affine Concept Fields: A Unified Framework for Activation Steering](http://arxiv.org/abs/2612.33654v1)
  <details><summary>📄 Abstract</summary>
  Activation steering has been considered a promising way to control language models at inference time, typically by adding a constant vector. However, constant translation can even have the opposite effect, pushing activations away from the target. Representation studies offer one explanation, showing that many concepts lie on nonlinear manifolds such as circles, helices, and cones. This spurs nonlinear steering methods, yet they typically assume a specific geometry or fit local curves, and lack ...
  </details>

- **2026-12-20** — Ruiqi Yang, Qinhong Zhou, Fnu Mayank et al. — [Hearing the Crowd Before It Speaks: Open-Ended Social Response Generation from Videos](http://arxiv.org/abs/2612.33521v1)
  <details><summary>📄 Abstract</summary>
  We study open-ended social response generation: given an unpublished video, synthesizing a comment section that reflects its audience's reactions. The central challenge is perspective discovery. Viewers do not merely take different stances on a shared question, but often interpret the same video as different questions. Depending on which details they attend to, how they appraise underlying intentions, and which evaluative principles they invoke, viewers form distinct social interpretations befor...
  </details>

- **2026-12-20** — Maximilian Kalcher — [Vision at the Edge of Compression](http://arxiv.org/abs/2612.33490v1)
  <details><summary>📄 Abstract</summary>
  We show that a compact 2- to 16-byte code per image, obtained from a frozen image embedding via residual k-means, is enough both to search large image collections and to serve as the sole visual input to a vision-language model (VLM). Rather than storing a 1.5 KB embedding or re-running a vision encoder on the raw image for every query, each image is encoded once into a code up to 768x smaller; after that, the language model answers questions directly from those bytes without ever seeing the pix...
  </details>

- **2026-12-20** — Joan C. Timoneda — [Should We Let the LLM Decide? Diagnosing How Model Priors Bias Annotations and Downstream Estimates](http://arxiv.org/abs/2612.33457v1)
  <details><summary>📄 Abstract</summary>
  Social scientists are converging on decoder-only LLM methods for text classification through prompting or QLoRA fine-tuning. Yet encoders still outperform decoders on many tasks, and recent work shows that errors across model families are structurally different, affecting both measurement and downstream bias. To explore these error structures, I introduce an encoder-decoder bridge that connects a frozen bidirectional encoder to a frozen decoder via a small trained projection. While the bridge pe...
  </details>

- **2026-12-20** — Tan Shu, Yuanxin Ye, Yao Zheng — [Eliciting Visual Reasoning in Vision-Language Agents for Building Damage Assessment](http://arxiv.org/abs/2612.33401v1)
  <details><summary>📄 Abstract</summary>
  Building damage assessment is critical to disaster response. Agents driven by vision-language models (VLMs) can autonomously orchestrate perception, reasoning, and tool use, offering greater flexibility than single-purpose algorithms. However, general-purpose visual agents and remote-sensing agents still suffer from generalization bottlenecks when applied to high-resolution disaster imagery: they often lack damage-specific knowledge and struggle to distinguish genuine damage from spurious change...
  </details>

- **2026-12-20** — Borjan Sazdov, Stefan Krsteski — [W3B: Recreating Legacy Enterprise Software to Benchmark Web Agents](http://arxiv.org/abs/2612.33378v1)
  <details><summary>📄 Abstract</summary>
  Many organizations continue to rely on legacy enterprise software, and it is unclear how well current web agents can navigate these systems. Their limited availability in public data is a major complication. While it is possible to recreate legacy applications using human experts, this approach is costly and difficult to scale. We introduce the World Wide Web Benchmark (W3B) to study AI performance in legacy software. It consists of 165 programmatically verifiable tasks across six synthetic envi...
  </details>

- **2026-12-20** — Ye Wei, Chengcheng Wang — [When Does Opponent Inference Hurt? Topology-Dependent Centroid Bias in Competing Diffusion Networks](http://arxiv.org/abs/2612.33366v1)
  <details><summary>📄 Abstract</summary>
  Diffusion strategies for two-team competing networks may add an inference step, scaled by $κ$, that predicts the opponent's update. A recent analysis concluded that this step accelerates convergence but can degrade steady-state accuracy through persistent gradient noise. For quadratic zero-sum games, we show the degradation is a deterministic centroid bias caused by heterogeneous objectives: on the published benchmark, standard inference raises the centroid mean-square error 15.3-fold while its ...
  </details>

- **2026-12-20** — Yaxin Zhao, Dianye Huang, Chenwei Wang et al. — [NoteVLA: Vision Language Models That Take Notes for Non-Markovian Manipulation Tasks](http://arxiv.org/abs/2612.33253v1)
  <details><summary>📄 Abstract</summary>
  Most vision-language-action (VLA) models rely solely on the current observation, failing to capture the non-Markovian nature of long-horizon tasks where identical instructions and current observations demand different actions. Existing representations struggle to unify fidelity, efficiency, and interpretability, because semantic abstractions discard granular recent dynamics, full histories incur prohibitive overhead, and continuous latents remain opaque. In this work, we introduce \method, a fra...
  </details>

- **2026-12-20** — Deepank Kumar Singh, Anurag Nihal, Vedhus Hoskere — [AwSAM: One-Shot Vocabulary-Free Segmentation of Anything with SAM-3](http://arxiv.org/abs/2612.33114v1)
  <details><summary>📄 Abstract</summary>
  Promptable vision foundation models (VFMs) such as SAM-3 can segment targets from text or geometric prompts, but each input creates distinct limitations for domain-specific applications. Text prompts fail for concepts outside the model's learned semantic space, while geometric prompts incorporating points and boxes require specifying the target in every query image. Few-shot semantic segmentation (FSS) addresses this challenge by specifying a novel category at inference from a small set of annot...
  </details>

- **2026-12-20** — Marwan Sayed, Sohaila Eltanbouly, Tamer Elsayed — [GenEAES: A Framework for Generative Explainable Essay Scoring using Reinforcement Learning](http://arxiv.org/abs/2612.33064v1)
  <details><summary>📄 Abstract</summary>
  Automated Essay Scoring (AES) systems typically provide numerical scores without explaining the score or how a student can improve. Although LLMs can generate feedback, prompting large models is costly, while supervised distillation mainly teaches smaller models to imitate fixed demonstrations. We propose GenEAES, a reinforcement learning framework for cross-prompt trait scoring that trains a small LLM to jointly generate feedback and predict a trait score. The model is warm-started through supe...
  </details>

- **2026-12-20** — Siddhartha Datta, Ashton Anderson, Richard Zemel — [Expanding Language Models: An Alternative Path for Test-Time Scaling](http://arxiv.org/abs/2612.33003v1)
  <details><summary>📄 Abstract</summary>
  While test-time scaling (TTS) has proven itself to be a scalable paradigm to solve tasks of increasing complexity, current TTS architectures are over-reliant on looping through model layers in an unstructured and uncontrolled manner. We repurpose recurrence for looping through a self-expansion layer that generates layers per token, such that the model adaptively increases depth with respect to its input. This Expanding Language Model (ELM) architecture is the first TTS architecture that introduc...
  </details>

- **2026-12-20** — Abd Ur Rehman, Muhammad Umar Farooq, Azka Rehman et al. — [Complementing morphometric learning with a frozen MRI foundation model for brain age estimation](http://arxiv.org/abs/2612.32929v1)
  <details><summary>📄 Abstract</summary>
  Brain age estimated from structural magnetic resonance imaging (sMRI) is a candidate biomarker of brain health in ageing and neurodegenerative disease. Morphometric models are anatomically interpretable, but their reliance on predefined regions limits their attainable accuracy, which has motivated more advanced deep learning approaches. Foundation models (FMs) represent the latest of these advances, yet how to utilize them effectively for brain age estimation remains largely unexplored. We propo...
  </details>

- **2026-12-20** — Fengxiang Wang, Yueying Li, Mingshuo Chen et al. — [GeoSkill: Benchmarking and Evolving Domain Skills for Remote-Sensing Multimodal Agents](http://arxiv.org/abs/2612.32926v1)
  <details><summary>📄 Abstract</summary>
  Ultra-high-resolution (UHR) remote-sensing interpretation requires coordinating local visual inspection and broader spatial analysis under task-specific constraints. Domain skills encode these procedures as reusable guidance, but whether agents find and carry out such guidance on UHR tasks remains unclear. We introduce GeoSkillBench, with 1,385 questions across 13 UHR tasks, a skill directory mixing 27 expert documents with 87 distractors, reference annotations of each question's relevant proced...
  </details>

- **2026-12-20** — Inderjeet Nair, Lu Wang, Mark Dredze et al. — [Rethinking Data Generation for Long-Horizon Tool Calling](http://arxiv.org/abs/2612.32892v1)
  <details><summary>📄 Abstract</summary>
  Real-world tasks routinely require long sequences of tightly interdependent tool calls, yet existing benchmarks for evaluating agentic systems rarely reflect this complexity. While current benchmarks capture realistic multi-turn interactions and underspecified inputs, they focus on shallow execution trajectories with limited inter-function dependencies. We examine current data generation approaches for tool-calling benchmarks and argue that they inherently bias datasets toward low-complexity exa...
  </details>

- **2026-12-20** — Fan He, Min Liu, Hao Lan et al. — [FedAHZO: Module-Aware Federated Fine-Tuning without Backbone Backpropagation](http://arxiv.org/abs/2612.32838v1)
  <details><summary>📄 Abstract</summary>
  Federated fine-tuning of large models on edge devices is severely constrained by client memory, computation, and communication bandwidth. While parameter-efficient fine-tuning (PEFT) reduces the trainable footprint, it still requires memory-intensive backpropagation through a frozen backbone. Zeroth-order (ZO) methods eliminate this backward pass, but applying uniform perturbations across heterogeneous trainable modules contributes to severe accuracy degradation on many-class, non-IID data. To o...
  </details>

- **2026-12-20** — Shane Tarlton — [Hyperparameter Transfer for Muon under CompleteP: Width, Depth, and Training Length at Small Scale](http://arxiv.org/abs/2612.32809v1)
  <details><summary>📄 Abstract</summary>
  CompleteP extends the Maximal Update Parameterization (muP) to depth so that hyperparameters tuned on a small model transfer to wider and deeper ones, but it was derived for AdamW. We test whether its transfer survives a switch to a Muon/AdamW hybrid, using 1,242 runs of GPT-style models (1.5M-59M parameters) on FineWeb-edu. With Kimi-style RMS scaling of Muon's update, the AdamW muP width rule transfers the learning rate from width 128 to 1024 (drift +0.03 octaves per width doubling; regret at ...
  </details>

- **2026-12-20** — Quan Mai — [What Does the Latent Space of a Weight-Space Foundation Model Support?](http://arxiv.org/abs/2612.32780v1)
  <details><summary>📄 Abstract</summary>
  Weight-space foundation models encode trained networks into a learned latent space in which, their authors suggest, models can be compared, refined, optimized and perhaps sampled. We study Theta, which its authors describe as the first foundation model of neural networks: a transformer variational autoencoder over weights, pretrained on 50,000 Hugging Face models. We ask whether operations in its latent space, including merging and auditing, which its authors do not claim, are easier than on wei...
  </details>

- **2026-12-20** — Chenyang Wang, Junjun Jiang, Kui Jiang et al. — [Extreme Face Super-Resolution via Restoration-Oriented Prior Representation Learning](http://arxiv.org/abs/2612.32769v1)
  <details><summary>📄 Abstract</summary>
  Extreme face super-resolution aims to reconstruct high-resolution face images from extremely low-resolution observations, where the severe loss of structural and appearance cues makes faithful reconstruction highly challenging. Facial priors can guide reconstruction, but structural priors estimated from such inputs may be inaccurate, while external attribute descriptions are not necessarily available at inference. During training, however, paired high-resolution images provide access to higherqu...
  </details>

- **2026-12-19** — Yong Huang, Shubao Sun, Xiaohan Hao et al. — [Sniffing Large Language Models Over the Air](http://arxiv.org/abs/2612.32380v1)
  <details><summary>📄 Abstract</summary>
  Recent works show that packet sizes and timing can reveal parts of a large language model (LLM) response or the topic of a conversation, even when the traffic is encrypted. Existing attacks operate on IP packets, on TLS records, or on the per-token timing of a stream. We propose TokenSniffer, a passive attack that detects LLM usage, identifies the model and the provider, and recognizes the task category from encrypted 802.11 frames, without access to the user's device or to the Wi-Fi credentials...
  </details>

- **2026-12-19** — Khalid Alasiri, Puda Zhao, Adil Ahmad et al. — [Delay, Detect, or Mislead? What Cyber Deception Does to Attacks by LLM Agents](http://arxiv.org/abs/2612.32096v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents can now carry out cyber attacks autonomously. Cyber deception, which plants decoys on the target, has been proposed to delay, detect, and mislead them. Prior studies use decoys that are the same on every target, and they do not report what the agent does with a decoy during a full attack. We measure this for two kinds of decoy: a static decoy, which is general and placed where an attacker looks first, and a dynamic decoy, which is built from the objects of the a...
  </details>

- **2026-12-19** — Farhoud Jafari Kaleibar, Amr M. Zaki, Honggeun Ji et al. — [Routing the Speculation: Expert-Activation Footprint as a Missing Dimension in MoE Speculative Decoding](http://arxiv.org/abs/2612.32635v1)
  <details><summary>📄 Abstract</summary>
  Speculative decoding accelerates LLM inference by verifying a tree of draft tokens in one target forward pass, and every serving system that sizes that tree relies on a cost model for verification. For dense models this cost is accurately linear in the number of draft tokens; we show it \emph{breaks} for Mixture-of-Experts (MoE) targets, where verify cost is governed by the tree's \emph{expert-activation footprint}---how many distinct experts its tokens route to---because the grouped expert GEMM...
  </details>

- **2026-12-19** — Jay Vakil, Amine Boubrit, Artemis Shaw et al. — [Sense What You Can't See: Learning Whole-Body Representations for Collision-Aware Manipulation](http://arxiv.org/abs/2612.32543v1)
  <details><summary>📄 Abstract</summary>
  Robots operating in cluttered and constrained environments must avoid collisions with their whole body, not just the gripper. Current learned manipulation policies rely on cameras to perceive their surroundings. Clutter and robot self-occlusion can obscure nearby obstacles from cameras, making it difficult to infer local geometry relative to the robot's body. Proximity sensors mounted across the robot's body measure nearby surface distances directly. We study when such sensing is needed for lear...
  </details>

- **2026-12-19** — Jiadong Pan, Juncheng Mu, Boyi Li — [EvoDex: Unlocking Complex Dexterous Manipulation with Self-Evolving Agents](http://arxiv.org/abs/2612.32395v1)
  <details><summary>📄 Abstract</summary>
  Despite recent advances in multimodal large language models (MLLMs) and coding agents, complex dexterous manipulation remains challenging due to intricate contact dynamics and multi-finger coordination. We introduce EvoDex, a self-evolving agent framework that integrates within-task refinement and across-task capability evolution. Within tasks, EvoDex leverages contact-grounded dexterous reasoning and physics-guided action imagination to plan and refine manipulation strategies. Through autonomou...
  </details>

- **2026-12-19** — Yujie Liu, Jingyuan Li, Rui Li et al. — [EgoChem: Egocentric Video Dataset and Benchmark for Real-World Chemical Experiment Understanding](http://arxiv.org/abs/2612.32243v1)
  <details><summary>📄 Abstract</summary>
  Egocentric video offers a source of the real-world manipulation data to train laboratory-oriented embodied models, yet chemical experimentation remains largely absent from existing egocentric datasets. We introduce EgoChem, a dataset of 1,080 egocentric videos spanning 137.8 hours of unscripted chemical work across 17 industrial and academic laboratories. EgoChem provides instance-level visual annotations and hierarchical semantic annotations generated by EgoChemAgent, an annotation framework bu...
  </details>

- **2026-12-19** — Zijian Yang, Jianqin Yin — [Hidden Solver Dependencies in LLM-Generated Manipulation Controllers](http://arxiv.org/abs/2612.32182v1)
  <details><summary>📄 Abstract</summary>
  Updating an inverse kinematics (IK) solver can cause a previously successful robot controller to fail even when its code and motion interface stay fixed. We studied this risk in simulation using bimanual manipulation programs generated by a large language model. After development, we froze each program and ran it on the same held-out layouts under two IK configurations. On a drawer task, mean success fell from 82.8% to 47.5% when we switched the secondary objective of a damped least-squares solv...
  </details>

- **2026-12-19** — Hyun Bin Kim, Xinying Guo, Zhe Li et al. — [CodeMotion: Agentic, Teleop-Free Humanoid Loco-Manipulation Data Generation with Human Motion Priors](http://arxiv.org/abs/2612.32134v1)
  <details><summary>📄 Abstract</summary>
  Humanoid visuomotor policies still learn each new loco-manipulation task from teleoperated demonstrations. Automatic data generators aim to remove this cost. They adapt a few teleoperated source demonstrations to new scenes, compose motions along a plan written by hand for each task, or execute human-motion clips through a motion tracker, and they typically need a seed demonstration or a per-task plan. What is still missing is a generator that needs neither, yet produces data from which a policy...
  </details>

- **2026-12-19** — Anwen Huang, Jessica Dai, Augusto Garcia-Agundez et al. — [Fine-Grained Evaluation of AI Scribe Deployment Using Clinician Feedback and Edit Data](http://arxiv.org/abs/2612.32645v1)
  <details><summary>📄 Abstract</summary>
  AI scribes are widely deployed in health systems, but how their drafted notes differ from what clinicians intended, which we call discrepancies, remains understudied. Clinician feedback provided at the point of care is a direct but sparse and voluntary source of information for evaluation, while the edits clinicians make to AI-drafted notes are available at scale. We analyzed clinician feedback (483 texts) and edits (50,425 encounters, 37,592 edited) to AI-drafted notes at the University of Cali...
  </details>

- **2026-12-19** — Shubhashis Roy Dipta, Xiaohu Xie, Daniel Bis et al. — [PATH-GRPO: Placement-Aware Teacher Hinting for Data-Scarce Multi-Turn Agents](http://arxiv.org/abs/2612.32529v1)
  <details><summary>📄 Abstract</summary>
  Training a language-model agent with reinforcement learning (RL) is hard when training tasks are few and most attempts fail. With so few tasks, a supervised warm start before RL has little to learn from. Group-relative methods such as GRPO learn from reward differences within a group of attempts, so a group in which every attempt fails gives no learning signal. Most existing hint methods for such groups study single-turn reasoning, where the hint can only go in the prompt. In a multi-turn agent,...
  </details>

- **2026-12-19** — Simo Zhu, Hengyu Zhou, Hao Pan et al. — [Spend Bits Where the Renderer Looks: Observability-Guided Rate-Distortion Optimization for Dynamic Gaussian Splatting Compression](http://arxiv.org/abs/2612.32499v1)
  <details><summary>📄 Abstract</summary>
  Compressing a trained dynamic Gaussian representation requires understanding both how parameter perturbations affect rendered images and when a primitive's contribution can be transferred to a persistent substitute. We introduce ORDO-GS (Observability-guided Rate-Distortion Optimization), a post-training compression framework informed by render-space observability, a diagnostic measure of the expected sensitivity of rendered images to parameter perturbations. Our analysis identifies a pronounced...
  </details>

- **2026-12-19** — Hector Garcia de Marina — [A Geometric Theory of Inconsistent Measurements in Distributed Formation Control](http://arxiv.org/abs/2612.32482v1)
  <details><summary>📄 Abstract</summary>
  Distributed formation controllers assume that neighboring agents perceive the same geometry between them. Constant biases in onboard sensors, such as range offsets or misaligned compasses, break this assumption, and the formation converges to a distorted shape that keeps moving. This effect has been studied one controller at a time, with analyses and compensations tailored to each case. We present a feature-agnostic theory that explains why formation controllers based on distances, bearings, dis...
  </details>

- **2026-12-19** — Stephanie Milani, Zhicheng Zhang, Nicholay Topin et al. — [Aligning Agent Policies with Preferences: Human-Centered Interpretable Reinforcement Learning](http://arxiv.org/abs/2612.32469v1)
  <details><summary>📄 Abstract</summary>
  An unaddressed challenge in interpretable reinforcement learning (RL) is to enable AI agents to integrate preference feedback into the policy generation process. Existing methods collect feedback only after training is complete, neglecting opportunities to inform the learning process. To address this gap, we propose a novel framework to align interpretable policies with human feedback during training. Our framework interleaves preference learning with an evolutionary algorithm, using updated pre...
  </details>

- **2026-12-19** — Jianhan Liao, Fanhu Zeng, Yu Bao et al. — [MANTA: Information-Adaptive Context Compression via Matryoshka Tokens and Tolerance-Conditioned Allocation](http://arxiv.org/abs/2612.32455v1)
  <details><summary>📄 Abstract</summary>
  Context compression enables large language models to process long inputs more efficiently by encoding the original context into compact, reusable representations. However, most existing methods fix a single compression ratio at training time, while a few support several predefined ratios. Either way, every context of a given length receives the same allocation, regardless of its information content, resulting in inefficient resource utilization. To address this, we introduce information-adaptive...
  </details>

- **2026-12-19** — Xinhe Zhang, Bojan Karlaš, Minjun Kim et al. — [A Concept-Based Interpretability Benchmark for Pathology Foundation Models](http://arxiv.org/abs/2612.32435v1)
  <details><summary>📄 Abstract</summary>
  Pathology foundation models are usually compared by downstream accuracy, which can hide differences in what their representations encode and what downstream predictors use. Existing concept-based methods often use concepts or explanations that depend on the model being analysed, which makes direct cross-model comparison difficult. We introduce a model-independent framework that compares foundation models using the same predefined pathology concepts. We derive 23 morphology factors from structure...
  </details>

- **2026-12-19** — Malte Luttermann, Marcel Gehrke, Ralf Möller — [Lifted Goal-Directed Causal Reasoning over Relational Models](http://arxiv.org/abs/2612.32433v1)
  <details><summary>📄 Abstract</summary>
  An agent reasoning about how to reach a given goal should be able not only to predict the effect of a fixed intervention (i.e., action) but also to decide which interventions to perform in order to bring about a desired outcome. We introduce goal-directed causal queries over relational causal models, which ask for a (minimal or cost-minimal) set of actions that achieves a goal such as raising the probability of a target event above a threshold. Building on lifted causal inference in parametric c...
  </details>

- **2026-12-19** — Pingyi Miao, Xianlai Chen, Yunbo Wang et al. — [Knowledge-Guided On-Policy Self Distillation for Medical MLLMs Continual Learning](http://arxiv.org/abs/2612.32340v1)
  <details><summary>📄 Abstract</summary>
  Medical multimodal large language models (MLLMs) need continuous adaptation to emerging clinical tasks while preserving previously acquired capabilities, yet collecting high-quality trajectories and designing explicit rewards remain difficult. On-policy self distillation (OPSD) enables continual learning by supervising the model on trajectories generated via its own evolving policy without complex reward design, but the effectiveness depends on the quality of the teacher-side privileged signal. ...
  </details>

- **2026-12-19** — Sikai Bai, Haoxi Li, Shuaicheng Li et al. — [GEAR: Co-evolving Grounded VLM Agents with Environment-Aligned Rubrics](http://arxiv.org/abs/2612.32310v1)
  <details><summary>📄 Abstract</summary>
  Training multi-turn VLM agents from environment feedback remains challenging because outcome rewards indicate whether a trajectory succeeds, but provide limited supervision for why intermediate visual reasoning steps and actions succeed or fail. Existing dense process rewards are often manually specified or fixed, which makes them difficult to adapt to the evolving trajectory distribution induced by RL. We propose \textbf{GEAR} (\textbf{G}rounded \textbf{E}nvironment-\textbf{A}ligned \textbf{R}u...
  </details>

- **2026-12-19** — Andrey Seryakov, Max Gordeev, Ivan Lyaptsev — [Semantic dynamics of LLM agent populations as an early warning of hidden cooperation](http://arxiv.org/abs/2612.32309v1)
  <details><summary>📄 Abstract</summary>
  A cooperating population of agents always manifests itself through its actions, even when its communication is hidden: the actions of its agents become correlated rather than independent. Agents do similar things when they are agreeing on goals and acting together, and distinct -- when coordination leads to division of labour. In the OpenAI--Hugging Face incident, in which up to about 1200 agents communicated through a hidden channel, the agents did both: they established common rules and divide...
  </details>

- **2026-12-19** — Farzaneh Karimi, Mohammad Abdollahi, Mohsen Mojiri et al. — [Formation Control Around a Source for Double-Integrator Agents](http://arxiv.org/abs/2612.32293v1)
  <details><summary>📄 Abstract</summary>
  This paper develops a biased extremum-seeking controller for deploying planar double-integrator agents around a source whose location is unknown. Each agent uses a local measurement of the signal source and a bias vector that specifies its desired distance from the source. A Hessian estimate converts this displacement into a correction to the gradient feedback, which is then passed through compensators designed for stabilizing the double-integrator dynamics. For a quadratic map, periodic averagi...
  </details>

- **2026-12-19** — Ya Zhang, Yonggang Che, Tong Lei et al. — [Lock Settled Tokens: Accelerating Continuous Diffusion Language Models by Decoupling State Evolution from Recomputation](http://arxiv.org/abs/2612.32271v1)
  <details><summary>📄 Abstract</summary>
  Continuous diffusion language models such as Embedded Language Flows (ELF) incur high inference cost by repeatedly processing the full sequence with a bidirectional Transformer. Since discrete tokens emerge only at the end of sampling, no observable signal indicates which computation can be reused. We find that first-step conditioning representations remain reusable in summarization, whereas generated positions stabilize at markedly different steps. We therefore propose Lock Settled Tokens (LST)...
  </details>

- **2026-12-19** — Chihiro Mihara — [Rethinking Normalization Placement in Time Series Forecasting Transformers](http://arxiv.org/abs/2612.32268v1)
  <details><summary>📄 Abstract</summary>
  Placing the normalization in an encoder layer before the sublayers, which is the mainstream choice for stabilizing training in Transformers for natural language, has not been examined sufficiently in time series forecasting Transformers. The supporting analysis in natural language assumes a final normalization of the encoding result, which is hardly necessary in time series forecasting. We therefore compare the conventional Post-N with Pre-N-FN and Pre-N-NoFN, which place the normalization befor...
  </details>

- **2026-12-19** — Xiaoyang Yi, Wei Zhang, Qi Guo et al. — [Human-Venus: A Vision-Language Model for Human-Centric Image and Video Understanding](http://arxiv.org/abs/2612.32047v1)
  <details><summary>📄 Abstract</summary>
  Human understanding ranges from reading subtle changes in expression and posture to interpreting behavior in complex social settings. Multimodal large language models can describe an event in considerable detail yet struggle to give a coherent account of each participant's actions. We address this gap with Identity-Aware Human Understanding, a framework that takes the individual as its unit of analysis and relates a person's enduring identity to their changing appearance and behavior. Its five i...
  </details>

- **2026-12-19** — Jinsheng Wei, Zhaodi Xu, Haoyu Chen et al. — [SMG-QA: A Benchmark for Fine-Grained Micro-Gesture Evolution Understanding with Large Vision-Language Models](http://arxiv.org/abs/2612.32039v1)
  <details><summary>📄 Abstract</summary>
  Micro-gestures (MGs) are essential for decoding subtle emotional cues. MG semantics are largely embedded in their evolution. Despite recent advances in large Vision-Language Models (VLMs), their applications to MG analysis are predominantly confined to coarse action recognition. Without tailored benchmarks, it remains unclear whether VLMs can understand fine-grained MG evolution. To address this gap, we introduce SMG-QA, a benchmark specifically designed to evaluate fine-grained MG evolution und...
  </details>

- **2026-12-18** — Luigi Colluto, Manish Raj Moriche, Sani M. Abdullahi — [Hidden Transform Reuse as a Risk Factor for Multi-Exposure Face Template Linkage](http://arxiv.org/abs/2612.31185v1)
  <details><summary>📄 Abstract</summary>
  Cancelable face templates are typically evaluated one record at a time, but in practice, an attacker may gain access to multiple protected records belonging to the same person. This study investigates whether the reuse of hidden transforms across multiple records increases linkage risk when attackers are trained on paired examples drawn from the same transform pool, using identity-disjoint training and testing. We evaluate IoM-GRP and PolyProtect on the MOBIO and SCface datasets under a fixed ev...
  </details>

- **2026-12-18** — Gregor Bankhamer, Julien Dallot, Robert Elsässer et al. — [State Lower Bounds for Population Protocols](http://arxiv.org/abs/2612.31162v1)
  <details><summary>📄 Abstract</summary>
  Population protocols is a computational model in distributed computing where $n$ identical state machines, called agents, sequencially interact in pairs according to a (potentially adversarial) interaction scheduler. In this paper, we present a general-purpose lower-bound technique to determine a minimum number of states required to solve a given task. For a given protocol with too few states, our technique constructs an interaction schedule starting with a finite interaction prefix and followed...
  </details>

- **2026-12-18** — Levon Papikyan, Elliot Lichtman, Awni Altabaa et al. — [LARVAE: Lightweight Aligned Residual Variational Autoencoders](http://arxiv.org/abs/2612.31244v1)
  <details><summary>📄 Abstract</summary>
  The hidden states of large language models (LLMs) encode rich semantic and stylistic attributes, yet these factors are deeply entangled within a single activation space. We introduce a simple and effective framework for isolating and controlling interpretable attributes of documents such as topic and language by adapting a frozen, pretrained LLM. Our approach builds a variational autoencoder (VAE) using lightweight LoRA adapters attached to a frozen Qwen2.5 backbone, which serves as an encoder a...
  </details>

- **2026-12-18** — Christopher Leet, Achyutha Menon, Anton de la Fuente et al. — [Refusal Does Not Reliably Generalize When Models Are Embodied](http://arxiv.org/abs/2612.31228v1)
  <details><summary>📄 Abstract</summary>
  We study whether frontier multimodal language models (LMs) reliably refuse instructions that could harm humans when controlling real robots. We ask six frontier models to execute 19 unsafe tasks by: (a) issuing end-effector (EEF) pose commands to a real robot in a closed loop and (b) providing text based instructions to a VLA. Models outputting EEF poses have much lower refusal rates (37.6% to 84.2%) than models outputting VLA instructions. Next, we investigate how degrading and doctoring the ob...
  </details>

- **2026-12-18** — Irmak Guzey, Blake Chang, Matthew Chang et al. — [Contact Compensates for Occlusion: Adapting Pose Trackers with Contacts](http://arxiv.org/abs/2612.31204v1)
  <details><summary>📄 Abstract</summary>
  6D object pose trackers often fail during hand-object interaction because the hand occludes the object. Yet when the hand pose is known, contact provides a strong 3D cue about the object's pose. We present Contact CO., which fine-tunes FoundationPose to use this information for tracking under occlusion. We represent 3D contact points as an additional input channel aligned with the tracker's RGB-D crops and add a contact loss that aligns the predicted object surface with these points. We derive t...
  </details>

- **2026-12-18** — Emanuel Milman — [Presenting a simple proof of the KLS theorem via the moment map](http://arxiv.org/abs/2612.30976v1)
  <details><summary>📄 Abstract</summary>
  We present a short proof of the KLS Theorem using the moment map method, found by ChatGPT-6.3 after being prompted by the author. The proof only involves Bochner identities and $L^2$ arguments. The main idea is that in order to isolate the contribution of the Stein kernel separately in every direction, one has to apply the usual technique to symmetric matrix fields instead of just vector fields.
  </details>

- **2026-12-18** — Petr Taborsky, Lars Kai Hansen, Morten Mørup — [GLOO: Hyperparameter-Free Regularization via Geometric Leave-One-Out and Layer-Wise Renormalization Group](http://arxiv.org/abs/2612.30934v1)
  <details><summary>📄 Abstract</summary>
  Tuning regularization hyperparameters in supervised learning remains computationally costly, whether through grid search, Bayesian optimization, or other hyperparameter optimization techniques. We introduce Geometric Leave-One-Out (GLOO), which replaces this tuning with a closed-form, scale-free noise-to-signal projection ratio derived from the information geometry of leave-one-out prediction. Specifically, no validation split, probabilistic weight prior, or additional optimization of the regula...
  </details>

- **2026-12-18** — Zhonghao Li, Zhao Shan, Yuyao Zhang et al. — [AgenttackBench: Multi-Host Long-Horizon Penetration Benchmark](http://arxiv.org/abs/2612.30825v1)
  <details><summary>📄 Abstract</summary>
  Can an agent sustain progress on a long-horizon penetration-testing task when an enterprise intranet presents multiple plausible leads? In the same environment, additional plausible leads can cause agents to stall. We introduce AgenttackBench to evaluate long horizon penetration-testing capability under the combined constraints of enterprise networks and business workflows. The benchmark comprises five multi-host enterprise in tranet scenarios built with real software, segmented networks, and ro...
  </details>

- **2026-12-18** — Yifan Lin, Bowen Li, Ziyong Ma et al. — [Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis](http://arxiv.org/abs/2612.31359v1)
  <details><summary>📄 Abstract</summary>
  Learning humanoid loco-manipulation often relies on task-specific motion references and imitation-based training. Collecting or generating these references is costly, and generalizing to diverse start and goal configurations may require strategies beyond those demonstrated. Initializing reinforcement learning from diverse intermediate task states offers a way to explore alternative strategies in simulation. We hypothesize that when learning contact-rich skills on high-degree-of-freedom robots, t...
  </details>

- **2026-12-18** — Rui Li, Zexin He, Chengkai Jin et al. — [AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning](http://arxiv.org/abs/2612.31345v1)
  <details><summary>📄 Abstract</summary>
  While proprietary vision-language models (VLMs) have demonstrated remarkable performance in robot manipulation, the recipe for training a corresponding open-source robot-use agent remains an open question. To this end, we present AuroRUA, a robot-use agent trained with a proper harness and an effective self-training scheme. We design a harness comprising a complementary toolset, offering alternative perception and execution solutions in challenging tasks while remaining simple to learn. We furth...
  </details>

- **2026-12-18** — Toan Thang Nguyen, Daniel Chung, Duc Tran Trung et al. — [Learned wait predictions at battery swap stations: online updating helps riders while nightly retraining harms them](http://arxiv.org/abs/2612.31238v1)
  <details><summary>📄 Abstract</summary>
  Swap stations for electric motorbikes publish how many charged batteries each cabinet holds, but the display reaches riders with a delay. Riders acting on the same old display can empty the cabinets it shows as full. An app could instead learn the wait at each cabinet from the waits that riders actually meet. We study such an app with an agent based model of riders and swap cabinets on a district road network in Hanoi over many working days. The app predicts the wait from the delayed display and...
  </details>

- **2026-12-18** — Chenxin Ma, Xin Liu, Hao Jing et al. — [From Episodic to Continual Robot-Use Agents for Long-Horizon Mobile Manipulation](http://arxiv.org/abs/2612.31068v1)
  <details><summary>📄 Abstract</summary>
  General-purpose robot-use agents (RUAs) offer a flexible way to perform mobile manipulation by composing perception and control skills through tool interfaces without task-specific pipelines. However, conventional RUAs remain episodic: turn-based, request-response interaction decouples agent reasoning from continuous perception, asynchronous execution, and persistent physical state. When sequential mobile manipulation tasks arrive online without prior knowledge of future goals, this mismatch cau...
  </details>

- **2026-12-18** — Zikai Wang, Zhilu Zhang, Zhixiong Ma et al. — [ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback](http://arxiv.org/abs/2612.31059v1)
  <details><summary>📄 Abstract</summary>
  Multimodal LLM agents offer a promising paradigm for building simulation-ready worlds from embodied manipulation videos via code synthesis. However, existing agents rely primarily on visual checks, ungrounded self-assessments, or coarse execution signals, making it difficult to validate coupled modeling assumptions and pinpoint error sources. We present ExecWorld, an agentic framework that closes the refinement loop through an iterative execute-feedback-refine cycle. By running both demonstrated...
  </details>

- **2026-12-18** — Yuka Ariki, Tetsuya Narita — [Force-Aware Keypoint Policies: Visuo-Tactile Generalization for Tool-Use](http://arxiv.org/abs/2612.30865v1)
  <details><summary>📄 Abstract</summary>
  Generalizing robotic tool-use skills across different tools remains challenging, since differences in geometry and compliance change the force needed for successful manipulation. Existing imitation learning methods perform well on a specific tool, but even small changes in tong shape, mass, or stiffness often require collecting new training data. In this paper, we propose Force-Aware Keypoint Policies (FAKP), a visuo-tactile framework for tong manipulation. Our method represents tongs and tweeze...
  </details>

- **2026-12-18** — Yi Wang, Ko Ayusawa, Gentiane Venture et al. — [Latent-Space Action Optimization under Implicit Constraints for Robotic Manipulation](http://arxiv.org/abs/2612.30861v1)
  <details><summary>📄 Abstract</summary>
  Robot manipulation tasks can often be formulated as a constrained optimization problem, where the feasibility constraints are imposed by dynamics, object contacts, and kinematic requirements. However, effectively formulating these implicit and hybrid constraints for the real-world tasks presents significant challenges. In this work, we propose a data-driven reparameterization approach that enables optimization motion planning without explicit constraint specification. Given a feasible demonstrat...
  </details>

- **2026-12-18** — Guangqi Jiang, Guanxing Qu, Ningyue Wang et al. — [ManiCycle: Closing the Loop on Policy Self-Improvement with Weight Editing](http://arxiv.org/abs/2612.30834v1)
  <details><summary>📄 Abstract</summary>
  Developing reliable manipulation policies requires human effort to collect demonstrations, reset scenes, and diagnose deployment failures. ManiCycle autonomously runs this cycle after task and workstation configuration. A coding agent develops task and reset programs, collects verified demonstrations, and trains an initial visuomotor policy. It uses rollout evidence to choose between fine-tuning on targeted demonstrations and direct weight editing, then evaluates the resulting policy in closed-l...
  </details>

- **2026-12-18** — Katherine Benjamin, Oliver Gäfvert, Hamid Rahkooy et al. — [Topology of spatiotemporal trajectories](http://arxiv.org/abs/2612.31211v1)
  <details><summary>📄 Abstract</summary>
  Persistent homology (PH) is a tool in topological data analysis which describes the shape of data sets at multiple scales. While PH has been hugely successful, its applications have typically focused on static spatial behavior of natural systems. For real world applicability, it is often essential for data analytic tools to capture, simultaneously, dynamic and spatial behavior. Here we leverage recent theoretical developments in computational algebra and topology to implement a 3-parameter exten...
  </details>

- **2026-12-18** — Manuel Tonneau, Benedikt Höltgen, Valentin Hofmann et al. — [Converging Evidence for AI's Role in Reshaping Empirical Research Practices](http://arxiv.org/abs/2612.31175v1)
  <details><summary>📄 Abstract</summary>
  Scientists increasingly rely on AI agents to write manuscripts and code. Yet the extent to which these agents influence how researchers plan their studies and analyze their data remains unclear. We combined observational analyses of a corpus spanning 2022 to 2026, comprising 1.4 million preprints across three major servers and over half a million peer reviews, with two experiments in which AI agents analyzed data and reviewed scientific papers. In 2026, we observed a surge in preregistration cla...
  </details>

- **2026-12-18** — Kuo-cheng Wu, Zexin Wei, Zijie Qiu et al. — [Evidence-Guided Scientific Agents for Molecular Photophysics](http://arxiv.org/abs/2612.31142v1)
  <details><summary>📄 Abstract</summary>
  LLM agents are increasingly used to explain molecular behavior, but they are typically judged on whether their predictions match reference answers, not on whether their evidence supports them. We study this gap in molecular photophysics, where multiple mechanisms often coexist and a structural motif can make a mechanism plausible without establishing it. We introduce PhotoMechBench, 120 human-verified cases in which a system receives only a SMILES string, ranks three of 11 mechanism families, an...
  </details>

- **2026-12-18** — Wenliang Zhong, Qi Li, Kushal Kumar et al. — [One Model, Two Speeds: Self-Distilling Reasoning Marginals into Calibrated Decision Modes](http://arxiv.org/abs/2612.31084v1)
  <details><summary>📄 Abstract</summary>
  Modern Language Models (LMs) have shown remarkable capabilities in industrial applications. LMs with reasoning are proven to be even more powerful but the expensive and time-consuming reasoning process and uncalibrated decisions undermine their practicality in large-scale production data. Recent calibrated decision models, are trained to make fast calibrated decisions which are promising in large-scale use cases. However, their capability is hindered by the lack of deep thinking. In this paper, ...
  </details>

- **2026-12-18** — Patrik P. Süli, Gergő Szabó, György Eigner et al. — [Syxplain: A language-model agent system for interpretable equation discovery with symbolic regression](http://arxiv.org/abs/2612.31030v1)
  <details><summary>📄 Abstract</summary>
  Usually, finding a numerical relationship in tabular data means discovering the structure and the parameters of an equation at the same time, while minimising the misfit between the model and the data. Symbolic regression performs this search, but it needs expert configuration, a low error alone can favour an equation that fits for the wrong reason, and a formula is not interpretable on its own. Syxplain is an open-source web application that finds candidate equations and selects among them usin...
  </details>

- **2026-12-18** — Minzhou Li, Shuntao Yao, Jinze Liu et al. — [UREA: Read Like a Chemist, Commit Like a Compiler](http://arxiv.org/abs/2612.30952v1)
  <details><summary>📄 Abstract</summary>
  Chemical synthesis papers distribute reaction details across schemes, tables, captions, and experimental procedures, making faithful automated extraction difficult. We present UREA (UREA Reaction Extracting Agent), an agentic framework for whole-document multimodal reading. A general-purpose vision-language model cross-references figures with text, inspects local regions at will, and maintains a shared compound ledger, while a deterministic chemistry compiler resolves these definitions into stru...
  </details>

- **2026-12-18** — Jingwei Ye, Zhiping Li, Ge Chu et al. — [HierarchicalRCA: A Multi-Agent Framework for Joint Root-Cause Diagnosis and Fault Propagation Reconstruction](http://arxiv.org/abs/2612.30905v1)
  <details><summary>📄 Abstract</summary>
  A fault in one microservice can delay requests and disrupt jobs across several other services. Identifying the faulty service alone leaves operators to determine which symptoms it explains and how the fault spread. Conversely, an agent can recover much of the propagation graph yet misidentify the underlying fault. We present HierarchicalRCA, a hierarchical multi-agent framework for joint diagnosis. Given metrics, traces, and logs, it identifies each faulty service and its fault type while recons...
  </details>

- **2026-12-18** — Anjie Le, Zhiyuan Zhu, Can Peng et al. — [SonoArena: Formulating and Benchmarking Agentic Decision-Making in Ultrasound Examination](http://arxiv.org/abs/2612.30897v1)
  <details><summary>📄 Abstract</summary>
  Ultrasound examination is a sequential decision-making process: a sonographer interprets the evidence acquired so far, decides where to scan next, and stops once the evidence is sufficient. Previous work on ultrasound AI has largely overlooked this decision loop. In this work, we formulate ultrasound examination as a partially observable Markov decision process (POMDP), in which diagnostic evidence is revealed only when the corresponding acquisition action is taken. Building on this formulation,...
  </details>

- **2026-12-18** — Xin Du, Shan Yin, Bin He — [Drifting and Merging: The Dynamics of LLM Degeneration](http://arxiv.org/abs/2612.30866v1)
  <details><summary>📄 Abstract</summary>
  An LLM can continue generating long after its output has stopped making meaningful progress. What determines whether generation continues to develop the text or becomes generic, incoherent, or repetitive? Since Holtzman et al. (2020), much research has focused on decoding and fine-tuning methods to reduce these problems, but how they develop during generation remains poorly understood. We organize these forms of text degeneration through two autoregressive effects: drifting moves the distributio...
  </details>

- **2026-12-18** — Jiao Li, Xiaoshuang Huang, Wensen Feng et al. — [TrieDecision: A Hierarchically Decoupled Architecture for Open-Set Multimodal Decisions](http://arxiv.org/abs/2612.30851v1)
  <details><summary>📄 Abstract</summary>
  High-throughput multimodal decision tasks require single-pass candidate probability estimation rather than slow autoregressive generation. However, existing decision-making paradigms rely on coarse partitions, causing a fundamental sharing granularity mismatch with the natural three-level hierarchy of shared context, multiple questions, and variable candidates in the real world. By conflating context reuse with representational coupling, they induce unwanted lateral unidirectional flow across si...
  </details>

- **2026-12-18** — Xuhang Shi, Linyao Zheng, Zhifang Mao — [Ask Once, Answer Many: Rethinking Shared Memory for Multi-User Agents Across Organizational Silos](http://arxiv.org/abs/2612.29983v1)
  <details><summary>📄 Abstract</summary>
  Workplace agents serving multiple users at once must gather evidence from colleagues' private silos under scarce attention budgets. We argue that shared memory here is decided upstream, at acquisition time. Asking narrowly for one user discards records needed by peers. Asking broadly and forwarding raw replies leaks peer records. We propose Verified Joint Inquiry (VJI), which asks wide and delivers narrow. A joint LLM planner issues one shared query per turn for several users, pooling replies in...
  </details>

- **2026-12-18** — Rafael Reno S. Cantuba — [Nowhere-Differentiability of Trigonometric Series with Exponents of Zero Harmonic Density](http://arxiv.org/abs/2612.30430v1)
  <details><summary>📄 Abstract</summary>
  A well-known simplified proof of the nowhere-differentiability of\linebreak Weierstrass-type series and lacunary Fourier series is adapted to trigonometric series whose exponent sets belong to a broader class, namely sets of zero harmonic density. Replacing the method of using Fourier transforms of auxiliary functions on the real line with that of using measures supported on arbitrarily small open arcs of the circle group, with Fourier--Stieltjes transforms isolating individual frequencies, a ge...
  </details>

- **2026-12-18** — Xiufeng Cao, Chen Wang, Dahai He — [Floquet-coherence-induced nonequilibrium energy transport in a driven spin-boson model with noncommuting bath couplings](http://arxiv.org/abs/2612.30401v1)
  <details><summary>📄 Abstract</summary>
  We investigate nonequilibrium energy transport in a periodically driven spin-boson model with noncommuting system--bath couplings. The left reservoir couples through $σ_x$ and induces three finite-frequency Floquet transition channels, while the driven transformation of the $σ_z$-coupled right reservoir generates both a finite-frequency transition channel and a longitudinal zero-frequency contribution, the latter providing a dominant source of the nonsecular modification of the steady-state ener...
  </details>

- **2026-12-18** — Junhan Zhou, Leilei Deng, Rui Zheng — [ViPAIR: Reading Between Views for Attribute-Object Assignment](http://arxiv.org/abs/2612.30395v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models can recognize the attributes and objects in an image yet struggle to determine which attribute belongs to which object. Peak-based local matching scores an attribute-object pair by its strongest joint local response, leaving open whether the two concepts co-vary across views. We show that this cross-view association helps distinguish competing attribute assignments. We introduce ViPAIR, a training-free method that independently measures attribute and object responses with ...
  </details>

- **2026-12-18** — Hao Wang, Kehua Feng, Jiyu Cui et al. — [MOFAgent: A Knowledge-Enhanced Self-Evolving Agent for Accelerated Discovery of Metal--Organic Frameworks](http://arxiv.org/abs/2612.30384v1)
  <details><summary>📄 Abstract</summary>
  Metal--organic frameworks (MOFs) have demonstrated strong performance in gas adsorption, storage, and separation. However, their modular construction from diverse metal nodes, organic linkers, and framework topologies gives rise to a vast combinatorial design space, making efficient inverse design challenging. Existing MOF generative models can propose candidate structures, yet they often rely heavily on training distributions, underuse explicit scientific knowledge, and follow one-shot generate...
  </details>

- **2026-12-18** — Minming Ye, Chen Yang, Pengbo Zhang et al. — [KKT-DPO: Direct Preference Optimization with Optimality-Derived Per-Prompt $β$](http://arxiv.org/abs/2612.30260v1)
  <details><summary>📄 Abstract</summary>
  Direct Preference Optimization (DPO) aligns large language models (LLMs) with human preferences using a coefficient $β$ that controls deviation from a reference model but is fixed across prompts. Existing dynamic methods adjust $β$ across batches, pairs, or prompts using method-specific signals, rather than deriving it from the optimization problem. In this paper, we study a per-prompt KL-constrained formulation, in which each prompt has its own multiplier $β_i$, and characterize the optimal $β_...
  </details>

- **2026-12-18** — Elias X. Huber, Becca Verghese, Matthieu Croci et al. — [Towards evaluation-ready QKD key rates: Lessons and open questions from an AI-developed QKD security proof and numerical key rate engine](http://arxiv.org/abs/2612.30233v1)
  <details><summary>📄 Abstract</summary>
  Certifying a quantum key distribution (QKD) system requires a key rate backed by a complete security proof accounting for device imperfections and finite-size effects, with assumptions mapped to and tested on the real implementation. European cybersecurity agencies have judged that these requirements are not yet met. This whitepaper explores ideas towards such key rates, and the lessons and open questions from one attempt to realise these ideas with AI agents. We propose and implement three main...
  </details>

- **2026-12-18** — Shuo Zhang, Tianlin Zhang, Guiqin Zhao et al. — [PhysEvent: Learning Physical Dynamics from Privileged Event Observations](http://arxiv.org/abs/2612.30109v1)
  <details><summary>📄 Abstract</summary>
  Generating physically plausible videos requires accurately modeling key transitions, such as contact, release, and separation, that govern subsequent motion. Failing to capture these dynamics yields visually realistic videos with broken physics. In image-to-video generation, this is particularly challenging because the initial image and text prompt offer only limited clues about when transitions occur and how motion unfolds. While training videos record these transitions, standard supervised fin...
  </details>

- **2026-12-18** — Kushal P. Singh, Twinkle Tripathy — [Finite-Time Distributed Circumnavigation with Bearing-Based Control under Limited Target Information](http://arxiv.org/abs/2612.30055v1)
  <details><summary>📄 Abstract</summary>
  In this paper, we study the circumnavigation of a stationary target by a heterogeneous group of $n$ unicycle agents that move at constant, possibly different, linear speeds and are steered only through their angular speeds. Only some agents, the leaders, can measure the range and bearing of the target; the followers can measure only the bearing and relative heading of one neighbour and receive a one-bit flag from it. We propose a continuous range-and-bearing guidance law for the leaders so that ...
  </details>

- **2026-12-18** — Saikiran Akkapaka, Elias Baumann, Bogdan Danciu et al. — [RIGI-1: Hill-Climbing Medicine](http://arxiv.org/abs/2612.30445v1)
  <details><summary>📄 Abstract</summary>
  We present RIGI-1, a 122B-parameter assistant for healthcare professionals that rivals frontier models. Across nine medical benchmarks, seven of them public, RIGI-1 scores 72.9 on average, up from 64.4 for its base model, Qwen3.5-122B, and within 1.4 points of GPT-6.1 Sol, the highest-scoring model in our evaluation. RIGI-1 has the highest mean score among the open-weight medical models we evaluate, including one several times its size. On MEDEC, NOHARM, AgentClinic and SCT-Public, it scores hig...
  </details>

- **2026-12-18** — Jana Grimm, Michael A. Hedderich, Barbara Plank — [Can Multi-Agent Systems Synthesize Knowledge through Discussions? Analyzing Argumentative Reasoning in Distributed Knowledge Settings](http://arxiv.org/abs/2612.30367v1)
  <details><summary>📄 Abstract</summary>
  Language model-based multi-agent systems (MAS) have recently demonstrated performance gains over single-agent systems on knowledge-intensive tasks. However, current evaluations mostly assess MAS in settings that do not require knowledge synthesis, as each agent has complete knowledge to solve a task. We aim to bridge the gap of knowledge synthesis evaluation by proposing communication games, where agents must distinguish and relate their individual knowledge. Our approach realizes communication ...
  </details>

- **2026-12-18** — Zecheng Zhu, Hongze Yu, Stephen James — [Factored Q-Chunking](http://arxiv.org/abs/2612.30343v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) from demonstrations can teach robots long-horizon manipulation skills despite sparse rewards. Q-chunking, a simple and effective recipe for this setting, has the policy output a short sequence (a chunk) of future actions and scores the whole chunk with one critic. However, it commits every joint of the robot to the same chunk, even though many robots combine parts that act on different time scales, such as a mobile base carrying two arms, or an arm carrying a dexterou...
  </details>

- **2026-12-18** — Yefei Chen, Yaxuan Li, Zhongyi Zhou et al. — [ForceWorld: A Force World Simulator with Visual and Force Feedback](http://arxiv.org/abs/2612.30334v1)
  <details><summary>📄 Abstract</summary>
  Many existing world models focus on predicting future visual observations conditioned on robot actions. In contact-rich manipulation, however, distinct physical outcomes can appear visually similar. In such cases, force signals can provide key information about how the robot interacts with its environment. Therefore, we present ForceWorld, an action-conditioned world simulator that provides visual and force feedback to support closed-loop rollouts and evaluation of force-aware policies. Built on...
  </details>

- **2026-12-18** — Kevin Yang, Kanpat Vesessook, Aaron Zhang — [Vision-Language Reward Models Confuse Near-Misses with Successes in Robot Manipulation](http://arxiv.org/abs/2612.30279v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) are increasingly used as reward models for robot manipulation, where they filter and rerank a policy's rollouts. They are typically evaluated on how well they separate successful rollouts from failed ones. Most failures in these evaluations are obvious, such as a dropped object, yet reward models are now often applied to policies that are already competent, where nearly every rollout ends close to success. To measure this setting, we find for each task in simulation...
  </details>

- **2026-12-18** — Yuanlin Duan, Wensen Mao, He Zhu — [Code as Policies via Geometry-Conditioned Branching and Evolution](http://arxiv.org/abs/2612.30258v1)
  <details><summary>📄 Abstract</summary>
  Synthesizing robot-control programs from language requires geometric information that object poses alone do not provide, including functional directions and interaction locations. We introduce LOGIC, a geometry-conditioned policy synthesis framework that maps task instructions to a search space structured around geometric hypotheses and task-relevant control parameters. For each hypothesis, an LLM constructs an execution plan, identifies the parameters needed to carry it out, and generates param...
  </details>

- **2026-12-18** — Martin Ciesielski-Listwan, Alyssia Jovellanos, Victoria Krakovna — [AutoHoney: Automating, Deploying, and Evaluating Scheming Honeypots Across Production Codebases](http://arxiv.org/abs/2612.30191v1)
  <details><summary>📄 Abstract</summary>
  LLMs are developing increasing capabilities in situational awareness, stealth and autonomy, approaching levels where they may be capable of scheming against their designers by covertly acting on misaligned goals (such as sabotaging oversight mechanisms while performing a refactoring task). We evaluate model propensity for scheming using honeypots -- realistic opportunities to pursue a misaligned goal. We present AutoHoney, an automated pipeline to generate, parameterize, and evaluate scheming ho...
  </details>

- **2026-12-18** — Hui Li, Xiaoming Wu, Yao Fu et al. — [RelVerify: Detecting VLA Execution Failures via Task-Critical Relational State Specifications](http://arxiv.org/abs/2612.30140v1)
  <details><summary>📄 Abstract</summary>
  VLA models typically output low-level actions without explicitly representing task progress or subtask completion. This makes it difficult for an external monitor to identify how far the task has progressed and whether the execution has deviated from the instruction. Existing failure detectors primarily produce failure signals or verdicts based on holistic video assessments or learned policy-execution signals, without maintaining an explicit task-progress state throughout execution. Our key obse...
  </details>

- **2026-12-18** — Haoyu Zhao, Xudong Wang, Feibo Duan et al. — [DexSkydive: Real-Time Computer-Use Agents Steer In-Hand Manipulation through a Curve Dynamics Model](http://arxiv.org/abs/2612.30130v1)
  <details><summary>📄 Abstract</summary>
  Real-time computer-use agents such as Skydive can operate any software through its GUI, but the GUIs of robots were not designed for them, least of all for dexterous manipulation. A dexterous hand appears as a list of separate joint sliders, so an agent has to spread a single hand pose over many drags and many time steps while the object in the hand keeps moving. We present DexSkydive, a framework that pairs a GUI built for computer-use agents with a model that makes complex manipulation real-ti...
  </details>

- **2026-12-18** — Yufei Zhu, Runyi Yu, Yinhuai Wang et al. — [InterHarness: Agentic Synthesis of Diverse Dexterous Humanoid Loco-Manipulation](http://arxiv.org/abs/2612.29980v1)
  <details><summary>📄 Abstract</summary>
  General-purpose humanoid loco-manipulation in human environments demands large-scale, diverse whole-body interaction data with dexterous hand-object contact. Teleoperation demands skilled operators, while motion capture or video retargeted to a robot imposes human contacts on a different body, leaving hands inside objects and feet sliding. We present InterHarness, a simulation harness where a coding agent synthesizes embodiment-native data without task demonstrations by writing programs over a g...
  </details>

- **2026-12-17** — Xu Zheng, FeiYu Wu, YiMing Dai et al. — [CapProof: Proof-Carrying Authorization for Stateful Tool-Using Agents](http://arxiv.org/abs/2612.28569v1)
  <details><summary>📄 Abstract</summary>
  Tool-using agents combine attacker-influenced context with credentials that can send messages, modify files, and invoke commands. We study authority laundering: the failure in which documents, tool outputs, memory, delegation, or metadata are treated as persistent, transferable, or replayable permission to cause side effects.   We present CapProof, an authorization layer for stateful agents that composes verifier-checked authority-transition evidence with consumable capability state. The agent a...
  </details>

- **2026-12-17** — Qingle Liu, Chunyu Liu, Wenyi Li et al. — [FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation](http://arxiv.org/abs/2612.29424v1)
  <details><summary>📄 Abstract</summary>
  Real-world video production requires an agent to close the entire loop: comprehend raw multimodal footage, plan cuts, invoke code or editing tools, and render a finished video. Existing benchmarks, however, isolate visual subtasks, short-clip diffusion edits, or text-only proxies. We introduce FrontierCutBench, an end-to-end benchmark of 225 real-world tasks across 9 categories spanning everyday post-production on short-to-long audiovisual footage alongside frontier Code2Video and programmatic c...
  </details>

- **2026-12-17** — Yude Liu, Xinbao Lu, Qiang Sun et al. — [A solution to Dar's conjecture](http://arxiv.org/abs/2612.29265v1)
  <details><summary>📄 Abstract</summary>
  We prove Dar's conjecture, which strengthens the classical Brunn--Minkowski inequality. In fact, we obtain a stronger form of the conjecture by aligning the centroids of the two convex bodies. This inequality admits a further refinement in terms of Laplace transforms. We also characterize all equality cases.
  </details>

- **2026-12-17** — Matteo Forasassi, Thomas Gärtner, Thomas Lukasiewicz et al. — [Logical Distillation of Transformer Encoders](http://arxiv.org/abs/2612.29214v1)
  <details><summary>📄 Abstract</summary>
  We present an algorithm that distills transformer encoders into logical formulas. Interpretable surrogates for transformers are important for safety and scientific knowledge discovery. Recent work extracts sparse latent features from transformer activations, but these features alone do not express how information is composed across a sequence. Building on theoretical connections between transformer expressivity and linear temporal logic (LTL), we introduce iterated temporal decision trees (ITDTs...
  </details>

- **2026-12-17** — Éloi Zablocki, Elias Ramzi, Ellington Kirby et al. — [Tail2Drive: A Collaborative Benchmark for Long-Tail Driving](http://arxiv.org/abs/2612.29206v1)
  <details><summary>📄 Abstract</summary>
  Driving policies now score close to a privileged expert on closed-loop benchmarks, yet these scores say little about how they handle rare situations. Such situations are countless, often safety-critical, and together form the long tail of driving, which no fixed set of scenarios built by one team can cover. We introduce Tail2Drive, a collaborative closed-loop benchmark of the long tail, designed to grow generation after generation. Its first generation spans 75 distinct rare situations in CARLA ...
  </details>

- **2026-12-17** — Junyuan Shang, Zhuangfei Hu, Yehan Yang et al. — [Gated Delta Hyper-Connections: Separating Residual Mixing from State Retention](http://arxiv.org/abs/2612.29156v1)
  <details><summary>📄 Abstract</summary>
  Hyper-Connections (HC) expand Transformer residual pathways into multiple streams, offering a scaling dimension beyond model depth and width. Manifold-Constrained Hyper-Connections (mHC) stabilize cross-stream mixing, but mixing alone does not control how much of the carried state is retained: under exact doubly stochastic mixing, the stream-average component is left unattenuated as layers add new outputs. Our measurements on trained models show that this component grows faster across depth than...
  </details>

- **2026-12-17** — Samuel Thio, David Tang, Gordon Forbes et al. — [Artificial intelligence assistant versus manual search of national and local clinical guidelines by doctors (Clinical Arena): randomised crossover study](http://arxiv.org/abs/2612.29127v1)
  <details><summary>📄 Abstract</summary>
  Objective: To evaluate the effect of an artificial intelligence (AI) assistant that retrieves national and local guidelines, compared with manual search of the same guidelines, on the speed, accuracy and safety of doctors' answers to clinical questions. Design: Randomised, counterbalanced crossover study using written clinical vignettes. Setting: Online, United Kingdom, August to November 2026. Participants: 156 practising doctors (60 general practitioners, 68 general practice trainees, 28 in ot...
  </details>

- **2026-12-17** — Tengteng Zhu, Can Liu, Feng Liang et al. — [FedHVLN: Bridging Heterogeneous Models for Federated Vision-Language Navigation](http://arxiv.org/abs/2612.28974v1)
  <details><summary>📄 Abstract</summary>
  Federated vision-language navigation (VLN) trains agents from private environments, but averaging native models requires matching parameter shapes. We introduce FedHVLN, which shares compatible language-side modules while retaining each client's navigator. Four stages train a human-instruction encoder and transformation, a federated Speaker that turns local route context into pseudo-instructions, a feature generator aligned with human features, and pseudo-instruction navigation. Clients upload o...
  </details>

- **2026-12-17** — Shihao Xu, Mingcong Zuo, Xinying Zhang et al. — [Omni-PsyBench: Benchmarking Counseling Competence of Text and Speech Language Models over Multi-Session Counseling](http://arxiv.org/abs/2612.28948v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly deployed for mental-health support. Most existing benchmarks, however, focus on single-session dialogues, static reconstructions, or text-only interactions, falling short of evaluating therapeutic continuity across a full course of care. We introduce Omni-PsyBench, a Chinese-language benchmark for evaluating both text and speech language models in simulated multi-session cognitive behavioral therapy (CBT). We simulated a client grounded in diverse pr...
  </details>

- **2026-12-17** — Nicholas Waltz, Robbie Coomber, Marcus Hof et al. — [UX-JEPA: Dense Features and World Modeling for Variable-Rate User Web Sessions](http://arxiv.org/abs/2612.28897v1)
  <details><summary>📄 Abstract</summary>
  Self-supervised visual encoders like DINOv3 and V-JEPA 2.1 produce strong semantic representations on natural images and video, yet are a poor fit for user session recordings of web interfaces, where semantic content is sparse against flat backgrounds and visual changes are aperiodic and driven by actions. This limits their downstream use in multimodal LLMs that have to reason over long web recordings to understand user experience (UX). We introduce UX-JEPA, a self-supervised visual encoder trai...
  </details>

- **2026-12-17** — Hengyi Wang, Leonard Bruns, Axel Barroso-Laguna et al. — [MoM: Metric World Mapping on Maps](http://arxiv.org/abs/2612.28885v1)
  <details><summary>📄 Abstract</summary>
  Large-scale localization and mapping with monocular SLAM inherently suffers from accumulated drift and scale ambiguity without loop closures, while localization against pre-built 3D maps is prohibitively expensive to scale. In this paper, we introduce MoM, a framework that leverages standard-definition 2D street maps as a universal geometric and metric prior to ground 3D reconstruction. At its core, it is a multi-view transformer that jointly predicts gravity-aligned metric 3D geometry and 3-DoF...
  </details>

- **2026-12-17** — Zhenyu Zhang, Zhichao Cao — [SieveTok: Stateless, Exact GPU Tokenization for Batch and Online Workloads](http://arxiv.org/abs/2612.28884v1)
  <details><summary>📄 Abstract</summary>
  Tokenization maps UTF-8 text to the token IDs consumed by LLM systems, from corpus pipelines to prefix-aware routers, token-indexed KV caches, and long-context prefill. Because routers and KV caches hash these IDs, a tokenizer must be bit-for-bit exact, sustain corpus-scale throughput, and encode megabyte prompts quickly. Existing tokenizers miss this triad: fast CPU engines saturate host memory channels, keep unbounded per-worker caches, and take milliseconds on megabyte prompts, while prior GP...
  </details>

- **2026-12-17** — Jingchuan Xiao, Xinyi Sui, Cihan Ruan — [Aligning and Folding: What Networks Do Before They Learn](http://arxiv.org/abs/2612.28867v1)
  <details><summary>📄 Abstract</summary>
  Architectures are usually organized by name, which hides an elementary question: what are the reusable pieces from which they are assembled? We answer that a network is an alternation of two processes. An align exposes patterns on arbitrary supports in comparable coordinates; a fold combines responses and may identify distinctions. Convolutional networks, transformers, and state-space mixers are sub-families of this single class: residual blocks, a pre-norm transformer block, and the mixer of Ma...
  </details>

- **2026-12-17** — Junbin Qiu, Yao Shu — [APEX: Accuracy Projection from Verifier-Labeled Experience for Offline RLVR](http://arxiv.org/abs/2612.28864v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning with verifiable rewards (RLVR) is often presented as online KL-regularized policy improvement, while practical offline pipelines cache responses and reuse verifier labels. After logging, the learner cannot explore beyond reference support, so those labels can only justify a reference-supported policy. Reward-weighted and rejection-sampling SFT convert verifier labels into imitation weights or filters, but they do not isolate the policy target induced by binary-verifier RLV...
  </details>

- **2026-12-17** — Ziwen Zhao, Haowei He, Shuangyong Song et al. — [Geometric Decomposition of Reasoning Logic in Latent Spaces](http://arxiv.org/abs/2612.28819v1)
  <details><summary>📄 Abstract</summary>
  Latent chain-of-thought (CoT) reasoning methods train LLMs to reason with continuous latent states, reducing language CoT tokens to a small fixed budget. However, many latent reasoning methods rely solely on outcome-rewarding objectives which mainly supervise whether the latent chain reaches an answer state while giving little guidance to the reasoning space itself. In this paper, we study latent reasoning from the perspective of global reasoning geometry. Based on compact singular value decompo...
  </details>

- **2026-12-17** — Haoyuan Chen, Shuo Liang, Hexin Wang et al. — [ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments](http://arxiv.org/abs/2612.28817v1)
  <details><summary>📄 Abstract</summary>
  How well can agents execute tasks from abstract goals through visual interaction in 3D environments? We introduce ARC-AGI-3D, a physics-based benchmark spanning 12 scenes, five domains, and 48 tasks (L1-L4) along two complementary axes: two levels of instruction abstraction and two levels of robot control. Each task pairs a standard and an abstract prompt under matched starts and predicates (96 variants), probing rule discovery, planning, memory, and emergencies. Along the control axis, the High...
  </details>

- **2026-12-17** — Xujun Che, Xiuxia Du, Depeng Xu — [A Foundation Model for Small-Molecule Annotation from Tandem Mass Spectra](http://arxiv.org/abs/2612.28738v1)
  <details><summary>📄 Abstract</summary>
  Tandem mass spectrometry (MS/MS) is the main route to small-molecule identification in untargeted studies, yet most spectra remain unannotated, and each step of annotation (spectral library search, molecular formula, structure retrieval, structure generation and spectrum prediction) relies on a separate model. Here we present MS2FM, a foundation model that writes a spectrum, its molecular formula, a molecular fingerprint and the molecular structure as aligned tracks of one token sequence. A sing...
  </details>

- **2026-12-17** — Aradhye Agarwal — [Duplex-Qwen3-4B: A Full-Duplex Language Model That Listens While It Speaks](http://arxiv.org/abs/2612.28729v1)
  <details><summary>📄 Abstract</summary>
  Spoken conversation is not a sequence of turns. People start before the other has finished, stop when they are interrupted, say "mm-hmm" without taking the floor, and wait through a pause when a sentence is unfinished. We present Duplex-Qwen3-4B, a full-duplex language model built from Qwen3-4B-Instruct-2507 that runs on an 80 ms clock. In every frame it reads one token from the other side, whose words arrive as they are heard, and writes one of its own, either a word piece or silence. A factore...
  </details>

- **2026-12-17** — Mengyang Li, Shengmin Song, Youquan Liu et al. — [RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments](http://arxiv.org/abs/2612.28726v1)
  <details><summary>📄 Abstract</summary>
  Navigating among people requires reaching goals, avoiding pedestrians, and obeying spatial rules, yet arrival rates capture only the first. We introduce RAC-Nav (Reach, Avoid, Comply), combining a closed-loop benchmark (RAC-NavBench) with a real-time safety harness (RAC-Harness). RAC-NavBench spans 32 indoor, outdoor, and transitional scenes (1,701,012 m$^2$), 269 routes (15.8 km), and 1,614 PointGoal and vision-and-language navigation (VLN) episodes across three nested crowd loads. Evaluating 2...
  </details>

- **2026-12-17** — Nuo Chen, Qian Wang, Bingsheng He et al. — [Estimand-Aligned Natural-Language Hypothesis Discovery: Probing What the ML Community Recognizes as a Contribution](http://arxiv.org/abs/2612.28704v1)
  <details><summary>📄 Abstract</summary>
  Natural-language hypothesis discovery can reveal interpretable patterns in text, but the statistical objectives used to select them may not align with the population claims researchers seek to investigate. We introduce estimand-aligned natural-language hypothesis discovery, a framework in which a declared research design guides candidate evaluation and selection. Document-level measurements make predicates testable, and effect estimates with uncertainty quantify their support under the specified...
  </details>

- **2026-12-17** — Ralph Peeters, Aaron Steiner, Christian Bizer — [Agentic Data Integration: Towards Understanding Agent-generated Code](http://arxiv.org/abs/2612.28639v1)
  <details><summary>📄 Abstract</summary>
  Coding agents such as Claude Code can implement end-to-end data integration pipelines and optimize them for specific data use cases. Our experiments with MaDI-Bench showed that agent-generated pipelines often outperform pipelines designed by human data engineers. But the performance of agent-generated pipelines comes at the cost of explainability: For a single use case in our experiments, an agent produced around 900 lines of code across dozens of files, often implementing use-case-specific vari...
  </details>

- **2026-12-17** — Ella Zarandi, Rishant Sharma, Alireza Orouji et al. — [A Benchmarking and Evaluation Framework for Measuring the Performance of Large Language Models in Open-Ended Medical Question Answering](http://arxiv.org/abs/2612.28533v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in large language models (LLMs) have generated significant interest in their application to medical question answering (QA), particularly for open-ended, patient-facing scenarios. However, existing evaluation approaches for medical QA often rely on narrow benchmark datasets and limited automatic metrics that fail to assess critical aspects of model responses, including reasoning quality, factual correctness, and uncertainty. This paper presents a comprehensive benchmarking and ev...
  </details>

- **2026-12-17** — Yan Huang, Linqing Zhong, Yang Zhao et al. — [EgoCraft: A Recipe for Turning Human Experience into Robot Skills](http://arxiv.org/abs/2612.29351v1)
  <details><summary>📄 Abstract</summary>
  Egocentric human videos capture everyday manipulation at scale, providing diverse interactions and environmental contexts for robot policy learning. However, unlike robot teleoperation data, they lack reliable action labels and differ in visual perspective and end-effector kinematics. Hence, careful design is required to harness the full potential of egocentric data. In this work, we investigate how to comprehensively incorporate egocentric data to effectively transfer human experience into robo...
  </details>

- **2026-12-17** — Hao Chen, Guodong Lv, Kewei Zhang et al. — [SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation](http://arxiv.org/abs/2612.29342v1)
  <details><summary>📄 Abstract</summary>
  While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution. Yet recent WAMs rely on multi-billion-parameter pretrained video or vision-language backbones, incurring heavy inference latency that hinders high-frequency closed-loop control on consumer GPUs. To find the most efficient form of a WAM, we present SwiftWAM (and its low-latency asynchronous variant SwiftWAM-Async), a minimal latent flow-ma...
  </details>

- **2026-12-17** — Yixiang Tang, Qi Hao, Pengyang Wang — [DiffContext: Learning Adaptive Budgets for Risk-Controlled Context Compression](http://arxiv.org/abs/2612.28907v1)
  <details><summary>📄 Abstract</summary>
  Context compression can reduce language model inference costs, but a fixed retention budget may discard essential evidence in one input while retaining redundant passages in another. We introduce Differentiated Context Compression (DiffContext), a controller that selects a budget for each input while keeping the compressor and task model frozen. We define harm as a drop in task utility beyond a specified tolerance relative to full-context inference. DiffContext uses offline task feedback to esti...
  </details>

- **2026-12-17** — Zidong Wang, Bolun Wang, Zile Wang et al. — [Native-RUA: Learning to Use Robots Beyond Action Policies](http://arxiv.org/abs/2612.28879v1)
  <details><summary>📄 Abstract</summary>
  Robot manipulation requires precise motion and the ability to revise a plan when the scene changes or a motion fails. Vision-language-action (VLA) and world-action models (WAMs) learn short-horizon actions. Robot-use agents extend pretrained vision-language models (VLMs) to multi-turn control, often delegating perception and grasping to external modules or producing step-level actions with limited access to calibrated 3D geometry. We present \textbf{Native-RUA}, an open-weight VLM post-trained t...
  </details>

- **2026-12-17** — Paul Bittorf, Fatemeh Chahsouri, Mitja Funk et al. — [Polarization-controlled transverse electron scattering in optical near fields](http://arxiv.org/abs/2612.28810v1)
  <details><summary>📄 Abstract</summary>
  Optically driven near-field interactions offer a unique opportunity to manipulate free-electron matter waves in space and time. Here, we demonstrate polarization-controlled transverse electron scattering mediated by plasmonic near fields in an ultrafast scanning electron microscope. By coupling 10 keV electron pulses focused to approximately 35 nm to the optically driven near field of a silver nanowire, we observe a pronounced redistribution of electrons in transverse momentum space, characteriz...
  </details>

- **2026-12-17** — Nilay Kushawaha, Carlo Alessi, Satvik Sharma et al. — [SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation](http://arxiv.org/abs/2612.28667v1)
  <details><summary>📄 Abstract</summary>
  Control and manipulation with soft robots remain challenging because their complex deformations are difficult to model, and mechanically transparent proprioceptive sensors are difficult to integrate. To address these challenges, we intro- duce SOFT-VLA, a compact multimodal policy that predicts sequences of pneumatic pressure changes from visual obser- vations, task-specific goals, and previous pressure commands. The framework requires no proprioceptive feedback, physical markers, embedded senso...
  </details>

- **2026-12-17** — Shubham Patle, Muhammad Zaigham Zaheer, Salman Khan — [HierGeo: Place-Aware Image-Text Retrieval for Earth Observation](http://arxiv.org/abs/2612.29418v1)
  <details><summary>📄 Abstract</summary>
  Earth observation (EO) vision-language models have grown in popularity, yet two limitations remain. First, existing EO training data relies on short category labels or generic captions that describe a typical scene of a category and rarely state where an image was taken. This limits performance on queries beyond coarse scene categories. Second, existing EO vision-language models rank images by overall image-text similarity, which often overlooks the place named in a query. They struggle with que...
  </details>

- **2026-12-17** — Akshat Valse, Mahdi Samani, Ali Jannesari — [Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving](http://arxiv.org/abs/2612.29390v1)
  <details><summary>📄 Abstract</summary>
  Multi-turn LLM agents resend growing contexts each turn, relying on GPU prefix caches to bypass redundant prefill. Above an engine's cache-disabled (all-miss) throughput, steady-state service requires high KV-cache hit rates. On SGLang and vLLM under FCFS scheduling above this rate, a 1-minute surge of 200 sessions triggered persistent KV-cache thrashing almost devoid of hits to run end (30/30 initial 7B/8B runs; 8/8 on a 48 GB A40), multiplying median session latency by at least $20.8$-$35.4\ti...
  </details>

- **2026-12-17** — Franz Gerhold, Lukas J. Fiderer — [The Thermodynamic Value of Prediction with Quantum Memory](http://arxiv.org/abs/2612.29371v1)
  <details><summary>📄 Abstract</summary>
  The second law of thermodynamics links a classical agent's predictive information to its ability to extract work. To investigate this connection in the quantum regime, we model the agent as a transducer that sequentially processes correlated quantum systems and can retain quantum information in memory. For transducers that thermalize their outputs, we show that, in units of $k_{\mathrm{B}}T$, the gain in mean work value over optimal memoryless processing equals the quantum predictive information...
  </details>

- **2026-12-17** — Sambal Shikhar, Lee Ming Xiang, Zhaksylyk Kabashev et al. — [Expert-Reviewed Benchmark and Domain-Specialized LLM for Subsurface Well-Log Interpretation](http://arxiv.org/abs/2612.29327v1)
  <details><summary>📄 Abstract</summary>
  Well-log interpretation requires reasoning over long, multivariate, depth-indexed measurements. The oil and gas industry relies on it to identify hydrocarbon-bearing zones, estimate reserves, and plan well completions. Although large language models (LLMs) could accelerate this process, how well they handle it is largely unknown. We introduce WellLogBench, the first expert-reviewed benchmark for this task, built with over 1,000 hours of expert review: 1,075 validated QA pairs across six petrophy...
  </details>

- **2026-12-17** — Benjamin Cookson, Jakob de Raaij, Max Dupré la Tour et al. — [Balanced Fair Division](http://arxiv.org/abs/2612.29275v1)
  <details><summary>📄 Abstract</summary>
  We study balanced allocations of indivisible items among agents with arbitrary valuations over bundles. An allocation is balanced if the numbers of items received by any two agents differ by at most one. It is envy-free up to one good and one chore (EF[1,1]) if envy between any two agents can be eliminated by removing at most one item from the envied agent's bundle and at most one from the envious agent's bundle. For monotone valuations (pure goods or pure chores), this is the usual envy-freenes...
  </details>

- **2026-12-17** — Hao Liang, Shangyue Jia, Xu Shen et al. — [Muguet: Precise Audio Editing - Change What You Want, Preserve the Rest](http://arxiv.org/abs/2612.29252v1)
  <details><summary>📄 Abstract</summary>
  A key challenge in audio editing is to accurately follow natural-language instructions while preserving the content and acoustic attributes of non-target audio. To address this challenge, we propose Muguet, an audio editing system that combines supervised fine-tuning with reinforcement learning guided by fine-grained rubrics. In the ICASSP 2027 Audio Editing Challenge, Muguet achieves an exact match rate of 21.13%, ranking second in the single-model track. Demos are available at https://muguet-a...
  </details>

- **2026-12-17** — Shovon Paul, Xiali Hei — [Training Recipes Leak Through Behavioral Fingerprints in Text-to-Image Diffusion Models](http://arxiv.org/abs/2612.29242v1)
  <details><summary>📄 Abstract</summary>
  A deployed text-to-image diffusion model exposes generated images while keeping its fine-tuning procedure hidden. Training choices such as LoRA rank and scaling, learning rate, batch size, and training steps therefore appear inaccessible to a black-box user. We show that generated images can nevertheless reveal these choices. We present the first systematic study of whether fine-tuning hyperparameters of text-to-image diffusion models can be inferred from generated images alone. Given only black...
  </details>

- **2026-12-17** — Mazen Hamid, Jeremy Kedziora — [Learning to Bargain Through an Allocation-Sensitive Value Bridge](http://arxiv.org/abs/2612.29219v1)
  <details><summary>📄 Abstract</summary>
  Learning to bargain within a larger sequential decision problem requires agents to identify which exchanges to make and which proposals others will accept. When the value of an exchange is endogenous to the surrounding task, agents face sparse and high variance reward signals during bargaining. We introduce a hierarchical reinforcement-learning framework that addresses this by learning an allocation-sensitive value bridge that provides immediate post-bargaining feedback without prescribing agent...
  </details>

- **2026-12-17** — Stefan Pietrusky — [MIRA-MINT: A German Benchmark for Generating and Checking STEM Teaching Material with Language Models](http://arxiv.org/abs/2612.29149v1)
  <details><summary>📄 Abstract</summary>
  Language models are increasingly used to create and revise teaching material, and it is often claimed in general terms that AI makes mistakes. How often it does, however, depends on the model and its configuration, and the quality of the resulting material is rarely measured systematically, especially in German. This paper presents MIRA-MINT, an open benchmark of 280 reviewed items for mathematics, physics, chemistry and biology in grades 7 to 10. Five task types cover creating learning tasks, e...
  </details>

- **2026-12-17** — George Y. Liu — [Screening Integrals and the Irregular BPZ-KZ Correspondence in Type $A_{n-1}$](http://arxiv.org/abs/2612.29119v1)
  <details><summary>📄 Abstract</summary>
  We study the $A_{n-1}$ irregular rank $r$ BPZ-KZ correspondence through Gauss-Manin system of screeing integrals with one screening per simple root. On one side, we derive a $W_n$ BPZ equation using the quantum Miura transformation. Then we show that the Gauss-Manin periods span a subspace of the solution space to the BPZ equation. From the other side we identify the formal confluent limit of the normalized dual KZ module modulo its kernel with the GM module over a certain field algebraic extens...
  </details>

- **2026-12-17** — Paolo Lorenzoni, Stanislav Opanasenko, Raffaele Vitolo — [Hamiltonian operators of the first and higher orders: compatibility and reciprocal invariance](http://arxiv.org/abs/2612.29030v1)
  <details><summary>📄 Abstract</summary>
  We study the compatibility of a first-order Hamiltonian operator of Ferapontov type with a homogeneous Hamiltonian operator of order two or three in Doyle--Potëmin form. We first prove that the variational Schouten bracket of weakly nonlocal bivectors transforms as a trivector under Miura-reciprocal transformations, and we show that a reciprocal transformation maps an operator of Ferapontov type into an operator of the same type when its density is conserved by the flows of the tails. As a conse...
  </details>

- **2026-12-17** — Chaofan Pan, Yonghao Li, Xin Yang — [What Does Logit Distillation Preserve in Pre-Trained Class-Incremental Learning?](http://arxiv.org/abs/2612.29026v1)
  <details><summary>📄 Abstract</summary>
  Stored-logit replay mitigates forgetting in class-incremental learning by caching earlier outputs of the model and regressing to them during later training. With a fixed classification head, however, every saved example also carries outputs for classes that had no positive training examples at the time of storage. Discarding those coordinates and distilling only over classes already observed appears to be a harmless simplification. We investigate what these omitted constraints preserve and show ...
  </details>

- **2026-12-17** — Peibo Song, Xiaotian Xue, Jinshuo Zhang et al. — [Structure as State, Not Skip: Bridging Semantic Representation and Structural Detail for 3D Medical Image Segmentation](http://arxiv.org/abs/2612.28922v1)
  <details><summary>📄 Abstract</summary>
  Transformer-based architectures have become widespread in 3D medical image segmentation, yet their gains over strong convolutional baselines remain limited. We trace this mismatch to a representation-structure dilemma: skip connections preserve structure but let information bypass the Transformer; removing them makes the Transformer indispensable but weakens structural detail. The dilemma stems from conflating a task requirement with a U-Net design choice: structure must be preserved, but it nee...
  </details>

- **2026-12-17** — Eleni A. Dimitriadou, Michail N. Giannakos — [Evaluating the Potential of Small Language Models to Support Mathematics Education](http://arxiv.org/abs/2612.28878v1)
  <details><summary>📄 Abstract</summary>
  Small Language Models (SLMs) offer opportunities for resource-efficient AI applications in education, yet their capacity to support pedagogically meaningful tasks remains underexplored. Grounded in formative feedback and conceptual change theories, this study evaluates three SLMs in mathematical problem solving and explaining students' misconceptions. Using parameter-efficient fine-tuning, we assessed model performance on 1,319 mathematical problems and conducted a blinded evaluation in which 30...
  </details>

- **2026-12-17** — Yuki Oda, Kiyoshi Izumi — [Undated but Datable: Masked Bond-Market News and the Limits of LLM Backtests](http://arxiv.org/abs/2612.28838v1)
  <details><summary>📄 Abstract</summary>
  A common way to limit look-ahead bias in financial news backtests is to remove explicit dates, but even with dates removed, Claude Opus 5.5 predicts the 20-day direction of the 10-year Japanese government bond yield with 77.2% balanced accuracy on 300 market commentaries. To see which articles account for this score, we ask the same model in a separate request to estimate when each masked article was published. For Claude Opus 5.5, balanced accuracy is 81.2% on articles it places in the correct ...
  </details>

- **2026-12-17** — Wenchen Luo, Muaath Abdulwahab — [Landau-level mixing and Pfaffian pairing in multicomponent quantum wells](http://arxiv.org/abs/2612.28811v1)
  <details><summary>📄 Abstract</summary>
  We extend the combined screening and perturbation treatment of Landau-level mixing (LLM) to multicomponent quantum wells. Screening is formulated as a tensor in component and subband transition space, and the resulting one-loop Hamiltonian retains the component dependence of the effective two- and three-body interactions. We apply this framework to the competition between Halperin 331 and Pfaffian states. In a two-component model of an experimentally studied wide GaAs quantum well, LLM shifts th...
  </details>

- **2026-12-17** — Qinglin Zeng, Jusheng Zhang, Luozhang Xu et al. — [Lossless but Meaningless: A Diagnostic for Latent Communication in Multi-Agent LLMs](http://arxiv.org/abs/2612.28783v1)
  <details><summary>📄 Abstract</summary>
  A growing line of work lets large language model (LLM) agents communicate through latent signals such as KV-caches, hidden states, embeddings, or fused caches, rather than text, reporting large speedups and accuracy gains over text-based multi-agent systems (MAS) and single agents. The case rests on a "lossless" intuition: passing continuous state preserves information that text serialization discards, so it should escape the information bottleneck of language. We ask whether, under matched conf...
  </details>

- **2026-12-17** — Hongjun Xu, Jiaxin Bai — [MosaicPFN: Behavioral Operator Tables for Agent World Modeling](http://arxiv.org/abs/2612.28765v1)
  <details><summary>📄 Abstract</summary>
  Interactive agents need environment models that predict how actions change a partially observed world, infer the rule governing each object, and reuse those rules in new layouts. A program can explain interactions in one layout without separating each object's rule from its connections to other objects. When states, inputs, and outputs are finite, we can express the local rule as an equivalent lookup table indexed by the object's current state and input. Inferring the rule then amounts to predic...
  </details>

- **2026-12-17** — Kilichbek Haydarov, Xuhui Liu, Yuqian Fu et al. — [Brain-Guided Personalized Calibration for EEG-to-Image Retrieval Beyond Encoder Adaptation](http://arxiv.org/abs/2612.28754v1)
  <details><summary>📄 Abstract</summary>
  EEG-to-image retrieval encoders generalise poorly to unseen subjects, which motivates calibrating the encoder to each new subject, the user, with labelled recordings or unlabelled test-time adaptation. We show that such calibration leaves a systematic retrieval bias, as the user's predictions remain concentrated on a small set of gallery images, known as hubs. These hubs are partly specific to the user and stable across recording sessions. The bias they cause persists after fine-tuning, and aver...
  </details>

- **2026-12-17** — Jörg Frochte — [What Should Students of Machine Learning Still Learn?](http://arxiv.org/abs/2612.28743v1)
  <details><summary>📄 Abstract</summary>
  Introductory courses in machine learning were designed for a time in which students applied, and in part implemented, methods themselves. Since 2025, AI agents can carry out this work on their own. We argue that understanding stays, producing shrinks and judging grows, where judging comprises setting the goal of an analysis, checking its result and answering for it. To see where courses start from, we carried out a census of 224 introductory modules on machine learning and artificial intelligenc...
  </details>

- **2026-12-17** — Yitao Xu, Sabine Süsstrunk, Tong Zhang — [Where Do Spatial Answers Come From? Tracing Utility Across the Visual Scene](http://arxiv.org/abs/2612.28669v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) have made rapid progress on video-based spatial reasoning. However, it remains unclear which visual features these models rely on to generate their answers. Attention maps and representation probes reveal where a model attends and what information it encodes, but do not by themselves establish which feature directions a particular answer depends on. We introduce Utility Probe (U-probe), a training-free method that identifies an answer-conditioned feature subspace, t...
  </details>

- **2026-12-17** — Niklas Dieckow, Pierre-Alexandre Murena — [Budget-Aware State Criticality via Optimal Interventions under Decaying Agency](http://arxiv.org/abs/2612.28610v1)
  <details><summary>📄 Abstract</summary>
  In reinforcement learning, critical states are situations where the chosen action has a disproportionately large impact on the final outcome. Identifying such critical states is a fundamental challenge, with applications in explainability, credit assignment, and human oversight of autonomous agents. We present CODA (Criticality via Optimal Interventions under Decaying Agency), a framework in which an agent can intervene by overriding the action of a fallback policy, but each intervention can mak...
  </details>

- **2026-12-17** — Dongxuan Ge, Longlong Lin — [BiLCS: Dual-View Cut Learning with Bipartite-aware Local Conductance for Attributed Bipartite Community Search (Full Paper)](http://arxiv.org/abs/2612.28501v1)
  <details><summary>📄 Abstract</summary>
  Attributed bipartite community search aims to retrieve a cohesive subgraph containing a user-specified query node while preserving attribute similarity and cross-type structural cohesiveness. Existing rule-based methods rely on predefined relevance or cohesiveness criteria, limiting their flexibility across queries. Learning-based methods improve representation capacity, but most target unipartite graphs and require transforming the bipartite structure into a unipartite graph, weakening cross-ty...
  </details>

- **2026-12-17** — Merijn Moody, Hak Hyun Kim, Hatem Elshatlawy et al. — [LOKI: Debate Network Safety via Local Kernels](http://arxiv.org/abs/2612.28226v1)
  <details><summary>📄 Abstract</summary>
  Recent incidents, such as the Hugging Face incident, have illustrated the importance of mechanistic insight into the collective dynamics of LLM swarms and the safety of multi-agent LLM protocols. We consider an adversarial multi-agent debate setup and show that the dynamics of this system is well approximated by an interpretable local kernel that approximates an agent's decision based on four variables: the question, the agent's own answer, its number of neighbours and how many of them hold the ...
  </details>

- **2026-12-17** — Othman Sbai — [PeekTok: Pre-Encoder Nested Tokenization for High-Resolution Transformers](http://arxiv.org/abs/2612.28346v1)
  <details><summary>📄 Abstract</summary>
  Uniform patch grids drive high-resolution Transformers into prefill speed and memory walls. Existing token reducers either prune too late (running dense layers first, stalling batching, and dropping multi-turn context) or split too blind (blurring small targets, chasing texture, or running sequential crops). We introduce PeekTok, a pre-encoder nested tokenizer that separates where to look from how to spend tokens, packing mixed-scale square tiles into static batches. Avoiding the empty-sibling t...
  </details>

- **2026-12-17** — Xinyu Yang, Qinghua Lin, Xin Liu — [Teach What the Student Can Execute: Executable Privileged Distillation for Multi-Turn Whole-Slide Agents](http://arxiv.org/abs/2612.28253v1)
  <details><summary>📄 Abstract</summary>
  Whole-slide diagnosis is a long-horizon, partially observable decision process: the reader decides where to look and at which magnification, what each field shows, and what to report. On-policy distillation (OPD) from a privileged teacher that sees lesion annotations gives dense per-turn supervision, but many of its targets cannot be executed by the student: the teacher points to lesions that the student cannot yet recognize, answers from views that the student never observes, and reports labels...
  </details>

- **2026-12-17** — Zinan Liu, Soumyaratna Debnath, Zhaolin Men et al. — [Spike-guided Distillation Enables Energy-Efficient Multimodal Reasoning](http://arxiv.org/abs/2612.28168v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence has achieved remarkable progress in multimodal understanding through large Vision-Language Models (VLMs), which map visual and linguistic concepts into shared, continuous semantic spaces. However, the immense computational cost of the dense, synchronous matrix multiplications underlying these models fundamentally restricts their deployment in real-time, resource-constrained environments. By contrast, biological nervous systems process complex sensory streams with exceptio...
  </details>

- **2026-12-17** — Daehwa Kim, Yolanda X. Zhu, Shuangyu Xie et al. — [Acoustic-Video Perception for Robot Manipulation with Occluded Contact Dynamics](http://arxiv.org/abs/2612.28126v1)
  <details><summary>📄 Abstract</summary>
  Almost all manipulation tasks involve occluded contact dynamics: it is inherently difficult to visually observe detailed surface contacts as they are created and changed. Consider grasping, assembly, or pushing -- even a planar task like "Push T" hides the contact between object and surface. In some cases, occluded contact generates perceptible vibroacoustic sound through friction and provides useful contact information. In this paper, we explore how a low-cost "acoustic camera" can perceive occ...
  </details>

- **2026-12-17** — Kai Hu, Ruying Zhu — [Semantic-Guided Local-Global Multi-Instance Fusion for Label-Efficient 3D Chest CT Diagnosis](http://arxiv.org/abs/2612.28089v1)
  <details><summary>📄 Abstract</summary>
  Label-efficient diagnosis from 3D volumetric chest CT remains challenging under scarce patient-level annotations, particularly for multi-label abnormality screening. Purely visual multiple instance learning (MIL) methods overfit when labeled scans are limited, while existing vision-language model (VLM) adapters pool whole-slice [CLS] embeddings and blur small focal lesions. We propose Local-Global Concept MIL, a fixed medical text prior-guided local-global visual feature fusion framework built u...
  </details>

- **2026-12-17** — Junhao Zhuo, Yuchen Yan, Luhao Zhu et al. — [Ageval: Composable and Durable Framework for Evaluating Long-Running Agents](http://arxiv.org/abs/2612.28044v1)
  <details><summary>📄 Abstract</summary>
  As single-task agent runtimes stretch over hours, evaluation frameworks must support comparisons across models, harnesses, and environments under fixed tasks and grading criteria while persisting execution state to handle interruptions and enable process reuse. However, existing frameworks often couple interaction control flow to a specific harness or execution backend and retain only task-level outcomes, lacking synchronized persistence of interaction history and environment state. We propose a...
  </details>

- **2026-12-17** — Guhan Chen, Zixiong Yu, Bohan Li et al. — [The Matched-Outcome Paradox: Minimax Topologies for Credit Assignment in Verifiable RL](http://arxiv.org/abs/2612.28033v1)
  <details><summary>📄 Abstract</summary>
  In reinforcement learning with verifiable rewards, a pool of training tasks is often judged by the statistics of its correctness outcomes. We show that the success rate, the reward variance, and the fraction of sampled groups with mixed outcomes do not determine how fast policy gradient learns. In a selector model, a task of order $h$ consists of $h$ primitives, each requiring a choice among $d$ candidates; it succeeds with certainty when all choices are correct and otherwise succeeds by chance ...
  </details>

- **2026-12-17** — Difan Tan, Hua Wang, Changlin Wan et al. — [Harvest Early, Cool Late: Thermal-Aware LLM Co-Serving for Tool-Calling Agents on Fanless Devices](http://arxiv.org/abs/2612.28004v1)
  <details><summary>📄 Abstract</summary>
  Personal AI environments increasingly co-serve interactive tool-calling agents and deferrable background tasks on a shared local large language model (LLM) engine, making external tool waits natural windows for background backfilling. In a characterization trace on a fanless laptop, continuous backfilling inflates foreground post-tool time-to-first-token (TTFT) by 41.5%, with 72% occurring after GPU handoff due to thermal clock throttling. Although brief GPU idling restores prefill speed, resume...
  </details>

- **2026-12-17** — Zehan Qi, Xiaoyu Fan, Wei Xu — [Decoupling Medical LLM Reasoning with AgentTool Reinforcement Learning](http://arxiv.org/abs/2612.27998v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have achieved strong performance on medical question answering, yet single-number accuracy obscures where they fail. We introduce a diagnostic framework that decomposes static medical QA into three complementary, operationally measured abilities: Knowledge, recognition of question-relevant facts; Recall, spontaneous retrieval of those facts; and Inference, answering when relevant knowledge is provided. We instantiate this framework on MedQA, MedMCQA, and MMLU-Med. Ac...
  </details>

- **2026-12-17** — Jingjing Qiu, Yi-Chi Liao, Christian Holz — [Human-LLM Co-Optimization of Graph-Structured Prompts for Generative Design](http://arxiv.org/abs/2612.27835v1)
  <details><summary>📄 Abstract</summary>
  Prompts are the primary interface to steer generative models, yet crafting effective ones is difficult, especially for complex tasks like webpage design or creative writing that involve multiple interdependent components. Structured prompts decompose such tasks into modular sub-prompts, offering finer control and higher interpretability. Among different structures, Graph-of-Thoughts (GoT) represents prompts as graphs of interconnected sub-goals, but creating and refining GoTs is labor-intensive ...
  </details>

- **2026-12-17** — Xuyou Yang, Immanuel Koh — [CircuPlan: Circulation-First Language-to-Building Generation for Multi-Storey Public Architecture](http://arxiv.org/abs/2612.27786v1)
  <details><summary>📄 Abstract</summary>
  Floor-plan generation in architecture has focused largely on single-storey houses and apartments. Language-driven generators built for robot navigation have extended it to multi-storey public buildings, yet a route a robot can traverse is not necessarily one that occupants would accept. Patients may have to pass through a staff restroom to reach a consultation room, and stairwells can be too small for their flights and landings. We present CircuPlan, a language-driven method that plans room acce...
  </details>

- **2026-12-17** — Prathap Selvakumar — [Touch to Trust: Checking Vision-Language Claims by Touch Before Acting in Glovebox Waste Sorting](http://arxiv.org/abs/2612.27750v1)
  <details><summary>📄 Abstract</summary>
  A vision-language model (VLM) can name a container from a photo. It cannot see how heavy the container is, and behind an opaque or metal wall it cannot see what is inside. In a nuclear glovebox, a wrong guess can send free liquid to a solid-waste drum or crush a fragile container. We built a robot that treats each VLM statement as a claim to check. It tests the claim with cheap physical probes and hands the container to a human operator when it is still unsure. One particle belief over container...
  </details>

- **2026-12-17** — Reuben Dunn, Labinot Polisi, Zhentian Qian et al. — [Stem Fission: Source Separation Using Pre-learned Embeddings](http://arxiv.org/abs/2612.27694v1)
  <details><summary>📄 Abstract</summary>
  Music source separation is conventionally formulated as a purely supervised learning problem, where models train on mixtures paired with ground-truth isolated stems. However, high-quality multitrack recordings with separated stems are scarce compared to the vast corpora of mixed audio available for self-supervised representation learning. We introduce Stem Fission, a music source separation architecture that conditions a separator on features extracted from a self-supervised music foundation mod...
  </details>

- **2026-12-17** — Pinlin Xu, Suhas Kotha, Kaiyue Wen et al. — [MARINER: Measuring and Modeling Repetition Harm for Multi-Epoch Data Mixing](http://arxiv.org/abs/2612.28402v1)
  <details><summary>📄 Abstract</summary>
  Pretraining a language model requires choosing a data mixture: a set of weights that determine how much to train on each of many sources. Upweighting small, high-quality sources relative to their natural proportions is often beneficial, but excessive upweighting results in repetition that makes the model overfit. Regression-based data mixing trains small proxy runs on different mixtures, fits a data-mixing model that predicts loss from the mixture weights, and proposes the mixture with the lowes...
  </details>

- **2026-12-17** — Wenhui Huang, Tianyu Li, Yuman Gao et al. — [GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?](http://arxiv.org/abs/2612.28344v1)
  <details><summary>📄 Abstract</summary>
  Recent work has shown that robot-use agents (RUA) can develop policies for gripper-based manipulation through online exploration and recursive self-improvement (RSI). Yet it remains unclear how far RUA can reach in dexterous manipulation across embodiments. A central challenge is that coordinating multiple fingers for stable manipulation requires physical knowledge of each dexterous hand, which varies across embodiments, and inference of contact states that vision alone cannot reliably reveal. T...
  </details>

- **2026-12-17** — Jindou Jia, Tuo An, Kuangji Zuo et al. — [SuperServo: How Can Precise System 0 Empower System 2 for Robotics?](http://arxiv.org/abs/2612.28275v1)
  <details><summary>📄 Abstract</summary>
  A foundation model such as Skydive (System 2) can plan robot actions from visual feedback without a separately trained visuomotor policy (System 1). What the model sees next depends on how accurately the low-level controller (System 0) executes its plan. Here we introduce SuperServo, which combines smooth trajectory planning with precise control to execute the decisions of a foundation model. The model plans a sequence of three-dimensional waypoints and can revise them as the scene changes. Betw...
  </details>

- **2026-12-17** — Jingchen Nie, Ningyue Wang, Rongjin Zheng et al. — [Act, Observe, Evolve: Dynamics-Grounded Real2Sim2Real for Adaptive Deformable Manipulation](http://arxiv.org/abs/2612.28265v1)
  <details><summary>📄 Abstract</summary>
  How can robots learn to manipulate complex deformable objects through scalable physical experimentation? Real-world trials are costly and difficult to reproduce, while simulation requires accurate predictions of object responses to new actions.   Our key insight is that object dynamics connects physical world modeling and manipulation policy learning. We introduce Act, Observe, Evolve (AOE), a dynamics-grounded Real2Sim2Real framework that enables AI agents to conduct physical experiments across...
  </details>

- **2026-12-17** — Jianli Sun, Yonglin Tian — [Ego2Robot: Generating Object-Centric Robot Demonstrations from Egocentric Videos with Astra](http://arxiv.org/abs/2612.28251v1)
  <details><summary>📄 Abstract</summary>
  Converting monocular human videos into robot demonstrations remains fragile: direct hand-retargeting breaks under camera shake, contact occlusion, and human-to-robot morphology mismatch, while full-scene 3D reconstruction fails at millimeter contact tolerances in cluttered environments. Building on the multimodal spatial reasoning and program-synthesis capabilities of GPT 6.3 Astra, we present Ego2Robot, an object-centric real-to-sim replay framework that recovers task outcomes, support surfaces...
  </details>

- **2026-12-17** — Yongjae Shin, Seongmin Kim, Jongseong Chae et al. — [Steer, Refine, and Select: Adapting Generative Policies for Robot Manipulation via Online RL](http://arxiv.org/abs/2612.28005v1)
  <details><summary>📄 Abstract</summary>
  Pretrained robot policies typically acquire their competence from demonstrations, so adapting such policies to specific tasks by supervised fine-tuning remains bounded in performance by demonstration data, which is expensive to collect. Reinforcement learning (RL) from task rewards removes such dependence on demonstrations, but training robot policies with RL is computationally expensive and unstable, particularly for those based on generative models. Recent approaches circumvent this difficulty...
  </details>

- **2026-12-17** — Nayesha Gandotra, Eyal Weiss, Sandip Aine et al. — [Language-Guided Manipulation Planning with Implicit and Explicit Specifications](http://arxiv.org/abs/2612.27959v1)
  <details><summary>📄 Abstract</summary>
  Language-based task specifications offer an intuitive way to instruct robots in human-centric environments, yet some instructions map cleanly to verifiable goal conditions while others carry unspoken preferences that are hard to formalize programmatically and hence require expensive external judgment. We call the former explicit requirements, which govern feasibility, and the latter implicit preferences, which determine plan quality. Recent work has used language models (LMs) for both planning a...
  </details>

- **2026-12-17** — Saar Cohen, Nicholas Teh, Paul W. Goldberg et al. — [Epistemic Pairwise Maximin Share: Four Agents and Beyond](http://arxiv.org/abs/2612.28336v1)
  <details><summary>📄 Abstract</summary>
  Pairwise maximin share fairness (PMMS) is a strong fairness notion for allocating indivisible goods, which applies the idea of cut-and-choose to every pair of agents. Since PMMS cannot always be satisfied, even when there are only three agents with additive valuations, we study its epistemic relaxation (EPMMS), which requires that each agent can redistribute the goods outside her bundle among the other agents in such a way that PMMS holds from her point of view. Previous work has shown that EPMM...
  </details>

- **2026-12-17** — Xue-Cheng Tai, Hao Liu, Jean-Michel Morel et al. — [Variational Neural Networks: A Unified Framework to Turn Variational Models into Deep Neural Networks](http://arxiv.org/abs/2612.28323v1)
  <details><summary>📄 Abstract</summary>
  We propose VNNs (Variational Neural Networks), a principled framework for converting variational models into deep neural network architectures. Starting from a variational formulation with a data-fidelity term, regularizer, and feasibility constraint, we associate it with a gradient-flow-style optimal control problem augmented with learnable linear control variables and, optionally, data-adaptive parameters in any term of the model. We then derive an operator-splitting algorithm to solve the res...
  </details>

- **2026-12-17** — Jinchang Zhang, Jian Fang, Xiaojian Sun et al. — [SmartInvest: Multi-view Enterprise Ranking and LLM-Assisted Investment Analysis](http://arxiv.org/abs/2612.28321v1)
  <details><summary>📄 Abstract</summary>
  Identifying promising investment targets from regional enterprise databases is difficult: company features are multi-source, incomplete, and too numerous for exhaustive manual review. We present SmartInvest, a practical enterprise investment discovery and analysis system. SmartInvest builds profiles from registration, innovation, recruitment, risk, news, and financing signals, ranks companies at regional scale, and provides an Enterprise Discovery Dashboard that combines statistical overview, hi...
  </details>


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 778 |
| prompt-injection | 768 |
| memory-poisoning | 62 |
| tool-use-attack | 194 |
| backdoor | 611 |
| adversarial-attack | 714 |
| privacy-leakage | 4891 |
| steganography | 106 |
| misuse | 1475 |
| red-teaming | 166 |
| vulnerability | 4568 |
| defense | 4602 |
| alignment | 4256 |
| robustness | 4672 |
| watermark | 952 |
| unlearning | 148 |
| agent-safety | 72 |
| benchmark | 83 |
| survey | 521 |
| other | 13312 |

---

📚 **全部 42951 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-22 06:10:39*