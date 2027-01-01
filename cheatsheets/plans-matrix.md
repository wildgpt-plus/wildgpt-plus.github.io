# ChatGPT 套餐与 Codex 额度选型速查表

按用途和用量选套餐：先确定主要做什么，再看额度是否经常触顶。价格来自 [WildGPT 套餐页](https://wildgpt.plus/zh/#plans)，核对日期 2026-12-31。

| 套餐 | WildGPT 价格 | 适合谁 | 选型要点 |
| --- | --- | --- | --- |
| ChatGPT Go | ¥69/月 | 日常问答、写作，偶尔做图 | 官方 $8/月；不含 GPT-6.3 Astra，无「先思考再出图」 |
| ChatGPT Plus | ¥139/月 | 经常写作、做图，开始用 Codex | 官方 $20/月；含 GPT-6.3 Astra、Codex 与先思考再出图 |
| ChatGPT Plus 年卡 | ¥1569/年 | 确定长期使用 Plus | 一次开通一年 |
| ChatGPT Pro 100 | ¥699/月 | Plus 额度经常不够 | Pro 目前没有 5 小时限制 |
| ChatGPT Pro 200 | ¥1279/月 | 每天长时间跑 Codex | 用量档位高于 Pro 100 |
| ChatGPT Pro 500 | ¥3299/月 | 重度开发、长时间 Persistent 任务 | 最高用量档位 |

## 额度判断要点

- 「3 倍用量」指同一套餐下 GPT-6.3 Astra 的包含用量约为 GPT-6.2 Astra 的 3 倍，不是套餐总额度翻倍。
- Codex 用 ChatGPT 账号登录时消耗套餐额度；用 API Key 登录时按 token 从 API 余额扣费。
- 估算 Codex 消耗时不要只看总 token：缓存命中、272K 长上下文阈值和 Fast 模式都会明显改变消耗。
- **Codex 额度重置了吗？4 步确认**（含 12 月 28 日假期全员重置核对）：① 终端输入 `/status` 看剩余百分比；② 网页 Settings → Usage 核对 5 小时与每周刷新倒计时；③ 确认登录邮箱和当前套餐一致；④ 确认不是用 API Key 登录。详见 [Codex 额度重置怎么查](https://wildgpt.plus/zh/guides/codex-usage-remaining-check/)。
- **Plus 多少钱一个月？** 官方 $20/月（Go $8/月，Pro $100/$200/$500）；WildGPT 人民币价 Go ¥69/月、Plus ¥139/月（年卡 ¥1569）、Pro 100 ¥699/月起。详见 [ChatGPT Plus 多少钱？Go、Pro 价格对比](https://wildgpt.plus/zh/guides/chatgpt-plus-monthly-cost-go-pro-guide/)。

## 延伸阅读

- [ChatGPT Go 和 Plus 区别：价格额度怎么选](https://wildgpt.plus/zh/guides/chatgpt-go-vs-plus-images-2-6/)
- [ChatGPT Plus 多少钱？Go、Pro 价格对比](https://wildgpt.plus/zh/guides/chatgpt-plus-monthly-cost-go-pro-guide/)
- [ChatGPT Plus 和 Pro 区别：价格用量对照](https://wildgpt.plus/zh/guides/chatgpt-plus-vs-pro-usage-price-choice/)
- [ChatGPT Plus 升级 Pro：按付款渠道选升档方式](https://wildgpt.plus/zh/guides/chatgpt-plus-upgrade-pro-billing-channel-guide/)
- [ChatGPT Plus 额度够用吗？GPT-6.3 用量详解](https://wildgpt.plus/zh/guides/chatgpt-plus-gpt-6-3-astra-usage/)
- [ChatGPT Pro 送的 API 额度能用在 Codex 吗](https://wildgpt.plus/zh/guides/chatgpt-pro-api-credits-codex/)
- [Codex 用 API Key 计费吗？和订阅登录区别](https://wildgpt.plus/zh/guides/codex-api-key-billing/)
- [Codex 额度重置怎么查？剩余额度与刷新时间](https://wildgpt.plus/zh/guides/codex-usage-remaining-check/)
- [Codex 额度按 Token 怎么算？缓存与模型分工](https://wildgpt.plus/zh/guides/codex-pro-token-estimation-model-routing-guide/)
- [ChatGPT Chat 和 Work 合并了？区别与额度](https://wildgpt.plus/zh/guides/chatgpt-chat-work-tabs-merge/)

在线版：[套餐与额度选型速查](https://wildgpt-plus.github.io/plans/) · [Pro 100/200/500 实时对照中心](https://wildgpt.plus/zh/pro-compare/) · [Codex 额度估算器](https://wildgpt.plus/zh/codex-quota/) · [实时 prices.json](https://wildgpt.plus/prices.json) · [WildGPT 官网](https://wildgpt.plus/zh/)
- [ChatGPT Dots 日常怎么用？Plus 额度怎么算](https://wildgpt.plus/zh/guides/chatgpt-dots-plus-worldwide-setup/)
- [ChatGPT Pro 100 / 200 / 500 怎么选？2027 Codex 额度决策指南](https://wildgpt.plus/zh/guides/chatgpt-pro-100-vs-200-vs-500-codex-decision-guide/)
