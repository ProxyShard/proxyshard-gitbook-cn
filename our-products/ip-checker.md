---
description: "使用 ShardX IP Checker 检查 IP 地址、地理位置、ISP、网络类型、泄漏风险和代理质量。"
icon: magnifying-glass
---

# IP 检查器

<mark style="color:purple;">ShardX IP Checker</mark> 是一款免费工具，用于检查您的 IP 地址、地理位置、浏览器数据、WebRTC 泄漏以及浏览器配置文件质量。

{% embed url="https://shardx.com/ip-checker" %}

<figure>
  <picture>
    <source srcset="../.gitbook/assets/ip-checker-overview_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/ip-checker-overview_white.png" alt="IP Checker 概览">
  </picture>
</figure>

***

## 主要字段

### My IP address

所有网站都能看到您当前的外部 IP 地址。旁边显示国旗和复制按钮。如果代理连接正确，这应该是 <mark style="color:purple;"> 代理服务器 IP</mark>，而不是您的真实地址。

### Risk score

根据检测到的匿名问题计算风险分数。**分数越低越好。**

{% hint style="info" %}
打开详细诊断页面可查看每个参数的报告。
{% endhint %}

***

## General info

### Provider

拥有您的 IP 的互联网提供商 (ISP) 的名称。例如：`WYOCORE TECHNOLOGIES LLC`。如果您使用代理，此字段将显示代理服务器提供商。

### WebRTC IP

{% hint style="danger" %}
这是最重要的领域。如果显示 **“WebRTC 已泄露”**，则表示在代理处于活动状态时，您的真实 IP 对网站可见。更多详细信息：[WebRTC 泄漏的工作原理](about-udp/how-webrtc-leak-works.md)
{% endhint %}

<mark style="color:purple;">WebRTC</mark> 是用于 P2P 连接的浏览器协议。它可以绕过代理和 VPN 暴露真实 IP。该字段显示 <mark style="color:purple;">WebRTC</mark> 检测到的 IP。如果它与 **My IP address** 不同，则存在泄漏。

|状态 |这意味着什么 |
| ------------------- | ------------------------------------- |
| `WebRTC is leaked` |检测到泄漏；真实IP可见|
| `WebRTC is blocked` | WebRTC 被阻止；没有泄漏|
| _（空字段）_ |未检测到WebRTC；没有泄漏|

{% hint style="warning" %}
正常情况下，<mark style="color:purple;">WebRTC</mark> 应该显示代理 IP 地址本身。
{% endhint %}

### Fake ISP

检查提供商信息是否与 IP 地址的实际所有者一致。某些 VPN 服务可能会掩盖地址来源。`No` 表示提供商已被识别为真实提供商。

### Host

您的 IP 的反向 DNS 记录（PTR 记录）。显示哪个域名链接到该地址。

### Anonymizer

确定您的 IP 是否属于已知的匿名基础设施：VPN、代理或 Tor。 `No` 表示该 IP 未在匿名器数据库中列出。

***

## 浏览器状态报告

<figure>
  <picture>
    <source srcset="../.gitbook/assets/ip-checker-diagnostics_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/ip-checker-diagnostics_white.png" alt="IP Checker 详细诊断">
  </picture>
</figure>

详细诊断页面按严重程度显示浏览器和网络分析结果。要查看检测到的问题详情，请点击对应卡片上的 **View troubles**。

|水平|这意味着什么 |
| ------------ | -------------------------------------------------- |
| **关键** |严重泄漏；真实数据肯定曝光|
| **高** |严重问题；高去匿名化风险 |
| **中** |中等风险；可疑参数|
| **低** |风险低；轻微不匹配|
| **信息** |信息性；不影响匿名 |

### 检查参数

#### ISP / 连接类型

确定 IP 地址类型：`residential`（家庭）、`datacenter/hosting`（数据中心）或 `mobile`。数据中心地址被标记为 `medium`，因为它们很容易被具有严格反机器人策略的网站检测到。

> 示例：`ISP: IP 156.226.202.211 - datacenter/hosting (WYOCORE TECHNOLOGIES LLC), ASN AS214413`

{% hint style="info" %}
#### 这是数据中心代理的典型情况。如果您使用 ISP\Residential\Mobile 代理，此参数不应显示与数据中心相关的任何内容。
{% endhint %}

