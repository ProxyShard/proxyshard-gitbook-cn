---
description: "为用户分配独立的住宅代理访问权限、调整额度、查看剩余流量和更换密码。"
---

# 用户与代理访问权限

创建子用户可分配独立的用户名和密码并跟踪个人用量。控制面板中对应的选项卡为 `Users`。

额度限制用户用量。订单剩余 10 GB 时，为用户分配 2 GB 后订单仍有 10 GB。若没有其他连接，该用户使用 0.5 GB 后，其额度剩余 1.5 GB，订单剩余 9.5 GB。

如需将位置和会话设置绑定到一个用户名或通过 IP 认证，请使用[配置文件](profiles.md)。

## 分配访问权限

示例为 Premium 用户分配 2 GB。请传入 [API 密钥](../getting-started.md)和唯一操作 ID。连接中断后重试时请沿用同一 `Idempotency-Key`。

```http
POST /user/api/proxies/sub-user?proxy_type=premium
Authorization: Bearer <API_KEY>
Idempotency-Key: <OPERATION_UUID>
Content-Type: application/json

{"name": "Anna", "data": 2}
```

在 `data` 数组中找到用户记录。保存 `user_id` 以便管理用户。`first_name` 是列表中的显示名称。对于已升级的订单，请使用该用户的登录名 `username` 和密码 `proxy_password` 组装[连接字符串](../../our-products/residential-proxies/connection-string.md)。

## 查找用户并查看剩余流量

```http
GET /user/api/proxies/sub-users?proxy_type=premium&search=Anna&limit=20&offset=0
GET /user/api/proxies/sub-user/{user_id}?proxy_type=premium
```

第一个请求按名称或登录名搜索。`count` 是所有页面的匹配总数。查询下一页时，将 `offset` 增加 `limit`。第二个请求在 `data` 数组中返回用户记录。用户不存在时数组为空。

用户记录中的 `data` 表示总额度，`data_spent` 表示已用流量，`data_remain` 表示剩余额度，单位均为字节。订单升级后还会返回 `is_active`。每日及各域名的用量见[统计数据](statistics.md)。

## 调整额度

要增加 0.25 GB，请填入用户列表中的 `user_id`。

```http
POST /user/api/proxies/sub-user/{user_id}/data/add?proxy_type=premium
Authorization: Bearer <API_KEY>
Idempotency-Key: <OPERATION_UUID>
Content-Type: application/json

{"data": 0.25}
```

要减少额度，请使用 `POST /user/api/proxies/sub-user/{user_id}/data/subtract?proxy_type=premium`。增减操作都传入正数。原额度为 2 GB 时，增加 0.25 GB 后为 2.25 GB。

创建用户和调整额度时均可选择单位。

| 字段 | 取值 |
| --- | --- |
| `data` | 0.01 至 100,000 GB，最多两位小数。 |
| `data_bytes` | 整数字节数。例如，0.25 GB 等于 268,435,456 字节。 |

填写一个字段即可。同时提供时以 `data_bytes` 为准。调整额度后，`order.data_remain` 表示该子用户的剩余额度，单位为字节。若响应中没有 `order` 或其值为 `null`，请按 ID 查询用户。

创建用户或修改额度时未收到响应，请[使用相同的键重试](errors.md)。这些操作的幂等键保留 24 小时。

## 重命名或删除用户

要修改名称，请发送 `PATCH /user/api/proxies/sub-user/{user_id}?proxy_type=premium`，请求体为 `{"name": "Anna 2"}`。

删除用户请使用 `DELETE /user/api/proxies/sub-user/{user_id}`。重复删除同一用户也会返回成功。

## 更换密码

| 密码所属用户 | 请求 |
| --- | --- |
| 单个子用户 | `POST /user/api/proxies/sub-user/{user_id}/password?proxy_type=premium` |
| 订单所有者 | `POST /user/api/proxies/password?proxy_type=premium` |

在使用这些凭据的应用中更新密码。新密码由 `proxy_password` 返回。若响应中没有该字段，请按 ID 查询子用户，或查询所有者的[订单详情](README.md)。

控制面板的 `Regenerate password` 会更换订单密码。旧密码无法再用于新连接。子用户的密码保持不变。
