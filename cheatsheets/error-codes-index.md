# ChatGPT 与 Codex 高频报错速查表

先抄下错误码或报错原文，在表里找到对应行，再打开完整排查指南。

| 报错 / 现象 | 出现位置 | 先做什么 | 完整排查 |
| --- | --- | --- | --- |
| `token_exchange_failed` | Codex 登录 | 换稳定网络节点；仍失败改用设备码登录 | [token_exchange_failed 修复](https://wildgpt.plus/zh/guides/codex-login-token-exchange-failed-fix/) |
| 429 / `insufficient_quota` | OpenAI API | 不要循环重试，检查余额和花费上限 | [OpenAI API 429 报错怎么解决](https://wildgpt.plus/zh/guides/openai-api-error-codes-fix/) |
| 429 / `rate_limit_exceeded` | OpenAI API | 按 Retry-After 等待后重试，或降低并发 | [OpenAI API 速率限制](https://wildgpt.plus/zh/guides/openai-api-rate-limits-usage-tiers/) |
| `credit_balance_exhausted` | OpenAI API | 余额归零，先补充余额再设预算 | [credit_balance_exhausted 怎么办](https://wildgpt.plus/zh/guides/openai-api-credit-balance-exhausted-fix/) |
| `context_length_exceeded` | OpenAI API | 不是额度问题，删减输入或总结后开新会话 | [context_length_exceeded 怎么解决](https://wildgpt.plus/zh/guides/openai-api-context-length-exceeded-fix/) |
| 内容无法显示 | Codex | 收窄任务范围，只给必要上下文，精简 AGENTS.md | [内容无法显示怎么办](https://wildgpt.plus/zh/guides/codex-content-cant-be-shown-fix/) |
| 卡顿 / 加载慢 | Codex 桌面版 | 先分清单个会话还是整个应用 | [Codex 卡顿、加载慢怎么办](https://wildgpt.plus/zh/guides/codex-app-slow-freezing-fix/) |
| Mac 打开就闪退 | Codex 桌面版 | 换成静态壁纸，检查多桌面设置 | [Codex Mac 桌面版闪退](https://wildgpt.plus/zh/guides/codex-desktop-mac-crash-on-launch-fix/) |
| 关闭分析仍上传 Git diff | Codex 桌面端 | 升级最新版、清理 turn-diff-snapshots 并核查 .env 密钥 | [Codex Git diff 自查与防护](https://wildgpt.plus/zh/guides/codex-app-git-diff-privacy-bug-env-check-fix/) |
| 正在重新连接 | Codex | 不必强开 TUN；改用系统代理或终端环境变量代理 | [Codex TUN 与重新连接排查](https://wildgpt.plus/zh/guides/codex-tun-mode-vs-system-proxy-reconnect-fix/) |
| 连不上 / 流式中断 | Codex | 先看服务状态，再查代理、防火墙和 TLS 检查 | [WebSocket 和代理排查](https://wildgpt.plus/zh/guides/codex-websocket-streaming-blocked-fix/) |
| 发不出消息 | ChatGPT | 先看官方状态页，再查账号和网络 | [ChatGPT 故障发不出消息](https://wildgpt.plus/zh/guides/chatgpt-paid-plans-errors-nov-4/) |
| 付款失败 / 卡被拒 | OpenAI API 账单 | 分清卡被拒还是额度用完，与 ChatGPT 套餐结账无关 | [OpenAI API 付款失败](https://wildgpt.plus/zh/guides/openai-api-billing-payment-failed/) |

更多错误码：[OpenAI API 和 Codex 报错汇总](https://wildgpt.plus/zh/guides/openai-api-codex-errors-hub/)

在线版：[报错速查表](https://wildgpt-plus.github.io/errors/) · [WildGPT 官网](https://wildgpt.plus/zh/)
