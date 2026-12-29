# Codex 快速上手速查：CLI、IDE 与桌面端

一次只改一件事，按下面的顺序配置。

1. **选入口**：命令行用 CLI，编辑器里用 VS Code / Cursor 扩展，喜欢图形界面用 Mac / Windows 桌面版。
2. **登录**：日常写代码用 ChatGPT 账号登录，消耗套餐额度；API Key 登录按 token 计费，适合脚本和自动化。
3. **接入编辑器**：安装官方 Codex 扩展，打开侧边栏登录。
4. **写项目约定**：在仓库根目录放 `AGENTS.md`，写清测试命令、代码风格和不能动的目录。
5. **选权限**：从 Ask for approval 或 Approve for me 开始，流程稳定后再考虑 Full access。
6. **长任务**：大型迁移、长时间调试可开 Persistent 模式，注意它会用掉更多 token。
7. **多任务并行**：每个任务一个 Git worktree，避免同时改同一批文件。

## 权限模式对照

| 权限模式 | 越界时怎么办 | 沙箱范围 |
| --- | --- | --- |
| Ask for approval | 暂停并询问你 | 当前工作区可写 |
| Approve for me | 交给自动审核，只在可能不安全时询问 | 与 Ask for approval 相同 |
| Full access | 不询问 | 取消沙箱限制 |
| Custom | 按 `config.toml` 定义 | 按配置 |

注意：新的 permission profiles 和旧的 `sandbox_mode` 不能同时写进 `config.toml`。

## 延伸阅读

- [Codex 入门教程大全：安装、登录、权限与排错](https://wildgpt.plus/zh/guides/codex-getting-started-hub/)
- [Codex 怎么安装和登录？CLI 与桌面版教程](https://wildgpt.plus/zh/guides/codex-install-and-sign-in-guide/)
- [VS Code、Cursor 安装 Codex 插件教程](https://wildgpt.plus/zh/guides/codex-vscode-cursor-ide-guide/)
- [ChatGPT Windows 桌面版怎么更新？](https://wildgpt.plus/zh/guides/chatgpt-desktop-windows-update-gpt-6-3/)
- [Codex AGENTS.md 怎么写？位置、优先级和模板](https://wildgpt.plus/zh/guides/codex-agents-md-guide/)
- [Codex Persistent 模式怎么开？长任务教程](https://wildgpt.plus/zh/guides/codex-persistent-mode-gpt-6-3-astra/)
- [Codex 权限模式怎么选？Ask、Approve for me、Full access](https://wildgpt.plus/zh/guides/codex-permission-modes-ask-approve-full-access/)
- [Codex permission profiles 和沙箱怎么配置？](https://wildgpt.plus/zh/guides/codex-permission-profiles-sandbox/)
- [Codex MCP 怎么配置？codex mcp add 和 config.toml](https://wildgpt.plus/zh/guides/codex-mcp-server-setup/)
- [Cursor、Copilot 和 Codex 怎么选？对比指南](https://wildgpt.plus/zh/guides/cursor-copilot-codex-comparison/)
- [Codex 并行任务防冲突：Worktree 实操](https://wildgpt.plus/zh/guides/codex-parallel-worktrees-multi-task-workflow/)

## Codex 额度重置 4 步自查

1. 终端输入 `/status` 查看当前 5 小时和每周剩余额度。
2. 打开网页 `Settings -> Usage` 核对刷新倒计时（含 12 月 28 日假期全员重置状态）。
3. 确认客户端登录邮箱与已开通套餐的账号一致。
4. 确认使用 ChatGPT 账号登录而非 API Key 扣费。

详见：[Codex 额度重置怎么查？剩余额度与刷新时间](https://wildgpt.plus/zh/guides/codex-usage-remaining-check/)

在线版：[Codex 上手速查](https://wildgpt-plus.github.io/codex/) · 开通套餐：[WildGPT 套餐与实时价格](https://wildgpt.plus/zh/#plans)
