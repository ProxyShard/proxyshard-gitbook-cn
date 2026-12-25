---
description: "如何在控制面板中选择代理设置，从 Proxy List 复制连接字符串并将其添加到浏览器或应用。"
icon: code
---

# 住宅代理连接字符串

打开住宅代理订单，进入 `Configuration` 选项卡。选择所需设置后，控制面板会自动生成包含服务器地址、端口、用户名和密码的连接字符串。

## 在控制面板中生成连接字符串

1. 在 `Location` 下的 `Country` 字段中选择国家或地区。如果不限国家或地区，保留 `Random`。
2. 在 `Session & filters` 中，若希望在会话期间使用同一 IP，请选择 `Sticky`。若允许每次新建连接时更换 IP，请选择 `Rotating`。Premium 套餐还提供 `Static IP`。
3. 在 `Connection` 中选择协议（`Protocol`）、中继服务器（`Relay`）和端口（`Port`）。`Host` 会显示服务器地址。在 `Amount` 中填写需要生成的字符串数量，只需要一条时保留 `1`。
4. 点击 `Generate proxy`。设置区域下方会出现 `Proxy List`。
5. 在 `Format` 中选择应用支持的格式，例如 `ip:port:login:password`。点击 `Copy all`，然后将字符串粘贴到[浏览器或应用](../../setup-guides/getting-started.md)中。

如果 `Amount` 大于 1，`Copy all` 会复制整个列表。点击 `Export All` 可将列表导出为文件。要在下次使用相同设置，请在 `Proxy settings` 中点击 `Save preset`。

点击 `Check IP` 可查看出口 IP、所在地区及运营商。

## 在应用中填写连接信息

例如，使用 Premium 套餐，选择 `Country → Random`、`Session → Sticky`、`Protocol → HTTP`、`Relay → Europe` 和端口 `8080` 后，生成的连接字符串可能如下。

```text
relay-eu.shardx.com:8080:plan-premium-country-any-sid-demo01:aaaBBBccc123
```

示例中的用户名和密码仅供演示。连接时请从您的 `Proxy List` 中复制实际的连接信息。如果应用要求分项填写，请按本例选择 `HTTP`，然后依次填写以下内容。

| 字段 | 示例值 |
| --- | --- |
| 服务器 | `relay-eu.shardx.com` |
| 端口 | `8080` |
| 用户名 | `plan-premium-country-any-sid-demo01` |
| 密码 | `aaaBBBccc123` |

请复制完整的用户名，包括 `-sid-` 后面的所有内容。本例选择了 `Relay → Europe`，因此连接会经过欧洲的中继服务器。出口 IP 所在的国家或地区由 `Country` 决定。选择 `Random` 时，出口设备也可能位于欧洲以外。

## 修改位置和会话

在 `Configuration` 中修改设置，再次点击 `Generate proxy` 并复制新字符串。如果需要使用达拉斯的 IP 建立 30 分钟的会话，请使用以下设置。

| 控制面板字段 | 设置 | 用户名片段示例 |
| --- | --- | --- |
| `Country` | `United States` | `-country-us` |
| `Region` | `Texas` | `-region-texas` |
| `City` | `Dallas` | `-city-dallas` |
| `Session` | `Sticky` | `-sid-demo02` |
| `TTL` | `1800` | `-ttl-1800` |

控制面板会自动生成 `-sid-` 后的会话 ID。要再次连接到同一会话，请使用已保存的字符串。`TTL` 为 `0` 时，会话有效期为 24 小时。在 `Sticky` 模式下，如果设备提前离线，IP 可能会改变。

如果用户名以 `rp_` 开头，请在[配置文件](profiles.md)中修改设置。连接字符串保持不变。

## 在 Premium 上选择运营商和操作系统

在 `Location` 中，通过 `ISP` 选择运营商，或通过 `ISP type` 选择网络类型。省/州和城市可以保留为 `Random`。如需指定操作系统，请在 `Session & filters` 下选择 `Device OS`。以下三个示例相互独立。

| 控制面板字段 | 设置 | 用户名片段示例 |
| --- | --- | --- |
| `ISP` | `Comcast` | `-isp-comcast_cable` |
| `ISP type` | `Mobile` | `-type-mobile` |
| `Device OS` | `Windows` | `-os-windows` |

## 设置速度门槛

在 Standard 和 Premium 套餐中，选择 `Sticky` 模式，然后将 `Speed` 设为 `Medium`（至少 10 Mbps）或 `High`（至少 25 Mbps）。此时会显示 `Fallback`。如果可以接受较慢的设备，请保留 `Best`。如果必须达到所选速度门槛，请选择 `Off`。

