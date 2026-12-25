---
description: "创建住宅代理配置文件，使用用户名和密码或 IP 白名单连接，设置流量上限并通过链接更换 IP。"
icon: sliders
---

# 配置文件 (Profiles)

在 Standard 和 Premium 套餐中，配置文件的使用方式与[移动代理](../mobile-proxies.md)类似。只需将代理添加到应用一次，之后就可以在控制面板中修改设置。例如，更换城市后，下次连接会使用新城市的 IP，应用中的连接字符串保持不变。

`Profiles` 结合了 `Presets` 和 [Users](users.md) 的功能。您可以像使用预设一样保存地理位置、会话模式和筛选条件，还可以像管理单个用户一样，为每个配置文件设置流量上限并查看用量。

您可以使用用户名和密码连接，也可以从白名单中的 IP 地址连接。如需通过 IP 验证，请选择 `Access → IP whitelist`，在 `Allowed IPs` 中添加 IP 地址或子网。使用 `Sticky` 模式时，还可以在会话结束前通过链接更换 IP。

## 创建配置文件

在 Premium 订单中打开 [Profiles](https://dashboard.shardx.com/en/residential-premium?tab=profiles) 选项卡，点击右上角的 `Add profile`。

<figure><img src="../../.gitbook/assets/residential-profiles-empty.png" alt="尚未创建配置文件时的 Profiles 选项卡，右上角有 Add profile 按钮"></figure>

在 `Create profile` 窗口中输入名称并设置连接参数。

<figure><img src="../../.gitbook/assets/residential-profiles-create.png" alt="Create profile 窗口中的位置、会话、访问方式和流量上限设置"></figure>

| 字段 | 设置说明 |
| --- | --- |
| `Name` | 输入方便在列表中查找的名称，例如 `智利 / Windows`。 |
| `Country`, `Region`, `City` | 选择出口 IP 所在的国家或地区、省/州和城市。无需指定的字段保留 `Random` 即可。 |
| `ISP` | 在 Premium 订单中，选定国家或地区后即可指定运营商，无需选择省/州和城市。 |
| `ISP type` | Premium 支持选择网络类型。`Any` 允许使用任意住宅宽带运营商，`Mobile` 仅选择移动运营商。 |
| `Session` | 选择 `Rotating`，每次新建连接时 IP 都可能变化。选择 `Sticky` 可在会话期间保持同一 IP。 |
| `Session mode` | 在 Premium 中选择 `Sticky` 后会显示此字段，用于设置设备停止响应时的处理方式。 |
| `Device OS` | 在 Premium 中选择设备操作系统，例如 `Windows`。如果没有要求，请保留 `Unset`。 |
| `Access` | 选择 `Login and password` 使用用户名和密码连接，或选择 `IP whitelist` 允许指定 IP 访问。 |
| `Traffic limit (GB)` | 输入配置文件最多可用的流量，单位为 GB。留空时可使用订单的全部剩余流量。 |

### 设备离线后会怎样

在 Premium 配置文件中选择 `Session → Sticky`。随后显示的 `Session mode` 字段有两个选项。

* `Default(after 5sec)`。设备超过五秒未响应时，代理可以切换到其他 IP。
* `Static`。如果设备离线，会话仍会绑定到原设备，直到 `TTL` 到期。只有设备在此期间重新上线，您才能继续使用原 IP 连接。`TTL` 到期后，代理会在下次连接时选择另一台设备。

在代理生成器主界面中，`Static` 对应 [Static IP](how-to-use-residential-proxies.md)。

## 使用用户名和密码连接

在 `Access` 中选择 `Login and password`，然后点击 `Create`。连接时使用配置文件的用户名（格式为 `rp_…`）和订单密码。无需在用户名中添加位置和会话模式。

## IP 认证

免密连接需要提供访问 ShardX 的计算机或服务器的公网 IP。目标网站看到的是出口 IP，其所在国家或地区可在 `Country` 中单独选择。

1. 在 `Access` 中选择 `IP whitelist`。
2. 在 `Allowed IPs` 中输入 IP 地址或子网，每行一条，最多 64 条。可填写单个 IP 地址（`203.0.113.7`）或 CIDR 格式的子网（`198.51.100.0/24`）。
3. 点击 `Create`。

<figure><img src="../../.gitbook/assets/residential-profiles-ip-whitelist.png" alt="智利配置文件，使用 Besthost Spa 网络、Rotating 会话、Windows 设备和 IP 认证"></figure>

示例中选择了 `Rotating` 和 `Windows`。代理会在智利的 Besthost Spa 网络中查找 Windows 设备。每次新建连接时出口 IP 都可能变化，`Allowed IPs` 中的地址保持不变。

{% hint style="info" %}
如果将办公室的公网 IP 加入白名单，所有通过该 IP 上网的设备都可以连接到配置文件的端口。
{% endhint %}

## 复制连接字符串

在 `Profiles` 选项卡的 `Name` 列中找到配置文件，在 `Location` 中确认国家或地区和运营商。在列表上方选择字符串格式和协议（`HTTP` 或 `SOCKS5`）。点击 `Endpoint` 列中的 `Copy string`，然后将字符串粘贴到[应用](../../setup-guides/getting-started.md)中。

<figure><img src="../../.gitbook/assets/residential-profiles-list.png" alt="已创建的配置文件，显示服务器和端口、允许访问的 IP、换 IP 链接、位置和剩余流量"></figure>

如果使用 IP 认证，且应用要求分项填写，请输入配置文件 `Endpoint` 中的服务器地址和端口。图中服务器为 `relay-eu.shardx.com`，端口为 `10000`。HTTP 和 SOCKS5 使用同一端口。用户名和密码留空。

如果连接失败，请核对设备的公网 IP 是否在 `Access` 列中。从办公室网络切换到家庭网络时，公网 IP 可能会变化。

## 编辑配置文件

点击配置文件所在行右侧的 `⋮`，选择编辑。可修改的字段与创建时相同。保存后，新连接将使用更新后的设置。

例如，服务器公网 IP 变化后，请在 `Allowed IPs` 中替换旧地址。更改白名单不会改变配置文件的端口。

## 流量上限

同一订单中的配置文件共用订单流量。设置上限不会为配置文件预留流量。`Traffic limit (GB)` 一栏显示配置文件的剩余流量和上限，页面顶部的 `Traffic remaining` 显示订单剩余流量。

图中配置文件的 12 GB 额度尚未使用，但订单只剩 5 GB，因此在下次充值前，这个配置文件最多可以使用 5 GB。如果其他连接用掉 1 GB，就只剩 4 GB。

如果配置文件的额度已用完，但订单仍有剩余流量，请点击 `⋮` 编辑配置文件，提高 `Traffic limit (GB)` 并保存。若订单流量已耗尽，请点击 `Add Traffic` [为订单补充流量](../../site-navigation/buying-and-renewing/buying-residential-proxies.md)。

## 通过链接更换 IP

在 `Sticky` 模式下，您可以在会话结束前更换 IP。创建配置文件后，链接会显示在 `IP rotation link` 列。

1. 点击链接旁的复制图标。如果应用有用于更换 IP 的 URL 字段，请将链接粘贴到该字段中。
2. 需要新 IP 时，在应用中更换 IP，或在浏览器中打开一次链接。该配置文件的现有连接将重新建立。

图中使用的是 `Rotating` 模式，代理会为每个新连接选择 IP，无需每次连接前打开链接。

{% hint style="warning" %}
持有链接的任何人都可以更换配置文件的 IP。如果误发了链接，请点击 `Reissue`。系统会生成新链接，旧链接随即失效。
{% endhint %}

每秒最多访问一次链接。

## 通过 ShardX API 管理配置文件

Standard 和 Premium 用户都可以通过 API 创建和修改配置文件，无需经销商资格。

从控制面板复制 [API 密钥](../../proxyshard-api/getting-started.md)，向 `https://user-api.shardx.com` 发送请求。以下示例使用 Premium 套餐（`proxy_type=premium`）。Standard 套餐请使用 `proxy_type=standart`。可在[订单详情](https://docs.shardx.com/cn/shardx-api/residential-proxies#get-user-api-proxies-profile)中查看套餐和剩余流量。

### 创建或修改配置文件

生成一个 UUID，填入 [PUT 请求地址](https://docs.shardx.com/cn/shardx-api/residential-proxies#put-user-api-proxies-profiles-profile_id)。在 `name` 中填写配置文件名称。这是请求体中唯一的必填字段。以下示例会在达拉斯选择一台支持 UDP 的设备，`Sticky` 会话最长持续 30 分钟。

```http
PUT /user/api/proxies/profiles/4a60327b-5306-4f66-8175-2a733426a521?proxy_type=premium
Authorization: Bearer <API_KEY>
Content-Type: application/json

{
  "name": "Dallas",
  "country": "us",
  "region": "texas",
  "city": "dallas",
  "sticky": true,
  "ttl_secs": 1800,
  "udp": true
}
```

请求成功后，API 返回 `200`。请查看 `profile.connection.auth` 中的认证方式。

* `password`。使用 `profile.connection` 中的 `host`、`login` 和 `http_port` 或 `socks5_port`，密码为订单的 `proxy_password`。
* `ip`。如需免密连接，请在请求中传入 `"allowed_ips": ["203.0.113.7"]`，并将示例地址替换为自己的公网 IP。连接时使用 `profile.connection` 中的 `host` 和 `port`。

如需[按速度筛选](how-to-use-residential-proxies.md)，请设置 `"sticky": true`，并传入 `"speed": "medium"` 或 `"speed": "high"`。如果可以接受较低的速度，请加上 `"fallback": "best"`。Premium 的 `Static IP` 对应 `"sticky": true` 和 `"session_mode": 2`。Premium 的 `os` 筛选在 `Sticky` 和 `Rotating` 模式下均可使用。

要修改配置文件，请使用同一个 UUID 发送 `PUT` 请求，并提交修改后的完整配置。更改对新连接生效。要查找现有配置文件的 UUID，请查看[配置文件列表](https://docs.shardx.com/cn/shardx-api/residential-proxies#get-user-api-proxies-profiles)中对应记录的 `profile` 字段。

### 调整流量上限

要将新配置文件的流量上限设为 1 GB，请在请求中加入 `"cap_bytes": "1073741824"`。此字段以字符串形式接收字节数。

如需[调整已有配置文件的流量上限](https://docs.shardx.com/cn/shardx-api/residential-proxies#post-user-api-proxies-profiles-profile_id-data-op)，请将 `{profile_id}` 替换为配置文件的 UUID，并为 `<OPERATION_UUID>` 单独生成一个 UUID。以下请求会将上限增加 0.5 GB。

```http
POST /user/api/proxies/profiles/{profile_id}/data/add?proxy_type=premium
Authorization: Bearer <API_KEY>
Idempotency-Key: <OPERATION_UUID>
Content-Type: application/json

{"data": 0.5}
```

要调低上限，请将 `add` 改为 `subtract`。每次新操作都要生成新的 `Idempotency-Key`。如果没有收到响应，请在七天内使用原来的 `Idempotency-Key` 重发同一请求，以免重复调整上限。`profile.traffic.left_bytes` 显示剩余流量，单位为字节。

### 通过 API 更换 IP

1. 发送 `GET /user/api/proxies/profiles?proxy_type=premium` 获取[配置文件列表](https://docs.shardx.com/cn/shardx-api/residential-proxies#get-user-api-proxies-profiles)。如果目标配置文件已有 `rotation.url`，请使用该链接并跳到第 3 步。
2. 如果 `rotation` 或 `rotation.url` 为 `null`，请发送 `POST /user/api/proxies/profiles/{profile_id}/rotation?proxy_type=premium` [生成链接](https://docs.shardx.com/cn/shardx-api/residential-proxies#post-user-api-proxies-profiles-profile_id-rotation)。保存响应中的 `profile.rotation.url`。重新生成链接后，旧链接会失效。
3. 如需更换 `Sticky` 会话的 IP，向已保存的链接发送一次 [`GET /user/api/rotate/{token}`](https://docs.shardx.com/cn/shardx-api/residential-proxies#get-user-api-rotate-token) 或 [POST](https://docs.shardx.com/cn/shardx-api/residential-proxies#post-user-api-rotate-token) 请求即可，无需 API 密钥。返回 `204 No Content` 且响应体为空，表示请求成功。该配置文件的现有连接将重新建立。

如需[撤销链接](https://docs.shardx.com/cn/shardx-api/residential-proxies#delete-user-api-proxies-profiles-profile_id-rotation)，请向第 2 步的地址发送带有 API 密钥的 `DELETE` 请求。配置文件仍可使用。[删除配置文件](https://docs.shardx.com/cn/shardx-api/residential-proxies#delete-user-api-proxies-profiles-profile_id)会停用其用户名和端口，并断开现有连接。

### 错误排查

**创建或修改配置文件**

| HTTP | 响应示例 | 处理方法 |
| --- | --- | --- |
| `400` | `User don't have active order with this proxy type` | 检查所选套餐是否有有效订单。这条消息以纯文本形式返回。 |
| `401` | `{"success":false,"message":"Invalid API key"}` | 检查 `Authorization: Bearer <API_KEY>` 请求头中的密钥。 |
| `502` | `{"success":false,"message":"Temporarily unavailable, retry later"}` | 请稍后使用相同的 UUID 和设置重新发送 `PUT` 请求。 |

如果 `400` 响应为 JSON 格式，请查看 `code`。例如，`speed_off` 表示当前订单不支持速度筛选。请从请求中移除 `speed` 和 `fallback`。

如果收到 `409`，请查看 `idempotency_state`。`in_progress` 表示操作仍在进行。若值为 `unknown`，请先在配置文件列表中确认操作结果。如果修改 `allowed_ips` 时出现地址冲突，请移除与同一端口上其他配置文件的地址范围重叠的 IP 或子网。修改列表时端口保持不变。

**通过链接更换 IP**

| HTTP | 响应示例 | 处理方法 |
| --- | --- | --- |
| `404` | `{"success":false,"message":"Rotation link not found"}` | 检查配置文件列表中的 `rotation.url`。原链接可能已被替换或撤销。 |
| `429` | `{"success":false,"message":"Not more than once a second"}` | 同一链接的两次请求至少间隔一秒。检查是否有多个应用同时调用该链接。 |
| `503` | `{"success":false,"message":"Rotation is temporarily unavailable"}` | 暂时无法更换 IP。请稍后使用同一链接重试。 |

如果应用无法连接到 HTTP 代理，请查看 `X-Error-Code` 和 `X-Error-Message` 响应头。状态码 `407` 和错误代码 `1004` 表示流量已用完，请检查订单剩余流量和配置文件的流量上限。

如果收到 `503`，错误代码 `4001` 表示所选地区没有符合条件的设备，`4004` 表示当前会话的设备不支持 UDP。[查看全部代理错误代码](https://docs.shardx.com/cn/shardx-api/residential-proxies)。
