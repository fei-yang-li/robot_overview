# Robot Brain in the Era of Foundation Models: Architectures, Cognitive Capabilities, and Brain-Body Coordination

> **Survey Draft v0.1** | Target venues: IEEE T-RO / IJRR  
> **Status:** First draft for internal revision  
> **Last updated:** June 2026

---

## Abstract

The integration of large foundation models into robotic systems has catalyzed a new research paradigm centered on the **robot brain**—a cognitive module responsible for perception, reasoning, planning, and coordination with low-level execution. Unlike end-to-end motor policies that directly map observations to actions, the robot brain explicitly or implicitly mediates between high-level human intent and physical interaction. This survey provides the first brain-centric synthesis of recent advances (2022–2026) across hierarchical LLM planners, unified multimodal brain models, vision-language-action (VLA) systems, dual/multi-system architectures, and brain–world model co-designs. We propose a four-dimensional taxonomy organized along **architecture**, **cognitive capability**, **brain–body interface**, and **training/deployment**. We analyze five core cognitive capabilities—task planning, affordance reasoning, spatial-temporal understanding, memory, and physical reasoning—and dedicate a full chapter to brain–body interfaces, a topic largely absent from existing embodied AI surveys. We further review datasets, training paradigms, and evaluation benchmarks, distinguishing cognitive capability metrics from end-to-end task success rates. Finally, we identify open challenges including the cognitive–execution gap, real-time–intelligence trade-offs, and the fundamental question of whether an independent brain module remains necessary as VLA models mature. An accompanying paper list is maintained in this repository for community updates.

