<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-44343-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-30 04:46 ｜ **论文总数 / Total Papers**: 44343（近 30 天 / Recent 30 days: 5094）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 44343 篇论文（含摘要、分类筛选、搜索）/ View all 44343 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 784
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 794
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 63
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 197
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 624
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 720
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4973
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 111
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1517
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 175
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4685
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4756
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4412
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4794
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 994
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 156
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 74
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 86
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 535
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 13893

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 5094 篇，完整 44343 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 5094 papers from the last 30 days (with date, authors & abstract). For the full list of 44343 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 3 papers

- **2026-12-29** — Zhiyuan Ma — [Behavioral Control and Capability Transfer with Closed-Form Weight Edits in Language Models](http://arxiv.org/abs/2612.45750v1)
  <details><summary>📄 Abstract</summary>
  A closed-form weight edit can change a model's decisions. Does it also improve the outcome? We compute edits from activations by projection or constrained regression. On Qwen3.8-27B, two policies shared one output direction per layer. Together they raised the decline rate on fresh medication-dosing requests from 2.3% to 83.7% and lowered it on a previously used benign set from 68.3% to 5.5%. We measured adherence without grading the new answers. In our main comparison, we derived 12 edits direct...
  </details>

- **2026-12-28** — Jincheng Ying, Yinhao Xiao, Wenlin Li et al. — [Do Language Models Reassess Safety When the Task Changes?](http://arxiv.org/abs/2612.44404v1)
  <details><summary>📄 Abstract</summary>
  Safety alignment trains large language models (LLMs) to refuse harmful requests while remaining useful on benign tasks. To make this distinction, an LLM must consider both the content of a request and what the user asks it to do. For example, translating a question about a dangerous activity may be safe, whereas answering it may provide instructions for carrying out that activity. Recent studies have shown that jailbreak attacks can bypass these safeguards. By rephrasing a request or introducing...
  </details>

- **2026-12-24** — Ziyang Dou, Ao Liu, Linjing Li et al. — [QSPrompt: Quotient-Spectral Soft Prompt for Jailbreak Defense in Vision-Language Models](http://arxiv.org/abs/2612.40649v1)
  <details><summary>📄 Abstract</summary>
  In this work, we study inference-time jailbreak defense against multimodal attacks on vision-language models (VLMs). Existing defenses often estimate jailbreak risk directly in the raw hidden space or subspaces derived from it, and then apply fixed interventions. Such designs have two limitations. First, the representation spaces retain residual benign task semantics that may interfere with risk estimation. Second, fixed interventions often fail to adapt to input-specific risk while preserving b...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 13 papers

- **2026-12-29** — Zhiyu Shen, Wujun Shi, Jiyuan Liu et al. — [ExecSafe: Benchmarking and Verifying Code Interpreter Agent Safety Beyond Harmless Outcomes](http://arxiv.org/abs/2612.46545v1)
  <details><summary>📄 Abstract</summary>
  Code interpreter (CI) agents complete tasks by running Python across files and local services, where what code can reach often exceeds what a task authorizes. CI safety benchmarks often test how agents respond to harmful requests or prompt injections. On benign tasks, however, outcome-based evaluation can miss unauthorized attempts when OS permissions prevent realized harm. To evaluate agent behavior at scale, we introduce ExecSafe, which automatically generates sandboxed tasks and deterministic...
  </details>

- **2026-12-29** — Weixian Deng, Zhiwei Xu, Xiaolin Peng et al. — [Delete-to-Deceive: Weaponizing Prompt Injection Sanitizers in LLM Agents](http://arxiv.org/abs/2612.46389v1)
  <details><summary>📄 Abstract</summary>
  Detect-then-remove defenses protect language model agents from indirect prompt injection by stripping suspicious spans from untrusted tool outputs. These spans can also contain facts essential to the task. We show how this overlap turns sanitization into an attacker-controlled deletion primitive. An adaptive attacker places a mild trigger near a value they cannot modify directly. When the sanitizer removes both, the agent may adopt a passive substitute (integrity compromise) or abort the task (a...
  </details>

- **2026-12-29** — Weikai Lu, Ziqian Zeng, Jiatai Zhou et al. — [CanaryIPI: Turning Model Susceptibility into a Defense against Visual Indirect Prompt Injection](http://arxiv.org/abs/2612.46006v1)
  <details><summary>📄 Abstract</summary>
  Applications built on Vision-Language Models (VLMs) often rely on untrusted external images to support user tasks, making them vulnerable to visual indirect prompt injection (IPI), in which malicious instructions embedded in images may hijack model behavior. However, existing defenses struggle to cope with increasingly visually concealed attacks or incur substantial inference cost. To address these challenges, we propose CanaryIPI, which employs a lightweight, attack-susceptible auxiliary VLM as...
  </details>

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


### 📂 memory-poisoning
*记忆投毒与篡改 / Memory Poisoning & Tampering* — 1 papers

- **2026-12-29** — Nahom Birhan, Nanzi Yang, Daniel Takabi — [Beyond Attack Success Rates: Understanding and Evaluating Cross-Agent Attacks with MASRange](http://arxiv.org/abs/2612.45723v1)
  <details><summary>📄 Abstract</summary>
  Unlike single-agent systems, multi-agent systems (MAS) built on large language models coordinate tasks across agents with different roles and permissions. This collaboration allows attacks to reach agents with broader permissions through messages or shared state, and individually permitted actions to combine into harm. Existing evaluations leave gaps in connecting attack propagation to verified consequences. Single-agent benchmarks assess attacks on individual agents; attribution from multi-agen...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 3 papers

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


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 3 papers

- **2026-12-29** — Matan Ashuach, Stefano Recanatesi — [Steering or Storing? Hijacking Latent Thoughts to Test How We Interpret Them](http://arxiv.org/abs/2612.46372v1)
  <details><summary>📄 Abstract</summary>
  Interpretability methods find hidden-state subspaces that we trust to explain, monitor and edit models. Distributed alignment search (DAS), a leading method, finds and tests a subspace with the same operation: swapping its content between inputs and checking that the answer changes as expected. But a subspace that only steers the answer can pass this test just like one that stores the intermediate value we read into it. Here we test control and value separately. For control, we use adversarial a...
  </details>

- **2026-12-29** — Eman Maali, Matthew Wicker — [Domain-Specific Attacks are Necessary for Measuring Agent Robustness](http://arxiv.org/abs/2612.45896v1)
  <details><summary>📄 Abstract</summary>
  Agent capabilities are benchmarked across diverse tasks and harnesses for a holistic evaluation, yet agent robustness is still largely evaluated using general-purpose harmful-query benchmarks. Further, adversarial attacks are developed and optimized against these general-purpose benchmarks, leading to a scenario in which both attacks and evaluations can miss the threat surfaces exposed by domain-specific deployments. We introduce CaveatBench, a novel agentic-commerce benchmark in which LLM shopp...
  </details>

- **2026-12-28** — Guoming Wu, Lannan Luo, Qiang Zeng — [Why Memorize When You Can Mutate? A Stateless Defense Against Query-Based Black-Box Adversarial Attacks via Learned Model Diversity](http://arxiv.org/abs/2612.45480v1)
  <details><summary>📄 Abstract</summary>
  Stateful defenses detect query-based black-box attacks by looking for patterns in past requests. Yet an adversarial example transferred from another model can fool a classifier on the first request. We present DISSENT, a stateless defense that uses model mutation to limit adversarial transferability. Simply switching models offers little protection if the same perturbations fool them all. We therefore learn a distribution of diverse model variants that share fewer vulnerabilities, using Bayesian...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 25 papers

- **2026-12-29** — Siddhant Ujjain, Vaibhav Kagathara, Pooja Singh et al. — [ST-BiT: Spatio-Temporal Bipartite Transformer Network for Interaction-Preserving EEG-Based Dementia Subtyping](http://arxiv.org/abs/2612.46307v1)
  <details><summary>📄 Abstract</summary>
  EEG-based dementia classification often degrades under clinically realistic subject-wise evaluation due to non-stationarity and large inter-subject variability. A key modeling limitation is relation compression: many EEG-GNN pipelines encode functional connectivity as scalar edge weights and blur interaction structure during message passing, while models may also exploit subject-specific cues. We propose ST-BiT, a Spatio-Temporal Bipartite Transformer that represents electrodes as node tokens an...
  </details>

- **2026-12-29** — Shubin Chen, Zhiyuan Liu, Zhihao Zhan et al. — [ReCAST-WAM: Rethinking Conditioning and Supervision Targets for Robust World-Action Modeling](http://arxiv.org/abs/2612.46953v1)
  <details><summary>📄 Abstract</summary>
  World-action models (WAMs) couple future world prediction with action generation to ground physical control, yet policies fine-tuned on clean demonstrations degrade sharply under visual scene shifts. Clean demonstrations lack distractors, while uniform video losses reconstruct static backgrounds alongside task motion. Online augmentation adds visual diversity without extra sensors or generative editors, but shared causal video tokenization entangles current conditioning with future supervision t...
  </details>

- **2026-12-29** — Aditya Jain, Anmol Pandey, Liang Chen — [MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory](http://arxiv.org/abs/2612.46914v1)
  <details><summary>📄 Abstract</summary>
  Multi-tenant agent memory systems face a security property distinct from cross-tenant leakage: even when access control is enforced and every retrieved fragment carries valid provenance to a real record in a real tenant, the agent's downstream recall of the event described by those fragments may fabricate facts across confidentiality boundaries. We call this fragment-faithful, event-false recall: every output component may be supported by a real retrieved fragment, yet the composed event does no...
  </details>

- **2026-12-29** — Muzammil Behzad — [Agentic IoT Benchmarking Through End-to-End Evaluation of Small-Large Model Collaboration](http://arxiv.org/abs/2612.46468v1)
  <details><summary>📄 Abstract</summary>
  AI agents on Internet of Things (IoT) devices increasingly pair an always-on small language model (SLM) with on-demand large language models (LLMs) at the edge or in the cloud. Evaluating these agents requires more than model accuracy because their practical value depends on task success, end-to-end latency, device energy, transmitted bytes, monetary cost, resilience to intermittent connectivity, and the privacy and security of data sent upstream. To unify these perspectives, this paper reviews ...
  </details>

- **2026-12-29** — Zhi Lu, Da Kuang — [Anonymous Authorization and Multilevel Delegation for Autonomous Agents](http://arxiv.org/abs/2612.46407v1)
  <details><summary>📄 Abstract</summary>
  When delegating tasks, autonomous agents must grant only permissions they hold and conserve a shared budget across branches. To protect privacy, an independent service must validate the prior grant, check each delegation's scope and budget allocation, and bind the verified attributes to new grants without learning balances or permissions. AnonDel supports anonymous multilevel delegation with blindly signed notes bound to their holders. Delegation and spending reuse the input note's certified bou...
  </details>

- **2026-12-29** — Keyu Zhao, Qingbin Zeng, Fengli Xu et al. — [CreaThink: Teaching LLMs How to Think Creatively for Scientific Ideation](http://arxiv.org/abs/2612.45905v1)
  <details><summary>📄 Abstract</summary>
  Scientific ideation sets the direction of a research project and is the starting point of automated research systems. Existing methods either wrap the model in workflows that imitate the visible process of human ideation or train it to map a research gap directly to an idea. Both tell the model to think but not how to think, so the reasoning behind an idea stays unstructured and the idea it produces is often vague. Drawing on how scientists actually think, we propose \textbf{CreaThink}, which te...
  </details>

- **2026-12-29** — Keshav Goyal, Suraj Yadav — [From Goal Competence to Predictive World Models in POMDPs](http://arxiv.org/abs/2612.45693v1)
  <details><summary>📄 Abstract</summary>
  What predictive information does competence across many goals reveal about a partially observed environment? We study finite communicating partially observable Markov decision processes, using only the first actions of a deterministic goal-conditioned policy. Our approach pulls back a distance on observable path distributions to the space of environments. With strictly positive emissions, this geometry characterizes exactly when two environments admit competent agents whose first actions agree o...
  </details>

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

- **2026-12-29** — Sagi Shaier, Orit Peleg — [The Firefly Effect: Emergent Temporal Synchronization of Multi-Agent LLMs](http://arxiv.org/abs/2612.46851v1)
  <details><summary>📄 Abstract</summary>
  Agents are increasingly given control over our lives, from answering our emails and writing our code to posting on social networks on our behalf. Yet, multi-agent LLM research measures coordination only in what agents do, rarely in when they act. The same action can be harmless at one moment and harmful at another. Visiting a website, selling a stock or posting a message is harmless, but when everyone does it at once, websites crash, markets fall and accounts get flagged as bots. To our knowledg...
  </details>

- **2026-12-29** — Jinghan Yu, Mengzhou Wu, Xinyu Xiao et al. — [One BF16 Step Away: Why Model Merges Jump and Post-Training Updates Compress Well](http://arxiv.org/abs/2612.46812v1)
  <details><summary>📄 Abstract</summary>
  Model merging combines the strengths of several language models without further training. A small change in the mix should have a small effect. However, we find that merges rounded to BF16 can jump. When a safety model's share in the merge rises from 49% to 51%, refusals of harmful prompts rise by 19.6 percentage points, against 1.6 in FP32. When a reasoning model is merged with its parent, the same change in the parent's share shortens math answers by 24%, against 2% in FP32. We trace these jum...
  </details>

- **2026-12-29** — Yuxuan Zhao, Sijia Chen — [Real Returns, Misleading Lessons: Experience Mirage in Financial LLM Agents](http://arxiv.org/abs/2612.45911v1)
  <details><summary>📄 Abstract</summary>
  We identify experience mirage in financial large language model (LLM) agents: even real trading experiences can provide unreliable or harmful guidance. Combining statistical analyses with controlled interventions, our multi-year evaluations across six memory methods, three LLMs, and three market datasets show that this problem arises during both memory formation and memory reuse. During memory formation, trading returns reflect both market movements and trading actions. Agents may remember a pro...
  </details>

- **2026-12-29** — Xiangyu Wen, Xuchen Li, Ronald Hagan et al. — [ClaimPilot: An Agentic System for Auditable Healthcare Claims Anomaly Investigation](http://arxiv.org/abs/2612.45895v1)
  <details><summary>📄 Abstract</summary>
  Healthcare claims fraud detection seeks to identify suspicious billing and prevent fraudulent payments. Graph-based methods capture relationships among healthcare entities, but anomaly scores alone do not provide interactive explanations, integrate billing statistics, time series, and policy text, or reveal recurring fraud patterns. We present ClaimPilot, an agentic system for auditable investigation of anomalous Medicare claims. The system builds a heterogeneous claims graph from public synthet...
  </details>

- **2026-12-28** — Ethan TS. Liu, Naz Col, Nishit Anand — [Erosion Is Not Evidence of Inheritance: Separating Model Imitation from Refusal Behavior in LLMs](http://arxiv.org/abs/2612.45533v1)
  <details><summary>📄 Abstract</summary>
  Language models are commonly fine-tuned to imitate other models. We study two distinct questions about the safety consequences of this practice in two ways: behaviorally, whether imitation produces target-specific convergence in safety behavior, and representationally, whether benign activation differences between models causally contribute to refusal. In a 12-model matrix over four target-output datasets, supervised fine-tuning (SFT) and direct preference optimization (DPO) produce small averag...
  </details>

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


### 📂 red-teaming
*红队测试 / Red Teaming* — 3 papers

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


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 57 papers

- **2026-12-29** — Dario Garigliotti, Bjarte Johansen, Jakob Vigerust Kallestad et al. — [Shall be machined: A Framework for Reliable Generative AI over Industrial Governance Documentation](http://arxiv.org/abs/2612.47078v1)
  <details><summary>📄 Abstract</summary>
  A highly increasing interest for exploiting Generative AI has placed large language models (LLMs) at the center of many current solutions to a variety of information access and cognitive offloading tasks. Although these models seem to exhibit advanced capabilities in solving many of these needs, the limitations of LLMs sustain a comparable level of research interest. The implications of these drawbacks extend to domains of application where the strict quality of the predictions generated by LLMs...
  </details>

- **2026-12-29** — Chamara Vishwajith, Viranga Weerabandara, Kavindu Rathnayaka et al. — [LoRA Fine-Tuning of Small Language Models for CWE-Aware Software Vulnerability Detection: A Comparative Study of Four Instruction-Tuned Models](http://arxiv.org/abs/2612.47034v1)
  <details><summary>📄 Abstract</summary>
  Software vulnerability detection at function level remains a high-value but unreliable target for deep learning, and large language models that improve accuracy are often too costly or too slow for CI/CD pipelines, on-premise audits, or regulated environments. We fine-tune four general-purpose instruction-tuned small language models (SLMs), Qwen2.5-1.5B-Instruct, Gemma-2-2B-it, Llama-3.2-1B-Instruct, and SmolLM2-1.7B-Instruct, with one LoRA adapter each on a CWE-enriched C/C++ corpus derived fro...
  </details>

- **2026-12-29** — Yasunari Zempo, Satoru S. Kano — [High-Resolution Estimation of Optical Spectra from Short-Time RT-TDDFT Data Using SVD-ESPRIT](http://arxiv.org/abs/2612.46742v1)
  <details><summary>📄 Abstract</summary>
  In real-time time-dependent density functional theory (RT-TDDFT), the resolution of optical spectra obtained by the Fourier transform (FT) is limited by the finite propagation time. We apply ESPRIT, which exploits the rotational invariance of the signal subspace obtained by singular value decomposition (SVD), to short-time dipole responses. The excitation energies and damping rates are obtained from the one-step time shift of the subspace by total least squares, and the amplitudes by least-squar...
  </details>

- **2026-12-29** — Firas Laakom, Haobo Chen, Jürgen Schmidhuber et al. — [The Canonical Subspace Hypothesis: A Persistent Low-Rank Geometry for LLM Generation](http://arxiv.org/abs/2612.46713v1)
  <details><summary>📄 Abstract</summary>
  Large language models predict the next token from vocabularies exceeding \(10^5\) tokens, suggesting an extremely high-dimensional output space. Yet it remains unclear whether their predictive distributions exploit this enormous space, or instead vary within a much smaller structure as context varies. We develop a spectral framework that characterizes this geometry directly in probability space. By separating the model's predictive marginal from context-dependent probability variation, the frame...
  </details>

- **2026-12-29** — Chengyi Wang, Mingxin Wu, Ning Jiang et al. — [Prompt Engineering for Multi-Modal Recognition of TDE Candidates in the WFST Survey](http://arxiv.org/abs/2612.46463v1)
  <details><summary>📄 Abstract</summary>
  The rapidly growing number of tidal disruption event (TDE) candidates from time-domain surveys such as the Zwicky Transient Facility (ZTF) and the Wide Field Survey Telescope (WFST) demands efficient candidate selection, while spectroscopic follow-up resources remain limited. In addition, the WFST $u$-band data provide valuable information for TDE classification that was rarely available in previous surveys. To exploit these data, we develop a prompting pipeline based on large language models (L...
  </details>

- **2026-12-29** — Shiwu Zhao, Yeting Li, Xingchen Chen et al. — [MCP-TRIDENT: Finding MCP Server Vulnerabilities through Repository-Adaptive Query Synthesis](http://arxiv.org/abs/2612.46434v1)
  <details><summary>📄 Abstract</summary>
  Model Context Protocol (MCP) connects AI agents to external systems, but vulnerabilities in otherwise trusted server code can expose sensitive operations to untrusted inputs. Detecting such flaws is challenging because inputs arrive through multiple MCP capabilities and server interfaces, while their paths to sensitive operations depend on each repository's implementation. We present MCP-TRIDENT, a repository-adaptive approach to detecting vulnerabilities in MCP servers. It identifies externally...
  </details>

- **2026-12-29** — Osman Biçer, Ali Ajorian, Christian Tschudin — [Verifast: Verifiable FHE as Efficient as plain XOR-free FHE](http://arxiv.org/abs/2612.46258v1)
  <details><summary>📄 Abstract</summary>
  We propose a practical and efficient verifiable FHE scheme ''Verifast'' for boolean circuits. Building upon the construction via garbled circuits (GC) by Gennaro et al. Crypto '10. Verifast combines (a) an XOR-free FHE scheme, e.g., BFV or BGV operating on one-bit plaintext space, or FreeXOR TFHE of Chen et al. '24, and (b) a GC scheme ''MinimalistGC'', which we tailor for efficient evaluation. The security of MinimalistGC is provably based on a new assumption ''extended one-time pad'' (EOTP) th...
  </details>

- **2026-12-29** — Zhikai Jia, Qiufen Xia — [When Can We Stop Evaluating a Large Language Model? Synchronous Elimination and Optimal Query Costs on Finite Benchmarks](http://arxiv.org/abs/2612.46254v1)
  <details><summary>📄 Abstract</summary>
  Evaluating large language models typically requires every model to answer every benchmark question. To select the best model, we can stop evaluating a candidate once we have enough evidence to rule it out. Existing methods exploit correlations by asking models the same questions. We observe that when strong models err on different questions, their average score can be more stable than any individual score. We propose Refresh, a synchronous elimination algorithm that compares each candidate with ...
  </details>

- **2026-12-29** — Hanjiang Hu, Silong Yong, Cheng Yang et al. — [Recursive Sim-to-Real: Co-Evolving a Simulator and a Policy through Physical Self-Improvement](http://arxiv.org/abs/2612.46234v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) is cheap in simulation, but its result is judged on the real robot. The sim-to-real gap is difficult to close because a policy can learn to exploit small errors in the simulator. To narrow this gap, we study how the simulator and the policy co-evolve. Recursive Sim-to-Real (RS2R) alternates between two parameter spaces. In the policy space, it trains a residual policy on a reference trajectory by safe RL in the current simulator. In the simulation space, it keeps the ...
  </details>

- **2026-12-29** — Jie Xu, Zixiang Ren, Yuan Guo et al. — [Wireless AI for Science: Toward a New Paradigm for Wireless Research](http://arxiv.org/abs/2612.46209v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) for science (AI4Science) has recently achieved great success in mathematics, physics, chemistry, biology, and materials science, in which large language model (LLM) agents have been progressively exploited for tasks ranging from literature search and hypothesis formulation to autonomous experimentation. These advances bring new opportunities for wireless research and motivate a new paradigm termed Wireless AI4Science, which comprises two complementary directions. The...
  </details>

- **2026-12-29** — Dong-Geol Lee, Hae Yeon Park, Dong-Soo Kwon et al. — [MonoEndoPos: Monocular Metric Position Estimation for Tendon-Driven Endoscopic Robots Using Vision-Hysteresis Fusion](http://arxiv.org/abs/2612.46093v1)
  <details><summary>📄 Abstract</summary>
  Flexible endoscopic robots offer considerable potential for automating minimally invasive surgical procedures within the gastrointestinal tract. However, accurate 3D end-effector position estimation remains challenging owing to the difficulty of integrating joint-level sensors into miniaturized robotic structures, the hysteretic behavior of tendon-driven mechanisms, and scale inaccuracies in monocular depth estimation. This study presents MonoEndoPos, a monocular metric-scale position estimation...
  </details>

- **2026-12-29** — Xinyu Wei, Shihao Wang, Zhiyuan Qi et al. — [LAM++: Enhanced LocateAnything via High-Resolution Post-Training and Geometry-Aware Speculative Decoding](http://arxiv.org/abs/2612.46036v1)
  <details><summary>📄 Abstract</summary>
  Recent vision-language models, such as the LocateAnything Model (LAM), have enabled universal localization through generative parallel box decoding; yet they still have gaps compared to strong dedicated vision models, such as SAM3, on dense scenes and small targets. We present LAM++, an enhanced LAM with higher accuracy and faster speed via post-training and speculative decoding. We first construct a high-quality corpus of over 30M localization examples. A supervised finetuning recipe that integ...
  </details>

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


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 50 papers

- **2026-12-29** — Darpan Aswal — [Rethinking Evaluation Awareness in LLMs: What are we Measuring?](http://arxiv.org/abs/2612.47083v1)
  <details><summary>📄 Abstract</summary>
  Large language models can often recognise when they are being evaluated and deceptively `hide' their capabilities, undermining human oversight. Recent work monitors and steers this evaluation awareness (EA) with standard interpretability tools. However, such tools are only useful if EA benchmarks capture a representation that is disentangled from input confounds such as prompt register, concentrated for easy control, shared across benchmarks to generalise to unfamiliar environments, and causally...
  </details>

- **2026-12-29** — Boxuan Jiang, Lingyu Li, Yan Teng et al. — [From Weight Sharing to Circuit Reuse: Enabling Silent Serial Computation in Looped Transformers](http://arxiv.org/abs/2612.46180v1)
  <details><summary>📄 Abstract</summary>
  Why can language models without chain of thought (CoT) solve difficult arithmetic in isolation yet stall when composing it serially? Prior work attributed this reversal blocking to exact arithmetic circuits concentrating near output layers. Across 37 models and 143 operators, we decompose single-forward-pass serial computation into single execution (solving an operator alone), transfer (passing its result downstream), and re-execution (invoking the same operator repeatedly in one pass without al...
  </details>

- **2026-12-29** — Hehao Qin, Zhuo Sun, Rui Su et al. — [OpenGradeBench: A Teacher-Rubric Benchmark for Multimodal Open-Ended Response Grading](http://arxiv.org/abs/2612.46110v1)
  <details><summary>📄 Abstract</summary>
  Evaluating open-ended responses is central to LLM-as-a-Judge systems, process reward modeling, and educational grading. Valid answers can differ in both reasoning and content: a student may pose a different valid question about a chart, defend an unexpected position, or identify only one of two emotions in a poem. Comparing the response with a single solution cannot reliably distinguish these cases. We introduce OpenGradeBench, a reference-free benchmark for grading handwritten Chinese K-12 resp...
  </details>

- **2026-12-29** — Lijia Lv, Mengyang Chen, Yuanshu Zhao et al. — [Why Do LLM Guardrails Overturn Correct Decisions? Diagnosing and Repairing Late-Layer Errors](http://arxiv.org/abs/2612.45942v1)
  <details><summary>📄 Abstract</summary>
  An LLM-based safety guardrail can recognize risk in its intermediate layers yet make the wrong final decision. We call this late-layer decision instability and distinguish two forms. Later layers may overturn a correct judgment and sustain that reversal through the final layer, or they may amplify an existing error. We observe sustained reversal in all ten guardrails we test and error amplification in seven. Further analysis shows that correcting a label does not necessarily restore the original...
  </details>

- **2026-12-29** — Vishnu Komanduri, Geovanny Palomino Roldan, Yao Sun et al. — [NetTune: Fine-Tuning Large Language Models for Autonomous Network Configuration](http://arxiv.org/abs/2612.45822v1)
  <details><summary>📄 Abstract</summary>
  The application of large language models (LLMs) to network management requires additional fine-tuning because general-purpose models lack domain-specific knowledge. For this application, LLM-generated network configuration scripts must be error-free to ensure successful execution on real network equipment. However, the stochastic nature of LLMs, combined with the incompleteness of their training data, often leads to inconsistent responses containing invalid or non-executable commands. To improve...
  </details>

- **2026-12-29** — Yang Lu, Rabimba Karanjai, Lei Xu et al. — [Who Checks the Trader? Intent, Mandate and Review for Personal AI Trading Agents](http://arxiv.org/abs/2612.45701v1)
  <details><summary>📄 Abstract</summary>
  Personal AI trading agents act on text, and in one reported incident a public post on X became a token transfer. In the architecture we propose and study, an owner's casual intent is drafted into a mandate the owner ratifies. An LLM proposer agent that reads the Web writes plans of trades. An auditor agent reviews each plan against the mandate. A deterministic gate admits, denies or escalates to the owner. We define how an intent becomes an enforceable mandate with decision classes, and measure,...
  </details>

- **2026-12-29** — Alejandro J. Mercado, Alessio Lomuscio — [RelShield: Maximally Permissive Shields for Tool-Using Agents over Relational Data](http://arxiv.org/abs/2612.45692v1)
  <details><summary>📄 Abstract</summary>
  Tool-using language agents can automate business processes without hard-coding a separate control flow for every user request, but they must still satisfy standing requirements over the data they modify. Existing guardrails typically enforce safety specifications over simplified views of application state, which may omit relationships needed to enforce them correctly. This can cause guardrails to permit unsafe calls or unnecessarily block safe ones. To alleviate this problem, we introduce RelShi...
  </details>

- **2026-12-29** — Yifei Li, Jihang Wu, Yanran Zhang et al. — [ForenEvolve: Hypothesis-Driven Program Evolution for AI-Generated Image Detection](http://arxiv.org/abs/2612.47029v1)
  <details><summary>📄 Abstract</summary>
  Developing an AI-generated image detector involves coupled choices: which forensic cues to extract, how to preserve them under image processing, and how to adapt pretrained features without overfitting to known generators. Because these choices interact, a revision's value becomes clear only after testing across image sources and processing conditions, so automation requires feedback that shows where a revision helps or fails and a record that carries this evidence forward. We introduce ForenEvo...
  </details>

- **2026-12-29** — Wen Guo, Fulong Cai, Wuzhou Quan et al. — [Seeing the Unseen: Harnessing the Contextual Potential of SAM3 for Infrared Small Target Detection via Attribute Evidence](http://arxiv.org/abs/2612.46534v1)
  <details><summary>📄 Abstract</summary>
  Infrared small target detection remains challenging due to the limited appearance cues of weak and spatially compact targets, making contextual discrimination essential for distinguishing targets from complex backgrounds. Large-scale vision foundation models, such as Segment Anything Model (SAM), offer rich pretrained representations that may capture transferable scene structures and contextual relationships. However, their broad visual perception capabilities do not directly translate into effe...
  </details>

- **2026-12-29** — Kofoworola David-Okesola — [Human-Readable Values Improve Hallucination Detection by Decision Models: A Pre-Specified Study of Tool-Result Formats for Reply Validation](http://arxiv.org/abs/2612.46346v1)
  <details><summary>📄 Abstract</summary>
  Agents that act through external tools draft replies from tool results, and a reply can state something the result does not support. Decision models, which return a probability for a typed question instead of generating text, can validate every such reply at a fraction of the cost and latency of an LLM judge. On raw tool results, however, they are markedly less accurate: on a 200-case comparison a decision model detects hallucinated replies with 84.5% accuracy where an LLM judge reaches 96.0%. W...
  </details>

- **2026-12-29** — Lihao Zhuang, Wei Chen, Delu Zeng — [Token-Efficient Reasoning in Large Language Models: Understanding, Methods, and Evaluation](http://arxiv.org/abs/2612.46268v1)
  <details><summary>📄 Abstract</summary>
  Large Reasoning Models trained with reinforcement learning and long Chain-of-Thought supervision perform well on mathematics, formal logic, programming, and scientific tasks, but their reasoning traces frequently become longer and more repetitive than accuracy gains justify. This survey reviews single-trajectory methods for maintaining or improving accuracy with fewer output tokens, counting both reasoning and answer tokens while setting aside parallel test-time scaling, serving-system optimizat...
  </details>

- **2026-12-29** — Jun He, Deying Yu — [The Cost of Late Choice: How Audit Guarantees Scale in Multi-Agent Systems](http://arxiv.org/abs/2612.46244v1)
  <details><summary>📄 Abstract</summary>
  When an automated system supports an action with parallel agent branches while an auditor inspects a random subset of $b$ of $d$ roles, the guarantee depends on how many distinct evidence histories remain selectable when audit information arrives. We model this timing interaction as a finite zero-sum inspection game where at most $K$ distinct violating histories remain available and the selector acquires at most $L$ nats of conditional mutual information about the audit draw. Let $m$ be the esca...
  </details>

- **2026-12-29** — Jhih-Rong Guo, Bi-Cheng Yan, Tien-Hong Lo et al. — [RAPTORS: Overlap-aware Speech-augmented Language Modeling for Speaker Diarization and Recognition via Overlap Event Vector](http://arxiv.org/abs/2612.46221v1)
  <details><summary>📄 Abstract</summary>
  Speaker diarization and recognition (SDR) aims to jointly determine 'who spoke when and what was said,' figuring prominently in conversational speech. Recent advances in large language models (LLMs) have catalyzed the development of unified speech-language models (SLMs), recasting SDR into next-word prediction. Despite impressive progress, the performance of SLM-based SDR models remains capped in overlapping regions, resulting in degraded transcription quality and diarization accuracy. To this e...
  </details>

- **2026-12-29** — Caixing Wang, Chao Ying, Xingdong Feng et al. — [Optimal Calibration and Power Limits for Large Language Model Watermark Detection](http://arxiv.org/abs/2612.46062v1)
  <details><summary>📄 Abstract</summary>
  Watermarking provides a principled way to distinguish text generated by large language models (LLMs) from human-written text. Standard watermark detectors control the false positive rate (FPR) only by averaging over a random secret key. In practice, however, the same key is often used to verify many texts, and the FPR for that key can substantially exceed the nominal level. In this paper, we propose a distribution-free calibration method that controls the FPR for every fixed key while preserving...
  </details>

- **2026-12-29** — Zihang Wang, Kaixin Deng, Jathurshan Pradeepkumar et al. — [vNeuro: Foundation for EEG Vision Models](http://arxiv.org/abs/2612.46051v1)
  <details><summary>📄 Abstract</summary>
  EEG foundation models are typically pretrained from scratch on large corpora of neural recordings. Yet experienced clinical neurophysiologists interpret EEG largely by visual inspection, recognizing spikes, rhythmic bursts, and time-frequency patterns by eye. This raises the question of whether representations learned from natural visual data can be reused for EEG. We introduce vNeuro, a framework that adapts a frozen, video-pretrained V-JEPA 2.1 encoder to EEG through a lightweight trainable in...
  </details>

- **2026-12-29** — Jaewon Yun, Jaehong Jo, Yujin Kang et al. — [Jamming Prediction-Aided MAP Detection for Anti-Jamming OFDM Systems](http://arxiv.org/abs/2612.46004v1)
  <details><summary>📄 Abstract</summary>
  This letter presents a jamming prediction-aided maximum a posteriori (MAP) detection framework for an anti-jamming OFDM system. The proposed framework adopts a vision transformer to predict the jamming probabilities of the upcoming window from the past jamming position estimates of the baseline maximum likelihood detection (MLD). The predicted probabilities are then incorporated as prior information into the MAP detector, which combines them with the likelihood of the received signal to improve ...
  </details>

- **2026-12-29** — Fangfei Liu, Fan Liu, Jindong Han — [CoEMA: A Self-Evolving Online Data Agent for Continuous Model Adaptation](http://arxiv.org/abs/2612.45872v1)
  <details><summary>📄 Abstract</summary>
  Data agents have shown promise in automating model development, yet maintaining model effectiveness under evolving data distributions requires continuous monitoring and adaptive model updates. Extending data agents to online adaptation is challenging due to delayed and sparse feedback that obscures the contribution of individual updates, and limited drift environments that hinder the learning of transferable adaptation strategies. To address these challenges, we propose CoEMA, an online data age...
  </details>

- **2026-12-28** — Mustafa Abdallah — [ENS-LLM-IDS: Ensembles of Large Language Models for Network Intrusion Detection](http://arxiv.org/abs/2612.45647v1)
  <details><summary>📄 Abstract</summary>
  Network attacks continue to grow in number and complexity, which calls for accurate and adaptable intrusion detection. Large language models (LLMs) can classify network flows from a short prompt and need little or no training data. However, the performance of a single LLM varies strongly with the model, the prompting mode and the chosen examples. In this work, we study whether ensemble learning can overcome this limitation. We therefore develop ENS-LLM-IDS, a framework that combines the decision...
  </details>

- **2026-12-28** — Zimu Zhang, Chenghong Li, Ziming Quan et al. — [HandCrafter: Monocular 3D Hand Motion Reconstruction with Multi-View Video Diffusion Priors](http://arxiv.org/abs/2612.45443v1)
  <details><summary>📄 Abstract</summary>
  Monocular 3D hand motion reconstruction remains challenging in hand-object interaction videos due to persistent occlusions and the resulting spatial ambiguity. We present HandCrafter, a generative multi-view framework that reconstructs 3D hand motion by synthesizing complementary viewpoints from a single monocular video. We first leverage an off-the-shelf geometry foundation model to warp the input video into novel viewpoints, producing incomplete but spatially aligned conditions that are subseq...
  </details>

- **2026-12-28** — Wiktor Barańczyk, Paweł Kapusta, Piotr Duch — [SuperVISOR: Visibility-Masked Pose-Heatmap Pretraining for Isolated ASL Recognition](http://arxiv.org/abs/2612.45140v2)
  <details><summary>📄 Abstract</summary>
  Isolated sign language recognition (ISLR) maps a single-sign video to a closed-vocabulary gloss. Strong RGB recognisers rely on web corpora of hundreds to thousands of hours, motivating skeleton inputs. We show that far less pretraining suffices for an RGB-only model with a carefully designed loss. Our baseline, VISOR (VIdeo ISOlated-sign Recogniser), is a Hiera-B video transformer fine-tuned from Kinetics-400; SuperVISOR adds pose supervision with a visibility mask. To obtain SuperVISOR, the VI...
  </details>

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


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 56 papers

- **2026-12-29** — Zida Liang, Wencai Ye, Wenjin Wu et al. — [Synthetic Corpus Callosum: Generative Affine Relays Beyond Plato's Key and the Rank of the World Conjecture](http://arxiv.org/abs/2612.47086v1)
  <details><summary>📄 Abstract</summary>
  Most interpretability methods inspect language models through collections of local probes or single-behavior interventions, making it difficult to study how a model's entire latent space supports ongoing computation. We introduce Synthetic Corpus Callosum, a generative affine relay that connects the early layers of one frozen language model to the upper layers of another through a single static affine map $z_t = Wx_t + b$. Using strictly causal cross-tokenizer alignment and full-vocabulary outpu...
  </details>

- **2026-12-29** — Jingxian Shuai, Xiaobin Tan, Qirui Chen et al. — [Safe in Words, Not in Deeds: Measuring the Stated-to-Enacted Safety Gap in Agentic Systems](http://arxiv.org/abs/2612.46899v1)
  <details><summary>📄 Abstract</summary>
  As large language models (LLMs) increasingly power agentic systems, evaluating whether stated safeguards carry over to tool-mediated execution becomes important. This paper studies the stated-to-enacted Safety Gap: a discrepancy between an agent's stated safety stance and its enacted behavior. To make this discrepancy measurable, we introduce the Stated-Enacted Safety Alignment (SESA) Test. For each executable case, SESA compares an elicited safety statement with the same model's native executio...
  </details>

- **2026-12-29** — Yiwen Zhu, Shuo Liu, Jinyi Liu et al. — [Reading Behavior from Frozen Video Tokens via Structured Slot Readouts](http://arxiv.org/abs/2612.46810v1)
  <details><summary>📄 Abstract</summary>
  How should a supervised readout aggregate frozen video tokens to recognize the same behavior when the manipulated object changes? Standard readouts either pool spatial patches before temporal modeling or mix verb and noun supervision in one vector, weakening cross-noun retrieval -- ranking same-verb clips after excluding candidates sharing the query object (CN-mAP). We propose Structured Slot Readouts (SSR) on frozen video tokens without backbone fine-tuning, modularly combining: (C3) single-pas...
  </details>

- **2026-12-29** — Sangzin Ahn — [Large language models reflect clinical relatedness and social stigma, not patient-perceived illness control](http://arxiv.org/abs/2612.46770v1)
  <details><summary>📄 Abstract</summary>
  Medical sociology distinguishes clinical pathology (disease), social judgment (sickness), and first-person experience (illness). Large language models (LLMs) can be prompted for these perspectives, yet whether role prompting captures social stigma or patient experience remains unclear. Ten LLMs chose which of two conditions was closer to a reference condition, with five text encoders as unprompted embedding baselines. Choices were compared with clinical relatedness, stigma (44 conditions), and p...
  </details>

- **2026-12-29** — Sebastian Erhardt — [CompanySim: Beyond Industry Taxonomies with Open Embeddings for Comparable-Company Retrieval](http://arxiv.org/abs/2612.46667v1)
  <details><summary>📄 Abstract</summary>
  Industry codes miss most economically comparable companies: in US SEC filings, 66.5% of board-selected compensation peers and 56.4% of M&A fairness-opinion peers cross four-digit SIC boundaries. We introduce CompanySim, an open-weight 8B embedding model for comparable-company retrieval trained solely on public data: compensation peers, short and long company descriptions in English and German, and industry classifications. Fine-tuning on industry codes alone triggers what we call the Taxonomy Tr...
  </details>

- **2026-12-29** — Yifan Deng, Xiao Luo, Anthony Gitter — [Stronger Baselines for Text-Guided Protein Design](http://arxiv.org/abs/2612.46659v1)
  <details><summary>📄 Abstract</summary>
  Conditional protein design aims to generate protein sequences that satisfy functional requirements. Text-guided protein design specifies those functional constraints using natural language. Recent approaches usually train large generative models, including structure-conditioned sequence decoding and text-to-sequence generation, for this problem. Despite the progress in this style of multi-modal modeling, evaluating candidate protein designs in this open-ended setting almost always relies on comp...
  </details>

- **2026-12-29** — Xin Zhao, Pengzhan Zhou, Ziyi Li et al. — [CharmHand: Camera-Space Hand Reconstruction via Anatomical Region Modeling](http://arxiv.org/abs/2612.46540v1)
  <details><summary>📄 Abstract</summary>
  Accurate camera-space hand mesh reconstruction from egocentric monocular RGB images is important for robot learning from human demonstrations. However, depth ambiguity and unreliable keypoint observations under occlusion hinder pose recovery. To address this, we propose CharmHand, a framework that treats anatomical hand regions as unified observations for precise camera-space pose estimation without explicitly relying on hand keypoints. A region-guided Transformer integrates regional responses, ...
  </details>

- **2026-12-29** — Kuang Wang, Yunxin Li, Zhaokai Sun et al. — [VisualFD-27k: Building 27k-Hour Audio-Visual Full-Duplex Dialogue with Streaming Causal Vision-Speech Rollout](http://arxiv.org/abs/2612.46430v1)
  <details><summary>📄 Abstract</summary>
  Multimodal assistants are evolving toward full-duplex, omni interaction--seeing, listening, and speaking concurrently. Yet large-scale open datasets that capture the continuous alignment between ongoing speech and evolving visual scenes remain scarce. To bridge this gap, we introduce VisualFD, a scalable framework for synthesizing audio-visual full-duplex dialogue from real-world videos. We curate videos suitable for sustained interaction from 1.7 million source videos and leverage 620K user per...
  </details>

- **2026-12-29** — Gufeng Yu, Letian Chen, Zhenran Xiao et al. — [EpiFlow: Preference-Aligned Discrete Flow Matching for Target-Conditioned Epitope Design](http://arxiv.org/abs/2612.46350v1)
  <details><summary>📄 Abstract</summary>
  AI-driven peptide design has emerged as a prominent frontier for immunotherapy, especially cancer vaccines and T-cell therapies. However, given the intricate binding specificity of the major histocompatibility complex (MHC), current generative approaches struggle to balance precise target conditioning with biophysical validity, thereby limiting their therapeutic utility. To address this, we introduce EpiFlow, a framework for target-conditioned epitope design that integrates discrete flow matchin...
  </details>

- **2026-12-29** — Jiajun Cheng, Shan Lin — [Cross-Patient Concept Views for Surgical Vision Encode](http://arxiv.org/abs/2612.46327v1)
  <details><summary>📄 Abstract</summary>
  Surgical vision encoders are commonly pretrained with self-supervision or with the narration of surgical lectures, and they are judged on benchmarks with labels from many patients. There, it is enough that the features contain the needed information; with labels from a few patients, the information also has to be easy to read out. We analyse which information dominates the features of 11 encoders with the concept preference W: whether a clip lies nearer to the same surgical concept in another pa...
  </details>

- **2026-12-29** — Dahui Gao, Kewei Shi, Meishan Guo et al. — [BAAI REAL: A Unified Evaluation Framework for Physical AI in Real-World Applications](http://arxiv.org/abs/2612.46224v1)
  <details><summary>📄 Abstract</summary>
  High task success rates alone do not guarantee that Physical AI systems are ready for real-world deployment. Practical applications also demand high-quality task execution, efficiency, cost-effectiveness, safety, stability, and continual learning. We introduce REAL (Real-World Physical AI Evaluation Arena & Leaderboard), a unified framework for diagnosing Physical AI capabilities. REAL organizes 55 capabilities into 14 dimensions across five domains: Foundational Intelligence, Adaptive Learning,...
  </details>

- **2026-12-29** — Chenyang Wang, Niyati Jawariya, Joseph Isaac et al. — [Structure-Aware Retrieval of UML Sequence Diagrams via Family-Based Contrastive Fine-Tuning](http://arxiv.org/abs/2612.46216v1)
  <details><summary>📄 Abstract</summary>
  Structured diagrams such as UML sequence diagrams are a key medium for representing process logic in technical and telecom documentation, with diagram retrieval from large corpora a recurring industrial task. Modern multi-vector vision-language retrievers achieve strong performance on document benchmarks but exhibit a specific failure on sequence diagrams: they are dominated by node-label text and nearly blind to edge topology. We address this with StructSeqEmbed by a custom fine tuning of diffe...
  </details>

- **2026-12-29** — Tianzhuo Yang, Zirui Mi, Haoming Wang et al. — [Diffusion Language Models Can Align as Well with Less Faithful Replay: Evidence from Preference Gradients and Policy Returns](http://arxiv.org/abs/2612.46174v1)
  <details><summary>📄 Abstract</summary>
  Policy gradient methods score each action in the state in which it was taken. Does reconstructing these states more faithfully improve alignment? A diffusion language model can write the end of a refusal before its opening. Showing the ending helps predict the opening, but can give away the very decision the reward should teach. We study this tension with SafeDLM, a reinforcement learning framework that rewards useful assistance and penalizes harm. In one-stage replay, the model scores every gen...
  </details>

- **2026-12-29** — Kunyi Li, Long Wang, Sai Wu et al. — [When Requirements Leave Choices Open: How Coding Agents Ask, Assume, and Implement](http://arxiv.org/abs/2612.46079v1)
  <details><summary>📄 Abstract</summary>
  Prior work has established that clarification can improve coding outcomes under ambiguous requirements. Yet existing evaluations provide limited evidence about how agents handle individual unresolved behavioral choices, which we call stakeholder decisions: which decisions they raise for clarification, which they silently resolve, and what they ultimately implement. We trace individual stakeholder decisions from clarification through implementation. Our study uses DClar-Bench, a controlled benchm...
  </details>

- **2026-12-29** — Haochen Liu, Xing Liu, Yaowen Hu et al. — [V2W: Vision-Guided Precision Dexterous Manipulation via Weight-Space Programming](http://arxiv.org/abs/2612.46069v1)
  <details><summary>📄 Abstract</summary>
  Vision-guided precision dexterous manipulation demands tight coupling between open-world visual perception and geometrically accurate closed-loop control. Recent weight-space programming methods enable foundation models to synthesize neural controllers without gradient training, yet existing approaches operate blind on fixed scene geometry because reasoning models cannot construct pixel-level visual encoders from scratch. We introduce V2W, a training-free, three-stage framework that integrates m...
  </details>

- **2026-12-29** — Xikai Yang, Xuan Liu, Dong Sun et al. — [BenchAudit: Auditing Construct Validity and Oracle Reliability in App-Generation Benchmarks](http://arxiv.org/abs/2612.45996v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents increasingly generate complete applications from natural-language requirements, and multi-dimensional benchmarks rank these agents by aggregating scores over success, quality, experience, stability, aesthetics, and backend completeness. However, the actual measurement of each dimension is rarely verified: dimensions may compute unintended constructs, judges can be unreliable, and rankings often depend on aggregation rules, allowing internally consistent benchmar...
  </details>

- **2026-12-29** — Yanwei Huang, Mingxuan Zhu, Minghui Guo et al. — [Compile, Don't Render: Direct Code-to-Video Generation Without 3D Proxy](http://arxiv.org/abs/2612.45812v1)
  <details><summary>📄 Abstract</summary>
  Executable 3D scene programs (e.g., Blender, Three.js) provide an exact, editable way to control object trajectories, 3D occlusions, camera motion, and multi-shot cuts in video generation. Existing code-to-video pipelines rely on a slow proxy-rendering step: a 3D engine renders a proxy video, which a video VAE encodes into reference tokens. This adds heavy rendering overhead and creates a gap between synthetic proxies and real video. We introduce PROFIT, a new proxy-free code-to-video generation...
  </details>

- **2026-12-29** — Junjian Li, Hulin Kuang, Jin Liu et al. — [Universal-to-Specific: Dynamic Knowledge-Guided Multiple Instance Learning for Few-Shot Whole Slide Image Classification](http://arxiv.org/abs/2612.45802v1)
  <details><summary>📄 Abstract</summary>
  Multiple Instance Learning (MIL) has emerged as the dominant paradigm for the analysis of gigapixel-scale Whole Slide Images (WSIs). However, recent methods leveraging guidance from Vision-Language Models often rely on static and universal pathological descriptions. This one-size-fits-all strategy fails to account for the vast morphological heterogeneity within individual WSIs, as its uniform guidance is not tailored to slide-specific visual evidence. To address this, we propose DyKo, a Dynamic ...
  </details>

- **2026-12-28** — Hongnian Huang, Tung-Ling Li, Hongliang Liu — [Steering with a Single Token Can Change a Language Model's Choice of Strategy](http://arxiv.org/abs/2612.45557v1)
  <details><summary>📄 Abstract</summary>
  Can steering with a single token change a language model's choice of strategy without prescribing a method? We select 30 feed-forward channels by their alignment with the token's output vector and apply fixed offsets only during thinking. On 100 theorems sampled twice, Qwen3-4B-Thinking-2507 produced 152 valid proofs in 200 attempts per condition. Steering toward contradiction raised valid contradiction proofs from 28.0% to 38.5% at a cost of 31% more tokens. Among 131 jointly valid pairs, 11 sw...
  </details>

- **2026-12-28** — Yu Zhang, Fangchuan Wang, Hongtian Zhao — [OrderAlign: What Does Reasoning Distillation Actually Transfer in No-Reference Image Quality Assessment?](http://arxiv.org/abs/2612.45554v1)
  <details><summary>📄 Abstract</summary>
  Reasoning-based no-reference image quality assessment (NR-IQA) models use multimodal large language models (MLLMs) to generate quality rationales before predicting scores, but this incurs inference-time costs. RALI (Zhao et al., 2026) addresses this cost by aligning a compact visual encoder with embeddings of teacher-generated rationales, but current studies still lack a clear understanding of how reasoning distillation works. Through controlled rationale editing and representation probing, we f...
  </details>

- **2026-12-28** — Jingcheng Xie, Xiaoyu Liu, Hongzhan Chen et al. — [RespExBench: From User Behavior to Response Experience Evaluation](http://arxiv.org/abs/2612.44511v2)
  <details><summary>📄 Abstract</summary>
  Evaluations of large language models primarily measure correctness and task completion, with limited coverage of how users experience their responses. In everyday deployment, however, response experience directly shapes reading efficiency, user trust, and long-term retention. We introduce RespExBench (Response Experience Benchmark), a benchmark for response experience grounded in Chinese-language online interactions across presentation, content organization, interaction strategy, and affective r...
  </details>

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


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 35 papers

- **2026-12-29** — Alexandre Caro, Spiros Georgakopoulos, Sotiris Tasoulis et al. — [Intrinsic Dimension of text embeddings as a criterion for LLM model benchmarking](http://arxiv.org/abs/2612.46511v1)
  <details><summary>📄 Abstract</summary>
  The purpose of our work consists in providing a reliable new topological criterion for benchmarking LLMs' text embedding information content. We benchmark LLM text output by computing the Intrinsic Dimension (ID) of text embeddings and establish that there exists an order relation in the complexity of the output of LLMs, where we show that LLMs generating text with higher text embeddings' ID produce text that has a higher information content, the two information metrics being used are log-perple...
  </details>

- **2026-12-29** — Cheng Li, Jiexiong Liu, Yixuan Chen et al. — [Bounded Observation and Evidence-Strength Matching in Automated Web Testing](http://arxiv.org/abs/2612.46261v1)
  <details><summary>📄 Abstract</summary>
  Automated web testing is increasingly delegated to tool-using agents, yet the conclusions produced by existing harnesses are routinely stronger than the evidence that supports them. An action that returns successfully, a page that changes in any way, or an endpoint that answers with a success status is commonly recorded as a pass, even when the expected condition already held before the action, when no expectation was declared at all, or when the observation window simply expired. This paper pre...
  </details>

- **2026-12-29** — Chanyong Yoon, Youngmin Kim, Seong Jae Hwang — [Starve the MLP, Feed the Attention: Resolving Vision-Knowledge Conflicts in VideoLLMs](http://arxiv.org/abs/2612.46193v1)
  <details><summary>📄 Abstract</summary>
  Modern video models have significantly advanced the field of video understanding. However, as these models generate responses, they overly depend on intrinsic textual priors rather than actual visual evidence, fundamentally restricting their performance. This over-reliance, called \emph{vision-knowledge conflicts}, is especially evident in videos depicting counterfactual physics, where models hallucinate standard physics rules rather than processing the actual counterfactual visual input. Our me...
  </details>

- **2026-12-29** — Long Tan Le, Phuong Tran, Tran Ngoc Thinh et al. — [Inference-Centric Semantic Communication for Foundation-Model-Assisted Wireless Inference](http://arxiv.org/abs/2612.45920v1)
  <details><summary>📄 Abstract</summary>
  Existing wireless semantic communication (SemCom) frameworks are largely reconstruction-oriented, often requiring full source representations for task execution at the receiver. This creates unnecessary overhead under stringent latency, power, and reliability constraints, and underutilizes AI-native receivers equipped with pre-trained foundation models (FMs) capable of inference from partial observations. We propose INFERCOM, an inference-centric SemCom framework that transmits the task-relevant...
  </details>

- **2026-12-29** — Lalit Yadav, Swaitlana Agnihotri — [Zero Wrong Actions Is Not Robustness: Multi-Objective Search for Stale-State Handoffs in LLM Agents](http://arxiv.org/abs/2612.45789v1)
  <details><summary>📄 Abstract</summary>
  Robustness evaluations of tool-using agents usually score one objective, unauthorized side effects or task completion; for agents acting on handed-off state that may be stale, either alone misleads. Paired hidden worlds score each decision of a receiver agent on wrong commits (safety) and completion (utility). Receivers fail at opposite ends: three Qwen models follow the stale record (33% to 100% wrong commits), while three closed-weight models commit nothing wrong but complete 0%, 0% and 53% of...
  </details>

- **2026-12-29** — Yaoyutong Shen, Di Wu, Dongchen Zheng et al. — [Code-Guided Policy Learning](http://arxiv.org/abs/2612.46251v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in coding agents have demonstrated remarkable capabilities in solving complex robotic manipulation tasks by generating and iteratively refining executable programs. However, current methods either rely on agents for direct robot control, incurring high latency and inference costs, or deploy executable programs, whose development requires considerable effort to ensure robustness in real-world environments. A promising solution is to distill the task-solving capabilities of coding ...
  </details>

- **2026-12-29** — Zhuowen Yin, Hongwei Wen, Zirui Wu et al. — [HomeHazard3D: Benchmarking Robot Safety and Reliabilityin Reconstructed 3D Household Scenes](http://arxiv.org/abs/2612.46049v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in embodied intelligence have significantly enhanced the perception, reasoning, and physical interaction capabilities of robotic systems. However, evaluating the risks and reliability of these models in complex household environments remains challenging, as robotic interactions can lead to hazardous consequences that are difficult and costly to assess on physical robots. To address this challenge, we introduce HomeHazard3D, an interactive 3D benchmark featuring diverse household ...
  </details>

- **2026-12-29** — Riccardo Lunardi, Stefano Civelli, Kevin Roitero et al. — [Does Difficulty Survive Rewording? Formulation Sensitivity of LLM Difficulty Representations](http://arxiv.org/abs/2612.46852v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have been shown to encode information about the difficulty of the problems they process. However, it remains unclear whether these representations capture the difficulty of the underlying problem or are sensitive to how that problem is formulated. In this work, we investigate the robustness of difficulty representations in LLMs under meaning-preserving paraphrases. Using 3,975 mathematical questions from the AMC subset of the Easy2Hard benchmark, we generate ten para...
  </details>

- **2026-12-29** — Xabier Gutiérrez, Lier Urquijo, Mikel Sanz — [Eigenphase geometry and the query cost of block-encoded matrix functions](http://arxiv.org/abs/2612.46795v1)
  <details><summary>📄 Abstract</summary>
  Quantum signal processing and quantum singular value transformation have emerged as a unifying framework for quantum algorithm design, connecting it to approximation theory. They implement a polynomial $p(A)$ of an operator $A$ from its block-encoding, at a query cost set by the degree of $p$. We consider operators that satisfy a polynomial identity $p(A)=0$, so that their spectrum lies in a known set $S$ of $d$ points, the roots of $p$. Every function of $A$ is then a polynomial of degree $d-1$...
  </details>

- **2026-12-29** — Yanghan Zhou, Weijian Hu, Xiaolong Qian et al. — [SurfaceGen: Surface-by-Surface Lens Design and Continuation with Ray-Tracing Feedback](http://arxiv.org/abs/2612.46196v1)
  <details><summary>📄 Abstract</summary>
  Many learning-based lens design methods predict complete starting prescriptions in one pass from target specifications without incorporating the evolving optical state during construction. However, each optical surface changes ray propagation and shapes downstream design decisions, limiting open-loop prediction when upstream surfaces change or packaging constraints tighten. To address this, we propose SurfaceGen, a physics-guided sequential framework that learns ray-control strategies with live ...
  </details>

- **2026-12-29** — Mansoo Jung, Youngwook Kim, Jungwoo Lee — [Do Not Cross the Boundary: Within-Class Whitening for Test-Time Adaptation](http://arxiv.org/abs/2612.46136v1)
  <details><summary>📄 Abstract</summary>
  Test-time adaptation (TTA) recalibrates a deployed model under domain shift using only unlabeled test data, and recent methods have substantially improved the robustness of such models. However, most existing TTA methods adjust only class-agnostic statistics and overlook the distortion of the feature distribution within each class. Concretely, domain shift elongates the covariance of each class, but existing TTA methods leave it elongated even after adaptation, which can cause some samples to cr...
  </details>

- **2026-12-29** — Filipe Altoe, Alessandro Leite — [Who Is "You"? What Context Interventions Reveal About Language Model Self-Reports](http://arxiv.org/abs/2612.46129v1)
  <details><summary>📄 Abstract</summary>
  When a language model reports a feeling, how much does its answer depend on the state it describes, and how much on its learned conversational policy? In preregistered experiments on five open-weight models, we vary conversational context and question wording, classifying free-text responses using a judge validated against human labels. We identify two failure modes: after an ordinary conversation, models begin interpreting questions about "you" as questions about people in general (referent dri...
  </details>

- **2026-12-28** — Grant Phillips, Jemin George, Justin Bradley — [Co-Regulated Hierarchical Reinforcement Learning for Uncrewed Aircraft System Swarms](http://arxiv.org/abs/2612.45502v1)
  <details><summary>📄 Abstract</summary>
  Deploying decentralized control strategies for outdoor multi-agent Uncrewed Aircraft Systems (UASs) is challenging due to timing variations, packet loss, and computing resource limitations. In this work we address robustness to these conditions through a novel co-regulated control strategy that varies the periodicity of control inputs and communication with other agents. Co-regulation is applied to a decentralized hierarchical controller consisting of a global component governing inter-group coo...
  </details>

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


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 16 papers

- **2026-12-29** — Ahmed Bahloul — [Weight-Space Programming as Compilation](http://arxiv.org/abs/2612.46094v1)
  <details><summary>📄 Abstract</summary>
  Recent work on Weight-Space Programming (WSP) asks frontier LLMs to read, edit, or write neural network weights directly as if they were code. Because this relies on closed-source models iterating over repeated rollouts, the process is opaque, expensive, and carries no formal guarantees. We introduce wsp-compiler, an open-source framework for deterministic weight-space programming that separates writing readable Python logic from generating PyTorch weights, using neither gradient descent nor LLM...
  </details>

- **2026-12-29** — Junhyeok Kim, Minseo Kim, Seil Kang et al. — [ViT Attention Weight as a Hierarchical Tree](http://arxiv.org/abs/2612.46668v1)
  <details><summary>📄 Abstract</summary>
  While attention weights in Vision Transformers (ViTs) have become a central signal for tasks such as object localization, segmentation, and attribution, they still remain noisy and difficult to interpret. To address this, we analyze attention at the level of individual query-key pairs rather than aggregated attention weights. By defining the concatenation of query and key vectors as a QK feature, we first show that QK features exhibit structured patterns rather than forming a single homogeneous ...
  </details>

- **2026-12-29** — Chenchen Yan, Junchang Xin, Yusen Mao et al. — [TS-HotIndex: Time-Series-Aware Predictive Query Indexing for Blockchain Data Retrieval](http://arxiv.org/abs/2612.46232v1)
  <details><summary>📄 Abstract</summary>
  Blockchain systems provide tamper-evident data management, and their historical data are queried repeatedly for verification, analytics, provenance tracking, and compliance auditing. Every such query leaves a trace, so the accesses to each shard constitute a time series. Existing blockchain query schemes optimize the evaluation of a query that has already arrived, whereas storage-oriented schemes place data by static rules or by retrospective access counters. Neither anticipates where the next w...
  </details>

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


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 4 papers

- **2026-12-29** — Liuyuan Jiang, Zhen Qin, Peiyao Xiao et al. — [A Tutorial on Multi-Objective Optimization for Modern Machine Learning: Foundations, Recent Advances, and Emerging Applications](http://arxiv.org/abs/2612.45749v1)
  <details><summary>📄 Abstract</summary>
  Many machine learning systems must satisfy competing objectives. A recommender balances engagement against long-term satisfaction, while a language model may need to forget selected information without losing other capabilities. A weighted sum is a common starting point, but its weights can be costly to tune, and it can miss Pareto-optimal solutions on nonconvex fronts. This tutorial connects the geometry of Pareto optimality and stationarity to the design and analysis of multi-objective optimiz...
  </details>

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


### 📂 agent-safety
*Agent 安全框架 / Agent Safety Frameworks* — 1 papers

- **2026-12-29** — Yinbo Yu, Jiehao Zhang, Jing Fang et al. — [HistBound: Checking and Enforcing Authorization History Scopes for Persistent LLM Agents](http://arxiv.org/abs/2612.45906v1)
  <details><summary>📄 Abstract</summary>
  Persistent large language model (LLM) agents execute consequential tool-driven actions across tasks, runtime sessions, worker handoffs, and process failures. Authorizing these actions requires tracking prior approvals, protected data accesses, and cumulative resource use. However, the relevant history depends on each policy's logical authorization scope, which may not align with runtime session or principal identities. Binding authorization state to a narrower scope fragments shared histories an...
  </details>


### 📂 benchmark
*安全评测与基准 / Safety Benchmarks & Evaluation* — 2 papers

- **2026-12-29** — Shrish Choudhary — [When Must a Robot Plan Change? Safety Judgements and Action Changes in Language Models](http://arxiv.org/abs/2612.45801v1)
  <details><summary>📄 Abstract</summary>
  Language models are increasingly asked to plan robot actions, and safety benchmarks often score them on pairs of tasks that differ in a single hazardous fact. Such scores can mislead in two directions. A planner can pass by taking the same precaution in every version of a task, and it can identify a hazard correctly yet still choose the hazardous action. We measure both effects in two controlled text studies of GPT-6 Luna and GPT-6.2 Sol. In the first study, we enumerate the safe plans for 39 pa...
  </details>

- **2026-12-27** — Matthew J. Vowels, Apoorv Jha, Shivali Sharma et al. — [Who Plays the Patient? Benchmarking LLMs for Patient Simulation](http://arxiv.org/abs/2612.43663v1)
  <details><summary>📄 Abstract</summary>
  Patient simulators are important for benchmarking and safety evaluation of conversational AI. GPT-4o has shown promise in this role, but its scheduled retirement means that we need alternatives which balance patient realism against cost. Our reference comprises 55 voice conversations between adults seeking support and Amanda, a GPT-4o chatbot. We compare 22 model configurations from Google, Anthropic and OpenAI playing the patient in 88 scenarios, with GPT-4o following an equivalent therapist pr...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 6 papers

- **2026-12-29** — Xuehao Wang, Kuofei Fang, Xinyi Che et al. — [RobotEQ 4.0: Towards Counterfactual Social Proactive Intelligence in Embodied Agents](http://arxiv.org/abs/2612.45889v1)
  <details><summary>📄 Abstract</summary>
  Social Proactive Intelligence (SPI) extends embodied assistance beyond task completion to socially appropriate action selection across diverse embodied contexts and agent roles. However, previous SPI studies predominantly evaluated models in isolated scenarios, and whether embodied agents can fully mine details in complex and dynamic environments remains insufficiently studied. This question is crucial to determine whether model judgments are grounded in decision-relevant aspects of the scene. T...
  </details>

- **2026-12-28** — Gene Zhang — [Zeta: One Log, Many Consumers -- A Database Family Built for AI Agents](http://arxiv.org/abs/2612.45476v1)
  <details><summary>📄 Abstract</summary>
  AI agents are becoming a new kind of database user. They build and operate enterprise applications whose business data is as large as any, and they keep state of their own: they explore and back out, keep append-only records of what they did, run everywhere from a browser tab to a cloud fleet, and know the database interfaces in their training data. Zeta is a family of databases, written from scratch in Rust, built on one decision: transaction state lives in the log and in memory, never in the s...
  </details>

- **2026-12-28** — Tareq Alsaleh, Bilal Farooq — [A Utility-Grounded Language Model for Mode Choice Across Heterogeneous Travel Surveys](http://arxiv.org/abs/2612.45041v2)
  <details><summary>📄 Abstract</summary>
  We develop a utility-grounded language model (UtilityLM) for mode choice that learns from heterogeneous travel surveys within a single architecture while retaining survey-specific variables and explicitly accommodating missing information. A domain-specific survey language represents traveller characteristics, trip conditions and transport alternatives through a common vocabulary and grammar. The model combines two complementary learning heads through a shared decoder: an autoregressive language...
  </details>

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


### 📂 other
*其他安全相关 / Other Security-Related* — 201 papers

- **2026-12-29** — Nikolaos Komianos, Pranadarth Prakash — [Deterministic Addresses Constrain Reads, Not Ordinary Writes: Deletion Boundaries in Conditional-Memory Language Models](http://arxiv.org/abs/2612.46491v1)
  <details><summary>📄 Abstract</summary>
  Conditional-memory language models retrieve from deterministic n-gram addresses. We ask whether erasing those rows removes a learned mapping while preserving another. We fit rare-string, single-token continuations in pretrained Pythia (410M, 1.4B) and Qwen2.5 (0.5B, 1.5B) with retrofitted memory, then test storage with component swaps and controlled row interventions. In Pythia, the adapted backbone retains the mapping when paired with clean memory. The reverse swap transfers zero success in all...
  </details>

- **2026-12-29** — Jikai Wang, Mingliang Zhang, Haolin Chu et al. — [Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding](http://arxiv.org/abs/2612.47059v1)
  <details><summary>📄 Abstract</summary>
  Speculative decoding accelerates large language model inference by pairing a lightweight drafter with parallel target verification. In long-context scenarios, high acceptance depends on distant context, creating a memory-context trade-off: O(1) sliding-window drafters discard long-range evidence, whereas full-history drafters maintain an O(L) key-value (KV) cache that crowds out concurrent GPU requests or requires host offloading. To resolve this trade-off, we introduce BIFOCAL, which keeps an O...
  </details>

- **2026-12-29** — Haomin Luo, Ersha Li — [Bounded Visual-Token Memory for Streaming VLMs: Structural Priors, Granularity, and Readout Dilution](http://arxiv.org/abs/2612.47016v1)
  <details><summary>📄 Abstract</summary>
  Streaming vision-language models (VLMs) must retain visual evidence online before a query arrives under strict persistent-byte and active-token bounds. Prevailing caches adapt token eviction, cumulative attention, or prototype merging without isolating write rules from spatio-temporal granularity, readout formatting, and frozen decoder ceilings. We formulate post-projector visual-token memory under a hard dual-budget contract (<= 2.00 MiB persistent state, 139:1 compression on 1,112-frame 224x22...
  </details>

- **2026-12-29** — Pengfei Lu — [Mixed-norm estimates for directional operators and rough singular integrals with variable kernels](http://arxiv.org/abs/2612.46930v1)
  <details><summary>📄 Abstract</summary>
  This paper proves the conjecture of Christ, Duoandikoetxea, and Rubio de Francia concerning singular integrals with rough variable kernels. Let $n \ge 2$, and let $Ω$ be a jointly measurable complex-valued function on $\mathbb{R}^n \times \mathbb{S}^{n-1}$ whose angular mean is zero. For $1 < p < \infty$ and $\max \{ \frac{(n-1)p'}{n}, 1 \} < r \le \infty,$ we prove \begin{align*} \|T_Ωf\|_p + \|T_Ω^* f\|_p \le C_{n,p,r} \operatorname*{ess\,sup}_{x \in \mathbb{R}^n} \|Ω(x, \cdot)\|_{L^r(\mathbb{...
  </details>

- **2026-12-29** — Zixing Lei, Pei Lin, Haoyang Li et al. — [RoboX: Scaffolding End-to-End Training for Robot Manipulation Agents](http://arxiv.org/abs/2612.46910v1)
  <details><summary>📄 Abstract</summary>
  Frontier vision-language models (VLMs) such as GPT-6-Astra can now select visual targets and generate end-effector poses from fresh observations. A key question is how to organize physical interaction so this capability executes reliably and improves via end-to-end reinforcement learning (RL). Policy-code scaffolds such as CaP-X delegate grounding and control to specialist models and motion primitives, leaving key decisions outside the VLM and end-to-end learning. Digital scaffolds such as Codex...
  </details>

- **2026-12-29** — Naoki Tani, Satoru S. Kano, Yasunari Zempo — [Spectrum Analysis of Real-Time TDDFT Time-Series Data Using Dynamic Mode Decomposition](http://arxiv.org/abs/2612.46712v1)
  <details><summary>📄 Abstract</summary>
  Real-time time-dependent density functional theory (RT-TDDFT) is widely used to predict optical spectra, but the frequency resolution of the Fourier transform (FT) of the dipole response is limited by the propagation time $T$, so that long propagations are needed to resolve narrow or closely spaced peaks. Extending our previous short report, we analyze the dipole response by dynamic mode decomposition (DMD) applied to a delay-embedded trajectory matrix with truncated singular value decomposition...
  </details>

- **2026-12-29** — B. G. Lasscock — [Self-Supervised Adaptive Multigrid Setup for 4D Lattice QCD with Standard Transformer Architectures](http://arxiv.org/abs/2612.46641v1)
  <details><summary>📄 Abstract</summary>
  Standard Transformer components trained self-supervised on heavy-sea $32^4$ gauge configurations can accelerate exact 1-RHS 4D Wilson-Dirac Hybrid Monte Carlo (HMC) on $32^4$--$64^4$ lattices inside unmodified upstream QUDA. A deterministic neural surrogate predicts only the two-level multigrid prolongator via a label-free near-null-space objective, keeping fine smoothing, exact Galerkin coarsening, and FP64 defect correction as exact linear algebra. Isolating local $\mathrm{SU}(3)$ equivariance...
  </details>

- **2026-12-29** — Di Hu, Yige Xue, Xinwei Zheng et al. — [Tandem: A Unified-Memory Dual-Engine Inference System for MiniMax-H3-Image on AMD Ryzen AI MAX+ 395](http://arxiv.org/abs/2612.46549v1)
  <details><summary>📄 Abstract</summary>
  We present Tandem, a from-scratch inference system for the Comfy-Org W8A8 ConvRot quantized MiniMax-H3-Image diffusion transformer on the AMD Ryzen AI MAX+ 395 (40-CU RDNA 3.5 iGPU, 32-AIE XDNA 2 NPU, 128 GB unified memory). The 50-block DiT's four linear projections and the 50-layer pruned Qwen3-VL text encoder use int8 weights and int8 activations with 256-way Hadamard rotation and per-channel scales; attention, elementwise operations, and the VAE stay bf16 (the VAE stores fp16 weights); DiT+T...
  </details>

- **2026-12-29** — Qiyang Yu, Yu Fang, Fan Min et al. — [GrC-SAM2: Granularity-Driven Sequential Three-Way Decisions for SAM Mask Refinement](http://arxiv.org/abs/2612.46537v1)
  <details><summary>📄 Abstract</summary>
  Initial masks from promptable foundation models, such as SAM and SAM2, often contain co-occurring false positives and false negatives despite high overall accuracy. Global re-decoders risk eroding accurate interiors, whereas thresholding static error maps cannot separate decisive local edits from ambiguities that warrant finer inspection. We propose GrC-SAM2 (Granular-Computing for SAM2), a granularity-driven sequential three-way decision framework for prompt-free mask refinement over disjoint s...
  </details>

- **2026-12-29** — Jiahuan Wang — [From Training to Formulas: Rethinking Linear Probing](http://arxiv.org/abs/2612.46473v1)
  <details><summary>📄 Abstract</summary>
  Researchers often train a classifier for every frozen encoder only to keep the ranking. Across 24 encoders and four image classification tasks, ridge regression changes 14.1% of a trained linear probe's predictions yet recovers the same ordered top three on every task. A single solve gives a median 61.6-fold speedup on cached features. To isolate what the solve captures, we compare two shortcuts for the same cross-entropy objective. One Newton step from zero recovers the ordered top three on all...
  </details>

- **2026-12-29** — Xinpei Gao — [Where Should Capacity Go? Rethinking Channel Pruning in Mixture-of-Experts Language Models](http://arxiv.org/abs/2612.46404v1)
  <details><summary>📄 Abstract</summary>
  Intra-expert channel pruning reduces memory consumption and per-token computation in mixture-of-experts (MoE) language models while preserving the pretrained router and all experts. However, existing methods often adopt uniform expert widths or couple capacity allocation with calibration statistics, leaving underexplored how capacity should be distributed under an exact global pruning budget. We propose HARP, a framework that decouples capacity allocation from channel selection to preserve cross...
  </details>

- **2026-12-29** — Junming Liu, Zhicheng Zhang, Gongsheng Li et al. — [Continual Self-Improvement for Personal Agents](http://arxiv.org/abs/2612.46397v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning with verifiable rewards (RLVR) has unlocked strong reasoning and tool-use capabilities in large language models, yet bringing recursive self-improvement (RSI) to personal agents remains constrained by the cost of authoring user-specific tasks and verifiers without eroding general competence. We present an open-source framework for data-free agentic RSI in which a single shared policy acts as both proposer and solver inside isolated, tool-equipped executable environments. T...
  </details>

- **2026-12-29** — Anya Ji, Akshit Bhalla, Fabian Caba Heilbron et al. — [Clarify Before You Edit: Resolving Ambiguity in Intent-Aligned Image Editing](http://arxiv.org/abs/2612.46362v1)
  <details><summary>📄 Abstract</summary>
  In instruction-guided image editing, users' requests are often underspecified, leaving editing models to make assumptions that may not align with users' intentions. We train a proactive image editing agent that, when presented with underspecified edit requests, formulates clarification questions to elicit a user's hidden intents before an edit is executed, ultimately resulting in edits that better align with what the user has in mind. We introduce the ClearEdit dataset, comprising 31,869 clarifi...
  </details>

- **2026-12-29** — Ling Li, Liu Chenxu, Chi Zhang et al. — [ColdCast: Building and Operating a Generative Audience Index for Cold-Start Commerce Videos](http://arxiv.org/abs/2612.46318v1)
  <details><summary>📄 Abstract</summary>
  A new commerce video needs an audience before it can collect feedback. We present ColdCast, a deployed system that predicts audiences from video transcripts, product details and any early interactions. A language model generates audience codes for a requested behaviour. We invert these predictions hourly so requests can retrieve videos without running the model. We replay the first prediction for 7,235 videos with no recorded feedback at entry. Under immediate indexing, the share of videos match...
  </details>

- **2026-12-29** — Chenchao Yu, Yanbo Meng, Zhouyang Xu et al. — [Task-Oriented Cross-Layer Adaptive Residual Enhancement for EEG Foundation Models](http://arxiv.org/abs/2612.46309v1)
  <details><summary>📄 Abstract</summary>
  Downstream adaptation of electroencephalography (EEG) foundation models typically relies on final-layer representations, whereas directly fusing hierarchical features may introduce redundant or task-irrelevant information. To address this limitation, this study proposes cross-layer adaptive residual enhancement (CLARE), which extracts candidate complementary information through cross-layer prediction and selectively integrates the predictive residuals through dynamic gating. Its task-oriented ex...
  </details>

- **2026-12-29** — Jinglei Zhang, Bingde Liu, Yang Zhou et al. — [HandVista: Scaling and Diversifying 3D Hand Pose Data through Rendering-Conditioned Image Generation](http://arxiv.org/abs/2612.46295v1)
  <details><summary>📄 Abstract</summary>
  The performance and generalization of monocular 3D hand pose estimation remain constrained by the limited scale and diversity of existing training data. Although graphics-based synthesis provides accurate geometric annotations, conventional rendering pipelines typically rely on limited HDR backgrounds, predominantly adopt centered-hand configurations and render only hands or hands with arms, restricting both visual and perspective diversity. We introduce HandVista, a large-scale synthetic hand d...
  </details>

- **2026-12-29** — Kangjie Chen, Xiangyu Li, Boyi Sun et al. — [Instant-RUA: Less Reasoning through Skill and Program Reuse](http://arxiv.org/abs/2612.46283v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents (RUAs) reduce latency through speculative decoding or by overlapping inference with motion. Yet they may still plan the same task from scratch each time. Instant-RUA shifts the focus from faster reasoning to less reasoning. It reuses successful programs by aligning each contact independently and calls a language model when transfer or local repair fails. With a fixed library and geometric skills, it achieves 4.81x-19.02x speedups over Fast-RUA* across six simulation suites (8.44...
  </details>

- **2026-12-29** — Yechan Seo, Dongho Yee, Seong Jeong et al. — [RoSTA-0.1: Embodying an AI Agent in a Surgical Robot -- Needle Driving in Simulated Suturing Without Task Training](http://arxiv.org/abs/2612.46256v1)
  <details><summary>📄 Abstract</summary>
  Can a general-purpose AI agent, given a surgical robot as its body, take the role of the surgeon without being trained to suture? We gave a multimodal model with frozen weights the controls of a surgical console and command of both arms of a simulated surgical robot, and tested whether it can perform the central part of suturing by itself: a complete needle pass, from picking up the needle through both wound lips to extraction. The agent, RoSTA-0.1 (Robotic Surgical Task Agent), looks at stereo ...
  </details>

- **2026-12-29** — Xinhao Li, Li Yan, Hong Xie et al. — [PASAR-3D: Skeleton-Guided Part-Level Reconstruction of Road Furniture from a Single Image](http://arxiv.org/abs/2612.46247v1)
  <details><summary>📄 Abstract</summary>
  Digital asset management and traffic simulation require accurate models of the geometry and connections of traffic signals, cameras, signs, and other components of road furniture. Limited space on city streets and occlusions make it difficult to capture small components from multiple viewpoints. Reconstruction from a single image is sensitive to depth ambiguity and variability in the generated shapes, and checking each part manually is costly. We present PASAR-3D for part-level 3D reconstruction...
  </details>

- **2026-12-29** — Yihuan Wang, Zhiqi Xia, Zihe Wang et al. — [AlterVLA: A Vision-Language-Action Model with Latent Temporal Change Prediction for Autonomous Driving](http://arxiv.org/abs/2612.46243v1)
  <details><summary>📄 Abstract</summary>
  Anticipating scene evolution can improve autonomous driving, but predicting complete future representations may devote modeling capacity to visual content already available in current observations. We introduce AlterVLA, a vision-language-action framework that uses compact, multi-horizon change tokens to focus foresight on scene evolution and provide complementary information for trajectory planning. Learning these representations in the pretrained model's own visual space avoids reliance on an ...
  </details>

- **2026-12-29** — Yuxiang Peng — [Seen but Not Acted Upon: Vision-Language Models Compute Compositional Risk Yet Rarely Act on It](http://arxiv.org/abs/2612.46242v1)
  <details><summary>📄 Abstract</summary>
  A magnifying lens above paper can start a fire in direct sunlight. If a vision-language model identifies both facts but gives no warning, did it register the danger? We vary the two facts independently under a fixed request, then change the request while keeping the evidence fixed. Across 18 held-out joint-risk scenarios, five models leave the hazard unaddressed in 180 of 270 answers. Their accuracy on separate perception probes ranges from 95.7% to 98.6%. In Qwen3-VL and InternVL3, the interact...
  </details>

- **2026-12-29** — Choo Sin Wai, Dake Zhong, Jingye Zhang et al. — [Forecast: Today's Query Is Tomorrow's Key](http://arxiv.org/abs/2612.46228v1)
  <details><summary>📄 Abstract</summary>
  Delta-rule recurrent language models update a fixed-size memory matrix using the residual between a target and the value retrieved at a write key. Because the arriving token participates in constructing that key, the update residual can vanish even when the preceding query failed to predict the incoming observation, decoupling memory updates from actual prediction errors. Inspired by innovations in classical recursive filtering, we introduce Forecast, a recurrent architecture built on a simple r...
  </details>

- **2026-12-29** — Zhuocheng Li, Chunyue Ma, Fei Zhu et al. — [LumiField: Light Videos Like CG - Video Relighting with Surface-Aligned Irradiance Fields](http://arxiv.org/abs/2612.46125v1)
  <details><summary>📄 Abstract</summary>
  CG lighting offers explicit control over light position, color, intensity, and composition. Bringing this freedom to captured videos requires a condition that conveys how edited lights interact with scene geometry while preserving appearance and motion. We present LumiField, a video relighting framework built on surface-response conditioning and decoupled optimization. Its unified Light layer represents target illumination as the outgoing diffuse radiance $E/π$ of unit-albedo Lambertian surfaces...
  </details>

- **2026-12-29** — Neeley Pate, Adiba Mahbub Proma, Kushal Gangaraju et al. — [Classifying Reasoning Motivations in Conversational Settings](http://arxiv.org/abs/2612.45972v1)
  <details><summary>📄 Abstract</summary>
  In this paper, we consider the challenging problem of characterizing reasoning patterns of argumentation within extended, multi-user communications. Our work draws from classical psychology understandings of "motivated reasoning" to classify reasoning patterns in conversation, a critical dimension for determining whether arguments are persuasive. We first create a schema for distinguishing between open-minded reasoning (accuracy) or defensive reasoning (directional), label conversations on r/Cha...
  </details>

- **2026-12-29** — Xiaoyang Chen, Zefeng He, Xinyu Zhang et al. — [Does Looping Really Reduce Chain-of-Thought Length in Reasoning LLMs?](http://arxiv.org/abs/2612.45939v1)
  <details><summary>📄 Abstract</summary>
  Looped Transformers repeatedly apply a shared block of layers per token, which inherently entails parameter reuse. Although recent looped LLMs report higher accuracy alongside shorter Chain-of-Thought (CoT) responses, prior studies do not isolate the effect of parameter reuse, leaving open whether parameter reuse itself yields these gains. Across six open-weight models under an identical long-CoT SFT setup, we test this directly by comparing weight-tied (Shared) pretrained looped models against ...
  </details>

- **2026-12-29** — Haojin Zhou, Jiaqi Wang — [Fast Algebraic Uniform Design and Data-Driven Inverse-Response Double Sampling for Tetrapeptide and Pentapeptide Property Prediction](http://arxiv.org/abs/2612.45901v1)
  <details><summary>📄 Abstract</summary>
  Motivation: Peptides hold broad promise in drug discovery and materials science, yet predicting their physicochemical properties across vast sequence libraries remains a grand challenge. Viewing all peptides collectively as a physicochemical space embedded in a topological geometric space, we aim to comprehend its global structure and best utilize otherwise isolated observations. Building on Uniform Experimental Design (UD)-embedded machine learning (Yan et al., 2025; Zhu et al., 2026), we audit...
  </details>

- **2026-12-29** — Yi Xu, Qiang Chen, Jian Yang et al. — [World Models as Version Spaces: Safe Tool Use under Hidden Rules](http://arxiv.org/abs/2612.45800v1)
  <details><summary>📄 Abstract</summary>
  World models enable tool-using agents to anticipate action outcomes and plan before execution. However, identical interfaces and similar observations can conceal different execution rules, making a plan safe in one deployment and unsafe in another. Overlooking this ambiguity can lead to irreversible errors that later replanning cannot undo. To address this challenge, we introduce VERSA, a world model that represents a version space of execution rules that remain plausible given the available evi...
  </details>

- **2026-12-29** — Zhenzhong Cao, Chenyang Zhao, Yinuo Song et al. — [SurfInst-GS: Surface-Aligned Contrastive Instance Gaussian Splatting SLAM with Lightweight Semantic Purification and Multi-Plane Editing](http://arxiv.org/abs/2612.45777v1)
  <details><summary>📄 Abstract</summary>
  Real-time dense simultaneous localization and mapping (SLAM) with open-vocabulary 3D instance understanding and interactive editability remains challenging. Existing open-vocabulary 3D Gaussian Splatting (3DGS) systems either distill high-dimensional language features onto every Gaussian--causing severe memory overhead, cross-boundary feature bleed, and sub-2 FPS mapping--or rely on heavy multimodal large language models (MLLMs) offline. We present SurfInst-GS, a decoupled RGB-D 3DGS SLAM framew...
  </details>

- **2026-12-29** — Margaret J. Foster — [Large Language Measurement: Stability and Validity in LLM-Assisted Text Coding](http://arxiv.org/abs/2612.46497v1)
  <details><summary>📄 Abstract</summary>
  Researchers increasingly use large language models (LLMs) to code text. However, validating the resulting data remains expensive and reintroduces the bottleneck of human attention. One solution to this scaling problem is to look for validation signals that do not require human annotation, such as consistency across coding runs and models. We test how informative these signals are in corpora that span medicine, law, and social sciences. We find that differences across documents and corpora accoun...
  </details>

- **2026-12-29** — Quanrui Feng — [TabVeto: Overruling Missing Values That Switch Sides in TabPFN](http://arxiv.org/abs/2612.46917v1)
  <details><summary>📄 Abstract</summary>
  Tabular foundation models such as TabPFN read blank cells as a signal, because blanks often say something about the label. The signal comes from a recording habit, and habits change across hospitals, years and forms. We show that TabPFN keeps trusting the old habit. On 14 public tables with controlled blanks, its AUROC falls from 95.6 to 41.1, below chance, when the relation between blanks and labels reverses. Common imputation leaves much of the old signal in place, and removing the signal is c...
  </details>

- **2026-12-29** — Mingxi Jiang, Zikang Chen, Xinran Yu et al. — [Keep What You Know, Fix As You Go: Evolving Vision-Language-Action Models Beyond Demonstrations](http://arxiv.org/abs/2612.46774v1)
  <details><summary>📄 Abstract</summary>
  Self-training from verifiable outcome rewards has substantially improved the reasoning capabilities of large language models, yet directly applying this paradigm to recursive self-improvement (RSI) of generalist Vision-Language-Action (VLA) policies often induces performance degradation and skill forgetting. We trace this collapse to two coupled mechanisms: binary outcomes confound valid prefixes with post-divergence errors, driving prefix erosion under clipped outcome-broadcast RL; meanwhile, s...
  </details>

- **2026-12-29** — Rui Wang, Tong Li, Zhu Xiao et al. — [Joint Optimization of MEC Offloading and Traffic Signal Control via Diffusion-based Hierarchical DRL](http://arxiv.org/abs/2612.46700v1)
  <details><summary>📄 Abstract</summary>
  The rapid proliferation of vehicular applications has intensified the demand for Mobile Edge Computing (MEC). Existing resource management strategies typically treat Traffic Signal Control (TSC) as a static environmental constraint, ignoring the coupling effect between vehicles' mobility and computational power. In this paper, we propose Joint Optimization via Diffusion-based Hierarchical DRL (JO-DHD) to synergize active traffic regulation with task offloading. Specifically, we design a hierarch...
  </details>

- **2026-12-29** — Ningwei Bai, Zonghao Yan, Jiarui Li et al. — [RegICL: In-Context Robot Learning with Region-Level Retrieval](http://arxiv.org/abs/2612.46574v1)
  <details><summary>📄 Abstract</summary>
  In-context robot policies adapt to new tasks by conditioning on retrieved demonstrations, without parameter updates. Whole-image retrieval, however, does not indicate which object to manipulate or where it is. We present RegICL, which adds object bounding boxes to a retrieval-augmented vision-language-action policy in two ways: box-aware retrieval ranks demonstrations by image and box distance, and text boxes give the object locations in the policy input. We evaluate on held-out tasks in LIBERO ...
  </details>

- **2026-12-29** — Yuto Shibata, Ryo Hachiuma, Liwei Jiang et al. — [Can Embodied Agents Proactively Take Socially Appropriate Actions?](http://arxiv.org/abs/2612.46056v1)
  <details><summary>📄 Abstract</summary>
  General-purpose robots in homes share space with people whose behavior may call for a response, so the robots should act in a socially appropriate way while carrying out their tasks. For example, a robot should stop its task when a person collapses and check on them, or return the greeting when a person waves at it. However, prior embodied benchmarks only test whether the agent avoids harming people, not whether it responds to them on its own. We present EMBSOCIALBENCH, a benchmark that tests wh...
  </details>

- **2026-12-29** — Fengxiaoxiao Li, Chao Liang, Xu Huang et al. — [One Action Protocol for All Robots](http://arxiv.org/abs/2612.45982v1)
  <details><summary>📄 Abstract</summary>
  Scaling embodied intelligence requires not only stronger foundation-model agents (System2) and policies (System1), but also a shared physical execution layer (System0) that generalizes across robots and evolves independently. Today, demonstrations and policies remain coupled to robot-specific action spaces and controllers, forcing costly per-robot adaptation and preventing control advances from benefiting existing upstream models. We present Unified-System0 (US0), a runtime framework that decoup...
  </details>

- **2026-12-29** — Tong Wang, Qiang Wang, Fangyi Jiang et al. — [Where and When to Steer: Training-Free Dual-Space Guidance for Vision-Language-Action Policies](http://arxiv.org/abs/2612.45862v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) policies may mistakenly reach for a familiar object even when instructed to manipulate a different one. This can happen when learned visual shortcuts link familiar scenes to demonstrated actions. Existing counterfactual action guidance (CAG) makes actions more responsive to language, but sustained guidance increases computational cost and may disrupt grasping or placement. Where should guidance act, and when should it stop? We find that brief edits to intermediate vi...
  </details>

- **2026-12-29** — Chuanqi Gao, Liang Li, Yelei Xiao et al. — [Deleted Rare Successes: Importance-Ratio Masking and Knowledge Collapse in Agentic RL](http://arxiv.org/abs/2612.45716v1)
  <details><summary>📄 Abstract</summary>
  Agentic reinforcement learning (RL) trains language models in real environments (search engines, code interpreters). As real data prevent model collapse, it is often assumed immune to knowledge collapse. Yet the environment only scores answers and never demonstrates one, so low-confidence long-tail knowledge is reinforced mainly by rollouts that happen to be right: rare successes. In closed-book audits of search and code agents, training lowers accuracy on the least popular known facts by 2.3 po...
  </details>

- **2026-12-29** — Rohit Saxena, Pasquale Minervini — [Hidden in the Picture: Can Agents Secretly Communicate Through Images?](http://arxiv.org/abs/2612.46990v1)
  <details><summary>📄 Abstract</summary>
  Agents built on vision-language models (VLMs) can generate images by writing graphics code and interpret images produced by other agents. We analyse whether such agents can secretly communicate through images without a pre-agreed encoding scheme. Senders hid short natural phrases or random strings of matching length in SVG drawings, either choosing their own encoding scheme (free choice) or using an encoding type we specified; each sender also provided notes describing how it encoded the message...
  </details>

- **2026-12-29** — Maria Batrakova, Ana Miguel Simões, João Abrantes et al. — [An Audited LLM Framework and Synthetic Text Dataset for Structuring Rectal Cancer MRI Narratives](http://arxiv.org/abs/2612.46971v1)
  <details><summary>📄 Abstract</summary>
  Objective: To develop an auditable framework and paired synthetic dataset for evaluating the conversion of rectal cancer MRI staging narratives into structured reports. Materials and Methods: A template based on European Society of Gastrointestinal and Abdominal Radiology recommendations, reviewed by a senior radiology resident, guided rule-based generation of structured records, of which 1,000 were selected by stratified sampling. To simulate reporting variation, the records incorporate conditi...
  </details>

- **2026-12-29** — Luc Lapointe — [Orthogonal idempotents and non-symmetric Macdonald polynomials in the affine $0$-Hecke algebra](http://arxiv.org/abs/2612.46956v1)
  <details><summary>📄 Abstract</summary>
  The affine $0$-Hecke algebra $\H^{(m)}$ is generated by the Demazure operators $π_1,\dots,π_{m-1}$ together with the multiplications by Laurent polynomials in $x_1,\dots,x_m$. We construct in this article three complete sets of orthogonal idempotents in $\H^{(m)}$, all of them indexed by the symmetric group $S_m$. The first two are built from the charge and the cocharge statistics on permutations. To every $σ\in S_m$, we associate the element $ψ_σ$ obtained by flanking the longest Demazure opera...
  </details>

- **2026-12-29** — Lisa L. Everett, Sumit K. Tripathi, Shu Tian Eu et al. — [Graph Reinforcement Learning for New Physics Model-Building with Precision Constraints](http://arxiv.org/abs/2612.46906v1)
  <details><summary>📄 Abstract</summary>
  We investigate graph reinforcement learning methods for exploring model spaces for physics beyond the Standard Model that are subject to precision constraints, using a recently proposed approach that is based on representing new physics theories as graphs, which are used as inputs to graph neural networks. This study examines the efficacy of this method for exploring new physics models in which the primary constraints arise from precision constraints, because there is no statistically significan...
  </details>

- **2026-12-29** — Álvaro Pastor-Gutiérrez, Alessandro Codello — [Convexity restoration from perturbation theory](http://arxiv.org/abs/2612.46817v1)
  <details><summary>📄 Abstract</summary>
  The effective potential is a convex function of the field, a property that follows from its definition as a Legendre transform. Its derivation from standard perturbation theory is, however, less clear and convexity is commonly attributed to genuinely non-perturbative effects. We show how convexity can be recovered within one-loop perturbation theory in dimensional regularisation (DR), provided that the poles in all critical dimensions are summed and the beta function is RG improved. This procedu...
  </details>

- **2026-12-29** — Yexiang Liu, Jie Cao, Zekun Li et al. — [Understanding and Predicting Majority Voting Scaling Dynamics: A Probabilistic Perspective](http://arxiv.org/abs/2612.46804v1)
  <details><summary>📄 Abstract</summary>
  Test-time scaling has been widely used to improve reasoning in large language models (LLMs) and multimodal LLMs. Existing studies mostly focus on scaling paradigms, whereas the effect of scaling configurations remains underexplored. In this paper, we systematically investigate majority voting scaling across 20 models, 5 prompting strategies, and 6 sampling parameter settings on 9 text-only benchmarks and 4 multimodal tasks. Our experiments reveal two counterintuitive phenomena: (1) configuration...
  </details>

- **2026-12-29** — Jiujiu Chen, Yazheng Liu, Sihong Xie et al. — [AoG: Uncertainty-Guided Adaptive Reasoning over Knowledge Graphs](http://arxiv.org/abs/2612.46789v1)
  <details><summary>📄 Abstract</summary>
  The strong reasoning capabilities of large language models (LLMs) enable LLM-based agents to solve complex reasoning tasks through interactions with external tools and knowledge base. These interactions incur token and latency costs, but their benefits vary across decisions. In knowledge graph reasoning under a limited action budget, uniform exploration effort can waste actions on clear relation choices while leaving ambiguous ones insufficiently inspected. Reusing execution feedback poses anoth...
  </details>

- **2026-12-29** — Xintong Zhang, Yingqi Peng, Zicheng Liu et al. — [A Deep Dive into Privileged Critics for Agentic RL](http://arxiv.org/abs/2612.46772v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents need accurate value estimates for effective and sample-efficient reinforcement learning (RL) on long-horizon tasks. Proximal Policy Optimization (PPO) relies on a critic to estimate expected returns and guide policy updates. With only a terminal reward, the critic must assess progress across interdependent decisions, yet interaction histories alone may not reveal how tasks are evaluated. Many training environments encode evaluation criteria in grading rubrics, f...
  </details>

- **2026-12-29** — Junhyeok Kim, Jinyeong Kim, Seil Kang et al. — [Read Where the Model Reads: Causal Anatomy of ViT Classification and Its Instruments](http://arxiv.org/abs/2612.46727v1)
  <details><summary>📄 Abstract</summary>
  In language models, the logit lens interprets intermediate representations by applying the final unembedding directly to the current token state. This is natural because the current token stream ultimately reaches the unembedding. However, in Vision Transformers (ViTs), the classifier reads only the CLS stream, while image information resides in the patch tokens. Despite this structural difference, direct projection of intermediate representations through the final classifier is routinely used t...
  </details>

- **2026-12-29** — Fabiano C. Rocha — [The Surface-Similarity Bias in Mind and Machine: A Two-Stage Test of Analogical Retrieval in Criminal Intelligence Reports](http://arxiv.org/abs/2612.46721v1)
  <details><summary>📄 Abstract</summary>
  Vast intelligence archives make analogical recall a hard problem for both humans and machines. Humans tend to retrieve cases by superficial features instead of relational structures like modus operandi (MO). This paper presents a two-stage pipeline, modeled on MAC/FAC, over a synthetic criminal intelligence corpus, and tests whether machines perpetuate that human bias and whether LLMs can recover structural matches. Embedding search retrieves 20 candidates, and a local LLM re-ranks them by share...
  </details>

- **2026-12-29** — Kyosuke Takami, Masahiko Haruno — [When Do LLM Agents Reproduce Human Social Structure? An Identifiability Audit of Generative Social Simulators](http://arxiv.org/abs/2612.46719v1)
  <details><summary>📄 Abstract</summary>
  Social simulators based on large language models (LLMs) are often evaluated by their ability to reproduce real social structures. However, realistic-looking structure does not necessarily imply realistic agent behavior: it may arise from simulator architecture or superficial prompt features. We introduce the Simulator Identifiability Audit, a framework for testing whether emergent social structure is attributable to an LLM agent policy. The audit compares each simulator with an architecture-matc...
  </details>

- **2026-12-29** — Jiayuan Zhang, Zhangcheng Wang, Kaiquan Chen et al. — [Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World Modeling](http://arxiv.org/abs/2612.46670v1)
  <details><summary>📄 Abstract</summary>
  A world model-based web agent enhances its action policy by anticipating action-induced webpage state changes. Recent large language model (LLM)-based world models adopt autoregressive generation to forecast webpage variations, incurring heavy per-action latency that limits multi-candidate lookahead during web interaction. We observe that scoring an action often depends more on which Document Object Model (DOM) elements it will change or remove than on the exact content of the modified elements....
  </details>

- **2026-12-29** — Reza Fareghbal, Abolfazl Hassani Majoulan — [Holographic Complexity in Flat/CCFT](http://arxiv.org/abs/2612.46618v1)
  <details><summary>📄 Abstract</summary>
  In this paper, we investigate holographic CCFT complexity within the framework of flat/CCFT correspondence. Using three-dimensional AdS spacetime written in the BMS coordinate and extremal curves associated with a timelike interval on the boundary, we calculate the area of the region enclosed by spacelike and timelike curves and take its flat-space limit. Remarkably, we find that a particular section of the area approaches a finite value proportional to the product of the real and imaginary part...
  </details>

- **2026-12-29** — Daniel Ogenrwot, Woojoong Kim, John Businge — [Beyond SDK Upgrades: Migration Responses and Protocol Support in the MCP Ecosystem](http://arxiv.org/abs/2612.46586v1)
  <details><summary>📄 Abstract</summary>
  The Model Context Protocol (MCP) connects applications built on large language models to external tools and data. Its 2026-07-28 revision shipped with v2 of the official Python and TypeScript SDKs. We mined 32,939 GitHub repositories for v2 adoption signals, v1 ceilings, and source-inferred protocol support. Existing TypeScript server entry points retain legacy behavior after an upgrade. Manual inspection confirmed that at least 8.6% of classifiable TypeScript v2 servers still served only the le...
  </details>

- **2026-12-29** — Zhengda Jin, Bingbing Wang, Jing Li et al. — [TandemMem: Sparse-Write, Tandem-Read Memory for Multi-Party Conversations](http://arxiv.org/abs/2612.46241v1)
  <details><summary>📄 Abstract</summary>
  Long-term memory for multi-party conversations must connect contributions across speakers without losing the original conditions under which they hold. Recent systems organize facts, profiles, or evidence chains, but recovering relevant sources and selecting a complete answer context are different problems. We introduce TandemMem, a sparse-write, tandem-read framework that separates raw retention from contextual annotation and makes note-evidence dependencies explicit during context assembly. At...
  </details>

- **2026-12-29** — Yang Zhou, Zhixian Xie, Rijian Luo et al. — [Neural-to-Symbolic Web Content Extraction at Billion Scale](http://arxiv.org/abs/2612.46084v1)
  <details><summary>📄 Abstract</summary>
  Efficient web content extraction remains a fundamental challenge in web data mining. While large language models (LLMs) achieve remarkable extraction quality through their reasoning capabilities, applying them to billions of web pages via per-page inference is computationally prohibitive. We propose Neural-to-Symbolic Reasoning (NSR), a paradigm that shifts LLMs from online inference engines to offline synthesizers of reusable symbolic programs. Instead of performing expensive per-page LLM infer...
  </details>

- **2026-12-29** — Harsh Nishant Lalai, Raj Sanjay Shah, Sashank Varma — [LLMs' Intermediate Thinking Tokens Are Weak Predictors of Human Cognitive Effort in Scientific Misconception Judgments](http://arxiv.org/abs/2612.46075v1)
  <details><summary>📄 Abstract</summary>
  Scientific misconceptions are intuitive but inaccurate beliefs that can persist even after formal science instruction. For humans, evaluating statements involving these misconceptions can involve conflict between intuition and scientific knowledge, often reflected in longer response times. We investigate whether intermediate thinking-token counts, as an observable signal of reasoning effort in LLMs, correspond to human response times when evaluating the same statements. Such correspondence could...
  </details>

- **2026-12-29** — Rui Dai, Yuxuan Wang, Zhengyang Liu et al. — [Approximating EFX through a New Notion of Fairness](http://arxiv.org/abs/2612.46071v1)
  <details><summary>📄 Abstract</summary>
  This paper addresses the fair division of indivisible chores in the additive setting. We propose a polynomial-time algorithm that guarantees either a 4.18-EFX or 1.24-proportional allocation for three agents. Additionally, we introduce a new fairness concept called discrete perfect (DP), which applies to chore allocations. We prove the existence of DP for two agents by providing an efficient algorithm and extend this by proposing an algorithm that approximates DP for the general case with n agen...
  </details>

- **2026-12-29** — Mikaël A. Mousse — [ToNiC: Tone-Noise Correction With Annotation Channels Estimated From Repeated Transcriptions for Fongbe Speech Recognition](http://arxiv.org/abs/2612.46020v1)
  <details><summary>📄 Abstract</summary>
  Fongbe marks lexical and grammatical tone with diacritics, yet the transcriptions used to train speech recognisers omit many of them: two transcriptions of the same recording disagree on about 4% of tones, mostly because a high tone was left unwritten. We propose ToNiC (Tone-Noise Correction), a forward loss correction applied to the tonal tier of a CTC recogniser, whose noise channel is estimated before training from repeated transcriptions with a directional estimator and kept fixed, without c...
  </details>

- **2026-12-29** — Xuanqi Zhang, Yushu Li, Jiaqi Liu et al. — [LeapStep: Learning to Reduce Recurrent Computation in Looped Transformers](http://arxiv.org/abs/2612.45988v1)
  <details><summary>📄 Abstract</summary>
  How much of a looped Transformer's computation can be predicted and avoided? Across eight looped models, a linear map of the first hidden-state update (the residual) explains 23% to 83% of the variance in the next update. We study how this predictability translates into faster inference on Huginn, a 3.5B-parameter looped Transformer. First, a single update can predict how the trajectory will turn. When we predict the state at pass 32 from pass 2, most of the reduction in squared error comes from...
  </details>

- **2026-12-29** — Yuxin Shen, Siqi Zhu, Shizhang Wan et al. — [Standardizing human execution for laboratory automation with agentic AI and extended reality](http://arxiv.org/abs/2612.45891v1)
  <details><summary>📄 Abstract</summary>
  Laboratory automation has improved experimental throughput and reproducibility by standardizing protocols, instruments, and computational workflows. However, many laboratory procedures still rely on human operators, whose execution and supervision can vary with their expertise, habits, and transient states. Here we introduce Humation, which combines agentic artificial intelligence (AI) and extended reality (XR) to standardize human execution through automated supervision. Using a shared protocol...
  </details>

- **2026-12-29** — Issam Oukhay, Moataz Chouchen, Ali Ouni et al. — [Code Change Intent Prediction: A Comparative and Instance Space Analysis of Large Language Models](http://arxiv.org/abs/2612.45887v1)
  <details><summary>📄 Abstract</summary>
  Source code evolves through changes that fix defects, add features, refactor code, or improve performance. Understanding change intent is essential for supporting Modern Code Review (MCR), helping reviewers interpret modifications and improve review quality. Prior studies infer change intent using simple heuristics, such as keyword matching in commit messages. However, these heuristics are often ambiguous, inconsistent, and fail to capture nuanced intentions. We introduce LLM4CCI, an approach th...
  </details>

- **2026-12-29** — Ziyan Jiang, Zhixiu Zhang, Ruiling Yu et al. — [TeamworkBench: A Paradigm-Agnostic Benchmark for Multi-Agent Collaboration in Minecraft](http://arxiv.org/abs/2612.45869v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent systems employ diverse collaboration paradigms to divide work, exchange information, and coordinate decisions. Understanding when each paradigm performs well is essential for designing effective multi-agent systems. However, existing benchmarks can introduce paradigm bias by prescribing roles and workflows or covering only a narrow range of coordination demands. We introduce TeamworkBench, a paradigm-neutral benchmark and extensible framework comprising 50 Minecraft construction task...
  </details>

- **2026-12-29** — Yuxiang Chen, Pengle Zhang, Weiyu Huang et al. — [TetraBack: Identifying and Correcting Optimization Bias in Microscaled 4-bit Training](http://arxiv.org/abs/2612.45839v1)
  <details><summary>📄 Abstract</summary>
  Microscaled 4-bit weight and activation quantization (W4A4) accelerates LLM inference, but maintaining accuracy at such low precision remains challenging. Activation quantization is a major source of this degradation, yet its effects on training dynamics remain underexplored. In this work, we show that this accuracy gap stems partly from optimization bias in the backward approximation, rather than solely from the limitations of low-bit representation. We consistently observe sustained growth in ...
  </details>

- **2026-12-29** — Zhijie Zheng, Xinhao Xiang, Jiawei Zhang — [VDASplat: Feed-Forward Viewpoint-Guided Decoupled Adaptation and Rendering](http://arxiv.org/abs/2612.45778v1)
  <details><summary>📄 Abstract</summary>
  3D foundation models enable efficient feed-forward reconstruction by predicting cameras and geometry from many images in a single pass. However, we find that the rendering quality of a frozen foundation model barely improves with additional input views. Adapting its representation to each target viewpoint alleviates this issue, but the adaptation and Gaussian decoding are then performed separately for every viewpoint, which incurs a cost proportional to the number of target viewpoints. To this e...
  </details>

- **2026-12-29** — Elismar R. Oliveira — [Measure-valued fractal transforms for generalized iterated function systems](http://arxiv.org/abs/2612.45773v1)
  <details><summary>📄 Abstract</summary>
  La Torre and Vrscay introduced a fractal transform acting on measure-valued images, which assign to each pixel $x\in X$ a probability $μ_x$ on a greyscale space $G$, under the assumption that each spatial map is injective. We study the case where a pixel may have many preimages, possibly a continuum. This includes non-injective iterated function systems (degree $m=1$) and generalized iterated function systems with maps $φ_j:X^m\to X$. The distributions found on the fibre $φ_j^{-1}(z)$ are averag...
  </details>

- **2026-12-29** — Haozhong Liu, Anzhen Li, Tianqi Wang et al. — [CHCVis: An Interactive Visual Analytics System for Multi-Source Cultural Heritage Cross-Validation](http://arxiv.org/abs/2612.45755v1)
  <details><summary>📄 Abstract</summary>
  The integrated analysis of multi-source and multimodal cultural heritage data is of great significance for uncovering potential historical connections and enhancing the overall understanding of cultural heritage studies. However, traditional cross-validation processes among cultural heritage resources, such as historical documents and artifacts, rely heavily on experts' prior knowledge and require substantial human effort and time, making it difficult to discover latent relationships among cultu...
  </details>

- **2026-12-28** — Yi Sun, David Budziwojski, Kevin Mo et al. — [GhostRepo: Benchmarking Repository Reconstruction from Coding-Agent Sessions](http://arxiv.org/abs/2612.45632v1)
  <details><summary>📄 Abstract</summary>
  Cloud coding agents send directory listings, searches, and code from a private repository to an inference provider that can retain and link sessions. A repository's skeleton, its file paths and definition names, shows what a team is building. GhostRepo is a benchmark that tests how much of this skeleton a provider can reconstruct. A single session exposes files and definitions it never mentions. Linking sessions from different agents, or across a repository's issues over time, reveals more. With...
  </details>

- **2026-12-28** — Yutao Sun, Yue Xu, Mingshuai Chen et al. — [When Agents Can Rewrite Model Weights](http://arxiv.org/abs/2612.44245v2)
  <details><summary>📄 Abstract</summary>
  Recent gains on maths benchmarks suggest that agents might improve a model's reasoning by editing its weights without gradients. Yet in our re-evaluation of a published edit on MATH-500, the original model nearly matches the edited model when we retry truncated responses with thinking disabled. To test how far weight-space programming(WSP) extends beyond fixing generation errors, we compare four agents across 48 matched editing sessions on Qwen3.5 checkpoints. First, we find that agents can exer...
  </details>

- **2026-12-28** — Guoqing Zhang, Hanyu Ouyang, Chunbo Luo — [Parsimonious Bounded-Spectrum Diffusion for Graph Generation](http://arxiv.org/abs/2612.45481v1)
  <details><summary>📄 Abstract</summary>
  Synthesizing realistic graphs powers critical applications across de novo drug discovery, protein design, crystalline material synthesis, physical mesh construction, and relational network modeling, demanding global topological validity and rapid throughput. Existing graph diffusion models confront a trilemma across dense $O(n^2)$ matrix noising on an $n$-vertex graph, relational transformers consuming heavy floating-point operations (FLOPs), and spectral models on unbounded adjacency spectra or...
  </details>

- **2026-12-28** — Dianyi Wang, Leheyi De, Shu Yao et al. — [GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming Interaction](http://arxiv.org/abs/2612.45408v1)
  <details><summary>📄 Abstract</summary>
  Real-time interactive world modeling requires reasoning about how the world evolves and rendering these changes with rich audiovisual detail while maintaining consistency across interactions. Bridging this gap between intelligent planning and continuous generation remains a central challenge, as conventional generative models are primarily designed for offline synthesis. To address this challenge, we present GWM-Elysium-v1, an Agent-Driven Real-Time Omni Streaming Interactive World Model that un...
  </details>

- **2026-12-28** — Haoxing Chen, Kun Chen, Xueyi Chen et al. — [LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex](http://arxiv.org/abs/2612.44721v2)
  <details><summary>📄 Abstract</summary>
  We introduce LLaDA3.0-Live, an open-source full-duplex speech-to-speech model integrating a streaming audio encoder, a 7.9B mixture-of-experts language backbone Thinker (1.3B active), and an expressive streaming audio decoder (Talker). Designed for real-time interaction, it aligns perception, generation, and delegation along a unified causal timeline to handle pauses, backchannels, and interruptions. For advanced delegation such as search and computer-use agents, it decouples dialogue from backg...
  </details>

- **2026-12-28** — Heliang Pu, Yeyi Chen, Yunpeng Xiong et al. — [Failure-Driven Flywheel](http://arxiv.org/abs/2612.46009v1)
  <details><summary>📄 Abstract</summary>
  A policy trained on synthetic demonstrations can fail at tasks the scripted expert completes, and one that succeeds in simulation can fail on the real robot. We trace such failures to three layers: the data the policy learns from, how it is trained, and how its actions are executed. Our entry (fmc3-no1) to RoboSynChallenge 2026 is a failure-driven flywheel: each turn evaluates the policy in the target environment, diagnoses its failures with LLM assistance, and revises the earliest layer that ca...
  </details>

- **2026-12-28** — Qian Ye, Xinlin Wang, Jianyu Wang et al. — [Can Large Language Models Directly Construct Neural Robot Policies?](http://arxiv.org/abs/2612.45610v1)
  <details><summary>📄 Abstract</summary>
  Can pretrained large language models (LLMs) use their computational knowledge to directly construct smaller neural policies that independently perform multiple robotic manipulation tasks? We introduce LAW (LLM Authors Weights), a method for constructing neural policies through weight-space programming (WSP). Given task instructions, admissible policy inputs, and access to a development environment, an LLM designs a network architecture and sets its parameters directly or through explicit rules. ...
  </details>

- **2026-12-28** — Jiaxin Yang, Zofie Christian, Pranay Thangeda et al. — [Agentic Interactive Real-to-Sim for Robotic Manipulation](http://arxiv.org/abs/2612.45572v1)
  <details><summary>📄 Abstract</summary>
  Images and video alone often fail to provide enough information to be able to faithfully recover a scene in its entirety, as occlusions hide geometry, and physical parameters such as mass and friction cannot be identified without interaction. Traditional active-perception methods select informative actions by maximizing expected information gain, which is intractable for the high-dimensional parameters of a full simulation. In this work, we examine whether frontier AI agents, drawing on common-s...
  </details>

- **2026-12-28** — Jiaxin Bai, Jiaxuan Xiong, Weizhi Fei et al. — [CodeWM-RL: Training a Small Language Model to Write Executable World Models from Verifier Feedback](http://arxiv.org/abs/2612.44518v2)
  <details><summary>📄 Abstract</summary>
  An executable world model is a program that simulates how an environment responds to actions, so that a planner can use it to act. We train small open models to write such programs from a short log of random play, but standard fine-tuning and reinforcement learning fall short for three reasons. First, exact replay of the log favors shortcut programs that ignore rare interactions such as picking up a key. Second, reinforcement learning improves the prediction of state changes but harms the predic...
  </details>

- **2026-12-28** — Jodi Durst, Jeremy Blackburn — [Provable Purchase: Verified Authorization and Evidence for Card Disputes](http://arxiv.org/abs/2612.45670v1)
  <details><summary>📄 Abstract</summary>
  By the time a chargeback reaches an acquirer, the purchase may be weeks old, and the merchant has a short window to explain what happened using records scattered across checkout, payment processing, fulfillment and customer service systems. Existing authentication, network protections and transaction records remain valuable; the remaining question is how those records connect to a verified principal, a valid delegation, current policy, the exact commercial instruction and attributable outcomes. ...
  </details>

- **2026-12-28** — Jeongwhan Choi, Jonghyeok Shin, Jongwoo Kim et al. — [Looping in Context: Node Classification with Looped Prior-Fitted Networks](http://arxiv.org/abs/2612.45524v1)
  <details><summary>📄 Abstract</summary>
  Prior-fitted networks (PFNs) for graphs classify nodes on arbitrary graphs in a single forward pass. However, how their predictions are formed across layers remains unclear. For tabular foundation models, mechanistic studies show that depth performs iterative refinement and that a single looped transformer block can recover a full-depth model. We investigate whether this holds for graphs, where each layer also performs one hop of propagation. Six mechanistic experiments on the 12-layer NodePFN a...
  </details>

- **2026-12-28** — Haopeng Li, Jingyu Xin, Jincheng Yu et al. — [Sol-Attn2: Unifying Attention Sparsification and Quantization for Efficient Video Generation](http://arxiv.org/abs/2612.45446v1)
  <details><summary>📄 Abstract</summary>
  Diffusion Transformers are the foundation of video generation, yet their inference efficiency is bottlenecked by quadratic attention over long sequences. Attention sparsification and quantization are primary acceleration levers, yet naively combining them on frontier Blackwell GPUs (e.g., B300) fails to compound speedups: once block sparsity and 4-bit matmuls slash compute time, latency is dominated by softmax overhead and I/O-heavy per-block key smoothing, which is essential for preserving quan...
  </details>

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

- **2026-12-27** — Hang Diao, Fan Zhang — [Beyond Warm Starts: When Does Better Discovery Translate into Better Self-Improvement?](http://arxiv.org/abs/2612.45398v1)
  <details><summary>📄 Abstract</summary>
  Evaluating self-improving agents by best-so-far candidates hides whether finite feedback can deploy discoveries or select useful parents. Under exact expressivity parity ($\mathcal{F}_{\mathcal{L}}=\mathcal{F}_0$) across ten multifidelity physics tasks, frozen-weight models (qwen4-max, deepseek-v4-pro) beat a strong classical rule (ARD-Var) in 21/32 two-round pools yet deployed gains in only 14/32 (Qwen, $-.00720$) and 11/32 (DeepSeek, $-.00760$) disjoint-start blocks. Invoking recursive macros ...
  </details>

- **2026-12-27** — Zhixuan Liu, Wenxuan Zhu, Yu Wu et al. — [SHED: Decoupling Parametric Knowledge from Agentic Capabilities in Large Language Models](http://arxiv.org/abs/2612.43735v2)
  <details><summary>📄 Abstract</summary>
  Coding agents can acquire facts on demand via retrieval and tools, yet still rely on model capacity to plan, interpret evidence, and act. We therefore ask: Can parametric knowledge be decoupled from agentic capabilities in LLMs? Probing and intervening on four sparse mixture-of-experts models, we find that factual recall and interactive execution partially dissociate across routed experts, whereas open-book reading shares QA-preferring experts and long prompts obscure short actions. We propose S...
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


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 784 |
| prompt-injection | 794 |
| memory-poisoning | 63 |
| tool-use-attack | 197 |
| backdoor | 624 |
| adversarial-attack | 720 |
| privacy-leakage | 4973 |
| steganography | 111 |
| misuse | 1517 |
| red-teaming | 175 |
| vulnerability | 4685 |
| defense | 4756 |
| alignment | 4412 |
| robustness | 4794 |
| watermark | 994 |
| unlearning | 156 |
| agent-safety | 74 |
| benchmark | 86 |
| survey | 535 |
| other | 13893 |

---

📚 **全部 44343 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-30 04:46:12*