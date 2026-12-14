# 参考示例

首批示例将覆盖声学目标优先的动圈扬声器：
- 测量条件及声学目标输入；
- 小信号等效电路模型；
- 适当声辐射负载、障板和观测几何；
- 独立解析及官方求解器参考测试；
- 受约束机电参数候选集；
- 最终机械及磁路匹配。

仓库尚未导入或核验计算、实测或已发表数值响应。测试仅可使用明确标注的合成值验证代码/数据契约。

首个实体校准样品待定：见 benchmarks/production-driver/README.md 和 GitHub issue #1。初始声学模型验证后再增加 FEMM 磁路检查。

---

# Reference Examples

First examples will cover an acoustic-target-first moving-coil loudspeaker:
- measurement-condition and acoustic target input;
- small-signal equivalent-circuit model;
- appropriate acoustic radiation load, baffle and observation geometry;
- independent analytical and official solver reference tests;
- constrained electromechanical parameter candidate sets;
- eventual mechanical and motor matching.

No computed, measured or published numerical responses have been imported or verified in this repository. Tests may use explicitly identified **synthetic** values only for code/data-contract validation.

The first physical calibration sample is pending: see benchmarks/production-driver/README.md and GitHub issue #1. FEMM motor checks will be added only after initial acoustic-model validation.
