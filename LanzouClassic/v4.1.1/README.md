# 蓝奏云经典版 4.1.1（安卓 + 电脑双端）

2026-12-21 发布。装机实测驱动的补丁版。

## 本版修了什么

1. **电脑版根目录文件夹翻倍**：`LanzouApi.firstPage()` 内部已并行拉好「子文件夹 + 第 1 页文件」，电脑版 `refresh()` 又单独取了一次 `foldersOf()` 再 addAll，等于文件夹加两遍（安卓端只用 `firstPage()`，无此问题）。去掉重复调用，并新增 `ItemMerge.dedupe()` 按「类型 + id」去重兜底。
2. **电脑版自带运行时**：用户机 `D:\KotlinDev\jdk` 的 `lib/modules` 损坏，`javac` 与 `SSLContext.getDefault()` 都抛 `ClassFormatError`，纯依赖系统 JDK 会「进程活着没有窗口」。安装包内置 Temurin 21 JRE（`runtime\`），启动脚本与快捷方式优先用它。
3. **启动脚本不再写死版本号**：`启动.bat` / `启动.sh` 用通配取 jar，换版只替换 jar。

## 下载

| 产物 | CDN | 蓝奏云 |
|---|---|---|
| 安卓 APK | https://aka.doubaocdn.com/s/uJYIs8WadO | https://wwbmq.lanzouv.com/ijNku4ked3vg 密码 gc1u |
| 电脑版包 | https://aka.doubaocdn.com/s/dURYiEPhnT | https://wwbmq.lanzouv.com/iavbN4ked3xi 密码 c9ix |
| 双端源码 | https://aka.doubaocdn.com/s/cw2PoAHvln | https://wwbmq.lanzouv.com/i2fhx4ked3za 密码 d7m6 |
| 验证报告 | https://aka.doubaocdn.com/s/3yev3aIZ4i | https://wwbmq.lanzouv.com/iVKfS4ked42d 密码 3as1 |
| 更新清单 | https://aka.doubaocdn.com/s/tdscnRKDTA | https://wwbmq.lanzouv.com/iwVKI4ked41c 密码 aa2r |

## 指纹

- APK：`255120 B` / `69a174719d2664b1304f77cfcb3c3b4dfdc31b10b8ab41b4a9d4e3f7a71151dd`
- PC jar：`79631 B` / `23dcec196ac8d1dfa3890a571a68869ace76f023ffd05aab5b126a4e06774e14`
- PC zip：`77389 B` / `ea49bf063a661b4660982077f25d33eff02d2f1b6c0a4a40dbce7f7550b3c70b`
- 源码 zip：`192504 B` / `6b1cf2ce9fe40778843dccb6ffd5a29c1534d11e142cce3a0b2f41c57b723992`
- 签名证书 SHA-256：`961ac9d934239f9f37e7d1e995287f35897bb2eec80c69db42d0ba382441262c`（3.1.0 起同一把，可覆盖安装）

## 安装

- 安卓：先卸载旧版并清数据，再全新安装。
- 电脑版：解压 → 双击 `启动.bat`（自带运行时）；Windows 装机四步见验证报告第四节。
- 测试：`bash tests/run-tests.sh` → 132 项（安卓 98 + 电脑 34）。
