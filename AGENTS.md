# Agent 工作规范

## 双 MCP 职责与协作原则

- **mcp-github-codespace（Codespace Bridge）负责快速开发反馈**：连接允许访问的 Codespace 工作区，读取和搜索代码，编辑文件，执行 lint、单元测试、类型检查及针对性验证；遇到失败时读取完整错误输出、修复并重跑，形成秒级或短周期的改测闭环。
- **官方 GitHub MCP 负责 GitHub 仓库操作**：读取仓库、分支、文件、提交、PR 和 Actions 信息；创建分支与提交、推送变更、创建或更新 PR，以及在满足合并条件后合并 PR。
- **GitHub Actions 负责托管 CI 与最终验证结论**：通过官方 GitHub MCP 查询工作流运行、检查状态、作业和日志。Codespace 测试通过只代表工作区内验证通过，不等同于 GitHub Actions 通过。
- 两个 MCP 分工互补，不互相替代。不得通过 Codespace Bridge 执行提交或推送；不得把 GitHub API 写入操作当作 Codespace 工作区内测试。

## 标准双 MCP 闭环

1. **确认工作区**：先调用 `codespace.status`，确认 Bridge 已连接且目标目录位于允许的工作区路径内；随后调用 `codespace.git_status`，记录分支及已有暂存、未暂存和未跟踪改动。不得覆盖或混入无关改动。
2. **读取目标文件**：调用 `codespace.read_file` 读取目标文件完整内容。修改前检查文件是否存在已有改动，并与 GitHub 目标分支上的版本核对；存在差异时先明确差异及处理方式。
3. **写入完整内容**：需要整体更新时使用 `codespace.write_file` 写入完整 UTF-8 文件内容；局部修改优先使用 `codespace.edit_file`，多处修改可使用 `codespace.apply_patch`。不得覆盖未经核对的用户改动。
4. **执行工作区检查**：使用 `codespace.test` 执行针对性只读检查或测试，核对真实 `exitCode`、`stdout`、`stderr`、超时和截断标记。非零退出码视为失败，读取输出、修复并重跑，直至通过；不得仅凭命令已启动就宣称成功。
5. **复核完整差异**：调用 `codespace.diff` 和 `codespace.git_status`，检查完整改动及文件范围。输出被截断时缩小检查范围，不得要求放宽输出限制。确认待提交内容与已验证内容一致。
6. **通过官方 GitHub MCP 创建分支并提交推送**：使用官方 GitHub MCP 基于指定目标分支创建工作分支，再将已复核的完整文件内容提交到该分支。提交内容必须与 Codespace 验证的内容一致。不得使用 Bridge 的 Git 写命令执行 commit、push。
7. **创建 PR 并检查 Actions**：使用官方 GitHub MCP 创建 PR，明确目标分支和变更范围。通过官方 GitHub MCP 查询 PR 对应提交的 GitHub Actions 运行状态；如工作流尚未启动，等待其产生结果后再判断。检查所有必需检查项及相关作业结果，不以 Codespace 测试替代 CI。
8. **处理 CI 失败**：使用官方 GitHub MCP 获取失败作业和日志，定位失败原因；回到 Codespace 复现、修复并重新执行工作区内测试，复核 diff 后再通过官方 GitHub MCP 更新分支。等待对应 Actions 重新运行并确认结果。
9. **合并与收尾**：只有在变更审查完成、必需的 Actions 检查通过且 PR 满足仓库保护规则时，才通过官方 GitHub MCP 合并 PR。合并后再次读取 PR 和目标分支文件，确认合并状态、最终提交 SHA 及文件内容。

## 两个通道的工具调用顺序

### Codespace MCP

- `codespace.status`：确认 Bridge 连接、工作区白名单和工作区状态。
- `codespace.git_status`：确认分支、暂存、未暂存及未跟踪文件，识别已有改动。
- `codespace.read_file`：读取 `/workspaces/<repo>/...` 中的目标文件。
- `codespace.write_file`：写入更新后的完整文件内容；该操作只修改工作区，不创建 Git commit。
- `codespace.test`：执行只读检查或针对性测试，保留真实退出码和标准输出、错误输出。
- `codespace.diff`：复核完整差异；必要时再次调用 `codespace.git_status` 确认改动范围。

Bridge 不执行 `git add`、`git commit`、`git push`，也不负责创建或合并 PR。

