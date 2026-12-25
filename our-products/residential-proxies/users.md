---
description: "为用户分配独立的代理凭据、配置连接、查看用量并调整流量上限。"
icon: users
---

# 用户 (Users)

多人共用一个订单时，可在 `Users` 选项卡中为每个人分配独立的代理用户名和密码、设置流量上限并查看用量。

若要从指定 IP 免密连接或通过链接更换出口 IP，请创建[配置文件](profiles.md)。

## 添加用户

在 Premium 订单中打开 [Users](https://dashboard.shardx.com/en/residential-premium?tab=users) 选项卡，点击右上角的 `Add user`。

<figure><img src="../../.gitbook/assets/residential-users-list.png" alt="Users 选项卡中的 Add user 按钮、代理密码、已用流量和用户额度"></figure>

在 `Create user` 窗口中填写两个字段。

| 字段 | 设置说明 |
| --- | --- |
| `Name (required)` | 必填。输入便于在列表中查找的显示名称。 |
| `Traffic limit (GB)` | 用滑块设置可用流量上限，或在右侧输入数值，单位为 GB。 |

<figure><img src="../../.gitbook/assets/residential-users-create.png" alt="Create user 窗口中的名称字段、滑块和流量上限输入框"></figure>

图中上限仍为 `0`。输入所需额度，例如输入 `2` 表示 2 GB，然后点击 `Create user`。新用户会出现在列表中。

## 为用户生成代理

点击用户所在行右侧的 `Open`，在页面顶部的 `sub-user` 旁核对显示名称。此页的 `Traffic remaining` 显示该用户的剩余额度。

<figure><img src="../../.gitbook/assets/residential-users-proxy-settings.png" alt="用户页面上的剩余流量、User Settings 按钮和代理生成设置"></figure>

1. 在 `Location` 中选择国家或地区、省/州和城市。没有位置要求时保留 `Random`。Premium 还可指定运营商和网络类型。
2. 在 `Session & filters` 中选择会话模式。使用 `Sticky` 时，通过 `TTL` 设置会话时长。使用 `Rotating` 时，每个新连接的 IP 都可能变化。Premium 还支持 `Static IP`。各模式的区别以及 `Speed`、`Fallback` 和 `Device OS` 的用法见[会话与筛选条件](how-to-use-residential-proxies.md)。
3. 在 `Connection` 中选择协议（`Protocol`）、中继服务器（`Relay`）和端口（`Port`）。服务器地址显示在 `Host` 中。在 `Amount` 中输入要生成的连接字符串数量。如需支持 UDP 的设备，请开启 `UDP`。
4. 点击 `Generate proxy`，将 `Proxy List` 中生成的[连接字符串](connection-string.md)交给用户。字符串已包含该用户的用户名和密码。

如需单独复制密码，请在 `Users` 选项卡的 `Proxy password` 列中点击复制图标。更改订单密码不会影响用户的密码。

## 查看用量和剩余流量

点击 `Back to users` 返回列表。`Used(GB)` 列显示已用流量，`Allocated` 列显示为用户分配的额度。

设置额度不会预留流量。第一张图中用户的上限为 23 GB，订单只剩 5 GB。即使用户页面显示 `23.00 of 23.00 GB`，在补充订单流量前，该用户最多也只能使用 5 GB。

如果只有这名用户在使用流量，用掉 1 GB 后，用户的剩余额度为 22 GB，但订单中实际可用的流量只剩 4 GB。

## 修改用户名称或流量上限

在 `Users` 列表中打开 `⋮` 菜单，它位于 `Open` 旁。如果已在用户页面，请点击 `User Settings`。修改 `Name` 或 `Traffic limit (GB)` 后保存。

如果订单流量已耗尽，仅提高用户额度无法恢复连接。请点击 `Add Traffic` 按钮（位于 `Users` 选项卡顶部），[为订单补充流量](../../site-navigation/buying-and-renewing/buying-residential-proxies.md)。

通过 API 可[创建用户](https://docs.shardx.com/cn/shardx-api/residential-proxies#post-user-api-proxies-sub-user)、[获取用户列表](https://docs.shardx.com/cn/shardx-api/residential-proxies#get-user-api-proxies-sub-users)、[增加](https://docs.shardx.com/cn/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-data-add)或[减少](https://docs.shardx.com/cn/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-data-subtract)流量上限，以及[按日期和域名查看用量](https://docs.shardx.com/cn/shardx-api/residential-proxies#get-user-api-proxies-sub-user-user_id-analytics-kind)。
