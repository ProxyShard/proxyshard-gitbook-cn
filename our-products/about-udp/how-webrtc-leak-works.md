---
description: "WebRTC 如何建立连接、真实 IP 为什么可能通过 UDP 泄漏，以及代理如何防止泄漏。"
icon: wave-square
---

# WebRTC 泄漏的工作原理

网站可以看到浏览器加载页面时使用的 IP 地址。建立 WebRTC 连接时，浏览器还可能提供另一个地址。如果网页经过代理加载，而 WebRTC 数据包直接发送，第二个地址可能是您所在网络的公网 IP。

### 检查流程

本例中，浏览器通过 TCP 加载网页，WebRTC 则使用 UDP。

1. 浏览器通过 SOCKS5 代理加载页面，网站看到的是代理 IP。
2. 页面脚本创建 `RTCPeerConnection`，并在 `iceServers` 中指定 STUN 或 TURN 服务器。
3. 浏览器开始收集 ICE 候选项，并通过 UDP 向该服务器发送 **STUN Binding Request**。
4. STUN 服务器返回带有 `XOR-MAPPED-ADDRESS` 属性的 `Binding Response`。该属性包含数据包来源的公网地址，浏览器会将其转换为 **srflx 候选项**。
5. 脚本通过 `onicecandidate` 接收候选项，提取其中的 IP 地址，并与 TCP 会话地址进行比较。

第 3 步中请求的传输路径取决于代理是否支持 UDP 以及浏览器的设置。

<br>

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/webrtc-leak_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/webrtc-leak_white.svg" alt="WebRTC 通过代理时的工作场景">
  </picture>
</figure>

### 场景 1：代理转发 UDP，两个地址一致

1. TCP 会话通过 SOCKS5 代理建立，因此网站看到 `198.51.100.7`。
2. 页面运行 WebRTC 检测脚本。
3. 浏览器通过同一代理建立 UDP 关联（`UDP ASSOCIATE`，RFC 1928），并通过该代理发送 Binding Request。
4. STUN 看到的是代理地址，并在 `XOR-MAPPED-ADDRESS` 中返回相同的值：`198.51.100.7`。
5. 脚本比较两个值。TCP 会话 IP 与 srflx 候选项一致。

本例中，网站和 STUN 服务器看到的是同一个代理 IP。

这要求代理支持 `UDP ASSOCIATE`，并且浏览器将 WebRTC 流量发送到该代理。

***

### 场景 2：UDP 绕过代理并暴露真实地址

1. TCP 会话通过代理建立，因此网站看到 `198.51.100.7`。
2. 页面运行 WebRTC 检测脚本。
3. 浏览器**直接从网络接口**发送 Binding Request，绕过代理。
4. STUN 看到真实地址 `113.22.13.2`，并将其作为 srflx 候选项返回。
5. 脚本获取了两个不同的地址。网页通过 `198.51.100.7` 加载，而 STUN 请求来自 `113.22.13.2`。

即使网页通过代理加载，网站仍可能获得您所在网络的公网 IP。

UDP 可能因以下原因绕过代理：

* 代理**仅支持 TCP**：使用 `CONNECT` 的 HTTP 代理只能转发 TCP，不支持 `UDP ASSOCIATE` 的 SOCKS5 代理也是如此；
* 代理支持 UDP，但**浏览器不会通过它转发 UDP**：Chrome 默认不会通过已配置的代理发送 WebRTC 流量，而是直接发送；
* 代理只为特定配置文件或扩展设置，但 WebRTC 在整个浏览器进程层面运行。

如果网站使用自己的 STUN 或 TURN 服务器，该服务器可以直接从 UDP 数据包中读取源 IP。

`192.168.*`、`10.*` 等本地地址在这里的重要性较低。从 Chrome 80 开始，host 候选项会以 `<uuid>.local` 这类 mDNS 名称提供，因此通过 WebRTC 获取本地网络信息变得更困难。在此场景中，暴露的是公网 srflx 地址。

***

### 场景 3. 浏览器禁用了 WebRTC

1. TCP 会话通过代理建立，因此网站看到 `198.51.100.7`。
2. 页面运行 WebRTC 检测脚本。
3. 浏览器设置或扩展程序阻止了 `RTCPeerConnection`，因此浏览器不会向 STUN 服务器发送请求。
4. 脚本未获取可供比较的 IP 地址。

此时无法通过 WebRTC 测试判断 UDP 流量的实际路径。
