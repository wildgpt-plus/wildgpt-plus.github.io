# ChatGPT 与 Codex 开发者速查与排错精选

在线站点：<https://wildgpt-plus.github.io/>

这是 [WildGPT](https://wildgpt.plus/zh/)（ChatGPT Pro / Codex 额度与套餐决策站）的开发者速查站。实时报价与工具直达：[Pro 100/200/500 实时对照中心](https://wildgpt.plus/zh/pro-compare/) · [Codex 额度重置与套餐估算器](https://wildgpt.plus/zh/codex-quota/) · [实时 prices.json](https://wildgpt.plus/prices.json)。它不是官网文章的逐篇摘要，而是从 WildGPT 指南中精选 35 篇高搜索意图的内容，按开发者实际遇到的场景重新整理成对照表、上手顺序和报错索引。

## 四个速查分区

| 分区 | 在线页面 | Markdown 速查表 | 内容 |
| --- | --- | --- | --- |
| 套餐与额度选型 | [plans](https://wildgpt-plus.github.io/plans/) | [plans-matrix.md](cheatsheets/plans-matrix.md) | ChatGPT Go、Plus、年卡、Pro 100/200/500 价格与适用场景，Codex 额度计算要点 |
| Codex 上手与实战 | [codex](https://wildgpt-plus.github.io/codex/) | [codex-quickstart.md](cheatsheets/codex-quickstart.md) | CLI、VS Code、Cursor、桌面版上手顺序，AGENTS.md，权限模式，Persistent 长任务 |
| 高频报错速查 | [errors](https://wildgpt-plus.github.io/errors/) | [error-codes-index.md](cheatsheets/error-codes-index.md) | token_exchange_failed、429、insufficient_quota、内容无法显示、卡顿闪退、API 扣费与限流 |
| GPT-6.3 工作流 | [workflows](https://wildgpt-plus.github.io/workflows/) | [gpt-workflows.md](cheatsheets/gpt-workflows.md) | GPT-6.3 Astra 用量变化、推理档位选择、任务说明写法 |

另外，[指南速查卡片](https://wildgpt-plus.github.io/guides/) 保留了此前已发布的 `/guides/<slug>/` 地址，每张卡片给出一句话要点并链接到 WildGPT 官网原文。

## 近期精选更新

- [ChatGPT Pro 100 / 200 / 500 怎么选？2027 Codex 额度与套餐决策指南](https://wildgpt.plus/zh/guides/chatgpt-pro-100-vs-200-vs-500-codex-decision-guide/)（[速查卡片](https://wildgpt-plus.github.io/guides/chatgpt-pro-100-vs-200-vs-500-codex-decision-guide/)）
- [GPT-6.3 Astra 长任务越写越差怎么办？超 200k 上下文拆步执行与文件锚定法](https://wildgpt.plus/zh/guides/gpt-6-3-astra-long-plan-quality-drop-step-by-step-fix/)（[速查卡片](https://wildgpt-plus.github.io/guides/gpt-6-3-astra-long-plan-quality-drop-step-by-step-fix/)）
- [Codex 应用关闭分析仍上传 Git diff？受影响版本自查、清理快照与 .env 防护指南](https://wildgpt.plus/zh/guides/codex-app-git-diff-privacy-bug-env-check-fix/)（[速查卡片](https://wildgpt-plus.github.io/guides/codex-app-git-diff-privacy-bug-env-check-fix/)）

- [GPT-6.3 Astra 感觉变笨怎么办？先查档位再改提示词](https://wildgpt.plus/zh/guides/gpt-6-3-astra-feels-worse-prompt-guide/)（[速查卡片](https://wildgpt-plus.github.io/guides/gpt-6-3-astra-feels-worse-prompt-guide/)）
- [Codex 需要开 TUN 模式吗？频繁重新连接怎么排查](https://wildgpt.plus/zh/guides/codex-tun-mode-vs-system-proxy-reconnect-fix/)（[速查卡片](https://wildgpt-plus.github.io/guides/codex-tun-mode-vs-system-proxy-reconnect-fix/)）
- [ChatGPT Skydive 桌面声控怎么用？语音操作电脑速查](https://wildgpt.plus/zh/guides/chatgpt-skydive-voice-desktop-control-guide/)（[速查卡片](https://wildgpt-plus.github.io/guides/chatgpt-skydive-voice-desktop-control-guide/)）
- [ChatGPT Dots 日常怎么用？Plus 额度怎么算](https://wildgpt.plus/zh/guides/chatgpt-dots-plus-worldwide-setup/)（[速查卡片](https://wildgpt-plus.github.io/guides/chatgpt-dots-plus-worldwide-setup/)）

- [ChatGPT Plus 多少钱？Go、Pro 价格对比](https://wildgpt.plus/zh/guides/chatgpt-plus-monthly-cost-go-pro-guide/)（[速查卡片](https://wildgpt-plus.github.io/guides/chatgpt-plus-monthly-cost-go-pro-guide/)）
- [ChatGPT Plus 和 Pro 区别：价格用量对照](https://wildgpt.plus/zh/guides/chatgpt-plus-vs-pro-usage-price-choice/)（[速查卡片](https://wildgpt-plus.github.io/guides/chatgpt-plus-vs-pro-usage-price-choice/)）
- [ChatGPT Plus 升级 Pro：按付款渠道选升档方式](https://wildgpt.plus/zh/guides/chatgpt-plus-upgrade-pro-billing-channel-guide/)（[速查卡片](https://wildgpt-plus.github.io/guides/chatgpt-plus-upgrade-pro-billing-channel-guide/)）
- [ChatGPT Go 和 Plus 区别：价格额度怎么选](https://wildgpt.plus/zh/guides/chatgpt-go-vs-plus-images-2-6/)
- [Codex 额度重置怎么查？剩余额度与刷新时间](https://wildgpt.plus/zh/guides/codex-usage-remaining-check/)

## 常用入口

- WildGPT 官网：<https://wildgpt.plus/zh/>
- 套餐与实时价格：<https://wildgpt.plus/zh/#plans>
- 全部使用指南：<https://wildgpt.plus/zh/guides/>

WildGPT 支持支付宝、微信付款，直充本人账户，订单进度随时可查，订阅期内有售后质保。

## 站点结构

- 纯静态 HTML + CSS，无需构建；仓库根目录有 `.nojekyll`，GitHub Pages 直接发布 `main` 分支根目录。
- `sitemap.xml` 与 `robots.txt` 用于搜索引擎收录。
- 每个专题页都有独立标题、描述、canonical、Open Graph 和 JSON-LD 结构化数据。
