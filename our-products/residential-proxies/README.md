---
description: "ShardX 住宅代理：比较 Standard、Premium 和 Unlimited 套餐、地区、价格与轮换模式。"
icon: house-signal
---

# 住宅代理

<mark style="color:purple;">住宅代理</mark>托管在真实的家庭设备上。它们非常适合使用大量家庭宽带运营商的 IP，并支持精细定位，直至运营商级别。\
您可以[在此处](../restrictions.md)查看产品限制。

{% hint style="info" %}
未使用的流量不会在月底失效；它会保留在订单中，直到全部用完。
{% endhint %}

{% hint style="warning" %}
设备离线时，`Sticky` 会话可能切换到另一个 IP。Premium 的 `Static IP` 会保留原 IP 绑定，但连接可能暂时中断。如需在整个租期内使用同一地址，请参阅[数据中心代理](../datacenter-proxies.md)或 [ISP 代理](../isp-proxies.md)。
{% endhint %}

{% embed url="https://dashboard.shardx.com/en/residential-main" %}

购买和付款的分步说明：[购买住宅代理](../../site-navigation/buying-and-renewing/buying-residential-proxies.md)。

## 套餐

| 参数              | [Standard](standard-residential.md) | [Unlimited](unlimited-residential-proxy.md) | [Premium](premium-residential.md) |
| --------------- | ------------------------------------ | ------------------------------------------- | --------------------------------- |
| 池大小            | 300k - 400k                          | 300k - 400k (= Standard)                    | 3.8M - 4.6M                       |
| 最大连接数         | 35,000                               | 5,000                                       | -                                 |
| 最大速度           | 不限速                               | 75 Mbps                                     | 不限速                            |
| [UDP 支持](../about-udp/) | 支持（美国除外；受[端口限制](../restrictions.md)） | 支持（美国除外；受[端口限制](../restrictions.md)） | 支持（[部分城市及 macOS/iOS 设备除外](../restrictions.md)） |
| [Device OS 筛选](../p0f-spoofing.md) | 不支持 | 不支持 | 支持 |
| [Speed 与 Fallback](how-to-use-residential-proxies.md) | 支持 | 不支持 | 支持 |
| [运营商与 ISP type](how-to-use-residential-proxies.md) | 不支持 | 不支持 | 支持 |
| [会话模式](how-to-use-residential-proxies.md) | Sticky, Rotating | Sticky, Rotating | Sticky, Rotating, Static IP |
| 无限套餐           | 无                                    | 有                                           | 无                                 |
| 计费方式           | 按 GB（按量付费）                      | 日 / 周 / 半月 / 月                          | 按 GB（按量付费）                    |
| 价格              | **$2 / GB**                          | **$30** / 天 · **$199** / 周 · **$399** / 半月 · **$699** / 月 | **$3 / GB** |

## 可用国家

### Standard 与 Unlimited Residential

共有 **165 个国家**，并提供 `Random` 选项以自动选择国家。

{% content-ref url="available-countries.md" %}
[available-countries.md](available-countries.md)
{% endcontent-ref %}

### Premium Residential

共有 **214 个国家**。

{% content-ref url="premium-available-countries.md" %}
[premium-available-countries.md](premium-available-countries.md)
{% endcontent-ref %}

## 如何购买

1. 在 `Residential Proxy` 中选择 `Standard`、`Residential Premium` 或 `Unlimited`。
2. 对于按流量计费的套餐，请输入所需的流量大小。
3. 如果有优惠码，请在 `Promocode` 中输入并点击 `Apply`。
4. 确认金额后点击 `Buy now`。

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-purchase-form_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-purchase-form_white.png" alt="购买住宅代理">
  </picture>
</figure>

订单付款和流量充值流程请参阅[购买住宅代理](../../site-navigation/buying-and-renewing/buying-residential-proxies.md)。

## 代理设置

基本连接只需选择 `Country` 并点击 `Generate proxy`。有关运营商选择、会话模式、`Speed`、`Fallback` 和 `UDP` 开关，请参阅[会话与筛选条件](how-to-use-residential-proxies.md)。

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-settings_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-settings_white.png" alt="住宅代理设置">
  </picture>
</figure>

1. `Country` 用于选择国家。
2. `Region` 用于选择国家内的地区。
3. `City` 用于选择城市。
4. 在 [Premium Residential](premium-residential.md) 上，`ISP` 用于选择运营商，`ISP type` 用于选择网络类型。无需指定省/州和城市。
5. 在 `Session` 中选择 `Sticky` 可在会话期间保持同一 IP，选择 `Rotating` 则每次新建连接时 IP 都可能变化。Premium 的 `Static IP` 在设备离线后仍保留原 IP 绑定。
6. `Protocol` 用于选择 `HTTP` 或 `SOCKS5`。
7. `Relay` 用于更换连接服务器。仅在出现连接问题时使用。
8. `TTL` 设置会话时长。控制面板中的 `0` 表示 24 小时。可手动输入 60 至 86,400 秒。例如，30 分钟应填 `1800`。
9. `Device OS` 按设备操作系统筛选 [Premium Residential](premium-residential.md) 地址池。
10. `Amount` 设置每次生成的连接字符串数量。
11. 在任意会话模式中开启 `UDP`，代理只会选择支持 UDP 的设备。关闭时不检查 UDP 支持情况。
12. `Generate proxy` 根据所选参数生成连接字符串。
13. `Proxy List` 显示已生成的连接字符串。可通过 `Format` 选择格式，并通过 `Copy all` 复制完整列表。

