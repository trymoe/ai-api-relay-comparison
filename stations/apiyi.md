# API易价格与充值规则

API易按模型和令牌分组发布报价。下面采用 Default 分组，人民币单价按站方公布的 1 美元额度 = 7 元人民币换算。赠送额度、充值优惠和其他分组可能改变实付成本。[官方兑换说明](https://docs.apiyi.com/faq/rmb-to-computing-power)

## 充值与退款

官方文档列出微信支付、支付宝、USDT 和 Stripe 外币信用卡自助充值，也有联系客服的人工充值方式。Stripe 单笔 USD 50 起，其他支付方式的文档门槛为 USD 5。符合条件的未用余额可在充值后 30 天内申请原路退回；赠送部分、渠道手续费和中国大陆已开票限制见条款。规则核对于 2026-11-24。[官方支付方式](https://docs.apiyi.com/faq/payment-methods) · [退款规则](https://docs.apiyi.com/faq/refund-policy)

## 文本报价快照

输入与输出分别按每百万 Token 计价，CNY 按上述人民币充值比例折算。

| 模型 | 输入单价 | 输出单价 | 币种 | 采集日（UTC） | 来源 |
| --- | ---: | ---: | --- | --- | --- |
| Claude Sonnet 5.5 | 14 | 70 | CNY | 2026-11-24 | [官方报价](https://docs.apiyi.com/models) |
| Claude Fable 5.2 | 56 | 280 | CNY | 2026-11-24 | [官方报价](https://docs.apiyi.com/models) |
| GPT-6.2 Sol | 14 | 70 | CNY | 2026-11-24 | [官方报价](https://docs.apiyi.com/models) |
| GPT-4.1 Mini | 2.8 | 11.2 | CNY | 2026-11-24 | [官方报价](https://docs.apiyi.com/models) |
| Gemini 4 Neon | 21 | 105 | CNY | 2026-11-24 | [官方报价](https://docs.apiyi.com/models) |
| Gemini 4 Argon | 14 | 70 | CNY | 2026-11-24 | [官方报价](https://docs.apiyi.com/models) |
| DeepSeek V4.1 Flash | 2.1 | 8.4 | CNY | 2026-11-24 | [官方报价](https://docs.apiyi.com/models) |

GPT-6.2 Sol 表中为单次输入不超过 272,000 Token 的基础档；站方列出的长档输入价为 USD 3 / 百万 Token，输出按对应倍率计。其他分组、优惠、缓存和工具费用另看站方规则。

[查看萌测完整站点资料](https://try.moe/station/apiyi) · [返回横向比价](../README.md)
