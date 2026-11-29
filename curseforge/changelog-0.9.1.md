## 0.9.1 —— 诊断日志、铁路限界、手动更新

**新增**

- **诊断日志 `logs/railplanner-diag.log`。** 3D 线每帧走的是哪条出口、地图界面、路线加载/保存、
  同步每一步、配置、更新检查，外加每 10 秒一行心跳（帧率、线数、路径、内存）。单文件 1 MB 滚动留 3 份。
  开关：设置页按钮、`/railplanner diag on|off|level|snapshot|report`、配置项 `diag`。
  **debug 包默认开、正式包默认关**；未捕获异常自动落 `logs/railplanner-crash-*.txt`。
- **铁路限界（K）。** 宽度（奇数 3–15）、向上净空、向下挖深、范围（16–256）、标红开关、待清数量。
  按 `isSolidRender()` 判定，跳过空气/液体/方块实体/轨道/沙砾；斜线先曼哈顿化再取横断面，
  45° 的横断面之间不会漏格子带。**OP 一键清理**走 WorldEdit 的 EditSession，`//undo` 能撤回，
  单次上限 20000 格；四个条件（创造、服务端装了本模组、装了 WorldEdit、OP 等级 2）全部服务端重验。
  没装 WorldEdit 的服务端照样正常启动，只是那个按钮不吃。
- **内网更新源** + `tools/publish-lan.py`：客户端可以从内网发布站取包，不走 GitHub。

**修复**

- 设置页右栏加了「铁路限界」入口后比左栏多一行，信息区行距收 1 px，720×450 下五行状态仍放得下。
- 发布页配色/字体/圆角对齐下载站那套 CSS 变量（浅色 + 深色两套）；`/release/` 页里的文件链接
  被解析成 `/release/release/xxx`，改成站内相对路径。

**变更**

- 服务端更新器 **1.1.3**：内网 debug 通道的 tag 恒为 `v0.9.1-debug`，只比 tag 永远判「已是最新」。
  现在把包名尾巴上的构建时间戳并进比较，下载后按站点原名落地。
- 服务端更新器 **1.1.7**：**发版之后不再轮询**。`tools/deploy-live.sh` 往 MCDR 根目录丢
  `railplanner_deploy.request`，插件 2 秒内接手——拉包、校验 sha256、换 jar、聊天栏 60/30/…/1 秒倒计时再重启，
  结果写 `railplanner_deploy.result`（updated / uptodate / failed，退出码 0 / 3 / 1）。
  `check_interval_minutes` 默认改成 0；游戏里也能触发 `!!railupdate deploy`。
  顺手修掉两个会让服务端白重启的坑：debug 包的 tag 不带后缀被判成正式版（每轮都「更新」）；
  站点重发同一个包时逐字节相同仍重启——现在先比 sha256，内容一致只回一句「已是最新（内容一致）」。

**升级注意**

- 存档格式与同步协议跟 0.9.0 **一样**，0.9.0 的客户端/服务端不用同时换。
- 想用 `deploy-live.sh` 或 `!!railupdate deploy`，服务端插件要一起换到 **1.1.7**。
