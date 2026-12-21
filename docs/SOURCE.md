# 源码包与构建产物

仓库只托管文档与构建脚本说明；**完整源码与 APK 通过 CDN 直链分发**（含二进制与签名材料，不适合进 Git），每个文件的 sha256 与体积如下。

## 最新版本 4.0.0

| 产物 | 体积 | SHA-256 |
|---|---|---|
| APK | 255120 字节 | `336499d9ecb062d14aae79d52ebd2b62ec960ff66c928f097e1e9fe6e176a1b8` |
| 源码包 | 123775 字节 | `b1078986501e7d8bd4b34d86ca4c5633c5507b48347fa8603c258f9df3191bca` |

签名证书 SHA-256（3.1.0 起各版共用）：`961ac9d934239f9f37e7d1e995287f35897bb2eec80c69db42d0ba382441262c`

## 源文件清单（4.0.0，28 个文件）

| 文件 | 行数 |
|---|---|
| AccountStore.java | 92 |
| AuroraView.java | 174 |
| BatchResolve.java | 186 |
| CacheStore.java | 213 |
| Concurrency.java | 70 |
| CrashLog.java | 92 |
| DownloadStore.java | 168 |
| FileKind.java | 85 |
| GlassDialog.java | 475 |
| GridAdapter.java | 137 |
| Http.java | 576 |
| IconView.java | 284 |
| ItemAdapter.java | 337 |
| LanzouApi.java | 1086 |
| LocalFiles.java | 82 |
| LoginActivity.java | 208 |
| MainActivity.java | 4162 |
| MeterView.java | 75 |
| MovePlan.java | 64 |
| QrCode.java | 515 |
| QrView.java | 68 |
| RecycleParser.java | 105 |
| TiltCard.java | 44 |
| TransferCenter.java | 620 |
| TransferService.java | 162 |
| TransferStore.java | 108 |
| Ui.java | 267 |
| UploadQueue.java | 194 |

另有 `AndroidManifest.xml`、`build.sh`、`README.md` 随源码包一起分发。

## 构建链

`aapt2 compile → aapt2 link → javac（source/target 8）→ d8 → zip → zipalign → apksigner`，
工具链需 `build-tools`、`platform/android.jar`（不是 `platform-34` 目录名，按 SDK 实际放置）、JDK 17、`debug.keystore`（android/android）。

## 验证方式

构建机无 KVM，Android 模拟器无法启动，因此每版把核心逻辑抽成零 Android 依赖的静态类，
用工程 JDK 直接编译运行断言：

```
javac -source 8 -target 8 -cp <android.jar> -d out <源文件...> <TestClass.java>
java -cp out <TestClass>
```

当前累计 150 项断言（BatchResolve 22 + Concurrency 27 + 自适应重试 22 + 128 路压测 12 + 历史模块 67）。
界面与运行时行为未经真机自动化验证，每版报告附真机自测清单。
