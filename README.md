# 蓝奏云经典版

蓝奏云网盘的纯原生 Android 客户端。**纯 Java + 系统 HTTP（HttpURLConnection），界面 100% 代码自绘，不加载任何网页**，`res/layout` 与 `res/drawable` 全部为空。

- 包名：`com.vmb.lanzou`
- 当前版本：**4.0.0**（versionCode 19）
- minSdk 24 / targetSdk 34
- 源码规模：28 个 Java 文件，约 10500 行

## 这一版做了什么（4.0.0）

1. **失败率过高自动降档重试**：一批里失败超过 30%（且批次 ≥10 项）就把并发减半、只重跑失败项，最多 2 轮；成功项跨轮累加，失败清单只留降档后仍失败的。
2. **失败清单加「重试失败」**：手动按 `min(设定, 64)` 路再跑一次，仍失败会再弹清单，可反复点。
3. **解析逻辑收成单一入口**：`resolveOne()` 供批量下载与手动重试共用。

上一版（3.9.0）把并发做成按需可调：**解析 2–128 路、上传 1–8 路、下载 1–8 路**，菜单「并发设置」里选档位或自定义输入，写入 `SharedPreferences`，重启保持；越界自动夹取（输 1 变 2、输 129 变 128、输 0 回默认）。

## 功能概览

- 文件管理：列表/网格、排序记忆、分页加载（上限 200 页）、新建文件夹、重命名、删除、移动（文件原子移动，文件夹走可回滚的移动计划）
- 下载：直链解析、断点续传（`.part` + Range）、前台服务、通知栏进度、落盘到系统「下载/蓝奏云」
- 上传：多选、目录选择、并发 1–8、大小上限 100MB
- 分享：生成分享链接与二维码（内置编码器，不依赖第三方库）
- 其他：传输中心、离线库、回收站（列表/恢复/清空）、多账号切换、全局搜索、崩溃日志

## 构建

需要 Android SDK build-tools、`platform/android.jar`、JDK 17：

```bash
bash build.sh   # aapt2 → link → javac → d8 → zip → zipalign → apksigner
```

产物落在 `build/LanzouClassic-<versionName>.apk`，签名用 debug keystore（android/android），各版本共用同一把，可覆盖安装。

## 并发与配置

| 项 | 范围 | 默认 | 位置 |
|---|---|---|---|
| 解析并发（批量下载直链解析） | 2–128 路 | 32 | 菜单 → 并发设置 |
| 上传并发 | 1–8 路 | 2 | 同上 |
| 下载并发 | 1–8 路 | 3 | 同上 |

存储的键名：`parse_parallel` / `upload_parallel` / `download_parallel`（`SharedPreferences` 文件 `lz`）。

## 目录

```
src/com/vmb/lanzou/
  MainActivity.java     主界面与各面板（约 4160 行）
  LanzouApi.java        站点接口封装
  Http.java             系统 HTTP + Cookie 罐（带锁）
  BatchResolve.java     批量直链解析（任意并发 + 自适应降档重试）
  Concurrency.java      并发策略（上下限、档位、夹取）
  TransferCenter.java   下载队列、断点续传、落盘
  UploadQueue.java      上传队列
  GlassDialog.java      对话框组件
  ...（完整清单见 docs/SOURCE.md）
```

## 文档

- [4.0.0 验证报告](docs/VERIFY-4.0.0.md)
- [版本历史](docs/CHANGELOG.md)
- [源码包与构建产物清单](docs/SOURCE.md)

## 说明

本项目通过逆向开放接口与自绘界面实现，仅用于个人学习与自用。站点接口可能随时变动；遇到解析失败请先降低并发（128 路对 PHP 站点是高压，会触发限流）。

构建机无 KVM，界面与运行时行为未经真机自动化验证，每个版本的验证报告都附了真机自测清单。
