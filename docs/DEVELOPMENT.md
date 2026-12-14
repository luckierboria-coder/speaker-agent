# 开发指南 — M0 声学优先

要求 Python 3.12+、Git。M0 元数据测试无需安装 FEMM 或 COMSOL。

## 环境配置
~~~powershell
git clone https://github.com/luckierboria-coder/speaker-agent.git
cd speaker-agent
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
python -m pytest -q
python -m ruff check .
~~~

## 当前模块
- src/speaker_agent/core/contracts.py：带单位的通用有限值工程输入。
- src/speaker_agent/core/acoustic_targets.py：声学目标、电压/功率激励、SPL 参考及测试条件验证。
- docs/engineering：测量要求、CAD、材料、求解器契约和基准计划。
- benchmarks/acoustic：参考注册表；尚无已验证频响或 SPL。
- benchmarks/production-driver：等待厂家样品和测量。
- src/speaker_agent/solvers/femm：预留后续磁路拟合适配器命名空间，暂无功能。

## 工程流程
1. 声学目标与试验夹具条件。
2. 正向小信号电声模型，与独立解析/参考案例比较。
3. 逆向参数拟合得到可行域，量化歧义。
4. 振膜/悬挂实体拟合。
5. 磁路 BL/Le/Re 拟合并回到声学重新仿真。

## 下一任务
取得并核验可独立复现的声学参考，再实现简单小信号正向预测，含输入/条件元数据与实际数值回归测试。

## 管理规则
- 不嵌入 AI 模型。
- 优先现有工程软件。
- 不以 schema/CI 测试宣称物理验证。
- 未经许可，不向公开仓库提交公司图纸、测试记录或材料数据集。

---

# Development Guide — M0 Acoustic First

Requires Python 3.12+, Git. No FEMM or COMSOL installation is required for M0 metadata tests.

## Setup
```powershell
git clone https://github.com/luckierboria-coder/speaker-agent.git
cd speaker-agent
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
python -m pytest -q
python -m ruff check .
```

## Current modules
- src/speaker_agent/core/contracts.py: generic finite-valued engineering input with units.
- src/speaker_agent/core/acoustic_targets.py: acoustic targets, voltage/power excitation, SPL reference and test-condition validation.
- docs/engineering: measurement requirements, CAD, materials, solver contract and benchmark plan.
- benchmarks/acoustic: reference registry. No validated frequency response or SPL exists yet.
- benchmarks/production-driver: pending manufacturer-provided sample and measurements.
- src/speaker_agent/solvers/femm: reserved later motor-fitting adapter namespace; no functionality.

## Engineering workflow
1. Acoustic target and experimental fixture conditions.
2. Forward small-signal electroacoustic model, compared with independent analytical/reference cases.
3. Inverse parameter fitting yielding feasible regions; quantify ambiguity.
4. Diaphragm/suspension physical fit.
5. Motor BL/Le/Re fitting and return to acoustic re-simulation.

## Next ticket
Acquire and verify an independently reproducible acoustic reference, then implement a simple small-signal forward prediction with input/condition metadata and actual numerical regression tests.

## Governance
- No embedded AI model.
- Existing engineering apps preferred.
- Never declare physically verified based on schema/CI-only tests.
- No company drawings/test records/material datasets committed to a public repository unless authorized.
