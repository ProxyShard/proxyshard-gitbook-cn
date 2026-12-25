---
description: ShardX 服务与产品简介
icon: question
---

# 什么是 ShardX

<mark style="color:purple;">**ShardX**</mark> 提供住宅代理、数据中心代理、ISP 代理和移动代理，以及浏览器操作、测试和自动化工具。数据中心代理和 ISP 代理的每个 IP 地址均由一位客户独享。

## 如何选择适合您需求的代理？

如果每天都要登录同一个账号，使用固定 IP 通常更方便。如果想了解不同城市的用户会看到什么内容，可以选择住宅代理。

| 使用场景 | 推荐的 ShardX 代理 |
| --- | --- |
| 在办公室和家中办公 | 选择[数据中心代理](our-products/datacenter-proxies.md)或 [ISP 代理](our-products/isp-proxies.md)。只需将一个 IP 加入 CRM 或企业门户的白名单，即可在两地使用同一 IP 访问。 |
| 管理社交媒体和广告账号 | 管理主页和广告活动时，可使用固定 IP 的 ISP 代理。要检查不同城市的用户点击广告链接后会进入哪个页面，请选择 [Standard Residential](our-products/residential-proxies/standard-residential.md)。 |
| 在线游戏 | 选择支持 UDP 的数据中心代理或 ISP 代理。请确认游戏客户端能否通过 SOCKS5 传输游戏流量，并测试到目标游戏服务器的延迟。 |
| 使用订阅服务 | 如果需要从同一 IP 登录，可选择 ISP 代理或数据中心代理。要查看您的服务在不同地区显示的订阅价格和币种，请选择 Standard Residential。 |
| 加密货币交易所和 API 访问 | 如果交易所允许使用代理，且 API 密钥需要绑定 IP，可选择数据中心代理或 ISP 代理。续订原订单后，IP 地址保持不变。 |
| 网店和电商平台 | 使用 Standard Residential 可以比较不同城市的商品价格和库存。如果需要定期检查大量商品，可将流量费用与同期的 [Unlimited](our-products/residential-proxies/unlimited-residential-proxy.md) 套餐价格进行比较。 |
| 排查特定运营商网络中的问题 | 在 [Premium Residential](our-products/residential-proxies/premium-residential.md) 中选择客户所在的城市和运营商。然后在同一城市换一家运营商再测一次。 |

购买前请查看目标平台的规则和 [ShardX 的使用限制](our-products/restrictions.md)。

<figure>
  <picture>
    <source srcset=".gitbook/assets/shardx-products_black.svg" media="(prefers-color-scheme: dark)">
    <img src=".gitbook/assets/shardx-products_white.svg" alt="ShardX 产品与工具">
  </picture>
  <figcaption><p>ShardX 的代理服务、浏览器工具和检测服务</p></figcaption>
</figure>

***

## 我们的产品

### [<mark style="color:green;">住宅代理</mark>](our-products/residential-proxies/)

来自家庭和移动运营商的 IP 地址，可配置地区、会话类型和连接参数。适合需要丰富地址资源和普通用户网络特征的任务。

### [<mark style="color:orange;">数据中心代理</mark>](our-products/datacenter-proxies.md)

提供独享 IP 的高速静态代理。适合长时间会话，以及需要稳定连接、高速和固定地址的任务。

### [<mark style="color:blue;">ISP 代理</mark>](our-products/isp-proxies.md)

部署在互联网服务提供商网络中的静态地址。它兼具数据中心代理的稳定性和 ISP 网络特征，并只分配给一个客户。

### [<mark style="color:red;">移动代理</mark>](our-products/mobile-proxies.md)

支持选择国家和运营商的移动网络代理。可通过链接切换 IP，具体参数取决于所选套餐和地区。

### [<mark style="color:purple;">ShardExtension Proxy Manager</mark>](our-products/shardextension.md)

适用于 Chrome、Firefox 和 Chromium 浏览器的扩展。可保存代理配置、切换并测试连接，还能通过定时器或快捷键轮换移动代理 IP。

### [<mark style="color:purple;">ShardBrowser</mark>](our-products/shardx-launcher.md)

用于隔离浏览器配置的现代防关联浏览器，可为每个配置使用一致的指纹和独立代理。支持 Windows、macOS 和 Linux，并提供本地 HTTP API、CDP、Puppeteer、Playwright 以及用于自动化的 MCP 服务器。

### [<mark style="color:purple;">IP Checker</mark>](our-products/ip-checker.md)

用于检测 IP 地址、UDP、FakeISP 特征、WebRTC 行为和浏览器配置参数。可在开始工作前确认连接状态。

### [<mark style="color:purple;">Proxy Tester</mark>](our-products/proxy-tester.md)

检测代理可用性、响应时间、出口 IP 和 UDP 支持。可快速测试单个地址或代理列表。
