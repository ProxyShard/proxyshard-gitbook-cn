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
| [UDP 支持](../about-udp/) | 支持，[部分城市及个别 macOS 和 iOS 会话除外](../restrictions.md) |
| [Device OS 筛选](../p0f-spoofing.md) | 支持 |
| 无限套餐           | 无                                   |
| 计费方式           | 按 GB（按量付费）                     |
| 定位 | 国家或地区、省/州、城市、运营商和网络类型（`ISP type`）。选择运营商和网络类型时无需指定省/州和城市。 |
| [会话模式](how-to-use-residential-proxies.md) | Sticky, Rotating, Static IP |
| [速度筛选](how-to-use-residential-proxies.md) | Medium 至少 10 Mbps，High 至少 25 Mbps。`Fallback → Best` 允许使用较低的速度。 |
| 价格              | **$3 / GB**                          |

{% hint style="warning" %}
除部分城市外，Premium Residential 均支持 UDP。macOS 和 iOS 设备支持 UDP，但在设备更新期间，个别会话可能无法使用 UDP。具体的地区限制请参阅 [UDP 使用限制](../restrictions.md)。Premium 套餐没有不限流量的选项。
{% endhint %}

## 可用国家

共有 **214 个国家**。

{% content-ref url="premium-available-countries.md" %}
[premium-available-countries.md](premium-available-countries.md)
{% endcontent-ref %}

## 适用于哪些任务

- 需要最大 IP 多样性的任务
- 精细的地理定位：国家、地区、城市、运营商
- 在同一运营商网络下，测试网站在不同操作系统设备上的表现
- 需要 UDP / WebRTC 且符合产品限制的任务

您可以[在此处](../restrictions.md)查看产品限制。
