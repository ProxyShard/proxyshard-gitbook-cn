---
description: "通过 p0f 网络指纹伪装，使代理的 TCP/IP 特征与所选操作系统保持一致。"
icon: fingerprint
---

# 网络指纹伪装 (p0f)

## p0f 是什么以及它为何重要

网站可以根据 TCP/IP 参数推测建立连接的操作系统。这些参数包括 TTL、MSS、TCP 窗口大小和 TCP 选项，共同构成网络指纹。

使用代理时，由代理服务器与网站建立连接。例如，Windows 电脑上的浏览器可能在 `User-Agent` 中报告 Windows，而代理的网络指纹可能符合 Linux 的特征。

## ShardX 如何解决这个问题

ShardX 支持直接在控制面板中修改 p0f 指纹。选择目标操作系统后，代理服务器会使用与该系统相符的 TCP/IP 参数发送数据包。

可用的伪装选项：

| 值 | 描述 |
| --- | --- |
| **Unset** | 默认指纹（Linux） |
| **Windows 10** | Windows 10 指纹 |
| **Windows 11** | Windows 11 指纹 |
| **Mac OS** | macOS 指纹 |
| **Linux** | Linux 指纹 |
| **iOS** | iOS 指纹 |
| **Android** | Android 指纹 |

### ISP 和数据中心代理

打开订单，点击 `p0f`，然后为每个 IP 选择所需的操作系统。ISP 和数据中心代理的设置方式相同。

<figure>
  <picture>
    <source srcset="../.gitbook/assets/p0f-datacenter-isp_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/p0f-datacenter-isp_white.png" alt="ISP 和数据中心代理的 p0f 设置">
  </picture>
</figure>

### 移动代理

在 `Signature` 字段中选择代理应使用的操作系统指纹。更改设置后，点击 `Restart` 重启代理。

<figure>
  <picture>
    <source srcset="../.gitbook/assets/p0f-mobile_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/p0f-mobile_white.png" alt="为移动代理选择网络指纹">
  </picture>
</figure>

部分移动代理地区暂不支持 p0f 伪装。当前列表请参阅[限制](restrictions.md)。

### Premium Residential

在 Premium Residential 中，`Device OS` 参数会按设备操作系统筛选代理池。该功能用于筛选代理池，不会伪装网络指纹。

<figure>
  <picture>
    <source srcset="../.gitbook/assets/p0f-premium-residential_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/p0f-premium-residential_white.png" alt="按 Device OS 筛选 Premium Residential 代理">
  </picture>
</figure>

`Device OS` 的可用性取决于地区。详情请参阅[限制](restrictions.md)。

{% hint style="warning" %}
更改 p0f 前，请关闭所有通过该代理建立的连接。旧连接仍会使用原来的指纹，并可能影响新设置生效。修改后请等待 2-3 分钟，再重新连接。
{% endhint %}

## 注册账号时的验证

我们与 [Vision Browser](../setup-guides/antidetect-browsers/vision-browser.md) 的开发者一起测试了注册流程。我们使用同一个浏览器配置文件，只更改了 p0f 设置。其中一次，平台要求扫描二维码。另一次，平台要求提供手机号码。

即使手动注册，平台也可能要求额外验证。验证方式由平台决定。仅凭二维码或手机号码验证提示无法判断连接是否安全。

## 配置示例

* [Vision Browser](../setup-guides/antidetect-browsers/vision-browser.md) 或免费的 [ShardBrowser](shardx-launcher.md)。两款浏览器都支持 UDP。
* 启用了 p0f 的 [ShardX ISP 代理](isp-proxies.md)。

浏览器向网站提供系统信息。p0f 设置会改变连接的网络指纹，ISP 代理则提供住宅网络运营商的 IP 地址。

## 支持情况

p0f 伪装和设备筛选适用于以下产品：

* [数据中心代理](datacenter-proxies.md)
* [ISP 代理](isp-proxies.md)
* [移动代理](mobile-proxies.md)
* [Premium Residential](residential-proxies/premium-residential.md) - 通过 [Device OS](residential-proxies/#dai-li-she-zhi) 参数筛选设备，不提供 p0f 伪装

{% hint style="warning" %}
p0f 伪装在某些[移动代理](mobile-proxies.md)上不可用。请参阅[限制](restrictions.md)页面上的完整限制列表。
{% endhint %}
