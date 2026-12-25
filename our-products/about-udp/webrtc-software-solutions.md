---
description: "通过支持 UDP 的 SOCKS5 代理使用 WebRTC 的应用，包括 Vision、Octo Browser 和 ShardBrowser。"
icon: git-alt
---

# 启用 WebRTC 的软件方案

#### 要完整使用 WebRTC，软件必须支持 UDP ASSOCIATE。

不同操作系统上的可用软件示例：

<mark style="color:purple;">**反检测浏览器：**</mark>

* [<mark style="color:$success;">Vision</mark>](../../setup-guides/antidetect-browsers/vision-browser.md)：一款价格合理且可靠的付费浏览器，支持 UDP、QUIC、Smart Fingerprint 及其他实用功能。我们网站上超过 60% 的团队选择使用它。
* [Octo Browser](https://blog.octobrowser.net/udp-proxy-support-in-octo-browser)：从 3.0.6 版开始支持通过 SOCKS5 传输 UDP 流量。如果代理支持 UDP，连接检测后 IP 地址旁会显示 `UDP` 图标。
* [<mark style="color:$tint;">ShardBrowser</mark>](../shardx-launcher.md)：我们的免费开源浏览器，提供多种配置文件，支持 UDP 和 QUIC。

{% hint style="success" %}
在 [Vision](../../setup-guides/antidetect-browsers/vision-browser.md)、[Octo Browser](https://blog.octobrowser.net/udp-proxy-support-in-octo-browser) 或免费的 [ShardBrowser](../shardx-launcher.md) 中使用 UDP 时，建议通过 SOCKS5 连接 [ISP Proxy](https://dashboard.shardx.com/en/isp-proxy)。ISP 代理还支持更改 [p0f](../p0f-spoofing.md) 网络指纹。
{% endhint %}

<mark style="color:purple;">**Windows：**</mark>

* ProxiFyre + Windows Packet Filter
* Win2Socks
* Netch
* [ClashX](../../setup-guides/windows/clashx.md)
* [V2rayN](../../setup-guides/windows/v2rayn.md)

<mark style="color:purple;">**macOS：**</mark>

* [V2Box](../../setup-guides/ios-android/v2box.md)

<mark style="color:purple;">**iOS：**</mark>

* [V2Box](../../setup-guides/ios-android/v2box.md)
* [Potatso](../../setup-guides/ios-android/potatso.md)

<mark style="color:purple;">**Linux：**</mark>

* proxychains-NG + go-tun2socks
* redsocks-ng

<mark style="color:purple;">**Android：**</mark>

* Clash for Android
* SocksDroid
* [Super Proxy](../../setup-guides/ios-android/super-proxy.md)
* [V2Box](../../setup-guides/ios-android/v2box.md)

{% hint style="info" %}
最新的软件列表请参阅[使用说明](../../setup-guides/getting-started.md)。
{% endhint %}
