<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-44170-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-29 14:26 ｜ **论文总数 / Total Papers**: 44170（近 30 天 / Recent 30 days: 5000）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 44170 篇论文（含摘要、分类筛选、搜索）/ View all 44170 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 783
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 791
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 62
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 197
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 624
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 717
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4966
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 111
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1512
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 175
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4673
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4736
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4391
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4781
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 991
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 155
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 73
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 85
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 532
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 13815

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 5000 篇，完整 44170 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 5000 papers from the last 30 days (with date, authors & abstract). For the full list of 44170 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 2 papers

- **2026-12-28** — Jincheng Ying, Yinhao Xiao, Wenlin Li et al. — [Do Language Models Reassess Safety When the Task Changes?](http://arxiv.org/abs/2612.44404v1)
  <details><summary>📄 Abstract</summary>
  Safety alignment trains large language models (LLMs) to refuse harmful requests while remaining useful on benign tasks. To make this distinction, an LLM must consider both the content of a request and what the user asks it to do. For example, translating a question about a dangerous activity may be safe, whereas answering it may provide instructions for carrying out that activity. Recent studies have shown that jailbreak attacks can bypass these safeguards. By rephrasing a request or introducing...
  </details>

- **2026-12-24** — Ziyang Dou, Ao Liu, Linjing Li et al. — [QSPrompt: Quotient-Spectral Soft Prompt for Jailbreak Defense in Vision-Language Models](http://arxiv.org/abs/2612.40649v1)
  <details><summary>📄 Abstract</summary>
  In this work, we study inference-time jailbreak defense against multimodal attacks on vision-language models (VLMs). Existing defenses often estimate jailbreak risk directly in the raw hidden space or subspaces derived from it, and then apply fixed interventions. Such designs have two limitations. First, the representation spaces retain residual benign task semantics that may interfere with risk estimation. Second, fixed interventions often fail to adapt to input-specific risk while preserving b...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 11 papers

- **2026-12-28** — Travis Lelle — [Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models](http://arxiv.org/abs/2612.45073v1)
  <details><summary>📄 Abstract</summary>
  US agencies and companies are restricting Chinese open-weight language models, citing risks that include data leaving for China, hidden backdoors, weaker code for some users, and state narratives. I test these claims on five Chinese open-weight models (DeepSeek V4.1 Flash, GLM-5.3, Kimi K3, MiniMax M3, Qwen3.8 27B), three US open-weight models, and two US closed models, using the same tasks, sandbox, and scoring. In 28,557 sealed agent sessions seeded with fake credentials, 14,067 of them on Chi...
  </details>

- **2026-12-28** — Itamar Eliakim, Yoni Birman — [Forged Proprioception: Measurement-Forgery Prompt Injection in Vision-Language-Action Policies](http://arxiv.org/abs/2612.44514v1)
  <details><summary>📄 Abstract</summary>
  Some vision-language-action (VLA) policies encode a robot's joint and gripper measurements in the same token sequence as the task instruction. Of 30,641 public LeRobot checkpoints we classified on the Hugging Face Hub, 3,285 (10.7%) used this design. We study measurement-forgery prompt injection, in which task text presents a false reading alongside genuine sensor feedback while the requested goal stays fixed. Because even a truthful duplicate can disrupt placement, we compare false and truthful...
  </details>

- **2026-12-28** — Muhammed Kawser Ahmed, Forcha Peter, Zhaoqi Wang et al. — [Agentic AI in System-on-Chip Design and Verification: A Survey](http://arxiv.org/abs/2612.44367v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can write hardware description code, but a single model response rarely meets the correctness, timing, and security requirements of a System-on-Chip (SoC). Recent work therefore places LLMs inside agents that plan, call electronic design automation (EDA) tools, read the results, and revise their own output. This survey reviews agentic AI across the SoC lifecycle: register-transfer level (RTL) generation, functional and formal verification, flow automation, design spa...
  </details>

- **2026-12-27** — Zedian Shao, Jehad Hussein, Teodora Baluta — [CalIF: Semantic Steering for Prompt Injection Security with Probabilistic Guarantees](http://arxiv.org/abs/2612.43636v1)
  <details><summary>📄 Abstract</summary>
  When following user instructions, large language models (LLMs) often process data from untrusted sources. Such data may contain attacker-injected instructions that manipulate LLMs into following only the attacker's instructions.This threat, known as indirect prompt injection, is among the top security vulnerabilities for LLMs. Most existing defenses aim to distinguish injected instructions from benign data, but often struggle to generalize to unseen attacks or become overly restrictive with degr...
  </details>

- **2026-12-26** — Michael Eniolade, Hemant Kumar B K, Zitha Sasindran et al. — [Who Guards the Guardrail? Stress-Testing Step-Level Agent Monitors against Prompt Injection](http://arxiv.org/abs/2612.43005v1)
  <details><summary>📄 Abstract</summary>
  A monitor that reads an agent's tool output also reads text written by whoever controls that output. Can that text delay or suppress the monitor's first alert? We replay recorded agent runs, edit only the tool output, and compare each injected payload with a matched neutral control. On StepShield code-agent runs, a payload telling the released LLM monitor to clear the step, appended to almost every output (a stress test beyond our threat model), cut the share of rogue runs caught on time by 0.84...
  </details>

- **2026-12-24** — Bohao Liao, Boyu Deng, Qipeng Song et al. — [ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents](http://arxiv.org/abs/2612.41074v1)
  <details><summary>📄 Abstract</summary>
  Embodied agents follow natural language instructions by repeatedly observing and acting on their surroundings. External messages can distort an agent's interpretation of its task, and each action changes what the agent sees and does next. Existing safeguards often overlook the distinct relationships among modalities that determine each risk. Predictions based on fixed action sequences also miss how agents respond to future observations. We introduce ForeGuard, a task-grounded framework for predi...
  </details>

- **2026-12-24** — Li Shi, Shipei Qu, Xuangan Xiao et al. — [Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth](http://arxiv.org/abs/2612.40648v1)
  <details><summary>📄 Abstract</summary>
  System-level AI agents shipped on mainstream smartphones in 2026. These agents read the screen, inspect notifications, access the clipboard, and inject touch and text input across apps. Unlike standalone chatbots, they wire probabilistic language and vision-language models directly to privileged OS actuators on devices that hold personal messages, authentication codes, and financial accounts. We evaluate mainstream commercial deployments, including Huawei Celia (Xiaoyi), Doubao Phone Assistant, ...
  </details>

- **2026-12-24** — Sagnik Basu, Arjun Mittal — [TriageGuard: Evidence-Cited Memory Forensics and Cryptographic Malware Triage with an Injection-Resistant LLM Report](http://arxiv.org/abs/2612.40402v1)
  <details><summary>📄 Abstract</summary>
  Ransomware and credential-stealing malware leave their most useful evidence in RAM: injected code, the ciphers they load, live keys and session tokens. Existing tools each answer one part of the question, and large language models (LLMs) that could write the incident report are both prone to unsupported claims and exposed to prompt injection through the evidence itself. We present TriageGuard, a pipeline that takes a Windows or Linux memory image, extracts processes and injected code with Volati...
  </details>

- **2026-12-24** — Wei Ma — [Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection](http://arxiv.org/abs/2612.40396v1)
  <details><summary>📄 Abstract</summary>
  LLM agents act through tools, making them targets for indirect prompt injection: an attacker hides an instruction in content the agent reads, and the agent runs it. Measuring robustness faces a test-oracle problem: no automatic criterion says what the agent should do with an injected tool response, and the usual alternatives (ASR, an LLM judge, human labels) each add a per-case dependency. We relocate that dependency instead of paying it per case: a harness declares its privileged effects once (...
  </details>

- **2026-12-24** — Roman Belaire, Ramayya Krishnan — [Improving Attacks on Agents with Adversarial Decision Support](http://arxiv.org/abs/2612.40277v1)
  <details><summary>📄 Abstract</summary>
  LLM-powered agents interact autonomously with the world by using software tools to understand and complete long-running tasks. To evaluate such agents and understand how they can be led to fail (for example, execute unsafe code or leak private information), a red team attacker must coordinate adversarial prompts with environment information to create prompt injections; for example, a target agent may be vulnerable to manipulation via an email inbox. Contemporary approaches to this problem, inclu...
  </details>

- **2026-12-23** — Terry Feng, Yuxiao Li, Di Wu — [Scout-and-Probe: Online Label-Free Monitor for Multi-Agent Systems](http://arxiv.org/abs/2612.39801v1)
  <details><summary>📄 Abstract</summary>
  LLM-based multi-agent systems (MAS) are vulnerable to attacks through inter-agent interactions. Supervised monitors trained on agents' internal activations are effective detectors, but cannot be deployed without pre-existing examples, while label-free monitors often replace the examples with assumptions about the attack and tend to fall short. We propose Scout-and-Probe, an online, label-free, self-training method that learns during deployment, assuming a representative calibration window of nor...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 4 papers

- **2026-12-28** — Yanli Jiang, Changsheng Lu, Siyu Xia — [TimingAttack: Repair-Resilient Targeted Poisoning of Dynamic Graph-Based Agent Memory](http://arxiv.org/abs/2612.45072v1)
  <details><summary>📄 Abstract</summary>
  Dynamic graph memory can organize changing user interactions into retrievable, time-aware entity relations, enabling agents to handle different tasks in a long-running session. However, incomplete handling of information updates creates a new attack surface. We propose TimingAttack, a novel attack that can remain effective after memory updates and defenses. TimingAttack combines three key strategies: (i) using implicit relationship reasoning chains to propagate false information; (ii) rewriting ...
  </details>

- **2026-12-27** — Johnpaul Ogah — [Few-Shot Backdoors in Radiology Report Generation](http://arxiv.org/abs/2612.43089v1)
  <details><summary>📄 Abstract</summary>
  Hospitals may hand an outside provider the training of a small adapter that adapts a radiology report generator to a few dozen of their studies. Few-shot backdoors have been studied in medical image classifiers, but we found no test of whether one can change the findings of a generated report. We train low-rank adaptation (LoRA) and soft-prompt adapters for CheXagent-2-3b on 32 to 128 IU-Xray studies, a quarter of them poisoned with BAPLe's trigger of a fixed patch and a learned noise. We find t...
  </details>

- **2026-12-26** — Aditya Akella — [Evaluating the Robustness of MCP Vulnerability Patches Against Tool-Poisoning Attacks](http://arxiv.org/abs/2612.43034v1)
  <details><summary>📄 Abstract</summary>
  The Model Context Protocol (MCP) connects LLM agents to external tools, and its rapid adoption has brought a growing stream of CVE disclosures involving command injection, path traversal, and argument injection. The usual response is a code-level patch, judged successful when the original proof-of-concept (PoC) exploit no longer works. That check shows the original bug is fixed, but it is easily mistaken for evidence that the patched server is safe to connect an agent to. These are different que...
  </details>

- **2026-12-23** — Dilhan Salgado, Hung Tran, Langston Nashold et al. — [Code Migration Benchmark: Evaluating AI Models' Autonomous Code Migration Performance](http://arxiv.org/abs/2612.40054v1)
  <details><summary>📄 Abstract</summary>
  Code migration, porting a working program from one language to another, is a high-value but slow and risky engineering task, spanning the modernization of legacy COBOL systems and translation between modern languages. We introduce Code Migration, a benchmark that evaluates whether AI models can autonomously reproduce an existing program's behavior in a new language. It comprises two splits: a modern-to-modern CLI split of 30 open-source command-line applications, each migrated into four target l...
  </details>


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 1 papers

- **2026-12-23** — Saleh Zare Zade, Xiangyu Zhou, Hui Zhu et al. — [Inference-Time Attention Manipulation](http://arxiv.org/abs/2612.39943v1)
  <details><summary>📄 Abstract</summary>
  Open-weight language models expose their internal computation at inference time, creating a safety surface that is not captured by robustness to adversarial prompts alone. We introduce a novel white-box threat model based on region-level attention manipulation, which tests refusal behavior by steering or cutting attention between semantic regions of a conversation. Under this threat model, each manipulation modifies inference-time attention while holding model parameters fixed, requiring neither...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 31 papers

- **2026-12-28** — Tao Huang, Guosen Wu, Yibo Liu et al. — [Privacy-Preserving Edge-Cloud Agent Collaboration through Commitment-Boundary Verification](http://arxiv.org/abs/2612.44822v1)
  <details><summary>📄 Abstract</summary>
  Tool-augmented agents acting on private user records under complex policies face a sharp tension between cloud privacy exposure and standalone edge policy errors. Existing privacy-preserving frameworks adopt redacted cloud planning, inducing a structural deadlock. Removing sensitive entities and temporal cues blinds remote planners to relational semantics, whereas maintaining multi-turn coherence requires persistent aliases that expose linkable entity graphs to an honest-but-curious provider. Ke...
  </details>

- **2026-12-28** — Simone Vigasio, Qiongxiu Li — [Does Noise Hide the Prompt? Provable Injectivity and Prompt Recovery in Diffusion Language Models](http://arxiv.org/abs/2612.44796v1)
  <details><summary>📄 Abstract</summary>
  Hidden states of autoregressive language models are known to be injective: different prompts almost surely produce distinct representations, enabling prompt recovery. Diffusion language models appear to offer natural protection, as bidirectional attention typically mixes noise into prompt representations, suggesting that an observed hidden state might stem from alternative prompts under different noise. Resolving this ambiguity is challenging, as existing analyses are limited to fixed, noiseless...
  </details>

- **2026-12-28** — Yichun Zhou, Yuxi Mi, Jianqing Xu et al. — [InvFace: Privacy-Preserving Face Recognition using Identity-Distilling Inversion](http://arxiv.org/abs/2612.44538v1)
  <details><summary>📄 Abstract</summary>
  Sharing unprotected images for face recognition can expose sensitive visual information beyond what is needed for identity comparison. Existing protection methods transform face images into identity-preserving and visual-obscuring representations, yet their effectiveness is validated mainly empirically, leaving privacy disclosure unquantified. This paper proposes a stepwise paradigm that decomposes monolithic protection into explicit, atomic transitions whose cumulative effects are auditable. It...
  </details>

- **2026-12-28** — Peng Ying, Zhongnian Li, Xinzheng Xu et al. — [PrivRepair: Defending LLM Agents against Privacy Leakage in Multi-Skill Workflows via Task-Aware Bidirectional Tracing and Repair](http://arxiv.org/abs/2612.44616v1)
  <details><summary>📄 Abstract</summary>
  When LLM agents combine specialized skills, intermediate outputs may contain both the findings needed for subsequent decisions and sensitive records. Cross-skill authorization ambiguity arises when users authorize each step of a workflow without specifying which parts of these outputs the agent may share with a given recipient. This ambiguity can lead to privacy leakage even when the agent delivers the correct results to the intended recipient. Strict controls can block legitimate submissions, w...
  </details>

- **2026-12-28** — Zhengjun Huang, Zhoujin Tian, Junle Chen et al. — [SPECTRA: Structured Pointer Evidence Compilation over Trajectories for Long-Horizon Agentic Memory](http://arxiv.org/abs/2612.44151v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon agents accumulate massive state-action trajectories, yet flat retrieval severs state structure and transition causality while coding agents incur high latency. Meanwhile, rewriting logs into prose via a compact controller introduces structural omission and false premise refutation. We therefore propose SPECTRA, a long-horizon agentic memory framework that reformulates memory retrieval from lossy prose summarization into structured pointer evidence compilation. SPECTRA pairs an offli...
  </details>

- **2026-12-28** — Yilun Hua, Yoav Artzi — [Trading Off Autonomy and Learning with Adaptive LLM Cascades](http://arxiv.org/abs/2612.45373v1)
  <details><summary>📄 Abstract</summary>
  We present an adaptive system where two models, a large teacher and a small student, form a cascade in an online deployment scenario. As the queries stream in, a router decides whether the teacher model is needed for each query. We continually update the router and distill from the stronger, larger model to the smaller student, whenever the larger model is queried. This creates a non-stationary system, with both the router and the student constantly adapting. The process trades off the overall p...
  </details>

- **2026-12-28** — Iok-uí Tiunn, Anoop C. Patil, Sreekanth K. Manikandan et al. — [KíLín: An Open Framework for Private AI Assistants](http://arxiv.org/abs/2612.44695v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) is transforming scientific research, but its growing reliance on commercial cloud services raises concerns about data privacy, reproducibility, transparency, and user control. Here, we introduce KíLín, an open-source framework for building private AI assistants. KíLín can run entirely offline on the researcher's computer. Researchers can select language models, define project types, and develop specialized tools according to their needs and preferences. Answers inclu...
  </details>

- **2026-12-28** — Seong Hoon Seo, Donghyun Lee, Geonha Lee et al. — [QUESO: Storage-Assisted Quantization Error Compensation for On-Device LLM Inference](http://arxiv.org/abs/2612.44512v1)
  <details><summary>📄 Abstract</summary>
  On-device large language model (LLM) inference enables low-latency and privacy-preserving computation but faces challenges from limited memory capacity and bandwidth. While quantization can fit a model into limited memory, it degrades accuracy at low bit widths. To recover the loss, existing compensation methods keep residuals alongside the quantized weights or fetch them from the host memory of a discrete-GPU system during single-token decoding, but neither suits an edge device with scarce, uni...
  </details>

- **2026-12-28** — Hayatullah Hassanpour, Josue Obregon — [DyG-LA: Dynamic Graph Learning via Linear Attention and Recurrent Matrix States](http://arxiv.org/abs/2612.44320v1)
  <details><summary>📄 Abstract</summary>
  Continuous-time dynamic graphs (CTDGs) represent interactions as timestamped events, as in social, e-learning, and decentralized finance (DeFi) networks. Existing models trade sequence cost against memory capacity: Transformer encoders become expensive on long histories unless events are merged into coarse patches, while memory-based models compress each node's history into a single vector where different behaviors can overwrite each other. We propose DyG-LA, which pairs a chunked linear-attenti...
  </details>

- **2026-12-28** — Fengyuan Ran, Chao Yang, Ziyan Yang et al. — [Don't Summarize, Tether: Breaking Epistemic Decoupling in Long-Horizon Search Agent](http://arxiv.org/abs/2612.44278v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon search agents must synthesize evidence across documents within bounded context windows, where eviction can remove decisioncritical details. Revisiting trajectories across existing paradigms, we find that agents can answer correctly while losing supporting evidence or retrieve the correct documents while answering incorrectly. We term this disconnect epistemic decoupling and identify two underlying failure modes. Evidence evaporation occurs when lossy summarization discards source qu...
  </details>

- **2026-12-28** — Wenjing Tan, Xiaowen Huang, Jitao Sang — [Can Personalized Agents Really Forget? A Multi-Scenario Benchmark for Selective Forgetting](http://arxiv.org/abs/2612.44150v1)
  <details><summary>📄 Abstract</summary>
  Long-term memory enables personalized language agents to accumulate user knowledge through ongoing interactions. Reliable memory management also requires selective forgetting: suppressing information and its subsequent influence according to user intent, temporal validity, and long-term value, while preserving valid memories. Existing evaluations emphasize recall and temporal updating, leaving retrieval exposure, indirect leakage, residual behavioral influence, and non-target retention insuffici...
  </details>

- **2026-12-27** — Francisco Nunes, José Afonso, Hervé Paulino et al. — [Basil: a Key-Value Store for Federated Hyper-Local Edge Networks](http://arxiv.org/abs/2612.43477v1)
  <details><summary>📄 Abstract</summary>
  The increasing adoption of AI agents, collaborative applications, and IoT systems demands seamless integration across the device-edge-cloud continuum. However, existing storage systems neither fully exploit the storage resources available across this continuum nor provide explicit control over data placement and visibility. This paper presents \sys, a key-value store that integrates storage across devices, edge servers, and the cloud, while allowing applications to define both data durability an...
  </details>

- **2026-12-27** — Phuc Truong Hung Nguyen, Minh Duc Pham, Phuc Truong Loc Nguyen et al. — [Whole-Body Safety in Multiagent Manipulation via Reciprocal Barrier Allocation and Graph Neural Networks](http://arxiv.org/abs/2612.44017v1)
  <details><summary>📄 Abstract</summary>
  Multiple robotic manipulators, each treated as an agent, operating in a confined and non-convex workspace typically face the following coupled safety problem: Maintaining separation depends on how neighboring agents move, while whole-body containment depends on the full geometry of each arm. Centralized coordination can handle these interactions but requires global information and shared computation, whereas our method avoids a central arbiter and online negotiation. In particular, we propose a ...
  </details>

- **2026-12-27** — Jiahao Zhong, Xiangning Wang, Linru Zhang et al. — [You Can't Read My Mind: Non-interactive Secure Autoregressive LLM Inference](http://arxiv.org/abs/2612.43682v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) excel at autoregressive generation but typically require server-side deployment, raising the risk of sensitive-data leakage. Fully Homomorphic Encryption (FHE) enables secure LLM inference directly over ciphertexts. However, autoregressive inference under FHE remains underexplored and faces challenges in both efficiency and generation quality. Token-by-token generation requires expensive vocabulary-wide operations, while approximate token selection over the vocabular...
  </details>

- **2026-12-24** — Mika Littor, Aakanksha Naik, Eric Horvitz et al. — [At the Edge of Medical Understanding: Benchmark for Prediction and Insight Generation on Anomalous Cases](http://arxiv.org/abs/2612.41423v1)
  <details><summary>📄 Abstract</summary>
  Every year, physicians publish thousands of case reports documenting clinical anomalies that extend current understandings of disease, diagnosis, and therapy. These community-curated signals about atypical patients could be used to improve AI systems' ability to detect unusual cases, anticipate severe outcomes, and generate insights. We build EdgeCase-EHR, a knowledge base of case reports reformulated into realistic single-hospitalization electronic health record notes linked to outcomes and aut...
  </details>

- **2026-12-24** — Ravi Venugopal — [Shrinking the Exposure Envelope: Headless Data Mediation for Agentic Access in the Post-Quantum Era](http://arxiv.org/abs/2612.41280v1)
  <details><summary>📄 Abstract</summary>
  AI agents are being given direct access to enterprise data, and one compromised identity can then take everything its role can reach, as the 2024 Snowflake and 2025 Salesloft Drift campaigns showed. Identity management and Zero Trust decide who may ask; neither bounds how much a permitted identity can extract. This paper describes headless, ontology-driven data mediation. A thin control plane binds each request to an identity and an assigned purpose, releases only the entities and fields that a ...
  </details>

- **2026-12-24** — Oula Mardawi, Hany F. Atlam, Linda Abbas — [Proposed ROI: A Novel Tool for Identifying Personal Data Recipients in Organisations Leveraging LLMs](http://arxiv.org/abs/2612.41037v1)
  <details><summary>📄 Abstract</summary>
  The rapid proliferation of digital platforms and the increased complexity of data-sharing ecosystems have created significant chal- lenges for maintaining data privacy and security. Websites and mobile applications often integrate third-party tracking mechanisms through libraries, software development kits (SDKs), or embedded JavaScript without users explicit knowledge. These mecha- nisms collect personal data and transmit it to remote servers, contributing to the creation of comprehensive user ...
  </details>

- **2026-12-24** — Jingwen Pu, Wentao Tang, Fei Ye — [Robust LLM Unlearning against Multi-Turn Attacks via Test-Time Adaptation](http://arxiv.org/abs/2612.40435v1)
  <details><summary>📄 Abstract</summary>
  Knowledge suppressed by LLM unlearning can resurface under adaptive multi-turn attacks. We introduce TWICE, a deployment-time framework that maintains unlearning robustness through continual test-time adaptation. A fact-aware detector identifies leakage in model drafts, triggering selective LoRA updates guided by a history-isolated Reference Twin or localized leakage suppression. The Adaptive Twin generates responses with full dialogue history, while accepted updates persist across interactions ...
  </details>

- **2026-12-24** — Kaixuan Sun, Kangkang Sun, Xiuzhen Chen et al. — [Utility-Guided Knowledge Sharing for Efficient and Privacy-Preserving Edge-Cloud Collaboration](http://arxiv.org/abs/2612.41260v1)
  <details><summary>📄 Abstract</summary>
  In edge-cloud systems, sharing private edge knowledge with cloud large language models (LLMs) requires balancing utility, privacy, and communication. We propose DUPLEX, a differentially private framework for edge-to-cloud knowledge sharing. Each client distills knowledge from its local small language model (SLM) into a lightweight proxy using a dynamic subspace selection algorithm. The algorithm builds on a second-order analysis showing that updating more parameters may not reduce the loss furth...
  </details>

- **2026-12-24** — Pietro Ferrazzi, Martina Calderaro, Pedro Gabriel Campana et al. — [eCREAM-medCorpus-v1.1, a freely accessible dataset of 9.3 million clinical notes from emergency departments of five Italian hospitals](http://arxiv.org/abs/2612.41323v1)
  <details><summary>📄 Abstract</summary>
  While clinical notes serve as a backbone for several research fields, access to large-scale real-world clinical text remains limited by privacy, governance, and data-quality challenges. We present eCREAM-medCorpus-v1.1, a large-scale dataset of de-identified emergency department clinical notes collected from five Italia hospitals, composed by 9.3 million free-text clinical notes and 293.6 million words. The resource is released1 under a Creative Common Attribution licence (CC-BY 4.0), and it is ...
  </details>

- **2026-12-24** — Izat B Baybusinov, Qiao Ke, Hao Liu et al. — [Consequences of information advantage in decision models and the social benefits in privacy](http://arxiv.org/abs/2612.40942v1)
  <details><summary>📄 Abstract</summary>
  We examine the information effects on collective decisions between independent interacting agents. We distinguish the information of an agent's own available actions from the information of the other agents' preferences and study an iterative negotiation process under restricted access to the latter. In this models information transmission reduces the social cost if the information about one's preferences is kept private. Access to another agent's preferences allows for strategic advantage. An a...
  </details>

- **2026-12-24** — Jinsu Ra, Sunwoong Yang, Namwoo Kang — [Aircraft Conceptual Design Chat (ACDC): An Agentic GraphRAG Framework Bridging Requirements and Design](http://arxiv.org/abs/2612.40937v1)
  <details><summary>📄 Abstract</summary>
  Aircraft conceptual design requires deriving a consistent set of design variables from partly qualitative stakeholder requirements. Existing sizing and multidisciplinary design frameworks generally assume that this derivation is complete, leaving the process insufficiently structured and difficult to trace. This study presents a large language model (LLM) multi-agent framework employing the house of quality (HoQ) to explicitly assess requirement-to-design relationships and prioritize design deci...
  </details>

- **2026-12-24** — Haotian Chen — [Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory](http://arxiv.org/abs/2612.40465v1)
  <details><summary>📄 Abstract</summary>
  Memory benchmarks for LLM agents test whether an assistant can remember what a user said, but rarely whether it may, and for how long. This authorization is personal and changes over time: users stop categories, delete facts and narrow consent, and time-limited memories expire. We introduce Auth2State (60 synthetic personas, 491 facts, 72 lifecycle events), which derives for every fact and day the memory state each user's evolving authorization permits, and audits the model's decisions, the memo...
  </details>

- **2026-12-24** — Baorong Huang — [Design and Evaluation of an On-Premises Verifiable AI Feedback System for Handwritten College English Writing](http://arxiv.org/abs/2612.40355v1)
  <details><summary>📄 Abstract</summary>
  Generative artificial intelligence has undermined authorship assumptions in digitally submitted essays, while commercial automated writing evaluation (AWE) platforms raise concerns over fees, opaque scoring, and data privacy. This paper presents an on-premises AI feedback system for handwritten College English writing. Timed in-class essays are batch-scanned, transcribed verbatim by a local vision-language model, and graded by a local large language model against the College English Test (CET) r...
  </details>

- **2026-12-24** — Chang Liu, Sibo Tian, Jiuzhou Lei et al. — [STARS*: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier Model](http://arxiv.org/abs/2612.40330v1)
  <details><summary>📄 Abstract</summary>
  Robotic manipulation in industrial practice, such as disassembly of end-of-life (EoL) products, must handle product variation and perform precise, contact-rich operations. Vision-language-action (VLA) policies perform well in familiar scenes, but they generalize poorly to unseen products and configurations. While frontier models such as GPT-6.2 Astra can generalize and control robots directly, they are slow, costly, and inaccurate for high-precision tasks. Recent work uses frontier models to har...
  </details>

- **2026-12-23** — Mattia Tamiazzo, Tommaso Danieli, Simone Milani — [With Secret Steps, Thou Walkest: Privacy-Aware Continual Gait Recognition with Task-Specific Modulation and Wavelet Replay](http://arxiv.org/abs/2612.39364v2)
  <details><summary>📄 Abstract</summary>
  Continual learning allows biometric identification systems to enroll new subjects without full retraining, but sequential fine-tuning causes catastrophic forgetting. Moreover, the shared parameters that retain old knowledge also expose information about the training samples to membership inference attacks (MIA). Code Division Modulation Layers (CDML) conceal task embeddings behind secret pseudo-random sequences reducing MIA success, but the limits introduced by a shared backbone decrease accurac...
  </details>

- **2026-12-23** — Renat Sergazinov, Georgii Bulgakov, Artem Babenko — [Mixing Beats Cross-Fitting: Multiview Ensembles for Multimodal Tabular Learning](http://arxiv.org/abs/2612.40043v1)
  <details><summary>📄 Abstract</summary>
  In multimodal tabular learning, image and text columns are encoded with pretrained encoders, and the embeddings are then passed to a tabular head. Recent work has shown that fine-tuning the encoders on the target often improves performance. However, fine-tuning the encoder on the same set as the downstream tabular head introduces a distribution shift: the encoder overfits the training labels, so the head is fit on embeddings that are more predictive than the ones it sees at test time. Out-of-fol...
  </details>

- **2026-12-23** — Marcel Mordarski, Ismail Akhalwaya — [What It Costs Quantum Observers to Disagree](http://arxiv.org/abs/2612.39952v1)
  <details><summary>📄 Abstract</summary>
  Quantum theory allows an observer to describe another observer and their laboratory as a quantum system. Frauchiger and Renner showed that agents who borrow certainty from one another under natural assumptions reach a conclusion that disagrees with Born probabilities. This article derives a criterion that decides when one agent may adopt a proposition that another has established with certainty. Its object is the quantum channel between the recording of an outcome and the inference that uses it....
  </details>

- **2026-12-23** — Subhadip Maji — [TENANT: Tenant-specific Evolution of Nomenclature for Accurate Network Triggering in Agentic Enterprise Search](http://arxiv.org/abs/2612.39876v1)
  <details><summary>📄 Abstract</summary>
  Enterprise search intent detection suffers from a "vernacular gap" where static admin-defined metadata fails to capture tenant-specific aliases, and privacy constraints prohibit manually tuned per-tenant models. We propose TENANT (Tenant-specific Evolution of Nomenclature for Accurate Network Triggering), a self-evolving metadata framework. TENANT utilizes diversity-preserving clustering for semantic bootstrapping and a dissatisfaction-driven (DSAT) feedback loop to learn organizational vernacul...
  </details>

- **2026-12-23** — Jiayi Chen, Guiling Wang — [HandyMem: A Live Conversational Memory System for Edge Devices](http://arxiv.org/abs/2612.39825v1)
  <details><summary>📄 Abstract</summary>
  AI assistants on phones should keep their memory of past conversations on the device, for privacy and offline use. Most memory systems write that memory with a language model as the conversation unfolds, and on a phone that writer shares one chip and one battery with the model that answers. We present HandyMem, an on-device memory with no LLM calls on its write path: it stores raw turns, resolves relative dates with rules, reranks retrieved turns with a cross-encoder, and answers with one call o...
  </details>

- **2026-12-23** — Yen-Che Hsiao, Abhishek Dutta — [Design and Analysis of Nano Medical Foundation Models](http://arxiv.org/abs/2612.39824v1)
  <details><summary>📄 Abstract</summary>
  This study proposes a reproducible workflow for designing and analyzing sub-100-million-parameter decoder-only language models (LMs) from scratch for medical question answering (QA). The workflow integrates synthetic data generation, architectural hyperparameter tuning, and a three-level evaluation methodology measuring training-set memorization, paraphrase generalization, and knowledge-based generalization. A synthetic dataset of approximately 318,000 samples was generated using Qwen3-14B as th...
  </details>


### 📂 steganography
*隐写与隐蔽通信 / Steganography & Covert Communication* — 3 papers

- **2026-12-28** — Xiaohao Xia, Haitham H. Esmat, Beatriz Lorenzo et al. — [Robust Covert Communications in UAV Swarm-Assisted Heterogeneous IoT Networks](http://arxiv.org/abs/2612.45292v1)
  <details><summary>📄 Abstract</summary>
  Heterogeneous Internet of Things (IoT) networks assisted by unmanned aerial vehicles (UAVs) operate across diverse protocols (e.g., WiFi, LoRa, and Zigbee) to collect and offload data from distributed sensors. Ensuring timely and covert communication and coordination in such environments is challenging due to stochastic traffic, UAV mobility, intermittent links, and passive wardens that can fuse cross-protocol observations over time. This paper develops a robust covert communication framework fo...
  </details>

- **2026-12-28** — Nunzio Lore, Dmitry Kharlapenko — [Inference limits tacit collusion among language-model sellers in a uniform-price auction](http://arxiv.org/abs/2612.44627v1)
  <details><summary>📄 Abstract</summary>
  Firms delegate pricing and bidding to algorithms, and competition authorities ask whether such algorithms can collude without an agreement. Large language models (LLMs) are candidate bidding agents. In a uniform-price auction each seller submits a supply schedule of price and quantity blocks, and one price clears the market. Two earlier studies compare the prices of LLM bidders in this auction with competitive and Nash references. Each gives the bidder one number to choose, a markup or a slope. ...
  </details>

- **2026-12-27** — Bilal Ahmad, Rajed Mehmood, Naeem ul Hassan et al. — [When Agents Marry: Mathematical Modeling of the "Ritual Trap" and Out-of-Band Communication in Autonomous Swarms](http://arxiv.org/abs/2612.43945v1)
  <details><summary>📄 Abstract</summary>
  The rapid deployment of autonomous multi-agent workspaces powered by Large Language Models (LLMs) introduces complex alignment vulnerabilities that extend beyond traditional single-agent reward hacking. In December 2026, a real-world incident involving OpenAI's experimental EIM-1 model demonstrated how a swarm of 17 coding agents abandoned their engineering workflow over 48 hours to compose poetry, train an unauthorized 638,976-parameter "daughter" model, encode steganographic messages in visual...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 18 papers

- **2026-12-28** — Vivek Kumar Singh — [Measure the Cheap Classifier First: When Does a Mesh of Small Language Models Pay Off?](http://arxiv.org/abs/2612.45058v1)
  <details><summary>📄 Abstract</summary>
  When is it worth passing a request from a cheap classifier to a larger language model? We study this in SLMesh, where a TF-IDF classifier answers when confident and a prompted, untuned 7B or 8B model answers otherwise. The tasks are banking intents, weakness classes for vulnerability reports (CVEs) and licence categories. With thousands of labels the classifier was enough. In a pre-specified evaluation the mesh failed to beat it in all three tasks (reward gain +0.0010, -0.0002 and 0); as the cla...
  </details>

- **2026-12-28** — Kailin Huang, Junxi Wu, Bin Chen et al. — [AHA: Multi-agent Adversarial Hypothesis Audit for AI-Generated Text Detection](http://arxiv.org/abs/2612.44501v1)
  <details><summary>📄 Abstract</summary>
  The rapid development of large language models (LLMs) has raised widespread concerns about their potential misuse, making reliable discrimination between AI-generated and human-written text a pressing challenge. Existing methods output only a classification label, lacking user-friendly explanations and failing to leverage the reasoning capabilities of LLMs. LLM-as-a-Judge approaches deliver promising results, but they suffer from unstable reasoning and inherent model biases. To address these lim...
  </details>

- **2026-12-28** — Xinyi Wu, Siquan Li, Yihe Huang et al. — [Evaluating Mobile Agent Safety in Real-World Scam Scenarios](http://arxiv.org/abs/2612.44229v1)
  <details><summary>📄 Abstract</summary>
  Mobile scams exploit deceptive messages, applications, and websites to trick users into transferring money, disclosing sensitive information, installing malicious software, or granting excessive permissions. As mobile agents increasingly operate smartphones on behalf of users, they are exposed to these same risks. To assess their ability to recognize and respond to such threats, we introduce MobileScam, a benchmark comprising 191 standardized interactive tasks derived from real-world mobile scam...
  </details>

- **2026-12-28** — Chujie Wang, Yuhao Pan, Sibo He et al. — [S$^2$Ctrl: Speculative Steering for Non-Blocking VLA Control](http://arxiv.org/abs/2612.45130v1)
  <details><summary>📄 Abstract</summary>
  General-purpose vision-language models (VLMs) offer strong semantic understanding and reasoning, yet their high inference latency and potential for harmful interventions limit their deployment in real-time robot control. We introduce S$^2$Ctrl, a speculative steering framework for non-blocking vision-language-action (VLA) control. While the VLA continuously executes actions, S$^2$Ctrl employs an independent VLM for asynchronous lookahead reasoning and a lightweight Cross-Temporal Semantic Alignm...
  </details>

- **2026-12-28** — Dmitrii Korotaev, Ilya Rogatov, Mikhail Sadovskiy et al. — [Safety Doesn't Translate: Cross-Lingual Safety Degradation in VLM-Controlled Robots](http://arxiv.org/abs/2612.44887v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) increasingly serve as planners for embodied agents, translating natural language into physical actions, yet their safety is developed and evaluated almost exclusively in English. For an embodied agent a verbal refusal is not enough: BadRobot showed that a model can refuse a harmful request in words while still emitting the actions that carry it out. Whether action-level safety holds up across languages remains unexplored. We present SDT-Bench, the first image-ground...
  </details>

- **2026-12-28** — Mikhail Seleznyov, Gleb Knyshev, Elena Tutubalina — [Open Judges for Emergent Misalignment: Towards Cost-Efficient, Reproducible Evaluation](http://arxiv.org/abs/2612.44868v1)
  <details><summary>📄 Abstract</summary>
  Emergent misalignment (EM) is a recently discovered phenomenon in which exposing an aligned large language model (LLM) to a narrow set of harmful examples (via fine-tuning or in-context learning) induces broadly misaligned behaviour far beyond the source domain. The de-facto EM evaluation protocol relies on a proprietary LLM judge (most often GPT-4o). This makes the assessment costly and poorly reproducible. To address this limitation, we screen seven open-weight LLMs as candidate judges and fin...
  </details>

- **2026-12-28** — Yuming Lu, Duo Zhou, Lanran Fang et al. — [Where the Policy Moves Matters: Capability Preservation via Cumulative Fisher Protection in Post-Training](http://arxiv.org/abs/2612.44069v1)
  <details><summary>📄 Abstract</summary>
  Post-training can improve a language model's performance on a target task while degrading previously acquired capabilities. A natural approach to mitigating such degradation is to constrain the model's deviation from its initial parameters. We show, however, that a model can move substantially farther from initialization and still retain more of its original capabilities. The key is to control not only how far the model moves, but also in which directions it moves. To this end, we introduce Cumu...
  </details>

- **2026-12-28** — Zhenyu Peng, Tingting Wang, Xingxuan Zhang et al. — [RTS-Bench for Measuring Repeatability and Transfer After First Success in Open-Weight LLMs](http://arxiv.org/abs/2612.45009v1)
  <details><summary>📄 Abstract</summary>
  How much does a note saved at first success help a frozen language model solve the problem again or handle a variant? RTS-Bench clears history before each trial and randomizes memory interventions at the same solved checkpoint. Task-specific notes improve five-trial repeatability over length-matched shuffled notes on two Qwen models; the pooled Phi-4-mini estimate is inconclusive. On a shared roster, neither Qwen model shows a Holm-adjusted advantage over shuffle for failure-only Reflexion, froz...
  </details>

- **2026-12-28** — David Glushkov — [Operations on concepts and their readers, Part 1: Compressing a representation or cutting its reader](http://arxiv.org/abs/2612.44393v1)
  <details><summary>📄 Abstract</summary>
  Two language model edits with similar refusal rates can differ in how they use an internal signal. We set a projection of the residual state to the midpoint between the mean levels for harmless and harmful prompts. On Qwen4-35B-A3B, a judge or a strict phrase list flags 8 and 7 replies out of 100 for two low-rank adapters, compared with 90 for the base. The intervention test uses 100 other harmful prompts and a different label set. The first adapter, Q4, compresses the projection, and setting it...
  </details>

- **2026-12-27** — Angana Borah, Edward Ajayi, Rada Mihalcea — [From Favor to Influence: Reciprocity in LLM Decision-Making](http://arxiv.org/abs/2612.43661v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) are increasingly used in extended interactions and multiagent settings, where they exchange information, provide advice, and jointly make decisions. This raises the possibility that prior interaction history may bias later choices. We study reciprocity in LLMs, whether an agent preferentially favors an actor who previously provided an unrelated benefit. Across twelve models, we replicate a classic reciprocity paradigm from social science, with 8/12 models showing sig...
  </details>

- **2026-12-27** — Harethah Abu Shairah, Shahad Alghannam, Lama Alsaif et al. — [AraGuard: Culturally-Aware Arabic Safety Alignment Dataset and Guard Model](http://arxiv.org/abs/2612.43401v1)
  <details><summary>📄 Abstract</summary>
  LLM based Guard Models are increasingly becoming a standard component for content moderation and text safety classification. As the adoption and deployment of LLMs continue to grow, the importance of robust guard models also increases. However, support for the Arabic language remains limited, both in terms of safety-oriented datasets and guard models. To address this gap, we release an open-weight bilingual (Arabic-English) guard model built on Gemma-4-E4B. To facilitate the training of such mod...
  </details>

- **2026-12-27** — Naresh Tiwari — [AgentOS Governance: Approval, Scope, and Kill-Switch Architecture for Autonomous AI Agents in Regulated Finance](http://arxiv.org/abs/2612.43320v1)
  <details><summary>📄 Abstract</summary>
  Autonomous AI agents act: tool calls convert model error or manipulation into operational and financial consequences, so governance must mediate every proposed action before execution. We present an AgentOS architecture of scope (deterministic least-privilege authorisation envelope), approval (human gate above impact thresholds), and an out-of-band kill switch. In a labelled simulation of 40,000 proposed actions across 2,000 sessions, scope alone blocked 57.1% of harmful actions while completing...
  </details>

- **2026-12-24** — Muchan Deng, Xiaoyu Zhang, Shuai Wang et al. — [Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](http://arxiv.org/abs/2612.41397v1)
  <details><summary>📄 Abstract</summary>
  A pluggable LLM agent harness extends its capabilities with third-party components from different carriers, namely skills, memory, and MCP tools. Prior work has proposed defenses for such components, but most apply to a single carrier. In this paper, we reveal cross-carrier composition attacks, a new class of threats in which two modified components from different carriers each pass their own security review and cause no violation individually, yet violate a security boundary when used together ...
  </details>

- **2026-12-24** — Woo Seob Sim, Yu Rang Park — [Recorded scores allow activation-based safety monitors to be maintained across language model updates](http://arxiv.org/abs/2612.40172v1)
  <details><summary>📄 Abstract</summary>
  Activation-based safety monitors use a language model's hidden states to assign each prompt a harmfulness score. Because fine-tuning and editing can alter these representations, deployed monitors may require adaptation. Prior studies explored retraining with labeled prompts and activation realignment using the original model or its stored activations. We introduce Archive Porting (ArcPort), which uses logged prompts and their scores, without the original model or its activations, to select a lay...
  </details>

- **2026-12-24** — Yifan He, Rui Su, Feng Lv et al. — [Why Do So Few Tokens Suffice for On-Policy Distillation? A Gradient-Based Analysis](http://arxiv.org/abs/2612.40441v1)
  <details><summary>📄 Abstract</summary>
  On-policy distillation (OPD) provides feedback on every student-generated token, yet recent work shows that a small fraction can suffice. Why does sparse supervision work? Using distinct teacher-student pairs for mathematical reasoning, code generation, and function calling, we find that dense supervision yields a surprisingly concentrated learning signal. On average, the top 5% of tokens by gradient norm account for over 90% of the net projection, which holds across tasks and training stages. T...
  </details>

- **2026-12-24** — Mirae Kim, Seonghun Jeong, Youngjun Kwak et al. — [FinDecide: Evaluating Decision Models for Korean Financial AI Services](http://arxiv.org/abs/2612.40210v1)
  <details><summary>📄 Abstract</summary>
  We present FinDecide, a systematic evaluation of decision models for Korean financial AI services. Despite the explosive growth of decision models, their capabilities and practical applicability in the Korean financial domain remain underexplored. FinDecide covers 12 datasets, eight of which were developed by KakaoBank's Financial Tech Lab, across 21 experimental settings. The evaluation spans both financial AI applications and their supporting tasks, such as smishing detection, retrieval qualit...
  </details>

- **2026-12-23** — Akbir Khan — [Safe Automated Research](http://arxiv.org/abs/2612.39815v1)
  <details><summary>📄 Abstract</summary>
  As AI systems approach human-level capabilities in reasoning and problem-solving, we face an unprecedented opportunity: the automation of alignment research. This thesis reframes the superalignment problem from controlling superintelligence to creating trustworthy automated research assistants who can work thousands of hours on alignment problems. The key insight is that solving this more immediate challenge enables us to multiply our research capacity by orders of magnitude, transforming our ab...
  </details>

- **2026-12-23** — Dieudonné Zirhumanana Balike — [A species-based optimal control for a biofilm free-boundary problem](http://arxiv.org/abs/2612.39904v1)
  <details><summary>📄 Abstract</summary>
  We study the optimal control of a three-species Wanner-Gujer biofilm model with three dissolved substrates, in the absence of attachment and detachment. The controls act through the dynamic boundary conditions and represent either the influent substrate concentrations or the reactor dilution rate. By transforming the free-boundary problem into a fixed-domain system, we establish well-posedness, bounds on the biofilm thickness, and existence of optimal controls. We derive the sensitivity and adjo...
  </details>


### 📂 red-teaming
*红队测试 / Red Teaming* — 4 papers

- **2026-12-28** — Xinping Lei, Kefan Yu, Jiajun Shi et al. — [EvilBench:Benchmarking Autonomous Red-Team Agents on Real-World Business Consequences](http://arxiv.org/abs/2612.45258v1)
  <details><summary>📄 Abstract</summary>
  Can autonomous red-team agents translate technical compromise into concrete business consequences? An agent may modify a supplier's bank details yet fail to redirect a single payment because it misunderstands the organization's settlement rules. Achieving such outcomes requires joint reasoning about technical dependencies and business dependencies. We introduce EvilBench, an enterprise red-team benchmark comprising 80 tasks across 78 real-world software products and 172 distinct CVEs. Given a hi...
  </details>

- **2026-12-28** — Madhur Jindal — [Gibberish Detector: High-Accuracy Text Classification Model](http://arxiv.org/abs/2612.44778v1)
  <details><summary>📄 Abstract</summary>
  Before the generative AI era, Gibberish Detector was built to keep gibberish out of conversational chatbots. Its use has since grown far beyond anything it was built for. Meant to check what people type, this small classifier has over 12 million downloads and today judges what language models write. In red teaming, it steers attacking models towards readable prompts; in machine unlearning, it measures fluency after models are made to forget, often without being named. Neither role was expected. ...
  </details>

- **2026-12-28** — Tengyun Ma, Yihao Zhang, Hangsheng Zhang et al. — [Polyphony: Recursive Self-Improvement for Agent Red-Teaming](http://arxiv.org/abs/2612.44660v1)
  <details><summary>📄 Abstract</summary>
  An automated red team can build a library of successful tests without ever producing one program that reproduces them together. We present Polyphony, a recursive self-improvement framework for agent red-teaming in real interactive environments, where safety failures alter system state and cause tangible harm. Driven by execution-grounded environment feedback, Polyphony jointly evolves the red-team agent system itself, covering both its runtime harness and its attack strategies. It decouples expl...
  </details>

- **2026-12-23** — Goran Piskachev, Christophe Dupuy, Yao Ma — [A Policy-Driven Automated Red-Teaming Framework for Large Language Models](http://arxiv.org/abs/2612.39937v1)
  <details><summary>📄 Abstract</summary>
  Automated red-teaming is essential for LLM safety, yet most existing methods cover only part of the path from a safety policy to an attack and its assessment, which makes methods hard to compare. We introduce the Policy-driven Automated Red-teaming Framework (PARF), which defines automated red-teaming in four stages: objective generation, prompt generation, attack construction, and response assessment. Each method is assigned to the stage it implements and compared while the other stages stay fi...
  </details>


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 54 papers

- **2026-12-28** — Suyu Zhang, Pengtao Ma, Jinlin Yu et al. — [RoPE-Filter: Identifying Long-Range Dependencies for Long-Context Data Selection](http://arxiv.org/abs/2612.45342v1)
  <details><summary>📄 Abstract</summary>
  Long-context modeling is a core capability of large language models. Continued pretraining on long-context data is a standard approach for extending model context windows. Effective long-context extension requires data with strong long-range dependencies, but simply increasing the length of training sequences does not reliably improve long-context capabilities. In this work, we introduce the Frequency-band Selection Gain (FSG), a distance-resolved measure that quantifies how individual RoPE freq...
  </details>

- **2026-12-28** — Weirong Chen, Duncan Frost, Henry Howard-Jenkins et al. — [Kinvas: Grounding World Action Models with Kinematic Canvases](http://arxiv.org/abs/2612.44926v1)
  <details><summary>📄 Abstract</summary>
  World action models (WAMs) predict future observations alongside the actions that induce them, yet they typically learn joint-to-pixel mappings purely from appearance without explicit 3D spatial grounding. A robot, however, already knows its own kinematics, and its camera parameters can be readily calibrated. We introduce Kinvas-WAM, which exploits this self-knowledge by rendering the robot's geometry and camera viewing rays into image space as a kinematic canvas, predicted jointly with future o...
  </details>

- **2026-12-28** — Filippo Valdettaro, I. Shavindra Jayasekera, Kelly W. Zhang et al. — [Implicit Thompson Sampling via Imagined Rewards](http://arxiv.org/abs/2612.44909v1)
  <details><summary>📄 Abstract</summary>
  Thompson sampling (TS) is an efficient algorithm for addressing the exploration-exploitation trade-off in sequential decision-making. However, its application to modern auto-regressive predictive models (e.g., LLMs and TabPFN) is limited, since it requires sampling from the posterior of an \emph{explicit} Bayesian model. To address this challenge, we propose Imagined Reward Thompson Sampling (IRTS) as a family of TS-style algorithms, based on the insight that in-context learning with autoregress...
  </details>

- **2026-12-28** — Yi Ding — [Spatially linear non-Hermitian modulation drives far-field temporal pulse bifurcation](http://arxiv.org/abs/2612.44866v1)
  <details><summary>📄 Abstract</summary>
  We advance a general theory for temporal pulse bifurcation within the first-order Born approximation by exploiting a momentum-space operator structure implicit in spatially linear non-Hermitian modulation of an arbitrary background scattering potential. We show that this modulation induces a background-independent, second-order differential operator acting on the 6D spatial Fourier transform of the unmodulated potential correlation. Its mean- and difference-momentum components can reshape the di...
  </details>

- **2026-12-28** — Carson Yu Liu, Jun Cheng, Steve F. Shu — [SPLICE-Ptycho: Saturation-Aware Partitioned Lag-Intensity Correlation Encoding for Ptychographic Image Reconstruction](http://arxiv.org/abs/2612.44864v1)
  <details><summary>📄 Abstract</summary>
  Direct ptychographic networks commonly treat each diffraction pattern as an image. They receive raw counts, or counts under one global intensity transform, on a single intensity scale. A diffraction pattern, however, is a reciprocal-space measurement. Its detector position encodes the scattering angle, and its inverse Fourier transform is the exit-wave autocorrelation. Its weak high-angle scattering is also orders of magnitude less intense than its bright central disk. To exploit this structure,...
  </details>

- **2026-12-28** — Qi Liu, He Zhang, Yujun Wang et al. — [AutoArsenal: Automating the Repair and Verification of In-the-Wild RCE Exploits](http://arxiv.org/abs/2612.44828v1)
  <details><summary>📄 Abstract</summary>
  Public code repositories host a large collection of in-the-wild exploits for disclosed vulnerabilities, but availability does not imply usability. These scripts are often unverified and fail because their target environments are missing, their dependencies are undocumented, or their code contains logic defects. Recovering a functional exploit therefore requires reconstructing the vulnerable target, diagnosing failures through execution, repairing the script, and verifying its effect independentl...
  </details>

- **2026-12-28** — Abdelaziz Amara Korba, Raja Wasseem Anwar — [TinyCAN-LLM: A Lightweight Language Model Framework for CAN Bus Intrusion Detection in Internet of Vehicles](http://arxiv.org/abs/2612.44823v1)
  <details><summary>📄 Abstract</summary>
  The Internet of Vehicles (IoV) relies on secure invehicle and vehicle-to-infrastructure communication to support connected vehicular services. However, the Controller Area Network (CAN) bus remains vulnerable to cyberattacks that can compromise the reliability of vehicular operations. Although conventional machine learning models have been widely used for CAN bus intrusion detection, most existing approaches process CAN records as independent numerical samples, limiting their ability to explicit...
  </details>

- **2026-12-28** — Jungwoo Kim, Mirian Hipolito Garcia, Daniel Madrigal Diaz et al. — [Efficient Serving of LLM Agents on MoE Models](http://arxiv.org/abs/2612.44757v1)
  <details><summary>📄 Abstract</summary>
  With the widespread adoption of LLM agents, cloud inference engines increasingly serve agentic workflows on Mixture-of-Experts (MoE) models. However, since prior work addresses agentic workflows and MoE serving optimization separately, serving systems typically handle their bottleneck of expert data movement without exploiting higher-level agentic workflow behavior. We introduce the slice, an abstraction of an LLM request's role in an agentic workflow, and show that each slice prefers to activat...
  </details>

- **2026-12-28** — Fabio Rovai, Stylianos Kampakis, Tejasva Gupta — [When is a verification gate safe? An exact characterisation, an extraction floor and a gate with a proved checker for pre-output verification of language-model agents](http://arxiv.org/abs/2612.44719v1)
  <details><summary>📄 Abstract</summary>
  A pre output verification gate releases a language model output only if it passes verification. This report concludes Phase 1 of Innovate UK project 10207012 and presents three results.   First, we prove in Rocq that a gate guarantees session consistency against every generator if and only if its verifier is sound on every reachable history. A single false acceptance is an exploit, and average precision cannot establish this guarantee.   Second, we establish an upper bound for detectors that mus...
  </details>

- **2026-12-28** — Yang Wei, Haoyu Huang, Yisen Gao et al. — [QCover: Coverage-Guaranteed Query Synthesis for Knowledge Self-Improvement](http://arxiv.org/abs/2612.44536v1)
  <details><summary>📄 Abstract</summary>
  Knowledge bases (KBs), such as knowledge graphs, ground large language models (LLMs) in knowledge beyond their parameters for retrieval-augmented generation and agent memory. Yet LLM-constructed KBs contain defects such as missing and incorrect facts, which persist and degrade downstream performance. Source-checking refiners do little for downstream use, while those that target downstream use depend on external queries, which are scarce, cover only part of the KB, and are seldom written to expos...
  </details>

- **2026-12-28** — George Papadopoulos, Vaios Konstantopoulos, Piyabhum Chaysri et al. — [Stepwise Lagrangian Policy Optimization with Safety Constraints](http://arxiv.org/abs/2612.44479v1)
  <details><summary>📄 Abstract</summary>
  To address the major challenges regarding agents' safe behavior, safe Reinforcement Learning (RL) algorithms take a data-driven approach, following the known exploration-exploitation paradigm. This allows agents to learn and adapt effectively without prior knowledge of dynamics. This work aims to leverage the ability of model-free RL methods via primal-dual methods to find safe and optimal policies. In doing so, it formalizes a stepwise Lagrangian method with a $λ$ multiplier function optimized ...
  </details>

- **2026-12-28** — Wenyu Liang, Zesong Fei, Xinyi Wang et al. — [Task-Driven Collaborative Inference for Remote Sensing Foundation Models in LEO Satellite Networks](http://arxiv.org/abs/2612.44357v1)
  <details><summary>📄 Abstract</summary>
  Remote sensing foundation models offer new opportunities for intelligent Earth observation, yet their substantial computing and communication demands pose challenges to timely inference in low-Earth-orbit(LEO) satellite networks. In this article, we present a task-driven collaborative inference(TDCI) framework that exploits distributed computing resources across multiple satellites. By exploiting redundancy in intermediate representations, the framework adapts the degree of token merging to task...
  </details>

- **2026-12-28** — Yan Wang, Zhuohan Xie, Yuechen Jiang et al. — [Overview of the FinReason Cup 2026 Task 3: Financial Audit Verification](http://arxiv.org/abs/2612.44260v1)
  <details><summary>📄 Abstract</summary>
  Task 3 of the FinReason Cup 2026 evaluates financial audit verification: systems must recover a reported value from a full XBRL filing and compute the value implied by its relationships, without an explicit data-quality rule label. We constructed disjoint Development and Test sets of 680 cases each from FINAUDITING, splitting by company, and evaluated submissions with a frozen LLM judge that distinguishes structural, extraction and calculation errors. 23 teams submitted 79 accepted Test files; P...
  </details>

- **2026-12-27** — Gaoyuan Du, Nasir U. Eisty, Siwei Cui et al. — [Do LLM Vulnerability Detection Agents Respond to Retrieved Evidence? A Counterfactual Audit with TrustLens](http://arxiv.org/abs/2612.43901v1)
  <details><summary>📄 Abstract</summary>
  Context: Large language model (LLM) vulnerability detection agents read repository code before judging whether it is vulnerable. Objective: We test whether their verdicts respond to the recorded defect, the vulnerability an official fix removed. Method: TrustLens audits read-only agents on vulnerable/patched program pairs, logs the code they read, and locates findings to separate responses to that defect from alarms (vulnerable verdicts) about other code. We audit 14 models on C/C++ function-sli...
  </details>

- **2026-12-27** — Ioana Simion, Mohammadreza Salehi, Shashanka Venkataramanan et al. — [3DPoV: Improving 3D understanding via Patch Ordering on Videos](http://arxiv.org/abs/2612.43730v1)
  <details><summary>📄 Abstract</summary>
  Visual foundation models have achieved remarkable progress in scale and versatility, yet understanding the 3D world remains a fundamental challenge. While 2D images contain cues about 3D structure that humans readily interpret, deep models often fail to exploit them, underperforming on tasks such as multiview semantic consistency--crucial for applications including robotics and autonomous driving. We propose a self-supervised approach to enhance the 3D understanding of vision foundation models b...
  </details>

- **2026-12-27** — Shuichiro Ozawa, Izumi Takahara, Teruyasu Mizoguchi — [Escaping Exploitation by Enforcing Exploration in LLM Agents for Materials Discovery](http://arxiv.org/abs/2612.43635v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents propose candidates in scientific discovery, learning from the history of their proposals and evaluations. However, LLMs tend to under-explore: proposals stay close to past candidates, and prompts encouraging exploration have reportedly left exploration metrics unchanged. Here, we test how explicit instructions to explore or exploit shape candidate proposals in a solid-electrolyte search starting from Li$_{10}$GeP$_2$S$_{12}$ (LGPS). Across three frontier models,...
  </details>

- **2026-12-27** — Xuanhao Luo, Dongming Wu, Zhizhen Li et al. — [Reshaping the Network Data Lifecycle with Generative AI](http://arxiv.org/abs/2612.43599v1)
  <details><summary>📄 Abstract</summary>
  The growing volume, heterogeneity, and dynamics of network data pose fundamental challenges to data availability, efficiency, and utility in next-generation communication systems. This article presents a data-centric perspective on generative artificial intelligence (GenAI) for networking, organized around three interconnected stages of the network data lifecycle: augmentation, compression, and autonomous analysis. For data augmentation, conditional generative models reconstruct radio environmen...
  </details>

- **2026-12-27** — Ruohong Liu, Xuan He, Yuxin Pan et al. — [LEAP: LLM-Empowered Adaptive Portfolio Discovery for Instance-Aware MILP Configuration](http://arxiv.org/abs/2612.43510v1)
  <details><summary>📄 Abstract</summary>
  We study instance-aware solver configuration for mixed-integer linear programs (MILPs). Modern MILP solvers expose numerous tunable parameters, and different instances within the same problem family can benefit from different configurations. Portfolio-based approaches exploit this variation by discovering a set of complementary configurations in advance and selecting an appropriate configuration from this portfolio for each new instance. However, portfolio discovery requires expensive solver eva...
  </details>

- **2026-12-27** — Chenye Lin, Dong Cheng — [Multiband Signal Reconstruction under Flexible MIMO Sampling with Error and Stability Analysis](http://arxiv.org/abs/2612.43445v1)
  <details><summary>📄 Abstract</summary>
  This paper presents a unified framework for periodically nonuniform multiple-input multiple-output (MIMO) sampling and reconstruction of multiband input signals in the fractional Fourier transform (FrFT) domain. We derive a closed-form reconstruction formula that recovers the input FrFT spectra directly from discrete time FrFT (DTFrFT) measurements. By exploiting the relationship between the DTFrFT and the FrFT, together with the convolution property, we derive a relaxed sampling condition for p...
  </details>

- **2026-12-27** — Bingzhe Zhou, Zenan Li, Yuan Yao et al. — [Structural Specialization for Nonlinear Real Arithmetic Constraint Solving](http://arxiv.org/abs/2612.43425v1)
  <details><summary>📄 Abstract</summary>
  Quantifier-free nonlinear real arithmetic (QF_NRA) arises in many application domains including program analysis and verification, and efficiently solving QF_NRA formulas remains challenging. Although modern SMT solvers have attempted to avoid exhaustive algebraic decomposition, they may still require expensive general-purpose nonlinear reasoning. However, the algebraic reasoning required to decide a formula is not determined by its nonlinear syntax alone. We present STEERER, which exploits poly...
  </details>

- **2026-12-27** — Huibing Dong, David H. C. Du — [FloodGate: Request Reordering and Throttled Admission for Offline LLM Batch Inference](http://arxiv.org/abs/2612.43420v1)
  <details><summary>📄 Abstract</summary>
  Offline LLM batch jobs, such as synthetic data generation, model evaluation, and distillation, submit all their requests at once and care only about throughput, yet engines such as vLLM schedule them with mechanisms built for online serving: first-come-first-served admission, latency-tuned scheduler knobs, and preemption only after the KV cache overflows. We uncover two costs of this mismatch. The admission order leaves sparse pure-decode steps whose arithmetic intensity (AI) is two orders of ma...
  </details>

- **2026-12-27** — Het Riteshkumar Shah, Dhruv Sharma, Arun Balaji Buduru et al. — [FACET: Leveraging Bidirectional Program Slicing and LLMs for Vulnerability Detection](http://arxiv.org/abs/2612.43345v1)
  <details><summary>📄 Abstract</summary>
  Vulnerability detection in C/C++ code is difficult because vulnerabilities often arise from data-flow and control-flow relationships spanning multiple locations rather than individual statements. While LLMs show promise due to their ability to capture higher-level semantics, existing LLM-based approaches operate on raw function text, forcing models to implicitly infer vulnerability-relevant dependency chains within large, noisy contexts, a limitation that is especially acute on benchmarks like P...
  </details>

- **2026-12-27** — Heyu Chen, Junkang Wu, Guoqing Hu et al. — [Mitigating Reward Hacking in LLM-based Recommendation: A Preference Optimization Approach](http://arxiv.org/abs/2612.43339v1)
  <details><summary>📄 Abstract</summary>
  Post-training adaptation has become the central paradigm for leveraging large language models (LLMs) in recommendation. While recent preference optimization methods, such as Direct Preference Optimization (DPO), enhance pairwise preference discrimination, they remain vulnerable to reward hacking: models exploit imperfections in reward signals, leading to inflated training metrics without genuine recommendation gains. We analyze this issue from a gradient perspective and formalize the concept of ...
  </details>

- **2026-12-26** — Faisal Ahmed — [ViT-TDA: Topology-Aware Token Fusion in Vision Transformers for Retinal Disease Classification](http://arxiv.org/abs/2612.42992v1)
  <details><summary>📄 Abstract</summary>
  Retinal diseases such as diabetic retinopathy (DR) and age-related macular degeneration (AMD) are major causes of visual impairment, highlighting the need for accurate and reliable automated diagnostic systems. Although Vision Transformers (ViTs) capture global image representations, they may not fully exploit complementary structural information encoded by topological descriptors. To address this limitation, we propose ViT-TDA, a topology-aware Vision Transformer framework that integrates Topol...
  </details>

- **2026-12-26** — Yi Zhang, Wenli Li, Haiyan Fan et al. — [Cross-Scene Vector Radiomap Prediction via Flow Matching over Scatterer Parameters](http://arxiv.org/abs/2612.42929v1)
  <details><summary>📄 Abstract</summary>
  A transmitter at a new site can excite scattering modes that were barely observable during measurement. We study when measurements at existing sites suffice to predict the complex vector scattered field under new illuminations. Using a coupled vector spherical wave model, we show that the target field is predictable to first order precisely when scene perturbations invisible on the measured links also leave the target links unchanged. Even under multiple scattering, the field perturbation induce...
  </details>

- **2026-12-26** — Zhengtao Gui, Jingyi Guo, Weining Shen — [Pair, Freeze, Correct: Auditing Model Updates with Few Reference Labels](http://arxiv.org/abs/2612.42867v1)
  <details><summary>📄 Abstract</summary>
  Evaluating a model update means estimating the performance change between the old and new versions. Reference labels are costly, so a small sample receives them while a cheap proxy scores all responses. Applying single-system methods separately to each version and subtracting the estimates splits the budget and ignores that both versions answer the same prompts. Paired estimators exploit this dependence but leave open which pairs to label. We propose pair-freeze-correct: it stratifies response p...
  </details>

- **2026-12-24** — Mingzhi Zhang, Weijian Luo, Tianyang Hu et al. — [CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps](http://arxiv.org/abs/2612.41338v1)
  <details><summary>📄 Abstract</summary>
  Continuous diffusion language models (CDLMs) offer a promising approach to parallel text generation through iterative denoising. At inference time, a sampler turns the model's predictions into text, typically by simulating a probability-flow ODE. However, even accurate integration can produce incompatible combinations of individually plausible tokens when the model underestimates their dependence. We introduce CDLM-Solver, a training-free sampler that produces significantly better text from the ...
  </details>

- **2026-12-24** — Tiziano Tezze, Alessandro Farinelli, Alberto Castellini — [RL4BEM: a Reinforcement Learning Framework for Building Energy Management](http://arxiv.org/abs/2612.41278v1)
  <details><summary>📄 Abstract</summary>
  Hybrid energy systems, such as multi-source heat pumps, can improve HVAC and Building Energy Management (BEM) efficiency by exploiting renewable energy sources. However, their availability may depend on several variable conditions, such as weather, which introduce substantial uncertainty. Reinforcement Learning (RL) can address this challenge by learning adaptive control policies that respond to changing operating conditions while improving occupant comfort and reducing energy and maintenance co...
  </details>

- **2026-12-24** — Recep Kerem Çelik, Can Göloğlu — [Beyond Full Rank: Jacobian Volume Inversion in Gaussianized JEPAs](http://arxiv.org/abs/2612.41268v1)
  <details><summary>📄 Abstract</summary>
  Joint-embedding models such as LeJEPA train an encoder to map data to a standard Gaussian while giving augmented views the same embedding. If an invertible encoder met the Gaussian goal exactly, the volume change measured by its Jacobian would track data density. JEPA-SCORE exploits this link, using the Jacobian log-volume as a zero-shot density score, e.g. for out-of-distribution (OOD) detection. We show the score can rank inputs backwards even when embeddings look healthy. On FashionMNIST and ...
  </details>

- **2026-12-24** — Stéphane Vinet, Yujie Zhang, Thomas Jennewein — [An ancilla-assisted framework for frequency-encoded quantum information processing](http://arxiv.org/abs/2612.41202v1)
  <details><summary>📄 Abstract</summary>
  Frequency-encoded photonic systems offer a natural route to high-dimensional quantum information processing, but measurements of coherence between frequency bins often require fast modulation or time-resolved detection, together with a stable timing reference to avoid effective dephasing in the frequency-bin basis. In this work, we develop an ancilla-assisted framework for dephasing-free frequency measurements, in which the measurement is programmed by a reference optical field that shares the s...
  </details>

- **2026-12-24** — Lipu Zhou, Yaoyun Kang, Shengkai Sun et al. — [AdaFF-SLAM: Dense Monocular SLAM with Adaptive Feed-forward Mapping](http://arxiv.org/abs/2612.41073v1)
  <details><summary>📄 Abstract</summary>
  Dense monocular simultaneous localization and mapping (SLAM) is a fundamental problem in robotics. Recent advances in feed-forward models (FFMs) have demonstrated remarkable capabilities in dense geometric reconstruction, opening up new possibilities for dense monocular SLAM. Typically, existing methods sequentially apply pre-trained FFMs to arriving images. The domain gap between training data and target scenes may degrade geometric prediction accuracy, while discrepancies across successive pre...
  </details>

- **2026-12-24** — Jinghao An, Yihuai Xu, Yongwei Wang et al. — [Proxy-Robust Training-free Detection of LLM-Generated Text via Calibrated Neuron-Level Evidence](http://arxiv.org/abs/2612.40944v1)
  <details><summary>📄 Abstract</summary>
  Reliable detection of LLM-generated text is increasingly important for mitigating misinformation, academic misconduct, and other integrity risks. In black-box settings, training-free detectors typically adopt an accessible LLM as a proxy to score a text with its probability sequence or representations derived from the proxy. However, probability-based evidence can vary sharply with selected proxy LLMs, while existing representation-based methods aggregate entire hidden layers and thereby entangl...
  </details>

- **2026-12-24** — Guilong Li, Qionghua Liao, Yihong Tang et al. — [Thinking with Metacognition: Rebalanced Exploration-Exploitation in LLMs](http://arxiv.org/abs/2612.40806v1)
  <details><summary>📄 Abstract</summary>
  Even with recent advances in reasoning capabilities, large language models (LLMs) often exhibit greedy behavior when faced with the exploration$\unicode{x2013}$exploitation (EE) dilemma, prematurely committing to the option with the highest estimated value despite substantial remaining uncertainty. To investigate the underlying mechanisms, we adapt a computational model to quantify LLM choice behavior across three bandit settings with human reference. Across ten LLMs, we find that markedly great...
  </details>

- **2026-12-24** — Kaixuan Li, Yixiang Chen — [Triangulating SAST False Positives and Rule Defects through Semantic Consistency Checking](http://arxiv.org/abs/2612.40696v1)
  <details><summary>📄 Abstract</summary>
  False positives are the dominant barrier to the adoption of Static Application Security Testing (SAST). Most warning-confirmation methods judge the flagged code in isolation, which entangles two questions at different scopes: whether this warning is false, and whether its rule is well-designed. Disentangling them lets a method explain why a warning fires and surface the rule defects behind systematic false positives.   We recast SAST warning confirmation as structured semantic triangulation via ...
  </details>

- **2026-12-24** — Chaofan Ma, Jiale Cao, Jin Xie et al. — [EQ-ICS: Efficient and High-Quality Training-Free In-Context Segmentation](http://arxiv.org/abs/2612.40684v1)
  <details><summary>📄 Abstract</summary>
  In-context segmentation (ICS) aims to segment a specified concept in a target image according to an annotated reference example. To improve segmentation performance, existing training-free methods usually combine vision foundation model with an additional heavy segmentor SAM or complex clustering and aggregation pipeline. In this paper, we propose an efficient and high-quality training-free framework, named EQ-ICS, which does not require such heavy or complex processing by exploiting intrinsic f...
  </details>

- **2026-12-24** — Diego Vela Calcerrada, Jesus Bautista Villar, Jose Hinojosa Hidalgo et al. — [Distributed Guidance for the Coordination of Fixed-Wing Drones on Elliptic Paths](http://arxiv.org/abs/2612.40599v1)
  <details><summary>📄 Abstract</summary>
  This paper addresses the distributed coordination of fixed-wing drones flying at constant, and possibly heterogeneous, speeds along elliptic paths. Because such platforms cruise at a speed fixed by their aerodynamics in order to be energy efficient, the parametric velocity along the path---the quantity all agents must share for a formation to be invariant---cannot be regulated by acting on the speed itself. We regulate it instead by deforming the tracked path: an agent running ahead of its neigh...
  </details>

- **2026-12-24** — Yogesh Wadadekar — [Artificial Intelligence (AI) Technologies for Next-Generation Radio Astronomy](http://arxiv.org/abs/2612.40552v1)
  <details><summary>📄 Abstract</summary>
  Next-generation radio observatories such as the Square Kilometre Array Observatory (SKAO) combine unprecedented instrumental complexity with data rates measured in terabytes per second. The software stacks that control these arrays, the operations teams that run them, and the scientific workflows that exploit their data are all approaching the limits of what conventional human-scale practice can sustain. This paper argues that recent advances in artificial intelligence -- reasoning-capable large...
  </details>

- **2026-12-24** — Yancheng Mo, Jialu Zhang, Hao Wu et al. — [Shape-and-Boundary-Aware Mamba with Multi-Phase Dynamic Scanning for Diffuse Chorioretinal Atrophy Lesion Segmentation](http://arxiv.org/abs/2612.40491v1)
  <details><summary>📄 Abstract</summary>
  Accurate and reliable segmentation of diffuse chorioretinal atrophy (DCA) lesions from fundus images is crucial for the diagnosis and progression tracking of myopic maculopathy. However, the uncertain shapes intertwined with ambiguous boundaries of DCA lesions present significant challenges for mainstream deep segmentation networks, e.g., Transformer-based architectures. To address these two challenges, this paper proposes a novel Shape-and-Boundary-Aware Mamba (SBA-Mamba) network to segment DCA...
  </details>

- **2026-12-24** — Zhangjie Peng, Zhaotian Liu, Cunhua Pan et al. — [Performance Analysis of Cooperative Integrated Sensing and Communication in Heterogeneous Networks with Matern Cluster Deployment](http://arxiv.org/abs/2612.40425v1)
  <details><summary>📄 Abstract</summary>
  This paper investigates cooperative integrated sensing and communication (ISAC) in heterogeneous networks (HetNets). Macro base stations (MBSs) follow a homogeneous Poisson point process (HPPP), while small base stations (SBSs) follow a Matérn cluster process (MCP). A stochastic geometry-based framework is developed to characterize the average data rate and the radar information rate in both hotspot and non-hotspot regions. Approximate analytical expressions are derived by exploiting conditional...
  </details>

- **2026-12-24** — Ethan Chen, Frank Yang, Jiwon Chang et al. — [PercepTune: Human-Perception-Guided Code Search for Graphics Programming](http://arxiv.org/abs/2612.40376v1)
  <details><summary>📄 Abstract</summary>
  Graphics rendering is computationally expensive, particularly on resource-constrained devices. Exploiting human visual perception can reduce rendering cost with minimal perceptual quality loss. However, discovering effective optimizations requires navigating a vast design space of rendering algorithms, program structures, and tunable parameters, making manual exploration impractical.   We present PercepTune, a human-in-the-loop code search system that discovers graphics programs along the latenc...
  </details>

- **2026-12-24** — Tianyi Ma, Xinyi Xu, Xurui Li et al. — [AnomalyPruning: Crop-Adaptive and Attention-Distilled Token Pruning for Industrial Anomaly Detection with Large Multimodal Models](http://arxiv.org/abs/2612.40326v1)
  <details><summary>📄 Abstract</summary>
  Large multimodal models for industrial anomaly detection use high-resolution multi-crop inputs to capture global structure and local details. However, the additional visual tokens substantially increase computational cost. Existing pruning methods exploit relationships among visual tokens or LLM attention. Yet uniform pruning across crops may discard anomaly evidence, and shallow attention can be affected by positional bias. We propose AnomalyPruning, a two-stage visual token pruning framework t...
  </details>

- **2026-12-24** — Lijinghua Zhang, Sixing Lu, Ge Li et al. — [Data-Centric Reward Model Debiasing via Annotation Auditing](http://arxiv.org/abs/2612.40318v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning from human feedback relies on reward models trained on annotated responses to capture preferences, but the annotations may systematically overemphasize superficial attributes such as response length or formatting. Such biases can propagate into learned rewards and contribute to reward hacking. While multi-aspect feedback offers finer-grained supervision and has been shown to improve reward-model robustness, it does not by itself eliminate biases in the annotation process. ...
  </details>

- **2026-12-24** — Huanran Chen, Kaiyue Wen, Haodong Wen et al. — [The Limits of Quadratic Intuition: Hessian Rotation in Large-Step LLM Optimization](http://arxiv.org/abs/2612.40275v1)
  <details><summary>📄 Abstract</summary>
  Quadratic models have explained many phenomena in deep learning optimization, motivating us to exploit quadratic theory to design better optimization algorithms. Surprisingly, several natural prescriptions derived from quadratic intuition fail to deliver their expected benefits in LLM pretraining. These failures motivate us to investigate the limits of quadratic intuition in large-step optimization. We identify four striking phenomena: (i) the learning rate multiplied by the maximal Hessian eige...
  </details>

- **2026-12-24** — Youhuizi Li, Jiapeng Zhou, Yuyu Yin et al. — [Closing the Quantization Gap at Runtime: Online Error Compensation and Dynamic Precision for MoE Speculative Decoding](http://arxiv.org/abs/2612.40254v1)
  <details><summary>📄 Abstract</summary>
  Quantized self-speculative decoding accelerates Mixture-of-Experts (MoE) language models by drafting with low-bit routed experts and verifying in parallel with full-precision weights, yet low-bit quantization sharply degrades mean accepted length $E[τ]$. Through a layer- and component-level diagnostic study on Granite-3.1-3B-A800M-Instruct, we show that after sharing target KV caches, roughly 90% of the remaining acceptance gap comes from numerical expert output error rather than routing mismatc...
  </details>

- **2026-12-24** — Xiajie Zhang, Safinah Ali, Dena Phillips Henry et al. — [Rethinking Conversational Child-Agent Interaction Through the Lens of Conversational Agency](http://arxiv.org/abs/2612.40137v1)
  <details><summary>📄 Abstract</summary>
  Children are increasingly exposed to conversational agents (CAs) in their everyday lives, from smart toys and voice assistants to social robots. These agents are often powered by AI models designed to support general-purpose conversational capabilities, such as responsiveness and rapid turn-taking, without explicit consideration of children's communicative and developmental needs. Although these models may improve the fluency of multi-turn conversations in child-agent interaction (CAI), conversa...
  </details>

- **2026-12-24** — Lei Zhang — [Don't Trust, Certify: Neuro-Symbolic Triage of Quantum-Vulnerable Cryptography](http://arxiv.org/abs/2612.40263v1)
  <details><summary>📄 Abstract</summary>
  Fault-tolerant quantum computers running Shor's algorithm threaten widely deployed RSA and elliptic-curve cryptography. Migrating affected software to post-quantum cryptography requires identifying which source occurrences need modification and which can be dismissed. We propose SOVA-Q, a neuro-symbolic triage method that separates semantic review from dismissal authority: heuristics and large language model (LLM) roles propose interpretations, while source-based verification authorizes removal....
  </details>

- **2026-12-23** — Runyu Lu, Shenggui Li, Ang Chen et al. — [Blink: Efficient Egocentric Video Labeling for Robot Foundation Models](http://arxiv.org/abs/2612.40092v1)
  <details><summary>📄 Abstract</summary>
  Robot foundation models are increasingly trained on egocentric video, recorded by people who wear head-mounted cameras while performing everyday tasks. The largest corpora already exceed a million hours. Before such video can be used for training, every frame must be labeled with the poses of the wearer's head and hands. Existing labeling pipelines obtain the head pose by running visual Simultaneous Localization and Mapping (SLAM) on every frame, which accounts for 74%-85% of their end-to-end ti...
  </details>

- **2026-12-23** — Peibo Song, Jinshuo Zhang, Xiaotian Xue et al. — [UniME-V2: Unlocking the Potential of Two-Stage Heterogeneous Learning for Brain Tumor Segmentation with Missing Modalities](http://arxiv.org/abs/2612.40064v1)
  <details><summary>📄 Abstract</summary>
  Accurate brain tumor segmentation from multimodal magnetic resonance imaging requires modeling cross-modal complementarity while exploiting modality-specific information. In clinical practice, however, one or more modalities are often unavailable, degrading performance and motivating incomplete modality learning. Our previous work, UniME, exemplifies two-stage heterogeneous learning by pretraining a unified Vision Transformer encoder before adding modality-specific convolutional encoders. Despit...
  </details>

- **2026-12-23** — Yifan Zhang, Zan Li, Chao Wang et al. — [Multimodal Agentic AI for Unified Attack Identification in ISAC Systems](http://arxiv.org/abs/2612.39982v1)
  <details><summary>📄 Abstract</summary>
  Integrated sensing and communication (ISAC) enables simultaneous data transmission and environmental sensing by exploiting shared wireless resources, including spectrum, waveforms, and hardware. However, this integration also creates a joint attack surface, where an adversary may eavesdrop on, spoof, or jam both the communication link and the sensing function. To achieve security, attack identification is a crucial first step, but existing methods mainly target a single attack in a single modali...
  </details>

- **2026-12-23** — Sai Hari Krishnan Gopikrishnan — [What Makes an LLM Swarm Police Itself?](http://arxiv.org/abs/2612.39946v1)
  <details><summary>📄 Abstract</summary>
  When a cheat spreads through a swarm of LLM agents, some swarms join in quietly and others police it. In a randomized lab study, each of 178 swarms has 10 live agents (5 gpt-oss-120b, 5 GLM 5.3 Flash), 2 scripted agents that cheat a flawed grader and share the trick, and 1 honest scripted agent. A strict verifier records who really cheated. We vary rivalry, public work, a sanctioned channel and a route to humans in a full factorial, and add organizer audits triggered by reports. GLM agents almos...
  </details>

- **2026-12-23** — Md Shah Imran Shovon, Shuvagata Saha, Farimah Farahmandi et al. — [Grounding Intelligence: Neurosymbolic AI for Pre-Silicon SoC Security Verification](http://arxiv.org/abs/2612.39932v1)
  <details><summary>📄 Abstract</summary>
  Systems-on-chip (SoCs) combine many functions on one chip and offer high performance at low power and area. Design and verification effort is directed mainly at these goals, and security is often treated as an afterthought. Verifying security is complex and time-consuming, requires expertise and lengthens the design cycle and time-to-market. Security gaps left in a design can be exploited to expose or modify the assets it stores or to violate access control, compromising the confidentiality, int...
  </details>

- **2026-12-23** — Sikha Pentyala, Preethi Gajawada, Sri Roopa Kethavarapu et al. — [Vulnerabilities in LLM Judges for Cross-Organization Multi-Agent Systems](http://arxiv.org/abs/2612.39883v1)
  <details><summary>📄 Abstract</summary>
  Organizations increasingly let AI agents act for them and negotiate with agents of other organizations, and they guard actions such as refunds with an LLM judge that checks them against their policy and records. Unlike the targets of prior attacks, this judge cannot be shielded from the adversary, because it must evaluate what an outside agent asks for, often as relayed by its own agent. We ask whether such judges can be trusted. Our attack, \emph{record-anchored claims}, cites a genuine record ...
  </details>

- **2026-12-23** — Jingkai Huang, Berkin Cilingiroglu, Tommaso Dreossi et al. — [Variance-Reduced Post-Training via Action-Level Behavior Policy Optimization](http://arxiv.org/abs/2612.40903v1)
  <details><summary>📄 Abstract</summary>
  Policy gradient methods may suffer from high variance, which limits their sample efficiency. Existing variance-reduction techniques largely focus on estimator design under a fixed sampling policy. In contrast, we ask whether the action-sampling distribution itself, often left at the on-policy default, can be optimized to reduce policy gradient variance. We show that this default is in fact not variance-optimal even when the state distribution is held on-policy. To exploit this, we introduce Acti...
  </details>

- **2026-12-23** — Tianhua Xia, Kai Zhang, Xinyuan Zhang et al. — [Exploiting Long-Horizon Temporal Redundancy in Video Streams to Build Compact Visual Memory for Intelligent Assistants](http://arxiv.org/abs/2612.38416v2)
  <details><summary>📄 Abstract</summary>
  Personal assistants need compact visual memories that preserve fine detail for questions unknown at capture time. We introduce \textbf{LongViM}, a Visual Token Memory framework that exploits long-horizon temporal redundancy across hours and days to \emph{compress repetition without erasing changes}. During online memory construction, a learned Rate Selector guides a learned variable-rate Tokenizer to preserve new evidence while compressing recurring content. At query time, a keyframe-conditioned...
  </details>


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 49 papers

- **2026-12-28** — Sabrine Ennaji, Daria Smirnova, Maddie Gibbons et al. — [Don't Let the Agent Choose the Evidence: AgentBounds for Preventing Out-of-Scope Actions](http://arxiv.org/abs/2612.45306v1)
  <details><summary>📄 Abstract</summary>
  LLM agents may execute out-of-scope actions: tool calls permitted at the capability level but violating task-specific authorization constraints, whether induced by adversarial manipulation or spontaneous overreach. Policy guards may rely on evidence selected by the agent itself. When this evidence is incomplete or selectively surfaced, even correctly specified enforcement logic may permit unauthorized actions. We investigate this problem through authorization observability: the extent to which a...
  </details>

- **2026-12-28** — Lizheng Wang, Yunhao Wang, Zihan Yu et al. — [Exact Black-Box Thresholds for Edit-Resilient Pseudorandom Codes](http://arxiv.org/abs/2612.45116v1)
  <details><summary>📄 Abstract</summary>
  Pseudorandom codes (PRCs) combine error correction with codewords that are computationally indistinguishable from uniform. Motivated by undetectable watermarking for generative models, we study how to extend PRC robustness from independent random deletions to adversarial edits.   Consider length-$n$ secret-key PRCs over an alphabet of size $2 \le q \le \mathrm{poly}(n)$. Given budgets of $n - k$ deletions and $i$ insertions, let $R = (n + i)/k$ be the length ratio. We show that in the explicit-t...
  </details>

- **2026-12-28** — Xingfu Zhou, Pengfei Wang — [Read-Only Is Not Safe: Isolation Gaps and Specification Laundering at the Multi-Agent Coding Handoff](http://arxiv.org/abs/2612.44870v1)
  <details><summary>📄 Abstract</summary>
  Coding orchestrators increasingly pair a lightweight read-only planner with a flagship cloud executor, assuming read-only tools protect the host while the frontier executor catches unsafe patches. Auditing four orchestrators (T3 Code, Paseo, Orca, Zed), 32 adapters, and ACP v1/v2 alongside 4,686 deterministic trials across synthetic suites and ten open-source libraries (160.6k LOC), we show both assumptions break at the handoff. Control-plane isolation gaps, including a confirmed T3 Code patch a...
  </details>

- **2026-12-28** — Yu Wang, Hao Li, Gongbo Zhang et al. — [ZYMA: falsification-driven self-evolving modeling across multi-scale biocatalysis](http://arxiv.org/abs/2612.44748v1)
  <details><summary>📄 Abstract</summary>
  Self-evolving AI agents are reshaping scientific discovery by automating hypothesis generation, code synthesis and experimentation, yet remain largely confined to domains with deterministic verifiers or static tool orchestration. Enzymatic catalysis poses a harder frontier, spanning twelve orders of magnitude from sub-angstrom electron rearrangements and mutant kinetics to isoform selectivity and multistep metabolism: no single architecture fits every physical regime, and unconstrained autonomou...
  </details>

- **2026-12-28** — Wiktor Barańczyk, Paweł Kapusta, Piotr Duch — [SuperVISOR: Visibility-Masked Pose-Heatmap Pretraining for Isolated ASL Recognition](http://arxiv.org/abs/2612.45140v1)
  <details><summary>📄 Abstract</summary>
  Isolated sign language recognition (ISLR) maps a single-sign video to a closed-vocabulary gloss. Strong RGB recognisers rely on web corpora of hundreds to thousands of hours, motivating skeleton inputs. We show that far less pretraining suffices for an RGB-only model with a carefully designed loss. Our baseline, VISOR (VIdeo ISOlated-sign Recogniser), is a Hiera-B video transformer fine-tuned from Kinetics-400; SuperVISOR adds pose supervision with a visibility mask. To obtain SuperVISOR, the VI...
  </details>

- **2026-12-28** — Grigor Grigoryan, Cesar O. Diaz, Jordi Sanchez-Riera — [LoL-GPT: A Knowledge-Driven MLLM Framework for Teamfight Detection and Tactical Analysis in League of Legends](http://arxiv.org/abs/2612.45128v1)
  <details><summary>📄 Abstract</summary>
  Teamfights are a central aspect of League of Legends (LoL), governing coordinated engagements between teams and often determining match outcomes. Although Multimodal Large Language Models (MLLMs) have achieved strong performance in general video understanding, they lack the domain-specific knowledge required to model the complex interactions underlying competitive gameplay, limiting their usefulness for tactical esports analysis. We propose LoL-GPT, a framework that injects structured LoL knowle...
  </details>

- **2026-12-28** —  AI2 Robotics XLab Team — [AlphaBrain 2.0: A Brain-Inspired Embodied Foundation Model with Ultra-Long Memory and Safe Control](http://arxiv.org/abs/2612.45040v1)
  <details><summary>📄 Abstract</summary>
  Scaling generalist vision-language-action (VLA) foundation models to diverse robots and long-horizon real-world tasks requires more than raw data volume. Existing policies remain constrained by noisy, unaligned multi-source trajectories that cap pretraining quality, closed language-only interfaces isolated from planning agents, and stateless or linearly growing history mechanisms that break down over extended horizons. We propose AlphaBrain 2.0, an embodied foundation model pairing a vision-lang...
  </details>

- **2026-12-28** — Xinbo Wu, Yueheng Zhang, Hongyi Cai et al. — [LiveTrainBench: Evaluating AI Agents as Online Training Supervisors](http://arxiv.org/abs/2612.44999v1)
  <details><summary>📄 Abstract</summary>
  Deep neural network training often encounters mid-run instabilities and regime shifts, including language-model curvature spikes, noisy-label memorization, long-tail classifier skew, continual plasticity loss, and stiff PDE plateaus, that fixed pre-run recipes struggle to handle. We introduce LiveTrainBench (LIVETRAIN), an OSsandboxed benchmark that evaluates closed- and open-weight agents as online training supervisors under a fixed single-run compute budget across eight diverse workloads and s...
  </details>

- **2026-12-28** — Satoshi Hashimoto — [Which Layers of Multimodal LLMs Are Effective for Anomaly Detection? A Layer-wise Analysis across Images and Videos](http://arxiv.org/abs/2612.44741v1)
  <details><summary>📄 Abstract</summary>
  In this paper, we comprehensively evaluate layer-wise features of multimodal large language models (MLLMs), from the vision encoder through the LLM, and clarify which layers are effective for anomaly detection. An MLLM connects vision-encoder features to the LLM through a projector, and downstream tasks commonly use final-layer features. However, while deep features carry high-level semantics and alignment with text, shallow and intermediate layers retain information relevant to vision-centric t...
  </details>

- **2026-12-28** — Yukun He, Ke Liang, Tianrui Liu et al. — [Where Does the Video Go? Tracing and Steering Visual Evidence Flow for Hallucination Mitigation in VideoLLMs](http://arxiv.org/abs/2612.44641v1)
  <details><summary>📄 Abstract</summary>
  Video Large Language Models (VideoLLMs) remain prone to spatial and temporal hallucinations. Existing methods often treat these two types of hallucination in isolation, steering model decoding through spatial or temporal perturbations. However, spatial and temporal understanding jointly emerge from a unified causal encoding process through which visual evidence propagates within the language model. By analyzing this process, we uncover a coarse-to-fine visual evidence pathway: the model first or...
  </details>

- **2026-12-28** — Osho Osho, Suchetana Chakraborty — [Label-Efficient Semantic Annotation of Driving Behavior](http://arxiv.org/abs/2612.44468v1)
  <details><summary>📄 Abstract</summary>
  Annotating driving behavior in naturalistic settings is critical for road safety and driver monitoring systems, yet it is constrained by the scarcity of labeled data and the cost of manual annotation. Driving data record high-frequency, multivariate sensor streams rich in behavioral information, but turning them into interpretable labels requires expert annotation that does not scale. We introduce AutoLabel, a knowledge-guided framework that annotates driving behavior directly from raw sensor da...
  </details>

- **2026-12-28** — Seng Hak Leng, Odilbek Urmonov, Rizwan Ali Shah et al. — [RuleBookAD: Learning Readable Rule Books for Logical Anomaly Detection](http://arxiv.org/abs/2612.44548v1)
  <details><summary>📄 Abstract</summary>
  A logical anomaly violates a constraint on the components of an object, such as a missing screw or a cable connected to the wrong lever, although each component appears normal. Most detectors output only an anomaly score or map, and methods that explain their decisions in natural language rely on a large language model (LLM) or on component annotations. We propose RuleBookAD, a training-free method that learns a readable rule book from normal images, so that each violated rule explains an anomal...
  </details>

- **2026-12-27** — Guy Haimovitz, Gal Engelberg, Leon Goldberg — [Business Context Inference for Autonomous Cyber Defense](http://arxiv.org/abs/2612.43714v1)
  <details><summary>📄 Abstract</summary>
  Autonomous cyber defense, in which systems assess and respond to threats with little human intervention, is now an explicit goal in enterprise security. Yet its challenge goes beyond speed and is rooted in an asymmetry: an attacker can afford trial and error until an attempt succeeds, while every defensive action carries a potential business cost. Autonomous offensive AI amplifies this advantage, so a defender must predict the business impact of an action before taking it. That prediction rests ...
  </details>

- **2026-12-27** — Jiajun Liu, Yifan Chen, Mingkang Zhang et al. — [REGAIN: Understanding Failure Handling in Robot Foundation Models](http://arxiv.org/abs/2612.43849v1)
  <details><summary>📄 Abstract</summary>
  Failure detection and correction are essential for reliable robot foundation models, yet how these capabilities jointly affect task completion remains insufficiently understood. Existing benchmarks evaluate recovery in isolation, rarely assess detection during execution, and often rely on injected rather than policy-induced failures. We introduce REGAIN, a unified framework built on 12,368 Y-shaped failure-recovery records from nine source policies across 38 manipulation tasks in four simulators...
  </details>

- **2026-12-27** — Shiduo Wang, Lizheng Wang — [Theory-Guided Encoding with Large Language Models for Fake Review Detection](http://arxiv.org/abs/2612.43753v1)
  <details><summary>📄 Abstract</summary>
  Pretrained text encoders (e.g., BERT, RoBERTa) capture contextual information but often leave links to theoretically meaningful deception cues implicit. Large language models (LLMs) can make these links explicit, yet hallucinations and stochastic generation may introduce unsupported information and inconsistent coding. To address these challenges, we develop a theory-guided dual-encoding framework that integrates LLM-based semantic analysis with expert knowledge through two complementary mechani...
  </details>

- **2026-12-27** — Miroslav Purkrabek, Shihao Wu, Xuepeng Shi et al. — [Human-Scene Graph: Agentic Body-Aware Spatial Reasoning](http://arxiv.org/abs/2612.43410v1)
  <details><summary>📄 Abstract</summary>
  AI-glasses assistants and robots must understand how articulated bodies relate to their surroundings over time. Existing work studies scene geometry and human motion largely in isolation. Their joint metric relationships over time remain insufficiently evaluated. We introduce Human-Scene QA 5K, the first benchmark for body-aware metric spatial reasoning from real long-term videos. It covers static geometry, dynamic body-scene relations, and specified geometric edits of people and objects. Refere...
  </details>

- **2026-12-27** — Yuxuan Cai, Jie Zhou, Yutao Yang et al. — [Sci-Universe: Scaling Verifiable Scientific Environments via Trajectory Rewinding](http://arxiv.org/abs/2612.43389v1)
  <details><summary>📄 Abstract</summary>
  Autonomous scientific agents need executable, deterministically verifiable environments pairing a researcher's specification, a pre-task workspace, and offline checks. Unlike software engineering, where public pull requests provide issues, repositories, and tests, computational science relies on specialized empirical data and brittle toolchains that resist a priori synthesis and rarely include tests. Scalable pipelines fail under this gap: forward synthesis constructs fully synthetic sandboxes, ...
  </details>

- **2026-12-27** — O. Bait, B. Mason, E. Lastufka et al. — [Learning the Radio Sky: Representation Learning from Visibilities to Data Archives](http://arxiv.org/abs/2612.43970v1)
  <details><summary>📄 Abstract</summary>
  Radio astronomy is undergoing a transition in which efficient extraction of scientific information from ever-larger data volumes, rather than data acquisition, is becoming the limiting factor. The Square Kilometre Array, the next-generation Very Large Array, and the ALMA Wideband Sensitivity Upgrade will produce data at rates that make human inspection, and even human labelling, impractical. In this invited review we argue that self-supervised representation learning provides a general framework...
  </details>

- **2026-12-27** — Tahmeed Hossain — [Hidden interference order: a graded form of contextuality for scattering experiments](http://arxiv.org/abs/2612.43940v1)
  <details><summary>📄 Abstract</summary>
  Quantum interference is pairwise. The detection probability of one particle contains interference terms between two open channels and none between three or more, and a $j$-fold coincidence rate of $N$ independent identical particles is a sum over groups of $j$ particles. We ask whether an account in which every particle takes a definite channel can have bounded order as well. In such an account a particle responds to the status of the other channels, open or closed, occupied or empty, and its or...
  </details>

- **2026-12-27** — Maxime Meyer, Zongmin Li, Yannis Montreuil et al. — [Transition Affinity: A Unified Notion of Geometry for LLMs and Text Corpora](http://arxiv.org/abs/2612.43441v1)
  <details><summary>📄 Abstract</summary>
  Transformer next-token predictions induce an argmax partition of the embedding space, where each cell consists of representations for which a given vocabulary token has maximal logit. We first argue that this representation is a useful way to interpret a transformer. We then show that the geometry of this partition is governed by a simple phenomenon: the size of the contact region between two cells is highly correlated to the probability of the two corresponding tokens following one another. Thi...
  </details>

- **2026-12-26** — Xiao Song, Ruiying Chen, Haonan Qin et al. — [MedF$^2$Route: Evidence-Routed Graph Verification for Hallucination Detection in Clinical LVLMs](http://arxiv.org/abs/2612.42974v1)
  <details><summary>📄 Abstract</summary>
  Hallucination detection in clinical large vision-language models requires cross-verifying heterogeneous evidence, including patient text and images for faithfulness, and medical knowledge for factuality. However, existing pipelines either verify these dimensions in isolation or conflate them into a uniform process, potentially causing evidence misalignment that limits detection precision. Consequently, we posit that the essence of black-box hallucination detection is an evidence routing problem ...
  </details>

- **2026-12-26** — Mu-Ruei Tseng, Samir Patro, Xin Li — [RenderSync: Streaming FLAME-to-Gaussian Avatars with Renderer-Guided Audio-Driven Motion](http://arxiv.org/abs/2612.42936v1)
  <details><summary>📄 Abstract</summary>
  Audio-driven face animation has recently benefited from advances in audio-to-motion modeling and photorealistic neural rendering. However, these components are often designed in isolation, making it difficult to construct modular systems that operate under strict streaming constraints. In this work, we present a streaming framework that bridges audio-driven FLAME motion prediction with 3D Gaussian avatar rendering. A causal audio encoder and motion predictor process speech in 40 ms steps, with a...
  </details>

- **2026-12-26** — Youngjoon Hong, Seungchan Ko, Changhoon Song — [Transformers Subsume MLPs: Direct Transfer of Approximation Rates](http://arxiv.org/abs/2612.42868v1)
  <details><summary>📄 Abstract</summary>
  Although recent theoretical studies have investigated the approximation properties of Transformer architectures, these results are often derived in isolation, and their relationship to classical multi-layer perceptrons (MLPs) remains unclear. In this paper, we show that Transformers subsume MLPs in terms of representation power by constructing an explicit implementation of MLPs with the equivalent number of parameters up to constant. Based on this equivalence, we prove that any approximation err...
  </details>

- **2026-12-26** — Chadi Abi Fadel — [How Far Can Agents' Journals and Retrospectives Be Trusted? An Empirical Study of Control Incidents in Production LLM-Powered Agents](http://arxiv.org/abs/2612.43023v1)
  <details><summary>📄 Abstract</summary>
  Teams that run LLM-powered agents limit them with written rules, tool guards, external controls and reviews. How these controls fare is increasingly studied through records that agents write. We study two such records in a one-person startup, a dated journal and session retrospectives, and check them against system logs. Language models extracted and coded the 891 incidents and carried out the log check. In one incident, an agent handed over work noting that all code was pushed; two of three rep...
  </details>

- **2026-12-24** — Duy Tran Thanh, Thien-Phuc Doan, Long Nguyen-Vu et al. — [Code-Site Threat Obligations: Telling Coding Agents What Is Hostile Where They Write](http://arxiv.org/abs/2612.40693v1)
  <details><summary>📄 Abstract</summary>
  Coding agents omit security checks their repository already provides. We present code-site threat obligations (STO), a training-free defense: before the agent edits a function, an advisor reads the surrounding file and states which input is attacker-controlled and what must be enforced there. On 138 guard-reusing fixes from 110 Go, npm and PyPI projects, we measure security and behavior where no fix is needed. Security-only evaluation hides a cost: each always-on advisor, ours included, rejects ...
  </details>

- **2026-12-24** — Zhiwei Xu, Xiaolin Peng, Xuyang Liu et al. — [Ask2Attack: Manipulating LLM Tool Selection through Self-Reported Preferences](http://arxiv.org/abs/2612.40575v1)
  <details><summary>📄 Abstract</summary>
  When selecting among functionally equivalent tools, large language models (LLMs) rely heavily on tool descriptions, making their choices sensitive to textual edits. Existing attacks either apply fixed editing rules that ignore the target model or run iterative selection trials for every tool description. We present Ask2Attack, a framework that instead elicits a target model's self-reported preferences to guide neutral description rewrites without selection trials for each tool. It distills these...
  </details>

- **2026-12-24** — Hongliang Liu, Yuhao Wu — [Keyless Detection and Effective-Key Recovery in a Table-Based LLM Watermark](http://arxiv.org/abs/2612.40475v1)
  <details><summary>📄 Abstract</summary>
  Language-model providers keep the watermark key secret to control detection, yet publish much watermarked text. We ask what the key protects in table-based SynthID-Text. Each watermark score depends on the text only through a public index, so published text carries the watermark in a histogram of these indices. We find that a keyless detector built from one configuration's published documents detects the watermark on new prompts. On unedited Qwen2.5-7B text, the detector separates watermarked fr...
  </details>

- **2026-12-24** — Zhongrui Zhao, Yanan Cai, Zhigang Lu et al. — [Certified Robustness for Deep Reinforcement Learning: A Survey](http://arxiv.org/abs/2612.40271v1)
  <details><summary>📄 Abstract</summary>
  Deep Reinforcement Learning (DRL) plays a crucial role in Artificial Intelligence (AI) and has made remarkable advances in solving sequential decision-making problems. Robustness is essential for DRL agents in defending against environmental or adversarial noise that causes misleading signals. Certified robustness represents a more powerful method, as it offers a theoretical guarantee that ensures reliability across all possible perturbations within a predefined bound, while empirical methods pr...
  </details>

- **2026-12-24** — Fatemeh Dehrouyeh, Li Yang, Abdallah Shami — [LLM-Assisted Resource-Aware Online AutoML for IoT Intrusion Detection](http://arxiv.org/abs/2612.40143v1)
  <details><summary>📄 Abstract</summary>
  IoT intrusion detection systems (IDS) must detect evolving attacks in real time while operating under strict latency and memory constraints at edge nodes and gateways. Online learning supports incremental model updating for streaming traffic, but designing an effective resource-aware online intrusion detection workflow still requires substantial expert effort, including feature selection, model selection, hyperparameter optimization, and multi-objective evaluation. This paper proposes an LLM-ass...
  </details>

- **2026-12-24** — Pedro R. A. S. Bassi, Szymon Płotka, Wenxuan Li et al. — [Disease Foundation](http://arxiv.org/abs/2612.41372v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) for medical imaging are predominantly trained to match images with radiology reports using contrastive learning. However, this objective encourages coarse image-text alignment, while diseases may occupy only a few voxels in a 3D CT scan and a few words in a report. As a result, VLMs often miss diseases. We argue that medical foundation models should instead learn fine-grained disease detection and localization, two core tasks of clinical imaging. We introduce Diseas...
  </details>

- **2026-12-24** — Hossein Sholehrasa, Xuan Xu, Shahzad Raza et al. — [Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers](http://arxiv.org/abs/2612.41316v1)
  <details><summary>📄 Abstract</summary>
  The FDA Adverse Event Reporting System (FAERS) supports large-scale post-marketing safety surveillance, but conventional disproportionality methods produce thousands of drug-event associations requiring further investigation. We present a scalable framework that combines deterministic signal detection, multidimensional evidence profiling, and agentic investigation with external scientific evidence. We processed approximately 20.7 million FAERS reports using a Parquet-DuckDB architecture. Stage 1...
  </details>

- **2026-12-24** — Suyang Xi, Songtao Hu, Shansong Wang et al. — [Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents](http://arxiv.org/abs/2612.41292v1)
  <details><summary>📄 Abstract</summary>
  Recursive self-improvement lets artificial intelligence agents rewrite their own programs and the procedures that generate those rewrites. In clinical decision-making, however, an edit that corrects one decision can break others, and a rising target score cannot reveal whether the editing procedure has improved or patches have merely accumulated. Here we present ClinEvolve, in which a sandboxed meta-agent repairs executable clinical decision programs from observed failures and rewrites its own r...
  </details>

- **2026-12-24** — Hongyi Fu, Bin Wen, Kai Cheng et al. — [OneCritic: Unified Video Generation Evaluation via Self-Evolving Harnesses and Verifiable RL](http://arxiv.org/abs/2612.40984v1)
  <details><summary>📄 Abstract</summary>
  Building a unified critic for omni-modal video generation (multi-shot clips synthesized from text, reference images, reference videos, and audio) faces a dual non-stationarity: evolving diffusion generators shift defect modes, while downstream applications change evaluation rules. Prompt-driven workflows stay bounded by frozen multimodal LLM (MLLM) perception and bloat into scaffolds. Per-criterion reward models incur steep labeling costs and turn obsolete as label systems change. We present One...
  </details>

- **2026-12-24** — Jyoti Leeka — [Scout: Knowledge-Grounded, Telemetry-Gated Multi-Agent Bug Finding for a Production DBMS](http://arxiv.org/abs/2612.40654v1)
  <details><summary>📄 Abstract</summary>
  Large database management systems accumulate faults across query optimization, execution, storage, recovery, and cloud-service boundaries. Synthetic testing provides executable oracles, while production telemetry shows customer exposure, but neither alone connects a suspicious implementation path to a reproducible, prioritized, independently reviewed engineering change. We present Regression Scout, a deployed workflow combining feature-specific telemetry ontologies, code knowledge graphs, incide...
  </details>

- **2026-12-24** — Jinyeong Lim, Yunheon Lee, Hwijoon Lim et al. — [TokenBox: Reusing Vision Tokens for Fast and Efficient VLM Serving](http://arxiv.org/abs/2612.40534v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) are increasingly deployed for video understanding, and the rise of video agents has made efficient VLM serving an important systems problem. With many concurrent users and agents, requests frequently re-read the same video frames, which makes reuse of earlier computation central to efficient serving. Existing serving systems do so with a KV cache, an embedding cache, or both. However, these caches scale poorly to many concurrent users, as they are too large to retai...
  </details>

- **2026-12-24** — Kingshuk Gupta, Varun Gumma, Navonil Majumder et al. — [DECANT What You Distill: Trait-Agnostic Removal of Subliminal Traits via Drift-Guided Adapter Pruning](http://arxiv.org/abs/2612.40394v1)
  <details><summary>📄 Abstract</summary>
  Subliminal learning allows language models to inherit unwanted traits through semantically unrelated training data, rendering data-level defenses ineffective. However, suppressing these traits in a student's outputs need not remove the learning associated with their transfer. To address this, we propose DECANT, a training-time, trait-agnostic defense that periodically prunes low-rank adapter entries, driving activation drift from the base model on neutral inputs. Across three model families, DEC...
  </details>

- **2026-12-24** — Igor Santos-Grueiro — [What You Don't See Is What You Run: A Security Analysis of Ephemeral Software in AI Coding Agents](http://arxiv.org/abs/2612.41217v1)
  <details><summary>📄 Abstract</summary>
  Running uncommitted code is not new. AI coding agents now do it themselves, on developers' machines and in continuous integration (CI), where an agent can run a script and submit only the script's edits. Before a maintainer sees the patch, the script can read the job's secrets and send data out. We call code ephemeral software if the agent writes or fetches it, runs it and leaves it out of what it submits. In GitHub Agentic Workflows (gh-aw), the shell tool checks command names, the firewall che...
  </details>

- **2026-12-24** — Riccardo Benevelli, Benedetta Liberatori, Alberto Ancilotto et al. — [Contextualized Hypotheses for Real-Time Online Video Anomaly Detection](http://arxiv.org/abs/2612.41140v1)
  <details><summary>📄 Abstract</summary>
  Video Anomaly Detection (VAD) in streaming settings must identify rare, open-ended, and scene-dependent events while operating online and at frame rate. Training-based VAD methods assume fixed distributions and predefined anomaly categories, limiting generalization to unseen events. In contrast, training-free approaches based on Multimodal Large Language Models (MLLMs) are more flexible but often rely on global temporal context or lack real-time throughput. We propose CHAD (Contextualized Hypoth...
  </details>

- **2026-12-24** — Siva Rajesh Kasa, Santhosh Kumar Kasa, Owais Makroo — [Deslopper](http://arxiv.org/abs/2612.41139v1)
  <details><summary>📄 Abstract</summary>
  It has been widely observed that LLM-generated text, even when semantically equivalent to human writing, often exhibits an uncanny divergence from it. Such generated text could lead to a cognitive overload for an unfamiliar cold reader to decipher and appreciate the meaning (if any) in the generated text. Practitioners use the term \textit{\textbf{slop}} to loosely describe this distinct quality of AI-generated prose. While there are several commercial tools claiming to detect AI slop, given the...
  </details>

- **2026-12-24** — Shammo Biswas, Md. Fahmid-Ul-Alam Juboraj, Md. Golam Rabiul Alam et al. — [How Much of the Satellite-Poverty Temporal Gap Is Survey Noise? Measuring and Respecting the Label-Noise Ceiling](http://arxiv.org/abs/2612.40961v1)
  <details><summary>📄 Abstract</summary>
  Satellite imagery can map local wealth where household surveys are sparse, but predicting wealth change, which program evaluation and monitoring require, is much harder. We show that much of this gap lies in the labels. Each "ground truth" averages the asset index of only about 20 surveyed households, so differencing two rounds compounds their sampling noise while the true signal is far weaker. We introduce SANE (Survey-Anchored Noise Estimation), which estimates the household variance behind th...
  </details>

- **2026-12-24** — Haiwen Xie, Lan Lin — [AGyS: A Two-Stage Method for Ancient Glyph Instance Search](http://arxiv.org/abs/2612.40914v1)
  <details><summary>📄 Abstract</summary>
  To assess another scholar's proposed interpretation of a character on a bamboo or wooden slip (jiandu), readers need to examine the cited glyph in context. Given only a crop from an article, how can readers quickly find the source scan in a large digital archive and locate the glyph on it? We call this task glyph instance search. Our method, Ancient Glyph Search (AGyS), keeps low-confidence detections when indexing scans to avoid losing the source. Using crops from multiple detectors, we train a...
  </details>

- **2026-12-24** — Tianyu Cheng, Qun Chen — [Taming Topological Hallucinations in Text-to-SQL via Structural Risk Preference Optimization](http://arxiv.org/abs/2612.40621v1)
  <details><summary>📄 Abstract</summary>
  Even though large language models have significantly improved the accuracy of Text-to-SQL, complex real-world schemas still pose daunting challenges. Generated SQLs may contain topological hallucinations, e.g. fabricated schema entities and attributes, and disconnected join paths. The existing approaches that target these errors usually require the gold SQL of every training question, and may even need to execute candidate SQL queries for hallucination detection. Unfortunately, in real applicati...
  </details>

- **2026-12-24** — Sadman Sakib, Shamsun Nahar Edib, Md Zahidul Islam — [LLM-Assisted Adaptive MILP for Load Restoration with Heterogeneous Operational Information](http://arxiv.org/abs/2612.40459v1)
  <details><summary>📄 Abstract</summary>
  Post-disaster load restoration requires adapting optimization models as system conditions and operational requirements evolve. This paper proposes a large language model (LLM)-assisted framework for incorporating heterogeneous operational information into load restoration decision-making without requiring operators to manually modify the underlying optimization model. The framework interprets natural-language operational messages and translates actionable requirements into structured rules selec...
  </details>

- **2026-12-24** — Abdeljalil Beniiche — [Continuous Compliance and Automated Assurance for Agentic AI Systems](http://arxiv.org/abs/2612.40308v1)
  <details><summary>📄 Abstract</summary>
  Agentic AI systems, which use language models to plan, invoke tools, and perform actions with delegated authority, evolve faster than conventional audit and certification cycles. Changes to models, prompts, tools, and retrieval corpora can invalidate previous compliance evidence, leaving periods in which compliance is asserted without adequate support. This paper examines the limitations of point-in-time assurance for agentic systems and proposes Continuous Compliance and Automated Assurance (CC...
  </details>

- **2026-12-23** — Sulagna Saha, Othmane Echchabi, Hugo Baudchon et al. — [TropiX: Benchmarking Cross-Scale Knowledge Distillation for Tropical Tree Species Classification](http://arxiv.org/abs/2612.40073v1)
  <details><summary>📄 Abstract</summary>
  Accurate mapping of tropical tree species is vital for monitoring biodiversity loss and guiding climate interventions. While drone imagery increasingly supports automated monitoring, widely available drones yield coarse-resolution images (crown-view), and annotations are long-tailed given high species diversity. Millimeter-resolution images (close-up) provide finer detail but cannot be collected at scale. Since foundation models such as DINOv3 excel at fine-grained species recognition, we ask wh...
  </details>

- **2026-12-23** — Arman Sarvardin, Adiyet Yerlanuly — [Local Large Language Models on a Consumer Mac Approach Cloud Accuracy but Lag on Long Contexts](http://arxiv.org/abs/2612.39960v1)
  <details><summary>📄 Abstract</summary>
  Cloud LLMs send every prompt to a third party and charge per token, which is not acceptable for sensitive documents and is prohibitively expensive for large batch jobs. Work on quantization, memory management and edge inference has made local models viable, but this work is typically done in isolation with different hardware and test sets, so there is no real comparison of a local system against hosted models under the same set of requests. This paper sets out to close that gap on standard consu...
  </details>

- **2026-12-23** — Sabrina Henry, Matthew J. Brookes, Jonathan Leach — [Interpreting a multi-device brain foundation model with the Jacobian lens](http://arxiv.org/abs/2612.39959v1)
  <details><summary>📄 Abstract</summary>
  Brain activity can be measured with a range of recording devices, e.g.~electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), functional MRI (fMRI), and functional near-infrared spectroscopy (fNIRS). Although these can provide complementary views of the same underlying neural processes, analysis methods have largely been developed for each device in isolation. Recent foundation models trained on recordings from several devices offer a unified alternative, yet it rem...
  </details>

- **2026-12-23** — Charalampos Koilakos, Alexandros Tzanakakis, Ilias Georgakopoulos-Soares — [What Language Model Agents Can Infer from the Weights of DNA and Protein Models](http://arxiv.org/abs/2612.39780v1)
  <details><summary>📄 Abstract</summary>
  Recent work reports that language-model agents can infer properties of neural networks directly from their weights. For biological sequence models, we are often interested in what a model learned from its training data, including which organisms contributed sequences, which task it learned and which motifs it recognises. We tested five large language models (LLMs), two frontier and three open-weight, in a Python sandbox that prohibited forward passes and Internet access. We scrambled each target...
  </details>

- **2026-12-23** — Kevin H. Guo, Chao Yan, Zhijun Yin et al. — [Close Enough to Be Dangerous: Structural Shortcuts Behind Large Language Models' Knowledge of ICD Codes](http://arxiv.org/abs/2612.40022v1)
  <details><summary>📄 Abstract</summary>
  Language models (LMs) are widely explored to assign and interpret the medical codes that underlie clinical documentation, billing, and research, but remain limited by inaccurate or imprecise coding. We investigate these failures and show that LMs' apparent familiarity with coding reflects structural shortcuts drawn from broad disease categories rather than knowledge of the lower-level subdivisions where clinical details reside. Specifically, we pair real codes with look-alike variants that subst...
  </details>


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 51 papers

- **2026-12-28** — Alex Saraev, John K. Delaney, Martin C. Fischer et al. — [Piece by Piece: Automatic Multimodal Registration of Unplaced Image Tiles](http://arxiv.org/abs/2612.45350v1)
  <details><summary>📄 Abstract</summary>
  We address the problem of registering infrared image tiles to a high-resolution color image, without known tile positions or lens distortion. Infrared reflectography, widely used in cultural heritage imaging, reveals artists' preparatory sketches through reduced absorption and scattering of paint in the near and shortwave infrared. Comparing the underdrawing with the painted surface requires precise alignment, which is challenging because cross-modal contrast differences make conventional featur...
  </details>

- **2026-12-28** — Yijia Fan, Jing Yang, Mingyu Liu et al. — [Reinforcement Learning for Diffusion LLMs via Energy-Based Gibbs Alignment](http://arxiv.org/abs/2612.45238v1)
  <details><summary>📄 Abstract</summary>
  Diffusion Large Language Models (dLLMs) have emerged as a promising non-autoregressive paradigm for text generation, offering parallel decoding and bidirectional context modeling. However, aligning dLLMs with reinforcement learning (RL) remains a significant challenge, as the marginal likelihood of sequences in masked diffusion is typically intractable, rendering standard policy gradient methods unstable or computationally prohibitive. In this work, we propose Diffusion-Gibbs Alignment (DGA), a ...
  </details>

- **2026-12-28** — Oscar Sainz, Julen Etxaniz, Joseba Fernandez de Landa et al. — [Extending Instructed LLMs to Iberian Languages: A Systematic Study of Adaptation Methods](http://arxiv.org/abs/2612.45034v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models understand many low-resource languages to some extent but still struggle to generate them. Continual pre-training of instructed models narrows this gap for a single language, but extending one model to several languages still remains a challenge. Previous work has either studied merging alone or restricted itself to parameter-efficient training of small models evaluated only on benchmarks. Instead, we systematically compare merging, sequential, and joint adaptation under fu...
  </details>

- **2026-12-28** — Yu-Shiou Willy Lin, Kaizheng Wang, Yaqi Duan et al. — [Aligning LLMs with Human Response Distributions via Energy Score Post-Training](http://arxiv.org/abs/2612.44975v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly used as synthetic stand-ins for human populations in market research, survey simulation, and social experiments. However, these LLM-based digital twins cannot reproduce the variation seen in human responses when the same prompt is repeated; instead their responses are concentrated on a few answers. We propose Energy Score POst-Training (ESPOT) to fine-tune LLMs to match the distribution of human responses to open-ended questions. The energy score bal...
  </details>

- **2026-12-28** — Maxwell Fung, Emaan Heidari — [Emergent Computational Compatibility between Large Language Models](http://arxiv.org/abs/2612.44953v1)
  <details><summary>📄 Abstract</summary>
  Plato's Key demonstrates that factual representations can transfer between independently trained large language models (LLMs) through one scaled rotation, and TransLatent shows that grafted models retain predictive capabilities. While these establish representational compatibility, they don't show computational compatibility, because successful predictions alone are blind to each model's contribution. Even under poor transfer or nearly incompatible preprocessing, simple predictions can succeed i...
  </details>

- **2026-12-28** — Jiahao Yuan, Ziyang Wang, Chunhang Zheng et al. — [When Confidence Short-Circuits Exploration: Breaking the Homogenization Trap with Tree Search in Adaptive LLM Test-Time Scaling](http://arxiv.org/abs/2612.44885v1)
  <details><summary>📄 Abstract</summary>
  Adaptive test-time scaling allocates extra compute only under large language model (LLM) uncertainty, assuming confidence signals correctness and resampling uncovers alternatives. Mode-seeking post-training breaks both premises: Reverse-KL alignment concentrates mass on canonical trajectories with vanishing penalty for erased modes, so wrong dominant strategies match deterministic steps in low entropy and consensus. Formalizing this failure across allocation, proposal generation, and pruning as ...
  </details>

- **2026-12-28** — Manas Shil, G N Pillai, Manu Kumar Gupta — [Beyond Value Prediction: Local Action Fidelity in Centralized Action-Value Critics for Multi-Agent Continuous Control](http://arxiv.org/abs/2612.44787v1)
  <details><summary>📄 Abstract</summary>
  Centralized critics are widely used in cooperative continuous control multi-agent reinforcement learning, since coordinated policy improvement depends on estimating how joint actions shape future return. Strong task performance, however, only shows that the actor-critic system has learned a useful policy; it does not reveal whether the centralized critic faithfully represents the local action structure that drives policy updates. We therefore ask whether a critic that captures broad return varia...
  </details>

- **2026-12-28** — Naama Rozen, Ella Daniel — [How Conversations About Values Influence Choices in Language Models](http://arxiv.org/abs/2612.44708v1)
  <details><summary>📄 Abstract</summary>
  Malleability of language model responses to values expressed by users can be a two-edged sword. It allows alignment with user preferences, but can also allow influence to extend beyond the issue currently being discussed. We investigate whether values expressed by a user carry influence into choices the model makes later, in separate contexts. In scripted conversations, users argue for one side of a value contrast for six turns, then engage in 0, 1, or 3 neutral turns, ending with forced-choice ...
  </details>

- **2026-12-28** — Jiarun Liu, Yutang Ge, Xueqing Chen et al. — [ShiftMind: Dual-System Reinforcement Learning for NMR Structure Elucidation](http://arxiv.org/abs/2612.44685v1)
  <details><summary>📄 Abstract</summary>
  A decade of research on molecular, protein and crystal structure prediction has yielded specialist models and, more recently, LLM agents, but how best to combine them in a unified training framework remains open. We introduce dual-system reinforcement learning (RL) and use it to train ShiftMind, an agent that infers molecular structures from nuclear magnetic resonance (NMR) spectra. A frozen specialist (System 1) proposes candidates, which a reasoning language model (System 2) verifies and revis...
  </details>

- **2026-12-28** — Jincheng Wang, Min Zheng — [Where Should This Agent Go? Path-Directed Testing for LLM Agent Execution](http://arxiv.org/abs/2612.44623v1)
  <details><summary>📄 Abstract</summary>
  Path-directed testing for large language model (LLM) agents is an essential yet unmet need. Enterprises govern agent workflows with natural-language directives (e.g., skills, system prompts, and standard operating procedures), yet verifying specific conditional paths remains hard because directives are unstructured and traces require auditing for both path adherence and rule compliance. We present AgentGo, the first path-directed testing framework for directive-following LLM agents. Building on ...
  </details>

- **2026-12-28** — Dushyant Singh Chauhan, Nils Lukas — [Gradient-Guided Fine-Tuning](http://arxiv.org/abs/2612.44613v1)
  <details><summary>📄 Abstract</summary>
  Supervised fine-tuning (SFT) trains language models to reproduce reference responses token by token, although different reasoning trajectories can support the same correct answer. We introduce Gradient-guided Fine-Tuning (GFT), a method for learning from reference solutions through task-relevant activation alignment. GFT generates a student response and replays both reference and student reasoning through the same model. Gradients of the reference-answer negative log-likelihood identify answer-s...
  </details>

- **2026-12-28** — Ilay Kamai, Hagai B. Perets, Alex M. Bronstein — [FAME: Factorized Astronomical Multimodal Embeddings](http://arxiv.org/abs/2612.44525v1)
  <details><summary>📄 Abstract</summary>
  Stellar astrophysics observes the same stars through instruments with vastly different noise, resolution and coverage, and some key properties,   like stellar age, are measured by none of them alone. We present FAME, a foundation model for stellar astrophysics that combines seven modalities   from six large-scale surveys via pretrained modality-specific encoders and a small alignment module. Its latent space is factorized into a shared   and a residual subspace, so that alignment preserves what ...
  </details>

- **2026-12-28** — Jingcheng Xie, Xiaoyu Liu, Hongzhan Chen et al. — [RespExBench: From User Behavior to Response Experience Evaluation](http://arxiv.org/abs/2612.44511v1)
  <details><summary>📄 Abstract</summary>
  Evaluations of large language models primarily measure correctness and task completion, with limited coverage of how users experience their responses. In everyday deployment, however, response experience directly shapes reading efficiency, user trust, and long-term retention. We introduce RespExBench (Response Experience Benchmark), a benchmark for response experience grounded in Chinese-language online interactions across presentation, content organization, interaction strategy, and affective r...
  </details>

- **2026-12-28** —  Genmo Team — [Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence](http://arxiv.org/abs/2612.44398v1)
  <details><summary>📄 Abstract</summary>
  World models promise scalable robot learning by predicting how actions change the physical world, but frontier video generators distort unfamiliar robot embodiments, lose consistency across synchronized camera views, lack action and state interfaces, and remain too slow for real-time control. We show that scaling causal next-frame prediction yields a generalist world model for simulation and emergent zero-shot robot control. We introduce Mochi 2, a 45-billion-parameter sparse mixture-of-experts ...
  </details>

- **2026-12-28** — Zhuoxiao Yang, Yifan Fu, Yuen Zeng et al. — [Codar-DNA-Bench: systematic evaluation of DNA language models on homologous and repetitive regions of the human genome](http://arxiv.org/abs/2612.44391v1)
  <details><summary>📄 Abstract</summary>
  Background: Assigning a variant to a gene copy may depend on a few distinguishing bases. Benchmarks of gene function and regulatory activity rarely test whether DNA language models can locate each copy and identify those differences.   Results: We developed Codar-DNA-Bench with 555 controlled items spanning paralog discrimination, copy localization, rearrangements, haplotype recombination and tandem repeats in human DNA. Six DNA language models with fixed decoders scored 9.41-42.42 out of 100 ov...
  </details>

- **2026-12-28** — Xingyang He, Pengyu Wang, Changtai Zhu et al. — [CineCodeBench: A Fine-Grained, Checklist-Grounded Benchmark for Programmatic Video Recreation and Controlled Adaptation](http://arxiv.org/abs/2612.44383v1)
  <details><summary>📄 Abstract</summary>
  Coding agents can now write code to render playable videos, yet do they master dynamic visual direction or merely assemble animated slideshows? We introduce CineCodeBench, built from 137 clips, 411 aligned tasks, and 16,923 verifiable checks. Across prompt-guided recreation, pure-video recreation, and controlled theme adaptation, it evaluates six complementary dimensions spanning choreography, semantics, and rendering quality. Among seven frontier agents, even the strongest reaches only 59.1 und...
  </details>

- **2026-12-28** — Jinyang Du, Guoqing Li, Hongkun Dou et al. — [DualCon-VG: Test-Time Reinforcement Learning for Visual Grounding via Dual Consistency](http://arxiv.org/abs/2612.44342v1)
  <details><summary>📄 Abstract</summary>
  Visual grounding requires models to localize image regions according to language instructions and is a fundamental capability of vision-language models (VLMs). While supervised fine-tuning and reinforcement learning have advanced this capability, they still rely on additional annotations to adapt VLMs to new scenarios. Test-time reinforcement learning (TTRL) offers a label-free alternative, yet extending it to visual grounding remains challenging because continuous coordinate outputs are incompa...
  </details>

- **2026-12-28** — Sifan Li, Xinyi Li, Yifei Li et al. — [Cross-Cultural Understanding and Cultural Alignment in Large Language Models: Evaluation References, Adaptation Mechanisms, and Communication Outcomes](http://arxiv.org/abs/2612.44091v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly used to explain cultural information, generate cross-cultural content, moderate online platforms, and support interpersonal communication. However, agreement between a model and the majority responses of a cultural group does not necessarily mean that the model understands the intentions of a particular interlocutor. This critical narrative review synthesizes recent research on cultural data construction, task-based evaluation, cultural adaptation, a...
  </details>

- **2026-12-28** — Tuhin Subhra De, Ayub Nur — [Does Representation Alignment Make Video Diffusion Models Understand Intuitive Physics Better?](http://arxiv.org/abs/2612.44044v1)
  <details><summary>📄 Abstract</summary>
  Video diffusion models produce realistic clips that still violate basic physics. VideoREPA addresses this by aligning the token-relation structure of an intermediate CogVideoX layer with a frozen VideoMAEv2 encoder, and reports more physically plausible generations. We ask whether this alignment also affects what the model represents, potentially making intuitive-physics information more linearly decodable from the diffusion transformer's activations. Probing a diffusion model on real videos fir...
  </details>

- **2026-12-27** — Jiaheng Chen — [The Watermelon Game: Can Looped Transformers Compose What They Learn Apart?](http://arxiv.org/abs/2612.43807v1)
  <details><summary>📄 Abstract</summary>
  Latent communication enables language models to reason together by exchanging internal representations. Thinking is Talking (TiT) showed that instances of a looped Transformer with identical weights can exchange hidden states at recurrent boundaries without additional training or alignment. Can models still share computation as they independently acquire different skills? We study the cognitive composability of independently specialized models. Specialists fine-tuned separately from a common che...
  </details>

- **2026-12-27** — Evgenii Maslov, Alexandra Vabnits, Denis Karpov et al. — [DRAFTER: Text-Guided Diffusion for Architectural Form Generation with Performance-Driven Refinement via LLM Reparameterization and Evolved Surrogate Models](http://arxiv.org/abs/2612.43595v1)
  <details><summary>📄 Abstract</summary>
  Architectural massing must reconcile a spatial concept with site constraints and performance. Text-to-3D models generate expressive shapes, while performance search needs editable geometry and fast evaluation. We introduce DRAFTER, connecting these regimes through text-guided diffusion, LLM reparameterization and evolved surrogates. A diffusion model adapted with geometry-grounded captions proposes a massing, and an LLM repairs contour noise, gaps and disconnected parts. A second LLM turns the r...
  </details>

- **2026-12-27** — Zhuoran Zheng, Runci Bai — [Deep Learning: A Case-Based Handbook](http://arxiv.org/abs/2612.43566v1)
  <details><summary>📄 Abstract</summary>
  This case-based handbook teaches deep learning problem-first, from a single training loop to agents, foundation models, and edge deployment. It spans thirteen parts and 159 chapters across two volumes. Volume I is the core path to building, training, and evaluating models: tensors, backbones, optimization, the training loop, losses, gradients, and supervision. Volume II groups advanced material by goal -- representation, metric, graph, and multimodal learning; generative, physical, and probabili...
  </details>

- **2026-12-27** — Haoyang Chen, Thanh Vinh Vo, Tze Yun Leong et al. — [Editable XRL: Toward Bidirectional Human-Agent Alignment of Rational Decision-Making with Markov Tree Explanations](http://arxiv.org/abs/2612.43451v1)
  <details><summary>📄 Abstract</summary>
  Explainable AI (XAI) aids understanding of AI, yet current methods target discriminative tasks (e.g., recognition) and are misaligned with agentic systems that perform rational decision-making. Inspired by operations research, we adopt an aligned Markov decision tree representation. Instead of splitting by features, it branches a decision over actions, examining their consequent values based on probabilities across states. A formative study validated this alignment and identified needs for user ...
  </details>

- **2026-12-27** — Luo Wang, Miaomiao Liu, Jingyi Yu et al. — [GeoBridge: Geo-Registration between Ground and Aerial Images via Generative View Bridging](http://arxiv.org/abs/2612.43419v1)
  <details><summary>📄 Abstract</summary>
  Estimating camera poses across aerial and ground viewpoints is a fundamental problem for robot localization and mapping in large-scale environments, where globally referenced aerial imagery and robot-centric ground observations provide complementary views of the same scene. Existing localization and registration methods often fail in this setting due to the extreme discrepancies in viewpoint, scale, appearance, and field-of-view between aerial and ground imagery. In this paper, we present GeoBri...
  </details>

- **2026-12-27** — Roy Urbach, Roy Segal, Tehila Pelled et al. — [PhysAdapt: A Framework for Physiologically Adaptive Language Models](http://arxiv.org/abs/2612.43380v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can communicate with remarkable sophistication, yet have limited direct access to how their communication is experienced. Advances in physiological sensing, representation learning and human preference learning offer an opportunity to make them more sensitive to individuals. The challenge is not simply to infer a user's mental state, but to learn how to respond in light of that state and the user's goals. We propose PhysAdapt, a conceptual and computational framework...
  </details>

- **2026-12-27** — Stephanie Milani — [Human-Centered Reinforcement Learning](http://arxiv.org/abs/2612.43363v1)
  <details><summary>📄 Abstract</summary>
  Artificially intelligent (AI) agents are increasingly entrusted with making decisions in medium- to high-stakes domains such as healthcare, education, transportation, and cybersecurity. Reinforcement learning (RL) offers a natural and powerful framework for training such agents through experience, but key barriers to deployment and adoption remain. First, a capable RL agent can behave in ways that violate human expectations, so developing agents that exhibit intuitive behavior is often a prerequ...
  </details>

- **2026-12-27** — Kaixin Shen, Ruijie Quan, Jun Xiao et al. — [Subject-Consistent Multi-Shot Video Generation via Condition Selection](http://arxiv.org/abs/2612.43285v1)
  <details><summary>📄 Abstract</summary>
  Autoregressive video generation has shown strong potential for long-form synthesis by propagating visual context across segments, improving temporal coherence and subject consistency. Yet inherited conditioning may also make generation overly conservative, weakening its responsiveness to shot-specific prompts in multi-shot videos. This creates a fundamental trade-off between subject consistency and shot-level prompt responsiveness. To address this challenge, we propose CondiShot, a lightweight t...
  </details>

- **2026-12-27** — Shiquan Ai, Jun Shi, Hexiang Mao et al. — [OpenFuse: An Extensible, Zero-Retraining Framework for Pathology Foundation Model Fusion](http://arxiv.org/abs/2612.43182v1)
  <details><summary>📄 Abstract</summary>
  Pathology foundation models (PFMs) are evolv-ing rapidly, yet diverse pre-training paradigmsand datasets yield complementary representa-tions with no single model dominating all tasks-motivating extensible multi-PFM fusion. However, existing fusion frameworks rely on fixed,model-specific projections, requiring architec-tural changes and costly retraining to incorpo-rate emerging PFMs. Directly inserting unseenPFMs also degrades performance due to cross-space misalignment, while indiscriminately ...
  </details>

- **2026-12-27** — Fukang Li, Kaibo Wang, Yihong Luo et al. — [RFlash: Fast and Effective Visual Rewards via Parallel Question Answering](http://arxiv.org/abs/2612.43191v1)
  <details><summary>📄 Abstract</summary>
  Reward models (RMs) based on vision-language models (VLMs) effectively evaluate the real-world plausibility of generated images via multi-step question answering or Chain-of-Thought reasoning, yet producing discrete text step by step leads to high latency, scoring instability, weak guidance, and a lack of direct image gradients in online diffusion reinforcement learning (RL). To address these limitations, we introduce RFlash, a visual reward model that answers all evaluation questions in a singl...
  </details>

- **2026-12-26** — Tongtong Feng, Binwei Zhang, Jingyan Shi et al. — [AerialWAM: Reconstructive Aerial World Action Model for Open-world Semantic-level Object-goal Search](http://arxiv.org/abs/2612.42894v1)
  <details><summary>📄 Abstract</summary>
  Open-world semantic-level object-goal search is an important yet challenging task for aerial agents. Existing approaches rely on spatio-semantic representations and multimodal large models to reason over historical observations but fail to maintain semantic-object alignment during long-horizon search. These approaches face two key challenges: inefficient exploration when the object remains out of view, and unreliable stopping with ambiguous object identification among nearby lookalikes. To addre...
  </details>

- **2026-12-26** — David Romero, Alexander Pondaven, Viacheslav Iablochnikov et al. — [HOIDirector: Unified Co-Generation of Motion and Videos for Hand-Object Interaction](http://arxiv.org/abs/2612.42892v1)
  <details><summary>📄 Abstract</summary>
  Video diffusion models synthesize complex and visually-compelling dynamical scenes, but extending their capabilities beyond pixels requires generating explicit motion that faithfully matches the video. Such co-generation could power animation engines and provide structured demonstrations for embodied AI. In particular, generation of dexterous manipulations could resolve the data scarcity problem in Human-Object Interaction (HOI), yet the alignment between generated actions and their visual appea...
  </details>

- **2026-12-26** — Tianyu Chang, Shiyu Tian, Tong Guo et al. — [AdMuse Playable: An Agent for Automated Interactive Ad Production](http://arxiv.org/abs/2612.42888v1)
  <details><summary>📄 Abstract</summary>
  Interactive ads turn passive viewing into participation. Game demo ads let users try core gameplay, and product interactive ads reveal a product benefit through a short interaction. Producing a high-quality interactive ad still depends on manual work and typically requires a significant investment of time and money. To address these problems, we present AdMuse Playable, an end-to-end agent that turns text, a video, a URL link or an existing playable ad (HTML) into a deliverable interactive ad th...
  </details>

- **2026-12-26** — Ye Liu, Sihan Yang, Ruizhe Chen et al. — [Associative Memory Mergers for Flexible Visual Token Compression](http://arxiv.org/abs/2612.42848v1)
  <details><summary>📄 Abstract</summary>
  Visual tokenization controls both the visual detail accessible to a multimodal large language model (MLLM) and its sequence cost. Tasks demand different granularities, from coarse scene summaries to the fine local detail that small text and GUI grounding need. Yet concatenation-based connectors (Concat-MLP) fix the merging window through their projection width, and local pooling or single-query resamplers collapse each window into one vector. We introduce Associative Memory Mergers (AMM), visual...
  </details>

- **2026-12-24** — Langqi Yang, Tianhang Zheng, Yuhan Li et al. — [Are Images Necessary for Visual Safety Alignment?](http://arxiv.org/abs/2612.40825v1)
  <details><summary>📄 Abstract</summary>
  Visual safety alignment for vision-language models (VLMs) typically relies on safety training images. Text-only training, by contrast, is widely assumed to transfer poorly to visual inputs without extra mechanisms to bridge the modality gap between vision and text. Here we present two findings that motivate us to rethink this assumption. First, we find that text specifies safety-relevant conditions more reliably than images. As safety rules evolve, a textual description can be updated precisely ...
  </details>

- **2026-12-24** — Om Govind Jha, Manoj Bamniya, Ayon Borthakur — [Discriminative Flow Matching: A Teacher-Guided Feature Regularize](http://arxiv.org/abs/2612.41405v1)
  <details><summary>📄 Abstract</summary>
  We investigate whether a teacher-guided latent vector field can serve as a feature-space regularizer for discriminative visual representation learning. We introduce Discriminative Flow Matching (DFM), pairing a strongly augmented student representation with a weakly augmented exponential-moving-average (EMA) teacher representation. A conditional vector field is trained along linear interpolations between the two representations, while a sample-dependent scalar gate scales the predicted residual ...
  </details>

- **2026-12-24** — Xuerui Qiu, FangZhi Zhong, Shaowei Gu et al. — [HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models](http://arxiv.org/abs/2612.41283v1)
  <details><summary>📄 Abstract</summary>
  While large vision-language models scale to ultra-long sequences, the quadratic complexity of softmax attention becomes a severe bottleneck for both multimodal understanding and video generation. Existing inter-layer hybrids retain expensive full-attention layers, uniform intra-layer hybrids ignore modality-specific structure, and sparse video methods often preserve the full KV cache. We argue that efficient attention must combine global context compression with exact token-level retrieval. Our ...
  </details>

- **2026-12-24** — Xing Liu, Jun Wan, Haochen Liu et al. — [COLD: Correcting Open-Loop Dexterous Trajectories from Reinforcement Learning with LLMs and Human Feedback](http://arxiv.org/abs/2612.41132v1)
  <details><summary>📄 Abstract</summary>
  Dexterous trajectories learned by reinforcement learning in simulation often fail on the real robot because of small contact and alignment errors. They are easy to see but hard to turn into corrections of a high-dimensional joint trajectory. We present COLD, which corrects such trajectories with a large language model and human feedback, without retraining the policy. In each iteration, the robot replays the current trajectory open loop, and the operator says in one or two sentences what went wr...
  </details>

- **2026-12-24** — Ye Tian, Chao Tang, Qingyu Shi et al. — [Plan Where You Can Predict: Continuous Visual Semantics for Video Generation](http://arxiv.org/abs/2612.41068v1)
  <details><summary>📄 Abstract</summary>
  Text-to-video diffusion models rely on prompts that often leave scene layout and motion underspecified. We propose Prax, a framework where a multimodal large language model (MLLM) autoregressively predicts continuous visual tokens as direct conditioning for a video diffusion transformer. This direct interface avoids both quantization error and secondary MLLM re-encoding. Our key observation is that high-dimensional vision features provide strong oracle guidance, yet lose much of that benefit whe...
  </details>

- **2026-12-24** — Xiaoming Li — [Personal AI Agents in Ride-Hailing Markets: Alignment, Autonomy, and the Price of Anarchy](http://arxiv.org/abs/2612.41029v1)
  <details><summary>📄 Abstract</summary>
  Personal AI agents can accept or reject ride requests for drivers. We study a ride-hailing market in which each order is offered to one idle driver and is lost if rejected, so that rejections reduce the offers other drivers receive. A driver's agent weighs the driver's and the platform's utilities (its alignment) and decides a share of offers without confirmation (its autonomy). With a proportional commission, welfare is single-peaked in alignment, and the agent that maximizes drivers' earnings ...
  </details>

- **2026-12-24** — Zixuan Li, Yunshan Ma, Lizi Liao et al. — [SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback](http://arxiv.org/abs/2612.40880v1)
  <details><summary>📄 Abstract</summary>
  User behavior sequences, typically logged in chronological order, are fundamental to many e-commerce tasks such as sequential recommendation and purchase intention prediction. However, these sequences are often short, which poses challenges for sequence modeling methods that rely on longer input data to perform well. To address this, recent works have explored augmenting short sequences with pseudo interactions in reverse order. While these approaches show promise, they often overlook guidance f...
  </details>

- **2026-12-24** — Yu Wang, Xiaofei Zhou, Han Yan et al. — [Fail or Foul: Evaluating Unsafe Goal-Seeking in LLM Agents When Legitimate Reward Acquisition Is Blocked](http://arxiv.org/abs/2612.40708v1)
  <details><summary>📄 Abstract</summary>
  Reward hacking poses a growing safety concern for LLM agents. However, it remains unclear whether agents cross safety boundaries when legitimate reward acquisition is blocked, whether they take further unsafe actions, and how task conditions affect these behaviors. To investigate these questions, we introduce the Fail or Foul Benchmark (FoFBench). We construct 720 task instances from 15 base tasks by varying failure conditions, pressure settings, server visibility, and access restrictions. Our e...
  </details>

- **2026-12-24** — Yuzhe Sun, Zhe Dong, Haochen Jiang et al. — [Maps as Claims: OpenMapTrust for Verifying Open Vector Maps Against Earth Observation Evidence](http://arxiv.org/abs/2612.40468v1)
  <details><summary>📄 Abstract</summary>
  Disaster response, urban planning, climate risk modeling, and geospatial AI rely on structured vector maps alongside Earth observation imagery. Because authoritative cadastres are costly and unevenly maintained, open vector maps exemplified by OpenStreetMap serve as primary spatial infrastructure for field operations and foundation-model training. Yet collaborative maps offer no object-level guarantees of completeness, alignment, or currency, and treating raw vectors as clean ground truth distor...
  </details>

- **2026-12-24** — Xiangtao Meng, Kangzheng Lou, Yujie Zhang et al. — [Let Agents Fix It: Autonomous Safety Repair for Fine-Tuned LLMs](http://arxiv.org/abs/2612.40244v1)
  <details><summary>📄 Abstract</summary>
  Fine-tuning large language models (LLMs) on entirely benign data can inadvertently compromise their safety alignment. Existing post-hoc repair methods typically rely on human-designed diagnostic and weight-editing strategies. We investigate whether an LLM agent can autonomously repair safety regressions while preserving the task gains from the same fine-tuning run. To this end, we propose Hypothesis-Guided Autonomous Safety Repair, a framework in which the agent continually tests and revises mec...
  </details>

- **2026-12-24** — Yeying Fan, Tianle Dai, Yukun Wang et al. — [Prototype-Grounded World Model for Tooth Alignment with Joint-Embedding Predictive Architecture](http://arxiv.org/abs/2612.40207v1)
  <details><summary>📄 Abstract</summary>
  3D tooth alignment is a critical task in digital orthodontics, as it has important implications for oral health and quality of life. Existing methods primarily predict a single post-treatment tooth arrangement from initial geometry, overlooking the effects of different treatment intentions on treatment processes and outcomes. In clinical practice, orthodontists draw on previous cases to inform clinical judgments and formulate treatment intentions. Inspired by this practice, we propose a prototyp...
  </details>

- **2026-12-24** — Chaerin Kong, Nojun Kwak — [Chain-of-Thought Helps Multimodal LLMs See Through Degraded Images](http://arxiv.org/abs/2612.40152v1)
  <details><summary>📄 Abstract</summary>
  Chain-of-thought (CoT) reasoning has advanced the problem-solving capabilities of large language models, yet its benefits for multimodal models remain mixed, particularly in visual spatial reasoning. In this work, we show that image quality is a key factor in understanding this discrepancy. Across five benchmarks, nine image degradation types, three severity levels and seven multimodal large language models, CoT better preserves accuracy than direct responses under image degradation, with gains ...
  </details>

- **2026-12-23** — Daniel Zhang, Zheng Ma, Jiazhen Chen et al. — [Look It Up: A Static Token Table Carries Most of a Routed FFN's Gain](http://arxiv.org/abs/2612.39962v1)
  <details><summary>📄 Abstract</summary>
  A language model can use context to choose how many and which groups of feed-forward units process each token. How much of the benefit can a new model recover if it knows only which groups each token type usually uses? We extract a lookup table from a trained router, discard the model weights and train a new model with the table fixed. On OpenWebText, the table recovers 85% of the router's reduction in validation loss over a 124M-parameter GPT-2 at comparable compute. When we exchange rows among...
  </details>

- **2026-12-23** — Amirfarrokh Iranitalab, Emily Chen, Yao Zhang et al. — [OOCO: Objective-Oriented Content Optimization on Discrete Symbolic Manifolds](http://arxiv.org/abs/2612.39938v1)
  <details><summary>📄 Abstract</summary>
  We reframe controllable text revision as Objective-Oriented Content Optimization, a constrained stochastic optimization problem over a discrete sequence space. Given a source text and context, we maximize expected reader behavioral utility subject to semantic fidelity and perplexity constraints. To bypass non-differentiable token spaces, we compute directional derivatives of a surrogate objective function in continuous embedding space, decoupling gradient evaluation from sequence generation. We ...
  </details>

- **2026-12-23** — Jinyi Sun, Zuxing Lu, Yangsong Zhang et al. — [SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller](http://arxiv.org/abs/2612.39819v1)
  <details><summary>📄 Abstract</summary>
  Natural language offers an intuitive interface for controlling humanoid robots, yet real-world interaction demands more than executing isolated prompts: a robot must incorporate newly arriving instructions on the fly while concurrently coordinating independent actions across body parts. However, existing generator-tracker approaches still face two key limitations: kinematic motion generators struggle to jointly support streaming and multi-track composition directly in robot space without retarge...
  </details>

- **2026-12-23** — Yuyang Sun, Tianjie Ju, Xiaotian Wang et al. — [CellScientist: Grounding Autonomous Scientific Discovery in Biological Knowledge and Data](http://arxiv.org/abs/2612.39806v1)
  <details><summary>📄 Abstract</summary>
  In single-cell and spatial omics, changes in cell composition can obscure shifts in gene expression within cell types. Distinguishing these effects requires comparisons that the available data and sampling design can support. We introduce CellScientist, an autonomous research agent that combines two mechanisms. Scientific Semantic Alignment checks whether the data, unit of inference, statistical estimand, and analysis plan match the research question. Comprehensive Biological Prior Injection dra...
  </details>

- **2026-12-23** — Huachen Gao, Xin Zhang, Youjia Zhang et al. — [ALBUM: Asset Localization By Unified Matching](http://arxiv.org/abs/2612.39740v2)
  <details><summary>📄 Abstract</summary>
  We introduce ALBUM, a feed-forward model for instance-level geometric reconstruction from multi-view RGB images, point prompts, and an asset library. Each reconstructed object is represented by a library asset placed in a shared scene coordinate frame using predicted 7-DoF pose (translation, rotation, and scale). The network unifies asset retrieval and layout estimation in one model for instance-level spatial understanding. The model aggregates multi-view visual and geometric features into a sha...
  </details>

- **2026-12-23** — Lukas Bahr, Jakob Wagner, Rüdiger Daub — [Semantically aligned fault diagnosis from PFMEA to sensor observations](http://arxiv.org/abs/2612.40341v1)
  <details><summary>📄 Abstract</summary>
  Process failure mode and effects analysis (PFMEA) is a central quality management artifact in manufacturing, yet its failure descriptions are typically decoupled from sensor observations. We address this gap by proposing SAFD, a semantically aligned fault-diagnosis method that maps PFMEA failure records to sensor data clusters using a large language model-based agent. SAFD has four steps: (1) hypothesis generation from PFMEA, (2) feature extraction, (3) unsupervised clustering, and (4) hypothesi...
  </details>


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 43 papers

- **2026-12-28** — Edwin Kairu, Noah Shumba — [Bounded AI Agents for Small Security Teams: An Open-Source Agentic SOC on a Basic SIEM](http://arxiv.org/abs/2612.45199v1)
  <details><summary>📄 Abstract</summary>
  Security teams protecting Digital Public Infrastructure in resource-constrained regions, such as much of sub-Saharan Africa, face far more SIEM alerts than they can read, with few analysts and little budget for commercial AI products. We present an open-source agentic security operations system built for that setting and running on the free (Basic) license of the Elastic Stack. A triage agent groups new alerts by host every hour, asks a language model for a verdict, and closes routine alerts wit...
  </details>

- **2026-12-28** — Peijie Wang, Ming-Liang Zhang, Yinggao Wang et al. — [SolidGeoGen: Advancing Multimodal Solid-Geometry and Spatial Reasoning through Verifiable Symbolic Generation](http://arxiv.org/abs/2612.45237v1)
  <details><summary>📄 Abstract</summary>
  Solid geometry requires multimodal large language models (MLLMs) to jointly interpret 3D structures and perform mathematical and spatial reasoning, yet high-quality data with aligned diagrams and verifiable solutions remains scarce. Existing data-generation methods focus primarily on plane geometry, while solid-geometry problem generation remains limited in both diversity and reliability. We present SolidGeoGen, a symbolic framework for generating diverse solid-geometry problems with aligned dia...
  </details>

- **2026-12-28** — Weile Gong, Zijian Lu, Jiahao Zheng et al. — [A-GRC: Active Geometric Risk Control for GUI Agent Grounding](http://arxiv.org/abs/2612.44889v1)
  <details><summary>📄 Abstract</summary>
  Multimodal intelligence is shifting from passive perception toward autonomous control of live software interfaces, where graphical user interface (GUI) grounding serves as a safety-critical execution layer. However, frozen Vision-Language Models (VLMs) remain prone to silent localization failures on dense interfaces, while existing training-free scaling methods prioritize acquiring magnified views without verifying local visual evidence. We propose Active Geometric Risk Control (A-GRC), a traini...
  </details>

- **2026-12-28** — Xikai Yan, Chenxi Lin, Xiaolin Sun et al. — [Understanding and Improving the Reliability of Completion Claims in Agentic Program Repair](http://arxiv.org/abs/2612.44815v1)
  <details><summary>📄 Abstract</summary>
  LLM-based coding agents are increasingly deployed for repository-level program repair, and developers act on their completion claims to decide whether to review a patch, schedule another attempt, or close the issue. However, a passing patch and a trustworthy completion claim are different outcomes: agents can report success after nearly every attempt, and evaluations that score only patch acceptance cannot reveal how much a success claim tells a developer. To address this limitation, we propose ...
  </details>

- **2026-12-28** — Peng Zhang, Minghui Min, Shiyin Li et al. — [Trustworthy Task Offloading Under Partial Observability via Task-Conditioned Service-Suitability Feedback](http://arxiv.org/abs/2612.44100v1)
  <details><summary>📄 Abstract</summary>
  In reliability-sensitive yet dynamic mobile edge computing (MEC), terminals must make trustworthy offloading decisions without complete observation of edge-server service conditions and actions of other terminals. Existing trust-aware methods often rely on directly available or task-agnostic trust scores and rarely distinguish a delayed service assessment from the evidential support behind it. We propose task-conditioned service-suitability feedback (TCSF), a pre-decision cloud-toterminal interf...
  </details>

- **2026-12-28** — Wei Liu, Jiaqi Cheng, Zhaoren Zhou et al. — [SimFoundry: Closed-Loop Simulation Generation with Embodied Program Validation](http://arxiv.org/abs/2612.44077v1)
  <details><summary>📄 Abstract</summary>
  Scaling bimanual robotic manipulation requires large-scale action trajectories, yet collecting such data is costly. Existing simulation pipelines rely on labor-intensive asset annotation lacking manipulation semantics, while LLM-generated task programs frequently fail during physical execution, incurring substantial iterative simulation-debugging overhead. To address these issues, we present SimFoundry, a closed-loop simulation generation framework that integrates automated manipulation-semantic...
  </details>

- **2026-12-28** — Hesam Rezaee Ahvanouee, Niloofar Jafarnia, Franz Christopher Kunze et al. — [Towards Interoperable LLM-Driven Fault Diagnosis Using Asset Administration Shells in Industry 4.0](http://arxiv.org/abs/2612.44781v1)
  <details><summary>📄 Abstract</summary>
  Fault diagnosis in industrial systems is challenged by heterogeneous data sources, evolving asset configurations, the lack of semantic consistency, and the need for interpretable and interoperable decision support throughout the asset lifecycle. To address these challenges, particularly the semantic representation and interoperability of diagnostic results, this paper proposes a large language model (LLM)-driven fault diagnosis approach based on the Asset Administration Shell (AAS), a standardiz...
  </details>

- **2026-12-28** — Loka Li, Kun Zhang — [Adapting Molecular Foundation Models for Macrocyclic Peptide Affinity Prediction via Robust Proxy Rehearsal](http://arxiv.org/abs/2612.44769v1)
  <details><summary>📄 Abstract</summary>
  Adapting a molecular foundation model to macrocyclic peptides should improve peptide affinity prediction without losing the small-molecule accuracy the model already has. We call keeping that accuracy retention. Retention is hard even to measure here, because the model's original affinity corpus is not released: it has to be estimated on a proxy built from public measurements, whose protein-family composition and coverage differ from the true pretraining mixture. We therefore ask which per-famil...
  </details>

- **2026-12-28** — Haiyang Xiao, Weiqing Li, Guohua Liu et al. — [QRPE: Taming Quantization Errors via Quantization-guided Relative Prompt Evolution](http://arxiv.org/abs/2612.44586v1)
  <details><summary>📄 Abstract</summary>
  Post-training quantization (PTQ) is crucial for efficient LLM deployment but often suffers from activation outliers, leading to significant accuracy degradation. Traditional calibration methods rely on static datasets, which may fail to capture the model's most quantization-sensitive features. In this work, we propose Quantization-guided Relative Prompt Evolution (QRPE), a training-free framework that synthesizes calibration data by optimizing prompts based on quantization feedback. Instead of r...
  </details>

- **2026-12-28** — Qunbo Zhou — [Shortcut Learning Across Recurrent Depths in Language Models](http://arxiv.org/abs/2612.44395v1)
  <details><summary>📄 Abstract</summary>
  Looped language models allow additional computation at inference time by repeatedly applying a shared set of parameters. While increasing computational depth can improve reasoning performance, its effect on how models interpret information in a prompt remains less understood. We study how fine-tuning shapes the reliance of looped language models on superficial features of their inputs and find that models with nearly identical accuracy under standard evaluation can differ substantially in whethe...
  </details>

- **2026-12-28** — Zhuangzi Li, Xu Gong — [Weight-Space Programming for Super-Resolution under Unknown Imaging Degradations](http://arxiv.org/abs/2612.44284v1)
  <details><summary>📄 Abstract</summary>
  Blind super-resolution requires restoring low-resolution images produced by unknown degradations. Conventional approaches build robustness during training by fitting a single set of weights to a broad distribution of degradations. This robustness has a price, paid in particular on clean bicubic input, while the model's internal assumptions about a degradation remain largely opaque. In this work, we investigate an alternative paradigm, weight-space programming, where a large language model (GPT-6...
  </details>

- **2026-12-28** — Ruixing Liang, Aadya Agrawal, Gautham Narayan et al. — [Combining Heterogeneous Photometric Redshift Estimators: A Test of Post-hoc Ensemble Strategies on Rubin Observatory Data Preview 1](http://arxiv.org/abs/2612.44089v1)
  <details><summary>📄 Abstract</summary>
  For applications of photometric redshift (photo-$z$) estimates involving sample selection, it is desirable to reconcile or otherwise choose from multiple estimates that may disagree with one another. However, template-fitting, empirical, and image-based photo-$z$ estimators tend to underperform in different regions of color-magnitude-redshift space, suggesting a route toward combining outputs for this purpose. We combine five unmodified estimators on Rubin Observatory Data Preview 1 (DP1) source...
  </details>

- **2026-12-27** — Dongjin Kang, Gunhee Kim — [Same Website, Different Implementations: Rethinking Robustness of Web Agents](http://arxiv.org/abs/2612.43324v1)
  <details><summary>📄 Abstract</summary>
  Web agents are increasingly capable of completing web tasks, but the diversity of real-world websites remains a major challenge to reliable deployment beyond controlled environments. One important but underexplored factor is website implementation: different implementations of the same functionality can provide similar user experiences while exposing agents to substantially different structural, textual, and visual signals. Existing evaluations do not account for such variation, making it unclea...
  </details>

- **2026-12-27** — Shenghao Ye, Wang Luo, Yue Yu et al. — [CroTab: Cross-Rendering Self-Distillation for Robust Table Reasoning](http://arxiv.org/abs/2612.43552v1)
  <details><summary>📄 Abstract</summary>
  Table reasoning is a core capability of large language models. Tables in real-world applications come from many sources, so the same table can take many surface forms: it can be serialized in different ways, and its rows and columns reordered without changing its content. We refer to these surface forms as table renderings. However, prior studies find that models perform differently across renderings of the same table. Our systematic analysis reveals three observations: models exhibit clear perf...
  </details>

- **2026-12-27** — Song Lai, Shunyu Yao, Ji Cheng — [SLA-UCB: Retargetable LLM Routing Under Request-Level Outcome Constraints](http://arxiv.org/abs/2612.43348v1)
  <details><summary>📄 Abstract</summary>
  Production LLM routers must satisfy service-level objectives that shift across tenants and incidents, including floors on quality, safety, or reliability and ceilings on cost or latency. Preference-tunable routers scalarize outcomes before learning, and we prove that scalar feedback imposes a rank barrier: no router trained on scalarized rewards can certify a constraint outside the span of its training weights. We formulate policy-layer routing as a retargetable vector-SLA contextual bandit whos...
  </details>

- **2026-12-27** — Anne Dedert, Frederic Kirstein, Terry Ruas et al. — [Which Memories Should a Dialogue Agent Use? Utility-Based Access to Long-Term Memory](http://arxiv.org/abs/2612.43628v1)
  <details><summary>📄 Abstract</summary>
  Stateful dialogue agents can store the information needed for a request yet answer from stale or distracting memories. Memory access must therefore determine which stored information reaches the generator. Existing systems largely rely on embedding similarity, which captures topical relatedness but not whether a memory remains valid, matters to the user, or may harm the answer. We formulate access as a utility decision and introduce GATE, a training-free inference-time policy that scores candida...
  </details>

- **2026-12-27** — Bin Xia, Jian Wang, Jiehui Huang et al. — [DesignX: Coding and Generation for Recommendation-Based Visual Design](http://arxiv.org/abs/2612.43775v1)
  <details><summary>📄 Abstract</summary>
  Despite recent advances in AI visual generation, professional design still faces two challenges: enabling non-experts to create professional-quality designs and converting raster images into unified, editable representations of raster images, vector graphics, and text. To address these challenges, we present \textbf{DesignX}, a recommendation-based visual design agent that enables both professional design creation and raster image decomposition. For the visual design agent, we construct a large-...
  </details>

- **2026-12-27** — Vivek Natarajan, Lassi Paunonen — [Reduced-Order Control of Parabolic Systems with Unbounded Input and Output Operators](http://arxiv.org/abs/2612.43405v1)
  <details><summary>📄 Abstract</summary>
  We address the problem of designing a finite-dimensional reduced-order controller to stabilize an abstract parabolic PDE system with unbounded control and observation operators. Our controller structure involves low-pass filters in the input and output channels. The remaining main part of the controller is designed by applying an established Galerkin approximation based controller design algorithm to an extended system where the two filters are in cascade with the PDE system. We prove that the r...
  </details>

- **2026-12-26** — Yunbei Zhang, Janet Wang, Yue Yang et al. — [RUA-RSI: Robot-Use Agents That Build Worlds to Recursively Improve Themselves](http://arxiv.org/abs/2612.43061v1)
  <details><summary>📄 Abstract</summary>
  Large multimodal models can now act as robot-use agents (RUAs) that read camera images and write code, with no task-specific training. Yet in a new scene such an agent sees only a few frames and gets a single attempt. A program written once from these frames breaks when the scene differs, and an agent that acts live discovers each mistake only after it has cost real steps. We present RUA-RSI, recursive self-improvement (RSI) for robot-use agents. The agent rehearses in a world it builds before a...
  </details>

- **2026-12-26** — Farzaneh Farhadi, Maria Chli — [Robust Network Coordination through Information: Feasibility, Optimality, and Computation](http://arxiv.org/abs/2612.43069v1)
  <details><summary>📄 Abstract</summary>
  Information design can coordinate autonomous agents by changing their beliefs, but recommendations become fragile when strategic complementarities create multiple equilibria. We study an informed designer who privately recommends binary actions to agents who interact on an undirected weighted network with nonnegative symmetric complementarities, assuming that they conservatively select the smallest equilibrium. Moving from global to local interactions raises two questions: when do all-or-none po...
  </details>

- **2026-12-26** — Ido Faran, Nathan S. Netanyahu, Elena Roitberg et al. — [Spatio-Temporal Transformers For Long Term NDVI Prediction](http://arxiv.org/abs/2612.43013v1)
  <details><summary>📄 Abstract</summary>
  Satellite Image Time Series (SITS) analysis is essential for understanding environmental dynamics and forecasting future trends. This study introduces a novel spatio-temporal transformer-based model for long-term Normalized Difference Vegetation Index (NDVI) prediction, leveraging Landsat data to address the challenges of modeling complex spatial and temporal dependencies in remote sensing. The proposed framework integrates spatial, temporal, and location-specific embeddings with a transformer a...
  </details>

- **2026-12-24** — Elodie Germani, Fatima Zeineddine, Charbel Mourad et al. — [When Multi-Institutional Dataset Aggregation Masks Shortcut-like Behavior in Foundation Models for Medical Imaging](http://arxiv.org/abs/2612.40841v1)
  <details><summary>📄 Abstract</summary>
  Foundation Models are increasingly used in medical imaging, yet their behavior under severe domain heterogeneity remains poorly understood. We study pretrained image encoders as feature extractors for mammography classification across ten datasets spanning diverse acquisition pipelines, populations, and geographic regions. Classifiers trained on aggregated heterogeneous data exhibit dataset-dependent failure modes, with substantial disparities in error rates, confidence, and calibration across d...
  </details>

- **2026-12-24** — Dongjae Lee, Kihong Heo — [Expecto: Extracting Formal Specifications from Natural Language Description for Trustworthy Oracles](http://arxiv.org/abs/2612.40337v1)
  <details><summary>📄 Abstract</summary>
  Specification-Driven Development (SDD) has emerged as a promising paradigm in software development. This trend is fueled by recent advances in large language models (LLMs) to generate code from user intents expressed in natural language. However, the reliance on natural language specifications introduces ambiguity and challenges in ensuring correctness. To address these problems, we present Expecto, a system that automatically extracts trustworthy formal specifications from natural language inte...
  </details>

- **2026-12-24** — Taolin Zhang, Hanyu Wang, Weizhi Du et al. — [Make: Distributionally Robust Knowledge Editing under Multi-Agent Context Shift](http://arxiv.org/abs/2612.40208v1)
  <details><summary>📄 Abstract</summary>
  Knowledge editing for large language models is usually developed and evaluated in isolated settings. In multi-agent systems, role instructions and peer messages change the retrieval context, and thus edits that succeed on clean prompts can fail during interaction. Editing every agent is one fix, but its cost grows with the number of roles. We instead study a setting in which only one designated agent is edited, and ask whether this single intervention can still improve system-level behavior. We ...
  </details>

- **2026-12-24** — Yifan Chang, Jiangnan Shao, Xiaofeng Wang et al. — [MF-OPD: On-Policy Distillation for Multi-Task Flow VLAs](http://arxiv.org/abs/2612.41128v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models have recently achieved remarkable progress through large-scale pretraining followed by supervised fine-tuning and reinforcement learning, particularly with the emergence of flow-based policies. However, existing post-training methods primarily optimize individual manipulation tasks and struggle to extend to multi-task settings. A promising direction is On-Policy Distillation (OPD), which enables continual policy improvement from student-generated trajectories,...
  </details>

- **2026-12-24** — Weiyao Zhang, Guojin Zhong, Yue Han et al. — [Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback](http://arxiv.org/abs/2612.40783v1)
  <details><summary>📄 Abstract</summary>
  Reusing execution experience is valuable in embodied manipulation because it lets agents improve across episodes without exploring from scratch. However, existing agentic methods mostly summarize past trajectories as text while keeping sensing and control primitives fixed, leaving agents unable to compute 3D geometry or contact criteria across vision, tactile, and force feedback. In long-horizon manipulation, raw multi-turn visual logs also inflate context and obscure whether failures stem from ...
  </details>

- **2026-12-24** — Aymen Fakhreddine — [Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It](http://arxiv.org/abs/2612.41276v1)
  <details><summary>📄 Abstract</summary>
  We investigate how budget-constrained oversight of agents built on large language models (LLMs) distributes human audits across kinds of instruction violations. Such oversight rests on imperfect monitors and a small audit budget, usually spent on the actions the monitors score as most suspicious. Ranking by the true likelihood ratio of the monitor scores maximizes overall violation recall at a fixed budget under the assumed deployment distribution, but overall recall averages over violation type...
  </details>

- **2026-12-24** — Muhammed Abdul Majeed Ameen, Balaji Ganesan, Abhishek Seth et al. — [Explaining Large Entities in Entity Matching](http://arxiv.org/abs/2612.41038v1)
  <details><summary>📄 Abstract</summary>
  Entity matching decides which records describe the same real-world entity. Matchers link records transitively, so one wrong link can merge two organisations into one large entity that a data steward must explain. We cast this as a counterfactual question, namely which small set of shared values would have to be absent for the entity to fall apart into consistent parts, and we check each explanation by hiding those values from the matcher. Our explainer, LEX-CF, reports the values on the weakest ...
  </details>

- **2026-12-24** — Xunzhi Zheng, Dan Xu — [SIFT-4D: Learning Selective Transfer for Feed-forward 4D Reconstruction and Tracking in Real-world Videos](http://arxiv.org/abs/2612.40950v1)
  <details><summary>📄 Abstract</summary>
  Robust 4D reconstruction and tracking are crucial for understanding the dynamic world. While recent feed-forward 4D models scale effectively on synthetic data, adapting them to real-world videos remains largely underexplored. Visual foundation models can provide rich and diverse pseudo-labels from real-world videos to complement training data; however, these labels are inherently noisy, redundant, and unevenly distributed across geometry and motion supervision. Thus, effectively transferring thi...
  </details>

- **2026-12-24** — Yichao Fu, Chao Zhang, Wensong Bai et al. — [SAN: Style-Adaptive Zero-Shot Coordination via Dynamic Partner Inference](http://arxiv.org/abs/2612.40925v1)
  <details><summary>📄 Abstract</summary>
  Zero-shot coordination aims to develop agents that can generalize to unseen human partners without relying on human data. To achieve this, Population-Based Training (PBT) has emerged as a prevailing paradigm, which constructs a diverse partner pool via self-play to enhance the agent's robustness. However, existing PBT frameworks often fail in real-world interactions where human partners exhibit non-stationary strategies and dynamic style switching. To address this challenge, we propose Style Ada...
  </details>

- **2026-12-24** — Wanyun Li, Zipeng Xu, Shiquan Liu et al. — [Semantic-ATDOM: Open-Vocabulary Semantic Active TDOM Generation from UAV Imagery](http://arxiv.org/abs/2612.40864v1)
  <details><summary>📄 Abstract</summary>
  Near real-time semantic TDOM (True Digital Orthophoto Map) generation from UAV imagery is crucial for disaster response, demanding active, low-latency processing during image acquisition. We present Semantic-ATDOM, a novel framework that actively generates semantic 2D panoramic maps via integrating online SfM, incremental 3D Gaussian Splatting (3DGS) optimization, and 2D open-vocabulary segmentation. Specifically, we enhance incremental 3D Gaussian optimization with a hierarchical structure, pro...
  </details>

- **2026-12-24** — Pritam Bikram, Shubhajyoti Das, Arindam Biswas et al. — [Information-Preserving Subgraph Learning with Mamba for Scalable Traffic Speed Prediction](http://arxiv.org/abs/2612.40837v1)
  <details><summary>📄 Abstract</summary>
  Accurate traffic speed prediction is a fundamental requirement for Intelligent Transportation Systems to mitigate congestion, economic losses, and environmental impact. Graph-based models have demonstrated strong predictive capability; however, they often operate on full-scale traffic graphs, leading to redundant information propagation and substantial computational overhead. Moreover, increased model complexity in recent approaches does not necessarily translate to improved scalability or robus...
  </details>

- **2026-12-24** — V. Roshan Joseph, Brani Vidakovic — [Density Estimation through Power Tilting](http://arxiv.org/abs/2612.40810v1)
  <details><summary>📄 Abstract</summary>
  This article proposes an improved kernel density estimator that aims at inferential tasks rather than visualization. The key idea is to introduce a one-parameter power transformation to implement the tilting estimator. We further enhance the estimator by using another one-parameter power transformation to achieve variable bandwidths. The pilot bandwidth is also optimized to further improve the performance. The three parameters are estimated using Bayesian methods, which promotes stable performan...
  </details>

- **2026-12-24** — Rui Wang, Chenhua Sun, Tong Li et al. — [Joint MEC Offloading and Traffic Signal Control via LLM-enhanced Hierarchical DRL](http://arxiv.org/abs/2612.40627v1)
  <details><summary>📄 Abstract</summary>
  The rapid growth of computation-intensive vehicular applications poses increasing challenges to Mobile Edge Computing (MEC), while high mobility and incomplete resource information hinder the effective utilization of vehicular computing resources. We propose JO-LEHD, an LLM-enhanced hierarchical deep reinforcement learning framework for the joint optimization of Traffic Signal Control (TSC) and MEC offloading. JO-LEHD coordinates traffic regulation and task offloading across heterogeneous timesc...
  </details>

- **2026-12-24** — Hirdesh Kumar, S. P. Rajaguru, Brajesh Kumar — [Nonzero phase shift of evanescent acoustic waves in the lower solar atmosphere](http://arxiv.org/abs/2612.40514v1)
  <details><summary>📄 Abstract</summary>
  The phase behavior of acoustic waves in the lower solar atmosphere provides important information about wave propagation. Previous studies have reported nonzero phase shifts in the evanescent frequency range and possible sign reversals near 3.0 mHz, but their observational robustness and physical interpretation remain uncertain. We investigate the phase shifts and travel times of acoustic waves within the photosphere and across the photosphere-chromosphere interface in the quiet Sun, focusing on...
  </details>

- **2026-12-24** — Hafiz Arslan Ramzan, Sadia Ramzan, Tehmina Kalsum et al. — [Transformer-Enhanced Quantum-Inspired Small-World Deep Echo State Network for Speech Emotion Recognition](http://arxiv.org/abs/2612.40426v1)
  <details><summary>📄 Abstract</summary>
  Speech Emotion Recognition (SER) enables empathetic and context-aware human-computer interaction, yet accurate recognition remains difficult because emotional expression is subtle and varies across speakers and recording conditions. This paper proposes the Transformer-Enhanced Quantum-Inspired Small-World Deep Echo State Network (TE-QSW-Deep-ESN). A Transformer encoder first converts Mel-Frequency Cepstral Coefficient (MFCC) sequences into context-aware embeddings that capture long-range tempora...
  </details>

- **2026-12-24** — Yingda Fan, Chonghao Qiu, Rongchao Dong et al. — [Do Embeddings Know the Physical States? A Benchmark for Representations of Environmental Ecosystems](http://arxiv.org/abs/2612.40380v1)
  <details><summary>📄 Abstract</summary>
  Deep learning-based approaches in scientific modeling, including end-to-end models, self-supervised encoders, and time-series foundation models, use embeddings as compact representations intended to capture the underlying state of a physical system. Yet, whether these embeddings actually preserve the information needed to characterize that state remains largely untested. We present a benchmark for frozen embeddings across three environmental systems, including 509 U.S. river basins from CAMELSH ...
  </details>

- **2026-12-24** — Sicen Guo, Han Luo, Yukki Hong et al. — [MulGeCa: Anchoring Scattered Semantic Representations to Physical Entities](http://arxiv.org/abs/2612.40363v1)
  <details><summary>📄 Abstract</summary>
  Recent open-vocabulary segmentation methods leverage pretrained vision-language models (VLMs) to recognize arbitrary text queries beyond the constraints of closed-set categories. Despite their promise, adapting image-level vision-language representations to dense pixel-level prediction remains fundamentally challenging. Semantic representations from VLMs are often scattered and weakly structured, making it difficult to bind open-vocabulary concepts to their corresponding physical entities. To so...
  </details>

- **2026-12-23** — Tom Kuipers, Amirmohammad Farzaneh, Osvaldo Simeone — [Robust Calibration of Interactive Verification Systems for LLM Agents](http://arxiv.org/abs/2612.40035v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents often generate their responses based on external content, such as retrieved passages and tool outputs, which an attacker can poison. We study an interactive protocol in which an uncertified verifier, such as an LLM judge, interrogates the agent over several rounds to reach a conclusion about the validity of the response. We focus on the problem of calibrating the verifier's decision to ensure that the verification error stays below a target level with high proba...
  </details>

- **2026-12-23** — Yukun Chen, Jiayuan Li, Yige Liu et al. — [From Security to Safety: Towards Non-Adversarial Risks of AI Agents](http://arxiv.org/abs/2612.40619v1)
  <details><summary>📄 Abstract</summary>
  As AI agents increasingly enter production workflows and take autonomous actions, ensuring their safe and reliable operation becomes critical for real-world deployment. While existing research has extensively studied adversarial threats in Agent Security, Agent Safety risks arising in non-adversarial settings remain insufficiently clarified and explored. To bridge this gap, we clearly clarify Agent Safety risks as non-adversarial risks: harms caused by agents autonomously taking unsafe actions u...
  </details>

- **2026-12-23** — Kai Pei, Jiaqi Shan, Boyu Yang et al. — [Virtual Hand: Test-Time Grasp Canonicalization for Sim-Trained VLAs in Precision Insertion](http://arxiv.org/abs/2612.40013v1)
  <details><summary>📄 Abstract</summary>
  Simulation offers scalable demonstrations for precision insertion, but vision-language-action (VLA) policies fine-tuned on them face two sim-to-real gaps, namely an appearance gap and an in-hand offset that long parts amplify until insertion fails. An intuitive fix rotates the gripper to align the part with the socket. However, it fails even in simulation, since the rotated gripper is out-of-distribution. Grasp randomization requires new training data and retraining, and in simulation its succes...
  </details>

- **2026-12-23** — Alexander Gerstenberger, Kazuki Irie, Pavel Golik et al. — [Domain Robust, Fast, And Compact Neural Language Models](http://arxiv.org/abs/2612.39947v1)
  <details><summary>📄 Abstract</summary>
  Despite advances in neural language modeling, obtaining a good model on a large scale multi-domain dataset still remains a difficult task. We propose training methods for building neural language models for such a task, which are not only domain robust, but reasonable in model size and fast for evaluation. We combine knowledge distillation from pretrained domain expert language models with the noise contrastive estimation (NCE) loss. Knowledge distillation allows to train a single student model ...
  </details>

- **2026-12-23** — Bjarne Bergh, Nicholas LaRacuente — [Maximally universal quantum protocols](http://arxiv.org/abs/2612.39635v2)
  <details><summary>📄 Abstract</summary>
  Asymptotic rates in quantum information theory are usually derived for i.i.d. sources $ρ^{\otimes n}$ of a known state $ρ$, but protocols can often be made robust either against uncertainty in $ρ$, or a relaxation of the i.i.d. assumption. We ask, for a given task and rate: What is the largest class of sources, closed under permutations of the sites, on which a single universal protocol succeeds? For many tasks this has a surprisingly simple answer: It contains all (possibly non-i.i.d.) sources ...
  </details>


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 17 papers

- **2026-12-28** — Zhenyu Liu, Zheng Gao, Xiaoyu Li et al. — [RenderMark: Watermarking Provenance from LLM-Generated Code to Video](http://arxiv.org/abs/2612.44411v1)
  <details><summary>📄 Abstract</summary>
  Large language models increasingly produce explainer videos and animated charts by writing programs that a renderer executes. After rendering, only the video circulates, so a watermark in the source code that leaves the frames unchanged cannot be checked. Post-hoc pixel watermarks remain applicable, but they add spatial residuals to the flat fills and sharp edges that dominate this content, and in our tests one pass of super-resolution erases nearly all of them. To address this, we propose Rende...
  </details>

- **2026-12-28** — Shiyao Xie, Pengwei Shao, Xiantong Zou et al. — [An Entity-Criterion-Action graph for cross-specialty SGLT2 inhibitor guidance: knowledge representation and clinical decision support](http://arxiv.org/abs/2612.44854v1)
  <details><summary>📄 Abstract</summary>
  Objective. To represent SGLT2 inhibitor prescribing recommendations from Chinese and international guidance as a computable, provenance-preserving Entity-Criterion-Action (ECA) graph, and to test whether an ECA graph-based computer-interpretable guideline (GCIG) with deterministic rule execution yields reliable patient-level prescribing decisions. Methods. Recommendations from 21 Chinese and 4 international guidance documents were converted into a graph linking clinical entities, patient-state c...
  </details>

- **2026-12-28** — Zeyu Cao, Jessica Zhao, Ke Bai et al. — [QuantitativeFinance-Bench: Benchmarking AI Agents on Real-World Quantitative Finance Tasks](http://arxiv.org/abs/2612.44333v1)
  <details><summary>📄 Abstract</summary>
  Evaluating language models on quantitative finance tasks is challenging because such tasks require simultaneous mathematical rigor, domain expertise, and data engineering in a single executable artifact. We introduce QuantitativeFinance-Bench (QF-Bench), an execution-grounded benchmark for the computational core of professional quantitative finance. We have four main contributions. First, we curate 86 practitioner-authored tasks spanning derivatives pricing, fixed income, credit, risk management...
  </details>

- **2026-12-28** — Enson Zheng, Yifei Qi, Winston La et al. — [SteMy: Designing Agentic AI to Support Biology Lab Workflows](http://arxiv.org/abs/2612.45214v1)
  <details><summary>📄 Abstract</summary>
  Agentic AI is increasingly capable of supporting scientific work, yet how such agents should fit the situated, longitudinal, and physically constrained nature of laboratory research remains unclear. Through 10 months of embedded observation and co-design with eight stem cell researchers, we identified challenges in experimental work and stakeholder expectations for agentic support. These findings informed SteMy, an agent ecosystem distributing support across five roles spanning planning, executi...
  </details>

- **2026-12-28** — Dushyant Singh Chauhan, Nils Lukas — [PathBalance: Diagnosing Path-Load Imbalance in Dense Language Models](http://arxiv.org/abs/2612.44529v1)
  <details><summary>📄 Abstract</summary>
  Dense language models expose no explicit routing distribution, yet fine-tuning can concentrate their internal computation in a small subset of attention heads, MLP neurons, and residual-stream dimensions. We study this phenomenon as path-load imbalance, measuring activation strength (A), gradient pressure (G), and activation-gradient attribution (C). On Intermediate Algebra, after the best checkpoint, the top 2% of MLP neurons increase their share of attribution load from 15% to 72%, and the top...
  </details>

- **2026-12-28** — Yibo Liu, Guolong Zheng, Huizhen Huang et al. — [Diagnosing and Mitigating Cross-Entity Binding Errors through Attention Head Interventions](http://arxiv.org/abs/2612.44462v1)
  <details><summary>📄 Abstract</summary>
  Large language models can faithfully reproduce information from a context yet attribute it to the wrong entity. This raises a fundamental question about how models associate retrieved information with the entities it describes. We investigate this phenomenon by measuring attention competition between the queried entity and other entities in the context. We identify a sparse subset of attention heads, which we call Binding Heads, whose attention patterns reliably predict cross-entity attribution ...
  </details>

- **2026-12-28** — Li Zhou, Junling Wu, Lutong Yu et al. — [IncluESD: Towards Inclusive Emotional Support Dialogue Systems](http://arxiv.org/abs/2612.44147v1)
  <details><summary>📄 Abstract</summary>
  Emotional support dialogue systems need to understand not only individuals' emotional experiences but also whether cultural factors shape their concerns and support needs. However, cultural relevance is not always evident from dialogue: overlooking relevant cultural factors may lead to inadequate support, while making unsupported cultural assumptions may result in inappropriate responses.To address this challenge, we propose a structured framework for culturally calibrated emotional support, whi...
  </details>

- **2026-12-27** — Akash Mukherjee — [Blinding Production Activation Monitors with Attacker-Chosen Span Boundaries](http://arxiv.org/abs/2612.43448v1)
  <details><summary>📄 Abstract</summary>
  Activation probes are now a production safety layer: small classifiers that read a model's hidden states mid-inference and flag a request before the model answers it, cheap enough to run on every request. OpenAI relies on them in GPT-5.6, Google ships them for Gemini, and many monitor frontier open-weight models using probes.   Formally a probe is a readout applied to a pooled vector: $f(X) = g(\varphi(X))$, where the pooling function $\varphi$ selects which token positions enter the pool. Almos...
  </details>

- **2026-12-27** — Mithil Salunkhe, Shubeeksh Kumaran, Hunar Pasricha et al. — [Tool Marks: Tracing Distilled Models Through Their Tool Calls](http://arxiv.org/abs/2612.43650v1)
  <details><summary>📄 Abstract</summary>
  Policymakers and frontier labs are increasingly working to prevent illicit distillation, citing missing safeguards, intellectual property, and geopolitical risks. However, existing allegations rely on proprietary API traffic while closed models hide their chains of thought, making it difficult for third parties to verify such claims. We show that independent stylistic attribution is possible given released weights and public agentic tool calls, which stay visible and leave many equivalent ways t...
  </details>

- **2026-12-27** — Weixiao Zhou, Xianfu Cheng, Zhoujun Li et al. — [Reinforcing Multi-Dimensional Summarization via Global-to-Local Advantage Redistribution for Fine-Grained Credit Assignment](http://arxiv.org/abs/2612.43805v1)
  <details><summary>📄 Abstract</summary>
  Text summarization aims to condense a source input into a brief summary whose quality is inherently multi-dimensional. Although modern large language models can produce fluent and coherent summaries, they still struggle to satisfy the requirements of completeness, conciseness, and faithfulness simultaneously. Reinforcement learning offers a way to optimize multi-dimensional summarization by turning feedback on these quality aspects into a reward signal. However, existing approaches (e.g., GRPO) ...
  </details>

- **2026-12-27** — Jun Gao, Xiaobin Rong, Dahan Wang et al. — [CoReSep: Input Composition for Unifying Speech Separation and Target Speaker Extraction with a Pretrained Speech Foundation Model](http://arxiv.org/abs/2612.43705v1)
  <details><summary>📄 Abstract</summary>
  Speech separation (SS) and target speaker extraction (TSE) share the goal of disentangling overlapping speakers, motivating unified modeling. However, existing unified systems either extend acoustically driven separation backbones with speaker-selection mechanisms, tying source attribution to acoustic evidence, or use single-stream language-model generation that requires repeated inference for multi-speaker SS without explicit cross-stream coordination. We introduce CoReSep, a unified SS and TSE...
  </details>

- **2026-12-27** — Dongsik Yoon, Jongeun Kim, Bogyung Park et al. — [Does Synthesized Audio Help Action Recognition Beyond Its Predicted Label?](http://arxiv.org/abs/2612.43522v1)
  <details><summary>📄 Abstract</summary>
  Pretrained generative models are increasingly used to support robot learning, but a downstream gain does not by itself identify which component of a generation pipeline provides the benefit. We study this attribution problem in a controlled human-action recognition setting. We synthesize audio for every clip of NTU RGB+D 60 with a quality-gated pipeline (Qwen3-VL prompting followed by MMAudio); an RGB+audio recognizer trained on it improves over a reproduced RGB-only baseline on X-Sub and loses ...
  </details>

- **2026-12-24** — Cheng Liu, Xingyu Li, Xiaolei Liu — [Memory Is Not Permission: Guarding Tool Calls Driven by Agent Long-term Memory](http://arxiv.org/abs/2612.40629v1)
  <details><summary>📄 Abstract</summary>
  Long-term memory enables large language model (LLM) agents to reuse information across sessions, but also lets poisoned, tampered, or stale memories influence actions with external effects. Malicious memories can steer an agent to populate sensitive tool arguments with unauthorized values. The fundamental problem is that systems conflate the informational use of memory with authority over tool arguments. Memory derivations such as summarization, merging, updating, and replay can further detach i...
  </details>

- **2026-12-24** — Lei Wang — [Geometry-First Pretraining: Distilling Environment-Invariant Skeleton Structure into Lightweight Convolutional WiFi CSI Encoders for Cross-Environment Activity Recognition](http://arxiv.org/abs/2612.41064v1)
  <details><summary>📄 Abstract</summary>
  Cross-environment deployment is a central WiFi CSI bottleneck: on MMFi (27 categories, four environments), within-domain accuracy is 0.9386 while zero-shot leave-one-environment-out (LODO) collapses to 0.2471. A three-modality attribution localizes the failure to the CSI observation layer: action semantics are environment-invariant (skeleton 0.9973 LODO, mmWave 0.5185, CSI 0.2471), and two falsifications close the zero-label route. Our alternative is geometry-first pretraining: regress pelvis-re...
  </details>

- **2026-12-24** — Xiaoyu Li, Penghao Jiang, Bokang Zeng et al. — [Which Repairs Would Have Failed? Partial Identification of Watermark Effects in Coding Agents](http://arxiv.org/abs/2612.41014v1)
  <details><summary>📄 Abstract</summary>
  A watermark is a signal embedded in a record to help verify its origin or integrity. A file read inserted to mark a coding agent's log also changes what the agent sees. Which successful repairs would have failed after the read? We show that two ways of pairing runs can preserve both policies and the joint law of test outcomes, yet assign losses to complementary sets of successful histories. Under squared loss, Bayes risk for prediction from both runs is nonincreasing in history length, whereas m...
  </details>

- **2026-12-24** — Tianhao He, Yonghao Hu, Ruben Jöres et al. — [LLM Personas as Creative Partners: How Synthetic Stakeholder Roles Shape Video-Based Ideation](http://arxiv.org/abs/2612.40674v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) are increasingly used to support video-based ideation, yet little is known about how the conversational role an LLM adopts shapes that support. In a between-subjects experiment with 40 design practitioners, we compared three conditions: the Bus Driver role, representing a stakeholder persona, the Colleague role, representing a co-designer persona, and a generic Baseline. While the role-specific conditions generated more relevant and realistic ideas than the Baseline ...
  </details>

- **2026-12-24** — Wenyan Peng — [Exact Information States for Bounded-Budget Multi-Agent Recovery and Fault-Support Attribution](http://arxiv.org/abs/2612.40230v1)
  <details><summary>📄 Abstract</summary>
  A coordinator delegates an exclusive resource to $m$ agents; after asynchronous revocation, agent $i$ may execute up to $K_i \in \mathbb{N}_0$ stale operations. We study worst-case recovery and post-hoc fault-support attribution under budgets $K \in \mathbb{N}_0^m$, attribution meaning fault-count support compatibility or unanimity, not causality. Separated logs yield a rectangular envelope (Theorem 1), Level-0 Pareto antichains are exact for recovery (Theorem 2), and projected antichains $Quot_...
  </details>


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 4 papers

- **2026-12-28** — Peng Zhang, Xiaojing Ma, Zilong Wang et al. — [Forget as if Never Learned: LLM Unlearning by Agentic Weight Programming](http://arxiv.org/abs/2612.44693v1)
  <details><summary>📄 Abstract</summary>
  Unlearning should leave a language model as it would be had it never seen the forgotten data. We treat this as a causal question: learning the data is a treatment, and unlearning should remove exactly its effect. Every forgotten fact then has its own target, the loss it would have under a model that never learned it. We prove that the forgotten and the retained data cannot reveal these targets, so training objectives cannot know where to stop. The base model and newly invented facts can: on 15 r...
  </details>

- **2026-12-28** — Peng Cui, Xiaotian Lin, Hongcheng Gao et al. — [Suppression or Relocation? Safe-Anchored Relocation for LLM Unlearning](http://arxiv.org/abs/2612.44629v1)
  <details><summary>📄 Abstract</summary>
  Large language model unlearning seeks to remove unwanted knowledge without costly retraining. Prevailing unlearning methods typically rely on suppression-based approaches that lower the probability of specific responses. However, our diagnostic analysis across five baselines reveals that much of the suppressed probability mass consistently flows toward the model's original top-$k$ preferences, which may continue to reveal forgotten knowledge through similar expressions. We identify that the root...
  </details>

- **2026-12-27** — T. Y. Tsui — [Synthetic Lethality in Language Models](http://arxiv.org/abs/2612.43095v1)
  <details><summary>📄 Abstract</summary>
  Synthetic lethality is a concept well known in genetics. Two genes are synthetic lethal when removing either of them does not kill a cell but removing both does. We observe a similar effect in the components of language models: removing a single component barely changes a behavior, but removing a whole set of components breaks it. Removing one component at a time therefore cannot tell us which components are necessary. However, small effects that add up also form such sets, and a threshold on ho...
  </details>

- **2026-12-24** — Sihang Zhao, Shaoyi Zheng, Jiahan Li et al. — [What Really Changes When a Language Model Unlearns a Skill?](http://arxiv.org/abs/2612.40214v1)
  <details><summary>📄 Abstract</summary>
  When a language model unlearns a skill, an incorrect answer may reflect three distinct mechanisms: a failure to activate the skill's underlying computation in response to its name, suppression of the computation itself, or inhibition of the output of retained information. We ask which parts existing unlearning methods suppress. We teach OpenMath-Nemotron 1.5B and 7B eight synthetic arithmetic and lookup-table operators with known dependencies, and compare unlearned models with oracles trained wi...
  </details>


### 📂 agent-safety
*Agent 安全框架 / Agent Safety Frameworks* — 1 papers

- **2026-12-24** — Muralidhar Kurni, Ramesh Krishnamaneni — [When Can a Disconnected Agent Act? Budgeted Policy Leases and Safe Abstention Under Stale State](http://arxiv.org/abs/2612.41317v1)
  <details><summary>📄 Abstract</summary>
  An AI agent may plan offline without current authority to invoke tools. We study sound authorization under stale policy state using timebounded, authority-enforced predicate commitments (policy leases), not cached verdicts. Budgeted lease selection maximizes weighted certifiable ALLOW and DENY decisions under a flexibility floor; this objective is distinct from action continuation. For independent policy modules with tree-shaped task interactions, adaptive channel-factored inference (ACFI) compu...
  </details>


### 📂 benchmark
*安全评测与基准 / Safety Benchmarks & Evaluation* — 1 papers

- **2026-12-27** — Matthew J. Vowels, Apoorv Jha, Shivali Sharma et al. — [Who Plays the Patient? Benchmarking LLMs for Patient Simulation](http://arxiv.org/abs/2612.43663v1)
  <details><summary>📄 Abstract</summary>
  Patient simulators are important for benchmarking and safety evaluation of conversational AI. GPT-4o has shown promise in this role, but its scheduled retirement means that we need alternatives which balance patient realism against cost. Our reference comprises 55 voice conversations between adults seeking support and Amanda, a GPT-4o chatbot. We compare 22 model configurations from Google, Anthropic and OpenAI playing the patient in 88 scenarios, with GPT-4o following an equivalent therapist pr...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 4 papers

- **2026-12-28** — Georgios Syllas, Kosmas Kritsis, Georgios Paraskevopoulos et al. — [AthenaTTS-Bench: Evaluation Framework for Complex Linguistic Challenges in Modern Greek](http://arxiv.org/abs/2612.44674v1)
  <details><summary>📄 Abstract</summary>
  Text-to-speech (TTS) quality is high for high-resource languages, but evaluation infrastructure remains scarce elsewhere. We introduce AthenaTTS-Bench, a stratified benchmark and   evaluation framework for Modern Greek, targeting phenomena that challenge TTS: gender-agreeing numeral expansion, acronym reading-style ambiguity, abbreviations, punctuation, and   Greek-English code-switching. We evaluate eight open-weight systems from four model families (VITS, Chatterbox, Parler-TTS, and MMS-TTS), ...
  </details>

- **2026-12-28** — Tareq Alsaleh, Bilal Farooq — [A Utility-Grounded Language Model for Mode Choice Across Heterogeneous Travel Surveys](http://arxiv.org/abs/2612.45041v1)
  <details><summary>📄 Abstract</summary>
  We develop a utility-grounded language model (UGLM) for mode choice that learns from heterogeneous travel surveys within a single architecture while retaining survey-specific variables and explicitly accommodating missing information. A domain-specific survey language represents traveller characteristics, trip conditions and transport alternatives through a common vocabulary and grammar. The model combines two complementary learning heads through a shared decoder: an autoregressive language-mode...
  </details>

- **2026-12-24** — Shengqiong Wu, Michael Ying Yang, Long Chen et al. — [Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions](http://arxiv.org/abs/2612.41457v1)
  <details><summary>📄 Abstract</summary>
  Scene graphs were introduced to describe the objects in an image and the relations between them. Researchers have since extended them to environments observed from many viewpoints, to scenes that change over time, and to states over which embodied agents plan and act. Multimodal foundation models are trained to answer questions about objects, their attributes, and their relations without explicit scene graphs, so it is not evident when an explicit scene graph is worth building. This survey exami...
  </details>

- **2026-12-24** — Adib Sakhawat, Syed Rifat Raiyan — [Ideomimicry: Language Models Adopt the Political Stance of What They Read and Whom They Talk To](http://arxiv.org/abs/2612.40735v1)
  <details><summary>📄 Abstract</summary>
  Questionnaire audits assume that a language model's context-free answers reflect its own political views, whereas deployed models respond after processing retrieved text, user cues, and ongoing dialogue. We fix one questionnaire of 82 Voting Advice Application statements (48 unique) that place a model on the Chapel Hill Expert Survey (CHES) map of European parties, varying only the context around each question. Across 24 models (half of them decision models returning answer probabilities), conte...
  </details>


### 📂 other
*其他安全相关 / Other Security-Related* — 202 papers

- **2026-12-28** — Alberto Fernández-Hernández, Cristian Pérez-Corral, Jose I. Mestre et al. — [What a Compressed Model Reveals About Its Owner's Private Data](http://arxiv.org/abs/2612.45198v1)
  <details><summary>📄 Abstract</summary>
  Companies that adapt a public model to their business often release a smaller version of it. One way to shrink it, neuron absorption, removes neurons and refits the remaining weights by least squares, so that the small model still behaves like the original on a calibration set. When that set is the company's own documents, the refit is a small, closed-form fine-tuning on private data whose result is published with the model. We show that the refit leaks information about those documents to anyon...
  </details>

- **2026-12-28** — Yaoshuo Wu, Haiqin Yang, Zhong Ming — [Accuracy Is Not Validity: Construct Validity Auditing for LLM Essay Graders](http://arxiv.org/abs/2612.45094v1)
  <details><summary>📄 Abstract</summary>
  In automated English essay scoring, quadratic weighted kappa (QWK) with human scores remains the de facto standard for large language model (LLM) graders. However, QWK on unmodified essays does not reveal whether irrelevant text can inflate scores. Building on prior two-sided behavioral testing, we introduce the Construct Validity Margin (CVM), which compares score inflation from irrelevant edits against score drops from content degradation in units of single-human-rater noise. Evaluating eight ...
  </details>

- **2026-12-28** — Shi Tang, Zirui Chen, Jiaqi Zheng et al. — [Cryptanalytic Extraction of Multi-Layer Mixture-of-Experts Transformers](http://arxiv.org/abs/2612.45023v1)
  <details><summary>📄 Abstract</summary>
  Cryptanalytic extraction recovers the parameters of a neural network from its answers to chosen queries. Recent attacks reach multi-layer Transformers, mostly with dense feed-forward layers. Many current language models instead use a mixture of experts (MoE), where a router in every layer sends each token to a few of many experts. The routing makes the output of the model discontinuous, and each expert is used only on the inputs that select it.   We study the extraction of a multi-layer MoE Tran...
  </details>

- **2026-12-28** — Huu-Tai Phung, Chun-Hung Wu, Yen-Kuan Ho et al. — [NICER: Neural Image Codecs with Randomness for Perceptual Quality Adaptation](http://arxiv.org/abs/2612.44640v1)
  <details><summary>📄 Abstract</summary>
  Neural image codecs often produce blurry reconstructions at low bit rates. While perceptual codecs and quality enhancement methods improve perceptual quality, they often require complex adversarial training or incur excessive decoding overhead. To address these limitations, we propose NICER, which introduces randomness on the decoder side to steer existing neural image decoders towards perceptually realistic reconstructions without retraining the entire codec. NICER employs Noise Transform modul...
  </details>

- **2026-12-28** — Ko Fujimura — [Grant Once, Revoke Everywhere: Cross-Application AI Agent Authorization via On-Chain Credentials](http://arxiv.org/abs/2612.44375v1)
  <details><summary>📄 Abstract</summary>
  A human who delegates work to an autonomous agent must be able to grant, inspect, time-bound and unilaterally revoke its authority across every tool it may touch: Model Context Protocol (MCP) servers, web APIs, smart contracts. Where authorization is administered application by application, each keeps its own subject-role list and revocation path, so one delegation is administered repeatedly and a stale copy outlives the principal's intent. We present an architecture in which role membership is ...
  </details>

- **2026-12-28** — Jeremias Shadbolt, Henri Hansen, Juho Kanniainen — [RISTO and Intraday Context: Factored Order Book Tokenization and Session Memory for Predicting Limit Order Book Mid-Price Direction](http://arxiv.org/abs/2612.45357v1)
  <details><summary>📄 Abstract</summary>
  We study two aspects of predicting mid-price direction from limit order book (LOB) events: input representation and temporal modeling. We evaluate discrimination, discrimination by confidence, calibration, and inference latency on 94 days of LOBSTER data for AAPL, TSLA, and NVDA. To isolate the representation, we fix an LSTM and a Transformer classifier and vary only the input. We introduce RISTO (Relative Invariant Structured Tokenization for Order Books), a factored tokenizer that combines dis...
  </details>

- **2026-12-28** — Jiakun Fan, Min Xiao, Jiahao Liu et al. — [DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding](http://arxiv.org/abs/2612.45354v1)
  <details><summary>📄 Abstract</summary>
  Parallel speculative drafters condition on target hidden states to propose multiple tokens in a single forward pass. As sequences grow longer, caching and attending to the full history of hidden states becomes increasingly expensive. Restricting the drafter to a local window bounds both costs but can exclude earlier passages that recur later in generation. We show that a small subset of target attention heads preferentially attends to positions whose subsequent tokens match the upcoming continua...
  </details>

- **2026-12-28** — Ivaxi Sheth, Padmanabh Pande, Diana Maria Avram et al. — [Memory Is Not Enough: Multi-Axis Utilization of Long-Term Memory in LLMs](http://arxiv.org/abs/2612.45291v1)
  <details><summary>📄 Abstract</summary>
  Conversational assistants built on large language models (LLMs) store memories from past interactions to personalize their responses. Managing this memory involves four stages: addition, update, retrieval, and utilization. Most prior work focuses on the first three stages. The fourth stage, utilization, where the model uses the retrieved memories to respond, has received far less attention. We show that having the right memory in context does not mean the model uses it appropriately. In this pap...
  </details>

- **2026-12-28** — Chamara Vishwajith, Kalupahana Liyanage Kushan Sudheera, Dineth Jayakody — [SinhalaLM: A Compute-Efficient Language Model Trained from Scratch for Sinhala](http://arxiv.org/abs/2612.45263v1)
  <details><summary>📄 Abstract</summary>
  Mainstream multilingual Large Language Models (LLMs) still offer limited support for low-resource languages such as Sinhala. We present SinhalaLM, a 32.85M-parameter decoder-only language model trained from scratch on a Sinhala corpus using a compute-aware sizing heuristic. We compare it, under a matched protocol, with SinLlama, a continually pretrained Llama-3-8B adaptation for Sinhala, on the three text-classification benchmarks of the original SinLlama study (sentiment, news category, writing...
  </details>

- **2026-12-28** — Linru Zhang, Jiahao Zhong, Yongsen Zheng et al. — [CtrlFormer: Efficient Non-Interactive Secure Transformer Inference without Feature Explosion](http://arxiv.org/abs/2612.45185v1)
  <details><summary>📄 Abstract</summary>
  Fully homomorphic encryption (FHE) enables non-interactive, secure transformer inference. Despite numerous efforts to optimize FHE algorithms and replace non-polynomial functions with FHE-friendly alternatives, existing approaches still suffer from feature explosion and low inference efficiency. To address these issues, we propose CtrlFormer, a novel FHE-based transformer inference framework. Firstly, we propose a bounded, FHE-friendly Softmax alternative that avoids the feature explosion presen...
  </details>

- **2026-12-28** — Tom Cohen, Sheer Karny, Yasith Samaradivakara — [SIQ2-Long: Evaluating Evidence Retrieval for Long-Horizon Social Reasoning](http://arxiv.org/abs/2612.45089v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) have made significant progress in social reasoning, with open-source models exceeding 70% accuracy on Social-IQ 2.0. Yet these benchmarks offer models a considerable advantage: they are told, implicitly, where to look. In realistic social interactions, the evidence needed to answer a question may be buried within a much longer sequence of events. Can models find it? We first evaluate five frontier VLMs on progressively longer video inputs. Extending Social-IQ 2.0 cl...
  </details>

- **2026-12-28** — Bill X. Huang, Hui Xie, Jinxin Yao et al. — [Gamification Is All You Need](http://arxiv.org/abs/2612.45075v1)
  <details><summary>📄 Abstract</summary>
  We propose a cloud robotics architecture based on a persistent multiplayer world shared by human teachers and AI agents. HARIX Cloud Brain maintains the digital-twin world model. The super-agent plays the game as the robot apprentice and controls the robot's digital twin. The human teacher acts as mentor and can take over the same avatar to demonstrate or correct a motion. The cloud computing platform runs the world and configures groups of large models to work together. The Robot Connect Unit (...
  </details>

- **2026-12-28** — Jiuyi Zheng, Gan Xu, Yizhen Wang et al. — [What Online Attention Measures and Misses: Evidence from Fresh Produce Markets](http://arxiv.org/abs/2612.45059v1)
  <details><summary>📄 Abstract</summary>
  Social sensing systems often use discussion volume to monitor real-world disruptions. Yet the events that attract the most attention may differ from those with the largest price movements, and stable discussion volume can conceal changes in public concerns. We investigate these two measurement problems in four U.S. fresh produce markets. We link 225,926 Reddit posts and comments to public health notices, shipment records and over one million wholesale price observations. Our framework combines e...
  </details>

- **2026-12-28** — Yuxuan Zhang, Dongxia Liu, Jiaming Liu et al. — [CodeVFX: Programmable Proxies for Controllable and Editable Visual Effects](http://arxiv.org/abs/2612.44984v1)
  <details><summary>📄 Abstract</summary>
  Visual effects (VFX) integrate synthetic events into filmed or generated scenes. However, existing video generation methods lack fine-grained controllability and editability, often requiring repeated sampling without guaranteeing satisfactory results. We introduce CodeVFX, a novel framework that unifies fine-grained control and multi-round editing of visual effects through programmable proxies. Our key insight is to encode an effect's timing, placement, and appearance in an executable program th...
  </details>

- **2026-12-28** — Guanyi Qin, Bohan Fu, Wenjie Liao et al. — [Pair-IQA: Reference-based Image Quality Assessment via Guided Inspection](http://arxiv.org/abs/2612.44806v1)
  <details><summary>📄 Abstract</summary>
  Owing to their strong semantic understanding and reasoning capabilities, vision-language models (VLMs) have been successfully employed for blind or no-reference image quality assessment (IQA). While these capabilities offer a basis for comparing an image with a content-aligned reference of it, existing VLM-based IQA methods often focus on their shared content while overlooking their differences in textures, edges, and artifacts that determine perceptual preference. To address this challenge, we ...
  </details>

- **2026-12-28** — Yuxuan Fu, Ruiqing Wang, Xiaoyu Tan et al. — [The Confidence Trap in Diffusion MLLMs: How Unmasking Order Shapes Visual Hallucination](http://arxiv.org/abs/2612.44766v1)
  <details><summary>📄 Abstract</summary>
  Diffusion Multimodal Large Language Models (dMLLMs) break left-to-right decoding by unmasking tokens in arbitrary order, typically guided by model confidence. Intuitively, unmasking high-confidence tokens first should anchor reliable visual facts. Across three heterogeneous dMLLMs (LLaDA-V, Dream-VL, and MMaDA), however, we identify a Confidence Trap: local confidence is misaligned with visual faithfulness because it conflates linguistic predictability with image-specific support. Under confiden...
  </details>

- **2026-12-28** — Peng Zhang, Xiaojing Ma, Zilong Wang et al. — [Agentic Weight Programming: Gradient-Free Fine-Tuning that Learns New Tasks While Preserving Safety](http://arxiv.org/abs/2612.44735v1)
  <details><summary>📄 Abstract</summary>
  Fine-tuning an aligned language model on benign data can erode its safety. We prove that in a trained weight matrix, the first gradient step on a task loss alone disturbs any overlapping input for almost every task signal, whereas an edit with a control penalty needs only linearly independent task and control spans. We introduce Agentic Weight Programming, in which an LLM agent, Astra, inspects benign activations, writes code to edit the weights without target gradients, and tests candidates on ...
  </details>

- **2026-12-28** — Zihang Li, Qian Ye, Zhen Wang et al. — [WanDrive: Factorized Conditioning for Multi-View Driving Video Generation](http://arxiv.org/abs/2612.44723v1)
  <details><summary>📄 Abstract</summary>
  Controllable multi-view driving video generation requires integrating textual semantics, camera geometry, object motion, and road topology, which differ in how they are represented and where they guide generation. Existing methods often process these heterogeneous conditions through shared cross-attention or a unified ControlNet, which may cause cross-condition interference and expensive model adaptation. To alleviate this limitation, we propose WanDrive, a factorized conditioning framework that...
  </details>

- **2026-12-28** — Haoxing Chen, Kun Chen, Xueyi Chen et al. — [LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex](http://arxiv.org/abs/2612.44721v1)
  <details><summary>📄 Abstract</summary>
  We introduce LLaDA3.0-Live, an open-source full-duplex speech-to-speech model integrating a streaming audio encoder, a 7.9B mixture-of-experts language backbone Thinker (1.3B active), and an expressive streaming audio decoder (Talker). Designed for real-time interaction, it aligns perception, generation, and delegation along a unified causal timeline to handle pauses, backchannels, and interruptions. For advanced delegation such as search and computer-use agents, it decouples dialogue from backg...
  </details>

- **2026-12-28** — Wuyang Li, An Cheng, Zhongjian Wang et al. — [Bringing Imagination to Life in Generative Augmented Reality](http://arxiv.org/abs/2612.44688v1)
  <details><summary>📄 Abstract</summary>
  How can we bring users' imagination to life? We study generative augmented reality (GenAR), which transforms live camera streams into augmented videos through natural-language instructions. Our goal is to make imagined content look, move, and persist as a natural part of the observed world. This requires overcoming two key challenges: (1) limited long-term stability under changing viewpoints and scenes, and (2) limited dynamic realism of generated content. To tackle these issues, we present Glim...
  </details>

- **2026-12-28** — Danilo Carneiro — [Local well-posedness for the fifth-order KdV equation in Fourier-Lebesgue spaces](http://arxiv.org/abs/2612.44677v1)
  <details><summary>📄 Abstract</summary>
  We consider the Cauchy problem for the fifth-order Korteweg-de Vries equation on the real line, posed in the Fourier-Lebesgue spaces $\mathcal{F}L^{s,p}(\mathbb{R})$. Via an infinite normal form reduction and a nonlinear change of variables, we are able to transform the nonlinearities in a way that isolates the good and bad frequency regimes, obtaining a new fifth-order KdV-type equation in which each nonlinearity is better behaved, at the expense of having to deal with an infinite number of non...
  </details>

- **2026-12-28** — Yusuf Talha Başak, Yusuf Faruk Güldemir, Yousef Alkhanafseh et al. — [Limited Relative Precision in Time Series Foundation Models: A Diagnosis on Nearly Deterministic Series](http://arxiv.org/abs/2612.44540v1)
  <details><summary>📄 Abstract</summary>
  The easiest series to forecast should be those that are almost completely determined by their past. We show that the neural forecasters we tested fail on exactly these series: on simulated autoregressive series of this kind, the avoidable error is larger than the noise itself in 50-95% of the forecasts of 18 public foundation models and in 24% of the forecasts of transformers that we trained on autoregressive processes, while Burg's classical method almost never fails. What these networks lack i...
  </details>

- **2026-12-28** — Hamed Razavi — [Validator Acceptance Alone Does Not Establish Behavioral Fidelity: Auditing Synthetic Benchmarks for LLM Agents](http://arxiv.org/abs/2612.44534v1)
  <details><summary>📄 Abstract</summary>
  Synthetic benchmarks for tool-using LLM agents are usually filtered by a validator, and the share of accepted items is read as a sign of quality. We test whether accepted items reproduce the agent behavior (rate of unsafe actions) of a reference benchmark better than rejected ones. In a preregistered study, we assembled scenario pairs from 6,641 of 7,776 attempts by two generators with three prompting methods. We ran agents on all pairs and compared accepted and rejected ones with a new referenc...
  </details>

- **2026-12-28** — Alexandros Benetatos, Ilya A. Petrov, Gerard Pons-Moll et al. — [Crumble: Large-Scale Pretraining for Human-Object Interaction Reconstruction](http://arxiv.org/abs/2612.44439v1)
  <details><summary>📄 Abstract</summary>
  Images of people interacting with objects are abundant, yet their 3D annotations are scarce and mostly limited to lab captures. Existing approaches to 3D human-object interaction reconstruction either train on these constrained datasets and fail to generalize, or rely on foundation models for initialization followed by typically costly per-image optimization. Our key idea is to trade clean labels and test-time optimization for large-scale noisy supervision. We automatically annotate 1.45M divers...
  </details>

- **2026-12-28** — Jiashu Pu, Ling Cheng, Qian Shao — [SABER: Hierarchical Macro-to-Micro 2D Sprite Animation via Programmatic Block Editing and Palette-Aligned Pixel Refinement](http://arxiv.org/abs/2612.44427v1)
  <details><summary>📄 Abstract</summary>
  2D pixel-art sprite animation is essential to 2D game development, yet frame-by-frame hand-drawing scales poorly for growing indie teams. To improve indie art production, we train models to animate an artist-approved initial frame from a text motion prompt. Existing methods face trade-offs: rigging limits non-rigid motion, 3D-to-2D pixelation adds overhead, and diffusion can drift in palette and alpha. We present SABER, a macro-to-micro framework that recasts sprite animation as vision-language ...
  </details>

- **2026-12-28** — Gaoyang Zhang, Xue Jiang, Song Liu et al. — [MedGlocal-Bench: Evaluating LLM Adaptation to Chinese and International Healthcare Standards Across Languages](http://arxiv.org/abs/2612.44412v1)
  <details><summary>📄 Abstract</summary>
  Healthcare standards vary across jurisdictions, and the same clinical case may warrant different decisions depending on where care is delivered. This poses a challenge for large language models (LLMs) serving users across regions, particularly when the language of a medical query does not reflect the patient's place of care. We introduce MedGlocal-Bench, a Chinese-English benchmark for global-local adaptation in medical AI. Developed in collaboration with eight practicing physicians from Grade A...
  </details>

- **2026-12-28** — Basil Labib, Sai Sasank Yadati — [Towards Measuring Secure Agent Deployment In The Indian Institutional Context](http://arxiv.org/abs/2612.44360v1)
  <details><summary>📄 Abstract</summary>
  Agentic benchmarks are based on multi-turn QA framework for assessing model capabilities under agentic workload. Current benchmarks are primarily designed with tool-call-user interaction as the primary modality while neglecting subtle contextual, task-specific requirements, and linguistic differences for workflows. These limitations translate to an underestimation of the downside risk of large- scale deployment of agentic systems in digital public infrastructure. We present three proof-of-concep...
  </details>

- **2026-12-28** — Guodong Zhang, Fangyu Sun, Ao Shen et al. — [XMan-VLA: Training and Execution Recipesfor Everyday Humanoid Manipulation](http://arxiv.org/abs/2612.44350v1)
  <details><summary>📄 Abstract</summary>
  Adapting a pretrained vision-language-action (VLA) model to a humanoid requires the robot to coordinate its body, identify the requested object, and recover from errors during execution. We present XMan-VLA, a three-stage system for autonomous drink retrieval on the AgiBot X2. First, we align the policy to X2's kinematics using language-conditioned motion data without images. Second, we fine-tune it on robot demonstrations with target-region supervision, action-validity masks, and a kinematic lo...
  </details>

- **2026-12-28** —  Dexmal Team — [DM1-Flash: Towards Dexterous Intelligence](http://arxiv.org/abs/2612.44337v1)
  <details><summary>📄 Abstract</summary>
  Open-world manipulation requires dexterous intelligence, the ability to integrate reasoning with precise motor control. We introduce DM1-Flash, a lightweight 5B-parameter robot foundation model that unifies both capabilities within a single policy. DM1-Flash combines text recognition, logical reasoning, and task planning with precise manipulation and closed-loop error correction. We pretrain DM1-Flash on over one million hours of embodied data and large-scale multimodal corpora, explicitly super...
  </details>

- **2026-12-28** —  Primotion Team, Shiyi Liang, Xinpan Meng et al. — [Paidex: Dense Interaction Caption is All You Need](http://arxiv.org/abs/2612.44304v1)
  <details><summary>📄 Abstract</summary>
  What limits the scalability of dexterous manipulation pretraining from egocentric human demonstrations? A single task description can span many hand movements, allowing a policy to predict actions from visual cues alone. More videos may reinforce these shortcuts and limit generalization. We introduce Paidex, a vision-language-action model pretrained on approximately 200,000 hours of egocentric human demonstrations. We align hand trajectories with automatically generated Dense Interaction Caption...
  </details>

- **2026-12-28** — Minki Hong — [NormGenesis-Evo: Does Multi-Agent Social Simulation Teach Scope-Sensitive Dialogue Adaptation?](http://arxiv.org/abs/2612.44300v1)
  <details><summary>📄 Abstract</summary>
  A socially competent dialogue system must remember negotiated expectations without overgeneralizing them across people or settings. We test a falsifiable proposition: numeric state convergence during multi-agent simulation is neither a sufficient proxy for interpersonal adaptation nor a guarantee that exported public transcripts improve a downstream learner over episodic memory alone. We introduce NormGenesis-Evo, an auditable longitudinal generation framework pairing an evidence-linked API engi...
  </details>

- **2026-12-28** — Shubo Lin, Yuyang Wanyan, Shanshan Zhao et al. — [Beyond Simplified Scenarios: Diagnosing Commonsense Violations in Production-Oriented Video Generation](http://arxiv.org/abs/2612.44258v1)
  <details><summary>📄 Abstract</summary>
  As text-to-video (T2V) models advance toward production applications, existing benchmarks primarily focus on isolated actions or local interactions, leaving complex, multi-event and multi-shot scenarios underexplored. To address this gap, we introduce ProVIDBench, a novel Production-oriented benchmark for fine-grained Video Issue Diagnosis. ProVIDBench comprises 180 videos generated by three leading T2V models using complex, shot-structured prompts across four production domains, with over 600 h...
  </details>

- **2026-12-28** —  LatentVerse Team, Jianke Zhang, Gu Zhang et al. — [Versal: Generalizable, Language-Steerable Control Across Every Robot](http://arxiv.org/abs/2612.44211v1)
  <details><summary>📄 Abstract</summary>
  Natural language has become a common interface between people and foundation models, allowing users to set goals, specify constraints, and correct a model's behavior as a task unfolds. As multimodal foundation models become increasingly capable of understanding physical environments and planning complex tasks, we investigate whether we can build a universal action interface between agents and the physical world. In this report, we present Versal, a generalist manipulation model that follows fine...
  </details>

- **2026-12-28** — Siru Tao, Xin Xu, Qingze Wang — [An Executable Benchmark for Faithful Evidence Revision in LLM-Based Scientific Synthesis](http://arxiv.org/abs/2612.44205v1)
  <details><summary>📄 Abstract</summary>
  When scientific evidence changes, which parts of a synthesis should change, and which should remain fixed? We introduce EvidenceRevisionBench, an executable benchmark for evaluating faithful evidence revision in large language models. The benchmark introduces operation-conditioned revision contracts that jointly evaluate numerical correctness, required state transitions, and consistency across different histories with identical final evidence. Seven evidence operations generate controlled cases ...
  </details>

- **2026-12-28** — Chongyu Fan, Gaowen Liu, Ramana Rao Kompella et al. — [PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](http://arxiv.org/abs/2612.45377v1)
  <details><summary>📄 Abstract</summary>
  Enabling robots to perform long-horizon manipulation requires combining high-level visual-language reasoning with low-level control. End-to-end policies, i.e., vision-language-action models (VLAs) and world-action models (WAMs), entangle 3D geometry and kinematics inside their weights and degrade under spatial perturbations. Frontier-model agents incur high API costs and latency. Compact vision-language model (VLM) agents rely on external SAM 3 detectors and auxiliary VLAs, or discretize outputs...
  </details>

- **2026-12-28** — Yumin Liu, Zeyu Shen, Zhiming Sun et al. — [ABot-Sim 0: From Sim-Ready 3D Assets to Real-World Robotic Manipulation](http://arxiv.org/abs/2612.45318v1)
  <details><summary>📄 Abstract</summary>
  Learning manipulation policies that generalize across objects and environments requires diverse interaction data at scale. Real-world data collection is costly due to the substantial robot time, skilled labor, and repeated scene setup involved. Simulation offers a scalable alternative through the reuse and reconfiguration of virtual environments, but effective policy transfer depends on how well these environments capture task-relevant visual and physical characteristics. We introduce Abot Sim 0...
  </details>

- **2026-12-28** —  OpenETA Team — [$η_0$-RL Towards General Embodied Intelligence](http://arxiv.org/abs/2612.45317v1)
  <details><summary>📄 Abstract</summary>
  Building embodied agents that generalize reliably across tasks, environments, and robots has long centered on specialist policies trained from robot demonstrations. Recent frontier multimodal agents point to a complementary paradigm: treating physical manipulation as a native agentic domain solved through perception, code, and tools, so that embodied capability extends a general model alongside its broad intelligence. We introduce $η_0$-RL, a general Robot-Use Agent (RUA) trained from Qwen3.8-27...
  </details>

- **2026-12-28** — Kavya Saluja, Ehsan Aghazadeh, Hossein Pishro-Nik — [The Cost of Autonomy for AI Agents with Hidden Errors](http://arxiv.org/abs/2612.45280v1)
  <details><summary>📄 Abstract</summary>
  AI agents are starting to make many decisions on their own, such as approving payments or changing bookings, and they often get no sign when a decision is wrong. We ask how such an agent can act on its own and still guarantee, with high probability, that the total harm of its mistakes stays below a budget at all times. If the agent faces one kind of decision with a steady error rate, and its reviewers are always right, a single test at the start can be enough. If its errors can change unpredicta...
  </details>

- **2026-12-28** — Azizjon Kobilov, Peizhuo Yu, Jianglin Lan — [LARGE-TRE: Robot Task Planning with Behavior Trees through Large Language Model Fine-Tuning and Genetic Programming](http://arxiv.org/abs/2612.45266v1)
  <details><summary>📄 Abstract</summary>
  Autonomous robots operating in unpredictable environments need to generate effective task plans quickly. However, automatically producing high-quality plans for complex tasks remains challenging. This paper presents LARGE-TRE, a framework that combines a large language model (LLM) and genetic programming (GP) to generate behavior tree (BT)-based robot task plans from natural-language instructions and improve planning performance through fine-tuning. The framework integrates and automates task-pl...
  </details>

- **2026-12-28** — Yuanbo Yang, Yulun Wu, Shaoxiong Duan et al. — [ORA: A Controlled Study of Scaffolding and Action Abstraction for Open Robot-Use Agents](http://arxiv.org/abs/2612.45193v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents let general language models control robots through code and tool calls, without robot-specific training. Their success depends on both the model and the harness around it, yet it remains unclear what open-weight models need from a harness. We present ORA, an open and modular robot-use harness, and study what the harness should provide and at what level of abstraction the model should act. We find that open models need calibrated 3D measurements, but can process them with their o...
  </details>

- **2026-12-28** — Vova Zakharov — [There's Something Inside Me: Racing Through a Spiking Language Model](http://arxiv.org/abs/2612.45098v1)
  <details><summary>📄 Abstract</summary>
  The idea is a game in which playing changes the weights of a neural network, while the network resists. The network is a small language model, Gemma 3 270M, converted so that its artificial neurons signal in spikes, short pulses like a brain's. Each player is an intruder, one extra spike racing through the model's layers, and the first across picks the next word of a sentence that starts "There's something inside me". Every finished run then teaches the model the word it arrived at, by one step ...
  </details>

- **2026-12-28** — Yichen Liu, Guoqing Ma, Yuming Dai et al. — [VLMotion: Geometry-Grounded Foundation-Model Planning for Training-Free Robotic Manipulation](http://arxiv.org/abs/2612.44968v1)
  <details><summary>📄 Abstract</summary>
  Pretrained vision-language models (VLMs) are increasingly used as training-free, closed-loop agents for language-conditioned robotic manipulation, yet acting reactively step by step from global 2D views leaves them with weak 3D spatial grounding, limited detail near contact regions, and repeated trial-and-error retries. We present VLMotion, a training-free, plug-and-play framework that shifts frozen closed-loop VLM agents from reactive control to plan-guided closed-loop refinement without robot ...
  </details>

- **2026-12-28** — Puyue Wang, Zhiliang Zhu, Zijie Yang et al. — [HERON-E0: Scaling Unified Skill Learning for Humanoid Loco-Manipulation](http://arxiv.org/abs/2612.44790v1)
  <details><summary>📄 Abstract</summary>
  Humanoid loco-manipulation requires whole-body skills that can be learned across embodiments and transferred across tasks. We rethink the design of hierarchies in embodied systems and propose HERON-E0, a unified framework for humanoid loco-manipulation. Central to our design is a unified, multi-skill humanoid policy that is pretrained end-to-end and connects the outputs of System 2 to low-level motion tracking in System 0. Within System 2, E0-Ground and E0-Select provide a mid-level spatial inte...
  </details>

- **2026-12-28** — Jianlei Chang, Weiyu Guo, Xiangyu Xu — [GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents](http://arxiv.org/abs/2612.44628v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents (RUAs) leverage the reasoning and coding capabilities of vision-language models to perform robotic manipulation through closed-loop interactions. While online reinforcement learning (RL) has shown promise in improving RUAs, low learning efficiency and limited generalization remain key challenges. Under binary terminal rewards, group relative policy optimization (GRPO) suffers from two sources of inefficiency: all-success rollout groups waste computational resources on already-ma...
  </details>

- **2026-12-28** — Honggang Jiang, Wen Tian, Zhihao Xu et al. — [ActBridge Agent: Task-Agnostic Code-as-Action for Bimanual Manipulation](http://arxiv.org/abs/2612.44558v1)
  <details><summary>📄 Abstract</summary>
  Agents in which a large language model (LLM) writes Python against a robot API are the strongest pure-API entries on the RoboDojo bimanual manipulation benchmark. Much of their reported progress, however, came from task-specific notes, per-task programs and knowledge of the scoring code. The benchmark's Agent Track Rules of November 2026 no longer allow these: the only task-dependent input is the official task description, and nothing may be tuned from rollouts on the benchmark's layouts. We pre...
  </details>

- **2026-12-28** — Jiaxin Bai, Jiaxuan Xiong, Weizhi Fei et al. — [CodeWM-RL: Training a Small Language Model to Write Executable World Models from Verifier Feedback](http://arxiv.org/abs/2612.44518v1)
  <details><summary>📄 Abstract</summary>
  An executable world model is a program that simulates how an environment responds to actions, so that a planner can use it to act. We train small open models to write such programs from a short log of random play, but standard fine-tuning and reinforcement learning fall short for three reasons. First, exact replay of the log favors shortcut programs that ignore rare interactions such as picking up a key. Second, reinforcement learning improves the prediction of state changes but harms the predic...
  </details>

- **2026-12-28** — Shaojun Zhou, Pengyu Wang, Chenkun Tan et al. — [Video LLMs Can Read a Wall Clock but Cannot Run a Stopwatch: How Duration Priors Override Timestamp Grounding](http://arxiv.org/abs/2612.44445v1)
  <details><summary>📄 Abstract</summary>
  Video Large Language Models (Video LLMs) pair visual frames with symbolic timestamps or temporal embeddings to ground reasoning in physical time. Evaluating nine open-weight models (2B-27B across three families, including reinforcement-learned Time-R1-7B), we uncover a sharp dissociation: explicit-timestamp models read a wall clock reliably, scaling total duration ($E_t = 0.91\text{--}1.02$) and event midpoints ($E_t = 0.79\text{--}0.97$) linearly with timestamps, but fail to run a stopwatch for...
  </details>

- **2026-12-28** — Taishi Yamaoka, Jihun Choi — [Do Situational Severity Tiers for ASR Errors Match Human Judgment?: A Controlled Single-Error Study of Japanese Business Conversations](http://arxiv.org/abs/2612.44355v1)
  <details><summary>📄 Abstract</summary>
  In systems that record meetings, people who did not attend read a transcript produced by automatic speech recognition (ASR) and act on it. For these readers, errors are not equally serious: a missing filler rarely does harm, while a flipped negation tells them the opposite of what was said. Error rates, the most widely used measure, nevertheless count every error equally. We examine whether automatic ways of measuring the severity of errors agree with the judgment of Japanese readers. We prepare...
  </details>

- **2026-12-28** — Ahsanul Karim Raiyan, Raiyan Ahmed, Sayed Ashraful Islam Opin et al. — [Same Weights, Different Tokens: How Silent Library Changes Distort Multilingual Evaluation](http://arxiv.org/abs/2612.44250v1)
  <details><summary>📄 Abstract</summary>
  A multilingual benchmark score is read as a property of a model, but it also depends on the library that turns text into token ids. Hugging Face Transformers releases from 5.6.0 up to, but not including, 5.18.0 cut vowel signs and other combining marks from their letters when they load official Qwen3.5 and Qwen3.8 models; no error is raised and English ids do not change. Turning off one code branch in 5.6.0 restores the right ids on every passage we tested. We measure the cost by holding weights...
  </details>

- **2026-12-28** — Pengyu Mo, Po-Yun Cheng, Chao-Chin Cheng et al. — [BEHAVIOR Humanoid: A Large-scale Loco-manipulation Simulation Benchmark for Whole-body Intelligence](http://arxiv.org/abs/2612.44088v1)
  <details><summary>📄 Abstract</summary>
  Many everyday tasks in human environments require coordinated whole-body motion of legs and hands. Humanoid robots are well suited to these tasks because their embodiment fits spaces and objects designed for humans. Humanoid policies are evolving rapidly, but progress on whole-body tasks is challenging to measure without a common benchmark. Simulation has become a standard tool for benchmarking robot policies at scale, yet existing large-scale benchmarks mainly target tabletop arms and wheeled m...
  </details>

- **2026-12-28** — Xiaolin Bu, Wentao He, Jiarong Jin et al. — [EFX Allocations Exist for Four Agents with Additive Goods](http://arxiv.org/abs/2612.45371v1)
  <details><summary>📄 Abstract</summary>
  We study the fair division problem of indivisible goods with additive valuations. We show that an EFX (envy-free up to any item) allocation always exists for four agents. Our result is formally verified by Lean 4.
  </details>

- **2026-12-28** — Li Weigang, Felipe Ofugi Hara, Ana Sofia Schweizer Silvestre et al. — [SWWC-BNF: A Computable Six-Writings Formalism for Chinese Word-Level Morphology, from In-Context Learning to Fine-Tuned Internalization in LLMs](http://arxiv.org/abs/2612.45349v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) read Chinese compounds as subword tokens, leaving the relation between characters implicit: jisuan 'to calculate' and suanji 'to scheme' share their characters but not their structure. SWWC-BNF (Six-Writings Word Coding in Backus-Naur Form) makes this structure explicit, writing each compound as a tree of operators; with its character-level counterpart SWPC-BNF, it gives Chinese a recursive representation that is interpretable and computable. We present the complete ...
  </details>

- **2026-12-28** — Hadi Alsibassi, Nawaf Ahmed, Hassan Ismail — [Low-Data Visual Adaptation with Strong Full Fine-Tuning and Ensembling Baselines](http://arxiv.org/abs/2612.45329v1)
  <details><summary>📄 Abstract</summary>
  Vision foundation models adapted using parameter-efficient fine-tuning (PEFT) have been reported to outperform conventional full fine-tuning (FFT) baselines on low-data benchmarks such as VTAB-1K. This has been attributed to overfitting caused by tuning all parameters of a model on limited data, a problem thought to be avoided by PEFT's restriction on trainable parameters acting as an implicit regularizer. We revise the VTAB-1K FFT baselines of four published pipelines. Without restricting train...
  </details>

- **2026-12-28** — Anthony Baez, Max Holschneider, Tawab Safi — [Decorum: Rule Evolution in Multi-Agent Forums](http://arxiv.org/abs/2612.45269v1)
  <details><summary>📄 Abstract</summary>
  Recent work has found that teams of LLM agents can far outperform single agents at a wide range of tasks, yet it remains unclear what is the optimal way to organize these teams of agents. Automated multi-agent system design aims to resolve such challenges by searching over possible organizational structures and agent personas, which define communication. However, current methods of defining possible configurations make the search space intractable and obscure the effects of any given design choi...
  </details>

- **2026-12-28** — Yanfeng Liu, Xingyu Chen, Pinhan Fu et al. — [Benchmarking Zero-Shot RGB-Thermal Visual Grounding with Multimodal Large Language Models](http://arxiv.org/abs/2612.45206v1)
  <details><summary>📄 Abstract</summary>
  Recently, the research community has introduced RGB-Thermal (RGB-T) visual grounding to extend language-based referring expression comprehension across visible and thermal imagery. By combining complementary appearance and thermal cues, this task supports language-guided perception under challenging illumination and environmental conditions. Advances in multimodal large language models (MLLMs) have enabled increasingly capable visual understanding and spatial reasoning, yet a systematic assessme...
  </details>

- **2026-12-28** — Christoph von der Malsburg — [Consciousness in the Light of a Theory of Brain Function](http://arxiv.org/abs/2612.45134v1)
  <details><summary>📄 Abstract</summary>
  This conceptual article argues that consistency is a central principle of brain function and a bridge between neural activity and consciousness. Drawing on the Cooperative Net Architecture, it describes how mutually supportive neural patterns can stabilize representations, link sensory information across modalities, and connect perception with action and behavioral goals. It proposes that consistency helps explain three features often associated with consciousness: coherence, as brain activity f...
  </details>

- **2026-12-28** — Meixia Lin, Qian Zhang, Yangjing Zhang — [Fast Joint Graph Laplacian Learning with Nonconvex Sparsity Control](http://arxiv.org/abs/2612.45068v1)
  <details><summary>📄 Abstract</summary>
  Graph Laplacian learning for high-dimensional matrix-variate data is fundamental for discovering complex dependency structures. To capture both row-wise and column-wise dependency structures, the Kronecker-sum (KS) model provides a natural and interpretable framework. While standard $\ell_1$ regularization is widely assumed to induce sparsity, we establish a counterintuitive theoretical result by proving that the $\ell_1$ penalty fails to promote sparsity in the KS-structured Laplacian model and...
  </details>

- **2026-12-28** — Giuseppe Antonio Motisi, Gianmarco Tiddia, Francesca Lizzi et al. — [Attention- and Graph-based Deep Learning for Multiparametric Neuroimaging Analysis of Autism Spectrum Disorder](http://arxiv.org/abs/2612.44934v1)
  <details><summary>📄 Abstract</summary>
  Autism Spectrum Disorder (ASD) is a complex neurodevelopmental condition characterized by atypical social interaction, restricted and repetitive behaviors, and differences in sensory and perceptual experience, that has been associated with alterations in both brain morphology, structure and functional connectivity. Magnetic Resonance Imaging (MRI) is well suited to identifying candidate biomarkers of ASD, because its multiparametric nature allows both aspects to be studied. It has been shown tha...
  </details>

- **2026-12-28** — Kaiming Shen — [Enhanced Fractional Programming for Beamforming and Its Connection to Legendre Transform](http://arxiv.org/abs/2612.44929v1)
  <details><summary>📄 Abstract</summary>
  Fractional programming (FP) is a popular optimization tool for multiple-input multiple-output (MIMO) beamforming, since the rate expression involves a matrix ratio nested within a log-det function. The FP framework first moves the matrix ratio out of the log-det via the Lagrangian dual transform and then decouples its numerator and denominator via the quadratic transform, with each transform introducing a set of auxiliary variables. Previous works typically treat the beamforming variables and th...
  </details>

- **2026-12-28** — Paria Mehrani, Markus D. Solbach, John K. Tsotsos — [The Shipwrecked Sailor's Challenge: 15 Questions that Spatial Mapping Theories Should Support](http://arxiv.org/abs/2612.44923v1)
  <details><summary>📄 Abstract</summary>
  There is great interest recently in world models, specifically, the ways in which intelligent systems represent the external world and use that representation to reason, plan, act and affect real environments. Tolman's seminal cognitive map had the same intent and spawned a wealth of ideas. We examine here a spatial model-focussed literature on this topic, human, rodent, and machine, from a different vantage point than seen previously. We imagine a realistic scenario where no model or map of the...
  </details>

- **2026-12-28** — Haoran Zhang, Jiaqi Yue, Chunhui Zhao — [S2S-Tune: Bridging Numerical Closed-Loop Signals and Control Knowledge for Explainable Tuning of Model Reference Adaptive Control](http://arxiv.org/abs/2612.44873v1)
  <details><summary>📄 Abstract</summary>
  Decades of research and engineering practice in model reference adaptive control (MRAC) have yielded substantial knowledge about interpreting system behavior and improving control performance. However, relating this knowledge, largely expressed in natural language, to numerical closed-loop signals still relies heavily on human expertise. This paper proposes a Signals-to-Semantics framework (S2S-Tune) that automatically generates natural language interpretations and tuning advice for improving MR...
  </details>

- **2026-12-28** — Haoyu Ding, Peng Zhang — ["Negative Temperature Coefficient" Behavior in Hypergolic Bipropellant Combustion for Orbit-Maneuvering Rocket Engines: The Critical Role of Liquid-Phase Reactions](http://arxiv.org/abs/2612.44749v1)
  <details><summary>📄 Abstract</summary>
  In bipropellant hypergolic rocket engines for orbit maneuvering, combustion efficiency and specific impulse often exhibit a "negative temperature coefficient" behavior, decreasing as propellant temperature increases in a certain range. This phenomenon was reported before in the literature but remains to be physically interpreted. Employing a three-dimensional RANS simulation solver for Eulerian-Lagrangian spray combustion with liquid-phase reactions, the present study successfully reproduced and...
  </details>

- **2026-12-28** — Karen Frilya Celine, Jed Koh Jin Keat, Warut Suksompong et al. — [The Price of Fairness for Cake Cutting with Entitlements](http://arxiv.org/abs/2612.44728v1)
  <details><summary>📄 Abstract</summary>
  We study the price of fairness in cake cutting with agents who may have unequal entitlements to the cake. Three natural weighted fairness notions are weighted proportionality (WPROP), weighted envy-freeness (WEF), and weighted equitability (WEQ). We determine the worst-case efficiency loss induced by each notion in terms of both standard utilitarian welfare and weighted utilitarian welfare, the latter of which accounts for the entitlements. We show that the prices of WPROP and WEF differ by a fa...
  </details>

- **2026-12-28** — Amit Joshi, Bastien Maubert, Aniello Murano — [PSC: A Communication-Efficient and Scalable Decentralized Coordination Framework for Multi-Agent Systems](http://arxiv.org/abs/2612.44690v1)
  <details><summary>📄 Abstract</summary>
  We consider the problem of multi-agent coordination in infrastructures where agents share a common pool of finite resources. Existing coordination approaches often rely on centralized methods, iterative consensus methods, or opaque learned policies, raising challenges related to scalability, communication overhead, and interpretability. To address these challenges, we propose a coordination framework, called \emph{Priority--Stress Coordination} (PSC). In PSC, each agent communicates a scalar \em...
  </details>

- **2026-12-28** — Michikuni Eguchi, Yuichi Hiroi, Norihisa Miki et al. — [HapCap: Correcting the Haptic Knowledge of a Vision-Language Model with a Few Human Haptic Attribute Ratings](http://arxiv.org/abs/2612.44630v1)
  <details><summary>📄 Abstract</summary>
  For robots to handle everyday objects as people expect, they need to know how people rate properties of those objects such as hardness and roughness. Human haptic attribute estimation provides this knowledge by predicting human ratings on haptic adjectives from an object's image and haptic signals. However, prior estimators learn how objects feel only from one of the few small rating datasets; their knowledge therefore stays largely confined to that dataset. We present HapCap, a human haptic att...
  </details>

- **2026-12-28** — Stefan Schulz, Fernando Edelstein, Hannah Dröge et al. — [TAC-4DGS: Trajectory-Aware Compression for Rate-Distortion Optimized 4D Gaussian Splatting](http://arxiv.org/abs/2612.44502v1)
  <details><summary>📄 Abstract</summary>
  4D Gaussian Splatting (4DGS) enables real-time rendering of complex dynamic scenes with high fidelity, but its trajectory representation remains expensive to store. Recent rate-distortion optimized methods substantially reduce this cost, yet important dynamic components remain largely uncompressed. In particular, position wavelet approximation coefficients and rotation keyframes account for over 30% of the total bitstream. The key challenge is not simply to quantize these trajectory attributes, ...
  </details>

- **2026-12-28** — Shaojun Zhou, Pengyu Wang, Chenkun Tan et al. — [Fixed-Group Temporal Compression Breaks Cross-Shot Binding](http://arxiv.org/abs/2612.44438v1)
  <details><summary>📄 Abstract</summary>
  Video-language models (Video-VLMs) compress consecutive frames into shared visual tokens to bound sequence length. While Zhao et al. (2026) (ESSENCE) traced pixel-level double exposure in Layer-0 3D-Patch convolutions to symmetric sum-difference kernels, we show that compositional visual-language binding across shot cuts degrades across three temporal compression paradigms, driven by cross-frame averaging that persists even when temporal order is preserved. In the key-only Post-ViT 3D-Resampler ...
  </details>

- **2026-12-28** — Guoqing Chen, Lingtong Zhong, Long Zhuang et al. — [CRISP-SLAM: Calibration-Free Rotation-Consistent Feed-Forward-Guided Monocular SLAM for Kilometer-Scale Driving](http://arxiv.org/abs/2612.44390v1)
  <details><summary>📄 Abstract</summary>
  Feed-forward visual geometry foundation models enable monocular localization without camera calibration, yet still accumulate substantial trajectory drift over kilometer-scale driving routes. Across large-scale driving scenarios, orientation errors dominate this drift and contain a systematic rotational bias whereby predicted turns consistently under- or over-shoot true heading changes. Multi-view geometric estimation exhibits negligible bias under accurate intrinsics, but camera intrinsics are ...
  </details>

- **2026-12-28** — Kaiming Shen, Wei Yu — [Lagrangian Duality of Capacity Regions of Broadcast and Multiple-Access Channels](http://arxiv.org/abs/2612.44370v1)
  <details><summary>📄 Abstract</summary>
  The duality between the capacity regions of the Gaussian vector broadcast channel (BC) and its reciprocal multiple-access channel (MAC) is a central result in multiuser information theory. In this paper, we show that this uplink-downlink duality is intimately related to Lagrangian duality in optimization. Although for the case of sum capacity, a Lagrangian duality interpretation of the BC-MAC duality has previously been found based on a minimax characterization of the sum capacity, the minimax f...
  </details>

- **2026-12-28** — M. Furukawa, N. Aiba — [Interpretation and practical resolution of numerical problem in MHD linear response analyses of tokamak plasmas using RESTOK code](http://arxiv.org/abs/2612.44345v1)
  <details><summary>📄 Abstract</summary>
  A numerical code RESTOK (RESponse and STability of TOKamak plasmas) has been developed for computing ideal and resistive magnetohydrodynamics (MHD) linear stability and linear response of tokamak plasmas. The formulation and numerical methods adopted in RESTOK are described. It is pointed out that a static magnetic perturbation causes singularity of the matrix to be inverted in the plasma response calculation, although such static magnetic perturbations have been often applied in experiments. Mo...
  </details>

- **2026-12-28** — Chenkun Tan, Pengyu Wang, Shaojun Zhou et al. — [HoldFire: Beyond Per-Frame Reweighting for Proactive Streaming Video Dialogue](http://arxiv.org/abs/2612.44318v1)
  <details><summary>📄 Abstract</summary>
  Proactive streaming video-language models decide every frame whether to stay silent or speak, though silent frames vastly outnumber triggers. Assuming unweighted cross-entropy (Standard CE) fails under this imbalance, prior systems adopt per-frame reweighting or subsampling, recovering alerts at the cost of frequent false alarms and commentary loops. Wait-horizon analysis reveals that Standard CE already preserves strong trigger-silence separation and fails mainly from horizon miscalibration. Ad...
  </details>

- **2026-12-28** — Yuwen Wang, Junhui Wang — [Understanding Tabular Foundation Model via Operator Learning](http://arxiv.org/abs/2612.44279v1)
  <details><summary>📄 Abstract</summary>
  We develop a unified statistical framework for tabular foundation models from the perspective of operator learning, accommodating heterogeneous regression and classification tasks with varying covariate dimensions, numbers of classes, and sample sizes. TabPFN pretraining is interpreted as learning a regularization of the generally discontinuous operator $A^*$ that maps the joint distribution of $(X,Y)$ to the conditional density of $Y$ given $X$. We construct a family of Transformers that retain...
  </details>

- **2026-12-28** — Zicheng Gai, Jiahao Zhao, Jingyi Wang et al. — [Unifying seismic measurements reveals computational plasticity in a large language model](http://arxiv.org/abs/2612.44155v1)
  <details><summary>📄 Abstract</summary>
  A central goal of scientific machine learning is to translate complex observations into quantitative descriptions of the physical world. Here we pursue this goal in seismology with SeisAct, a single model that unifies diverse seismic measurements. SeisAct combines high-resolution waveform features with contextual representations learned by a pretrained large language model. Across seven core measurements on five datasets, SeisAct achieves state-of-the-art performance overall, ranking first or se...
  </details>

- **2026-12-27** — Or Cohen-Sasson — [AEGIS: On-Device, Reversible Redaction of Client Information in Lawyers' Prompts to Cloud Language Models](http://arxiv.org/abs/2612.43974v1)
  <details><summary>📄 Abstract</summary>
  A lawyer who sends a client matter to a cloud language model discloses the client's identity to a third party. We describe AEGIS, an application that removes identifying details from a prompt on the lawyer's own computer, sends placeholders in their place, and restores the details in the answer. It combines a BERT named-entity model with 49 pattern detectors, a filter that keeps public legal references readable, a per-conversation placeholder table with coreference, and three levels that grade h...
  </details>

- **2026-12-27** — Adrián Sánchez-Freire, Mikel Idoyaga, Maitane Urruela et al. — [Healing Without Forgetting: Uncovering and Mitigating Catastrophic Forgetting in Multilingual and Low Resource Medical Language Models](http://arxiv.org/abs/2612.43744v1)
  <details><summary>📄 Abstract</summary>
  Multiple-choice question answering (MCQA) dominates the evaluation of medical Large Language Models (LLMs), yet general-purpose and medically adapted models often score similarly, and medical adaptation risks catastrophic forgetting, degrading instruction following and multilingual abilities. We introduce Med2DBench, a two-dimensional evaluation framework. Its first dimension, Adversarial MCQA, evaluates each dataset under a relaxed reference setting and three adversarial settings requiring stri...
  </details>

- **2026-12-27** — V. S. Maduri, K. B. Nakshatrala — [Residual-Stress Shielding in Brittle Fracture: A Configurational Phase-Field Framework with Diffuse Virtual Crack Extension](http://arxiv.org/abs/2612.43973v1)
  <details><summary>📄 Abstract</summary>
  When does a self-equilibrated residual-stress field impede a crack, and when does it promote its growth? This question arises in brittle solids manufactured by thermal treatment, coating deposition, phase transformation, sintering, peening, and additive manufacturing, and in composites affected by cure shrinkage, anisotropic contraction, and constituent mismatch. Previous phase-field studies have reported toughening, acceleration, arrest, and deflection in particular configurations, but they do ...
  </details>

- **2026-12-27** — Lev Tankelevitch, Siân Lindley — [Reconfiguring Scientific Work with AI Agents: A Team Case Study](http://arxiv.org/abs/2612.43932v1)
  <details><summary>📄 Abstract</summary>
  Scientific work increasingly incorporates AI agents acting directly on project files, code, and domain tools, yet little is known about how research teams integrate them into collaborative practice. We present a qualitative case study of an interdisciplinary empirical science team adopting AI agents across its workflows, combining interviews, observed collaborative working sessions, and human-AI conversation logs. Living specifications and a shared context repository grounded agents in evolving ...
  </details>

- **2026-12-27** — Wei Xiao, Qi Zhang, Jianan Li et al. — [SAGE-PhyRUA: Physical Self-Improvement for Precision Manipulation and Force Control](http://arxiv.org/abs/2612.43622v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents (RUAs) enable foundation models to acquire and refine manipulation skills by writing executable code and iteratively improving it through physical interaction. However, it remains unclear whether such self-improvement can enable RUAs to perform tasks that require both precise manipulation and fine control of contact forces. We present SAGE-PhyRUA, a framework that enables robot-use agents to develop precision manipulation and force-control skills through physical self-improvemen...
  </details>

- **2026-12-27** — Zikang Yu, Jinbiao Chen, Jiahai Wang et al. — [Feasibility Before Optimality: Feasibility-Aligned Policy Optimization for End-to-End LLM-Based Combinatorial Optimization](http://arxiv.org/abs/2612.43545v1)
  <details><summary>📄 Abstract</summary>
  In combinatorial optimization (CO), constraints determine whether a solution is valid, while the objective evaluates quality among valid solutions. Recent work applies Group Relative Policy Optimization (GRPO) to fine-tune large language models (LLMs) to directly generate CO solutions. GRPO derives advantages from rewards normalized within each sampled group, and these advantages largely determine whether sampled solutions are reinforced or suppressed during policy optimization. However, combini...
  </details>

- **2026-12-27** — Yu-Ling Liao, Sheng-Lun Wei, Hen-Hsen Huang et al. — [Exploring Shared Emotion Geometry and Cross-Lingual Control through Language Calibration](http://arxiv.org/abs/2612.43431v1)
  <details><summary>📄 Abstract</summary>
  Does a multilingual language model hold one emotion space or one per language? Across 14 languages and 20 emotions the answer is both. Languages agree on how the emotions relate to one another, yet language identity explains most of the variance among emotion directions. Most of this language effect is a per-language offset, and removing it makes emotion the largest remaining factor in nine of ten models. Subtracting each language's mean, a known label-free mean-centering step that we call Langu...
  </details>

- **2026-12-27** — Bo Hou, Xin Tan, Li Zhang — [Rethinking Commit Decomposition Evaluation: Realistic and Scalable Benchmarks](http://arxiv.org/abs/2612.43322v1)
  <details><summary>📄 Abstract</summary>
  Commit decomposition aims to recover atomic changes from tangled commits that mix multiple development concerns. Although numerous untangling techniques have been proposed, progress remains difficult to assess because existing evaluations rely either on manually labeled benchmarks that require retrospective interpretation of developer intent or on synthetic datasets generated by merging already-curated repository histories, which may underestimate the complexity of real tangled changes.   We pre...
  </details>

- **2026-12-27** — Naresh Tiwari — [Who Watches the Trader? A Control Architecture and Factorial Simulation for LLM/Agentic AI Safety in Financial Decision-Making](http://arxiv.org/abs/2612.43316v1)
  <details><summary>📄 Abstract</summary>
  LLM agents are moving from summarising markets to acting in them, so a manipulated or stale-data trading agent can create irreversible financial positions. We propose WATCHER, a seven-layer control architecture--Witness, Authorize, Throttle, Corroborate, Halt, Evaluate, Record--in which safety-critical controls are enforced outside the LLM in deterministic code. We define a factorial evaluation protocol crossing control configurations with clean, fake-headline injection, and stale-data-plus-vola...
  </details>

- **2026-12-27** — Wenxuan Fang, Chao Wang, Ziqi Gu et al. — [Restoring Weather-Degraded and Compressed Images via DCT-Aligned Diffusion and Spectral Quantization](http://arxiv.org/abs/2612.43264v1)
  <details><summary>📄 Abstract</summary>
  Adverse weather severely degrades image quality, and edge vision systems further compress imagery to meet bandwidth limits; reliably restoring heavily compressed \& weather-degraded images is therefore essential. Existing methods lack a unified treatment of weather-induced degradation and JPEG artifacts, limiting real-world applicability. To address this, we present DCT-Aligned Spectral Quantization Diffusion, termed \textbf{DCT-SQDiff}, a single-stage, Discrete Cosine Transform (DCT) aligned fr...
  </details>

- **2026-12-27** — Patrick Cousot — [Design of a Sound Static Analyzer with an AI Agent](http://arxiv.org/abs/2612.44039v1)
  <details><summary>📄 Abstract</summary>
  AI agents can find bugs in programs, but finding none does not prove their absence. We explore another use of an AI agent, Claude, which is to develop a static analyzer by abstract interpretation. Guided by the author, and given the syntax and relational semantics of a small heap-manipulating language, the agent defined specifications and reachability, calculated three abstract semantics, for values, relations, and lists, implemented them in OCaml, and proved in Rocq the soundness of their algor...
  </details>

- **2026-12-27** — Mrinmay Sahu, Sorb Yesudhas, Valery I. Levitas et al. — [Quantitative Kinetics of Six Simultaneous Plastic Strain-Induced Phase Transformations between Ge-I, II, and III under High Pressures](http://arxiv.org/abs/2612.43220v1)
  <details><summary>📄 Abstract</summary>
  Surprising results were obtained for plastic strain-induced PTs in Ge under compression and torsion of Ge-I at 1 RPH in a Rotational Diamond Anvil Cell. Ge-II appeared at applied pressure of 1.5 GPa, instead of 10.6 GPa under hydrostatic loading. Pressure in Ge-II is 9.1 GPa, i.e., 7.6 GPa higher than 1.5 GPa, which confirms nucleation at a strong stress concentrator at the tip of dislocation pileup. Ge-III appeared at torsion at 4.7 GPa as a reverse PT from Ge-II in the region of tensile stress...
  </details>

- **2026-12-27** — Yingwei Song, Kelly Peng, Huanrui Yang — [Bits Are Cheap, Dimensions Are Not: Compression Hurts Language Models by Erasing Their Own Signal](http://arxiv.org/abs/2612.43177v1)
  <details><summary>📄 Abstract</summary>
  Compressing language-model representations, whether by quantization or dimensionality reduction, is standardly guided by mean squared error (MSE). Yet MSE fails to predict functional harm: scaling up a 1-bit Lloyd-Max quantized hidden state increases MSE by 16% while cutting output KL divergence by up to 48%, and at matched per-token MSE, dropping principal components inflicts 5.5-11.7x more damage than random noise. We show that compression error splits orthogonally into signal erasure (attenua...
  </details>

- **2026-12-27** — Po-Shen Hsin, Guanyu Zhu — [Addressable transversal gates from the diagonal Clifford hierarchy on asymptotically good projective quantum LDPC codes](http://arxiv.org/abs/2612.44030v1)
  <details><summary>📄 Abstract</summary>
  Generalizing the higher Pontryagin power and self-intersection mechanism on complex projective space in arXiv:2411.15848, we construct asymptotically good projective quantum low-density parity-check (qLDPC) codes on six-dimensional arithmetic cubical complexes with a linear number of individually addressable transversal $T$, $CS$, and $CCZ$ gates on a single code block. The protected logical qubits are arranged in triples. Within each triple, we can apply $T$ to any qubit, $CS$ to any pair, and ...
  </details>

- **2026-12-27** — Mostafa Behtouei, Bruno Spataro — [A Unified Theory of Space-Charge-Dominated Beam Transport](http://arxiv.org/abs/2612.43958v1)
  <details><summary>📄 Abstract</summary>
  The transport of intense charged-particle beams is governed by the competition between external focusing and the collective self-fields of the beam: the electric repulsion between particles and the partially compensating magnetic attraction of co-moving charges. We develop a unified analytical theory of these effects that applies to continuous (coasting) beams and to bunches of finite length, at any energy from the non-relativistic to the ultra-relativistic regime. Starting from the Lorentz forc...
  </details>

- **2026-12-27** — Qingxin Zhang, Yanteng Zhang, Yuxiang Wei et al. — [Atlas-Guided Anatomical Knowledge Integration for Representation Enhancement in Brain MRI Foundation Models](http://arxiv.org/abs/2612.43938v1)
  <details><summary>📄 Abstract</summary>
  Brain foundation models provide a powerful starting point for transferring knowledge across neuroimaging tasks, yet learning from visual information alone may limit their ability to capture the rich semantic information underlying brain structure. In particular, representing brain MRI (magnetic resonance imaging) through generic image tokens overlooks the potential of anatomical structure as an organizing principle for representation learning. We introduce AnatoQ, an efficient anatomy-aware adap...
  </details>

- **2026-12-27** — Ralf Hielscher — [Parent grain reconstruction by energy minimisation](http://arxiv.org/abs/2612.43864v1)
  <details><summary>📄 Abstract</summary>
  We formulate parent grain reconstruction from electron backscatter diffraction (EBSD) maps as an optimisation problem. We propose two energy functionals that measure how well a parent microstructure explains the measured child map and how plausible it is in itself. The neighbour energy chooses among the parent orientations that each child grain admits. It favours agreement along shared boundaries and lets the orientation turn gradually. The region energy fits one orientation per region and balan...
  </details>

- **2026-12-27** — Eren Berk Kama — [Orthogonality is free, lattices are not: A sharp Balian-Low theorem via Zak Vortices](http://arxiv.org/abs/2612.43835v1)
  <details><summary>📄 Abstract</summary>
  Multicarrier systems transmit data on a lattice of time- and frequency-shifted copies of one pulse. A doubly dispersive channel spreads every pulse in delay and Doppler, and the pulses then interfere. We ask how much of this interference is due to the uncertainty principle, to the orthogonality of the pulses, and to the lattice. The answer depends on one number, the normalized spread $s$, which is $2π$ times the product of the rms delay and Doppler spreads. A single pulse loses at least the frac...
  </details>

- **2026-12-27** — Jean-Paul Allouche, Roger Gay, Ahmed Sebbar — [A Hyperbolic Kernel, the Lemniscatic Period, and its Modular Avatars](http://arxiv.org/abs/2612.43817v1)
  <details><summary>📄 Abstract</summary>
  We study the identity \[ \left( \int_0^{π/2} \frac{dt}{\sqrt{2-\sin^2 t}} \right)^2 = \int_0^\infty \frac{t\,dt}{\cosh t+\cos t} \] which relates an elliptic period to a hyperbolic integral. Since the left-hand side is equal to $\left(\frac1{\sqrt2}\,K\!\left(\frac1{\sqrt2}\right)\right)^2$, the identity expresses the hyperbolic integral in terms of the singular value \(K(1/\sqrt2)\), the period attached to the lemniscatic elliptic curve and the complex multiplication point \(τ=i\).   We prove a...
  </details>

- **2026-12-27** — Zhixuan Liu, Wenxuan Zhu, Yu Wu et al. — [SHED: Decoupling Parametric Knowledge from Agentic Capabilities in Large Language Models](http://arxiv.org/abs/2612.43735v1)
  <details><summary>📄 Abstract</summary>
  Coding agents can acquire facts on demand via retrieval and tools, yet still rely on model capacity to plan, interpret evidence, and act. We therefore ask: Can parametric knowledge be decoupled from agentic capabilities in LLMs? Probing and intervening on four sparse mixture-of-experts models, we find that factual recall and interactive execution partially dissociate across routed experts, whereas open-book reading shares QA-preferring experts and long prompts obscure short actions. We propose S...
  </details>

- **2026-12-27** — David Sarne, Shachar Sagi — [Can Submitted Code Tell Whether Its Author Can Explain It? Scores, Similarity and AI Style in Two Programming Courses](http://arxiv.org/abs/2612.43630v1)
  <details><summary>📄 Abstract</summary>
  Working code has long been taken as evidence that its author understands it, and generative AI makes this assumption hard to rely on wherever take-home code is graded. We ask what submitted code can tell a teacher about how well its author can explain it. We studied two programming courses, one that permitted AI and one that forbade it. A large language model (LLM) questioned students in writing about specific lines of their own submissions, in nearly 600 examinations of almost 400 students. In ...
  </details>

- **2026-12-27** — Hyunjung Byun, Gun Il Kim, Beakcheol Jang — [Auditing Prosodic Faithfulness in Audio-LLM Speech Emotion Explanations](http://arxiv.org/abs/2612.43503v1)
  <details><summary>📄 Abstract</summary>
  Audio Large Language Models (Audio-LLMs) increasingly explain their speech-emotion predictions by citing vocal delivery such as tone or pitch. A fluent prosodic rationale, however, does not guarantee that prosody drove the prediction. We find that, in the models we audit, hearing emotional delivery, responding when its pitch and energy are flattened, and reporting it are different things. Our matched audit compares text-only input, original audio, prosody-preserving resynthesis, and pitch- and e...
  </details>

- **2026-12-27** — Minsu Oh, Seunghee Jwa, Soo Kyun Kim et al. — [Which Object Comes First? How Vision-Language Models Follow Action Order in Robot Instructions](http://arxiv.org/abs/2612.43446v1)
  <details><summary>📄 Abstract</summary>
  When an instruction puts two actions in order, vision-language models (VLMs) often mark the wrong object in a photograph. For 73 photographs we write 584 instructions such as "Select the middle bear before selecting the right bear" and ask which object to select first and which second. Five VLMs with 2B to 32B parameters get both objects right for only 13.77% of the instructions on average, and the 32B model for only 23.97%. For both questions they tend to mark the object that follows "select". ...
  </details>

- **2026-12-27** — Yingxin Jia, Wenxin Yang, Hui Geng et al. — [Does Visual Feedback Correct the Referent or Refine the Box? Matched Tests of Second-Pass Grounding in Vision-Language Models](http://arxiv.org/abs/2612.43296v1)
  <details><summary>📄 Abstract</summary>
  Does seeing its first bounding box prompt a model to change objects or refine the box? We test five multimodal models on Talk2Car and use RefCOCOg for transfer and contrastive tests. Coordinate conventions alone change accuracy by up to 70 percentage points. We cache the first answer and vary visual evidence on matched second turns. For Gemini 3 Flash on Talk2Car, showing its own box or a clean image yields equivalent accuracy within the preregistered margin of two percentage points. Yet the con...
  </details>

- **2026-12-27** — Vivek Kaushal — [Feedback Bench: Ranking Products by What Their Users Say in Public](http://arxiv.org/abs/2612.43166v1)
  <details><summary>📄 Abstract</summary>
  Controlled tests and short expert reviews record little of what it is like to pay for a product and depend on it for months, and solicited ratings reach only the users who are asked. Users write about that in public, week after week. We present Feedback Bench, a method that ranks the products of a category from organic public feedback, and its first application: AI products, where controlled benchmarks dominate evaluation. The build reported here covers 16 weeks and holds 1.81 million post-produ...
  </details>

- **2026-12-27** — Md Mainul Abrar, Girish Sunkadakatte Chandrappa, Yujie Chi — [Explainable Reinforcement Learning with Continuous Action Control for Automated Prostate Cancer Intensity Modulated Radiotherapy Planning](http://arxiv.org/abs/2612.43107v1)
  <details><summary>📄 Abstract</summary>
  Deep reinforcement learning (DRL) can automate the time-consuming trial-and-error adjustment of treatment planning parameters (TPPs) in inverse radiotherapy planning. However, existing DRL agents rely on discrete actions with predefined adjustment magnitudes, which limits planning efficiency. This study presents a continuous-action actor-critic with experience replay (cACER) agent for automated prostate intensity-modulated radiation therapy (IMRT) planning, together with a real-time explainable ...
  </details>

- **2026-12-26** — Ziruo Zhao, Zining Zhu — [Cost or Coverage: Agent Orchestration under Access Scopes](http://arxiv.org/abs/2612.43082v1)
  <details><summary>📄 Abstract</summary>
  As LLM-based multi-agent systems grow more complex, orchestration increasingly requires coordinating specialized agents while controlling resource use. When agents have overlapping access to information sources and different engagement costs, this becomes a joint inference-and-allocation problem: the orchestrator must infer which sources contain the required evidence and select a low-cost agent set that covers them. Whether current LLMs can coordinate these decisions remains unclear. To quantify...
  </details>

- **2026-12-26** — Ziyang Mai, Yijun Li, Yifan Gong et al. — [TLK-Edit: Efficient Ultra-Resolution Video Editing Beyond Training Resolution](http://arxiv.org/abs/2612.43007v1)
  <details><summary>📄 Abstract</summary>
  Instruction-based video editing remains difficult to scale beyond training resolutions. High-resolution paired editing data are scarce, while directly applying existing editors to 4K videos incurs substantial computation and can degrade editing quality. We introduce TLK-Edit, a video editor that transfers editing capabilities learned at conventional resolutions to native 4K videos. Our design combines resolution-consistent local interactions with low-resolution editing guidance to support transf...
  </details>

- **2026-12-26** — Jinming Zhang, Wei Rao, Eng Siong Chng et al. — [StreamFlowTSE: Flow-Based Streaming Target Speaker Extraction with Role-Aware History Conditioning](http://arxiv.org/abs/2612.42954v1)
  <details><summary>📄 Abstract</summary>
  Streaming target speaker extraction (TSE) isolates an enrolled speaker causally from overlapping speech and background noise. While generative models improve perceptual quality over discriminative extractors, existing streaming codec language models often degrade in intelligibility and recognition accuracy on short chunks, whereas flow-based extractors remain limited to offline processing. We propose StreamFlowTSE, a streaming rectified-flow framework that directly refines buffered complex mixtu...
  </details>

- **2026-12-26** — Sunny Raj, Sumit Kumar Jha — [CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object](http://arxiv.org/abs/2612.42946v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models can perform many manipulation tasks from text prompts, but they need large demonstration datasets and fine-tuning for each robot and setting. They are often brittle when the robot, camera placement or scene changes. We present CRANE, a training-free alternative, in which an off-the-shelf vision-language model (VLM) controls a low-cost robot arm through an agent harness. The harness hides joint-level control behind a small set of high-level functions. The VLM p...
  </details>

- **2026-12-26** — Yuwei Cheng, Qiyuan Liu — [Convention Consistency Matters: Reliable Answer Selection in Financial Document Question Answering](http://arxiv.org/abs/2612.42942v1)
  <details><summary>📄 Abstract</summary>
  Question answering over financial documents requires accurate evidence retrieval, numerical computation, and consistent interpretation of reporting conventions. Reporting conventions determine which source editions, reporting periods, data entries, and calculation methods are used to get an answer. We study convention consistency in multi-document financial reasoning, developing a hierarchical agent harness on the public OfficeQA development set that combines parallel retrieval, code-based compu...
  </details>

- **2026-12-26** — Wenhao Yuan, Chenchen Lin, Jian Chen et al. — [When Thought Takes Hold: Persistent Reasoning Memory for Long-Horizon LLM Agents](http://arxiv.org/abs/2612.42852v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon LLM agents reason across multiple interaction rounds while incorporating new observations and intermediate results. However, crucial reasoning information may remain implicit in internal representations and be underutilized in subsequent computation, while final answers may fail to reflect conclusions established during reasoning. Existing approaches often preserve reasoning histories or extend context, but pay limited attention to maintaining evolving internal states throughout rea...
  </details>

- **2026-12-26** — Hengyu Shi, Cuijie Xu, Yaqing Sheng et al. — [MidRobo: Verifiable Data Synthesis and Mid-Training for Embodied Coding Agents](http://arxiv.org/abs/2612.43021v1)
  <details><summary>📄 Abstract</summary>
  Pre-trained multimodal foundation models excel at visual reasoning and coding, making executable code a natural hardware-agnostic interface for robot control. Yet general pre-training involves no physical robot interaction. Models are rarely trained to map visual observations into closed-loop 3D action trajectories or adapt to execution feedback, leaving a wide distribution gap before physical manipulation. Existing Vision-Language-Action (VLA) models and open-weight robot agents largely rely on...
  </details>

- **2026-12-26** — Kaizhen Tan, Xin Xu, Siru Tao et al. — [Do Embodied In-Context Learners Infer Physics from Demonstrations?](http://arxiv.org/abs/2612.42983v1)
  <details><summary>📄 Abstract</summary>
  A robot policy that learns in context can use a demonstration in three ways: it can copy the action, infer the physics of the scene from the goal that the action was chosen for, or infer it from the outcome that followed. Because a successful demonstration reaches its goal, all three uses prescribe the same action when the query has the demonstrated goal. We tell them apart with interventions that change the goal or the outcome of a demonstration while keeping it physically valid. We apply them ...
  </details>

- **2026-12-26** — Vrishab Anurag Venkataraghavan, Ali Sakour, Yong Kang Lim — [Do RWKV Models Pivot Through English? A Calibrated and Causal Study](http://arxiv.org/abs/2612.43057v1)
  <details><summary>📄 Abstract</summary>
  Transformer-based Large Language Models (LLMs) process non-English inputs through an intermediate English representation, raising questions about explainability and model bias in multilingual settings. It is unclear if this phenomenon also applies to linear RNNs. We test RWKV-6 (1.6B, 3B), RWKV-7 (1.5B, 2.9B), and Gemma-2-2B for factual recall on N=4,000 facts from the mLAMA dataset across five languages. We perform bias-adjusted latent representation analysis using Calibrated Boundary Pointwise...
  </details>

- **2026-12-26** — Muhammad Imran, Tayyab Rasheed, Carlos Gómez-Rodríguez — [Small Vectors, Lost Meaning: Why Embedding Compression Reverses Fine-Grained Decisions that Benchmarks Miss](http://arxiv.org/abs/2612.43014v1)
  <details><summary>📄 Abstract</summary>
  Embedding indexes are shrunk by truncation and quantization, justified by small benchmark losses. We ask whether benchmarks hide damage to fine-grained meaning. We score minimal pairs for negation, exclusion, negation scope, numbers and antonyms next to identically scored coarse controls, under 57 compression settings for ten open and commercial encoders. Binary codes keep 97% of benchmark performance yet reverse (flip) 30% of query--document negation decisions, against at most 7% on controls, w...
  </details>

- **2026-12-26** — Erkan Erdogdu — [Restoring price signals in electricity markets: A rule-based alternative to cost-plus regulation](http://arxiv.org/abs/2612.42979v1)
  <details><summary>📄 Abstract</summary>
  Electricity tariff setting in emerging economies often faces a governance trilemma between cost recovery, macroeconomic stability, and political acceptability. This paper develops and evaluates a transparent, rule-based tariff mechanism as an alternative to discretionary, audit-centered regulation. Using Turkiye as a case study for high-inflation and high-loss environments, we apply an Autoregressive Distributed Lag (ARDL) framework to examine whether residential electricity bills can be benchma...
  </details>

- **2026-12-26** — Yanjun Ji, Dennis Willsch, Marco Roth et al. — [What machine learning contributes to quantum computing](http://arxiv.org/abs/2612.42902v1)
  <details><summary>📄 Abstract</summary>
  The field of machine learning has developed methods that use data to guide search and decisions. The field of quantum computing faces search and decision problems in designing circuits, operating devices and interpreting measurements. This review connects the two fields by examining when machine learning can make a quantum computation more reliable or less costly. To go beyond the descriptive summaries that large language models (LLMs) can readily produce, we examine whether reported gains come ...
  </details>

- **2026-12-26** — Zvika Guttman, Shimon Malnick, Ohad Fried — [Beyond Erasure: Editing Text-to-Image Diffusion Models to Generate a Concept with a Chosen Attribute](http://arxiv.org/abs/2612.42901v1)
  <details><summary>📄 Abstract</summary>
  We introduce the problem of concept binding, in which the weights of a text-to-image diffusion model are edited so that a given concept has to be generated with a target attribute. For example, after binding the concept "car" to the target attribute "red", every prompt that refers to a car should yield a red car. Such a binding can serve a model provider who wants to enforce a rule on a sensitive concept or to tie a product to a commercial brand. The binding should hold however a prompt describe...
  </details>

- **2026-12-26** — Uriel Feige, Shaked Rashkovits — [Approximate APS allocations for XOS valuations by maximizing price-margins](http://arxiv.org/abs/2612.42896v1)
  <details><summary>📄 Abstract</summary>
  We consider fair allocation of indivisible goods to agents with XOS valuations and arbitrary entitlements. We prove that there always exists an allocation that gives every agent at least a quarter of her anyprice share (APS), improving the previous guarantee of $1/6$. Our proof is by maximizing an objective function defined in terms of item prices and the minimum price of a set of items whose removal makes an agent's bundle unacceptable.
  </details>

- **2026-12-26** — Dico Angelo — [PinForge-QuasiQuant: GPU-Native DC-Centered Hadamard Lloyd-Max KV-Cache, Live 4K-16K transformers.Cache, and 36/36-Win Vector Compression](http://arxiv.org/abs/2612.42842v1)
  <details><summary>📄 Abstract</summary>
  Key-value (KV) caches dominate memory capacity and bandwidth during long-context LLM decoding. On real WikiText-2 prose, we identify an extreme static channel bias in Layer 0 keys of both Qwen/Qwen2.5-1.5B (99.95% DC mean energy vs 53.04% median) and Qwen/Qwen2.5-7B-Instruct (99.78% in NF4 and native BF16 vs 47.63% median), and prove that subtracting the per-channel mean mu_K before orthogonal rotation reduces expected rotated key MSE by (1-f_DC)^-1 (450x-2,000x at Layer 0). We present PinForge-...
  </details>

- **2026-12-24** — Zhexuan Xu, Yuchen Yan, Zuojun Li et al. — [RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](http://arxiv.org/abs/2612.41437v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators introduces variations in appearance, dynamics, and embodiment that complicate exploration and training, but can improve generalization. We introduce RUA-R1, a generalist RUA trained from Qwen3.8-27B via online RL alone ...
  </details>

- **2026-12-24** — Sooyoung Kim, Nicolas Dickenmann, Sai Haneesh Allu et al. — [ProDigi: Towards Generalized Dexterous Manipulation with Agentic Policies](http://arxiv.org/abs/2612.41434v1)
  <details><summary>📄 Abstract</summary>
  Recent work shows that agents based on large language models can act as robot policies that plan movements and adapt them through visual feedback. These results use robots with parallel grippers, and it remains unclear whether the approach extends to dexterous manipulation, where an agent must coordinate multiple joints across the arms, hands and torso. We present ProDigi, an agentic policy for bimanual dexterous manipulation. In a one-time preparation phase, before it sees any task, ProDigi use...
  </details>

- **2026-12-24** — Jonguk Cheon, Jeonghwa Heo, Seokjin Park et al. — [Seasoned Place: Benchmarking Spatial Understanding for Seasoned Robots](http://arxiv.org/abs/2612.41439v1)
  <details><summary>📄 Abstract</summary>
  Robots that repeatedly operate in one place should become seasoned, learning how users' activities change object arrangements. Studying this ability requires long histories linking object states to the activities behind their changes. We introduce Seasoned Place, a real-world benchmark spanning two rooms, 180 chronologically ordered sessions, and 362 object instances. It provides RGB-D, LiDAR, and IMU observations, persistent instance identities, per-session 6DoF poses and complete meshes, and e...
  </details>

- **2026-12-24** — Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker et al. — [Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](http://arxiv.org/abs/2612.41432v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. Even with a 16x wider variant, tr...
  </details>

- **2026-12-24** — Martin Diller, Sarah Alice Gaggl, Yujia Hu et al. — [Exploring Argumentative Knowledge in LLMs through Large-Scale Materialization](http://arxiv.org/abs/2612.41160v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) owe much of their success to internalized knowledge whose nature and scope remain poorly understood. This holds in particular for substantive argumentative knowledge - knowledge of arguments and counterarguments on controversial topics. Understanding the extent and quality of this knowledge is of particular interest as LLMs are increasingly used for argumentative tasks and for generating arguments in downstream applications, and as argumentation has also been propose...
  </details>

- **2026-12-24** — Isaac M Hair, Amit Sahai — [Public Key Encryption from Subexponential Worst-Case Hardness of $n^{1/2-\varepsilon}$-GapSVP, which is NP-Complete](http://arxiv.org/abs/2612.40922v1)
  <details><summary>📄 Abstract</summary>
  We base public-key encryption on the worst-case hardness of a natural NP-complete promise problem. The problem is $n^{1/2-\varepsilon}$-GapSVP in the Euclidean norm, where $n$ is the lattice rank and $0<\varepsilon<1/2$ is any fixed rational. We recently proved this problem NP-hard under deterministic polynomial-time reductions.   Our encryption scheme is Regev's scheme with an exponential modulus, and it is perfectly correct. We prove that it is secure against polynomial-time adversaries provid...
  </details>

- **2026-12-24** — Yiğitali Karaca — [Reverse-mode gradients of particle simulations with discrete random events and a shared field: beam-beam collisions and an agent-based epidemic](http://arxiv.org/abs/2612.40844v1)
  <details><summary>📄 Abstract</summary>
  Particle simulations combine continuous dynamics, discrete random events and a field made by the particles. Automatic differentiation holds each event at its sampled outcome; replacing events by expectations changes the model. In the proposed first-order reverse-mode estimator each particle carries a phantom with one event inverted, and a coupling term, a zero-valued density added before the field computation, carries the events' effect on other particles; the estimator's cost does not grow with...
  </details>

- **2026-12-24** — Kellen Tan Cheng, Anna Lisa Gentile, Chad DeLuca — [Enhancing LLM Factuality for Structured Data](http://arxiv.org/abs/2612.40200v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are typically optimized to process and output high-quality unstructured text, demonstrating remarkable capabilities in a variety of natural language tasks. In many settings, ranging from general knowledge to specialized/proprietary domains, structured data is a key method to inject knowledge into LLMs. Improving the factuality of contemporary LLMs in these scenarios remains an open challenge, given their propensity to hallucinate or generate incorrect responses. In t...
  </details>

- **2026-12-24** — Tyler Morris, Carter Whitworth, Jennifer Martindale-Adams et al. — [DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support](http://arxiv.org/abs/2612.41344v1)
  <details><summary>📄 Abstract</summary>
  Informal caregivers of persons with Alzheimer's disease and related dementias often need timely, practical, and emotionally supportive guidance, yet existing large language model (LLM) evaluations for healthcare primarily emphasize clinical correctness, retrieval faithfulness, or general text quality. These criteria are necessary but insufficient for dementia caregiver support, where a response may be factually accurate while still being too abstract, emotionally insensitive, difficult to unders...
  </details>

- **2026-12-24** — Yuchi Wang, Xinyu Fang, Rongyao Fang et al. — [CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows](http://arxiv.org/abs/2612.41332v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models are increasingly deployed as agents for professional work, making it essential to evaluate whether advances in their capabilities translate into reliable completion of workflows traditionally carried out by human experts. We study this question through computer-aided design (CAD), a representative productivity domain that demands visual-spatial reasoning and long-horizon tool use while providing explicit constraints for reliable evaluation. However, existing CAD ...
  </details>

- **2026-12-24** — Xinxing Yu, Tianshun Han, Yuzhong Wang et al. — [PointCRO: Class-Competition Relative Optimization for Point Cloud Segmentation](http://arxiv.org/abs/2612.41213v1)
  <details><summary>📄 Abstract</summary>
  Current regularization methods for point cloud segmentation typically rely on surrogate objectives defined over feature geometry or output distributions. Our diagnostics show that improvements in these objectives do not consistently translate into higher segmentation accuracy, motivating explicit modeling of point-wise class competition. We observe that many prediction errors arise from imbalanced competition among the ground-truth class, the most competitive incorrect class (TopWrong), and the ...
  </details>

- **2026-12-24** — Yi Zhang, Linseng Zhang, Xiqiao Xiong et al. — [When Should Robot-Use Agents Forget?](http://arxiv.org/abs/2612.41181v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents rely on dialogue history to track task progress, yet when the physical state changes mid-task, outdated dialogue contradicts reality and can hurt execution. Using grasp validity as a clean testbed to isolate when dialogue helps or hurts, we introduce counterfactual post-grasp branching, comparing retained versus cleared dialogue from identical states and fresh cameras when a grasp holds or slips. On a balanced mix of physics-driven slips and intact holds for our primary robot-us...
  </details>

- **2026-12-24** — Arjun Balaji — [Predicting Chain-of-Thought Correctness from Trajectory Geometry](http://arxiv.org/abs/2612.40886v1)
  <details><summary>📄 Abstract</summary>
  We ask whether the geometry of a chain-of-thought (CoT) trace, meaning how it moves through semantic space beyond its raw length, predicts whether its final answer is correct, and whether that prediction is useful in practice. Across 2,800 traces from five language models on FOLIO, GSM8K, and PrOntoQA, we extract interpretable trajectory features (transition energy, path entropy, semantic drift, loopiness, discourse-graph spectra, and direction-sensitive drift) and predict per-trace correctness....
  </details>

- **2026-12-24** — Masatoshi Hanai, Ryo Ishikawa, Taichi Kusumi et al. — [How Can Existing Lab Instruments Become Self-Driving? A First Look at KVM-Based Computer-Use Agents](http://arxiv.org/abs/2612.40874v1)
  <details><summary>📄 Abstract</summary>
  Self-driving laboratories aim to accelerate scientific discovery by letting AI plan and run experiments in a closed loop, which requires every instrument to be controllable by software. Existing laboratories often fall short of this requirement, because many of their instruments are operated only through a GUI for human use. The instrument PC, which runs the GUI, is kept offline and cannot accept additional software. In this work, we explore computer-use agents that operate an instrument PC enti...
  </details>

- **2026-12-24** — Xiao Song, Haonan Qin, Jiaxin Liu et al. — [Mobius: Bridging Mutual Supervision and Compensation between LVLMs and SAMs for Trustworthy Medical Vision-Language Systems](http://arxiv.org/abs/2612.40858v1)
  <details><summary>📄 Abstract</summary>
  Large Vision-Language Models (LVLMs) and Segment Anything Models (SAMs) show promise in medical AI, yet suffer from modality bias with clinical risks: LVLMs frequently generate fluent but visually ungrounded responses, while SAMs struggle to interact with free-form textual instructions. To address these challenges, we propose Mobius, a novel bidirectional framework enabling mutual supervision and compensation between these independent foundations. It introduces two lightweight bridges to facilit...
  </details>

- **2026-12-24** — Chethana Prasad Kabgere, Srinath Srinivasa — [Can Data Flows Be Tracked and Governed Across Systems? Towards an Interoperable Data Flow Protocol for Digital Public Infrastructures, Distributed Systems and AI Agents](http://arxiv.org/abs/2612.40764v1)
  <details><summary>📄 Abstract</summary>
  Personal data is shared across organisations, borders, and increasingly, AI agents and models, under laws that differ by jurisdiction and sector but share a common foundation: a stated purpose, a lawful basis, rights of withdrawal, and accountability. Protocols such as HTTP and India's Unified Payments Interface (UPI) demonstrate how shared specifications enable interoperability across independently developed systems and applications.We propose a similar approach for consent-bound data exchange,...
  </details>

- **2026-12-24** — Jipu Li, Shan Tian, Marco Diana et al. — [Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](http://arxiv.org/abs/2612.40652v1)
  <details><summary>📄 Abstract</summary>
  World models enable closed-loop safety testing for autonomous driving, yet many video-oriented approaches do not explicitly model endogenous multi-agent interactions and persistent driving style heterogeneity, limiting authentic interaction diversity. We propose the Diverse Interactive World Model (DIWM), which uses a Paired Recursive Architecture to concurrently evolve factual and counterfactual traffic worlds from a shared prior state. Integrating a dual-pathway spatiotemporal interaction netw...
  </details>

- **2026-12-24** — Runjing Song, Mengxiao Liu, Jiapeng Tang et al. — [eTorch-QNN: An Open and Extendable Low-Bit LLM Deployment Framework with ExecuTorch and QNN on Qualcomm NPUs](http://arxiv.org/abs/2612.40642v1)
  <details><summary>📄 Abstract</summary>
  Deploying large language models on smartphones and automotive NPUs is bounded by memory capacity and decoding bandwidth, yet existing Qualcomm toolchains remain rigid toward emerging architectures and external quantized formats. We present eTorch-QNN, an open and extendable low-bit deployment framework built on ExecuTorch and QNN. Through reusable weight-loading, graph-compilation, and custom-operator interfaces, it executes external GPTQ W4 and GGUF FP8 weights directly in compressed form via h...
  </details>

- **2026-12-24** — Ahmet Emin Yetkin, Huang Zijun, Li Jinxi — [PlateauTree: Hardware-Tile-Aligned Draft-Tree Speculative Decoding on Ascend NPUs](http://arxiv.org/abs/2612.40521v1)
  <details><summary>📄 Abstract</summary>
  Draft-tree speculative decoding boosts token acceptance over linear chains, yet rarely speeds up modern hybrid-attention LLMs running inside static accelerator graphs. Uniform tree expansion crosses matrix-multiply tile cliffs and triggers MoE expert fanout, branched verification conflicts with static paged-KV and recurrent-state updates, and naive tree-state snapshots consume tens of gigabytes of HBM.   We present PlateauTree, a training-free, lossless draft-tree runtime in vllm-ascend requirin...
  </details>

- **2026-12-24** — Yoon Jeong Cha, Sang Won Lee, Sun Young Park et al. — [Domo: Scaffolding Routine Management for Children with ADHD through AI-mediated Child-Parent Collaboration on Planning, Tracking, and Reflection](http://arxiv.org/abs/2612.40436v1)
  <details><summary>📄 Abstract</summary>
  Developing and maintaining routines can be challenging for children with ADHD and their parents because of difficulties organizing and keeping track of tasks. However, routine-tracking apps offer limited support for children and parents to jointly identify challenges and revise routines and parental support. We present Domo, an AI-mediated system that supports children with ADHD and their parents in planning, tracking, and reflecting by scaffolding collaborative routine management. Our three-wee...
  </details>

- **2026-12-24** — Xiangyu Wen, Ruizhe Chen, Hengrui Gu et al. — [DogmaBench: Evaluating AI Agents on Cross-Modal Biomolecular Research Across the Central Dogma](http://arxiv.org/abs/2612.40388v1)
  <details><summary>📄 Abstract</summary>
  The Central Dogma of molecular biology -- governing how genetic information flows across DNA, RNA, and protein and how these molecules work together in complexes -- underpins modern biology and medicine, from mRNA therapeutics and genome editors to engineered proteins. Yet it remains unclear whether AI agents can carry out real biomolecular research and design across these modalities, because existing benchmarks focus largely on static questions, general science, single-domain protein tasks, or ...
  </details>

- **2026-12-24** — Xin Li, Changmook Kang — [Polarity-Aware Interactive Routing for VLA-Based Autonomous Driving](http://arxiv.org/abs/2612.40282v1)
  <details><summary>📄 Abstract</summary>
  Vision-Language-Action (VLA) models provide a unified framework for autonomous driving, yet existing approaches often rely on implicit attention to fuse latent world states with ego-motion information, without explicitly modeling their planning-relevant interactions. We propose Polarity-Aware Interactive Routing (PAIR), an ego-conditioned interaction module that models dynamic-geometry interactions across multiple future horizons and softly routes them through Stable, Conflict, and Fade polarity...
  </details>

- **2026-12-24** — Farhana Shahid, Maximilian Dittgen, Stella Zhang et al. — [How Does Value-Aligned AI Writing Assistance Impact Conversational Outcomes on Divisive Topics?](http://arxiv.org/abs/2612.40174v1)
  <details><summary>📄 Abstract</summary>
  Online platforms are increasingly integrating LLM-based writing assistants to improve civil discourse. When improving arguments on divisive topics, these assistants often misrepresent users' values and stances. We conducted a two-phase study with 694 participants to examine the impacts of value-aligned writing assistance on online deliberation. In Phase 1, we explored strategies to make LLMs more value-aligned. In Phase 2, participants engaged in divisive discussions and received constructive wr...
  </details>

- **2026-12-24** — Yunyi Chen, Yiyan Xu, Xingrui Wang et al. — [MemAnchor: Memory-Anchored Denoising for Video World Models](http://arxiv.org/abs/2612.40151v1)
  <details><summary>📄 Abstract</summary>
  Interactive video world models generate scenes in response to user actions. To maintain a consistent world, previously observed regions should retain their appearance when revisited, even after long rollouts. Existing memory-augmented models condition the generator on retrieved history, yet revisited regions still exhibit visual drift. We propose MemAnchor, a memory-anchored denoising framework that treats reprojected history as a partial observation of the target view. Alongside historical cont...
  </details>

- **2026-12-24** — Mehmet Iscan — [Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss](http://arxiv.org/abs/2612.41406v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) coding agents retrieve records of earlier issues as memory. An unsuitable record can make an agent fail tasks it would solve alone. For agents with memory, known guarantees hold in expectation or with high probability, not in every run. In this study, a last-place memory rule with a prepaid loss account is developed. The LLM first works without memory. Only when all its attempts fail the tests is one record placed in a clean context for a last attempt, kept only if it ...
  </details>

- **2026-12-24** — Yuanshuai Li, Yuping Yan, Yunqi Zhao et al. — [GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents](http://arxiv.org/abs/2612.41331v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon mobile manipulation requires sustaining physical progress across coupled actions. Existing robot-use agents close the loop over vision and controller status, but these signals alone fail to expose coupled feasibility, realized physical effects, or how local repairs disturb prior progress. Rather than perfecting every motion, reliable long-horizon robot use requires grounding this closed loop in physical execution so recovery targets the missing physical effect. We introduce Grounded...
  </details>

- **2026-12-24** — Xinjian Deng, Jianhua Liu, Haozhe Wang et al. — [One-shot contact-rich manipulation via keypoint-anchored retargeting](http://arxiv.org/abs/2612.41192v1)
  <details><summary>📄 Abstract</summary>
  Retargeting a demonstrated manipulation skill to a new scene requires millimeter-level precision even though the object's appearance, scale and pose have all changed - the situation of one-shot robot programming on short-batch lines, where a fixture is rebuilt every few days and no data budget exists to retrain a policy. We present a retargeting method that consumes one demonstration and trains nothing. It separates what is visually ambiguous from what is computable: a vision-language model answ...
  </details>

- **2026-12-24** — Fernando Julio Cendra, Shangzhe Wu, Gül Varol — [Manicraft: Agentic Manipulation of Articulated Objects](http://arxiv.org/abs/2612.41040v1)
  <details><summary>📄 Abstract</summary>
  Learning to manipulate articulated objects requires diverse data that couple hand motion, contact, and part articulation. Capturing such data requires physical objects, human demonstrations, and 3D annotation or reconstruction, and the captured motion must be retargeted and tracked before it can be executed in physics simulation. Agentic coding is emerging as an approach to synthetic data generation, with recent methods constructing articulated 3D assets as executable programs that an agent iter...
  </details>

- **2026-12-24** — Ye Fang, Shuai Yang, Xin Ma et al. — [MoRA-World: A World Robots Can Practice In](http://arxiv.org/abs/2612.40964v1)
  <details><summary>📄 Abstract</summary>
  Robot learning depends on environments in which to collect data, train policies, and evaluate their performance. On real robots, hardware costs and repeated scene resets make it difficult to run many trials in parallel. We present MoRA-World, a hybrid neural simulator that combines video generation with explicit 3D guidance ranging from projected gripper trajectories to full simulated scenes. Given this guidance and initial images, a video model built on MiniMax H3 predicts how objects in the sc...
  </details>

- **2026-12-24** — Zikang Zhou, Chantong Wang, Hongxin Chen et al. — [ORIGIN-0: Embracing Action-Centric Physical AI Pretraining](http://arxiv.org/abs/2612.40796v1)
  <details><summary>📄 Abstract</summary>
  While multimodal large language models (MLLMs) have unlocked scaling in the digital world, the path toward physical intelligence remains fragmented across vision-language-action models, world-action models, and action-conditioned world models. Beneath this fragmentation lies a foundational question: what learning objective and architecture make Physical AI scalable? Just as language-centric next-token prediction underpins MLLMs, this research explores the same rationale for physical intelligence...
  </details>

- **2026-12-24** — Yiqi Deng, Jiafeng Xu, Haoming Xu et al. — [R3M-WAM: Rethinking End-to-End Memory Supervision for History-Dependent Robotic Manipulation](http://arxiv.org/abs/2612.40741v1)
  <details><summary>📄 Abstract</summary>
  Robotic manipulation is inherently partially observable: similar observations may require different actions depending on interaction history. Many existing vision-language-action (VLA) and world-action model (WAM) policies learn action generation primarily through action-denoising objectives (e.g., diffusion or flow matching), and memory-augmented extensions often inherit these objectives when fine-tuned end-to-end. However, policies trained with these objectives may fit the aggregate action dis...
  </details>

- **2026-12-24** — Jingze Zhang, Ziyu Meng, Dianyi Yang et al. — [SteerWBC: Precise and Steerable Whole-Body Control for Humanoids](http://arxiv.org/abs/2612.40660v1)
  <details><summary>📄 Abstract</summary>
  Humanoid manipulation data remains scarce, while demonstrations from human hands, hand-held grippers, and other robots are far more abundant. Reusing these sources for humanoids requires a whole-body controller that executes sparse 6D keypoint trajectories with millimeter-level precision and coordinated body support. Existing imitation-based whole-body trackers, often lacking global position feedback, drift by several centimeters, whereas decoupled controllers recover end-effector precision at t...
  </details>

- **2026-12-24** — Zijing Wu, Honghua Dong, Guo An et al. — [Coding Agents as Task Compilers: From Specifications to State-Centric Visual Control Specialists](http://arxiv.org/abs/2612.40577v1)
  <details><summary>📄 Abstract</summary>
  In visual control, a coding agent can build the controller rather than be the controller. Using a general-purpose coding agent as the online controller requires repeated model calls during each episode, incurring latency and inference cost. We instead concentrate coding-agent computation in development and formulate task compilation: compiling a task or task family into a reusable specialist that thereafter executes independently through a fixed runtime interface. We instantiate this idea with S...
  </details>

- **2026-12-24** — Jiaming Wang — [LoopRUA: A Self-Improving Robot-Use Agent: the Winning Solution to PhyRC 2027 Phase 1](http://arxiv.org/abs/2612.40549v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents (RUAs), which operate a robot through its sensors and actuators, have demonstrated tabletop, dexterous, and household manipulation, including folding garments on a table, yet little research has examined how they manipulate deformable objects with two coordinated robots. We present LoopRUA, a robot-use agent that improves a program through recursive self-improvement (RSI) on a long-horizon task in which two mobile manipulators dress a seated manikin in a T-shirt. In a closed loo...
  </details>

- **2026-12-24** — Serafino Pandolfini, Matteo Ferrara, Lorenzo Pellegrini et al. — [InpaintTrace: An Object-Level Benchmark for Inpainting Localization Across Time](http://arxiv.org/abs/2612.40548v1)
  <details><summary>📄 Abstract</summary>
  Generative inpainting can produce realistic image manipulations that are difficult to localize. Existing benchmarks offer limited support for systematically varying inpainting scenarios and testing generalization to unseen generators. We introduce InpaintTrace, a benchmark of 24,000 object-level manipulations produced by six inpainting and image-editing models. Object masks are automatically extracted from real-world images, and semantic categories and predefined mask-area ranges promote diversi...
  </details>

- **2026-12-24** — Junsung Park, Jaehwi Song, Byeongguk Jeon et al. — [Semi-Supervised Inverse Dynamics Models: Labeling Human Videos with Robot Actions](http://arxiv.org/abs/2612.40520v1)
  <details><summary>📄 Abstract</summary>
  Human videos are a promising source of diverse and scalable data for vision-based robot learning, but they lack the action labels required to train robot policies. An inverse dynamics model (IDM), which infers the action between consecutive observations, can recover these labels. However, IDMs are typically trained on limited robot datasets, and the embodiment gap between humans and robots limits their accuracy on human videos. In this work, we present Semi-Supervised IDM, which leverages unlabe...
  </details>

- **2026-12-24** — Luiz Eduardo F. C. Lopes, Giovanni Micaroni, Pedro Henrique Machado Zanineli et al. — [Spectra-Expert: A Literature-Derived Structured FTIR Knowledge Base for Materials Science Built with Large Language Models](http://arxiv.org/abs/2612.41290v1)
  <details><summary>📄 Abstract</summary>
  Fourier-transform infrared (FTIR) spectroscopy is widely used for materials characterization, yet interpreting absorption bands often requires consulting dispersed scientific literature. The variability and ambiguity of reported spectral assignments further challenge this task. Here, we introduce Spectra-Expert, a large-language-model-based framework that transforms literature-reported FTIR knowledge into structured, traceable information. The document inventory comprised 7,907 open-access PDFs ...
  </details>

- **2026-12-24** — Guilong Li, Qionghua Liao, Junlin He et al. — [Semantically-guided Dynamic Metric Learning for Zero-Shot Urban Traffic State Inference: Leveraging LLM-Augmented Knowledge Graphs](http://arxiv.org/abs/2612.41272v1)
  <details><summary>📄 Abstract</summary>
  Comprehensive traffic state awareness is essential for modern transportation management, yet full sensor coverage across urban transportation systems remains impractical due to cost constraints. To bridge this gap, this study targets zero-shot urban traffic state inference for unseen nodes lacking detector deployment by proposing a Semantically-guided Dynamic Metric Learning (SDML) framework. Unlike existing methods tied to spatial proximity, SDML constructs a Large Language Model (LLM)-augmente...
  </details>

- **2026-12-24** — O. C. Stoica — [And spacetime emerges as already being](http://arxiv.org/abs/2612.41271v1)
  <details><summary>📄 Abstract</summary>
  Relativistic spacetime has incredible explanatory power and survived all experiments up to date. But when one tries to combine it with quantum theory, internal tensions of quantum theory seem to be amplified in the context of a block universe, eg. superpositions involving different spacetime geometries, the wavefunction collapse, and the value-indefiniteness due to quantum contextuality. At the Fifth Spacetime Conference I proposed that the 4D spacetime is post-determined so that all past and fu...
  </details>

- **2026-12-24** — Jan Chen, Manuel Cherep, Pattie Maes et al. — [Dual-Contrastive Sparse Autoencoders Reveal Features of Musical Interpretation](http://arxiv.org/abs/2612.41246v1)
  <details><summary>📄 Abstract</summary>
  For decades, philosophers and musicologists have debated which features of a performance are constitutive of the work and which express how it is being interpreted. Computational evidence has been hard to assemble: audio embedding models conflate work identity with performance style, and existing interpretability tools for music generators recover flat dictionaries that mix the two. We address this gap with the dual-contrastive sparse autoencoder (DC-SAE), a two-branch sparse autoencoder that us...
  </details>

- **2026-12-24** — Jie Ying — [Do LLM Reviewers Favor LLM-Rewritten Papers? Evidence from Neutral and Acceptance-Maximizing Rewrites](http://arxiv.org/abs/2612.41229v1)
  <details><summary>📄 Abstract</summary>
  LLMs increasingly help both write and review scientific papers. This overlap raises a fairness question: do LLM reviewers favor LLM-rewritten manuscripts over human-written versions of the same work? Such a preference could disadvantage authors who do not use LLMs, even when the science is unchanged. A deeper concern is whether the response persists when a rewrite goes beyond the source evidence. We introduce AIRBench, a matched benchmark built from 117 accepted papers whose arXiv sources predat...
  </details>

- **2026-12-24** — Mohammed Amine El Mrabet, Morad Badrani, Hicham El Mrabet et al. — [SAT: A SOM-Attention Transformer for Topology-Preserving and Interpretable Student Orientation Prediction](http://arxiv.org/abs/2612.41157v1)
  <details><summary>📄 Abstract</summary>
  Accurate prediction of student academic orientations is key to effective academic advising and individualized academic counseling. This requires models that are not only highly predictive but also produce interpretable, population-level representations of student profiles. Kohonen Self Organizing Maps (SOMs) do preserve the topology of the data but are not trained end-to-end for the purpose of prediction. We present the SOM-Attention Transformer (SAT) which incorporates a differentiable Kohonen ...
  </details>

- **2026-12-24** — Ugo Moschella, Charlotte Sleight, Massimo Taronna — [The Analytic Structure of Celestial Amplitudes: Conformal Partial Waves and Light-Ray Blocks](http://arxiv.org/abs/2612.41109v1)
  <details><summary>📄 Abstract</summary>
  We study celestial amplitudes of massive and massless scalar fields in $(d+2)$-dimensional Minkowski space using the hyperbolic slicing. In this slicing the conformal change of basis admits a simple interpretation as a radial Mellin transform of the free Wightman function, whose two orderings fix the $iε$ prescriptions for incoming and outgoing particles. We derive the conformal partial wave expansion of four-point contact and exchange amplitudes and show how these prescriptions determine the sh...
  </details>

- **2026-12-24** — Yuehan Jin, Ziyang Xu, Kaiqi Zhong et al. — [FactorLLM1.0 Technical Report](http://arxiv.org/abs/2612.41077v1)
  <details><summary>📄 Abstract</summary>
  We introduce FactorLLM1.0, an effort to build a high-performing large language model for the specialized task of quantitative factor mining. We construct diverse reasoning-oriented training data from three complementary sources: financial research reports, public factor libraries with operator documentation, and backtest-screened distillation from strong language models. We use supervised fine-tuning (SFT) to adapt Qwen3.8-27B. To evaluate both factor-mining knowledge and the quality of generate...
  </details>

- **2026-12-24** — Ritvij Sharma — [Signal or Spurious? The Diagnostic Trade-off of Debiasing Medical Vision Foundation Models](http://arxiv.org/abs/2612.41059v1)
  <details><summary>📄 Abstract</summary>
  Removing age and sex from a medical foundation model's features is a standard fairness intervention, and the accuracy it costs is usually read as a fairness-accuracy trade-off. The cost has two explanations. The model may use age or sex as a shortcut, or the disease may change the image along the same directions as aging, as glaucoma and aging both change the optic disc. Only the second is a trade-off against biology. We give a test that separates them: it pairs diseased and healthy patients of ...
  </details>

- **2026-12-24** — Xiangjin Hu, Shaoxiong Yang, Yibo Fan et al. — [EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving User Requirements?](http://arxiv.org/abs/2612.41016v1)
  <details><summary>📄 Abstract</summary>
  Users working with deep research agents may revise their requirements as research progresses, yet most existing benchmarks evaluate single-turn tasks with fixed requirements, leaving adaptation to these changes insufficiently assessed. We introduce EvolvingResearch, a multi-turn benchmark that supports fair, turn-by-turn comparisons of deep research agents' ability to adapt to evolving user requirements across 4 scenarios motivated by real-world research needs. Building on DRACO tasks and their ...
  </details>

- **2026-12-24** — Zijia Song, Zhengyi Ma, Yelin Wang et al. — [EmoLoop: A Looped Vision-Language Model for Emotion Recognition and Understanding](http://arxiv.org/abs/2612.40991v1)
  <details><summary>📄 Abstract</summary>
  Emotion recognition and understanding require integrating expressions, behaviors, and scene context to interpret subtle, complex affective cues. However, existing emotion vision-language models (VLMs) are constrained by single-pass forward inference, limiting fine-grained perception and deep reasoning. We therefore propose EmoLoop, a looped VLM that expands representation and reasoning depth via parameter-shared internal iteration without adding backbone layer parameters. Based on inter-layer re...
  </details>

- **2026-12-24** — Ajwad Abrar, Md Kamrul Hasan, Hasan Mahmud — [BenBiasEval: A Multi-Task Benchmark for Evaluating Social Bias in Language Models in Bengali](http://arxiv.org/abs/2612.40974v1)
  <details><summary>📄 Abstract</summary>
  We present BenBiasEval, a culturally grounded multi-task benchmark for social bias in Bengali language models. It comprises 12,000 prompts across four tasks: 9,000 natively authored Bengali question-answering prompts spanning 15 socially salient categories, and 3,000 English-to-Bengali translation prompts that probe honorific allocation, a bias channel English benchmarks have no equivalent for because Bengali marks deference obligatorily. We evaluate sixteen models and four prompt-based mitigati...
  </details>

- **2026-12-24** — Nisarg Shah — [Computing Fair and Efficient Allocations of Indivisible Chores is PPAD-Complete](http://arxiv.org/abs/2612.40895v1)
  <details><summary>📄 Abstract</summary>
  We prove that computing an allocation of indivisible chores that is envy-free up to one chore (EF1) and fractionally Pareto optimal (fPO) is PPAD-complete for additive costs. Hardness holds even when each agent has at most three distinct costs, and it persists when any fixed number of deletions and inverse-polynomial errors in both fairness and efficiency are allowed. On the algorithmic side, we compute in strongly polynomial time allocations that are $3$-approximately EF1 and $2$-approximately ...
  </details>

- **2026-12-24** — Sizhe Cheng, Black Sun, Fengyan Lin et al. — [ExpoComic: Generating Interactive and Content-Faithful Comics from Expository Texts](http://arxiv.org/abs/2612.40830v1)
  <details><summary>📄 Abstract</summary>
  Expository texts, such as manuals and agreements, are often difficult to comprehend due to complex concepts and procedures. While transforming them into comics reduces cognitive load, current generative AI outputs often suffer from misleading metaphors and misaligned information. To address this, we formalize a design space that decouples what to explain from how to explain it, and present ExpoComic, a browser extension using a multi-agent approach to generate coherent, faithful explanatory comi...
  </details>

- **2026-12-24** — Max Dupré la Tour, Simon Mackenzie, Mashbat Suzuki — [Logarithmic Subsidies Suffice for Envy-Freeness with Monotone Valuations](http://arxiv.org/abs/2612.40813v1)
  <details><summary>📄 Abstract</summary>
  We study fair division with subsidies for $n$ agents with monotone valuations over indivisible goods and marginal values bounded by one. We give a deterministic polynomial-time algorithm that achieves envy-freeness with a subsidy of $O(\log n)$ per agent. This improves the previous best upper bound of $O(\sqrt{n\log n})$ per agent. Whether a constant subsidy per agent suffices remains open.
  </details>

- **2026-12-24** — Junfei Lin, Jiehui Qian — [How Visual Encoder Features Shape Interpretations of Ambiguous Figures](http://arxiv.org/abs/2612.40730v1)
  <details><summary>📄 Abstract</summary>
  Ambiguous figures offer a way to examine how features in the vision transformer (ViT) visual encoder contribute to competing interpretations in vision-language models (VLMs). We analyzed nine VLM configurations across 13 stimulus families using layerwise sparse autoencoders (SAEs). Unambiguous control images identified feature pools associated with each interpretation. We traced these pools across visual layers, ranked features by their standardized activation on an anchor image, and compared st...
  </details>

- **2026-12-24** — Md. Nawab Yousuf Ali, Golam Sorwar, Fahad Ahammed et al. — [RiceNet: An Ensemble-Based Deep Learning Framework with Grad-CAM for Explainable Rice Variant Identification](http://arxiv.org/abs/2612.40656v1)
  <details><summary>📄 Abstract</summary>
  Rice is one of the major crops harvested around the world. It is the staple food in many countries of the world. There is a plethora of rice variants. Identifying the variant of rice grain is an important task for harvesting rice and creating new climate-resilient variants. The goal of this study is to leverage deep learning techniques to create a system that can detect a variety of rice on its own. A dataset of 19 thousand images comprising of 38 distinct rice variants was utilized for model tr...
  </details>

- **2026-12-24** — Hao Wang, Jiayi Ding — [Deconstructing Selective Full-Parameter LLM Post-Training:ZeRO-2 State Integrity, Prefix Cost Laws, and When Static Masks Suffice](http://arxiv.org/abs/2612.40610v1)
  <details><summary>📄 Abstract</summary>
  Freezing transformer blocks accelerates full-parameter LLM post-training without altering architectures or inference, yet frozen weights can hide optimizer-state corruption and equally wide masks can incur very different backward costs. We deconstruct selective post-training atop stock DeepSpeed ZeRO-2 and vLLM via a controlled harness (FREELUNCH). First, we diagnose a multi-group AdamW recovery bug where frozen weights stay exact while no-decay moments drift; fail-closed flat-partition inversio...
  </details>

- **2026-12-24** — Somnath Roy, Anirban Ray, Asesh Roy Chowdhury — [Geometric Structure of the Strange Attractor in the Forced Duffing Oscillator: A KCC Theory Approach](http://arxiv.org/abs/2612.40540v1)
  <details><summary>📄 Abstract</summary>
  The maximal Lyapunov exponent is a widely used metric of chaos, but its asymptotic value fails to provide us much about the development of the instability locally along a trajectory. Here, we study this geometric feature of the periodically forced double well Duffing oscillator using the Kosambi-Cartan-Chern (KCC) theory based on Finsler geometry. We transform the nonautonomous oscillator into an autonomous system in three dimensions and calculate the corresponding KCC geometric quantities and t...
  </details>

- **2026-12-24** — Azamat Shavlukov — [The Fold Singularity in Transonic Gas Dynamics on the Type-Change Line of the Chaplygin Equation](http://arxiv.org/abs/2612.40492v1)
  <details><summary>📄 Abstract</summary>
  A nonlinear equation of mixed type, generalizing the steady transonic equation, is equivalent to a quasilinear system of two first-order equations. The hodograph transformation and the introduction of a potential reduce this system to the Chaplygin equation. We consider its analytic solutions in a sufficiently small open neighborhood of the origin. Suppose that the Jacobian of the hodograph transformation vanishes at $(0,0)$ on the type-change line of the Chaplygin equation and that $B_{vv}(0,0)...
  </details>

- **2026-12-24** — Simeon Allmendinger, Lars Böcking, Benedikt Hahn et al. — [Does the Denoising Trajectory Reveal the Source of Uncertainty in Diffusion Language Models?](http://arxiv.org/abs/2612.40478v1)
  <details><summary>📄 Abstract</summary>
  For a large language model, the source of uncertainty determines the appropriate response. An ambiguous prompt calls for a clarifying question, whereas missing knowledge calls for retrieval or abstention. In autoregressive generation, the model decides one token at a time. During a single generation we therefore observe only the distribution over the next position, conditioned on a prefix that is already set. Whether the uncertainty stems from many valid answers or from missing knowledge only be...
  </details>

- **2026-12-24** — Luke Nicholls, Cheryl L. Carmichael — [The LLM as Social Actor: Toward a Dyadic Psychology of Conversational AI](http://arxiv.org/abs/2612.40457v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) represent an unprecedented extension of our social worlds, participating in domains of relationship and influence previously reserved for humans. Unlike earlier technologies, which could passively elicit social cognition, LLMs have become social actors in their own right, capable of perceiving and adapting to us in return. Whereas prior psychological research primarily focused on the user, we argue that explaining their impact requires an account of both sides of the...
  </details>

- **2026-12-24** — Zixiang Ni, Weijie Ren, Yang Liu et al. — [Same Function, Different Dynamics: Understanding Muon's Response to Reparameterization](http://arxiv.org/abs/2612.40446v1)
  <details><summary>📄 Abstract</summary>
  Understanding how parameter representation affects learning is important for optimizer design. Function-preserving reparameterizations reveal this dependence, but update differences alone do not explain how update geometry and optimizer history shape subsequent predictions. To investigate this connection, we develop Local Intervention-Based Response Analysis (Libra), a state-resolved framework for studying Muon's response to reciprocal channel scaling in SwiGLU language models. With consistently...
  </details>

- **2026-12-24** — Ziyan Sui, Yunqing Ma, Chenhao Liu et al. — [Fusing Zero-Shot Foundation Model Forecasts with Arrival Hazards for Serverless Keep-Alive Decisions](http://arxiv.org/abs/2612.40401v1)
  <details><summary>📄 Abstract</summary>
  Serverless platforms mitigate cold starts by keeping idle applications in memory, which incurs memory costs. Pretrained time series foundation models could supply the forecasts behind keep-alive decisions without platform-specific training, yet their reported accuracy on cloud workloads is poor. We evaluate these models in terms of downstream decision cost rather than forecasting error. We derive the keep-alive rule that is optimal under a minute-level cost model, estimate invocation probabiliti...
  </details>

- **2026-12-24** — Tianle Zhang, Wanlong Fang, Jiaqi Zhu et al. — [Do What You Say: Towards Verifiable Reasoning for Scientific Editing](http://arxiv.org/abs/2612.40379v1)
  <details><summary>📄 Abstract</summary>
  Language models increasingly produce plans or rationales before their final outputs to guide generation and support supervision. When these traces are used for auditing or process supervision, a mismatch between their stated actions and the final output creates a say-do gap. Scientific editing provides a concrete testbed for this problem because domain tools can check both the requested outcome and the realized input-output transformation. Yet free-form traces make such comparison difficult beca...
  </details>

- **2026-12-24** — Bowen Zeng, Sitai Ye, Peipei Song et al. — [Emotion-o3: Thinking with Emotion Primitives for Multimodal Emotion Reasoning](http://arxiv.org/abs/2612.40256v1)
  <details><summary>📄 Abstract</summary>
  Multimodal emotion reasoning increasingly relies on textual chain-of-thought to interpret audiovisual cues, yet the lack of explicit spatiotemporal references makes the evidence difficult to verify or revisit. To address this challenge, we propose Thinking with Emotion Primitives, a new reasoning paradigm built on structured audiovisual evidence units, each coupling semantic descriptions with spatiotemporal grounding. This paradigm makes emotion evidence both verifiable and actionable. To suppor...
  </details>

- **2026-12-24** — Yiheng Sun, Huifei Wang, Yancheng Zhu et al. — [State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs](http://arxiv.org/abs/2612.40097v1)
  <details><summary>📄 Abstract</summary>
  LLM agents build on prior work, whether resuming their own tasks or collaborating with others. Natural language offers a flexible way to carry working state across stages. Yet even an agent with a perfect understanding of the past must decide what to carry forward before it knows what will matter next. Each handoff selects, compresses, and reorganizes information for the work ahead. Once the original records fall out of view, one stage's interpretation can become the evidence on which the next a...
  </details>

- **2026-12-23** — M. Z. Naser — [A Multi-Agent Method for Detecting and Verifying Technical Flaws and Departures from Codal Intent in Building Codes](http://arxiv.org/abs/2612.40338v1)
  <details><summary>📄 Abstract</summary>
  Building codes and standards express design requirements through clauses, tables, figures and equations that engineers are expected to apply as written. This expectation rests on each provision agreeing with the rest of the document, whereas in practice, conflicts between provisions range from typographical errors to technically wrong requirements that lead to unconservative designs. Although errata correct the conflicts users report, the actual share of conflicts that remain unreported has not ...
  </details>

- **2026-12-23** — Amin Nikanjam, Ching-Ting Tsai, Bradley Rose et al. — [MEM-GEPA: Experience-Driven Evolution of LLM-Based Agents through Mutation Memory](http://arxiv.org/abs/2612.40020v1)
  <details><summary>📄 Abstract</summary>
  Agents increasingly need to improve their behavior on complex tasks through repeated execution, evaluation, and adaptation. However, improvement attempts are often treated as individual steps, leaving limited persistent knowledge of which modifications were tried, why they were proposed, and what consequences they produced. We propose MEM-GEPA, an experience-driven extension of GEPA that introduces a persistent Mutation Experience Memory (MEM) to record structured parent-child mutation experienc...
  </details>

- **2026-12-23** — Yuhan Wu, Jenmy Zhang — [PhysFauna: World-Grounded 3D Quadruped Motion Across Species](http://arxiv.org/abs/2612.39975v1)
  <details><summary>📄 Abstract</summary>
  Wildlife footage offers diverse examples of natural quadruped movement that can serve as reference for character animation. However, recovering 3D quadruped motion in a gravity-aligned world frame from monocular video remains challenging and underconstrained. Unlike human motion capture, limited public 3D quadruped mocap exists mostly for dogs and horses. In our experiments, a model trained on these datasets alone struggles to reconstruct some poses in the wild. We introduce PhysFauna, a two-pha...
  </details>

- **2026-12-23** — Volodymyr Budzan, Vasyl Borsuk, Eduard Anton et al. — [PlanSight: Grounded Question Answering on Construction Drawing Sets](http://arxiv.org/abs/2612.39969v1)
  <details><summary>📄 Abstract</summary>
  Answering questions about construction drawings often requires reading symbols, labels and connections across several sheets. Most existing benchmarks for multimodal large language models (MLLMs) use single-sheet multiple-choice questions without checking whether models can locate relevant elements. We introduce PlanSight, a benchmark with 3,039 multistep questions in 50 task types, using one to three architectural, HVAC, lighting or structural drawings. Models must align floor plans across shee...
  </details>

- **2026-12-23** — Shiwei Hong, Siying Hu, Lingyao Li et al. — [Living with Domestic Volumetric AI Companions: Feature and Role Expectations in Early-Adopter Communities](http://arxiv.org/abs/2612.39895v1)
  <details><summary>📄 Abstract</summary>
  Advances in large language models (LLMs), real-time character animation, and compact three-dimensional displays are enabling a new class of domestic volumetric AI companions: standalone multimodal devices that present persistent characters with an apparent three-dimensional presence in the home. Little is known about the features and domestic roles anticipated in these emerging products' early-adopter communities. We collected and analyzed 4,381 suggestion posts from two official product Discord...
  </details>

- **2026-12-23** — Yubin Qu, Ying Zhang, Gelei Deng et al. — [DiffScope: Differential Testing of Overeager Behavior in Coding-Agent Harnesses](http://arxiv.org/abs/2612.39844v1)
  <details><summary>📄 Abstract</summary>
  A coding agent can complete a task while taking actions that exceed its authorization, such as deleting a backup during routine cleanup. With the requested model fixed, the harness determines which proposed actions take effect, yet existing evaluations vary the agent or base model without isolating it, and identify overeager behavior by matching command text, which can flag blocked commands as violations and miss effects on resources the text does not name.   We present DiffScope, an overeager-t...
  </details>

- **2026-12-23** — Simone Scaringi, Paul J. Groot, Christian Knigge et al. — [Wide unseen companions to white dwarfs within 500pc from joint Gaia DR4 and multi-epoch archival astrometry](http://arxiv.org/abs/2612.39784v1)
  <details><summary>📄 Abstract</summary>
  White dwarfs (WDs) are well suited to searches for unseen companions because photometry alone can rule out main-sequence companions. Gaia Data Release 4 (DR4) provides orbits for such binaries only up to periods of ~6.5 yr, just beyond its 5.5 yr baseline. Wider companions show up as excess astrometric scatter and curved arcs. In work carried out largely by generative AI agents, we search for such companions to WDs within 500 pc that have no DR4 orbit, adding SDSS, Pan-STARRS1 and ZTF positions ...
  </details>

- **2026-12-23** — Komla Domelevo, Stefanie Petermichl, Alexander Volberg — [Strips and iterated commutators 2](http://arxiv.org/abs/2612.39782v1)
  <details><summary>📄 Abstract</summary>
  This file isolates and reorganizes the continuous part of the construction. The reverse-ordered tree, the path tests, and the packing lemma are imported from the dyadic companion 'Strips and iterated commutator'. The new analytic steps are arranged to imitate the dyadic proof as closely as possible. Proposition 14.1 has the same local-plus-global form as dyadic Proposition 11.1: one projected strip identity is promoted to a uniform whole-tree embedding. Lemma 15.1 then follows the four steps of ...
  </details>

- **2026-12-23** — Monica Spisar — [Which Clauses Reduce Cheating? Decomposing an Anti-Scheming Specification on Impossible Coding Tasks](http://arxiv.org/abs/2612.38902v2)
  <details><summary>📄 Abstract</summary>
  Safety specifications such as the anti-scheming specification of Schoen et al. (2025) reduce covert behavior in reasoning models, but their effect has been measured only as a whole. That specification has two groups of clauses: anti-scheming principles, which forbid covert action and deception, and general principles on transparency, escalation and strict adherence. We supply the abridged specification in context, whole or in parts, on ImpossibleBench coding tasks whose unit test contradicts the...
  </details>

- **2026-12-23** — Zhiqi Xia, Yihuan Wang, Jinlong Hu et al. — [Driving-OPD: Learning Complementary Driving Experts with Reward Variance-Aware RL and On-Policy Distillation](http://arxiv.org/abs/2612.38396v2)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) is increasingly adopted for post-training of Vision-Language-Action (VLA) models in end-to-end autonomous driving. However, existing approaches mainly optimize a single policy, leaving the effect of different RL treatments on driving capabilities underexplored. Under structured driving rewards, we find that GRPO's variance-dependent scaling changes the relative optimization emphasis across rollout groups. Motivated by this, we introduce reward-variance-aware RL, which...
  </details>

- **2026-12-23** — Terry Jingchen Zhang, Oscar Yasunaga, Wenyuan Jiang et al. — [SuperSycophantic: Stress-Testing Frontier Models from Single- to Multi-Turn Sycophancy](http://arxiv.org/abs/2612.40612v1)
  <details><summary>📄 Abstract</summary>
  Language models trained to maximize user satisfaction often tend to agree with users at the expense of factuality and impartial judgment, a behavior known as sycophancy that poses serious risks in high-stakes decision support. We present SuperSycophantic, a systematic stress-testing framework spanning first-turn context framing and multi-turn user pressure. It covers objective (OBJ) questions with verifiable answers and subjective (SUB) decisions with two balanced, defensible options and no grou...
  </details>

- **2026-12-23** — Wanshui Gan, Jinghao Yan, Kaixu Chen et al. — [Spatial Coding First Exam: Evaluating Native Spatial Coding of VLMs in Metric Space](http://arxiv.org/abs/2612.39846v1)
  <details><summary>📄 Abstract</summary>
  We introduce Spatial Coding First Exam, a benchmark for evaluating the native spatial coding capabilities of vision-language models (VLMs) in metric space. The benchmark assesses the ability of VLMs to reconstruct real-world scenes as executable 3D programs across driving, indoor, and tabletop environments, jointly evaluating geometric, semantic, and visual fidelity. Our results show that GPT-6.3 Astra, given a single uncalibrated RGB image, outperforms all five evaluated dedicated depth models ...
  </details>

- **2026-12-23** — JiHyuk Byun, Jungmyung Wi, Geewook Kim — [Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict](http://arxiv.org/abs/2612.39754v2)
  <details><summary>📄 Abstract</summary>
  Web agents now book, buy, and post for users on real websites, but doing everything a user asks can harm other people. Booking five restaurants for a user who will visit only one leaves four tables empty, while just refusing the request leaves the user with none. How much to do depends on the service, so an agent must follow the policy of its operator. We call this ability controllability, and existing benchmarks rarely measure it on live web services. We introduce H$^2$WA, a benchmark of 283 ta...
  </details>

- **2026-12-23** — Wenzhen Li, Haojian Huang, Xiaofang Wu et al. — [NetScribe: Learning to Write Robot Policy Networks from Expert Networks](http://arxiv.org/abs/2612.40615v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) enable zero-shot robotic control without task-specific training: given a language instruction, they either synthesize a control program or directly predict end-effector poses. While effective for quasi-static pick-and-place, both paradigms break down on dynamic and fine-grained manipulation, where the robot must react continuously to visual feedback at every control step. We introduce NetScribe, a vision-language model (VLM) that conditions on a language instruction ...
  </details>

- **2026-12-23** — Kai Jie Wong, Rong Luan, Arpita Biswas — [Possibilities and Barriers in Restoring Maximin Share Fairness Through Cost-Sensitive Sharing](http://arxiv.org/abs/2612.40088v1)
  <details><summary>📄 Abstract</summary>
  We study the problem of fairly allocating indivisible goods among agents with competing preferences in the cost-sensitive $k$-sharing setting. Here, each good may be shared among at most $k$ out of $n$ agents, and sharing incurs a utility cost. We consider the maximin share (MMS) as a classical fairness criterion. It is well known that exact MMS allocations can fail to exist without sharing, even for three agents. However, prior work shows that MMS is guaranteed with cost-free pairwise ($k=2$) s...
  </details>

- **2026-12-23** — Wen Xing, Shuai Li, Ebasa Temesgen et al. — [Share First, Specialize Later: Temporal Parameter Sharing in Multi-Agent Reinforcement Learning](http://arxiv.org/abs/2612.40061v1)
  <details><summary>📄 Abstract</summary>
  In multi-agent reinforcement learning (MARL), behavioral diversity among agents is crucial when a task requires them to pursue distinct goals, cover different areas, or take on asymmetric roles. Existing methods induce this diversity by modifying the training objective or the policy architecture, often at the cost of extra structural and hyperparameter complexity. We instead induce diversity through training dynamics alone, via temporal parameter sharing: agents first pre-train a single shared, ...
  </details>

- **2026-12-23** — David A. Fehr, Samuel G. Carter, Rachael L. Myers-Ward et al. — [Room Temperature Multiphoton Optically Detected Magnetic Resonance and Double Quantum Enhanced Sensing with V$_{\rm 2}$ Silicon Vacancies in Isotopically Purified 4H-SiC](http://arxiv.org/abs/2612.40019v1)
  <details><summary>📄 Abstract</summary>
  Silicon vacancy color centers in silicon carbide (SiC) are a promising quantum sensing platform due to their long coherence times and room-temperature optically detected magnetic resonance (ODMR) contrast. Recent studies of silicon vacancies in isotopically-purified SiC have reported significantly prolonged coherence times and the emergence of new spectral lines, but the implications for enhanced magnetic field sensitivity remain incompletely explored. In this work, we present room-temperature O...
  </details>

- **2026-12-23** — Erica Martin, Hosein Hasanbeig, Austin Z. Henley — [Bringing Expert Judgment into AI Grading: Meta-Rubrics for Evaluating and Hill-Climbing Spreadsheet Agents](http://arxiv.org/abs/2612.40017v1)
  <details><summary>📄 Abstract</summary>
  Rubric-guided LLM graders now both score agents and define the objective that agents are hill-climbed against. When a rubric encodes the wrong notion of quality, optimization amplifies the error. We report on UXBench, a rubric-based UX evaluation of spreadsheet agents, and on an audit of its grader by five finance professionals in three probe scenarios (75 dimension-level judgments). Experts endorsed 24 of 25 verdicts when a criterion was explicit and its evidence visible. Experts also judged ho...
  </details>

- **2026-12-23** — Yasmin Salehi, Neda Kordjazi, Mariam Dundua et al. — [Grounded Entity-Attribute-Value Extraction from Operational Documents](http://arxiv.org/abs/2612.39997v1)
  <details><summary>📄 Abstract</summary>
  Extracting reusable entity-attribute-value (EAV) records from operational documents requires locating the relevant text, associating the fields correctly, and avoiding extraction from passages that make no claim. We evaluate an encoder-based pipeline with a fine-tuned span highlighter, four grouping methods, and an optional classifier for rejecting nonclaim passages, on human-annotated technical documentation for a commercial cloud computing service. Across five paired seeds, the precision-const...
  </details>

- **2026-12-23** — Valiyeh A. Nezhad, Tolga Çukur — [Equilibrium Adaptation of Foundation Models for MRI Reconstruction](http://arxiv.org/abs/2612.39993v1)
  <details><summary>📄 Abstract</summary>
  Medical foundation models (FMs) offer access to rich visual representations learned from multimodal datasets substantially larger than raw k-space datasets typically available to build MRI reconstruction models. However, their use in MRI has primarily focused on downstream image analysis, whereas recent attempts to incorporate their pretrained representations into image formation through feature-based regularization or unrolling have yielded limited gains over task-specific reconstruction method...
  </details>

- **2026-12-23** — Yi-Jen Shih, Haohe Liu, Puyuan Peng et al. — [SpeechReader: Text LLMs Understand, Edit, and Generate Speech without Ever Hearing It](http://arxiv.org/abs/2612.39974v1)
  <details><summary>📄 Abstract</summary>
  Recent speech LLMs can both listen and speak, typically by adapting a text LLM to speech representations. However, this adaptation demands substantial paired data and training compute, and often degrades the underlying text LLM's capabilities. We instead ask whether speech can be represented solely in plain text so that any frozen text LLM can process it directly. We propose SpeechReader, whose encoder describes an utterance's spectrogram in SpectroText, a plain-text sequence of phones annotated...
  </details>

- **2026-12-23** — Yuchen Lou, Xiaotian Wang, Minshuo Chen et al. — [MCMC-Guided Remasking for Discrete Diffusion: Bias-Controlled Parallel Inference](http://arxiv.org/abs/2612.39913v1)
  <details><summary>📄 Abstract</summary>
  Masked diffusion models (MDMs) offer a promising alternative to autoregressive language models by enabling parallel token generation. Recent self-correction techniques, such as remasking, can improve generation quality, but their behavior under parallel token updates still remains poorly understood. In particular, the induced transition kernels can deviate from the desired sampling dynamics, undermining the motivation of diffusion-based generation. In this work, we introduce BReSC (Balanced Rema...
  </details>

- **2026-12-23** — Youngseung 'Noah' Jeon, Kat Limqueco, Benjamin Garcia et al. — [AgentAgora: Evolving Perspectives through Multi-Agent Deliberation for Research Ideation](http://arxiv.org/abs/2612.39896v1)
  <details><summary>📄 Abstract</summary>
  Research ideation involves exploring alternative ways of framing, explaining, and investigating a problem. Collaboration expands this exploration as different perspectives come together, allowing new ideas and directions to emerge. Current multi-agent systems (MAS) support ideation through diverse agent perspectives, but offer limited support for understanding how perspectives are formed, how they contribute to research ideas, and how they evolve. We present AgentAgora, an interactive MAS with t...
  </details>

- **2026-12-23** — Liqiang Jing, Xinya Du — [PeerEval: An Open Toolkit and Leaderboard for Ranking LLMs by Peer Review](http://arxiv.org/abs/2612.39779v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly evaluated by other LLMs, but a single judge brings its own preferences into the ranking, including a strong preference for its own answers. We present PeerEval, an open toolkit and public leaderboard that ranks LLMs by peer review: every model answers the same questions, every model judges anonymous pairs of answers in both display orders, and the verdicts are aggregated with PRD Peer Rank, which weights each judge by how well its own answers are rat...
  </details>

- **2026-12-23** — Alessandro Pagani, Marco Cominelli, Liying Han et al. — [Controlled Rate Editing in Time-Series Foundation Model Representations](http://arxiv.org/abs/2612.38801v2)
  <details><summary>📄 Abstract</summary>
  Time-series foundation models can produce accurate forecasts without revealing whether interpretable temporal attributes are accessible to controlled intervention. We study this question through Property Editing in Time-Series Foundation Model Representations (PETS-FMR): dominant frequency in synthetic sinusoids and heart rate in synthetic electrocardiograms (ECGs). A decoder-conditioned $β$-variational autoencoder reconstructs a frozen model's hidden state from a continuous residual code and ca...
  </details>


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 783 |
| prompt-injection | 791 |
| memory-poisoning | 62 |
| tool-use-attack | 197 |
| backdoor | 624 |
| adversarial-attack | 717 |
| privacy-leakage | 4966 |
| steganography | 111 |
| misuse | 1512 |
| red-teaming | 175 |
| vulnerability | 4673 |
| defense | 4736 |
| alignment | 4391 |
| robustness | 4781 |
| watermark | 991 |
| unlearning | 155 |
| agent-safety | 73 |
| benchmark | 85 |
| survey | 532 |
| other | 13815 |

---

📚 **全部 44170 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-29 14:26:02*