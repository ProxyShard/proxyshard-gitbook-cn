---
description: "查看 ShardX 订单支持的功能，获取位置代码并组装住宅代理连接字符串。"
---

# 通过 API 使用住宅代理

获取订单的用户名和密码，选择位置并在应用中组装连接字符串。若要统一修改使用同一用户名的所有客户端的设置，请创建[配置文件](profiles.md)。

住宅代理 API 支持 Standard 和 Premium。`proxy_type` 的取值为 `standart`（Standard）或 `premium`（Premium）。示例使用相对路径时，基础地址为 `https://user-api.shardx.com`，请求头为 `Authorization: Bearer <API_KEY>`。更换 IP 的链接无需此请求头。

## 查看订单

使用 [API 密钥](../getting-started.md)发送请求。`curl` 示例从环境变量 `SHARDX_API_KEY` 读取密钥。

```bash
curl -sS 'https://user-api.shardx.com/user/api/proxies/profile?proxy_type=premium' \
  -H "Authorization: Bearer $SHARDX_API_KEY"
```

查询 Premium 订单详情时，使用单数形式 `GET /user/api/proxies/profile?proxy_type=premium`。要列出该订单中已保存的配置文件，请使用复数形式 `GET /user/api/proxies/profiles?proxy_type=premium`。

| 字段 | 说明 |
| --- | --- |
| `proxy_username` 和 `proxy_password` | 代理用户名和密码。如果用户名为 `null`，请从控制面板生成的字符串中复制。 |
| `data`, `data_spent`, `data_remain` | 订单所有者的总流量、已用流量和剩余流量，单位为字节。 |
| `plan`, `status`, `expires` | 订单升级后显示的套餐、状态及到期时间。`expires: null` 表示未设置到期时间。 |
| `features_new` | 是否已启用新功能。使用配置文件还需检查套餐及 `features.profiles`。使用[经销商格式](resellers.md)时，请检查 `login-format` 响应中的 `available`。 |
| `features` | 订单支持的设置。`null` 表示 API 暂时无法提供此信息。 |

检查 `features.isp` 可确认是否支持指定运营商，`features.type` 对应移动运营商，`features.os` 对应操作系统筛选。

订单中的 `features.speed` 是 `boolean` 类型的标记，无法据此确定所选的速度门槛或实际连接速度。要查看门槛，请在[连接字符串](../../our-products/residential-proxies/connection-string.md)中查找 `-speed-medium` 或 `-speed-high`，或查看[配置文件](profiles.md)中的 `speed` 字段。未设置门槛时，代理选择设备时不考虑速度。

代理字符串中不受支持的筛选条件会被忽略。保存含此类条件的配置文件时，API 会报错。例如，当 `features.os: false` 时，含 `os` 字段的请求会返回 `os_off`。

## 选择位置

以达拉斯 IP 为例，每一步都从 `results` 数组的匹配项中取出 `code`。`name` 用于界面显示。

```http
GET /user/api/proxies/countries?proxy_type=premium
GET /user/api/proxies/regions?proxy_type=premium&country_code=us
GET /user/api/proxies/cities?proxy_type=premium&country_code=us&region_code=texas
GET /user/api/proxies/isps?proxy_type=premium&country_code=us&region_code=texas&city_code=dallas
```

只需指定国家或地区时，完成第一个请求即可。要列出全国的运营商，向 `isps` 传入 `proxy_type` 和 `country_code` 即可。按省/州查询时加上 `region_code`。城市代码可能重复，因此指定城市时必须同时提供省/州。

订单升级前，仅 Premium 可查询运营商，且必须指定国家或地区、省/州及城市。升级后可按任一级别查询。连接时能否指定运营商请另行检查 `features.isp`。

四个目录均返回完整列表，`count` 表示记录数。升级后默认隐藏没有可用设备的位置。若收到 `count: 0` 和 `results: []`，请扩大范围，例如从城市扩大到省/州。经销商可[按设备数量筛选](resellers.md)。

### 筛选移动运营商

```http
GET /user/api/proxies/isps?proxy_type=premium&country_code=us&type=mobile
```

订单升级后，`type=mobile` 包含 `mobile` 和 `both`，`type=resi` 包含 `resi` 和 `both`。标为 `both` 的运营商会出现在两个列表中。还可将 `type` 传入 `countries`、`regions` 和 `cities`。

筛选只影响返回列表。Premium 连接要使用移动运营商，请在用户名中加入 `-type-mobile`。通过 API 创建配置文件时，同时传入 `"type": "mobile"` 和 `country`。选择运营商和网络类型无需指定省/州和城市。

## 组装连接字符串

使用欧洲中继服务器通过 HTTP 连接时，请将 `<LOGIN>` 和 `<PASSWORD>` 替换为订单用户名和密码。示例中的 `dallas01` 是自定义会话 ID。

```text
relay-eu.shardx.com:8080:<LOGIN>-country-us-region-texas-city-dallas-sid-dallas01-ttl-30m:<PASSWORD>
```

要在同一城市创建另一个会话，请将 `dallas01` 换成 `dallas02`。详见[连接字符串参数](../../our-products/residential-proxies/connection-string.md)。

## 为订单补充流量

按 GB 计费的订单流量耗尽后，提高用户或配置文件的额度也无法恢复连接。请从[订单列表](https://docs.shardx.com/cn/shardx-api/general)中获取 `order_id` 并替换 `{id}`，为订单补充流量。

{% hint style="warning" %}
该请求会从余额扣款。发送前请核对订单号和流量。首次请求就应附带唯一的 [Idempotency-Key](errors.md)。
{% endhint %}

```http
POST /user/api/orders/{id}/add-bandwidth
Authorization: Bearer <API_KEY>
Idempotency-Key: <OPERATION_UUID>
Content-Type: application/json

{"amount": 1}
```

示例购买 1 GB。`amount` 接受不超过 100,000 的整数，单位为 GB。如有优惠码，请填入 `promo_code`。

若返回 `502`，说明已扣款但流量未到账。请检查 `order_id` 和 `refunded`。若为 `true`，款项已退回余额。若为 `false`，请先提供订单号联系支持，再尝试购买。

## 管理订单

* [配置文件与 IP 轮换](profiles.md)介绍保存设置、IP 认证、流量上限和更换 IP 的链接。
* [用户与访问权限](users.md)介绍独立的用户名、密码和额度。
* [统计数据](statistics.md)介绍流量、各域名的请求数和当前连接数。
* [错误与重试](errors.md)说明如何排查失败原因并避免重复更改额度。

完整请求和响应结构见 [Residential Proxies 参考文档](https://docs.shardx.com/cn/shardx-api/residential-proxies)。