在 Standard 和 Premium 中，将 `Speed` 设为 `Medium` 表示至少 10 Mbps，`High` 表示至少 25 Mbps。`Fallback` 默认为 `Best`。如果没有设备达到门槛，代理会选择最接近目标的可用速度。如果不能接受更低的速度，请选择 `Fallback → Off`。此时没有设备达标就会连接失败。

如果没有速度要求，请保留 `Speed → Off`。此时 `Fallback` 不生效。

`Presets` 用于保存可重复使用的设置组合。配置各字段后点击 `Save preset`，下次生成代理时即可直接选择已保存的预设。

{% hint style="warning" %}
同时使用 `Device OS`、城市和运营商筛选会大幅缩小可用地址池。在 Tier 2 和 Tier 3 国家，可能找不到符合条件的 macOS 或 iOS 设备。
{% endhint %}

{% hint style="warning" %}
在 `Static IP` 模式下，若设备离线，请在 `TTL` 内等待其重新上线。若可接受其他 IP，请新建会话。
{% endhint %}

{% hint style="danger" %}
`Regenerate password` 会更换订单密码。请在应用中同步更新。旧密码无法再用于新连接。[子用户](users.md)的密码保持不变。
{% endhint %}

每次生成都会更新 `Proxy List` 的内容。只要凭据仍有效，以前复制的字符串就可以继续使用。

## 连接字符串格式

标准格式如下：

```text
host:port:username:password
```

* `host` 指定连接服务器，例如 `relay-eu.shardx.com`。
* `port` 用于连接服务器，本身不会决定最终 IP。
* `username` 包含登录名和所选参数。Sticky 会话还包含会话 ID `sid`。
* `password` 用于身份验证。

如需手动修改城市或会话时长，请查看[连接字符串示例](connection-string.md)。生成后即可添加到[浏览器或应用](../../setup-guides/getting-started.md)。

## 配置文件与用户

* [Profiles](profiles.md) 用于保存位置和会话模式、设置 IP 免密访问、限制流量以及获取更换 IP 的链接。
* [Users](users.md) 用于为同事分配单独的用户名和密码、设置流量上限并查看用量。

## 统计信息

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-statistics_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-statistics_white.png" alt="住宅代理统计信息">
  </picture>
</figure>

1. 打开 `Statistics` 选项卡。
2. 为 `Traffic Statistics` 图表选择时间范围。
3. 单独为 `Requests Statistics` 表格选择时间范围。

数据可能延迟 10 至 20 分钟显示，保留一个月。通过[统计 API](../../proxyshard-api/residential/statistics.md) 可查看各域名的用量、单个用户的统计数据和当前连接数。

## 适用于哪些任务

社交网络与多账户管理、加密货币交易所（Binance、Bybit 等）、Polymarket、网页抓取、SEO 监控、广告验证（ad verification）、电商分析、价格监控、地理定向网站测试。

## 住宅代理的优缺点

#### <mark style="color:green;">优点：</mark>

* **灵活计费** - 按量付费或无限订阅（Unlimited）
* **更换 IP** - 按需或按计时器（TTL）轮换地址
* **广泛的地理定位** - 可选择国家、地区、城市和运营商
* **家庭来源地址** - IP 注册在家庭宽带运营商名下
* **UDP 支持** - Standard、Unlimited 和 Premium 均可用，但需遵守各产品的限制

#### <mark style="color:red;">缺点：</mark>

* **可能出现速度下降** - 取决于终端设备的网络质量，这是该产品的特性
* **动态 IP** - 地址可能随时被切换；如需静态 IP，请参阅 [ISP](../isp-proxies.md) 或 [Datacenter](../datacenter-proxies.md)
* **不支持 p0f 伪装** - Premium Residential 仅提供 [Device OS 筛选](../p0f-spoofing.md)
* **UDP 限制** - Standard 和 Unlimited 在美国不支持 UDP；Premium 的部分城市及 macOS/iOS 设备不支持 UDP。此外还需遵守通用的[端口限制](../restrictions.md)

{% hint style="success" %}
需要支持 UDP 的静态地址？请选择 [ISP 代理](../isp-proxies.md)。
{% endhint %}

{% hint style="info" %}
代理配置说明请参阅[设置指南](../../setup-guides/getting-started.md)。
{% endhint %}
