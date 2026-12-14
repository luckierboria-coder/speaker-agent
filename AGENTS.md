# SpeakerAgent — Agent 导航

开始检索、开发或创建项目之前，先读取 [统一项目管理规范](https://github.com/luckierboria-coder/General-Projects/blob/main/PROJECT-MANAGEMENT.md)。本仓库是独立通用工程；保持其构建、包结构和现有技术路线，不重复创建项目或擅自迁移。

- 先读取 README.md、docs/ 中的路线和工程规格、实际 src/ 与 tests/，核对当前分支及 CI。
- 遵循声学目标优先原则；区分数据契约测试、物理求解、基准验证与真实工程验证。
- 保留各自许可证及数据授权边界；README 的许可说明与根 LICENSE 存在不一致，未核对前不得改变许可或默认重新授权。
- 每阶段提交并更新既有进度文档，注明证据、限制和下一步。


## 共用反编译环境（REA）

本仓库涉及合法逆向工程、反编译或程序集分析的任务，可优先复用 [REA 共用环境](https://github.com/luckierboria-coder/Private-Project/blob/main/REA/AGENTS.md)，无需重复搭建。执行前检查 [REA 当前进度与验证状态](https://github.com/luckierboria-coder/Private-Project/blob/main/REA/PROGRESS.md)，按目标选择 REA + ILSpy 或 REA + Ghidra；无访问权限或工具不可用时说明限制。遵守统一管理准则第 9 节：仅分析获授权目标，受限第三方反编译成果留在授权私有研究范围，不进入公开仓库，不访问无关公司资料。


---

# SpeakerAgent — Agent navigation

Before discovering, developing or creating projects, read the [canonical project management standard](https://github.com/luckierboria-coder/General-Projects/blob/main/PROJECT-MANAGEMENT.md). This is an independent general engineering project; preserve its build, package structure and existing technical direction. Do not duplicate or arbitrarily migrate the project.

- Read README.md, the roadmap and engineering specifications in docs/, and actual src/ and tests/; check current branch and CI.
- Follow the acoustic-target-first principle. Distinguish data contract tests, physical solving, benchmark validation and real engineering validation.
- Preserve applicable licenses and data authorization boundaries. README licensing text conflicts with root LICENSE; do not change licenses or assume relicensing before reconciliation.
- Commit at each stage and update the existing progress document with evidence, limitations and next steps.

## Shared decompilation environment (REA)

For lawful reverse engineering, decompilation or assembly analysis in this repository, preferentially reuse the [shared REA environment](https://github.com/luckierboria-coder/Private-Project/blob/main/REA/AGENTS.md) instead of duplicating setup. Check [current REA progress and verification status](https://github.com/luckierboria-coder/Private-Project/blob/main/REA/PROGRESS.md) before execution; select REA + ILSpy or REA + Ghidra as appropriate, and report access or runtime limitations. Follow section 9 of the canonical management standard: analyze authorized targets only, keep restricted third-party decompilation outputs within authorized private research scope and out of public repositories, and do not access unrelated company materials.
