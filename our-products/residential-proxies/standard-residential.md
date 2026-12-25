---
description: "ShardX Standard Residential 住宅代理，提供大型 IP 池、国家选择和按流量计费。"
icon: house-signal
---

# Standard Residential

<mark style="color:purple;">Standard Residential</mark> 是 ShardX 的基础住宅代理池。这些代理托管在通过标准筛选的真实家庭设备上。支持 <mark style="color:purple;">UDP</mark>，因此是 <mark style="color:purple;">WebRTC</mark> 相关任务的理想选择。

{% embed url="https://dashboard.shardx.com/en/residential-main" %}

购买和付款的分步说明：[购买住宅代理](../../site-navigation/buying-and-renewing/buying-residential-proxies.md)。

## 特性

| 参数              | 值                              |
| --------------- | ------------------------------ |
| 池大小            | 300,000 - 400,000 台设备        |
| 最大连接数         | 35,000                         |
| 每个订单最大速度     | 不限速                         |
| [UDP 支持](../about-udp/) | 支持，受[端口限制](../restrictions.md) |
| [速度筛选](how-to-use-residential-proxies.md) | Medium 至少 10 Mbps，High 至少 25 Mbps。`Fallback → Best` 允许使用较低的速度。 |
| [Device OS 筛选](../p0f-spoofing.md) | 不支持 |
| 计费方式           | 按 GB（按量付费）                |
| 价格              | **$2 / GB**                    |

## 适用于哪些任务

- 批量检查大型商品目录中的页面和链接是否可用
- 定期采集公开的商品价格和库存信息
- 通过家庭网络测试网站的不同地区版本
- 在 [UDP 使用限制](../restrictions.md)范围内测试 WebRTC

{% hint style="info" %}
需要去除流量限制？请参阅 [Unlimited Residential](unlimited-residential-proxy.md) - 同一个池，但不计 GB。\
[Premium Residential](premium-residential.md) 提供更大的设备池，支持选择运营商和设备操作系统。
{% endhint %}

您可以[在此处](../restrictions.md)查看产品限制。
