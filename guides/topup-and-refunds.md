# AI API 中转站充值与退款对比

哪些中转站支持支付宝或微信支付？首次最低能充多少？未用余额如何退？下表整理平台公开规则，核对日期见各行。支付渠道可能受账户地区影响，实际金额看结账页。

| 站点 | 常见付款方式 | 已公开的单笔最低充值 | 未用余额与退款条件 | 核对日（UTC） | 官方来源 |
| --- | --- | --- | --- | --- | --- |
| [OpenRouter](https://try.moe/station/openrouter) | 支付宝、信用卡、借记卡、USDC | USD 5 | 购买后 24 小时内可申请退未用额度。平台费与加密货币付款不退。 | 2026-11-24 | [付款](https://openrouter.ai/pricing) · [条款](https://openrouter.ai/terms) |
| [API易](https://try.moe/station/apiyi) | 支付宝、微信支付、USDT、Stripe 外币信用卡；其他方式需联系客服 | Stripe USD 50，官方文档列其他渠道 USD 5 | 充值后 30 天内可申请原路退未用余额，扣除赠送和适用手续费。中国大陆已开票的充值不退。 | 2026-11-24 | [付款](https://docs.apiyi.com/faq/payment-methods) · [退款](https://docs.apiyi.com/faq/refund-policy) |
| [ZenMux](https://try.moe/station/zenmux) | 支付宝、Stripe 信用卡或借记卡 | 按量手动充值 USD 5 | 按量充值在付款后 24 小时内申请。按单扣除用量、已退款和 5% 处理费，赠送余额不可退。 | 2026-11-24 | [按量付款](https://zenmux.ai/docs/guide/pay-as-you-go.html) · [退款](https://zenmux.ai/docs/guide/refund.html) |
| [硅基流动](https://try.moe/station/siliconflow) | 支付宝、微信支付，企业可对公转账 | 未见统一门槛 | 在线充值后 360 天内，可申请退未用余额。审核通过后原路退回，可能收手续费。对公转账需联系支持。 | 2026-11-24 | [付款](https://docs.siliconflow.cn/docs/userguide/faqs/misc_finance) · [充值协议](https://docs.siliconflow.cn/docs/legals/recharge-policy) |
| [AIHubMix](https://try.moe/station/aihubmix) | 支付宝、Stripe 银行卡 | 见各渠道结账页 | 付款说明列出因不可抗力或监管要求等无法继续服务时，可能在扣除实际消费及费用后退还未用余额。 | 付款 2026-11-10；退款 2026-11-24 | [支付宝说明](https://aihubmix.com/blog/how-to-pay-on-aihubmix-with-alipay) · [付款条款](https://aihubmix.com/legal/payment) |
| [302.AI](https://try.moe/station/302ai) | 历史资料列微信支付、Stripe 信用卡自动充值；当前渠道以结账页为准 | 未见统一门槛 | 到账充值原则上不退。平台技术问题导致异常扣费时，可在事件发生后 7 个工作日内提交材料申请。 | 付款 2026-11-10；退款 2026-11-24 | [微信渠道记录](https://help.302.ai/docs/geng-xin-ri-zhi-VmVs) · [自动充值](https://help.302.ai/docs/zi-dong-chong-zhi) · [退款](https://302.ai/refund-policy) |

**比较实际成本时，分开看模型单价、实际支付金额和到账额度。** 例如，API易公布固定充值兑换比例，OpenRouter Standard 和 Business 购买额度分别另收 5.5% 和 8% 平台费。退款窗口、余额有效期和赠送额度也各有规则。碰到「支持退款」的标签时，点开条款确认适用情形。

[按付款方式与退款条件筛选更多站点](https://try.moe/stations?refund=available) · [返回模型报价](../README.md)
