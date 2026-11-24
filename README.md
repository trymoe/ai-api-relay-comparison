# AI API 中转站价格对比 · 萌测 TryMoe

Claude、GPT、Gemini、DeepSeek 的 API 中转站怎么比价？这里摘录 13 家服务商、7 个模型的 40 条公开文本报价，输入和输出分开列，每行附采集日期、适用条件和官方来源。更多型号与站点可到萌测查看。

**首版发布于 2026-11-10，最近更新于 2026-11-24。** 价格是采集时的快照，单位为每百万 Token。USD 与 CNY 分开读，API易的人民币数值按该站固定充值兑换比例折算。缓存、工具、多模态和支付费用另计。本仓库与萌测站内价格的采集时间可能不同；具体价格以平台当前价表及账单为准。

[查完整站点与在线估价](https://try.moe/stations) · [按模型查价](https://try.moe/models) · [报价更新动态](https://try.moe/updates) · [付款、最低充值与退款](guides/topup-and-refunds.md)

## 按模型比较公开报价

同一型号可能有不同上游路线或计费档位，表中只列注明的普通文本价格；折扣价格及起价不保证持续。价格不代表已验证模型身份、可用性或实际账单。

### Claude Sonnet 5.5 API 价格

| 站点 | 输入单价 | 输出单价 | 币种 | 计费档位或条件 | 采集日（UTC） | 来源 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [AIHubMix](https://try.moe/station/aihubmix) | 2 | 10 | USD | 基础文本 | 2026-11-24 | [官方报价](https://aihubmix.com/api/v1/models?type=llm) |
| [CometAPI](https://try.moe/station/cometapi) | 1.6 | 8 | USD | 默认按量，已含站方 20% 折扣 | 2026-11-24 | [官方报价](https://www.cometapi.com/models/anthropic/claude-sonnet-5-5/) |
| [DeepInfra](https://try.moe/station/deepinfra) | 2 | 10 | USD | Serverless Standard | 2026-11-24 | [官方报价](https://api.deepinfra.com/models/anthropic/claude-sonnet-5-5) |
| [DigitalOcean Inference](https://try.moe/station/digitalocean) | 2 | 10 | USD | Serverless Standard，预付余额 | 2026-11-24 | [官方报价](https://docs.digitalocean.com/products/inference/details/pricing/) |
| [OhMyGPT](https://try.moe/station/ohmygpt) | 2.2 | 11 | USD | Anthropic 路线；其他路线价格可能不同 | 2026-11-24 | [官方报价](https://www.ohmygpt.com/models/anthropic/claude-sonnet-5-5) |
| [OpenModel](https://try.moe/station/openmodel) | 1.9 | 9.5 | USD | 普通 API，已含 5% 折扣；Claude Code 专属价格另列 | 2026-11-24 | [官方报价](https://www.openmodel.ai/model-pricing/claude-sonnet-5-5) |
| [OpenRouter](https://try.moe/station/openrouter) | 2 | 10 | USD | 公开目录，具体路由可不同 | 2026-11-24 | [官方报价](https://openrouter.ai/api/v1/models) |
| [API易](https://try.moe/station/apiyi) | 14 | 70 | CNY | Default 分组，按站方 1 美元额度 = 7 元折算 | 2026-11-24 | [官方报价](https://docs.apiyi.com/models) |

[查看 Claude Sonnet 5.5 的完整报价与费用估算](https://try.moe/model/claude-sonnet-55)

### Claude Fable 5.2 API 价格

| 站点 | 输入单价 | 输出单价 | 币种 | 计费档位或条件 | 采集日（UTC） | 来源 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [302.AI](https://try.moe/station/302ai) | 8 | 40 | USD | 常规模型 | 2026-11-24 | [官方报价](https://302.ai/) |
| [DigitalOcean Inference](https://try.moe/station/digitalocean) | 8 | 40 | USD | Serverless Standard，预付余额 | 2026-11-24 | [官方报价](https://docs.digitalocean.com/products/inference/details/pricing/) |
| [OpenRouter](https://try.moe/station/openrouter) | 8 | 40 | USD | 普通文本目录价，具体路由可不同 | 2026-11-24 | [官方报价](https://openrouter.ai/api/v1/models) |
| [Vercel AI Gateway](https://try.moe/station/vercel-ai-gateway) | 8 | 40 | USD | 普通全局文本，不含 Fast 或地区专线 | 2026-11-24 | [官方报价](https://ai-gateway.vercel.sh/v1/models) |
| [API易](https://try.moe/station/apiyi) | 56 | 280 | CNY | Default 分组，按 1 美元额度 = 7 元折算 | 2026-11-24 | [官方报价](https://docs.apiyi.com/models) |

[查看 Claude Fable 5.2 的完整报价与费用估算](https://try.moe/model/claude-fable-52)

### GPT-6.2 Sol API 价格

| 站点 | 输入单价 | 输出单价 | 币种 | 计费档位或条件 | 采集日（UTC） | 来源 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [302.AI](https://try.moe/station/302ai) | 2 | 10 | USD | 官网展示起价；具体档位见来源 | 2026-11-24 | [官方报价](https://302.ai/) |
| [DigitalOcean Inference](https://try.moe/station/digitalocean) | 2 | 10 | USD | Standard，单次输入 ≤272,000 Token | 2026-11-24 | [官方报价](https://docs.digitalocean.com/products/inference/details/pricing/) |
| [LLM Gateway](https://try.moe/station/llmgateway) | 2 | 10 | USD | 按量、固定 OpenAI 路由，单次输入 ≤272,000 Token | 2026-11-24 | [官方报价](https://api.llmgateway.io/v1/models) |
| [OpenRouter](https://try.moe/station/openrouter) | 2 | 10 | USD | 公开目录基础档，单次输入 ≤272,000 Token | 2026-11-24 | [官方报价](https://openrouter.ai/api/v1/models) |
| [Vercel AI Gateway](https://try.moe/station/vercel-ai-gateway) | 2 | 10 | USD | 普通全局文本，单次输入 ≤272,000 Token | 2026-11-24 | [官方报价](https://ai-gateway.vercel.sh/v1/models) |
| [API易](https://try.moe/station/apiyi) | 14 | 70 | CNY | Default 基础档，单次输入 ≤272,000 Token；按 1:7 折算 | 2026-11-24 | [官方报价](https://docs.apiyi.com/models) |

上表 DigitalOcean、LLM Gateway、OpenRouter 和 Vercel 的普通档在单次输入超过 272,000 Token 后，输入 / 输出价均为 USD 4 / 15，按对应档计算该请求。API易官网另列长档输入 USD 3，输出按其对应倍率计；实际分组和账单以站方为准。LLM Gateway 的固定路线需指定 `openai/gpt-6.2-sol` 并设置 `X-No-Fallback: true`。

[查看 GPT-6.2 Sol 的完整报价与费用估算](https://try.moe/model/gpt-62-sol)

### GPT-4.1 Mini API 价格

| 站点 | 输入单价 | 输出单价 | 币种 | 计费档位或条件 | 采集日（UTC） | 来源 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [AIHubMix](https://try.moe/station/aihubmix) | 0.4 | 1.6 | USD | 基础文本 | 2026-11-24 | [官方报价](https://aihubmix.com/api/v1/models?type=llm) |
| [CometAPI](https://try.moe/station/cometapi) | 0.32 | 1.28 | USD | 默认按量，已含站方 20% 折扣 | 2026-11-24 | [官方报价](https://www.cometapi.com/models/openai/gpt-4-1-mini/) |
| [LLM Gateway](https://try.moe/station/llmgateway) | 0.4 | 1.6 | USD | 按量，指定 `openai/gpt-4.1-mini` 和 `X-No-Fallback: true` | 2026-11-24 | [官方报价](https://api.llmgateway.io/v1/models) |
| [OpenRouter](https://try.moe/station/openrouter) | 0.4 | 1.6 | USD | 公开目录，具体路由可不同 | 2026-11-24 | [官方报价](https://openrouter.ai/api/v1/models) |
| [API易](https://try.moe/station/apiyi) | 2.8 | 11.2 | CNY | Default 分组，按 1 美元额度 = 7 元折算 | 2026-11-24 | [官方报价](https://docs.apiyi.com/models) |

[查看 GPT-4.1 Mini 的完整报价与费用估算](https://try.moe/model/gpt-41-mini)

### Gemini 4 Neon API 价格

| 站点 | 输入单价 | 输出单价 | 币种 | 计费档位或条件 | 采集日（UTC） | 来源 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [CometAPI](https://try.moe/station/cometapi) | 2.4 | 12 | USD | 默认按量，已含站方 20% 折扣 | 2026-11-24 | [官方报价](https://www.cometapi.com/models/google/gemini-4-neon/) |
| [LLM Gateway](https://try.moe/station/llmgateway) | 3 | 15 | USD | 按量、固定 Google AI Studio 路由 | 2026-11-24 | [官方报价](https://api.llmgateway.io/v1/models) |
| [OpenRouter](https://try.moe/station/openrouter) | 3 | 15 | USD | 普通文本目录价，具体路由可不同 | 2026-11-24 | [官方报价](https://openrouter.ai/api/v1/models) |
| [Vercel AI Gateway](https://try.moe/station/vercel-ai-gateway) | 3 | 15 | USD | 普通全局文本，不含地区专线 | 2026-11-24 | [官方报价](https://ai-gateway.vercel.sh/v1/models) |
| [api14](https://try.moe/station/api14) | 10.5 | 52.5 | USD | 公开目录普通文本价 | 2026-11-24 | [官方报价](https://api14.com/api/v1/models) |
| [API易](https://try.moe/station/apiyi) | 21 | 105 | CNY | Default 分组，按 1 美元额度 = 7 元折算 | 2026-11-24 | [官方报价](https://docs.apiyi.com/models) |

LLM Gateway 的 Google AI Studio 路线需指定 `google-ai-studio/gemini-4-neon` 并设置 `X-No-Fallback: true`。

[查看 Gemini 4 Neon 的完整报价与费用估算](https://try.moe/model/gemini-4-neon)

### Gemini 4 Argon API 价格

| 站点 | 输入单价 | 输出单价 | 币种 | 计费档位或条件 | 采集日（UTC） | 来源 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [302.AI](https://try.moe/station/302ai) | 4 | 10 | USD | 常规模型 | 2026-11-24 | [官方报价](https://302.ai/) |
| [AIHubMix](https://try.moe/station/aihubmix) | 2 | 10 | USD | 基础文本 | 2026-11-24 | [官方报价](https://aihubmix.com/api/v1/models?type=llm) |
| [api14](https://try.moe/station/api14) | 7 | 35 | USD | 公开目录基础文本价 | 2026-11-24 | [官方报价](https://api14.com/api/v1/models) |
| [OpenRouter](https://try.moe/station/openrouter) | 2 | 10 | USD | 公开目录，具体路由可不同 | 2026-11-24 | [官方报价](https://openrouter.ai/api/v1/models) |
| [API易](https://try.moe/station/apiyi) | 14 | 70 | CNY | Default 分组，按 1 美元额度 = 7 元折算 | 2026-11-24 | [官方报价](https://docs.apiyi.com/models) |

[查看 Gemini 4 Argon 的完整报价与费用估算](https://try.moe/model/gemini-4-argon)

### DeepSeek V4.1 Flash API 价格

| 站点 | 输入单价 | 输出单价 | 币种 | 计费档位或条件 | 采集日（UTC） | 来源 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [DeepInfra](https://try.moe/station/deepinfra) | 0.14 | 0.42 | USD | Serverless Standard，FP8，含采集时 30% 优惠，截止未公布 | 2026-11-24 | [官方报价](https://deepinfra.com/deepseek-ai/DeepSeek-V4.1-Flash) |
| [OpenRouter](https://try.moe/station/openrouter) | 0.0498 | 0.1992 | USD | 公开目录快照，具体路由可不同 | 2026-11-24 | [官方报价](https://openrouter.ai/api/v1/models) |
| [Together AI](https://try.moe/station/together) | 0.3 | 1.2 | USD | 全球 Serverless 普通文本 | 2026-11-24 | [官方报价](https://www.together.ai/models/deepseek-v4-1-flash) |
| [api14](https://try.moe/station/api14) | 0.1743 | 0.6972 | USD | 公开目录快照，价格可能随路线变化 | 2026-11-24 | [官方报价](https://api14.com/api/v1/models) |
| [API易](https://try.moe/station/apiyi) | 2.1 | 8.4 | CNY | Default 分组，按 1 美元额度 = 7 元折算 | 2026-11-24 | [官方报价](https://docs.apiyi.com/models) |

[查看 DeepSeek V4.1 Flash 的完整报价与费用估算](https://try.moe/model/deepseek-v41-flash)

本次未在公开页面重新核实 302.AI 常规 Claude Sonnet 5.5 和 CometAPI Gemini 4 Argon 的原报价，暂未列入上表；这不代表已停止提供。

## 按自己的用量算

**文本费用 =（输入 Token × 输入单价 + 输出 Token × 输出单价）÷ 1,000,000。**

例如，按表中 USD 2 / 10 的 Claude Sonnet 5.5 报价，累计 100 万输入和 1 万输出 Token，基础文本费是 **USD 2.10**。如果单次请求跨入长上下文价格档，应按每次请求所在档位分别算。按表中 OpenRouter 的 DeepSeek V4.1 Flash 目录报价，同样用量的基础文本费是 **USD 0.051792**，实际单价随所选线路而变。

## 资料与纠错

- [比较口径](methodology.md)解释汇率、价格分档、监控与模型实测的区别。
- [OpenRouter](stations/openrouter.md)与 [API易](stations/apiyi.md)记录各自的目录、路由或分组和充值规则。
- 欢迎推荐中转站、纠正报价和资料、反馈页面问题。[在 GitHub 提交](https://github.com/trymoe/ai-api-relay-comparison/issues/new/choose) · [在萌测报站或纠错](https://try.moe/submit)

这些数字来自公开报价。判断模型身份、工具兼容性和调用稳定性需要单独验证。
