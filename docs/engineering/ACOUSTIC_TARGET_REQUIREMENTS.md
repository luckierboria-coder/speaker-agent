# 声学目标定义与测试条件 — M0

目的：只有声学及电气测量背景明确时，目标才可执行。

## 必需项
- 声学目标 ID 和声明来源（提案、实测、公开参考）。
- 频率区间或采样目标频率及级值/公差，或精确定义的其他目标。
- dB SPL 参考声压及 RMS 或峰值声压定义。
- 观测距离和角度、单元方向、声空间/障板/夹具/后腔容积。
- 电气驱动类型及量值。明确 V RMS、I RMS 或带实测负载的指定电功率。对于 4 欧姆单元，2.83 V 通常不是 1 W。
- 模型/测量对比所需温度、环境介质及测试窗口/门控。
- 已知时标称尺寸及功率/冲程约束；缺失保持缺失，不猜测。
- 目标来源、作者、日期及修订。

## 首阶段响应类型
1. 验证：报告缺失、矛盾或不支持的目标条件。
2. 可行性：兼容求解器存在前分类为未评估。
3. 正向：生成记录求解器与假设的仿真响应。
4. 逆向：返回有界候选范围、不确定性及目标残差。
5. 核验：使用兼容条件及经审计的数值/测量来源比较。

## 范围限制
- 小信号集总活塞近似不能独立预测分割振动或失真。
- 声学 FEM 的指定音盆速度不自动成为电压驱动扬声器模型。
- 一个频响可对应许多 Mms/Cms/Rms/BL/Re/Le 组合；不得推断唯一实际磁钢。

## 示例参考
COMSOL Lumped Loudspeaker Driver，Application ID 12295：
https://www.comsol.com/model/lumped-loudspeaker-driver-12295

---

# Acoustic Target Definition and Test Conditions — M0

Purpose: a target is actionable only when the acoustic and electrical measurement context is known.

## Must-have
- An acoustic target ID and declared provenance (proposed, measured, published reference).
- Frequency interval or sampled target frequencies with level/tolerance or a precisely defined alternative objective.
- dB SPL reference pressure and RMS or peak pressure definition.
- Observation distance and angle, driver orientation, and acoustic space/baffle/fixture/back volume.
- Electrical drive type and magnitude. Use explicit V RMS, I RMS or specified electrical power with measured load. 2.83 V is not generally 1 W for a 4-ohm driver.
- Temperature, ambient medium and test window/gating where needed for model-to-measurement comparison.
- Nominal dimensions and power/excursion constraints if known; missing values remain missing, not guessed.
- Target source, author, date and revision.

## First-stage response types
1. Validate: report missing, contradictory or unsupported target conditions.
2. Feasibility: classify target as not assessed until a compatible solver exists.
3. Forward: produce simulated response with solver and assumptions recorded.
4. Inverse: return bounded candidate ranges, uncertainty and objective residuals.
5. Verify: compare using compatible conditions and audited numerical/measurement provenance.

## Scope limitations
- Small-signal lumped piston approximations do not predict breakup modes or distortion by themselves.
- A specified cone velocity in acoustic FEM is not automatically a voltage-driven speaker model.
- A frequency response can correspond to many combinations of Mms/Cms/Rms/BL/Re/Le; never infer a unique physical magnet.

## Example reference
COMSOL Lumped Loudspeaker Driver, Application ID 12295:
https://www.comsol.com/model/lumped-loudspeaker-driver-12295
