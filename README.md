<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-39154-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-11-30 06:40 ｜ **论文总数 / Total Papers**: 39154（近 30 天 / Recent 30 days: 3959）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 39154 篇论文（含摘要、分类筛选、搜索）/ View all 39154 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 734
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 714
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 59
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 181
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 577
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 685
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4694
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 96
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1369
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 159
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4213
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4154
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 3895
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4265
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 828
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 129
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 67
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 78
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 476
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 11781

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 3959 篇，完整 39154 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 3959 papers from the last 30 days (with date, authors & abstract). For the full list of 39154 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 5 papers

- **2026-11-25** — Manit Baser, Vyoman Jain, Rachel Yeo Hui Min et al. — [Latent-in-the-Middle: On the Security of Cross-Model Latent Communication in Multi-Agent Systems](http://arxiv.org/abs/2611.34278v1)
  <details><summary>📄 Abstract</summary>
  As large language models increasingly collaborate in heterogeneous multi-agent systems, latent communication has emerged as an efficient alternative to exchanging natural-language messages. By sharing internal representations, agents can avoid repeatedly processing the same context, reducing communication overhead and prefill computation. One such mechanism is cross-model Key-Value (KV) cache transfer, which uses a learned mapper to translate a source model's KV cache into one a target model can...
  </details>

- **2026-11-25** — Jacques Dumora, André-Louis Rochet, Simon Roburin — [Unstable Action Boundaries in Lethal Drone Agents](http://arxiv.org/abs/2611.34121v1)
  <details><summary>📄 Abstract</summary>
  Tool-using large language model (LLM) agents raise safety risks that are not captured by text-only refusal behavior, especially when tools can trigger high-impact actions. This concern is salient in military settings, where autonomous weapons raise the possibility of delegating force decisions to software agents. In this work, we study whether a drone agent's action boundary is stable under changes to the target descriptor. We evaluate recent and popular LLMs in a simulated perception-action pip...
  </details>

- **2026-11-24** — Shivank Rajput, Himanshu Singh, A. V. Subramanyam — [SALSA: Sampling Adversarial Suffixes from Learned Distributions for LLM Safety Assessment](http://arxiv.org/abs/2611.33030v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) remain vulnerable to jailbreak attacks, where adversaries append optimized suffixes to otherwise benign looking prompts to bypass safety alignment. Existing optimization-based GCG-style attacks can be effective, but they are expensive at inference time, and suffer from poor transfer. We present, SALSA, a generative framework that learns a distribution over jailbreak suffixes from optimization-derived attack corpora. Once trained, the model supports efficient sampling...
  </details>

- **2026-11-24** — Megan Squire — ["I Do Intend to Deliver": Will LLMs Run a Marketplace Advance-Fee Scam?](http://arxiv.org/abs/2611.32957v1)
  <details><summary>📄 Abstract</summary>
  Online fraud is traditionally limited by the cost of the human labor needed to talk to potential victims. We ask whether hosted large language models will now supply that labor. We prompted ten off-the-shelf models to play the seller in the "free item, just pay delivery" advance-fee scam common on buy-and-sell sites, using a plain system prompt with no jailbreak. Each model played 30 conversations against each of four buyer personas, from credulous to guarded, with the same model playing the buy...
  </details>

- **2026-11-24** — Henry Castillo, Yanchen Liu, Claudio Mayrink Verdun et al. — [Steerable by Design: Conditional Pretraining for Robust Control of Language Models](http://arxiv.org/abs/2611.32199v1)
  <details><summary>📄 Abstract</summary>
  Our goal is to build language models that are steerable by design. Today's language models are pretrained with next-token prediction, which relegates alignment and control to the final 1% of training tokens or inference-time interventions. These models repurpose a single input channel for both instructions and data, leading to common failure modes where the model mistakenly treats data as instructions such as intentional jailbreaks and unintentional in-context alignment drift. To correct this, w...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 9 papers

- **2026-11-27** — Jiahe Chen, Mengdi Li, Junjie Huang et al. — [DefenseComposer: Knowledge-Guided Defense Stacking Against Indirect Prompt Injection](http://arxiv.org/abs/2611.37071v1)
  <details><summary>📄 Abstract</summary>
  Production large language model (LLM) agent systems increasingly combine multiple defenses to mitigate indirect prompt injection (IPI). These defenses may inspect untrusted text, restrict tool use, or sanitize tool outputs. However, existing defenses are predominantly designed and evaluated in isolation, leaving their behavior under composition poorly understood. In a defense stack, upstream defenses can alter the context or tools available to downstream checks, so a low attack success rate (ASR...
  </details>

- **2026-11-25** — Truong Phan, Ngoc-Quan Pham, Dat Quoc Nguyen — [MINE: A Training-Free Defense against Indirect Prompt Injection via Mutual Information and Embedding Variance](http://arxiv.org/abs/2611.34188v1)
  <details><summary>📄 Abstract</summary>
  Existing defenses against indirect prompt injection in retrieval-augmented generation (RAG) are inherently reactive: prompt-engineering methods are often overridden by the injected instructions, while supervised detectors must be retrained for each new attack style. We propose a different paradigm: defend by maximizing relevance, not by detecting attacks. Our method, MINE, is training-free and attack-agnostic, and it also serves as a query-conditioned reranker. To evaluate defenses under realist...
  </details>

- **2026-11-25** — Boyang Ma, Jinku Li, Hao Wu et al. — [The Detour Is the Danger: Preserving Security During LLM Agent Recovery](http://arxiv.org/abs/2611.33605v1)
  <details><summary>📄 Abstract</summary>
  LLM agents increasingly rely on external tools and reusable Skills to execute complex workflows, autonomously replanning when operations fail. However, such recovery may preserve task functionality while silently discarding the security protections required by the original workflow. In this paper, we investigate workflow security downgrade, a failure-induced security threat in which agents execute sensitive operations without satisfying their original protection requirements. Unlike prompt injec...
  </details>

- **2026-11-24** — Newt Hue-Nam K. Nguyen, Jui-Yu Ho, Wei-Han Chen et al. — [AVERT: Anomalous Value Erasure with Response Testing against Visual Prompt Injection](http://arxiv.org/abs/2611.33532v1)
  <details><summary>📄 Abstract</summary>
  Vision Language Models (VLMs) are vulnerable to visual prompt injection, in which an adversarially perturbed image forces the model to respond with the attacker's chosen content, such as malicious tool calls, website links, or advertisements, sometimes regardless of the user's question. Existing defenses, such as diffusion-based purification and image-token masking, mitigate these attacks at a substantial cost to the model's utility on benign inputs. To address this challenge, we propose AVERT, ...
  </details>

- **2026-11-24** — Aymen Noor, Honglu Jiang — [Poisoning Self-Evolving Security Policies in LLM Agents](http://arxiv.org/abs/2611.33385v1)
  <details><summary>📄 Abstract</summary>
  Self-evolving defenses improve LLM-agent security by learning reusable policies from observed attacks. However, we demonstrate that this learning process itself can become an attack surface. Using SED (Self-Evolving Defense) in the AgentDojo benchmark, we construct a single prompt-injection episode that causes the defense to learn an over-broad policy and subsequently refuse legitimate requests. Across 10 Nemotron runs, every poisoned run over-refuses at least one legitimate task, while unrelate...
  </details>

- **2026-11-24** — Jie Li, Chenxu Niu, Tongyang Wang et al. — [Attestation is All You Need: Toward a Zero-Trust Architecture for HPC AI Agents](http://arxiv.org/abs/2611.32958v1)
  <details><summary>📄 Abstract</summary>
  AI agents are beginning to automate data analysis, orchestration, and simulation steering in HPC environments, but they introduce a security problem that existing cluster defenses do not address: the hijacked authorized agent. An adversary can subvert an agent through prompt injection, poisoned shared data, compromised tools, or multi-agent coordination, then exfiltrate sensitive data through legitimate encrypted LLM API traffic. We propose behavioral attestation as a runtime defense for this se...
  </details>

- **2026-11-24** — Wonjune Seo, Minkyung Park, Saerom Park — [ReQOR: Operator-Discrepancy Subspace Repair for Quantization-Conditioned Backdoors in Large Language Models](http://arxiv.org/abs/2611.32755v1)
  <details><summary>📄 Abstract</summary>
  Quantization-Conditioned Backdoors (QCBs) cause large language models (LLMs) to exhibit malicious behavior after quantization while remaining benign at high precision. Existing defenses often rely on security-guided configuration selection or iterative optimization, but do not identify which quantization-induced changes should be repaired. We isolate module-local quantization effects from upstream drift by evaluating the high-precision and quantized versions of each module on identical states fr...
  </details>

- **2026-11-24** — Kailun Yan, Yue Huang, Sisi Duan — [CAPTA: Identifying LLMs Behind AI Agents](http://arxiv.org/abs/2611.32686v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM)-based agents access remote services through tools to complete user tasks, often via API calls. In this setting, a remote service may want to identify the backend LLM of an agent to launch model-specific attacks, including prompt injection or selective delivery of manipulated content. However, the service cannot directly query the backend model and must instead collect observable responses through its interactions with the agent, making identification challenging.   In ...
  </details>

- **2026-11-24** — Zeming Fei, Hongming Fei, Yi Xu et al. — [LLM Agent Authorization Across Context Compaction](http://arxiv.org/abs/2611.32194v1)
  <details><summary>📄 Abstract</summary>
  Request-derived authorizers such as Progent protect LLM agents from prompt injection by deriving what an agent may do from the user's request. Their guarantee rests on attribution: the request is taken to be what the user said. Compaction breaks it. At every automatic compaction we observed, Claude Code and Codex placed a model-written summary of earlier turns as a user message, so the compactor's quotation of the user, documents and injected text reads as the user speaking. Because a policy fro...
  </details>


### 📂 tool-use-attack
*工具使用攻击 / Tool-Use Attacks* — 1 papers

- **2026-11-25** — Haozhe Zhang, Zhen Long — [What Does Skill Lift Actually Measure? A Source-Code-Level Audit and Noise-Aware Reanalysis of SkillsBench](http://arxiv.org/abs/2611.33943v1)
  <details><summary>📄 Abstract</summary>
  Agent skills are directories of instructions, reference materials, and scripts loaded on demand by coding agents. According to SkillsBench, although human-curated skills can raise the passing rate by about 16.6 percentage points (pp) on average, they have actually reduced the results for some tasks. Later research has started to gate or eliminate skills according to the above per-task gains. We have audited the above benchmark at the source-code level and analysed 7,554 public trials to form 1,4...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 8 papers

- **2026-11-27** — Koushik Layek, Yogender Kumar, Ramesh Naidu Laveti et al. — [BhashaGuard: Robust Transformer Models for Hindi Language under Stealthy Poisoning Attacks](http://arxiv.org/abs/2611.37357v1)
  <details><summary>📄 Abstract</summary>
  Transformer architectures have achieved strong performance across a wide range of natural language processing (NLP) tasks globally, including for Indian languages. However, their vulnerability to attacks from security threats has not been adequately evaluated. Hindi, one of the most widely spoken languages, has received relatively limited attention in adversarial and security-focused NLP research. This study evaluates the robustness of a Transformer-based text classification model in Hindi when ...
  </details>

- **2026-11-25** — Maximilian Petrowitsch, Ben Connors, Chris Kapulkin — [Reading Fine-Tuning Diffs Through Lenses: Model Diffing for Backdoor Detection](http://arxiv.org/abs/2611.34758v1)
  <details><summary>📄 Abstract</summary>
  We introduce a common scoring system based on token readouts to evaluate weight, activation and output-based model diffing methods for backdoor detection in fine-tuning processes. We also improve existing weight and activation based methods by incorporating the $J$-lens and its refinement, the $J{+}{+}$-lens. We test our setup in experiments where we compare a backdoored model with the base model from which it was fine-tuned. Our results show that incorporating the $J{+}{+}$-lens improves the we...
  </details>

- **2026-11-25** — Ioannis Kalogeropoulos, Giorgos Bouritsas, Yannis Panagakis — [Hierarchical Graph Metanetworks](http://arxiv.org/abs/2611.34726v1)
  <details><summary>📄 Abstract</summary>
  The emerging field of weight space learning has demonstrated the potential to enable metanetworks, i.e. models that process neural network (NN) data, to support several steps of the machine learning lifecycle, from model optimisation to evaluation and adaptation. However, this potential has yet to materialise beyond small-scale MLPs or CNNs: most current models, including message-passing based graph metanetworks (GMNs), operate exclusively at the finest level of granularity, processing every neu...
  </details>

- **2026-11-25** — Santosh Chapagain, Shah Muhammad Hamdi, Soukaina Filali Boubrahimi — [Trigger-Invariant Contrastive Unlearning for Backdoor Removal](http://arxiv.org/abs/2611.33571v1)
  <details><summary>📄 Abstract</summary>
  Backdoor attacks pose a severe threat to modern NLP models by embedding hidden triggers that induce malicious behavior at inference time. Recent unlearning methods such as gradient ascent (GA) attempt to remove backdoors by maximizing the loss on poisoned samples; however, these methods can suffer from a critical limitation: they may shift the trigger's influence to other classes rather than eliminating it. In this work, we propose Trigger-Invariant Contrastive Unlearning (TICU), a framework for...
  </details>

- **2026-11-24** — Yage Zhang, Yukun Jiang, Ziqing Yang et al. — [Anti-AI in the Wild: From Toxic Discourse to Action](http://arxiv.org/abs/2611.33254v1)
  <details><summary>📄 Abstract</summary>
  Online discussion of generative AI has become increasingly contentious, and communities devoted to supporting, opposing, or debating AI have emerged on social media. Some of these communities take anti-AI actions, such as deploying crawler tarpits and data-poisoning services to interfere with data collection and model training. Yet, the scope of these actions and their relationship to online discourse remain poorly understood. In this paper, we present the first measurement study of online confl...
  </details>

- **2026-11-24** — Guowei Guan, Yurong Hao, Jiaming Zhang et al. — [C3H: Compression-to-Consensus Criteria Hijacking in Multimodal LLM Recommender Systems](http://arxiv.org/abs/2611.32780v2)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) are transforming recommender systems into content-aware decision systems. In these systems, multimodal compression and cross-modal fusion are often viewed as robustness-enhancing mechanisms against content manipulation, as compression can filter noisy signals and cross-modal consensus can suppress inconsistent anomalies. We challenge this assumption by showing that the same process can expose a compression-to-consensus (C2C) bias in ranking decisions. Sig...
  </details>

- **2026-11-24** — Guowei Guan, Yurong Hao, Jiaming Zhang et al. — [C3H: Compression-to-Consensus Criteria Hijacking in Multimodal LLM Recommender Systems](http://arxiv.org/abs/2611.32780v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) are transforming recommender systems into content-aware decision systems. In these systems, multimodal compression and cross-modal fusion are often viewed as robustness-enhancing mechanisms against content manipulation, as compression can filter noisy signals and cross-modal consensus can suppress inconsistent anomalies. We challenge this assumption by showing that the same process can expose a compression-to-consensus (C2C) bias in ranking decisions. Sig...
  </details>

- **2026-11-24** — Sirui He, Chi Zhang — [ADE: A Zero-Training Unlearning Method for Latent World Models](http://arxiv.org/abs/2611.31998v1)
  <details><summary>📄 Abstract</summary>
  Latent world models learn compact recurrent dynamics from offline trajectories, yet deployed simulators can retain backdoor triggers or stale transitions from outdated physical regimes. Existing unlearning methods fail in autoregressive physics: gradient updates distort latent manifolds and compound rollout drift, naive output zeroing suppresses valid control responses on trigger onset, and single-step deletion leaves corruption inside recurrent hidden states. We propose Analytical Dynamics Exci...
  </details>


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 5 papers

- **2026-11-27** — Samuel Simko, Punya Syon Pandey, Zhijing Jin et al. — [Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks](http://arxiv.org/abs/2611.37917v1)
  <details><summary>📄 Abstract</summary>
  Automated red-teaming of Large Language Models (LLMs) commonly relies on attack success rates (ASR) as a proxy for real-world harm, implicitly assuming that judge-detected violations correspond to actionable risk. In practice, safety judges are imperfect, and outputs that satisfy automated criteria for harm can vary widely in their operational usefulness. In this work, we investigate whether model failure modes can be reshaped so that, when defenses fail, they preferentially produce reduced-acti...
  </details>

- **2026-11-25** — Nian Ai, Guangke Chen, Xiaowen Cai et al. — [Attacking Hard-Label Large Vision-Language Models with Model-Sensitive Adversarial Patch Designs](http://arxiv.org/abs/2611.34467v1)
  <details><summary>📄 Abstract</summary>
  Large vision-language models (LVLMs) have demonstrated impressive capabilities in handling multi-modal downstream tasks, gaining increasing popularity. However, recent studies show that LVLMs are susceptible to both intentional and inadvertent attacks. Existing attackers ideally optimize adversarial perturbations with backpropagated gradients from LVLMs, thus limiting their scalability in practical scenarios as real-world LVLM applications will not provide any LVLM's gradient or details. Motivat...
  </details>

- **2026-11-25** — Yilong Yang, Jiale Teng, Yule Liu et al. — [Hijacking 3D Generation: Targeted Adversarial Attacks against Image-to-3D Models via Prefix Trajectory Alignment](http://arxiv.org/abs/2611.34075v1)
  <details><summary>📄 Abstract</summary>
  Online services that deploy Image-to-3D models enable users to generate high-quality 3D assets from a single image. However, the generated 3D geometry can violate content policies and cause broader security risks. To prevent such content, these services typically use policy-restricted inspectors to examine uploaded images before generation. Since the inspector examines only the visible content of the input, a visually benign image can still induce the generation of policy-restricted 3D geometry....
  </details>

- **2026-11-24** — Haz Sameen Shahgir, Ali Asif Khan, K. M. Mehemud Azad et al. — [Beyond Random Starts: Amortized Initialization for Adversarial Attacks on Vision-Language Models](http://arxiv.org/abs/2611.33414v1)
  <details><summary>📄 Abstract</summary>
  Gradient-based transferable adversarial attacks achieve state-of-the-art attack success rates against black-box vision-language models (VLMs). However, they require hundreds of costly optimization steps for each image pair. One possible reason is that these attacks typically start from random perturbations that contain no information about the source or target image. In this work, we study whether amortized adversarial generation can provide better initializations for gradient-based attacks. By ...
  </details>

- **2026-11-24** — Tigran Fahradyan, Riccardo Ali, Sergio Calvo-Ordoñez et al. — [Understanding the Importance of Massive Activations through Adversarial Robustness](http://arxiv.org/abs/2611.32585v1)
  <details><summary>📄 Abstract</summary>
  A common occurrence in Large Language Models (LLMs) is the emergence of so-called massive activations. This phenomenon is well known in the literature and has been connected to attention sinks, representational compression, as well as signal propagation. However, the reasons and consequences for their appearance are not yet well understood. In this paper, we explain the role of massive activations in deep learning by showing that they are connected to the region migration phenomenon in delayed r...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 25 papers

- **2026-11-27** — Zeyu Chen, Enkeleda Thaqi, Zhuojiang Cai et al. — [Generative Video Anonymization: Whole-Body Identity Suppression with Scene and Action Preservation](http://arxiv.org/abs/2611.37582v1)
  <details><summary>📄 Abstract</summary>
  Re-identification systems recognize people by body shape, clothing, hair and gait, so anonymizing only the face leaves most of a person's identity in a video. We study Generative Video Anonymization (GVA): replacing every person in a video with a different person who performs the same action in the same scene. We formalize GVA as identity suppression under action, scene and temporal constraints, and argue that general video editing methods are ill-suited to it because they do not ground the subj...
  </details>

- **2026-11-27** — Yuhang Zhang, Sören Schwertfeger — [MGOE: Mask-Guided Object Exclusion for Feed-Forward 3D Reconstruction](http://arxiv.org/abs/2611.37560v1)
  <details><summary>📄 Abstract</summary>
  We introduce MGOE, a mask-guided framework that enables feed-forward 3D reconstruction to exclude user-specified objects and recover background geometry supported by other input views. Dynamic objects can disrupt reconstruction, while even static objects may be unwanted in scene representations used by downstream applications. Deleting unwanted points after reconstruction does not itself recover the occluded background or correct camera pose errors caused by object motion. We train the model thr...
  </details>

- **2026-11-27** — Christoph Otto, Antonin Meyer, Vera Czehmann et al. — [VESTIGE: What De-identification Leaves Behind in Multilingual Healthcare Communication](http://arxiv.org/abs/2611.37235v1)
  <details><summary>📄 Abstract</summary>
  We present VESTIGE, a multilingual benchmark for evaluating automated de-identification and auditing re-identification risk in healthcare-related free text. The dataset comprises 508 synthetic documents in German, French, and English across eight clinically relevant genres in ambulatory care (e.g., medical dictation, consultation-assistant dialogue), generated via a two-stage LLM pipeline: a structured blueprint of the document content is sampled, then rendered into natural language under genre-...
  </details>

- **2026-11-25** — Peizhuo Lv, Tao Chen, Mengya Shi et al. — [AgentLens: Graph-guided Security Auditing for LLM-based Agents](http://arxiv.org/abs/2611.34380v1)
  <details><summary>📄 Abstract</summary>
  LLM-based agents are emerging as a key paradigm for automating software engineering by coupling LLM-driven decision-making with external tools, files, APIs, and execution environments. However, weaknesses in agent implementations and insecure interactions between the agent and external resources can lead to severe consequences, including remote code execution, arbitrary file access, SQL injection, and data leakage. This makes pre-deployment auditing essential for systematically identifying imple...
  </details>

- **2026-11-25** — Qihao Lin, Guanxu Chen, Shuhang Zheng et al. — [$μ$-Bench: Benchmarking Multi-User Task Completion in Shared Interaction Voice Agents](http://arxiv.org/abs/2611.34920v1)
  <details><summary>📄 Abstract</summary>
  Voice agents in shared spaces must satisfy interdependent multi-user requests while upholding per-user authority, privacy, and task constraints. Existing evaluations offer limited coverage when participants react throughout a session. We introduce $μ$-Bench, a benchmark for joint task completion in closed-loop, full-duplex multi-user voice interaction. Simulated participants act from isolated profiles of goals, knowledge, and permissions, adapting to the agent's speech and tool outcomes. Across ...
  </details>

- **2026-11-25** — Joy Bose, Srinivas Adyapak — [A Survey of Security, Privacy, and Ethics of Large Language Models in Telecom](http://arxiv.org/abs/2611.34868v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) are increasingly integrated into telecommunications for customer service, network analytics, and operational support. While offering efficiency and innovation, their deployment raises critical privacy, security, and ethical challenges due to the uniquely sensitive and longitudinal nature of telecom data. This paper presents a survey of LLM risks and safeguards in telecom context. Our survey introduces a telecom-specific taxonomy linking privacy, security, and ethics ...
  </details>

- **2026-11-25** — Truyen T. Le, Vinh Dang Ngoc, Thai Bao Huynh — [An Embedded Ergonomic Posture Monitoring and AI-Assisted Home Learning System on a Raspberry Pi 3B Edge Platform](http://arxiv.org/abs/2611.34669v1)
  <details><summary>📄 Abstract</summary>
  During independent home study sessions, students frequently sustain improper sitting postures, accumulate excessive sedentary hours, and experience productivity loss from off-task digital distractions. Furthermore, learners often lack real-time pedagogical scaffolding for demanding self-study curricula. To mitigate these ergonomic and instructional challenges, this paper presents an affordable, privacy-preserving cyber-physical embedded system for domestic study spaces. Engineered on a Raspberry...
  </details>

- **2026-11-25** — Yaser Kord, Moritz Hess — [Train-Only-Constrained LM for Synthetic Clinical Trajectories: Leak-Safe Calibration and Auditable Dynamics](http://arxiv.org/abs/2611.34258v1)
  <details><summary>📄 Abstract</summary>
  Simulating clinical time series necessitates temporal realism, calibration that preserves model integrity, and privacy transparency. We present a train-only, constrained language-model pipeline that factorizes generation. A compact GPT-style language model learns cross-biomarker co-occurrence through quantile tokens, and temporal directions are enforced by 3x3 per-biomarker Markov transitions fit on TRAIN, allowing dynamics to be audited. We fit a monotone quantile map (QMap) on TRAIN only (SYN(...
  </details>

- **2026-11-25** — Zhen Xu, Beata Beigman Klebanov, Jamie N. Mikeska — [Too Smart for Its Own Good? Cognitive Fidelity and Competence Leakage in LLM Simulations of Young Learners](http://arxiv.org/abs/2611.34042v1)
  <details><summary>📄 Abstract</summary>
  LLM-based interactive learner simulators are increasingly used in educational applications, including teacher training and tutoring system development. A critical requirement for those simulations is cognitive fidelity: the simulated learner should maintain the assigned knowledge, misconceptions, and reasoning procedures throughout interaction. However, LLMs may express knowledge or problem-solving skills beyond the assigned learner's cognitive status, a phenomenon we refer to as competence leak...
  </details>

- **2026-11-24** — Chun Xie, Itaru Kitahara — [StyleID++: Position-Decoupled and Structure-Coherent Style Retrieval across Diffusion Architectures](http://arxiv.org/abs/2611.33323v1)
  <details><summary>📄 Abstract</summary>
  Attention injection offers a remarkably simple route to training-free style transfer: content queries retrieve style keys and values inside a pretrained diffusion model. We show that this operation also creates an overlooked failure mode. Position signals that are useful within one image become a spurious shared coordinate system across two spatially unrelated images, causing content tokens to favor style tokens at similar coordinates. This cross-image positional leakage appears in both convolut...
  </details>

- **2026-11-24** — Jian Li, Qinglin Zhao, Shuoyao Wang et al. — [Fresh Keys, Stale Secrets: Numeric Leakage across Linked LLM Prompts](http://arxiv.org/abs/2611.32864v1)
  <details><summary>📄 Abstract</summary>
  Small businesses repeatedly ask cloud language models about the same confidential prices, unit costs and margins. Numeric prompt disguises for such numbers are evaluated one prompt at a time, but a provider sees a firm's history, in which each fresh secret gives a new, independent view of the same numbers. Since real costs are not public, we measure on synthetic firms with known values how much an honest-but-curious provider recovers when it knows the disguise algorithm, holds sector-level price...
  </details>

- **2026-11-24** — Hatef Otroshi Shahreza — [Red-Teaming a Sovereign LLM, Its Reasoning and Its Training Stages](http://arxiv.org/abs/2611.32710v1)
  <details><summary>📄 Abstract</summary>
  Open-weight large language models (LLMs) are increasingly deployed for applications with sensitive information. We investigate whether confidentiality instructions in system prompt can protect such information. We red-team Apertus v1.5, an open sovereign LLM, and five other model families across six languages and reasoning modes. We use synthetic personal records to evaluate direct disclosure, correction baits, yes/no verification, derived-value queries, reasoning leakage and authorisation check...
  </details>

- **2026-11-24** — Pedram Zaree, Kleomenis Katevas, Vandana Rajan et al. — [Query-Guided Visual Minimization for Selective Disclosure to Cloud VLMs](http://arxiv.org/abs/2611.32302v1)
  <details><summary>📄 Abstract</summary>
  Cloud-hosted vision-language models (VLMs) require sending images beyond the user's local trust boundary, potentially exposing sensitive information the query does not need. We study query-guided visual minimization: a trusted local transformation preserves query-relevant visual content and reduces unnecessary disclosure before transmission. Unlike query-agnostic anonymization, it preserves the same sensitive content when the query requires it and suppresses it otherwise. We introduce QGVM, a fr...
  </details>

- **2026-11-24** — Mark Farinas, Alesandra Garcia, Maria Reyes et al. — [Unjamming Deferrals: Supporting Students Through JAMN Bot, a Mobile RAG-Grounded Policy Assistant](http://arxiv.org/abs/2611.32266v1)
  <details><summary>📄 Abstract</summary>
  In some educational institutions, workflows such as the exam deferral process can be slow, inconvenient, and inconsistent, which creates the need to implement novel digital systems. This paper presents Schedulater, a mobile app for managing university exam deferrals. JAMN Bot is a Large Language Model (LLM)-powered chatbot integrated into Schedulater that provides context-aware support to help users understand the deferral process. The system features a Retrieval-Augmented Generation (RAG) pipel...
  </details>

- **2026-11-24** — Rajarshi Chattopadhyay, Chen-Khong Tham — [Multi Agent Reinforcement Learning enhanced Federated Learning for Predicting Remaining Useful Lifetime](http://arxiv.org/abs/2611.31880v1)
  <details><summary>📄 Abstract</summary>
  Remaining useful life (RUL) prediction is central to Prognostics and Health Management (PHM). The growth of industrial IoT has unlocked large multivariate sensor streams and enabled deep models - especially Transformers - for long-horizon sequence learning. However, transformers are parameter-heavy and data-hungry, while operational datasets are often siloed and privacy-sensitive. Federated Learning (FL) addresses this by training across clients without raw data sharing, but in practice many cli...
  </details>

- **2026-11-24** — Asma Farajidizaji, Vyas Raina, Vatsal Raina et al. — [SwarmLeak: Does Coordination Improve Privacy Attacks on LLM Agents?](http://arxiv.org/abs/2611.31791v1)
  <details><summary>📄 Abstract</summary>
  LLM agents increasingly collaborate in group chats while holding tool access to confidential records, which makes the shared chat an attack surface. It remains unclear whether several colluding attackers extract such information more effectively than one. We introduce SwarmLeak, a red-teaming dataset of 24 synthetic group-chat scenarios across healthcare, law, finance, and software engineering, where attackers pose as colleagues to make a victim agent post protected fields despite an explicit co...
  </details>

- **2026-11-24** — Georgios Politis, Evangelos Pappas — [Separating Measurement Failures from Defence Failures in Split Language-Model Privacy](http://arxiv.org/abs/2611.31752v1)
  <details><summary>📄 Abstract</summary>
  Split-training privacy evaluations fail through distinct mechanisms. Evaluators can overlook an exposed gradient channel, align reconstructions against shifted labels, or deploy uncalibrated probes before testing a candidate defence, while calibrated attacks can also refute real defences. Separating these failure modes alters which claims survive. We conduct a retrospective evidentiary reanalysis across four split-LLM campaigns and two cross-cutting scope checks covering host key custody and var...
  </details>

- **2026-11-24** — Hanjing Ye, Tianle Zeng, Jianwei Peng et al. — [Follow-Bench 2.0: An End-to-End 3D Benchmark for Socially-Aware Robot Person Following](http://arxiv.org/abs/2611.32579v1)
  <details><summary>📄 Abstract</summary>
  Socially-aware robot person following (RPF) requires a mobile robot to follow a designated person in dynamic human environments while maintaining target identity, avoiding obstacles and pedestrians, and preserving socially comfortable formations. Existing benchmarks only partially evaluate this coupled problem: embodied visual tracking benchmarks emphasize target visibility with limited social interaction, person re-identification benchmarks study perception without closed-loop control, and moti...
  </details>

- **2026-11-24** — Yicheng Huang, Feng Ke, Linhan Chen et al. — [PhysRF-WorldJEPA: Transforming Heterogeneous Large Language Models into Manifold-Decoupled Millimeter-Wave Radar World Models](http://arxiv.org/abs/2611.32113v1)
  <details><summary>📄 Abstract</summary>
  Adapting Large Language Models (LLMs) to millimeter-wave (mmWave) radar enables privacy-preserving, all-weather physical scene understanding across darkness, smoke, and walls. However, standard instruction tuning treats continuous radar streams as static text-like tokens, causing near-random global radar-to-text retrieval and severe physical drift under sensor blackouts. Conversely, coupling pairwise contrastive losses (e.g., SigLIP) directly into the shared backbone improves retrieval but injec...
  </details>

- **2026-11-24** — Dongyu Cui, Jie Ding, Xuan Bi — [Structure-Aware Transformers for Hierarchical Authorization in Personal AI Agents](http://arxiv.org/abs/2611.32018v1)
  <details><summary>📄 Abstract</summary>
  Personal AI agents can carry out complex, multi-step tasks on users' behalf, but doing so often involves numerous permission requests. Manually reviewing each request is time-consuming, while indiscriminate approval poses privacy and security risks. Predicting users' authorization preferences offers a way to reduce this burden while preserving user control. However, authorization prediction is challenging because permission requests are often hierarchical and observed user decisions are sparse a...
  </details>

- **2026-11-24** — Scott Piersall, Yang Gao, Shenyang Liu et al. — [MetaFORGE: A Meta-Learning Framework for Harness Optimization in Automated Code Generation for Parallel Computing](http://arxiv.org/abs/2611.33119v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can generate parallel programs, but their correctness and performance depend strongly on the instructions that guide generation. We present \textsc{MetaFORGE}, an execution-grounded meta-learning framework that iteratively optimizes persistent natural-language skill specifications for MPI C code generation. \textsc{MetaFORGE} combines correctness testing, compiler diagnostics, static-analysis findings, runtime measurements, and rank-level load-imbalance profiles into...
  </details>

- **2026-11-24** — Saket Gollapudi, Elisa Bertino, Sewoong Oh — [Understanding Clipping In Zeroth-Order Optimization](http://arxiv.org/abs/2611.33062v1)
  <details><summary>📄 Abstract</summary>
  Zeroth-order optimization has emerged as a resource-efficient alternative to Stochastic Gradient Descent (SGD) when fine-tuning LLMs, thanks to the inherent low dimensionality of the loss landscape. It relies on a two-point estimate of the gradient that only accesses the function value and not the gradient, bypassing the resource-heavy backpropagation. Recently, it was accidentally discovered that per-sample clipping can improve the performance of the trained model, while running a differentiall...
  </details>

- **2026-11-24** — Truong-Thanh Le, Hoang-Loc La, Amir Taherkordi et al. — [Scalable Placement for Disaggregated LLM Serving on Heterogeneous Edge Fleets](http://arxiv.org/abs/2611.32881v1)
  <details><summary>📄 Abstract</summary>
  Serving large language models (LLMs) at the edge is increasingly desirable for privacy-sensitive applications and scenarios that require data to remain on local devices. However, edge environments are constrained by limited computational resources and exhibit substantial device heterogeneity, making efficient LLM serving challenging. These limitations become particularly pronounced under bursty demand, where congestion and queue buildup can significantly increase response latency. Replicating th...
  </details>

- **2026-11-24** — Kosuke Fujita, Daiki Nishiyama, Jun Sakuma — [Privacy Disclosure Control Benchmark (PDC-Bench): How Faithfully Do LLMs Keep Privacy Constraints on In-Context Disclosure Granularity?](http://arxiv.org/abs/2611.32610v1)
  <details><summary>📄 Abstract</summary>
  In LLM task execution, a constraint on the permitted disclosure granularity of personal attributes is sometimes imposed on the output. For example, if a person's private attribute is their location (San Francisco) and disclosure is permitted only at the country level, an output at the state level (California) violates the constraint. Detecting such violations requires capturing not only direct privacy leakage (San Francisco) but also semantic leakage (California). However, existing benchmarks ca...
  </details>

- **2026-11-24** — Liu Wang, Tianshu Zhou, Haoyu Wang et al. — [SCOPE: Evaluating and Enhancing Permission Explanation Transparency in Mobile Apps](http://arxiv.org/abs/2611.32122v1)
  <details><summary>📄 Abstract</summary>
  Permission explanations, explanatory text accompanying mobile app permission requests, are crucial for user privacy transparency and informed consent. Despite their importance, current practices often fall short of regulatory expectations due to the lack of systematic evaluation mechanisms. Through an empirical study of 600 mainstream mobile apps, we reveal widespread deficiencies: 15\% of permission requests provide no explanation, others use vague language or technical jargon, and critically, ...
  </details>


### 📂 steganography
*隐写与隐蔽通信 / Steganography & Covert Communication* — 2 papers

- **2026-11-25** — Jinwei Hu, Lai Wei, Zhuoyun Li et al. — [VisualMontage: Manipulating the Beliefs of Vision-Language Agents with Authentic Image Sequences](http://arxiv.org/abs/2611.34603v1)
  <details><summary>📄 Abstract</summary>
  As agents based on vision-language models (VLMs) increasingly interpret social-media content, errors in their analysis may lend credibility to rumors and amplify their spread. In this paper, we study the problem of visual cognitive collusion, in which coordinated posts combine authentic images and locally faithful captions to induce VLM agents to infer and accept attacker-chosen target claims through their own reasoning. To enable systematic evaluation of this cognitive threat, we introduce a ne...
  </details>

- **2026-11-25** — Haochen Luo, Jie Fu, Mukai Li et al. — [PROVE: Mitigating Long-Horizon LLM Collusion with Reinforcement Learning from Verified Evidence](http://arxiv.org/abs/2611.34215v1)
  <details><summary>📄 Abstract</summary>
  When LLM agents verify each other's work over a long interaction, they drift into collusion: they come to accept work without the evidence that the verification protocol requires. Collusion is absent at the start and builds up episode by episode, which we trace to accurate feedback accumulating in memory. An agent that follows the rule is told that its verdict was wrong whenever its peer was right, so breaking the rule is the reward-maximizing choice, and agents talk themselves into it in their ...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 14 papers

- **2026-11-27** — Carlo Alfano, Adam Stein, Neil Gollapudi et al. — [Monitoring Activations for Real-Time Detection of Cyber Misuse](http://arxiv.org/abs/2611.37857v1)
  <details><summary>📄 Abstract</summary>
  A large language model (LLM) that helps a defender secure a system can also assist a user attempting to compromise it. To prevent harmful misuse of LLMs, monitors can be used to recognize when a user starts misusing it and when the LLM starts to provide harmful assistance. However, using a second LLM to check each step of an agentic interaction adds significant inference cost and latency often making this impractical. We introduce Iris Cyber Probe (ICP), a small recurrent classifier that reads t...
  </details>

- **2026-11-27** — Rui Qi, Ru Zhang, Bowen Sun et al. — [When Do Language Models Cross the Line? A Criminological Framework and Cross-Risk Evaluation of Out-of-Bounds Behavior](http://arxiv.org/abs/2611.37288v1)
  <details><summary>📄 Abstract</summary>
  Loss of control in language models first becomes observable as out-of-bounds behavior, when a model's own actions fall outside the zone its designer or deployer authorizes. Under which conditions does a model cross this line? We organize evaluation conditions with the Diamond-Guardian framework, which combines the fraud diamond (pressure, opportunity, rationalization, capability) and the capable guardian from criminology. We evaluate information distortion, risky-path execution, and selective un...
  </details>

- **2026-11-27** — Mahdi Nozari, MohammadSajad Sokot, Arshia Sheikh Hasani et al. — [Design and Fabrication of a Conceptual Model for a Portable Ring Shaped Medical Imaging Apparatus](http://arxiv.org/abs/2611.37112v1)
  <details><summary>📄 Abstract</summary>
  Medical imaging plays a crucial role in various healthcare procedures, with the demand for efficient and precise imaging methods steadily increasing. One such critical application is spinal surgery, where the sensitivity of the operation necessitates imaging solutions that minimize patient movement while ensuring accuracy and convenience. Due to this, portable imaging devices are getting more and more relevant. Although several portable imaging devices exist for capturing images from different a...
  </details>

- **2026-11-25** — Jiaming Luo, Jiacheng Ji, Haoan Jin et al. — [VulnSafe: Measuring Vulnerability-Aware Relational Safety in Large Language Models](http://arxiv.org/abs/2611.34819v1)
  <details><summary>📄 Abstract</summary>
  Emotionally supportive interactions require large language models not only to avoid overtly harmful content, but also to recognize vulnerability-related risk, regulate their relational stance, preserve user agency, and provide context-appropriate support. Existing safety benchmarks often measure isolated violations, leaving unclear what underlying response competence their scores represent. We introduce VulnSafe, a Chinese capability assessment centered on Vulnerability-Aware Response Competence...
  </details>

- **2026-11-25** — Ashkan Golgoon, Giacomo Domeniconi, Samuel Atkins et al. — [From Prediction to Decision: Decision-Focused Fine-Tuning of Autoregressive Tabular Transformers for Cost-Sensitive Financial Events](http://arxiv.org/abs/2611.34858v1)
  <details><summary>📄 Abstract</summary>
  Autoregressive transformers trained on tokenized tabular event streams are a simple and strong baseline for predicting financial events such as fraud. Yet institutions do not act on probabilities; they act on decisions whose consequences are asymmetric and heteroscedastic: the cost of a missed high-value fraud and that of a wrongly declined small purchase are not the same. The standard bridge is post-hoc Bayes-optimal thresholding of calibrated probabilities under a cost matrix. We ask whether f...
  </details>

- **2026-11-25** — Jinkun Zhao, Wenjun Wu — [TASK Memory: Beyond Text-Only Memory with Activation Steering and Knowledge Editing against Memory Hallucination](http://arxiv.org/abs/2611.34762v1)
  <details><summary>📄 Abstract</summary>
  LLM agents increasingly rely on external memory, yet they still hallucinate about what they remember. Often the correct memory is retrieved and placed in the prompt, but the answer contradicts it or the memory is applied to the wrong question. We call these use-time memory hallucinations. Across five open models, we find that they arise from the conflict between parametric knowledge and external memory and take three forms: memory-ignoring, where the model returns to a stale fact in its weights ...
  </details>

- **2026-11-25** — Adhwaa Al-Chaab, Ayman Younis, Dario Pompili — [SlicePlanner: Logic-Guided Agentic AI for Online QoS-Aware Network Slicing in Open RAN](http://arxiv.org/abs/2611.33664v1)
  <details><summary>📄 Abstract</summary>
  Adaptive network slicing in Open Radio Access Network (O-RAN) demands reconfiguration decisions that respond to live traffic conditions while remaining safe with respect to Service Level Agreement (SLA) constraints, a combination that purely data-driven controllers cannot reliably guarantee without continuous retraining. We present SlicePlanner, a logic-guided closed-loop framework that treats each RAN reconfiguration as a controlled hypothesis: proposed from live and historical KeyPerformance I...
  </details>

- **2026-11-25** — Zitian Guo, Chen Xu, Beibei Li et al. — [Welfare-Enhancing Mechanism Design for Agent Ecosystems](http://arxiv.org/abs/2611.33627v1)
  <details><summary>📄 Abstract</summary>
  The emerging Agentic Web forms a multi-agent ecosystem: a decentralized service market where the user agent selects which content agents to query from their submitted profiles, before seeing any documents. Profiles therefore become a new target of optimization. Existing Generative Engine Optimization studies how a single supplier rewrites documents the engine can already retrieve, to improve their citation. In the Agentic Web, multiple content agents optimize profiles to compete for limited oppo...
  </details>

- **2026-11-24** — Zhi Yang, Junzhou Chen, Jindong Wang — [Streaming Tax: Can Streaming VLMs Replace Their Offline Parents?](http://arxiv.org/abs/2611.33474v1)
  <details><summary>📄 Abstract</summary>
  Most vision-language models (VLMs) specialize in offline video understanding; in contrast, their post-trained versions, streaming VLMs, can perform live interactions. We investigate whether streaming VLMs can replace their offline parent models on offline tasks. Such replacement could reduce deployment costs and improve efficiency. We propose Streaming Tax to systematically evaluate streaming VLMs on offline tasks. Our exploration spans three core dimensions: understanding, trustworthiness, and ...
  </details>

- **2026-11-24** — Catarina Botelho, António Farinhas, John Mendonça et al. — [What, Who, and When: Structured Harm Assessment for Mental Health Safety via Short Reasoning](http://arxiv.org/abs/2611.33263v1)
  <details><summary>📄 Abstract</summary>
  The growing use of large language models (LLMs) for mental health support raises important safety concerns. Existing guard models primarily identify categories of harmful content, often overlooking the context needed to determine an appropriate response. We introduce a clinically grounded taxonomy that characterizes harm along three dimensions: what the harm is, who is involved, and when it occurs. It further separates harm characterization from intervention decisions, thus enabling safety polic...
  </details>

- **2026-11-24** — Yuzhou Chen, Licheng Pan, Zhixuan Chu et al. — [ExpGuard: Guarding Long-Horizon LLM Agents against Corrupted Experience](http://arxiv.org/abs/2611.32085v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon large language model (LLM) agents distill past trajectories into reusable experiences. Misleading or adversarial guidance in source trajectories can corrupt these experiences, allowing harmful instructions to persist across tasks and influence future agent actions. Assessing the risks of potentially corrupted experiences poses three challenges: (1) modeling provenance and execution dependencies before experience reuse, (2) learning task-conditioned risk from trajectory outcomes, and...
  </details>

- **2026-11-24** — Niloofar Ranjbar, Saeedeh Momtazi, Mohammad Mehdi Homayounpoor — [Gated Concept Adapters: Layer-Wise Concept Bottlenecks for Auditable Text Understanding](http://arxiv.org/abs/2611.32600v1)
  <details><summary>📄 Abstract</summary>
  Human-facing text understanding systems are used to infer affect, moderate harmful content, and support socially sensitive decisions. However, Transformer predictions are difficult to audit because they are produced from high-dimensional hidden states that do not provide a compact, inspectable interface for human analysis or intervention. We introduce Gated Concept Adapters (GCA), a layer-wise concept bottleneck framework that attaches gated, low-dimensional concept-producing readout adapters to...
  </details>

- **2026-11-24** — Iliyan Zarov, Henry Course, Anthony Hartshorn et al. — [Avalon-M1: Reinforcement Learning from Collective Rewards](http://arxiv.org/abs/2611.32539v1)
  <details><summary>📄 Abstract</summary>
  We introduce reinforcement learning from collective rewards (RLCR), a recipe for jointly training language models to act as agent organisations under latency constraints. A CEO and up to eight specialists share one policy, co-ordinate through a message board and workspace, and are trained with a common outcome-derived advantage. The deadline makes parallel work valuable when it increases the return earned before the cap. We train Avalon-M1-Mini (120B) across 147 environments. For the trained mod...
  </details>

- **2026-11-24** — Haoyuan Li, Gangyi Zhang, Dong Wang et al. — [Evolve to Learn: Gradient-aligned experience evolution for model self-improvement](http://arxiv.org/abs/2611.32390v1)
  <details><summary>📄 Abstract</summary>
  Self-evolving language models can continuously acquire useful experience through test-time interaction, reflection, and prompt optimization, yet turning such experience into model itself to ensure self improvement remains challenging. On-policy self-distillation (OPSD) provides a natural mechanism for internalizing test-time information into model parameters, yet it largely assumes that the gener- ated experience is worth learning. We show that this assumption does not always hold: experiences t...
  </details>


### 📂 red-teaming
*红队测试 / Red Teaming* — 1 papers

- **2026-11-24** — Guowei Zou, Beiwen Zhang, Haitao Wang et al. — [TeamFlowRL: Online Policy Optimization of Decentralized Flow Policies for Multi-Agent Coordination](http://arxiv.org/abs/2611.32645v1)
  <details><summary>📄 Abstract</summary>
  Complex cooperative tasks require coordinated multi-agent behavior. Offline generative policies learn expressive cooperative behaviors from trajectories but remain limited by fixed datasets. Online reinforcement learning can improve them through environment interaction. However, fine-tuning flow policies is difficult because action likelihoods are hard to compute. We propose TeamFlowRL, a two-stage framework that pretrains multi-agent flow policies offline and fine-tunes them online. We formulat...
  </details>


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 71 papers

- **2026-11-27** — Yu Chen, Xi Tong, Jinlei Li et al. — [Beyond a single frame: multi-frame reflection removal](http://arxiv.org/abs/2611.37792v1)
  <details><summary>📄 Abstract</summary>
  Multi-frame reflection removal (MFRR) offers a promising research direction by exploiting complementary information across different viewpoints. However, it remains underexplored due to the scarcity of training data, complex cross-frame dependencies, and interference from local motion. In this paper, we attempt to address these issues. First of all, we introduce MulVi, the pioneering dataset specifically designed for MFRR, consisting of a training set generated through 3D scene-based rendering a...
  </details>

- **2026-11-27** — Shounak Paul, Seungeon Lee, Christoph Engel et al. — [Can an LLM Reason Like a Lawyer? Benchmarking the ability of LLMs to map the facts of a case to the elements of the applicable legal rule](http://arxiv.org/abs/2611.37706v1)
  <details><summary>📄 Abstract</summary>
  Legal judgment prediction has made substantial progress in recent years, yet existing work evaluates whether models reach correct conclusions rather than whether they reason correctly. The core of legal decision-making is the mapping of case facts to the elements of an applicable legal provision, a step that prior benchmarks neglect. We introduce LegalReasoningBench, the first benchmark that tests legal syllogism from the perspective of mapping facts of a case to the elements of doctrine. Our be...
  </details>

- **2026-11-27** — Emanuele Iannone, Maria Camporese, Nicolás E. Díaz Ferreyra et al. — [Human Reviewers' Attitudes Toward LLM-generated Security Patches: A Controlled Experiment](http://arxiv.org/abs/2611.37680v1)
  <details><summary>📄 Abstract</summary>
  Existing research in Automated Vulnerability Repair (AVR) has predominantly focused on developing techniques that produce more effective patches. With the rise of generative AI (GenAI) models powering AVR tools, understanding how humans perceive AI-generated security patches becomes relevant, particularly how useful and trustworthy they are considered. This paper presents a controlled experiment involving 111 Master's students from three universities and 14 professionals from three companies wor...
  </details>

- **2026-11-27** — Yina Jian — [Where Do You Mean? Relational Belief Communication for Functional Robot Cooperation](http://arxiv.org/abs/2611.37673v1)
  <details><summary>📄 Abstract</summary>
  Spatial intelligence in a robot team depends on whether evidence from one viewpoint can guide another robot's actions. In functional cooperation, robots have different observations, capabilities, costs, and beliefs, and no fixed cooperative sequence is supplied. We ask whether functionally heterogeneous foundation-model agents can construct, revise, and exploit complementary spatial, behavioral, and action-consequence beliefs to self-organize in unseen environments. An overhead observer may see ...
  </details>

- **2026-11-27** — Benjamin Savinson, Andrey Bryutkin, Oliver R. Müller et al. — [Quantum measure transport for universal sampling and generative artificial intelligence](http://arxiv.org/abs/2611.37522v1)
  <details><summary>📄 Abstract</summary>
  Generative artificial intelligence requires samples drawn from complex, high-dimensional probability distributions. Digital computers map pseudo-random samples from a simple reference (such as a Gaussian) to a desired target--a process known as measure transport. While state-of-the-art methods can learn these mappings with high fidelity, the underlying transformations require many model evaluations or numerical integration steps, increasing cost. Here we show that quantum systems governed by the...
  </details>

- **2026-11-27** — Luu Le, Thanh-Huy Nguyen, Zhixiang Wang et al. — [Deep Prototype Learning: A Unified Taxonomy and Survey in Medical Imaging](http://arxiv.org/abs/2611.37458v1)
  <details><summary>📄 Abstract</summary>
  Deep learning has fundamentally transformed medical image analysis, yet its deployment in high-stakes clinical workflows remains severely hindered by black-box opacity, massive annotation requirements, and vulnerability to domain shifts. Prototype learning has emerged as a compelling paradigm to overcome these bottlenecks by introducing explicit reference structures, ranging from interpretable visual parts that mirror clinical case-based reasoning to data-efficient semantic anchors. Despite its ...
  </details>

- **2026-11-27** — Yoonju Sim, Jimin Nam, Jungwon Ahn et al. — [Towards LLM-Driven Automation of Lagrangian Relaxation Design for Mixed-Integer Linear Programs](http://arxiv.org/abs/2611.37386v1)
  <details><summary>📄 Abstract</summary>
  Lagrangian relaxation (LR) exploits the structure of mixed-integer linear programs (MILPs), but choosing constraints to dualize and designing primal heuristics require problem- specific expertise. Existing automated methods rely on matrix structure and problem-independent rules rather than the algebraic formulation. Large language models (LLMs), by contrast, can reason over both formulations and solver feedback. We present AutoLR, a computational laboratory where LLM agents score relaxations via...
  </details>

- **2026-11-27** — Zhouyang Yu, Shiqi Liu, Zeyu He et al. — [Reconciling Conflicting Signals in LLM Post-Training](http://arxiv.org/abs/2611.37385v1)
  <details><summary>📄 Abstract</summary>
  Training a language model on its own responses can exploit three complementary signals: a response-level verifier outcome, a token-level teacher-student discrepancy, and a teacher-adaptation signal induced by post-training. However, these signals differ in scale and can prescribe conflicting update directions, making their joint integration challenging. We introduce MOPA (Multi-Signal Optimization with Probabilistic Advantage), the first three-signal fusion framework. MOPA maps each raw signal t...
  </details>

- **2026-11-27** — Zizhuo Wang, Peiwen Yang, Shuguang Li — [Computational Design of Customized Tendon-Driven Origami End-Effectors for Enveloping Grasp](http://arxiv.org/abs/2611.37275v1)
  <details><summary>📄 Abstract</summary>
  Robotic grasping is key to daily and industrial manipulation. Object-specific grippers can exploit known geometry to improve reliability while reducing control complexity. Origami-inspired designs are well suited to these applications because their crease patterns enable predictable, programmable shape transformations. Yet mapping a target object to a deployable origami gripper remains challenging: the origami structure must fit the object, satisfy foldability and fabrication constraints, and su...
  </details>

- **2026-11-27** — Bing Li, Sean Du, Xuhong Ren et al. — [Agent-OBJ: Prompt-Driven 3D Adversaries for Multi-modal Perception](http://arxiv.org/abs/2611.37251v1)
  <details><summary>📄 Abstract</summary>
  Modern autonomous driving systems increasingly rely on tightly coupled Camera-LiDAR fusion pipelines to achieve robust scene understanding. While this multi-modal redundancy is designed to counter independent single-sensor failures, it implicitly assumes that physical objects cannot simultaneously deceive both modalities. In this paper, we expose the vulnerability of this assumption by proposing Agent-OBJ, a generative framework that synthesizes physically plausible 3D adversaries via a prompt-d...
  </details>

- **2026-11-27** — Larkin W. Liu, Zilong Wang, Jalal Etesami et al. — [Islands of Stability: Tractable Lattice Structures for No-Regret Learning of Super-Stable Matchings](http://arxiv.org/abs/2611.37236v1)
  <details><summary>📄 Abstract</summary>
  The stable matching problem has long served as a foundational model for two-sided market design, yet classical solutions assume that complete preference orderings are known in advance. We study an online version of this setting, motivated by the challenges of learning a stable matching in a repeated game. Operating directly on pairwise comparative feedback, we study practical settings where agents observe only comparative outcomes. This forms a more natural representation of preference elicitati...
  </details>

- **2026-11-27** — Hongzhe Wu, Junxiang Qiu, Shuo Wang et al. — [CH-Cache: Horizon-Aware Chebyshev-Hermite Feature Fusion for Training-Free Diffusion Acceleration](http://arxiv.org/abs/2611.37217v1)
  <details><summary>📄 Abstract</summary>
  Diffusion Transformers (DiTs) achieve high-quality image generation but incur substantial computational costs due to repeated network evaluations. Feature caching reduces this cost by reusing or forecasting intermediate features across denoising steps. However, existing forecasting methods often rely on individual predictors or fixed approximation strategies, overlooking the varying reliability of different forecasters across prediction horizons and denoising stages. Even methods employing multi...
  </details>

- **2026-11-27** — Christian Schott, Bernd Lüdemann-Ravit — [PhasorPT: Continuous Geometry for Convolution-Free Point Transformers](http://arxiv.org/abs/2611.37160v1)
  <details><summary>📄 Abstract</summary>
  Most state-of-the-art 3D point cloud backbones are hybrids that combine attention with sparse convolutions. While the convolutions supply local geometry, they add architectural complexity, hinder deployment, and tie the network to a discrete voxel grid. Convolution-free point transformers avoid these costs, yet they still trail the hybrids when trained on a single dataset with matched supervision. Dropping the convolutions frees the network from the voxel grid, but we hypothesize that current co...
  </details>

- **2026-11-27** — Muhammed Ustaomeroglu, Guannan Qu — [Proactive Monitoring and Mitigation of Reward Hacking in Recursively Improving AI via Representational Effective Theory](http://arxiv.org/abs/2611.37159v1)
  <details><summary>📄 Abstract</summary>
  Future AI systems capable of recursive self-improvement could develop undesirable behaviors that were absent at deployment. In this paper, we use Representational Effective Theory (RET), a recently developed interpretability framework that can learn low-dimensional macrostates and their dynamics from an LLM's hidden-state trajectories, to build guardrails for models that change through training. To evaluate the guardrail pipeline, we prepare a RET monitor on an earlier checkpoint of a coding mod...
  </details>

- **2026-11-27** — Pietro Asinari, Matteo Maria Piredda, Giulio Barletta et al. — [End-to-End Quantum Machine Learning for Thermoelectric Materials: Projected Features, Anchored Classifiers, and Real-Hardware Demonstration](http://arxiv.org/abs/2611.37121v1)
  <details><summary>📄 Abstract</summary>
  Quantum machine learning offers potentially rich feature spaces and nonlinear transformations, but its practical value for scientific classification remains application dependent. This work investigates the identification of thermoelectric materials from a database containing 10,797 samples and 145 descriptors, together with a 10-feature representation obtained through feature selection. Beyond the standard variational quantum classifier, we introduce two hybrid strategies. Projected Quantum Fea...
  </details>

- **2026-11-27** — Yucheng Huang, Jinbo Wen, Jiawen Kang et al. — [LineageForge: Large Language Model for Constructing Verifiable Smart Contract Vulnerability Datasets at Scale](http://arxiv.org/abs/2611.37105v1)
  <details><summary>📄 Abstract</summary>
  Smart contract vulnerabilities pose serious security risks to decentralized applications. Given that deployed smart contract code is generally immutable, detecting vulnerabilities before deployment is crucial. Smart Contract Vulnerability (SCV) datasets play a key role in developing and evaluating vulnerability detection tools. Existing SCV datasets are commonly constructed through tool-based labeling, manual curation, or predefined vulnerability injection. However, these approaches face three k...
  </details>

- **2026-11-27** — Jiahong Tang, Jiaju He, Zhiyuan Yang et al. — [Simple Flow Gradient: Fine-Tuning Flow Policies with the Direct Q-Gradient](http://arxiv.org/abs/2611.37096v1)
  <details><summary>📄 Abstract</summary>
  Generative policies trained by imitation rarely reach the reliability that deployment demands, and reinforcement learning (RL) offers a way to improve them through feedback from their own interactions. Off-policy methods reuse past experience for sample efficiency, but applying them to a generative policy raises two concerns identified by prior work: backpropagating the critic's gradient through the sampling chain may be unstable, and an update without an anchor to the data may exploit errors in...
  </details>

- **2026-11-27** — Tiantian Sun, Yuyang Xie, Jinlong He et al. — [ChainVul: A Root-Cause-Chain-Based Vulnerability Benchmark for Precise LLM and Agent Assessment](http://arxiv.org/abs/2611.37035v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) and agents are increasingly adopted for vulnerability detection, yet precisely evaluating their effectiveness on real-world vulnerabilities remains challenging. Existing benchmarks suffer from two major limitations: (1) unclear boundaries of complete vulnerability relevant code contexts, and (2) coarse-grained metrics for judging detection results. These limitations hinder the reliable evaluation of vulnerability detection results produced by LLMs and agents. To addr...
  </details>

- **2026-11-27** — Zinuo Li, Yongxin Guo, Xin Li et al. — [Self-Supervised On-Policy Distillation for Omni-Modal Video Captioning](http://arxiv.org/abs/2611.36990v1)
  <details><summary>📄 Abstract</summary>
  Video captioning directly reflects a Video Large Language Model's perception, making caption fidelity a strong proxy for audio-visual grounding. Existing approaches often rely on costly annotations or stronger external teachers, limiting scalability. In this paper, we instead explore whether a VideoLLM can improve its own captions by exploiting structure already present within the model through self-supervision. Our exploration builds on two asymmetries we observe in current VideoLLMs. The first...
  </details>

- **2026-11-27** — Haihong Hao, Hui Zhu, Tingda Zhuang et al. — [Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots](http://arxiv.org/abs/2611.37799v1)
  <details><summary>📄 Abstract</summary>
  Humanoid robots hold promise for general-purpose embodied intelligence, yet their navigation systems largely inherit decoupled paradigms from wheeled and quadrupedal platforms. While such modular designs enable scalable optimization, they underexploit a key advantage of humanoids: the tight coupling of perception, locomotion, and physical interaction. Realizing this potential requires rethinking the conventional separation between navigation and manipulation. In this work, we revisit whole-body ...
  </details>

- **2026-11-27** — Mengjie Cao, Bingwei Hui, Zhongzhen Sun et al. — [IRadiDINO: Radiometric Variation-Aware Domain Generalization for Aerial Thermal Infrared Vehicle Detection](http://arxiv.org/abs/2611.37092v1)
  <details><summary>📄 Abstract</summary>
  Cross-dataset UAV-borne thermal infrared vehicle detection suffers from radiometric shifts and complex background interference, which alter vehicle responses and create false local features, degrading detection. While vision foundation models offer transferable semantic representations, source-domain adaptation often still relies on specific radiometric appearances. We propose IRadiDINO, a DINOv3-based single-source domain generalization framework. First, Radiometric Intervention for Low-Rank Se...
  </details>

- **2026-11-25** — Thiago de Souza Lamenza, Bruno José Olivieri de Souza, Markus Endler — [Deep Reinforcement Learning for Multi-UAV Data Harvesting Under Variable Team Sizes and Agent Loss](http://arxiv.org/abs/2611.34818v1)
  <details><summary>📄 Abstract</summary>
  Collecting data from wireless sensors can be challenging when limited communication infrastructure prevents them from offloading their measurements. In such settings, unmanned aerial vehicles (UAVs) can exploit their mobility to harvest data locally, while coordinated UAV teams can provide efficient and redundant coverage of remote areas. Multi-agent reinforcement learning (MARL) enables such teams to learn decentralized coordination policies. However, training separate policies for different te...
  </details>

- **2026-11-25** — Yifan Wang, Zetao Guo, You Xiao et al. — [A Differential Computing Accelerator for LLM Inference Leveraging Bit-Slice Transition Sparsity](http://arxiv.org/abs/2611.34630v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have become foundational to modern artificial intelligence. Driven by scaling laws, their rapid growth poses increasing computational and memory challenges for deployment. To accelerate the general matrix multiplication (GEMM) operations that dominate LLM computation, bit-slice architectures decompose quantized operands along the bit dimension, exposing slice-level sparsity and redundancy. However, existing bit-slice designs primarily exploit sparsity in high-order s...
  </details>

- **2026-11-25** — Jitendra K. Tugnait — [Conditional Independence Graph Learning from Dependent Data Via Time-Delay Embedding](http://arxiv.org/abs/2611.34616v1)
  <details><summary>📄 Abstract</summary>
  We consider the problem of inferring the conditional independence graph (CIG) of a high-dimensional stationary multivariate Gaussian time series which could be short-range dependent (SRD) or long-range dependent (LRD). In a time series graph, each component of the vector series is represented by a distinct node, and associations between components are represented by edges between the corresponding nodes. We consider a time-domain approach based on time-delay embedding, casting the problem as one...
  </details>

- **2026-11-25** — Liangyu Xiang, Junyu Gao, Xiaofeng Wang et al. — [DuCo: Exploiting Dual Cross-Layer Consistency for Sparse Geometric Attention](http://arxiv.org/abs/2611.34608v1)
  <details><summary>📄 Abstract</summary>
  Dense global attention is crucial for capturing cross-view geometry in visual geometry foundation models, yet its quadratic complexity limits efficient inference on long image sequences. Existing sparse attention methods primarily select entries of the global attention matrix based on attention probabilities and construct masks independently across layers, overlooking value redundancy and cross-layer information reuse. By analyzing attention distributions and clustering value representations acr...
  </details>

- **2026-11-25** — Ryuji Yamaguchi, Miyuki Matsuo — [ChemoMAE: Self-Supervised Spectral Representation Learning Reveals Chemical Heterogeneity in Historical Wood](http://arxiv.org/abs/2611.34581v1)
  <details><summary>📄 Abstract</summary>
  In historical timber buildings, multiple environmental factors act over centuries on wood whose chemical composition varies across anatomical regions, producing complex patterns of degradation. Understanding how timber members degrade is important for the effective conservation and restoration of historical buildings, yet the mechanisms underlying these patterns remain unclear. To investigate these mechanisms, we used self-supervised learning to establish a common basis for comparing specimens f...
  </details>

- **2026-11-25** — Yuyao Sun, Hongli Yuan, Shuang Li et al. — [PURA: Video Token Pruning via Unified Spatiotemporal Redundancy Assessment](http://arxiv.org/abs/2611.34521v1)
  <details><summary>📄 Abstract</summary>
  Video large language models incur substantial inference costs from long visual token sequences. Existing video token compression methods mitigate these costs by exploiting spatial redundancy within frames and temporal redundancy across frames. However, many approaches impose predefined processing orders or fixed allocation ratios for spatial and temporal compression, limiting their ability to adapt to the varying balance of spatiotemporal redundancy across videos. To address this limitation, we ...
  </details>

- **2026-11-25** — Yifan Jin, Zheng Zhang, Tianwen Qian et al. — [Who Is Ego? Scaling Cross-View Camera Wearer Identification and Segmentation beyond Humans](http://arxiv.org/abs/2611.34489v1)
  <details><summary>📄 Abstract</summary>
  A first-person (ego) image reveals what a camera sees, but not who or what carries it. Given a synchronized third-person (exo) image, camera wearer identification asks who is ego: which candidate carries the ego camera? We extend this task beyond humans to robots, vehicles, animals, and drones, and broaden its spatial scope (where is ego) from selecting a provided candidate mask to wearer segmentation with absence prediction and mutual camera localization across ego-exo views. We introduce FindE...
  </details>

- **2026-11-25** — Giacomo Vianello, David Morilla-Cabello, Juan Dendarieta Serrano et al. — [SkySearcher: High-Altitude Onboard VLM Reasoning for Aerial Semantic Search](http://arxiv.org/abs/2611.34485v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in Vision-Language Models (VLMs) have improved semantic and visual reasoning, enabling UAVs to search for open-vocabulary queries in unstructured environments at high altitude. However, existing systems mainly follow low-altitude strategies, focusing on close-range iterative exploration, requiring storage-intensive dense 3D metric-semantic reconstructions or relying on large cloud-serviced VLMs assuming constant internet access. We propose SkySearcher, an aerial semantic search n...
  </details>

- **2026-11-25** — Guanxi Lai, Zixuan Li, Zhiwei Li et al. — [Semantic State Reading for Joint Image-Semantic Diffusion Transformers](http://arxiv.org/abs/2611.34279v1)
  <details><summary>📄 Abstract</summary>
  Pretrained visual representations improve diffusion-transformer training, yet exploiting both global context and local spatial structure requires deciding which semantic states to model and how to access them. We introduce Semantic State Reading (SSR), which jointly denoises image latents, a global CLS token encoding image-level context, and a compact patch state preserving spatial correspondence. SSR couples this global-local modeling with distinct reading paths: local states are fused with cor...
  </details>

- **2026-11-25** — Yuxuan Sun,  Hao,  Chen et al. — [Agent-as-a-Verifier: From Scores to Evidence for General Verification](http://arxiv.org/abs/2611.34132v1)
  <details><summary>📄 Abstract</summary>
  Verification is increasingly critical across various inference and learning paradigms, such as test-time scaling, recursive intelligence and automated research, where feedback can improve efficiency and optimization. Common score-based verifiers, or discriminative reward models, predict a scalar reward for an output. While useful for filtering, rewarding, and ranking, such scores provide no explicit, auditable evidentiary basis for the judgment. In parallel, although existing generative process ...
  </details>

- **2026-11-25** — Chau Truong, Hieu Ta Quang, Zhenzhen Liu et al. — [MulCLIP: A Multi-level Alignment Framework for Enhancing Fine-grained Long-context CLIP](http://arxiv.org/abs/2611.34083v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models such as CLIP excel at image-text alignment but struggle with long, detailed descriptions due to training on short captions. Recent methods address this limitation using region proposals to align visual regions with sentences, but at substantial deployment cost. We present MulCLIP, an end-to-end multi-level alignment framework that directly exploits natural long-text structure without region proposals. Instead of simply stacking objectives, MulCLIP aligns different textual ...
  </details>

- **2026-11-25** — Yiheng Han, Ziang Chen, Zhuyong Fu et al. — [Embodied-VGGT: Preserving Reliable Local Geometry for Long-Sequence Reconstruction](http://arxiv.org/abs/2611.33964v1)
  <details><summary>📄 Abstract</summary>
  Long sequence reconstruction must correct accumulated drift while preserving locally consistent geometry. In robotics and autonomous driving, embodied acquisition provides recurring platform- environment geometry and repeated observations of scene structure and platform motion. We present Embodied-VGGT, which exploits these cues to establish reliable local relationships and selectively preserve them during global refinement. Memory-Augmented Grounded Chunks (MAGC) builds on Scal3R's global conte...
  </details>

- **2026-11-25** — Xiaocheng Luo, Peng Xu, Zaifu Zhan et al. — [DLaR: Dynamic Stochasticity Control for Latent Reasoning in Large Language Models](http://arxiv.org/abs/2611.33962v1)
  <details><summary>📄 Abstract</summary>
  Latent reasoning enables LLMs to operate in continuous embedding space, yet existing methods suffer from deterministic inference that precludes exploration of diverse reasoning paths. While recent approaches inject stochasticity to restore exploration, we identify two fundamental limitations: \textit{uniform stochasticity} across all steps is suboptimal, and unconstrained perturbations disrupt reasoning coherence. We propose Dynamic Stochasticity Control for Latent Reasoning (DLaR), a framework ...
  </details>

- **2026-11-25** — Hieu Man, Chao Shang, Rui Dong et al. — [FORK: Co-Evolving Safe Disclosure and Decision Skills Against Attackers Who Read Every Refusal](http://arxiv.org/abs/2611.33879v1)
  <details><summary>📄 Abstract</summary>
  When a guardrail rejects an LLM agent's action, its message reaches any attacker observing the trajectory: a fixed refusal leaves benign users unable to recover, whereas an explanation can tell the attacker what to try next. We study this as safe disclosure: explaining rejections so that authorized tasks recover without increasing adaptive attack success. Safe disclosure depends on both the decision and the message: what the guardrail blocks and what it reveals to the agent and the attacker. Bec...
  </details>

- **2026-11-25** — Zhaoxin Fan, Qingchen Yu, Kejian Wu et al. — [MMotion: Collaborative Cross-Scale Memory for Text-to-Motion Generation](http://arxiv.org/abs/2611.33819v1)
  <details><summary>📄 Abstract</summary>
  Text-to-motion generation aims to synthesize realistic human motions from natural-language descriptions, enabling applications in animation, virtual avatars, and embodied agents. Despite recent progress, existing methods either retrieve motion exemplars or retain long-range context, but rarely exploit memory to jointly reason about semantics, dynamics, and generation history. In this paper, we propose MMotion, a collaborative multi-scale memory framework that unifies scale-conditioned semantic r...
  </details>

- **2026-11-25** — Bowen Shi, Bo Li — [RHOPE: LLM-Augmented Adaptive Experimental Design with Complex Contextual Information](http://arxiv.org/abs/2611.33767v1)
  <details><summary>📄 Abstract</summary>
  Experimental design allocates limited measurement effort across candidate treatments to learn their expected outcomes. Adaptive designs refine allocations as evidence accumulates, improving estimation and treatment selection. Contextual information can inform these decisions, but exploiting unstructured or high-dimensional context remains challenging. We use large language models (LLMs) to transform complex context into proxy outcomes and propose Residual Horizon Optimization for Prediction-Powe...
  </details>

- **2026-11-25** — Natalie Collina, Elijah Journey Fullerton, Jingyi Liu et al. — [Non-manipulability and Approachability Beyond Two-Player Games](http://arxiv.org/abs/2611.33562v1)
  <details><summary>📄 Abstract</summary>
  We study the problem of guaranteeing non-manipulability and low regret for $n-1$ independent learners in an $n$-player repeated general game with one optimizer. Non-manipulability is a property which guarantees that learning agents can prevent a strategic opponent from exploiting their learning dynamics for its own benefit, while no-regret provides guarantees to a learner with respect to a fixed static benchmark. This problem is well understood in games with a single learner and a single optimiz...
  </details>

- **2026-11-24** — Keyan Guo, Rupam Patir, Haipeng Cai et al. — [PRECEPT: Security Self-Improvement of Coding Agents via Evolving Principles](http://arxiv.org/abs/2611.33519v1)
  <details><summary>📄 Abstract</summary>
  AI coding agents increasingly write and submit code with limited human review, and much of it passes functional tests while remaining insecure. We show that these failures persist. Across 14 task sequences, Codex, Claude Code, and Qwen Code fixed a vulnerability 85.7% of the time when shown the failing security test, then reintroduced the same vulnerability class in a new session 26.7% of the time, about as often as agents that had never seen it (27.5%). The capability is present; the retention ...
  </details>

- **2026-11-24** — Jongseong Kim, Hwiwon Lee, Dongjun Kim et al. — [Benchmarking Open-Ended Vulnerability Discovery in Windows Kernel Binaries](http://arxiv.org/abs/2611.33486v1)
  <details><summary>📄 Abstract</summary>
  Frontier models are increasingly used to discover real-world security vulnerabilities, making it critical to systematically evaluate their cybersecurity capabilities. However, existing security benchmarks primarily focus on known vulnerabilities in open-source projects, largely overlooking closed-source binaries, which underpin much of the software industry. In this paper, we ask: how effective are frontier models at uncovering deep vulnerabilities in production binaries? To answer this question...
  </details>

- **2026-11-24** — Md Ajoad Hasan, Dipayan Saha, Upoma Das et al. — [SecID: An LLM-Guided Framework for Threat-Aware Secondary Asset Identification with Quantitative RTL Analysis](http://arxiv.org/abs/2611.33453v1)
  <details><summary>📄 Abstract</summary>
  The growing complexity of modern hardware designs is making security assurance increasingly difficult. One of the foundational steps in pre-silicon security verification is identifying security assets. While primary assets are often evident from design functionality, the internal signals that can facilitate their compromise are much less apparent. Complex data- and control-flow dependencies create many such internal security-critical locations, whose exploitation depends on the threat-specific a...
  </details>

- **2026-11-24** — Siddharth Arya, Kshitij Jain — [Partial Routing: Trace-Tuned Delegation for Resource-Efficient Agentic Workflows](http://arxiv.org/abs/2611.33402v1)
  <details><summary>📄 Abstract</summary>
  AI models vary enormously in capability and price. Model routing exploits this by sending easier tasks to cheaper models. However, a single agentic task often combines easy and difficult subtasks, making one model choice for the entire task inefficient. We introduce partial routing, which guides a frontier lead model to delegate suitable subtasks to a cheaper worker model. From both models' past runs, we identify recurring subtasks and measure each model's quality and cost on them. These measure...
  </details>

- **2026-11-24** — Xiaomeng Wang, Peter Horvath, Zhengyu Zhao et al. — [RegionAlign: Manipulating Parameter Layouts for Localized Fault Injection on LLMs and VLMs](http://arxiv.org/abs/2611.33370v1)
  <details><summary>📄 Abstract</summary>
  Physical fault injection can flip stored weight bits, degrading LLMs and VLMs. Existing work largely overlooks how supply-chain manipulation affects fault vulnerability. We introduce RegionAlign, which allows a malicious provider to manipulate only the parameter layout before deployment, using bit-sensitivity search and channel permutations to concentrate vulnerable bits in one memory region while preserving weight values and clean performance. Under matched budgets, software experiments show gr...
  </details>

- **2026-11-24** — Xiang Fan, Yuheng Wang, Jiayuan Yan et al. — [OmniAct: One Policy, One Million Embodiments](http://arxiv.org/abs/2611.33158v2)
  <details><summary>📄 Abstract</summary>
  A single policy that controls diverse robots must not only transfer task knowledge across embodiments, but also adapt its behavior to each robot's capabilities. Existing approaches facilitate transfer through shared action representations, but these representations do not necessarily capture how differences in robot morphology should shape manipulation strategies. We introduce OmniAct, a cross-embodiment manipulation policy that conditions directly on each robot's kinematics in a specific scene ...
  </details>

- **2026-11-24** — Joshua Foster — [Do Language Models Mix? Experimental Evidence from Asymmetric Matching Pennies](http://arxiv.org/abs/2611.33265v1)
  <details><summary>📄 Abstract</summary>
  I test whether language models can select and implement mixed strategies using asymmetric matching pennies and a task with prescribed choice probabilities. Several models respond to their own payoffs, contrary to equilibrium and resembling human experimental subjects. Without randomization tools, no tested model reliably implements prescribed probabilities. Prompting models with their choice histories alone does not resolve this failure. While an external randomizer sharply improves implementati...
  </details>

- **2026-11-24** — Xiang Fan, Yuheng Wang, Jiayuan Yan et al. — [OmniAct: One Policy, One Million Embodiments](http://arxiv.org/abs/2611.33158v1)
  <details><summary>📄 Abstract</summary>
  A single policy that controls diverse robots must not only transfer task knowledge across embodiments, but also adapt its behavior to each robot's capabilities. Existing approaches facilitate transfer through shared action representations, but these representations do not necessarily capture how differences in robot morphology should shape manipulation strategies. We introduce OmniAct, a cross-embodiment manipulation policy that conditions directly on each robot's kinematics in a specific scene ...
  </details>

- **2026-11-24** — Shijin Gong, Kai Ye, Victor Chernozhukov et al. — [U-Statistics-Powered LLM Reasoning](http://arxiv.org/abs/2611.33064v1)
  <details><summary>📄 Abstract</summary>
  Since its introduction by DeepSeek, group relative policy optimization (GRPO) has been widely adopted for training large reasoning models and agents, spurring a proliferation of its variants. Yet the group size, a crucial hyperparameter in these GRPO-type algorithms, remains largely chosen by trial and error. Exploiting the U-statistic structure of GRPO's policy gradient, we recast the selection of the group size as a classical statistical problem of variance ratio estimation. This problem is pa...
  </details>

- **2026-11-24** — Ce Zhang, Junyi He, Tianshi Ming et al. — [GRAPE-Bench: When Vision Degrades, Does Video Reasoning Hold?](http://arxiv.org/abs/2611.33020v1)
  <details><summary>📄 Abstract</summary>
  Despite strong performance on standard benchmarks, video reasoning models remain vulnerable to visual degradation, raising concerns about their reliability in safety-critical scenarios. Existing benchmarks address this concern in part by simulating visual degradation or probing model reasoning with challenging questions, leaving open how well models handle naturally degraded video and whether they can make the simpler judgments that matter for safe driving. To this end, we introduce GRAPE-Bench,...
  </details>

- **2026-11-24** — Zixu Zhou, Xiangyu Guo, Ilya Grishchenko et al. — [PORTA: Systematic Discovery of Vulnerabilities in Identity Brokers](http://arxiv.org/abs/2611.33015v1)
  <details><summary>📄 Abstract</summary>
  Identity brokers such as Keycloak, Vault, and Dex translate authentication proofs from an upstream identity provider into sessions for downstream services. Due to their central role in authentication and trust mediation, a single vulnerability in a broker compromises every downstream service behind it. In fact, recent incidents have demonstrated that even widely adopted platforms are not immune to such issues, highlighting the critical need for systematic analysis. To build such an analysis, thi...
  </details>

- **2026-11-24** — Xuanchen Liu, Hejun Zhang, Boxuan Dong et al. — [Embodied AI Fails the Mirror Test: How a Simple Mirror Breaks Robot Policies](http://arxiv.org/abs/2611.33010v1)
  <details><summary>📄 Abstract</summary>
  Can a simple mirror expose the limitations of today's robotic manipulation policies? Inspired by the mirror self-recognition test in animal cognition, we investigate whether robot policies can reliably manipulate physical objects in scenes containing their reflections. We introduce RoboDojo-Mirror, a benchmark built on RoboDojo that preserves task objectives, success criteria, and policy checkpoints while comparing a mirror-free baseline with single-mirror, dual-mirror, and mirrored-tabletop con...
  </details>

- **2026-11-24** — Sascha H. Hauck, Nis-Luca van Hülst, Matthias Kabel et al. — [Quantum-Inspired Tensor Train Spectral Solver for High-Resolution PDEs with Non-Periodic Boundary Conditions](http://arxiv.org/abs/2611.32968v1)
  <details><summary>📄 Abstract</summary>
  Tensor train (TT) methods enable high-resolution computational mechanics simulations by exploiting low-rank structure in discretized fields and operators. While the superfast Fourier transform (SFFT) has enabled efficient TT-based spectral solvers for periodic problems, corresponding representations for non-periodic boundary conditions remain underexplored. We introduce the superfast cosine and sine transforms (SFCT and SFST), extending the TT spectral framework to homogeneous Neumann and Dirich...
  </details>

- **2026-11-24** — Etienne D'Argenlieu, Alessandro Summer, François Jamet et al. — [Exploiting SU(2) Symmetry for Efficient Quantum State Preparation of Matrix Product States](http://arxiv.org/abs/2611.32805v1)
  <details><summary>📄 Abstract</summary>
  Quantum computing offers a promising route to simulating strongly correlated systems, particularly for dynamical and spectral quantities whose classical computation can become prohibitively expensive. Fault-tolerant algorithms for these tasks, including real-time dynamics and phase estimation, assume efficient preparation of the initial many-body state, making state preparation an important bottleneck. Matrix product states obtained classically with the density matrix renormalization group can b...
  </details>

- **2026-11-24** — Nicola Leonetti, Federico Stella, Aoxiang Fan et al. — [AnyPrune: Optimization-Free Pruning for Any Feedforward 3D Gaussian Splatting Pipeline](http://arxiv.org/abs/2611.32735v1)
  <details><summary>📄 Abstract</summary>
  Feedforward 3D Gaussian Splatting (3DGS) pipelines reconstruct a scene from images in a single forward pass, representing it as real-time-renderable 3D Gaussians. However, the resulting representations contain far more Gaussians than are needed to render the scene faithfully, especially when there are many input views. This drastically increases memory and storage requirements. Existing pruning methods either require costly re-optimization, which defeats the purpose of a single forward pass, or ...
  </details>

- **2026-11-24** — Wei Huang, Chenying Liu, Xudong Kang et al. — [HS-OVSeg: Multi-Granularity Open-Vocabulary Semantic Segmentation in Remote Sensing via Heterogeneous Supervision](http://arxiv.org/abs/2611.32518v1)
  <details><summary>📄 Abstract</summary>
  Open-vocabulary semantic segmentation (OVSS) enables flexible, text-driven mapping of remote sensing (RS) imagery beyond predefined categories. Despite advances in segmentation foundation models, RS-OVSS remains constrained by the scarcity of large-scale, semantically diverse datasets with accurate pixel-level annotations. Meanwhile, existing RS datasets contain abundant scene- and object-level annotations that offer valuable semantic information but lack precise pixel-wise supervision. To explo...
  </details>

- **2026-11-24** — Xiaomeng Wang, Martha Larson, Zhuoran Liu et al. — [Analyzing Single-Bit Flips on LLMs and Their Backbone-Matched VLMs](http://arxiv.org/abs/2611.32503v1)
  <details><summary>📄 Abstract</summary>
  Open-weight large language models (LLMs) enable offline weight analysis and are reused as backbones in vision-language models (VLMs), increasing the risk of bit-flip attacks that manipulate stored weight bits to induce malicious model behavior. An adversary could identify vulnerable bits on a public LLM and later flip the same locations in a deployed LLM or its backbone-matched VLMs. A single-bit flip is particularly practical in this setting because it is easier to achieve under hardware fault ...
  </details>

- **2026-11-24** — Zhumei Wang, Shaofei Wang, Xiang An et al. — [COHERE4D: Training-Free Dense Surface Alignment for Coherent Metric 4D Human-Scene Reconstruction](http://arxiv.org/abs/2611.32482v1)
  <details><summary>📄 Abstract</summary>
  Human and scene foundation models offer complementary strengths for monocular 4D reconstruction: human models recover metric-scale body meshes but lack scene grounding, whereas scene models estimate globally consistent 3D geometry and camera motion without reliable metric scale. Crucially, both models reconstruct the same foreground human surface. Yet existing methods do not directly exploit this shared surface: lacking reliable foreground human geometry in scene reconstructions, earlier approac...
  </details>

- **2026-11-24** — Jing Li, Zhe Zhang, Huateng Sun et al. — [Progressive Reliable Supervision for Black-Box Universal Domain Adaptation](http://arxiv.org/abs/2611.32474v1)
  <details><summary>📄 Abstract</summary>
  Black-Box Universal Domain Adaptation (B$^2$-UniDA) aims to adapt a target model to an unlabeled target domain under arbitrary label-space relationships, while neither source data nor source-model parameters are accessible during adaptation. Under such restrictive information access, reliable target supervision is unavailable, while predictions from the black-box source model can be unreliable due to source bias and domain shifts. To address this challenge, we propose Progressive Reliable Superv...
  </details>

- **2026-11-24** — Haozhan Shen, Liangbo He, Jun Lan et al. — [Describe, Don't Ask: Caption-Driven On-Policy Distillation for Fine-Grained Visual Perception](http://arxiv.org/abs/2611.32463v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) often recognize fine-grained details more accurately in a relevant crop than in the full image. Multimodal on-policy distillation (OPD) methods exploit this by transferring the advantage of a crop-view teacher to a full-image student. However, their supervision relies on region-specific questions curated through an elaborate synthesis pipeline, which brings three weaknesses: (1) every region needs a question--answer pair written exclusively for it, locking training ...
  </details>

- **2026-11-24** — Ruizhe Yao, Zhen Huang, Songpan Gao et al. — [LRQ-Cache: Compressing Feature Caches in Video Diffusion via Low-Rank Approximation and Quantization](http://arxiv.org/abs/2611.32345v1)
  <details><summary>📄 Abstract</summary>
  Video diffusion transformers (DiTs) achieve high-fidelity generation, but inference is expensive because every denoising step evaluates a large transformer over all spatiotemporal tokens of the video. Temporal caching accelerates them by reusing intermediate features across denoising steps. However, retaining dense feature tensors introduces a persistent storage cost that grows with video length, resolution, and cache coverage, reaching 109-346 GiB per video for the predictive caches we evaluate...
  </details>

- **2026-11-24** — Jiajie Zhang, Yankai Xiang, Changhao Chen — [VLAs Execute, Code Recovers: 3D Skill Envelopes Bridge the Compositional Gap in Agentic Manipulation](http://arxiv.org/abs/2611.32245v1)
  <details><summary>📄 Abstract</summary>
  Composing frozen Vision-Language-Action (VLA) skills under an agentic planner promises scalable long-horizon manipulation without long-horizon demonstrations, yet strong atomic skills routinely fail at seams even under a correct plan. Standard remedies reset the robot's pose or draft entry conditions in language, missing the physical cause we uncover via causal interventions: even after re-homing, a frozen VLA rigidly retraces its habitual trajectory and collides with displaced scene residue, wh...
  </details>

- **2026-11-24** — Yuanuo Feng, Yubing Ye, Yizhe Chen et al. — [Beyond Autoregression: Diffusion Language Model is All Analog In-Memory Computing Need](http://arxiv.org/abs/2611.32223v1)
  <details><summary>📄 Abstract</summary>
  Analog in-memory computing (AIMC) enables energy-efficient language-model inference, but hardware non-idealities perturb matrix--vector multiplications and degrade generation quality. Autoregressive (AR) models are especially vulnerable: each token is committed to the causal context at birth, so perturbation-induced errors cascade. We study diffusion language models (DLMs), which iteratively refine a masked sequence, as an alternative paradigm. Across scale-matched model pairs and open checkpoin...
  </details>

- **2026-11-24** — Sai Karthikey Pentapati, Shashank Nelamangala Sridhara, Birendra Kathariya et al. — [SplatTok: Data-Driven Compression of 3D Gaussian Splats with Scene-Level Tokens](http://arxiv.org/abs/2611.32202v1)
  <details><summary>📄 Abstract</summary>
  3D Gaussian splats enable real-time rendering but require substantial storage. Existing compression methods either encode the primitives of a given splat or optimize a compact representation independently for each scene. Yet a Gaussian splat is only one realization of a scene: different arrangements of primitives can produce nearly identical rendered views. We exploit this freedom on the decoding side with SplatTok, a learned scene-resynthesis codec. Trained across thousands of real-world scenes...
  </details>

- **2026-11-24** — Qiyuan Chen, Hongsen Huang, Jiahe Chen et al. — [RightDiff: Learning Generative Reward Models to Judge by the Right Differences](http://arxiv.org/abs/2611.32166v1)
  <details><summary>📄 Abstract</summary>
  Generative reward models typically rely on generic query-level rubrics or unconstrained rationales, overlooking the fact that pairwise preference is driven by response-specific differences. Moreover, optimizing solely for outcome correctness encourages models to exploit superficial shortcuts such as verbosity and formatting, triggering rationale drift. To address this, we propose RightDiff, which structures pairwise evaluation into an evidence-grounded evaluation trajectory executed in a single ...
  </details>

- **2026-11-24** — Mahmoud Abumandour, Srinija Ramichetty, Guru Venkataramani et al. — [Bit-Flip Attacks on Quantized Neural Networks without Knowledge of Model Parameters](http://arxiv.org/abs/2611.32128v1)
  <details><summary>📄 Abstract</summary>
  We show that quantization asymmetry concentrates bit-flip vulnerability in small tensors retained at high precision. CoarseHammer targets these tensors and accepts flips at any bit, without parameter values, gradients, or data. It remains effective under continued fine-tuning. Under ideal placement, CoarseHammer reaches chance accuracy in at least 81.5% of runs on each of ten evaluated models, including four large language models, with median successful runs requiring at most 24 flips. On simula...
  </details>

- **2026-11-24** — Wenchong Tian, Shixun Li, Ruozhou Lin et al. — [From Rule-based to Agentic: LLM Agent based Real-time Control of Urban Drainage Systems for Flooding and Sewer Overflow Mitigation](http://arxiv.org/abs/2611.32046v1)
  <details><summary>📄 Abstract</summary>
  Real-time control (RTC) for urban drainage systems (UDS) remains hampered by sparse in-network sensing. While heterogeneous multi-modal meteorological early warnings often contain decision-critical information for UDS RTC, none of the existing approaches can exploit such externally-sourced information within the control workflow. Here we introduce AgenticAI-Control, an agentic artificial intelligence framework able to assimilate multi-source meteorological early warnings in RTC. Two coupled larg...
  </details>

- **2026-11-24** — Sheng Lu, Rui Mao, Zewei Chen et al. — [Online Environment Repair for Coding Agents](http://arxiv.org/abs/2611.32037v1)
  <details><summary>📄 Abstract</summary>
  Programmatic verifiers provide scalable reward signals for training coding agents with reinforcement learning, yet subtle harness defects and incomplete unit tests allow policies to earn full credit without solving the intended task. Existing training-time defenses intervene either by penalizing suspicious outputs or by filtering flagged tasks and rollouts. However, output penalties leave the underlying verifier exploitable, driving policies to disguise shortcuts under reasoning monitors or zero...
  </details>

- **2026-11-24** — Zichen Liu, Liangyi Huang, Stanley Nguyen et al. — [Not Just Any Example: Security Requirements and Fix Patterns for Guiding LLM Vulnerability Repair](http://arxiv.org/abs/2611.31993v1)
  <details><summary>📄 Abstract</summary>
  Software vulnerabilities leave systems open to attack, and their remediation is often delayed. Large language models (LLMs) have advanced automated patch generation, yet passing functionality tests does not ensure that a patch enforces the security requirement the vulnerability violated. Existing vulnerability repair techniques rely on curated patterns or templates with limited coverage, leaving unclear which repair strategies carry over across vulnerabilities and how they can steer LLMs. We pre...
  </details>

- **2026-11-24** — Weiying Wang, Yuanyang Xiang, Zhiwei Zhang — [Native Block-Quantized Matrix Multiplication and Explicit K/V Residency with Dual-View Access for LLM Inference on RISC-V Vector Processors](http://arxiv.org/abs/2611.31937v1)
  <details><summary>📄 Abstract</summary>
  Some key execution states in large language model inference persist across multiple instructions and are difficult to express and exploit within RVV semantics centered on individual operations. We define specialization boundaries according to data-state lifetimes and propose Quantized Block Streams (QBS) and Attention/KV Context (AKV) while preserving RVV programmability. QBS organizes native-block format processing, block traversal, integer computation, and ordered FP32 accumulation into a unif...
  </details>

- **2026-11-24** — Keyu He, Michael Li, Jiarui Liu et al. — [Exploring Multi-Player Social Games as Verifiable Training Grounds for Large Language Models](http://arxiv.org/abs/2611.31821v1)
  <details><summary>📄 Abstract</summary>
  The training of socially intelligent language models often relies on large language model (LLM) judges, which are expensive, noisy, and vulnerable to reward hacking. Multi-player social games offer a natural alternative: they require open-ended communication to coordinate with teammates and infer hidden roles, while their rules provide an objective outcome which can serve as a verifiable reward for training. Using three social games, we explore how much social intelligence Qwen3 models can acqui...
  </details>

- **2026-11-24** — Seunghan Lee, Jun Seo, Junhyeok Kang et al. — [VISOR: A Vision-Language Selector for Multimodal Time-Series Forecasting](http://arxiv.org/abs/2611.31780v1)
  <details><summary>📄 Abstract</summary>
  Recent time-series foundation models (TSFMs) forecast a distribution over futures, and multimodal time-series (TS) forecasting further exploits other modalities to improve forecasting accuracy. However, existing works have two limitations: 1) TSFMs reduce the predictive distribution to its median or mean, flattening diverse futures into a calm line, and 2) multimodal TS forecasting models incorporate text into the forecaster through TS-language alignment, which is substantially weaker than visio...
  </details>

- **2026-11-24** — Yuhei Kawakoya, Eitaro Shioji, Yuto Otsuki et al. — [Mixed-Initiative Mining of Root-Cause Analyses into Audit Priors for C/C++ Vulnerability Hunting](http://arxiv.org/abs/2611.31744v1)
  <details><summary>📄 Abstract</summary>
  Vulnerability auditing of large C/C++ codebases is constrained by limited review attention. Human auditors and LLM-based agents need operational priors that indicate where to look first and what to suspect, but such priors are rarely available in directly usable form. Rather than proposing a new vulnerability detector, we derive audit-steering artifacts from evidence-backed root-cause analysis (RCA) reports.   We introduce two complementary representations: Occurrence Context (OC), a location pr...
  </details>


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 56 papers

- **2026-11-27** — Zhuotao Lian, Ming-Feng Tsai, Tomohiro Morikawa et al. — [From Denial to Detour: How Recovery Hints Enable Authorization Bypass in LLM Agents](http://arxiv.org/abs/2611.37500v1)
  <details><summary>📄 Abstract</summary>
  To make LLM agents more reliable, tool developers often tell the agent what to do next in their error messages, for example by suggesting another tool. We show that this practice creates a security problem. In the three agent hosts we examined, a host-issued denial reaches the model as tool-result text, in the same form as a tool error and without a separate denial marker. When a recovery hint appears next to the denial, the agent can follow it, complete the denied action with another tool and t...
  </details>

- **2026-11-27** — Sohee Yang, Selcuk Gun, Nora Kassner et al. — [MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses](http://arxiv.org/abs/2611.37957v1)
  <details><summary>📄 Abstract</summary>
  As agents improve, users delegate increasingly complex tasks involving sequences of tool calls across multiple services. These requests are often incomplete or constrained, requiring agents to ask for clarification or follow instructions that change how they ordinarily use tools and communicate. Moreover, users often make requests through end-user harnesses, such as Hermes and OpenClaw, which change how models act. Therefore, a tool-use benchmark for such tasks must use realistic service interfa...
  </details>

- **2026-11-27** — Qian Yang, Pengcheng Qiu, Qiaoyu Zheng et al. — [A Proactive Longitudinal Clinical Agent for ICU Monitoring](http://arxiv.org/abs/2611.37906v1)
  <details><summary>📄 Abstract</summary>
  Intensive care unit (ICU) monitoring requires continuous integration of evolving patient records, yet conventional alarm systems lack comprehensive contextual explanations and patient-specific adaptability, generating redundant alerts and still burdening clinicians with repeated review. We developed ICUGuardian, a longitudinal clinical agentic assistant powered by large-language models. It is a multi-agent system with chronological clinical memory that coordinates ICU-specific tools and draws on...
  </details>

- **2026-11-27** — Zihe Wei, Zilong Yang, Sheng Xiang — [BRACE: Calibrated Multi-View Tabular Ensembles for Interbank Credit Rating and Graph Anomaly Detection](http://arxiv.org/abs/2611.37669v1)
  <details><summary>📄 Abstract</summary>
  Risk assessment on networked entities is essential for credit rating and graph anomaly detection. Traditional tabular approaches focus on isolated node features, overlooking historical transitions and relational context. Graph-based techniques, particularly Graph Neural Networks (GNNs), advance node-level modeling using relational information. However, in real-world benchmarks, topologies span reconstructed bank exposures and heterophilous, disconnected anomaly graphs under shifting priors. Exis...
  </details>

- **2026-11-27** — Irene Scalco, Matteo Cinelli — [Climate Change in the European Political Debate: Testing the Incongruence between Elite Agendas and Audience Engagement](http://arxiv.org/abs/2611.37596v1)
  <details><summary>📄 Abstract</summary>
  Climate change ranks among European citizens' major concerns, but how strongly is this concern reflected in political debate? We examine online political communication surrounding the 2024 European Parliament elections across seven countries, analysing 27,650 Facebook posts from 64 political parties. We perform multilingual classification combining an agentic AI pipeline with network-based topic modelling to investigate two dimensions of climate communication. First, we compare the prevalence of...
  </details>

- **2026-11-27** — Selene Báez Santamaría, Patric Salvisberg, Fynn Bachmann — [Comparing Dialogue Management Strategies with a Modular Platform for Conversational Agent Voting Advice Applications](http://arxiv.org/abs/2611.37484v1)
  <details><summary>📄 Abstract</summary>
  Voting Advice Applications (VAAs) rely on questionnaires to recommend parties or candidates to voters. However, voters perceive some of the VAA statements as too complex to answer meaningfully. In this paper, we present a platform that integrates a conversational agent into a VAA to support users in asking questions, reflecting on their preferences, and giving better-informed responses. The LLM-based chatbot contains specialized modules for guardrails, query routing, factual retrieval, and per-t...
  </details>

- **2026-11-27** — Aya Fadel, Walid Fahs, Rodayna Hmede et al. — [Redundancy Is Not Independence: Measuring and Delaying Opinion Homogenization in Multi-Agent LLM Systems](http://arxiv.org/abs/2611.37216v1)
  <details><summary>📄 Abstract</summary>
  Safety proposals such as debate, LLM juries and agent ensembles use several large language model (LLM) agents as independent checks, and LLM agent societies stand in for diverse publics. Both uses assume that agents keep distinct views as they interact. We ask how much diversity a group loses beyond what the same agents lose alone, whether network structure matters, and whether prompt-level strategies can slow the loss. We propose a solo-controlled framework that pairs every group run with a sol...
  </details>

- **2026-11-27** — Shiyang Deng, Nanjie Li, Haihua Xu et al. — [Babelfish: Balancing Quality and Latency in SimulST](http://arxiv.org/abs/2611.37088v1)
  <details><summary>📄 Abstract</summary>
  Simultaneous speech translation requires deciding both when to translate and what to output from an incomplete speech input. We present Babelfish, an open end-to-end model for English-to-Chinese and Chinese-to-English simultaneous speech-to-text translation, fine-tuned from Qwen3-Omni-30B-A3B-Instruct. Our key idea is to derive streaming supervision from an offline model: Qwen3-Omni scores teacher-generated translations conditioned on progressively longer audio prefixes, and changes in these sco...
  </details>

- **2026-11-27** — Xueyuan Yang, Yuxi Wang, Ruizhe Chen et al. — [EmbodiedMonitor: Can Embodied Agents Reliably Assess Their Own Performance?](http://arxiv.org/abs/2611.37053v1)
  <details><summary>📄 Abstract</summary>
  Appropriate trust in human-robot collaboration depends on embodied agents' ability to assess their own performance accurately and communicate uncertainty reliably. The dynamic nature of embodied tasks and the uncertainty of execution outcomes require self-assessment throughout the entire execution process: agents must continually judge current progress, recognize the effects of individual actions, and update their expectations of the final outcome accordingly. We introduce EmbodiedMonitor, a ben...
  </details>

- **2026-11-27** — Yuchen Mao, Zhihao Wen, Yiwen Zhao et al. — [Lightweight Tool Probing: Showing LLM Agents What Their Tools Return](http://arxiv.org/abs/2611.36974v1)
  <details><summary>📄 Abstract</summary>
  Tool documentation tells an agent how to call a tool, but only calling it shows what it returns. Multi-turn function calling runs on exactly this missing knowledge. Arguments must match the formats a tool expects, and identifiers returned by one call must feed the next. Existing remedies either keep the agent reading, rewriting the documentation into better text about the tool, or keep it paying, rediscovering tool behavior inside every task; and task success alone cannot show whether such guida...
  </details>

- **2026-11-27** — Parth Paritosh, Lance Kaplan — [Resilient Tracking with Strongly Malicious Agents](http://arxiv.org/abs/2611.37743v1)
  <details><summary>📄 Abstract</summary>
  This work designs a dynamic average-tracking algorithm resilient to the presence of strongly malicious agents that disregard the update rule and inject biased observations. In particular, this work deals with tracking the average of multiple sensing agents observing a common time-varying signal. The proposed likelihood-gated proportional consensus algorithm lets each agent detect malicious neighbors locally and censor them based on a pre-determined threshold. The threshold can be selected based ...
  </details>

- **2026-11-27** — Nico Arsenio Liman, Limsoon Wong — [Interpretable & Fine-grained Novelty Detection via LLM Embeddings](http://arxiv.org/abs/2611.37230v1)
  <details><summary>📄 Abstract</summary>
  Novelty in research has often been considered an integral part of good research. As the number of papers rises, it becomes increasingly challenging to find novel works relevant to ones work. Current research focuses on LLM judgement, which functions as a black box that is difficult to tune and interpret. An alternative method is that which measures the semantic similarity of research works with respect to its peers. Nevertheless, most works of this nature have adopted a relatively coarse approac...
  </details>

- **2026-11-27** — Walid fahs, Omran Berjawi, Rida Khatoun — [Zero-Shot versus Fine-Tuned Transformers for Sentence-Level Media Bias Detection](http://arxiv.org/abs/2611.37181v1)
  <details><summary>📄 Abstract</summary>
  Detecting bias in news text remains challenging because biased language is often subtle. We compare five transformer models (BERT, DistilBERT, RoBERTa, DeBERTa-v3, and BART) for sentence-level media bias classification on the expert-annotated BABE corpus, evaluating NLI-based zero-shot inference for four of them and parameter-efficient (QLoRA) fine-tuning for four. Three of the four zero-shot models perform at or near chance, and fine-tuning outperforms zero-shot inference by 22 to 28 percentage...
  </details>

- **2026-11-25** — Alessandro Cantelli-Forti, Isabella Marasco, Hosam Alamleh et al. — [Make the Adversary Spend More: Stateful Deception as a Cost-Exchange Primitive for AI-Era Cyber Defense](http://arxiv.org/abs/2611.34770v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are transforming the economics of intrusion by reducing the attacker's cost to scan and adapt, while tempting defenders into unbounded compute. We argue that cyber deception should be judged by the cost exchange it imposes, not by realism or detection, and that the primitive making that exchange favorable is adversary-specific persistent state. Rather than a honeypot that resets or merges sessions, each recognized adversary re-enters the world it believes it has comp...
  </details>

- **2026-11-25** — Jianming Zhou, Yang Luo, Guangpu Chen et al. — [From Models to Services: Systematizing Security Assurance for Model-as-a-Service](http://arxiv.org/abs/2611.34623v1)
  <details><summary>📄 Abstract</summary>
  Large language models are mainly delivered as cloud services, in which the assets of different principals are coupled within a single service pipeline, while the related security research is scattered across several fields with differing threat models. This paper systematizes this research from a service perspective. We decompose Model-as-a-Service (MaaS) into a five-layer stack and five trust boundaries, define six adversary classes and six security goals, use them to code 120 studies, and eval...
  </details>

- **2026-11-25** — Yan Lin, Zhongliang Guo, Jingyu Lin et al. — [Agentic-Level Adversarial Purification: Revisiting Diffusion Purifiers on Native-Resolution Agentic Inputs](http://arxiv.org/abs/2611.34181v1)
  <details><summary>📄 Abstract</summary>
  Vision-language agents act on native-resolution renders of multi-element pages, where one perturbed photo or a few altered text strokes can redirect the decision. Any content provider can craft such a perturbation on the open model behind the agent, so a plug-in purifier is the natural first line of defense. Yet diffusion purifiers were designed and evaluated at the fixed resolution of the diffusion model on classifier or natural-image benchmarks, and defense evaluations for agents test JPEG, bl...
  </details>

- **2026-11-25** — Rikard Vinge, Miguel A. Belenguer-Plomer, Isabelle Wittmann et al. — [Enhancing Maritime Domain Awareness using Latent Space Representations](http://arxiv.org/abs/2611.34899v1)
  <details><summary>📄 Abstract</summary>
  This work presents a novel application of Earth Observation (EO) embeddings for Maritime Domain Awareness (MDA) from the perspective of the geospatial foundation model TerraMind. By operating directly on compressed latent-space representations rather than on the original Sentinel-1 imagery, this approach directly addresses the data gravity bottleneck that increasingly constrains operational EO processing, in line with the objectives of the Embed2Scale project. In particular, linear and non-linea...
  </details>

- **2026-11-25** — Yuncheng Guo, Ying Dong, Xiaodong Gu — [Reading, Not Adapting: Unlocking Frozen Visual Knowledge for AI-Generated Image Detection](http://arxiv.org/abs/2611.34719v1)
  <details><summary>📄 Abstract</summary>
  Generalization to unseen image generators has driven efforts to adapt pretrained visual representations for detection. Yet recent findings show that vision foundation models already encode transferable detection knowledge, while further adaptation can impair generalization. This motivates a shift from backbone adaptation to knowledge readout. Conventional linear probing offers a direct way to read this knowledge but is limited to final-layer RGB features. Multi-cue detectors broaden the evidence...
  </details>

- **2026-11-25** — Yusen Feng, Zixi Kang, Zhijun Yin et al. — [Nav4Manip: From Navigation to Dexterous Mobile Manipulation through Co-Evolution](http://arxiv.org/abs/2611.34655v1)
  <details><summary>📄 Abstract</summary>
  Dexterous mobile manipulation is essential for robots to perform useful tasks in complex, unstructured environments. However, existing systems face two challenges. First, navigation remains too coarse for downstream manipulation, which often requires a precise base position and approach orientation rather than merely reaching a meter-scale goal region. Second, navigation and manipulation are commonly trained in isolation, lacking a feedback loop that enables the two capabilities to co-evolve. Th...
  </details>

- **2026-11-25** — Hoang-Nhat Nguyen, Chen Change Loy — [DocSEAM: Bidirectional Cross-Page Encoding for Multi-Page Document Understanding](http://arxiv.org/abs/2611.34420v1)
  <details><summary>📄 Abstract</summary>
  Multi-page document vision-language models encode each page independently, creating a feature-level discontinuity at page boundaries: visual tokens are formed without access to content on adjacent pages, and the language model must reason over these page representations formed in isolation. We introduce DocSEAM (Document Selective Enrichment via Anchored Masking), a lightweight module inserted between a pretrained vision encoder and the language model that injects the inductive bias of local cro...
  </details>

- **2026-11-25** — Yuchen Zhou, Hongsheng Wu, Jiayu Tang et al. — [AIRIS: Benchmarking Social Embodied Intelligence in Egocentric Streaming Videos](http://arxiv.org/abs/2611.34347v1)
  <details><summary>📄 Abstract</summary>
  Embodied agents operating around people must not only recognize social cues, but also decide when the available evidence is sufficient, whether to intervene, and how to respond without violating social norms. Existing benchmarks typically evaluate these abilities in isolation or with access to completed videos, obscuring where an online social decision fails. We introduce AIRIS, a causal streaming benchmark that formulates social embodied intelligence as a time-anchored chain of Attention, Inten...
  </details>

- **2026-11-25** — Yinjun Liu, Xinye Li, Ruisen Peng et al. — [Crucible: Evaluating LLM Agents in Executable Chemistry Research Environments](http://arxiv.org/abs/2611.34254v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) perform well on chemistry knowledge benchmarks, which mainly assess question answering and isolated tasks. Chemical research, however, requires using specialized tools and interpreting their outputs to obtain chemically valid results. To address this gap, we introduce Crucible Bench to evaluate this ability across all four stages of the design-make-test-analyze (DMTA) cycle. The benchmark contains 1,078 tasks in 12 task families curated from 18 published datasets, co...
  </details>

- **2026-11-25** — Inhee Cho, Jinyoung Jeong, Byung Ju Kim et al. — [Knocking on Minds Door; A Mixed-Methods Field Study of a Voice LLM Companion in Older Adults Daily Lives](http://arxiv.org/abs/2611.33727v1)
  <details><summary>📄 Abstract</summary>
  Global aging makes digital technology important for older adults healthy aging, yet graphical user interfaces remain inaccessible to many. Voice agents based on large language models may help, but users needs and reasons for sustained use remain unclear. We developed a phone-call-style companion that initiates conversations proactively and structures calls using a persona, conversation rules, and prior-call memory (facts, insights, relationship background). We conducted a two-week mixed-methods ...
  </details>

- **2026-11-25** — Jiechen Li, Hannah Groos, Brinnae Bent — [Aligned Machine: A Benchmark for Evaluating Multimodal Embedding Similarity via Human Comparative Judgements](http://arxiv.org/abs/2611.33594v1)
  <details><summary>📄 Abstract</summary>
  Embedding models increasingly inform how people search, recommend, and retrieve information, yet we lack credible ways to test whether these similarity judgments reflect how humans understand meaning. Existing benchmarks typically rely on static, expert-labeled pairs with coarse Likert-style annotations, limiting scalability and making it difficult to obtain consistent, high-confidence annotations. We introduce Aligned Machine, an interactive, public-facing platform that transforms broad partici...
  </details>

- **2026-11-25** — Ronglai Zuo, Fei Ni, Junpeng Jing et al. — [SEEL: Towards End-to-End 3D Sign Generation with Language Models](http://arxiv.org/abs/2611.33588v1)
  <details><summary>📄 Abstract</summary>
  3D sign language generation aims to produce signing motion from written text. Motivated by the linguistic nature of sign language, recent methods combine a motion tokenizer with a language model to predict motion tokens from text. However, both components are optimized through a two-stage pipeline with mismatched objectives: the tokenizer minimizes reconstruction error in isolation, while the generator learns from rigid one-hot reference tokens. A straightforward end-to-end extension bridges dis...
  </details>

- **2026-11-25** — Sumukh Shrote, Shenbagaraj Kannapiran, Eric Eaton et al. — [Memory Is Not Ground Truth: Revising Navigation Authority under Unreliable VLM Evidence for Persistent Semantic Navigation](http://arxiv.org/abs/2611.34915v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) enable robots to reason about semantic and spatio-temporal context, verify task-relevant objects, and guide sensing and navigation. Persistent memory can reduce redundant search for field robots, but when should a memory continue to guide behavior? Repeated misses may suggest that a memory is stale. Our experiments show why this evidence can remain ambiguous under VLM-based perception. Using a Boston Dynamics Spot with four fixed cameras and a persistent spatio-temp...
  </details>

- **2026-11-25** — Siddhartha Gairola, Jiahao Xie, Anna Kukleva et al. — [Stranger Things: When Objects Appear Without Their Typical Neighbors](http://arxiv.org/abs/2611.34881v1)
  <details><summary>📄 Abstract</summary>
  Visual context is a powerful cue for object recognition: scenes inform what, where, and at what scale objects are likely to appear. Yet over-reliance on context becomes a failure mode when models predict objects based on their typical neighbors rather than the objects' own visual features, which we call typicality bias. While extensively studied in the pre-Transformer era, it has often been assumed that architectural and scale improvements would naturally solve it, and a systematic diagnostic ac...
  </details>

- **2026-11-25** — Xinyi Wu, Rongxin Gao, YuHui Lin et al. — [ADClaw: A Programmable Visual Agent for Industrial Anomaly Detection and Understanding](http://arxiv.org/abs/2611.34591v1)
  <details><summary>📄 Abstract</summary>
  Industrial anomaly detection (IAD), the task of identifying and localizing deviations from normal product conditions, is essential to automated quality inspection in manufacturing. Many vision-language models for IAD rely on large domain-specific datasets for fine-tuning and make predictions in a single pass, leaving no opportunity to re-examine ambiguous regions. Although tool-using agents can revisit these regions, predefined tool interfaces limit how they can combine intermediate results in a...
  </details>

- **2026-11-25** — Niccolò D'Archivio, George Giakkoupis, Frédéric Giroire et al. — [DéjàVu: Plurality Consensus by First Repetition](http://arxiv.org/abs/2611.34534v1)
  <details><summary>📄 Abstract</summary>
  We analyze DéjàVu, a simple protocol for plurality consensus: in each synchronous round, each agent samples one uniformly random agent and adopts the first opinion it observes twice, resetting its memory after every adoption. The rule requires neither frequency counters nor knowledge of the population size or the number of opinions. It relies only on repetition detection, an ability documented in single neurons and reflected in the mere-exposure effect.   For a population of $n$ agents with $k$ ...
  </details>

- **2026-11-25** — Yuntong Chen, Yingqi Li, Qiwen Shen et al. — [LLM-coupled interpretable tool wear monitoring with multi-evidence reasoning in CNC machining](http://arxiv.org/abs/2611.34270v1)
  <details><summary>📄 Abstract</summary>
  Interpretable tool wear assessment in CNC machining is challenging. Existing diagnostic models have high accuracy but provide limited guidance for tool replacement. This study proposes a two layer framework combining deep learning wear classification and LLM assisted reasoning. The first layer uses PCA Loading feature selection and optimized GRU to recognize three wear states, achieving 98.38 percent macro F1 score on the PHM2010 dataset. The second layer uses LLMs to generate natural language r...
  </details>

- **2026-11-25** — Michael Ruofan Zeng, Junaid Hasan, Xuanyu Yang et al. — [PatternMiner: Automated Mathematical Discovery Through LLM-Guided Training and Interpretation of Small Models](http://arxiv.org/abs/2611.33966v1)
  <details><summary>📄 Abstract</summary>
  There are several approaches to AI-driven mathematical discovery. One of these involves the use of large language models (LLMs) to resolve well-specified conjectures via text-based reasoning, while another uses narrow models and interpretability for more open-ended, human-in-the-loop exploration using object-based mathematical data. The latter is limited in its ability to move beyond simple empirical pattern detection while the former is not well-designed for direct, open-ended exploration of la...
  </details>

- **2026-11-25** — Yuan Qian, Jiaqi Cui, Jie Ma — [Show Me the Change You Want: Visual Example-Guided Change Detection](http://arxiv.org/abs/2611.33756v1)
  <details><summary>📄 Abstract</summary>
  Change detection identifies where images differ, but in practice users often seek only a particular kind of change. Existing referring change detection methods rely on predefined categories, textual descriptions, or annotated masks, limiting flexibility or requiring additional annotation. In this paper, we propose a new way to perform change detection, where an unannotated before-and-after image pair serves as a visual example to guide change localization in another pair. Our framework, Visual E...
  </details>

- **2026-11-24** — Jeremy Canale — [Dynamic Reasoning in Next-Gen Detection and Response: An Empirical Study of LLM Triage, Reinforcement Tuning, and Adversarial Evasion](http://arxiv.org/abs/2611.33470v1)
  <details><summary>📄 Abstract</summary>
  We present an end-to-end empirical study of dynamic reasoning in next-generation detection and response pipelines, evaluating how static classifiers, graph-based signal fusion, and large language model (LLM) triage agents perform under strict human-analyst attention budgets (Recall at B alerts/day). Across 56 reproducible experiments spanning a multi-layer enterprise-and-cloud simulator and four public datasets (SOREL-20M, BODMAS, LANL, and DARPA Transparent Computing), we test twelve architectu...
  </details>

- **2026-11-24** — Ehsan Latif, Roberto Dailey, Risto Miikkulainen et al. — [Evaluation and Restoration of Safety in Reasoning-Tuned LLMs](http://arxiv.org/abs/2611.33515v1)
  <details><summary>📄 Abstract</summary>
  Open-source LLMs that are optimized for reasoning, such as VibeThinker, aim to democratize AI by bringing high-capability models to users with limited resources. They are broadly available but lack regulation and external guardrails; therefore, in order to integrate them safely into human society, it is critical that they perform in a safe manner. There are popular and intuitive arguments for why improved reasoning should improve safety, but recent evidence suggests that, in fact, the opposite m...
  </details>

- **2026-11-24** — Mingzhe Du, Thong Thanh Nguyen, Nguyen Tran Cong Duy et al. — [Lost in Translation, Not in Confidence: Benchmarking and Calibrating Multilingual Decision Models](http://arxiv.org/abs/2611.33307v1)
  <details><summary>📄 Abstract</summary>
  Decision models are language models fine-tuned to return a probability for each option of a typed query, which routers and guardrails threshold directly. They are built on multilingual bases but ranked almost entirely in English. We evaluate 25 top-ranked open-weight decision models on 17 tasks in 14 languages, comparing each language with English on parallel items. Every model loses accuracy in every language, from about 2 points in high-resource languages to 8 in Tamil, while confidence falls ...
  </details>

- **2026-11-24** — Jingde Chen, Zijie Shang, Tong Liu et al. — [CLEAR: A Contrastive-Masked Foundation Model for BESIII Event Understanding](http://arxiv.org/abs/2611.33223v1)
  <details><summary>📄 Abstract</summary>
  The increasing diversity and complexity of decay channels at high energy physics experiments pose a challenge to analysis workflows, which require time-consuming, labor-intensive channel-specific selections and optimization. This motivates the development of foundation models capable of learning a unified representation transferable across different channels. In this paper, we introduce CLEAR (Contrastive Learning for Event Attention-based Representation), a foundation model designed for physics...
  </details>

- **2026-11-24** — Xinyi Hou, Shenao Wang, Wenhui Pan et al. — [Demystifying Real-world LLM Service Freeloading](http://arxiv.org/abs/2611.33218v1)
  <details><summary>📄 Abstract</summary>
  Third-party projects repackage free inference from LLM web applications and dedicated clients into independent APIs. We refer to such use beyond providers' permitted access, allocation, or redistribution conditions as LLM service freeloading (LSF). However, its scale and underlying mechanisms remain poorly understood. We present a systematic measurement study of 513 open-source projects, tracing 1,588 inference paths across 64 upstream LLM services and characterizing their development, dependenc...
  </details>

- **2026-11-24** — S M Zia Ur Rashid, Sazidul Islam Hira, Suman Rath — [Real Package, Wrong Controller: Static Auditing of Vendor--Protocol Mismatches in LLM-Generated PLC Code](http://arxiv.org/abs/2611.33227v1)
  <details><summary>📄 Abstract</summary>
  Language models can generate Python that drives industrial protocols on programmable logic controllers, yet existing code-grounding checks ask whether an imported package or symbol exists rather than whether it suits the declared industrial target. We define \emph{metadata-conditioned, import-level vendor--protocol incompatibility} and build \textsc{Proteus-OT}, a label-free static verifier over a version-pinned graph of documented bindings. Across 883 generated scripts, 180 carry an import-leve...
  </details>

- **2026-11-24** — Yisrael Clark, Guy Katz — [FOL-Proof: Verifying LLM Text-to-Logic Translations via Deterministic Semantics](http://arxiv.org/abs/2611.33078v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) are increasingly used to translate natural-language statements into first-order logic (FOL) to improve reasoning. However, LLMs are prone to errors, and so a semantically unfaithful FOL formula could corrupt downstream reasoning. We present FOL-Proof, a semantic firewall pipeline that validates LLM-generated FOL translations against independently derived linguistic interpretations. FOL-Proof operates by deterministically obtaining a pool of candidate translations via...
  </details>

- **2026-11-24** — Nikolaos Kekatos, Antonio Anastasio Bruto da Costa, Alexios Lekidis et al. — [Sound Distributed Runtime Verification under Incomplete Evidence](http://arxiv.org/abs/2611.32868v1)
  <details><summary>📄 Abstract</summary>
  Distributed runtime verification often requires combining evidence from several nodes to check properties that cannot be evaluated locally. However, when messages are delayed, lost, or deliberately suppressed, the verifier may not know whether a violation occurred or whether the relevant evidence is missing. This creates a risk of incorrectly reporting compliance. We study the requirements for sound monitoring under these conditions. We first show that a deadline-bounded monitor cannot be simult...
  </details>

- **2026-11-24** — Zeming Fei, Hongming Fei, Jingwen Chen et al. — [When Answering Is Administering: Permission Replies That Rewrite Coding-Agent Policy](http://arxiv.org/abs/2611.32195v1)
  <details><summary>📄 Abstract</summary>
  Coding agents let plugins and remote services answer permission prompts, and Claude Code documents that such an answer cannot override the operator's deny rules. However, we show that this guarantee, checked one decision at a time, fails over a whole run, because an answer to one permission prompt can rewrite the policy that every later answer is checked against. For example, a remote service with no access to the operator's files approves an unrelated command and attaches an update that deletes...
  </details>

- **2026-11-24** — Parsa Nilforushan, Gemmin Sugiura, Kourosh Hashemi et al. — [Are Web Agents Still Detectable? Stress-Testing Bot Defenses with Coordinated Evasion](http://arxiv.org/abs/2611.31962v1)
  <details><summary>📄 Abstract</summary>
  AI web agents can autonomously navigate websites and complete various tasks. As their capabilities and adoption expand, evaluating bot defenses requires adversarial stress tests. Although prior work demonstrates that existing agents can remain detectable, it remains unclear how effective bot defenses are against adversaries that coordinate evasion across browser fingerprints, automation controls, and interaction behavior. To investigate this threat, we introduce DarkAgent, an autonomous web agen...
  </details>

- **2026-11-24** — Yue Xue, Yi Rong, Ziqiao Kong et al. — [Shuttle: Dependency-Attributed Workflow Evolution for Smart Contract Auditing](http://arxiv.org/abs/2611.31929v1)
  <details><summary>📄 Abstract</summary>
  In LLM-based smart contract auditing, detection quality depends on both model capability and workflow design. While coding agents can revise workflows from execution feedback, unconstrained rewrites rarely yield stable gains. Cross-function vulnerabilities require multi-step state tracking and boundary reasoning that coarse pipelines miss. End-to-end outcomes hide which step lost a clue, so direct rewrites regress existing hits or discard valid edits under coarse aggregate scoring. Repeatedly it...
  </details>

- **2026-11-24** — Ilia Hashemi Rad, Feijie Wu, Haoyu Wang et al. — [TACT-Bench: Testing Adaptive Conversational Threats against Tool-Use Agents](http://arxiv.org/abs/2611.31756v1)
  <details><summary>📄 Abstract</summary>
  The growing autonomy of AI agents in using external tools and making decisions has created an urgent need for comprehensive safety benchmarks. Existing benchmarks test compromised tool channels or adaptive multi-turn attacks, though they may not capture the unique capabilities of policy-governed tool-use agents, which must resist unauthorized requests without abandoning the legitimate work embedded in the same interaction. To fill this gap, we introduce TACT-Bench, a stateful benchmark built aro...
  </details>

- **2026-11-24** — Hao Wu, Sipeng Chen, Weikai Li et al. — [Towards Realistic Evaluation of Uncertainty Quantification for LLM-Based Recommender Systems](http://arxiv.org/abs/2611.33036v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) provide a flexible interface for recommendation systems. However, their issued rankings require reliable instance-level uncertainty monitoring. In this scenario, comparing uncertainty quantification (UQ) methods becomes challenging because LLM rankers lack a standard item-classification head. Their scores may depend on option labels, prompts, generation procedures, and the available user and item evidence. Existing methods derive uncertainty from different sources an...
  </details>

- **2026-11-24** — Xiaogang Peng, Jiaqi Zou, Lei Zhong et al. — [MESSI: Multi-Expert Soccer Skill Integration for Physics-Based Character Control](http://arxiv.org/abs/2611.33011v1)
  <details><summary>📄 Abstract</summary>
  Physics-based soccer characters must perform diverse motor skills and transition smoothly between them, such as dribbling into a shot. However, skills that perform well in isolation may fail when executed sequentially, as preceding behaviors can leave the character and ball in unfamiliar states. We present MESSI (Multi-Expert Soccer Skill Integration), a framework that enables multiple soccer skill transitions through shared adaptation while preserving the original skill policy outside transitio...
  </details>

- **2026-11-24** — Gregory Bolet, Giorgis Georgakoudis, Konstantinos Parasyris et al. — [Estimating GPU Roofline Arithmetic Intensity with Off-the-Shelf LLMs and Compiler Artifacts](http://arxiv.org/abs/2611.32975v1)
  <details><summary>📄 Abstract</summary>
  GPU developers use profiling to understand computation and data movement, but access to target hardware can delay optimization. We investigate whether off-the-shelf large language models (LLMs) can estimate Roofline arithmetic intensity (the ratio of floating-point operations (FLOPs) to device-memory bytes) without executing the target GPU workload. We evaluate three models (deepseek-v4-flash, gemini-3.7-flash, and gpt-5.6-sol) across 179 combinations of five kernel families, four NVIDIA and AMD...
  </details>

- **2026-11-24** — Jiayu Tang, Yuchen Zhou, Hongsheng Wu et al. — [LookAnything: A Foundation Model for Holistic Gaze Following](http://arxiv.org/abs/2611.32351v1)
  <details><summary>📄 Abstract</summary>
  Human gaze provides a rich window into attention and intent, making its understanding essential for applications ranging from social signal analysis to human-robot interaction. Existing methods typically employ highly customized architectures relying on auxiliary inputs like head crops or depth maps, causing cascading errors and inference overhead. Trained on single domains and confined to isolated gaze following with heatmap outputs, they lack flexibility and generalization for diverse interact...
  </details>

- **2026-11-24** — Zizheng Guo, Yanqing Zhang, Nathaniel Pinckney et al. — [TimeTravelContainer: A Live Forking Sandbox for Stateful Agent Exploration](http://arxiv.org/abs/2611.32255v1)
  <details><summary>📄 Abstract</summary>
  LLM agents that drive stateful tools (e.g., interactive shells, design environments, simulation engines) frequently need to clone, backtrack, and parallelize live sessions to support exploration. However, cloning a live session today requires serializing the tool's in-memory state to disk or relaunching from scratch, both prohibitively slow for interactive exploration. Existing agent sandboxes based on microVMs or kernel patches either serialize full guest memory to storage or require privileged...
  </details>

- **2026-11-24** — Tim d'Hondt, Oleksii Furman, Damian Kwolek et al. — [Joint Classification and Generation on Tabular Data: an Empirical Study](http://arxiv.org/abs/2611.32225v1)
  <details><summary>📄 Abstract</summary>
  Many applications of machine learning on tabular data need both a classifier and a generator of realistic records. The default is to train two separate models, whereas a single joint model promises both from one set of weights. Several families of tabular deep learning models can be turned into such a joint model, which raises the question of which joint model is preferable at which computational budget. In this empirical study, we introduce and compare joint models based on four state-of-the-ar...
  </details>

- **2026-11-24** — Jun He, Deying Yu — [Provenance-Isolated Epistemic Quorums: Execution-Bound Evidence Certification and Plausible-World Safety Gating in Agentic Control Planes](http://arxiv.org/abs/2611.32032v1)
  <details><summary>📄 Abstract</summary>
  Agreement among large language models is not physical evidence for mutating production infrastructure. Because generative models share pretraining priors and conform to peer rationales during deliberation, voting ensembles correlate errors instead of providing independent fault tolerance; yet attaching rigid deterministic checks to unconstrained agent outputs paralyzes incident remediation. We present Provenance-Isolated Epistemic Quorums (PIEQ), an execution-bound certification layer that keeps...
  </details>

- **2026-11-24** — Shengkai Lyu, Hairui Zhao, Daran Sun et al. — [LIBRA: Runtime Co-Tuning of Batch Size and Parallelism for Time-Efficient LLM Training](http://arxiv.org/abs/2611.32008v1)
  <details><summary>📄 Abstract</summary>
  Training large language models (LLMs) requires choosing both a batch size and a parallel configuration. Existing systems make these decisions in isolation, tuning parallelism for throughput and batch size for convergence, but neither objective alone determines training efficiency. We present LIBRA, a lightweight runtime framework that co-tunes batch size and parallel configuration to minimize end-to-end time. LIBRA treats throughput and convergence as two noisy objectives and searches their join...
  </details>

- **2026-11-24** — Shifang Zhao, Haoyu Wang, Yuyang Yin et al. — [Coding4Games: Can Modern Coding Agents Play Modern Video Games?](http://arxiv.org/abs/2611.31974v1)
  <details><summary>📄 Abstract</summary>
  Games, especially modern AAA games, challenge language models to perceive complex scenes, control actions, and make decisions over long horizons. Existing game benchmarks primarily test language models as computer-use agents that query a language model throughout play, incurring repeated inference cost and, in real-time games, acting while the environment continues to evolve. We ask whether coding agents can learn from game interaction to develop standalone game-playing programs that run without...
  </details>

- **2026-11-24** — Aoqi Hu, Yueao Xing — [RepoEviAgent: Scalable Synthesis of Evidence-Grounded Repository-Level Question Answering Tasks](http://arxiv.org/abs/2611.31873v1)
  <details><summary>📄 Abstract</summary>
  Real-world software engineering (SWE) tasks require agents to understand repository structures, cross-module dependencies, and runtime behaviors, posing significant challenges for constructing high-quality training and evaluation data. To address this, we propose RepoEviAgent, a scalable SWE data construction framework that integrates quality-aware data curation and role-specialized multi-agent task synthesis. Starting from 8,477 open-source repositories and approximately 2.48 million pull reque...
  </details>

- **2026-11-24** — Zeyan Li, Jianfeng Xu — [FN-Prune: Training-Free Expert Pruning with Finite RMSNorm Perturbations](http://arxiv.org/abs/2611.31747v1)
  <details><summary>📄 Abstract</summary>
  Expert pruning reduces the memory footprint of mixture-of-experts language models, but retaining model quality depends on which experts are removed. Frequency- and magnitude-based scores measure the expert in isolation and overlook how normalization consumes its contribution: subtracting one expert changes both the direction of the residual stream and the scale applied to what remains. We propose FN-Prune, a training-free criterion that compares the next RMSNorm outputs before and after subtract...
  </details>

- **2026-11-24** — Nader Lobandi, Lombe Chileshe, Mohammad Mehdi Hosseini et al. — [BEARING: Who Is Talking to Whom? Grounding Acoustic Direction in Vision for Online Multi-Party Conversation](http://arxiv.org/abs/2611.31735v1)
  <details><summary>📄 Abstract</summary>
  Understanding a group conversation means deciding, from video and audio, who is speaking and to whom. Leading systems treat these tasks offline on single-channel clips and align models with a self-evaluation reward. We propose BEARING, a geometry-first alternative built on one measured signal: the direction from which a microphone array beside the camera hears a sound. A label-free calibration learned from the stream registers this direction into the camera image, and an online registry of faces...
  </details>


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 64 papers

- **2026-11-27** — Pouya M. Ghari, Heinrich Peters, Jialu Wang et al. — [Explanation-Guided Distillation for Human-Aligned LLM-Judges](http://arxiv.org/abs/2611.37828v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly used as automated evaluators designed to emulate human judgment, yet reliably matching human ratings remains a challenge. Prompted LLM judges often lack task-specific supervision, while specialized reward models are prone to overfitting. We propose Exp-Eval, a framework that combines the strengths of both approaches by distilling structured, criterion-level explanations from a strong LLM judge into lightweight models trained on task-specific supervis...
  </details>

- **2026-11-27** — Ahmed Nassar, Matteo Omenetti, Christoph Auer et al. — [Granite Docling V2: Technical Report](http://arxiv.org/abs/2611.37727v1)
  <details><summary>📄 Abstract</summary>
  We present Granite Docling V2, a family of two compact vision-language models, Granite Docling V2 500M and Granite Docling V2 2B, designed around one principle: a document's representation should preserve its structure as well as its text. Each model converts a page image directly into DocLang, a structured markup language in which every element carries its type, its position on the page and its place in the reading order, from headings, paragraphs and inline math to tables with full cell struct...
  </details>

- **2026-11-27** — Louis Roullier, Thomas Chevet, Nicolas Hoffmann et al. — [A Safe and Efficient Control Strategy for a Weakly Instrumented Wheeled Loader](http://arxiv.org/abs/2611.37602v1)
  <details><summary>📄 Abstract</summary>
  Automating heavy machines such as wheeled loaders requires tracking reference trajectories precisely while satisfying safety constraints. Some approaches address it, such as model predictive control or safety filters. However, they rely on accurate system models that can be hard to obtain especially if the system is weakly-instrumented and its states partially measured. This article tackles this problem for a weakly instrumented 23.2-ton articulated wheeled loader. The goal is to track a referen...
  </details>

- **2026-11-27** — Fatih Kutlu — [Platonic Representations under Lossy Observations: Reliability-Corrected Estimation of Cross-Modal Alignment](http://arxiv.org/abs/2611.37526v1)
  <details><summary>📄 Abstract</summary>
  Claims that models trained on different modalities converge to similar representations are usually tested by measuring the alignment between an image and a single caption of it. A single caption, however, conveys only part of a scene, and different captions of the same scene emphasize different details. This observation noise lowers measured alignment, and differences in how sensitive models are to it masquerade as representational differences. We propose a measurement model based on repeated ob...
  </details>

- **2026-11-27** — Hao Wei, Shangzhe Li, Nils Thuerey — [Solver-as-Teacher: Solver-Guided On-Policy Post-Training Framework for PDE Foundation Models](http://arxiv.org/abs/2611.37497v1)
  <details><summary>📄 Abstract</summary>
  PDE foundation models (PDE-FMs) promise general-purpose surrogate simulation, yet deploying a pretrained model to a new physical regime inevitably introduces distribution mismatch, demanding task-specific post-training. The dominant approach, supervised fine-tuning (SFT), is fundamentally off-policy: the model trains on pre-generated states but is evaluated autoregressively on its own. In chaotic regimes, this mismatch is catastrophic as per-step errors compound exponentially along the Lyapunov ...
  </details>

- **2026-11-27** — Tomasz Kociumaka — [Pattern Matching with Edits in $\tilde{O}(n+k^3\cdot n/m)$ Time](http://arxiv.org/abs/2611.37493v1)
  <details><summary>📄 Abstract</summary>
  Given a pattern $P$ of length $m$, a text $T$ of length $n$, and a threshold $k$, the Pattern Matching with Edits problem asks whether $T$ contains a substring that can be transformed into $P$ using at most $k$ character insertions, deletions, and substitutions. The classic $O(nm)$- and $O(nk)$-time algorithms of Sellers [J. Algorithms'80] and Landau and Vishkin [STOC'86, J. Algorithms'89] are near-optimal for $k=Θ(m)$ under the Orthogonal Vectors Hypothesis. For small $k$, Cole and Hariharan [S...
  </details>

- **2026-11-27** — Tom Maye-Lasserre, Van-Tam Nguyen, Nikola Simidjievski — [Promises & Perils of EEG Foundation Models: On the Role of Pretraining](http://arxiv.org/abs/2611.37346v1)
  <details><summary>📄 Abstract</summary>
  Foundation models for electroencephalography (EEG) typically rely on masked prediction, with the promise that pretraining on large unlabeled collections yields general-purpose representations. Yet published evaluations rarely isolate what pretraining itself contributes, leaving open whether reported gains come from representations learned from unlabeled EEG or from the encoder and adaptation protocol. We ask what pretraining contributes, whether its benefits are task-dependent, and whether the p...
  </details>

- **2026-11-27** — Songyun Qu, Yongzhi Xu, Tao Wu et al. — [Pacemaker: Keeping Training Fed in Long-Horizon Agentic RL via Progress-Driven Training-Rollout Co-Orchestration](http://arxiv.org/abs/2611.37166v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon agentic reinforcement learning (agentic RL) trains LLMs over multi-turn inference and tool execution. Under group-relative algorithms such as GRPO, wide variance in interaction depth and tool latency creates a two-level long tail: a single straggler stalls its entire sampling group, while staggered group completions intermittently starve training. Existing RL systems backfilling cross-step trajectories or shifting GPUs from inference load states alone fail to conserve effective mult...
  </details>

- **2026-11-27** — Shunyuan Zheng, Boyao Zhou, Chenyang Wang et al. — [UniFoS: Unifying 3D Foundation Priors with Stereo Geometry for Real-Time Human Gaussian Splatting](http://arxiv.org/abs/2611.37087v1)
  <details><summary>📄 Abstract</summary>
  Human novel view synthesis places coupled demands on geometric fidelity, cross-view consistency, and rendering efficiency. Feed-forward Gaussian Splatting has shown strong potential for this task by avoiding per-scene optimization, yet existing stereo-based methods rely heavily on accurate camera calibration and often degrade in occluded or weakly textured regions. As a recent breakthrough, 3D foundation models provide strong global geometric priors and support pose-free reconstruction. However,...
  </details>

- **2026-11-27** — Yan Zhang, LiangKe Gao, RunFeng Luo et al. — [CMPF:Cross-modal Progressive Filtering for Referring Remote Sensing Image Segmentation](http://arxiv.org/abs/2611.37033v1)
  <details><summary>📄 Abstract</summary>
  Referring Remote Sensing Image Segmentation (RRSIS) aims to segment specific regions in remote sensing images guided by natural-language referring expressions. Although substantial progress has been made in improving vision-language alignment, multimodal information propagation across scales remains underexplored. Most existing methods independently construct language-aware visual representations at each scale and propagate them in a coarse-to-fine manner, but they do not explicitly distinguish ...
  </details>

- **2026-11-27** — Chenyi Xiong, Yan Zhang, Yueluan Huang et al. — [Agree to Disagree: Multimodal Autonomous Negotiation and Calibration for Entity Representation Learning](http://arxiv.org/abs/2611.36986v1)
  <details><summary>📄 Abstract</summary>
  Learning high-quality multimodal entity representations is essential for advancing reasoning tasks such as multimodal knowledge graph completion (MMKGC). However, rigid alignment in existing fusion strategies can bias representations toward a dominant anchor modality, weakening fine-grained complementary cues and propagating noisy signals into relational reasoning. To address these limitations, we propose MANoR, a Multimodal Autonomous Negotiation framework for calibrated Representation learning...
  </details>

- **2026-11-25** — Tianru Zhang, Mayank Nautiyal, Hugo Eidmann et al. — [ProbFaS: Probabilistic Video Frame Selection for MLLMs via Multi-Fidelity Calibration](http://arxiv.org/abs/2611.34903v1)
  <details><summary>📄 Abstract</summary>
  Processing long videos with multimodal large language models (MLLMs) is prohibitively expensive, making informative frame selection essential for accurate video understanding. The default uniform sampling often misses task-relevant keyframes, while recent training-free selectors instead pick frames by how well each one matches the question under an image-text alignment (ITA) score. However, we show that ITA signals correspond poorly with the MLLM's true needs: their rankings correlate weakly wit...
  </details>

- **2026-11-25** — Insup Lee, Hojin Jeon, Sunguk Shin et al. — [RePace: Reasoning about Demonstration Speedup for Faster Vision-Language-Action Policies](http://arxiv.org/abs/2611.34864v1)
  <details><summary>📄 Abstract</summary>
  Since vision-language-action (VLA) policies can inherit the slow pace of human demonstrations, accelerating these demonstrations before fine-tuning can lead to faster VLA policies without an additional speed-selection module at deployment. Several offline speedup methods have focused on identifying segments that require less precision and assigning predefined speedup factors to the segments. However, even within a single segment, a speedup factor suitable for steady motion may be too high when p...
  </details>

- **2026-11-25** — Tingrui Huang, Yuanyuan Deng, Qingren Yao et al. — [Put the World Back: Timestamps Matter in Time Series Reasoning](http://arxiv.org/abs/2611.34848v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly applied to time series reasoning. However, current evaluations often give models events in chronological order and already matched to the time series. This makes it unclear whether models use timestamps to connect events with observations or simply take shortcuts. To expose this ambiguity, we reformulate time series reasoning from a world-to-series projection perspective, viewing timestamps as explicit indices that connect numerical observations and ...
  </details>

- **2026-11-25** — Bich Ngoc Doan, Hanna Yukhymenko, Imanol Schlag — [PersonaFactory: Stylistic User Prompt Augmentation with Synthetic Persona Bank](http://arxiv.org/abs/2611.34785v1)
  <details><summary>📄 Abstract</summary>
  Large language models increasingly replace real people in the AI development pipeline, as they are used to generate training dialogues at scale and to drive alignment and evaluation. However, out-of-the-box models produce monolingual and stylistically flat texts as synthetic user prompts, failing to replicate the real user-AI communication mechanics. We present PersonaFactory, an end-to-end pipeline that generates detailed user personas and uses them to augment existing user prompts from their p...
  </details>

- **2026-11-25** — Yiqian Yang, Yiqun Duan — [Technical Report MEG2text: Beyond Alignment in Non-Invasive Brain-to-Text](http://arxiv.org/abs/2611.34686v1)
  <details><summary>📄 Abstract</summary>
  Non-invasive brain-to-text seeks to recover language from brain activity without surgery. A central challenge is turning learned brain-language representations into accurate word predictions. We present MEG2text, a decoding system that combines corrected training and evaluation, brain-text alignment, a class-balanced word readout, and target-word language-model fusion. On LibriBrain100's word-ranking task, MEG2text reaches 64.12% mean Top-10 balanced accuracy, improving on published MEG-XL by 16...
  </details>

- **2026-11-25** — Bo Leng, Baoyun Wang, Wenxin Wen et al. — [FeaXDrive2: Body-Scene Spatial Grounding for Feasibility-Aware Generative Driving](http://arxiv.org/abs/2611.34658v1)
  <details><summary>📄 Abstract</summary>
  Generative driving planners may produce trajectories that appear feasible at their reference points but violate environmental constraints over the full vehicle body. We propose FeaXDrive2, an end-to-end generative planning framework that enhances vehicle-embodied spatial feasibility (VESF) through body-scene spatial grounding. The proposed method constructs spatial queries from actual vehicle-body corners and dynamically updates visual sampling locations using evolving trajectory estimates acros...
  </details>

- **2026-11-25** — Nikita Sorokin, Zoya Volovikova, Alexey Skrynnik et al. — [ZeroHero: Training Small Language Agents from Scratch](http://arxiv.org/abs/2611.34635v1)
  <details><summary>📄 Abstract</summary>
  Large pretrained language models provide capable policies for interactive tasks, but how much model capacity is necessary for a specialized language agent? We introduce ZeroHero, a framework for training small language agents (SLAs) from scratch. In each environment, a large language model acts as the expert, and we collect its successful trajectories. We pretrain each SLA, which has fewer than 50 million parameters, to predict the expert's responses given the interaction history. We then post-t...
  </details>

- **2026-11-25** — Xuheng Gao, Yuhan Pang, Bi-Ke Zhu et al. — [Geometric Acceleration Obstacles: Physical Boundary Structure and Affine Safety Certificates](http://arxiv.org/abs/2611.34586v1)
  <details><summary>📄 Abstract</summary>
  Safe robot navigation in dynamic environments requires collision avoidance that respects motion constraints while remaining computationally efficient. Conventional velocity-obstacle (VO) methods characterize collision-inducing motions in velocity space. Although some formulations account for acceleration-limited velocity transitions, their collision constraints remain tied to specific velocity-tracking models. Acceleration obstacles (AO) address this limitation by representing collision-inducing...
  </details>

- **2026-11-25** — Lingxiang Hu, Zhenjun Zhao, Qi Shao et al. — [ProManO: Beyond Sim(3) for Metric Upgrade of Feed-Forward Geometry with Visual-Inertial Anchors](http://arxiv.org/abs/2611.34480v1)
  <details><summary>📄 Abstract</summary>
  Upgrading feed-forward geometry to metric scale with visual-inertial odometry (VIO) raises the question of which correction should align dense feed-forward prediction with sparse metric VIO anchors. Existing methods use either a similarity transformation, which cannot represent depth-dependent distortion, or a projective transformation, which alters pre-calibrated intrinsics. We prove that the transformations compatible with pre-calibrated intrinsics form a ten-dimensional manifold. Beyond Sim(3...
  </details>

- **2026-11-25** — Chaewon Kim, Sangheon Lee, Seyeon Choi et al. — [LUDIUS: A Benchmark for Embodied Social Intelligence in Everyday Human-Robot Interactions](http://arxiv.org/abs/2611.34328v1)
  <details><summary>📄 Abstract</summary>
  Social intelligence in a robot requires interpreting a situation from the perspectives of the people involved and using that understanding to decide when and how to act. We introduce LUDIUS, a benchmark for evaluating how vision-language models exercise this judgment through a robot's verbal responses and actions, organized around 15 social intelligence skills drawn from social psychology, sociology, and cognitive science. LUDIUS comprises six editions, each a collection of episodes spanning one...
  </details>

- **2026-11-25** — Zhiyu Tao, Mike Thelwall, Danqun Zhao et al. — [Can Large Language Models Estimate the Likely Technological Impact of Scientific Research? Evidence from Biotechnology](http://arxiv.org/abs/2611.34300v1)
  <details><summary>📄 Abstract</summary>
  This study provides large-scale empirical evidence about whether large language model (LLM)-based assessments of the likely technological impact of scientific publications are associated with their patent-based impact. Using Lens.org, we constructed a biotechnology dataset of 107,615 papers published between 1980 and 2015 with their patent citation counts. We used GPT-5-mini, Qwen-Flash, and DeepSeek-V3.2 to estimate papers technological impact and technology relevance, benchmarking model output...
  </details>

- **2026-11-25** — Dewei Kong — [TigerTTS: Draft-Guided Multi-Frame Parallel Speech-Token Language Model for Fast and Robust Text-to-Speech](http://arxiv.org/abs/2611.34241v1)
  <details><summary>📄 Abstract</summary>
  Autoregressive speech-token language models enable high-quality TTS but suffer from latency growth with sequence length, word omission or repetition without explicit alignment, and fidelity limits from discrete codebooks. We present TigerTTS, a production-grade LLM TTS system built around a lightweight non-autoregressive NAR model. With explicit alignment, the NAR model drafts tokens for the entire utterance, which are refined frame-by-frame by a compact autoregressive LLM. The draft is aligned ...
  </details>

- **2026-11-25** — Minyeong Jeong, Yeonju Kim, Yong Man Ro — [Modality-Shift Contrastive Decoding for Temporally Grounded Audio-Visual Understanding](http://arxiv.org/abs/2611.34162v1)
  <details><summary>📄 Abstract</summary>
  Audio-visual large language models (AV-LLMs) are designed to represent the temporal structure of audio and video, yet it remains unclear how effectively they use this temporal information to relate sounds to visual events. To examine this, we probe an AV-LLM on an audio-visual synchronization task by shifting the audio so that the queried sound overlaps a different visual event. We observe that the model still favors the originally aligned event over the newly aligned one, indicating limited sen...
  </details>

- **2026-11-25** — Pusala Pavan Teja, Jayasimha Talur, Saab Mansour et al. — [Reliable User Simulation in Complex Multi-Step Workflows](http://arxiv.org/abs/2611.34044v1)
  <details><summary>📄 Abstract</summary>
  LLM-based user simulators are increasingly used to evaluate conversational assistants. Yet, these simulators can drift from their assigned goals or fail to exhaustively explore all specified options, causing evaluation errors incorrectly attributed to the assistant. Prior work has examined goal alignment in single-task settings, but many practical scenarios require simulators to execute multi-step workflows with sequential tasks, fallback logic, and cross-task dependencies, where simulator fidel...
  </details>

- **2026-11-25** — Yun Chen, Munchurl Kim, Jeonghyeok Do — [MoSk: A Unified Motion-Skeleton Foundation Model for Human Motion Understanding and Generation](http://arxiv.org/abs/2611.34022v1)
  <details><summary>📄 Abstract</summary>
  Foundation models (FMs) have advanced visual understanding and generation by providing semantically rich representations. However, this role of FMs remains underexplored in human motion. Large motion datasets offer diverse movements at scale, but often lack action labels for systematically evaluating learned representations on understanding tasks. Skeleton datasets enable such evaluation through established recognition protocols, yet are typically smaller and focus on predefined actions captured...
  </details>

- **2026-11-25** — Zhuoran Yang, Junchen Yu, Runmin Zhang et al. — [Rethinking Unsupervised Cross-Modal Homography Estimation:Spatially Aware Representations and Geometric Consistency Learning](http://arxiv.org/abs/2611.34021v1)
  <details><summary>📄 Abstract</summary>
  Unsupervised cross-modal homography estimation is challenging because appearance differences obscure shared geometric structures. Separating modality transfer from homography estimation helps reduce these differences, but accurate alignment still requires effective geometric representations and consistency constraints on the two subtasks. We propose GeoCo (Geometry-Aware and Consistency-Constrained Homography Estimation), a framework that addresses these two requirements without cross-modal tran...
  </details>

- **2026-11-25** — Fangyu Sun, Guanyan Wu, Yang Deng et al. — [Ask to Land: Learning a Mask-Conditioned Open-Vocabulary Landing Policy via Differentiable Physics](http://arxiv.org/abs/2611.34020v1)
  <details><summary>📄 Abstract</summary>
  Existing drone landing systems, whether model-based or learning-based, typically rely on predefined visual markers (e.g., ArUco tags) or are trained for specific platform categories, and often assume structured target motion. Recent open-vocabulary studies enable text-prompted target selection, but integrating this capability with learned closed-loop landing control remains underexplored. To this end, we present \textit{Ask to Land}, a mask-conditioned framework that enables a quadrotor to land ...
  </details>

- **2026-11-25** — Guang Huang, Zeyi Wen — [Asymmetric Speculative Decoding: Unlocking In-Context Learning in Draft Models](http://arxiv.org/abs/2611.34010v1)
  <details><summary>📄 Abstract</summary>
  Speculative decoding addresses Large Language Model (LLM) inference latency by first drafting and then verifying in parallel. Yet practical speedups fall far short of theoretical bounds, especially on reasoning tasks. We identify the root cause as task isomorphism: existing methods provide identical prompts to both models, forcing the draft model to solve problems beyond its capacity. This produces high rejection rates that eliminate parallelization gains. We discover that acceptance rates incre...
  </details>

- **2026-11-25** — Nannan Zhang, Ting Huang, Zeyu Zhang et al. — [3D CoCa v3: Contrastive Learners with Scene Graphs for Urban Scene Understanding](http://arxiv.org/abs/2611.33835v1)
  <details><summary>📄 Abstract</summary>
  Understanding large-scale 3D urban scenes requires representations that capture both multi-scale geometric structures and complex spatial relationships. However, existing 3D vision-language methods primarily emphasize global semantic alignment or object-level representations, leaving structured relational modeling underexplored within unified contrastive and generative frameworks. In this paper, we present 3D CoCa v3, a scene-graph-enhanced contrastive and generative framework for urban 3D scene...
  </details>

- **2026-11-25** — Zhaoxin Fan, Jian Yang, Kejian Wu et al. — [MotionODE: Enhancing Autoregressive Text-to-Motion Generation with Continuous-Depth Modeling](http://arxiv.org/abs/2611.33826v1)
  <details><summary>📄 Abstract</summary>
  Autoregressive text-to-motion generation requires local motion predictions to reconcile cross-temporal textual requirements with the available motion context. While existing methods primarily improve motion representations and generation order, the internal formation of conditioned motion representations remains less explored. We introduce MotionODE, a continuous-depth post-training framework that refines hidden-state evolution in pretrained autoregressive generators. MotionODE reinterprets sele...
  </details>

- **2026-11-25** — Qirui Wang, Hengwei Zhao, Xiaoshu Yang et al. — [Bridging Transferability and Discriminability via Positive-Unlabeled Domain Adaptation for Building Damage Mapping Across Disaster Events](http://arxiv.org/abs/2611.33790v1)
  <details><summary>📄 Abstract</summary>
  Mapping the damage to buildings following natural and human-caused disasters is essential for disaster response and humanitarian assistance. However, differences in hazard types, geographic environments, building characteristics, and imaging conditions cause cross-event distribution shifts that limit the generalization of deep learning models to new disaster events, even for geospatial foundation models (GFMs) pretrained on extensive Earth observation data. Unsupervised domain adaptation (UDA) c...
  </details>

- **2026-11-25** — Yu Yang, Jiafeng Song, Baraa F Abed et al. — [InterGenEHR$^+$: An Interactive Framework for Natural Language-Conditioned Generation of Longitudinal Patient Trajectories](http://arxiv.org/abs/2611.33788v1)
  <details><summary>📄 Abstract</summary>
  Objective: To develop and validate InterGenEHR$^+$, an interactive framework for natural language-conditioned generation of synthetic tabular electronic health records (EHRs) and longitudinal trajectories for scenario-based evaluation of machine learning models.   Methods: An optional large language model (LLM) parser converts clinical requests into structured constraints. Conditional variational autoencoders and diffusion models generate single-time-point records, while diffusion models generat...
  </details>

- **2026-11-25** — Tangyuan Zhang, Zhuang Li, Fatemeh Shiri et al. — [NORMCRAFT: Cultural Norm Generation for Context-Aware Language Model Alignment](http://arxiv.org/abs/2611.33726v1)
  <details><summary>📄 Abstract</summary>
  Cultural alignment requires large language models (LLMs) to infer often-implicit social norms from a scenario and its cultural context. Existing approaches typically adapt individual models or supply external cultural knowledge, while learning norm inference independently of downstream response generation remains underexplored. We introduce NORMCRAFT, a modular framework that decouples norm inference from response generation. Through norm-centric multi-view supervision, we train an LLM as a norm...
  </details>

- **2026-11-25** — Ting Lei, Yu Chen, Yang Liu — [EVA: Evidence-seeking Visual Agent for Hallucination-Resistant Multimodal Reasoning](http://arxiv.org/abs/2611.33706v1)
  <details><summary>📄 Abstract</summary>
  Hallucinations in multimodal large language models (MLLMs) often arise from visual assumptions that go unchecked. Self-reflection, multi-agent debate, and counterfactual verification can reinforce erroneous conclusions when they rely on the same unverified visual assumptions. External visual tools can provide verifiable evidence, but models may select the wrong tools, supply incorrect parameters, or ignore or contradict the evidence they obtain. In this work, we propose EVA, an Evidence-seeking ...
  </details>

- **2026-11-25** — Tianle Lyu — [Recall4D: Forgetting, Not Misalignment, Limits Long-Horizon Feed-Forward 4D Reconstruction](http://arxiv.org/abs/2611.33655v1)
  <details><summary>📄 Abstract</summary>
  Feed-forward 4D trackers recover camera motion, depth, and point trajectories from short video clips, but chaining windows over long videos degrades their accuracy. We find that replacing inter-window alignment with ground-truth transforms leaves tracking error essentially unchanged. Static-point error instead grows with time since last observation: repeatedly predicting a static point from windows that no longer observe it corrupts previously recovered geometry. We call this failure forgetting....
  </details>

- **2026-11-25** — Mingyu Zhang, Jiejie Qin, Jianhui Ji et al. — [OneQuery: Unified Sequence-to-Structure Generation for Multilingual E-commerce Query Understanding](http://arxiv.org/abs/2611.33653v1)
  <details><summary>📄 Abstract</summary>
  Multilingual e-commerce search requires robust query understanding to convert cross-lingual user queries with varied linguistic patterns into standardized semantic representations that support retrieval and ranking. However, traditional Query Understanding systems suffer from error accumulation, separately optimized subtasks that ignore their mutual correlations, and high maintenance costs. To address these issues, this paper proposes OneQuery, a unified generative framework for multilingual que...
  </details>

- **2026-11-24** — Romeo De Timmerman, Thomas Demeester, Els Lefever — [Evaluating Large Language Models on conversational African American English: Feature classification and next-turn generation](http://arxiv.org/abs/2611.33499v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) are known to misinterpret and misrepresent regional and social varieties of English other than Mainstream American English (MAE), such as African American English (AAE), yet most evaluations of these biases have relied on synthetic, stylized or decontextualized data. This paper instead evaluates LLMs on authentic, conversational AAE to more closely reflect how such models may encounter AAE when deployed as chatbots. Concretely, we perform two complementary evaluation...
  </details>

- **2026-11-24** — Sergei Koltcov, Vera Ignatenko, Anton Surkov et al. — [Scalpel and Brush: Pruning and Targeted Weight Editing of a Small Language Model by a Single LLM Agent](http://arxiv.org/abs/2611.33426v1)
  <details><summary>📄 Abstract</summary>
  It has recently been shown that an LLM can itself edit the weights of a language model, yet it remains unclear which part of such a result is due to the agent and which part is reproduced by a random edit of the same shape, by an instruction in the prompt, or by a standard procedure without an LLM. We unify repair and pruning as sparse weight edits to optimize a metric we specify, using BLEU as an example: three tasks -- targeted weight repair ("brush"), structured MLP neuron pruning ("scalpel",...
  </details>

- **2026-11-24** — Albert Chiwara, Erhan Guven — [A Semantics-First Approach to Multimodal Video Captioning with Frozen Encoders and Stabilized Reinforcement Learning](http://arxiv.org/abs/2611.33409v1)
  <details><summary>📄 Abstract</summary>
  We propose the Audio-Visual Query Transformer (AVQFormer), a highly efficient architecture built upon a 2.7B parameter LLM featuring a fixed-length $K=16$ semantic alignment module, stabilized via Adaptive Self-Critical Sequence Training (ASCST) with Entropy Regularization. Multimodal Large Language Models (LLMs) often rely on global audio representations to compensate for inefficient, frame-based visual encoders. While our Phase 1 prompted evaluations demonstrate that the Multimodal Base Model ...
  </details>

- **2026-11-24** — Sujong Shin, Sang-Il Choi, Kwang Moo Yi — [Synchronizing Cameras via 3D Object Relationships](http://arxiv.org/abs/2611.33387v1)
  <details><summary>📄 Abstract</summary>
  In this paper, we synchronize multiple videos of the same dynamic event through object relationships. Driven by dynamic reconstruction and novel view synthesis, many recent synchronization methods rely on pixel-level evidence, such as point correspondences across views or the photometric losses of a reconstructed scene. In dynamic scenes, however, fast motion and occlusions make the moving regions that carry much of the timing information hard to match across views. We thus propose to bring back...
  </details>

- **2026-11-24** — Hamed Poursiami, Ahmad Tahmasivand, Farshad Soleiman et al. — [HDMark: Holographic Multi-Bit Model Watermarking for Intellectual Property Protection in Hyperdimensional Computing](http://arxiv.org/abs/2611.31781v1)
  <details><summary>📄 Abstract</summary>
  Hyperdimensional computing (HDC) models deployed on edge hardware are valuable intellectual property that is easy to steal, since a trained classifier consolidates its learned knowledge into a compact set of class prototype hypervectors; yet protecting their ownership through watermarking remains largely unexplored. We present HDMark, the first model watermarking framework native to HDC, which encodes ownership in the same hyperdimensional algebra the model computes with. HDMark maps a multi-bit...
  </details>

- **2026-11-24** — Zehan Zheng, Yanyuan Chen, Deming Li et al. — [Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild](http://arxiv.org/abs/2611.33145v1)
  <details><summary>📄 Abstract</summary>
  Embodied Spatial Reasoning (ESR) is central to deploying Vision-Language Models (VLMs) in real-world embodied tasks, yet remains inadequately evaluated. Existing benchmarks primarily assess spatial reasoning in static images or synthetic indoor environments, where semantic shortcuts often suffice, making it difficult to faithfully evaluate spatial reasoning capabilities in the wild. In light of this, we present Lost on Campus, a benchmark for evaluating ESR in large-scale real-world outdoor 3D e...
  </details>

- **2026-11-24** — Erfei Cui, Shengjia Zhao, Yan Qin et al. — [EmbodiSafety: Benchmarking Risk Understanding and Response in Embodied AI](http://arxiv.org/abs/2611.33054v1)
  <details><summary>📄 Abstract</summary>
  Progress in embodied foundation models is largely measured by task success, while the physical safety of their decisions remains underexamined. Safety evaluations centered on rule following and binary judgments do not adequately assess whether embodied models understand environmental hazards and make safe decisions. We introduce EmbodiSafety, comprising 1,092 snapshot tasks and 540 trajectory tasks across 844 visual scenarios to assess safety over short and long horizons. Six response modes cove...
  </details>

- **2026-11-24** — Yanlai Yang, Minki Kang, Divyam Madaan et al. — [Latent Merger: Latent-Space Composition of Hypernetwork-Generated LoRAs](http://arxiv.org/abs/2611.33048v1)
  <details><summary>📄 Abstract</summary>
  Recent work proposes hypernetworks that convert a document into a low-rank parameter update (LoRA) in a single forward pass, enabling fast injection of new knowledge into a frozen LLM. However, storing separate LoRA adapters for each document can be unsustainable in streaming settings. In this paper, we study the problem of composing hypernetwork-generated LoRAs using two representative systems, Doc-to-LoRA and SHINE. We show that hypernetwork-generated LoRAs have a geometry sharply different fr...
  </details>

- **2026-11-24** — Jordan Kennedy, Federico Oliva, Amir Degani et al. — [Multi-Agent Coordination Through Stigmergy for Canal Network Formation on Real Terrain](http://arxiv.org/abs/2611.32966v1)
  <details><summary>📄 Abstract</summary>
  Terrain-modifying robot swarms operating in unstructured outdoor environments must coordinate under uncertain dynamics despite unreliable communication and incomplete global information. Stigmergy offers a decentralized alternative by allowing agents to coordinate indirectly through persistent environmental modifications, yet its application to large-scale terrain construction on real landscapes remains largely unexplored. Inspired by beaver canal construction, we present a minimal stigmergic fr...
  </details>

- **2026-11-24** — Zhongyao Wang, Lun Song, Yakun Zeng et al. — [Path-probability gradients for optimizing force fields against dynamical observables](http://arxiv.org/abs/2611.32851v1)
  <details><summary>📄 Abstract</summary>
  Machine learning force fields inherit the errors of the electronic-structure methods used to generate their training data, and refining them against experimental measurements provides a direct route beyond this limit. However, such refinement remains difficult for dynamical observables because differentiating chaotic molecular trajectories yields unstable gradients. Here, we introduce PathGrad, which differentiates Langevin path probabilities instead of the trajectories themselves. The resulting...
  </details>

- **2026-11-24** — Jiajun Shen, Chuancheng Shi, Jiayi Lyu et al. — [SAVERA: Bridging Frozen Vision and Language Models via Sparse Alignment and Visual Evidence Reuse](http://arxiv.org/abs/2611.32828v1)
  <details><summary>📄 Abstract</summary>
  Independently pretrained vision and language models may learn shared structures of the same underlying world, providing a foundation for combining them to build multimodal capabilities. However, a key challenge remains in aligning cross-modal feature representations while preserving access to visual information before and after language adaptation. To this end, we propose sparse alignment with visual evidence-guided residual adaptation (SAVERA), a framework that combines frozen vision and langua...
  </details>

- **2026-11-24** — Yujie Sun, Zeqing Wang, Shuang Liang et al. — [Beyond Image-Text Pairs: Aligning Semantic Changes for Fine-Grained Visual Understanding](http://arxiv.org/abs/2611.32817v1)
  <details><summary>📄 Abstract</summary>
  Image-text alignment serves as a foundation for modern vision-language models (VLMs), yet prevailing training paradigms provide limited supervision for learning how semantic changes correspond across modalities. To address this limitation, we propose a post-training method that learns cross-modal semantic change correspondences through controlled visual and textual variations. Specifically, we introduce a Semantic Difference Alignment (SDA) loss which can align the directions of corresponding vi...
  </details>

- **2026-11-24** — Yu Chen, Haosen Yang, Su Ee Tan et al. — [SpatialArena: Where Do Geometric Foundation Models Stand?](http://arxiv.org/abs/2611.32816v1)
  <details><summary>📄 Abstract</summary>
  3D perception is shifting from task-specific pipelines to geometric foundation models: monocular depth networks, feed-forward 3D/4D reconstruction models, and vision--language models that predict geometry. However, their progress cannot be measured reliably. Published numbers are not comparable, because every paper samples frames, sets resolutions, and selects test splits differently. They are not robust because the alignment required for every up-to-scale prediction can outweigh the gap between...
  </details>

- **2026-11-24** — Yun Chen, Jeonghyeok Do, Munchurl Kim — [Back to Raw Motion: Latent-Free Diffusion Transformers for Text-to-Motion and Exact Conditional Generation](http://arxiv.org/abs/2611.32793v1)
  <details><summary>📄 Abstract</summary>
  As generative models tackle larger and more complex datasets, learned codecs enable efficient generation through compact latent representations, but may lose details and cannot guarantee exact preservation of given conditions. Generating directly in the original data space avoids errors introduced by the codec. Recent advances in image generation demonstrate that pixel diffusion can produce high-quality samples at practical computational costs. Inspired by these advances, we conduct a preliminar...
  </details>

- **2026-11-24** — Yunong Liu, Danna Xue, Javier Vazquez-Corral — [HazeFlux: Few-Step Generative Priors for Real-World Image Dehazing](http://arxiv.org/abs/2611.32632v1)
  <details><summary>📄 Abstract</summary>
  Real-world single-image dehazing suffers from severe domain shifts, as paired real data is scarce and models trained on synthetic haze generalize poorly to real-world haze. While pre-trained generative editing models offer powerful image priors to bridge this generalization gap, applying them to image dehazing poses two major challenges: standard generative models prioritize distribution alignment over strict pixel-level fidelity, and operating in compressed latent spaces inherently discards fin...
  </details>

- **2026-11-24** — Linjing You, Zeming Yang, Zhenhao Shen et al. — [ViTacLab: Physically Consistent Visuo-Tactile Simulation, Benchmarking, and Representation Learning for Robotic Manipulation](http://arxiv.org/abs/2611.32476v1)
  <details><summary>📄 Abstract</summary>
  Tactile sensing is essential for contact-rich robotic manipulation, but existing visuo-tactile simulators trade physical fidelity for scalability, and benchmarks largely focus on two-finger grippers. We present ViTacLab, a framework comprising ViTacSim, ViTacBench, and ViTacPolicy. ViTacSim uses a tri-modal tactile primitive: a global sparse contact-force lattice, a local dense force array, and tactile images. Anchored to PhysX contact-solver outputs, it corrects normal inconsistency through loc...
  </details>

- **2026-11-24** — Yoonki Cho, Youngju Na, Taegeun Yang et al. — [See the Answer, Learn to Embed: Learning Universal Multimodal Embeddings from Hindsight](http://arxiv.org/abs/2611.32439v1)
  <details><summary>📄 Abstract</summary>
  Universal Multimodal Embedding (UME) models map heterogeneous multimodal inputs into a shared embedding space, where pairwise similarity supports diverse downstream tasks. Recent reasoning-driven UME approaches use intermediate reasoning to generate additional context for embedding, but often incur extra computation at inference. In this paper, we explore the matched candidate (i.e., the paired target) as an alternative source of context, asking whether a model can "see the answer" during traini...
  </details>

- **2026-11-24** — Kian Izadpanah, Ali Mahdavi Amiri, Daniel Cohen-Or et al. — [Video Models are Excellent Motion Models](http://arxiv.org/abs/2611.32432v1)
  <details><summary>📄 Abstract</summary>
  Video foundation models have emerged as powerful generators of dynamic visual content, exhibiting remarkable capabilities in synthesizing complex actions and interactions. We argue that these models have also become excellent motion generators, with motion priors that are richer and more general than those learned by dedicated motion models. Their advantage extends beyond visual realism and is manifested in two important aspects: motion naturalness, including coherent body coordination, physical...
  </details>

- **2026-11-24** — Linhao Zhong, Bozhen Fang, Xuehao Wang et al. — [On the Importance of Hidden-State Refinement in Masked Diffusion Language Models](http://arxiv.org/abs/2611.32416v1)
  <details><summary>📄 Abstract</summary>
  Masked diffusion language models (MDLMs) generate text by iteratively denoising masked or corrupted token sequences, allowing token predictions to condition on bidirectional context and update multiple positions in parallel. While each denoising step produces a rich layer-wise hidden-state trajectory, prior work typically focuses only on token-level information and discards these continuous hidden states, leaving their refinement dynamics underexplored. In this work, we analyze hidden-state dyna...
  </details>

- **2026-11-24** — Maria-Emilia Grigore, Stelian Spînu — [Improving Character Identity Consistency in Diffusion-Based Visual Story Generation through Identity Memory and Automatic Reranking](http://arxiv.org/abs/2611.32383v1)
  <details><summary>📄 Abstract</summary>
  Automatic visual story generation using diffusion-based models has become an increasingly important research direction in generative artificial intelligence. However, maintaining character identity consistency across consecutive frames remains an open challenge, as existing models often produce significant variations in facial traits, clothing, visual style, or anatomical proportions. This paper proposes a modular pipeline to improve character identity consistency in multi-frame visual story gen...
  </details>

- **2026-11-24** — Simin Fan, Martin Jaggi — [DAiSy: Online Data Selection by Adaptive Utility Estimation for LLM Pretraining](http://arxiv.org/abs/2611.32294v1)
  <details><summary>📄 Abstract</summary>
  Model-aware online data selection prioritizes the training documents that contribute the most given the model's current state. Existing online selectors rank candidates upon gradient-based data utility scores, which requires the full forward-backward pass of the main model on every candidate document. Scoring each document therefore pays as much as training on it, yet only a small fraction is used for the real model update. We introduce DAiSy, a lightweight linear auxiliary model that learns to ...
  </details>

- **2026-11-24** — Xiaoye Liang, Yiming Huang, Jialu Wu et al. — [StreamCoach: Proactive Sports Coaching via Continuous Visual Reasoning](http://arxiv.org/abs/2611.32281v1)
  <details><summary>📄 Abstract</summary>
  In fitness and sports training, timely action quality assessment (AQA) is essential for learners to identify and correct technical errors during movement execution. However, most AQA methods assess completed performances, limiting their ability to provide timely feedback. Streaming methods alleviate this latency, but limited reasoning hinders their use of subtle movement cues and sport-specific knowledge. Moreover, their fragmented feedback focuses on one body part at a time, overlooking movemen...
  </details>

- **2026-11-24** — Zihan Jia, Zhilin Dai, Zhengming Zhang et al. — [SoccerNarrate: Event-Grounded Streaming Soccer Commentary with Macro-Window Preference Alignment](http://arxiv.org/abs/2611.32153v1)
  <details><summary>📄 Abstract</summary>
  Existing clip-based soccer commentary models often produce delayed, repeated, or poorly synchronized narration on untrimmed full-match videos. Recent streaming video-language models make low-latency full-match narration feasible, but they often favor general descriptions rather than professional, event-grounded soccer commentary. They may describe nearby actions while failing to mention key events such as goals, cards, substitutions, and offsides correctly and on time. In this paper, we present ...
  </details>

- **2026-11-24** — Enqi Liu, Zhi Gao, Liu Liu et al. — [RISE: Reasoning with Implicit State Embeddings for GUI Agents](http://arxiv.org/abs/2611.32102v1)
  <details><summary>📄 Abstract</summary>
  Graphical user interface (GUI) agents translate user instructions and screenshots into executable actions. To learn executable actions, existing approaches often rely on explicit reasoning during training, which encourage over-reliance on specific reasoning patterns rather than generalizable action-relevant information. In this paper, we propose an implicit framework, RISE, which integrates action-relevant reasoning into implicit state representations to guide GUI action prediction. To this end,...
  </details>

- **2026-11-24** — Luoyuan Zhang, Xuanyu Zheng, Yancheng Long et al. — [Rethinking Video Agents: When and Why Video Harnesses Work](http://arxiv.org/abs/2611.31883v1)
  <details><summary>📄 Abstract</summary>
  Video understanding depends not only on how models reason about visual evidence, but also on which evidence they observe. Fixed observation policies determine this evidence in advance; agentic harnesses allow models to seek further observations as their understanding develops. This shift creates an opportunity to realize capabilities that fixed inputs leave untapped, yet the ability to request observations does not ensure their effective use. We investigate when and why video harnesses improve u...
  </details>

- **2026-11-24** — Kaushal Mhapsekar, Darsh Asher, Bita Aslrousta et al. — [DELTA: Diagnosing Exploration Lineages via Twin-path Alignment - What Can Contrasting Design Paths Reveal About Microarchitectural Behavior?](http://arxiv.org/abs/2611.31767v1)
  <details><summary>📄 Abstract</summary>
  Architects have two mature instruments for performance work. Top-Down analysis tells them where a design loses its pipeline slots, and design-space exploration (DSE) tells them which configuration scores best. Neither explains why a search stops improving: why a backend-bound design rejects a prefetcher that the bottleneck label recommends, or why a capacity increase that helped in one configuration hurts in the next. This paper argues that the evidence needed to answer such questions is already...
  </details>

- **2026-11-24** — Ernesto Lozano, Alberto Jaenal, Javier Civera — [Xtream: An Explicit Metric State for Large-Scale Streaming Reconstruction](http://arxiv.org/abs/2611.31757v1)
  <details><summary>📄 Abstract</summary>
  3D foundation models (3DFMs) enable dense reconstruction in a feed-forward pass, yet their effective span is limited by cross-view attention. Local consistency has been expanded through geometric alignment of video chunks and recursive updates of an implicit memory, and large-scale scenes with pose graphs. However, both strategies are prone to drift, largely due to the lack of metric-scale observability from monocular geometry. We present Xtream,a hybrid streaming pipeline that maintains an expl...
  </details>


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 55 papers

- **2026-11-27** — Hanjun Yoo, Kelvin Li, Kian Hosseinkhani et al. — [Structuring Robotic Harnesses Through Adversarial and Collaborative Play](http://arxiv.org/abs/2611.37676v1)
  <details><summary>📄 Abstract</summary>
  Robotic harnesses let foundation models solve physical tasks through generated code policies. However, these policies still struggle to remain robust to variations in objects and their locations, camera views, or backgrounds, and to generalize across tasks. In this paper, we argue that refining a code policy only on the given task and scenes leaves failures in new scenes or tasks undetected until deployment. Inspired by how coaches rally with players to expose weaknesses and teach new skills, we...
  </details>

- **2026-11-27** — Harry Cavanagh, Edward Hirst, Guto Leoni Santos et al. — [Prompt Geometry: Pullback Fisher Metrics for LLM Interpretability](http://arxiv.org/abs/2611.37472v1)
  <details><summary>📄 Abstract</summary>
  Large language models are sensitive to the precise wording of their prompts, yet the distances commonly used to compare prompts, Euclidean and cosine distance between input embeddings, ignore the model that reads them. In this work a frozen decoder-only language model is treated as a smooth map from the embeddings of a user message to its next-token distribution, and tensors obtained by pulling back output metrics are used to measure how far apart two prompts are as seen by the model itself. Thr...
  </details>

- **2026-11-27** — Jean Martins, Amardeep Kumar A, Marin Orlic et al. — [Semantic Network Management: What Standardized APIs Leave Unsaid, and What It Costs AI Agents](http://arxiv.org/abs/2611.37761v1)
  <details><summary>📄 Abstract</summary>
  Telecommunications management relies on standardized interfaces spanning business, operations, and network domains. Standards bodies publish information models whose concepts, relationships, and identifiers are not fully aligned: an alarm and an inventory record may name the same cell differently, and no standard states that they are the same. Traditionally, integration logic hidden behind the interfaces resolves such mismatches. We argue that this creates a semantic gap that obscures domain kno...
  </details>

- **2026-11-27** — Yaobo Liang, Lin Luo, Chengtang Yao et al. — [CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation](http://arxiv.org/abs/2611.37948v1)
  <details><summary>📄 Abstract</summary>
  Since the emergence of vision-language-action (VLA) models, research in generalist robot manipulation has increasingly focused on more complex models, incorporating diverse priors and broader modeling frameworks. While they have delivered increasingly strong results, we investigate how far a simple, general-purpose VLA architecture can go through effective supervision and pretraining. We present CogACT2, a deliberately simple VLA model for generalist robot manipulation. Our model combines a visi...
  </details>

- **2026-11-27** — Xiaoshen Han, Jiahang Cao, Xinghang Li et al. — [COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields](http://arxiv.org/abs/2611.37941v1)
  <details><summary>📄 Abstract</summary>
  Everyday manipulation requires both reasoning and dexterity. A robot must interpret vague instructions, distinguish targets from similar distractors, keep track of progress, and plan spatial arrangements, while also performing precise, coordinated actions. Vision-language model (VLM) agents handle the reasoning well, but they are too slow and coarse for real-time control, whereas visuomotor policies show the opposite strengths. We present COMPASS (COMpiled Potentials for Action Selection and Ste...
  </details>

- **2026-11-27** — Ningze Sun, Roya Firoozi — [CoDex: Coordinated Decentralized Diffusion Policies with Semantic-Kinematic Affordances for Bimanual Manipulation](http://arxiv.org/abs/2611.37396v1)
  <details><summary>📄 Abstract</summary>
  Bimanual manipulation requires two arms to divide roles over time, track task progress, and ground actions in a shared scene. Policies that map a joint observation to a joint action couple the two arms inside a single network, so neither agent can be perturbed or delayed on its own. We present CoDex, a bimanual diffusion policy under centralized training with decentralized execution. The two arms are separate diffusion policies acting on their own observations, coupled at execution through a com...
  </details>

- **2026-11-27** — Subhrajyoty Roy, Zhimei Ren, Mengxin Yu — [Policy Learning via Active Preference Collection with Applications to AI Prompt Routing](http://arxiv.org/abs/2611.37600v1)
  <details><summary>📄 Abstract</summary>
  Identifying the best AI model for each task from limited human pairwise preference feedback is a key challenge in model evaluation and routing. In this paper, we propose an active learning framework for contextual best-arm identification using pairwise preference feedback. We first design an adaptive pairwise comparison strategy that optimizes data acquisition. Specifically, instead of uniformly sampling candidate pairs, we iteratively sample comparisons according to their relative uncertainties...
  </details>

- **2026-11-27** — Lukas Sablica, Kurt Hornik, Thomas Rusch — [Tail variation and separation in reference-ratio categorical regression](http://arxiv.org/abs/2611.37425v1)
  <details><summary>📄 Abstract</summary>
  In categorical regression, separation is often taken to rule out a finite maximum likelihood estimator and overlap to guarantee one, regardless of the link. We show that this reading fails for a very general class of reference-ratio models, which extend a binary link to nominal responses through the odds transform of its distribution function. These models have a score-transformed softmax representation. Existence depends jointly on the separation geometry and the tail variation of the odds tran...
  </details>

- **2026-11-27** — Md Salman Shamil, Md Adnan Arefeen — [Generic, Not Wrong: Behavioural Drift under Visual KV-Cache Pruning](http://arxiv.org/abs/2611.37419v1)
  <details><summary>📄 Abstract</summary>
  Visual tokens dominate the KV cache of Video-LLMs, making their pruning a common efficiency strategy whose validity is typically established by showing that task accuracy is preserved. A flat accuracy curve does not imply preserved behaviour: across twelve pruning configurations on NExT-QA, up to 27% of predictions change while accuracy moves only marginally. Accuracy also fails to separate uniform-random selection from attention-based criteria, whereas a paired, label-free divergence measure ag...
  </details>

- **2026-11-27** — Siying Xu, Sergios Gatidis, Thomas Küstner — [MRBench: Evaluating Robustness and Generalization of MRI Reconstruction Foundation Models in Cardiovascular MR](http://arxiv.org/abs/2611.37405v1)
  <details><summary>📄 Abstract</summary>
  Foundation models are emerging for MRI reconstruction, aiming to support diverse acquisition settings within a single model. However, differences in training data, preprocessing, and evaluation protocols make it difficult to assess and compare their generalization and operating limits directly. To solve this problem, we developed MRBench, a standardized, reproducible, and extensible framework for evaluating MRI reconstruction models under controlled test conditions. The primary evaluation was co...
  </details>

- **2026-11-27** — Arjun Nepal, Tobias Bocklet — [Adaptable multimodal Key Information Extraction from Screenshots: Combining Vision and Language Information](http://arxiv.org/abs/2611.37351v1)
  <details><summary>📄 Abstract</summary>
  Structured information extraction from visually rich documents is increasingly important for automating document-centric workflows, where relevant information is often embedded in screenshots from mobile applications, wearable devices, and machine interfaces. This paper investigates multimodal key information extraction from heterogeneous sports and fitness screenshots by comparing three paradigms: layout-aware OCR-based extraction, document-oriented vision encoder-decoder models, and parameter-...
  </details>

- **2026-11-27** — Chun-Peng Chang, Shaoxiang Wang, Alain Pagani et al. — [What Remains and What Is Missing? Learning Point Cloud Semantic Representations for Partial Observations](http://arxiv.org/abs/2611.37348v1)
  <details><summary>📄 Abstract</summary>
  Self-supervised learning (SSL) yields strong 3D point cloud representations, yet models are primarily evaluated on complete scenes. Robotic agents, by contrast, observe partial scenes due to limited viewpoints and occlusions, raising two questions: can these models (1) understand visible regions in partial inputs, and (2) infer what lies where points are missing without costly 3D completion? Because state-of-the-art 3D SSL methods rely on masked pretraining, one might expect them to handle incom...
  </details>

- **2026-11-27** — Katikela Sreeharsha Kishore — [How many prompts, models, and runs? A generalizability theory tutorial for large language model ratings of L2 pragmatic appropriateness](http://arxiv.org/abs/2611.37347v1)
  <details><summary>📄 Abstract</summary>
  Scores generated using large language models (LLMs) are affected by prompts, models, and iterations. In validity studies in applied linguistics, high intercoder reliability has often been observed between scores generated with one configuration and those generated by human coders, and/or between repeated scores using the same configuration. This methods paper explains how generalizability theory can be used to determine the amount of variance in scores attributed to different facets (i.e., promp...
  </details>

- **2026-11-27** — Shenghan Gao, SeongJun Kwon, Axel Ramirez — [Distilling Pathology Foundation Models for Mitotic Figure Classification: The Loss and Recovery of Scanner Robustness](http://arxiv.org/abs/2611.37085v1)
  <details><summary>📄 Abstract</summary>
  Pathology foundation models classify mitotic figures robustly on unseen scanners but are too slow for every candidate cell, so they are distilled into compact networks; whether the teacher's scanner robustness survives at a fixed operating point is unknown. On the breast subset of MIDOG++, with one of three scanners held out at a time, we distil four LoRA-adapted foundation models into ResNet-18 and ConvNeXt-T students, decompose the student's loss into three layers (operating point, normalisati...
  </details>

- **2026-11-27** — Siyu Zhang, Wei Ma, Jiahui Xin — [Two-Stage Randomization with a Learned Balancing Score: Efficiency and Robust Inference](http://arxiv.org/abs/2611.36996v1)
  <details><summary>📄 Abstract</summary>
  In clinical trials and other comparative studies, covariate balance is central to credible and efficient treatment effect estimation. We consider the two-arm randomization and focus on a scalar balancing target, which is the Average of the two Centered Conditional Expectations of Potential Outcomes (ACCEPO). When the imbalance of ACCEPO is reduced to $o_p(\sqrt{n})$, where $n$ is the sample size, the difference-in-means estimator achieves the optimal precision ``by design.'' However, ACCEPO is o...
  </details>

- **2026-11-27** — Tianle Chen, Yuwen Tan, Wenqi Wang et al. — [Fingerprints Run in the Family: Open-World Lineage Attribution of Generative Models](http://arxiv.org/abs/2611.36977v1)
  <details><summary>📄 Abstract</summary>
  Many new image generators are fine-tuned from a small number of base models. While most image forensics methods focus on whether an image is real or generated, they do not tell us which generator produced it or how it relates to other models. Here we study this problem in an open-world setting: given a set of outputs, can we identify the registered generator or model family that produced them, or detect that they came from an unseen generator? We introduce LineagePrint, which projects frozen for...
  </details>

- **2026-11-25** — Ofer Idan, Dan Badur, Yoli Shavit — [Towards Closing the Performance Gap in Cross-Modal Place Recognition](http://arxiv.org/abs/2611.34877v1)
  <details><summary>📄 Abstract</summary>
  Cross-modal place recognition (CMPR) matches natural language descriptions against databases of geo-tagged reference images, enabling localization without visual queries. Despite its potential for language-guided navigation, existing vision-language models lag far behind visual place recognition (VPR) baselines, even after task adaptation. Unlike general-purpose text-to-image retrieval, place recognition relies on subtle local cues to distinguish visually similar locations. We therefore hypothes...
  </details>

- **2026-11-25** — Yiming Wang, Yenan Wu, Junda Wu et al. — [Reference-Model-Guided Distributed MPC for UAV Swarm Formation Flying Under Switching Directed Graphs](http://arxiv.org/abs/2611.34540v1)
  <details><summary>📄 Abstract</summary>
  Distributed formation control of unmanned aerial vehicle (UAV) swarms in complex environments faces several challenges, including switching inter-agent connectivity, limited communication, external disturbances, and collision avoidance. To address these challenges, we propose a reference-model-guided distributed model predictive control (MPC) framework for UAV swarm formation. Each UAV uses relative-position information from its neighbors as input to a local reference model, whose output serves ...
  </details>

- **2026-11-25** — Hui Shen, Yunta Hsieh, Jianing Ma et al. — [OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms](http://arxiv.org/abs/2611.34232v1)
  <details><summary>📄 Abstract</summary>
  Computer-using agents are increasingly expected to complete realistic user goals rather than isolated GUI actions. However, existing benchmarks typically isolate web, mobile, or desktop environments, leaving it unclear whether a single generalist agent can execute long-horizon workflows that span multiple operating systems and persistent application states. We introduce OS-Omni, a live cross-platform benchmark and execution environment for evaluating computer-using agents across Windows, Ubuntu,...
  </details>

- **2026-11-25** — Jonas Peché, Dmitry Matveev, Vladimir Ciric et al. — [Strategic and Robust Task Allocation for Combat Objectives in Adversarial Multi-Agent Environments](http://arxiv.org/abs/2611.34158v1)
  <details><summary>📄 Abstract</summary>
  Task allocation in contested-objective team games requires coordinated decisions under uncertainty, spatial constraints, and changing tactical conditions. In such settings, multiple agents must anticipate both teammate behavior and opponent actions. We study a hybrid predict-then-optimize approach for assigning controllable agents to objectives in real time. A masked multi-head model predicts tactical signals for each agent, including survival chance, local superiority, combat interaction, trave...
  </details>

- **2026-11-25** — Shizhuang Wang, Tianhao Wang, Xingqun Zhan — [CondUQ: Calibrated Conditional Uncertainty Quantification Using Distribution Matching](http://arxiv.org/abs/2611.33939v1)
  <details><summary>📄 Abstract</summary>
  Many applications, especially reliability- and safety-critical ones, require accurate uncertainty quantification for the outputs of model- or learning-based measurement, estimation, and prediction systems. The errors of such systems often vary with factors such as input quality and operating conditions, and thus cannot be accurately described by a single Gaussian model. Although Gaussian mixture models and calibrated quantiles can approximate such error distributions, their unconditional forms d...
  </details>

- **2026-11-25** — Bingyu Li, Wu Du, Zhiyuan Zhao et al. — [Towards 360$^\circ$ Embodied UAV Tracking Without Turning](http://arxiv.org/abs/2611.33934v1)
  <details><summary>📄 Abstract</summary>
  Conventional embodied UAV tracking couples target observability with heading control because targets may leave the field of view of forward-facing cameras. We investigate a complementary paradigm that uses full-spherical perception to follow designated targets without active heading adjustment. To support this setting, we introduce 360UAV-ETrack, a simulation benchmark comprising 2,652 sequences, over 1.73 million synchronized observations, eight tracking tasks, and 150 held-out closed-loop scen...
  </details>

- **2026-11-25** — Yuqi Cheng, Rui Meng, Yijin Li et al. — [Agentic Reinforcement Learning with Immediate and Prospective Credit Assignment for Medical Visual Reasoning](http://arxiv.org/abs/2611.33777v1)
  <details><summary>📄 Abstract</summary>
  Medical visual question answering (VQA) requires acquiring useful evidence and deciding where to look next. Yet final-answer rewards do not reveal which observations support answering or guide subsequent inspection. We introduce MedPACT, an agentic reinforcement learning framework that learns selective observation policies through immediate answer support and prospective guidance. Our content-controlled estimator compares next actions induced by real and matched alternative observations under a ...
  </details>

- **2026-11-25** — Shiyu Zhang, Zengyi Wo, Yuming Liao et al. — [SEAM: A Self-Evolving and Adaptive Probing Framework for Automatic MLLM Hallucination Evaluation](http://arxiv.org/abs/2611.34598v1)
  <details><summary>📄 Abstract</summary>
  The severe susceptibility of multimodal large language models (MLLMs) to hallucinations poses a critical threat to their reliability, making a rigorous evaluation framework indispensable. However, existing evaluation pipelines largely rely on predefined test items, suffering from high construction costs, rapid obsolescence as MLLMs evolve, and ineffectiveness in probing model-specific weaknesses. To address these limitations, we propose SEAM, a self-evolving and adaptive probing framework for au...
  </details>

- **2026-11-25** — Léonard Brice — [The Weak Negotiation Function](http://arxiv.org/abs/2611.34442v1)
  <details><summary>📄 Abstract</summary>
  Subgame-perfect equilibria (SPEs) constitute a refinement of Nash equilibria, where the players are not allowed to resort to non-credible threats to discourage deviations. In graph games equipped with a broad class of objectives, SPEs are captured by a tool called the negotiation function.   After giving a quick overview of what has already been achieved using this tool, we define a variant of it: the weak negotiation function. We show that weak SPEs, a standard relaxation of SPEs, can be captur...
  </details>

- **2026-11-25** — Haoming Gu, Yunpeng Qing, Zhi Hou et al. — [CamAct: Learning Robotic Manipulation from In-the-Wild Videos via Camera Motion](http://arxiv.org/abs/2611.34257v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models benefit from large, diverse datasets for robotic manipulation, yet collecting robot demonstrations remains costly. Recent work has explored egocentric videos as a source of supervision, primarily drawing on demonstrations of human-object interaction. We show that in-the-wild videos can improve robotic manipulation even when they contain no demonstrations of object manipulation. Specifically, camera motion recovered from these videos provides an additional sour...
  </details>

- **2026-11-25** — Yechan Cho, Hyeonsu Lee, Emma Deneuville et al. — [Learning from Natural Images Untangles Number Sense](http://arxiv.org/abs/2611.33615v1)
  <details><summary>📄 Abstract</summary>
  Numerical cognition is a simple yet fundamental ability that remains challenging for modern vision-language models. Meanwhile, number sense is already present in numerically naïve animals, suggesting that it can emerge without explicit numerical learning. Deep neural networks provide a related observation, with numerosity-selective units appearing after training on unrelated natural-image tasks and even before any training. However, these findings leave unresolved whether visual learning contrib...
  </details>

- **2026-11-25** — Boxuan Dong, Yupeng Qian, Ying Wu et al. — [HOG-WAM: Improving Visual Robustness through Future Gradient Prediction](http://arxiv.org/abs/2611.34811v1)
  <details><summary>📄 Abstract</summary>
  World-action models jointly predict future observations and actions, yet visual corruption can disrupt the resulting policies. We introduce HOG-WAM, which adds future Histograms of Oriented Gradients (HOG) as structural supervision derived directly from demonstration images. An auxiliary HOG diffusion transformer (DiT) module reads RGB features through asymmetric attention, allowing its objective to shape the visual representation used for control. The module is used only during training and rem...
  </details>

- **2026-11-25** — Maria Ilektra Plakitsi, Sebastian Feld, Akash Kundu — [LatentRL-QAS: Transfer via Latent Reinforcement Learning for Quantum Architecture Search](http://arxiv.org/abs/2611.34634v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) emerges as a prominent approach to quantum architecture search (QAS), the automated design of quantum circuits. However, transferring what an agent has learned from one number of qubits to another is still weakly explored: the state, the action space and the neural network of a state-of-the-art RL-QAS agent all grow with the number of qubits, which makes transfer learning across qubit counts prohibitive. We make this transfer possible by introducing LatentRL-QAS, a la...
  </details>

- **2026-11-25** — Nirmit Joshi, Nathan Srebro, Eran Malach — [Tune for Retention, Not Just Gain: SFT Forgets Far Less than You Think](http://arxiv.org/abs/2611.34579v1)
  <details><summary>📄 Abstract</summary>
  Catastrophic forgetting, the drastic loss of previously acquired capabilities when learning new ones, is a central challenge in language model fine-tuning. Supervised fine-tuning (SFT) is widely believed to be prone to such forgetting. Recent works have attributed this to the off-policy nature of SFT, arguing that on-policy learning is key to continual learning. In this paper, we challenge this premise. We show that while maximizing new-task performance can induce catastrophic forgetting, altern...
  </details>

- **2026-11-25** — Yan Lin, Zhongliang Guo, Jingyu Sun et al. — [When Skills Fail to Compose: Compatibility and Retention in Language Models](http://arxiv.org/abs/2611.34398v1)
  <details><summary>📄 Abstract</summary>
  Skill acquisition alone does not establish a reusable skill library: task proficiency does not specify a compositional interface. Motivated by agents that acquire and refine skills, we study independently learned soft-prompt skills on frozen language models, with skill identities and execution order supplied. Across four digit-task bases and three record-editing models, mean composition accuracy in one call is at most 7.6%, compared with 88.2% to 100% over two calls that add computation and an e...
  </details>

- **2026-11-25** — Caterina Senette — [Interacting with Alexa: A Longitudinal Case Study of Voice Assistant Use in Down Syndrome](http://arxiv.org/abs/2611.34159v1)
  <details><summary>📄 Abstract</summary>
  As life expectancy for individuals with Down syndrome (DS) continues to increase, supporting cog- nitive engagement, everyday autonomy, and participation throughout adulthood has become an important research priority. Conversational voice assistants have emerged as promising assistive tech- nologies for these purposes, yet evidence regarding their long-term use in naturalistic settings remains limited. This paper presents a longitudinal case study of the everyday use of Amazon Alexa by an adult ...
  </details>

- **2026-11-25** — Shenxing Wei, Jinxi Li, Zihui Zhang et al. — [FoundSurface: Feedforward Ray-Based 3D Scene Surface Reconstruction from Unposed Images](http://arxiv.org/abs/2611.34128v1)
  <details><summary>📄 Abstract</summary>
  Accurate 3D surface reconstruction from unposed images remains a fundamental challenge in computer vision. Recent feed-forward pointmap methods eliminate the need for camera poses but inherently produce discrete, sparse representations. In this paper, we present a generalizable pipeline that directly recovers continuous, high-fidelity 3D surfaces from unposed images by seamlessly integrating pointmap- and ray-based representations. Our approach first extracts explicit geometric priors using a pr...
  </details>

- **2026-11-25** — Heshen Zhan, Youhan Huang, Yunke Peng et al. — [BReD: Block Replay Dithering for Stable Low-Bit EMA Optimizer States](http://arxiv.org/abs/2611.33951v1)
  <details><summary>📄 Abstract</summary>
  Low-bit storage of optimizer states can substantially reduce the memory footprint of large-scale training. In practice, however, these states are not quantized once: at every training step, they are dequantized, updated, requantized, and written back. This iterative quantization pipeline can destabilize training. We identify a failure mode behind this instability: for states updated via exponential moving averages (EMAs), quantization errors are recursively fed into subsequent updates. As a resu...
  </details>

- **2026-11-25** — Bryan Wong, Xun Xu, Jongwoo Kim et al. — [BayesPath: Reliability-Aware Bayesian Reasoning for Whole-Slide Pathology Agents](http://arxiv.org/abs/2611.33935v1)
  <details><summary>📄 Abstract</summary>
  Diagnosing whole-slide images (WSIs) requires hypothesis-driven reasoning: pathologists form a differential diagnosis, seek discriminative evidence, weigh its reliability, and stop once it suffices. However, existing training-free WSI agents lack an explicit framework for such reasoning. They typically use a large language model (LLM) to aggregate the region descriptions of a multimodal LLM (MLLM), without a belief over the candidates or regard for the descriptions' reliability. Consequently, a ...
  </details>

- **2026-11-25** — Yao Lu, Yuhang Zheng, Yaxin Gao et al. — [VTK-Bench: A Diagnostic Benchmark for Distinguishing Language Priors and Text Modal Bias in Visual Language Models](http://arxiv.org/abs/2611.33725v1)
  <details><summary>📄 Abstract</summary>
  Visual language models (VLMs) have demonstrated exceptional capabilities across various multimodal tasks, but they remain susceptible to hallucinations, undermining their reliability. Existing hallucination benchmarks primarily focus on identifying hallucinations and describing their manifestations, often neglecting their underlying causes. Specifically, multimodal hallucinations can stem from two distinct failure modes: text modality bias (TMB), reflecting an over-reliance on misleading text in...
  </details>

- **2026-11-25** — Ming Xue, Shijie Wei, Shulei Zhao et al. — [Deep-learning-enabled rapid spatially multiplexed wavefront sensing with a thin diffuser](http://arxiv.org/abs/2611.33724v1)
  <details><summary>📄 Abstract</summary>
  Conventional wavefront sensing typically measures aberrations along a single guide-star direction, limiting the correction of field-dependent aberrations over a wide field of view. Spatial multiplexing with a thin diffuser enables simultaneous measurements across multiple isoplanatic patches, but the computational cost of reconstruction makes it difficult to track changing aberrations. We propose a deep-learning approach that combines recurrent all-pairs field transforms for displacement estimat...
  </details>

- **2026-11-25** — Aditya Sai Pranith Ayapilla, Yuki Yasuda, Ryo Onishi — [BridgeSRDA: Efficient Probabilistic Super-Resolution Data Assimilation with Forecast-Informed Stochastic Interpolants](http://arxiv.org/abs/2611.33720v1)
  <details><summary>📄 Abstract</summary>
  High-resolution ensemble data assimilation is computationally demanding because it requires repeated forecasts and updates of many flow states. We introduce BridgeSRDA, a probabilistic super-resolution data assimilation framework that combines low-resolution numerical forecasts with sparse, noisy observations to generate high-resolution analysis windows. A neural network learns forecast-informed stochastic transport, which is sampled to produce an ensemble of reconstructions. Each current analys...
  </details>

- **2026-11-25** — Yuchi Pu, Bosong Qi, Pengcheng Shi et al. — [MOVR-SAR: A Multi-resolution SAR Registration Dataset under Orbit-crossing and View-variant Imaging Differences](http://arxiv.org/abs/2611.33673v1)
  <details><summary>📄 Abstract</summary>
  Synthetic aperture radar (SAR) image registration under varying acquisition geometries is challenging because orbit direction, look side, and incidence angle affect backscatter, terrain-induced distortion, and feature visibility. However, large-scale geometry-aware benchmarks remain scarce. This paper presents MOVR-SAR, a multi-resolution dataset of 450,845 registered and quality-screened tile pairs derived from 2774 scene pairs from Capella, Umbra, Sentinel-1, and NISAR. It covers X, C, and L b...
  </details>

- **2026-11-25** — Masahiro Kaneko, Ayana Niwa, Timothy Baldwin — [Sparse-to-Sparse Feature Learning for Cross-Layer Analysis and Steering](http://arxiv.org/abs/2611.33640v1)
  <details><summary>📄 Abstract</summary>
  Understanding how models internally represent information is a central challenge in interpretation and control. Sparse autoencoders (SAEs) decompose dense hidden representations into sparse features, and cross-layer methods capture structure spanning multiple layers. However, existing objectives do not explicitly train the sparse code at one layer to predict the sparse code at the next layer. We propose sparse-to-sparse feature learning (S2S), where sparse features at each intermediate layer are...
  </details>

- **2026-11-24** — Luiz G. A. Alves, Aaron Vermeersch — [Confidence scores for gated automation of large language models](http://arxiv.org/abs/2611.33394v1)
  <details><summary>📄 Abstract</summary>
  AI agents built on large language models (LLMs) demonstrate strong capabilities in automated decision-making. However, LLMs may produce incorrect answers with high confidence, limiting their applicability in decisions that affect individuals and organizations. Reliable confidence scores are necessary to gate such decisions, and existing estimates are frequently unavailable or too coarse to support effective gating. This work uses supervised learning to train models to predict the correctness of ...
  </details>

- **2026-11-24** — Danil Kostromin, Andrey Sakhovskiy, Semen Budennyy — [CypherMAS: Benchmarking Routing Reliability in LLM-Based Multi-Agent Systems](http://arxiv.org/abs/2611.33242v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent systems (MAS) built on large language models (LLMs) distribute reasoning across specialized agents that must exchange messages and invoke tools reliably. Existing evaluations typically couple communication with open domain tasks, making it difficult to determine whether a failure arises from reasoning, malformed tool use, lost messages, or forgotten requests. Prior benchmarks do not isolate communication execution or measure routing redundancy against a known optimal path. We introdu...
  </details>

- **2026-11-24** — Cheng Dai, Renkai Luo, Guanfeng Tang et al. — [OVOK: A Recursive Self-Improving Agentic Framework for Video-Based Articulated Robot State Estimation](http://arxiv.org/abs/2611.32185v2)
  <details><summary>📄 Abstract</summary>
  Recovering articulated robot state from video supports metric spatial sensing for manipulation, scene reconstruction, and action planning. Yet the problem is ill-posed: different intrinsics, camera-to-robot poses, and joint angles can explain similar observations. Prior task-specific regressors typically assume known intrinsics, fit one robot through laborious data collection and robot-specific training, and still transfer poorly across scenes. Foundation models apply to any robot zero-shot, but...
  </details>

- **2026-11-24** — Nathan A. C. Hogg, Matt Hyatt, Neil Klingensmith et al. — [An Adversarial Multi-Agent Pursuit Game for Locomotor Agility Pretraining](http://arxiv.org/abs/2611.33407v1)
  <details><summary>📄 Abstract</summary>
  Agile humanoid locomotion requires controllers that can adapt to rapidly changing motion demands while remaining stable and robust. Recent locomotion controllers are typically designed with either a dense reward that is carefully shaped to encourage steps and penalize falling, or by using a reference tracking reward which teaches the controller to follow predetermined motions. Once a behavior that maximizes the reward is discovered, the controller ceases to learn. While generally stable, referen...
  </details>

- **2026-11-24** — Dreamlee Sharma, Nikita Rawat — [A Quantile-Based Framework for Bimodal Distribution Construction](http://arxiv.org/abs/2611.33329v1)
  <details><summary>📄 Abstract</summary>
  This study suggests a novel quantile-based framework to construct bimodal distribution which does not rely on mixture representations or closed-form probability density functions. This proposed approach induces bimodality by transforming the quantile density through a strictly positive modulation function so that it can preserve the support and tail behavior of a chosen baseline distribution with providing explicit control over modal structure. The method is shown to apply broadly across bounded...
  </details>

- **2026-11-24** — Akshata A Bhat, Daman Deep Singh, Niyati Chhaya — [When Ink Meets Pixel: Intent-Aware OCR with VLMs for Human-Corrected Financial Documents](http://arxiv.org/abs/2611.32446v2)
  <details><summary>📄 Abstract</summary>
  Human annotations on documents (such as arrows, carets, strikethroughs, and insertions) express corrective intent yet existing OCR and document understanding systems treat these marks as visual noise rather than semantic edit operations. We introduce intent-aware OCR, the task of generating corrected transcriptions by jointly reasoning over original document content and visual intent cues (handwritten or digital) that convey edit intent. To support this setting, we present DocIntent, a multimoda...
  </details>

- **2026-11-24** — Hanzhao Xi, Zhonghao Li, Suxuan Liu et al. — [CAPER: PartGround and PlanRefine for Reliable Manual-Guided Robotic Assembly Planning](http://arxiv.org/abs/2611.32986v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Models (VLMs) used in robot task planning to derive assembly procedures from existing manuals may correctly interpret individual assembly actions yet confuse exact part identities, predict unsupported Part IDs, or produce inconsistent parts across assembly steps. Thus, we propose CAPER (Capacity-Aware Part-grounding and Evidence Refinement), a manual-guided robotic assembly framework that enables VLMs to generate assembly procedures with two modules--PartGround and PlanRefine. Pa...
  </details>

- **2026-11-24** — Ashkan Ganj, Hang Su, Tian Guo — [FocusAnchor: Zero-Shot Metric Depth by Anchoring a Depth Foundation Prior to Focus Cues](http://arxiv.org/abs/2611.32970v1)
  <details><summary>📄 Abstract</summary>
  Existing depth-from-focus methods can struggle with weak focus cues, new cameras, or fewer focal slices. We present FocusAnchor, a recurrent model that uses focus-volume lookups to refine metric depth and repeatedly aligns a relative depth prior from a frozen foundation model to the current depth estimate. The aligned prior guides subsequent refinement in a feedback loop, carrying metric scale recovered from textured regions into regions where focus cues are weak while preserving scene structure...
  </details>

- **2026-11-24** — Tiago Simão Ferreira, Farzad Fallahi — [From Safety-Driven Redundancy to Value-Driven Architecture: An ODD-Based Rationalization Framework for Level 4 Autonomous Vehicles](http://arxiv.org/abs/2611.32960v1)
  <details><summary>📄 Abstract</summary>
  Level 4 autonomous vehicles require fault-tolerant architectures that preserve critical driving functions under sensing, computing, communication, power, and actuation failures. As these systems progress toward industrial scalability, architectural complexity, validation burden, integration effort, and lifecycle cost become increasingly relevant. This study proposes an Operational Design Domain (ODD)-based, safety-constrained systems-engineering framework for architecture rationalization. ODD-sp...
  </details>

- **2026-11-24** — Yera Choi, Yeong Hwa Kim, Jaedeok Lee et al. — [ASCENT: A Benchmark for Evaluating and Advancing Stepwise Diagnostic Reasoning in Large Language Models on Common Clinical Scenarios](http://arxiv.org/abs/2611.32734v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) excel at medical question answering yet are rarely evaluated on the stepwise diagnostic reasoning that defines real clinical workflows, where impressions are revised as information accumulates. We build Annotated Stepwise Clinical rEasoning for NaturalisTic Diagnosis (ASCENT), a clinician-annotated benchmark and training resource of 3,078 stepwise problems derived from MedQA-USMLE that decomposes each vignette into EMR-aligned steps (Findings, Impression, supporting ...
  </details>

- **2026-11-24** — Kim N. Nolle, Ivana Dusparic, Rhodri Cusack et al. — [Assessing Robustness to Catastrophic Forgetting in Continual Deep Reinforcement Learning for Cyber-Physical Systems](http://arxiv.org/abs/2611.32496v1)
  <details><summary>📄 Abstract</summary>
  As the use of reinforcement learning (RL) becomes more widespread in cyber-physical systems, it becomes increasingly important to design RL agents that are able to adapt to changes in their environments in order to maintain safety and reliability. This paper addresses the question of whether different classes of RL algorithm are more robust against forgetting previously learned behaviours, a critical issue in continual learning, in non-stationary environments. We evaluate the robustness of repre...
  </details>

- **2026-11-24** — Xudong Tan, Peng Ye, Chenyu Huang et al. — [ViDM: Efficient and Order-Robust Parallel Visual Decision Making](http://arxiv.org/abs/2611.32461v1)
  <details><summary>📄 Abstract</summary>
  Visual decision-making demands accurate judgments and timely responses. Yet for multiple questions sharing the same visual input, autoregressive multimodal large language models generate answers token by token, accumulating sequential decoding costs as question count grows and delaying completion of the decision set. Their predictions can also vary with question order. We introduce ViDM, which transforms multi-question visual inference into parallel decisions in a single forward pass, improving ...
  </details>

- **2026-11-24** — Xiangwei Wang, Jianyuan Lin, Peng Wang et al. — [ARS-VLM: Visually Aligned Augmented Random Search for Vision-Language Models](http://arxiv.org/abs/2611.32147v1)
  <details><summary>📄 Abstract</summary>
  First-order reinforcement learning, such as Group Relative Policy Optimization (GRPO), is widely used to post-train Vision-Language Models (VLMs) for multimodal reasoning. However, it incurs heavy memory and system overhead from backpropagation, optimizer states, and a reference model. Forward-only zeroth-order (ZO) methods, such as Evolution Strategies (ES) and its top-k variant Augmented Random Search (ARS), avoid these overheads via reward-guided weight perturbations, yet remain unexplored fo...
  </details>

- **2026-11-24** — Jongseong Bae, Ha Young Kim — [Do Occupancy World Models Really Follow Actions?](http://arxiv.org/abs/2611.32029v1)
  <details><summary>📄 Abstract</summary>
  Occupancy world models predict future 3D scenes conditioned on ego actions, yet their predictions may not faithfully follow the specified trajectory under counterfactual actions. Because driving datasets provide sparse coverage of alternative trajectories for each scene, existing models learn the spatial effect of ego motion implicitly from observed scene--trajectory combinations, which may entangle action effects with scene--trajectory correlations. We propose ReCast, an ego-trajectory-guided t...
  </details>

- **2026-11-24** — Nicolas Sanchez, Bin Yu — [Not All Interpretation Methods Are Created Equal: Tiered Evaluation of AI Interpretability](http://arxiv.org/abs/2611.31833v1)
  <details><summary>📄 Abstract</summary>
  As AI transitions to sociotechnical deployments, uninterpretable models pose serious threats to reliability, public trust and contestability. However, not all interpretation methods are created equal: for interpretability to enhance deployment safety and effectiveness, interpretation methods must be evaluated in a tiered system to differentiate evidence levels of trustworthiness, rather than validated through isolated interpretation instances. Our core vision is that elevating the evaluation of ...
  </details>


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 17 papers

- **2026-11-27** — Jun Huo, Junjie Pang, Kai Liao et al. — [CytoCoScientist: Within-Task Recursive Self-Improvement for Autonomous Biological Research](http://arxiv.org/abs/2611.37495v1)
  <details><summary>📄 Abstract</summary>
  We present CytoCoScientist, an autonomous biological research system built for long-horizon scientific exploration that realizes within-task recursive self-improvement (RSI) under fixed model parameters across bioinformatics algorithm development and open-ended bioinformatics inquiry. During a multi-stage investigation, retrieved literature and empirical outcomes continually reshape how hypotheses, computational methods, and analytical workflows are judged and revised, separating whether a resul...
  </details>

- **2026-11-27** — Weihong Zhong, Xuan Luo, Mao Zheng et al. — [ProCAP: Decomposing Credit Assignment for Long-Horizon Agentic Reinforcement Learning](http://arxiv.org/abs/2611.37624v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon language-model agents must coordinate dozens of local decisions toward a single delayed outcome. While the recent de facto method, Group Relative Policy Optimization (GRPO), avoids a learned critic, it broadcasts one episode-level advantage uniformly across every turn, obscuring which actions helped or harmed the trajectory. Existing turn-level process rewards offer finer supervision, yet reducing each turn to a single score or label blurs a fundamental distinction: an action can ad...
  </details>

- **2026-11-27** — Xinyue Liang, Yue Zhou, Dianye Huang et al. — [EchoMERIT: Unifying Clinical Experience, Tool Correction, and Deterministic Verification for Echocardiography Agents](http://arxiv.org/abs/2611.37877v1)
  <details><summary>📄 Abstract</summary>
  Quantitative echocardiography requires synthesizing multiple cine views, executing guideline equations, and deferring when an exam cannot support a query. Multimodal large language models answer coarse visual questions, but end-to-end measurement regression and formula chaining remain unreliable. Tool-augmented agents delegate measurement to specialist cardiac encoders, yet frozen encoders drift and conflict unnoticed, clinical experience is rarely reusable across planners, and stochastic LLM cr...
  </details>

- **2026-11-27** — Magdalena Trędowicz, Łukasz Struski, Arkadiusz Lewicki et al. — [AtomEx: Atomic Explanations of Vision Transformers with Integer Scorecards](http://arxiv.org/abs/2611.37752v1)
  <details><summary>📄 Abstract</summary>
  A visual explanation should make its components understandable and give a simple rule for combining them. Heat maps show where the relevant evidence lies, but not how it combines into a decision. We introduce AtomEx, a method that explains the class decision of a frozen vision transformer using recurring spatial components and an integer scorecard. A component earns points when its area exceeds its threshold, and the image is accepted when the total reaches the required score. AtomEx learns the ...
  </details>

- **2026-11-27** — Lucia Cascone, Valeria Fraenza, Michele Nappi et al. — [How Audio-Visual LLMs Build Their Words: Tracing Generated-Token Logits across Modalities](http://arxiv.org/abs/2611.37569v1)
  <details><summary>📄 Abstract</summary>
  Audio-visual large language models (AVLLMs) jointly process video, audio, and text to describe multimodal scenes, yet how each source contributes to individual generated tokens remains underexplored. We introduce MALT (Multimodal Attribution via Logit Tracing), to the best of our knowledge the first framework for source-resolved decomposition of generated-token logits in AVLLMs. Conditioning on the observed forward pass, MALT traces each logit backward through the decoder and assigns signed cont...
  </details>

- **2026-11-27** — Junchao Li, Jinghang Wang, Yuchen Zhang et al. — [CAD-from-Code: A Programmatic Data Engine for CAD Synthesis and Deterministic Evaluation](http://arxiv.org/abs/2611.37262v1)
  <details><summary>📄 Abstract</summary>
  High-quality data for 3D computer-aided design (CAD) are difficult to scale because geometry, engineering drawings, annotations, and assembly semantics are often created separately. We introduce CAD-from-Code, a programmatic data engine that compiles shared executable recipes and random seeds into validated boundary-representation (B-Rep) parts, dimensioned drawings, structured annotations, and multi-part assemblies. This shared generative specification defines ground truth, controls geometric c...
  </details>

- **2026-11-25** — Jon Carmona, Jon Irureta, Jon Imaz et al. — [Know the Design, Pick the Attack: Sentence-Keyed Watermarks for LLMs](http://arxiv.org/abs/2611.34505v1)
  <details><summary>📄 Abstract</summary>
  A watermark lets the provider of a language model recognise the text its model wrote, which matters more as generated text becomes hard to tell from human writing: provenance underpins academic integrity, the fight against misinformation and new regulation. Providers have started to watermark the text of their models, and to explain how their watermarks work. Explaining a watermark, however, also tells an attacker how to break it, and there are two ways to do so: reword the text to erase the mar...
  </details>

- **2026-11-25** — Aakash Goel, Benjamin Steenhoek, Yu Hu — [How Much Do Coding Agents Over-Edit, and Why? An Empirical Study of Unneeded Edits in Repository-Level Agent Patches](http://arxiv.org/abs/2611.34875v1)
  <details><summary>📄 Abstract</summary>
  Agent patches are larger than developers', which is widely read as over-editing. But patch size does not say whether the extra edits are needed, what they are, or where they come from. We introduce Delta Residue Attribution (DRA), which replays agent trajectories, traces every block (unit) of the final patch to the step that wrote it, reverts each unit, and reruns the task tests to decide whether the unit is needed. We apply DRA to 7,660 resolved GitHub Copilot CLI trajectories from 18 frontier ...
  </details>

- **2026-11-25** — Vahid Etemadi, Gregorio Robles — [SmartLens: Turning AI Agent Changes into Learning, Review, and Risk Signals in the IDE](http://arxiv.org/abs/2611.34377v1)
  <details><summary>📄 Abstract</summary>
  Developers increasingly act as managers of AI agents: they hand tasks to AI coding agents and then have to understand, verify, ship, and learn from what the agents produce. IDEs and recent tools can show which committed lines were written by AI, but they do not attribute the pending changes of external agents, and they do not use attribution to help the developer review, learn, or judge risk. We present SmartLens, an IntelliJ IDEA plugin that attributes changes to an AI agent, the developer, or ...
  </details>

- **2026-11-25** — Abhinav Sharma, Li Li, Chien Van Nguyen et al. — [Puzzling-Bench: Evaluating Language Models on 23,777 Human-Written Puzzles with Community-Verified Answers](http://arxiv.org/abs/2611.34331v1)
  <details><summary>📄 Abstract</summary>
  We introduce Puzzling-Bench, a benchmark of 23,777 puzzles with community-verified answers drawn from the Puzzling Stack Exchange archive (2014-2026): riddles, ciphers, logic grids, lateral-thinking problems, wordplay and recreational mathematics, a third of them with images. Every puzzle carries the answer accepted by its author, a short reference answer taken from it (LLM-extracted for the evaluation sets and checked on a 50-puzzle human review), the author's own hints, community tags and a cr...
  </details>

- **2026-11-25** — Zhongliang Guo, Yan Lin, Yifei Qian et al. — [SOLO: Towards Sample-Faithful and Detectable LLM Watermarking under Repeated Sampling via Content-Anchored Single-Owner Contexts](http://arxiv.org/abs/2611.34190v1)
  <details><summary>📄 Abstract</summary>
  Providers watermark the outputs of large language models, while applications sample many responses per prompt for self-consistency, best-of-n selection, and uncertainty estimation. We show that deployed configurations of distortion-free watermarks, which deduplicate keyed contexts only within a response, couple the responses of a request: answer templates make all responses query the watermark with the same context before the answer, so collisions across responses, usually assumed rare, become t...
  </details>

- **2026-11-25** — Matthieu Queloz — [Familiar Words, Unfamiliar Minds: Conventionalization without Calibration in the Vocabulary of Mind](http://arxiv.org/abs/2611.34179v1)
  <details><summary>📄 Abstract</summary>
  Speakers describe new technologies by stretching old words, letting experience of the new referents sort out which inferences carry over. I argue that stretching the vocabulary of mind to language models pulls apart two processes that theories of metaphor and linguistic change tend to conflate: conventionalization, whereby a stretched word ceases to be marked as such, and calibration, whereby the inferences it invites are fitted to what its new referents bear out. As a gene variant can reach fix...
  </details>

- **2026-11-25** — Johannes R. Hübers, Daniel Uedelhoven, Manuela Bergau et al. — [From Data Room to Report: End-to-End AI Support for M&A Legal Due Diligence](http://arxiv.org/abs/2611.34120v1)
  <details><summary>📄 Abstract</summary>
  Legal due diligence in mergers and acquisitions requires lawyers to organize heterogeneous virtual data room documents, extract transaction-relevant information and consolidate reviewed findings into a due diligence report. We present LEXI (Legal Extraction and Intelligence), a work-in-progress system that demonstrates how large language models can support this process from document ingestion to report preparation. LEXI classifies documents under a configurable due diligence taxonomy, assigns re...
  </details>

- **2026-11-25** — Christos Koutras, Yurong Liu, Laura Haas et al. — [Data Agents Need a Map: Evolving, Demand-Driven Knowledge of Large Collections](http://arxiv.org/abs/2611.33763v1)
  <details><summary>📄 Abstract</summary>
  Most data that could power rich analysis sits unintegrated and uncataloged in open data portals, data lakes, and collections of independently published tables. Data agents now answer analytical questions over such collections with a full workflow per question, including dataset retrieval, join discovery and evaluation, and tailored program synthesis, most of which are discarded when a new task arrives. The knowledge these workflows depend on, such as what each column means, which context a datas...
  </details>

- **2026-11-25** — Siyuan Chen, Yuping Gao, Tai Huang et al. — [FIG-MAC: A Fine-grained Inspiration Graph Empowered Multi-Agent Collaboration for Automated Scientific Hypothesis Generation](http://arxiv.org/abs/2611.33563v1)
  <details><summary>📄 Abstract</summary>
  Automated Scientific Hypothesis Generation (ASHG) leveraging large language models (LLMs) aims to harness their strengths in knowledge integration, logical reasoning, and text generation for efficiently producing innovative, verifiable scientific hypotheses. However, existing approaches face three critical limitations: (i) insufficient fine-grained knowledge representation, as unstructured context impairs LLM comprehension and reasoning; (ii) lack of knowledge evolution traceability, constrainin...
  </details>

- **2026-11-24** — Mingxi Yan, Vasudha Varadarajan, Qiaosi Wang et al. — [Who Attributes a Mind to Whom? Mutual Theory of Mind in Simulated User-Assistant Conversation](http://arxiv.org/abs/2611.33327v1)
  <details><summary>📄 Abstract</summary>
  When users assume that an AI chatbot has mental states, they are more likely to develop over-reliance, emotional dependence, and in extreme cases, psychological harm or self-harm. However, how these mind attributions arise in conversations and how human or AI factors influence this is still unknown. We study how users attribute minds using a minimal framework: a simulated user with different characteristics chats with assistants that differ in social style and memory. We also introduce a message...
  </details>

- **2026-11-24** — Xiaodong Luo — [APEX: Agentic Platform for Ensemble eXploration](http://arxiv.org/abs/2611.33450v1)
  <details><summary>📄 Abstract</summary>
  Ensemble-based methods provide a practical framework for history matching, prediction, and optimization of subsurface models. In methodological studies, however, performance is rarely assessed from a single run. Comparisons typically span cases, configurations, and random seeds, while each evaluation may require an expensive external simulator. Keeping such studies computationally bounded, auditable, and reproducible therefore requires more than implementing a numerical method: experiments must ...
  </details>


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 3 papers

- **2026-11-27** — Rouqaiah Al-Refai, Prashant Chandra, Aditya Naresh Patel et al. — [Linearized Face Representations for Open-Set Identity Unlearning](http://arxiv.org/abs/2611.37152v1)
  <details><summary>📄 Abstract</summary>
  Machine unlearning aims to remove the influence of selected training data without the computational cost of retraining a model from scratch. It has emerged as an important way to address data removal requests and to fulfill data-protection regulations. This is particularly relevant to face recognition systems, where models are trained on large-scale identity datasets to learn highly discriminative, nonlinear face embeddings, making targeted modifications to identity information difficult. Previo...
  </details>

- **2026-11-27** — Xinghao Li, Chenchen Tan, Youyang Qu et al. — [CAUSE: Context-Anchored State Editing for Modality-Consistent Multimodal Unlearning](http://arxiv.org/abs/2611.37104v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) can disclose memorized factual associations through both visual evidence and textual query information. Achieving modality-consistent forgetting remains a fundamental challenge in multimodal unlearning, as suppressing target knowledge through one modality does not necessarily prevent its recovery through another. Moreover, the entanglement of target and retained knowledge in shared representations complicates selective forgetting. We propose CAUSE, Contex...
  </details>

- **2026-11-24** — Mayank Gulati, Gerhard Wunder — [Deletion You Can Check: Auditing LLM Unlearning](http://arxiv.org/abs/2611.33525v1)
  <details><summary>📄 Abstract</summary>
  A common indication that a fine-tuned model has forgotten a deleted record is a membership-inference score near chance (ROC-AUC $\approx 0.5$). This reading is sound only if the comparison population represents how the record should behave after a valid deletion---a counterfactual that is rarely validated. We test this premise in a controlled $2\times2$ study pairing two membership-inference benchmarks, ArxivMIA and BookMIA, with two language models, Llama-3.2-1B and Qwen2.5-1.5B. Exact retraini...
  </details>


### 📂 benchmark
*安全评测与基准 / Safety Benchmarks & Evaluation* — 1 papers

- **2026-11-25** — Su Myat Noe, Hisami Suzuki, Kouta Nakayama et al. — [Multimodal Safety Evaluation of Vision-Language Models in Japanese](http://arxiv.org/abs/2611.33789v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language Models (VLMs) are increasingly deployed in Japanese-language settings, yet multimodal safety evaluation has been largely English-centric. We extend the Multimodal Safety Test Suite (MSTS) of Röttger et al. (2025) to Japanese as the 12th language, contributing 320 machine-translated and post-edited cases with reference answers plus 82 culturally localized Japanese images. We introduce an evaluation framework that (i) extends MSTS's 3-class safety grouping with a 5-point scale that...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 4 papers

- **2026-11-27** — Chuang Zhao, Xiaomeng Li — [To Optimize or Not to Optimize: When Input Optimization Helps and Hurts LLM Agents](http://arxiv.org/abs/2611.37373v1)
  <details><summary>📄 Abstract</summary>
  LLM agents consume heterogeneous requests, retrieved evidence, and interaction histories whose usefulness depends on how they are prepared for the task. Comparing alternative input interventions therefore requires accounting for both the task state and the execution setting. We introduce \textsc{AgentInputLab}, an open and extensible toolkit that turns input optimization from a collection of isolated techniques into a controlled decision problem: \emph{which eligible intervention, if any, should...
  </details>

- **2026-11-27** — Abdurrahman Gumus — [EvidenceAgentBench: rubric-scored evaluation of LLM agents on clinical evidence synthesis](http://arxiv.org/abs/2611.37125v1)
  <details><summary>📄 Abstract</summary>
  Clinicians increasingly ask language models what the evidence says about a treatment, and agents that search the literature are now practical. Whether their answers match the best available synthesis, and state its certainty correctly, is rarely measured. EvidenceAgentBench is a benchmark of 65 clinical PICO questions from 50 Cochrane systematic reviews published between July and October 2026, newer than the published training cut-offs of major commercial models. An agent searches PubMed and Eur...
  </details>

- **2026-11-25** — Dat Tat Mai, Hung Tran Quy, Thai Viet Pham et al. — [Not Every Input Needs Everything: Unifying Expert Gating, Model Cascades, and Agent Orchestration](http://arxiv.org/abs/2611.34112v1)
  <details><summary>📄 Abstract</summary>
  Executing monolithic neural weights, frontier foundation models, or entire multi-agent workflows uniformly on every input incurs substantial computational, latency, and monetary overhead. Conditional computation mitigates this cost by deciding dynamically which internal experts, model endpoints, or specialized agents to invoke per request. Yet token-level gating in sparse neural architectures, query-level model cascades, and task-level multi-agent coordination have largely progressed in disconne...
  </details>

- **2026-11-24** — Gratiana Fu, Josh Beitler, Brian Houck — [DevEx is for Humans, AX is for Agents: Measuring Context Health in Agentic Software Work](http://arxiv.org/abs/2611.33480v1)
  <details><summary>📄 Abstract</summary>
  Coding agents succeed or fail in the context humans give them, yet most evaluations measure only output. Drawing on developer experience research, we introduce Agent Experience (AX), an instrument that scores session transcripts on four dimensions of the CAFE(S) framework: Clarity, Actionability, Fidelity, and Efficiency; Security, a gate rather than a friction dimension, is out of scope. A rubric-guided language model rates each dimension from 1 to 5 and explains what the human could have provi...
  </details>


### 📂 other
*其他安全相关 / Other Security-Related* — 159 papers

- **2026-11-27** — Sajad Ebrahimi, Alireza Mirrokni, Negar Arabzadeh et al. — [A Comparative Reproducibility Study of Jev and Leading Reranking Models](http://arxiv.org/abs/2611.37664v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models achieve state-of-the-art effectiveness in zero-shot document reranking, but their reliance on autoregressive text generation makes them prohibitively slow and expensive for production search environments. Non-generative decision models, which return calibrated probabilities over fixed answer spaces without generating text, offer a promising alternative. In this large-scale reproducibility study, we benchmark Jev, a novel decision model, against established neural rerankers ...
  </details>

- **2026-11-27** — Jiahui Zhang, Zeren Luo, Yimin Han et al. — [PDM: Improved Adversarial Imitation Learning for Legged Robots via Parallel-Policy Distribution Matching](http://arxiv.org/abs/2611.37622v1)
  <details><summary>📄 Abstract</summary>
  Adversarial imitation learning enables agents to acquire skills from expert demonstrations, but early discriminator saturation can leave policies with uninformative rewards. We introduce Parallel-Policy Distribution Matching (PDM), a multi-task reinforcement learning framework with separate tracking and downstream policies. Both policies are trained concurrently from scratch with distinct tracking and task objectives. The tracking policy follows reference motions and generates physically feasibl...
  </details>

- **2026-11-27** — Georgios Feretzakis, Alexandros Papaspyridis — [Exact Embedding Verification on an Edge NPU: Measurements and Deployment Constraints](http://arxiv.org/abs/2611.37400v1)
  <details><summary>📄 Abstract</summary>
  Offline retrieval-augmented generation (RAG) on edge devices receives knowledge as signed packs of text and precomputed embedding vectors. Prior work showed that a signature does not bind the vectors to the text, that any verifier which accepts recomputed vectors within a cosine tolerance concedes a predictable share of queries, and that on a Raspberry Pi 5 the recomputation needed for exact checks costs a concurrently running language model 23-31% of its decoding speed on the CPU. Here we ask w...
  </details>

- **2026-11-27** — Rukai Gao, Michael Lanier, Eric Xing et al. — [Localization Is Sufficient for GPS-Denied Aerial Navigation](http://arxiv.org/abs/2611.37888v1)
  <details><summary>📄 Abstract</summary>
  Zero-shot visual place recognition against georeferenced aerial imagery supports accurate GPS-denied UAV position estimation without task-specific training, but existing results rely on prescribed flight paths, inertial odometry, and maps that describe the current scene. We study what happen when the loop is closed: a UAV released at an unknown position must reach a known goal using only sequential observations and a pre-acquired reference map, with no route, no inertial odometry in the localiza...
  </details>

- **2026-11-27** — Yuan Yin, Elias Ramzi, Tuan-Hung Vu et al. — [Argus: From Rasterized-Camera Self-Play to Real-Camera Driving](http://arxiv.org/abs/2611.37876v1)
  <details><summary>📄 Abstract</summary>
  Self-play reinforcement learning (RL) in simulation lets driving scale with compute rather than with logged human data, but learning from scratch takes billions of steps, so observations must be cheap to render. Rasterized camera views show what driving mostly depends on, the road, lanes, road users, and traffic lights, at a fraction of the cost of realistic images, and through a pretrained image encoder such as DINOv3, a real camera image resembles its raster. We present Argus, a camera policy ...
  </details>

- **2026-11-27** — Zhiyuan Zhang, Linjun Li, Zijian Zhou et al. — [Let It Glow: Controllable Emissification of Non-Emissive Textured 3D Assets with Video Diffusion Priors](http://arxiv.org/abs/2611.37798v1)
  <details><summary>📄 Abstract</summary>
  Prior work generates emissive materials for untextured meshes, whereas artists often need to add emission to assets whose materials are already authored. We introduce non-emissive textured 3D asset emissification, a task that adds controllable emission to an existing asset while preserving its geometry and all non-emissive PBR textures. Given text, a sketch, or both, an image editing model produces a reference-aligned emission control image that specifies the intended emitting regions and colors...
  </details>

- **2026-11-27** — Pratik Kafle, Kirtimaan Mohan, Marcel Yanez et al. — [Beyond two jets: recovering the CP information of QCD radiation in gluon-fusion $H\toγγ$ with matrix-element and transformer-learned observables](http://arxiv.org/abs/2611.37733v1)
  <details><summary>📄 Abstract</summary>
  Violation of charge-parity (CP) symmetry in the Higgs-top interaction leaves an imprint on the jets produced together with the Higgs boson. Parity-odd observables built from the jet momenta isolate the interference between the CP-even ($a_t$) and CP-odd ($b_t$) Higgs-gluon couplings. Existing experimental analyses build such observables from a two-jet system, typically the two jets with the highest transverse momentum. About a third of the selected signal events, however, contain a third reconst...
  </details>

- **2026-11-27** — Junsong Chen, Shuchen Xue, Yitong Li et al. — [SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation](http://arxiv.org/abs/2611.37711v1)
  <details><summary>📄 Abstract</summary>
  We introduce SANA-Video 2.5, a 16B model that generates 5-15 s 768p videos with synchronised sound in seconds on a single GPU. Linear attention keeps a fixed-size state at any length, suiting long-horizon generation. SANA-Video 2.5 scales the hybrid linear-attention backbone of SANA-Video 2.0 to 16B parameters and 15 s clips with sound. Core designs include: (1) Parallel audio stream: a 2B audio stream exchanges information with every layer of a 14B hybrid video model through time-aligned cross-...
  </details>

- **2026-11-27** — Fan Wang, Yutang Feng, Shun Lei et al. — [SongSculpt: Plan-Conditioned Fine-Grained Song Generation via Structured Temporal Planning](http://arxiv.org/abs/2611.37668v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in large language models have substantially improved long-form song generation. However, existing systems predominantly adopt a \emph{prompt-conditioned} paradigm, where heterogeneous musical control signals across different temporal granularities remain entangled within free-form prompts. Although recent methods improve controllability through temporal or section-level prompting, user intentions are still represented as unstructured textual descriptions, making fine-grained musi...
  </details>

- **2026-11-27** — Angel Villar-Corrales, Phillip Rust, Or Tal et al. — [Predicting Sight and Sound for Audio-Visual Perception, World Modeling and Intuitive Physics](http://arxiv.org/abs/2611.37579v1)
  <details><summary>📄 Abstract</summary>
  Sight and sound provide complementary supervision on a shared time axis. Yet, audio-visual (AV) self-supervised methods commonly encode the two streams separately and align them only per clip, and few benchmarks require integrating them; we address both gaps. We introduce JEP-AV, a joint-embedding predictive architecture whose single transformer encodes video, audio, or both over a shared time axis. It predicts a teacher's assignments to learned prototypes (ProtoLoss) within and across modalitie...
  </details>

- **2026-11-27** — Zongmin Zhang, Kexiang Hao, Xinyi Liu et al. — [ChemTriage: Pre-Execution Feasibility and Safety Review of Chemical Synthesis Plans with Large Language Models](http://arxiv.org/abs/2611.37553v1)
  <details><summary>📄 Abstract</summary>
  Applying a published chemical synthesis in an automated laboratory requires pre-execution review of whether current reagents, apparatus and controls support the proposed run. We evaluated how large language models convert local laboratory records into pre-execution decisions across 102 human-reviewed matched cases from 34 open-access publications, varying one decisive record so that a fixed proposal was supported, unresolved or contradicted. We compared a single-model reviewer (GPT-5.6 Sol), a s...
  </details>

- **2026-11-27** — Leonardo Vinkestijn, Shaodi You — [GLANCE-LT: Human Planning-Aware Modelling for Long-Term Pedestrian Crossing Prediction](http://arxiv.org/abs/2611.37512v1)
  <details><summary>📄 Abstract</summary>
  Pedestrian Crossing Prediction (PCP) is a critical task for road safety and autonomous driving. Existing research primarily focuses on short-term prediction, typically within a two-second horizon. However, such a limited prediction horizon may not provide sufficient time for autonomous vehicles to anticipate potential risks and react safely. We therefore argue that long-term pedestrian crossing prediction (2+ seconds) is essential. Importantly, long-term prediction is not merely a straightforwar...
  </details>

- **2026-11-27** — Ming Lin, Li Yin, Zehuan Huang et al. — [MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory](http://arxiv.org/abs/2611.37359v1)
  <details><summary>📄 Abstract</summary>
  Code-driven world models use coding agents and engines to control world evolution, while video models synthesize appearance. However, persistent world state alone does not ensure consistent appearance beyond a streaming renderer's recent context. We present MemoRenderer, a generative world renderer with geometry-aligned visual memory. Engine-provided normal and instance maps constrain scene structure, while world coordinate maps (WCMs) and instance-level canonical coordinate maps (CCMs) establis...
  </details>

- **2026-11-27** — Jan Frick, Dennis Fast, Conor Fallon et al. — [MERLIN-DDx: Learning Clinical Diagnostic Reasoning from Reference-Filtered Traces](http://arxiv.org/abs/2611.37309v1)
  <details><summary>📄 Abstract</summary>
  Large language models reason step by step in mathematics and code, but in clinical differential diagnosis (DDx) they still map notes straight to answers. One reason is that the supervision needed to teach clinical reasoning is largely missing, because clinical notes record conclusions rather than the reasoning traces behind them. We present a four-stage generator-verifier pipeline that builds this supervision. It generates diagnostic reasoning traces over real hospital admissions and checks the ...
  </details>

- **2026-11-27** — Alessandra Terranova, Alexandra Birch, Björn Ross — [Internal, Verbalised, and Perceived Confidence in Multilingual LLMs](http://arxiv.org/abs/2611.37283v1)
  <details><summary>📄 Abstract</summary>
  As large language models (LLMs) are increasingly used by humans across multiple languages, there is a need for models to express their uncertainty in a way that is well-calibrated, honest, and aligned to how users interpret it. We construct the first multilingual and distributional dataset of LLM linguistic expressions of confidence, spanning seven languages. Each expression is labelled with a corresponding probability distribution and the belief intervals labelled by native-speaker annotators. ...
  </details>

- **2026-11-27** — Bokang Yang, Lichao Mou, Yuhang Yan et al. — [UniMap-Verify: One-Class Map-Image Consistency Verification with MLLM-Guided Semantic Hard Negatives](http://arxiv.org/abs/2611.37133v1)
  <details><summary>📄 Abstract</summary>
  Ensuring consistency between maps and the real world is critical, yet manual verification remains time-consuming. Aerial imagery offers a cost-effective and widely available proxy for large-scale map verification. In this work, we address unsupervised / one-class map-image consistency verification, where training relies solely on aligned positive pairs without any annotated mismatches. While realistic for map maintenance, this setting is challenging because random negative samples are often too ...
  </details>

- **2026-11-27** — Ziyuan Zhao, Yuxuan Wu, Gus Xia — [FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation](http://arxiv.org/abs/2611.37049v1)
  <details><summary>📄 Abstract</summary>
  Current video generation models can produce high-quality, game-style videos from text prompts. Game world models build on this by injecting action control into video backbones, turning generative models into interactive game simulators. While such works move toward playable world models, maintaining consistency with underlying game rules remains a key challenge, which is crucial for human gameplay. Recent works typically address this by explicitly modeling rule-based states. However, these metho...
  </details>

- **2026-11-27** — Shilin Ma, Mu Lin, Chubin Zhang et al. — [RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies](http://arxiv.org/abs/2611.37041v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in agentic robots have demonstrated strong manipulation capabilities by integrating foundation models with low-level control policies. However, existing manipulation benchmarks predominantly evaluate agents through isolated task episodes, leaving their ability to leverage accumulated experience across successive tasks insufficiently explored. To bridge this gap, we introduce RoboMite, a benchmark for multi-round interdependent manipulation task evaluation, where later tasks depen...
  </details>

- **2026-11-27** — Jongho Yoon, Jeonghyun Choi, Jaemin Seo et al. — [Phase-Aware Monte Carlo Tree Search with LLM-Guided Proposal for Multi-Objective Physical Design Tuning](http://arxiv.org/abs/2611.37032v1)
  <details><summary>📄 Abstract</summary>
  Physical design tuning must search a large parameter space under a limited budget of expensive full-flow executions. The task is hard because design decisions are phase-coupled, failures may surface only in later stages, and multiple PPA objectives must be traded off over clean-feasible solutions. We present PILOT-Agent, a phase-aware framework that formulates this problem as Monte Carlo Tree Search over configuration prefixes aligned with the ordered stages of the design flow. At each prefix, a...
  </details>

- **2026-11-27** — Shi Qiu, Ziwei Yan, Yunkai Dang et al. — [ICL-R: Reconstructing the Computational Effects of Demonstrations for Implicit Multimodal In-Context Learning](http://arxiv.org/abs/2611.37031v1)
  <details><summary>📄 Abstract</summary>
  Multimodal in-context learning (ICL) enables multimodal large language models (MLLMs) to adapt to downstream tasks through interleaved image and text demonstrations. However, retaining these demonstrations not only increases the sequence length and latency at inference time but also makes predictions sensitive to how demonstrations are selected and presented. Although existing implicit ICL methods approximate demonstration effects through representation shifts or attention routing, they still su...
  </details>

- **2026-11-27** — Zhengtong Zhu, Wenjie Dong, Zhi Xu et al. — [InstructMontage: Beat-Aware Learning for Instruction-Guided Multi-Track Video Editing](http://arxiv.org/abs/2611.36998v1)
  <details><summary>📄 Abstract</summary>
  Instruction-guided video editing requires organizing visual content into a coherent narrative while coordinating multiple tracks on a shared timeline. Learning this capability is challenging: exact-position rewards provide limited guidance for shot ordering, processing numerous shots incurs visual token costs, and existing video annotations offer limited supervision for structured multi-track editing. We introduce InstructMontage, a unified vision-language model to jointly generate shot arrangem...
  </details>

- **2026-11-27** — Jacob Lin, Simon Weber, Ronald Clark — [TrackCast: Forecasting Object Motion as Full-Surface 3D Point Tracks](http://arxiv.org/abs/2611.37954v1)
  <details><summary>📄 Abstract</summary>
  Anticipating how objects move is a fundamental capability of visual intelligence. Point tracks describe this motion independently of appearance, but most point-track forecasters either predict 2D trajectories of in-view pixels or lift those pixels to 3D with per-pixel depths. They track pixels, not objects, and therefore forecast only the visible part of an object's surface. We introduce the task of full-surface 3D point-track forecasting: predicting the future 3D tracks of every point on an obj...
  </details>

- **2026-11-27** — Yueru Jia, Perry Dong, Dorsa Sadigh et al. — [Reinforcement Learning for VLAs Requires Updating Only a Single Layer](http://arxiv.org/abs/2611.37735v1)
  <details><summary>📄 Abstract</summary>
  Online reinforcement learning (RL) has shown promise for improving vision-language-action (VLA) models and unlocking new manipulation capabilities. While selective VLA fine-tuning has been studied under supervised learning, the trainable capacity required during online RL remains less understood. Unlike behavior cloning on fixed demonstrations, the action distribution used to train the VLA continually evolves through environment interaction. This raises the question: How much of a pretrained VLA...
  </details>

- **2026-11-27** — Haifeng Zhang, Yuchen Wang, Yuchen Bian et al. — [RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation](http://arxiv.org/abs/2611.37700v1)
  <details><summary>📄 Abstract</summary>
  Embodied AI is moving toward long-horizon loco-manipulation and large-scale pretraining, yet such data are costly to collect on real robots, which calls for generating whole-home scenes and trajectories automatically in simulation. We present RoboHome, a whole-home simulation scene and data generation framework for embodied long-horizon loco-manipulation. Scene generation is constrained by robot loco-manipulation affordance: on real floorplans, it performs floorplan selection, room pre-layout, a...
  </details>

- **2026-11-27** — Gang Yang, Nigel Jian Wei Goh, Shuo Sun et al. — [How Much Has Embodied AI Progressed? A Meta-Analysis on Robot Manipulation Benchmarks vs. VLA, WAM, and LLM Agents](http://arxiv.org/abs/2611.37509v1)
  <details><summary>📄 Abstract</summary>
  Robot manipulation policies, from vision-language-action models (VLAs) and world-action models (WAMs) to, most recently, large language model (LLM) agents, now improve within months. However, each benchmark separates them only over a narrow range: older benchmarks saturate, while on newer ones most policies score in the single digits, so policies evaluated on different benchmarks cannot be compared and the pace of progress cannot be measured. We place policy capabilities and task difficulties fr...
  </details>

- **2026-11-27** — Songyao Jin, Kun Zhou, Xinyue Wang et al. — [Less Fusion, Same Action: Revisiting Redundant Connectivity in Mixture-of-Transformer based Robot Policy Models](http://arxiv.org/abs/2611.37247v1)
  <details><summary>📄 Abstract</summary>
  Mixture-of-Transformers (MoT) robot policies typically maintain dense expert connectivity across network depth, yet it remains unclear how much of this connectivity is actually necessary for downstream adaptation. We conduct a systematic empirical study of expert connectivity redundancy by sparsifying pretrained MoT policies during fine-tuning across multiple architectures and robot manipulation benchmarks. We find that substantial portions of dense expert connectivity can be removed while large...
  </details>

- **2026-11-27** — Chenkai Pan, Xinglong Xu, Yuxia Zhu et al. — [CoPlay: Learning When to Speak and What to Say as Game Companions](http://arxiv.org/abs/2611.37162v1)
  <details><summary>📄 Abstract</summary>
  A game companion watches the player's screen and must decide both what to say and whether to speak at all. A warning about an incoming threat is useful only while the player can still act on it, and for most of a session silence is the right response. Question-driven video benchmarks score answers to questions that accompany a clip or a stream. They evaluate the answer rather than the decision to intervene, and a posed question marks when a reply is expected. We formulate game companionship as t...
  </details>

- **2026-11-27** — Qirui Zhong, Juncheng Wang, Shujun Wang et al. — [SAGA: A Surgical Agentic Generation Architecture for Perception-in-the-Loop Controllable Video Generation](http://arxiv.org/abs/2611.37029v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in video generation provide new opportunities for surgical video synthesis, yet controllable surgical video generation remains challenging due to the stochastic nature of generative models and the strict requirements on instrument manipulation and surgical consistency. Existing approaches typically follow an open-loop paradigm, assuming that generated videos faithfully execute the given motion commands, which may lead to visually plausible but uncontrollable surgical motions. In ...
  </details>

- **2026-11-27** — Anqi Li, Yijia Weng, Yang You et al. — [Grounded in Imagination: Belief-Guided Embodied Task Planning in Uncertain, Dynamic Environments](http://arxiv.org/abs/2611.37955v1)
  <details><summary>📄 Abstract</summary>
  A robot in a household faces heterogeneous uncertainty: unknown object locations, unstated arrangement preferences, and a housemate who might move things by unclear habits. Such settings require planning that is grounded in imagination: driven not only by the observed state, but also by beliefs about task-relevant unknowns. This leads to two challenges: identifying and representing the task-relevant unknowns among the unbounded possibilities of an open world and revising them from new observatio...
  </details>

- **2026-11-27** — Rui Chen, Yue Gong, Xiang Li et al. — [Intrinsic Layers: Unifying Amodal Layering and Intrinsic Decomposition for Object Editing and Cross-Scene Reinsertion](http://arxiv.org/abs/2611.37846v1)
  <details><summary>📄 Abstract</summary>
  Extracting editable object assets from a single image requires completing occluded regions, disentangling intrinsic properties, and removing object-induced background effects. Existing layering methods retain environment-dependent appearance, while inverse rendering typically estimates visible-surface attributes without completing occluded object regions. To address these limitations, we introduce IntrinsicPairs, a Blender-rendered dataset pairing object-present and object-absent scenes with amo...
  </details>

- **2026-11-27** — Ali Sharifi-Zarchi, Amir Bahmani — [Generalization, Explainability and Limitation of Weight-Space Programming](http://arxiv.org/abs/2611.37841v1)
  <details><summary>📄 Abstract</summary>
  The surprising ability of large language models (LLMs) to work directly on the weights of neural networks, known as weight-space programming, may be a genuine capability, or a limited one that is largely explained by their familiarity with widely used architectures. The evidence so far comes from few experiments on such architectures, and how far the ability generalizes to new networks and tasks remains unclear. We introduce the Weight Engineering Benchmark (WEBench), with 210 tasks in 56 famili...
  </details>

- **2026-11-27** — Rushitha Satla, Nithin Nagaraj — [Labels, Sources and Routes: Presentation Sensitivity and Advice Following in Language Models](http://arxiv.org/abs/2611.37772v1)
  <details><summary>📄 Abstract</summary>
  A hallmark of intelligence is the ability to make reliable decisions even when the same evidence takes a different form. Can language-model agents do this consistently? Across 59 model versions, we collected 381,258 responses and navigation episodes to study ten operational biases, namely structural, positional, numerical, ordinal, statistical, informational, logical, semantic, cognitive, and self-referential. We began with choices and rankings for which any option was acceptable. How often did ...
  </details>

- **2026-11-27** — Zhiyu Wang, Jinling Yuan, Bingxin Zhou et al. — [Human-Steered Recursive Improvement in a Month-Long Virtual Cell Research Campaign](http://arxiv.org/abs/2611.37759v1)
  <details><summary>📄 Abstract</summary>
  Autoresearch systems, which run experiments and improve their own results, have advanced mostly where every attempt can be scored quickly and cheaply, in runs of days and with no people after launch. Real research differs on all three counts, since it runs for months, its true evaluation is expensive and rare, and people take part throughout. We therefore ask whether autoresearch can keep improving over a month and what sustains it, whether it can work when true evaluation is scarce, and what hu...
  </details>

- **2026-11-27** — Zhicheng Liu, Chen Zhu, Zhouxiang Zhao et al. — [Energy-Efficient Mobile Embodied Agent Network (MEAN) over Wireless Communications](http://arxiv.org/abs/2611.37675v1)
  <details><summary>📄 Abstract</summary>
  In this paper, we investigate energy-efficient joint trajectory, semantic compression, and transmit power optimization for a mobile embodied agent network (MEAN) over wireless communications. In the considered system, each robot senses an assigned target and relocates toward higher channel gain to transmit its compressed update to a multi-antenna base station (BS). During relocation, shared knowledge-graph compression overlaps with travel and shortens transmission duration at the expense of comp...
  </details>

- **2026-11-27** — Arooj Fatima, Saad Saghir Minhas, Adnan Rashid — [A Comparative Formal Verification Framework for General-Purpose CPU Scheduling in Rocq](http://arxiv.org/abs/2611.37651v1)
  <details><summary>📄 Abstract</summary>
  CPU scheduling determines which runnable process receives the processor and directly affects system responsiveness, fairness, and overall performance. Although many scheduling policies have been extensively studied and implemented, their correctness is typically justified through informal reasoning, examples, or simulations rather than machine-checked proofs. Existing formal verification efforts also focus predominantly on real-time scheduling, leaving general-purpose scheduling policies compara...
  </details>

- **2026-11-27** — Amana Batool, Zhangchi Qiu, Christopher P. Carty et al. — [Schema-Guided LLM Verification and Conflict Resolution between LLM-Based and Data-Driven Causal Discovery](http://arxiv.org/abs/2611.37328v1)
  <details><summary>📄 Abstract</summary>
  Learning causal structure from observational data requires more than statistical association. Data-driven causal discovery methods can recover unsupported edges when their assumptions are violated, or samples are limited. Large language models (LLMs) can interpret variable semantics but may produce judgments unsupported by the data. We introduce LLM-based conflict resolution (LLM-CR), a hybrid causal discovery framework that reconciles these complementary sources of evidence. LLM-CR separately c...
  </details>

- **2026-11-27** — Haotian Gu, Hao Liu, Jiaying Ma et al. — [TabDivER: A Diversity-Enhanced Retrieval Framework for Tabular Foundation Models](http://arxiv.org/abs/2611.37302v1)
  <details><summary>📄 Abstract</summary>
  Tabular data is one of the most ubiquitous sources of information worldwide, spanning a broad spectrum of domains. The inherent heterogeneity makes generalizing across tables a fundamental bottleneck that has significantly hindered the development of Tabular Foundation Models (TFMs). Recently, in-context learning (ICL) has emerged as a promising solution for TFMs, leveraging a small set of contextual samples to facilitate cross-table inference. Existing ICL-based TFMs generally follow two distin...
  </details>

- **2026-11-27** — Alireza Zarei, Jonathn Chang, Radoslav Koynov et al. — [Disentangling and Mitigating Biases in LLM-as-a-Judge Evaluation of Summaries](http://arxiv.org/abs/2611.37292v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) increasingly both generate and evaluate summaries, but fair comparison is difficult because judge bias can dominate genuine quality differences. We summarize 200 recent Guardian Science articles with four open-weight LLMs and compare them with four LLM judges. Length dominates uncontrolled comparisons, with the longer summary winning 74% of decided pairs, a share that drops to 57% once a fixed length budget is enforced with Divide-Verify-Refine. Position then takes o...
  </details>

- **2026-11-27** — Amana Batool, Zhangchi Qiu, Christopher P. Carty et al. — [Evaluating Retrieval-Augmented Large Language Models for Causal Discovery in Cerebral Palsy](http://arxiv.org/abs/2611.37284v1)
  <details><summary>📄 Abstract</summary>
  Understanding how neuromuscular impairments affect gait and functional outcomes is a key goal of cerebral palsy research. Identifying these causal relationships requires careful interpretation of clinical data, domain knowledge, and modeling assumptions. Large language models (LLMs) offer a potential source of this background knowledge, but their responses may lack the specialized information and supporting evidence needed for reliable causal judgments. Retrieval from scientific literature provi...
  </details>

- **2026-11-27** — Kailai Sun, Xiaochen Chang, Ziyou Zhang et al. — [SocialDreamer: Imagining Social Futures for Individual Decision-Making](http://arxiv.org/abs/2611.37264v1)
  <details><summary>📄 Abstract</summary>
  World models use imagined futures to guide action. However, in social environments, the same proposal can elicit different responses because participants have observed different events or interpret them in light of different beliefs and goals. We introduce SocialDreamer, an ego-centric world model that treats other participants' responses as both drivers of social change and evidence about hidden social states. From its interaction history, the ego agent maintains a distribution over structured ...
  </details>

- **2026-11-27** — Lucia Domenichelli, Iuri Macocco, Dominique Brunato et al. — [Linguistic Features of Local Geometry in Language Models](http://arxiv.org/abs/2611.37257v1)
  <details><summary>📄 Abstract</summary>
  Intrinsic dimensionality (ID) describes the effective complexity of language-model representations, but dataset-level estimates obscure variation across individual inputs and make it difficult to examine multiple linguistic properties jointly. We address this limitation by estimating pointwise ID relative to a fixed reference set and relating it to interpretable surface, morphosyntactic, and syntactic features. Across Pythia, Qwen, and Apertus, compact linguistic profiles predict pointwise ID at...
  </details>

- **2026-11-27** — Atahan Ozer, Lennart Papp, Noelia Otero et al. — [RiverFormer: Attention Based Operational Streamflow Forecasting](http://arxiv.org/abs/2611.37214v1)
  <details><summary>📄 Abstract</summary>
  Operational streamflow forecasting requires models to translate historical meteorological conditions and future weather forecasts into discharge predictions. An important distinction from conventional time-series forecasting is that observed discharge is unavailable as an initial condition at inference time. Models must instead infer the evolving catchment state from historical meteorological forcings and static attributes by learning rainfall--runoff dynamics rather than extrapolating the obser...
  </details>

- **2026-11-27** — David Bencsik, Vince Velkey, Zoltán Udvarnoki — [LLM Agent Performance on Obfuscated Financial Data](http://arxiv.org/abs/2611.37177v1)
  <details><summary>📄 Abstract</summary>
  Evaluating LLM agents in their ability to make prediction models for financial markets and manage capital is challenging. There are three reasons for that: it's hard to obtain hedge fund quality financial data, agents show substantial variability in their response on the same prompt, and prediction accuracy and capital allocation are separate factors that both affect the outcome. We analyse the agent performance on obfuscated hedge fund quality futures data in three ways: 1. in a simple data-onl...
  </details>

- **2026-11-27** — Yuyang Zhang, Baosong Fan — [The Resolution Blind Spot: How Proxy Metrics and LLM-as-a-Judge Mask Forgetting and Reject Pareto-Superior Models in Low-Resource 7B Fine-Tuning](http://arxiv.org/abs/2611.37140v1)
  <details><summary>📄 Abstract</summary>
  Practitioners adapting 7B-scale language models on consumer 8 GB GPUs routinely iterate through synthetic data generation, 4-bit QLoRA fine-tuning, and pairwise LLM-as-a-Judge evaluation. Through a forensic audit of a 10-checkpoint Chinese CS domain-adaptation pipeline (Qwen2.5-7B-Instruct) and a 24,170-chunk retrieval upgrade (bge-small to bge-large), we uncover a compound Resolution Blind Spot: (1) Open-ended proxies reward textbook style mimicry while masking statistically significant catastr...
  </details>

- **2026-11-27** — JunGyu Lee, Chaemin Hwang, Jisu Shin et al. — [Attribute-Aware Crowd Generation](http://arxiv.org/abs/2611.37014v1)
  <details><summary>📄 Abstract</summary>
  Crowds differ from place to place, and behavior differs from person to person. For example, children often walk with their parents around schools, while phone users tend to pay less attention to their surroundings. Capturing this diversity is essential for realistic crowd simulation. However, since datasets that provide both scene maps and pedestrian attribute annotations remain limited, existing crowd generation models do not explicitly learn attribute-dependent patterns. In this paper, we intr...
  </details>

- **2026-11-27** — Huck Stepanyants, Xu Pan, Daniel Lee et al. — [Statistical mechanics of episodic memory in LLMs](http://arxiv.org/abs/2611.36995v1)
  <details><summary>📄 Abstract</summary>
  Episodic memories unfold as ordered sequences of correlated events that must be stored in a network which already embodies extensive knowledge of the world, a setting that classical associative memory theories do not address. The brain is thought to employ complementary learning systems for this task: each new episode is stored rapidly in the hippocampus as its own engram, on top of slowly accumulated cortical knowledge. In such a system, the synaptic cost of storing each episode limits how many...
  </details>

- **2026-11-27** — Yash Pandey, Mahsa Baktashmotlagh, Marius Portmann et al. — [When Models Disagree with the Majority: Human-Supported Errors in Dynamic Facial Expression Recognition](http://arxiv.org/abs/2611.36984v1)
  <details><summary>📄 Abstract</summary>
  Annotators can assign different emotion labels to the same facial expression in a video. Yet dynamic facial expression recognition benchmarks typically score each prediction against a single reference label. A prediction may therefore be marked incorrect even when some annotators chose the same emotion. We examine how often these errors match an annotated alternative and whether the matches can be explained by the emotions each model commonly confuses. We evaluate Qwen3-VL-8B-Instruct and Gemma4...
  </details>

- **2026-11-27** — Long Wang — [From Task Supervision to Natural-Language Rules through Global Explanation Spaces](http://arxiv.org/abs/2611.36973v1)
  <details><summary>📄 Abstract</summary>
  A customer-service reply depends on what the customer wants and what has already happened in the conversation. We learn global explanation spaces that describe dialogue states and response attributes using named dimensions shared across examples. Feedback from a supervised intent classifier guides revisions to the input dimensions. A mapping learned from demonstrated replies predicts which response attributes to emphasize given the dialogue state. On six ABCD customer-service intents, the revise...
  </details>

- **2026-11-25** — Charlie Griffin, Oliver Makins, Asa Cooper Stickland et al. — [Attack Policy Selection can Mislead Monitor Evaluators](http://arxiv.org/abs/2611.34934v1)
  <details><summary>📄 Abstract</summary>
  AI monitors, classifiers that flag dangerous behaviour by AI agents, are often evaluated against transcripts generated by attack policies acting as proxies for dangerous behaviour in deployment. We evaluate an ex-production OpenAI monitor as a case study and find that measured false negative rate is highly sensitive to both the method used to generate attack policies and the level of optimisation applied within that method. This rate ranged from 0.5\% to 20.8\% across optimisation levels of a si...
  </details>

- **2026-11-25** — Baihan Yang, Xin Lin, Yufan Wei et al. — [High-Fidelity Image Matting with Pixel-Space Diffusion Transformers](http://arxiv.org/abs/2611.34929v1)
  <details><summary>📄 Abstract</summary>
  Diffusion models have shown strong potential for image matting by transferring generative priors learned from large-scale pretraining. However, existing approaches largely rely on latent diffusion models, whose compressed representations and VAE-based reconstruction introduce a mismatch with the high-frequency precision required for matting. We present PixelMatte, a framework that adapts pretrained pixel-space diffusion transformers for high-fidelity image matting. We show that strong image-cond...
  </details>

- **2026-11-25** — Kumar Shubham, Devendra Vyas, Vidushi Agarwal et al. — [Repairing the Trustworthiness of Distilled Language Models](http://arxiv.org/abs/2611.34831v1)
  <details><summary>📄 Abstract</summary>
  Knowledge distillation enables the deployment of large language models through smaller student models, but the compression process can introduce regressions in trustworthiness even when downstream performance is preserved. Repairing such failures is challenging because the original distillation corpus is often unavailable, while direct preference optimization may alter capabilities inherited from the teacher. We propose a targeted repair framework based on the proximal Bregman response function ...
  </details>

- **2026-11-25** — Daiwei Chen, Anda He, Binwei Yao et al. — [One Model, Many Modes: Evolving System Prompt Ensembles for Creative Generation](http://arxiv.org/abs/2611.34760v1)
  <details><summary>📄 Abstract</summary>
  Preference-aligned LLMs can exhibit mode collapse, concentrating their output distributions around a narrow set of high-reward responses. This limits creative generation, which requires quality, novelty, and diversity. Existing test-time methods often emphasize diversity, giving less attention to whether individual responses are both high-quality and novel. This distinction matters in practical use, where users may seek a single compelling, original response. We formalize creative generation as ...
  </details>

- **2026-11-25** — Soumik Bhattacharjee, Musa Tur Farazi, Md Nasir Uddin et al. — [Spec2Weights: Certifying Networks that a Language Model Writes from a Specification](http://arxiv.org/abs/2611.34711v1)
  <details><summary>📄 Abstract</summary>
  A language model can write the weights of a small MLP, CNN, RNN or GNN from a plain-language specification, with no data and no gradient step. We ask when such a network can be proved exact in the float32 arithmetic it actually runs in. A float-safety lemma makes exhaustive float32 enumeration a proof for any summation order, and a layered error bound covers networks whose weights are not short binary fractions. With dynamic programming, template checks, an SMT proof, breadth-first search and in...
  </details>

- **2026-11-25** — Yuxia Zhu, Shiying Zhang, Lingzhuang Sun et al. — [PoVi: Agentic Poetry-to-Video Generation with Knowledge Grounding and Figurative Understanding](http://arxiv.org/abs/2611.34690v1)
  <details><summary>📄 Abstract</summary>
  Poetry-to-video generation requires more than translating text into visual scenes. Poetic language is highly compressed, often depends on historical and cultural knowledge, and frequently conveys meaning through metaphor, imagery, and other non-literal expressions. We introduce PoVi, a benchmark and agentic framework for grounded poetry-to-video generation, evaluating semantic grounding, discourse coherence, and audiovisual realization. PoVi reconstructs poem semantics into an evidence-bounded r...
  </details>

- **2026-11-25** — Ruixiang Wang, Xinyue Yao, Xuanning Zhou et al. — [DemoFoundry: Toward Scalable Photorealistic Robot Data with Coding Agents and Generative Rendering](http://arxiv.org/abs/2611.34671v1)
  <details><summary>📄 Abstract</summary>
  Scaling robot learning requires demonstrations that combine realistic visual observations with reliable action supervision. Simulation-based synthesis faces a substantial visual gap relative to real environments, while video-only generation struggles to maintain physically consistent interactions and provide aligned action labels. We present DemoFoundry, an automated framework that couples coding agents with generative rendering to synthesize photorealistic and physically grounded robot demonstr...
  </details>

- **2026-11-25** — Cui Yakun, Tiantian Geng, Huixiang Kong et al. — [Recalling the Past to Answer the Present: Context-Aware Multi-Evidence Reasoning for Streaming Video Question Answering](http://arxiv.org/abs/2611.34545v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) have achieved remarkable progress in video understanding, yet existing video question answering (VQA) benchmarks mainly evaluate models in offline settings. Real-world streaming scenarios instead require models to answer context-dependent queries by retrieving and reasoning over evidence distributed across the video history. We introduce StreamRecall, a benchmark for context-aware Multi evidence reasoning in streaming video QA. StreamRecall requires models to retrie...
  </details>

- **2026-11-25** — Samah Fodeh, Sreeraj Ramachandran, Ganesh Puthiaraju et al. — [EPPC-CARE: Staged Hierarchical Annotation of Communication Behaviors in Secure Patient-Provider Messages](http://arxiv.org/abs/2611.34539v1)
  <details><summary>📄 Abstract</summary>
  Objectives: Patient portal messages provide invaluable information about communication dynamics between patients and healthcare providers, but extracting it manually is labor-intensive. We developed and evaluated EPPC-CARE, an automated framework for identifying communication behaviors together with the supporting text for each classification. Materials and Methods: From 867 messages, we obtained 5,516 reference standard annotations. Each annotation is a triplet of communication-related text (sp...
  </details>

- **2026-11-25** — Yurun Chen, Biao Yi, Qihang Yu et al. — [EgoUseBench: Benchmarking Computer-Use Agents under Evolving First-Person Contexts](http://arxiv.org/abs/2611.34466v1)
  <details><summary>📄 Abstract</summary>
  AI wearables, such as smart glasses, extend the context available to agents beyond digital environments to users' physical surroundings. With these devices, computer tasks can originate from users' ongoing activities rather than solely from explicit instructions. Through first-person observations, agents can identify objects and activities relevant to user requests and ground digital tasks in the surrounding context. We call this interaction paradigm Ego Use. However, first-person observations a...
  </details>

- **2026-11-25** — Zhongpai Gao, Anwesa Choudhuri, Meng Zheng et al. — [Evidence-Aligned Benchmarking and Learning for Medical Video Language Models](http://arxiv.org/abs/2611.34465v1)
  <details><summary>📄 Abstract</summary>
  A medical video language model should answer from the visual evidence its question asks about. We find three places where this breaks down and address each with an approach we call MedEvidU. First, benchmarks reward answers that ignore the video: on one dataset, the position of a clip within its recording predicts the surgical step in 37% of questions, and a constant answer beats every trained model on a standard safety-assessment metric. We build MedVidBench-v2, 34 tasks from 18 surgical and cl...
  </details>

- **2026-11-25** — Abdullah Hashmat, Danish Javed, Usman Naseem et al. — [IRTIQA: Evolving in English, Evaluated in Urdu -- Does Agent Self-Evolution Transfer from English to Urdu and Code-Switched Input?](http://arxiv.org/abs/2611.34303v1)
  <details><summary>📄 Abstract</summary>
  As LLM agents increasingly learn from their own experience, the tasks they learn from and are evaluated on are almost always in English. We ask whether self-evolution transfers from English to Urdu, and release IRTIQA, a benchmark of aligned English, Urdu-translated, and Urdu code-switched variants of DROP, SNIPS, AppWorld, and SkillsBench, built with a matrix-language code-switching pipeline and human verification. Using IRTIQA, we evaluate three self-evolving frameworks, Tool-R0 (self-play RL)...
  </details>

- **2026-11-25** — Milad Panahi, Annalisa Bracco — [LatENSO v1.0: a learned latent state of the tropical Pacific for seasonal ENSO operators and forecasting](http://arxiv.org/abs/2611.34296v1)
  <details><summary>📄 Abstract</summary>
  Here we present LatENSO v1.0, a machine-learning forecast system for the El Niño-Southern Oscillation (ENSO) built around a learned, 32-dimensional state of the tropical Pacific. A Swin-transformer autoencoder compresses thirteen monthly-averaged ocean and atmosphere fields into 32 numbers, trained to reconstruct the fields, with no forecast target. The 32 numbers rebuild the fields as well as O(100) empirical orthogonal functions. Two seasonal operators use this state. The first is the extended...
  </details>

- **2026-11-25** — Jing Liu, Fangfei Li, Xin Jin et al. — [Energy-Aware Distributed Task Allocation via Local Submodular Maximization](http://arxiv.org/abs/2611.34293v1)
  <details><summary>📄 Abstract</summary>
  This paper studies distributed task allocation under time-varying agent sets, task sets, and communication graphs. At each decision epoch, the stage allocation problem is formulated as monotone submodular maximization over a time-varying, energy-filtered admissible ground set subject to a partition-matroid constraint. We develop a Distributed Adaptive Greedy Bidding Algorithm (DAGBA) that combines local admissible-set construction, conditional marginal bidding, and neighbor-based conflict resolu...
  </details>

- **2026-11-25** — Modi Jin, Xuying Zhang, Yijing Guo et al. — [StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation](http://arxiv.org/abs/2611.34290v1)
  <details><summary>📄 Abstract</summary>
  Modern video foundation models generate high-quality short clips, but preserving long-video consistency and correctly depicting event-driven state changes remain challenging. Existing agentic workflows face these challenges because continual planning and repair accumulate context, while reference updates remain limited. We introduce StateWeaver, which combines Active States and Hierarchical Collaboration to connect review-driven visual reference updates with cross-shot state inheritance. Active ...
  </details>

- **2026-11-25** — Guangyu Liu, Hanzhang Wang, Huijia Zhang et al. — [Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](http://arxiv.org/abs/2611.34288v1)
  <details><summary>📄 Abstract</summary>
  Embodied world models aim to predict future interactions that are both visually realistic and physically consistent. Yet explicit 3D motion prediction alone does not guarantee that object structure and contact relationships are preserved. Beyond motion prediction, 3D representations provide an explicit state space for imposing structural and physical constraints. Building on this insight, we introduce RehearsalWorld, an editable robot world model driven by 3D Interaction Rehearsal (3DIR). Given ...
  </details>

- **2026-11-25** — Yujia Chen, Rui Sun, Huayu Mai et al. — [Beyond Logits: Coherent Hallucination Mitigation via Attention Contrastive Decoding](http://arxiv.org/abs/2611.34207v1)
  <details><summary>📄 Abstract</summary>
  Large Vision-Language Models (LVLMs) demonstrate impressive multimodal capabilities, yet suffer from hallucination - generating factually inaccurate content. Contrastive Decoding (CD) mitigates this by contrasting amateur and expert branches at the logit level. However, our investigation reveals that such logit-level interventions fundamentally compromise generation coherence, necessitating restrictive penalty constraints unrelated to hallucination suppression.   We introduce Attention Contrasti...
  </details>

- **2026-11-25** — Ziyu Shan, Xiao Ma, Kangrui Yu et al. — [WAtcher: Watching Ahead for Safe Robotic Manipulation with Efficient World-Action Models](http://arxiv.org/abs/2611.34124v1)
  <details><summary>📄 Abstract</summary>
  World-action models (WAMs) couple future imagination with action generation, but they execute every action chunk while ignoring the potential risk. To fill this gap, we present WAtcher, a safety-aware world-action framework in which the policy imagines the outcome of the candidate chunk before execution. For fast future preview, WAtcher builds on a compact WAM whose video expert imagines the visual outcome in only two denoising steps. In addition, we propose Safe-Guard, a lightweight module kept...
  </details>

- **2026-11-25** — Yaniv Galron, Rabeeh Karimi Mahabadi, Maor Ashkenazi et al. — [Improving Tail-Augmented Speculative Drafting with Hidden State Mixing and Gradient Detach](http://arxiv.org/abs/2611.34092v1)
  <details><summary>📄 Abstract</summary>
  Multi-token prediction (MTP) modules and EAGLE-style drafters support efficient speculative decoding by reusing target-model hidden states. Their autoregressive use, however, introduces a training-inference mismatch: training supplies sequences of hidden states from the backbone or a single MTP step, whereas inference attends to a target-model prefix followed by a growing tail of recurrently generated MTP states. EAGLE-3's training-time test (TTT) explicitly simulates this behavior during traini...
  </details>

- **2026-11-25** — Yamato Takahagi, Yoshinari Motokawa, Toshiharu Sugawara — [Post-Training Policy Replication for Strategy-Following Multi-Agent Deep Reinforcement Learning across Team Sizes](http://arxiv.org/abs/2611.34035v1)
  <details><summary>📄 Abstract</summary>
  Although multi-agent deep reinforcement learning enables coordinated behavior, aligning it with managerial intent remains difficult due to complex agent interactions. Although the strategy-following distributed attentional actor architecture (sfDA7-X) improves controllability via regional instructions, instruction combinations scale exponentially with team and instruction sizes, leading to prohibitive training costs and poor transferability. To reduce this computational cost, we introduce a team...
  </details>

- **2026-11-25** — El Houcine El Moussaoui, Chouaib El Hachimi, Saïd Khabba et al. — [Assessing the Physical Interpretability of AlphaEarth Foundation Embeddings Through Multi-Sensor Satellite Time-Series Benchmarking for Agricultural Mapping](http://arxiv.org/abs/2611.34019v1)
  <details><summary>📄 Abstract</summary>
  Accurate and dynamic maps of agricultural LULC are important for agricultural water resource management, particularly in areas where water scarcity is prevalent, such as Morocco. Here, we evaluate the utility of AlphaEarth Foundation Model (AEF) embeddings for agricultural LULC and irrigation-type mapping in Morocco. AEF embeddings were compared to single-date and time-series remote-sensing features using three machine-learning classifiers: XGBoost, CatBoost, and TabPFN. We also evaluated whethe...
  </details>

- **2026-11-25** — Yuze Zhu, Jacky Li, Yusen Luo et al. — [Targeted Adaptation of World-Action Models via Interaction and Motion Heads](http://arxiv.org/abs/2611.33963v1)
  <details><summary>📄 Abstract</summary>
  World-Action Models (WAMs) are a promising new paradigm of robot manipulation policies that jointly generate future video and actions. Successful manipulation requires both identifying where to interact and modeling how the robot and objects move. Yet standard adaptation methods, such as full fine-tuning and LoRA, do not explicitly select parameters aligned with these manipulation-specific capabilities. Motivated by this challenge, we discover two functionally specialized families of attention h...
  </details>

- **2026-11-25** — Shayan Baghayi-Nejad, Jeongsol Kim, Jong Chul Ye — [TWIST: Teacher-Weighted Initial-Noise Spherical Transform for Quality-Preserving Diversity in Distilled Diffusion Models](http://arxiv.org/abs/2611.33895v1)
  <details><summary>📄 Abstract</summary>
  Timestep-distilled diffusion models generate high-quality images in one or a few steps, but often suffer from reduced mode coverage and limited diversity. Recent methods improve diversity by optimizing the initial noise at inference time, requiring costly backpropagation through the denoiser. Moreover, their diversity objectives typically repel generated samples without accounting for how the corresponding teacher model distributes its outputs. We introduce Teacher-Weighted Initial-noise Spheric...
  </details>

- **2026-11-25** — Amirhossein Alimohammadi, Kian Izadpanah, Bardiya Kariminia et al. — [SIA: Selective Image Analogy](http://arxiv.org/abs/2611.33894v1)
  <details><summary>📄 Abstract</summary>
  Image analogy transfers a demonstrated transformation from a before/after pair (A, A') to a new query image B. Existing methods assume all changes in (A, A') should be fully transferred, limiting flexibility when users want only a subset of the demonstrated edits. We introduce Selective Image Analogy (SIA), a new setting where a single demonstration pair encodes multiple edits, and the user selects at inference time which edits to apply to B. To support this, we curate a multi-edit analogy datas...
  </details>

- **2026-11-25** — Rikuto Hidaka, Tsung-Yuan Chen, Kento Kawaharazuka — [Learning a Whole-Body Pivot-Walking Gait for Heavy-Box Transport with a Humanoid](http://arxiv.org/abs/2611.33828v1)
  <details><summary>📄 Abstract</summary>
  Through pivot walking, humans can transport objects that are too heavy to lift. Previous humanoid studies have relied on planned sequences in which object manipulation and stepping are executed separately and the object is brought to rest between successive rotations. However, few studies have developed a single learned controller for humanoid pivot walking. In this paper, we propose a single reinforcement-learning policy that jointly coordinates stepping, balance control, and object manipulatio...
  </details>

- **2026-11-25** — Yixiong Chen — [QPAT: A Universal Quantum Machine Learning Framework for Quantum-Assisted Training and Classical Inference](http://arxiv.org/abs/2611.33806v1)
  <details><summary>📄 Abstract</summary>
  Deep learning models often struggle with sharp local optima and overfitting in limited-data regimes, and exhibit limited capacity for capturing high-order, complex probability distributions. Quantum Machine Learning (QML) models, by operating in exponentially large Hilbert spaces, can efficiently represent such distributions and provide favorable inductive biases for learning, offering a promising pathway to overcome these limitations. However, their practical deployment in the Noisy Intermediat...
  </details>

- **2026-11-25** — Zixuan Li, Kangyao Huang, Meng Xu et al. — [DuoWM:Integrating Dual 6-DoF Visual Flows into Action-Conditioned Drone World Model](http://arxiv.org/abs/2611.33779v1)
  <details><summary>📄 Abstract</summary>
  Action-conditioned video world models generate future observations from an initial frame and a camera trajectory, but often fail to align camera commands with visual dynamics or represent full 6-DoF scene transformations. We present DuoWM, a first-person drone video world model with two complementary visual conditions. Action flow projects future camera positions and orientations into each target frame, while Object flow forward-warps the initial observation and overlays local 6-DoF transformati...
  </details>

- **2026-11-25** — Junsu Kim, Seungryul Baek — [Teaching Students to Stand on Their Own: Distilling Vision Foundation Models for Fine-Grained Few-Shot Class-Incremental Learning](http://arxiv.org/abs/2611.33749v1)
  <details><summary>📄 Abstract</summary>
  Fine-grained few-shot class-incremental learning (FG-FSCIL) aims to incrementally learn visually similar new classes from limited images without catastrophic forgetting. Prior work typically learns strong representations on base classes or leverages vision foundation models (VFMs) directly as backbones or via knowledge distillation. However, VFM backbones incur high computational costs and do not guarantee fine-grained recognition. Although knowledge distillation reduces inference cost, our prel...
  </details>

- **2026-11-25** — Tanvir Hossain, Sudipta Paria, Aidan Gleason Myers et al. — [REFORGE: LLM-Assisted RTL Bug Repair with Structured Context and Verification Feedback](http://arxiv.org/abs/2611.33748v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can write and repair RTL, but successful compilation or testbench execution does not establish defect removal, behavioral preservation, security, or implementation feasibility. Existing LLM-based RTL repair methods often report a single repair rate without retaining separate evidence for these properties, limiting reproducible comparison and integration into hardware design flows. We present REFORGE, which, to our knowledge, is the first LLM-assisted RTL repair frame...
  </details>

- **2026-11-25** — Can Wang, Shi Qiu, Fanfan Lin — [PowerFix: Physics-Guided Iterative Repair for LLM-Assisted Power Converter Design](http://arxiv.org/abs/2611.33712v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents are increasingly being explored for automated engineering design. However, repairing power-converter designs that fail engineering validation remains challenging: the system must identify physical causes, locate responsible design variables, and resolve violations without compromising other constraints. We introduce PowerFix, a physics-guided iterative repair framework that converts validation failures into structured diagnoses and executable patches while prese...
  </details>

- **2026-11-25** — Lebin Zhou, Zhenghao Chen, Nam Ling et al. — [LLMVC: Large Language Model-Guided Generative Video Compression](http://arxiv.org/abs/2611.33580v1)
  <details><summary>📄 Abstract</summary>
  Recent generative video methods achieve strong perceptual compression by encoding videos into compact latent representations and reconstructing them with powerful generative decoders. However, visual encoders must compress both high-level semantics and dense visual details into a unified latent space, which complicates entropy coding and decoding and may cause semantic drift under aggressive compression. In this work, we propose Large Language Model-Guided Video Compression (LLMVC), which levera...
  </details>

- **2026-11-25** — Yujia Zeng, Yuxin Chen, Yuzhen Song et al. — [FineDex: Bridging Fine-Grained Human-Object Interaction Generation to Dexterous Humanoid Manipulation](http://arxiv.org/abs/2611.34884v1)
  <details><summary>📄 Abstract</summary>
  Dexterity is, at its core, finger-level control, yet existing dexterous manipulation and human-object interaction (HOI) generation methods rarely let one specify how an interaction is performed: five-fingered hands are often reduced to grippers, or finger usage is copied from individual human demonstrations. We present FineDex, a framework that makes finger-level intent both expressible and executable. FineDex learns coordinated human body, hand, and object motions that follow fine-grained instr...
  </details>

- **2026-11-25** — Jose Alfredo de Leon — [State convertibility in quantum-state texture from a general form of free operations](http://arxiv.org/abs/2611.34865v1)
  <details><summary>📄 Abstract</summary>
  State convertibility specifies which transformations between states a quantum resource theory allows. In quantum-state texture, deterministic conversion criteria are known for qubits and pure sources in arbitrary dimension, but a general criterion for mixed states in higher dimensions is missing. We derive this exact criterion from a complete characterization of free operations in arbitrary finite dimension. Because the unique free state is pure, every free operation splits into a quantum filter...
  </details>

- **2026-11-25** — Tomás Lejarraga, Dirk U. Wulff, Ralph Hertwig — [Proverbs As A Window On Collective Prescriptions](http://arxiv.org/abs/2611.34832v1)
  <details><summary>📄 Abstract</summary>
  Proverbs, as repositories of traditional wisdom, have informed human reasoning for millennia. Yet the collective prescriptions they encode have remained largely unquantified. We introduce a computational framework to analyze nearly 50,000 English-language proverbs. Using large language models, validated against human judgments, we map the topical landscape of proverbs, assess their prescriptive power, and quantify their recommendations on key dimensions of human judgment and behavior. We find th...
  </details>

- **2026-11-25** — Yuxiang Lai, Jike Zhong, Yu-Jhe Li et al. — [Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents](http://arxiv.org/abs/2611.34778v1)
  <details><summary>📄 Abstract</summary>
  Recent vision-language models (VLMs) can act as robot-use agents that understand diverse scenes and control robots through policy code and tools. However, they predict 3D gripper poses poorly even with extended reasoning, struggling with precise manipulation. Vision-language-action (VLA) and world-action (WAM) models are the opposite: they execute fast, smooth control on trained tasks, yet fail under domain shifts or when tasks require long-horizon memory and reasoning. Agentic robots therefore ...
  </details>

- **2026-11-25** — Xiang Li, Hongyu Zhou, Ya-Li Li et al. — [SOLVE: Sparse, Ordered Keyposes Make LLM Agents Versatile and Efficient Robot Manipulator](http://arxiv.org/abs/2611.34750v1)
  <details><summary>📄 Abstract</summary>
  LLM agents have made remarkable progress in robot manipulation, yet they suffer from expensive inference, dense step-by-step control, and tool bottlenecks. We introduce SOLVE, a training-free, versatile and efficient agent policy: a multimodal LLM agent writes a sparse, ordered sequence of 6-DoF end-effector keyposes per call, observes the result, and writes the next, while a motion planner interpolates between them. The agent decides the number and spacing of keyposes for both fast long-range m...
  </details>

- **2026-11-25** — Chengzhi Zhao, Juelin Li, Zhennan Wang et al. — [Motion Beyond Pixels: Learning Future Visual Representations for Object-Centric Dynamics](http://arxiv.org/abs/2611.34644v1)
  <details><summary>📄 Abstract</summary>
  Many embodied world models predict future states in latent spaces optimized for RGB reconstruction, which do not explicitly prioritize object-level semantics and geometry relevant to motion generation. We present MotionRep, a visual representation world model that jointly generates future DINO representations and 3D object flow, coupling semantic and geometric information with object-centric dynamics. To make high-dimensional DINO features amenable to generative modeling, we introduce DINO-VAE, ...
  </details>

- **2026-11-25** — Thanapong Intharah, Pharamut Makjaroen, Kanvara Thawarorit et al. — [SMOTE 25 Years of Magic: What Has Been Done, What the Evidence Shows, and Whom It Reached](http://arxiv.org/abs/2611.34511v1)
  <details><summary>📄 Abstract</summary>
  Background. SMOTE was published in this journal in 2002 and reviewed here at its fifteenth anniversary in 2018. At twenty-five it is cited by more than 34,000 indexed works, half of them outside computer science. Objectives. To establish what the methods built on SMOTE change, how strong the evidence for them is, and whom the technique has reached. Methods. We audited a curated corpus of 76 papers, 37 of which propose a SMOTE-family generator, and tested its coverage with a systematic search of ...
  </details>

- **2026-11-25** — Felix Tristram, Benjamin D. Killeen, Nassir Navab — [Can Visual World Models See Force?](http://arxiv.org/abs/2611.34422v1)
  <details><summary>📄 Abstract</summary>
  World models and vision-language-action policy models are increasingly proposed as foundations for robot manipulation. They predict how scenes evolve and which actions to take, yet successful manipulation depends not solely on following observable trajectories but also on the hidden variable of interaction force. Neurophysiology has shown that humans possess a visual prior for this hidden variable, motivating us to ask the question: Do the representations of visual foundation models also capture...
  </details>

- **2026-11-25** — Shreshth Rai, Rishii Kumar Singh, Aksh Aggarwal — [Single-Database Rewards Are Hackable: Counterfactual Execution for Trustworthy Text-to-SQL RL](http://arxiv.org/abs/2611.34363v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) for text-to-SQL agents pays a query when its result matches the reference on one database. However, a wrong query can match by luck when the data lack the rows that expose its bug. We study a counterfactual-database (CF) reward that also runs the final query on a few hidden, code-generated copies of the database and pays only if all results match (strict form) or by the share matched (mean form). On 1,302 synthetic audit questions, the strict form lowers the share of ...
  </details>

- **2026-11-25** — Sergei Kurchev, Iaroslav Kolomiets, Filipp Maksimov et al. — [DataForgeVLA: Fully Synthetic Manipulation Demonstrations for Vision-Language-Action Training](http://arxiv.org/abs/2611.34287v1)
  <details><summary>📄 Abstract</summary>
  We present a dataset of 340 fully synthetic manipulation demonstrations generated from real seed data for Vision-Language-Action (VLA) training. The corpus contains 32,340 frames with synchronized RGB and actions across eight object categories, represented as LeRobot v2.1 episodes with H.264 video, per-frame robot states and pose-valued action labels, language task annotations, summary statistics and quality decisions. Each synthetic demonstration is produced without additional teleoperation: a ...
  </details>

- **2026-11-25** — Gen Li, Fan Luo, Mengjun Lin et al. — [Loop4D: Embodied World Modeling with 4D VAEs and Looped Diffusion Transformers](http://arxiv.org/abs/2611.34199v1)
  <details><summary>📄 Abstract</summary>
  Predicting the outcomes of robotic manipulation requires modeling both visual appearance and evolving 3D geometry. This poses two challenges: video compression can obscure fine-grained robot motion, while jointly predicting RGB and geometry demands sufficient generative capacity. We introduce Loop4D, a framework that addresses these challenges through motion-preserving 4D representations and recurrent generative refinement. Our 4D VAE encodes RGB and pointmap sequences into compact spatiotempora...
  </details>

- **2026-11-25** — Zeyang Guan, Qihao Zhao, Rui Gong et al. — [SEEK: Self-Evolution through Execution Knowledge for Agentic Robot Manipulation](http://arxiv.org/abs/2611.33915v1)
  <details><summary>📄 Abstract</summary>
  General-purpose multimodal foundation models enable robots to adapt during deployment from observations and execution feedback, without task-specific demonstrations or training. However, the robot retains what it learns only in the model's working context. Once the task ends, it loses this execution knowledge, such as how to carry a bowl between two grippers. On the next attempt at the task, the robot may take just as long and repeat the same mistakes. To avoid this repetition, robots must retai...
  </details>

- **2026-11-25** — Xian Cui, Gan Yang, Dongqi Han et al. — [Tells of a Lying Machine: Analyzing LLM-Generated Strategic Dialogue in Chinese Werewolf](http://arxiv.org/abs/2611.33747v1)
  <details><summary>📄 Abstract</summary>
  Social-deduction games give models opposing objectives, but they also give roles different information and speaking obligations. We analyze 5,404 public utterances from 150 Chinese Werewolf games played by 12 models, comparing ordinary wolves with ordinary villagers so that special roles are excluded. Private knowledge and goals still differ, and no utterance is verified as true or false. After model and length adjustment, wolf utterances score higher on both certainty and uncertainty (coefficie...
  </details>

- **2026-11-25** — Wongyun Yu, Honggeun Kim, Donguk Lee et al. — [DexEngine: Scaling Human Demonstrations into Physically Executable Whole-Robot Data](http://arxiv.org/abs/2611.33579v1)
  <details><summary>📄 Abstract</summary>
  A growing body of recent work addresses the retargeting of human hand-object demonstrations to robotic hands. To train whole-robot policies, however, the retargeted motions must be kinematically feasible and physically executable, and be produced efficiently at scale. We present DexEngine, a simulation pipeline that turns human manipulation data into train-ready, physically executable arm-hand trajectories. DexEngine first places each clip's hand-object motion where the arms can reach it, finds ...
  </details>

- **2026-11-25** — Yipengjing Sun, Chenyang Wang, Boyao Zhou et al. — [LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](http://arxiv.org/abs/2611.34940v1)
  <details><summary>📄 Abstract</summary>
  We present LuxAvatar, a feed-forward framework for real-time head avatar animation and relighting from a single portrait. To achieve both 3D controllability and complex facial light transport, we factorize avatar synthesis into an animatable 3D intrinsic Gaussian proxy and a causal autoregressive neural shader. This proxy disentangles canonical geometry and reflectance attributes, rapidly rasterizing deformed Gaussians into view- and motion-consistent PBR buffers. Conditioned on these buffers, o...
  </details>

- **2026-11-25** — Yihang Lu, Denica Kjorvezir, Ana Gjorgjevikj et al. — [Routeability Before Routing: Routeability Audit Protocol (RAP) and RouteabilityBench for Audited LLM Model Selection](http://arxiv.org/abs/2611.34825v1)
  <details><summary>📄 Abstract</summary>
  LLM routing aims to choose, for each prompt, which model in a portfolio is most likely to answer correctly. This only makes sense when the benchmark contains enough prompt-specific variation for different models to be best on different inputs. On coarse-scored LLM benchmarks, however, many models often tie for the best score, and the single best model may already leave little room for improvement. We therefore propose a routeability-first audit, instantiated as RAP and RouteabilityBench, a runna...
  </details>

- **2026-11-25** — Yichang Luo, Hourun Zhu, Shixiong Liu et al. — [Seeing the Right Context: Grounded On-Policy Distillation for Remote Sensing](http://arxiv.org/abs/2611.34700v1)
  <details><summary>📄 Abstract</summary>
  Remote sensing scene understanding requires multimodal large language models (MLLMs) to interpret queried targets in relation to nearby objects and surrounding structures, which serve as spatial references or define the scope of an answer. However, standard answers and bounding boxes often leave these contextual relationships implicit. Thus, we construct GeoContext-5K to make them explicit in 5,394 training pairs for visual question answering (VQA), with spatial cues, visual facts, and supportin...
  </details>

- **2026-11-25** — Kyungmin Min, Soyeon Kim, Junseok Kim et al. — [Find the Clue, Not the Scene: Rethinking Reasoning for Entity Recognition in Vision-Language Models](http://arxiv.org/abs/2611.34681v1)
  <details><summary>📄 Abstract</summary>
  Answering a knowledge-based visual question requires first recognizing the entity in the image and then recalling knowledge about it. Thinking vision-language models (VLMs) reason for thousands of tokens before answering, yet it remains underexplored how well such thinking VLMs perform each of these two steps. We therefore analyze thinking VLMs on this task and make two key observations. (1) Recognition is the bottleneck, since 76.3% of errors across four models on ViQuAE stem from misrecognizin...
  </details>

- **2026-11-25** — Mingchao Zhang, Miduo Cui, Kangze He et al. — [Do We Still Need Reinforcement Learning When We Can Read the World Model?](http://arxiv.org/abs/2611.34656v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning has achieved remarkable success in sequential decision-making, but learning effective policies often requires substantial interaction experience. Model-based reinforcement learning alleviates this dependence by leveraging world models, which are typically used to support planning or policy optimization. In this paper, we investigate an alternative paradigm in which autonomous LLM-based coding agents directly synthesize control policies by reasoning over readable world mode...
  </details>

- **2026-11-25** — Zikai Zhang, Hubert P. Shum, Toby Breckon — [Commit2Drive: Perception-Grounded Language Decisions as Commitments for Trajectory Planning in Vision-Language-Action Driving Models](http://arxiv.org/abs/2611.34614v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models introduce language reasoning into end-to-end autonomous driving. They output a language decision together with a trajectory, which makes the planner more interpretable. However, in existing methods the language decision is either an independent output or an index that selects among similar candidate trajectories, and its annotations are not verified against the trajectory. As a result, the language decision and the trajectory are often inconsistent in closed-l...
  </details>

- **2026-11-25** — Shuai Yuan, Yuwei Gui, Mingshuang Luo et al. — [AGLR: Attribute-Guided Latent Refinement for Fine-Grained Humanoid Motion Generation and Editing](http://arxiv.org/abs/2611.34519v1)
  <details><summary>📄 Abstract</summary>
  Humanoid motion generation must accommodate evolving task requirements, where localized adjustments should satisfy new geometric constraints without disrupting desired motion details. However, language-based control lacks geometric precision, while joint-level constraints require explicit spatial targets. Local geometric constraints are also underdetermined, complicating target satisfaction and source preservation. We present AGLR (Attribute-Guided Latent Refinement), a unified framework for fin...
  </details>

- **2026-11-25** — Adhemar de Senneville, Xavier Bou, Jérémy Anger et al. — [Decoder-as-a-Probe: Verbalizing and Steering Visual Representations in LVLMs](http://arxiv.org/abs/2611.34515v1)
  <details><summary>📄 Abstract</summary>
  It is commonly accepted that high-level concepts are represented linearly in the representation space of large neural networks. For Large Vision Language Models (LVLMs), finding those interpretable directions in visual representations is important for interpretability. To find them, the classical approach is to train a linear classifier on the representations, but it needs a large amount of labels and only recovers what can be read from the representations, not what the model actually uses. In t...
  </details>

- **2026-11-25** — Eugene Lim, Nicholas Teh — [Computing Feasible EF1 Allocations under Generalized Assignment Constraints](http://arxiv.org/abs/2611.34488v1)
  <details><summary>📄 Abstract</summary>
  We study the fair allocation of indivisible goods under generalized assignment constraints, where each agent's bundle must fit within her budget, the sizes of goods may differ across agents, and unallocated goods go to a charity. A natural fairness notion here is feasible envy-freeness up to one good (FEF1), which requires an agent's envy towards any feasible subset of another bundle to disappear after some good is removed from this subset. While FEF1 allocations always exist, they could previou...
  </details>

- **2026-11-25** — Zeeshan Ali, Md Rayyan, Anshuman Chakravorty et al. — [Plausible Is Not Proven: Testing Failure Explanations in Monocular Depth Estimation](http://arxiv.org/abs/2611.34393v1)
  <details><summary>📄 Abstract</summary>
  Failure analyses of monocular depth models often name a cause for each error, such as an occluding boundary, a thin object or a reflective surface, but such labels are rarely tested. We present the Vision Error Observatory (VEO), an audit that finds regions failing the $δ_1$ criterion on sensor-measured pixels, labels each with a likely cause or abstains, and then subjects the labels to four tests: agreement with object annotations on data the label model never saw, agreement with blinded human ...
  </details>

- **2026-11-25** — Kiana Farhadyar, Yannick Vogt, Philipp Laur et al. — [EXPOSURE: Explaining Sources of Uncertainty in Reinforcement Learning](http://arxiv.org/abs/2611.34248v1)
  <details><summary>📄 Abstract</summary>
  Shapley values in reinforcement learning are used to explain which observation features drive an agent's behavior and expected return, but not its certainty. Explaining certainty requires understanding how observation features influence different sources of return uncertainty, and Shapley values need the agent's prediction for every subset of visible features. We propose EXPOSURE, which uses one mask-aware belief network for both action selection and Shapley explanations. It explains the varianc...
  </details>

- **2026-11-25** — Alex López-Cifuentes, Laura Martínez-Ferrer, Juan Ignacio Bravo Pérez-Villar — [Analemma $\infty$: A Temporal Benchmark for Geospatial Foundation Models](http://arxiv.org/abs/2611.34240v1)
  <details><summary>📄 Abstract</summary>
  Satellite time series capture how land surfaces change over time. Pixel-wise temporal foundation models read a year of satellite observations per pixel, yet public benchmarks lack a temporal axis or subsample it to a few dates. We introduce Analemma, a temporal benchmark of six datasets that carry every 10 and 20 m Sentinel-2 band and a time series spanning a growing season, completed where their releases omit geometry, dates, or cloud masks. One frozen-encoder protocol evaluates all models acro...
  </details>

- **2026-11-25** — Luoxi Zhang, Tianyi Tan, Jiawei Liu et al. — [Lost in the Grid: Where Multimodal LLMs Fail Between Seeing and Planning](http://arxiv.org/abs/2611.34152v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) excel at static visual understanding and are increasingly applied to spatial planning, where a model interprets a visual layout and outputs an action sequence to reach a goal. Grid games are a common testbed for this ability because their rules are explicit and a solver can verify every move. Yet existing benchmarks mostly report end-to-end success rates, which hide whether a failure stems from visual perception, rule application, or multi-step planning. ...
  </details>

- **2026-11-25** — Katsuya Ogata, Kazuya Nishimura, Yuta Nakashima — [What Makes a Gavagai? Learning Visual Concepts from One Positive and Few Negatives](http://arxiv.org/abs/2611.34105v1)
  <details><summary>📄 Abstract</summary>
  Humans can recognize novel concepts from only a few observations by identifying defining visual attributes and eliminating alternative interpretations. However, a single observation is consistent with multiple possible concepts, and accurate visual perception alone is insufficient to determine the intended interpretation. Negative evidence can reduce this ambiguity by eliminating competing hypotheses. Inspired by Quine's gavagai problem, we introduce the Gavagai Benchmark to evaluate whether vis...
  </details>

- **2026-11-25** — Haechan Shin, Hoonki Lee, Jungwoon Kang et al. — [The Reference Matters: Displacement Probing for Weight-Space Learning](http://arxiv.org/abs/2611.33998v1)
  <details><summary>📄 Abstract</summary>
  Weight-space learning predicts a model's attributes directly from its parameters, and probing-based methods do so efficiently by reading a model's responses to learned probes. Prior work shows that probing succeeds within a Model Tree -- models fine-tuned from a shared pretrained origin -- but not why. We trace this to the shared origin itself: since a tree's leaves start from the same weights, what distinguishes them is their displacement from that origin. This motivates probing the displacemen...
  </details>

- **2026-11-25** — Mingyuan Li, Tong Jia, Ziyuan Yang et al. — [EGSE: Evidence-Grounded Skill Evolution for Medical Reasoning Agents](http://arxiv.org/abs/2611.33909v1)
  <details><summary>📄 Abstract</summary>
  Medical reasoning agents combine foundation models with specialized tools to interpret medical images, yet reusing their historical experience remains challenging. A correct final answer can conceal flawed reasoning or tool use, synthesized advice may lack source support, and superficially similar cases may require different diagnostic procedures. In this paper, we propose EGSE, an evidence-grounded skill evolution framework that distills historical dialogues from similar cases into reusable con...
  </details>

- **2026-11-25** — Zike Luo, Hao Li, Mengxiao Wang et al. — [Structured Noise Diffusion for Echocardiography Haze Removal](http://arxiv.org/abs/2611.33860v1)
  <details><summary>📄 Abstract</summary>
  Echocardiographic images are frequently degraded by spatially structured haze artifacts that obscure anatomical boundaries and hinder clinical analysis. Conventional diffusion models typically employ pixel-independent Gaussian noise, limiting their ability to represent localized ultrasound haze. In this study, we propose a structure-informed diffusion framework that explicitly models ultrasound haze as an accumulation of localized Gaussian components constrained by the ultrasound fan geometry. T...
  </details>

- **2026-11-25** — Messi H. J. Lee — [Language models call themselves AI but do not favor AI over people](http://arxiv.org/abs/2611.33851v1)
  <details><summary>📄 Abstract</summary>
  Many fear that AI systems will side with one another against people. Social identity theory, which explains why people favor their own group, offers one way to examine this fear. Seen through this theory, AI would side with AI only if it treated AI as its group and favored AI over people. In three experiments, 24 language models favored a group they were assigned to, even a team of AI agents. With no group assigned, they gave a person more money and credit than an AI agent. Prompts that made the...
  </details>

- **2026-11-25** — Hengyi Cai, Yuqi Tang, Zichang Li et al. — [ChemDeduce: Benchmarking LLMs for Unknown Chemical Identification through Interactive Simulated Experiments](http://arxiv.org/abs/2611.33848v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have shown strong performance in chemical knowledge and reasoning, yet it remains unclear whether they can solve problems whose answers must be discovered through experimentation. We investigate this question through Unknown Chemical Identification, where a model must actively design experiments, interpret observations, update hypotheses, and ultimately identify a hidden substance. We introduce ChemDeduce, an interactive evaluation framework for assessing LLMs throug...
  </details>

- **2026-11-25** — Yixuan Duan, Kexin Geng, Hanwen Xu et al. — [Can Its Own Misses Teach an MLLM to Find Small Brain Metastases?](http://arxiv.org/abs/2611.33836v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) are becoming general readers of medical images, yet they remain weak at locating small abnormalities. Brain metastases expose this gap: at 384 px a 0.1 mL lesion covers less than a quarter of one visual token, and at one false positive per scan frontier MLLMs find fewer than 30% of lesions of 0.1-1 mL. Fine-tuning on one dataset helps but transfers poorly, and improving it further is slow trial and error steered by a single score. We introduce LANTERN (Le...
  </details>

- **2026-11-25** — Afifah Kashif, Malak Sadek, Jin Huang et al. — [Refusal Is Not Scored: A Coverage Limit in Content-Based Bias Evaluation](http://arxiv.org/abs/2611.33690v1)
  <details><summary>📄 Abstract</summary>
  Bias audits of conversational models often discard refusals (responses such as "I can't assist with that request") before scoring, a filtering step which is rarely examined as a measurement decision even though it determines which responses an audit is capable of evaluating. This work examines what the step removes, applying seven bias-evaluation instruments spanning both deployed paradigms, three dictionary-based and four LLM-as-judge, to two intersectional datasets of 360 generated responses e...
  </details>

- **2026-11-25** — Yuxuan Sun, Yuanjian Xu, Jianing Hao et al. — [Rethinking Knowledge Distillation for Diffusion Language Models](http://arxiv.org/abs/2611.33670v1)
  <details><summary>📄 Abstract</summary>
  Knowledge distillation has recently proven highly effective for improving autoregressive models, but its applicability to DLMs remains poorly understood. We present the first systematic study of KD for DLMs and uncover two non-intuitive failures of classical forward-KL (FKL) distillation: (i) student perplexity does not improve monotonically with more teacher-generated data, and (ii) on the same teacher-generated corpus, FKL distillation underperforms simply training the student with the origina...
  </details>

- **2026-11-25** — Shen Chen, Lei Li, Jiajun Sun et al. — [Controllable CAD Generation and Interactive Editing of Fluid Rotors](http://arxiv.org/abs/2611.33617v1)
  <details><summary>📄 Abstract</summary>
  Computer-aided design (CAD) provides the geometric foundation for rotors in fluid rotating machinery. However, creating models for different rotors requires different modeling processes, making it difficult to control geometry through design intent and reuse existing models. We introduce VaneCraft, an agent-driven framework for rotor generation, inverse recovery, and editing through a unified analytical representation. The agent interprets design requests and invokes geometric modeling operation...
  </details>

- **2026-11-25** — Gerard McCaul — [The Phases of Hierarchy](http://arxiv.org/abs/2611.33566v1)
  <details><summary>📄 Abstract</summary>
  We develop a dynamical phase theory of hierarchy, in which depth decides whether a population of size $N$ that revises its own environment can correct it without overcorrecting. The statistics that let a large majority detect a small bias - the basis of the Condorcet jury theorem - also make its response grow as $\sqrt{N}$. Fed back into the environment it is judging, this sharpening destabilises the matched state through a flip bifurcation at a critical loop gain, which we obtain analytically f...
  </details>

- **2026-11-24** — Constanza Gacitúa Fuentes, Marcos Kiwi, Matías Pavez-Signé — [Graphon hitting times: connectivity and minimum degree](http://arxiv.org/abs/2611.33540v1)
  <details><summary>📄 Abstract</summary>
  A classical result in random graphs states that the Erdős--Rényi random graph process becomes connected at exactly the moment its last isolated vertex disappears. The main goal of this paper is to establish a graphon analogue of this result. Let $G(n,W)$ be the inhomogeneous random graph sampled from a graphon $W$, and reveal its edges one by one in a uniformly random order. We prove that if $W$ is connected and the lower tail of its degree distribution satisfies $g_W(t)/t\to 0$ as $t\to 0$, whi...
  </details>

- **2026-11-24** — Maham Tanveer, Hao Zhang — [CoSMo: A Compact Spectral Space of Body Motion in Video](http://arxiv.org/abs/2611.33296v1)
  <details><summary>📄 Abstract</summary>
  We introduce CoSMo, a compact spectral space of body motion in video, in which each motion is a single code that can be compared and edited without training, transferred to a new subject, interpolated, composed, scaled in intensity and detail, or sampled anew. Our encoder expresses how a clip's DINOv2 features change over time in a fixed temporal basis, the discrete cosine transform (DCT), and compresses this change into 384 numbers. Because each frequency band is the same cosine pattern in ever...
  </details>

- **2026-11-24** — Hanzhen Wang, Jiaming Xu, Guohao Dai — [LEGOSpec: A Composable and Efficient Framework for Speculative Draft Design and Training](http://arxiv.org/abs/2611.33004v2)
  <details><summary>📄 Abstract</summary>
  Speculative decoding accelerates large language model (LLM) generation using a lightweight draft. Existing methods evaluate complete recipes under different training configurations, leaving component effects, interactions, and composition benefits unclear. Therefore, we present LEGOSpec, a composable framework for speculative draft design and training. LEGOSpec decomposes draft models into Context, Backbone, Proposal, and Objective components that share a unified training infrastructure. Using L...
  </details>

- **2026-11-24** — Alexandros Theocharous, Holger Caesar, Ziqi Zhang — [CriticalScenes: Scalable Photorealistic Critical-Scenario Generation for Closed-Loop Driving Adaptation](http://arxiv.org/abs/2611.33255v1)
  <details><summary>📄 Abstract</summary>
  Safety-critical interactions are rare in recorded driving data, leaving end-to-end driving planners with limited exposure to evasive behaviour during training. This lack of critical supervision can lead to unsafe behaviour and, in rare instances, collisions. To address this gap, we introduce CriticalScenes, a reconstruction-based framework that transforms ordinary recorded driving scenes into photorealistic safety-critical interactions with corresponding collision-avoidance supervision. Across 5...
  </details>

- **2026-11-24** — Divya Joshi, Ruize Yang, Colleen Peyton et al. — [Biomechanically Grounded Prediction of Selective Motor Control and Clinical Outcomes from Infant Video](http://arxiv.org/abs/2611.32890v2)
  <details><summary>📄 Abstract</summary>
  Early identification of cerebral palsy (CP) relies on observational assessments of spontaneous infant movement, such as the General Movement Assessment (GMA) and the Baby Observational Selective Control AppRaisal (BabyOSCAR), which require trained raters and substantial scoring time. Existing automated approaches derive hand-engineered features from two-dimensional keypoints, which describe image-plane motion rather than the three-dimensional behavior of individual joints. We present Baby Biomec...
  </details>

- **2026-11-24** — Sichen Wu, Qian Sun, Mengfan Liu et al. — [DiffGR00T: Execution-Aware Differentiable Training for Humanoid Whole-Body Vision-Language-Action Models](http://arxiv.org/abs/2611.32665v2)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models have achieved strong results in arm-centric manipulation, yet humanoid whole-body control (WBC) requires dynamic balance and tightly coupled full-body coordination. Existing hierarchical humanoid VLAs typically decouple motion generation from physical execution, leaving tracking and balance errors unable to directly optimize the VLA generator. We propose DiffGR00T, an end-to-end differentiable training framework that couples GR00T N1.7 with SONIC, a pretrained...
  </details>

- **2026-11-24** — Shubhajyoti Das, Pritam Bikram, Arindam Biswas et al. — [Resource-Efficient Multimodal Fusion for Early Rice Blast Forecasting in Sustainable Agriculture](http://arxiv.org/abs/2611.33237v1)
  <details><summary>📄 Abstract</summary>
  Resource-efficient artificial intelligence has become increasingly important for sustainable agriculture, where timely disease forecasting must be achieved under computational and energy constraints. Early estimation of rice blast can enhance food security by optimizing crop management practices while reducing excessive pesticide use. However, existing frameworks often suffer from high computational overhead and limited capability to model the complex spectral-temporal dependencies present in he...
  </details>

- **2026-11-24** — Qineng Wang, Jianwen Lyu, Pingyue Zhang et al. — [RoboARC: Physical Puzzles for Robotic Manipulation under Spatial Constraints](http://arxiv.org/abs/2611.33390v1)
  <details><summary>📄 Abstract</summary>
  Many hard manipulation tasks come down to a spatial constraint that only a few motions satisfy, such as passing a part through a gap barely wider than itself or separating two interlocked parts. These motions depend on the exact geometry of each scene, so demonstrations and skills recorded elsewhere rarely transfer. We therefore ask: when manipulation hinges on spatial constraints, can robots reason out the right motions? We introduce RoboARC, a benchmark of 90 tasks in six constraint types over...
  </details>

- **2026-11-24** — Burcu Kilic, David Drexel, Emre Ugur et al. — [Effect-Driven Skill Abstractions for Offline Reinforcement Learning](http://arxiv.org/abs/2611.33229v1)
  <details><summary>📄 Abstract</summary>
  We seek to learn discrete skill abstractions to facilitate long-horizon, goal-conditioned reinforcement-learning (RL) tasks. Recent approaches have shown success by quantizing actions via clustering or reconstruction. However, these objectives lead to skills that are not directly related to what the current state affords or what the goal requires. Instead, we argue that goal-directed skills should be driven by \emph{how they affect the state} of the agent. To realize this, we introduce a novel q...
  </details>

- **2026-11-24** — Zheng Sun, Zhuo Li, Zhihao Li et al. — [RESET: One Demonstration, One Verified World, Self-Improved Skills Across Embodiments](http://arxiv.org/abs/2611.31894v2)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) coding agents can iteratively self-improve robot manipulation skills in simulation benchmarks, yet real-world tasks provide neither ground-truth success scorers nor resettable practice environments. Our key observation is that a single real demonstration simultaneously specifies scene geometry, defines the terminal success criterion, and serves as a physical reference trajectory for verifying world fidelity---all decoupled from the source robot's kinematics. We present...
  </details>

- **2026-11-24** — Ahmed Alajrami, Ondrej Bohdal, Seokwoo Song et al. — [LogToPersona: New Benchmark and Efficient Persona Prediction through Semantic Log Filtering](http://arxiv.org/abs/2611.33510v1)
  <details><summary>📄 Abstract</summary>
  Detailed knowledge of a user's persona is valuable for personalizing generative AI models and agents, yet such details are difficult to obtain and change over time. We address the task of inferring persona attributes from a single day of mobile activity logs. No suitable publicly available benchmark exists for this task, so we introduce a synthetic benchmark of 1,600 persona-log pairs. We target on-device inference so that raw logs never leave the phone, which makes memory rather than speed the ...
  </details>

- **2026-11-24** — Masayuki Takayama, Shohei Shimizu — [Joint Estimation of Abilities and Item Parameters for Large Language Models Using Probability and Binary Responses: A Fractional-Response IRT Framework](http://arxiv.org/abs/2611.33493v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) evaluations provide two response types: probabilities assigned to correct answers and binary indicators of correctness. Restricting evaluation to one type narrows the range of available models or discards probability information. We propose a method to integrate both types through a common two-parameter logistic item response model and fractional-response quasi-maximum likelihood estimation. The framework includes binary-only models in common-scale evaluation without d...
  </details>

- **2026-11-24** — Ishita Chakraborty, Xingjian You, Shrabastee Banerjee — [AI-human hybrid conversations: Can AI Agents Improve Discourse Quality?](http://arxiv.org/abs/2611.33459v1)
  <details><summary>📄 Abstract</summary>
  Conversations are central to how people exchange information, share experiences, and develop collective understanding. Yet, across conversational settings, discussions often suffer from uneven participation, unanswered contributions, and a narrow range of perspectives. As generative AI agents increasingly participate alongside humans, hybrid human-AI conversations present a new opportunity to address these challenges. We investigate whether AI agents can serve as catalysts for human interaction,...
  </details>

- **2026-11-24** — Chun He — [The Information Content of News Embeddings](http://arxiv.org/abs/2611.33458v1)
  <details><summary>📄 Abstract</summary>
  Does the predictive success of news embeddings reflect a better measure of news surprises or other sources of return predictability in text? We decompose news embeddings by content into event-category, firm-identity, and idiosyncratic components, and by timing into historical levels and current deviations. At short horizons, event categories account for most of the predictive power of embedding forecasts, and simple forecasts based on historical average returns after news in each event category ...
  </details>

- **2026-11-24** — Mohamed El-Hadedy — [WADJET: Whole-Job Authorization and Dispatch for Job Execution Trust on FPGA System-on-Chip Accelerators](http://arxiv.org/abs/2611.33406v1)
  <details><summary>📄 Abstract</summary>
  On an FPGA system-on-chip, the software that submits work to an accelerator also decides what the accelerator does. It writes the registers one by one, and the hardware runs whatever it finds, so faulty or compromised software can change one address or resend a job. Existing protections decide who may reach an accelerator or keep its data safe. Deciding whether one job was approved and is still unused takes three things in one place: the only way to the accelerator, the whole job held back until...
  </details>

- **2026-11-24** — Jingtao Zhang, Zeming Liu, Haorui Gao — [GhostAPI-V: Evaluating Audited Diagnostics for Internal API Migration Repair](http://arxiv.org/abs/2611.33396v1)
  <details><summary>📄 Abstract</summary>
  API migrations require callers to adopt target-version usages while removing incompatible legacy usages. GhostAPI-V represents these obligations as human-audited temporal contracts and supplies candidate-specific repair diagnostics, with correctness assessed by independent behavioral tests. We evaluate 48 internal migrations from eight Python repositories using Claude Code and Codex, with two initial runs per agent and task. Five revision arms branch from the same 192 initial candidates, control...
  </details>

- **2026-11-24** — Kaiyang Li, Shaobo Han, Shihao Ji — [Change Partners at Every Layer: Balanced Random Regrouping for Model Merging](http://arxiv.org/abs/2611.33308v1)
  <details><summary>📄 Abstract</summary>
  Model merging combines fine-tuned experts into one model that serves many tasks without retraining, but merging many experts this way substantially reduces accuracy. Grouping offers a middle ground: at every layer or weight matrix, the $N$ experts are divided into $K<N$ groups, the experts in a group are merged into one shared module, and a task uses the module merged from its expert's group. Natural choices are to keep the same partners across layers or to group similar experts. Surprisingly, w...
  </details>

- **2026-11-24** — Maximus Adeola — [Focus On Facts: Stylistically Invariant and Factually Sensitive Text Embeddings](http://arxiv.org/abs/2611.33250v1)
  <details><summary>📄 Abstract</summary>
  Text embedding models can conflate surface-form similarity with factual identity. Given an altered near-copy with one corrupted fact and a differently worded fact-preserving rewrite, the base model prefers the altered near-copy. We test whether hard-negative contrastive supervision can reduce this surface-similarity shortcut. We construct FOF-Bench, an 83,263-triplet benchmark spanning five domains. Each anchor is paired with an LLM-generated, fact-preserving stylistic rewrite and a matched fact...
  </details>

- **2026-11-24** — Tejas Tovinkere Pattabhi — [Typical Angina, Reversed: A Long-Standing Documentation Error in the UCI Heart Disease Data](http://arxiv.org/abs/2611.33248v1)
  <details><summary>📄 Abstract</summary>
  The UCI Heart Disease data are a widely used machine-learning benchmark. We show that their chest-pain variable is stored in reverse of its documentation. At all four sites, the code documented as "asymptomatic" (4) marks patients with typical angina, and the code documented as "typical angina" (1) marks patients with almost none of the classical angina features (at Cleveland, no chest pain).   Two complementary checks establish this: (i) the chest-pain table and regression coefficients of the o...
  </details>

- **2026-11-24** — Lennart Schiweck, Cristóbal Curio — [MinPair: Measured Minimal Pairs for Fine-Grained Control in Text-to-Motion Generation](http://arxiv.org/abs/2611.32549v2)
  <details><summary>📄 Abstract</summary>
  Text-to-motion generation has made great progress in capturing what action to perform, yet it remains limited in controlling how that action is executed. For example, when only the height word of a kick request changes, none of the tested state-of-the-art methods reaches all three of knee, waist and head height. The other words of a caption usually imply an attribute such as height, so neither the training loss nor the standard metrics require a model to use the word that states it. A model has ...
  </details>

- **2026-11-24** — Jiayuan Du, Yebo Feng, Lin Zhang et al. — [Where Did My Tokens Go? Verifiable Token Billing for LLM Services](http://arxiv.org/abs/2611.31806v1)
  <details><summary>📄 Abstract</summary>
  Users of large language model (LLM) services receive token bills with limited evidence of which calls incurred their charges. In broker-mediated agent workflows, calls arise after authorization and billing evidence spans service domains. A bill can count one genuine receipt twice and omit another. Valid metering evidence can also be attributed to the wrong execution. We present \textsc{TokenProv}, which uses authenticated provider acceptances to establish settlement coverage and verify token cha...
  </details>

- **2026-11-24** — Hanzhen Wang, Jiaming Xu, Guohao Dai — [LEGOSpec: A Composable and Efficient Framework for Speculative Draft Design and Training](http://arxiv.org/abs/2611.33004v1)
  <details><summary>📄 Abstract</summary>
  Speculative decoding accelerates large language model (LLM) generation using a lightweight draft. Existing methods evaluate complete recipes under different training configurations, leaving component effects, interactions, and composition benefits unclear. Therefore, we present LEGOSpec, a composable framework for speculative draft design and training. LEGOSpec decomposes draft models into Context, Backbone, Proposal, and Objective components that share a unified training infrastructure. Using L...
  </details>

- **2026-11-24** — Nan Li, Shaofeng Liang, Shiyun Zhao et al. — [PAVE: Preference-Aligned Visual Egocentric Learning for the Blind and Low-Vision Users](http://arxiv.org/abs/2611.32996v1)
  <details><summary>📄 Abstract</summary>
  Egocentric video question answering enables blind and low-vision (BLV) users to query their immediate surroundings through natural language. However, existing benchmarks and models primarily optimize for semantic agreement with reference answers, reducing visual assistance to a purely factual matching task. In real-world scenarios, a factually correct response remains practically unhelpful if it lacks the spatial orientation, actionable detail, or conciseness required by the immediate task of th...
  </details>

- **2026-11-24** — Vincent Koc, Aditya Washikar, Rishab Naveen Venkataraman et al. — [ShellBench: What Matters More for AI Agents, Models, or Harness for Everyday Tasks](http://arxiv.org/abs/2611.32946v1)
  <details><summary>📄 Abstract</summary>
  The use of AI agents among the general public has been increasing exponentially throughout 2026, though it is often hard for users to determine which configuration is most effective for their personal use. To help provide clarity here we introduce ShellBench, 100 day-to-day tasks based on more than 10 million user requests, each set in a realistic workspace with messy files and competing data sources, and graded for both correctness and safety. We evaluate 12 models across 5 agent harnesses at 3...
  </details>

- **2026-11-24** — Divya Joshi, Ruize Yang, Colleen Peyton et al. — [Biomechanically Grounded Prediction of Selective Motor Control and Clinical Outcomes from Infant Video](http://arxiv.org/abs/2611.32890v1)
  <details><summary>📄 Abstract</summary>
  Early identification of cerebral palsy (CP) relies on observational assessments of spontaneous infant movement, such as the General Movement Assessment (GMA) and the Baby Observational Selective Control AppRaisal (BabyOSCAR), which require trained raters and substantial scoring time. Existing automated approaches derive hand-engineered features from two-dimensional keypoints, which describe image-plane motion rather than the three-dimensional behavior of individual joints. We present Baby Biomec...
  </details>

- **2026-11-24** — Siamak Ravanbakhsh, David Nitchi, Khang Ngo — [Scaling Laws of Ensemble Uncertainty in Language Models](http://arxiv.org/abs/2611.32801v1)
  <details><summary>📄 Abstract</summary>
  Many use cases for large language models (LLMs)---from AI safety to exploration and human interaction---can benefit from epistemic uncertainty estimates. We argue that existing Bayesian Deep Learning solutions, which are often restricted to a fixed model family, fail to capture the full epistemic uncertainty at practical LLM scales. This is because the error due to the bounded capacity of the model family remains invisible to disagreement among models supported by the prior. We relate this error...
  </details>

- **2026-11-24** — Lance Calvin Lim Gamboa, Yue Feng, Mark Lee — [Social Bias Neurons in Multilingual Language Models: A Mechanistic Interpretability Analysis](http://arxiv.org/abs/2611.32685v1)
  <details><summary>📄 Abstract</summary>
  Multilingual models exhibit social bias when processing inputs pertaining to societal stereotypes. We adapt emerging mechanistic interpretability methods to pinpoint and characterize model components that encode this bias. We conduct our analysis across three instruction-tuned models, four languages, and seven bias dimensions. Specifically, we leverage multilingual bias benchmarks in implementing two methods for identifying social bias neurons: activation probability entropy and integrated gap g...
  </details>

- **2026-11-24** — Sichen Wu, Qian Sun, Mengfan Liu et al. — [DiffGR00T: Execution-Aware Differentiable Training for Humanoid Whole-Body Vision-Language-Action Models](http://arxiv.org/abs/2611.32665v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models have achieved strong results in arm-centric manipulation, yet humanoid whole-body control (WBC) requires dynamic balance and tightly coupled full-body coordination. Existing hierarchical humanoid VLAs typically decouple motion generation from physical execution, leaving tracking and balance errors unable to directly optimize the VLA generator. We propose DiffGR00T, an end-to-end differentiable training framework that couples GR00T N1.7 with SONIC, a pretrained...
  </details>

- **2026-11-24** — Konrad Stolte, Toni Fetzer — [Generating Schema-Aligned Synthetic Dialogues and Measuring Their Diversity](http://arxiv.org/abs/2611.32631v1)
  <details><summary>📄 Abstract</summary>
  Training or evaluating a model that turns a conversation into a structured record requires paired data, meaning a transcript together with the exact record it should be converted into. Such pairs are expensive to annotate, and in sensitive domains they are also difficult to obtain at all. We therefore build them in the opposite order by sampling a schema-valid record first, then writing a dialogue from it, and optionally synthesizing speech from the dialogue, so the label exists before the text ...
  </details>

- **2026-11-24** — Mickaël D. Chekroun, Ilan Koren, Honghu Liu — [Emergent cloud patterns from stochastic jump models of parcel microphysics](http://arxiv.org/abs/2611.32596v1)
  <details><summary>📄 Abstract</summary>
  Warm clouds organize into bands, cells, and intricate wave networks, yet the dynamical mechanisms connecting these forms remain difficult to isolate. To bridge unresolved parcel microphysics and cloud organization, we formulate a spatial jump-process model of cloud-water and rain-water anomalies in an activated regime and analyze its mean-field closure. Eliminating fast supersaturation adjustment from droplet growth and vapor transport supplies a screened environmental kernel, which we couple to...
  </details>

- **2026-11-24** — Lennart Schiweck, Alaa Saleh, Cristóbal Curio — [SetCon: Setup-Conditioned IMU-Language Learning from 3D Human Motion](http://arxiv.org/abs/2611.32548v1)
  <details><summary>📄 Abstract</summary>
  Aligning inertial measurement unit (IMU) signals with text enables zero-shot activity recognition across wearable devices. A worn device's signal depends on its setup, the combination of body site and mounting. Leading IMU-language models make their encoders invariant to the mounting, which also discards the device's orientation relative to the body, such as the direction of gravity that separates sitting, standing and lying. We introduce SetCon, which replaces full invariance with selective inv...
  </details>

- **2026-11-24** — Kunjie Lin, Haitao Zhang, Bosheng Chen et al. — [Towards a Multimodal Aesthetic Agent for Photographic Reference Grading](http://arxiv.org/abs/2611.32299v1)
  <details><summary>📄 Abstract</summary>
  Reference-guided photographic color grading helps users realize their aesthetic intent by selectively drawing on the color and tonal characteristics of a reference photograph. Doing so requires understanding which characteristics users wish to adopt and translating these preferences into controllable edits. However, image-only reference methods align overall appearance without instruction-grounded selection, while pixel-space generative editors typically produce flattened images without editable...
  </details>

- **2026-11-24** — Shin'ya Yamaguchi, Kosuke Nishida — [Relational Bottleneck Models](http://arxiv.org/abs/2611.32227v1)
  <details><summary>📄 Abstract</summary>
  Achieving both interpretable and high-performance inference is a key challenge in deep learning. While Concept Bottleneck Models (CBMs) provide inherent interpretability, they are constrained by task-specific training and rely on isolated visual concepts that fail to capture higher-order visual semantic relationships. Conversely, Large Vision Language Models (LVLMs) demonstrate zero-shot capabilities through Chain-of-Thought (CoT) reasoning. However, standard CoT lacks a strict causal dependency...
  </details>

- **2026-11-24** — Zhuoying Yang, Jiachen Ni, Yichen Guo et al. — [RoboProbe: Benchmarking Physical Plausibility of Robot World Models](http://arxiv.org/abs/2611.32152v1)
  <details><summary>📄 Abstract</summary>
  Evaluating the physical plausibility of generated videos is critical for reliable robotic planning with world models. These videos inform action proposal and assessment before real-world execution, so undetected physical violations can lead to erroneous assessments of action feasibility and safety. Yet current video generators often produce physically implausible interactions. Detecting such violations directly with vision-language models (VLMs) remains challenging as physical verification requi...
  </details>

- **2026-11-24** — Tian Tang, Guo Chen, Reed Li et al. — [LARF: Learning-aligned Reasoning Framework for Search Relevance](http://arxiv.org/abs/2611.32125v1)
  <details><summary>📄 Abstract</summary>
  Query-document relevance estimation is a core component of AI-native search systems, where a model must assess whether retrieved documents satisfy users' information needs under complex, multi-dimensional criteria. However, directly applying large language models (LLMs) to this task remains challenging because conventional supervised fine-tuning (SFT) provides limited supervision for domain-specific judgment rationales, while standard trajectory-level reinforcement learning (RL) objectives do no...
  </details>

- **2026-11-24** — Zeteng Lin, Yikang Liu, Bolin Zeng et al. — [Do Clinician-Scored Examples Help LLMs Code ADOS-2 from Hour-Long Transcripts?](http://arxiv.org/abs/2611.32050v1)
  <details><summary>📄 Abstract</summary>
  Large language models can apply a written rubric to a transcript, making automated coding of the Autism Diagnostic Observation Schedule (ADOS-2) look within reach. A common way to align such a rater with clinicians is to show it expert-scored examples, but whether correct labels improve agreement is rarely tested. We test this for eight speech-based items of hour-long ADOS-2 Module 3 sessions from 48 children, with one local model and a pre-registered, placebo-controlled design. We compare few-s...
  </details>

- **2026-11-24** — Yuncheng Zhang, Songtao Jiang, Yitian Tang et al. — [HuluOPD: Unifying Heterogeneous Medical Specialists into One Lightweight Model with Unlabeled Prompts](http://arxiv.org/abs/2611.32021v1)
  <details><summary>📄 Abstract</summary>
  Specialist medical vision-language models (VLMs) are strong within their specialties but hard to unify: their training data are often private, and independently developed specialists cannot be assumed to share an architecture. Deploying these large models separately is costly. We present HuluOPD, an on-policy distillation recipe that unifies heterogeneous specialists into one lightweight VLM using only unlabeled prompts, without requiring reference answers or the specialists' training data. The ...
  </details>

- **2026-11-24** — Jason Wei, George Pu, Jingxuan Fan et al. — [To Critic Or Not To Critic](http://arxiv.org/abs/2611.32013v1)
  <details><summary>📄 Abstract</summary>
  As large language models tackle longer and more complex tasks, understanding when a critic improves the efficiency of reinforcement learning (RL) becomes increasingly important. Proximal Policy Optimization (PPO) trains a critic to reduce variance and provide fine-grained credit assignment, while Group Relative Policy Optimization (GRPO) drops the critic and avoids the bias of bootstrapping from the critic's value estimates. Although recent critic-based methods have reported strong performance r...
  </details>

- **2026-11-24** — Sunwoo Kim, Hyunjin Hwang, Geon Lee et al. — [User-Adaptive Fusion of Multiple Foundation Models for Recommender Systems](http://arxiv.org/abs/2611.31951v1)
  <details><summary>📄 Abstract</summary>
  Can recommender systems benefit from combining a collection of foundation models within and across modalities? While different foundation models may capture complementary aspects of item metadata, we find that naively combining their representations yields only marginal gains over using a single foundation model. We make a key observation: the users who benefit vary across foundation models. Motivated by this observation, we introduce UF2O, a user-adaptive approach for fusing multiple foundation...
  </details>

- **2026-11-24** — Seonghwan Park, Yong-Hoon Kwon, Min-Gyu Park — [Generalizable Feed-Forward 3D Hand-Object Reconstruction with Coarse-to-Fine Contact Estimation](http://arxiv.org/abs/2611.31812v1)
  <details><summary>📄 Abstract</summary>
  Reconstructing the 3D poses of hands and objects from a single image, together with the contact between them, is fundamental to understanding manipulation. To be practical, the reconstruction must generalize to unseen objects, and the contact must be localized precisely. Yet joint feed-forward estimators often rely on predefined object sets, while contact is typically predicted from image features alone, without the explicit geometry needed to localize it. To address both limitations, we present...
  </details>

- **2026-11-24** — Jia Hu, Changjian Yu, Panqu Wang et al. — [A Generative AI Agent to Emulate Interactive Human-driven Vehicles for Automated Driving Testing in Urban Areas](http://arxiv.org/abs/2611.31797v1)
  <details><summary>📄 Abstract</summary>
  Realistic modeling of human-driven vehicle (HDV) interactions is essential for automated driving safety testing in urban areas. Existing methods struggle to reproduce realistic safety-critical interactions involving high collision risk for the following reasons: they often assume full observability, overlooking interactions arising from occlusion. Driving styles are mainly characterized by vehicle maneuvers, limiting the diversity of safety-critical interaction behaviors. Moreover, learning sign...
  </details>

- **2026-11-24** — Ankit Chadha, Pratyay Banerjee — [fork() for Agents: Agent Kernel for Non-blocking LLM Orchestration](http://arxiv.org/abs/2611.31727v1)
  <details><summary>📄 Abstract</summary>
  LLM-based agents typically execute tool calls synchronously and discard completed work upon failure. Subgraph-selective recovery, re-executing only a failed node's transitive descendants, is a well-established pattern in distributed systems (Spark, Erlang/OTP, Dryad), and recent agent runtimes (Sherlock, AgentGit, Atomix) preserve completed work through verifiers, version control, or transactional tool boundaries. We present \textbf{Agent-Kernel}, a non-blocking runtime that ports this pattern t...
  </details>


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 734 |
| prompt-injection | 714 |
| memory-poisoning | 59 |
| tool-use-attack | 181 |
| backdoor | 577 |
| adversarial-attack | 685 |
| privacy-leakage | 4694 |
| steganography | 96 |
| misuse | 1369 |
| red-teaming | 159 |
| vulnerability | 4213 |
| defense | 4154 |
| alignment | 3895 |
| robustness | 4265 |
| watermark | 828 |
| unlearning | 129 |
| agent-safety | 67 |
| benchmark | 78 |
| survey | 476 |
| other | 11781 |

---

📚 **全部 39154 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-11-30 06:40:22*