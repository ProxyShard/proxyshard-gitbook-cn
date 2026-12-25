---
description: "ShardX 数据中心代理与独享 IP：可用地区、产品特点、限制和使用场景。"
icon: server
---

# 数据中心代理

ShardX 数据中心代理支持大量并发连接。**整个租期内，每个 IPv4 地址由一位客户独享**。所有地区均支持 UDP。

{% embed url="https://dashboard.shardx.com/en/datacenter-proxy" %}

购买和付款的分步说明：[购买数据中心代理](../site-navigation/buying-and-renewing/buying-datacenter-proxies.md)。

长时间高负载使用代理可能会导致限速。购买前请查看[产品限制](restrictions.md)和 [ShardX 服务条款](https://shardx.com/zh/terms)。

## 特性

| 参数              | 值                                                                        |
| --------------- | ------------------------------------------------------------------------- |
| IP 类型           | IPv4                                                                      |
| IP 分配 | 整个租期内由一位客户独享 |
| 连接数限制         | 每个 IP 2,500                                                              |
| [UDP 支持](about-udp/) | 支持                                                                 |
| [p0f 支持](p0f-spoofing.md) | 支持（按月起租时，+$0.3 / IP）                                  |
| [延迟伪装](latency-masking.md) | 每个槽位每月 $0.15 |
| 价格              | **$0.3** / 3 天 · **$0.4** / 周 · **$0.7** / 半月 · **$1.2** / 月          |

## 可用位置

* 🇩🇪 德国
* 🇫🇷 法国
* 🇬🇧 英国
* 🇲🇩 摩尔多瓦
* 🇳🇱 荷兰
* 🇵🇱 波兰
* 🇺🇦 乌克兰
* 🇪🇸 西班牙

## 如何购买

1. 打开 `Datacenter Proxy`。
2. 在 `Proxy region` 中选择国家或地区。
3. 在 `Billing cycle` 中选择租用周期。
4. 在 `Number of proxies` 中输入代理数量。
5. 如需自动续订订单，请启用 `Auto renew`。
6. 如需使用 p0f，请打开 `Enable p0f settings`，并在 `Total slots` 中输入 p0f 槽位数量。
7. 检查 `Optional add-ons` 中的 `Enable latency masking` 开关。系统默认会为每个 IP 添加一个付费槽位。如果不需要延迟伪装，请关闭该开关。
8. 如有优惠码，请在 `Promocode` 中输入并点击 `Apply`。
9. 在 `Checkout` 中确认总金额，然后点击 `Buy now`。

<figure>
  <picture>
    <source srcset="../.gitbook/assets/datacenter-purchase-form_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/datacenter-purchase-form_white.png" alt="购买数据中心代理">
  </picture>
</figure>

付款和续订步骤请参阅[购买数据中心代理](../site-navigation/buying-and-renewing/buying-datacenter-proxies.md)。

{% hint style="info" %}
付款后请等待 1-2 分钟，订单同步完成后代理即可使用。
{% endhint %}

## 订单字段

<figure>
  <picture>
    <source srcset="../.gitbook/assets/datacenter-order-details_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/datacenter-order-details_white.png" alt="数据中心代理订单字段">
  </picture>
</figure>

* `Status` 显示订单状态：`Active`、`On-hold` 或 `Canceled`。
* `Product tag` 用于添加标签，方便在产品列表中查找订单。
* `User ID` 用于系统内部识别订单，联系支持时可能需要提供。
* `Proxy Region` 显示所选国家或地区。
* `p0f slots` 显示当前启用的 p0f 槽位数量，以及下一计费周期的变更。
* `Username` 和 `Password` 是代理凭据。点击 `Regenerate` 会生成新密码，已有代理连接字符串将失效。
* `Billing cycle`、`Next due date`、`Price` 和 `Next charge` 显示租用周期及下次付款信息。
* `Auto-renew proxy` 用于控制自动续订，也可以通过 `Manage renewal` 调整相同设置。
* 在 p0f 和延迟伪装设置窗口中，您可以为每个 IP 选择网络指纹，并单独开启或关闭延迟伪装。
* 点击 `Buy p0f slots` 可增购 p0f 槽位。延迟伪装槽位需另行购买。
* 在 `Proxy List` 中，`HTTP` / `SOCKS5` 切换器只会改变代理字符串的显示格式。两种协议使用同一个端口，此切换器为兼容旧配置而保留。您可以使用 `Copy all` 复制列表，或通过 `Export All` 下载列表。

{% hint style="danger" %}
状态为 `Canceled` 的订单无法恢复。付费周期结束后，月付订单可在 3 天内续订；租期不足一个月的订单可在 3 小时内续订。超过对应期限后，订单会被删除，且无法恢复该订单或原 IP 地址。
{% endhint %}

## 延迟伪装

[延迟伪装（Latency masking）](latency-masking.md)让代理的 TCP 响应时间与浏览器的响应时间保持一致。该功能同时支持 HTTP 和 SOCKS5。

每个槽位每月 $0.15，可为一个 IP 开启延迟伪装。您可以在下单时购买槽位，也可以稍后在 p0f 和延迟伪装设置窗口中增购。要将槽位转给同一订单中的其他 IP，请先在原 IP 上关闭延迟伪装，再为新 IP 开启该功能。

## 适用于哪些任务

数据中心代理适用于定期检查网站可用性、收集目录中的公开数据、监控价格以及对自有 API 进行负载测试。也可用于访问加密货币交易所和 Polymarket。

## 数据中心代理的优缺点

#### <mark style="color:green;">优点：</mark>

* **Tier 4 数据中心的宽带通道**，延迟尽可能低
* **静态 IP** 在整个租期内保持不变，每次续订同一订单后仍可使用原 IP。
* **支持 p0f 和 UDP**
* **价格低廉** - 所有产品中最实惠的选项
* **灵活的租期** - 从 3 天到一个月
* **高稳定性与可用性**

#### <mark style="color:red;">缺点：</mark>

* 地理位置数据库通常将数据中心 IP 标记为 `DC` 或 `Hosting`。
* 部分服务限制来自数据中心 IP 的访问。购买前请查看相应服务的使用规则。

{% hint style="info" %}
代理配置说明请参阅[设置指南](../setup-guides/getting-started.md)。
{% endhint %}

