---
description: "ShardX Premium Residential 住宅代理，支持精确地理定位、IP 轮换和按流量计费。"
icon: crown
---

# Premium Residential

<mark style="color:purple;">Premium Residential</mark> 是采用更严格设备筛选标准的代理池。池规模约为 Standard 的 10–15 倍：从 380 万到 460 万个 IP 地址。提供更广泛的地理定位，直至运营商级别。

{% embed url="https://dashboard.shardx.com/en/residential-premium" %}

购买和付款的分步说明：[购买住宅代理](../../site-navigation/buying-and-renewing/buying-residential-proxies.md)。

## 特性

| 参数              | 值                                   |
| --------------- | ------------------------------------ |
| 池大小            | 3,800,000 - 4,600,000 台设备         |
| [UDP 支持](../about-udp/) | 支持（[部分城市及 macOS/iOS 设备除外](../restrictions.md)） |
| [Device OS 筛选](../p0f-spoofing.md) | 支持 |
| 无限套餐           | 无                                   |
| 计费方式           | 按 GB（按量付费）                     |
| 定位 | 国家或地区、省/州、城市、运营商和网络类型（`ISP type`）。选择运营商和网络类型时无需指定省/州和城市。 |
| [会话模式](how-to-use-residential-proxies.md) | Sticky, Rotating, Static IP |
| [速度筛选](how-to-use-residential-proxies.md) | Medium 至少 10 Mbps，High 至少 25 Mbps。`Fallback → Best` 允许使用较低的速度。 |
| 价格              | **$3 / GB**                          |

{% hint style="warning" %}
Premium Residential 在所有位置均支持 <mark style="color:purple;">UDP</mark>，但部分城市及运行 macOS 或 iOS 的设备除外。该产品不提供无限套餐。
{% endhint %}

## 可用国家

共有 **214 个国家**。

{% content-ref url="premium-available-countries.md" %}
[premium-available-countries.md](premium-available-countries.md)
{% endcontent-ref %}

## 适用于哪些任务

- 需要最大 IP 多样性的任务
- 精细的地理定位：国家、地区、城市、运营商
- 处理对池纯净度有要求的严格反欺诈系统
- 需要 UDP / WebRTC 且符合产品限制的任务

您可以[在此处](../restrictions.md)查看产品限制。
