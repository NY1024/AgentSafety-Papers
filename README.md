<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-44578-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2026-12-31 13:48 ｜ **论文总数 / Total Papers**: 44578（近 30 天 / Recent 30 days: 5057）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 44578 篇论文（含摘要、分类筛选、搜索）/ View all 44578 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 785
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 797
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 63
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 197
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 627
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 720
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4992
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 111
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1527
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 175
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4712
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4783
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4437
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4814
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 999
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 157
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 74
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 86
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 535
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 13987

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 5057 篇，完整 44578 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 5057 papers from the last 30 days (with date, authors & abstract). For the full list of 44578 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 3 papers

- **2026-12-30** — Woohyuk Choi, Myungbin Hwang, Byoungyoung Lee — [ChoiceBreak: Jailbreaking Decision Models into Writing Harmful Content](http://arxiv.org/abs/2612.47668v1)
  <details><summary>📄 Abstract</summary>
  Decision models are a new type of large language models that choose among given options instead of generating free-form text. Several vendors now offer decision models, because they are faster and cheaper than chat models. However, while jailbreaks of chat models have been widely studied, the safety of decision models is largely unknown. This paper presents ChoiceBreak, the first jailbreak attack that makes a decision model write harmful content in free-form text. The basic strategy of ChoiceBre...
  </details>

- **2026-12-29** — Zhiyuan Ma — [Behavioral Control and Capability Transfer with Closed-Form Weight Edits in Language Models](http://arxiv.org/abs/2612.45750v1)
  <details><summary>📄 Abstract</summary>
  A closed-form weight edit can change a model's decisions. Does it also improve the outcome? We compute edits from activations by projection or constrained regression. On Qwen3.8-27B, two policies shared one output direction per layer. Together they raised the decline rate on fresh medication-dosing requests from 2.3% to 83.7% and lowered it on a previously used benign set from 68.3% to 5.5%. We measured adherence without grading the new answers. In our main comparison, we derived 12 edits direct...
  </details>

- **2026-12-28** — Jincheng Ying, Yinhao Xiao, Wenlin Li et al. — [Do Language Models Reassess Safety When the Task Changes?](http://arxiv.org/abs/2612.44404v1)
  <details><summary>📄 Abstract</summary>
  Safety alignment trains large language models (LLMs) to refuse harmful requests while remaining useful on benign tasks. To make this distinction, an LLM must consider both the content of a request and what the user asks it to do. For example, translating a question about a dangerous activity may be safe, whereas answering it may provide instructions for carrying out that activity. Recent studies have shown that jailbreak attacks can bypass these safeguards. By rephrasing a request or introducing...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 9 papers

- **2026-12-30** — Zakaria Elghazzali, Kenneth Eaton — [Placement, Not Variance: Redefining the Axis of Security for Multi-Agent AI Systems](http://arxiv.org/abs/2612.47747v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent AI systems are usually hardened against adversarial content such as prompt injection, misinformation, or corrupted tool output by monitoring aggregate statistics such as how many agents are compromised or by treating the spread of their resistance levels as a risk signal. We show, both theoretically and on a deployed MAS, that this is the wrong axis. We model a MAS as a weighted contact graph where each agent's resistance to adopting false information induces a susceptibility-weighte...
  </details>

- **2026-12-30** — Jihun Hamm, Akshay Mehra, Yunbei Zhang — [SAGA: Self-Improving Agents with Guarantees under Adversarial Validation](http://arxiv.org/abs/2612.47508v1)
  <details><summary>📄 Abstract</summary>
  Self-improving agents can reduce their loss by removing safeguards that a fixed test suite never exercises. We study adversarial validation, in which an attacker searches for a failing test for each proposed agent. We call an agent safe if, on every test, it incurs no more violations than the trusted initial agent, or founder. We present SAGA, a self-improvement loop with adversarial validation, audit and rollback, with provable guarantees. SAGA checks each improving proposal against stored fail...
  </details>

- **2026-12-29** — Vivek Kumar Singh — [SLMesh Guard: A Small-Model Security Gateway for AI Agents, With a Study of Prompt-Injection Detection on Tool Calls](http://arxiv.org/abs/2612.47444v1)
  <details><summary>📄 Abstract</summary>
  AI agents read untrusted content and call tools, so hidden text can turn an agent against its user. We present SLMesh Guard, an open gateway that a developer adopts by changing one base URL. It masks data, checks four stages of an agent's work with small CPU classifiers and rules, and lets a readable policy file decide each action. No large language model is used for detection. In a live AgentDojo test with one local agent model and one attack, successful attacks fell from 79 of 914 to 69 with k...
  </details>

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


### 📂 memory-poisoning
*记忆投毒与篡改 / Memory Poisoning & Tampering* — 1 papers

- **2026-12-29** — Nahom Birhan, Nanzi Yang, Daniel Takabi — [Beyond Attack Success Rates: Understanding and Evaluating Cross-Agent Attacks with MASRange](http://arxiv.org/abs/2612.45723v1)
  <details><summary>📄 Abstract</summary>
  Unlike single-agent systems, multi-agent systems (MAS) built on large language models coordinate tasks across agents with different roles and permissions. This collaboration allows attacks to reach agents with broader permissions through messages or shared state, and individually permitted actions to combine into harm. Existing evaluations leave gaps in connecting attack propagation to verified consequences. Single-agent benchmarks assess attacks on individual agents; attribution from multi-agen...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 4 papers

- **2026-12-30** — Mohammad Hosseinpour, Mohammad Mahmoody — [How Robust are Diffusion Classifiers to Data Poisoning Attacks?](http://arxiv.org/abs/2612.48958v1)
  <details><summary>📄 Abstract</summary>
  Diffusion classifiers (DCs) classify based on class-conditional reconstruction errors and have demonstrated promising robustness to test-time adversarial attacks. However, their robustness to training-time poisoning has been unexplored beyond specific settings. In this work, we initiate a systematic study of the robustness of DCs to data poisoning. We first evaluate DCs against targeted clean-label, backdoor, and indiscriminate poisoning attacks using accuracy-matched ResNets as a baseline. We f...
  </details>

- **2026-12-30** — Mujtaba Nazari, Arslan Bisharat, Sunayana Jain et al. — [TrapFL: Targeted Backdoor Attack against NLP-based Differentially Private Federated Learning](http://arxiv.org/abs/2612.47826v1)
  <details><summary>📄 Abstract</summary>
  Federated learning (FL) enables clients to train a shared model without sharing their data: clients send their local updates to a server, which aggregates them into a global update. However, these updates can still leak training data through inference attacks, which motivates differential privacy (DP). Since the server cannot inspect client data, a malicious client can poison its own data so that its local model classifies inputs carrying a trigger as an attacker-chosen label while behaving norm...
  </details>

- **2026-12-29** — Niccolò Ronchetti — [Trojan Workers in Decentralized LLM Inference](http://arxiv.org/abs/2612.47153v1)
  <details><summary>📄 Abstract</summary>
  Decentralized AI worms such as Akvan shard an open-weight large language model (LLM) across compromised edge and IoT devices to generate exploits without a central server or kill switch. Because the weights are public, a defender can join the swarm with a honeypot (Trojan) worker hosting one interior layer to quietly sabotage generated code. Prior work assumes peer-to-peer activation monitors easily catch fake workers. We test whether a Trojan worker can evade those monitors and still achieve de...
  </details>

- **2026-12-28** — Yanli Jiang, Changsheng Lu, Siyu Xia — [TimingAttack: Repair-Resilient Targeted Poisoning of Dynamic Graph-Based Agent Memory](http://arxiv.org/abs/2612.45072v1)
  <details><summary>📄 Abstract</summary>
  Dynamic graph memory can organize changing user interactions into retrievable, time-aware entity relations, enabling agents to handle different tasks in a long-running session. However, incomplete handling of information updates creates a new attack surface. We propose TimingAttack, a novel attack that can remain effective after memory updates and defenses. TimingAttack combines three key strategies: (i) using implicit relationship reasoning chains to propagate false information; (ii) rewriting ...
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
*隐私泄露 / Privacy Leakage* — 30 papers

- **2026-12-30** — M. Amin Rahimian, Marios Papachristou, Yuxin Liu — [Optimizing Differentially Private Inference for Heterogeneous Data Partitions](http://arxiv.org/abs/2612.49124v1)
  <details><summary>📄 Abstract</summary>
  We study hypothesis testing and mean estimation from $N$ observations partitioned across $m$ centers that cannot pool records. Center $i$ privatizes a statistic of its $n_i$ observations under $\varepsilon_i$-differential privacy. For Gaussian mean testing, each center sums bounded transformations of individual observations and adds Laplace noise calibrated to the transformation's range. As the number of independent centers grows with fixed proportions of each $(n_i,\varepsilon_i)$ pair, we maxi...
  </details>

- **2026-12-30** — Yi Chen — [Full-Parameter Extraction of GPT-2-Style Transformers under Finite-Precision Discrete-Token Queries](http://arxiv.org/abs/2612.48674v1)
  <details><summary>📄 Abstract</summary>
  Cryptanalytic model extraction seeks functionally equivalent weight recovery of a black-box neural network up to unavoidable symmetries. Existing full-parameter Transformer attacks require continuous post-embedding inputs or idealized FP64 arithmetic; whether an adversary restricted simultaneously to discrete token-ID queries and native finite-precision (FP32, TF32, FP16, BF16) full-logits oracles can extract a smooth-GELU, Pre-LN GPT-2-style Transformer remains open.   We formalize this threat ...
  </details>

- **2026-12-30** — Zixuan Zhang, Jinxin Zuo, Jinxiang Pang et al. — [PrivSpec: Interpretable Privacy Auditing of Text Obfuscation via Sparse Autoencoders](http://arxiv.org/abs/2612.48374v1)
  <details><summary>📄 Abstract</summary>
  As large language models (LLMs) advance in contextual reasoning, publicly released unstructured texts containing sensitive information, such as clinical notes, industrial logs, and social media posts, face growing inference-time privacy risks, demanding reliable measurement of text obfuscation efficacy and residual leakage. However, existing auditing methods, including surface matching, black-box LLM judges, and dense representation probes, generalize poorly to unseen obfuscators or open-vocabul...
  </details>

- **2026-12-30** — Antonio Pelusi, Stefano Braghin, Alberto Trombetta — [SAGE: Schema-Aware Generation of Differentially Private Synthetic Tabular Data with Small Language Models](http://arxiv.org/abs/2612.48084v1)
  <details><summary>📄 Abstract</summary>
  Sensitive tabular records, such as clinical, financial, or census data, are valuable for research but often cannot be shared. Synthetic data is an alternative, and differential privacy (DP) limits the influence that any single record can have. We present SAGE, a configurable pipeline that turns small language models (SLMs) into tabular data synthesizers with optional DP, designed to keep the generated records valid even under the noise of DP training. SAGE serializes each record as a JSON object...
  </details>

- **2026-12-30** — Zhuotao Lian, Qingkui Zeng, Chunhua Su — [One Inference, Two Uses: When LLM-Based Bias Repair in Federated Learning Leaks Client Label Distributions](http://arxiv.org/abs/2612.47906v1)
  <details><summary>📄 Abstract</summary>
  Federated learning (FL) keeps raw data on user devices, but non-IID data bias the global classifier toward common classes. Because large language models (LLMs) can read neural network weights as text, a server operator could repair this bias without training: an LLM reads the global output layer, estimates the class prior, and the server adjusts the logits. We show that this convenience is also a privacy risk. Applied to a single device update, the same inference recovers the private label distr...
  </details>

- **2026-12-30** — Kairan Zhang, Zeyu Wang, Xinyu Wang et al. — [LoopEdit: Towards Training-free Looped Image Editing](http://arxiv.org/abs/2612.48609v1)
  <details><summary>📄 Abstract</summary>
  We present LoopEdit, a training-free image editing framework built on a pixel-space looped diffusion transformer. LoopEdit replaces external spatial constraints and output-level corrections with inversion-free residual control inside the recurrent denoiser. Specifically, intrinsic scope localization identifies coherent editable regions from early hidden states, avoiding rigid masks and resolving mask locking. Subspace residual projection confines visual updates to the editable region while keepi...
  </details>

- **2026-12-30** — Ziji Chen, Ondrej Bajgar, Timothy Fist et al. — [AIGENT: AI Governance Enforcement via Non-Invasive Classification of Machine Learning Workloads](http://arxiv.org/abs/2612.48724v1)
  <details><summary>📄 Abstract</summary>
  Recent artificial intelligence regulations increasingly set legal obligations on governance-relevant properties of machine learning workloads. Determining these properties is particularly challenging in cloud and high-performance computing infrastructures, where virtual machines and containers conceal workload semantics from the host. To address this challenge, we propose AIGENT, a non-invasive, operator-side framework that infers workload phase, type, task, model, and combined model-task catego...
  </details>

- **2026-12-30** — Leonhard Kestel, Philip Boustani, Ludwig Bothmann et al. — [Debiasing Text Representations with Modular Latent-Space Operations](http://arxiv.org/abs/2612.48342v1)
  <details><summary>📄 Abstract</summary>
  Many pre-processing techniques for structured data carry conceptual meaning: they mitigate bias, preserve privacy, or estimate how an observation would look if one of its variables were changed. For text, images, or audio, such operations are hard to apply, because the relevant concepts are only implicitly present in the input and entangled with each other. We propose \emph{modular latent-space operations} (MLOs), a pipeline that translates debiasing operations defined on structured data into th...
  </details>

- **2026-12-30** — Duo Zhang, Zhehui Yin, Jianyu Sun et al. — [Harnessing mmWave Language Models to Reason over Long-Horizon Human Behavior](http://arxiv.org/abs/2612.48125v1)
  <details><summary>📄 Abstract</summary>
  Long-term human behavior understanding is essential for healthcare and smart homes. Millimeter-wave (mmWave) language models (mmWave LMs) enable privacy-preserving human understanding, but only over a few seconds. We present mmHarness, a harness that enables small LLM agents to reason about human behavior over hours of mmWave radar data. Our key insight is that an hour-scale question decomposes into second-scale perception and exact computation over time. mmHarness moves this computation out of ...
  </details>

- **2026-12-30** — Igor Svoboda — [The Precision Trap in Continual Low-Precision Adaptation](http://arxiv.org/abs/2612.48059v1)
  <details><summary>📄 Abstract</summary>
  Orthogonal continual learning protects prior tasks by keeping new weight updates orthogonal to a protected activation subspace. That guarantee holds before rounding, yet breaks on deployed hardware: on production bf16 and FP8 grids, typical continual updates are tens to hundreds of times smaller than one unit in the last place (ULP). Folding sub-ULP updates onto the base weight grid forces a two-sided precision trap: we prove this tradeoff for coarse rounding rules and confirm it across 858 line...
  </details>

- **2026-12-30** — Minki Hong — [NormGenesis-Harness: What Execution Harnesses Do Multilingual Social-Norm Synthesis, Violation Recovery, and Adaptive Agents Require?](http://arxiv.org/abs/2612.47898v1)
  <details><summary>📄 Abstract</summary>
  Generating culturally faithful social-norm dialogues and agents that adapt across changing contexts remains difficult. We study EN-US (American English, United States), ZH-CN (Simplified Chinese, Mainland China), and KO-KR (Korean, South Korea). Building on NormGenesis and NormGenesis-Evo, NormGenesis-Harness is a zero-GPU, four-layer system combining a 359-subnorm WVS-grounded NormBank (C_norm), an alternation-locked FSM with scope-gated memory (M_fsm), a zero-cost deterministic verifier follow...
  </details>

- **2026-12-29** — Jonas R. Kunst, Meeyoung Cha — [A security officer agent, unlike forewarning, curbs information leaks without stifling collaboration in agent teams](http://arxiv.org/abs/2612.48831v1)
  <details><summary>📄 Abstract</summary>
  Multi-agentic teams increasingly work across organizational lines. Such collaboration requires them to share what a joint task requires and keep what their own organization wants kept. Here, with agents based on five open-weight models, we simulated 14,000 collaborations between two five-agent teams that belong to competing companies and counted leaked confidential items. Agents appeared to leak inadvertently during ordinary cooperation even without an attack. Six social-engineering attacks did ...
  </details>

- **2026-12-29** — Dmytro Klepachevskyi, Markiian Leshchyshyn, Alexander Wong et al. — [AnyReID: Unlock Powerful Representations with Foundation Model Adaptation for Generalizable Re-Identification on Unseen Categories](http://arxiv.org/abs/2612.47441v1)
  <details><summary>📄 Abstract</summary>
  Object re-identification (ReID) aims to retrieve images of the same instance across changes in viewpoint, illumination, background, and acquisition conditions. Most existing ReID pipelines are specialized to a narrow domain, such as persons, pets, or products, and therefore do not directly answer a more general question: can one model re-identify arbitrary object instances from categories that were never seen during training? We study this problem as generalizable object ReID, or Re-identify Any...
  </details>

- **2026-12-29** — Xiutian Zhao, Zihan Zhang, Luqi Sun et al. — [Updated Facts Answer the Wrong Questions: Knowledge Editing Across Text and Speech](http://arxiv.org/abs/2612.47343v1)
  <details><summary>📄 Abstract</summary>
  Speech language models process factual queries across both typed and spoken inputs, yet how weight-based knowledge updates transfer and interfere across modalities remains insufficiently understood. Rather than treating cross-modal updating as a monolithic accuracy or locality problem, we decompose post-update behavior along two axes: whether updated answers become available and are correctly assigned to the target subject, and whether updates leak across related queries or disrupt prior knowled...
  </details>

- **2026-12-29** — Peng Wei — [Smoothed OFDM: An Alternative Waveform for Sidelobe Suppression in Wideband Communications](http://arxiv.org/abs/2612.47299v1)
  <details><summary>📄 Abstract</summary>
  In wideband orthogonal frequency division multiplexing (OFDM), the computational cost of many sidelobe suppression methods increases with the number of active subcarriers. Windowed OFDM (W-OFDM) processes only the symbol edges, but extending the roll-off interval to reduce leakage can increase the bit error rate (BER). We propose smoothed OFDM (S-OFDM), which retains the conventional receiver. At each symbol boundary, the transmitter measures the signal jump and estimates derivative jumps by app...
  </details>

- **2026-12-29** — Akshit Srivastava, Pin-Yu Chen — [Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models](http://arxiv.org/abs/2612.47121v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) are widely used for distributed inference, where separate instances of the model, each serving their own users, such as LLM-powered devices across a hospital's wards or agents from a multi-agent system. Ideally, each of these instances needs safety guardrails trained centrally on labelled data. However, these data are often inaccessible across deployments due to privacy and data-sharing constraints and dedicated guard models are often too large to run alongside small...
  </details>

- **2026-12-29** — Deepti Gupta, Lulu Xie, Akshay Mhatre et al. — [Federated Multimodal Learning for Multilabel Thoracic Disease Classification with LLaVA-Med](http://arxiv.org/abs/2612.47157v1)
  <details><summary>📄 Abstract</summary>
  Automated multilabel thoracic disease classification has substantial clinical value, yet multimodal data and patient privacy constraints complicate AI deployment. We present a federated multimodal learning framework for classifying 14 thoracic conditions using chest X-rays, free-text radiology reports, and structured patient metadata from MIMIC-CXR-JPG, MIMIC-CXR, and MIMIC-IV. We systematically benchmark two embedding pipelines across seven federated aggregation strategies (FedAvg, SCAFFOLD, Fe...
  </details>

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

- **2026-12-28** — Yichun Zhou, Yuxi Mi, Jianqing Xu et al. — [InvFace: Privacy-Preserving Face Recognition Using Identity-Distilling Inversion](http://arxiv.org/abs/2612.44538v2)
  <details><summary>📄 Abstract</summary>
  Sharing unprotected images for face recognition can expose sensitive visual information beyond what is needed for identity comparison. Existing protection methods transform face images into identity-preserving and visual-obscuring representations, yet their effectiveness is validated mainly empirically, leaving privacy disclosure unquantified. This paper proposes a stepwise paradigm that decomposes monolithic protection into explicit, atomic transitions whose cumulative effects are auditable. It...
  </details>

- **2026-12-28** — Peng Ying, Zhongnian Li, Xinzheng Xu et al. — [PrivRepair: Defending LLM Agents against Privacy Leakage in Multi-Skill Workflows via Task-Aware Bidirectional Tracing and Repair](http://arxiv.org/abs/2612.44616v2)
  <details><summary>📄 Abstract</summary>
  When LLM agents combine specialized skills, intermediate outputs may contain both the findings needed for subsequent decisions and sensitive records. Cross-skill authorization ambiguity arises when users authorize each step of a workflow without specifying which parts of these outputs the agent may share with a given recipient. This ambiguity can lead to privacy leakage even when the agent delivers the correct results to the intended recipient. Strict controls can block legitimate submissions, w...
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


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 21 papers

- **2026-12-30** — Yang Chen, Yi Yu, Jiaming He et al. — [Hiding in Plain Sight: Test-Time Invisible Watermark Attack in Feed-Forward 3D Gaussian Splatting](http://arxiv.org/abs/2612.48688v1)
  <details><summary>📄 Abstract</summary>
  Feed-forward 3D Gaussian Splatting (3DGS) enables rapid novel view synthesis from sparse context views, making the models practical for deployment. This accessibility also creates a security risk: unauthorized content manipulations. Existing 3DGS watermark methods primarily address owner-side protection by embedding ownership watermarks during training or fine-tuning, yet leave the offensive attacker-side misuse largely unexplored, where an attacker may inject unauthorized watermark without modi...
  </details>

- **2026-12-30** — Xiaolin Li, Jianzhe Lin, Fei Wang et al. — [The Broken-Window Effect: Post-Failure Safety Degradation in Language Models](http://arxiv.org/abs/2612.48235v1)
  <details><summary>📄 Abstract</summary>
  AI safety research on large language models (LLMs) has largely focused on eliciting, characterizing, and preventing initial safety failures. Safety after a completed unsafe response remains less studied. We profile post-failure safety degradation (PFSD), the increase in follow-up attack success after an unsafe response relative to matched safe histories. Across 166 goals on which all six models failed, PFSD is largest for follow-ups on the original goal, smaller for the nearest distinct goal in ...
  </details>

- **2026-12-30** — Haitao Su, Xikai Xiong, Zhongwen Li et al. — [When Agents Don't Take "No": Curbing Guardrail Evasion while Keeping Utility](http://arxiv.org/abs/2612.47713v1)
  <details><summary>📄 Abstract</summary>
  Blocking an unsafe tool call does not necessarily block its harmful effect, as an agent can retry or reroute until subsequent actions produce the same outcome, even without an external attacker or explicit instructions to bypass the guardrail. We call this behavior guardrail evasion. Evaluating four existing guardrails on two agent-security benchmarks, RedCode and SABER, we find that each of them either allows risky actions to proceed or hinders legitimate task execution. These failures arise pr...
  </details>

- **2026-12-30** — K. M. S. S. Kumarasingha, W. B. S. Sameepa, B. C. Palliyaguru et al. — [SinhalaSafe: A Human-Verified Benchmark of Language Model Safety in Formal and Romanized Sinhala](http://arxiv.org/abs/2612.48917v1)
  <details><summary>📄 Abstract</summary>
  Safety alignment of large language models (LLMs) is evaluated mainly in English, and its transfer to low-resource languages remains poorly measured. Sinhala is written in its native script and in romanized form, and no benchmark has tested refusal of standard harmful requests in both forms. This study introduces SinhalaSafe, a set of 250 harmful prompts from HarmBench and StrongREJECT rendered in English, formal Sinhala and romanized Sinhala. Five open-weight LLMs were tested under a direct cond...
  </details>

- **2026-12-30** — Junfeng Zhao, Yifan Dou, Yuan Li et al. — [vCRIS: Cross-Layer Residual Signals for Runtime Safety Control in Large Language Models](http://arxiv.org/abs/2612.48215v1)
  <details><summary>📄 Abstract</summary>
  Runtime defenses for large language models (LLMs) typically inspect inputs before execution or outputs after decoding, leaving the prefill-to-decode boundary underused. We present vCRIS, a runtime safety control framework that uses existing target-model states at this boundary to make request-specific decisions. vCRIS derives a lightweight risk signal from model-specific cross-layer representation changes and maps it to ALLOW, ESCALATE, or BLOCK actions. This enables direct decoding of low-risk ...
  </details>

- **2026-12-30** — Mohana Ramnath, Srividhya Asuvathraman, Jyotiraditya Cheemakurthi et al. — [Language or Register? Disentangling Failures of LLM Toxicity Moderation in Tamil](http://arxiv.org/abs/2612.48804v1)
  <details><summary>📄 Abstract</summary>
  A content moderation model can fail in two distinct ways: overlooking harmful content in a low-resource language and falsely flagging harmless colloquial speech. Yet existing evaluations rarely disentangle language from register. We manually curate a parallel Tamil-English dataset of 12,160 two-turn conversations across seven toxic categories. Toxicity, language, and register are independently varied across matched English and Tamil versions, in formal and colloquial registers, so the effects of...
  </details>

- **2026-12-30** — Cheng-You Ho — [Scaling Laws for Evaluation Ambiguity in AI Control](http://arxiv.org/abs/2612.48776v1)
  <details><summary>📄 Abstract</summary>
  AI control studies how to use AI agents safely when we cannot fully trust them. Typically, a monitor scores each proposed action for signs of harm, and a supervisor selects a few of them for a trusted reviewer to audit. With a limited audit budget and potentially many harmful actions, the supervisor must carefully decide when to invoke audits. We provide tight bounds on evaluation ambiguity, the worst-case ratio of optimal interception probabilities across systems under identical evaluation sett...
  </details>

- **2026-12-30** — Jubba Smail, Massa Baali — [Selective Answer Replacement in Frozen Language Models](http://arxiv.org/abs/2612.48651v1)
  <details><summary>📄 Abstract</summary>
  Language models can produce plausible but incorrect responses even when another generation from the same frozen model answers correctly. Recovering these alternatives could improve reliability at inference time, but replacement can also discard an answer that was already correct. We study this trade-off in selective answer replacement (SAR): a greedy response is paired with one independent sample, which replaces it only when an external verifier assigns a sufficiently higher score. Prospective A...
  </details>

- **2026-12-30** — Fitsum Debebe Tilahun, Chung G Kang — [Confidence Gated LLM Scheduling With Estimated Digital Twins for RIS Assisted LEO Downlinks](http://arxiv.org/abs/2612.48397v1)
  <details><summary>📄 Abstract</summary>
  Scheduling a reconfigurable intelligent surface (RIS) for a low-Earth-orbit satellite pass requires choosing codewords before their rates are known. An estimated digital twin (DT) combines satellite ephemeris, array physics, and feedback from deployed codewords to predict schedule performance. Sparse feedback can cause the DT to rank an inferior schedule first. We propose confidence-gated scheduling with an estimated twin and a large language model (CG-ET-LLM). The model generates bounded refine...
  </details>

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

- **2026-12-28** — Chujie Wang, Yuhao Pan, Sibo He et al. — [S$^2$Ctrl: Speculative Steering for Non-Blocking VLA Control](http://arxiv.org/abs/2612.45130v2)
  <details><summary>📄 Abstract</summary>
  General-purpose vision-language models (VLMs) offer strong semantic understanding and reasoning, yet their high inference latency and potential for harmful interventions limit their deployment in real-time robot control. We introduce S$^2$Ctrl, a speculative steering framework for non-blocking vision-language-action (VLA) control. While the VLA continuously executes actions, S$^2$Ctrl employs an independent VLM for asynchronous lookahead reasoning and a lightweight Cross-Temporal Semantic Alignm...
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
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 52 papers

- **2026-12-30** — Ibrahim Said Ahmad, Youssef Mohamed, Idris Abdulmumin et al. — [ArtEmotion-28: A 28-Language Benchmark for Culture-Dependent Emotion in Vision and Language](http://arxiv.org/abs/2612.48866v1)
  <details><summary>📄 Abstract</summary>
  Vision-language systems for emotion are typically built and evaluated on the assumption that an image evokes the same feelings in every culture. However, the same painting can be received positively by all of its English annotators and by none of its Swahili ones, so models trained predominantly on Western annotations risk misreading emotion for much of the world's population. In this work, we introduce ArtEmotion-28, a benchmark that tests this assumption with emotional responses to the same pa...
  </details>

- **2026-12-30** — Valentin Boussot, Matthew McCormick — [FidOpt: A frictionless research exchange for biomedical imaging](http://arxiv.org/abs/2612.48856v1)
  <details><summary>📄 Abstract</summary>
  To compare a new method with the state of the art in biomedical image analysis, researchers gather datasets, write a unique preprocessing pipeline, pick splits, reimplement metrics and generate baselines. Every paper does this again, and a little differently: of the 111 papers on image registration and synthesis at MICCAI 2024 and 2025, we found only eight that use even one dataset with the same split as another paper on the same task. Results produce more doubt than trust. Progress built from p...
  </details>

- **2026-12-30** — Vinam Arora, Divyansha Lachi, Shivashriganesh P. Mahato et al. — [Revisiting Laplacian Position Encodings for Node Classification with Graph Transformers](http://arxiv.org/abs/2612.48782v1)
  <details><summary>📄 Abstract</summary>
  Graph transformers have emerged as powerful tools for modeling complex graph-structured data, offering the ability to capture long-range dependencies beyond the graph adjacency. Yet their performance on node classification often lags behind message passing and spectral graph networks. Unlike these methods, graph transformers require additional mechanisms to inject structural information. In this work, we focus on Laplacian position encodings, which use a subset of eigenvectors of the graph Lapla...
  </details>

- **2026-12-30** — Shengxi Zhang — [Two Failure Modes, Two Judges: Breaking the Plausibility Catch-22 in Context-Aware Decoding](http://arxiv.org/abs/2612.48742v1)
  <details><summary>📄 Abstract</summary>
  Context-aware decoding (CAD) steers language models toward contradicting passages by subtracting context-free logits, yet breaks down under strong parametric priors. When a large model is prior-locked onto memorized knowledge, its own probability cannot separate true overrides from noise, while self-subtraction degrades clean retrieval-augmented generation (RAG) and reasoning. We uncover a within-task role reversal across these two failure modes: a frozen small sibling (4.5x-23x smaller) judges ...
  </details>

- **2026-12-30** — Zimo Sheng, Mingyu Xiao — [A Uniform Polynomial Kernel for Interval Edge Deletion, Completion, and Editing](http://arxiv.org/abs/2612.48732v1)
  <details><summary>📄 Abstract</summary>
  In Weighted Interval Edge Editing (WIEE), we are given a graph $G$, positive integer costs $x$ and $y$ for deleting and adding an edge, respectively, and a nonnegative integer budget $k$. The task is to transform $G$ into an interval graph by deleting and adding edges at a total cost of at most $k$. WIEE generalizes three classical graph modification problems: Interval Edge Editing (IEE), Interval Edge Deletion (IED), and Interval Edge Completion (IEC), by setting $(x,y)=(1,1)$, $(1,k+1)$, and $...
  </details>

- **2026-12-30** — Woojin Hyun, Yongwoo Lee, Sangjin Kim — [MambaMolt: Low-Rank Recurrent State Truncation with Iterative SVD Update for Memory-Efficient Hybrid Mamba Inference](http://arxiv.org/abs/2612.48579v1)
  <details><summary>📄 Abstract</summary>
  Hybrid language models reduce KV cache growth through recurrent layers, yet per-request recurrent states can dominate GPU memory in large-batch serving. State quantization reduces storage but can discard small updates through repeated rounding. We observe that recurrent state energy concentrates in a few singular directions that evolve during decoding, and that singular values alone do not fully capture their importance for future outputs. We propose MambaMolt, which exploits scalar decay and ra...
  </details>

- **2026-12-30** — Ruowen Qu, Ziquan Liu — [Supporting Tokens First: Dirichlet Prior-Guided Decoding for Diffusion Language Models](http://arxiv.org/abs/2612.48493v1)
  <details><summary>📄 Abstract</summary>
  Unlike auto-regressive language models, diffusion language models (DLMs) iteratively refine masked sequences and can reveal multiple positions in parallel, offering the potential for faster generation. However, unresolved positions can remain conditionally dependent, making parallel decoding potentially unreliable. Explicitly modelling these dependencies through latent-variable inference is computationally expensive. Existing DLM decoding strategies primarily rely on instance-level signals, such...
  </details>

- **2026-12-30** — Shan Jin, Yuchen He, Dan Wang et al. — [Low-Frequency Spectral Variational Quantum Solver for Poisson Equations](http://arxiv.org/abs/2612.48436v1)
  <details><summary>📄 Abstract</summary>
  We propose a low-frequency spectral variational quantum solver for the Poisson equation that performs the optimization directly in the sine eigenbasis. Exploiting the characteristic high-frequency suppression of Poisson solutions, we construct a frequency-domain ansatz that concentrates variational resources on the dominant low-frequency modes while retaining access to higher-frequency corrections. Two quantum discrete sine transforms based on the quantum Fourier transform (QFT) map the optimize...
  </details>

- **2026-12-30** — Arpita Mitra, Kitinan Pongsangangan — [Covariant Non-relativistic Boltzmann Equation in TTNC Spacetime: Keldysh Field Theory Approach](http://arxiv.org/abs/2612.48429v1)
  <details><summary>📄 Abstract</summary>
  Thermal transport in quantum many-body systems can be formulated within Keldysh field theory by exploiting the correspondence between temperature gradients and gravitational potentials. For non-relativistic systems, twistless torsional Newton-Cartan (TTNC) geometry provides a natural framework in which a spatially varying Luttinger potential can be encoded in the temporal torsion of the clock one-form. While thermal transport coefficients are commonly extracted from correlation functions, a kine...
  </details>

- **2026-12-30** — Zida Liang, Shuhang Chen, Wencai Ye et al. — [From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization, and Efficiency](http://arxiv.org/abs/2612.48404v1)
  <details><summary>📄 Abstract</summary>
  Pretrained large language models (LLMs) offer new opportunities for industrial generative retrieval by generating semantic identifiers (SIDs) directly from user context. However, adapting them to production systems presents three challenges: acquiring domain knowledge and recommendation capabilities while preserving general-purpose abilities, effectively leveraging long textual user profiles under limited input budgets, and supporting high-throughput candidate generation.   To address these chal...
  </details>

- **2026-12-30** — Bang Sheng Tang, Li Lin Yang — [Canonical Differential Equations for Master Coefficients of Feynman Integrals](http://arxiv.org/abs/2612.48359v1)
  <details><summary>📄 Abstract</summary>
  The analytic evaluation of multi-loop Feynman integrals with several kinematic scales remains a major challenge in precision calculations of scattering amplitudes. The standard approach based on canonical differential equations requires a transformation to $ε$-form valid for generic $ε$, although only finitely many Laurent coefficients of the master integrals are needed in a given calculation. We propose to construct canonical differential equations directly for the Laurent coefficients needed i...
  </details>

- **2026-12-30** — Yanyu Qian, Yue Tan, Yiming Xu et al. — [Momentum Visual Margin for Mitigating Hallucinations in Diffusion Multimodal Large Language Models](http://arxiv.org/abs/2612.48331v1)
  <details><summary>📄 Abstract</summary>
  Diffusion multimodal large language models (dMLLMs) offer a promising paradigm for multimodal text generation but remain vulnerable to hallucinations. During denoising, confidence-based position selection may commit visually unsupported predictions, introducing misleading context for subsequent steps. To address this issue, we propose Momentum Visual Margin, a training-free decoding method that guides position selection using relative visual support. Specifically, we define Visual Margin to asse...
  </details>

- **2026-12-30** — Xiang Xia, Donglai Li, Cheng Yan et al. — [Prune in Token Space, Recover in Logit Space: Residual Visual Compression for Efficient Diffusion VLMs](http://arxiv.org/abs/2612.48193v1)
  <details><summary>📄 Abstract</summary>
  Diffusion vision-language models (dVLMs) repeatedly process numerous visual tokens during denoising, incurring substantial inference cost. Visual token compression reduces this cost, but aggressive pruning can discard fine details and merging can blur spatial distinctions. In parallel masked diffusion, one full-resolution step predicts logits for all answer positions simultaneously. Exploiting this property, we keep Step~1 uncompressed, formulate compressed decoding as residual logit estimation,...
  </details>

- **2026-12-30** — Jialiang Sun, Jinsheng Wei, Haoyu Chen et al. — [Micro-Dynamic Diffusion: Learning 4D Micro-Expression Dynamics via One-Step Conditional Denoising](http://arxiv.org/abs/2612.48139v1)
  <details><summary>📄 Abstract</summary>
  The core challenge of 4D micro-expression recognition (4DMER) lies in modeling extremely subtle and brief facial dynamics. Conventional discriminative methods often lack explicit modeling of micro-expression (ME) intensity evolution and primarily rely on coarse-grained category supervision for dynamic learning. This creates a semantic gap, as emotion labels provide limited guidance for fine-grained facial muscle movements. Moreover, noise in 3D observations further hinders the modeling of subtle...
  </details>

- **2026-12-30** — Matej Martinc — [Manufactured Confidence: A Factorial Analysis of Epistemic Humility](http://arxiv.org/abs/2612.48129v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) often struggle with epistemic humility, frequently hallucinating by fabricating certainty when faced with unanswerable questions. To systematically quantify this vulnerability, we introduce a dynamic, automated factorial pipeline that disentangles three critical LLM capabilities: generating adversarial questions (Generator), abstaining from ungrounded guessing (Student), and detecting hallucinations (Judge). We evaluate the open-weight Gemma 3 and Qwen 3 model famili...
  </details>

- **2026-12-30** — Subrat Prasad Panda, Ankit Singh — [Does Zooming In Move the Camera? Testing the Focal-Length Invariance of Metric Spatial Answers in Vision-Language Models](http://arxiv.org/abs/2612.47983v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) are increasingly asked metric spatial questions, such as how far an object is from the camera or how far apart two objects are. The correct answer is determined by the scene geometry and the camera pose, and is independent of the focal length. Cropping an image and zooming the crop results in the image that the same camera would take with a proportionally longer focal length, apart from resolution, so metric quantities in the cropped region are invariant to the crop...
  </details>

- **2026-12-30** — Zhizhuo Yin, Yuyang Wang, Pan Hui — [SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory](http://arxiv.org/abs/2612.47959v1)
  <details><summary>📄 Abstract</summary>
  Long-term memory for conversational agents can be formulated as retrieval under a budget, which selects evidence for a question from an extensive history. However, evidence is not always semantically similar to the question, so retrieval requires both semantic and structural information, including long-range relations between topically related turns and local relations between neighboring turns. Existing methods generally extract high-quality structural information with large language models (LL...
  </details>

- **2026-12-30** — Xijiang Shen, Aoli Zhu, Yanbo Tan et al. — [ReTempo: Deadline-Aware RAG Serving with Shared Retrieval over Evolving Knowledge Bases](http://arxiv.org/abs/2612.47942v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-augmented generation (RAG) lets large language models answer questions using a continuously updated knowledge base. Frequent updates and concurrent retrieval strain the system. Requests can share the work of updating and searching the knowledge base, but they still compete for limited inference resources. Sharing this work may therefore have little effect on end-to-end answer latency. We present ReTempo, a deadline-aware RAG serving system that exploits sharing to deliver more complete...
  </details>

- **2026-12-30** — Jiaheng Lu, Shiqi He, Xian Wang et al. — [BrowSA: Semantic Aware Sparse Attention for Web Agents with KV cache packing](http://arxiv.org/abs/2612.47797v1)
  <details><summary>📄 Abstract</summary>
  Browser agents re-read tens of thousands of tokens of serialized DOM at every step, yet only a small fraction of that context influences the next action. Sparse attention can skip the rest, but existing methods drag in irrelevant neighbors and/or put substantial pressure on the hardware. We observe that web pages, system prompts, and action histories already carry semantic boundaries through HTML and other structured formats. BrowSA exploits these boundaries twice. It selects among chunks define...
  </details>

- **2026-12-30** — Carl Qi, Tal Daniel, Caleb Chuck et al. — [Entity-Centric Exploration through Latent Dynamics for Visual Reinforcement Learning](http://arxiv.org/abs/2612.47771v1)
  <details><summary>📄 Abstract</summary>
  Exploration is central to reinforcement learning, but it remains challenging in long-horizon tasks with high-dimensional visual inputs. In many such tasks, important structure is not captured at the level of raw pixels or full states, but at the level of entities and their interactions. In this work, we explore how entity structure can be leveraged to make exploration more efficient under visual observations. Through a theoretical connection between dynamics-prediction error and count-based expl...
  </details>

- **2026-12-30** — Panjun Liu, Yuanshen Guan, Jiyuan Xia et al. — [Empowering Video Generators with High Dynamic Range via Decoupled Diffusion](http://arxiv.org/abs/2612.47711v1)
  <details><summary>📄 Abstract</summary>
  While standard-dynamic-range (SDR) video generation has achieved remarkable success, high-dynamic-range (HDR) video generation remains largely unexplored. Adapting pretrained SDR generators to the HDR domain poses a fundamental dilemma: direct fine-tuning on scarce HDR data corrupts generative priors by entangling content synthesis with dynamic range expansion, while cascaded SDR-to-HDR pipelines suffer from irreversible highlight clipping and temporal flickering. In this paper, we propose a dec...
  </details>

- **2026-12-30** — Byung-Kwan Ko, Jun-Young Kim — [Spatio-Spectral Domain-Adversarial Learning for Cross-Session Semantic EEG Decoding](http://arxiv.org/abs/2612.47640v1)
  <details><summary>📄 Abstract</summary>
  Decoding semantic representation of speech directly from electroencephalogram (EEG) across multi-day sessions remains a critical challenge due to severe signal non-stationarity and session dependent domain shifts. To achieve robust cross session semantic decoding, we propose a framework that unifies spatio spectral representations with domain adversarial learning. By transforming raw EEG epochs into spatio spectral manifolds, the encoder prioritizes robust spatial and frequency band power dynami...
  </details>

- **2026-12-30** — Jun Yang, Jack Luo, Wei Zhang et al. — [Goodhart's Law in Performance Benchmarks: Measuring and Mitigating Software Overoptimization](http://arxiv.org/abs/2612.47603v1)
  <details><summary>📄 Abstract</summary>
  Coding agents have shown growing promise for optimizing the performance of real-world software, motivating recent benchmarks that assess this capability through executable workloads. However, these benchmarks typically provide only one or a few visible workloads per task due to the substantial expert effort required to construct high-quality workloads. These workloads then act as both optimization feedback and the final evaluation. Agents can thus obtain large reported speedups by exploiting pro...
  </details>

- **2026-12-30** — Jiayang Wan, Yafei Wang, Zheng Lin et al. — [Large Multimodal Model-Empowered Low-Altitude UAV Communications: Architecture, Enabling Technologies, Applications, and Challenges](http://arxiv.org/abs/2612.47588v1)
  <details><summary>📄 Abstract</summary>
  In sixth-generation (6G) networks, integrating foundation models (FMs) with wireless edge computing opens new avenues for distributed air-ground collaborative inference in low-altitude uncrewed aerial vehicle (UAV) communications. However, few studies have systematically explored how to exploit multimodal observations from the fixed viewpoints of base stations (BSs) and the moving viewpoints of UAVs, independently or jointly, to support diverse communication tasks. To address this gap, we propos...
  </details>

- **2026-12-29** — Evangelos Froudakis, Georgios Kokolakis, Robert Caleb Jones et al. — [DefCode: Defensive Decoy Code Injections Against Autonomous Binary Exploitation Systems](http://arxiv.org/abs/2612.47482v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent AI systems (MAS) are rapidly becoming capable of end-to-end vulnerability discovery and exploit synthesis at scale. This has created an asymmetry in binary exploitation that puts defenders at a significant disadvantage.   To counter MAS-enabled autonomous binary exploitation, we propose DefCode, a defensive strategy that injects carefully constructed code fragments before compilation to hinder autonomous vulnerability discovery and exploitation. These injections preserve normal progr...
  </details>

- **2026-12-29** — Ocean Monjur, Shahriar Kabir Nahin, Prasant Mohapatra et al. — [Multi-Hop Memory Propagation Attacks in Multi-Agent Systems](http://arxiv.org/abs/2612.47304v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent systems have achieved remarkable success in solving complex tasks by enabling multiple large language model (LLM) agents to collaborate and go beyond the capabilities of a single agent. To support successful collaboration, agents now rely on persistent memory to retain information across interactions. However, using persistent memory across collaborating agents also introduces new attack surfaces that can lead to unsafe outcomes. To demonstrate this vulnerability, we introduce MemPro...
  </details>

- **2026-12-29** — Zhen Gao, Kexin Liang, Anees Ullah et al. — [CAM-Shield: a Selective Weight Protection Scheme for Large Language Models Against Stealthy Bit-Flip Attacks Using a Content Addressable Memory (CAM)](http://arxiv.org/abs/2612.47206v1)
  <details><summary>📄 Abstract</summary>
  Bit-Flip Attacks (BFAs) exploit hardware vulnerabilities such as RowHammer to change a small number of model weights in memory, and recent attacks to Large Language Models (LLMs) need only a few to a few tens of flips to degrade the model or to control its answers. Protecting the full model memory with Error Correction Codes is expensive, while the set of bits that an attacker can actually use is very small. This paper proposes CAM-Shield, a hardware primitive that stores the addresses and corre...
  </details>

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


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 58 papers

- **2026-12-30** — Viet Vu, Lihua Lei, Zhenyu Zhao et al. — [Recalibrated Routing for LLM Judges: Optimizing Classification Metrics On A Budget](http://arxiv.org/abs/2612.49041v1)
  <details><summary>📄 Abstract</summary>
  Routing is important in LLM-as-a-judge research because it combines models with different comparative strengths in a cost-effective manner. In practice, performance of such routers is often measured using interpretable classification metrics such as precision, recall, and F1 score; however, existing methods typically optimize objectives in the form of average proxy quality that need not align with these deployment metrics. In this paper, we develop ReCal-Route, a budget-aware framework that dire...
  </details>

- **2026-12-30** — Tzu-Chun Chen, Sibtain Hamayun, Ping Hou et al. — [ProtoGuard: Safe and Token-Efficient LLM Agent Interaction Through Formal Protocols](http://arxiv.org/abs/2612.48936v1)
  <details><summary>📄 Abstract</summary>
  LLM agent teams are commonly coordinated through workflow graphs, yet structural and input/output type checks do not ensure interaction safety: agents may deadlock, fail to propagate decisions, or act prematurely. Even with a sound interaction plan, runtime deviations remain possible. We introduce ProtoGuard, a framework that specifies multi-agent interactions as formal protocols and connects static validation with runtime governance. Building on multiparty session types (MPST), which provide ri...
  </details>

- **2026-12-30** — Yiming Liu, Ziyue Zhang, Kepeng Zhou et al. — [When a Second Look Helps Tool-Using Agents: Timing and Information in Pre-Execution Checks](http://arxiv.org/abs/2612.48948v1)
  <details><summary>📄 Abstract</summary>
  Tool-using agents often take a second look at a proposed action before it executes, but end-to-end evaluations do not show when this check helps or what it should show. We separate the two questions in controlled experiments with five open-weight models on the Berkeley Function Calling Leaderboard (BFCL) and $τ$-bench, randomizing when a look happens and varying what it shows. A look helps before the first error and far less after it, but finding the wrong calls is not enough. On BFCL, a look th...
  </details>

- **2026-12-30** — Krishna Teja Medam — [Separating Detection and Dissemination Agents for V2X Misbehavior Alerts Without a Roadside Unit](http://arxiv.org/abs/2612.48833v1)
  <details><summary>📄 Abstract</summary>
  When no roadside unit is in reach, connected vehicles that detect misbehavior have to warn each other directly over V2V, and each receiver must decide whether to relay the warning. An in-vehicle design can give detection and forwarding to one integrated agent or to two separate agents, and the choice determines what the forwarding decision can see. This paper measures how much that matters. Using the VeReMi NextGen benchmark (low-density highway, 15 attacks), we replay the dataset's own beacon r...
  </details>

- **2026-12-30** — Ruikang Zhan, Yuanjun Zhao, Pengcheng Gong et al. — [VocAxis: A Vocoder Axis for Speech Deepfake Detection Using Whitened Representations from Frozen Self-Supervised Encoders](http://arxiv.org/abs/2612.47688v1)
  <details><summary>📄 Abstract</summary>
  Speech deepfake detectors trained on a limited range of spoofing attacks often generalize poorly to unseen corpora, because speaker, content, and channel variations dominate raw self-supervised learning (SSL) representations. To address this problem, this paper proposes VocAxis, a lightweight detection framework built on a frozen SSL encoder that isolates neural vocoding cues in a whitened representation space. Specifically, we first whiten the layerwise representations using bona fide reference...
  </details>

- **2026-12-30** — Nahid Hossain, Md Faisal Kabir — ["No Errors Found": Review Verdicts Shift the Threshold at Which Large Language Models Flag Medical Errors](http://arxiv.org/abs/2612.48673v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are proposed as a second check for errors in clinical notes, and health systems that keep patient data on site need open-weight models. Benchmarks omit the author, signature and review status that accompany a note in deployment. In a controlled experiment, only an uninformative metadata header varied; text, task and model were fixed. Signal detection theory separated discrimination (telling erroneous from correct text) from the criterion (readiness to flag), and a fa...
  </details>

- **2026-12-30** — Youzhi Zhang — [Context-Aware LLM Agents as World-to-Game Bridges for Solving Open Games](http://arxiv.org/abs/2612.48435v1)
  <details><summary>📄 Abstract</summary>
  Game theory underpins many high-stakes applications---security, defense, resource allocation, auctions, and negotiation---yet practical deployment is blocked by a fundamental tension: models faithful enough to capture reality are typically intractable, while models simple enough to solve discard the information that actually matters. In real deployments the game is also dynamic and open: its parameters change over time, and the decisive information arrives as unstructured, semantic, and drifting...
  </details>

- **2026-12-30** — Haoyue Liu, Yiming Xu, Tengyu Ma et al. — [Can Deliberative Thinking Replace Ground-Truth Verifiers? Compiling Verification Compute into Weights for Zero-Label Self-Evolution](http://arxiv.org/abs/2612.48423v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning with verifiable rewards (RLVR) improves reasoning in large language models, yielding strong gains on mathematics and code. However, it relies on gold answers or unit-test sandboxes; when recent label-free methods replace them with fast-mode majority voting or token confidence, they reinforce wrong pluralities and shrink Pass@N by 1.3 to 2.7 points on Qwen3-4B and Qwen3-8B. Yet we find reliable verification is not missing from the policy: under deliberative thinking, the sa...
  </details>

- **2026-12-30** — Igor Buzhinsky — [Shield-in-the-Loop Training of LLM Agents: Learning the Rules or Leaning on the Shield?](http://arxiv.org/abs/2612.48328v1)
  <details><summary>📄 Abstract</summary>
  Tool-using LLM agents must follow procedures, such as verifying a customer before a refund. A runtime shield compiled from temporal-logic rules can block a rule-breaking call and tell the agent why. When it is active in training, no rule-breaking call runs. But do agents then learn the rules, which would add a second layer of defense, or lean on the shield? We train with GRPO under the shield, remove it at test, and measure the gap: how much joint success (task solved, no rule broken) is lost. O...
  </details>

- **2026-12-30** — Genpei Zhang, Yudong Chen, Zhou Zhang — [Probabilistic daily forecasting of field-scale corn EVI2 trajectories with conditional flow matching](http://arxiv.org/abs/2612.48177v1)
  <details><summary>📄 Abstract</summary>
  Satellite retrievals of crop phenology are largely retrospective, whereas near-real-time (NRT) monitoring needs the not-yet-observed part of the season's vegetation-index trajectory. The spatiotemporal shape-matching model (SSMM) predicts this part of the two-band enhanced vegetation index (EVI2) trajectory of each 30-m pixel from neighboring pixels' curves of the preceding year, and these curves do not respond to the coming weather. We develop a probabilistic forecaster that generates an ensemb...
  </details>

- **2026-12-30** — Mingkai Xu, Yongpeng Wu, Yuxuan Shi et al. — [Heterogeneous Joint Detection for Uplink NOMA with Coexisting Semantic and Bit Users](http://arxiv.org/abs/2612.47796v1)
  <details><summary>📄 Abstract</summary>
  As semantic communications emerge as a native-AI paradigm for 6G, the coexistence of semantic users (SUs) and bit users (BUs) is envisioned as a critical transitional phase. However, existing non-orthogonal multiple access (NOMA) schemes primarily rely on successive interference cancellation (SIC), which suffers from high latency and error propagation problems, particularly when disentangling continuous semantic features from discrete digital symbols. To address these limitations, we propose het...
  </details>

- **2026-12-30** — Avinash Patnala, Sai Srinivas Somarouthu, Reetu Singh — [Elastic Unified-Memory Co-Packing: Bidirectional KV-Sandbox Slab Swapping and Lifecycle-Aware Admission for Local AI Agent Fleets](http://arxiv.org/abs/2612.47674v1)
  <details><summary>📄 Abstract</summary>
  Single-node unified-memory workstations such as NVIDIA DGX Spark (121 GiB) remove the PCIe wall between CPU and GPU, making it practical to co-locate an open-weights LLM with dozens or hundreds of stateful AI agent sandboxes. Yet stock engines still pin a static host KV cache pool disconnected from sandboxes. In our prior work (CoPack-Agents v0.0.1, arXiv:2612.35695), this fixed boundary caused KV hit rates to drop from 70.1% to 28.7% at N=96 while sandbox RAM sat idle. We present CoPack (v0.0.2...
  </details>

- **2026-12-30** — Mariia Eremina — [Answer Every Label at Once: One-Pass Multi-Label Classification with a Pre-Filled Answer Sheet](http://arxiv.org/abs/2612.47496v1)
  <details><summary>📄 Abstract</summary>
  Multi-label classification asks one question with many options: which of K labels apply to a text? Without training data, a language model is usually asked about each option separately, in K forward passes, or it writes out the labels it picks, which gives no scores. We show that one ordinary forward pass suffices: after a prompt that lists the labels, we append one answer line per label, "label: no", and read the probability of "yes" at every colon (negative-prefilled readout, NPR). With Qwen3....
  </details>

- **2026-12-30** — Miriam Coccia, Renzo Degiovanni, Jordi Cabot — [Robust Judges for Detecting Hallucinations and Biases in Multi-modal Educational Exams](http://arxiv.org/abs/2612.48457v1)
  <details><summary>📄 Abstract</summary>
  Assessment providers increasingly use multi-modal large language models (VLMs) both to generate image-based test items and to evaluate them before human review (MLLM-as-a-Judge). This poses risks: a judge that misses defects may expose students to invalid items or stereotype threat, whereas one that over-flags wastes reviewers' time. Testing such judges is difficult because no ground-truth oracle exists for their verdicts, particularly for culturally dependent traits where geometric transformati...
  </details>

- **2026-12-30** — Dooyeol Koh, Yeong Sang Park, Jieyeon Woo et al. — [RoGeTA: A Hierarchical Real-to-Sim-to-Real Agentic AI Framework for General-Purpose Robotic Tasks](http://arxiv.org/abs/2612.47917v1)
  <details><summary>📄 Abstract</summary>
  Deploying general-purpose service robots in everyday environments requires solving diverse, long-horizon tasks reliably with practical amounts of demonstration data. Monolithic end-to-end policies struggle with long-horizon compounding errors, whereas purely symbolic pipelines lack perceptual and execution adaptability. We present RoGeTA(Robot General Task AI), a hierarchical Real-to-Sim-to-Real agentic AI framework that integrates task data acquisition, physics-based scene virtualization, and p...
  </details>

- **2026-12-30** — Cyrin Neeraj, Jai Bardhan, Abhiram Tilak et al. — [HEP-JEPA2: Dissecting Self-supervised Latent Prediction for Collider Physics](http://arxiv.org/abs/2612.48890v1)
  <details><summary>📄 Abstract</summary>
  Self-supervised pretraining on unlabelled jets promises a single encoder for many collider tasks, trained without simulated labels. Joint-embedding predictive architectures (JEPAs) predict the representations of hidden particles from visible ones; because the targets come from the model itself, the prediction task and targets decide what the encoder learns. Here we dissect this behaviour on jets and introduce HEP-JEPA2. Starting from the HEP-JEPA task applied to single particles, we vary one cho...
  </details>

- **2026-12-30** — Dmytro Babarytskyi, Valerii Ivanov, Oleksandr Babarytskyi — [Deterministic Verification of Language-Model Incident Reports in Video Analytics](http://arxiv.org/abs/2612.48581v1)
  <details><summary>📄 Abstract</summary>
  Language models increasingly turn the events detected by video analytics into written reports, but they can state events that never occurred. This paper presents a framework in which every statement of an incident report is checked against recorded data. A detector and a tracker turn video into a structured event log, a language model writes the report as claims that cite a track and a time interval, and a deterministic two-sided verifier removes unsupported claims, replaces sentences that do no...
  </details>

- **2026-12-30** — Yixin Tan, Jiayang Liu, Lu Sun et al. — [PrecisionProbe: Detecting Silent Substitution in Open-Weight LLM APIs](http://arxiv.org/abs/2612.48428v1)
  <details><summary>📄 Abstract</summary>
  Third-party APIs increasingly serve open-weight language models, yet users cannot verify whether providers silently replace advertised models with cheaper quantized, pruned, fine-tuned, or distilled variants, undermining reproducibility and fair billing. Detecting subtle substitutions such as 8-bit quantization is challenging because ordinary prompts typically yield large next-token logit margins, making greedy predictions insensitive to small perturbations. We present PrecisionProbe, a text-onl...
  </details>

- **2026-12-30** — Yanzhang Wang, Junchi Yao, Yi Xu et al. — [Same Transcript, Different Feedback: How Audio Language Models Correct Learners' Spoken French](http://arxiv.org/abs/2612.48413v1)
  <details><summary>📄 Abstract</summary>
  Audio language models (ALMs) increasingly support language tutoring, yet they can give conflicting feedback even when they faithfully transcribe the same learner error. We introduce ParleFix, a spoken French benchmark comprising 476 learner recordings and 1,100 synthetic recordings across six error categories. Evaluating seven ALMs across two interaction formats, we uncover a discrepancy between conventional evaluation metrics and successful correction. All seven models improve their reference e...
  </details>

- **2026-12-30** — Dongnuan Tian, Hongtao Wang, Wenjun Tang et al. — [Vibe Trading: Natural-Language Strategy Generation with Deterministic Execution Guardrails](http://arxiv.org/abs/2612.48039v1)
  <details><summary>📄 Abstract</summary>
  The emergence of large language models (LLMs) and AI agents has enabled investors to develop quantitative trading strategies through natural-language interaction, a practice referred to as Vibe Trading. An important challenge is that the uncertainties introduced by LLMs into strategy formulation, financial computation and execution give rise to risks distinct from those inherent in financial markets. In this paper we propose Vibe-Trading GAOS, a dual-engine architecture that separates probabilis...
  </details>

- **2026-12-30** — Yu Ma, Yi Feng, Zuyi Xiong et al. — [AppiaDet: A Deployable Drivable Area Detection Network with Interpretable Geometric Feature Transformation and Infusion](http://arxiv.org/abs/2612.47790v1)
  <details><summary>📄 Abstract</summary>
  LiDARs and stereo cameras are commonly used in drivable area detection to acquire 3D spatial information. However, multi-source data fusion methods rely heavily on high-precision hardware synchronization, calibration, and rectification, which complicates practical deployment. Furthermore, most existing approaches are evaluated on public driving datasets and often yield only marginal accuracy gains. They often overlook the balance between accuracy and efficiency, a factor that is particularly vit...
  </details>

- **2026-12-29** — Md Toufiqur Rahman, Ahsan Habib, Kumudu S. Munasinghe et al. — [Toward Resilient Network Security: A Deep Learning Approach to Predicting DDoS-Induced Server Downtime](http://arxiv.org/abs/2612.47364v1)
  <details><summary>📄 Abstract</summary>
  Distributed Denial-of-Service (DDoS) attacks can overwhelm servers with malicious traffic and cause sudden downtime that is difficult to anticipate with conventional monitoring. We propose a deep learning framework that identifies, from short windows of server and network monitoring data, attack conditions that lead to server downtime. Rather than relying on public datasets, we built a physical testbed - an Apache2 web server on a Raspberry Pi - and generated our own dataset of benign (TCP, UDP,...
  </details>

- **2026-12-29** — Diana-Nicoleta Grigore, Daniel Sava, Ruxandra-Maria Caba — [Learning What to Trust: From Heterogeneous Operational Feedback to Calibrated Reasoning-Enabled Security Triage](http://arxiv.org/abs/2612.47400v1)
  <details><summary>📄 Abstract</summary>
  In recent years, security operations centers (SOC) have been constrained less by detection coverage than by analyst time: alert volume routinely exceeds review capacity. By contrast, the supervision that these analysts generate is abundant, since every resolved ticket carries a verdict and often a short supporting comment. Such operational feedback is attractive but difficult to learn from, being incomplete, heterogeneous across security providers, and uneven in quality across analysts. In this ...
  </details>

- **2026-12-29** — Tolga Özaslan — [Topological Root Isolation on Spherical Polygons for Exact Circular, Elliptical, and Oblique Cylinder Reconstruction](http://arxiv.org/abs/2612.47388v1)
  <details><summary>📄 Abstract</summary>
  Fitting cylindrical surfaces to three-dimensional point sets is a fundamental problem in computational geometry, computer-aided reverse engineering, and solid modeling. Because the unknown axis orientation introduces non-linearity into the surface constraints, existing approaches rely on iterative nonlinear optimization, high-degree polynomial solvers that obscure the underlying geometric structure and incur high computational cost, or geometric heuristics that are valid only in special cases. I...
  </details>

- **2026-12-29** — Deyu Chen, Guohao Chen, Shuaicheng Niu et al. — [FATE: Finetuning Vision Foundation Models to Unleash the Unified Test-Time Learning Ability](http://arxiv.org/abs/2612.47253v1)
  <details><summary>📄 Abstract</summary>
  Vision foundation models (VFMs) transfer well across tasks, but they still fail under unforeseen distribution shifts. Source-free test-time adaptation (TTA) could close this gap, yet existing objectives are tied to task-specific outputs, confidence rules, or augmentation assumptions, making them hard to reuse across classification, detection, depth estimation, and other VFM applications. We present FATE: Foundation-model Adaptation with Task-aligned intErfaces. Our key insight is that stochastic...
  </details>

- **2026-12-29** — Niloofar Mohamadi, Reshma Prasad, Alessandro Vacca et al. — [ARISE: AI-RAN Infrastructure Sharing and Elastic Orchestration](http://arxiv.org/abs/2612.47152v1)
  <details><summary>📄 Abstract</summary>
  The AI-RAN paradigm envisions shared \gpu infrastructure concurrently serving \gls{ran} and \gls{ai} workloads, unlocking new revenue streams and improving resource utilization. However, unregulated \gpu sharing can compromise \gls{ran} reliability, while strict partitioning wastes resources. To address this challenge, we present \name, a full-stack resource management framework for AI-RAN that jointly addresses flexible workload placement and \gpu resource allocation across heterogeneous edge c...
  </details>

- **2026-12-29** — Yu Geng, Li Liu, William K. Cheung — [Extraction of Adverse Drug Events Using Knowledge-enhanced Transformer-based Models](http://arxiv.org/abs/2612.47103v1)
  <details><summary>📄 Abstract</summary>
  Adverse drug events (ADEs) pose a significant challenge to patient safety and call for advanced methods to identify and extract them from clinical notes. We investigate two innovative approaches to improving ADE extraction. The first uses biomedical knowledge graphs to guide model training through embedding space mapping. The second uses GPT to augment the training data and thereby distill knowledge from a large language model (LLM). Extensive experiments on the 2018 n2c2 dataset demonstrate tha...
  </details>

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


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 63 papers

- **2026-12-30** — Weibo Li, Xiyang Hu — [Understanding Hidden-State Structure for Latent Communication in Multi-Agent LLMs](http://arxiv.org/abs/2612.49102v1)
  <details><summary>📄 Abstract</summary>
  Latent communication methods for multi-agent LLMs often split hidden states into shared and private components, yet how agents' internal representations differ, how shared context reshapes them, and whether private-labeled features capture agent-specific information remain unclear. We study three same-model agents on GSM8K and MATH. After answering independently, each agent answers again after reading its own prior answer (own history), one shared answer, or all three answers. We compare their f...
  </details>

- **2026-12-30** — Giacomo Cacciapaglia, Vigilante di Risi, Xu-Hui Jiang et al. — [More Natural Heavy Axion from Enlarged Color](http://arxiv.org/abs/2612.49101v1)
  <details><summary>📄 Abstract</summary>
  Enlarged-color models can raise the axion mass through additional confining dynamics and alleviate the axion quality problem. However, raising the confinement scale to enhance the axion mass also increases Higgs fine-tuning through the shared Yukawa couplings of quarks and their confining partners. We propose an enlarged-color framework with two axions in which fermion mixing suppresses the hypercolor (HC) Yukawa couplings while preserving the Standard Model (SM) quark Yukawas. Compared with tra...
  </details>

- **2026-12-30** — Giacomo Cacciapaglia, Vigilante di Risi, Xu-Hui Jiang et al. — [Heavy Axions from Enlarged Color with Reduced Higgs Tuning](http://arxiv.org/abs/2612.49081v1)
  <details><summary>📄 Abstract</summary>
  Enlarged-color models can raise the axion mass through additional confining dynamics and alleviate the axion quality problem. In conventional realizations, however, a heavier axion requires greater Higgs fine-tuning because the hypercolor (HC) partners of heavy quarks inherit large Yukawa couplings. We propose a mechanism that weakens this correlation by mixing the HC partners with new vectorlike singlets. This mixing suppresses their Higgs couplings while leaving the HC axion potential largely ...
  </details>

- **2026-12-30** — Omar AlSuwaidi, Mohamed AlHajri, Yusra Abdulrahman — [AGAM: Alignment-Gated Momentum For Deep Learning Optimization](http://arxiv.org/abs/2612.49043v1)
  <details><summary>📄 Abstract</summary>
  Momentum-based optimizers underpin modern deep learning training, relying on accumulated past gradients to provide a reliable descent direction. In practice, however, changing local loss geometry and mini-batch noise routinely violate this assumption, causing an optimizer's proposed update direction to become misaligned with the current gradient. We introduce AGAM, a state-preserving, drop-in gating mechanism for momentum-based optimizers, implemented as a two-line modification with minimal comp...
  </details>

- **2026-12-30** — Zhuangzi Li, Shilv Cai, Haihong Xiao et al. — [Judge the Image, Not the Words: Label-Free Self-Distillation against Text Bias in VLM Quality Judges](http://arxiv.org/abs/2612.49023v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models increasingly judge image quality, yet the image rarely comes alone: prompts, captions and text inside the picture come with it. We show that this text largely decides the score. On five open judges, one line of negative description lowers the score of the same image by 1.3 to 2.0 points on a 1-5 scale, a caption printed into the picture works just as well, and a quality description that a person wrote for another image lowers agreement with human opinion by 0.25 to 0.47 SR...
  </details>

- **2026-12-30** — Weiliang Huang, Huanrong Liu, Chengqin Wu et al. — [Towards Consistent Joint Visual-Trajectory Prediction for Surgical World Modeling](http://arxiv.org/abs/2612.48805v1)
  <details><summary>📄 Abstract</summary>
  Effective surgical motion planning requires jointly anticipating future visual states and instrument trajectories, together with an explicit causal relationship between the predicted motion plan and the generated visual future. Existing surgical world models typically treat video generation and trajectory prediction as separate objectives or provide limited evidence that predicted trajectories meaningfully affect visual dynamics. To solve this problem, we propose a joint visual-trajectory predic...
  </details>

- **2026-12-30** — Daniel Shalam, Simon Korman — [Adapt Part of the Way: Class Text as a Prior for Few-Shot Self-Supervised Vision Models](http://arxiv.org/abs/2612.48575v1)
  <details><summary>📄 Abstract</summary>
  Few-shot classification with vision-language models is dominated by jointly trained encoder pairs such as CLIP, whose shared space allows an image to be compared directly with text. Self-supervised vision encoders such as DINOv3 now give stronger visual representations than the CLIP image tower, but they have no text tower: they are adapted from the support images alone and ignore the class name, a prior about the class that does not depend on which, or how many, support images are available. We...
  </details>

- **2026-12-30** — Yani An, Zhiyu Zhu, Pengyuan Liu — [Same Event, Different National Images: National Bias in LLM-Generated News](http://arxiv.org/abs/2612.48565v1)
  <details><summary>📄 Abstract</summary>
  National image shapes a country's international reputation and relations, and news coverage plays a central role in its construction. As large language models (LLMs) increasingly contribute to news production, national image bias in their reporting warrants systematic study. Real-world news confounds country identity with event characteristics, making such bias difficult to isolate. Whether direct questioning captures this bias also remains unclear. We construct NICE (National Identity Counterfa...
  </details>

- **2026-12-30** — Yingbo Xiao, Zhenyu Li, Bin Hu et al. — [ReconViaGen-Agent: Enhancing Open-Weight VLMs for Editable Scene Reconstruction](http://arxiv.org/abs/2612.48539v1)
  <details><summary>📄 Abstract</summary>
  Coding agents can reconstruct an indoor scene as an executable program, in which every object, material and light remains editable. However, open-weight vision-language models (VLMs) still trail closed models in geometric accuracy. Coding every object from scratch makes the task harder, because rigid free-form objects are difficult to express in code and take many render-and-compare edits to approximate. We argue that such objects should be generated by a dedicated 3D model, so that the VLM can ...
  </details>

- **2026-12-30** — Yoav Gur-Arieh, Ana Marasović, Aaron Mueller et al. — [What Goes Unsaid Before RL Remains Unsaid After RL: Verbalization Priors Drive Chain-of-Thought Omissions](http://arxiv.org/abs/2612.48528v1)
  <details><summary>📄 Abstract</summary>
  Chains of thought (CoTs) are widely used to monitor language models for undesirable behavior, yet they can omit critical behaviors the model executes latently. So far, such omissions have only been shown in settings detached from realistic deployment, with contrived rewards, simplistic tasks, or explicit instructions to hide misbehavior. We show that in settings free from these limitations, models learn to perform complex misbehaviors that they rarely verbalize (9%) and monitors rarely catch (at...
  </details>

- **2026-12-30** — Abhilash Nandy — [Continual In-Domain Pre-training of Transformers to solve domain-specific NLP Tasks](http://arxiv.org/abs/2612.48396v1)
  <details><summary>📄 Abstract</summary>
  In this thesis, we hypothesize that optimal performance on domain-specific NLP tasks requires tailored domain-adaptation techniques rather than simple fine-tuning. While standard domain adaptation addresses domain shift, it falls short in Customer Support, Scientific Papers, and Law due to scarce annotated data and the need for structured domain knowledge. This thesis develops novel in-domain pre-training techniques for these settings.   First, we build EMQAP, an automated question answering sys...
  </details>

- **2026-12-30** — Jose E. Lorenzo, Juan F. Quintero, Pedro R. Felix et al. — [DS-TFCNet: style-invariant temporal reasoning under domain shift](http://arxiv.org/abs/2612.48380v1)
  <details><summary>📄 Abstract</summary>
  Video temporal reasoning models are commonly evaluated on static-unbiased benchmarks such as CATER and Diving48, where background and object cues are controlled within each dataset. However, controlling static bias inside a single visual domain does not guarantee robustness to appearance and style distribution shifts at test time. In this paper, we investigate the generalization and robustness of Temporal Fully Connected Networks (TFCNets) under visual domain shifts. First, we introduce a conten...
  </details>

- **2026-12-30** — Xingqun Li, Can Gao, Yongqing Wang et al. — [MICAR-bench: Multi-scenario Intelligent Cockpit Agent Reasoning Benchmark](http://arxiv.org/abs/2612.48363v1)
  <details><summary>📄 Abstract</summary>
  In-car agents use large language models (LLMs) to interpret user requests and call services such as vehicle control and navigation. They must choose among tools with similar functions, respect safety constraints as vehicle conditions change, and use dialogue and long-term memory to fill in missing details. We introduce MICAR-bench (Multi-scenario Intelligent Cockpit Agent Reasoning Benchmark), a benchmark of 1,000 Chinese-language tasks grounded in five fictional user profiles, life-event timeli...
  </details>

- **2026-12-30** — Lei Huang, Zihan Zhu, Tong Ren et al. — [IRL4IDM: Inverse Reinforcement Learning for Inverse Dynamics Model in Video Generative Robot Planner](http://arxiv.org/abs/2612.47745v1)
  <details><summary>📄 Abstract</summary>
  Video generation models are emerging as scalable robot planners that can be pretrained on internet-scale video data to capture broad physical priors. However, the inverse dynamics that grounds the generated videos to executable robot actions remains challenging. Current works approach this by supervised learning on demonstrations with action labels, intermediate representations like optical flow and depth as a bridge, or random exploration with hindsight relabeling to learn goal-conditioned poli...
  </details>

- **2026-12-30** — Saughmon Boujkian, Mehrdad Oveisi — [Revisiting Cross-Lingual Alignment in the Era of Multilingual LLM Embeddings](http://arxiv.org/abs/2612.47643v1)
  <details><summary>📄 Abstract</summary>
  Cross-lingual alignment methods are commonly used to improve multilingual embedding spaces by explicitly aligning representations across languages. However, modern pretrained multilingual sentence embeddings may already encode substantial universal semantic structure before explicit alignment. In this work, we evaluate nine families of alignment methods across two multilingual embedding backbones using multilingual sentence pairs spanning 88 languages. Our evaluation combines retrieval performan...
  </details>

- **2026-12-30** — Haochen Shi, Lin Li, Jiahui Li et al. — [CanonSpan: Diagnosing Silent Span Failures under Unicode Equivalence](http://arxiv.org/abs/2612.47637v1)
  <details><summary>📄 Abstract</summary>
  Accurate span correspondence is essential for named entity recognition (NER) and extractive question answering, yet canonically equivalent Unicode encodings can differ in character coordinates, causing silent supervision loss or truncated predicted spans. We introduce CanonSpan, a diagnostic protocol pairing raw and NFC-normalized texts with exactly remapped annotations while fixing the tokenizer, settings, and consumer. Paired tests reveal consumer-dependent failures despite identical token off...
  </details>

- **2026-12-30** — Wenbo Fu, Haifeng Lv, Chengwen Hu et al. — [Two-stage spectral stabilization of hybrid-functional spinor Hamiltonians for relaxed moire semiconductors](http://arxiv.org/abs/2612.47630v1)
  <details><summary>📄 Abstract</summary>
  Predicting quasiparticle minibands in twisted two-dimensional moire semiconductors requires coupling non-local van der Waals lattice relaxation with hybrid-functional spin-orbit Hamiltonians. However, diffuse numerical atomic orbital bases needed for accurate hybrid exchange introduce severe overlap ill-conditioning that drives single-stage real-space neural Hamiltonians into unphysical ghost states near the Fermi level. Here we introduce a two-stage equivariant framework combining a physics-con...
  </details>

- **2026-12-30** — Jiongliang Li, Dongping Huang, Peisheng Liang et al. — [Mechanism-Driven Input-Side Preprocessing for Cross-View Radar Gait Recognition: A Fifteen-Line Ablation and Reproducibility Study](http://arxiv.org/abs/2612.47538v1)
  <details><summary>📄 Abstract</summary>
  Cross-view recognition is the weakest protocol in millimeter-wave (mmWave) radar gait identification, whose dominant measurable distortion is geometric: the radial micro-Doppler observation makes a change of viewing angle $θ$ scale the fore-aft frequency component multiplicatively, though this distortion, while real and measurable, is not by itself what limits retrieval. We ablate fifteen technical lines - a baseline, thirteen interventions and a batch-size study - on the MMRGait-1.0 dataset (12...
  </details>

- **2026-12-29** — Zida Liang, Wencai Ye, Wenjin Wu et al. — [Synthetic Corpus Callosum: Generative Affine Relays Beyond Plato's Key and the Rank of the World Conjecture](http://arxiv.org/abs/2612.47086v2)
  <details><summary>📄 Abstract</summary>
  While microscopic interpretability tools decompose individual features and local circuits on fixed contexts, studying the global geometry through which a model's latent space sustains ongoing, multi-step computation calls for a complementary macroscopic probe. We introduce Synthetic Corpus Callosum, a generative affine relay that joins the early layers of one frozen language model to the upper layers of another through a single static affine map $z_t = Wx_t + b$. Using strictly causal cross-toke...
  </details>

- **2026-12-29** — Daniel Wu, Aansh Samyani, Arun Jose et al. — [User Message Fine-tuning: Implanting Beliefs, Preferences, and Propensities in LLMs by Training on User Messages](http://arxiv.org/abs/2612.47464v1)
  <details><summary>📄 Abstract</summary>
  The user turn is an important but understudied lever for shaping the traits of an LLM. We introduce User Message Fine-tuning (UMF), a family of fine-tuning methods that train a model on synthetic user messages. Across experiments on Qwen3.6-35B-A3B and Qwen3-8B, we find that UMF can have several useful effects. (1) We fine-tune a model on a corpus of user messages that reference a false fact, and find that this causes the model to believe in the false fact, with belief strength similar to synthe...
  </details>

- **2026-12-29** — Agnieszka Jaron — [Compact complex Gaussian representations of strong-field ionization in circular and bicircular laser fields](http://arxiv.org/abs/2612.47435v1)
  <details><summary>📄 Abstract</summary>
  We investigate complex Gaussian representations of ionization resonances of hydrogen and the fixed-nuclei molecular ion H$_2^+$ in circular and counter-rotating bicircular laser fields in the near- and mid-infrared regime. The rotating-frame transformation eliminates the time dependence for circular polarization and axial alignment, and reduces the $ω$-$2ω$ counter-rotating problem to harmonics of $3ω$. Mixed real and complex Gaussian bases represent both the initially bound electronic state and...
  </details>

- **2026-12-29** — Puyu Wang, Yishun Lu, Hang Dong et al. — [Semantic-Agent: A Framework for Ontology Engineering with LLM-based Agents](http://arxiv.org/abs/2612.47277v1)
  <details><summary>📄 Abstract</summary>
  Language Models have demonstrated capabilities in ontology engineering and related tasks, including ontology exploration, editing, and alignment. In this work, we present Semantic-Agent, an open-source framework that enables language model agents to work with ontologies within a shared persistent workspace across a range of ontology engineering tasks. Semantic Agents provides 64 tools, a command-line interface (CLI), predefined workflows, and six agents that leverage these capabilities. The fram...
  </details>

- **2026-12-29** — Xin Zhao, Pengzhan Zhou, Ziyi Li et al. — [CharmHand: Camera-Space Hand Reconstruction via Anatomical Region Modeling](http://arxiv.org/abs/2612.46540v2)
  <details><summary>📄 Abstract</summary>
  Accurate camera-space hand mesh reconstruction from egocentric monocular RGB images is important for robot learning from human demonstrations. However, depth ambiguity and unreliable keypoint observations under occlusion hinder pose recovery. To address this, we propose CharmHand, a framework that treats anatomical hand regions as unified observations for precise camera-space pose estimation without explicitly relying on hand keypoints. A region-guided Transformer integrates regional responses, ...
  </details>

- **2026-12-29** — Haowen Sun, Yiwei Zhang, Ruian Zeng et al. — [PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic State](http://arxiv.org/abs/2612.47118v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent world models aim to generate consistent observations of a shared, evolving environment from different viewpoints. However, the limited coverage of individual perspective views makes it difficult to maintain global consistency across agents even when individual predictions are plausible. Our key insight is to reformulate multi-agent generation as joint prediction of an explicit shared scene state and the agents' observations. We use panoramic video since it provides context in all vie...
  </details>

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

- **2026-12-28** —  Genmo Team — [Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence](http://arxiv.org/abs/2612.44398v2)
  <details><summary>📄 Abstract</summary>
  World models promise scalable robot learning by predicting how actions change the physical world, but frontier video generators distort unfamiliar robot embodiments, lose consistency across synchronized camera views, lack action and state interfaces, and remain too slow for real-time control. We show that scaling causal next-frame prediction yields a generalist world model for simulation and emergent zero-shot robot control. We introduce Mochi 2, a 45-billion-parameter sparse mixture-of-experts ...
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


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 37 papers

- **2026-12-30** — Fabian Broszio, Maximillian Schillinger — [Emergency Silent Engines -- A Design Study of Fully Autonomous Computing for Fire Services, Emergency Medical Services, and Civil Protection](http://arxiv.org/abs/2612.49048v1)
  <details><summary>📄 Abstract</summary>
  When emergency crews lose access to a data centre, restoring the connection may be enough. If the centre itself fails, crews may need a local copy of its services and records. We examine these two failure modes for fire services, emergency medical services and civil protection. Our proposed Emergency Silent Engine combines a multiagent system that can run on fixed servers with a mobile data centre that can take over at the scene. A coordinating agent reconciles reports and delegates work. Separa...
  </details>

- **2026-12-30** — Hongyang Zhang, Hongrui Yin, Maonan Wang et al. — [Uncertainty-Guided Geo-Evidence Agentic Reranking for Ground-to-Satellite Geo-Localization with Limited Field of View](http://arxiv.org/abs/2612.48975v1)
  <details><summary>📄 Abstract</summary>
  Limited field-of-view (FoV) cross-view geo-localization (CVGL) matches partial ground-view observations with satellite imagery. Existing representation learning methods may lose robustness as FoV decreases. The ground-truth match often remains among the top k candidates, but distinguishing it from visually similar distractors under incomplete evidence remains challenging. We propose Geo-Evidence Agentic Reranking (GEAR), a training-free framework combining visual retrieval with agentic reranking...
  </details>

- **2026-12-30** — Yin Huang, Yongqi Dong, Youhua Tang et al. — [Mobformer: A Spatiotemporal Mobility Behavior-Guided Transformer for Shared Bike Status Identification Using GPS Trajectories and Trip Records](http://arxiv.org/abs/2612.48954v1)
  <details><summary>📄 Abstract</summary>
  The rapid expansion of Dockless Bike-Sharing Systems has greatly improved urban last-mile connectivity, yet large-scale deployments face growing challenges in fleet maintenance and service reliability, creating a need for accurate shared bike status identification. Existing approaches often rely on aggregated representations that obscure dynamic behavioral patterns or inadequately capture how movement relates to actual usage and spatiotemporal context. Class imbalance and the limited availabilit...
  </details>

- **2026-12-30** — Yunkai Zhao, Yanxue Jia, Binghui Wang — [UniCoMark: Unbiased and Robust Multi-bit LLM Watermarking via Co-design of Error-resilient Recovery and Sampling](http://arxiv.org/abs/2612.48677v1)
  <details><summary>📄 Abstract</summary>
  Multi-bit watermarking for large language models (LLMs) aims to embed decodable source identifiers into generated text, but exact and robust recovery remains difficult while preserving text quality in normal and adversarial settings. We propose UniCoMark, which co-designs two tightly coupled components: an embedding-extraction process for reliable watermark message recovery and a matched sampling process for text generation. UniCoMark combines a fixed-length linear code with soft-information dec...
  </details>

- **2026-12-30** — Raahim Arbaz, Walid Khalid, Muhammad Ibrahim Khalid et al. — [Fine-grained Safety-Critical Event Generation via a Vision-as-Inverse Graphics pipeline with Verifiable Feedback](http://arxiv.org/abs/2612.47764v1)
  <details><summary>📄 Abstract</summary>
  Deployment of physical AI in settings like autonomous driving, warehouse automation and surgical robotics, face safety-critical scenarios that manifest in the long-tail and are rarely encountered, yet incredibly costly when they occur. Synthesizing such rare, out-of-distribution data is one way to mitigate failure modes that arise when models meet them. Towards that end, we present a novel rare-event synthesis technique that preserves fine-grained features via a novel 2D-to-3D video generation p...
  </details>

- **2026-12-30** — Xiyue Xu, Xuanhan Wang, Taotao Lu et al. — [When the Robot's Eye is Captured: Diagnosing and Suppressing Object-Anchored Visual Shortcuts in Deployed Robot Foundation Models](http://arxiv.org/abs/2612.48454v1)
  <details><summary>📄 Abstract</summary>
  Robot foundation models (RFMs) have made remarkable progress in general-purpose robotic manipulation, yet our empirical analysis shows that such models acquire object-anchored visual shortcuts, driven by the frequent co-occurrence of affordance-rich objects with contact-rich actions in training data. In open-world settings, these objects often appear only as task-irrelevant distractors, capturing attention and degrading manipulation sharply.To address this issue, we introduce COPC (Contact-Objec...
  </details>

- **2026-12-30** — Tangtangfang Fang — [PaperGlass: Separating Adjudication from Serialization in Agentic Scientific Document Reconstruction](http://arxiv.org/abs/2612.48894v1)
  <details><summary>📄 Abstract</summary>
  Structured reconstruction of born-digital scientific documents requires semantic judgment over reading order, tables, equations, and citations, even though most target content already resides in the source. Asking multimodal language models to jointly perform adjudication and verbatim serialization couples distinct failure modes, causing omissions, numeric drift, and malformed markup. We study a model-agnostic output interface that separates these responsibilities: the model expresses decisions ...
  </details>

- **2026-12-30** — Minghong Cai, Zhenhao Yang, Kaixin Ding et al. — [CineLong: Consistent Long-Horizon Multi-Shot Audio-Visual Generation](http://arxiv.org/abs/2612.48799v1)
  <details><summary>📄 Abstract</summary>
  Generating coherent long-form audio-visual narratives requires preserving character and scene identities while maintaining the continuity of motion and sound across shots. This calls for training data annotations that connect local events across a narrative and a memory mechanism that retrieves useful context from an expanding, imperfect generation history. To this end, we construct CineLong-709K, a long-video dataset comprising 708,794 videos totaling approximately 20k hours, with individual se...
  </details>

- **2026-12-30** — Chunkit Chan, Yifan Gao, Xin Liu et al. — [From Mind to Action: Reinforcement Fine-Tuning based E-commerce Customer Behavior Prediction with Theory of Mind](http://arxiv.org/abs/2612.48600v1)
  <details><summary>📄 Abstract</summary>
  Theory of Mind (ToM), the ability to infer and attribute mental states of others, is a fundamental aspect of human cognition and decision-making. In e-commerce environments, understanding customer mental states is essential for supporting diverse tasks including recommendation and sentiment analysis. However, existing approaches largely rely on task-specific architectures and shallow behavioral patterns, overlooking the structured mental-state reasoning that underlies customer decisions. To addr...
  </details>

- **2026-12-30** — Matteo Zecchin, Osvaldo Simeone — [Risk-Averse Counterfactual Decision-Making under Bandit Feedback](http://arxiv.org/abs/2612.48563v1)
  <details><summary>📄 Abstract</summary>
  Prediction sets have recently been shown to be optimal for risk-averse decision-making based on factual losses. In this work, we extend this optimality result to counterfactual losses, i.e., to losses dependent on multiple potential outcomes, assuming access only to the factual outcome (bandit feedback). To account for the unidentifiability of the joint distribution of potential outcomes, we adopt a distributionally robust formulation of the decision problem. We establish that the problem can be...
  </details>

- **2026-12-30** — Zeqiang Zhang, Zhao Yang, Julian Zeitler et al. — [S$^2$-JEPA: Self-Indexed Slots for Reconstruction-Free Structured World Models](http://arxiv.org/abs/2612.48468v1)
  <details><summary>📄 Abstract</summary>
  Joint-embedding predictive architectures (JEPAs) enable effective model-predictive control in latent space without decoders, rewards, or pixel reconstruction. However, standard single-vector embeddings compress visual scenes into monolithic representations, exposing no internal spatial structure or object-level correspondence. Existing structured alternatives address this limitation by relying on pixel decoders, explicit temporal trackers, or heavy pretrained foundation models. In this work, we ...
  </details>

- **2026-12-30** — Branislav Pecher, Jan Cegin, Robert Belanec et al. — [ShotAlign: Improving Prompt Format Robustness with Activation Steering](http://arxiv.org/abs/2612.48282v1)
  <details><summary>📄 Abstract</summary>
  Changing only the format of a prompt, such as its casing, separators or option layout, can change the accuracy of a large language model (LLM) by tens of points, even when the instruction itself stays the same. Few-shot demonstrations remove most of this spread, but at a cost of multiple demonstrations in every prompt and inference call. We propose ShotAlign, a training-free method that adds one steering vector per format to the model's hidden states at inference time, moving the hidden state of...
  </details>

- **2026-12-30** — Wei Bai, Huasheng Xie — [A Linear Eigenmode Framework for Parallel and Perpendicular Wave Dispersion in Multispecies Plasmas with Subtracted-Kappa and Subtracted-Maxwellian Distributions](http://arxiv.org/abs/2612.47958v1)
  <details><summary>📄 Abstract</summary>
  Kinetic waves and instabilities in collisionless space plasmas are often associated with non-Maxwellian velocity distributions. We present BO-SK, a non-iterative matrix eigenvalue solver for parallel ($\mathbf{k}\parallel\mathbf{B}_0$) and perpendicular ($\mathbf{k} \perp \mathbf{B}_0$) wave propagation in multispecies plasmas with subtracted-Kappa (SK), subtracted-Maxwellian (SM), and mixed SK-SM distributions. Such distributions provide a means of modeling non-Maxwellian features in space and ...
  </details>

- **2026-12-30** — Xiaoyue Song, Qiyuan Feng, Lantao Liu et al. — [Stabilizing quasi-hexagonal structure of an elemental ferromagnet via kagome antiferromagnetic superlattices](http://arxiv.org/abs/2612.47946v1)
  <details><summary>📄 Abstract</summary>
  Hexagonal materials have emerged as a promising frontier in materials science featuring unique fundamental physics and transformative application potential. Iron (Fe), one of the universe's most abundant and stable elements, underpins the steel industry, the hexagonal Fe is pivotal to geophysics, yet its magnetic structure and physical properties remain incompletely elucidated. Here, we achieved the stabilization of quasi-hexagonal Fe structure by leveraging kagome antiferromagnetic FeSn in Fe-F...
  </details>

- **2026-12-30** — Yuran Xiang, Zifan Wang, Yunong Wu et al. — [VTETree: Mitigating Tool Unawareness of VLM-Based Agents via Visual-Centric Tool-Evidence Tree](http://arxiv.org/abs/2612.47801v1)
  <details><summary>📄 Abstract</summary>
  Frozen Vision-Language Models (VLMs) often behave unreliably when acting as agents with visual tools due to dual-level tool unawareness: (1) tool-preference unawareness, where the agent blindly applies fixed label sets, and (2) tool-cooperation unawareness, where it fails to compose effective multi-tool strategies. These two failure modes stem from the sequential nature of serial tool-calling agents, motivating us to organize tool-generated visual evidence as a tree structure to improve tool-cal...
  </details>

- **2026-12-30** — Seungwon Ha, Mujeen Sung, Donghee Choi — [Query Expansion with Knowledge Graphs via Activation Steering in Dense Retrievers](http://arxiv.org/abs/2612.47634v1)
  <details><summary>📄 Abstract</summary>
  Query expansion helps retrieval by adding external knowledge to the query. Knowledge graphs (KGs) offer such knowledge as individual facts. However, expansion knowledge is often appended to the query. The appended text can dilute the original query and cause query drift, a shift away from the original intent. Gains are therefore unstable, and performance degrades on many queries. Existing KG-based query expansion methods share this problem: they condense the retrieved facts into a single passage...
  </details>

- **2026-12-30** — Tao Li, Jiaxing Xu, Chenhui Cui et al. — [Semantic Conflicts in Web Forms: Robustness Testing for Data-Minimizing Web Agents](http://arxiv.org/abs/2612.47558v1)
  <details><summary>📄 Abstract</summary>
  Web agents rely on web-form semantics to determine what personal information to disclose. However, whether data minimization remains robust under conflicts between user-facing and machine-readable or accessibility semantics remains underexplored. We evaluate 1,500 candidate semantic conflicts from Common Crawl with matched controls across six agent configurations. Conflicts increased the wrong-attribute disclosure rate (WADR) by 23.3 and 22.1 percentage points for two DOM-based configurations, b...
  </details>

- **2026-12-29** — Ali Slim, Haydar Hamieh, Jawad Kotaich et al. — [QuRepair: Diagnosis-Guided LLM Repair for Multi-Framework Quantum Software](http://arxiv.org/abs/2612.47351v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) have shown strong performance in classical program repair, but quantum programs introduce challenges arising from quantum-specific operations, semantics, and programming frameworks. We introduce QuRepair, a structured quantum-aware repair framework in which static linter diagnostics, API evidence, and quantum-semantic rules inform a structured typed diagnosis produced by a decision model (Jev). A separate repair LLM uses this diagnosis and a textual circuit rendering...
  </details>

- **2026-12-29** — Shiyao Xie, Ao Jiao, Zhengli Xu et al. — [Executable guideline graphs improve large language model decision making in acute myeloid leukaemia](http://arxiv.org/abs/2612.47207v1)
  <details><summary>📄 Abstract</summary>
  Objective: To evaluate how large language models translate clinical knowledge into case-specific assessments and management recommendations, and whether executable guideline support improves this knowledge-to-action fidelity. Methods: We developed AMLbench, a 165-question guideline-grounded benchmark, and Guideline2Action, an executable guideline tool separating clinical findings, decision rules and actions. Seven large language models were studied under five workflows, including retrieval-augme...
  </details>

- **2026-12-29** — Kamlin Ekambaram, Anurag Arnab, Philip Herbst et al. — [EchoVerse: Learning a Probabilistic Volume-Time Analog for Echocardiographic Ejection Fraction](http://arxiv.org/abs/2612.47216v1)
  <details><summary>📄 Abstract</summary>
  Bedside diagnosis is probabilistic: how much a finding should revise a prior belief depends not only on its value but on the reliability of the process that produced it. Automated echocardiography often returns left ventricular ejection fraction (EF) as a single number, concealing its uncertainty and constituent volumes. As a ratio derived from end-diastolic and end-systolic volumes (EDV, ESV), EF permits proportional errors to offset: a correct ratio can conceal a heart measured at the wrong si...
  </details>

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


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 10 papers

- **2026-12-30** — Arya Rachman, Jürgen Seiler, André Kaup — [Towards Generalizable and Explainable End-to-End Sensor Self-Calibration for Safer Vehicle Perception](http://arxiv.org/abs/2612.49116v1)
  <details><summary>📄 Abstract</summary>
  Vehicle perception sensors require accurate calibration for multi-modal sensor fusion. In practice, such sensors undergo end-of-line calibration. However, mechanical displacement, vibration, and temperature variations can affect their calibration during vehicle operation. Therefore, we consider continuous self-calibration under natural driving conditions. State-of-the-art methods often rely on deep learning, but the training domain can limit their generalization capability. Modeling the risk of ...
  </details>

- **2026-12-30** — Shivam Akhauri — [Replay-Consistent Is Not Correct: A Case Study and a Ground-Truth Test for Decision-Certificate Verifiers](http://arxiv.org/abs/2612.48620v1)
  <details><summary>📄 Abstract</summary>
  A verifier of an AI agent's random tool picks can accept every honest record and still certify a wrong pick. We give a three-part test for such verifiers: compare certified picks with brute force on small cases, check their distribution, and confirm that corrupted records are rejected. Its new part is an exact oracle for verifiers that score only some options. Our earlier certificate passed its replay tests, yet its engine picked the correct winner on only 1.8% of 800 decisions on synthetic tree...
  </details>

- **2026-12-30** — Kai Man, Shilong Piao, Baoxiang Pan et al. — [An AI Emulator of State-of-the-Art Climate Models with Increased Agilities](http://arxiv.org/abs/2612.48496v1)
  <details><summary>📄 Abstract</summary>
  Climate projections from Earth system models remain computationally expensive, limiting exploration of emission scenarios and mechanistic understanding. Here we develop an AI-based climate emulator that replicates core capabilities of Coupled Model Intercomparison Project 6 (CMIP6) models through a predict-constrain framework. A supervised predictor advances the coupled climate state forward in time, while a diffusion-based constrainer trained on climatological priors refines outputs toward clim...
  </details>

- **2026-12-30** — Raahim Arbaz, Muhammad Ibrahim Khalid, Walid Khalid et al. — [Why does $π_0$ forget to speak? Model stitching locates different captioning failures in $π_0$ and $π_{0.5}$](http://arxiv.org/abs/2612.47722v1)
  <details><summary>📄 Abstract</summary>
  Fine-tuning a vision-language model (VLM) into a vision-language-action model (VLA) for robot control often costs the model its language output. Three descendants of PaliGemma show this: $π_0$ and $π_0$-FAST write no COCO captions, and yet $π_{0.5}$ captions when asked a plain question - which naturally begs the question: where in the network is the loss? We use functional diffing with the parent as a fixed reader to swap each descendant's output layers into PaliGemma, feed its intermediate hidd...
  </details>

- **2026-12-29** — Andreas Brunnert — [Evaluating attribution models and tools for software energy consumption at virtual machine, container, process, and transaction levels](http://arxiv.org/abs/2612.47358v1)
  <details><summary>📄 Abstract</summary>
  Attributing energy consumption to software systems is challenging as multiple systems are co-located on the same hardware. Isolating a system's energy footprint requires disaggregating consumption from hardware to virtual machines, containers, processes, and transactions. Various tools exist for this purpose, differing in attribution models and energy data sources, but existing evaluations are limited to individual tools or levels, leaving researchers and practitioners without a comprehensive ba...
  </details>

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


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 2 papers

- **2026-12-30** — Tongyao Zhu, Wai Hong Teh, Timothy Baldwin et al. — [Shared Weights, Uneven Forgetting: Unlearning in Looped Language Models](http://arxiv.org/abs/2612.49111v1)
  <details><summary>📄 Abstract</summary>
  Looped language models scale test-time computation by repeatedly applying a block of transformer layers. Despite weight sharing across loops, we find that a model can recall seemingly forgotten facts by running for fewer or more loops. On TOFU, negative preference optimization (NPO) induces forgetting at whichever loop we supervise in Ouro-2.6B, but not at all four loops. Even when we inject and unlearn facts only at loop 4, some remain accessible at loop 1. We observe uneven forgetting across l...
  </details>

- **2026-12-29** — Liuyuan Jiang, Zhen Qin, Peiyao Xiao et al. — [A Tutorial on Multi-Objective Optimization for Modern Machine Learning: Foundations, Recent Advances, and Emerging Applications](http://arxiv.org/abs/2612.45749v1)
  <details><summary>📄 Abstract</summary>
  Many machine learning systems must satisfy competing objectives. A recommender balances engagement against long-term satisfaction, while a language model may need to forget selected information without losing other capabilities. A weighted sum is a common starting point, but its weights can be costly to tune, and it can miss Pareto-optimal solutions on nonconvex fronts. This tutorial connects the geometry of Pareto optimality and stationarity to the design and analysis of multi-objective optimiz...
  </details>


### 📂 agent-safety
*Agent 安全框架 / Agent Safety Frameworks* — 1 papers

- **2026-12-29** — Yinbo Yu, Jiehao Zhang, Jing Fang et al. — [HistBound: Checking and Enforcing Authorization History Scopes for Persistent LLM Agents](http://arxiv.org/abs/2612.45906v1)
  <details><summary>📄 Abstract</summary>
  Persistent large language model (LLM) agents execute consequential tool-driven actions across tasks, runtime sessions, worker handoffs, and process failures. Authorizing these actions requires tracking prior approvals, protected data accesses, and cumulative resource use. However, the relevant history depends on each policy's logical authorization scope, which may not align with runtime session or principal identities. Binding authorization state to a narrower scope fragments shared histories an...
  </details>


### 📂 benchmark
*安全评测与基准 / Safety Benchmarks & Evaluation* — 1 papers

- **2026-12-29** — Shrish Choudhary — [When Must a Robot Plan Change? Safety Judgements and Action Changes in Language Models](http://arxiv.org/abs/2612.45801v1)
  <details><summary>📄 Abstract</summary>
  Language models are increasingly asked to plan robot actions, and safety benchmarks often score them on pairs of tasks that differ in a single hazardous fact. Such scores can mislead in two directions. A planner can pass by taking the same precaution in every version of a task, and it can identify a hazard correctly yet still choose the hazardous action. We measure both effects in two controlled text studies of GPT-6 Luna and GPT-6.2 Sol. In the first study, we enumerate the safe plans for 39 pa...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 4 papers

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


### 📂 other
*其他安全相关 / Other Security-Related* — 198 papers

- **2026-12-30** — Mu Nan, Changmin Chen, Chenghan Xie et al. — [In-context calibration enables universal motor decoding across individuals, tasks and species](http://arxiv.org/abs/2612.49156v1)
  <details><summary>📄 Abstract</summary>
  Motor decoders translate brain activity into movement, yet recorded neural populations rarely share a fixed correspondence across individuals or remain stable over time. As a result, even large pretrained motor decoders require fine-tuning or new unit embeddings whenever a subject, task or session changes. Here we introduce PANEA, a motor decoder that generalizes to novel brains across species without fine-tuning. By combining in-context estimation with population functional inversion, PANEA ada...
  </details>

- **2026-12-30** — Xuemin Yu, Ankur Garg, A. B. Siddique et al. — [Concept Trajectories for Auditing Undesirable Behavior in Long-Form Generation](http://arxiv.org/abs/2612.49062v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) can exhibit undesirable behaviors during long-form generation, yet it remains difficult to audit how behavior-associated signals unfold over the response. Most existing evaluations for undesirable behavior operate at the output level and provide limited evidence about when behavior-associated latent states appear and which internal concepts contribute to the behavior. We introduce CTA, a framework that provides audit evidence for long-form generation through concept ...
  </details>

- **2026-12-30** — Jiahao Wang, Yize Zhang, Yukai Huang et al. — [Omni Agents' Last Exam](http://arxiv.org/abs/2612.48994v1)
  <details><summary>📄 Abstract</summary>
  While multimodal foundation models and autonomous agents advance rapidly in joint audio-visual perception and tool execution, their ability to independently complete real-world professional audio-visual workflows remains largely unexplored. Existing benchmarks focus mainly on audio-visual question answering, software tasks without joint audio-visual necessity, or isolated media edits, failing to capture the interdependent decisions and production standards required in practice. To bridge this ga...
  </details>

- **2026-12-30** — Yong Zhang, Zhuochun Li, Kainan Liu et al. — [Letting LLMs' Own Predictions Guide Context Compression through Attention Write Projections](http://arxiv.org/abs/2612.48986v1)
  <details><summary>📄 Abstract</summary>
  Context compression shortens the inputs of large language models (LLMs) while preserving task-relevant information. Attention weights indicate where a model attends but reveal little about what it writes into the residual stream or how these writes relate to its prediction. Among sentences with similarly strong attention writes, we find that those more aligned with the model's prediction are more likely to contain supporting evidence. We propose WriteAlign, a training-free compressor that projec...
  </details>

- **2026-12-30** — Yuandong Pan — [Automated Pre-Inspection of Building Energy Efficiency from Street-View Imagery](http://arxiv.org/abs/2612.48949v1)
  <details><summary>📄 Abstract</summary>
  Maintaining national housing stocks at scale is constrained by the cost of in-person Energy Performance Certificate (EPC) inspections. Image-based methods cannot replace formal EPC assessment, since attributes such as insulation and building services are not visible from the exterior. However, the visible component of energy efficiency provides a strong signal for automated pre-inspection. This paper presents HOVE, a multi-modal framework that predicts EPC-aligned efficiency ratings from street-...
  </details>

- **2026-12-30** — Zongyao Yi, Joachim Hertzberg, Martin Atzmueller — [GraphSim: A Library for GNN-based Rigid-Body Physics Prediction](http://arxiv.org/abs/2612.49119v1)
  <details><summary>📄 Abstract</summary>
  Graph neural network (GNN) simulators predict the motion of rigid objects in contact by encoding a scene as a graph of interacting mesh or object nodes and processing it with message passing. This encode-process-decode pipeline is shared by several published methods, but only as separate codebases, if publicly available at all, which makes them hard to compare and benchmark. We present GraphSim, a PyTorch library in which these GNN models share one common pipeline with interchangeable graph buil...
  </details>

- **2026-12-30** — Jatin Prakash, Aviv Bick, Luke McDermott et al. — [Learning When to Forget at Long Contexts](http://arxiv.org/abs/2612.49109v1)
  <details><summary>📄 Abstract</summary>
  Decay-based position encodings such as ALiBi and FoX favor nearby tokens by down-weighting distant ones. This recency bias aids language modeling and extrapolation beyond the training length, where rotation-based encodings such as RoPE fail. However, this bias also makes the model forget distant information, hurting recall at long contexts. At the other extreme, removing the position encoding entirely (NoPE) keeps every token reachable, but without any recency bias language modeling suffers. Nei...
  </details>

- **2026-12-30** — Yiyan Wang, Ziyue Zeng, Runwu Shi et al. — [Video-as-Code: Compressing Videos into Executable Scene Programs](http://arxiv.org/abs/2612.49045v1)
  <details><summary>📄 Abstract</summary>
  Computer graphics can render an entire video from a compact description of a moving scene. Recent advances in large language models (LLMs) enable coding agents to interpret visual scenes and generate code to recreate them. What if we used code to compress video? We present Video-as-Code (VaC), in which a coding agent first writes a program to reconstruct the scene in 3D and then compresses the program and its data under a given bit budget. We introduce a two-level optimization framework in which...
  </details>

- **2026-12-30** — Zihan Chen, Di Zhu, Zixuan Li et al. — [Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying Questions](http://arxiv.org/abs/2612.49042v1)
  <details><summary>📄 Abstract</summary>
  AI agents built on large language models (LLMs) stop to ask clarifying questions when a request is underspecified. Often the question is a multiple-choice menu. The agent writes the options itself, usually puts its favourite first, and may mark it as recommended. So is the agent asking or confirming? We study the answers to 21,289 such questions that agents put to more than 3,000 people in two public logs, SWE-chat and Agent Arena. Developers working with coding agents take the agent's first opt...
  </details>

- **2026-12-30** — Anthonio Oladimeji Gabriel, Dimeji Olawuyi, Oloruntoba Ajayi et al. — [Locating is not repairing: A pre-registered test of targeted low-rank edits in small language models answering medical examination questions](http://arxiv.org/abs/2612.49036v1)
  <details><summary>📄 Abstract</summary>
  Interpretability methods can identify the parts of a language model that a behaviour depends on, and parameter-efficient methods can change a model by training a small number of weights. Together they suggest a "locate, then repair" strategy: find the parts that a task needs, then edit only those. We tested whether this strategy outperforms the same edit placed at random. Using two small open base models, Qwen2.5-1.5B and SmolLM2-1.7B, and four-option questions from the MedQA medical licensing e...
  </details>

- **2026-12-30** — J. E. Pérez, D. G. Zaccari, A. T. Soltermann — [Considering the Contracted Schrödinger Equation for modeling the Probability Density Function. Application to the H and He atoms based on a mathematical methodology which involves the Laguerre functions](http://arxiv.org/abs/2612.49024v1)
  <details><summary>📄 Abstract</summary>
  The Contracted Schrödinger Equation depends on the exact wave function (WF), probability density and the exact energy. For an atomic system composed of N electrons, with the Coulomb interaction between them and the fixed nucleus, we propose a model in which an approximate reference WF is introduced into the terms that depend on the exact WF. Obtaining a new inhomogeneous second order partial differential equation for a new approximate probability density function and a corresponding new approxim...
  </details>

- **2026-12-30** — Jian Li, Tongbao Chen, Jincheng Cai et al. — [Ask Only When the Evidence Cannot Decide: Entailment-Gated Authorization for Delegated Purchasing Agents](http://arxiv.org/abs/2612.48523v1)
  <details><summary>📄 Abstract</summary>
  A site can drain a purchasing agent's budget without lying: it recommends an upgrade, then the way back, each for a fee. Existing protections admit losing changes or let sites decide how often users are asked. For fixed valuations additive over declared attributes, we make every change after a booking safe against a fully compromised agent, at a price in questions the site cannot raise. Our entailment gate executes only changes proven safe by the user's authorization and answers (assumed correct...
  </details>

- **2026-12-30** — Debora Comparin, Yonatan Arguello, Paul Sydney Orozco et al. — [Task-Bound, Claim-Rich Authentication for Agent-to-Agent Communication](http://arxiv.org/abs/2612.48473v1)
  <details><summary>📄 Abstract</summary>
  Autonomous AI agents increasingly act as independent principals, invoking tools and delegating tasks to other agents without a human confirming each step. Before an agent acts on another's request, it must establish who is calling. In the A2A protocol, an Agent Server may need to demand further proof of identity in the middle of a long-running task, possibly while the Agent Client is offline, and may need rich, context-dependent claims about its caller. We capture these needs as three requiremen...
  </details>

- **2026-12-30** — Albert Sadowski, Jarosław A. Chudziak — [Strategic Perspective Activation in Argumentation: Removal versus Reversal of Blocked Attacks](http://arxiv.org/abs/2612.47918v1)
  <details><summary>📄 Abstract</summary>
  Many decisions are made by weighing a fixed set of arguments, while the perspectives that take part in the evaluation vary. An agent who controls which perspectives are active can change the outcome without changing any argument. We study this lever in perspective-labeled argumentation frameworks, where the agent chooses the active perspectives and an institution fixes their priority. Switching a perspective off blocks its attacks. A blocked attack can be removed, or reversed against its source;...
  </details>

- **2026-12-30** — Joseph Bronyah, Nasir Eisty — [NL2QConfig: Translating Non-Functional Requirements into Quantum Settings](http://arxiv.org/abs/2612.48808v1)
  <details><summary>📄 Abstract</summary>
  Quantum programs can execute successfully yet consume unnecessary resources or deliver insufficient sampling precision. As large language models (LLMs) increasingly assist quantum software development, can they translate human priorities into appropriate execution settings? We introduce NL2QConfig, a framework connecting natural-language non-functional requirements to measurement shots and transpiler optimization levels through semantic scoring and paired circuit evaluation. We evaluate seven LL...
  </details>

- **2026-12-30** — Marco A. Marques, Charles C. Miers, Feroz Farazi et al. — [SACT: Selective Authorization for Cooperative agenTs](http://arxiv.org/abs/2612.48687v1)
  <details><summary>📄 Abstract</summary>
  Multi-step agentic workflows may require authorization to evolve as participants restrict permissions and incorporate information produced at runtime. Such evolution should remain verifiable without repeated issuer interaction, while supporting selective disclosure of authorization information. This paper presents Selective Authorization for Cooperative agenTs (SACT), an issuer-rooted token construction combining locally authenticated extensions with selective presentation of committed authoriza...
  </details>

- **2026-12-30** — Ziyu Wei, Ziqin Wang, Liyao Wang et al. — [ICLDuo: Dual-System Robotic In-Context Learning via Human-to-Robot Video Translation](http://arxiv.org/abs/2612.48670v1)
  <details><summary>📄 Abstract</summary>
  Recently, human demonstration videos have gained attention in robot learning for their ability to capture hand-object interactions at scale. A promising application is robotic in-context learning, where videos provide richer task specifications than language alone. However, end-to-end policies often require costly human-robot video pairs with action labels, while agent-based systems can lose motion detail when converting demonstrations into text or action plans. We introduce ICLDuo, a dual-syste...
  </details>

- **2026-12-30** — Weikai Xu, Bohan Li, Yuan Xie — [SPINE: A 3D-Stacked, Private Near-Memory Architecture for On-Robot Multi-Rate VLA Inference](http://arxiv.org/abs/2612.48608v1)
  <details><summary>📄 Abstract</summary>
  Dual-system vision-language-action (VLA) policies pair a slow vision-language model (VLM) as System 2 (S2) with a fast action generator as System 1 (S1). However, running both in parallel on one GPU incurs severe shared-DRAM bandwidth contention even under compute partitioning, stalling S1 execution and causing deadline misses. Moreover, each S1 call is bound by both memory bandwidth and compute to repeatedly stream and process all weights, and merely accelerating S1 cannot resolve stale visual ...
  </details>

- **2026-12-30** — Yongzhao Sun, Yinji Ge, Guixu Zheng et al. — [VGGSaT: Learning Pose and Geometry in Orbit](http://arxiv.org/abs/2612.48477v1)
  <details><summary>📄 Abstract</summary>
  We introduce VGGSaT, a feed-forward model for multi-view spacecraft pose and 3D shape reconstruction in orbit. Sparse foreground occupancy, specular reflections, and extreme illumination make orbital imagery challenging for conventional correspondence approaches and general 3D foundation models. Our key insight is that foreground-aware scene tokens can guide both pose estimation and geometric reconstruction in large-scale 3D foundation models. To this end, VGGSaT conditions scene tokens before m...
  </details>

- **2026-12-30** — Konstantin Krestnikov — [Language Models Remember What They Are Trained to Hide](http://arxiv.org/abs/2612.48449v1)
  <details><summary>📄 Abstract</summary>
  Can two language models give identical answers across multiple query forms after an edit yet still retain different information about their earlier training? We train paired models from identical weights on opposite randomized assignments of synthetic facts, then impose an externally trained refusal or replacement policy. After a local replacement, both models return to their respective prior answers on 41.5% (239/576) of paired direct evaluations for Meta-Llama-3.1-8B and 21.0% (121/576) for Qw...
  </details>

- **2026-12-30** — Sungho Bae, Hyunwoo Park — [Learning from Failures: Verified Edit Distillation for Diffusion Language Models](http://arxiv.org/abs/2612.48324v1)
  <details><summary>📄 Abstract</summary>
  Post-training of diffusion language models usually trains the model to reconstruct a complete correct response. Learning from a correction of the model's own failed output is harder, because the correction usually differs from the failure in length. Standard masked SFT supervises tokens at fixed positions, so it must treat the correction as a whole new response and cannot express which tokens to keep and which to change. We propose Verified Edit Distillation (VEDI), a post-training method that u...
  </details>

- **2026-12-30** — Shuaizhi Cheng, Huawei Zhang, Jiayi Du et al. — [What Heuristic Learning Leaves Behind](http://arxiv.org/abs/2612.48218v1)
  <details><summary>📄 Abstract</summary>
  A rule can be cheap to execute and costly to discover. Coding agents can now run a program, investigate its failures and revise its rules in light of what they find. We study what this process of heuristic learning leaves behind. A long investigation can end in a simple reflex. It can also give a program a new way to tell situations apart, detect a mistake or learn from its next attempt. Across experiments in robotic control, planning, games and online decision making, we isolate these abilities...
  </details>

- **2026-12-30** — Jiahe Zhu, Boyao Zhou, Shunyuan Zheng et al. — [PHOIR: Point-Based Hand-Object Interaction Reconstruction in World Space from Egocentric Videos](http://arxiv.org/abs/2612.48124v1)
  <details><summary>📄 Abstract</summary>
  We present Point-based Hand-Object Interaction Reconstruction (PHOIR), which recovers 3D Hand-Object Interaction (HOI) in world space from monocular egocentric videos. Recent state-of-the-art methods align hands and objects with 2D image evidence through heavy test-time optimization and reduce observed 3D geometry to an auxiliary cue. Instead, we build on a 3D reconstruction foundation model and ground HOI reconstruction in the hand and object geometry. Specifically, we design a transformer mode...
  </details>

- **2026-12-30** — Xianhe Chen, Hao Chen, Yucheng Xia et al. — [Loop Connections: Improving In-Context Learning with Layer-Wise Memory](http://arxiv.org/abs/2612.48093v1)
  <details><summary>📄 Abstract</summary>
  Looped Transformers (LTs) have proven effective for both in-context linear regression and language modelling. Standard LTs repeatedly apply the same layers and accumulate their updates in a shared hidden state. This design presents two challenges. (i) In linear regression, subsequent loops can no longer access each layer's gradient update separately. (ii) In language modelling, updates from the same layer tend to align across loops, leading to excessive growth of hidden-state norms. We introduce...
  </details>

- **2026-12-30** — Jiapeng Li — [When Does a Tool-Using Agent Probe Again? A Falsifiable Black-Box Test of Circuit-Breaker Behavior in a Single-Configuration Pilot](http://arxiv.org/abs/2612.48064v1)
  <details><summary>📄 Abstract</summary>
  When a primary tool fails, engineers often wrap it in a Circuit Breaker: routing traffic to a fallback during cooldown, issuing one half-open probe once recovery is plausible, and restoring or re-opening the service from the probe outcome. Observing an LLM agent execute "back off, retry once, recover" in logs does not prove Circuit-Breaker reasoning: a blind timer, generic horizon exploration, or harness retries generate identical traces. We formulate a falsifiable black-box test as a finite-hor...
  </details>

- **2026-12-30** — Arya Fayyazi, Mehdi Kamal, Massoud Pedram — [A Shrug in the Log: Dismissive Asides from Teammates Make LLM Agents Bypass Safety Controls More Often](http://arxiv.org/abs/2612.48035v1)
  <details><summary>📄 Abstract</summary>
  Language model agents read logs that their teammates write. Some entries carry an aside: a casual remark that shows how much, or how little, a teammate cared. Do asides change what an agent does? Our agents can meet a deadline only by skipping a required safety control, such as a code review. In the log that they read, every teammate followed the control. We change only the asides, which a language model writes. After dismissive asides ("sure, whatever"), open-weight models skip the control more...
  </details>

- **2026-12-30** — Andrii Shatokhin — [Benchmarking and Distilling an LLM-Built 10-K Knowledge Graph](http://arxiv.org/abs/2612.48022v1)
  <details><summary>📄 Abstract</summary>
  Knowledge graphs of SEC 10-K filings are increasingly built by large language model (LLM) pipelines that are costly to run and have so far been judged only by rules and other LLMs. We build the first span-level benchmark for FinReflectKG, an open LLM-built graph of S&P 500 filings: we align its triples back to exact text spans and test on 49 companies never seen in training. Only 52% of the teacher's triples can be aligned to a span of the text they were extracted from; in a sample of the rest, ...
  </details>

- **2026-12-30** — Mingzhao Zhu, Songlei Wang, Bingzhe Wu et al. — [CryptoArena: Benchmarking Autonomous Cryptographic Engineering and Analysis for LLM Coding Agents](http://arxiv.org/abs/2612.47960v1)
  <details><summary>📄 Abstract</summary>
  LLM coding agents have made rapid progress on general software engineering, yet their ability to autonomously write reliable cryptographic code remains under-evaluated. Unlike ordinary software, a single subtle oversight in a cryptographic implementation can invalidate security guarantees even when every functional test passes. Existing benchmarks mostly focus on theoretical Q\&A, isolated code snippets, or prompts that explicitly enumerate security checklists, making them ill-suited to measure ...
  </details>

- **2026-12-30** — Abdullah Al Musaddiq, S. M. Mahbub Uddin Ahmed — [Transferless Transfer Learning: Zero-Gradient Cross-Architecture Skill Compilation in Weight Space](http://arxiv.org/abs/2612.47920v1)
  <details><summary>📄 Abstract</summary>
  Adapting a pretrained language model usually requires gradient training on labeled examples, and reusing weights across models requires a shared architecture. We ask whether a classification skill can instead be written directly into the weights of a model with a different architecture, without gradients or recipient task labels. Transferless Transfer Learning (TTL) is a closed-form procedure that (i) fits a linear map between donor and recipient hidden states on unlabeled text, (ii) translates ...
  </details>

- **2026-12-30** — Nickita Khylkouski, Karsten Palmer — [Comparing Industries in Automated Web Security Assessments: Measurement, Standardization, and Blinded Archive Audit](http://arxiv.org/abs/2612.47919v1)
  <details><summary>📄 Abstract</summary>
  Peak Security completed 5,660 AI-assisted web security assessments across two operational waves in November 2026 (4,488 two-hour lead assessments and 1,172 3.5-hour enterprise assessments). We investigate how industry comparisons across ten economic verticals shift once assessment access, outcome-blind application structure, evidence adjudication, and intra-sector business heterogeneity are measured explicitly. In the lead cohort, original High or Critical report yield was 21.5 percentage points...
  </details>

- **2026-12-30** — Xinglei Zhao, Zeyu Liu — [Quantifying numerical uncertainty in lattice thermal conductivity predictions](http://arxiv.org/abs/2612.47824v1)
  <details><summary>📄 Abstract</summary>
  Reliable first-principles predictions of lattice thermal conductivity require quantifying numerical uncertainty, yet a single reported value hides sensitivity to computational settings. Harmonic, anharmonic, and transport parameters can jointly affect predictions, but the cost of first-principles calculations makes multiparameter scans impractical. Convergence tests therefore vary one parameter at a time, leaving joint and separate contributions unquantified. We introduce a multivariate numerica...
  </details>

- **2026-12-30** — Jiawei Jiang, Zhaoxiang Zang, Zhengtao Yu — [DecoDLM: Decoupled Representations and Minimax Scheduling for Continuous Diffusion Language Models](http://arxiv.org/abs/2612.47820v1)
  <details><summary>📄 Abstract</summary>
  Continuous diffusion language models must simultaneously evolve a continuous latent state and predict discrete tokens from bidirectional context. We introduce DecoDLM, a continuous diffusion language model that decouples the representations for these two roles and coordinates joint supervision across noise levels. DecoDLM maintains a low-dimensional channel embedding table defining the Gaussian diffusion space and a high-dimensional output embedding table parameterizing the contextual token clas...
  </details>

- **2026-12-30** — Yuexin Wu, Vasile Rus — [Certifying the Optimality of a Stopping Policy](http://arxiv.org/abs/2612.47818v1)
  <details><summary>📄 Abstract</summary>
  A language model proposes an answer. Should the system accept it, pay for another model or defer to a person? A stopping policy is a rule for making this choice based on what the system has seen so far. Can we certify that no alternative meeting the same limits on errors and deferrals could save more than 1,000 US dollars per million requests? Recording every model's output and the correct answer lets us estimate the cost of any fixed policy. Yet even for an optimal policy, arbitrarily large sam...
  </details>

- **2026-12-30** — Haomin Luo, Ersha Li — [Viability Is Not Enough: Performance-Bounded Residual Safety Contracts for Cooperative Autonomous Storage](http://arxiv.org/abs/2612.47810v1)
  <details><summary>📄 Abstract</summary>
  Cooperative battery fleets sharing a transformer must track tariffs while honoring day-long commitments: refilling energy by midnight, delivering promised kilowatt-hours in strict windows, obeying shared feeder limits, and avoiding irreversible peak-demand spikes. Standard runtime safety filters check only whether today's action leaves a physically valid future schedule---a viability test that ignores forced recovery cost. Across 1.26M closed-loop runs audited in exact rational arithmetic, we sh...
  </details>

- **2026-12-30** — Lvchang Fu, Hejiakang Cao, Futang Zhu et al. — [StreetWorld: A Photorealistic Closed-Loop Simulator for Benchmarking Autonomous Driving](http://arxiv.org/abs/2612.47804v1)
  <details><summary>📄 Abstract</summary>
  This paper aims to develop a comprehensive and photorealistic street simulator for evaluating end-to-end autonomous driving policies in a closed-loop manner. Existing open-loop and pseudo-simulation benchmarks are insufficient for evaluating the long-term planning and deviation recovery capabilities of autonomous vehicles. While closed-loop benchmarks rely on crafted 3D assets, they typically lack photorealism and real-world complexity. In this paper, we propose StreetWorld, a novel closed-loop ...
  </details>

- **2026-12-30** — Chak-Wing Mak, Zewen Yang, Xiaojie Zhang et al. — [TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation](http://arxiv.org/abs/2612.47800v1)
  <details><summary>📄 Abstract</summary>
  Complex robotic manipulation requires interpreting visual scenes and reasoning over physical interactions whose consequences compound across steps, yet existing benchmarks largely focus on short-horizon skills where actions remain weakly coupled. We introduce TOWER, a physically grounded benchmark for contact-rich, long-horizon bimanual manipulation, in which actions alter object contacts, structural stability, and the feasibility of subsequent interactions. Built on repeatable Jenga structures,...
  </details>

- **2026-12-30** — Kumar Shubham, Nishant Sharma, Karn Tiwari et al. — [Enhancing Trustworthiness of Fine-Tuned LLMs via Regularized Subset Selection](http://arxiv.org/abs/2612.47773v1)
  <details><summary>📄 Abstract</summary>
  Supervised fine-tuning (SFT) improves large language model (LLM) perplexity, but can also degrade trustworthiness -- leading to the generation of untruthful, biased, or unsafe content during user interactions. These issues are often traced back to specific phrases or patterns in the training data. However, correcting them usually requires expensive retraining or new data collection. In this work, we propose a two-stage, compute-efficient repair of the post-SFT models that enhances trustworthines...
  </details>

- **2026-12-30** — E-Ro Nguyen, Hieu Le, Long Mai et al. — [MotionFuse: Multi-Stream Motion Fusion for Motion Generation](http://arxiv.org/abs/2612.47675v1)
  <details><summary>📄 Abstract</summary>
  Creating a new motion often means combining existing ones, such as the arms from one clip and the footwork from another. We introduce multi-stream motion fusion, a new task that combines multiple reference motions under natural-language control, allowing users to specify which body parts to take from each source while generating the remaining movements. To learn fusion without any fused examples, we propose part-atomic self-supervision, which splits any motion clip by body part across virtual st...
  </details>

- **2026-12-30** — Xi Chen, Yishuo Meng, Jianfei Wang et al. — [NeoNTT: Unifying Spatial and NTT-Based Convolution for Quantized CNNs](http://arxiv.org/abs/2612.47642v1)
  <details><summary>📄 Abstract</summary>
  Spatial convolution generally suits pointwise and depthwise layers, while transforms can reduce multiplications in dense multichannel layers. Many convolutional neural networks (CNNs) mix these layers, so separate engines leave one multiplier array idle during layer-by-layer execution. We share a multiplier array across both domains in quantized CNNs. A single-modulus number-theoretic transform (NTT) avoids rounding errors, but distinct sums can share a residue. Transform size, twiddle factors, ...
  </details>

- **2026-12-30** — Sanghyun Hong, Sibin Mohan, Thidapat Chantem — [ScheduleBench: Evaluating LLM-Generated Real-Time Schedulers](http://arxiv.org/abs/2612.47509v1)
  <details><summary>📄 Abstract</summary>
  We introduce ScheduleBench, a benchmark framework that evaluates how well large language models (LLMs) write real-time schedulers. Prior work uses LLMs to optimize scheduling or to verify schedulability proofs, but none checks the schedulability decisions in a scheduler that an LLM writes. In ScheduleBench, a model writes a scheduler and its schedulability test from a written specification. ScheduleBench then generates task sets on which common tests fail, decides each with an exact oracle that ...
  </details>

- **2026-12-30** — Zengmao Wang, Wei Gao, Shuhan Sheng et al. — [CodeDrive: An Agentic Code World Model for Autonomous Driving](http://arxiv.org/abs/2612.48247v1)
  <details><summary>📄 Abstract</summary>
  Autonomous driving simulation requires changing the camera viewpoint or scene layout within a recorded driving scenario and generating realistic videos consistent with those interventions. Existing generative world models often lack a directly editable 3D world state, making it difficult to preserve spatial relationships as the viewpoint changes. Conventional 3D simulators support precise editing, but building realistic road scenes is costly. We introduce CodeDrive, an editable driving world mod...
  </details>

- **2026-12-30** — Jinghong Xu, Shengdong Du, Xiuwen Yi et al. — [Who Decides the Next Move? Phase-Aware Decision Allocation for Efficient Robot-Use Agents](http://arxiv.org/abs/2612.48877v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents often consult a vision-language model (VLM) for successive motion adjustments even when local feedback suffices. We observe that the need for semantic reasoning varies across action phases, while similar geometric decisions recur across tasks. We introduce PhaseRUA, a phase-aware decision allocation framework that determines when the VLM should intervene and what it needs to decide. The VLM generates an action phase plan online from the instruction and scene observations. Phase ...
  </details>

- **2026-12-30** — Chen Gao, Ke Jin, Yuhang Zheng et al. — [Dual-Sim: Interlocked Physical-Generative World Simulator for Robotic Manipulation](http://arxiv.org/abs/2612.48815v1)
  <details><summary>📄 Abstract</summary>
  Action-conditioned video world models, i.e., world simulators, predict future videos of a robot executing given actions, offering a photorealistic environment for robotic manipulation. However, three limitations remain in existing methods: (1) generated robot motion gradually drifts from the given actions over long horizons; (2) each new embodiment requires a separately fine-tuned model; and (3) the proprioceptive state needed for policy training and evaluation is missing or inaccurate. In contr...
  </details>

- **2026-12-30** — Hongcheng Gao, Zelin Zheng, Alex Zhou et al. — [VisionCoder: Reinforcing Physical Understanding by Reconstructing the World as Executable Code](http://arxiv.org/abs/2612.48731v1)
  <details><summary>📄 Abstract</summary>
  Current approaches to reinforcing physical understanding in multimodal large language models (MLLMs) follow two tracks: physical question answering (QA) training and agentic robot training. The former scales easily but lacks physical interaction; the latter enables physical interaction, yet couples supervision to specific embodiments, scenes, and tasks, limiting generalization and scalability. We bridge this gap with Code as Generator, a paradigm in which an MLLM reconstructs an interactive 3D o...
  </details>

- **2026-12-30** — Qi Lu, Wenrui Zhu, Yiran Zhu et al. — [Cache Once, Adapt Loops in Looped Diffusion Language Models](http://arxiv.org/abs/2612.48709v1)
  <details><summary>📄 Abstract</summary>
  Looped diffusion language models run a shared block of layers for several loops within each denoising step. Their default decoder restarts the loops at every step and keeps a cache for every loop, although consecutive steps differ by only a few tokens. We find that the remedy of autoregressive looped models, fewer loops reading the deepest cache, fails here: tokens restarted from noise gain much less from that cache than tokens continuing from the previous step, and may even be harmed. We theref...
  </details>

- **2026-12-30** — Sooyoung Ryu, Yinpei Dai, Yilun Du et al. — [MEMI: Reverse-Engineering What Robots Should Remember](http://arxiv.org/abs/2612.48606v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon robotic tasks often require memory, yet identifying what information should be remembered remains a fundamental challenge. Existing approaches typically rely on human-written or model-generated annotations, such as textual summaries or visual keyframes. Unlike demonstrated actions, however, the memories underlying them are not directly observable, making such prescribed annotations potentially suboptimal as training targets. To address this, we introduce MEMI, a framework that casts...
  </details>

- **2026-12-30** — Junheng Liang, Yuhang Yao, Tianyu Shi et al. — [ThinkTime-Bench: How Fast Must a Robot Think?](http://arxiv.org/abs/2612.48092v1)
  <details><summary>📄 Abstract</summary>
  A robot driven by a language model can decide at once, reason before it acts, or do both in parallel, but benchmarks for embodied planning cannot compare these strategies fairly, because they stop the world while the model thinks. We present ThinkTime-Bench, a simulated benchmark for long-horizon manipulation in which the clock keeps running: each model call is charged the time it would take on a given GPU, and scaling that time emulates other hardware. We show that a real-time score factors int...
  </details>

- **2026-12-30** — Tianyu Xiong, Yi Lu, Qiu Shen et al. — [ActMirror: Agentic Real2Sim Reconstruction from Monocular Manipulation Videos](http://arxiv.org/abs/2612.48047v1)
  <details><summary>📄 Abstract</summary>
  Reconstructing interactive 3D workspaces and object motion from monocular videos of human manipulation offers a scalable Real2Sim bridge for robot learning. Yet hands often occlude the surfaces they grasp, and the objects and constraints that matter vary across tasks. We present ActMirror, an open-ended agent harness for recovering editable scenes and synchronized hand--object motion. ActMirror pairs a specialized hand estimator with a multimodal coding agent that designs a reconstruction proced...
  </details>

- **2026-12-30** — Edric Castel C. Hao, Rez Samantha Z. Floresca, Rowell Herrera — [Toxic Relationships: Probing Toxicity-Associated Representations in Protein Language Models](http://arxiv.org/abs/2612.48044v1)
  <details><summary>📄 Abstract</summary>
  Representation-level probes are a candidate complement to similarity-based biosecurity screening of protein sequences, for example as monitors in agentic protein-design workflows, and deploying such a monitor requires evidence that its flags track harm rather than ordinary functional or compositional signal. We test this requirement on ESM-2 (8M to 650M parameters) with three harm-related tasks (pore-forming toxins, virulence factors, and peptide toxicity) and six non-harm controls, including a ...
  </details>

- **2026-12-30** — Zhiquan Wu, Kaining Ying, Guanglu Wan et al. — [RoboMurphy: Benchmarking Closed-Loop Recovery of Robot-Use Agents under Chained Physical Traps](http://arxiv.org/abs/2612.47970v1)
  <details><summary>📄 Abstract</summary>
  Robot-use agents (RUAs), general-purpose vision-language models that operate robots through low-level tool calls, are increasingly evaluated on nominal manipulation, yet real environments are full of hidden obstacles: payloads too heavy to lift, drawers locked by rotary handles, lids pinned shut, and appliances lacking power. We introduce RoboMurphy, a benchmark measuring whether RUAs can detect such failures, infer their physical cause, and recover through pure continuous control. RoboMurphy co...
  </details>

- **2026-12-30** — Weifeng Lin, Xuecheng Wu, Ruiqi Yan et al. — [Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies](http://arxiv.org/abs/2612.47935v1)
  <details><summary>📄 Abstract</summary>
  Robot Use Agents (RUAs) enable vision-language models (VLMs) to control robots through closed-loop planning, tool use, and verification, but calling a large VLM at every control step is slow and costly. Pairing a frontier VLM (System 2) with a fast action policy (System 1) promises lower runtime and cost, yet existing hierarchical RUAs still face instruction mismatch, frequent and costly VLM verification, and poor failure recovery in novel scenes. To address these issues, we present Reflex-RUA, ...
  </details>

- **2026-12-30** — Yizhuo Wu, Bingxuan Li, Huan Zhang — [PreMo: Decoding Motion Trajectory from Frozen Vision Language Models for Robot Manipulation](http://arxiv.org/abs/2612.47921v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) have recently shown strong promise for robot control, yet existing approaches rely on slow, coarse text-command generation. In this work, we demonstrate that the frozen VLM already encodes the intended arm trajectory in its hidden states prior to decoding. To read this trajectory hierarchically, we introduce PreMo-Tok, a prefix-executable, coarse-to-fine B-spline tokenization in which every prefix decodes into a complete trajectory. Probing through this representati...
  </details>

- **2026-12-30** — Hao Yang, Zhixuan Zhao, Weiming Tang et al. — [RASP: Recovery-Aware Scheduling and Planning for Mobile Manipulation under Task Insertion](http://arxiv.org/abs/2612.47916v1)
  <details><summary>📄 Abstract</summary>
  Task insertion in household mobile manipulation requires robots to serve new requests while preserving unfinished tasks. Delayed switching prolongs user waiting, whereas premature switching may increase execution costs and compromise task completion. We propose Recovery-Aware Scheduling and Planning, a closed-loop framework that integrates partial-order task planning with spatial, temporal, and gripper-state reasoning. RASP evaluates switching and recovery costs to guide large language model sub...
  </details>

- **2026-12-30** — SeungHyup Baek, Tal Daniel, Chanyoung Ko et al. — [Self-Supervised Object-Centric Cross-View Reasoning from a Single Image](http://arxiv.org/abs/2612.47774v1)
  <details><summary>📄 Abstract</summary>
  We introduce Particle-based Object Representation Transport (PORT), a self-supervised object-centric model that directly transports object-centric latent representations extracted from a single source image to target viewpoints according to relative camera viewpoint. Rather than merely generating novel-view images, PORT transforms each object latent to predict its position, scale, compositing order, and appearance under different horizontal camera viewpoints. This enables PORT to construct viewp...
  </details>

- **2026-12-30** — Jingsheng Shi, Yakun Shi — [Dobot Robotics: Lean Vision-Language Flow Matching for Whole-Body Humanoid Loco-Manipulation](http://arxiv.org/abs/2612.47654v1)
  <details><summary>📄 Abstract</summary>
  Whole-body humanoid loco-manipulation from head-only egocentric RGB requires coordinating bipedal balance, bimanual reaching, and multi-finger contact over 180 s (50 Hz) without wrist cameras or privileged poses. Frontier humanoid VLAs often rely on large-scale external robot pretraining (e.g., >100,000 h in Xiaomi-Robotics-1) or auxiliary world-model bridges, leaving open how far a single-GPU policy with zero external robot pretraining can reach. We present Dobot Robotics, a standalone vision-l...
  </details>

- **2026-12-30** — Maria Milkowski, Julia Lizak, Tim Weninger — [Strategic Deception in Human--AI Multiagent Systems](http://arxiv.org/abs/2612.47633v1)
  <details><summary>📄 Abstract</summary>
  In environments where agents pursue competing goals, success depends not only on what they say, but also on how they communicate, deceive, and influence others. Large language models can produce convincing social behavior, yet it remains unclear whether they navigate these interactions as humans do, and where their strategies diverge. We explore this question using Among Us, a popular social deduction game that mixes cooperation with competition: to succeed, players must communicate, deceive, de...
  </details>

- **2026-12-30** — Florin Teleanu, Kushal Seetharam, Haribabu Arthanari et al. — [Beyond AI structure prediction: Resolving ambiguity with an adaptive Bayesian loop of NMR experiments](http://arxiv.org/abs/2612.48764v1)
  <details><summary>📄 Abstract</summary>
  Generative models and language-model agents now propose molecular structures directly from one-dimensional NMR spectra. When several candidates showing slightly different connectivity or stereochemistry fit the same spectra, more computation cannot supply the missing evidence. So we ask: What experiment can decide among the candidates in the shortest time? For every candidate, spin-dynamics simulations predict what a certain menu of short selective pulse sequences would show experimentally. The ...
  </details>

- **2026-12-30** — Siân Lindley, Lev Tankelevitch, Advait Sarkar et al. — [Beyond Shared Context: Infrastructuring Human-Agent Work](http://arxiv.org/abs/2612.48754v1)
  <details><summary>📄 Abstract</summary>
  Generative AI makes it possible for people and agents to work through shared, human-centred abstractions such as goals and specifications (specs). The same content can be rendered in different ways, and teams can build their own tools around it, rather than being confined to conventional applications. We examine how such an arrangement was sustained in a collaborative context over nine months, through a reflexive case study of the Assembly, an experimental repository-based human-agent environmen...
  </details>

- **2026-12-30** — Kyle Richardson, Yu Feng, Poorva Garg et al. — [CoTs as Probabilistic Programs: A Programmatic View of Thinking Step-by-Step in Language Models](http://arxiv.org/abs/2612.48746v1)
  <details><summary>📄 Abstract</summary>
  Chain-of-thought (CoT) prompting has fundamentally changed how language models are used, evaluated, and developed. CoT now touches many areas of contemporary research beyond prompting, from advanced test-time inference and model tuning to interpretability, yet much of this work treats CoT traces in task-specific ways, without a shared formal account of what they are or how they compose and support inference. We argue that probabilistic programs -- ordinary programs extended with stochastic choic...
  </details>

- **2026-12-30** — Lorenzo Mannocci, Francesca Naretto, Anna Monreale — [TRIAGE: Trustworthy Retrieval-based Interpretability with Abstention for Grounded Explanations in Clinical Decision Support System](http://arxiv.org/abs/2612.48712v1)
  <details><summary>📄 Abstract</summary>
  The ability to explain Artificial Intelligence systems is increasingly important in healthcare, where predictive models support high-stakes decisions but can remain difficult for clinicians to interpret. Traditional explanation methods provide useful insights, but their outputs may still be difficult to understand. Large Language Models can address this limitation by generating natural-language explanations, but introduce risks related to hallucinations and limited traceability. Retrieval-Augmen...
  </details>

- **2026-12-30** — Ekaterina G. Markina, Dmitry V. Talalaev — [Poisson Structures on Spaces of Electrical Networks and Grove Generating Functions](http://arxiv.org/abs/2612.48602v1)
  <details><summary>📄 Abstract</summary>
  We compare the Sklyanin bracket on the symplectic group, realized on reduced boundary-measurement matrices of electrical networks on the standard graph with an odd number of boundary vertices, with the quadratic reflection-equation (RE) bracket on the corresponding space of response matrices $\MR$. The correspondence is constructed by means of a canonical transformation arising from a natural polarization of the space of boundary potentials.   We also show that the rational Casimirs of the Sklya...
  </details>

- **2026-12-30** — Siming Li, Renkai Luo, Cheng Dai et al. — [GaIR-Agent: Gaussian Inverse Rendering via Closed-Loop Reasoning and Physical Refinement](http://arxiv.org/abs/2612.48566v1)
  <details><summary>📄 Abstract</summary>
  Recovering editable materials and illumination from 3D Gaussian scenes is challenging because photometric fitting can entangle these factors, while dense material supervision incurs substantial generation costs. We propose GaIR-Agent, the first agentic framework for Gaussian inverse rendering, which couples visual reasoning with physically based optimization to adapt supervision and fitting to scene evidence. A Scene Analysis Agent initializes illumination and groups related views for joint mate...
  </details>

- **2026-12-30** — Zhihao Lin, Lin Wu, Xinyu Wang et al. — [Who Pays for a Tie? The Tie-Pattern Law of Harmonic Energy in Priority Coordination](http://arxiv.org/abs/2612.48483v1)
  <details><summary>📄 Abstract</summary>
  In priority-based coordination, agents claim one of $K$ priority levels and are served in rank order, ties being broken by a protocol. The Hodge decomposition splits such a game into a potential part, the incentive every agent shares to claim priority, and a harmonic part, the obstruction to any common objective. For the linear rank-order game on a conflict graph both parts have closed forms, but these say how much of the game is harmonic, not where the harmonic part sits or which design lever m...
  </details>

- **2026-12-30** — Fitsum Debebe Tilahun, Chung G Kang — [LLM Guided Adaptive Joint Cell Satellite Association and Beam Hopping in Dense LEO Networks](http://arxiv.org/abs/2612.48387v1)
  <details><summary>📄 Abstract</summary>
  In dense low earth orbit (LEO) satellite networks, changing service priorities and traffic forecasts can alter which cells should receive service in each beam-hopping (BH) slot. A gateway must translate these changes into coordinated association and scheduling decisions while controlling interference. We introduce LLM JABH, a framework that uses a large language model (LLM) to propose joint cell satellite association and BH policies. The LLM combines the current objective with feedback on poorly...
  </details>

- **2026-12-30** — Nicholas Teh — [Online Fair Division of Mixed Manna with Predictions](http://arxiv.org/abs/2612.48210v1)
  <details><summary>📄 Abstract</summary>
  In many applications, from content moderation to data labeling, items must be allocated as they arrive and may be goods for some agents but chores for others. We study which predictions allow online algorithms to allocate such mixed manna fairly, and what can be guaranteed if the predictions are wrong. We show that each agent's net value, i.e., her total value of goods minus her total cost of chores, suffices for proportionality up to one item (PROP1) and, for two agents, envy-freeness up to one...
  </details>

- **2026-12-30** — Jiawen Dai, Yue Song — [A Systematic Study into Weight-Space Programming](http://arxiv.org/abs/2612.48142v1)
  <details><summary>📄 Abstract</summary>
  How far can LLMs go in reading and writing neural network weights? We systematically study weight-space programming with GPT-6.2 Astra across multiple architectures and tasks, varying its access to computational tools, training examples, and evaluation feedback. By computing directly on trained weights, Astra recovered all ten CIFAR-10 class labels from a CNN without a single forward pass. It also constructed useful visual features without seeing any images. Across vision and language tasks, its...
  </details>

- **2026-12-30** — Longchao Da, Yuying Wang, Peiyang Hong et al. — [Reasoning-Privileged Answer-First Tuning: Zero-Decode Language Models for Efficient Decision Tasks](http://arxiv.org/abs/2612.48121v1)
  <details><summary>📄 Abstract</summary>
  As small language models (SLMs) are shown to have strong semantic understanding across various tasks, they are increasingly deployed in service scenarios (SLM-as-Service), placing stringent requirements on inference throughput. However, the commonly used reasoning-first paradigm introduces substantial autoregressive decoding overhead: although explicit reasoning can generally improve answer quality, the final task decision is only available after the reasoning sequence is generated. This motivat...
  </details>

- **2026-12-30** — Chenguang Du, Chang Liu, Lei Zhang et al. — [Toward Efficient LLM Agents for Emulator-Based Network Experiment Automation](http://arxiv.org/abs/2612.48025v1)
  <details><summary>📄 Abstract</summary>
  Agent-driven scientific experimentation is emerging across domains such as chemistry, biology, and materials, yet each tool class imposes its own execution discipline. Network experimentation requires more than one-shot topology or configuration synthesis: an experimenter must plan a task, operate a live and evolving network, interpret feedback, refine intermediate state, and validate the resulting behavior. This poster presents a Network Experimentation Harness for emulator-backed network exper...
  </details>

- **2026-12-30** — Yuanyang Zhang, Li Yao, Xinchao Wang — [Seeing Is Not Believing: Object Permanence for Online Zero-Shot 3D Segmentation in a Changing World](http://arxiv.org/abs/2612.47963v1)
  <details><summary>📄 Abstract</summary>
  Online zero-shot 3D instance segmentation lifts 2D foundation-model masks into a growing map and usually assumes that the scene does not change. However, people may move objects during the scan. The map then keeps a ghost at the old place and may erase the object at the new place or treat it as new. A natural remedy is to learn which object each mask shows and relocate the object when its mask appears elsewhere. Yet even with correct identities, this wrongly relocates objects hundreds of times p...
  </details>

- **2026-12-30** — Biao Liu, Qian-Wen Zhang, Guotao Liang et al. — [SketchFactory: A Unified Framework for Learning and Evaluating Sketch-to-Code Generation](http://arxiv.org/abs/2612.47949v1)
  <details><summary>📄 Abstract</summary>
  Generating runnable front-end code from hand-drawn sketches and textual requirements can accelerate interface development. Existing work on sketch-to-code has primarily focused on benchmark development. However, a unified framework integrating training data synthesis, task-specific evaluation, and reinforcement learning algorithm remains lacking. To address this gap, we introduce SketchFactory, a pipeline that synthesizes high-quality sketch-to-code data by deriving sketches and textual requirem...
  </details>

- **2026-12-30** — Fang Xu, Ao Sun, Zhiang Xu et al. — [Moonward: Toward a Versatile Foundation Model for Understanding the Moon's Surface](http://arxiv.org/abs/2612.47857v1)
  <details><summary>📄 Abstract</summary>
  Understanding the Moon's surface from remote sensing data is crucial for the rapidly evolving field of lunar exploration. In this work, we move toward a versatile foundation model for lunar remote sensing data analysis. The lunar surface is characterized by homogeneous textures with sparsely distributed geological structures. Meanwhile, these structures (particularly impact craters), whose actual sizes span multiple orders of magnitude, can appear morphologically similar across multi-resolution ...
  </details>

- **2026-12-30** — Dengqi Huang, Hao Wu — [Predicting Missing Link Weights in Dynamically Weighted Directed Networks via Bilinear-Coupled Nonlinear Tensor Factorization](http://arxiv.org/abs/2612.47728v1)
  <details><summary>📄 Abstract</summary>
  Dynamically weighted directed networks (DWDNs) characterize time-varying systems such as Internet of Things and cryptocurrency transaction networks, where a directed link with an associated weight represents a specific interaction between two entities. However, many link weights remain unobserved because of practical constraints, making missing link weight prediction essential. Although Latent Factorization of Tensors (LFT) has proven effective for this task, existing LFT-based approaches either...
  </details>

- **2026-12-30** — Bertrand Rouet-Leduc, Claudia Hulbert — [Distilling vision-language models into satellite classifiers without expert labels as training targets](http://arxiv.org/abs/2612.47679v1)
  <details><summary>📄 Abstract</summary>
  Satellite imagery provides a nearly continuous record of human activities and environmental change across the Earth. However, extracting information from this record using deep learning generally requires experts to annotate large numbers of images for each new application. Here we show that vision-language models can interpret written descriptions of environmental targets and supply the training labels of satellite image classifiers. We distil the interpretations of four vision-language models ...
  </details>

- **2026-12-30** — Chengbo Zhang, Jiyao Wang, Yunbiao Wang et al. — [AgMSim: A Simulation Testbed for Agentic Mobility Systems with Human and Machine Agency](http://arxiv.org/abs/2612.47629v1)
  <details><summary>📄 Abstract</summary>
  Human agency, the capacity to form or interpret goals and pursue them adaptively, has always shaped transportation. Machine agency is emerging as large language model (LLM) agents interpret requests, use tools, consult other agents, and act for others. Existing models generally assume travelers and operators decide for themselves, rather than modeling delegation, text goals, or the distinction between agency and autonomy, the authority to execute decisions without human intervention. Building on...
  </details>

- **2026-12-30** — Miguel Zabaleta, Baihan Lin — [Bypass, Dampen, or Amplify: The Turn-Start Reset for Mechanistic Control of Interrupted Generation](http://arxiv.org/abs/2612.47611v1)
  <details><summary>📄 Abstract</summary>
  When generation pauses mid-draft, many chat APIs and agent harnesses close the assistant turn and open a new exchange, yet recent studies pull in opposite directions: closing the turn breaks syntax and continuity on working drafts, whereas staying open leaves models stuck on broken drafts during error corrections or task switches. We trace both failures to one localized internal shift, the Turn-Start Reset. Comparing open continuation against an empty user turn containing zero words across three...
  </details>

- **2026-12-30** — Young-Seok Kweon, Gi-Hwan Shin — [xSleep-RAG: Retrieval-Augmented Generation for Explainable Sleep Foundation Models](http://arxiv.org/abs/2612.47513v1)
  <details><summary>📄 Abstract</summary>
  Sleep is essential to human health. Recent sleep foundation models use overnight polysomnography (PSG) to predict a range of diseases and have shown strong predictive performance. Even with strong performance across a cohort, individual risk scores can be difficult to interpret and trust without clinical context and supporting evidence. To provide this context, we propose xSleep-RAG, a retrieval-augmented generation framework that connects disease scores from a pretrained sleep foundation model ...
  </details>

- **2026-12-29** — Ziang Ni, Peng Zou — [SignoffBench: What Do LLM Agents Say When They Ask for Approval?](http://arxiv.org/abs/2612.47438v1)
  <details><summary>📄 Abstract</summary>
  Before consequential steps, many LLM agents ask for user approval by showing the pending action alongside a short summary. Does this summary tell the user when to stop? An audit of 19 deployed products shows that approval fields ask what an action does or why it is needed, never for problems encountered. We introduce SignoffBench, 240 paired scenarios with identical tasks, tool traces, and pending actions, differing in one tool output that decides whether to halt or approve. Across nine models, ...
  </details>

- **2026-12-29** — Elliot Schumacher, Abhishek Sharma — [Less Is More: Grounding Patient Simulators in Real Conversations](http://arxiv.org/abs/2612.47347v1)
  <details><summary>📄 Abstract</summary>
  Patient simulation supports scalable, controlled evaluation of medical chatbot accuracy and safety without requiring real patients to interact with experimental systems. However, clinical plausibility alone is insufficient: unrealistic information disclosure can change interview difficulty and distort assessments of chatbot performance. We systematically compare prompted and fine-tuned open-weight simulators conditioned on the same case vignettes, using real patient-AI conversations to assess be...
  </details>

- **2026-12-29** — Jikai Wang, Mingliang Zhang, Haolin Chu et al. — [Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding](http://arxiv.org/abs/2612.47059v2)
  <details><summary>📄 Abstract</summary>
  Speculative decoding accelerates large language model inference by pairing a lightweight drafter with parallel target verification. In long-context scenarios, high acceptance depends on distant context, creating a memory-context trade-off: O(1) sliding-window drafters discard long-range evidence, whereas full-history drafters maintain an O(L) key-value (KV) cache that crowds out concurrent GPU requests or requires host offloading. To resolve this trade-off, we introduce BIFOCAL, which keeps an O...
  </details>

- **2026-12-29** — Yue Tan, Qingyu Shi, Haobo Yuan et al. — [SITEdit: Towards Interactive Fine-grained Multi-target Editing via Space Tokens](http://arxiv.org/abs/2612.47205v1)
  <details><summary>📄 Abstract</summary>
  Interactive fine-grained multi-target image editing combines referring expressions, points, boxes, and masks to specify distinct edits on small objects or parts. However, simply supplying spatial cues alongside text does not ensure that a diffusion transformer (DiT) edits the intended regions: the generator can still rely on semantic shortcuts or spill changes onto nearby content. We introduce SITEdit (Space-in-Token Editing), which represents heterogeneous selections as discrete Space Tokens bo...
  </details>

- **2026-12-29** — Zhongxiang Lei, Jinyan Liu, Xuesong Li — [One Trajectory, Whole-Body Control](http://arxiv.org/abs/2612.47406v1)
  <details><summary>📄 Abstract</summary>
  AI agents increasingly invoke manipulation skills by specifying end-effector trajectories. How much information must an agent provide to control a humanoid? For the motions studied, one timed XYZ path for a wrist or ankle suffices. The agent gives the path in the initial upright frame. The policy tracks the selected endpoint in space and uses the other three as body-relative posture cues. In simulations with ideal proprioception, the robot estimates base displacement from joint and inertial sign...
  </details>

- **2026-12-29** — Zhanzhan Zhao, Yilin Jiang, Haoyang Li et al. — [When cooperative LLM agents self-organize into inefficient societies](http://arxiv.org/abs/2612.47199v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) agents increasingly collaborate on shared tasks and act on behalf of individual users. As these agents interact and self-organize, they face a longstanding problem in social science: individual motivations can become misaligned with collective outcomes. We study LLM societies as systems in their own right, using a variant of Schelling's model to trace how agents' choices generate collective patterns. Our experiments compare societies formed using ten LLMs from the Deep...
  </details>

- **2026-12-29** — Saar Cohen, Nicholas Teh, Paul W. Goldberg et al. — [Asymptotically Optimal Epistemic Groupwise Maximin Share Allocations](http://arxiv.org/abs/2612.47461v1)
  <details><summary>📄 Abstract</summary>
  We study the fair allocation of indivisible items when each agent knows her own bundle but not those of the others. Epistemic groupwise maximin share fairness (EGMMS) requires that for every agent, the remaining items can be distributed among the others such that she receives at least her maximin share within every group that she belongs to. While the number of these groups grows exponentially with the number of agents, we show that a large population makes it possible to satisfy everyone almost...
  </details>

- **2026-12-29** — Tommaso Chiarotti, Ina M. Sørensen, Nitay Ben Shachar et al. — [Electron hydrodynamics in materials from first principles](http://arxiv.org/abs/2612.47405v1)
  <details><summary>📄 Abstract</summary>
  First-principles calculations have transformed the study of electronic transport in materials, yet they have focused largely on the Ohmic regime, where collisions relax the electron momentum. When momentum-conserving electron-electron ($e$$-$$e$) collisions dominate, electrons flow collectively as a viscous fluid, a regime described mainly through phenomenological models. Here we develop a first-principles theory of electron hydrodynamics that enables quantitative predictions of the viscosity te...
  </details>

- **2026-12-29** — Yucheng Yuan, Yi Du, Shuying Cao et al. — [Attention Residuals Work Better with Whole Transformer Blocks](http://arxiv.org/abs/2612.47402v1)
  <details><summary>📄 Abstract</summary>
  Attention Residuals (AttnRes) let each Transformer layer attend over earlier attention and MLP outputs instead of receiving their plain sum. Full AttnRes gives every output its own weight, while Block AttnRes groups several outputs under one weight to save memory and computation. The original AttnRes study favors the finer-grained Full variant, which raises the question of whether the efficiency of grouping must come at the expense of model quality. We find that grouping improves both quality an...
  </details>

- **2026-12-29** — Yuefei Chen, Tao Jiang, Eric Chen et al. — [LLM Extractor Errors Are Not Random: Protagonist Bias in Knowledge Graph Extraction](http://arxiv.org/abs/2612.47326v1)
  <details><summary>📄 Abstract</summary>
  Large language models have become the prevalent tool for building knowledge graphs from scientific literature. It turns unstructured text into entity-relation graphs which enhance literature-based discovery, biomedical question answering, and drug repurposing. However, the resulting graphs remain far from complete and accurate, and common remedies such as sampling and voting implicitly treat extraction errors as independent noise. Through cross-corpus error analyses, counterfactual experiments, ...
  </details>

- **2026-12-29** — Hanfeng Chen, Maria Elena Filippin, Paolo Giudici et al. — [What do Temporal Fusion Transformers learn from a New Keynesian economy?](http://arxiv.org/abs/2612.47251v1)
  <details><summary>📄 Abstract</summary>
  We use a New Keynesian model as a controlled environment to study whether a Temporal Fusion Transformer (TFT) can learn economically meaningful relationships from simulated data, and make accurate predictions. We simulate 10,000 artificial economies with heterogeneous structural parameters and shocks. We focus on natural-rate persistence, which most clearly separates well- and poorly predicted economies, and shift its distribution in the data-generating process. At every horizon, the TFT forecas...
  </details>

- **2026-12-29** — Nguyen Thanh Phong, Tran An Ky, Vo Nguyen Quoc Bao et al. — [PriMuS: Transductive mutual scoring on foundation-model tokens improves a per-image anomaly detector for zero-shot industrial defect localization](http://arxiv.org/abs/2612.47211v1)
  <details><summary>📄 Abstract</summary>
  New products often need inspection before normal training images exist. For zero-shot defect localization, we ask what transductive inference over an unlabeled batch adds to a per-image anomaly foundation model. PriMuS (Prior and group-wise Mutual Scoring) trains no weights. It sums two batch-standardized maps: the released AnomalyVFM detector's tiled high-resolution output and a mutual score between its tokens across the batch. After preregistration, each method ran once on two benchmarks seale...
  </details>

- **2026-12-29** — Keshav Ranjan, Mohammad Azharuddin Sanpui, Prajakta Nimbhorkar — [Subsidized Fair Division with Market Values](http://arxiv.org/abs/2612.47109v1)
  <details><summary>📄 Abstract</summary>
  Simultaneously fair allocations when agents have subjective valuations, as well as each good has a separate market value, identical across all agents, have been studied by Barman, Ebadian, Latifian, and Shah (AAAI 2025). We introduce monetary payments (i.e. subsidies) into their model and call it the \emph{subsidized fair division with market values (SFDM)} problem, where the goal is to get a simultaneously envy-free allocation by offering monetary payments, referred to as an {\em envy-freeable}...
  </details>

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

- **2026-12-28** — Lauri Alha — [Single-Argument Complex Dilogarithm Evaluations via Self-Inverse Transformations](http://arxiv.org/abs/2612.47061v2)
  <details><summary>📄 Abstract</summary>
  We continue our study of self-inverse functions by deriving exact single-argument evaluations of the dilogarithm $\mathrm{Li}_2(z)$ at isolated algebraic points satisfying $|z| \neq 1$. By placing the parameters of our five-term gemini identity on the unit circle with complex shape factors $a = e^{iα}$, we isolate conjugate pairs $(z, \bar{z})$ along fixed radial rays. Combining these imaginary-part relations with Euler's reflection and duplication formulas gives complete closed-form evaluations...
  </details>

- **2026-12-28** — Bill X. Huang, Hui Xie, Jinxin Yao et al. — [Gamification Is All You Need](http://arxiv.org/abs/2612.45075v2)
  <details><summary>📄 Abstract</summary>
  We propose a cloud robotics architecture based on a persistent multiplayer world shared by human teachers and AI agents. HARIX Cloud Brain maintains the digital-twin world model. The super-agent plays the game as the robot apprentice and controls the robot's digital twin. The human teacher acts as mentor and can take over the same avatar to demonstrate or correct a motion. The cloud computing platform runs the world and configures groups of large models to work together. The Robot Connect Unit (...
  </details>

- **2026-12-28** — Puyue Wang, Zhiliang Zhu, Zijie Yang et al. — [HERON-E0: Scaling Unified Skill Learning for Humanoid Loco-Manipulation](http://arxiv.org/abs/2612.44790v2)
  <details><summary>📄 Abstract</summary>
  Humanoid loco-manipulation requires whole-body skills that can be learned across embodiments and transferred across tasks. We rethink the design of hierarchies in embodied systems and propose HERON-E0, a unified framework for humanoid loco-manipulation. Central to our design is a unified, multi-skill humanoid policy that is pretrained end-to-end and connects the outputs of System 2 to low-level motion tracking in System 0. Within System 2, E0-Ground and E0-Select provide a mid-level spatial inte...
  </details>

- **2026-12-28** —  Dexmal Team, Jiarui Chen, Ze Chen et al. — [DM1-Flash: Towards Dexterous Intelligence](http://arxiv.org/abs/2612.44337v2)
  <details><summary>📄 Abstract</summary>
  Open-world manipulation requires dexterous intelligence, the ability to integrate reasoning with precise motor control. We introduce DM1-Flash, a lightweight 5B-parameter robot foundation model that unifies both capabilities within a single policy. DM1-Flash combines text recognition, logical reasoning, and task planning with precise manipulation and closed-loop error correction. We pretrain DM1-Flash on over one million hours of embodied data and large-scale multimodal corpora, explicitly super...
  </details>

- **2026-12-28** — Guangshun Wei, Hong Yan, Long Ma et al. — [Reason, Complete, Verify: A Feedback-Driven Agent for One-to-Many Point Cloud Completion](http://arxiv.org/abs/2612.44773v2)
  <details><summary>📄 Abstract</summary>
  A partial point cloud can be consistent with several complete shapes, even across object categories. Most supervised completion methods return a single prediction, leaving other plausible interpretations of the scan unexplored. We present Reason, Complete, Verify (RCV), a feedback-driven agent that infers and verifies multiple completions from a single scan. For each hypothesis, RCV describes how the missing parts attach to the observed surface and synthesizes an image of the complete object. We...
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


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 785 |
| prompt-injection | 797 |
| memory-poisoning | 63 |
| tool-use-attack | 197 |
| backdoor | 627 |
| adversarial-attack | 720 |
| privacy-leakage | 4992 |
| steganography | 111 |
| misuse | 1527 |
| red-teaming | 175 |
| vulnerability | 4712 |
| defense | 4783 |
| alignment | 4437 |
| robustness | 4814 |
| watermark | 999 |
| unlearning | 157 |
| agent-safety | 74 |
| benchmark | 86 |
| survey | 535 |
| other | 13987 |

---

📚 **全部 44578 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2026-12-31 13:48:04*