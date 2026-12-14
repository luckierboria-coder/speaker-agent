# 架构 — 声学目标驱动流程

## 核心定位
SpeakerAgent 是不绑定模型的工程工具层，不含 AI 模型，不重新实现 COMSOL/ANSYS/FEMM 通用求解器。外部 Codex/Claude 等 Agent 与本地 UI 使用同一组受约束确定性工具。

## 数据流
1. 声学目标及测量环境
2. 可行性、范围/假设检查
3. 低成本小信号机电+辐射模型
4. 目标系统参数可行域/Pareto 拟合
5. 结构拟合及声学 FEM/BEM 交叉核验
6. 以 FEMM 或获批准工具拟合目标 BL/Le 磁路
7. 重算端到端声学响应并比较原目标
8. 测试/校准/报告/获批准修订

这是迭代双向耦合；磁学是约束拟合子模块，不是主优化器。

## 软件拓扑
- Python 3.12+ 包，用于验证、自动化、任务编排状态、数值分析和连接器契约。
- 内部工程量用 SI；外部 I/O 声明单位、坐标轴和声学 dB 参考。
- 求解器适配器声明能力且可替换：解析/0D 机电、2D/3D 压力声学、结构 FEM、磁学 FEMM 等。
- 初始 M0 契约测试不依赖特定付费求解器。
- CLI 为首个控制面，后续可选 MCP 和本地 GUI；不捆绑 LLM。

## 关键声学要求
- 每个空气 SPL 值具有 20 µPa 参考声压、RMS 约定和场/驱动/测量条件；拒绝未声明参考的绝对声压。
- 记录激励（输入电压 RMS、供给电流或功率）、电负载、温度/介质、距离、方向及障板/夹具几何。
- 区分完整电声正向响应与指定速度的声辐射；未显式耦合时指定速度忽略源反馈。
- 线性活塞模型频率/位移适用范围受限，不可承诺高频分割振动或谐波失真精确预测。
- 仿真目标公差和验收条件分别保存为签署记录。

## 来源与控制
保存全部输入、来源/修订、拓扑、求解器配置/版本、网格检查、模型限制、结果状态及比较指标。不得编造结果。高成本或破坏性运行需工程师批准。

## 首个安装求解器的优先级
已验证小信号电声参考模型/受支持声学流程；FEMM 留待后续磁路拟合。工程师现有工具优先。

---

# Architecture — Acoustic Target Drives the Pipeline

## Core position
SpeakerAgent is a model-neutral engineering tool layer. It never includes an AI model, and it does not reimplement COMSOL/ANSYS/FEMM as a general solver. External Codex/Claude/etc. agents and a local UI consume the same constrained deterministic tools.

## Data flow
1. Acoustic goal and its measurement environment
2. Feasibility and scope/assumption checks
3. Low-cost small-signal electromechanical + radiation model
4. Feasible-region / Pareto fitting of target system parameters
5. Structural fitting and acoustic FEM/BEM cross-check
6. Motor fitting to requested BL/Le with FEMM or other approved tools
7. Recompute end-to-end acoustic response and compare to the original goal
8. Test / calibration / report / approved revision

This is an iterative bidirectional coupling. Magnetics is a constraint-fitting submodule, not the primary optimizer.

## Software topology
- Python 3.12+ package for validation, automation, orchestrated job state, numerical analysis and connector contracts.
- Internal engineering quantities use SI; external I/O declares units, axes and acoustic dB references.
- Solver adapters are capability-described and swappable: analytic/0D electromechanical; 2D/3D pressure acoustics; structural FEM; magnetic FEMM, etc.
- Avoid requiring a particular paid solver for initial M0 contract tests.
- A CLI is the first control plane, with optional MCP and local GUI later; no bundled LLM.

## Crucial acoustic requirements
- Every SPL value has reference pressure 20 µPa in air, RMS convention and field/drive/measurement conditions; absolute pressure at unspecified reference is rejected.
- Record excitation (input voltage RMS, supplied current or power), electrical loading, temperature/medium, distance, direction, and baffle/fixture geometry.
- Distinguish full electroacoustic forward response from imposed-velocity acoustic radiation: prescribing velocity ignores source feedback unless coupling explicitly exists.
- Linear piston models have restricted frequency and displacement validity and cannot accurately promise high-frequency breakup or harmonic distortion.
- Keep simulation target tolerances and acceptance criteria as separate signed records.

## Provenance / controls
Store all input data, source/revision, topology, solver settings/version, mesh checks, model limits, result status and comparison metrics. No fabricated results. Protect expensive or destructive runs behind engineer approval.

## First installed solver priority
A validated small-signal electroacoustic reference model / supported acoustics workflow; FEMM reserved for motor fitting later. Engineers' existing tools take precedence.
