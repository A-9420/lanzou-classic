# 源码包与构建产物

仓库托管文档、构建脚本与产物清单；**完整源码包与已签名 APK 通过 CDN 直链分发**（含二进制与签名材料，不进 Git），体积与 sha256 如下，下载后请自行对账。

## 最新版本 4.0.0

| 产物 | 体积 | SHA-256 | 下载 |
|---|---|---|---|
| APK | 255120 字节 | `336499d9ecb062d14aae79d52ebd2b62ec960ff66c928f097e1e9fe6e176a1b8` | https://aka.doubaocdn.com/s/Em48X9ahIp |
| 源码包 | 123775 字节 | `b1078986501e7d8bd4b34d86ca4c5633c5507b48347fa8603c258f9df3191bca` | https://aka.doubaocdn.com/s/yLjCAEIBnl |
| 验证报告 | — | — | https://my.feishu.cn/file/DPljbzO5goBXwRxm54acrz31nxb |

签名证书 SHA-256（3.1.0 起各版共用同一把，可覆盖安装）：
`961ac9d934239f9f37e7d1e995287f35897bb2eec80c69db42d0ba382441262c`

## 上一版本 3.9.0

| 产物 | 体积 | SHA-256 | 下载 |
|---|---|---|---|
| APK | 255120 字节 | `8b8c75cc7f3ce6bd5827d784442294b8d9ac37bce2f37290c9bf504e271252e4` | https://aka.doubaocdn.com/s/fQuGb1BuzB |
| 源码包 | 121548 字节 | `1de86b9e432b72f49dd66b42e3e9844e933dbc31a255541826acafbc22a43813` | https://aka.doubaocdn.com/s/npk7eTWgYx |

## 源文件清单（4.0.0，28 个文件）

| 文件 | 行数 | 作用 |
|---|---|---|
| MainActivity.java | 4162 | 主界面、各面板、批量下载与重试入口 |
| LanzouApi.java | 1086 | 站点接口封装（task 号、登录、列表、上传、分享、直链、回收站） |
| TransferCenter.java | 620 | 下载队列、断点续传、落盘「下载/蓝奏云」 |
| Http.java | 576 | 系统 HTTP、Cookie 罐（带锁）、上传下载流 |
| QrCode.java | 515 | 二维码编码器（零依赖） |
| GlassDialog.java | 475 | 玻璃风格对话框与进度框 |
| ItemAdapter.java | 337 | 文件列表适配器 |
| IconView.java | 284 | 文件类型图标绘制 |
| Ui.java | 267 | 视图与尺寸工厂 |
| CacheStore.java | 213 | 目录缓存落盘 |
| LoginActivity.java | 208 | 登录页 |
| UploadQueue.java | 194 | 上传队列（并发可调 1–8） |
| BatchResolve.java | 186 | 批量直链解析（自适应降档重试） |
| AuroraView.java | 174 | 极光背景动效 |
| DownloadStore.java | 168 | 离线库记录 |
| TransferService.java | 162 | 前台服务 |
| GridAdapter.java | 137 | 网格视图适配器 |
| TransferStore.java | 108 | 传输队列落盘 |
| RecycleParser.java | 105 | 回收站解析 |
| AccountStore.java | 92 | 多账号存储 |
| CrashLog.java | 92 | 崩溃日志 |
| FileKind.java | 85 | 文件类型判定 |
| LocalFiles.java | 82 | 本地文件 ContentProvider |
| MeterView.java | 75 | 速率仪表 |
| Concurrency.java | 70 | 并发策略（2–128 / 1–8 夹取、档位） |
| QrView.java | 68 | 二维码视图 |
| MovePlan.java | 64 | 文件夹移动的可回滚计划 |
| TiltCard.java | 44 | 卡片倾斜触感 |

另有 `AndroidManifest.xml`、`build.sh`、`README.md` 随源码包一起分发；`build.sh` 也已放在仓库根目录，改掉开头的工具链路径即可用。

## 构建链

`aapt2 compile → aapt2 link → javac（source/target 8）→ d8 → zip 合并 dex → zipalign → apksigner`。
需要 `build-tools`、`platform/android.jar`（路径按 SDK 实际位置，不一定是 `platform-34`）、JDK 17、`debug.keystore`（android/android）。

产物名随 `AndroidManifest.xml` 的 `versionName`，**升完版本号再构建**，否则会覆盖上一版 APK。

## 验证方式

构建机无 KVM，Android 模拟器无法启动，因此每版把核心逻辑抽成零 Android 依赖的静态类，用工程 JDK 直接跑断言：

```
javac -source 8 -target 8 -encoding UTF-8 -cp <android.jar> -d out <源文件...> <TestClass.java>
java -cp out <TestClass>
```

当前累计 150 项断言：128 路并发压测 12、自适应降档重试 22、并发策略 27、批量解析 22，另有历史模块（二维码、断点续传、移动计划、回收站、缓存、传输存储、文件类型、请求头转义）67 项。
界面与运行时行为未经真机自动化验证，每版报告附真机自测清单。
