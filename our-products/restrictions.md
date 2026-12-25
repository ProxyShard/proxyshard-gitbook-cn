---
description: "ShardX 代理的使用限制，包括禁止场景、连接限制、使用规则和网站可用性。"
icon: hand
---

# 限制

此页面列出了我们产品的所有当前限制。

***

## 阻止特定网站

以下网站和服务无法通过代理访问：

* 银行网站（网上银行、银行个人账户）
* 政府门户网站和网站，以及 `.gov` 和 `.edu` 域名的网站
* 支付处理器：<mark style="color:purple;">Stripe</mark>、<mark style="color:purple;">PayPal</mark>（包括 <mark style="color:purple;">Yahoo</mark>）

这是旨在防止欺诈活动的监管要求。通常，此限制**不适用于**交易所等加密服务。Premium Residential 的特定例外情况如下。

{% hint style="warning" %}
适用于除[移动代理](mobile-proxies.md)之外的所有产品。

Stripe 和 PayPal 可在数据中心和 ISP 代理上使用。
{% endhint %}

住宅代理的其他限制：

* [Standard Residential](residential-proxies/standard-residential.md) / [Unlimited Residential](residential-proxies/unlimited-residential-proxy.md) / [Premium Residential](residential-proxies/premium-residential.md) 无法使用 Microsoft 和 Apple 服务。
* Premium Residential 还无法访问 Coinbase、CoinGate 和 DeBank。

***

## 住宅代理上的 UDP

### Standard 和 Unlimited 的 UDP 端口限制

[Standard Residential](residential-proxies/standard-residential.md) 和 [Unlimited Residential](residential-proxies/unlimited-residential-proxy.md) 在所有地区均支持 UDP。目前仅允许向目标端口 `8443`、`8080`、`3478` 和 `19302` 发送 UDP 流量。

[Premium Residential](residential-proxies/premium-residential.md) 不受上述端口限制，但部分城市不支持 UDP。

### Static IP 与 macOS 和 iOS 上的 UDP 支持 <a href="#staticmode2-yu-macosios-she-bei" id="staticmode2-yu-macosios-she-bei"></a>

在 Premium 套餐的代理生成器中，打开 `Session & filters`，选择 `Session → Static IP`。[代理用户名](residential-proxies/connection-string.md)中会出现 `-session_mode-2`。如需通过[配置文件 API](residential-proxies/profiles.md) 选择此模式（`static_mode2`），请同时传入 `"sticky": true` 和 `"session_mode": 2`。

在 `Static IP` 模式下，会话绑定到同一台设备。如果设备离线，连接就会中断。只要设备在 `TTL` 到期前重新上线，您就可以继续使用原 IP。`TTL` 到期后，代理会在下次连接时选择另一台设备。如需立即更换 IP，请点击 `Generate proxy` 并使用新的连接字符串。

{% hint style="info" %}
**macOS 和 iOS** 设备支持 UDP。我们仍在更新部分设备，因此个别会话可能暂时无法使用 UDP。如需使用 UDP，请在生成代理前打开 `Connection` 中的 [UDP 开关](residential-proxies/how-to-use-residential-proxies.md)。
{% endhint %}

使用 `Device OS: macOS` 或 `iOS` 筛选会显著缩小可用设备池。如果同时选择城市和运营商，可能找不到符合条件的设备，尤其是在 Tier 2 和 Tier 3 国家。

***

## 移动代理上的 p0f 指纹切换

设备指纹伪装 (p0f) 不适用于部分国家/地区和运营商：

| 国家                       | 运营商           |
| -------------------------- | ---------------- |
| 英国 :flag\_gb:            | 所有运营商       |
| 爱尔兰 :flag\_ie:          | Vodafone         |
| 德国 :flag\_de:            | 所有运营商       |
| 法国 :flag\_fr:            | 所有运营商       |
| 意大利 :flag\_it:          | Vodafone、WIND   |
| 波兰 :flag\_pl:            | Orange           |
| 印度尼西亚 :flag\_id:      | 所有运营商       |
| 新西兰 :flag\_nz:          | OneNZ            |
| 乌克兰 :flag\_ua:          | Life（Lifecell） |

在其他位置和运营商中，p0f 指纹切换可正常使用。

***

## 数据中心和 ISP 代理的连接数限制

[数据中心代理](datacenter-proxies.md)和 [ISP 代理](isp-proxies.md)每个 IP 最多支持 **2,500 个连接**。

## 数据中心代理和 ISP 代理的带宽使用规则

网络长时间处于高负载状态时，ShardX 可能会限制连接速度。如果您违反服务条款，ShardX 可能会暂停您的代理服务。详情请参阅 [ShardX 服务条款](https://shardx.com/zh/terms)。

***

## 关闭端口

{% hint style="info" %}
适用于所有产品。IMAP (993) 可用于数据中心和 ISP 代理。
{% endhint %}

为保护第三方服务免受攻击，我们会阻止对部分服务端口的连接。下表仅列出部分被禁用的端口。

| 端口 | 协议 |
| ---- | -------- |
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |

***

## 无限住宅代理的限制

* Unlimited 套餐最多支持 5,000 个并发连接。该限制涵盖 `ESTAB`、`FIN_WAIT` 等所有连接状态，目前无法提高。专属套餐仍在开发中，暂未开放。
* 每个订单的最大速度 = 75 **Mbps**
