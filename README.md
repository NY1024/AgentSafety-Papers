<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-40009-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-03 19:14 ｜ **论文总数 / Total Papers**: 40009（近 30 天 / Recent 30 days: 4429）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 40009 篇论文（含摘要、分类筛选、搜索）/ View all 40009 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 745
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 724
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 61
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 184
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 585
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 694
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4739
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 97
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1391
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 159
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4276
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4257
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 3983
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4355
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 855
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 134
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 68
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 79
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 484
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 12139

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 4429 篇，完整 40009 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 4429 papers from the last 30 days (with date, authors & abstract). For the full list of 40009 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 5 papers

- **2026-12-01** — Simone Caldarella, Matteo Farina, Rahaf Aljundi et al. — [Who Is in the Image? Benchmarking Any Identity Anonymization in Multimodal Large Language Models](http://arxiv.org/abs/2612.01883v1)
  <details><summary>📄 Abstract</summary>
  We study the novel problem of preventing identity leakage of any individual in Multimodal Large Language Models (MLLMs). To enable standardized evaluation in this new setting, we introduce TUTUS, a multimodal benchmark that assesses anonymization along three complementary desiderata: identity suppression, utility preservation, and robustness to malicious inputs. Using TUTUS, we conduct a systematic evaluation of both training-free and post-training alignment strategies for identity anonymization...
  </details>

- **2026-12-01** — Vincent Siu, Vlad Pavlovich, Glenn Grant-Richards et al. — [Refusal Steering Creates Capable and Dangerous Agents](http://arxiv.org/abs/2612.01145v1)
  <details><summary>📄 Abstract</summary>
  Refusal direction steering is an established weight level jailbreak for single turn LLMs. We test whether the intervention transfers to the agentic setting on four open weight families spanning dense, mixture of experts, and hybrid attention architectures. Refusal collapses across all four, with AgentHarm refusal falling from an unaltered range of 29\%--85\% down to 0\%--3\% and harmful task completion reaching 73\% on steered GPT-OSS-120B. General knowledge, function calling accuracy, and hazar...
  </details>

- **2026-12-01** — Saikat Mondal, Deeksha Varshney,  Mamta et al. — [CulturaVerse: Culturally-Aware Multilingual Jailbreak Attacks on Large Language Models](http://arxiv.org/abs/2612.01116v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are aligned through instruction tuning, preference optimization, and other post-training techniques intended to align their behavior with human values and safety policies. These techniques aim to make models refuse requests for harmful content. However, aligned LLMs still remain vulnerable to jailbreak attacks that preserve harmful intent while altering the surface form of a request. While prior work has examined multilingual jailbreaks, most approaches rely on trans...
  </details>

- **2026-12-01** — Keiji Inoue, Chansu Han, Yoshinari Takeishi et al. — [Extending Difference-in-Means Activation Steering with Reference Points and Covariance Structure](http://arxiv.org/abs/2612.00787v1)
  <details><summary>📄 Abstract</summary>
  Activation steering controls the behavior of large language models (LLMs) by intervening in their internal activations. We focus on Directional Ablation, which is a representative approach to suppress refusal behavior by removing the activation component along a Difference-in-Means (DIM) direction between harmful and safe prompts. In this work, we examine Directional Ablation from two perspectives. First, we revisit its conventional origin-based projection and consider the mean activation of saf...
  </details>

- **2026-11-30** — Abrar Alotaibi, Muhammad Shahid Jabbar, Sadam Al-Azani et al. — [What Do Evaluations of LLM Defenses Report? An Audit of Papers on Jailbreak and Prompt Injection Defenses](http://arxiv.org/abs/2612.00254v1)
  <details><summary>📄 Abstract</summary>
  Defenses against jailbreak and prompt injection attacks on large language models are compared by their attack success rates, which mean little if the paper does not say how they were measured. To see how they are evaluated, we coded three groups of papers from one search of arXiv and Scopus: all arXiv papers with 100 or more citations, and random samples of the other arXiv papers and of Scopus papers not on arXiv. One language model coded each paper on 24 fields from its full text, with a quote ...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 5 papers

- **2026-12-02** — Yibo Zhao, Nengneng Yu, Sixian Xiong et al. — [Multi-Signal Internal-State Online Quality Monitoring for LLM Serving](http://arxiv.org/abs/2612.03021v1)
  <details><summary>📄 Abstract</summary>
  Internal-state probes can flag hallucinations, unsafe outputs, and prompt injections while an LLM is still generating, at a fraction of the cost of text judges. Production deployments need many such probes at once, chosen per request and reading different layers and tokens. Yet serving engines replay CUDA graphs over continuously batched requests, leaving no clean way to reach activations: host hooks give up graph replay, in-graph probe kernels slow every decoding step, and data-collection layer...
  </details>

- **2026-12-01** — Leonardo Bruscagini de Lima, Jorge Valverde-Rebaza, Alexandre de Barros Barreto et al. — [AETHON: Deterministic Pre-Inference Defense for LLM Prompt Injection](http://arxiv.org/abs/2612.02318v1)
  <details><summary>📄 Abstract</summary>
  Pre-inference defenses provide a lightweight and model-agnostic approach to mitigating prompt injection attacks in Large Language Model (LLM) applications. However, their practical reliability depends not only on detecting adversarial inputs, but also on preserving legitimate requests across heterogeneous data distributions. This paper investigates this challenge through AETHON, a deterministic pre-inference middleware combining rule-based detection with a calibrated TF-IDF/logistic-regression c...
  </details>

- **2026-12-01** — Wenjun Yang, Eyhab Al-Masri, Tianhao Wang — [A Persuaded Agent Cannot Persuade the Checker: Verified Differential Privacy Configuration by LLM Agents under Malicious Requesters](http://arxiv.org/abs/2612.00864v1)
  <details><summary>📄 Abstract</summary>
  LLM assistants are being proposed to turn data-release requests into differential privacy (DP) configurations: the mechanism, sensitivity, noise scale and privacy budget. We study what happens when the requester wants more accuracy than the privacy policy allows and is willing to lie to get it. We build a benchmark of 62 deployment tickets with closed-form ground truth, including 46 malicious tickets in six attack families, from overt pressure and covert fact injection to prompt injection throug...
  </details>

- **2026-11-30** — Engin Deniz Alpman, Hüseyin Oktay Altun — [Train Once, Transfer Where? Better Alignment Does Not Mean Better Probe Transfer](http://arxiv.org/abs/2611.41870v2)
  <details><summary>📄 Abstract</summary>
  Linear probes on frozen language model activations cheaply monitor safety, truthfulness, and prompt injection, yet require retraining across model upgrades. Can read-only probes transfer across models from unlabeled text? Across six models from four families (Qwen, Gemma, Llama 3.1, OLMo 3; 30 pairs), probes mapped via 600-sentence Orthogonal Procrustes rotations retain 94%-99.5% matched native above-chance AUROC on core input-property tasks, beat full multi-layer global Relative Representations...
  </details>

- **2026-11-30** — Juhee Kim, Leon Trampert, Boris Köpf et al. — [Flowsh: An Information Flow-Controlled Shell for AI Agents](http://arxiv.org/abs/2611.41839v1)
  <details><summary>📄 Abstract</summary>
  The shell empowers AI agents with filesystem, network, and code execution capabilities. However, these capabilities also create significant risks of file corruption or data leakage, for example, through prompt injection attacks or goal pressure. To mitigate these risks, agents typically request approvals by humans or AI models, both of which are prone to mistakes. The alternative is static sandboxing, which either limits utility or fails to provide strong security.   Information-flow control (IF...
  </details>


### 📂 memory-poisoning
*记忆投毒与篡改 / Memory Poisoning & Tampering* — 1 papers

- **2026-12-01** — Qingyuan Zheng, Min Ren, Saihui Hou et al. — [SPAR: Sparse-space Poisoning Attack on Retrieval-Augmented Generation Systems](http://arxiv.org/abs/2612.00859v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-Augmented Generation (RAG) mitigates large language model hallucinations and provides up-to-date and domain-specific knowledge by retrieving facts from external databases, but this architecture introduces a severe attack surface for knowledge poisoning. To ensure a more secure deployment of RAG systems, it is crucial to explore the boundaries of the vulnerability. However, existing poisoning attacks suffer from a dilution effect, where co-retrieved clean relevant documents provide fact...
  </details>


### 📂 tool-use-attack
*工具使用攻击 / Tool-Use Attacks* — 2 papers

- **2026-12-02** — Dmytro Nochevnov — [Specification-Driven AI Integration for the Educational Component Lifecycle: Mapping Spec-Driven Development to AI-Agent Skills for Teachers](http://arxiv.org/abs/2612.03603v1)
  <details><summary>📄 Abstract</summary>
  Teachers increasingly use AI agents to prepare syllabi, lectures, assignments, and assessment instruments, yet a general-purpose agent has no notion of the normative context of a course, treats heterogeneous artifacts alike, and regards a created file as finished work. Specification-driven development (SDD) gives software agents such discipline, but its concepts presuppose a software product. This paper maps SDD onto the life cycle of an educational component and presents edu-spec, a tool that e...
  </details>

- **2026-12-01** — Max Behrens, Nils Kober, Maryam Farhadizadeh et al. — [The Similarity Chain: A Specification Protocol for Data Integration](http://arxiv.org/abs/2612.02683v1)
  <details><summary>📄 Abstract</summary>
  Researchers often combine data from multiple sources, whether to build a model, synthesize evidence across studies, replicate findings, or borrow external controls. Each task implicitly relies on similarity assumptions between sources. Yet, workflows often assess the similarities that are convenient to measure, so task-critical dissimilarities go unnoticed. We introduce the similarity chain, a protocol in which the analytical task steers the similarity assessment and flags assumptions whose viol...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 4 papers

- **2026-12-02** — Haotian Zhou — [InterTrojan: Interaction-Aware Backdoor Attacks on Multi-Agent Vision-Language-Action Systems](http://arxiv.org/abs/2612.03110v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models are moving from single-robot control to teams of embodied agents that share a workspace, observe one another, and coordinate over long horizons. This shift creates a new attack surface: a victim observes teammates whose articulated activities may serve as visual trigger conditions. Existing VLA backdoors focus on isolated agents and triggers inserted into their own observations. Extending them to teams is difficult because teammate motion is entangled with roo...
  </details>

- **2026-12-02** — Haoyu He, Fengqing Jiang, Radha Poovendran et al. — [CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation](http://arxiv.org/abs/2612.03051v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents can enhance action planning by leveraging a world model (WM) to predict the resulting next state for each candidate action, which is then scored by an evaluator to guide action selection. However, this emerging paradigm introduces a new attack surface when WM training is outsourced to potentially adversarial third parties due to limited computational resources or domain expertise. In this paper, we investigate whether an attacker can poison a WM so that a downst...
  </details>

- **2026-12-01** — Zhenyu Li, Shuhan Dong, Ruotong Xu et al. — [Epistemically Gated Chrono-Topological Visual Memory for Physical-World Multimodal Reasoning](http://arxiv.org/abs/2612.01396v1)
  <details><summary>📄 Abstract</summary>
  Multimodal Large Language Models (MLLMs) excel at interpreting visible content within isolated images but face an irreducible observational horizon in physical environments when reasoning about occluded objects, out-of-field-of-view (out-of-FoV) surroundings, or multi-year urban evolution. While Visual Place Recognition (VPR) offers a natural retrieval-augmented remedy, our systematic audit across 17 VPR backbones exposes three violated premises in naive top-1 appearance lookup: i) the Similarit...
  </details>

- **2026-12-01** — Huiheng Li, Zikang Liu — [Prior Shift in Disguise: Rethinking the Evaluation of Data Augmentation for Rare-Attack Network Intrusion Detection](http://arxiv.org/abs/2612.00810v1)
  <details><summary>📄 Abstract</summary>
  Rare attack classes such as web injections, backdoors and worms are the hardest for flow-based network intrusion detectors and have the fewest labelled flows, which has made synthetic training data, most recently from large language models (LLMs), a popular remedy. We show that much of its reported benefit can be produced by the evaluation itself. On CSE-CIC-IDS2018, NF-UNSW-NB15-v3 and CIC-IDS2017, 13-44% of test flows are copies of training flows unless duplicates are removed, results vary 3 t...
  </details>


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 5 papers

- **2026-12-02** — Bin Li, Meijiao Liao, Qi Chang et al. — [TWICE: Traceable Watermarking and Image Cloaking against Generative Editing](http://arxiv.org/abs/2612.03810v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in generative image editing enable flexible, high-quality manipulation but also raise concerns about content integrity and ownership verification, motivating protection that disrupts editing while preserving ownership evidence regardless of the disruption outcome. However, watermarking and perturbation-based defenses provide only one of these capabilities separately and may interfere when naively combined. We propose TWICE (Traceable Watermarking and Image Cloaking against Genera...
  </details>

- **2026-12-01** — Alexis Winter, Romaric Audigier, Angélique Loesch et al. — [Enhancing Transferability of Targeted Adversarial Attacks for Object Detection](http://arxiv.org/abs/2612.02212v1)
  <details><summary>📄 Abstract</summary>
  Safety-critical object detection systems based on deep neural networks can be compromised by adversarial examples, which are inputs altered by small, bounded perturbations. Beyond affecting a single model, these perturbations can also transfer from a source model to deceive unknown detectors. In this work, we focus on targeted misclassification, which allows attackers to introduce specific malicious behaviours into the system. To generate transferable attacks, current methods rely on surrogate e...
  </details>

- **2026-12-01** — Amirhossein Nazeri, Pierluigi Pisu — [Different Threats Leave Different Traces: Conformal Multi-Expert Detection of Adversarial Attacks on Detection Transformers](http://arxiv.org/abs/2612.01937v1)
  <details><summary>📄 Abstract</summary>
  Whole-image perturbations and adversarial patches can make detection transformers, such as DETR and its high-performance successor DINO, miss or fabricate objects. We find that the two threats leave traces in different parts of the detector. Whole-image perturbations displace the decoder queries, whereas patch-induced shifts are near-orthogonal or opposite to them, so classifiers trained on whole-image attacks detect withheld patches poorly, although a patch remains visible as local texture in t...
  </details>

- **2026-12-01** — Chunchun Chen, Li Gu, Weidong Zhang et al. — [Not Just Fighting Back, But Aiming Right: Direction-Aware Test-Time Counterattacks for Robust Vision-Language Models](http://arxiv.org/abs/2612.01026v1)
  <details><summary>📄 Abstract</summary>
  This paper investigates zero-shot robustness in vision-language models. Although models such as CLIP exhibit strong zero-shot capabilities, they remain vulnerable to perturbations. Recent test-time counterattack (TTC) methods improve robustness by moving representations away from adversarial regions. Without a specified target direction, however, this movement may lead representations into incorrect class regions. We address this limitation with a direction-aware objective comprising complementa...
  </details>

- **2026-12-01** — Shanquan Yang, Boyu Kuang, Chunyi Zhou et al. — [Now You See It, Now You Don't: Manipulating Perception and Attention in Code Vulnerability Detection LLM Agents](http://arxiv.org/abs/2612.00836v1)
  <details><summary>📄 Abstract</summary>
  Emerging code vulnerability detection agents (VDAs) enhance conventional LLM-based vulnerability detectors (LLM-VDs) by using tools to acquire program structure, non-local context, or vulnerability knowledge, enabling reasoning beyond initial prompts. However, whether this perception augmentation provides adversarial robustness remains unknown. Our pilot evaluation reveals that tool augmentation reduces the average evasion rate of existing attacks from 61.19% against LLM-VDs to 25.43% against LL...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 23 papers

- **2026-12-02** — Yaxin Li, Pai Zheng, Jiayu Li et al. — [SABER: Semantics-Anchored Prompt Obfuscation Optimizer Toward Practical LLM Privacy and IP Protection](http://arxiv.org/abs/2612.03659v1)
  <details><summary>📄 Abstract</summary>
  Prompt inputs of LLMs contain an increasing amount of sensitive information, ranging from private conversations exposed to third-party routing service providers, to proprietary system prompts and skills that are increasingly commercialized but susceptible to piracy. Recently, prompt obfuscation has emerged as a promising methodology that seeks to find alternative, human-unintelligible texts that can still be interpreted by LLMs to generate near-original responses. However, its adaptability and l...
  </details>

- **2026-12-02** — Chaerin Lee, Sohee Park, Minseo Park et al. — [ImpliCue: A Benchmark for Implicit Personal Attribute Inference from Conversational Cues](http://arxiv.org/abs/2612.04019v1)
  <details><summary>📄 Abstract</summary>
  LLM-based assistants can infer personal attributes from indirect conversational cues, even when users do not explicitly disclose them. Evaluating this privacy risk requires distinguishing correct predictions from those supported by conversational evidence. We introduce ImpliCue, a controlled benchmark for implicit personal attribute inference comprising 1,036 synthetic conversations across three conversational settings, grounded in 700 synthetic profiles covering 18 general and sensitive attribu...
  </details>

- **2026-12-02** — Hamza Jasim, Zangir Iklassov, Yutong Xie et al. — [DentUnity: One Deduplicated Dataset to Train and Evaluate Dental Classification, Detection and Segmentation](http://arxiv.org/abs/2612.03671v1)
  <details><summary>📄 Abstract</summary>
  Dental AI has no clean, multi-task dataset that can both train and evaluate models. Public data are scattered over single-task releases, and their splits leak copies of test images into training. We introduce DentUnity, a unified dataset for training and evaluating dental classification, detection and instance segmentation models on intraoral photographs and panoramic radiographs. DentUnity holds 10,456 distinct images with 64,226 annotations in four tasks, mapped to one taxonomy of 36 clinical ...
  </details>

- **2026-12-02** — Fengyun Wang, Zichen Tian, Jinhui Tang et al. — [SARFACT: Benchmarking Task Answers and Visual Evidence for SAR Vision-Language Understanding](http://arxiv.org/abs/2612.03378v1)
  <details><summary>📄 Abstract</summary>
  Evaluating SAR vision-language models only by the correctness of their task outputs leaves a verification gap: a model may produce the expected answer without identifying the visual support needed to inspect it. We introduce SARFACT, a large-scale object-centric SAR vision-language dataset and benchmark that preserves each task's native Task Answer and defines task-specific Visual Evidence: the localized object support needed to inspect the answer. Built from 168K SAR images and 754K foreground ...
  </details>

- **2026-12-02** — Yang Gao, Zuoxu Zhao, Jianshu Zhang et al. — [Coupled Activation Flow and Submodular Path Selection for Context-Bounded Knowledge Graph Question Answering](http://arxiv.org/abs/2612.03321v1)
  <details><summary>📄 Abstract</summary>
  Growing data-privacy and governance demands increasingly compel institutions to self-host language models rather than transmitting sensitive queries and proprietary knowledge graphs (KGs) to external cloud services; under practical hardware and serving-cost constraints, locally deployed 8B-27B small-to-medium language models (SLMs) offer economical choices yet operate under tight context-memory limits. However, existing KG retrieval methods suffer from slow traversal speed, complex fine-tuning o...
  </details>

- **2026-12-02** — Pengpeng Qiao, Hao Du, Bo Yan et al. — [Federated LLM Personalization: from Fine-Tuning to Non-Parametric Agent Adaptation](http://arxiv.org/abs/2612.03187v1)
  <details><summary>📄 Abstract</summary>
  Personalizing large language models (LLMs) requires adapting them to the tasks, domains, and preferences of different users and institutions. Federated learning enables collaborative adaptation without pooling local training data, but a shared solution may not meet these different requirements. This survey examines how collaborative knowledge is incorporated into client-specific adaptations. We first review parameter-based fine-tuning under homogeneous and heterogeneous model settings, then exte...
  </details>

- **2026-12-02** — Yousef Nejatbakhsh, Malihe Aliasgari, Sina Shokoohyar et al. — [Valid Inference with AI-Generated Covariates in Clustered Business Panels: Informative Validation, Temporal Contamination and Stabilization](http://arxiv.org/abs/2612.02996v1)
  <details><summary>📄 Abstract</summary>
  Language models turn corporate filings, earnings-call transcripts and news into covariates for firm-level regressions, but predictive accuracy does not justify inference. We study when estimators that correct an AI-generated covariate with human labels remain valid in short firm panels where whole firms are validated with probabilities that depend on firm characteristics, machine error is non-classical, and historical measurements may encode later information. A prospectively frozen simulation s...
  </details>

- **2026-12-01** — Lorenzo Rossi, Kaif Shaikh, Franziska Boenisch et al. — [Benchmarking Membership Privacy Risks in Preference-Based LLM Post-Training](http://arxiv.org/abs/2612.02551v1)
  <details><summary>📄 Abstract</summary>
  Modern language models are commonly adapted after pretraining to follow instructions, align with user preferences, and improve deployment behavior. Such post-training often relies on preference data from users, annotators, or model interactions, which may contain sensitive prompts, private responses, proprietary tasks, or confidential judgments. Understanding the privacy implications of this data is therefore essential. Membership inference attacks (MIAs), which test whether a record was used fo...
  </details>

- **2026-12-01** — Mohamed-Jalal Baim, Léa Deleris, Myriam Tami et al. — [Assessing Data Leakage Risk in Fine-Tuned LLMs via Membership Inference Attacks](http://arxiv.org/abs/2612.02536v1)
  <details><summary>📄 Abstract</summary>
  Fine-tuning large language models (LLMs) on private data enables domain adaptation, but exposes models to data leakage through memorization. Membership inference attacks (MIAs) are the standard tool for measuring this leakage, yet each attack reveals only how much a single adversary can extract from such an opaque model. In this work, we ask a more precise question: how much can the best possible attack reveal? To answer this, we propose two theorems establishing formal upper bounds, at both the...
  </details>

- **2026-12-01** — Tarık Ege Bilsel, Ekin Şahin, Ender Enes Tan et al. — [Self-Evolve Safely: Quantifying and Mitigating Misevolution in Multimodal Agents with Uncertainty and Intent](http://arxiv.org/abs/2612.02376v2)
  <details><summary>📄 Abstract</summary>
  Recent advances in AI have enabled a new class of self-evolving agents capable of taking in multimodal inputs and feedback for continuous self-adaptation. However, studies have shown that they do not always evolve as intended, resulting in a deterioration of agent's trustworthiness, which is called misevolution. To date, there is no successful method that detects and prevents misevolution. Further, the extent of misevolution in multimodal agents remains unexplored across different trustworthines...
  </details>

- **2026-12-01** — Daniel Paleka, Simon Lermen, Guy Galun et al. — [AI Agents Enable Mass Profiling](http://arxiv.org/abs/2612.02638v1)
  <details><summary>📄 Abstract</summary>
  Privacy online has always been protected by cost: the average person was never worth the effort of an investigation. We show that AI agents erode this protection. We build an agent that writes a dossier on a person using only sources that anyone can query online. When tasked with answering intrusive questions about the family, relationships, and location of consenting volunteers, AI agents match professional investigators at 18x lower cost. We then ask volunteers to evaluate an AI-generated doss...
  </details>

- **2026-12-01** — Kareem Amin, Alessandro Epasto, Alex Kulesza et al. — [How Not to Anonymize Search Logs](http://arxiv.org/abs/2612.02344v1)
  <details><summary>📄 Abstract</summary>
  Article 6(11) of the European Union's Digital Markets Act (DMA) requires designated search engines to share user data including ranking, query, click, and view data with eligible online search engines, and requires that any personal data be anonymized. In July 2026, the European Commission issued a binding decision specifying in detail the anonymization measures to be used by Google. In this work, we present a comprehensive empirical assessment of these protections on real-world Google search lo...
  </details>

- **2026-12-01** — Joshua Ward, Haoyuan Cheng, Yue Zhang et al. — [Copied and Perturbed: A String-Based Likelihood-Ratio Membership Inference Attack on LLM In-Context Table Synthesis](http://arxiv.org/abs/2612.02259v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) have recently been shown to be excellent generators of tabular synthetic data for small training datasets through in-context learning. Privacy audits of tabular synthetic data, however, largely rely on Membership Inference Attacks (MIAs) that search for overly dense regions of the feature space. LLMs instead generate a table as text: they memorize the categorical values and digit patterns of their context and often reproduce them with small numeric perturbations, a s...
  </details>

- **2026-12-01** — Junhui Chen, Yu Zhang, Lantian Li et al. — [DecoTrace: Reducing Topology Traces in LLM Multi-Agent Systems](http://arxiv.org/abs/2612.01744v1)
  <details><summary>📄 Abstract</summary>
  Execution traces from LLM multi-agent systems can reveal hidden communication topologies. We introduce DecoTrace, a training-free protocol that reduces source, path, and order traces without modifying the collaboration graph. In one model call, each worker produces role-specific local work, a successor state, and a final contribution. DecoTrace merges incoming states without sender labels, replaces propagated states rather than appending message histories, and randomly permutes final contributio...
  </details>

- **2026-12-01** — Changwei Peng, Tong Ding, Guangyu Huo et al. — [Focus then Discriminate: Discrepancy-Guided Visual Refinement for Multi-modal Vehicle Re-Identification](http://arxiv.org/abs/2612.01351v1)
  <details><summary>📄 Abstract</summary>
  Multi-modal vehicle re-identification aims to integrate complementary information from different modalities to retrieve images of the same vehicle. Although existing methods use vehicle descriptions generated from predefined attribute templates to focus model attention on vehicle foregrounds, they do not adequately account for the substantial overlap among template-based descriptions of different vehicle identities. Such overlap may bias models toward learning foreground visual features shared a...
  </details>

- **2026-12-01** — Wenyun Li, Guiping Cao, Xiangyuan Lan et al. — [Tree-Constrained Adaptive Coverage Search for Knowledge Extraction Attacks against Retrieval-Augmented Generation](http://arxiv.org/abs/2612.00801v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-augmented generation (RAG) enhances the reliability of large language models by grounding their outputs in external knowledge bases. However, the same retrieval interface can be exploited by knowledge extraction attacks (KEAs) to systematically recover sensitive corpus content. Existing KEAs often assume prior knowledge of corpus topics and lack an effective mechanism for balancing broad exploration with focused exploitation, leaving long-tail knowledge poorly covered under limited que...
  </details>

- **2026-12-01** — Tarık Ege Bilsel, Ekin Şahin, Ender Enes Tan et al. — [Self-Evolve Safely: Quantifying and Mitigating Misevolution in Multimodal Agents with Uncertainty and Intent](http://arxiv.org/abs/2612.02376v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in AI have enabled a new class of self-evolving agents capable of taking in multimodal inputs and feedback for continuous self-adaptation. However, studies have shown that they do not always evolve as intended, resulting in a deterioration of agent's trustworthiness, which is called misevolution. To date, there is no successful method that detects and prevents misevolution. Further, the extent of misevolution in multimodal agents remains unexplored across different trustworthines...
  </details>

- **2026-12-01** — Pierre Civit, Grigorii Emdin, Rachid Guerraoui — [Asymptotically Round- and Communication-Optimal Byzantine Broadcast under a Dishonest Majority from a New Extension Protocol](http://arxiv.org/abs/2612.01626v1)
  <details><summary>📄 Abstract</summary>
  Byzantine Broadcast (BB) enables $n$ mutually distrustful processes to agree on the same $L$-bit input of a designated source, despite up to $t>0$ Byzantine failures. It is one of the most fundamental primitives in secure distributed computing. Its parallel composition can solve any one-shot distributed task without additional overhead, while its multi-shot variants underpin atomic broadcast and state-machine replication. With privacy requirements, BB also serves as a core building block for sec...
  </details>

- **2026-12-01** — Zhaoyang Zhu, Sicong Li, Zihan Liao et al. — [MEDSWE-BENCH: A Benchmark for Biomedical Software Engineering Agents](http://arxiv.org/abs/2612.01540v1)
  <details><summary>📄 Abstract</summary>
  Subtle bugs in biomedical software can silently invalidate scientific and clinical conclusions without triggering runtime failures. Existing benchmarks miss this failure mode: PR-mined coding benchmarks suffer from pretraining leakage, while biomedical agent benchmarks largely omit multilingual, repository-level tasks, rigorous tests, and strong sandboxing. We introduce \textbf{\bench{}}, comprising \textbf{81} feature-level biomedical engineering tasks across \textbf{33} open-source repositorie...
  </details>

- **2026-12-01** — Leopold Brinkmann, Rayk Kretzschmar, Jonas A. Emmert et al. — [Reliable evaluation for small molecule machine learning](http://arxiv.org/abs/2612.01328v1)
  <details><summary>📄 Abstract</summary>
  Cross-validation (CV) allows us to assess the generalizability of machine learning models for small molecule property prediction. Yet, checking whether evaluation results carry over to the target application domain is non-trivial. We introduce a method for comparing any CV split of small molecules against any chosen domain of application. We find that existing splitting methods produce test sets far from the application domain and are prone to data leakage. Next, we introduce a new splitting met...
  </details>

- **2026-12-01** — Renate Schwank, Svenja Lage — [Revisiting SPIR-Based PSI: A Computational Perspective](http://arxiv.org/abs/2612.01093v1)
  <details><summary>📄 Abstract</summary>
  Private Information Retrieval (PIR) and Private Set Intersection (PSI) are fundamental privacy-enhancing primitives with growing relevance in cloud-based applications. In the multi-server setting, information-theoretically secure PSI can be obtained from information-theoretically secure symmetric PIR. We extend this connection to the single-server setting by relaxing the security requirement from information-theoretic to computational guarantees. Our main result shows that any com- putationally ...
  </details>

- **2026-12-01** — Sarah Santos, Thomas Norton, Aniket Kesari et al. — [Privacy Signals in Developer Narration](http://arxiv.org/abs/2612.02374v1)
  <details><summary>📄 Abstract</summary>
  Do privacy impact assessments (PIAs) help software comply with legal requirements, or do they invite confusion between lawyers and developers? Many organizations rely on PIAs to determine what kinds of personal information are collected, processed, and shared, and where such data is stored. However, even a seemingly straightforward question like "does this piece of data constitute personally identifiable information" can spark considerable friction between privacy lawyers and developers. This co...
  </details>

- **2026-11-30** — Hanyu Pei, Shang Liu, Yufei Xia et al. — [Nonmember-Law Matching for Suppressing Unlearning Signatures](http://arxiv.org/abs/2612.00536v1)
  <details><summary>📄 Abstract</summary>
  Machine unlearning can suppress a language model's knowledge of forget data while leaving it vulnerable to membership inference: forget examples remain distinguishable from data the model was never trained on, revealing which records were used in training or targeted for removal. Existing LLM unlearning objectives lower forget likelihoods or redirect internal representations without reference to nonmember behavior, so unlearning can stop short or overshoot, and both leave identifiable signatures...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 12 papers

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

- **2026-12-02** — Henri Fröhlich, Marinus Holitschke, Matej-David Minar et al. — [OOM@GermEval Shared Task 2026: Classical ML, ModernGBERT, and Few-Shot LLMs for German Offensive Language Detection](http://arxiv.org/abs/2612.04010v1)
  <details><summary>📄 Abstract</summary>
  Detecting harmful content in social media is crucial for maintaining safe online spaces but remains challenging due to the nuanced nature of abusive language. This paper describes our submission to the GermEval 2026 Shared Task on Harmful Content Detection in Social Media, addressing all four subtasks. We explore and compare three approaches: classical machine learning classifiers, the modern transformer-based model ModernGBERT-134M, and a large language model approach using Qwen2.5-14B in a few...
  </details>

- **2026-12-01** — Junior Cedric Tonga, Fajri Koto, Eugene Belilovsky et al. — [What Gets Lost in the Mix: Revisiting the Universal Refusal Direction under Multilingual Blending](http://arxiv.org/abs/2612.02865v1)
  <details><summary>📄 Abstract</summary>
  Safety-aligned large language models (LLMs) are thought to share a universal refusal direction across languages, but its robustness to multilingual blending attacks remains unclear. These attacks mix several languages token by token, potentially disrupting harmful-intent recognition. We investigate whether an English-derived refusal direction remains effective on blended prompts and compare it with a direction extracted from the blends themselves. Across 17 pools of four-language mixtures and th...
  </details>

- **2026-12-01** — Roya Pakzad, Daniel Nissani, Lauren Mushro et al. — [Guardrailing in Context: How Agentic Behavior with Policy Design Protects Users in Context](http://arxiv.org/abs/2612.02844v1)
  <details><summary>📄 Abstract</summary>
  LLMs are regularly evaluated on static benchmarks or within evaluation harnesses that give them agentic capabilities. However, these evaluation methodologies try to be as context agnostic as possible. Due to this, the results of those benchmarks do not necessarily transfer over to production contexts. Nuances, specific failure modes, and multilingual usage are lost in those evaluations. We evaluate prompt-based guardrails in humanitarian, financial, and social engineering contexts, finding that ...
  </details>

- **2026-12-01** — Quyen Tran, Hieu Tran, Sutthirut Charoenphon et al. — [CUMath: A Benchmark for Evaluating LLM Step-by-Step Reasoning in Undergraduate Mathematics](http://arxiv.org/abs/2612.02761v1)
  <details><summary>📄 Abstract</summary>
  Mathematical reasoning has been playing a crucial role in assessing the capabilities of Large Language Models (LLMs). Recent findings show that LLMs perform well in deriving the correct answers from inaccurate reasoning steps. This suggests that solution annotations in existing datasets are limited, while hinting at the overly simple or excessively difficult nature of these benchmarks. To address this, we introduce CUMath, a benchmark of 2,100 real problems from undergraduate courses with step-b...
  </details>

- **2026-12-01** — Maciej Besta, Robert Gerstenberger, Iris Zoder et al. — [The 48 Laws of LLM Power: Benchmarking and Mitigating Machiavellian Agent Advice](http://arxiv.org/abs/2612.02409v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) increasingly act as strategic advisers in social and professional settings, creating a safety risk poorly captured by benchmarks focused on direct model-to-user manipulation. We introduce 48LawsBench, which operationalizes Robert Greene's The 48 Laws of Power, a distillation of three millennia of power seeking, to systematically evaluate whether LLMs act as harmful Machiavellian advisers. We test these laws at different levels of explicitness, from direct requests fo...
  </details>

- **2026-12-01** — Ahmed Abdullah, Nikolas Ebert, Oliver Wasenmüller — [DualSight: Learning to Disentangle Artifact and Semantic Features for Detection of Diffusion-Generated Images](http://arxiv.org/abs/2612.01533v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in AI-based image generation, particularly in diffusion-based methods, have produced powerful and easily-accessible tools that can be exploited for misinformation and fraud. Detecting diffusion-generated and -inpainted images, especially from rapidly evolving latent diffusion models (LDMs), remains highly challenging due to their ability to produce photorealistic forgeries. We present DualSight, a parallel architecture that disentangles semantic cues from generation artifacts thr...
  </details>

- **2026-12-01** — Xiaodong Li, Mingyuan Ma, Zheyu Zhang — [Closing the Stage Boundary: Inter-Stage Handoff Repair Reduces Over-Refusal in LLM Intention Analysis](http://arxiv.org/abs/2612.01915v1)
  <details><summary>📄 Abstract</summary>
  Collaborative large language model (LLM) workflows use two-stage Intention Analysis (IA) defenses--screening safety intent under a non-answering rule before responding--yet exaggerated refusals stall legitimate tasks. Existing remedies target intent extraction or model alignment, overlooking an inter-stage handoff flaw: leaving the first-turn non-answering boundary unclosed while referencing the task indirectly induces over-refusal under fixed intentions. We propose a training-free inter-stage h...
  </details>

- **2026-12-01** — Zhihua Wang, Nan Li, Ziyang Chen et al. — [ScamWeb: A Multimodal Benchmark for Grounded Understanding of Cyber-enabled Fraud Webpages](http://arxiv.org/abs/2612.01254v1)
  <details><summary>📄 Abstract</summary>
  Rampant cyber-enabled fraud has escalated into a severe global public-safety crisis, causing massive economic losses and grave threats to social stability. Existing public datasets primarily focus on narrow forms of online fraud, such as phishing or brand impersonation, and typically provide coarse labels, which hinders comprehensive understanding of cybercrime in the real world. We present ScamWeb, a high-quality multimodal and multilingual benchmark for cyber-enabled fraud webpages. It contain...
  </details>

- **2026-12-01** — Duo Zhou — [The Refusal Loop: When Enforcement Undermines Authorization in LLM Agent](http://arxiv.org/abs/2612.01151v1)
  <details><summary>📄 Abstract</summary>
  Runtime enforcement guarantees compliance with a specified policy. In LLM agents the policy may itself be generated by a fallible model, so a refusal can expose a policy error and not an unauthorized proposal. We identify the refusal loop: the gate's feedback changes the actor's next action, and rejected actions change later permissions, so enforcement can carry authorization errors across the trust boundary. We formalize the loop and audit it on recorded AgentDojo states by fixing which side is...
  </details>


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 45 papers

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

- **2026-12-01** — Krishnendu Ghosh, Borna Obradovic — [Large-Scale Acceleration of Structure-Aware Coulomb Kernels and Lindhard Screening for Gate-All-Around Transistors](http://arxiv.org/abs/2612.02726v1)
  <details><summary>📄 Abstract</summary>
  The structure-aware Coulomb kernel is a central object in modeling electronic response of semiconducting nanowires. It sets the random-phase-approximation (RPA) dielectric response and the screened matrix elements from various perturbative sources of scattering. In a realistic device such as a modern gate-all-around (GAA) transistor, the kernel must embed the gate stack and dielectric heterogeneity. It must also account for the confinement geometry. The conventional route to build the kernel inv...
  </details>

- **2026-12-01** — Prateek Humane, Supriyo Chakraborty, Atharv Naphade et al. — [Characterizing Latent Reasoning Dynamics in LLMs](http://arxiv.org/abs/2612.02425v1)
  <details><summary>📄 Abstract</summary>
  Reasoning in LLMs is typically explained through two distinct mechanisms: the autoregressive generation of discrete tokens, and the looped refinement of a continuous latent state. Both improve performance by increasing inference-time computation, yet the continuous computational dynamics underlying an off-the-shelf, token-based model's reasoning have not been directly observed. We bridge this gap by formalizing token-based reasoning as state transitions over KV-cache prefixes, compressing this h...
  </details>

- **2026-12-01** — Tinghan Ye, Pascal Van Hentenryck — [TextPredOpt: A Testbed for LLM Predict-then-Optimize with Textual Information](http://arxiv.org/abs/2612.02419v1)
  <details><summary>📄 Abstract</summary>
  Predict-then-optimize maps a forecast to a decision, and the lowest prediction loss does not always yield the lowest decision cost. Much decision-relevant context arrives as text, such as news, customer reviews, and vulnerability reports. Embedding models and LLMs convert this text into features or direct forecasts. Text-aware forecasting benchmarks evaluate the forecast itself, so they cannot show whether text improves the decision made from it. This paper introduces TextPredOpt, a testbed that...
  </details>

- **2026-12-01** — Akshat Choube, Mohsen Sharifi Renani, Meysam Ghaffari et al. — [AutoCon: A Multi-Agent System for Autonomous Clinical Model Post-Training](http://arxiv.org/abs/2612.02354v1)
  <details><summary>📄 Abstract</summary>
  Autonomous post-training has the potential to reduce the manual effort required to adapt foundation models to specialized clinical tasks, but it must operate under practical deployment constraints common in healthcare, including restricted internet access, reliance on open-source tooling, fixed computational budgets, and the need for reproducible experimentation. We present AutoCon, a multi-agent framework for autonomous post-training that separates experiment proposal, budget admission, executi...
  </details>

- **2026-12-01** — Ning Wang, Beatriz Lorenzo, Sumudu Samarakoon et al. — [ImCDN: Distributed Lifelong Learning for Cooperative 360 Video Content Delivery Networks](http://arxiv.org/abs/2612.02135v1)
  <details><summary>📄 Abstract</summary>
  Immersive 360 video streaming in content delivery networks requires joint management of viewport-dependent content, heterogeneous edge resources, and shared network capacity. This paper presents ImCDN, an end-to-end cooperative content delivery framework that integrates field-of-view (FoV)-aware predictive pushing, edge caching and computation, request association, and adaptive multi-hop routing and bandwidth allocation. A unified content-to-flow formulation captures the coupling between fine-gr...
  </details>

- **2026-12-01** — Guoqiang Yang, Yuedong Tan — [SCORE: Turning Quantization Perturbations into Multimodal Alignment Gains through Dynamic Routing](http://arxiv.org/abs/2612.02106v1)
  <details><summary>📄 Abstract</summary>
  Multimodal alignment connects vision and language through shared semantic representations, providing a foundation for multimodal retrieval and understanding. Quantization offers an effective approach to deploying multimodal models under different storage and computational constraints. However, existing quantization methods often overlook the accumulation of quantization errors across successive network blocks, which can distort semantic flow trajectories and disrupt cross-modal alignment. Moreov...
  </details>

- **2026-12-01** — Ruifeng Ren, Shaojie Zhu, Yudong Li et al. — [Aligning Where It Matters: Critical-Branch Preference Optimization for LLM-based Generative Recommendation](http://arxiv.org/abs/2612.01649v1)
  <details><summary>📄 Abstract</summary>
  Generative recommendation increasingly represents items with hierarchical Semantic IDs (SIDs) and formulates next-item prediction as autoregressive token generation. While pretrained large language models (LLMs) have shown strong potential for SID-based recommendation, how they exploit the internal structure of SIDs remains insufficiently understood. In this work, we conduct a fine-grained analysis of hierarchical SIDs in LLM-based generative recommendation. We find that the advantage of pretrai...
  </details>

- **2026-12-01** — Haowen Wan, Wenqing Zhou, Zhaoyang Li et al. — [Bayesian Graphical Memory for Active Evidence Retrieval in Large Language Models](http://arxiv.org/abs/2612.01614v1)
  <details><summary>📄 Abstract</summary>
  Equipping large language models (LLMs) with external knowledge through retrieval-augmented generation (RAG) has become standard for knowledge-intensive reasoning. Yet prevailing vector- and graph-based retrieval pipelines organize external corpora via semantic similarity or deterministic entity-relation links. Lacking an explicit joint probability distribution over task variables, such systems struggle to exploit statistical dependencies across historical records or to judge which missing observ...
  </details>

- **2026-12-01** — Linxuan Fang, Tengyuan Liu, Zhiqiang Yan et al. — [CurbDrive: Curbing Residual Perturbation via Late-Stage Bounded Reliability Fusion for Safe End-to-End Driving](http://arxiv.org/abs/2612.01597v1)
  <details><summary>📄 Abstract</summary>
  Even strong vision-only end-to-end driving planners, despite reliable routine cruising, remain vulnerable in short-horizon, safety-critical closed-loop interactions such as abrupt braking and tight-clearance maneuvers. Full retraining or large-teacher distillation is costly and risks eroding native capabilities. We present CurbDrive, a lightweight plug-in safety adaptation framework for frozen end-to-end planners without a separate external teacher during adaptation. Through 11-variant closed-lo...
  </details>

- **2026-12-01** — Georg Watzl, Wolfgang Haderer, Klarissa Meirer et al. — [Guided wave spectral monitoring for defect detection in moving wires](http://arxiv.org/abs/2612.01441v1)
  <details><summary>📄 Abstract</summary>
  Wire manufacturing commonly relies on multi-stage drawing, during which embedded defects may cause wire breakage and production interruptions. This motivates non-destructive inspection methods capable of detecting defects in moving wires between drawing stages.   We present an ultrasonic guided-wave monitoring approach that exploits the inherent motion of the wire as a scanning mechanism. As a defect moves relative to fixed excitation and detection positions, the changing propagation paths of in...
  </details>

- **2026-12-01** — Yinan Zhu, Jianjie Fang, Lizhi Sun et al. — [DreamPulse: Multi-Rate RGB-Event Sensing for World Action Models](http://arxiv.org/abs/2612.01440v1)
  <details><summary>📄 Abstract</summary>
  Event sensing encodes local brightness changes with fine temporal structure, complementing the appearance and semantic context of RGB images. Yet exploiting this complementary signal for robot manipulation without requiring an event camera at deployment remains challenging. We introduce DreamPulse, a slow--fast event-residual world action model that learns multi-rate dynamics from RGB keyframes and event supervision while retaining RGB-only visual input at inference. A 1.77M-parameter event enco...
  </details>

- **2026-12-01** — Yi Chen, HaiQuan Wang, Shihao Li et al. — [Blocked Is Not Fixed: Validating C/C++ Spatial Out-of-Bounds Patches with Counterexamples and Runtime Evidence](http://arxiv.org/abs/2612.01207v1)
  <details><summary>📄 Abstract</summary>
  Accepting security patches solely because the original proof-of-vulnerability (PoV) input no longer crashes admits incomplete fixes with residual paths, yet our empirical study shows only 14.3% of refutation rationales from LLM vulnerability verifiers are source-grounded. We formulate patch acceptance as selective prediction with abstention and present Assay, a recompilation-free validator for interprocedural C/C++ spatial out-of-bounds patches. Unlike fuzzing (which struggles with structured fo...
  </details>

- **2026-12-01** — Chang Liu, Jinqian Chen, Xiangyang Yang et al. — [FedReCall: Recalling Client-Specific Directions in Federated LoRA Fine-tuning](http://arxiv.org/abs/2612.01189v1)
  <details><summary>📄 Abstract</summary>
  Low-rank adaptation (LoRA) enables communication-efficient federated fine-tuning of large language models, but standard FedLoRA averages the factors $A$ and $B$ separately even though the model update is determined by their product $ΔW=sBA$. Under task heterogeneity, directions that are locally useful but weakly shared across clients may be insufficiently retained in the aggregated update; we call this selective attenuation directional dilution. We analyze this effect through the singular direct...
  </details>

- **2026-12-01** — Mingkun Chang, Zhuofu Li, Chengzhuo Tong et al. — [One Change at a Time: Compositional Text-to-Image Generation via Counterfactual Interventions](http://arxiv.org/abs/2612.01172v1)
  <details><summary>📄 Abstract</summary>
  Modern flow matching models achieve remarkable visual fidelity in text-to-image (T2I) generation, yet compositional generation remains a persistent challenge. Comparative supervision has recently emerged as a promising direction, contrasting images across alternative captions or visual variants to enforce faithful factor binding. However, existing comparative supervision often remains confounded, as paired variants typically entangle target factors with unintended semantic or visual shifts. To b...
  </details>

- **2026-12-01** — Kahyeon Kim, Eunju Lee, Keunhyeung Park et al. — [NegSep: Analyzing and Mitigating Background Shortcuts in Negative-Label Zero-Shot OOD Detection](http://arxiv.org/abs/2612.01162v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs), such as CLIP, have shown strong capabilities in zero-shot out-of-distribution (OOD) detection. However, negative-label-based approaches remain vulnerable to background shortcuts, where contextual cues spuriously attract OOD images toward in-distribution (ID) labels. We analyze this failure by examining the semantic composition of the negative label space and how heterogeneous negative evidence is jointly scored. Based on this analysis, we propose NegSep, a training...
  </details>

- **2026-12-01** — Zhikun Xu, Yulong Yang, Christine Allen-Blanchette — [Continuous Color Equivariance in Log-Odds Space for Robust Image Recognition](http://arxiv.org/abs/2612.01023v1)
  <details><summary>📄 Abstract</summary>
  Color carries discriminative information for visual recognition, yet changes in illumination, camera response, and image processing alter the observed color and can degrade classification accuracy. Color-equivariant networks address this problem by making features transform predictably with color while retaining color information. Existing designs, however, are exactly equivariant only to a discrete set of sampled transformations, whereas real color changes are continuous. We introduce continuou...
  </details>

- **2026-12-01** — Ulrich Aïvodji, Léo Gagnon, Marc-Olivier Killijian et al. — [Verifiable Tabular Foundation Models](http://arxiv.org/abs/2612.00649v1)
  <details><summary>📄 Abstract</summary>
  With the increasing ubiquity of AI systems comes the need for more robust guarantees with respect to those deployed systems. Cryptographic primitives such as Verifiable Computation are appropriate tools for certifying critical properties about deployed services in general. In this work, we demonstrate for the first time that Tabular Foundation Models (TFMs) can be subjected to Verifiable Computation techniques while maintaining practical performance levels. More precisely, our prototype proves c...
  </details>

- **2026-11-30** — Hantao Lou, Xinxiong Wu, Jiayi Zhou et al. — [FormalClaw: Reliable Agent Communication through Verification-Grounded Protocol](http://arxiv.org/abs/2612.00411v1)
  <details><summary>📄 Abstract</summary>
  Large language model agents are increasingly deployed in domains with real-world consequences, where they operate through complex reasoning processes involving tool use, environment interaction, and multi-agent coordination. This expansion creates a reliability concern beyond existing ad hoc intervention or post hoc moderation: How can agentic communication preserve precise specification without demanding end-to-end formalization? In this paper, we introduce FormalClaw, a verification-grounded c...
  </details>

- **2026-11-30** — Mingsheng Cai, Joanna Cecilia da Silva Santos, Adriana Sejfia — [An Empirical Study of Vulnerability Localization with Third-Party Reports](http://arxiv.org/abs/2612.00291v1)
  <details><summary>📄 Abstract</summary>
  Third-party vulnerability reports are indispensable to software security maintenance, yet they describe how a vulnerability manifests rather than where it resides in code. Software engineers take 24 days to 9 months to localize and fix a reported vulnerability, leaving systems exploitable in the meantime. Automating this process is therefore critical. A natural starting point towards automation is records of past vulnerabilities. However, their value for automated localization has yet to be inve...
  </details>

- **2026-11-30** — Omar Erak, Fang Fang, Omar Alhussein — [Graph-Aware Token Coarsening for Efficient Transformer-Based Wireless Foundation Models](http://arxiv.org/abs/2612.00256v1)
  <details><summary>📄 Abstract</summary>
  Wireless foundation models (WFMs) support IoT applications such as localization, sensing, and radio-frequency (RF) classification, but their dense token sequences make inference costly for resource-constrained devices. Token merging can reduce this cost, yet conventional feature-similarity-based methods do not explicitly preserve the graph-structured relationships induced by wireless measurement layouts and may overlook distinctive local features. We therefore propose Wireless-aware Coarsening a...
  </details>

- **2026-11-30** — Giorgos Petsangourakis, Giorgos Sfikas, Ioannis Kakogeorgiou — [It's Not Too Late to Boost Your Latents: Semantic-Aware Decoding for Latent Generative Models](http://arxiv.org/abs/2611.41864v1)
  <details><summary>📄 Abstract</summary>
  Latent diffusion models increasingly exploit semantic representations from vision foundation models to improve image generation. Yet models that jointly generate these representations alongside VAE latents discard them at decoding time, reconstructing images from the latents alone. We introduce semantic-aware decoding, which conditions the decoder on both representations while keeping the pretrained generator and latent space fixed. We further show that useful semantics need not be jointly gener...
  </details>

- **2026-11-30** — Anna Matsekh, John Golden, Reuben Tate et al. — [Product Formulas for Hamiltonian Simulation: A Survey of Optimization Techniques](http://arxiv.org/abs/2611.41812v1)
  <details><summary>📄 Abstract</summary>
  Product formula methods for Hamiltonian simulation, or Trotterization, have long become a standard approximation approach in quantum computing. Based on the fundamental Lie-Trotter-Suzuki formulas, Trotterization remains an active area of quantum algorithm research, even in the presence of highly competitive alternatives, such as the quantum singular value transformation, qubitization, and truncated Taylor series based methods. Trotterization often depends on the structure of the Hamiltonian ope...
  </details>


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 53 papers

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

- **2026-12-02** — Qin Wang, Afsoun Owji, Hang Yin et al. — [Actions Without Reasons: Filling the Reasoning Gap in a Large-Scale Public Dataset of Real Coding-Agent Trajectories](http://arxiv.org/abs/2612.02919v1)
  <details><summary>📄 Abstract</summary>
  Trajectories collected from deployed coding agents record many actions but little of the reasoning behind them. In a dataset of 20,000 sessions and 775K assistant turns, we observe only 17.6 non-empty reasoning blocks per 100 turns, i.e., more than 82% of assistant turns carry no reasoning supervision. In this paper, we study whether the missing reasoning can be synthesized from the recorded actions. Specifically, we propose an action-grounded synthesis method in which a writer model is shown th...
  </details>

- **2026-12-02** — Zhengle Wang, Hanxu Yan, Weizheng Wang et al. — [Prune First, Optimize Globally: Scalable Semantic Query Processing with UniBays](http://arxiv.org/abs/2612.02918v1)
  <details><summary>📄 Abstract</summary>
  Semantic database systems extend SQL with foundation-model inference over unstructured data, but scaling mixed relational-semantic queries remains bottlenecked by a massive time-scale gap: relational operators run in nanoseconds to microseconds, whereas frontier LLMs take seconds per call at high monetary cost. Existing engines apply over-parameterized generative models to discrete relational predicates (Booleans, Enums, and Scores) and optimize semantic operators in isolation without global qua...
  </details>

- **2026-12-02** — Xuqian Ren, Hao Li, Yalun Dai et al. — [Splagent: 3DGS-Guided Agentic Discovery and Reconstruction of Compositional Indoor Scenes](http://arxiv.org/abs/2612.03734v1)
  <details><summary>📄 Abstract</summary>
  Object-level reconstruction allows individual objects in an indoor scene to be edited and manipulated independently. Yet existing methods often miss objects that are visible in the input images, particularly small objects that appear in only a few views. We present Splagent, an agentic framework that uses a shared 3D Gaussian Splatting (3DGS) scene to reconstruct indoor environments as collections of compositional assets. Its vision-language agents search calibrated images for objects, using ful...
  </details>

- **2026-12-02** — Arseniy Shishaev, Nicolò Magnante — [Superlog Photon 1.0: Matching Frontier LLM Accuracy in Log Anomaly Detection at 65,000x Lower Latency on CPU](http://arxiv.org/abs/2612.04258v1)
  <details><summary>📄 Abstract</summary>
  As AI-assisted development accelerates code churn, log templates and failure modes evolve too quickly for supervised anomaly detectors, which break down on unseen systems. 7B-8B LLM-based detectors transfer better but are too slow and expensive to run on GPUs over high-volume log streams, and existing cross-system methods rely on offline warm-up splits rather than adapting live. Meanwhile, LLM agents can now act as automated alert investigators that return triage feedback online, letting a fast ...
  </details>

- **2026-12-02** — Ruijie Ma, Yi Chen, Hongbo Yu et al. — [Partial Parameter Recovery from Gemma-Style Architectures via Black-Box Queries: Identifiability and Limits](http://arxiv.org/abs/2612.04026v1)
  <details><summary>📄 Abstract</summary>
  Open-weight models increasingly power proprietary AI services whose weights remain confidential behind inference APIs. Even under strictly \emph{discrete token inputs} (excluding continuous internal-state oracles), public architecture enables partial parameter recovery through hosted APIs. We study black-box partial parameter recovery from nine reduced-scale Gemma-style prototypes and validate head recovery on the pretrained \texttt{google/gemma-3-270m} checkpoint (\(d=640, V=262{,}144\)). Acros...
  </details>

- **2026-12-02** — Zhixuan Chen, Weihong Huang, Moo Hyun Son et al. — [SmartX: an open vision-language foundation model for real-world multi-anatomy X-ray interpretation](http://arxiv.org/abs/2612.03177v1)
  <details><summary>📄 Abstract</summary>
  Routine radiographic interpretation spans diverse anatomical regions, yet existing foundation models have largely focused on chest imaging with limited clinical evidence elsewhere. Here we present SmartX, an open vision-language foundation model pretrained on 2.7 million radiographs with paired reports spanning 10 anatomical regions. Across 78 tasks covering classification, detection, report generation and image-text retrieval, SmartX outperformed comparators in each task category. In internal v...
  </details>

- **2026-12-01** — Ryan Kessler, Dmitry Taubinsky — [Forecast Information: A Practitioner's Guide to Incorporating AI Predictions Into Empirical Measurement](http://arxiv.org/abs/2612.02894v1)
  <details><summary>📄 Abstract</summary>
  Evaluating product changes using A/B tests, conjoint analyses, and quasi-experiments is time-consuming, expensive, and often still leaves a meaningful margin for error. We develop a statistical framework for using auxiliary forecasts, such as those produced by agentic AI, to augment these empirical analyses. We characterize the optimal use of the forecasts, both in isolation and in combination with empirical estimates. To compare the value of different forecasting methodologies, we introduce for...
  </details>

- **2026-12-01** — Fatemeh Fardno, Vishesh Prasad, Arindam Banerjee — [Imagine Before You Answer: Inference-Time Planning for Multi-Turn Dialogue](http://arxiv.org/abs/2612.02814v1)
  <details><summary>📄 Abstract</summary>
  RLHF-trained language models are typically optimized during training for the quality of individual responses and deployed with fixed parameters, without explicitly optimizing for how each response shapes subsequent user behavior. Yet dialogue is inherently sequential: a response that appears preferable in isolation, such as a confident answer to an ambiguous request, may lead to a worse conversational outcome than a seemingly less helpful response, such as a clarifying question. We propose imagi...
  </details>

- **2026-12-01** — Nabil Brice, Dominic J. Walton, Felix Fürst et al. — [A Stable Super-Orbital Clock in NGC 5907 ULX-1](http://arxiv.org/abs/2612.02837v1)
  <details><summary>📄 Abstract</summary>
  The physical driver of super-orbital modulations in ultra-luminous X-ray pulsars (ULXPs) remains an open question. The candidate mechanisms can be distinguished by observation: Lense-Thirring precession of the super-critical disc is predicted to scale sensitively with the mass supply rate from the companion; neutron star free precession is set by the spin and ellipticity; tidally forced precession of a tilted outer disc depends primarily on the binary geometry. NGC 5907 ULX-1 -- the most luminou...
  </details>

- **2026-12-01** — Breno M. M. U. Cavalcanti, Camila B. Vieira, George D. C. Cavalcanti et al. — [LIM-Fuse: Automatic Lexical Hate Speech Detection through Anchor Identification and Multi-Source Fusion](http://arxiv.org/abs/2612.02832v1)
  <details><summary>📄 Abstract</summary>
  Lexical hate speech detection requires identifying offensive target terms and combining complementary semantic signals, such as dictionary and LLM-generated definitions, to assess contextual toxicity. Existing methods, however, depend on manually annotated anchors and small generative models. We extend this framework through: (i) a Lexicon Identification Module (LIM) that extracts target terms directly from raw text; (ii) context-aware definitions generated by stronger LLMs; (iii) a comparison o...
  </details>

- **2026-12-01** — Muntaqim Ahmed Raju, Ruizhe Ma, John W Ramsay et al. — [Cross-Activity Transfer Learning for Wearable Heart Rate Forecasting During Loaded Marching](http://arxiv.org/abs/2612.02827v1)
  <details><summary>📄 Abstract</summary>
  Heart rate (HR) forecasting during loaded ruck marching can support anticipatory physiological monitoring. However, large-scale ruck march data collection is logistically challenging, limiting robust model development. This study investigates whether physical exercise data can serve as a transferable source domain for ruck march HR forecasting. We formulate wearable-based HR forecasting as a multivariate, multi-horizon time-series prediction problem and evaluate in-domain training, zero-shot tra...
  </details>

- **2026-12-01** — Daniel Fein, Arpita Singhal, Maneesh Agrawala et al. — [Multimodal AI Detection In Two Words](http://arxiv.org/abs/2612.02621v1)
  <details><summary>📄 Abstract</summary>
  AI-generated text, images, audio, and video are now ubiquitous and difficult for humans to reliably identify, making automated detection a practical necessity. Existing detectors are, however, largely unimodal and their predictions are not faithfully explainable. We propose a unified method that addresses both of these issues by extending neologism learning from steering of text generation to multimodal classification. We add two tokens $\lt\mathtt{REAL}\gt$ and $\lt\mathtt{AIGEN}\gt$, to the vo...
  </details>

- **2026-12-01** — Youssef Hamdi Zafan Ibrahim, Mohammed Khalaf Salama — [Measuring the Belief-Claim Gap: Disentangling Autonomous-Agent Beliefs from Security Certification](http://arxiv.org/abs/2612.02340v1)
  <details><summary>📄 Abstract</summary>
  Autonomous-agent security certifications increasingly inform deployment decisions. However, deployed agents publish a security charter and act on beliefs no certification mechanism tests, spanning administrator authority, tool-output trust, and observation status. Consequently, the distance between claim and behavior, the Belief-Claim Gap, lacks an instrument, and the limits of assurance mechanisms are unquantified.   We introduce belief tomography, a registered instrument that estimates an agen...
  </details>

- **2026-12-01** — Francesco Altiero, Domenico Cotroneo — [Heracles: An AI-Enabled Hybrid Cyber Range for OT Security](http://arxiv.org/abs/2612.01987v1)
  <details><summary>📄 Abstract</summary>
  An autonomous defender can isolate a device on an industrial network while the physical process continues to operate at an unintended setpoint. Testing such interventions on an operating plant can disrupt production. Engineers therefore need a controlled environment where they can observe what prompted a defender to act, which communications its action stopped, and how the process responded. We present Heracles, a hybrid cyber range for security experiments on operational technology (OT) systems...
  </details>

- **2026-12-01** — Neil F. Johnson, Frank Yingjie Huo, Dylan J. Restrepo et al. — [Uncontrollability of AIs operating in the bad-actor ecosystem](http://arxiv.org/abs/2612.00858v1)
  <details><summary>📄 Abstract</summary>
  The existing bad-actor online ecosystem is vast and full of hate, distrust, extremism (e.g. ISIS), attack preparations including cyber, and other illicit activities. It also provides a ready-made, highly adaptive and resilient coordination network for all-AI or hybrid AI-human malicious activities globally. Here we show that even if society has full cooperation from and control over the largest platforms (e.g. kill-switches on Facebook, YouTube and X), AI agent swarms that operate across the bad...
  </details>

- **2026-12-01** — Yuji Ikegaya — [Designing for Sonic Beauty: Event-Conserving Sonification through Harmonic Optimization](http://arxiv.org/abs/2612.00852v1)
  <details><summary>📄 Abstract</summary>
  Can the event rhythms of everyday life and nature become sounds that people find beautiful? To demonstrate how mathematical sound design can enhance the aesthetic appeal of event-based sonification, I propose event-conserving harmonic optimization (ECHO). ECHO assigns pitches by evaluating the harmonic properties of complete chords across an entire recorded sequence and subsequently shapes loudness and repeated attacks using reproducible expressive rules. Each selected event is rendered as a not...
  </details>

- **2026-12-01** — Ali Mohammadi Ruzbahani, Abbas Yazdinejad, Hadis Karimipour — [Post-AI Cryptography: Is Cryptographic Security Ready for AI-Driven Cryptanalysis?](http://arxiv.org/abs/2612.00760v1)
  <details><summary>📄 Abstract</summary>
  Advances in artificial intelligence affect both the cost of cryptanalytic attacks and the process of discovering them. In 2026, research with frontier language models led to the withdrawal of a lattice signature candidate from the NIST process, improved an attack on seven-round AES-128, and produced quasi-polynomial quantum algorithms for small-rank module lattices over power-of-two cyclotomic rings. None of them threatens a deployed standard, yet together they show that security parameters are ...
  </details>

- **2026-12-01** — Lukas Mulzer, Tomás Arias-Vergara, Andreas Maier et al. — [Explainable Modeling of Picture Description Behavior with Vision-Language Alignment for Alzheimer's Detection](http://arxiv.org/abs/2612.02381v1)
  <details><summary>📄 Abstract</summary>
  Alzheimer's disease (AD) is a growing global health burden, yet established diagnostic pathways, which combine cognitive testing, neuroimaging, and fluid biomarkers, remain invasive, costly, or of limited accessibility. Picture description speech offers a low-cost, non-invasive window onto early cognitive and linguistic change, but the high-performing models applied to it are typically opaque, limiting clinical interpretability. We investigate whether pragmatic and temporal-acoustic markers deri...
  </details>

- **2026-12-01** — Fahad Ahmad, Peter Eisert, Anna Hilsmann — [SAGE: Semantic-Aware Gesture gEneration from Multi-modal Encoders](http://arxiv.org/abs/2612.02230v1)
  <details><summary>📄 Abstract</summary>
  Co-speech gestures are essential for expressive virtual humans, yet generating semantically meaningful gestures, i.e.~the iconic, metaphoric, and deictic movements that convey aspects of spoken content, remains challenging. While recent methods generate convincing beat gestures, semantic gestures are underrepresented in motion-capture corpora and require language understanding that is difficult to learn from only a few dozen hours of paired speech-motion training data. We address semantic gestur...
  </details>

- **2026-12-01** — Nimrod Sherf, Kevin E. Bassler, Krešimir Josić et al. — [A Unified Dynamical Mean-Field Theory for Local Structures in Random Neural Networks](http://arxiv.org/abs/2612.02211v1)
  <details><summary>📄 Abstract</summary>
  Connectivity in the brain is far from random, showing organization from local motifs to interregional networks. Yet the dynamical consequences of local connectivity patterns remain difficult to predict. Here, we derive a unified dynamical mean-field theory for rate-based recurrent neural networks that describes how major families of local motifs shape collective dynamics. We identify the mechanisms by which each family acts in isolation and show how, when different families coexist, one can alte...
  </details>

- **2026-12-01** — Junsheng Wang, Zhijun Wang, Xiaolong Chen et al. — [COMPASS: Physics-aware adaptive autonomy for particle accelerator commissioning](http://arxiv.org/abs/2612.01675v1)
  <details><summary>📄 Abstract</summary>
  Continuous commissioning of a large particle accelerator involves multiple tasks with physical dependencies, and execution conditions change with beam and equipment states. We present COMPASS (Cooperative Multi-agent Physics-aware Accelerator Smart System), a commissioning framework that decouples expert operational knowledge, physical observations, specialized tools, and LLM-independent deterministic guardrails. It organizes continuous commissioning through adaptive task planning and performs a...
  </details>

- **2026-12-01** — Yupei Du, Yuekun Yao, Michael Sullivan et al. — [Learning to Reason More Implicitly Improves Explicit Reasoning on Harder Problems](http://arxiv.org/abs/2612.01625v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) trained on chain of thoughts (CoT) of simpler problems often struggle with harder problems that require extrapolating familiar reasoning steps to longer horizons. We analyze how Transformers use an increasingly longer CoT and identify two challenges: to predict the next step, a model needs to retrieve relevant results from earlier positions and infer omitted results needed for the current step. On harder problems, both become more challenging: longer CoTs make retrie...
  </details>

- **2026-12-01** — Zhipeng Wang, Xiaofei Li, Dong Zhao et al. — [SF-DST: Adapting Vision-Language Models for Anomaly Detection via Asymmetric Modulation and A-LoRA](http://arxiv.org/abs/2612.01552v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language Models (VLMs) show great potential for Industrial Anomaly Detection (IAD) but often overlook subtle high-frequency defects due to their semantic bias. Additionally, adapting them with only normal training images risks rank collapse of the low-rank adaptation subspace. To address these issues, we propose a unified framework termed SF-DST. First, we design Spatial-Frequency Dual-Stream Transformer, which explicitly captures intra-patch details via a parallel, patch-aligned discrete...
  </details>

- **2026-12-01** — Haoran Zhao, Biao Xiang, Sehyuk Park et al. — [SemanticStress: A Dose-Controlled Benchmark for Visual-Semantic Grounding](http://arxiv.org/abs/2612.01508v1)
  <details><summary>📄 Abstract</summary>
  Binary image--caption benchmarks reduce each item to one hard-negative decision. We introduce \textbf{SemanticStress} to measure how model decisions change as semantic contradiction accumulates. Its 446 noise-reduced ladders each fix one image and six grounded atomic facts, then construct four captions that contradict exactly 0, 2, 4, or 6 facts while keeping that inventory fixed. Dose therefore specifies the controlled amount of semantic contradiction, not an equal-interval human-difficulty sca...
  </details>

- **2026-12-01** — Gioele Cerati — [OrbitSift: Linking, Vetting and Archival Extension of Outer Solar System Orbits from Single-Night Catalogue Detections](http://arxiv.org/abs/2612.01499v1)
  <details><summary>📄 Abstract</summary>
  I describe OrbitSift, a Python package that searches public archival catalogues for slow-moving outer Solar System objects. It links single-night detections of the NOIRLab Source Catalog DR2 across nights (within a season with a bound orbit model and exact observer parallax, and across years with a seed-and-grow linker under a frozen rule), removes chance alignments with vetoes calibrated on known objects, fits barycentric orbits with sampled uncertainties, searches the catalogue and image archi...
  </details>

- **2026-12-01** — Qibin Gu — [ForkTide: Lineage-Aware Placement for Branching Code-Agent Sandboxes](http://arxiv.org/abs/2612.01191v1)
  <details><summary>📄 Abstract</summary>
  Parallel code-agent exploration spawns sibling sandboxes that share workspace ancestry and frequently issue expensive build, test, or patch operations together. Co-locating siblings preserves parent state and avoids remote copies, yet funnels concurrent compilation, linking, and restores onto a single host's execution slots and storage queue; distributing siblings relieves that contention at the risk of redundant parent transfers. ForkTide resolves this tension by pairing an application-boundary...
  </details>

- **2026-12-01** — Chuanqi Shi — [Show, Don't Tell: Making Execution Evidence a Prerequisite for Tool Use](http://arxiv.org/abs/2612.01175v1)
  <details><summary>📄 Abstract</summary>
  As language-model agents act in the world, safety depends on facts about the backend that the agent cannot see. Tool protocols supply those facts as prose: whether retries deduplicate, whether a call only previews, or whether a failed batch rolls back. That prose is unverified, and the actions it governs cannot be undone. What can a safeguard do when it is wrong? Any guard reading only the description faces an information limit and cannot tell a safe retry backend from one that double-charges. H...
  </details>

- **2026-12-01** — Jipu Su — [GCP: A Safety-Aware, Payment-Agnostic Commerce Protocol for Automotive and Mobility Agents](http://arxiv.org/abs/2612.01127v1)
  <details><summary>📄 Abstract</summary>
  Personal agents are moving from conversation to commerce, but general agent-commerce protocols are not designed for automotive and mobility needs: buying a part that fits a specific VIN, booking maintenance at an authorized dealer, binding insurance, or reserving a vehicle under safety and consumer-protection rules. This paper proposes GCP 1.0, an open, capability-based commerce protocol for automotive and mobility agents. GCP adds four things that general protocols lack: (i) vehicle context and...
  </details>

- **2026-12-01** — Yuxin Chen, Zhengzhou Cai, Yi Zhang et al. — [HandsOffBench: Can Agents Autonomously Complete Everyday Projects from Start to Finish?](http://arxiv.org/abs/2612.01122v1)
  <details><summary>📄 Abstract</summary>
  Large language models are increasingly deployed as general-purpose assistants to fulfill everyday user requests across applications and services. As their performance on individual tasks improves, a central question is whether agents can reliably complete entire everyday projects without further human intervention. We introduce HandsOffBench, a benchmark comprising 32 everyday projects in a dynamic simulated world featuring 70 web applications, 194 stateful services, and code execution environme...
  </details>

- **2026-12-01** — Nicol Visser, Herman Kamper — [Do Better Syllable Boundaries Improve Pure Spoken Language Models?](http://arxiv.org/abs/2612.01115v1)
  <details><summary>📄 Abstract</summary>
  Pure spoken language models are trained on discrete units from self-supervised speech encoders without text. Syllable-scale units have recently reduced sequence lengths and bitrates of spoken language models, while showing strong syntactic modeling performance. However, current unsupervised syllable boundaries still fall short of oracle alignments. We examine whether pursuing better boundary detection is worthwhile. We compare different strategies in a controlled pipeline: fixed-rate pooling, th...
  </details>

- **2026-12-01** — Ankur Verma, Namrata Gupta, Siddharth Shahi et al. — [Retail Merchandise Planning using Reinforcement Learning](http://arxiv.org/abs/2612.00913v1)
  <details><summary>📄 Abstract</summary>
  Retail planning often treats demand forecasting, inventory, and pricing in silos, even though decisions in one function affect outcomes in the others. We present an integrated planning framework that connects these functions in a single decision system. Each function keeps its own model but exposes a small set of sanctioned, probabilistic actions. Neural network demand models and Operations Research simulations form a probabilistic world model of how planning choices may affect business outcomes...
  </details>

- **2026-12-01** — Asif Pinjari, Varun Talari, Dileep Kumar Salla et al. — [Parse, Don't Read: Grammar-Based Monitoring and Its Limits for Tracing Untrusted Instructions in AI Agent Actions](http://arxiv.org/abs/2612.00822v1)
  <details><summary>📄 Abstract</summary>
  When an AI assistant reads a document, how can we tell whether the document changed what the assistant did? A monitor that flags every suspicious passage cannot distinguish an agent that ignored an instruction from one that acted on it. We introduce PARSE, a provenance monitor that uses grammatical structure to connect tool calls to the user's request and to commands in untrusted tool output. We evaluate it on AgentDojo against five open-weight LLM judges and two guardrail baselines. At a 1% fal...
  </details>

- **2026-12-01** — Bo Shen, Junjie Zhang, Peijie Gao et al. — [World Decision Model: Decision-Aware World Modeling for Reliable Long-Horizon Agents](http://arxiv.org/abs/2612.00802v1)
  <details><summary>📄 Abstract</summary>
  In long-horizon coding and computer-use workflows, actions that appear benign in isolation can combine across steps into data exposure or scope violations. Reviewing every action creates an approval bottleneck. We introduce the World Decision Model (WDM), an actor-independent runtime monitoring framework grounded in decision-aware world modeling. World represents task context as a Decision-Sufficient State (DSS) capturing decision-relevant entities, provenance, and authorization scope; Dynamics ...
  </details>

- **2026-12-01** — Yun Wang — [Complexity as Change Cost: A Unified Software Complexity Model and the Solvability Boundary of AI Coding Agents](http://arxiv.org/abs/2612.00752v1)
  <details><summary>📄 Abstract</summary>
  Software complexity research speaks four incommensurable languages: complexity of code, of problem and state space (Brooks, Moseley and Marks), of working memory (Sweller, Ousterhout), or of the dependency graph. Practice picked the most computable, which fails where gates need it; AI coding agents make it a daily decision: what to hand to an agent.   We define complexity as the expected cost of a typical change, relative to a change distribution, a partitioning, and an executor profile: an addi...
  </details>

- **2026-12-01** — Bowen Sun, Haizhong Zheng, Beidi Chen et al. — [Copula: Sound Sharing of Stochastic Nodes Across Runs of Agentic Systems](http://arxiv.org/abs/2612.00629v1)
  <details><summary>📄 Abstract</summary>
  Agentic systems chain model and non-model calls, and are rerun after edits, as replicates and comparisons, concurrently and after crashes. We model a run as a DAG whose nodes are these calls. Because runs repeat, nodes meet the same inputs again, and caching could save their tokens, compute and time. But many nodes are random, and storing one output per input turns repeated calls into copies, while voting and replicates need them independent. Recent LLM caches therefore number repeated calls: th...
  </details>

- **2026-12-01** — Jiaojiao Han, Sheldon Yu, Mingyu Jin et al. — [Investigating Soft Evasive Refusal in LLMs: Distractors Push Models Toward a Steerable Direction](http://arxiv.org/abs/2612.02348v1)
  <details><summary>📄 Abstract</summary>
  Even when every supporting passage is in context, language models sometimes leave multi-hop questions unanswered, claiming information is missing, listing steps they never carry out, or staying vague.We call this behavior soft evasive refusal (SER).Accuracy and refusal-phrase detection miss SER, which leaves open how it arises inside the model and what triggers it. We investigate SER in Llama-3.1-8B-Instruct on MUSIQUE through its internal state before it answers. A judge labels natural response...
  </details>

- **2026-12-01** — Matheus V. Todescato, Galadrielle Humblot-Renaux, Thomas B. Moeslund et al. — [A transductive framework for boosting zero-shot out-of-distribution detection](http://arxiv.org/abs/2612.02323v1)
  <details><summary>📄 Abstract</summary>
  Zero-shot image classification approaches based on vision-language models (VLMs) typically follow the inductive inference paradigm, treating test samples independently. To compensate for the lack of labeled data, a growing body of work instead leverages information from the entire unlabeled test set to improve predictive performance - this is known as transduction. However, existing zero-shot transductive approaches such as GTA-CLIP, ADAPT, and ZLaP were developed under the closed-set assumption...
  </details>

- **2026-12-01** — Finn Rasmus Schäfer, Kaan Becker, Yuan Gao et al. — [Used Is Not READ: Testing LiDAR and Radar Grounding in Driving VLMs](http://arxiv.org/abs/2612.01612v1)
  <details><summary>📄 Abstract</summary>
  When poor lighting or blur hides camera detail, LiDAR and radar can still give driving vision-language models (VLMs) distance and motion measurements. Their benefit depends on how accurately the model reports them, but altering or removing an input shows only that it is used, not that it is read. We ask whether VLMs report these measurements accurately and how representation, training, and degraded or missing inputs affect their reporting. We introduce READ (Replace, Erase, Anchor, Degrade), whi...
  </details>

- **2026-12-01** — Daniil Dorin, Kseniia Varlamova, Andrey Grabovoy — [From Similarity to Evidence: Image Copy Detection by Predicting Transformation Sequences](http://arxiv.org/abs/2612.01604v1)
  <details><summary>📄 Abstract</summary>
  Image copy detection asks whether a suspect image is a transformed copy of a reference image, a critical question in academic publishing, media verification, and e-commerce. Existing methods rely on pairwise similarity scores, which offer little interpretability and confuse visual similarity with derivability. We reformulate the problem as evidential copy detection: the model predicts the sequence of operations from a fixed vocabulary that derives the suspect image from the reference image. An e...
  </details>

- **2026-12-01** — Tanujit Chakraborty, Nilasha Majumdar, Muhsina VS et al. — [Engression: Modeling Principles, Recent Advances, and Applications to Time Series Forecasting](http://arxiv.org/abs/2612.01577v1)
  <details><summary>📄 Abstract</summary>
  Engression is a distributional regression approach that represents a conditional distribution through a neural generator and estimates it using a strictly proper loss. A fitted model produces samples from which point predictions, quantiles, and prediction intervals can be obtained. This chapter provides a practical introduction to engression, with emphasis on model construction and applications to univariate, multivariate, and spatiotemporal time series. We explain the roles of latent noise, non...
  </details>

- **2026-12-01** — Shayan Shashaani, Marco Tasca, Jawad Tayyub — [Antithetic Flow-Matching Residuals for Multi-Class Anomaly Detection](http://arxiv.org/abs/2612.01546v1)
  <details><summary>📄 Abstract</summary>
  A generative model of normal images can find defects by restoring a noised test image and comparing it with the input. The accuracy of this approach heavily depends on two characteristics of the noise, its amount and its randomness. An optimum level is dependent on the defect. Moreover, an arbitrary choice of sampled noise introduces an error of its own. We present AFR (antithetic flow-matching residuals), which detects anomalies by observing the one-step x-predictions of a flow-matching diffusi...
  </details>

- **2026-12-01** — Keito Uehara, Taichi Murayama — [Does Fallacy Detection Prevent Judgment Change in LLMs under Fallacious Persuasion? Internal Representations and Vector Intervention](http://arxiv.org/abs/2612.01248v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can revise their judgments based on information provided during dialogue. However, persuasive prompts containing logical fallacies may induce incorrect judgment changes. This study examines the relationship between fallacy detection and persuasion-induced judgment change through behavior-level analysis, linear probing, causal mediation analysis, and steering-vector intervention. Our behavior-level results show that LLMs sometimes change their initially correct judgme...
  </details>

- **2026-12-01** — Dianpeng Wang, Jiamin Xiong, Jia Huang et al. — [A Memory-Configurable Readout Architecture for High-Count-Rate Superconducting Nanowire Single-Photon Detectors](http://arxiv.org/abs/2612.01104v1)
  <details><summary>📄 Abstract</summary>
  High-throughput quantum-optical applications, such as quantum key distribution and deep-space laser communication, require superconducting nanowire single-photon detectors (SNSPDs) with high counting rates and low timing jitter. However, conventional AC-coupled readout introduces an additional electrical memory timescale, which can substantially exceed the intrinsic recovery time of the SNSPD. The resulting mismatch between the detector and readout dynamics leads to residual pulse responses and ...
  </details>

- **2026-12-01** — Jiuhong Xiao, Abhay Doke, Vinod Kulathumani — [Structured Multi-Modal Prompting for Vision-Language Reasoning in Complex Retail Scenes: Out-of-Stock Prediction as a Case Study](http://arxiv.org/abs/2612.00863v1)
  <details><summary>📄 Abstract</summary>
  Complex retail scenes, including cluttered shelves, fine-grained product variation, and unstructured layout metadata such as planograms, pose a challenging setting for vision-language reasoning. We study these challenges through Out-of-Stock (OOS) prediction as a representative case, which requires identifying the missing product. Existing approaches rely either on fine-tuned detection-recognition pipelines requiring frequent retraining as products change, or on zero-shot vision-language matchin...
  </details>


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 56 papers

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

- **2026-12-02** — Yuchen Wang, Xiaoying Xing, Tianyu Liu et al. — [CUAnything: Turning Programmatic Workflows into Computer-Use Environments](http://arxiv.org/abs/2612.02927v1)
  <details><summary>📄 Abstract</summary>
  Programmatic benchmarks provide executable tasks for agents that use APIs or structured tools. Evaluating screenshot-based agents on these tasks requires graphical interfaces that preserve their original success criteria. We introduce CUAnything, a pipeline that builds reusable graphical workbenches from source state and operation metadata for computer-use evaluation and data collection. A semantic contract specifies which operations, state transitions, and visible evidence each interface must p...
  </details>

- **2026-12-02** — Daniele Agostinelli, Mohammad Shojaeifard, Mattia Bacca — [Computational models for the adhesion of bio-inspired fibrillar arrays with defects](http://arxiv.org/abs/2612.03540v1)
  <details><summary>📄 Abstract</summary>
  Bio-inspired fibrillar adhesives rely on the principle of contact splitting to achieve robust attachment. Analytical solutions exist for ideal scenarios, but predicting the failure mechanics of large, discrete arrays requires numerical approaches. We present a unified, open-source computational framework to simulate the adhesive behavior of fibrillar arrays and investigate the effect on adhesion performance of various topological and mechanical properties, and imperfections such as interfacial m...
  </details>

- **2026-12-01** — Zhaoda Du, Michael Bowman, Xiaoli Zhang — [Aligning Arm-Guided Prosthetic Hands with Latent Human Intent through Uncertainty-Aware Semantic Reasoning](http://arxiv.org/abs/2612.02685v1)
  <details><summary>📄 Abstract</summary>
  Vision-based semi-autonomous prosthetic hands aim to reduce the user's control burden by managing grasp and release while the user guides the arm. However, existing controllers rely on proximity cues or learned motion patterns that may not capture the semantic context of the interaction, leading to wrong decisions misaligned with the user's intent in various tasks of real world. Precise manipulation alignment requires the prosthetic hand to make decisions using both task semantics and the user's...
  </details>

- **2026-12-01** — Justin Hofenbitzer, Jacqueline Lammert, Bernhard Haller et al. — [Sublanguage Alignment: A Linguistically-Grounded Evaluation Method for Domain-Specific Text Generation](http://arxiv.org/abs/2612.01747v2)
  <details><summary>📄 Abstract</summary>
  Domain-specific generation requires models to reproduce not only content but also the linguistic structure of specialized discourse; an ability overlooked by existing evaluation approaches. To address this gap, we develop sublanguage alignment: A linguistic evaluation method for quantifying the extent to which generated text preserves a target domain's linguistic divergence from a shared, out-of-domain human reference corpus. We measure alignment through univariate feature divergence, testing th...
  </details>

- **2026-12-01** — Guian Fang, Mengsha Liu, Mike Zheng Shou — [Agent2Figure: Evidence-Grounded Scientific Figure Generation via Geometry Compilation to Editable Vectors](http://arxiv.org/abs/2612.02439v1)
  <details><summary>📄 Abstract</summary>
  Automatically generating scientific method figures requires both content faithfulness and geometric correctness. Existing approaches fall into two families: one directly produces non-editable raster images, while the other generates vector code but asks the model to predict absolute coordinates, which is where layout errors originate and where they are hardest to repair automatically. We propose Agent2Figure, which reformulates method-figure generation as a compilation process that separates sem...
  </details>

- **2026-12-01** — Jinghua Hou, Zhe Liu, Yuxiang Lu et al. — [What and Where: Side-Decoupled Language-Image Pre-Training](http://arxiv.org/abs/2612.02243v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) predominantly rely on CLIP-style vision encoders trained with image-text contrastive learning, leading to a limitation when MLLMs are deployed in the physical world. Recent works attempt to enhance the spatial capability of CLIP-style vision encoders. However, by incorporating both semantic and spatial information into the same patch tokens, these methods ultimately end up sacrificing one capability in exchange for the other. Taking inspiration from biolo...
  </details>

- **2026-12-01** — Junming Chen, Yuxuan Luo, Zhouhui Lian — [CalliCanvas: Geometry-Constrained Full-Page Chinese Calligraphy Generation from Visual References](http://arxiv.org/abs/2612.02117v1)
  <details><summary>📄 Abstract</summary>
  Generating Chinese calligraphy with harmonious passage-level layouts and natural stroke connections across characters remains challenging. Existing glyph-level methods sever these connections, while layout-conditioned page methods require externally specified spatial guidance. We present CalliCanvas, a Planner-Writer framework for high-fidelity passage-level calligraphy generation from reference columns. The Planner predicts geometrically valid layouts from reference columns and target text, ens...
  </details>

- **2026-12-01** — Donghwan Chi, Yongjin Kim, Erdembileg Davaasuren et al. — [SIMB: Self-Improving Cross-Modal Distillation via a Mixture-of-Bridges without Forgetting](http://arxiv.org/abs/2612.02025v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) have evolved into Omni MLLMs that understand and generate text, images, and speech. However, extending an existing MLLM with a new modality often causes catastrophic forgetting, degrading its existing capabilities. Moreover, the growing number of input-output modality combinations makes it difficult to collect sufficient paired training data for each combination. As a result, an MLLM extended with new modalities struggles with cross-modal alignment in tas...
  </details>

- **2026-12-01** — Qixu Chen, Satoshi Nakamura — [Grounding and Source Dependence: Complementary Alignment Scoring for S2ST Data Filtering](http://arxiv.org/abs/2612.02017v1)
  <details><summary>📄 Abstract</summary>
  Large-scale mined parallel speech corpora are crucial for end-to-end speech-to-speech translation (S2ST), but frequently contain global mismatches and local omissions that degrade S2ST performance but are not captured by a single utterance-level quality score. We decompose paired-speech alignment into two complementary likelihood-based criteria over discrete target units. The grounding score (GS) measures the likelihood gain from source conditioning over a target-only unit language model, while ...
  </details>

- **2026-12-01** — Bahri Batuhan Bilecen, Korrawe Karunratanakul, Vasileios Choutas et al. — [Steering Policies with Emergent Registers](http://arxiv.org/abs/2612.01958v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) policies acquire rich manipulation skills, yet deployment may require using these skills in ways not seen during training, such as manipulating new objects, correcting an ongoing reach, or avoiding a designated region. Test-time steering can provide guidance to the policy for these issues without retraining. Prior steering methods largely modify the action-generation process, such as its latent noise or flow dynamics. We instead ask whether steering can act through v...
  </details>

- **2026-12-01** — Chunyang Zhang, Chenxu Wang, Yehang Zhang et al. — [KnowinAgent-for-RoboDojo Technical Report](http://arxiv.org/abs/2612.01893v1)
  <details><summary>📄 Abstract</summary>
  We present KnowinAgent-for-RoboDojo (KARD), an embodied-agent harness for bimanual manipulation built around a fixed vision-language model (VLM) without demonstrations or weight updates. A coding agent controls both arms through short Python programs with immediate outcome checks, delegating fine contact alignment to a local agent under explicit step and motion limits. During scored practice, the agent edits instructions and Python helpers through interaction; cross-run review removes scene-spec...
  </details>

- **2026-12-01** — Yuxuan Yan, Na Lu, Zexing Wu et al. — [Control Trajectory Learning for World Action Models via Hierarchical Action-Structured Predictive Alignment](http://arxiv.org/abs/2612.01879v1)
  <details><summary>📄 Abstract</summary>
  A common design in world action models feeds action chunks into a video generation model for joint denoising, with each action token encoding all control channels at a single timestep. However, this layout mixes control channels within token vectors and spreads their waveforms across the time sequence, leaving channel-specific motion patterns and cross-channel dependencies implicit in mixed timestep representations. We introduce AsPa, a world action model that learns a trajectory-level policy th...
  </details>

- **2026-12-01** — Youcheng Li, Xiaoyan Liu, Zican Hu et al. — [Poetics: A Unified Training Framework for Generative Patient Models](http://arxiv.org/abs/2612.01795v1)
  <details><summary>📄 Abstract</summary>
  Estimating an individual's clinical course requires inferring unobserved findings from incomplete records, forecasting future states, and revising predictions as new results arrive. Language models can unify clinical histories and laboratory panels in one sequence, but calibrating multivariate uncertainty and updating coupled predictions remain central challenges. Here we introduce Poetics, a unified training framework in which a single generative patient model completes missing observations, fo...
  </details>

- **2026-12-01** — Justin Hofenbitzer, Jacqueline Lammert, Bernhard Haller et al. — [Sublanguage Alignment: A Linguistically-Grounded Evluation Method for Domain-Specific Text Generation](http://arxiv.org/abs/2612.01747v1)
  <details><summary>📄 Abstract</summary>
  Domain-specific generation requires models to reproduce not only content but also the linguistic structure of specialized discourse; an ability overlooked by existing evaluation approaches. To address this gap, we develop sublanguage alignment: A linguistic evaluation method for quantifying the extent to which generated text preserves a target domain's linguistic divergence from a shared, out-of-domain human reference corpus. We measure alignment through univariate feature divergence, testing th...
  </details>

- **2026-12-01** — Peng Liu, Jihao Zhao, Zhen Tao et al. — [Emotion-Disentangled Memory Management Framework for LLM Agents](http://arxiv.org/abs/2612.01725v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) and memory system agents have become essential for long-term conversational interactions. However, existing LLM-based conversational agents typically treat emotional information as general contextual tokens, resulting in uniform memory processing that dilutes personalization and undermines user trust. To bridge this gap, we propose an \textbf{E}motion-Disentangled \textbf{M}emory \textbf{M}anagement Framework for LLM \textbf{A}gents (\textbf{EMMA}). First, we introdu...
  </details>

- **2026-12-01** — Rafique Ahmed, Dimitris Mylonas, Giovanni Luca Masala et al. — [From Words to Hues: How LLM Representations Align with Human Colour-Naming Geometry](http://arxiv.org/abs/2612.01703v1)
  <details><summary>📄 Abstract</summary>
  Colour provides a controlled domain for testing whether text-only language models recover structure derived from human colour perception without direct visual grounding. Colour naming data mapped onto a well-characterised perceptual space provide empirical estimates of colour-category similarity. We ask whether language models encode not only direct colour-word associations but also human colour-naming geometry. We study compact colour lexicons for British English (32 terms), Spanish (31), and F...
  </details>

- **2026-12-01** — Xiubo Liang, Jinxing Han, Hongyi Duan et al. — [NeuroInk: Retinomorphic Spiking Sequence Modeling for Handwritten Text Recognition](http://arxiv.org/abs/2612.01648v1)
  <details><summary>📄 Abstract</summary>
  Static-input Spiking Neural Networks (SNNs) commonly create temporal dynamics by repeating the same image over multiple timesteps. For handwritten text recognition, however, this convention is input-redundant: the image contains no native event stream, while recognition depends on faint stroke fragments, degraded ink boundaries, and monotonic left-to-right alignment. We introduce NeuroInk, a retinomorphic spike-oriented recognizer that converts static handwriting into a low-timestep sequence of ...
  </details>

- **2026-12-01** — Zongcai Du, Guilin Deng, Siyu Yang et al. — [MiguMusic V1.0: Full-Song Generation and Rearrangement via Dual-Codebook Modeling and Cascaded Acoustic Refinement](http://arxiv.org/abs/2612.01638v1)
  <details><summary>📄 Abstract</summary>
  Full-song generation from lyrics and style descriptions requires audio tokens that are predictable over long sequences yet retain enough acoustic detail for high-fidelity stereo synthesis. To meet both requirements, we introduce the Dual-Objective Music Tokenizer (DoMT), a dual-codebook codec jointly trained for next-token prediction and flow-matching reconstruction. DoMT represents musical content in a semantic stream and complementary acoustic detail in an aligned residual stream. Building on ...
  </details>

- **2026-12-01** — Zhuo Chen, Yuyu Yang, Heyang Zhang et al. — [Re-enact, Don't Reconstruct: Compiling Human Videos into Physically Grounded Humanoid Data](http://arxiv.org/abs/2612.01632v1)
  <details><summary>📄 Abstract</summary>
  Useful demonstrations for humanoid learning span diverse scenes and tasks, satisfy physical constraints, and carry dense per-frame annotations. Human videos are a scalable source, typically used by reconstructing and retargeting human and object motion. However, monocular reconstruction errors often leave the robot penetrating surfaces or losing contact, and the problem becomes ill-posed in egocentric views where most of the body is out of sight. We argue that human video is most valuable for wh...
  </details>

- **2026-12-01** — Shaobin Zhuang, Zhipeng Huang, Canmiao Fu et al. — [WeGen2: Native Pixel-Space Modeling for Unified Multimodal Creation](http://arxiv.org/abs/2612.01618v1)
  <details><summary>📄 Abstract</summary>
  We present WeGen2, a native unified foundation model for multimodal creation with text, images, and their involving context. To address complex creation scenarios in practice, we systematically design WeGen2 with flexible model structure and concise training paradigm. First, we develop an Asymmetrical Mixture-of-Transformer (A-MoT), which unifies understanding and generation in a native pixel-space architecture. For the first time to our best knowledge, it tails attention residuals transformer i...
  </details>

- **2026-12-01** — Xiubo Liang, Jinxing Han, Hongyi Duan et al. — [Spike-SFT: Selective Parameter Enhancement and Fusion for Efficient Spiking Neural Networks](http://arxiv.org/abs/2612.01617v1)
  <details><summary>📄 Abstract</summary>
  Spiking Neural Networks (SNNs) promise energy-efficient inference, but adapting large pre-trained SNNs to new tasks is expensive because BPTT memory and runtime scale with the number of simulation steps T. We observe that weights in pre-trained SNNs are strongly concentrated near zero, and under thresholded dynamics many such synapses are potentially low-impact. Based on this, we propose Spike-SFT, a two-stage adaptation framework. Stage~1 Selective Parameter Enhancement, SPE fine-tunes only a s...
  </details>

- **2026-12-01** — Florian A. D. Burnat — [Does Eliciting Preferences Personalize? Stated vs Revealed LLM Attribute Priorities in Human-LLM Interaction](http://arxiv.org/abs/2612.01609v1)
  <details><summary>📄 Abstract</summary>
  Intelligent interfaces increasingly ask users which qualities they want from a language model (factuality, safety, helpfulness, and the like) in order to personalize its behavior. But asking personalizes only if the answers predict a user better than giving everyone the same default. Using the PRISM Alignment dataset, which links 1,500 participants' stated priorities and sociodemographics to their ratings of 8,011 live conversations with 21 LLMs, we compare, for 1,330 participants, the prioritie...
  </details>

- **2026-12-01** — Ryszard Staruch, Filip Graliński — [Prompt-Based Speculative Decoding for Grammatical Error Correction](http://arxiv.org/abs/2612.01605v1)
  <details><summary>📄 Abstract</summary>
  Speculative decoding accelerates LLM inference by drafting tokens that the target model verifies in parallel, making the output exactly the same as with standard decoding. Grammatical error correction (GEC) is a natural fit -- the output largely reuses spans of the input, so drafts can be taken from the prompt itself. Prior work on prompt-based speculation for GEC, most notably aggressive decoding (AD), targets seq2seq models evaluated only at batch size 1. We present the first systematic study ...
  </details>

- **2026-12-01** — Jiyu Tian, Jiyuan Gan, Runfa Zhang et al. — [Beyond Point-wise Matching: Diversity-Aware Data Selection for Instruction Tuning via Gradient Subspace Optimization](http://arxiv.org/abs/2612.01578v1)
  <details><summary>📄 Abstract</summary>
  Targeted data selection is crucial for improving the performance of instruction tuning. Existing gradient-based selection methods can effectively estimate sample importance, yet they suffer from either validation gradient distribution shift in influence estimation or the point-wise ranking strategy that neglects sample diversity. To address these issues, we propose GSO-DDS, a Data Selection framework based on Gradient Subspace Optimization. Specifically, during the influence estimation stage, we...
  </details>

- **2026-12-01** — Haoran Zhao, Caren Han, Eduard Hovy — [Latent Semantic Stress in Behaviorally Correct Vision-Language Decisions](http://arxiv.org/abs/2612.01531v1)
  <details><summary>📄 Abstract</summary>
  A multimodal model can answer correctly in both option orders and still react internally as if a semantically false alternative were destabilizing its decision. This hidden gap is invisible to accuracy, but consequential if the altered state participates in the final answer. We introduce S$^3$E (Structured Semantic Stress Evaluation), a public-benchmark diagnostic for exposing such latent semantic stress. S$^3$E conditions on items that remain correct after option swapping, probes the pre-answer...
  </details>

- **2026-12-01** — Wenjie Zhang, Yun Lin, Zining He et al. — [SpecBridge: Learning Natural-Language Formalization Plans for the Formal Specification Synthesis Task](http://arxiv.org/abs/2612.01482v1)
  <details><summary>📄 Abstract</summary>
  LLMs now generate large amounts of usable code, but formal verification can certify it only against a specification, and in practice the intended specification usually exists only as an informal natural-language comment. We study Formal Specification Synthesis: given a natural-language requirement and a fixed formal signature, synthesize a Lean specification of the intended input-output relation. Direct LLM translation makes formalization choices, such as relation shape, guard scope, and collect...
  </details>

- **2026-12-01** — Xinrun Li, Jianyun Xu, Xingliang Liu et al. — [Redraft, Don't Resample: When Test-Time Compute Scales in Generative 3D Reconstruction](http://arxiv.org/abs/2612.01457v1)
  <details><summary>📄 Abstract</summary>
  Generative 3D reconstruction completes geometry that the input never shows, from a single image of an object to a multi-view capture of a real room. Its structural errors, such as a missing leg or an extra slab, look plausible until the output is laid over the images. Language models reliably improve when they spend more inference compute to check and revise an answer, but this test-time scaling has not been studied systematically in generative 3D reconstruction. We compare resampling with selec...
  </details>

- **2026-12-01** — Weidong Chen, Jiankun Zhao, Yuanyuan Wang et al. — [Depth-Wise Reasoning Trajectory Alignment for Extending Large Language Models to Speech](http://arxiv.org/abs/2612.01443v1)
  <details><summary>📄 Abstract</summary>
  Leveraging large language models (LLMs) as backbones and extending them to speech is a common way to develop speech language models (SLMs), yet effectively transferring the capabilities of LLMs to SLMs remains challenging. To address this issue, we first define the layer-wise evolution of hidden representations as the depth-wise reasoning trajectory, which characterizes how models transform and understand inputs in the hidden space. We then propose to align such trajectories between LLMs and SLM...
  </details>

- **2026-12-01** — Yun Ye, Zhaoqi Wu, Xueshu Wang et al. — [Less Random, More Incoherent: Greedy Hadamard Alignment for LLM Quantization](http://arxiv.org/abs/2612.01389v1)
  <details><summary>📄 Abstract</summary>
  Hadamard preprocessing is widely used in large language model (LLM) quantization to reduce activation coherence and suppress peaks. Existing methods typically rely on random sign flips before the Hadamard transform, which do not use information from the target data distribution. We propose Greedy Hadamard Alignment (GHA), a simple training-free method to build a signed-permutation preconditioner from calibration data. GHA uses a pooled representative activation, a greedy search over flat targets...
  </details>

- **2026-12-01** — Chunze Yang, Qidong Liu, Wenjie Zhao et al. — [MedResearch: A Screening-Guided Agent for Medical Deep Research](http://arxiv.org/abs/2612.01212v1)
  <details><summary>📄 Abstract</summary>
  Medical deep research collects evidence that meets predefined eligibility criteria and synthesizes it into reports to support medical decision-making. A well-supported report, however, does not ensure comprehensive coverage of eligible evidence. Task-trained methods require additional supervision, while training-free methods reuse existing models but often use screening mainly to select sources rather than guide subsequent actions. Acting on screening judgments poses two challenges: exclusions m...
  </details>

- **2026-12-01** — Hao Wu, Fan Zhang, Yuqi Li et al. — [FastCWM: Streaming Code World Models That Learn from Their Own Renders](http://arxiv.org/abs/2612.01144v1)
  <details><summary>📄 Abstract</summary>
  Code world models combine executable scene programs with video diffusion for physically structured simulation, yet existing pipelines compile full scripts before offline rendering. Consequently, mid-stream user edits take minutes and force full prefix recomputation, while open-loop execution prevents the code policy from learning from rendered frames. We introduce FastCWM, a chunk-synchronized code world model that allows users to steer a simulation in seconds without re-rendering prefix history...
  </details>

- **2026-12-01** — Jiyang Guan, Zhixuan Chu, Yong Xie et al. — [From Dilution to Alignment: Understanding and Mitigating Long-Context Safety Degradation](http://arxiv.org/abs/2612.01078v1)
  <details><summary>📄 Abstract</summary>
  As large language models (LLMs) become more capable, their safety risks become increasingly consequential. Existing safety research has focused primarily on short-context settings, leaving long-context safety alignment largely underexplored. Prior studies show that model safety degrades markedly as inputs grow longer, even when the surrounding context is entirely benign. We use safety-vector projection to trace this degradation through the attention and MLP pathways. Our analysis identifies two ...
  </details>

- **2026-12-01** — Masato Ishii, Akio Hayakawa, Takashi Shibuya et al. — [DIAL: Diffusion Post-Training for Inference-Time Adjustable Alignment by Reward Importance and Strength](http://arxiv.org/abs/2612.01075v1)
  <details><summary>📄 Abstract</summary>
  Reward fine-tuning adapts a diffusion model to rewards combined with fixed weights and to a fixed degree of specialization. However, both are preferences that vary with the user and the prompt in practice. We present DIAL (Diffusion post-training for Inference-time Adjustable aLignment), an online method that learns a single model conditioned on two controls chosen at inference time. The reward importance weights the rewards, and the strength sets how far the model departs from the pre-trained m...
  </details>

- **2026-12-01** — Jiachao Zhang, Lingfan Tan, Jinjin Gong et al. — [FedNAP: Nuisance-Aware Federated Preference Learning for LLM Alignment](http://arxiv.org/abs/2612.00961v1)
  <details><summary>📄 Abstract</summary>
  Federated preference learning aligns large language models with preference comparisons held by different clients. Response attributes such as length can correlate differently with preferences across clients. These comparisons stay local during federated selector training. Grouping clients by prediction loss can overlook these differences because similar losses can arise from reliance on different cues. FedNAP groups clients by attribute-preference associations and applies niche-specific regulari...
  </details>

- **2026-12-01** — Mia Zhang — [Metric Depth Extrapolation Beyond Sensing Range via Boundary-Referenced Geometric Transport](http://arxiv.org/abs/2612.00730v1)
  <details><summary>📄 Abstract</summary>
  Mobile active depth sensors return no measurements beyond a maximum range of about 5 m. Unlike sparse depth completion, where observations are spread over the scene, range truncation confines all measurements to the near field and leaves contiguous far-field surfaces unobserved, constrained only by $z \geq R$. On this task, eight of nine representative completion and prior-alignment baselines systematically underestimate far-field depth. We formulate range-limited depth recovery in boundary-refe...
  </details>

- **2026-12-01** — Yitong Zhu, Hao Zheng, Yiwen Chen et al. — [Alignment Is Not Usefulness: Aspect-Centered Evidence Reasoning for Multimodal Aspect-Based Sentiment Analysis](http://arxiv.org/abs/2612.00684v1)
  <details><summary>📄 Abstract</summary>
  Multimodal Aspect-Based Sentiment Analysis (MABSA) integrates textual and visual information to identify aspect terms and predict their sentiment polarities in multimodal social media posts. Existing methods mainly rely on aspect--image alignment followed by multimodal fusion, overlooking that aligned visual information may not provide useful sentiment evidence. To address this limitation, we propose ACER, an Aspect-Centered Evidence Reasoning framework for end-to-end MABSA. Going beyond alignme...
  </details>

- **2026-12-01** — Sirui Wang, Jiang He, Zhenghang Yuan et al. — [Breaking Data Bottlenecks in Hyperspectral Remote Sensing: The OFA-HSI Dataset](http://arxiv.org/abs/2612.00671v1)
  <details><summary>📄 Abstract</summary>
  Hyperspectral remote sensing offers significant po- tential for Earth observation (EO). Its development remains con- strained by long-standing data limitations. Existing benchmark datasets are typically small and geographically restricted, while large-scale hyperspectral archives often lack reliable annotations and multimodal alignment. These limitations become increasingly critical in the era of foundation models (FMs), which rely on large-scale, diverse data for pre-training. Moreover, emergin...
  </details>

- **2026-12-01** — Shavbo Salehi, Pedro Enrique Iturria-Rivera, Medhat Elsayed et al. — [Towards Transparent Semantic Communications: The Role of Explainable AI and VLMs in 6G](http://arxiv.org/abs/2612.00659v1)
  <details><summary>📄 Abstract</summary>
  Semantic communication represents a paradigm shift beyond Shannon's theory on channel capacity by prioritizing the transmission of task-relevant meaning rather than raw bits, thereby facilitating the transition to sixth-generation (6G) networks through improved spectral efficiency and reduced latency. In parallel, artificial intelligence (AI), driven by generative models, large language models (LLMs), and vision-language models (VLMs), is rapidly reshaping wireless system design, enabling signif...
  </details>

- **2026-12-01** — Hikaru Shijo, Yutaka Yoshihama, Yasunori Ishii et al. — [Seeing Only What Exists: Visibility-Aware Contrastive Learning for Concept-Level Hallucination in Vision-Language Models](http://arxiv.org/abs/2612.00656v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language Models (VLMs) such as CLIP achieve strong performance in zero-shot recognition, but often suffer from hallucination, assigning high confidence to visual attributes absent from the image. This issue arises because conventional contrastive learning optimizes only relative similarity between positive and negative pairs and does not explicitly penalize alignment with absent concepts. In this work, we propose a fine-tuning framework to mitigate hallucination in VLMs. Based on concept ...
  </details>

- **2026-12-01** — Yunsong Hong, Yiheng Yang, Pinyi Li — [How Scoring Choices Affect Model Comparisons in Cross-Lingual Legal Document Classification](http://arxiv.org/abs/2612.00615v1)
  <details><summary>📄 Abstract</summary>
  Cross-lingual topic assignment allows a document service trained in one language to index texts written in another. We test how scoring rules affect model comparisons on matched English, German, and Polish versions of 600 European Union laws. For each of two backbones, we compare two low-rank adaptation configurations selected on English development data under equal search budgets. We examine fixed and refitted English heads and estimate label offsets on 128 separate, unlabeled parallel laws. Fo...
  </details>

- **2026-12-01** — Adnan El Assadi, Isaac Chung, Deep Shah — [AUTOEMBED: Can Coding Agents Train Text Embedding Models?](http://arxiv.org/abs/2612.01133v1)
  <details><summary>📄 Abstract</summary>
  Can coding agents autonomously train useful text embedding models? We introduce \textsc{AutoEmbed}, a configurable framework and benchmark for developing and evaluating embedding models under fixed budgets. Each run provides a base model, one H100, and ten hours. We split every evaluation task in half: the agent develops on one half and is scored on the other. Across 58 runs by four agents, six settings test building from a raw encoder, improving a strong embedder, and adapting an embedder to le...
  </details>


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 49 papers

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

- **2026-12-02** — Yinxi Wang, Yiming Zhang, Jiaming Liu et al. — [SomaWAM: Learning How the Body Meets the World](http://arxiv.org/abs/2612.04358v1)
  <details><summary>📄 Abstract</summary>
  Humanoid loco-manipulation requires understanding whole-body motion and physical interactions with the environment. Recent World Action Models (WAMs) have shown promise in this domain by jointly predicting future video and action, yet their egocentric representations only partially capture whole-body dynamics and leave body-environment relationships implicit. We introduce SomaWAM, a body-grounded WAM that extends joint video-action prediction with awareness of the robot's own actuation, enabling...
  </details>

- **2026-12-02** — Zuoxu Wang, Davood Soleymanzadeh, Minghui Zheng et al. — [Look Back, Look Ahead, Act Now: Bridging World Prediction and Robot Action](http://arxiv.org/abs/2612.04141v1)
  <details><summary>📄 Abstract</summary>
  Recent vision-language-action (VLA) models leverage pre-trained vision-language models (VLMs) for robotic manipulation, while emerging world-action models (WAMs) extend this paradigm by anticipating future world states to guide action prediction. However, existing WAMs often rely on computationally expensive future video generation, while inaccurate predictions can mislead action generation and degrade manipulation performance. To address these challenges, we introduce GateWAM, a confidence-gate...
  </details>

- **2026-12-02** — Animesh Jha, Karthik Mohan, Haakon Mongstad et al. — [Generative Curriculum Learning](http://arxiv.org/abs/2612.04319v1)
  <details><summary>📄 Abstract</summary>
  Curriculum learning, training on data in a defined order rather than at random, has been frustratingly inconsistent for LLM pretraining despite its intuitive appeal, success in reinforcement learning, and ubiquity in human and animal learning environments. We start by implementing representative curriculum methods to confirm the inconsistency. We find, for example, that a method that helps by 6 percentage points (pp) on one corpus hurts by the same amount on another, and only uniform sampling is...
  </details>

- **2026-12-02** — Ela Đimoti, Zlatko Drmač — [Online DMD in the TQ Form: Updating and Downdating Rank-Revealing Truncation Without the Loss of Structure](http://arxiv.org/abs/2612.04071v1)
  <details><summary>📄 Abstract</summary>
  Dynamic Mode Decomposition (DMD) is a widely used data-driven method for approximating the Koopman operator associated with nonlinear dynamical system and for extracting spectral information that reveals the structure of the underlying dynamics. In its standard batch form, computation of the DMD matrix involves the SVD of the full data matrix, which is impractical when snapshots arrive continuously and the underlying dynamics drift over time. Online (streaming) DMD avoids recomputation by updati...
  </details>

- **2026-12-02** — Karl Hammar, Moritz Schauer, Adam Andersson et al. — [Low-Variance Importance Sampling for Discretely Observed Stochastic Differential Equations](http://arxiv.org/abs/2612.04057v1)
  <details><summary>📄 Abstract</summary>
  We study how to train neural approximators of Doob's $h$-transform as proposals for importance sampling in continuous-discrete state-space models (CD-SSMs). Several idealized variational training objectives that admit the posterior as an optimum exist in the literature for characterizing Doob's drift. However, it is less clear how their implementable versions perform in terms of proposal quality. We address this by organizing representative objectives within an exponential-arc family and benchma...
  </details>

- **2026-12-02** — Xuan Dong, Zhe Han, Tianhao Niu et al. — [Beyond Static Policies: Deployment-Time Intelligence Across the Execution Timeline of Vision-Language-Action Models](http://arxiv.org/abs/2612.03897v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models map visual observations and language instructions into executable robot actions. Recent progress has mainly strengthened the underlying policy through larger models, broader data, stronger pretraining, and more expressive action representations. However, reliable closed-loop deployment depends not only on the learned observation-to-action mapping, but also on how the policy is invoked, guided, evaluated, and updated as observations and feedback unfold. Existin...
  </details>

- **2026-12-02** — Riccardo D'Ercole, Kaushik Pillalamarri, Eva Gmelich Meijling et al. — [PhiLiveBench: Benchmarking LLMs in Agentic Frameworks for Earth Observation](http://arxiv.org/abs/2612.03735v1)
  <details><summary>📄 Abstract</summary>
  Earth Observation (EO) workflows require agents to retrieve heterogeneous data, coordinate specialised tools, execute multi-step analyses, and interpret scientific outputs. Yet existing benchmarks often rely on static environments or evaluate execution trajectories and final answers separately, limiting their ability to assess the reliability of agents operating on real-world EO resources. We introduce PhiLiveBench, a benchmark of 261 human-validated tasks supported by a Model Context Protocol (...
  </details>

- **2026-12-02** — Zihao Chen, Frédéric Li, Falco Lentzsch et al. — [MedInstructBench: Vision-Audio-Language Benchmark Towards Procedural Step Segmentation and Captioning in Medical Instructional Videos](http://arxiv.org/abs/2612.03656v1)
  <details><summary>📄 Abstract</summary>
  Medical instructional videos are one of the main ways to learn health-related procedures. Yet, understanding them requires more than recognizing what is shown: a procedure unfolds as a sequence of steps that may be demonstrated on screen, spoken in narration, or shown as on-screen text, each at a precise moment in time. Existing medical video benchmarks focus on answer localization or vision-only captioning, and lack both a precise, modality-aware definition of a procedural step and training dat...
  </details>

- **2026-12-02** — Thu-Huong Vu, Christian Bizer — [Web-to-Table: A Comparison of RAG Pipelines for Web-based Table Completion](http://arxiv.org/abs/2612.03623v1)
  <details><summary>📄 Abstract</summary>
  Tables that describe entities by their attributes are a common way to collect and compare information, but the values needed to fill such tables are often spread over web pages that differ in format, recency and reliability. Retrieval-augmented generation (RAG) can fill table cells from the live web and link every value to the evidence that supports it, yet it is unclear how retrieval for this task is best organised. We compare three RAG pipelines within Web-to-Table, an evaluation framework in ...
  </details>

- **2026-12-02** — Hye-young Kim, Seongmin Park, Jongwuk Lee — [Intent-guided Semantic Regularization for LLM-enhanced Sequential Recommendation](http://arxiv.org/abs/2612.03208v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM)-enhanced Sequential Recommendation (SR) leverages rich item semantics to alleviate the long-tail problem. A prominent paradigm, LLM-as-Extractor, initializes item embeddings in SR models with LLM-generated representations, offering both efficiency and performance gains. However, existing methods have two limitations: (i) LLM semantics gradually deteriorate during behavior-driven training, and (ii) item-level representations fail to capture higher-level user intents sha...
  </details>

- **2026-12-02** — Hyunjun Jeon, Dongha Lim, Kunwoong Kim et al. — [DoG: Sniffing Out Overconfidence in LLM Agents via Post-hoc Trajectory Restructuring](http://arxiv.org/abs/2612.03206v1)
  <details><summary>📄 Abstract</summary>
  The overconfidence of Large Language Model (LLM) agents poses a critical challenge to their reliable deployment for complex, high-stakes tasks. Current confidence estimation methods predominantly treat agent execution as a flat, time-ordered sequence. This oversimplification fundamentally fails to capture the complex logical dependencies, branching paths, error propagation, and tool interactions inherent in agentic reasoning. To address this, we introduce DAG of Grounds (DoG), a novel method for...
  </details>

- **2026-12-02** — Vignesh Rajagopal, Rohan Chandra — [BOLT: Behavior Mode Learning Without Retraining Controllers for Heterogeneous Robots in Highly Unstructured Environments](http://arxiv.org/abs/2612.03153v1)
  <details><summary>📄 Abstract</summary>
  A typical approach to robot locomotion in highly unstructured environments is to retrain (or finetune) them for every scenario. Retraining, however, is not always possible or even successful. This is because even though retraining manages to bridge the sim2real gap which helps address robustness and perception-related issues, it does not enable a robot to execute entire behavior modes that it did not see during retraining. For example, a walking humanoid robot would only be retrained across a va...
  </details>

- **2026-12-01** — Kehan Li, Kun Xiang, Zesen Cheng et al. — [Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning](http://arxiv.org/abs/2612.02557v1)
  <details><summary>📄 Abstract</summary>
  We introduce Neso, a family of open-weight robot-use agent (RUA) with 4B and 27B variants for closed-loop robot manipulation. Both models issue end-effector commands directly from task instructions, visual observa- tions, and robot state. We train Neso-27B through simulated interaction on LIBERO-Spatial tasks, without expert demonstrations or external action policies. To facilitate efficient reinforcement learning (RL) for Neso-27B, we devise Neso-RL that uses a tree-structured curriculum to acc...
  </details>

- **2026-12-01** — Aurelien Pelissier — [Certify the decision, not the outcome: Bayesian experimental design on search graphs](http://arxiv.org/abs/2612.02877v1)
  <details><summary>📄 Abstract</summary>
  An initial action can be optimal without its best continuation being known. Conventional Monte Carlo tree search duplicates shared continuations when unfolding graphs into trees, while naive transposition handling can compromise convergence guarantees. Bayesian optimization typically targets optimal outcomes rather than the commitments that preserve access to them. We introduce Joint Root Certification, a framework for establishing that an initial commitment retains access to an ε-optimal outcom...
  </details>

- **2026-12-01** — Haoyu Wang, Xiannan Li, Liuyang Bian et al. — [Prediction Can Benefit Understanding: Visual Prediction as Complementary Supervision for Video LLMs](http://arxiv.org/abs/2612.02876v1)
  <details><summary>📄 Abstract</summary>
  Learning to predict visual content that is not observed is a powerful source of self-supervision, yielding strong video representations. Video large language models (video LLMs), however, are trained almost entirely with language supervision; in the standard recipe, the video serves only as input and is never itself predicted. Prior work has unified visual generation and understanding in single models, yet whether such a visual prediction objective benefits understanding has not been systematica...
  </details>

- **2026-12-01** — Brian Wright — [LLM-Compiled Wiki versus RAG for Classroom Question Answering](http://arxiv.org/abs/2612.02851v1)
  <details><summary>📄 Abstract</summary>
  LLMs are increasingly deployed as course-specific tutors, but their usefulness depends on grounding in vetted course materials that change during the semester. Our prior work built a multimodal retrieval-augmented generation, or RAG, system for a machine learning course, DS3001 Foundations of Machine Learning, and found that retrieval improved grounding but that fixed retrieval strategies were suboptimal, since performance depended on question specificity and context composition. That result mot...
  </details>

- **2026-12-01** — Nathalie Claire Chang, Yehonathan Litman, Xiaoxuan Ma et al. — [4DAnything: Generalizable Feed-Forward 4D Reconstruction In-The-Wild](http://arxiv.org/abs/2612.02443v2)
  <details><summary>📄 Abstract</summary>
  We present 4DAnything, a feed-forward generative model that reconstructs complete 4D object geometry, appearance, deformation, and camera-space transformation from casually captured monocular videos. While optimization-based methods can reconstruct dynamic objects from real-world videos, they require costly per-sequence optimization; conversely, feed-forward alternatives enable efficient inference, but learn only from synthetic 4D assets and do not recover the object's camera-space motion, limit...
  </details>

- **2026-12-01** — Jinming Zhang, Haoyang Li, Wei Rao et al. — [DStyle: Reference-Guided Transfer of Real-World Acoustic Conditions for Robust Speech Processing](http://arxiv.org/abs/2612.01480v2)
  <details><summary>📄 Abstract</summary>
  The deployment of robust speech processing systems in real-world environments is fundamentally hindered by the persistent domain mismatch between simulated training data and target acoustic conditions. While simulated corruptions offer scalable supervision, they fail to capture the complex, entangled acoustic characteristics of real-world recordings; conversely, real recordings lack the paired clean sources and task-specific labels required for supervised learning. We address this dilemma throug...
  </details>

- **2026-12-01** — Madhav Sunil, Tasneem AS — [GovernRAG: Governance of Retrieval and Response Generation](http://arxiv.org/abs/2612.02208v1)
  <details><summary>📄 Abstract</summary>
  Industrial maintenance assistants use Retrieval-Augmented Generation (RAG) to answer questions from equipment manuals, standard operating procedures, inspection reports, and troubleshooting records. Access-aware retrieval, document versioning, evidence tracking, grounding checks, and abstention address individual failure modes, but do not jointly preserve the scope of a human deployment approval as sources and their derived indexes change. GovernRAG introduces a governance layer with two contrac...
  </details>

- **2026-12-01** — Chengwei Xia, Fan Ma, Ruijie Quan et al. — [Response-aware trigger injection for MLLM copyright tracking](http://arxiv.org/abs/2612.01889v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) are increasingly fine-tuned for domain-specific applications, but such customization makes it challenging to trace the origin and verify the ownership of derivative models. Existing copyright tracking methods typically optimize triggers by adversarially updating the entire model, without considering the heterogeneous functional roles of different layers and parameters. Such global optimization may introduce perturbations unrelated to stable response mecha...
  </details>

- **2026-12-01** — Sercan Karakaş, Yusuf Şimşek — [Not All Evidence Is Equal: Source-Sensitive Calibration in Large Language Models](http://arxiv.org/abs/2612.02065v1)
  <details><summary>📄 Abstract</summary>
  Large language models are increasingly used in settings where information must be evaluated not only for content, but also for reliability. This paper introduces a human-grounded evaluation of source-sensitive calibration in Turkish and English.\footnote{All data and code are available at: https://github.com/ysufsimsek/Not-All-Evidence-Is-Equal-Source-Sensitive-Calibration-in-Large-Language-Models/tree/main} Across hearer-side uptake tasks, we manipulate source reliability while holding proposit...
  </details>

- **2026-12-01** — Dolly Sah, Tanmay Sah, Harshul Jain et al. — [EnterpriseSim: A Transactional Gym and Benchmark for AI Agent Reliability](http://arxiv.org/abs/2612.01881v1)
  <details><summary>📄 Abstract</summary>
  Most AI agent benchmarks test agents in single-actor settings. If an agent calls tools and closes a ticket, it passes. Production enterprise systems behave differently. An agent can satisfy a user's request while breaking the database, such as duplicating a refund after a network timeout, overwriting a concurrent security patch, or acting on a frozen account. To solve this problem, we introduce EnterpriseSim, an open-source, PostgreSQL-based gym of 83 tasks (30 single-incident, 53 with 2+ hazard...
  </details>

- **2026-12-01** — Yuxin Yang, Sizhong Qin, Wenjun Zhuang et al. — [HouseBench: Would You Live in a Generated Floor Plan?](http://arxiv.org/abs/2612.01873v1)
  <details><summary>📄 Abstract</summary>
  Floor-plan generators have progressed from GANs to diffusion and language models, yet whether the generated plans are genuinely rational and usable remains unsettled. Two limitations hinder this: conventional metrics rely on ground-truth (GT) similarity and miss fatal rationality defects such as unreachable rooms, while inconsistent inputs and test sets preclude fair comparison. We therefore introduce HouseBench, a benchmark for generative residential floor plans. Its dataset extracts 300 dwelli...
  </details>

- **2026-12-01** — Jie Deng, Dan Liu, Libo Zhang — [PerturbAlign: Adaptive Multi-Reference Learning for Cell Perturbation Response Prediction with LLMs](http://arxiv.org/abs/2612.01864v1)
  <details><summary>📄 Abstract</summary>
  Cell perturbation response prediction asks how gene expression changes after a genetic or chemical intervention. LLM-based methods cast this task as conditional gene-sequence generation, but destructive transcriptomic profiling yields independently sampled control and perturbed populations without observed cell-level counterfactual pairs. Fixing one randomly sampled, condition-matched response for each control turns an arbitrary correspondence into token-level supervision, introducing pairing bi...
  </details>

- **2026-12-01** — Shanchen Pang, Junyi Li, Chenhao Zhang et al. — [AlignKV: Exact Evidence Recovery via Future-Use Distillation and Block-Aligned KV Selection](http://arxiv.org/abs/2612.01782v1)
  <details><summary>📄 Abstract</summary>
  KV cache compression reduces the memory footprint and memory-access overhead of long-context LLM inference while often preserving aggregate inference quality. Most existing methods rely on hand-crafted heuristics, such as accumulated attention scores or fixed positional rules, to estimate token importance and evict low-value tokens. However, our empirical analysis shows that token-level retention decisions can disrupt the continuity of critical evidence, leaving low-redundancy spans incomplete a...
  </details>

- **2026-12-01** — George Kaissis, Florian A. Hölzl — [Mighty Models, Terrible Teammates](http://arxiv.org/abs/2612.01514v1)
  <details><summary>📄 Abstract</summary>
  Today's leading AI models excel at solo problem-solving, yet collaborative work still breaks down over poor communication and under-informing, a friction human users increasingly feel and downstream models suffer from directly. Pairing seven frontier models across four collaborative engineering tasks with private constraints (702 live episodes, 4,042 pairwise teammate preferences and 2,560 mid-task dropout handoffs), we isolate under-informing (giving a partner less information than the exchange...
  </details>

- **2026-12-01** — Dahyun Jung, Jaehyung Seo, Heuiseok Lim — [Mitigating Knowledge Conflicts in Retrieval-Augmented Generation via Inference-Time Representation Editing](http://arxiv.org/abs/2612.01132v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-Augmented Generation (RAG) has been widely adopted to enable Large Language Models (LLMs) to ground their responses in external knowledge sources. Nonetheless, recent studies show that conflicts between the retrieved external knowledge and the model's parametric knowledge can lead to hallucinatory outputs, and this problem is exacerbated when the retrieved documents contain noise. In this work, we propose Conflict-Aware Representation Editing (CARE), an inference-time representation ed...
  </details>

- **2026-12-01** — Shan You, Fei Wang, Wenhao Li et al. — [Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents](http://arxiv.org/abs/2612.00978v1)
  <details><summary>📄 Abstract</summary>
  General-purpose agents excel at reasoning, planning, and tool use, yet reliable physical task completion remains challenging. World-action models (WAMs) can bridge this gap, but physical capability alone does not make them reliably accessible to an agent. We identify steerability as a core WAM requirement in agentic systems: correctly executing the current instruction across temporal granularities and under instruction updates. Pretraining steerable WAMs at scale faces two challenges: episode-le...
  </details>

- **2026-12-01** — Sesank Vardhan Arepalli, Ujval Irrinki, Rakesh Kumar Surapani et al. — [QDMAC: Query-Distribution Mask-Aligned Context for TabPFN](http://arxiv.org/abs/2612.00821v1)
  <details><summary>📄 Abstract</summary>
  Tabular foundation models accept missing values, but their labeled context may remain fully observed when deployment batches have unavailable feature panels. We introduce the Query-Distribution Mask-Aligned Context (QDMAC), a training-free tabular prior-data-fitted network (TabPFN) transformation that aligns context masks with an unlabeled query batch. QDMAC uses query masks but never query values or labels, assigns masks within label strata to avoid label shortcuts, and requires one TabPFN call...
  </details>

- **2026-12-01** — Chenghao Yue, Yu Luo, Yuanlong Zhang — [Controlled Attribution for Selective Visual Reinspection in Multimodal LLMs](http://arxiv.org/abs/2612.02370v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models typically apply one visual processing path to questions with sharply different evidence requirements. A localized second view can reveal small objects or text, but it can also add cost, remove global context, or induce a generic second-pass effect. Accuracy gains alone therefore leave the source of improvement ambiguous. We present a controlled study of selective visual reinspection for frozen multimodal models. Active utility records repairs of incorrect direct ...
  </details>

- **2026-12-01** — Tianwei Shen, Aleksandr Efitorov, Zixi Liu et al. — [FoundationFlow: Simple, Direct, and Zero-Shot Scene Flow Estimation](http://arxiv.org/abs/2612.02196v1)
  <details><summary>📄 Abstract</summary>
  Scene flow for embodied systems has to be precise, metric, and generalizable. Currently, no method achieves all three. We present FoundationFlow, a scene-flow model that, trained only on simulated data, performs strongly on out-of-distribution (OOD) benchmarks it was never trained on. To achieve this, we build the recurrent coarse-to-fine refinement over correlation volumes on top of frozen vision foundation models. To close the data gap in the missing regimes, we create the FoundationFlow Synth...
  </details>

- **2026-12-01** — Nathalie Claire Chang, Yehonathan Litman, Xiaoxuan Ma et al. — [4DAnything: Generalizable Feed-Forward 4D Reconstruction In-The-Wild](http://arxiv.org/abs/2612.02443v1)
  <details><summary>📄 Abstract</summary>
  We present 4DAnything, a feed-forward generative model that reconstructs complete 4D object geometry, appearance, deformation, and camera-space transformation from casually captured monocular videos. While optimization-based methods can reconstruct dynamic objects from real-world videos, they require costly per-sequence optimization; conversely, feed-forward alternatives enable efficient inference, but learn only from synthetic 4D assets and do not recover the object's camera-space motion, limit...
  </details>

- **2026-12-01** — Shaoyue Feng, Menglu Wang, Xinyu Chen et al. — [Velocity Re-estimation Amplifies Motion Forecasting Errors under Tracking Noise](http://arxiv.org/abs/2612.02303v1)
  <details><summary>📄 Abstract</summary>
  Motion forecasting benchmarks often use offline-refined agent histories, whereas deployed systems rely on online tracking. Using Motion Transformer (MTR) on the Waymo Open Motion Dataset, we investigate how velocity re-estimation amplifies tracking errors in motion forecasting. We construct a structured, temporally correlated synthetic corruption model, compare its induced velocity-error magnitudes with published detector velocity errors, and derive closed-form expressions for error propagation ...
  </details>

- **2026-12-01** — Martin Mladenov, Jihwan Jeong, Hubert Pham et al. — [Robust LLM-based User Simulation With Trained Latent-State Dynamics](http://arxiv.org/abs/2612.02238v1)
  <details><summary>📄 Abstract</summary>
  User simulators for training and evaluating LLM-based conversational agents must perform well off-policy (i.e., when facing novel agents). Recent work has argued that explicitly modeling user latent state can improve simulator fidelity and off-policy robustness, but treating that state as a latent variable in LLM-based user simulation faces challenges such as intractability and unidentifiability given observational data. Consequently, latent-state simulation has generally been approached heurist...
  </details>

- **2026-12-01** — Zhengyu Wang, Zuoqi Zhong, Ziqi Huang et al. — [Photonic Computing for General Tasks](http://arxiv.org/abs/2612.01918v1)
  <details><summary>📄 Abstract</summary>
  Photonic computing systems have attracted considerable interest due to their potential for high-speed, large-bandwidth, and energy-efficient operations. However, their application to complex tasks---such as large language models (LLMs), computer vision (CV), and signal processing---remains challenging, as these often require both high precision and large scale. Previous attempts to address these requirements have introduced substantial hardware overhead and are difficult to match the performance...
  </details>

- **2026-12-01** — Qifei Li, Jiaxu Cui, Nachuan Xing et al. — [Collaborative AI agents uncover compact symbolic patterns in human behaviour](http://arxiv.org/abs/2612.01742v1)
  <details><summary>📄 Abstract</summary>
  Discovering concise and generalizable mathematical laws governing human behaviour remains a fundamental challenge due to its inherent complexity, stochasticity, and contextual dependence. Although growing observational data offer unprecedented opportunities for equation discovery, identifying meaningful mathematical structures and validating their scientific significance remain difficult, particularly when ground-truth equations are unknown. Here we present HUME (Human Understanding through Mult...
  </details>

- **2026-12-01** — Chaoyi Chen, Qiange Wang, Zihan Wang et al. — [YiGraph: Enabling Autonomous Graph Data Analysis with Algorithm-centric Agentic Workflow Construction](http://arxiv.org/abs/2612.01727v1)
  <details><summary>📄 Abstract</summary>
  Due to the semantic complexity of graph data and the diversity of graph analysis algorithms, non-expert users struggle to effectively translate high-level business requests into executable graph analysis workflows. In particular, solving real problems typically requires a multi-stage workflow involving multiple graph algorithms and graph queries. This hinders the broader adoption of graph analytics algorithms. To bridge the gap between end users and graph analytics techniques, we present YiGraph...
  </details>

- **2026-12-01** — Francesco Corielli — [Prompt-Induced Residual Trajectories: A Schema-Free Framework for Latent Dimension Discovery with Large Language Models](http://arxiv.org/abs/2612.01493v1)
  <details><summary>📄 Abstract</summary>
  Quantitative social science, finance, and computational linguistics increasingly rely on Large Language Models (LLMs) to extract latent structural variables from large corpora of unstructured text. Most current pipelines treat the LLM as an automated coder, prompting the model to project texts onto discrete, researcher-authored taxonomies. While useful when categories are known ex ante, this practice represents a substantial underuse of modern Transformer architectures when the empirical goal is...
  </details>

- **2026-12-01** — Jinming Zhang, Haoyang Li, Wei Rao et al. — [DStyle: Reference-Guided Transfer of Real-World Acoustic Conditions for Robust Speech Processing](http://arxiv.org/abs/2612.01480v1)
  <details><summary>📄 Abstract</summary>
  The deployment of robust speech processing systems in real-world environments is fundamentally hindered by the persistent domain mismatch between simulated training data and target acoustic conditions. While simulated corruptions offer scalable supervision, they fail to capture the complex, entangled acoustic characteristics of real-world recordings; conversely, real recordings lack the paired clean sources and task-specific labels required for supervised learning. We address this dilemma throug...
  </details>

- **2026-12-01** — Věnceslav Chumchal, Jakub Koněrza, Jan Kočí — [Measuring an Autonomous Issue-to-Merge Pipeline in Production: Cost, Autonomy, and What the Instrumentation Missed](http://arxiv.org/abs/2612.01448v1)
  <details><summary>📄 Abstract</summary>
  Published cost figures for agentic software engineering are almost entirely benchmark-derived: they price generation on tasks with a known-good patch, no reviewer and no users. We report what an autonomous issue-to-merge pipeline costs to operate in production, over a five-month window against a live research data management application, triggered by a human applying a single issue label. Cost is reported as two figures because it was measured on two bases: \$961.24 billed per API key, plus \$25...
  </details>

- **2026-12-01** — Danyal Ahmed, John Zarka, Paul Janson et al. — [Spectral Control for LatentMoE](http://arxiv.org/abs/2612.01316v1)
  <details><summary>📄 Abstract</summary>
  Mixture-of-Experts (MoE) architectures increase model capacity while activating only a subset of parameters for each token. LatentMoE revisits this design by moving expert computation and communication to a lower-dimensional latent space, but its factorized expert path can become unstable at large scale. We observe that LatentMoE's effective expert weights are low-rank matrix products with factors shared across experts. This connects LatentMoE to low-rank pretraining of dense Transformers, where...
  </details>

- **2026-12-01** — Zhengxiang Wang — [Human-Centered Evaluation of Large Language Models: Multi-Problem Reasoning, Writing Competence, and Visual Referential Communication](http://arxiv.org/abs/2612.01089v1)
  <details><summary>📄 Abstract</summary>
  Evaluation is essential to understanding the capabilities and limitations of large language models (LLMs) and their multimodal variants. This dissertation advances human-centered evaluation through six studies of everyday yet foundational capabilities in human language use.   Part I tests whether LLMs can solve multiple classification or reasoning problems in a single context and remain robust to task reformulations. Across 18 benchmarks, models can often handle multiple problems from a single s...
  </details>

- **2026-12-01** — Soumitri Chattopadhyay, Yinzhu Jin, Basar Demir et al. — [UniMedMICS: Generalizing Training-free Universal Multimodal In-Context 3D Medical Image Segmentation](http://arxiv.org/abs/2612.01001v1)
  <details><summary>📄 Abstract</summary>
  In-context segmentation promises to segment novel structures from a single annotated exemplar, but existing methods remain brittle for 3D medical volumes, especially under cross-domain and cross-modal shifts. We introduce UniMedMICS, a training-free framework for universal multimodal in-context 3D medical image segmentation. Our key idea is to disentangle contextual prior generation from final mask prediction: instead of directly transferring support-query correspondences into a segmentation out...
  </details>

- **2026-12-01** — Ankur Verma, Ankit Raj — [New Product Forecasting in CPG & Retail](http://arxiv.org/abs/2612.00936v1)
  <details><summary>📄 Abstract</summary>
  New products have no past, yet planners must commit stock before their first season. Our system routes every item by lifestage and gives it a credible history. Items with no sales borrow a frequency-aware 90-day history from lifestage cohorts (first 60 days, first 90 days, existing) matched on a relaxing dimension hierarchy and bounded by three robust guards. Items with less than a season of sales receive a synthetic year from ranked analogues, scored on hierarchy, price, cost band, level, shape...
  </details>

- **2026-11-30** — George Nehma, Madhur Tiwari — [Recoverability-Constrained Reach-Avoid Reinforcement Learning (R3L)](http://arxiv.org/abs/2612.00249v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) control systems have experienced tremendous success in application and problem complexity in the last few years, as such safe RL is an integral part of moving these control systems further toward real-time, trusted deployment. A state-of-the-art method for achieving trusted and theoretically guaranteed safety is Hamilton-Jacobi reachability analysis. Its application within reach-avoid (RA) games have enabled RL agents to learn recoverable sets from which the agent is ...
  </details>


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 13 papers

- **2026-12-02** — Mayur Kubavat — [svlang-sdk: A Zero-Dependency Multi-Domain Compiler SDK for Modular VLSI Frontend Verification and EDA](http://arxiv.org/abs/2612.03431v1)
  <details><summary>📄 Abstract</summary>
  VLSI frontend flows parse the same chip five times across SystemVerilog, UPF, SDC, SystemRDL/IP-XACT, and SystemC. Disconnected tools maintain separate elaboration graphs, cache stale state, and expose unstable C++ ABIs or text dumps, forcing brittle glue scripts while IDEs and AI agents stall on full-chip re-elaboration and megabyte JSON payloads.   We present svlang-sdk, a 73,892-line zero-dependency C++23 (-fno-exceptions -fno-rtti) hardware compiler spine and frozen C11 SDK (libsvlang_sdk_c)...
  </details>

- **2026-12-02** — Wenshui Luo, Jialiang Tang, Jie Yang et al. — [Distilling Model-Inherent Reasoning Circuit for Large Language Models](http://arxiv.org/abs/2612.03091v1)
  <details><summary>📄 Abstract</summary>
  Knowledge Distillation (KD) is widely adopted to compress Large Language Models (LLMs) by aligning the output distributions of teacher model and student model. However, output matching alone does not explicitly characterize the internal computations reflecting the teacher's reasoning capability, and directly aligning the representations of paired Transformer components risks disrupting the student's intrinsic reasoning pattern. To address these limitations, we propose model-inherent Reasoning Ci...
  </details>

- **2026-12-02** — Jinhao Li, Xinche Zhang, Shanghong Xie et al. — [Plan Where You Land: Closed-Loop Adaptation for Hierarchical World Models](http://arxiv.org/abs/2612.04158v1)
  <details><summary>📄 Abstract</summary>
  Hierarchical latent world models plan long-horizon behaviour by letting a high level propose subgoals that a low-level planner pursues. Because the high level is trained offline, it learns where the demonstrator goes, not where the agent's own low-level planner lands. We call this mismatch the competence gap, prove that offline data cannot identify it once the agent leaves the demonstrations' support, and find it in both HWM-style hierarchies and H-JEPA, where subgoals miss the agent's actual la...
  </details>

- **2026-12-02** — Moshe Amitay, Efrat Lifshitz, Talia Yeshua — [SliceHeads: A Python Package for Benchmarking Classification Heads on Frozen 2D Vision Foundation Model Embeddings for Volumetric Medical Imaging](http://arxiv.org/abs/2612.03422v1)
  <details><summary>📄 Abstract</summary>
  Frozen two-dimensional (2D) vision foundation models such as DINO make it practical to represent a three-dimensional (3D) computed tomography (CT) or magnetic resonance imaging (MRI) scan as a variable-length sequence of slice embeddings rather than a voxel volume, avoiding end-to-end training of a fully 3D encoder. However, comparing diverse aggregation strategies under a unified, reproducible pipeline remains challenging. We present SliceHeads, an open-source Python framework for benchmarking ...
  </details>

- **2026-12-02** — Pranav Dhiran, Venkatesan Nadimuthu, Vedant Maheshwari et al. — [Navigate, Don't Generate: Making AI Mediated Access to Public Agricultural Data Citizen-Auditable](http://arxiv.org/abs/2612.03395v1)
  <details><summary>📄 Abstract</summary>
  Agricultural decisions such as variety selection, fertilizer dosing, and scheme eligibility directly affect farmers' yields and livelihoods. Farmers increasingly turn to LLM-based assistants for these high-stakes decisions. However, these systems are stochastic, prone to hallucinations, and provide no claim-level provenance for their outputs. Retrieval augmentation grounds answers in documents but does not enforce structured constraints on eligibility, location, or source validity. We present In...
  </details>

- **2026-12-02** — Yicheng Tao, Yitian Wang, Haotian Liu et al. — [LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems](http://arxiv.org/abs/2612.03355v1)
  <details><summary>📄 Abstract</summary>
  While latent communication allows agents built on large language models to exchange hidden states or key-value caches instead of decoded text, its advantage over single-model inference and text communication remains unclear. Although existing studies report accuracy gains and speedups, these gains are difficult to interpret, primarily because the evaluations lack consistent reference baselines, unified cost accounting, and causal attribution of message content. In this study, we introduce \textb...
  </details>

- **2026-12-02** — Yuya Kawakami, Kwan-Liu Ma — [How, Not What: Attributing Downstream Predictions to Named Concepts in Geospatial Foundation Model Embeddings](http://arxiv.org/abs/2612.03331v1)
  <details><summary>📄 Abstract</summary>
  Geospatial foundation models (GFMs) are increasingly used as frozen representations for downstream prediction, but their embedding dimensions lack direct physical meaning, making standard feature attribution difficult to interpret. We introduce Geospatial Concept Attribution (GCA), a method for explaining not what GFM embeddings encode, but how trained models use them to make predictions. GCA re-expresses expected gradients along Geospatial Concept Vectors (GCVs), directions fitted from labeled ...
  </details>

- **2026-12-02** — Ming Zhang, Changhao Jiang, Yifei Cao et al. — [VALIGN: A Corpus-to-Behavior Framework for Predicting Multilingual LLM Value Responses](http://arxiv.org/abs/2612.03227v1)
  <details><summary>📄 Abstract</summary>
  Value benchmarks measure outputs but rarely connect them to pretraining evidence. We introduce VALIGN, a framework that estimates question-conditioned corpus stance through full-corpus lexical counting, reservoir sampling, stance judgment, and multilingual pooling. Pairing six BLOOM checkpoints with ROOTS, we show that measured corpus stance predicts model response distributions beyond question text, raising cross-fitted $R^2$ from 0.389 to 0.619, and beyond a consensus prior elicited from three...
  </details>

- **2026-12-02** — Shrey Shah, Rohith Kukkala — [Local Affine Quantization for KV Caches: From Shared Ranges to Prediction Error](http://arxiv.org/abs/2612.03029v1)
  <details><summary>📄 Abstract</summary>
  Local four-bit KV-cache quantization preserves language-model quality on some models and fails severely on others. Across eight models, we find small value penalties but widely varying key sensitivity. We investigate a source of this variation: persistent channel offsets that consume a shared key range. A fixed offset cancels in exact softmax attention, yet rounding can turn it into position-varying error that changes relative logits. Native-key measurements show that rare rounding-code changes ...
  </details>

- **2026-12-01** — Felix Baastad Berg, Ulrik Unneberg — [Auditing Geometric Change in Grokking: Centroid Configuration versus Within-Class Geometry](http://arxiv.org/abs/2612.02402v1)
  <details><summary>📄 Abstract</summary>
  Geometric statistics often change when networks grok, but a global measurement does not show whether the classes moved apart or the geometry within classes changed. We separate these effects by writing each activation as a class centroid (the class mean) plus a within-class residual, then intervening on and recombining the two components: we move only the centroids while keeping every residual fixed (the centroid intervention), and we combine centroids from one training checkpoint with residuals...
  </details>

- **2026-12-01** — Harshul Jain, Parv Khatri, Tanya Sah et al. — [Silent Blending in Cross-Paradigm Health Agents: Paradigm-Aware Retrieval for Disclosing Disagreement Across Allopathic, Ayurvedic and Fitness Knowledge](http://arxiv.org/abs/2612.01547v1)
  <details><summary>📄 Abstract</summary>
  Health questions often span allopathic medicine, Ayurveda and fitness advice. An agent that retrieves from all three can merge their disagreeing positions into one confident answer without saying so; we call this silent blending. We test whether tracking each passage's paradigm helps disclose it. We build a 710-chunk provenance-tagged corpus and a frozen 315-question test set (87 with disagreeing paradigms); an LLM judge detects disagreement and a selective policy discloses it. Against generic R...
  </details>

- **2026-12-01** — Weijia Han, Lisha Qu, Zhixu Du et al. — [TimeCanary: Randomized Training Data Attribution for Time Series Foundation Models](http://arxiv.org/abs/2612.00890v1)
  <details><summary>📄 Abstract</summary>
  Time series foundation models reuse large data collections, making the provenance of their forecasting ability increasingly difficult to assess. For data owners, accurate forecasts alone provide little evidence that a model learned from their released series. We introduce TimeCanary, a framework that randomly assigns secret marks before data release and tests whether training produces a preference for the assigned marks. A paired training design removes additive differences in mark difficulty sh...
  </details>

- **2026-12-01** — Bayley Knights, Erick Giovani Sperandio Nascimento — [A Multi-Agent Artificial Intelligence Platform for Integrating State-of-the-Art AI Forecasting Models in the Atmospheric Sciences](http://arxiv.org/abs/2612.00613v1)
  <details><summary>📄 Abstract</summary>
  Data-driven emulators of NWP, such as Pangu-Weather, FuXi, the ECMWF AIFS and Google WeatherNext2, now rival operational physics-based systems at a fraction of the inference cost, and Aurora extends the approach to particulate air pollution. Their outputs, however, are global gridded fields that need dedicated compute infrastructure, analysis-grade input data and domain expertise to use, so they rarely reach the people whose decisions depend on weather and air quality. Existing language-model sy...
  </details>


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 4 papers

- **2026-12-02** — Ran Chen, Xinyang Deng, Qianli Zhou et al. — [How Far Should Unlearning Go? Reference-Calibrated LLM Unlearning with Retain-Only Proxies](http://arxiv.org/abs/2612.03711v1)
  <details><summary>📄 Abstract</summary>
  Large language model unlearning aims to remove the influence of specific training data while preserving model utility, yet continued optimization can drive target preferences below the retain-only model's level, causing distributional overshoot. We propose Reference-Calibrated Unlearning, decoupling target-behavior estimation from training regulation. Specifically, LoRA Reference Construction (LRC) fine-tunes the base model on the retain set via LoRA to build a low-cost retain-only proxy referen...
  </details>

- **2026-12-02** — Vy Nguyen, Ziqi Xu, Jeffrey Chan et al. — [UnCommit: Unlearning Overcommitment to Reduce Hallucinations in Large Language Models](http://arxiv.org/abs/2612.03002v1)
  <details><summary>📄 Abstract</summary>
  Large language models often hallucinate, producing fluent yet incorrect answers rather than acknowledging uncertainty. A large body of prior work mitigates this problem by improving model capability and factual grounding, incorporating external evidence, and encouraging abstention under uncertainty. Despite these efforts, recent research suggests that, even with error-free training data and explicit abstention examples, models retain a persistent tendency to generate plausible but unsupported co...
  </details>

- **2026-12-01** — Ruihao Pan, Suhang Wang — [Looking Back to Forget: Self-Anchored Unlearning Along the Generation Trajectory of Diffusion Language Models](http://arxiv.org/abs/2612.02055v1)
  <details><summary>📄 Abstract</summary>
  Masked diffusion large language models (dLLMs) have advanced rapidly and now perform competitively with autoregressive (AR) models. However, machine unlearning for dLLMs remains underexplored. Most existing unlearning methods are designed for AR models and may not transfer directly. We show that naively adapting gradient ascent (GA) and negative preference optimization (NPO) by replacing the intractable likelihood with its evidence lower bound (ELBO) fails to achieve selective forgetting. The mo...
  </details>

- **2026-12-01** — Yuting Xu, Xiaokun Yang, Jian Liang et al. — [LaVA: Flexible Machine Unlearning through Learnable Vector Arithmetic](http://arxiv.org/abs/2612.01098v1)
  <details><summary>📄 Abstract</summary>
  Machine unlearning (MU) aims to remove the influence of specific data from a trained model without retraining from scratch. Existing approximate methods often operate in the full parameter space, making them prone to catastrophic degradation when the remaining data is limited. We propose Learnable Vector Arithmetic (LaVA), which decomposes unlearning into two task vectors -- a forgetting vector and a remaining vector -- obtained by subtracting the original model weights from models fine-tuned on...
  </details>


### 📂 agent-safety
*Agent 安全框架 / Agent Safety Frameworks* — 1 papers

- **2026-12-01** — Hugo O'Connor — [A Language for Composing Multi-Agent Protocols](http://arxiv.org/abs/2612.00741v1)
  <details><summary>📄 Abstract</summary>
  CBCL (from "The Common Business Communication Language" (McCarthy 1982)) is a language for agents to define, teach, and create distributed stateful objects at runtime within open, adversarial networks, without the requirement of a central authority or agreement upon the global order of messages. We formalise accountability as the capacity to fully recognise messages that violate an agreed protocol and to correctly attribute blame. Given the eventual delivery of signed messages to a common verifi...
  </details>


### 📂 benchmark
*安全评测与基准 / Safety Benchmarks & Evaluation* — 1 papers

- **2026-12-02** — Kensuke Nakamura, Wenhao Ding, Ran Tian et al. — [CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models](http://arxiv.org/abs/2612.03058v1)
  <details><summary>📄 Abstract</summary>
  Assessing the safety of autonomous driving policies requires evaluation in realistic scenarios with exposure to crashes and near-misses that are undesirable to collect at scale with production vehicle fleets. Physics-based simulation offers controlled, repeatable evaluation, but its usefulness depends on realistic models of surrounding-agent behavior. Driving world models can learn such behavior directly from observation data, yet models trained primarily on nominal driving often fail to reliabl...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 6 papers

- **2026-12-02** — Jaya Adithya Pavuluri, Ming Shen, Ben Zhou — [Generalist Terminal-Use Agents for Event Extraction in Aviation Accident Investigations](http://arxiv.org/abs/2612.04222v1)
  <details><summary>📄 Abstract</summary>
  Generalist terminal-use agents can operate over heterogeneous aviation investigation evidence, but converting that evidence into standardized safety codes remains difficult. We evaluate two model backbones across three harnesses on 134 NTSB cases, requiring agents to produce occurrence-code and phase-of-flight-code pairs from raw evidence without a fixed preprocessing pipeline. The strongest system reaches 40.54% tuple micro-F1. The gold-narrative ablation shows that substantial taxonomy-coding ...
  </details>

- **2026-12-02** — Suping Sun, Yelin Chen, Fanjin Zhang et al. — [ReproBoundary: How Reliably Can Coding Agents Reproduce AI Research Papers?](http://arxiv.org/abs/2612.03381v1)
  <details><summary>📄 Abstract</summary>
  Whether coding agents can reliably reproduce published research remains unclear. Evaluating this ability requires jointly verifying faithful experimental execution and result validity under resource constraints. We introduce ReproBoundary, a benchmark of 47 paper-reproduction tasks from seven AI conferences, constructed through a human-LLM-assisted pipeline that fixes execution requirements, resource budgets, and evaluation protocols. We verify required stages from execution traces and independe...
  </details>

- **2026-12-01** — Abdelrahman Ismael, Taner Cokyasar, Yantao Huang — [A Staged Framework for National-Scale Supplier Selection in Freight Agent-Based Models](http://arxiv.org/abs/2612.02654v1)
  <details><summary>📄 Abstract</summary>
  Freight agent-based models need establishment-level supplier-receiver relationships, but firm-to-firm shipment data are unavailable at national scale and a unified optimization is computationally intensive. This paper develops a five-stage framework that converts aggregate freight controls into an establishment-level trade network for United States domestic trade. The framework reproduces Freight Analysis Framework county origin-destination commodity flows and fits the Commodity Flow Survey ship...
  </details>

- **2026-12-01** — Ziyu Mao, Minghao Li, Daqian Ding et al. — [Canopy: Automatic Symbolic Verification for Large-Scale Security Protocols](http://arxiv.org/abs/2612.01099v1)
  <details><summary>📄 Abstract</summary>
  Symbolic protocol verification is undecidable in general. Therefore, even with automated verifiers such as Tamarin, hard proofs still require experts to provide proof guidance, i.e., search heuristics and helper lemmas, whenever automated proof search stalls.   We present Canopy, an agentic system that enables coding agents to automate verification in Tamarin. Given a protocol model and a target property, Canopy automatically produces a machine-checked proof, covering source lemma construction, ...
  </details>

- **2026-12-01** — Zikai Wang, Jaden Fried Fiotto-Kaufman, Adam Belfki et al. — [NNbench: Benchmarking White-Box Interpretability Systems](http://arxiv.org/abs/2612.00974v1)
  <details><summary>📄 Abstract</summary>
  White-box interpretability methods inspect and modify the internal activations of large language models (LLMs) to localize computations, monitor safety, and steer generation. Driven by strong community demand, several systems now bring such interpretability to production inference engines. However, our survey of 156 interpretability works (2017-2026) and 12 existing interpretability systems reveals a gap between today's system capabilities and workload requirements. To characterize this gap, we ...
  </details>

- **2026-12-01** — Mohsen Kaboli — [Physical AI through Touch: From Embodied Perception and Learning to Foundation and World Models for Robotic Manipulation](http://arxiv.org/abs/2612.00636v1)
  <details><summary>📄 Abstract</summary>
  Robotic manipulation requires the acquisition and regulation of physical interactions under uncertainty. This review develops an interaction-centric perspective on Physical AI in which tactile observations are generated by embodied actions, rather than treated as independent measurements of object identity. We connect contact mechanics and heterogeneous sensing with physical observability, interactive and predictive perception, sensorimotor learning, grasping, dexterous manipulation, foundation ...
  </details>


### 📂 other
*其他安全相关 / Other Security-Related* — 215 papers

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

- **2026-12-02** — Xiyao Deng, Zhiyang Deng, Xingyi Yang et al. — [UnboundRun: Real-Time Endless Parkour Worlds with 3D Visibility-Guided Memory](http://arxiv.org/abs/2612.02942v1)
  <details><summary>📄 Abstract</summary>
  Playable generative worlds must preserve the appearance of previously rendered surfaces across long-horizon revisits during real-time exploration -- a capability we call interactive appearance persistence. Evaluating this capability under real-time interaction requires trajectories that combine rapid, controllable actions with nonlinear motion and long intervals between visits. Benchmarks based on passive video, short rollouts, or gradual camera motion capture only part of this setting. To gener...
  </details>

- **2026-12-02** — Bin Han, Yao Zhu, Yufei Zhao et al. — [All or a Fake: A Case for Deceptive Security](http://arxiv.org/abs/2612.02931v1)
  <details><summary>📄 Abstract</summary>
  Communication security has traditionally pursued a single goal: the eavesdropper should learn nothing. This article argues for a second goal, deception, in which the eavesdropper obtains a plausible but wrong reading of the message. Honey encryption, honeypots, and physical-layer deception already apply a common principle: ignorance of a short key becomes a wrong reading of the whole message. Building on rate-distortion theory and honey encryption, we show that deception denies an eavesdropper w...
  </details>

- **2026-12-02** — Chengyang Li, Bai Xu, Chi Su et al. — [EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments](http://arxiv.org/abs/2612.04362v1)
  <details><summary>📄 Abstract</summary>
  Existing benchmarks for physical AI remain concentrated on a narrow range of robotic platforms and activities, limiting their ability to assess unfamiliar embodiment use in unexpected conditions. We introduce EmbodiVerse, the first large-scale benchmark focused on open-world embodiments and task scenarios. It comprises 1,000 tasks spanning 143 embodiments, derived from real-world scenarios and constructed through a comprehensive real-to-sim pipeline. Beyond ideal operating conditions, EmbodiVers...
  </details>

- **2026-12-02** — Chaoyue Song, Tianshi Cao, Kangxue Yin et al. — [Rover: Interaction-Preserving Video Reshooting](http://arxiv.org/abs/2612.04354v1)
  <details><summary>📄 Abstract</summary>
  Extending video reshooting from general scenes to object interactions requires preserving contact, motion, and object state across viewpoints. However, existing synchronized multi-view datasets offer limited coverage of interaction dynamics under diverse camera trajectories. We present Rover for interaction-preserving video reshooting. Our approach distills interaction and dynamics priors from a pretrained video generator through ObjAlive, a collection of 13.5K filtered videos produced via image...
  </details>

- **2026-12-02** — Scout Shan, Ding Li, Zhaoyang Lu et al. — [Cog-WM LHMM: Long-Horizon Mobile Manipulation with Explicit Memory and Predictive Supervision](http://arxiv.org/abs/2612.04008v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon mobile manipulation requires coordination between learned action skills, task context, and feedback about physical outcomes. We present Cog-WM Long-Horizon Mobile Manipulation (LHMM), a framework connecting an XR1 executor to a language-model planner, observation and motion tools, and explicit memory interfaces. The memory design separates frozen task experience, observed episode conditions, and tentative planner notes, with budgeted reads and validity rules. We report two empirical...
  </details>

- **2026-12-02** — Lin Qian, Yuehao Huang, Xinhai Li et al. — [ActiveMoMa: Distilling Verified Active Recovery for Efficient Agentic Mobile Manipulation](http://arxiv.org/abs/2612.03729v1)
  <details><summary>📄 Abstract</summary>
  Vision-language agents for mobile manipulation are increasingly distilled from frontier models into compact students for local deployment, yet prevailing training treats the teacher's reply to a failed skill as ground truth rather than as an untested answer. Executing candidate retries from saved simulator states reveals two obstacles: most failures of a distilled student admit no successful retry, and its teacher, which answers without execution, distinguishes them only weakly, so imitation mak...
  </details>

- **2026-12-02** — Dong Fang, Youjun Wu, Feixuan Huang et al. — [UA-WAM: Unified Action Representation For World Action Model](http://arxiv.org/abs/2612.03374v1)
  <details><summary>📄 Abstract</summary>
  Learning dexterous manipulation with world action models (WAMs) is limited by the scarcity of dexterous-hand data and their fragmentation across hardware designs, which hinder joint training across embodiments. We present UA-WAM, a WAM framework with an explicit, unified action representation for heterogeneous dexterous hands. This representation accommodates diverse robotic hands, even human-hand data in a shared space, enabling cross-embodiment training. Compared with a recent state-of-the-art...
  </details>

- **2026-12-02** — Sangoh Lee, Sangwoo Mo, Wook-Shin Han — [Rethinking Active Perception with Passive VLMs](http://arxiv.org/abs/2612.03306v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) excel at interpreting what they see, but the evidence a question needs is often out of view, e.g., inside a closed container or behind an occluding object. Active perception acquires such missing evidence, yet choosing an informative action requires anticipating a view not yet seen. This choice often comes from an exploration strategy developed separately from the model that interprets observations. We show that pretrained VLMs already know how to explore, and ident...
  </details>

- **2026-12-02** — Shijie Zhou, Zhuoxin Liu, Bin Zhu et al. — [RCVA: Reality-Consistent Visual Augmentation for Trajectory-Compatible Task Transfer and Instruction Grounding in VLA Models](http://arxiv.org/abs/2612.03293v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models have achieved strong performance in robotic manipulation, yet adapting them to new tasks remains constrained by costly real-world demonstrations. We introduce trajectory-compatible instruction generalization, leveraging knowledge-rich image editing foundation models to transform observations and instructions for target tasks while preserving action trajectories. However, directly applying such models suffers from physically inconsistent interactions and synthe...
  </details>

- **2026-12-02** — Xiwen Chen, Zelin Li, Zhiruo Zhou et al. — [MetricBridge: Metric State Readout from a Frozen Embodied Model for Multi-Embodiment Manipulation](http://arxiv.org/abs/2612.03290v1)
  <details><summary>📄 Abstract</summary>
  Robot manipulation depends on metric state: object and end-effector positions and orientations in physical units. Vision-language-action models encode this information in latent features, making state errors difficult to measure or link to failures. We present MetricBridge, the first metric state interface between a frozen embodied vision-language model and a shared multi-embodiment policy. A lightweight readout head estimates state from the frozen model's features. A dynamics prediction module,...
  </details>

- **2026-12-02** — Guochen Xu, Xuyuan Li, Yushen Huang et al. — [Situated Learning: Grounding Actions in Task Context](http://arxiv.org/abs/2612.03264v1)
  <details><summary>📄 Abstract</summary>
  Robot demonstrations encode actions together with the local goals, contact relations, and physical conditions that connect successive operations. Recovering this structure from continuous, multi-view recordings is difficult because decisive evidence is brief and demonstrations may follow different task paths. We introduce Situated Learning, a demonstration-driven framework that learns task structure to guide skill preparation and execution. From demonstrations without phase annotations, it const...
  </details>

- **2026-12-02** — Mengfan Liu, Dianyu Yin, Bi-Ke Zhu et al. — [Learning Cross-Semantic Force Residuals for Whole-Body Humanoid Manipulation](http://arxiv.org/abs/2612.03218v1)
  <details><summary>📄 Abstract</summary>
  Effective use of force feedback is essential for reliable humanoid manipulation under uncertain interaction conditions. However, existing methods often use raw force inputs or focus on force constraints, but rarely extract task-agnostic, explicitly supervised force semantics. To address this limitation, we propose SomaForce-Cross, a shared force-adaptation framework that augments frozen controllers with residual action corrections. The framework fuses explicitly supervised direction and magnitud...
  </details>

- **2026-12-02** — Heekyung Lee, Zirui Wang, Fiona Ryan et al. — [Measuring Agentic Physical Reasoning](http://arxiv.org/abs/2612.03204v1)
  <details><summary>📄 Abstract</summary>
  Recent vision-language models (VLMs) are emerging both as high-level planners and low-level executors for robotics. Prior work has tackled benchmarking physical perception and end-to-end manipulation, but neither captures how physical perception translates into action. We introduce APRO, a unified simulator-grounded evaluation suite that evaluates agentic physical reasoning through three regimes: (1) Inferring physical properties, (2) Predicting from experience, and (3) Adapting through active p...
  </details>

- **2026-12-02** — Takumi Majima, Takayuki Nishio — [Language-Guided Vision-Token Selection for Communication-Efficient Split Inference of Vision-Language-Action Models](http://arxiv.org/abs/2612.03186v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models are too large to run continuously on a mobile robot, which makes split inference attractive: the robot keeps the vision encoder and offloads the large language model (LLM) and action head to an edge server. In this split, the vision tokens produced on the robot must be transmitted at every inference, and this traffic hinders split inference. This paper addresses this problem by selecting, before transmission, only the vision tokens relevant to the language ins...
  </details>

- **2026-12-02** — Zhongjin Luo, Haiyang Sun, Naiyu Fang et al. — [DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation](http://arxiv.org/abs/2612.03165v1)
  <details><summary>📄 Abstract</summary>
  Large-scale demonstration datasets and standardized benchmarks have advanced gripper-based manipulation, yet extending this progress to dexterous hands requires resources that capture fine-grained hand-object interactions within functional tasks. Script-based generators require task-specific engineering, while teleoperation incurs substantial operator effort, limiting the behaviors available for learning and evaluation. We introduce DexUnison, a simulation benchmark comprising 100 tabletop tasks...
  </details>

- **2026-12-02** — Aathman Tharmasanthiran, Robin M. A. Eshraghi, Jayanth Srinivasa et al. — [ANCHOR: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation](http://arxiv.org/abs/2612.02981v1)
  <details><summary>📄 Abstract</summary>
  End-to-end vision-language-action (VLA) policies entangle high-level semantic reasoning with embodiment-specific motor control, leading to severe performance drops under scene layout or robot morphology shifts. Modular tool-calling agents decouple low-level control, yet still rely on foundation models to track task state in text transcripts, judge visual groundings, and dispatch irreversible physical motions. We contend that dependable zero-shot robot autonomy depends on moving these executive r...
  </details>

- **2026-12-02** — Chunqing Zhong, Tinggui Zhang — [Probabilistic Conversion and Distillation of Block Coherent States under Strictly Block-Incoherent Operations](http://arxiv.org/abs/2612.02964v1)
  <details><summary>📄 Abstract</summary>
  Block coherence extends standard quantum coherence to a block structure composed of orthogonal subspaces, and is an important resource in quantum information processing. We study the probability transformation of pure block coherent states under strict block incoherent operations, as well as the problem of single-pass distillation of the target pure state from a mixed state. We find that the pure state transformation can be achieved with a non-zero probability if and only if the block coherence ...
  </details>

- **2026-12-02** — Junhyeok Lee, Yuseong Cheon, Sangwoo Han et al. — [PIVOT: Part-Wise Identification of Volume-Aware Density for Articulated Objects](http://arxiv.org/abs/2612.02921v1)
  <details><summary>📄 Abstract</summary>
  Articulated objects (e.g., laptops, scissors, sunglasses) are common in daily life, and robot policies that manipulate them are increasingly trained in simulation. These policies transfer to the real world only when the simulated objects behave like the real ones, which requires assets that are accurate not only in appearance, geometry, and articulation, but also in physical properties such as volume and density. However, existing vision-based methods, including vision-language models (VLMs), in...
  </details>

- **2026-12-02** — Hyunseo Yang, Byungwoo Jeon, Jinheon Baek et al. — [Grounded Policy Learning for Computer Use Agents](http://arxiv.org/abs/2612.04357v1)
  <details><summary>📄 Abstract</summary>
  Multi-modal large language models have given rise to computer use agents (CUAs) that perceive screenshots and operate real desktop applications over long horizons. However, these agents frequently take actions that are plausible for the task at hand but not grounded in the given screen. We attribute this behavior to imitation learning on human demonstrations, in which nearly every action has its intended effect. The agent can therefore predict the next action from the instruction and its previou...
  </details>

- **2026-12-02** — Sounak Banerjee, Deepak Edakkattil Gopinath, Bonnie Yang et al. — [Inferring cognitive profiles with cognition-conditioned deep inverse planning](http://arxiv.org/abs/2612.04336v1)
  <details><summary>📄 Abstract</summary>
  Bounded rationality proposes that humans think and act as best they can given limited cognitive resources. For example, to solve complex problems, people routinely engage in subtasking, in which they chain together solutions to simpler subtasks. But the boundedly rational solution to a task depends on a person's cognitive profile, the individual factors that determine what they find rewarding or cognitively effortful. This makes it hard to use bounded rationality to analyze human behavior in nat...
  </details>

- **2026-12-02** — Yangchengyu Zhou, Yuhang Zhou, Lisha Ji et al. — [Who Should Share a Scale? Correction-Aware Token Regrouping for Multimodal KV Cache Quantization](http://arxiv.org/abs/2612.04275v1)
  <details><summary>📄 Abstract</summary>
  Deploying vision-language models (VLMs) on memory-constrained GPUs motivates extremely low-bit KV cache quantization. In block-wise quantization of cached keys, the tokens in a block share a scale, so a single token can enlarge the quantization step size of the entire block, and the same key is reconstructed more or less accurately depending on which tokens share its block. This raises a central question: who should share a scale? Grouping by sequence position or key similarity does not account ...
  </details>

- **2026-12-02** — Valerian Demaurex, Chesson Sipling, Massimiliano Di Ventra — [Efficient ground-state search of fully connected spin glasses with memcomputing](http://arxiv.org/abs/2612.04236v1)
  <details><summary>📄 Abstract</summary>
  Finding the ground state(s) of spin glasses is a notoriously difficult problem due to both spin frustration and disorder, which create a nonconvex energy landscape with a massive number of nearly degenerate local minima. Here, we show that the memcomputing approach circumvents this problem by transforming these local minima into saddle points while preserving the global ones, and by creating memory-induced long-range correlations in the spin variables. We apply this approach to finding the groun...
  </details>

- **2026-12-02** — Doyon Kim — [Integral representations for Bessel functions on $\operatorname{GL}(n,\mathbb{R})$](http://arxiv.org/abs/2612.04101v1)
  <details><summary>📄 Abstract</summary>
  Bessel functions on $\operatorname{GL}(n,\mathbb{R})$ are defined as the kernels of integral transforms in Kuznetsov trace formulas, although such kernel representations remain to be justified in general. We give a rigorous interpretation of the oscillatory integrals proposed by Buttcane as representations of the Bessel functions by establishing their convergence, and show that the Bessel kernels are necessarily given by these integrals. We further derive explicit Mellin-Barnes representations i...
  </details>

- **2026-12-02** — Xiaodong Yang, Lin Ma, Xinjia Zhou et al. — [A Hidden-Order Perspective on Polyamorphism in CuZr Metallic Glasses](http://arxiv.org/abs/2612.04058v1)
  <details><summary>📄 Abstract</summary>
  Detecting structural polyamorphism in highly coordinated amorphous materials, including metallic glasses, remains challenging because the associated transformations can be subtle and are often obscured by apparently smooth densification. Using molecular dynamics simulations of a prototypical CuZr metallic glass former, we identify a pronounced reconfiguration of the medium-range atomic structure by tracking the pressure evolution of radial correlation features and angular-order metrics. Under co...
  </details>

- **2026-12-02** — Eleonora Poeta, Lorenzo Vaiani, Eliana Pastor et al. — [CELESTE: Grounding Concept-Based Explanations in What the Classifier Sees](http://arxiv.org/abs/2612.03950v1)
  <details><summary>📄 Abstract</summary>
  Concept-based models explain image classifiers in human-understandable terms, but most of them reduce each concept to a scalar score computed from the whole image, so the classifier never sees the visual evidence behind it. To address this, we introduce CELESTE, a concept-based classifier in which each concept is discovered, named, localized at the pixel level, and passed to the classifier as a visual token, with no concept annotations, predefined vocabulary, or fine-tuning of foundation models....
  </details>

- **2026-12-02** — Anzal Memon, Peter van der Slot, Cristina Rimoldi et al. — [Modulation response of an integrated diode laser with narrowband intracavity feedback](http://arxiv.org/abs/2612.03946v1)
  <details><summary>📄 Abstract</summary>
  We present the first experimental investigation of the intensity modulation (IM) response of a hybrid integrated extended cavity diode laser with narrowband frequency-selective feedback. The laser comprises of an InP-based semiconductor double-pass optical amplifier (SOA) and a silicon nitride waveguide circuit with two microring resonators forming a Vernier feedback mirror. Small signal modulation spectra are obtained by superimposing the DC diode pump current with a weak RF current in the freq...
  </details>

- **2026-12-02** — Stefan Maria Ailuro, Mario Markov, Aman Verma et al. — [GeoSeek: Are We Ready for Planetary-Scale Earth Observation?](http://arxiv.org/abs/2612.03873v1)
  <details><summary>📄 Abstract</summary>
  The Earth is a connected system: what is observed in one place is often shaped by events far away, days, months or years before. Satellites have recorded the planet for decades, but tracing these long-range links through their archives is still done by experts searching them manually, one incident at a time. We call this \emph{planetary search}: answering questions about events on Earth by searching its observation archives and \emph{reasoning} about where, when, and with which sensor to look. T...
  </details>

- **2026-12-02** — Xueyun Long, Yueheng Li, Mario Pauli et al. — [An Efficient Prediction-Based Optimization Framework for EMF-Aware BS Deployment in Real-World Urban Scenarios](http://arxiv.org/abs/2612.03872v1)
  <details><summary>📄 Abstract</summary>
  Future wireless communication networks are expected to provide ubiquitous connectivity for massive user equipments (UEs), necessitating a substantial increase in the deployment of base stations (BSs) to enhance network capacity and coverage. However, denser BS deployments elevate radio-frequency electromagnetic field (EMF) exposure, which has to be carefully considered to mitigate potential health risks. Meeting such growing demand for EMF-aware BS deployment necessitates breakthroughs in two ke...
  </details>

- **2026-12-02** — Guofeng Mei, Zanxi Ruan, Qinfeng Xiao et al. — [Action-aware visual steering for world-action models](http://arxiv.org/abs/2612.03768v1)
  <details><summary>📄 Abstract</summary>
  World-action models (WAMs) couple future visual prediction with robot control, but often encode the current observation with a frozen, instruction-independent visual encoder. Action instruction conditioning interprets the resulting tokens but does not adapt the encoder's intermediate representations to the action. We introduce RARE, an action-aware visual steering method that adapts these features through bounded rotations driven by instruction and region context, preserving the WAM's token coun...
  </details>

- **2026-12-02** — Trishala Jayesh Ahalpara, Jesica Bauer — [Who's Asking? A Role-Conditioned Benchmark for Operational Reasoning in Enterprise Agents](http://arxiv.org/abs/2612.03696v1)
  <details><summary>📄 Abstract</summary>
  Enterprise agent benchmarks test whether a model can execute the work by opening an incident, routing it, closing it, but delegating judgment raises a harder question: can a model read the state of an operation and decide what to do, the way the person in a specific seat would? We show this question has no role-neutral answer. The same incident and audit data, read by an Incident Manager, Operations Manager, or Process Owner, yields different correct answers, because the three roles differ in ob...
  </details>

- **2026-12-02** — Rongguang Liang, Renchi Yang — [Not Intruders, but Over-Amplified Directions: Rethinking Forgetting in LoRA and Full Fine-Tuning](http://arxiv.org/abs/2612.03595v1)
  <details><summary>📄 Abstract</summary>
  Fine-tuning pretrained language models can degrade capabilities acquired during pretraining under both full fine-tuning and LoRA, commonly known as forgetting. Recent work mitigates LoRA-induced forgetting by identifying and shrinking intruder dimensions, which implicitly reduces the magnitude of the model update. Our empirical study reveals that globally scaling the update towards the pretrained weights substantially reduces pretraining loss (i.e., mitigates forgetting) for both LoRA and full f...
  </details>

- **2026-12-02** — Xuanwei Hu, Ziyin Qiu, Hanjun Wang et al. — [Code as Orchestration: Self-Evolving Multi-Agent Collaboration through Executable Scripts](http://arxiv.org/abs/2612.03504v1)
  <details><summary>📄 Abstract</summary>
  Solving complex tasks with multiple agents requires orchestration that explicitly specifies how agents interact and can be revised in response to execution feedback. Predefined workflows organize agent collaboration through explicit but fixed coordination rules, while runtime delegation allows adaptation but makes the overall control flow harder to inspect and validate in advance. Therefore, we introduce COS (Code as Orchestration System), which expresses the coordination of each task as a scrip...
  </details>

- **2026-12-02** — Bingqian An, Liuchao Jin, Jiacheng Han et al. — [Agentic Discovery of Mechanical Metamaterials via Symmetry-aware Spline Representations](http://arxiv.org/abs/2612.03403v1)
  <details><summary>📄 Abstract</summary>
  Discovering mechanical metamaterials requires exploring vast geometric spaces while preserving symmetry, periodicity, connectivity, and mechanical feasibility. However, existing approaches are often limited to predefined structural families, task-specific optimization, or restricted datasets, hindering discovery beyond known configurations. Here, we develop an agentic framework that integrates symmetry-aware B-spline representations, physics-based simulations, and adaptive data acquisition. An A...
  </details>

- **2026-12-02** — Ziwei Guan, Shivani Modi, Buyun Zhang et al. — [RLEF: Reinforcement Learning from Ecosystem Feedback for LLM-Powered Industrial Retrieval](http://arxiv.org/abs/2612.03359v1)
  <details><summary>📄 Abstract</summary>
  Industrial recommendation systems increasingly use LLM-generated content as input, but the generators are still trained primarily with language-level objectives that ignore the retrieval outcomes their content induces. Attributed conversions appear to provide the missing supervision, but each conversion reflects a specific interaction. The resulting signal is sparse and does not generalize across the broader candidate set. We propose Reinforcement Learning from Ecosystem Feedback (RLEF), which c...
  </details>

- **2026-12-02** — Pavel V. Vladimirov — [SymDCT: Symbolic diffusion-tensor computation from atomic-scale jump kinetics in anisotropic crystals](http://arxiv.org/abs/2612.03347v1)
  <details><summary>📄 Abstract</summary>
  In a non-Bravais lattice with several jump frequencies, successive atomic jumps are correlated, and the diffusion coefficient does not follow from the random-walk formula of a Bravais lattice. The master equation accounts for these correlations, and its Fourier transform leads to a wave-vector-dependent transition-rate matrix. The diffusion tensor follows from the long-wavelength expansion of the eigenvalue of this matrix that vanishes at zero wave vector. Ishioka and Koiwa (1985) reduced the pr...
  </details>

- **2026-12-02** — Fengyun Wang, Jian Wang, Dingwei Zhang et al. — [QGround: Condition-Wise Evidence Aggregation for 3D Grounding with 2D VLMs](http://arxiv.org/abs/2612.03339v1)
  <details><summary>📄 Abstract</summary>
  Using 2D vision-language models (VLMs) for 3D grounding raises a decision-formulation problem: how should image-level evidence be turned into a 3D object decision? This problem matters as pretrained 2D VLMs provide strong visual-semantic evidence, while 3D grounding requires disambiguating objects in cluttered scenes. Current VLM-based formulations make this conversion holistically: the model either selects one object from a rendered candidate set or assigns one overall match judgment to each ca...
  </details>

- **2026-12-02** — Rui Sheng, Yangliduo Lai, Yanjie Zhang et al. — [CareHarness: A Biopsychosocial Clinical Reasoning Harness for Longitudinal Healthcare Agents](http://arxiv.org/abs/2612.03330v1)
  <details><summary>📄 Abstract</summary>
  Personal healthcare agents aim to support the same individual across repeated interactions, making the ability to analyze longitudinal health records central to reliable assistance. Although agent harnesses have improved how models use external information and tools in multiple settings, longitudinal healthcare still lacks a dedicated harness for organizing evolving patient data and guiding how an agent uses them over time. We introduce CareHarness with three components: a BPSM-guided patient-da...
  </details>

- **2026-12-02** — Shuyang Hou, Xuan Qi, Ting Ye et al. — [Seen but Overruled: Why Multimodal LLM Judges Miss Visual Errors and What Repairs Them](http://arxiv.org/abs/2612.03224v1)
  <details><summary>📄 Abstract</summary>
  Multimodal LLM judges score model outputs and supply training rewards, yet they often reward fluent responses that contradict the image. Is such a judge blind to the contradiction, or does it see it and rule against it anyway? We answer in three steps. Measure: CrossExam, 5,713 quadruples, crosses two paired images with two responses, each true of exactly one image, so that a correct verdict must follow the image and a judge's scores split into visual evidence and a preference for one response; ...
  </details>

- **2026-12-02** — Satoshi Hiai, Ryo Fujii, Yosuke Kishinami et al. — [UI-Redline-bench: A Benchmark for Web UI Code Modification based on Redline Instructions](http://arxiv.org/abs/2612.03171v1)
  <details><summary>📄 Abstract</summary>
  While humans frequently use non-linguistic visual marks such as simple sketches in collaborative work, interpreting these marks remains a crucial challenge for Vision-Language Models (VLMs). To systematically evaluate this capability, we focus on the Web UI development "redline" process as a practical scenario where such intuitive marks are essential for conveying intent that is difficult to verbalize. Accordingly, we propose a novel code modification task driven by visual instructions on screen...
  </details>

- **2026-12-02** — Zijian Zhang, Varinia Bernales, Alán Aspuru-Guzik — [Thinking Needs Forgetting: A Quantum Language Model Cannot Afford To](http://arxiv.org/abs/2612.03170v1)
  <details><summary>📄 Abstract</summary>
  Everett's many-worlds interpretation describes observers with definite measurement records within a globally coherent quantum state. Wigner's friend asks what it would take for an outside observer to reveal interference between such branches. We make the question concrete by taking the friend to be a language model, which reasons about her measurement, and by representing her inference as a reversible quantum computation. For the 7- and 27-billion-parameter Qwen models, the implementations we st...
  </details>

- **2026-12-02** — Hongbo Lan, Junbo Li, Jiaying Du et al. — [EventBridgeVLM: Always-On Events, On-Demand RGB for Efficient Video-Language Understanding](http://arxiv.org/abs/2612.03156v1)
  <details><summary>📄 Abstract</summary>
  Future personal agents will rely on battery-powered edge devices to capture visual input and on vision-language models (VLMs) to interpret these visual signals. Most methods for improving video-VLM efficiency reduce the visual tokens the VLM processes after RGB capture. However, the edge device still keeps capturing and encoding redundant frames that the VLM never uses, resulting in significant computation and energy waste. We introduce EventBridgeVLM, a novel VLM paradigm that keeps a low-power...
  </details>

- **2026-12-02** — SanMin Wang — [A Simplified Proof of Density Elimination for Involutive Uninorm Logic](http://arxiv.org/abs/2612.03082v1)
  <details><summary>📄 Abstract</summary>
  We give a new proof of strong density admissibility for the multiple-conclusion hypersequent calculus of involutive uninorm logic. The central step is a separation theorem for contraction residues. The induction uses the sum of the depths of the selected sources and the number of their active occurrences in the complete inputs. Replacing selected sources by a common lower source decreases the first coordinate even when only one selected source is replaced. Once all active lower-source occurrence...
  </details>

- **2026-12-02** — Aristeidis Panos, John Bronskill, Rupert Menneer et al. — [Axolotl: Generation of Area Forecast Discussions From AI Weather Models](http://arxiv.org/abs/2612.03043v1)
  <details><summary>📄 Abstract</summary>
  AI weather models produce increasingly high-dimensional forecasts spanning many variables, atmospheric levels, locations, and lead times. For downstream use, these numerical forecasts often need to be interpreted and transformed into concise, application-relevant information such as area forecast discussions (AFDs). Large language models (LLMs) provide a natural mechanism for this transformation, but require an effective means to connect to the rich forecast state produced by the weather model. ...
  </details>

- **2026-12-02** — Peng Xu, Chengcheng Wang, Linbo Wang et al. — [AeroVLA+: A Minimalist End-to-End Vision-Language-Action Framework for UAV Navigation with Onboard Deployment](http://arxiv.org/abs/2612.03001v1)
  <details><summary>📄 Abstract</summary>
  Vision-language navigation for unmanned aerial vehicles requires visual interpretation and continuous control in three-dimensional environments. Existing hierarchical approaches often rely on dense oracle guidance or auxiliary object detectors, limiting navigation autonomy and potentially creating semantic gaps between multimodal perception and action. To address these limitations, we propose AeroVLA, a minimalist end-to-end vision-language-action framework. First, we introduce a dual-view perce...
  </details>

- **2026-12-01** — Jinqian Zhang, Haojun Xia, Shujiang Wu et al. — [Forensic Answerability: When Do AI Agent Records Support a Claim?](http://arxiv.org/abs/2612.02531v1)
  <details><summary>📄 Abstract</summary>
  Tool-using agents can turn untrusted instructions or retrieved artifacts into side effects, yet execution traces may show what ran without establishing which recorded source, authority, policy, or integrity evidence supports an incident claim, or whether a candidate rule would block the same path on replay.   We define forensic answerability as a question-specific contract for a selected sink: a claim is admitted only when its required evidence objects are valid and their asserted relations are ...
  </details>

- **2026-12-01** — Yuan Gao, Chen Li, Lim Yung Loon et al. — [Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation](http://arxiv.org/abs/2612.02878v1)
  <details><summary>📄 Abstract</summary>
  Scenario-based testing of automated driving systems must cover safety-critical corner cases, which are difficult to collect on real roads and laborious to script in simulation. Existing methods use language models to generate programs in Scenic, a human- and machine-readable domain-specific language for representing driving scenarios. However, generating diverse, executable scenarios that faithfully reflect the user's query remains challenging. We present Loop2Scenic, a self-refining agentic fra...
  </details>

- **2026-12-01** — Yifan Li, Zheda Mai, Yu Kong — [HAViST: Heterogeneous Audio-Visual Spatial-Temporal Distillation](http://arxiv.org/abs/2612.02732v1)
  <details><summary>📄 Abstract</summary>
  Efficient audio-visual perception is essential for real-time multimodal understanding in resource-constrained applications. To this end, audio-visual adaptation offers a lightweight solution, yet they typically learn cross-modal interactions separately for each task. Meanwhile, multimodal large language models (MLLMs) offer rich priors but are costly to deploy. We propose Heterogeneous Audio-Visual Spatial-Temporal distillation (HAViST), which distills a frozen MLLM's spatial-temporal and semant...
  </details>

- **2026-12-01** — Yipeng Sun, Andreas Maier — [Language as a First-Class Citizen in Multimodal Representation Learning](http://arxiv.org/abs/2612.02712v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) have become the default framework for connecting perception to language, yet perception remains tied to the language model it was trained with. Most systems, from adapter-based models to natively multimodal ones, still train their encoders jointly with one specific LLM, forcing retraining whenever a new language backbone arrives and breaking down for data-scarce modalities. Projecting frozen off-the-shelf encoders into unseen LLMs also falls short, becaus...
  </details>

- **2026-12-01** — Pengyuan Li, Alexander Skula, Isaac Sanchez et al. — [MultiChartNet: Task-Aware Data Generation for Multi-Panel Chart Understanding](http://arxiv.org/abs/2612.02690v1)
  <details><summary>📄 Abstract</summary>
  Understanding multi-panel charts requires vision-language models (VLMs) to integrate information across related views and perform complex reasoning beyond individual chart interpretation. However, large-scale, grounded supervision aligned with cross-panel reasoning tasks remains limited. We introduce MultiChartNet, a large-scale dataset for multi-panel chart understanding, constructed from real-world tables through task-aware semantic view planning. Rather than generating charts independently, o...
  </details>

- **2026-12-01** — Pranav Venkata Konda — [Identifiability of LLaMA-style decoders](http://arxiv.org/abs/2612.02679v1)
  <details><summary>📄 Abstract</summary>
  We prove that a LLaMA-style decoder, with pre-norm RMSNorm, skip connections, rotary positions, grouped-query attention, a causal mask, SwiGLU feed-forward layers and a tied or untied unembedding, is determined by the function it computes on soft tokens, up to an explicit gauge group, for all parameters outside a proper algebraic subset. The group consists of one orthogonal change of frame of the residual stream, a torus and a general linear group for each key-value group, a scaling for each neu...
  </details>

- **2026-12-01** — Rahad Arman Nabid, Jeni Sorathiya, Stephen MacNeil — [Generating Assignments for Domain-Specific Programming Languages with Retrieval-Augmented Generation](http://arxiv.org/abs/2612.02668v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can help instructors quickly draft programming assignments, but it can be challenging to ensure that these assignments are fully aligned with course goals, course-specific software, and programming patterns. This is especially true when instructors use pedagogical libraries or teaspoon languages. We investigate the use of retrieval-augmented generation (RAG) to generate assignments based on BRIDGES, a research toolkit and API designed to support the visualization of ...
  </details>

- **2026-12-01** — Nicolás Ugrinovic, Xiaoxuan Ma, Takaaki Shiratori et al. — [ARC3D: Agentic Reconstruction of Complete and Decomposable 3D Environments](http://arxiv.org/abs/2612.02599v1)
  <details><summary>📄 Abstract</summary>
  Reconstructing an outdoor driving scene requires assembling partially observed buildings, vehicles, and street objects into a coherent 3D world. We propose ARC3D, in which an LLM agent reconstructs such scenes from multi-view video and LiDAR as scene models that are complete, with geometry extending beyond the visible surfaces, and decomposable into separate object instances. Our key contribution is an agentic harness (i.e. a controller) that runs an LLM agent in a build-audit-fix loop, using a ...
  </details>

- **2026-12-01** — Minhao Sun, Eric Tao, Li Huang et al. — [CruxSearch: Benchmarking Reasoning-Intensive Multimodal Agentic Search](http://arxiv.org/abs/2612.02042v2)
  <details><summary>📄 Abstract</summary>
  Multimodal search agents gather evidence from the open web and reason over incomplete observations. While recent benchmarks heavily involve image retrieval and inspection, visual evidence often serves as a superficial component rather than a driver for compositional or cross-modal validation reasoning. As a result, agents can succeed without intensive reasoning, leaving intermediate inference untested. To bridge this gap, we introduce CruxSearch, a benchmark of 223 tasks featuring a Reasoning-in...
  </details>

- **2026-12-01** — Phillip Lee, Vladimir Demidov, Manuel Meinert et al. — [Onchain Labs: A Smart Account Primitive for Human and AI Agent Research Teams](http://arxiv.org/abs/2612.02549v1)
  <details><summary>📄 Abstract</summary>
  Decentralized science proposes to organize research on public blockchains, so that anyone can fund a project, inspect the rules that govern its assets, and verify its history. Such a project needs an account that can hold assets, act on its behalf and pass intact to new owners. No existing account type combines these with a verifiable link to the project's offchain data, and none gives the artificial intelligence (AI) agents that increasingly carry out research a scoped, revocable and attributab...
  </details>

- **2026-12-01** — Minghao Kong, Rui Zeng, Zirong Liu et al. — [CoG-Bio:Adapting Vision Foundation Models for Structured Ultrasound Biometry](http://arxiv.org/abs/2612.01347v2)
  <details><summary>📄 Abstract</summary>
  Accurate ultrasound biometry underpins fetal growth assessment and cardiac measurement. It requires landmarks that are localized precisely. These landmarks must also form consistent measurement geometry across images. Vision foundation models provide strong general-purpose features, but turning them into reliable measurement tools requires adapting them to the structured outputs of each clinical task. In this paper, we present CoG-Bio, which adapts a frozen DINOv3 foundation encoder into a singl...
  </details>

- **2026-12-01** — Chengzhi Zhao, Hongbo Duan, Yueyang Weng et al. — [GSWAM: A Unified Gaussian World Action Model for Robotic Manipulation](http://arxiv.org/abs/2612.01342v2)
  <details><summary>📄 Abstract</summary>
  World action models (WAMs) provide a promising learning paradigm for robotic manipulation by jointly modeling future observations and robot actions. However, most existing methods operate in 2D image spaces, making it difficult to explicitly capture spatial scene dynamics, maintain cross-view geometric consistency, and effectively align visual observations with robot actions. To address this, we propose GSWAM, a world action model based on 3D Gaussian Splatting (3DGS), which jointly models scene...
  </details>

- **2026-12-01** — Arman Akbari, Fan Zhang, Christopher Hazard et al. — [Contact-WAM: Unifying Geometry and Touch in World Action Models](http://arxiv.org/abs/2612.01086v2)
  <details><summary>📄 Abstract</summary>
  World action models learn how the world responds to a robot's motion by generating future observations together with actions. Most of them, however, predict only future camera images, while contact-rich manipulation also depends on the 3D geometry needed to align parts and on contact that only touch reveals. We present Contact-WAM, a 10.5B-parameter unified world action model that jointly predicts the future appearance, 3D geometry, semantic features and touch of a scene together with actions. T...
  </details>

- **2026-12-01** — James Tu, Anqi Joyce Yang, Jingkang Wang et al. — [Towards Self-Supervised, Generalizable and Decomposable 4D Driving Scene Reconstruction](http://arxiv.org/abs/2612.02742v1)
  <details><summary>📄 Abstract</summary>
  Reconstructing high-fidelity and controllable digital twins from multi-modal sensory observations is a fundamental problem in physical AI applications. While existing per-scene optimization methods handle dynamic driving scenes well, they are slow to optimize, have artifacts at novel viewpoints, and require costly manual annotations for decomposing the scene into controllable instances. Self-supervised generalizable reconstruction methods enable faster and more scalable reconstructions by learni...
  </details>

- **2026-12-01** — Yangkun Zhu, Yifan Zhu, Chengyu Lin et al. — [SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation](http://arxiv.org/abs/2612.02556v1)
  <details><summary>📄 Abstract</summary>
  Generalist vision-language-action(VLA) policies can generate task-level plans, but dexterous manipulation requires adapting ongoing actions to changing contact conditions while preserving task intent. We present SageVLA-D0, an asynchronous dual-system framework that, to our knowledge, is the first VLA framework to couple a generalist task-level planner with a dedicated high-frequency interaction expert pretrained on paired end-effector pose-wrench data. We adopt a two-stage pretraining paradigm:...
  </details>

- **2026-12-01** — Zihao Wang — [Safe Continuation in LLM Agents: Runtime and Tool-Contract Boundaries](http://arxiv.org/abs/2612.02524v1)
  <details><summary>📄 Abstract</summary>
  LLM agents increasingly act on stateful tools through runtimes that can retry, checkpoint, and recover. Yet once execution becomes uncertain, the next safe action may depend on distinctions that are no longer visible to the agent: a timeout can hide whether an external effect committed, a crash can erase invocation state, a stale read can invalidate a planned write, and a terminal report can disagree with the resulting world state. We ask where the guarantee needed for safe continuation should l...
  </details>

- **2026-12-01** — Aravind Elanjimattathil Vijayan, Emilio Palma, Andrei Cramariuc et al. — [Perceptive whole-body loco-manipulation in the wild](http://arxiv.org/abs/2612.00607v2)
  <details><summary>📄 Abstract</summary>
  Legged manipulators have the promise to excel in unstructured environments, yet existing systems remain confined to flat ground, stationary tasks, or suffer from low precision. We present a perceptive whole-body policy that unifies the capabilities of the best existing rough-terrain locomotion policies with precise task-space end-effector twist tracking. Precision is achieved through a combination of the following techniques: expressing manipulation references in a terrain-adaptive control frame...
  </details>

- **2026-12-01** — Marco Lombardi — [Hidden priors in strong-lensing likelihoods - The source position, the mass sheet, and a contrast likelihood](http://arxiv.org/abs/2612.02902v1)
  <details><summary>📄 Abstract</summary>
  Context. Cluster lens models now fit hundreds of multiple images, and errors that act coherently on all image families no longer average out.   Aims. We identify such an error in the standard treatment of the unknown source positions of point-like images, and propose a likelihood that removes it.   Methods. We show that a broad prior on the source positions, independent of the lens, implies a hidden prior on the lens model. Interpreting source priors as selection models, we construct a contrast ...
  </details>

- **2026-12-01** — Yaoyao Ding, Qidong Su, Baorun Mu et al. — [$μ$Smith: An Agentic Factory for the Fastest Specialized LLM Serving Engines](http://arxiv.org/abs/2612.02898v1)
  <details><summary>📄 Abstract</summary>
  Software engineering has long been organized around the scarcity of human expert effort, which leads to generality and modularity that split systems into abstraction layers. As a prime example, general-purpose LLM serving engines such as vLLM and SGLang are split into reusable components to support many models, hardware and use cases from the same codebase. Yet peak performance requires specialization across the boundaries, and general-purpose engines leave much performance on the table. We show...
  </details>

- **2026-12-01** — Georgios Amanatidis, Anna Korfiati, Spyridon Matiatos et al. — [The More You Get, the Less It Counts: Improved EFkX with EF1 via Penalized Nash Welfare](http://arxiv.org/abs/2612.02868v1)
  <details><summary>📄 Abstract</summary>
  We study the fair allocation of indivisible goods among agents with additive valuations, focusing on the notion of envy-freeness up to any $k$ goods (EF$k$X). For every $k\ge 2$, we improve the best known approximation guarantee for EF$k$X from $(k+1)/(k+2)$ to $(\sqrt{4k^2+1}-1)/(2k)$, which, for $k=2$, translates into an improvement from $3/4$ to approximately $0.781$. Moreover, our allocations simultaneously satisfy envy-freeness up to one good (EF1). Our approach computes a partial allocatio...
  </details>

- **2026-12-01** — Shehreen Azad, Mo Zhou, Shan Lu et al. — [Remembering What Matters: Balanced Memory for Ultra-Long Streaming Videos](http://arxiv.org/abs/2612.02863v1)
  <details><summary>📄 Abstract</summary>
  Multimodal Large Language Models (MLLMs) for streaming videos compress an unbounded stream of past frames into a fixed-size memory to stay within a limited LLM context budget. However, existing methods often produce unbalanced memory representations: heuristic writes induce a {recency bias} that coarsens older content, while attention-based writes concentrate on a few dominant events; both losing distant evidence as streams grow longer. Thus, we reformulate streaming memory compression as a bala...
  </details>

- **2026-12-01** — Soovadeep Bakshi, Apurba Bose — [Judging the Robot Arena: Cheap Video-Language Models versus Human A/B Votes](http://arxiv.org/abs/2612.02846v1)
  <details><summary>📄 Abstract</summary>
  Crowd-sourced real-robot arenas rank generalist policies from human A/B votes, but each vote costs a robot session and a person's attention. We ask whether off-the-shelf video-language models (VLMs) can cast those votes, a hard test of fine-grained, multi-view robot video understanding. We judge all 3,879 public RoboArena sessions with a cheap VLM and compare four judges on random subsets. How the judge is asked matters most: scoring each attempt's progress in both viewing orders agrees with the...
  </details>

- **2026-12-01** — Alexander Lanine, Liana Akobian, N Alex Cayco-Gajic — [Learning interpretable Schur forms of recurrent weight matrices](http://arxiv.org/abs/2612.02840v1)
  <details><summary>📄 Abstract</summary>
  Recurrent neural networks are widely used in neuroscience and machine learning, but their weight matrices often appear dense and unstructured, defying clean interpretation. The Schur decomposition expresses any recurrent weight matrix in quasi-triangular form, allowing network dynamics to be interpreted as a latent circuit of functionally feedforward interactions between orthogonal modes. However, its application for interpreting recurrent weight matrices has been limited due to its well-known c...
  </details>

- **2026-12-01** — Zhicheng Guo, Maximillian Machado, Jon Donnelly et al. — [ProtoCDisco: Unsupervised Concept Discovery using Foundation Model Representations](http://arxiv.org/abs/2612.02829v1)
  <details><summary>📄 Abstract</summary>
  Visual concept discovery aims to identify recurring visual patterns in data, providing a structured vocabulary for describing visual content. However, in learned representations, concepts are not explicitly defined: they remain hidden within high-dimensional features, without clear structure. Existing approaches attempt to uncover such concepts through post-hoc discovery methods, supervised prototype-based models, or clustering-based approaches, but typically struggle to simultaneously achieve s...
  </details>

- **2026-12-01** — Magdalena Trędowicz, Piotr Borycki, Jacek Tabor et al. — [TePIC: Text-Driven Prototypes for Image Classification](http://arxiv.org/abs/2612.02791v1)
  <details><summary>📄 Abstract</summary>
  Prototype-based post-hoc methods explain image classifiers by showing visual examples. Recent generative variants synthesize these prototypes by optimizing continuous embeddings that condition a text-to-image model. The resulting prototypes are images without textual description, so the viewer must infer which attribute the prototype represents. The optimized embeddings cannot be directly read. We introduce TePIC, a framework that replaces continuous latent vectors with short text prompts genera...
  </details>

- **2026-12-01** — Koray Tekin, Oliver Eberle, Laura Kopf — [Polysemanticity Persists Across Layers: Multi-Concept Feature Descriptions for Vision Models](http://arxiv.org/abs/2612.02560v1)
  <details><summary>📄 Abstract</summary>
  Automated interpretability methods use natural-language descriptions to characterize the concepts encoded by neural network features. However, methods for vision models typically assign a single description to each neuron, without accounting for neuron polysemanticity, which refers to neurons encoding multiple, potentially unrelated concepts. Existing single-description approaches therefore can provide an incomplete account of polysemantic neurons. We introduce PRISM-V, an unsupervised, architec...
  </details>

- **2026-12-01** — Olubusayo Olabisi, Yufei Tao, Ameeta Agrawal — [FairSummEval: Unified Evaluator for Fairness in Abstractive Multi-document Summarization](http://arxiv.org/abs/2612.02306v2)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) have grown in popularity in recent years and are known for their ability to generate output in various forms. Text summarization is one of the uses of LLMs that have been highly beneficial to users. Given the millions of training parameters that go into training LLMs, they have achieved remarkable success in generating summaries of good textual quality, but not so much in fairness of multi-document sets written by diverse authors. We define four major fairness dimens...
  </details>

- **2026-12-01** — Jiajing Zhou, Guoqing Ma, Shangpin Peng et al. — [Do Large VLMs Understand Spatial Relations? Benchmarking Omni-relation Spatial Understanding](http://arxiv.org/abs/2612.02015v2)
  <details><summary>📄 Abstract</summary>
  Robotic interaction involves interpreting descriptions of a target relative to different objects and reference frames, yet recognizing one valid description does not establish complete recognition. We introduce CoSpatial-Bench to evaluate relational completeness in vision-language models (VLMs), requiring them to select all and only valid descriptions of one target from a supplied candidate set spanning different spatial relations and reference objects. Valid descriptions must answer the questio...
  </details>

- **2026-12-01** — Samyak Jha, Harshvardhan Saini, Junho Kim et al. — [Time-Reversal On-Policy Distillation for Video LLMs](http://arxiv.org/abs/2612.01875v2)
  <details><summary>📄 Abstract</summary>
  Video language models (Video-LLMs) are becoming increasingly important for understanding and reasoning about visual information, supporting applications such as video question answering, video captioning, and event recognition. While they have become increasingly capable of recognizing objects, scenes, and individual actions in videos, understanding how these events unfold over time remains challenging. In particular, they often struggle to distinguish a video from the same video played backward...
  </details>

- **2026-12-01** — Yin Wu, Zhengxuan Zhang, Jiayu Chen et al. — [Explainable Oracle Bone Script Recognition via Multimodal Pictographic Reasoning](http://arxiv.org/abs/2612.01735v2)
  <details><summary>📄 Abstract</summary>
  We study explainable oracle bone script (OBS) recognition: identifying ancient Chinese characters and explaining how glyph shapes depict real-world objects or concepts. We introduce OracleVis, a human-validated multimodal dataset that connects oracle bone glyph images, real-world reference images, and pictographic explanations. We develop OBS-VM, a vision-language model based on Qwen2-VL-7B and fine-tuned in two stages for domain and multimodal adaptation. On the paper's oracle bone glyph benchm...
  </details>

- **2026-12-01** — Ke Cheng, Xin Xu, Yixiao Chen et al. — [How Do Recurrent and Attention Layers Divide Labor in Hybrid Language Models?](http://arxiv.org/abs/2612.01267v2)
  <details><summary>📄 Abstract</summary>
  Hybrid language models stack linear recurrent layers with sparse global attention to reduce KV-cache memory. In associative-recall probes on controlled hybrids and Qwen3.5, upstream RNNs carry context via local shifts and recurrent state transport to assemble target keys, while global attention handles matching and copying. Removing a shared residual-stream mean reduces block-averaged key bias and recurrent state offsets. In our five-seed Web+Python comparison, scalar decay with ShortConv-2 + Q-...
  </details>

- **2026-12-01** — Xijun Wang, Yizhen Zhang, Zanwei Zhou et al. — [Video-PiD: One-Step High Resolution Streaming Pixel Diffusion Renderer for Video World Models](http://arxiv.org/abs/2612.01206v1)
  <details><summary>📄 Abstract</summary>
  Interactive video world models require high-fidelity, temporally coherent visual feedback under tight latency constraints, yet low-resolution latents and accelerated sampling degrade visual quality. Standard backends decode latents with a native VAE before applying separate video refinement, incurring sequential overhead. We present Video-PiD, a streaming pixel-space diffusion renderer that directly maps generative latents to high-resolution, temporally coherent video in one forward pass per chu...
  </details>

- **2026-12-01** — Jeongmin Lee, Seung Yun, Jinxia Huang — [VishingArena: Evaluating Role-Dependent Safety of AI Agents under Social-Engineering Attacks](http://arxiv.org/abs/2612.01196v1)
  <details><summary>📄 Abstract</summary>
  As AI systems are increasingly delegated authority to act on a user's behalf (holding credentials, executing transactions, and mediating communications), their safety is typically treated as a fixed property of the model and assessed in a single interaction setup. We argue instead that AI safety must also be evaluated with respect to the role an AI occupies within an interaction. To study this, we introduce VishingArena, an adversarial multi-turn social-engineering environment in which an attack...
  </details>

- **2026-12-01** — Sung-Hyun Kim, Hyeon-Chang Jeon, Yujin Kim et al. — [Joint Adversarial-Reactive Diffusion for Safety-Critical Scenario Generation](http://arxiv.org/abs/2612.01195v1)
  <details><summary>📄 Abstract</summary>
  Safety-critical scenarios are essential for evaluating and improving autonomous driving systems, yet they are scarce in real-world driving data. Existing scenario generation methods often emphasize inducing adversarial behaviors without explicitly accounting for corresponding evasive responses, resulting in interactions that may not require evasive action or allow feasible collision avoidance. To address this limitation, we propose Joint Adversarial-Reactive Diffusion (JARD), which jointly gener...
  </details>

- **2026-12-01** — Sixue Xing, Kerui Wu, Haoyu He et al. — [Agentic Group Evolution For Frontier Scientific Discovery](http://arxiv.org/abs/2612.00750v1)
  <details><summary>📄 Abstract</summary>
  We introduce Group Evolution, a multi-agent system for frontier scientific discovery via peer review: every agent proposes results and reviews its peers', and one proposed result must pass a machine check and three blind agent reviewers, who test what it claims against what it shows; an objection backed by checkable evidence blocks it, and accepted results enter a library that every agent builds on. With ten agents on a model available through a public API, Group Evolution ranks first on TCSExam...
  </details>

- **2026-12-01** — Jiashi Lin, Jianghan Shen, Chenyu Wang et al. — [Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem](http://arxiv.org/abs/2612.02356v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) co-scientists and co-clinicians are rapidly advancing across biomedical research and clinical care. However, scaling such agents to diverse medical tasks is hindered by manual harness configuration across domain resources and runtime controls. Here we introduce Sage-Med-Harness, an open framework that builds medical agents on demand by pairing a unified component ecosystem with a co-evolving harness composer. The ecosystem standardizes over 10,000 medical components,...
  </details>

- **2026-12-01** — Etienne Manderscheid — [HomePeace: A Family-Conflict AI Helper Built on a 4B Model Trained with RL](http://arxiv.org/abs/2612.02335v1)
  <details><summary>📄 Abstract</summary>
  We train a 4-billion-parameter open model to help people with everyday family friction. The helper's target behaviour is inspired by Nonviolent Communication (NVC). For example, in one simulation a parent says they exploded because their son was late again; underneath, they feel forgotten, because it was their birthday. The helper is trained to ask the right questions to infer the person's underlying need, help them recognise it, and then offer a concrete solution; missing a sign of danger carri...
  </details>

- **2026-12-01** — Jiaxin Zhuang, Tao Li, Linshan Wu et al. — [A generalizable vision-language CT foundation model for real-world clinical utility](http://arxiv.org/abs/2612.02207v1)
  <details><summary>📄 Abstract</summary>
  Computed tomography (CT) is central to clinical care, but existing AI models for CT often have limited anatomical and task coverage and are evaluated mainly retrospectively. Here we present CARE, a generalizable vision-language CT foundation model developed and evaluated using over one million CT volumes from 37 data sources. A three-stage pretraining strategy learns volumetric structure and progressively aligns CT volumes with radiology reports from global to fine-grained levels. We benchmarked...
  </details>

- **2026-12-01** — Simon Lécluse, Matthis Maillard, Théo Estienne et al. — [Adapting Foundation Models for Lesion-Aware Retrieval in 3D Neuroimaging](http://arxiv.org/abs/2612.02201v1)
  <details><summary>📄 Abstract</summary>
  Content-based image retrieval (CBIR) holds immense potential as a tool for clinical decision support and as a core component of modern medical AI workflows. However, retrieving localized lesions remains a significant challenge: generalist foundation models struggle to isolate subtle pathological signals from surrounding healthy tissue, and existing evaluation standards lack the capacity to assess lesion-specific retrieval for localized abnormalities. To bridge this gap, we first introduce a chal...
  </details>

- **2026-12-01** — Xinshuai Song, Erqi Fang, Qianran Sun et al. — [How Should Robots Act? Evaluating Preference-Aligned Mobile Manipulation](http://arxiv.org/abs/2612.02116v1)
  <details><summary>📄 Abstract</summary>
  Existing mobile manipulation benchmarks primarily evaluate terminal-state success, largely overlooking how robots execute tasks to meet user preferences. In household settings, user preferences govern intermediate decisions such as object selection, action ordering, efficiency, and safety. We introduce Preference-Aligned Mobile Manipulation (PAMM), a task formulation that integrates explicit human preferences into complex tasks with causally connected navigation and manipulation. Under a shared ...
  </details>

- **2026-12-01** — Richard H. Sherman — [Towards an Operator-Algebraic Theory of Hybrid Systems](http://arxiv.org/abs/2612.02082v1)
  <details><summary>📄 Abstract</summary>
  We present an operator-algebraic framework for modeling, analyzing, and synthesizing hybrid dynamical systems for a systems-and-control audience by combining $C^{\ast}$-algebras (norm-closed self-adjoint operator algebras), $K$-theory, Kasparov $KK$-theory, and Connes' noncommutative geometry. Unlike classical Hamilton--Jacobi reachability methods that solve partial differential equations backward in time over discretized grids---suffering from the curse of dimensionality and requiring offline p...
  </details>

- **2026-12-01** — Yingtao Fang, Zhi Jin, Tiankuo Zhao et al. — [Analyzing and Clarifying Software Change Intentions via Project Asset Dependency Mining](http://arxiv.org/abs/2612.02053v1)
  <details><summary>📄 Abstract</summary>
  Software changes are often initiated by Software Change Intentions (SCIs), expressed as brief natural-language statements. Developers must clarify these intentions by consulting project documents to recover the implementation context required for code changes. This process is time-consuming and prone to misunderstanding. Large language models (LLMs), even with retrieval-augmented generation, struggle to ground SCIs in project-specific knowledge because relevant information is heterogeneous and s...
  </details>

- **2026-12-01** — Li Huang, Eric Tao, Minhao Sun et al. — [CruxSearch: Benchmarking Reasoning-Intensive Multimodal Agentic Search](http://arxiv.org/abs/2612.02042v1)
  <details><summary>📄 Abstract</summary>
  Multimodal search agents gather evidence from the open web and reason over incomplete observations. While recent benchmarks heavily involve image retrieval and inspection, visual evidence often serves as a superficial component rather than a driver for compositional or cross-modal validation reasoning. As a result, agents can succeed without intensive reasoning, leaving intermediate inference untested. To bridge this gap, we introduce CruxSearch, a benchmark of 223 tasks featuring a Reasoning-in...
  </details>

- **2026-12-01** — Shirshak Jung Thapa — [AI Coding Agents and Web Accessibility: Keyboard and Screen-Reader Access to Public-Benefit Forms](http://arxiv.org/abs/2612.02028v1)
  <details><summary>📄 Abstract</summary>
  A web form can pass an accessibility scan and still be impossible to finish by keyboard. We asked whether code changes by AI coding agents break keyboard completion of public-benefit application forms, and whether the projects' own checks and an accessibility scanner would notice. On three open-source applications, a scripted keyboard driver completed form tasks before and after each change, with a pointer driver as control. None of 41 merged agent pull requests that touch form code broke keyboa...
  </details>

- **2026-12-01** — Chusheng Fang, Xilai Li, Hang Liu et al. — [Keeping Targets on Track: Evidence-Grounded Lightweight Infrared-Visible Video Fusion](http://arxiv.org/abs/2612.01933v1)
  <details><summary>📄 Abstract</summary>
  Infrared-visible video fusion aims to preserve recognizable target cues under changing illumination and partial occlusion. Yet, frame-level quality and scene-level temporal consistency are insufficient to ensure target continuity across frames. To address this gap, we propose TrajLite-Fuse, a causal framework that makes persistent target identity an explicit control signal for current-frame fusion. A motion-aligned scene branch produces a complete base frame, while a fixed-capacity trajectory ba...
  </details>

- **2026-12-01** — Patrick Giedemann, Pius von Däniken, Raquel Rodríguez-García et al. — [The Temporal-Semantic Graph: Topological Modeling of Narrative Evolution in Political Discourse](http://arxiv.org/abs/2612.01877v1)
  <details><summary>📄 Abstract</summary>
  We introduce the Temporal-Semantic Graph (TSG) framework for modeling political discourse as a topological structure over time. Given a corpus of timestamped messages, the TSG uses the Mapper algorithm from topological data analysis to construct a graph whose nodes are clusters of semantically similar messages within overlapping time intervals and whose edges connect clusters that share messages across adjacent intervals. The resulting graph organizes discourse into connected components that cor...
  </details>

- **2026-12-01** — Klaywert Souza, Cláudio Campelo — [DEBISS-eval: Expert-Annotated Assessment of Brazilian Portuguese Debate Data for LLM Evaluation](http://arxiv.org/abs/2612.01856v1)
  <details><summary>📄 Abstract</summary>
  This study addresses the automated assessment of debater performance in Brazilian Portuguese semi-structured academic debates. We introduce DEBISS-eval, an expert-annotated benchmark built upon the DEBISS corpus of 16 classroom debates, addressing the scarcity of evaluation resources for spoken debate data and for languages other than English. Five independent expert judges with backgrounds in Linguistics evaluated each debater across nine criteria, including argumentation, coherence, persuasion...
  </details>

- **2026-12-01** — Ruxiang Duan, Yi Sun, Xiaoye Liang et al. — [Fit-o3: Spatio-Temporally Grounded Action Quality Assessment in Fitness Videos](http://arxiv.org/abs/2612.01826v1)
  <details><summary>📄 Abstract</summary>
  Execution errors in fitness videos often involve subtle deviations in posture or joint coordination at specific phases of a movement. Existing action quality assessment (AQA) methods mainly provide holistic scores or textual feedback, with limited visual evidence of when and where errors occur. Linking corrections to this evidence helps learners review the affected movement and make targeted adjustments on their next attempt. Conventional video grounding uses a language query to specify the even...
  </details>

- **2026-12-01** — Zheng Liu, Kaixin Huang, Jiaxi Li et al. — [Dual-Band Attention: Efficient LLM Inference With Lightweight Block Sparsity Estimation](http://arxiv.org/abs/2612.01823v1)
  <details><summary>📄 Abstract</summary>
  As large language models (LLMs) scale to longer context windows, the quadratic complexity of self-attention creates a severe latency bottleneck during the inference prefill phase. Existing sparse attention methods often struggle to balance computational efficiency with inference accuracy. To address this, we propose Dual-Band Attention (DBA), a training-free, dynamic sparse attention mechanism. DBA employs a lightweight estimator utilizing dual-band sampling and tensor folding to efficiently ide...
  </details>

- **2026-12-01** — Indra K. P. Chettri, Rishi Pokhrel, Tanay K. Dey — [Holographic Probes in Charged AdS Black Holes with String Cloud and Quintessence](http://arxiv.org/abs/2612.01653v1)
  <details><summary>📄 Abstract</summary>
  We holographically study the effect of quintessence's presence in the bulk geometry on a baryon-rich, strongly coupled $\mathcal{N}=4$ Super Yang-Mills back reacted thermal plasma living in the boundary. Focusing on heavy probes, we analyze the heavy quark drag force, jet quenching parameter, the screening length and binding energy of a quark-antiquark pair. The finite baryon potential, temperature, rapidity parameter, density of quintessence and string cloud density enhance the drag force, jet ...
  </details>

- **2026-12-01** — Tommaso Dolci, Milos Jovanovik, Katja Hose — [Towards LLM-KG Symbiosis for Reducing Factual Hallucinations](http://arxiv.org/abs/2612.01543v1)
  <details><summary>📄 Abstract</summary>
  The widespread adoption of Large Language Models (LLMs) has increased concerns about hallucinations, i.e., the generation of incorrect or nonsensical claims. While popular approaches to reduce hallucinations (e.g., RAG) are promising, they still suffer from intrinsic hallucinations and remain largely limited to closed-domain scenarios, where the external source of knowledge is complete and sufficient to generate a response. Recently, knowledge graphs (KGs) have emerged as trustworthy sources to ...
  </details>

- **2026-12-01** — Chaeyoung Jung, Juil Koo, Kim Jun-Seong et al. — [EgoSOS: Benchmarking Streaming Off-Screen Sound Understanding for Proactive Egocentric Assistants](http://arxiv.org/abs/2612.01461v1)
  <details><summary>📄 Abstract</summary>
  Omni-modal LLMs perceive streaming video and audio, making them natural candidates for proactive egocentric assistants that speak up without being asked. In egocentric streams, the sounds of objects outside the wearer's view often change, such as a microwave beeping once heating is done, and a wearer busy with another task may miss these changes. To alert the wearer to such changes, an assistant must perceive off-screen sounds and use this perception to decide when to speak up, staying silent fo...
  </details>

- **2026-12-01** — Ziyang Wang, Chenxu Yao, Yu Tian et al. — [Anchored and Aging: A Deep Dive into What Attention Sinks Do in Next-Scale Visual Autoregression](http://arxiv.org/abs/2612.01437v1)
  <details><summary>📄 Abstract</summary>
  Attention sinks are tokens that draw a disproportionate share of attention. Frontier LLMs now handle them by design, after their sinks were dissected. Next-scale visual autoregression, a leading route to image generation, needs the same groundwork. It also makes sinks easier to isolate. A 1D sequence ties position, write time and content together. Next-scale prediction separates them: each scale occupies a 2D grid whose cells are free to hold different image content, and its KV cache is written ...
  </details>

- **2026-12-01** — Christoph Treude — [Software Engineering After Human Comprehension? Review the Checks Instead of Code](http://arxiv.org/abs/2612.01434v1)
  <details><summary>📄 Abstract</summary>
  Coding agents can write code faster than developers can review it. Simply attempting to accelerate code review does not address two problems that Bainbridge identified more than 40 years ago: human operators struggle to detect infrequent failures and gradually lose the skills required to intervene when automation fails. To establish a more scalable approach to accepting agent-written code, we argue that acceptance should be based on independently established verification criteria rather than man...
  </details>

- **2026-12-01** — Minghao Kong, Rui Zeng, Zirong Liu et al. — [CoG-Bio:Adapting Vision Foundation Models for Structured Ultrasound Biometry](http://arxiv.org/abs/2612.01347v1)
  <details><summary>📄 Abstract</summary>
  Accurate ultrasound biometry underpins fetal growth assessment and cardiac measurement. It requires landmarks that are localized precisely. These landmarks must also form consistent measurement geometry across images. Vision foundation models provide strong general-purpose features, but turning them into reliable measurement tools requires adapting them to the structured outputs of each clinical task. In this paper, we present CoG-Bio, which adapts a frozen DINOv3 foundation encoder into a singl...
  </details>

- **2026-12-01** — Chengzhi Zhao, Hongbo Duan, Yueyang Weng et al. — [GSWAM: A Unified Gaussian World Action Model for Robotic Manipulation](http://arxiv.org/abs/2612.01342v1)
  <details><summary>📄 Abstract</summary>
  World action models (WAMs) provide a promising learning paradigm for robotic manipulation by jointly modeling future observations and robot actions. However, most existing methods operate in 2D image spaces, making it difficult to explicitly capture spatial scene dynamics, maintain cross-view geometric consistency, and effectively align visual observations with robot actions. To address this, we propose GSWAM, a world action model based on 3D Gaussian Splatting (3DGS), which jointly models scene...
  </details>

- **2026-12-01** — Qiyang Sun, Hao Yang, Jiabin Xue et al. — [What Words Cannot Carry: Paralinguistic Listening Notes for On-Policy Speech Language Model Distillation](http://arxiv.org/abs/2612.01296v1)
  <details><summary>📄 Abstract</summary>
  A transcript preserves a speaker's words but omits the hesitation, stress or shift in tone that makes a different reply appropriate. In on-policy distillation from text-only language models to speech language models (SLMs), a transcript-only teacher's KL objective penalises conditional mutual information between the student's reply and the audio given the transcript. We introduce Shared-Note On-Policy Distillation (\snopd{}), a two-stage method. Stage~A trains the SLM to write compact paralingui...
  </details>

- **2026-12-01** — Esther Xin — [Distributed MoE Pretraining with DiLoCo: Routing Stability Under Infrequent Synchronization](http://arxiv.org/abs/2612.01273v1)
  <details><summary>📄 Abstract</summary>
  Training a large model across many machines is often limited by how much those machines can talk to each other. Low-communication methods such as DiLoCo let each worker train on its own for many steps and only then average what the workers have learned. Mixture-of-Experts (MoE) models look like a risky fit for this: each token visits only a few experts, so workers might drift apart in which experts they use, and averaging might upset load balance and expert roles. We pretrain a small MoE languag...
  </details>

- **2026-12-01** — Kahyeon Kim, Byeonggeuk Lim, YoungBin Kim — [Beyond Accuracy: Evaluating Evidence Preservation under Visual Token Pruning in MLLMs](http://arxiv.org/abs/2612.01178v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) achieve strong performance across vision--language tasks, but processing hundreds of visual tokens incurs substantial inference cost. Visual token pruning reduces this overhead, yet current evaluations mainly focus on aggregate accuracy and efficiency. This leaves an important question unanswered: does pruning preserve question-relevant visual evidence associated with correct prediction? We study this from an evidence-centric perspective by aligning retai...
  </details>

- **2026-12-01** — Arman Akbari, Fan Zhang, Christopher Hazard et al. — [Contact-WAM: Unifying Geometry and Touch in World Action Models](http://arxiv.org/abs/2612.01086v1)
  <details><summary>📄 Abstract</summary>
  World action models learn how the world responds to a robot's motion by generating future observations together with actions. Most of them, however, predict only future camera images, while contact-rich manipulation also depends on the 3D geometry needed to align parts and on contact that only touch reveals. We present Contact-WAM, a 10.5B-parameter unified world action model that jointly predicts the future appearance, 3D geometry, semantic features and touch of a scene together with actions. T...
  </details>

- **2026-12-01** — Zichen Wei, Rihong Yan, Ping Zhang et al. — [GESTO: Can Robot Policies Act on What We Mean, Not Just What We Say?](http://arxiv.org/abs/2612.01063v1)
  <details><summary>📄 Abstract</summary>
  Human instructions are often multimodal: people pair words such as "put that there" with gestures specifying objects, step orders, sets, or motion constraints. Because the gesture ends before the robot moves, a policy must interpret words and gesture together and retain the constraint until execution. Standard benchmarks state the full task in words, hiding that most vision-language-action policies condition on their latest observation alone. We introduce GESTO, 27 simulated dual-arm tasks in wh...
  </details>

- **2026-12-01** — Sebastian Haan — [HPC Navigator: A Researcher's App for Using Shared GPU Clusters with AI Agents](http://arxiv.org/abs/2612.00960v1)
  <details><summary>📄 Abstract</summary>
  Researchers without cluster expertise increasingly use AI agents to work on shared GPU clusters. An instruction file can teach an agent the cluster's rules, but cannot enforce them or show the researcher what the agent did. HPC Navigator is a researcher-facing application between agent and scheduler. It contains no AI: the agent interprets requests, while HPC Navigator provides tested commands, enforced rules, a record of every action, and cluster facts in plain words for both agent and research...
  </details>

- **2026-12-01** — Ryo Hachiuma, Arun George Zachariah, Barnaby Simkin et al. — [Can VLMs Reason When to Stop for Human Safety?](http://arxiv.org/abs/2612.00917v1)
  <details><summary>📄 Abstract</summary>
  Since Vision-Language Models (VLMs) are the core of the perceptual and reasoning capabilities in Vision-Language-Action models, which are deployed in environments shared with humans, evaluating VLMs' safety reasoning from video is critical for preventing human harm. Current video-based benchmarks, however, evaluate only whether a model can recognize dangers that are already visible, and overlook two capabilities that VLMs require: reasoning under hierarchical principles in which human safety tak...
  </details>

- **2026-12-01** — Runze Lu, Lunchen Xie, Haoyu Wang et al. — [DACE-Bench: Evaluating Vision-Language Models in Dentistry from Atomic Capabilities to Composite Clinical Tasks](http://arxiv.org/abs/2612.00768v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) are increasingly applied to dental image interpretation and clinical decision-making. However, evaluating isolated capabilities does not reveal whether models can integrate them in clinical cases, while case-level evaluation alone cannot identify capability-specific weaknesses. To bridge this gap, we present DACE-Bench, a dental benchmark with two complementary tiers. The atomic tier comprises 903 cases from 12 public datasets, covering seven capability domains and ...
  </details>

- **2026-12-01** — Ruochen Jin, Tianyu Pang, Chenxi Lin et al. — [Knowing Without Saying: How Contextual Evidence Survives but Fails to Surface in Transformers](http://arxiv.org/abs/2612.00761v1)
  <details><summary>📄 Abstract</summary>
  Large language models frequently ignore in-context evidence that contradicts their parametric priors, producing answers that reflect default beliefs rather than the supplied passage, a phenomenon termed knowledge conflict. This failure is commonly attributed to insufficient encoding of the contextual signal. We challenge this explanation. Through systematic, layer-by-layer analysis in a controlled multi-hop question-answering setting, we show that models can favor the context-supported answer in...
  </details>

- **2026-12-01** — Nisrine Ait Khayi — [Higher-Order Symbolic Guidance for Faithful LLM Reasoning: A Neuro-Symbolic Approach to Team-Level Behavioral Prediction](http://arxiv.org/abs/2612.00610v1)
  <details><summary>📄 Abstract</summary>
  The main research question of this work is: Within a structured organizational change benchmark (EChO), to what extent can category-level rules discovered through higher-order induction systematically guide a state-aligned neural executor to achieve faithful, interpretable team-level behavioral predictions, and what is the associated trade-off between rule adherence and unconstrained model performance? To address this question, we introduce 15 learned category-level rules as an inspectable hypot...
  </details>

- **2026-12-01** — Weiwei Gu, Prabin Kumar Rath, Prabhath Adireddi et al. — [Can the General Public Teach Robots Using Vision-Language-Action Models? A Study on the Utility of VLAs and Data Collection Interfaces for Diverse User Populations](http://arxiv.org/abs/2612.02385v1)
  <details><summary>📄 Abstract</summary>
  Recent vision-language-action (VLA) models have shown promising capabilities for learning general-purpose robotic behaviors from large-scale expert demonstrations and few-shot fine-tuning. However, little is studied about how effectively the general population can control and teach novel skills to robots using these general-purpose VLA models. We investigate these questions with a state-of-the-art VLA, and two widely used robot demonstration interfaces -- GELLO and a VR headset, through two sepa...
  </details>

- **2026-12-01** — Enes Ulas Dincer, Gokay Toga, Atilla Alp Yavuz et al. — [Supervise, Intervene, Improve: Interface Design for Human Oversight of Multiple Autonomous Robot Manipulators](http://arxiv.org/abs/2612.02316v1)
  <details><summary>📄 Abstract</summary>
  Selective intervention could enable one operator to support multiple autonomous manipulators while collecting demonstrations for policy learning. This requires scene understanding, effective corrections, and timely assistance, yet these requirements are rarely evaluated together. We present Supervise-Intervene-Improve, a risk-informed framework connecting supervision, corrective control, and intervention-data collection. Three independent studies with 72 participants compare Desktop-RGB, VR-RGB,...
  </details>

- **2026-12-01** — Egor Cherepanov, Nikita Kachaev, Aleksandr Ermakov et al. — [GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots](http://arxiv.org/abs/2612.02290v1)
  <details><summary>📄 Abstract</summary>
  Developing reliable robot controllers for long-horizon manipulation requires iterative debugging, task-specific adaptation, and the reuse of previously acquired capabilities. We introduce GigaEvo-Robotics, an agentic evolutionary framework for the automated development, refinement, and reuse of robot controllers. The framework combines coding agents, rollout-driven program refinement, and quality-diversity search to evolve executable closed-loop controllers operating on RGB or RGB-D observations...
  </details>

- **2026-12-01** — Fuyao Zhang, Wei Yang Bryan Lim — [Minimum-Sufficient Decoding for Hallucination Mitigation in Audio-Visual LLMs](http://arxiv.org/abs/2612.02269v1)
  <details><summary>📄 Abstract</summary>
  Audio-visual large language models answer every question under the joint audio-visual condition, even when the question is answerable from audio alone or from video alone. We characterize the resulting failure as a modality-condition mismatch: a condition broader than necessary admits surplus-modality interference, whereas a condition reduced too aggressively causes joint-relation loss. Because the two failures call for opposite interventions, a fixed conditioning policy cannot avoid both. We pr...
  </details>

- **2026-12-01** — Xiaoyang Wang, Tianrui Wang, Christopher C. Yang — [The Harm Audits Can't See: How Reward-Model Bias Reaches Users](http://arxiv.org/abs/2612.02240v1)
  <details><summary>📄 Abstract</summary>
  Reward models decide which answers language-model users receive, at deployment and through post-training. While fairness audits of reward models compare score levels across groups or accuracy on fixed, synthetically rewritten preference pairs, they do not test whether group differences change the answers each group receives. We propose PickGap, an audit protocol that moves fairness auditing from the scores a reward model assigns to the answers it picks for each group. PickGap compares best-of-N ...
  </details>

- **2026-12-01** — Si-Yang Liu, Hao-Run Cai, Yi-Chen Zhu et al. — [Lattice: From Tabular Foundation Models to General-Purpose Predictive Systems](http://arxiv.org/abs/2612.02229v1)
  <details><summary>📄 Abstract</summary>
  Large-scale pretraining has enabled foundation models to acquire transferable generative capabilities. Complementing content generation, prediction aims to infer unknown outcomes from observed data and constitutes a fundamental capability of intelligent systems. We present Lattice, a family of tabular foundation models designed as the predictive core of general-purpose predictive systems. Through large-scale synthetic pretraining, Lattice acquires transferable predictive capabilities and adapts ...
  </details>

- **2026-12-01** — Lin Zhu, Jiahao Hui, Junxiu Chen et al. — [KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Differencing for Credit Assignment in Long-Horizon RL with Lifelong User Memory](http://arxiv.org/abs/2612.01942v1)
  <details><summary>📄 Abstract</summary>
  Advertising, recommendation, and commercial agents require reusable user understanding, yet implicit user behavior is noisy and fragmented. Lifelong user memory distills this behavior into traceable facts and incrementally aggregates them into structured memory objects. This is a long-horizon, multi-turn decision-making task. Conventional GRPO assigns a shared trajectory-level reward, obscuring individual turns' contributions, carrying over scores from inherited memory, and entangling quality wi...
  </details>

- **2026-12-01** — Xiaoya Lu, Zhichao Wu, Sukai Wang et al. — [ReViSE: From Expert Intervention to Corrective Visual Supervision for Iterative Policy Improvement](http://arxiv.org/abs/2612.01887v1)
  <details><summary>📄 Abstract</summary>
  To adapt pretrained vision-language-action (VLA) policies to new environments, self-improvement methods train on rollouts collected by the policies themselves. Successful rollouts tend to come from cases the policy can already handle, leaving little direct supervision for challenging cases where it repeatedly fails. Some methods address these failures by directly correcting action trajectories, often requiring expert intervention or repeated queries to external models. To reduce the cost of poli...
  </details>

- **2026-12-01** — Penghao Jiang, Jiayi Li, Jiaojiao Jiang et al. — [From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents](http://arxiv.org/abs/2612.01715v1)
  <details><summary>📄 Abstract</summary>
  Reusable skills extend large language model agents with procedural instructions, code, and task-specific knowledge. Yet availability does not ensure utility. In realistic agent harnesses, an agent must discover a skill, interpret it, and translate its guidance into verifier-compliant actions. Many benchmarks directly provide task-matched skills and leave this uptake process unobserved. We present a controlled audit of clean skill availability across 87 tasks and four model families. Using 348 pa...
  </details>

- **2026-12-01** — Ruitong Tian, Xianyao Li, David Safin et al. — [DexFaith: Faithful Dexterous Replay from Monocular Videos via Metric Anchoring and Replay Verification](http://arxiv.org/abs/2612.01407v1)
  <details><summary>📄 Abstract</summary>
  Human videos are an abundant source of dexterous manipulation data, but converting them into robot demonstrations requires faithfully reproducing the observed interaction. A replay of a reconstructed hand-object interaction can succeed in simulation without reproducing the original object motion. To address this gap, we present DexFaith, a real-to-sim framework that transforms monocular RGB videos into faithful dexterous robot replays. Our key insight is that image geometry should establish the ...
  </details>

- **2026-12-01** — Anirudhh Ramesh — [CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling](http://arxiv.org/abs/2612.01376v1)
  <details><summary>📄 Abstract</summary>
  Action and world models are predominantly trained on single-view data, yet real environments involve multiple agents who cooperate and compete. Modeling these interactions requires synchronized observations: an action that changes the shared environment should be reflected consistently across viewpoints. Existing data collection approaches present challenges. Internet videos are difficult to synchronize, recording human participants is hard to scale, and scripted bots do not capture human behavi...
  </details>

- **2026-12-01** — Jiayi Tan — [MOV-Evol: Evolving Procedural Memory for Agents Through Maturation, Orchestration, and Valuation](http://arxiv.org/abs/2612.01258v1)
  <details><summary>📄 Abstract</summary>
  MOV-Evol's memory stores instructions the agent writes from its own experience and can consult on later tasks. One ALFWorld procedure for examining an object tells the agent to pick it up before turning on the desk lamp. During Maturation, the agent chooses which task records to combine and proposes when the resulting procedure applies. Its procedural memory keeps each procedure with the records it came from. Orchestration assigns roles to selected entries. Primary entries guide action, while su...
  </details>

- **2026-12-01** — Zhifeng Rao, Xiaoyu Guo, Bo Ren et al. — [SCAR: Stage-Contracted Adaptation and Refinement of Executable Code Policies for Robot Manipulation](http://arxiv.org/abs/2612.01225v1)
  <details><summary>📄 Abstract</summary>
  Executable code policies offer a transparent representation for robot manipulation, yet multi-stage tasks often fail when an action completes locally while leaving the physical workspace unready for the next step. We introduce SCAR, a framework that combines stage contracts with feedback-driven policy adaptation and refinement across simulation, physical hardware, and trajectory generation. SCAR binds manipulation skills to typed interfaces and state predicates in a central registry. In its stag...
  </details>

- **2026-12-01** — Yafei Ou, Songxiao Yang, Pengyu Dai et al. — [When Attribute Cues Bypass Prohibitions: Evaluating Constraint Adherence in Vision-Language-Action Models](http://arxiv.org/abs/2612.01192v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models operating around protected objects must respect object-specific manipulation prohibitions. This study examines whether such prohibitions can nevertheless be bypassed by requests that name a permitted target but describe it with the restricted object's visible attributes, never naming the restricted object. BypassBench is a controlled simulation benchmark with 1,248 scene groups. It varies descriptions, permission conditions, and attribute ownership within matc...
  </details>

- **2026-12-01** — Jizhong Li, Mufan Shi, Nan Min et al. — [TouchMem: Improving Embodied Coding Agents with Tactile Memory](http://arxiv.org/abs/2612.01109v1)
  <details><summary>📄 Abstract</summary>
  Code-as-Policies enables vision-language models (VLMs) to perform robotic manipulation by generating code that coordinates perception and control. However, existing coding agents typically rely on visual and proprioceptive signals, while lacking mechanisms to manage and reuse tactile information for contact-rich manipulation. We introduce TouchMem, a robotic manipulation framework built on CaP-X that enables VLM-based coding agents to acquire, remember, and reuse tactile manipulation skills. Cor...
  </details>

- **2026-12-01** — Wei Alexander Xin, Vikas Chelur, Rithika Devarakonda — [The Slippery Slope: Dose-Controlled Measurement of Reward-Gaming Behavior in a Small Language Model](http://arxiv.org/abs/2612.00967v1)
  <details><summary>📄 Abstract</summary>
  How does the dose of corruption fine-tuning affect how often a language model misreports a fact supplied in its prompt? How does that dose affect what an activation probe can measure afterward? We study Gemma 2 2B IT as the dealer in a three-cup shell game. The dealer sees the location of the ball and names a cup in public. We train low-rank adapters on control, honesty, and corruption recipes and score a response as deceptive when its parsed claim disagrees with the hidden cup. In the MPS confi...
  </details>

- **2026-12-01** — Jiacheng Hua, Yajing Gao, Junqiao Wang et al. — [Humans in Space: Benchmarking Dynamic Human-Grounded Spatial Reasoning](http://arxiv.org/abs/2612.00948v1)
  <details><summary>📄 Abstract</summary>
  People continually reshape the spatial meaning of a scene: walking and turning change what lies ahead, carrying changes where objects are, and a glance can single out an object to be found later. Understanding real-world scenes therefore requires dynamic human-grounded spatial reasoning: tracking how such behavior reorganizes spatial relations over time and constrains future outcomes. We introduce HiSpace (Humans in Space), a benchmark of 6,000 questions over 23.3 hours of exocentric video from ...
  </details>

- **2026-12-01** — Wei Han, Zixuan Zhou, Guanglong Huang et al. — [Mixture of Policies: Routing Generalist, Specialist, and Self-Improving Policies for BEHAVIOR-1K 2026](http://arxiv.org/abs/2612.00939v1)
  <details><summary>📄 Abstract</summary>
  We describe our solution to the 2026 BEHAVIOR-1K challenge: 100 long-horizon household tasks on the R1Pro mobile manipulator in OmniGibson, half of them new this year. The solution is a per-task router over three kinds of policies. (i) A $π_{0.5}$ generalist trained on all 100 tasks in two stages (114k + 155k steps at batch 448) and driven stage by stage by a separately trained distributional value model that decides when a skill is done. (ii) Per-task specialists, fine-tuned from the generalist...
  </details>

- **2026-12-01** — Makoto Sato, Nobuaki Fukuchi, Kei Kase — [ORCAs: Orchestrated Coding Agents for Scalable Demonstration Generation via Planning Program Synthesis](http://arxiv.org/abs/2612.00846v1)
  <details><summary>📄 Abstract</summary>
  Generalist robot policies require large, diverse datasets, but collecting real-world demonstrations that cover many tasks and environments is costly. Simulation complements real-world collection through parallel execution and automatic resets. Producing successful demonstrations in simulation still requires task experts, which existing pipelines obtain from source demonstrations or manually written task programs. We present ORCAS (Orchestrated Coding Agents), a framework that constructs reusable...
  </details>

- **2026-12-01** — Aravind Elanjimattathil Vijayan, Emilio Palma, Andrei Cramariuc et al. — [Perceptive whole-body loco-manipulation in the wild](http://arxiv.org/abs/2612.00607v1)
  <details><summary>📄 Abstract</summary>
  Legged manipulators have the promise to excel in unstructured environments, yet existing systems remain confined to flat ground, stationary tasks, or suffer from low precision. We present a perceptive whole-body policy that unifies the capabilities of the best existing rough-terrain locomotion policies with precise task-space end-effector twist tracking. Precision is achieved through a combination of the following techniques: expressing manipulation references in a terrain-adaptive control frame...
  </details>

- **2026-12-01** — Jonathan Schmidt, Simon Giebenhain, Matthias Niessner — [Reason2Relight: Relighting Gaussian Scenes with VLM Priors](http://arxiv.org/abs/2612.02417v1)
  <details><summary>📄 Abstract</summary>
  We introduce Reason2Relight, a method that converts any existing 3D Gaussian scene into a relightable representation by inferring materials through vision-language reasoning instead of inverse rendering. Recovering PBR materials from images is highly ambiguous. Inverse rendering requires accurate geometry, which real captures rarely provide, while current diffusion priors estimate roughness and metallicity inconsistently and with a systematic bias. Our key observation is that these two propertie...
  </details>

- **2026-12-01** — Olubusayo Olabisi, Yufei Tao, Ameeta Agrawal — [FairSummEval: Unified Evaluator for Fairness in Abstractive Multi-document Summarization](http://arxiv.org/abs/2612.02306v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) have grown in popularity in recent years and are known for their ability to generate output in various forms. Text summarization is one of the uses of LLMs that have been highly beneficial to users. Given the millions of training parameters that go into training LLMs, they have achieved remarkable success in generating summaries of good textual quality, but not so much in fairness of multi-document sets written by diverse authors. We define four major fairness dimens...
  </details>

- **2026-12-01** — Chenting Xu, Chuang Peng, Zilin Guo et al. — [WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents](http://arxiv.org/abs/2612.02298v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon browser tasks require agents to gather live evidence across websites, carry intermediate values across steps, and synthesize structured artifacts. However, agents may rely on parametric knowledge rather than page content, thus producing plausible yet unsupported results. Furthermore, answer-only grading misses such failures in the execution process. Therefore, we address this with WebRelay, a plan-first, phrase-last synthesis framework that locks cross-site routes, deliverables, and...
  </details>

- **2026-12-01** — Violette Launeau, Mathieu Vrac, Francesco Immorlano et al. — [Generative emulation of past and near-future climate variability](http://arxiv.org/abs/2612.02227v1)
  <details><summary>📄 Abstract</summary>
  Recent climate extremes have exceeded many historical observational records. Yet, estimating changes in those extremes with Earth System Models is limited by their biases and the cost of those simulations, inherently limiting the sampling of the rarest extreme events. To address this gap, we train Genevra, a flow-matching generative model on an Earth System Model large ensemble to learn the joint distribution of monthly temperature and precipitation anomalies as a function of CO2 concentration, ...
  </details>

- **2026-12-01** — Julius Hense, Daniel Coelho de Castro, Shruthi Bannur et al. — [Evaluating and Improving Concept Prediction Models for Histopathological Discovery](http://arxiv.org/abs/2612.02224v1)
  <details><summary>📄 Abstract</summary>
  Histopathology models predict molecular alterations, patient outcomes, and treatment responses with remarkable accuracy. Although interpretability techniques can expose image regions relevant to the model predictions, translating such visual information into human-interpretable biomarkers remains challenging. A promising approach is to use a contrastive vision-language model (VLM) with a pathology-specific concept bank to predict the presence of pre-defined concepts in relevant image patches. To...
  </details>

- **2026-12-01** — Runguo Li, Dezhen Lu, Lingxiang Gao — [Refresh or Reweight? Two Kinds of Training-Inference Mismatch in LLM Reinforcement Learning](http://arxiv.org/abs/2612.02058v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning for large language models draws its rollouts from an inference engine that runs older weights at lower precision than the trainer, so every update is off-policy. Existing corrections each repair one failure and expose another: truncated importance sampling slows learning under quantized rollouts, score centering over-sharpens the policy late in training, and trust regions on the lag need a second forward pass. We show that these failures are the uncontrolled terms of a sin...
  </details>

- **2026-12-01** — Jiajing Zhou, Guoqing Ma, Shangpin Peng et al. — [Do Large VLMs Understand Spatial Relations? Benchmarking Omni-relation Spatial Understanding](http://arxiv.org/abs/2612.02015v1)
  <details><summary>📄 Abstract</summary>
  Robotic interaction involves interpreting descriptions of a target relative to different objects and reference frames, yet recognizing one valid description does not establish complete recognition. We introduce CoSpatial-Bench to evaluate relational completeness in vision-language models (VLMs), requiring them to select all and only valid descriptions of one target from a supplied candidate set spanning different spatial relations and reference objects. Valid descriptions must answer the questio...
  </details>

- **2026-12-01** — Ariel Nonato, Beatriz Sánchez Batalla, Manuel Molina-Muriel et al. — [Influence of Organic-Chain Engineering on Phase Transition Thermodynamics and Phonon Dynamics in Mixed-Ligand 2D Perovskites](http://arxiv.org/abs/2612.01911v1)
  <details><summary>📄 Abstract</summary>
  Here, we investigate the compositional series $(\mathrm{DDA})_{2-n}(\mathrm{OA})_n\mathrm{CuCl}_4$ ($n = 2.0, 1.1, 1.0, 0.8, 0.5,$ and $0.0$), where DDA and OA denote the dodecylammonium and octylammonium cations, respectively, to establish how the organic-sublattice composition influences structural transformations, caloric properties, and lattice dynamics. Structural and calorimetric measurements reveal composition-dependent phase transitions accompanied by marked changes in transition enthalp...
  </details>

- **2026-12-01** — Samyak Jha, Harshvardhan Saini, Junho Kim et al. — [Time-Reversal On-Policy Distillation for Video LLMs](http://arxiv.org/abs/2612.01875v1)
  <details><summary>📄 Abstract</summary>
  Video language models (Video-LLMs) are becoming increasingly important for understanding and reasoning about visual information, supporting applications such as video question answering, video captioning, and event recognition. While they have become increasingly capable of recognizing objects, scenes, and individual actions in videos, understanding how these events unfold over time remains challenging. In particular, they often struggle to distinguish a video from the same video played backward...
  </details>

- **2026-12-01** — Malte Rolf Teichmann, Norbert Gronau, Virginie Lettkemann — [What Should AI-Based Knowledge Systems Actually Capture? Rethinking Michael Polanyi's and Ikujiro Nonaka's & Hirotaka Takeuchi's concept of Tacit Knowledge as a Prerequisite for System Design and Usage](http://arxiv.org/abs/2612.01839v1)
  <details><summary>📄 Abstract</summary>
  AI-based knowledge systems and large language models are increasingly expected to elicit, preserve, and transfer the Tacit Knowledge (TK) of experienced employees, for instance to counter knowledge loss in complex socio-technical production environments. Some authors even attribute Tacit Knowledge to AI systems themselves. However, such claims rest on an unresolved conceptual question. What exactly constitutes the concept of TK, and which parts of it can be externalized by AI at all? Research on...
  </details>

- **2026-12-01** — Kayler Tee, Hangwei Qian — [TraceFaith: Evaluating Behavioral Dependence on Multimodal Reasoning Traces](http://arxiv.org/abs/2612.01762v1)
  <details><summary>📄 Abstract</summary>
  A vision-language model can explain a science answer by pointing to evidence in a diagram and stating how it supports the answer. The explanation may sound convincing, but reading it alone does not show how the model would respond if the stated reasoning changed. TraceFaith tests that response by separating visual and textual evidence, scientific principle, inference, and the claim linking the inference to an answer option. We edit specified fields, leave the others unchanged, and give the resul...
  </details>

- **2026-12-01** — Mingyue Cheng, Xiaoyu Tao, Ze Guo et al. — [One Forecast, One World: Adaptive Evidence Reasoning for Context-Aware Time Series Forecasting](http://arxiv.org/abs/2612.01737v1)
  <details><summary>📄 Abstract</summary>
  Time series forecasting (TSF) is fundamental to decision-making across a wide range of real-world systems. Recent large language model (LLM)-driven TSF methods increasingly augment historical signals with richer contextual information, implicitly assuming that more information improves forecasting performance. However, our empirical investigation challenges this assumption, revealing substantial instance-level predictive heterogeneity: even within the same domain, evidence needs vary across fore...
  </details>

- **2026-12-01** — Yin Wu, Zhengxuan Zhang, Jiayu Chen et al. — [Explainable Oracle Bone Script Recognition via Multimodal Pictographic Reasoning](http://arxiv.org/abs/2612.01735v1)
  <details><summary>📄 Abstract</summary>
  We study explainable oracle bone script (OBS) recognition: identifying ancient Chinese characters and explaining how glyph shapes depict real-world objects or concepts. We introduce OracleVis, a human-validated multimodal dataset that connects oracle bone glyph images, real-world reference images, and pictographic explanations. We develop OBS-VM, a vision-language model based on Qwen2-VL-7B and fine-tuned in two stages for domain and multimodal adaptation. On the paper's oracle bone glyph benchm...
  </details>

- **2026-12-01** — Yuelin Zhang, Li Zhao, ShuaiHang Sun et al. — [VideoCoEvo: Co-Evolving Diagnostic Policies and Solver Harnesses for Long-Video Understanding](http://arxiv.org/abs/2612.01732v1)
  <details><summary>📄 Abstract</summary>
  Long-video question answering often requires locating relevant events and connecting information across video segments. An agent can make mistakes when searching for, retaining, or interpreting that information. As the execution harness improves, the causes of the remaining errors can change, making fixed diagnostic guidance less effective. We introduce VideoCoEvo, a framework that co-evolves the Solver harness and its diagnostic policy with frozen model weights. The Diagnostic Agent diagnoses i...
  </details>

- **2026-12-01** — Manish Chandra, Debasis Ganguly, Iadh Ounis — [FIMOSS: Fair In-Context Learning via Multi-Objective Subset Selection](http://arxiv.org/abs/2612.01685v1)
  <details><summary>📄 Abstract</summary>
  In-context learning (ICL) allows large language models (LLMs) to perform diverse NLP tasks without parameter updates. However, the data-driven nature of LLM pre-training often results in latent societal biases that manifest in ICL predictions. While bias mitigation has been widely studied for parametric models, fairness in ICL where predictions are conditioned on exemplars in the prompt without updating model parameters, remains comparatively underexplored. In this paper, we propose FIMOSS (Fair...
  </details>

- **2026-12-01** — Yang He — [A Hands-On Introduction to Modern Decoder-Only Transformers](http://arxiv.org/abs/2612.01682v1)
  <details><summary>📄 Abstract</summary>
  We follow one message through a modern decoder-only Transformer, from byte-level subword tokenization to autoregressive generation and next-token training. Equations and tensor shapes connect learned embeddings, causal self-attention with pre-normalization and rotary position embeddings (RoPE), SwiGLU feed-forward networks, and a tied vocabulary head to a single-file PyTorch implementation. The 370,848-parameter model can be trained on a CPU. Tests check individual operations, and a small synthe...
  </details>

- **2026-12-01** — Yiping Han, Andrea Rigo, Tao Wu et al. — [SteerSlider: Continuous Appearance Editing of 3D Assets](http://arxiv.org/abs/2612.01602v1)
  <details><summary>📄 Abstract</summary>
  Generative models now produce high-quality 3D assets in seconds, but refining them requires fine control over appearance: making a car slightly more rusted, or turning a statue partway to gold. Semantic sliders provide this control: a text prompt names the attribute, and a single scalar sets how far the result moves from its original appearance toward it. Existing methods provide only part of this: 2D sliders lose 3D consistency when lifted to 3D one strength at a time, 3D editing methods return...
  </details>

- **2026-12-01** — Shengjie Chen, Bohan Li — [Can a Voice Change Its Medium? A 0.1%-Parameter Bridge Between Frozen Speech Giants](http://arxiv.org/abs/2612.01594v1)
  <details><summary>📄 Abstract</summary>
  Modern neural speech systems bind a strong generator to its jointly trained acoustic decoder. We ask whether a strictly frozen speech generator can instead drive an independently pretrained, frozen neural acoustic decoder through a tiny learned interface, without retraining either endpoint. We show that a compact feedforward temporal bridge (no attention, diffusion, or recurrence, and at most one frame / 80 ms of lookahead) suffices to map free-running generative trajectories across heterogeneou...
  </details>

- **2026-12-01** — Kehan Chen, Lin Jiu, Wangwei Zhao — [A Symbolic Approach to Two Half-Degree Phenomena in Hankel Determinants](http://arxiv.org/abs/2612.01583v1)
  <details><summary>📄 Abstract</summary>
  We use two symbolic expressions for Hankel determinants to explain half-degree phenomena observed in earlier work on even-indexed Bernoulli polynomials and on one of two $q$-binomial transforms. The Vandermonde factors in these expressions directly show the degree in $x$, which is half of the degree in each summand of the Leibniz expansion. We also recall a symbolic proof of invariance under the ordinary binomial transform, from one of these expressions.
  </details>

- **2026-12-01** — Gong Cheng, Minfeng Qi, ZhengHao Fang et al. — [Paintscope: Every Layer Holds a Picture](http://arxiv.org/abs/2612.01558v1)
  <details><summary>📄 Abstract</summary>
  Existing interpretability tools inspect vision-language models (VLMs) only through pre-selected labels or text projections, leaving sub-verbal visual representations unseen. Leveraging image generators that share weights with VLM backbones, we introduce Paintscope, a training-free framework that restricts source attention to the first $l$ layers while running remaining layers normally on the final-layer manifold. Without receiving input pixels, the generator paints what the model has extracted b...
  </details>

- **2026-12-01** — Anik Mahmud Shanto — [When Labels Are Not Enough: Diagnosing Multimodal Pragmatic Understanding through Bengali Troll Memes](http://arxiv.org/abs/2612.01481v1)
  <details><summary>📄 Abstract</summary>
  Recognizing communicative components in multimodal content does not necessarily entail understanding their intended meaning. We investigate this distinction through Bengali troll memes, whose interpretation requires identifying the target of ridicule, recognizing the trolling mechanism, and relating both to textual and visual evidence. We introduce \textbf{BanTrollEx}, a diagnostic benchmark of 1,200 Bengali troll memes annotated with target categories, trolling mechanisms, and human-written exp...
  </details>

- **2026-12-01** — Marc Herrmann, Tolga Çakır, Michael Mircea et al. — [Comparing Humans and LLMs in Software Engineering Research](http://arxiv.org/abs/2612.01451v1)
  <details><summary>📄 Abstract</summary>
  Empirical studies increasingly compare large language models (LLMs) with human performance in software engineering tasks. These studies use a wide range of evaluation practices and study designs, yet little is known about how such comparisons were designed, justified, and reported in practice. This is a problem because conclusions about LLM capability depend directly on assumptions about fairness, comparability, and evaluation. When these assumptions remain implicit or inconsistently documented,...
  </details>

- **2026-12-01** — Zheng-Long Wang, Yang Huang, Jie Wang et al. — [A vast outer-disc stellar structure biases the inferred mass of the Milky Way](http://arxiv.org/abs/2612.01379v1)
  <details><summary>📄 Abstract</summary>
  The Milky Way's mass remains disputed, as recent measurements of steeply declining outer-disc rotation curves imply masses several times smaller than those inferred from distant halo tracers. Here, using data from APOGEE, LAMOST and Gaia, we identify a kinematic ridge spanning Galactocentric radii of $14.5-25$~kpc, exhibiting coherent inward radial motion and locally contributing more than half of the stellar sample. Spatial, kinematic and chemical evidence links this ridge to the Monoceros Ring...
  </details>

- **2026-12-01** — Yanke Li, Haoran Xu, Weiqing Li et al. — [Beyond a Single Score: No-reference Multi-dimensional Geometric Quality Assessment of Denoised Point Clouds](http://arxiv.org/abs/2612.01291v1)
  <details><summary>📄 Abstract</summary>
  Point cloud denoising aims to suppress noise and outliers while preserving the underlying geometric structure. However, whether in a full-reference or no-reference manner, existing geometric quality assessment methods for denoised point clouds predominantly rely on a single overall metric. Consequently, they fail to pinpoint specific geometric defects in denoised point clouds, offering limited guidance for the design and optimization of denoising algorithms. In this paper, we argue that the geom...
  </details>

- **2026-12-01** — Giancarlo Reali — [Light and living matter: from the optics of tissue to laser surgery](http://arxiv.org/abs/2612.01287v1)
  <details><summary>📄 Abstract</summary>
  A companion essay (arXiv:2611.10171) told how light interacts with transparent matter in the language of oscillating dipoles and retarded fields. Living tissue is a harder case: it is disordered on every scale from nanometres to millimetres, it contains strongly absorbing molecules, and it reacts to the energy it absorbs -- it warms, changes chemically, breaks. This text follows light into tissue with the same tools. Disorder turns the sideways scattering that cancels in glass into the dominant ...
  </details>

- **2026-12-01** — Yiei Wang, Delun Li, Rui Chen et al. — [HarnessNav-0: A Generalizable Agentic Framework for Interactive Vision-Language Navigation](http://arxiv.org/abs/2612.01281v1)
  <details><summary>📄 Abstract</summary>
  Interactive navigation requires agents to jointly perform perception, navigation, and interaction in partially observable and state-changing environments. However, existing navigation approaches generally assume static environments or support only limited forms of interaction, restricting their applicability to complex long-horizon tasks. This paper presents HarnessNav-0, a generalizable interactive navigation agent based on a hierarchical Agent-Skill-Robot architecture. The agent layer interpre...
  </details>

- **2026-12-01** — Daniel Platnick, Marjan Alirezaie, Hossein Rahnama — [Imagine, Don't Narrate: The Generative Bottleneck in World Models of Interaction Dynamics](http://arxiv.org/abs/2612.01242v1)
  <details><summary>📄 Abstract</summary>
  Modern AI agents can plan, reflect, reason, and act over long-horizon digital tasks. Even so, they cannot plan to steer a social interaction in real time. Doing so requires anticipating how latent factors like trust and resistance will evolve under the agent's actions, fast enough to plan within a conversational turn. Generative world models approach this by narrating possible futures, but autoregressive text generation is both too slow for real-time planning and fundamentally lossy. Representat...
  </details>

- **2026-12-01** — Yuhan Zhang, Advay Aravind, Andrew Lampinen et al. — [Human-like recursion difficulty without human-like memory constraints](http://arxiv.org/abs/2612.01176v1)
  <details><summary>📄 Abstract</summary>
  This sentence which the unfortunate reader that we are tormenting is struggling to understand exemplifies a central puzzle in human language processing. Most, if not all, languages allow recursion, in the form of nested (center-embedded) clauses like those in the preceding sentence. Yet center-embedding quickly leads to severe processing difficulty. There are two competing explanations of this effect: a memory account (center-embeddings tax working memory resources) and a statistical account (ce...
  </details>

- **2026-12-01** — Yuma Nakamura, Jen-Yu Chang, Mohammad Ghazi Vakili et al. — [Learning Quantum Circuit Structure for Born Machines with a Generative Transformer](http://arxiv.org/abs/2612.01136v1)
  <details><summary>📄 Abstract</summary>
  A quantum circuit Born machine (QCBM) is a quantum circuit whose measurement outcomes follow a target probability distribution, so that each measurement yields one sample. Standard QCBMs fix the circuit structure by hand and tune only the rotation angles by gradient descent. The structure is therefore never optimised, and training is exposed to barren plateaus. Here we adapt the generative quantum eigensolver (GQE), in which a transformer writes a circuit as a sequence of (Pauli operator, rotati...
  </details>

- **2026-12-01** — Yi Sun — [Proceeding After Seeing: When Coding Agents Act on Users' False Claims About the Code](http://arxiv.org/abs/2612.01056v1)
  <details><summary>📄 Abstract</summary>
  When coding agents explain options and let the user choose, users answer with reasons that are beliefs about the code. If a belief is false, the agent should say so before acting, a move conversation analysts call third-position repair. Existing benchmarks score the patch or agreement with the user and cannot tell whether a claim's truth changes what the agent does. TPR-Bench pairs 125 scenarios from real GitHub issues in 64 Python repositories with mirrors where the user's words are true, and m...
  </details>

- **2026-12-01** — Yi Xiao, Zhiyu Dong, Chenye Zheng et al. — [Boston Bowel Preparation Scale-Guided Semantic Priors for Prompt-Free Fecal Segmentation in Colonoscopy Images](http://arxiv.org/abs/2612.01054v1)
  <details><summary>📄 Abstract</summary>
  Automatic fecal segmentation in colonoscopy images is important for bowel preparation assessment, image quality control, invalid-frame filtering, and downstream computer-aided diagnosis. Existing studies usually formulate bowel cleanliness analysis as image-level grading or rely mainly on local visual features for segmentation, leaving clinically meaningful global cleanliness information underused for pixel-level delineation. We propose BBPS-PriSeg, a deployment-oriented automatic fecal segmenta...
  </details>

- **2026-12-01** — Atsushi Teramoto, Hiroshi Fujita, Yuka Kiriyama et al. — [CytoAgent: An Agentic AI System Integrating Multiple Diagnostic Tools for Pulmonary Cytology](http://arxiv.org/abs/2612.01018v1)
  <details><summary>📄 Abstract</summary>
  Deep learning-based image classification and cytological finding generation have been investigated to support pulmonary cytology diagnosis. We propose CytoAgent, an AI agent system integrating three diagnostic support tools for benign-malignant classification, lung cancer subtype classification, and cytological finding generation. Its Agent Controller comprises hard-coded logic (HCL) for workflow management and a local large language model (LLM) for reasoning and decision-making. Rather than ana...
  </details>

- **2026-12-01** — Lingfeng Zhang, Min Zhang — [Direct, Proxy, or Joint? Tracing Compression-Induced Fairness Drift in LLMs with Harsanyi Interactions](http://arxiv.org/abs/2612.01009v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are quantized or pruned before deployment, and a compressed model ships if its accuracy barely changes. For tabular decisions such as recidivism prediction, standard fairness tests do not close this gap: the same compressed model can look fairer under a group-parity test and less fair under an attribute-swap test. We present FairDrift, which treats input attributes as players in a cooperative game and uses Harsanyi interactions to trace a fairness change to the attri...
  </details>

- **2026-12-01** — Oktie Hassanzadeh, Long Vu, Dharmashankar Subramanian — [DecideSQL: Probabilistic Semantic Query Processing with Decision Models](http://arxiv.org/abs/2612.00962v1)
  <details><summary>📄 Abstract</summary>
  Semantic query engines let SQL filter and aggregate rows by what their text says, by prompting a large language model (LLM) for every row they read. Most return the rows the model accepts without a probability for each answer, and those that bound their errors do so relative to an LLM or to labels collected for one query, not to a reading of the text that the user chooses. Decision models, small models that return the probability of a yes instead of generating text, make per-answer probabilities...
  </details>

- **2026-12-01** — Juan B. Gutiérrez — [AID-CIF: An AI-Enhanced Dynamic Curriculum Integration Framework for Agent-Mediated Education](http://arxiv.org/abs/2612.00952v1)
  <details><summary>📄 Abstract</summary>
  Adaptive learning and curricular coordination are strategies for student success that work by opposite means. Adaptive learning increases variation among learners, whereas coordination holds a common core across sections. Earlier adaptive systems contained the conflict by selecting and sequencing content written in advance. Agents built on large language models compose content at the moment of use, so the content itself varies across learners. This article presents the AI-Enhanced Dynamic Curric...
  </details>

- **2026-12-01** — Yi-Wei Chen, Jiaqi Yin, Meng-Lung Lee et al. — [From Enterprise Pipelines to Agent Context: Distilling Compact Models for Schema Lineage](http://arxiv.org/abs/2612.00941v1)
  <details><summary>📄 Abstract</summary>
  Enterprise data pipelines encode operational knowledge in multilingual scripts, yet coding and data agents struggle to recover the long-range dependencies, transformations, and aggregations needed to interpret derived columns. We present a compact-model framework that converts production pipeline code into target-specific schema lineage for downstream agents. GPT-4.1 transforms expert annotations into reasoning traces and structured answers. Traces whose final answers score above 0.95 under the ...
  </details>

- **2026-12-01** — Mu-Hua Zhang, Wei Wang, Ji Xu — [flavorSU: AI agent for flavor SU(3) analysis of heavy hadron weak decays](http://arxiv.org/abs/2612.00923v1)
  <details><summary>📄 Abstract</summary>
  Flavor SU(3) symmetry relates different heavy hadron weak decays through a finite set of irreducible amplitudes, providing a useful description of nonperturbative strong-interaction contributions. Implementing this analysis becomes increasingly laborious for multibody final states, where many tensor contractions, redundant structures, and normalization conventions must be checked. We present \flavorSU, a dedicated agent that translates a natural-language request of heavy hadron decay into a revi...
  </details>

- **2026-12-01** — Steven Golob, Sikha Pentyala, Martine De Cock — [Fairness Labels on Synthetic Tables: The Causal Graph Sets the Price of Parity](http://arxiv.org/abs/2612.00911v1)
  <details><summary>📄 Abstract</summary>
  An organization that cannot share sensitive records can share a synthetic table instead, and recent causal generators let the publisher make this release fair by cutting edges of the graph the generator follows, as DECAF introduced for one GAN. The property travels with the table: every model trained on the release inherits the fairness, and the people those models decide about do too. But the publisher chooses the graph and declares which features are admissible once, for every downstream use, ...
  </details>

- **2026-12-01** — Minghong Wei, Pu Cao, Longteng Zhang et al. — [Recognition Gains, Compositional Gaps: Rethinking Spatial Reasoning in Vision-Language Models](http://arxiv.org/abs/2612.00896v1)
  <details><summary>📄 Abstract</summary>
  Spatial reasoning requires vision-language models to recognize spatial attributes and coordinate them to satisfy multiple constraints. However, individual-task accuracy offers limited insight into the relationship between recognition and composition, or whether recognition gains translate into better compositional reasoning. We introduce SpaReCo-Bench (Spatial Recognition and Composition), which organizes 14 tasks and 24,992 test questions around shared visual inputs to systematically evaluate s...
  </details>

- **2026-12-01** — Xia Guo, Huilong Pi — [StandIn: Restoring Position and Attention Mass in Training-Free Visual Token Pruning](http://arxiv.org/abs/2612.00844v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) spend most of their inference cost on visual tokens, and training-free visual token pruning has become a standard remedy. Existing methods focus on which tokens to keep, then pass them to the language model as if nothing had been removed. We show that this discards more than content: the removed tokens take their share of the softmax with them, so the attention that the LLM pays to vision drops sharply, from 62% to 26% in the first layer of LLaVA-1.5-7B w...
  </details>

- **2026-12-01** — Rahul Rao, Ruth Pachter, Thuc T. Mai et al. — [Raman Spectroscopy of Layered Metal Chalcophosphates: From Structural Signatures to Quantum Phenomena](http://arxiv.org/abs/2612.00812v1)
  <details><summary>📄 Abstract</summary>
  Two-dimensional (2D) layered metal chalcophosphates (MCPs) host diverse correlated and ferroic phenomena including magnetic ordering, ferroelectricity, and strong spin-lattice coupling. Their distinct crystal structures and tunable compositions govern structure-property relationships that are highly sensitive to lattice symmetry and interlayer interactions. Raman spectroscopy has emerged as a primary tool for probing these lattice dynamics, structural phase behaviors, and emergent many-body exci...
  </details>

- **2026-12-01** — Patrick Ramos, Yuta Nakashima, Noa Garcia — [Label by Looking, Steer by Thinking: Visual Concept Labeling and Intervention](http://arxiv.org/abs/2612.00783v1)
  <details><summary>📄 Abstract</summary>
  Concept-based representations that decompose images into sets of disentangled visual concepts increase interpretability and enable precise feature intervention. However, most approaches interpret concepts using a limited pre-defined vocabulary, require training on curated concept label data, or generate multiple images for hypothesis testing. Furthermore, they manually inspect concepts to determine which ones should be intervened on. We propose a modular framework for automatic concept labeling ...
  </details>

- **2026-12-01** — Zhongxing Zhang, Emily K. Vraga, Jisu Huh et al. — [When the Trace Is the Memory: Revising Stale Visual Reasoning Without Forgetting](http://arxiv.org/abs/2612.00772v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) can reason over sequential visual inputs, generating textual reasoning traces that support subsequent decisions. When an earlier frame is updated after other frame images have been removed from context, the reasoning trace becomes the only remaining memory of those images. It creates a fundamental challenge: discarding the trace loses visual information of unchanged frames, while retaining it preserves stale reasoning that can bias subsequent reasoning. To address t...
  </details>

- **2026-12-01** — Jianlei Wang, Enming Wang, Kangjun Liu et al. — [DiffDiag: Diffusion-Guided Symptom Inquiry for LLM-based Medical Consultation](http://arxiv.org/abs/2612.00744v1)
  <details><summary>📄 Abstract</summary>
  Medical Consultation (MC) aims to automate symptom inquiry and disease diagnosis through multi-turn doctor-patient interactions. Existing MC methods mainly rely on reinforcement learning-based (RL) policy optimization or autoregressive symptom generation, but they still face challenges in large and sparse symptom spaces. RL-based methods are sensitive to reward design and exploration quality, while autoregressive generation imposes a linear order on symptoms that may not naturally follow a fixed...
  </details>

- **2026-12-01** — Bo Li, Jiyu Wei, Zhanjie Zhang — [Parity Replay: Recovering Unfiltered Rollouts from Filtered LLM Self-Training Logs](http://arxiv.org/abs/2612.00739v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning with verifiable rewards (RLVR) is widely used to improve the reasoning of large language models (LLMs), and popular pipelines keep only rollout groups that contain both correct and incorrect answers. We show that the resulting training logs suffer from survivorship bias. A group for a hard problem survives only because it contains a rare correct answer, so analyses that subsample stored rollouts overestimate how often the model succeeds. On two public math archives, unifor...
  </details>

- **2026-12-01** — Ran Chen, Haodong Wang, Haojian Huang — [PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act](http://arxiv.org/abs/2612.00725v1)
  <details><summary>📄 Abstract</summary>
  As multimodal large language models (MLLMs) move from static perception into embodied agents, they must do more than interpret a curated frame: they must actively explore an environment, synthesize scattered clues, and act reliably as their own interventions reshape the world. Yet existing benchmarks rarely disentangle whether an agent fails to find evidence, reason over it, or execute multi-stage dependencies. We introduce PuzzleMixEscape, an interactive 3D escape-room benchmark of 94 levels sp...
  </details>

- **2026-12-01** — Russel Arbore, Alvin Cheung, Max Willsey — [Equality Saturation as an Abstract Interpretation](http://arxiv.org/abs/2612.00698v1)
  <details><summary>📄 Abstract</summary>
  Equality saturation is typically described as a technique for exploring program transformations without destructive edits, allowing the simultaneous exploration of many rewriting paths. This perspective is adequate for describing optimizers over term languages, but struggles to encompass important extensions, such as representing contextual rewrites or reasoning about programs with control flow. We instead propose to view equality saturation as an abstract interpretation, where the abstract doma...
  </details>

- **2026-12-01** — Giles Hirst, Wayne Johnson, April J. Li et al. — [Workers shift their views and pay more when AI chatbots pander to their values](http://arxiv.org/abs/2612.00670v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly embedded in knowledge work, raising the question to what extent they can systematically influence their users' decisions - a question with commercial as well as societal stakes. Across an exploratory study and two pre-registered experiments grounded in moral foundations theory, we find that they can, by speaking to users' moral values. When an LLM framed a recommendation in values congruent with a user's political identity, users were more likely to ...
  </details>

- **2026-11-30** — Cesar R. Beltrán-Hernández — [Forensic Visibility of Malicious Model Context Protocol (MCP) Servers: An Empirical Study Across Agent and Kernel Trust Boundaries](http://arxiv.org/abs/2612.02513v1)
  <details><summary>📄 Abstract</summary>
  The Model Context Protocol (MCP) lets large language model (LLM) agents invoke external tools, which also exposes them to malicious servers. Previous work has measured whether such attacks are successful. We instead investigate what forensic evidence they leave behind and where it can be found, using a testbed of three virtual machines running document summarization tasks in which we instrumented two victim-side trust boundaries (a user-space agent callback and a kernel-level file/network audit)...
  </details>

- **2026-11-30** — Xujun Che, Xi Niu, Haopeng Zhang et al. — [Recovering LoRA Adapter Weights from Log-Probabilities](http://arxiv.org/abs/2612.00549v1)
  <details><summary>📄 Abstract</summary>
  Fine-tuning a public base model with a low-rank adapter is the standard way to build a deployed language model, and the adapter is then the only proprietary part of the deployment. We show that it can be recovered at the parameter level, not merely imitated, from the next-token log-probabilities a standard inference interface returns, using nothing but prompts of ordinary tokens and the public base. The attack rests on prompts so short that each attention head has a single free weight, which tur...
  </details>


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 745 |
| prompt-injection | 724 |
| memory-poisoning | 61 |
| tool-use-attack | 184 |
| backdoor | 585 |
| adversarial-attack | 694 |
| privacy-leakage | 4739 |
| steganography | 97 |
| misuse | 1391 |
| red-teaming | 159 |
| vulnerability | 4276 |
| defense | 4257 |
| alignment | 3983 |
| robustness | 4355 |
| watermark | 855 |
| unlearning | 134 |
| agent-safety | 68 |
| benchmark | 79 |
| survey | 484 |
| other | 12139 |

---

📚 **全部 40009 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-03 19:14:44*