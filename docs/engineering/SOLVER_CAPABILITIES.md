# 声学优先求解器适配器能力（M0 契约）

适配器元数据包括求解器名称/版本、安装状态、许可需求、操作系统、模型形式（0D 电路、2D 轴对称 FEM、3D FEM/BEM、实测导入、机械 FEM、磁学 FEM）、支持频率范围/条件假设及可接受几何/材料表示。

每个适配器必须：
- 拒绝不支持的物理问题及不一致的目标测量条件；
- 记录输入修订、源文件哈希、单位、负载/障板、驱动及输出参考约定；
- 捕获求解器版本、命令/日志、网格/收敛及产物哈希；
- 返回结构化状态：不可用、验证失败、运行中、完成未验证、对参考验证通过或失败；
- 区分声辐射与耦合电声电压驱动预测。

首适配器优先：带兼容声辐射模型的小信号机电正向参考。COMSOL 集总扬声器模型是参考/潜在接口，不是已安装依赖。

后续物理域适配器：振膜/悬挂结构 FEM；由所需 BL 和 Le 约束的 FEMM/COMSOL 磁路设计。

核心应在无商业求解器或内置 AI 模型时保持可运行及单元可测试。

---

# Acoustic-first Solver Adapter Capabilities (M0 contract)

Adapter metadata includes solver name/version, installed state, license need, operating system, model form (0D circuit, 2D axisymmetric FEM, 3D FEM/BEM, measured-data import, mechanical FEM, magnetic FEM), supported frequency range/condition assumptions, and accepted geometry/material representations.

Every adapter must:
- reject unsupported physics and inconsistent target measurement conditions;
- record input revision, source file hash, units, load/baffle, drive and output reference conventions;
- capture solver version, command/log, mesh/convergence and artifact hashes;
- return structured status: unavailable, validation failed, running, completed unverified, verified against a reference, or failed;
- distinguish acoustic radiation from coupled electroacoustic voltage-driven prediction.

First adapter priority: small-signal electro-mechanical forward reference with a compatible acoustic radiation model. COMSOL lumped loudspeaker model is a reference / prospective interface, not a currently installed dependency.

Later physical-domain adapters: structural FEM for diaphragm/suspension; FEMM/COMSOL magnetic motor design constrained by required BL and Le.

The core should remain runnable and unit-testable without any commercial solver or built-in AI model.
