# 外部 Agent 工具契约 — 声学优先（草案）

SpeakerAgent 是供 Codex、Claude、其他外部 Agent 或工程师 GUI 调用的确定性工具层，不捆绑 AI。

## 拟定命名空间工具（除特别声明外尚未实现）
- acoustic_target.validate, acoustic_target.describe
- measurement.import, measurement.validate
- solver.list, solver.capabilities, solver.health
- acoustic.forward_model, acoustic.compare_reference
- acoustic.infer_feasible_parameters, acoustic.rank_candidates
- driver.mechanical_fit, motor.fit_to_required_parameters
- simulation.prepare, simulation.run, simulation.status, simulation.results
- design.close_loop, design.compare
- report.export

## 契约
输入始终包括项目/修订、拓扑、频率采样、SPL 参考定义、驱动/测量条件、障板与声负载、约束及求解器偏好。响应包括单位、算法/模型版本、输入哈希、观测量、验证状态、数值诊断、声明假设、可行性、收敛及来源。

## 错误分类
MISSING_MEASUREMENT_CONDITION, INVALID_REFERENCE, OUT_OF_MODEL_RANGE, UNIDENTIFIABLE_INVERSE_PROBLEM, NO_FEASIBLE_SOLUTION, MISSING_MATERIAL, SOLVER_NOT_INSTALLED, LICENSE_UNAVAILABLE, MESH_FAILURE, NONCONVERGED, TIMEOUT, CANCELLED, INVALID_INPUT.

## 约束
- 不编造实测或计算频响、参考材料数据。
- 除明确适用条件下的 8 欧姆标称电阻负载外，不将 2.83 V 等同于 1 W。
- 模型与目标条件不同，返回不兼容诊断而非评分。
- 外部 LLM 可规划调用；实际物理量只由显式安装且已验证的工具计算。
- 破坏性编辑、高成本运行及制造发布需人工批准。

## 阶段优先级
声学目标、模型和验证优先。仅在机电目标推导并验证后引入磁路拟合工具。

---

# External-Agent Tool Contract — Acoustic First (draft)

SpeakerAgent is a deterministic tool layer callable from Codex, Claude, other external agents or an engineer GUI. No bundled AI.

## Proposed namespaced tools (not implemented yet unless stated)
- acoustic_target.validate, acoustic_target.describe
- measurement.import, measurement.validate
- solver.list, solver.capabilities, solver.health
- acoustic.forward_model, acoustic.compare_reference
- acoustic.infer_feasible_parameters, acoustic.rank_candidates
- driver.mechanical_fit, motor.fit_to_required_parameters
- simulation.prepare, simulation.run, simulation.status, simulation.results
- design.close_loop, design.compare
- report.export

## Contracts
Inputs always include project/revision, topology, frequency sampling, SPL reference definition, drive/measurement conditions, baffle and acoustic load, constraints and solver preferences. Responses include units, algorithm/model version, input hash, observables, verification status, numerical diagnostics, declared assumptions, feasibility, convergence and provenance.

## Error taxonomy
MISSING_MEASUREMENT_CONDITION, INVALID_REFERENCE, OUT_OF_MODEL_RANGE, UNIDENTIFIABLE_INVERSE_PROBLEM, NO_FEASIBLE_SOLUTION, MISSING_MATERIAL, SOLVER_NOT_INSTALLED, LICENSE_UNAVAILABLE, MESH_FAILURE, NONCONVERGED, TIMEOUT, CANCELLED, INVALID_INPUT.

## Guardrails
- Never invent measured or computed frequency response or reference material data.
- Never equate 2.83 V with 1 W except at 8 ohm nominal resistive load under explicitly suitable conditions.
- If model conditions differ from target conditions, return an incompatibility diagnostic instead of a score.
- An external LLM may plan calls; actual physics is computed only by explicitly installed and validated tools.
- Human approval for destructive edits, costly runs and manufacturing release.

## Stage priority
Acoustic target, model and validation first. Motor-fitting tools are introduced only after electromechanical targets are derived and validated.
