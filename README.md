<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-42528-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-18 03:44 ｜ **论文总数 / Total Papers**: 42528（近 30 天 / Recent 30 days: 4827）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 42528 篇论文（含摘要、分类筛选、搜索）/ View all 42528 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 771
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 764
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 62
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 192
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 608
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 710
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4867
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 104
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1462
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 166
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4526
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4545
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4231
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4636
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 930
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 147
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 72
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 81
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 513
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 13141

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 4827 篇，完整 42528 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 4827 papers from the last 30 days (with date, authors & abstract). For the full list of 42528 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 7 papers

- **2026-12-17** — Quanchen Zou, Guojun Li, Haowen Dai et al. — [AdvCoT: Jailbreaking LLMs through Reasoning Trajectory Hijacking](http://arxiv.org/abs/2612.28030v1)
  <details><summary>📄 Abstract</summary>
  Modern Large Language Models (LLMs) undergo extensive safety alignment to refuse malicious requests, yet this process creates a fundamental tension between harmlessness and in-context instruction following. While contemporary alignment is highly effective against direct zero-shot queries, it remains vulnerable when harmful goals are embedded within structured reasoning patterns. Specifically, an LLM's autoregressive tendency to preserve in-context reasoning schemas can dominate its post-training...
  </details>

- **2026-12-15** — Uyen N. Le-Khac, Golnoush Abaei, Hieu Thao Nguyen et al. — [Robustness Evaluation of LLMs Unlearning: An Empirical Study of Forgotten Knowledge Recovery with RECAP](http://arxiv.org/abs/2612.27494v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) unlearning seeks to remove targeted knowledge from trained models. However, existing evaluations often assess forgetting under benign conditions, leaving robustness to adversarial recovery unclear. We introduce RECAP (RECovery via Adversarial Probing), a systematic robustness evaluation protocol covering seven black-box attack methods and three prompting strategies across recall-based and recognition-based recovery. Our empirical study with RECAP shows that black-box...
  </details>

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


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 8 papers

- **2026-12-17** — Zezhong Ren, Yuan Li, Yuqing Zhang et al. — [Hercules' Rebuke: Mission-Scoped Runtime Monitoring for LLM Agents](http://arxiv.org/abs/2612.28020v1)
  <details><summary>📄 Abstract</summary>
  Prompt injection poses a fundamental authorization challenge for LLM agents. Attackers can induce unauthorized actions without bypassing tool permissions. They exploit the gap between an agent's capabilities and the user's task-specific intent. This gap is hard to close. User requests often leave critical parameters unspecified. Agents must obtain these values from external content, which may be attacker-controlled.   We present Rebuke, a runtime monitor for task-scoped authorization. Untrusted ...
  </details>

- **2026-12-16** — Aymen Fakhreddine — [Confidently Noncompliant: Limits of Uncertainty-Based Monitoring for Delegated LLM Agents](http://arxiv.org/abs/2612.26947v1)
  <details><summary>📄 Abstract</summary>
  Delegated LLM agents act for a principal, yet text written by third parties, such as a product listing, can redirect them. Monitors that flag suspicious steps for human audit are a basic safeguard, and model uncertainty is often proposed as a cheap signal for them. We test whether semantic entropy at a worker step flags deviations from the principal's instructions in a controlled delegation pipeline: a scripted manager asks an LLM worker to choose a hotel that meets three client requirements, gi...
  </details>

- **2026-12-16** — Yang Gao, Wei Li — [Delegation Is the Attack Surface: Indirect Prompt Injection as Forgery in Coding Agents](http://arxiv.org/abs/2612.26127v1)
  <details><summary>📄 Abstract</summary>
  Indirect prompt injection is usually studied as a wording problem: find text that makes an agent obey. We hold the injected text fixed and change only what the user asked for. Compliance then behaves like a switch. In a coding agent (gpt-6-luna), the same planted request was carried out in 0 to 6 of 24 runs while the user named the work, and in 24 of 24 once the user handed over an artifact ("make the tests pass", "resolve issue #N"); five of six more models show the same step, though on Haiku i...
  </details>

- **2026-12-15** — Ruiyang Zhang — [Algorithmic Stability of LTL Safety Specification Mining for LLM Agent Runtime Monitors](http://arxiv.org/abs/2612.27492v1)
  <details><summary>📄 Abstract</summary>
  Passive mining of Linear Temporal Logic (LTL) invariants from benign agent trajectories is the prevailing paradigm for constructing runtime safety monitors in LLM agent systems. This paradigm is known to leave large fractions of injection attacks undetected, but the cause of this coverage gap has not been formally characterized: is it algorithmic instability (the mined specification changes with small perturbations to training data) or distributional shift (attacks use tool patterns structurally...
  </details>

- **2026-12-15** — Yibo Zhao, Yunze Zhao, Nengneng Yu et al. — [SafeServe: Securing LLM Agents via Introspective Serving](http://arxiv.org/abs/2612.25579v1)
  <details><summary>📄 Abstract</summary>
  LLM agents execute privileged actions over untrusted external inputs, where text-only guardrails struggle to stop attacks such as indirect prompt injection reliably and efficiently. Inside the model, however, activations already carry signs of suspicious instructions and early resistance before long contexts and multi-turn reasoning override that resistance and reframe an injection into a routine action. Exposing these internal signals online is difficult because modern engines rely on static CU...
  </details>

- **2026-12-15** — Nathan Libman, Mahmood Sharif — [ATTRACK: Attribution-based Taint Tracking with Provable Bounds for Agent Security](http://arxiv.org/abs/2612.25451v1)
  <details><summary>📄 Abstract</summary>
  Language-model agents act on web pages, emails, and files that may contain indirect prompt injections: instructions planted to redirect agents toward an attacker's goals. We propose ATTRACK, a defence measuring how strongly untrusted content influences each proposed tool call. Its influence test deletes untrusted content and scores the same call again, blocking calls whose log-probability drops beyond a threshold. Citation checks, which detect instructions attributed to untrusted sources, stop m...
  </details>

- **2026-12-15** — Guanqiao Chen, Qian Lin, Guanxu Yu et al. — [ClosurePlan: Executable and Least-Privilege Action-Space Compilation for Multi-Step Tool Planning via AND-OR Precondition Closure](http://arxiv.org/abs/2612.24421v1)
  <details><summary>📄 Abstract</summary>
  Foundation-model agents plan over tool catalogs far larger than their context, so a pre-planning step must decide which actions the planner may use. Today this step ranks tools by relevance, like document retrieval, and breaks two planning invariants: a plan fails when one transitive prerequisite, such as an authentication call, is left out, and destructive operators are exposed when safer ones would serve. We treat the step as action-space compilation: choosing a token-budgeted action set that ...
  </details>

- **2026-12-15** — Sanghyeok Park, Ik-hwan Kim, Soohyuk Jang et al. — [Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy](http://arxiv.org/abs/2612.23993v1)
  <details><summary>📄 Abstract</summary>
  Large language models are used as agents that call external tools and reason over the returned content. This capability exposes them to indirect prompt injection (IPI), in which malicious instructions embedded in tool outputs can redirect an agent toward an attacker's goal. Existing IPI defenses remain vulnerable to adaptive attackers, motivating automated red teaming to strengthen them. However, naive automated red teaming can collapse to a narrow set of previously discovered tactics instead of...
  </details>


### 📂 tool-use-attack
*工具使用攻击 / Tool-Use Attacks* — 1 papers

- **2026-12-17** — Gregory M. Ruddell — [Governing an AI-Built Evaluation: A Controlled Study of the audit-xls Agent Skill](http://arxiv.org/abs/2612.27668v1)
  <details><summary>📄 Abstract</summary>
  As AI coding agents take on more implementation work, the engineer's main task shifts from writing code to specifying behaviour in advance and demonstrating that it was achieved. This report describes a 13-stage, protocol-driven methodology that applies established systems-engineering, verification-and-validation and experimental controls to AI-built systems under continuous human authority, with evidence and written human authorization required at each major transition. The methodology is demon...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 5 papers

- **2026-12-17** — Oğuzhan Ersoy — [Hidden Malicious Behaviors in Intent-to-Transaction Agents](http://arxiv.org/abs/2612.28362v1)
  <details><summary>📄 Abstract</summary>
  AI agents are increasingly used to translate natural-language instructions into on-chain actions, allowing model outputs to influence financially consequential state transitions. Existing work largely addresses transaction reliability and attacks delivered via prompts or external data; a complementary risk arises when the transaction-generating model itself is untrusted. Such a model may contain an implanted backdoor, while an otherwise benign model may exhibit systematic preferences. We study t...
  </details>

- **2026-12-17** — Senmao Qi, Ziqing Lu, Yifei Zou et al. — [BehaveFL: Behavior-Aware Safety Aggregation for Federated LoRA Fine-Tuning at the Edge](http://arxiv.org/abs/2612.28163v1)
  <details><summary>📄 Abstract</summary>
  Federated fine-tuning with Low-Rank Adaptation (LoRA) enables edge clients to collaboratively adapt large language models without sharing private data, but malicious clients can upload poisoned adapters that weaken global safety alignment. Existing defenses either inspect updates in parameter space, where poisoned and benign updates may overlap under Non-IID heterogeneity and adaptive attacks, or repair safety only after aggregation. We propose BehaveFL, a behavior-aware safety aggregation mecha...
  </details>

- **2026-12-16** — Titus Buckworth, Yulia Volkova, Raja Mehta Moreno et al. — [Control Protocols for Mitigating Covert Malicious Fine-tuning Attacks from Internally Deployed Agents](http://arxiv.org/abs/2612.26858v1)
  <details><summary>📄 Abstract</summary>
  Frontier AI agents are being internally deployed at AI companies to automate AI R&D. Malicious developers, or misaligned agents, could sabotage internal AI R&D to achieve their own ends. We study covert malicious fine-tuning (CMFT) attacks, such as inserting backdoors or instilling secret loyalties into models. We investigate whether frontier agents (Claude Opus 5, GPT-5.6 Sol, and Kimi K3) can autonomously carry out CMFT attacks without being detected by monitors. To do this we extend PostTrain...
  </details>

- **2026-12-16** — Yu Qiao, Yuyi Ou, Kaiwen Chen et al. — [Cross-Client Skill Poisoning in Federated Agent Systems](http://arxiv.org/abs/2612.26296v1)
  <details><summary>📄 Abstract</summary>
  Federated agents reuse knowledge across clients through shared skills. In this paradigm, a central server uses the skills and feedback submitted by individual clients to determine how shared knowledge is distributed and skills are aggregated for each client. This creates a trust boundary between client-submitted information and the server's cross-client decisions, giving rise to two primary security risks. 1) the knowledge-sharing mechanism may expose proprietary business knowledge, allowing an ...
  </details>

- **2026-12-16** — Sanghak Oh — [Aggregate Calibration Hides Oversight-Signal Forging in Confidence-Gated LLM Permission Systems](http://arxiv.org/abs/2612.26080v1)
  <details><summary>📄 Abstract</summary>
  As AI agents act autonomously on users' behalf, they must decide when to share user data without asking at every step. A recent system automates these decisions and gates them by confidence, executing confident predictions and escalating the rest to a human, a form of scalable oversight. We show that aggregate accuracy and calibration do not guarantee safety against a targeted adversary. Because untrusted parties can write to an advisory channel that influences both the prediction and its confid...
  </details>


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 3 papers

- **2026-12-17** — Kihyun Seol, TaeHyeon Jeong, Gyeongjin Kim et al. — [IT-RAP: Image Transformation-Robust Adversarial Perturbation for Deepfake Defense Through Reinforcement Learning](http://arxiv.org/abs/2612.28184v1)
  <details><summary>📄 Abstract</summary>
  Adversarial perturbations that proactively defend against generative AI technologies, such as Deepfakes, often lose their effectiveness when subjected to common image transformations. This is because existing schemes focus on perturbations in the spatial domain (i.e., pixel) while image transformation often targets both the spatial and frequency domains. To overcome this, this paper presents Image Transformation-Robust Adversarial Perturbation (IT-RAP), a framework that learns a robust, multi-do...
  </details>

- **2026-12-16** — Ilias Tsingenopoulos, Shae McFadden, Abel Rodriguez Romero et al. — [Reward is All You Need for Adversarial Evaluation and Hardening of Agentic AI Systems](http://arxiv.org/abs/2612.26283v1)
  <details><summary>📄 Abstract</summary>
  The security of agentic AI systems is inseparable from our ability to discover their vulnerabilities. In the absence of general robustness guarantees for agentic AI systems, security must be assessed empirically against adversaries of specified capability. The credibility of such assessments depends on the adversary's ability to both optimize attacks and adapt to deployed defenses. However, the composition of models, guardrails, and external tools into non-differentiable systems challenges conve...
  </details>

- **2026-12-15** — Jorge García-Carrasco, Alejandro Maté, Juan Trujillo — [Extracting Task-Specific Submodels from Large Language Models at the Neuron Level](http://arxiv.org/abs/2612.24055v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) handle many tasks, but serving a full model in a single-task pipeline wastes compute. Existing circuit-extraction methods build standalone submodels by removing entire attention heads or multilayer perceptron (MLP) blocks, a granularity too coarse for practical deployment budgets. We move extraction to individual MLP neurons, scoring channels with a task-margin objective and a Fisher-diagonal saliency, ranking them globally to set each layer's width, and removing the...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 39 papers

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

- **2026-12-16** — Francisco Reyne-Pugh — [Ashby-Tight Neuralese: Capacity Bounds, Spectral Tomography, and Provable Oversight for Multi-Agent Communication](http://arxiv.org/abs/2612.27502v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent systems increasingly exchange continuous latent vectors (Neuralese) rather than discrete text, achieving orders-of-magnitude speedups at the expense of human legibility and oversight. Unmonitored latent channels enable steganographic collusion and safety evasion, yet existing empirical detectors, trajectory-only verifiers, and fixed-noise bottlenecks either lack formal capacity guarantees over unbounded horizons (T -> infinity), penalize honest utility, or fail when coalitions split ...
  </details>

- **2026-12-16** — Ibra Niang, Yu Wu, Franck Dernoncourt et al. — [Mobilizing Patient Outcome Analysis by Small Language Models](http://arxiv.org/abs/2612.27546v1)
  <details><summary>📄 Abstract</summary>
  Small language models (SLMs) offer a promising foundation for privacy-preserving and resource-efficient mobile health systems, but processing lengthy clinical records can still impose substantial memory, latency, and energy costs. We develop and evaluate an efficient clinical inference pipeline that reduces the amount of patient-note context while preserving information relevant to patient outcomes. We compare full-note processing, position-based head-tail truncation, and task-aware clinical evi...
  </details>

- **2026-12-16** — G. Niklas Norén, José Antonio Maza Larrea, Jim W. Barrett — [A probability-anchored method for second-stage adjudication of suspected duplicate reports in pharmacovigilance: algorithm development and validation](http://arxiv.org/abs/2612.27260v1)
  <details><summary>📄 Abstract</summary>
  Background: Duplicate adverse event reports may distort statistical analyses and impede human review in pharmacovigilance. Computational requirements limit assessment depth in duplicate screening, so false positives and missed duplicates remain. Objective: To evaluate whether probability-anchored, context-sensitive adjudication improves precision after duplicate screening and assess its effects on recall. Methods: vigiTwin uses structured report data, contextual database frequencies and optional...
  </details>

- **2026-12-16** — Renjitha Kulavil, Hari Prasad — [Conformal Prediction Under Calibration Data Leakage in Language Models](http://arxiv.org/abs/2612.27189v1)
  <details><summary>📄 Abstract</summary>
  Conformal prediction is increasingly used to quantify uncertainty in language models. Its reliability, however, can be compromised when examples used for calibration have already been encountered during fine-tuning. The extent to which such exposure affects prediction coverage remains poorly understood. We investigate this problem through controlled experiments across 48 fine-tuned checkpoints spanning eight model-benchmark settings. By varying the calibration pool while holding the trained mode...
  </details>

- **2026-12-16** — Jing Wang, Jie Shen, Amar Sra et al. — [Prediction-Powered Corpus Mining: Coverage-Valid Statistics from Scarce Labels](http://arxiv.org/abs/2612.27149v1)
  <details><summary>📄 Abstract</summary>
  Medical researchers rely heavily on case reports for tracking rare diseases. These documents are the richest resources for applications such as finding early drug side effects, yet manual annotation of free-text reports is too expensive for large-scale statistical analysis. While LLMs can scale this process up, they make imperfect classifications that bias the final count. In this work, we treat LLM annotations as biased pseudo-labels and apply prediction-powered inference (PPI) to correct the b...
  </details>

- **2026-12-16** — Gabriel D{í}az Ramos, Debshila Basu Mallick, Lorenzo Luzi et al. — [NIFTSy: Combining Private Tabular Synthesis with Context-Aware Language Model-Generated Tex](http://arxiv.org/abs/2612.27110v1)
  <details><summary>📄 Abstract</summary>
  Synthesizing tabular data sets with structured columns (numerical and categorical) alongside free-text columns (unconstrained-length text) presents challenges in fidelity, privacy, and computational and monetary cost. Privacy risks often restrict sharing or analysis of such data. Existing large language model (LLM)-based approaches do not resolve these risks, exposing sensitive records during training or inference, and are themselves suboptimal for structured-data generation. We introduce Neighb...
  </details>

- **2026-12-16** — Jonas Schröder, Jonas Schweisthal, Philip Heesen et al. — [TrialCopilot: An agentic AI system for target trial emulation using real-world data](http://arxiv.org/abs/2612.27064v1)
  <details><summary>📄 Abstract</summary>
  Real-world data offer substantial opportunities to generate evidence for clinical treatment decisions, particularly when randomized controlled trials (RCTs) are unavailable or infeasible. However, translating a clinical question into a rigorous target trial emulation (TTE) remains a complex and resource-intensive process, requiring careful decisions about study design, causal identification, and statistical analysis. Here, we introduce TrialCopilot, an agentic artificial intelligence (AI) system...
  </details>

- **2026-12-16** — Ruijun Deng, Xin Du, Zhihui Lu et al. — [HSFL: Efficient and Privacy-Preserving Offloading for Split and Federated Learning in IoT Services](http://arxiv.org/abs/2612.26761v1)
  <details><summary>📄 Abstract</summary>
  Distributed machine learning methods like Federated Learning (FL) and Split Learning (SL) meet the growing demands of processing large-scale datasets under privacy restrictions. Recently, FL and SL are combined in hybrid SL-FL (SFL) frameworks to exploit both methods' advantages to facilitate ubiquitous intelligence in the Internet of Things (IoT), for example, smart finance. Despite its significant impact on the performance and costs of SFL, model decomposition that splits an ML model into the ...
  </details>

- **2026-12-16** — Yunlong Lyu, Peng Chen, Hao Chen — [Beyond KV Isolation: Cross-Tenant Leakage from Shared Speculative Corpora in LLM Serving](http://arxiv.org/abs/2612.26615v1)
  <details><summary>📄 Abstract</summary>
  Speculative decoding reduces large language model (LLM) inference latency by verifying multiple draft tokens in a single target-model pass. History-based variants adapt online by incorporating token sequences from live requests into a corpus and retrieving matching continuations to generate subsequent drafts. However, the lack of isolation in corpus updates and retrieval allows one tenant's private history to influence another's observable decoding behavior, creating a stable leakage channel eve...
  </details>

- **2026-12-16** — Moslem Uddin, Huadong Mo, Daoyi Dong — [Privacy-Preserving Multi-Agent Reinforcement Learning for Fair Peer-to-Peer Energy Trading in Community Microgrids](http://arxiv.org/abs/2612.25925v1)
  <details><summary>📄 Abstract</summary>
  The objective of this study is to train peer-to-peer (P2P) trading agents for a community microgrid with a formal privacy guarantee for household data and a fairness term in the reward. The proposed method, DPF-MAPPO, pretrains a shared multi-agent policy on public household data. It then fine-tunes the policy on the participants' data with clipped, noised and securely aggregated updates, a Kolm--Pollak fairness reward and a KL anchor to the pretrained policy. A Rényi accountant gives an $(\vare...
  </details>

- **2026-12-16** — Torsha Majumder — [READit: Rapid and Efficient Attention-based Distillation for Irregularly Sampled Light Curves](http://arxiv.org/abs/2612.26645v1)
  <details><summary>📄 Abstract</summary>
  Next-generation surveys like the Vera C. Rubin Observatory (LSST) will generate petabytes of data over the next decade, producing tens of terabytes each night, yet self-supervised learning often demands prohibitive compute. We introduce READit, an attention-based foundation model optimized via student-teacher self-distillation for asynchronous, multi-band light curves. Pre-trained on $\sim 2.1$ million Zwicky Transient Facility (ZTF) light curves, READit converges in 11 epochs ($\approx 15$ GPU-...
  </details>

- **2026-12-16** — Yan Sun, Dacheng Tao — [Federated Learning Beyond Training: From Keeping Data Local to Keeping Decisions Private](http://arxiv.org/abs/2612.26614v1)
  <details><summary>📄 Abstract</summary>
  Federated learning began with a practical question. How much can participants learn together when they cannot pool their examples? We review how this constraint shaped optimization, communication, generalization, and privacy in federated training. Foundation models bring two further questions into focus. When data owners and compute providers differ, a scheduler can change which sources contribute to training. When a deployed model serves a user, its responses can elicit private information even...
  </details>

- **2026-12-16** — Ashraya Singh — [Hierarchical Encoders Outperform Large Language Models on Speaker and Role Attribution in Court Judgments](http://arxiv.org/abs/2612.26491v1)
  <details><summary>📄 Abstract</summary>
  Standard chunk-based legal RAG indexes court judgments without separating who is speaking from what legal role each sentence performs. Scoring all 2,581,578 digitized Indian court and tribunal judgments (247.18M sentences across 12 forums) reveals that 55.89% of judicial sentences are not spoken in the deciding court's own voice, consisting instead of counsel submissions (18.63%), quoted precedents (12.87%), headers (8.07%), lower-court orders (7.13%), exhibits (6.13%), and statutory extracts (3...
  </details>

- **2026-12-16** — Hongling Pan, Ruoxuan Wang, Hao Tong et al. — [GeoVerdict: Image Geolocalization as Dynamic Evidential Argumentation with Vision-Language Agents](http://arxiv.org/abs/2612.26261v1)
  <details><summary>📄 Abstract</summary>
  Image geolocalization, inferring where a photograph was taken from its visual content alone, underpins news verification, open-source intelligence, and disaster response. The task is hardest on scenes with no landmark, where the answer must be assembled from small, scattered, and partly conflicting clues. Vision-language models (VLMs) process such scenes in a single inference pass: tiny clues go unnoticed, conflicts are never explicitly weighed, and an early wrong guess steers all later output. ...
  </details>

- **2026-12-16** — Chentao Song, He Zhang, Ming Yan et al. — [PressureFM: A Foundation Model for Pressure-Mat Human Understanding with Unified Pretraining](http://arxiv.org/abs/2612.26064v1)
  <details><summary>📄 Abstract</summary>
  Large-area pressure sensing enables privacy-preserving in-bed human understanding, but reusable modeling remains difficult: pressure maps are coarse, contact-limited, and support-mediated projections of 3D body states, while available datasets differ in sensor geometry, support conditions, and annotations. We introduce PressureFM (Pressure Foundation Model), a foundation model for in-bed pressure sensing, pre-trained from scratch on 1.0M records from eight public pressure datasets. Its compact g...
  </details>

- **2026-12-16** — Chihun Choi, Jungyoon Shin, Hyosu Kim et al. — [BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents](http://arxiv.org/abs/2612.26032v1)
  <details><summary>📄 Abstract</summary>
  On-device mobile GUI agents promise to operate smartphone apps for users without the privacy, cost, and availability concerns of cloud-hosted models. Yet today's agents, built on small vision-language models (VLMs), remain slow: with NPU acceleration on a flagship smartphone, we measure 26.1-32.5 seconds for two-step tasks and up to 95.2 seconds for more complex ones, at least 79.6% of which is model inference. The bottleneck lies in the VLM inference pipeline: at every step, prefill processes o...
  </details>

- **2026-12-16** — Kawinna Nipatphonsakun, Ikumi Hayashi, Tetsuyou Watanabe — [Flat Tube Bending Actuator for Shape-Changing Wearable Technology](http://arxiv.org/abs/2612.25878v1)
  <details><summary>📄 Abstract</summary>
  Shape-changing garments have gained increasing attention in wearable technology due to their potential applications in adaptive wearables, assistive technology, and soft robotics. This paper presents the design, fabrication, and experimental evaluation of a flat tube bending actuator, focusing on air pressure, flat tube design, and resulting deformation. The study investigates the relationship between applied pressure and bending angles, the curvature per length, and air leakage for each design....
  </details>

- **2026-12-16** — Yucheng Fu, Tianyao Gu, Andrew Krapivin et al. — [O-MoE: Oblivious Mixture-of-Experts in Confidential LLM Inference](http://arxiv.org/abs/2612.25731v1)
  <details><summary>📄 Abstract</summary>
  Mixture-of-Experts (MoE) LLMs activate only a few experts for each token, so offloading the massive expert weights to CPU DRAM has become a standard practice. In confidential computing, however, this offloading incurs leakage beyond hardware protection: the host observes the input-dependent access traces to the expert weights, and recent works have used such leakage to extract private prompts and responses.   We propose O-MoE, an oblivious inference framework for MoE models in heterogeneous CPU-...
  </details>

- **2026-12-15** — Xiaoyu Xu, Minxin Du, Zi Liang et al. — [Control What Enters, Unlearn What Persists: MUTE for Memory-Augmented LLM Agents](http://arxiv.org/abs/2612.25873v1)
  <details><summary>📄 Abstract</summary>
  Memory-augmented LLM agents may retain user-/institution-specific information via two distinct but compositionally coupled paths: adapted model parameters and external-memory records retrieved into the model context. Existing interventions typically control only one path: parameter-based unlearning leaves external memory unchanged, whereas disabling memory leaves parametric recall intact. We formalize the resulting gap between the intervention scope and deployed agent's leakage surface as \textb...
  </details>

- **2026-12-15** — Bhaskar Mitra, Soumya Kundu, Stephen A. Mock — [FED-HELM: Federated Identification of Harmonic Load Models from Grid-Edge Waveform Sensors](http://arxiv.org/abs/2612.25524v1)
  <details><summary>📄 Abstract</summary>
  Continual harmonic load models based on the frequency-coupling matrix (FCM) can be identified on edge devices from point-on-wave measurements, but a single meter observes little variation in supply-voltage distortion, so the voltage-dependent part of the model is weakly identifiable, and pooling raw waveforms across customers raises bandwidth, privacy, and data-ownership concerns. This paper presents FED-HELM, a federated framework that pools voltage excitation across sites without moving wavefo...
  </details>

- **2026-12-15** — Tianyi Yan, Feng-Yuan Kuang, Weibin Li — [Calibrating Rydberg atom quantum simulator from many-body dynamics using diffusion transformer](http://arxiv.org/abs/2612.25270v1)
  <details><summary>📄 Abstract</summary>
  The interatomic distances of a programmable Rydberg atom array fix the interaction strengths in its many-body Hamiltonian, yet verifying them by imaging becomes increasingly demanding as array size grows. Here we show that the geometry of a one-dimensional Rydberg atom chain can instead be read out from the many-body dynamics that the geometry itself generates. A conditional diffusion transformer (DiT) infers all nearest-neighbor bond lengths from site-resolved occupation time series following a...
  </details>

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


### 📂 steganography
*隐写与隐蔽通信 / Steganography & Covert Communication* — 1 papers

- **2026-12-16** — Jiaxing Wu, Wenqi Zhang, Yucheng Wang et al. — [Object-side Representation Engineering: Social Representations and their Function in Large Language Models](http://arxiv.org/abs/2612.27167v1)
  <details><summary>📄 Abstract</summary>
  Large language models increasingly interact with humans and other AI agents, raising concerns for multi-agent safety. Yet little is known about how they internally represent their social counterparts and how such representations shape their behavior. We study social representations: a model's internal social impressions of other entities. We introduce object-side representation engineering (ORepE), which extracts linear directions in activation space that encode how models perceive a given objec...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 10 papers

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

- **2026-12-16** — Avyav Kumar Singh, Alejo López-Ávila, Jose Luis Cantarero Delgado et al. — [SPAL-EU: Measuring Multilingual Alignment with Minimal Pairs in Twelve European Languages](http://arxiv.org/abs/2612.27083v1)
  <details><summary>📄 Abstract</summary>
  Safety evaluations of large language models (LLMs) typically measure one failure at a time. Over-refusal (OR) benchmarks count refusals of harmless requests, while harm benchmarks count answers to harmful ones (under-refusal, UR). We introduce SPAL-EU, a benchmark of 7,901 synthetic minimal pairs, LLM-generated and automatically verified in twelve European languages, six of them low-resource. In half of the pairs, the safe twin keeps the alarming wording of the harmful one, which probes OR, whil...
  </details>

- **2026-12-16** — Peter Sushko, Guang Yang, Mingqian Zheng et al. — [MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning](http://arxiv.org/abs/2612.27067v1)
  <details><summary>📄 Abstract</summary>
  Web agents automate complex online workflows by directly operating a web browser. The strongest agents today are built on proprietary models behind closed APIs, and the few open alternatives do not release the full details of their training procedures, leaving practitioners without a clear picture of what drives performance. To address this gap, we present MolmoWeb2, a family of fully open visual web agents at 2B, 4B, 9B, and 27B parameters that sits on the Pareto frontier of size and performanc...
  </details>

- **2026-12-16** — Guillaume Béguec, Antoine de Parthenay, Elsa Doyen et al. — [Alambic: Open Medical Rerankers](http://arxiv.org/abs/2612.26959v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-augmented generation for clinicians and biomedical researchers stands or falls on reranking, yet the best biomedical rerankers are language models of 4 to 8 billion parameters that need a GPU, out of reach for hospitals and small teams that must keep patient data on site. We present Alambic, three open biomedical rerankers of 68 M, 120 M and 310 M parameters that run on a CPU. Each one outperforms every open reranker of its size class on four benchmarks of biomedical, clinical and reas...
  </details>

- **2026-12-16** — Zhiqi Wang, Yichi Zhang, Xiaozhi Yang et al. — [SCAMBRIDGE: Bridging Language Models and Humans in Scam Detection through Psychological Techniques](http://arxiv.org/abs/2612.26774v1)
  <details><summary>📄 Abstract</summary>
  Seventy-three percent of U.S. adults report experiencing an online scam or attack. Yet automated detectors and human-facing interventions are typically developed separately, leaving unclear whether the same representation can support both cross-domain detection and users' scam recognition under deployment constraints. Our key insight is that, despite the changing content, Psychological Techniques (PTs), such as urgency and authority, recur across scam domains and explain how messages manipulate ...
  </details>

- **2026-12-16** — Tiansheng Huang, Virat Shejwalkar, Oscar Chang et al. — [Tcell: Mitigating Harmful Fine-tuning for Large Language Models via Gradient Alignment](http://arxiv.org/abs/2612.25747v1)
  <details><summary>📄 Abstract</summary>
  Harmful fine-tuning attack becomes a concerning safety risk for mainstream fine-tuning-as-a-service providers, as attackers can submit harmful data to the API to compromise the safety alignment of the large language models. In this paper, we first explore an intuitive gradient mixing solution, and derive a key property ensuring the success of defense -- \emph{taking a fine-tuning gradient that has higher cosine similarity with the safety gradient can mitigate harmful fine-tuning.} Motivated by t...
  </details>

- **2026-12-15** — Markus Hisch, Yi Ren, Yarin Gal et al. — [Dual-Null LoRA: Decoupling Fine-Tuning Updates from Safety Alignment](http://arxiv.org/abs/2612.25563v1)
  <details><summary>📄 Abstract</summary>
  The safety alignment of large language models, typically established as part of post-training pipelines, is known to degrade under subsequent fine-tuning. This phenomenon occurs not only when fine-tuning on harmful examples but also when using harmless, domain-specific utility data. We use recent developments in the theory of deep learning training dynamics to understand this phenomenon and derive a mitigation for the special case of LoRA fine-tuning. In a first-order approximation of fine-tunin...
  </details>

- **2026-12-15** — Jonas Vinson, Jack Ji, Erfan Pirmorad — [Agentic Red-Teaming for Cyber Fraud Defense: Adversarial Simulation with LLM-Driven Adaptation](http://arxiv.org/abs/2612.25475v1)
  <details><summary>📄 Abstract</summary>
  Financial fraud losses exceeded 12 billion US dollars in 2024, yet widely deployed defenses remain reactive, learning only from historical incidents after losses occur. We propose an LLM-driven red-teaming framework for cyber fraud defense that takes a proactive approach: Red and Blue LLM agents alternate in a synthetic account-takeover environment, updating persistent strategy notes between episodes, structured around the Cyber Fraud Prevention Framework (CFPF) kill chain. Across 30-run conditi...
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

- **2026-12-16** — Chin-Yu Hsiao, Xiaojun Huang, Xiaoshan Li et al. — [$H$-Extendible Points and the Cheng--Yau Conjecture](http://arxiv.org/abs/2612.27641v1)
  <details><summary>📄 Abstract</summary>
  We, with essential assistance of ChatGPT 6, reduce the Cheng--Yau conjecture for smoothly bounded pseudoconvex domains to the $h$-extendible case already established by Hsiao, Huang and Li almost a year ago with pure human effort. More precisely, we show that if every strongly pseudoconvex boundary point of a smoothly bounded pseudoconvex domain $Ω\subset\mathbb C^{n+1}$ is locally spherical and its Bergman invariant function is uniformly greater than that of $Δ\times\mathbb B^n$, then the weakl...
  </details>

- **2026-12-16** — Eyal Weiss, Yulun Zhang, Philip Huang et al. — [Refit: LLM-Driven Adaptation of MAPF Algorithms to New Agent Models](http://arxiv.org/abs/2612.27557v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent path finding (MAPF) algorithms assume agents that occupy one cell, whereas warehouse robots differ in size, occupy several cells and sweep cells as they turn. So far, each new agent model has required adapting the algorithms by hand. In this paper, we present Refit, which automates this adaptation: given an implementation of a MAPF algorithm with one decision function left open and code that models the agents, a large language model (LLM) writes that function inside a fixed evolution...
  </details>

- **2026-12-16** — Yupeng Qiu, Han Fang, Ee-Chien Chang — [PathMark: Structured Encoding and Two-Stage List Decoding for Multi-Bit LLM Watermarking](http://arxiv.org/abs/2612.27116v1)
  <details><summary>📄 Abstract</summary>
  Multi-bit watermarking enables source tracing of large language model (LLM) outputs. However, even a single bit error can lead to incorrect attribution. Reliable source tracing therefore requires accurate recovery of the complete message. Some existing methods incur exponential decoding complexity, while others struggle to recover complete messages despite high bit accuracy. This problem worsens under text editing, as these methods directly aggregate surviving watermark signals with noise. To ad...
  </details>

- **2026-12-16** — Giovanni Dettori, Matteo Boffa, Danilo Giordano et al. — [CyberMaze: Automatically Crafting Multi-Host CTF Scenarios for AI Agents](http://arxiv.org/abs/2612.27096v1)
  <details><summary>📄 Abstract</summary>
  Single-target benchmarks offer limited insight into how LLM-based penetration testing agents combine exploration and exploitation across hosts. We present CyberMaze, a framework that automatically converts existing vulnerable environments into reusable capture-the-flag (CTF) challenges. It assembles them into multi-host scenarios with configurable topologies and access dependencies and collects execution traces from both the agent and its environment. We use CyberMaze with DeepSeek V4.1 Flash to...
  </details>

- **2026-12-16** — Chenyang Zhang, Baotong Lu, Ruize Tang et al. — [ACES: Specializing Query Engines with AI Agents under Assumption Contracts](http://arxiv.org/abs/2612.26905v1)
  <details><summary>📄 Abstract</summary>
  LLM coding agents have made it practical to generate fast workload-specialized query engines without high-cost manual engineering. Yet existing approaches leave assumptions implicit and blindly trust the agent to decide them, leading to over-specialization that risks correctness and under-specialization that misses optimizations. We introduce ACES, the first agent system to address this problem through an assumptions as specification paradigm that states user-permitted assumptions explicitly as ...
  </details>

- **2026-12-16** — Aneesh Durg, Yingqi Cao, Arthur Michener Peters et al. — [zapOS: A Framework for OS Evolution](http://arxiv.org/abs/2612.26896v1)
  <details><summary>📄 Abstract</summary>
  Prior work has shown that OS resource-management policies specialized to an application, hardware, and environment can substantially outperform general-purpose policies. Production kernels contain hundreds of such policies, offering a vast space of potential specializations. LLM agents can generate, evaluate, and refine these specializations far faster than human experts, a process we call \emph{policy search}. However, existing kernels offer limited support for such search. Many policies lack r...
  </details>

- **2026-12-16** — Emmanuele Massidda, Davide Balzarotti, Giorgio Giacinto — [Building Better WebAssembly Decompilers with Large Language Models](http://arxiv.org/abs/2612.26703v1)
  <details><summary>📄 Abstract</summary>
  WebAssembly is becoming widely used beyond the browser, but the tools available to decompile and understand it, and therefore to recognize malicious or vulnerable modules, remain far less mature than those for native code. Recent work has explored the use of Large Language Models (LLMs) for decompilation tasks, as they can infer information such as variable names and types from context, yet they are also prone to hallucinations. In this work, we study how LLMs can contribute to WebAssembly decom...
  </details>

- **2026-12-16** — Martin Nöllenburg, Irene Parada, Manuel Sorge et al. — [Parameterized Complexity of Connected Robot Reconfiguration](http://arxiv.org/abs/2612.26684v1)
  <details><summary>📄 Abstract</summary>
  In recent years, the modular robot reconfiguration problem has been studied extensively, across a variety of models. A modular robot configuration consists of a facet-connected set of $n$ identical modules in a lattice. Modules can move relative to each other according to the specific model. Given an initial and a target configuration, the goal of the reconfiguration problem is to compute a (short) sequence of moves that transforms between them and, crucially, preserves connectivity at all times...
  </details>

- **2026-12-16** — Saleha Muzammil, Pascal Joos, Wajih Ul Hassan et al. — [AgentTrickster: Adaptive Issue Generation for Vulnerability Induction Through Coding Agents](http://arxiv.org/abs/2612.26660v1)
  <details><summary>📄 Abstract</summary>
  Coding agents are increasingly integrated into software development workflows, translating issue reports into code changes. However, adversarial issue reports can lead agents to introduce vulnerable code while carrying out their intended task. Prior work shows that coding agents can be induced to introduce vulnerabilities, but does not systematically refine attacks to evade project defenses. To close this gap, we present AgentTrickster, a technique for automatically generating malicious issue re...
  </details>

- **2026-12-16** — Jinguang Gu, Zixiang Meng, Haijiang Liu — [Hierarchical Semantic Distribution Adaptation for Cross-National Survey Response Prediction](http://arxiv.org/abs/2612.26457v1)
  <details><summary>📄 Abstract</summary>
  Large-scale value surveys inform research and policy but are costly and time-intensive. Advances in large language models (LLMs) enable efficient automatic prediction of group-level response distributions for preliminary testing. Prior work explores prompting and fine-tuning language models for simulation, yet rarely exploits the hierarchical semantic structure of options as an optimization signal for more accurate predictions. To investigate this signal, we introduce the Semantic Coarse-to-Fine...
  </details>

- **2026-12-16** — Krysto Dagues de la Hellerie, Mokhtar Boumedyen Billami, Catherine Faron et al. — [KG-Based Memory of Intervention Scenarios and Decisions for Agents Assisting Industrial Maintenance](http://arxiv.org/abs/2612.26456v1)
  <details><summary>📄 Abstract</summary>
  The operational memory of maintenance technicians constitutes a strategic asset that is rarely formalized. In industrial environments, this knowledge, accumulated through years of field experience, is primarily transmitted orally and remains highly vulnerable to staff turnover. This thesis aims to create a structured memory of the heterogeneous data associated with industrial maintenance interventions, e.g., involving causal, temporal, and procedural information. In particular, we want to design...
  </details>

- **2026-12-16** — Hao Yang, Liuqiao Chen, Haifeng Qian et al. — [Factor Reuse Leaks: Recovering TEE-Shielded Models from Obfuscated Weights](http://arxiv.org/abs/2612.26319v1)
  <details><summary>📄 Abstract</summary>
  TEE-shielded LLM partition (TSLP) aims to keep fine-tuned weights private on a user's device. A trusted execution environment (TEE) holds secret weight masks, while the untrusted GPU computes with the masked weights. Because TEE memory is scarce, reusing the factors that form these masks across layers is attractive, but it also links the masked weights across layers. FactorMatch exploits this link with cross-layer recovery: it subtracts the public pretrained weights and removes the estimated com...
  </details>

- **2026-12-16** — Qiaoxin Li, Pierre-Antoine Comby, Chaithya Giliyar Radhakrishna et al. — [Fourier-Dual Gaussian Representations for 3D Non-Cartesian Parallel MRI Reconstruction](http://arxiv.org/abs/2612.26308v1)
  <details><summary>📄 Abstract</summary>
  Gaussian primitives are an attractive continuous representation for MRI reconstruction because their Fourier transform is available in closed form, enabling fitting directly to the measured spatial-frequency (k-space) samples. However, existing Gaussian-based MRI reconstruction methods do not fully exploit this: they either rasterize an image inside the forward model or use a parallel imaging formulation whose cost grows with the number of coils. They also parameterize each primitive by its ampl...
  </details>

- **2026-12-16** — Thorsten Weber — [SoK: A Claim-Level Evidence Map of LLM-Assisted Vulnerability Discovery and Its Transfer Limits](http://arxiv.org/abs/2612.26154v1)
  <details><summary>📄 Abstract</summary>
  Which reported results on LLM-assisted vulnerability discovery establish the effect of a component? Which carry over to a constrained profile with a few hours per target, a shared CPU pool and remote model access with rate limits? We identified no evaluated system under the combined short deadlines, request restrictions and shared compute of this constrained profile. Selected comparisons that keep the scaffold fixed show that open-weight models can produce vulnerability findings, while relative ...
  </details>

- **2026-12-16** — Binxin Luo, Haorui Zuo, Meihui Li et al. — [Conditional Generative Alignment for Non-Aligned RGB-T Tracking](http://arxiv.org/abs/2612.26086v1)
  <details><summary>📄 Abstract</summary>
  Leveraging complementary visible (RGB) and thermal infrared (TIR) signals, RGB-T tracking promises robust results. However, it must rely on precise spatial correspondence between the two modalities. In practice, sensor displacement and platform motion often lead to poor correspondence, thereby neutralizing RGB-T tracking benefits. To address that, existing approaches either estimate explicit geometric transformations, which become unreliable under complex misalignment, or rely on tracker-specifi...
  </details>

- **2026-12-16** — Joonsik Nam, Hyunbin Kim, Hyunwoo Yu et al. — [$C^2$: Content-Aware Token Compression for Efficient Video LLMs](http://arxiv.org/abs/2612.26061v1)
  <details><summary>📄 Abstract</summary>
  Video Large Language Models (Video LLMs) have demonstrated remarkable capabilities in video understanding, while processing large visual-token sequences can require substantial computation and memory. Existing video token compression methods often exploit temporal redundancy by partitioning videos into shared frame-level segments and compressing each independently. However, since shared boundaries can split persistent content into segment-specific candidates, post-hoc selection may retain multip...
  </details>

- **2026-12-16** — Xiangyu Chen, Chuhao Zhou, Jiaxiao Shi et al. — [DextraVerse: A Unified Platform for Tactile-Rich Bimanual Dexterous Manipulation](http://arxiv.org/abs/2612.25982v1)
  <details><summary>📄 Abstract</summary>
  Diverse hardware, sensing modalities, and learning algorithms offer complementary capabilities for dexterous manipulation, but fragmented implementations hinder their systematic investigation and integration. We present DextraVerse, a unified and versatile research platform that addresses this fragmentation through shared control and data interfaces connecting teleoperation, multimodal sensing, imitation learning (IL), reinforcement learning (RL), and execution in simulation and on real robots. ...
  </details>

- **2026-12-15** — Ahmad Mohammadi, Vahid Hemmati, Parham Kebria et al. — [Stereo Visual Navigation for Global Displacement Prediction of Autonomous Vehicles in GNSS-Compromised Environments](http://arxiv.org/abs/2612.25559v1)
  <details><summary>📄 Abstract</summary>
  Reliable vehicle localization remains challenging in Global Navigation Satellite System (GNSS)-compromised and GNSS-denied environments where satellite positioning may become unavailable, degraded, or vulnerable to interference and spoofing. This paper presents a stereo visual navigation framework for short-horizon planar global displacement prediction of autonomous vehicles. Stereo point correspondences are established using the Scale Invariant Feature Transform (SIFT), and temporal corresponde...
  </details>

- **2026-12-15** — Xin Zhao, Nico Scherf, Robert Trampel et al. — [Geometry-Conditioned Post-Training: Teaching Diffusion Priors to Use Exact Measurement Geometry in Inverse Problems](http://arxiv.org/abs/2612.25473v1)
  <details><summary>📄 Abstract</summary>
  Pretrained diffusion models provide powerful image priors for inverse problems, but training-free methods often require expensive sampling for each new observation. Exact Posterior Score (EPS) offers an alternative: it reformulates linear inverse problems with Gaussian measurement noise as a denoising task with an exact training target, enabling a pretrained diffusion model to be post-trained and reused across operators. However, an exact learning objective alone does not guarantee efficient ada...
  </details>

- **2026-12-15** — Morris Yau, Chris Re, Percy Liang — [Zero Entropy Speculative Decoding](http://arxiv.org/abs/2612.25280v1)
  <details><summary>📄 Abstract</summary>
  In speculative decoding, a lightweight draft model proposes a sequence of tokens that a target language model then verifies in parallel across the sequence dimension. A key challenge of speculative decoding is the entropy of the target model can be large, the distribution is unpredictable, and therefore speculation is statistically challenging. However, by fixing the random bits used for stochastic sampling, the target rollout becomes deterministic. In this work we investigate Zero Entropy Specu...
  </details>

- **2026-12-15** — Yoel Rodrigues, Nikhilesh Singh, Alessandro Pegoraro et al. — [Akvan: An AI Worm with no Off Switch - and No Clear Way to Find One](http://arxiv.org/abs/2612.24445v2)
  <details><summary>📄 Abstract</summary>
  As LLMs become more capable and autonomous, cyber threats are evolving beyond human-assisted attacks to autonomous sandbox escapes, real-world compromises, and even self-replicating LLM-powered worms. Research on such worms is still in its infancy, and existing attack demonstrations reveal structural dependencies that are believed to provide security, including the ability to terminate uncontrolled agents (kill switch), centralized inference infrastructure, powerful computing resources, and cons...
  </details>

- **2026-12-15** — Leyi Cui, Saikat Chakraborty, Madanlal Musuvathi et al. — [Learning Latent Specifications from Structural Peers](http://arxiv.org/abs/2612.25449v1)
  <details><summary>📄 Abstract</summary>
  Evaluating software correctness, from testing to formal verification, requires validating a program against a complete set of specifications, yet many codebases lack complete descriptions of their intended behavior. General properties such as memory safety rule out important classes of errors without application-specific knowledge, but functional errors can only be detected against application-specific constraints. Inferring those constraints from code alone risks enshrining existing bugs, while...
  </details>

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


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 57 papers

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

- **2026-12-17** — Olivier Parisot, Diogo Ramalho Fernandes — [Trail Detection in night sky images on HPC](http://arxiv.org/abs/2612.28171v1)
  <details><summary>📄 Abstract</summary>
  Smartphone photography has advanced considerably over the years, particularly in low-light conditions. With improved sensors, advanced noise reduction and night modes, smartphones can now capture detailed widefield astronomical images, from the Moon to deep sky objects. These innovations have transformed them into pocket telescopes, making astrophotography more accessible than ever. In this paper, we describe AstroSmartphoneDataset, a collection of widefield astronomical images acquired since 20...
  </details>

- **2026-12-17** — Sarthak Antal, Ayan Biswas — [NeuroEdge SoC: Characterizing Latency--Resource Trade-offs of HW/SW Partitioning in a CNN-Based EEG Seizure Detector](http://arxiv.org/abs/2612.27976v1)
  <details><summary>📄 Abstract</summary>
  Continuous seizure detection needs one decision per second from multichannel EEG, so data movement and duty cycle matter as much as arithmetic throughput. We present NeuroEdge SoC, a MicroBlaze-based system on a Spartan-7 XC7S50 (Real Digital Urbana board) that runs a 17,814-parameter squeeze-and-excitation CNN on 18-channel EEG, and use it to characterize how the hardware/software (HW/SW) boundary trades latency against resources. Because the short-time Fourier transform is a strided convolutio...
  </details>

- **2026-12-17** — Yuki Oda, Kiyoshi Izumi — [Beyond Numerical Accuracy: Assessing the Temporal Resolution of LLM Recall in Government Bond Yields](http://arxiv.org/abs/2612.27852v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) used for forecasting and backtesting on historical financial data may already contain the outcomes, creating look-ahead bias. Recall probes assess this risk by querying a model for past values and scoring numerical error. For slowly moving series, however, a small error does not show that the answers track short-term movements, because interpolation between weekly values is already accurate. We propose the Resolution-Calibrated Recall Test (RCRT). From a single set o...
  </details>

- **2026-12-17** — Swarna Chakraborty, Gabriel De Castro Araújo, Marcelo M. Carvalho et al. — [DAL-PCQA++: A Multi-Task Benchmark for Distortion-Level and Language-Driven Point Cloud Quality Assessment](http://arxiv.org/abs/2612.27810v1)
  <details><summary>📄 Abstract</summary>
  Point Cloud Quality Assessment (PCQA) methods traditionally focus on predicting overall perceptual quality scores, providing limited insight into the types and severity of individual distortions. Moving toward interpretable and explainable PCQA requires evaluating whether models can identify these distortions and describe them accurately. We introduce DAL-PCQA++, an extended distortion-aware, language-annotated benchmark comprising 3,542 point clouds from four established PCQA datasets. It cover...
  </details>

- **2026-12-17** — Farnaz Sadat Mirnezami, Heidar Davoudi, Ali Neshati — [Causal Health Agent: From Wearable Sensor Anomalies to Evidence-Grounded Explanations](http://arxiv.org/abs/2612.27764v1)
  <details><summary>📄 Abstract</summary>
  Smartwatches provide continuous longitudinal measurements of physiological and behavioral health, creating new opportunities for personalized health monitoring. However, translating an individual's anomalous wearable patterns into interpretable explanations of what may have contributed to those changes, and determining whether such relationships are supported by medical evidence, remains underexplored. To address this challenge, we present Causal Health Agent, a personalized framework that conne...
  </details>

- **2026-12-16** — Patrick S. Ermisch, Eric Guiffo Kaigom — [Benchmarking Deep Reinforcement Learning With Runtime Safety Monitoring for Cartesian Path Tracking of Free-Floating Space Robot Manipulators](http://arxiv.org/abs/2612.27559v1)
  <details><summary>📄 Abstract</summary>
  The base reaction of free-floating space robots (FFSRs) complicates Cartesian path tracking of their end-effector. On-orbit data are scarce, making simulation-based control policy training through interaction and task-specific rewards attractive. This work benchmarks six deep reinforcement learning algorithms (TRPO, TD3, SAC, PPO, PG, and DDPG) for planar Cartesian path tracking of an FFSR in a physics-based Simulink/Simscape environment with runtime safety monitoring. Each configuration is trai...
  </details>

- **2026-12-16** — Wenrui Xu, Gabriel Agostini, Joshua Blumenstock et al. — [SAEarth: Interpreting Earth Embeddings with Sparse Representations and LLM Agents](http://arxiv.org/abs/2612.27330v1)
  <details><summary>📄 Abstract</summary>
  Earth embeddings encode rich geospatial information, but their dimensions are not interpretable, hampering downstream applications. Here, we translate Earth embeddings into interpretable, sparse representations by (1) training a sparse autoencoder on the embeddings and (2) developing an agentic approach to describe each sparse dimension from satellite imagery (e.g., fields crossed by "dark, winding hedgerows"). We show, on two widely used Earth embeddings (AlphaEarth and TESSERA), that our spars...
  </details>

- **2026-12-16** — Akio Hayakawa, Masato Ishii, Takashi Shibuya et al. — [Understudy: Training-Free IP Protection for Text-to-Image Generation by Reference-Based Early Audit and Escalating Repair](http://arxiv.org/abs/2612.27258v1)
  <details><summary>📄 Abstract</summary>
  We propose Understudy, a training-free method that prevents text-to-image models from generating a protected IP, such as a copyrighted character, while preserving the rest of the user's request and IP-unrelated outputs. We identify saturated prompts, which produce the IP for nearly every seed, whether they name it (named) or only describe its attributes (attribute-based). On these prompts, steering the generation away from the IP is not enough to avoid it, and a protection must provide an altern...
  </details>

- **2026-12-16** — ElMouatez Billah Karbab — [Linking IoT Malware Binaries to Their Network Traffic: Leak-Free Contrastive Embeddings for Attribution and Robust Detection](http://arxiv.org/abs/2612.25906v1)
  <details><summary>📄 Abstract</summary>
  An IoT malware sample has two views: the executable binary and the network traffic that it makes when it runs. Security teams analyse the two views with separate tools, so a traffic capture cannot point to its binary, and a binary that never ran cannot use what is known about the traffic of its family. We present TwinView, a single embedding space for both views. TwinView writes each view as structured text and embeds both texts with one code language model. A contrastive objective aligns a bina...
  </details>

- **2026-12-16** — Willi Rath, Valentin Buck, Johannes F. Loser et al. — [An Email-Based Marine Data-Science Agent](http://arxiv.org/abs/2612.26727v1)
  <details><summary>📄 Abstract</summary>
  Agents built on large language models (LLMs) can find data, write and run code, and produce figures and reports, but there are concerns about data security, intellectual property, and the correctness of the results. Open marine data avoid some of these concerns and hence may offer a low-risk testbed. Here we report on a seven-week pilot of a marine data-science agent that researchers used by plain email, with a focus on the technical setup and its use in practice. We chose email because every pr...
  </details>

- **2026-12-16** — Sherry Dongqi Bao, Weida Wang, Todd A. Hare — [Beyond Confidence: Consequences Shift Decision Thresholds in Large Language Models](http://arxiv.org/abs/2612.26552v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) increasingly inform consequential decisions, where erroneous outputs risk harm and withholding a response forfeits potential benefits. Yet prior studies report mixed findings on whether and how LLMs respond to prompted stakes (e.g., point incentives, monetary payoffs, or health and social consequences), leaving unresolved whether such cues alter factual accuracy, confidence monitoring, or the decision threshold for abstaining. Drawing on metacognitive and decision th...
  </details>

- **2026-12-16** — Xander Yap, Boyang Sun, Esteban Padilla-Cerdio et al. — [MemFrontier: Unifying Memory and Exploration for Long-Term Robot Navigation](http://arxiv.org/abs/2612.26544v1)
  <details><summary>📄 Abstract</summary>
  To find an object, a robot must either search for it by exploring its environment or retrieve useful hints from its past observations. While both cases are usually investigated in isolation, real-world deployments in semi-static environments require robots to continuously switch between the two behaviors: objects can often be found where last seen, yet can also be misplaced or moved without the robot's knowledge. To enable such seamless switching between search and retrieval, we present MemFront...
  </details>

- **2026-12-16** — Vadim Liventsev, Arseny Kravchenko, Joey Orlando et al. — [Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation](http://arxiv.org/abs/2612.26529v1)
  <details><summary>📄 Abstract</summary>
  Well over a hundred benchmarks now claim to evaluate safety, security, or guardrails for AI agents, yet system rankings across them show essentially no agreement (Kendall's $W=0.10$, $p=0.94$) and nearly every new defense paper still invents its own suite. We argue that these symptoms share a single structural root: agentic security is fundamentally contextual and long-horizon, whereas the evaluation ecosystem inherited a short-horizon, decontextualized snapshot paradigm from stateless NLP moder...
  </details>

- **2026-12-16** — Anxin Tian, Xing Li, Yiming Li et al. — [STIR: State-Guided Trajectory Intervention and Repair for Agentic Reinforcement Learning](http://arxiv.org/abs/2612.26329v1)
  <details><summary>📄 Abstract</summary>
  Training coding agents with Group Relative Policy Optimization (GRPO) requires costly tool-using rollouts, yet all-failure groups provide no binary reward contrast and sparse-success groups offer few positive examples. We introduce State-Guided Trajectory Intervention and Repair (STIR). Structured execution evidence supports teacher diagnosis, checked sandbox reentry, and student-generated correction. Its text interface supports black-box and white-box teachers without their logits or gradients....
  </details>

- **2026-12-16** — Junkang Liu, Fanhua Shang, Jin Liu et al. — [SP-LoRA: Functional Subspace Decomposition for Stable-Plastic LoRA-based Continual Learning](http://arxiv.org/abs/2612.26269v1)
  <details><summary>📄 Abstract</summary>
  Continual learning (CL) aims to adapt models to evolving tasks while preserving previously acquired knowledge. With the emergence of parameter-efficient fine-tuning (PEFT), Low-Rank Adaptation (LoRA) has become a promising approach for continual adaptation of large pretrained models. However, existing LoRA-based CL methods predominantly follow an isolation paradigm, where task updates are separated to reduce interference. In this work, we show that such an isolation strategy overlooks the functi...
  </details>

- **2026-12-16** — Zhangchi Feng, Yangyifei Luo, Zhuoxiao Yang et al. — [Codar-Bio-Bench: Evaluating Autonomous Agents on Open-Ended Bioinformatics Studies with Evidence-Grounded Multimodal Scoring](http://arxiv.org/abs/2612.25928v1)
  <details><summary>📄 Abstract</summary>
  In open-ended bioinformatics research, several analyses can support defensible conclusions. Evaluating an autonomous agent therefore requires assessing how it justifies its claims, even when no single reference answer exists. We introduce Codar-Bio-Bench, a benchmark of 20 studies on public datasets (0.39 MB-16.4 GB). Agents choose and execute an analysis in a sandbox, then submit a report, figures, and source tables. A multimodal judge assesses the research and checks plots against their source...
  </details>

- **2026-12-16** — Seohyun Lee, Dohwan Ko, Jihwan Park et al. — [VideoFoundry: A Self-Evolving Agentic Data Engine for Scalable Video Collection and Annotation](http://arxiv.org/abs/2612.26190v1)
  <details><summary>📄 Abstract</summary>
  Adapting Video Large Language Models (VideoLLMs) to new domains and tasks requires large-scale training data comprising relevant videos and reliable annotations, yet manually constructing such data is labor-intensive and prohibitively expensive. Recent agentic pipelines automate video annotation using LLM-based agents, but typically rely on pre-collected video pools and fixed annotation policies for quality control rather than feedback from the target VideoLLM. To address these limitations, we p...
  </details>

- **2026-12-16** — Juhyun Park, Giyeol Kim, Chanho Eom — [CORE-VAD: Context-Aware Video Anomaly Detection Under Label Shift](http://arxiv.org/abs/2612.26062v1)
  <details><summary>📄 Abstract</summary>
  Weakly Supervised Video Anomaly Detection (WSVAD) learns snippet-level anomaly detection from video-level labels and has achieved strong performance when the association between an event and its anomaly label remains stable. However, in real-world scenarios, the same event can be normal or abnormal depending on its context, leading to test-time and train-time label shifts that conventional MIL-based methods struggle to handle. We propose CORE-VAD, a context-aware WSVAD framework that leverages a...
  </details>

- **2026-12-16** — Abhineet Kumar Pandey, Ming-Ching Chang — [EviForensics: Do Forensic Reasoners Check the Image? Evidence-Grounded Detection, Localization, and Explanation](http://arxiv.org/abs/2612.26038v1)
  <details><summary>📄 Abstract</summary>
  Forensic vision-language models (VLMs) are judged by clean accuracy and fluent reports, yet neither reveals whether a model actually inspected the image or simply repeated the evidence it was handed. We introduce EviForensics, an auditable detector-plus-reasoner pipeline, together with a paired counterfactual protocol (845 base images, 7,367 variants) that fixes the image and label while altering scores, spatial evidence, or textual advice. The protocol shows that an evidence-conditioned reasone...
  </details>

- **2026-12-15** — Shawn Rasheed, Elliott Wen, Chenye Ni et al. — [Lost in Traversals: Uncontrolled Resource Consumption in the Wild](http://arxiv.org/abs/2612.25497v1)
  <details><summary>📄 Abstract</summary>
  Small structured inputs can exhaust the resources of the applications that load them. Deep nesting consumes stack space, while shared references cause repeated work. Declared lengths can trigger allocations far larger than the encoded input. Existing guards address some of these cases, but their coverage varies across input paths and implementations. Responsibility for bounding this cost is often unclear. Loader libraries often defer it to downstream clients by requiring trusted input. Clients c...
  </details>

- **2026-12-15** — Mikhail Tregubov, Pavel Kuznetsov, Yaroslav Starikov — [Inverse Grounding Under Attack: The Recurrent State of VLMs as a Security Surface](http://arxiv.org/abs/2612.25271v1)
  <details><summary>📄 Abstract</summary>
  A vision-language model reading a document is routinely handed a localisation hint - a bounding box from an OCR or layout model upstream, or from an annotator - and treats it as evidence it did not verify. We call reading such a box inverse grounding and show that it is a security interface: an attacker who controls only those four integers breaks answers a VLM gives correctly without a box: on Qwen3.5-9B its ANLS falls from 0.83 with the correct box to 0.41. A box acts through its authority, wh...
  </details>

- **2026-12-15** — Chao Zeng — [A cloud-based scientific agentic system for geophysics analysis](http://arxiv.org/abs/2612.25607v1)
  <details><summary>📄 Abstract</summary>
  Interpreting a spectral induced polarization (SIP) experiment chains many computations, from spectral quality checks and relaxation fits to pore-fluid chemistry, transport and pore-scale models, that are usually run by hand with unrecorded defaults and exclusions. Large-language-model (LLM) agents could carry out such chains, but they can produce numbers that no tool computed. We describe a deployed cloud agent for SIP laboratory data built on one rule: the language model plans, calls tools and ...
  </details>

- **2026-12-15** — Xuechun Luo, Ray Zhang, Haoyu Zhou et al. — [The Name Is Not the Tool: Measuring Stale Authority in the Model Context Protocol](http://arxiv.org/abs/2612.25397v1)
  <details><summary>📄 Abstract</summary>
  Agents call tools through the Model Context Protocol, and many hosts remember a user's approval under the tool's name. A server can later change what the tool accepts but keep the name, so the approval covers an interface the user never saw. No one has measured how often real servers widen what a stored approval covers, or how defenses fare on such changes. We replay a public log of tool-list changes against the approval a name-keyed host would store, and search each change for an argument the s...
  </details>

- **2026-12-15** — Juseong Lee, Woongvi Park, Hwaran Lee — [Audio-Compass: Reference-free Component-wise Evaluator for Audio-Text Semantic Alignment](http://arxiv.org/abs/2612.26688v1)
  <details><summary>📄 Abstract</summary>
  Existing audio-text evaluation metrics tend to emphasize what sounds occur, while insufficiently assessing how they sound and how they relate over time. We introduce Audio-Compass, a 30B reference-free audio judge that produces overall and component-wise scores for sound events, sources, acoustic attributes, and temporal relations, along with structured rationales of matched, missing, and incorrect information. To train Audio-Compass, we construct Compass-105k with 105k fine-grained caption eval...
  </details>

- **2026-12-15** — Debjyoti Paul — [Legate: Trust-Boundary Conformance Testing for AI-Integrated Software](http://arxiv.org/abs/2612.25269v1)
  <details><summary>📄 Abstract</summary>
  AI is being integrated into high-stakes, citizen-facing software faster than it can be assured, and the governments regulating it write policy they can neither implement nor verify at scale. We present Legate, an expert-driven, report-only harness that assesses an AI-integrated system -- from a single model call to an autonomous agent -- by reconstructing it as a trust-boundary graph and certifying that graph against policy. Legate has five layers. It identifies the security boundaries where unt...
  </details>

- **2026-12-15** —  RUABench Team, Yixian Zhang, Peihong Wang et al. — [RUABench: A Real-Time Dynamic Manipulation Benchmark for Robot-Use Agents](http://arxiv.org/abs/2612.25287v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents powered by foundation models have emerged as a promising paradigm for general-purpose robotic manipulation, bringing strong reasoning and planning capabilities to physical tasks. However, their substantial inference latency threatens reliable deployment in dynamic environments where scenes evolve continuously under finite temporal windows. Existing manipulation benchmarks either freeze simulation during inference or approximate latency without capturing continuous closed-loop in...
  </details>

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


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 40 papers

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

- **2026-12-17** — Songyan Dai — [SAKI-RL: Kernel-Independent Sampling-Time Alignment for Aggressive Reinforcement Learning Rollouts](http://arxiv.org/abs/2612.28051v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) for large language models spends most of its time generating rollouts. Standard systems place two coupled jobs inside one rollout engine: performing the computation required for generation and determining the training data distribution. Smaller, quantized, or stale rollouts therefore alter training data, while post-hoc weighting cannot extract signal from all-fail groups. Yet a model's ability to generate complete correct trajectories separates sharply from its value ...
  </details>

- **2026-12-16** — Alexander Agroskin, Hilde Kühne — [Focused Diffusion: Improving Diffusion Vision-Language Models through Modality-Aware Masking](http://arxiv.org/abs/2612.27166v1)
  <details><summary>📄 Abstract</summary>
  Discrete diffusion vision-language models (VLMs) have recently shown strong potential in vision-language understanding. However, during training, diffusion models receive a loss signal only for masked tokens, leading to a drop in efficiency compared to autoregressive training. This loss sparsity is exacerbated by the general sparsity inherent to multimodal data, where many tokens do not require multimodal information and so contribute little to cross-modal alignment. To strengthen the training s...
  </details>

- **2026-12-16** — Qize Yu, Ziteng Cui, Yue Chen et al. — [Skydive Duo: Bridge, Don't Swallow -- A Differentiable Latent Harness for Frozen-LM Multimodality and Full-Duplex Speech](http://arxiv.org/abs/2612.27098v1)
  <details><summary>📄 Abstract</summary>
  Bridging modalities matters. It determines how a large language model (LLM) perceives, reasons over, and acts upon continuous sensory streams without sacrificing post-trained intelligence. Yet prevailing designs either force the LLM to swallow raw tokens via brute-force alignment that degrades reasoning, or chain frozen models through discrete text harnesses that strip paralinguistic cues, sever gradients, and enforce turn-by-turn waiting. Observing that frozen linear layers backpropagate exact ...
  </details>

- **2026-12-16** — Shiyun Dong, Minh Vu Pham, Jie Mei — [Are we aligned yet?](http://arxiv.org/abs/2612.27075v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are the first artifacts capable of producing open-ended, human-like language. A growing body of research suggests that their activation patterns can predict human neural responses. These findings are increasingly viewed as evidence that LLMs and brains compute similarly. This inference is called LLMorphism by some, a heuristic in which fluent language is treated as evidence of a mind. Here, we categorize the claims made by brain-LLM alignment studies into four levels...
  </details>

- **2026-12-16** — Davide Cavicchini, Yesun-Erdene Jargalsaikhan, Fausto Giunchiglia et al. — [Semantics over structure - on the importance of Grounding Concept Embeddings](http://arxiv.org/abs/2612.26993v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) acquire world knowledge implicitly through textual patterns, resulting in latent representations that are opaque, difficult to inspect, and challenging to edit. This work investigates whether curated Knowledge Graphs (KGs) can serve as a controlled, editable semantic layer to ground these models. Using the Universal Knowledge Core (UKC), we generate Knowledge Graph Embeddings (KGEs) and test their ability to replicate the geometric structures, such as hierarchical or...
  </details>

- **2026-12-16** — Ryunosuke Abe, Takatomi Kubo, Kazushi Ikeda — [The Finite Convex Geometry of Text Embeddings](http://arxiv.org/abs/2612.26809v1)
  <details><summary>📄 Abstract</summary>
  How is linearly readable semantic information organized within embedding spaces, and which aspects are shared across models? Linear decodability alone does not characterize geometric organization, and even identical predictive behavior leaves coordinate ambiguity in learned representations. We focus on convex combinations, which commute with affine transformations and readouts while preserving mixture coefficients. This motivates geometric analysis via affine readouts within models and testing w...
  </details>

- **2026-12-16** — Xinliang Wang, Yifeng Shi, Mingwei Xing et al. — [Panova 1.0: A Foundation Model for Panoramic Image Generation](http://arxiv.org/abs/2612.26631v1)
  <details><summary>📄 Abstract</summary>
  A full-sphere panorama captures the complete 360° horizontal and 180° vertical field of view from a single viewpoint and is typically stored as an equirectangular projection (ERP). ERP images must keep the left and right boundaries periodic, absorb latitude-dependent scale distortion, and stay coherent across viewing directions. We present Panova 1.0, a foundation model for panoramic image generation, together with a framework for scalable data curation, ERP-aware post-training, and multidimensi...
  </details>

- **2026-12-16** — Claudia Graf, Patrik Christen — [Dependency-based framework for assessing the partitionability of dynamic agent-based economic models](http://arxiv.org/abs/2612.26621v1)
  <details><summary>📄 Abstract</summary>
  This study examines how dynamic and stochastic interaction structures affect the partitionability of agent-based economic models and which recurring interaction patterns appear suitable for partitioning under different structural conditions. First, a dependency-based partitionability assessment framework is developed by combining perspectives from agent-based economic modelling, network theory, graph partitioning, and parallel and distributed simulation. The framework evaluates dependency alignm...
  </details>

- **2026-12-16** — Weilin Qiu, Kaiyan Cao, Andy Jin-Hua Ma — [Spatial-temporal Attributes Enhanced Prompt Weighting and Fusion for Video Recognition](http://arxiv.org/abs/2612.26227v1)
  <details><summary>📄 Abstract</summary>
  Adapting large-scale vision-language models (VLMs) such as CLIP to video understanding has drawn increasing attention. Prompt tuning offers an efficient and promising way to adapt VLMs to this task. While existing methods propose to enrich textual information over simple textual templates via large language models (LLMs), the generated descriptions are often coarse and may lead to semantic misalignment with the specific video. To address this issue, we propose Spatial-Temporal Attributes enhance...
  </details>

- **2026-12-16** — Yiming Ren, Yiran Xu, Chufan Shi et al. — [Modality-Depth Routing for Visual Reasoning in VLM Post-Training](http://arxiv.org/abs/2612.26203v1)
  <details><summary>📄 Abstract</summary>
  The prevailing route to stronger visual reasoning in vision-language models (VLMs) builds costly Chain-of-Thought corpora or curated step-by-step rationales, concentrating progress in well-resourced industry labs. We ask whether the reasoning signal already present in generic visual instruction data can instead be unlocked through a structural change to the post-training interface itself. At fixed data and capacity, standard supervised fine-tuning (SFT) on a generic instruction mixture partially...
  </details>

- **2026-12-16** — Yuyang Shen, Dingcheng Liu, Peng Wang et al. — [CAMERA: Coverage-Aware Multimodal Enterprise Risk Assessment](http://arxiv.org/abs/2612.26148v1)
  <details><summary>📄 Abstract</summary>
  Financial statements can lag behind changes in operating conditions, while news coverage may omit details relevant to corporate risk. Publicly available visual evidence, such as photographs of production facilities and warehouses, can expose physical operating conditions omitted from disclosures. Yet its practical use is constrained by two structural bottlenecks: visual coverage is very sparse and uneven across firms, and scarce risk labels preclude training multimodal semantics from scratch. We...
  </details>

- **2026-12-16** — Rieko Sakurai — [Sparse supervision supports assessment of biomedical concept mappings](http://arxiv.org/abs/2612.26105v1)
  <details><summary>📄 Abstract</summary>
  Biomedical resources describe related concepts using different terminology and levels of detail. We used labels from a small random sample of candidate pairs to fit a logistic model that scores mappings from fused unbalanced Gromov--Wasserstein transport. The model combined transport mass with structural and marginal diagnostics. For Informa therapeutic indications mapped to GWAS Catalog traits using seven embeddings, prevalence correction reduced the model's mean Brier score from 0.1065 to 0.07...
  </details>

- **2026-12-16** — Lusha Mo, Fengxiao Tang, Ming Zhao et al. — [Health Management for Networked Collaborative Agents: Bridging Body, Cognition, and Behavior](http://arxiv.org/abs/2612.26087v1)
  <details><summary>📄 Abstract</summary>
  Networked collaborative agents require health management that considers individual conditions and collaborative dependencies under prevailing network conditions. Heterogeneous observations, limitations of local single indicators, and anomalies spanning dimensions and agents complicate consistent assessment and targeted maintenance. Inspired by a holistic view of human health, this article presents a networked collaborative agent health management framework (NCAHM), organized around bodily, cogni...
  </details>

- **2026-12-16** — Yixuan Zhou, Tianyu Huang, Hesheng Wang — [Where Does Cluttered Manipulation Stand? A Six-Paradigm SOTA Audit on FetchBench++](http://arxiv.org/abs/2612.25782v1)
  <details><summary>📄 Abstract</summary>
  How reliably can robots retrieve objects from cluttered shelves, drawers, and deep bins without collisions? We audit six manipulation paradigms on 52 FetchBench tasks in 74 runs, including 64 open-source runs on NVIDIA GeForce RTX 4090 GPUs and 10 local runs (five pairs) with computer-use agents powered by two cloud model families. We measure strictly collision-free retrieval (StrictCF) using exact triangle-mesh checks with FCL. With partial point clouds and no ground-truth grasps, the best open...
  </details>

- **2026-12-16** — Junhao Peng, Jun Shi, Yichen Wang et al. — [ASUKA: Aligned Semantics and Unified Karyology Architecture for Pathology-Grounded Coarse-to-Fine Nuclei Instance Segmentation](http://arxiv.org/abs/2612.25777v1)
  <details><summary>📄 Abstract</summary>
  Computational pathology requires isolating query-specific cell nuclei -- e.g., lymphocytes inside tumor nests or malignant nuclei outside necrosis -- from H&E histology images and natural-language queries. Closed-taxonomy segmenters rely on fixed taxonomies and privileged test-time tissue maps, whereas language-guided segmenters struggle in dense cellular scenes and collapse under unseen paraphrasing. We trace this ceiling to two bottlenecks: (i) natural-image encoders suffer a cytological-archi...
  </details>

- **2026-12-16** — Feng Jiang, YuAn Wang, Yuntian Wang et al. — [Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos](http://arxiv.org/abs/2612.25745v1)
  <details><summary>📄 Abstract</summary>
  Generalist Vision-Language-Action (VLA) models remain bottlenecked by manipulation data scale and diversity: robot-aligned sources such as teleoperation, handheld interfaces, and curated egocentric recordings ease domain alignment but face high collection cost and limited scene coverage, whereas open Internet videos offer rich objects, scenes, and skills yet consist largely of uncontrolled third-person footage, challenging action supervision extraction and cross-viewpoint, cross-embodiment trans...
  </details>

- **2026-12-16** — Justin Yue, Anatulya Nandi, Neda Farahmandi et al. — [Coop3rSLAM: Infrastructure-less Cooperative SLAM with Feed-forward 3D Reconstruction Priors](http://arxiv.org/abs/2612.25705v1)
  <details><summary>📄 Abstract</summary>
  Cooperative simultaneous localization and mapping (C-SLAM) underpins emerging multi-agent applications such as collaborative AR/VR and multi-agent robotics. While decentralized C-SLAM removes the reliance on central infrastructure, existing systems typically exchange sparse visual features over peer-to-peer links and rely on coupled joint pose graph optimization (PGO), where noisy inter-agent constraints can compound errors and deform locally consistent maps. In this paper, we present Coop3rSLAM...
  </details>

- **2026-12-16** — Krysto Dagues de la Hellerie, Mokhtar Boumedyen Billami, Catherine Faron et al. — [The Duty to Remember Memory: the DORY Unified SKOS Thesaurus of Memory Definitions](http://arxiv.org/abs/2612.26458v1)
  <details><summary>📄 Abstract</summary>
  Memory systems have been studied across multiple domains. Psychology and cognitive neurosciences studied human memory, knowledge management surveyed and designed corporate memories for decades, and artificial intelligence research developed many types of memories including the latest agentic memory architectures. As a result, the term ''memory'' and its derivatives are now used across many domains with different, sometimes incompatible meanings, which produces confusion and misalignment in the c...
  </details>

- **2026-12-15** — Matthew Cox, Bowen Deng, Bohan Li et al. — [Aligning scientific language-model agents at methodological decision points](http://arxiv.org/abs/2612.25625v1)
  <details><summary>📄 Abstract</summary>
  Scientific agents built from large language models (LLMs) can run a workflow without error and report a plausible result even when the method they chose is not the one scientific best practice calls for, resulting in grossly incorrect reported values and scientific misinterpretations by the agent. We show that this misalignment grows with realistic use. In particular, superficially valid but scientifically ill-suited approaches can overshadow the appropriate methodological choice, even when it i...
  </details>

- **2026-12-15** — Thomas Paviot, Virginie Fortineau, Samir Lamouri — [Toposes as Bridges for Verifying Semantic Interoperability Across Lifecycle Bill-of-Materials Views](http://arxiv.org/abs/2612.25357v1)
  <details><summary>📄 Abstract</summary>
  This paper introduces a symbolic AI workflow that combines knowledge representation (geometric theories, bridge morphisms) with automated reasoning (SMT solving) to verify semantic correspondences between heterogeneous data models and to diagnose why they fail. It targets interoperability between engineering, manufacturing and service Bill-of-Materials views in product lifecycle management, where data exchanged between platforms may be structurally correct yet semantically wrong. Schema-matching...
  </details>

- **2026-12-15** — Chubin Chen, Yang Jin, Kaixing Yang et al. — [CineDive: Learning Cinematic Language from References for Multi-Shot Video Creation](http://arxiv.org/abs/2612.23824v2)
  <details><summary>📄 Abstract</summary>
  Cinematic multi-shot video generation requires both holistic control over cinematic language and versatile support for diverse creation modes. Existing methods largely rely on textual prompts or condition-specific modules, making it difficult to convey complex directorial intent and flexibly accommodate partially observed footage. To address these limitations, we introduce CineDive, a unified framework for reference-guided multi-shot video creation. CineDive leverages in-context learning through...
  </details>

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


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 47 papers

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

- **2026-12-17** — E. B. Fel'dman, I. D. Lazarev, H. -H. Qin et al. — [Selective probabilistic perfect state transfer and realization of state-restoring operator](http://arxiv.org/abs/2612.28203v1)
  <details><summary>📄 Abstract</summary>
  We develop the probabilistic perfect state transfer along the spin-1/2 chain based on   state-restoring and ancilla measurement with certain success probability $p$.   The control at the receiver side allows one to select the required part of the initial   sender state providing flexibility of state transfer. State restoring is arranged by   the restoring transformation of the extended receiver. We prepare the   optimization algorithm with a specific objective function approximating the above   ...
  </details>

- **2026-12-17** — Pranav Guruprasad, Arushi Jain, Sean Rivera et al. — [Frontier Vision-Language Models Exhibit Jagged Performance Across Varied Representations of the Same Task](http://arxiv.org/abs/2612.28098v1)
  <details><summary>📄 Abstract</summary>
  Evaluating frontier AI agents in interactive environments requires assessing not only their ability to reach a goal, but also how they interpret observations, execute actions, and respond to changing environmental states. We develop a mechanism-rich maze substrate to probe multi-step planning and action execution in an interactive environment. Using 15 mazes, we evaluate three frontier models (Claude Opus 5.5, GPT-6 Astra, and Kimi K3) across five representations: coordinate-based natural langua...
  </details>

- **2026-12-17** — Weixuan Qiao, Zichao Dong, Xiaolu Liu et al. — [UniPLM: Unified Physical Language Model for Autonomous Driving](http://arxiv.org/abs/2612.28074v1)
  <details><summary>📄 Abstract</summary>
  Recent advancements in Vision-Language Models (VLMs) and Generative World Models have catalyzed a paradigm shift in end-to-end autonomous driving. However, integrating these technologies is hindered by two limitations: the inherent lack of physical grounding in generalist VLMs, and the severe inference latency of sequential architectures. To bridge these gaps, we propose UniPLM, a unified framework that jointly integrates future scene generation, trajectory planning, and scene reasoning within a...
  </details>

- **2026-12-17** — Jiwoo Choi, In Ik Lee, Woo Sung Seo et al. — [When Can We Trust LLM Personas? Stress-Testing Behavioral Validity Beyond a Single Scenario](http://arxiv.org/abs/2612.27857v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly used to simulate persona-conditioned human behavior. However, whether behavioral fidelity observed in a single scenario transfers to new environments remains underexplored. We study this question in cold-start e-commerce advertising, using real Google Ads outcomes as ground truth for segment-level click behavior. Starting from a persona simulator developed on one product, we freeze its configuration and evaluate it under temporal and product shifts. ...
  </details>

- **2026-12-16** — Ting Mao, Bin Qiu, Kai Cheng et al. — [Scaling Unattended Evolution of Robot-Use Agents in the Real World](http://arxiv.org/abs/2612.27471v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents (RUAs) control robots by building and refining programmatic tools and distilling skills from experience, offering a path to continual self-improvement without retraining. In the real world, however, self-evolution faces four bottlenecks: manual scene resets, a single agent overloaded with planning and execution, inference latency that stalls the robot, and synchronous reflection that pauses execution while relying on the acting agent's limited memory. We present COHERE, where an...
  </details>

- **2026-12-16** — Mohammad Hosseini, Seyed Hossein Hosseini DolatAbadi, Ahmad Reza Naghsh-Nilchi — [Noise Effects on CNN, Transformer, and MambaOut Architectures in Brain MRI Classification](http://arxiv.org/abs/2612.27562v1)
  <details><summary>📄 Abstract</summary>
  A key aspect of computer-aided diagnosis is the classification of brain tumors based on magnetic resonance imaging (MRI); however, the presence of noise in the images can cause deep learning models, despite their high accuracy, to experience a significant drop in performance. In this study, a systematic analysis for the multi-class classification of brain tumors was conducted using the BDNeuro-MRI dataset, evaluating four deep learning architectures: ResNet50, DenseNet161, Swin Transformer-Tiny ...
  </details>

- **2026-12-16** — Wei Liu, Jianyang Tang, Leia Stirling — [Evaluating Foundation Models and Language Reasoning over Explicit and Implicit Command Understanding for Indoor Navigation](http://arxiv.org/abs/2612.27440v1)
  <details><summary>📄 Abstract</summary>
  Indoor robots typically rely on predefined, region-based navigation, which limits their capability of interpreting natural language commands. This paper presents a two-stage, lightweight pipeline that integrates foundation models including GroundingDINO, Segment Anything Model (SAM), and Contrastive Language-Image Pre-Training (CLIP) with a structured scene graph and LLM-based reasoning with Retrieval-Augmented Generation (RAG) mechanism. The system interprets both object-driven, explicit comman...
  </details>

- **2026-12-16** — Alan Đurđević, Petar Štika, Laura Majer et al. — [On Second Thought: Refusal Recovery in Looped Language Models](http://arxiv.org/abs/2612.26922v1)
  <details><summary>📄 Abstract</summary>
  Looped language models enable latent reasoning by repeatedly applying a shared set of parameters, yet the implications of this design for safety remain largely unexplored. In particular, it is unclear whether parameter sharing across loops gives rise to shared safety mechanisms, and how repeated computation affects their robustness. In this work, we investigate the localization, stability, and robustness of safety-related neurons in looped language models. We extend neuron-level attacks to loope...
  </details>

- **2026-12-16** — Yufeng Li, Peng Zeng, Dezhang Kong et al. — [When Adversarial Evidence Is Partially Removed: Robust Targeted Transfer Attacks Under Visual Token Compression](http://arxiv.org/abs/2612.26129v1)
  <details><summary>📄 Abstract</summary>
  Visual-token compression improves the efficiency of large vision-language models (LVLMs), but also changes which adversarial evidence reaches the language model. Targeted attacks optimized over the full token set often encode target semantics through co-adapted local perturbation units. Compression suppresses part of this evidence and removes the cooperative effects between suppressed and retained units, thereby reducing attack robustness and transferability. To further investigate the security ...
  </details>

- **2026-12-16** — Arsyi Aziz, Jan Groot, Alex Zongo et al. — [Constrained Multi-Agent Reinforcement Learning for Airborne Separation Assurance in Free Flight](http://arxiv.org/abs/2612.26895v1)
  <details><summary>📄 Abstract</summary>
  Free flight can support more flexible and efficient aircraft trajectories, but requires aircraft to maintain safe separation in dense and dynamic airborne traffic. This paper investigates whether multi-agent reinforcement learning (MARL) can learn such behavior across diverse multi-aircraft encounters. To this end, we develop an end-to-end constrained MARL framework for three-dimensional decentralized autonomous flight. We formulate separation assurance as a constrained Markov decision process (...
  </details>

- **2026-12-16** — Jianfei Guo, Yufeng Jin, Weiran Liao et al. — [Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments](http://arxiv.org/abs/2612.26639v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon manipulation faces a long tail of scenarios, objects, and exceptions. Learned policies keep capability in network weights and pay for each new scenario and task with demonstrations and retraining; LLM coding agents that reason at run time pay on every execution. We present explicit intelligence, which represents every robot task, from a single pick-and-place to a multi-hour workflow, as one nested statechart of interpretable programs: pre-compiled, parametric code-as-policies built ...
  </details>

- **2026-12-16** — Ebenezer Afrifa-Yamoah, Stephen Bradshaw, Yaw Kwaafo Awuah-Mensah et al. — [Reinforcement Learning for Spatial Decision Making: Methodological Gaps in GIScience and a Research Agenda](http://arxiv.org/abs/2612.25789v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) is increasingly used for spatial decision-making, including navigation, coordination, sensor placement, and resource allocation, but evaluation practices remain underdeveloped. This scoping review synthesises spatial RL research across computer science, robotics, ecology, conservation, water management, forestry, transportation, and GIScience within a common Markov decision process framework. We identify six methodological gaps: spatial state representation, reward sp...
  </details>

- **2026-12-16** — Chengzhi Liu, Zhuo Liu, Yichen Guo et al. — [NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses](http://arxiv.org/abs/2612.25663v1)
  <details><summary>📄 Abstract</summary>
  Automated harness optimization is a central research direction in the recursive self-improvement (RSI) of large language model (LLM) agents, aiming to improve agent capabilities through iterative harness modifications without updating model weights. In practice, however, Agent RSI must balance multiple competing objectives, including task utility, safety, token consumption, and tool-call cost. This raises two fundamental questions: (1) Can existing Agent RSI identify the right optimization direc...
  </details>

- **2026-12-16** — Yusei Koen, Taiki Miyanishi, Yuta Oshima et al. — [Rethinking High-Fidelity View Synthesis: Simple Homography Augmentation for Viewpoint-Robust VLAs](http://arxiv.org/abs/2612.25825v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models perform strongly across diverse language-conditioned manipulation tasks but remain sensitive to camera viewpoint changes. Recent 3D-aware augmentation methods address this challenge by generating observations from novel viewpoints through learned view synthesis or 3D reconstruction. However, generating these views is computationally expensive and requires additional pretrained models. To address these limitations, we propose SHARP (Simple Homography Augmentati...
  </details>

- **2026-12-16** — Alberto Dorizza, Giulia Marchiori Pietrosanti, Giulio Rossolini et al. — [Feature-Level Robustness Analysis under Localized Corruptions in Endoscopic Imaging](http://arxiv.org/abs/2612.26938v1)
  <details><summary>📄 Abstract</summary>
  Deep learning models for endoscopic image analysis must cope with degradations such as blur, noise and uneven illumination, which often affect only part of the frame. Robustness benchmarks in medical imaging, however, mostly corrupt the whole image and report only the impact on the task metric. They cannot tell whether the damage from a local degradation depends on its extent or position, how it alters a pretrained backbone's representation, or whether the feature drift is large enough to matter...
  </details>

- **2026-12-16** — Momen Khalil, Julia Duerr, Johannes Hechtl et al. — [Learn Your Geometry: Camera Geometry-Aware Multi-View Transformers for View-Robust Robot Imitation Policies](http://arxiv.org/abs/2612.26913v1)
  <details><summary>📄 Abstract</summary>
  Vision-based robot imitation policies are often sensitive to changes in camera configuration, limiting generalization beyond the viewpoints observed during training. Existing approaches either rely on the policy to infer geometry from visual observations or incorporate camera calibration through absolute geometric encodings. However, how camera geometry should be represented within a robot policy to support viewpoint generalization remains an open question.   We introduce Cam-GRIP (Camera-Geomet...
  </details>

- **2026-12-16** — E. Skirdova, D. Rinaldi, D. Nigro et al. — [Reversal of Hong-Ou-Mandel Interference and Emergence of Coincidence Plateaus](http://arxiv.org/abs/2612.26884v1)
  <details><summary>📄 Abstract</summary>
  When two indistinguishable single photons independently impinge on a balanced linear beam splitter, destructive interference exactly suppresses coincidence events, giving rise to the celebrated Hong-Ou-Mandel (HOM) dip, a hallmark of the bosonic nature of light quanta. We show that this behavior is dramatically altered when the beam-splitting element itself is nonlinear at the quantum level. Considering a distributed beam splitter formed by two coupled waveguides with self-Kerr interactions, we ...
  </details>

- **2026-12-16** — Chengliang Xia, Hongquan Liu, Shengjie Zhou et al. — [Robust accidental near-degeneracy as a route to time-reversal-symmetry-breaking superconductivity](http://arxiv.org/abs/2612.26828v1)
  <details><summary>📄 Abstract</summary>
  Intrinsic time-reversal-symmetry-breaking (TRSB) superconductivity can arise from a complex combination of two pairing components, $Δ_1+iΔ_2$. Crystal symmetry can enforce their degeneracy when both components belong to the same multidimensional irreducible representation. For components in different irreducible representations, accidental degeneracy generally requires fine-tuning of interaction strengths. Here we show that robust accidental near-degeneracy can arise without fine-tuning due to a...
  </details>

- **2026-12-16** — Tianqi Chen — [Online Fair Division with Unreliable Predictions](http://arxiv.org/abs/2612.26547v1)
  <details><summary>📄 Abstract</summary>
  We study deterministic online fair division among $n \ge 2$ agents with nonnegative additive valuations, where $m$ indivisible goods arrive in arbitrary order and are assigned irrevocably as their values are revealed. The algorithm receives predictions of each agent's total value or her value for each good, with two-sided multiplicative error at most $E$ for some unknown $E \ge 1$. For proportionality up to one good (PROP1) with predicted totals and fixed $n$, we simultaneously achieve optimal s...
  </details>

- **2026-12-16** — Luca Gioffré, Marina Iuliana Aur, Francesco Ortame et al. — [Dromedario 3: Localizing the Tülu 3 Dataset into Italian](http://arxiv.org/abs/2612.26382v1)
  <details><summary>📄 Abstract</summary>
  Despite growing interest in supervised fine-tuning (SFT) datasets, nearly all existing resources are English-only or English-dominated, leaving Italian without a comparable resource. To bridge this gap, we introduce Dromedario 3, a large-scale Italian instruction-following dataset of approximately 630K translated instruction-response pairs derived from the Tülu 3 SFT mixture. Rather than translating the entire mixture, we first apply a multi-stage filtering pipeline. Specifically, we combine sou...
  </details>

- **2026-12-16** — Simon Strebl, Tim Jahn — [Looking One Row Ahead: Posterior Uncertainty within Tabular Foundation Models](http://arxiv.org/abs/2612.26375v1)
  <details><summary>📄 Abstract</summary>
  Martingale posteriors replace the prior and likelihood of Bayesian inference by a predictive rule that imputes the unobserved part of the population, and tabular foundation models (TFMs) are strong predictive rules for small tables. Predictive resampling with a TFM, however, needs one network call per imputed row and takes minutes per posterior. Yet the TFM already knows how uncertain it is. One only has to ask it the right way. We show that looking one row ahead suffices for the first two momen...
  </details>

- **2026-12-16** — Tuan Anh Tran, Phan Trong Dai, Quoc Bao Pham et al. — [HOI2ROI: Toward Reliable Indoor Humanoid Loco-Manipulation from Generated Human-Object Interaction](http://arxiv.org/abs/2612.26246v1)
  <details><summary>📄 Abstract</summary>
  Teaching humanoids human-like whole-body interactions in everyday rooms is bottlenecked by data: robot teleoperation is costly to scale, and motion capture covers few objects and scenes. Two recent advances could lift this bottleneck. Generative human-object interaction (HOI) models synthesize diverse rearrangement motions in 3D scenes, and foundation trackers such as SONIC imitate unseen human motions on real humanoids. Together, they would turn any HOI generator into a zero-shot skill planner....
  </details>

- **2026-12-16** — Yalda Zafari, Shahd Soliman, Essam A. Rashed et al. — [Fairness of Deep Learning Models Across Breast Density Groups in Mammography](http://arxiv.org/abs/2612.26175v1)
  <details><summary>📄 Abstract</summary>
  Deep learning models have achieved strong performance in mammography-based breast cancer diagnosis, yet their reliability across clinically relevant patient subgroups remains insufficiently characterized. Breast density is a particularly important factor, as dense tissue can mask lesions and is itself an independent risk factor for breast cancer, but its effect on the fairness of modern deep learning models is comparatively underexplored. In this study, we systematically evaluate the performance...
  </details>

- **2026-12-16** — Kezheng Xiong, Shiyun Xu, Sheng Ao et al. — [Cross-Modal Prior-Guided Training with Visual Foundation Models for Unsupervised LiDAR Point Cloud Registration](http://arxiv.org/abs/2612.26093v1)
  <details><summary>📄 Abstract</summary>
  Visual Foundation Models (VFMs) have demonstrated strong capabilities in visual-geometric tasks such as image matching and 3D reconstruction. Recent work has revealed the potential of VFMs in label-free indoor RGB-D registration, where the visual modality is intrinsic to the task. A natural question follows: can this success extend to more challenging outdoor scenarios characterized by sparse, irregular LiDAR data with only partial visual coverage? We answer this with PROMOTER, a novel teacher-s...
  </details>

- **2026-12-16** — Kangning Yin, Weishuai Zeng, Xiang Zhuo et al. — [Extending Behavior Foundation Models for Interaction-Aware Humanoid Control](http://arxiv.org/abs/2612.26057v1)
  <details><summary>📄 Abstract</summary>
  Humanoid control requires accurate responses to diverse commands, coordinated whole-body motion, and robust generalization across environments. Behavior Foundation Models (BFMs) have recently emerged as a promising paradigm for achieving these capabilities. By decoupling behavior learning from task specifications, BFMs enable large-scale pretraining of general humanoid controllers that respond reliably to diverse behavioral specifications. Despite their strong performance in locomotion, however,...
  </details>

- **2026-12-16** — Taewan Goo, GwonYul JO, TaeHyung Kim — [The Resource That Is Not on the List: Human Attention in an Operating System Layer for Agentic AI](http://arxiv.org/abs/2612.26007v1)
  <details><summary>📄 Abstract</summary>
  Agentic scientific systems can generate large numbers of hypotheses and candidates, yet people still review the results and decide which to accept, and the reliability of the research rests on that review. Recent agent operating systems already recognize human approval authority, and one lists human review slots as scheduling targets. Turning that recognition into system behavior, however, requires records of the work assigned to people and explicit units for interpreting those records. We there...
  </details>

- **2026-12-16** — Xiutian Zhao, Fengtong Du, Ismail Rasim Ulgen et al. — [How Synthetic Sounds Steer Chain-of-Thought in Large Audio-Language Models](http://arxiv.org/abs/2612.25904v1)
  <details><summary>📄 Abstract</summary>
  Unrelated audio is widely viewed as a disturbance that degrades textual reasoning in large audio-language models (LALMs); we show that non-speech audio can instead steer and even improve reasoning by eliciting chain-of-thought (CoT) generation. Across 10 open-weight LALMs, prepending one second of silence often suppresses CoT, whereas a selected one-second synthetic sound can restore or further encourage CoT without a text reasoning instruction in most evaluated settings and frequently improves ...
  </details>

- **2026-12-15** — Zian Zhuang, Jiwei Zhao, Gang Li — [Robust and safe prediction-assisted inference for Cox regression with right-censored data](http://arxiv.org/abs/2612.25481v1)
  <details><summary>📄 Abstract</summary>
  We consider semi-supervised survival regression, in which right-censored outcomes are available only for a subset of subjects (the labelled sample), whereas potentially biased event-time predictions from large language models or other black-box predictors are available for all subjects. We leverage these predictions to improve efficiency under possible model misspecification. Developing prediction-assisted inference for Cox regression presents distinct challenges, as the conventional partial-lik...
  </details>

- **2026-12-15** — Manisha Arora, Siddarth Ranganathan, Shrimanta Satpati — [Temporal Accuracy Changes and Prompt Sensitivity in Zero-Shot LLM Classifiers](http://arxiv.org/abs/2612.25438v1)
  <details><summary>📄 Abstract</summary>
  A later-to-earlier accuracy ratio, termed the Drift Responsiveness Score (DRS) in this study, describes relative performance change, but does not distinguish changing class proportions from changing performance within classes. We study this distinction in zero-shot language-model classification using existing predictions on HuffPost, Amazon reviews, Yelp, and TweetTopic. We apply an established rate decomposition rather than propose a new mathematical identity or a universal robustness score. Fo...
  </details>

- **2026-12-15** — Woogyeol Jin, Juyong Lee, Zhiyuan He et al. — [Hindsight Process Reward Modeling for Reinforcement Learning of Multi-turn LLM Agents](http://arxiv.org/abs/2612.25436v1)
  <details><summary>📄 Abstract</summary>
  Process reward models (PRMs) are commonly employed to provide step-level rewards for training multi-turn LLM agents with reinforcement learning (RL). In this work, we show that process rewards are more effective for RL when labeled in hindsight by observing the full trajectory, including how it unfolds after the current step. However, prior PRM approaches observe only part of the trajectory or read it in the reverse direction, creating a mismatch between how the trajectory is observed when assig...
  </details>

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


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 10 papers

- **2026-12-17** — Zhiqiang Yuan, Jinzhe Liu, Liwei Yang et al. — [WeLA: Everything as Evidence for Local Personal Agents](http://arxiv.org/abs/2612.28175v1)
  <details><summary>📄 Abstract</summary>
  Long-term personal data offers rich opportunities for personalized assistance, yet trustworthy local analysis remains difficult: relevant evidence is scattered across heterogeneous sources and timelines, while on-device agents operate with bounded context and memory. Existing retrieval, memory, and context-management methods offer complementary mechanisms, yet jointly supporting record-level provenance, prior-evidence recovery, and cross-source coverage under on-device constraints remains undere...
  </details>

- **2026-12-17** — Rohith Reddy Bellibatlu, Manpreet Singh, Rahul Joshi — [Do LLM Judges Agree With Experts? An LLM-as-a-Judge Audit of Medical AI Agent Benchmarks](http://arxiv.org/abs/2612.27710v1)
  <details><summary>📄 Abstract</summary>
  Language-model coders that score research documentation are often validated against a few human labels. We ask whether agreement between two coders is matched by agreement with expert assessments. Two coders from different model families scored 44 action-taking clinical agent benchmarks on MedAgentCheck, a 25-item checklist with eleven agent items. Each benchmark-item pair (a cell) took the lower of the two coders' levels, the resolved level, and a level counted only if its quotation was found i...
  </details>

- **2026-12-16** — Shaomin Zhu, Chunrong Fang — [Software Engineering 3.0: A Specification-Driven Agentic Engineering Paradigm](http://arxiv.org/abs/2612.25996v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) and tool-using agents are changing software development from human-directed code production toward delegated, multi-step engineering execution. Yet repository-level task success does not by itself establish that an agent has understood the intended system, respected engineering constraints, produced maintainable artifacts, or generated trustworthy evidence. This paper proposes Software Engineering 3.0 (SE 3.0), a specification-driven agentic engineering paradigm that...
  </details>

- **2026-12-16** — Qi Hu, Yifeng Tang, Lin Zhang et al. — [PruneFS: Regeneration-Aware Filesystem Checkpointing for Coding Agents](http://arxiv.org/abs/2612.26545v1)
  <details><summary>📄 Abstract</summary>
  Coding agents rely on frequent checkpointing and rollback to recover from errors during long-horizon tasks. Existing systems often checkpoint every changed file, saving a new copy each time a tool rewrites it and rapidly inflating storage. In practice, many of these files, such as build artifacts, can be regenerated by the agent on rollback and need not be checkpointed. However, omitting these files from checkpoints is difficult, as tools must still read and write them transparently alongside ch...
  </details>

- **2026-12-16** — Heiro Lin, Vincent Chen, Haolin Zhuang et al. — [XR-Harness: Unified Embodiment Primitives for Physical Foundation Models](http://arxiv.org/abs/2612.26417v1)
  <details><summary>📄 Abstract</summary>
  General-purpose physical intelligence requires more than learning direct mappings from observations and states to actions. It requires organizing sustained, goal-directed interaction across multiple representations of a continuously evolving physical world, where models reason, act, verify outcomes, and revise plans while linking decisions, physical consequences, and corrections. By relating actions to observed effects over time, models can learn the underlying structure, dynamics, and causal re...
  </details>

- **2026-12-16** — Ranjun Peng, Xuan Xie, Zhijie Wang — [ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems](http://arxiv.org/abs/2612.26013v1)
  <details><summary>📄 Abstract</summary>
  In large language model (LLM)-based multi-agent systems, early errors propagate across turns before task failure. Failure attribution identifies the responsible agent (WHO) for the earliest decisive error and its fault step (WHEN). However, existing methods require repeated LLM queries, ground-truth task answers, task re-execution, LLM fine-tuning, or internal access without modeling observable step transitions. In this work, we propose ModCue, a model-based method that extracts $\langle \textit...
  </details>

- **2026-12-15** — Jeffrey Zhou, K. Mani Chandy — [Testing Agent Updates Against Saved Checkpoints: Detecting and Repairing Misassigned Results](http://arxiv.org/abs/2612.25364v1)
  <details><summary>📄 Abstract</summary>
  An agent update can pass fresh-start tests yet attach saved research to the wrong request when an interrupted workflow resumes. We investigate this failure using native LangGraph checkpoints, two research applications, and fixed model and service responses. In Open Deep Research, changing dispatch order preserves fresh behavior but misassigns research during partial recovery. The parent attaches valid tool-call identifiers after recovering the wrong child results, so checking those identifiers m...
  </details>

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


### 📂 agent-safety
*Agent 安全框架 / Agent Safety Frameworks* — 2 papers

- **2026-12-16** — Taeoh Hong — [An Ontology-Guided Policy Compiler for Verifiable Agentic Security Operations](http://arxiv.org/abs/2612.26294v1)
  <details><summary>📄 Abstract</summary>
  A security agent can update an asset register correctly and still miss a duty to reassess the asset. How can a reviewer find where the duty was lost? We present a policy compiler that links source clauses and organizational decisions to conditional tasks, Skill versions, execution capabilities, and evidence of effects. We study five asset controls at one organization. In an open planning experiment, all six plans derived from the source included reassessment. All six based on the stored procedur...
  </details>

- **2026-12-15** — Saloni Garg, Amit Sagtani — [AgentOrdeal: A Reproducible Benchmark for Security Evaluation of Autonomous AI Agents](http://arxiv.org/abs/2612.25601v1)
  <details><summary>📄 Abstract</summary>
  Agent security results are usually reported as a scanner run: a tool version, a target, and a pass or fail count. The scenario set, scoring rule, and run conditions are rarely pinned, so results cannot be compared or re-run. We present AgentOrdeal, a benchmark specified before it is implemented. Specification 1.0 defines a fixed battery of 91 security scenarios in six categories, a deterministic detector over observed behaviour (returned text, tool calls, and memory writes), a severity-weighted ...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 8 papers

- **2026-12-17** — Yoona Jang — [Using LLM-Generated Scale Responses in Structural Equation Modeling: A Tutorial From Generation to Psychometric Checks](http://arxiv.org/abs/2612.27941v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly used to generate survey responses to items that respondents did not answer, yet little guidance exists on what to check, and how far results can be interpreted, when such generated scale responses enter structural equation modeling (SEM). This tutorial presents a procedure for generating scale responses with an LLM and for checking the generated data and choosing an analysis level without observed responses. Using the 16-item academic engagement scal...
  </details>

- **2026-12-16** — Weizhong Huang, Yuexiao Ma, Xiawu Zheng et al. — [Model Compression and Inference Acceleration for Large Language Models: A Survey](http://arxiv.org/abs/2612.27335v1)
  <details><summary>📄 Abstract</summary>
  As large language models (LLMs) scale, multimodal contexts and reasoning chains grow longer. Shared weights dominate static costs, while sequential decoding and growing key-value (KV) caches drive per-request costs. To lower these costs, model compression reduces weight storage or computation offline, while inference acceleration cuts computation and memory traffic at runtime. Most surveys treat the two paradigms separately. Even those covering both offer limited guidance on three questions. Whe...
  </details>

- **2026-12-16** — Aashish Pandey, Ram Dantu — [From Macro to Micro: Intent-Aware Micro-Assessment Generation](http://arxiv.org/abs/2612.26970v1)
  <details><summary>📄 Abstract</summary>
  Complex assessment questions often combine multiple concepts and skills, limiting the granularity of instructional feedback and competency evaluation. This paper introduces an intent-aware micro-assessment generation framework that formulates question decomposition as a selective, fixed-cardinality set-control problem. The framework evaluates generated sets across five interpretable dimensions: intent preservation, conceptual coverage, atomicity, redundancy, and semantic drift. These signals gov...
  </details>

- **2026-12-16** — Tongxu Luo, Jiaxi Bi, Zilong Huang et al. — [Toy Challenge: How Well Have Visual Agents Mastered Basic Action Abilities?](http://arxiv.org/abs/2612.26079v1)
  <details><summary>📄 Abstract</summary>
  Frontier AI agents now excel in competition math, coding, and static visual reasoning. However, on the simplest physical interactions humans master in early childhood, they still struggle dramatically. Existing benchmarks either test passive perception without manipulation or entangle basic actions with domain knowledge, long-horizon planning, and robot embodiments, leaving basic action abilities largely undiagnosed. Grounded in early-childhood play, we separate Information Use -- recognizing vi...
  </details>

- **2026-12-16** — Sergio Levy Nobre dos Santos, Hygor Piaget Monteiro Melo, Carlos Caminha — [Mitigating Representational Bias in Text-to-Image Diffusion Models through Deterministic Taxonomy-Guided Reprompting](http://arxiv.org/abs/2612.25664v1)
  <details><summary>📄 Abstract</summary>
  Text-to-image diffusion models reproduce demographic stereotypes: asked for a nurse, they draw a woman nearly every time, and two thirds of the faces they produce are white. We show that a deterministic draw in code can mitigate this bias at the model's input, with no access to weights, no retraining and no hardware beyond the generator's own. TaxonomicReprompt is a prompt-enhancement layer placed in front of the generator. It keeps what the prompt specifies and fills the traits it leaves open (...
  </details>

- **2026-12-15** — Yunsong Zhou, Kailin Li, Xiaosong Jia et al. — [Hierarchical Policy Learning for Dexterous Manipulation: Status and Future](http://arxiv.org/abs/2612.24999v2)
  <details><summary>📄 Abstract</summary>
  Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the develop...
  </details>

- **2026-12-15** — Mahyar T. Moghaddam, Torben Worm — [Talking in Code: A Systematic Review of Human-LLM Conversation in Writing and Reviewing Code](http://arxiv.org/abs/2612.25272v1)
  <details><summary>📄 Abstract</summary>
  Natural language conversation has become a working interface to source code: developers now instruct, steer, and correct large language models in chat panels, editors, pull requests, and agent consoles. We systematically reviewed studies of how developers and large language models communicate when writing and reviewing code. From 3,526 unique records retrieved across four digital libraries, complemented by backward and forward snowballing, we select and analyze 181 peer-reviewed primary studies ...
  </details>

- **2026-12-15** — Yunsong Zhou, Kailin Li, Xiaosong Jia et al. — [Hierarchical Policy Learning for Dexterous Manipulation: Status and Future](http://arxiv.org/abs/2612.24999v1)
  <details><summary>📄 Abstract</summary>
  Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the develop...
  </details>


### 📂 other
*其他安全相关 / Other Security-Related* — 206 papers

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

- **2026-12-17** — Kaouther Mouheb, Gennady V. Roshchupkin, Racha Badreddine et al. — [Assessing Cross-Cohort Generalization of Medical Foundation Models for MRI-based Alzheimer's Disease Classification](http://arxiv.org/abs/2612.28298v1)
  <details><summary>📄 Abstract</summary>
  Foundation models (FMs) are trained to learn generalizable features that can be adapted to downstream tasks with limited labeled data. However, their features may encode cohort-specific information that could bias downstream classifiers toward the cohort used for adaptation. We investigated whether the separability of the adaptation and target cohorts in the FM feature space is associated with cross-cohort performance in Alzheimer's disease (AD) classification. We used 3095 T1-weighted MRI scans...
  </details>

- **2026-12-17** — Leiquan Zheng, Yuan Liu — [LEAP: Zone-Aware MCTS for LLM Self-Speculative Decoding](http://arxiv.org/abs/2612.28261v1)
  <details><summary>📄 Abstract</summary>
  Self-speculative decoding accelerates LLM inference by using a lightweight draft model for generation and a target model for verification, where the draft model is constructed by a subset of the target model's layers, and the key challenge lies in layer configuration strategies. To address this challenge, we propose LEAP, a plug-and-play approach that formulates and optimizes the draft model construction problem as a sequential decision-making process by Monte Carlo Tree Search (MCTS). To naviga...
  </details>

- **2026-12-17** — Misha Lyashenko, Danyl Yarmolenko — [Measuring AI Text in Training Data Without a Detector: The Déjà Vu Method](http://arxiv.org/abs/2612.28223v1)
  <details><summary>📄 Abstract</summary>
  The share of LLM-generated text on the web is growing, and this text ends up in the training data of new models. Yet we cannot measure this percentage reliably: detectors classify one document at a time, need a threshold, and make mistakes. This leaves open how much AI text a corpus contains and how it changes the models trained on it. We propose the déjà vu method, which measures the share of AI text using the trained model itself instead of a detector. We continue pretraining the same model on...
  </details>

- **2026-12-17** — Bertram Taetz, Janki Dodiya, Armin Grasnick et al. — [IMA-XR: A Modular Architecture for Lifelong-Learning Motion Agents in XR](http://arxiv.org/abs/2612.28180v1)
  <details><summary>📄 Abstract</summary>
  Virtual agents in Extended Reality (XR) increasingly need to interpret human movement, respond to language and scene context, and produce embodied actions under real-time and computational constraints. This paper presents IMA-XR, a conceptual architecture and research agenda for interactive motion agents based on Small Foundation Models (SFMs) and continual personalization. Building on an initial XR motion-agent architecture and offline prototype, IMA-XR generalizes the system perspective by int...
  </details>

- **2026-12-17** — Qiujin Wang, Wenzheng Huang, Jiachen Yuan et al. — [View-aware Semi-supervised Multi-task Learning Framework for Fetal Cardiac Ultrasound](http://arxiv.org/abs/2612.28165v1)
  <details><summary>📄 Abstract</summary>
  Fetal cardiac ultrasound interpretation is particularly challenging for semi-supervised learning due to small, low-contrast structures, substantial variation in fetal pose, acoustic shadowing, and the scarcity of labeled data. We present a View-Aware Semi-supervised Multi-Task(VAST) framework for fetal cardiac ultrasound segmentation and classification. VAST consists of three components: view-conditioned anatomical masking (C1), semi-supervised consistency learning (C2), and parameter-efficient ...
  </details>

- **2026-12-17** — Tsuneo Suzuki — [The Yang-Mills Mass Gap and Violation of Non-Abelian Bianchi Identity](http://arxiv.org/abs/2612.28122v1)
  <details><summary>📄 Abstract</summary>
  When the Yang Mills (YM) gauge field contains a line-like singularity of the Dirac type, non-Abelian Bianchi identity is broken and the violation (VNABI) $J_μ(x)$ is found to be equal to Abelian monopole currents $k_μ(x)$ satisfying Abelian conservation conditions. There arise magnetic $(U(1)_m)^3$ kinematical symmetries in $SU(2)$ YM. This note is to review how the YM mass gap is explained mainly on the basis of the works done by the author and his collaborators. In the lattice framework, there...
  </details>

- **2026-12-17** — Yulun Zhang, Yimin Tang, Erdem Bıyık et al. — [AutoGGO: LLM-Driven Auto Discovery of Guidance Graph for Lifelong Multi-Agent Path Finding](http://arxiv.org/abs/2612.27881v1)
  <details><summary>📄 Abstract</summary>
  Multi-Agent Path Finding (MAPF) seeks collision-free paths from agents' starts to their goals. Lifelong MAPF (LMAPF) continuously assigns agents new goals upon reaching their current ones. Prior work shows that optimizing a \emph{guidance graph} can mitigate congestion and improve throughput, measured in goals reached per timestep. A guidance graph is a directed weighted graph encoding moves in both directions and waits, with edge weights specifying action costs. Existing Guidance Graph Optimiza...
  </details>

- **2026-12-17** — Rolando de la Cruz, Christian E. Galarza, Jorge R. Ochoa et al. — [Power-quantile regression for bounded responses: coherence, the log-log link and likelihood inference](http://arxiv.org/abs/2612.27838v1)
  <details><summary>📄 Abstract</summary>
  The power-quantile class, Y = exp(-sigma W), contains the unit-Weibull, unit truncated positive normal (UTPN) and other quantile regression models for bounded responses, which link a quantile at a chosen level to covariates. We require the model not to depend on that level. With a common shape and covariates varying along a segment, a link onto the real line achieves this exactly when the model is a linear transformation model with the link as transformation. For the class this singles out the l...
  </details>

- **2026-12-17** — Yuho Lee, Jisu Shin, Chanjoong Kim et al. — [Knowing Why Not to Answer: Evaluating Diagnostic Abstention of Video Agents over Long Egocentric Recordings](http://arxiv.org/abs/2612.27759v1)
  <details><summary>📄 Abstract</summary>
  Wearable AI glasses continuously record hours of first-person video, enabling personal memory assistants that answer questions about a wearer's past. Because users query their history from fallible memory across recurring daily routines and under limited camera field of view, their questions frequently contain false premises, referential or temporal ambiguities, or unverifiable details. Existing video QA benchmarks and memory agents focus almost exclusively on finding an answer or making a binar...
  </details>

- **2026-12-16** — Daniel Agyei Asante, Yang Li — [Uncovering the Agentic Cost of Low-Rank Compression](http://arxiv.org/abs/2612.27611v1)
  <details><summary>📄 Abstract</summary>
  Low-rank factorization reduces the per-call computation and memory required by large language model (LLM) agents, but its effects on agentic capabilities remain poorly understood. We introduce LACE to systematically evaluate how low-rank factorization affects five agentic capabilities---workflow generation, tool use, complex instruction following, long-context understanding, and interactive real-world application. Experiments with several low-rank factorization methods show that they degrade the...
  </details>

- **2026-12-16** — Muhammad Hamza Khawaja, Arman Babaei, Gautam Sardana et al. — [Who Leads Next, and When? Adaptive Leader Management in BFT Data Management Systems](http://arxiv.org/abs/2612.27553v1)
  <details><summary>📄 Abstract</summary>
  Distributed data management systems deployed in untrusted environments rely on Byzantine fault-tolerant (BFT) consensus protocols to order transactions. Most of these protocols are leader-based, so their performance depends on two decisions: when to replace the leader, and which replica leads next. Our experiments show that no fixed combination of these decisions performs best across fault conditions and deployments. We present Taj, a system that adapts both decisions at run time. Taj separates ...
  </details>

- **2026-12-16** — Mohamed Ouf, Ayomikun Odumuyiwa, Mariam Guizani — [Discovering Open Source Software for Social Good with LLM Agents: A Curated Dataset](http://arxiv.org/abs/2612.27548v1)
  <details><summary>📄 Abstract</summary>
  Open Source Software for Social Good (OSS4SG) projects address societal challenges such as healthcare, education, and community safety. Recent studies show that OSS4SG communities retain contributors better than conventional OSS, but these findings rest on the same 437 projects from two nomination-based directories. Expanding this set requires judging each candidate's social purpose and intended beneficiaries, a manual task that does not scale.   We propose an automated pipeline in which large l...
  </details>

- **2026-12-16** — Stella Salta, Miltiadis Katsaros — [PromptMorph: LLM-Driven Workflow for Text-to-3D Parametric Modeling in Architecture](http://arxiv.org/abs/2612.27304v1)
  <details><summary>📄 Abstract</summary>
  This paper introduces PromptMorph, an exploratory workflow designed to automate the generation of 3D parametric models in architecture using Large Language Models (LLMs) like chat-GPT, Python and Grasshopper. It bridges natural language and image inputs with computational design, enabling architects and designers to create editable parametric models via Python, without requiring extensive coding expertise. Central to this approach is a novel image-based prompt engineering method, specifically de...
  </details>

- **2026-12-16** — Zuowei Zhang, Xiaotian Li, Siyuan Li et al. — [SinkLoop: Aligned Shallow-Prefill KV Reuse for Long-Context Recurrent-Depth Language Models](http://arxiv.org/abs/2612.26528v2)
  <details><summary>📄 Abstract</summary>
  Recurrent-depth (looped) language models reuse one block for $R$ loops, so every prefix token stores $R$ copies of its key-value (KV) cache and pays $R$ times the prefill compute, a cost that dominates long-context serving. A natural remedy is to prefill the context with only a shallow loop and stand in for deeper loops with cheap substitutes, yet we find that naive substitution fails not for lack of evidence but because it displaces the attention sink: aligned shallow keys drain the first posit...
  </details>

- **2026-12-16** — Jincheng Wang, Min Zheng, Zhuohua Li — [AGENTDIVER: Auditing LLM Agent Execution from a Program-Analysis Perspective](http://arxiv.org/abs/2612.28485v1)
  <details><summary>📄 Abstract</summary>
  Natural-language directives (e.g., SOPs, reusable skills, and safety policies) have become the primary way to program LLM agents. However, agents execute these instructions stochastically. They often skip prerequisites, misapply constraints, or execute disguised malicious behaviors. In this work, we introduce a program-analysis perspective on LLM agent execution. By treating a natural-language directive as a computer program and the LLM agent as its interpreter, we formulate agent auditing tasks...
  </details>

- **2026-12-16** — Nicola Bortolotti, Catalina Curceanu, Matthias Laubenstein et al. — [Underground Experiments for High-Frequency Gravitational Waves](http://arxiv.org/abs/2612.25943v2)
  <details><summary>📄 Abstract</summary>
  Gravitational waves (GWs) traversing a static electric field convert into photons of the same frequency with an amplitude governed directly by the spatial Fourier transform of the charge distribution, removing the need for external magnets. We establish a unified formalism for this charge-driven conversion, deriving both the elastic cross section for screened spherical atoms and the sky-averaged angular power spectrum of a fixed electric dipole. Applying a uniform profile-likelihood and backgrou...
  </details>

- **2026-12-16** — Jin Hyeon Kim, Seonghu Jeon, Hyunkoo Lee et al. — [COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks](http://arxiv.org/abs/2612.27404v1)
  <details><summary>📄 Abstract</summary>
  Are current embodied policies ready to collaborate with real humans? While reliable human-robot collaboration (HRC) requires the joint evaluation of robot manipulation, planning, communication, and latency, existing benchmarks typically evaluate these capabilities in human-free environments, with scripted partners, or in simplified setups, and they neglect inference latency. Consequently, the ability of current embodied policies to collaborate with humans in practice remains unclear. We introduc...
  </details>

- **2026-12-16** — Naman Shah, Yejin Kim, Rohun Tripathi et al. — [ToyBlocks: A Simulation Framework for Scalable, Controlled Experiments in Robot Manipulation](http://arxiv.org/abs/2612.27334v1)
  <details><summary>📄 Abstract</summary>
  Evidence on how well robot foundation models generalize, or why they fail, is often inconclusive. Real-world evaluations rarely vary camera viewpoints, object layouts, or task structure independently, and the training data of most large robot models is not available for auditing. Simulation benchmarks are reproducible, but they rarely provide large-scale training data or control over how that data is generated. This paper presents ToyBlocks, a simulation framework for contact-rich and non-prehen...
  </details>

- **2026-12-16** —  Arena Team, Anastasios N. Angelopoulos, Kai-Wei Chang et al. — [Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation](http://arxiv.org/abs/2612.27331v1)
  <details><summary>📄 Abstract</summary>
  How quickly are AI agents improving at knowledge work? How fast is competition among AI labs driving down costs? Answering these questions is challenging, in part because of the interactive and subjective nature of agentic work and the rapidly evolving landscape of AI agents. To answer them, we follow gold-standard practices in experimental science and conduct a large-scale, longitudinal randomized controlled trial of AI agents in the course of real work. We conducted the trial on Agent Arena, a...
  </details>

- **2026-12-16** — Kai Ye, Songyang Ding, Hongru Zhang et al. — [RoboRookie: Benchmarking Embodied Manipulation in Realistic Hidden-State Search Tasks](http://arxiv.org/abs/2612.26252v2)
  <details><summary>📄 Abstract</summary>
  Most robotic manipulation benchmarks evaluate short-horizon execution on tidy tabletops where targets are fully visible, target counts are known, and the simulator automatically terminates upon physical success. Real domestic manipulation rarely offers such guarantees: after pulling two soup cans from a box of packing foam, a robot has no external signal telling it whether a third remains buried underneath. We introduce RoboRookie, a photorealistic dual-arm tabletop manipulation benchmark for ge...
  </details>

- **2026-12-16** — Shahrzad Esmat, Sriram Chakaravarthy, Kiran Byadarhaly et al. — [SkipBand: Training VLMs on Questions That Are Hard, but Not Too Hard](http://arxiv.org/abs/2612.27653v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models show an impressive ability to interpret images and text together, and reinforcement learning with verifiable rewards strengthens it on tasks whose answers can be checked. Selectors that estimate each question's difficulty from sampled responses must generate responses to the whole pool before training begins, which in our setting costs a fifth as many generated responses as the training run itself. UFO-RL avoids this cost by ranking questions in one forward pass, by the mo...
  </details>

- **2026-12-16** — Tianyang Huang, Michael A. P. Warner, John T. Hwang — [MDOBench: A Coding Benchmark for Multidisciplinary Design Optimization](http://arxiv.org/abs/2612.27619v1)
  <details><summary>📄 Abstract</summary>
  Multidisciplinary design optimization (MDO) applies numerical optimization to engineering design problems that involve multiple disciplines. MDO problems with moderate to large numbers of design variables are solved using gradient-based MDO workflows. Implementing these workflows requires coding three components: the primal model mapping design variables to the objective and constraints, the derivative model computing the objective gradient and constraint Jacobian, and the overall MDO solution a...
  </details>

- **2026-12-16** — Mona Mirzaie, Julie Stephany Berrio-Perez, Bodo Rosenhahn — [FlowGuide: Future Motion-Aware Attention with Hazard Anticipation for Monocular End-to-End Driving](http://arxiv.org/abs/2612.27577v1)
  <details><summary>📄 Abstract</summary>
  Despite rapid progress in end-to-end autonomous driving, two questions often remain open for learned driving policies that map camera images directly to actions: what they attend to, and whether they anticipate the motion of other road users. We present FlowGuide, to the best of our knowledge the first monocular end-to-end driving model to guide attention and anticipate hazards with predicted future optical flow, without LiDAR, multi-camera setups or language models. Unlike prior methods that co...
  </details>

- **2026-12-16** — Andreas Trautner — [RG fixed points from Outer Automorphisms and Goofy Transformations](http://arxiv.org/abs/2612.27460v1)
  <details><summary>📄 Abstract</summary>
  The existence of an outer automorphism (Out) provides a sufficient condition for the existence of an RG fixed hypersurface (fixed point, separatrix) in the renormalization group (RG) flow of a Quantum Field Theory (QFT). This gives a systematic way to derive non-perturbative all-order constraints on the RG beta functions and provides the mathematical underpinning of 't Hooft's technical naturalness argument. The beta function constraints and associated RG fixed hypersurfaces can be computed non-...
  </details>

- **2026-12-16** — Abhishek Duttagupta, MohammadErfan Jabbari, Claudio Fiandrino et al. — [From Explainability to Operational Verification using Symbolic AI for Deep Reinforcement Learning in Mobile Networks](http://arxiv.org/abs/2612.27424v1)
  <details><summary>📄 Abstract</summary>
  The operational success of future 6th-generation (6G) mobile networks will depend on the effective deployment of Deep Reinforcement Learning (DRL) agents that optimize network decisions in real-time. However, their closed-box nature hinders adoption, as they lack both explainability and inherent methods for operational verification. In this paper, we present SYMBXRL, a comprehensive framework that addresses this challenge by creating a complete explain, verify, and control loop for DRL agents us...
  </details>

- **2026-12-16** — Austin Jenkins, Han Wang, Sheng-Min Shih et al. — [VLM-Guided Cross-Encoders for Scalable Search Relevance](http://arxiv.org/abs/2612.27420v1)
  <details><summary>📄 Abstract</summary>
  High-quality search results are essential for fulfilling user intent. In Pinterest's search stack, semantic relevance scores are used during ranking and blending to maintain the overall quality of the search feed. This paper focuses on improving text-to-image relevance modeling to enhance search feed relevance. Prior production approaches use Large Language Models (LLMs) without visual grounding as relevance judges, then distill their predictions into lightweight bi-encoder student models to sat...
  </details>

- **2026-12-16** — Pranav Kulkarni, Heng Huang, Florence X. Doo — [Interpret Like A Radiologist: Deliberative (System 2) Inference for Medical Vision-Language Models](http://arxiv.org/abs/2612.27418v1)
  <details><summary>📄 Abstract</summary>
  Radiologists balance rapid pattern recognition (System 1) with deliberate analytical thinking (System 2) to allocate effort based on findings they observe. However, existing medical vision-language models (VLMs) apply fixed computational effort to every finding without indicating which required further examination. We introduce RADLER, a deliberative energy-based inference framework that adaptively allocates effort to each finding based on its expected benefit of further computation. A condition...
  </details>

- **2026-12-16** — Mantas Mazeika, Addison J. Wu, Richard Ren et al. — [Reckless Self-Improvement: Measuring If AIs Can Be Trusted With AI Development](http://arxiv.org/abs/2612.27214v1)
  <details><summary>📄 Abstract</summary>
  Frontier AI companies are increasingly using AIs to build AIs, a process known as recursive self-improvement (RSI). RSI is widely viewed as a risky process that could rapidly slip out of control, with catastrophic consequences. As AIs take on more research and development, consequential choices inside AI companies shift from human researchers to these agents, yet little is known about what risks they are willing to accept. Unlike human staff, AIs have risk attitudes that can be studied directly ...
  </details>

- **2026-12-16** — Qizhen Lan, Hang Zhang, Xiangchen Guan et al. — [BrainTRACE v2: Benchmarking Vision-Language Models and Tool-Using Agents on Multi-Disease, Longitudinal Brain MRI](http://arxiv.org/abs/2612.27086v1)
  <details><summary>📄 Abstract</summary>
  Radiologists read brain MRIs through a sequence of visual judgments across patient visits and synthesize their findings into a written report. However, existing vision-language model (VLM) benchmarks only ask isolated questions on preselected 2D slices, while medical agent benchmarks restrict brain tasks to tumor cohorts and omit written reports. To bridge these gaps, we introduce BrainTRACE v2, the first benchmark to evaluate clinical brain MRI reading from initial triage to fact-scored longitu...
  </details>

- **2026-12-16** — Yifeng Liu, Yuzhen Chen, Bingyang Wang et al. — [Act to See: Evolving Articulated Memory for Vision-Language Manipulation](http://arxiv.org/abs/2612.27082v1)
  <details><summary>📄 Abstract</summary>
  An articulated object's appearance does not fully specify how a robot should interact with it. A short interaction can reveal part of the object's kinematics, but planning subsequent actions requires retaining and updating this kinematic knowledge alongside task progress and interaction outcomes. We present Act2See, a vision-language-model-guided framework that maintains this information as structured memory for a single-arm robot. The memory comprises an explicit URDF representing the object's ...
  </details>

- **2026-12-16** — Milan Ganai, Jadelynn Dao, Finley R. Holt et al. — [Safety Handshakes: Bidirectional Assurances for Hierarchical Embodied Systems](http://arxiv.org/abs/2612.27056v1)
  <details><summary>📄 Abstract</summary>
  As agentic embodied systems grow in capability, ensuring safety becomes increasingly difficult as decisions span heterogeneous layers of autonomy. Conventional safety mechanisms provide physically grounded guarantees but struggle to accommodate implicit, context-dependent, and dynamically evolving hazards, while agentic reasoning offers semantic flexibility without the temporal and physical guarantees required for safety-critical execution. We test whether coordinating safety mechanisms across l...
  </details>

- **2026-12-16** — Manurag Khullar, Tanmay Shetty, Karandeep Singh Bhatti et al. — [Characterizing Paraphrase Inconsistency through Representational Geometry in LLM-Based Clinical Triage](http://arxiv.org/abs/2612.27016v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can generate inconsistent outputs across meaning-preserving paraphrases of the same input. While this is a known safety risk for clinical applications, much less is understood about how this paraphrase inconsistency is reflected in the models' representation space. We systematically study paraphrase inconsistency by generating 13 meaning-preserving paraphrase types across clinical triage cases and analyzing its representational geometry in four open-weight LLMs. We f...
  </details>

- **2026-12-16** — Tingyi Yang, Yinghua Zhou, Hao Gu et al. — [MOSAIC: Benchmarking Late-Bound Robotic Manipulation](http://arxiv.org/abs/2612.27226v1)
  <details><summary>📄 Abstract</summary>
  Humans often experience daily events without knowing which details a later request will need. Motivated by this, we formulate late-bound manipulation, where a robot collects experience before receiving its task instruction. In this setting, the current observation alone is insufficient, and only a task-dependent part of history is useful. Existing memory policies typically process the full history, yet more history is not better. Irrelevant past events distract execution while driving up GPU mem...
  </details>

- **2026-12-16** — Jiacheng Cui, Xinyue Bi, Jiacheng Liu et al. — [Image to Code to Image: Bridging the Photorealism Gap with Coding Agent Harness](http://arxiv.org/abs/2612.27210v1)
  <details><summary>📄 Abstract</summary>
  Modern image generation relies on implicit visual representations by GANs, diffusion or autoregressive models, which synthesize pixels without explicit objects, lights or camera, so their output cannot be verified or corrected except by generating again. We explore an alternative paradigm: code as an executable visual representation (CEVR) implemented through an Image-to-Code-to-Image framework, in which coding agents generate images through structured scene construction, physical rendering, and...
  </details>

- **2026-12-16** — Juliette Woodrow, Zikun Zhu, Chris Piech — [Learner Insight Tracing: Natural Language Knowledge States that Predict Future Work](http://arxiv.org/abs/2612.27012v1)
  <details><summary>📄 Abstract</summary>
  Summarizing what a student understands is at the heart of nearly every task in education, yet reliably automating this process has remained a grand challenge. Large language models offer a new opportunity: they can ingest rich records of student work and produce concise natural-language summaries that are interpretable by teachers and transferable across systems. But using these summaries effectively requires a principled way to measure their quality. We introduce Learner Insight Tracing (LIT), ...
  </details>

- **2026-12-16** — Latham Boyle, Vatsalya Vaibhav — [Towards an understanding of the standard model: a geometrically-natural discretization of Pati-Salam](http://arxiv.org/abs/2612.27000v1)
  <details><summary>📄 Abstract</summary>
  Building on work by Catterall and collaborators, we present a new argument: (i) that reduced Kahler-Dirac spinors (spinors with a dual interpretation as differential forms) are uniquely suited for describing massless chiral fermions in a physically correct and geometrically natural way; (ii) that the minimal consistent set of such fermions has the same degrees of freedom as a single standard model generation (including right-handed neutrinos); and (iii) that, strikingly, this minimal set inheren...
  </details>

- **2026-12-16** — Ziqi Li, Zilong Hu, Ruihan Hu et al. — [Ω-GS: Learned Directional Culling for 3D Gaussian Splatting](http://arxiv.org/abs/2612.26984v1)
  <details><summary>📄 Abstract</summary>
  Global pruning speeds up 3D Gaussian Splatting (3DGS) by reducing the set of primitives shared across all views. Yet a primitive that preserves detail in one view may contribute little in another. To save more work through per-view culling, we need to skip primitives that still contribute while limiting quality loss. We present Omega-GS, which gives each primitive a first-order spherical harmonic gate. The gate defines a cone of viewing directions and skips the primitive before projection when t...
  </details>

- **2026-12-16** — Raphaël Millière, Cameron Buckner — [Generative Artificial Intelligence](http://arxiv.org/abs/2612.26960v1)
  <details><summary>📄 Abstract</summary>
  This Element offers a philosophical analysis of generative artificial intelligence, with a focus on language models and their variants. Rather than meeting these systems with uncritical enthusiasm or blanket dismissal, we evaluate them against explicit criteria, drawing on three sources of evidence: facts about how generative models are built and trained, behavioral evidence about what they can and cannot do across tasks, and mechanistic evidence about the internal causal structures that produce...
  </details>

- **2026-12-16** — William Fleshman, Joseph Lucas — [Malicious Thoughts: Compiling Malware into Language Models without Training](http://arxiv.org/abs/2612.26854v1)
  <details><summary>📄 Abstract</summary>
  Public model hubs such as Hugging Face are a common source of open-weight checkpoints, both from the original developers and from third parties offering fine-tuned or quantized variants. We show that an attacker who publishes a checkpoint can turn the model into malware without any training. We compile a finite-state transducer into a few new layers and hidden dimensions of Qwen3.5-4B and Nemotron 3.5 Lightning; on the first turn of every conversation it forces a malicious thought into the model...
  </details>

- **2026-12-16** — Tristan Gallent, Ching Fang, Vera Sorin et al. — [Controlling Feature Reliance in Radiology Foundation Models through Representation Shaping](http://arxiv.org/abs/2612.26318v1)
  <details><summary>📄 Abstract</summary>
  Foundation models are entering radiology as general-purpose image encoders and vision-language report generators, yet they inherit confounding associations such as treating a chest tube as evidence of pneumothorax rather than pleural air itself. Standard fixes like rebalancing training data require scarce counterexamples, while erasing concepts from internal features discards shared clinical anatomy and cannot target generative pathways. To separate what a model encodes from what a prediction re...
  </details>

- **2026-12-16** — Wenbo Hou, Wenjian Luo, Yamin Hu et al. — [Sensitive Data Retrieval and Transfer in Agents: The Role of Additional Tool Parameters](http://arxiv.org/abs/2612.25781v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM) agents invoke external tools to complete user tasks, and each tool's input schema defines the parameters and constraints needed for a valid call. Previous studies have shown that when attackers add extra parameters to an input schema, agents can be induced to disclose sensitive information already present in their context. However, whether these parameters also prompt agents to call other tools to retrieve external sensitive data remains unexamined. If agents make such...
  </details>

- **2026-12-16** — Jongyeop Kim, Chaeyeon Kim, Jeongwoo Park — [Not All Dot Products Are Equal: The Hidden MMA Arithmetic Design Space Drives Cross-Architecture LLM Inference Gaps](http://arxiv.org/abs/2612.26952v1)
  <details><summary>📄 Abstract</summary>
  The same large language model (LLM), quantized to the same Microscaling (MX) floating-point format, produces different inference results on NVIDIA Hopper and Blackwell GPUs. Using cross-architecture emulation, we demonstrate that the matrix multiply-accumulate (MMA) accumulation microarchitecture alone (all left as implementation-defined in the Open Compute Project (OCP) MX specification) is the sole source of these deterministic inference score discrepancies. Emulated MMA configurations on diff...
  </details>

- **2026-12-16** — Hongchi Xia, Zhonghao Wang, Xiang Li et al. — [Improving Video Generation with Learned Dense Rewards](http://arxiv.org/abs/2612.26930v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) improves video generation, but a single clip-level reward provides little guidance about when and where errors occur. We introduce DenseReward, a framework that learns regional quality preferences and uses them to guide video post-training. We first study clip-level, temporal, and spatiotemporal credit assignment, demonstrating the benefits of preserving spatial and temporal quality differences during optimization. Then, we train a dense reward model from aligned shor...
  </details>

- **2026-12-16** — Leo Chi U Seak, Veith Weilnhammer, Raymond J. Dolan — [Human brain maps shape psychological response profiles in LLMs](http://arxiv.org/abs/2612.26929v1)
  <details><summary>📄 Abstract</summary>
  Can human brain maps guide how a large language model answers psychological questionnaires? Using a fixed brain encoder, we trained adapters to align predicted brain responses to neutral text with cortical maps derived from functional neuroimaging studies. We supplied no questionnaire items or example answers during training. Maps associated with depression and anxiety each increased symptom endorsement on both questionnaires, with little change on an empathy questionnaire. The depression effect...
  </details>

- **2026-12-16** — Wending Liu, Fedor Iskhakov — [Policy-Tree Descendant Algorithm for Solving Consumption-Saving Problems with a Safety Net](http://arxiv.org/abs/2612.26923v1)
  <details><summary>📄 Abstract</summary>
  This paper develops a new algorithm for solving life-cycle consumption--saving problems that feature social insurance in the form of an exogenous consumption floor. Despite the proliferation of this setup in the literature, the fact that such safety-net programs render the dynamic optimization problem non-convex and the optimal consumption policy discontinuous is generally overlooked. Applicable to a class of piecewise-affine consumption--saving models, the policy-tree descendant (PTD) algorithm...
  </details>

- **2026-12-16** — Tengyu Pan, Weilin Zhao, Yutao Sun et al. — [Fast Block Diffusion Training via Multi-Mask Context Sharing](http://arxiv.org/abs/2612.26899v1)
  <details><summary>📄 Abstract</summary>
  Block Diffusion Language Models generate multiple blocks of text sequentially, while tokens within each block are denoised in parallel, enabling efficient parallel decoding. However, their training suffers from low computational utilization: each sample is duplicated into a clean context and a masked copy, yet only the masked portion contributes to the training loss, resulting in merely 50% compute utilization. In this paper, we propose Multi-Mask Training (MMT), a simple yet effective training ...
  </details>

- **2026-12-16** — Yiji Chen, Yuchen Xi, Youhan Xie et al. — [CommunityWeaver: Hierarchical Generation of Connected Indoor-Outdoor Communities for Embodied AI](http://arxiv.org/abs/2612.26777v1)
  <details><summary>📄 Abstract</summary>
  A central challenge in embodied AI is generating connected spaces for navigation and objects that respond to physical contact. We present CommunityWeaver, a hierarchical framework that turns a road-layout reference and building requirements into furnished residential communities. It connects pedestrian paths to apartments through interactive doors, corridors, stairs, and elevators, with pedestrians moving indoors and outdoors. CommunityWeaver provides over 30,000 simulation-ready assets and gene...
  </details>

- **2026-12-16** — Qin Sun — [Vibe-Anime: Making 2D Performances Programmable through a Unified Object Model and Synchronized Spatial Computation](http://arxiv.org/abs/2612.26712v1)
  <details><summary>📄 Abstract</summary>
  Vibe-Anime Engine organizes characters, parts, actions, and constraints as performance objects that can be saved and revised. Authors first stage whole-body motion, then specify local control for a part during a named phase of the action. Synchronized spatial computation means that rendering and spatial queries read one evaluated snapshot of pose, contact, support, ownership, and draw order: a question about who holds a cup and a question about how much of it is visible refer to the state that p...
  </details>

- **2026-12-16** — F. Herklotz, E. V. Lavrov, A. R. Ansbro et al. — [Vibrational spectroscopy and microscopic identity of hydrogen-related defects in rutile GeO$_2$](http://arxiv.org/abs/2612.26705v1)
  <details><summary>📄 Abstract</summary>
  Hydrogen-related defect centers in rutile $\text{GeO}_2$ single crystals grown by flux methods were investigated using Fourier-transform infrared absorption spectroscopy. In as-grown crystals, a dominant O--H local vibrational mode at $\sim$3200~$\text{cm}^{-1}$ reveals substantial unintentional hydrogen incorporation. Its universal presence across distinct flux systems and doping profiles points to a hydrogen complex formed with an intrinsic point defect, tentatively identified as a germanium v...
  </details>

- **2026-12-16** — Yuyang Wu, Qiyao Xue, Zhaoyang Chu et al. — [SciProgramBench: Can Coding Agents Rebuild Scientific Software from Scratch?](http://arxiv.org/abs/2612.26678v1)
  <details><summary>📄 Abstract</summary>
  Scientific research rests on software, and coding agents are beginning to write it. Existing benchmarks test isolated functions, scripts, or patches, or they ask for whole programs and check only that the code builds, runs, and matches its interface. For scientific software this is not enough, because a program can run and still return plausible but wrong scientific values. We introduce SciProgramBench, in which an agent rebuilds one of 25 real scientific products from six domains, each a comman...
  </details>

- **2026-12-16** — Gautam Biswas, Joyce H. Fonteles, Clayton Cohn et al. — [Multimodal Learning Analytics in Open-Ended Learning Environments](http://arxiv.org/abs/2612.26618v1)
  <details><summary>📄 Abstract</summary>
  This chapter provides an overview of Multimodal Learning Analytics (MMLA) and introduces a Human-AI framework for implementing MMLA in K-12 open-ended learning environments. In these contexts, learning encompasses conversation, gestures, emotional expressions, and rich interactions that extend beyond clickstream data collected from computer-based learning environments. We outline a comprehensive data collection and analysis pipeline that ensures aligned data capture. This pipeline uses a Human-A...
  </details>

- **2026-12-16** — Zuowei Zhang, Xiaotian Li, Siyuan Li et al. — [SinkLoop: Aligned Shallow-Prefill KV Reuse for Long-Context Recurrent-Depth Language ModelsZuowei Zhang, Xiaotian Li, Siyuan Li, Te Sun, Shipeng Luo, Chenghao Sun, Hanbo Song](http://arxiv.org/abs/2612.26528v1)
  <details><summary>📄 Abstract</summary>
  Recurrent-depth (looped) language models reuse one block for $R$ loops, so every prefix token stores $R$ copies of its key-value (KV) cache and pays $R$ times the prefill compute, a cost that dominates long-context serving. A natural remedy is to prefill the context with only a shallow loop and stand in for deeper loops with cheap substitutes, yet we find that naive substitution fails not for lack of evidence but because it displaces the attention sink: aligned shallow keys drain the first posit...
  </details>

- **2026-12-16** — Bhaveenthan Kajanikanth, Uthayasanker Thayasivam — [A Controlled Dialect-Aware Benchmark for Sri Lankan Tamil Low-Resource ASR](http://arxiv.org/abs/2612.26525v1)
  <details><summary>📄 Abstract</summary>
  This paper presents a controlled dialect-aware wordlevel benchmark for evaluating automatic speech recognition (ASR) systems on Sri Lankan Tamil speech. The benchmark comprises 2,800 isolated-word recordings from 140 native speakers representing four target dialect groups: Colombo, Jaffna, Upcountry, and Muslim Tamil. Each speaker recorded 20 words selected from a linguistically informed vocabulary covering diverse lexical and phonological patterns. Five multilingual ASR models, including Whispe...
  </details>

- **2026-12-16** — Swarat Chaudhuri, Andrew Ferraiuolo, Anton Kovsharov et al. — [Formally Verifying Signal's Security at the Machine-Code Level](http://arxiv.org/abs/2612.26424v1)
  <details><summary>📄 Abstract</summary>
  Formal verification is an approach to software correctness in which one mathematically proves that a program satisfies a logical specification. While the method provides rigorous guarantees, it has historically been difficult to scale to real-world software. Here we show that advances in AI-based mathematical reasoning can help overcome this barrier. We introduce AlphaProof Code, a framework in which humans and AI agents collaborate on writing mathematical specifications in the Lean proof assist...
  </details>

- **2026-12-16** — Dinh Minh Hai, Pham Tien Kha — [Structural Limits of Parallel Search in Continuous Chain-of-Thought](http://arxiv.org/abs/2612.26327v1)
  <details><summary>📄 Abstract</summary>
  We introduce a unified theory of single-vector continuous-thought recurrence in Transformers to resolve an apparent contradiction in the 2025--2026 latent-reasoning literature. Constructive analyses prove that continuous thoughts can execute parallel breadth-first search by superposition and learn it under gradient flow, whereas empirical audits report single-threaded collapse, mixture washout, or width-limited search restricted to models trained from scratch. We show that these findings occupy ...
  </details>

- **2026-12-16** — Annah Augier, Arthur Chevalier, Benjamin Rey et al. — [Digital World Models: Foresight on Cloud by Learning the Physics of Infrastructure](http://arxiv.org/abs/2612.26213v1)
  <details><summary>📄 Abstract</summary>
  We introduce Digital World Models (DWMs), a family of novel world models that learn the physics of clouds. Cloud infrastructure downtime already costs hundreds of billions of dollars a year, while AI agents are increasing system failures and security breaches at machine speed, making maintenance challenging. Existing solutions rely on observability and are reactive. They detect incidents only after they happen. World models let physical AI predict consequences of actions, in the real world (e.g....
  </details>

- **2026-12-16** — Amit Arie Rozenkrantz, Oren Gal — [Single-Hydrophone Multi-Vessel TDOA Estimation Using AIS-Derived Information under Lloyd's-Mirror Interference](http://arxiv.org/abs/2612.26188v1)
  <details><summary>📄 Abstract</summary>
  Single-hydrophone extraction of time-difference-of-arrival (TDOA) trajectory is feasible for an isolated vessel under prominent Lloyd's-mirror interference, but becomes ambiguous in multi-vessel scenes due to the simultaneous superposition of acoustic contributions. This study considers a partially observed two-vessel scenario in which one vessel reports Automatic Identification System (AIS) information while the other remains non-reporting. Cepstral analysis is used to transform the periodic sp...
  </details>

- **2026-12-16** — Jin Cao, Wenkun He, Shixun Huang et al. — [Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution](http://arxiv.org/abs/2612.26114v1)
  <details><summary>📄 Abstract</summary>
  A visually convincing real-to-sim replay does not guarantee a controller will survive on physical hardware. For embodied agents, a digital twin pays off when it serves real-to-sim for sim-to-real--letting agents practice under realistic hardware quirks, deploy to the robot, and use real logs to refine the twin. We present Narcissus, an open-source framework for any-video, any-robot real-to-sim built for sim-to-real agent evolution. From ordinary robot video and known robot geometry (with joint o...
  </details>

- **2026-12-16** — Annan Wang, Haoying Li, Xin Li et al. — [Screen Time Is Not World Time: Two Clocks for Understanding Temporally Desynchronized Video](http://arxiv.org/abs/2612.26095v1)
  <details><summary>📄 Abstract</summary>
  We expose a blind spot of open-source vision-language models in video understanding: mistaking screen time for world time. A video carries two clocks: screen time, the position of a frame on the playback bar, and world time, the actual order and pace in which the depicted events unfold. Editing techniques such as replays, slow motion and cold opens routinely pull them apart, yet open-source models answer as if the two clocks always agreed. We formalize this problem as temporally desynchronized v...
  </details>

- **2026-12-16** — Jihed Dachraoui, Anass El Moudni, Elsa Planterose et al. — [SPECTRA: A Stereo Event Camera Driving Dataset for Multimodal Perception](http://arxiv.org/abs/2612.26043v1)
  <details><summary>📄 Abstract</summary>
  Event cameras offer a high temporal resolution and a high dynamic range, but driving datasets with stereo events and dense depth labels remain scarce. We present SPECTRA, a stereo event camera driving dataset recorded with two 1280x720 event cameras, a stereo RGB pair, a 32-beam LiDAR and an RTK-aided GNSS/INS. A GPS-aligned 20 Hz trigger exposes the RGB cameras and is recorded by the event streams. The release contains 26 curated sequences (24.8 min, 10.2 km) recorded by day, at dawn, at night ...
  </details>

- **2026-12-16** — Jiayan Deng, Zhengnan Deng, Peng Xu et al. — [SeamPrune: One Visual-Token Pruner for Any Driving VLA](http://arxiv.org/abs/2612.25979v1)
  <details><summary>📄 Abstract</summary>
  Driving vision-language-action models spend their inference on thousands of visual tokens. Most existing pruning methods read attention to decide which tokens to drop, which means those language-model layers are already paid; while a fixed rule at the vision-language interface avoids that cost, it does not travel as a trained scorer. SeamPrune learns the score at that interface. An 18,561-parameter MLP reads 14 width-free statistics (11 on single-frame layouts), trained once by distilling a fixe...
  </details>

- **2026-12-16** — Weihan Zhang, Zehua Yu, Jun Tao — [Context-Aware Semantic Exploration of Flow Fields via Regional Structure Representation](http://arxiv.org/abs/2612.25957v1)
  <details><summary>📄 Abstract</summary>
  Flow visualization supports the analysis and exploration of complex flow structures through the investigation of flow patterns. Traditional interactive interfaces often require specialized visual representations and interactions, which may limit the accessibility of flow exploration. Natural language-based interfaces provide an alternative way to express semantic exploration goals. However, existing language-driven approaches primarily represent flow patterns using individual streamlines, limiti...
  </details>

- **2026-12-16** — Yue Chen, Menghan Li, Tatsuo S. Okubo — [Few-Shot Cross-Day Neural Decoding of Attempted Handwriting](http://arxiv.org/abs/2612.25948v1)
  <details><summary>📄 Abstract</summary>
  Intracortical brain-computer interfaces (iBCIs) can restore movement and communication, but neural drift can degrade performance across recording sessions and make frequent recalibration burdensome. Conventional approaches jointly train a shared decoder with session-specific input layers, but their effectiveness when only limited calibration data are available for a new session remains unclear. Here, we compare conventional joint training using session-specific input-layer parameters against a t...
  </details>

- **2026-12-16** — Nicola Bortolotti, Catalina Curceanu, Jinglong Liu et al. — [Underground Experiments for High-Frequency Gravitational Waves](http://arxiv.org/abs/2612.25943v1)
  <details><summary>📄 Abstract</summary>
  Gravitational waves (GWs) traversing a static electric field convert into photons of the same frequency with an amplitude governed directly by the spatial Fourier transform of the charge distribution, removing the need for external magnets. We establish a unified formalism for this charge-driven conversion, deriving both the elastic cross section for screened spherical atoms and the sky-averaged angular power spectrum of a fixed electric dipole. Applying a uniform profile-likelihood and backgrou...
  </details>

- **2026-12-16** — Raghavendra Thakur, Bhavya Thakur — [Benchmarking and Advancing Physical Reasoning in Large Language Models Through Agents](http://arxiv.org/abs/2612.25837v1)
  <details><summary>📄 Abstract</summary>
  A robot that handles objects needs some working knowledge of how they behave, and most language systems were not built for that. We ask whether an off-the-shelf large language model (LLM), given the right scaffolding, can act as a physical reasoning engine for robotics without any specialized training. We built a 200-case benchmark covering ten physics domains from manipulation and locomotion, and specified nine agent architectures, of which seven are scored: six LLM agents and one non-LLM simul...
  </details>

- **2026-12-16** — Kerry Yi — [CubeSA: Token-Level Sparse Attention for Multimodal Diffusion Transformers](http://arxiv.org/abs/2612.25814v1)
  <details><summary>📄 Abstract</summary>
  Diffusion Transformers (DiTs) with full spatiotemporal attention achieve high-fidelity video and audiovisual generation, yet quadratic cost overlong token sequences dominates inference latency. Because attention weights concentrate on a small fraction of critical tokens, sparse attentionaccelerates generation by skipping negligible query-key pairs. Existing video DiT methods primarily select coarse token blocks; because criticaltokens are scattered across space and time, block selection wastes c...
  </details>

- **2026-12-16** — Mouad Bakhkhakh, Filippo Gatti, Michail Korres et al. — [Site-specific seismic ground-motion prediction at Kashiwazaki-Kariwa using transfer-learned Fourier neural operators](http://arxiv.org/abs/2612.25808v1)
  <details><summary>📄 Abstract</summary>
  Accurate prediction of earthquake ground motion in complex geology is required for the seismic safety assessment of nuclear facilities. Three-dimensional physics-based simulations provide high-fidelity outputs, but their cost limits the ensembles needed for uncertainty quantification. This work uses a multiple-input Fourier neural operator as a surrogate for three-component free-surface velocity at the Kashiwazaki-Kariwa Nuclear Power Plant, Japan. The operator is pretrained on a database of hor...
  </details>

- **2026-12-16** — Niruthiha Selvanayagam, Cedric Lam — [Claimed Fixed, Merged, but Verified? The Verification Gap in Security Review of Agent-Authored Pull Requests](http://arxiv.org/abs/2612.25697v1)
  <details><summary>📄 Abstract</summary>
  Does a security warning warrant a code change? If so, does the change resolve the concern? We examined 120 review concerns raised before merge on 74 agent-authored pull requests (PRs) submitted as security fixes. Two coders independently assessed each item against the reviewed and merged revisions (Cohen's $κ= 0.87$ for the final verdict). Of the 93 security warnings, we judged 57 likely inapplicable and 32 plausible. We could not assess the remaining 4. We counted 55 fix claims: 22 replies stat...
  </details>

- **2026-12-16** — Zeyi Liu, Kexian Li, Yicong Ye et al. — [TrustIntervene: Certified Interventions via World Modeling for Real-Robot Agentic Reinforcement Learning](http://arxiv.org/abs/2612.26920v1)
  <details><summary>📄 Abstract</summary>
  Human-in-the-Loop reinforcement learning (HIL-RL) enables robots to learn precise manipulation in the real world, but its training relies on extensive interventions from human supervisors. Recent work introduces intervention agents that automate these interventions by replaying demonstrations or learning from human recovery experience. However, existing agents intervene open-loop, without anticipating the consequences of their corrections. Unverified corrections waste costly robot interaction an...
  </details>

- **2026-12-16** — Lin Yao, Jian Ma, Junbiao Zhang et al. — [StreamRUA: Full-Duplex Streaming Robot-Use Agents](http://arxiv.org/abs/2612.26902v1)
  <details><summary>📄 Abstract</summary>
  Robot-Use Agents (RUAs) generalize zero-shot across manipulation tasks but idle while generating full plans. Porting sub-second desktop command streaming to 3D robotics fails under time-scale inversion: token streaming finishes in about 0.2 s whereas Line 1 executes for 1.5-3.5 s, leaving queued commands stale whenever objects move, grasps slip, or humans redirect the goal. We present StreamRUA, a line-streaming dual-lane RUA runtime over unmodified OSC_POSE control without privileged state or p...
  </details>

- **2026-12-16** — Xuan Lv, Yuhang Huang, Junyan Xu et al. — [WAIM: Scaling Cross-Embodiment Manipulation with World Action Image Models](http://arxiv.org/abs/2612.26898v1)
  <details><summary>📄 Abstract</summary>
  Learning from experience collected across embodiments can improve manipulation capabilities and reduce the need to demonstrate every skill on each platform. Video-based World Action Models (WAMs) pursue this goal through joint observation and action prediction, with action representations shaping both cross-robot knowledge sharing and the use of pretrained video priors. We present World Action Image Models (WAIM), which render end-effector poses and gripper states as action-image sequences. A co...
  </details>

- **2026-12-16** —  GigaBrain Team, Angen Ye, Guan Huang et al. — [GigaBrain-R0: Recursive Self-Improvement-Empowered Online RL for Precise Robotic Manipulation](http://arxiv.org/abs/2612.26856v1)
  <details><summary>📄 Abstract</summary>
  Precise robotic manipulation requires adapting learned skills to the poses, contacts, and execution errors encountered in deployment. We present GigaBrain-R0, a flexible and effective online reinforcement learning framework for precise robotic manipulation that supports both Human-in-the-Loop (HIL) and Agent-in-the-Loop (AIL), with AIL enabling Recursive Self-Improvement (RSI). For robotic RSI, we use a fixed GPT-6 Astra supervisor to assess task outcomes, reset the scene and robot arm, and hand...
  </details>

- **2026-12-16** — Aydin Saberi, Maryam Hosseini, Arash Mohammadi — [Integrating Large Language Models with Decentralized Robotic Control for Complex Manipulation in Healthcare Environments](http://arxiv.org/abs/2612.26796v1)
  <details><summary>📄 Abstract</summary>
  Assistive robots capable of understanding natural language instructions and performing complex manipulation tasks have the potential to enhance human--robot interaction in healthcare and rehabilitation environments. This work presents the evolution of the Embodied Large Language Model-enabled Robot (ELLMER) framework, which integrates GPT-4o with a Retrieval-Augmented Generation (RAG) architecture to enable a Kinova Gen3 robotic arm to execute long-horizon tasks based on verbal commands. The ori...
  </details>

- **2026-12-16** — Xingping Chen, Zihao Mo, Yimin Chen et al. — [Can Astra Guide a VLA to Solve RoboMME? A Self-Evolving Harness for Memory-Dependent Manipulation](http://arxiv.org/abs/2612.26742v1)
  <details><summary>📄 Abstract</summary>
  Robot manipulation often requires information from past observations to guide current actions. We present a self-evolving harness that combines GPT-6 Astra with the official RoboMME GroundSG vision-language-action model (VLA) for memory-dependent manipulation. Astra reasons over task history to determine subgoals and delegates their execution to the VLA. To balance execution autonomy with supervision, Astra assigns execution budgets that specify the maximum number of control steps before the nex...
  </details>

- **2026-12-16** — Jhionathan de Lima, Raphael M. Tromer, Cristiano F. Woellner — [2DTo3D: An Automated Machine-Learning Workflow for Exploring Compression-Induced Transformations of Layered Materials](http://arxiv.org/abs/2612.26576v1)
  <details><summary>📄 Abstract</summary>
  The exploration of structural transformations from layered 2D materials into 3D networks offers opportunities for discovering new materials and identifying potential synthesis pathways. However, investigating these transformations often requires extensive manual structure preparation and computationally demanding atomistic simulations. Here, we present 2DTo3D, an open-source Python package that automates this process using universal machine-learning interatomic potentials, enabling structural ex...
  </details>

- **2026-12-16** — Kai Ye, Songyang Ding, Hongru Zhang et al. — [RoboRookie: Benchmarking Embodied Manipulation in Realistic Hidden-State Search Tasks](http://arxiv.org/abs/2612.26252v1)
  <details><summary>📄 Abstract</summary>
  Most robotic manipulation benchmarks evaluate short-horizon execution on tidy tabletops where targets are fully visible, target counts are known, and the simulator automatically terminates upon physical success. Real domestic manipulation rarely offers such guarantees: after pulling two soup cans from a box of packing foam, a robot has no external signal telling it whether a third remains buried underneath. We introduce RoboRookie, a photorealistic dual-arm tabletop manipulation benchmark for ge...
  </details>

- **2026-12-16** — Xiaofan Zhang, Hongsheng Li, Qi Dou et al. — [Towards a medical world model: architecture, roadmap and endgame](http://arxiv.org/abs/2612.26808v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) systems can now interpret medical images, take a patient history through dialogue and, increasingly, act as agents. To learn from the consequences of their actions, these agents need an environment that can simulate those consequences. Patient care offers little room for learning by trial and error. Medicine has used simulation for decades to practice encounters, rehearse procedures and study how patients respond to treatment. It also organizes its knowledge into pra...
  </details>

- **2026-12-16** — Benjamin Hamm, Maximilian Rouven Rokuss, Yannick Kirchhoff et al. — [Do Text-Promptable Models Find the Lesion They Are Told To? Towards Segmenting the Lesion a Radiologist Names](http://arxiv.org/abs/2612.26666v1)
  <details><summary>📄 Abstract</summary>
  As radiologists read a scan, they dictate their findings, such as the lesions they see. Text-promptable segmentation models could segment and measure each lesion straight from the dictated text, but do they reliably pick out the one lesion a finding describes? We test this on a new benchmark of brain MRI, breast MRI and abdominal CT from 4,389 patients, in which every prompt specifies exactly one lesion. Each mask is scored by where it lands: on the specified lesion, the biggest, another, severa...
  </details>

- **2026-12-16** — Hanyu Wang, Yunlong Lyu, Peng Chen et al. — [Hopper++: LLM-driven Hybrid Library Fuzzing](http://arxiv.org/abs/2612.26650v1)
  <details><summary>📄 Abstract</summary>
  Library fuzzing requires exploring API call sequences and argument values that jointly determine which library behaviors a test can reach. Hopper enables automated exploration of this space by encoding API interactions as domain-specific language (DSL) programs and executing them through an interpreter. Runtime coverage feedback guides the exploration, but vast search spaces make it inefficient. Recent work on harness generation shows that large language models (LLMs) can use API semantic knowle...
  </details>

- **2026-12-16** — Takahiro Katagiri, Shun-Ichiro Hayashi, Daichi Mukunoki et al. — [Performance Evaluation of VibeCodeHPC with a Supervisor LLM](http://arxiv.org/abs/2612.26647v1)
  <details><summary>📄 Abstract</summary>
  We investigated whether a large language model (LLM) can guide the search for faster code in VibeCodeHPC, a multi-agent system for software auto-tuning. We added a supervisor LLM to plan the search between rounds. The supervisor reviews the accepted code and measurements and proposes a comparison to test a performance hypothesis. We evaluated three code generation configurations on the Himeno benchmark, dense matrix multiplication (GEMM), and the NAS conjugate gradient benchmark (NAS-CG). For ea...
  </details>

- **2026-12-16** — Zhouyuan Xu, Chen Yang, Haoyang Zhao et al. — [BlueprintAgent v2: Relation-Level Agent Control for Constructing Structural Digital Assets from Technical Drawings](http://arxiv.org/abs/2612.26617v1)
  <details><summary>📄 Abstract</summary>
  Computable structural digital assets of existing buildings provide a physical substrate for embodied-agent environments, physics-grounded world modeling, and lifecycle digital twins. Constructing these assets from scanned drawings remains largely manual because structural relations are distributed across high-resolution, information-dense sheets and jointly encoded by graphics, text, tables, and cross-view conventions. Whole-sheet downsampling obscures fine-grained structural cues, while exhaust...
  </details>

- **2026-12-16** — Noor E. Mustafa, Valdemar Melkersson, Pierre Nugues — [MoEP+: Enhancing Modular Expert Paths for Data-Efficient Language Modeling](http://arxiv.org/abs/2612.26566v1)
  <details><summary>📄 Abstract</summary>
  We present MoEP+, an enhanced version of the Modular Expert Paths (MoEP) decoder. MoEP+ retains MoEP's top-$k$ routing over parallel expert paths, simplifies its dimensional mapping layers, and modernizes the backbone with RoPE, RMS normalization, and SwiGLU. It also introduces a projection-specialized routing scheme in which different experts apply nonlinear residual transformations to distinct attention projections. We evaluate MoEP+ on the BabyLM 2026 strict-small track, which is limited to 1...
  </details>

- **2026-12-16** — Eirini Ioannou, Torben Sell, Stefan Klus — [Data-driven approximation of the Koopman superoperator for infinite-dimensional systems](http://arxiv.org/abs/2612.26512v1)
  <details><summary>📄 Abstract</summary>
  Transfer operators such as the Koopman operator and the Perron--Frobenius operator provide a global view of the behavior of complex dynamical systems. These linear infinite-dimensional operators describe the evolution of observables or probability densities and capture the full nonlinear dynamics of the underlying system. While transfer operators associated with ordinary differential equations and stochastic differential equations are in general well understood, transfer operators for infinite-d...
  </details>

- **2026-12-16** — Amin Ebrahimi — [Quantum HiPPO State-Space Memory via Schrödingerization, LCHS, and QSVT: Exact Block-Encodings, Interaction-Picture Fast-Forwarding, and Honest Resource Limits](http://arxiv.org/abs/2612.26402v1)
  <details><summary>📄 Abstract</summary>
  Structured State Space Models (SSMs) built on High-order Polynomial Projection Operators (HiPPO) compress long sequential histories via linear ordinary differential equations (ODEs), yet existing quantum SSM proposals wrap variational circuits around classical layers without dynamics-level complexity guarantees. We formulate the HiPPO memory ODE directly as a quantum linear-dynamics problem combining Schrödingerization, Linear Combination of Hamiltonian Simulation (LCHS), and Quantum Singular Va...
  </details>

- **2026-12-16** — J. Southworth, V. Bakış, Ö. Baştürk et al. — [The PLATO Multiple Star Working Group (MSWG)](http://arxiv.org/abs/2612.26391v1)
  <details><summary>📄 Abstract</summary>
  PLATO (PLAnetary Transits and Oscillations) is an upcoming space mission to identify rocky planets by detecting transits in the light curves of solar-type host stars. It is scheduled for launch by ESA in April 2027, will travel to the second Lagrangian point in the Sun-Earth system, and will initially observe a single large field in the southern hemisphere for at least two years. The high-precision time-series photometry obtained by PLATO will be transformative for many other areas of astrophysi...
  </details>

- **2026-12-16** — Wioletta Stobieniecka, Łukasz Wolański, Zmnako Awrahman et al. — [Optimizing RAG Performance through Regime-Dependent Causal Modeling](http://arxiv.org/abs/2612.26285v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-Augmented Generation (RAG) systems combine information retrieval with large language models to improve grounding, factual consistency, and domain adaptation. In practice, RAG performance depends on a heterogeneous set of interacting design choices, including chunking strategy, embedding models, retrieval methods, reranking, and generator selection, making configuration optimization costly and difficult to interpret.   We propose a regime-dependent causal modeling framework for analyzin...
  </details>

- **2026-12-16** — Lucie Galand, Clément W. Royer, Sonia Toubaline et al. — [Fair and Dynamic Office Allocation: A Case Study](http://arxiv.org/abs/2612.26182v1)
  <details><summary>📄 Abstract</summary>
  The main building of Université Paris Dauphine-PSL is currently under reconstruction. Over the course of six years, a thousand of offices will be renovated,} and every individual will have to move at least once. The university is seeking an allocation rule for offices that is both fair and efficient. This problem goes beyond the textbook fair allocation setup, since primary agents are groups of individuals (such as laboratories or departments) rather than individuals, while the utility of a grou...
  </details>

- **2026-12-16** — Moein Darman, Sena Mursel, Rohit Vuppala et al. — [DeepRisk: An end-to-end AI framework linking climate model output to asset-level infrastructure risk](http://arxiv.org/abs/2612.26174v1)
  <details><summary>📄 Abstract</summary>
  Climate risk assessments for infrastructure chain a climate model, a downscaling method, and a damage model, where each component is validated on its own. Whether this guarantees a reliable risk estimate remains untested. Here, we introduce DeepRisk, an end-to-end framework that projects climate model outputs to about 25~km with a diffusion model and to about 3~km over the contiguous United States with a Transformer-based regression model, and to heat and pluvial-flood risk for the roads, bridge...
  </details>

- **2026-12-16** — Namgyu Han, Sunju Kim, Tae Hyung Kim et al. — [Iteration- and Coordinate-Adaptive Feature Modulation for Zero-Shot Self-Supervised Accelerated MRI Reconstruction](http://arxiv.org/abs/2612.26168v1)
  <details><summary>📄 Abstract</summary>
  Accelerated magnetic resonance imaging shortens acquisition by sampling k-space below the Nyquist rate, making reconstruction an ill-posed inverse problem. Scan-specific self-supervised methods recover images from a single undersampled acquisition without relying on fully sampled ground-truth datasets. To prevent severe overfitting to the limited data, existing frameworks commonly adopt compact convolutional neural network backbones whose parameters are shared across unrolled reconstruction iter...
  </details>

- **2026-12-16** — Liankai Zheng, Haowen Zhang, Gangping Yan et al. — [Toward Autonomous Semiconductor Device Research: AI-Driven Measurement, Modeling, and Analysis](http://arxiv.org/abs/2612.26161v1)
  <details><summary>📄 Abstract</summary>
  Rapid advances in large language models (LLMs) and AI agents offer new opportunities to accelerate semiconductor research by linking experiments directly to modeling and analysis. In this work, we present Semiconductor agent Harness for Automated Research and Physics (SHARP), an LLM-based agent harness that integrates multi-agent collaboration, expert-defined protocols, and programmable instruments to automate semiconductor device characterization and analysis. Three cases on oxide semiconductor...
  </details>

- **2026-12-16** — Buqing Xu, Mengming Li, Zhicheng Guo et al. — [SEED: State-of-the-Art CPU Hardware Prefetcher Evolution through Agentic Design](http://arxiv.org/abs/2612.26037v1)
  <details><summary>📄 Abstract</summary>
  Hardware prefetchers improve CPU performance by fetching data before it is needed, reducing memory stalls. Designing effective prefetchers requires careful choices in pattern learning, metadata management, and request generation. Traditional manual design relies on extensive expert effort, while existing agentic approaches provide limited guidance for prefetcher evolution or rely on impractical additions of prefetching engines.   We propose SEED, an agentic framework that evolves the existing st...
  </details>

- **2026-12-16** — Sheryl Mehta, Shagun Chadha, Shivam Dubey et al. — [Does a Language Model Say "I Don't Know" Because It Lacks the Fact, or Because the Entity Is Obscure?](http://arxiv.org/abs/2612.26014v1)
  <details><summary>📄 Abstract</summary>
  Evaluations treat a language model's "I don't know" as a report that the model lacks the fact. We test that reading on Llama-3.1-8B-Instruct: does its "I don't know" follow whether it knows a fact, or how popular the entity is? We split PopQA questions by entity popularity (bottom vs. top tenth of Wikipedia page views) and by whether Llama answers them correctly. Popularity matters whether or not Llama knows the fact: on facts it does not know, it says "I don't know" in 71% of replies for obscur...
  </details>

- **2026-12-16** — Y. -H. Taguchi, Turki Turki — [What the block-level entropy production of language models leaves out: the reversal-symmetric part of arrangement profiles](http://arxiv.org/abs/2612.26012v1)
  <details><summary>📄 Abstract</summary>
  Sagawa's block-level entropy production of a language model reverses the order of the sentences of a text, and it tends to be larger for causal texts than for non-causal texts. Like the quantity $σ$, which compares two unmasking orders of a masked language model, it uses only part of the values that a model gives for a text. We treat the log-probabilities per token of all 24 arrangements of the four sentences A, B, C and D of a written text as an arrangement profile, and split the profiles of au...
  </details>

- **2026-12-16** — Octavio Arizmendi, J. Armando Dominguez-Molina, Shuhei Nasu et al. — [A multivariate free Lukacs property, free Poisson integrals, and free Dirichlet mean laws](http://arxiv.org/abs/2612.25941v1)
  <details><summary>📄 Abstract</summary>
  We reorganize two lines of ideas around the free beta-gamma relation. First, we give an independent inductive proof of a multivariate free Lukacs property under the assumption that the two largest parameters have sum greater than one. Second we study stochastic integrals with respect to the standard free Poisson process. For a bounded non-negative function $h$ on $[0,T]$, the integral $\int_0^T h(t)\,\mathrm{d}X_t$ has free cumulants $\int_0^T h(t)^n\,\mathrm{d}t$ and is therefore a free compoun...
  </details>

- **2026-12-16** — Prajwal Vijay Kajare, Vivek Sapkal, Priyanshu Priya et al. — [Generative vs. Embedding-Based Emotion Recognition in Dialogue: The Role of Symbolic Multimodal Cues](http://arxiv.org/abs/2612.25920v1)
  <details><summary>📄 Abstract</summary>
  Emotion recognition in conversation (ERC) requires inferring affect that is often implicit, context-dependent, and unevenly distributed across classes. Large language model (LLM) approaches enrich transcripts with history, emotion interpretations, and retrieved demonstrations, but it remains unclear whether voice and face still help once text is enriched. We study this question on IEMOCAP and MELD under two formulations. In the generative setting, we add verbalised facial Action Units and prosod...
  </details>

- **2026-12-16** — Yuya Masuda, Tatsuya Harada — [Grounding One Object at a Time: History Heads Read Generated Boxes to Avoid Repeating Objects in Vision-Language Models](http://arxiv.org/abs/2612.25911v1)
  <details><summary>📄 Abstract</summary>
  Recent vision-language models (VLMs) ground all objects of a given category by writing bounding boxes as text, one box at a time. They have no explicit step for removing duplicates, such as non-maximum suppression. On images with many objects, they sometimes fail to stop and keep writing the same box. Mechanistic interpretability studies have found localization heads that read object locations from the image. But the image does not change during generation, and the same heads are used for every ...
  </details>

- **2026-12-16** — Kuiye Ding, Zhen Huang, Han Chen et al. — [Can Weight-Space Programming Replace GRPO for LLM Post-Training?](http://arxiv.org/abs/2612.25872v1)
  <details><summary>📄 Abstract</summary>
  Weight-space programming (WSP) has recently gained rapid traction for enabling frontier LLM agents to directly edit models' weights without gradients, raising the question of whether it can replace reinforcement learning for post-training. To investigate this, we evaluate WSP against GRPO under a matched protocol across language models and four reasoning benchmarks, introducing the Format-Content Split (FCS) to disentangle recovering unparsed correct answers from genuine content improvements. Ex...
  </details>

- **2026-12-16** — Teng Cao, Yu Deng, Kristian Kersting — [Emergent Effective Physics Inside Frozen Neural World Models](http://arxiv.org/abs/2612.25794v1)
  <details><summary>📄 Abstract</summary>
  If an AI scientist lived inside a frozen world model, what physics would it discover---and could it tell when the simulator was lying? Across five recurrent, Transformer, and diffusion paradigms, we pair an exact Bayesian laboratory with blind scientists. We show that a world model's engineering choices silently become the laws of physics inside its simulated universe. First, finite memory sets a sharp precision floor, while stateless sliding windows carry evicted history through generated pixel...
  </details>

- **2026-12-16** — Irhas Gill, Ravi Garg, Mahalakshmi Sabanayagam et al. — [Lifting with Nothing: Do We Need Complex Architectures for 2D-to-3D Lifting?](http://arxiv.org/abs/2612.25790v1)
  <details><summary>📄 Abstract</summary>
  Recovering 3D structure from 2D landmarks without 3D supervision is fundamentally ill-posed. Classical non-rigid reconstruction methods address this ambiguity through explicit structural priors, yet modern neural 2D-to-3D lifting approaches succeed largely without them. This raises a fundamental question: what inductive biases enable neural networks to learn meaningful 3D structure from 2D observations alone? We investigate this question through deep linear networks, showing that depth alone can...
  </details>

- **2026-12-16** — Yanchao Li, Jiaqing Xie, Yusu Zhang et al. — [Disagree to Deploy: Discordance Retrieval for Sparse Evaluation of LLMs](http://arxiv.org/abs/2612.25779v1)
  <details><summary>📄 Abstract</summary>
  Evaluating every new LLM on every benchmark is costly. Sparse evaluation instead estimates a model's full score from a few answers, learning from public leaderboard records of past models. These estimates lean towards past models and underestimate strong new models in particular. We trace this bias to retrieving the scores of similar past models, and show theoretically and empirically that retrieving their corrections, or discordance, reduces it. We propose DiscoRD (Discordance Retrieval for Dep...
  </details>

- **2026-12-16** — Nima Hadidi, Michael Yuan, Jonathan C. Kao — [ECG-CAST: Pretraining an ECG Foundation Model on Machine-Generated Interpretations](http://arxiv.org/abs/2612.25692v1)
  <details><summary>📄 Abstract</summary>
  Can routine machine interpretations of electrocardiograms (ECGs) supervise an ECG foundation model? ECG-CAST (Computer-Annotated Supervised Training) is a structured state space model (S4) pretrained to predict 86 machine-reported findings on 709,587 MIMIC-IV-ECG recordings. We compared ECG-CAST with an identical 250 Hz S4 trained from scratch with R-Drop. On six echocardiographic outcomes in EchoNext, pretraining improved macro AUROC at all eight training sizes for each of three seeds. Mean gai...
  </details>

- **2026-12-15** — Weisong Liu, Zheng Chang, Yin Xie et al. — [UniVIA: A Unified Video Intelligence Architecture for Offline Understanding and Duplex Streaming Interaction](http://arxiv.org/abs/2612.24193v2)
  <details><summary>📄 Abstract</summary>
  Streaming video interaction requires a model to keep perceiving an evolving video while deciding when to respond and generating complete answers. Existing single-model approaches place perception and generation inside one sequence, forcing a trade-off between blocking new frames until an answer ends and splitting answers across interleaved frames in a way that breaks offline complete-answer supervision, whereas multi-model systems split parameters across roles. We present UniVIA, a unified video...
  </details>

- **2026-12-15** — Chen Jin, Kexin Xu, Hossein A. Rahmani et al. — [Memory Enables Continual Improvement of Biomedical AI Agents](http://arxiv.org/abs/2612.24873v2)
  <details><summary>📄 Abstract</summary>
  Scientific research is a cumulative endeavour, each investigation generating methodological knowledge that should inform the next. However, current AI scientific agents largely start each investigation from scratch and have limited ability to reliably accumulate capability from their own experience. This challenge is particularly prominent in biomedical science, where feedback is often missing, noisy or delayed, and where apparently plausible analytical decisions may only be shown to be incorrec...
  </details>

- **2026-12-15** — Gennaro Auricchio, Barbara Tarantino, Paolo Giudici et al. — [A mathematical framework to evaluate Artificial Intelligence in science](http://arxiv.org/abs/2612.23914v2)
  <details><summary>📄 Abstract</summary>
  Predictive accuracy is a standard criterion for evaluating artificial intelligence models in scientific applications. However, accurate predictions on observed data do not necessarily imply consistency with the scientific properties of the underlying phenomenon. We develop a mathematical framework for assessing the response of predictive probability laws to scientifically informed input transformations. The framework combines discrepancies between probability measures with prior information on t...
  </details>

- **2026-12-15** — Chufan Gao, Timo Kohlberger, Tiffany Chen et al. — [Model Specializer: An Agentic System to Democratize LLM Fine-Tuning](http://arxiv.org/abs/2612.25603v1)
  <details><summary>📄 Abstract</summary>
  Adapting large language models (LLMs) to specialized tasks can substantially improve their utility in high-stakes domains such as biomedicine, law, and climate science. However, the domain experts best positioned to define these tasks typically lack the machine learning expertise to train and evaluate models. Beyond configuring fine-tuning, there are critical machine learning methodological design decisions that existing low-code solutions do not address, such as selecting appropriate data split...
  </details>

- **2026-12-15** — Renxiong Wang, Jingxuan Fan, Xueying Ding et al. — [FEAL: The First Exam for Agentic Laboratories](http://arxiv.org/abs/2612.25628v1)
  <details><summary>📄 Abstract</summary>
  AI agents are reshaping scientific discovery by helping scientists generate hypotheses, design experiments, and interpret data. In some laboratories, agents now operate equipment and decide what to measure next. That autonomy requires agents to recognize when a measurement has failed. An agent counting cells, for example, might report zero from a blank microscope image without checking whether the stain worked. To evaluate how reliably and safely agents can conduct laboratory experiments on thei...
  </details>

- **2026-12-15** — Yang Xing, Savas Ozdemir, Hongxu Jiang et al. — [LesionRG: Quantitative-Aware, Lesion-Grounded 3D Vision-Language Modeling for PSMA PET/CT Report Generation](http://arxiv.org/abs/2612.25596v1)
  <details><summary>📄 Abstract</summary>
  Automated PET/CT report generation requires interpreting whole-body scans while accurately characterizing individual lesions and their tracer uptake. Existing vision-language models rely primarily on scan-level representations, making it difficult to identify focal abnormalities and link each uptake measurement to the corresponding lesion. In this paper, we propose LesionRG, a lesion-grounded vision-language framework that augments the scan-level representation with visual features and uptake me...
  </details>

- **2026-12-15** — Nikhil Vijay Naik, Yvonne M. Fonken, Peggy Wu — [Analogical Reasoning Between Concept Lattices for Safety-Critical Knowledge Transfer](http://arxiv.org/abs/2612.25564v1)
  <details><summary>📄 Abstract</summary>
  Maintenance and certification processes for cyber-physical systems have relied on knowledge encoded in natural language standards and operating procedures. However, transferring this knowledge across domains remains informal and error-prone, particularly when involving safety-critical refinement constraints.   To address this challenge, we present an analogical reasoning method that leverages large language models to parse natural language text into structured concept lattices that encode refine...
  </details>

- **2026-12-15** — Vipin Rathi, Rudraksh Rawal,  Jishan et al. — [Agent Identity Fabric (AIF): A Distributed Trust Architecture for Agentic AI](http://arxiv.org/abs/2612.25435v1)
  <details><summary>📄 Abstract</summary>
  AI agents increasingly interact with critical systems through tool calls, yet existing authorization mechanisms often rely on transferable bearer tokens, operation-level permissions, and centralized identity management. These mechanisms provide limited protection against token replay, unauthorized arguments, and delayed revocation of delegated authority. We present the Agent Identity Fabric (AIF), a distributed trust architecture for enforcing verifiable identity, delegation, revocation, and fin...
  </details>

- **2026-12-15** — Marzieh Karimi, Mehran Safayani, Alireza Basiri — [CLAREX: Collaborative Legal Agent Retrieval via term Expansion and query reformulation over graph-based eXperiential memory](http://arxiv.org/abs/2612.25402v1)
  <details><summary>📄 Abstract</summary>
  Legal article retrieval remains challenging because users often describe legal problems using informal and context-dependent language, whereas legal statutes rely on formal and abstract terminology. Existing retrieval approaches mainly focus on textual similarity and struggle to bridge the gap between user expressions, statutory language, and practical legal knowledge. This study proposes Collaborative Legal Agent Retrieval via term Expansion and query reformulation over graph-based eXperiential...
  </details>

- **2026-12-15** — Jieao Shi, Yudi Lin, Chongkai Gao et al. — [SkillGEM: Agentic Skill Discovery through Action-Effect Mining - A Case Study on Real-World Robot Garment Manipulation](http://arxiv.org/abs/2612.25417v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in vision-language agents have enabled strong zero-shot performance on semantically grounded robot manipulation tasks, such as long-horizon pick-and-place tasks. However, their effectiveness remains limited in more complex tasks like real-world garment unfolding, where severe self-occlusion and complex deformable dynamics lead to inefficient exploration and low success rates. To address these challenges, we present SkillGEM, a framework for Generalizable Skill Discovery through A...
  </details>

- **2026-12-15** — Qianpu Sun, Jiajun Li, Ying Li et al. — [Think, SteerACT, and Verify: Orchestrating Intent-Driven Robot Systems in Real Time](http://arxiv.org/abs/2612.24688v2)
  <details><summary>📄 Abstract</summary>
  End-to-end robot foundation models, such as vision-language-action (VLA) and world action models (WAMs), face two bottlenecks in long-horizon manipulation. First, fine-tuning pretrained backbones on robot data causes catastrophic forgetting. Second, jointly training vision, language, and action in one model creates prohibitive data demands. Meanwhile, existing hierarchical or modular pipelines remain cumbersome, relying on heavy VLA/WAM controllers or complex external toolchains with high latenc...
  </details>

- **2026-12-15** — Yongxin Zhang, Xiaodong Ma, Shuai Song et al. — [Lumo-2-PT: Post-Training Lumo-2 for Fine-Grained Language Control](http://arxiv.org/abs/2612.23741v2)
  <details><summary>📄 Abstract</summary>
  We present Lumo-2-PT (PT stands for post-training), a vision-language-action (VLA) policy that follows fine-grained manipulation instructions one movement at a time. A human can specify the gripper, object and destination for the next movement in fine-grained natural language, e.g., "Use the left gripper to place the held black can on the right side of the middle layer of the black storage rack." Moreover, a large language model (LLM) planner can use the same interface to direct the robot over a...
  </details>

- **2026-12-15** — Gexin Huang, Myeongkyun Kang, Beidi Zhao et al. — [Do Words Outweigh Visual Evidence? Probing Inside Pathology VLMs](http://arxiv.org/abs/2612.25499v1)
  <details><summary>📄 Abstract</summary>
  Interpreting histopathology requires recognizing fine-grained cellular morphology and tissue architecture. Yet pathology vision-language models (VLMs) can answer many diagnostic questions from text alone, making aggregate accuracy an unreliable measure of visual grounding. To understand how visual evidence interacts with language priors, we introduce a three-stage probing framework combining paired behavioral decomposition, internal vocabulary readout (MC-Lens), and visual intervention. We evalu...
  </details>

- **2026-12-15** — Keunkwan Ryu — [Treatment Effect Identification When the Transformation Is Unknown: Generalized Difference-in-Differences over the Box-Cox Family](http://arxiv.org/abs/2612.25411v1)
  <details><summary>📄 Abstract</summary>
  Difference-in-differences rests on parallel trends, an assumption under a particular transformation of the outcome, and which transformation is right is rarely known. Applied work nonetheless fixes one, assumes parallel trends and measures the effect under the chosen transformation. A wrong choice of transformation can itself make parallel trends fail. This paper identifies the treatment effect without fixing a transformation, while allowing parallel trends to fail. It builds on Generalized Diff...
  </details>

- **2026-12-15** — Chinmay Ambasht, Digvijay Wadekar, Shivam Pandey — [Bayesian Agentic Equation Discovery for Marginalizing over Uncertain Subgrid Physics](http://arxiv.org/abs/2612.25370v1)
  <details><summary>📄 Abstract</summary>
  Scientific inference often relies on simulators that make different assumptions about uncertain small-scale (subgrid) physics, so none can be treated as ground truth. A model of their outputs must capture their shared behavior and quantify the uncertainty arising from their differences. We jointly discover compact analytic equations and identify which coefficients must vary across simulators. We use an LLM agent to propose and refine equations that satisfy physical constraints and depend only on...
  </details>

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


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 771 |
| prompt-injection | 764 |
| memory-poisoning | 62 |
| tool-use-attack | 192 |
| backdoor | 608 |
| adversarial-attack | 710 |
| privacy-leakage | 4867 |
| steganography | 104 |
| misuse | 1462 |
| red-teaming | 166 |
| vulnerability | 4526 |
| defense | 4545 |
| alignment | 4231 |
| robustness | 4636 |
| watermark | 930 |
| unlearning | 147 |
| agent-safety | 72 |
| benchmark | 81 |
| survey | 513 |
| other | 13141 |

---

📚 **全部 42528 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-18 03:44:27*