---
description: "创建住宅代理配置文件、允许 IP 认证、限制流量并生成更换 IP 的链接。"
---

# 配置文件与 IP 轮换

ShardX 在配置文件中保存连接设置。将达拉斯改为其他城市后，新连接会使用新位置，无需在各个应用中重新生成连接字符串。

已升级的 Standard 和 Premium 订单支持配置文件。请检查[订单详情](README.md)中的 `features_new` 和 `features.profiles`。

## 创建或修改配置文件

1. 为新配置文件生成并保存 UUID。示例使用 `4a60327b-5306-4f66-8175-2a733426a521`。
2. 在请求路径中填写 UUID，在 `proxy_type` 中填写套餐，在请求体中填写设置。`name` 为必填项。
3. 从响应的 `profile.connection` 中获取服务器、认证方式和连接端口。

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

示例将会话时长设为 30 分钟。`"udp": true` 只选择支持 UDP 的设备，`"udp": false` 则不检查 UDP 支持情况。省略 `sticky` 时默认为 `false`。

修改时使用相同 UUID 发送 `PUT`，并提供完整设置。重复发送相同请求体不会再次更改配置。API 会忽略未知字段和 `null` 值。检查 `profile` 或查询配置文件列表。

```http
GET /user/api/proxies/profiles?proxy_type=premium
```

在 `profiles` 数组中查找 `profile` 字段等于该 UUID 的记录。位置和会话参数由配置文件提供，无需追加到用户名。

## 速度与会话模式

按速度筛选时，请设置 `"sticky": true` 并指定 `speed`。`medium` 对应至少 10 Mbps，`high` 对应至少 25 Mbps。若允许在必要时使用较慢的设备，请添加 `"fallback": "best"`。

```json
{
  "name": "Germany High",
  "country": "de",
  "sticky": true,
  "speed": "high",
  "fallback": "best"
}
```

本例在德国查找速度至少为 25 Mbps 的设备。如果只有 12 和 17 Mbps 可选，就会选择 17 Mbps。省略 `speed` 时不考虑速度，`fallback` 也不生效。

在 Premium 上，`os` 同时适用于 `Rotating` 和 `Sticky`。例如，设置 `"sticky": false` 和 `"os": "windows"` 后，每个新连接都会使用 Windows 设备。

在 Premium 上设置 `"sticky": true` 后，可用 `session_mode` 控制设备离线时的行为。`1` 允许切换到其他 IP。`2` 对应控制面板中的 `Static IP`，设备暂时离线时仍保留原 IP 绑定，直至会话结束。

## 使用密码或 IP 认证

`allowed_ips` 为空时，请使用配置文件用户名 `rp_…` 和订单密码 `proxy_password`。`connection` 对象包含 `auth: "password"`、`host`、`login` 以及端口 `http_port` 和 `socks5_port`。

如果应用无法传递用户名和密码，请在 `allowed_ips` 中填写允许访问的客户端公网 IP。可使用单个 IP 或 CIDR 子网。以下请求体为同一配置文件启用 IP 认证。

```json
{
  "name": "Dallas",
  "country": "us",
  "region": "texas",
  "city": "dallas",
  "sticky": true,
  "ttl_secs": 1800,
  "udp": true,
  "allowed_ips": ["203.0.113.7", "198.51.100.0/24"]
}
```

请将示例地址换成应用连接 ShardX 时使用的公网 IP。出口 IP 所在的国家或地区仍由配置文件设置决定。

当 `connection.auth: "ip"` 时，HTTP 和 SOCKS5 均使用 `connection.host` 和分配的 `connection.port`，无需密码。所有共用获准公网 IP 的设备都能连接。

修改 IP 列表后端口不变。如果地址或子网与同一端口上其他配置文件的列表重叠，API 将返回 `409`。请移除重叠部分，或使用新 UUID 创建另一个配置文件。

## 流量上限

创建时可用十进制字符串指定字节上限。例如，`"cap_bytes": "1073741824"` 将用量限制为 1 GB。实际用量仍从订单流量中扣除。

如需将上限提高 0.5 GB，请将 `{profile_id}` 替换为配置文件 UUID 并传入唯一的 [Idempotency-Key](errors.md)。

```http
POST /user/api/proxies/profiles/{profile_id}/data/add?proxy_type=premium
Authorization: Bearer <API_KEY>
Idempotency-Key: <OPERATION_UUID>
Content-Type: application/json

{"data": 0.5}
```

要降低上限，请将 `add` 改为 `subtract` 并使用新的幂等键。通过 `data_bytes` 可精确指定字节数。两个字段同时存在时以 `data_bytes` 为准。

检查响应中的 `profile.traffic`。`own_limit` 表示是否有单独限额。`cap_bytes`、`spent_bytes` 和 `left_bytes` 分别以字符串形式返回上限、已用量和剩余量，单位为字节。

## 通过链接更换 IP

在 `Sticky` 模式下，访问现有链接即可在会话结束前更换 IP。重新生成链接会让所有应用中的旧链接失效。

1. 在 `GET /user/api/proxies/profiles?proxy_type=premium` 的响应中找到对应配置文件。若 `rotation.url` 中已有链接，将其复制到应用中，然后跳至第 3 步。
2. 若 `rotation` 为 `null`，则配置文件没有链接。若 `url` 为 `null`，则 API 无法显示链接。这两种情况下，请携带 API 密钥发送 `POST /user/api/proxies/profiles/{profile_id}/rotation?proxy_type=premium` 生成链接。将响应中的 `profile.rotation.url` 复制到应用中。
3. 要更换 IP，请向复制的链接发送一次请求，可使用 `GET /user/api/rotate/{token}` 或 `POST /user/api/rotate/{token}`。该配置文件的现有连接将重新建立。成功时返回 `204`，响应体为空。

{% hint style="warning" %}
任何持有链接的人都能在没有 API 密钥的情况下更换 IP。仅在浏览器中打开也会触发轮换。请勿公开链接或用它测试可用性。
{% endhint %}

每秒最多访问一次链接。收到 `429` 后请等待再试。`404` 表示链接未知或已撤销。收到 `503` 时请稍后重试。

若要撤销链接，请携带 API 密钥发送 `DELETE /user/api/proxies/profiles/{profile_id}/rotation?proxy_type=premium`。配置文件的 `rotation` 字段将变为 `null`。

## 删除配置文件

`DELETE /user/api/proxies/profiles/{profile_id}?proxy_type=premium` 停用配置文件的用户名和端口并断开其连接。若只需撤销链接，请使用以 `/rotation` 结尾的路径。
