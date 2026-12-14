# SpeakerAgent 路线 — 声学目标优先

状态：修订架构及拟定里程碑；尚未进行物理验证。

## M0.1 — 声学目标工程契约（当前）
- 定义声学性能目标及参考条件：频率、dB SPL、公差带、距离、轴向角度、障板、驱动量（V_rms 或功率）、声介质、测量窗口及来源。
- 定义系统约束：外径、安装几何、可用冲程、预算、功率/热限制及可制造零件族。
- 建立单位与 schema、显式缺失数据状态、机器可读测试、基准来源与模型能力声明。
- 退出条件：目标定义可复现地往返转换，拒绝无效/歧义条件。

## M0.2 — 声学参考与接口（当前）
- 建立非虚构基准注册表：可信解析刚性活塞、小信号等效电路计算，以及有引用的第三方已验证参考模型（如 COMSOL Lumped Loudspeaker Driver）。
- 定义声学、机械、电磁和测量求解器适配器及标准输入/输出，核心不绑定一家供应商。
- 干运行适配器和 CI 仅测试契约，不测试物理精度。
- 退出条件：参考案例及验收协议确定；契约测试无需外部求解器。

## M1.1 — 小信号声学正向模型
- 为指定边界条件实现或连接确定性机电等效电路和声辐射模型。
- 预测阻抗、振膜速度/位移、源假设允许时的轴向 SPL 及相关声负载量。
- 先与解析案例核验，再独立与可信模型或测量比较。
- 退出条件：报告完整测试条件、适用频率/线性范围、数值残差与已知限制。

## M1.2 — 目标拟合/可行域搜索
- 将 Mms、Cms、Rms、BL、Re、Le 参数族（受拓扑及材料约束）拟合至实测/声明声学目标，明确歧义与权衡。
- 返回排序的可行集/Pareto 候选、灵敏度和失败原因；不把抽象拟合参数等同于可制造设计。
- 退出条件：候选可复现地改善声明声学目标，且不违反硬约束。

## M1.3 — 高保真声学集成
- 优先工程师现有 COMSOL 或其他经证实的声学/结构求解器；按几何需要支持二维轴对称或三维 FEM/BEM。
- 按频率需求建模辐射障板、近/远场、腔体及振膜形变。
- 退出条件：至少一个经过独立审核的耦合声学参考案例，记录收敛与交叉核验。

## M2 — 实体机械结构
- 将音盆/振膜/悬挂几何和材料拟合至机电目标域。
- 结构模态与动态验证；更新模型属性回传声学仿真。

## M3 — 磁路拟合（非首阶段重点）
- 采用 FEMM/COMSOL 或工程师工具，将磁钢、气隙、音圈和钢件几何拟合至 BL(x)、Le(x,i)、电阻、热及冲程要求。
- 机械/磁路参数更新必须闭合声学性能验证回路。

## M4+ — 非线性、热、生产及拓扑扩展
- 谐波/互调失真、温升与压缩、不确定性、公差、BOM、生产测试、微型扬声器/高音/其他拓扑。

## 不得混淆
- 声学目标不是已达成响应。
- 等效电路拟合不等于已验证实体结构。
- 求解器 API 冒烟测试不是磁学/声学验证。
- 单一条件频响不足以唯一确定 BL 或磁路几何。

## 官方模型参考
- https://www.comsol.com/model/lumped-loudspeaker-driver-12295
- https://www.comsol.com/support/learning-center/course/modeling-speaker-drivers-in-comsol-multiphysics-202/modeling-speaker-drivers-lumped-methods-88401

---

# SpeakerAgent Roadmap — Acoustic-Target-First

Status: revised architecture and proposed milestones; no physics validation has yet occurred.

## M0.1 — Acoustic target engineering contract (NOW)
- Define acoustic performance targets with reference conditions: frequency, dB SPL, tolerance bands, distance, axis angle, baffle, driving quantity (V_rms or power), acoustic medium, measurement window and provenance.
- Define system constraints: outer diameter, mounting geometry, usable stroke, budget, power/thermal limits and manufacturable part families.
- Establish units and schema, explicit missing-data states, machine-readable tests, benchmark provenance and model capability declarations.
- Exit: target definitions round-trip reproducibly, and invalid/ambiguous conditions are rejected.

## M0.2 — Acoustic reference and interfaces (NOW)
- Create nonfabricated benchmark registry: trusted analytic rigid-piston and small-signal equivalent-circuit calculations, and cited third-party validated reference models (e.g., COMSOL Lumped Loudspeaker Driver).
- Define solver adapters and standardized inputs/outputs for acoustics, mechanical, electromagnetic and measurements without tying the core to one vendor.
- A dry-run adapter and CI tests test contracts only, not physical accuracy.
- Exit: reference case and acceptance protocol agreed; external solver is not mandatory to test contracts.

## M1.1 — Small-signal forward acoustic model
- Implement or connect deterministic equivalent electro-mechanical circuit and acoustic radiation model for a specified boundary condition.
- Predict impedance, cone velocity/displacement, on-axis SPL where source assumptions permit, and relevant acoustic-load quantities.
- Validate first against analytical cases, then independently against a trusted model or measurement.
- Exit: full test conditions, applicable frequency/linearity regime, numerical residual and known limitations reported.

## M1.2 — Target fitting / feasible-region search
- Fit families of Mms, Cms, Rms, BL, Re and Le (subject to topology and material constraints) to a measured/declared acoustic target, with ambiguity and tradeoffs explicit.
- Return ranked feasible sets/Pareto candidates, sensitivity and failure reasons; do not equate fitted abstract parameters with manufacturable designs.
- Exit: candidates reproducibly improve a stated acoustic objective without violating hard constraints.

## M1.3 — Acoustic higher-fidelity integration
- Prefer an engineer's existing COMSOL or other proven acoustic/structural solver. Support 2D axisymmetric or 3D FEM/BEM as geometry requires.
- Model radiation baffle, near/far field, cavities and diaphragm deformation as justified by frequencies.
- Exit: at least one independently reviewed coupled acoustic reference case with documented convergence and cross-checks.

## M2 — Physical mechanics
- Fit cone/diaphragm/suspension geometry and materials to the electromechanical target region.
- Structural modal and dynamic verification; push updated model properties back into acoustic simulation.

## M3 — Motor fitting (NOT the first-stage priority)
- Fit magnet, gap, coil and steel geometry to demanded BL(x), Le(x,i), resistance, heat and stroke constraints, using FEMM/COMSOL or the engineer's tools.
- Mechanical and motor parameter updates must close the acoustic-performance verification loop.

## M4+ — Nonlinearity, thermal, production and topology extensions
- Harmonic/intermodulation distortion, temperature and compression, uncertainty, tolerance analysis, BOM, production testing, microspeakers/tweeters/other topologies.

## Do not conflate
- An acoustic target is not an achieved response.
- An equivalent-circuit fit is not a verified physical structure.
- A solver API smoke test is not a magnetic/acoustic validation.
- Frequency response at one condition is not sufficient to uniquely determine BL or motor geometry.

## Official model references
- https://www.comsol.com/model/lumped-loudspeaker-driver-12295
- https://www.comsol.com/support/learning-center/course/modeling-speaker-drivers-in-comsol-multiphysics-202/modeling-speaker-drivers-lumped-methods-88401
