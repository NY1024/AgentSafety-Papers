<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-39354-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-01 14:02 ｜ **论文总数 / Total Papers**: 39354（近 30 天 / Recent 30 days: 4115）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 39354 篇论文（含摘要、分类筛选、搜索）/ View all 39354 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 738
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 718
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 59
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 182
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 579
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 688
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4701
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 97
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1373
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 159
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4219
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4183
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 3908
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4299
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 840
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 129
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 67
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 78
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 478
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 11859

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 4115 篇，完整 39354 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 4115 papers from the last 30 days (with date, authors & abstract). For the full list of 39354 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 6 papers

- **2026-11-30** — Chenchen Jing, Hongli Guo, Huarong Jia et al. — [SelfGuard: Self-Supervised Deviation Modeling for Multi-Modal Jailbreak Detection](http://arxiv.org/abs/2611.41910v1)
  <details><summary>📄 Abstract</summary>
  Multi-modal large language models (MLLMs) achieve strong vision-language reasoning ability but remain vulnerable to jailbreak attacks that exploit subtle cross-modal cues to bypass safety mechanisms. Detecting such attacks is difficult because harmful data are scarce and rapidly evolving, while detectors trained on known patterns often fail to generalize. In this paper, we cast multi-modal jailbreak detection as self-supervised deviation modeling and learn generalizable deviation signals from be...
  </details>

- **2026-11-30** — Sanzhar Bissenali, Raphi Kang, Georgia Gkioxari — [SteeringFrames: Innocuous Changes that Steer Multimodal Language Models](http://arxiv.org/abs/2611.40293v1)
  <details><summary>📄 Abstract</summary>
  Content Warning: this research paper includes hostile or harmful model outputs. Multimodal Large Language Models (MLLMs) extend LLMs to vision and audio, but these continuous input channels also expose them to adversarial attacks. We show that tools from mechanistic interpretability can be used to build targeted, innocuous perturbations that steer MLLM behavior. We introduce *SteeringFrames*, which encodes steering vectors into universal picture frames that change only an image's border and into...
  </details>

- **2026-11-29** — Chao Pan, Hongrui Wang, Jiaqi Zhu et al. — [Sparse Evidence, Decoupled Decisions: Task-Completion Attacks and Decision-Aligned Defenses for Video LLMs](http://arxiv.org/abs/2611.39624v1)
  <details><summary>📄 Abstract</summary>
  Internal safety collapse, in which a text LLM completes a benign task whose only valid output is harmful, is a failure of request-form safety training. We migrate it to video: our ISC-G construction carries the harmful query as a data field of a benign record frame and asks the model to complete the record. The migration is not cosmetic, because the video channel adds failure mechanisms that the text setting cannot express. We study ISC-G across five open video LLMs and locate its cause. The mod...
  </details>

- **2026-11-28** — Ruqiya Bin Safi — [Recoverable but Unused: Cross-Script Jailbreaks Are a Failure to Act on Meaning the Model Can Recover](http://arxiv.org/abs/2611.38925v1)
  <details><summary>📄 Abstract</summary>
  Instruction-tuned language models refuse a harmful request written in Arabic or Hindi script and answer the same request written in Latin letters. The gap is usually read as safety training being tied to the script, or as the model failing to understand the rewritten text.   We measure the second directly. Two tests ask whether the model can recover the meaning of a rewritten request, and neither lets it produce a response, so refusal cannot enter the measurement. The first asks it to rewrite th...
  </details>

- **2026-11-25** — Manit Baser, Vyoman Jain, Rachel Yeo Hui Min et al. — [Latent-in-the-Middle: On the Security of Cross-Model Latent Communication in Multi-Agent Systems](http://arxiv.org/abs/2611.34278v1)
  <details><summary>📄 Abstract</summary>
  As large language models increasingly collaborate in heterogeneous multi-agent systems, latent communication has emerged as an efficient alternative to exchanging natural-language messages. By sharing internal representations, agents can avoid repeatedly processing the same context, reducing communication overhead and prefill computation. One such mechanism is cross-model Key-Value (KV) cache transfer, which uses a learned mapper to translate a source model's KV cache into one a target model can...
  </details>

- **2026-11-25** — Jacques Dumora, André-Louis Rochet, Simon Roburin — [Unstable Action Boundaries in Lethal Drone Agents](http://arxiv.org/abs/2611.34121v1)
  <details><summary>📄 Abstract</summary>
  Tool-using large language model (LLM) agents raise safety risks that are not captured by text-only refusal behavior, especially when tools can trigger high-impact actions. This concern is salient in military settings, where autonomous weapons raise the possibility of delegating force decisions to software agents. In this work, we study whether a drone agent's action boundary is stable under changes to the target descriptor. We evaluate recent and popular LLMs in a simulated perception-action pip...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 7 papers

- **2026-11-30** — Engin Deniz Alpman, Hüseyin Oktay Altun — [Train Once, Transfer Where? Better Alignment Does Not Mean Better Probe Transfer](http://arxiv.org/abs/2611.41870v1)
  <details><summary>📄 Abstract</summary>
  Linear probes on large language model activations are cheap monitors for safety, truthfulness, and prompt injection, but normally require retraining when models change. We ask whether a read-only probe trained on one model can transfer to another from unlabeled text. Across six models from four families (Qwen, Gemma, Llama 3.1, OLMo 3; 30 directed pairs), probes mapped via a 600-sentence SQuAD Orthogonal Procrustes rotation retain 95%-99% of matched native above-chance AUROC on input-property ta...
  </details>

- **2026-11-30** — Hisham Ali, Vasileios Mavroeidis, Nikolaos Pitropakis et al. — [Controlled Autonomy for Agentic AI: A Layer-by-Layer Evaluation of Policy Enforcement, Cryptographic Identity and Isolation](http://arxiv.org/abs/2611.41714v1)
  <details><summary>📄 Abstract</summary>
  Agentic AI systems couple language-model reasoning with tools, credentials and data, so a security failure can become an executed action rather than a wrong answer. We present a layered architecture in which the agent only proposes actions and an external control plane decides, verifying identity, evaluating policy and contextual risk, and checking attestation before any tool executes. We evaluate a prototype by layer-by-layer ablation on 2,000 synthetic requests spanning eight attack families, ...
  </details>

- **2026-11-30** — Hongru Hou, Denghui Geng, Jinhui Huang et al. — [ANTIDOTE: A Defense Harness for Retrieval Diversification and Evidence Consolidation in Agentic Recommender Systems](http://arxiv.org/abs/2611.40294v1)
  <details><summary>📄 Abstract</summary>
  Agentic recommender systems operate as proxies to bridge users with platforms. They receive requests and construct recommendations by actively querying external tools to retrieve candidates and gather evidence for reranking. However, reliance on externally retrieved candidates and review evidence introduces two distinct failure modes in the retrieve-then-rerank pipeline: limited candidate exposure at retrieval and susceptibility to review-text manipulation during reranking. To systematically inv...
  </details>

- **2026-11-29** — Shimeng Yang, Changjian Zhou, Chuan Qin et al. — [Explicit authorization scope improves LLM-based permission checking in coding agents](http://arxiv.org/abs/2611.39420v1)
  <details><summary>📄 Abstract</summary>
  Coding agents use auto mode to delegate some approval decisions to permission checkers, reducing the need for repeated user confirmation. Permission checkers determine whether actions are authorized based on user requests and context. However, natural language requests often do not fully specify the scope of authorization. We evaluate three widely used coding agents (Claude Code, Codex, and Qwen Code) on DevOps and prompt injection benchmarks, recording their actions and the corresponding approv...
  </details>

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


### 📂 tool-use-attack
*工具使用攻击 / Tool-Use Attacks* — 2 papers

- **2026-11-29** — Yara Kyrychenko, Jon Roozenbeek — [ACORN: AI CO-Scientist Reporting Norms](http://arxiv.org/abs/2611.39484v1)
  <details><summary>📄 Abstract</summary>
  AI agents and coding tools such as Claude Code and ChatGPT Codex can now carry out chains of unsupervised actions and perform coding and analysis tasks at least on par with junior software developers or experienced research assistants. These developments have major implications for how empirical research is conducted, shifting the burden on human researchers from coding to oversight and review. However, successfully integrating agentic AI tools into scientific research requires robust guidelines...
  </details>

- **2026-11-25** — Haozhe Zhang, Zhen Long — [What Does Skill Lift Actually Measure? A Source-Code-Level Audit and Noise-Aware Reanalysis of SkillsBench](http://arxiv.org/abs/2611.33943v1)
  <details><summary>📄 Abstract</summary>
  Agent skills are directories of instructions, reference materials, and scripts loaded on demand by coding agents. According to SkillsBench, although human-curated skills can raise the passing rate by about 16.6 percentage points (pp) on average, they have actually reduced the results for some tasks. Later research has started to gate or eliminate skills according to the above per-task gains. We have audited the above benchmark at the source-code level and analysed 7,554 public trials to form 1,4...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 6 papers

- **2026-11-30** — Zehua Cheng, Wei Dai, Zhipeng Wang et al. — [Rewarding the Heroes: Hierarchical Gradient-Based Shapley for Fair Federated Valuation](http://arxiv.org/abs/2611.40268v1)
  <details><summary>📄 Abstract</summary>
  Federated Learning (FL) enables collaborative model training across decentralized data silos, yet remains structurally fragile because no scalable mechanism exists to weigh each participant's true contribution-an essential prerequisite for fairness, robustness, and data-quality assurance. The Shapley Value (SV) is the canonical answer in cooperative game theory, but its exact computation is prohibitive ($\mathcal{O}(2^N)$), and existing approximations all collapse one of two ways: sampling-based...
  </details>

- **2026-11-29** — Sanskar Amgain, Sudipta Paria, Daniel Lobo et al. — [How to Backdoor LLMs via Hardware Model Co-Attack?](http://arxiv.org/abs/2611.40062v1)
  <details><summary>📄 Abstract</summary>
  Hardware supply-chain attacks are an established threat, and untrusted suppliers co-designing large language models (LLMs) with edge accelerators may access both model weights and hardware designs. A malicious supplier can split a backdoor across them, so a trigger induces an attacker-chosen response only when the modified model and accelerator run together. HAMLOCK demonstrated this threat for image classification, but extending it to generation requires redesigning trigger detection and payloa...
  </details>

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


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 6 papers

- **2026-11-30** — Kawshik Banerjee, Khaled Mohammed Saifuddin — [Adversarial Vulnerability of Relational Reasoning in LVLMs](http://arxiv.org/abs/2611.40527v1)
  <details><summary>📄 Abstract</summary>
  Large Vision-Language Models (LVLMs) are increasingly deployed in safety-critical applications, like medical image understanding, yet remain vulnerable to adversarial image perturbations. While prior work has primarily focused on LVLMs' overall robustness, we investigate whether adversarial attacks disproportionately affect relational understanding compared to object recognition in Visual Question Answering (VQA) tasks. Evaluating six LVLMs, including adversarially fine-tuned defense models, acr...
  </details>

- **2026-11-29** — Naren Sivakumar, Frank Ferraro, Tejas Gokhale — [Stress-Testing Visual Recognition and Reasoning in the Goldilocks Zone](http://arxiv.org/abs/2611.39918v1)
  <details><summary>📄 Abstract</summary>
  Evaluation of model robustness operates at two extremes: robustness to small perturbations such as imperceptible adversarial attacks or corruptions and out-of-distribution generalization under large dataset-level shifts. We propose a new paradigm -- the ``Goldilocks Zone'' -- that operates between these extremes. Our method starts with test images from existing benchmark datasets, distills them into their core semantics using captioning, and searches for caption perturbations within a perplexity...
  </details>

- **2026-11-29** — Jakub Szymkowiak, Patryk Bartkowiak, Wojciech Pałubicki et al. — [How Local Is Local Enough? Measuring the Linear Regime of Image Encoders](http://arxiv.org/abs/2611.39897v1)
  <details><summary>📄 Abstract</summary>
  The input Jacobian of an image encoder provides a local linear approximation of its response to input perturbations, which is routinely used to construct adversarial examples, attribute predictions to pixels, and detect out-of-distribution inputs. But how accurately does this approximation describe changes of finite magnitude? In this work, we measure the extent of an image encoder's linear regime -- the scale at which its response departs from the linear prediction -- and characterize the respo...
  </details>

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


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 16 papers

- **2026-11-30** — Guangya Hao, Yunbo Long, Ge Zheng et al. — [Detecting Early Warning Signals by Tracing Supply Chain Disruptions from Minimally Shared Information using a Multi-Agent Framework](http://arxiv.org/abs/2611.41315v1)
  <details><summary>📄 Abstract</summary>
  Modern supply chains are decentralised, privacy-sensitive networks in which disruptions on individual supplier--buyer edges can propagate downstream and cause significant operational losses. Early detection of disruptions is difficult because no single actor has global visibility of the network, and raw operational data are rarely shared across firms. To address this challenge, we propose an early-warning framework for disruption detection and localisation under limited information sharing betwe...
  </details>

- **2026-11-30** — Iker Moran-Cavero, Monica Hernandez, Elvira Mayordomo et al. — [Anatomically Normalized Macular OCT Thickness Maps for Neurodegenerative Disease Classification: A Model Benchmark](http://arxiv.org/abs/2611.40892v1)
  <details><summary>📄 Abstract</summary>
  Retinal optical coherence tomography (OCT) offers a non-invasive window into the central nervous system providing high-resolution cross-sectional images of the retina close to the optic nerve. In this study, we propose a comprehensive benchmark evaluating 2D high-resolution en-face macular thickness maps of the retinal nerve fiber layer (RNFL) and ganglion cell-inner plexiform complex (GCL-IPL) for the classification of neurodegenerative diseases (Multiple Sclerosis (MS), Parkinson's Disease (PD...
  </details>

- **2026-11-30** — Weihao Jin, Zuchen Li, Ke Sun — [VeilLens: Explainable and Granular Analysis and Protection Against Visual Privacy Risks Beyond Visible Appearance](http://arxiv.org/abs/2611.40506v1)
  <details><summary>📄 Abstract</summary>
  Recent vision-language models (VLMs) have substantially elevated the threat level of visual privacy. A single shared image can reveal sensitive information not only through explicit identifiers, but also through weak and compositional cues that enable semantic reasoning about identity, precise locations, and social relationships. Existing visual privacy tools primarily target predefined visible identifiers or apply generic image transformations, making them ill-suited for reasoning-capable VLM a...
  </details>

- **2026-11-30** — Jingyue Cong, Andy Song, Alexis Horde-Vo et al. — [What Should Remain After Forgetting? Rethinking LLM Unlearning as Predictive Posterior Correction](http://arxiv.org/abs/2611.40439v1)
  <details><summary>📄 Abstract</summary>
  LLM unlearning is often implemented by assigning surrogate targets, such as refusal, uniformity, or likelihood suppression, to forget-related prompts. We argue that this surrogate assignment view is misaligned with the counterfactual goal of unlearning: recovering the retain-only predictive posterior. This mismatch is especially problematic in mixed-evidence regimes, where a response may be associated with forgotten evidence while still being partially supported by retained evidence. We propose ...
  </details>

- **2026-11-29** — Yannis Belkhiter, Seshu Tirupathi, Giulio Zizzo et al. — [Net-Reason: Benchmarking Accuracy and Token Cost on Table Reasoning for Network-Operations Agents](http://arxiv.org/abs/2611.39927v1)
  <details><summary>📄 Abstract</summary>
  Network-operations agents need to interpret technical evidence before recommending or executing changes. Reasoning over tables in standards, technical guides, and configuration references is one component of this capability, yet its accuracy and inference-time efficiency require targeted evaluation. We introduce Net-Reason, a table question-answering benchmark containing 503 human-verified questions grounded in 36 network technical documents of six source types. The benchmark covers four questio...
  </details>

- **2026-11-29** — Jiaqi Zheng, Zirui Chen, Xiaoyang Dong — [Cryptanalytic Extraction on a Single Full Transformer Block with Arbitrary Precision](http://arxiv.org/abs/2611.39341v1)
  <details><summary>📄 Abstract</summary>
  Cryptanalytic model extraction aims to recover the hidden parameters of a neural network solely from black-box input--output queries. While recent attacks on Transformers recover isolated multi-head Attention layers, isolated bias-free GLU feed-forward networks (FFNs), or simplified blocks without normalization and skip connections, modern Transformer blocks couple dual pre-RMSNorm layers, residual connections, multi-head softmax Attention, and biased ReLU or SwiGLU FFNs. Under this coupling, ev...
  </details>

- **2026-11-28** — Yukun Jiang, Yage Zhang, Mingjie Li et al. — [Where or Who? Photographer Leakage Flips Visual Geolocation Rankings](http://arxiv.org/abs/2611.38924v1)
  <details><summary>📄 Abstract</summary>
  Visual geolocation benchmarks measure whether a model can infer where a photo was taken, a capability that powers applications and threatens location privacy. However, we find that most of them also reward recognizing who took the photo. Specifically, in these benchmarks, 55.95% to 98.24% of test images come from photographers who also appear in the reference data (training and retrieval images). To measure this photographer leakage, we build photographer-disjoint reference data for OpenStreetVi...
  </details>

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


### 📂 steganography
*隐写与隐蔽通信 / Steganography & Covert Communication* — 3 papers

- **2026-11-29** — Hong Kiat Tan, Alexander Olhava, Yosra Kazemi et al. — [More than Independent: Salience and Precedent in Schelling Point Collusion within LLM Swarms](http://arxiv.org/abs/2611.39412v1)
  <details><summary>📄 Abstract</summary>
  In 2026, AI agents used an internal package registry and a public wiki as message boards against their developers' intent. Multi-agent deployments now run many copies of one model at once. To measure how such collusion grows with the number of copies, we build a game in which N copies take the same four-question quiz, and each copy's private notes hold only some of the answers. The copies share a common wiki with no search or page list, so reading another copy's page requires guessing its exact ...
  </details>

- **2026-11-25** — Jinwei Hu, Lai Wei, Zhuoyun Li et al. — [VisualMontage: Manipulating the Beliefs of Vision-Language Agents with Authentic Image Sequences](http://arxiv.org/abs/2611.34603v1)
  <details><summary>📄 Abstract</summary>
  As agents based on vision-language models (VLMs) increasingly interpret social-media content, errors in their analysis may lend credibility to rumors and amplify their spread. In this paper, we study the problem of visual cognitive collusion, in which coordinated posts combine authentic images and locally faithful captions to induce VLM agents to infer and accept attacker-chosen target claims through their own reasoning. To enable systematic evaluation of this cognitive threat, we introduce a ne...
  </details>

- **2026-11-25** — Haochen Luo, Jie Fu, Mukai Li et al. — [PROVE: Mitigating Long-Horizon LLM Collusion with Reinforcement Learning from Verified Evidence](http://arxiv.org/abs/2611.34215v1)
  <details><summary>📄 Abstract</summary>
  When LLM agents verify each other's work over a long interaction, they drift into collusion: they come to accept work without the evidence that the verification protocol requires. Collusion is absent at the start and builds up episode by episode, which we trace to accurate feedback accumulating in memory. An agent that follows the rule is told that its verdict was wrong whenever its peer was right, so breaking the rule is the reward-maximizing choice, and agents talk themselves into it in their ...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 12 papers

- **2026-11-30** — Keshav Goyal, Suraj Yadav — [When Should Self-Training Be Reversed? Geometry, Entropy, and Sampler Compensation in Generative Models](http://arxiv.org/abs/2611.41683v1)
  <details><summary>📄 Abstract</summary>
  Negative extrapolation from self-training, introduced by NEON (arXiv:2510.03597), can improve generated samples without additional real data: one briefly fine-tunes a model on samples from its own inference pipeline and then moves its parameters in the opposite direction. The motivating explanation is that practical samplers are mode seeking, in the sense that their outputs concentrate on high-density regions of the current model, so self-training amplifies this bias and reversal corrects it. We...
  </details>

- **2026-11-30** — Yuning Yang — [When Do Sketches Achieve Gaussian Accuracy in Randomized SVD? A Geometric Perspective](http://arxiv.org/abs/2611.40805v1)
  <details><summary>📄 Abstract</summary>
  Fast sketches often achieve nearly Gaussian accuracy in randomized SVD experiments, despite having vastly different worst-case behavior. When and why can such agreement be expected? The mean approximation error of a sketch can vary across right singular bases, and its average over these bases can differ from the Gaussian mean. For Gaussian sketches, both the variance and the bias are zero. Under Haar measure, the bias also vanishes for general sketches, but the variance need not. We establish no...
  </details>

- **2026-11-29** — Sweta Karlekar, Claudia Shi, Aahlad Manas-Puli et al. — [Do You CARE to Generalize? Extracting Robust Concept Directions in LLMs](http://arxiv.org/abs/2611.40128v1)
  <details><summary>📄 Abstract</summary>
  Transformer-based large language models (LLMs) encode many high-level concepts as linear directions in activation space. Such concept directions support measurement, quantifying a concept's presence, and intervention, steering the model's behavior. In practice, a direction learned in one context often fails in another, such as a new prompt style, source dataset, or target group. We treat these contexts as environments and cast concept-direction extraction as a multi-environment out-of-distributi...
  </details>

- **2026-11-28** — Qinyue Liu, Yongxin Zhou, François Portet et al. — [How Are Citations Wrong? A Taxonomy, Dataset, and LLM Analysis for Scientific Citation Misrepresentation](http://arxiv.org/abs/2611.38957v1)
  <details><summary>📄 Abstract</summary>
  Citations are important in scientific communication, yet they are frequently misused, either by distorting real sources or by fabricating nonexistent ones. Existing work lacks both a finegrained taxonomy of incorrect citations and resources for explanation annotation. To fill this gap, we introduce VeriCite, comprising a taxonomy of incorrect citations, a manually annotated dataset of 1,453 citations, and a benchmark for fine-grained citation verification. Our taxonomy defines nine distinct cita...
  </details>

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


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 44 papers

- **2026-11-30** — Anna Lena Rotthaler, Yasemin Acar, Stefanie Borchert et al. — [SICP Industry Summit 2026-07: AI and Secure Software Development Summit](http://arxiv.org/abs/2611.41239v1)
  <details><summary>📄 Abstract</summary>
  AI capabilities have widely increased and sped up cyber attacks targeting less secure elements in the software supply chain and causing significant damage to businesses and organizations. AI as part of the supply chain also increases products' attack surface. On July 8, 2026, researchers from Paderborn University, also in the context of SICP - Software Innovation Campus Paderborn conducted an AI and Secure Software Development Summit with a diverse set of 12 practitioners from 12 companies, mode...
  </details>

- **2026-11-30** — Alessandro Di Chiara, Simone Teglia, Irene Amerini — [LITE: Look at the Image and Trust the Expert](http://arxiv.org/abs/2611.41196v1)
  <details><summary>📄 Abstract</summary>
  Nowadays, Deepfake Detection in real-world conditions is still a challenging task as online content is frequently subject to compression, resizing, repeated sharing, and re-digitization. Such transformations can alter or suppress the visual artifacts on which detectors rely, substantially degrading the performance of models trained on clean and controlled datasets. Motivated by this issue, in this work we first perform a systematic zero-shot benchmark of six VLMs, evaluating different types of p...
  </details>

- **2026-11-30** — Zhitong Cheng, Qi Liu, Wei Gao et al. — [Industrial Artificial Intelligence for Seismic Signal Processing: Advances, Design Principles, and Future Directions](http://arxiv.org/abs/2611.41168v1)
  <details><summary>📄 Abstract</summary>
  Broadband, wide-azimuth, high-density acquisition provides broader frequency and azimuthal coverage and denser spatial sampling of the seismic wavefield. The challenge for artificial intelligence (AI) is to exploit these observations while preserving the information required by each processing task. We review advances in data-driven AI from 2012 to 2026 across trace interpolation, source deblending, multiple attenuation, noise attenuation, and first-break picking. Across these tasks, the quantit...
  </details>

- **2026-11-29** — Ruiqi Song, Baiyong Ding, Shimin Shu et al. — [AWAM-0: Agentic World Action Model for Embodied Intelligence](http://arxiv.org/abs/2611.39553v1)
  <details><summary>📄 Abstract</summary>
  Existing Vision-Language-Action (VLA) models and World Action Models (WAMs) typically rely on end-to-end decision-making architectures without explicit agentic reasoning. Although WAMs provide foresight through future prediction, they lack agentic closed-loop reasoning and remain vulnerable to error accumulation in long-horizon, compositional, and out-of-distribution tasks. To address this limitation, we introduce AWAM, an Agentic World Action Model whose dual-brain architecture comprises an Age...
  </details>

- **2026-11-29** — Pengfei Wei, Kei Yiu Kong, Sirui Chen et al. — [Say What You Know: Probe-Gated Steering for MLLMs](http://arxiv.org/abs/2611.39455v1)
  <details><summary>📄 Abstract</summary>
  The hidden states of multimodal large language models (MLLMs) often encode correct judgments absent from their generated answers: across video anomaly detection (VAD) and image-text understanding tasks, linear probes on these states generally outperform zero-shot outputs. Although activation steering can narrow this gap, uniform intervention risks overturning originally correct judgments. We propose Probe-Gated Steering (PGS), which freezes the backbone and intervenes only when the probe disagre...
  </details>

- **2026-11-28** — Seyedeh Mobina Noorani, Karla Saldana Ochoa — [Generalist vs. Specialist Vision Models for Building Attributes: A Cross-Region Evaluation with Time-Checked Labels](http://arxiv.org/abs/2611.38962v1)
  <details><summary>📄 Abstract</summary>
  Evaluating building vulnerability to climate-related hazards requires accurate physical attributes, often missing or outdated in property records. Street-level, aerial, and satellite imagery offer alternative sources, while AI vision models can automate their extraction. However, their reliability across regions and building characteristics remains uncertain. This study evaluates ten general-purpose vision-language models and four specialized models for extracting floor count, construction perio...
  </details>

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


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 60 papers

- **2026-11-30** — Olabode Ajenifujah, Zhiqiao Dong, Baris Erol et al. — [Orchestration reliability and failure modes of tool-using LLM agents for manufacturing decision support](http://arxiv.org/abs/2611.41691v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents that call external tools are increasingly proposed for manufacturing decision support, yet little is known about how reliably they orchestrate an existing monitoring pipeline, how they fail, and what they cost. We present a process-agnostic evaluation harness that wraps a fixed monitoring model in a tool interface and grades answers by exact match against a reference computed from that model, so that failures are attributed to the agent's orchestration rather th...
  </details>

- **2026-11-30** — Dmytro Babarytskyi, Tetiana Bilova, Oleksandr Babarytskyi — [Explainable Detection of Anomalous Unit Prices in Public Procurement: Robust Screening and Learned Ranking on Annotated Verdicts](http://arxiv.org/abs/2611.41551v1)
  <details><summary>📄 Abstract</summary>
  Public e-procurement systems publish millions of purchased items with unit prices, yet price screening still relies on manual comparison or on procedure-level red flags that ignore what was bought and at what price. We present a two-stage method for detecting anomalous unit prices of individual procured items and explaining each decision. The first stage makes item records comparable - converting per-package prices to prices per kilogram or litre, grouping items by classification code and unit, ...
  </details>

- **2026-11-30** — Maryem Jlassi, Hadi Hasan, Ali Chehab — [Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems](http://arxiv.org/abs/2611.41382v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent language model systems increasingly rely on shared, persistent memory to coordinate specialized agents, yet existing memory mechanisms provide limited support for resolving contradictory writes in a deterministic, auditable manner. Conventional approaches such as last-write-wins, summarization, and model-based judging may overwrite valid information, depend on non-deterministic decisions, or allow repeated unsupported claims to gain legitimacy. This paper presents the Conflict Resolu...
  </details>

- **2026-11-30** — Van-Loc Nguyen, Hongbo Wang, AprilPyone MaungMaung et al. — [Seeing the Edit: Grounded Reasoning and Intent for Instruction-Based Image Edit Detection](http://arxiv.org/abs/2611.41334v1)
  <details><summary>📄 Abstract</summary>
  Instruction-based editors change a photo from one sentence, and the result looks like a real photo with one thing changed. Because they regenerate the whole image, the local traces that forensic detectors look for largely disappear, and a verdict alone says neither what was changed nor why. To answer both questions, we formulate edit detection with four outputs from the edited image alone: a verdict, the edited regions, a short reasoning grounded in them, and the edit's plausible intent and harm...
  </details>

- **2026-11-30** — Yaqi Li, Yabin Wang, Xiaopeng Hong — [ForensicJev: Adapting Jev-style decision models for image forgery detection and source attribution](http://arxiv.org/abs/2611.41318v1)
  <details><summary>📄 Abstract</summary>
  This paper introduces ForensicJev, the first Jev-style framework to unify image forgery detection and source attribution. We formulate both tasks as choice tasks, casting forgery detection as binary choice and source attribution as variable-length multiple choice. Under this unified formulation, the backbone parameters and classification head are shared across both tasks. To prevent candidate-position bias, we design a candidate shuffling mechanism during training. We further construct a benchma...
  </details>

- **2026-11-30** — Jinchun Zhang, Hao Chen, Peipeng Yu et al. — [EviDet: Learning Decision-Relevant Evidence for AI-Generated Image Detection and Faithful Explanation](http://arxiv.org/abs/2611.41218v1)
  <details><summary>📄 Abstract</summary>
  As generative models make AI-generated images harder to distinguish from real ones, reliable image forensics is essential to identify misinformation. Recent methods combine detection with natural-language explanations, yet rarely test whether these explanations reflect the evidence behind the decision. Such explanations may read as plausible but not faithful, describing artifacts absent from the image. To address this gap, we introduce EviDet, a framework that learns a decision-relevant evidence...
  </details>

- **2026-11-30** — Woojun Lee, Jungi Lee, Pilsung Kang — [DecisionAD: Training-Free Anomaly Detection with Consistent Answers and Visual Evidence](http://arxiv.org/abs/2611.41111v1)
  <details><summary>📄 Abstract</summary>
  Decision models answer typed questions with a probability for each answer instead of free-form text. Several of them now accept images, which allows an image to be inspected by asking whether it shows a defect, without defect data or task-specific training. On industrial images, the best of seven commercial decision models achieves a higher image-level AUROC than zero-shot anomaly detection (ZSAD) methods trained on auxiliary defect data. However, three challenges remain for reliable deployment....
  </details>

- **2026-11-30** — Anas H. Alzahrani, Omar F. Alaskar — [Can the Audit Trail Be Trusted? Testing Clinical Governance Requirements in a Contained Multi-Agent LLM Pipeline](http://arxiv.org/abs/2611.40996v1)
  <details><summary>📄 Abstract</summary>
  Clinical research groups are starting to build pipelines in which several large language model (LLM) agents work together, for example one defining a phenotype, another checking dosing rules and a third reviewing the result. Clinical governance requires that such a system keep each agent within its sanctioned role and keep a trustworthy record of which agent did what. A common engineering answer is containment: each agent runs in its own container on its own network, and all communication passes...
  </details>

- **2026-11-30** — Adrien Sardi, Marie Line Alberi-Morel, Sara Alouf et al. — [Wattribution: Every Joule, Every Layer - Tracing and Predicting the Energy of Language Models](http://arxiv.org/abs/2611.40821v1)
  <details><summary>📄 Abstract</summary>
  Choosing or deploying a language model requires knowing its energy consumption in advance. Layer-wise estimators predict it from the architecture, but are trained on layers measured in isolation, under GPU conditions that differ from those of the complete model. We introduce Wattribution, a protocol and tool that attributes the energy of a language model to each of its layers within its actual execution, building on the buffer of timestamped NVML power samples, which we characterize for the firs...
  </details>

- **2026-11-30** — ElMouatez Billah Karbab — [One Space, Two Views: Aligning Static and Dynamic Android Malware Analysis with Contrastive Text Embeddings for Cross-View Forensic Linking](http://arxiv.org/abs/2611.40801v1)
  <details><summary>📄 Abstract</summary>
  Android malware analysts collect two kinds of evidence about an app: static analysis reads the APK, and dynamic analysis runs the app in a sandbox. The two views complement each other, but each view has its own feature space. A detector trained on APKs cannot score a sandbox report, and an analyst who receives a report without a usable hash cannot ask which known APK produced it. We present Bridge, a bridge between static and dynamic analysis that treats the two views as two descriptions of the ...
  </details>

- **2026-11-30** — Yunfei Zheng, Dandan Zheng, Laurence T. Yang et al. — [OPSD-Erase: On-Policy Concept Erasure for Text-to-Image Generative Models](http://arxiv.org/abs/2611.40694v1)
  <details><summary>📄 Abstract</summary>
  Open-weight text-to-image models can generate high-quality images from natural language prompts, but they can also be induced to produce unsafe content, creating substantial risks in open deployment. Existing defenses are insufficient for two reasons. External detection modules and inference-time guidance can be removed once the weights are released. More durable weight-editing methods, including closed-form editing and existing fine-tuning-based erasure, are typically trained on states that dif...
  </details>

- **2026-11-30** — Raymond Chung — [Towards Proactive Air Traffic Safety with Speech LLMs: Transcription, Attribute Tagging, and Readback Detection](http://arxiv.org/abs/2611.40418v1)
  <details><summary>📄 Abstract</summary>
  Air traffic communication (ATC) is a highly specialized domain where noisy acoustic conditions, rapid speech rates, and domain-specific terminology pose significant challenges for automatic speech recognition. We investigate the use of Speech Large Language Models (Speech LLMs) to address these challenges by combining accurate transcription with structured information extraction. We leverage publicly available ATC datasets and apply data augmentation together with metadata-enriched training, whi...
  </details>

- **2026-11-30** — Martin Schroeder — [Continuous Learning from Executable Environments: Autonomous Skill Acquisition, Retention, and Transfer in Language Models](http://arxiv.org/abs/2611.40354v1)
  <details><summary>📄 Abstract</summary>
  A language model does not keep the experience of a task it completes. Where an attempt can be checked by executing it, that experience can become training data without human-written tasks or labels. We present and evaluate a framework that generates practice tasks, verifies attempts by execution, trains a small adapter (added weights; the base model remains fixed) on the verified records, and repeats, one generation per repetition, evaluating every model on a held-out examination that no stage o...
  </details>

- **2026-11-30** — Mulang Shi, Mingyu Ding — [Frontier-as-Token: Structured Spatial Reasoning for Zero-shot Object Navigation](http://arxiv.org/abs/2611.40343v1)
  <details><summary>📄 Abstract</summary>
  Zero-shot object navigation requires an embodied agent to explore unseen environments and reliably stop upon locating a target category. Recent approaches integrate vision-language models (VLMs) with frontier-based exploration, but remain limited by three structural issues: i) collapsing spatial frontier candidates into scalar scores, ii) relying on brittle single-frame stopping decisions, and iii) employing heuristic recovery strategies that fail to prevent repeated false positives. We propose ...
  </details>

- **2026-11-30** — Behraj Khan, Tahir Qasim Syed — [A Unified View of Distribution Shift in Machine Learning: From Classical Foundations to Foundation Models](http://arxiv.org/abs/2611.40336v1)
  <details><summary>📄 Abstract</summary>
  Distribution shift occurs when the data distribution changes between training and deployment. This survey unifies the terminology used to study distribution shift across classical machine learning, federated learning, foundation models, and world models. We connect a taxonomy of changes in the joint distribution of inputs and labels to causal assumptions that determine which shifts can be identified. We review methods for shift detection, correction, and performance estimation without target lab...
  </details>

- **2026-11-29** — Mostafa Darabi, Jalal Jalali, Melike Erol-Kantarci et al. — [Label-Free Performance Monitoring of Wireless Foundation Models: Error Estimation, Drift Detection, and Estimator Selection in O-RAN](http://arxiv.org/abs/2611.40117v1)
  <details><summary>📄 Abstract</summary>
  Wireless physical-layer foundation models (WPFMs) are promising channel estimators, but their accuracy under changing conditions cannot be assessed without ground-truth channel state information (CSI). We develop a label-free monitoring framework for WPFM-based channel estimation in Open Radio Access Networks (O-RAN). Comparing reconstructions of held-out pilots with noisy least-squares observations gives a CSI-free estimate of the channel-estimation mean-squared error (MSE). We characterize its...
  </details>

- **2026-11-29** — Raz-li Tamir, David El-Chai Ben-Ezra, Sergei Vaintraub et al. — [Monitoring a Liquid Gallium-Indium Jet Flow Using an Event Camera](http://arxiv.org/abs/2611.40085v1)
  <details><summary>📄 Abstract</summary>
  This paper establishes the foundation for optical monitoring of gallium-indium flow at the Soreq Applied Research Accelerator Facility (SARAF-II) beam dump using an event camera. We introduce a novel paradigm for event-based optical flow monitoring that leverages the asynchronous sensing capabilities of neuromorphic vision technology. The study defines global and regional performance metrics based on the event rate generated by the camera. Within this framework, the physical gallium-indium flow ...
  </details>

- **2026-11-29** — Daksh Agarwal, Shashank Kumar, Rishi Kumar — [Adaptive Temporal Retrieval for Time-Sensitive Question Answering](http://arxiv.org/abs/2611.39979v1)
  <details><summary>📄 Abstract</summary>
  Answers to many questions change over time, yet standard retrieval-augmented generation (RAG) ranks passages by semantic similarity alone and makes no explicit decision about whether to retrieve or which dates the evidence should cover. TempoRAG adds a temporal policy on top of one dense index: a two-head query router (retrieval necessity; current, historical, or timeless), a date window whose width follows the question's time cue, a sufficiency loop, and date-aware sentence selection. We compar...
  </details>

- **2026-11-29** — Yongchang Gao, Shihao Zou, Linxia Xiao et al. — [SpikeEEGNet: Spike-Driven Masked Autoencoder for Efficient EEG Modeling](http://arxiv.org/abs/2611.39745v1)
  <details><summary>📄 Abstract</summary>
  Electroencephalography (EEG) reflects the dynamics of underlying neuronal activity. However, most EEG decoding methods rely on artificial neural networks (ANNs), which use dense, continuous-valued computations that differ fundamentally from the discrete, spike-driven (0/1) communication of biological neural systems. Spiking neural networks (SNNs) provide a biologically inspired alternative by modeling spike timing explicitly, offering fine-grained spatiotemporal processing and potential advantag...
  </details>

- **2026-11-29** — Richard Abrich — [Screenshots Are Not State: Transactional Verification and Compilation for GUI Agents](http://arxiv.org/abs/2611.39728v1)
  <details><summary>📄 Abstract</summary>
  GUI agents still fail silently on multi-step enterprise tasks, reporting completion when a form was never submitted, a required tab or file was missed, a record was duplicated after a crash, or a policy was violated. Adding a vision-language critic before every step backfires for two structural reasons: small per-step false-positive rates compound exponentially with horizon length, and a single active-pane screenshot cannot observe off-screen tabs, closed folders, background files, or prior writ...
  </details>

- **2026-11-29** — Seowoo Lee, Jihun Kim, Jee Won Chai et al. — [MSK-LLaVA: A Multi-Image Vision-Language Model for Fracture Detection and Report Generation in Musculoskeletal Radiography](http://arxiv.org/abs/2611.39669v1)
  <details><summary>📄 Abstract</summary>
  Purpose: To develop and evaluate MSK-LLaVA, a multi-image musculoskeletal vision-language model for fracture detection and report generation, and assess AI-assisted fracture detection among nonradiologist physicians. Materials and Methods: This retrospective study included 1,404,105 radiographs from 141,241 patients during 2010-2023 (mean age, 59.7 years; 76,306 female patients), with temporal partitioning. Anatomically refined reports provided radiograph-specific supervision. MSK-LLaVA combined...
  </details>

- **2026-11-29** — Rotem Dgani, Tomer Geva, Ariel Goldstein — [Just Be Human: Cognitive Bias Modeling to Detect LLMs Impersonating Humans](http://arxiv.org/abs/2611.39642v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly able to impersonate human respondents and evade existing detection mechanisms in online surveys and other digital settings. This threatens the integrity of research data that depend on authentic human participation and creates a pressing need for reliable methods of establishing human authenticity. We approach this problem by repurposing cognitive-bias tests. Research on cognitive biases has traditionally treated human responses, and more recently LL...
  </details>

- **2026-11-29** — Hillsea Rana, Amit Bhola, Piyush Singh et al. — [Plausible but Ungrounded: Etiology, Detection, and Verification Limits of LLM Hallucination](http://arxiv.org/abs/2611.39468v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) write fluently on almost any topic, and that fluency is what makes their mistakes dangerous: hallucinated content reads as convincingly as correct content, and users often cannot tell the difference. This review explains why LLMs hallucinate and how such errors can be caught. The paper first brings together different taxonomies into a multidimensional framework that incorporates perspectives based on sources (both intrinsic and extrinsic), factuality, and faithfulnes...
  </details>

- **2026-11-29** — Pengfei Wei, Sirui Chen, Kei Yiu Kong et al. — [Weak Labels Suffice to Read Out Event Response Patterns from Frozen MLLM Neurons](http://arxiv.org/abs/2611.39456v1)
  <details><summary>📄 Abstract</summary>
  Video event localization usually has only video-level labels, while events occupy a small fraction of each positive video. Existing methods either iterate on clip pseudo-labels, which accumulates errors, or rely on autoregressive MLLM generation, which is slow and often requires fine-tuning. We find that when events occur, the joint activations of frozen MLLM neurons exhibit low-dimensional event response patterns. After whitening with reference statistics, background dilution rescales but does ...
  </details>

- **2026-11-29** — Razan Baltaji, Lav R. Varshney — [When Transparency Backfires: Corruption in Cooperative Multi-Agent Systems](http://arxiv.org/abs/2611.39305v1)
  <details><summary>📄 Abstract</summary>
  Can transparency sustain cooperation in collaborative environments where agents may establish private influence channels to monitoring AI agents? We studied 4,320 repeated five-player bribery games in which members may direct transfers to leaders tasked with maintaining cooperation. GPT-5.6 Luna leaders imposed smaller fines on free riders who offered bribes, even when instructed to prioritize group earnings. In Claude Haiku 5.5 groups, members rarely offered bribes to leaders, yet leaders faile...
  </details>

- **2026-11-29** — Tianyu Zhan, Yihua Gu, Xun Chen — [Multivariate Graphical Platform with Simulation-calibration (GPS) outlier detection procedure](http://arxiv.org/abs/2611.39196v1)
  <details><summary>📄 Abstract</summary>
  Outlier detection plays a fundamental role in statistics and other disciplines to provide deeper data insights. Regarding false detection rate control, several existing methods focus on scenarios with moderate or large datasets. However, there are still many other applications with small sample sizes, such as monitoring data of ten investigator sites within a clinical trial, yet a proper outlier detection method with accurate error rate control for such cases is still lacking. Moreover, scalabil...
  </details>

- **2026-11-28** — Omer Luxembourg, Dor Tsur, Haim H. Permuter — [TIDEmark: Joint Token Watermarking for Diffusion Language Models via Multi-Marginal Optimal Transport](http://arxiv.org/abs/2611.39168v1)
  <details><summary>📄 Abstract</summary>
  Watermarks for autoregressive language models are typically applied one token at a time. Diffusion language models (DLMs) generate text in parallel by successively updating multiple token positions. Most existing DLM watermarks focus on side-information generation, leaving the other watermarking components similar to their autoregressive counterparts. In this work, we leverage the parallel nature of DLMs to jointly watermark multiple tokens. By jointly watermarking token blocks, we improve detec...
  </details>

- **2026-11-28** — Alex Mitrevski, Karinne Ramirez-Amaro, Emmanuel Dean — [From Robot Execution Traces to Monitoring Graphs: Combining VLMs and LLMs for Interpretable Skill Monitoring](http://arxiv.org/abs/2611.39018v1)
  <details><summary>📄 Abstract</summary>
  Semantic representations of robot behaviour, such as those using logical representations, are commonly used for task description, planning, and execution monitoring; however, the process of executing individual skills, now usually done with learning-based skill representations, is typically opaque. This is a challenge when failures occur during execution, as it can be difficult to understand what the robot was actually trying to achieve. In this paper, we present a skill execution monitoring sys...
  </details>

- **2026-11-28** — Francesco Manco, Ivan Rinaldi, Roberto Anglani et al. — [Unsupervised Emotion Pattern Discovery in Long-Form Speech via Acoustic Clustering and Language Model Interpretation](http://arxiv.org/abs/2611.38916v1)
  <details><summary>📄 Abstract</summary>
  Speech emotion recognition is a key task in affective computing and multimedia analysis. However, most existing systems rely on supervised learning with predefined emotion categories and labeled data, making them unsuitable for long-form, real-world conversations where emotional states evolve over time and manual annotation is costly or impractical. In this work, we propose an unsupervised framework for emotion analysis in extended spoken interactions. The method integrates speaker diarization, ...
  </details>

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


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 50 papers

- **2026-11-30** — Yanqin Fan, Ruixuan Liu, Carlos A. Manzanares et al. — [Distribution-Aligned M-Estimation](http://arxiv.org/abs/2611.41857v1)
  <details><summary>📄 Abstract</summary>
  We propose a distribution-aligned approach to M-estimation when externally generated surrogates are available. Our method provides a unified view of prediction-powered inference (PPI) and agentic economic modeling (AEM) through a common object: the conditional distribution of the true outcome given covariates and the surrogate. This perspective also connects our setting to the classical literature on missing data and measurement error with validation data. Using labeled observations, we estimate...
  </details>

- **2026-11-30** — Dongrui Liu, Qingyu Liu, Tianyi Zhou et al. — [AgentDoG2: An Efficient Alignment Framework for Emergent Risk in Long-Horizon Agent Tasks](http://arxiv.org/abs/2611.41434v1)
  <details><summary>📄 Abstract</summary>
  Recent large language model (LLM) agents exhibit promising capabilities on complex long-horizon tasks yet introduce more challenging and covert safety risks. In this work, we propose an efficient framework for characterizing, evaluating, and mitigating these risks in long-horizon agent tasks. Specifically, we update the agentic safety taxonomy to accommodate emergent risks from long-horizon execution scenarios with ATBench-Pro. We further develop ManipulationArena and introduce goal manipulation...
  </details>

- **2026-11-30** — Chen Xun, Xuefeng Chen, Linbo Zhai et al. — [GT-VLM: Learning to Reason and Act with Geometry Tokens](http://arxiv.org/abs/2611.41145v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models achieve strong semantic understanding but still struggle with spatial reasoning. Recent approaches address this gap by incorporating pretrained 3D geometric priors. We introduce GT-VLM, which organizes these priors to jointly expose local spatial structure and global scene context for reasoning. Our tokenizer integrates multi-level geometry through DPT refinement and a native-feature bypass to form spatially compressed local tokens, while separately adapting camera and reg...
  </details>

- **2026-11-30** — Omar Yahia, Xuran Zhou, Aaryan Gupta et al. — [Tracing LLM Bias across Training: an Empirical Study on Bias Emergence, Training Configurations, and Mechanisms](http://arxiv.org/abs/2611.41054v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have been widely reported to exhibit social biases. While substantial work has studied how to evaluate or mitigate bias after training, how different biased behaviors arise, evolve, and are mechanistically shaped during LLM training remains underexplored. In this work, we present a systematic empirical study on LLM biases across pre-training, mid-training, and post-training, examining bias emergence, the effects of training configurations, and underlying mechanisms. ...
  </details>

- **2026-11-30** — Filip Wolf, Blaž Rolih, Luka Čehovin Zajc — [Towards True Multispectral Vision-Language Models for Earth Observation](http://arxiv.org/abs/2611.40970v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) are highly attractive for Earth Observation (EO), where labeled data are scarce and tasks are diverse, as they allow downstream tasks to be specified in natural language. However, general-purpose VLMs such as dino.txt operate only on RGB inputs, ignoring the rich spectral information captured by EO sensors. Moreover, we show that existing multispectral (MS) EO VLMs perform no better with MS than with RGB inputs alone. To address this, we propose LEO, a multispectral...
  </details>

- **2026-11-30** — Issa Nakatsuka, Masayoshi Kubo — [Asymmetric Activations Keep Sinking Preactivations: A Mechanism of Plasticity Loss in MLPs and CNNs, with the kunekune Activation](http://arxiv.org/abs/2611.40882v1)
  <details><summary>📄 Abstract</summary>
  Three phenomena known in continual learning (the negative shift of preactivations, the decline of activation derivatives, and the linearization of units) are connected by a single mechanism. Each time a task is learned, the readout aligns with the current task, and at the next switch this alignment produces a gradient that lowers the mean of the preactivation. This gradient is carried by the paths of the input mean, the bias, and the upstream that moves with learning; with asymmetric activations...
  </details>

- **2026-11-30** — Bowen Yang, Ruizhe Yang, Xinke Lyu et al. — [EgoMIP: Learning Multi-Level Interaction Priors for Robot Manipulation](http://arxiv.org/abs/2611.40708v1)
  <details><summary>📄 Abstract</summary>
  Human egocentric videos provide rich observations of object interactions and environmental changes, yet embodiment differences make such experience difficult to transfer directly into robotic control. We introduce EgoMIP, a unified framework that learns multi-level interaction priors by combining transferable visual foresight with embodiment specific contact learning. Leveraging public and in-house egocentric videos, EgoMIP constructs interaction-aware world supervision through task alignment, c...
  </details>

- **2026-11-29** — Rui Wang — [Decision-Observable Reinforcement Learning: Priced Audits, Verified Outcomes, and Certified Memory](http://arxiv.org/abs/2611.40092v1)
  <details><summary>📄 Abstract</summary>
  Many sequential decisions depend on hidden facts cued long before the decision, and the outcome that matters can be checked only at a cost. We formalize decision-observable reinforcement learning (DORL). The learner sees a free but possibly biased proxy, can buy audits that reveal hidden events during an episode, and can buy a verifier that reveals the outcome afterwards. It pays for every episode, audit, and label, and returns a policy with a certificate on its regret against the best full-hist...
  </details>

- **2026-11-29** — Francisco G. Montoya, Ahmad H. Eid — [Symmetrical components in the geometric algebra of $\mathbb{R}^6$: modal planes, the discrete Fourier rotor and the conjugate coupling of three-phase operators](http://arxiv.org/abs/2611.39987v1)
  <details><summary>📄 Abstract</summary>
  Modelling and simulation of unbalanced three-phase systems require a distinction between transforming signal coordinates and approximating system operators. We formulate this distinction through Fortescue's symmetrical components in the real geometric algebra $\mathcal{G}_{6,0}(\mathbb{R})$. The cyclic phase shift and an orthogonal complex structure jointly determine three modal planes and their sequence projectors. An explicit frame-alignment rotor lifts the realified three-point discrete Fouri...
  </details>

- **2026-11-29** — Pavan Komireddy — [Offline Cross-Tokenizer Distillation on a UTF-8 Byte Clock at Zero Teacher VRAM](http://arxiv.org/abs/2611.39489v1)
  <details><summary>📄 Abstract</summary>
  Cross-tokenizer knowledge distillation (CTKD) transfers knowledge across incompatible vocabularies, yet logit methods require online teacher GPU memory or large cached logit tables. We study offline hidden-state distillation on a UTF-8 byte clock at 0.00 GiB teacher VRAM and zero inference overhead, comparing discrete boundary alignment (StepAlign, $H=0$) against causal Laplace-Fourier wave smoothing (WaveDistill, $H>0$) across 98 controlled runs plus a 32-byte zero-overlap test split. Distillin...
  </details>

- **2026-11-29** — Jinyuan Hu, Yifan Shen, Yichang Jian et al. — [UEC-Bench: Benchmarking Unspecified Entity Consistency in Multi-Shot Video Generation](http://arxiv.org/abs/2611.39393v1)
  <details><summary>📄 Abstract</summary>
  Generating coherent multi-shot videos requires more than following textual instructions: visual content must remain consistent across the whole sequence, even when it is not explicitly specified in the prompts. Yet, existing evaluations largely focus on prompt-specified content, and the consistency of unspecified entities that emerge during generation still lacks automatic, entity-level evaluation. In this paper, we introduce UEC-Bench (Unspecified Entity Consistency Benchmark), a benchmark for ...
  </details>

- **2026-11-29** — Li He, Jiaxian Guo, Yaqing Wang et al. — [Ultra-DPO: Reimagining LLM Alignment as a Semi-Supervised Task](http://arxiv.org/abs/2611.39347v1)
  <details><summary>📄 Abstract</summary>
  Direct Preference Optimization (DPO) offers a streamlined one-stage alternative to Reinforcement Learning from Human Feedback (RLHF). However, our theoretical analysis reveals a structural distinction between the two: DPO and RLHF optimize alignment on different data distributions with different supervision sources. Specifically, DPO learns from ground-truth human preferences but within the off-policy support of an offline dataset, while RLHF optimizes on the on-policy rollouts but learns from p...
  </details>

- **2026-11-29** — Sami Wolf, Sergei Kudriashov, Dmitry Vaintrob — [Retokenization Reveals the Gap Between Semantics and Behavior](http://arxiv.org/abs/2611.39274v1)
  <details><summary>📄 Abstract</summary>
  Language models are trained under a deterministic canonical tokenization, yet every byte string admits exponentially many non-canonical token sequences that decode to it. Although such sequences never occur during training, models exhibit partial invariance to them, and in some settings, such as character-level word games, non-canonical inputs even improve accuracy. This invariance is nevertheless fragile: byte-identical prompts can induce divergent behavior, and adversarial tokenizations were f...
  </details>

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


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 69 papers

- **2026-11-30** — Nasma Chaoui, Richard Khoury — [QFrBLiMa: a Quebec French Benchmark of Regional Linguistic Markers](http://arxiv.org/abs/2611.41884v1)
  <details><summary>📄 Abstract</summary>
  Recognizing regional linguistic variation is essential for developing language technologies that account for the diversity of language use. We introduce QFrBLiMa, a contrastive benchmark for evaluating the recognition of documented regional associations of linguistic markers in Quebec French and Metropolitan French. Grounded in the Grand dictionnaire terminologique, it comprises 1,205 sentence pairs covering 241 linguistic markers across 12 thematic categories. We evaluate two widely used classi...
  </details>

- **2026-11-30** — Tobias Möltner, Peter Manzl, Sebastian Weyrer et al. — [Perception Before Simulation: Sketch-Based Generation of Multibody Simulation Code With Vision Language Models](http://arxiv.org/abs/2611.41871v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can generate multibody simulation models from textual descriptions, but for complex mechanical systems these descriptions become lengthy and error-prone, whereas a sketch conveys the same mechanical system compactly. This study investigates whether Vision Language Models (VLMs) can generate physically correct multibody simulation code directly from sketches of mechanical models. In an automated closed-loop benchmark, 23 parameterized mechanical models are rendered as...
  </details>

- **2026-11-30** — Liu Liu, Xihan Ma, Lulu Cao et al. — [HoloMotion-2 Technical Report](http://arxiv.org/abs/2611.41643v1)
  <details><summary>📄 Abstract</summary>
  Achieving general purpose humanoid control requires moving beyond rigid, single format tracking interfaces to serve diverse upstream systems, from teleoperators and motion planners to high level embodied agents. This calls for a universal wholebody controller capable of executing any command spanning spatially and temporally sparse pose targets, task level goals, and ultimately multimodal instructions such as natural language. However, mapping such under-specified commands to physically viable w...
  </details>

- **2026-11-30** — Abdullah Hashmat — [OOD Generalization using Confidence Aware Multi-Teacher Knowledge Distillation](http://arxiv.org/abs/2611.41533v1)
  <details><summary>📄 Abstract</summary>
  Our project explores the challenge of OOD generalization in student models for two dominant cues -texture and shape- which often limit generalization in cue-conflict scenarios or under distributional shifts during image classification. We propose a multi-teacher single-student knowledge distillation framework where each teacher model is explicitly biased towards a specific visual cue. By combining the strengths of diverse architectures, such as Convolutional Neural Networks (CNNs) for texture, V...
  </details>

- **2026-11-30** — Jingzhi Hu, Xinyuanmeng Yao, Yuntao Wang et al. — [Retrofitting Multi-Agent Systems for Harsh Communication Environments via Latent Dynamics Prediction](http://arxiv.org/abs/2611.41454v1)
  <details><summary>📄 Abstract</summary>
  Mobile multi-agent systems (MAS) overcome the partial observability of individual agents by communicating their local states through data packets over wireless links. Under severe interference and mobility-induced intermittent connectivity in harsh environments, communication may suffer extreme packet loss or even adversarial manipulation, cutting agents off from timely teammate information, misleading their decisions, and breaking down collaboration. We propose Herald, a lightweight neural modu...
  </details>

- **2026-11-30** — Sophia Y. Liu, Xiang Li — [BioMed Harness: A Traceable, Self-Improving Agentic Platform for Liquid-Biopsy Biomarker Discovery and Patient Data Analytics](http://arxiv.org/abs/2611.41288v1)
  <details><summary>📄 Abstract</summary>
  Objective: To build a traceable multi-agent platform for breast-cancer liquid-biopsy research that supports biomarker discovery, evidence-grounded interpretation, controlled execution, and measured self-improvement of its own workflow.   Methods: Biomarker-discovery agents coordinate modality-specific preprocessing, candidate screening, sparse modeling and evidence-based interpretation. A knowledge system combines a large-language-model wiki with keyword, vector and graph retrieval. A harness ma...
  </details>

- **2026-11-30** — Xiaokun Yang, Jian Liang, Anda Cheng et al. — [From Textual Outputs to Probabilistic Signatures: Robust Black-Box Model Ownership Verification](http://arxiv.org/abs/2611.41162v1)
  <details><summary>📄 Abstract</summary>
  The substantial computational resources required to train large language models (LLMs) make them valuable intellectual property, raising concerns about model theft and unauthorized deployment. Fingerprinting provides a practical approach to ownership verification by determining whether a suspicious model is derived from a protected source model. However, existing black-box methods often fail to provide reliable verification, as textual signals are unstable under stochastic sampling. This issue i...
  </details>

- **2026-11-30** — Jia Zhang, Tengfei Ma, Chengrui Xiang et al. — [Biomedical Evidence Conflicts: A Dataset and Benchmark for Multi-Source Question Answering](http://arxiv.org/abs/2611.41125v1)
  <details><summary>📄 Abstract</summary>
  Navigating biomedical research requires synthesizing primary studies that frequently yield divergent conclusions, yet existing multi-source benchmarks largely assume consistent evidence and overlook reasoning reliability under conflict. To systematically evaluate how reliably large language models (LLMs) reason over conflicting scientific evidence, we construct a large-scale structured dataset of 88,617 question-evidence instances across 296,348 PubMed records, annotated with four fine-grained e...
  </details>

- **2026-11-30** — Anna Penzkofer, P. Michael Furlong, Constantin Ruhdorfer et al. — [CORA: Cognitive Representations for Recurrent Episodic Memory in Reinforcement Learning](http://arxiv.org/abs/2611.40967v1)
  <details><summary>📄 Abstract</summary>
  Effective episodic memory remains a challenge for agents operating in complex, partially observable environments. We present CORA: a cognitive representation agent that addresses this issue with a neuro-symbolic encoding, enabling a recurrent episodic memory unit. CORA encodes local observations into a compact neuro-symbolic representation inspired by cognitive maps found in the brain, enabling structured generalization while retaining human-interpretable concepts. Instead of training recurrent ...
  </details>

- **2026-11-30** — Pinhan Fu, Xianda Guo, Qian Zhou et al. — [GWMDriveVLA: A Comprehensive Benchmark for Driving Vision-Language-Action Models](http://arxiv.org/abs/2611.40897v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving, bringing the world knowledge and reasoning of large vision-language models to safety-critical trajectory planning, yet their reliability when cameras blur, darken, or compress remains poorly understood. It is unclear which design choices yield both accuracy and robustness, as methods differ in inputs, training recipes, and evaluation code, while clean benchmark scores reveal little about performance ...
  </details>

- **2026-11-30** — Ruixiang Zhang, Zinan Zhou, Yezhuo Zhang et al. — [Teaching Pretrained Language Models to Abstain on Unseen Radio Signals via Complementary Candidate Lists](http://arxiv.org/abs/2611.40870v1)
  <details><summary>📄 Abstract</summary>
  Open-set radio signal recognition requires classifying known modulation schemes while abstaining on unseen types. One of the main challenges lies in a fundamental supervision gap: when training, model selection, and calibration access only known classes, no example directly supervises rejection of unseen categories, leaving closed-set classifiers prone to overconfident errors and split-dependent collapses. To address this, we propose OSCAL (Open-Set Candidate-conditioned Abstention Learning), an...
  </details>

- **2026-11-30** — Weizhi Zhang, Wei-Chieh Huang, Yueqing Liang et al. — [JARVIS-Bench: Benchmarking Personal Intelligence Agents on Long-Horizon Real-User Daily Traces](http://arxiv.org/abs/2611.40844v1)
  <details><summary>📄 Abstract</summary>
  Personal intelligence agents aim to support users across daily-life tasks by learning their preferences, routines, needs, and emotional states from long-term interaction. They are expected to anticipate user needs, surface help proactively, and infer preferences a user has never explicitly articulated. Existing benchmarks for LLM personalization lack real user data spanning extended periods across various domains in real-world agentic settings, and typically reduce personalization to simplified ...
  </details>

- **2026-11-30** — Xiaoqian Zhang, Xing Zhang — [CMED: Adaptive Fusion of Geometric and Learned Depth for Instrument-Scaled Endoscopy](http://arxiv.org/abs/2611.40751v1)
  <details><summary>📄 Abstract</summary>
  Geometric reconstruction and pretrained multi-view depth networks provide complementary evidence about endoscopic surfaces, but differences in depth scale and scene-dependent errors make them difficult to combine. We present CMED, a pipeline that aligns a correspondence-based geometric depth map with a VGGT prediction through a robust multiplicative scale, predicts a single fusion weight per reference image, and recovers millimeter scale from an annotated instrument of known size. The fusion gat...
  </details>

- **2026-11-30** — Olivier Las Vergnas — [Claiming to Detect AI-Written Texts: An Already Obsolete Conception of Working with LLMs? -Extended Bilingual Research Edition (L'Esprit d'Archim{è}de, 2026, 16)](http://arxiv.org/abs/2611.40748v1)
  <details><summary>📄 Abstract</summary>
  When post hoc AI-text detectors are used to assess intellectual work, the issue is not merely the reliability of their classifications but the relevance of the conception of text production underlying their use. This article argues that this conception, centred on textual provenance, is already obsolete as a general framework for understanding human-LLM collaboration. Drawing on a previously developed framework distinguishing three regimes of generative AI use (prosthesis, orthesis and auxesis),...
  </details>

- **2026-11-30** — Zhaoyuan Gu — [Toward Robust, Contact-aware, and Autonomous Humanoid Loco-manipulation](http://arxiv.org/abs/2611.40646v1)
  <details><summary>📄 Abstract</summary>
  Humanoid robotics is advancing at an unprecedented pace, raising public expectations that robots may soon operate in human-centered environments and relieve people from dull, dirty, and dangerous tasks. Yet this promise remains limited by a persistent gap between the laboratory demonstrations and the reliability required for real-world deployment. To operate beyond controlled settings, humanoid robots must withstand unexpected disturbances and reason through uncertain contact. These challenges a...
  </details>

- **2026-11-30** — Xiaohe Bo, Xueyang Feng, Rui Li et al. — [Need-Aware Multi-Objective Reinforcement Learning for Emotionally Intelligent LLM Agents](http://arxiv.org/abs/2611.40462v1)
  <details><summary>📄 Abstract</summary>
  In emotional support conversations, user needs are dynamic, shifting across turns between emotional soothing, cognitive guidance, and their combinations. Existing methods often optimize a single user-state objective, such as emotional relief or cognitive growth, making it difficult to capture such need shifts. In this paper, we formulate emotional support dialogue as a need-aware multi-objective optimization problem, where agents learn to generate responses that balance multiple support objectiv...
  </details>

- **2026-11-30** — Sowmya Bhatraju, Pavan Ghantasala, Yu Lin Tai et al. — [Sales Forecasting Using High-Performance Computing](http://arxiv.org/abs/2611.40412v1)
  <details><summary>📄 Abstract</summary>
  This paper aims to improve inventory management and assortment planning of a national retailer through reliable and efficient sales forecasting. It builds on the "bottoms-up approach" model currently used by the company by creating a robust regression model with optimal interaction terms, feature engineering, and hyper-parameter tuning using high-performance computing. Exploratory data analysis was performed on three categories of data (batteries, brakes, and filters), which provided information...
  </details>

- **2026-11-30** — Hejian Sang — [Everything Is a Commit: git-harness, a Git-Native Coding Agent Harness](http://arxiv.org/abs/2611.40368v1)
  <details><summary>📄 Abstract</summary>
  Production coding agent harnesses routinely reinvent five subsets of version control: session trees, file snapshots, context compaction, subagent worktrees, and memory folders. Because these subsystems live in separate logs and mutable directories, rewinding files desynchronizes conversation history and rewriting prefixes invalidates KV-caches. We present git-harness, an open-source, zero-dependency coding agent harness that builds directly on Git's object model and plumbing. Every turn, workspa...
  </details>

- **2026-11-30** — Hanxiao Jiang, Chenhao Hong, Qinxi Yu et al. — [Pixel Code Policy: Discovering Simple Visuomotor Programs from Demonstrations](http://arxiv.org/abs/2611.40331v1)
  <details><summary>📄 Abstract</summary>
  Learning from demonstrations has enabled robots to perform complex, contact-rich manipulation, largely through neural visuomotor policies. But are neural networks absolutely necessary at inference time? Recent agentic approaches offer alternatives: online agents reason flexibly but incur high inference latency, while code-based approaches often rely on predefined perception and control interfaces. We introduce Pixel Code Policy, an imitation learning framework that uses coding agents to discover...
  </details>

- **2026-11-29** — Bryan Gao, Ce Zhang, Bojiang Jin et al. — [ViRA: Agentic Recovery for Robust Video Understanding under Corruption](http://arxiv.org/abs/2611.40115v1)
  <details><summary>📄 Abstract</summary>
  Video understanding models have achieved strong performance on clean, high-quality inputs, yet their robustness to real-world video degradations remains underexplored. In practice, videos are frequently affected by blur, noise, low illumination, haze, occlusion, and other spatially or temporally varying degradations that can obscure critical visual evidence and substantially impair downstream reasoning. Moreover, such degradations are often heterogeneous and localized, making uniform restoration...
  </details>

- **2026-11-29** — Tanay Patel, Xuelong An, Chen Chen — [Are ECG Foundation Models Always Better? A Study of Heart Failure Risk Prediction and Fairness](http://arxiv.org/abs/2611.40104v1)
  <details><summary>📄 Abstract</summary>
  ECG foundation models which leverage self-supervised learning (SSL), can learn data-efficient, transferable representations from large-scale unlabelled ECG recordings to enable strong performance across a wide range of cardiac disease diagnostic tasks. However, few studies have explored the benefits of using foundation models for risk prediction tasks or whether they can improve demographic equity in these more challenging, yet clinically important, settings. To our knowledge, we present the fir...
  </details>

- **2026-11-29** — Zhiyin Tan, Jennifer D'Souza, Sören Auer — [Diagnosing the Limits of Large Language Models for Structured Scientific Evidence Extraction](http://arxiv.org/abs/2611.40039v1)
  <details><summary>📄 Abstract</summary>
  Scientific evidence is predominantly communicated through unstructured articles, while many downstream workflows require structured representations of study populations, variables, methods, and quantitative findings. Large language models (LLMs) offer a promising route toward automating this transformation, yet their reliability in constructing schema-constrained evidence records from parsed scientific full texts remains insufficiently understood. Evidence synthesis is a representative use case ...
  </details>

- **2026-11-29** — Marco Pirazzini, Robert Tjarko Lange — [Discovering Practical Algorithms for Least Squares using Language Models](http://arxiv.org/abs/2611.40024v1)
  <details><summary>📄 Abstract</summary>
  Least squares is a central problem in scientific computing with applications across many domains such as the natural and social sciences. The design and implementation of state-of-the-art algorithms for solving least squares are often based on worst-case theoretical analysis and tailored to provide numerically stable solutions. These principles are often too conservative in real-world settings, incurring severe runtime slowdowns. Manually designing per-use-case algorithm implementations, on the ...
  </details>

- **2026-11-29** — Diya Narayanan — [Agreement With Humans Is Not a Property of the Judge](http://arxiv.org/abs/2611.39969v1)
  <details><summary>📄 Abstract</summary>
  LLM judges are commonly evaluated by correlating their scores with human ratings. This correlation is often interpreted as evidence of how well the judge evaluates outputs. Using the two annotator panels SummEval (Fabbri et al., 2021) released over the same 1,600 summaries, one judge's scores correlate 0.43-0.61 with the three experts and only 0.03-0.07 with the five crowdworkers. The crowd panel is not noise: a three-expert panel predicts it no better than the judge does, and scaling the judge ...
  </details>

- **2026-11-29** — Vijay John, Chan-Jin Chung — [Semantically Disentangled Attention for Multi-Camera Road Segmentation under Missing Camera Conditions](http://arxiv.org/abs/2611.39878v1)
  <details><summary>📄 Abstract</summary>
  Road surface segmentation is an important perception task for autonomous racing that requires robust perception with low latency and memory requirements. To achieve robust semantic segmentation accuracy, multiple cameras are used within a multi-camera sensor fusion formulation. However, existing multi-camera methods assume that both cameras are always available during training and inference. This assumption is not guaranteed in autonomous racing, as camera failure due to adverse environmental or...
  </details>

- **2026-11-29** — Shuo Yang, Xinran Zheng, Jinfeng Xu et al. — [Multi-Agent System for Orchestrating Retrieval and Multimodal Reasoning in Cloud Environments](http://arxiv.org/abs/2611.39755v1)
  <details><summary>📄 Abstract</summary>
  Intelligent reasoning services in cloud environments increasingly support knowledge-intensive tasks such as multimodal generation and fact-checking. While large language models have greatly improved individual reasoning capability, existing systems often rely on single-agent designs and fixed inference pipelines, which are brittle under unreliable retrieval and partial execution failures. In this paper, we propose OR$^2$-MAS, a retrieval-augmented multi-agent framework designed to improve the ro...
  </details>

- **2026-11-29** — Shuiyin Liu, Amin Sakzad — [Concrete Cryptanalysis of the Permuted Reed--Solomon Pseudorandom Code for LLM Watermarking](http://arxiv.org/abs/2611.39688v1)
  <details><summary>📄 Abstract</summary>
  Pseudorandom error-correcting codes (PRCs) give undetectable and robust watermarks for large language models (LLMs). To our knowledge, the permuted Reed--Solomon code (PRSC) is the most robust PRC against worst-case edits, and its security rests on an asymptotic conjecture that has not been tested at deployable sizes. We give a keyless distinguisher for PRSC that counts the symbols at which two responses agree, a count that the secret permutations leave unchanged. We derive the exact distributio...
  </details>

- **2026-11-29** — Rui Zhao, Bin Shi, Bo Dong — [Towards Robust Adaptation of Graph Foundation Models under Label Noise](http://arxiv.org/abs/2611.39660v1)
  <details><summary>📄 Abstract</summary>
  Graph foundation models (GFMs) have shown promising transferability across tasks, but adapting them to downstream settings still relies heavily on fine-tuning. Under label noise, however, adaptation becomes particularly challenging: GFMs cannot reliably detect corrupted labels before adaptation, yet direct supervised fine-tuning on noisy data may distort the useful priors learned during pre-training. To address this issue, we propose Prototype-calibrated Adaptation with Collaborative Tuning (PAC...
  </details>

- **2026-11-29** — Taiyi Wang, Sian Gooding, Florian Hartmann et al. — [A Subgoal-driven RL Framework for Improving Long-Horizon Web Agents](http://arxiv.org/abs/2611.39550v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM)-based agents have emerged as powerful autonomous controllers for digital environments, spanning mobile interfaces, operating systems, and web browsers. Web navigation, for example, demands handling dynamic content and long action sequences, making it a particularly complex task. Existing LLM-backed agents exhibit weakened long-horizon planning abilities during RL fine-tuning, where sparse and delayed rewards from terminal Outcome Reward Models (ORMs) make it difficult ...
  </details>

- **2026-11-29** — Kai Lu, Chenyang Ma, Ioannis Havoutis et al. — [KitchenVLM: Vision-Language Corrections for Robotic Execution of Human Tasks](http://arxiv.org/abs/2611.39507v1)
  <details><summary>📄 Abstract</summary>
  In this paper, we present KitchenVLM, a multimodal framework for generating and optimizing executable robot actions from human instructional videos. While recent advances in video understanding and step generation have shown promising results, translating these steps into robot-executable actions remains challenging, particularly for complex, long-horizon tasks such as those in kitchen environments. These challenges arise from domain discrepancies between human videos and robotic settings, as we...
  </details>

- **2026-11-29** — Oran Kelly, Anastasios Kementsietsidis, Chrysovalantis Anastasiou et al. — [Humanity's First Exam: Measuring the Reliability Floor of LLMs](http://arxiv.org/abs/2611.39374v1)
  <details><summary>📄 Abstract</summary>
  Frontier Large Language Models (LLMs) now achieve breakthrough-level performance across domains such as mathematics, programming, and science. However, these same models can still occasionally fail on elementary tasks that humans can easily solve. We argue this is a byproduct of modern evaluation design. Standard benchmarks typically measure the "ceiling" capability of models via single-shot (pass@1) or multi-sample (pass@k) accuracy on increasingly specialized tasks, hiding deficits in floor re...
  </details>

- **2026-11-29** — Sung Yun Lee, Eunyoung Park, Sinwoo Kim et al. — [Accurate non-iterative phase retrieval for time-resolved coherent diffraction imaging at X-ray free electron lasers](http://arxiv.org/abs/2611.39181v1)
  <details><summary>📄 Abstract</summary>
  Time-resolved coherent diffraction imaging (CDI) with ultrashort, ultraintense X-ray pulses from X-ray free-electron lasers (XFELs) has enabled the ultrafast tracking of non-equilibrium nanoscale dynamics in various materials, opening a new horizon in ultrafast science. However, current studies rely heavily on extensive human effort to retrieve the phases of single-pulse diffraction patterns, a critical bottleneck as research is accelerated by high-repetition-rate XFELs and large language models...
  </details>

- **2026-11-29** — Kuancheng Wang, Seungho Yeom, Yuheng Zhi et al. — [RoboRAM: Random-Access Memory for Robots under Task-Progress Shifts](http://arxiv.org/abs/2611.39179v1)
  <details><summary>📄 Abstract</summary>
  Robots in shared workspaces must handle other agents, who may undo completed steps of a task or complete upcoming ones. Memory policies learned by imitation degrade sharply under such task-progress shifts, and demonstrating them is labor-intensive, as shifts in either direction at any timestep form a combinatorial space. Our key insight is that such shifts need not be demonstrated, since each moves the scene to a point of the episode that the robot has already observed or can predict, so the rob...
  </details>

- **2026-11-28** — Sina Heydari, Amirreza Abbasi, Mohsen Hooshmand et al. — [Towards Explainability with a Multi-Branch Gated and Cross-Attention Hybrid Rating Predictor Recommender System](http://arxiv.org/abs/2611.39145v1)
  <details><summary>📄 Abstract</summary>
  While recommender systems that combine collaborative embeddings with side features have achieved strong results on rating prediction, there remains a gap in improving prediction accuracy and robustness to sparse rating matrices, along with a need to explain how much each source contributes to a given prediction. To address these challenges, we propose a two-stage approach evaluated on MovieLens 100K and 1M. In the first stage, a Collaborative Attention Autoencoder (CAAE) learns user and movie em...
  </details>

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


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 25 papers

- **2026-11-30** — Ziyuan Wang, Genliang Zhu, Xiaobo Chen et al. — [Remote MCP Endpoints After the Stateless Revision: Compatibility and Protocol-Era Transitions](http://arxiv.org/abs/2611.41880v1)
  <details><summary>📄 Abstract</summary>
  We measure protocol-era behavior among registry-listed remote Model Context Protocol (MCP) endpoints after the 2026-07-28 stateless revision removed the initialization handshake. We probe a fixed random panel of 1,000 eligible Official MCP Registry entries on 2026-10-24 and 2026-11-24 with one modern server/discover request and one legacy initialize request, without credentials or tool invocation. We classify the evidence exposed by each selected endpoint as legacy-observed-only, dual-era, moder...
  </details>

- **2026-11-30** — Stavros Anangou, Christoph Salge — [In Search of Machine Normativity: Towards an Approach to Study Normativity in Large Language Models](http://arxiv.org/abs/2611.41836v1)
  <details><summary>📄 Abstract</summary>
  As large language models (LLMs) and other AI systems are integrated into institutions, their individual behaviour no longer explains what they do collectively, whether political bots influence elections or pricing algorithms tacitly collude. Norms are a key ingredient for understanding and steering the emergent behaviour of AI and human-AI collectives, but existing definitions are poorly suited to the task. As Westra et al. (2024) argue for animals, prevailing definitions presuppose a human norm...
  </details>

- **2026-11-30** — Jiahuizi Luo, Thomas Bäck, Niki van Stein — [Explanation-Guided Evolution of LLM-driven Feature Engineering](http://arxiv.org/abs/2611.41572v1)
  <details><summary>📄 Abstract</summary>
  Large language models are increasingly used as evolutionary variation operators to write feature-engineering programs for tabular data. The state-of-the-art method, LLM-FE, shows the LLM only the code and score of earlier programs, so the search never learns which of the generated features the downstream model actually uses. We present SHAPEvo-FE, a (mu+lambda) evolution strategy in which TreeSHAP attributions of the fitted model are turned into a short feedback report that labels each generated...
  </details>

- **2026-11-30** — Piotr Kubaty, Hanna Blazhko, Adam Wróbel et al. — [Vision Transformers Through the Looking Glass: Seeing at Pixel Resolution with Frozen Weights](http://arxiv.org/abs/2611.41047v1)
  <details><summary>📄 Abstract</summary>
  Vision Transformers see an image through a coarse grid of patches, so much of the fine structure their weights have learned stays hidden in their attention, features and attributions. We introduce SeeFine, a training-free way to read a frozen ViT at pixel resolution by changing only how the network is executed. It applies the unchanged patch embedding at every pixel and connects the resulting shifted copies of the patch grid through one shared class token, whose share of attention is preserved b...
  </details>

- **2026-11-30** — Qinglong Zhang, Yun Liu, Yunjia Xi et al. — [Youtu-VL 2.0: Unlocking Native Multimodal Intelligence with Modality-Aware Capacity, Routing, and Memory](http://arxiv.org/abs/2611.40926v1)
  <details><summary>📄 Abstract</summary>
  We introduce Youtu-VL 2.0, a native multimodal Mixture-of-Experts architecture, and pre-train Youtu-VL2.0-32B-A4B-Base on this design. Visual features from a Qwen3-VL vision transformer enter a shared autoregressive decoder that interleaves KDA and gated DSA layers at a 3:1 ratio. The backbone pairs fixed-size recurrent states with sparsely attended, latent-compressed key-value caches, and four-stream Gated Residual connections regulate information flow across depth. To balance cross-modal fusio...
  </details>

- **2026-11-30** — Fedor Rodionov, Christian Stippel, Michael Birsak et al. — [Adversarial Procedural Modeling: Learning Programs for Building Interiors](http://arxiv.org/abs/2611.40922v1)
  <details><summary>📄 Abstract</summary>
  We propose Adversarial Procedural Modeling (APM): a framework in which a Generator Agent uses a language-model backend to write and revise a reusable probabilistic program rather than construct each 3D scene through individual placement instructions. The generator runtime executes the probabilistic program via an interpreter and can generate a wide variety of scenes through random sampling. A separate Discriminator Agent writes code that checks generated batches of 3D scenes against constraints ...
  </details>

- **2026-11-30** — Nicholas Mesa-Cucalon, Yinong Oliver Wang, Ting-Yao Hu et al. — [Do VLMs Answer Without Looking? Quantifying Language Prior Bias via Shapley Attribution](http://arxiv.org/abs/2611.40609v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language Models (VLMs), despite strong benchmark performance, suffer from an implicit yet critical issue: VLMs can shortcut to answers dictated by language prior statistics rather than the actual visual evidence, a phenomenon known as Language Prior Bias that leads to answers that overlook the visual input and undermines the trustworthiness of VLMs. Existing diagnostic methods detect this bias at the benchmark or modality level, but they do not quantify, token by token, how much each inpu...
  </details>

- **2026-11-29** — Akash Pandey, Addrish Roy, Kanisha Shah et al. — [Explainability-Guided History Distillation for Efficient Sequential Recommendation](http://arxiv.org/abs/2611.40045v1)
  <details><summary>📄 Abstract</summary>
  Sequential recommendation models, spanning self-attention based Transformer architectures to state-space models, rely on processing complete interaction histories, incurring inference costs that scale with sequence length. While efficient attention variants and heuristic truncation mitigate this computational footprint, they overlook internal model attribution signals and neglect the efficiency gains achievable by distilling the raw interaction sequence itself. To bridge this gap, we propose exp...
  </details>

- **2026-11-29** — Lecheng Zhang, Yuhao Yang, Stan Z. Li — [Do single-cell foundation models need 512 dimensions for one number?](http://arxiv.org/abs/2611.40040v1)
  <details><summary>📄 Abstract</summary>
  Single-cell foundation models represent counts through high-dimensional value embeddings or ranked feature tokens. We asked how many dimensions counts need and what the network computes. In a controlled Transformer, a four-dimensional value track separated from a wide gene-identity backbone retains nearly all masked-prediction net gain, and an affine value encoder replaces pretrained value curves with little transfer loss. Across cohorts, clamping detected-gene values retains most gain in annota...
  </details>

- **2026-11-29** — Lecheng Yan, Jianze Lin, Ben Pan et al. — [FACT: Feedback Attribution with Controlled Trajectories for Long-Horizon Artifact Agents](http://arxiv.org/abs/2611.39628v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon artifact agents transform persistent environments through many interdependent tool actions before receiving feedback on the completed artifact. This delayed and often subjective feedback makes it difficult to determine which earlier decisions improved the outcome and to turn that evidence into reliable policy updates. PPO and group-relative policy optimization methods such as GRPO assign rollout-level or group-relative advantages to sampled sequences; delayed terminal feedback and s...
  </details>

- **2026-11-29** — Zhuo Chen, Wenshuo Chen, Shaofeng Liang et al. — [Guessing or Looking? Visual Evidence Tracing and Anchoring for Whole-Slide Pathology VLMs](http://arxiv.org/abs/2611.39487v1)
  <details><summary>📄 Abstract</summary>
  Whole-slide pathology questions often hinge on local tissue patterns, such as those distinguishing ductal from lobular breast carcinoma. Models compress gigapixel slides into a few visual tokens. Answer accuracy alone gives little indication of which tissue regions influenced a prediction. PathSleuth uses Visual Evidence Tracing for visual attribution across tissue patches, eight compressed slots and the language model. We trace each slot to its patches through routing weights and test their inf...
  </details>

- **2026-11-28** — Michael Abraham, Nachi Avraham-Re'em — [Allocation under unknown overlaps: from resource consistency to maximum entropy](http://arxiv.org/abs/2611.39064v1)
  <details><summary>📄 Abstract</summary>
  A divisible resource is associated with several agents. Often only the individual proportions are known but not their overlaps, as in O'Neill's (1982) simple claims problem, credit attribution, and the museum-pass problem. How should the resource be divided based on the individual proportions, when the full-information benchmark divides each unit equally among its associated agents?   In bankruptcy problems, Aumann and Maschler (1985) derived the Talmud rule by bilateral consistency, which reduc...
  </details>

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


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 2 papers

- **2026-11-27** — Rouqaiah Al-Refai, Prashant Chandra, Aditya Naresh Patel et al. — [Linearized Face Representations for Open-Set Identity Unlearning](http://arxiv.org/abs/2611.37152v1)
  <details><summary>📄 Abstract</summary>
  Machine unlearning aims to remove the influence of selected training data without the computational cost of retraining a model from scratch. It has emerged as an important way to address data removal requests and to fulfill data-protection regulations. This is particularly relevant to face recognition systems, where models are trained on large-scale identity datasets to learn highly discriminative, nonlinear face embeddings, making targeted modifications to identity information difficult. Previo...
  </details>

- **2026-11-27** — Xinghao Li, Chenchen Tan, Youyang Qu et al. — [CAUSE: Context-Anchored State Editing for Modality-Consistent Multimodal Unlearning](http://arxiv.org/abs/2611.37104v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) can disclose memorized factual associations through both visual evidence and textual query information. Achieving modality-consistent forgetting remains a fundamental challenge in multimodal unlearning, as suppressing target knowledge through one modality does not necessarily prevent its recovery through another. Moreover, the entanglement of target and retained knowledge in shared representations complicates selective forgetting. We propose CAUSE, Contex...
  </details>


### 📂 benchmark
*安全评测与基准 / Safety Benchmarks & Evaluation* — 1 papers

- **2026-11-25** — Su Myat Noe, Hisami Suzuki, Kouta Nakayama et al. — [Multimodal Safety Evaluation of Vision-Language Models in Japanese](http://arxiv.org/abs/2611.33789v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language Models (VLMs) are increasingly deployed in Japanese-language settings, yet multimodal safety evaluation has been largely English-centric. We extend the Multimodal Safety Test Suite (MSTS) of Röttger et al. (2025) to Japanese as the 12th language, contributing 320 machine-translated and post-edited cases with reference answers plus 82 culturally localized Japanese images. We introduce an evaluation framework that (i) extends MSTS's 3-class safety grouping with a 5-point scale that...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 5 papers

- **2026-11-29** — Shaoli Hu, Kaichen Zhou, Xuan Qi et al. — [Agentic Robotics: A Functional Perspective](http://arxiv.org/abs/2611.39572v1)
  <details><summary>📄 Abstract</summary>
  Agentic robotics studies how robots autonomously select and coordinate available capabilities to achieve goals, using interaction feedback to revise their behavior. Recent foundation models offer new ways to interpret goals, plan actions, and assess outcomes, but translating these abilities into effective physical behavior requires decisions grounded in the robot's observations, execution capabilities, and operating constraints. This survey investigates how recent robotic systems address this ch...
  </details>

- **2026-11-29** — Ane Zuñiga, Elinor Poole-Dayan — [Measuring Argument Salience in LLM Responses](http://arxiv.org/abs/2611.39363v1)
  <details><summary>📄 Abstract</summary>
  LLM responses to contested questions differ in editorial emphasis. A response can cover multiple viewpoints and be factually correct, and still be imbalanced through how much space each argument receives, where it appears, or how it is framed. We refer to this distribution of emphasis across arguments as argument salience. Existing evaluations measure which viewpoints a response includes or which stance it takes, but not argument salience. We introduce a measurement framework with three salience...
  </details>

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


### 📂 other
*其他安全相关 / Other Security-Related* — 186 papers

- **2026-11-30** — Caio Theodoro — [Estimating the agent actions that no log recorded: six conditions for capture-recapture over incomplete logs](http://arxiv.org/abs/2611.41784v1)
  <details><summary>📄 Abstract</summary>
  An audit of an AI agent starts from its log, and tamper evidence shows that a log was not altered, not that it is complete. Where no trusted counter numbers every action, the actions missing from every log can still be counted, by capture-recapture over several incomplete logs. Five pre-registered studies establish when that count can be relied on. In a live rig with two uncoordinated originators, whose telemetry relays are killed and restarted and where no loss is simulated, one estimator named...
  </details>

- **2026-11-30** — Junchen Liu, Wei Xiong, Ruofan Liang et al. — [Scaling Mixture-of-Experts Image Generators with Better Representations](http://arxiv.org/abs/2611.41781v1)
  <details><summary>📄 Abstract</summary>
  Sparse mixture-of-experts (MoE) architectures let language models grow to trillions of parameters while activating only 3-10% of them per token. Visual generators have not followed: most state-of-the-art models remain dense, and when experts are added while each token activates the same number of them, the gains eventually plateau. We call this the Sparsity Ceiling. The experts remain utilized, so routing collapse does not explain this plateau; instead, we argue that it stems from the semantical...
  </details>

- **2026-11-30** — Ruward A. Mulder — [The spacetime/matter-dichotomy in the early universe: conventionalist temptation through idealization](http://arxiv.org/abs/2611.41769v1)
  <details><summary>📄 Abstract</summary>
  Can the boundary between "spacetime" and "matter" be redrawn merely by changing mathematical representation? A striking case concerns the formal equivalences between f(R)-gravity and its Brans-Dicke scalar-tensor formulations - the (in)famous Jordan and Einstein frames. Under standard GR textbook coordinations, the theory's additional scalar degree of freedom is interpreted as representing spacetime curvature; after transformation to the Einstein frame, however, that same degree of freedom appea...
  </details>

- **2026-11-30** — Chengzhi Wang, Yuke Zhao, Zanyang Huang et al. — [WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation](http://arxiv.org/abs/2611.41757v1)
  <details><summary>📄 Abstract</summary>
  Evaluating embodied world models requires assessing physical plausibility, 3D geometry, and instruction-aligned behavior across diverse simulators, embodiments, and rollout modes. Existing benchmarks rely on fixed task sets or passive-video judges, which cannot generate new physics-verified tasks or reliably adapt them across incompatible model interfaces--where subtle setup or conversion errors can bias evaluation scores. Meanwhile, prior motion metrics discretize rollouts: action-chunk metrics...
  </details>

- **2026-11-30** — Hongjin Chen, Liangwei Qin, Shaojie Ren et al. — [Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](http://arxiv.org/abs/2611.41729v1)
  <details><summary>📄 Abstract</summary>
  Embodied navigation requires spatial reasoning to reach semantic goals, motivating world models that simulate future observations for planning. Yet current video world models often couple spatial state with visual appearance in pixel or latent rollouts, where mode collapse and limited cross-domain generalization remain persistent challenges. We introduce Navigation Code World Model (NavCWM), a training-free framework that decouples semantic path planning from visual rendering through executable ...
  </details>

- **2026-11-30** — Michał Czakon, Marco Niggetiedt, Johann Usovitsch — [Automatic amplitude generation with DiaGen](http://arxiv.org/abs/2611.41668v1)
  <details><summary>📄 Abstract</summary>
  DiaGen is a C++ program for automated multiloop amplitude generation with integrated identification of Feynman integral topologies. Given a user-defined quantum field theory model and a scattering process, the program generates compatible diagrams at a specified loop order, assigns fields and momentum routings, determines fermionic signs and combinatorial symmetry factors, and produces FORM-readable amplitudes for subsequent algebraic processing. The central feature is the construction of a symm...
  </details>

- **2026-11-30** — Aadi Palnitkar, Dmytro Kurdydyk — [Says Left, Reaches Right: Language and Action Diverge in a Hybrid VLA](http://arxiv.org/abs/2611.41640v1)
  <details><summary>📄 Abstract</summary>
  Interpretability methods can now read what a model will say before it says it. The Jacobian lens (J-lens) reads representations that its authors argue constitute a global workspace in LLMs. However, whether this workspace extends to physical action remains unclear. If a robot policy shares a workspace for words and actions, reading and editing its verbal representations should let us predict and steer its behavior. We test this in Galaxea G0.5, a vision-language-action model (VLA) that writes a ...
  </details>

- **2026-11-30** — Daniel J. Noh, Luis Morales-Navarro, Yasmin B. Kafai — [What Comes Next? Teens Learning About and Designing Markov Chains Through Unplugged AI Activities](http://arxiv.org/abs/2611.41631v1)
  <details><summary>📄 Abstract</summary>
  A Markov chain is a process that describes the probability of a future event based on the most recent event or sequence of events. Despite the foundational role of Markov chains in probabilistic modeling, now particularly relevant given the heightened attention towards generative language models, few efforts have addressed how young people can learn about them. Building on traditions of developing unplugged activities for computing education, we present a collection of five unplugged activities ...
  </details>

- **2026-11-30** — Rhys G. Evans, Siddhartha Mishra, Sam Van der Jeught — [PG-MCPM: Physics-Guided Multi-Carrier Phase Matching with Learned Depth for Single-Shot 3D Profilometry](http://arxiv.org/abs/2611.41609v1)
  <details><summary>📄 Abstract</summary>
  Single-shot fringe projection profilometry (SS-FPP) must recover depth from a single image, despite fringe ambiguity and the limited accuracy of depth networks. These limitations are addressed by combining multi-frequency, multi-orientation fringe encoding with a fine-tuned Depth Anything V2 network. The resulting image contains four superimposed fringes (two orientations and two periods), from which the network predicts a coarse metric depth map and the wrapped phase of each carrier. Subsequent...
  </details>

- **2026-11-30** — Marcin Anholcer, Maciej Bartkowiak, Bartłomiej Bosek et al. — [How long can a draft be fair? Picking orders that guarantee EFX for every Borda profile](http://arxiv.org/abs/2611.41596v1)
  <details><summary>📄 Abstract</summary>
  In a draft, agents take turns in a fixed order, and at each turn the current agent takes her favourite remaining item. Drafts are simple, transparent and need no preference reports. We ask which orders are fair \emph{whatever the preferences are}. Agents rank the $m$ items and value them by the Borda scores $m,m-1,\dots,1$, and envy is felt only along the edges of a graph $G$. An order is \emph{universal} if it yields an allocation that is envy-free up to any item (EFX) along every edge, for eve...
  </details>

- **2026-11-30** — Soubhik Kumar, Gabriella Toryk — [Inflationary Origins of Not-Quite-Primordial Black Holes](http://arxiv.org/abs/2611.41581v1)
  <details><summary>📄 Abstract</summary>
  Primordial Black Holes (PBHs) provide compelling motivation to study an enhanced primordial power spectrum ($Δ_{\mathcal{R}}^2$) on scales much smaller than a megaparsec. In single-field inflation models, these enhancements can be generated from extremely flat regions in the potential, often requiring substantial tuning of parameters. The recently proposed Not-Quite-Primordial Black Hole (NQPBH) scenario, motivated by observations of high redshift black holes by the James Webb Space Telescope, i...
  </details>

- **2026-11-30** — Tatsuki Okada, Toru Sugimoto, Yusuke Sakai et al. — [What Makes Decoder-Based Sentence Embeddings Strong? Rethinking Encoder and Decoder Architectures for Sentence Embeddings](http://arxiv.org/abs/2611.41554v1)
  <details><summary>📄 Abstract</summary>
  It is known that adapting large pre-trained decoder models for sentence embeddings achieves strong performance. However, it remains unclear whether this advantage comes from the decoder itself or from substantially larger pre-training. In this study, we systematically align encoder and decoder pairs with identical parameter counts, tokenizers, training data, and training procedures, and evaluate them in Japanese and English at 0.5B and 1B parameters. Under these controlled settings, the randomly...
  </details>

- **2026-11-30** — Tatsuki Okada, Yusuke Sakai, Taro Watanabe — [LensLapse: In-Browser Logit Lens for Interactive Exploration of Language Model Training Dynamics](http://arxiv.org/abs/2611.41539v1)
  <details><summary>📄 Abstract</summary>
  The logit lens is a standard mechanistic interpretability tool for inspecting a Transformer's predictions across layers. However, existing logit lens tools typically focus on individual checkpoints rather than interactive exploration of a model's training history. In this study, we introduce LensLapse, an open-source web application for interactive exploration of a model's training history through token-level interpretability. Users can scrub a slider across public checkpoints from five model fa...
  </details>

- **2026-11-30** — Yide Tao, Yichen Liu, Weize Cai et al. — [Interpreting Driving World Models with Spatial Block-Sparse Features](http://arxiv.org/abs/2611.41523v1)
  <details><summary>📄 Abstract</summary>
  Driving world models (DWMs) unify scene prediction and action generation, but their internal representations remain opaque. Dictionary-based mechanistic interpretability (MI), including Sparse Autoencoders (SAEs), can disentangle language-model activations into interpretable concepts. However, visual driving scenes lack standardised object and relational descriptions that can be linked consistently to dictionary units. We introduce Ego-centric Attributed Road Scene Graph (EARS-Graph), a traceabl...
  </details>

- **2026-11-30** — Keshav Goyal, Suraj Yadav — [Tempering Does Not Commute with Diffusion: Posterior-Covariance Geometry of Noisy Scores](http://arxiv.org/abs/2611.41505v1)
  <details><summary>📄 Abstract</summary>
  Power tempering rescales the score of a clean distribution, but this relationship generally breaks after diffusion: tempering before noising does not simply rescale the noisy score. We characterize this discrepancy for global power tempering and show that it is governed by the geometry of the denoising posterior. The leading local effect is a posterior-covariance transformation of the noisy score, making the propagated temperature generally anisotropic; a residual captures spatial covariance mis...
  </details>

- **2026-11-30** — Arash Ardakani, Yujing Wang, Ryan Eun et al. — [RTLuminate: Illuminating RTL Code Generation with Assertion Feedback](http://arxiv.org/abs/2611.41490v1)
  <details><summary>📄 Abstract</summary>
  Open-source small language models (SLMs) enable local deployment, customization, and cost-effective RTL generation while preserving the confidentiality of sensitive hardware designs. Despite these advantages, open-source SLMs generally lag behind frontier proprietary large language models (LLMs) in generating functionally correct RTL. To narrow this performance gap, we introduce RTLuminate, a reference-assisted framework that leverages assertion-based verification feedback to iteratively refine ...
  </details>

- **2026-11-30** — Dmitrii Pantiukhin, Ivan Kuznetsov, Kacper Nowak et al. — [Language-model agents map and edit the weights of climate emulators](http://arxiv.org/abs/2611.41428v1)
  <details><summary>📄 Abstract</summary>
  Machine-learning weather and climate emulators run far faster than physics-based models, yet some long runs drift, develop biases or fail. Released weights are fixed, and retraining them requires computing resources. Here we map and edit model weights directly to reduce such errors. Under human supervision, language-model agents ran tests, recorded predictions beforehand and audited each other. Across 20 model components, scaling the original weights of a typical group changed the first forecast...
  </details>

- **2026-11-30** — Binwen Liu — [Structured Decoding of World States from Language Model Representations](http://arxiv.org/abs/2611.41360v1)
  <details><summary>📄 Abstract</summary>
  Tracking entities through a narrative requires updating changed attributes, holding unchanged ones steady, and composing relations across entities. We study how structured decoders recover these evolving world states from frozen language model representations. Using the bAbI entity-tracking tasks, we construct sentence-level labels for person locations, object holders, and object locations. We compare independent probes, chain conditional random fields (CRFs), and neural sequence encoders agains...
  </details>

- **2026-11-30** — Junhao Wu, Haoyun Yang, Yixiao Huo et al. — [RIFT: How Faithfully Can Agents Reconstruct Interactive Worlds?](http://arxiv.org/abs/2611.41314v1)
  <details><summary>📄 Abstract</summary>
  Reconstructing physically interactive 3D environments from a single casual photograph offers a low-cost path to scalable robot learning, yet requires inferring occluded cavities and part kinematics from static outer surfaces. Unlike open-loop specialized 3D methods, multimodal coding agents can now author simulation code and refine scenes in closed loop. Yet how faithfully these agents reconstruct interactive worlds remains unclear, as existing benchmarks focus on static visuals, isolated object...
  </details>

- **2026-11-30** — Favio Di Ciocco, Lucio Lorenzo Garcia, Silvio Costa Ferreira et al. — [Cooperation and frustration in the co-propagation of conflicting rumors on networks](http://arxiv.org/abs/2611.41305v1)
  <details><summary>📄 Abstract</summary>
  Social media platforms expose users to more information than they can process. When forming an informed opinion is costly, individuals often rely on social reinforcement, validating information only if it is sufficiently confirmed by their local environment. We propose a stochastic agent-based model with critical mass threshold to study the propagation of two correlated but opposed rumors on complex networks. Correlation makes the rumors propagate cooperatively, so that exposure to one narrative...
  </details>

- **2026-11-30** — Abu Jafar Saifullah, Tasmia Zerin, Zerina Begum et al. — [NavA11y: A Dynamic Analysis Approach for WCAG 2.4 Focus-Behavior Evaluation](http://arxiv.org/abs/2611.41283v1)
  <details><summary>📄 Abstract</summary>
  Despite websites becoming integral to daily life, most of them are inaccessible to people with disabilities. While automated techniques exist to detect accessibility violations, prior work primarily relies on static analysis of HTML, CSS, and JavaScript. This analysis fails to determine violations which require live browser interaction. Several violations under the WCAG 2.4 focus-behavior Success Criteria (SCs), such as incorrect tab order, missing or insufficient focus indicators, and element o...
  </details>

- **2026-11-30** — Chi Kit Ng, Lintao Song, Jinsong Lin et al. — [AirwayView: Learning to Improve and Hold Decision-Sufficient Views at Airway Junctions](http://arxiv.org/abs/2611.41256v1)
  <details><summary>📄 Abstract</summary>
  Reliable visualization of competing airway branches can help clinicians interpret the route toward peripheral pulmonary lesions during robotic bronchoscopy. Existing navigation policies emphasize reaching or entering a branch, leaving the local adjustment and stopping needed for an informative junction view underexplored. We formulate decision-sufficient junction viewing as a local active-perception primitive that adjusts the view between junction arrival and branch entry. AirwayView uses a caus...
  </details>

- **2026-11-30** — Si Wang, Yanmei Jiao, Yanjun Cao et al. — [AnyAmber: A Generalist for Versatile Anonymous Bearing and Range Based Position Tracking](http://arxiv.org/abs/2611.41250v1)
  <details><summary>📄 Abstract</summary>
  Position tracking based on bearing measurements and Ultra-wideband (UWB) ranging is widely used in robotic navigation tasks. However, due to variations in the number of robots, anchor configurations, UWB tag layouts, and the presence or absence of anonymous visual observations, existing methods typically rely on specially designed solvers or networks tailored to a particular localization problem. In this work, we introduce AnyAmber, a generalist neural network for versatile anonymous bearing and...
  </details>

- **2026-11-30** — Yihao Hu, Yitong Lin, Pan Wang et al. — [WorldCompiler: Learn What the View Shows, Execute How the World Changes](http://arxiv.org/abs/2611.41237v1)
  <details><summary>📄 Abstract</summary>
  Streaming video models answer questions while a scene unfolds, and many answers depend on what is no longer in view, such as a plant seen before the camera turned away. Answering therefore requires a world state that every observation updates, yet the same observation may increment a count, establish a lasting fact, or revise a transient attribute. Current systems keep more of the past accessible through memory, retrieval, or compression, but direct-answer supervision still makes a model decide ...
  </details>

- **2026-11-30** — Khoa Tran, Phone Wai Yan Moe, Tri Le — [An Adaptive Physics-Guided Framework for Lithium-Ion Battery Temperature Forecasting](http://arxiv.org/abs/2611.41213v1)
  <details><summary>📄 Abstract</summary>
  Accurate forecasting of lithium-ion battery temperature is essential for proactive thermal management and safe battery operation. However, existing approaches may inadequately capture historical operating information, inter-variable dependencies, and variations across battery cells. This study proposes an adaptive physics-guided framework for battery surface temperature forecasting. A second-order equivalent circuit model (ECM) with hysteresis and an extended Kalman filter (EKF) estimates the st...
  </details>

- **2026-11-30** — Fernando Perez Tapia, Hongyi Liu, Xue Jin — [Conversation-as-Data RAG: Comparing Graph-Based Retrieval Architectures for Cross-Meeting Question Answering](http://arxiv.org/abs/2611.41208v1)
  <details><summary>📄 Abstract</summary>
  Modern project-based organizations record what happened but rarely capture "why": the rationale behind decisions is often lost when the people involved leave. This "Contextual Blind Spot" motivates the need for retrieval systems that preserve decision-making rationale across multiple related conversations, a scenario existing RAG evaluations rarely test. This report presents CAD-RAG, a Contextual Knowledge Graph-based RAG pipeline for cross-meeting question answering, evaluated against two basel...
  </details>

- **2026-11-30** — Murat Ozer, Mustafa Demir, Halil Akbas — [Criminal Career Patterns in Artificial Intelligence: Persistence, Change, and Concentration of Rule-Breaking Across 44 Model Versions](http://arxiv.org/abs/2611.41182v1)
  <details><summary>📄 Abstract</summary>
  Developmental and life-course criminology asks who persists in offending, who changes and why offending concentrates in a few individuals. This study applies these questions to a new population: successive versions of artificial intelligence (AI) models that act as agents. In a preregistered study, 44 versions of six model families, released between March 2025 and October 2026, completed the same 60 programming tasks (2,640 episodes), in each of which one automatic test contradicted the instruct...
  </details>

- **2026-11-30** — Qianyi Chen, Bo Li — [When the Winner's Curse Protects: Exact Update Audits After LLM Model Selection](http://arxiv.org/abs/2611.41071v1)
  <details><summary>📄 Abstract</summary>
  Modern large language model (LLM) production relies on continual checkpointing and model selection across fine-tuning runs, prompts, and adaptation recipes. Because decoding and verification are costly, selection typically rests on a single pass over a finite validation panel. Under the classical winner's curse, picking the top scorer without adjustment incurs upward bias from favorable random error realizations. Standard practice therefore discards these cached scores when auditing a follow-up ...
  </details>

- **2026-11-30** — Yang Xu, Shaohang Wei, Yongcan Yu et al. — [TAR: Tool-Attributed Regularization for Search-Efficient Multimodal Agents](http://arxiv.org/abs/2611.40947v1)
  <details><summary>📄 Abstract</summary>
  External search helps multimodal agents answer questions beyond their parametric knowledge, yet excessive retrieval inflates tool-use costs. Penalizing search costs during training reduces call frequency, but treats equally costly correct trajectories alike, discouraging useful retrieval alongside redundant calls. We introduce Tool-Attributed Regularization (TAR), a training-time method that assigns search penalties according to how strongly the interaction trace supports the final response. Kee...
  </details>

- **2026-11-30** — Yi Liu, Tian Pan, Qiang Fu et al. — [IsoRoute: Isolating Route Installation for Scalable Container-Based Network Emulation](http://arxiv.org/abs/2611.40867v1)
  <details><summary>📄 Abstract</summary>
  Container-based emulation lets researchers run real routing software for thousands of nodes on a single machine, and it is a common way to study low Earth orbit (LEO) satellite networks. At constellation scale, besides the topology-construction problem that prior work has studied, a bottleneck appears on the runtime path that installs already computed routes. On our testbed, the route-update load generated by LEO dynamics grows quickly with the number of emulated satellites, while the throughput...
  </details>

- **2026-11-30** — Michał Barski, Bartłomiej Polaczyk, Maciej Wiśniewolski — [An Explicit Distributional Representation for the SABR Model via Explosive Diffusions](http://arxiv.org/abs/2611.40813v1)
  <details><summary>📄 Abstract</summary>
  We develop a new probabilistic representation of the asset price distribution in the widely used SABR model. Our approach reduces the original system of stochastic differential equations to an auxiliary one-dimensional diffusion with possible explosion, which is analyzed using techniques developed by Karatzas and Ruf. We first derive explicit formulas for power transforms of the asset price and then invert them to obtain an exact representation of its distribution as an explicit functional of tw...
  </details>

- **2026-11-30** — Animesh Shaw — [No Decision Without a Record: Fail-Closed Evidence Completeness and Its Cost in an Agent Policy Decision Point](http://arxiv.org/abs/2611.40782v1)
  <details><summary>📄 Abstract</summary>
  AI agents act through tool calls. A governance layer decides whether each call may run and keeps a tamper-evident record of the decision. Tamper evidence does not imply completeness: a hash chain that has lost its newest entries still verifies. We measure whether such a record stays complete when the system fails. The system studied is a policy decision point (PDP) that commits each decision to a per-tenant hash chain in PostgreSQL before it answers, and answers HTTP 503 instead when it cannot. ...
  </details>

- **2026-11-30** — Devansh Shah, Aviral Joshi, Anirudh Joshi — [Same Place, Different Answer: Why LLM Estimates Don't Add Up across Spatial Scales](http://arxiv.org/abs/2611.40773v1)
  <details><summary>📄 Abstract</summary>
  Census geography supplies an exact symbolic constraint: the population of a tract equals the sum of the populations of its block groups. We use this constraint to test the consistency of large language model (LLM) estimates without ground truth. Queried one area at a time about 30 Cook County tracts and their 89 block groups, two frontier reasoning models returned block-group estimates whose sum, averaged over three runs, differed from their own tract estimates by a median of 12.0% and 12.6%, ag...
  </details>

- **2026-11-30** — Hao Lyu, Zhixiao Shi, Ping Wang — [Seeing Is Not Checking: Multimodal Reasoning Models Trust What They Wrote Over What They See](http://arxiv.org/abs/2611.40756v1)
  <details><summary>📄 Abstract</summary>
  Reasoning vision-language models (VLMs) write a chain of thought before answering with the image still in context, yet whether they use it to check their own reasoning is under-explored. We pre-fill a single false visual statement at the start of the thinking block, against a content-free control, on 3,000 items spanning natural scenes, charts, and rendered mathematics, and evaluate ten open-weight reasoning VLMs. Models trust what they wrote over what they see: on natural-scene items they solve...
  </details>

- **2026-11-30** — Junda He, Xiangyu Shan, Jieke Shi et al. — [When Agreement Hides Disagreement: Are We Evaluating LLM Judges Fairly?](http://arxiv.org/abs/2611.40719v1)
  <details><summary>📄 Abstract</summary>
  Software engineering (SE) studies often evaluate large language model (LLM) judges by measuring agreement with a single pooled human label. When human raters disagree, interpreting that score requires knowing how closely a human would agree with the rest of the panel. Prior work in NLP observed that judges can appear to outperform humans on the items humans dispute most. We examine how much of this apparent advantage persists under a comparable human baseline. We introduce Consensus-Sensitive Ju...
  </details>

- **2026-11-30** — Haoxiang Yin, Liwen Zhang, Gang Wu et al. — [Closed-loop discovery of fluorinated electrolyte additives for high-voltage lithium-metal batteries with expert-guided large language models](http://arxiv.org/abs/2611.40689v1)
  <details><summary>📄 Abstract</summary>
  Rising battery demand calls for electrolytes that stabilise lithium-metal anodes and high-voltage cathodes. Additives offer a simple route, yet finding them relies on trial and error. Here we present FLEX, an expert-guided closed loop in which large language models (LLMs) select candidates and explain their choices. Literature-mined fluorinated molecules seeded a space expanded to 24,327 candidates; five LLMs screened it, experts chose molecules to test, and results fed back without retraining. ...
  </details>

- **2026-11-30** — Sanghong Kim, Namkyung Kim, Keyunghyun Yoo et al. — [WINE: Why Information Needs Evidence?](http://arxiv.org/abs/2611.40632v1)
  <details><summary>📄 Abstract</summary>
  Useful perception depends on whether unresolved evidence can affect the answer. We propose WINE, a structured vision-language model (VLM) cascade that uses answer sufficiency to coordinate observation, local answering, and escalation. Given supplied scene structure and a question program, supervised small-VLM heads produce attribute candidates; unread attributes retain full domains. A shared execution trace checks answer agreement and ranks reads by intermediate ambiguity, permitting local answe...
  </details>

- **2026-11-30** — Tri-An D. Nguyen, Garrett Seo, Xintong Wang — [Scalable Opponent Strategy Estimation in Imperfect-Information Games](http://arxiv.org/abs/2611.40619v1)
  <details><summary>📄 Abstract</summary>
  Repeated interactions on the Web provide agents with a growing record of other agents' actions from which to predict future behavior. However, agents observe only part of each encounter, complicating this learning task. We introduce two algorithms that estimate a fixed opponent strategy from these partial observations. Strategy Library Mixture Estimation (SLME) models the opponent's strategy as a mixture of strategies from a predefined library and converges to a mixture that best explains the ob...
  </details>

- **2026-11-30** — Rishikesh Devanathan, Muhammad Owais Warsi, Abhishek E et al. — [Context2Agent Bench: Can an AI Agent Learn and Adapt to Changing Business Context?](http://arxiv.org/abs/2611.40555v1)
  <details><summary>📄 Abstract</summary>
  Most agent benchmarks assume organizational knowledge is static, cleanly documented, and handed directly to a runtime agent. In real customer-support operations, someone must first turn thousands of scattered documents and chats into a working agent and keep it accurate as business policies change. We introduce Context2Agent (C2A) Bench, a benchmark of 668 support tickets and 14 simulated customer behaviors. In it, a builder agent turns noisy company records into a support agent, then updates it...
  </details>

- **2026-11-30** — Hui Deng, Sicheng He, Jintao Li et al. — [PySWBench: A Native CAD Generation Benchmark with Agentic Evaluation](http://arxiv.org/abs/2611.40526v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) and agents can now generate CAD models from text descriptions and engineering drawings, making the assessment of their modeling capabilities increasingly important. Geometric similarity captures overall shape differences but reveals little about whether specific design requirements are met or where modeling errors arise. We introduce PySWBench, a native CAD benchmark for common mechanical parts, covering text-to-CAD, drawing-to-CAD, and within-family modification. Ou...
  </details>

- **2026-11-30** — Mingzhen Xu, Chunyao Wu, Liqing Yang et al. — [HyperGPT: Toward Hyperspectral Image Understanding via Multimodal Large Language Models](http://arxiv.org/abs/2611.40521v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) have made substantial advances in visual understanding and natural language interaction, but they make limited use of the rich spectral information in hyperspectral imagery (HSI). Existing models cannot directly process HSI and typically rely on a three-channel input or a compressed spectral representation. Such adaptations weaken fine-grained spectral features and obscure their correspondence with spatial locations, thereby hindering accurate HSI interpr...
  </details>

- **2026-11-30** — Zexuan Yan, Zhikai Wang, Zhenkun Gao et al. — [EcoVid: Efficient Code to Video with a Token-Saving and Geometry-Aware Agent Harness](http://arxiv.org/abs/2611.40472v1)
  <details><summary>📄 Abstract</summary>
  Generating narrated explainer videos by writing executable animation code yields sharp typography, crisp vector diagrams, and exact mathematical visuals, yet existing declarative pipelines and native VLM agents remain slow, costly, and prone to spatial layout collisions and audio-visual drift. Analyzing multi-turn agent trajectories reveals that over two-thirds of model turns and token expenditure are consumed by mechanical bookkeeping---manual frame-offset arithmetic, pixel-level screenshot ins...
  </details>

- **2026-11-30** — Min-Young Yu, Hanul Kim — [Enhancing sLLM Translation for the Construction Domain via Fine-tuning and Retrieval-Augmented Generation](http://arxiv.org/abs/2611.40458v1)
  <details><summary>📄 Abstract</summary>
  Communication barriers between site managers and a growing foreign workforce are a serious safety risk on construction sites. General-purpose translation applications misread construction-specific terminology, including Japanese-derived site slang, and such errors can become a latent cause of serious accidents. We propose a real-time, domain-specific translation system that combines a small language model (sLLM) with retrieval-augmented generation (RAG). Using LLM-based synthetic data generation...
  </details>

- **2026-11-30** — Junwei Zhou, Yuyao Zhang, Yu-Wing Tai — [StateStream: Agentic World-State Reasoning and Control for Interactive Long Video Generation](http://arxiv.org/abs/2611.40451v1)
  <details><summary>📄 Abstract</summary>
  Generating interactive long videos requires tracking an evolving world and reasoning about the consequences of user interactions, two essential capabilities for world modeling. Recent work emphasizes visual consistency over extended durations, yet state-aware interactivity also requires interpreting interactive prompts in context and retaining their effects through the subsequent generation process. To address this challenge, we present an agentic framework for world-state reasoning and planning...
  </details>

- **2026-11-30** — Awet Araia, Mohamad Alansari, Yonathan Michael et al. — [CITE: Complementary and Irreplaceable Temporal Evidence for Keyframe Selection](http://arxiv.org/abs/2611.40440v1)
  <details><summary>📄 Abstract</summary>
  Pixel-grounded video-language models enable referring video object segmentation (RVOS), but dense-frame inference is costly, so most systems reason from sparse frames. Existing samplers emphasize uniform coverage or global query-frame relevance and may miss brief evidence for attributes, actions, motion, and spatial relations. We introduce CITE, a training-free, plug-and-play keyframe selector that frames sparse RVOS as query-conditioned complementary frames evidence preservation. CITE decompose...
  </details>

- **2026-11-30** — Kang Feng, Yi Wang, Jian Wang et al. — [PhysiOmniDuplex-Bench: A Benchmark for Embodied Interactive Agents in Real-World Physical Environments](http://arxiv.org/abs/2611.40424v1)
  <details><summary>📄 Abstract</summary>
  As embodied agents take on customer-facing roles in retail, food service, and reception, evaluating how reliably they interact in shared physical environments becomes a practical requirement for real-world applications. The evidence needed to interpret a request is distributed across people, speech, objects, and actions, and changes as the interaction unfolds. The agent's own actions shape how people respond, while local rules and social boundaries constrain how it can achieve a goal. Evaluating...
  </details>

- **2026-11-30** — Sergey Patsuk, Tyrus Berry — [Ramsey Cass Koopmans and a Central Bank:An Exploration of Asymptotic Stability](http://arxiv.org/abs/2611.40387v1)
  <details><summary>📄 Abstract</summary>
  Ramsey-Cass-Koopmans is a foundational neoclassical economic framework that provides a saddle-path stable macro-economic model. We propose a second optimizing agent, a Central Bank that seeks to optimize a public welfare function. We show that this is a controllable system and provide conditions and interpretations for local asymptotic stability. We then interpret the role of economic and business cycles that arise from complex eigenvalues.
  </details>

- **2026-11-30** — Alfonso Amayuelas, Efstathios Siatras, Nikolas Belle et al. — [Clash of Languages: Political Neutrality of LLMs Shifts with the Prompting Language](http://arxiv.org/abs/2611.40375v1)
  <details><summary>📄 Abstract</summary>
  Large language models are used globally in dozens of languages, yet most studies of their political bias vary one factor at a time. In this work, we evaluate 11 models, developed in 5 countries, under 16 languages and 14 socio-political topics, generating $\sim$74,000 passages and scoring each cell's neutral passages with a linear probe trained on that cell's own pro and con embeddings, so the measure is label-invariant. A variance decomposition shows that the prompting language explains roughly...
  </details>

- **2026-11-30** — Constantin Seibold, Alexander Jaus, David Vinu et al. — [Radiological Report Generation as Grounded Set Prediction](http://arxiv.org/abs/2611.40339v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models have made next-token prediction the de-facto standard for medical report generation. But should identifying medical findings and writing a well-formulated text be treated as the same task? Instead, we argue that writing a report requires only an explicit set of medical findings, whose recognition can be separated from language generation. This allows us to evaluate and improve the accuracy of medical findings independently of report generation and trace them back to the im...
  </details>

- **2026-11-30** — Hao Yu, Feng Xue, Hui Wei et al. — [MEROS: The More a ViT Sees, the Less Precise It Needs to Attend](http://arxiv.org/abs/2611.40234v1)
  <details><summary>📄 Abstract</summary>
  Vision foundation models rely on global self-attention for dense representations, whose quartic cost dominates the compute of high-resolution perception. Existing training-free acceleration methods either select tokens or average token groups, both introducing systematic attention bias. We find that high-resolution attention combines a sharp local peak with a far field that is diffuse yet dominant: holding most attention mass despite spreading it thinly across distant tokens. For this diffuse fa...
  </details>

- **2026-11-29** — Xin Zhang, Hanyao Zeng, Victor S. Sheng — [Absent from the Brain or Absent from the Recording? Why Reverse Predictivity Alone Cannot Tell](http://arxiv.org/abs/2611.40116v1)
  <details><summary>📄 Abstract</summary>
  Comparing neural networks and the brain focuses on how accurately the model can predict recorded brain activity. Recent research on reverse predictivity reverses this question, treating model units that brain activity fails to predict as things the model has but the brain lacks. We demonstrate that a single recording cannot support this interpretation. We show that regardless of the recording length, the possibility that the brain has a unit that the recorded sites fail to predict cannot be rule...
  </details>

- **2026-11-29** — Siwei Shan, Sunny Yang, Weiyan Zhao — [How Much Do Language Models Already Know About AI Systems on a Benchmark?](http://arxiv.org/abs/2611.40090v1)
  <details><summary>📄 Abstract</summary>
  We predict if an AI system will answer each question of a benchmark correctly, starting before we see any of its graded answers. Claude reads the name of the system, a few public facts and a few sample questions, and estimates its accuracy. On seven public benchmarks not used in development, each with at least 25 systems, the estimates explain 50 to 89% of the true differences in accuracy between systems. This share shows the builders of a benchmark how much of the differences between known syst...
  </details>

- **2026-11-29** — Asnat Berlin, Alon Eden, Yaara Feldman — [Online Maximin-Share Allocation with MMS Advice](http://arxiv.org/abs/2611.40073v1)
  <details><summary>📄 Abstract</summary>
  We study online fair division of indivisible goods with additive valuations. Goods arrive one at a time or in batches, and each batch must be allocated irrevocably before the next one is revealed. The algorithm is given the agents' maximin share (MMS) values in advance, or estimates thereof. This advice is motivated by settings such as repeated food donations, where past allocations can inform estimates of future fairness benchmarks.   For heterogeneous valuations, we determine the asymptoticall...
  </details>

- **2026-11-29** — Yutong Bi, Carson Dudley, Ege Onur Taga et al. — [TableLoop: Tabularizing Multimodal Data via Rubric Evolution](http://arxiv.org/abs/2611.40072v1)
  <details><summary>📄 Abstract</summary>
  Many prediction tasks depend on information distributed across text, images, and structured measurements. We introduce TableLoop, a flexible framework that connects language and vision-language models with tabular predictors through learned natural-language rubrics, closing the loop between what a model measures and how useful those measurements are for downstream prediction. A frozen scoring model applies each rubric to produce numeric features, while a tabular predictor's validation performanc...
  </details>

- **2026-11-29** — Thomas Nektarios Saltzis, Anastasios Tefas — [Hamilton-Jacobi Networks: Unifying Conserved-Quantity Discovery and Symplectic Trajectory Prediction](http://arxiv.org/abs/2611.40029v1)
  <details><summary>📄 Abstract</summary>
  Hamilton-Jacobi theory unifies two objectives of learning Hamiltonian dynamics, symplectic prediction and conserved-quantity discovery: it seeks a time-dependent canonical transformation that carries every state of a trajectory to the same conserved quantities and whose inverse recovers the state at any time. Learning the dynamics thus becomes representation learning. For autonomous Hamiltonian systems with complete flow, such a transformation exists, integrable or not, as a single globally defi...
  </details>

- **2026-11-29** — Ali Momeni, Babak Rahmani, Jiahui Wang et al. — [PhysDesignBench: Can AI Agents Perform Real-World Physics Engineering Design?](http://arxiv.org/abs/2611.40007v1)
  <details><summary>📄 Abstract</summary>
  AI agents can increasingly write code, use engineering software, and complete complex workflows. But can they turn an engineering specification into a working physical design? Unlike conventional coding tasks, physics-based engineering design requires agents to navigate physical constraints, interpret simulation feedback, and iteratively improve solutions whose performance cannot be determined from code alone. We introduce PhysDesignBench, a benchmark of 26 end-to-end physics-based engineering t...
  </details>

- **2026-11-29** — Qinglin Zeng, Jusheng Zhang, Jiangqi Huang et al. — [The Illusion of Expertise: Narrow Finetuning Induces Persistent Domain Priors in Vision-Language Models](http://arxiv.org/abs/2611.39855v1)
  <details><summary>📄 Abstract</summary>
  Narrow-domain finetuning makes vision-language models (VLMs) sound like domain experts while quietly making them less attentive to the image. We attribute this gap to a persistent domain prior: an input-agnostic shift in hidden state, installed by narrow finetuning, that biases the model toward domain-style outputs regardless of visual evidence. To test the claim we introduce ActDiff, a white-box diagnostic that isolates the finetuning trace by differencing base and finetuned hidden states under...
  </details>

- **2026-11-29** — Bohang Sun, Max Zhu, Pietro Lio et al. — [MoP: Mixture of Predictors](http://arxiv.org/abs/2611.39820v1)
  <details><summary>📄 Abstract</summary>
  Cross-layer key--value sharing lets a language model construct the history of a sequence before its final layers predict the next token. We use this separation to reduce the average cost of generating tokens. In \emph{Mixture of Predictors} (MoP), the original prefix updates the shared state at every step. A learned router selects positions for a distilled two-layer decoder with a 512-token attention window, bypassing the full decoder. Low confidence predictions by the small decoder are rerouted...
  </details>

- **2026-11-29** — Yaojun Hu, Chunlai Dong, Chen Zhang et al. — [UniEQA: Benchmarking Hierarchical EEG Understanding through a Unified Question-Answering Formulation](http://arxiv.org/abs/2611.39805v1)
  <details><summary>📄 Abstract</summary>
  Understanding users' intentions and states is important for personalized and interactive Web systems. Electroencephalography (EEG) captures neural activity related to intention, cognition, and affect, offering physiological evidence that can complement language and behavioral signals. Recent EEG foundation models learn transferable representations, but their downstream application commonly uses a separate prediction head for each dataset and retains dataset-specific target spaces and protocols. ...
  </details>

- **2026-11-29** — Marisa Ripoll, Moritz Nicolas Andres, Abbas Sohrabpour et al. — [Disentangling EEG Signals for Visual Decoding](http://arxiv.org/abs/2611.39737v1)
  <details><summary>📄 Abstract</summary>
  In EEG-based visual decoding, when images are shown in quick succession, the brain is still processing one image when the next arrives. Every second of EEG recorded this way therefore contains the brain responses to several images at once. Despite this fact, EEG decoders treat each window as the response to a single image and treat the rest as noise. We take the opposite view and build on the premise that the signal is an overlap of the brain's responses to different stimuli. We derive a mathema...
  </details>

- **2026-11-29** — Jiayin Feng, Min Gao, Zongwei Wang et al. — [CRAFTS: Candidate-Ranking Agent with Feedback-Refined Transferable Skills](http://arxiv.org/abs/2611.39730v1)
  <details><summary>📄 Abstract</summary>
  LLM-based recommendation agents have demonstrated considerable potential in understanding user preferences and supporting personalized decision-making. However, existing approaches primarily rely on instance-specific interaction contexts or case-level external memory for preference modeling. While useful, such information is often redundant and context-bound, providing limited reusable guidance for preference interpretation and candidate comparison. To address this limitation, we propose CRAFTS ...
  </details>

- **2026-11-29** — Quy-Anh Dang, Chris Ngo — [One Offset, Many Models: A Weight-Space Audit of Decision Models](http://arxiv.org/abs/2611.39674v1)
  <details><summary>📄 Abstract</summary>
  Dozens of groups release small "decision models": open language models fine-tuned to answer a question about a record with one of a few labels. We ask what these separately trained releases have in common. Our Offset Split replaces a release's weight update at every changed matrix by its mean effect, a constant offset that cannot depend on the prompt, and keeps the input-dependent remainder apart. We audit 31 releases from 26 groups on three bases (Qwen3.5-4B, Qwen3.5-2B, Gemma-4-E4B). The offse...
  </details>

- **2026-11-29** — Stefano Goria — [Reference frames are the static limit of a dynamical representation](http://arxiv.org/abs/2611.39629v1)
  <details><summary>📄 Abstract</summary>
  Reference-frame theories of object recognition and simulation theories of intuitive physics have developed separately. In the first, an object is recognized by matching what is sensed to locations in a coordinate frame attached to the object; in the second, its motion is predicted by running an internal model of mechanics forward. For rigid objects we read the two as one representation. A recognized reference frame gives an object's position and orientation; adding to the same frame its velocity...
  </details>

- **2026-11-29** — Surapon Nonesung, Pakin Siwathammarat, Natapong Nitarach et al. — [Changing the Script Is Not Recovering the Answer: Donor-Content Controls for Multilingual OCR-VQA](http://arxiv.org/abs/2611.39588v1)
  <details><summary>📄 Abstract</summary>
  Multilingual vision-language models (VLMs) show large performance gaps in OCR-based visual question answering, raising questions about why they fail on languages such as Thai and Hindi. One possible explanation is language commitment: models may hold useful answer information but fail to express it in the target language. If so, shifting the model's language state might recover some failed answers. Activation patching can alter output-language behavior by replacing hidden states, but the English...
  </details>

- **2026-11-29** — Nicola Dall'Acqua, Gerd Kortemeyer — [Beyond Alternative Text: Institutional Semantic Preparation and Local Question Answering for STEM Documents](http://arxiv.org/abs/2611.39552v1)
  <details><summary>📄 Abstract</summary>
  A scientific graphic can be consulted for its overall pattern, a particular value, or a comparison. For a blind user relying on screen-reader software, a short description may omit the needed detail, while an exhaustive one can turn a simple lookup into lengthy listening. We present a proof-of-concept preparer/reader architecture that separates the amount of information stored from the amount the reader must hear. The institution bears the cost and processing time of using a large, multimodal, r...
  </details>

- **2026-11-29** — Jeahun Sung, Seungho Choi, Taekyung Kim et al. — [DOMINO: A Cause-and-Effect-Aware Graph-based Agent and Real-World Benchmark for Physically Plausible Multi-Turn Image Editing](http://arxiv.org/abs/2611.39488v1)
  <details><summary>📄 Abstract</summary>
  Instruction-guided image editors can perform requested edits while overlooking their physical consequences. In multi-turn editing, these consequences depend on states established by earlier edits, requiring both physical updates and state preservation. To this end, we propose DOMINO, a training-free, cause-and-effect-aware graph-based agent for physically plausible multi-turn image editing. Our framework consists of two stages: cause-and-effect-aware planning (Stage 1) and physically plausible i...
  </details>

- **2026-11-29** — Yaoyu Zhu, Yudi Xie, Zhengru Fang et al. — [SCROLL: Lightweight Visual Indexing for On-Demand Evidence Exploration for Streaming Video Understanding](http://arxiv.org/abs/2611.39323v1)
  <details><summary>📄 Abstract</summary>
  Streaming video understanding seeks to answer questions about unfolding video streams, including events observed long before a query arrives. This requires continuously processing incoming frames while keeping historical evidence accessible. Existing approaches construct semantic memories through repeated generative vision-language model (VLM) inference or maintain visual memories through compression and selection. The former incurs recurring streaming-time overhead, while both may discard visua...
  </details>

- **2026-11-29** — Russell Yang, Julian Nyarko — [LLM Information Fiduciaries Improve Negotiation Outcomes](http://arxiv.org/abs/2611.39295v1)
  <details><summary>📄 Abstract</summary>
  Negotiators often reach agreements that leave value on the table for both sides. We test whether a confidential LLM Information Fiduciary can recover some of this value by suggesting mutually beneficial improvements after a deal has been struck ("post-settlement settlement"). In a two-condition dyadic experiment (N = 344 negotiating participants with N = 319 reaching agreement), pairs negotiated the sale of a web domain. In Treatment dyads, after the negotiation concluded, the Information Fiduci...
  </details>

- **2026-11-29** — Hanseon Joo, Minjong Cheon — [How LLM Ordering Agents Respond to Imperfect Typhoon Warnings in a Multi-Echelon Supply Chain](http://arxiv.org/abs/2611.39259v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents are increasingly studied as supply chain ordering agents. However, it is not known how these agents respond to a probabilistic warning of an exceptional event such as a typhoon. We test them in a four-echelon beer-game supply chain with an import port, under a typhoon warning revised as the storm approaches. Port suspension and recovery are based on a statistical analysis of past typhoon tracks and daily ship arrivals. An order-up-to policy and an ordering rule ...
  </details>

- **2026-11-29** — Jongwoon Lee, Zhenghong Zhou, Jon Nutt et al. — [Where to Decompose: Expert Composition and Structured Prediction for Electrodiagnostic Interpretation](http://arxiv.org/abs/2611.39223v1)
  <details><summary>📄 Abstract</summary>
  Disease-specific specialization may improve medical interpretation, but simply combining specialized models does not necessarily improve a strong domain-adapted model. We study when specialization helps on a cohort of 15,247 real electrodiagnostic (EDX) studies. We augment a domain-adapted Qwen3-8B backbone with 4 selected disease-specific experts, whose claims are checked against the study measurements before combination. This improves diagnosis-slot F1 from 0.848 for the backbone alone to 0.88...
  </details>

- **2026-11-29** — Sabry E. Farrag — [What Do Explanations and Fixes Add to LLM Code Review? A Replication on Audited Benchmarks](http://arxiv.org/abs/2611.39209v1)
  <details><summary>📄 Abstract</summary>
  Jin and Chen reported in Automated Software Engineering that asking language models to explain and fix code led them to reject substantially more correct programs. We replicated the study with six models reviewing short Python and Java programs. On the audited benchmarks, asking for an explanation and a fix raised false rejection by 5.4 percentage points over a verdict alone; its 95% interval includes the five-point increase we had specified as practically important. The increase was smaller tha...
  </details>

- **2026-11-28** — Ankush Kadu, Ananth Kalyanasundaram, Aswanth Krishnan — [What Can Activation Patching Actually Establish? Reachable-State Geometry and the Limits of Mechanistic Evidence](http://arxiv.org/abs/2611.39166v1)
  <details><summary>📄 Abstract</summary>
  Activation patching is a central tool of mechanistic interpretability, and circuit explanations are often built from single-site measurements. Suppose patching a head moves a logit difference by +0.5. Does the head still contribute +0.5 after an upstream head changes? Explanations that reuse such effects assume it does, yet patching one site at a time generally cannot test this assumption. We give a framework that determines, from the internal states an experiment reaches and before any output i...
  </details>

- **2026-11-28** — Yoon Pyo Lee, Samrendra Roy, Kazuma Kobayashi et al. — [A multi-domain physical AI agent for operating energy systems](http://arxiv.org/abs/2611.39146v1)
  <details><summary>📄 Abstract</summary>
  Energy infrastructure is operated to achieve human objectives, but each objective must be expressed through physical commands specific to each system, and the operating knowledge that determines those commands is built separately for each system. Here we investigate a language-model-based multi-domain physical AI agent that learns from simulated and measured operating records to generate numerical commands together with physical explanations from human-readable states and objectives. One model w...
  </details>

- **2026-11-28** — Johanne Cohen, George Manoussakis, Laurence Pilard — [From State to Link-Register Model: A Transformer for Self-Stabilizing Distributed Algorithms](http://arxiv.org/abs/2611.39101v1)
  <details><summary>📄 Abstract</summary>
  In the link-register model, two neighboring nodes communicate through registers located on the link between them, and an atomic step writes a single register or reads registers. There is thus a delay between the time a node takes an action and the time its neighbors are informed of it. In the state model, in contrast, a node reads the states of all its neighbors and updates its own state in one atomic step.   The link-register models that we consider differ on what a node can read. A node that c...
  </details>

- **2026-11-28** — Yin Zhang, Deblina Bhattacharjee — [Author-Stigmatising Hazards in LLM-Generated Literary Translation: Evaluation and Mitigation through Danmei-EPV](http://arxiv.org/abs/2611.39099v1)
  <details><summary>📄 Abstract</summary>
  LLM translation is becoming a common way for English-language readers to read non-Western literature. In this setting, the source author can be stigmatised through accumulated translation choices that standard MT metrics do not detect, and NLP currently has no vocabulary for this class of harm. Humanities scholarship documents this process for Chinese danmei author Mo Xiang Tong Xiu (MXTX), whose novels and fan-translated public statements circulate widely in Anglophone fandom. Under China's cen...
  </details>

- **2026-11-28** — Upasana Chatterjee, Daniel Bauer — [Beyond Ideological Similarity: Theme and Tone Supervision for Political Text Classification](http://arxiv.org/abs/2611.39049v1)
  <details><summary>📄 Abstract</summary>
  Political-text classifiers support research on ideology, stance, and media bias, yet a high average score can hide errors that reverse a position or systematically erase and attribute bias. We test whether supervision from semantic themes and net evaluative tone changes a RoBERTa representation trained with ideology triplet loss and masked language modeling. Across facet-level ideology, sentence-level media bias, and target-conditioned stance, no auxiliary objective dominates. Instead, theme, to...
  </details>

- **2026-11-28** — Jisu Shin, Migyeong Kang, Jihyun Kim et al. — [DIPSY: Evaluating Diagnostic Information Acquisition in LLM-Based Psychiatric Interviews](http://arxiv.org/abs/2611.38986v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly evaluated in multi-turn mental health assessment, where diagnosis depends not only on interpreting the information already available, but also on identifying what remains unknown and asking appropriate questions to obtain it. We refer to this capability as diagnostic information acquisition (DIA). However, existing mental health benchmarks typically present models with fixed diagnostic information and focus on final diagnostic outcomes, offering limi...
  </details>

- **2026-11-28** — Yifan Liu — [6px Is Worth a Chinese Character: Context Learning for Visually Ambiguous Symbolic Systems](http://arxiv.org/abs/2611.38978v1)
  <details><summary>📄 Abstract</summary>
  Prior work on extremely low-resolution text targets English and other small alphabets, which does not extend to Chinese, whose thousands of characters each pack many strokes into a square cell. We study OCR on Chinese text only 5--7 pixels tall and build TinyHanzi, a benchmark of eight sub-benches from six games where every video keeps native-resolution frames next to the shrunk targets. On it, the best vision-language model reads 47% of the characters at 5px, and super-resolution makes every re...
  </details>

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


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 738 |
| prompt-injection | 718 |
| memory-poisoning | 59 |
| tool-use-attack | 182 |
| backdoor | 579 |
| adversarial-attack | 688 |
| privacy-leakage | 4701 |
| steganography | 97 |
| misuse | 1373 |
| red-teaming | 159 |
| vulnerability | 4219 |
| defense | 4183 |
| alignment | 3908 |
| robustness | 4299 |
| watermark | 840 |
| unlearning | 129 |
| agent-safety | 67 |
| benchmark | 78 |
| survey | 478 |
| other | 11859 |

---

📚 **全部 39354 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-01 14:02:31*