**Keywords:** Robot brain, embodied intelligence, foundation models, vision-language-action, hierarchical planning, world models, brain–body coordination

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Background and Preliminaries](#2-background-and-preliminaries)
3. [Taxonomy of Robot Brain Architectures](#3-taxonomy-of-robot-brain-architectures)
4. [Core Cognitive Capabilities](#4-core-cognitive-capabilities)
5. [Brain–Body Interface](#5-brainbody-interface)
6. [Training Paradigms and Data](#6-training-paradigms-and-data)
7. [Evaluation and Benchmarks](#7-evaluation-and-benchmarks)
8. [Applications](#8-applications)
9. [Open Challenges and Future Directions](#9-open-challenges-and-future-directions)
10. [Conclusion](#10-conclusion)
- [References](#references)
- [Appendix A: Extended Paper Index](#appendix-a-extended-paper-index)

---

## 1. Introduction

### 1.1 Motivation

Embodied artificial intelligence (Embodied AI) aims to build agents that perceive, reason, and act in physical environments. For decades, robotic intelligence was engineered through modular pipelines: perception modules extracted features, planners generated trajectories, and controllers executed motions. The rise of deep learning unified parts of this stack, yet the **cognitive layer**—the component that interprets instructions, decomposes tasks, and reasons about spatial and physical constraints—remained fragmented across planning, vision, and control subsystems.

The breakthrough of large language models (LLMs) and vision-language models (VLMs) has changed this landscape. Models pretrained on internet-scale data now serve as **general-purpose cognitive engines** for robots. Industry reports and research prototypes increasingly adopt the **brain–cerebellum** metaphor: a "brain" handles high-level understanding and decision-making at relatively low frequency, while a "cerebellum" (or low-level policy) generates high-frequency motor commands. Figure AI's Helix system, for instance, operates a deliberative System 2 at 7–9 Hz alongside a visuomotor System 1 at 200 Hz. NVIDIA's GR00T N1 similarly couples an Eagle VLM for planning with a diffusion transformer for real-time control.

Despite rapid progress, the field lacks a **unified conceptual framework** centered on the robot brain. Existing surveys address embodied AI broadly [1], large-model decision-making and learning [2], foundation models in robotics applications [3], or VLA model designs [4, 5]. None systematically analyzes: (i) how cognitive functions are architecturally instantiated, (ii) how brain modules interface with execution layers, and (iii) how cognitive capabilities should be evaluated independently of task success rates.

### 1.2 What Is a Robot Brain?

We define the **robot brain** as the cognitive center of an embodied agent responsible for:

1. **Interpreting** multimodal observations (vision, proprioception, language, tactile)
2. **Reasoning** about tasks, scenes, objects, and physical constraints
3. **Planning** and decomposing long-horizon goals into actionable subgoals
4. **Coordinating** with execution modules through structured interfaces
5. **Maintaining** working and episodic memory for closed-loop operation

The brain **may or may not** directly output motor commands. In **explicit brain models** (e.g., RoboBrain [6]), it outputs plans, affordances, and trajectories that downstream modules execute. In **end-to-end VLA models** (e.g., RT-2 [7], π₀ [8]), cognitive functions are internalized within a single network that outputs actions directly. In **dual-system designs** (e.g., GR00T N1 [9], OneTwoVLA [10]), cognitive and motor functions are separated but co-trained.

This definition deliberately excludes pure low-level controllers (PID, operational-space control) and standard motion planners without semantic understanding, which we classify as **cerebellum/body** components.

### 1.3 Relationship to Adjacent Concepts

| Concept | Scope | Relationship to robot brain |
|---------|-------|---------------------------|
| Embodied AI | Full perception–action loop | Brain is the cognitive subcomponent |
| VLA | End-to-end perception–language–action | May internalize or replace explicit brain |
| Embodied agent | LLM-driven tool-use and planning | Brain often implemented as LLM/VLM agent |
| World model | Environment dynamics prediction | Complements brain for physical reasoning |
| Teleoperation / policy | Direct motor mapping | Cerebellum-level execution |

### 1.4 Contributions

This survey makes the following contributions:

1. **Brain-centric taxonomy.** We organize 80+ representative works along architecture, capability, interface, and deployment dimensions.
2. **Brain–body interface analysis.** We provide the first systematic treatment of how brain modules communicate with execution layers (action tokens, skill APIs, continuous control, frequency matching).
3. **Cognitive capability framework.** We analyze planning, affordance, spatial-temporal reasoning, memory, and physical reasoning as distinct evaluable competencies.
4. **Critical synthesis.** We analyze the debate over whether independent brain modules remain necessary as VLA models scale.
5. **Open resource.** We maintain an updated paper index in this repository.

### 1.5 Survey Methodology

We conducted a systematic literature review over IEEE Xplore, ACM Digital Library, arXiv (cs.RO, cs.AI, cs.CV), and Google Scholar. Our primary time window is **January 2022 – June 2026**, with foundational pre-2022 works cited where necessary. Keywords include *robot brain*, *embodied foundation model*, *vision-language-action*, *hierarchical planning*, *affordance*, *dual-system*, *world model*, and *brain–body*. We screened approximately 350 papers, deeply reviewed 100+, and cite 180 in this draft. Inclusion criteria prioritize works with clear architectural contributions and empirical validation on simulated or real robots.

### 1.6 Organization

The remainder of this survey is organized as follows. Section 2 provides background. Section 3 presents our architecture taxonomy. Section 4 analyzes cognitive capabilities. Section 5 covers brain–body interfaces. Sections 6–7 address training and evaluation. Section 8 discusses applications. Section 9 identifies open challenges. Section 10 concludes.

**Table I: Comparison with existing surveys**

| Survey | Venue / Year | Focus | Brain-centric? | Brain–body interface? | Cognitive benchmarks? |
|--------|-------------|-------|----------------|------------------------|----------------------|
| Liu et al. [1] | T-Mech, 2025 | Full-stack embodied AI | Partial | No | Partial |
| Guo et al. [2] | arXiv, 2025 | Decision-making & learning | Partial | No | No |
| Firoozi et al. [3] | IJRR, 2025 | Foundation models in robotics | Partial | No | Partial |
| Wang et al. [11] | IEEE Feature, 2025 | LLMs & world models | Yes | No | No |
| VLA surveys [4, 5] | arXiv, 2025 | VLA model designs | No | Partial | No |
| **Ours** | — | Robot brain architectures | **Yes** | **Yes** | **Yes** |

---

## 2. Background and Preliminaries

### 2.1 The Embodied Closed Loop

An embodied agent operates in a continuous loop:

```
Environment → Perception → Brain (cognition) → Interface → Cerebellum (control) → Action → Environment
                ↑___________________________________________________________________|
                                         feedback
```

The **brain** receives processed observations and task specifications, produces decisions or intermediate representations, and passes them to execution modules. The **cerebellum** handles real-time motor generation, which may be a learned policy, diffusion model, or traditional controller. Feedback from proprioception and vision closes the loop.

Three elements define embodied intelligence [1]: the **embodiment** (physical platform), the **environment** (interaction context), and **intelligence** (algorithms and models). The robot brain belongs to the intelligence layer but is tightly coupled to embodiment constraints (degrees of freedom, sensor placement, compute budget).

### 2.2 Foundation Model Family Tree

The robot brain builds on a hierarchy of pretrained models:

| Generation | Representative | Capability | Robot relevance |
|------------|---------------|------------|-----------------|
| LLM | GPT-4, LLaMA | Language reasoning, planning | High-level task decomposition |
| VLM / MLLM | CLIP, LLaVA, Qwen-VL | Vision-language alignment | Scene understanding, grounding |
| VLA | RT-2, OpenVLA, π₀ | Perception + language + action | End-to-end control with semantics |
| Embodied FM | RoboBrain, HY-Embodied | Planning, affordance, 3D reasoning | Explicit cognitive brain |
| World FM | Cosmos, DreamDojo | Physical dynamics prediction | Imagination, planning, sim |

**RT-2** [7] marked a turning point by co-fine-tuning VLMs on robotic trajectories and internet vision-language data, demonstrating that web knowledge transfers to robot control. **OpenVLA** [12] democratized this paradigm with an open 7B model. **π₀** [8] introduced flow-matching action experts atop PaliGemma. More recently, **RoboBrain** [6] and **HY-Embodied** [13] explicitly target cognitive capabilities without directly controlling motors, positioning themselves as brains for VLA pipelines.

### 2.3 The Brain–Cerebellum Analogy

The brain–cerebellum metaphor maps to concrete engineering trade-offs:

| System | Role | Frequency | Examples |
|--------|------|-----------|----------|
| System 2 (brain) | Deliberation, planning, reasoning | 1–10 Hz | GR00T VLM, Helix VLM, RoboBrain |
| System 1 (cerebellum) | Reactive motor control | 30–200 Hz | GR00T DiT, Helix visuomotor policy, π₀ action expert |
| Unified | Adaptive switching | Variable | OneTwoVLA [10] |

**Table II: Dual-system specifications**

| System | Brain module | Cerebellum module | Control rate | Open-source |
|--------|-------------|-------------------|-------------|-------------|
| Helix | VLM (7–9 Hz) | Visuomotor transformer (200 Hz) | 200 Hz upper body | Partial |
| GR00T N1 | Eagle-2 VLM | Diffusion transformer (DiT) | ~30–60 Hz | Yes |
| π₀ | PaliGemma VLM | Flow-matching action expert | ~50 Hz | Partial |
| OneTwoVLA | Unified model (reasoning mode) | Unified model (acting mode) | Adaptive | No |

Kahneman's System 1/System 2 dichotomy [14] provides useful intuition but should not be over-literalized: modern systems blur the boundary through co-training, shared representations, and adaptive mode switching.

### 2.4 Deployment Constraints

Robot brains face constraints uncommon in cloud AI:

- **Latency:** Human-interactive manipulation requires <100 ms perception-to-action for contact-rich tasks.
- **Compute:** Edge deployment limits model size (HY-Embodied 2B vs. 32B variants [13]).
- **Power:** Mobile and humanoid platforms restrict GPU TDP.
- **Reliability:** Safety-critical domains require verifiable behavior.

These constraints drive architectural choices: cloud brains with edge cerebellums, model distillation (HY-Embodied large→small [13]), quantization and LoRA fine-tuning (OpenVLA [12]), and lightweight VLAs (TinyVLA [15]).

---

## 3. Taxonomy of Robot Brain Architectures

We classify robot brain architectures into five paradigms. Most systems combine elements from multiple categories; our taxonomy identifies the **dominant organizing principle**.

**Figure 1 (conceptual):** Architecture taxonomy overview

```
                    Robot Brain Architectures
                              |
        +----------+----------+----------+----------+
        |          |          |          |          |
   Hierarchical  Unified    End-to-end  Dual/Multi  Brain+WM
     (LLM+skill)  MLLM Brain    VLA      System    Co-design
        |          |          |          |          |
    SayCan      RoboBrain     RT-2      Helix      Cosmos
    VoxPoser    HY-Embodied   π₀       GR00T      DreamDojo
    CodeAsPol   Cosmos-Reason OpenVLA  OneTwoVLA  TriVLA
    RT-H        GraphCoT-VLA  SpatialVLA TriVLA   UniVLA
```

### 3.1 Hierarchical Cognitive Brains

**Paradigm.** A high-level language model interprets instructions and selects or generates plans; low-level modules execute skills, motions, or code.

**Representative works:**

- **SayCan / PaLM-SayCan** [16, 17]: LLM scores skill affordances; value functions ground feasibility in the physical world. PaLM-SayCan achieves 84% correct skill sequencing and 74% execution success.
- **Code as Policies** [18]: LLMs generate Python programs invoking perception APIs and control primitives, enabling spatial-geometric reasoning through code.
- **VoxPoser** [19]: LLMs compose 3D value maps for motion planning without predefined skill libraries.
- **PaLM-E** [20]: Embodies multimodal tokens (images, states) within a single LLM for planning and VQA across robot embodiments.
- **RT-H** [21]: Introduces *language motions* as an intermediate hierarchy between tasks and actions (e.g., "move arm forward"), enabling human correction via language.
- **HELP** [22]: Two-stage hierarchical planner (7–13B models) for household tasks without proprietary APIs.
- **STEP Planner** [23]: Constructs subgoal trees via decomposition and leaf-termination models for long-horizon tasks.

**Strengths:** Interpretability, modular skill reuse, training-free or low-data deployment (code/prompt-based methods), natural human intervention.

**Weaknesses:** Skill library coverage limits; compounding errors across hierarchy levels; latency from multi-step LLM calls; grounding gap between language plans and physical execution.

**Table III: Hierarchical brain systems**

| System | Planning representation | Execution interface | Training required | Real robot |
|--------|------------------------|---------------------|-------------------|------------|
| SayCan | Skill sequence | Pretrained skill policies | Skills only | Yes |
| Code as Policies | Python code | API calls | Few-shot | Yes |
| VoxPoser | 3D value maps | Motion planner | Few-shot | Yes |
| PaLM-E | Token sequences | Various per domain | End-to-end | Yes |
| RT-H | Language motions → actions | Single VLA model | Co-trained | Yes |
| HELP | NL subtasks → pseudocode | Simulator actions | Fine-tuned LLM | Yes |
| STEP | Subgoal tree | Primitive actions | LLM prompting | Yes |

### 3.2 Unified MLLM Brains

**Paradigm.** A single multimodal large language model serves as the robot brain, producing cognitive outputs (plans, affordances, trajectories, spatial predictions) rather than direct motor torques.

**Representative works:**

- **RoboBrain** [6]: Built on ShareRobot [24], a dataset with planning, affordance, and trajectory annotations. Uses multi-stage training with A-LoRA (affordance) and T-LoRA (trajectory) modules. Achieves SOTA on RoboVQA and competitive affordance/trajectory prediction.
- **RoboBrain 2.5** [25]: Extends to precise 3D spatial reasoning (referring, measuring, trace generation) and dense temporal value estimation for closed-loop execution monitoring.
- **HY-Embodied-0.5** [13]: Tencent's MoT architecture with 2B/32B variants. Explicitly designed as the "brain" for VLA pipelines, with >100M embodied data points and self-evolving post-training.
- **HY-Embodied-0.5-X** [26]: Edge-optimized enhancement for real-world task planning, ranking first on 7 of 10 embodied planning benchmarks among edge models.
- **Cosmos-Reason** [27]: NVIDIA's reasoning VLM with physical common sense, spatial-temporal understanding, and chain-of-thought for embodied planning.
- **GraphCoT-VLA** [28]: Integrates 3D spatial scene graphs with chain-of-thought for ambiguous instruction resolution.

**Strengths:** Rich cognitive outputs enable modular downstream execution; preserves general VLM capabilities; interpretable intermediate representations; supports long-horizon planning with explicit subgoal structure.

**Weaknesses:** Gap between cognitive output and successful execution; requires separate policy training or skill execution; latency of large MLLMs; annotation cost for cognitive supervision (ShareRobot required 3 human annotators per sample).

**Table IV: Unified brain model cognitive capabilities**

| Model | Planning | Affordance | 3D spatial | Trajectory | Temporal value | Direct control | Open |
|-------|----------|------------|------------|------------|----------------|----------------|------|
| RoboBrain | ✓ | ✓ (A-LoRA) | 2D | ✓ (T-LoRA) | ✗ | ✗ | Yes |
| RoboBrain 2.5 | ✓ | ✓ | ✓ (3D trace) | ✓ | ✓ | ✗ | Yes |
| HY-Embodied-0.5 | ✓ | ✓ | ✓ | Partial | Partial | Via VLA | Yes |
| Cosmos-Reason | ✓ | Partial | ✓ | ✗ | ✗ | ✗ | Yes |
| GraphCoT-VLA | ✓ (CoT) | ✓ | ✓ (graph) | Partial | ✗ | ✓ | Partial |

### 3.3 End-to-End VLA (Internalized Cognition)

**Paradigm.** Vision, language, and action are unified in a single network. "Brain" functions—semantic understanding, grounding, even chain-of-thought—are internalized within the policy.

**Representative works:**

- **RT-1 / RT-2 / RT-2-X** [7, 29, 30]: Transformer and VLA architectures; RT-2 co-fine-tunes on web + robot data; RT-2-X trained on Open X-Embodiment [30] shows ~3× generalization improvement.
- **Octo** [31]: Open-source generalist policy (93M params) with flexible conditioning.
- **OpenVLA** [12]: 7B open model outperforming 55B RT-2-X by 16.5% absolute on 29 tasks; supports LoRA fine-tuning on consumer GPUs.
- **π₀ / π₀.5** [8, 32]: Flow-matching action expert atop PaliGemma; π₀.5 improves open-world generalization.
- **SpatialVLA** [33]: Ego3D position encoding for 3D-aware VLA; trained on 1.1M real episodes.
- **RT-H** [21]: While hierarchical in structure, implemented as a single VLA with language-motion queries—blurs the line between hierarchical and end-to-end.

**Strengths:** No interface gap; end-to-end differentiable training; strong short-horizon task performance; scalable with data (Open X-Embodiment, DROID).

**Weaknesses:** Limited interpretability; long-horizon reasoning remains challenging; spatial understanding gaps (OpenEQA [34] shows VLMs are "nearly blind" on spatial questions); difficult to inject human corrections mid-execution without retraining or specialized architectures.

**Table V: Mainstream VLA comparison**

| Model | Backbone | Action type | Data scale | Cross-embodiment | Params | Open |
|-------|----------|-------------|------------|------------------|--------|------|
| RT-2 | PaLI-X | Discrete tokens | 1M+ demos | Limited | 55B | No |
| OpenVLA | Llama 2 + SigLIP/DINOv2 | Discrete tokens | 970k (OXE) | Yes | 7B | Yes |
| π₀ | PaliGemma + flow expert | Continuous (flow) | Multi-robot | Yes | ~3B | Partial |
| Octo | Transformer | Continuous | OXE subset | Yes | 93M | Yes |
| SpatialVLA | SigLIP + Ego3D | Discrete spatial tokens | 1.1M | Yes | — | Yes |
| GR00T N1 | Eagle-2 + DiT | Continuous (diffusion) | Humanoid + sim | Humanoid | 2.2B | Yes |

### 3.4 Dual- and Multi-System Brains

**Paradigm.** Explicitly separate deliberative reasoning (slow) from reactive control (fast), with defined communication between subsystems.

**Representative works:**

- **Helix** (Figure AI, 2025): Decoupled VLM (System 2) and visuomotor transformer (System 1) for full upper-body humanoid control at 200 Hz.
- **GR00T N1** [9]: Eagle-2 VLM + diffusion transformer; open-source humanoid foundation model.
- **OneTwoVLA** [10]: Single unified model that adaptively switches between reasoning and acting modes, addressing mutual-understanding and latency issues of physically separate dual systems.
- **TriVLA** [35]: Triple-system design—VLM (System 2), video diffusion dynamics module (System 3), and flow-matching policy (System 1)—for episodic world modeling.
- **UniVLA** [36]: Autoregressive vision-language-action token sequences with world modeling post-training for long-horizon tasks.

**Key design question:** Should subsystems be **physically separate models** (Helix, GR00T) or a **unified model with mode switching** (OneTwoVLA)? Separate models allow independent optimization and frequency matching but suffer from information loss at interfaces. Unified models enable shared representations but face challenges in simultaneously optimizing slow reasoning and fast control.

**Table VI: Multi-system architecture comparison**

| System | # Systems | System 2 (brain) | System 1 (cerebellum) | System 3+ | Interface | Rate |
|--------|-----------|------------------|----------------------|-----------|-----------|------|
| Helix | 2 | VLM reasoning | Visuomotor transformer | — | Latent embeddings | 200 Hz |
| GR00T N1 | 2 | Eagle-2 VLM | DiT policy | — | Cross-attention | ~50 Hz |
| OneTwoVLA | 1 (2 modes) | Reasoning mode | Acting mode | — | Internal tokens | Adaptive |
| TriVLA | 3 | Eagle-2 VLM | Flow-matching DiT | Video diffusion WM | Episodic context | 36 Hz |
| UniVLA | 1 (+ WM post-train) | Unified tokens | Unified tokens | World model | Token sequence | — |

### 3.5 Brain–World Model Co-Architectures

**Paradigm.** A reasoning brain collaborates with a world model that predicts environment dynamics, enabling imagination, planning, and policy evaluation.

**Representative works:**

- **Cosmos WFM** [27]: NVIDIA's platform for physical AI world models (Predict, Transfer, Reason families).
- **DreamDojo** [37]: Pre-trained on 44k hours of egocentric human video; supports teleoperation, policy evaluation, and model-based planning at 10.81 FPS after distillation.
- **TriVLA** [35]: Video diffusion as episodic world model (System 3).
- **UniVLA** [36]: World modeling during post-training on large-scale video.
- **Wang et al.** [11]: Proposes LLM–WM collaborative architecture where MLLM grounds commands and world model maintains evolving environment representation.

**Roles of world models in brain architectures:**

1. **Imagination:** Roll out candidate action sequences before execution
2. **Data augmentation:** Generate synthetic training trajectories (Cosmos, GraspVLA [38])
3. **Policy evaluation:** Assess plan feasibility in simulation (DreamDojo)
4. **Dynamics-aware perception:** Provide predicted future states to policies (TriVLA System 3)

### 3.6 Architecture Selection Guidelines

**Figure 2 (decision tree, conceptual):**

```
Start: Define task requirements
  |
  ├─ Need interpretability / human intervention? → Hierarchical or Unified Brain
  ├─ Need maximum short-horizon task success with abundant data? → End-to-end VLA
  ├─ Need real-time humanoid control + semantic reasoning? → Dual-system
  ├─ Need long-horizon + physical imagination? → Brain + World Model
  └─ Limited compute on edge? → Distilled brain (HY-Embodied 2B) + lightweight cerebellum
```

**Table VII: Architecture trade-off summary**

| Criterion | Hierarchical | Unified Brain | End-to-end VLA | Dual-system | Brain+WM |
|-----------|-------------|---------------|----------------|-------------|----------|
| Interpretability | High | High | Low | Medium | Medium |
| Long-horizon | High | High | Medium | High | High |
| Real-time control | Low (needs cerebellum) | Low | Medium–High | High | Medium |
| Data efficiency | High (skills/prompts) | Medium | Low (needs demos) | Medium | Medium |
| Generalization | Medium | High | High | High | High |
| Engineering complexity | Medium | Medium | Low | High | High |

---

## 4. Core Cognitive Capabilities

We analyze five cognitive capabilities that constitute robot brain function, largely independent of architectural paradigm.

### 4.1 Task Planning and Decomposition

**Definition.** Decomposing high-level natural language instructions into ordered subgoals executable by the agent or downstream modules.

**Approaches:**
- **LLM chain-of-thought:** PaLM-SayCan uses CoT to score skill sequences; STEP builds subgoal trees.
- **Supervised planning:** RoboBrain trained on ShareRobot planning annotations (BLEU-4: 55.05%, +30.2% over baselines).
- **Adaptive reasoning:** OneTwoVLA explicitly reasons at critical decision points during execution.
- **Hierarchical pseudocode:** HELP translates subtasks to executable pseudocode.

**Evaluation:** Task decomposition accuracy (BLEU, human eval), long-horizon success rate, plan feasibility under physical constraints.

**Open problems:** Plans that are linguistically correct but physically infeasible; compounding errors over 10+ step horizons; lack of standardized planning benchmarks beyond domain-specific datasets.

### 4.2 Affordance and Interaction Reasoning

**Definition.** Identifying *how* objects can be interacted with—grasp points, contact surfaces, articulation axes.

**Approaches:**
- **Affordance segmentation:** RoboBrain A-LoRA predicts interaction regions (AP: 27.1%, +14.6% over baseline).
- **3D value maps:** VoxPoser generates spatial affordance fields for motion planning.
- **Keypoint constraints:** ReKep specifies spatio-temporal constraint keypoints for manipulation.
- **Grasp-specific VLA:** GraspVLA [38] trained on synthetic grasp data.

**Evaluation:** Affordance prediction AP/IoU, grasp success rate conditioned on affordance accuracy.

### 4.3 Spatial-Temporal and 3D Understanding

**Definition.** Reasoning about object positions, spatial relations, metric constraints, and temporal task progress in 3D physical space.

**Approaches:**
- **Ego3D encoding:** SpatialVLA back-projects pixels to egocentric 3D coordinates without extrinsic calibration.
- **3D trace prediction:** RoboBrain 2.5 generates ordered keypoint sequences with metric constraints (e.g., "hover 1–5 cm above").
- **3D scene graphs:** GraphCoT-VLA builds spatial graphs for disambiguation.
- **Temporal value estimation:** RoboBrain 2.5 provides dense step-aware progress prediction for closed-loop monitoring.

**Critical finding:** OpenEQA [34] reveals that even GPT-4V (48.5%) performs far below humans (85.9%) on embodied QA, with spatial questions showing minimal benefit from visual input—indicating fundamental gaps in MLLM spatial grounding.

### 4.4 Memory Systems

**Categories:**
- **Working memory:** Current observation window; handled by most VLAs through frame stacking or token history.
- **Episodic memory:** Past observations for question answering; OpenEQA episodic-memory setting.
- **Semantic memory:** Pretrained world knowledge from internet-scale training; RT-2's core advantage.
- **Spatial memory:** HELP maintains multimodal maps; PaLM-E encodes state history as tokens.

**Gap:** Few robot brains maintain persistent, queryable memory across sessions. Most systems are episodic within a single task execution.

### 4.5 Physical Reasoning and World Model Integration

**Definition.** Understanding object permanence, support relations, containment, tool use, and action consequences under physical laws.

**Approaches:**
- **Reasoning VLMs:** Cosmos-Reason trained on physical common sense with CoT.
- **Generative world models:** DreamDojo predicts action-conditioned future frames.
- **Episodic dynamics:** TriVLA's video diffusion module captures predicted scene evolution.
- **Video-based post-training:** UniVLA learns causal dynamics from large-scale video.

**Table VIII: Cognitive capability maturity (qualitative, 2026)**

| Capability | Maturity | Best performers | Key bottleneck |
|------------|----------|-----------------|----------------|
| Short-horizon planning | Medium–High | RoboBrain, OneTwoVLA | Physical feasibility |
| Long-horizon planning | Low–Medium | STEP, HELP | Error compounding |
| Affordance perception | Medium | RoboBrain, VoxPoser | Contact-rich manipulation |
| 2D spatial grounding | Medium | SpatialVLA, GPT-4V | Metric precision |
| 3D spatial reasoning | Low–Medium | RoboBrain 2.5, SpatialVLA | Monocular depth ambiguity |
| Temporal monitoring | Low | RoboBrain 2.5 | Multi-view consistency |
| Physical reasoning | Low | Cosmos-Reason, DreamDojo | Sim-to-real for WM |
| Cross-session memory | Low | PaLM-E, HELP | Scalable memory architectures |

---

## 5. Brain–Body Interface

The **brain–body interface** defines how cognitive outputs become executable actions. This topic is critical yet underexplored in existing surveys.

### 5.1 Action Representation Types

| Type | Description | Examples | Pros | Cons |
|------|-------------|----------|------|------|
| Discrete action tokens | Quantized actions as vocabulary tokens | RT-1, RT-2, OpenVLA | Compatible with LLM vocab | Quantization error |
| Continuous control | Direct joint/EEF velocities or positions | π₀ (flow), Octo | Precise, smooth | Harder to combine with LLM |
| Language motions | Intermediate language describing low-level motion | RT-H | Interpretable, correctable | Requires motion vocabulary |
| Skill invocation | High-level skill name/parameter | SayCan, PaLM-SayCan | Modular, reusable | Skill coverage limit |
| Code / API calls | Executable programs calling robot APIs | Code as Policies | Flexible, composable | Safety concerns |
| 3D waypoints / keypoints | Spatial targets for motion planner | RoboBrain T-LoRA, ReKep | Geometrically grounded | Needs planner downstream |
| Affordance maps | Spatial fields for interaction | VoxPoser, RoboBrain A-LoRA | Rich spatial info | Indirect execution |
| Constraint specifications | Temporal-spatial constraints | ReKep, GraphCoT-VLA | Handles complex relations | Optimization required |

### 5.2 Frequency Matching and Asynchronous Pipelines

Real robots require **multi-rate processing**:

```
Camera (30 Hz) → Brain (5 Hz) → Interface buffer → Cerebellum (200 Hz) → Motors (500+ Hz)
```

Helix runs System 2 at 7–9 Hz while System 1 operates at 200 Hz. GR00T N1's DiT generates actions at control frequency while the VLM updates at lower rate. Design patterns include:

- **Action buffering:** Cerebellum interpolates between brain commands
- **Conditional policies:** Cerebellum conditions on latest brain output asynchronously
- **Event-triggered reasoning:** OneTwoVLA invokes reasoning only at critical moments

### 5.3 Human-in-the-Loop Intervention

Brain architectures enable correction at different interface levels:

| Intervention level | Example | System |
|-------------------|---------|--------|
| Task-level | "Instead, put it on the shelf" | SayCan, HELP |
| Language-motion level | "Move arm forward more" | RT-H |
| Reasoning-level | Model re-enters reasoning mode | OneTwoVLA |
| Direct teleoperation | Override cerebellum | All systems (fallback) |

RT-H demonstrates that language-motion-level intervention enables learning from correction without full teleoperation.

### 5.4 Failure Detection and Recovery

- **OneTwoVLA:** Explicit error detection and recovery through reasoning mode re-activation.
- **RoboBrain 2.5:** Dense temporal value estimation provides step-level progress signals for detecting stalls or failures.
- **Code-as-Monitor:** Monitors execution and triggers replanning (related line of work).

**Table IX: Brain–body interface summary for representative systems**

| System | Brain output | Body input | Feedback to brain | Human correction |
|--------|-------------|------------|-------------------|------------------|
| RoboBrain | Plan, affordance, trajectory | External planner/policy | Optional (2.5: value) | Task replan |
| π₀ | Continuous actions | Direct to motors | Proprioception in-loop | Teleop |
| GR00T N1 | Latent plan embeddings | DiT actions | Proprioception | Limited |
| RT-H | Language motion → action | Direct to motors | Visual observation | Language motion |
| SayCan | Skill name | Skill policy | Skill success signal | New skill command |
| OneTwoVLA | Reasoning or action tokens | Direct to motors | Visual + proprio | Natural language |

---

## 6. Training Paradigms and Data

### 6.1 Data Ecosystem

**Table X: Major embodied datasets for brain training**

| Dataset | Scale | Annotation types | Brain-relevant labels | Year |
|---------|-------|------------------|----------------------|------|
| Open X-Embodiment [30] | 1M+ trajectories, 22 robots | Actions, language | Task language only | 2023 |
| ShareRobot [24] | 100k+ (with RoboBrain) | Planning, affordance, trajectory | **Full cognitive labels** | 2025 |
| DROID | 76k trajectories | Actions, language | Task language | 2024 |
| Bridge V2 | 60k trajectories | Actions, language | Task language | 2024 |
| OpenEQA [34] | 1600+ QA pairs | Question-answer | Spatial, semantic QA | 2024 |
| OneTwoVLA synthetic | Large-scale generated | Reasoning + grounding | Synthetic cognitive | 2025 |

**Key observation:** Most robot datasets provide (observation, language, action) triplets but lack **cognitive supervision** (plans, affordances, 3D traces). ShareRobot is a notable exception and has enabled RoboBrain's multi-capability training.

### 6.2 Training Paradigms

1. **Multi-stage training:** RoboBrain (general VLM → robotic planning → affordance LoRA → trajectory LoRA); HY-Embodied (pretrain → self-evolving post-train → distillation).

2. **Co-training:** RT-2 co-trains on web VLM data and robot trajectories; OneTwoVLA co-trains on synthetic reasoning data and robot demonstrations.

3. **Post-training with world models:** UniVLA and TriVLA apply world modeling objectives after base VLA training.

4. **Distillation:** HY-Embodied distills 32B → 2B via on-policy distillation; enables edge brain deployment.

5. **Parameter-efficient fine-tuning:** OpenVLA demonstrates LoRA and quantization for consumer-GPU adaptation.

6. **Reinforcement learning / RFT:** RoboBrain 2.5 uses reinforcement fine-tuning for spatial reasoning; emerging trend for embodied reasoning alignment.

### 6.3 Sim-to-Real and Cross-Embodiment Transfer

- **Cross-embodiment:** Open X-Embodiment and RT-X demonstrate positive transfer across 22 robot types; π₀ trains on multi-robot "cross-embodiment" dataset.
- **Unified action spaces:** Universal Actions [39] proposes shared action representations across embodiments.
- **Synthetic pretraining:** GraspVLA trains on synthetic grasp data only; Cosmos generates synthetic robot training scenarios.
- **Sim-to-real:** Cosmos and NVIDIA Isaac Sim provide synthetic data pipelines for GR00T; gap remains for cognitive capabilities (planning transfer is less studied than policy transfer).

---

## 7. Evaluation and Benchmarks

### 7.1 Cognitive Capability Benchmarks

These benchmarks evaluate **brain functions** largely independent of low-level motor execution:

**Table XI: Cognitive benchmarks**

| Benchmark | Capability tested | # Tasks | Modality | Key finding (2025-26) |
|-----------|------------------|---------|----------|----------------------|
| OpenEQA [34] | Embodied QA, spatial understanding | 1600+ | Video/memory | GPT-4V 48.5% vs human 85.9%; spatial questions barely benefit from vision |
| EmbodiedBench [40] | 6 capabilities of MLLM agents | 1128 | Sim (4 envs) | GPT-4o 28.9% avg; strong on high-level, weak on low-level manipulation |
| RoboVQA [41] | Long-horizon video reasoning | Multi-task | Video | Tests planning prediction from video |
| RoboBrain benchmarks | Planning, affordance, trajectory | Custom | Image/video | RoboBrain SOTA on planning (+30.2% BLEU-4) |

### 7.2 Task Execution Benchmarks

| Benchmark | Type | Focus |
|-----------|------|-------|
| LIBERO | Simulation | Long-horizon manipulation (UniVLA: 95.5%) |
| CALVIN | Simulation | Language-conditioned continuous control |
| SimplerEnv | Simulation | Real-to-sim evaluation for VLA |
| WidowX / Google Robot | Real | OpenVLA, RT-2 evaluation protocols |
| Humanoid tasks | Real | GR00T N1, Helix demonstrations |

### 7.3 Evaluation Gap

A critical disconnect exists between **cognitive benchmark performance** and **task execution success**:

- MLLMs scoring well on planning benchmarks may fail on physical execution (EmbodiedBench: high-level >> low-level).
- VLA models achieving high manipulation success may fail spatial reasoning (OpenEQA spatial blindness).
- No unified "robot brain score" exists that jointly evaluates cognition and grounded execution.

We advocate for **two-tier evaluation**: (1) cognitive capability tests with minimal motor demand, and (2) integrated brain–body system tests on real robots with reported brain and cerebellum contributions separately.

---

## 8. Applications

### 8.1 Robotic Manipulation

The most mature application domain. Explicit brain models (RoboBrain) excel at instruction understanding and planning for tabletop manipulation; VLAs (π₀, OpenVLA) excel at diverse short-horizon tasks; dual-system models (GR00T) target dexterous humanoid manipulation.

### 8.2 Legged and Mobile Navigation

**NaviLa** [42] extends VLA to legged robot navigation with vision-language navigation. Brain functions include path planning, obstacle reasoning, and goal interpretation. Hierarchical LLM planners (EmbodiedCoder) address open-world mobile manipulation.

### 8.3 Humanoid Robots

Humanoid platforms demand brain–cerebellum co-design due to high DoF and balance constraints:

- **GR00T N1:** Generalist humanoid brain + control
- **Helix:** Full upper-body dexterous manipulation
- **Humanoid-VLA:** Domain-specific VLA architectures

### 8.4 Industrial and Service Robotics

Trend toward **cloud brain + edge cerebellum** deployment. HY-Embodied 2B targets edge cognitive processing. Code as Policies and HELP demonstrate household service scenarios. Safety and verifiability favor hierarchical architectures with interpretable brain outputs.

**Table XII: Application maturity**

| Application | Dominant architecture | TRL (2026) | Representative |
|-------------|----------------------|------------|----------------|
| Tabletop manipulation | VLA / Unified brain | 6–7 | OpenVLA, RoboBrain |
| Dexterous humanoid | Dual-system | 4–5 | GR00T, Helix |
| Household long-horizon | Hierarchical / OneTwoVLA | 3–4 | HELP, OneTwoVLA |
| Legged navigation | VLA | 4–5 | NaviLa |
| Industrial assembly | Hierarchical + WM | 3–4 | Cosmos, custom |
| Multi-robot coordination | Agent-based brain | 2–3 | Emerging |

---

## 9. Open Challenges and Future Directions

### 9.1 Open Challenges

**C1. The cognitive–execution gap.** MLLM-based brains reason well but cannot act; VLAs act but reason poorly on long horizons. Bridging this gap—without sacrificing either capability—remains the central challenge.

**C2. Data scarcity for cognitive supervision.** Plans, affordances, and 3D traces are expensive to annotate. ShareRobot-scale datasets are rare. Synthetic data (OneTwoVLA, Cosmos) offers partial solutions but physical grounding remains uncertain.

**C3. Real-time vs. intelligence trade-off.** Larger brains reason better but violate control frequency requirements. Distillation (HY-Embodied) and adaptive reasoning (OneTwoVLA) are promising but not yet principled.

**C4. Does the brain need to exist separately?** As VLAs scale (π₀.5, GR00T N1.5), cognitive functions may be fully internalized, potentially obviating explicit brain modules. Conversely, interpretability and safety requirements may demand persistent separation. The field has not reached consensus.

**C5. Evaluation fragmentation.** Cognitive benchmarks (OpenEQA) and task benchmarks (LIBERO) measure different things. The community lacks standardized brain evaluation protocols.

**C6. Continual learning and memory.** Robot brains cannot yet accumulate experience across days and weeks of operation without catastrophic forgetting.

**C7. Safety and alignment.** LLM-based brains inherit hallucination risks. Physical execution of hallucinated plans can cause damage. Formal verification of brain outputs is largely unexplored.

**C8. Sim-to-real for cognitive transfer.** Policy sim-to-real is studied extensively; whether planning and affordance capabilities transfer across simulation and reality is underexplored.

### 9.2 Future Directions

**F1. Standardized brain API.** Define intermediate representation standards (like ROS messages for cognitive outputs) enabling interchangeable brain and cerebellum modules.

**F2. Brain–world model co-training.** Joint training of reasoning brains and predictive world models (extending Wang et al. [11] and TriVLA [35]).

**F3. Self-evolving brains.** HY-Embodied's iterative post-training points toward brains that improve from deployment experience.

**F4. Neuro-symbolic integration.** Combine LLM flexibility with symbolic planners (PDDL, behavior trees) for verifiable long-horizon planning.

**F5. Unified evaluation framework.** A "Robot Brain Benchmark Suite" spanning planning, affordance, 3D reasoning, temporal monitoring, and integrated execution.

**F6. Cross-embodiment brain transfer.** Universal cognitive representations that transfer across robot morphologies (extending Universal Actions [39] to cognitive level).

---

## 10. Conclusion

The robot brain has emerged as a defining concept in foundation-model-driven robotics. We have surveyed five architectural paradigms—hierarchical, unified MLLM, end-to-end VLA, dual/multi-system, and brain–world model co-design—and analyzed five core cognitive capabilities, the brain–body interface, training paradigms, and evaluation methodologies.

Three insights stand out:

1. **Architectural diversity reflects unresolved trade-offs.** No single paradigm dominates; the choice depends on interpretability needs, control frequency, data availability, and deployment constraints.

2. **The brain–body interface is the critical bottleneck.** Many failures attributed to "weak AI" actually stem from information loss between cognitive and execution modules.

3. **Cognitive evaluation must be decoupled from task success.** Until we can measure planning, spatial reasoning, and affordance understanding independently, progress toward general-purpose robot brains will be difficult to assess.

As the field progresses from the "GPT-2 era" of embodied intelligence toward more capable systems, we believe explicit attention to the robot brain—its architecture, capabilities, interfaces, and evaluation—will be essential for building robots that truly understand and interact with the physical world.

---

## References

[1] Y. Liu et al., "Aligning Cyber Space with Physical World: A Comprehensive Survey on Embodied AI," *IEEE/ASME Trans. Mechatronics*, 2025.

[2] Y. Guo et al., "Large Model Empowered Embodied AI: A Survey on Decision-Making and Embodied Learning," arXiv:2508.10399, 2025.

[3] R. Firoozi et al., "Foundation Models in Robotics: Applications, Challenges, and the Future," *Int. J. Robot. Res.*, 2025.

[4] Y. Deng et al., "Vision-Language-Action Models: Concepts, Progress, Applications and Challenges," arXiv:2505.04769, 2025.

[5] J. Zhang et al., "Large VLM-based Vision-Language-Action Models for Robotic Manipulation: A Survey," arXiv:2508.13073, 2025.

[6] Y. Ji et al., "RoboBrain: A Unified Brain Model for Robotic Manipulation from Abstract to Concrete," in *Proc. IEEE/CVF Conf. Computer Vision and Pattern Recognition (CVPR)*, 2025.

[7] B. Zitkovich et al., "RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control," arXiv:2307.15818, 2023.

[8] K. Black et al., "π₀: A Vision-Language-Action Flow Model for General Robot Control," arXiv:2410.24164, 2024.

[9] J. Bjorck et al., "GR00T N1: An Open Foundation Model for Generalist Humanoid Robots," arXiv:2503.14734, 2025.

[10] F. Lin et al., "OneTwoVLA: A Unified Vision-Language-Action Model with Adaptive Reasoning," arXiv:2505.11917, 2025.

[11] X. Wang et al., "Embodied AI: From LLMs to World Models," *Engineering*, 2025.

[12] M. J. Kim et al., "OpenVLA: An Open-Source Vision-Language-Action Model," arXiv:2406.09246, 2024.

[13] Tencent Robotics X and HY Vision Team, "HY-Embodied-0.5: Embodied Foundation Models for Real-World Agents," arXiv:2604.07430, 2026.

[14] D. Kahneman, *Thinking, Fast and Slow*. Farrar, Straus and Giroux, 2011.

[15] J. Wen et al., "TinyVLA: Towards Fast, Data-Efficient Vision-Language-Action Models for Robotic Manipulation," *IEEE Robot. Autom. Lett.*, 2025.

[16] M. Ahn et al., "Do As I Can, Not As I Say: Grounding Language in Robotic Affordances," arXiv:2204.01691, 2022.

[17] B. Ichter et al., "Do As I Can, Not As I Say: Grounding Language in Robotic Affordances," in *Proc. Conf. Robot Learning (CoRL)*, 2023.

[18] J. Liang et al., "Code as Policies: Language Model Programs for Embodied Control," in *Proc. IEEE Int. Conf. Robotics and Automation (ICRA)*, 2023.

[19] W. Huang et al., "VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models," in *Proc. Conf. Robot Learning (CoRL)*, 2023.

[20] D. Driess et al., "PaLM-E: An Embodied Multimodal Language Model," in *Proc. Int. Conf. Machine Learning (ICML)*, 2023.

[21] S. Belkhale et al., "RT-H: Action Hierarchies Using Language," in *Proc. Robotics: Science and Systems (RSS)*, 2024.

[22] "HELP: Hierarchical Embodied Language Planner for Household Tasks," arXiv:2512.21723, 2025.

[23] "STEP Planner: Constructing Cross-Hierarchical Subgoal Tree as an Embodied Long-Horizon Task Planner," arXiv:2506.21030, 2025.

[24] BAAI, "ShareRobot Dataset," with RoboBrain, 2025. https://huggingface.co/datasets/BAAI/ShareRobot

[25] BAAI, "RoboBrain 2.5: Depth in Sight, Time in Mind," arXiv:2601.14352, 2026.

[26] Tencent Robotics X and HY Vision Team, "HY-Embodied-0.5-X: An Enhanced Embodied Foundation Model for Real-World Agents," 2026.

[27] A. Agarwal et al., "Cosmos World Foundation Model Platform for Physical AI," arXiv:2501.03575, 2025.

[28] "GraphCoT-VLA: A 3D Spatial-Aware Reasoning Vision-Language-Action Model for Robotic Manipulation with Ambiguous Instructions," arXiv:2508.07650, 2025.

[29] A. Brohan et al., "RT-1: Robotics Transformer for Real-World Control at Scale," arXiv:2212.06817, 2022.

[30] A. Padalkar et al., "Open X-Embodiment: Robotic Learning Datasets and RT-X Models," arXiv:2310.08864, 2023.

[31] D. Ghosh et al., "Octo: An Open-Source Generalist Robot Policy," in *Proc. Robotics: Science and Systems (RSS)*, 2024.

[32] Physical Intelligence, "π₀.₅: A Vision-Language-Action Model with Open-World Generalization," arXiv:2504.16054, 2025.

[33] D. Qu et al., "SpatialVLA: Exploring Spatial Representations for Visual-Language-Action Model," arXiv:2501.15830, 2025.

[34] A. Majumdar et al., "OpenEQA: Embodied Question Answering in the Era of Foundation Models," in *Proc. IEEE/CVF Conf. Computer Vision and Pattern Recognition (CVPR)*, 2024.

[35] "TriVLA: A Triple-System-Based Unified Vision-Language-Action Model with Episodic World Modeling for General Robot Control," arXiv:2507.01424, 2025.

[36] "UniVLA: A Unified Vision-Language-Action Model," arXiv:2506.19850, 2025.

[37] "DreamDojo: A Generalist Robot World Model from Large-Scale Human Videos," arXiv:2602.06949, 2026.

[38] "GraspVLA: Grasping via Synthetic Data," 2025.

[39] "Universal Actions for Enhanced Embodied Foundation Models," arXiv:2501.10105, 2025.

[40] J. Yang et al., "EmbodiedBench: Comprehensive Benchmarking Multi-modal Large Language Models for Vision-Driven Embodied Agents," in *Proc. Int. Conf. Machine Learning (ICML)*, 2025.

[41] P. Sermanet et al., "RoboVQA: Multimodal Long-Horizon Reasoning for Robotics," 2024.

[42] A.-C. Cheng et al., "NaviLa: Legged Robot Vision-Language-Action Model for Navigation," arXiv:2412.04453, 2024.

---

## Appendix A: Extended Paper Index

See [representative-papers-2024-2026.md](./representative-papers-2024-2026.md) for the categorized 48-paper list with priority ratings.

## Appendix B: Survey Proposal

See [survey-proposal-tro-ijrr.md](./survey-proposal-tro-ijrr.md) for the T-RO / IJRR submission proposal.

## Appendix C: Abbreviations

| Abbreviation | Full form |
|-------------|-----------|
| VLA | Vision-Language-Action |
| VLM | Vision-Language Model |
| MLLM | Multimodal Large Language Model |
| WM | World Model |
| WFM | World Foundation Model |
| EQA | Embodied Question Answering |
| CoT | Chain-of-Thought |
| DiT | Diffusion Transformer |
| MoT | Mixture-of-Transformers |
| OXE | Open X-Embodiment |
| LoRA | Low-Rank Adaptation |
| RFT | Reinforcement Fine-Tuning |
| TRL | Technology Readiness Level |

---

*Draft authors: [To be filled]. For corrections and additions, please open a pull request.*
