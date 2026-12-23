<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-43390-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-23 04:30 ｜ **论文总数 / Total Papers**: 43390（近 30 天 / Recent 30 days: 5070）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 43390 篇论文（含摘要、分类筛选、搜索）/ View all 43390 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 780
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 777
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 62
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 195
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 615
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 714
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4919
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 108
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1485
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 169
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4597
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4661
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4308
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4711
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 961
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 150
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 72
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 84
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 526
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 13496

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 5070 篇，完整 43390 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 5070 papers from the last 30 days (with date, authors & abstract). For the full list of 43390 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 3 papers

- **2026-12-22** — Mingxu Zhang, Ying Sun, Dazhong Shen et al. — [RidgeSteer: Ridge-Regularized Activation Steering for Large Language Models](http://arxiv.org/abs/2612.36331v1)
  <details><summary>📄 Abstract</summary>
  Activation steering modifies LLM behavior at inference time by adding direction vectors to intermediate representations. However, unconstrained methods require manual strength search to balance behavioral gain against unintended distortion, whereas hard null-space projections require many domain-specific benign examples yet concentrate worst-case distortion on directions outside the resulting reference subspace. We propose RidgeSteer, a ridge regularized activation steering method that casts thi...
  </details>

- **2026-12-21** — Yiming Sun, Chunyu Hong, Mi Zhang — [BadPhoneAgent: Benchmarking and Jailbreaking Phone-Use Agents for Social Media Misuse](http://arxiv.org/abs/2612.34327v1)
  <details><summary>📄 Abstract</summary>
  Phone-use agents operate mobile apps through native GUIs, giving them access to functions that social platforms rarely expose through public APIs, such as reporting. Abuse of these functions relies heavily on human labor, and phone-use agents could substantially reduce its cost. Yet existing benchmarks rely on mock apps that offer limited support for abuse relevant functions, and they cover only a narrow range of real-world abuse scenarios. In this work, we take a pioneering step toward systemat...
  </details>

- **2026-12-20** — Wei Zhai, Xiang Liu, Ziwei Li et al. — [PORT: Plug-In Capability Transfer Across Model Families](http://arxiv.org/abs/2612.32946v1)
  <details><summary>📄 Abstract</summary>
  Can a capability learned by one language model be transferred to a different model family and used there without retraining? Cross-family transfer typically requires retraining the target model, constructing a separate converter for each pair of models, or relying on a shared output space. We present PORT, which packages a capability as a self-contained, plug-in module rather than as behavior fused into a host model. Built once, the module produces predictions directly in a frozen target model's...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 9 papers

- **2026-12-22** — Radouane Bouchekir, Damir Safin, Dian Balta — [AGENTGUARD: Authenticated Delegation and Just-in-Time Policy Synthesis for Securing LLM Agents](http://arxiv.org/abs/2612.36688v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents increasingly act on users' behalf through external tools and services, exposing a gap between authentication and task-level authorization. Today an agent acts under a bearer credential that impersonates the user. Such a credential carries neither an agent identity nor a verifiable record of the authority the user delegated, so a relying party cannot verify that a specific agent is acting for a specific user under a delegation the user authorized. This gap become...
  </details>

- **2026-12-22** — Mohammed Alshaalan, Miguel R. D. Rodrigues — [Entropy Signatures of Adversarial Suffixes for Indirect Prompt Injection in Tool-Using LLM Agents](http://arxiv.org/abs/2612.36512v1)
  <details><summary>📄 Abstract</summary>
  Tool-using large language model (LLM) agents are vulnerable to indirect prompt injection: an adversarial instruction hidden in a tool observation. We study defended cases where the bare injection fails but a fluent, optimization-based adversarial suffix induces an attacker-chosen tool call while evading a standard perplexity filter. We ask whether predictive entropy provides a pre-action screen that complements perplexity, without fitting detector weights. We test this with CPD Online, an entrop...
  </details>

- **2026-12-22** — Guiyi Zeng, Wei Liu, Junqing Yu et al. — [DepthGate: Depth-Aware Gated Steering for Instruction-Data Separation in LLMs](http://arxiv.org/abs/2612.36208v1)
  <details><summary>📄 Abstract</summary>
  Large language models often process trusted instructions that specify the task and untrusted data that supply task-relevant content within the same context. Prompt injection arises when adversarial instructions embedded in untrusted data override the trusted task. Instruction-data separation makes this role boundary explicit, but existing approaches enforce it through system-level controls or input-level role encoding, leaving its treatment during depth-wise model computation largely unspecified...
  </details>

- **2026-12-22** — Georgios Politis, Evangelos Pappas — [Self-Persisting Prompt Injection and Suffix-Cache Staleness in Context Language Models](http://arxiv.org/abs/2612.36131v1)
  <details><summary>📄 Abstract</summary>
  Modern AI agents save compute by editing or deleting parts of their own prompt mid-task. Context Language Models (CLMs) pair those live edits with Suffix Cache Reuse, which keeps GPU key-value memory for surviving text and shifts its positions backward instead of recomputing from scratch. That shortcut leaves a hidden security flaw. Deleting malicious text does not erase its influence. Hidden commands can survive inside shortened working notes or linger invisibly inside the reused GPU cache behi...
  </details>

- **2026-12-21** — Shuquan Wang, Erfan Pirmorad, Jack Ji — [FinMAS: Evaluating Indirect Prompt Injection in Financial Multi-Agent Systems](http://arxiv.org/abs/2612.35728v1)
  <details><summary>📄 Abstract</summary>
  LLM agents are increasingly deployed as teams, in which some agents read untrusted external data while more privileged agents take consequential actions. We ask how this division of labor changes a system's exposure to indirect prompt injection, where an attacker hides an instruction in the data an agent reads. We introduce FinMAS, a financial multi-agent-system security benchmark: 57 realistic agent tasks across five areas of finance, each paired with injection attacks and scored by a determini...
  </details>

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


### 📂 tool-use-attack
*工具使用攻击 / Tool-Use Attacks* — 2 papers

- **2026-12-22** — Mingxuan Liu, Pengfei Cao, Zhuoran Jin et al. — [Know-Surgery: An Agent-Ready Workbench for Knowledge Injection, Editing, and Unlearning in LLMs and VLMs](http://arxiv.org/abs/2612.36849v1)
  <details><summary>📄 Abstract</summary>
  Deployed large language models (LLMs) and vision-language models (VLMs) require continual and controllable knowledge updates to incorporate new information, correct outdated associations, and reduce the influence of sensitive data. Yet existing toolkits primarily address individual operations, requiring repeated adaptation across tasks, models, and datasets. We present Know-Surgery, an agent-ready workbench that unifies knowledge injection, editing, and unlearning, supporting factual, event, pro...
  </details>

- **2026-12-20** — Mahesh Kumar, Vishal Sanghani, Gyanendar Manohar — [Security Challenges and Malicious Skills in AI Agent Ecosystems](http://arxiv.org/abs/2612.32876v1)
  <details><summary>📄 Abstract</summary>
  Agent skills---natural-language instruction packages that extend large language model agents---execute with the full privileges of the invoking agent and are distributed through open marketplaces. The security response has been imported from software supply-chain practice: signing, content hashing, provenance attestation, and pre-publication scanning. We argue that this response rests on an assumption agent skills systematically violate. Each of these controls binds trust to a \emph{fixed artifa...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 5 papers

- **2026-12-21** — Chong Chen, Shuohan Wu, Yuhan Jin et al. — [Broken Promises: Agent Abuse in the ERC-8004 Ecosystem](http://arxiv.org/abs/2612.34920v2)
  <details><summary>📄 Abstract</summary>
  Large language models have enabled autonomous agents that can use tools, complete tasks, and interact with other agents with limited human supervision. This growing agent ecosystem requires reliable mechanisms for agent discovery and delegation. To address this need, the proposed ERC-8004 protocol allows agents to publish on-chain identities and reputation records. However, ERC-8004 also introduces new security risks when registry information does not match actual agent behavior. Registered agen...
  </details>

- **2026-12-21** — Chenqing Zhu, Yanbo Dai, Junhao Dong et al. — [When Text Dominates: Understanding and Designing Dual-Key Backdoors in MLLMs](http://arxiv.org/abs/2612.34403v2)
  <details><summary>📄 Abstract</summary>
  Dual-key backdoors in multimodal large language models (MLLMs) aim to elicit an attacker-chosen response only when image and text triggers appear together. We investigate whether this joint requirement can be learned with low-amplitude universal adversarial perturbations (UAPs) that limit visible image changes. We find that activation can become dominated by the text trigger, even when single-trigger inputs are trained to receive normal responses. Through gradient analysis and visual-state repla...
  </details>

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
*对抗攻击 / Adversarial Attacks* — 2 papers

- **2026-12-20** — Jiacheng Huang, Ning Yu, Xiaoyin Yi — [Multi-Hop Semantic Association-based Adversarial Attack and Defense Method for Natural Language Processing Systems](http://arxiv.org/abs/2612.33164v1)
  <details><summary>📄 Abstract</summary>
  Most existing character-level and word-level textual adversarial attacks focus on simple perturbations, which often do not utilize the associative abilities of human beings in real-world. In this paper, we propose a new framework for generating adversarial examples through multi-hop semantic perturbations, which generates a multi-hop association graph for Chinese and English words based on human associative paradigms for building a search space of potential adversarial examples. To search for th...
  </details>

- **2026-12-20** — Dayong Ye, Tianqing Zhu, Ruiding Huang et al. — [Trusting What Agents Do, Not What They Score: Behavior-based Audit in Offline RL](http://arxiv.org/abs/2612.32753v1)
  <details><summary>📄 Abstract</summary>
  Offline reinforcement learning (offline RL) enables agents to learn effective decision-making policies from pre-collected RL datasets without interacting with the environment. As these datasets are costly to create and valuable in practice, auditing whether a suspect model was trained using a protected dataset has become an important problem. Existing auditing approaches primarily rely on reward score-based signals. However, we show that such auditing methods can be easily circumvented without s...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 29 papers

- **2026-12-22** — Efstratios Zaradoukas, Yuxiao Li, Davide Gabrielli et al. — [Mode-Avoiding Unlearning via Negative-Order Rényi Divergence](http://arxiv.org/abs/2612.37178v1)
  <details><summary>📄 Abstract</summary>
  Recent work on continual learning in Large Language Models (LLMs) shows that on-policy finetuning is implicitly biased toward the solution of minimal KL divergence from the base model, allowing reverse-KL-driven objectives to learn new knowledge while largely preserving prior capabilities. We argue that unlearning can be viewed as the inverse analogue of continual learning: rather than adding a mode while preserving the rest of the distribution, it must remove a specific forget mode while leavin...
  </details>

- **2026-12-22** — Rui Sun, Elizabeth Lui, Zehua Cheng et al. — [InsightLeak: Shared Reasoning Traces Reveal Private Tasks in Multi-Agent Federation](http://arxiv.org/abs/2612.36803v1)
  <details><summary>📄 Abstract</summary>
  Sharing reasoning traces lets large language model (LLM) agents transfer experience, but can reveal the private tasks behind them. We present InsightLeak, a study of insight leakage in Federation over Text (FoT), where a server distills agents' traces into a shared library. Experiments across six agent models and three domains show that low verbatim overlap can coexist with substantial source exposure. On Qwen3-32B, BM25 retrieval links 46.7% of uploads to their source among 280 candidate tasks ...
  </details>

- **2026-12-22** — Raaghav Raaj, Shashij Gupta, Dileep Chagam — [CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Attacks](http://arxiv.org/abs/2612.36128v1)
  <details><summary>📄 Abstract</summary>
  Voice agents now answer customer phone lines and act on what callers say: they cancel bookings, issue refunds and read out account details. CK-Red attacks such agents in speech, turn by turn, with an attacker that changes tactics after every refusal. We test twelve voice agents from nine vendors: nine speech-to-speech models and three cascaded platforms. Each runs the same airline customer-service agent from $τ^2$-bench, with its policy, 14 tools and a database of 500 customers. An LLM testing a...
  </details>

- **2026-12-22** — Zeyu Zhang, Yutong Ke, Yansu Wang et al. — [Who Modulates Verbatim Memorization? Identifying One Single Neuron to Reduce It yet Preserve LLM Capability](http://arxiv.org/abs/2612.36559v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have demonstrated remarkable progress in various domains, but their increasing capabilities have also introduced various safety concerns. One such concern is verbatim memorization, which can lead to serious risks of privacy and copyright problems. Although previous studies have investigated the mechanisms underlying verbatim memorization and proposed corresponding mitigation strategies, methodological limitations have led prior studies to focus primarily on attention...
  </details>

- **2026-12-22** — Haoyu Wang, Baorui Ma, Donglin Di et al. — [SAX: Advancing Video Diffusion Models for Sequential Action Execution](http://arxiv.org/abs/2612.36432v1)
  <details><summary>📄 Abstract</summary>
  Video diffusion models have recently achieved remarkable visual fidelity. However, when handling complex instructions with multi-action sequential prompts, existing models frequently suffer from severe action omission or state freezing. We attribute this bottleneck to two fundamental flaws: i) semantic entanglement, where appearance and motion concepts are heavily intertwined within the text embedding space; and ii) temporal attention leakage, wherein the global nature of cross-attention along t...
  </details>

- **2026-12-22** — Zezheng Qin — [Auditable Metric-Blind 3D Program Repair: Evaluator Leakage and Abstention Fragility under Group-Relative RL](http://arxiv.org/abs/2612.36324v1)
  <details><summary>📄 Abstract</summary>
  In an archived oracle harness, all 254 supervised and reinforcement-learning artifacts exposed reference metric fields in tool observations. An Auditable Metric-Blind protocol limits a 4.5B vision-language policy to target/candidate renders, GeoFunc code, and self-contained diagnostics; hidden geometry and reference metrics remain offline. A counterfactual metric-swap contract test replays a fixed four-action trace on one synthetic task under two hidden-audit fixtures. It verifies byte-identical...
  </details>

- **2026-12-22** — Arash Hassibi, Pouria Mistani, Soheil Nazar Shahsavani — [NILES: A Circuit Language for Foundation Models in Generative Physical Design](http://arxiv.org/abs/2612.36133v1)
  <details><summary>📄 Abstract</summary>
  NILES is a language that represents an implemented circuit as aligned token sequences, analogous to SMILES for molecular graphs. Each sequence is a traversal with branch delimiters for fan-out and paired markers for reconvergent loops, and aligned tracks carry relative pointers, logic function, electrical characterization, and physical implementation. A single grammar describes the inside of a standard cell, a routed net, and a connected netlist subgraph, so transformers can read circuit structu...
  </details>

- **2026-12-22** —  DreamX Team, Yong Wang, Xiangxiang Chu et al. — [WorkX: A Privacy-first and Cost-efficient AI Assistant](http://arxiv.org/abs/2612.36899v1)
  <details><summary>📄 Abstract</summary>
  As desktop agents become increasingly integrated into everyday workflows, their reliance on cloud inference raises concerns about data privacy and inference costs. Recent advances have enabled on-device models to handle a wide range of desktop tasks. However, complex, long-horizon tasks often require the complementary capabilities of local and cloud models. We present WorkX, a desktop agent that integrates on-device and cloud inference. At each turn, WorkX selects a model based on reasoning comp...
  </details>

- **2026-12-22** — Miri Liu, Aditya Agrawal, Aman Singh Thakur et al. — [Community-Grounded Memory: Cold-Start Personalization for LLM Assistants from User Attributes](http://arxiv.org/abs/2612.36431v1)
  <details><summary>📄 Abstract</summary>
  Conversational assistants give better responses when those responses are personalized, yet most users are cold-start, with no interaction history to condition on. This is a long-standing open problem in recommendation and personalization. We introduce Community-Grounded Memory (CGM), which personalizes for these users from a community-grounded prior: it predicts a new user's opinions from attributes observable even at first contact, learned from a separate community that already expresses those ...
  </details>

- **2026-12-22** — Zenan Huang, Chao Li, Zhihao Tang et al. — [Decision Robustness under Imperfect Evidence in Neuro-Symbolic Clinical Systems](http://arxiv.org/abs/2612.36429v1)
  <details><summary>📄 Abstract</summary>
  Clinical decision systems must sometimes withhold a conclusion when evidence is incomplete or contradictory. They must also preserve a justified conclusion when the evidence strengthens. We study decision robustness under imperfect evidence in neuro-symbolic systems that apply clinical rules to observations extracted by language models. We introduce MedRust, a formally verified Rust framework that checks both individual evidence states and how decisions respond to specified changes in evidence. ...
  </details>

- **2026-12-22** — Lili Wu, Lingyun Wu, Bufang Yang et al. — [MedPreceptor: Decoupled Process Supervision for Active Clinical Inquiry in Multi-Turn Medical Consultations](http://arxiv.org/abs/2612.36143v1)
  <details><summary>📄 Abstract</summary>
  Effective medical consultation requires clinicians to elicit key information across multiple turns. Both clinicians and medical large language models (LLMs) can repeat questions, overlook relevant evidence, or reach a diagnosis prematurely. Existing approaches often fine-tune the Doctor LLM itself, making supervision difficult to reuse across models. We introduce MedPreceptor, an external supervisor that monitors the consultation and intervenes selectively without modifying the Doctor LLM. A two...
  </details>

- **2026-12-21** — Zuhal Karadavut, Yücel Numan Karadavut — [Tunnel-Taught: Mirroring Frontier Rankings in a Wind Tunnel, Then Matching Them for $5.82](http://arxiv.org/abs/2612.35076v2)
  <details><summary>📄 Abstract</summary>
  Physics simulators offer deterministic rewards for language models, yet every solver is a finite discretisation with grid and boundary weak spots. We evaluate an open 2D/3D lattice Boltzmann wind tunnel validated on the Schaefer-Turek benchmark across 29 untuned models, 2,048 smooth CMA-ES runs, 5 ppm reverse-mode autodiff, and fine-tuned 1.7B-4B models. The cheap 12-cell practice judge tracks the 24-cell curved-wall official judge tightly (Spearman rho = 0.987 over 48 blind shapes), and the unc...
  </details>

- **2026-12-21** — Xiao Zhan, Hana Kopecka, Guangzhi Sun et al. — [Understanding Interdependent Privacy in LLM Use](http://arxiv.org/abs/2612.35786v1)
  <details><summary>📄 Abstract</summary>
  Everyday use of large language models (LLMs) often involves information about people beyond the user, raising interdependent privacy concerns. We investigate how users disclose others' information and understand its privacy implications through a mixed-methods survey of 527 LLM users, grounded in specific disclosure incidents using the Critical Incident Technique. We show how others' information enters LLM interactions across interpersonal, medical, and occupational domains, and how participants...
  </details>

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


### 📂 steganography
*隐写与隐蔽通信 / Steganography & Covert Communication* — 3 papers

- **2026-12-22** — Hirotaka Osawa — [Who Thinks What About Whom? Recursive Mental Models of Other Agents in Human-Agent Interaction](http://arxiv.org/abs/2612.36963v1)
  <details><summary>📄 Abstract</summary>
  Mental model research in HCI has largely asked how people understand what a system is and how it works. We argue that this framing is insufficient once AI systems are designed, and perceived, as social agents, because such agents hold internal states concerning other humans and agents. Mental models of social agents are therefore recursive: a user may recognize that "agent A thinks that agent B thinks X, whereas B actually thinks Y." We propose a level scheme separating the mechanism model (M0),...
  </details>

- **2026-12-21** — Dehua Zhu, Yajie Wang, Zheng Lu et al. — [SRS: From Detection to Secret Recovery in Image Steganalysis](http://arxiv.org/abs/2612.34498v2)
  <details><summary>📄 Abstract</summary>
  Large-capacity image steganography can hide an entire secret image in a stego image with little perceptual distortion, potentially enabling high-capacity covert communication through Web image-sharing platforms. However, existing image steganalysis is largely detection-oriented and provides limited capability to recover the embedded secret, restricting content-level analysis of such Web-based covert communication in digital forensics and cybercrime investigation. In this paper, we propose Secret...
  </details>

- **2026-12-21** — Tom Yan, Simon Du, Natasha Jaques — [The Accidental AI Cartel: Toward Behavioral Foundations of LLM Collusion](http://arxiv.org/abs/2612.34046v1)
  <details><summary>📄 Abstract</summary>
  LLMs are increasingly being deployed in enterprise settings, presenting a shift from siloed, single models to interacting systems of models. Our paper studies collusion, a notable concern in multi-LLM systems in markets. Using auctions as the quantitative testbed, we perform a thorough investigation into collusion in economic settings. We first affirm the prevalence and robustness of collusion and find, surprisingly, that the LLM auction outcome is often collusive albeit sub-optimally so. We the...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 12 papers

- **2026-12-22** — Max Krüger, Patrick Gustav Blaneck, Christian Rene Thelen et al. — [BASH@GermEval Shared Task 2026: Transformer Ensembles for German Harmful Content Detection in Social Media](http://arxiv.org/abs/2612.36733v1)
  <details><summary>📄 Abstract</summary>
  Harmful content detection in social media is important for supporting moderation and the empirical analysis of online political communication. In German social media, such detection remains challenging because calls to action (C2A), attacks on the liberal democratic basic order (DBO), violence-related content (VIO), and defamatory offenses (DEF) can be expressed indirectly and can be ambiguous. We present team BASH's approaches to the GermEval 2026 Shared Task on Harmful Content Detection in Soc...
  </details>

- **2026-12-22** — Mingyu Li, Zhi Zheng, Hongzuo Shi et al. — [ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution](http://arxiv.org/abs/2612.36225v1)
  <details><summary>📄 Abstract</summary>
  LLM-based multi-agent systems increasingly rely on learnable orchestration to coordinate specialized agents for complex tasks. Self-evolving orchestration further seeks to improve the orchestration policy from accumulated execution experience, making effective credit assignment over past trajectories critical. However, a single task- or trajectory-level outcome cannot distinguish the heterogeneous effects of individual agent transitions: the same execution may contain useful, redundant, and harm...
  </details>

- **2026-12-21** — Bowen Wei, Han Xie, Jianfeng He et al. — [HILT: Hazard-Informed Localized Teaching for Safer Language Models](http://arxiv.org/abs/2612.35995v1)
  <details><summary>📄 Abstract</summary>
  Safety training for tool-using language models must correct hazardous decisions while retaining useful task behavior. Trajectory-level feedback identifies unsafe episodes but leaves unclear where corrective learning should begin and what evidence should guide it. We introduce HILT (Hazard-Informed Localized Teaching), a framework that couples the student's starting context with verifier evidence supplied to a privileged teacher. This connects the decision being corrected with evidence of its har...
  </details>

- **2026-12-21** — Mayank Saxena — [Not All Safety Failures Are Alike: Dissecting Cross-Lingual Refusal Behavior](http://arxiv.org/abs/2612.35721v1)
  <details><summary>📄 Abstract</summary>
  Language models refuse harmful requests less often in lower-resource languages, but a refusal rate hides what the model does instead. We pose the same 404 harmful requests in English and Hindi to Qwen3-8B and Llama-3.1-8B-Instruct and grade each reply as compliance, explicit refusal, soft refusal (hedging or redirecting without declining), or broken (incoherent). Explicit refusal falls by 32.2 percentage points in Qwen and 42.3 in Llama, but the models fail differently: Qwen mostly hedges, while...
  </details>

- **2026-12-21** — Latif Eliaz, Rica Gonen — [One Agent Short of Truthful: Near-Optimal Multi-Minded Combinatorial Auctions Beyond VCG](http://arxiv.org/abs/2612.35962v1)
  <details><summary>📄 Abstract</summary>
  For multi-minded combinatorial auctions, polynomial-time algorithms achieve an $O(\sqrt m)$-approximation, optimal up to $m^η$ unless NP = ZPP. Deterministic truthful mechanisms lag behind, and the obstacle is structural: every known polynomial one with ratio bounded in $n$ and $m$ is VCG-based, maximizing welfare over a fixed range. The best ratio is of order $m/\sqrt{\log m}$, and with free disposal no polynomial maximal-in-range allocation beats $m^{1-η}$. Known non-VCG truthful mechanisms ha...
  </details>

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


### 📂 red-teaming
*红队测试 / Red Teaming* — 3 papers

- **2026-12-21** — Sebastian Lee, Andrew Saxe — [When Safety Training Blinds the Monitor: Undetected Harm in a Solvable Model](http://arxiv.org/abs/2612.35770v1)
  <details><summary>📄 Abstract</summary>
  It is well known that training against a monitor can lead to behaviours such as obfuscation, whereby models learn to evade the monitor without necessarily reducing harm (avoid getting caught rather than avoid cheating). This is an example of a broader phenomenon known as Goodhart's law. Even if avoided directly, monitor training conventionally relies on data from a helpful-only model---a model trained without safety refusals or harm constraints, and the same model that provides data for safety t...
  </details>

- **2026-12-21** — Josip Vrdoljak, Ivan Luksic, Domjan Baric — [Three-Arm Evaluation of the CliniAtlas Agentic Harness on the Full 525-Case HealthBench Professional Benchmark](http://arxiv.org/abs/2612.35713v1)
  <details><summary>📄 Abstract</summary>
  Structured clinical harnesses are a promising way to improve large language model reliability in medicine, as standalone completions frequently omit safety boundaries, accept flawed premises, or lack verifiable citations. We evaluated the nested three-arm progression of the CliniAtlas agentic harness across all 525 HealthBench Professional cases and four model backbones (DeepSeek V4.1 Flash, Gemini 3.8 Flash, Qwen4-35B-A3B, and Inkling-2-Mini). Each model ran as a standalone Base Model (Alone), ...
  </details>

- **2026-12-21** — Tuğçe Nur Pekçetin, Michael F. Xu, Bilge Mutlu — [Embodied Agents of Chaos: Characterizing Interaction Vulnerabilities in Foundation-Model-Driven Robots through Situated Red Teaming](http://arxiv.org/abs/2612.35217v1)
  <details><summary>📄 Abstract</summary>
  Multimodal foundation models enable open-ended human-robot interaction, yet their sensitivity to conversational, perceptual, and environmental cues can expose interaction vulnerabilities with physical consequences. We investigate these vulnerabilities through situated red teaming, an auditing methodology where human adversaries iteratively probe deployed robots during live tasks. In a two-week deployment, eight teams conducted 78 annotated adversarial trials across three embodiments: a desktop r...
  </details>


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 46 papers

- **2026-12-22** — Jiahao Zeng, Meng Zhang, Ming Tang et al. — [MobiCLI: Benchmarking CLI and Hybrid GUI-CLI Interaction for Mobile Agents](http://arxiv.org/abs/2612.37049v1)
  <details><summary>📄 Abstract</summary>
  Mobile agents have largely been developed and evaluated through GUI-only interaction, overlooking command-line interfaces (CLIs) that can improve execution efficiency and support operations beyond GUI actions. To bridge this gap, we introduce MobiCLI, a benchmark for evaluating CLI and hybrid GUI--CLI interaction on mobile devices. We identify five representative mobile scenarios where CLI capabilities are particularly useful: Batch Operations, File Management, Computational Tasks, Data Processi...
  </details>

- **2026-12-22** — Huaiguang Cai — [The Welfare-Stability Equilibrium: Escaping the Prisoner's Dilemma via Individual Subsidies](http://arxiv.org/abs/2612.37030v1)
  <details><summary>📄 Abstract</summary>
  In the Prisoner's Dilemma, rational agents converge to mutual defection even though cooperation benefits everyone. We introduce a new solution concept, the Welfare-Stability Equilibrium (WSE): a coordinator commits to a public rule that pays conditional subsidies to offset players' unilateral deviation gains. Under this rule, complying with any recommended or independently chosen strategy profile becomes each player's best response. A single parameter alpha >= 1, the empirically measured margina...
  </details>

- **2026-12-22** — Ranindya Paramitha, Michel Cukier, William Enck et al. — [S3C2 Summit 2026-02: Industry Secure Supply Chain Summit](http://arxiv.org/abs/2612.37007v1)
  <details><summary>📄 Abstract</summary>
  The software supply chain enables practitioners to engineer scalable software systems, yet it also presents attack vectors. The recent rise of Artificial Intelligence (AI) and Large Language Models (LLMs) has brought benefits for securing the software supply chain, but also poses security risks. At the same time, software supply chain attacks are not only becoming more frequent but also more sophisticated. These opportunities and challenges encouraged efforts to strengthen software supply chain ...
  </details>

- **2026-12-22** — Jürgen Schmidhuber, Yanning Dai, Yifan Xu et al. — [Bias-Optimal Neural Universal Search With Large Language Models](http://arxiv.org/abs/2612.37003v1)
  <details><summary>📄 Abstract</summary>
  Universal Search (US) is an asymptotically optimal search technique for all computational problems with quickly verifiable solutions [20]. Given some problem, the US-based Bias-Optimal Search [32] and the Optimal Ordered Problem Solver (OOPS) [33] start from a probability distribution over self-delimiting, possibly nonhalting programs that compute solution candidates. The runtime allocated to each program test is essentially the program's probability times the total search time so far. Previous ...
  </details>

- **2026-12-22** — Minjeong Kim, Sungyong Baik — [CoRE: Training-Free Failure Detection for Zero-Shot Vision-Language Models](http://arxiv.org/abs/2612.36964v1)
  <details><summary>📄 Abstract</summary>
  When vision-language models (VLMs) are deployed in safety-critical applications, only correctly classified predictions can be safely acted upon. However, existing research has largely addressed prediction reliability through two separate problems, where out-of-distribution (OOD) detection determines whether an input falls outside the predefined label space, whereas misclassification detection identifies incorrectly classified in-distribution (ID) inputs. A failure-detection framework is therefor...
  </details>

- **2026-12-22** — Chunyan Mu — [A Quantitative Strategic Logic for Reasoning about Bias in Probabilistic Multiagent Systems](http://arxiv.org/abs/2612.36864v1)
  <details><summary>📄 Abstract</summary>
  As AI and multiagent systems (MASs) increasingly influence consequential decisions such as lending, hiring, and healthcare, it is important to understand not only whether bias exists, but how much bias arises and which agents can cause or prevent it. We propose a quantitative framework for reasoning about bias in MASs under strategic and probabilistic behaviour. Building on concurrent stochastic games, we introduce bias-aware stochastic MASs and define a family of degree-of-bias measures: the di...
  </details>

- **2026-12-22** — Jingdong Zhang, Zengguan Tian, Ruyun Wang et al. — [VERA: Verified Evidence Retrieval and Alignment for RAG-based Vulnerability Detection](http://arxiv.org/abs/2612.36500v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) show promise for automated vulnerability detection, but Retrieval-Augmented Generation (RAG) detectors remain unreliable in deployment-oriented settings. The bottleneck is often an evidence mismatch rather than context quantity: existing pipelines retrieve entire functions or coarse code chunks by lexical overlap or generic code similarity, mixing vulnerability-determining statements with irrelevant logic. Such contexts may resemble queries without aiding decisions. ...
  </details>

- **2026-12-22** — Namwook Lee, Jingqi Li, Jason J. Choi et al. — [Interleaved Dynamic Games: Symmetric Feedback Policies for Asynchronous Multi-Agent Sequential Decision-Making](http://arxiv.org/abs/2612.36368v1)
  <details><summary>📄 Abstract</summary>
  Feedback Nash and Stackelberg equilibria are two classical models of noncooperative dynamic games, but both assume synchronous action updates, and the Stackelberg model further imposes an asymmetric feedback structure in which the follower must observe the leader's current action. In this work, we propose the Interleaved Dynamic Game, in which agents update their actions one at a time, hold them between updates, and observe the intermediate (interleaved) state after each update. The model retain...
  </details>

- **2026-12-22** — Sangwoo Kwon, Seojune Lee, Juyoung Kim et al. — [AquaPIC: Boosting On-device LLM Quantization via Prefetching Input-wise Compensation](http://arxiv.org/abs/2612.36316v1)
  <details><summary>📄 Abstract</summary>
  Post-training quantization (PTQ) enables efficient local LLM inference, but aggressive quantization can substantially degrade accuracy. Recovering this lost accuracy typically requires additional correction data, but the gains are constrained by limited device memory budget. Prefetching correction data from second-tier memory can overcome this capacity limit, yet limited transfer bandwidth constrains their size, making compact low-rank compensation particularly suitable for this setting. We intr...
  </details>

- **2026-12-22** — Yuan Luo, Shutao Li, Bin Sun et al. — [Identifying Semantic Changes Across Arbitrary Resolutions](http://arxiv.org/abs/2612.36230v1)
  <details><summary>📄 Abstract</summary>
  Remote sensing semantic change detection (SCD) aims to simultaneously identify changed regions and recognize their semantic transitions from bi-temporal images. Existing SCD methods typically assume that the two observations share identical spatial resolutions, which limits their applicability in practical scenarios involving different sensors, platforms, or imaging conditions. Resolution variations may alter object appearances and spatial details across temporal observations, leading to inconsi...
  </details>

- **2026-12-22** — Anpu Li, Wenlan Wei, Wenhe Li — [The Winner Effect in LLM Multi-Agent Systems](http://arxiv.org/abs/2612.36104v1)
  <details><summary>📄 Abstract</summary>
  Winning begets winning: individuals with a history of victories are more likely to win again, in part because others defer to them. As large language models (LLMs) have become cheap and easy to call, multi-agent systems in which models consult one another have matured rapidly, and their final judgments depend on how each model weighs what it is told. If a model favors an answer because its source is presented as a winner rather than because the answer has merit, this bias can propagate and disto...
  </details>

- **2026-12-22** — Tahmid Zaman Tahi, Syed Samiul Alam, Haolin Tang et al. — [Collision-Aware Grant-Free Near-Field Localization with Reconfigurable Intelligent Surfaces](http://arxiv.org/abs/2612.36076v1)
  <details><summary>📄 Abstract</summary>
  Near-field localization with reconfigurable intelligent surfaces (RISs) offers a promising approach to high-precision three-dimensional (3-D) positioning. However, existing approaches often assume known user counts, perfect channel knowledge, or collision-free pilots. These assumptions are difficult to satisfy in practical grant-free networks. In particular, when several users select the same pilot, stronger signals can mask weaker users, making both user counting and localization difficult. To ...
  </details>

- **2026-12-21** — Michele Lizzit, Marino Miculan, Vincenzo Riccio — [Prompting Strategies and Confidence Filtering in Agentic LLM Vulnerability Detection: An Empirical Study](http://arxiv.org/abs/2612.35982v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM) agents are increasingly used for vulnerability detection. They often leverage confidence filters and non-neutral prompts, e.g., instructing the model to act like an expert, telling it that a vulnerability is present, or framing the task as identifying "the one real bug" among false leads. However, the effects of these strategies on detection performance and cost have not been systematically evaluated empirically. We conduct a controlled study using a fixed agentic vuln...
  </details>

- **2026-12-21** — Andrew Stratton, Christoforos Mavrogiannis — [Measuring the Value of Interaction Modeling in Human Trajectory Prediction](http://arxiv.org/abs/2612.35890v1)
  <details><summary>📄 Abstract</summary>
  Interaction is prevalent in pedestrian spaces, so modeling it is central for accurate human trajectory prediction. Because interaction is hard to specify analytically, state-of-the-art models learn it implicitly through neural architectures with inter-agent functions. Recent performance gains are routinely credited to better interaction modeling, yet how much interaction contributes beyond individual motion modeling remains untested. Our key insight is that while interaction is hard to measure, ...
  </details>

- **2026-12-21** — Georgia Kouvoutsakis, Caio Mucchiani, Pamodya Peiris et al. — [Exploration of a New Inter-Limb Coordination Training Paradigm using Socially Assistive Aerial Robots and Humanoid Synthetic Agents](http://arxiv.org/abs/2612.35882v1)
  <details><summary>📄 Abstract</summary>
  Infant contingency learning environments typically use tangible interactive tools that offer a single reward. Aerial robots, capable of dynamic three-dimensional motion, offer the potential for more dynamic, targeted rewards. This paper presents the development and evaluation of a two-stage closed-loop contingency learning framework featuring a Humanoid Synthetic Agent (HSA) and a Socially Assistive Aerial Robot (SA$^2$R). For safety at this stage of testbed development, the HSA performs and ada...
  </details>

- **2026-12-21** — Qinwen Ge, Ping He, Anne Tumlin et al. — [Graph-Informed MLPs: Exploring the Utility-Verifiability Trade-off in Graph Learning](http://arxiv.org/abs/2612.35751v1)
  <details><summary>📄 Abstract</summary>
  Many real-world systems are inherently relational. Graph neural networks (GNNs) exploit these relationships to improve predictive utility, but their message-passing operations introduce dependencies that make formal verification computationally expensive or even infeasible. Conversely, conventional multilayer perceptrons (MLPs) are generally easier to verify but sacrifice predictive utility by ignoring graph structure. In this work, we investigate whether graph-informed MLPs can provide a favora...
  </details>

- **2026-12-21** — Xuheng Li, Elaine Li, Jason Nieh — [Machine-Checked Security and Correctness Verification of the pKVM Hypervisor](http://arxiv.org/abs/2612.35739v1)
  <details><summary>📄 Abstract</summary>
  The protected KVM (pKVM) hypervisor in the Android Linux kernel protects security-critical workloads from a compromised host. Its guarantees rest on a lowvisor deployed on millions of devices but assured to date only through code review and testing. We present the first machine-checked verification of pKVM, proving both its security and its correctness. For security, we prove confidentiality and integrity of protected VM CPU and memory state against a malicious host. For correctness, we prove co...
  </details>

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


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 69 papers

- **2026-12-22** — Xiaoyi Ji, Anders Blilie, Nita Mulliqi et al. — [Temporal stability limits of AI-based pathology: A longitudinal stress test of Gleason grading models](http://arxiv.org/abs/2612.36881v1)
  <details><summary>📄 Abstract</summary>
  While batch effects in different dimensions in digital pathology AI have been studied, temporal robustness, which is the ability of models to maintain stable performance as data characteristics change over time, remains largely unexplored. We investigated this issue through a controlled longitudinal stress test: a fixed set of 119 prostate core needle biopsy slides was repeatedly scanned on a Hamamatsu NanoZoomer S60 scanner every 14 days for one year, alongside a color calibration slide to asse...
  </details>

- **2026-12-22** — Feni Isdaryani, Kangyu Lin, Toshiyuki Ohtsuka — [Numerical Penalty Method for Noncooperative Multi-Agent Generalized Nash Differential Game](http://arxiv.org/abs/2612.36422v1)
  <details><summary>📄 Abstract</summary>
  This paper presents a new numerical approach to solve generalized Nash differential game (GNDG) problems for a noncooperative multi-agent system with a shared constraint, in which each agent's feasible strategy set depends on the other agents' strategies. First, we reformulate the original GNDG as a differential complementarity system using the minimum principle. We then propose a D-gap penalty method to reduce the differential complementarity system into a standard nonlinear programming (NLP) p...
  </details>

- **2026-12-22** — Hanwen Zhang, Dusit Niyato, Yinqiu Liu et al. — [Guardrails against herding and oscillation of large language model home energy agents in IoT demand response](http://arxiv.org/abs/2612.37185v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM)-based Internet of Things (IoT) agents can schedule home electricity consumption based on dynamic prices, operating constraints of energy consumption units, and user preferences. However, when many homes use similar LLMs, their IoT agents can exhibit suboptimal behaviors. Under time-of-use pricing, simultaneous consumption scheduled by the IoT agents can create a new demand peak. Under real-time pricing, the peak can fluctuate between hours on consecutive days. To mitig...
  </details>

- **2026-12-22** — Sergey Musienko — [Efficient Adaptation of EEG Foundation Models: Exact Subspace Bayes and Calibrated Fusion](http://arxiv.org/abs/2612.37154v1)
  <details><summary>📄 Abstract</summary>
  Pretrained EEG foundation models (FMs) emit high-dimensional, multi-token features (d in [192, 107,008]), yet cross-session few-shot adaptation exposes three failures: unfloored covariance priors collapse on ill-conditioned spectra, global token averaging erases electrode topography, and fixed-penalty linear probes miscalibrate under session shift while dense covariance heads need 1-87 GB RAM. We resolve these for frozen embeddings and small budgets without backpropagation.   First, under isotro...
  </details>

- **2026-12-22** — Yicheng Xing, Dahu Feng, Luping Shi et al. — [Dedicated Results Without Dedicated GPUs: Whole-GPU Sharing with Dresha](http://arxiv.org/abs/2612.37091v1)
  <details><summary>📄 Abstract</summary>
  The rise of large language models (LLMs) has made GPUs scarce. Two classes of workloads compete for them. Resident workloads include LLM inference and training, and burst tests include kernel tuning and smoke tests. Burst tests require accurate timing, correct results and fault isolation, so each test runs alone on a dedicated GPU. Tests must also start promptly, so teams reserve many GPUs, which remain mostly idle. To avoid this waste, tests could share GPUs with each other and with resident wo...
  </details>

- **2026-12-22** — Çağrı Yeşil — [One Model, Two Roles: Integrating Input Moderation into Conversational Language Models](http://arxiv.org/abs/2612.36593v1)
  <details><summary>📄 Abstract</summary>
  Deployed large language models (LLMs) are usually protected by a separate guard model that classifies each request before the assistant answers. This dual-model design introduces additional memory requirements, inference computation, and operational complexity, as both networks must be deployed and maintained. We ask whether one model can do both jobs. We fine-tune Qwen3-1.7B to begin every response with a short safety tag, <safety>safe|unsafe</safety>, that classifies the user's request, follow...
  </details>

- **2026-12-22** — Shaohua Dong — [Chip Design by Conversation: A 125 mm^2 NPU Array from RTL to Layout](http://arxiv.org/abs/2612.36377v1)
  <details><summary>📄 Abstract</summary>
  We report a chip implementation carried out by a person with no chip-design background, working only through chat with an LLM (Anthropic Claude Opus 5.5), using only open-source tools. The model wrote and verified the RTL of a transformer NPU and drove a four-level hierarchical implementation of its GEMM array from RTL to GDSII with Yosys and OpenROAD. The array has 262,144 MACs on a 125 mm^2 ASAP7 die and is built from 128 copies of one tile. The final layout meets setup at 700 MHz in the slow ...
  </details>

- **2026-12-22** — Zongyu Yang, Haitao Li, Li Yan et al. — [TRACE: Adaptive Multi-Track Verification for Zero-Tuning Open-Vocabulary Remote Sensing Change Detection](http://arxiv.org/abs/2612.36376v1)
  <details><summary>📄 Abstract</summary>
  Remote sensing change detection is essential for monitoring dynamic changes in the Earth's surface. Advances in vision foundation models have enabled training-free open-vocabulary change detection (OVCD) using bi-temporal imagery and text prompts. However, existing methods often require dataset-specific parameter adjustment and apply fixed verification strategies across heterogeneous scenes. Variations in viewing geometry, object density, and land-cover morphology challenge the reliability of in...
  </details>

- **2026-12-22** — Cole Kurashige, Nico Lehmann, Ranjit Jhala — [Polarized Contract Synthesis](http://arxiv.org/abs/2612.36265v1)
  <details><summary>📄 Abstract</summary>
  Modular contract annotations -- preconditions, postconditions, and loop invariants -- are needed for scalable code verification, but writing them is tedious and error-prone. Prior automated approaches, based on abduction, SyGuS, or sampling, are limited to integer-manipulating programs and cannot handle collections, closures, or generics, because they rely on quantifier elimination over the full verification condition. We introduce Wick, a method that overcomes these limitations using two insigh...
  </details>

- **2026-12-22** — Nikolai Bolik, Artur Andrzejak — [Weight-Space Programming as Knowledge Editing: An Exploratory Study of Agent Strategies](http://arxiv.org/abs/2612.36214v1)
  <details><summary>📄 Abstract</summary>
  Takehi et al. (2026) have shown that frontier language models can read and edit the weights of small networks without gradient-based training. We ask which strategies agents use when they apply this ability to knowledge editing, a task with well established evaluation and established methods. We first examine whether general weight reading abilities only emerge with newer models. We then let agents edit in a gradient-free sandbox with the goal to change next-token predictions in Pythia-14M and f...
  </details>

- **2026-12-22** — Abhinaya S. B., Meghna Gupta, Anupam Das et al. — [Safe, Age-Appropriate GenAI from the Perspectives of Platforms, Parents, and Children](http://arxiv.org/abs/2612.36039v1)
  <details><summary>📄 Abstract</summary>
  Children's use of generative AI is rapidly rising, driven by easy access to general-purpose chatbots, a growing ecosystem of child-specific GenAI apps, and increasing adoption of GenAI in educational contexts. However, parents have limited control over their children's consumption of AI content, with non-standardized parental controls across tools and vague content filters. We systematically study the GenAI parental control ecosystem, identify what aspects of children's GenAI interactions parent...
  </details>

- **2026-12-22** — Jiawen Wen, Yichi Zhang, Xidong Zhang et al. — [TouchICL: Efficient and Evolving Tactile In-Context Learning for Contact-Rich Robot Manipulation](http://arxiv.org/abs/2612.37035v1)
  <details><summary>📄 Abstract</summary>
  Frontier vision-language models (VLMs) with native visuo-tactile understanding have catalyzed robot-use agents (RUAs) for contact-rich manipulation, yet translating this perceptual capability into efficient, reliable closed-loop control remains challenging under rapid physical contact dynamics. While existing tactile in-context learning (ICL) RUAs append touch as passive input tokens, they still face three coupled bottlenecks: context-density mismatch, reasoning granularity mismatch, and limited...
  </details>

- **2026-12-22** — Martin Appel, Robert Grepl, Jaroslav Hrdina — [Efficient trajectory planning of a UR5e manipulator around a single spherical obstacle with help of geometric algebras](http://arxiv.org/abs/2612.36508v1)
  <details><summary>📄 Abstract</summary>
  This paper investigates energy-efficient trajectory planning for a UR manipulator operating in the presence of a single spherical obstacle. The proposed approach focuses on minimizing the energetic demands associated with obstacle avoidance while preserving smooth and collision-free manipulator motion. The obstacle is represented using a simplified spherical model, enabling efficient geometric computations and real-time applicability. To describe spatial relationships and robot kinematics, the m...
  </details>

- **2026-12-22** — Antoine Brimont, Titus Zaharia — [SPOTCAP: Unified End-to-End Event Spotting and Captioning for Tennis Videos](http://arxiv.org/abs/2612.37121v1)
  <details><summary>📄 Abstract</summary>
  Automatically analyzing broadcast tennis requires both the precise localization of fast events and the generation of rich natural-language commentary. Precise Event Spotting (PES) models capture high-frame-rate dynamics but are restricted to a fixed set of classes, whereas Video-LLMs produce fluent descriptions but operate at low frame rates. Recent tennis-specific methods combine the two through decoupled pipelines, in which an external spotter serializes detected events into text for a Video-L...
  </details>

- **2026-12-22** — Tobias Kiecker, Cedric Richter, Lars Grunske — [When LLMs Are the Compiler: Evaluating the Faithfulness of LLM-Generated Prompt Maps](http://arxiv.org/abs/2612.37100v1)
  <details><summary>📄 Abstract</summary>
  Developers increasingly write and maintain natural language descriptions of what they want and accept the code an LLM generates, much as developers stopped inspecting machine code once they trusted their compilers. In this scenario, the prompt becomes the main artifact of development, and tests should be judged by what they exercise of the prompt. Yet today, tests are often judged by how much of the generated code they execute, not by which behavior of the prompt they exercise. A traditional com...
  </details>

- **2026-12-22** — Maxwell Wegelin Sarmento de Carvalho, Flavio Saab, Luiz Felipe Monteiro Seixas et al. — [Weighing the scales: Language models as judges of regulatory impact assessments](http://arxiv.org/abs/2612.37043v1)
  <details><summary>📄 Abstract</summary>
  Choosing a language model to evaluate regulatory impact assessments requires deciding which judgment it should reproduce. We compare five models with a human reference across 21 Brazilian reports and 50 criteria; three other judges scored seven of these reports. The models agree with one another more than with the reference. Where the reference gives zero, they give a positive score in about two-thirds of evaluations. The human judges also diverge: the model that agreed most with the reference w...
  </details>

- **2026-12-22** — Farizeh Aldabbas, Hossam Elsafty, Rafet Sifa — [Removing Shortcuts Is Not Enough: Auditing Graph Reasoning](http://arxiv.org/abs/2612.36721v1)
  <details><summary>📄 Abstract</summary>
  Reasoning benchmark accuracy can overstate intended ability when simpler rules recover the labels. We audit synthetic Controlled Chain-Following (CCF) tasks for task validity, held-out acquisition, and controlled extrapolation, and separately test label sufficiency on an exploratory slice of a published graph benchmark. In original CCF, the target is the only entity occurring once; a parameter-free counting rule reaches 100% without following edges, and distractor probes that break this cue drop...
  </details>

- **2026-12-22** — Valerio Triolo, Emilio Paolini, Luca Valcarenghi — [Are You an Agent? MAC-Layer Detection of LLM-Agent Traffic with O-RAN dApps](http://arxiv.org/abs/2612.36490v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM) agents are a new kind of traffic source: they autonomously chain model calls and tool invocations, with no human in the loop between steps. A Radio Access Network (RAN) that recognizes this traffic could handle it with specific policies (e.g., dedicated scheduling or slicing). However, packet encryption, such as Encrypted Client Hello and DNS over HTTPS, prevents the gNB from using payload or server names for traffic classification. Nevertheless, the signature of an ag...
  </details>

- **2026-12-22** — Ziyao Lin, Gaichao Li, Jinsong Chen et al. — [KU-GAD: Rethinking Semi-Supervised Graph Anomaly Detection with Known-Unlabeled Discrimination](http://arxiv.org/abs/2612.36355v1)
  <details><summary>📄 Abstract</summary>
  Semi-supervised graph anomaly detection (GAD) typically has access to only a small set of verified normal nodes, while anomaly labels remain unavailable. Existing methods infer anomaly information indirectly through normality modeling or surrogate signals, leaving unclear whether the observed unlabeled population can provide direct supervision for anomaly ranking. In this work, we revisit this setting from a population perspective and show that, under a fixed representation and representative no...
  </details>

- **2026-12-21** — Kaysarul Anas Apurba, Md. Hasibul Hasan, Mahedee Zaman Moon et al. — [HoneyAgent: When Do Deception Tripwires Reveal Hijacked LLM Agents?](http://arxiv.org/abs/2612.36015v1)
  <details><summary>📄 Abstract</summary>
  LLM agents read emails, files, and web pages that an attacker can write, and a hidden instruction can make the agent act for the attacker without any runtime signal of compromise. Deception promises such a signal: a decoy that no legitimate task touches should only be touched by a hijacked agent. We measure when this holds. HoneyAgent adds honey-tools, plausible tools that no legitimate task needs, and per-session honey-data, secrets planted where an attacker would look, to an unmodified agent's...
  </details>

- **2026-12-21** — Ali Dehghantanha, Sileshi Nibret Zeleke — [Where AI Assurance Ends: Designing Forensic Readiness into AI Systems](http://arxiv.org/abs/2612.35813v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) systems are now evaluated before deployment, monitored while they run and constrained by runtime policy. These assurance practices answer a question asked while the system is operating: is it behaving as intended? Forensic investigation asks a different question after the fact: what did the system do, why, and can that account be defended to someone who was not present? This brief argues that the records that assurance leaves behind are necessary but not sufficient f...
  </details>

- **2026-12-21** — Sebastian Prasanna, Arun Jose, Jurgis Kemeklis — [Chain-of-Thought Controllability Evaluations are Underelicited](http://arxiv.org/abs/2612.35873v1)
  <details><summary>📄 Abstract</summary>
  Chain-of-thought (CoT) monitoring can help oversee powerful AI models, but its reliability depends on models being unable to control their CoT to evade monitors. This capability, CoT controllability, is measured by testing whether models can follow constraints on the form of their reasoning (e.g., writing only in lowercase). We find that current evaluations are substantially underelicited. For seven of the eight reasoning models we test, the better of GEPA prompt optimization and few-shot prompt...
  </details>

- **2026-12-21** — Arian Abbasi, Ted Kwartler, Alan Aqrawi — [Toward Adaptive Safety Policy Enforcement for Self-Harm Risk in Conversations with Minors](http://arxiv.org/abs/2612.35764v1)
  <details><summary>📄 Abstract</summary>
  Products that deploy conversational AI for or around minors face a maintenance gap: youth language, trends, and probing behavior can shift quickly, while retraining, blocklists, and hand-tuned guardrails update over weeks to months. We present a human-supervised framework that semi-automates the maintenance of guardrail policy text, applied here to a proxy for under-18 suicide and self-harm (U18-SSH) risk. To exercise its components we build and release a synthetic allergen-severity corpus of 81...
  </details>

- **2026-12-21** — Aviral Chawla, Giorgio Boccarella, Juniper Lovato — [Evolutionary Search for Epistatic Circuits in LLMs](http://arxiv.org/abs/2612.35760v1)
  <details><summary>📄 Abstract</summary>
  We show that simple evolutionary search is an effective tool for discovering sparse, faithful circuits in language models. Attribution-based circuit discovery scores each edge while the model is largely intact, then assembles a circuit from the highest-scoring edges. However, an edge's importance can change substantially once other edges are removed. Such interactions call for evaluating each circuit as a whole, yet the space of candidate subgraphs is too vast to search exhaustively. We find tha...
  </details>

- **2026-12-21** — Manuel Sandoval, Arslan Bisharat, Mohammed Abuhamad et al. — [It's Not Just Bullying, It's Who Does What: Context-aware Cyberbullying Role Detection](http://arxiv.org/abs/2612.35741v1)
  <details><summary>📄 Abstract</summary>
  While prior work has produced effective models for detecting cyberbullying content, less attention has been given to identifying the distinct roles: bully, bully assistant, victim, victim defender, and passive bystander. In addition, existing cyberbullying role taxonomies overlook a crucial behavioral distinction: whether victims and defenders themselves respond aggressively or non-aggressively. We present three contributions toward fine-grained cyberbullying role detection on Instagram. First, ...
  </details>

- **2026-12-21** — Avinash Patnala, Sai Srinivas Somarouthu, Reetu Singh — [CoPack-Agents: Zero-Swap Memory Reclamation and Phase-Aware KV Scheduling for Co-Located AI Agents](http://arxiv.org/abs/2612.35695v1)
  <details><summary>📄 Abstract</summary>
  Running dozens or hundreds of stateful AI agents alongside a local open-weights LLM on a single tight-RAM Linux host exposes three concrete bottlenecks in stock Linux and stock vLLM 0.35.0. First, Linux swap keeps idle microVMs alive as host processes; inside a strict 5.0 GiB cgroup v2 cap, even 32 GiB of NVMe swap hits OOM at N=905 calibrated VMs. Second, vLLM's LRU offload policy ignores agent lifecycle state. Third, vLLM's static priority queue never re-ages waiting requests, allowing continu...
  </details>

- **2026-12-21** — Keith Dinga — [Detecting Social Bots Without Labeled Bot Accounts: Platform-Neutral, Language-Informed Behavioral Supervision](http://arxiv.org/abs/2612.35937v1)
  <details><summary>📄 Abstract</summary>
  Social bots have been used to spread misinformation and manipulate online discussion, and bots powered by large language models (LLMs) post human-like content that static classifiers can fail to detect. A dynamic, platform-neutral bot detection method, OMNI-A, is developed that integrates transformer-based language modeling with behavioral feature engineering to detect machine-generated text and social bots without relying on externally labeled bot account datasets. A three-part ensemble compris...
  </details>

- **2026-12-21** — Gerardo Pastrana, Anoushka Vyas, Sina Khoshfetrat Pakazad et al. — [Deconstructing Time-Series Foundation Model: From Architecture to Attribution](http://arxiv.org/abs/2612.35789v1)
  <details><summary>📄 Abstract</summary>
  Recent time series foundation models introduce many design changes simultaneously and are evaluated predominantly on forecasting, which obscures which design components contribute to their performance and on which tasks. This work investigates how the tokenizer, the Transformer block with its position encoding, the attention support across channels, the pretraining objective, and the synthetic data generator affect a simple patch Transformer pretrained under a single recipe. These design compone...
  </details>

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


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 52 papers

- **2026-12-22** — Yufei Chen, Yukun Zhao, Lingyong Yan et al. — [HI-OPD: Hindsight-Informed On-Policy Distillation for Long-Horizon LLM Agent](http://arxiv.org/abs/2612.37194v1)
  <details><summary>📄 Abstract</summary>
  On long-horizon tasks, large language model (LLM) agents solve complex workflows across many turns, but high inference latency and cost motivate transferring this capability from large models to smaller models. On-policy distillation (OPD) performs well in this setting by feeding a student's context to a teacher for dense token-level supervision. OPD faces two limitations: (i) unconditional alignment with the teacher restricts exploration and copies redundant habits; and (ii) forward teacher dis...
  </details>

- **2026-12-22** — Ji-Hye Oh, Hyun Jung Lee, Eunjung Jo et al. — [ProMoA-VPO: Progressive Multi-Objective Alignment for Video Prompt Optimization](http://arxiv.org/abs/2612.37096v1)
  <details><summary>📄 Abstract</summary>
  Recent Text-to-Video (T2V) models are highly prompt-sensitive, motivating video prompt optimization. However, video prompt optimization is inherently multi-objective, because optimizing a prompt for one quality dimension can degrade performance on another. Existing methods follow a two-phase pipeline of supervised fine-tuning (SFT) and preference-based alignment, yet neither phase is designed for this multi-objective structure. The SFT phase applies a uniform refinement instruction to every prom...
  </details>

- **2026-12-22** — Adil Bahaj, Mounir Ghogho — [Not All Ambiguities Are Created Equal: Characterizing Latent Ambiguity Signals via Layerwise Probing](http://arxiv.org/abs/2612.36855v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) typically return a single answer even for ambiguous prompts. We investigate whether information predictive of ambiguity is encoded in pre-answer hidden states by training lightweight probes across decoder layers of frozen Llama and Qwen models (0.8B--9B, base and instruction-tuned) using five benchmarks. Through exhaustive experiments, we demonstrate that: \textbf{(1) Depth:} Probe accuracy peaks in mid-to-late layers; \textbf{(2) Scale:} Performance gains are modest...
  </details>

- **2026-12-22** — Chanmin Park, Minyoung Kang — [CAPT: Cross-modal Anchored Prompt Tuning for Universal Cross-Domain Retrieval](http://arxiv.org/abs/2612.36840v1)
  <details><summary>📄 Abstract</summary>
  Universal Cross-Domain Retrieval (UCDR) aims to retrieve relevant images from unseen domains and categories, requiring generalization under both domain and semantic shifts. Recent methods improve UCDR by learning or simulating source-domain prompt components, but such source-based adaptation may still entangle class semantics with domain-specific visual cues. We instead propose CAPT (Cross-modal Anchored Prompt Tuning), a parameter-efficient framework that adapts a fully frozen CLIP backbone wit...
  </details>

- **2026-12-22** — Deng Weijian, Wei MingKang, Chen WanFeng et al. — [VicoBenchmark: a routing benchmark for commercial video generation, built on large-scale real production tasks](http://arxiv.org/abs/2612.36772v1)
  <details><summary>📄 Abstract</summary>
  Video generation models are proliferating and are being deployed at scale for commercial video production, with more models now reaching state-of-the-art quality. Evaluation practice has not kept pace: operator-based benchmarks are increasingly saturated, and both they and the public arenas score cases authored to probe specific capabilities rather than sampled from production traffic, in volumes too small for per-scenario conclusions. We argue that what is missing is a benchmark that is simulta...
  </details>

- **2026-12-22** — Zhongyuan Zhang, Chenxi Xia, Zeyu Liu et al. — [UniColorEdit: Unified Image Color Editing with Task-Routed Experts and Color-Aware Policy Optimization](http://arxiv.org/abs/2612.36704v1)
  <details><summary>📄 Abstract</summary>
  Photographic color grading plays a crucial role in visual aesthetics and stylistic expression, yet achieving professional-quality results requires substantial editing expertise. Recent diffusion models have made color editing more accessible through instruction-based color retouching and reference-based color transfer. However, these tasks are typically addressed separately, while naive joint training may introduce cross-task interference. To address these challenges, we propose UniColorEdit, a ...
  </details>

- **2026-12-22** — Lu Wang, Tianren Ma, Mu Zhang et al. — [Unifying Latent Denoiser with Decoder Makes Robust Image Generation](http://arxiv.org/abs/2612.36551v1)
  <details><summary>📄 Abstract</summary>
  Despite the substantial progress of latent diffusion models, the gap between generated latents and those encoded from real data remains, posing a fundamental tension between reconstruction fidelity and generative modeling. In this study, we explore a simple-yet-effective approach that jointly learns denoising and image reconstruction from encoded image latents, termed the Denoise-decode Joint Transformer (DJT). During training, the denoising and reconstruction objectives shape the shared backbon...
  </details>

- **2026-12-22** — Zhaoyan Hong, Zhenghao Ding, Junhao Lan et al. — [CloudDBOpsBench: Fine-Grained Process Evaluation of Agents for Cloud Database Operations](http://arxiv.org/abs/2612.36383v1)
  <details><summary>📄 Abstract</summary>
  Evaluating agents for cloud database operations requires both realistic cloud-service tasks and fine-grained assessment of their execution processes. However, existing interactive benchmarks primarily focus on DBMS-level operations and end-to-end outcomes, leaving cloud-specific operations and step-level capabilities insufficiently evaluated. To address these limitations, we present CloudDBOpsBench, an interactive benchmark comprising 975 tasks across six cloud database products, covering 23 ano...
  </details>

- **2026-12-22** — Binwei Yao, Zhengguang Zhou, Rheeya Uppaal et al. — [The Multilingual Alignment Paradox: Preference Conflict Hurts Alignment but Prevents Language Collapse](http://arxiv.org/abs/2612.36379v1)
  <details><summary>📄 Abstract</summary>
  Preserving language-specific preferences is challenging under language-imbalanced training, especially when preferences conflict across languages. We study this interaction using a controlled preference dataset derived from global opinion data, varying language imbalance and cross-language preference conflict. Across four multilingual LLMs, we compare supervised fine-tuning (SFT) and direct preference optimization (DPO). As imbalance increases, SFT largely preserves the input language but loses ...
  </details>

- **2026-12-22** — Aman Singh Thakur, Rishi Vedula — [Agreement Is Not Alignment: Measuring Shared Divergence in LLM Judge Panels](http://arxiv.org/abs/2612.36354v1)
  <details><summary>📄 Abstract</summary>
  Panels of LLM judges increasingly evaluate model outputs, and agreement among the judges is often read as evidence that they track human judgment. Across seven benchmarks spanning chatbot preferences, summarization and machine translation, we find that six judges agree more with one another than with humans. However, this gap cannot distinguish noisy human ratings from shared judge bias. We adapt Spearman's correction for attenuation, used before to compare two groups of human raters, into the S...
  </details>

- **2026-12-22** — Pankaj Malhotra, Sankalp Arora, Abhijeet Anand et al. — [Aligning Rule-Governed Agents and Their Evaluation](http://arxiv.org/abs/2612.36294v1)
  <details><summary>📄 Abstract</summary>
  We study rule-governed agents, whose valid behavior depends on domain rules but whose responses may be judged against the wrong standard. An agent may follow the current rule yet fail because its evaluation case, automated evaluator, or human reviewer uses a different version; conversely, an evaluator may accept an invalid response because its criterion omits a required condition. We propose a verification framework that links shared, versioned governing rules to the guidance used across four ro...
  </details>

- **2026-12-22** — Semyeong Yu, Jaeho Moon, Munchurl Kim — [SyncTAP: Tracking Any Point from Unsynchronized Multi-View Videos](http://arxiv.org/abs/2612.36259v1)
  <details><summary>📄 Abstract</summary>
  Multi-view 3D point tracking is an important prior to understand dynamic 3D scenes, but typically assumes temporally aligned input videos. Even small time offsets collapse the underlying epipolar geometry, disrupting cross-view feature aggregation and severely degrading tracking performance. We propose SyncTAP, the first unified tracking framework that jointly estimates sub-frame per-view time offsets and high-fidelity one-to-one correspondent 2D/3D trajectories from unsynchronized multi-view vi...
  </details>

- **2026-12-22** — Jianhua Yang, Puze Wang, Junhui Yin et al. — [Distributional Residual Adaptation for Open-Vocabulary Segmentation](http://arxiv.org/abs/2612.36204v1)
  <details><summary>📄 Abstract</summary>
  Open-vocabulary semantic segmentation (OVSS) inherits broad category generalization from vision-language models, but remains fragile under test-time corruptions that distort dense visual features. Existing adaptation methods often update models, memories, or prototypes using isolated high-confidence predictions. In dense prediction, these predictions can be confidently wrong, leading to noisy updates and semantic drift. We observe that, despite strong perturbations to individual patch tokens, re...
  </details>

- **2026-12-21** — Keshawn Smith, Mohamadamin Rajabinezhad, Shan Zuo — [MARVEL: Safe and Resilient Multi-Agent Reinforcement Learning under Actuator-Side Attacks](http://arxiv.org/abs/2612.35837v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent reinforcement learning (MARL) enables cooperative decision-making in connected autonomous vehicles (CAVs), yet ensuring safety under actuator-side corruptions remains challenging. While recent advances in safe reinforcement learning integrate control barrier function (CBF)-based safety filtering and reward shaping to encourage policies to internalize safety constraints, extending this paradigm to address resilience against actuator-side attacks remains largely unexplored. We propose ...
  </details>

- **2026-12-21** — Jay Mahajan, Dongjun Kim, Ge Zhu et al. — [MusicMorpher: Music Morphing via Style Tokens](http://arxiv.org/abs/2612.35949v1)
  <details><summary>📄 Abstract</summary>
  Continuous-strength instruction editing lets users specify what to change and by how much. Such methods provide this control for images, but remain underdeveloped for music because they require source-target examples or morph paths for supervision, which are hard to obtain. Image-based Kontinuous Kontext derives such trajectories from FreeMorph outputs, but requires post-filtering since interpolating zero-noise latents is non-smooth. We find image-based methods transfer poorly to music: they act...
  </details>

- **2026-12-21** — Hugo Villamizar, Jannik Fischbach, Andreas Vogelsang et al. — [On the Relationship Between Behavioural Instruction Artifacts and Requirements in LLM-Based Systems](http://arxiv.org/abs/2612.35810v1)
  <details><summary>📄 Abstract</summary>
  LLM-based systems rely on natural-language instructions incorporated into software artifacts to influence their runtime behaviour. These include prompts embedded in source code, reusable prompt templates, agent role definitions, tool descriptions, and orchestration instructions. Such artifacts may encode behavioural expectations, constraints, and design decisions relevant to software requirements. The relationship between these instruction artifacts and requirements is not always explicit or dir...
  </details>

- **2026-12-21** — Tengwei Li, Pengfei Ren, Chu Tang et al. — [GPDNet: Bidirectional Joint-Muscle Alignment via Discrete Global Priors and Prior-Guided Residualization](http://arxiv.org/abs/2612.34254v2)
  <details><summary>📄 Abstract</summary>
  Similar poses can accompany different muscle activations, and sparse surface electromyography (EMG) measurements leave whole-body motion underdetermined. We introduce the Global-Prior Decomposition Network (GPDNet) to predict muscle activity from motion and motion from muscle activity. The key idea is to use patterns shared across movements as a reference while leaving the timing and amplitude of each repetition to the temporal predictor. A vector-quantized autoencoder learns shared prototypes f...
  </details>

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


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 44 papers

- **2026-12-22** — Swaroop Panda — [How Many Agents Does a Usability Study Need?](http://arxiv.org/abs/2612.36825v1)
  <details><summary>📄 Abstract</summary>
  LLM agents are increasingly run again and again to find things: usability problems, bugs, vulnerabilities, failure modes. How many runs are enough is then read off a discovery curve, as with the classic "five users" rule of usability testing. We show that such curves cannot be trusted unless some problems are known in advance, using agent-based usability testing as the worked case. First, we prove that the share $c$ of problems a panel can ever find is not identifiable from the problems it does ...
  </details>

- **2026-12-22** — AX Future Technology Institute — [Mi:dm K 3.0 Pro: From Intelligence to Action - Efficient AI for Korean Enterprises](http://arxiv.org/abs/2612.37199v1)
  <details><summary>📄 Abstract</summary>
  KT develops Mi:dm K 3.0 Pro as a foundation model for solving complex problems and carrying out practical tasks in Korean. Building on Mi:dm K 2.5 Pro, released in March 2026, we revise the model architecture, training data, training methods, and inference stack. We focus on domain-specific knowledge in Korean, reasoning on difficult problems, long-context understanding, and agentic capabilities. With a context window of up to 256K tokens and access to a range of tools, the model substantially i...
  </details>

- **2026-12-22** — Ruofei Bai, Enze Ye, He Sun — [Event-Guided Preference Optimization for Laboratory Video Generation](http://arxiv.org/abs/2612.36521v1)
  <details><summary>📄 Abstract</summary>
  Scaling video-driven laboratory automation requires diverse laboratory videos, yet collecting them remains costly, and existing datasets offer limited coverage. General video generators offer a scalable alternative, but domain mismatch and physical and temporal inconsistencies limit their reliability in laboratory settings. These limitations are particularly consequential in laboratory manipulations, where even subtle errors can lead to procedural failures and compromise safety. Here we introduc...
  </details>

- **2026-12-22** — Xia Wang, Ziyan An, Meiyi Ma et al. — [Intent2Query: From Natural Language Intent to Executable Spatiotemporal Queries for Multi-Agent Trajectory Retrieval](http://arxiv.org/abs/2612.36222v1)
  <details><summary>📄 Abstract</summary>
  Retrieving meaningful spatiotemporal trajectories from large-scale driving data is essential for analyzing traffic behaviors and improving autonomous systems, yet multi-agent interactions evolving over continuous space and time make retrieval difficult. Existing systems lack formally verifiable query constraints and an interface aligned with natural-language intent, which is more intuitive and flexible than example-driven similarity mining. Such intent is often ambiguous and requires semantic gr...
  </details>

- **2026-12-22** — Shaofan Liu, Tingyi Yang, Shihan Dou et al. — [RLPgR: Reinforcement Learning from Dependency-Aware Progress Rewards](http://arxiv.org/abs/2612.36261v1)
  <details><summary>📄 Abstract</summary>
  Group-relative policy optimization (GRPO) provides a stable recipe for outcome-based RL on language model reasoning, but its credit assignment is coarse: it broadcasts a single trajectory advantage to every token, regardless of how individual steps contribute to the outcome. We call this the uniform-broadcast failure mode and address it with RLPgR, a dependency-aware rescaling of the existing GRPO advantage. RLPgR parses each rollout into a Progress Dependency Graph (PDG), where each node groups...
  </details>

- **2026-12-22** — Kai Guan, Shuangkang Fang, Pengfei Wang et al. — [Robust3R: Degradation-Robust Feed-Forward 3D Reconstruction](http://arxiv.org/abs/2612.37177v1)
  <details><summary>📄 Abstract</summary>
  Feed-forward 3D reconstruction models can efficiently recover camera motion and dense scene geometry, but their predictions deteriorate substantially when videos undergo unknown compound degradations. Fine-tuning on degraded data can impair performance on clean inputs, whereas restoration-based pre-processing often introduces artifacts into multi-view geometric reasoning. We present Robust3R, a framework that integrates pretrained geometric foundation models with video restoration priors to achi...
  </details>

- **2026-12-22** — Seungmin Baek, Hwayong Nam, Jumin Kim et al. — [VG-HBM: A Variable-Granularity High Bandwidth Memory for Heterogeneous Spatial Locality](http://arxiv.org/abs/2612.36913v1)
  <details><summary>📄 Abstract</summary>
  Contemporary large language models (LLMs) exhibit heterogeneous memory access patterns: bulk sequential transfers for model weights and variable, sparse accesses for key-value cache under emerging sparse attention mechanisms. This hybrid spatial locality exposes a fundamental drawback in fixed-granularity memory interfaces. Fine-grained interfaces (e.g., conventional HBM) incur high command/address (C/A) overhead and scheduling complexity during bulk transfers. By contrast, recent coarse-grained...
  </details>

- **2026-12-22** — Yizhong Zhang, Haotian Zhang, Ao Yu et al. — [Beyond Initial Skills: Contrast-Guided Skill Evolution for Robust Learning in LLM Agents](http://arxiv.org/abs/2612.36903v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents can learn continually by accumulating and updating external procedural skills while keeping their model parameters frozen. Existing approaches typically evolve these skills by revising prior skills based on interaction experiences collected from new tasks. However, we find that their learning gains vary substantially with initial skills, even under the same sequence of subsequent training tasks, resulting in unstable or even negative skill evolution. Further ana...
  </details>

- **2026-12-22** — Zhengyi Liu, Junnan Zhou, Zhiqiu Yu et al. — [MMPS-TTA: Test-Time Adaptation for Multimodal Polyp Segmentation](http://arxiv.org/abs/2612.36867v1)
  <details><summary>📄 Abstract</summary>
  Multimodal polyp segmentation models that integrate visual features with the structured lesion attributes often suffer from performance degradation under domain shifts and missing texts, which commonly occur in real-world clinical scenarios. To address these challenges, we propose a novel test-time adaptation framework for multimodal polyp segmentation, named MMPS-TTA, which jointly handles visual domain shifts and textual modality absence during inference.Central to MMPS-TTA is the domain catal...
  </details>

- **2026-12-22** — Xue Yuan, Haoran Duan, Haijie Shang et al. — [Information-Condensed EEG Representations for Open-World Auditory Attention Decoding](http://arxiv.org/abs/2612.36856v1)
  <details><summary>📄 Abstract</summary>
  Auditory attention decoding (AAD) from electroencephalography (EEG) remains challenging in open-world scenarios. The inherently low signal-to-noise ratio (SNR) of EEG signals, together with unpredictable distribution shifts induced by variations in acoustic conditions and subjects, severely degrades decoding performance in cross-trial and cross-subject settings. To address this challenge, we propose BottleFlow, a robust AAD framework built upon information condensation, designed to learn general...
  </details>

- **2026-12-22** — Leyi Tang, Peipei Yang, Peijie Wang et al. — [Do LLMs Fail for the Same Reason? Diagnosing Reasoning Weaknesses Through Physics](http://arxiv.org/abs/2612.36769v1)
  <details><summary>📄 Abstract</summary>
  When large language models (LLMs) fail on a problem, what does this tell us about their reasoning weaknesses? A model may fail initially but solve the same problem correctly in later attempts. It may also fail on a related problem for a different reason. Physics offers a natural setting for this investigation, combining diverse reasoning challenges with scientific constraints for validation. We introduce PACE (Probe-based Assessment and Characterization of Errors), which audits failures, constru...
  </details>

- **2026-12-22** — Lili He, Sergiu Klainerman — [A physical space derivation of Morawetz-energy estimates in Kerr spacetimes for the full subextremal case](http://arxiv.org/abs/2612.36763v1)
  <details><summary>📄 Abstract</summary>
  We derive Morawetz-energy estimates for solutions of the scalar wave equation in the domain of outer communication of Kerr spacetimes throughout the full subextremal range $|a|<m$, using physical space methods designed to be robust under perturbations of the Kerr metric.   The proof rests on several new ideas. The main innovation over \cite{He-K1} is to adapt the Morawetz multipliers separately to bounded and large axial frequencies, without time frequency localization or full separation of vari...
  </details>

- **2026-12-22** — Yufei Zhang, Zeyu Jiang, Kunpeng Tu et al. — [Grounding Visual Evidence for Long-Range Language-Conditioned Navigation](http://arxiv.org/abs/2612.36646v1)
  <details><summary>📄 Abstract</summary>
  Long-range language-conditioned visual navigation (LCVN) requires embodied agents to follow natural-language instructions across environments spanning hundreds of meters. Topology-based LCVN relies on visual appearance for target retrieval, map construction, and navigation, but appearance becomes an unreliable proxy for task relevance at long range: similar landmarks confuse retrieval, visually redundant observations can be instruction-critical, and appearance variation causes waypoint errors to...
  </details>

- **2026-12-22** — Alexander Weers, Daniel Rueckert, Martin J. Menten — [CIPS: Correct-Incorrect Prefix Score as a Baseline for RL with Verifiable Rewards](http://arxiv.org/abs/2612.36549v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning with verifiable rewards (RLVR) is a simple and effective recipe for improving the reasoning capabilities of large language models, but its sequence-level rewards provide only a coarse signal for credit assignment. Cheaper alternatives to process reward models and Monte Carlo sampling use the likelihood of the correct answer as a prefix-level signal, but this likelihood also reflects spurious context and answer syntax rather than reasoning progress alone. We introduce the c...
  </details>

- **2026-12-22** — Li Yunfan, Yu Zhao, Jiatang Luo et al. — [OPAL: Opponent-Aware Planning with Beliefs over Hidden Preferences for LLM Agents under Incomplete Information](http://arxiv.org/abs/2612.36504v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents have progressed from generating responses to making multi-step decisions, yet most planning frameworks assume complete information: participants are truthful and all decision-relevant information is exposed. Real interaction is often incomplete-information, as in negotiation, auctions, and strategic dialogue, where other participants' payoff-relevant attributes form a hidden type and public behavior may deliberately mislead. Our analysis shows that conventional ...
  </details>

- **2026-12-22** — Xiaoyu Zhai, Shuxiang Zhang, Zhuqing Wang — [SkyWard: Learning Visual Lookahead Risk When Local Geometry Fails in UAV-VLN](http://arxiv.org/abs/2612.36200v1)
  <details><summary>📄 Abstract</summary>
  Explicit local 3D geometry helps aerial vision-language models judge nearby obstacle clearance, yet training with reliable local cues can reduce the risk predictor's sensitivity to RGB when anticipating hazards farther ahead. We study this multimodal shortcut through controlled interventions on geometric and visual inputs and introduce SkyWard, a single-pass, multi-head policy for outdoor UAV Vision-Language Navigation (UAV-VLN). SkyWard predicts 20 m lookahead risk along future paths, uses visu...
  </details>

- **2026-12-22** — Hyunji Jung, Jinseok Chung, Namhoon Lee — [CoverPipe: A New Communication Protocol for Low-Bandwidth Pipeline Parallelism](http://arxiv.org/abs/2612.36109v1)
  <details><summary>📄 Abstract</summary>
  Pipeline parallelism partitions large models across multiple accelerators to overcome single-device memory limits, but inter-stage communication poses a severe bottleneck under bandwidth-constrained networks. While recent extreme compression techniques show promise in reducing communication volume, we uncover a fundamental structural limitation: they project representations into a static, data-oblivious subspace, which severely restricts representational capacity and starves orthogonal latent di...
  </details>

- **2026-12-22** — Kaikai Li, Bingbing Xu, Nuoyan Lyu et al. — [Social Deduction Games for LLM Social Skills Improvement](http://arxiv.org/abs/2612.36107v1)
  <details><summary>📄 Abstract</summary>
  Large language models are increasingly deployed as interactive agents, yet their social ability remains limited: they tend to be overly compliant and struggle with strategic interaction such as negotiation or balanced cooperation. Existing approaches rely on large-scale annotated data, reward modeling, or fixed-game reinforcement learning that generalizes poorly across social contexts. We propose a template-based framework that automatically generates programmable social environments for trainin...
  </details>

- **2026-12-21** — Süleyman Cengizci, B. Emek Abali — [Curvature- and stabilization-informed neural mesh adaptation for finite element formulations](http://arxiv.org/abs/2612.35860v1)
  <details><summary>📄 Abstract</summary>
  We propose a curvature- and stabilization-informed neural mesh-adaptation framework in which existing mesh vertices are relocated using a pretrained Universal Mesh Movement Network (UM2N). The adaptation indicators combine recovered solution curvature with shock-capturing activity for transport problems and stabilization-weighted momentum and incompressibility residuals for incompressible flows. The network is employed without retraining or fine-tuning, preserving mesh connectivity and the numbe...
  </details>

- **2026-12-21** — Akshith Garapati, Rajiv Ranjan, Dharmendra Saraswat et al. — [ARVA: Evaluating Geographic Robustness in Earth-Observation Foundation Models for Agricultural Deployment](http://arxiv.org/abs/2612.35743v1)
  <details><summary>📄 Abstract</summary>
  Earth-observation foundation models (EOFMs) are commonly evaluated with lightweight probes over frozen representations. Their geographic generalization is typically summarized by a single in-distribution to out-of-distribution (ID-OOD) gap, from a probe trained on source regions and tested on a held-out region. This gap depends on evaluation design and cannot tell deployers how to recover from a transfer failure. We introduce ARVA (Agricultural Robustness across Varied Areas), a protocol that sc...
  </details>

- **2026-12-21** — Janik Kramer, Rene Böttcher, Nele Burchartz et al. — [Green's function quantum impurity solvers for dynamical mean-field theory on neutral-atom arrays with realistic noise](http://arxiv.org/abs/2612.35649v1)
  <details><summary>📄 Abstract</summary>
  Quantum computers provide direct access to the real-time evolution of strongly correlated impurity models, allowing extraction of the Green's functions required by dynamical mean-field theory. On current quantum platforms, gate errors and finite sampling limit accuracy, raising the question of which Green's function solver is most robust. We compare two quantum impurity solvers: (i) Fourier transformation of the real-time Green's function and (ii) a subspace expansion using only overlaps between...
  </details>

- **2026-12-21** — David Simonne, Ewen Bellec, Vincent Favre-Nicolin et al. — [Language-model agents trained on expert analyses reconstruct coherent X-ray diffraction data](http://arxiv.org/abs/2612.35577v1)
  <details><summary>📄 Abstract</summary>
  Coherent X-ray diffraction imaging techniques map strain inside crystals with nanometer spatial resolution, but analyses rely on expert-guided non-convex phase retrieval procedures, where each dataset requires careful tuning of algorithm chains and candidate solutions. Here we show that training supplies judgement to language-model agents, reaching expert results via skills, robust procedures distilled from supervised analyses. Trained at the ESRF beamline ID01, an agent reconstructs complete co...
  </details>

- **2026-12-21** — Alam Noor, Mohamed Daoudi, Muhammad Ali Farooq — [Fairness-Auditable Lightweight Emotion GraphNet for Real-Time Affective Human-Robot Interaction](http://arxiv.org/abs/2612.34701v2)
  <details><summary>📄 Abstract</summary>
  FER models for affective human--robot interaction (HRI) are typically large, resolution-hungry, and demographically unaudited. We answer affirmatively with EmoGraphNet. Its building blocks are a landmark-graph GATv2 backbone, dataset bias metrics (ENS, SEI, Cramér's $V$, Ducher's $Z$), and group-balanced resampling, each build on prior work; our contribution is their \emph{integration} into one deployable system that closes the measure$\rightarrow$mitigate loop, and the experimental finding that...
  </details>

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


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 13 papers

- **2026-12-22** — Zheng Xia, Manyi Li, Zichen Zhong et al. — [Taming TRELLIS.2: Topology-Aware Online Post-Training for 3D Mesh Generation](http://arxiv.org/abs/2612.36843v1)
  <details><summary>📄 Abstract</summary>
  Directly generating 3D assets is essential for scalable 3D content creation. Recent latent flow-based 3D generative models, such as TRELLIS.2, achieve impressive generation quality and efficiency by employing expressive 3D representations that support arbitrary topology. This flexibility can introduce non-manifold structures when regular topology is desired. We propose TopoFT, a topology-aware fine-tuning method for online post-training of pretrained 3D generators that improves topological regul...
  </details>

- **2026-12-22** — Minju Park, Cristina Conati, Dongwook Yoon et al. — [Leveraging Dialogues for Contribution Attribution in Human-AI Co-Writing](http://arxiv.org/abs/2612.36315v1)
  <details><summary>📄 Abstract</summary>
  Chat-based large language model (LLM) assistants have transformed AI-assisted writing into a multi-turn human-AI co-writing process. With this shift, understanding how much each party contributed becomes important, especially in contexts where writers need to reflect on or account for their AI use. However, attributing these contributions is difficult because ideas and wording can be introduced, revised, and combined repeatedly across human and AI turns, making their origins hard to recover from...
  </details>

- **2026-12-21** — Bernardo Aceituno — [Formalizing the Babylonian Talmud: Two-Layer Kernel Verification and Multi-Pass Consensus Across an Entire Legal Corpus](http://arxiv.org/abs/2612.35870v1)
  <details><summary>📄 Abstract</summary>
  Verifying normative reasoning across large, contested legal corpora requires formal guarantees that unconstrained language models cannot provide on their own, yet manual formalization rarely scales beyond isolated statutes or individual cases. Can we formalize an entire historical legal corpus inside a proof-checker kernel without introducing ungrounded axioms or collapsing genuine interpretive disputes into a single reading? This paper studies whole-corpus legal formalization through a two-laye...
  </details>

- **2026-12-21** — Michael Glass, Shankar Subramanian, Gaetano Rossiello et al. — [Counterfactual Ground Truth for Credit Assignment in Agent Trajectories](http://arxiv.org/abs/2612.35807v1)
  <details><summary>📄 Abstract</summary>
  How can we tell whether a method that assigns credit to the individual steps of an agent trajectory is assigning it correctly? Credit assignment is central to reinforcement learning for LLM agents, yet the credit signals in use, from LLM judges to outcome-conditioned likelihood ratios, are validated only indirectly through downstream task success. We construct counterfactual ground truth for real tool-using agents: a recorded trajectory is replayed at the boundary between the agent harness and t...
  </details>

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


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 2 papers

- **2026-12-20** — Siddhartha Datta, Naman Goel, Reuben Binns et al. — [Proactive Machine Unlearning](http://arxiv.org/abs/2612.33032v1)
  <details><summary>📄 Abstract</summary>
  We introduce Proactive Unlearning, a framework for anticipatory unlearning in personalised language models. Unlike reactive approaches, our method integrates unlearning intent prediction into inference- and training-time pipelines. An auxiliary model flags interactions likely to require future exclusion. At inference-time, this enables selective context filtering and in-context forgetting. At training-time, we isolate high-risk data using LoRA adapters, allowing targeted removal without affectin...
  </details>

- **2026-12-20** — Yiwen Liang, Qiufeng Li, Shikai Wang et al. — [TrustRTL: Trustworthy RTL Code Generation Through Domain-Specific LLM Unlearning](http://arxiv.org/abs/2612.32734v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have shown great potential for accelerating digital hardware design through automated register-transfer-level (RTL) code generation. Yet, once an RTL-specialized LLM is fine-tuned, removing the influence of specific training records remains challenging: retraining is costly, while existing unlearning methods substantially degrade RTL generation quality because they suppress design-specific content and reusable hardware description language (HDL) structures alike. To ...
  </details>


### 📂 benchmark
*安全评测与基准 / Safety Benchmarks & Evaluation* — 1 papers

- **2026-12-21** — Pengteng Li, Ruxue Wen, Xijie Wang et al. — [SafeRobo: Real-World Data for Training Generalist Robots in Safe Manipulation](http://arxiv.org/abs/2612.35137v1)
  <details><summary>📄 Abstract</summary>
  Embodied foundation models are advancing rapidly, yet learning safe physical behavior remains constrained by the scarcity of large-scale real-world robot data that connect risk handling with task execution. We introduce SafeRobo, the first real-world safety dataset for robot manipulation. To establish a consistent basis for SafeRobo, we develop a manipulation safety framework that specifies the physical risks to address and the expected robot responses. SafeRobo comprises 500 hours of real-world...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 6 papers

- **2026-12-22** — Shogo Arisawa, Satoshi Tanaka — [Avoidance of appearance-related responses and reduced response diversity in silicon sampling: A comparison of three large language models with Japanese university students](http://arxiv.org/abs/2612.36546v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have been proposed as synthetic survey respondents (silicon sampling). However, their responses shift toward socially desirable answers and show reduced diversity. It is unclear whether prompt-based mitigation of social desirability bias works across models and languages, and whether it restores response diversity. In an anonymous survey, 246 Japanese university students selected the three most important factors that make a woman attractive to the opposite sex from 1...
  </details>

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


### 📂 other
*其他安全相关 / Other Security-Related* — 199 papers

- **2026-12-22** — Zhaoming Han, Linfang Guo, Fengchun Liu et al. — [Benchmark accuracy conceals visual and textual vulnerabilities in vision-language models for pathology](http://arxiv.org/abs/2612.36374v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models are increasingly considered for diagnostic support in pathology, but clinical use requires answers reliably grounded in image evidence, not merely correct responses. We therefore introduce a pathology benchmark that evaluates vision-language models across three dimensions: accuracy, visual resistance and textual resistance. Using six tasks comprising 9,600 original and perturbed evaluation instances, it distinguishes answer correctness from resistance to interference. Acro...
  </details>

- **2026-12-22** — Yusen Wu, Xiaotie Deng — [Controlled Mechanism Migration: Joint Intervention and Polyhedral Dynamic Control](http://arxiv.org/abs/2612.37179v1)
  <details><summary>📄 Abstract</summary>
  Replacing a deployed market mechanism takes a sequence of decisions while the old mechanism remains active. We study a platform that retires old-channel capacity and pays selected participants to move to a new market. Retirement lowers every waiting participant's value of staying and the payment needed to recruit a target; one paid move can then trigger unpaid moves. Since retirement persists, a migration threshold reached tomorrow may determine today's best action. We give an exact finite-horiz...
  </details>

- **2026-12-22** — Neha Naik, Narayan Vetrekar, Rajendra Gad et al. — [MuSFF: A Multispectral Feature Fusion Framework for Classification of Naturally and Artificially Ripened Neelam Mangoes](http://arxiv.org/abs/2612.37008v1)
  <details><summary>📄 Abstract</summary>
  The extensive use of artificial ripening agents has increased the need for precise, non-destructive methods for fruit quality and safety assessment. This study presents a multispectral imaging-based approach for distinguishing naturally and artificially ripened Neelam mangoes using images acquired at eight wavelengths between 530 and 1000~nm. A total of 64,000 multispectral sample images from two ripening categories constitute the newly introduced Spectral Neelam Mango (SpecNM) dataset. We propo...
  </details>

- **2026-12-22** — Shiyu Ni, Minghao Tang, Sunhao Dai et al. — [Looping Can Improve LLM Self-Assessment](http://arxiv.org/abs/2612.36998v1)
  <details><summary>📄 Abstract</summary>
  Accurate self-assessment is essential for trustworthy large language models (LLMs), yet the models tend to be overconfident. While the extra computation involved in explicit reasoning can benefit self-assessment, the generated reasoning content may also interfere with it. Looped LLMs offer a way to increase reasoning computation without generating more intermediate tokens. However, how such computation affects self-assessment remains largely unexplored. We systematically investigate self-assessm...
  </details>

- **2026-12-22** — Ahmed Sheikh, Hima Umayya, Ahmed El-Naggar et al. — [HikmaProf: Design and Evaluation of an Integrated Generative AI Framework for Automated Multimodal Educational Content Generation](http://arxiv.org/abs/2612.36904v1)
  <details><summary>📄 Abstract</summary>
  Transforming academic documents into classroom-ready materials remains a labor-intensive process that limits the scalability of personalized education. Existing AI-powered tools address isolated stages of this pipeline, slide design, narration, or assessment generation, but none integrate these capabilities into a single cohesive workflow. This paper presents HikmaProf, an end-to-end AI platform that automatically converts uploaded documents into structured slide presentations, narrated video le...
  </details>

- **2026-12-22** — Seungbeom Kim, Junwon Moon, Hoseong Ahn et al. — [RAPID: Relaxed Acceptance for KL-Bounded Speculative Decoding with Target-Trajectory Distillation in Text-to-Speech](http://arxiv.org/abs/2612.36890v1)
  <details><summary>📄 Abstract</summary>
  Speculative decoding (SD) accelerates autoregressive inference by verifying multiple tokens proposed by a lightweight draft model, but strict verification yields low acceptance rates in LLM-based text-to-speech (TTS), limiting the achievable speedup. Existing SD relaxation methods increase draft-token acceptance but may cause the output distribution to deviate substantially from the target distribution, degrading generation quality. We propose RAPID, which formulates relaxed SD as a KL-constrain...
  </details>

- **2026-12-22** — Roie Kazoom, George Leifman, Genady Beryozkin — [When Geographic Priors Become Bias: Causal Steering in Remote-Sensing VLMs](http://arxiv.org/abs/2612.36839v1)
  <details><summary>📄 Abstract</summary>
  Geographic context can be a useful prior in remote sensing, but it becomes problematic when it overrides fixed visual evidence. We study this transition from geographic prior to geographic bias in remote-sensing vision-language models (VLMs) using pixel-identical geographic counterfactuals, where only the stated location is changed while the visual input remains unchanged. This isolates geographic influence from genuine differences in landscape, infrastructure, or physical damage. Across socioec...
  </details>

- **2026-12-22** — Yueyi Chen, Xitong Chen, Yichen Xu et al. — [FineCtrl-TTS: Fine-Grained Evaluation and Control for Customer-Service Speech Synthesis](http://arxiv.org/abs/2612.36760v1)
  <details><summary>📄 Abstract</summary>
  Customer-service TTS requires natural, speaker-consistent speech, role-appropriate styles, controllable non-verbal events, and realistic dialogue delivery. However, conventional perceptual-quality and speaker-similarity metrics do not directly measure these behaviors. We present FineCtrl-TTS, a model-agnostic framework that combines utterance-level style and pace instructions with token-aligned non-verbal tags. We further construct FineCustomer, comprising 3,135 structured training pairs and 1,0...
  </details>

- **2026-12-22** — Paul Jünger, Matilde Fonseca, Neerav Karani et al. — [mcDINO: Revisiting the Need for Domain-Specific Pretraining in Scientific Imaging](http://arxiv.org/abs/2612.36713v1)
  <details><summary>📄 Abstract</summary>
  Scientific imaging increasingly relies on foundation models pretrained on domain-specific data. Yet such datasets are costly to assemble, and since channels vary in number and meaning even within a field, the resulting models do not always transfer across datasets. We revisit the question of whether domain-specific pretraining is necessary at all by adapting a single foundation model pretrained on natural images, which are far more abundant. Such models expect three color channels, and we find t...
  </details>

- **2026-12-22** — Shu Wei, Jiachen Lei, Jiahong Wu et al. — [Masked Generative Pretraining Improves Cross-Dataset Transfer in Pixel-Space Diffusion](http://arxiv.org/abs/2612.36664v1)
  <details><summary>📄 Abstract</summary>
  Pixel-space diffusion models have recently seen a revival in image generation, yet their training remains less efficient than that of their latent-space counterparts. Existing methods reduce this cost by equipping diffusion models with external representations from clean images. In contrast, representation consistency training, a new generative pretraining paradigm, stands out as it eliminates the need for any off-the-shelf semantic encoders. It proposes pretraining the diffusion model to simult...
  </details>

- **2026-12-22** — Wenzhuo Fan, Xintong Li, Yaoze Zhang et al. — [CoverKG: Coverage and Compactness Dual Rewards for Knowledge Graph Extraction](http://arxiv.org/abs/2612.36662v1)
  <details><summary>📄 Abstract</summary>
  Knowledge-graph-based retrieval-augmented generation relies on an LLM extractor to build a graph index, the quality of which directly governs retrieval effectiveness and storage efficiency. Yet existing methods supervise the extractor only through downstream QA accuracy. This sparse, end-to-end signal cannot diagnose whether failures arise from insufficient semantic coverage or from redundant extractions that introduce noise into retrieval.We introduce CoverKG, a framework that characterizes ind...
  </details>

- **2026-12-22** — Lufeng Xu, Bin-Bin Hu, Yuri Kapitanyuk et al. — [Learning Symbolic Control Barrier Functions for Efficient and Safe Navigation in Geometrically Irregular Environments](http://arxiv.org/abs/2612.36621v1)
  <details><summary>📄 Abstract</summary>
  Constructing compact control barrier functions (CBFs) that accurately capture irregular safe regions remains an important yet challenging problem in safe robot navigation. Although learning CBFs from demonstrations can preserve more navigable space than simple geometric approximations, dense datasets can increase training costs and complex learned models can complicate interpretation and implementation in robots with limited computational resources.   To address these challenges, this paper prop...
  </details>

- **2026-12-22** — Qize Yu, Yue Chen, Hongming Chen et al. — [Skydive-Neo: An Open-Source Native Full-Duplex Voice Computer-Use Agent](http://arxiv.org/abs/2612.36607v1)
  <details><summary>📄 Abstract</summary>
  Full-duplex interaction matters. It lets a computer-use agent (CUA) listen, perceive a live graphical user interface (GUI), and act without turn-locked waiting. OpenAI's recent release of Skydive demonstrated a major leap in desktop agency by uniting native voice interaction, live mid-task voice steering, and near-instantaneous action responsiveness, yet it remains closed-source while open efforts only wrap off-the-shelf models. Training an open-source native full-duplex voice CUA is hard becaus...
  </details>

- **2026-12-22** — Veronica Sanz — [The emergence of curiosity: a dynamical consequence of learning](http://arxiv.org/abs/2612.36587v1)
  <details><summary>📄 Abstract</summary>
  Can a preference for knowledge emerge in an agent trained only to maximise external reward? We study a synthetic environment in which an agent can purchase measurements of exactly known instrumental value. Although no reward is given for knowledge, the agent learns to pay a premium for accurate measurements that cannot help it perform its task. The preference develops as the agent learns to value useful information, and its accumulated magnitude grows with the fraction of useful offers. A gradie...
  </details>

- **2026-12-22** — Yun Hong, Yan Zhou, Yang Feng — [CueDuet: Distilling What to Say and How to Speak for Paralinguistic-Aware Spoken Dialogue](http://arxiv.org/abs/2612.36528v1)
  <details><summary>📄 Abstract</summary>
  Speech language models have made substantial progress in spoken interaction, yet adapting response content and vocal delivery to paralinguistic cues remains challenging. Teacher-guided adaptation can transfer cue-informed dialogue behavior, but its supervision mixes general response capabilities with the local adjustments needed for paralinguistic cues. Moreover, appropriate wording alone does not ensure that the generated speech conveys a suitable vocal style. We propose CueDuet, a dual-stream ...
  </details>

- **2026-12-22** — Xianheng Wang — [Behavior-Aligned Causal Transformer for Real-Time Neural Population Decoding](http://arxiv.org/abs/2612.36515v1)
  <details><summary>📄 Abstract</summary>
  Behavior-aligned latent dynamical models have demonstrated promising performance and interpretability in neural population decoding. However, their commonly used recurrent architectures may limit the modeling of long-range temporal dependencies. Although recent Transformer-based models facilitate temporal modeling through self-attention, they generally lack explicit preparatory initial-state encoding. In this paper, we introduce the Behavior-Aligned Causal Transformer (BACT), which integrates a ...
  </details>

- **2026-12-22** — Hyejung Hwang, Jaeyoung Sim, Yuhsing Li et al. — [SAGER: Fine-Grained and Dynamic GPU Scheduling for SLM-Agent Serving](http://arxiv.org/abs/2612.36498v1)
  <details><summary>📄 Abstract</summary>
  Small Language Model (SLM) agents execute complex tasks through sequences of language-model invocations whose computational requirements evolve throughout execution. As agent sessions progress from lightweight planning to long-context reasoning, GPU demand shifts accordingly, making static resource allocation increasingly inefficient. Existing serving systems are unable to respond to these runtime changes, resulting in resource imbalance, excessive waiting time, and degraded responsiveness. In t...
  </details>

- **2026-12-22** — Xinyu Wang, Bingli Zhang, Can Xu et al. — [DARS: Risk-Calibrated Trajectory Switching for Frozen Scorers in End-to-End Autonomous Driving](http://arxiv.org/abs/2612.36469v1)
  <details><summary>📄 Abstract</summary>
  Generation-and-scoring planners execute the best-scored of thousands of candidate trajectories, and their scorers are rarely retrained once released, because retraining needs labels for every candidate. On the NAVSIM benchmark, however, the trajectories chosen by two leading released scorers fall 10.5 points below the best candidate in their own pool on a 100-point driving score. This paper proposes dual-scorer abstaining risk-calibrated switching (DARS), which raises the score of the trajectory...
  </details>

- **2026-12-22** — Gonca Ayı k, Hayrullah Ayı k, Ilinka Dimitrova et al. — [Isolated subsemigroups of orientation-preserving and order-decreasing transformation semigroups](http://arxiv.org/abs/2612.36459v1)
  <details><summary>📄 Abstract</summary>
  The aim of this study is to classify all (completely) isolated, and all convex subsemigroups of $\mathcal{OPD}_{n}$, the semigroup of all orientation-preserving and order-decreasing transformations on the finite chain $X_{n}=\{1<\cdots <n\}$. Moreover, the ranks of some completely isolated and all convex subsemigroups of $\mathcal{OPD}_{n}$ are determined.
  </details>

- **2026-12-22** — Gonca Ayı k, Hayrullah Ayı k, Ilinka Dimitrova et al. — [Isolated and convex subsemigroups of Schröder monoid](http://arxiv.org/abs/2612.36437v1)
  <details><summary>📄 Abstract</summary>
  The present paper is devoted to the (completely) isolated subsemigroups and the convex subsemigroups of the Schröder monoid $\mathcal{PC}_{n}$ on $X_{n}=\{ 1,\ldots ,n\}$. We show that the subsemigroup $\mathcal{PC}_{n,Y}$, $Y\subseteq X_{n}$, consisting entirely of the partial transformations in $\mathcal{PC}_{n}$ with fix set $Y$, is isolated. We calculate the cardinality and the rank of $\mathcal{PC}_{n,Y}$. Furthermore, we present two additional classes of isolated subsemigroups of $\mathcal...
  </details>

- **2026-12-22** — Zhangcong She, Teng Long, Jie Wang et al. — [Grasp2Use: Human-Guided Grasp Scoring for Reinforcement Learning in Functional Tool Manipulation](http://arxiv.org/abs/2612.36388v1)
  <details><summary>📄 Abstract</summary>
  Dexterous tool grasping is purpose-dependent, as the same tool requires different grasps for different tasks and a geometrically valid grasp may still block functional use or become unstable under disturbance. However, reinforcement learning policies for dexterous hands lack functional-use supervision and often fail to learn task-appropriate grasps. Humans instead rely on a demonstrator's grasp to learn new tool use. Inspired by this, we introduce Grasp2Use, which couples a human-guided grasp sc...
  </details>

- **2026-12-22** — Yibo Zhai, Shenao Wang, Junjun Si et al. — [From Design Choices to Engineering Risks: A Large-Scale Empirical Study of Best Practices and Code Smells in Developer-Facing Open-Source Agent Frameworks](http://arxiv.org/abs/2612.36371v1)
  <details><summary>📄 Abstract</summary>
  The rapid development of Large Language Models (LLMs) has accelerated the adoption of LLM agents in software engineering, data analysis, information retrieval, and autonomous tasks. Popular open-source frameworks such as LangChain have become important development kits for building LLM agents. However, existing research has mainly examined LLM agents from the perspectives of safety, security, and performance, leaving limited empirical evidence on how the underlying frameworks shape agent constru...
  </details>

- **2026-12-22** — Fernando Marmolejo-Ramos, Sergio Rojas-Galeano, Julian Tejada — [Use, but Verify: The Promise and Limits of AI in Psychological Research](http://arxiv.org/abs/2612.36309v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are entering every stage of psychological research, but the evidence for what they do reliably is uneven. This narrative review examines four uses: sharpening construct definitions and supporting evidence synthesis; assisting data modelling, including work with sensitive data; reviewing one's own work and that of peers; and conducting research with varying degrees of autonomy. Independent evaluations show that LLM-based literature search agents extract data at close ...
  </details>

- **2026-12-22** — Lixin Wu, Yunfei Liu, Qiao Cheng et al. — [Confucius4-T3PO: simulTaneous Translation via pareTo Policy Optimization](http://arxiv.org/abs/2612.36232v1)
  <details><summary>📄 Abstract</summary>
  Simultaneous machine translation (SiMT) must balance translation quality against latency through irrevocable READ/WRITE decisions at every step. Adapting a large language model to this setting requires both suitable streaming supervision and effective optimization of conflicting objectives. We present Confucius4-T3PO, a text-to-text SiMT model trained through a two-stage pipeline. First, Sentence-wise Iterative Beam Search Segmentation (SIBS) constructs segment-aligned data using the target mode...
  </details>

- **2026-12-22** — Arnau Marin-Llobet, Thomas Fel, Michael J. Tarr et al. — [On the Geometry of Hierarchy: An Empirical Study in Vision and Language Transformers](http://arxiv.org/abs/2612.36231v1)
  <details><summary>📄 Abstract</summary>
  Does hierarchy in the data become hierarchy in the representation, and if so, in what geometric form? The taxonomies that label vision and language datasets are often hierarchical, but a network trained on them is never told that a beagle is a dog, an animal, or a living thing; so whether a model's representations carry the taxonomic tree, and in what shape, must be tested empirically. We define two measurements: whether a child concept's subspace is contained in its parent's, and whether the pa...
  </details>

- **2026-12-22** — Maoliang Li, Zimo Guo, Jiayu Chen et al. — [Efficient On-Device Vector Retrieval with Matryoshka Adaptive Dimension](http://arxiv.org/abs/2612.36185v1)
  <details><summary>📄 Abstract</summary>
  Personal on-device agents continuously accumulate embeddings that outgrow mobile DRAM, forcing approximate nearest neighbor search (ANNS) onto flash storage. Storage I/O dominates latency and exposes a fundamental tension between online adaptivity and flash efficiency: prior systems either lock reads to full vectors and static budgets, or use fine-grained pruning that fails to yield flash speedups. We observe that Matryoshka Representation Learning bridges this gap through progressive nested lev...
  </details>

- **2026-12-22** — Xiang Zhang, Chunning Hou — [From Rules to Concepts and Back: Learning Relational Abstractions for Multi-Hop Reasoning](http://arxiv.org/abs/2612.36184v1)
  <details><summary>📄 Abstract</summary>
  Multi-hop reasoners often fail on unseen relation combinations, even when learned rules share a pattern. We introduce CBM-Cortex, a concept bottleneck model (CBM) that learns concepts from induced rules and uses them to reshape the rule system itself. A frozen language model extracts facts and a symbolic learner induces recursive rules from short-chain supervision. Relations that repeatedly play the same role across rules give rise to shared concepts without direct concept supervision. We prove ...
  </details>

- **2026-12-22** — Zhengrong Ling, Jinzhao Yang, Tsz Ki Gao et al. — [Physical intelligence through interaction and unified belief-grounded reasoning](http://arxiv.org/abs/2612.37187v1)
  <details><summary>📄 Abstract</summary>
  Humans can manipulate unfamiliar objects and materials despite incomplete knowledge of their physical properties. For artificial agents, achieving such flexibility remains challenging because the physics governing their behavior is often hidden, changing and different across systems. How can an agent learn enough about the physical world to act effectively beyond familiar conditions? Here we introduce a unified belief-grounded reasoning framework that uses the observed consequences of actions to...
  </details>

- **2026-12-22** — Tongyu Wei, Siyuan Zhang, Xuetao Xing et al. — [Linker-IRIS: Imagined References for Interaction Synthesis](http://arxiv.org/abs/2612.37123v1)
  <details><summary>📄 Abstract</summary>
  Training System1 for dexterous manipulation requires substantial robot interaction data, and generalization to unfamiliar tasks remains challenging. However, removing System1 would place this burden directly on the foundation model: the high-dimensional gesture space of a dexterous hand remains challenging to control reliably by mapping language and pixels directly to finger motion. We introduce Linker-IRIS, an embodiment-pluggable two-layer architecture that supports dexterous hands and paralle...
  </details>

- **2026-12-22** — Tianqi Zhu, Jiangtong Wang, Cong Li et al. — [VSAP: Visual Servoing as Policies -- Agentic Design for Real-Time Manipulation](http://arxiv.org/abs/2612.36946v1)
  <details><summary>📄 Abstract</summary>
  Deployed manipulation policies and robot-use agents struggle to react to runtime disturbances. Large policies execute open-loop action chunks between slow inferences, and reasoning agents think far too slowly for a feedback loop. Classical controllers close feedback loops in milliseconds once they have suitable visual targets and constraints. An agent can supply these offline and turn complex manipulation tasks into visual servoing problems instead of acting in the loop itself. We propose Visual...
  </details>

- **2026-12-22** — Yihang Zhang, Shuai Yang, Boyun Zhang et al. — [HingeTrace: Learning Transferable 3D Motion Guidance for Articulated Object Manipulation](http://arxiv.org/abs/2612.36514v1)
  <details><summary>📄 Abstract</summary>
  Intermediate representations offer a way to transfer the visual-semantic knowledge of pretrained vision-language models (VLMs) to robot manipulation by connecting task understanding with execution. We introduce HingeTrace, a hierarchical framework for articulated object manipulation that uses 3D part-keypoint trajectories as motion guidance. Focusing on hinged objects, the high-level predictor combines RGB observations, language instructions, initial keypoints, and point-cloud geometry to predic...
  </details>

- **2026-12-22** — Zhe Liu, Huanbo Jin, Mingjian Luo et al. — [TempoPlan: Programmatic Task Planning with Online Scene Adaptation for Laboratory Robotics](http://arxiv.org/abs/2612.36513v1)
  <details><summary>📄 Abstract</summary>
  Robotic manipulation in biomedical laboratories must accommodate changes in object and equipment layouts while completing tasks within platform-defined deadlines. Demonstration-trained policies often require task-specific trajectories and fine-tuning to extend task coverage. Coding agents offer an alternative by composing reusable robot modules into executable programs, but iterative program synthesis and repeated test-time reasoning can incur substantial inference costs. We present TempoPlan, a...
  </details>

- **2026-12-22** — Bo Ni, Ngoc N. Tran, Ryan A. Rossi et al. — [What Do Linear Deception Probes Actually~Detect?](http://arxiv.org/abs/2612.36358v1)
  <details><summary>📄 Abstract</summary>
  Linear probes trained on language-model activations can detect strategic deception across diverse settings, yet their performance varies substantially across tasks and layers, raising a fundamental question: \emph{what do linear deception probes actually detect?} We show that a widely used representation-engineering construction primarily captures an instruction-induced persona state. Its training pairs contrast honest and deceptive instructions while holding the assistant's continuation fixed a...
  </details>

- **2026-12-22** — Haoming Li, Yezhou Yang, Taha Shaheen et al. — [4DTac: Imagining Touch from Visual Geometry for Contact-Rich Manipulation](http://arxiv.org/abs/2612.36281v1)
  <details><summary>📄 Abstract</summary>
  Tactile sensing is critical for contact-rich manipulation, yet tactile sensors remain costly, fragile, and absent from most robot datasets. We present 4DTac, which lets robot policies perceive and predict contact without tactile hardware by treating touch as 3D geometry. 4DTac introduces three components. (i) A geometry-driven procedure that synthesizes pseudo-tactile signals from object geometry and pose. (ii) A lightweight 3D-aware renderer that infers these signals from camera-derived scene g...
  </details>

- **2026-12-22** — Dongping Liu, Wei Xiong, Chao Hua et al. — [LongRua-Mech: Agency Above, Accountability Below for Compositional Robot-Use Agents](http://arxiv.org/abs/2612.36158v1)
  <details><summary>📄 Abstract</summary>
  We present LongRua-Mech, a training-free, contract-governed robot-use agent runtime built on an explicit architectural separation: policy agency above, deterministic physical accountability below. Unconstrained code-as-policy agents can transport after an empty grasp, act on stale viewpoints, or place slow model turns inside contact loops, whereas mandatory templates restrict multi-axis manipulation. Backed by frozen SAM 3 perception, LongRua-Mech's layered runtime (L0--L5) pairs episode-local P...
  </details>

- **2026-12-22** — Haizhou Zhao, Dian Yu, Ludovic Righetti et al. — [EnJade: Simulating Coupled Multi-Joint and Deformable Contact Dynamics](http://arxiv.org/abs/2612.36140v1)
  <details><summary>📄 Abstract</summary>
  Physics simulation underpins reinforcement learning and agentic robotics. Training and evaluating manipulation policies requires plausible contact with deformable objects at a limited cost per step. Global truncation can require successive updates to resolve multiple impacts, while local truncation can suppress feasible motion between neighboring bodies. We propose EnJade, a robotics-oriented simulator that retains the motion predicted by implicit dynamics and jointly selects admissible rigid an...
  </details>

- **2026-12-22** — Chenyuan Zhang, Haochong Luo, Guang Hu et al. — [Neuro-Symbolic LLM Agents for Social Deduction Games: Belief Tracking under Deception](http://arxiv.org/abs/2612.36094v1)
  <details><summary>📄 Abstract</summary>
  Social deduction games demand reasoning and decision-making under uncertainty and deception. Existing LLM-based and neuro-symbolic agents track beliefs over hidden roles, but they select actions by prompting, heuristics, or policies trained for a single game rather than by planning over their beliefs. We formulate these games as Partially Observable Stochastic Games. Taking the perspective of a single controlled agent with opponent models of the others, we reduce the problem to a POMDP over the ...
  </details>

- **2026-12-22** — Qiang Zhou, Han-Yi Lin, Jianing Deng et al. — [CausalCache: Aligning Computation with Action in Diffusion Policies](http://arxiv.org/abs/2612.36088v1)
  <details><summary>📄 Abstract</summary>
  Accelerating diffusion robot policies requires identifying computation that can be reused without compromising control. Feature similarity offers a convenient signal, but overlooks how approximation errors are transformed before they reach the robot: the remaining denoising network can absorb or amplify a local perturbation, while robot kinematics can turn similar joint-command errors into different end-effector displacements and rotations. We therefore view cache allocation as preserving task-s...
  </details>

- **2026-12-22** — Maxim Pugachev, Kristina Popova, Ilya Karsakov et al. — [Hybrid AI Platform for Automated Grading of Handwritten Mathematical Solutions](http://arxiv.org/abs/2612.37190v1)
  <details><summary>📄 Abstract</summary>
  Automated grading of handwritten mathematical solutions remains a challenging task due to the complexity of recognizing and evaluating unstructured responses. This paper presents the development and validation of a hybrid AI platform that integrates image preprocessing, LLM-based criteria generation, and an AI grader capable of assigning partial scores without using reference solutions. Experimental evaluation on 192 solution-expert score pairs from 60 applicants demonstrates substantial agreeme...
  </details>

- **2026-12-22** — Jennifer Hsia, Zachary C. Lipton, Aarti Singh — [When the Rule Is Clear but the Case Isn't: How User Claims Shape LLM Advice](http://arxiv.org/abs/2612.37107v1)
  <details><summary>📄 Abstract</summary>
  Giving advice based on a policy or regulation requires more than correctly interpreting the rule: the advice must also apply to the user's circumstances. Whether a rule applies to someone can depend on a single fact about them, and when a user leaves that fact out, language-model assistants usually say that the answer depends on it. We ask what happens when the user still leaves the fact out but claims that the rule applies to them, for example by saying that they are eligible. Using 63 scenario...
  </details>

- **2026-12-22** — Zhong-Xia Shang, Daniel Stilck França — [Decoded Quantum Interferometry Is the Dual of Encoded Hamiltonian Simulation](http://arxiv.org/abs/2612.37077v1)
  <details><summary>📄 Abstract</summary>
  Decoded quantum interferometry (DQI) is a recent breakthrough in quantum algorithms for structured optimization problems with potential superpolynomial speedup over known classical counterparts. Homomorphic polynomial transduction (HPT) generalizes DQI and explains it as a transduction from a source Hamiltonian $H_A$ to a target Hamiltonian $H_B$, related by a $*$-homomorphism: the Choi state of a polynomial $p(H_A)$ is transformed into that of $p(H_B)$. We show that this static problem is the d...
  </details>

- **2026-12-22** — Paul-Peter Arslan — [One Label to Identify, Not to Supervise: Escaping Majority Lock-in in Label-Free Self-Improvement](http://arxiv.org/abs/2612.37014v1)
  <details><summary>📄 Abstract</summary>
  Label-free self-improvement rewards a language model for agreeing with itself. This breaks down on systematic errors: when the model counts both ends of every date interval, its majority answer is the error, and the reward reinforces it. We show that no reward computed from the model alone can correct such errors in general, and that a label can, if it is spent to identify rather than to supervise. Diagnose-Then-Repair (DTR) uses a label to identify which candidate procedure is correct, includin...
  </details>

- **2026-12-22** — Jihun Kim, Dong Hyun Kim, Youngmin Kim et al. — [Ossa: A compact vision-language model trained on 2.36 million question-answer pairs for musculoskeletal radiograph interpretation](http://arxiv.org/abs/2612.36975v1)
  <details><summary>📄 Abstract</summary>
  Most artificial intelligence systems for musculoskeletal radiographs address one region and one finding, and the field lacks the large image-report and question-answer collections that underpin chest radiograph vision-language models (VLMs). Here we show that a compact VLM fine-tuned on curated multisource data can interpret musculoskeletal radiographs across body regions and tasks. We converted hospital reports, public labels, literature figures and CT projections into 2.36 million question-ans...
  </details>

- **2026-12-22** — Yaqiao Li — [EFX exists for four agents along a cycle or at most ten goods](http://arxiv.org/abs/2612.36871v1)
  <details><summary>📄 Abstract</summary>
  Whether an EFX allocation always exists for four additive agents dividing indivisible goods is a major open problem in fair division. We prove two existence results for complete allocations. First, if the four agents sit around a round table and EFX is required only between neighbors, we prove an EFX allocation always exists. In fact, our result is stronger. Second, we give a partially computer-assisted proof that an EFX allocation exists when there are at most ten goods.
  </details>

- **2026-12-22** — Mina Khadem, Sina Beyraghi, Giovanni Geraci — [TempoWiMAE: Self-Supervised Spatiotemporal Representation Learning for Wireless Channels](http://arxiv.org/abs/2612.36836v1)
  <details><summary>📄 Abstract</summary>
  We present TempoWiMAE, a self-supervised foundation model for dynamic channel state information (CSI), designed to capture the temporal evolution and spatial structure of wireless channels through bias-factored space-time attention, geometry-aware tubelet tokenization, and channel dynamics-aware pretraining. The proposed attention bias alternates temporal and spatial-frequency attention across Transformer layers, enabling a controlled comparison with joint attention under identical parameterizat...
  </details>

- **2026-12-22** — Félix Rosseeuw, Adil Bahaj, Mounir Ghogho — [CLARA: Clarification-Driven Measurement of Input Ambiguity in LLMs](http://arxiv.org/abs/2612.36830v1)
  <details><summary>📄 Abstract</summary>
  Instead of relying on traditional answer variability across query reformulations, we evaluate natural language ambiguity in large language models directly through model-generated clarifications. We hypothesize that vague inputs induce greater uncertainty, manifesting as increased semantic diversity in the clarifying questions an LLM produces. By applying simple semantic similarity metrics to these clarifications without requiring downstream answers, we identified a consistent, model-dependent re...
  </details>

- **2026-12-22** — Yunhang Yao, Shijie Ren, Haoyang Zhou et al. — [Measuring and Improving Sparse Autoencoder Monosemanticity](http://arxiv.org/abs/2612.36745v1)
  <details><summary>📄 Abstract</summary>
  Sparse autoencoders (SAEs) have recently attracted substantial attention in the field of mechanistic interpretability as a promising tool for interpreting the internal representations of large language models (LLMs), due to their ability to decompose dense LLM activations into more monosemantic and interpretable features. However, the training objectives of most existing SAEs primarily focus on reconstruction fidelity and sparsity, without explicitly encouraging semantic disentanglement. As a re...
  </details>

- **2026-12-22** — Romain Robbes, Théo Matricon, Thomas Degueule et al. — [Detecting Secret Agents](http://arxiv.org/abs/2612.36715v1)
  <details><summary>📄 Abstract</summary>
  In late 2025, coding agents evolved from experimental tools to mainstream practice, enabling autonomous tasks like bug fixes, feature development, and codebase ports. Their adoption, estimated at 32 to 38% in GitHub projects by mid-2026, marks a paradigm shift in software engineering. However, their activity is often partially observable, with some agents ("secret agents") leaving no explicit traces, complicating Mining Software Repositories (MSR) studies and project policy enforcement. This wor...
  </details>

- **2026-12-22** — Yair Neuman — [How Quiet is an Ant Pissing on Cotton? Metaphor, Creativity and Semantic Emergence in J-Space](http://arxiv.org/abs/2612.36712v1)
  <details><summary>📄 Abstract</summary>
  The idea of metaphor as mapping has been challenged by emergentist theories, proposing that metaphors creatively generate meaning rather than map pre-established attributes from a source domain. This paper introduces J-space, a recently identified latent workspace in large language models, as a novel platform for studying this emergence. Limited to an in-depth analysis of a few literary metaphors, I analyze the concepts activated by a metaphor's source and target domains, alone and in combinatio...
  </details>

- **2026-12-22** — Sebastian Lubos, Alexander Felfernig, Thi Ngoc Trang Tran et al. — [ProCon: Visualizing Argument-Based Group Preferences for Decision Support](http://arxiv.org/abs/2612.36672v1)
  <details><summary>📄 Abstract</summary>
  Group decisions in public and organizational settings often rely on input from multiple stakeholders, who express support or opposition to a suggested solution by articulating reasons, concerns, and evidence in free text. These stakeholders form a group whose preferences must be understood and addressed by decision-makers. While traditional preference aggregation methods combine votes into collective outcomes, they offer limited support for understanding detailed preference structures prior to d...
  </details>

- **2026-12-22** — Shihui Zang, Adrian E. Bayer, Moritz Münchmeyer — [MadEvolve: LLM-Optimized BAO Reconstruction and Cosmological Constraints from DESI DR1](http://arxiv.org/abs/2612.36655v1)
  <details><summary>📄 Abstract</summary>
  We apply \emph{MadEvolve}, an evolutionary algorithm-search framework based on large language models (LLMs), to baryon acoustic oscillation (BAO) reconstruction. Starting from standard BAO reconstruction, the search explores physically motivated modifications and discovers an algorithm, TWIST, that outperforms the human-designed baseline. TWIST replaces Gaussian smoothing with a Wiener-like filter, regularizes the selection function, adds a second-order tidal term, and solves for the displacemen...
  </details>

- **2026-12-22** — Xinchi Wei, Yinghan Shen, Huawei Shen — [Knowing How to Profile: Difficulty-Adaptive Inference for Reliable User Profiling](http://arxiv.org/abs/2612.36552v1)
  <details><summary>📄 Abstract</summary>
  User-profile inference derives multiple user attributes from historical interactions for personalized applications. These interactions provide evidence for inference that can be explicit, distributed across messages, internally conflicting, or insufficient, making inference difficulty user and attribute specific. Although large language models improve profile inference, they can still produce plausible but unsupported conclusions when evidence is weak. Confidence calibration and rejection of low...
  </details>

- **2026-12-22** — Hamud Ahmed, Ayhan Dil — [Series transformations with $r$-Stirling and $r$-Lah numbers](http://arxiv.org/abs/2612.36418v1)
  <details><summary>📄 Abstract</summary>
  We give two-parameter forms of both $r$-Stirling transforms and the $r$-Lah transform using exponential generating functions. The unsigned first-kind transform carries each second-kind $r$-Stirling column to the corresponding $r$-Lah column.   The inversion formulas relate derivatives of monomials to hyperharmonic numbers of complex order and to generalized Laguerre polynomials. For negative integer orders, we interpret two alternating sums by counting $r$-partitions with a singleton last block ...
  </details>

- **2026-12-22** — Xue-Jiao Cheng, Xiu-Bin Wang — [Exact physical spectra of breathers and rogue waves in a reverse-space nonlocal nonlinear Schrodinger equation](http://arxiv.org/abs/2612.36370v1)
  <details><summary>📄 Abstract</summary>
  We investigate modulational instability (MI) and the physical spectra of breathers and rogue waves in a reverse-space nonlocal nonlinear Schrödinger equation. We derive the MI regions for both nonlinear signs and specialize the algebraic relation between the Lax root differences and the MI dispersion relation to the reverse-space reduction. For the focusing case, a reduction-compatible Darboux transformation and residue calculus give the exact discrete spectra of Akhmediev breathers (ABs) and co...
  </details>

- **2026-12-22** — Junnan Nie, Linbo Zhai, Zitian Fan et al. — [Same Rankings, Different Learning Outcomes: Evaluating Visual Rewards for Robot Learning](http://arxiv.org/abs/2612.36350v1)
  <details><summary>📄 Abstract</summary>
  Visual reward and value models aim to support policy learning, yet their quality is often assessed through offline temporal correlation and trajectory-quality ranking. Strong performance on these metrics has been interpreted as evidence that their predictions provide useful rewards for learning. We test this interpretation through reinforcement learning experiments in simulation and on real robots. High offline scores do not consistently translate into learning gains, and adding highly scored re...
  </details>

- **2026-12-22** — Jung Han Shin, Sang Ah Lee, Soyeon Jun — [SPARK: From foundation-model representations to controllable feedback for creative ideation](http://arxiv.org/abs/2612.36348v1)
  <details><summary>📄 Abstract</summary>
  Language models can evaluate open-ended human ideas, but interpreting the internal features behind those evaluations and turning them into controllable feedback remains an open challenge. We introduce SPARK (Sparse-autoencoder Probing for Actionable Representation Keys), a framework that converts a frozen foundation-model readout into a cue selector adapted to a user's prior ideas without fine-tuning. SPARK scores ongoing ideas from dense representations and projects readout weights onto frozen ...
  </details>

- **2026-12-22** — Yuxuan Ma, Qianyuan Zou, Zezheng Guan et al. — [REDDI: Exploring the Everyday Uses and Roles of a Conversational Agent in Residential Care](http://arxiv.org/abs/2612.36299v1)
  <details><summary>📄 Abstract</summary>
  Conversational agents offer opportunities for companionship in residential care, yet how residents incorporate them into daily life and negotiate their roles remains underexplored. We present REDDI, a conversational AI speaker adapted through workshops with nine professional caregivers and deployed with 27 residents for two weeks. Drawing on 683 interaction sessions totaling 7,524.4 minutes, field observations, and 54 interviews, we examined everyday use and residents' interpretations of the age...
  </details>

- **2026-12-22** — Benjamin Wong, Lihu Chen, Francesca Toni — [Confidence Has Parts: The Circuit Components Behind Verbalised Confidence in LLMs](http://arxiv.org/abs/2612.36174v1)
  <details><summary>📄 Abstract</summary>
  LLMs can express uncertainty in their responses, but these verbalised confidences (VCs) tend to be overconfident. It remains unclear how LLMs compute confidence scores. Recent work interprets the mechanism of VC through cached retrieval, i.e., a confidence direction appears in the residual stream after the answer and is later read out at the confidence token. We refine this account at the fine-grained level of circuit components. Across two models and two datasets, we identify three specialised ...
  </details>

- **2026-12-22** — Osamu Fujino, Hiroshi Sato — [Projectivization of complete toric threefolds and flip graphs of tetrahedralizations](http://arxiv.org/abs/2612.36123v1)
  <details><summary>📄 Abstract</summary>
  We prove the Fujino-Sato conjecture in dimension three. In fact, any two complete $\mathbb{Q}$-factorial toric threefolds that are torically isomorphic in codimension one are connected by flips, flops, and anti-flips. Even for smooth complete toric threefolds, the minimum number of such transformations needed for projectivization can be any positive integer. In our examples, this minimum is attained by a sequence of flops through smooth threefolds. We also give a toric interpretation of the conn...
  </details>

- **2026-12-22** — Benyu Zhang, Jianpeng Cheng, Qiang Zhang et al. — [Do Neurons Stay Clean When a Language Model Becomes a Retriever?](http://arxiv.org/abs/2612.36120v1)
  <details><summary>📄 Abstract</summary>
  Search and recommendation systems increasingly build retrievers from large language models, often as encoders that turn a request or item into one vector. If such a retriever could be understood by reading its neurons, one could check why an item was retrieved. \citet{cammarata2026clean} had a model explain neurons in Qwen3-32B, and 89.6\% of explanations passed a test: a tester, seeing only an explanation, generates examples that should activate the neuron and near misses that should not, and, ...
  </details>

- **2026-12-22** — Anpu Li, Wenlan Wei, Wenhe Li — [Does Reinforcement-Learned Reasoning Make LLM Rerankers Generalise? A Reproducibility Study of Rank-R1](http://arxiv.org/abs/2612.36112v1)
  <details><summary>📄 Abstract</summary>
  Rank-R1 trains Setwise LLM rerankers with Group Relative Policy Optimization (GRPO) so that they reason before selecting the most relevant document. Its authors report that GRPO training matches supervised fine-tuning (SFT) in-domain with a fraction of the training data, and that it generalises better to reasoning-intensive retrieval, with a 14B model surpassing a GPT-4-based listwise reranker on BRIGHT. We replicate these experiments with the released code and checkpoints on a single 24 GB cons...
  </details>

- **2026-12-22** — Ding Zhang, Khai-Nguyen Nguyen, Yuyang Cheng et al. — [Mitigating Memorized Prior via Knowledge Retrieval Suppression in Vision-Language Models](http://arxiv.org/abs/2612.36063v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) are built on large language models (LLMs) and inherit their knowledge of the world. However, this memorized knowledge often overrides what the image shows: given a peacock with three legs, VLMs still answer two. Existing mitigation methods treat this as a vision problem, modifying the visual input or the attention to visual tokens. Yet, they barely reduce such errors. In this work, we show that VLMs can learn to follow the image from text alone, without seeing a sin...
  </details>

- **2026-12-21** — Huiwen Yang, Yu Zhou, Luciano Baresi et al. — [Interaction-Aware Diffusion for Safety-Critical Scenario Generation via Latent World Models](http://arxiv.org/abs/2612.36025v1)
  <details><summary>📄 Abstract</summary>
  Effective simulation-based testing of autonomous driving systems (ADSs) requires realistic and safety-critical scenarios in which surrounding vehicles interact with the ego vehicle to expose unsafe decisions. However, search-based methods rely on costly simulation runs to observe such interactions, whereas learning-based methods are either constrained by predefined behavior templates or primarily guided by adversarial objectives that overlook the resulting interactions. In this paper, we present...
  </details>

- **2026-12-21** — Ning Liu — [Equilibrium of Thoughts: Reasoning as Iterative Stabilization Under Adversarial Probing](http://arxiv.org/abs/2612.35826v1)
  <details><summary>📄 Abstract</summary>
  Reasoning frameworks from Chain-of-Thought to Tree-of-Thoughts are constructive: they build an answer step by step, so a single early error cascades and is rarely caught. We propose Equilibrium of Thoughts (EoT), which reframes reasoning as stabilization under adversarial probing: generate an answer, attack it for the single strongest objection, revise if the attack lands, and repeat until the critic concedes. The accepted answer is the reasoning equilibrium, motivated by fixed-point, argumentat...
  </details>

- **2026-12-21** — Timothy Wong — [Artificial Intelligence in Wargaming and the Future of Operational Planning](http://arxiv.org/abs/2612.35591v1)
  <details><summary>📄 Abstract</summary>
  The automation of course of action development is well advanced. The automation of the wargame that tests those options against a thinking enemy is less discussed, and this article argues that it is the more consequential half, because of the recent advances the intelligent adversary is the one that matters most to a planner today. A language model can take in doctrine, intelligence reporting and commander's intent as plain text, then act within a wargame as an opposing force whose behaviour ref...
  </details>

- **2026-12-21** — Shumin Wang, Yuexiang Xie, Xiaomeng Chu et al. — [CSForge: Towards Autonomous Construction of Verifiable Environments for Computer Science Research Agents](http://arxiv.org/abs/2612.35575v1)
  <details><summary>📄 Abstract</summary>
  LLM-based agents are increasingly being developed for end-to-end computer science research (CSR), with further progress depending on reliable environments that can be constructed at scale to support their evaluation and improvement. Existing studies provide essential resources for evaluating research agents, but converting these resources into executable tasks remains challenging, as research objectives, experimental constraints, and evaluation protocols should be made explicit. We introduce CSF...
  </details>

- **2026-12-21** — Mariah L. Schrum, Deepak Edakkattil Gopinath, Zixuan Lao et al. — [From Skill Representations to Coaching Decisions: A Skill-Conditioned Policy for Real-Time Instruction](http://arxiv.org/abs/2612.35964v1)
  <details><summary>📄 Abstract</summary>
  Pretrained representations of people can support personalization by encoding stable individual characteristics. When an agent uses such a representation to act, its errors can affect the person it represents. We ask which decisions a pretrained human representation influences, whether those effects align with human behavior, and how mismatches affect interaction. In real-time verbal coaching for high-performance driving, we train a hierarchical policy conditioned on a skill embedding learned ind...
  </details>

- **2026-12-21** — Thomas Debris-Alazard, Maxence Jauberty — [When Delsarte meets Regev: a quantum algorithm for sampling dual points from Homogeneous spaces](http://arxiv.org/abs/2612.35946v1)
  <details><summary>📄 Abstract</summary>
  Regev's quantum reduction has proved to be a fundamental quantum algorithm in cryptography, but also in quantum computing. This reduction demonstrated that Learning With Errors (LWE) is a problem particularly well-suited to cryptography by identifying its source of hardness and thereby providing strong guarantees regarding its difficulty. Regev's framework has also proved to be useful in demonstrating quantum advantages.   We extend Regev's reduction to a much more general context using objects ...
  </details>

- **2026-12-21** — Wan Faris Aizat Wan Aasim, Ahmad Mahmood, James Richard Forbes et al. — [Physics-Aware Action Shaping for Safe Reinforcement Learning of Tilt-Rotor VTOL Velocity Control](http://arxiv.org/abs/2612.35732v1)
  <details><summary>📄 Abstract</summary>
  A reinforcement learning (RL) outer loop in cascade autonomous aerial vehicle (AAV) control issues velocity commands that, unchecked, can exceed what the vehicle can realise. On a quad tilt-rotor vertical take-off and landing (VTOL) aircraft, whose actuator authority depends on rotor tilt and roll, feasibility is per-axis and state-dependent, which safe-RL methods commonly address by projection hidden from the agent or unenforced penalties. The proposed Physics-Aware Action Shaper is a dual-role...
  </details>

- **2026-12-21** — Haoran Ding, Zhaoguo Wang, Martin Rinard — [Anchor: Automated Generation of Specification and Proof for System Verification](http://arxiv.org/abs/2612.35716v1)
  <details><summary>📄 Abstract</summary>
  We present Anchor, a system that uses an LLM to generate specifications and correctness proofs for software systems. Starting with specifications for top level functions, Anchor automatically generates and proves specifications of invoked internal functions. Large software systems also invoke external functions such as system calls and third party APIs. Verified systems come with specifications for these external functions but these specifications are typically trusted because the code is unavai...
  </details>

- **2026-12-21** — Lakmina Gamage, Vishwani Geeganage, B. H. Sudantha et al. — [Reactive Control for Discrete Action Vision-Language Navigation: Bridging CoT-VLN Planners and Safe Execution](http://arxiv.org/abs/2612.35640v1)
  <details><summary>📄 Abstract</summary>
  Discrete vision-language navigation systems face a critical planning-execution gap as planners predict action chunks while agents execute commands step-by-step, unable to respond to obstacles appearing during execution. This problem is amplified in modern Chain-of-Thought Vision-Language Navigation (VLN) systems where inference takes several seconds. We address this with a hierarchical architecture that inserts a learned low-level controller between a frozen Vision-Language Model (VLM) planner (...
  </details>

- **2026-12-21** — Harsh Amin, Evren Yortucboylu, Vishaal Kapoor et al. — [ETHOGRAM: Clustering Tool-Use Traces by Executable Behavior](http://arxiv.org/abs/2612.35583v1)
  <details><summary>📄 Abstract</summary>
  Production LLM agents emit large volumes of tool-use traces, most of which repeat a small number of underlying procedures. We present ETHOGRAM, a system that clusters agent traces by their executed behavior, the ordered sequence of tool calls, rather than by the user request that triggered them, to distill redundant traffic into representative scenario candidates and surface traces that match no known behavior as potential drift for review. Two difficulties shape the design. Execution order carr...
  </details>

- **2026-12-21** — Longhua Li, Jiaze Xu, Junhao Lv et al. — [Rethinking Directional Constraints in Continual Learning through Spectral Capacity](http://arxiv.org/abs/2612.36720v1)
  <details><summary>📄 Abstract</summary>
  Subspace-based continual learning methods constrain update directions in seemingly contradictory ways: some isolate task updates in orthogonal subspaces to reduce interference, whereas others encourage subspace sharing to promote transfer. Despite these opposing designs, both families exhibit similar update-spectrum patterns that differ markedly from unconstrained fine-tuning. To isolate this spectral effect, we replace each method's directional constraint with a training-time constraint that ma...
  </details>

- **2026-12-21** — Yuhan Wang, Zhiqin Chen, Zhen Chen et al. — [PointEdit: Precise and Intuitive Image Editing with Sparse Control Points](http://arxiv.org/abs/2612.35856v1)
  <details><summary>📄 Abstract</summary>
  Modern generative image editors typically edit an input image based on a text instruction, sometimes with additional controls such as masks. However, precise object manipulation remains challenging as such inputs lack sufficient spatial information on how the edit should be performed. Sparse points offer an intuitive way for users to specify an edit yet carry precise spatial information, making them a natural interface for general-purpose editing. Nevertheless, due to the lack of training data w...
  </details>

- **2026-12-21** — Zhilong Zhang, Yihao Sun, Longfei Li et al. — [Scaling Reinforcement Learning in World Models for Generalist Embodied Agents](http://arxiv.org/abs/2612.35592v1)
  <details><summary>📄 Abstract</summary>
  We investigate whether scaling reinforcement learning (RL) in a world model improves robot policy generalization to unseen real-world tasks. We begin by fine-tuning Omni, a pretrained unified multimodal model, on egocentric human video, UMI recordings, and real-robot trajectories to predict multi-view observations from visual histories and robot actions for closed-loop rollouts on novel tasks. To supply diverse training tasks at scale, we build an agent-driven task construction pipeline that gro...
  </details>

- **2026-12-21** — Michel Caffarel, Pierre Del Moral, Mathieu Gerber — [Estimating the excited states of positive integral operators with Feynman--Kac particle models](http://arxiv.org/abs/2612.35950v1)
  <details><summary>📄 Abstract</summary>
  We estimate the excited eigenpairs of a Feynman--Kac operator $Q=GM$, where $G$ is a positive potential and $M$ a Markov kernel reversible with respect to an unknown measure, from evaluations of $G$ and simulations of $M$ only. The Doob $h$-transform of $Q$ with respect to its ground state turns the excited spectrum into that of a reversible Markov kernel, which a Galerkin method recovers from the time-lagged covariances of the associated stationary process. These covariances are approximated by...
  </details>

- **2026-12-21** — Xiao Xiao, Jiashu He, Sizhuang He et al. — [Exploring multicellular regulatory networks with a multi-agent AI system](http://arxiv.org/abs/2612.35868v1)
  <details><summary>📄 Abstract</summary>
  Identifying ligand--receptor interactions that drive pathogenic cell states can reveal targets for therapeutic intervention. Yet linking intercellular signals to downstream transcriptional programs remains challenging: it requires both single-cell spatial resolution and transcriptome-wide coverage from scRNA-seq and imaging-based spatial transcriptomics but imputation results varies across methods, statistical models with different inductive bias and assumpations often disagree, and running mult...
  </details>

- **2026-12-21** — Dasol Kim, Junseok Seo, Jiangxu Li et al. — [Electrically Tunable Correlated Spin Gaps in Rhombohedral Graphene](http://arxiv.org/abs/2612.35851v1)
  <details><summary>📄 Abstract</summary>
  Two-dimensional crystalline and moiré materials have emerged as highly tunable platforms to study interaction-driven electronic states. While DC transport identifies a plethora of correlated insulating and metallic states, their energy scales and symmetry fingerprints remain challenging to access with conventional spectroscopy in micron-scale, dual-gated devices. Here we report synchrotron-based Fourier-transform infrared photocurrent spectroscopy of rhombohedral pentalayer graphene. Compared wi...
  </details>

- **2026-12-21** — Chahat Kalsi, Hossein Fathollahian, Luca Reichmann et al. — [BioSET: Interactive Visual Analysis of Biomarker Co-localization in Large Multi-Volume Tissue Data](http://arxiv.org/abs/2612.35829v1)
  <details><summary>📄 Abstract</summary>
  We present BioSET, a set-based visual analytics approach for exploring and analyzing terabyte-scale biological multi-volume tissue data at cellular resolution. Advances in 3D immunofluorescence microscopy enable detailed observation of protein biomarkers that reflect cellular functions. Regions where these biomarkers co-localize can reveal cellular interactions and mechanisms underlying diseases such as cancer. BioSET enables the analysis of these co-localizations through visual guidance methods...
  </details>

- **2026-12-21** — Peyman Milanfar, Mauricio Delbracio — [From Adaptive Filtering to Diffusion Models on Natural Image Manifolds: A Primer](http://arxiv.org/abs/2612.35771v1)
  <details><summary>📄 Abstract</summary>
  We show that modern diffusion and flow-matching models can be understood as multi-scale generalizations of classical data-adaptive pseudo-linear filters operating on curved image manifolds. Applying an optimal denoiser in one shot blurs fine details, and naively cascading denoisers either collapses the spectrum or distorts coarse and fine scales; embedding the clean-signal predictor inside a discretized reverse-ODE step avoids both failures by blending an identity term with the denoiser across a...
  </details>

- **2026-12-21** — Heidy M. Quitián-Lara, Adam Vyjidak, Barbara Michela Giuliano et al. — [Deuterated formaldehyde in interstellar ice analogues: Laboratory infrared spectra in H2O-, CO-, and CO2-rich environments](http://arxiv.org/abs/2612.35714v1)
  <details><summary>📄 Abstract</summary>
  Formaldehyde (H$_2$CO) is an important intermediate in interstellar ice chemistry, and its deuterated isotopologues can provide information on the chemical history of cold molecular material. However, the infrared signatures of deuterated formaldehyde in mixed ices remain poorly characterised. We present Fourier-transform infrared (FTIR) spectra of pure H$_2$CO and D$_2$CO ices and of binary and ternary mixtures containing H$_2$O, CO, and CO$_2$, including premixed and layered samples. Our resul...
  </details>

- **2026-12-21** — Roy Abel, Shimon Ullman — [What the Weights Say and What the Model Knows](http://arxiv.org/abs/2612.35664v1)
  <details><summary>📄 Abstract</summary>
  A hypernetwork can compile a document into a low-rank adapter on a frozen language model. We measure what that adapter stores, in the weights and in the answers, on the same controlled documents. Cosine similarity in the adapter ranks a one-fact edit as closer to the original than a paraphrase of the same facts. The probability that the paraphrase is closer is 0.000 for a shared-basis core and for the official Doc-to-LoRA checkpoint, against 0.133 for a sentence embedding. The same comparison on...
  </details>

- **2026-12-21** — Daniel Palamarchuk, Zhongzheng Xu, Sarah Wiegreffe — [Revisiting and Expanding Circuit Overlap Metrics via a Compositional Penguins Task](http://arxiv.org/abs/2612.35319v2)
  <details><summary>📄 Abstract</summary>
  Understanding whether large language models (LLMs) reuse circuit components/mechanisms across tasks is a central question in mechanistic interpretability. However, circuit overlap does not always predict the ability for one task to perform another, known as cross-task faithfulness (CTF), and comparisons across disparate tasks obscure whether this discrepancy reflects differences between task families, between tasks within a family, or variants of the same task. We introduce a novel penguin track...
  </details>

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

- **2026-12-20** — Yu Chan, Shao-Xiang Yuan, Wen-Ai Ho et al. — [Think Slow, Act Fast: Distilling Slow Frontier Agents for Dynamic Manipulation](http://arxiv.org/abs/2612.32909v2)
  <details><summary>📄 Abstract</summary>
  Frontier agents can solve manipulation tasks without task-specific training, but their inference latency prevents them from handling moving objects. We introduce Think Slow, Act Fast (TSAF): a real-to-sim-to-real framework that distills frontier agents into real-time visuomotor policies for dynamic manipulation. Our key insight is that pausing the simulation while the agent reasons lets it demonstrate dynamic tasks regardless of its latency. From a short real-world recording without expert demon...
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


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 780 |
| prompt-injection | 777 |
| memory-poisoning | 62 |
| tool-use-attack | 195 |
| backdoor | 615 |
| adversarial-attack | 714 |
| privacy-leakage | 4919 |
| steganography | 108 |
| misuse | 1485 |
| red-teaming | 169 |
| vulnerability | 4597 |
| defense | 4661 |
| alignment | 4308 |
| robustness | 4711 |
| watermark | 961 |
| unlearning | 150 |
| agent-safety | 72 |
| benchmark | 84 |
| survey | 526 |
| other | 13496 |

---

📚 **全部 43390 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-23 04:30:54*