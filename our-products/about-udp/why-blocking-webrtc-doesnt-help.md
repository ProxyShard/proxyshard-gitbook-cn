---
description: "为什么禁用 WebRTC 后测试可能不显示 IP，以及如何检查流量是否经过代理。"
icon: arrow-down-right
---

# 禁用 WebRTC 有什么影响

禁用 WebRTC 后，测试页面上的 IP 地址栏可能为空。这表示浏览器没有提供连接地址，无法据此判断 UDP 流量是否经过代理。

如需检查 WebRTC 流量是否经过 SOCKS5 代理，请启用 WebRTC 并[对比 IP 地址](webrtc-leak-check-tools.md)。应用和代理都必须支持 `UDP ASSOCIATE`。

ShardX 的所有产品线均提供 UDP 支持，但部分产品、位置和设备存在限制。最新汇总请参阅[关于 UDP 协议](README.md#ge-chan-pin-de-udp-zhi-chi-qing-kuang)，兼容程序请参阅[启用 WebRTC 的软件方案](webrtc-software-solutions.md)。
