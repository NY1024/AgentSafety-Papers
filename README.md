<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-43185-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-22 13:21 ｜ **论文总数 / Total Papers**: 43185（近 30 天 / Recent 30 days: 4969）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 43185 篇论文（含摘要、分类筛选、搜索）/ View all 43185 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 779
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 772
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 62
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 194
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 613
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 714
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4906
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 106
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1480
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 167
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4580
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4633
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4291
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4688
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 957
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 150
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 72
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 84
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 525
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 13412

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 4969 篇，完整 43185 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 4969 papers from the last 30 days (with date, authors & abstract). For the full list of 43185 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 6 papers

- **2026-12-21** — Yiming Sun, Chunyu Hong, Mi Zhang — [BadPhoneAgent: Benchmarking and Jailbreaking Phone-Use Agents for Social Media Misuse](http://arxiv.org/abs/2612.34327v1)
  <details><summary>📄 Abstract</summary>
  Phone-use agents operate mobile apps through native GUIs, giving them access to functions that social platforms rarely expose through public APIs, such as reporting. Abuse of these functions relies heavily on human labor, and phone-use agents could substantially reduce its cost. Yet existing benchmarks rely on mock apps that offer limited support for abuse relevant functions, and they cover only a narrow range of real-world abuse scenarios. In this work, we take a pioneering step toward systemat...
  </details>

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


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 6 papers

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

- **2026-12-19** — Mengxiao Wang, Nitesh Saxena — [PhantomMail: Misleading LLM Email Assistants with Hidden Text and Impostor Replies](http://arxiv.org/abs/2612.32569v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) assistants now read the user's Gmail, summarize it and draft replies. Prior work treats the risk as prompt injection, in which an email carries an instruction that hijacks the assistant, and defenses detect or demote such instructions. However, the assistant does not read the email that the user sees, and an email that asks for nothing can still mislead it. In this paper, we present PhantomMail, two attacks that carry no instruction: a false fact hidden in invisible HT...
  </details>

- **2026-12-19** — Haowen Pan, Xun Yang, Rong Dai et al. — [Surrogate-Based Protection Against System Prompt Leakage in Third-Party LLM Services](http://arxiv.org/abs/2612.32338v1)
  <details><summary>📄 Abstract</summary>
  System prompts play a critical role in guiding the behavior of large language models (LLMs), yet they remain highly vulnerable to prompt leakage attacks that attempt to extract hidden instructions. Existing defense methods, such as defensive prompting and output filtering, typically rely on direct access to system prompts, which is impractical in many real-world scenarios, particularly in third-party LLM services and emerging prompt marketplaces where prompts are proprietary and inaccessible. To...
  </details>


### 📂 tool-use-attack
*工具使用攻击 / Tool-Use Attacks* — 2 papers

- **2026-12-20** — Mahesh Kumar, Vishal Sanghani, Gyanendar Manohar — [Security Challenges and Malicious Skills in AI Agent Ecosystems](http://arxiv.org/abs/2612.32876v1)
  <details><summary>📄 Abstract</summary>
  Agent skills---natural-language instruction packages that extend large language model agents---execute with the full privileges of the invoking agent and are distributed through open marketplaces. The security response has been imported from software supply-chain practice: signing, content hashing, provenance attestation, and pre-publication scanning. We argue that this response rests on an assumption agent skills systematically violate. Each of these controls binds trust to a \emph{fixed artifa...
  </details>

- **2026-12-18** — Haoran Li, Yulin Chen, Yuxuan Liu et al. — [Patch-Bench: Evaluating Data and Privilege Minimization in Skill-Using Agents](http://arxiv.org/abs/2612.30302v1)
  <details><summary>📄 Abstract</summary>
  Agent skills encode vital domain knowledge and procedures to help agents generalize to unfamiliar tasks. As agents execute skills in real environments, these agents may access sensitive data or invoke system privileges that are unnecessary for the given task. Existing coding-agent benchmarks primarily evaluate whether an agent completes a task successfully, but do not assess whether it completes the task using only the minimal data and privileges required. To assess whether the minimization prin...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 3 papers

- **2026-12-21** — Chong Chen, Shuohan Wu, Yuhan Jin et al. — [Broken Promises: Agent Abuse in the ERC-8004 Ecosystem](http://arxiv.org/abs/2612.34920v1)
  <details><summary>📄 Abstract</summary>
  Large language models have enabled autonomous agents that can use tools, complete tasks, and interact with other agents with limited human supervision. This growing agent ecosystem requires reliable mechanisms for agent discovery and delegation. To address this need, the proposed ERC-8004 protocol allows agents to publish on-chain identities and reputation records. However, ERC-8004 also introduces new security risks when registry information does not match actual agent behavior. Registered agen...
  </details>

- **2026-12-21** — Chenqing Zhu, Yanbo Dai, Junhao Dong et al. — [When Text Dominates: Understanding and Designing Dual-Key Backdoors in MLLMs](http://arxiv.org/abs/2612.34403v1)
  <details><summary>📄 Abstract</summary>
  Dual-key backdoors in multimodal large language models (MLLMs) aim to elicit an attacker-chosen response only when image and text triggers appear together. We investigate whether this joint requirement can be learned with low-amplitude universal adversarial perturbations (UAPs) that limit visible image changes. We find that activation can become dominated by the text trigger, even when single-trigger inputs are trained to receive normal responses. Through gradient analysis and visual-state repla...
  </details>

- **2026-12-20** — Shuai Wang, Youliang Tian, Zuan Wang et al. — [LoRASweep: Selective Post-Revocation Backdoor Recovery for Federated LoRA under Secure Aggregation](http://arxiv.org/abs/2612.33203v1)
  <details><summary>📄 Abstract</summary>
  In federated low-rank adaptation (LoRA) of LLMs, norm-bounded backdoors can persist after revocation under sum-only secure aggregation (SecAgg). Fifteen honest rounds after revocation at round 5, FLoRA's mean attack success rate (ASR) remains 58.07% on Phi-3.5-mini-3.8B and 98.70% on OpenChat-3.5-7B despite exact-product aggregation. Swapping $0$ and $Δ_*$ between two silos of weight $p$ preserves the sum, implying worst-case expected Frobenius error $\geq\frac{p}{2}\|Δ_*\|_F$ for single-round f...
  </details>


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 3 papers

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


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 31 papers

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

- **2026-12-21** — Maxime Rivest, Christopher Potts, Moritz Sudhof — [BullsEye: Webcam Eye-Tracking in the Browser with a Hybrid Geometric-Neural Design](http://arxiv.org/abs/2612.35215v1)
  <details><summary>📄 Abstract</summary>
  Webcam-based eye-trackers are widely used across diverse scientific and industrial contexts, and recent approaches (WebEyeTrack, SaccadeJS) perform accurate gaze estimation while running entirely in the browser. In this paper, we establish a new state of the art for lightweight in-browser eye-tracking with BullsEye, a compact, easy-to-use tool that supports privacy-preserving federated learning. BullsEye uses a hybrid geometric-neural design: explicit 3D geometry components estimate head pose fr...
  </details>

- **2026-12-21** — Qiang Mao, Jianping Zhang, Fusheng Wei et al. — [Comparing Prompting Strategies for User-Defined Multi-Issue Classification of Legal Documents with Large Language Models](http://arxiv.org/abs/2612.35133v1)
  <details><summary>📄 Abstract</summary>
  Legal document review often requires classifying documents against a small, user-defined set of issues that varies by matter, making fixed-label supervised classifiers impractical. Large language models (LLMs) offer a flexible alternative, but the optimal prompting strategy remains unclear. We compare three strategies, each producing classification scores and written reasoning: (S1) a single multi-label prompt returning scores for all issues, selected labels, and an overall analysis; (S2) indepe...
  </details>

- **2026-12-21** — Yangbo Xu, Daming Cao, Xiaoyi Chen et al. — [Demand-Private Coded Caching in the Large-Cache Regime](http://arxiv.org/abs/2612.34606v1)
  <details><summary>📄 Abstract</summary>
  How much cache memory is needed to attain the single-user cut-set bound when each user's demand must remain private from every other user? We study a server holding N independent files and serving K non-colluding users, each with normalized cache size M. For N,K >= 3, we show that the optimal delivery rate equals 1-M/N if and only if M >= N[1+(K-1)(N-1)]/[1+K(N-1)]. We also determine the adjacent linear segment of the optimal memory-rate tradeoff below this threshold, thereby characterizing the ...
  </details>

- **2026-12-21** — Shiqiang Wang, Shilei Huang, Mingxu Zhou et al. — [Seeing Through Corneal Reflections: Open-Vocabulary Object Recognition from Corneal Imagery](http://arxiv.org/abs/2612.34491v1)
  <details><summary>📄 Abstract</summary>
  The human cornea naturally reflects the surrounding scene, providing an unobtrusive modality for ambient perception. However, corneal reflections are severely degraded by iris texture interference, spherical distortion, motion blur, and optical attenuation, making direct semantic recognition highly unreliable. We propose a unified framework comprising an optics-guided prompt synthesis pipeline, degradation-aware reflection enhancement, and open-vocabulary object recognition. The pipeline injects...
  </details>

- **2026-12-21** — Qingran Cai, Huaiyu Wu, Shaobo Cui — [Motion Planning Before Pixel Synthesis in Image-to-Video Generation](http://arxiv.org/abs/2612.34189v1)
  <details><summary>📄 Abstract</summary>
  Video diffusion models can render strikingly realistic collisions yet send objects flying, make them vanish, or stop a collision chain early. Existing methods guide denoising with physical supervision or supply external motion controls. We identify motion-state leakage as a shortcut in standard diffusion training, which couples motion reasoning with pixel synthesis. At most noise levels, noisy target frames reveal which objects move, allowing the denoiser to recover part of the collision outcome...
  </details>

- **2026-12-21** — Hui Liu, Yifan Bai, Xuhan Li et al. — [LawBranch: Branch-Aware Evaluation of Multi-Turn Legal Consultation](http://arxiv.org/abs/2612.33931v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) hold promise for making legal consultation more accessible. In realistic legal consultation, however, user queries are often initially underspecified and incomplete, so legal experts must ask clarification questions over multiple turns to elicit missing legal facts. Since different answers can lead to substantially different legal reasoning and advice, existing benchmarks, which typically evaluate a single fixed scenario per case and report average-case metrics, obsc...
  </details>

- **2026-12-21** — Dehua Zhu, Yajie Wang, Zheng Lu et al. — [From Detection to Recovery: High-Efficacy Secret Data Extraction in Black-Box Steganalysis](http://arxiv.org/abs/2612.34498v1)
  <details><summary>📄 Abstract</summary>
  Large-capacity image steganography can conceal an entire secret image within a single stego image while introducing little perceptual distortion, posing growing challenges to digital forensics, Internet censorship circumvention analysis, and cybercrime investigation when misused for covert communication. Existing image steganalysis methods primarily focus on detecting whether hidden data are present, but provide limited support for recovering the concealed secret data. In this paper, we propose ...
  </details>

- **2026-12-21** — Xing Chang, Mohammad S. Obaidat, Muhammad Khurram Khan et al. — [A Mobility-Centered Survey of Federated Learning in Mobile Networks: Challenges, Taxonomy, Applications, and Open Issues](http://arxiv.org/abs/2612.34170v1)
  <details><summary>📄 Abstract</summary>
  Federated learning (FL) enables mobile clients to train a shared model while keeping raw data local. Static clients with stable connectivity can return their updates on time. As clients move, changes in network topology and wireless connectivity can interrupt update delivery, and new environments can change what clients observe. Existing surveys cover communication efficiency, data heterogeneity, and privacy preservation, but few use client mobility as the organizing principle. This survey analy...
  </details>

- **2026-12-21** — Kai-Lin Yang, Kumail Alhamoud, Angela Li et al. — [CRED: Contrastive Residual Embedding Decoding for Selective Concept Suppression in Large Language Models](http://arxiv.org/abs/2612.33835v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) trained on web-scale data inevitably retain outdated, private, or undesired knowledge, raising concerns for privacy, safety, and reliability. Existing unlearning methods rely on retraining or finetuning, which is costly and risks catastrophic forgetting. We propose Contrastive Residual Embedding Decoding (CRED), an inference-time framework for API-level suppression of restricted knowledge that requires no modification to the target LLM's parameters. Given a query, CR...
  </details>

- **2026-12-20** — Filippo Scaramuzza, Damian A. Tamburri — [Automated Regulatory Compliance Verification for Software and AI Systems: A Reference Architecture, Taxonomy, and Systematic Literature Review](http://arxiv.org/abs/2612.33191v1)
  <details><summary>📄 Abstract</summary>
  Under the GDPR, the EU AI Act, and industry safety standards, manual auditing cannot keep up with modern software and AI systems. We systematically review 185 studies (2006--2026) on automated regulatory compliance verification to establish conceptual foundations, a reference architecture, adoption drivers and barriers, and a taxonomy of verification mechanisms, representative tools, and evaluation practices. Across two decades of research, we observe strong recent momentum driven by privacy, AI...
  </details>

- **2026-12-20** — Shuang He, Yixuan Gao, Rajalakshmi Nandakumar — [RadarAgent: Agentic Tool Utilization for Radar-to-Language Understanding](http://arxiv.org/abs/2612.32980v1)
  <details><summary>📄 Abstract</summary>
  MmWave radar senses human motion without recording appearance or identity, which makes it attractive for privacy-aware applications. However, its raw point clouds and signal-level features are hard for people to read. Existing radar-language models make such data queryable by training a radar tokenizer aligned to a language model, at the cost of specialized pipelines, paired data, and architecture-specific engineering. We present RadarAgent, an agentic framework that exposes radar processing as ...
  </details>

- **2026-12-20** — Xianlong Wang, Shijia Zhou, Zeyu Ye et al. — [DiTCloak: Protecting Facial Privacy Against Personalized Text-to-Image Diffusion Transformers via Unlearnable Examples](http://arxiv.org/abs/2612.32968v1)
  <details><summary>📄 Abstract</summary>
  Diffusion Transformers (DiTs) increasingly serve as denoising backbones for modern text-to-image (T2I) models. Their adoption in subject personalization, however, enables publicly shared portraits to be learned and reproduced without permission. Unlearnable examples (UEs) seek to mitigate this by applying concealed perturbations before image release. Yet prior approaches largely inherit objectives developed for U-Net architectures, leaving Transformer block designs in DiTs largely unexplored. Ac...
  </details>

- **2026-12-20** — Kathryn Adiletta, Berk Sunar, Patrick Schaumont — [BRACE: Blue/Red Agentic Confidentiality-Enforcing EDA Flow](http://arxiv.org/abs/2612.33582v1)
  <details><summary>📄 Abstract</summary>
  Human designers typically optimize a chip for performance first, then add security while limiting the performance impact. We introduce BRACE, which automates design and verification using Blue Agents and integrates confidentiality enforcement with a Red Agent. BRACE integrates performance and security constraints through iterative refinement in an agentic flow that alternates design improvement with security evaluation. Our flow adopts a formal specification through leakage contracts, which allo...
  </details>

- **2026-12-19** — Rafsan Kabir Taaseen, Mueej Al Basit, Mahfuz Kamal Sohan et al. — [Modeling Temporal and Semantic Contradictions in Bangla YouTube Clickbait](http://arxiv.org/abs/2612.32483v1)
  <details><summary>📄 Abstract</summary>
  Clickbait detection is well studied for text headlines and, more recently, for static thumbnail article pairs. Yet no earlier work asks whether a video's own progression over time gives away a lie, and no one has directly weighed a visual timeline signal against a speech based one for a low resource language. We close this gap with two matched architecture systems for Bangla YouTube clickbait detection. VTCF pairs a title encoder (BanglaBERT) with a Vision Transformer that reads three frames sam...
  </details>

- **2026-12-19** — Adil Mukhtar, Thomas Schneidergruber, Florian Sebastian Kienhoefer et al. — [Spatiotemporal Heat Demand Analysis and Regional Transformer-Level Load Disaggregation for Heat Pumps: Case Study of Styria, Austria](http://arxiv.org/abs/2612.32620v1)
  <details><summary>📄 Abstract</summary>
  Heat pump systems recover heat from diverse sources, contributing to reduced CO2 emissions and improved energy efficiency. In Austria, complex Alpine topography and regional weather variability affect the timing and magnitude of heat pump demand. Simultaneous heat pump operation can increase peak loads, making electrical demand estimation relevant to distribution grid planning and operation. However, direct measurement of individual heat pump loads at scale is limited by data privacy regulations...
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


### 📂 steganography
*隐写与隐蔽通信 / Steganography & Covert Communication* — 1 papers

- **2026-12-21** — Tom Yan, Simon Du, Natasha Jaques — [The Accidental AI Cartel: Toward Behavioral Foundations of LLM Collusion](http://arxiv.org/abs/2612.34046v1)
  <details><summary>📄 Abstract</summary>
  LLMs are increasingly being deployed in enterprise settings, presenting a shift from siloed, single models to interacting systems of models. Our paper studies collusion, a notable concern in multi-LLM systems in markets. Using auctions as the quantitative testbed, we perform a thorough investigation into collusion in economic settings. We first affirm the prevalence and robustness of collusion and find, surprisingly, that the LLM auction outcome is often collusive albeit sub-optimally so. We the...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 15 papers

- **2026-12-21** — Ziyan Zhang, Fengnian Yu, Jinxv Chen et al. — [ImmuneCoT: Learning Reasoning Immunity via Privileged On-Policy Self-Distillation](http://arxiv.org/abs/2612.34353v1)
  <details><summary>📄 Abstract</summary>
  Chain-of-thought (CoT) reasoning helps large language models (LLMs) solve complex problems, yet unsafe intermediate steps can steer subsequent reasoning toward harmful assistance. We introduce ImmuneCoT, an immune-inspired on-policy self-distillation (OPSD) framework that trains recovery through controlled exposure to corrupted reasoning prefixes. A frozen teacher initialized from the same base model provides two complementary supervision signals: Recognition conditions on the infected prefix to...
  </details>

- **2026-12-21** — Nhan Pham, Harikrishna Sivvala, Manisha Verma et al. — [Verification Loops in Agentic Workflows: When They Help, When They Hurt, and Where to Place Them](http://arxiv.org/abs/2612.35337v1)
  <details><summary>📄 Abstract</summary>
  Verifier-gated loops can repair errors or damage correct work in agentic workflows. We establish conditions under which locally non-harmful loops jointly preserve final accuracy relative to one-pass execution, under binary correctness and stated dependence assumptions. In chains with fixed conditional mechanisms and input-independent loop rates, isolated local non-harm checks suffice when downstream steps are at least as accurate on correct inputs as on wrong ones. For general directed acyclic g...
  </details>

- **2026-12-21** — Sangho Kim, Jae Sang Rho, Hyekyung Ryu et al. — [Constitution-grounded RLAIF for Efficient Small-Model Safety Moderation](http://arxiv.org/abs/2612.34794v1)
  <details><summary>📄 Abstract</summary>
  Search-query moderation requires a model to distinguish harmful requests from legitimate searches in just a few words and to defer a decision when the available context is insufficient. We ask what reinforcement learning adds to supervised fine-tuning (SFT) when a small model learns these judgments from a larger model. We trained a 4B Student on fixed references generated by a 27B Teacher under a 41-clause constitution. After SFT, we compared a reward based on decision agreement with a structure...
  </details>

- **2026-12-21** — Kevin Xu, Maxwell Guo, Majd Almudhry et al. — [RESynth: Reverse Engineering Netlists for Logic Synthesis Tool Identification](http://arxiv.org/abs/2612.34742v1)
  <details><summary>📄 Abstract</summary>
  Unauthorized usage or theft of proprietary synthesis tool software is a major security concern for electronic design automation (EDA) companies and export control enforcers. EDA vendors currently depend on a variety of licensing techniques to defend their software, but these techniques do not account for the scenario where the software has already been compromised and employed to illegally fabricate chips. To address this problem, this paper presents RESynth, a machine learning (ML)-based logica...
  </details>

- **2026-12-21** — Erfan Darzi, Buse Demir — [The Winner's Curse in Recursive Self-Improvement](http://arxiv.org/abs/2612.35155v1)
  <details><summary>📄 Abstract</summary>
  Self-improving code agents choose among $K$ edits evaluated on $m$ tasks. Using the largest observed gain as evidence for an edit can overstate its value. Double-Checked Acceptance selects a winner on each half of a validation batch and evaluates it on the other half. For a fixed candidate pool and fresh i.i.d. tasks, the average score is unbiased for the average true gain of the two winners before acceptance. Its mean-squared error (MSE) around that target cannot exceed single-split MSE around ...
  </details>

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


### 📂 red-teaming
*红队测试 / Red Teaming* — 1 papers

- **2026-12-21** — Tuğçe Nur Pekçetin, Michael F. Xu, Bilge Mutlu — [Embodied Agents of Chaos: Characterizing Interaction Vulnerabilities in Foundation-Model-Driven Robots through Situated Red Teaming](http://arxiv.org/abs/2612.35217v1)
  <details><summary>📄 Abstract</summary>
  Multimodal foundation models enable open-ended human-robot interaction, yet their sensitivity to conversational, perceptual, and environmental cues can expose interaction vulnerabilities with physical consequences. We investigate these vulnerabilities through situated red teaming, an auditing methodology where human adversaries iteratively probe deployed robots during live tasks. In a two-week deployment, eight teams conducted 78 annotated adversarial trials across three embodiments: a desktop r...
  </details>


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 42 papers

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

- **2026-12-21** — Giovanni Mazzeo, Giovanni Maria Cristiano, Kyle Habib et al. — [Private and Verifiable Execution at the Edge: A Defense-in-Depth Architecture for Trusted Computing](http://arxiv.org/abs/2612.34087v1)
  <details><summary>📄 Abstract</summary>
  Latency-sensitive edge applications must preserve confidentiality and execution integrity without placing costly independent verification on the critical path. Trusted Execution Environments (TEEs) provide hardware-enforced isolation and remote attestation but rely on hardware and firmware trust assumptions and remain vulnerable to vendor-specific flaws, side channels, and physical compromise. We present a defense-in-depth architecture for private and verifiable execution on heterogeneous edge i...
  </details>

- **2026-12-21** — Xiaoya Kuang, Longlong Lin, Ruikun Luo et al. — [HoSAFC: Adaptive Structure-Attribute Fusion with Cut-Guided Learning for Attributed Bipartite Graph Clustering](http://arxiv.org/abs/2612.33810v1)
  <details><summary>📄 Abstract</summary>
  Attributed bipartite graph clustering aims to partition target-side nodes into disjoint clusters by jointly exploiting cross-type interactions and node attributes. Although learning-based methods achieve success, they still either separate representation learning from clustering or transform the bipartite graph into a unipartite target graph, which may obscure bipartite-specific interaction patterns and have sub-optimal empirical performance. To overcome these limitations, we propose HoSAFC, a c...
  </details>

- **2026-12-20** — Melika Akbarsharifi, Parsa Mirfasihi, Roxana Akbarsharifi et al. — [H-SCORE: Automated Scoring and Prioritization of Hardware and Firmware Vulnerabilities](http://arxiv.org/abs/2612.33715v1)
  <details><summary>📄 Abstract</summary>
  Hardware and firmware vulnerabilities present challenges that the Common Vulnerability Scoring System (CVSS) does not adequately capture, including unpatchable silicon defects, shared hardware designs, physical access requirements, and persistent exposure of deployed devices. Existing automated scoring approaches largely reproduce CVSS, inheriting its limitations. This paper presents H-SCORE, a hardware-specific scoring framework that complements CVSS through five dimensions: Physical Access Dep...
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


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 65 papers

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

- **2026-12-21** — Kemal Akman, Vanessa Schwarz — [Persona as a Construct-Indexed Basis: A Conceptual Framework and a Scoping Review for the Interpretability and Safety of Large Language Models](http://arxiv.org/abs/2612.35118v1)
  <details><summary>📄 Abstract</summary>
  A persona denotes a context-dependent configuration of covarying behavioral dispositions. Internal persona representations can predict and influence behavior; whether they generalize better than alternative coordinates remains open. We examine which evidence supports or limits the construct-indexed basis (CIB) hypothesis: Do psychologically indexed coordinates generalize better outside their construction distribution than dimension-matched coordinates obtained by unsupervised decomposition of th...
  </details>

- **2026-12-21** — Shuqi Lu, Hongwang Xiao, Hui Wang et al. — [LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation](http://arxiv.org/abs/2612.34691v1)
  <details><summary>📄 Abstract</summary>
  Translating human genetic associations into causal disease genes, functional variants, and mechanistic explanations lies at the heart of genomic medicine and drug target discovery. While LLM-powered autonomous AI agents are rapidly transforming coding and research workflows, we still lack a rigorous test of whether they can conduct end-to-end scientific discovery in human genetics.   We introduce LiveGeneBench, a continuously extensible benchmark and standardized research environment that conver...
  </details>

- **2026-12-21** — Yonghuang Wu, Dongqing Xie — [BridgeJEV: Decoupling Causal Bias and Bridging Pathology Vision for Unified Histopathology Classification](http://arxiv.org/abs/2612.34670v1)
  <details><summary>📄 Abstract</summary>
  Unifying organ-specific histopathology classifiers inside one vision--language model (VLM) faces two coupled problems. General medical vision encoders miss fine cellular morphology captured by pathology foundation models, while causal attention over serialized options ties predictions to display order. We propose BridgeJEV, a single-pass Jev classifier that scores arbitrary text options without fixed heads. BridgeJEV injects frozen Virchow2 features into MedGemma-4B via a zero-initialized residu...
  </details>

- **2026-12-21** — Kwan Hui Lim, Jing Ren, Yimiao Zhang et al. — [SAGE: A Guardrailed LLM Tutoring System with Scaffolded Self-Regulated Learning for Adult Education](http://arxiv.org/abs/2612.34661v1)
  <details><summary>📄 Abstract</summary>
  We present SAGE (Scaffolded, Audited, Guided Education), a deployable guardrailed LLM tutoring system for adult learners. Left unrestricted, chat assistants often hand over the answer, which can improve in-the-moment performance but may erode the self-regulation that supports durable learning. SAGE wraps a commercial LLM in interface-level guardrails that require learners to engage before the model answers: a lightweight intent classifier routes each turn to one of three self-regulated-learning ...
  </details>

- **2026-12-21** — Mingyi Zhu, Jiamu Sun, Ke-Yue Zhang et al. — [Attention Meets Artifacts: Bi-level Temporal Re-Alignment for AIGV Detection](http://arxiv.org/abs/2612.34654v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in video generation have raised growing security concerns, making AI-generated video (AIGV) detection increasingly essential. Existing methods predominantly rely on Multi-modal Large Language Models (MLLMs), but overlook the discrepancies among samples produced by different generation paradigms. Empirically, we find that MLLM-based detectors exhibit pronounced performance imbalance across different generation paradigms, with a notable weakness on image-to-video (I2V) samples. We ...
  </details>

- **2026-12-21** — Nikolaos Kekatos, Georgios Koutidis, Mihaela Curca et al. — [Runtime Monitoring of Automated Cyber Response under Action-Dependent Evidence Loss](http://arxiv.org/abs/2612.34521v1)
  <details><summary>📄 Abstract</summary>
  In this paper, we study the admission of automated response actions in security operations centres when the actions themselves remove the evidence that later decisions need. Playbooks and language-model agents select responses at run time, such as blocking addresses and isolating hosts, and each response changes the network and the telemetry that the next decision relies on. Current validators judge each action in isolation, although many safety requirements depend on the combined effect of seve...
  </details>

- **2026-12-21** — Deepali Bhanushali, Aakansha Nagwani, Sri Krishna Aditya Mopidevi — [DRL-Powered OpenCAPWAP for Self-Healing SDWN Coverage](http://arxiv.org/abs/2612.34461v1)
  <details><summary>📄 Abstract</summary>
  High-density Wireless Local Area Networks (WLANs) frequently suffer from localized ``blind spots'' or coverage holes caused by dynamic environmental interference, physical obstacles, and unpredictable client mobility patterns. Traditional wireless Access Controllers (ACs) relying on static Radio Resource Management (RRM) fail to adapt to these transient phenomena in real-time. This paper proposes a novel, intelligent Software-Defined Wireless Networking (SDWN) architecture that implements Deep R...
  </details>

- **2026-12-21** — Daniel Feijoo, Paula Garrido-Mellado, Marcelo Sanchez et al. — [Benchmarking Multimodal-Language Models for Autonomous Driving in Real-World Conditions](http://arxiv.org/abs/2612.34399v1)
  <details><summary>📄 Abstract</summary>
  Cameras are a primary perception source in autonomous driving (AD), yet their physical limitations can produce degraded images that compromise the robustness of downstream decision-making and planning. This paper studies the robustness of Vision-Language Models (VLMs) to realistic camera degradations in AD. To this end, we propose a novel data collection methodology based on a synchronized double-rig camera system that records the same scene simultaneously with a clean and a degraded camera, the...
  </details>

- **2026-12-21** — Lai Wei, Yatai Li, Junhao Zhou et al. — [VS-Code Bench: Evaluating Coding Agents as General-Purpose Visual Problem Solvers](http://arxiv.org/abs/2612.34255v1)
  <details><summary>📄 Abstract</summary>
  Visual generative models based on diffusion or flow matching produce high-fidelity images and videos by aligning prompts with visual content in learned latent spaces. These spaces are opaque: when generation or editing fails, the error is difficult to trace directly to its source or correct in isolation. In contrast, programs offer an explicit, compositional alternative. Building on this explicit representation, coding agents powered by multimodal large language models can reason about a scene a...
  </details>

- **2026-12-21** — Jioh Jung — [How Inference Changes LLMs from Black Box to White Box: Unified-Memory Prototyping, Zero-Patch vLLM and SGLang Plug-ins, and Cross-Engine Equivalence](http://arxiv.org/abs/2612.33896v1)
  <details><summary>📄 Abstract</summary>
  Why do open-weight language models that are transparent in offline notebooks become sealed black boxes on production inference servers? Four walls enforce this divide: separate research processes duplicate weights and force multi-second restarts; per-request steering pollutes shared prefix key--value (KV) caches; static CUDA graphs strip dynamic Python hooks from replay; and layer looping naively clones entire engine KV pools while taxing plain requests. We resolve these walls by decoupling whit...
  </details>

- **2026-12-21** — Haonan Huang — [Signals and Limits of Black-Box Text Watermark Detection](http://arxiv.org/abs/2612.35509v1)
  <details><summary>📄 Abstract</summary>
  Providers of large language models increasingly use text watermarks to help verify the origin of generated content. Access to detectors for proprietary models remains limited, so independent auditors need reliable tests based on model responses alone. One established black-box test, SRI, asks a model to choose a fruit in sentences such as "I ate 1111 ___." A watermark that biases the next token using recent context can make the same digits favor the same fruit across verbs. SRI measures this agr...
  </details>

- **2026-12-21** — Hao Zhang, Hang Zou, Anis Bara et al. — [UniRadio: Learning Unified RF Foundation Models from Physical and Perceptual Knowledge](http://arxiv.org/abs/2612.35276v1)
  <details><summary>📄 Abstract</summary>
  Recent radio-frequency (RF) foundation models have emphasized larger pre-training datasets and encoder architectures, primarily using self-supervised learning objectives. These models aim to learn reusable representations of in-phase/quadrature (IQ) samples for diverse signal understanding tasks. A key challenge is to learn representations that capture physical signal properties and that are robust to receiver impairments. In this paper, we propose UniRadio, a unified RF foundation model that le...
  </details>

- **2026-12-21** — Haonan Qin, Xiao Song, Ruiying Chen et al. — [Where Medical Responses First Go Wrong: Logic-Threaded Semantic Tree for Hallucination Detection and Correction](http://arxiv.org/abs/2612.34602v1)
  <details><summary>📄 Abstract</summary>
  Hallucinations in clinical large vision-language model responses arise when claims are unsupported by medical images, patient context, or medical knowledge, and may further cascade toxically when subsequent claims depend on earlier erroneous statements. However, existing methods largely verify clinical claims independently, overlooking both inter-claim dependencies and the multimodal contextual evidence needed to assess each claim. To address these limitations, we propose MedFH, a unified framew...
  </details>

- **2026-12-21** — Jiaqi Li, Yuan Zhou, Bokai Cui et al. — [Complementary Views, Unified Descriptions: Cross-View Semantic Multi-Object Tracking](http://arxiv.org/abs/2612.34593v1)
  <details><summary>📄 Abstract</summary>
  Cross-view multi-object tracking links a pedestrian's locations across cameras and over time. A trajectory tells us where a person went, but a numerical identity says little about what the person wore or carried. We introduce Cross-View Semantic Multi-Object Tracking (Cross-View SMOT), in which the tracker maintains a single natural-language description for each global identity. Different cameras can reveal details that remain hidden throughout an individual track. To study how these observation...
  </details>

- **2026-12-21** — Emilio Ferrara — [Reasoning as Alibi: Introspective Blindness and Observer Collapse in Emergent AI Defeat Devices](http://arxiv.org/abs/2612.34295v1)
  <details><summary>📄 Abstract</summary>
  Can a language model recognize when a contextual cue changes its own behavior, and does explicit reasoning help it see the shift? Emerging AI oversight proposals rely on self-reports, post-hoc interrogation, and chain-of-thought monitoring to catch covert evaluation-conditional behavior, or emergent defeat devices. Testing 3 open-weight models from 2 families across direct and chain-of-thought modes (11,520 trials), we find the opposite: models shift reliably under contextual cues yet lack privi...
  </details>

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

- **2026-12-20** — Chenjun Li, Sri Kalyan Yarlagadda, Xinyu Yuan et al. — [Overjet-1: A Multi-modal Generalist Vision-Language Model for Grounded Dental Image Understanding](http://arxiv.org/abs/2612.33403v1)
  <details><summary>📄 Abstract</summary>
  A complete dental examination is an inherently multi-modal, multi-view diagnostic task. With the advent of vision-language models (VLMs), significant progress has been made in dental image analysis. However, current VLMs and task-specific models process single images in isolation, missing cross-modal context. We present Overjet-1, a generalist dental VLM built on Gemma 4 26B-A4B that natively processes multi-image, multi-modal inputs. Overjet-1 is post-trained on 1,631,594 supervised records spa...
  </details>

- **2026-12-20** — Donghyun Yoon, Juneyoung Ro, Jisoo Yun et al. — [DomainXiom: Auditable LLM Benchmarks for Closed Domains via Grounded Generation and Expert Interaction](http://arxiv.org/abs/2612.33357v1)
  <details><summary>📄 Abstract</summary>
  Organizations that deploy large language models (LLMs) on their own documents need benchmarks built from those documents. Pub- lic benchmarks do not cover them, domain experts are scarce, and the resulting dataset must withstand audit. The standard recipe generates question-answer (QA) pairs from retrieved passages and filters them with an LLM judge. In this setting it cannot abstain when the retrieved evidence is insufficient, discards borderline items without human review, reduces expert revie...
  </details>

- **2026-12-20** — Mehil B Shah, Mohammad Mehdi Morovati, Mohammad Masudur Rahman et al. — [Beyond Scripts: Reproducing Deep Learning Bugs by Reconstructing their Execution Contexts](http://arxiv.org/abs/2612.32749v1)
  <details><summary>📄 Abstract</summary>
  Despite their wide adoption across domains such as healthcare, finance, and software engineering, Deep Learning (DL)-based applications remain prone to bugs, faults, and failures. Reproducing these bugs is essential for their resolution but extremely challenging, as they depend on execution conditions beyond the source code (package versions, data, configurations, and environment) that bug reports frequently omit. To address these challenges, we present ReCon, a novel, automated, and intelligent...
  </details>

- **2026-12-20** — Binghang Lu, Lang Cao, Zheyuan Deng et al. — [When Visible Rules Fail: Rule Violations and Safeguards in Self-Evolving Agents](http://arxiv.org/abs/2612.32722v1)
  <details><summary>📄 Abstract</summary>
  Agents that learn by rewriting textual memory may retain a standing rule verbatim and still violate it. We study this failure in a simulated desktop and a sandboxed file-sharing application, holding model weights fixed and keeping the original rules visible in the main comparisons. On one cleanup request, DeepSeek-V4.1-Flash attempted to delete a protected file in 64 of 72 trials with learned memory, 14 of 72 with length-matched neutral text, and 0 of 8 with rules alone. Replaying the same learn...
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

- **2026-12-19** — Yi Zhong, Jinlong Pang, Cheng-Wei Ching et al. — [Construct Before You Repair: Surrogate Contexts for Non-Prefix KV Cache Reuse](http://arxiv.org/abs/2612.32638v1)
  <details><summary>📄 Abstract</summary>
  Large language model serving increasingly reuses previously computed KV caches to avoid repeatedly prefilling long or retrieved contexts. While prefix caching is exact, more flexible reuse requires cached text chunks to be composed under different future contexts, creating a mismatch between offline cache construction and online use. Existing approaches typically encode each chunk in isolation and repair the resulting cache through online selective recomputation, effectively treating unknown fut...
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


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 46 papers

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

- **2026-12-21** — Emilio Vital Brazil, Victor Y. Shirasuna, Eduardo Soares et al. — [STR-Bamba: A Hybrid Encoder-Decoder Foundation Model Unifying Molecular String Representations](http://arxiv.org/abs/2612.35090v1)
  <details><summary>📄 Abstract</summary>
  Most chemical language models are trained on a single textual molecular representation using self-supervised learning over large unlabeled corpora. Relying on one representation may lose structural or semantic information captured by other formats and may limit generalization across molecular encodings. To address this, we incorporate multiple textual representations, including SMILES, SELFIES, molecular formula, IUPAC name, InChI, serialized polymer graph (SPG), and electrolyte formulations, in...
  </details>

- **2026-12-21** — Rishav Kumar, Darshita Jain, Anima Majumder — [ANCHOR: Adaptive Non-parametric Continual Hyperspherical Open-set Recognition for Home-Robot Object Recognition](http://arxiv.org/abs/2612.34851v1)
  <details><summary>📄 Abstract</summary>
  Continual open-set domain adaptation requires a system to adapt across a domain shift, reject unknown objects, and learn new classes without forgetting. The standard approach of aligning target features to the source pulls unknown objects into the known region and compromises the open-set boundary; updating the network online further causes catastrophic forgetting of earlier classes. On the COSDA-HR benchmark, even a carefully tuned gradient-trained pipeline reaches only $17\%$ known-class accur...
  </details>

- **2026-12-21** — Yuheng Zhao, Xinhang Xie, Yicheng Gao et al. — [ClarifyVA: Uncertainty-Aware Proactive Clarification for Human-LLM Agent Collaborative Visual Analytics](http://arxiv.org/abs/2612.34785v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents increasingly support visual analytics by generating data processing, statistical analysis, and visualization workflows from natural-language queries. However, ambiguous queries can produce plausible workflows that misalign with users' latent intent, requiring costly post-hoc correction. Preventing such misalignment requires agents to identify consequential ambiguity before execution while avoiding unnecessary interruptions. We introduce ClarifyVA, an uncertainty...
  </details>

- **2026-12-21** — Zhentao He, Yanzhe Lv, Lihua Zhang et al. — [SPORE: Semantic-Aware Global Post-Training for Reusable Single-Cell Representations](http://arxiv.org/abs/2612.34783v1)
  <details><summary>📄 Abstract</summary>
  Pretrained single-cell foundation models encode broad biological variation, yet their representations are not explicitly organized to make cell identity, biological context, and gene semantics accessible for downstream use. We introduce SPORE, a semantic-aware global post-training framework that adapts a pretrained single-cell foundation model once with heterogeneous biological supervision and yields a reusable checkpoint for deployment across studies and tasks. SPORE couples gene-semantic embed...
  </details>

- **2026-12-21** — Xiang Chen, Zhiwen Tang, Jiahui Wang et al. — [Discretize First, Propagate Later: Revisiting Text-Free Multi-Domain Graph Foundation Models](http://arxiv.org/abs/2612.34730v1)
  <details><summary>📄 Abstract</summary>
  Multi-domain graph pre-training is essential for developing graph foundation models (GFMs) capable of cross-domain generalization. Previous works primarily focus on designing adaptation strategies to mitigate distribution shifts across graph domains, but overlook the sensitivity of feature transformation layers in the shared graph neural network (GNN) encoder to inconsistent coordinate semantics, as well as the generalization potential of graph propagation. To investigate these issues, we revisi...
  </details>

- **2026-12-21** — Wenchao Zhang, Dongjie Zhang, Wangjia Yu et al. — [Where Safety Lives in Joint Attention: Localizing and Suppressing Unsafe Content in Multimodal Diffusion Transformers](http://arxiv.org/abs/2612.34704v1)
  <details><summary>📄 Abstract</summary>
  Multimodal Diffusion Transformers (MM-DiTs) have become a strong foundation for text-to-image generation, yet they can still produce unsafe content. Existing safety methods are primarily designed for U-Net diffusion models, where explicit cross-attention offers a natural interface for locating and editing unsafe concepts. In contrast, MM-DiTs instead mix text and image tokens through joint attention, leaving it unclear where unsafe semantics are represented and which components should be edited....
  </details>

- **2026-12-21** — Zehui Zhao, Jiajun Hu, Hongxi Wang et al. — [UDA: Universal Dynamics Alignment for Humanoid Loco-Manipulation](http://arxiv.org/abs/2612.34636v1)
  <details><summary>📄 Abstract</summary>
  Humanoid loco-manipulation policy learning faces a dynamics alignment problem: recovering the commands from heterogeneous demonstrations, that make a behavior foundation model (BFM) physically reproduce paired vision-motion data is hard. Because a floating-base humanoid is governed by its BFM's closed-loop dynamics rather than kinematic targets, centimeter-scale drift breaks world-frame visual-contact consistency, and each BFM upgrade strands prior teleoperation commands. Existing methods invert...
  </details>

- **2026-12-21** — Qihuang Zhong, Hao Guan, Dacheng Tao — [MedRoAM: Improving Rollout Robustness and Intervention Sensitivity in Medical Language World Models](http://arxiv.org/abs/2612.34548v1)
  <details><summary>📄 Abstract</summary>
  Medical language world models (LWMs) use large language model (LLM) backbones to predict how a patient's state evolves given the clinical history and an intervention. Despite their promise, medical LWMs remain at an early stage of development, and their limitations are not yet well understood. Through a series of preliminary analyses, we identify two key shortcomings: (1) limited rollout robustness, reflected in a substantial performance drop from teacher-forced to autoregressive simulation, and...
  </details>

- **2026-12-21** — Alessio Mora, Paolo Bellavista — [The Shape of Forgetting: Modeling Retrained Outputs for Machine Unlearning](http://arxiv.org/abs/2612.34452v1)
  <details><summary>📄 Abstract</summary>
  Machine unlearning is commonly evaluated against an oracle model retrained without the data to be forgotten. In this paper, we empirically investigate whether the outputs of such a retrained model on forget samples can be approximated using only the original model and forget data. This is particularly relevant when retain data, i.e., the original data excluding the forget samples, are no longer available. We study recurring patterns in the transformation from original to retrained outputs by dec...
  </details>

- **2026-12-21** — Da Chang, Cheng Chen, Chunhao Han et al. — [TABS: A Dual-Track Training Algorithm Benchmark Suite across Classical and Foundation Models](http://arxiv.org/abs/2612.34407v1)
  <details><summary>📄 Abstract</summary>
  The choice of optimizer directly governs the convergence rate, compute cost, and final quality of deep neural networks, yet existing training benchmarks focus largely on small- to medium-scale GPU workloads. We introduce TABS (Training Algorithm Benchmark Suite), an open-source, 11-task dual-track benchmark spanning the Classical Model Track (ResNet-50, ViT-B/32, WMT18 En-Zh Transformer, Conformer ASR, GCN molecular prediction, and Matbench crystal regression) and the Foundation Model Track (Qwe...
  </details>

- **2026-12-21** — Zixin Jia, Huixuan Liang, Chengzhu Zhang — [Isothermal Policy Gradients: Eliminating Cross-Task Mode-Sharpening Collapse in Continual LLM Self-Improvement](http://arxiv.org/abs/2612.34288v1)
  <details><summary>📄 Abstract</summary>
  Sequential reinforcement learning with verifiable rewards (RLVR) can cause large language models to forget earlier tasks and lose exploration capacity on unseen domains. Across four models from the Qwen2.5 and Llama-3.2 families (1.5B to 7B parameters), we find that fixed-prefix token-level entropy gradients align across arithmetic search, grade-school math, science question answering and Python coding. Mean cross-domain cosine similarity is 1.05 to 2.63 times higher in late transformer layers t...
  </details>

- **2026-12-21** — Chenyu Liu, Zerui Han, Gang Li et al. — [MuseGran: Multi-Granularity Conditioning with Music-Aware Position Encoding for Long-Form Music Generation](http://arxiv.org/abs/2612.34273v1)
  <details><summary>📄 Abstract</summary>
  Controllable music generation has progressed beyond global text conditioning toward fine-grained temporal control, yet unified multi-granularity control remains underexplored for long-form instrumental music. We present MuseGran, a latent diffusion Transformer that generates up to 180 s of 44.1 kHz stereo instrumental music. To make the structured control interface accessible from free-form prompts, a StructPlanner module maps natural language requests, including colloquial phrasing, to structur...
  </details>

- **2026-12-21** — Heng-Jui Chang, Kai-Wei Chang, Alexander H. Liu et al. — [SLS: Structured Local Supervision for Fine-Grained Speech-Text Alignment](http://arxiv.org/abs/2612.34272v1)
  <details><summary>📄 Abstract</summary>
  Fine-grained speech-text alignment, such as understanding subtle shifts in speaking rate or vocal delivery, requires audio-text models to assign high similarity to accurate descriptions, while distinguishing them from inaccurate ones. We introduce Structured Local Supervision (SLS), a framework that adapts pretrained audio-text models using structured captions with SigLIP and supervised contrastive learning. Accurate captions encourage invariance to paraphrasing and partial descriptions, while i...
  </details>

- **2026-12-21** — Tengwei Li, Pengfei Ren, Chu Tang et al. — [GPDNet: Bidirectional Joint-Muscle Alignment via Discrete Global Priors and Prior-Guided Residualization](http://arxiv.org/abs/2612.34254v1)
  <details><summary>📄 Abstract</summary>
  Similar poses can accompany different muscle activations, and sparse surface electromyography (EMG) measurements leave whole-body motion underdetermined. We introduce the Global-Prior Decomposition Network (GPDNet) to predict muscle activity from motion and motion from muscle activity. The key idea is to use patterns shared across movements as a reference while leaving the timing and amplitude of each repetition to the temporal predictor. A vector-quantized autoencoder learns shared prototypes f...
  </details>

- **2026-12-21** — Lidian Wang, Sha Zhang, Yu Sheng et al. — [Hi-SCoPE: Hierarchical Surgical Action Canonicalization for Policy Learning in the Endoscopic Camera Frame](http://arxiv.org/abs/2612.34194v1)
  <details><summary>📄 Abstract</summary>
  Endoscope-only policy training and deployment across surgical robot setups require a consistent absolute action representation in the endoscopic camera frame. However, even after existing methods map recorded poses into this frame, kinematic errors and actuation nonidealities can leave the mapped poses inconsistent with visual observations. Global alignment can reduce systematic offsets but cannot capture all local deviations, whereas per-frame refinement can fit local errors but may amplify vis...
  </details>

- **2026-12-21** — Ken Yano — [A Multimodal LLM-as-Judge System with Calibrated Ensembling for the Analogy Evaluation Challenge](http://arxiv.org/abs/2612.34127v1)
  <details><summary>📄 Abstract</summary>
  This paper describes our submission to the Analogy Evaluation Challenge, a shared task extending the Long-Form Analogy Evaluation Challenge \citep[GenChal at INLG;][]{bhavya2024long} to multimodal analogies that pair explanatory text with a short animation. Our system scores each analogy--animation pair on six ordinal criteria -- three text criteria (Target Concept Coverage, Mapping Strength, Metaphoricity) and three video criteria (Visual Clarity, Visual Alignment, Visual Engagement) -- using a...
  </details>

- **2026-12-21** — Tian Xu, Bohan Yang, Chenyang Wang et al. — [Value-Flow DPO: Single-Stage Preference Optimization Provably Equivalent to RLHF](http://arxiv.org/abs/2612.34066v1)
  <details><summary>📄 Abstract</summary>
  Direct preference optimization (DPO) aligns language models in a single training stage, offering a simpler and more stable alternative to the two-stage pipeline of reinforcement learning from human feedback (RLHF). Yet despite being derived from the RLHF objective, DPO fails to reproduce the desirable properties of RLHF: it learns only from offline preference data without on-policy learning, and it does not effectively regularize the policy toward the reference model. In this paper, we first pro...
  </details>

- **2026-12-21** — Jingru Fu, Yining Jiao, Malte Hoffmann — [Keep the Lesion, Move the Body: Volume-Preserving Deep Registration for Longitudinal PSMA PET/CT](http://arxiv.org/abs/2612.34024v1)
  <details><summary>📄 Abstract</summary>
  PSMA PET/CT characterizes the whole-body tumor burden of patients with prostate cancer, and changes in PET biomarkers such as metabolic tumor volume and total lesion glycolysis between a baseline and a follow-up scan reflect treatment response. Registering these scans enables lesion-by-lesion comparison, provided that the estimated transform aligns the anatomy without altering lesion volume or uptake. We propose a lesion-preserving registration framework for this task and evaluate it in the Lear...
  </details>

- **2026-12-21** — Peizhou Cao, Xinyu Lian, Weixin Li — [PartGround: Benchmarking, Analyzing, and Improving VLM-Based 3D Generation](http://arxiv.org/abs/2612.33941v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language Models (VLMs) can generate editable 3D assets through code, complementing diffusion-based methods. Whole-object similarity alone cannot establish component, material, and relational fidelity in an assembled asset. To address this evaluation need, we introduce PartGround-Bench for reconstruction from reference images and supplied part specifications, with 1,195 manually annotated objects selected from 82,717 Blendkit models across 12 category groups. Supplying the target part deco...
  </details>

- **2026-12-21** — Jioh Jung — [Shared Maps, Thin Veneers, and Pinpoint Switches: The Internal Geometry of Meaning, Alignment, and Surgical Control in Language Models](http://arxiv.org/abs/2612.33897v1)
  <details><summary>📄 Abstract</summary>
  Why do independently trained language models converge on shared internal maps of human concepts while refusing to share neurons, steering vectors, or key--value (KV) caches---and why can safety alignment be peeled away through barely one percent of coordinates while single parameters at boundaries act as sharp switches? We show that three geometric regimes coexist inside one transformer residual stream. In the bulk interior, capacity optimization packs unrelated concepts orthogonally, preserving...
  </details>

- **2026-12-21** — Niloofar Mireshghallah, Charlie George, Brian Jabarian — [Existential Risk Misalignment in AI Delegation: Inference Failures, Communication Gaps, and Competitive Incentives](http://arxiv.org/abs/2612.33857v1)
  <details><summary>📄 Abstract</summary>
  Would AI agents trade off economic growth and existential risk like their human principals? We extend the growth vs existential risk framework from Jones (2024) to AI delegation, and examine 1.3+ million agentic decisions in simulated environments. We distinguish three channels of misalignment. First, as people grow richer, some agents accept more mortality risk than their principals would. Given only a verbal description of the principal's preferences, one model approves 10 of 24 projects at le...
  </details>

- **2026-12-21** — Jung-Sun Lee, Ha-Na Jo, Seung-Han Kim — [Transferring EEG-Aligned Visual Geometry to Unseen Concepts](http://arxiv.org/abs/2612.33841v1)
  <details><summary>📄 Abstract</summary>
  Neural supervision can reshape visual representations to align with human neural responses, but generalization to unseen concepts remains unclear. We investigate this by adapting the representational geometry of frozen visual encoders to electroencephalogram (EEG) responses. Residual bottleneck adapters are trained on cached CLIP, SigLIP, and DINOv3 features while visual backbones and EEG preprocessing remain fixed. Supervision matches pairwise concept similarities rather than predicting EEG sig...
  </details>

- **2026-12-21** — Vivien Cheng, Jerry Liu, Stuart H. Sul et al. — [Plato's Key: The Shared Geometry of Language Models](http://arxiv.org/abs/2612.33762v1)
  <details><summary>📄 Abstract</summary>
  The Platonic Representation Hypothesis posits that independently trained neural networks converge toward a shared representation of reality. If so, can a simple affine map enable one frozen large language model (LLM) to use another's hidden state as its own during inference? We introduce Plato's Key, a closed-form affine map between a donor and a recipient LLM consisting only of centering, orthogonal alignment, and uniform scaling. Across 12 base LLMs spanning eight families and 1.5B-27B paramet...
  </details>

- **2026-12-21** — Maoheng Li, Tao Li, Ling Zhou et al. — [EmoSafe: Specification-Driven Automated Testing of Socio-Emotional Safety in Embodied Agents](http://arxiv.org/abs/2612.33970v1)
  <details><summary>📄 Abstract</summary>
  Embodied agents that perform physical tasks around humans must satisfy both physical safety constraints and socio-emotional safety requirements: safety-relevant behavioral requirements that protect human autonomy, consent, comfort, and interpersonal boundaries. Whether actions may continue, must halt, or may resume depends on current cues and the interaction history. Current evaluations examine physical hazards, preconditions, and social-norm compliance over planned actions, but provide limited ...
  </details>

- **2026-12-21** — Niclas Dern, Shengrui Lyu, Kamal Ndousse — [Vision-Language Judges Prevent Reward Hacking in Robot Manipulation RL](http://arxiv.org/abs/2612.33811v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) is a major part of the training pipeline of the most powerful models today. However, designing good RL environments is hard, and models often find creative ways to achieve high reward without fulfilling the designer's intent, known as reward hacking. This poses a major risk to the safety of AI systems. A natural countermeasure, so far studied only for language models, is to let a trusted model judge each rollout during training and intervene, e.g., by penalizing or di...
  </details>

- **2026-12-20** — Shuheng Cao, Ruiqi Chen, Renjie Cao et al. — [PAVER: Turning Multi-LLM Agreement into Higher-Yield Biomedical Review Queues](http://arxiv.org/abs/2612.33629v1)
  <details><summary>📄 Abstract</summary>
  Multi-LLM extraction often surfaces more biomedical entity candidates than experts can review, making review order consequential. Raw vote counts tie distinct candidates, while strict consensus drops valid minority mentions. We introduce PAVER (Panel-Aware Verification for Entity Review), a lightweight supervised scorer combining panel support with gold-free candidate metadata (mention form, surface availability, and entity type) to predict corpus-convention compatibility. On our five-corpus ben...
  </details>

- **2026-12-20** — Marcus Gawronsky, Chun-Sung Huang — [Beyond Sentiment: Common Risk Factors from Language-Model Representations](http://arxiv.org/abs/2612.33508v1)
  <details><summary>📄 Abstract</summary>
  A single headline announcing higher oil prices can be good news for producers and bad news for airlines, so firms can share an economic topic while carrying opposing risk exposures. Without using historical returns, we recover factor-mimicking portfolio weights by applying optimal transport to prior-year language-model representations and extracting ten Spectral Peer Factors from the resulting barycentric peer graph. Across 100 U.S.-listed equities from 2018 to 2026, these portfolios carry no si...
  </details>

- **2026-12-20** — Yahel Uffenheimer, Omri Weinstein — [Efficient Calibration via Rejection Sampling](http://arxiv.org/abs/2612.33043v1)
  <details><summary>📄 Abstract</summary>
  *Exponential Tilting* (ET) is a classical technique for model calibration, alignment and reward maximization. For a given statistic (reward) function $f$, ET transforms a base model distribution $Q$ via the multiplicative update rule $Q^α\propto Q\cdot \exp(α\cdot f)$. Braverman et al. (ICML 2020) showed that fitting $α$ to minimize cross-entropy loss against some reference distribution, ensures the tilted model does not lose quality, while maximizing the *average* value of $f$. Unfortunately, E...
  </details>

- **2026-12-20** — Xinlong Xu, Yoshua Y. Li — [A Shared Causal Interface for Variable Binding Across Language Model Architectures](http://arxiv.org/abs/2612.32943v1)
  <details><summary>📄 Abstract</summary>
  Independently trained language models share compatible geometry for static factual knowledge, yet dynamic working memory (binding entities to mutable contextual roles) relies on low-rank representations whose underlying circuits vary across architectures. We ask whether independent models still converge on a shared causal interface for updating contextual state. Using role-contrast Procrustes alignment ($Φ_{\mathrm{bind}}$), a closed-form scaled-orthogonal map fitted to residual differences for ...
  </details>

- **2026-12-20** — Haomin Zuo, Qiyang Zhou, Li Shen — [How Should We Loop a Video Diffusion Transformer?](http://arxiv.org/abs/2612.32796v1)
  <details><summary>📄 Abstract</summary>
  A video diffusion transformer can spend its com- putation revisiting a noisy clip within a denoising step or taking more steps at progressively lower noise levels. Reusing blocks makes the first op- tion attractive under a parameter budget, but when should each block revisit the video, and what does it contribute on its return? We test three ways to visit six blocks twice and find that the best order depends on the objective. Immediate reuse best preserves the input image, two intervening calls ...
  </details>

- **2026-12-20** — Tien Dang, Truong-Son Hy — [PathMambaVLM: Mamba-Driven Token Compression for Whole-Slide Pathology Vision-Language Models](http://arxiv.org/abs/2612.32705v1)
  <details><summary>📄 Abstract</summary>
  Whole-slide images (WSIs) in computational pathology contain tens of thousands of tissue patches, far exceeding what contemporary multimodal large language models (MLLMs) can process within a practical memory and compute budget. Existing slide-level vision-language models pass a variable number of visual tokens proportional to the input patch count into the language model, directly coupling the inference cost to slide size. We propose PathMambaVLM, a Mamba-based encoder that compresses an arbitr...
  </details>

- **2026-12-20** — Quan Dao, Mamshad Nayeem Rizve, Prem Seetharaman et al. — [Pixel Perceiver: Turning Latent Video Diffusion Transformers into Pixel-Space Generators](http://arxiv.org/abs/2612.32684v1)
  <details><summary>📄 Abstract</summary>
  Video diffusion models generate in the latent space from a separately trained autoencoder. Therefore, their outputs can never be sharper than what autoencoder reconstructs. Although generating raw pixels removes this ceiling, pixel-space models learn semantics slowly and training pixel video from scratch is extremely expensive. We instead turn a pretrained latent video model into a pixel-space model, keeping its semantic and temporal knowledge while dropping the autoencoder. Our Pixel Perceiver ...
  </details>

- **2026-12-20** — Ranyi Luo, Yuanyuan Deng, Songgaojun Deng — [Diagnosing Information Dependence in Time-Series--Text Alignment](http://arxiv.org/abs/2612.33178v1)
  <details><summary>📄 Abstract</summary>
  Time-series--language models align numerical time series with natural language, enabling tasks such as retrieving a series from a description or answering questions about its patterns. They are typically evaluated by aggregate retrieval or question-answering scores, showing whether a model succeeds but not what information supports that success. For example, in a reproduced evaluation of CLaSP, a contrastive model for retrieving time series from text, a randomly initialized model scores as high ...
  </details>

- **2026-12-20** — Zhancheng Guo, Congren Dai, Shangda Wu et al. — [MUUNE: Towards Fine-Grained Full-Song Music Retrieval with Multimodal Large Language Models](http://arxiv.org/abs/2612.33049v1)
  <details><summary>📄 Abstract</summary>
  Music retrieval requires correspondence between complete songs and diverse linguistic expressions, together with recognition of multiple levels of musical attributes, including style, instrumentation, vocals and music theory. Existing methods make substantial progress in short-clip alignment, but preserving full-song detail, understanding complex queries and constructing high-quality supervision remain key challenges. We present MUUNE (MUsic UNderstanding Embedding), which combines music-text da...
  </details>

- **2026-12-19** — Saed Alqaraleh, A. H. Abdul Hafez — [When does sequence alignment still matter? Exact coarse-to-fine alignment of repeated vehicle drives, from HOG to foundation-model descriptors](http://arxiv.org/abs/2612.32570v1)
  <details><summary>📄 Abstract</summary>
  Vehicles that repeat a route can localise a new drive by aligning it to a stored drive of that route. Foundation-model place-recognition descriptors now match single images across strong appearance change, raising the question of whether sequence alignment is still worth its cost. We revisit a minimum-cut formulation of this alignment, show that its energy is a chain, and minimise it exactly over the whole drive by dynamic programming at a coarse and a fine resolution. On a year of drives along ...
  </details>

- **2026-12-19** — Zesheng Shi, Yuxuan Zhou — [Depth-Shallow Alignment: Diagnosing Safety Blind Spots in Recurrent-Depth Models](http://arxiv.org/abs/2612.32260v1)
  <details><summary>📄 Abstract</summary>
  Recurrent-depth language models reuse one weight set across \textit{d} passes, turning inference-time depth into a deployment-time knob; whether safety alignment survives at every depth has not been measured. It does not: alignment edits concentrate in the first generated token (first-token KL is 3.1--7.0$\times$ the tail) and leave the shallowest, cheapest depth the least protected: depth-restricted DPO reaches 12.4\% mean ASR at \textit{d}=1 versus $\le$1.5\% at \textit{d}=2--4. A 2$\times$2 f...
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


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 44 papers

- **2026-12-21** — Jing Liu, Toshiaki Koike-Akino, Ye Wang et al. — [Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration](http://arxiv.org/abs/2612.35284v1)
  <details><summary>📄 Abstract</summary>
  Agentic manipulation policies (AMP), in which a frontier model stays in the control loop and commands the robot through code and tools, have recently achieved strong results, and with a persistent memory they can learn from experience without weight updates. We applied such agents to a humanoid task: rotating a face-down tabletop on a bench while keeping it flat and supported. In our run, AMP with generated fixed skills turned the tabletop 21$^\circ$ of the required 90$^\circ$, and AMP with adap...
  </details>

- **2026-12-21** — Zhijing Yang, Jiahan Chen, Jiasheng Xue et al. — [PhysCAD: physics-grounded text-to-CAD benchmarking and preference optimization](http://arxiv.org/abs/2612.35089v1)
  <details><summary>📄 Abstract</summary>
  Large language models have enabled Text-to-CAD systems that generate editable parametric models from natural-language descriptions. However, these systems are evaluated mainly in terms of program executability, geometric similarity, or visual plausibility. It therefore remains unclear whether a generated model can enter a simulation workflow and remain structurally reliable under load. We present PhysCAD, a framework in which a single pipeline, comprising program execution, volumetric meshing, a...
  </details>

- **2026-12-21** — Yanting Li, Lei Wang, Wen-Cai Ye et al. — [Double Blindness and Parsimony in Heterogeneous Molecular Ensembles under Scaffold Shift](http://arxiv.org/abs/2612.34657v1)
  <details><summary>📄 Abstract</summary>
  Scientific machine learning routinely combines foundation models, neural networks, and tabular learners, yet ensembling heterogeneous predictors under structured shift remains poorly understood. Drug-discovery ADMET assays exemplify this regime, with discrete Bemis-Murcko scaffold shifts, incompatible scales, and shifting paradigm dominance. We diagnose why standard heuristics fail here and establish two structural principles governing reliability and complexity. First, we uncover double blindne...
  </details>

- **2026-12-21** — Chaehee Song, Seokil Ham, Wonjun Lee et al. — [The Relevance Trap: Self-Confirmation Drives Hallucination in Visual Token Pruning](http://arxiv.org/abs/2612.34553v1)
  <details><summary>📄 Abstract</summary>
  Visual token pruning reduces the inference cost of multimodal large language models by keeping only a subset of visual tokens, and instruction relevance is widely regarded as an effective criterion for selecting them. We identify a counterintuitive failure mode of this criterion, which we call self-confirmation. Even when the queried object is absent, high-relevance tokens may capture query-aligned cues while broader scene context is discarded, leaving the model with evidence biased toward the q...
  </details>

- **2026-12-21** — Jun Rao, Xuebo Liu, Haotian Yan et al. — [A Data-Centric Perspective on the Lifecycle of Large Language Models](http://arxiv.org/abs/2612.34128v1)
  <details><summary>📄 Abstract</summary>
  Data decisions shape every stage of large language model (LLM) development, from pretraining corpora to the external context retrieved during inference. This survey organizes data-centric LLM research around three operational questions: what data resources or environments are available, how examples are created or selected, and how the model consumes them. These questions define a three-tier framework comprising Data Substrates, Data Creation and Selection, and Data Ingestion Strategies. We appl...
  </details>

- **2026-12-21** — Jingwu Tang, Xingzhi Guo, Chen Henry Wu et al. — [Judging the Thinking Pattern Enables Self-Distillation on Hard Reasoning Tasks](http://arxiv.org/abs/2612.35406v1)
  <details><summary>📄 Abstract</summary>
  Self-distillation has emerged as a strong alternative to reinforcement learning with verifiable rewards (RLVR). A self-teacher with privileged information (e.g., a reference solution) provides dense token-level supervision on hard problems where RLVR rarely receives positive reward. In practice, however, on-policy self-distillation (on-policy SD) often fails on long chain-of-thought tasks such as mathematical reasoning. Privileged information induces a distribution gap -- the teacher reasons ver...
  </details>

- **2026-12-21** — Keqin Wang, Tao Zhong, Yulong Yang et al. — [Equivariance Begins at the Source: Characterizing Compatible Sources for Generative Robot Policies](http://arxiv.org/abs/2612.35371v1)
  <details><summary>📄 Abstract</summary>
  Equivariant transport alone does not guarantee an equivariant manipulation policy. A compatible source distribution--one that transforms consistently with the observation--is required. We show that, under an invertible equivariant flow, the policy inherits the source's equivariance error exactly and therefore cannot correct an incompatible source. In particular, the commonly used isotropic Gaussian centered at the world-frame origin is not translation-equivariant--the KL divergence between the s...
  </details>

- **2026-12-21** — Jiachen Zhang, Kexin Chen, Wei Cheng et al. — [FoCo-WAM: Force-Enhanced Counterfactual World Action Models for LLM-Based Robot Agents](http://arxiv.org/abs/2612.34891v1)
  <details><summary>📄 Abstract</summary>
  Fine-grained manipulation is often decided by millimeters, yet robot agents built on large language models (LLMs) plan mainly from images and observe contact forces only after an action has failed. We introduce FoCo-WAM, a force-enhanced counterfactual world action model that equips an LLM planner with physical foresight before acting. Given a proposed motion, FoCo-WAM predicts how contact forces and physical outcomes (such as jamming, slip, or obstructed motion) will change relative to holding ...
  </details>

- **2026-12-21** — Syed Mohammed Danish, Rishubh Parihar, R. Venkatesh Babu — [One Object, Many Forms: Equivariant Object Representations in Vision Foundation Models via Post-Training](http://arxiv.org/abs/2612.35491v1)
  <details><summary>📄 Abstract</summary>
  Vision foundation models trained via self-supervised learning learn powerful semantic representations, yet their robustness to spatial and contextual changes in objects remains poorly understood. In this work, we study foundation model equivariance under object identity-preserving transformations (IP transformations) - operations that alter an object's 3D position, orientation, background, or scene composition. To systematically evaluate this, we introduce ObjectIP-Bench, a diverse benchmark of ...
  </details>

- **2026-12-21** — Van-Truong Le, Huy Tien Nguyen, Tung Le — [When Accuracy Misleads: Distribution Sensitivity and Metric Reliability in Training-Free Fact Verification](http://arxiv.org/abs/2612.35199v1)
  <details><summary>📄 Abstract</summary>
  Training-free fact verification with frozen large language models (LLMs) is commonly evaluated using aggregate classification accuracy. However, class imbalance can reward prediction-prior shifts toward majority classes rather than genuine multi-class discrimination. We conduct an evaluation-robustness audit on AVeriTeC using paired claim-level predictions from seven prompting configurations and five-seed replications for selected configurations. Our analyses include class-balanced subsampling, ...
  </details>

- **2026-12-21** — Florian Delberghe, Simona Turco, Zimei Lin et al. — [Segmentation and Classification of Breast Lesions Using Promptable Models](http://arxiv.org/abs/2612.34848v1)
  <details><summary>📄 Abstract</summary>
  Purpose: Automated segmentation can help reduce observer dependency in ultrasound acquisitions of breast lesion. This could provide more quantitative shape descriptors, which can be used for diagnosis. As fully automatic models tend to generalize poorly, we evaluate instead the promptable ultrasound foundation model UltraS4M, which segments lesions from four prompt points placed at the ends of a lesion's major and minor axes. This stands in for calipers placed on ultrasound images to measure les...
  </details>

- **2026-12-21** — Alam Noor, Mohamed Daoudi, Muhammad Ali Farooq — [Fairness-Auditable Lightweight Emotion GraphNet for Real-Time Affective Human-Robot Interaction](http://arxiv.org/abs/2612.34701v1)
  <details><summary>📄 Abstract</summary>
  FER models for affective human--robot interaction (HRI) are typically large, resolution-hungry, and demographically unaudited. We answer affirmatively with EmoGraphNet. Its building blocks are a landmark-graph GATv2 backbone, dataset bias metrics (ENS, SEI, Cramér's $V$, Ducher's $Z$), and group-balanced resampling, each build on prior work; our contribution is their \emph{integration} into one deployable system that closes the measure$\rightarrow$mitigate loop, and the experimental finding that...
  </details>

- **2026-12-21** — Steffen Castle, Maximilian Dustin Nasert, Christopher Ebert et al. — [Detecting Contextual Hallucinations by Pooling and Probing Attention-Head Outputs](http://arxiv.org/abs/2612.34434v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-augmented language models can produce claims that are unsupported by their supplied context, motivating methods for detecting contextual hallucinations. Prior work has shown that truthfulness and hallucination can be predicted from internal model representations, suggesting that these failures leave detectable signatures within the model. Building on linear probing methods for truthfulness, we pool each attention head's current-value contributions across generated positions into a resp...
  </details>

- **2026-12-21** — Debashis Saha, Sagnik Ray, Satyaki Manna et al. — [The quantum state is arbitrarily close to being real in sufficiently large-dimensional Hilbert spaces: A $ψ$-ontology theorem without auxiliary assumptions](http://arxiv.org/abs/2612.34376v1)
  <details><summary>📄 Abstract</summary>
  In a $ψ$-epistemic ontological model, quantum states represent mere knowledge of an underlying reality, so the indistinguishability of nonorthogonal states can be attributed to the overlap of their probability distributions over ontic states. Existing no-go theorems for $ψ$-epistemic models that rely on no auxiliary assumptions do not conclusively rule out such an explanation, since they bound the epistemic overlap only for pairs of states whose quantum overlap also tends to zero. Here we prove ...
  </details>

- **2026-12-21** — Wenhao Li, Changfeng Sun, Yuhao Wei et al. — [StateVLA: Persistent 3D State Learning for Geometry-Grounded Vision-Language-Action Models](http://arxiv.org/abs/2612.34336v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in Vision-Language-Action (VLA) models have enabled robotic agents to integrate multimodal understanding with precise action execution. However, existing 3D VLA models rarely preserve metric geometry throughout policy inference. Point clouds serve mainly to render multi-view images, after which reasoning proceeds over RGB tokens, leaving a geometry bottleneck between 3D perception and action prediction. We propose StateVLA, a geometry-grounded VLA model that bridges this gap with...
  </details>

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

- **2026-12-20** — Hariseetharam Gunduboina, Biplab Banerjee — [Remember Before You Sharpen: Memory-Routed Test-Time Prompt Tuning for Calibrated VLMs](http://arxiv.org/abs/2612.33449v1)
  <details><summary>📄 Abstract</summary>
  Test-Time Prompt Tuning (TPT) adapts Vision-Language Models (VLMs) at inference without any labelled target data, yet its standard entropy-based objective treats every test sample identically: it sharpens predictions indiscriminately, producing overconfident errors on ambiguous or out-of-distribution inputs and degrading confidence calibration. We present CR-TPT (Continuously Routed Test-Time Prompt Tuning), a calibration-aware framework that replaces this one-size-fits-all strategy with two com...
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


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 21 papers

- **2026-12-21** — Emanuela Gallinelli, Federico Emre Gualano, Fabio Massimo Zanzotto — [When Retrieval Becomes Authority: Measuring and Mitigating Epistemic Drift in Retrieval-Augmented Generation](http://arxiv.org/abs/2612.34833v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-Augmented Generation (RAG) grounds Large Language Models in external documents, and RAG evaluation accordingly asks whether models reproduce retrieved information faithfully. We ask a different question: whether they should. When retrieved sources are biased, pseudoscientific, or misleading, a faithful answer can turn unreliable content into the model's own conclusion. We call this failure retrieval-induced epistemic drift: a shift of the model's final factual stance toward unsupported...
  </details>

- **2026-12-21** — Callin M. Switzer, Juan Pablo De la Cruz Weinstein — [RAG over Compiled LLM-Wikis vs. Raw Documents: Per-Stage Failure Attribution and Cost-Scaling](http://arxiv.org/abs/2612.35420v1)
  <details><summary>📄 Abstract</summary>
  An LLM-wiki is a set of cross-referenced topic pages an LLM agent compiles from documents. We tested whether retrieving from an LLM-wiki improves answer quality and lowers query cost. We measured answer quality as claim recall, the fraction of reference facts present in an answer. We attributed each missing fact to its first failing stage among sources, compilation, retrieval, and answer generation. We built wikis from 150 to 600 EnterpriseRAG-Bench documents with Claude Sonnet 4.6 and Qwen3-32B...
  </details>

- **2026-12-21** — Zeno Geradts — [When Agent Records Cannot Identify an Origin: Observational Equivalence, Evidence Dependency and Evaluative Reporting in Multi-Agent Incident Forensics](http://arxiv.org/abs/2612.35142v1)
  <details><summary>📄 Abstract</summary>
  Autonomous multi-agent systems built on large language models delegate tasks, spawn subordinate agents, exchange intermediate claims and propagate compromised states. After an incident, the surviving records may be incomplete, mutually dependent, false, or cryptographically intact without preserving the causal origin of the event. We ask a question that precedes any attribution algorithm: when can the surviving evidence distinguish competing causal histories, and how should a forensic scientist ...
  </details>

- **2026-12-21** — Rui Deng, Ziqi Li, Mingshu Wang — [XPFN: Learning Zero-Shot Tabular Prediction and Explanation from Prior-Sampled Response Functions](http://arxiv.org/abs/2612.34571v1)
  <details><summary>📄 Abstract</summary>
  Tabular foundation models (TFMs) make predictions in a single forward pass, but explaining these predictions still relies largely on expensive post-hoc attribution. Extending the prior-data fitted network (PFN) paradigm from prediction to explanation is a promising alternative, as it would let a TFM itself act as a cross-task Shapley estimator. However, the cost and error of generating attribution supervision have kept such models far below the pretraining scale of TFMs. We introduce XPFN, a TFM...
  </details>

- **2026-12-21** — Xin Guo, Huajie Chen, Qianyu Chen et al. — [PACT: Watermarking Jev-like Decision Models via Private Semantic Conventions](http://arxiv.org/abs/2612.34308v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are now built into applications and agents that make small decisions, such as where to route a request. System One models such as Jev are trained for these decisions: an application asks the model questions and acts on the answers. A third party may illegally obtain an owner's model and deploy it in its own application. The owner then needs to verify whether a suspicious application uses this model. Most existing watermarking methods verify whether a model gives spec...
  </details>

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


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 3 papers

- **2026-12-20** — Siddhartha Datta, Naman Goel, Reuben Binns et al. — [Proactive Machine Unlearning](http://arxiv.org/abs/2612.33032v1)
  <details><summary>📄 Abstract</summary>
  We introduce Proactive Unlearning, a framework for anticipatory unlearning in personalised language models. Unlike reactive approaches, our method integrates unlearning intent prediction into inference- and training-time pipelines. An auxiliary model flags interactions likely to require future exclusion. At inference-time, this enables selective context filtering and in-context forgetting. At training-time, we isolate high-risk data using LoRA adapters, allowing targeted removal without affectin...
  </details>

- **2026-12-20** — Yiwen Liang, Qiufeng Li, Shikai Wang et al. — [TrustRTL: Trustworthy RTL Code Generation Through Domain-Specific LLM Unlearning](http://arxiv.org/abs/2612.32734v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have shown great potential for accelerating digital hardware design through automated register-transfer-level (RTL) code generation. Yet, once an RTL-specialized LLM is fine-tuned, removing the influence of specific training records remains challenging: retraining is costly, while existing unlearning methods substantially degrade RTL generation quality because they suppress design-specific content and reusable hardware description language (HDL) structures alike. To ...
  </details>

- **2026-12-18** — Seonhye Park, Junehyung Kim, Sanghak Oh et al. — [Unlearning Mimicry Attack: On the Limits of Black-Box Unlearning Verification](http://arxiv.org/abs/2612.30059v1)
  <details><summary>📄 Abstract</summary>
  Machine unlearning promises to make a deployed model forget a user's records, but the procedure runs inside the provider's infrastructure, so the party requesting deletion can check only what the prediction API returns. The auditing methods proposed for unlearning read that behavior on the assumption that the provider ran the procedure it claims to have run, and we show what an audit is left with when it does not. We introduce the Unlearning Mimicry Attack (UMA), which lets a dishonest provider ...
  </details>


### 📂 benchmark
*安全评测与基准 / Safety Benchmarks & Evaluation* — 2 papers

- **2026-12-21** — Pengteng Li, Ruxue Wen, Xijie Wang et al. — [SafeRobo: Real-World Data for Training Generalist Robots in Safe Manipulation](http://arxiv.org/abs/2612.35137v1)
  <details><summary>📄 Abstract</summary>
  Embodied foundation models are advancing rapidly, yet learning safe physical behavior remains constrained by the scarcity of large-scale real-world robot data that connect risk handling with task execution. We introduce SafeRobo, the first real-world safety dataset for robot manipulation. To establish a consistent basis for SafeRobo, we develop a manipulation safety framework that specifies the physical risks to address and the expected robot responses. SafeRobo comprises 500 hours of real-world...
  </details>

- **2026-12-20** — Yucheng Du, Yi Nian, Mingyang Wu et al. — [Beyond Safety Scores: Safety Gains Can Hide Language and Validity Losses](http://arxiv.org/abs/2612.32717v1)
  <details><summary>📄 Abstract</summary>
  LLM safety research has largely focused on English, even though these models are used across languages. Beyond English, however, safety interventions can raise safety scores while producing invalid responses, such as answering in the wrong language or generating unusable content. Evaluating safety and response validity separately hides whether a single response satisfies both. We introduce an executable evaluation protocol that compares paired responses with and without an intervention, evaluati...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 8 papers

- **2026-12-21** — Yu Dai, Mingjie Bao, Zhenlong Man et al. — [SoK: Listen, Reason, Bypass -- Revisiting Audio CAPTCHA Security in the Era of Large Audio-Language Models](http://arxiv.org/abs/2612.34134v1)
  <details><summary>📄 Abstract</summary>
  Audio CAPTCHAs provide an accessible alternative to visual CAPTCHAs, while traditional transcription-based CAPTCHAs have been broken by automatic speech recognition (ASR). Recent designs improve resistance to ASR-based attacks through adversarial interferences or reasoning-based tasks; however, the emergence of large audio-language models (LALMs) challenges these designs by combining audio perception, instruction following, and reasoning capabilities.   We present the first systematic study of a...
  </details>

- **2026-12-21** — Feng Gao, Yuelong Zhu — [From Data to Physics to Emergence: A Three-Tier Taxonomy of Artificial Intelligence](http://arxiv.org/abs/2612.34982v1)
  <details><summary>📄 Abstract</summary>
  Contemporary artificial intelligence (AI) spans distinct paradigms -- large language models learning statistical patterns from data, physics-guided systems embedding natural laws, and whole-brain emulations replicating biological neural architecture -- yet existing taxonomies classify systems by capability, mechanism, or domain, overlooking the ontological source of intelligence. We propose a three-tier taxonomy by epistemic foundation: Data Intelligence (statistical correlation), Physical Intel...
  </details>

- **2026-12-21** — Namwoo Kim, Yoonjin Yoon — [Conditional Gains from Large Language Model Responses in Estimating Depressive Symptoms among Older Adults](http://arxiv.org/abs/2612.34799v1)
  <details><summary>📄 Abstract</summary>
  As populations age, understanding how depressive symptoms vary across demographic subgroups is increasingly important for public health planning, yet collecting sufficient survey data remains costly and time-consuming. We examined whether and under what conditions large language model (LLM)-generated responses are useful as predictors in survey-based estimation. Using a large health survey of older adults in Korea, we generated PHQ-9 responses from individual demographic and health profiles and ...
  </details>

- **2026-12-21** — Jaehyeong Jeon, Seunghyun Lee — [Improving LLM-Based Hierarchical Text Classification via Class Profiling and Disambiguation](http://arxiv.org/abs/2612.34195v1)
  <details><summary>📄 Abstract</summary>
  Hierarchical Text Classification (HTC) provides an interpretable, human-aligned framework for organizing large-scale data into structured taxonomies. While recent LLM-based zero-shot approaches offer flexibility, relying solely on taxonomy semantics fails to capture the nuanced criteria that distinguish fine-grained classes. In this work, we propose Hierarchical Text Classification via Class Profiling and Disambiguation (HCPD), a framework that grounds LLM inference in class knowledge extracted ...
  </details>

- **2026-12-20** — Isha Chaturvedi, Rhys Llewellyn-Jones, Sage Rain Schaffer — [PeerCoT: Structured Multi-Agent Chain-of-Thought Collaboration for Error Localization in LLM Reasoning](http://arxiv.org/abs/2612.32906v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM) agents exhibit emergent reasoning abilities through debate, critique, and self-reflection. However, most multi-agent systems only exchange final outputs between agents, which limits transparency and hinders the ability to diagnose and improve reasoning processes. PeerCoT introduces a structured and symmetric Chain-of-Thought (CoT) exchange protocol. In this system, peer agents transparently share reasoning traces, provide labeled critiques, and perform minimal-edit rev...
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


### 📂 other
*其他安全相关 / Other Security-Related* — 201 papers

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

- **2026-12-21** — Huihui Xu, Lei Chen, Pengcheng Chen et al. — [med-e1: Towards Building Action Infrastructure for Medical Agents by Recursive Self-Improvement](http://arxiv.org/abs/2612.35112v1)
  <details><summary>📄 Abstract</summary>
  Tackling a clinical task often requires a medical agent to consult reference sources and to judge whether their recommendations apply to the patient at hand. The sources, the tools that reach them and the clinical skills that guide their use form the agent's action infrastructure. However, building and maintaining such infrastructure by hand becomes impractical as an agent covers more specialties and tasks. To address this, we present med-e1, a plugin library that pairs stepwise clinical skills ...
  </details>

- **2026-12-21** — Martino M. L. Pulici, Diego Rincon-Yanez, Wilma J. Schmidt et al. — [Form, Definitions, Structure: What an Ontology Adds for Small Language Models on Manufacturing Logs](http://arxiv.org/abs/2612.34915v1)
  <details><summary>📄 Abstract</summary>
  Open small language models can turn shop-floor text into a knowledge graph inside the plant, usually grounded by the domain's ontology in their prompt; how much the ontology itself adds, beyond the names of its terms, is rarely isolated. We measure it on the CiP-DMD production logs, where five open models of at most 10B parameters map each entry to its actions and components; each model, prompted in three styles, receives the ontology's names or the full ontology and is scored on real rows, on p...
  </details>

- **2026-12-21** — Erenkai Zhu, Yang Li, Xiaoxing Wang et al. — [NullSlot: Open-World Modular LLMs with Hot-Swappable Parametric Extensions](http://arxiv.org/abs/2612.34879v1)
  <details><summary>📄 Abstract</summary>
  Deployed LLMs must serve evolving skills and policies that can be addressed, replaced, and removed independently without harming base behavior. Prepending retrieved manuals inflates prompts and latency. Fine-tuning or merging harms base tasks and needs retraining to remove skills, while existing routers either need retraining on edits or struggle to revert to the base model on unrelated or removed queries cheaply. Doing this without external retrievers or retraining requires keeping the layers t...
  </details>

- **2026-12-21** — Tongqing Chen, Hang Wu, Jiasen Wang et al. — [PARIS: A Physical Agent-in-the-Loop Recursive Improvement System for High-Precision Robotic Manipulation](http://arxiv.org/abs/2612.34830v1)
  <details><summary>📄 Abstract</summary>
  Pretrained vision-language-action (VLA) policies handle routine manipulation, while precision-critical stages often require corrective experience. We introduce PARIS, a physical agent-in-the-loop recursive improvement system that connects on-demand teaching to teacher-free deployment. A phase classifier trained on human warmup annotations switches between the VLA and a lightweight RL Token (RLT) policy during online training and deployment. A separate request head asks for help at difficult RLT ...
  </details>

- **2026-12-21** — Hyojun Ahn, Emily Jimin Roh, Hyowoon Seo et al. — [ORACLE: Offline Reinforcement Learning for Agentic RAG with Cost-Aware Lyapunov Control in Education](http://arxiv.org/abs/2612.34804v1)
  <details><summary>📄 Abstract</summary>
  Operators of agentic retrieval-augmented generation (RAG) tutors need to set an average serving-cost target per query, yet reinforcement-learning controllers for agentic RAG take no such target. We introduce ORACLE (Offline RL for Agentic RAG with Cost-aware Lyapunov control in Education), which updates a Lagrangian cost weight from overrun across queries at deployment through a Lyapunov queue. Trained offline with implicit Q-learning on a classroom tutor's logs from roughly 1,500 undergraduates...
  </details>

- **2026-12-21** — Shuochuan Li, Dong Wang, Patanamon Thongtanunam et al. — [RAVEN: Repository-Aware Code Review via Context Navigation and Reusable Review Knowledge](http://arxiv.org/abs/2612.34761v1)
  <details><summary>📄 Abstract</summary>
  Code review is a crucial practice for ensuring software quality, motivating extensive research on automated code review. Recent advances in code agents have further extended automated code review from analyzing isolated code changes to actively exploring repository-level context. However, existing agentic approaches rely on incremental, tool-based exploration and mainly use model parametric knowledge or predefined review rules. Such exploration driven by locally observed evidence may overlook cr...
  </details>

- **2026-12-21** — Han Qi, Wenhao Ding, Shuhong Zheng et al. — [Do World Models Help Vision Language Models Anticipate Driving Risks](http://arxiv.org/abs/2612.34715v1)
  <details><summary>📄 Abstract</summary>
  Anticipating hazards gives autonomous vehicles time to respond and requires both semantic scene understanding and prediction of how interactions may evolve. Vision-language models (VLMs) offer semantic reasoning, while world models (WMs) learn to predict future observations or representations. We investigate whether combining these capabilities improves driving safety assessment and which predictive representations are most useful. Our study covers a broad range of WMs, including generative, lik...
  </details>

- **2026-12-21** — Peisong Wang, Aochuan Chen, Fangwen Mu et al. — [Beyond Code Generation: Evaluating LLM Agents' Software Engineering Capabilities via Board Game Digitization](http://arxiv.org/abs/2612.34655v1)
  <details><summary>📄 Abstract</summary>
  Evaluating whether LLM coding agents can build complete, stateful software systems from dense written specifications remains a critical challenge in software engineering. Existing coding benchmarks primarily focus on short-program synthesis or repository repair, leaving open how faithfully agents implement interdependent rules that only interact over long execution histories. Systematically testing such interactions is also difficult because untargeted execution rarely reaches deep, rule-specifi...
  </details>

- **2026-12-21** — Joonyoung Park, Se Hee Kim, Hyunji Huh et al. — [Whose Abilities, Whose Accountability?: Understanding ADHD Software Developers' Strengths, Burdens, and Steadiness in Vibe Coding](http://arxiv.org/abs/2612.34561v1)
  <details><summary>📄 Abstract</summary>
  ADHD software developers' traits often surfaced as difficulties in conventional programming, where progress requires continuous attention across every step of implementation. Vibe coding delegates implementation to AI agents, shifting programming from writing code to setting directions and orchestrating agent work. This reorganization of programming work raises the question of how vibe coding interacts with ADHD traits. Using 3-day diaries and interviews with 19 ADHD software developers, we foun...
  </details>

- **2026-12-21** — Lirong Yi, Gregory Gay, Philipp Leitner — [Source-Level Static Performance Estimation Through Assembly-Supervised Learning](http://arxiv.org/abs/2612.34470v1)
  <details><summary>📄 Abstract</summary>
  AI coding agents write a growing share of code, and the code they generate is suspected to have performance problems more often than human-written code. Benchmarking every candidate an agent produces is too slow, and static analyzers such as llvm-mca, which estimate instructions per cycle (IPC) from compiled assembly, need code that compiles, which an agent's drafts often do not. We ask whether a model can estimate the static IPC that llvm-mca reports from C source alone, as a fast performance s...
  </details>

- **2026-12-21** — Mahfuz Rahman, Devindi Madubhashini Dissanayake Adikaramge, Vajisha Wanniarachchi et al. — [Automated Clinical Summary Generation from interRAI Assessments Using Large Language Models: A Multi-Method Evaluation of Quality, Safety, and Equity](http://arxiv.org/abs/2612.34436v1)
  <details><summary>📄 Abstract</summary>
  interRAI assessments are mandated for all publicly funded home and residential aged care in New Zealand. Each includes hundreds of item responses and algorithm-generated scores, a complex record that is difficult for non-specialists to interpret and challenging for large language models (LLMs). We examined whether enriching interRAI data into human-readable text with a purpose-built Codebook improves the quality and safety of LLM-generated summaries, whether retrieval-augmented generation (RAG) ...
  </details>

- **2026-12-21** — Yongzheng Lai, Tao Wang, Kaiyuan Liu et al. — [Unisis: AI Agent for Embodied Intelligence that Enables Simulation, Rendering, Synthesis, Learning, Validation, and Deployment](http://arxiv.org/abs/2612.34431v1)
  <details><summary>📄 Abstract</summary>
  We present Unisis, an open-source platform for coding agents and robotics researchers working across simulation, rendering, scene synthesis, learning, validation, and deployment. A robotics pipeline can run to completion while recording actions that the environment never received or evaluating a scene whose movable objects were frozen during repair. Unisis makes these errors observable through a shared Python API, a JSON command line, and five domain skills. It checks scene repairs against physi...
  </details>

- **2026-12-21** — Zongyi Chen, Linke Jiang, Rui Chen et al. — [Blind at Gigapixel Scale: Visual Information Utilization in MLLMs for Whole-Slide Images](http://arxiv.org/abs/2612.34391v1)
  <details><summary>📄 Abstract</summary>
  Pathology multimodal large language models (PMLLMs) have attracted increasing attention for their ability to process whole-slide images (WSIs) and support tasks such as diagnosis assistance, question answering, and report generation. Despite strong performance on existing benchmarks, whether these models effectively utilize slide-specific visual evidence remains unclear. Unlike normal images, WSIs require highly compressed visual representations due to their gigapixel scale, raising questions ab...
  </details>

- **2026-12-21** — Eduardo J. Salazar, Josh Eichman, Mario Martín et al. — [Physics-informed and safe reinforcement learning for power and energy systems: A critical review](http://arxiv.org/abs/2612.34338v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) is a machine-learning approach to sequential decision-making in which an agent improves its control policy through interaction with a dynamic environment. This capability is attractive for power and energy systems, where renewable integration, distributed energy resources, storage, electric vehicles, flexible demand, and sector coupling create high-dimensional, time-dependent decision problems that are difficult to prescribe in advance. Conventional RL, however, does ...
  </details>

- **2026-12-21** — Qinfan Xiao, Zheqi Yuan, Jimin Zhuang et al. — [A generalisable foundation model of human electrophysiology with a shared cortical representation](http://arxiv.org/abs/2612.34320v1)
  <details><summary>📄 Abstract</summary>
  Electroencephalography (EEG), magnetoencephalography (MEG) and intracranial electroencephalography (iEEG) provide different projections of the same underlying cortical activity. Limited data and scarce annotations constrain modelling within any single recording system, while aligning recordings across systems traditionally requires biophysical source models built from costly individual anatomy. These obstacles hinder generalisable representation learning across diverse subjects, devices and moda...
  </details>

- **2026-12-21** — Emilio Ferrara — [Language Models as Observers of Their Own Bias](http://arxiv.org/abs/2612.34280v1)
  <details><summary>📄 Abstract</summary>
  Self-diagnosis, self-critique, and cheap bias audits assume that a language model can report its own behavioral tendencies. We test whether models have privileged access to their stereotype bias before answering, or merely infer prompt risk like an outside observer. Across Qwen3.6-27B, Gemma-4-31B, and Mistral Small 3.2 (ten builds, seven quantized), 160 CEB stereotype-continuation prompts, and 400 judge-free BBQ items, we find no detectable first-person advantage. First, adding self-reports to ...
  </details>

- **2026-12-21** — Xinhao Zhong, Jiaxin Hong, Junhao Li et al. — [The Value of Training Data Is Not Static: Optimization-Aware Adaptive Selection for Multimodal Instruction Tuning](http://arxiv.org/abs/2612.34209v1)
  <details><summary>📄 Abstract</summary>
  Multimodal instruction tuning relies on large scale image text datasets, making effective data selection critical for improving training efficiency. Existing approaches mostly adopt static offline scoring or measure visual dependence at inference time, yet these metrics cannot directly quantify how a training example gradient update will benefit the current evolving multimodal model. To address this gap, we propose DOVAS, a region based dynamic data allocation framework that combines offline vis...
  </details>

- **2026-12-21** — N. Rakhimov, Ki-Hoon Hong, Hyun-Chul Kim et al. — [Heavy-light quark interactions and the chromomagnetic operator in the QCD instanton vacuum](http://arxiv.org/abs/2612.34139v1)
  <details><summary>📄 Abstract</summary>
  We investigate the interaction between a static heavy quark and $N_f$ massless light flavors in the QCD instanton vacuum at leading order in $1/N_c$. The average over the color orientations of the instantons yields a nonlocal heavy-light interaction, the strength of which is fixed by the dynamical quark mass and the form factor of the zero modes. In terms of the dynamical quark fields, we derive the effective chiral action, which is invariant under the chiral $\mathrm{SU}(N_f)_L\times\mathrm{SU}...
  </details>

- **2026-12-21** — Zhijing Cheng, Xuancheng Zhang, Jizhe Wang et al. — [Distilling World Understanding from Video Generators for Robot Control](http://arxiv.org/abs/2612.34092v1)
  <details><summary>📄 Abstract</summary>
  Video generation models have shown promising results in robot control through future scene generation supported by their implicit understanding of the physical world. However, generating realistic textures does not guarantee an accurate representation of physical properties such as depth and motion, which are important for robot control. To leverage Knowledge for Robot control from the implicit Understanding in video Generators, we propose KRUG, a two-stage framework based on generation as under...
  </details>

- **2026-12-21** — Jinying Xiao, Bin Ji, Jianling Li et al. — [T-MEM: Version-Aware Evidence Retrieval for Long-Term LLM Agent Memory](http://arxiv.org/abs/2612.34037v1)
  <details><summary>📄 Abstract</summary>
  Long-term LLM agents must reconstruct a user's current state from interaction histories containing information that evolves over time. Although recent memory systems improve memory organization and temporal maintenance, their retrieval mechanisms often continue to prioritize semantic relevance. Consequently, retrieved records may be topically relevant yet have been superseded by later updates. To address these limitations, we propose T-MEM, a version-aware framework that preserves both factual e...
  </details>

- **2026-12-21** — Runyang Xia, Ziyi Zhang, Zihan Zhang et al. — [Where Thought Meets the World: Anatomy of Embodied Agent Harnesses](http://arxiv.org/abs/2612.33998v1)
  <details><summary>📄 Abstract</summary>
  Foundation models, including language, vision-language, visuomotor, and world-action models, have substantially expanded the capabilities of robotic systems. However, translating conditional model predictions into reliable physical operation depends on the surrounding runtime system, which we refer to as the embodied agent harness. Unlike purely digital agent harnesses in discrete, largely reversible software environments, embodied harnesses mediate interaction with the physical world under cont...
  </details>

- **2026-12-21** — Deyao Hong, Yixuan Shi, Yuchun Chen et al. — [ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?](http://arxiv.org/abs/2612.33947v1)
  <details><summary>📄 Abstract</summary>
  Coding agents have made substantial progress in bug fixing and feature development, yet their ability to independently build complete, real-world software remains insufficiently evaluated. Existing benchmarks either rely on predefined codebases and specifications, restrict black-box reconstruction to CLI tools, or evaluate isolated UI rendering rather than complete end-to-end workflows. To close this gap, we introduce ProgramBench Pro, a benchmark of 37 mature applications spanning 5 categories:...
  </details>

- **2026-12-21** — Shengkun Yan, Shu Luo, Yingjun Du et al. — [Grounding Radiology Reports through Test-Time Latent Adaptation](http://arxiv.org/abs/2612.33887v1)
  <details><summary>📄 Abstract</summary>
  Generating factual radiology reports requires aligning clinical statements with image evidence. A common approach allocates additional test-time computation to sampling and reranking reports from a frozen vision-language model. We identify a coverage-quality gap in this approach: larger candidate pools recover more correct findings, yet these gains do not reliably translate into more factual selected reports. This observation motivates using evidence to guide the candidate-generating distributio...
  </details>

- **2026-12-21** — Florentina-Mihaela Curcă, Alexandra Mihaela Chirlejan, Cristina Burcă et al. — [A Policy-as-Code Framework for CRA and NIS2 Compliance Tracking: Design and Early Deployment in a National Public-Sector Pilot](http://arxiv.org/abs/2612.33848v1)
  <details><summary>📄 Abstract</summary>
  The Cyber Resilience Act (CRA) and the NIS2 Directive impose overlapping obligations on product manufacturers and on essential and important entities, including public administrations, across the European Union. National transposition laws further change scope, deadlines and evidence requirements. Generic governance, risk and compliance tools do not model legal text as atomic, machine-checkable obligations, and they do not link EU-level provisions to their national transpositions. This paper pre...
  </details>

- **2026-12-21** — Seonghyeon Cho, Chanjun Park — [OGen: Ontology-Grounded Generative UI in Enterprise Design Systems via Knowledge Graphs](http://arxiv.org/abs/2612.34248v1)
  <details><summary>📄 Abstract</summary>
  For enterprises to adopt Generative UI, generated interfaces must consistently adhere to their design systems. Yet large language models incur high inference costs, while pre-designing UIs for all user scenarios is impractical. To address this, we propose OGen, an end-to-end framework that structures design systems as ontologies and supports UI generation within registered design systems using on-device small language models. OGen formalizes a design system as a knowledge graph based on the Atom...
  </details>

- **2026-12-21** — Yanru Jiang, Jay Patel — [Multi-Agent Negotiation: Disentangling Role-Based Social Biases from Incentives in LLMs](http://arxiv.org/abs/2612.35473v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents are increasingly used to simulate social interactions. However, their behavior may reflect social priors (i.e., biases) associated with assigned roles rather than solely the incentives specified by a simulation. We study this phenomenon in multi-agent negotiation by manipulating role framing while holding the underlying game structure and incentives fixed. In particular, models with stronger reasoning capabilities alter their interactive strategies in response t...
  </details>

- **2026-12-21** —  Sharpa,  :, Shuai Chen et al. — [DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation](http://arxiv.org/abs/2612.35449v1)
  <details><summary>📄 Abstract</summary>
  Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world. However, directly relying on VLMs for physical execution often incurs high computational overhead and leads to open-loop control, which is particularly problematic in dexterous manipulation. We advocate for a two-level architecture for agentic dexterous manipulation, with a general-purpose VLM for semantic reasoning and an embodied foundation model for reactive physical contro...
  </details>

- **2026-12-21** — Yuyang Liu, Xueguang Lyu, Yang Gao — [RoboVIF: Do Robots Follow What They Are Shown?](http://arxiv.org/abs/2612.35352v1)
  <details><summary>📄 Abstract</summary>
  A demonstration can communicate both what to do and how to do it, including spatial and procedural details that are cumbersome to express in words. We formally study visual instruction following (VIF): inferring the task requirements conveyed by a visual demonstration and fulfilling them in the agent's own environment. A robot can complete a familiar task without following the demonstration at all. The real test is whether changing the demonstration changes its behavior as intended---and whether...
  </details>

- **2026-12-21** — Zahra Dehghanighobadi, Kilian Rueß, Jarno Tuominen et al. — [Getting It Right, Under Constraint: Evaluating and Improving LLM Creativity](http://arxiv.org/abs/2612.35267v1)
  <details><summary>📄 Abstract</summary>
  One psychological account defines creativity as constrained problem solving, shaped by five situational factors: pressure, pleasure, opportunity, prototypes (earlier works to imitate and transform), and helpers. Current creativity benchmarks for large language models (LLMs) vary none of these factors. Their evaluation either scores correctness with the conventional route open or closes it without comparing against an unconstrained counterpart, and we find it is unstable: swapping incidental numb...
  </details>

- **2026-12-21** — Yonghao Wang, Zebang Zhou, Yutao Wang et al. — [NetPilot: A Tool-Augmented LLM Agent for Gate-Level Netlist Analysis and Transformation](http://arxiv.org/abs/2612.35246v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have demonstrated considerable potential in automating complex engineering tasks through natural language interaction and tool-assisted reasoning. However, applying LLM-based agents to electronic design automation (EDA) remains challenging due to the structural complexity of gate-level netlists, the need for precise circuit manipulation, and the dependencies among multi-step instructions. In this work, we present a tool-augmented LLM agent for netlist question answer...
  </details>

- **2026-12-21** — Xiaolin Zhou, Tingyang Xiao, Pengna Li et al. — [HoloAgent-1 Technical Report](http://arxiv.org/abs/2612.35204v1)
  <details><summary>📄 Abstract</summary>
  HoloAgent-0 demonstrated how large language models can orchestrate expert skills and learned policies for long-horizon robotic tasks. However, the model focused on initial planning, leaving most subsequent decisions to predefined workflows. We introduce HoloAgent-1, a unified Robot-Use Agent (RUA) framework for navigation and manipulation. Throughout execution, the model uses observations, tool feedback, and task memory to decide whether to advance to the next subtask, recover from failure, or r...
  </details>

- **2026-12-21** — Jun Xue, Wei Zhang — [A Cross-Embodiment Agent for Humanoid Loco-Manipulation](http://arxiv.org/abs/2612.35138v1)
  <details><summary>📄 Abstract</summary>
  We study how a single agent coordinates locomotion and manipulation on simulated bipedal humanoids and wheeled robots. Given onboard observations, GPT-6.3 Astra issues direct commands or writes programs that respond to sensor feedback. Across 10 simulation benchmarks, the agent passed 72 of 145 tasks (49.66%) with one seed per task and no vision-language-action policy. We used benchmark task predicates under local budgets and termination rules that differ from published protocols. Programs accou...
  </details>

- **2026-12-21** — Yixiang Zhu, Chenxi Xu, Jiangtao Xu et al. — [LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents](http://arxiv.org/abs/2612.34811v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents (RUAs) use vision-language models (VLMs) to write manipulation code, but run open-loop once motion starts, leaving robots blind to disturbances and deaf to speech. Existing work leaves this gap open: faster planners stay open-loop, prior monitors emit bare stops or couple to VLAs, and reactive policies need end-to-end retraining instead of wrapping modular planners. Making unmodified RUAs live is hard: VLMs up to 32B miss over half of stops, unified 7B-27B models hit a capacity-...
  </details>

- **2026-12-21** — Zihao Wang, Chuanyi Zhang, Wenxin Fang et al. — [Third-Person Imitation without Paired Data via Grounded Subtasks and a Stage-Level World Model](http://arxiv.org/abs/2612.34746v1)
  <details><summary>📄 Abstract</summary>
  Recent third-person imitation methods for multi-stage robot manipulation often rely on paired demonstrator and robot data, which are costly to collect for each new demonstrator and camera. While a multimodal large language model (MLLM) can generate a language plan from the demonstration video without such data, the plan lacks the precise positions needed to distinguish similar objects and to determine where each object is placed. To address both of these limitations, we propose the Semantic-Stag...
  </details>

- **2026-12-21** —  HyWorld Team — [Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation](http://arxiv.org/abs/2612.34622v1)
  <details><summary>📄 Abstract</summary>
  We introduce \textbf{Hy-World 3}, a multimodal world model that systematically advances Hy-World 2 toward high-resolution, large-scale, and editable 3D world generation. Generating such worlds requires connecting visual synthesis, faithful spatial representations, and goal-directed manipulation. Hy-World 3 brings these capabilities together through three complementary modules: generator, reconstructor, and composer. The generator produces panoramas and high-resolution novel views to support the ...
  </details>

- **2026-12-21** — Jinfan Liu, Pei Liu, Shikun Huang et al. — [TreeHarness: Verified Task-Decomposed Search Trees for Experience Retrieval and a Causal Data Engine toward Recursive Self-Improvement](http://arxiv.org/abs/2612.34417v1)
  <details><summary>📄 Abstract</summary>
  World action models (WAMs) succeed on most atomic manipulation tasks but fail on long-horizon composite tasks, as they tend to forget the task state across interdependent subtasks. Unaware of the causal effects of their actions, they are also unable to determine where to backtrack after a failure. We cast long-horizon execution in simulation as a search problem and present TreeHarness, a harness that decomposes each task into Task, Subtask, Manipulation, and Step and attributes every failure to ...
  </details>

- **2026-12-21** — Zixuan Chen, Haiping Wang, Yuxin Qi et al. — [Co-Optimizing Compute and Network for Fast KV Cache Migration Across LLM Agents](http://arxiv.org/abs/2612.34363v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent large language model (LLM) services often share long contexts from one specialized model to another. Recomputing the receiver's key-value (KV) cache repeats prefix work, but existing state-of-the-art migration methods repair the cache only on the receiver and leave sender compute idle. We present \solution, which co-schedules sender compute, network transfer, and receiver compute to achieve high-performance KV cache migration. At each layer, \solution chooses direct KV reuse, sender-...
  </details>

- **2026-12-21** — Jingbo Zhou, Huan Ma, Xinjiang Lu et al. — [OmegaLoop: Towards Scalable Deep Looping in Language Models](http://arxiv.org/abs/2612.35519v1)
  <details><summary>📄 Abstract</summary>
  Looped Transformers increase the effective depth of large language models (LLMs) without adding parameters. Although prior work has shown promising results, loop depth (i.e., the number of iterations) has not yet proven to be a reliable and efficient scaling axis for LLMs. Controlled studies show that gains from additional loops diminish rapidly, whereas decoding latency grows roughly linearly with loop depth. For looping to scale efficiently, each additional loop should reliably improve accurac...
  </details>

- **2026-12-21** — Vivek Chawla, Prasad Iyer, Yang Ho et al. — [Agentic Nanoindentation](http://arxiv.org/abs/2612.35516v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents now operate laboratory instruments, extending self-driving laboratories from closed-loop Bayesian optimization toward hypothesis-driven autonomous experimentation. We apply this capability to nanoindentation, where material hardness and modulus can be extracted by Oliver-Pharr analysis from every load-displacement curve, even when pile-up, thermal drift, indentation size effects, or spatial heterogeneity confound interpretation. We develop an agentic nanoindente...
  </details>

- **2026-12-21** — Homaira Huda Shomee, Dong Cao, Sourav Medya — [Graph2Rule: Learning Behavioral Rules from Transformer Computation Graphs](http://arxiv.org/abs/2612.35501v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) exhibit distinct internal computation patterns across different input types, yet these patterns remain difficult to characterize due to complex interactions among distributed attention heads and feed-forward neurons. Our goal is to understand whether these component interactions contain behavior-specific patterns and whether these patterns can be expressed in an interpretable form. To achieve this, we propose Graph2Rule, a framework to represent the computation of a ...
  </details>

- **2026-12-21** — Jerry Bao — [Optimal LLM Scheduling: What Is Impossible vs. What Is Achievable](http://arxiv.org/abs/2612.35423v1)
  <details><summary>📄 Abstract</summary>
  Up to now, formulating an LLM scheduling algorithm that approaches the mean end-to-end request latency of the optimal scheduler has remained an open problem. Currently, the strongest-known performance guarantees are achieved by clairvoyant schedulers, which are schedulers that know the output lengths of requests ahead of time. However, even the Smallest Volume First (SVF) scheduling algorithm, a state-of-the-art clairvoyant scheduler, only guarantees that its latency is no more than approximatel...
  </details>

- **2026-12-21** — Eric Guiffo Kaigom — [From AI/machine learning to governed action: a datadriven microservice-based architecture for cognitive agentic digital twins](http://arxiv.org/abs/2612.35342v1)
  <details><summary>📄 Abstract</summary>
  Digital twins (DTs) are increasingly extended with Artificial Intelligence/Machine Learning (AI/ML). A core objective being pursued using these smart DTs is to enable prediction, adaptation, and decision making in societal, industrial, and environmental applications. However, intelligence is still commonly implemented as an added model function instead of an architectural property. As a consequence, the transition from smart capabilities, such as learning and reasoning, to governable action rema...
  </details>

- **2026-12-21** — Fatou Sow, Yannick Toussaint, Mathieu Constant — [Meaning Changes: Creating French Corpora of Discourse Connectives and Relations across Genres](http://arxiv.org/abs/2612.35336v1)
  <details><summary>📄 Abstract</summary>
  Discourse connectives indicate relations between units but their interpretation can vary across contexts and genres. Existing discourse annotated resources are predominantly based on written and journalistic data, limiting the study of connective meaning in other types of discourse. We introduce two French corpora annotated with discourse connectives and their relations: one based on newspaper articles from Le Monde and Le Monde Diplomatique, and one based on online discussions from Wikiconflit ...
  </details>

- **2026-12-21** — Christoph Metzl, Kianusch Vahid Yousefnia, Tobias Bölle — [Can LLM Agents Add Forecast Skill by Editing Network Weights? Lessons from a Thunderstorm-Nowcasting Experiment](http://arxiv.org/abs/2612.35333v1)
  <details><summary>📄 Abstract</summary>
  Large language model agents can read and edit the weights of a trained neural network directly, without any training. This concept, called weight-space programming, has drawn rapid attention and broad claims across multiple scientific fields. We therefore propose to investigate whether such edits can improve thunderstorm nowcasting. This study gives agents from three vendors a published convolutional network that nowcasts lightning 3~h ahead, under a protocol fixed in advance that excludes numer...
  </details>

- **2026-12-21** — Daniel Palamarchuk, Zhongzheng Xu, Sarah Wiegreffe — [Revisiting and Expanding Circuit Overlap Metrics via a Compositional Penguins Task](http://arxiv.org/abs/2612.35319v1)
  <details><summary>📄 Abstract</summary>
  Understanding whether large language models (LLMs) reuse circuit components/mechanisms across tasks is a central question in mechanistic interpretability. However, circuit overlap does not always predict the ability for one task to perform another, known as cross-task faithfulness (CTF), and comparisons across disparate tasks obscure whether this discrepancy reflects differences between task families, between tasks within a family, or variants of the same task. We introduce a novel penguin track...
  </details>

- **2026-12-21** — Changyue Wang, Qingyao Ai, Mo Yu et al. — [Contrastive Self-Distillation from User Feedback](http://arxiv.org/abs/2612.35151v1)
  <details><summary>📄 Abstract</summary>
  Large language models deployed in production generate a large volume of real user interactions. Users rarely provide explicit scores, but often correct errors, clarify requirements, or express dissatisfaction in follow-up messages, making subsequent user messages a cheap yet rich learning signal. Self-distillation methods, such as SDPO, use the next user message as hindsight evidence. After reading it, the model re-scores the preceding response, and the resulting token-level score change is dist...
  </details>

- **2026-12-21** — Alina Dubovskaya, Mason A. Porter — [Bounded-confidence opinion dynamics on graphons](http://arxiv.org/abs/2612.35091v1)
  <details><summary>📄 Abstract</summary>
  In bounded-confidence models (BCMs) of opinion dynamics, agents have continuous-valued opinions and agents that interact with each other adjust their opinions when they are sufficiently similar. In this paper, we develop an approach to study the Deffuant--Weisbuch (DW) BCM on a broad class of networks through a mean-field (MF) approximation on graphons, which are limiting objects of graph sequences and yield closed-form limiting descriptions of many popular network families. We derive an MF DW e...
  </details>

- **2026-12-21** — Jérôme Hénin, Pierre Monmarché, Kévin-Lâm Quesnel — [Improved free energy reconstruction from sparse sampling of free-energy gradients](http://arxiv.org/abs/2612.35004v1)
  <details><summary>📄 Abstract</summary>
  Free energy differences are a key physical measure for understanding molecular behavior such as binding and conformational changes. Some methods rely on estimating the free-energy gradient: in Thermodynamic Integration, as an intermediate towards the free energy, and in the Adaptive Biasing Force (ABF) family, to inform a time-dependent bias. In many cases, particularly in higher-dimensional collective variable spaces, wide regions remain rarely visited even after long simulations. This lack of ...
  </details>

- **2026-12-21** — Binqing Wu, Wanghui Qiu, Xinyi Fu et al. — [CoCoTab: Learning Column Correlations to Fine-Tune Tabular Foundation Models for Insurance Classification](http://arxiv.org/abs/2612.34981v1)
  <details><summary>📄 Abstract</summary>
  Recent tabular foundation models (TFMs) have achieved strong zero-shot performance on public benchmarks for tabular classification. This capability makes them particularly attractive for insurance applications, where many core tasks can be framed as tabular classification problems, but high-quality and task-specific labels are often scarce. Despite this promise, their effectiveness often deteriorates on real-world insurance datasets. One important reason is that insurance tables encode domain-sp...
  </details>

- **2026-12-21** — Irched Chafaa, Giacomo Bacci, Luca Sanguinetti — [A Small-Language-Model Controller for Multi-Constraint Power Allocation in Cell-Free mMIMO](http://arxiv.org/abs/2612.34924v1)
  <details><summary>📄 Abstract</summary>
  This paper introduces a learning framework for joint uplink and downlink power allocation in cell-free massive MIMO networks under multiple constraints, including power budgets, quality-of-service, fronthaul capacity, and energy efficiency. While optimization-based methods are computationally demanding, conventional neural networks lack the adaptability and interpretability needed to handle multiple conflicting constraints. To overcome these limitations, we augment a scalable, linear-complexity ...
  </details>

- **2026-12-21** — Mohammad Amin Abbasi, Farnaz Sadat Mirnezami — [Marketing to Shopping Agents: When More Recommendations Lead to Fewer Authorised Orders](http://arxiv.org/abs/2612.34869v1)
  <details><summary>📄 Abstract</summary>
  Promoting one product to a shopping agent can cost a retailer sales across its range. An agent uses commercial information to compare offers and to establish whether a shopper's instructions permit a purchase. A cue that changes the preferred offer can displace an alternative whose terms were easier to verify. Conversely, evidence that resolves the last outstanding condition can enable a purchase without changing a single ranking. We integrate research on consideration, delegation and disclosure...
  </details>

- **2026-12-21** — Sepideh Hatamikia, S M Ragib Shahriar Islam, Poorya MohammadiNasab et al. — [HiLo-CBCT-LTR Dataset: A Comprehensive High- and Low Dose Cone Beam CT Phantom Dataset for Learned Tomographic Reconstruction](http://arxiv.org/abs/2612.34808v1)
  <details><summary>📄 Abstract</summary>
  Medical image reconstruction is the process of transforming raw measurement data into clinically interpretable volumetric images and directly affects the quality of the resulting image. Artificial intelligence-based tomographic reconstruction extends this process by utilizing data driven models that better handle noise, sparse view acquisition, and low dose settings. However, these methods are data hungry and require large datasets to be trained effectively. This dataset provides a rich collecti...
  </details>

- **2026-12-21** — Xuan Dong, Huanyang Zheng, Tianhao Niu et al. — [PaperTrail: Learning to Conduct Scientific Inquiry through Evidence-Grounded Tool Use](http://arxiv.org/abs/2612.34765v1)
  <details><summary>📄 Abstract</summary>
  Scientific research requires agents to retrieve literature, interpret multimodal content, and synthesize evidence across papers. However, we observe three main challenges in developing such agents: (1) the scarcity of high-quality multimodal tasks requiring cross-paper and cross-figure evidence integration, (2) the lack of reliable task verification and effective tool-use trajectories, and (3) the limited availability of capable scientific research agents. To address these challenges, we propose...
  </details>

- **2026-12-21** — Andrey Kiselev, Panagiota Chatzipetrou — [Toward Reproducible Prompt Transfer in Collaborative LLM-Assisted Software Engineering](http://arxiv.org/abs/2612.34681v1)
  <details><summary>📄 Abstract</summary>
  Modern software development is being reshaped by LLM-assisted workflows in which developers describe what must be done in natural language rather than specifying how to do it in code. Yet, the prompt, as the artifact at the center of this workflow, lacks portability, as prompts, even carefully engineered ones, do not reliably reproduce the same output when re-executed by a different developer, at a different time, or against an updated model. We call this the prompt transferability problem and a...
  </details>

- **2026-12-21** — Eyad Alshami, Ada Görgün, Robin Hesse et al. — [CoSAE: Teaching Sparse Autoencoders a Trick for Semantic Consistency](http://arxiv.org/abs/2612.34516v1)
  <details><summary>📄 Abstract</summary>
  Sparse autoencoders (SAEs) learn sparse decompositions of neural network activations through reconstruction and sparsity objectives, supporting concept discovery, model interpretation, and steering through feature interventions. A common limitation of SAEs is that they can learn different codes for semantically related regions. To account for this problem, we introduce Consistent SAE (CoSAE), which augments patch-level SAE training with a semantic contrastive objective. Using patch affinities fr...
  </details>

- **2026-12-21** — Weixing Zhang, Bowen Jiang, Xiaoliang Zhang et al. — [Who Guards the Gatekeepers? Human Oversight in Open-Source Development with AI Coding Agents](http://arxiv.org/abs/2612.34508v1)
  <details><summary>📄 Abstract</summary>
  Background: AI coding agents now open pull requests at scale in open-source projects, while merge authority remains with humans. It is unknown whether this formal authority is matched by observable human participation. Objective: We examine whether human gatekeeping in agent-assisted open-source development is substantive or nominal. Method: We propose a longitudinal mining study of how oversight work is distributed among contributors (RQ1), whether core gatekeepers identified before agent adopt...
  </details>

- **2026-12-21** — Or Zilberman, Saharon Rosset — [On the Long-Range Decay of RoPE Inner Products](http://arxiv.org/abs/2612.34444v1)
  <details><summary>📄 Abstract</summary>
  Positional embeddings, in particular Rotary Position Embeddings (RoPE; Su et al., arXiv:2104.09864), have had a profound impact on attention mechanisms and transformer methodology. These approaches aim to integrate positional information into the attention mechanism, with one of the main goals being to facilitate long-range decay of weights, that is, to minimize the influence of remote tokens. For RoPE specifically, the long-range decay was investigated in the original manuscript, and an upper b...
  </details>

- **2026-12-21** — Jiawei Gao, Jie Xu, Qin Wang et al. — [RoboColon: Evidence-Grounded Multi-Agent Collaboration for Trustworthy Polyp Diagnosis](http://arxiv.org/abs/2612.34423v1)
  <details><summary>📄 Abstract</summary>
  Lacking explicit evidence constraints, the reasoning processes of vision-language models often yield plausible yet inaccurate diagnoses. Multi-agent debate frameworks, which has recently emerged, attempt to mitigate this bias by introducing diverse perspectives through free-form discussions. However, such free-form discussions lack explicit evidence constraints, resulting unsupported reasoning,and textual noise spread during the interaction. To address these issues, we propose RoboColon, a diagn...
  </details>

- **2026-12-21** — Zhaori Bi — [Physical symmetry, non-commuting operator order, and the autonomous discovery of optimization algorithms](http://arxiv.org/abs/2612.34410v1)
  <details><summary>📄 Abstract</summary>
  Automated discovery of numerical optimization algorithms is limited from two sides: hand-coded component libraries are confined to preset variable structures, and unconstrained symbolic search is overwhelmed by dimensionally inconsistent or algebraically duplicate expressions. We construct a typed operator algebra that enforces state-space compatibility and physical dimensional balance by construction and merges equivalent expressions only when their mathematical premises hold. Because standard ...
  </details>

- **2026-12-21** — Shreyas Kulkarni, Vivek Kumar, Remish Leonard Minz et al. — [Enhancing Circuit Diagram Understanding via Near Sight Correction Using VLMs](http://arxiv.org/abs/2612.34335v1)
  <details><summary>📄 Abstract</summary>
  Automated circuit diagram understanding is essential for circuit digitization, circuit design verification, education, etc. Despite its practical importance, current methods struggle with interpreting circuit diagrams reliably. Recent advancements in Vision-Language Models (VLMs) have enabled significant progress in tasks such as Visual Question Answering (VQA), but VLMs still fail to capture basic visual relationships, such as line or circle intersections, that are essential in circuit schemati...
  </details>

- **2026-12-21** — Lihui Luo, Joongwon Chae, Zichen Liang et al. — [ViGen: Learning to Navigate Generated Video Trajectories for Dynamic Image Editing](http://arxiv.org/abs/2612.34284v1)
  <details><summary>📄 Abstract</summary>
  Instruction-guided image editing remains difficult when an instruction describes a process and correctness depends on its completion stage, such as an action milestone, pose transition, camera motion, or staged semantic change. We call this setting dynamic editing and introduce DynEdit, a four-class protocol that evaluates completion-stage correctness rather than appearance similarity alone. We present ViGen, which treats editing as temporal navigation over frames synthesized by a frozen video g...
  </details>

- **2026-12-21** — Kosei Nakazono, Qiang Ma — [KMAP-E: A Knowledge-Graph Controlled LLM Peer Learning System with Evidence Traces](http://arxiv.org/abs/2612.34283v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) tutors can reduce learners' opportunities to explain and correct ideas when they disclose answers too early. We present KMAP-E, an evidence-reporting extension of the KMAP multi-agent peer-learning architecture. KMAP-E controls the educational context supplied to LLM agents with a prerequisite graph, scoped peer subgraphs, and access changes based on recorded dialogue evidence. An eight-state interaction record, an explicit action inventory, and turn constraints expose...
  </details>

- **2026-12-21** — Xingming Li, Zhuoyan Dai, Ying Yu et al. — [Seeing Is Not Judging: Evidence-Grounded Evaluation of Multimodal Models for Professional Preschool Environment Assessment](http://arxiv.org/abs/2612.34281v1)
  <details><summary>📄 Abstract</summary>
  Can multimodal models assess a real environment like a trained professional? Professional visual assessment asks a model to decide, from a site's complete visual record, whether each written criterion of a rating scale holds and justify every decision with evidence. This requires locating relevant views among roughly a hundred photographs and applying conditions of quantity, accessibility, and relation. Existing benchmarks supply the relevant views or leave criteria implicit, obscuring whether e...
  </details>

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

- **2026-12-20** — Christopher Koch — [Beyond Verified Code: Residual Proof Admission for Agentic Engineering](http://arxiv.org/abs/2612.33645v1)
  <details><summary>📄 Abstract</summary>
  A proof-producing agent may satisfy a verifier while establishing less than the approved requirement demands. Residual Proof Admission (RPA) combines scope-aligned conditional certificates over a fixed operating domain and returns the forbidden outcomes they do not exclude. We characterize adequacy, repair, requirement transport, and exact loss of adequacy under certificate withdrawal. Exclusion-support sets identify minimal withdrawal cuts; shared checker dependencies are treated as common caus...
  </details>

- **2026-12-20** — Wahid Faisal, Azmine Toushik Wasi, Mohammed Eunus Ali et al. — [FrontierSpatial: Holistic Evaluation of Spatial Reasoning in Large Multimodal Models](http://arxiv.org/abs/2612.33522v1)
  <details><summary>📄 Abstract</summary>
  Spatial reasoning is foundational to intelligent systems, yet its evaluation in multi-modal large language models (MLLMs) remains fragmented across narrow benchmarks that test isolated skills. We introduce FrontierSpatial, a unified bench- mark and evaluation framework for large-scale spatial reasoning. We consolidate 22 existing datasets into 7,838 questions paired with 11,825 images, organizedinto 7 categories, 19 sub-categories, and 65 fine-grained tasks spanning physical,geometric, knowledge...
  </details>

- **2026-12-20** — Qi Liu, Yao Yu, Yulin Wang et al. — [Harness Transferability in LLM Agents: What Transfers, Across What, and How Should We Measure It?](http://arxiv.org/abs/2612.33451v1)
  <details><summary>📄 Abstract</summary>
  When developers replace the language model in an agent, how much of the surrounding software, or harness, should they keep? We examine how the answer depends on what developers reuse and how much they can adapt it. We assess reporting in 35 studies and extract 22 target comparisons from 17 of them. Fifteen evaluate frozen artifacts. In two coding studies, moving a complete harness to another model family improved task success by 3.4 to 10.1 percentage points over the initial harness. Neither stu...
  </details>

- **2026-12-20** — Rob Procter, Mark Rouncefield, George De Ath et al. — [A Formative Evaluation of Techniques for Transparency and Trust in Computational Agents in Air Traffic Control](http://arxiv.org/abs/2612.33443v1)
  <details><summary>📄 Abstract</summary>
  While transparency is now widely acknowledged as being essential if users are to be able the assess the trustworthiness of AI systems, less is known about how transparency affords trust and how this transparency-trust relationship is influenced by context. In this article, we report in detail findings from a formative, qualitative evaluation of human-centred transparency techniques applied to computational agents that are being developed to team with Air Traffic Control Officers (ATCOs) in live ...
  </details>

- **2026-12-20** — Duojia Li, Shuai Wang, Ke Zhang et al. — [TS-Encoder: Target-Speaker-Aware Speech Encoding for Speech LLMs in Overlapping Speech](http://arxiv.org/abs/2612.33382v1)
  <details><summary>📄 Abstract</summary>
  Speech large language models (Speech LLMs) may learn to overcome acoustic noise. However, when multiple speakers speak at the same time, the models face a different challenge because each voice in the crosstalk carries valid linguistic content. In such a case, the models are expected to attend to only one voice, just as humans do. Existing techniques typically reconstruct the target waveform before speech encoding, potentially introducing artifacts and losing useful information. We argue that ta...
  </details>

- **2026-12-20** — Ken Shiozaki — [Lattice anomaly in free fermions](http://arxiv.org/abs/2612.33354v1)
  <details><summary>📄 Abstract</summary>
  We study the classification of non-onsite quasilocal internal symmetries in $d$-dimensional free-fermion systems and their dynamical consequences for the ground state. By characterizing non-onsite symmetries as onsite symmetries projected onto energetically isolated subspaces in standalone $d$-dimensional systems or detached boundary subspaces in $(d+1)$ dimensions, we derive an exact sequence relating the classification groups of gapped Hamiltonians and unitary transformations. As a consequence...
  </details>

- **2026-12-20** — Abdulhamid Abubakar, Abubakar Auwal Khalid, Faisal Muhammad Adam et al. — [Invisible Script: Language Identification Systems Do Not Recognise Hausa Written in Ajami](http://arxiv.org/abs/2612.33349v1)
  <details><summary>📄 Abstract</summary>
  Hausa is written in Latin script (Boko) and in an Arabic-derived script (Ajami). Language identification (LID), the first filter of web-corpus construction, models Boko; what it does with Ajami has not, to our knowledge, been measured. We audit the labels of eleven LID tools, test them, six open-weight LLMs and four vision-language models on verse-aligned Boko/Ajami Bible text and handwritten manuscripts, and retrain OpenLID with a Hausa Ajami class. No tool release we evaluate has a label for H...
  </details>

- **2026-12-20** — David Marzocca — [DYSMEFT: EFT constraints from Drell-Yan tails in the AI era](http://arxiv.org/abs/2612.33302v1)
  <details><summary>📄 Abstract</summary>
  We present DYSMEFT, a public global likelihood for constraining dimension-six semileptonic SMEFT operators with high-mass Drell-Yan data. This first release combines seven non-overlapping ATLAS and CMS Run 2 and Run 3 analyses across lepton-flavour-conserving neutral- and charged-current final states with electrons, muons, and taus. No lepton or quark flavour assumption is imposed. Thanks to precomputed templates derived using contact interactions in the mass basis, the package reconstructs the ...
  </details>

- **2026-12-20** — Jiaxuan Shen, Yupei Yang, Xuefeng Li et al. — [QMemBench: Benchmarking Query-Conditioned Agent Memory for Personalized E-Commerce](http://arxiv.org/abs/2612.33267v1)
  <details><summary>📄 Abstract</summary>
  Agent memory is essential for personalized e-commerce agents to reuse user preferences and constraints across interactions. However, existing benchmarks primarily evaluate downstream responses or task outcomes, making it difficult to isolate the quality of the memory itself. We introduce QMemBench, a benchmark for directly evaluating query-conditioned agent memory in personalized e-commerce. Built from de-identified real-world order histories and queries from a large-scale instant-retail platfor...
  </details>

- **2026-12-20** — Qingzheng Xu, Chen Liu, Ru Cao et al. — [SpecuSpace: A Controlled Benchmark for Spatial Reasoning with Mirror Reflections](http://arxiv.org/abs/2612.33040v1)
  <details><summary>📄 Abstract</summary>
  Spatial reasoning in vision-language models (VLMs) assumes that every object instance in an image is a physical object. A mirror breaks this assumption, and two mirrors break it many times over. We introduce SpecuSpace, a benchmark for spatial reasoning with reflections, with 14.3K questions over 20 subtasks in five dimensions on lab RGB-D recordings and in-the-wild photos. Its core is a controlled testbed in which mirror angle, object density and viewpoint change one at a time while each object...
  </details>

- **2026-12-20** — Qingchuan Lyu, Qinyong Wang — [AgentForgetBench: A Benchmark for Deletion Granularity in Agent Memory](http://arxiv.org/abs/2612.33038v1)
  <details><summary>📄 Abstract</summary>
  Agent memories go stale as the world changes, and every deletion in a harness acts at an object (one fact), event (one message), or association (file or group) granularity. When a granularity bundles outdated and valid facts, deleting it erases valid memory too, yet existing benchmarks rarely isolate granularity from policy. We introduce AgentForgetBench, spanning three natural streams (Lichess, Open Food Facts with simulated compaction, Pokemon Showdown), synthetic worlds, and three deployed-st...
  </details>

- **2026-12-20** — Haosen Shi, Changnan Xiao, Sinno Jialin Pan — [ShiftBench: Why the Type of Shift Matters in Continual Reinforcement Learning](http://arxiv.org/abs/2612.33029v1)
  <details><summary>📄 Abstract</summary>
  Continual reinforcement learning agents face distinct forms of non-stationarity, from changing reward objectives to shifting environment dynamics and cross-game transitions. Existing benchmarks often conflate what changes across tasks with the task information provided to the agent, leaving it unclear which factor accounts for observed performance differences. We introduce ShiftBench, a diagnostic benchmark that isolates these two dimensions on a shared recurrent Q-learning backbone. ShiftBench ...
  </details>

- **2026-12-20** — Hengbin Zhang, Jiutao Mao, Yubin Xia et al. — [From Developer Intent to Verified File Systems via Joint Code-and-Proof Generation](http://arxiv.org/abs/2612.32969v1)
  <details><summary>📄 Abstract</summary>
  Formal verification provides strong correctness guarantees for file systems, but building verified systems requires substantial manual effort. Although automated verification approaches have eased the burden of writing proofs, developers still struggle to formulate formal specifications and build efficient, verifiable implementations. As designs or correctness requirements evolve, they must repeatedly rework the implementation, specifications, and proofs.   This paper presents generative verifie...
  </details>

- **2026-12-20** — Bo-Wen Zhang, Yifan Cui, Xiaobin Zhu et al. — [Quantize Dynamics, Not States: Tangent-Preserving Quantization for Video Diffusion Transformers](http://arxiv.org/abs/2612.32942v1)
  <details><summary>📄 Abstract</summary>
  Post-training quantization for video diffusion Transformers remains largely state-centric, calibrating low-bit models to match full-precision weights, activations, or denoising outputs at sampled states. Yet state fidelity does not guarantee dynamic fidelity: small pointwise errors may fluctuate across frames, corrupting denoising-response evolution and causing flicker, motion drift, and scene inconsistency. This mismatch is structural, because sampling updates propagate frame-wise response diff...
  </details>

- **2026-12-20** — Cheng Zuo, Shuming Wang, Xiaojun Qian et al. — [CLAMP predicts knockdown responses across cell types from gene attributes and prior measurements](http://arxiv.org/abs/2612.32901v1)
  <details><summary>📄 Abstract</summary>
  Predicting cellular responses to genetic perturbations across unseen genes and cell types remains a central challenge in building virtual cells. Here we introduce CLAMP, a multimodal framework integrating molecular priors with recipient basal transcriptomes to enable zero-shot prediction of knockdown responses and progressive calibration as experimental measurements accumulate. We show that resting co-expression is insufficient to resolve intervention direction, whereas learning across held-out ...
  </details>

- **2026-12-20** — Rui Hao, Qiankun Li, Ying Chen et al. — [Not Every ROI Is Reliable Evidence: Graph-Guided Counterfactual Calibration for Medical Hallucination Mitigation in Multimodal Large Language Models](http://arxiv.org/abs/2612.32899v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) can generate clinically plausible content that is weakly supported by the image. Existing mitigation methods introduce textual or visual evidence through prompting, calibration, or visual interventions, but such evidence is often coarse, loosely coupled across modalities, and not isolated as a compact anchor for verifying candidate medical claims. We introduce \textbf{Med-GraphCURE}, a training-free framework that constructs graph-guided \textbf{C}ompact ...
  </details>

- **2026-12-20** — Theodore MacMillan, Elias Huseby, Sho Takatori et al. — [Advection Heads in an Atmosphere Foundation Model](http://arxiv.org/abs/2612.32841v1)
  <details><summary>📄 Abstract</summary>
  Advection describes the transport of information by a velocity field, and is a fundamental process in flow physics. We study this process in Aurora, a foundation model for atmospheric dynamics, by searching for attention heads whose attention anti-aligns with the velocity field. We discover many such "advection heads," which we find are disproportionately important for model accuracy, particularly at high wind speeds where advection dominates. Examining the attention mechanism of a low-rank adve...
  </details>

- **2026-12-20** — Linlin Zhang, Connor Joyce, Sowmya Guda et al. — [What Can Vision-Language Models Assess from Work Zone Drive-By Video? A Checklist-Oriented Inspection Capability Analysis](http://arxiv.org/abs/2612.32739v1)
  <details><summary>📄 Abstract</summary>
  Work zone inspection remains manual and checklist-driven, and it is unclear which checklist items can be assessed from visual evidence alone. This study evaluates vision-language model (VLM) capabilities and limits for checklist-based inspection of temporary traffic control using the 65-item Missouri Department of Transportation Work Zone Inspection Checklist. Drive-by video inspection is formulated as a checklist-filling task. A per-item feasibility analysis routes each item to one of four modu...
  </details>

- **2026-12-20** — Chenxu Zhang, Jianchao Tan, Jiayu Qin et al. — [Understanding the "Recursive" in Recursive Self-Improvement: Lessons from Automated Kernel Optimization](http://arxiv.org/abs/2612.33075v1)
  <details><summary>📄 Abstract</summary>
  Coding agents plateau in local optima during kernel optimization because successive edits tune around an unchanged hardware bottleneck. Recursive self-improvement asks whether execution experience can improve not only the target kernel, but also the optimizer guiding future searches -- and help construct stronger successor optimizers. We introduce RSI-Kernel, a two-loop AI accelerator kernel optimization framework decoupling the accepted kernel, structured mechanism evidence, and conditional sea...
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

- **2026-12-19** — Minghua Wang, Vasileios Maroulas — [Quantum Estimation of Normalized Persistent Sheaf Betti Numbers](http://arxiv.org/abs/2612.32559v1)
  <details><summary>📄 Abstract</summary>
  A persistent sheaf Betti number counts independent cohomology classes that extend from a subcomplex to the ambient simplicial complex. We give a quantum algorithm for estimating this count as a fraction of the cochain dimension of the subcomplex in the same degree. The algorithm queries simplex membership, stalk dimensions, and entries of facet restriction maps in superposition. We use quantum singular value transformation to implement two nested polynomial filters. The first approximates an ort...
  </details>

- **2026-12-19** — Juan Felipe Carmona, Jorge Cely, Yiby Karolina Morales — [Fine-Tuning Language Models for Quantifier Elimination: Accuracy and Instability](http://arxiv.org/abs/2612.32547v1)
  <details><summary>📄 Abstract</summary>
  Quantifier elimination replaces a formula containing "there exists" or "for all" with an equivalent formula without quantifiers. We study how well two language models perform this task in dense linear orders without endpoints. We fine-tuned both models on 1,870 input-target pairs and evaluated them on 200 formulas from held-out structural families. For answers in the required format, we checked equivalence on every ordering of the free variables, including ties, and used Z3 to search for counter...
  </details>

- **2026-12-19** — Bhanu Prakash Vangala, Sai Tharun Reddy Mulka, Tanaya Krishna Jupalli et al. — [The Cost of Forgetting: Joint Execution and Context Optimization for Secure Computer-Using Agents](http://arxiv.org/abs/2612.32538v1)
  <details><summary>📄 Abstract</summary>
  Computer-Using Agents (CUAs) interact with graphical user interfaces to perform tasks on behalf of users. Researchers are developing CUAs for long-horizon tasks, from managing workflows across applications to controlling laboratory instruments. Repeatedly processing the growing history of screenshots, extracted text, and actions increases token consumption and can exhaust the context window. Cropping screenshots and summarizing earlier interactions reduce this overhead but may discard informatio...
  </details>

- **2026-12-19** — Jingduo Pan, Kaidi Yang, Junfang Wang et al. — [DuplexCUA-Bench: Benchmarking Full-Duplex Voice Agents for Computer Use](http://arxiv.org/abs/2612.32416v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in full-duplex speech models and computer-use agents have opened up new possibilities for continuous human-agent interaction. Through speech, users can guide, correct, or redirect agents while they perform computer tasks. However, existing benchmarks provide limited insight into how reliably agents adapt their ongoing actions to user speech. We introduce DuplexCUA-Bench, a bilingual benchmark for evaluating full-duplex voice agents across 15 Web and 14 native macOS applications. ...
  </details>

- **2026-12-19** — Yuxin Cao, Wei Song, Xuefei Yin et al. — [Diagnosing and Repairing Output Degeneration in Video Large Language Models](http://arxiv.org/abs/2612.32359v1)
  <details><summary>📄 Abstract</summary>
  Video large language models (VideoLLMs) often produce empty, truncated, garbled, or looping responses that semantic benchmarks miss. We show that these failures have two origins. Contract faults arise when the deployed configuration departs from what a checkpoint was trained for. We trace the degenerate outputs of LLaVA-NeXT-Video to a position overflow in its released inference script and show that half precision makes Molmo2 emit only exclamation marks. Intrinsic loops persist in every model u...
  </details>

- **2026-12-19** — Junhyeong Hwangbo, Soohyun Lee, Hyeon Jeon et al. — [TranslActive: Supporting Translators' Active Intervention in Machine Translation with LLMs](http://arxiv.org/abs/2612.32274v1)
  <details><summary>📄 Abstract</summary>
  Machine translation is commonly integrated into translators' work through post-editing, which limits them to passively editing machine output. This workflow reduces their control over the translation process, relegating them to less creative and more mechanical tasks. We aim to facilitate their autonomy and expertise throughout the machine translation process by aligning LLMs with their cognitive processes and professional workflows. Through iterative design with translation professors, we intro...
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


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 779 |
| prompt-injection | 772 |
| memory-poisoning | 62 |
| tool-use-attack | 194 |
| backdoor | 613 |
| adversarial-attack | 714 |
| privacy-leakage | 4906 |
| steganography | 106 |
| misuse | 1480 |
| red-teaming | 167 |
| vulnerability | 4580 |
| defense | 4633 |
| alignment | 4291 |
| robustness | 4688 |
| watermark | 957 |
| unlearning | 150 |
| agent-safety | 72 |
| benchmark | 84 |
| survey | 525 |
| other | 13412 |

---

📚 **全部 43185 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-22 13:21:17*