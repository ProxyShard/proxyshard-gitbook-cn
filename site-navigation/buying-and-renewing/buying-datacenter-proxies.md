---
description: "购买或续费 ShardX 数据中心代理：选择地区、周期、IP 数量和附加选项。"
icon: server
---

# 购买数据中心代理

## 购买代理

购买[数据中心代理](https://dashboard.shardx.com/datacenter-proxy)时：

1. 打开 `Datacenter Proxy`。
2. 在 `Proxy region` 中选择代理所在国家/地区。
3. 在 `Billing cycle` 中选择付费周期。
4. 在 `Number of proxies` 中填写代理数量。
5. 如需自动续订订单，请启用 `Auto renew`。
6. 如需使用 p0f，请打开 `Enable p0f settings`，并在 `Total slots` 中输入 p0f 槽位数量。
7. 检查 `Optional add-ons` 中的 `Enable latency masking` 开关。所有 IP 默认开启[延迟伪装](../../our-products/latency-masking.md)，每个槽位每月 $0.15。所有租期均可使用此功能。
8. 如需更改槽位数量，请点击 `Enable latency masking` 下方 `Total slots` 旁的铅笔图标，输入所需的数量。如果不需要延迟伪装，请关闭该开关。
9. 如有优惠码，请将其填入 `Promocode`，然后点击 `Apply`。
10. 在 `Checkout` 中查看 `Total` 显示的总金额。如果开启了延迟伪装，`Latency masking` 一行会显示整个租期内的延迟伪装费用。确认后点击 `Buy now`。

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-purchase-form_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-purchase-form_white.png" alt="代理购买表单">
  </picture>
</figure>

## 支付订单

点击 `Buy now` 后，系统会打开状态为 `Unpaid` 的账单。请核对 `Total amount`，然后点击 `Pay with Wallet`。

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-invoice-payment_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-invoice-payment_white.png" alt="使用 ShardX 余额支付账单">
  </picture>
</figure>

支付后，订单会显示在 `Active products` 和 [`My orders`](https://dashboard.shardx.com/products) 中。已付款的订单状态为 `Active`。

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-active-products_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-active-products_white.png" alt="有效的代理订单">
  </picture>
</figure>

{% hint style="warning" %}
订单同步需要 1-2 分钟。同步完成后，代理即可使用。
{% endhint %}

## 续订订单

订单支持自动续订和手动续订。

在 p0f 和延迟伪装设置窗口中，您可以增购槽位，或将槽位转给同一订单中的其他 IP。关闭延迟伪装会释放槽位，续订金额保持不变。

启用 `Auto renew` 后，系统会在付费周期结束前 1-2 小时尝试续订。余额充足时，系统会自动扣款，代理将继续运行。

如果自动续订已关闭或余额不足，订单状态会变为 `On-hold`。如需手动续订，请打开订单，点击 ![](<../../.gitbook/assets/datacenter-renew-button.png>)，然后支付新账单。

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-order-details_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-order-details_white.png" alt="手动续订订单">
  </picture>
</figure>

{% hint style="danger" %}
状态为 `Canceled` 的订单无法续订。付费周期结束后，月付订单可在 3 天内续订；租期不足一个月的订单可在 3 小时内续订。超过对应期限后，订单会被删除，且无法恢复该订单或原 IP 地址。
{% endhint %}
