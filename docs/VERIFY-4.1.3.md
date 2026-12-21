# 蓝奏云经典版 4.1.3 交付验证

- 版本：**4.1.3**（Android versionCode 23）
- 双端同版：安卓 `com.vmb.lanzou` 4.1.3 ＋ 电脑版（Java + Swing）4.1.3，接口层同一份源码
- 验证日期：2026-12-21
- 签名证书 SHA-256：`961ac9d934239f9f37e7d1e995287f35897bb2eec80c69db42d0ba382441262c`（与 3.1.0 起各版同一把，可直接覆盖安装）

## 一、这一版改了什么

4.1.2 在真机上暴露了一个卡点：进不了子目录。双击在自动化下不可达，键盘也没有入口，等于「看得见文件夹、进不去」。4.1.3 就补这一条可用性缺口，改动只有两处：

1. **工具栏第一行末尾新增「进入文件夹」按钮**（`enterSelected()`）：没选东西提示「先在列表里选一个文件夹」，选到文件提示「选中的是文件，不是文件夹：xxx」，选到文件夹则直接进入。
2. **文件列表支持回车进入**（表格 `KeyAdapter` + `VK_ENTER` + 新私有方法 `firstSelected()`）：选中文件夹按回车即进入，`e.consume()` 避免误触其他默认行为。

其余（4.1.1/4.1.2 已接的六项文件操作、右键菜单、两行工具栏、并发档位）全部保持不变。

## 二、编译与测试

| 项 | 结果 |
| --- | --- |
| `bash build.sh`（安卓） | 通过，产物 `LanzouClassic-4.1.3.apk` 255120 B |
| `bash build-pc.sh`（电脑版） | 通过，产物 `LanzouClassic-PC-4.1.3.jar` 93103 B |
| `bash tests/run-tests.sh` | **141 项全过** |

测试分组：并发档位 36 / 批量解析核心 22 / 128 路压测 12 / 失败降档重试 22 / 请求头净化 6 / 电脑版核心 43。

## 三、真机验证（本轮关键突破）

1. **首次真正进入子目录**：`全部文件` →（点「进入文件夹」）→ `全部文件 / LanzouClassic`，面包屑与层级都正确，看到了 v4.0.0 / v4.1.0 / v4.1.1 三个子目录。长期挂着的「子目录 GUI 未复核」这一笔，就此清掉。
2. **新建目录**：在 `LanzouClassic` 下新建 `v4.1.3`，站点真实建成，列表由 3 项变 4 项。
3. **进入新目录**：点行 + `Down` + `Enter` 进入 `全部文件 / LanzouClassic / v4.1.3`，空目录「共 0 项」。
4. **用程序自己把这一版的五个文件传上去**：连续五次点「上传文件」→ 在文件选择框的「文件名」里粘贴绝对路径 → 回车。全部成功：APK 249.1 K、电脑版包 88.9 K、源码包 197.3 K、更新清单 1.9 K、验证报告 6.3 K。上传后列表显示「共 5 项」，大小与本地一致。**这就是用户要的「传文件」——不是网页传，是程序自己传。**

## 四、电脑版装机验证

