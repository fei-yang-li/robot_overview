# 2024–2026 机器人大脑代表性工作清单

> 配套文档：[robot-brain-survey-draft.md](./robot-brain-survey-draft.md)  
> 优先级：★★★ 正文必引 | ★★ 重要 | ★ 补充

---

## A. 显式「机器人大脑」统一认知模型

| # | 论文 | 年份 | 核心贡献 | 优先级 |
|---|------|------|----------|--------|
| 1 | RoboBrain (Ji et al., CVPR 2025) | 2025 | 规划+Affordance+轨迹；ShareRobot 数据集 | ★★★ |
| 2 | RoboBrain 2.5 (BAAI, arXiv:2601.14352) | 2026 | 3D 空间推理 + 密集时序价值估计 | ★★★ |
| 3 | HY-Embodied-0.5 (Tencent, arXiv:2604.07430) | 2026 | MoT 架构；VLA pipeline 的「大脑」 | ★★★ |
| 4 | HY-Embodied-0.5-X (Tencent, 2026) | 2026 | 边缘端任务规划增强 | ★★ |
| 5 | Cosmos-Reason1/2 (NVIDIA, 2025) | 2025 | 物理常识 + 时空推理 VLM | ★★★ |
| 6 | PaLM-E (Driess et al., ICML 2023) | 2023 | 传感器模态注入 LLM | ★★ |
| 7 | GraphCoT-VLA (arXiv:2508.07650) | 2025 | 3D 空间图 + CoT | ★★ |
| 8 | Embodied AI: From LLMs to World Models (Wang et al., IEEE Feature 2025) | 2025 | LLM+WM 双支柱架构 | ★★ |

## B. 分层式 LLM/VLM 大脑 + 技能执行

| # | 论文 | 年份 | 核心贡献 | 优先级 |
|---|------|------|----------|--------|
| 9 | SayCan / PaLM-SayCan (Ahn et al., 2022; Ichter et al., CoRL 2023) | 2022–23 | LLM 技能选择 + affordance grounding | ★★ |
| 10 | Code as Policies (Liang et al., ICRA 2023) | 2023 | LLM 生成机器人控制代码 | ★★ |
| 11 | VoxPoser (Huang et al., CoRL 2023) | 2023 | LLM 组合 3D value map | ★★ |
| 12 | ReKep (Huang et al., 2024) | 2024 | 时空约束关键点规划接口 | ★★ |
| 13 | RT-H (Belkhale et al., RSS 2024) | 2024 | 语言动作层次 | ★★★ |
| 14 | HELP (arXiv:2512.21723) | 2025 | 7–13B 两级规划 | ★★ |
| 15 | STEP Planner (arXiv:2506.21030) | 2025 | 子目标树 + 闭环终止 | ★★ |
| 16 | EmbodiedCoder (arXiv:2510.06207) | 2025 | 代码驱动开放世界移动操作 | ★ |
| 17 | Towards Embodied Agentic AI (arXiv:2508.05294) | 2025 | Agent 架构分类综述 | ★★ |

## C. 端到端 VLA / 大脑功能内化

| # | 论文 | 年份 | 核心贡献 | 优先级 |
|---|------|------|----------|--------|
| 18 | RT-2 (Zitkovich et al., 2023) | 2023 | VLA 范式开创 | ★★★ |
| 19 | Open X-Embodiment + RT-X (Padalkar et al., 2023) | 2023 | 跨本体数据与迁移 | ★★★ |
| 20 | Octo (Ghosh et al., RSS 2024) | 2024 | 开源通用策略基线 | ★★ |
| 21 | OpenVLA (Kim et al., arXiv:2406.09246) | 2024 | 7B 开源 VLA | ★★★ |
| 22 | π₀ (Black et al., arXiv:2410.24164) | 2024 | VLM + Flow Matching | ★★★ |
| 23 | π₀.5 (Physical Intelligence, 2025) | 2025 | 开放世界泛化 | ★★★ |
| 24 | SpatialVLA (Qu et al., arXiv:2501.15830) | 2025 | Ego3D 位置编码 | ★★★ |
| 25 | CogACT (2024) | 2024 | 认知动作 token | ★ |
| 26 | DexVLA (2025) | 2025 | 灵巧操作 VLA | ★ |
| 27 | TinyVLA (Wen et al., RA-L 2025) | 2025 | 轻量高效 VLA | ★ |
| 28 | NaviLa (Cheng et al., arXiv:2412.04453) | 2024 | 腿式机器人 VLA 导航 | ★★ |
| 29 | Humanoid-VLA (2025) | 2025 | 人形机器人 VLA | ★ |

## D. 双系统 / 多系统大脑

| # | 论文 | 年份 | 核心贡献 | 优先级 |
|---|------|------|----------|--------|
| 30 | Helix (Figure AI, 2025) | 2025 | 解耦双系统；200Hz 人形控制 | ★★★ |
| 31 | GR00T N1 (Bjorck et al., arXiv:2503.14734) | 2025 | Eagle VLM + DiT | ★★★ |
| 32 | OneTwoVLA (Lin et al., arXiv:2505.11917) | 2025 | 统一模型自适应推理/行动 | ★★★ |
| 33 | TriVLA (arXiv:2507.01424) | 2025 | 三系统 + 情景世界模型 | ★★★ |
| 34 | UniVLA (arXiv:2506.19850) | 2025 | 统一 token + 世界建模 | ★★★ |
| 35 | OpenHelix (2025) | 2025 | VLM-token 桥接策略 | ★ |

## E. 世界模型与物理推理

| # | 论文 | 年份 | 核心贡献 | 优先级 |
|---|------|------|----------|--------|
| 36 | Cosmos WFM Platform (Agarwal et al., arXiv:2501.03575) | 2025 | 物理 AI 世界模型平台 | ★★★ |
| 37 | DreamDojo (arXiv:2602.06949) | 2026 | 4.4 万小时人类视频预训练 WM | ★★★ |
| 38 | World Models for Embodied AI Survey (arXiv:2510.16732) | 2025 | 世界模型综述 | ★★ |
| 39 | GraspVLA (2025) | 2025 | 纯合成数据预训练 | ★ |
| 40 | Universal Actions (arXiv:2501.10105) | 2025 | 跨本体统一动作空间 | ★★ |

## F. 数据、训练与竞品综述

| # | 论文 | 年份 | 核心贡献 | 优先级 |
|---|------|------|----------|--------|
| 41 | ShareRobot Dataset (BAAI, 2025) | 2025 | 规划+affordance+轨迹标注 | ★★★ |
| 42 | DROID / Bridge V2 | 2023–24 | 大规模真机轨迹 | ★★ |
| 43 | Large Model Empowered Embodied AI Survey (Guo et al., 2025) | 2025 | 决策+学习+WM 综述 | ★★ |
| 44 | Aligning Cyber Space with Physical World (Liu et al., T-Mech 2025) | 2025 | 具身 AI 全栈综述 | ★★ |

## G. 认知能力评测基准

| # | 论文 | 年份 | 核心贡献 | 优先级 |
|---|------|------|----------|--------|
| 45 | OpenEQA (Majumdar et al., CVPR 2024) | 2024 | 开放词汇具身问答 | ★★★ |
| 46 | EmbodiedBench (Yang et al., ICML 2025) | 2025 | MLLM 六维能力评测 | ★★★ |
| 47 | RoboVQA (Sermanet et al., 2024) | 2024 | 长视野视频推理 | ★★ |
| 48 | Foundation Models in Robotics (Firoozi et al., IJRR 2025) | 2025 | 基础模型机器人综述 | ★★ |
