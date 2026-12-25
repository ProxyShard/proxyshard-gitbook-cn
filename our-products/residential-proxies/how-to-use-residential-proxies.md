---
description: "选择运营商和会话模式，设置 Speed、Fallback 和 UDP，了解 Presets、Profiles 与 Users 的区别。"
icon: book-open-lines
---

# 住宅代理会话与筛选条件

在 `Country` 中选择国家或地区。没有要求时保留 `Random` 即可。即使不指定国家或地区，也可以设置速度并开启 `UDP`。

每多设一个条件，可选设备就会减少。例如，柏林可能有很多可用 IP，但您指定的运营商网络中可能没有使用所需操作系统的设备。

## ISP 与 ISP type

[Premium Residential](premium-residential.md) 支持在不指定省/州和城市的情况下选择运营商和网络类型。例如，要使用美国某家运营商的 IP，在 `Country` 中选择美国，在 `ISP` 中选择运营商。`Region` 和 `City` 保留 `Random`。

如不指定运营商，请将 `ISP` 保留为 `Random`。在 `ISP type` 中选择 `Any` 可使用任意住宅宽带运营商，选择 `Mobile` 则使用移动运营商。只有 Premium 支持 `ISP type` 筛选。

部分运营商同时提供住宅宽带和移动网络服务。[API 运营商列表](https://docs.shardx.com/cn/shardx-api/residential-proxies#get-user-api-proxies-isps)将这类运营商标记为 `both`。

## IP 何时变化

### Sticky

如果应用会建立多个连接，且会话期间需要保持同一 IP，请保存并复用同一连接字符串。用户名中 `-sid-` 后面的值是会话 ID。

`TTL` 设置会话时长，单位为秒。控制面板中保留 `0` 表示 24 小时（86,400 秒）。手动设置范围为 60 至 86,400 秒。例如，30 分钟应填 `1800`。

即使设置了 `TTL = 0`，设备也可能提前离线。此时 `Sticky` 会话可能切换到另一个 IP。

### Rotating

每个新连接都可能使用不同的 IP。应用可以通过同一条已建立的连接发送多个请求，因此刷新页面不一定会更换 IP。

### Static IP

如果您使用 Premium 套餐，并且需要在会话期间保持 IP 不变，请选择 `Static IP`。设备离线后，连接会中断，代理会等待原设备重新上线。

例如，您将 `TTL` 设为 30 分钟，设备在第 10 分钟离线。使用 `Sticky` 时，代理可能会切换到另一个 IP。使用 `Static IP` 时，会话在剩余的 20 分钟内仍绑定到原设备。如果设备在第 15 分钟重新上线，您就可以继续使用原 IP。如果设备一直离线，本次会话就无法恢复连接。30 分钟的有效期结束后，代理会在下次连接时选择另一台设备。

在[连接字符串](connection-string.md)中，`Static IP` 对应 `-session_mode-2`。绑定仅在会话期间有效。如果整个租期都需要同一个地址，可选择 [ISP 代理](../isp-proxies.md)或[数据中心代理](../datacenter-proxies.md)。

## Speed 与 Fallback

在 Standard 和 Premium 中，`Speed` 设置筛选设备时的速度门槛，不会改变订单的最高速度。

| Speed | 设备选择方式 |
| --- | --- |
| `Off` | 从符合其余条件的设备中随机选择，不检查速度 |
| `Medium` | 查找速度至少为 10 Mbps 的设备 |
| `High` | 查找速度至少为 25 Mbps 的设备 |

### 没有设备达到要求时会怎样

选择 `Medium` 或 `High` 后，即可设置 `Fallback`，决定是否允许通过速度较低的设备连接。

假设您选择了 `High`。符合其他条件的三台设备速度分别为 8、12 和 17 Mbps，都达不到 25 Mbps。

| Fallback | 本例中的结果 |
| --- | --- |
| `Best`（默认） | 选择 17 Mbps 的设备，因为它最接近 25 Mbps。 |
| `Off` | 连接失败。只有速度达到 25 Mbps 的设备才符合条件。 |

如果 10 Mbps 就足够，可以选择 `Medium` 和 `Fallback → Off`。此时 12 和 17 Mbps 的设备都符合条件。

### 两个 Off 有什么区别

* `Fallback → Off` 仍要求达到速度门槛。例如，[连接字符串](connection-string.md)中会保留 `-speed-high` 并移除 `-fallback-best`。
* `Speed → Off` 关闭速度筛选，控制面板中的 `Fallback` 将不可用。即使用户名中仍有 `-fallback-best`，缺少 `speed` 时也不会生效。

## UDP 开关

`UDP` 开关位于 `Connection` 区域的 `Amount` 旁，适用于全部三种会话模式，包括 Premium 的 `Static IP`。

* 在点击 `Generate proxy` 前开启 `UDP`，代理就只会选择支持 UDP 的设备。用户名中将添加 `-udp`。
* 关闭时不会检查设备是否支持 UDP，因此两类设备都可能被选中。

若希望 TCP 和 UDP 使用同一 IP，请选择 `Sticky` 或 `Static IP` 并开启 `UDP`。要传输 UDP 流量，请选择 `SOCKS5` 并将应用配置为使用 `UDP ASSOCIATE`。

错误 `4004` 表示当前会话所用的设备不支持 UDP。请检查[城市、设备及端口限制](../restrictions.md)，开启 `UDP` 后新建会话。手动配置时请更换 `sid`。

## 保存设置或分配访问权限

| 需求 | 订单中应选择的功能 |
| --- | --- |
| 下次沿用相同的生成设置 | `Presets`。填好字段后点击 `Save preset`。 |
| 将设置绑定到一个用户名，或从自己的 IP 免密连接 | [Profiles](profiles.md)。可设置流量上限并获取更换 IP 的链接。 |
| 为其他人分配单独的密码并跟踪用量 | [Users](users.md)。每位用户都有自己的凭据和额度。 |

将 `Proxy List` 中的连接字符串复制到应用中。不同设备和应用的示例见[设置指南](../../setup-guides/getting-started.md)。
