# Awesome RL for Agents with stars

A curated list of reinforcement learning (RL) for agents.

> This list collects papers, tools, and demos that demonstrate how reinforcement learning can be applied to train or tune LLM/MLLM agents, with a focus on research-driven, computer-using, and tool-integrated agent behaviors. It is not associated with any survey or review — just a personal, living collection of resources on RL for agents. I’ll keep updating it as long as I’m still working in this area.

***

## Table of Contents

* [📚 Papers & Research](#-papers--research)
* [🕹️ Benchmarks](#-benchmarks)
* [🧪 Demos & Projects](#-demos--projects)
* [🧰 Toolkits & Frameworks](#-toolkits--frameworks)
* [📄 Tutorials & Blog Posts](#-tutorials--blog-posts)
* [🔗 Related Awesome Lists](#-related-awesome-lists)
* [🤝 Contributing](#-contributing)

***

## 📚 Papers & Research

### Survey & Review

* The Landscape of Agentic Reinforcement Learning for LLMs: A Survey [\[Preprint'25\]](https://arxiv.org/abs/2509.02547) [\[AwesomeList\]](https://github.com/xhyumiracle/Awesome-AgenticLLM-RL-Papers) ⭐ 1,937 | 🐛 18 | 📅 2026-06-18
* **Deep Research Agents**: A Systematic Examination And Roadmap [\[Preprint'25\]](https://arxiv.org/abs/2506.18096) [\[AwesomeList\]](https://github.com/ai-agents-2030/awesome-deep-research-agent) ⭐ 640 | 🐛 11 | 📅 2025-09-18
* A Survey of LLM-based Deep Search Agents: Paradigm, Optimization, Evaluation, and Challenges [\[Preprint'25\]](https://arxiv.org/abs/2508.05668) [\[AwesomeList\]](https://github.com/YunjiaXi/Awesome-Search-Agent-Papers) ⭐ 224 | 🐛 9 | 📅 2026-10-14

### RL for Computer-using Agents

* **UI-TARS-2 Technical Report**: Advancing GUI Agent with Multi-Turn Reinforcement Learning [\[Preprint'25\]](https://arxiv.org/abs/2509.02544) [\[Code\]](https://github.com/bytedance/UI-TARS) ⚠️ Archived
* **AutoWebGLM**: A Large Language Model-based Web Navigating Agent [\[KDD'24\]](https://dl.acm.org/doi/10.1145/3637528.3671620) [\[Preprint'24\]](https://arxiv.org/abs/2404.03648) [\[Code\]](https://github.com/THUDM/AutoWebGLM) ⭐ 932 | 🐛 13 | 🌐 Python | 📅 2024-09-27
* **OPENCUA**: OpenFoundations for Computer-Use Agents [\[Preprint'25\]](https://arxiv.org/abs/2508.09123) [\[Code\]](https://github.com/xlang-ai/OpenCUA) ⭐ 898 | 🐛 17 | 🌐 Python | 📅 2026-05-25
* **TMax**: A Simple Recipe for Terminal Agents [\[Preprint'26\]](https://arxiv.org/abs/2606.23321) [\[Code\]](https://github.com/hamishivi/tmax) ⭐ 381 | 🐛 2 | 🌐 Python | 📅 2026-11-02 [\[Blog\]](https://wai-org.com/blog/tmax/#training-tmax-with-rl)
* **ARPO**: End-to-End Policy Optimization for GUI Agents with Experience Replay [\[Preprint'25\]](https://arxiv.org/abs/2505.16282) [\[Code\]](https://github.com/dvlab-research/ARPO) ⭐ 163 | 🐛 10 | 🌐 Python | 📅 2025-05-29
* **UI-R1**: Enhancing Action Prediction of GUI Agents by Reinforcement Learning [\[Preprint'25\]](https://arxiv.org/abs//2503.21620) [\[Code\]](https://github.com/lll6gg/UI-R1) ⭐ 161 | 🐛 1 | 🌐 Python | 📅 2025-11-24
* **Digi-Q**: Learning Q-Value Functions for Training Device-Control Agents [\[Preprint'25\]](https://arxiv.org/abs/2502.15760) [\[Code\]](https://github.com/DigiRL-agent/digiq) ⭐ 120 | 🐛 0 | 🌐 Python | 📅 2025-04-08
* **InfiGUI-R1**: Advancing Multimodal GUI Agents from Reactive Actors to Deliberative Reasoners [\[Preprint'25\]](https://arxiv.org/abs/2504.14239) [\[Code\]](https://github.com/Reallm-Labs/InfiGUI-R1) ⭐ 65 | 🐛 1 | 🌐 Python | 📅 2025-12-04
* **A³**: Learning CLI Agents with Structured Action Credit under Selective Observation [\[NeurIPS'26\]](https://arxiv.org/abs/2605.08013) [\[Code\]](https://github.com/Hoyant-Su/Agentic-RL-A3) ⭐ 20 | 🐛 1 | 🌐 Python | 📅 2026-12-26 [\[Model\]](https://huggingface.co/Hoyant-Su/A3-Qwen3-14B)
* **Cracking the Code of Action**: a Generative Approach to Affordances for Reinforcement Learning [\[Preprint'25\]](https://arxiv.org/abs/2504.17282)

### RL for Research Agents

* **Tongyi DeepResearch**: A New Era of Open-Source AI Researchers [\[Blog\]](https://tongyi-agent.github.io/blog/introducing-tongyi-deep-research/) [\[Code\]](https://github.com/Alibaba-NLP/DeepResearch) ⭐ 20,245 | 🐛 109 | 🌐 Python | 📅 2026-02-27
* **WebShaper**: Towards Autonomous Information Seeking Agency [\[Preprint'25\]](https://arxiv.org/abs/2507.15061) [\[Code\]](https://github.com/Alibaba-NLP/WebAgent) ⭐ 20,245 | 🐛 109 | 🌐 Python | 📅 2026-02-27
* **WebSailor**: Navigating Super-human Reasoning for Web Agent [\[Preprint'25\]](https://arxiv.org/abs/2507.02592) [\[Code\]](https://github.com/Alibaba-NLP/WebAgent) ⭐ 20,245 | 🐛 109 | 🌐 Python | 📅 2026-02-27
* **Search-R1**: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning [\[COLM'25\]](https://arxiv.org/abs/2503.09516) [\[Code\]](https://github.com/petergriffinjin/search-r1) ⭐ 5,640 | 🐛 40 | 🌐 Python | 📅 2025-11-13
* **ReCall**: Learning to Reason with Tool Call for LLMs via Reinforcement Learning [\[Preprint'25\]](https://arxiv.org/abs/2503.19470) [\[Code\]](https://github.com/Agent-RL/ReCall) ⭐ 1,449 | 🐛 30 | 🌐 Python | 📅 2025-05-16
* **ZeroSearch**: Incentivize the Search Capability of LLMs without Searching [\[Preprint'25\]](https://arxiv.org/abs/2505.04588) [\[Code\]](https://github.com/Alibaba-nlp/ZeroSearch) ⭐ 1,310 | 🐛 4 | 🌐 Python | 📅 2025-08-16
* **ARPO**: Agentic Reinforced Policy Optimization [\[Preprint'25\]](https://arxiv.org/abs/2507.19849) [\[Code\]](https://github.com/dongguanting/ARPO) ⭐ 1,155 | 🐛 5 | 🌐 Python | 📅 2026-10-11
* **DeepResearcher**: Scaling Deep Research via Reinforcement Learning in Real-world Environments [\[EMNLP'25\]](https://arxiv.org/abs/2504.03160) [\[Code\]](https://github.com/GAIR-NLP/DeepResearcher) ⭐ 806 | 🐛 9 | 🌐 Python | 📅 2026-11-04
* **R1-Searcher**: Incentivizing the Search Capability in LLMs via Reinforcement Learning [\[Preprint'25\]](https://arxiv.org/abs/2503.05592) [\[Code\]](https://github.com/RUCAIBox/R1-Searcher) ⭐ 729 | 🐛 21 | 🌐 Python | 📅 2025-08-05
* Beyond Ten Turns: Unlocking Long-Horizon Agentic Search with Large-Scale Asynchronous RL [\[Preprint'25\]](https://arxiv.org/abs/2508.07976v2) [\[Code\]](https://github.com/inclusionAI/ASearcher) ⭐ 616 | 🐛 14 | 🌐 Python | 📅 2027-01-01
* **Cognitive Kernel-Pro**: A Framework for Deep Research Agents and Agent Foundation Models Training [\[Preprint'25\]](https://arxiv.org/abs/2508.00414) [\[Code\]](https://github.com/Tencent/CognitiveKernel-Pro) ⭐ 531 | 🐛 5 | 🌐 Python | 📅 2026-10-21
* **SSRL**: Self-Search Reinforcement Learning [\[Preprint'25\]](https://arxiv.org/abs/2508.10874) [\[Code\]](https://github.com/TsinghuaC3I/SSRL) ⭐ 211 | 🐛 0 | 🌐 Python | 📅 2025-08-20
* **REDSearcher**: A Scalable and Cost-Efficient Framework for Long-Horizon Search Agents [\[Preprint'26\]](https://arxiv.org/abs/2602.14234) [\[Code\]](https://github.com/RedSearchAgent/REDSearcher) ⭐ 147 | 🐛 7 | 🌐 Python | 📅 2026-12-04
* **SPADER**: Step-wise Peer Advantage with Diversity-Aware Exploration Rewards for Multi-Answer Question Answering [\[EMNLP'26\]](https://aclanthology.org/2026.emnlp-main.894/) [\[Code\]](https://github.com/KhanCold/spader) ⭐ 134 | 🐛 0 | 🌐 Python | 📅 2026-11-08
* **R1-Searcher++**: Incentivizing the Dynamic Knowledge Acquisition of LLMs via Reinforcement Learning [\[Preprint'25\]](https://arxiv.org/abs/2505.17005) [\[Code\]](https://github.com/RUCAIBox/R1-Searcher-plus) ⭐ 84 | 🐛 5 | 🌐 Python | 📅 2025-05-25
* **R-Search**: Empowering LLM Reasoning with Search via Multi-Reward Reinforcement Learning [\[Preprint'25\]](https://arxiv.org/abs/2506.04185) [\[Code\]](https://github.com/QingFei1/R-Search) ⭐ 38 | 🐛 3 | 🌐 Python | 📅 2026-08-11
* **Feynman-0 Flash**: First Steps Toward Scalable RL on Science Tasks [\[Preprint'26\]](https://arxiv.org/abs/2612.07814) [\[Model\]](https://huggingface.co/benchflow/Feynman-0-Flash)
* **MultiAgent-OPD**: End-to-End Training of Hierarchical Multi-Agent Systems with On-Policy Distillation [\[Preprint'26\]](https://arxiv.org/abs/2610.23234)
* **ArenaRL**: Scaling RL for Open-Ended Agents via Tournament-based Relative Ranking [\[Preprint'26\]](https://arxiv.org/abs/2601.06487)
* **IterResearch**: Rethinking Long-Horizon Agents via Markovian State Reconstruction [\[Preprint'25\]](https://arxiv.org/abs/2511.07327)
* Tree Search for LLM Agent Reinforcement Learning [\[Preprint'25\]](https://arxiv.org/abs/2509.21240)
* **MiroMind Open Deep Research** [\[Blog\]](https://miromind.ai/blog/miromind-open-deep-research) [\[Code\]](https://github.com/MiroMindAI)
* **Kimi-Researcher**: End-to-End RL Training for Emerging Agentic Capabilities [\[Blog\]](https://moonshotai.github.io/Kimi-Researcher/)
* **Agentic Reasoning**: Reasoning LLMs with Tools for the Deep Research [\[Preprint'25\]](https://arxiv.org/abs/2502.04644) [\[Code\]](https://github.com/theworldofagents/Agentic-Reasoning)

### RL for Tool-using Problem Solver

* **VerlTool**: Towards Holistic Agentic Reinforcement Learning with Tool Use [\[Preprint'25\]](https://arxiv.org/abs/2509.01055) [\[Code\]](https://github.com/TIGER-AI-Lab/verl-tool) ⭐ 1,062 | 🐛 15 | 🌐 Python | 📅 2026-07-15
* **ToolRL**: Reward is All Tool Learning Needs [\[Preprint'25\]](https://arxiv.org/abs/2504.13958) [\[Code\]](https://github.com/qiancheng0/ToolRL) ⭐ 539 | 🐛 2 | 🌐 Python | 📅 2025-10-16
* **TORL**: Scaling Tool-Integrated RL [\[Preprint'25\]](https://arxiv.org/pdf/2503.23383) [\[Code\]](https://github.com/GAIR-NLP/ToRL) ⭐ 352 | 🐛 24 | 🌐 Python | 📅 2025-05-24
* **Agent models**: Internalizing Chain-of-Action Generation into Reasoning models [\[Preprint'25\]](https://arxiv.org/abs/2503.06580) [\[Code\]](https://github.com/ADaM-BJTU/AutoCoA) ⭐ 134 | 🐛 4 | 🌐 Python | 📅 2025-03-18
* **VisualToolAgent (VisTA)**: A Reinforcement Learning Framework for Visual Tool Selection [\[Preprint'25\]](https://arxiv.org/abs/2505.20289) [\[Code\]](https://github.com/OoDBag/VisTA) ⭐ 30 | 🐛 4 | 🌐 Python | 📅 2025-05-31
* **ToolMaster**: Teaching LLMs to Learn Tool Trialing and Execution through Environment Interaction [\[Preprint'26\]](https://arxiv.org/abs/2601.12762) [\[Code\]](https://github.com/NEUIR/ToolMaster) ⭐ 8 | 🐛 1 | 🌐 Python | 📅 2026-01-21
* **DRACO**: Fine-Grained Credit Assignment with Dynamic Rubrics for Long-Horizon Agent Training [\[Preprint'26\]](https://arxiv.org/abs/2609.04094) [\[Code\]](https://github.com/IBM/draco)
* Incentivizing Agentic Reasoning in LLM Judges via Tool-Integrated Reinforcement Learning [\[Preprint'25\]](https://arxiv.org/abs/2510.23038)
* **OTC**: Optimal Tool Calls via Reinforcement Learning [\[Preprint'25\]](https://arxiv.org/abs/2504.14870)
* **ReTool**: Reinforcement Learning for Strategic Tool Use in LLMs [\[Preprint'25\]](https://arxiv.org/abs/2504.11536)

### Self-Playing Agent with RL

* **Agent0-VL**: Exploring Self-Evolving Agent for Tool-Integrated Vision-Language Reasoning [\[Preprint'25\]](https://arxiv.org/abs/2511.19900) [\[Code\]](https://github.com/aiming-lab/Agent0) ⭐ 1,299 | 🐛 13 | 🌐 Python | 📅 2026-07-10
* **Agent0**: Unleashing Self-Evolving Agents from Zero Data via Tool-Integrated Reasoning [\[Preprint'25\]](https://arxiv.org/abs/2511.16043) [\[Code\]](https://github.com/aiming-lab/Agent0) ⭐ 1,299 | 🐛 13 | 🌐 Python | 📅 2026-07-10
* **Search Self-play**: Pushing the Frontier of Agent Capability without Supervision [\[ICLR'26\]](https://arxiv.org/abs/2510.18821) [\[Code\]](https://github.com/Alibaba-Quark/SSP) ⭐ 109 | 🐛 1 | 🌐 Python | 📅 2026-07-23
* Toward Training Superintelligent Software Agents through Self-Play SWE-RL [\[Preprint'25\]](https://arxiv.org/abs/2512.18552)

### RL for Agent Memory

* **MemAgent**: Reshaping Long-Context LLM with Multi-Conv RL based Memory Agent [\[Preprint'25\]](https://arxiv.org/abs/2507.02259) [\[Code\]](https://github.com/BytedTsinghua-SIA/MemAgent) ⭐ 1,119 | 🐛 21 | 🌐 Python | 📅 2026-05-12
* **MEM1**: Learning to Synergize Memory and Reasoning for Efficient Long-Horizon Agents [\[Preprint'25\]](https://arxiv.org/abs/2506.15841)

### RL for Multi-Modal Agent (Thinking w Image / MMSearch)

* **DeepEyes**: Incentivizing "Thinking with Images" via Reinforcement Learning [\[ICLR'26\]](https://arxiv.org/abs/2505.14362) [\[Code\]](https://github.com/Visual-Agent/DeepEyes) ⭐ 1,305 | 🐛 93 | 🌐 Python | 📅 2025-11-20
* **DeepEyesV2**: Toward Agentic Multimodal Model [\[ICLR'26\]](https://arxiv.org/abs/2511.05271v1) [\[Code\]](https://github.com/Visual-Agent/DeepEyesV2) ⭐ 649 | 🐛 32 | 🌐 Python | 📅 2026-02-26
* **MMSearch-R1**: Incentivizing LMMs to Search [\[Preprint'25\]](https://arxiv.org/abs/2506.20670) [\[Code\]](https://github.com/EvolvingLMMs-Lab/multimodal-search-r1) ⭐ 493 | 🐛 5 | 🌐 Python | 📅 2026-04-07
* **Zooming without Zooming**: Region-to-Image Distillation for Fine-Grained Multimodal Perception [\[Preprint'26\]](https://arxiv.org/abs/2602.11858) [\[Code\]](https://github.com/inclusionAI/Zooming-without-Zooming) ⭐ 202 | 🐛 0 | 🌐 Python | 📅 2026-10-29

### RL with Agent Skills

* **SkillRL**: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning [\[Preprint'26\]](https://arxiv.org/abs/2602.08234) [\[Code\]](https://github.com/aiming-lab/SkillRL) ⭐ 1,088 | 🐛 2 | 🌐 Python | 📅 2026-09-25

* **Harness-Aware Training (HAT)**: Training Agents to Evolve with Their Harness: TaoLive Digital Avatar Agent Technical Report [\[Preprint'26\]](https://arxiv.org/abs/2608.15763) [\[Project\]](https://sunyuhan19981208.github.io/Harness-Aware-Training/) — Reinforcement learning across augmented skills, tools, prompts, and hooks for adaptation to harness changes.

### Reinforcement Learning Scaling

* **DAPO**: An Open-Source LLM Reinforcement Learning System at Scale [\[Preprint'25\]](https://arxiv.org/abs/2503.14476v1) [\[Code\]](https://github.com/BytedTsinghua-SIA/DAPO) ⭐ 1,965 | 🐛 26 | 🌐 Python | 📅 2025-05-11
* **Skywork-OR1 (Open Reasoner 1)** [\[Blog\]](https://capricious-hydrogen-41c.notion.site/Skywork-Open-Reaonser-Series-1d0bc9ae823a80459b46c149e4f51680) [\[Code\]](https://github.com/SkyworkAI/Skywork-OR1) ⭐ 738 | 🐛 18 | 🌐 Python | 📅 2025-06-06
* **LIMR**: Less is More for RL Scaling [\[Preprint'25\]](https://arxiv.org/abs/2502.11886) [\[Code\]](https://github.com/GAIR-NLP/LIMR) ⭐ 222 | 🐛 15 | 🌐 Python | 📅 2025-02-20
* The Art of Scaling Reinforcement Learning Compute for LLMs [\[Preprint'25\]](https://arxiv.org/abs/2510.13786)
* Group Sequence Policy Optimization [\[Preprint'25\]](https://arxiv.org/abs/2507.18071)
* **Skywork R1V2**: Multimodal Hybrid Reinforcement Learning for Reasoning [\[Preprint'25\]](https://arxiv.org/abs/2504.16656) [\[Model\]](https://huggingface.co/Skywork/Skywork-R1V2-38B)
* A Minimalist Approach to LLM Reasoning: from Rejection Sampling to Reinforce [\[Preprint'25\]](https://arxiv.org/abs/2504.11343)
* **o3 & o4-mini**: Introducing OpenAI o3 and o4-mini [\[Blog\]](https://openai.com/index/introducing-o3-and-o4-mini/)
* **VAPO**: Efficient and Reliable Reinforcement Learning for Advanced Reasoning Tasks [\[Preprint'25\]](https://arxiv.org/abs/2504.05118)
* **DeepSeek-R1**: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning [\[Preprint'25\]](https://arxiv.org/abs/2501.12948)
* **Kimi k1.5**: Scaling Reinforcement Learning with LLMs [\[Preprint'25\]](https://arxiv.org/abs/2501.12599)

### Others

* Seed-1.8 [\[Code\]](https://github.com/ByteDance-Seed/Seed-1.8) ⭐ 219 | 🐛 5 | 🌐 Jupyter Notebook | 📅 2025-12-19
* **dots3-note Preview**: A Small but Mighty Step Toward Long-Horizon Agency in Real Life [\[Blog\]](https://studio.dots.ai/dots/dots3-en.html) [\[Code\]](https://github.com/studio-dots-ai/dots3-note-prev) ⭐ 153 | 🐛 2 | 📅 2026-08-14
* **More Methods, Better Agents?** A Reality Check on Self-Distillation in Agentic Reinforcement Learning [\[Preprint'26\]](https://arxiv.org/abs/2610.19789) [\[Code\]](https://github.com/aim-uofa/Self-Distillation-AgentRL) ⭐ 101 | 🐛 0 | 🌐 Python | 📅 2026-10-15
* **MPO**: Boosting LLM Agents with Meta Plan Optimization [\[Preprint'25\]](https://arxiv.org/abs/2503.02682) [\[Code\]](https://github.com/WeiminXiong/MPO) ⭐ 82 | 🐛 7 | 🌐 Python | 📅 2025-08-20
* **MOPD-Bench**: Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation [\[Preprint'26\]](https://arxiv.org/abs/2612.36522) [\[Code\]](https://github.com/aim-uofa/MOPD-Bench) ⭐ 63 | 🐛 3 | 🌐 Python | 📅 2026-12-23 [\[Website\]](https://aim-uofa.github.io/MOPD-Bench/)
* **NeuroMAS**: NeuroMAS: Multi-Agent Systems as Neural Networks with Joint Reinforcement Learning \[[Paper](https://openreview.net/pdf?id=psCz7NClif)] \[[arXiv](https://arxiv.org/abs/2605.16757)] \[[Code](https://github.com/haoranlustat/NeuroMAS) ⭐ 6 | 🐛 0 | 🌐 Python | 📅 2026-12-18] – Role-free LLM agents in a layered text-passing topology, trained jointly with REINFORCE from a shared final reward; The First Conference on Statistics and Trustworthy AI for Cross (X)-Domain Acceleration (STAI-X 2026), Paper Award Honorable Mention.
* **UFO**: A Simple "Try Again" Can Elicit Multi-Turn LLM Reasoning [\[Preprint'25\]](https://arxiv.org/abs/2507.14295) [\[Code\]](https://github.com/lichengliu03/unary-feedback)
* Self-Challenging Language Model Agents [\[Preprint'25\]](https://arxiv.org/abs/2506.01716v1)

## 🕹 Benchmarks

### CLI

* **Terminal-Bench**: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces [\[Preprint'26\]](https://arxiv.org/abs/2601.11868) [\[Website\]](https://www.tbench.ai/) [\[Code\]](https://github.com/harbor-framework/terminal-bench) ⭐ 1,381 | 🐛 350 | 🌐 Python | 📅 2026-12-31
* **Terminal-Bench-Science**: Evaluating AI agents on research workflows across scientific domains [\[Website\]](https://www.terminal-bench-science.ai/) [\[Code\]](https://github.com/harbor-framework/terminal-bench-science) ⭐ 1,092 | 🐛 429 | 🌐 Python | 📅 2027-01-02
* **Science's Last Exam** [\[Website\]](https://sciences-last-exam.org/) [\[Code\]](https://github.com/Gen-Verse/Science-Last-Exam) ⭐ 53 | 🐛 6 | 🌐 Python | 📅 2027-01-01
* **ShellOps**: A Verifiable CLI Benchmark Suite for Repository-Scale Filesystem Tasks [\[NeurIPS'26\]](https://arxiv.org/abs/2605.08013) [\[Dataset\]](https://huggingface.co/datasets/Hoyant-Su/ShellOps) [\[Code\]](https://github.com/Hoyant-Su/Agentic-RL-A3) ⭐ 20 | 🐛 1 | 🌐 Python | 📅 2026-12-26

### Deep research

* **BrowseComp**: a benchmark for browsing agents [\[Blog\]](https://openai.com/index/browsecomp/) [\[Paper\]](https://cdn.openai.com/pdf/5e10f4ab-d6f7-442e-9508-59515c65e35d/browsecomp.pdf) [\[Code\]](https://github.com/openai/simple-evals) ⭐ 4,738 | 🐛 110 | 🌐 Python | 📅 2026-04-22
* **Vision-DeepResearch Benchmark**: Rethinking Visual and Textual Search for Multimodal Large Language Models [\[Preprint'26\]](https://arxiv.org/abs/2602.02185) [\[Code\]](https://github.com/Osilly/Vision-DeepResearch) ⭐ 692 | 🐛 5 | 🌐 Python | 📅 2026-08-08
* **Marco Search Agent**: Towards Real‑World and Challenging Agentic Search (including HSCodeComp and DeepWideSearch) [\[Preprint'25(1)\]](https://arxiv.org/abs/2510.19631) [\[Preprint'25(2)\]](https://arxiv.org/abs/2510.20168) [\[Code\]](https://github.com/AIDC-AI/Marco-Search-Agent) ⭐ 345 | 🐛 5 | 🌐 Python | 📅 2026-12-04
* Watching, Reasoning, and Searching: A Video Deep Research Benchmark on Open Web for Agentic Video Reasoning [\[Preprint'26\]](https://arxiv.org/abs/2601.06943) [\[Code\]](https://github.com/QuantaAlpha/VideoDR-Benchmark) ⭐ 169 | 🐛 0 | 🌐 Python | 📅 2026-10-26
* **BrowseComp-ZH**: Benchmarking the Web Browsing Ability of Large Language Models in Chinese [\[Preprint'25\]](https://arxiv.org/abs/2504.19314) [\[Code\]](https://github.com/PALIN2018/BrowseComp-ZH) ⭐ 167 | 🐛 6 | 🌐 Python | 📅 2025-05-14
* **OmniGAIA**: Towards Native Omni-Modal AI Agents [\[Preprint'26\]](https://arxiv.org/abs/2602.22897) [\[Code\]](https://github.com/RUC-NLPIR/OmniGAIA) ⭐ 149 | 🐛 2 | 🌐 Python | 📅 2026-04-02
* **AgentVista**: Evaluating Multimodal Agents in Ultra-Challenging Realistic Visual Scenarios [\[Preprint'26\]](https://arxiv.org/abs/2602.23166) [\[Code\]](https://github.com/hkust-nlp/AgentVista) ⭐ 79 | 🐛 0 | 🌐 Python | 📅 2026-11-07
* **MM-BrowseComp**: A Comprehensive Benchmark for Multimodal Browsing Agents [\[ICLR'26\]](https://arxiv.org/abs/2508.13186) [\[Code\]](https://github.com/MMBrowseComp/MM-BrowseComp) ⭐ 72 | 🐛 3 | 🌐 Python | 📅 2026-01-04
* **MMSearch-Plus**: Benchmarking Provenance-Aware Search for Multimodal Browsing Agents [\[Preprint'25\]](https://arxiv.org/abs/2508.21475) [\[Code\]](https://github.com/mmsearch-plus/MMSearch-Plus) ⭐ 17 | 🐛 0 | 🌐 Python | 📅 2026-10-18
* **FinSearchComp**: Towards a Realistic, Expert-Level Evaluation of Financial Search and Reasoning [\[Preprint'25\]](https://arxiv.org/abs/2509.13160) [\[Code\]](https://randomtutu.github.io/FinSearchComp/)
* **BrowseComp-Plus**: A More Fair and Transparent Evaluation Benchmark of Deep-Research Agent [\[Preprint'25\]](https://arxiv.org/abs/2508.06600v1) [\[Huggingface\]](https://huggingface.co/datasets/Tevatron/browsecomp-plus)
* **xbench**: Tracking Agents Productivity Scaling With Profession-Aligned Real-World Evaluations [\[Preprint'25\]](https://arxiv.org/abs/2506.13651) [\[Website\]](https://xbench.org/)

### Computer Use

* **OSWorld**: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments [\[NeurIPS'24\]](https://proceedings.neurips.cc/paper_files/paper/2024/hash/5d413e48f84dc61244b6be550f1cd8f5-Abstract-Datasets_and_Benchmarks_Track.html) [\[Code\]](https://github.com/xlang-ai/OSWorld) ⭐ 3,351 | 🐛 115 | 🌐 Python | 📅 2027-01-02
* **ClawBench**: Can AI Agents Complete Everyday Online Tasks? [\[Preprint'26\]](https://arxiv.org/abs/2604.08523) [\[Code\]](https://github.com/TIGER-AI-Lab/ClawBench) ⭐ 1,482 | 🐛 181 | 🌐 Python | 📅 2026-12-13 [\[Website\]](https://claw-bench.com/)
* **Agents' Last Exam** [\[Preprint'26\]](https://arxiv.org/abs/2606.05405) [\[Code\]](https://github.com/rdi-berkeley/agents-last-exam) ⭐ 1,236 | 🐛 62 | 🌐 Python | 📅 2027-01-01 [\[Website\]](https://agents-last-exam.org/)
* **OSWorld 2.0**: Benchmarking Computer Use Agents on Long-Horizon Real-World Tasks [\[Preprint'26\]](https://arxiv.org/abs/2606.29537) [\[Code\]](https://github.com/xlang-ai/OSWorld-V2) ⭐ 505 | 🐛 101 | 🌐 Python | 📅 2027-01-02
* **SeeClick**: Harnessing GUI Grounding for Advanced Visual GUI Agents [\[ACL'24\]](https://aclanthology.org/2024.acl-long.505.pdf) [\[Code\]](https://github.com/njucckevin/SeeClick) ⭐ 497 | 🐛 4 | 🌐 HTML | 📅 2025-07-13
* **ScreenSpot-Pro**: GUI Grounding for Professional High-Resolution Computer Use [\[Paper\]](https://likaixin2000.github.io/papers/ScreenSpot_Pro.pdf) [\[Code\]](https://github.com/likaixin2000/ScreenSpot-Pro-GUI-Grounding) ⭐ 396 | 🐛 7 | 🌐 Python | 📅 2026-12-27
* **Computer Agent Arena**: Compare & Test AI Agents on Crowdsourced Real-World Computer Use Tasks [\[Platform\]](https://arena.xlang.ai/) [\[Code\]](https://github.com/xlang-ai/computer-agent-arena) ⭐ 70 | 🐛 2 | 🌐 HTML | 📅 2026-02-26

## 🧪 Demos & Projects

### RL-based LLM agent tuning

* **OpenManus-RL** [\[Code\]](https://github.com/OpenManus/OpenManus-RL) ⭐ 4,188 | 🐛 28 | 🌐 Python | 📅 2026-05-05 & **OpenManus** [\[Code\]](https://github.com/mannaandpoem/OpenManus) ⭐ 770 | 🐛 43 | 📅 2025-06-21
* **RAGEN**: Training Agents by Reinforcing Reasoning [\[Code\]](https://github.com/ZihanWang314/ragen) ⭐ 2,867 | 🐛 35 | 🌐 Python | 📅 2026-12-27
* **SkyRL-v0**: Train Real-World Long-Horizon Agents via Reinforcement Learning [\[Blog\]](https://novasky-ai.notion.site/skyrl-v0) [\[Code\]](https://github.com/NovaSky-AI/SkyRL) ⭐ 2,650 | 🐛 726 | 🌐 Python | 📅 2027-01-02
* **Agent-R1**: Training Powerful LLM Agents with End-to-End Reinforcement Learning [\[Code\]](https://github.com/0russwest0/Agent-R1) ⭐ 1,738 | 🐛 52 | 🌐 Python | 📅 2026-12-21
* **XiaomiMiMo/verl** [\[Code\]](https://github.com/XiaomiMiMo/verl) ⭐ 782 | 🐛 3 | 🌐 Python | 📅 2026-10-19
* **VAGEN**: Training VLM Agents with Multi-Turn Reinforcement Learning [\[Code\]](https://github.com/RAGEN-AI/vagen) ⭐ 532 | 🐛 3 | 🌐 Python | 📅 2026-12-31
* **Terminal-Bench-RL**: Training Long-Horizon Terminal Agents with Reinforcement Learning [\[Code\]](https://github.com/Danau5tin/terminal-bench-rl) ⭐ 419 | 🐛 1 | 🌐 Python | 📅 2025-08-24
* **Claw-R1**: Empowering OpenClaw with Advanced Agentic RL [\[Page\]](https://agentr1.github.io/Claw-R1/) [\[Code\]](https://github.com/AgentR1/Claw-R1) ⭐ 193 | 🐛 1 | 🌐 Python | 📅 2026-12-04
* **MotorAssistEnv**: Biophysically Calibrated Closed-Loop Deep Brain Stimulation RL Environment for LLM & Policy Agents (OpenEnv + Gymnasium + GRPO) [\[Docs\]](https://virushacks.github.io/parkinson-disease/) [\[Code\]](https://github.com/VirusHacks/parkinson-disease) ⭐ 4 | 🐛 140 | 🌐 Python | 📅 2026-12-31

### RL-based LLM tuning

* **Open-Reasoner-Zero**: An Open Source Approach to Scaling Up Reinforcement Learning on the Base Model [\[Preprint'25\]](https://arxiv.org/abs/2503.24290) [\[Code\]](https://github.com/Open-Reasoner-Zero/Open-Reasoner-Zero) ⭐ 2,103 | 🐛 24 | 🌐 Python | 📅 2025-06-02
* **simple\_GRPO** [\[Code\]](https://github.com/lsdefine/simple_GRPO) ⭐ 1,725 | 🐛 38 | 🌐 Python | 📅 2025-11-21

### MCP Agents

* **Agent2Agent (A2A) protocol** [\[Code\]](https://github.com/google/A2A) ⭐ 27,156 | 🐛 451 | 🌐 Shell | 📅 2027-01-01
* **mcp-agent** [\[Code\]](https://github.com/lastmile-ai/mcp-agent) ⭐ 8,613 | 🐛 255 | 🌐 Python | 📅 2026-01-25

## 🧰 Toolkits & Frameworks

* **verl**: Volcano Engine Reinforcement Learning for LLM [\[Code\]](https://github.com/volcengine/verl) ⭐ 24,741 | 🐛 2,013 | 🌐 Python | 📅 2027-01-02
* **slime**: An SGLang-Native Post-Training Framework for RL Scaling [\[Code\]](https://github.com/THUDM/slime) ⭐ 9,001 | 🐛 800 | 🌐 Python | 📅 2026-12-29
* **Harbor**: A framework for evaluating and optimizing agents and models in container environments [\[Code\]](https://github.com/harbor-framework/harbor) ⭐ 8,588 | 🐛 1,329 | 🌐 Python | 📅 2027-01-02
* **rLLM**: Reinforcement Learning for Language Agents [\[Code\]](https://github.com/rllm-org/rllm) ⭐ 5,974 | 🐛 282 | 🌐 Python | 📅 2026-12-18
* **HUD**: A toolkit for building RL environments with verifiable, task-based rewards for LLM agents (coding, browser, computer-use, robotics), runnable as evals and RL training [\[Code\]](https://github.com/hud-evals/hud-python) ⭐ 348 | 🐛 17 | 🌐 Python | 📅 2027-01-02
* **ROLL**: Reinforcement Learning Optimization for Large-Scale Learning [\[Code\]](https://github.com/alibaba/ROLL) ⭐ 22 | 🐛 45 | 🌐 Python | 📅 2027-01-02
* **AgentCreditBench**: Exact-oracle, CPU-only conformance tests for turn-level credit assignment and advantage estimators in agentic RL [\[Website\]](https://hectopascal.github.io/agent-credit-bench/) [\[Code\]](https://github.com/hectopascal/agent-credit-bench) ⭐ 6 | 🐛 0 | 🌐 Python | 📅 2027-01-01

## 📄 Tutorials & Blog Posts

* **Forge**: Scalable Agent RL Framework and Algorithm [\[Blog\]](https://www.minimax.io/news/forge-scalable-agent-rl-framework-and-algorithm)
* **Cut the Bill, Keep the Turns**: Affordable Multi-Turn Search RL [\[Blog\]](https://agate-slipper-ef0.notion.site/Cut-the-Bill-Keep-the-Turns-Affordable-Multi-Turn-Search-RL-003f78214a4d451fb06f453d084e666c)
* **Introducing ChatGPT agent**: bridging research and action [\[Blog\]](https://openai.com/index/introducing-chatgpt-agent/)
* **Context Engineering** [\[Github\]](https://github.com/davidkimai/Context-Engineering) ⭐ 9,351 | 🐛 3 | 🌐 Python | 📅 2026-02-27
* **The Second Half** [\[Blog\]](https://ysymyth.github.io/The-Second-Half/)

## 🔗 Related Awesome Lists

* **Agent-Memory-Paper-List** [\[List\]](https://github.com/Shichun-Liu/Agent-Memory-Paper-List) ⭐ 2,563 | 🐛 25 | 📅 2026-03-04 - covering agent memory papers
* **Awesome-AgenticLLM-RL-Papers** [\[List\]](https://github.com/xhyumiracle/Awesome-AgenticLLM-RL-Papers) ⭐ 1,937 | 🐛 18 | 📅 2026-06-18 - covering Agentic RL papers in both agentic capabilities and applications
* **Awesome Deep Research Agent** [\[List\]](https://github.com/ai-agents-2030/awesome-deep-research-agent) ⭐ 640 | 🐛 11 | 📅 2025-09-18 - covering deep research agents and benchmark results
* **Awesome-Agent-RL** [\[List\]](https://github.com/0russwest0/Awesome-Agent-RL) ⭐ 511 | 🐛 2 | 📅 2025-10-11 - covering RL for research agents
* **Awesome RL-based Agentic Search Papers** [\[List\]](https://github.com/ventr1c/Awesome-RL-based-Agentic-Search-Papers) ⭐ 301 | 🐛 8 | 📅 2026-07-30 - covering Agentic RL papers in agentic search systems
* **Awesome-Search-Agent-Papers** [\[List\]](https://github.com/YunjiaXi/Awesome-Search-Agent-Papers) ⭐ 224 | 🐛 9 | 📅 2026-10-14 - covering search agent papers
* **awesome-ml-agents** [\[List\]](https://github.com/tokarev-i-v/awesome-llm-rl-agents) ⭐ 1 | 🐛 0 | 📅 2023-08-27 - covering rl and agents before 2023

## 🤝 Contributing

Contributions are warmly welcome!

If you know a paper, tool, environment, or demo relevant to **RL for Agents**, feel free to open a pull request.

### Guidelines:

* Make sure the resource is publicly accessible and active.
* Use the same format as existing entries: `- **Name**: Title [Paper](link) [Code](link) – short description (optional).`
* Add entries under the most appropriate section.
* Avoid duplicates or resources that are already well-covered elsewhere.

We aim to keep this list high-quality, practical, and focused. Thank you for helping improve it! ✨

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2027-01-02._
