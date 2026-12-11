# 更新记录

## 1.3.0 — 2026-12-11
**适配 DSH Desktop 0.2.3-alpha.4+**
- **宿主内部鉴权适配**：DSH 0.2.3+ 移除了 `connection.authenticatedUrl`，改用 `connection.createPeer({ principal: { kind: 'owner' } })` + `connection.authentication.register(...)` 签发回环网关专用的内部会话 Cookie（`dsh-mh-upstream`），同时保留旧版 `authenticatedUrl` 回退。
- **Cordis 4 服务隔离兼容**：通过 `ctx.get('connection.authentication')` 等安全方式读取未直接注入的宿主服务，并改进一键自检的 `upstream-auth` 校验项。
- **代理请求源策略与静态缓存修复**：转发上游时剥离 `sec-fetch-site` / `sec-fetch-mode` / `sec-fetch-dest`，避免扫码或外链进入触发 403；WebSocket 升级透传首包 `head` 字节并在 401/403 时强制刷新内部 Peer 凭证；仅对带 `rev=` 或上游显式 `immutable` 的 `/plugins/` 资产缓存为 `immutable`，保留 `/plugins/<pkg>/assets/*` 的 `ETag` + `no-cache` 策略。
- **远程端防误改加固**：宿主端接口同时识别 `x-dsh-panel-view: client` 与内部网关 Cookie，对所有仅限本机的 POST 路由直接返回 403。
- **原生响应式抽屉兼容（及旧壳 Issue #1 修复）**：检测到 DSH 0.2.3+ 原生响应式侧栏抽屉（`[data-sidebar-drawer]` / `[data-sidebar-mask]` / `[data-shell-leading]`）时自动退让，不隐藏侧栏、不重复注入浮动按钮或状态条；同时在旧壳回退模式修复抽屉/右侧栏 `z-index` 覆盖与定时器防抖问题。
- **客户端模块清单更新**：`dsh.client` 移除 `immediately: true`，显式声明注入 `@deepseek-ai/dsh-client-ui-layout` 与 `@deepseek-ai/dsh-client-ui-sidebar`。

## 1.2.0 — 2026-11-04
**新的连接支持方式**
- 现已支持虚拟组网功能！皎月连也可以畅快的使用插件了！
- 添加新的链接说明以及教程

**手机Ui界面兼容**
- 「界面」页签现在手机端也能看到：远程页面只改自己这一台（跟随默认 / 自动 / 手机 / 平板 / 兼容），电脑端可以设默认档，并在设备列表里逐台覆盖。两台手机可以一台用手机版、一台用兼容版，互不影响。
- 侧栏里的功能入口（插件 / 自动化任务 / 生活 / 记忆 …）上方多一行「功能入口 ▴」，点一下整列收起。只在窄屏且侧栏展开时出现，电脑端不受影响。
- 远程端（手机）隐藏总开关，连接页只留「请在 host 端查看」的解释；远程页面看到的设置本来也改不动（那一组 API 会 403）。
- ！重要提示！：使用小米/红米手机等的小伙伴们，由于其系统的特殊性，请不要使用系统自带的浏览器或者APK，使用qq浏览器或者Chrome即可避免ui无法点击或同步的问题！

**文件传输功能**
- 新添加文件传输功能，现在可以实现手机以及电脑的文件互传，也可以叫大鲸鱼帮你传喔~

**面板**
- 顶部分栏最右侧显示插件版本；npm 上有新版时变黄色徽标，点一下复制升级命令。
- 进行的基础的功能分类

## 1.1.0 — 2026-11-04

**第五个入口：局域网 / 虚拟组网**
- 网关可监听 0.0.0.0，面板列出本机所有 IPv4 并标出二维码用的是哪一个，可手动指定网卡；适配皎月连、ZeroTier、Radmin VPN 这类虚拟组网。
- 网卡排序：物理网卡优先，其次虚拟组网，虚拟机网卡垫底。

