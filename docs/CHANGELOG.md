# 版本历史

| 版本 | versionCode | 主题 |
|---|---|---|
| 4.1.1 | 21 | **装机实测补丁**：修电脑版根目录文件夹翻倍；电脑版自带 Temurin 21 运行时（系统 JDK 损坏也能跑）；启动脚本通配 jar 名；测试 132 项 |
| 4.1.0 | 20 | **双端同版首版**：解析并发按批自适应（只往下收）；电脑版首发（Swing，同版本号同接口层）；测试落地 `tests/`，双端 127 项断言 |
| 4.0.0 | 19 | 解析失败率过高自动降档重试；失败清单加「重试失败」；解析逻辑收成 `resolveOne()` 单一入口 |
| 3.9.0 | 18 | 并发按需可调：解析 2–128 路、上传 1–8、下载 1–8，菜单「并发设置」+ 持久化 + 越界夹取 |
| 3.8.0 | 17 | 批量解析 32 路并发；前置修复 Cookie 罐并发加锁（P0）；解析失败明细清单；下载统一到「下载/蓝奏云」 |
| 3.7.0 | 16 | 全量审计驱动的修版：走查 9877 行源码，列 15 缺陷 + 12 缺口，修复 8 处（含短响应静默成功、目录缓存无上限两个 P0） |
| 3.6.0 | 15 | 回收站（列表/恢复/清空）、上传 2 并发、传输队列落盘、离线库按类型筛选 |
| 3.5.0 | 14 | 移动功能：文件 task=20 原子移动，文件夹走可回滚 `MovePlan` |
| 3.4.0 | 13 | 传输中心、离线库、多账号切换 |
| 3.3.0 | 12 | 断点续传、前台服务、缓存落盘、全局搜索、二维码、并行下载、崩溃日志 |
| 3.2.0 | 11 | 排序记忆、网格视图、文件类型图标 |
| 3.1.0 | 10 | 首个可用版本：登录、列表、上传、下载、重命名、删除 |

## 4.1.1 变更明细

### 电脑版根目录文件夹翻倍（装机实测发现）
- 根因：`LanzouApi.firstPage(folderId)` 内部已并行拉好「子文件夹 + 第 1 页文件」并 `out.items.addAll(...)`；
  电脑版 `MainFrame.refresh()` 又单独调 `api.foldersOf(folderId)` 再 addAll，等于文件夹加两遍。
  安卓端只用 `firstPage()`，所以无此问题 —— 是电脑版独有缺陷。
- 修法：删掉重复调用；新增 `com.vmb.lanzou.pc.ItemMerge.dedupe()` 按「`d:`/`f:` + id」去重保持顺序兜底
  （同名不同 id 的合法文件夹不合并），`refresh` 改用 `ItemMerge.dedupe(all)`。
- 单测：`PcTest` 新增 5 项（同 id 去重 / 同名不同 id 保留 / 顺序 / 文件不被并进文件夹 / null 安全）。

### 电脑版自带运行时
- 装机实测发现用户机 JDK 损坏：`javac`、`java X.java` 均抛
  `ClassFormatError: Incompatible magic value 346077139 ... java/io/BufferedReader`，但 `java -version` 正常；
  用系统 JDK 启动 jar 会「进程存活但没有窗口」。
- 安装包部署 Temurin 21 JRE 到 `runtime\`（144.8 MB），`启动.bat` 与快捷方式优先指向 `runtime\bin\javaw.exe`，
  找不到才退回系统 `javaw`。

### 启动脚本不再写死版本
- `启动.bat`：`for %%f in ("LanzouClassic-PC-*.jar")` 取 jar 绝对路径，横幅不再带版本号并打印实际包名。
- `启动.sh`：`ls LanzouClassic-PC-*.jar | head -1`。
- 注：4.1.1 发布包内的 bat 横幅仍为旧文案（仅控制台标题），源码已修，4.1.2 起发布包生效。

## 4.1.0 变更明细

### 解析并发按批自适应（安卓 + 电脑）
- `Concurrency.pickParse(total, configured)`：≤4→2、≤8→4、≤16→8、≤40→16、>40 用设定值，**只往下收不往上顶**。
- `pickHint()` 给一行说明文案；`MainActivity.downloadAll` 用 `effParse` 统一进度文案、`drainAdaptive` 实参、`curParallel`。

### 电脑版首发（同版本号 4.1.0）
- `LanzouClassicPC/`：`MainFrame`（登录、面包屑、文件表、双击下载、多选批量下载、上传、并发设置、任务表、打开下载目录）、`Pc` 入口。
- 自写垫片：`org.json`（递归下降 JSON 解析器）、`android.content.Context/SharedPreferences`、`pc/PcStore`（落 `~/.lanzouclassic-pc`）。
- 接口层不新写：`build-pc.sh` 编译前从安卓工程同步 `Http`/`LanzouApi`/`BatchResolve`/`Concurrency`/`RecycleParser`，单一来源。
- 发布形态：`LanzouClassic-PC-4.1.0.zip`（jar + `启动.bat` + `启动.sh` + `README-电脑版.md`）。

### 测试工程化
- 断言从临时目录搬进 `tests/`（5 组安卓 + 1 组电脑版）+ `tests/run-tests.sh` 一键跑通，合计 127 项。

## 每版固定动作

1. 改代码前备份干净基线到 `backups/<版本>-源码-<日期>/`；改错用备份重建。
2. 升 `AndroidManifest.xml` 的 `versionCode` / `versionName`，再 `bash build.sh`（产物名随 versionName，未升版就构建会覆盖上一版 APK）。
3. 把核心逻辑抽成零 Android 依赖的静态类，用工程 JDK 跑纯 JVM 单测。
4. 出 APK + 电脑版包 + 源码包 + 验证报告 + `update.json`（双端 size / sha256 / 地址），三处指纹对账。
5. 真机自测清单随报告交付；装 APK 前先卸载旧版并清数据。
6. 每出一版必须同时出电脑版，只发手机版算未交付。
