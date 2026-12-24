---
description: "按日期、域名和用户查询住宅代理用量，选择统计周期并查看当前连接数。"
---

# 住宅代理统计数据

在控制面板中打开 `Statistics`。`Traffic Statistics` 图表和 `Requests Statistics` 表格分别设置日期范围。比较两者时请选择相同日期。

按查询目的选择 API 报表。

| 问题 | 报表 | `results` 中的数据 |
| --- | --- | --- |
| 何时用量增加？ | `overall` | 时间段起点 `timestamp`、字节数 `data` 和请求数 `requests` |
| 哪些网站消耗了流量？ | `domains` | 域名 `hostname`、字节数和请求数，按流量从高到低排序 |
| 当前有多少连接？ | `connections` | 各组连接数，无需指定时间范围 |

## 一周用量

默认仅统计所有者流量。传入 `include_sub_users=true` 可包含全部子用户。示例查询已升级 Premium 订单 12 月 1 日至 7 日（含首尾两天）的用量。

```http
GET /user/api/proxies/analytics/overall?proxy_type=premium&start=2026-12-01T00:00:00Z&end=2026-12-08T00:00:00Z&include_sub_users=true
Authorization: Bearer <API_KEY>
```

升级后，API 按 UTC 整日统计，包含起始日。若 `end` 正好是零点，则不含当天。因此要统计到 12 月 7 日，请将结束时间设为 12 月 8 日零点。此类订单忽略 `timezone`。

省略 `end` 时截至今天。省略 `start` 时取截至结束时间的七天。将 `data` 除以 1,073,741,824 即可把字节换算成 GB。

查询超过 31 天时，`overall` 返回每日用量，`requests` 为 `0`。要获取请求数，请拆分为每段不超过 31 天的区间。`domains` 最多也只能查询 31 天。

## 单个用户的域名

请从[用户列表](users.md)中获取 `user_id` 并填入请求路径。示例查询上述七天内流量最高的 20 个域名。

```http
GET /user/api/proxies/sub-user/{user_id}/analytics/domains?proxy_type=premium&start=2026-12-01T00:00:00Z&end=2026-12-08T00:00:00Z&limit=20&offset=0
```

使用 `next` 中的地址获取下一页。最后一页的值为 `null`。用 `previous` 返回上一页。`domains` 报表不返回总记录数 `count`。

`limit` 的取值范围为 1 至 1024。省略时，`overall` 返回整个周期的数据，`domains` 最多返回 1024 个域名。

## 当前连接数

```http
GET /user/api/proxies/analytics/connections?proxy_type=premium
```

订单升级后，顶层 `connections` 表示当前连接总数。`results` 数组中的同名字段表示每个组的连接数。`server_ip` 用于匹配两次查询中的组，无法据此确定出口 IP。

查询单个用户请调用 `GET /user/api/proxies/sub-user/{user_id}/analytics/connections?proxy_type=premium`。该报表反映当前状态，不受 `start`、`end` 和 `timezone` 影响。
