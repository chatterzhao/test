# Agent 工作规范

## 双 MCP 职责与协作原则

- **mcp-github-codespace（Codespace Bridge）负责快速开发反馈**：连接允许访问的 Codespace 工作区，读取和搜索代码，编辑文件，执行 lint、单元测试、类型检查及针对性验证；遇到失败时读取完整错误输出、修复并重跑，形成秒级或短周期的改测闭环。
- **官方 GitHub MCP 负责 GitHub 仓库操作**：读取仓库、分支、文件、提交、PR 和 Actions 信息；创建分支与提交、推送变更、创建或更新 PR，以及在满足合并条件后合并 PR。
- **GitHub Actions 负责托管 CI 与最终验证结论**：通过官方 GitHub MCP 查询工作流运行、检查状态、作业和日志。Codespace 测试通过只代表工作区内验证通过，不等同于 GitHub Actions 通过。
- 两个 MCP 分工互补，不互相替代。不得通过 Codespace Bridge 执行提交或推送；不得把 GitHub API 写入操作当作 Codespace 工作区内测试。

## 标准双 MCP 闭环

1. **确认工作区**：先调用 `codespace.status`，确认 Bridge 已连接且目标目录位于允许的工作区路径内；随后调用 `codespace.git_status`，记录分支及已有暂存、未暂存和未跟踪改动。不得覆盖或混入无关改动。
2. **理解目标**：使用 `codespace.read_file`、`codespace.search` 等读取相关文件；必要时通过官方 GitHub MCP 对照远端分支、文件和提交，确认两侧内容一致或明确差异。
3. **快速改测**：使用 `codespace.edit_file` 或 `codespace.apply_patch` 修改工作区文件；补丁优先以 `dry_run: true` 校验。通过 `codespace.test` 执行针对性测试，检查真实 `exitCode`、`stdout`、`stderr`、超时和截断标记。非零退出码视为失败，读取输出、修复并重跑，直至通过；不得仅凭命令已启动就宣称成功。
4. **复核工作区**：测试通过后调用 `codespace.diff` 和 `codespace.git_status`，检查完整改动及文件范围。输出被截断时缩小检查范围，不得要求放宽输出限制。确认待提交内容与已验证内容一致。
5. **通过官方 GitHub MCP 提交推送**：使用官方 GitHub MCP 在目标仓库创建工作分支，并将已复核的变更提交到该分支。提交内容必须与 Codespace 验证的内容一致；不要使用 Bridge 的 Git 写命令。若工作区与远端存在差异，先核对并解决差异，再创建提交。
6. **创建 PR 并检查 Actions**：使用官方 GitHub MCP 创建 PR，目标分支和变更范围须明确。通过官方 GitHub MCP 查询 PR 对应提交的 GitHub Actions 运行状态；如工作流尚未启动，等待其产生结果后再判断。检查所有必需检查项及相关作业结果，不以 Codespace 测试替代 CI。
7. **处理 CI 失败**：使用官方 GitHub MCP 获取失败作业和日志，定位失败原因；回到 Codespace 复现、修复并重新执行工作区内测试，复核 diff 后再通过官方 GitHub MCP 更新分支。等待对应 Actions 重新运行并确认结果。
8. **合并与收尾**：只有在变更审查完成、必需的 Actions 检查通过且 PR 满足仓库保护规则时，才通过官方 GitHub MCP 合并 PR。合并后再次读取 PR 和目标分支信息，确认合并状态及最终提交 SHA。

## GitHub Actions 与仓库配置

- 有适用的 GitHub Actions 工作流时，以 PR 对应提交的必需检查结果作为托管 CI 结论；使用官方 GitHub MCP 查询运行、作业和日志。
- 若仓库没有配置适用的 Actions 工作流，或 PR 没有产生对应运行，不得声称 CI 已通过。应明确说明缺少工作流或运行记录，并以 Codespace 工作区内验证结果单独报告。
- 构建、打包、发布和部署等托管任务由 GitHub Actions 执行；只有构建是 Codespace 测试的必要前置条件时，才在工作区执行，并明确标注为工作区内验证，不视为最终 CI 或发布结果。
- Actions 失败时，先通过官方 GitHub MCP 查看日志，再使用 Codespace Bridge 复现和修复；修复提交通过官方 GitHub MCP 推送，随后检查新提交对应的 Actions 结果。

## 仓库验证约定

- 依赖安装：无需安装第三方依赖；仓库没有 `package.json`。
- 单元测试：没有配置单元测试脚本。使用 `codespace.test` 执行与改动相关的轻量验证，并核对真实退出码及输出。
- Lint / 类型检查：没有专用脚本；仓库内容以文本和 Markdown 配置为主，使用 `codespace.diff`、`codespace.git_status` 复核变更。
- 构建与部署：没有需要生成的构建产物。未发现适用的 GitHub Actions 工作流或 push 事件运行记录；PR 阶段仍须通过官方 GitHub MCP 查询 Actions 运行及必需检查。没有运行记录时不得报告 CI 通过。

## 工作区、安全与边界

- Bridge 只能访问 `CODESPACE_WORKSPACES` 白名单内的绝对路径。所有文件操作必须限定在已授权工作区；不得请求扩大白名单或挂载整个 `/workspaces`。
- Codespace 休眠、隧道断开或 Bridge 状态异常时，不得声称完成工作区内验证。可继续使用官方 GitHub MCP 与 Actions 处理仓库操作和托管验证，并明确说明工作区内验证未执行。
- Bridge 的 Git 写操作受到保护，且不提供提交、推送所需的 GitHub 写凭据。提交、推送、创建 PR 和合并 PR 一律使用官方 GitHub MCP。
- 不得覆盖已有的用户改动，不得把构建缓存或发布产物留在工作区污染 diff。
- 命令受超时和输出长度限制。超时、非零退出码、输出截断均须如实报告；必要时拆分命令或缩小输出范围。
- 交付记录应分别列出 Codespace 工作区内测试结果、GitHub Actions 结果、提交 SHA、PR 地址及合并状态；没有取得的结果标记为未执行或未确认，不得推断为通过。
