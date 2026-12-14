# SpeakerAgent — 项目概览

## 使命
建立面向工程师、不绑定模型的扬声器单元开发工具层。优先实现指定声学目标，再推导机电目标并使用现有 CAE/CAD/测量工具拟合实体单元。Codex、Claude 或其他外部 Agent 可控制工具；软件包不含 AI 模型。

## 产品边界
- 不是新多物理场求解器，不替代 COMSOL、ANSYS、MATLAB、KLIPPEL、LOUDSOFT 或工程师 CAD。
- 不托管、不捆绑、不强制使用 LLM；外部 AI 集成可选。
- 尽可能复用商用工程工具及实测数据；交付明确定义的 CLI，后续 MCP 工具层。
- 区分目标、理想化声学预测、机电可行域搜索、物理几何拟合、高保真验证与实测验证。
- 工程师批准假设、约束、高成本运行及制造发布。

## 指导流程 — 声学优先
1. 声明可测量声学要求及测试条件。
2. 构建轻量声学/机电近似以评估可行性。
3. 反演拟合质量/顺性/损耗/力因数/阻抗参数可行族，不声称唯一逆解。
4. 将振膜、折环、弹波、音圈及磁路几何拟合至可行族。
5. 使用高保真或实测推导参数重新运行声学、评估并迭代。
6. 记录偏差、不确定性、制造约束与来源。

## 范围与优先级
通用扬声器单元（音盆式、高音、微型扬声器，后续专用类型）。通用编排、拓扑专用物理模型。

M0：声学目标/测量条件数据契约、单位、版本、参考案例、求解器能力契约和验证标准。
M1：端到端声学优先小信号参考流程，将机电等效模型与适当声辐射模型耦合，对比独立解析和/或官方求解器参考。
M2：振膜、悬挂及声学-结构细化，有外部 FEM/BEM 时使用。
M3：磁路拟合（FEMM/COMSOL/其他获批准工具）至 BL/Le/电流/热约束；闭合声学回路。
M4+：非线性、热及专用单元拓扑。

## 当前状态
仅规格及最小 Python 契约。未通过本仓库运行或物理验证声学/磁学有限元求解器。尚未提供量产图纸或测量数据。

---

# SpeakerAgent — Project Overview

## Mission
Build an engineer-ready, model-neutral tool layer for loudspeaker driver development. It helps engineers achieve specified ACOUSTIC targets first, then derive electromechanical targets and fit physical driver designs using existing CAE/CAD/measurement tools. Codex, Claude, or another external agent may control these tools; the package contains no AI model.

## Product boundaries
- Not a new multiphysics solver and not a replacement for COMSOL, ANSYS, MATLAB, KLIPPEL, LOUDSOFT or an engineer's CAD.
- No hosted, bundled or compulsory LLM; external AI integration remains optional.
- Reuse commercial engineering tools and measured data whenever available; deliver a well-defined CLI and later MCP tool layer.
- Separate the target, idealized acoustic predictions, electromechanical feasible-region search, physical geometry fitting, high-fidelity verification and measured validation.
- Engineers approve assumptions, constraints, expensive runs and manufacturing release.

## Guiding workflow — acoustic first
1. Declare measurable acoustic requirements and test conditions.
2. Build a lightweight acoustic/electromechanical approximation to assess feasibility.
3. Inverse-fit feasible families of mass/compliance/loss/force-factor/impedance parameters. Do not claim a unique inverse solution.
4. Fit diaphragm, surround, spider, coil and magnetic geometry to those feasible families.
5. Re-run acoustics using high-fidelity or measured-derived parameters, evaluate and iterate.
6. Record deviations, uncertainties, fabrication constraints and provenance.

## Scope and prioritization
General loudspeaker drivers (cone drivers, tweeters, microspeakers, later specialized types). Common orchestration, topology-specific physics models.

M0: acoustic target and measurement-condition data contracts, units, versioning, reference cases, solver capability contracts and verification standards.
M1: end-to-end acoustic-first *small-signal* reference workflow, using an equivalent electromechanical model coupled to an appropriate acoustic radiation model; compare to independent analytical and/or official solver references.
M2: diaphragm, suspension and acoustic-structure refinement with external FEM/BEM where available.
M3: motor fitting (FEMM/COMSOL/other approved tools) to demanded BL/Le/current/thermal constraints; close the acoustic loop.
M4+: nonlinear, thermal and specialized driver topologies.

## Current status
Specifications and minimal Python contracts only. No acoustic or magnetic finite-element solver has been executed or physically validated through this repository. No production drawing or measurement data has been supplied.
