# 验证报告 · 蓝奏云经典版 4.1.1（安卓 + 电脑双端）

验证日期：2026-12-21 ｜ 构建机：Linux 云主机（无 KVM） ｜ 装机器：Windows 11 / DESKTOP-UOTGO2E

4.1.1 是**装机实测驱动的补丁版**：电脑版首次真机装机后暴露「根目录文件夹翻倍」，一并修正并补齐自带运行时。

## 一、这一版修了什么

| # | 问题 | 根因 | 处理 |
|---|---|---|---|
| 1 | 电脑版根目录只应有 3 个文件夹，界面显示 6 行（每个文件夹重复一次） | `LanzouApi.firstPage()` 内部已经并行拉好「子文件夹 + 第 1 页文件」，电脑版 `MainFrame.refresh()` 又单独调了一次 `foldersOf()` 并 addAll，等于把文件夹加了两遍（安卓端只用 `firstPage()`，所以没有此问题） | 去掉重复调用；新增 `ItemMerge.dedupe()` 按「类型 + id」去重兜底，同名不同 id 的合法文件夹不会被误合并 |
| 2 | 用户机 JDK（Temurin 21.0.13.1）损坏，程序起不来 | 该 JDK `lib/modules` 损坏：`javac`、`java X.java` 均抛 `ClassFormatError: Incompatible magic value 346077139 in class file java/io/BufferedReader`，`java -version` 却正常 | 安装包内置 Temurin 21 JRE（`runtime\`，144.8 MB），`启动.bat` 与快捷方式优先用它，找不到才退回系统 `javaw` |
| 3 | 每版都要手改 `启动.bat` 里的 jar 文件名 | 脚本里写死版本号（连横幅文案也写死 4.1.0） | 改成 `for %%f in ("LanzouClassic-PC-*.jar")` 通配、横幅不再带版本号并打印实际包名；`启动.sh` 同步用 `ls` 取 |

## 二、产物与指纹

| 产物 | 文件 | 大小 | SHA-256 |
|---|---|---|---|
| 安卓 APK | `LanzouClassic-4.1.1.apk` | 255120 B | `69a174719d2664b1304f77cfcb3c3b4dfdc31b10b8ab41b4a9d4e3f7a71151dd` |
| 电脑版 jar | `LanzouClassic-PC-4.1.1.jar` | 79631 B | `23dcec196ac8d1dfa3890a571a68869ace76f023ffd05aab5b126a4e06774e14` |
| 电脑版包 | `LanzouClassic-PC-4.1.1.zip` | 77389 B | `ea49bf063a661b4660982077f25d33eff02d2f1b6c0a4a40dbce7f7550b3c70b` |
| 双端源码 | `LanzouClassic-4.1.1-src.zip` | 192504 B | `6b1cf2ce9fe40778843dccb6ffd5a29c1534d11e142cce3a0b2f41c57b723992` |

- 版本：`versionCode=21` / `versionName=4.1.1`；电脑版 `Pc.VERSION=4.1.1`，两端一致。
- 签名：证书 SHA-256 `961ac9d934239f9f37e7d1e995287f35897bb2eec80c69db42d0ba382441262c`（3.1.0 起同一把，可覆盖安装）。

## 三、断言

`bash tests/run-tests.sh` → **132 项，0 失败**

| 分组 | 项数 | 说明 |
|---|---|---|
| 并发档位 | 36 | 含 `pickParse` 九种边界 |
| 批量解析核心 | 22 | 成功/失败/取消/进度 |
| 128 路压测 | 12 | 计数精确、无丢项 |
| 失败降档重试 | 22 | >30% 减半、只重跑失败项、最多 2 轮 |
| 请求头净化 | 6 | 换行注入防护 |
| 电脑版核心 | 34 | JSON 垫片、`pickParse`、偏好落盘、文件名净化、`drainAdaptive`，**新增 5 项 `ItemMerge.dedupe` 断言**（同 id 去重、同名不同 id 保留、顺序保持、文件不被并进文件夹、null 安全） |

## 四、Windows 真机装机验证（本机 DESKTOP-UOTGO2E）

| 步骤 | 结果 |
|---|---|
| 从 CDN 下载电脑版 zip | 76379 B → sha256 `465cb5bc…7ca4c31` 与本地一致 |
| 解压安装到 `%USERPROFILE%\LanzouClassic-PC\` | jar 指纹 `ea8c0348…570f2d3` 与本地一致 |
| 创建桌面 + 开始菜单快捷方式 | 均指向 `runtime\bin\javaw.exe -jar <绝对路径>` |
| 首次启动（系统 JDK） | 进程存活但无窗口 → 抓 stderr 定位到 JDK 损坏 |
| 改用自带运行时启动 | 主窗口出现，标题「蓝奏云经典版 · 电脑版 4.1.0」，中文正常 |
| 登录 | 用户自行登录成功 |
| 登录后列表 | 根目录 3 个文件夹（码仓 / AutoBrowserPro / LanzouClassic）显示为 6 行 → 本版修复 |
| 换成 4.1.1 后启动 | 窗口标题「蓝奏云经典版 · 电脑版 4.1.1」；安装目录 jar 指纹 `23dcec19…674e14` 与本地一致；旧 4.1.0 jar 移入 `_old\` 备份 |
| 4.1.1 登录后根目录 | **3 行**（码仓 / AutoBrowserPro / LanzouClassic），底部状态栏「共 3 项」，翻倍问题消失 |
| 快捷方式 | 桌面与开始菜单均重建为 `runtime\bin\javaw.exe -jar …\LanzouClassic-PC-4.1.1.jar` |

## 五、已知小项

- 发布包 `LanzouClassic-PC-4.1.1.zip` 内的 `启动.bat` 横幅文案仍写着「4.1.0」（仅控制台标题，不影响功能；jar 与窗口标题均为 4.1.1）。源码已改为不带版本号并打印实际包名，从 4.1.2 起发布包生效；用户本机安装副本已就地修正。

## 六、未验证

1. 安卓端 UI 仍无法在本机运行（无 `/dev/kvm`，模拟器两次确认不可行）；安卓逻辑以纯 JVM 断言覆盖。
2. 安卓真实账号登录后的列表 / 下载 / 上传未跑，仅验证到「错误账号被正确拒绝」。
3. 电脑版子目录（v4.0.0 / v4.1.0 / v4.1.1）的 GUI 展开未做真机复核：本机 CU 的坐标点击在 PIP 与 Main 桌面均未送达 Swing 表格，仅根目录列表与窗口标题取到实机截图；子目录展示由 `ItemMerge.dedupe` 的 5 项单测锁定。

## 七、提示

- 安卓：先卸载旧版并清数据，再全新安装。
- 电脑版：解压后双击 `启动.bat`，自带运行时，不需要系统 JDK。
- 用户机 `D:\KotlinDev\jdk` 建议重装，否则会影响其它 Java/Kotlin 工作。

## 八、蓝奏云经典版（v4.1.1 目录，均带密码）

| 文件 | 链接 | 密码 |
|---|---|---|
| 安卓 APK | https://wwbmq.lanzouv.com/ijNku4ked3vg | gc1u |
| 电脑版 zip | https://wwbmq.lanzouv.com/iavbN4ked3xi | c9ix |
| 双端源码 | https://wwbmq.lanzouv.com/i2fhx4ked3za | d7m6 |
| 本报告（首版快照） | https://wwbmq.lanzouv.com/iVKfS4ked42d | 3as1 |
| 更新清单（首版快照） | https://wwbmq.lanzouv.com/iwVKI4ked41c | aa2r |

> 网盘内 `update` / `VERIFY` 两个 txt 为首次上传的快照；以本仓库 `docs/` 与 CDN 版本为最终口径。
