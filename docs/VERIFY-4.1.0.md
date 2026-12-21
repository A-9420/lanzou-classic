# 验证报告 · 4.1.0（双端）

完整版（含定位清单、差异表、限制说明）见交付包：
https://aka.doubaocdn.com/s/wS4g3MGbsX

## 产物指纹

| 产物 | 大小 | SHA-256 |
|---|---|---|
| LanzouClassic-4.1.0.apk | 255120 B | `633b9f2669e92c1c114cbfe72234c60a138993fcaf45718a7ff63b21fed68f1a` |
| LanzouClassic-PC-4.1.0.jar | 78691 B | `ea8c0348dc232daa50970da186985628bc4e90e4871075119e629c17b570f2d3` |
| LanzouClassic-PC-4.1.0.zip | 76379 B | `465cb5bc3c59eb449d4b5ac8dc1d4bc18babea9ac3c76f12e74c5b9877ca4c31` |
| LanzouClassic-4.1.0-src.zip | 183803 B | `536116dc10265a25e3390d8d211bc114f2652eb1b7139025979af72f13aea0fa` |

签名证书 SHA-256 `961ac9d934239f9f37e7d1e995287f35897bb2eec80c69db42d0ba382441262c`（3.1.0 起同一把，可覆盖安装）。

## 断言

`bash tests/run-tests.sh` → **127 项，0 失败**

| 分组 | 项数 |
|---|---|
| 并发档位（含 pickParse 九种边界） | 36 |
| 批量解析核心 | 22 |
| 128 路压测 | 12 |
| 失败降档重试 | 22 |
| 请求头净化 | 6 |
| 电脑版核心（JSON 垫片 / pickParse / 偏好落盘 / 文件名净化 / drainAdaptive） | 29 |

## 真实站点验证

| 调用 | 结果 |
|---|---|
| `hasLogin()` | `false` |
| `firstPage("-1")` | `AuthException：登录状态已失效` |
| `login(不存在账号)` | `用户名不正确`（站点原文） |

构建机出站经 TLS 网关（volcengine alb-outbound-gateway CA），验证时临时信任库；用户机器上无需此步。

## 未验证

1. 安卓 UI：构建机无 `/dev/kvm`，模拟器两次确认不可行，未再重试；逻辑全部以纯 JVM 断言覆盖。
2. 登录成功后的列表/下载/上传：无真实账号凭据，仅验证到错误账号被正确拒绝。
3. 电脑版界面目视：构建机无桌面，窗口布局与中文渲染需在 Windows/macOS 打开确认。
