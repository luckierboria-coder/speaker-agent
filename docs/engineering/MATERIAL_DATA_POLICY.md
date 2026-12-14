# 工程材料数据库规则 — 声学优先

当前状态：仅规则，没有经认证测量级材料数据库。

## 优先顺序
1. 声介质：声速、密度、粘度及适用时温度依赖。
2. 振膜、折环/弹波机械属性：密度、杨氏模量、泊松比、随频率阻尼/损耗、实测时非线性刚度。
3. 音圈：电阻随温度变化、绕组总质量、尺寸、绕向。
4. 磁钢及磁通路径 B-H/剩磁/矫顽力曲线、磁导率、温度依赖：后续磁路拟合阶段所需。

## 必需记录元数据
material_id、供应商和牌号（可用时）、批次/修订、数据来源（测量/数据表/文献/估计）、来源链接/文件哈希、有效温度及频率范围、SI 单位、测试及限制。曲线需要横轴单位、采样与插值规则。

## 门槛
占位材料是元数据，不是已验证物理材料。不得以任意猜测数值静默填补缺失值。计算必须检测材料属性缺口，停止或显著标注初步假设及不确定性。

## 公开数据
仅在具有有效复用权时使用材料信息；客户专有记录不得推送公开 GitHub。

---

# Engineering Material Database Policy — Acoustic First

Current state: policies only; there is no certified measurement-grade material database.

## Priority order
1. Acoustic medium: sound speed, density, viscosity and temperature dependence where applicable.
2. Diaphragm and surround/spider mechanical properties: density, Young's modulus, Poisson's ratio, damping/loss vs frequency, nonlinear stiffness when measured.
3. Coils: conductor resistance vs temperature, total winding mass, dimensions and winding direction.
4. Magnet and flux-path B-H/remanence/coercivity curves, magnetic permeability and thermal dependence: required for a LATER motor-fitting stage.

## Required record metadata
material_id, vendor and grade (if available), batch/revision, data origin (measurement/datasheet/literature/estimate), source link/document hash, valid temperature and frequency range, SI units, tests and limitations. Curves need abscissa units, sampling and interpolation policy.

## Gating
A placeholder material is metadata, not a validated physical material. No missing value may be silently replaced with an arbitrary numerical guess. Calculations must detect material-property gaps and either stop or label preliminary assumptions and uncertainty prominently.

## Public data
Use material information only with valid reuse rights; customer proprietary records must not be pushed to public GitHub.
