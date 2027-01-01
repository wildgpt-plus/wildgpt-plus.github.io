# GPT-6.3 Astra 工作流精选：推理档位与提示词

## 推理档位怎么选

| 推理档位 | 适合的任务 | 消耗 |
| --- | --- | --- |
| low | 改名、格式化、简单问答、批量小改动 | 最少 |
| medium（默认） | 日常写代码、补功能、常规修 Bug | 适中 |
| high | 跨文件排查、复杂逻辑修改、代码审查 | 较多 |
| xhigh / max | 难复现的 Bug、需要深入推理的设计问题 | 最多 |

档位不是越高越好。先用同一批任务对比通过率和消耗，再决定默认档。

## 任务说明三段式

| 要素 | 写什么 | 示例 |
| --- | --- | --- |
| 结果 | 要得到什么 | 「登录页在手机宽度下不再横向滚动」 |
| 约束 | 必须用的工具、不能改的地方 | 「不新增依赖，不改接口返回结构」 |
| 验证 | 用什么证明做完了 | 「npm test 全部通过，并附 375px 宽度截图」 |

## 延伸阅读

- [GPT-6.3 Astra 发布：新功能、可用套餐和 3 倍用量](https://wildgpt.plus/zh/guides/gpt-6-3-astra-release/)
- [GPT-6.3 Astra 评测：跑分、价格与推理档位](https://wildgpt.plus/zh/guides/gpt-6-3-astra-review-benchmarks/)
- [GPT-6.3 Astra 推理档位怎么选？](https://wildgpt.plus/zh/guides/gpt-6-3-astra-reasoning-effort-coding-cost-guide/)
- [Codex 提示词怎么写？GPT-6.3 时间要求、推理强度和完成标准](https://wildgpt.plus/zh/guides/codex-gpt-6-3-prompt-time-effort/)
- [ChatGPT Work 提示词：做表格和幻灯片的 3 个模板](https://wildgpt.plus/zh/guides/chatgpt-work-prompts-spreadsheet-slides/)
- [GPT-6.3 Astra 感觉变笨怎么办？提示词提效](https://wildgpt.plus/zh/guides/gpt-6-3-astra-feels-worse-prompt-guide/)
- [ChatGPT Skydive 桌面声控怎么用](https://wildgpt.plus/zh/guides/chatgpt-skydive-voice-desktop-control-guide/)

- [GPT-6.3 Astra 长任务越写越差怎么办？分步执行与 PLAN.md 锚定](https://wildgpt.plus/zh/guides/gpt-6-3-astra-long-plan-quality-drop-step-by-step-fix/)

在线版：[GPT-6.3 工作流精选](https://wildgpt-plus.github.io/workflows/) · [WildGPT 全部指南](https://wildgpt.plus/zh/guides/)
