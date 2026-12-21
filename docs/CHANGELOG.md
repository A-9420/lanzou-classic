# 版本历史

| 版本 | versionCode | 主题 |
|---|---|---|
| 4.1.0 | 20 | **双端同版首版**：解析并发按批自适应（只往下收）；电脑版首发（Swing，同版本号同接口层）；测试落地 `tests/`，双端 127 项断言 |
| 4.0.0 | 19 | 解析失败率过高自动降档重试；失败清单加「重试失败」；解析逻辑收成 `resolveOne()` 单一入口 |
| 3.9.0 | 18 | 并发按需可调：解析 2–128 路、上传 1–8、下载 1–8，菜单「并发设置」+ 持久化 + 越界夹取 |
| 3.8.0 | 17 | 批量解析 32 路并发；前置修复 Cookie 罐并发加锁（P0）；解析失败明细清单；下载统一到「下载/蓝奏云」 |
| 3.7.0 | 16 | 全量审计驱动的修版：走查 9877 行源码，列 15 缺陷 + 12 缺口，修复 8 处（含两个 P0） |
| 3.6.0 | 15 | 回收站（列表/恢复/清空）、上传 2 并发、传输队列落盘、离线库按类型筛选 |
| 3.5.0 | 14 | 移动功能：文件 task=20 原子移动，文件夹走可回滚 `MovePlan` |
| 3.4.0 | 13 | 传输中心、离线库、多账号切换 |
| 3.3.0 | 12 | 断点续传、前台服务、缓存落盘、全局搜索、二维码、并行下载、崩溃日志 |
| 3.2.0 | 11 | 排序记忆、网格视图、文件类型图标 |
| 3.1.0 | 10 | 首个可用版本：登录、列表、上传、下载、重命名、删除 |

## 4.1.0 变更明细

### 解析并发按批自适应（安卓 + 电脑）
- `Concurrency.pickParse(total, configured)`：≤4→2、≤8→4、≤16→8、≤40→16、>40 用设定值，**只往下收不往上顶**。
- `pickHint(total, configured, picked)` 给一行说明文案。
- `MainActivity.downloadAll` 用 `effParse` 统一进度文案、`drainAdaptive` 实参、`curParallel`。

### 电脑版首发（同版本号 4.1.0）
- `LanzouClassicPC/`：`MainFrame`、`Pc` 入口、`build-pc.sh`、`启动.bat`/`启动.sh`、`README-电脑版.md`。
- 自写垫片：`org.json`（递归下降解析器）、`android.content.Context/SharedPreferences`、`pc/PcStore`。
- 接口层不新写：`build-pc.sh` 编译前从安卓工程同步 `Http`/`LanzouApi`/`BatchResolve`/`Concurrency`/`RecycleParser`。
- 发布形态：`LanzouClassic-PC-4.1.0.zip`（jar + 双平台启动脚本 + 说明）。

### 测试工程化
- 断言从临时目录搬进 `tests/`（5 组安卓 + 1 组电脑版）+ `tests/run-tests.sh`，合计 127 项。

## 每版固定动作

1. 改代码前备份干净基线到 `backups/<版本>-源码-<日期>/`；改错用备份重建。
2. 升 `AndroidManifest.xml` 的 `versionCode` / `versionName`，再 `bash build.sh`（产物名随 versionName，未升版就构建会覆盖上一版 APK）。
3. 把核心逻辑抽成零 Android 依赖的静态类，用工程 JDK 跑纯 JVM 单测。
4. 出 APK + 电脑版包 + 源码包 + 验证报告 + `update.json`（双端 size / sha256 / 地址），三处指纹对账。
5. 真机自测清单随报告交付；装 APK 前先卸载旧版并清数据。
6. **每出一个安卓版必须同时出电脑版，只发手机版算未交付。**