#### WebRTC 泄露

通过<mark style="color:purple;">WebRTC</mark> API检查浏览器是否暴露真实IP。如果检测到与代理不同的IP，则级别为`critical`。

#### 时区

将浏览器时区 (`Intl.DateTimeFormat`) 与 IP 地理位置进行比较。如果它们不匹配（例如，IP 来自德国，而浏览器显示 UTC+3），则表明使用了代理。

#### 语言

显示浏览器界面语言和首选语言列表（`navigator.language` 和 `navigator.languages`）。这些语言可能与 IP 所在国家或地区的主要语言不同。

#### 屏幕分辨率

分析屏幕分辨率和宽高比。非标准值可能表示虚拟机或无头浏览器。

#### 画布指纹

在页面上绘制隐藏元素并读取其像素哈希。每个设备的呈现方式都略有不同，从而创建了独特的指纹。修改过的或空的 Canvas 是反检测浏览器的标志。

#### WebGL / GPU

通过WebGL API读取显卡信息：`RENDERER`和`VENDOR`（例如`ANGLE (NVIDIA GeForce RTX...)`）。这可以暴露真实的硬件并帮助识别设备。

#### 音频指纹

通过 `AudioContext` 生成音频信号并读取其哈希值。它的工作原理与 Canvas 相同：它为每个设备创建唯一的指纹。反检测浏览器会替换该值。

#### 自动化/WebDriver

检查自动化指标：

* `navigator.webdriver` - 该标志由 Selenium、Puppeteer 和 Playwright 设置
* `chrome.runtime` 和其他 CDP 工件
* 非标准`window`属性

如果检测到，则级别为 `high` 或 `critical`。

#### 字体

通过 CSS 和 Canvas 检测已安装字体的列表。字体集对于每个操作系统和用户都是唯一的，即使 IP 发生变化也可用于识别。

#### Cookies/本地存储

检查浏览器中是否启用了 cookies 和 `localStorage`。禁用存储是一种非典型行为，通常出现在特殊配置中。

#### 请勿追踪 (DNT)

读取 `DNT` 标头值。它本身并不重要，但它是整个浏览器指纹的一部分。

#### 地理定位 API

检查 `navigator.geolocation` 是否可用以及它与 IP 地理位置的关联方式。无需请求确定地理位置的许可； API 的存在本身就已经提供了丰富的信息。

#### 硬件并发

`navigator.hardwareConcurrency` 是逻辑 CPU 核心数。非标准值（例如，`1`）是虚拟机的典型值。

#### 设备内存

`navigator.deviceMemory` 是以 GB 为单位的 RAM 量（四舍五入值）。与 `hardwareConcurrency` 一起，它有助于检测虚拟机或无头环境。

#### 平台

此项检查将 `navigator.platform`（`Win32`、`MacIntel`、`Linux x86_64`）与 `User-Agent` 中的信息进行比较。结果不一致可能表示浏览器报告的参数经过修改。

#### 广告拦截器

通过尝试加载已知的广告脚本来检测广告拦截器（uBlock、AdGuard 等）。这是整体指纹配置文件的一部分。

#### 深色模式

读取 `prefers-color-scheme` - 深色或浅色操作系统主题。这是一个小但稳定的指纹参数。

#### 触摸/指针

检查 `navigator.maxTouchPoints` 和指针类型（`mouse`、`touch`、`pen`）。如果用户代理指示移动设备但未检测到触摸屏，则这是模拟的标志。

***

## 如何读取结果

{% hint style="success" %}
**一切正常：** My IP address = 代理 IP，未检测到 WebRTC 或 WebRTC 已被阻止，Risk score = 0，ISP type = `residential`。
{% endhint %}

{% hint style="warning" %}
**数据中心代理正常：** ISP 类型 = `datacenter/hosting`。这是预期的，对于大多数任务来说不是问题。
{% endhint %}

{% hint style="danger" %}
**问题：** 如果 WebRTC 显示的 IP 与代理不同，则必须立即修复泄漏。

对于大多数任务，我们建议使用以下通用组合：\
ISP 代理 + 良好的反检测浏览器：[Vision](../setup-guides/antidetect-browsers/vision-browser.md) 或免费的 [ShardBrowser](shardx-launcher.md)
{% endhint %}



