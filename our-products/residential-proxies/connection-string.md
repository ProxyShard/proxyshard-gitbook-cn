---
description: "如何组装 ShardX 住宅代理连接字符串，设置位置、运营商、会话时长和 UDP 支持。"
icon: code
---

# 住宅代理连接字符串

如果已在控制面板中配置代理，点击 `Generate proxy` 并从 `Proxy List` 复制连接字符串。若要在应用中生成字符串或手动修改参数，可参考以下已升级订单的示例。

```text
relay-eu.shardx.com:8080:mylogin-country-us-region-texas-city-dallas-sid-shop01-ttl-30m:aaaBBBccc123
```

此字符串选择达拉斯，并将会话 `shop01` 的时长设为 30 分钟。用户名 `mylogin` 和密码 `aaaBBBccc123` 均为示例，请替换为您订单的凭据。

## 在应用中填写连接信息

如果应用要求分项填写，请按冒号拆分字符串。

| 字段 | 示例值 |
| --- | --- |
| 服务器 | `relay-eu.shardx.com` |
| 端口 | HTTP 使用 `8080`，SOCKS5 使用 `1080`。 |
| 用户名 | `mylogin-country-us-region-texas-city-dallas-sid-shop01-ttl-30m` |
| 密码 | `aaaBBBccc123` |

服务器地址取决于 `Relay`。本例通过欧洲服务器连接，目标网站看到的是美国所选位置的出口 IP。

控制面板生成的字符串包含用户名和密码。通过 API 可在[订单详情](../../proxyshard-api/residential/README.md)的 `proxy_username` 和 `proxy_password` 字段中获取。对于[子用户](users.md)，请使用其 `username` 和 `proxy_password`。连接字符串中无需填写 API 密钥。

## 修改位置和会话

标准格式是在用户名后按 `-key-value` 追加参数。值中不能包含连字符。例如，只指定国家时可追加 `-country-us`。

| 用户名 | 连接方式 |
| --- | --- |
| `mylogin-country-any` | 自动选择国家或地区。新建连接时 IP 可能变化。 |
| `mylogin-country-us` | 仅选择美国 IP，不绑定固定会话。 |
| `mylogin-country-us-sid-shop01` | 使用此用户名的连接共用同一个 Sticky 会话。 |
| `mylogin-country-us-sid-shop01-ttl-30m` | 会话时长设为 30 分钟。 |
| `mylogin-country-us-region-texas-city-dallas-sid-shop02-ttl-1800` | 达拉斯的另一个会话，时长以秒为单位。 |

`sid` 长度为 1 至 64 个字符，可使用英文字母、数字和下划线。ID 区分大小写，因此 `shop01` 和 `Shop01` 是两个不同的会话。要复用会话，请保持 `sid` 和其他设置不变。

`ttl` 设置会话时长，范围为 60 至 86,400 秒。可直接填写秒数，也可用 `h`、`m` 和 `s` 表示小时、分钟和秒。`-ttl-1800` 与 `-ttl-30m` 等效。控制面板中 `TTL` 设为 `0` 表示 24 小时。要在字符串中明确指定一天，请使用 `-ttl-86400`。

## 在 Premium 上选择运营商和操作系统

在 [API 目录](../../proxyshard-api/residential/README.md)中获取国家或地区、省/州、城市及运营商代码。指定城市时还需提供其所属国家或地区和省/州。选择运营商和网络类型时无需指定省/州和城市。

| 需求 | 用户名示例 |
| --- | --- |
| 选择美国 Comcast | `mylogin-country-us-isp-comcast_cable-sid-shop03` |
| 选择美国移动运营商 | `mylogin-country-us-type-mobile-sid-shop04` |
| 选择任意国家或地区的 Windows 设备 | `mylogin-country-any-sid-shop05-os-windows` |

在 `-isp-` 后填写运营商的 `code`。系统筛选支持 `windows`、`macos`、`linux`、`android` 和 `ios`。

## 设置速度门槛

在 Standard 和 Premium 中，`speed` 设置目标速度，`fallback` 决定只有较慢设备可用时如何处理。将下表中的字符串片段加在会话 ID 后。

| Speed | Fallback | 在用户名后追加 | 未达到目标速度时 |
| --- | --- | --- | --- |
| `Medium` | `Best` | `-speed-medium-fallback-best` | 选择低于且最接近 10 Mbps 的可用速度 |
| `Medium` | `Off` | `-speed-medium` | 无设备达到 10 Mbps 时连接失败 |
| `High` | `Best` | `-speed-high-fallback-best` | 选择低于且最接近 25 Mbps 的可用速度 |
| `High` | `Off` | `-speed-high` | 无设备达到 25 Mbps 时连接失败 |

在控制面板中选择 `Speed → High` 和 `Fallback → Best`，生成的用户名如下所示。

```text
plan-premium-country-any-sid-demo06-speed-high-fallback-best
```

如需严格限定速度至少为 25 Mbps，请移除 `-fallback-best`。无需添加 `-fallback-off`。

```text
plan-premium-country-any-sid-demo06-speed-high
```

再移除 `-speed-high` 即可停用速度筛选。缺少 `speed` 时，`-fallback-best` 不起作用。参阅[不同设置下的设备选择示例](how-to-use-residential-proxies.md)。

## 在 Premium 中启用 Static IP

在含 `sid` 的用户名中添加 `-session_mode-2`。设备离线时连接可能中断，但会话不会切换 IP。默认模式 `-session_mode-1` 允许在设备离线后切换 IP。

若控制面板中的用户名以 `plan-premium` 开头，请保留此前缀。下方 `Static IP` 示例会自动选择国家或地区。

```text
relay-eu.shardx.com:8080:plan-premium-country-any-sid-demo07-session_mode-2:aaaBBBccc123
```

若使用以 `rp_…` 开头的[配置文件](profiles.md)用户名，请直接在配置文件中修改设置。

## 要求设备支持 UDP

在用户名末尾添加 `-udp`，无需附加值。此标记适用于 `Sticky`、`Rotating` 和 `Static IP`。启用后只选择支持 UDP 的设备。省略时，设备可能支持 UDP，也可能不支持。

例如，在美国使用 `Static IP` 时，无需选择省/州和城市即可指定运营商、操作系统及 UDP 支持。

```text
relay-eu.shardx.com:1080:plan-premium-country-us-isp-comcast_cable-sid-demo08-os-windows-session_mode-2-udp:aaaBBBccc123
```

`-udp` 标记控制设备筛选。要传输 UDP 流量，请使用 SOCKS5 和支持 `UDP ASSOCIATE` 的应用。若设备不支持 UDP，代理会返回错误码 `4004`。请检查[套餐和位置限制](../restrictions.md)并使用新的 `sid` 重试。
