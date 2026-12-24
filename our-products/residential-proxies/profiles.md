---
description: "创建住宅代理配置文件，使用用户名和密码或 IP 白名单连接，设置流量上限并通过链接更换 IP。"
icon: sliders
---

# 配置文件 (Profiles)

配置文件将代理设置保存在控制面板中。例如，在配置文件中更换城市后，下次连接时代理会选用新城市的 IP。各个应用中的连接字符串都可以保持不变。

已升级的 Standard 和 Premium 订单支持配置文件。要为同事分配单独的用户名和密码并跟踪其流量用量，请创建[用户](users.md)。

## 创建配置文件

在 Premium 订单中打开 [Profiles](https://dashboard.shardx.com/en/residential-premium?tab=profiles) 选项卡，点击右上角的 `Add profile`。

<figure><img src="../../.gitbook/assets/residential-profiles-empty.png" alt="尚未创建配置文件时的 Profiles 选项卡，右上角有 Add profile 按钮"></figure>

在 `Create profile` 窗口中输入名称并设置连接参数。

<figure><img src="../../.gitbook/assets/residential-profiles-create.png" alt="Create profile 窗口中的位置、会话、访问方式和流量上限设置"></figure>

| 字段 | 设置说明 |
| --- | --- |
| `Name` | 输入方便在列表中查找的名称，例如 `智利 — Windows`。 |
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
* `Static`。代理会等待原设备重新上线，期间无法连接。IP 绑定会一直保留到会话有效期（`TTL`）结束。

在代理生成器主界面中，`Static` 对应 [Static IP](how-to-use-residential-proxies.md)。

## 使用用户名和密码连接

在 `Access` 中选择 `Login and password`，然后点击 `Create`。连接时使用以 `rp_…` 开头的配置文件用户名和订单密码。无需在用户名中添加位置和会话模式。

## IP 认证

免密连接需要提供访问 ShardX 的计算机或服务器的公网 IP。目标网站看到的是出口 IP，其所在国家或地区可在 `Country` 中单独选择。

1. 在 `Access` 中选择 `IP whitelist`。
2. 在 `Allowed IPs` 中填写自己的 IP 地址或子网，每行一条，最多 64 条。单个地址的格式如 `203.0.113.7`，CIDR 子网的格式如 `198.51.100.0/24`。
3. 点击 `Create`。

<figure><img src="../../.gitbook/assets/residential-profiles-ip-whitelist.png" alt="智利配置文件，使用 Besthost Spa 网络、Rotating 会话、Windows 设备和 IP 认证"></figure>

示例中选择了 `Rotating` 和 `Windows`。代理会在智利的 Besthost Spa 网络中查找 Windows 设备。每次新建连接时出口 IP 都可能变化，`Allowed IPs` 中的地址保持不变。

{% hint style="info" %}
如果将办公室的公网 IP 加入白名单，所有通过该 IP 上网的设备都可以连接到配置文件的端口。
{% endhint %}

## 复制连接字符串

在 `Profiles` 选项卡的 `Name` 列中找到配置文件，在 `Location` 中确认国家或地区和运营商。在列表上方选择字符串格式和协议（`HTTP` 或 `SOCKS5`）。点击 `Endpoint` 列中的 `Copy string`，然后将字符串粘贴到[应用](../../setup-guides/getting-started.md)中。

<figure><img src="../../.gitbook/assets/residential-profiles-list.png" alt="已创建的配置文件，显示服务器和端口、允许访问的 IP、换 IP 链接、位置和剩余流量"></figure>

如果应用要求分项填写，使用 IP 认证时请输入配置文件 `Endpoint` 中的服务器地址和端口。图中服务器为 `relay-eu.shardx.com`，端口为 `10000`。HTTP 和 SOCKS5 使用同一端口。用户名和密码留空。

如果连接失败，请核对设备的公网 IP 是否在 `Access` 列中。从办公室网络切换到家庭网络时，公网 IP 可能会变化。

## 编辑配置文件

点击配置文件所在行右侧的 `⋮`，选择编辑。可修改的字段与创建时相同。保存后，新连接将使用更新后的设置。

例如，服务器公网 IP 变化后，请在 `Allowed IPs` 中替换旧地址。更改白名单不会改变配置文件的端口。

## 流量上限

配置文件消耗订单流量。设置上限后，其他连接仍可使用这部分流量。`Traffic limit (GB)` 列的第一个数字是配置文件剩余额度，第二个数字是额度上限。页面顶部的 `Traffic remaining` 显示订单剩余流量。

图中配置文件的 12 GB 额度尚未使用，但订单只剩 5 GB。补充流量前，该配置文件最多能用 5 GB。如果其他连接用掉 1 GB，该配置文件就只能用 4 GB。

如果配置文件的额度已用完，但订单仍有剩余流量，请点击 `⋮` 编辑配置文件，提高 `Traffic limit (GB)` 并保存。若订单流量已耗尽，请点击 `Add Traffic` [为订单补充流量](../../site-navigation/buying-and-renewing/buying-residential-proxies.md)。

## 通过链接更换 IP

在 `Sticky` 模式下，您可以在会话结束前更换 IP。创建配置文件后，链接会显示在 `IP rotation link` 列。

1. 点击链接旁的复制图标。如果应用有用于更换 IP 的 URL 字段，请将链接粘贴到该字段中。
2. 需要新 IP 时，在应用中执行换 IP 操作，或在浏览器中打开一次链接。该配置文件的现有连接将重新建立。

图中使用的是 `Rotating` 模式，代理会为每个新连接选择 IP，无需每次连接前打开链接。

{% hint style="warning" %}
持有链接的任何人都可以更换配置文件的 IP。如果误发了链接，请点击 `Reissue`。系统会生成新链接，旧链接随即失效。
{% endhint %}

每秒最多访问一次链接。有关如何通过 API 调整限额、撤销链接或删除配置文件，请参阅[配置文件与 IP 轮换](../../proxyshard-api/residential/profiles.md)。
