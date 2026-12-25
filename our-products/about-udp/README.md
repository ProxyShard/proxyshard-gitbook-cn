---
description: "了解何时需要 UDP，如何通过 SOCKS5 连接以及如何检查 WebRTC 使用的 IP 地址。"
icon: shield-exclamation
---

# 关于 UDP 协议

### **内容**

* [WebRTC 如何泄露 IP 地址](how-webrtc-leak-works.md)
* [如何检查 WebRTC 泄漏或功能是否正常](webrtc-leak-check-tools.md)
* [禁用 WebRTC 有什么影响](why-blocking-webrtc-doesnt-help.md)
* [安装 Tampermonkey 和 WebRTC 调试脚本](tampermonkey-webrtc-debug.md)
* [我们的实测结果](field-test-results.md)
* [启用 WebRTC 的软件方案](webrtc-software-solutions.md)
* [各产品的 UDP 支持情况](#ge-chan-pin-de-udp-zhi-chi-qing-kuang)
* [常见问题](../../faq-and-support/faq/)

## 为什么代理需要支持 UDP

许多在线游戏使用 UDP，HTTP/3 所依赖的 QUIC 协议也使用 UDP。浏览器还可以通过 UDP 传输 WebRTC 流量。如果应用直接发送这些数据包，即使网页通过代理加载，服务也可能看到您所在网络的公网 IP。

请确认游戏客户端或应用支持通过 SOCKS5 转发 UDP 流量，并检查[您的套餐是否允许访问所需的目标端口](../restrictions.md)。

## 各产品的 UDP 支持情况

| 产品 | UDP 支持 |
| --- | --- |
| [Datacenter](../datacenter-proxies.md) | 支持，适用于所有位置 |
| [ISP](../isp-proxies.md) | 支持，适用于所有位置 |
| [Mobile](../mobile-proxies.md) | 支持 |
| [Standard Residential](../residential-proxies/standard-residential.md) | 支持，受[端口限制](../restrictions.md) |
| [Unlimited Residential](../residential-proxies/unlimited-residential-proxy.md) | 支持，受[端口限制](../restrictions.md) |
| [Premium Residential](../residential-proxies/premium-residential.md) | 支持，[部分城市及个别 macOS 和 iOS 会话除外](../restrictions.md) |

如需传输 UDP，请使用 SOCKS5 以及支持 `UDP ASSOCIATE` 的客户端程序。兼容方案请参阅[启用 WebRTC 的软件方案](webrtc-software-solutions.md)。

完整的例外情况和已关闭端口请参阅[限制](../restrictions.md)。
