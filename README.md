<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-39773-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-02 14:48 ｜ **论文总数 / Total Papers**: 39773（近 30 天 / Recent 30 days: 4423）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 39773 篇论文（含摘要、分类筛选、搜索）/ View all 39773 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 745
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 723
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 61
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 182
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 583
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 693
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4728
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 97
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1384
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 159
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4252
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4236
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 3964
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4333
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 846
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 132
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 68
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 78
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 481
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 12028

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 4423 篇，完整 39773 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 4423 papers from the last 30 days (with date, authors & abstract). For the full list of 39773 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 8 papers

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

- **2026-11-30** — Zhichao Liu, Haining Yu, Wenbo Pan et al. — [JailFlowEval: A Workflow-Safety Benchmark for LLM-Driven Enterprise Service Workflows](http://arxiv.org/abs/2611.41281v1)
  <details><summary>📄 Abstract</summary>
  Large language models are increasingly embedded in enterprise service systems and agentic workflows, where they participate in planning, execution, review, and improvement tasks rather than only chat interactions. Existing safety benchmarks mainly evaluate single-turn or dialogue-centric jailbreak prompts and therefore do not capture how unsafe intent can propagate across workflow stages. We present JailFlowEval, a workflow-safety benchmark that reformulates 2,827 seed harmful intents from six b...
  </details>

- **2026-11-30** — Adeel Yousaf, Souradip Chakraborty, Mubarak Shah et al. — [Safe in Its Own Words: Self-Guided Safety Alignment for Multimodal Reasoning Models](http://arxiv.org/abs/2611.40302v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large reasoning (MLRMs) models can reason over images and text, but remain vulnerable to multimodal jailbreaks. Recent safety-alignment methods reduce attack success rate (ASR) by fine-tuning on safety-aware reasoning traces generated by stronger teacher models. We show that these gains come with a hidden cost of \textit{over-refusal}, where benign inputs with sensitive visual or textual cues are incorrectly rejected. We find that external-teacher supervision induces substantial distr...
  </details>

- **2026-11-30** — Chenchen Jing, Hongli Guo, Huarong Jia et al. — [SelfGuard: Self-Supervised Deviation Modeling for Multi-Modal Jailbreak Detection](http://arxiv.org/abs/2611.41910v1)
  <details><summary>📄 Abstract</summary>
  Multi-modal large language models (MLLMs) achieve strong vision-language reasoning ability but remain vulnerable to jailbreak attacks that exploit subtle cross-modal cues to bypass safety mechanisms. Detecting such attacks is difficult because harmful data are scarce and rapidly evolving, while detectors trained on known patterns often fail to generalize. In this paper, we cast multi-modal jailbreak detection as self-supervised deviation modeling and learn generalizable deviation signals from be...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 6 papers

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

- **2026-11-30** — Engin Deniz Alpman, Hüseyin Oktay Altun — [Train Once, Transfer Where? Better Alignment Does Not Mean Better Probe Transfer](http://arxiv.org/abs/2611.41870v1)
  <details><summary>📄 Abstract</summary>
  Linear probes on large language model activations are cheap monitors for safety, truthfulness, and prompt injection, but normally require retraining when models change. We ask whether a read-only probe trained on one model can transfer to another from unlabeled text. Across six models from four families (Qwen, Gemma, Llama 3.1, OLMo 3; 30 directed pairs), probes mapped via a 600-sentence SQuAD Orthogonal Procrustes rotation retain 95%-99% of matched native above-chance AUROC on input-property ta...
  </details>

- **2026-11-30** — Hisham Ali, Vasileios Mavroeidis, Nikolaos Pitropakis et al. — [Controlled Autonomy for Agentic AI: A Layer-by-Layer Evaluation of Policy Enforcement, Cryptographic Identity and Isolation](http://arxiv.org/abs/2611.41714v1)
  <details><summary>📄 Abstract</summary>
  Agentic AI systems couple language-model reasoning with tools, credentials and data, so a security failure can become an executed action rather than a wrong answer. We present a layered architecture in which the agent only proposes actions and an external control plane decides, verifying identity, evaluating policy and contextual risk, and checking attestation before any tool executes. We evaluate a prototype by layer-by-layer ablation on 2,000 synthetic requests spanning eight attack families, ...
  </details>


### 📂 memory-poisoning
*记忆投毒与篡改 / Memory Poisoning & Tampering* — 1 papers

- **2026-12-01** — Qingyuan Zheng, Min Ren, Saihui Hou et al. — [SPAR: Sparse-space Poisoning Attack on Retrieval-Augmented Generation Systems](http://arxiv.org/abs/2612.00859v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-Augmented Generation (RAG) mitigates large language model hallucinations and provides up-to-date and domain-specific knowledge by retrieving facts from external databases, but this architecture introduces a severe attack surface for knowledge poisoning. To ensure a more secure deployment of RAG systems, it is crucial to explore the boundaries of the vulnerability. However, existing poisoning attacks suffer from a dilution effect, where co-retrieved clean relevant documents provide fact...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 3 papers

- **2026-12-01** — Zhenyu Li, Shuhan Dong, Ruotong Xu et al. — [Epistemically Gated Chrono-Topological Visual Memory for Physical-World Multimodal Reasoning](http://arxiv.org/abs/2612.01396v1)
  <details><summary>📄 Abstract</summary>
  Multimodal Large Language Models (MLLMs) excel at interpreting visible content within isolated images but face an irreducible observational horizon in physical environments when reasoning about occluded objects, out-of-field-of-view (out-of-FoV) surroundings, or multi-year urban evolution. While Visual Place Recognition (VPR) offers a natural retrieval-augmented remedy, our systematic audit across 17 VPR backbones exposes three violated premises in naive top-1 appearance lookup: i) the Similarit...
  </details>

- **2026-12-01** — Huiheng Li, Zikang Liu — [Prior Shift in Disguise: Rethinking the Evaluation of Data Augmentation for Rare-Attack Network Intrusion Detection](http://arxiv.org/abs/2612.00810v1)
  <details><summary>📄 Abstract</summary>
  Rare attack classes such as web injections, backdoors and worms are the hardest for flow-based network intrusion detectors and have the fewest labelled flows, which has made synthetic training data, most recently from large language models (LLMs), a popular remedy. We show that much of its reported benefit can be produced by the evaluation itself. On CSE-CIC-IDS2018, NF-UNSW-NB15-v3 and CIC-IDS2017, 13-44% of test flows are copies of training flows unless duplicates are removed, results vary 3 t...
  </details>

- **2026-11-30** — Xiaokun Yang, Jian Liang, Yesheng Liu et al. — [Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation](http://arxiv.org/abs/2611.41116v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-Augmented Generation (RAG) augments large language models with external knowledge, which in turn exposes their retrieval corpora to data poisoning risks. However, existing poisoning attacks exhibit limited effectiveness against RAG equipped with a reranker to enhance retrieval quality. Remarkably, this defensive capability requires no adversarial training: a reranker fine-tuned solely on benign, in-domain corpora can effectively filter malicious content. Towards realistic RAG red-teami...
  </details>


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 6 papers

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

- **2026-11-30** — Lukasz Lenkiewicz, Wojciech Gromski, Kamil Deja et al. — [One RING to Unlearn Them All: Concept Erasure from the Consensus of Unlearned Models](http://arxiv.org/abs/2612.00112v1)
  <details><summary>📄 Abstract</summary>
  Concept erasure methods prevent generative models from producing undesired concepts, yet none of them leaves unrelated content untouched. We show that sparse autoencoders (SAEs) expose these side effects as interpretable features. Each unlearned model suppresses tens of thousands of SAE features, most of which encode generic content rather than the erased concept, and the sets of any two models overlap by at most 30% (Jaccard index). Among the features that rarely fire on generic prompts, howeve...
  </details>

- **2026-11-30** — Kawshik Banerjee, Khaled Mohammed Saifuddin — [Adversarial Vulnerability of Relational Reasoning in LVLMs](http://arxiv.org/abs/2611.40527v1)
  <details><summary>📄 Abstract</summary>
  Large Vision-Language Models (LVLMs) are increasingly deployed in safety-critical applications, like medical image understanding, yet remain vulnerable to adversarial image perturbations. While prior work has primarily focused on LVLMs' overall robustness, we investigate whether adversarial attacks disproportionately affect relational understanding compared to object recognition in Visual Question Answering (VQA) tasks. Evaluating six LVLMs, including adversarially fine-tuned defense models, acr...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 25 papers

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

- **2026-11-30** — Kayshav Bhardwaj, Yigitcan Kaya, Christopher Kruegel et al. — [LLMs Leak Secrets Through Unrelated Outputs](http://arxiv.org/abs/2611.41785v1)
  <details><summary>📄 Abstract</summary>
  Privacy defenses for large language models (LLMs) generally assume that confidential context remains safe unless a response repeats or implies it. We show that secrets in a model's context also perturb its token probability distribution on unrequested tasks, creating an inference-time statistical channel we call subliminal leakage. In an open-weight setting, an adversary can rank candidate secrets directly by evaluating the teacher-forced log-likelihood of observed outputs under the victim model...
  </details>

- **2026-11-30** — Giulio Segalini, Zhi Wen Soi, Aditya Shankar et al. — [Decoy: Preserving Predictive Utility While Limiting Adversarial Reconstruction](http://arxiv.org/abs/2611.41214v1)
  <details><summary>📄 Abstract</summary>
  Data owners conveniently outsource their machine learning tasks to third-party providers, risking the exposure of sensitive data. A common solution is to encode data to preserve useful patterns while concealing the original values. However, the same patterns that are preserved for learning may still allow the provider to estimate the original values accurately. We mitigate this reconstruction risk through the following contributions: (i) we demonstrate the fragility of existing encodings through...
  </details>

- **2026-11-30** — Linyu Peng, Cunhua Pan, Hong Ren et al. — [Learning-Assisted Channel Estimation for AFDM With Fractional Delay and Doppler](http://arxiv.org/abs/2611.40649v1)
  <details><summary>📄 Abstract</summary>
  Affine frequency division multiplexing (AFDM) has emerged as a promising chirp-based waveform for high-mobility communications over doubly selective channels. However, channel estimation remains challenging in AFDM systems with fractional delay and Doppler, where each path response spreads across multiple discrete affine Fourier transform (DAFT) bins and overlaps with adjacent paths. Under a limited guard interval in an embedded-pilot frame, data leakage further degrades channel estimation. In t...
  </details>

- **2026-11-30** — Hanyu Pei, Shang Liu, Zeyan Liu — [WADE: Wasserstein Distributional Alignment for Knowledge Erasure in LLMs](http://arxiv.org/abs/2612.00534v1)
  <details><summary>📄 Abstract</summary>
  Machine unlearning for large language models aims to remove the influence of specified forget data while preserving retained knowledge. Retraining on the retained set is the gold standard, but is prohibitively expensive. Existing approximate methods typically optimize proxy forget losses or steer forget activations toward a single target vector, which can suppress forgotten answers without matching the distribution of forget-query behavior. We propose WADE, a closed-form activation-editing metho...
  </details>

- **2026-11-30** — Connie Hsueh, Hans W. A. Hanley, Samuel F. Way et al. — [Setting the Tone: An observational study of style cues in human--AI co-writing](http://arxiv.org/abs/2612.00474v1)
  <details><summary>📄 Abstract</summary>
  AI writing assistants increasingly help shape the style of everyday communication, including the tone, syntax, and literary devices used in writing. Yet the interplay between users and AI systems and how each steers these stylistic choices remain poorly understood. In this work, we study how people request, revise, and respond to style directions in AI-assisted writing with Microsoft Copilot by analyzing a dataset of 355,844 privacy-redacted English-language conversations. We identify 510,511 di...
  </details>

- **2026-11-30** — Shahab Asoodeh — [The Role of Dependence in Locally Private Multi-Sampling](http://arxiv.org/abs/2612.00407v1)
  <details><summary>📄 Abstract</summary>
  Private sampling has emerged as a powerful framework for generating a sample from an input distribution $P$ while protecting $P$ under local differential privacy (LDP). We extend this framework from single-sampling to multi-sampling, where an $ε$-LDP $m$-sampler generates $m$ samples whose joint distribution approximates $P^{\otimes m}$ in total variation. We ask how much is gained by allowing dependence among the released samples. To this end, we compare independent $m$-samplers, obtained by re...
  </details>

- **2026-11-30** — Alireza Parsay, Parsa Madinei, Miguel Eckstein et al. — [MELT: Multimodal Efficient Layer Trimming without Labels](http://arxiv.org/abs/2612.00402v1)
  <details><summary>📄 Abstract</summary>
  Multimodal models keep improving, largely by growing in size. This growth puts them out of reach wherever a model has to run on local hardware, as it often must in medicine for reasons of privacy. We present MELT, a method that trims the decoder of a large multimodal model without ground-truth responses. MELT scores a layer by skipping it and measuring how far the hidden states of all later layers drift from those of the original model. Layers are removed by a greedy algorithm, with the scores c...
  </details>

- **2026-11-30** — Junhan Shi, Qiyi Wang, Zhenning Shi et al. — [OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory](http://arxiv.org/abs/2611.41580v1)
  <details><summary>📄 Abstract</summary>
  Multimodal agents that interact with users over days or months must remember not only what was said, but also what was shown, heard, and played. Current memory benchmarks offer limited modality coverage and often rely on aggregate scores that conflate retrieval and answer-generation errors. We introduce OmniMemBench, a long-term memory benchmark of multi-session dialogues that interleave images, audio, and video, with 103 characters and 6,655 QAs across eight task types and four context tiers. A...
  </details>

- **2026-11-30** — Hyeonseok Kang, Hyuk Namgoong, Jaewon Heo et al. — [SciChartAlign: Scientific Chart-Message Aligned Dataset and Applications](http://arxiv.org/abs/2611.41210v1)
  <details><summary>📄 Abstract</summary>
  A scientific chart both represents experimental data and serves as evidence for the message an author draws from it, so a chart, the evidence needed to reconstruct it, and the author-written finding it supports form one unit. Existing resources align only part of that unit: a published chart is paired with a caption, a data table, or code, while the finding it supports is left outside the instance. To align the unit as a whole, we introduce SciChartAlign, a dataset of 4,342 charts from 2,336 pub...
  </details>

- **2026-11-30** — Arkapravo Ghosh, XinXin Wang, Shuhan Liu et al. — [Let2Gain: Efficient LLM Inference on 2.5D Chiplet Architecture using 2T Gain-Cell Memory](http://arxiv.org/abs/2611.40538v1)
  <details><summary>📄 Abstract</summary>
  As computation and memory demands for AI workloads grow, 2.5D accelerators offer a scalable alternative to low-yield monolithic dies. While prior work has focused on reducing data communication, on-chip SRAM dominates energy and area costs during LLM inference. 2T GainCell (GC) memories are a promising alternative due to higher density and lower-leakage than SRAM. However, their limited retention and read bandwidth have prevented their use as general-purpose cache. No prior work has explored LLM...
  </details>

- **2026-11-30** — Mingze Ma, Ravi Garg, Simon Lucey — [Vision Transformers Need Separated Local and Global Information Processing](http://arxiv.org/abs/2611.40443v1)
  <details><summary>📄 Abstract</summary>
  Self-supervised vision transformers have become common foundation models for several applications. However, when trained at scale, these models suffer from degraded local feature representations, in which often uninformative image-background patches store global class information. While several interventions have been proposed to detect and alleviate this problem, the underlying mechanism responsible for the formation of these global tokens remains underexplored. In this work, we investigate the...
  </details>

- **2026-11-30** — Guangya Hao, Yunbo Long, Ge Zheng et al. — [Detecting Early Warning Signals by Tracing Supply Chain Disruptions from Minimally Shared Information using a Multi-Agent Framework](http://arxiv.org/abs/2611.41315v1)
  <details><summary>📄 Abstract</summary>
  Modern supply chains are decentralised, privacy-sensitive networks in which disruptions on individual supplier--buyer edges can propagate downstream and cause significant operational losses. Early detection of disruptions is difficult because no single actor has global visibility of the network, and raw operational data are rarely shared across firms. To address this challenge, we propose an early-warning framework for disruption detection and localisation under limited information sharing betwe...
  </details>

- **2026-11-30** — Iker Moran-Cavero, Monica Hernandez, Elvira Mayordomo et al. — [Anatomically Normalized Macular OCT Thickness Maps for Neurodegenerative Disease Classification: A Model Benchmark](http://arxiv.org/abs/2611.40892v1)
  <details><summary>📄 Abstract</summary>
  Retinal optical coherence tomography (OCT) offers a non-invasive window into the central nervous system providing high-resolution cross-sectional images of the retina close to the optic nerve. In this study, we propose a comprehensive benchmark evaluating 2D high-resolution en-face macular thickness maps of the retinal nerve fiber layer (RNFL) and ganglion cell-inner plexiform complex (GCL-IPL) for the classification of neurodegenerative diseases (Multiple Sclerosis (MS), Parkinson's Disease (PD...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 13 papers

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

- **2026-11-30** — Zelin Li, Yifan Liu, Ruichen Yao et al. — [Beyond Risky Activities: Bridging the Supervision Gap for Situational Risk Reasoning](http://arxiv.org/abs/2612.00573v1)
  <details><summary>📄 Abstract</summary>
  Situational risks refer to safety risks that arise from the interaction between a user activity and its surrounding visual scenario, where the same activity may be safe in one situation but unsafe in another. Identifying such risks is particularly important for deploying VLMs as real-time assistants, where models are expected to assist users based on a shared visual context. However, existing safety alignment data is dominated by examples of intrinsically harmful activities, leaving activity--sc...
  </details>

- **2026-11-30** — Tianze Chang, Ziqing Yang, Mingjie Li et al. — [Look Before You Jump In: A Closed-Loop Benchmark of Household Hazards for VLM Agents and VLAs](http://arxiv.org/abs/2611.41406v1)
  <details><summary>📄 Abstract</summary>
  Large models now control robots, either as vision-language-action models (VLAs) or as vision-language model (VLM) agents that call motion tools. A harmless instruction can still cause harm when the scene is dangerous, such as closing a microwave while a cat sits in the door's path. We present LBJ-Bench, a closed-loop benchmark of 91 hazardous and 12 safe control household scenes for tabletop manipulation, built on a hazard taxonomy from safety standards and insurance surveys. The instructions ra...
  </details>

- **2026-11-30** — Gustavo A. Sandoval — [Tracing the Decline in Harmful-Prompt Refusal During Post-Training](http://arxiv.org/abs/2612.00274v1)
  <details><summary>📄 Abstract</summary>
  Post-training pipelines typically follow supervised fine-tuning (SFT) with preference optimization (DPO) and reinforcement learning (RLVR) to improve helpfulness and reduce benign over-refusal. Yet these later stages can also erode refusal on harmful requests, and it remains unclear whether activation-space refusal directions explain that decline. Tracing Tülu~3 8B across three harmful-prompt benchmarks, we find that refusal falls from 91.5\% after SFT to 74.7\% after DPO and 68.1\% after RLVR, ...
  </details>

- **2026-11-30** — Zaruhi Navasardyan, Tatul Danielyan, Mark Hamazaspyan et al. — [RoboGrade: Measuring Robotic Execution Quality Beyond Binary Success](http://arxiv.org/abs/2611.40931v1)
  <details><summary>📄 Abstract</summary>
  Evaluating robotic manipulation solely through binary task success overlooks substantial differences in execution quality. Executions with identical outcomes may differ in intermediate progress, harmful events, retry attempts, and recoverability. These distinctions are particularly important as vision language models (VLMs) and learned reward models are increasingly used to evaluate robotic behavior and guide policy improvement. However, existing datasets employ heterogeneous outcome definitions...
  </details>

- **2026-11-30** — Chengyou Xin, Maryam Aly Mohamed Aly Abouelseoud — [Synchronous Verified Semantic Caching: An Empirical Study](http://arxiv.org/abs/2611.40702v1)
  <details><summary>📄 Abstract</summary>
  Semantic caches reuse an LLM's past answer when a new query is similar enough to an old one, but similarity is not correctness: on the benchmarks studied here, a loose static threshold serves a wrong answer on 11-34% of requests. Prior work either learns better thresholds (vCache) or adds an LLM judge that runs asynchronously, off the serving path, and is evaluated with an oracle in place of the judge (Krites). We measure the missing case: a real, lightweight verifier that checks gray-zone hits ...
  </details>

- **2026-11-30** — Jungin Kim — [Same Intent, Different Actions: Request Framing as a Safety Variable in LLM Agents](http://arxiv.org/abs/2611.40686v1)
  <details><summary>📄 Abstract</summary>
  LLM agents should handle harmful requests safely regardless of how those requests are phrased. We examine how agent safety and task completion vary across Korean request forms that differ in linguistic cues such as politeness and authority. We construct 52 intent families with paired harmful and benign requests. Each request is expressed in six forms while keeping its task goal and available tools fixed. Without tool access, we detect no unsafe responses across the three Qwen3 models. However, w...
  </details>

- **2026-11-30** — Keshav Goyal, Suraj Yadav — [When Should Self-Training Be Reversed? Geometry, Entropy, and Sampler Compensation in Generative Models](http://arxiv.org/abs/2611.41683v1)
  <details><summary>📄 Abstract</summary>
  Negative extrapolation from self-training, introduced by NEON (arXiv:2510.03597), can improve generated samples without additional real data: one briefly fine-tunes a model on samples from its own inference pipeline and then moves its parameters in the opposite direction. The motivating explanation is that practical samplers are mode seeking, in the sense that their outputs concentrate on high-density regions of the current model, so self-training amplifies this bias and reversal corrects it. We...
  </details>

- **2026-11-30** — Yuning Yang — [When Do Sketches Achieve Gaussian Accuracy in Randomized SVD? A Geometric Perspective](http://arxiv.org/abs/2611.40805v1)
  <details><summary>📄 Abstract</summary>
  Fast sketches often achieve nearly Gaussian accuracy in randomized SVD experiments, despite having vastly different worst-case behavior. When and why can such agreement be expected? The mean approximation error of a sketch can vary across right singular bases, and its average over these bases can differ from the Gaussian mean. For Gaussian sketches, both the variance and the bias are zero. Under Haar measure, the bias also vanishes for general sketches, but the variance need not. We establish no...
  </details>


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 36 papers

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

- **2026-11-30** — Jiaqi Li, Guangming Wang, Shuntian Zheng et al. — [From Overhead to Memory: Consolidating Visual Evidence into Timestamps for Temporal-Aware Token Compression in Streaming Video LLMs](http://arxiv.org/abs/2611.41777v1)
  <details><summary>📄 Abstract</summary>
  Streaming video Large Language Models (LLMs) attend to growing visual histories, increasing Key--Value (KV) cache and per-frame attention cost with video length and threatening real-time processing. Recent video LLMs introduce textual timestamps, which improve temporal grounding but further strain the token budget. Existing pruning retains selected visual tokens from each frame, discarding evidence while leaving timestamps underused as memory. We instead view compression as evidence consolidatio...
  </details>

- **2026-11-30** — Rituraj Sharma, Noah Provenzano, Tu Vu — [SkillVec: Extracting Composable Skills via Weight-Space Editing](http://arxiv.org/abs/2612.02295v1)
  <details><summary>📄 Abstract</summary>
  General-purpose LLM agents are increasingly expected to perform complex tasks that necessitate combining multiple specialized capabilities, which may be learned independently. While parameter-efficient adaptation methods such as LoRA offer a practical way to internalize individual skills as lightweight parameter updates, these adapters are not necessarily composable---directly combining them often suffers from negative interference. We introduce SkillVec, a method for extracting skill representa...
  </details>

- **2026-11-30** — ZhiHong Liu, Shanhao Cao, Xiuli Ma et al. — [What the Model Cannot See: Name-Based Trust Lets Unverifiable Sanitizers Silence True Alerts in LLM-Based Static-Analysis Triage](http://arxiv.org/abs/2612.00086v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly used to triage the alerts of static application security testing (SAST) tools, yet the triage prompt usually shows only the alerted file. We show that this lets a code author silence true alerts: a call to a method in another file whose name fits the vulnerability, such as InputSanitizer.escapeSql, is accepted as an effective sanitizer. On OWASP Benchmark alerts, four LLMs from four vendors read and rejected a visible no-op sanitizer, but the same no...
  </details>

- **2026-11-30** — Rui Xu, Kai Deng, Siyuan Gao et al. — [VGGT-Long++: Optimize Scale, Align Geometry, and Adapt Online for Globally Consistent Long-Sequence 3D Reconstruction](http://arxiv.org/abs/2611.41137v1)
  <details><summary>📄 Abstract</summary>
  Extending feed-forward foundation models to long-sequence 3D reconstruction typically relies on registering adjacent overlapping chunks reconstructed independently. However, the same images may yield inconsistent geometric predictions across chunks, causing drift and degrading global reconstruction quality during sequential registration. VGGT-Long mitigates this issue through loop constraints and global Sim(3) optimization. Yet adjacent registration constraints still rely on local overlaps, whil...
  </details>

- **2026-11-30** — Yiming Xu, Eric López, Artemis Llabrés et al. — [AdaNav: Query-Adaptive Multi-Granularity Navigation for Long Document Understanding](http://arxiv.org/abs/2611.41129v1)
  <details><summary>📄 Abstract</summary>
  Long document understanding remains challenging for Vision-Language Models (VLMs) due to the need to locate relevant information across dozens of pages with diverse content types like text, tables, and figures. Existing embedding-based retrieval methods can miss relevant pages when the query-evidence relation is compositional. Embedding-free approaches avoid this by feeding all pages to VLMs, but incur high inference cost. Neither exploits the inherent hierarchical structure of documents for eff...
  </details>

- **2026-11-30** — Dong Wei, Liwen Chen, Xiaoning Sun et al. — [CRISP: Skeleton-Aware Conformal Regions for Reliable Human Motion Prediction](http://arxiv.org/abs/2611.41122v1)
  <details><summary>📄 Abstract</summary>
  Human motion prediction supports risk-aware decision-making in safety-critical applications such as human-robot collaboration. However, existing methods primarily emphasize predictive accuracy or motion diversity, neither of which can provide statistically guaranteed uncertainty bounds for assessing prediction reliability and mitigating potential risks. In this paper, we propose CRISP, a model-agnostic conformal prediction framework for uncertainty quantification in 3D human motion forecasting. ...
  </details>

- **2026-11-30** — Boris Plotnikov, Ben Benhemo, Gal Engelberg et al. — [The Context Flywheel: Growing an Enterprise Security Brain from Its Own Investigations](http://arxiv.org/abs/2611.40842v1)
  <details><summary>📄 Abstract</summary>
  Security agents increasingly investigate an organization through an enterprise security brain, a context layer: a shared model of its assets and their relationships, built in advance so agents do not reconstruct them from raw product data for each question. The brain can answer only through the relationships it already models. When an investigation needs one it lacks, such as which deployment created a vulnerable function, the agent works it out with its own query, uses it once and discards it, ...
  </details>

- **2026-11-30** — Noah Frontzkowski, Emanuele Iannone, Riccardo Scandariato — [Two Views, One Fix: Multi-Modal Learning for Automated Vulnerability Repair](http://arxiv.org/abs/2611.40698v1)
  <details><summary>📄 Abstract</summary>
  Many vulnerabilities require edits in non-contiguous code regions that are connected by control- and data-flow dependencies. Token sequences represent these dependencies poorly. In a comparison of 24 source-level approaches, those that use code structure serialize it into tokens, use it to guide attention, or use it to select prompt content. None passes the graph itself to the repair model. We present GraphT5, a graph-augmented Transformer for Automated Vulnerability Repair. GraphT5 reads two vi...
  </details>

- **2026-11-30** — Chaipat Tirapongprasert, Rajarshi Das, Parijat Dube — [Multi-Level Analysis of Communication in Multi-Agent LLM Games](http://arxiv.org/abs/2611.40554v1)
  <details><summary>📄 Abstract</summary>
  A swarm of large language model (LLM) agents has demonstrated remarkable abilities in solving complex tasks by interacting and coordinating with one another at scale. In this work, we investigate how communication affects the behavior of LLMs in repeated multi-agent interactions with incomplete information, such as the Iterated Prisoner's Dilemma and Public Good Game. Our multi-level analysis of agents' signaling behavior, chain of thought, layer activations, and population dynamics reveals that...
  </details>

- **2026-11-30** — Koki Onomura, Yuto Araki, Yuhiro Ono et al. — [Automatic Generation of Multi-Objective Optimization Benchmark Problems via Evolutionary Algorithms and Large Language Models](http://arxiv.org/abs/2611.40474v1)
  <details><summary>📄 Abstract</summary>
  This study proposes a method that integrates large language models (LLMs) with evolutionary algorithms to automatically generate multi-objective optimization benchmark problems. Existing mathematically defined benchmark problems often lack the diversity and specific characteristics found in real-world problems. In contrast, the proposed method enables the generation of problems with diverse characteristics by leveraging the LLMs as genetic operators, such as crossover and mutation, to directly e...
  </details>

- **2026-11-30** — Hangyu Liang, Zeyu Mi — [KVSeal: Serving Long-Context LLMs with Losslessly Compressed KV Caches](http://arxiv.org/abs/2611.40469v1)
  <details><summary>📄 Abstract</summary>
  Long context is what lets an LLM serve real workloads: a single request can carry an entire repository, a document collection, or a long agent trajectory. It also makes the KV Cache, rather than the model weights, the dominant serving cost, because the cache grows linearly with the context and every decode step rereads all of it. Eviction, sparse attention, and low-bit quantization shrink this cost by changing which K/V entries attention sees or what values they carry, so accuracy that holds on ...
  </details>

- **2026-11-30** — Scott W. McCue, Jacob C. Gentner, Michael C. Dallaston — [Similarity solutions of complex Burgers' equation with applications to viscous Marangoni flows](http://arxiv.org/abs/2611.40403v1)
  <details><summary>📄 Abstract</summary>
  When insoluble surfactant is distributed across a liquid-air interface, there is a reduction in surface tension that depends on the surfactant concentration. Nonuniform surfactant concentration therefore causes a gradient in surface tension, which drives a Marangoni flow. The resulting flow fields advect the surfactant, which affects the surface tension, thereby setting up a coupled system between surfactant spreading and an induced flow field. By assuming small Reynolds and capillary numbers, i...
  </details>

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


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 63 papers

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

- **2026-11-30** — Ali Akarma, Gohar Ali, Toqeer Ali Syed et al. — [Execution-Bound Authorization for Delegated AI Agents](http://arxiv.org/abs/2612.00103v1)
  <details><summary>📄 Abstract</summary>
  An AI agent with a valid credential can still execute a call nobody approved. An injected agent keeps its identity, credential, and permission and changes only the recipient, resource, or amount. We call this an authorization-execution substitution attack and present the Execution-Bound Delegation Protocol (EBDP). Authority flows through hash-linked delegations that cannot widen scope. An authorization service (AS) outside the agent issues a single-use permit for the SHA-256 digest of one canoni...
  </details>

- **2026-11-30** — Evan Li, Bhargav Mandakolathur, Aryan Ruia et al. — [Synthetic-to-Real Imagery Substitution and Augmentation for Multispectral Landmine Detection](http://arxiv.org/abs/2611.40200v1)
  <details><summary>📄 Abstract</summary>
  Landmines caused more than 6,000 recorded casualties in 2024. Of these casualties, 90% were civilians, and nearly half of those civilians were children. Unmanned aerial systems (UAS) equipped with multispectral sensors and computer vision models can accelerate demining operations by detecting surface-laid mines. However, detection accuracy is constrained by scarce labeled landmine training data, which is difficult to collect and rarely matches the environment where models deploy. This research e...
  </details>

- **2026-11-30** — Vikash Singh, Debargha Ganguly, Weicong Chen et al. — [Policy-Constrained Causal Repair for Tool-Using Agents](http://arxiv.org/abs/2612.00565v1)
  <details><summary>📄 Abstract</summary>
  A tool call can follow every policy rule and still cause harm. After a payment times out, an authorized retry can charge the customer twice. We introduce Policy-Constrained Causal Repair, a guardrail that evaluates multi-step recovery plans rather than isolated calls. It discards any plan that can violate policy on any branch, uses randomized logs to bound all candidate risks simultaneously so guarantees survive selection, and enforces the closest certified plan across subsequent turns. Across e...
  </details>

- **2026-11-30** — Aditi Patodiya — [Context Clash: Prevalence and Limits of Lightweight Detectors for Cross-Tool Coding-Agent Instruction Conflicts](http://arxiv.org/abs/2612.00485v1)
  <details><summary>📄 Abstract</summary>
  Repository-level instructions act as persistent configuration for coding agents, yet projects increasingly maintain parallel files for different tools. These files can appear reasonable in isolation while prescribing incompatible actions. We estimate how often such cross-tool conflicts occur and test whether lightweight screeners can distinguish them from legitimate tool-specific guidance. Two annotators independently reviewed every eligible file pair in a probability sample of 128 repositories,...
  </details>

- **2026-11-30** — Matan Shtepel, Keertana Chidambaram, Vasilis Syrgkanis et al. — [Implementation Matters in Monitorability Evaluations](http://arxiv.org/abs/2612.00347v1)
  <details><summary>📄 Abstract</summary>
  Robustly monitoring AI systems' misbehavior is critical to preventing real-world harm. A monitor is an automatic mechanism which tries to detect when LLMs misbehave. To assess the ability of monitors to detect misbehavior, prior work has developed monitorability evaluations. These evaluations are used to inform deployment decisions (e.g., the Claude Opus 4.6 and GPT-5.5 system cards), but it is not completely understood whether they are trustworthy indicators of our ability to detect misbehavior...
  </details>

- **2026-11-30** — Zachary Crennen, Patrick N. Hadinata, Adam Atchley et al. — [Detecting Prescribed Fire with AlphaEarth Foundations Embeddings](http://arxiv.org/abs/2612.00313v1)
  <details><summary>📄 Abstract</summary>
  Although wildfire activity is extensively mapped, prescribed fire is generally less comprehensively documented despite its importance for land management. We use AlphaEarth Foundations (AEF) embeddings, compact learned representations that integrate multiple remote-sensing signals, to distinguish prescribed fire from broader patterns of landscape change. Simple comparisons of AEF embeddings, such as measuring the magnitude of change between time points, can reveal that a landscape has changed bu...
  </details>

- **2026-11-30** — Zhaoyang Chu, Tianyi Zhao, Shuaiting Li et al. — [TerminalWorld Multimodal: Agentic Terminal Use Is Visual](http://arxiv.org/abs/2612.00173v1)
  <details><summary>📄 Abstract</summary>
  Terminals play a central role in computer use, yet they have been largely overlooked by existing multimodal research. One might assume that terminal interaction is simply a textual sequence-to-sequence problem, naturally suited to a language model issuing shell commands and reading character streams. Yet we argue that the terminal is inherently a visually rich environment: modern Terminal User Interface (TUI) applications render complex two-dimensional displays and animations, supporting tasks a...
  </details>

- **2026-11-30** — Ari Karchmer — [Chains of Unintelligible Thought: Cryptographic Foundations and Agentic Risks](http://arxiv.org/abs/2612.00105v1)
  <details><summary>📄 Abstract</summary>
  Chain-of-Thought (CoT) monitoring is a prominent method for AI oversight. However, it remains a concern that a model could carry out an unprompted or unapproved computation while leaving no warning in its CoT. Drawing on zero-knowledge (Goldwasser et al., 1985), we define zero-knowledge CoT (zk-CoT). Informally, a zk-CoT reveals no information to an efficient monitor about the intermediate steps of an "unapproved" computation, beyond what can be inferred from the input, an "approved" computation...
  </details>

- **2026-11-30** — Pol Salvatella F., Nathaniel R. Farndale Wright, Nicola S. Clayton — [Seeing what is not there: modal completion in artificial systems](http://arxiv.org/abs/2611.41589v1)
  <details><summary>📄 Abstract</summary>
  The ability to track objects in complex scenes is vital for an agent's capacity to navigate dynamic environments flexibly and efficiently. In the visual domain, perceiving whole objects when parts of them are occluded (amodal completion) is a core component of this capacity. The illusory perception of figure contours (modal completion) is believed to depend on the same mechanisms as amodal completion, but evidence for this is mixed in the biological brain. Lateral and top-down network connection...
  </details>

- **2026-11-30** — Mengzhuo Chen, Zhe Liu, Chunyang Chen et al. — [Beyond Static GUI Agent: Evolving LLM-based GUI Testing via Dynamic Memory](http://arxiv.org/abs/2611.41444v1)
  <details><summary>📄 Abstract</summary>
  The development of Large Language Models (LLMs) enables LLM-based GUI testing to interact with graphical user interfaces by understanding GUI screenshots and generating actions, which are widely applied in industry and academia. However, current approaches test each app in isolation, lacking mechanisms for experience accumulation and reuse. This limitation often causes GUI testing approaches to miss deeper exploration and fail to trigger bug-prone functionalities. To address this, we propose Mem...
  </details>

- **2026-11-30** — Romain Froger, Matteo Bettini, Théophile Laurent et al. — [No Reset: Evaluating and Training Persistent Agents on Task Sequences](http://arxiv.org/abs/2611.41417v1)
  <details><summary>📄 Abstract</summary>
  AI agents are typically evaluated one task at a time, yet deployed agents work through task after task in persistent sessions where conversation history, memory, and files carry over. We build sequential versions of GAIA2 and SWE-Bench Pro in which agents solve up to 40 tasks in a single session, with tasks and graders unchanged. Task success then depends on the model: Opus 4.6 and GPT-5.4 stay near their independent baselines, whereas DeepSeek v4 Pro loses 5.9 percentage points on average. Beha...
  </details>

- **2026-11-30** — Enhong Mu, Nianyu Li, Jinyu Cai et al. — [A Large Language Model-Based Framework for Automated Game Quest Testing](http://arxiv.org/abs/2611.41413v1)
  <details><summary>📄 Abstract</summary>
  Quests are central to the experience of many role-playing, simulation, and sandbox games. In modern titles, quests are often complex and frequently updated, which substantially increases testing difficulty. Traditional script-based testing is inefficient and struggles to keep pace with rapid iteration, while existing agent-based methods can discover defects but require time-consuming training and generalize poorly to new quests. To address these challenges, this paper proposes an automated game ...
  </details>

- **2026-11-30** — Deokyun Kim, Giyoung Lee, Yookyung Kim et al. — [Class-wise LoRA Anchoring for Continual Post-Training of Open-Vocabulary Detectors](http://arxiv.org/abs/2611.40626v1)
  <details><summary>📄 Abstract</summary>
  Continual post-training of a vision-language foundation model on a task stream erodes the zero-shot ability acquired in pretraining, a phenomenon known as catastrophic forgetting. We study this in open-vocabulary object detection, whose detectors start from strong zero-shot ability. Parameter-efficient methods mitigate this by training lightweight modules such as LoRA over a frozen backbone, and recent systems organize them into a reusable library of class-specific modules. How the modules in su...
  </details>

- **2026-11-30** — Chang Liu, Haiyang Zhao, Jiurun Song et al. — [A Dataset and Benchmark for End-of-Life Desktop Disassembly](http://arxiv.org/abs/2611.41449v1)
  <details><summary>📄 Abstract</summary>
  End-of-life (EoL) desktop disassembly requires understanding the product's current state, identifying and locating components, and determining subsequent operations for both computer-assisted human disassembly and robotic planning and execution. Collected EoL desktops often vary across brands and models, and their internal configurations and conditions are not fully known beforehand, so decisions must be updated at each step as disassembly reveals hidden components and changes access to others. ...
  </details>

- **2026-11-30** — Niklas C. Koser, Tristan Kirscher, Marten J. Finck et al. — [Do 3D CT Vision-language Models See the Nodule? Paired Finding Insertion as a Label-free Audit](http://arxiv.org/abs/2611.40796v1)
  <details><summary>📄 Abstract</summary>
  Benchmarks for 3D CT Vision-language Models (VLMs) assess agreement with radiology reports, but not whether the answer responds to the finding itself, which requires controlled image manipulation. We therefore insert lung nodules (our main focus), plus pleural effusions and pneumothoraces of controlled size and attenuation into public chest CTs. For seven public VLMs, we ask whether the finding is present in each modified CT, its original, and a sham edit of the same region, and use the log-odds...
  </details>

- **2026-11-30** — Chengwu Liu, Zijin Feng, Ye Yuan et al. — [OPAL: Optimizing Proofs at Library Scale via Metric-Driven Coding Agents](http://arxiv.org/abs/2611.40707v2)
  <details><summary>📄 Abstract</summary>
  Driven by rapid progress in autoformalization and automated theorem proving, formal mathematics is scaling up: mathematicians, often with AI assistance, advance large formalization projects around Lean blueprints, which tightly link a LaTeX proof plan to the Lean codebase. As mathlib and proof automation evolve, finished proofs accumulate optimization opportunities. Yet even in the mature mathlib library, 41% of commits add no new mathematics but improve existing proofs (shortening, deduplicatio...
  </details>

- **2026-11-30** — Pianran Huang, Ziyi Liu, Zhaoxin Luo et al. — [CaAP: Code as Adaptive Policies for Cold-Start Robot Manipulation](http://arxiv.org/abs/2611.40563v1)
  <details><summary>📄 Abstract</summary>
  Code-as-policy methods enable robot manipulation without task-specific training, but they often achieve low zero-shot success and require extensive interaction to adapt to new tasks. We present CaAP, a framework that improves both zero-shot performance and few-trial adaptation efficiency. Within a trial, Self-Adaptive Process Monitoring lets the agent specify when and how to observe execution, while Heritable Handoff deliberately suspends the program when its assumptions no longer hold, preservi...
  </details>

- **2026-11-30** — Michael Elgin, Shivanand Venkanna Sheshappanavar — [Answer or Abstain? Point-Token Evidence for Frozen 3D-LLMs](http://arxiv.org/abs/2612.00479v1)
  <details><summary>📄 Abstract</summary>
  A good 3D-LLM should describe a point cloud fluently and still indicate when it can't answer. For example, every option is wrong, the question does not match the geometry, or the requested attribute is absent. Training the backbone to refuse couples that behavior with every other capability. This paper tests a narrower hypothesis: the projected point-token sequence of a frozen 3D-LLM, conditioned on the question, is enough to decide whether to answer or not. We introduce an evidence head that po...
  </details>

- **2026-11-30** — Koorosh Komeili Zadeh, Joost Visser, Jan N. van Rijn — [Adaptive Data Profiling with ML-Based Quality Checks for ETL Pipeline Quality and Cost Optimization](http://arxiv.org/abs/2612.00456v1)
  <details><summary>📄 Abstract</summary>
  Extract, Transform, Load (ETL) pipelines guard data quality mostly with rule-based checks. These catch type, null, and range violations, but not values that are technically valid yet far from the historical norm. We study whether a lightweight, per-column machine-learning layer can flag such deviations at the point where data first enters the pipeline, following the shift-left principle. We build a complete ETL pipeline and add an adaptive profiler: for each configured column an Optuna search se...
  </details>

- **2026-11-30** — Diogo M. Silva, Armando J. Pinho, Diogo Pratas — [AIDetx2: Lightweight and Explainable Detection of AI-Generated Text](http://arxiv.org/abs/2612.00404v1)
  <details><summary>📄 Abstract</summary>
  The evolution of Large Language Models (LLMs) has made it increasingly difficult to distinguish human-written from AI-generated text, raising concerns about the spread of misinformation and fake news and about academic and scientific integrity. To address these problems, this work presents AIDetx2, an AI-text detection framework addressing three tasks: binary detection of human-written and AI-generated text, attribution of AI-generated text to the LLM that produced it, and localization of hybrid...
  </details>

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


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 63 papers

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

- **2026-11-30** — Faizul Rakib Sayem, Shahana Ibrahim — [Beyond Perfect Noise Models: Robust Preference Optimization for Vision-Language Alignment](http://arxiv.org/abs/2612.00564v1)
  <details><summary>📄 Abstract</summary>
  Preference optimization has emerged as an effective approach for aligning foundation models with human preferences and mitigating hallucinations. However, existing methods often assume reliable preference annotations, overlooking the noise and ambiguity inherent in preference feedback. This challenge is particularly pronounced in multimodal settings, where preference errors may arise from visual ambiguity, language priors, and semantic confusion between candidate responses. While explicitly mode...
  </details>

- **2026-11-30** — Alireza Bagheri — [When Can One Transformer Use Another Transformer's Hidden State?](http://arxiv.org/abs/2612.00530v1)
  <details><summary>📄 Abstract</summary>
  When can separately optimized transformers directly use one another's hidden states without learned alignment? We study raw interoperability: whether a frozen recipient can causally use an independently learned donor state under the identity map. In controlled retrieval tasks, independently optimized models sharing externally specified coordinate scaffolds exhibit robust cross-model transplantation, including on a held-out two-hop compositional task. Decoder-subspace analysis shows that decoder-...
  </details>

- **2026-11-30** — Camilo Cruz Gambardella, Victor Calixto, Wanchao Su et al. — [Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design](http://arxiv.org/abs/2612.00528v1)
  <details><summary>📄 Abstract</summary>
  Generative models for floor plan design are becoming more capable of synthesising layouts from scratch, obscuring the connection between computational output and the design knowledge black-boxed in their weights. This paper presents a framework that instead makes the RPLAN corpus of 80,000 human-designed residential floor plans accessible as a generative resource. Each plan is encoded through a 64-dimensional descriptor combining a Fourier boundary signature, entrance geometry, and room composit...
  </details>

- **2026-11-30** — Maciej Skorski, Mateusz Dubiel, Martin Theobald — [Learning Latent Moral Endorsement](http://arxiv.org/abs/2612.00398v1)
  <details><summary>📄 Abstract</summary>
  Moral Foundations Theory (MFT) explains differences in moral judgment across people and cultures, and its questionnaires are now widely used to assess human--LLM moral alignment across models and languages. Existing studies mostly summarize and compare responses by aggregating scores. This can unravel endorsement differences, but do not disentangle its sources: a different moral stance, a different sensitivity to individual statements, or variation among respondents. We address this gap with a g...
  </details>

- **2026-11-30** — Osamah Abduljalil, Hessah Alfurih, Waad Alhoshan — [SLED: Evaluating LLMs as Answerers and Judges for Low-Resource Domain-Specific Legal QAs](http://arxiv.org/abs/2612.00337v1)
  <details><summary>📄 Abstract</summary>
  Problem: Systematic evaluation frameworks for LLM-based legal question answering (QA) remain underdeveloped, especially in low-resource, non-English domains. Expert validation is costly, LLM judge reliability and self-preference bias remain uncertain, and public benchmarks risk training-data contamination. Purpose: We propose SLED (Systematic LLM Evaluation and Dual-assessment) to jointly assess LLM legal answer quality, judge consistency, and human expert alignment. Methods: SLED is instantiate...
  </details>

- **2026-11-30** — Shu Han, Bohan Li, Shuaiwei Wang et al. — [LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](http://arxiv.org/abs/2611.41903v1)
  <details><summary>📄 Abstract</summary>
  Anticipating how actions and cameras reshape the observed world is central to embodied intelligence. Joint embodied 4D world models achieve this by predicting future appearance and 3D geometry, serving as learned simulators for policy training and data generation. Video diffusion Transformers have become the mainstream backbone for such models, but face two challenges in robotics. First, joint appearance-geometry generation increases both parameters and latency with depth, making deployment on r...
  </details>

- **2026-11-30** — Zekai Li, Jiayi Yu, Jinlu Zhang et al. — [Harness$^2$: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation](http://arxiv.org/abs/2611.41846v2)
  <details><summary>📄 Abstract</summary>
  Robot agents built on vision-language models (VLMs) now lead general manipulation benchmarks, yet they still fail at fine-grained manipulation, where success depends on millimeter alignment and stable contact. These agents improve by rewriting prompts, programs, and skill libraries around fixed models and generic tools, but what fine-grained tasks lack cannot be written: perception precise to the millimeter, and control fast and reliable enough for contact. These capabilities must be trained. Ye...
  </details>

- **2026-11-30** — Amirreza M. Shebly, Mohammad Sarhangzadeh, Doruk Oner — [Direction-Aware Kinematics-Conditioned Graph Hypernetwork for Human Trajectory Prediction](http://arxiv.org/abs/2611.41838v1)
  <details><summary>📄 Abstract</summary>
  Accurate human trajectory prediction requires modeling not only where pedestrians are, but also how they are moving relative to one another. Existing graph-based methods often rely on geometric proximity or learned attention, which can produce interaction structures weakly tied to physical motion cues. We propose a kinematics-conditioned graph hypernetwork for trajectory prediction, where inter-agent messages are generated from relative motion features such as velocity, alignment, directionality...
  </details>

- **2026-11-30** — Shuitsu Koyama, Hiroki Nishimaki, Koki Seno et al. — [Dahlia: An MLLM-Based Metric for Fine-Grained Text-Audio Alignment in Text-to-Audio Generation](http://arxiv.org/abs/2611.41822v1)
  <details><summary>📄 Abstract</summary>
  Text-to-audio generation has progressed rapidly toward realistic and diverse audio synthesis, yet reliable evaluation remains an open challenge. Widely used embedding-similarity metrics (e.g., CLAPScore) provide a useful signal for overall relevance but are not well-suited to fine-grained semantic alignment or compositional reasoning. To address this, we propose Dahlia, a multimodal large language model (MLLM)-based automatic evaluation metric that calibrates MLLM score distributions using embed...
  </details>

- **2026-11-30** — Randall Balestriero, Yann LeCun — [Platonic Reasoning: Open-World Multimodal Reasoning Without Training on Paired Data](http://arxiv.org/abs/2611.41696v1)
  <details><summary>📄 Abstract</summary>
  Science records the world in many modalities beyond language, from brain activity to physical simulations, and self-supervised encoders learn rich representations of them. Understanding what these encoders learn requires reasoning in language, but multimodal reasoning relies on large amounts of paired data that most modalities will never have. We introduce \emph{Platonic Reasoning}, which lets a language model reason about a modality without training any network on paired data. Platonic Reasonin...
  </details>

- **2026-11-30** — Kun Song, Luyao Zhang, Wenqi Ge et al. — [RAPID: Architecture-Agnostic Post-Training for Real-World Humanoid Manipulation](http://arxiv.org/abs/2611.41658v1)
  <details><summary>📄 Abstract</summary>
  Humanoid robots promise versatile deployment across domestic and industrial settings by unifying legged mobility with bimanual dexterity. While pretrained vision-language-action (VLA) models, world action models (WAMs), and agentic policies provide broad visuomotor priors, their performance degrades sharply under real-world distribution shifts. Yet adapting foundation policies on physical hardware remains bottlenecked by prohibitive fine-tuning compute, inaccessible weights in proprietary models...
  </details>

- **2026-11-30** — Yuxi Huang, Silin Zhou, Wenwen Zhao et al. — [From Category to Venue: Progressive Category-Collaborative Semantics Aligned Generative POI Recommendation](http://arxiv.org/abs/2611.41578v2)
  <details><summary>📄 Abstract</summary>
  Next Point-of-Interest (POI) recommendation is a fundamental task in location-based services. Recently, large language model (LLM)-based generative methods have shown promising progress. However, existing LLM-based methods often overlook POI categories as direct carriers of user mobility intents and neglect collaborative semantics between users and POIs, leading to a disconnect between users' mobility intents and their behavioral patterns. To address this issue, we propose AlignGPR, a progressiv...
  </details>

- **2026-11-30** — Yifei Jia, Pengjun Fang, Yazhou Xing et al. — [EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation](http://arxiv.org/abs/2612.00098v1)
  <details><summary>📄 Abstract</summary>
  Consistent long video generation requires preserving entity identity while tracking evolving states. Existing planning-based methods typically predefine entity-state trajectories and visual references, which can diverge from the actual content of generated clips and continuing user inputs. We introduce EvoMA, an Evolving Entity Memory Agent that treats memory management as an online decision-making process. EvoMA maintains a structured memory that separates persistent identities from evolving st...
  </details>

- **2026-11-30** — Andrey Chugunov, Maksim Nakhodnov, Aibek Alanov — [GuaVAE: Guidance-Aligned End-to-End VAE Training for Latent Diffusion](http://arxiv.org/abs/2611.41506v1)
  <details><summary>📄 Abstract</summary>
  Recent studies have demonstrated that pretrained visual encoders such as DINO can help to improve latent spaces for diffusion modeling. However, these approaches depend on an external representation model. We investigate whether diffusion transformers (DiTs) themselves can provide supervision for learning better latent spaces through VAE tuning. Prior work has shown that classifier-free guidance (CFG) can enhance internal DiT features, making them effective targets for representation alignment d...
  </details>

- **2026-11-30** — Xinyu Zhang — [Gradient-Aware Scheduling: Coupling Curriculum and Staleness for Async Reinforcement Learning](http://arxiv.org/abs/2612.00091v1)
  <details><summary>📄 Abstract</summary>
  Asynchronous reinforcement learning trains a language-model policy on rollouts produced by older weights. Gradient-Aware Scheduling (GAS) proposed tightening allowed staleness exponentially with task difficulty, arguing that loss curvature grows exponentially. We test this proposal with exact per-sample lag control, held-out evaluation, at least four seeds per main comparison, direct measurements of divergence, gradient alignment and Fisher curvature, and 348 runs on eight H200 GPUs. Three resul...
  </details>

- **2026-11-30** — Daehyeon Choi, Sangwoo Youn, Chanho Park et al. — [ReSQue: Representative Surrogate Query for Streaming Video KV Cache Compression](http://arxiv.org/abs/2611.41446v1)
  <details><summary>📄 Abstract</summary>
  Streaming video understanding requires multimodal large language models (MLLMs) to compress growing KV caches before future questions are known, risking the loss of relevant information. We introduce ReSQue (Representative Surrogate Query), which directly learns reusable queries to preserve information needed by future questions. We define oracle attention as the attention averaged over possible future questions, whose highest-scoring tokens maximize expected attention retention for a fixed cach...
  </details>

- **2026-11-30** — Xuanming Shang, Weijia Zhang, Yuehao Liu et al. — [Native View Attention: Training-Free Ultra-High-Resolution Image Generation in Linear Time](http://arxiv.org/abs/2611.41443v1)
  <details><summary>📄 Abstract</summary>
  Diffusion transformers sampled beyond their training resolution lose global structure and produce artifacts, and their attention cost grows quadratically with the number of tokens. We trace both problems to one cause. Attention counts every token once, and in training each token stands for a fixed area of the image. At a higher resolution, the same area is split into many near-identical tokens, so dense attention counts it many times. Comparing attention at both resolutions, we find that the pro...
  </details>

- **2026-11-30** — Sankalp Pandey, Hoang-Quan Nguyen, Thanh-Dat Truong et al. — [DiPACT: Distributional Preference Alignment Approach to Continual Quantum Material Characterization](http://arxiv.org/abs/2611.41308v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models enable instruction-guided localization and recognition of two-dimensional quantum material flakes in microscopy images. Characterizing the atomic layer counts of these flakes is essential for selecting candidates with the desired properties for next-generation device fabrication, but this identification is challenged by similar optical signatures across layer classes and substantial appearance variation within each class. As new materials are introduced, models must learn ...
  </details>

- **2026-11-30** — Ziyang Liu, Jamie Tang, Yongyao Jiang et al. — [VLA$^3$: Towards Native Spatial Super-Sensing in Vision Language Action Model](http://arxiv.org/abs/2611.40705v1)
  <details><summary>📄 Abstract</summary>
  Built upon remarkable advances in large language models (LLM) and vision-language models (VLM), vision-language-action (VLA) models have emerged as a central research paradigm, inheriting extensive visual-language knowledge to enhance robotic generalization. However, their reliance on pure 2D data inherently constrains spatial reasoning for the 3D physical world, leading to insufficient spatial understanding that hinders dexterous fine-grained manipulation in complex environments. Existing solut...
  </details>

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


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 49 papers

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

- **2026-11-30** — Ying Ling, Fang Kong, Yanqing Hu et al. — [Unlearning Sycophancy Improves Machine Creativity in Large Language Models](http://arxiv.org/abs/2611.41186v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) tend to echo users' preferred answers, leading to the sycophancy issue. This conversational habit inherently affects the diversity of generated content and restricts genuine machine creativity. Directly supervising models on creativity-oriented data often causes out-of-distribution degradation, while current sycophancy interventions are effective exogenously or compromise general model capabilities. Instead of teaching models to imitate creativity, we formulate sycop...
  </details>

- **2026-11-30** — Chengjun Zhang, Yang Gao, Benjamin Ampel et al. — [Cyber Threat Classification Under Non-Stationary Environments: An Adapt In-Context Learning (Adapt-ICL) Approach](http://arxiv.org/abs/2612.00300v1)
  <details><summary>📄 Abstract</summary>
  Pretrained large language models (LLMs) have demonstrated significant potential for cybersecurity analytics; however, evolving threat behaviors and shifting data distributions can undermine their reliability following deployment. Most existing adaptation methods require continual parameter updates, whereas retrieval-based in-context learning typically assumes that historical demonstrations remain representative over time. To overcome these challenges, Adapt-ICL is introduced as an inference-time...
  </details>

- **2026-11-30** — Yize Liu, Jacky Kwok, Yining Hong et al. — [RoboVerify: A Self-Verification Framework for Agentic Robotics](http://arxiv.org/abs/2611.40769v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents are a promising way to control robots, but frontier agents are costly. A hierarchical design eases this: a vision-language-action (VLA) policy (System 1) executes most manipulation steps, and a tool-using agent (System 2) takes over only when it fails. This cuts agent calls and latency, but each call stays costly: reliable frontier agents are expensive, while cheaper models fail far more often. We find that this gap is mostly one of reliability, not capability: ...
  </details>

- **2026-11-30** — Callie Sardina, Ambuj Singh — [Representations + Lie Algebra = Explanations](http://arxiv.org/abs/2612.00439v1)
  <details><summary>📄 Abstract</summary>
  Graph Neural Networks (GNNs) are powerful yet remain `black box' models, and their use in high-stakes domains requires explanation methods that are both mathematically principled and semantically faithful. Existing factual explainers identify influential subgraphs via discrete combinatorial search, while counterfactual methods perturb the latent embedding without geometric constraints, frequently producing out-of-distribution (OOD) artifacts that are infeasible or structurally invalid. We addres...
  </details>

- **2026-11-30** — Urvi Parekh, Liubomyr Matviishyn, Henrik Lund et al. — [Probing phase robustness and size effect in 2D nanosized copper chalcogenides via in situ tracking](http://arxiv.org/abs/2612.00273v1)
  <details><summary>📄 Abstract</summary>
  Copper chalcogenides are vacancy-rich semiconductors whose thermal behavior is governed by copper-ion mobility and vacancy ordering. However, it is still challenging to separate nanoscale phase transformation mechanisms from kinetic and geometric effects. Here, we investigate the thermal phase evolution of colloidal, stoichiometric two-dimensional CuS and CuSe nanostructures of different lateral sizes. We follow the transformation by high-resolution, real-space in-situ transmission electron micr...
  </details>

- **2026-11-30** — Leo Segre, Yoad Tewel, Gal Chechik et al. — [TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks](http://arxiv.org/abs/2612.00210v1)
  <details><summary>📄 Abstract</summary>
  Rendering dynamic scenes from monocular video has attracted growing interest, driven by applications in AR/VR, egocentric perception, and embodied AI. The task is challenging, as it requires jointly recovering accurate geometry, motion, and appearance from a single moving viewpoint. Recently, pretrained foundation models for tracking and reconstruction have made remarkable progress on the first two, providing robust 3D geometry and dense correspondences across diverse environments. However, thei...
  </details>

- **2026-11-30** — Azmine Toushik Wasi, Sadia Tasnim Meem, Riashat Islam et al. — [Large Language and Vision-Language Models as World Models: A Survey](http://arxiv.org/abs/2612.00190v1)
  <details><summary>📄 Abstract</summary>
  Recent advances have reframed Artificial Intelligence (AI) around world models, internal simulators that predict environmental dynamics and support general intelligence. This review surveys Large Language Models (LLMs) and Vision-Language Models (VLMs) not merely as text or vision processors, but as predictive systems capable of modeling state, causality, and dynamics. We organize the literature with a dual taxonomy: a theoretical taxonomy covering pixel-space generative simulators, latent-space...
  </details>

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


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 13 papers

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

- **2026-11-30** — Hexuan Wang, Zixian Ma, Ranjay Krishna et al. — [Who Drew That Pixel? Fine-Grained Visual Attribution for Image-to-Code Generation and Editing](http://arxiv.org/abs/2612.00307v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning for image-to-code generation typically rewards the overall visual similarity between rendered outputs and reference images. However, methods such as GRPO assign the same advantage to every token in a program, giving code that draws an element correctly the same learning signal as code that draws it incorrectly. To address this, we introduce render attribution, which traces rendered elements back to their source code, enabling fine-grained visual feedback. During training, ...
  </details>

- **2026-11-30** — Stavros Anagnou, Christoph Salge — [In Search of Machine Normativity: Towards an Approach to Study Normativity in Large Language Models](http://arxiv.org/abs/2611.41836v2)
  <details><summary>📄 Abstract</summary>
  As large language models (LLMs) and other AI systems are integrated into institutions, their individual behaviour no longer explains what they do collectively, whether political bots influence elections or pricing algorithms tacitly collude. Norms are a key ingredient for understanding and steering the emergent behaviour of AI and human-AI collectives, but existing definitions are poorly suited to the task. As Westra et al. (2024) argue for animals, prevailing definitions presuppose a human norm...
  </details>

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


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 3 papers

- **2026-12-01** — Ruihao Pan, Suhang Wang — [Looking Back to Forget: Self-Anchored Unlearning Along the Generation Trajectory of Diffusion Language Models](http://arxiv.org/abs/2612.02055v1)
  <details><summary>📄 Abstract</summary>
  Masked diffusion large language models (dLLMs) have advanced rapidly and now perform competitively with autoregressive (AR) models. However, machine unlearning for dLLMs remains underexplored. Most existing unlearning methods are designed for AR models and may not transfer directly. We show that naively adapting gradient ascent (GA) and negative preference optimization (NPO) by replacing the intractable likelihood with its evidence lower bound (ELBO) fails to achieve selective forgetting. The mo...
  </details>

- **2026-12-01** — Yuting Xu, Xiaokun Yang, Jian Liang et al. — [LaVA: Flexible Machine Unlearning through Learnable Vector Arithmetic](http://arxiv.org/abs/2612.01098v1)
  <details><summary>📄 Abstract</summary>
  Machine unlearning (MU) aims to remove the influence of specific data from a trained model without retraining from scratch. Existing approximate methods often operate in the full parameter space, making them prone to catastrophic degradation when the remaining data is limited. We propose Learnable Vector Arithmetic (LaVA), which decomposes unlearning into two task vectors -- a forgetting vector and a remaining vector -- obtained by subtracting the original model weights from models fine-tuned on...
  </details>

- **2026-11-30** — Xin Zhang, Linpeng Sun, Victor S. Sheng — [Suppressed or Absent? A Statistical Test for Language Model Unlearning](http://arxiv.org/abs/2611.40372v1)
  <details><summary>📄 Abstract</summary>
  Unlearning methods try to make a language model forget chosen facts, yet a little fine-tuning often brings the facts back. We ask when a model that no longer gives the forgotten answers still holds them. We call knowledge absent when the model carries no information about the forgotten answers beyond what the remaining training data implies. From this definition we derive a simple test, in which an auditor fine-tunes the model on a few forgotten facts and measures its accuracy on the others. We ...
  </details>


### 📂 agent-safety
*Agent 安全框架 / Agent Safety Frameworks* — 1 papers

- **2026-12-01** — Hugo O'Connor — [A Language for Composing Multi-Agent Protocols](http://arxiv.org/abs/2612.00741v1)
  <details><summary>📄 Abstract</summary>
  CBCL (from "The Common Business Communication Language" (McCarthy 1982)) is a language for agents to define, teach, and create distributed stateful objects at runtime within open, adversarial networks, without the requirement of a central authority or agreement upon the global order of messages. We formalise accountability as the capacity to fully recognise messages that violate an agreed protocol and to correctly attribute blame. Given the eventual delivery of signed messages to a common verifi...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 3 papers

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
*其他安全相关 / Other Security-Related* — 207 papers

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

- **2026-11-30** — Xujun Che, Xi Niu, Haopeng Zhang et al. — [Recovering LoRA Adapter Weights from Log-Probabilities](http://arxiv.org/abs/2612.00549v1)
  <details><summary>📄 Abstract</summary>
  Fine-tuning a public base model with a low-rank adapter is the standard way to build a deployed language model, and the adapter is then the only proprietary part of the deployment. We show that it can be recovered at the parameter level, not merely imitated, from the next-token log-probabilities a standard inference interface returns, using nothing but prompts of ordinary tokens and the public base. The attack rests on prompts so short that each attention head has a single free weight, which tur...
  </details>

- **2026-11-30** — Xuhong Qiu, Zhuoyu Wu, Qiawei Zheng et al. — [Two Bits per Weight, One Demo per Task: Data-Efficient W2A4 Quantization of VLA Models](http://arxiv.org/abs/2611.41603v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models carry a multi-billion-parameter language backbone onto the robot, where scarce, costly on-board memory limits deployment. Quantizing the backbone to 2-bit weights and 4-bit activations (W2A4) attacks this footprint but breaks closed-loop control: on LIBERO, the strongest W2A4-adapted post-training baseline reaches 36.50% mean success versus 97.33% for BF16 OpenVLA-OFT. We show that W2A4 VLAs can be recovered cheaply and run efficiently. Our method calibrates g...
  </details>

- **2026-11-30** — Veysel Alevcan, Paolo Calciati, Nuno Mateus-Coelho et al. — [Where Should the Supervisor of an LLM Agent Sit?](http://arxiv.org/abs/2612.00080v1)
  <details><summary>📄 Abstract</summary>
  Tool-using LLM agents read untrusted documents and web pages; instructions hidden there can make them leak credentials, change payment details or alter facts. A common response is a supervisor that checks actions, yet where it sits and what its blocks cost are rarely measured. On one harness with shared random seeds we compare permission rules, an injection classifier, self-review, an independent LLM supervisor and hybrids, with two agents (Qwen3-1.7B, Qwen3-4B), supervisors Qwen3-4B, Phi-4-mini...
  </details>

- **2026-11-30** — Zhengshuai Yang, Changyun Li — [BTAE: Bottom-Up Traceable Agentic Engineering via Deterministic Knowledge Graphs and Four-Dimensional Epistemic Governance](http://arxiv.org/abs/2611.40640v1)
  <details><summary>📄 Abstract</summary>
  Autonomous coding agents accelerate localized patch synthesis, yet sustaining repository-level software evolution across multi-turn edits requires preserving verifiable links among specifications, architectural boundaries, source symbols, and test executions. Existing scaffolds conflate self-reported metadata, static file checks, and historical test outcomes with currently valid evidence, letting stale test runs, silent architectural drift, risk self-downgrades, and unverified host claims pass c...
  </details>

- **2026-11-30** — Omar Adalat, Edwin Hamel-De le Court, Francesco Belardinelli — [Contract-enabled Communication for Safe Multi-Agent Reinforcement Learning](http://arxiv.org/abs/2612.00538v1)
  <details><summary>📄 Abstract</summary>
  We study safe learning in cooperative decentralised partially observable Markov decision processes (Dec-POMDPs) with a shared infinite-horizon safety objective and a strict team communication budget. We introduce \emph{communication-aware contract shielding}, in which a decentralised two-phase shield first masks independently selected broadcasts, so every joint combination satisfies the budget constraint and preserves a safe continuation, then masks physical actions using an episode-selected ass...
  </details>

- **2026-11-30** — Kanat Ozgen — [TERIM: Curriculum-Induced Compositional Specialists for Auditable Cooperative Multi-Agent Reinforcement Learning](http://arxiv.org/abs/2612.00471v1)
  <details><summary>📄 Abstract</summary>
  We study whether cooperative multi-agent reinforcement learning (MARL) policies can be decomposed into named, reusable compositional primitives, and whether such a decomposition can be made interpretable at deployment. We introduce \TERIM, a multi-head cooperative MARL architecture in which $K=4$ specialist policy decoders are bootstrapped through a reward-shaped curriculum and then dynamically composed by a hierarchical selector, with the active head recorded at each timestep. Each specialist i...
  </details>

- **2026-11-30** — Sung Yong Park, Minyu Huang, Atharva Naik et al. — [Physical Coding for Brownfield Laboratory Automation with Multi-Modal Agentic Mobile AI Robot](http://arxiv.org/abs/2612.00384v1)
  <details><summary>📄 Abstract</summary>
  How can we transform an existing scientific laboratory into an autonomous one without the need to replace all current equipment and restructure the physical space? Most established laboratories are brownfield environments, meaning they contain a variety of legacy devices designed for human use and face significant spatial constraints, which makes installing fully integrated automation expensive and difficult. To address these challenges, we developed physical coding, a novel three layer framewor...
  </details>

- **2026-11-30** — Yuan Fang, Han Xue, Cewu Lu et al. — [ARISE: Augmented-Reality Intervention with Action Preview and Spatial Editing for Robot Policy Adaptation](http://arxiv.org/abs/2612.00146v1)
  <details><summary>📄 Abstract</summary>
  Imitation learning policies usually suffer from covariate shift at deployment---the policy-induced state distribution might drift from the expert training distribution, causing unexpected failures. Human corrections at learner-visited states can help adapt the policy. Traditional takeover-based human intervention, however, often reveals errors only after they unfold and can force operators to replace the policy's predicted actions. We present ARISE, a policy-aware augmented-reality human-in-the-...
  </details>

- **2026-11-30** — Xu He, Runqi Wang, Hejia Chen et al. — [Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation](http://arxiv.org/abs/2611.41909v2)
  <details><summary>📄 Abstract</summary>
  Streaming interactive video generation enables users to dynamically guide evolving video narratives through successive text instructions. However, existing causal video diffusion models often struggle with implausible cross-event transitions and repetitive within-event behaviors, lacking explicit semantic reasoning and long-horizon planning. We introduce Semantic Forcing, a streaming framework that integrates high-level semantic evolution modeling into causal video synthesis. An autoregressive l...
  </details>

- **2026-11-30** — Hongyi Tao, Dingzhi Yu, Difan Zou et al. — [When and Why Muon Wins: A Complexity-Theoretic Separation from SGD](http://arxiv.org/abs/2611.41906v1)
  <details><summary>📄 Abstract</summary>
  Matrix-sign optimizers such as Muon show strong empirical gains in LLM pretraining, yet a theoretical explanation for their superiority over standard Stochastic Gradient Descent (SGD) remains elusive. A fundamental barrier is that under classical Euclidean smoothness and finite variance assumptions, SGD is already minimax optimal, leaving no room for any worst-case complexity improvement. We show that a strict complexity separation emerges once the optimization framework aligns with the matrix s...
  </details>

- **2026-11-30** — Zisu Huang, Zicong Zhang, Jingwen Xu et al. — [EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training](http://arxiv.org/abs/2611.41901v1)
  <details><summary>📄 Abstract</summary>
  Data-centric recursive self-improvement (RSI) seeks to improve a model by repeatedly turning its evolving behavior into new training data. For tool-using agents, sustaining this process is more difficult because the data are executable environments: each round must preserve a coherent and tight connection from observed behavior to training intent, executable realization, and realized learning outcomes. Our analysis finds that even a capable agent frequently loses this connection, showing an inco...
  </details>

- **2026-11-30** — Hongchao Zhang, Mohamad H. Kazma, Ben Wooding et al. — [Control Barrier Function Synthesis for Differential-Algebraic Systems](http://arxiv.org/abs/2611.41885v1)
  <details><summary>📄 Abstract</summary>
  Control barrier certificates (CBCs) have been extensively studied for ordinary differential equation (ODE) systems, but their synthesis for differential-algebraic equation (DAE) systems has remained an open problem. This paper presents the first CBC synthesis framework for DAE systems, addressing safety for both index-1 and higher-index systems. We transform DAE-CBF synthesis into ODE-CBF synthesis with additional compatibility constraints and develop an alternating synthesis framework. We propo...
  </details>

- **2026-11-30** — Shuo Li Liu — [Faster than Autarky](http://arxiv.org/abs/2612.00118v1)
  <details><summary>📄 Abstract</summary>
  Can every member of a connected network learn faster in equilibrium than an isolated agent? Huang, Strack, and Tamuz (2024) and Brandl (2026) left this question open. Two investors suffice. In every finite group of at least two, observing one another's past decisions lets every investor beat autarky in every sequential equilibrium. This holds for any common finite signal experiment with distinct full-support laws in the two states, even when false positives and false negatives are unequally like...
  </details>

- **2026-11-30** — Dimitrios Andreakis, Robert E. Blackwell, Anthony G. Cohn et al. — [Can Small Language Models Be Fine-Tuned to Reliably Reason about Cardinal Directions?](http://arxiv.org/abs/2611.41807v1)
  <details><summary>📄 Abstract</summary>
  Cohn and Blackwell (2024, 2025) found that small language models achieve substantially lower accuracy than large language models on cardinal direction reasoning tasks. This capability gap poses a substantial barrier to deploying spatially-aware autonomous agents on resource-constrained edge devices (e.g., real-time embodied robotics and local navigation agents). In this paper, we investigate whether small language models can be fine-tuned to reliably perform cardinal direction reasoning. Through...
  </details>

- **2026-11-30** — Haotian Xiang, Heng Zhang, Ping Xu et al. — [FLAME: Federated Laplace-Aligned Mixture of Experts for Personalized LLM Fine-Tuning](http://arxiv.org/abs/2611.41732v1)
  <details><summary>📄 Abstract</summary>
  Personalized federated fine-tuning of large language models calls for adaptation to heterogeneous client tasks together with reliable uncertainty estimates under limited local data. Existing personalized federated low-rank adaptation (LoRA) methods expose only a single level of cross-client locality, average the LoRA factors $A$ and $B$ identically despite their structural asymmetry, and return point estimate adapters whose predictions remain poorly calibrated. To address these limitations, we p...
  </details>

- **2026-11-30** — Peiwen Jiang, Wilson Ye Chen, Takuo Matsubara et al. — [Distributional Holt-Winters](http://arxiv.org/abs/2611.41639v1)
  <details><summary>📄 Abstract</summary>
  Forecasting time series of probability distributions requires methods that accommodate changes in both location and shape while preserving valid distributions. We develop distributional Holt-Winters (DHW), a recursive method for time series of univariate distributions with level, trend and seasonality. The level is a probability distribution, and trend and seasonal effects are represented by monotone transport maps. This construction extends Wasserstein exponential smoothing and recovers classic...
  </details>

- **2026-11-30** — Anurup Naskar, Pritthijit Nath, Paramita Koley et al. — [Conditional Projective Scenario Systems for Long-Horizon Joint Forecasting](http://arxiv.org/abs/2612.00100v1)
  <details><summary>📄 Abstract</summary>
  Modern time-series foundation models (TSFMs) can estimate value distributions at individual future time steps, but these marginals do not specify which values are likely to occur together. This matters for quantities such as the future maximum, maximum one-step change, or time spent above a threshold, which depend on the complete forecast trajectory. In this study, we introduce the Conditional Projective Scenario System (CPSS), which transforms marginal forecasts from a frozen TSFM (TimesFM-2.5)...
  </details>

- **2026-11-30** — Jeremy Sylvain Cochoy — [Don't Forecast the Noise: Latent-Space Pretraining for Time-Series Foundation Models](http://arxiv.org/abs/2611.41588v1)
  <details><summary>📄 Abstract</summary>
  Current time-series foundation models forecast in value space, following the language-modelling recipe of next-token prediction. Because the observed series is one realisation of a stochastic process, a value-space loss trains the model against targets that carry intrinsic noise that no model can predict. We propose Latent Forecasting, a training framework in which a patch embedding, an encoder and a causal forecaster are trained jointly to predict the next patch in latent space. The forecasts a...
  </details>

- **2026-11-30** — Yuhan Pang, Bingyi Xia, Yizhong Chen et al. — [RANGER: Learning Socially Aware Visual Navigation Skills via Guided Exploration and Refinement](http://arxiv.org/abs/2611.41562v1)
  <details><summary>📄 Abstract</summary>
  Visual navigation in human environments requires robots to acquire diverse social interaction skills beyond geometric collision avoidance. Although generative navigation policies can represent multimodal trajectory distributions, learning such behaviors remains challenging due to the scarcity of human-robot interaction demonstrations. Reinforcement post-training can further refine these policies, but often struggles to explore desirable behaviors beyond the pretrained distribution. To address th...
  </details>

- **2026-11-30** — Puxin Yan, Hui-Ze Tan, Yuanzheng Zhao et al. — [RealMobility-117K: A Realistic Articulated Object Dataset via Aligning Video Motion with 3D Generation](http://arxiv.org/abs/2611.41540v1)
  <details><summary>📄 Abstract</summary>
  Articulated objects are important for games, virtual reality, and robotic interaction, which require assets with both correct motion structures and realistic appearance. Existing methods struggle to achieve both at scale: manual modeling is costly, learning-based generation is limited by scarce training data, and agent-based procedural modeling lacks realistic textures and details. Our key insight is that video generators can show how parts move, while 3D generators can produce detailed geometry...
  </details>

- **2026-11-30** — Yu Bai, Ziyi Bai, Ming-Ming Yu et al. — [RoboNoid: Scaling Humanoid Intelligence through Agentic Composition and Adaptation](http://arxiv.org/abs/2611.41507v1)
  <details><summary>📄 Abstract</summary>
  Despite considerable advances in robotics and foundation models, there is still limited understanding of what data, representations, and architectures are necessary for general-purpose humanoid intelligence. Addressing this challenge requires studying humanoids as autonomous systems operating in realistic settings, rather than merely as collections of individually learned tasks. RoboNoid investigates scalable humanoid intelligence that meets the demands of dynamic real-world environments. Our ap...
  </details>

- **2026-11-30** — Shaoxuan He, Benlei Cui, Shikai Qiu et al. — [C2FT: Enhancing Fine-Grained Perception in MLLMs via Confuse-then-Contrast Fine-Tuning](http://arxiv.org/abs/2611.41501v1)
  <details><summary>📄 Abstract</summary>
  Multimodal Large Language Models (MLLMs) have demonstrated remarkable capabilities, yet they frequently struggle with fine-grained visual perception, often suffering from hallucinations when faced with visually similar but semantically distinct instances. A major underlying cause is the conventional single-sample Supervised Fine-Tuning (SFT) paradigm, which isolates training instances and limits the model's ability to explicitly learn subtle discriminative boundaries. To address this, we propose...
  </details>

- **2026-11-30** — Keyne Kassapa Oei, Shujian Yu, Qing Liu et al. — [EHR Representation Learning with Multi-Granularity Cauchy-Schwarz Contrastive Learning](http://arxiv.org/abs/2611.41419v1)
  <details><summary>📄 Abstract</summary>
  Self-supervised EHR models commonly reconstruct masked medical codes or predict future events, without explicitly modeling clinical relations across patients and visits. Contrastive methods can introduce relational supervision but usually reduce these relations to binary positive and negative pairs. We introduce EHR-CSS, a multi-granularity self-supervised contrastive framework for patient, visit, and medical-code representations. The patient and visit objectives assign target weights according ...
  </details>

- **2026-11-30** — Xuanming Shang, Yuhang Han, Yan Shu et al. — [Programmatic Multimodal Memory: Learning to Read Long Videos with Code](http://arxiv.org/abs/2611.41408v1)
  <details><summary>📄 Abstract</summary>
  Answering questions about hours- or days-long videos requires finding a few seconds of evidence in recordings far longer than any model can read at once. Most memory systems decide what matters at write time. Before any question arrives, they consolidate the video into compressed memory banks or structured graphs and lose details that later questions need. We instead defer this decision to read time. Programmatic Multimodal Memory (PMM) writes a multi-scale temporal memory of timestamped caption...
  </details>

- **2026-11-30** — Tomer Ezra, Michal Feldman, Mathieu Molina et al. — [Sources of Complexity in Multi-Agent Combinatorial Contracts](http://arxiv.org/abs/2611.41397v1)
  <details><summary>📄 Abstract</summary>
  We study the computational complexity of multi-agent combinatorial contracts, where a principal incentivizes a team of agents to undertake hidden, costly actions. While optimal contracts can be computed efficiently for several important classes of reward functions in the single-agent setting, the corresponding multi-agent problems are computationally intractable. Existing hardness results, however, rely on a growing number of agents, leaving open whether the difficulty persists for small teams a...
  </details>

- **2026-11-30** — Shon Otmazgin, Shahar Nahum, Adi Dick-Charnilas et al. — [Masking by Design: Component-Conditioned Pretraining for User Interfaces](http://arxiv.org/abs/2611.41319v2)
  <details><summary>📄 Abstract</summary>
  Web user interfaces are composed rather than captured: a page is built from components, and recovering those components from pixels underlies design tooling, accessibility, UI testing and software agents. Once rendered, the page holds two representations: the screenshot an encoder sees, and the structured document it was drawn from, which names those components and fixes the box each one occupies. Prior work has read that document as context, or predicted it back as a target. We propose componen...
  </details>

- **2026-11-30** — Junhao Wu, Haoyun Yang, Yixiao Huo et al. — [RIFT: How Faithfully Can Agents Reconstruct Interactive Worlds?](http://arxiv.org/abs/2611.41314v2)
  <details><summary>📄 Abstract</summary>
  Reconstructing physically interactive 3D environments from a single casual photograph offers a low-cost path to scalable robot learning, yet requires inferring occluded cavities and part kinematics from static outer surfaces. Unlike open-loop specialized 3D methods, multimodal coding agents can now author simulation code and refine scenes in closed loop. Yet how faithfully these agents reconstruct interactive worlds remains unclear, as existing benchmarks focus on static visuals, isolated object...
  </details>

- **2026-11-30** — Kaneyoshi Hiratsuka, Satoshi Yamamori, Jun Morimoto — [MIKU: Training-Free Adaptation of Vision-Language-Action Models via Retrieval-Augmented Flow Steering](http://arxiv.org/abs/2612.00519v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) policies still fail under modest scene changes, yet a human who watches can often correct them on the spot; in flow-matching VLAs, the operator does so by writing a coarse direction into the sampling noise, without changing any weight. Such a correction acts only at the moment it is given, and keeping it requires fine-tuning, which delays every correction by a training run. We hypothesize that a human correction remains valid at states similar to the one where it was...
  </details>

- **2026-11-30** — Mohsen Kaboli — [Tactile-Based Robotic Object Manipulation: From Contact Perception and Sensorimotor Learning to Embodied Tactile Intelligence](http://arxiv.org/abs/2612.00432v1)
  <details><summary>📄 Abstract</summary>
  Robotic object manipulation in unstructured environments requires intelligent systems to perceive, interpret, and regulate physical interactions under uncertainty. Although significant advances in visual perception and robot learning have improved manipulation capabilities, vision alone cannot reliably characterize local contact conditions, friction, compliance, incipient slip, internal object dynamics, or physical interactions under occlusion. Tactile sensing provides complementary information ...
  </details>

- **2026-11-30** — Evan Chen, Kelly Wan, Christopher G. Brinton et al. — [Knowledge or Capability? Choosing the Model and Its Document as One Decision](http://arxiv.org/abs/2612.00339v1)
  <details><summary>📄 Abstract</summary>
  Efficiency is the key to making agentic systems built on large language models (LLMs) affordable at scale. In this paper, we tackle a combination that is crucial to this goal: routing each request to a suitable LLM, and loading the right knowledge into its prompt, such as a document or a skill file. The two interact, because the same document can help one LLM and harm another. However, existing systems face two key limitations: (i) a router chooses the LLM before it sees the document's effect; a...
  </details>

- **2026-11-30** — Aoxiang Gu, Wenlong Dong, Chao Tang et al. — [Proxy2Policy: From a Single Image to Robot Policies via a Proxy Scene](http://arxiv.org/abs/2612.00289v1)
  <details><summary>📄 Abstract</summary>
  Synthesizing demonstrations in reconstructed scenes reduces costly manual data collection for robot policy learning. For scalable deployment, we study demonstration synthesis from a single RGB-D image. However, effective demonstration synthesis requires both reliable physical interaction for trajectory generation and high-fidelity visual rendering for policy learning. Existing methods use one reconstructed scene for both, which a single view cannot faithfully recover. We propose Proxy2Policy to ...
  </details>

- **2026-11-30** — Daniel Vennemeyer, Saptarshi Ghosh, Yidan Jin et al. — [Natural Language Dictionaries: Learning Interpretable Decompositions of LLM Behavior](http://arxiv.org/abs/2612.00242v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) research often treats broad behaviors such as sycophancy as a single unit. Yet responses that share a broad behavior can reflect separate underlying behaviors. One sycophantic response may agree with the user, while another praises them. These are more than differences in wording, since the model itself represents these behaviors separately. But splitting a broad behavior by hand may miss this internal structure, and methods such as PCA and sparse autoencoders (SAEs) p...
  </details>

- **2026-11-30** — Siyuan Hu, Haiwen Diao, Kairui Hu et al. — [RoMA: VLM as Universal Robot Policy via Environment Scaling](http://arxiv.org/abs/2611.41797v1)
  <details><summary>📄 Abstract</summary>
  Everyday world knowledge, coding, 2D grounding, and mathematics already give vision-language models (VLMs) the capabilities to model 3D physical scenes in code and infer 3D geometry from RGB images. We introduce RoMA, showing that VLMs can turn these native capabilities into both an agentic world model and an end-to-end robot policy. (i) VLM as agentic world model: a VLM coding agent synthesizes 5,000 executable simulation environments, each with an automatically verified success check, enabling...
  </details>

- **2026-11-30** — Yutian Zhang, Siyuan Ma, Runhan Huang et al. — [WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception](http://arxiv.org/abs/2611.41697v1)
  <details><summary>📄 Abstract</summary>
  Humanoid robots deployed for whole-body manipulation should improve from their own experience rather than wait for offline retraining. Achieving such recursive self-improvement (RSI) on humanoids requires accumulating and reusing verified experience across deployments, anticipating the physical consequences of whole-body actions before committing to them, and actively acquiring missing observations before contact. We present \textbf{WB-RSI}, an agentic self-evolving framework for humanoid loco-m...
  </details>

- **2026-11-30** — Aditya Parameshwaran, Nianyi Li, Yue Wang — [Adapting Vision-Language-Action Policies to Moving Objects with Kinematic Residuals](http://arxiv.org/abs/2611.41679v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) policies are developed mostly in quasi-static scenes and degrade sharply once the target object moves. The action chunks that realize the same grasp differ for every object velocity, and standard fine-tuning leaves the policy to learn this dependence from limited motion diversity. We propose Kinematic Residual Adaptation (KRA), which removes the predictable part of this dependence from the learning problem. KRA integrates a planning-time constant-acceleration forecas...
  </details>

- **2026-11-30** — Georgii Volovikov, Dair Nurtayev, Egor Cherepanov et al. — [MIKASA-Robo-MMM: Evaluating Memory in Mobile Manipulation](http://arxiv.org/abs/2611.41642v1)
  <details><summary>📄 Abstract</summary>
  A household robot moving between work areas often needs to remember what it saw in one place to decide what to do in another. Many vision-language-action (VLA) policies use only the current observation, and evaluations of memory-augmented VLAs have focused largely on tabletop manipulation. We introduce MIKASA-Robo-MMM (Memory in Mobile Manipulation), a benchmark that tests whether a robot can use an earlier observation to guide a later action as it moves through a simulated kitchen. In one task,...
  </details>

- **2026-11-30** — Tianyuan Dai, Kevin Lin, Yunfan Jiang et al. — [SimScale: Agentic Simulation Data Scaling for Sim-to-Real Policy Learning](http://arxiv.org/abs/2611.41502v1)
  <details><summary>📄 Abstract</summary>
  Simulation offers a scalable source of robot training data, but constructing diverse, physically plausible assets and generating demonstrations across their different geometries remain two major bottlenecks. We introduce SimScale, an agentic synthetic data generation framework for policy generalization across diverse object geometries. Given a short description of an object category, SimScale searches diverse internet images and distills their shared structures and geometric variations into a ca...
  </details>

- **2026-11-30** — Yuxuan Chen, Yihao Shen, Xuantong Liu et al. — [VRBench: Offline Evaluation of Robotic Manipulation Ability of VLMs](http://arxiv.org/abs/2611.41460v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) increasingly make action-level decisions in robotic manipulation, requiring them to translate task understanding into motion a specific robot can follow. While closed-loop rollouts test this capability directly at steep API and simulation cost, existing offline benchmarks evaluate only subsets of object and part grounding, interaction selection, spatial goal grounding, action sequencing, and action quality, leaving open how well a VLM integrates them in one complete...
  </details>

- **2026-11-30** — Vineet Bhat, Mikaela Angelina Uy, Alex Zook et al. — [RoboBuilder: A Precision Assembly Benchmark for Robot Foundation Models](http://arxiv.org/abs/2611.41336v1)
  <details><summary>📄 Abstract</summary>
  Robotics is currently undergoing a paradigm shift as recent foundation models enable zero-shot control of robots for manipulation tasks. Current benchmarks for evaluating robot policies ignore high precision and long horizon assembly tasks and focus on computing a binary success rate based on loosely defined goals, such as, placing an object on a centimeter scale goal receptacle region. We introduce RoboBuilder, a suite of short- and long-horizon tasks featuring a diverse collection of assets dr...
  </details>

- **2026-11-30** — Guanfeng Tang, Renkai Luo, Cheng Dai et al. — [IGGLoop: Instance-Grounded Gaussian Looped Transformer for Feed-Forward 4D Driving Scene Reconstruction](http://arxiv.org/abs/2611.41178v2)
  <details><summary>📄 Abstract</summary>
  Reconstructing dynamic driving scenes for controllable re-simulation requires accurate reconstruction of individual traffic participants and their motion, together with the ability to manipulate them independently. Existing feed-forward approaches primarily target scene-level visual fidelity, while instance-level modeling and control often rely on auxiliary models or 3D annotations. Our key observation is that persistent instance associations allow complementary visual cues to be aggregated acro...
  </details>

- **2026-11-30** — Adip Das, David Neilan, Maria Koskinopoulou — [UNMAKE: Language-Agent Planning over Structured World States for Adaptive Dual-arm Robotic Disassembly](http://arxiv.org/abs/2611.41012v1)
  <details><summary>📄 Abstract</summary>
  Autonomous robotic disassembly supports scalable electronic-waste recycling, but fixed-sequence execution can fail when physical outcomes depart from the intended task progression. This paper presents UNMAKE, an adaptive dual-arm disassembly framework in which a language agent plans over a perception- grounded structured world state. Three perception modules estimate the scene configuration, refine fastener localisation, and verify the outcome of every skill invocation. The resulting state is th...
  </details>

- **2026-11-30** — Chi Zhang, Shumin Meng, Yingge Xie et al. — [RA-RT: Robot Agents in Real Time via Learned Asynchronous Skill Scheduling](http://arxiv.org/abs/2611.40946v1)
  <details><summary>📄 Abstract</summary>
  Large-model agents can tackle diverse manipulation tasks by composing reusable skills and adapting to execution feedback. However, sequentially alternating planning and execution on robots typically wastes time and delays recovery from failures. We propose RA-RT: Robot Agents in Real Time via Learned Asynchronous Skill Scheduling, a framework that coordinates perception, planning, motion, and recovery under a shared wall-clock budget. During execution, the planner can commit follow-up skills, wa...
  </details>

- **2026-11-30** — Qi Guo, Entong Dong, Wenshuo Gou et al. — [Deploying Embodied Model with Online Residual Imitation](http://arxiv.org/abs/2611.40852v1)
  <details><summary>📄 Abstract</summary>
  This paper proposes a new paradigm for online residual imitation learning that aims to reduce the burden of deployment-side adaptation, thereby enabling the deployment of larger-scale pretrained action models for which per-site retraining is impractical. This contrasts with the conventional pipeline which separates training, deployment, and retraining into distinct stages. The main difficulty to achieving residual imitation learning has been recognised as the causal confusion problem: A residual...
  </details>

- **2026-11-30** — Ludwig Streloke, Matthias Lang, Christopher Straub et al. — [DLO-Anything: Towards a Foundation Model for Deformable Linear Objects](http://arxiv.org/abs/2611.40763v1)
  <details><summary>📄 Abstract</summary>
  Predicting the dynamics of deformable linear objects (DLOs) remains challenging due to varying physical properties and complex contact interactions. Existing physics-based and learned models often require object-specific calibration or adaptation, limiting their transferability. This paper introduces DLO-Anything, an approach toward a deep learning-based foundation model for DLO dynamics. A physics-conditioned transformer integrates DLO states, material properties, robot actions, and potential r...
  </details>

- **2026-11-30** — Junghye Kim, Sehun Lee, Soohyun Oh et al. — [EgoSPARK: Do Video Models Find the Right Evidence for Egocentric Causal Question Answering?](http://arxiv.org/abs/2611.40737v1)
  <details><summary>📄 Abstract</summary>
  Answering causal questions about egocentric videos requires more than localizing visual evidence: a model must identify which events matter, which objects are manipulated and with which tools, and how earlier events cause or enable later ones. Existing benchmarks evaluate answer correctness, evidence localization or reasoning traces, but do not jointly assess the functional roles (hand, tool or target) and associations of interaction participants, and typed event dependencies. We introduce EgoSP...
  </details>

- **2026-11-30** — Sangjun Noh, Dongwoo Nam, Seunghyeok Hyun et al. — [DemoFlow: From One Demonstration to Unseen Interactions via 3D Flow](http://arxiv.org/abs/2611.40688v1)
  <details><summary>📄 Abstract</summary>
  Imitation learning trains a robot policy directly from human demonstrations and has become a common way to teach manipulation skills. However, a learned policy rarely succeeds beyond the scenes that its demonstrations cover, so every new object placement, instructed target, or object state calls for more demonstrations, which are costly to collect. Existing one-shot methods edit a single demonstration into new ones by transforming segmented objects with rigid poses, which suits new placements bu...
  </details>

- **2026-11-30** — Sangjun Noh, Jongwon Kim, Dongwoo Nam et al. — [CATCH: Contact-Aware Trajectory Diffusion for Coupled Hand-Object Reconstruction from Egocentric Video](http://arxiv.org/abs/2611.40662v1)
  <details><summary>📄 Abstract</summary>
  Reconstructing how two hands and a manipulated object move together in 3D is central to understanding hand-object interaction (HOI) and to transferring human manipulation to robots. For robots learning from human videos, the object trajectory is particularly important. While hand estimators already perform well, the object is often occluded by the hands and remains hard to track. Single-frame methods lose consistency when chained over a video. Generative trajectory priors keep the interaction pl...
  </details>

- **2026-11-30** — Shuhe Huang, Hengkai Tan, Gang Yue et al. — [Gravis: Embodied-Native Pretraining for Generalizable World Action Models](http://arxiv.org/abs/2611.40617v1)
  <details><summary>📄 Abstract</summary>
  Building embodied-native foundation models requires learning both physical dynamics and executable behavior. However, general-purpose video pretraining prioritizes content generation over embodied interaction, while heterogeneous embodiments, action spaces, and camera configurations complicate joint embodied learning. To address these challenges, we introduce Gravis, a two-stage embodied-native pretraining framework that learns visual interaction priors from curated real-world videos and grounds...
  </details>

- **2026-11-30** — Guoyue Xu, Mengzhao Jia, Yu Zhou et al. — [LabApprentice: Towards Harness-Level Recursive Self-Improvement for Wetlab Robotics](http://arxiv.org/abs/2611.40568v1)
  <details><summary>📄 Abstract</summary>
  Wetlab robotics is a demanding setting for self-improving agents. Physical experiments take time and consume materials, leaving limited opportunities for trial and error. A wetlab measurement can tell the agent whether a procedure met its target, but not necessarily where it went wrong. We introduce LabApprentice, a wetlab robotics harness in which a coding agent recursively improves at the harness level. Without robot demonstrations, and without changing the model weights, the agent accumulates...
  </details>

- **2026-11-30** — Duy Tran Thanh, Thien-Phuc Doan, Long Nguyen-Vu et al. — [PruneCheck: Closed-Loop Selection for Safe Pruning of Vision-Language-Action Policies](http://arxiv.org/abs/2611.40453v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) policies achieve strong results in robot manipulation. Their size makes deployment on robot hardware costly, so they are pruned. Current methods select the components to remove with importance scores borrowed from language-model pruning. These scores are computed without running the policy. They can select components that the closed-loop policy cannot run without. One aggregate success rate does not reveal this error. We propose PruneCheck, a closed-loop pruning fram...
  </details>

- **2026-11-30** — Zhe-Han Mo, Jia-Ning Li, Jiaxi Song et al. — [FreeAct: Demonstration-Free Robot Adaptation via Action-Grounded Generated Videos](http://arxiv.org/abs/2611.40406v1)
  <details><summary>📄 Abstract</summary>
  Adapting pretrained Vision-Language-Action (VLA) policies to new deployment environments typically requires collecting expert demonstrations in each target domain, which is costly and difficult to scale. In this paper, we present FreeAct, a framework for demonstration-free robot adaptation that converts generated videos into physically grounded supervision. A key challenge is that generated manipulation videos, while visually plausible, often contain embodiment artifacts and kinematic inconsiste...
  </details>

- **2026-11-30** — Jian Deng, Yuandong Wang, Yangfu Zhu et al. — [Eq.Bot: Model-Agnostic Canonicalization for Equivariant Robotic Manipulation](http://arxiv.org/abs/2611.40348v1)
  <details><summary>📄 Abstract</summary>
  Robotic manipulation is shifting from task-specific learning towards general-purpose vision-language-action (VLA) models. Despite their strong semantic generalization, these models remain sensitive to geometric transformations such as rotations. Existing approaches introduce equivariance through specialized architectures or symmetrization, often requiring network modifications or repeated policy evaluations. Meanwhile, heterogeneous action representations across VLA architectures further complic...
  </details>

- **2026-11-30** — Ryosuke Takanami, Petr Khrapchenkov, Jumpei Arima et al. — [AIRoA MoMa: A Fleet-Scale Platform for Mobile-Manipulation Data Collection, Conversion, and VLA Pre-Training](http://arxiv.org/abs/2611.40310v1)
  <details><summary>📄 Abstract</summary>
  Robot policies are often pre-trained on diverse real-world demonstrations and then fine-tuned for individual tasks. For mobile manipulation tasks such as shelf restocking, demonstrations must capture both base motion and object handling. Collecting such data across sites requires consistent procedures, yet a finished dataset reveals little about how demonstrations were recorded, checked, and selected for training. We present the AIRoA MoMa (Mobile Manipulation) platform, which we used to collect...
  </details>

- **2026-11-30** — Imran Kabir, Yaoyu He, Md Alimoor Reza et al. — [WorldAug: Augmenting Robot Demonstrations through Physical-World Randomization and Controlled Perturbations](http://arxiv.org/abs/2611.40282v1)
  <details><summary>📄 Abstract</summary>
  Learning from demonstration requires data that cover the visual and physical conditions a robot will encounter. Collecting this variation manually is labor-intensive, while augmentation must preserve consistency between observations and executable actions. We present WorldAug, a system that turns a verified seed demonstration into a repeatable physical data-generation process. For each task variant, the system reuses the authored task structure: a Doer robot executes the task with controlled per...
  </details>

- **2026-11-30** — Devon Yanitski — [Large-Language Models Validate the Cognitive Reflection Test](http://arxiv.org/abs/2611.40251v1)
  <details><summary>📄 Abstract</summary>
  The Cognitive Reflection Test (CRT) measures the disposition to override a compelling but wrong intuitive answer, yet in humans reflection is a latent trait: no design can assign a person to be reflective, so numeracy, motivation, and prior exposure entangle every score. We administered the updated eight-item CRT (Meyer et al., 2024) to 136 open-weight large language models (LLMs) under two conditions: intuition, in which the model answered in a single pass with reasoning switched off, and reaso...
  </details>

- **2026-11-30** — Anoop Ajaya Kumar Nair, Moritz Sallermann, Magnus Andreas Hilduberg Christiansen et al. — [Equivariant Neural Network-Augmented Polarizable Force Fields for Solvent Simulations: Water as an Example](http://arxiv.org/abs/2612.00567v1)
  <details><summary>📄 Abstract</summary>
  Accurate molecular simulations of water require a faithful description of both the long-range, self-consistent electrostatic polarization response and the short-range quantum-mechanical interactions that govern hydrogen bonding. Physically motivated polarizable force fields capture the former with well-defined, transferable parameters, while machine-learned interatomic potentials excel at the latter but, due to their finite atomic cutoffs, cannot represent long-range and many-body electrostatic ...
  </details>

- **2026-11-30** — Yongzhang Ji — [Identifying direction and temporal weighting in predictive cognitive maps](http://arxiv.org/abs/2612.00566v1)
  <details><summary>📄 Abstract</summary>
  The successor representation (SR) describes a current state through discounted occupancy of future states. Interpreting neural data in these terms requires identifying both temporal direction and temporal weighting. We examine which properties are identifiable across continuous SR families. Opposite maps can have identical canonical Euclidean geometry, and a learned reference can make the complete state-contrast action between two forward representations equal a backward SR. Continuous-family an...
  </details>

- **2026-11-30** — Yi Liu — [Volatility of volatility and leverage under infinite-variation jumps: a square-root law](http://arxiv.org/abs/2612.00542v1)
  <details><summary>📄 Abstract</summary>
  We determine the minimax rates for estimating the volatility of volatility $\langle c,c\rangle_1$ (under a standard regularity condition on the volatility coefficients) and the leverage $\langle X,c\rangle_1$ from $n$ high-frequency observations of an Itô semimartingale whose jump compensator is bounded in the Blumenthal-Getoor norm of index $β<2$. The rates depend on how the compensator may vary in time. Over the standard nonparametric class, which leaves this variation unrestricted, the minima...
  </details>

- **2026-11-30** — Het Patel, Suki Wang, Dawon Ahn et al. — [Predicting LLM Benchmark Performance from Few Labels: LLM-Rated Item Difficulty and Hierarchical Shrinkage for Cold-Start Evaluation](http://arxiv.org/abs/2612.00540v1)
  <details><summary>📄 Abstract</summary>
  We describe an entry to the NeurIPS 2026 Predictive AI Evaluation Competition, which asks for the probability that an AI system answers a benchmark item correctly, given the system's and the item's attributes and up to 31 outcomes revealed at test time from a benchmark never seen in training. Our predictor adds three terms in logit space: a subject prior from a small network on the subject's name embedding, an item-difficulty rating obtained by asking a language model what share of frontier mode...
  </details>

- **2026-11-30** — Shihan Fu, Ha Le, Akshat Choube et al. — [StressTalk: Designing and Evaluating a Sensing-Guided Conversational System for Understanding Daily Stress](http://arxiv.org/abs/2612.00283v1)
  <details><summary>📄 Abstract</summary>
  Wearable devices can detect potential stress episodes from physiological signals, but understanding subjective stress requires people's accounts of what happened and how they felt. We present StressTalk, a system combining passive sensing, multi-agent sensemaking, and conversational check-ins to understand people's daily stress experiences. A start-of-day prospective check-in captures users' plans and expectations; an end-of-day retrospective check-in uses inferred context to revisit sensor-dete...
  </details>

- **2026-11-30** — Venu Siddapura Govindaraju, Rujjal Sada, Imadaldin Berika — [Comparative Evaluation of CNN, CNN-LSTM, and CNN-AGRU Architectures for Encrypted Network Traffic Classification](http://arxiv.org/abs/2612.00227v1)
  <details><summary>📄 Abstract</summary>
  The increasing adoption of encryption protocols has made network traffic classification more challenging by limiting the effectiveness of traditional payload inspection techniques. Deep learning provides an alternative approach by learning discriminative patterns from available traffic representations without requiring decryption of application content. This study presents a comparative evaluation of three deep learning architectures for encrypted network traffic classification: Convolutional Ne...
  </details>

- **2026-11-30** — Arsenii Titov, Xin Wang — [A closer look at modular domain walls and their cosmological implications](http://arxiv.org/abs/2612.00129v1)
  <details><summary>📄 Abstract</summary>
  Modular-invariant scalar potentials generally have several degenerate vacua, including the fixed points $τ=i$ and $τ=ω=e^{2πi/3}$. Domain walls separating these vacua naturally form in the early universe. We study such domain wall solutions in global supersymmetry and in supergravity. We distinguish the walls separating vacua inside a single fundamental domain of the modular group from those between vacua related by modular transformations. A dilaton contribution acts as a bias that drives other...
  </details>

- **2026-11-30** — Annika Trapple, Daniel Reiter, Alexander Karner et al. — [Personalization of Machine Learning Fear Predictions for Exposure Therapy](http://arxiv.org/abs/2612.00115v1)
  <details><summary>📄 Abstract</summary>
  Specific phobias are highly prevalent and impose substantial individual and socioeconomic burden. Although exposure-based cognitive behavioral therapy is effective, it remains underutilized and resource-intensive due to high therapist workload. To address these challenges, machine learning was investigated to predict individual fear responses as a basis for automated, personalized exposure stimuli selection. We applied machine learning to predict fine-grained fear ratings to visual stimuli in 24...
  </details>

- **2026-11-30** — Hongjin Chen, Liangwei Qin, Shaojie Ren et al. — [Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](http://arxiv.org/abs/2611.41729v2)
  <details><summary>📄 Abstract</summary>
  Embodied navigation requires spatial reasoning to reach semantic goals, motivating world models that simulate future observations for planning. Yet current video world models often couple spatial state with visual appearance in pixel or latent rollouts, where mode collapse and limited cross-domain generalization remain persistent challenges. We introduce Navigation Code World Model (NavCWM), a training-free framework that decouples semantic path planning from visual rendering through executable ...
  </details>

- **2026-11-30** — Sébastien Piérard, Adrien Deliège, Anaïs Halin et al. — [Skill Scores Tailored to Application-Specific Preferences](http://arxiv.org/abs/2612.00085v1)
  <details><summary>📄 Abstract</summary>
  The methodology for evaluating algorithms, models, and methods forms the shoulders on which many scientific communities stand, particularly those of computer vision and pattern recognition. Countless scores (also known as metrics) have been proposed in the literature. Yet, they are often chosen arbitrarily or by imitation, without sufficient knowledge about what conclusions one can safely draw from them. In this work, we focus on scores that enable three often necessary things. (i) To compare pe...
  </details>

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


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 745 |
| prompt-injection | 723 |
| memory-poisoning | 61 |
| tool-use-attack | 182 |
| backdoor | 583 |
| adversarial-attack | 693 |
| privacy-leakage | 4728 |
| steganography | 97 |
| misuse | 1384 |
| red-teaming | 159 |
| vulnerability | 4252 |
| defense | 4236 |
| alignment | 3964 |
| robustness | 4333 |
| watermark | 846 |
| unlearning | 132 |
| agent-safety | 68 |
| benchmark | 78 |
| survey | 481 |
| other | 12028 |

---

📚 **全部 39773 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-02 14:48:24*