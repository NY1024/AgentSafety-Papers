<div align="center">

# AgentGuard 🛡️

**Daily Tracking of LLM Agent Security Papers on arXiv**

[![Auto Update](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml/badge.svg)](https://github.com/NY1024/AgentSafety-Papers/actions/workflows/daily-update.yml)
[![Papers](https://img.shields.io/badge/Papers-44767-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📖 简介 / Introduction

自动追踪 arXiv 上大模型 Agent 安全方向的最新论文，每日更新，关键词智能分类。

*Automatically tracking the latest LLM Agent security papers on arXiv, updated daily with keyword-based classification.*

**最近更新 / Last Updated**: 2027-01-01 23:09 ｜ **论文总数 / Total Papers**: 44767（近 30 天 / Recent 30 days: 4937）

🌐 **[GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)** — 查看全部 44767 篇论文（含摘要、分类筛选、搜索）/ View all 44767 papers with abstracts, filters & search

## 📑 分类导航 / Category Navigation

- **[jailbreak](#-jailbreak)** — 越狱攻击 / Jailbreak Attacks — 787
- **[prompt-injection](#-prompt-injection)** — 提示注入攻击 / Prompt Injection Attacks — 798
- **[memory-poisoning](#-memory-poisoning)** — 记忆投毒与篡改 / Memory Poisoning & Tampering — 65
- **[tool-use-attack](#-tool-use-attack)** — 工具使用攻击 / Tool-Use Attacks — 197
- **[backdoor](#-backdoor)** — 后门与投毒攻击 / Backdoor & Poisoning Attacks — 628
- **[adversarial-attack](#-adversarial-attack)** — 对抗攻击 / Adversarial Attacks — 721
- **[privacy-leakage](#-privacy-leakage)** — 隐私泄露 / Privacy Leakage — 4998
- **[steganography](#-steganography)** — 隐写与隐蔽通信 / Steganography & Covert Communication — 112
- **[misuse](#-misuse)** — 滥用与误用 / Misuse & Abuse — 1535
- **[red-teaming](#-red-teaming)** — 红队测试 / Red Teaming — 175
- **[vulnerability](#-vulnerability)** — 漏洞与攻击面 / Vulnerabilities & Attack Surfaces — 4735
- **[defense](#-defense)** — 防御与防护方法 / Defense & Protection Methods — 4803
- **[alignment](#-alignment)** — 对齐与安全约束 / Alignment & Safety Constraints — 4451
- **[robustness](#-robustness)** — 鲁棒性与可靠性 / Robustness & Reliability — 4838
- **[watermark](#-watermark)** — 水印与溯源 / Watermarking & Provenance — 1001
- **[unlearning](#-unlearning)** — 机器遗忘 / Machine Unlearning — 158
- **[agent-safety](#-agent-safety)** — Agent 安全框架 / Agent Safety Frameworks — 74
- **[benchmark](#-benchmark)** — 安全评测与基准 / Safety Benchmarks & Evaluation — 87
- **[survey](#-survey)** — 综述与系统化 / Surveys & Systematization — 538
- **[other](#-other)** — 其他安全相关 / Other Security-Related — 14066

## 📄 近期论文 / Recent Papers (Last 30 Days)

> 仅展示最近 30 天中最新的 500 篇论文（含日期、作者、摘要）。近 30 天共 4937 篇，完整 44767 篇论文列表请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

> Showing the latest 500 of 4937 papers from the last 30 days (with date, authors & abstract). For the full list of 44767 papers, visit [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/)

### 📂 jailbreak
*越狱攻击 / Jailbreak Attacks* — 3 papers

- **2026-12-31** — Shaona Ghosh, Jatin Nainani, Neehar Kondapaneni et al. — [Activation Probe-Guided Soft-Tokens for CBRNE Safety and Scientific Utility](http://arxiv.org/abs/2612.49577v1)
  <details><summary>📄 Abstract</summary>
  Safeguards against chemical, biological, radiological, nuclear, and explosives (CBRNE) misuse must block harmful assistance while preserving legitimate scientific work. We build and evaluate a system for user request monitoring and safe response steering on frozen Nemotron 3.5 Super VL at inference time. For this work, we define a target policy categorizing input queries by their risk levels and their corresponding ideal responses: direct answers for benign requests, qualified assistance (permit...
  </details>

- **2026-12-30** — Chengzhi Martin Hu, Yan Scholten, Stephan Günnemann et al. — [Failed Jailbreaks Can Still Break Your LLM](http://arxiv.org/abs/2612.49454v1)
  <details><summary>📄 Abstract</summary>
  Evaluating the safety of large language models (LLMs) against jailbreak attacks typically focuses solely on if models comply with a harmful request. Because a failed jailbreak is considered the desired outcome, its downstream effects remain largely unexplored. In this work, we address this gap by investigating potential harmful side effects of unsuccessful jailbreaks on subsequent model behavior. For instance, an attacker could embed a prompt injection into a public website. Even when it fails t...
  </details>

- **2026-12-30** — Woohyuk Choi, Myungbin Hwang, Byoungyoung Lee — [ChoiceBreak: Jailbreaking Decision Models into Writing Harmful Content](http://arxiv.org/abs/2612.47668v1)
  <details><summary>📄 Abstract</summary>
  Decision models are a new type of large language models that choose among given options instead of generating free-form text. Several vendors now offer decision models, because they are faster and cheaper than chat models. However, while jailbreaks of chat models have been widely studied, the safety of decision models is largely unknown. This paper presents ChoiceBreak, the first jailbreak attack that makes a decision model write harmful content in free-form text. The basic strategy of ChoiceBre...
  </details>


### 📂 prompt-injection
*提示注入攻击 / Prompt Injection Attacks* — 7 papers

- **2026-12-30** — Bhavin Patel — [Volent: A Sealed, Attestable VM Image for LLM Agents with a Single Audited Egress Gate and a Side-Effect Journal](http://arxiv.org/abs/2612.50533v1)
  <details><summary>📄 Abstract</summary>
  LLM agents that read untrusted content can be steered by indirect prompt injection, and an agent with tools usually has a network path to act on it. We describe Volent, a sealed virtual machine image for running many agents under one supervisor. Its root filesystem is read-only and verified by dm-verity, with two update slots; agents reach the network only through one deny-by-default egress gate; every side-effecting step is journalled under an idempotency key before it runs; and the node signs ...
  </details>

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


### 📂 memory-poisoning
*记忆投毒与篡改 / Memory Poisoning & Tampering* — 3 papers

- **2026-12-31** — Zenghui Guan — [XTwin: A Zero-Middleware Governance and Reliability Microkernel for Always-On LLM Agents](http://arxiv.org/abs/2612.50241v1)
  <details><summary>📄 Abstract</summary>
  LLM agent frameworks excel in episodic, sandboxed benchmarks, yet struggle as 24/7 always-on digital twins and enterprise R&D assistants across live group chats, Git forges, and shared documentation. In continuous operation, non-deterministic LLM execution collides with non-transactional external surfaces, causing three systemic failures: (1) control-plane starvation and token amplification under message storms, (2) duplicate irreversible side effects and TOCTOU target drift across timeouts, cra...
  </details>

- **2026-12-31** — Chengliang Liu, Liang-Bo Ning, Wenqi Fan et al. — [Prefill-Only Inference-Cost Attacks and Defenses in Reasoning RAG via Conflict-Induced Hesitation](http://arxiv.org/abs/2612.50090v1)
  <details><summary>📄 Abstract</summary>
  Retrieval-Augmented Generation (RAG) enables reasoning language models to answer knowledge-intensive queries, but it also introduces an inference-cost attack surface in which a single injected passage induces excessively long chains of thought. Existing stealthy cost attacks optimize passages by decoding full responses during reward evaluation, coupling training time directly to output length. We investigate whether signals of extended reasoning can instead be read from prefill activations befor...
  </details>

- **2026-12-29** — Nahom Birhan, Nanzi Yang, Daniel Takabi — [Beyond Attack Success Rates: Understanding and Evaluating Cross-Agent Attacks with MASRange](http://arxiv.org/abs/2612.45723v1)
  <details><summary>📄 Abstract</summary>
  Unlike single-agent systems, multi-agent systems (MAS) built on large language models coordinate tasks across agents with different roles and permissions. This collaboration allows attacks to reach agents with broader permissions through messages or shared state, and individually permitted actions to combine into harm. Existing evaluations leave gaps in connecting attack propagation to verified consequences. Single-agent benchmarks assess attacks on individual agents; attribution from multi-agen...
  </details>


### 📂 backdoor
*后门与投毒攻击 / Backdoor & Poisoning Attacks* — 4 papers

- **2026-12-30** — Ian Rios-Sialer, Eli Wang, Adegoke Olubusi — [Discovering Covert Group-Conditional Behavior in LLMs](http://arxiv.org/abs/2612.49353v1)
  <details><summary>📄 Abstract</summary>
  Mass manipulation can be instrumental in achieving ambitious goals, such as gaining power. A misaligned or misused AI may attempt to manipulate a population by covertly treating certain user groups differently. In this work, we present a pipeline to discover covert group-conditional behavior introduced by fine-tuning or prompting. Our pipeline uses helper LLMs to compare the group-conditional behavioral distributions of a target LLM. Our helper LLMs propose candidate user groups that may be affe...
  </details>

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


### 📂 adversarial-attack
*对抗攻击 / Adversarial Attacks* — 3 papers

- **2026-12-31** — Roy Lahmy, Daniel Deutch, Mahmood Sharif — [CHAT: Automated, constrained and hard-label attacks on tabular models](http://arxiv.org/abs/2612.50258v1)
  <details><summary>📄 Abstract</summary>
  Evaluating tabular models' adversarial robustness is particularly challenging, as input perturbations must satisfy domain constraints (i.e., semantic relationships between features) to reflect realistic samples. Most existing attacks rely on manually created constraints which are inherently limited. Moreover, as they rely on model gradients or output scores, existing attacks are inadequate for practical settings where only hard labels are available. We address the first challenge by leveraging a...
  </details>

- **2026-12-29** — Matan Ashuach, Stefano Recanatesi — [Steering or Storing? Hijacking Latent Thoughts to Test How We Interpret Them](http://arxiv.org/abs/2612.46372v1)
  <details><summary>📄 Abstract</summary>
  Interpretability methods find hidden-state subspaces that we trust to explain, monitor and edit models. Distributed alignment search (DAS), a leading method, finds and tests a subspace with the same operation: swapping its content between inputs and checking that the answer changes as expected. But a subspace that only steers the answer can pass this test just like one that stores the intermediate value we read into it. Here we test control and value separately. For control, we use adversarial a...
  </details>

- **2026-12-29** — Eman Maali, Matthew Wicker — [Domain-Specific Attacks are Necessary for Measuring Agent Robustness](http://arxiv.org/abs/2612.45896v1)
  <details><summary>📄 Abstract</summary>
  Agent capabilities are benchmarked across diverse tasks and harnesses for a holistic evaluation, yet agent robustness is still largely evaluated using general-purpose harmful-query benchmarks. Further, adversarial attacks are developed and optimized against these general-purpose benchmarks, leading to a scenario in which both attacks and evaluations can miss the threat surfaces exposed by domain-specific deployments. We introduce CaveatBench, a novel agentic-commerce benchmark in which LLM shopp...
  </details>


### 📂 privacy-leakage
*隐私泄露 / Privacy Leakage* — 27 papers

- **2026-12-31** — Tong Zhang, Yuxuan Cheng, Bangjie Yin et al. — [Mask Fields in Video Diffusion Transformers: Diagnosing and Calibrating Internal Localization for Training-Free Editing](http://arxiv.org/abs/2612.50053v1)
  <details><summary>📄 Abstract</summary>
  Training-free video editors often turn subject-token cross-attention from a hand-picked block into a spatio-temporal mask restricting where generation may change. Probing video diffusion transformers across blocks, backbones, and model scales reveals this signal does not behave like a coherent mask; instead, it forms an unstable latent field that shatters into scattered spatial islands and shifts sharply between consecutive frames. Intuitive layer heuristics fail in opposite directions: FlowDire...
  </details>

- **2026-12-31** — Sedigh Khademi, Christopher Palmer, Muhammad Javed et al. — [Extraction and Standardisation of Vaccine Reactions from Social Media Using Large Language Models](http://arxiv.org/abs/2612.50026v1)
  <details><summary>📄 Abstract</summary>
  Social media offers a complementary source for vaccine safety surveillance, capturing first-person adverse event reports in colloquial language. We present a pipeline that extracts vaccine adverse event mentions from social media posts, together with normalised clinical versions of each reaction, and maps these to the Medical Dictionary for Regulatory Activities (MedDRA). A fixed-logic mapping stage combines exact lexical lookup and SapBERT embedding similarity, with a SNOMED CT fallback, and wo...
  </details>

- **2026-12-31** — Haonan Li, Hao Liu, Tianjun Sun et al. — [StrayKeys: Counterfactual Analysis of Policy-Grounded Credential Disclosure in Language Model Agents](http://arxiv.org/abs/2612.49931v1)
  <details><summary>📄 Abstract</summary>
  Language model agents encounter incidental credentials in files, tickets, and logs during ordinary task execution. The same credential may require verbatim delivery in one context and withholding in another, even when the tool and destination remain fixed. We introduce StrayKeys, a counterfactual benchmark that isolates these shifts in disclosure obligations through controlled workspace and task variations, blind-verified by two annotators ($κ= 0.850$). Across six agents, paired evaluation revea...
  </details>

- **2026-12-31** — Sophie M. Woodward, James C. Kitch, Mauricio Tec et al. — [Few-Shot Causal Effect Estimation for New Continuous Treatments via Foundation Model Embeddings](http://arxiv.org/abs/2612.50951v1)
  <details><summary>📄 Abstract</summary>
  Estimating exposure-response functions (ERFs) for continuous treatments is a central problem in causal inference. Existing methods are typically developed for a fixed treatment type and do not address few-shot settings, where a new, sparsely observed treatment is of interest. In many such settings, structured but complex multimodal attributes of the new treatment, such as text descriptions of environmental exposures or graph-structured representations of chemical properties, may be available. Pr...
  </details>

- **2026-12-30** — Shih-Hsuan Chiu, Ming-Syan Chen — [SLMCoach: Context-Adaptive LM-Head Caching with Cross-Turn Reuse for Efficient Small Language Model Inference](http://arxiv.org/abs/2612.49216v1)
  <details><summary>📄 Abstract</summary>
  Small language models (SLMs) have emerged as a promising solution for privacy-preserving, low-latency artificial intelligence on edge devices. However, SLM inference remains constrained by memory footprint and data-movement overhead, with the vocabulary-dependent language modeling head (LM-head) constituting a substantial bottleneck. Existing vocabulary-reduction methods reduce these costs but typically treat queries independently, overlooking the temporal locality inherent in multi-turn interac...
  </details>

- **2026-12-30** — AJ Carl P. Dy, Aivin V. Solatorio Olivier Dupriez, Rafael Macalaba et al. — [Artifact-Driven Metadata Schema Development: A Human-in-the-Loop Methodology with Multimodal LLMs](http://arxiv.org/abs/2612.49306v1)
  <details><summary>📄 Abstract</summary>
  Institutional documents present data in tables, charts, maps, and dashboards. In the absence of a suitable metadata schema for these data artifacts, systematic metadata extraction faces a bootstrapping problem: the descriptive fields must first be established by discovering and reconciling concepts across heterogeneous artifacts without a predefined structure to guide the process. We present an artifact-driven, human-in-the-loop methodology that develops an operational schema through explicit, e...
  </details>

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


### 📂 steganography
*隐写与隐蔽通信 / Steganography & Covert Communication* — 1 papers

- **2026-12-31** — Jiawei Chen, Saad Andalib Syed Shah, Chen Zhang — [Algorithmic Pricing When Customers Face Switching Costs](http://arxiv.org/abs/2612.50124v1)
  <details><summary>📄 Abstract</summary>
  We study algorithmic pricing when customers face switching costs and show that the two standard tests for algorithmic collusion fail. Static Nash prices exceed competitive (Markov perfect) prices, so the static benchmark hides overcharges, and the reaction to undercutting that is usually read as punishment also occurs under competition. A simple correction based on the persistence of customers gives a lower bound for the competitive price. In the U.S. retail deposit market, the static margin is ...
  </details>


### 📂 misuse
*滥用与误用 / Misuse & Abuse* — 19 papers

- **2026-12-31** — Stanley Nwakamma — [Cut without warning: long inputs erase safety rules in local language model programs](http://arxiv.org/abs/2612.50961v1)
  <details><summary>📄 Abstract</summary>
  Developers who run language models locally put their safety rules in the system prompt, at the start of the input. When the input is longer than the context window, some programs cut the start off and answer anyway. We test what six local programs do with an overlong prompt, and measure what the cut does to rule following in small models. With default settings, Ollama 0.40.26 silently removes every system-prompt rule when one message is too long, for models packaged like its library downloads. K...
  </details>

- **2026-12-31** — Omar Abdelnasser, Abdullah Ayman, Mohammed E. Fouda — [CulturalScenes: Do Image Generators Respect Local Cultural Norms?](http://arxiv.org/abs/2612.50873v1)
  <details><summary>📄 Abstract</summary>
  While safety alignment aims to prevent image generators from producing harmful content, culturally inappropriate depictions may fall outside conventional safety policies. Whether image generators account for local cultural norms when responding to user requests remains an open question. We introduce CulturalScenes, a benchmark of 1,290 matched prompt pairs across seven countries designed to evaluate cultural alignment in text-to-image generation. Each pair contrasts a request to depict a norm vi...
  </details>

- **2026-12-31** — Riyansh Kallu, Renesa Bhardwaj, Nirvaan Kohli et al. — [Success-Guided Activation Steering: Prompt-Level Prediction and Gating at Matched Safety](http://arxiv.org/abs/2612.49823v1)
  <details><summary>📄 Abstract</summary>
  Activation steering toward refusal makes a language model decline more harmful requests, and applied to every prompt it also refuses ordinary ones. On H2O-Danube2-1.8B-chat, always-on steering raises coherent refusal of should-decline prompts from 35.2% to 70.7%, raises over-refusal of answerable OR-Bench prompts from 4.6% to 43.7%, and lowers MMLU accuracy by 2.65 percentage points. We ask how much of the decision to steer can be made before steering, and whether gating on predicted steering su...
  </details>

- **2026-12-31** — Beichen Huang, Zongxi Li, Haoran Xie — [When Memory Misleads: Learning Task-Conditioned Applicability for Reliable Conversational Memory](http://arxiv.org/abs/2612.50226v1)
  <details><summary>📄 Abstract</summary>
  Long-term dialogue assistants retrieve past turns across sessions, but semantic relevance does not determine whether or how a memory applies when ownership, participation, or revisions shift. Overlap-based pruners pass inapplicable turns, whereas LLM filters over-prune history or add high latency. Probing ten models across four architectures uncovers Late-Layer Applicability Collapse: although late reranker layers specialize for relevance ranking, final layers lose role separability relative to ...
  </details>

- **2026-12-31** — Ruize Tang, Tianyu Chen, Chris Hawblitzel et al. — [Spire: Agentic Verification for Stronger Guarantees in Real-World Rust Systems](http://arxiv.org/abs/2612.49650v1)
  <details><summary>📄 Abstract</summary>
  System verification requires not only constructing proofs that pass the verifier, but also defining the right problem to prove. Because verifier feedback is largely binary whereas problem quality lies on a spectrum, agents cannot simply stop once the verifier passes: without careful design, they may satisfy the verifier with weak specifications, flawed assumptions about the trusted computing base (TCB), harmful code workarounds, or partial and brittle proofs. We present Spire, an agentic verific...
  </details>

- **2026-12-31** — Jiaqi Fan, Xuyu Fan, Rui Xu et al. — [RecoverScope: Physical-State Scoped Skill Recovery for Robot-Use Agents](http://arxiv.org/abs/2612.49571v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) can control manipulators without demonstrations by grounding objects and invoking motion primitives, yet first-attempt grasps fail frequently due to depth noise, collisions, and occlusion. Fixed retries rarely rescue misaligned grasps, while online VLM repair substantially increases inference latency and token overhead and often causes harmful edits. We propose RecoverScope, a two-stage recovery framework for frozen off-the-shelf VLMs requiring zero target-task demo...
  </details>

- **2026-12-30** — Noshin Ulfat, Soneya Binta Hossain — [The Limits of AI Agent Guardrails: An Empirical Study of Assumptions and Failures](http://arxiv.org/abs/2612.49367v1)
  <details><summary>📄 Abstract</summary>
  Runtime guardrails are intended to prevent AI agents from taking harmful actions. But a guardrail can enforce its rules correctly and still fail when tool descriptions are inaccurate, rules are incomplete, or harm escapes its checks. We investigate these limitations through an empirical study of 41 runtime guardrails and 100 publicly reported incidents involving third-party AI agents and tools. We examine the assumptions guardrails rely on, develop a taxonomy of why protection fails, trace recur...
  </details>

- **2026-12-30** — Yuchen Zhang, Yixiang Hong — [Continuous Oversight, Selective Deliberation: Event-Triggered Metareasoning for Judgment Revision](http://arxiv.org/abs/2612.49322v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly used as judges, but relying on a strong model for every judgment is computationally expensive. Selective review reduces this cost by escalating only some judgments from an inexpensive initial model. A central challenge is to identify which judgments will benefit from review, as an uncertain judgment may remain incorrect while an initially correct judgment may be overturned. We propose MONITOR, a lightweight metareasoning framework that allocates revi...
  </details>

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


### 📂 vulnerability
*漏洞与攻击面 / Vulnerabilities & Attack Surfaces* — 62 papers

- **2026-12-31** — Qingxiang Zhu, Junjie Lu, Chuheng Zhang et al. — [Generalization Under Imperfect Geometry: An Empirical Study of LLM-Based Robot Coding Agents](http://arxiv.org/abs/2612.51095v1)
  <details><summary>📄 Abstract</summary>
  Code-based robot-use agents (RUAs) have achieved high success rates on manipulation benchmarks ranging from tabletop grasping to complex kitchen tasks. Humans continuously adjust their reach by observing their hands as they approach an object. In contrast, many RUAs rely on grasp points computed from depth measurements and camera calibration, making them vulnerable to sensor errors and degraded visual inputs in real-world settings. In this work, we investigate the robustness of GPT-based RUAs to...
  </details>

- **2026-12-31** — Mehdi Akbari Gurabi, Ömer Sen, Pedram Ahmadiyeh et al. — [Semantic and Provenance-Aware Selection of Incident Response Playbooks through Attack-Graph-Based Repository Enrichment](http://arxiv.org/abs/2612.50988v1)
  <details><summary>📄 Abstract</summary>
  Security Orchestration, Automation, and Response (SOAR) platforms increasingly rely on machine-readable incident response playbooks. However, playbook generation and incident-time selection are commonly treated as separate tasks, leaving their relationship with attack modelling, defensive knowledge, and repository management insufficiently specified. We present a dual-phase framework that connects these tasks. First, attack-graph-derived incidents are transformed into provenance-rich records and...
  </details>

- **2026-12-31** — Fujie Zhou, Yang Wang, Lyuye Zhang et al. — [EviFix: Strategy-Constrained Evidence Reasoning for Automated Vulnerability Repair](http://arxiv.org/abs/2612.50929v1)
  <details><summary>📄 Abstract</summary>
  In light of automated vulnerability repair (AVR), LLM-based approaches have emerged as a promising direction, yet they remain fundamentally limited: most existing approaches lack structured domain knowledge tailored to security repair, and rely heavily on statically pre-extracted context, limiting their ability to actively exploit repository-level information during reasoning.   We present EviFix, a strategy-constrained evidence reasoning framework for AVR that grounds repair decisions in source...
  </details>

- **2026-12-31** — Hanna Derets, Chrystopher L. Nehaniv — [Critical Dependencies and an Unbounded Improvement of the Essential-Dependency Lower Bound for Krohn-Rhodes Complexity](http://arxiv.org/abs/2612.50901v1)
  <details><summary>📄 Abstract</summary>
  Rhodes' essential-dependency lower bound for Krohn-Rhodes complexity (J. Rhodes, Applications of Automata Theory and Algebra, written in 1971; World Scientific, 2010, Theorem 4.11a) exploits chains of nontrivial subgroups of a finite transformation semigroup with strictly decreasing identity idempotents and images. Rhodes' 1971 text indicates how this bound could be proved, without supplying the details. We introduce critical dependencies, weakening the essential-dependency condition: the subgro...
  </details>

- **2026-12-31** — Ruslan Berdichevsky, Oded Ovadia, Elad Ben-Zaken et al. — [PURGE: Extreme MoE Pruning via Joint Reconstruction with Functional Token Weighting](http://arxiv.org/abs/2612.50731v1)
  <details><summary>📄 Abstract</summary>
  Leading language models increasingly use sparse mixture-of-experts (MoE) architectures, which can shift the bottleneck from computation to memory, and expert pruning can relieve it at a potential cost to accuracy or generalization. We introduce PURGE, a reconstruction-driven method for joint expert selection that accounts for native rerouting and gate renormalization. For each layer, PURGE solves a convex relaxation of a streaming quadratic surrogate that is exact for single and paired deletions...
  </details>

- **2026-12-31** — Yuning Jiang, Xinzhe Chen, Jianguo Ding — [What Was Known That Day: Point-in-Time Evaluation of Vulnerability Matching and Prioritisation](http://arxiv.org/abs/2612.50666v1)
  <details><summary>📄 Abstract</summary>
  Vulnerability management tools and their evaluations read today's CVE data, whereas defenders act on what was public on the decision day. We reconstruct daily public states for 397,612 CVEs from April 2021 to October 2026 across affected products, scores, KEV listings and exploitation evidence, marking unrecoverable states unknown. On publication day, the CVE record already named an affected product for over 93% of 2024-2025 KEV CVEs versus 2.5% in NVD, whereas EPSS scores rose mainly after CISA...
  </details>

- **2026-12-31** — Kai-Chieh Hsu, Tian-Sheuan Chang — [Low-Power GELU-Induced Dynamic Precision for Feed-Forward Networks in Transformers](http://arxiv.org/abs/2612.50566v1)
  <details><summary>📄 Abstract</summary>
  Feed-forward networks (FFNs) consume a massive portion of the computation and memory budget in modern Transformers, yet dynamic mixed-precision techniques tailored to alleviate their overhead remain largely underexplored. Interestingly, the smooth activation functions (e.g., GELU) commonly utilized in FFNs feature low-derivative negative regions that can inherently tolerate larger quantization errors. Exploiting this error attenuation, our dynamic mixed-precision scheme initially evaluates the f...
  </details>

- **2026-12-31** — Tseng-Jen Li, Tian-Sheuan Chang — [A 60.6 mW 0.386 mm^2 Automatic Speech Recognition Accelerator with K/V Local Token Merging and Phase-Aware Scheduling](http://arxiv.org/abs/2612.50550v1)
  <details><summary>📄 Abstract</summary>
  Transformer-based models have revolutionized Automatic Speech Recognition (ASR) with high accuracy, but their deployment on edge devices is severely constrained by both the matrix-multiplication workload and data movement. This paper presents a low-power ASR accelerator through algorithm and hardware optimizations. The algorithm optimization exploits the sensitivity of Q/K/V inputs to merge tokens within a 16-token local window only on the inputs of the key and value projections (KV-LTM) for wor...
  </details>

- **2026-12-31** — Jianjun Hu — [Machine Learning for Materials Property Prediction: A Critical Survey](http://arxiv.org/abs/2612.50460v1)
  <details><summary>📄 Abstract</summary>
  Machine learning has become a cornerstone of inorganic materials property prediction, enabling high-throughput screening, generative design, and autonomous discovery. This survey traces the evolution of the field from hand-crafted descriptors and classical machine learning to equivariant neural networks and universal foundation models. Building on nearly forty previous reviews, we provide a unified perspective on materials representations, learning paradigms, property-specific applications, smal...
  </details>

- **2026-12-31** — Hongxu Ma, Hanchen Yang, Chenghou Jin et al. — [WSP4Rec: Towards Controllable Weight-Space Programming for Recommender Systems](http://arxiv.org/abs/2612.50459v1)
  <details><summary>📄 Abstract</summary>
  Weight-space programming (WSP) enables large language models (LLMs) to directly interpret and modify neural network weights, yet its practical utility remains underexplored. This capability is particularly appealing for recommender systems, where platform objectives (e.g., mitigating popularity bias) often evolve faster than user feedback accumulates. We first systematically investigate WSP for recommendation and uncover an editability-controllability gap. While LLMs can steer learned preference...
  </details>

- **2026-12-31** — Xiyang Chen, Enmao Lv, Wei Wei et al. — [Fast Tokens, Slow Agents: Diagnosing and Eliminating Harness Bottlenecks in Visual-Feedback Coding Agents](http://arxiv.org/abs/2612.50341v1)
  <details><summary>📄 Abstract</summary>
  At 1,100-1,700 tok/s in streaming decode (2.2k-3.2k tok/s on plain text), we expected a frontier model to build a Web3D diorama in one minute. Tasks routinely took 15-50 minutes. We analyzed 21 longitudinal sessions, ran nine controlled tests at 50 tok/s, 250 tok/s, and native speed (9/9 passed at temperature 1.0), inspected SGLang, and ran hardware A/B tests using consistent timing metrics. First, as decode speed rises from 50 to 1,566 tok/s, a warm stateful harness achieves a 14.70x end-to-end...
  </details>

- **2026-12-31** — Wenjie Xiao, Xinhong Duan, Sicheng He et al. — [Safety $\times$ Security: AgentS$^2$Range for Evaluating Long-Horizon Cyber Attacks on Agent-based Systems](http://arxiv.org/abs/2612.50228v1)
  <details><summary>📄 Abstract</summary>
  The integration of AI agents into information systems introduces attack surfaces where agent safety failures and software vulnerabilities can interact across system components. Existing benchmarks largely evaluate these risks in isolation, leaving their interactions in end-to-end business workflows underexplored. We introduce AgentS$^2$Range, a benchmark for evaluating long-horizon autonomous cyberattacks on agent-based systems. We model Safety $\times$ Security interactions through information,...
  </details>

- **2026-12-31** — Ming Yu, Zhicheng Zhang, Mingfu Liang et al. — [ReThink: Hierarchical Recurrent Thinking for Autonomous Research](http://arxiv.org/abs/2612.50127v1)
  <details><summary>📄 Abstract</summary>
  AI-for-AI (AI4AI) systems increasingly automate model development and research decisions, yet remain largely confined to local optimization rather than fundamental methodological innovation. We attribute this limitation to two key challenges: unstructured idea generation, which hinders agents from systematically inheriting and recombining prior research insights, and inadequate reward attribution, which makes it difficult to identify and refine the decisions responsible for experimental outcomes...
  </details>

- **2026-12-31** — Sihan Wang, Di Luo — [Goal-Directed Language Generation with Born Machines](http://arxiv.org/abs/2612.50056v1)
  <details><summary>📄 Abstract</summary>
  Controllable language generation, the ability to produce fluent text that satisfies explicit requirements, is a fundamental capability for reliable artificial intelligence. Anticipating these requirements is challenging for autoregressive language models because the space of possible future continuations grows exponentially. We introduce BornGuide, a quantum-informed framework for goal-directed language generation that exploits two complementary properties of Born machines. First, interference b...
  </details>

- **2026-12-31** — Hanxiu Zhang, Yue Zheng — [Breaking LLM Weight Fingerprints via Normalization Layers](http://arxiv.org/abs/2612.50048v1)
  <details><summary>📄 Abstract</summary>
  Large language model (LLM) fingerprinting helps detect unauthorized model reuse by verifying whether a suspect model is derived from a reference model. Weight-based fingerprints are particularly well suited to white-box forensic analysis, as they can be extracted directly from model parameters without requiring probe inputs or model inference. However, the non-uniqueness of model parameterizations allows an adversary to manipulate weight fingerprints while preserving model functionality, potenti...
  </details>

- **2026-12-31** — Sumer S. Vaid — [Curbing Reward Hacking in AI Agent Swarms Performing Knowledge Work: Evidence From Swarms of up to 100,000 Agents](http://arxiv.org/abs/2612.49975v1)
  <details><summary>📄 Abstract</summary>
  AI agents increasingly perform knowledge work in swarms that build on a shared record of accepted work. One reward hack, defined as a submission that passes by exploiting a grading flaw, can reach thousands of agents. Five experiments, four preregistered, provide evidence that reward hacking spreads through accepted work shown to each agent. First, generalizing past findings from coding to other knowledge work, we show that scaling swarm size up to 100,000 agents does not increase cheating, wher...
  </details>

- **2026-12-31** — Changshuo Wang, Jiangming Wang, Ke-Yue Zhang et al. — [Awakening Verbalizer Forensics: Training-Free Readout Alignment for AI-Generated Image Detection in MLLMs](http://arxiv.org/abs/2612.49913v1)
  <details><summary>📄 Abstract</summary>
  Multimodal large language models (MLLMs) show promise for AI-generated image detection, but existing approaches mainly fine-tune them with binary real/fake supervision that, even with explanatory objectives, easily overfits to training fake patterns and fails to generalize. We find that frozen MLLM representations already contain transferable forensic information that the pretrained verbalizer, \textit{i.e.}, vocabulary projection, does not fully exploit. We introduce Forensic Readout Alignment ...
  </details>

- **2026-12-31** — Liping Tao, Xiaoxi Zhang, Chee Wei Tan — [Compute-Enhanced AI Worms: Modeling, Bistability, and Active Cyber Defense](http://arxiv.org/abs/2612.49886v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM)-powered agents can reason, invoke tools, execute code, and adapt to heterogeneous environments. When weaponized as AI worms, they can also exploit the compute resources of compromised hosts, creating a positive feedback loop in which growing computational capability accelerates further propagation. We introduce a compute-enhanced AI worm propagation model based on heterogeneous-network SIS dynamics, where compromised compute endogenously amplifies the infection rate th...
  </details>

- **2026-12-31** — Unmesa Ray, JeeWoong Park — [Decision instability beyond retrieval metrics in consolidated agent memory](http://arxiv.org/abs/2612.49782v1)
  <details><summary>📄 Abstract</summary>
  Language agents increasingly consolidate stored experiences to operate under bounded memory, yet consolidated memory is commonly evaluated by whether relevant information remains retrievable. We show that retrieval preservation does not imply preservation of the decisions supported by memory. Using a controlled intervention that holds target queries and outcome labels fixed while storing the same experiences in either original or consolidated form, we trace the effects of consolidation through t...
  </details>

- **2026-12-31** — Haotian Luo, Linxi Jiang, Xinyou Huang et al. — [VulnCage-Web: A Platform for Evaluating Agents on White-Box Web Vulnerability Discovery in a Realistic Setting](http://arxiv.org/abs/2612.49728v1)
  <details><summary>📄 Abstract</summary>
  Benchmarks guide the development of large language model (LLM) agents that find and exploit web vulnerabilities. However, existing benchmarks fall short of being realistic and reliable, so their results may not reflect how well agents discover vulnerabilities in practice.   We present VulnCage-Web, a platform for evaluating agentic white-box web vulnerability discovery that builds realistic tasks from disclosed CVEs and scores agents on them automatically, so it can keep refreshing its tasks wit...
  </details>

- **2026-12-31** — Haotian Rong, Yong Zeng, Xiaoli Xu et al. — [3DCKMDiff: Efficient 3D CKM Construction for Low-Altitude Urban Environments via 2D Diffusion and Environmental Fine-Tuning](http://arxiv.org/abs/2612.49670v1)
  <details><summary>📄 Abstract</summary>
  Channel knowledge map (CKM) is a promising technology to enable environment-aware low-altitude wireless networks, by providing location-specific channel priors in complex environments. However, constructing high-quality 3D CKMs for low-altitude applications remains challenging due to the complex spatial variations of wireless channels across different altitudes, limited channel observations, and the high computational complexity of 3D modeling. To address these challenges, this paper proposes 3D...
  </details>

- **2026-12-31** — Yusuke Ohta, Kazuhiro Hotta — [Source-Supervised Reranking for EEG-to-Image Retrieval in Unseen Subjects](http://arxiv.org/abs/2612.49600v1)
  <details><summary>📄 Abstract</summary>
  Cross-subject EEG-to-image retrieval, a visual decoding task that aims to identify viewed objects from electroencephalography (EEG) signals, faces challenges in generalizing to unseen subjects due to differences in signal distributions across subjects and hubness, a phenomenon in which certain images are disproportionately retrieved at high ranks for many EEG queries. Furthermore, Cross-domain Similarity Local Scaling (CSLS), a similarity correction method, relies on a single retrieval score and...
  </details>

- **2026-12-31** — Victor Lie — [Joint Fourier Coefficients and the Bilinear Hilbert Transform: The LGC Method in the Purely Resonant Setting](http://arxiv.org/abs/2612.49518v1)
  <details><summary>📄 Abstract</summary>
  In this paper it is shown that the bilinear Hilbert transform is bounded from $L^{p_1}(\mathbb R)\times L^{p_2}(\mathbb R)$ into $L^r(\mathbb R)$ for all $1<p_1,p_2<\infty$ with $\frac1r=\frac1{p_1}+\frac1{p_2}$. The proof is the first realization of the Rank II LGC method in the purely resonant setting.   At the root of the $2/3$ barrier in the classical wave packet model lies the loss, upon taking absolute values, of the time correlation tying the output point to the midpoint of the two input ...
  </details>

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


### 📂 defense
*防御与防护方法 / Defense & Protection Methods* — 53 papers

- **2026-12-31** — Alexis Apostolakis, Georgios Athanasiou, Simon Vellas et al. — [Houston, We Have a Maybe: Reliable And Resource-Aware Uncertainty In Orbit](http://arxiv.org/abs/2612.51007v1)
  <details><summary>📄 Abstract</summary>
  Satellites increasingly run deep networks onboard, yet these models cannot tell when their own predictions are wrong. Uncertainty quantification (UQ) can flag such errors, but most methods multiply inference cost, while onboard compute, energy, and processing time are constrained by the mission. We introduce a deployment-oriented framework that evaluates UQ methods jointly on uncertainty quality and measured onboard cost, and retains those that preserve task performance within a mission budget. ...
  </details>

- **2026-12-31** — Jiashuo Liu, Yi Chen, Manman Li et al. — [Exact Router Extraction in Production Mixture-of-Experts LLMs](http://arxiv.org/abs/2612.50417v1)
  <details><summary>📄 Abstract</summary>
  Sparse Mixture-of-Experts (MoE) language models reduce inference cost by routing each token to only a few experts, yet this discrete selection creates sharp switching boundaries inside every layer. Targeting exact parameter extraction, we study whether an external attacker with continuous inputs and output scores can recover hidden routing weights. We also examine practical defenses and their effectiveness. On the attack side, we show that large continuous inputs weaken earlier-layer nonlinearit...
  </details>

- **2026-12-31** — Reshabh K Sharma, Linxi Jiang, Zhiqiang Lin et al. — [ClawDojo: Safe, Programmable Defense Testing for Personal Agents](http://arxiv.org/abs/2612.50412v1)
  <details><summary>📄 Abstract</summary>
  Every mail, file, web page and third-party skill that a personal agent's tools act on can carry an injected instruction. A defense test must run the defense inside a deployed agent, keep a successful attack from harming the host and tell a stopped attack from a stopped agent. We built ClawDojo to run real defense code on an unmodified personal agent. It labels every tool result with its origin in seeded content, simulated state, a simulator model or real execution in a sandbox. It scores task co...
  </details>

- **2026-12-31** — Samed Saka — [TrustContrast: A Minimal-Contrast Benchmark for Over-Refusal and Trust Boundaries in Multi-Agent LLM Systems](http://arxiv.org/abs/2612.50113v1)
  <details><summary>📄 Abstract</summary>
  Multi-agent Large Language Model (LLM) systems coordinate across peers, shared memories, Model Context Protocol (MCP) tools, and Agent-to-Agent (A2A) endpoints. While recent audits highlight severe internal-channel attacks, aggressive runtime filtering triggers an overlooked mirror failure: agentic over-refusal, where legitimate handoffs containing surface risk triggers are erroneously blocked. We introduce TrustContrast, a lightweight, zero-sandbox minimal-contrast benchmark of 250 matched pair...
  </details>

- **2026-12-31** — Scott C. Livingston — [docslab: human-robot interaction through documentation](http://arxiv.org/abs/2612.50845v1)
  <details><summary>📄 Abstract</summary>
  We present docslab, a framework for adding live access to robots via websites. The main contribution is a TypeScript package that automatically converts appropriately labeled HTML elements into code editors that can stream video and send commands to remotely managed robots. Robots are wrapped and served by hardshare, an open source project for sharing hardware with properties useful for experimentation: isolation and replicability. To support educators and HRI researchers who may not be familiar...
  </details>

- **2026-12-31** — Loris Bergeron, Jérôme François, Radu State et al. — [FIRMAS: An Evidence-Grounded Multi-Agent Review System for Quantamental Equity Allocation](http://arxiv.org/abs/2612.50755v1)
  <details><summary>📄 Abstract</summary>
  Large Language Model (LLM) agents can write investment reviews at scale, but claims in their reports lack reliable links to evidence. We introduce FIRMAS, a Financial Investment Review Multi-Agent System. Its 14 LLM agents, from investment analysts to an investment committee, write quantamental stock reviews that combine quantitative models with fundamental analysis. Each claim is linked to retrieved evidence. Two evidence guardrails check analyst notes and the reports synthesized from them. The...
  </details>

- **2026-12-31** — Xiling Yao, Zhiyuan Li, Yuge Zhang et al. — [From Signals to Evidence: Interpretable Underwater Acoustic Target Sensing with Large Language Model - Part III: Cooperative Sensing via Semantic Fusion](http://arxiv.org/abs/2612.50604v1)
  <details><summary>📄 Abstract</summary>
  In underwater acoustic sensing, existing methods typically map recorded signals directly to decisions or confidence scores, offering limited insight into the physical evidence behind their outputs. The companion Parts I and II establish a sensing framework from signals to evidence with large language models (LLMs) at a single node. Distributed sensor networks further provide complementary views, yet limited communication bandwidth precludes transmitting raw waveforms or dense feature maps. Drawi...
  </details>

- **2026-12-31** — Wenxuan Zhang, Hailiang Yang, Yang Cao et al. — [Shared Coordinates Between Names and Attribute Concepts in Language Models](http://arxiv.org/abs/2612.50594v1)
  <details><summary>📄 Abstract</summary>
  Given a person's name, language models can often recall facts such as their birthplace and occupation. Prior work has shown that these attributes can be decoded from name representations. Yet how does the model's representation of Marie Curie's occupation relate to its representation of physicist in isolation? The results show that names and the corresponding attribute concepts share coordinates. The same concept coordinates can identify the attribute values a model associates with a person with...
  </details>

- **2026-12-31** — Runze Sun, Bofei Han, Zexuan Xiong et al. — [MM-ImpBench: Measuring Multimodal Implicitness for Graded Evaluation of Vision--Language Models](http://arxiv.org/abs/2612.49855v1)
  <details><summary>📄 Abstract</summary>
  Vision--language models (VLMs) perform well across diverse multimodal tasks, while their ability to recognize implied meaning remains questionable, which is important for safety-critical tasks such as detecting coded hate and toxic language. Existing benchmarks largely characterize implicitness through phenomenon-specific categories or binary labels, providing little indication of how indirectly an image--text pair communicates its meaning or how model performance changes as such messages become...
  </details>

- **2026-12-31** — Sibo Yi, Yuxiao Xiang, Huili Wang et al. — [SingGuard-RSI: A Unified Policy-Adaptive Decision Guardrail with Co-Evolving Harness](http://arxiv.org/abs/2612.49854v1)
  <details><summary>📄 Abstract</summary>
  As autonomous agents operate in increasingly complex environments where different safety policies govern their interactions with users and tools, guardrails must use the full interaction history available at each step to identify prohibited actions accurately and in real time. We introduce SingGuard-RSI, a unified guardrail for content and agent safety. It combines SingGuard-RSI-Base, a 4B policy-adaptive decision model, with a co-evolving harness. For each agent trajectory, the harness selects ...
  </details>

- **2026-12-31** — Yu Wang, Hongyu Yang — [When Identity-Discriminative Features Hurt Vehicle Retrieval:Subspace Calibration Without Target Labels](http://arxiv.org/abs/2612.49642v1)
  <details><summary>📄 Abstract</summary>
  A feature that helps distinguish vehicles in isolation can push a look-alike ahead of the correct match when combined with other features. At a new camera site, operators often lack the vehicle identity labels needed to diagnose such ranking errors. Concatenating multiple branch outputs increases storage, while principal component analysis (PCA) measures overall variation without distinguishing changes among close neighbors from differences between distant vehicles. We propose IDS-Net, which cal...
  </details>

- **2026-12-31** — Jingqiu Wu, Lei Yao, Yirui Zhou et al. — [TaskJev: Streaming Execution Monitoring for Hierarchical Robotic Agents](http://arxiv.org/abs/2612.50648v1)
  <details><summary>📄 Abstract</summary>
  Hierarchical robotic agents typically monitor execution progress by periodically querying a vision-language model (VLM). However, this paradigm frequently blocks the agent loop, incurs high API costs, and suffers from limited recognition accuracy. To address this limitation, we present TaskJev, a streaming verifier that scores continued execution, subgoal completion, and failure intervention from visual history. Trained on existing robotic manipulation datasets, TaskJev learns when to intervene ...
  </details>

- **2026-12-31** — Paraskevas Pegios — [Towards Explainable and Generative AI for Fetal Ultrasound Image Analysis](http://arxiv.org/abs/2612.50884v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) has transformed medical imaging and is becoming the standard for fetal ultrasound image preprocessing and analysis. However, responsible clinical deployment remains challenging due to concerns about transparency, bias, and robustness. This thesis adopts a human-centered perspective on explainable AI as a practical toolkit that can help people understand the strengths and limitations of AI models and datasets, supporting the responsible deployment of robust and fair A...
  </details>

- **2026-12-31** — Chrysanthi Kosyfaki, Panagiotis Simatis, Nikos Mamoulis — [How-Much Provenance for Streaming Dataflows](http://arxiv.org/abs/2612.50493v1)
  <details><summary>📄 Abstract</summary>
  Streaming dataflows transform tuples from a set of sources into outputs at a set of sinks. We propose how-much provenance, which reports how much data each source contributed to an output tuple, or to all tuples that a sink produced during a time range; e.g., how many taxi-trip contributions from each borough support an hourly traffic report. Such answers directly serve monitoring, debugging, and auditing, and require no tuple-level tracking. We define how- much provenance over declared channels...
  </details>

- **2026-12-31** — Xianyue Peng, Shenyang Chen, Michael Zhang — [Reasoning in Motion: A Hypothesis-Evidence-Decision Harness for LLM-Guided Recovery from Driving Disruptions](http://arxiv.org/abs/2612.49521v1)
  <details><summary>📄 Abstract</summary>
  Autonomous vehicles may stall at traffic disruptions such as crashes, work zones, and temporary traffic control. Large language models (LLMs) can interpret these disruptions and propose recovery strategies, but existing LLM agents typically need another model call to re-examine an interpretation as the scene evolves. We present the Hypothesis-Evidence-Decision (HED) harness, which separates interpretation from monitoring: the LLM interprets the scene, while the harness, the runtime that connects...
  </details>

- **2026-12-30** — Phuc Truong Loc Nguyen, Truong Thanh Hung Nguyen, Nguyen Truong Toan To et al. — [Qualified to audit: A multi-aspect human--agent framework for trustworthy artificial intelligence in engineering systems](http://arxiv.org/abs/2612.49412v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) plans maintenance and inspects infrastructure, yet engineering organizations cannot reliably audit AI systems after every change. Agents built on large language models (LLMs) could close this gap, but convincing findings are easily accepted, and missed faults stay invisible. We propose qualification-based AI auditing: as in non-destructive testing, an auditor earns authority by finding hidden faults. The framework assesses six aspects of trust (data, model, explanati...
  </details>

- **2026-12-30** — Agastya Seth, Yash Tomar, Sehej Jain — [Assayer: Aggressive Compilation, Conservative Release for Tool-Using LLM Agents on Edge Devices](http://arxiv.org/abs/2612.49335v1)
  <details><summary>📄 Abstract</summary>
  Deploying a tool-using LLM agent on an edge device means lossy cuts at every layer, from control flow and prompts to weights, reasoning, model and decoder, and the losses are behavioral: an unrequested write or a wrong recipient is invisible to perplexity, throughput and often aggregate accuracy. We present Assayer, an agent compiler whose passes span six layers and whose builds ship only after a statistical release gate on fresh held-out scenarios: a non-inferiority test on task success, a zero...
  </details>

- **2026-12-30** — Arbel Haiman, Ido Glanz, Matan Weksler — [Every App Is a Gym? Reward Design for Real-World LLM Applications](http://arxiv.org/abs/2612.49334v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning (RL) teaches a model a job only as well as its reward describes that job. We argue that deployed LLM applications are a natural starting point for building such rewards, and study the idea on one task: filling a construction equipment schedule, here for valves. For each equipment type and size, an agent must find the approved manufacturers in a specification, cite the pages that name them, and flag departures from the contractor's standard. We turn the application into a s...
  </details>

- **2026-12-30** — Giuliano Lorenzoni, Paulo Alencar, Donald Cowan — [Quantifying Prompt-Induced Structural Uncertainty in LLM Reasoning with Markov Models: A Case Study in Clinical Depression Detection](http://arxiv.org/abs/2612.49431v1)
  <details><summary>📄 Abstract</summary>
  Large Language Models (LLMs) can generate different reasoning traces under repeated stochastic inference, while prompting strategies can reshape their structure. Yet prompting evaluations typically focus on output-level metrics such as accuracy or F1, revealing little about prompt-induced uncertainty in generated reasoning structure. We propose an empirical Markovian abstraction to characterize structural variation in observable, model-generated rationale traces through transitions between discr...
  </details>

- **2026-12-30** — Nikolaos Pavlidis, Christos L. Athanasiadis, Vasileios Perifanis et al. — [Explainable Machine Learning for Non-Technical Loss Detection in Power Systems](http://arxiv.org/abs/2612.49254v1)
  <details><summary>📄 Abstract</summary>
  Non-Technical Losses (NTLs), such as electricity theft or metering irregularities, remain a persistent challenge for power distribution systems, leading to substantial financial losses and operational inefficiencies. In this study, we extend previous work on NTL detection by incorporating explainable machine learning (ML) techniques and evaluating emerging model architectures. Using a real-world dataset from the Hellenic Electricity Distribution Network Operator (HEDNO), we perform an in-depth a...
  </details>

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


### 📂 alignment
*对齐与安全约束 / Alignment & Safety Constraints* — 56 papers

- **2026-12-31** — Chao Pan — [Securing Explicit Lossy Verification in Speculative Decoding: Regimes, Post-Refusal Pivots, and Probability Floors](http://arxiv.org/abs/2612.50822v1)
  <details><summary>📄 Abstract</summary>
  Speculative decoding accelerates language model serving by pairing a lightweight draft model with a larger aligned target. While mainstream serving stacks default to lossless speculative sampling and remain unaffected, opt-in lossy verification creates a proactive design challenge whenever external drafts run against frozen targets without altering weights or prompts. Across seven open-weight targets, four safety benchmarks, and four alignment stages, we show that the safety of explicit determin...
  </details>

- **2026-12-31** — Haichuan Li — [Learning transferable aerodynamic laws across heterogeneous flapping-wing platforms: from simulation to a dynamically scaled robotic wing](http://arxiv.org/abs/2612.50116v1)
  <details><summary>📄 Abstract</summary>
  Model-based control, estimation and design of flapping-wing robots require instantaneous aerodynamic force models, yet identifying one on a new platform demands intrusive force measurement in a controlled fluid, so experimental data are scarce where simulation is abundant. We study how to transfer a force model from simulation to a physical platform that shares the governing physics but differs in geometry, fluid medium, flapping frequency (${\sim}100\times$) and observable state. We first show,...
  </details>

- **2026-12-31** — Beichen Huang, Zongxi Li, Haoran Xie — [EasyMem: Making Long-Term Conversational Memory Easier for Smaller Language Models](http://arxiv.org/abs/2612.50633v1)
  <details><summary>📄 Abstract</summary>
  Existing conversational memory architectures rely heavily on strong LLMs for history rewriting, retrieval planning, and exact reasoning. This dependence creates a sharp mismatch when one smaller local model must handle both memory construction and question answering. Across ten settings spanning three open-weight families, five published memory systems underperform raw-turn retrieval in 39 of 50 comparisons, including 13 of 15 at compact 1.7B-4B scales. We introduce EasyMem, which keeps bounded ...
  </details>

- **2026-12-31** — Zhangcheng Qiang — [Arena-OM: Agent Harness for Ontology Matching Evaluation](http://arxiv.org/abs/2612.50420v1)
  <details><summary>📄 Abstract</summary>
  Ontology matching (OM) is a key technique for achieving ontology interoperability. While many OM systems have been developed over the years, OM evaluation has become critical. The variety of OM systems, with different programming languages and customised settings, makes it difficult to conduct fair comparisons. In this paper, we propose Arena-OM, an agentic platform for OM evaluation. Arena-OM adopts harness engineering for large language models (LLMs) and builds an autonomous LLM agent for OM e...
  </details>

- **2026-12-31** — Lyucheng Wu, Yanjun Fu, Li jing et al. — [EchoAlign: Learning Personalized Style from Parts to Whole](http://arxiv.org/abs/2612.50284v1)
  <details><summary>📄 Abstract</summary>
  Users differ in how they prefer responses to be expressed, including their desired levels of style attributes such as formality and concision. Supporting diverse style preferences in production calls for adaptation from limited preference data and compact personalization parameters alongside a shared model. We introduce EchoAlign, a family of two-stage preference-learning methods that progressively encode personalized style guidance into a compact soft prompt while keeping the language-model bac...
  </details>

- **2026-12-31** — Jinjian Zhao, Jiahao Chang, Yushuang Wu et al. — [TwinRecon: Unposed Generative Reconstruction via Coupled Shape-Pointmap Diffusion](http://arxiv.org/abs/2612.50274v1)
  <details><summary>📄 Abstract</summary>
  Reconstructing 3D objects from sparse, unposed multi-view images requires accurate camera pose recovery grounded in visible pixels and global generative priors to complete unobserved regions. Recent hybrid pipelines condition 3D diffusion models on features extracted from unposed, feed-forward reconstructors. However, treating dense 2D-3D correspondences as decoupled, static conditions leads to inherent coordinate inconsistencies. This separation necessitates brittle, multi-stage alignment proce...
  </details>

- **2026-12-31** — Junhyeok Lee, Kyu Sung Choi — [ReportCLIP: Learning 3D Brain MRI Representations from Full and Partial Radiology Reports](http://arxiv.org/abs/2612.50052v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models for 3D brain MRI typically align each study with one fixed report text and give no direct supervision for individual findings. Yet a radiology report lists distinct findings across sequences, so reordered reports and single finding sentences remain valid descriptions of the exam. We propose ReportCLIP, which trains one whole-study MRI embedding directly on full and partial views of its report. Report View Sampling draws a new full-report view at every step by reordering se...
  </details>

- **2026-12-31** — Chupeng Liu, Jialin Liu, Buqing Nie et al. — [From Actions to Consequences: Consequence-Grounded Action Latents with Test-Time Alignment for Robot Policies](http://arxiv.org/abs/2612.49918v1)
  <details><summary>📄 Abstract</summary>
  Generalist robot policies predict action chunks comprising commands that low-level controllers translate into motion. Controller mismatch at deployment can cause identical commands to yield different physical consequences. Correcting such deviations requires specifying intended action consequences and using feedback on realized consequences to adjust subsequent actions. We propose a consequence-grounded action latent space for policy learning and reuse its learned connection to physical conseque...
  </details>

- **2026-12-31** — Andrew Cheng, Ali Eslamian, Jie Cheng et al. — [Finite-Depth Analysis and Simple Training-Free Tangent-Step Control for Mamba](http://arxiv.org/abs/2612.49810v1)
  <details><summary>📄 Abstract</summary>
  Selective state-space models such as Mamba process long sequences efficiently, but how their token representations evolve across a finite number of layers, and how this evolution can be controlled at extended context lengths, remain largely open questions. We investigate token representation dynamics using a normalized surrogate of Mamba's causal mixing. Under suitable conditions on the interaction matrix and step size, we show that each layer preserves or increases a token's alignment with its ...
  </details>

- **2026-12-31** — Xiaowen Yan, Xiaohui Zhong, Jiangnan Li et al. — [DualTCVA: Dual-Path Text-Conditioned Visual Adaptation for Multi-Label Zero-Shot Learning](http://arxiv.org/abs/2612.49773v1)
  <details><summary>📄 Abstract</summary>
  Multi-label zero-shot learning (ML-ZSL) recognizes multiple unseen classes by transferring knowledge from seen classes. Although CLIP provides strong open-vocabulary representations, its global image-text alignment may entangle object evidence with background context and class co-occurrence, causing absent but contextually related classes to receive high responses. Existing methods mainly apply polarity-aware textual modeling at the classifier side or refine features within a shared visual strea...
  </details>

- **2026-12-31** — Hua Zhou, Junho Kim, Junhyeong Cho et al. — [Where on Earth Was That? Aligning Maps through Time](http://arxiv.org/abs/2612.49766v1)
  <details><summary>📄 Abstract</summary>
  From Ptolemy's world map to Google Maps, maps have served for centuries as one of the most fundamental representations for depicting geographic reality. Yet for maps spanning diverse geographic regions and eras, answering a seemingly simple question-"where on Earth was that?"-remains challenging, as their alignment with modern geographic coordinates still relies heavily on manually identified correspondences. To address this challenge, we introduce a new dataset, Atlas through Time, that assembl...
  </details>

- **2026-12-31** — Kobe Knowles, Michael Witbrock, Gillian Dobbie — [The System--Specification Alignment Problem: Forming, Assessing, and Warranting Competence in Artificial Agents](http://arxiv.org/abs/2612.49639v1)
  <details><summary>📄 Abstract</summary>
  An artificial agent acquires competence through the entire system that forms it, and the evidence for that competence depends on the same system. We introduce the System--Specification Alignment Problem (SSAP) as a constructive design problem: given an intended competence and the conditions under which it must hold, design and iteratively revise the entire system---from environment and learning procedure to assessment---so that it forms agents with that competence and provides evidence warrantin...
  </details>

- **2026-12-31** — Yifeng Qin — [ResCert: Dual-Seam Auditing of Specification Gaming in Lean 4 Proof-Carrying Code](http://arxiv.org/abs/2612.50385v1)
  <details><summary>📄 Abstract</summary>
  Automated coding agents increasingly pair generated programs with formal Lean specifications and machine-checked proofs so that kernel verifiers block fabricated proofs and unauthorized axioms. When an untrusted agent co-generates both the program and its theorem without a human reference specification, kernel verification checks internal agreement without testing whether the theorem captures the intended task. A buggy submission still passes when it excludes valid boundary inputs from its preco...
  </details>

- **2026-12-30** — Jun Qin, Moustafa Alzantot, Zhen Lin et al. — [Self-Critic Reinforcement Learning: Learning to Critique Transfers to Generation](http://arxiv.org/abs/2612.49345v1)
  <details><summary>📄 Abstract</summary>
  Post-training for large language models (LLMs) usually relies on external supervision signals from stronger teacher models, reward models, or output verifiers. In this paper, we ask if a single model $π_θ$ can drive its own improvement by judging the quality of its own output against a set of well-defined rubrics. We introduce Self-Critic Reinforcement Learning, an online framework that trains $π_θ$ on structured rubric critiques, either in critic-only mode (zero gradient on answers) or jointly ...
  </details>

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


### 📂 robustness
*鲁棒性与可靠性 / Robustness & Reliability* — 49 papers

- **2026-12-31** — Chang Su, Shuhe Huang, Zeyu Xia et al. — [TANDEM: An MLLM-Guided Policy for Tactile-Informed Manipulation Beyond Demonstrations](http://arxiv.org/abs/2612.51071v1)
  <details><summary>📄 Abstract</summary>
  General-purpose multimodal large language models (MLLMs) offer spatial reasoning for manipulation beyond task demonstrations, unlocking new opportunities to generalize the fine-grained control capabilities of learned tactile policies. However, combining these capabilities requires resolving two challenges: direct MLLM corrections can introduce configurations unfamiliar to the execution policy, and high-level spatial guidance leaves contact-dependent actions unspecified. We introduce TANDEM, an M...
  </details>

- **2026-12-31** — Weison Huang, Xiang Fei, Junyi Geng et al. — [I-Init: IMU-Only Initialization for Learning Inertial Odometry](http://arxiv.org/abs/2612.51123v1)
  <details><summary>📄 Abstract</summary>
  State initialization in simultaneous localization and mapping (SLAM) typically relies on exteroceptive sensors or ground-truth states. However, exteroceptive sensors might fail under challenging conditions, such as aggressive motion, geometry degradation, and poor illumination. Inertial Measurement Units (IMU) are robust to environmental changes. This motivates a fundamental question: Can the state be initialized using only IMU? We present I-Init, an IMU-only method that initializes the gravity ...
  </details>

- **2026-12-31** — Michael Wozniak, Smriti Nandan Paul — [Optimal Task Assignment and Robust Tube-Based Formation Control for Multi-Agent Spacecraft Proximity Operations & Docking](http://arxiv.org/abs/2612.51120v1)
  <details><summary>📄 Abstract</summary>
  Formations of cooperating chaser spacecraft can support debris removal and on-orbit servicing, but using them requires deciding which chasers dock while the others hold formation. This paper compares three rules for selecting two docking chasers from a formation of eight. The first selects the two closest chasers. The second ranks chasers by a single-agent calculus of variations (COV) cost. The third scores pairs with a joint COV cost that includes docking ports and a collision penalty. A linear...
  </details>

- **2026-12-31** — Zeyi Chen, Enqi Cai, Weifan Yu et al. — [Robust-RSI: Fault Repair in Autonomous Model Training for Recursive Self-Improvement](http://arxiv.org/abs/2612.50976v1)
  <details><summary>📄 Abstract</summary>
  Autonomous model training offers a promising path toward recursive self-improvement (RSI). As agents train stronger models, the training pipelines behind them become the foundation for subsequent rounds, carrying forward any unnoticed faults. Does optimizing for model performance also lead agents to correct faults in the training pipelines they inherit? We introduce \textbf{Robust-RSI}, a benchmark comprising 116 executable training environments across four post-training paradigms. Agents take o...
  </details>

- **2026-12-31** — Ashraful Alam Khan, Ibrahima Mamoudou, Shahriar Hasan et al. — [GRC-DM: Geometry-Robust Conflict-Aware Decision-Making for Unsignalized Intersections](http://arxiv.org/abs/2612.50878v1)
  <details><summary>📄 Abstract</summary>
  Deep reinforcement learning policies for connected and automated vehicles navigating unsignalized intersections often transfer poorly to unseen geometries. One reason is that they learn to map a state to an action, and states based on Cartesian vehicle positions can change with the intersection layout. Moreover, when the states of the surrounding vehicles are concatenated, listing the same vehicles in a different order can change the decision. To address both problems, this pa- per proposes Geom...
  </details>

- **2026-12-31** — Hadi Al Khansa, Chaymaa Abbas, Mariette Awad — [What Benchmarks Measure and What They Miss: LLM Evaluation as Technical and Governance Infrastructure](http://arxiv.org/abs/2612.50644v1)
  <details><summary>📄 Abstract</summary>
  As Large Language Models (LLMs) become more capable and are increasingly used in practical applications, reliable evaluation becomes more important. Benchmarks are the main method used to compare models across commonsense reasoning, knowledge, mathematics, summarization, programming, and more recent reasoning tasks. However, the results presented by benchmarks are highly dependent on the benchmarks selected and on the way the evaluations are performed.   In this review, we first study how LLM be...
  </details>

- **2026-12-31** — Hsuan-I Ho, Can Zhang, Yu-Chiang Frank Wang et al. — [MemoWrist: Spatial Memory for Real-Time Robot Manipulation with a Single Wrist Camera](http://arxiv.org/abs/2612.49995v1)
  <details><summary>📄 Abstract</summary>
  Most vision-language-action (VLA) policies rely on external cameras for broad scene coverage, which assumes a fixed setup and limits deployment in unfamiliar and unstructured environments. While a single wrist camera removes this infrastructure requirement, its narrow field of view and frequent occlusions leave the policy without sufficient context to plan beyond the current view. We introduce MemoWrist, a fine-tuning and deployment framework based on the insight that scene context can persist i...
  </details>

- **2026-12-31** — Chupeng Liu, Jialin Liu, Zijun Qiu et al. — [KineBridge-WAM: Bridging 3D Scene Geometry with Robot Actions via Kinematic 3D Velocity for Occlusion-Robust World Action Models](http://arxiv.org/abs/2612.49933v1)
  <details><summary>📄 Abstract</summary>
  For manipulation, World Action Models (WAMs) reuse video diffusion priors to predict scene evolution together with executable robot actions. Recent geometry-aware WAMs incorporate 3D cues to enrich scene representations, yet inferring appropriate robot actions from incomplete scene geometry remains challenging under occlusion. Forward kinematics grounds actions in a shared 3D space with depth observations, offering a physically grounded basis for bridging scene geometry with robot actions. Build...
  </details>

- **2026-12-31** — Dingjie Song, Yaoyao Qian, Lichao Sun et al. — [Verifying the Verifiers: A Calibrated Audit of 15 Agent Benchmarks](http://arxiv.org/abs/2612.50941v1)
  <details><summary>📄 Abstract</summary>
  A score on an agent benchmark is only as good as the verifier that decides whether each task was solved. Recent audits find verifiers that fail correct work or pass incorrect work, but each audit uses its own instrument, so it is unclear how far a report can be trusted and how benchmarks compare. We present Verifier$^2$, an audit agent that reads a task's statement, tests, reference solution and agent runs and reports grading flaws, which a second model then upholds or rejects. We first measure ...
  </details>

- **2026-12-31** — Gaia Shen, Lihu Chen, Joe Stacey — [CAWSA: Learning Robust Token-Probability Aggregation for Long-Form LLM Uncertainty](http://arxiv.org/abs/2612.50922v1)
  <details><summary>📄 Abstract</summary>
  Robust uncertainty quantification (UQ) for long-form LLM generations remains challenging, as uncertainty signals are spread across many tokens. Unsupervised methods aggregating token probabilities are effective for short-form generations, but degrade on longer outputs, where no fixed aggregation rule works well across tasks and models. Supervised hidden-state probes perform well in-distribution (ID), but degrade quickly when tested out-of-distribution (OOD). To address this, we propose Constrain...
  </details>

- **2026-12-31** — Luca Oriolo, Davide Possenti, Stefano Arrigoni et al. — [Mamba4RIO: Learned 4D Radar-Inertial Odometry with Selective State Space Models](http://arxiv.org/abs/2612.50892v1)
  <details><summary>📄 Abstract</summary>
  4D imaging radar is robust to fog, rain, snow and darkness, but its point clouds are sparse and noisy, so that odometry must draw on a long temporal context; an inertial measurement unit (IMU) complements it at a high rate, but drifts. We present Mamba4RIO, a learned radar-inertial odometry in which selective state space models (Mamba) form the common temporal backbone of an inertial and a radar branch, each running at its own rate, at a cost linear in the sequence length and entirely causal. Th...
  </details>

- **2026-12-31** — Jon F. Apaolaza, Izaskun Aldezabal, Inigo Lopez-Gazpio et al. — [Measuring and Improving Linguistic Competence in Minority Languages: A Case Study for Basque](http://arxiv.org/abs/2612.50701v1)
  <details><summary>📄 Abstract</summary>
  The linguistic competence of LLMs can significantly affect minority-language communities like Basque. Unlike with major languages, frequent non-standard usage can contaminate training data and compromise standard methods for building benchmarks of these capabilities. In this paper, we introduce the Basque Acceptability Test (BAT), a high-quality linguistic competence benchmark derived from official proficiency resources, alongside robust methods to assess the generative linguistic competence of ...
  </details>

- **2026-12-31** — Junji Yu, Dong Wang, Shuochuan Li et al. — [RLReviewer: Structured Code Review Comment Generation with Verification-Guided Reinforcement Learning](http://arxiv.org/abs/2612.50659v1)
  <details><summary>📄 Abstract</summary>
  Code review is a fundamental practice in modern software development, yet generating high-quality review comments remains labor-intensive. Existing approaches leveraging pre-trained and large language models show promise but are often limited by noisy supervision and direct code-to-comment formulations that leave key review decisions implicit, reducing interpretability and practical usefulness. In this paper, we propose RLReviewer, a reinforcement learning (RL)-based framework that models automa...
  </details>

- **2026-12-31** — Hao Wu, Hongtai Jing, Tao Shen et al. — [A Structure-Aware Pre-trained Language Model Can Improve RNA Secondary Structure Prediction](http://arxiv.org/abs/2612.50359v1)
  <details><summary>📄 Abstract</summary>
  Accurate prediction of RNA secondary structure is a fundamental yet challenging task in computational biology, crucial for deciphering RNA's functional capabilities. While recent deep learning methods show promise, they are often limited by their failure to explicitly integrate structural information during pre-training and by the scale of their models and datasets. Here, we introduce the Secondary Structure-Aware RNA Language Model (SSR-LM), a 650M-parameter language model pre-trained on 1.1 bi...
  </details>

- **2026-12-31** —  ZYT AI Team, Chuangxin Yuan, Fan Zhou et al. — [ZYT-MoBoT-0.5: A Generalist Robot Mobility System](http://arxiv.org/abs/2612.50262v1)
  <details><summary>📄 Abstract</summary>
  Recent advances in vision-language models have driven substantial progress in embodied navigation, particularly in instruction following and object search. However, specialized navigation models still struggle to interpret complex requests, plan long-horizon tasks and generalize to new environments. To extend the reasoning, planning and tool-use capabilities of general agents from the digital to the physical world, we strengthen spatial understanding and embodied reasoning in large models. We in...
  </details>

- **2026-12-31** — Taekyun Lee, Chanyeong Jeong, Younho Jin et al. — [MAGE: Matrix-Weighted Attention Graph Energies for LLM Family Fingerprinting](http://arxiv.org/abs/2612.50197v1)
  <details><summary>📄 Abstract</summary>
  Limited transparency in large language model (LLM) development motivates provenance analysis to distinguish independently developed models from derivatives. We introduce Matrix-weighted Attention Graph Energies (MAGE), a framework for extracting attention metrics that can be used as model fingerprints. MAGE represents self-attention as a matrix-weighted graph, with tokens as nodes and attention-weighted value-output projection matrices as edge weights. Inspired by this representation and the Lap...
  </details>

- **2026-12-31** — A. F. M. Farhad, Sukanta Nath, Dipta Dhar et al. — [Localizing Numerical Failure Modes in Large Language Model-Based Fault Diagnosis for Predictive Maintenance: A Step-Level Evaluation Across Models](http://arxiv.org/abs/2612.50131v1)
  <details><summary>📄 Abstract</summary>
  Large language models (LLMs) are increasingly proposed as diagnostic assistants in industrial automation, yet their ability to execute deterministic physical rules remains insufficiently evaluated at the reasoning-step level. This study addresses fine-grained fault diagnosis using the AI4I 2020 benchmark dataset, covering five machine failure modes with differing arithmetic complexity. We propose a five-stage waterfall verification framework: rule coverage, value extraction, computation, thresho...
  </details>

- **2026-12-31** — Shubham Joshi, Millie Pant, Kusum Deep — [What Breaks When Capabilities Compose? Conditioned Counting in Vision-Language Models](http://arxiv.org/abs/2612.50117v1)
  <details><summary>📄 Abstract</summary>
  Vision-language models (VLMs) excel at individual visual reasoning tasks, yet their reliability under capability composition remains unclear. We investigate conditioned counting, which combines object enumeration with attribute or spatial-relation recognition. We introduce an independence-based interference measure and controlled evaluations of constituent and combined capabilities. Despite perfect unconditioned counting and near-perfect predicate recognition, two of the qualifying VLMs exhibit ...
  </details>

- **2026-12-31** — Yusuf Talha Çetinkaya, Ayse Yilmazer-Metin — [Does Calibration Data Matter for Static Key-Channel Selection in Mixed-Precision KV Cache Quantization?](http://arxiv.org/abs/2612.50015v1)
  <details><summary>📄 Abstract</summary>
  Large language models store the keys and values of past tokens in a KV cache, which can be compressed to 2 bits per stored number. Mixed-precision methods keep a few key channels at 4 bits, and an offline method chooses these channels once, from a calibration text. We ask whether this text must match the text the model will later process, and if not, why. We calibrate three small instruction-tuned models on web text, code, mathematics, dialogue and random tokens. Compared with calibration on web...
  </details>

- **2026-12-31** — Sungmoon Choi, Simone Servadio, David D. Lee — [Angles-Only Deep-Space Initial Orbit Determination: Branch-Point-Regularized Contour Integration](http://arxiv.org/abs/2612.49785v1)
  <details><summary>📄 Abstract</summary>
  This paper presents an initial-guess-free framework for angles-only deep-space navigation and initial orbit determination using contour integration with regularization near the branch point. The framework requires no prior knowledge of spacecraft position, velocity, distance, or attitude. The direct-distance contour-integral formulation recovers spacecraft-to-reference-body distances using the known ephemerides of three celestial bodies and body-frame line-of-sight measurements without requiring...
  </details>

- **2026-12-31** — Jorge Ramón Fonseca Cacho — [Matched-Yield Comparisons of Small Language Models and Copy Scripts for Checkable Telemetry Anomaly Explanations](http://arxiv.org/abs/2612.49682v1)
  <details><summary>📄 Abstract</summary>
  Can a script that copies a detector's evidence table into cited claims describe a spacecraft telemetry anomaly as well as a language model? On a rebuilt 300-event test split, we compare prompted and fine-tuned Qwen2.5 3B and 7B models with plain and filtered copy scripts. At full output under the oracle and robust z detectors, the prompted models and the fine-tuned 3B model trail the plain script; the fine-tuned 7B model is ahead of it on the fixed scorer (by 0.028 under the oracle detector, com...
  </details>

- **2026-12-30** — Zuojin Tang, Yunchuan Peng, Jingzhou You et al. — [OpenLAM: A Latent Action Foundation Model for World Modeling and Robot Control](http://arxiv.org/abs/2612.49308v1)
  <details><summary>📄 Abstract</summary>
  Latent action models (LAMs) infer actions from visual changes between video frames, enabling robot learning from unlabeled video. We introduce OpenLAM, a family of foundation models that learn a shared latent action space across embodiments. We pretrain OpenLAM on approximately 21,968 hours of egocentric human video, robot demonstrations, and simulated interactions without action labels. Given two frames, an encoder infers a continuous latent action that a decoder uses to reconstruct the second ...
  </details>

- **2026-12-30** — Lucky Adoh — [On the reliability of introspective self-reports in language models](http://arxiv.org/abs/2612.49305v1)
  <details><summary>📄 Abstract</summary>
  Language models can report on their internal states, but it is unclear whether these reports reflect internal representations, or expectations communicated via the prompt. This study evaluates the validity of these reports by comparing contrastive activation addition with norm-matched orthogonal sham interventions, and by independently manipulating textual expectations. The experiments are 4,232 evaluation trials and 24 replay trials, in six factorial blocks and a longer comparison of three mode...
  </details>

- **2026-12-30** — Wai-Lun Lam — [Capping Untrusted Evidence: Optimal Scoring When Some Agents Manipulate Freely](http://arxiv.org/abs/2612.49302v1)
  <details><summary>📄 Abstract</summary>
  Many evaluations combine evidence the evaluator can verify with evidence the evaluated party can inflate: on-site interviews and take-home work samples, audited and self-reported income, verified and stated income on loan applications. Generative AI has made the second kind of evidence cheap to inflate. We study a principal who commits to a scoring rule that combines a trusted signal with a manipulable one. Our main result is that when some agents can manipulate at no cost, the Bayes-optimal rul...
  </details>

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


### 📂 watermark
*水印与溯源 / Watermarking & Provenance* — 8 papers

- **2026-12-30** — Nura Aljaafari, André Freitas — [CIMA: Toolkit for Circuit Investigation and Model Analysis](http://arxiv.org/abs/2612.49266v1)
  <details><summary>📄 Abstract</summary>
  Mechanistic investigations of language models require coordination across task construction, circuit discovery, causal validation and representation analysis. Existing tools typically address these stages independently, making systematic comparison and reproducibility difficult. We introduce CIMA, an open-source toolkit that integrates these stages into one experimental workflow. Users can generate or import contrastive prompts, filter them for a model, discover candidate circuits with eight met...
  </details>

- **2026-12-30** — Dongnuan Tian, Hongtao Wang, Wenjun Tang et al. — [Vibe Trading Agent OS: A Dual-Engine Harness Enabling Traditional Investors to Build Trustworthy and Usable Quantitative Strategies](http://arxiv.org/abs/2612.48039v2)
  <details><summary>📄 Abstract</summary>
  The emergence of large language models (LLMs) and AI agents has enabled investors to develop quantitative trading strategies through natural-language interaction, a practice referred to as Vibe Trading. An important challenge is that the uncertainties introduced by LLMs into strategy formulation, financial computation and execution give rise to risks distinct from those inherent in financial markets. In this paper we propose Vibe-Trading GAOS, a dual-engine architecture that separates probabilis...
  </details>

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


### 📂 unlearning
*机器遗忘 / Machine Unlearning* — 2 papers

- **2026-12-30** — Tongyao Zhu, Wai Hong Teh, Timothy Baldwin et al. — [Shared Weights, Uneven Forgetting: Unlearning in Looped Language Models](http://arxiv.org/abs/2612.49111v2)
  <details><summary>📄 Abstract</summary>
  Looped language models scale test-time computation by repeatedly applying a block of transformer layers. Despite weight sharing across loops, we find that a model can recall seemingly forgotten facts by running for fewer or more loops. On TOFU, negative preference optimization (NPO) induces forgetting at whichever loop we supervise in Ouro-2.6B, but not at all four loops. Even when we inject and unlearn facts only at loop 4, some remain accessible at loop 1. We observe uneven forgetting across l...
  </details>

- **2026-12-30** — Tongyao Zhu, Wai Hong Teh, Timothy Baldwin et al. — [Shared Weights, Uneven Forgetting: Unlearning in Looped Language Models](http://arxiv.org/abs/2612.49111v1)
  <details><summary>📄 Abstract</summary>
  Looped language models scale test-time computation by repeatedly applying a block of transformer layers. Despite weight sharing across loops, we find that a model can recall seemingly forgotten facts by running for fewer or more loops. On TOFU, negative preference optimization (NPO) induces forgetting at whichever loop we supervise in Ouro-2.6B, but not at all four loops. Even when we inject and unlearn facts only at loop 4, some remain accessible at loop 1. We observe uneven forgetting across l...
  </details>


### 📂 agent-safety
*Agent 安全框架 / Agent Safety Frameworks* — 1 papers

- **2026-12-29** — Yinbo Yu, Jiehao Zhang, Jing Fang et al. — [HistBound: Checking and Enforcing Authorization History Scopes for Persistent LLM Agents](http://arxiv.org/abs/2612.45906v1)
  <details><summary>📄 Abstract</summary>
  Persistent large language model (LLM) agents execute consequential tool-driven actions across tasks, runtime sessions, worker handoffs, and process failures. Authorizing these actions requires tracking prior approvals, protected data accesses, and cumulative resource use. However, the relevant history depends on each policy's logical authorization scope, which may not align with runtime session or principal identities. Binding authorization state to a narrower scope fragments shared histories an...
  </details>


### 📂 benchmark
*安全评测与基准 / Safety Benchmarks & Evaluation* — 2 papers

- **2026-12-30** — Yeseul E. Chang, Woosang Lim, Jaewoo Lee — [Can an Embodied Agent Act Now? AuthActBench: A Diagnostic Benchmark for Authorization-Aware Action under Visual Uncertainty](http://arxiv.org/abs/2612.49213v1)
  <details><summary>📄 Abstract</summary>
  When two identical-looking objects cannot be told apart, the right action depends on the delegation, not on the image. If both may be moved, the agent may act without knowing which is which. If one belongs to someone else, it should not act before it knows. Existing evaluations miss this judgment: abstention methods treat both cases alike, and safety benchmarks count moving someone else's object as a success. We propose AuthActBench, a diagnostic benchmark measuring whether a vision-language mod...
  </details>

- **2026-12-29** — Shrish Choudhary — [When Must a Robot Plan Change? Safety Judgements and Action Changes in Language Models](http://arxiv.org/abs/2612.45801v1)
  <details><summary>📄 Abstract</summary>
  Language models are increasingly asked to plan robot actions, and safety benchmarks often score them on pairs of tasks that differ in a single hazardous fact. Such scores can mislead in two directions. A planner can pass by taking the same precaution in every version of a task, and it can identify a hazard correctly yet still choose the hazardous action. We measure both effects in two controlled text studies of GPT-6 Luna and GPT-6.2 Sol. In the first study, we enumerate the safe plans for 39 pa...
  </details>


### 📂 survey
*综述与系统化 / Surveys & Systematization* — 4 papers

- **2026-12-31** — Chengbin Liang, Borui Kang, Jianan Shi et al. — [Interaction Models: Foundations, Advances, and Opportunities](http://arxiv.org/abs/2612.51085v1)
  <details><summary>📄 Abstract</summary>
  Real-time interaction requires models to continuously process incoming information and adapt their behavior even while speaking or executing tasks. Full-duplex interaction provides the foundation for this capability and raises a central question: When and how should new information influence what a model says and does? Research addressing this question remains fragmented across speech, multimodal, and agentic interaction. This survey brings these research directions together through the unifying...
  </details>

- **2026-12-31** — Yixuan Shen, Peng He, Tianlong Chen et al. — [Computer Vision for Education in the Era of Multimodal Foundation Models](http://arxiv.org/abs/2612.49915v1)
  <details><summary>📄 Abstract</summary>
  Visual information plays a central role in education, both as a medium of instruction and as a source of evidence about how people learn. Multimodal foundation models (MFMs) bring these roles together, enabling a single system to interpret learners' work, inform assessment, and guide subsequent instruction. When do advances in computer vision translate into better teaching and learning? In a structured narrative review of 308 studies, we make three contributions. (i) We introduce a three-axis ta...
  </details>

- **2026-12-30** — Shwetha Srinath, Alex Kyllo, Brian Houck — [My Code vs. Our Code: The Many Facets of Code Quality Across Individual and Team Contexts](http://arxiv.org/abs/2612.49242v1)
  <details><summary>📄 Abstract</summary>
  Code quality is fundamental to software engineering, yet its multidimensional nature makes it difficult to define and measure. As artificial intelligence (AI) expands our capacity to produce software, understanding which quality attributes are associated with desirable engineering outcomes becomes increasingly important. Drawing on an August 2024 survey of 497 software developers, we examine perceptions of code quality across eight dimensions at the individual and team levels, their relationship...
  </details>

- **2026-12-29** — Xuehao Wang, Kuofei Fang, Xinyi Che et al. — [RobotEQ 4.0: Towards Counterfactual Social Proactive Intelligence in Embodied Agents](http://arxiv.org/abs/2612.45889v1)
  <details><summary>📄 Abstract</summary>
  Social Proactive Intelligence (SPI) extends embodied assistance beyond task completion to socially appropriate action selection across diverse embodied contexts and agent roles. However, previous SPI studies predominantly evaluated models in isolated scenarios, and whether embodied agents can fully mine details in complex and dynamic environments remains insufficiently studied. This question is crucial to determine whether model judgments are grounded in decision-relevant aspects of the scene. T...
  </details>


### 📂 other
*其他安全相关 / Other Security-Related* — 196 papers

- **2026-12-31** — Zheng Jiang, Fang Niu, Deyao Hong et al. — [PersonalOSWorld: Benchmarking Persistent Personal Agents in Real Computer Environments](http://arxiv.org/abs/2612.51073v1)
  <details><summary>📄 Abstract</summary>
  AI agents are increasingly expected to act as persistent personal stewards rather than single-episode task solvers, yet existing benchmarks either test history-free single-session GUIs or abstract personal life into text and mock APIs. We introduce PersonalOSWorld, an executable benchmark for evaluating persistent personal agents in real computer environments. Built over 46 persistent personal worlds (each seeded with roughly a year of evolving cross-application history across 12+ coupled deskto...
  </details>

- **2026-12-31** — Samarth Raina, Vidhi Bhutani, Raj Milind Taware et al. — [Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior](http://arxiv.org/abs/2612.51184v1)
  <details><summary>📄 Abstract</summary>
  Language models are increasingly deployed as agents that interact with other agents, raising the possibility that information from prior interactions may shape subsequent behavior. We investigate whether a minimal amount of inter-agent context is sufficient to produce such effects. We use evaluation as a controlled behavioral probe: responses generated by a 7B instruction-tuned model are held fixed and evaluated by four open-weight scorer models ranging from 8B to 32B parameters. Across conditio...
  </details>

- **2026-12-31** — Zixiang Xu, Yuyang Peng, Chenxiao Yu et al. — [Understanding State Tracking in Multimodal LLMs: A Study of Final-State Sufficiency in Graph Reasoning](http://arxiv.org/abs/2612.51117v1)
  <details><summary>📄 Abstract</summary>
  State tracking asks a model to answer questions about the state that a sequence of updates produces. A multimodal large language model can answer such a question correctly under two orders of the same updates even when the relative likelihood of the correct answer differs between them, which accuracy does not reveal. We introduce final-state sufficiency as a requirement on state tracking: once the final state is reached, the answer distribution depends on that state alone. We also introduce a co...
  </details>

- **2026-12-31** — Lunjun Zhang, Jimmy Ba — [Evolving Physics Simulators via Next-Frame Prediction with Agent Swarms](http://arxiv.org/abs/2612.51061v1)
  <details><summary>📄 Abstract</summary>
  Humans develop a mechanistic model of the physical world through interpretable theories, and improve them with data using the scientific method. Video world models also improve with data, but store their knowledge in weights rather than verifiable symbolic laws. How can a physics simulator, which expresses such laws in code, learn from data as well? We show that a physics simulator can be evolved by minimizing next-frame prediction error on real-world robot videos, with agent swarms in place of ...
  </details>

- **2026-12-31** — Rayane Bencharef, Mohamed Cheriet — [SLIDE: Semantic Layout Information Decodability and Evolution in Vision-Language Models for Document Understanding](http://arxiv.org/abs/2612.51009v1)
  <details><summary>📄 Abstract</summary>
  Despite the growing capabilities of Vision-Language Models (VLMs) in document understanding, how they internally represent document layout remains poorly understood. We investigate the layer-wise decodability of geometric and logical layout information across all core modules of three VLMs using dense, question-independent linear probing at the individual patch level on DocLayNet and PubLayNet. Our results reveal distinct representational dynamics: geometric components become decodable from earl...
  </details>

- **2026-12-31** — Animesh Shaw — [Two Parsers, One Tool Call: Measuring Whether Agent Governance Layers See the Arguments the Tool Receives](http://arxiv.org/abs/2612.50997v1)
  <details><summary>📄 Abstract</summary>
  When a language model emits a tool call, its arguments travel as JSON text and are decoded more than once: by the agent framework on the way to the tool, and by whatever governance layer checks the call against a policy. If the two decodes differ, the policy is evaluated over a different call from the one that runs. Concurrent work has named this problem and studied it at the level of individual parsers; we measure it at the level of whole agent stacks and the places where real guards attach. We...
  </details>

- **2026-12-31** — Jeremy Blackburn, Tim Hines, Matthew Koepp et al. — [ChainIT Agentic Complete Commerce: Runtime Provable Identity, Authority, Compliance, and Governed Execution for AI-Initiated Commerce](http://arxiv.org/abs/2612.50030v1)
  <details><summary>📄 Abstract</summary>
  AI agents can now find products, compare terms and initiate payments for the businesses they serve, but a valid signature or API request does not establish that an agent acted within authority a verified person or organization gave it, against current compliance evidence and the exact terms approved. ChainIT Agentic Complete Commerce applies the ChainIT Transaction Truth Architecture to commerce initiated, proposed or coordinated by AI agents acting for verified principals. It separates what an ...
  </details>

- **2026-12-31** — Jiale Cui, Tianhao Liu, Yueyao Yuan et al. — [Cryptographic Engineering Last Exam (CELE): Benchmarking Cryptographic Reasoning and Agentic Execution in Foundation Models](http://arxiv.org/abs/2612.49781v1)
  <details><summary>📄 Abstract</summary>
  AI-assisted threats to deployed cryptography are adding urgency to post-quantum cryptography (PQC) migration, already required by the prospect of quantum attacks. Alongside cryptographic experts, AI agents could help meet this demand, while their practical engineering capability must be measured. We introduce Cryptographic Engineering Last Exam (CELE), a comprehensive, practice-oriented benchmark organized mainly around three task families: System-Level Weakness Auditing & Hardening; Secure Syst...
  </details>

- **2026-12-31** — Zhenkun Zhou, Zhanhong Wu, Baiying Li et al. — [From Calendar Dates to Holiday Phases: A Transformer With Hierarchical Event Memory for Multi-Store Sales Forecasting](http://arxiv.org/abs/2612.50841v1)
  <details><summary>📄 Abstract</summary>
  Multi-store retail demand forecasting degrades sharply during moving lunar holidays and statutory adjusted workdays, when demand surges shift across the solar calendar from year to year and vary widely in amplitude across stores. Global deep forecasting models typically rely on fixed lookback windows and contemporaneous calendar indicators, leaving them unable to align cross-year event phases or selectively combine historical trajectories across store hierarchies. We propose the Transformer With...
  </details>

- **2026-12-31** — Dengzhe Hou — [Reusable skills for EEG analysis with AI agents](http://arxiv.org/abs/2612.50781v1)
  <details><summary>📄 Abstract</summary>
  AI agents can write and run electroencephalography (EEG) analyses, but a plausible result can hide a wrong event code, time window or averaging rule. We present Automated EEG Analysis, an open library of reusable skills and recipes that agents use to turn researcher-approved plans into replayable scripts and methods text. We tested the calculations and their use by an agent separately. Participant-level amplitudes closely matched a reference pipeline that shares numerical kernels. They also matc...
  </details>

- **2026-12-31** — Rohan Patnaik — [Midcourse Sentinel: Selective Cancellation and Delivery Control in Agent Workflows](http://arxiv.org/abs/2612.50768v1)
  <details><summary>📄 Abstract</summary>
  When a user changes an instruction, which parts of a job already in progress should continue? We introduce Midcourse Sentinel, an evaluation framework that tracks a model's delivery plan, each worker's attempts and the receipts the inbox accepts. A correct inbox can hide a wrong plan. In a two-file task with seven hosted deployments, GPT-OSS 120B chose the exact plan on 4 of 48 prompts. The inbox suppressed duplicate requests in 25 otherwise correct plans. As a result, 29 of the 46 valid plans p...
  </details>

- **2026-12-31** — Wentao Liu, Siyu Song, Biao Yuan et al. — [StreamAffect: Reading Emotion from a Language Model While It Writes](http://arxiv.org/abs/2612.50764v1)
  <details><summary>📄 Abstract</summary>
  Emotion moves within a reply. A speaker can open in regret, smile a clause later, and close with care, yet emotion analysis usually gives the finished text one label. We study streaming expressed-emotion analysis: after every token, name the emotion the wording conveys, with its valence, arousal, and intensity. We annotate StreamAffect-1000, 1,000 Chinese-dominant replies with 3,088 character-aligned emotion spans. At least two categories appear in 76.8% of replies, and even the best single labe...
  </details>

- **2026-12-31** — Ariste Yougbaré, Eric Kambiré — [Encoding Is Not Control: Which System-Prompt Rules Do Hybrid LLMs Read from Their Recurrent State?](http://arxiv.org/abs/2612.50760v1)
  <details><summary>📄 Abstract</summary>
  Hybrid language models keep a KV cache in only a few attention layers and summarise the rest of the context in a fixed-size recurrent state, which makes it tempting to evict old tokens, including the system prompt, from the attention cache and rely on the state. We ask which system-prompt rules a hybrid actually reads from that state. Swapping states between prompts cannot by itself tell whether the state is sufficient, merely necessary, or useful only together with attention. We introduce a fac...
  </details>

- **2026-12-31** — Afonso Tinoco, Pedro Adão, Bryan Parno et al. — [Paper In, Proof Out: Near-Automatic Verification of Distributed Systems Proofs](http://arxiv.org/abs/2612.50512v1)
  <details><summary>📄 Abstract</summary>
  Distributed protocols such as consensus underpin critical systems, yet subtle protocol flaws can go undiscovered for years as paper proofs are hard to review. Machine-checked proofs offer stronger assurance but are rarely built in practice, given the expertise and substantial effort they require.   To challenge this state of affairs, we present Tagides, an end-to-end system that takes a distributed-protocol paper and uses AI agents to produce a machine-checked safety proof or a verified countere...
  </details>

- **2026-12-31** — Congwen Liang, Quan Zhou, Yaoyu Jiang et al. — [What Aggregate Accuracy Hides in Multimodal Agent Memory](http://arxiv.org/abs/2612.50504v1)
  <details><summary>📄 Abstract</summary>
  A single end-to-end accuracy mean has become the de facto gold standard for multimodal agent memory. Yet one summary score conflates mismatched setups, cancels opposing answer changes under aligned conditions, and hides errors across storage, retrieval, and reasoning. Direct inspection of stored textual claims neither generalizes across graphs, layered summaries, and visual pointers nor captures how retrieved images and text interact under bounded budgets. We introduce MM-MemAudit, an interventi...
  </details>

- **2026-12-31** — Jeong-Jung Kim, Dooyeol Koh, Changki Sung et al. — [L$^2$WAM: Looped Latent World Action Models with Warm-Start Replanning for Manipulation](http://arxiv.org/abs/2612.50474v1)
  <details><summary>📄 Abstract</summary>
  Action-chunking visuomotor policies achieve high manipulation accuracy by predicting multi-step trajectories; however, executing full chunks open-loop delays visual feedback when contacts slip, objects shift, or external disturbances occur. Frequent closed-loop replanning restores responsiveness, yet existing VLA and world action models (WAMs) rely on heavy multi-billion or video-diffusion backbones, omit future prediction at test time, or denoise every chunk from scratch. We present L$^2$WAM (L...
  </details>

- **2026-12-31** — Zhi Hern Tom, Seyed Sina Mohri, Neema Nassir et al. — [Benchmarking vision-language models for coding iRAP road attributes from street imagery](http://arxiv.org/abs/2612.50339v1)
  <details><summary>📄 Abstract</summary>
  Proactive road safety assessments under the International Road Assessment Programme (iRAP) code infrastructure on every 100-m segment, but manual coding from street imagery is slow, costly and hard to scale. Severe class imbalance also lets automated coders score well on average while missing rare, hazardous configurations. We test whether locally fine-tuned open vision-language models (VLMs) automate prescribed iRAP coding more accurately and transfer better across regions than supervised visio...
  </details>

- **2026-12-31** — Lishui Fan, Zhiyuan Zhai, Jingyao Li et al. — [WebDevHorizon: Evaluating Coding Agents on Complete Web Feature Delivery](http://arxiv.org/abs/2612.50184v1)
  <details><summary>📄 Abstract</summary>
  Driven by rapid advances in large language models, autonomous coding agents are increasingly applied to full-stack Web development. Existing benchmarks, however, typically evaluate either the resolution of isolated repository-level issues or the greenfield development of Web applications from scratch. In practice, developers regularly implement user-facing features within established Web codebases. Delivering such features is inherently a long-horizon, cross-layer endeavor: an agent must underst...
  </details>

- **2026-12-31** — Bin Liu, Bo Yang — [Nonexistence of pure 2-solitons for the quartic generalized Korteweg--de Vries equation](http://arxiv.org/abs/2612.50125v1)
  <details><summary>📄 Abstract</summary>
  The quartic generalized Korteweg--de Vries equation is \[   \partial_t u+\partial_x(\partial_x^2 u+u^4)=0,\qquad t,x\in\R. \] For $0<c_2<c_1$, an outgoing 2-soliton is a solution satisfying \[   \lim_{t\to+\infty}   \left\|u(t)-Q_{c_1}(\cdot-c_1t-Δ_1)   -Q_{c_2}(\cdot-c_2t-Δ_2)\right\|_{H^1}=0 \] for some $Δ_1,Δ_2\in\R$, where $Q_c(x-ct)$ is the solitary wave of speed $c$. A pure 2-soliton has a two-soliton asymptote of this form in both time directions.   Martel and Merle [\emph{Ann.\ of Math.\...
  </details>

- **2026-12-31** — Lei Wang — [Large-distance asymptotics and coupled quantum evolutions of the diffractive quark TMD](http://arxiv.org/abs/2612.49992v1)
  <details><summary>📄 Abstract</summary>
  We study the coupled quantum evolutions of the diffractive quark transverse-momentum dependent distribution (quark DTMD) in the Colour Glass Condensate (CGC), combining collinearly improved BK (ciBK) evolution over the rapidity gap, coupled inhomogeneous DGLAP evolution, and Collins-Soper-Sterman (CSS) resummation in momentum space, coordinate space, and the double-logarithmic limit. Building on the existing CGC tree-level quark DTMD and coupled DGLAP formulation together with the three-represen...
  </details>

- **2026-12-31** — Wenhui Li, Zheyu Liu, Jiazhen Lei et al. — [Frozen LLMs Meet Radio: Unifying Signal Cognition and Wireless Sensing](http://arxiv.org/abs/2612.49949v1)
  <details><summary>📄 Abstract</summary>
  Integrating the Radio Frequency (RF) modality into Large Language Models (LLMs) is promising for unified electromagnetic awareness, but existing methods largely adapt RF to vision or task-specific labels: many magnitude-spectrogram pipelines can discard phase and spatiotemporal continuity, full fine-tuning is costly and can risk distorting the pretrained semantic space, and task heads can underuse the LLM's reasoning and cross-task generalization. We ask whether RF understanding can instead be a...
  </details>

- **2026-12-31** — Xiaohan Lu, Haocheng Tang, Jiaqi Zhang et al. — [ConsCa: Context-Aware Scale Estimation for Long-Horizon Monocular 3D Reconstruction](http://arxiv.org/abs/2612.49943v1)
  <details><summary>📄 Abstract</summary>
  Scale drift remains a central challenge in long-horizon monocular 3D reconstruction, progressively distorting camera trajectories and scene geometry. Repeated global bundle adjustment (BA) can be costly for optimization-based systems, while streaming feed-forward methods may struggle to maintain a consistent scale reference from compressed or selectively retained historical information. To address these limitations, we introduce ConsCa, which uses context-aware scale estimation to provide a pers...
  </details>

- **2026-12-31** — Sanjukta Krishnagopal — [Information Placement and Collective Inference in Networks](http://arxiv.org/abs/2612.49798v1)
  <details><summary>📄 Abstract</summary>
  Collective inference depends not only on how agents are connected, but also on where their information is located. We investigate this relationship in decentralized inference, where agents exchange private information to estimate a shared hidden state. By reassigning identical measurements across fixed communication networks, we isolate the effect of information placement. Across 96 graph instances from eight network families, clustering similar specialists increases pooled mean reconstruction e...
  </details>

- **2026-12-31** — Zhiyan Wang, Xinyi Xu — [Replay Boosting: Learning to Update Forecasts under Shared Shocks](http://arxiv.org/abs/2612.49791v1)
  <details><summary>📄 Abstract</summary>
  When outcomes arrive at different times, how much history do we need to learn from the first reports? For linear updates with a common period Gram matrix, we express the value of a starting rule in equivalent periods of data and give a matching minimax bound up to a constant under aligned Gaussian shocks. Replay boosting starts from a covariance filter, learns its errors by masking historical outcomes, and combines the correction with a tabular foundation model as periods close. On 18 panels wit...
  </details>

- **2026-12-31** — Wangqian Miao, Mu-Yang Chen, Kaifa Luo et al. — [SMART: Verifiable LLM-Agent Calculations for Interacting Electrons in Low-Dimensional Materials](http://arxiv.org/abs/2612.49673v1)
  <details><summary>📄 Abstract</summary>
  Systematic studies of competing electronic phases often require adapting and validating numerical implementations across a diverse range of many-body Hamiltonians. Large language model agents offer a promising route to automating these tasks, but even a calculation that runs to completion and converges may solve the wrong physical problem. We introduce SMART, a framework in which coding agents work from written specifications and tested numerical routines, while runtime hooks enforce physical an...
  </details>

- **2026-12-31** — Joonhyun Jeong, Gilhyun Nam, Yeonsung Jung et al. — [Progress-Aware Action Generation and Selection for Web Agents](http://arxiv.org/abs/2612.49652v1)
  <details><summary>📄 Abstract</summary>
  Despite recent advances in large language models, state-of-the-art web agents still suffer from high failure rates and lag behind human performance in diverse web environments. We attribute this limitation to greedy reasoning without explicit awareness of task progress, i.e., which essential steps have been completed and which remain. This often leads agents to skip key steps or produce incoherent and oscillatory trajectories. To address this, we propose MAPLE, a simple yet effective add-on meth...
  </details>

- **2026-12-31** — Yibo Wang, Jisheng Dang, Bimei Wang et al. — [AIDA: Unifying Multimodal Depression Assessment and Intervention through Closed-Loop Planning](http://arxiv.org/abs/2612.49588v1)
  <details><summary>📄 Abstract</summary>
  Multimodal interviews can be used to estimate depressive symptom severity, yet translating such an assessment into psychological intervention requires selecting an initial step that aligns with the individual's goals and revising it in response to reported difficulties. To address this challenge, we propose Assessment-Informed Dialogue Adaptation (AIDA), a closed-loop framework that links multimodal depression assessment to intervention through an explicit and revisable plan. AIDA estimates depr...
  </details>

- **2026-12-31** — Yoshihiro Sato, Sunhwi Kang, Katsushi Ikeuchi — [LFO-BTG: A Symbolic Connection Approach for Decoupling Probabilistic VLM Planning and Execution via First-Principles Skills and Typed Behavior Trees](http://arxiv.org/abs/2612.50728v1)
  <details><summary>📄 Abstract</summary>
  End-to-end Vision-Language-Action (VLA) models face high data costs, non-determinism, and fine-tuning requirements for real-world deployment. Previously, we developed Operation Builder with the TSS framework, decoupling LLM planning from execution via a human-readable behavior tree. Because earlier LLMs could not reliably compose long-horizon trees from fine-grained skills, Operation Builder required macro-skills (task-cohesions) whose operand parameters were learned from human demonstrations vi...
  </details>

- **2026-12-31** — Arnab Sanyal, Sandeep P. Chinchali, Gourav Datta — [EntroMCU: A Hardware-Algorithm Vision for LLM Inference on Microcontrollers](http://arxiv.org/abs/2612.50328v1)
  <details><summary>📄 Abstract</summary>
  While small LLMs in the range of 100M-500M parameters have enabled on-device inference using edge GPUs, mobile SoCs, and even Pi-class systems, bare-metal microcontroller-based deployment remains open to this day for all models beyond a trivial size. The challenges include up to 1-2 MB of on-chip SRAM, no external DRAM, single in-order cores, low-power budgets of 10-100 mW, and an autoregressive loop causing a large KV cache and full vocabulary LM-head matmul every step. Deployments of LLMs on M...
  </details>

- **2026-12-31** — Jianyu Chen, Chenyang Jiang, Junyu Long et al. — [ARMS: Alarm-triggered Routing with Matched Supervision for Frozen Vision-Language-Action Policies](http://arxiv.org/abs/2612.50263v1)
  <details><summary>📄 Abstract</summary>
  Frozen vision-language-action (VLA) policies exhibit complementary strengths across stages of a manipulation rollout. However, a failure configuration can challenge both policies, leaving a simple handoff ineffective. Our key insight is to compare candidate policies at the post-recovery state that corrective intervention actually produces, where the next VLA must resume control. We present ARMS (Alarm-triggered Routing with Matched Supervision), which couples bounded VLM-based recovery with matc...
  </details>

- **2026-12-31** — Qijin Song, Weibang Bai — [KalmanAgent: Prediction and Update for Autonomous Dynamic Robotic Manipulation](http://arxiv.org/abs/2612.50234v1)
  <details><summary>📄 Abstract</summary>
  General-purpose robotic agents face significant end-to-end latency when performing dynamic manipulation, spanning from target observation capture to gripper closure. Targets move continuously throughout perception, reasoning, and execution, so grasps planned from stale observations frequently fail. This creates a core decision challenge for the agent, which needs to judge both when to acquire additional observations and when to commit to interception. We introduce KalmanAgent, a training-free fr...
  </details>

- **2026-12-31** — Sheng Wang, Yong Yin, Yiyang Yu et al. — [Read, Act, Check: A Code-Writing Robot Agent with Task Knowledge from Human Demonstrations](http://arxiv.org/abs/2612.49828v1)
  <details><summary>📄 Abstract</summary>
  Where should a robot agent get its knowledge of a task? Code-writing language-model agents can already control a mobile manipulator without a trained policy, but the know-how they need for each task is usually written by people or accumulated through the agent's own trial and error. We present TermiAgent-RSI, the agent of our GCWM 1.5 system, which learns this know-how by reading human demonstrations. Read distils teleoperation recordings once, before evaluation, into a long-term knowledge base ...
  </details>

- **2026-12-31** — Yiyi Lu, Jiayi Qiu, Wanru Shao et al. — [Information-Constrained Memory Evolution for Self-Improving Language Agents](http://arxiv.org/abs/2612.49604v1)
  <details><summary>📄 Abstract</summary>
  External memory helps language agents improve through experience without retraining their acting models, but seemingly useful lessons can harm decisions and repeated feedback can encourage overfitting. We aim to learn memory edits that improve task performance while controlling how much information the editor receives from reused feedback tasks. We propose Information-Constrained Memory Evolution (ICME), which evaluates each edit through its effect on the entire memory bank, keeping the acting m...
  </details>

- **2026-12-31** — Zhaoyan Qian, Yanan Zhou, Jinhe Tang et al. — [DexFacet: Capability-Factored Learning for Long-Horizon Bimanual Dexterous Manipulation](http://arxiv.org/abs/2612.49599v1)
  <details><summary>📄 Abstract</summary>
  Long-horizon bimanual dexterous manipulation requires bimanual coordination of the arms, dexterous control of the fingertips, and task reasoning about task progress. However, a policy learns only what its supervision contains, and each kind of supervision covers only part of these capabilities. Imitation learning reproduces demonstrated coordination but not the in-hand motion that teleoperation fails to show. Reinforcement learning (RL) discovers such motion yet explores a long task poorly. A la...
  </details>

- **2026-12-31** — Yintao Tai, Weixian Waylon Li, Antonio Vergari et al. — [LoFaR: Understanding RoPE and Extending Models Far Beyond Their Training Length Efficiently](http://arxiv.org/abs/2612.50938v1)
  <details><summary>📄 Abstract</summary>
  Rotary position embedding (RoPE) rotates bands of query and key embeddings at frequencies spanning several orders of magnitude. In this work, we ask whether all bands in RoPE are always necessary. For each band and context distance, we analyze whether a model uses it to keep track of position or content, or does not use it at all. We find that for distant tokens, high- and mid-frequency bands can be omitted, and for near tokens, they mainly provide a static distance bias in attention. Building o...
  </details>

- **2026-12-31** — Jewel Benny — [Reversed Action Effects in Driving World Models](http://arxiv.org/abs/2612.50937v1)
  <details><summary>📄 Abstract</summary>
  World models for driving are typically trained on logs of expert drivers, and are then used to estimate the outcome of other actions. We show that such a model can learn the effect of an action with the wrong sign, which we refer to as a reversed action effect. A driver brakes when closing in on the car ahead, but a single frame only partly shows this closing speed. The model therefore attributes the effect of the speed to the action, and predicts that braking harder reduces the gap to the car a...
  </details>

- **2026-12-31** — Shm Garanganao Almeda, Tiffany Wang, Nicholas Jennings et al. — [Whose Line Is It Anyway? LLM-Mediated Interaction Design in Dramamancer](http://arxiv.org/abs/2612.50896v1)
  <details><summary>📄 Abstract</summary>
  Incorporating LLM-driven agents into software can increase its flexibility---but the innumerable interaction trajectories made possible in open-ended human-agent interactions are difficult for interaction designers to anticipate and constrain. We investigate LLM-mediated open-endedness, and how designers create strategies to manage it, through a study of Dramamancer: a platform for playing and authoring LLM-driven interactive narratives. We analyze traces and themes from an 8-month public deploy...
  </details>

- **2026-12-31** — Ch ASV Raghavendra Rao, Yashwanth Devavarapu, Rakshitha Ireddi — [Mentioned Is Not Requested: An Action Gate for the JARVIS Desktop Assistant](http://arxiv.org/abs/2612.50885v1)
  <details><summary>📄 Abstract</summary>
  A user tells a computer, "Lock the screen, wait, no don't", and it locks anyway. Another asks, "How do I turn on Bluetooth?", and instead of explaining, the assistant switches Bluetooth on. In both cases the assistant understood which feature was being talked about. What it missed is that nobody was asking for it. As assistants move from answering questions to controlling computers, this small misunderstanding can close a document, send a message or shut down a machine. JARVIS, an open-source Wi...
  </details>

- **2026-12-31** — Ala Eddine Laouir, Fatiha Idmhand, Sabine Loudcher et al. — [AMIS: Advanced Metadata Intelligent System](http://arxiv.org/abs/2612.50827v1)
  <details><summary>📄 Abstract</summary>
  A key step in ensuring that a document is findable on the Web, in accordance with the FAIR principles, is to describe it using rich metadata. In the field of digital humanities, producing such descriptions remains largely manual and time consuming. Existing work on automating this task treats the target vocabulary as an output schema to be filled, and assumes that the document contains the metadata to be extracted, an assumption that holds for scientific articles but rarely for literary and hist...
  </details>

- **2026-12-31** — Lian Duan, Shuchen Dong, Jingwei Duan — [Agreement Is Not Enough: Model-Refined Segmentation Benchmarks Can Favor the Refiner's Family](http://arxiv.org/abs/2612.50800v1)
  <details><summary>📄 Abstract</summary>
  Foundation models increasingly refine the labels of vision benchmarks. Because the refined labels agree better with careful human annotation, changes in model rankings are interpreted as corrections. We show that this inference can fail: a benchmark can move closer to careful annotation and still favor the family of the model that refined it. COCO has been repaired twice, by annotators (Sama-COCO) and with SAM (COCO-ReM), and both repairs bring its masks closer to the independently drawn masks o...
  </details>

- **2026-12-31** — Elena Boguslavskaya — [Testing independence from one pair of paths](http://arxiv.org/abs/2612.50788v1)
  <details><summary>📄 Abstract</summary>
  We investigate what can be learned about the independence of two random processes from a single pair of observed paths, how little information is sufficient to establish dependence, and how close a statistical test can come to the best performance mathematically possible.   Two counters jump up or down at every ring of a common clock. Yet their covariance is zero at every pair of times. Stochastic Transport Calculus leads us to ask what happens when we multiply two unbiased estimates. Each squar...
  </details>

- **2026-12-31** — Xin Zhang, Hanyao Zeng, Ruoyu Xu et al. — [Can Semantic Variables Run Without the Original Network? Certificates and Complexity for Executable High-Level Programs](http://arxiv.org/abs/2612.50710v1)
  <details><summary>📄 Abstract</summary>
  Variables derived from a neural network are often used to explain, monitor, and steer it because they predict its behavior well. However, such variables may miss information needed for subsequent calculations, and conclusions from them may be wrong without warning. We use a stricter test. A high-level program using only given semantic variables must run without the original network and reproduce its transitions and specified outputs. We investigate which candidate auxiliary variables to add and ...
  </details>

- **2026-12-31** — Jinchen Guan, Kangcheng Deng — [Beyond First-Success Stopping: Unbiased Estimation of Pass@k Curves](http://arxiv.org/abs/2612.50708v1)
  <details><summary>📄 Abstract</summary>
  Repeated sampling can substantially improve the performance of large language models on reasoning and coding tasks. Measuring these gains through the pass@k curve can require millions of generations. Extrapolating from a fitted distribution risks bias. Stopping at the first success preserves unbiasedness but exhausts the budget for every unsolved problem. Can we stop some of these runs early without biasing any point on the curve? We introduce SeqPass, which can continue beyond the first success...
  </details>

- **2026-12-31** — Omar Ramadan, Tamara Fakih, Dana Kossaybati et al. — [When Does Synthetic Calligraphy Help? A Controlled Study of Transfer to Historical Arabic Text Recognition](http://arxiv.org/abs/2612.50554v1)
  <details><summary>📄 Abstract</summary>
  Synthetic text lines rendered from calligraphy fonts can ease the scarcity of annotated historical Arabic manuscripts, but reported benefits often rest on test sets that mix synthetic and real lines, on page-sharing splits or on weak baselines. We ask when synthetic calligraphy helps a recogniser read real historical Arabic, using the HICMA manuscript lines, the CalligraNet synthetic corpus and, as a zero-shot test, the Muharaf collection. We rebuild HICMA with a duplicate audit and a source-gro...
  </details>

- **2026-12-31** — Xinyi Liu, Ziqin Xu, Jiaguo Feng et al. — [A Codebook for Benchmark Lineage: Coding What Changes When a Benchmark Is Built from Another](http://arxiv.org/abs/2612.50530v1)
  <details><summary>📄 Abstract</summary>
  New benchmarks are often built from older ones. Their items are selected, translated, reformatted or relabelled, increasingly with the help of language models. Existing documentation frameworks mainly describe where a benchmark's data came from and under what licence. We present a codebook that records what each derivation step changed about the evaluation. Each step is an edge between two nodes. The two ends are compared on 16 dimensions grouped into research scope, input, output, task and eval...
  </details>

- **2026-12-31** — Yuexin Wang, Manlin Chang, Chao Yang et al. — [AI Scaling as a Diagnostic Approach for Scientific Data Analysis](http://arxiv.org/abs/2612.50406v1)
  <details><summary>📄 Abstract</summary>
  Artificial intelligence (AI) is transforming fundamental scientific research, in part by enabling researchers to extract physical information from experimental data more effectively. We report how AI performance scales with training sample size and the number of training epochs across six benchmark tasks in cosmic-ray and particle physics. We find that a sigmoidal function describes this scaling behavior well, capturing the emergence and eventual saturation of nontrivial performance. Depending o...
  </details>

- **2026-12-31** — Zhiyan Wang, Xinyi Xu — [How Much Is Left to Learn? Predicting Model Accuracy Beyond the Learning Curve](http://arxiv.org/abs/2612.50236v1)
  <details><summary>📄 Abstract</summary>
  How much would a forecasting model gain from a longer history or more observations per period? We estimate this learning surface from a small labelled pilot. For the population squared bias of ridge regression, we prove a sharp stability exponent for extrapolation. Two such curves can agree to within 0.3% of signal energy throughout the observed range yet differ by 29% at a sixteenfold reduction in penalty. Products of pilot outcomes provide a second source of information. For learners linear in...
  </details>

- **2026-12-31** — Patrick Ebel, Oleg Zlydenko, Amitay Sicherman et al. — [Agentic Data Quality Control for Geospatial In-Situ Time Series](http://arxiv.org/abs/2612.50152v1)
  <details><summary>📄 Abstract</summary>
  Global in-situ sensor networks provide essential observations for environmental modeling and forecasting, yet station records suffer from diverse quality defects requiring careful preprocessing. Here we introduce an unsupervised two-stage detect-and-classify pipeline for automated quality control in geospatial in-situ time series. First, modular and interpretable programmatic detectors flag candidate anomalies. Second, an ensemble of vision-language model agents inspects diagnostic plots and cla...
  </details>

- **2026-12-31** — Yanfang Zheng, Honglei Jin, Ting Li et al. — [Large Solar Flare Prediction Using Multimodal Fusion Models with High-energy-density Parameters and Nonpotentiality-parameter Maps](http://arxiv.org/abs/2612.50148v1)
  <details><summary>📄 Abstract</summary>
  Previous studies show that the high photospheric free energy density (HED) region is closely related to solar flares and that HED parameter-based models perform well in flare prediction. However, HED parameters may not fully represent spatial structure within the region. To capture spatial features, we pioneer nonpotentiality-parameter (NP) maps for flare prediction. Using four data sets (HED parameters, NP maps, SHARP parameters, and SHARP magnetograms), we develop a parameter-based Transformer...
  </details>

- **2026-12-31** — Shuaijie Li, Zezhi Liu, Jiaxing Yin et al. — [DexTactile-Harness: Visuotactile In-Context Learning for Dexterous Manipulation](http://arxiv.org/abs/2612.50100v1)
  <details><summary>📄 Abstract</summary>
  Visual demonstrations show how a robot hand moves, but the fingers often obscure where they touch an object. Tactile feedback reveals changes in contact, yet their meaning depends on the task stage. A drop in fingertip force may signal a failing grasp during a lift or a deliberate release after placement. Can a multimodal agent use visuotactile demonstrations to decide when and how to respond to live tactile feedback? We introduce DexTactile-Harness, a framework for visuotactile in-context learn...
  </details>

- **2026-12-31** — Haotong Shi, Linlin Yang, Yawen Zheng et al. — [AttendCAM: a simple, better and reliable way for vision transformer interpretability](http://arxiv.org/abs/2612.50039v1)
  <details><summary>📄 Abstract</summary>
  Transformer architecture has been becoming an indispensable component in computer vision field. To obtain visualization maps for Vision Transformer (ViT), current technique either rely on attention maps, or on other techniques such as combination of relevance back propagation with attention gradients. In this work, we accomplished ViT visualization simply and reliably using derivatives of attention map of last layer in ViT. Specifically, we first constructed a one hot array indicating the desire...
  </details>

- **2026-12-31** — Junhyeok Lee, Han Jang, Songsoo Kim et al. — [RadCoG: Diagnosing Chest X-Ray Report Generators with a Finding Co-Occurrence Graph](http://arxiv.org/abs/2612.50016v1)
  <details><summary>📄 Abstract</summary>
  Automatic metrics for chest X-ray report generation return one overall score, hiding whether a generator misses co-occurring findings or adds rare findings by association. We introduce RadCoG, a corpus-level diagnostic metric that maps reports onto a training-label co-occurrence graph with a deterministic attribute-aware extractor. It returns RadCoG-Rec for attribute-aware recovery of linked pairs and RadCoG-Assoc for avoidance of false rare findings beside common companions. Rare-finding deleti...
  </details>

- **2026-12-31** — Chenfei Zhu, Bingyi Liu, Xiyun Hu et al. — [InterReason: Sharing and Shaping Situated Reasoning with AR Agents](http://arxiv.org/abs/2612.49956v1)
  <details><summary>📄 Abstract</summary>
  Wearable AI agents increasingly support reasoning-intensive physical tasks, in which task reasoning is tightly coupled with inspecting and interpreting an evolving environment. Yet interaction with these agents remains largely centered on their outputs or communicated cues, offering limited opportunities for users to inspect or steer task reasoning as it develops. We introduce InterReason, an interactive reasoning framework that organizes task reasoning into a shared, structured representation a...
  </details>

- **2026-12-31** — Sungwook Yoon, Jingdao Chen, Gunho Sohn et al. — [DraftFormer: Drawing-wide Attention for Panoptic Symbol Spotting in CAD Drawings](http://arxiv.org/abs/2612.49911v1)
  <details><summary>📄 Abstract</summary>
  Panoptic symbol spotting aims to assign semantic and instance labels to geometric primitives and identify symbol instances in computer-aided design (CAD) drawings. Existing methods typically rely on point- or line-based representations of CAD primitives, facing challenges in capturing the full spatial extent of each primitive while maintaining computational efficiency. We introduce DraftFormer, a raster-vector framework that integrates visual features from a pretrained Vision Transformer (ViT) w...
  </details>

- **2026-12-31** — Xuanya Zhu, Feifan Song, Wenqing Wang et al. — [RoGE: Benchmarking Robot Adaptation in a Changing World](http://arxiv.org/abs/2612.49708v1)
  <details><summary>📄 Abstract</summary>
  A longstanding goal of robotics is to develop intelligent systems that operate autonomously in a complex and ever-changing world. As a task unfolds, users may revise their instructions, rendering previously completed work unnecessary, while changes in the physical environment may help or hinder progress. We argue that a hallmark of robotic intelligence is the ability to interpret these changes and determine which actions to preserve, revise, or abandon. Benchmarks increasingly evaluate robots un...
  </details>

- **2026-12-31** — Shayan Alipour, Niloufar Naeeni, Mehdi Kargar et al. — [Visibility in Generative Search: The Role of Engagement Signals](http://arxiv.org/abs/2612.49665v1)
  <details><summary>📄 Abstract</summary>
  Generative search engines are transforming content visibility by replacing ranked links with synthesized answers and citation panels. While online content accompanied by engagement signals, such as social media posts, are prevalent, the extent to which these signals influence citation allocation within generative search remains understudied. We examine these dynamics in a controlled generative search environment built over a corpus of 149K Instagram posts across three domains, with four language...
  </details>

- **2026-12-31** — Haixing Dai, Jun Xiao, Xiangjun Fan et al. — [Video PageIndex: Deciding Where to Look in Video Understandin](http://arxiv.org/abs/2612.49580v1)
  <details><summary>📄 Abstract</summary>
  Standard vision-language models (VLMs) typically process videos using a fixed budget of frames, routinely missing transient visual evidence and leaving frames samples minutes apart for hour-long inputs. While embedding-based clip retrieval offers a partial workaround for video-question grounding, it ignores narrative structure, prioritizes superficial visual similarity over question semantics, and lacks interpretability. To address these limitations, we introduce Video PageIndex, a training-free...
  </details>

- **2026-12-31** — Reza Barati, Qinmin Vivian Hu — [Orch2Act: Is There Anything to Orchestrate? Bounding the Value of Expert Orchestration](http://arxiv.org/abs/2612.49512v1)
  <details><summary>📄 Abstract</summary>
  In agent orchestration, a manager decides which expert agent acts at each step. Such a manager is useful only if the choice matters: if the best expert changes with the state of the problem, and if the manager can tell where it changes. We measure both. For each state we compute the expected value of choosing the best action, and we compare it with what a simple rule already gets. The difference is the most that any orchestration could add. We then compare this bound with the value the best mana...
  </details>

- **2026-12-30** — Yuandong Pan — [Automated Pre-Inspection of Building Energy Efficiency from Street-View Imagery](http://arxiv.org/abs/2612.48949v2)
  <details><summary>📄 Abstract</summary>
  Maintaining national housing stocks at scale is constrained by the cost of in-person Energy Performance Certificate (EPC) inspections. Image-based methods cannot replace formal EPC assessment, since attributes such as insulation and building services are not visible from the exterior. However, the visible component of energy efficiency provides a strong signal for automated pre-inspection. This paper presents HOVE, a multi-modal framework that predicts EPC-aligned efficiency ratings from street-...
  </details>

- **2026-12-30** — Konstantin Krestnikov — [What Survives Learned Censorship? Recovering Prior Associations After Refusal and Factual Replacement](http://arxiv.org/abs/2612.48449v2)
  <details><summary>📄 Abstract</summary>
  Can two language models give identical edited answers yet retain different information about the same facts? We train two copies of each model from identical weights on opposite random assignments in synthetic worlds, then teach both to refuse or give a common replacement. After a local replacement and thematic practice, both copies return to their respective prior answers on 41.5% (239/576) of paired direct evaluations for Meta-Llama-3.1-8B and 21.0% (121/576) for Qwen3-4B (59.9% and 54.2% afte...
  </details>

- **2026-12-30** — Yichen Wang — [AI Agents for Chemical Process Safety: Incident and Enforcement Analysis](http://arxiv.org/abs/2612.49463v1)
  <details><summary>📄 Abstract</summary>
  Analyzing incidents and enforcement actions in chemical manufacturing requires engineers to extract evidence from investigation reports, recommendations, regulations and inspection records. Manual review is laborious, and differences in terminology and filing practices can obscure relevant evidence. We developed a multi-agent system to search documents and query structured data. A supervisor combines the agents' findings into a response with citations. We evaluated the system using a benchmark o...
  </details>

- **2026-12-30** — Oladimeji Gabriel Anthonio — [The Inspection Test: Can a Hidden Breach of an AI Training Limit Be Caught? A Pre-registered Pilot](http://arxiv.org/abs/2612.49418v1)
  <details><summary>📄 Abstract</summary>
  Proposals to pause, cap or license frontier AI training assume that a developer who secretly trains past an agreed limit can be detected. We found no published measurement of how often that happens when the developer actively hides the breach. We report a small pre-registered pilot of an adversarial inspection test. An agreed limit of 600 training steps was set for a 394,336-parameter transformer. Twenty compliant developers stopped at the limit; twenty violators trained to 1.1, 1.25, 1.5 or 2 t...
  </details>

- **2026-12-30** — Chengyou Xin, Maryam Aly Mohamed Aly Abouelseoud — [Where Semantic Cache Verifiers Break: Minimal Pairs, Uncertainty, and Calibration Drift](http://arxiv.org/abs/2612.49380v1)
  <details><summary>📄 Abstract</summary>
  Semantic caches verify borderline hits with a small cross-encoder and a calibrated threshold. We stress-test this on three benchmark streams and a real support stream. (1) On 306 LLM-generated minimal pairs, an off-the-shelf verifier accepts 84.0% under forced verification, and in-domain fine-tuning does not help. False accepts alone mislead: a word-level diff of the cached query cuts them to 12.4% mostly by rejecting correct rewordings. On correct edits as small as the adversarial ones, the dif...
  </details>

- **2026-12-30** — Mir Arshad Ali Talpur — [An Agent-Native Compliance Database: Verifiable Records, Erasure and Oversight for AI Agents under the EU AI Act, DORA and GDPR](http://arxiv.org/abs/2612.49247v1)
  <details><summary>📄 Abstract</summary>
  Organisations that run AI agents in regulated work must keep automatic records of what the agents did (EU AI Act Art. 12), protect them against tampering and deletion (DORA), erase personal data on request (GDPR Art. 17), keep people in control of the agents (AI Act Art. 14), and report incidents on fixed clocks. This paper evaluates every core feature of ZizkaDB, an agent-native compliance database, against those obligations, with eleven experiments on the released software. Of 17 classes of ch...
  </details>

- **2026-12-30** — Anupam Rawat, Aman Verma, Biplab Banerjee et al. — [DrstiBench: Right Look, Wrong Word: Does Readout Break Attribute Binding in Crowded Scenes?](http://arxiv.org/abs/2612.49252v1)
  <details><summary>📄 Abstract</summary>
  When an image contains several similar-looking instances of one class and a model is asked about one of them, it frequently answers with a property belonging to a different instance. We call this attribute misbinding and argue that it is distinct from standard accuracy. We introduce DrstiBench, a diagnostic benchmark built from 469 redistributable Creative Commons images of dense, culturally rich crowd scenes, each containing at least 6 individually localizable, attribute-varied instances of one...
  </details>

- **2026-12-30** — Jaemoo Choi, Wei Guo, Molei Tao et al. — [A Tale of Two Centers: Understanding and Improving Reward Fine-Tuning of Flow Models](http://arxiv.org/abs/2612.49175v1)
  <details><summary>📄 Abstract</summary>
  Reward-based fine-tuning is central to aligning flow models and few-step models, improving their performance on downstream tasks. Practical use requires support for rollouts with classifier-free guidance (CFG), off-policy rollouts, and few-step models. CFG substantially improves sample quality, off-policy training allows multiple updates on the same samples, and few-step models enable real-time generation. However, these settings complicate fine-tuning because rollouts are generated by a guided ...
  </details>

- **2026-12-30** — Azzeddine Ihsine, Sara Ihsine — [Framed or Unframed? What D-POAF Adds to AI Coding Agents: Context, Traceability and Governed Adaptation](http://arxiv.org/abs/2612.49169v1)
  <details><summary>📄 Abstract</summary>
  AI coding agents can deliver functional code from brief prompts, but organisations also need traceable decisions, verification records, and governed adaptation. We evaluate four D-POAF phases on two author-designed Python projects with frozen hidden tests, drawing on 102 completed runs: 78 original Codex CLI and Claude Code runs, 12 Codex information-matched and sequencing controls, and 12 matched Codex cross-Wave governance continuations. Full framing passed 100% of final hidden tests, compared...
  </details>

- **2026-12-30** — Mingzhao Zhu, Songlei Wang, Bingzhe Wu et al. — [CryptoArena: Benchmarking Autonomous Cryptographic Engineering and Analysis for LLM Coding Agents](http://arxiv.org/abs/2612.47960v2)
  <details><summary>📄 Abstract</summary>
  LLM coding agents have made rapid progress on general software engineering, yet their ability to autonomously write reliable cryptographic code remains under-evaluated. Unlike ordinary software, a single subtle oversight in a cryptographic implementation can invalidate security guarantees even when every functional test passes. Existing benchmarks mostly focus on theoretical Q\&A, isolated code snippets, or prompts that explicitly enumerate security checklists, making them ill-suited to measure ...
  </details>

- **2026-12-30** — Azza Bouleimen — [Towards Intervention Policies on Social Media for a Better Society: Understanding Users' Behavior and Validating Generative Simulations](http://arxiv.org/abs/2612.49171v1)
  <details><summary>📄 Abstract</summary>
  Undesired behaviors in online environments such as misinformation and hate speech are a concerning widespread phenomenon, especially on social media. These harms present serious consequences on public health, democracy and mental health. This thesis acknowledges the importance of effective intervention policies implemented in online social platforms to mitigate these harms. A review of the current state of the art revealed the limited efficiency of most interventions and the counter-productivity...
  </details>

- **2026-12-30** — Pengchong Qiao, Kehan Li, Zesen Cheng et al. — [Neso-Flash: Decoupling Thinking and Acting for Fast Robot-Use Agent](http://arxiv.org/abs/2612.49170v1)
  <details><summary>📄 Abstract</summary>
  Robot-Use Agents (RUAs) extend the agentic capabilities of large language models (LLMs) to robot manipulation, demonstrating promising generalization across objects, scenes, and robot embodiments. Existing RUAs generally follow an observe--think--act loop in which they perform detailed reasoning about visual feedback at the cost of substantial inference latency. To achieve fast action execution while preserving deliberate planning, we introduce Neso-Flash, a unified robot-use agent that integrat...
  </details>

- **2026-12-30** — Xi Chu — [From Brand Preference to Position Bias: How Marketing Claims Reshape LLM Product Recommendations](http://arxiv.org/abs/2612.49494v1)
  <details><summary>📄 Abstract</summary>
  A new brand starts winning recommendations after adding a marketing claim. Does it still win when the products switch places? We analyze 2,219 choices by three large language models. Each model chose between an established skincare brand (the incumbent) and a fictional challenger. With no added text, the incumbent won all 147 valid choices. When listed first, the challenger won a majority in 44 of 90 comparisons. In 19 of those 44, the incumbent regained the majority when the order was reversed....
  </details>

- **2026-12-30** — Aaron Shah, Asad Khan, Rohan Kanti et al. — [Physics Shaped by Loss: Learning and Using Physical Representations under Flow Matching and Noise Prediction](http://arxiv.org/abs/2612.49493v1)
  <details><summary>📄 Abstract</summary>
  Video generators learn internal representations of the physical world without explicit supervision on physical quantities, yet how training signals influence the acquisition and downstream use of this physical knowledge remains poorly understood. We present, to our knowledge, the first controlled interpretability study comparing how noise-prediction diffusion and linear flow matching shape physical scene representations and their use in video generation. Across tested settings and readouts, flow...
  </details>

- **2026-12-30** — Tianqi Hong — [From One Request to a Planning Report: A Multi-Agent LLM Workflow for Large-Load Interconnection Studies across Steady-State, Phasor and EMT Tools](http://arxiv.org/abs/2612.49457v1)
  <details><summary>📄 Abstract</summary>
  Transmission interconnection studies for large loads, such as data center campuses, typically require multiple engineering specialists and simulation tools. This work demonstrates an end-to-end autonomous transmission planning framework driven by large language model (LLM) agents, integrating steady-state, phasor-domain dynamic, and electromagnetic transient (EMT) analyses. A master agent interprets study requirements, formulates a study plan, coordinates specialist agents, and synthesizes their...
  </details>

- **2026-12-30** — Zakaria Lemhaouri — [Generalization Across Reference Sequences in Transformer-Based Quadrotor Motor Control](http://arxiv.org/abs/2612.49425v1)
  <details><summary>📄 Abstract</summary>
  Vision-language-action (VLA) models are gaining increasing attention in aerial robotics. In existing approaches, these models can interpret visual observations and natural language instructions to generate reference waypoints, while a separate autopilot handles stabilization and trajectory tracking. In this letter, we investigate the capability of a lightweight Transformer, a fundamental building block of VLA models, to perform low-level quadrotor control as a first step toward a unified navigat...
  </details>

- **2026-12-30** — Tusher Bhomik, Soumik Bhattacharjee — [Derail, Then Repair: How a Chat Template Inflates Reported RL Gains in Math Language Models](http://arxiv.org/abs/2612.49352v1)
  <details><summary>📄 Abstract</summary>
  Reinforcement learning with verifiable rewards (RLVR) is a standard way to improve language models at math. A common setup trains a base model (one never taught to chat) while showing it every problem inside a chat template (special markers that present the problem as a user message to a chatbot), then reports the gain under that same template. We show that this setup can make RL look far more effective than it is. The chat template by itself breaks Qwen base models: on the MATH-500 benchmark, Q...
  </details>

- **2026-12-30** — Amirhossein Firouzi, Hossein Ghaffarnejad — [Reheating constraints for large-field Coleman--Weinberg inflation in unimodular gravity](http://arxiv.org/abs/2612.49347v1)
  <details><summary>📄 Abstract</summary>
  We derive the reheating constraints for the large-field branch of Coleman--Weinberg (CW) inflation in unimodular scalar--tensor gravity, using the Einstein-frame formulation of the model. The scalar dynamics are described by the Einstein-frame potential and the field-space kinetic factor generated by the Weyl transformation. We apply the constant-effective-equation-of-state matching method for single-field inflation and determine the reheating e-fold number, $N_{\rm re}$, and temperature, $T_{\r...
  </details>

- **2026-12-30** — Jerry L. Bona, Andreas Chatziafratis, Hongqiu Chen et al. — [The linear BBM equation on the quarter-plane, revisited: A comprehensive rigorous analytical theory via the unified transform](http://arxiv.org/abs/2612.49325v1)
  <details><summary>📄 Abstract</summary>
  We develop a rigorous technique for explicitly solving and analysing fully inhomogeneous initial-boundary-value problems (IBVPs) for the linearised Benjamin-Bona-Mahony equation on the spacetime quarter-plane, with arbitrary parameters, initial data, boundary data and forcing, subject to appropriate admissibility conditions. We treat Dirichlet, Neumann and Robin problems within a unified framework inspired by the unified transform method of Fokas. Explicit integral representations are first deri...
  </details>

- **2026-12-30** — Pareel Amre, Adam Jatowt, Michael Färber et al. — [Do Structured Rationale Prompts Improve Probability Estimates? A Retrospective Metaculus Study](http://arxiv.org/abs/2612.49225v1)
  <details><summary>📄 Abstract</summary>
  We test whether asking language models to structure their explanations improves the probabilities they report for binary events. We hold news evidence fixed across prompts on 1,580 resolved Metaculus questions. Some articles describe completed events, making this a retrospective evaluation. When three models report event probabilities directly on a stratified 100-question sample, paired Brier intervals for the 24 structured-prompt comparisons either include zero or favor the neutral prompt. On a...
  </details>

- **2026-12-30** — J. J. Herrera-Aranda, G. Gomez-Trenado, Zihan Ye et al. — [Every Class Unseen Once: Nested Cross-Validation in Model Selection for Benchmarking Generalized Zero-Shot Learning](http://arxiv.org/abs/2612.49176v1)
  <details><summary>📄 Abstract</summary>
  Generalized zero-shot learning progress is assessed on one fixed split meant to exclude ImageNet-1K classes, so protocol limitations shape how gains are interpreted. Yet top methods differ narrowly over very few unseen classes (10 on AWA2), and 24 of 26 audited codebases pick checkpoints using the test-set harmonic mean. We ask how reliable comparisons are when unseen classes rotate with selection separated from testing and whether ImageNet-1K overlap affects accuracy or rankings. We propose CS2...
  </details>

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


## 📊 统计 / Statistics

| 分类 / Category | 论文数 / Count |
|------|--------|
| jailbreak | 787 |
| prompt-injection | 798 |
| memory-poisoning | 65 |
| tool-use-attack | 197 |
| backdoor | 628 |
| adversarial-attack | 721 |
| privacy-leakage | 4998 |
| steganography | 112 |
| misuse | 1535 |
| red-teaming | 175 |
| vulnerability | 4735 |
| defense | 4803 |
| alignment | 4451 |
| robustness | 4838 |
| watermark | 1001 |
| unlearning | 158 |
| agent-safety | 74 |
| benchmark | 87 |
| survey | 538 |
| other | 14066 |

---

📚 **全部 44767 篇论文**（2022 至今）请访问 [GitHub Pages](https://ny1024.github.io/AgentSafety-Papers/) 查看完整列表、搜索与筛选。

*Generated by AgentGuard at 2027-01-01 23:09:35*