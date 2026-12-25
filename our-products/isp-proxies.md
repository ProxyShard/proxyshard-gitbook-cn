---
description: "ShardX ISP 代理与静态运营商 IP：可用地区、产品特点、限制和连接方式。"
icon: fire
---

# ISP 代理

ISP 代理使用在家庭宽带运营商名下注册的静态 IPv4 地址。**整个租期内，每个 IP 由一位客户独享**。

如果您经常登录 Google、Discord、Facebook 或 X（x.com）等平台，使用固定 IP 会更方便。各平台的访问规则有所不同。所有地区的 ISP 代理均支持 UDP。

ISP 代理支持 <mark style="color:purple;">p0f</mark> 网络指纹伪装。

{% embed url="https://dashboard.shardx.com/en/isp-proxy" %}

购买和付款的分步说明：[购买 ISP 代理](../site-navigation/buying-and-renewing/buying-isp-proxies.md)。

长时间高负载使用代理可能会导致限速。购买前请查看[产品限制](restrictions.md)和 [ShardX 服务条款](https://shardx.com/zh/terms)。

## 特性

| 参数              | 值                                   |
| --------------- | ------------------------------------ |
| IP 类型           | IPv4（家庭宽带运营商）                |
| IP 分配 | 整个租期内由一位客户独享 |
| 连接数限制         | 每个 IP 2,500                       |
| [UDP 支持](about-udp/) | 支持                           |
| [p0f 支持](p0f-spoofing.md) | 支持（+$0.6 / IP 每月）     |
| [延迟伪装](latency-masking.md) | 每个槽位每月 $0.40 |
| 价格              | **$2 起** / IP 每月                   |

## 可用位置

| 国家 |
| ------ |
| 🇺🇸 美国 |
| 🇦🇹 奥地利 |
| 🇩🇪 德国 |
| 🇪🇸 西班牙 |
| 🇱🇻 拉脱维亚 |
| 🇲🇩 摩尔多瓦 |
| 🇫🇷 法国 |
| 🇨🇿 捷克 |
| 🇹🇷 土耳其 |
| 🇺🇦 乌克兰 |

{% hint style="info" %}
位置列表正在不断扩充。
{% endhint %}

## 如何购买

1. 打开 `ISP Proxy`。
2. 在 `Proxy region` 中选择国家或地区。
3. 在 `Billing cycle` 中选择计费周期。
4. 在 `Number of proxies` 中输入代理数量。
5. 如需自动续订订单，请启用 `Auto renew`。
6. 如需使用 p0f，请打开 `Enable p0f settings`，并在 `Total slots` 中输入 p0f 槽位数量。
7. 检查 `Optional add-ons` 中的 `Enable latency masking` 开关。系统默认会为每个 IP 添加一个付费槽位。如果不需要延迟伪装，请关闭该开关。
8. 如有优惠码，请在 `Promocode` 中输入并点击 `Apply`。
9. 在 `Checkout` 中确认总金额，然后点击 `Buy now`。

<figure>
  <picture>
    <source srcset="../.gitbook/assets/isp-purchase-form_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/isp-purchase-form_white.png" alt="购买 ISP 代理">
  </picture>
</figure>

付款和续订步骤请参阅[购买 ISP 代理](../site-navigation/buying-and-renewing/buying-isp-proxies.md)。

{% hint style="info" %}
付款后请等待 1-2 分钟，订单同步完成后代理即可使用。
{% endhint %}

## 订单字段

<figure>
  <picture>
    <source srcset="../.gitbook/assets/isp-order-details_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/isp-order-details_white.png" alt="ISP 代理订单字段">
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

每个槽位每月 $0.40，可为一个 IP 开启延迟伪装。您可以在下单时购买槽位，也可以稍后在 p0f 和延迟伪装设置窗口中增购。要将槽位转给同一订单中的其他 IP，请先在原 IP 上关闭延迟伪装，再为新 IP 开启该功能。

## 适用于哪些任务

任何加密货币交易所、Polymarket、稳定的网页抓取会话、SEO 监控、电商价格监控、市场平台核查、广告验证（ad verification）、品牌监控、从家庭运营商 ASN 进行的网站测试、登录与用户场景的 QA、网站可用性监控、账户管理。

## ISP 代理的优缺点

#### <mark style="color:green;">优点：</mark>

* **真实的 ISP 地址** - IP 登记在真实的家庭互联网运营商名下（在地理定位数据库中 ASN 类型为运营商，而非托管）
* **可靠的家庭通信运营商**
* **宽带通道、延迟极低**
* **静态 IP** 在整个租期内保持不变，每次续订同一订单后仍可使用原 IP。
* **支持 p0f 和 UDP**

#### <mark style="color:red;">缺点：</mark>

* **价格** - 高于数据中心代理
* **可用位置数量** - 与真实运营商的对接极其复杂，但我们在不断扩充列表

{% hint style="info" %}
代理配置说明请参阅[设置指南](../setup-guides/getting-started.md)。
{% endhint %}
