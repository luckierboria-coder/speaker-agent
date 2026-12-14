# 声学基准与验证计划 — M0/M1

## 待取得的基准（目前没有已验证结果）
A. 解析机电电路检查：单位、DC 极限、共振频率一致性、无源性、预期运动/阻抗形状。
B. 理想障板刚性活塞辐射：在明确定义远场及有效范围比较合适解析式；支持时包含复数相位。
C. 已发布 COMSOL 集总扬声器（Application ID 12295）：比较前检查许可/可获得性，记录原模型来源、版本、参数、求解器设置及输出曲线。
D. 真实单元：在匹配激励、障板、距离、空气温度及轴向条件下实测阻抗和频响；需要真实产品/夹具数据。

## 验收阶梯
V0 — CI 输入 schema 和元数据测试，无求解器。
V1 — 正向模型独立解析检查。
V2 — 外部求解器比较，边界/负载/驱动条件相同。
V3 — 实测单元相关性，含不确定性与测量装置。

## 验收指标 — 参考运行前冻结
- 相对及绝对误差指标，阻抗与声压分别定义频率窗口。
- 预先确定频率采样、插值/平滑、相位约定及归一化。
- 场求解器至少 3 种网格分辨率细化，监控观测量并记录标准。
- 重复运行报告求解器版本、OS、哈希、运行条件及偏差。
- 失败、不完整、病态或物理上不适用的案例不得作为有效结果接受。

## 现有数值
无。全部物理响应目标/指标及计算值等待独立来源模型或工程师提供测量。

## 参考
https://www.comsol.com/model/lumped-loudspeaker-driver-12295
https://www.comsol.com/support/learning-center/course/modeling-speaker-drivers-in-comsol-multiphysics-202/modeling-speaker-drivers-lumped-methods-88401

---

# Acoustic Benchmark and Validation Plan — M0/M1

## Benchmarks to acquire (no result currently validated)
A. Analytic electromechanical circuit checks: units, DC limit, resonant frequency consistency, passivity, expected motion/impedance shape.
B. Idealized baffled rigid piston radiation: compare suitable analytic expressions in explicitly defined far-field and validity range; include complex phase where supported.
C. Published COMSOL lumped speaker (Application ID 12295): inspect licensing/availability and record original model source, version, parameters, solver setup and output curves before comparing.
D. A real driver: measured impedance and frequency response at matched excitation, baffle, distance, air temperature and axis; requires actual product/fixture data.

## Acceptance ladder
V0 — input schema and metadata tests in CI, no solver.
V1 — independent analytic checks for the forward model.
V2 — external solver comparison, identical boundary/load/drive conditions.
V3 — measured driver correlation, including uncertainty and measurement setup.

## Acceptance metrics — to be frozen before reference run
- Relative and absolute error metrics with frequency windows defined separately for impedance and pressure.
- Frequency sampling, interpolation/smoothing, phase convention and normalization set in advance.
- Mesh refinement for field solvers at >=3 resolutions, with monitored observables and documented criteria.
- Repeated runs must report solver version, OS, hash, run conditions and deviations.
- Failed, incomplete, ill-conditioned or physically inapplicable cases are NOT accepted as valid.

## Existing numerical values
NONE. All physical response targets/metrics and computed values await an independently sourced model or engineer-supplied measurement.

## References
https://www.comsol.com/model/lumped-loudspeaker-driver-12295
https://www.comsol.com/support/learning-center/course/modeling-speaker-drivers-in-comsol-multiphysics-202/modeling-speaker-drivers-lumped-methods-88401
