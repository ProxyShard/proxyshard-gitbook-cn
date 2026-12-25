---
description: "本文介绍 ShardX 数据中心代理和 ISP 代理的延迟伪装原理、西班牙 ISP 代理的测试结果，以及如何在控制面板中或通过 API 为单个 IP 配置延迟伪装。"
icon: timer
---

# 数据中心代理和 ISP 代理的延迟伪装（Latency masking）

ShardX 为[数据中心代理](datacenter-proxies.md)和 [ISP 代理](isp-proxies.md)自主开发了延迟伪装技术。您可以在控制面板中或通过 API 管理这项功能。

延迟伪装让代理的响应时间与浏览器的响应时间保持一致。该功能在 HTTP 和 SOCKS5 下的工作方式相同。

## 两次测得的延迟为什么不同

假设您在欧洲，代理和网站服务器都在美国。服务器从发出数据到收到回复所用的时间称为往返时间（RTT）。

在 **TCP** 层，代理收到数据后会向服务器发送确认。示例中，代理离服务器很近，服务器只需 20 毫秒就能收到确认。

在加密的 TLS 连接中，**HTTP/2 PING** 由浏览器响应。请求经过代理到达您在欧洲的电脑，回复再沿原路返回，整个过程需要 100 毫秒。

直连时，两次响应都来自您的设备。网络稳定时，测得的往返时间通常很接近。在上面的代理连接示例中，两次测量相差 80 毫秒。IP 检测服务可以据此判断连接使用了代理。

## 延迟伪装的工作原理

代理会根据与您设备之间的网络延迟，推迟发送 TCP 确认。这样一来，网站测得的代理响应时间就与您电脑的响应时间相同。下图中，代理的响应时间从 20 毫秒增加到了 100 毫秒，浏览器的响应时间仍为 100 毫秒。

<figure>
  <picture>
    <source srcset="../.gitbook/assets/latency-masking_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/latency-masking_white.svg" alt="本例中，关闭延迟伪装时，网站在 20 毫秒后收到代理的 TCP 确认，在 100 毫秒后收到浏览器的回复。开启后两次响应均耗时 100 毫秒。">
  </picture>
</figure>

当两个数值相同时，网站就无法仅凭这两次测量的差值判断您是否使用了代理。

{% hint style="info" %}
您的设备离代理越远，网站等待 TCP 确认的时间就越长。如果延迟较高，开启延迟伪装后下载速度可能会略有下降。
{% endhint %}

## 西班牙 ISP 代理的测试结果

我们在 [proxydetect.live](https://proxydetect.live/) 上测试了西班牙 ISP 代理，分别记录了关闭和开启延迟伪装时的结果。开启后，五项延迟测试的结果均为 `Clean`。

| 测试项目 | 关闭时 | 开启时 |
| --- | --- | --- |
| TLS / TCP RTT Ratio Test | `Proxy` | `Clean` |
| HTTP/2 PING Ratio Test | `Proxy` | `Clean` |
| Latency vs Ping Test | `VPN` | `Clean` |
| Latency Test | `Proxy` | `Clean` |
| High Latency Test | `Clean` | `Clean` |

<figure>
  <img src="../.gitbook/assets/latency-masking-isp-spain-off.png" alt="关闭延迟伪装时，TLS / TCP RTT Ratio 和 HTTP/2 PING Ratio 的结果为 Proxy，Latency vs Ping 的结果为 VPN。">
  <figcaption><p>关闭延迟伪装时的 proxydetect.live 报告节选</p></figcaption>
</figure>

<figure>
  <img src="../.gitbook/assets/latency-masking-isp-spain-on.png" alt="开启延迟伪装后，所有延迟测试的结果均为 Clean。">
  <figcaption><p>开启延迟伪装后的复测结果</p></figcaption>
</figure>

## 购买时如何选择槽位数量

延迟伪装单独收费。每个槽位可为一个 IP 开启延迟伪装。例如，您购买了 10 个代理，其中只有 3 个需要开启延迟伪装，购买 3 个槽位即可。

购买[数据中心代理](../site-navigation/buying-and-renewing/buying-datacenter-proxies.md)或 [ISP 代理](../site-navigation/buying-and-renewing/buying-isp-proxies.md)时，`Optional add-ons` 中的 `Enable latency masking` 默认开启，系统会为每个 IP 添加一个槽位。

如需更改槽位数量，请点击 `Enable latency masking` 下方 `Total slots` 旁的铅笔图标，输入所需的数量。如果不需要延迟伪装，请在付款前关闭该开关。

付款后，ShardX 会按购买的槽位数量自动开启延迟伪装，每个槽位对应一个 IP。

## 如何为现有订单开启延迟伪装

打开订单，进入 p0f 和延迟伪装设置窗口。您可以在这里增购槽位，选择要开启延迟伪装的 IP，也可以将槽位转给同一订单中的其他 IP。

1. 如果所有槽位都在使用中，请先在不再需要延迟伪装的 IP 上关闭该功能。
2. 为目标 IP 开启延迟伪装。
3. 等待几秒钟后重新连接。已有连接仍使用原来的设置。

您也可以[通过 ShardX API 为一个或多个 IP 开启或关闭延迟伪装](https://docs.shardx.com/cn/shardx-api/datacenter-and-isp-proxies#post-user-api-orders-order_id-latency-mask-set)。
