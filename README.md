# test

用于验证 `mcp-github-codespace` 远程开发闭环的目标仓库。

## 准备初始环境

GitHub 空仓库无法创建 Codespace，本仓库保留初始提交（`.gitignore`、`README.md`、`AGENTS.md`）作为 Codespace 的初始环境。

创建 Codespace 后，在终端执行网关提供的一行命令启动 MCP Bridge 与 named tunnel（详见 `mcp-github-codespace` 的 `docs/USAGE.md`）：

```bash
curl -fsSL https://dev-<custom_domain>/bootstrap.sh | bash
```