### 官方 GitHub MCP

- `create_branch`：基于目标分支或明确的 commit SHA 创建工作分支。
- `fetch_file`：读取目标分支文件并取得更新所需的 blob SHA。
- `update_file`：将已通过工作区检查的完整文件内容提交到指定分支；按顺序写入，不并行更新同一路径。
- `fetch_file`：回读分支文件，确认远端内容与工作区验证版本一致。
- `create_pull_request`：创建指向目标分支的 PR。
- `fetch_commit_workflow_runs`、`get_commit_combined_status`：检查 Actions 运行和提交状态。
- `get_pr_info`：确认 PR 状态、可合并状态及合并信息。
- `merge_pull_request`：在满足审查、CI 和保护规则后合并 PR。
- 合并后再次调用 `get_pr_info` 和 `fetch_file`，确认 PR 已合并且目标分支文件内容正确。

工具名称以已连接 MCP 实际公开的工具为准；若工具不可用、权限不足或返回错误，必须报告真实情况，不得把计划调用写成已执行。

## GitHub Actions 与仓库配置

- 有适用的 GitHub Actions 工作流时，以 PR 对应提交的必需检查结果作为托管 CI 结论；使用官方 GitHub MCP 查询运行、作业和日志。
- 若仓库没有配置适用的 Actions 工作流，或 PR 没有产生对应运行，不得声称 CI 已通过。应明确说明缺少工作流或运行记录，并以 Codespace 工作区内验证结果单独报告。
- 构建、打包、发布和部署等托管任务由 GitHub Actions 执行；只有构建是 Codespace 测试的必要前置条件时，才在工作区执行，并明确标注为工作区内验证，不视为最终 CI 或发布结果。
- Actions 失败时，先通过官方 GitHub MCP 查看日志，再使用 Codespace Bridge 复现和修复；修复提交通过官方 GitHub MCP 推送，随后检查新提交对应的 Actions 结果。

## 仓库验证约定

- 依赖安装：无需安装第三方依赖；仓库没有 `package.json`。
- 单元测试：没有配置单元测试脚本。使用 `codespace.test` 执行与改动相关的轻量验证，并核对真实退出码及输出。
- Lint / 类型检查：没有专用脚本；仓库内容以文本和 Markdown 配置为主，使用 `codespace.diff`、`codespace.git_status` 复核变更。
- GitHub Actions：`.github/workflows/validate-agents.yml` 在涉及 `AGENTS.md` 的 PR 和推送到 `main` 时运行，检查必需规范并拒绝模板提示和自指表达；最终结论以实际 Actions 运行记录为准。

## 工作区、安全与边界

- Bridge 只能访问 `CODESPACE_WORKSPACES` 白名单内的绝对路径。所有文件操作必须限定在已授权工作区；不得请求扩大白名单或挂载整个 `/workspaces`。
- Codespace 休眠、隧道断开或 Bridge 状态异常时，不得声称完成工作区内验证。可继续使用官方 GitHub MCP 与 Actions 处理仓库操作和托管验证，并明确说明工作区内验证未执行。
- Bridge 的 Git 写操作受到保护，且不提供提交、推送所需的 GitHub 写凭据。提交、推送、创建 PR 和合并 PR 一律使用官方 GitHub MCP。
- 不得覆盖已有的用户改动，不得把构建缓存或发布产物留在工作区污染 diff。
- **工作区不干净时的处理**：先保存并检查 `git_status` 与完整 `diff`，逐个文件区分用户改动、任务改动和远端已合并内容；禁止直接执行 `git reset --hard`、`git clean -fd` 或覆盖式写入。若工作区文件与目标远端分支逐字节一致、但相对本地 HEAD 仍显示修改，应记录为工作区基线落后/快照未同步，不得误报为用户未提交改动；Bridge Git 写保护开启时不得绕过保护强制清理，应请求刷新/重建工作区，或保留并明确报告状态。只有确认某项改动属于该任务且已安全提交到远端后，才考虑清理该项工作区差异。
- 命令受超时和输出长度限制。超时、非零退出码、输出截断均须如实报告；必要时拆分命令或缩小输出范围。
- 交付记录应分别列出 Codespace 工作区内测试结果、GitHub Actions 结果、提交 SHA、PR 地址及合并状态；没有取得的结果标记为未执行或未确认，不得推断为通过。
