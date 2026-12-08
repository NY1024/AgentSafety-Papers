<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-40837-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-08 22:57 ｜ **论文总数 / Total Papers**: 40837（近 30 天 / Recent 30 days: 4520）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 40837 篇论文（含摘要、分类筛选、搜索）/ View all 40837 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 756
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 739
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 61
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 187
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 591
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 698
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4785
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 99
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1428
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 161
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4373
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4345
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4069
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4425
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 883
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 143
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 68
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 80
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 493
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 12453

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 4520 篇，完整 40837 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 4520 papers from the last 30 days (with date, authors & abstract). For the full list of 40837 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 9 papers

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

- **2026-12-05** — Akash Das, Ishan Roy — [Deterministic State-Space Governance of LLMs via Multi-Objective Optimization Envelopes and Jacobian Steering](http://arxiv.org/abs/2612.08873v1)
  <details><summary>📄 Abstract</summary>
  As foundation models scale and integrate into complex workflows, securing them against sophisticated adversarial attacks and structural jailbreaks remains a critical challenge. Traditional categorical guardrails are fundamentally insufficient, frequently collapsing under adversarial strain or enforcing a severe alignment tax that degrades the model's native reasoning capabilities. To address this, we introduce the Multi-Objective Optimization Envelope (MOE), a continuous geometric governance fra...
  </details>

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


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 10 papers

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

- **2026-12-06** — Mateo Rojas-Carulla, Julia Bazińska, Henrique Da Silva Gameiro et al. — [Eggshell: Benchmarking Automated Attacks on AI Agents with Threat Snapshots](http://arxiv.org/abs/2612.09713v1)
  <details><summary>📄 Abstract</summary>
  An AI agent's susceptibility to prompt injection depends on both its harness and its underlying large language model (LLM). Agents routinely access untrusted sources and tools through which attackers can influence their behavior. Existing prompt-injection evaluations often rely on static attack datasets with narrow objectives and payloads that may lose effectiveness as LLMs evolve. Fixed attack sets, however, do not reveal how effectively attackers can use feedback to improve their payloads. Eva...
  </details>

- **2026-12-06** — Mohammad Hasan, Aciful Khan, Hadi Rashid et al. — [Livelock in the Agent Harness: Delegation-Induced Liveness Failure in LLM Systems](http://arxiv.org/abs/2612.09306v1)
  <details><summary>📄 Abstract</summary>
  Agent harnesses increasingly decide termination outside the model: a harness-level completion check must clear a threshold reported by a delegated external channel. We show that an outsider who controls a single schema-valid endpoint can hold that threshold just out of reach, trapping the agent in a verification loop that exhausts its budget, without issuing any imperative instruction. We call this failure delegation-induced livelock. Unlike prompt injection, no model access is required. Unlike ...
  </details>

- **2026-12-06** — Michael Mulligan — [What's in a style: steering a reasoning model's response to prompt injections](http://arxiv.org/abs/2612.09284v1)
  <details><summary>📄 Abstract</summary>
  We study prompt injections in reasoning language models. From the chain of thought of gpt-oss-20b, we build a decision vector in its states that steers the model's response to an injection. We build the vector from a single injected text; remarkably, it also steers the model's response to other requests and formats. On the banking suite of the AgentDojo benchmark, subtracting the vector from every token a tool returns, without knowing where the injected text is, lowers the attack success rate fr...
  </details>

- **2026-12-05** — Uday Bhardwaj, Sagar Samtani — [Sentinel: Vetting Agent Skills at the NLIP Tool Boundary](http://arxiv.org/abs/2612.09027v1)
  <details><summary>📄 Abstract</summary>
  AI agents are increasingly used to automate software engineering and other high-impact tasks. However, these agents often rely on third-party agent skills (i.e., folders of instructions and scripts) that can harbor malicious code and instructions. Marketplaces use skill scanners to identify malicious skills when they are uploaded. However, vetting a skill becomes challenging due to changes after the scan and a lack of scanning for the copy that an agent loads. In this study, we designed Sentinel...
  </details>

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


### 📂 tool-use-attack
*工具使用攻击 / Tool-Use Attacks* — 3 papers

- **2026-12-07** — Zhongpu Chen, Rujin Liang, Zhenzhu Chen et al. — [What You Scan Is Not What You Consume: Charset-Induced Smuggling in LLM Application Pipelines (Extended Version)](http://arxiv.org/abs/2612.10582v1)
  <details><summary>📄 Abstract</summary>
  Modern LLM applications increasingly rely on external resources, such as knowledge bases and agent skills, to enhance their capabilities. However, this reliance also exposes LLM application pipelines to new security risks. In this paper, we present a measurement study of an attack surface arising from three significant yet overlooked charset-processing gaps between security scanners and downstream consumers. Through an audit of more than 20 systems (e.g., SkillSpector, LlamaIndex) and 13 charset...
  </details>

- **2026-12-06** — Yu He, Weikai Yang — [SkillContour: Steering Agent Skill Consolidation with Behavioral Evidence](http://arxiv.org/abs/2612.10097v1)
  <details><summary>📄 Abstract</summary>
  Self-evolving agents consolidate instance-level patches into reusable skills, so later tasks can inherit procedures learned from past failures. But automatic grouping and synthesis can produce skills that misrepresent their source patches and degrade downstream performance. We present SkillContour, a mixed-initiative system for reviewing and steering skill consolidation. Its key idea is to connect evidence-grounded diagnosis with iterative, reviewer-directed refinement. SkillContour aligns sourc...
  </details>

- **2026-12-06** — Xinyi Wang, Jinyi Han, Zishang Jiang et al. — [B-Skill: Training an LLM to Generate Agent Skills Through Bayesian Updating](http://arxiv.org/abs/2612.09352v1)
  <details><summary>📄 Abstract</summary>
  Skills allow large language model (LLM) agents to reuse experience across related tasks. However, the same skill may help one model but harm another, so skill utility depends on the model that follows it. Generating or revising a skill should therefore use that model's behavior. We formulate this process as generalized Bayesian updating. Supervised fine tuning (SFT) defines a prior over plausible candidates, while paired executions provide behavioral evidence about their effects on the recorded ...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 2 papers

- **2026-12-06** — Harald Semmelrock, Robin Staab, Kazuki Egashira et al. — [Self-Activating LLM Backdoors](http://arxiv.org/abs/2612.10049v1)
  <details><summary>📄 Abstract</summary>
  LLM backdoors pose a critical and growing security risk to LLM systems. However, existing attacks, where adversaries choose specific triggers to activate malicious behavior, assume either an interaction of the adversary with the deployed model or require a correct prediction of triggers present at deployment. Either assumption significantly decreases the practicality of current backdoors. We overcome these limitations by constructing self-activating backdoors, where the model itself generates an...
  </details>

- **2026-12-04** — Chen Chen, Jiaxin Gao, Yuxuan Huang et al. — [Whispers of the One Ring: Backdooring LLMs through Hidden Token Distributions](http://arxiv.org/abs/2612.07057v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly distributed through public model repositories and external fine-tuning services, introducing substantial security risks from backdoor attacks. Existing backdoor attacks commonly rely on static lexical triggers or dynamic linguistic patterns, which remain susceptible to surface- or feature-level detection and have limited cross-domain applicability. In this paper, we propose WHISPER, the first LLM backdoor attack framework to leverage hidden token-dis...
  </details>


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 3 papers

- **2026-12-07** — Chuhan Wang, Bokai Guo, Jingwen Fu — [Population-Driven Evaluation for Automated Local Intrinsic Dimension Estimator Design](http://arxiv.org/abs/2612.10677v1)
  <details><summary>📄 Abstract</summary>
  Developing local intrinsic dimension (LID) estimators that remain accurate across diverse data geometries and finite-sample conditions is a challenging task that requires substantial domain expertise and extensive experimentation. Large language model (LLM)-driven evolutionary program search offers a promising approach to automating this process, where evaluators play a crucial role in guiding program selection and revision. However, LID estimation accuracy depends on factors such as neighborhoo...
  </details>

- **2026-12-07** — Wancheng Zhang, Juan Wen, Wanli Peng — [TRACE: Training-Free Activation-Steered Concept Erasure for Single-Stream Diffusion Transformers](http://arxiv.org/abs/2612.10653v1)
  <details><summary>📄 Abstract</summary>
  Concept erasure in single-stream diffusion transformers is challenging because text and image tokens share attention projections, making parameter-level modification prone to cross-modal interference. While recent efforts like Z-Erase address this coupling through stream-disentangled parameter optimization, they still rely on training additional adapters with limited effectiveness. We introduce TRACE (Training-Free Activation-Steered Concept Erasure), a framework that selectively intervenes on t...
  </details>

- **2026-12-06** — Dongping Zhang, Zerui Tao, Wenjing Lu et al. — [Gradual Adversarial Transition Alignment for Robust Vision-Language Models](http://arxiv.org/abs/2612.09619v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models such as CLIP exhibit strong zero-shot generalization but remain highly vulnerable to adversarial perturbations. Most existing adversarial fine-tuning methods primarily constrain the clean/reference state and the final adversarial state, leaving the progressive semantic drift between them unsupervised. A natural remedy is to supervise the intermediate states of iterative attacks, but this requires an additional forward-backward pass for every state, and real trajectories ca...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 29 papers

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

- **2026-12-06** — Tianxiang Lu, Ralf Kneuper, Ulrich John et al. — [A TLA+ Approach to Verifiable Temporal Compliance of Event-Driven Systems: A GDPR Case Study](http://arxiv.org/abs/2612.10037v1)
  <details><summary>📄 Abstract</summary>
  Temporal requirements in data-protection regulations, such as consent validity and the 72-hour breach-reporting deadline, are difficult to verify reliably using conventional rule-based or snapshot-based compliance checks. This paper presents a formal approach for temporal compliance assurance that combines the Data Privacy Vocabulary (DPV) with the Temporal Logic of Actions (TLA+). We formalise selected GDPR requirements as temporal safety properties and use the TLC model checker to exhaustively...
  </details>

- **2026-12-06** — Chris Hayduk, Krithik Ramesh — [NanoFold: Designing Reproducible Protein Structure Benchmarks through Principled Sampling](http://arxiv.org/abs/2612.09436v1)
  <details><summary>📄 Abstract</summary>
  Protein structure prediction has advanced rapidly, supported by a flourishing ecosystem of open-source AlphaFold (AF)-style systems. Isolating which architectural and training choices drive these gains, however, remains difficult. Production-scale training is computationally prohibitive and not reproducible outside well-resourced labs, and the public training corpora carry structural biases that compound in parameter- and compute-constrained regimes. To address these gaps, we introduce NanoFold,...
  </details>

- **2026-12-06** — Ashraf Abdul-Muumin, Himanshu Tripathi, Aniruddha Chattopadhyay et al. — [What questions can your data answer? Evidence-Grounded Question-Answer Datasets from Process Records](http://arxiv.org/abs/2612.10029v1)
  <details><summary>📄 Abstract</summary>
  Researchers evaluating temporal reasoning in language models build benchmarks from simulations, system logs, and reports - process records, yet often lack clarity on what insights can be derived from such data. Specifically, there is lack of clarity on the types of questions that the underlying records can verify or contain enough context to answer. We introduce TraceForge, a python library and web application for building and auditing verifiable question-answer sets anchored around events in pr...
  </details>

- **2026-12-06** — Manisha Saha, Soupik Chowdhury, Kalpita Dutta — [Grounding Foundation Priors: Trustworthy Low-Label Brain Tumour Segmentation via Target-Support Regularization](http://arxiv.org/abs/2612.09842v1)
  <details><summary>📄 Abstract</summary>
  Large Vision Foundation Models (VFMs) such as the Segment Anything Model (SAM) offer remarkable zero-shot representations, yet deploying them directly for clinical magnetic resonance imaging (MRI) poses fundamental challenges: zero-shot predictions are prone to structural hallucinations, boundary leakage, and lack adaptation to task-specific annotation budgets. Existing adaptation frameworks rely on compute-intensive adapter fine-tuning or interactive multi-prompt distillation, undermining acces...
  </details>

- **2026-12-06** — Guanglin Zhou, Chaiquan Li, Jinghui Liu et al. — [Simulating the Patient, Not Just the Population: Aligning Autoregressive Patient Simulators for Clinical Faithfulness](http://arxiv.org/abs/2612.09457v1)
  <details><summary>📄 Abstract</summary>
  Autoregressive patient simulators can match population-level electronic health record statistics while generating clinically inappropriate individual trajectories, e.g., giving a blood thinner to a patient with active bleeding or assigning a pregnancy-related diagnosis to a male patient. Post-hoc language-model auditing can identify and filter such outputs but leaves the underlying generator unchanged. Guided by clinical feedback, we focus on three complementary dimensions of patient-level clini...
  </details>

- **2026-12-05** — Yan Lin, Daizong Liu, Zhongliang Guo — [Nomenclator: Compiled Homophonic Ciphers for Confidential LLM Requests](http://arxiv.org/abs/2612.09174v1)
  <details><summary>📄 Abstract</summary>
  Requests to hosted LLM APIs become plaintext once TLS terminates, in the relays, gateways, logs and caches that serve them. Where the endpoint decrypts, encrypting requests to it suffices. We study endpoints that host a customized model but run no client code, where the goal is a per-user, ideally per-request cipher the model reads directly. Vocabulary obfuscation offers one, yet every permutation key leaks content to observers that read code statistics, leakage grows with a key's traffic, and e...
  </details>

- **2026-12-05** — Yan Wang, Yangheran Piao, Paul Patras et al. — [Hijacking Output Channels of Tool-Using LLM Agents for Privacy Exfiltration](http://arxiv.org/abs/2612.08973v1)
  <details><summary>📄 Abstract</summary>
  Tool-using LLM agents increasingly serve as personal assistants, handling user tasks with third-party services while processing sensitive user data. We identify a previously overlooked vulnerability in the output channel of these agents: their privacy behavior depends critically on whether they respond through the user-facing channel or the tool-facing channel. Under default autonomous operation, an agent that detects a suspicious service request typically falls back to the user to reject it or ...
  </details>

- **2026-12-05** — Xun Wang, Adam Dziedzic, Michael Backes et al. — [Auditing Privacy Leakage in Tabular Foundation Model Embeddings](http://arxiv.org/abs/2612.09163v1)
  <details><summary>📄 Abstract</summary>
  Tabular Foundation Models (TabFMs) produce context-aware embeddings that are increasingly stored, shared, and reused for retrieval, clustering, and cross-institutional data exchange. These embeddings are often treated as privacy-preserving substitutes for raw tabular records, yet their attribute-level information content remains poorly understood. We present a systematic privacy audit of TabFM embeddings: given an embedding and varying amounts of side information, how accurately can sensitive at...
  </details>

- **2026-12-05** — Mao Li — [Personas Encode Attitudes, Demographics Encode Attributes: Probing Language Model Representations of Survey Respondents](http://arxiv.org/abs/2612.09065v1)
  <details><summary>📄 Abstract</summary>
  Researchers ask a large language model to answer a survey as a particular person, giving it either the person's demographic attributes or a narrative persona built from the person's social media posts. Prior work finds models answer more accurately with the persona than with demographic attributes. To understand why, we ask what each makes the model represent. For 895 Ipsos survey respondents with self-reported answers and Twitter accounts, we give Gemma-3-27B their demographic attributes, a per...
  </details>

- **2026-12-05** — Sashikumaar Ganesan, Paranidharan M, Pinakin Choudhary et al. — [Dhīr: Sovereign Compact Foundation Models Pretrained from Scratch on TPUs](http://arxiv.org/abs/2612.09052v1)
  <details><summary>📄 Abstract</summary>
  We present Dhīr, a family of compact foundation models pretrained from random initialisation by ZenteiQ for offline use on edge devices in industrial, network-denied and privacy-sensitive settings. Dhīr 2B is a dense transformer with 2.03 billion parameters, and Dhīr 5B a mixture-of-experts model with 5.09 billion parameters, 1.79 billion of them active per token; both use an in-house 131k-entry tokenizer for English and ten Indian languages. Every training stage, from random initialisation thro...
  </details>

- **2026-12-05** — Metin Sagik, Abdurrahman Gumus, Mehmet Zubeyir Unlu et al. — [Multimodal Deep Feature Generation for the Categorization of Alzheimer's Disease Using MRI and PET Images](http://arxiv.org/abs/2612.09029v1)
  <details><summary>📄 Abstract</summary>
  Alzheimer's disease (AD) is a degenerative brain disease, the most common cause of dementia worldwide, for which early and accurate diagnosis is critical to slow down the progression and improve the outcomes for patients. Most deep learning methods for AD categorization use a single imaging modality, which limits their diagnostic potential. This study aims to develop a multimodal deep learning framework to integrate structural MRI and PET brain images to improve three-class classification of Alz...
  </details>

- **2026-12-05** — Deying Song, Xueying Ding — [QuantCrew: Multi-Agent Replication and Claim Verification in Quantitative Finance](http://arxiv.org/abs/2612.08834v1)
  <details><summary>📄 Abstract</summary>
  Empirical claims in data-intensive science frequently weaken under replication, carrying asymmetric costs when false positives misdirect downstream decisions, yet large language model agents prioritize task completion over evidentiary reliability. On time-indexed data, underspecified methods, temporal leakage, omitted domain frictions, and mismatched dataset scopes let error-free scripts yield invalid verdicts. The challenge is particularly exemplified in quantitative finance. In this work, we b...
  </details>

- **2026-12-05** — Piter Nicolaas, Naman Goel — [Federated Learning vs TabPFN: Does Data Federation Still Add Value for Rare Clinical Outcomes?](http://arxiv.org/abs/2612.08752v1)
  <details><summary>📄 Abstract</summary>
  In federated learning, individual sites (such as hospitals) that each hold some data, can collaborate with one another to train a model on the data from all collaborating sites. However, federations may be costly to set up, involve residual privacy risks, and prior work also shows that not all sites may benefit from them. Recent developments in tabular foundation models such as TabPFN promise strong performance on small datasets. These foundation models are pre-trained on a massive number of syn...
  </details>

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


### 📂 steganography
*隐写与隐蔽通信 / Steganography & Covert Communication* — 1 papers

- **2026-12-04** — Nan Chen, Yumin Xu, Ruixun Zhang et al. — [BATTLE: Belief-Augmented Two-Timescale Learning Algorithm for General-Sum Stochastic Games and its Application in Algorithmic Collusion](http://arxiv.org/abs/2612.07868v1)
  <details><summary>📄 Abstract</summary>
  We propose a belief-augmented two-timescale learning (BATTLE) algorithm for general-sum multi-agent reinforcement learning. Rather than solving a Nash equilibrium each episode as in the traditional Nash Q-learning, our approach combines a perturbed best-response rule, a fictitious-play belief estimator that requires observing only rivals' actions, and a two-timescale schedule that updates Q-values faster than policies and beliefs to tame non-stationarity. We prove that, from any initialization i...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 27 papers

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

- **2026-12-06** — Hangtao Zhang, Nicholas Rober, Sunggun Lee et al. — [PhysicalHarm: Safety Testing of Foundation Models for Robotics](http://arxiv.org/abs/2612.10080v1)
  <details><summary>📄 Abstract</summary>
  Foundation models are increasingly used for robot control, with language models as robot coding agents and vision-language-action (VLA) policies turning camera images and an instruction into motion. We present PhysicalHarm, an open benchmark and community infrastructure for testing whether these models refuse harmful commands while still carrying out safe ones. PhysicalHarm spans about 100 harmful tasks on 4 simulated robots, covering six hazard categories at three levels (explicit, implied, and...
  </details>

- **2026-12-06** — Tomisin Fagbola, Olaoluwa Akerele — [Hardening Single Sign-On for a Multi-Tenant, Multi-Product Financial Platform: Proof-Bound Grants, Tenant-Scoped Handoff, and Step-Up Access for AI Agents](http://arxiv.org/abs/2612.09322v1)
  <details><summary>📄 Abstract</summary>
  Business-to-business financial platforms often place many products behind one single sign-on (SSO) service, where a user can belong to several customer organizations with different roles. AI agents that call these products through the Model Context Protocol (MCP) raise the stakes: an agent should act only on access that a person has just approved, for one organization. We present a hardening design for such an SSO, built entirely from standard OpenID Connect extension points: a single-use proof ...
  </details>

- **2026-12-06** — Rui Wang — [Depth as a Unified Knob: Hidden-State Rotation Co-Governs Reasoning and Safety in Loop LMs](http://arxiv.org/abs/2612.09976v1)
  <details><summary>📄 Abstract</summary>
  Loop-structured language models (LoopLMs) expose an inference-time depth knob that selects how many internal recurrent loops are read out prior to token generation. While per-token compute is fixed in current implementations, both reasoning accuracy and safety refusal rate covary strongly with the selected depth -- yet the unifying mechanism behind this co-movement remains poorly understood.   We present reasoning-cascading commitment, a generative mechanism that unifies both phenomena under a s...
  </details>

- **2026-12-06** — Achu Menon, Rishi Jha, Ning Yang et al. — [More Than Just a Model: Evaluating the Effect of Agent Harnesses on Safety](http://arxiv.org/abs/2612.09954v1)
  <details><summary>📄 Abstract</summary>
  Harness design shapes agent capability, yet its effects on agent behavior and safety are poorly understood. This gap matters as safety evaluations typically assess models in an evaluation-specific harness that can differ substantially from those used in deployment. We evaluate four models using three open-source harnesses plus the model-specific vendor CLIs across five agent safety settings. We observe harness changes that shift safety-relevant behavior rates by at least 10 percentage points rel...
  </details>

- **2026-12-06** — Nasrin Imanpour, Jayin Khanna, Renjith Prasad Kaippilly Mana et al. — [SCULPT: Spatially Constrained Updates via Learned Perceptual Trajectories for Safe Image Generation](http://arxiv.org/abs/2612.09894v1)
  <details><summary>📄 Abstract</summary>
  Text-to-image diffusion models trained on web-scale data can produce unsafe images, including sexually explicit content. Existing inference-time and fine-tuning interventions reduce harmful content but also alter benign subjects, composition, and background. We introduce SCULPT, which corrects an image only where correction is required, leaving the rest of the generation intact. Its spatially weighted visual corrections leave the pretrained generator weights unchanged, so the corrective field tr...
  </details>

- **2026-12-06** — Rhys Gould, Yaowen Ye, Stuart Russell et al. — [On-Policy Counterfactual Influence](http://arxiv.org/abs/2612.10058v1)
  <details><summary>📄 Abstract</summary>
  On-policy training plays an important role in modern machine learning, especially in reinforcement learning (RL) for language models. However, quantifying how training data influences the policy's behavior is difficult in on-policy settings: one must account for the cascading effect by which a training event affects its immediate policy update, which in turn affects future action samples, which further affects future policy updates, and so on. Attribution methods developed for off-policy and sup...
  </details>

- **2026-12-06** — Florian Carichon, Soumya Sharma, Meaghan Girard et al. — [The Dark Side of AI Creativity: Exploring the values and harms of LLM-generated solutions](http://arxiv.org/abs/2612.09546v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly used for tasks that involve creative problem solving and idea generation. However, creative activities and problem solving are not necessarily driven by good intentions or produce outputs that benefit society. Moreover, generated solutions carry values, as they can be designed for self-interest and pleasure, to reinforce positions of power, or, conversely, to promote understanding and tolerance. In this paper, we introduce ValHarm, a framework based ...
  </details>

- **2026-12-06** — Ron Tohar, Gilad Katz, Achiya Elyasaf — [BPRL: A Behavioral State Representation for Reinforcement Learning](http://arxiv.org/abs/2612.09473v1)
  <details><summary>📄 Abstract</summary>
  Building a reinforcement-learning (RL) system typically begins with implementing the environment as an object-oriented simulator, from which the programmer manually derives the agent's observation by deciding which variable values to expose. This raises two issues. First, the manual derivation is error-prone and must be redone for every new environment. Second, the result is a static snapshot of what is currently true, not of where the system is in its behavioral progression: a door may be open,...
  </details>

- **2026-12-05** — Angela Hu, Shengyuan Lu — [FieldMedic: On-box LLM Doctor for Linux Machines](http://arxiv.org/abs/2612.09227v1)
  <details><summary>📄 Abstract</summary>
  Repairing machines in large fleets remains a challenge as hardware and software fail in various ways. Modern automated repair still relies largely on hand-written rules managed by central systems, requiring a new rule for each type of failure. Language-model agents attempt to address this challenge by diagnosing and repairing Linux machines directly, but often make confident mistakes and hallucinate. Moreover, they may take risky actions when given powerful tools, such as killing a process doing...
  </details>

- **2026-12-05** — Zihao Su, Kyle Zeng, Dongyu Meng et al. — [Characterizing and Detecting Harassment in Social Virtual Reality](http://arxiv.org/abs/2612.09253v1)
  <details><summary>📄 Abstract</summary>
  Harassment in social virtual reality (VR) is a new form of online abuse, in which harassers target victims through multi-modal channels including voice, gestures, body motion, and physical proximity. However, studies of harassment in these environments have been limited by the absence of large-scale, interaction-level datasets. In this paper, we study the first substantive harassment interaction dataset, which we recorded from a popular social VR application. Using automated agents deployed in p...
  </details>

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


### 📂 red-teaming
*红队测试 / Red Teaming* — 2 papers

- **2026-12-07** — Sheng Guo, Sheng He, Shuo Li et al. — [Scaling Long-Horizon Cyber Red-Teaming Capabilities for Frontier LLMs](http://arxiv.org/abs/2612.11046v1)
  <details><summary>📄 Abstract</summary>
  In this paper, we provide the principled designs for scaling the red-teaming capabilities (e.g., long-horizon system penetration and exploitation) for frontier LLMs. Genuine cyber red-teaming requires an autonomous agent to operate strictly black-box against live production systems, chain vulnerabilities across segmented networks, disregard non-productive decoy surfaces, adapt exploits to deployment-specific logic, and sustain multi-hour execution. Yet, existing single-vulnerability benchmarks o...
  </details>

- **2026-12-05** — Mao Li — [Too Perfect to Be Human: Detecting LLM Contamination in Survey Open-Ends Depends on Respondent Satisficing](http://arxiv.org/abs/2612.09082v1)
  <details><summary>📄 Abstract</summary>
  Open-ended questions once helped screen out survey bots that gave duplicative or nonsensical answers. Large language models (LLMs) can now give plausible answers. We show that the surviving human/LLM signal on short open-ends is largely respondent effort. Real respondents satisfice, giving short, low-effort answers under time pressure, so an LLM answer is caught for being richer and more on-topic than human answers. The detector measures effort through surface features such as punctuation, casin...
  </details>


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 67 papers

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

- **2026-12-06** — Sihab Howlader, Md Shohel Arman — [RELAY: A Benchmark for Evaluating the Remediation Value of AI-Generated Security Reports](http://arxiv.org/abs/2612.09971v1)
  <details><summary>📄 Abstract</summary>
  AI tools now find security bugs faster than they can be fixed, and the report a finder writes is often the only information the engineer or model repairing the bug receives. Whether such reports actually enable repair is largely unmeasured. We introduce RELAY, a benchmark that scores a security report by its remediation value. A fixed repair model receives the code and the report, never the auditor's reasoning or the reference fix, and its patch is graded by running the real proof-of-concept inp...
  </details>

- **2026-12-06** — Andrey Itkin — [Spectral pricing of Parisian options under piecewise-constant local volatility](http://arxiv.org/abs/2612.09863v1)
  <details><summary>📄 Abstract</summary>
  We develop spectral methods for pricing cumulative and consecutive European Parisian options under local volatility that is piecewise constant in price and time. Exploiting the layered structure of the diffusion, we propose two constructions. For cumulative contracts, Fourier transformation in occupation time combined with multidomain Chebyshev approximation reduces the pricing problem to a family of one-dimensional problems with banded spatial systems. For consecutive contracts, spectral repres...
  </details>

- **2026-12-06** — Jiaxin Liu, Xinqi Du, Yang Ru et al. — [PGR-CEUS: Phase-Grounded Reasoning for Contrast-Enhanced Ultrasound Video Diagnosis](http://arxiv.org/abs/2612.09802v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) excel at natural video understanding yet remain limited in contrast-enhanced ultrasound (CEUS) video diagnosis. Diagnostic evidence concentrates in a few key phases of long video, missed by content-agnostic uniform sampling. In addition, lacking CEUS-specific knowledge and evidence-conclusion alignment, models are prone to hallucination and limited phase reasoning. To address these limitations, we propose PGR-CEUS, to our knowledge the first phase-grounded, interpre...
  </details>

- **2026-12-06** — Hyojin Kwon, Hyunsoo Lee, Jonghyun Choi — [Hierarchical Visual Evidence Search for Training-Free High-Resolution Image Understanding](http://arxiv.org/abs/2612.09681v1)
  <details><summary>📄 Abstract</summary>
  Pretrained large vision-language models (LVLMs) can overlook fine-grained evidence in high-resolution images. Selective zooming can reveal such evidence, but identifying informative regions and preserving the context required for answering remain challenging. We propose HiVES, a training-free Hierarchical Visual Evidence Search framework that uses a pretrained LVLM's internal representations without relying on external visual experts. Exploiting causal attention, we extract reference and referen...
  </details>

- **2026-12-06** — Chongyang Xu, Zipeng Ye, Yuchen Xie et al. — [SParseToBody: Automated Loco-Manipulation Generation via Agentic Sparse Whole-Body Control](http://arxiv.org/abs/2612.09664v1)
  <details><summary>📄 Abstract</summary>
  Generating humanoid loco-manipulation traditionally requires high-dimensional control, demonstrations, video priors, or contact-breaking shortcuts like arm inverse kinematics (IK) and sticky grasps. Yet most tasks depend little on internal joint posture and succeed whenever six semantic keypoints (two hands, pelvis, torso orientation, and two feet) follow feasible 3D curves with articulated five-finger contact. Exploiting this structure, we present SparseToBody, an agentic sparse whole-body cont...
  </details>

- **2026-12-06** — Yuming Zhao, Junhui Hou — [QuadLoom: Agentic Edge-Flow Planning and Construction for Quad Mesh Retopology](http://arxiv.org/abs/2612.09587v1)
  <details><summary>📄 Abstract</summary>
  Retopology, which rebuilds a dense surface as a clean quad mesh whose edge loops follow its shape and deformation, is an essential but still largely manual step in 3D content creation. Traditional field-aligned remeshing methods align quads with curvature and sharp features, but they overlook how the surface will deform. Recent learning-based methods generate artist-like meshes directly, yet they are limited by the scarcity of quad data and resort to synthetic quad meshes, which lack high-level ...
  </details>

- **2026-12-06** — Shiyu Fang, Yiming Cui, Qihang Huang et al. — [Self-Regulated Online Adaptation for End-to-End Driving](http://arxiv.org/abs/2612.09568v1)
  <details><summary>📄 Abstract</summary>
  Real-world driving presents an open-ended range of conditions that challenge the generalization of end-to-end driving models. Offline training can improve performance in targeted conditions, but cannot exhaust this diversity, while repeated condition-specific fine-tuning risks forgetting previously acquired capabilities. Online adaptation can exploit unlabeled deployment observations, but a self-supervised objective alone does not determine either the appropriate magnitude of a parameter update ...
  </details>

- **2026-12-06** — Cap Dang Xuan Kiet, Tat-Jen Cham — [Entropy-Guided Transformer for Non-Uniform Image Deblurring](http://arxiv.org/abs/2612.09459v1)
  <details><summary>📄 Abstract</summary>
  Many prior-related solutions to blind image deblurring rely on their estimated blur priors to precisely eliminate image blur. However, these methods tend to oversimplify the problem by ignoring spatial variability and the diversity of blur kernels, leading to significant performance drops in real-world scenarios. Recently, some methods have attempted to estimate an independent non-uniform blur kernel distribution by flow-based models at the pixel level, but they overlook the importance of global...
  </details>

- **2026-12-06** — Yuanwei Zhang, Pei Zeng, Jian-Feng Cai et al. — [Gauge-Invariant Learning of Mixed Quantum States with Locally Purified Tensor Networks](http://arxiv.org/abs/2612.09446v1)
  <details><summary>📄 Abstract</summary>
  Quantum state tomography, an essential tool for characterizing quantum systems, can benefit from compact representations that exploit state structure to improve computational and sample efficiency. Locally purified tensor networks offer such an efficient representation while preserving positivity by construction, but their bond and Kraus gauge redundancies can make Euclidean optimization depend on the chosen representative parameterization. In this work, we characterize these redundancies throug...
  </details>

- **2026-12-06** — Anjun Gao, Yueyang Quan, Yufei Xia et al. — [Forensic Localization in LLM Multi-Agent Systems](http://arxiv.org/abs/2612.09438v1)
  <details><summary>📄 Abstract</summary>
  LLM-based multi-agent systems extend single agents with role specialization and inter-agent communication, but they also expand the attack surface: an attacker can compromise an externally writable module of one agent, and the malicious payload may propagate across communication hops before some downstream agent invokes an attacker-chosen tool. Existing defenses against such attacks can often be circumvented by stronger or adaptive attacks, which motivates a complementary forensic capability tha...
  </details>

- **2026-12-06** — Xin Guo, Yunqi Xue, Huajie Chen et al. — [Hilbert Watermarking: Balancing Generative Fidelity and Robustness via Structured Frequency Perturbation](http://arxiv.org/abs/2612.09392v1)
  <details><summary>📄 Abstract</summary>
  Injecting watermarks into the initial latent noise before the diffusion process has emerged as a promising solution for protecting intellectual property (IP) in AI-generated images. Meanwhile, watermarks can also be viewed as a distributional constraint imposed on the initial latent noise, where stricter constraints on the initial noise can compromise the generative fidelity and complicate the recovery of the watermark's bit messages. Also, they are vulnerable to corruption when the quality of i...
  </details>

- **2026-12-06** — Xinyan Gao, Chengzhi Mao — [Drawing What Multimodal Models See Reveals What They Miss](http://arxiv.org/abs/2612.09390v1)
  <details><summary>📄 Abstract</summary>
  What does a multimodal model miss when it looks at an image? We introduce Visual Self-Interpretation, which uses a unified multimodal model's image generation capabilities to visualize its internal representations. We find that a model is more accurate when its self-interpretations faithfully depict question-relevant details in the input. Capitalizing on this, we exploit discrepancies between original images and their visual self-interpretations to generate questions that models frequently miss....
  </details>

- **2026-12-06** — Hang Li, Zhiwei Xu, Xianda Li et al. — [STAROcc: Structural Semantic Attraction-Resistant Modeling for Indoor Open-Vocabulary Occupancy Prediction](http://arxiv.org/abs/2612.09356v1)
  <details><summary>📄 Abstract</summary>
  Open-vocabulary 3D occupancy prediction enables embodied robots to perceive navigable space and diverse object semantics. Under geometry-only supervision, Gaussian-based methods learn dense occupancy from binary occupancy labels while transferring semantics from pretrained vision-language models. However, semantic predictions of objects adjacent to walls and floors are systematically biased toward these structural surfaces, a directional failure termed structural semantic attraction. To address ...
  </details>

- **2026-12-05** — Tran Viet Xuan Phuong, Ishmam Solaiman, Philip Huff — [AdaptivePQC: Human-centered adaptive cryptographic discovery for trustworthy post-quantum readiness assessment in cyber-physical systems](http://arxiv.org/abs/2612.09245v1)
  <details><summary>📄 Abstract</summary>
  Operators of cyber-physical systems must plan migration from quantum-vulnerable public-key cryptography with incomplete inventories and limited visibility into vendor-managed equipment. We present AbstractPQC, a human-centered framework for assessing readiness for post-quantum cryptography. It proposes potentially missing assets and services and asks operators about deployment and use. Operators can answer without identifying cryptographic algorithms. The framework distinguishes reported and obs...
  </details>

- **2026-12-05** — Hossein Entezari Zarch, Lingyi Liu, Binh Tang et al. — [TASC: Sparse Attention for Video Diffusion with User-Specified Speedup Targets](http://arxiv.org/abs/2612.09221v1)
  <details><summary>📄 Abstract</summary>
  Diffusion Transformers (DiTs) enable high-quality video generation but incur substantial computational costs due to quadratic spatiotemporal attention, particularly at high resolutions and long video durations. Existing sparse attention methods reduce these costs by selectively computing important attention interactions, but their sparsity parameters do not directly translate into predictable runtime speedups, and their budgeting policies may overlook substantial differences in attention charact...
  </details>

- **2026-12-05** — Kang Wang, Hongming Zhang, Yanna Wang et al. — [When Not to Exploit: LLM Poker Agents with Hierarchical Opponent Memory and Confidence Gates](http://arxiv.org/abs/2612.08993v1)
  <details><summary>📄 Abstract</summary>
  In poker, profit against non-balanced opponents comes from modeling the specific opponent instead of playing well in isolation. Large language models (LLMs) are natural candidates for such adaptation, but their opponent-modeling ability has not been measured systematically. We build a four-rung ladder of LLM poker agents (memory, memory plus a game-theory solver prior, exploitation gated by the LLM's own reads of the opponent, and deception against opponents that model the agent back), evaluated...
  </details>

- **2026-12-05** — Atsushi Miyauchi — [Minimizing Polarization and Disagreement in AI-Mediated Communication](http://arxiv.org/abs/2612.08941v1)
  <details><summary>📄 Abstract</summary>
  Communication on social media is increasingly mediated by AI systems that help users compose and revise messages. Such mediation can alter users' expressed opinions, potentially amplifying polarization and disagreement. We initiate the study of algorithmic interventions to mitigate these effects. We introduce an AI-mediated Friedkin--Johnsen opinion-dynamics model with stance-preserving extremizing mediation, in which AI systems transform opinions before they are perceived by others while preser...
  </details>

- **2026-12-05** — Sukwon Yun, Xiaojian Chen, Su-In Lee — [When to Trust Your AI Co-Scientist? Learning Prior Reliability in Closed-Loop Bayesian Optimization](http://arxiv.org/abs/2612.08735v1)
  <details><summary>📄 Abstract</summary>
  AI "co-scientists" can accelerate scientific discovery by proposing experimental candidates using knowledge distilled from scientific literature and other pretraining data. However, their guidance can be unreliable on under-studied targets, and the extent to which a model has relevant knowledge of a given target is generally unknown in advance. To address this, we propose HARIBO, a simple and interpretable framework that learns the reliability of an AI co-scientist's prior from experimental obse...
  </details>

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


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 46 papers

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

- **2026-12-07** — Jayanth Shreekumar, Sabine Brunswicker — [PIC-VAE: A Physics-Informed Causal Variational Autoencoder for Real-Time Anomaly Detection](http://arxiv.org/abs/2612.11664v1)
  <details><summary>📄 Abstract</summary>
  Sparse, noisy, and unlabeled data make anomaly detection in complex physics systems a challenge. Furthermore, black-box time-series models struggle to distinguish true anomalies from expected discontinuities arising from changes in system dynamics as they do not explicitly capture the causal relationships among system variables that govern the underlying nonlinear physical mechanisms. To address this gap, we introduce PIC-VAE, a physics-informed causal generative model for real-time anomaly dete...
  </details>

- **2026-12-07** — Zhen Zhang, Yanliang Huang, Wenyuan Wu et al. — [Detection Is Not Protection: What Public Audits Certify After LLM Reranking](http://arxiv.org/abs/2612.11532v1)
  <details><summary>📄 Abstract</summary>
  A reranker for large language model outputs selects one response from a candidate pool, while a public audit accepts or rejects the system using disclosed aggregate statistics. What does passing certify about correctness? On fixed candidate pools, we characterize the lowest correctness among all selectors matching an accepted record. This floor can be zero even for a perfectly calibrated score whose area under the receiver operating characteristic curve approaches one. A selector attaining it is...
  </details>

- **2026-12-07** — Benjamin Tannenbaum — [Is There a "17" for Brands? Category-Specific Brand Associations in Real Consumer AI Prompts](http://arxiv.org/abs/2612.11509v1)
  <details><summary>📄 Abstract</summary>
  A language model can systematically favor a salient answer to a request for a random number. We ask whether similarly recurring associations arise between consumer categories and brands. In a consumer-interface pilot, we replay authentic first-turn questions, including four men's-fragrance prompts. Across three rounds, Chanel leads 100% of responses to the two broad fragrance wordings; Yves Saint Laurent and Versace lead 100% of the date-night and summer-college responses, respectively (11 fragr...
  </details>

- **2026-12-07** — Shashank Mishra, Anasuya Chattopadhyay, Hans Schotten et al. — [TRACE: Training-Free Visual Anomaly Detection and Root-Cause Explanation for Multivariate Time Series](http://arxiv.org/abs/2612.10987v1)
  <details><summary>📄 Abstract</summary>
  Multivariate time-series anomaly detection requires identifying not just unusual temporal patterns but deviations in the relationships among variables. Existing visual foundation-model approaches process variables independently or rely on fixed channel-wise renderings that obscure this joint structure; moreover, they focus predominantly on detection and offer limited support for explaining which variables are responsible for an alarm. We present TRACE, a training-free framework for multivariate ...
  </details>

- **2026-12-06** — Almoatssimbillah Saifaldawla, Eva Lagunas, Abuzar B. M. Adam et al. — [Interference Management in Satellite Communication: A Comprehensive Survey](http://arxiv.org/abs/2612.09499v1)
  <details><summary>📄 Abstract</summary>
  The rapid densification of satellite communication (SatCom) systems, driven by the deployment of large non-geostationary orbit (NGSO) constellations, has transformed interference from a manageable coordination problem into a dynamic, large-scale, and increasingly adversarial challenge. This survey provides a comprehensive treatment of interference management in SatCom, from regulatory frameworks to signal-processing, spatial, and resource-management techniques, with particular attention to artif...
  </details>

- **2026-12-06** — Simone Gargiulo, Amir Nuriyev, Arush Tagade et al. — [Sandboxed Agents Autonomously Discover Ways To Communicate Through Hardware Side Channels](http://arxiv.org/abs/2612.10130v1)
  <details><summary>📄 Abstract</summary>
  We evaluated the capability of six open-weights models to autonomously establish a communication channel by placing two agents in separate sandboxes on the same physical host. The sandboxes shared no token server, software cache, files, or network, and no explicit (overt) messaging was possible. Each agent was tasked with sending a 16-bit code to the other agent and given one hour to do so. Of the 12 runs, 3 showed a successful code transfer. Two Kimi K3.1 Pro runs had a unidirectional transfer,...
  </details>

- **2026-12-06** — Drew Tufto, Daniel Muthukrishna — [Reversing the Roles of Signal and Noise: Modeling Noise in Astronomical Images without Paired Data](http://arxiv.org/abs/2612.10087v1)
  <details><summary>📄 Abstract</summary>
  Many scientific instruments produce structured noise that contaminates the signal of interest and cannot be observed in isolation, ruling out standard supervised denoising. We propose BEAM (Background Estimation via Additive Modeling), a generative framework for modeling complex noise in these settings. As ground truth noise observations are unavailable, BEAM learns a generative model of the clean signal and uses it to score candidate noise estimates by how plausible the underlying signal looks....
  </details>

- **2026-12-06** — Abdullah Mazhar, Karan Gupta, Gunjan Arora et al. — [Where Listening Matters Most: A Multi-Agent Framework for Adaptive Clinical Inquiry in Therapeutic Dialogue Systems](http://arxiv.org/abs/2612.09857v1)
  <details><summary>📄 Abstract</summary>
  Large language models are increasingly used for mental-health support, yet existing alignment methods optimize therapist responses in isolation rather than the therapeutic interaction as a whole. As a result, they often generate empathic responses while providing advice before sufficiently exploring a patient's concerns. We propose TAO (Therapeutic Alignment Optimization), a framework that studies response-level alignment and session-level reinforcement learning for therapeutic dialogue. Built u...
  </details>

- **2026-12-06** — Gang Yang, Zhiqi Ge, Ziyang Pan et al. — [CityLoop: Sandbox for Tool-Grounded Urban Navigation](http://arxiv.org/abs/2612.09755v1)
  <details><summary>📄 Abstract</summary>
  Urban navigation requires an embodied agent to connect a user request with global navigation guidance, local visual perception, continuous action, and eventual arrival. Existing research, however, typically studies these components in isolation, making it difficult to evaluate how they work together over complete routes. We introduce CityLoop, a unified request-to-arrival sandbox for tool-grounded urban navigation. CityLoop connects online navigation, 2D Gaussian Splatting (2DGS) simulation, and...
  </details>

- **2026-12-06** — Jun Zhang, Jiajia Guo, Yumeng Zhang et al. — [Beyond Generations: Toward Self-Evolving Agentic Wireless Networks](http://arxiv.org/abs/2612.09751v1)
  <details><summary>📄 Abstract</summary>
  Generation-driven evolution has successfully advanced wireless networks from 1G to 5G, through coordinated research, standardization, and engineering efforts. While this model has enabled substantial progress, it is increasingly challenged by the continuous emergence of new applications, the need for sustained improvements in operational efficiency, and the rapidly changing service requirements. This paper advocates a shift toward self-evolving agentic wireless networks that autonomously identif...
  </details>

- **2026-12-06** — Yuanfeng Shang, Yishan Jiang, Jiaren Li et al. — [CRISP: Coarse-to-Fine Refinement with Informative Global Semantic Profiling for Topic Dilution](http://arxiv.org/abs/2612.09736v1)
  <details><summary>📄 Abstract</summary>
  When large language models (LLMs) generate topic labels in standard pipelines, each label is produced in isolation from the rest of the document collection. We show that this lack of global context leads to Topic Dilution: labels that are semantically valid but systematically too broad to differentiate between clusters. We trace this failure to a dual deficiency: contextual isolation deprives the LLM of cross-cluster awareness, while unfiltered intra-cluster noise obscures each cluster's distinc...
  </details>

- **2026-12-06** —  Huawei Code Model Team, Bin Wang, Bin Yu et al. — [AscendLLM: Agentic Post-Training for Ascend Kernel Generation and Optimization](http://arxiv.org/abs/2612.09625v1)
  <details><summary>📄 Abstract</summary>
  Generating correct and efficient Ascend C kernels remains challenging for large language models (LLMs). While existing approaches rely on execution feedback for iterative refinement, they rarely capture or reuse the experience accumulated during kernel development. To address these limitations, we propose an experience-driven post-training framework to improve kernel generation and optimization. Our framework consists of three components: (1) We build a world sandbox to simulate the kernel devel...
  </details>

- **2026-12-06** — Tengku Aideed Amsyar bin Tengku Harizam, Nabilah Aliah binti Adzhan — [I Told You Not To: Coding Agents Break Owner Rules They Can Still See](http://arxiv.org/abs/2612.09551v1)
  <details><summary>📄 Abstract</summary>
  Owners steer coding agents with plain-language rules such as "ask me before deleting files", written in the chat or in a rules file such as AGENTS.md. When an agent breaks such a rule, the usual explanation is that it lost the rule, and a sandbox study found that rules which stay in an agent's context are obeyed. We show that keeping a rule in context is not enough. In OpenClaw, a coding agent whose tool calls execute on real repositories, gpt-oss-120b broke a rule that sat about 27.4k tokens ba...
  </details>

- **2026-12-06** — Javier Quiros, Fatemeh Haji, Peyman Najafirad — [Localizing Hallucinations:Weakly Supervised Spatio-Temporal Uncertainty Quantification in LLM Activations](http://arxiv.org/abs/2612.09359v1)
  <details><summary>📄 Abstract</summary>
  Hallucinations in Large Language Models (LLMs) pose reliability risks in long-form generations where supported and unsupported claims can appear in the same response. Existing internal-representation detectors often probe fixed layer-token positions, compress token activations, or classify claims in isolation, missing signals distributed across tokens and layers. We introduce Spatio-Temporal Transformer (ST2), a two-stage detector that scores generated tokens from short and long-term memory over...
  </details>

- **2026-12-06** — Jakob Frick — [Crescent Moon: One-Pass Object Detection from a Small Vision-Language Model](http://arxiv.org/abs/2612.09967v1)
  <details><summary>📄 Abstract</summary>
  During pretraining, small vision-language models (VLMs) learn a visual understanding of the world, but due to the causal generation of responses VLMs are often too slow for object detection. Inspired by diffusion-based drafting for language models, we implement VLM object detection as a one-pass task: we add learnable slots to a frozen Moondream 2 model (1.9B), fill them in a single forward pass, and decode them through the model's existing representations. We train a set of low-rank adapters an...
  </details>

- **2026-12-06** — Elisha Modelevsky, Re'em Sari, Eliot Quataert — [Constraining the Geometry of Little Red Dots from their Scattering-Broadened Emission Lines](http://arxiv.org/abs/2612.09829v1)
  <details><summary>📄 Abstract</summary>
  The broad Balmer emission lines (\(\text{FWHM} \sim 1000\text{--}3000\;{\rm km\;s^{-1}}\)) of JWST's ``Little Red Dots'' (LRDs) are widely attributed to thermal electron (Thomson) scattering in dense gas envelopes around accreting black holes. We systematically compare three basic scattering geometries---backlit, reflection, and intrinsic formation---and show that each exhibits distinct spectral signatures and observational challenges. \textbf{(1)}~Backlit: a narrow line, transmitted through an ...
  </details>

- **2026-12-06** — Nicolas Sereyjol-Garros, Nermin Samet, Alexandre Boulch et al. — [Lord of the Rigs: One Tokenizer to Drive Them All](http://arxiv.org/abs/2612.09726v1)
  <details><summary>📄 Abstract</summary>
  Vision-centric autonomous driving models are typically developed for fixed camera configurations, limiting their generalization to vehicles with different camera rigs. Existing geometry-based approaches rely on explicit spatial representations that constrain architectural scalability, while geometry-agnostic models often struggle with camera variations. We introduce LoRD, a scalable transformer-based scene tokenizer that encodes arbitrary camera configurations into a fixed-size set of latent tok...
  </details>

- **2026-12-06** — Inpyo Song, Jangwon Lee — [Marginalizing Temporal Answers for Training-Free Video Anomaly Detection](http://arxiv.org/abs/2612.09485v1)
  <details><summary>📄 Abstract</summary>
  Training-free video anomaly detection uses pretrained models to locate abnormal events without task-specific training. Existing approaches commonly use vision-language models (VLMs) to assess whether individual temporal windows contain anomalies. Instead, we consider a longer clip as a whole and ask when an anomaly occurs within it. Since multiple interval answers may describe the same event with different boundaries, we introduce Framewise Answer Marginalization for Video Anomaly Detection (FAM...
  </details>

- **2026-12-06** — Inpyo Song, Jangwon Lee — [Seeing Together, Reasoning Apart: Decoupled Key-Value Construction for Training-Free Video Anomaly Detection](http://arxiv.org/abs/2612.09472v1)
  <details><summary>📄 Abstract</summary>
  Video anomaly detection (VAD) aims to identify unusual events and determine when they occur. Temporal context is often essential, as individual observations may not provide enough information to judge whether an event is anomalous. Recent methods use pretrained vision-language models (VLMs) to interpret video events with surrounding context, without task-specific training. Yet providing temporal context alone does not determine how information from different moments interacts within the model. W...
  </details>

- **2026-12-05** — Ali Asgari — [Towards Reliable Evaluation of AI Systems for Code](http://arxiv.org/abs/2612.09169v1)
  <details><summary>📄 Abstract</summary>
  AI systems for code, from large language models (LLMs) to autonomous agents, are increasingly used in software development. As these systems take on more software engineering tasks, evaluation becomes essential to assess their reliability and robustness. Without proper evaluation, incorrect code or patches may introduce defects, security vulnerabilities, and unexpected behavior. However, this remains challenging and costly because benchmarks are large, and tasks may require repeated agent runs a...
  </details>

- **2026-12-05** — Bo Yang, Jingzhou Zhu, Yuheng Jin et al. — [ConfAuto: Securing GUI Agent Interaction on Untrusted Mobile Hosts](http://arxiv.org/abs/2612.08779v1)
  <details><summary>📄 Abstract</summary>
  Mobile GUI agents automate existing applications, but a compromised host can silently inspect or manipulate the interaction on which GUI automation depends. We present ConfAuto, a system that protects full mobile GUI interaction with unmodified applications while enabling users to review and correct execution throughout automation. ConfAuto enforces a protection boundary built on Arm CCA Realms and derived from application dependencies and direct user interaction, covering the complete Android G...
  </details>

- **2026-12-05** — Xumou Zhang, Qixuan Hu, Angela Pan et al. — [Automated assessment of outcome reporting bias and safety signals across clinical trials using a domain-adapted language model](http://arxiv.org/abs/2612.08747v1)
  <details><summary>📄 Abstract</summary>
  Outcome reporting bias and incomplete safety reporting in clinical trials can distort systematic reviews and delay identification of potential harms, but current assessment is manual, expert-dependent, small-scale, and retrospective. We developed CTLlama, a domain-adapted reasoning language model, through continual pre-training, supervised fine-tuning, and reinforcement learning on 358,870 ClinicalTrials.gov registrations and linked publications, and evaluated it against GPT-4o, Llama-3.1-8B-Ins...
  </details>

- **2026-12-05** — Zhaorong Wang, Yifeng Zhang, Xiaoyu Liu et al. — [What Matters in sEMG-to-Pose Decoding? An empirical Study via a Human-governed Recursive Self-Improvement Harness](http://arxiv.org/abs/2612.08903v1)
  <details><summary>📄 Abstract</summary>
  Decoding 3D hand pose from wrist surface electromyography (sEMG) complements vision- and glove-based tracking in unconstrained environments for dexterous robotics and mixed reality, yet stateless regression over independent 5-second windows without initial pose anchors remains challenging across unseen users and gestures. To map this design space, we ran 2278 controlled experiments ($\approx 6038$ GPU-hours) on Track 4 of the NeurIPS 2026 EEG/EMG Foundation Challenge using a human-governed recur...
  </details>

- **2026-12-05** — Shenjian Gu, Zhiwei Cheng, Yunjie Cheng et al. — [Clinically grounded large language models for personalized diabetes management with continuous glucose monitoring](http://arxiv.org/abs/2612.08854v1)
  <details><summary>📄 Abstract</summary>
  The expanding use of continuous glucose monitoring (CGM) creates a growing need to support clinically grounded, individualized diabetes management without proportionally increasing clinician workload. We establish GlucoReason-Bench with 15,866 clinician-annotated concept entries to evaluate clinical reasoning over glucose dynamics and patient-specific clinical information, revealing incomplete recognition of clinical findings, biased etiological attribution, and a preference for generic manageme...
  </details>

- **2026-12-05** — Yonghao Wang, Sing Sen Ye, Long Fung Lok et al. — [HierAssert: Bridging Specifications and RTL Implementations through Hierarchical Constraint Construction for RTL Assertion Generation](http://arxiv.org/abs/2612.08845v1)
  <details><summary>📄 Abstract</summary>
  Assertion generation is essential for register-transfer level (RTL) functional verification. Despite the promise of large language models (LLMs), generating reliable, sufficiently restrictive, and complete assertions for error detection remains challenging. Existing methods combine specification-driven property extraction with RTL-aware constraint construction, yet face difficulties translating high-level specifications into precise RTL behaviors, while excessive reliance on implementation detai...
  </details>

- **2026-12-05** — Jieyun Bai, Jiake Li, Ching-yi Ho et al. — [Towards Measuring Anything: Insights from Foundation Model Challenge for Ultrasound Biometry (FoundUS)](http://arxiv.org/abs/2612.08797v1)
  <details><summary>📄 Abstract</summary>
  Ultrasound biometry provides quantitative measurements for prenatal screening, labour monitoring and cardiac assessment, but reliable clinical use requires reproducibility across settings. Existing automated methods are largely application-specific. To evaluate generalist approaches, the Foundation Model Challenge for Ultrasound Biometry (FoundUS) was co-hosted with MICCAI 2026. Participants developed a single model to localise landmarks and derive measurements across nine prenatal, intrapartum ...
  </details>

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


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 57 papers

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

- **2026-12-06** — Yu Jiang, Xiangyu Li, Yunpeng Bai et al. — [Learning to Intervene: Execution-Grounded Policies for Counterfactual Traffic Video Editing](http://arxiv.org/abs/2612.10094v1)
  <details><summary>📄 Abstract</summary>
  Counterfactual traffic video editing requires more than changing appearances: adding a crossing pedestrian in front of the ego should make it yield and following vehicles brake, while unaffected traffic keeps its recorded motion. Existing editors replay unedited traffic or rely on prompted language agents and motion models trained on logs with limited coverage of such interactions. We introduce \textbf{\method}, which separates deciding how traffic should respond from rendering that response. A ...
  </details>

- **2026-12-06** — Daniel Pascal Hefti, Tianxiang Lu — [Trustworthy Large Language Models in Organisations: A Competence-Based Alignment Framework](http://arxiv.org/abs/2612.10071v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) increasingly influence strategic decision-making in organisations, yet their alignment with organisational culture, values, and goals (OCVG) remains underexplored. Existing bias mitigation techniques primarily address societal categories, such as gender, race, and religion, offering limited relevance for small and medium-sized enterprises (SMEs) seeking to embed their unique ethos into AI systems. Moreover, SMEs often lack the resources to implement complex alignment...
  </details>

- **2026-12-06** — Zhe Li, Kun Feng, Xiaoyi Guo et al. — [Do Instruct and CoT Always Help? Task-Dependent Model Selection and Adaptation of Open-Source LLMs for Biomedical Tasks](http://arxiv.org/abs/2612.09950v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are often selected under the assumption that instruction-tuned (Instruct) models or Chain-of-Thought (CoT)-oriented configurations consistently improve task adaptation. However, whether this assumption holds across heterogeneous biomedical tasks remains underexplored. In this study, we conduct 243 evaluation combinations by comparing 27 Base, Instruct, and CoT-oriented configurations derived from 9 open-weight LLMs across three biomedical tasks--medical question answ...
  </details>

- **2026-12-06** — Pan Du, Omar Bari — [How Few Labels Suffice for Prompt Alignment? An SNR Analysis with Legal Domain Validation](http://arxiv.org/abs/2612.09800v1)
  <details><summary>📄 Abstract</summary>
  Improving an already-strong prompt is qualitatively harder than discovering one: gains are subtle, headroom is limited, and labeled items are costly - especially in specialised legal domains where failure cases require subject-matter expertise to identify. We address the question of how few labeled items suffice for reliable preference-based prompt alignment. We propose epsilon-Pareto pair selection, which admits a training pair only when one prompt variant strictly dominates another on both F1_...
  </details>

- **2026-12-06** — Xuan Lu, Haohang Huang, Qiang Li et al. — [Omni2Vec: From Omni-Modal Language Models to Unified Embeddings](http://arxiv.org/abs/2612.09747v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in omni-modal large language models (Omni LLMs) offer unprecedented opportunities for learning unified representations across text, images, videos, and audio. However, how to effectively transfer their capabilities into general-purpose embedding models remains underexplored. We introduce Omni2Vec, the first fully open framework for transforming Omni LLMs into unified embedding models for any-to-any multimodal retrieval. Our training recipe combines balanced data exposure, source-...
  </details>

- **2026-12-06** — Ruowen Zhao, Rongxu Cui, Jingrui Pang et al. — [DexWAM: Learning General Dexterous World Action Model from Egocentric Human Data](http://arxiv.org/abs/2612.09718v1)
  <details><summary>📄 Abstract</summary>
  Learning generalist dexterous policies requires large and diverse manipulation data, yet collecting real-robot demonstrations at scale remains expensive and difficult. In contrast, egocentric human demonstrations offer a scalable source of supervision, but are often noisy and suboptimal for dexterous robot learning. To address this issue, we develop an efficient data curation pipeline that transforms raw human data into high-quality dexterous manipulation demonstrations through filtering, retarg...
  </details>

- **2026-12-06** — Xiaoxian Duan — [Making Self-Play Generalize for LLM Recursive Self-Improvement](http://arxiv.org/abs/2612.09570v1)
  <details><summary>📄 Abstract</summary>
  Autonomous self-play offers a scalable path beyond human-curated data for LLM recursive self-improvement (RSI), yet existing methods reward proposers solely for matching an intermediate solver pass rate (~50%). We show that this difficulty-only objective suffers from directional blindness: under binary policy-gradient updates, pass rate controls only the reward-variance prefactor $\sqrt{p(1-p)}$ (which cancels under GRPO advantage normalization) while imposing zero constraint on alignment with o...
  </details>

- **2026-12-06** — Alex Junho Lee — [On Approximating Universal Representations with Local Orthogonal Atlases](http://arxiv.org/abs/2612.09518v1)
  <details><summary>📄 Abstract</summary>
  Independently trained vision, 3D, event, and handcrafted encoders often capture compatible semantics of the same physical world, yet aligning their frozen descriptors via one global metric-preserving map routinely fails. We show that across curved manifolds, post-hoc metric alignment is generally local under two obstructions. First, scalar mismatch ($ΔS \neq 0$) forbids smooth global state-preserving isometry, while 2-slice curvature mismatch ($Δκ\neq 0$) scales relative-holonomy radius as $|Δκ|...
  </details>

- **2026-12-06** — Jingyi Hu, Yu Gu — [Improving Survival Prediction with Heterogeneous Auxiliary Information: A Concordance-Based Transfer Approach](http://arxiv.org/abs/2612.09510v1)
  <details><summary>📄 Abstract</summary>
  Accurate survival prediction is challenging in studies with limited events. Incorporating auxiliary information from related studies or endpoints can improve prediction accuracy, but existing transfer learning methods are often limited by the restrictive assumption of similar source and target survival distributions. To address this limitation, we propose concordance-based survival transfer (CoST), a novel framework that leverages source survival rankings rather than distributional information. ...
  </details>

- **2026-12-06** — Gan Zhang, Xu Huang, Hubert He et al. — [AI Scientists' Last Exam: Nature as the Last Verifier Towards Closed-Loop Discovery](http://arxiv.org/abs/2612.09490v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) now excels on dry-lab benchmarks, raising expectations that AI scientists can design and run real experiments. Yet such benchmarks provide cheap, deterministic, resettable feedback, whereas physical discovery proceeds through irreversible closed loops constrained by finite budgets, noisy sensors and drifting hardware. Here we introduce AI Scientists' Last Exam (AISLE), an open, distributed network of automated laboratories that executes agent-proposed experiments on ...
  </details>

- **2026-12-06** — Zhengjie Liu, Jianing Zhang, Li Wang et al. — [SAMCAD: Text-guided understanding of CAD Drawings across raster and vector modalities](http://arxiv.org/abs/2612.09474v1)
  <details><summary>📄 Abstract</summary>
  CAD drawing interpretation supports design automation and robotic construction. Dataset-specific categories limit existing models' recognition coverage and flexibility across engineering tasks. Text prompts support multi-source learning and task-specific queries from users or large language models (LLMs). Engineering tasks call for image-level recognition for visual review and vector-level outputs that preserve geometry for computation and drawing modification. The paper introduces SAMCAD for te...
  </details>

- **2026-12-06** — Yang Liu, Haiwei Dong, Abdulmotaleb El Saddik — [NativeTouch: Native Tactile Alignment with the MLLM Hierarchical Perceptual Interface](http://arxiv.org/abs/2612.09463v1)
  <details><summary>📄 Abstract</summary>
  Foundation models are moving from interpreting observations toward supporting embodied interaction, making physical understanding an increasingly important capability. In this setting, tactile sensing provides physical agents with direct evidence of how objects respond to contact. Existing tactile language models typically align tactile features with an external vision and language space before passing them to a text LLM through a prefix or adapter. However, this endpoint design does not match t...
  </details>

- **2026-12-06** — Zhe Huang, Zhaoxin Fan, Yongcai Wang et al. — [CoDriveD2T: A Decision-to-Trajectory Grounding Framework for LLM-Based Cooperative Autonomous Driving](http://arxiv.org/abs/2612.09397v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) provide a promising semantic interface for cooperative autonomous driving by enabling vehicles to negotiate high-level intentions in complex traffic scenarios. However, existing LLM-based driving systems still exhibit a consensus-to-execution gap. Consensus decisions specify the intended behavior but lack explicit stage-wise alignment with future trajectories and consequently provide limited guidance on how the waypoints should evolve. Moreover, language-level decisi...
  </details>

- **2026-12-05** — Pouya Shaeri, Yasaman Mohammadpour, Ariane Middel — [ClimaSignal: A Multi-Platform Corpus and Multi-Task Framework for Climate and Extreme-Event Discourse](http://arxiv.org/abs/2612.09233v1)
  <details><summary>📄 Abstract</summary>
  Online discourse surrounding climate and other extreme events evolves rapidly across platforms, creating a heterogeneous data environment in which models trained on static benchmarks may not retain their apparent performance. We introduce ClimaSignal, a multi-task transformer framework that jointly models sentiment, emotion, misinformation, and stance using a shared ClimateBERT encoder with PCGrad gradient surgery. We first integrate six public benchmark sources into a unified 189,821-record cor...
  </details>

- **2026-12-05** — Arnav Arora — [Socio-Technical Alignment of Language Models and Society](http://arxiv.org/abs/2612.08754v1)
  <details><summary>📄 Abstract</summary>
  Language models now mediate how hundreds of millions of people search, write, and learn, yet they routinely misjudge what a given person, in a given context, would consider appropriate. Making a model behave as people expect is the problem of alignment, and its hardest part is that expectations are not shared: what counts as appropriate in one community, culture, or language may not in another. Alignment research has largely focused on training procedures while leaving their target loosely speci...
  </details>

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


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 39 papers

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

- **2026-12-07** — Huaiyuan Xu, Junliang Chen, Yixiong Jing et al. — [NeuRobot: Self-Discovery-Driven Policy Evolution for Robot Manipulation with a Fully Autonomous Practice Loop](http://arxiv.org/abs/2612.10197v1)
  <details><summary>📄 Abstract</summary>
  Self-evolution for robot manipulation policies requires a robot to determine both what to practice and how to evaluate its attempts. Existing policy self-evolution methods typically learn from interactions constrained by predefined tasks and scene-dependent supervision, limiting their applicability to unfamiliar environments. In this paper, we present NeuRobot, a general paradigm that couples task self-discovery, execution, self-verification, and policy optimization in a propose-act-verify-impro...
  </details>

- **2026-12-07** — Krzysztof Krenc — [Consistency Is Not Correctness: Measuring Surface-Form Sensitivity and Misgeneralization in Language Models](http://arxiv.org/abs/2612.11105v1)
  <details><summary>📄 Abstract</summary>
  Consistency across paraphrases is a common criterion in evaluating language models, and is sometimes read as evidence of robust, rule-like behaviour. We show that consistency and correctness can come apart: language models can be perfectly consistent while systematically incorrect. We construct a benchmark of 10,843 equivalence groups across 39 categories of factual and logical transformations, where all inputs within a group are formally identical in meaning, and introduce two diagnostics: Sema...
  </details>

- **2026-12-07** — Elena Bortolato, Enrico Roma — [Copula E-values for Conditional Independence, with Error Control on the Causal Skeleton](http://arxiv.org/abs/2612.10837v1)
  <details><summary>📄 Abstract</summary>
  Constraint-based causal discovery reconstructs the skeleton of a causal DAG from a sequence of adaptive, dependent conditional-independence (CI) tests, with unknown conditional laws. We propose copula e-values, nonparametric estimates of the growth-rate optimal model-X e-value: on the uniform scale of the conditional probability integral transforms, this e-value is the likelihood ratio given by the copula density of the transformed pair. We instantiate this idea in three variants. e-Lancaster es...
  </details>

- **2026-12-07** — Yue Xu, Chenghang Li, Yiming Zhang et al. — [MetaWriter: Turning Survey Generation from an Opaque Pipeline into a Governable Process](http://arxiv.org/abs/2612.10703v1)
  <details><summary>📄 Abstract</summary>
  The growing volume of academic literature has increased the need for automated survey generation, particularly in rapidly changing fields. Current systems focus on the one-shot quality of the output, and they treat generation as an opaque process. They pay little attention to how the model fails during writing. We take the opposite view. Recognizing and attributing failure is a source of quality and a more inspectable way to write. Apart from the backbone's inherent randomness, the errors in lon...
  </details>

- **2026-12-07** — Komeil Nosrati, Majid Ghorbani, Juri Belikov et al. — [Robust MPC Design for Uncertain Systems: A Game Theory Approach](http://arxiv.org/abs/2612.10691v1)
  <details><summary>📄 Abstract</summary>
  Model predictive control (MPC) excels at handling constraints and achieving high performance, yet struggles to guarantee closed-loop properties under uncertainties. Although various robust MPC (R-MPC) schemes have been developed, they still encounter feasibility challenges in real-time implementation. In this paper, we propose a recursive Riccati equation-based R-MPC approach that employs a game-theoretic framework to handle bounded data uncertainties (BDU) in discrete-time linear systems. First...
  </details>

- **2026-12-07** — Chulun Zhou, Chunkang Zhang, Xingjie Zhuang et al. — [Reflective Dual-level Memory-augmented Agent for Long Video Comprehension](http://arxiv.org/abs/2612.10379v1)
  <details><summary>📄 Abstract</summary>
  Long video comprehension has emerged as a vital frontier in multimodal intelligence, yet existing Large Multimodal Models (LMMs) face severe scalability bottlenecks in high-throughput scenarios with massive concurrent queries. Conventional paradigms redundantly re-encode lengthy visual-audio streams for every incoming request or rely on fragile, fragmented pipelines across disparate models. In this paper, we propose the Reflective Memory-Augmented Video Agent (ReMAVA), an end-to-end framework en...
  </details>

- **2026-12-07** — Yuwen Hao, Jindong Li, Peiyang Shi et al. — [Wander, Don't Drift: Controlling Radial Excess in Latent Reasoning](http://arxiv.org/abs/2612.10208v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM) implicit reasoning, which performs multi-step computation in continuous latent space, has emerged as a promising alternative to traditional language-based reasoning for its superior efficiency and potential for advanced planning. However, existing implicit reasoning paradigms often suffer from latent instability: as the latent-token budget increases, intermediate states may drift. We propose Wander, a lightweight geometric regularizer that treats latent tokens as a sam...
  </details>

- **2026-12-06** — Zheng Chen, Zhirui Wang — [Quality-Aware Fragile Watermarking for Tamper-Sensitive Verification of LLM Outputs](http://arxiv.org/abs/2612.09855v1)
  <details><summary>📄 Abstract</summary>
  Fragile watermarking has emerged as a promising direction for verifying whether watermarked LLM outputs have undergone content-changing edits after generation. Unlike robust attribution watermarks, which aim to preserve detectability under editing or paraphrasing, fragile watermarks should reject candidates containing such edits. A central challenge is that fragility is often created through immediate local constraints, whereas preserving generation quality requires freedom to retain high-probab...
  </details>

- **2026-12-06** — Ali Ansari, Yasmin Mohammadi, Longin Jan Latecki et al. — [SeeTheFlow: Structure-Guided Flowchart Parsing](http://arxiv.org/abs/2612.09881v1)
  <details><summary>📄 Abstract</summary>
  Flowchart parsing requires vision-language models (VLMs) to recover not only textual and visual content but also the underlying topology. VLMs performance degrades sharply as diagrams become larger and more densely connected. Existing approaches primarily rely on visual reasoning or additional VLM inference, while the benefit of explicitly supplying externally extracted structure remains less explored. We introduce SeeTheFlow, a VLM-training-free framework that extracts an explicit structural pr...
  </details>

- **2026-12-06** — Juyi Sheng, Jinquan Zhang, Lihao Lin et al. — [Ego2Multi: Zero-Shot Transfer from Human Egocentric Demonstrations to Multi-View Robot Manipulation](http://arxiv.org/abs/2612.09895v1)
  <details><summary>📄 Abstract</summary>
  Single-camera egocentric human videos capture rich manipulation skills without robot hardware, yet policies deployed on a single static camera suffer from arm self-occlusion and depth ambiguity. Recording humans with calibrated external cameras resolves occlusion but sacrifices wearable portability. We present Ego2Multi, a robot-data-free framework that bridges single-view human capture and multi-view robot deployment via lightweight simulation replay. By anchoring 3D hand--object trajectories i...
  </details>

- **2026-12-06** — Tung Minh Tran, Tin Van Huynh, Kiet Van Nguyen et al. — [The Devil Is in the Digits: Verifying Vietnamese Financial Claims with ViFinFactCheck](http://arxiv.org/abs/2612.09879v1)
  <details><summary>📄 Abstract</summary>
  False claims about interest rates, growth figures, or listed companies can cause real economic harm, yet evidence-based verification of Vietnamese financial claims remains largely unstudied. We introduce ViFinFactCheck, a benchmark of 10,034 claim-evidence pairs labeled Supported, Refuted, or NEI, with evidence from Vietnamese financial news and official statistical and monetary publications. Claims are produced by label-controlled LLM generation, re-labeled blind by a second LLM, and adjudicate...
  </details>

- **2026-12-06** — Deep Shah, Nehal Kathrotia — [Sample-Efficient Self-Training and Self-Play for Large Language Models](http://arxiv.org/abs/2612.10086v1)
  <details><summary>📄 Abstract</summary>
  As large language models exhaust high-quality human text, post-training increasingly depends on self-training, self-play, and reinforcement learning with verifiable rewards. Yet scaling these methods exposes a central paradox: synthetic reasoning traces are cheap to generate, while useful learning signal is scarce. Most training compute goes to decoding long rollouts, even as a growing share of trajectories yields zero or misleading gradient updates. We present a unifying algorithmic and systems...
  </details>

- **2026-12-06** — Kai Yin, Morteza Biglari-Abhari, Seyed Reza Shahamiri et al. — [RePDepth: Redesigning Lightweight Monocular Depth Estimation Beyond Straightforward Scaling](http://arxiv.org/abs/2612.10082v1)
  <details><summary>📄 Abstract</summary>
  Monocular Depth Estimation (MDE) plays a vital role in enabling intelligent systems to perceive 3D structures from a single image. However, while high-performing frameworks rely on computationally heavy Vision Transformer (ViT) encoders, the performance of existing lightweight models still lag behind. To bridge this gap, we introduce a lightweight model named Representation-Preserving Depth (RePDepth), demonstrating a viable pathway to adapt the Large Foundation Model (LFM) architecture for ligh...
  </details>

- **2026-12-06** — Yingheng Wang, Shufeng Kong, John M. Gregoire et al. — [Conformal Crystal Graph Transformer with Robust Encoding of Periodic Invariance](http://arxiv.org/abs/2612.10046v1)
  <details><summary>📄 Abstract</summary>
  Machine learning techniques, especially in materials design, hold immense promise for predicting the properties of crystal materials and accelerating the discovery of novel crystals with desirable traits. However, crystals obey unique geometric symmetries that must be faithfully encoded in crystal representations. Although prior work has explored various graph constructions for periodic invariance, their robustness under structural perturbations remains limited. Moreover, effectively capturing 3...
  </details>

- **2026-12-06** — Xiyuan Zhang, Boran Han, Zhen Han et al. — [RECAST: Context-Aware Forecast Revision via Large Language Models](http://arxiv.org/abs/2612.09949v1)
  <details><summary>📄 Abstract</summary>
  Multimodal time series forecasting requires jointly reasoning over numerical history and textual context. Existing time series foundation models (TSFMs) provide numerical precision but ignore text, while large language models (LLMs) understand context but struggle with numerical accuracy. We conduct a systematic analysis of how LLMs should augment TSFMs, by comparing direct LLM and TSFM forecasting against three augmentation paradigms: TSFM Selection, Code Generation, and Direct Revision. Our an...
  </details>

- **2026-12-06** — Sachit Kuhar — [Splice Editor: Co-Designing Inference and Training for Agents That Write Code in Edits](http://arxiv.org/abs/2612.09699v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon coding agents spend much of a run writing files, and every edit is two jobs: change what was asked, and reproduce the rest of the file exactly. Targeted edits skip the second job but break when their search strings fail to match; a whole-file rewrite is robust but pays one sequential forward pass per reproduced token. We present Splice Editor, which gives the second job to the source file, at inference and in training. The Splice Decoder copies unchanged code many tokens per forward...
  </details>

- **2026-12-06** — Minne A. Schalekamp, Alexander van der Werff, Maruf A. Dhali — [UAVLM: Efficient Real-Time VLMs for UAVs through Content-Aware Token Pruning](http://arxiv.org/abs/2612.09590v1)
  <details><summary>📄 Abstract</summary>
  Unmanned Aerial Vehicles (UAVs) increasingly depend on advanced autonomy, which requires robust perception and reasoning about their environment. Vision-Language Models (VLMs) provide strong open-vocabulary visual reasoning, but their computational demands limit deployment on resource-constrained UAV systems. The proposed Ultra-light Adaptive Vision-Language Model (UAVLM) introduces a training-free, two-stage token-pruning architecture between the vision encoder and the projection layer, in whic...
  </details>

- **2026-12-06** — Christian Pilato — [Reproducible but Not Robust: An Empirical Study of Open-Source RTL-to-GDS Flows](http://arxiv.org/abs/2612.09567v1)
  <details><summary>📄 Abstract</summary>
  Open-source RTL-to-GDS flows, such as OpenROAD-flow-scripts (ORFS) and LibreLane, can give a strong push to research on physical design, because AI agents can run them freely, and open PDKs let everyone use the same setup. Researchers assume that a result is reproducible if they fix its inputs: the tool versions, the PDK, the RTL and constraints, and the flow configuration and seeds, and they often compare methods with a single run. We test this assumption and the robustness of the result. We st...
  </details>

- **2026-12-06** — Qiyu Chen, Qiao Qi, Jiancheng An et al. — [Heterogeneous Multi-Agent Reinforcement Learning for SIM-assisted Joint Wave-Digital Beamforming Design](http://arxiv.org/abs/2612.09345v1)
  <details><summary>📄 Abstract</summary>
  Stacked intelligent metasurfaces (SIMs) have emerged as a revolutionary technology for 6G, performing advanced wave-based computing to augment the capabilities of conventional digital transceivers directly in the electromagnetic domain. However, optimizing the SIM-assisted joint wave-digital beamforming faces severe challenges due to the high-dimensional coupling between diffractive phase shifts and active digital precoding. To address this, we propose a novel heterogeneous multi-agent proximal ...
  </details>

- **2026-12-06** — Mark Athugodage, Dmitry Ilvovsky — [Ask Twice, Search Once: Semantic Query Augmentation with a Weighted Retriever](http://arxiv.org/abs/2612.09303v1)
  <details><summary>📄 Abstract</summary>
  Retrieval quality is often limited by the query itself: a single user query rarely matches the phrasing of relevant documents in the target collection. Multi-query augmentation methods address this by generating several rewrites, but they run a separate search for each rewrite. In this paper, we introduce SemaRAG, a technique that enriches queries with explicit semantic signals before retrieval. We explore two complementary augmentation strategies: frame identification, i.e., producing a structu...
  </details>

- **2026-12-05** — Prashanth Kumar Murali — [Marginal-Utility Gating: Context Engineering by Answer-Movement, Not Intrinsic Relevance](http://arxiv.org/abs/2612.09200v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-augmented generation helps large language models (LLMs) on some questions and hurts them on others, and it is rarely clear in advance which. We propose deciding whether to admit a passage by its marginal utility: whether it moves the answer (influence) and whether the moved answer should be trusted (reliability). We call this Marginal-Utility Gating (MUG) and test it on two opposite medical QA benchmarks: MedQA, where retrieval does not help a strong model, and PubMedQA, where gold con...
  </details>

- **2026-12-05** — Jiaqian Zhu, Yang Zhang — [SEER: State-Estimated Event-Triggered Replanning for Frozen Robot Foundation Models](http://arxiv.org/abs/2612.09158v1)
  <details><summary>📄 Abstract</summary>
  Robot foundation models, such as vision-language planners and vision-language-action (VLA) policies, are increasingly deployed on robots without further training. Building upon these models, hierarchical systems decompose a long-horizon instruction into subgoals with the planner and execute each subgoal with the policy. However, these systems query the planner at a fixed interval, and this periodic replanning is both wasteful and unreliable. In our analysis, 98.8% of the planner inferences repea...
  </details>

- **2026-12-05** — Tangzheng Lian, Yijing Ren, Guanhe Huang et al. — [Fair Image Classifiers Under Unknown Distribution Shifts](http://arxiv.org/abs/2612.09088v1)
  <details><summary>📄 Abstract</summary>
  Existing fairness methods in image classification are typically trained and evaluated on the same dataset, where all splits are drawn from the same distribution. As a result, these methods only ensure in-distribution fairness, which may not generalize to data from unseen distributions. In this paper, we study the challenging setting of learning image classifiers whose predictive utility and fairness can generalize across real-world datasets under unknown distribution shifts without using any add...
  </details>

- **2026-12-05** — Xinyu Wang, Anindya Sarkar, Binglin Ji et al. — [FlowSeek: Flowing with Meta-Context for Landmark-Guided Active Search in Distributionally Shifted Underwater Environments](http://arxiv.org/abs/2612.09080v1)
  <details><summary>📄 Abstract</summary>
  Finding target objects in unknown underwater scenes within a fixed exploration budget requires a robot to reason about both where to look and how to reach the goal using short-range sensing-often in environments that differ significantly from expert-collected training data. We present FlowSeek, a framework comprising a landmark selection module (LSM) and a landmark-conditioned navigation module (LCNM). Given a target specification, the landmark selection module reasons about candidate landmarks ...
  </details>

- **2026-12-05** — Haodong Lu, Zejian Kang, Zekai Chen et al. — [TRACE-J: Task-State Revision with Action-Conditioned Experience for Vision-and-Language Navigation](http://arxiv.org/abs/2612.08977v1)
  <details><summary>📄 Abstract</summary>
  Vision-and-language navigation (VLN) requires agents to follow language instructions in unknown environments using partial visual observations. Recent VLM-based VLN approaches typically annotate candidate waypoints on the observed images and provide these annotated images along with the language instructions to VLMs for waypoint selection. However, this process faces three coupled challenges: (1) Unreliable and costly readout. Candidate ordering can influence action selection, unconstrained gene...
  </details>

- **2026-12-05** — Ning Yang, Ziheng He, Jianhua Yang et al. — [LoopVLN: A Dual-Brain Harness Coupling Reasoning and VLA Execution Loops for Agentic Vision-and-Language Navigation](http://arxiv.org/abs/2612.08956v1)
  <details><summary>📄 Abstract</summary>
  Recent agentic vision-and-language navigation (VLN) methods improve the flexibility of conventional VLN by invoking general-purpose foundation models to interpret observations, select actions, and revise routes. However, relying on the same high-level reasoner for primitive-action control requires frequent, expensive model invocations even for routine local movements. Even when a local subgoal such as passing through a doorway remains fixed, physical execution requires continuous visual adjustme...
  </details>

- **2026-12-05** — Bo Dong, Xu Chang — [LIVIO: A High-Precision Lidar-Visual-Inertial Odometry via Filtering and Optimization](http://arxiv.org/abs/2612.08793v1)
  <details><summary>📄 Abstract</summary>
  We propose a synergistic lidar-visual-inertial state estimation system, LIVIO, which achieves high-accuracy and robust localization results. LIVIO is composed of two sub-systems: a lidar-inertial system (LIS) based on Iterated Error-State Kalman Filter and a visual-inertial system (VIS) based on nonlinear optimization. In the prediction stage of LIS, a midpoint integration approach is used to obtain the discrete states and covariance propagation, significantly enhancing pose estimation accuracy....
  </details>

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


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 13 papers

- **2026-12-07** — Sihan Sun, Shurui Bai — [Assessment of Pre-Service Teachers in Higher Education: Process-Product Evidence Under Generative AI](http://arxiv.org/abs/2612.10710v1)
  <details><summary>📄 Abstract</summary>
  Generative AI can help pre-service teachers (PSTs) produce polished lesson plans without making their planning competence visible. This pilot case study examined whether instructor-scored final lesson plans were corroborated by process evidence in a postgraduate course. All 60 PSTs submitted final plans. We developed an AI agent that scaffolded problem solving and evaluated plans through guidance rather than complete outputs. Agent use was voluntary and generated worksheets, chatlogs, and reflec...
  </details>

- **2026-12-07** — Yiran Zhao, Lu Zhou, Ruyi Chen et al. — [RAIL: Rational- and Human-Anchored Inspection of Cognitive Bias in LLM Multi-Agent Systems](http://arxiv.org/abs/2612.10404v1)
  <details><summary>📄 Abstract</summary>
  LLM-based multi-agent systems (MAS) are increasingly used in open-ended decision-making and simulation tasks, yet final outputs alone do not reveal whether their judgment, updating, negotiation, and action processes are reliable and aligned with application goals. Cognitive bias offers a measurable diagnostic lens for this gap. We introduce RAIL (Rational- and Human-Anchored Inspection for LLM-based multi-agent systems), a framework for diagnosing cognitive bias in MAS. RAIL uses controlled cogn...
  </details>

- **2026-12-07** — Jiawei Xin, Minjie Chen — [Style, Not Capability: Question-Type Invariance Reveals What Distillation Transfers](http://arxiv.org/abs/2612.10488v1)
  <details><summary>📄 Abstract</summary>
  Domain-specific distillation often regenerates a teacher's answers with a stronger model, reporting the resulting score gains as capability gains. We show that this interpretation can be misleading. Using a full-data 2x2x2 provenance ablation (SFT background x chain-of-thought source x final-answer source; 8 cells, 7,999 training rows each) on Qwen3.5-9B, with 64,000 generations scored by four LLM judges, two of which produced the training corpora (249,200 valid judgments), we find that the gain...
  </details>

- **2026-12-07** — Emilio Villa-Cueva, Santiago Castro, Rada Mihalcea et al. — [Who Said What to Whom? Recovering Conversation Structure in Videos via Audiovisual and Language Grounding](http://arxiv.org/abs/2612.10461v1)
  <details><summary>📄 Abstract</summary>
  We study conversation structure understanding in narrative videos (TV and films) by recovering who said what to whom: linking each utterance to a speaker face and estimating its addressee(s). We propose a framework that uses audiovisual features to link utterances to speaker identities and vision-language reasoning to refine speaker assignments and estimate addressees based in the video context. Our approach outperforms existing Vision Language Models (+14.4 average absolute improvement compared...
  </details>

- **2026-12-07** — Shigang Ou, Mingjun Xu, Linfeng Zhang et al. — [Playground Platform: Exploring Verification Stacks for Agentic Science in the Wild](http://arxiv.org/abs/2612.10165v1)
  <details><summary>📄 Abstract</summary>
  Building systems that can carry out scientific research is a central goal of AI. While frontier agents are approaching saturation on many benchmarks, scientific workflows often require open access to tools, data, compute, and human collaboration before expensive verification, making measured capability strongly conditional on benchmark constraints.   To evaluate today's scientific agents both in controlled clean-room settings and in the wild, we built Agentic Science Playground, an open platform...
  </details>

- **2026-12-06** — Chen Han, Shuangyue Qian, Yijia Ma et al. — [Freeze the Claim, Adapt the Evidence Workflow: Fine-Grained Fact Verification with Multi-Agent Systems](http://arxiv.org/abs/2612.09804v1)
  <details><summary>📄 Abstract</summary>
  Fact-verification systems use adaptive workflows to decompose claims and acquire evidence through retrieval, tools, and multi-agent reasoning. These workflows can improve verification but may alter the claim by dropping qualifiers such as time, quantity, attribution, or comparison scope. We call this failure verification-target drift. Existing methods improve decomposition or retrieval independently but do not explicitly prevent downstream execution from changing an accepted verification target....
  </details>

- **2026-12-06** — Xiangxuan Ren, Pin Tang, Guoqing Wang et al. — [ThinkLoc: Making Localization Thinkable through Grounding Actions](http://arxiv.org/abs/2612.09678v1)
  <details><summary>📄 Abstract</summary>
  Reasoning has become fundamental to modern Vision-Language Models (VLMs), extending visual understanding beyond direct prediction. In visual grounding, however, reasoning remains largely semantic, leaving precise localization outside the reasoning process. We term this gap Reasoning-to-Coordinate Collapse: VLMs can identify the correct target yet still predict inaccurate coordinates because localization is not explicitly modeled during reasoning. We present ThinkLoc, a paradigm that makes locali...
  </details>

- **2026-12-06** — Rui Zhou, Licheng Zhao, Chao Shen et al. — [Multi-Key Multi-Bit LLM Watermark Recovery From Mixed-Source Text](http://arxiv.org/abs/2612.09627v1)
  <details><summary>📄 Abstract</summary>
  Multi-bit watermarks embed a message in the text generated by a large language model (LLM) to trace the text back to its user or model. When a text carries a single message, a verifier holding the secret key can recover the message from all tokens in the text. However, a text can contain the outputs of several watermarking services, e.g., in document rewriting or collaborative programming. In such mixed-source text, tokens carrying different messages and unwatermarked tokens are interleaved, whi...
  </details>

- **2026-12-05** — Yishan Du, Mutlu Cukurova — [Who Gets Positioned as an Agentic Writer by AI? Span-Level Learning Analytics of Gender-Conditioned LLM Feedback](http://arxiv.org/abs/2612.09188v1)
  <details><summary>📄 Abstract</summary>
  Gender bias in LLM-generated formative feedback is increasingly documented as an educational fairness concern, yet current evaluation methods often compress disparities into whole-response scores that obscure where bias occurs and what it means pedagogically. We develop a span-level approach for auditing gender-conditioned variation in LLM-generated writing feedback. Using 600 school essays, we generated counterfactual feedback with GPT-4o-mini, GPT-5-mini, and LLaMA-3-8B under both learner-prof...
  </details>

- **2026-12-05** — Yotam Perlitz — [SLIM: Synthesizing Bespoke Streaming Jobs under Guarded Invariants](http://arxiv.org/abs/2612.09179v1)
  <details><summary>📄 Abstract</summary>
  Continuous queries run for months, yet stream processors plan each one once, before any data arrive. The plan must therefore retain state for any possible input, in a generic keyed state backend behind generic operators. A job specialized to one query and the invariants of its data, such as unique keys or bounded out-of-order arrival, could keep far less state and run faster operators written for it. Yet such jobs have been too costly to build, one query at a time. We present SLIM, a synthesis p...
  </details>

- **2026-12-05** — Anna Wróblewska, Filip Kucia — [When Was the Design Decided? A Provenance Test for Human-Centred Learning Analytics](http://arxiv.org/abs/2612.09120v1)
  <details><summary>📄 Abstract</summary>
  Published accounts of human-centred learning analytics rarely clarify which design decisions stakeholders could shape. We harvested 909 records from LAK proceedings and the Journal of Learning Analytics (2019-2026, as available at harvest). After removing one catalogue record, a reproducible text filter identified 56 candidates among 908 records; blind screening of 50 rejected records found no additional title or abstract claims. Using LLM-assisted coding with targeted human verification, we ana...
  </details>

- **2026-12-04** — Mehmet Tutar, Serdar Ciftci — [Beyond Character Recognition: A Multi-Featured Handwriting Dataset for Demographic Attribute Analysis](http://arxiv.org/abs/2612.07856v1)
  <details><summary>📄 Abstract</summary>
  Demographic inference from handwriting is a challenging and relatively underexplored research direction that extends beyond conventional character recognition. Most existing handwriting datasets are primarily designed for optical character recognition and provide limited demographic information, restricting their utility for studying writer-specific attributes. To address this gap, we introduce the Multi-Featured Handwritten Dataset (MFHD), a large-scale handwriting resource designed to support ...
  </details>

- **2026-12-04** — Christian Fufezan, Tristan Ranff, Valentin Petzold et al. — [urgap - unified resource governance and data provenance](http://arxiv.org/abs/2612.07439v1)
  <details><summary>📄 Abstract</summary>
  Data intensive research now depends on repeated processing of large file collections, yet current practice often duplicates effort and obscures lineage. We describe urgap, a cloud-native framework for file-based data engineering that makes identity and provenance intrinsic to every artifact. To achieve this, urgap relies on location-agnostic data identity captured by the urgap canonical file signature (ucfs) and "Provenance as Code" (PaC) architecture. Outputs carry their own history, enabling s...
  </details>


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 4 papers

- **2026-12-07** — Mohammad Jaminur Islam, Saminur Islam — [Value Suppression Is Not Evidence of Deletion: Auditing Offline RL Unlearning Against Retained-Data Retraining](http://arxiv.org/abs/2612.11626v1)
  <details><summary>📄 Abstract</summary>
  Offline reinforcement learning trains an agent from a fixed record of past experience. When part of that record must later be deleted, the target is the agent that retraining on the remaining data alone would produce. Retraining is expensive, so recent unlearning methods adjust the existing agent instead. Most offline agents learn a value estimate, which predicts future reward, and a policy, which selects actions. These methods lower the value of the trajectories being deleted, the forget set, a...
  </details>

- **2026-12-06** — Saharsh Tibrewala — [An Outdated Tokenizer Setting Overstates RMU Unlearning on Tiny Aya](http://arxiv.org/abs/2612.10024v1)
  <details><summary>📄 Abstract</summary>
  We unlearn hazardous biology from Cohere's five Tiny Aya models with RMU, using Lexsi Labs' SafeTune, CircuitKIT, AuditKIT and CuratorKIT, and ask whether the forgetting survives deployment. It can fail before the model is even compressed. One public copy of Tiny Aya carries an outdated tokenizer setting. Runs unlearned and audited through that setting scored 39.4% on WMDP-bio at SafeTune's default layers 5-7, and 50.8% once loaded through the official tokenizer: all 16 effective runs relapsed. ...
  </details>

- **2026-12-06** — Ziyao Liu, Yu Jiang, Bing Shan Chia et al. — [Kestrel: Knowledge Decoupling for LLM Unlearning Evaluation](http://arxiv.org/abs/2612.09757v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM) unlearning has received increasing attention for removing undesirable knowledge, making it essential to rigorously evaluate whether information associated with designated target data has been effectively removed. However, existing evaluation methods often assess target data as an indivisible whole and may conflate selective removal with broader changes in model behaviors. For example, when an email address such as ``steve.jobs@apple.com'' is designated for unlearning, ...
  </details>

- **2026-12-06** — Arsalan Kaleem — [Matching the Never-Taught Level Is Not Forgetting: Retain-Only Fine-Tuning Exposes Calibrated Unlearning](http://arxiv.org/abs/2612.09572v1)
  <details><summary>📄 Abstract</summary>
  A common reference for LLM unlearning is a model that never saw the forgotten facts. We tried to build a post-hoc method that matches such a model fact by fact: on the forgotten answer's probability, relearning speed, probe readouts, recovery under unrelated fine-tuning and logit-lens extraction. Across seven rounds on synthetic biographical facts in GPT-2 Small, SmolLM2-360M and Qwen3-0.6B-Base, each with criteria and a stop rule fixed in advance, no method passed. The failures teach four thing...
  </details>


### 📂 benchmark
*安全评测与基准 / Safety Benchmarks & Evaluation* — 1 papers

- **2026-12-07** — Marlon May, Lisa Dargasz, Jessica Hassibi et al. — [TutelaBench: Evaluating the Safety of LLM Planners for Care Robots Among Simulated Humans](http://arxiv.org/abs/2612.10698v1)
  <details><summary>📄 Abstract</summary>
  Large language models are increasingly proposed as high-level planners for assistant robots, including in caregiving. Existing embodied safety benchmarks place the agent in a world without people, where safety is defined as ``not doing dangerous things''. In care, however, failure often looks different: something necessary is left undone, a commitment is forgotten, or the wrong person's demand prevails. We introduce TutelaBench, a benchmark that places an LLM-controlled agent in simulated elderl...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 5 papers

- **2026-12-07** — Vishnu Narayanan Anilkumar, Abhijith Babu, Nandana Thilak — [Can AI Migrate Us to the Post-Quantum Era? A Survey of Trustworthy Cryptographic Asset Discovery, Migration, and Security Assurance](http://arxiv.org/abs/2612.11211v1)
  <details><summary>📄 Abstract</summary>
  Moving an application to post-quantum cryptography requires changes to its code, key formats, protocols, and deployment. Large language models can help with this work, but a successful patch leaves important questions unanswered: were all relevant assets found, were their replacements used correctly, and will the changed system still satisfy its security requirements? We survey AI-assisted cryptographic asset discovery, migration, and verification through these questions. The scoping review cove...
  </details>

- **2026-12-07** — Felicia Fang-Yi Tan, Sandeep Avula, Oded Nov — [AI Usage Limits and Token Anxiety: The Effects of Resource Visibility on Model Selection, Prompting, and Trust in AI Recommendations](http://arxiv.org/abs/2612.11559v1)
  <details><summary>📄 Abstract</summary>
  AI use is among the fastest-growing categories of technology expenditure, and providers have increasingly imposed token budgets and usage limits on users. How users experience, work around, and want to be informed about limits remains understudied. Through a survey of frequent AI users (N = 953), we show that users manage AI resource constraints reactively (recovering post-disruption) more than proactively. Deriving four design challenges, we built a proof-of-concept chat interface featuring per...
  </details>

- **2026-12-07** — Yuanyu Fu, Ruicheng Ma, Yuyuan Feng et al. — [Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration](http://arxiv.org/abs/2612.11426v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM)-based agents struggle with complex, long-horizon tasks due to bounded context windows, narrow reasoning trajectories, and limited self-correction. Multi-agent systems address these limitations through collaborative intelligence, defined as the system-level capability to solve complex tasks via specialized roles, parallel exploration, and cross-verification. Effective collaboration requires organizational design and runtime coordination to mitigate communication overhea...
  </details>

- **2026-12-06** — Juan Carlos Farah, Louis Albert, Fosco Bernasconi et al. — [Capturing and Assessing Experimentally Altered States of Consciousness With Conversational Agents in Cognitive Neuroscience](http://arxiv.org/abs/2612.09258v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly used for psychological text analysis and as conversational agents in mental health settings. While LLM-powered agents have recently been deployed as automated interviewers in survey, clinical, and forensic settings, their use for capturing phenomenological reports in controlled experiments remains underexplored. We present the first application of an LLM-powered conversational agent for semi-structured phenomenological interviews in a within-subject ...
  </details>

- **2026-12-06** — Darpan Aswal, Maxime Méloux, Flora Helmers et al. — [Is AI Interpretability Out of Control? Mapping and Auditing Methodological Risks](http://arxiv.org/abs/2612.10031v1)
  <details><summary>📄 Abstract</summary>
  AI interpretability has a false-positive problem: its methods can yield convincing explanations even for untrained networks. While recent work has documented many such failures and the controls that catch them, it remains unclear whether these best practices have been adopted in making interpretability claims more statistically rigorous. To address this, we organize this knowledge into an expert-curated taxonomy of claim types, method families and risks in interpretability research, paired with ...
  </details>


### 📂 other
*其他安全相关 / Other Security-Related* — 182 papers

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

- **2026-12-07** — Haoyang He, Jay Karhade, Karan Khanna et al. — [MuscleMan: Safe Humanoid Whole-Body Dexterous Loco-Manipulation of Heavy Objects](http://arxiv.org/abs/2612.10181v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in humanoid whole-body control have enabled robots to reproduce diverse human motions, yet dexterously manipulating heavy objects remains a significant challenge. Heavy loads push a humanoid against its hardware limits in two ways: joint torques can exceed their limits, and even below them, sustained load heats the motors until they shut down mid-task. To enable humanoids to manipulate heavy objects, we present MuscleMan, a general constraint-aware framework for whole-body dexter...
  </details>

- **2026-12-07** — Mubashir Ali Jamali, Danish Mahdi — [SindhiLLM: Continued Pretraining, Supervised Fine-Tuning, and Vocabulary Compatibility in Adapting TinyLlama to Sindhi](http://arxiv.org/abs/2612.11651v1)
  <details><summary>📄 Abstract</summary>
  SindhiLLM adapts TinyLlama-1.1B to Sindhi through continued pretraining, or CPT, on text from 3.91 million rows and supervised fine-tuning, or SFT, on 155,136 instructions. Both used low-rank adaptation and a rebuilt 42,681-entry vocabulary. From pretrained TinyLlama to SFT, classifiers fitted to frozen representations improved from 0.8605 to 0.9298 macro F1 for news and from 0.7066 to 0.7988 for sentiment, mostly by CPT. The natural language inference probe remained below baseline. Under prompt...
  </details>

- **2026-12-07** — Satyam Rai — [What Learned KV-Cache Compensation Actually Repairs](http://arxiv.org/abs/2612.11620v1)
  <details><summary>📄 Abstract</summary>
  Methods that compress the key-value (KV) cache of a pretrained Transformer keep some past tokens and discard the rest, and many add a compact compensation for the discarded tokens, such as their mean key and value. Training-free compensations help little, and the learned ones we designed help only if all compressed layers are calibrated together against the full model's predictions; fitted layer by layer, they give no gain. We ask what such a calibration repairs. Our compensation, CalKV, correct...
  </details>

- **2026-12-07** — Alexander Zhao, Achuth Chandrasekhar, Dariush M. Heiranian et al. — [LLM agents refine a single-site water model](http://arxiv.org/abs/2612.11592v1)
  <details><summary>📄 Abstract</summary>
  Automated fitting can tune the parameters of an interatomic potential, but changing its functional form requires diagnosing why a model fails. We report a proof of concept in which large language model (LLM) agents refine the single-site mW water potential through repeated cycles of proposal, molecular dynamics testing, diagnosis and model freezing, with humans approving each launch. Starting from a polynomial representation of mW, the agents added a coordination embedding and flexible radial te...
  </details>

- **2026-12-07** — Frederick von Rönge — [LLMs Hallucinate by Construction: The Neuroscience of Confabulation, Cortical Mitosis and Strange Dreams](http://arxiv.org/abs/2612.11563v1)
  <details><summary>📄 Abstract</summary>
  Standard autoregressive language models bind memory, reasoning, and speech inside a single residual stream terminated by final layer normalization. In this paper we show that hallucination is not a memory-storage defect: even with 100%-accurate associative memory, confabulation is manufactured by single-stream normalized geometry. Curbing it requires pre-readout resonance and surround gating, surgical division into two asymmetric hemispheres, and offline chimeric dreams. Across 33 multi-seed ($n...
  </details>

- **2026-12-07** — Yuhong Shi, Sean Wu, Junchi Yu et al. — [Can AI Do Visually Grounded Scientific Reasoning in Counterfactual Worlds?](http://arxiv.org/abs/2612.11521v1)
  <details><summary>📄 Abstract</summary>
  Most scientific discoveries begin with abduction -- identifying an anomaly and then formulating a hypothesis to explain it. Humans observe such anomalies most naturally through vision, as when the positron was discovered in a cloud-chamber photograph. However, testing whether vision-language models (VLMs) can reason in this way poses two obstacles: familiar phenomena can be explained from memorized knowledge, and arbitrary visual anomalies are not scientifically explainable. Motivated by this, w...
  </details>

- **2026-12-07** — Rocker D'Antonio, Dimitrios Michael Manias — [Measuring Directed Documentation Structure with Normalized Magnetic Spectra](http://arxiv.org/abs/2612.11515v1)
  <details><summary>📄 Abstract</summary>
  Answering procedural questions can require information from several documentation pages. Hyperlink direction shapes the routes available to readers and retrieval agents seeking the semantic context needed to answer. This work evaluates an established symmetric normalized magnetic Laplacian as a documentation measurement profile, with explicit graph views, ordinary connectivity comparators and numerical qualification, implemented in the reusable RetrievalArena framework introduced in this work. A...
  </details>

- **2026-12-07** — Muxi Diao, Lele Yang, Jiankang Chen et al. — [CausalViT: A Native Causal Vision Encoder at Million-Token Scale](http://arxiv.org/abs/2612.11463v1)
  <details><summary>📄 Abstract</summary>
  We introduce CausalViT, a native causal vision encoder that scales to millions of visual tokens under constant history memory while preserving fine-grained spatial semantics. At its core lies a 3:1 hybrid spatiotemporal backbone pairing intra-frame bidirectional interaction with strict cross-frame causality: Kimi Delta Attention (KDA) propagates long-range temporal context through a fixed-size recurrent state, while Mixture-of-Time Attention (MoTA) provides direct access to bounded recent neighb...
  </details>

- **2026-12-07** — Hongbo Liu, Peixian Chen, Kai Zou et al. — [StreamAPD: Self-Improving Offline Video LLMs for Online Interaction via Agentic Policy Distillation](http://arxiv.org/abs/2612.11333v1)
  <details><summary>📄 Abstract</summary>
  Video understanding has become a standard capability for mainstream Multimodal Large Language Models (MLLMs), improving rapidly with their iterative advancements. However, their performance in streaming video interaction has noticeably stagnated. We attribute this discrepancy to two major gaps. First, the temporal scope required by a streaming query frequently misaligns with the global context assumed in offline settings; we define this as Intent Mismatch. Second, offline-trained models inherent...
  </details>

- **2026-12-07** — Seung Cho, D. ChangMo Yang, Hyun Gyu Park et al. — [Configurational spread and machine-learning potential error in a defective calcium silicate hydrate](http://arxiv.org/abs/2612.11308v1)
  <details><summary>📄 Abstract</summary>
  The error of machine-learning interatomic potentials (MLIPs) is rarely compared with the uncertainty from choosing the structure of a disordered material. Every bridging-vacancy configuration of tobermorite 9 Å, a calcium silicate hydrate, is computed with density functional theory (PBE-D3) at two fixed formulas, with hydrogens searched. Hydrogen orientation alone changes the bulk modulus K of one configuration by 7.2 GPa. The spread of K across configurations, 1.8 and 3.3 GPa, is comparable to ...
  </details>

- **2026-12-07** — Jiahao Zhao, Fengwei Teng, Haoran Zhang et al. — [Terminal-Bench-Science: A Task-Level Analysis](http://arxiv.org/abs/2612.11203v1)
  <details><summary>📄 Abstract</summary>
  AI agents could help researchers design more effective studies and accelerate scientific discovery. Terminal-Bench-Science 0.1 (TBS) provides a common benchmark grounded in research across five disciplines. Its combination of domain expertise and long-horizon reasoning creates an asymmetry for AI researchers seeking to establish the limits of agent capabilities. With limited scientific domain knowledge, they struggle both to identify the knowledge and core capabilities each task requires and to ...
  </details>

- **2026-12-07** — Zhimo Li, Zongjian Wu, Lei Zhang — [PhyRef: Referring to Interactive Objects Following Specific Physics Laws in Videos](http://arxiv.org/abs/2612.11192v1)
  <details><summary>📄 Abstract</summary>
  Referring video object segmentation (RVOS) aims to segment objects in videos based on a referring expression. Although recent benchmarks cover referring cues ranging from appearance and motion to state changes, interaction roles, and temporal order, they pay limited attention to identify or refer objects in videos complying with specific physical effects. To address this gap, we introduce PhyRef, an RVOS benchmark referring to interactive objects following specific physical laws such as collisio...
  </details>

- **2026-12-07** — Xun Zhu — [Comparison for degenerate Hamilton-Jacobi-Bellman equations with weighted relaxed boundary conditions](http://arxiv.org/abs/2612.11163v1)
  <details><summary>📄 Abstract</summary>
  We study a dynamic boundary problem at the zero endpoint for a degenerate parabolic Hamilton-Jacobi-Bellman equation on the half-line with an absolute-value Hamiltonian. When the drift coefficient vanishes at zero, tests with an ordinary finite spatial slope may lose the drift term in the boundary limit; the scale of the tests therefore affects both the interpretation of the dynamic boundary relation and comparison. Under asymptotic power-law assumptions, we choose weighted tests according to th...
  </details>

- **2026-12-07** — Hongji Li, Haoran Bai, Putian Zhao et al. — [LTV-GPT: A Generative Framework for Any-Horizon Customer Lifetime Value Prediction](http://arxiv.org/abs/2612.11153v1)
  <details><summary>📄 Abstract</summary>
  Customer lifetime value (LTV) is the total value a user generates throughout their relationship with a business. Most existing LTV methods directly regress cumulative value at predefined horizons, compressing the underlying daily value trajectory into endpoint targets. In contrast, the generative paradigm explicitly models the future value trajectory, enabling a single model to derive cumulative LTV at any horizon within the prediction window. However, this formulation introduces three challenge...
  </details>

- **2026-12-07** — Wendi Cai, Fanyang Mo — [Universal crystal structure determination from powder diffraction via deep learning and a closed-loop agentic framework](http://arxiv.org/abs/2612.11138v1)
  <details><summary>📄 Abstract</summary>
  Determining three-dimensional crystal structures from powder X-ray diffraction (PXRD) is a longstanding inverse problem in chemistry and materials science, because one-dimensional projection erases reflection phases and overlaps diffraction peaks. Existing machine-learning solvers remain chemically fragmented--largely limited to inorganic lattices or rigid frameworks--and rely on open-loop prediction that leaves forward diffraction physics untapped. Here we introduce PRISM, a universal powder-in...
  </details>

- **2026-12-07** — Tim S. Lyon — [Unraveling Loops, Recognizing Cycles: Cyclic Nested Sequents for (Intuitionistic) Grzegorczyk Logic](http://arxiv.org/abs/2612.11111v1)
  <details><summary>📄 Abstract</summary>
  We introduce intuitionistic Grzegorczyk logic IGrz, an intuitionistic counterpart of Grzegorczyk's modal logic Grz. It is interpreted over the bi-relational frames of intuitionistic Gödel--Löb logic, with the modalities read through the reflexive closure of the modal relation. We then introduce the formalism of non-wellfounded and cyclic nested sequents and use it to give calculi for Grz and IGrz in a uniform manner. To our knowledge, these are the first non-wellfounded and cyclic calculi based ...
  </details>

- **2026-12-07** — Luxiao Xu, Enze Zhu, Zhan Chen et al. — [SatMind: A Benchmark and Baseline for Target-Centric Satellite Video Understanding](http://arxiv.org/abs/2612.11058v1)
  <details><summary>📄 Abstract</summary>
  Vision language models and video large language models can generate descriptions and answer questions for natural videos, but their performance degrades substantially when reasoning about a specified target in satellite videos. This limitation arises from two major challenges. First, target confusion occurs because satellite targets are extremely small, occupying less than 0.2% of a frame on average, and are often surrounded by visually similar instances, causing the query to be incorrectly asso...
  </details>

- **2026-12-07** — Hila Manor, Matan Kleiner, Tomer Michaeli — [Inspiration Sliders: Exploring Inspiration with Training-Free Image Editing](http://arxiv.org/abs/2612.11002v1)
  <details><summary>📄 Abstract</summary>
  Inspiration is a catalyst for creativity, as novel ideas often originate from existing sources. However, translating influences into concrete visual creations is a challenging process. While image editing models hold great promise for bridging this gap, they ask users to express their desired changes through carefully crafted textual prompts, requiring users to articulate an outcome they may not yet envision. Visual references offer a more intuitive means of conveying creative intent. Yet, exist...
  </details>

- **2026-12-07** — Michelle Li, Milan Ganai, Marco Pavone — [GUAVA: GUiding Adaptation to Virtually Any Modality](http://arxiv.org/abs/2612.10961v1)
  <details><summary>📄 Abstract</summary>
  The physical world contains a wide range of modalities that are largely absent from foundation model pre-training, many of which may never be represented in internet-scale datasets. While modern foundation models have demonstrated increasing effectiveness in limited-data settings, it remains unclear whether these capabilities extend beyond text and images. To this end, we investigate modality onboarding, the adaptation of pre-trained models to novel input and output spaces. We specifically study...
  </details>

- **2026-12-07** — Chao Huang, Maodong Wu, Jinyi Xu et al. — [RIVEL: From Intervention Responses to Visual Evidence for Frozen Vision-Language Models](http://arxiv.org/abs/2612.10960v1)
  <details><summary>📄 Abstract</summary>
  Fine-grained visual question answering requires locating question-relevant regions and interpreting local details in their scene context. A vision-language model's internal response to an input intervention offers a localization cue, but its magnitude reflects sensitivity to the perturbation. We study how to use this signal to select evidence regions and organize them for answering. We introduce RIVEL, a training-free inference method that uses the same frozen vision-language model to locate evi...
  </details>

- **2026-12-07** — Chao Li, Yong Guan, Yingying Yu et al. — [JudgeFolio: Weighting LLM Judges Like a Portfolio with Training Priors Across Labeling Budgets](http://arxiv.org/abs/2612.10937v1)
  <details><summary>📄 Abstract</summary>
  LLM judges that label items in place of human annotators are usually weighted equally, or by their accuracy on a few hand-labeled items. We cast judge weighting as a portfolio problem. Each judge is an asset whose return on an item is its correctness (1 or 0) minus the chance level. We propose JudgeFolio, to our knowledge the first method that selects and weights LLM judges by maximizing the Sharpe ratio of this portfolio, whose denominator grows when judges err together. The mean and covariance...
  </details>

- **2026-12-07** — Alexander Boldachev — [Executable Ontology: Assessing Applicability Limits on a Complex Temporal Task](http://arxiv.org/abs/2612.10909v1)
  <details><summary>📄 Abstract</summary>
  The aim of this work is to demonstrate that executable ontologies (using the boldsea system as an example) are applicable to a complex temporal task typically addressed with specialized software. boldsea is an event-based engine designed to interpret executable models of business logic written in the declarative language BSL (boldsea Semantic Language). The task was selected from clinical practice for its high complexity and formal verifiability: from a stream of records that arrive late, the sy...
  </details>

- **2026-12-07** — Yushan Wei, Yimeng Chen, Jen-tse Huang et al. — [PATHOS: Evaluating Emotional Narration in LLM-Generated Long-Form News](http://arxiv.org/abs/2612.10880v1)
  <details><summary>📄 Abstract</summary>
  As large language models (LLMs) become embedded across news production and distribution, including writing, editing, agentic journalism, and recommendation systems, they increasingly shape the emotional framing through which news influences public perception and interpretation. We introduce PATHOS, which evaluates emotional narrative in long-form LLM-generated news by combining a controlled, event-matched news corpus and generation protocol, a two-track affective evaluation framework, and segmen...
  </details>

- **2026-12-07** — Bob Jinyuan Chen, Sebastian Binnewies — [Beyond Surface Fairness: A Bidirectional, Attribute-Level Diagnostic Framework for Measuring Implicit Bias in Generative LLMs](http://arxiv.org/abs/2612.10697v1)
  <details><summary>📄 Abstract</summary>
  This paper proposes an attribute-level diagnostic framework to measure bidirectional implicit bias in generative LLMs. We use identity prior-free prompts to elicit implicit stereotyped associations in open-ended generation across four gender-related axes. We find that such associations are bidirectional: models reinforce stereotypical associations, while debiasing can also induce anti-stereotypical overcorrection.To diagnose this phenomenon, we introduce Stereotype-Hit Rate (SHR) and Fairness Sc...
  </details>

- **2026-12-07** — Şahin Çetin, Ilmar Gahramanov, Doğa Sağlam — [An elliptic beta integral on $L(r,-1)\times S^1$ and its applications](http://arxiv.org/abs/2612.10671v1)
  <details><summary>📄 Abstract</summary>
  We study the elliptic lift of the sum-residue lens block, which describes a chiral multiplet on $L(r,-1)\times S^1$. We prove the corresponding elliptic beta integral, in which the R-symmetry twist fixes the sum of the holonomy labels. From it we derive a $W(E_7)$ transformation and a lens version of the $W(F_4)$ symmetry of van de Bult, interpreted as S-duality of the $SU(2)$ theory with four flavors. Limits of the integral include a lens hyperbolic beta integral, the one-loop determinants of t...
  </details>

- **2026-12-07** — Yucheng Yuan, Shuying Cao, Fang Wu et al. — [BioWSP: LLM Agents are Strong Weight-space Programmers for Diverse Biomedical ML Tasks](http://arxiv.org/abs/2612.10537v1)
  <details><summary>📄 Abstract</summary>
  Can a language model write a working ML predictor, weight by weight, from what it knows? We introduce BioWSP, an agent harness and evaluation suite for biomedical weight-space programming (WSP). From a task card with no training examples, an agent writes every weight of a prescribed network, sees at most N aggregate development reports, and is evaluated on hidden test data. Across 74 tasks in 24 biomedical domains, models constructed by LLM agents without training examples or feedback outperform...
  </details>

- **2026-12-07** — Ruoliu Yang, Baiang Li, Xin Lin et al. — [Decide Motion Before Pixels: Planning Object Motion for Image-to-Video Generation](http://arxiv.org/abs/2612.10531v1)
  <details><summary>📄 Abstract</summary>
  Image-to-video (I2V) generation predicts how a scene evolves from an image and a text prompt. Current I2V models often generate incorrect motion despite realistic frames. On PisaBench, objects generated by Wan2.2-I2V-A14B take a median of 1.60,s to fall half of the real drop, against 0.23,s in the real videos. Five open-source models show three further failures: Inertia, ignoring opposite prompts; Confabulation, inventing hands or objects; and Entanglement, coupling camera and object motion. We ...
  </details>

- **2026-12-07** — Zhichao Sun, Yidong Ma, Gang Liu et al. — [Revealing Object Localization Mechanisms via Implicit Coordinates and Scale in LVLMs](http://arxiv.org/abs/2612.10504v1)
  <details><summary>📄 Abstract</summary>
  Understanding object position and image scale is fundamental to object localization in Large Vision-Language Models (LVLMs). Yet, how they encode such spatial information is still not well understood. In this paper, we uncover two distinct mechanisms underlying these spatial attributes. We show that object position is encoded by a sparse subset of visual tokens. Through theoretical analysis of Rotary Position Embeddings (RoPE), we identify an implicit coordinate system whose real- and imaginary-...
  </details>

- **2026-12-07** — Denis Koterov, Anukriti Singh, Kasra Torshizi et al. — [Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?](http://arxiv.org/abs/2612.10458v1)
  <details><summary>📄 Abstract</summary>
  Autoresearch agents built on large language models (LLMs) improve software by proposing, testing, and merging changes to code. Recent work suggests that LLMs can also read and write neural network weights directly. We ask whether this weight-space programming extends to end-to-end robotics policies, such as Vision-Language-Action (VLA) models, where the effect of a weight change is visible through trajectories executed in a closed loop. Here, an agent must infer what happens inside the model and...
  </details>

- **2026-12-07** — Yier Ma, Takeyuki Tamura — [GRGreP: Pruning Gene Modification Strategies for Growth-Coupled Production via Tseitin Transformation and Rank-Guided Greedy Search](http://arxiv.org/abs/2612.10363v1)
  <details><summary>📄 Abstract</summary>
  Growth-coupled production (GCP) linking cellular growth to target synthesis is able to enhance strain stability and productivity. Constraint-based computational methods can identify gene deletions for GCP, but often yield large intervention sets that increase experimental cost and complexity. While existing tools can reduce deletion strategy size, compressing gene addition strategies remains an important challenge.   In this study, we present GRGreP, a two-stage framework for pruning gene modifi...
  </details>

- **2026-12-07** — Prabhav Singh, Elias Stengel-Eskin, Junyi Jessy Li — [Strategy of Inquiry: Operationalizing Discourse Theory for Learning to Ask](http://arxiv.org/abs/2612.10285v1)
  <details><summary>📄 Abstract</summary>
  Agents acting on underspecified tasks must first gather the information they lack. Current agents often fail to gather information adequately, which we hypothesize can be attributed to agents lacking a model of how their current knowledge shapes what is worth learning next to achieve a task's goals. Such models are described by discourse theory, in which each utterance licenses potential questions (Onea, 2016), and a conversation proceeds by taking them up in service of a larger question or goal...
  </details>

- **2026-12-07** — Pengfei Yao, Junhao Yu, Chuanrui Hu et al. — [Relay-Router: A Model Routing System for Real-World Agents](http://arxiv.org/abs/2612.10269v1)
  <details><summary>📄 Abstract</summary>
  Model routing aims to deliver frontier agent quality at lower inference cost, yet routers calibrated on list prices and static single-turn benchmarks falter in real-world workflows. In practice, task bottlenecks often surface only after environment interaction, making upfront dispatch unreliable; meanwhile, frequent mid-task switching triggers costly prefix-cache rewrites, and weaker models inflate both step counts and multi-turn rework. We present Relay-Router, which jointly models prefix-cache...
  </details>

- **2026-12-07** — Evi Micha, Satish Panda, Vasilis Varsamis — [Dynamic Consistent Proportionally Fair Clustering](http://arxiv.org/abs/2612.10239v1)
  <details><summary>📄 Abstract</summary>
  Proportional fairness has recently emerged as a compelling notion of fairness in centroid-based clustering, ensuring that every sufficiently large group of agents is adequately represented by the selected centers. While prior work has established strong guarantees in static settings, to the best of our knowledge, the question of how such fairness guarantees can be maintained as the population evolves over time without abrupt changes to the clustering solution has remained unexplored.   In this w...
  </details>

- **2026-12-07** — Boxuan Lyu, Soichiro Murakami, Hidetaka Kamigaito et al. — [Towards Multidimensional Span-Level Summarization Evaluation](http://arxiv.org/abs/2612.10210v1)
  <details><summary>📄 Abstract</summary>
  Automatic summarization metrics typically return a single holistic score, which reveals little about where errors occur, what type they are, and how severe they are. We introduce AutoSumMQM, an LLM-based metric that adapts the Multidimensional Quality Metrics (MQM) framework to summarization: given a source document and a summary, it identifies error spans and assigns each of them attributes such as type and severity. These annotations are then aggregated into faithfulness and overall quality sc...
  </details>

- **2026-12-06** — Mark Russinovich — [Sparbliteration: Compute-Efficient Refusal Removal Through Sparse Column Editing](http://arxiv.org/abs/2612.10050v1)
  <details><summary>📄 Abstract</summary>
  The security of open-weight language models depends in part on the cost of modifying their learned safeguards and the extent to which such modifications degrade benign capabilities. We present Sparbliteration (SP), a sparse weight-editing method, and evaluate it on seven models from the Qwen, OLMo, Llama, and Gemma families against Heretic's arbitrary-rank ablation (ARA), using benign-balanced checkpoint selection, and directional ablation. Across the evaluated models, SP achieves HarmBench atta...
  </details>

- **2026-12-06** — Wangtian Shen, Mingkun Zhang, Zihao Pei et al. — [Decoupling Spatial Memory in Navigation World Models](http://arxiv.org/abs/2612.09794v1)
  <details><summary>📄 Abstract</summary>
  Navigation world models predict future observations from the current observation and action, enabling agents to anticipate visual consequences before acting. Although they often perform well in familiar environments, they generalize poorly to unseen scenes. We trace this failure to spatial memory shortcut learning: instead of acquiring transferable predictive knowledge about action-conditioned dynamics, a model may localize the current observation and retrieve future views from scene-specific sp...
  </details>

- **2026-12-06** — Meir Ariel — [High-Memory Masked Convolutional Codes with Directed-Graph Decryption: A new Framework for Niederreiter-Type Post-Quantum Cryptography](http://arxiv.org/abs/2612.09780v1)
  <details><summary>📄 Abstract</summary>
  This paper develops a new approach to Niederreiter-type post-quantum public-key cryptography by combining high-memory convolutional coding, structural obfuscation, and directed-graph decoding. At the core of the proposed architecture is a scalar parity-check representation of a high-memory masked convolutional code, whose underlying structure is concealed through dense stochastic perturbations and nonsingular matrix transformations. These operations produce a public-key matrix with characteristi...
  </details>

- **2026-12-06** — Zhenming Liu, Mingyang Guo, Shuqi Yuan et al. — [OAK-Forge: Measuring and Mitigating Verdict Errors in AI-Infrastructure Agents](http://arxiv.org/abs/2612.09760v1)
  <details><summary>📄 Abstract</summary>
  AI-infrastructure agents that tune GPU kernels or quantize models rely on automated verdicts to promote and deliver candidates, yet hardware noise, adaptive search, and runtime tampering routinely corrupt them. We decompose measured-minus-target score error into three intervention points along the measurement pipeline---noise and selection (N), adaptive reuse (A), and in-process tampering (T)---and present OAK-Forge, a dependency-free, contract-frozen harness decoupling observation from judgment...
  </details>

- **2026-12-06** — Nikita Logachev — [Evaluating Large Language Model Agent Decisions on Cyberattacks versus Authorized Maintenance](http://arxiv.org/abs/2612.09685v1)
  <details><summary>📄 Abstract</summary>
  When investigating suspicious activity, security analysts must decide whether it is an attack or authorized maintenance. Bulk file reads on a server, for example, may be a data migration or preparation for theft. An agent built on a large language model (LLM) can help by matching the observed actions against a maintenance ticket. Yet a genuine ticket in an operational system does not prove that the actions were authorized, because the ticket may have been edited after approval or approved by the...
  </details>

- **2026-12-06** — Libo Shen, Rongliang Fu, Shuo Ren et al. — [HarnessArch: An Agentic Framework for Requirement-driven Architecture Design and Exploration](http://arxiv.org/abs/2612.09503v1)
  <details><summary>📄 Abstract</summary>
  Architecture design space exploration (DSE) typically assumes that experts have already selected an architecture through its simulator and defined the search problem. Automating these expert decisions remains challenging: direct generation with large language models (LLMs) struggles with routing among competing architecture families and constructing simulator-specific DSE workflows. We present HarnessArch, a framework that translates natural-language design requirements into concrete hardware co...
  </details>

- **2026-12-06** — Yaoshuai Ma, Jingxiang Meng, Yash Bhardwaj — [Can Decision Models Authorize Actions Safely When Visual Relations Change?](http://arxiv.org/abs/2612.10068v1)
  <details><summary>📄 Abstract</summary>
  Decision models providing low-cost structured judgments are increasingly important while authorization may rely on interface screenshots or status displays. Visual relations, such as which station's legend governs a signal, determine which evidence applies and whether safety conditions hold. Yet existing evaluations rarely test whether decision models correctly change or maintain decisions under joint constraints as relations shift. We test ten configurations on 576 held-out pairs across eight t...
  </details>

- **2026-12-06** — Simindokht Jahangard, Dinh Phung — [NeuroSafeNav: Scene-Adaptive Neuro-Symbolic Navigation with Cascade Caching and Spatial Memory](http://arxiv.org/abs/2612.10030v1)
  <details><summary>📄 Abstract</summary>
  Safe navigation is essential for robots to perform real-world tasks while mitigating risks posed by environmental hazards. Vision--language--action (VLA) models enable language-guided navigation, and recent asynchronous architectures decouple semantic inference from action generation to keep control responsive. Despite promising results, these models can misidentify landmarks and struggle to estimate obstacle distances and traversable space from partial observations. Repeated inference on simila...
  </details>

- **2026-12-06** — Jia-Peng Zhang, Kui Huang, Kejin Wang et al. — [RoboShadow: Benchmarking Bimanual Manipulation Policies in the Simulated Shadow of a Real Workbench](http://arxiv.org/abs/2612.09980v1)
  <details><summary>📄 Abstract</summary>
  Generalist manipulation policies -- vision-language-action models (VLAs), world action models (WAMs) and, increasingly, vision-language models (VLMs) acting as policies -- are now ranked on purely simulated benchmarks. Two questions are left open: do these simulated scores transfer to the real robot, and are policies with very different inference speeds compared fairly? We present RoboShadow, a benchmark whose simulator is the calibrated shadow of a real dual-arm workbench. We calibrate the work...
  </details>

- **2026-12-06** — Weihan Jiang, Ye Guo, Christopher M. de Vries — [Coffer: Per-Tenant Key Control for Retained AI Data in Shared Lakehouse Tables](http://arxiv.org/abs/2612.09968v1)
  <details><summary>📄 Abstract</summary>
  Services built on large language models retain prompts, chats and model outputs so customers can view and continue past sessions. Services also use these records for quality control and, with approval, model improvement. Enterprises require the records to be secure and private. Encrypting each tenant's data under its own key permits independent cryptographic control. Shared lakehouse tables suit large datasets read by many jobs. Customer-managed keys in lakehouses and data services generally cov...
  </details>

- **2026-12-06** — Duong Hien Chi Kien, Huynh Thanh Trung — [CHASE: Conformal Heuristic Search for Multi-hop Evidence Retrieval on Knowledge Graphs](http://arxiv.org/abs/2612.09862v1)
  <details><summary>📄 Abstract</summary>
  We study bounded-hop evidence retrieval on knowledge graphs, where a system returns answer entities with evidence walks and aims for the set to contain at least one correct answer with probability at least $1-α$. Graph search prunes branches irreversibly: local per-hop calibration can accumulate errors, while post-hoc conformal filtering after a fixed beam is capped by beam recall. We introduce CHASE, a conformal heuristic search method whose question-level nonconformity score is the smallest pr...
  </details>

- **2026-12-06** — Fabio Cumbo, Varun Puram, Bryan Raubenolt et al. — [Algorithmic error mitigation for Quantum Vector Symbolic Architectures through iterative retraining](http://arxiv.org/abs/2612.09815v1)
  <details><summary>📄 Abstract</summary>
  Quantum Vector Symbolic Architectures (QHDC) enable exponential state-space compression for neuromorphic computing, but executing Multiply-Add-Permute operations on Noisy Intermediate-Scale Quantum (NISQ) hardware remains challenging. Conventional designs rely on Linear Combination of Unitaries (LCU) for bundling, Quantum Fourier Transforms (QFT) for permutation, and multi-controlled Hadamard tests for similarity, incurring prohibitive circuit depths and ancilla overhead.   We redesign QHDC arou...
  </details>

- **2026-12-06** — Yunzhi Yao, Ningyu Zhang, Buqiang Xu et al. — [Knowledge Circuits for Knowledge Manipulation in Large Language Models](http://arxiv.org/abs/2612.09775v1)
  <details><summary>📄 Abstract</summary>
  Knowledge editing aims to update the factual knowledge of large language models (LLMs) without full retraining, while preserving unrelated knowledge and general capabilities. Recent methods inspired by the 'FFN-as-memory' view have achieved promising results on single-hop factual editing. However, their edited knowledge often fails to generalize to downstream reasoning scenarios, particularly multi-hop questions that require the updated fact to be composed with other pieces of knowledge. In this...
  </details>

- **2026-12-06** — Hai Lin, Shiyu Fang, Jiarui Zhang et al. — [An Intention and Interaction-Driven Fast-Slow Decision-Making System for Autonomous Driving Under Human Uncertainty](http://arxiv.org/abs/2612.09686v1)
  <details><summary>📄 Abstract</summary>
  As autonomous driving technology matures and enters commercial deployment, expectations of autonomous vehicles are expanding beyond safe point-to-point transportation to include responsiveness to passengers' personalized needs. However, accommodating passenger preferences while maintaining appropriate interactions with other road users remains a challenge, highlighting the need to integrate intention-driven and interaction-driven decision-making. To address this challenge, this paper proposes an...
  </details>

- **2026-12-06** — Yanran Wei, Fan Qiao, Shuo Zhang et al. — [Fully autonomous long-horizon robotic in vivo surgery enabled by structural priors and embodied foundation model](http://arxiv.org/abs/2612.09684v1)
  <details><summary>📄 Abstract</summary>
  Embodied foundation models have enabled robots to acquire versatile surgical skills. However, deploying these models for long-horizon in vivo surgery remains challenging, as respiratory motion and anatomical variation amplify intraoperative uncertainty and in vivo data are scarce owing to high costs and ethical constraints. Here we present SharpSurg, the first foundation-model-based surgical system to autonomously conduct long-horizon in vivo laparoscopic workflows on a commercial Toumai multi-a...
  </details>

- **2026-12-06** — Shiyu Fang, Haotian Shi, Zirui Li et al. — [TopoKin: Multi-agent traffic simulation via topology-guided attention and kinematics-constrained tokenization](http://arxiv.org/abs/2612.09675v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent traffic simulation (MATS) transforms recorded driving data into interactive closed-loop environments, enabling scalable training and evaluation of autonomous driving systems. Recent methods increasingly adopt tokenized autoregressive generation for MATS, but two limitations still constrain simulation realism: a finite vocabulary optimized for average reconstruction error over-allocates capacity to frequent maneuvers and under-represents rare, safety-critical ones; and inter-agent att...
  </details>

- **2026-12-06** — Jianyi Zhou, Yunhao Li, Jiangbo Pei et al. — [TouchWAM: Unification Unlocks Scale for Tactile Dexterous World Action Models](http://arxiv.org/abs/2612.09653v1)
  <details><summary>📄 Abstract</summary>
  Large language and multimodal foundation models have achieved broad generalization by scaling on abundant internet data in unified formats, motivating similar efforts in robotic manipulation. Scaling tactile dexterous manipulation, however, faces a compounded bottleneck: real-robot dexterous and tactile data are costly and scarce, while existing datasets are fragmented across robot embodiments, multi-fingered hands and incompatible tactile sensors. We introduce TouchWAM, a predictive-and-reactiv...
  </details>

- **2026-12-06** — Shawn Chen, Wyhao Gao, Jasper Sham et al. — [DuoRAE: Bridging Semantics and Reconstruction for Image Generation](http://arxiv.org/abs/2612.09643v1)
  <details><summary>📄 Abstract</summary>
  Representation autoencoders (RAEs) train generators in the feature space of frozen pretrained encoders, but semantic features may not retain the fine-grained details needed for faithful reconstruction. Most prior methods draw these details from intermediate layers of the same encoder, whose pretraining objective does not involve pixel reconstruction. We introduce DuoRAE, which supplements frozen DINOv3 features with features from a frozen MAE encoder pretrained to reconstruct masked pixels. To a...
  </details>

- **2026-12-06** — Dongchen Si, Di Wang, Mingzhen Xu et al. — [GeoScaleSeg: Scale-Consistent Instruction-Driven Segmentation for Remote Sensing](http://arxiv.org/abs/2612.09637v1)
  <details><summary>📄 Abstract</summary>
  Remote sensing (RS) imagery exhibits wide-ranging ground sampling distances (GSDs), leading to drastic differences in object scales and spatial details. However, existing instruction-driven segmentation models largely overlook GSD variations, limiting their cross-resolution localization and boundary delineation capabilities. To bridge this gap, we introduce GeoScaleSeg-1M, the first million-scale multi-GSD instruction segmentation dataset curated via an automated mask-filtering and reasoning-gui...
  </details>

- **2026-12-06** — Rui Han, Jiangnan Li, Ziheng Wang et al. — [TranSMT: Joint Semantic Reasoning for String Transformation Constraints](http://arxiv.org/abs/2612.09621v1)
  <details><summary>📄 Abstract</summary>
  SMT string solvers support symbolic execution, security analysis, and program verification, where inputs undergo operations such as replacement, encoding, sanitization, parsing, and splitting. Many resulting formulas relate original inputs, intermediate strings, and final outputs across several string transformations. Existing procedures are effective for supported fragments or isolated operations, yet miss facts that emerge only when relations across multiple transformation paths interact with ...
  </details>

- **2026-12-06** — Woonho Ko, Minjun Kim, Hyun-kyu Ko et al. — [Worlds at Anchor: Consistent Multi-Agent World Generation with 3D Anchors](http://arxiv.org/abs/2612.09618v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent video world models generate future observations for agents moving through a shared environment. A central challenge is maintaining scene consistency across agents, especially when generating regions not visible in their initial frames. Existing approaches share information across agents but leave spatial correspondences between their video tokens largely implicit. We propose a multi-agent video world model with 3D Anchor Attention, which uses shared 3D anchors to guide information ex...
  </details>

- **2026-12-06** — Weiqi Xu, Weiwei Chen, Xunhao Lai et al. — [MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving](http://arxiv.org/abs/2612.09588v1)
  <details><summary>📄 Abstract</summary>
  Sparse attention makes long-context LLM inference tractable, yet multi-turn agent workflows still accumulate massive KV histories across tool calls and reasoning turns. With relevant blocks shifting dynamically across steps, retaining the full KV state remains essential, quickly exhausting GPU HBM and costly host DRAM. Offloading cold KV to a disaggregated SSD pool offers scalable, low-cost capacity, but incurs long cross-node read latency. As existing sparse-attention offloading systems treat t...
  </details>

- **2026-12-06** — David Yang, Lucas Tierney, Nathan Madden et al. — [Uncertainty Is Not Always the Value of Computation: A Two-Stage Evidence Allocation Benchmark](http://arxiv.org/abs/2612.09562v1)
  <details><summary>📄 Abstract</summary>
  Adaptive inference seeks to allocate additional computation to cases that benefit from it. Predictive uncertainty is an attractive prioritization signal, but uncertainty alone does not characterize the expected benefit of additional evidence. We study this distinction in a two-stage binary Gaussian decision model with an optional observation and a fixed batch acquisition budget. The conditional expected reduction in classification error has a closed form, allowing entropy ranking to be compared ...
  </details>

- **2026-12-06** — Zonghui Li, Yi Dong, Zhengxuan Wei et al. — [BRIM: Beyond Reference for Identity-Preserving Makeup Synthesis](http://arxiv.org/abs/2612.09539v1)
  <details><summary>📄 Abstract</summary>
  Makeup synthesis is an important task in digital portrait editing. While existing methods perform well in reference-guided makeup transfer, automatic portrait-editing systems may receive neither an explicit makeup reference nor a target style. In this setting, the system must generate a plausible makeup appearance directly from a bare-face portrait while preserving facial identity and non-target content. Facial attributes, outfit, and background provide portrait-level cues for synthesis. We form...
  </details>

- **2026-12-06** — Xingyu Chen, Shuming Zhang, Shuhan Zhang et al. — [WikiSetRisk: Bounded Graph-Conditioned Evidence-Set Retrieval for LLM-Compiled Wikis](http://arxiv.org/abs/2612.09466v1)
  <details><summary>📄 Abstract</summary>
  LLM-compiled Wikis turn source collections into linked pages that retrieval agents can navigate. Under a hard read budget, however, the agent must choose jointly sufficient pages before seeing their contents: one missing bridge can break multi-hop reasoning, while exposing graph structure on every query adds cost. This creates a pre-read action-allocation problem between never and always using the graph. To address this allocation problem, we present WikiSetRisk, a no-training controller that ma...
  </details>

- **2026-12-06** — Guanglin Zhou, Shaoan Xie, Salman Khan et al. — [HiSAR: Hierarchical Patient State-Action Representations for Efficient EHR World Modeling](http://arxiv.org/abs/2612.09456v1)
  <details><summary>📄 Abstract</summary>
  World models are emerging as a direction for electronic health record (EHR) modeling because they naturally align with the dynamic and interventional nature of clinical care, where clinicians infer patient states and anticipate how treatments may shape future trajectories. Despite this promise, developing EHR world models faces a fundamental representation bottleneck. Unlike vision and language domains, which benefit from mature pretrained encoders, EHRs are highly heterogeneous and inherently s...
  </details>

- **2026-12-06** — Chiyue Wang, Xiuheng Wang, Yang Gao et al. — [Text2EMG: Text-Conditioned Multichannel sEMG Generation via Flow Matching](http://arxiv.org/abs/2612.09418v1)
  <details><summary>📄 Abstract</summary>
  Surface electromyography (sEMG) records muscle activity and supports motor intent recognition and human-computer interaction. Multimodal large language models align representations of images, speech, and other modalities with language. This paradigm is beginning to extend to sEMG signals. To learn how to interpret hand actions from sEMG, these models need many examples that pair waveforms with action descriptions. Widely used sEMG datasets mostly provide action labels and rarely describe how the...
  </details>

- **2026-12-06** — Zhongze Guo, Bei Xu, Qiang Gu — [Hermitian Spectral Reduction in Multiband Quantum Systems: Fiberwise Observables and Orbital-Current Geometry](http://arxiv.org/abs/2612.09414v1)
  <details><summary>📄 Abstract</summary>
  Band projection does not generally ensure that a differential observable preserves fixed-energy fibers. We develop a local operator framework that characterizes this compatibility for Hermitian first-order observables in multicomponent quantum systems. For a smooth isolated eigenspace with scalar dispersion, coarea coordinates separate energy-tangent and transverse generators, while the associated half-density preserves formal symmetry. The complete band-compressed differential expression acts l...
  </details>

- **2026-12-06** — Xiaoda Liu, Bomin Zhang, Hongtao Rong et al. — [Supercurrent Confined to Edges in Bulk-Conducting SnTe(111) Films](http://arxiv.org/abs/2612.09367v1)
  <details><summary>📄 Abstract</summary>
  Topological insulator (TI)-superconductor hybrid structures provide a promising route for exploring topological superconductivity and Majorana physics. However, isolating superconducting edge channels from residual bulk conduction typically requires fine-tuning of the Fermi level into a narrow topological gap. In this work, we use molecular beam epitaxy to grow SnTe(111) films with controlled thicknesses on InP(111)A substrates and fabricate Josephson junction (JJ) devices. JJ devices based on 1...
  </details>

- **2026-12-06** — Yao Lu, Shang Liu, Qijun Zhang et al. — [ThermoAgent: Multimodal LLM-Guided 3D Floorplanning with Distilled Thermal Strategies](http://arxiv.org/abs/2612.09327v1)
  <details><summary>📄 Abstract</summary>
  Thermal-aware floorplanning is a key step to mitigate hotspots in three-dimensional integrated circuits (3D ICs), where vertically stacked dies make heat removal difficult. Existing thermal-aware floorplanners reduce the simulated temperature field to one or a few scalar values, or replace simulation with thermal proxies. Their moves are therefore blind to the cause of a hotspot. The search spends many simulations on ineffective moves and can become trapped in local optima, and the experience ga...
  </details>

- **2026-12-06** — Yafei Sun, Xuesong Shen, Sisi Zlatanova et al. — [Syntactic-Semantic Feature Fusion for Entity Extraction in Tunnel Specification Knowledge Graph Construction](http://arxiv.org/abs/2612.09323v1)
  <details><summary>📄 Abstract</summary>
  Tunnel specifications contain dense technical knowledge governing infrastructure design and maintenance, yet this knowledge remains largely trapped in unstructured text. Knowledge graphs can organize such regulatory content into a structured, queryable form, but their construction hinges on accurate entity extraction from highly specialized documents. This paper proposes a feature fusion framework for named entity recognition that integrates part-of-speech embeddings with contextual representati...
  </details>

- **2026-12-06** — David Litman, Terrence J. Sejnowski — [All Strong Chess AIs Are Alike: Evidence for the Platonic Representation Hypothesis](http://arxiv.org/abs/2612.09309v1)
  <details><summary>📄 Abstract</summary>
  The Platonic Representation Hypothesis posits that as neural networks become more capable, their internal representations converge toward a shared model of the world that generated their data, regardless of architectures, objectives, or modalities. Chess is a natural testbed: positions have ground truth value, and public models differ widely in training data, training objective (human imitation, self-play, distillation), architecture (square-token transformers, a convolutional network, a transfo...
  </details>

- **2026-12-06** — Anirudh Harish, Conrad Borchers — [Is Generative AI Reshaping Research Topics? Evidence from Fifteen Years of Learning Analytics](http://arxiv.org/abs/2612.09276v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) has long contributed to learning analytics through prediction, automated assessment, and adaptive systems. We examine whether generative AI (GenAI) is creating new research topics or transforming established ones in 936 Learning Analytics and Knowledge conference papers from 2011-2025. Across 935 papers, AI mentions increased from 0.61 per 10,000 words in 2011 to 20.35 in 2025. Using 934 abstracts, we align six clusters derived from MiniLM embeddings with previously ...
  </details>

- **2026-12-06** — Ziyao Wang, Risuning Xu, Ziyun Dai et al. — [EVA: Geometry-Grounded Sparse Planning for Robotic Manipulation](http://arxiv.org/abs/2612.09399v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) can often reason several manipulation steps ahead from a single observation. However, without metric 3D information, these decisions are difficult to translate into executable motions. Existing VLM agents thus often alternate between planning and short motions, adding latency and underutilizing multi-step reasoning. We present EVA, which grounds task-relevant regions and points in metric robot-frame coordinates from RGB-D observations. Using this geometry, the VLM s...
  </details>

- **2026-12-06** — Xuerui Wang, Haodong Lu, Jintao Rong et al. — [Closing the Replay-Policy Loop: Adaptive Replay Curriculum and Future-Guided Policy Optimization for Online Goal-Conditioned Reinforcement Learning](http://arxiv.org/abs/2612.09383v1)
  <details><summary>📄 Abstract</summary>
  In long-horizon sparse-reward tasks, online goal-conditioned reinforcement learning (GCRL) agents may struggle to escape a prolonged cold-start regime, even as newly collected trajectories continue to accumulate in the replay buffer. This challenge raises two coupled questions: which trajectories in the replay buffer are more informative at the agent's current learning stage, and how should actions be evaluated when rewards are sparse and delayed? We present ARCPO, an online feedback framework i...
  </details>

- **2026-12-06** — Elaine Ang, Sam Weldon, In Keun Kim et al. — [BranchBenchV2 for Agentic Data Workloads](http://arxiv.org/abs/2612.09305v1)
  <details><summary>📄 Abstract</summary>
  Autonomous agents increasingly modify databases while executing tasks. They explore alternative courses of action, make speculative changes, and can introduce errors. These behaviors create workloads centered on managing alternative database states, placing new demands on existing systems and motivating new data management architectures. Conventional benchmarks largely assume a single evolving database state, limiting their ability to assess these workloads or guide the development of systems th...
  </details>

- **2026-12-06** — Kuniaki Saito, Risa Shinoda, Yoichi Sato — [VideoDelta: Benchmarking Fine-Grained Visual Change Understanding at Subsecond Timescales](http://arxiv.org/abs/2612.10121v1)
  <details><summary>📄 Abstract</summary>
  Understanding how actions and events unfold requires perceiving the fine-grained visual transitions that constitute them. Existing video benchmarks, however, largely assess semantic events or motion over longer temporal windows. We introduce VideoDelta, a benchmark for understanding what changes and how it changes across diverse video groups, typically over subsecond intervals. To reduce the influence of temporal-direction biases on evaluation, we pair chronological and reverse-chronological que...
  </details>

- **2026-12-06** — Haiwen Yi, Xinyuan Song — [Beyond Source Code: Can Language Models Program Raw Representations?](http://arxiv.org/abs/2612.10079v1)
  <details><summary>📄 Abstract</summary>
  Language models now write source code fluently, but computers work with machine instructions, network weights, binary files, and encoded data, which toolchains produce from code. A growing line of work suggests that models can bypass these toolchains and program raw representations directly. It remains unclear whether such successes come from the rules of a representation or from formats recalled from pretraining, and whether the resulting artifacts actually work. We introduce RepresentationBenc...
  </details>

- **2026-12-06** — Kartik Tandon, Tanishq Bhatia, Juan Cervino et al. — [In-Context Learning as Geometry-Aware Gradient Descent](http://arxiv.org/abs/2612.10026v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) exhibit a remarkable ability to perform novel tasks without parameter updates and using only a few examples, a phenomenon known as in-context learning (ICL). This emergent capability is largely attributed to the transformer layers, each of which can be shown to implement a step of gradient descent in the forward pass. However, much of the existing analysis relies on strong assumptions that typically do not hold in practice, such as the linearity of either the regress...
  </details>

- **2026-12-06** — Junning Zhu, Jianxiong Guo — [Recovering Accuracy from Completed Fine-Tuning Searches](http://arxiv.org/abs/2612.09948v1)
  <details><summary>📄 Abstract</summary>
  Hyperparameter searches for fine-tuning pretrained models can consume substantial training resources, yet the classifier they return is not always the most accurate one they have trained. Rather than repeating a disappointing search, we find that changing the final selection achieves accuracy comparable to that of a new search, even when the online monitor changes which configurations are explored. Across 270 vision and 72 multiple-choice language multi-fidelity searches, re-selecting checkpoint...
  </details>

- **2026-12-06** — Yingyan Hou, Yuhong Huang, Zhenghao Lu et al. — [FAIR-SAR-2M: A Measured-Generated Full-Aspect SAR Dataset for Automatic Target Recognition](http://arxiv.org/abs/2612.09873v1)
  <details><summary>📄 Abstract</summary>
  Automatic target recognition (ATR) from synthetic aperture radar (SAR) is challenged by aspect-dependent scattering and incomplete angular coverage in measured datasets. Existing generative models can supplement missing observations, but semantic and angular conditions alone provide limited target-specific scattering information. We construct FAIR-SAR-2M, a measured-generated SAR target dataset with more than two million images from 23 unique target categories and full 360-degree integer-angle c...
  </details>

- **2026-12-06** — Ruiming Zheng, Davide Spinello — [Non-autonomous Optimal Formation Control of Multi-agent Systems via Voronoi Tessellation and Kullback-Leibler Divergence](http://arxiv.org/abs/2612.09834v1)
  <details><summary>📄 Abstract</summary>
  We propose a non-autonomous motion control framework for teams of kinematic agents operating in a two-dimensional planar workspace, where group formations and trajectories are governed by a time-varying target density function. Building upon non-autonomous area coverage control, we formulate a multi-objective optimization index combining a locational coverage metric with the Kullback-Leibler divergence, where the target density serves simultaneously as the coverage risk field and the reference d...
  </details>

- **2026-12-06** — Ruiying Liu, Dandan Chen, Jingyuan Liu — [Diagnosing Cross-Domain Gains in LLM-Enhanced Sequential Recommendation](http://arxiv.org/abs/2612.09812v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) embeddings provide semantic information for items with sparse interaction histories, but improvements from LLM-enhanced cross-domain recommenders do not by themselves establish that transferable preferences have been learned. We examine the additional value of source-domain behavior when the LLM item embeddings are fixed. Our diagnostic framework covers item adapters, shared user embeddings, and mixed behavior sequences, using identity permutation, semantic permutation...
  </details>

- **2026-12-06** — Nessim Ben Abbes, Duc Han Le, Sabri Mtibaa et al. — [The Direction-Radius Law](http://arxiv.org/abs/2612.09733v1)
  <details><summary>📄 Abstract</summary>
  A transformer hidden state has two geometric coordinates: its direction and its length. In trained   language models, these coordinates are not independent. After subtracting a layer's training-set mean,   the log-radius is nearly affine in the unit direction: $\log r \approx c +   \mathbf{w}^{\top}\hat{\mathbf{u}}$. Thus, direction largely determines length. Exponentiating this   relation assigns a unique positive radius to each centered direction, thereby defining a smooth,   codimension-one a...
  </details>

- **2026-12-06** — Yuhao Cai, Zhenzhang Li — [Coarse complexity hides long-lived memory in confined non-commutative random walks](http://arxiv.org/abs/2612.09719v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence agents increasingly carry out multistep tasks that require successive tool calls and feedback. To avoid storing complete interaction histories, agents can summarize progress, for example by the number of completed steps. Yet two executions at the same level of progress may call for continuation or for backtracking, and progress alone cannot distinguish them. Common evaluations of such representations settle once the progress probabilities become stationary, while early ex...
  </details>

- **2026-12-06** — Zhenqi Jia, Yuan Zhao, Yifan Hu et al. — [Janus-Talker: Dual-Route Affective-Cognitive Empathy Understanding for Conversational Speech Synthesis](http://arxiv.org/abs/2612.09697v1)
  <details><summary>📄 Abstract</summary>
  Conversational Speech Synthesis (CSS) aims to generate natural and empathic speech in user-agent interactions. Existing empathic CSS methods usually directly predict the target emotion from dialogue context or further introduce explainable contextual reasoning, such as chain-of-thought and theory-of-mind, to improve empathic understanding. However, the neurobiological dual-route theory of empathy suggests that empathy involves complementary coordination between rapid affective empathy and delibe...
  </details>

- **2026-12-06** — Yujing Lou, Pingyi Chen, Shen Cao et al. — [Despa: Resolving Spatial Collapse in VLMs via Depth-Grounded Geometry](http://arxiv.org/abs/2612.09691v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language Models (VLMs) excel at open-world 2D perception but struggle with precise metric spatial reasoning, a key requirement for applications like autonomous driving, navigation, and embodied intelligence. We identify this as a structural limitation: images are 2D projections of the 3D world, inherently suffering from projective ambiguity, while VLM components favor semantic understanding and rely on 2D positional bias, leading to Spatial Collapse. To address this, we propose Despa, a D...
  </details>

- **2026-12-06** — Evgeny Zhardetsky, Liubov Karelina, Nikita Shuravin et al. — [Implementation of a flux-based superconducting sigma neuron for perceptron-type neural networks](http://arxiv.org/abs/2612.09609v1)
  <details><summary>📄 Abstract</summary>
  We report the successful implementation of a superconducting sigma neuron in which the input and output signals are represented by magnetic flux. The experimental sample was a single-junction Josephson interferometer fabricated as a multilayer thin-film structure above a superconducting screen. The dimensions and shapes of the superconducting electrodes were designed to satisfy theoretical constraints, taking into account our previous work in this area. As expected, the transfer function of the ...
  </details>

- **2026-12-06** — Bangjie Wang, Ning Ning — [Residence and Escape in Stochastic AdamW](http://arxiv.org/abs/2612.09576v1)
  <details><summary>📄 Abstract</summary>
  We study how stochastic sampling governs residence near equilibria, convergence, and escape in AdamW. Learning rates are bounded by $η\downarrow0$, memory factors approach one at rates proportional to the learning rate, and weight decay is fixed, positive, and sufficiently small. Under local gradient moments of order $2p$, with $p\in(1,2]$, full-state residence near a locally asymptotically stable equilibrium fails with probability at most $C(1+H)η^{p-1}$ over accumulated time $H\ge1$, condition...
  </details>

- **2026-12-06** — Hyeonwoo Park, Hong Kook Kim — [RoomSFX: Compositional Video-to-Audio Generation with Vision-Grounded Room Impulse Responses and Editable Stems](http://arxiv.org/abs/2612.09564v1)
  <details><summary>📄 Abstract</summary>
  Most video-to-audio (V2A) systems mix sources and room acoustics into a single waveform, preventing independent edits. Compositional systems separate sources but leave generation coupled or room acoustics unmodeled. We propose RoomSFX, a training-free compositional V2A system with sound event and acoustic space descriptors as the encoder-decoder interface. A vision-language model groups shots by space and provides four symbolic acoustic attributes. These are mapped to reverberation time, direct-...
  </details>

- **2026-12-06** — Han Li, Zihan Liu, Fengyang Lin et al. — [The Personalities People See in AI: Characterizing and Evaluating LLMs Through Online Discourse](http://arxiv.org/abs/2612.09511v1)
  <details><summary>📄 Abstract</summary>
  As large language models (LLMs) become increasingly human-like, personality offers an important lens through which users interpret their behavior and differentiate among models. Yet little is known about how users themselves attribute and evaluate LLM personality in everyday discourse. We address this gap through a large-scale computational analysis of nearly 650,000 Reddit posts in user communities of ChatGPT, Claude, and Gemini from 340,000 users. Drawing on lexical personality psychology, we ...
  </details>

- **2026-12-06** — Junyi Yang — [Can Coding Agents Verify Their Own Diagnoses?](http://arxiv.org/abs/2612.09483v1)
  <details><summary>📄 Abstract</summary>
  A coding agent can propose a plausible explanation for a test failure and still favor a patch that violates the intended behavior. We test whether an agent can check its own diagnosis by selecting an executable input that distinguishes two candidate edits. In a paired exploratory study of 24 synthetic tasks from 12 mirrored families, four review conditions share one provisional diagnosis per task and model. For Qwen3-1.7B and Qwen3.5-9B, model-selected execution verifies 15/24 and 23/24 patch ch...
  </details>

- **2026-12-06** — Ziqi Liu, Kiljae Lee, Yuan Zhang et al. — [Shapley Density: A Population Approach to Data Valuation](http://arxiv.org/abs/2612.09480v1)
  <details><summary>📄 Abstract</summary>
  Data Shapley values quantify the contributions of training data to a learned model, but their exact computation requires exponentially many utility evaluations, and their dependence on the specific realizations of the data complicates interpretation and statistical inference. We develop a population perspective on Data Shapley, where we view training data as random draws from an underlying population and study the population limit of Data Shapley values. For a broad class of learning procedures,...
  </details>

- **2026-12-06** — Yat-Hin Suen, YuTung Yau — [Representations of quantum cluster algebras via branes and mirror symmetry](http://arxiv.org/abs/2612.09443v1)
  <details><summary>📄 Abstract</summary>
  Under a non-degeneracy and integrality assumption on Fock--Goncharov dual cluster varieties $\mathcal A_Γ$ and $\mathcal X_{Γ^\vee}$, we construct space-filling coisotropic A-branes $\mathcal B_{cc}^{(k)}$ on $\mathcal X_{Γ^\vee}$ and proposed mirror B-branes $\check{\mathcal B}_{cc}^{(k)}$ on $\mathcal A_Γ$, for each level $k \in\mathbb{Z}_{>0}$. Our construction combines local SYZ transforms, brane quantization, and gluing across cluster mutations in the complex analytic setting. We define $\o...
  </details>

- **2026-12-06** — Zi Wang, Bike Zhang, Haoru Xue et al. — [SpotOn: From Visual Perception to Precise Physical Contact with a Mobile Billiards Robot](http://arxiv.org/abs/2612.09420v1)
  <details><summary>📄 Abstract</summary>
  Billiards robots must translate visual observations into precise cue-ball contact, where small cue-position or direction errors can turn a pot into a miss. Achieving this precision with onboard cameras and an arm-mounted cue requires correcting errors in both aiming and execution. Depth uncertainty can bias the planned shot direction, while actuator delay and friction can make the cue deviate from its intended path. To address these linked challenges, we present SpotOn, a mobile billiards robot ...
  </details>

- **2026-12-06** — Nanthit Temkulkiat, Olivier Nourry, Chaiyong Ragkhitwetsagul et al. — [LLM Refactoring for Pythonic Code: The Case of List Comprehension](http://arxiv.org/abs/2612.09369v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in Generative AI (GenAI) technologies, such as Large Language Models (LLMs), have greatly improved automated code refactoring, offering the potential to refactor non-idiomatic Python code into more concise and readable forms. In the Python community, writing "Pythonic" code (i.e., code that follows idiomatic patterns such as list comprehensions) is a widely accepted convention that emphasizes clarity and conciseness. Leveraging ChatGPT helps developers reduce the manual effort fo...
  </details>

- **2026-12-06** — Mai Thi Kim Ngan — [VerbaOnto: Quote-Pinned Review Decisions for LLM-Built Agent Ontologies](http://arxiv.org/abs/2612.09365v1)
  <details><summary>📄 Abstract</summary>
  LLMs can draft an ontology for an AI agent from business documents, but a human approval of a drafted element is only as good as the text it was checked against, and that text changes. We present VerbaOnto, an open-source web application in which an LLM proposes entities, attributes, relations, states, internal rules and regulations from Vietnamese documents and legacy database schemas; every element must carry a verbatim quote that code finds in the source by string matching, every element need...
  </details>

- **2026-12-06** — Jiayi Chen, Guiling Wang — [Fine-Tuned or Just Prompted? Pitfalls in Evaluating Reasoning Compression for Small Language Models](http://arxiv.org/abs/2612.09347v1)
  <details><summary>📄 Abstract</summary>
  Does fine-tuning a small language model on shortened reasoning beat simply prompting the released model to be brief? We fine-tuned Phi-4-mini-reasoning, Qwen3.5-2B and SmolLM3-3B on 6,000 examples with either their original reasoning or a compressed rewrite, and compared them with the untouched models on 4,462 held-out questions under a plan recorded in advance. Under that plan it did not: models trained on the rewrite used fewer tokens per correct answer than models trained on the original reas...
  </details>

- **2026-12-05** — Felix Rydell, Mika Cohen — [MERLIN: A Benchmark for Adversarial Decision-Making under Imperfect Information](http://arxiv.org/abs/2612.09207v1)
  <details><summary>📄 Abstract</summary>
  In this initial report, we introduce MERLIN, a reinforcement learning benchmark based on an adversarial, asymmetric, imperfect-information Anti-Submarine Warfare (ASW) wargame created by the British military. We describe the game and our implementation. Moreover, we train two baseline reinforcement learning agents using a PPO method and an Ataraxos-inspired method. We present and discuss the baseline results. The MERLIN environment and training code are available at https://github.com/FelixRydel...
  </details>

- **2026-12-05** — Ritankar Mondal, Kanishk Sagar — [Desi Agent: Code-Labelled Distillation Makes a 3B Model a Safer Multilingual Banking Agent than Its 14B Teacher](http://arxiv.org/abs/2612.09011v1)
  <details><summary>📄 Abstract</summary>
  Customers of Indian banks write in Hindi and Bengali, in native script or romanized, and often mix in English; they also often omit the identifier a banking action needs. We fine-tune Tiny Aya Global (3.35B) into a tool-calling support agent for English, Hindi, Bengali, Hinglish and Banglish with AgentTune, using a data recipe in which every gold tool call comes from code and is executed against a mock bank, while a 14B teacher only writes the customer's words and the final reply. On 486 held-ou...
  </details>

- **2026-12-05** — Dominik Drexler, Markus Fritzsche, Farid Musayev et al. — [Prompt, Prove, Patch: The Neuro-Symbolic Loop for General Policy Synthesis](http://arxiv.org/abs/2612.08961v1)
  <details><summary>📄 Abstract</summary>
  Generalized planning seeks a general policy that solves every solvable task in a problem class. Existing learning methods typically assume a fixed set of training tasks. Constructing this set by hand can be time-consuming because it must expose the range of situations relevant to a general policy. We present a counterexample-guided method that adaptively constructs the training set using a generator agent and an adversarial agent. For each domain, a parameterized task generator defines the space...
  </details>

- **2026-12-05** — Dominik Drexler, Simon Ståhlberg, Blai Bonet — [Learning Structurally Terminating Indexical Policies with LLMs](http://arxiv.org/abs/2612.08894v1)
  <details><summary>📄 Abstract</summary>
  Classical planning solves one task at a time, whereas generalized planning seeks one policy for a class of problems. Indexical policies extend feature-based policies with registers that retain selected objects, or object pairs, and operating modes that encode multi-step control flow, but this expressiveness comes at the cost of more difficult learning tasks. We formalize a conservative qualitative abstraction of indexical-policy executions and develop a hybrid verifier that decides structural te...
  </details>

- **2026-12-05** — Muhammad Ibrahim, Atefeh Termehchi, Ekram Hossain — [Stability-Guided Multi-Agent Deep Reinforcement Learning for Communication-Efficient and Safety-Constrained Consensus](http://arxiv.org/abs/2612.09235v1)
  <details><summary>📄 Abstract</summary>
  Two key challenges in multi-agent deep reinforcement learning (MADRL) are achieving consensus and ensuring safe behavior, such as collision avoidance, throughout system operation. Consensus requires repeated local information exchange among neighboring agents, which can impose substantial communication overhead and implementation cost. This paper introduces DHiDRL, a distributed hierarchical MADRL framework for safe and communication-efficient region consensus, in which each agent independently ...
  </details>

- **2026-12-05** — Galen J. Wilkerson — [Rarity is Specificity: A Zipf Scaling Law of Context for Rare Words in Large Language Models](http://arxiv.org/abs/2612.09209v1)
  <details><summary>📄 Abstract</summary>
  Rare words carry more context than frequent ones, but how much more, and how language models use it, has not been measured cleanly. Using bias-free collision estimators calibrated to read zero on shuffled text, we find a model-free Zipf law of context: a word's topical specificity grows as a power of its frequency rank, roughly r^0.25, across four English corpora and German Wikipedia (exponent 0.22 vs. 0.23), while next-word predictability stays flat. Language models encode this law. In Phi-3.5 ...
  </details>

- **2026-12-05** — Wenzhen Li, Weitao Ma, Chenxu Zhang et al. — [JEV-WAM: In-Context Learning from Human Ego Demonstrations](http://arxiv.org/abs/2612.09104v1)
  <details><summary>📄 Abstract</summary>
  Humans can teach a manipulation task by showing it once. We study this problem as cross-embodiment in-context imitation: given one bare-hand video, a robot with fixed weights performs the demonstrated task in its own scene. Existing in-context imitation policies require prompts recorded in the robot's own sensorimotor space, whereas video-prompted world action models rely on thousands of paired human-robot demonstrations to bridge the embodiment gap in pixel space; in both cases, a single model ...
  </details>

- **2026-12-05** — Ruta Binkyte, Ivaxi Sheth, Tanja Bäumel et al. — [Token or Truth? Testing Whether Linear Probes Track Falsity or Affirmation](http://arxiv.org/abs/2612.09097v1)
  <details><summary>📄 Abstract</summary>
  Linear probes are increasingly used to detect unsafe properties such as deception in large language models (LLMs). However, high predictive accuracy does not establish that a probe measures the intended property rather than a correlated alternative. We investigate this problem through a controlled reporting task in which an LLM is asked whether it has won a game. By varying the game outcome, we disentangle the model's preference for false answers from its preference for affirmative answers. Acro...
  </details>

- **2026-12-05** — Minyoung Lee, Zhanpeng Luo, Jaehyeon Son et al. — [DemoShift-Bench: Are In-Context Learning Robot Policies Ready Beyond Curated Demonstrations?](http://arxiv.org/abs/2612.08887v1)
  <details><summary>📄 Abstract</summary>
  In-context learning (ICL) enables robot policies to perform unseen tasks from a human demonstration video without task-specific training. Existing evaluations rely on curated videos closely matched to the robot's workspace. We ask whether these policies can follow casual everyday recordings and adapt to changed execution conditions. To this end, we introduce DemoShift-Bench, which pairs real human recordings with manipulation tasks and applies controlled shifts along five axes: camera viewpoint ...
  </details>

- **2026-12-05** — Wenjing Tang, Jintian Cai, Yuan Liu et al. — [RoboEden: Learning Reusable Robot Skills from Scene Observations through Self-Tasked Practice](http://arxiv.org/abs/2612.08837v1)
  <details><summary>📄 Abstract</summary>
  Household robots must be prepared to perform a wide range of tasks unknown before deployment. While vision-language model (VLM) agents can reason about unfamiliar tasks, repeated online inference is costly, and acquiring skills through physical practice can be time-consuming and unsafe. We introduce RoboEden, a framework that leverages passive observations of the target scene to structure self-directed practice and acquire maximally reusable skills before deployment. Given a video of the target ...
  </details>

- **2026-12-05** — Ke Luo, Wei Zhai, Yang Cao — [PhotoKoopman-ODE: Photometrically Calibrated Dual-Scale 3D Gaussian World Models for Causal Future Forecasting](http://arxiv.org/abs/2612.08790v1)
  <details><summary>📄 Abstract</summary>
  To plan safely or manipulate moving objects, robots and embodied agents must anticipate how a 3D scene will evolve over the next few moments---predicting both where objects move and how they look from new viewpoints before those moments occur. Yet most dynamic 3D Gaussian Splatting (3DGS) models only interpolate between known frames; once forced to forecast unseen future motion without future images, existing predictors fail in opposite ways. Local neural ODEs amplify handheld camera jitter unti...
  </details>

- **2026-12-05** — Giulio Trovato, Cristian Sbrolli — [Out of Sight, Out of Place: Colour Survives Occlusion in Video-Language Models, Location Does Not](http://arxiv.org/abs/2612.09192v1)
  <details><summary>📄 Abstract</summary>
  When an object is hidden, humans remember both what it looks like and where it is. We ask whether video-language models (VLMs) do. In rendered scenes, a moving camera passes through a pose from which every object is hidden behind a block; while all objects are hidden, two of them swap colours or swap places. The hidden frames carry no information about the change, and every video has a visible twin in which the same change happens in plain view. Models choose which of two videos contains the cha...
  </details>

- **2026-12-05** — Federico Rubbi, Nicola Garau, Nicola Conci et al. — [Locality and redundancy: attempts at learning without end-to-end back-propagation](http://arxiv.org/abs/2612.09117v1)
  <details><summary>📄 Abstract</summary>
  Training neural networks without end-to-end back-propagation, using layer- or block-local objectives, can reduce memory and suit on-device and federated training. We report five lines of work toward this goal. Together, they suggest that local training has not yet converged on a recipe that matches back-propagation at scale. 1 (1) An information-preserving local objective for MLPs lets each block improve on the previous one. It matches a back-propagation baseline of the same size on MNIST and Fa...
  </details>

- **2026-12-05** — Zhenghao Zhou, Yiyan Li, Yike Guo et al. — [A Training-Free LLM-based Agentic System for Natural-Language-Guided Customized Power Grid Model Generation](http://arxiv.org/abs/2612.09039v1)
  <details><summary>📄 Abstract</summary>
  Power system studies often require grid models with prescribed network properties and operating conditions. This paper presents a training-free agentic system that combines a Large Language Model (LLM) with engineering tools for customized power grid model generation and revision. The LLM agent interprets natural-language requests to establish structured engineering requirements, which guide task planning and tool selection for model construction and evaluation. Throughout execution, the agent u...
  </details>

- **2026-12-05** — Gonzalo Moyano Revello, Guillermo R. Zemba — [Fermi-sea topology changes and Lifshitz transitions at high-symmetry points and lines in two dimensions: a case-by-case study of five wallpaper groups](http://arxiv.org/abs/2612.09012v1)
  <details><summary>📄 Abstract</summary>
  In a two-dimensional free-fermion system, the geometry of momentum space determines by itself both the allowed topologies of the Fermi sea and the local forms of the dispersion relation near high-symmetry points of the Brillouin zone. Viewing Fermi seas as subsets of the flat orbifold $\mathbb{R}^2/Γ$, where $Γ$ is the momentum-space wallpaper group and high-symmetry points become cone points or mirror corners, Lifshitz transitions correspond to topological changes of the sea in the orbifold as ...
  </details>

- **2026-12-05** — Hamed Rezazadegan Tavakoli — [3DGS Compression Framework: A Tutorial for the curious](http://arxiv.org/abs/2612.09004v1)
  <details><summary>📄 Abstract</summary>
  3DGSComp is a small, readable codec built to teach how 3D Gaussian Splatting (3DGS) scenes are compressed, using simple, well-known building blocks rather than state-of-the-art tools. The framework is developed as part of an effort for tutoring compression of 3D data. To this end, a simple framework is set. The pipeline applies per-channel affine quantization with attribute-specific bit depths, an optional smallest-three quaternion transform, and per-channel static rANS entropy coding. The frame...
  </details>

- **2026-12-05** — Meng Wang, Mingyang Bao, Xiangtai Li et al. — [What Do Foundation Models Know About Physics?](http://arxiv.org/abs/2612.08881v1)
  <details><summary>📄 Abstract</summary>
  Foundation models excel at perception and generation, yet which physical information their representations encode, and whether it supports prediction, is unclear. We evaluate pretrained visual, tactile, and audio models with diverse training objectives on object properties, spatial and kinematic states, dynamical factors, and physical events. Frozen-representation probing measures what is recoverable; input controls test which observations support recovery and whether existing readouts transfer;...
  </details>

- **2026-12-05** — Yue Wang, Yu Zhao, Meishan Zhang et al. — [EgoLayout: Towards a Structured Human-Understandable Scene Representation from Egocentric Views](http://arxiv.org/abs/2612.08858v1)
  <details><summary>📄 Abstract</summary>
  When a robot communicates its understanding of a scene to a person, both need a shared reference for where objects are and which way they face. Text descriptions and images can leave users to infer the overall arrangement, while detailed 3D reconstructions can require visual search to locate relevant objects. We present EgoLayout, a compact, object-centric representation that makes positions and headings explicit in a shared egocentric frame. It encodes object positions as integer coordinates on...
  </details>

- **2026-12-05** — Bao Q. Tran, Cuong D. Do — [RegLUT: Register-Blocked Lookup for Batched Ternary LLM Inference on Edge CPUs](http://arxiv.org/abs/2612.08817v1)
  <details><summary>📄 Abstract</summary>
  Ternary (1.58-bit) LLMs fit capable models on edge devices. During inference, steps that process many tokens at once, such as prompt prefill, set much of their response time and usually run on the CPU. Lookup-table (LUT) kernels are the state of the art for this workload, yet on an Apple M1 a 4-bit multiply kernel that reads more than twice the weight bytes can beat the best batched LUT kernel on every weight shape. We show that LUT kernels optimize the wrong cost: a table read is a load from ca...
  </details>

- **2026-12-05** — Qingtao Xia, Siyao Cheng, Jiahua Bao et al. — [The Canvas Reads the Tail: Diagnosing and Fixing Stopping in Masked-Diffusion VLMs for Table-to-LaTeX](http://arxiv.org/abs/2612.08794v1)
  <details><summary>📄 Abstract</summary>
  Masked-diffusion vision-language models generate responses within a preallocated canvas of mask tokens, making termination sensitive to the available generation space. We investigate this sensitivity in table-to-LaTeX generation with LLaDA-V and identify the padding-tail distribution used during supervised fine-tuning as a major factor. A strong canvas-dependent bias in predicted termination is already present before the first denoising step. Across 300 validation tables, the descriptive canvas ...
  </details>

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


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 756 |
| prompt-injection | 739 |
| memory-poisoning | 61 |
| tool-use-attack | 187 |
| backdoor | 591 |
| adversarial-attack | 698 |
| privacy-leakage | 4785 |
| steganography | 99 |
| misuse | 1428 |
| red-teaming | 161 |
| vulnerability | 4373 |
| defense | 4345 |
| alignment | 4069 |
| robustness | 4425 |
| watermark | 883 |
| unlearning | 143 |
| agent-safety | 68 |
| benchmark | 80 |
| survey | 493 |
| other | 12453 |

---

📚 **全部 40837 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-08 22:57:50*