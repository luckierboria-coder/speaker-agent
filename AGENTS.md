# SpeakerAgent — Agent 导航

开始检索、开发或创建项目之前，先读取 [统一项目管理规范](https://github.com/luckierboria-coder/General-Projects/blob/main/PROJECT-MANAGEMENT.md)。本仓库是独立通用工程；保持其构建、包结构和现有技术路线，不重复创建项目或擅自迁移。

- 先读取 README.md、docs/ 中的路线和工程规格、实际 src/ 与 tests/，核对当前分支及 CI。
- 遵循声学目标优先原则；区分数据契约测试、物理求解、基准验证与真实工程验证。
- 保留各自许可证及数据授权边界；README 的许可说明与根 LICENSE 存在不一致，未核对前不得改变许可或默认重新授权。
- 每阶段提交并更新既有进度文档，注明证据、限制和下一步。


## 强制统一反编译入口（REA）

凡涉及反编译、逆向工程、二进制/程序集/字节码/打包程序静态分析，必须先使用 [REA 共用环境](https://github.com/luckierboria-coder/Private-Project/blob/main/REA/AGENTS.md)，并阅读 [REA 能力验证矩阵](https://github.com/luckierboria-coder/Private-Project/blob/main/REA/VALIDATION-MATRIX.md)。不为本项目另建平行环境，不未经用户批准绕过 REA。遇到不支持格式或缺失 Provider，记录能力缺口并优先评估接入 REA。仅分析获授权目标；受限反编译成果留在授权私有范围，不进入公开仓库。完整规则见统一管理准则第 9 节。



---

# SpeakerAgent — Agent navigation

Before discovering, developing or creating projects, read the [canonical project management standard](https://github.com/luckierboria-coder/General-Projects/blob/main/PROJECT-MANAGEMENT.md). This is an independent general engineering project; preserve its build, package structure and existing technical direction. Do not duplicate or arbitrarily migrate the project.

- Read README.md, the roadmap and engineering specifications in docs/, and actual src/ and tests/; check current branch and CI.
- Follow the acoustic-target-first principle. Distinguish data contract tests, physical solving, benchmark validation and real engineering validation.
- Preserve applicable licenses and data authorization boundaries. README licensing text conflicts with root LICENSE; do not change licenses or assume relicensing before reconciliation.
- Commit at each stage and update the existing progress document with evidence, limitations and next steps.

## Mandatory unified decompilation entry (REA)

Any decompilation, reverse-engineering, binary/assembly/bytecode/packaged-artifact static analysis must first use the [shared REA environment](https://github.com/luckierboria-coder/Private-Project/blob/main/REA/AGENTS.md) and read the [REA capability validation matrix](https://github.com/luckierboria-coder/Private-Project/blob/main/REA/VALIDATION-MATRIX.md). Do not build a parallel environment for this project or bypass REA without user approval. Record unsupported formats or missing providers and assess integrating them into REA first. Analyze authorized targets only; keep restricted decompilation outputs in authorized private scope, never public repositories. See section 9 of the canonical management standard for full rules.