- 安装目录 `C:\Users\Admin\LanzouClassic-PC\`，jar 为 4.1.3（93103 B），旧 jar 已归入 `_old\`
- 自带 Temurin 21 运行时，进程 PID 26348，标题「蓝奏云经典版 · 电脑版 4.1.3」
- 新增的「进入文件夹」按钮在装机版上可见可用（第一行末尾），回车进入同样生效
- 桌面与开始菜单快捷方式均指向该 jar，双击即用

## 五、指纹（三处对账）

| 产物 | 大小 | SHA-256 |
| --- | --- | --- |
| `LanzouClassic-4.1.3.apk` | 255120 B | `d48fb3387174dabd947c3e37ad6f65f76f59eef3c53d68ed93669d3c1c97bbd6` |
| `LanzouClassic-PC-4.1.3.jar` | 93103 B | `d9299db43522b168fe11e09c93ebab4746bac65dd3c78466acde97711931fccb` |
| `LanzouClassic-PC-4.1.3.zip` | 90991 B | `26f739bc6f0a3ec217f6e8322a7c6129a2416c6b764057cf0e6093f0ebf08f27` |
| `LanzouClassic-4.1.3-src.zip` | 202019 B | `03aa6545d8ea19b5c03c774fc920aef943e6758e3f37542c2f1df73f72f9fa3a` |

## 六、下载地址

**蓝奏云（目录 `LanzouClassic / v4.1.3`，folder id 14415416）**

| 文件 | 地址 | 提取码 |
| --- | --- | --- |
| APK | https://wwbmq.lanzouv.com/iKc4j4kesqmf | 2pj9 |
| 电脑版包 | https://wwbmq.lanzouv.com/inX8V4kesrkj | 2sn9 |
| 源码包 | https://wwbmq.lanzouv.com/i5di14kest9a | i42e |
| 更新清单 | https://wwbmq.lanzouv.com/iYzhU4kesugd | 5027 |
| 验证报告 | https://wwbmq.lanzouv.com/ilPiY4ket8yf | 5p1v |

**CDN（直链）**

| 文件 | 地址 |
| --- | --- |
| APK | https://aka.doubaocdn.com/s/Uny99H2nFa |
| 电脑版包 | https://aka.doubaocdn.com/s/SZh5yfN2r8 |
| 源码包 | https://aka.doubaocdn.com/s/UNX2oalV8X |
| 更新清单 | https://aka.doubaocdn.com/s/37Tis72z3v |
| 验证报告 | https://aka.doubaocdn.com/s/aDAxoSZC9d |

## 七、这一轮摸出来的操作经验

- 自动化点 Swing 表格行时，坐标按整屏归一换算，落在截图里会**系统性偏上一行左右**；稳的做法是「点一行 → `Down`/`Up` → `Enter`」，不逐像素点。
- 弹窗里的文本框，`typeText` 与 SendKeys 都不生效，**只有 `Control+a` + `paste` 有效**。
- 模态弹窗默认按钮用 `Enter` 触发，比点坐标稳。
- 文件选择框（JFileChooser）虽然标题写着「可多选」，但列表在自动化下填不进去；可靠路径是**在「文件名」里粘贴完整绝对路径后回车，一次一个文件**。
- `omni_device_use` 的 `click` 不支持右键与多击，右键菜单与双击在自动化下不可达——这也是 4.1.3 要加「进入文件夹」按钮与回车入口的根本原因。

## 八、已知问题（下一版处理）

1. **「分享链接」按钮的选择判定偏脆**：列表里已有选中行时点它，仍可能提示「分享一次只取一项的链接」（弹窗抢了默认按钮，选中行被当成无效）。本轮五个文件的分享地址改用**同一套接口层**（`LanzouApi.share`）的命令行小工具 `tools/ShareDump.java` 取到，功能本身没问题，是 GUI 取选择那一步不稳。下一版改成「取当前行优先，多选时逐个取」。
2. **文件夹删除不入回收站**：4.1.2 真机删掉一个空文件夹后，回收站仍显示为空。可能是站点对文件夹物理删除，也可能是 `RecycleParser` 只解析文件行，需抓一次回收站原始 HTML 定性。
3. **站点没有原子「移动文件夹」接口**，选文件夹点「移动到」会被正确拦下并提示，属已知限制。
4. 右键菜单虽已实现，但在自动化下点不出来，人工可用，未经自动化复核。

## 九、回滚与备份

- 源码基线备份：`backups/LanzouClassic-4.1.3-源码-20261221/`（android / pc / 产物）
- 电脑版旧 jar 保留在 `C:\Users\Admin\LanzouClassic-PC\_old\`（4.1.0 / 4.1.1 / 4.1.2）
- APK 可覆盖安装（同一签名），降级需先卸载清数据，再装旧包
