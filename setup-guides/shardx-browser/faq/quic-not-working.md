---
description: 当 ShardBrowser 配置文件中的 QUIC 无法使用时，检查 Chromium 标志、Windows 策略、WebRTC 设置和 UDP 支持
icon: globe
---

# 代理支持 UDP，为什么 QUIC 仍无法使用？

如果 QUIC 在普通 Google Chrome 配置文件中正常，但在 ShardBrowser 配置文件中无法使用，请检查浏览器标志和 Windows 策略。即使已在 `chrome://flags` 中启用 QUIC，策略仍可能禁止使用它。

{% hint style="info" %}
启动配置文件前，ShardBrowser 会检测代理是否支持 `SOCKS5 UDP_ASSOCIATE`。如果 UDP 可用，QUIC 会自动保持启用状态，通常无需手动更改标志。本指南适用于 UDP 检测通过但 QUIC 测试仍然失败的情况。
{% endhint %}

## 1. 在普通 Chrome 中检查 QUIC

使用普通配置文件打开 Google Chrome，然后转到：

```text
chrome://flags/#enable-quic
```

对于 **Experimental QUIC protocol**，应选择 **Default** 或 **Enabled**。如果选择了 **Disabled**，请将其改为 **Enabled**，然后重启浏览器。

<figure><img src="../../../.gitbook/assets/shardbrowser-quic-chrome-flag.png" alt="Chrome 中的 Experimental QUIC protocol 设置"><figcaption>应启用 Experimental QUIC protocol</figcaption></figure>

然后打开 [NGINX QUIC 测试](https://quic.nginx.org/quic.html)，点击 **Run** 并等待结果。如果请求计入 **Success with QUIC**，说明 QUIC 工作正常。

<figure><img src="../../../.gitbook/assets/shardbrowser-quic-nginx-test.png" alt="NGINX QUIC 测试成功结果"><figcaption>Success with QUIC 一栏中的成功请求</figcaption></figure>

## 2. 在 ShardBrowser 中重复检查

在有问题的 ShardBrowser 配置文件中打开同一地址：

```text
chrome://flags/#enable-quic
```

选择 **Default** 或 **Enabled**，必要时重启配置文件，然后再次运行 NGINX 测试。

为了准确比较，请使用相同的网络连接。例如，先在两个浏览器中都不配置代理的情况下运行测试。

{% hint style="warning" %}
如果测试在 Chrome 中通过，但在 ShardBrowser 中失败，可能的原因之一是 Windows 策略禁止了 QUIC。
{% endhint %}

## 3. 使用 PowerShell 检查策略

打开 PowerShell 并运行：

```powershell
reg query "HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Chromium" /v QuicAllowed
reg query "HKEY_CURRENT_USER\SOFTWARE\Policies\Chromium" /v QuicAllowed
reg query "HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome" /v QuicAllowed
reg query "HKEY_CURRENT_USER\SOFTWARE\Policies\Google\Chrome" /v QuicAllowed
```

结果说明：

* **`QuicAllowed REG_DWORD 0x0`** - 策略禁止 QUIC。
* **`QuicAllowed REG_DWORD 0x1`** - 策略允许 QUIC。
* 如果提示找不到指定的项或值，表示该分支中没有这项设置；这本身并不表示 QUIC 被禁止。

普通 Chrome 和 ShardBrowser 可能使用不同的策略分支：`Google\Chrome` 和 `Chromium`。因此，`Chromium` 分支中的限制可能影响 ShardBrowser，而不影响普通 Chrome。

## 4. 解除策略限制

如果在 `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Chromium` 分支中发现 `QuicAllowed = 0x0`，请**以管理员身份运行 PowerShell**，然后执行：

```powershell
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Chromium' -Name 'QuicAllowed' -Value 1
```

如果在其他分支中发现限制，请在命令中使用相应的路径。

{% hint style="warning" %}
请勿在工作电脑或由组织管理的设备上自行更改策略，请联系系统管理员。集中管理的策略可能会恢复原来的值。
{% endhint %}

完全关闭所有正在运行的 ShardBrowser 配置文件，然后重新启动，再次运行 NGINX 测试。无需重启 Windows。

{% hint style="info" %}
如果检查结果已经显示 `QuicAllowed REG_DWORD 0x1`，则该分支已允许 QUIC，无需再次更改此设置。
{% endhint %}

## 5. 不使用代理时 QUIC 正常，使用代理后无法工作

1. 确保配置文件使用 **SOCKS5** 代理。通过代理传输 QUIC 需要 SOCKS5 UDP relay 支持。
2. 检查 UDP 支持和 WebRTC 路由：
   * 在 [IP Checker](https://shardx.com/ip-checker) 中查看 **WebRTC IP** 字段。配置正确时，此处应显示代理 IP 地址，而不是您的真实公网 IP 地址；
   * 在 [Proxy Tester](https://shardx.com/proxy-tester) 中，绿色的 **Success (UDP)** 结果表示支持 UDP relay。

<figure><img src="../../../.gitbook/assets/shardbrowser-proxy-tester-udp-result-safe.png" alt="Proxy Tester 中绿色的 Success UDP 结果"><figcaption>Proxy Tester 确认支持 UDP</figcaption></figure>

3. 打开 ShardBrowser 配置文件设置，在 **Fingerprint** 选项卡中将 **WebRTC** 设置为 **Auto**。

<figure><img src="../../../.gitbook/assets/shardbrowser-webrtc-auto.png" alt="ShardBrowser 配置文件中的 WebRTC Auto 模式"><figcaption>WebRTC 已设置为 Auto</figcaption></figure>

更改设置后，完全关闭配置文件并重新启动，让 ShardBrowser 再次检测代理。

## 6. 如果 QUIC 仍无法使用

在有问题的配置文件中打开：

```text
chrome://policy
```

点击 **Reload policies** 或 **重新加载策略**，然后查找 `QuicAllowed`。如果没有禁止 QUIC 的策略，请检查配置文件启动参数、代理的 UDP 支持情况以及浏览器网络日志。

仅在某一个浏览器中无法使用 QUIC，并不足以证明代理或 VPN 存在问题。

{% hint style="warning" %}
QUIC 也可能因 Windows 内置防火墙、路由器防火墙规则、VPN 的工作机制或互联网服务提供商的限制而无法使用。部分 VPN 不会转发 QUIC，或会阻止 UDP 流量。在互联网流量受到严格监管和过滤的国家或地区，这种情况也更为常见：运营商或网络过滤设备可能会阻止 `443` 端口的 UDP 流量，或直接阻止 QUIC 协议。在这种情况下，问题发生在网络层，与 ShardBrowser 设置无关。
{% endhint %}
