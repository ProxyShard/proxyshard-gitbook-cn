---
description: "购买或续费 ShardX ISP 代理：选择国家、运营商、周期和静态 IP 数量。"
icon: server
---

# 购买 ISP 代理

{% hint style="info" %}
余额中需要有足够的[资金](../top-up-balance.md)才能支付订单。
{% endhint %}

## 购买代理

购买 [ISP 代理](https://dashboard.shardx.com/isp-proxy)时：

1. 打开 `ISP Proxy`。
2. 在 `Proxy region` 中选择代理所在国家或地区。
3. 在 `Billing cycle` 中选择付费周期。
4. 在 `Number of proxies` 中填写代理数量。
5. 如需自动续订订单，请启用 `Auto renew`。
6. 如需使用 p0f，请打开 `Enable p0f settings`，并在 `Total slots` 中输入 p0f 槽位数量。
7. 检查 `Optional add-ons` 中的 `Enable latency masking` 开关。所有 IP 默认开启[延迟伪装](../../our-products/latency-masking.md)，每个槽位每月 $0.40。
8. 如需更改槽位数量，请点击 `Enable latency masking` 下方 `Total slots` 旁的铅笔图标，输入所需的数量。如果不需要延迟伪装，请关闭该开关。
9. 如有优惠码，请将其填入 `Promocode`，然后点击 `Apply`。
10. 在 `Checkout` 中查看 `Total` 显示的总金额。如果开启了延迟伪装，`Latency masking` 一行会显示整个租期内的延迟伪装费用。确认后点击 `Buy now`。

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/isp-purchase-form_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/isp-purchase-form_white.png" alt="ISP 代理购买表单">
  </picture>
</figure>

## 付款和激活

点击 `Buy now` 后，将打开状态为 `Unpaid` 的账单。确认 `Total amount`，然后点击 `Pay with Wallet`。付款流程与[数据中心代理说明](buying-datacenter-proxies.md#zhi-fu-ding-dan)相同。

付款后，订单会显示在 `Active products` 和 [`My orders`](https://dashboard.shardx.com/products) 中。

{% hint style="warning" %}
订单同步通常需要 1-2 分钟，完成后代理即可使用。
{% endhint %}

## 管理和续订订单

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/isp-order-details_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/isp-order-details_white.png" alt="管理 ISP 代理订单">
  </picture>
</figure>

在 p0f 和延迟伪装设置窗口中，您可以增购槽位，或将槽位转给同一订单中的其他 IP。关闭延迟伪装会释放槽位，续订金额保持不变。

启用 `Auto renew` 后，系统会在当前计费周期结束前 1-2 小时尝试续订订单。余额充足时，系统会自动扣款。

如果关闭自动续订或余额不足，订单状态将变为 `On-hold`。如需手动续订，请打开订单，点击 `Renew`，然后支付账单。

有关 `Status`、`Product tag`、访问凭据、p0f 设置、延迟伪装和其他字段的说明，请参阅[订单字段](../../our-products/isp-proxies.md#ding-dan-zi-duan)。

{% hint style="danger" %}
状态为 `Canceled` 的订单无法续订。付费周期结束后，月付订单可在 3 天内续订；租期不足一个月的订单可在 3 小时内续订。超过对应期限后，订单会被删除，且无法恢复该订单或原 IP 地址。
{% endhint %}