| Speed | Fallback | 用户名片段 | 未达到目标速度时 |
| --- | --- | --- | --- |
| `Medium` | `Best` | `-speed-medium-fallback-best` | 选择速度低于 10 Mbps 但最接近该值的设备 |
| `Medium` | `Off` | `-speed-medium` | 无设备达到 10 Mbps 时连接失败 |
| `High` | `Best` | `-speed-high-fallback-best` | 选择速度低于 25 Mbps 但最接近该值的设备 |
| `High` | `Off` | `-speed-high` | 无设备达到 25 Mbps 时连接失败 |

选择 `Speed → Off` 后，代理不会按速度筛选设备。即使用户名中包含 `-fallback-best`，`Fallback` 也不会生效。[了解速度筛选方式](how-to-use-residential-proxies.md)

## 在 Premium 中启用 Static IP

在 `Session & filters` 中选择 `Session → Static IP`，设置 `TTL` 后点击 `Generate proxy`。生成的用户名中会出现 `-session_mode-2`。

```text
relay-eu.shardx.com:8080:plan-premium-country-any-sid-demo07-session_mode-2:aaaBBBccc123
```

{% hint style="warning" %}
如果设备离线，会话仍会绑定到原设备，直到 `TTL` 到期。只有设备在此期间重新上线，您才能继续使用原 IP 连接。`TTL` 到期后，代理会在下次连接时选择另一台设备。
{% endhint %}

## 如何只选择支持 UDP 的设备

在 `Connection` 中选择 `Protocol → SOCKS5`，打开 `UDP` 开关并点击 `Generate proxy`。用户名末尾会出现 `-udp`。无论使用哪种会话模式，打开开关后，代理只会选择支持 UDP 的设备。关闭开关后，代理不再按 UDP 支持情况筛选设备。

以下示例使用 Premium 套餐，选择 `Static IP`、美国运营商 Comcast 和 `Device OS → Windows`。

```text
relay-eu.shardx.com:1080:plan-premium-country-us-isp-comcast_cable-sid-demo08-os-windows-session_mode-2-udp:aaaBBBccc123
```

应用必须支持 `UDP ASSOCIATE`。错误 `4004` 表示当前会话的设备不支持 UDP。请查看[相关限制](../restrictions.md)，打开 `UDP` 并重新生成连接字符串。

## 集成参数

控制面板生成的字符串包含用户名和密码。通过 API 可在[订单详情](https://docs.shardx.com/cn/shardx-api/residential-proxies#get-user-api-proxies-profile)的 `proxy_username` 和 `proxy_password` 字段中获取。对于[子用户](users.md)，请使用其 `username` 和 `proxy_password`。连接字符串中无需填写 API 密钥。

标准格式是在用户名后按 `-key-value` 追加参数。值中不能包含连字符。例如，只指定国家时可追加 `-country-us`。

`sid` 长度为 1 至 64 个字符，可使用英文字母、数字和下划线。ID 区分大小写，因此 `shop01` 和 `Shop01` 是两个不同的会话。要复用会话，请保持 `sid` 和其他设置不变。

`ttl` 设置会话时长，范围为 60 至 86,400 秒。可直接填写秒数，也可用 `h`、`m` 和 `s` 表示小时、分钟和秒。`-ttl-1800` 与 `-ttl-30m` 等效。控制面板中 `TTL` 设为 `0` 表示 24 小时。要在字符串中明确指定一天，请使用 `-ttl-86400`。

在 `Sticky` 模式下，控制面板会在用户名中添加会话 ID（例如 `-sid-demo02`），不添加 `session_mode` 参数。使用 Premium 套餐的 `Static IP` 模式时，会话 ID 后还会加上 `-session_mode-2`，例如 `-sid-demo07-session_mode-2`。

通过 ShardX API 查询[国家或地区](https://docs.shardx.com/cn/shardx-api/residential-proxies#get-user-api-proxies-countries)、[省/州](https://docs.shardx.com/cn/shardx-api/residential-proxies#get-user-api-proxies-regions)、[城市](https://docs.shardx.com/cn/shardx-api/residential-proxies#get-user-api-proxies-cities)和[运营商](https://docs.shardx.com/cn/shardx-api/residential-proxies#get-user-api-proxies-isps)代码。指定城市时还需提供其所属国家或地区和省/州。选择运营商和网络类型时无需指定省/州和城市。

在 `-isp-` 后填写运营商的 `code`。系统筛选支持 `windows`、`macos`、`linux`、`android` 和 `ios`。
