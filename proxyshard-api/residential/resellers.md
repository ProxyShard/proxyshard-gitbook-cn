---
description: "ShardX 经销商如何按设备数筛选位置并自定义代理用户名格式。"
---

# 经销商设置

## 按设备数量查找位置

在 `countries`、`regions`、`cities` 和 `isps` 的响应中，`devices` 表示当前可用设备数。`null` 表示数量未知。父对象（如城市记录中的 `country`）不含此计数。

要查询美国境内至少有 50 台可用设备的州，请设置 `min_count=50`。

```http
GET /user/api/proxies/regions?proxy_type=premium&country_code=us&min_count=50
Authorization: Bearer <API_KEY>
```

用 `max_count` 指定上限。例如，`min_count=50&max_count=100` 包含两个边界值。请使用非负整数，上限不得低于下限。

订单升级后，目录默认隐藏没有设备的位置。传入 `min_count=0` 即可包含这些位置。升级前只有 Premium 支持按设备数筛选。无权限的账号使用这些条件时会收到 `403`。

## 自定义用户名格式

您可以重命名参数并自定义分隔符。例如，原本使用 `shop24-country-us-region-texas` 的客户端可以改用 `shop24_c-us_state-texas` 传递相同参数。登录名仍须放在开头。

更改会影响经销商及其所有子用户。请先确认各客户端正在使用的格式。

### 1. 获取当前设置

```http
GET /user/api/proxies/login-format?proxy_type=premium
Authorization: Bearer <API_KEY>
```

如果 API 返回 `{"success": true, "available": false}`，请确认您使用的是经销商账号，且订单已启用[新功能](README.md)。若 `available: true`，请保存当前 `revision`，供下次请求使用。

| 字段 | 含义 |
| --- | --- |
| `original` | 是否接受以 `plan-` 开头的字符串 |
| `standard` | 是否接受标准 `login-key-value` 格式 |
| `definition` | 自定义分隔符和参数名。`null` 表示标准格式。 |

### 2. 设置分隔符和参数名

示例中当前 `revision` 为 `"0"`。请替换成实际响应中的值。省略 `original` 和 `standard` 可保留其原值。

```http
PUT /user/api/proxies/login-format?proxy_type=premium
Authorization: Bearer <API_KEY>
Content-Type: application/json

{
  "expected_revision": "0",
  "definition": {
    "between": "_",
    "equals": "-",
    "names": {
      "country": "c",
      "region": "state"
    }
  }
}
```

`between` 用于分隔登录名和各个参数，`equals` 用于分隔参数名和值。每个分隔符从 `- _ . ~ ; , =` 中选一个字符。`names` 中的名称须互不重复，长度为 1 至 16 个字符，只能使用小写英文字母、数字和下划线。

### 3. 测试新连接

检查 `PUT` 响应中的 `definition` 和新 `revision`，再用新字符串连接。已有连接继续工作。下次连接时仍使用已禁用格式的客户端会收到 `407`。

若 `409` 响应的 `message` 中包含 `revision_conflict`，说明上次请求后设置已发生变化。请重新发送 `GET`，将最新设置与您的更改进行比较。下次发送 `PUT` 时，将新响应中的 `revision` 值填入 `expected_revision`。

要恢复标准格式，请在 `PUT` 中传入最新的 `expected_revision`、`"definition": null` 和 `"standard": true`。只有设置了自定义格式后才能禁用标准格式。
