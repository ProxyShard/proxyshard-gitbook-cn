---
description: "区分 ShardX API 错误与代理连接错误，重试请求并避免重复更改额度。"
---

# 错误与重试

先确定在哪一步出错。通过 `user-api.shardx.com` 查询订单或修改设置时，请检查 API 响应。应用无法通过代理连接时，请检查代理服务器的响应。

## API 拒绝请求

检查 `Content-Type`。JSON 响应通常在 `message` 中说明原因，部分错误还包含 `code` 字段。有些 `400` 响应为纯文本。

| 响应 | 检查方法 |
| --- | --- |
| `400 Invalid proxy type` | 检查 `proxy_type`。Standard 使用 `standart`，Premium 使用 `premium`。 |
| `400 User don't have active order with this proxy type` | 确认所选套餐有有效订单 |
| `400 profiles_not_for_plan` | 配置文件适用于 Standard 和 Premium |
| `400`，错误码为 `speed_off`、`isp_off`、`type_off` 或 `os_off` | API 拒绝了配置文件参数。查看[订单详情](README.md)并移除不受支持的参数。 |
| `401` | 在 `Authorization: Bearer <API_KEY>` 请求头中传入有效的 API 密钥 |
| `403`（按设备数筛选） | 确认账号能否使用经销商筛选条件 `min_count` 和 `max_count` |
| `404`（访问配置文件） | 检查 `features_new`。若为 `false`，请先升级订单再使用配置文件。 |
| `409`（保存配置文件） | 若响应包含 `idempotency_state`，按下文说明检查之前的请求。若提示地址冲突，请检查 `allowed_ips` 中的地址或子网是否与同一端口上其他配置文件的地址范围重叠。移除重叠部分或新建配置文件。 |
| `409`（修改用户名格式） | 若 `message` 中包含 `revision_conflict`，请[获取当前设置](resellers.md)，更新 `expected_revision` 后重试。 |

## 应用无法通过代理连接

HTTP 代理拒绝连接时，响应体为空。请查看响应头 `X-Error-Code` 中的 ShardX 错误码和 `X-Error-Message` 中的原因。例如，同样是 HTTP `503`，错误码 `4001` 表示找不到符合条件的设备，`4004` 表示会话设备不支持 UDP。

| ShardX 错误码 | 原因 | 处理方法 |
| --- | --- | --- |
| `1001` | 认证失败 | 检查代理用户名和密码或允许访问的 IP 列表 |
| `1003` | 用户名参数有误 | 对照[字符串格式](../../our-products/residential-proxies/connection-string.md)检查位置代码、分隔符和 `sid` |
| `1004` | 流量耗尽 | 检查订单剩余流量以及用户或配置文件的额度 |
| `2001` | 达到连接数上限 | 关闭闲置连接并查看[统计数据](statistics.md) |
| `4001` | 无匹配设备 | 移除运营商筛选条件，或将范围从城市扩大到省/州 |
| `4002` | 设备停止响应 | 重新连接。若允许更换 IP，请使用新的 `sid` 创建会话。 |
| `4004` | 会话设备不支持 UDP | 检查 [UDP 限制](../../our-products/restrictions.md)并开启 `UDP`。创建新 Sticky 会话时更换 `sid`。 |
| `9001` | 服务过载 | 2 秒后重新连接 |

SOCKS5 不返回错误文本。例如，`1001`、`1003` 和 `1004` 的认证状态相同。请用相同凭据通过 HTTP 端口重试以确定原因。完整列表见 [API 参考文档](https://docs.shardx.com/cn/shardx-api/residential-proxies)。

若代理已建立连接，错误来自目标网站，则 ShardX 错误码不适用。

## 断线后重试请求

假设为用户增加 1 GB 额度后未收到响应，服务器可能已完成修改。为避免重试时再增加 1 GB，请在**首次请求**中传入 `Idempotency-Key`。

1. 为本次操作生成唯一的幂等键（例如 UUID），通过 `Idempotency-Key` 请求头传入。
2. 若响应丢失，在键的有效期内使用相同的请求体和键重试原请求。
3. 发起新的充值操作时，即使额度相同，也要生成新的幂等键。

创建子用户或通过 `data/add`、`data/subtract` 调整额度时，幂等键保留 24 小时。`409` 表示请求仍在处理，或同一个幂等键对应了不同的请求数据。

配置文件操作和流量购买的幂等键保留 7 天。响应头 `Idempotency-Replayed: true` 表示 API 返回了已保存的结果。若 `409` 响应中包含 `idempotency_state`，请检查其值。`in_progress` 表示操作仍在进行。若为 `unknown`，请先检查配置文件或订单的当前状态，再执行新操作。`422` 表示该键已用于其他请求。

因限流收到 `429` 时，键不会被消耗。等待指定时间后，使用相同的键重试。
