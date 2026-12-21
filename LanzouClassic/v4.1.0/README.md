# 蓝奏云经典版 4.1.0（双端同版首版）

发布日 2026-12-21 ｜ 安卓 versionCode 20 ｜ 电脑版 4.1.0

## 下载

| 产物 | 大小 | 直链 | 蓝奏云镜像 |
|---|---|---|---|
| 安卓 APK | 255120 B | https://aka.doubaocdn.com/s/nZCzxaIKSS | https://wwbmq.lanzouv.com/iJWER4keb8kd 密码 `7bfq` |
| 电脑版包（zip） | 76379 B | https://aka.doubaocdn.com/s/U0QCsCy0yV | https://wwbmq.lanzouv.com/icPsg4keb8le 密码 `962b` |
| 双端源码 | 183803 B | https://aka.doubaocdn.com/s/LMAd9hndzU | https://wwbmq.lanzouv.com/i5pl04keb8mf 密码 `8iph` |
| 验证报告 | 6817 B | https://aka.doubaocdn.com/s/wS4g3MGbsX | https://wwbmq.lanzouv.com/iAqfu4keb8jc 密码 `27qu` |
| update.json | — | — | https://wwbmq.lanzouv.com/i2gJL4keb8ha 密码 `h2bj` |

指纹见 `manifest.json`。

## 这一版做了什么

### 解析并发按批自适应
3 个文件不再硬开 32 路。

- `Concurrency.pickParse(total, configured)`：≤4→2、≤8→4、≤16→8、≤40→16、>40 用设定值
- **只往下收，不往上顶**：设 128 下 3 个文件走 2 路；设 8 下 200 个文件仍是 8 路
- `MainActivity.downloadAll` 用 `effParse` 统一进度文案、`drainAdaptive` 实参与 `curParallel`

### 电脑版首发
- `LanzouClassicPC/`：`MainFrame`（登录 / 面包屑 / 文件表 / 双击下载 / 多选批量下载 / 上传 / 并发设置 / 任务表 / 打开目录）、`Pc` 入口
- 自写垫片：`org.json`（递归下降解析器）、`android.content`、`pc/PcStore`（落 `~/.lanzouclassic-pc`）
- 接口层零重写：`build-pc.sh` 编译前从安卓工程同步五个共享类
- 运行：解压 → 双击 `启动.bat`（Windows）/ `启动.sh`（macOS、Linux），需要 JDK 8+，推荐 17

### 测试工程化
- `tests/` 落地 5 组安卓 + 1 组电脑版断言，`bash tests/run-tests.sh` 一键跑
- 本轮实测 **127 项全过**（安卓 98 + 电脑 29）

### 真实站点链路验证（本轮新增能力）
在无桌面云主机上直接跑接口层：

- `hasLogin()` → `false`
- `firstPage("-1")` → `AuthException：登录状态已失效，请重新登录`（真实响应解析正确）
- `login(不存在账号)` → `用户名不正确`（服务器原文，说明 HTTP + 表单 + JSON 解析 + 错误映射整链可用）

## 电脑版与手机版差异（本版）

电脑版暂无：断点续传、回收站、分享链接/提取码/二维码、移动/重命名/删除/备注、多账号。
差异明细见 `README-电脑版.md`。

## 安装

- 安卓：**先卸载旧版并清数据，再全新安装**（签名与历史一致，也可覆盖安装）
- 电脑版：解压后双击启动脚本
