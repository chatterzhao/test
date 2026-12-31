# Agent 开发规范

## 通道分工
- 代码修改、跑 lint/单测/类型检查、失败修复：使用 mcp-github-codespace（Codespace Bridge）在真实工作树中完成，直到测试全绿。
- 构建产物 / 打包 / 部署 / 最终 CI 结论：走官方 GitHub MCP 触发并读取 GitHub Actions；不在 Codespace 中构建发布产物，避免污染工作树。Actions 失败时先用 GitHub MCP 读日志，再用本 MCP 在 Codespace 复现修复，最后 push 让 Actions 重跑。
- 提交、推送、开 PR：只在测试全绿且 diff 复核后，使用官方 GitHub MCP 执行；不要通过 Bridge 提交或推送。
- Bridge 不可用（Codespace 休眠/销毁）时：降级为 GitHub MCP + Actions，明确告知用户未做本地验证。

## 本项目验证命令
- 安装依赖：无需（本仓库无 `package.json` 与第三方依赖）
- 单元测试：无测试脚本；用 `codespace.test` 运行实际命令并核对退出码（例如 `argv: ["node", "-e", "process.exit(0)"]`）
- Lint / 类型检查：无（本仓库仅文本与 Markdown 配置，用 `codespace.diff` 与 `codespace.git_status` 复核即可）
- 构建与部署：无构建产物，也无 GitHub Actions 工作流；改动经复核后由官方 GitHub MCP 提交

## 工作区与边界
- Bridge 的 CODESPACE_WORKSPACES 只指向本仓库绝对路径，不得请求扩大白名单。
- 非零退出码必须先修复再继续，不得忽略失败直接交付。
- 交付前运行 `codespace.diff` 与 `codespace.git_status`，确认改动范围；不要自动提交或推送。
- 命令输出被截断时缩小命令范围，不要要求提高上限。
