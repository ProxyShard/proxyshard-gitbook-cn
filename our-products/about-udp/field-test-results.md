---
description: "我们在 Vision 浏览器中测试了多个平台的注册和登录流程，对比了代理支持和不支持 UDP 时的结果。"
icon: island-tropical
---

# 我们的实测结果

我们在 [Vision 浏览器](../../setup-guides/antidetect-browsers/vision-browser.md)中使用支持 UDP 的 [ShardX 数据中心代理](../datacenter-proxies.md)，测试了多个平台的注册和登录流程。在其中一轮测试中，我们连续注册了 15 个账号，均未出现错误。

| 平台 | 测试结果 |
| --- | --- |
| Discord | 成功注册并加入需要额外验证成员身份的服务器。 |
| X（Twitter） | 完成图片验证和后续身份确认。 |
| Facebook、Instagram 和 Facebook Ads | 注册过程中未出现错误。 |

通过不支持 UDP 的 ISP 代理重复这些操作时，我们遇到了错误或收到短信验证请求。

两组测试使用了不同类型的代理，对 UDP 的支持也不同。仅凭注册结果无法判断是哪项因素影响了验证。要查看浏览器的 WebRTC 使用哪个 IP，请[将其与代理 IP 进行比较](webrtc-leak-check-tools.md)。
