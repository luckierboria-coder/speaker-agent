# SpeakerAgent

**Agent 统一管理入口：** [统一项目管理规范](https://github.com/luckierboria-coder/General-Projects/blob/main/PROJECT-MANAGEMENT.md) · [本仓库 AGENTS.md](AGENTS.md)。

> 项目类别：通用工程软件。保持独立仓库及其 CI、包结构和许可状态；见[通用项目索引](https://github.com/luckierboria-coder/General-Projects)。

**面向 Agent、以声学目标驱动的扬声器单元设计工程工具。**

SpeakerAgent 是确定性的、不绑定 AI 服务商的工程工具层。通过声学工程师现有 CAD/CAE/测量软件连接声学、机电建模、结构几何和磁路拟合。不捆绑语言模型、不重新实现 FEM 求解器、不要求从现有 COMSOL/ANSYS/MATLAB/KLIPPEL 工作流迁移。外部 Codex/Claude 等 Agent 可调用经过验证的工具。

## 设计原则：声学目标优先

声学性能目标（FR/SPL/指向性及测试条件）→ 物理/可行性检查 → 小信号电声正向模型与参数拟合 → 振膜/悬挂几何拟合 → 按目标 BL/Le/Re 和冲程拟合磁路 → 声学重新仿真、验证与设计修订。

目标不是结果。拟合等效模型不证明实际单元可制造。单条响应曲线不能唯一确定磁路几何。

## 当前状态：M0 工程准备

**仓库已实现：** 规划规格、基础类型化工程契约、声学目标条件及离散 SPL 目标验证、合成契约单元测试、基准注册表、CI 配置。

**未实现/验证：** 物理声学预测、COMSOL 或其他声学求解器集成、已完成的物理声学基准、FEMM 执行、单元实测校准、机械与磁路设计拟合、外部 Agent 工具传输或 GUI。

## 路线

| 阶段 | 交付物 |
| --- | --- |
| M0 | 声学目标/测量规格、数据模型、验证要求与适配器能力接口 |
| M1 | 小信号声学正向预测、基准验证、可行机电参数搜索 |
| M2 | 振膜/悬挂结构拟合与声学-结构交叉核验 |
| M3 | 磁路拟合至目标 BL/Le/热限制，完整声学闭环重新评估 |
| M4+ | 非线性失真、热行为、生产公差分析及更多单元类型 |

见[路线](docs/ROADMAP.md)和[项目概览](docs/PROJECT_OVERVIEW.md)。

## 文档

- [声学目标优先工程规格](docs/M0_M1_ENGINEERING_SPEC.md)
- [声学目标输入要求](docs/engineering/ACOUSTIC_TARGET_REQUIREMENTS.md)
- [基准验证计划](docs/engineering/ACOUSTIC_BENCHMARK_PLAN.md)
- [材料数据规则](docs/engineering/MATERIAL_DATA_POLICY.md)
- [CAD 与几何接口](docs/engineering/CAD_AND_GEOMETRY_INTERFACE.md)
- [求解器能力](docs/engineering/SOLVER_CAPABILITIES.md)
- [架构](docs/ARCHITECTURE.md)
- [Agent 工具契约](docs/AGENT_TOOL_CONTRACT.md)
- [开发环境](docs/DEVELOPMENT.md)

## 安装 M0 契约测试（Windows PowerShell）

要求 Python 3.12+：

~~~powershell
git clone https://github.com/luckierboria-coder/speaker-agent.git
cd speaker-agent
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
python -m pytest -q
~~~

这些仅为元数据与契约测试；不运行物理求解器或验证扬声器预测。

## 证据状态及许可

官方 COMSOL [Lumped Loudspeaker Driver 参考模型](https://www.comsol.com/model/lumped-loudspeaker-driver-12295) 是拟采用独立基准，并非已经复现的结果。目前未收到量产样品、实测曲线或经认证材料。

原 README 记录：本仓库尚未选择许可证。仓库公开不自动意味着其内容具有开源许可。不得提交客户保密图纸、测量或材料曲线。（此原有许可说明与根 LICENSE 的不一致仍须核对，见 AGENTS.md。）

---

# SpeakerAgent

**Unified agent entry:** [Project management standard](https://github.com/luckierboria-coder/General-Projects/blob/main/PROJECT-MANAGEMENT.md) · [Repository AGENTS.md](AGENTS.md)。

> Project category: general engineering software. This remains an independent repository with its own CI, package structure, and licensing status; see the [general project catalog](https://github.com/luckierboria-coder/General-Projects).

**Agent-ready engineering tools for acoustic-target-driven loudspeaker driver design.**

SpeakerAgent is a deterministic, AI-provider-neutral engineering tool layer. It connects acoustics, electromechanical modeling, structural geometry and motor fitting through existing CAD/CAE/measurement software used by acoustic engineers. It does **not** bundle a language model, implement a new FEM solver, or demand a migration from an established COMSOL/ANSYS/MATLAB/KLIPPEL workflow. External Codex/Claude or other agents may use its validated tools.

## Design principle: acoustic goal first

Acoustic performance target (FR/SPL/directivity and test conditions)
→ physics/feasibility checks
→ small-signal electroacoustic forward model and parameter fitting
→ diaphragm/suspension geometry fitting
→ motor fitting to required BL/Le/Re and stroke
→ acoustic re-simulation, verification, design revision.

A target is not a result. A fitted equivalent model is not proof of an actual manufacturable driver. A single response curve does not uniquely determine motor geometry.

## Current status: M0 engineering preparation

**Implemented in repository:** planning specs; basic typed engineering contracts; acoustic target conditions and sampled SPL target validation; synthetic-contract unit tests; benchmark registry; CI configuration.

**Not implemented/verified:** physical acoustic predictions, COMSOL or other acoustic solver integration, completed physical acoustic benchmark, FEMM execution, driver-measured calibration, mechanical and motor design fitting, external-agent tool transport or GUI.

## Roadmap

| Stage | Deliverable |
| --- | --- |
| M0 | Acoustic target/measurement specification, data model, validation requirements and adapter capability interfaces |
| M1 | Small-signal acoustic forward prediction, benchmark validation and feasible electromechanical parameter search |
| M2 | Diaphragm/suspension structural fitting and acoustic-structure cross-checks |
| M3 | Motor design fitting for required BL/Le/thermal limits, with full acoustic loop re-evaluation |
| M4+ | Nonlinear distortion, thermal behavior, production tolerance analysis and more driver types |

See [roadmap](docs/ROADMAP.md) and [project overview](docs/PROJECT_OVERVIEW.md).

## Documentation

- [Acoustic-target-first engineering spec](docs/M0_M1_ENGINEERING_SPEC.md)
- [Acoustic target input requirements](docs/engineering/ACOUSTIC_TARGET_REQUIREMENTS.md)
- [Benchmark validation plan](docs/engineering/ACOUSTIC_BENCHMARK_PLAN.md)
- [Material data policy](docs/engineering/MATERIAL_DATA_POLICY.md)
- [CAD and geometry interface](docs/engineering/CAD_AND_GEOMETRY_INTERFACE.md)
- [Solver capabilities](docs/engineering/SOLVER_CAPABILITIES.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Agent tool contract](docs/AGENT_TOOL_CONTRACT.md)
- [Development setup](docs/DEVELOPMENT.md)

## Install M0 contract tests (Windows PowerShell)

Requires Python 3.12+:

```powershell
git clone https://github.com/luckierboria-coder/speaker-agent.git
cd speaker-agent
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
python -m pytest -q
```

These are only metadata and contract tests; they do not run a physics solver or verify a speaker prediction.

## Evidence status and licensing

The official COMSOL [Lumped Loudspeaker Driver reference model](https://www.comsol.com/model/lumped-loudspeaker-driver-12295) is an intended independent benchmark, not a result that has already been reproduced. No production sample, measured curve or certified materials have yet been received.

Original README statement: no license has been selected for this repository. The discrepancy with root LICENSE remains to be reconciled; see AGENTS.md. The repository may be public, but its contents are not automatically open-source licensed. Do not commit confidential customer drawings, measurements, or material curves.
