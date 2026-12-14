# M0/M1 声学优先工程规格

状态：草案，非已验证预测。取代早期磁路优先 M1 规格。

## 阶段范围
建立标准声学目标、低频小信号机电/声压辐射模型及受约束逆向搜索。不在声学可行性之前求解磁路几何。

## 声学目标必须声明
- 目标点/曲线：频率 Hz、声压级 dB re 20 µPa（空气 RMS），含公差或限制带；必要时定义平滑、门控和频率范围。
- 条件：声学环境、观测距离、角度、障板或 IEC 夹具、开放/封闭背部及声负载。
- 电气驱动：明确区分 2.83 V RMS、1 W、其他规定 V/I/P；避免普遍等同 2.83 V 与 1 W。
- 边界/选项：单元外径、已知时有效辐射面积、包络体积限制、冲程、标称阻抗/Re、工作温度、公差和成本目标。
- 来源：工程提案、实测样品、厂家数据表、独立发布参考或占位值；缺失值保持缺失。

## 正向模型（M1.1）
- 从线性小信号机电等效电路响应开始：Re、Le（或 Z_e(f)）、Mms、Cms、Rms、BL、有效辐射面积及适当声辐射负载。
- 明确声明活塞运动、声负载、背部辐射、障板及源反馈假设。
- 输出阻抗、振膜速度/位移及物理上有效时在记录观测点的辐射响应/SPL。
- 不暗示模型有效范围外全频响应或非线性 THD。

## 逆向模型（M1.2）
- 在有界受约束可行参数域拟合声学响应，使用优化及灵敏度指标，而非 Agent 猜测。
- 约束应考虑参数相互依赖、可实现音盆/支撑几何、电压/电流/温度、磁路力与运动质量/顺性及最大冲程。
- 单条 FR 曲线不能唯一识别 BL、Re、Mms、Cms；返回多组可行设计及风险/现实性标记。

## 实体设计拟合
- 声学 → 动态参数 → 机械结构 → 磁路参数（BL、Le、Re）→ 详细磁学 FEA → 更新声学响应。
- 提议磁路几何必须返回声学模型，不能仅以 BL 达成宣称完成。

## 验证级别
V0 单元/schema/条件检查（CI）。
V1 独立解析可解案例，包括假设范围内阻抗/刚性活塞。
V2 外部求解器与选定模型比较（COMSOL Lumped Loudspeaker Driver 为候选）。
V3 实体单元在匹配条件下实测 SPL、阻抗。
各级独立报告达成/阻塞/未验证状态。

## 参考
- https://www.comsol.com/model/lumped-loudspeaker-driver-12295
- https://doc.comsol.com/6.3/doc/com.comsol.help.models.aco.lumped_loudspeaker_driver/lumped_loudspeaker_driver.html

---

# M0/M1 Acoustic-First Engineering Specification

Status: draft, not a validated prediction. Supersedes the earlier magnetic-motor-first M1 specification.

## Stage scope
Create standard acoustic targets, low-frequency small-signal electromechanical/pressure-radiation models and constrained inverse searches. Do not solve magnetic geometry before acoustic feasibility.

## Acoustic target must state
- Target points or curve: frequency in Hz, sound pressure level in dB re 20 µPa (RMS air) with tolerances or constrained bands. Define smoothing, gating, and frequency range where relevant.
- Conditions: acoustic environment, distance to observation point, observation angle, baffle or IEC test fixture, open/closed back and any acoustic loading.
- Electrical drive: explicitly distinguish 2.83 V RMS, 1 W, other specified V/I/P. Avoid treating 2.83 V as universally 1 W.
- Boundaries and options: driver OD, effective radiating area if known, package volume limits, excursion, nominal impedance/Re, operating temperature, tolerances and cost target.
- Provenance: engineering proposal, measured sample, manufacturer datasheet, independently published reference or placeholder. Missing values must remain missing.

## Forward model phase (M1.1)
- Start with linear small-signal electro-mechanical equivalent-circuit response: Re, Le (or Z_e(f)), Mms, Cms, Rms, BL, active radiating area and an appropriate acoustic radiation load.
- Explicitly declare assumptions regarding piston motion, acoustic loading, rear radiation, baffle and source feedback.
- Output impedance, diaphragm velocity/displacement, radiated response/SPL at a documented observation point when physically valid.
- No implied full-band response outside model validity or nonlinear THD.

## Inverse model phase (M1.2)
- Fit acoustic response with a bounded and constrained feasible parameter region; use optimization and sensitivity metrics, not agent guesses.
- Constraints must account for parameter interdependence, realizable cone/support geometry, voltage/current/temperature, motor force vs moving mass/compliance, and maximum stroke.
- A single FR curve cannot uniquely identify BL, Re, Mms and Cms. Return multiple feasible design sets and their risk/reality flags.

## Fitting physical design
- Acoustics -> dynamic parameters -> mechanical structure -> motor parameters (BL, Le, Re) -> detailed magnetic FEA -> updated acoustic response.
- A proposed motor geometry must be returned to the acoustic model, not deemed complete based on BL alone.

## Validation levels
V0 unit/schema/condition checks (CI).
V1 independent analytically solvable cases, including impedance/rigid piston within assumptions.
V2 external solver comparison with a curated model (COMSOL Lumped Loudspeaker Driver is a candidate).
V3 physical driver measurement including SPL and impedance under matched conditions.
Publish achieved/blocked/unverified status for each independently.

## References
- https://www.comsol.com/model/lumped-loudspeaker-driver-12295
- https://doc.comsol.com/6.3/doc/com.comsol.help.models.aco.lumped_loudspeaker_driver/lumped_loudspeaker_driver.html
