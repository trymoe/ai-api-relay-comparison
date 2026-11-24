# OpenRouter API 价格与充值规则

OpenRouter 汇总多家模型供应商的接口。比价时先确认 API 型号、供应商路由和服务等级。下表采用官方 `/api/v1/models` 目录的文本单价，具体线路的缓存、工具及文本价格以该线路为准。

## 充值与退款

标准和商业账户的定价页列出支付宝、信用卡、借记卡和 USDC。条款列明每次购买额度最低 USD 5；Standard 和 Business 购买额度时分别收取 5.5% 和 8% 平台费，适用税费另计。符合条件的未用额度可在购买后 24 小时内从 Credits 页面申请退款，平台费与加密货币付款不退。规则核对于 2026-11-24。[官方定价](https://openrouter.ai/pricing) · [服务条款](https://openrouter.ai/terms)

## 文本报价快照

输入与输出分别按每百万 Token 计价。具体路线的价格可能不同。

| 模型 | 输入单价 | 输出单价 | 币种 | 采集日（UTC） | 来源 |
| --- | ---: | ---: | --- | --- | --- |
| Claude Sonnet 5.5 | 2 | 10 | USD | 2026-11-24 | [官方报价](https://openrouter.ai/api/v1/models) |
| Claude Fable 5.2 | 8 | 40 | USD | 2026-11-24 | [官方报价](https://openrouter.ai/api/v1/models) |
| GPT-6.2 Sol | 2 | 10 | USD | 2026-11-24 | [官方报价](https://openrouter.ai/api/v1/models) |
| GPT-4.1 Mini | 0.4 | 1.6 | USD | 2026-11-24 | [官方报价](https://openrouter.ai/api/v1/models) |
| Gemini 4 Neon | 3 | 15 | USD | 2026-11-24 | [官方报价](https://openrouter.ai/api/v1/models) |
| Gemini 4 Argon | 2 | 10 | USD | 2026-11-24 | [官方报价](https://openrouter.ai/api/v1/models) |
| DeepSeek V4.1 Flash | 0.0498 | 0.1992 | USD | 2026-11-24 | [官方报价](https://openrouter.ai/api/v1/models) |

GPT-6.2 Sol 表中为单次输入不超过 272,000 Token 的普通档；超过时，目录输入 / 输出价为 USD 4 / 15，按该次请求所在档位计。缓存、工具、其他模态和充值费用另计。

[查看萌测完整站点资料](https://try.moe/station/openrouter) · [返回横向比价](../README.md)