**手机视图三档**
- 自动 / 手机 / 平板 / 兼容：手机档给原生 viewport 与手机皮肤（侧栏变抽屉、字号可读），平板档按真实宽度铺满，兼容档是 1280 缩放兜底。
- 修掉「手机上字小、点不准、滚动失灵」的根因：DSH Web 前端没有宽度断点，窄屏只是被压缩。

**一键自检 + 诊断**
- 面板「一键自检」按 开关 → 网关 → 上游 → 入口 → 设备 逐步给出 ok / warn / fail 与处理建议；tools/diagnose.mjs 是只读的命令行版。
- 外部隧道会核对 SakuraFrp 日志里的转发端口与网关实际端口，只在真的不一致、且 frpc 没连上时才报警。

**独立文件池**
- 不再依赖 life-helper：上传 / 列表 / 下载 / 删除，默认存 ~/.dsh/remote-access/files，位置可改，电脑本机能弹原生文件夹选择框；单个文件上限 200 MB。
- 修掉两个上传 bug：FileList 被提前清空导致 0 个文件、透明 input 只有 1px 导致点不到。

**电脑端 / 远程端分离**
- 网关给转发请求打 x-dsh-panel-view: client；本机设置类接口（开关、密码、入口、设备、文件池等）对远程一律 403。

## 1.0.3 — 2026-10-31
- 补上 npm 元数据：`repository`（指向本仓库的 `plugins/dsh-mobile-harness` 子目录）、`homepage`、`bugs`、`author`。npm 页面从此能看到源码链接，插件市场收录时也能把仓库与包关联起来算下载量。
- 功能零改动，代码与 1.0.2 完全一致。

## 1.0.2 — 2026-10-31
- cloudflared 下载从 2 个地址扩到 8 个（官方 + ghfast.top / gh-proxy.com / ghproxy.net / hk.gh-proxy.com / github.moeyy.xyz / gh.llkk.cc / kkgithub），逐个试；支持环境变量 `DSH_CLOUDFLARED_URL` 指定自己的镜像（优先生效）。
- 下载中面板多一个「停止下载」按钮：不用再等 8 个地址各自超时。
- 程序就绪后多一个「删除」（点两次确认）：binary 损坏或下到一半时，删掉重下即可，不用去翻目录。
- 机器上已装 cloudflared（PATH 里能找到）就直接用，不再下载；面板会写明「用的是系统 PATH 里的 cloudflared」。
- 下载全部失败时，提示里直接给出目标路径与 `DSH_CLOUDFLARED_URL` 用法。

## 1.0.1 — 2026-10-31
- 面板「网络入口」把 Tailscale 排到最后，并直接标注「不推荐：走 DERP 中继时延迟高」；外部隧道与 Cloudflare 排前两位。
- 发布到 npm：`npm i dsh-mobile-harness`（或 `dsh plugin --profile desktop add dsh-mobile-harness`）。

## 1.0.0 — 2026-10-31

第一个公开发布：插件 `dsh-mobile-harness@1.0.0` + 可选的 Android App 1.0.0（versionCode 31，约 4 MB）。

**电脑端**
- DSH 里多一页「远程访问」：二维码（一次性票据）、密码、四种网络入口、设备准入，状态全部持久化。
- 入口推荐外部隧道（SakuraFrp / 任意外网地址）与 Cloudflare 快速隧道；Tailscale 可选，走中继时延迟偏高。

**手机端**
- 浏览器扫码即用，不需要装 App；窄屏皮肤自动生效。
- App（可选）：相机扫码、四个入口 chip、密码按地址记住、密码错了自动清掉、下载落盘。

**准入**
- 密码 → 6 位配对码两端核对 → 设备白名单；扫码本身不放行。
- 在线上限、待同意队列、在线绿点置顶 / 离线灰灯、移除 = 断开 + 撤销信任、拉黑、全部下线、诊断包（白名单字段）。

许可：MIT。
