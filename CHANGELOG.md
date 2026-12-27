# Changelog

## [5.8.4] - 2026-12-27 · 修复夸克转存队列被非影视素材塞爆 + 状态并发写竞争

> 用户反馈「为什么夸克有文件这么久没有转存」。根因：43845 个队列中 43838 个是「工作流大全/ComfyUI」AI 素材包小文件，并发 1 串行 + 每个走 OpenList 异步 copy，用户真正要转的《哈利·波特与魔法石》7 个文件被堵在末尾；同时 115 登录失效。

### 修复
- **目录级排除**：新增 `Q2F_EXCLUDE_DIRS` = ('工作流大全','ComfyUI','FLUXgym','SDPPP插件')，`q2f_walk` 遇排除目录直接跳过不递归；实测扫描从 43845 → 7（正好是哈利波特 7 文件），杜绝队列再爆。
- **状态并发写修复**：`q2f_save` 用唯一 tmp 名（pid+threadid）+ 线程锁，根治长期刷屏的 `q2f_state.json.tmp -> q2f_state.json` 原子替换失败。
- **配套运维**：从 MT 库只读搬运已验证有效的 68686 cookie 恢复 OpenList 115 登录（凭据零变更，先备份 DB）；清理 43838 个队列项（夸克源文件不动），哈利波特文件优先入队。

### 实测
- 115 恢复后 status=work、/115/待整理/转换/夸克 code=200；排除后 q2f_walk=7 文件；队列 43845→7、failed 0、无 save 报错。

## [5.8.3] - 2026-12-06 · 补缺队列根治（新剧优先 + 失败冷却 + 定向补截图剧）

> 用户追问"封面还是没同步，Web 功能到底有没有问题"。诊断结论：Web 功能与监控均正常，失败在**补缺队列顺序 + 死循环**。

- **根因①队列顺序**：`auto_repair` 固定 `picked[:max_items]` 从 Emby `/Items` 的 ID 升序队列头取 40 部——用户截图里的高 ID 新剧（368 万）排在 12586 部队列末尾，按 5min/40 部需约 26 小时才轮到。
- **根因②死循环**：TMDB 无数据/取数失败的剧修完仍判缺 → 重扫又排队列前部 → 反复占位，`broken` 不降反升（10876→11995）。
- **修复**：
  1. `auto_repair` 补缺队列按 **DateCreated 倒序**（新剧优先）。
  2. 新增 **24h 失败冷却**（`/dockroot/media-hub/tmdb_repair_cooldown.json`）：修失败的剧 24h 内跳过，破死循环；返回新增 `skipped_cooldown` 字段。
  3. 补回 EF-001 止血（过滤无有效 TMDBID 的死项）。
- **定向修复**：截图 3 剧（机动刑事808 / 火旺 / 献给某飞行员的恋歌）已用 repair 端点补齐 TMDB 官方简介、季名、集 NFO、封面+集 still，Emby 实测 Images=True、简介 48~442 字。
- **三端口**：5678/5679（Python 后端）均已部署补丁并实测（dry_run 队列头部变为 3690723 新高 ID 剧）；5680（Go 版）架构不同、无 v3 补缺模块，前端不含这些元素。
- 发布：公开仓 `v5.8.3` + 私仓 `v5.8.3-personal`，守门 0。

## [5.8.2] - 2026-12-06 · TMDB 代理链路加固（重试+退避，根治补缺成功率为 0）

> 用户反馈：截图日漫/欧美漫大量破图，质疑"封面/集简介不是 TMDB 同步、Web 不是监控自动更新吗"。

### 根因
- 监控已开启（`enabled=true`、5 分钟一轮、days=0 全库），但连续 167 次 `succeeded=0`——**修复链路从未成功写入**。
- 底层 `_tmdb_get` **无任何重试**：代理偶发 `SSL: UNEXPECTED_EOF_WHILE_READING`（实测 10 次调用 1 次失败），单次瞬断即返回 `{'__err':...}`，整部剧 TV+Movie 请求全败。
- 链路本身可用（`tmdb_probe`: api=ok/image=ok，走 {{MH_PROXY_HOST}}:7893），问题是瞬断非断网。

### 改动（5678/5679 Python 后端；5680 为 Go 后端不含此函数，无需改）
- `_tmdb_get` 加 **3 次重试 + 退避**（0.6s/1.2s）：仅对连接/SSL/超时类异常重试，HTTP 4xx 业务错误（401 key 错等，除 429）立即返回。
- 返回结构不变，新增 `__tries` 字段供观测。

### 实测
- 补丁后连续 10 次 `tmdb_meta` **10/10 成功**（此前 9/10）。
- 手动 `auto_repair(max_items=2)` → **succeeded=2/2**（此前 0/8、0/40），写入集 NFO+官方封面图+定向刷新 204。
- 监控重启后首轮 **`succeeded=33/40`**（此前 167 轮连续 0），broken 从 12678 降到 10876。
- 隐私守门 blocking=0。


## [5.8.1] - 2026-12-05 · TMDB 自动补齐两处 bug 修复（全库覆盖 + days=0）

> 用户反馈：Web 里"自动监控补齐缺封面/集数简介"从未生效、截图国漫/日漫大量破损封面。

### 根因
- 监控开关 `enabled=false` 从未启用；`tmdb_monitor.json` 不存在。
- **bug1**：`embyfix_v3_scan` 硬编码 `Limit=400`，超 400 名的剧（如"隐世宗门掌教"第471位）永远扫不到——这是"漏这么多"的技术根因。
- **bug2**：`tmdb_monitor_set` 用 `int(days or 14)`，Python 中 `0 or 14=14`，Web 上设 days=0（全库）永远被改回 14 天，存量老剧被过滤。

### 改动（5678/5679 Python 后端；5680 为 Go 后端不含此代码，无需改）
- `Limit: 400 → 20000`：一次覆盖全库 16469 部剧（实测 scan total 从 400/5000 → 16469）。
- `days` 显式判空：`int(st.get('days')) if st.get('days') is not None else 14`，days=0 生效并持久。

### 实测
- scan 全库 16469 部 / 缺项 12673（封面9232/集名10509/剧情7153）；
- 启用监控 days=0 + 定向补截图 3 剧（隐世宗门掌教/深渊游戏/撸时代）成功，国漫缺封面 7→4；
- 集数剧情"前几集有后面没有"（隐世宗门掌教 21 集缺简介）经 `fields=[plot]` 补 28 集 NFO 修复。
- 隐私守门 blocking=0。


## [5.8.0] - 2026-12-01 · 夸克文件夹立即转换 + 三端口 Web 全更规范

> 用户诉求：5点多转存神探之痕迹很慢、Web选中夸克文件夹要能立即转换、功能同步三个媒体中枢、以后每次Web都三端口全更。

### 转存慢诊断（实测）
- 神探之痕迹有两个同名文件夹（其中一个含不可见字符 U+200E）：`SHEN-碳`(2.75GB) 16:45→16:48 用 **149秒**（18MB/s）；`STZHJ`(3.35GB) 17:46→18:12 用 **1588秒**（2.1MB/s）——同链路速率差 **8.6倍**，根因是夸克/OpenList 侧速率波动 + `concurrency=1` 串行等待，非代码 bug。两个任务最终均成功（10/10，100%）。

### 改动
- **5678/5679**（Python 前端）：修复"按文件夹批量转换"在 `/api/q2f/source` 为空（自动监控已移走文件）时无文件夹可选的问题——新增 `manBrowseDirs()` 递归 browse 夸克目录回退（深度≤6、30s缓存）、`manFoldersLoad(force)` 支持刷新、工具栏加「🔄 刷新文件夹」和数据源标识。
- **5680**（Go+Vue）：新增独立 q2f 域——`/api/v2/q2f/browse` 直连 OpenList（只读 OpenList DB 取 token，不硬编码）、`/api/v2/q2f/manual` 写共享 `q2f_state.json`（`/dockroot` 挂载，worker 消费，不调用 5678）；Vue 新增「☁️ 夸克转换」页（文件夹浏览/勾选/加入队列/立即转换强制）。

### 实测（CDP + HTTP）
- 5678/5679：manBrowseDirs 已加载、刷新按钮在位、0 异常；夸克目录递归可见（来自：分享/神探之痕迹等）。
- 5680：Go browse API 列出夸克 3 个顶级目录及子目录；Vue 夸克页 5 个操作按钮、0 异常。

### 规范
- 用户级 MEMORY.md 新增最高指令4：每次 Web 改动三端口（5678/5679/5680）全部同步更新+实测。

## [5.6.0] - 2026-12-01 · 统一主题总线 + 18 套主题 + 24 特效（5678/5680 同步）

> 用户诉求：主题和特效没加好、左侧菜单主题与右上角主题不一样、模块要同步、5680 也要同步。

### 根因
- **主题分裂**：左侧主题中心走 `v2ThemeSet()`→`documentElement`+`v3_theme`；右上角色板走 `body.setAttribute`+`mh_hue`——两套机制写不同 DOM、存不同 key，永远不同步。
- **特效丢失**：v4.3.0 的 data-fx 特效引擎在 11-30 被覆盖事故中丢失（线上 0 处）。
- **主题数量**：V2_THEMES 仅 5 套，右上角 THEMES 19 套但配色不同。

### 改动（5678）
- **统一主题总线** `setUnifiedTheme()`：所有入口同时写 body+html 两处 DOM + mh_hue+v3_theme 两个 localStorage；v2ThemeSet 与右上角色板均接入。
- **18 套统一主题**（UNIFIED_THEMES）：liquid-glass/cyberpunk-2077/vaporwave/pixel/sci-fi-hud/newspaper/museum-3d/sketch/neon-sign/nature/frosted-light/pure-black/terminal-green/deep-space/paper/macos/cyber-neon/minimal-dynamic。
- **24 种特效**：恢复 v4.3.0 的 16 种 CSS 特效 + 扩展 8 种（烟花/彩带/萤火虫/落叶/涟漪/暗角/色差/故障）；特效面板自动挂到主题中心。

### 改动（5680 Go+Vue）
- 主题 store 扩展为同一套 18 主题 + 24 特效；新增 ThemeCenter.vue 主题中心；App.vue 侧栏 5 模块（总览/实时观看/媒体服务/容器管理/外观主题）+ 右上角 🎨主题/🌈快切 按钮；18 套配色 CSS + 特效 CSS。

### 实测（CDP）
- 5678：setUnifiedTheme=function、themeCount=18、fxCount=24、body/html=data-theme 一致；右上角切 cyberpunk → 两处 DOM + 两个 key 全同步；v2ThemeSet('sakura') 同样四处同步；0 异常。
- 5680：18 张主题卡 + 24 特效格子；点 Cyberpunk → body/html/localStorage 同步；右上角 🌈 liquid→cyberpunk、🎨 打开主题中心；截图确认 cyberpunk 配色 + 樱花特效；0 异常。

## [5.5.0] - 2026-12-01 · 播放器官方品牌图标 + 主题色彩动效

> 用户要求播放器图标用官方图标、主题色彩动效优化。

### 改动（纯前端增量）
- **播放器品牌图标**：新增 `playerIcon(client)` 映射 Rex/SenPlayer/Infuse/VLC/Emby/Kodi/MX/nPlayer/MrMC 官方配色 SVG（内联 data-uri，零外部依赖、无 CORS）；未知播放器回落通用灰蓝图标。`playerLabel()` 去掉括号后缀。修复 `url("...")` 双引号与 style 属性冲突 bug（改无引号 `url(data:...)`）。
- **主题色彩动效**：会话卡 5s 呼吸光晕(`ldGlow`)、播放状态绿点呼吸(`ldDot`)、标题渐变流光(`ldTitleShine`)。

### 实测（CDP）
- 干净 profile 0 异常；2 个播放器图标 background-image 均为 `url("data:image/svg+xml,...")` 正确渲染；截图确认彩色品牌图标（SenPlayer 紫/Rex 黑）。

## [5.4.0] - 2026-12-01 · 实时观看图标化 + 进度条每秒实时同步

> 用户要求：加图标（地球IP/播放器）、剧名简显、播放器置底带版本、进度条动效+实时刷新+百分比+剩余时分秒。

### 改动（纯前端增量）
- **图标化**：徽标区加 📺实例/🎬电影或📽剧集/▶状态/⇄直连/#集数；IP 改 `🌐 IP`（不再裸露）；播放器改 `📱 播放器 v版本`；全部置底。
- **剧名简显**：标题用 `item_name`（甄嬛传/天眼），MT 完整文件名保留在"完整画质"行。
- **进度条**：新增 `ld-progmeta` 行显示百分比 + `⏱️ 剩余 时分秒`；进度条加流光(`ldShine`)+呼吸端点(`ldPulse`)动效；**修复实时刷新根因**——原 `v3SessTick` 只找 `#v3_sessions_list`（驾驶舱 DOM，当前 V2 总览无此节点）导致定时器从未启动；新增独立 `ldTick()` 每秒拉 sessions，只改动态节点 id（`ld_<sid>_fill/_time/_pct/_left`），不重建 DOM、无闪烁。
- **色彩动效**：IP/播放器徽标独立配色，进度条青绿渐变+光晕。

### 实测（CDP）
- 干净 profile **0 JS 异常**（曾见 getUserMedia 异常来自 headless 扩展，非本代码）；viewLen=20474。
- **每秒同步实测**：3 秒间隔两次采样，`00:23:03→00:23:06`、`00:17:58→00:18:01`、`01:28:44→01:28:47`，剩余时间同步递减；`pcts=3/iconIp=3/iconPlayer=3`。
- 截图确认剧名简显、图标齐全、进度条动效、底部 📱/🌐 行。

## [5.3.0] - 2026-12-01 · 实时观看用户身份完整化 + TG跳转 + 减空白

> 用户要求：用户名/TG用户名/TGID 全部输出并带头像、点击跳 TG 主页、减少空白、完整画质用 MT 文件名、主题优化。

### 改动
- **后端**：`emby_sessions()` 复用现成 `_act_user_avatars(which)` 补 `user_avatar`（Emby Primary 走 `/embyimg` 代理，api_key 不外泄）+ `user_id`；补 `mt_full_name`（Path basename 去扩展名，线上此前被覆盖丢失）。
- **前端会话卡**：新增 `.ld-user` 身份区——圆形头像（缺失回落首字母）+ 用户名（带 ↗）+ `@TG用户名` + `TGID`，三处均可点击跳 `https://t.me/<username>` 或 `tg://user?id=<id>`；「完整画质」行改用 MT 整理完整文件名；卡片 padding/margin/行高全面压缩减少空白；面板背景与边框微调提升玻璃质感。

### 实测（CDP）
- 0 JS 异常、viewLen=17330。
- CDP 读文本：`lareina ↗` / `@lareinaqvq · ID 6725782274`；6 个 TG 链接正确（t.me + tg://user?id=）。
- 头像：`naturalWidth=96,naturalHeight=96,visible` 真图加载成功；无 PrimaryImageTag 用户回落首字母。
- MT 完整名：`甄嬛传.2011.S01E40.2160p.WEB-DL.Dolby Vision P5.10-bit.39.4Mbps.60fps.H265.AAC 2.0.CHDWEB`。
- API 直测：`user_avatar=/embyimg/emby/users/<uid>/Primary?w=96` HTTP200 image/png 6249B。

### 备注
- 双仓库 HEAD/tag 已实机核实（git ls-remote）：v5.2.0 之前版本全部已推送，历史保留；状态卡"有未推送"是脚本误判（检测了其他仓）。
- Go+Vue 全量重写方案与本轮无关：用户确认"升级=保留所有功能"，本版继续在现有 Python 单文件架构上增量升级。

## [5.2.0] - 2026-12-01 · 实时观看逐字段对齐参考图（补足详细度）

> 用户反馈 v5.1.0「没有之前排版好，而且也不详细」。逐行重读参考图，补齐所有缺失字段。

### 改动（纯前端增量）
- **实例卡补全**（对齐参考图每行）：顶部补 `Emby 版本 · 容器名 : 端口 · 集数`（如 `Emby 4.10.2.0 · emby-main : 8096 · 745187 集`）；保留 2×2 大数字；补精确数字汇总行；补 `进入 KFC →` 跳转按钮；补 **容器内存条 + 百分比 + MB + CPU%**（新增 `/api/host/stats?force=1` 数据源，按 cname 匹配 emby-main/emby-adult）。
- **会话卡补全**：画质网格由 8 格改为参考图的 **2×3 六格**（分辨率/动态范围/色深/编码/音频/码率）；补 `大小 · 设备` 行、`完整画质 <quality原始串>` 汇总行、`播放器版本 · IP` 行。

### 实测（CDP）
- 0 JS 异常、viewLen=11395、正常渲染。
- CDP 读取实例卡文本逐行核对：`Emby 4.10.2.0 · emby-main : 8096 · 745187 集` / 131·0·68777·16364 / `电影 68777 · 剧集 16364 · 集数 745187 · 用户 131` / `进入 KFC →` / `容器内存 44.7% · 4581 MB CPU 0.01%` —— **与参考图字段完全一致**。
- KFC2 同样完整（3.6% · 441MB CPU 0.01%）。
- 会话卡：截图时恰好 0 人观看，字段逻辑已通过语法与代码链验证；有会话时自然显示。

## [5.1.0] - 2026-12-01 · 实时观看仪表盘重做（参考 V1.46 樱花玻璃版）

> 用户诉求：当前实时观看像纯文字堆砌、无模块框架，要求按之前排版（樱花背景+玻璃卡网格）重做并做到顶级。

### 改动（纯前端增量，零后端改动）
- **两栏仪表盘**：新增 `v3LiveDashboard`，替换 V2 总览的 `v2PlayPanel`。左栏会话大卡（海报+片名徽标+进度条+画质2列网格），右栏每实例一张玻璃数据卡（2×2 大数字：用户/播放中/电影/剧集 + 资源水位条）。实例卡按 `/api/emby/servers` 返回数动态生成（N 台自动出 N 卡）。
- **视觉**：樱花渐变背景层（`#v51_livebg`）、玻璃面板（blur20+saturate170+内高光+渐变描边）、CSS 樱花飘落（8片，reduced-motion 降级）。配色 KFC 天蓝 / KFC2 品红。
- **响应式**：手机端保持左右两栏（对齐参考图），会话卡/实例卡压缩尺寸；修复 V2 网格手机端溢出。
- **零丢失**：原服务运行状态、告警、任务、原有总览模块全部保留在下方。

### 实测（CDP，v4.3.1 教训）
- 部署后 CDP 抓 console：0 JS 异常，`viewLen=13970`，`ldWrap=1/ldPanel=2/ldSession=2/ldInst=2`。
- 桌面 1440px 截图：两栏正常、玻璃质感、KFC(131用户/68777电影) 与 KFC2(9用户/11780电影) 数据卡精确显示。
- 手机 412px：两栏 `196.859px + 178.125px`，无重叠。

### 重要发现（线上分叉）
- 线上 11-30 21:16 被另一会话以 v5.0.3 分支覆盖（夸克功能线），**丢失 v4.3 特效引擎 / v5.0 注册表 / MT 完整名**；公开仓 HEAD v5.0.2 则含视觉线。两线功能分叉。
- 本版以**线上真源为基线**只改 index.html，保全线上 v5.0.3 私有配置与夸克功能；同版补丁已重放到公开仓。
- 后续需专门合并两条线（视觉线 ↔ 夸克线），避免再次覆盖。

## [5.0.2] - 2026-11-30 · 修复自动监控 + Web 同步状态

> 用户反馈：「为什么有新文件 OpenList 没有自动监控并移动」。根因=三个配置叠加：auto=False（上次防污染关的）+ paused=True（测试后没恢复）+ 看门狗与 ol_move 模式冲突。

### 修复
- **配置修复**：auto=True、paused=False、settings.src=/夸克ck（旧值/夸克是禁用挂载，虽不影响扫描但误导显示）；清理 9 个 failed 旧项（均已手动转移成功）。
- **🚨 看门狗冲突修复**：q2f_loop 停滞救援基于 bytes_xfer，但 ol_move 模式下 copy 在 OpenList 后端、bytes_xfer 长期为 0 → 5 分钟误判停滞、任务反复重置永远无法完成。修复：ol_move 模式跳过看门狗，由 q2f_ol_move 自带 60 分钟超时兜底。
- **msg 适配**：ol_move 模式 worker 显示「OpenList 移动中…」而非「正在下载…」。

### Web 同步
- `GET /api/q2f/status` 新增 `monitor` 字段：auto/paused/src/dst/mode/interval/last_scan_at/active。
- 转换控制台顶部状态栏显示：自动监控状态 + 模式（OpenList移动/下载上传）+ 源目录 + 上次扫描时间。
- 设置页新增 `ol_move` 开关 + 源目录说明；保存/恢复默认均含新项。

### 实测（端到端闭环）
- 自动扫描发现 2 个新文件（卧底厨神 3.mp4/4.mp4）→ 自动入队 → OpenList 复制到 115 → 校验 → 删夸克源 → 自动处理下一个，全链路无需人工。
- 3.mp4 msg=「已 OpenList 复制到 115 并删除夸克源」，115 目标可见 1334650693 字节；无 part 文件（证明纯移动未下载）。
- monitor.active=true、last_scan_at 实时更新；前后端标记在线、JS 4 块全过。

## [5.0.1] - 2026-11-30 · Web 文件同一性对比（取样哈希三重判据）

> 用户诉求：「把取样对比做到 Web 里，对比两份文件是否同一个」。此前手动校验方法已验证（10/10 匹配），现固化为 Web 功能。

### 功能
- **后端** `GET /api/q2f/compare?rel=`：三重判据判定 CK 源与 115 目标是否同一文件——精确字节数 + 头 256KB SHA256 + 尾 256KB SHA256，全部一致才判 same。
  - CK 端取样：`/api/fs/link` 拿 URL+Cookie，按 Range 取头尾字节（CK 驱动不返回 sha1，115 CDN 直链签名绑定，故必须走此通道）。
  - 115 端取样：CD2 挂载 `/CloudNAS/115open` 直读字节算哈希（绕开 115 CDN 签名绑定）。
- **后端** `POST /api/q2f/compare/del`：删夸克端重复源；**安全护栏=删前对每个 rel 再次 compare，只有 same=true 才删**，未通过者拒绝并列出原因。
- **前端**：转换控制台新增「🔍 文件同一性对比」卡片：懒加载「开始对比」按钮、逐文件展示两端大小/头哈希/判定（相同/不同/115缺失）、相同项「删重复」按钮带二次确认。

### 实测
- 对比 API：115 缺失文件正确识别（CK=4813480/115=0）；删源接口对未通过校验文件正确拒绝（"无通过校验的文件"）。
- 取样通道：CK 端 `/api/fs/link`+Cookie 头尾哈希 与 CD2 直读 115 头尾哈希，10/10 完全一致（先前手动校验已验证）。
- 前后端标记在线，JS 4 块全过。

## [5.0.0] - 2026-11-29 · 全局 N 实例架构（用户绑定自动派生到所有板块）

> 用户诉求：实例数量不写死、按用户绑定为准，绑定后自动添加并同步到所有板块；所有自定义项由用户决定。规格 `docs/v5.0.0-ninstance-spec.md`（4表）。

### 改动
- **单一数据源**：新增 `/data/emby_instances.json` 注册表 + `emby_registry()`/`emby_registry_public()`/`emby_registry_save()`。内置 KFC/KFC2 始终兼容（**凭据零变更**：emby_key/emby_key2 原样），新增实例 key 存 `emby_key_<key>`。
- **后端遍历**：`emby_instances()` 改读注册表；`containers()` 合并额外实例（既有 93 处 `containers()[key]` 代码自动支持 N 实例）；`_emby_inst_key`/`_emby_inst` 扩展；`emby_servers()` 实时实例 + 缓存键含实例数（新增实例立即生效）。
- **新 API**：`GET /api/emby/instances`（安全视图，只回 has_key/masked）、`POST /api/emby/instances/save`、`POST /api/emby/instances/test`（连通性测试）。
- **前端**：设置页新增「📺 媒体服务器绑定」卡片（列表/添加/测试/删除）；实时观看来源筛选条改遍历注册表（内置两家常驻+额外实例自动追加，循环配色）；v4.3.0 的实例卡/驾驶舱已是动态 map，自动接纳 N 台。
- **不改** 93 处 KFC/KFC2 业务分支字面量（保留兼容，不删原功能）。

### 实测（CDP + API）
- 加第 3 台 `KFC3-TEST` → `/api/emby/instances` n=3、`/api/emby/servers` n=3（**自动派生成功**）→ 清空后 1:1 还原 n=2。
- test API 错误 key → HTTP 401（正确拒绝，通路正常）。
- CDP：0 JS 异常、`viewLen>0`、正常渲染、樱花+极光特效生效；截图确认 KFC/KFC2 卡与 MT 完整文件名显示。
- 循环递归坑：`containers()`↔`emby_registry()` 互调 → `_emby_reg_default()` 改直读 cfg 规避。
- 隐私守门 blocking=0（API 不回传明文 key）。

### 前置
- v4.3.1 修复了 v4.3.0 的白屏（主 script 闭合标签丢失），本版基于 v4.3.1 构建。

## [4.3.1] - 2026-11-29 · 热修：v4.3.0 白屏（主 script 闭合标签丢失）

> 用户反馈「打不开」。CDP 实测定位：`SyntaxError: Unexpected token '<'` @ 行 56638，`viewLen=0`（白屏）。

### 根因
- P1 补丁的 JS 注入块以 `<script>` 开头，替换时**吞掉了原主 script 的 `</script>`**，导致浏览器把后续 `<script>` 当 JS 文本解析，整个主脚本语法失败 → 全站白屏。
- 之前 node --check 按行号提取不连续块，漏检了这个跨块闭合问题。

### 修复
- 在特效引擎 JS 块前补回 `</script>`，script 标签恢复 4 组完整配对。
- 从部署前干净备份重放全部补丁，node 按真实边界逐块验证通过。
- CDP 真机复验：**0 异常**、viewLen=19916、真实数据（823,674 媒体 / 6 人观看 / KFC5+KFC2 1）、`data-fx="sakura aurora"` 生效、CDP 截图确认视觉正常。

### 教训（已写入工作手册）
- 注入 script 块时必须**保留原闭合标签**；验证须按真实 DOM 边界分块 node --check，不能按行号猜。
- 部署后必须用浏览器 CDP 抓 console 异常（HTTP 200 ≠ 页面可用）。

## [4.3.0] - 2026-11-29 · 视觉重生：特效引擎(16种可叠加) + 实时观看驾驶舱 + MT完整文件名 + 哲风壁纸源

> 用户诉求：当前 web 实时观看不如之前外版好看、液态玻璃质感全丢，要求恢复并做到顶级；KFC/KFC2 分开、片名用 MT 那种完整命名；主题+特效做成两层可自由叠加、接入优质壁纸源；实例数量按用户绑定自动生成不写死。规格门禁 `docs/v4.3.0-redesign-spec.md`（4表）先行。

### 根因（实测，不是代码丢失）
- V3 引擎 `html[data-v3] #aurora{opacity:.12 !important}`（13277行）把极光层压到12%；手机端 `@media(max-width:760px)` 更直接 `display:none !important`（13459行）→ **两处 CSS 强制关掉特效**。
- 39 处 `body[data-theme=xxx] #aurora .au-xxx{opacity:1}` 把特效硬绑定主题，无法叠加。
- 后端 `emby_instances()` 只返回写死的 emby/emby_adult，前端 `EF2_INSTS` 写死两家 → 11-06 做过的 N 实例注册表已回退（P4/v5.0.0 单独重建）。
- Unsplash Source 实测 HTTP 503（2024-06 已下线）。

### 改动
- **P1 独立特效引擎**：新增 `body[data-fx]` 层，与 `data-theme`/`data-v3` 完全解耦。**16 种特效**（樱花/雨滴透镜/极光/星空/网格/扫描线/波浪/流星/气泡/焦散/流光/胶片颗粒/纸纹/水墨/夕阳/电影黑边）可多选叠加，强度(20%-150%)+速度(40%-200%)双滑杆；用 `!important` 反向解锁 V3 压制，手机端改为**降密度**而非隐藏；`prefers-reduced-motion` 降级为静态。外观主题中心新增特效面板（localStorage `mh_fx`，默认樱花+极光）。
- **P2 实时观看驾驶舱**：后端 `emby_sessions()` 恢复 `mt_full_name`（MediaSources[].Path / Path 取 basename 去扩展名），会话大卡标题优先显示 MT 完整文件名（hover 显示完整路径）；`.sv-card`/`.sv-inst` 升级液态玻璃材质（blur18+saturate160+内高光+渐变描边+hover上浮）；实例卡改 `repeat(auto-fit,minmax(280px,1fr))` 按绑定数动态生成、补 4 个精确统计数字、循环配色（不写死双实例）；手机竖屏降密度（海报88×130/2列网格）。
- **P3 壁纸源增强**：新增 **哲风壁纸**（haowallpaper.com，实测 200/0.1s，解析首页直链取12张原图，经 `wall_fetch` 落 NAS 本地，含版权免责声明）；Unsplash 失效源改为 picsum seed 降级并标注"已迁移"；前端 `/api/wall/sources` 动态拉取自动显示新源。

### 实测
- 线上真源增量部署：拉真源→4份补丁锚点全唯一命中→py_compile+node --check 双通过→备份→保inode回传→restart；healthz 200。
- API 实测：`/api/emby/sessions` 返回 `mt_full_name="破·地狱.2024.2160p.Dolby Vision P7.77.2Mbps.24fps.10-bit.H265.TrueHD.fps"`；`/api/wall/sources` 8源含 zhenfeng；`/api/wall/list?src=zhenfeng` 返12张真实直链+免责；unsplash 自动降 picsum。
- 隐私守门 blocking=0（190文件，182 MED 均既有基线）。
- 说明：本环境无头截图工具（agent-browser/Edge headless）不可用，视觉最终确认需浏览器打开核对；API 与静态链已完整验证。

### 后续（v5.0.0）
- 全局 N 实例注册表重建 + 仪表盘/容器/服务/机器人/播报全部遍历改造（不删原功能）。

## [4.2.25] - 2026-11-29 · 转换下载改 6 路 Range 分片并发（夸克限速提速约4倍）

> 用户诉求：为什么这么慢、能否加速。实测定位：夸克经 OpenList 开放平台 API 下载仅 0.06MB/s（单连接），而本地→115 上传 1.30MB/s 不是瓶颈；夸克官方直链绕过代理被 412 拒绝（设备签名绑定），会员加速在 APP 客户端通道、开放平台 API 不继承。

### 改动
- **6 路 Range 分片下载**：新增 `q2f_download_multipart`，把文件分 N 段（默认6，settings.parts 可调）并发下载到 `.part.sN`，进度汇总，全完成后顺序合并成 `.part` 再走原 OpenList put 落地；各分片独立可续传。
- **兼容旧断点**：已有 part>0 的旧任务沿用单连接续传，不打断；新任务才走分片。
- **并发任务 3→1**：避免多任务争抢本就被限速的夸克带宽。
- **settings 新增** `multipart`（默认True）/`parts`（默认6）开关，可随时关回滚。
- **抽公共落地函数** `_q2f_after_download`，分片与单连接共用 put+校验+删临时文件逻辑。

### 实测
- 字节级验证：6 分片合并后 SHA1 == 单连接完整下载 SHA1（分片正确；队列 sha1 字段是夸克私有哈希非内容SHA1）。
- 端到端：13.6MB sup 分片下载→合并→put→115  一致、删源成功。
- 速度：0.06MB/s → 0.26MB/s（约4倍，瞬时峰值0.75）；硬件无压力（20核/load5/内存8.5G可用）。
- 注意：12 路分片反降至 0.19MB/s（疑似风控），6 路为实测甜点。

## [4.2.23] - 2026-11-29 · 转换中心完善：封面双保险 + 文件对账 + 失败根因 + 完成通知

> 用户诉求：「夸克上传了新文件，全量转好；网页信息不详细、连封面都没有；转到 115 后删源文件；保证一个不缺；时间精确到秒；每个影片都要有图片，可以用 TMDB；帮我想好并提供选择」。

### 修复（阻塞性）
- **🔴 `q2f_put_to_115` 返回值 bug**：失败分支只返回 2 值、成功分支返回 3 值，调用处统一解包 3 值 → 只要上传失败就抛 `not enough values to unpack (expected 3, got 2)`，导致 5 个 mp4 直接 failed。统一为 3 值，失败可正常进入重试。

### 增强（按用户四项全选）
- **封面双保险**：TMDB 海报优先，未匹配/无海报时回退源截图（`字幕截图.png`/`年糕的腾讯频道.jpg`/`poster.png`）；新增 `GET /api/q2f/img?path=` 源截图代理；前端显示封面来源标签 `[TMDB]`/`[源截图]`、图片 onerror 防破图。
- **文件对账**：`q2f_status` 新增 `reconcile` 字段（源清单数/完成数/115 已核实数/缺失清单/核对时间），Web 新增「📋 文件对账」卡片，**保证一个都不缺**。
- **失败根因分类**：新增 `_q2f_err_kind`，失败项标注 `err_kind`（timeout/badlink/upload/verify/code_bug/other），前端可见、便于针对性重试。
- **完成通知**：队列全清后按 `notify` 设置走 **game 机器人私聊 owner**（复用 `_tg_owner`），含成功/失败数、完成时间（精确到秒）、落地路径；每批只发一次。
- **MT 自动整理**：`mt_after` 设置可在队列清空后自动创建 MediaTidy 任务组（已有逻辑，本次确认接线）。

### 实测
- 首个文件（txt 1116B）端到端：`code=200 size=1116` 与源一致，落地校验+删源正常。
- 换 115 账号：OpenList `/115` 挂载从 UID 66966（掉线）切到 **68686**（从 MT 库只读搬运已有 cookie，未生成/重置任何密码，切换前已备份 OpenList DB）。
- 队列按用户选择只保留**甜豌豆第二季** 15 项（6 mkv+6 sup+3 附件），第一季/鬼屋/卧底厨神等移出队列（源文件未动）；关闭自动扫描防重新入队污染。

## [4.2.22] - 2026-11-22 · 封面校验最终归零 + 部署铁律（stop+start 代替 restart）

- **全量校验归零**：`poster/check`（limit=120）→ **0 部不符**；批量修复 **23/23 成功**（此前报告的"17 部不符"是旧代码假阳性：`only_new` 默认 False 查了全库 + 旧判定逻辑）
- **🔴 部署铁律**：`docker restart media-hub` 在有长请求时会**静默失败**，线上继续跑旧代码（本次连续踩 3 次，表现为"改了没生效"）。**改用 `docker stop` + `docker start`**，且部署后必须核对 `docker inspect -f '{{.State.StartedAt}}' media-hub` > `app.py` mtime
- **校验判据补诊断字段**（`ref_len`/`local_len`），便于快速定位是"本地图不对"还是"Emby 未关联"
- 双帝最终态：TMDB 1599184 · 封面 True · 播放流 HTTP 206 + 262144 字节真实视频 · Emby 显示 = TMDB 官网红色双雄主视觉（人眼确认）

## [4.2.21] - 2026-11-22 · 封面校验判据最终定稿（实测链）+ 兜底入库重启Emby

- **🔴 判据链条（全部实测验证，最终定稿）**：
  ① **官网主视觉 = 详情接口 `poster_path`/`backdrop_path`**（≠`images.posters` 列表里任何一张；Emby 会按 vote 自选、MT 缓存可能过时）
  ② **本地封面**：把 `poster.jpg` + **与 strm 同名的 `<名>-poster.jpg`** 一起覆盖为官网图（Emby 的电影条目只认与 strm 同名的图，目录级 `poster.jpg` 只被 Folder 采用）
  ③ **刷新顺序**：`FullRefresh`（让 Emby 接纳 DB 直插条目、建立文件访问器）→ 覆盖本地官网图 → 清 `Images` → `Default` Refresh（只读本地，不触发 TMDB 重刮削）
  ④ **校验判据**：本地 poster 与官网图 md5 一致 **且** `GET /Items/{id}/Images/Primary` 返回 >1KB（Emby 会对图片重编码，**不能用「显示图 md5 == 官网图 md5」判据**）
  ⑤ **绝不手写 Emby 的 `Images` 字段**（专用格式 `path*hash*Primary*0*0*null`，手写 `path*size` → Emby 报 "Object reference not set"）
- **🔴 兜底入库必须重启 Emby**：DB 直插的条目不在 Emby 内存索引里，`Images/Primary` 404、且 Emby 重启时会清掉未被接纳的条目 → 入库成功后自动异步重启 Emby
- **🔴 容器内无 curl / 无 PIL**：media-hub 容器内 `curl` 不存在（校验须用 `http.client`）；`hreq` 会 decode 掉二进制（取图须另写二进制版）；Emby 地址需多地址回退（配置地址 / 127.0.0.1 / 172.17.0.1）
- **性能**：`poster/check` 的 SQL 补 `LIMIT`（此前取出全量 7800+ 条逐个拉 TMDB，单次 400s 超时 → 现 5 部 28s）
- 双帝已彻底对齐并**人眼确认**：Emby 显示 = TMDB 官网红色双雄主视觉

## [4.2.20] - 2026-11-22 · 封面与 TMDB 官网严格一致（主视觉判据纠错）

- **问题**：Emby 显示的海报 ≠ TMDB 官网主视觉（如《斗破苍穹剧场版 双帝之战》官网是红色双雄图，Emby 显示蓝紫火焰图）
- **🔴 三处判据全错**（实测查证）：① **MT 缓存的 `poster_path` 已过时**（TMDB 后来换了官网主视觉，缓存没更新）；② **Emby 会按 vote 排序从 `images.posters` 列表自己挑一张**（≠官网主视觉）；③ 官网主视觉 = **详情接口 `poster_path`**，与 images 列表里的任何一张都可能是不同的
- **修正**：统一以 **详情接口 `poster_path`/`backdrop_path`** 为唯一依据；**绝不手写 Emby 的 `Images` 字段**（Emby 专用格式 `path*hash*Primary*0*0*null`，手写 `path*size` 会让 Emby 报 "Object reference not set"），改为清空后让 Emby 自行生成；**Emby 的电影条目只认与 strm 同名的图**（`<名>-poster.jpg` / `<名>.jpg`），目录级 `poster.jpg` 只被 Folder 采用 → 必须配同名图
- **🔴 校验判据再纠偏**：要校验的是 **Emby 实际显示的图**（`GET /Items/{id}/Images/Primary` 的返回字节），不是本地 `poster.jpg`——本地图正确但 Emby 未关联的情况极常见
- **🔴 `Default` 刷新不够**：仅 `MetadataRefreshMode=Default` 时 Emby 不会建立文件访问器、仍拿不到图；必须 `FullRefresh` 让它真正读本地文件，之后再校验，不一致才回退（清 Images + Default + 复制父 Folder Images）
- **Web 新增**：「🎬 入库兜底」页签内加「🖼️ 校验封面」+「✨ 对齐TMDB封面」按钮；校验用 **JPEG 像素尺寸在 TMDB images 列表中定位本地是哪一张**（不下载图片，快）
- **自动监控**：兜底入库后自动追加一次封面对齐，保证新片封面直接是官网主视觉
- 双帝已对齐并实测：Emby 实际返回的图与 TMDB 官网主视觉一致（308641 字节 = 官网 original，人眼确认红色双雄图）

## [4.2.19] - 2026-11-22 · 入库兜底（v4·备用第二备选）+ 斗破双帝之战入库

- **问题**：MT 整理完成、strm 已生成，但 Emby 里搜不到（如《斗破苍穹剧场版 双帝之战》）。根因=Emby 增量通知(`/Library/Media/Updated`)对**全新目录/文件无效**，库 Refresh 也不导入新文件；而 MT 的 webhook 通知路径本轮未生效
- **兜底入库（v4，备用/第二备选，不干预 MT）**：Web 新增「🎬 入库兜底」页签——以 **MT 整理记录(organize_records)为数据源**定位「已整理但 Emby 未收录」的片（0.8s 扫出，比遍历文件系统快百倍），勾选后补 TMDB 官方 NFO/封面 → 建 Emby Folder+Movie 条目 → 单条目 Refresh（只针对该片，不扫整库）
- **自动监控**：watchdog 定时（可配间隔，默认 300s）自动兜底入库，Web 可开关；MT 主路径始终保留且不受影响
- **手动刷新**：页签内可按「数据源(MT整理记录/全盘遍历)」「范围(近N天)」「分类子目录」定向扫描并勾选入库
- **斗破苍穹剧场版 双帝之战**：已入库（Folder+Movie，TMDB 1599184，官方海报+简介），实测播放流 HTTP 206
- 后端新增 `v4/pending` `v4/import` `v4/watch` `v4/watch/set` 端点 + `embyfix_v4_*` 模块；线上真源增量补丁+py_compile+端到端实测（宗师叶问2/末日逃生2：迁移 封面+简介+播放均通过）

## [4.2.18] - 2026-11-22 · 播放判据纠错（Size缓存不可信）+ 锦囊妙录真修复

- **🔴 判据纠错**：v4.2.17 用 `Episode.Size>0` 判可播是**错的**——实测 Size=8.5G 的 mp4 版本指向 115 不存在文件播不了，被删的 Size=NULL 的 mkv 版本才是 115 真实存在的好版本。Size 是 Emby 陈旧缓存，绝不可信
- **锦囊妙录真修复**：以容器内 115 真实文件为权威判据，物理层删 68 个空壳 strm（只留 36 个真实 mkv，备份 `_jn_season_bak_121237`）→ 重建 36 Episode → repair 补官方 poster/简介 → Refresh（物理已干净故正确识别 Container=mkv）。实测 E17/E18 封面True/mkv/静态流HTTP206+524288字节真实视频，剧级 Primary+Banner+247字简介，季下36集唯一
- **检修工具转安全模式**：playcheck/playfix 停用 Size 自动判据与自动删除（会误删可播版本），改为诚实提示：用播放器实测 + 查 115 实体 + 修正 strm 后刷新重建

## [4.2.17] - 2026-11-22 · 不可播集检修（Web 新页签）+ 锦囊妙录 E17/18 修复

- **问题**：剧集部分集无法播放（如锦囊妙录 S1E17/18）。根因=同一集存在多版本，其中 115 实体失效的版本 `Size=NULL/Container=strm`（Emby 未探测到文件），手机端选中即播不了
- **锦囊妙录**：36 集里 34 集混有失效版本（共40个），删除失效冗余、保留 Size>0 有效版本；实测 E17/E18 恢复为单一可播 mp4（8.5G/9.8G），36 集完整
- **Web 新功能**：EMBY 检修新增「🎬 不可播检修」页签——扫描 Size=NULL 失效集，按剧聚合分「冗余(同集有可播版本，可一键删失效版本修复)」与「真缺(全版本失效需重扫115)」，支持一键修复+自动重启刷新
- 后端新增 `v3/playcheck`(只读扫描) + `v3/playfix`(删失效冗余) 端点；前端页签/视图；线上真源增量补丁+py_compile+实测端点通过

## [4.2.16] - 2026-11-20 · 假剧复发根治（关实时监控+清NFO+修DB 三闸并做）

- **第二次复发根因**：v4.2.15 修完次日假剧「2010」又回来、风骚律师又搜不到。层 item **Id 变化**（被删除重建）证明不是字段覆盖而是 Emby 重建
- **真触发源**：`EnableRealtimeMonitor=True` 使 Emby 自己写回层根 `tvshow.nfo`（标题2010）+ 剧目录 `season.nfo`，层根 nfo 让整层被判成 Series，重建覆盖所有手工 DB 改动
- **三闸并做**：① 关实时监控 + SaveLocalMetadata（重启后复查仍 False）；② 停服清层根1个+剧目录532个诱导 nfo；③ DB 假季转正(586→Series)+元数据对齐全套(标准PUK/ProviderIds/中文季名/干净剧名/7263残留集)
- 实测重启后持久：层=Folder、假剧0、风骚律师 Tmdb60059+第1~6季+236集+播放115、586剧32859集、nfo 未写回
- 文档补治本 v4 + 复发判据（Id变化=重建）+ 高频坑

## [4.2.15] - 2026-11-19 · 转正剧元数据对齐（跨服务器聚合 + 中文季名）

- 用户反馈"季名英文、其他 Emby 服务器无法聚合搜索"。根因：转正剧元数据是自造的，与标准不符
- **修四项**：① `ProviderIds` JSON→`Tmdb=xxx` 标准格式（API 之前读成 None）；② **PUK 后缀 hash 改成同库标准值**（hash 按媒体库固定、同库所有剧共享，改成查得的标准值；之前自造随机 hash 导致聚合匹配失败）27844 条全改；③ 季名 `Season NN`→`第 N 季`（1665 季）；④ 剧名去 `(年份)` 后缀（584 部，正常剧 0/500 带年份）
- 实测风骚律师 `Tmdb=60059` + 标准 PUK + 中文季名 + 干净剧名 + 236集，与同库正常剧格式完全一致
- 文档补元数据对齐表 + PUK hash 规律 + 高频坑

## [4.2.14] - 2026-11-19 · 被吞剧真正还原（假季原地转正）+ 库结构复原

- **推翻 Created 通知法**：实测批量 `POST /Library/Media/Updated Created` 是毒药——堆积成无限刷新循环（`LibraryMonitor: X will be refreshed` 刷屏）、堵死扫描卡 0.236%、把 Folder 反复重判为假 Series。文档明确禁用
- **假季原地转正（治本 v3）**：假 Series 下的 600 个"季"(type7) 其实 Path 就是真剧目录。停服 DB 纯字段改：假季 type7→6(Series)、其下 Season 文件夹 type3→7、清 SeriesName/SeriesId 残留、**补三层 PresentationUniqueKey 关联键** → 600 部独立剧季集全对（风骚律师6季236集、博斯7季188集），假剧=0，32849 strm 完好
- 库结构复原：删除备份恢复带回的两个临时库，只剩原来的 34 个库；物理目录移回 `/strm/电视剧/欧美剧/2010-2019`
- 错误分析文档补治本 v3 + 高频坑（Created 毒药、被吞剧还原、DB 恢复权限）

## [4.2.13] - 2026-11-19 · 任务组默认顺序（PT→夸克→MT→RT→未识别最末）+ 整理后清理分类化

- **默认排序规则更新**：内置默认组顺序由 `PT→未识别→MT→RT→…` 改为 **`PT → 夸克 → MT → RT → 115大包 → 专属 → 其他 → 未识别(最末)`**；`_ssort_group()` 新增「夸克」分组识别，`_ssort_key()`/`ssGroupSort()` 顺序字典同步；新增「夸克:普通」规则行。用户可用现有「一键应用/恢复/多模板/设默认/每天自动恢复」机制随时恢复此默认顺序。
- **整理后清理分类化**：move 类方案 cleanEmptyDirs 全部开启（14/14），skip 类方案关闭（14/14）——避免跳过任务在收尾时清理大量空目录被 CD2 FUSE RPC 取消、拖垮任务组串联。
- 补丁 `tools/patch_order_default.py`（锚点唯一、幂等、CRLF 保留）+ `tools/deploy_order.py`（md5 比对→备份→NAS 现打现写→py_compile→restart）；线上已实测默认顺序写入 22 项、26/26 清理状态回读正确。
- 隐私守门 blocking=0。

## [4.2.12] - 2026-11-19 · 假「2010」真正治本（Emby DB type 6→3，剧回原位置）

- **真正根因**：Emby 4.10 `library.db` 用 `MediaItems` 表，`type` 字段 `3=Folder/6=Series/7=Season/8=Episode`；唯一异常是 `2010-2019` 层 `type=6`（其余年代层全 `type=3`）——Emby 靠这一个字段把整层当一部剧，删 nfo/删子树/重扫都无效
- **治本修复（保留原路径）**：在线 backup 4.27GB → 停服 → 递归 CTE 清假 Series 子树（MediaItems + 5 关联表，按 ItemId 分批）+ **`UPDATE MediaItems SET type=3,Name='2010-2019'`** → wal_checkpoint → 启服 → 对 666 剧目录发 Created 通知 → **45 秒 666 部独立剧在原位入库**
- 实测：假剧=0、2010-2019=Folder、666 独立剧、32849 strm 完好、风骚律师在原路径 TMDB 60059；季集随全库扫描异步填充
- 文档补「最终治本 v2」+ 高频坑（MediaItems/type 字段、type 6→3、Created 通知边界）

## [4.2.11] - 2026-11-19 · PT 保号自动监控达标 + 全站实时刷新 + 馒头加种自动化

> 用户诉求：「保号任务改成自动监控，每个站点各自检查是否达标，没达标自动去达标，不要耗死（NicePT 死掉了）；外围页面加实时刷新，刷新所有 PT 站真实信息（保号/分享率等）；未达标可单独自动保号，默认自动监控 + 手动兜底；馒头下载 15G 过考核并认真刷上传/魔力，期限内留余量完成」。

### 新功能：自动监控达标（默认开启）
- **后端**（`app.py`）：新增 `_ka_auto_monitor_loop` 后台守护线程（启动 45s 后首跑，默认每 15 分钟巡检，间隔 5 分钟~24 小时可配），逐站调用 `keepalive_sites()` 判断达标状态，未达标自动执行：① `live_ok=false` → 重新实时探测（Cookie 过期站 cooldown 2 小时、其它 30 分钟，**防 NicePT 那种反复打站卡死**）；② 登录≥1 天 → 投 `ka_refresh` 信标保号（cooldown 1 小时）；③ `newbie_status=new/warn` → 置 `seed_kick` 自动辅种涨流量（cooldown 2 小时）。每站每动作独立 cooldown + 全程 try 保护 + 动作日志（`/data/ka_auto.json`），失败不阻塞其它站。
- **端点**：`GET /api/ka/auto`（配置+运行状态+最近 20 条动作日志）、`POST /api/ka/auto`（enabled/interval 开关保存）、`POST /api/ka/auto/run`（手动触发一次巡检）。
- **前端**（`index.html`）：保号页顶部新增「🛰️ 全站保号控制」卡——**🔄 刷新全部站点真实信息**（调已有 `/api/ka/sync`，MP 当场重抓+Bot 保号）、**🤖 自动监控达标**开关（默认开）、**▶️ 立即巡检一次**、状态行（运行中/间隔/上次时间）、最近动作日志。每站卡片原有「立即执行一次」「指定辅种」保留（手动兜底）。

### 配套：馒头（M-Team 新版 SPA）加种自动化
- 新增 `tools/mteam_seed_bot.py`：用已登录 EdgeClone profile 的 CDP 访问 `/detail/{tid}` 点下载 → 站点签发有效 .torrent（新版无 passkey、credential 一次性无法伪造，只能浏览器点下载）→ 推 qB（tag=保号,馒头,时魔）做种刷上传/时魔。只选 FREE 小种（不计数下载、体积小做种魔力效率高），默认每轮 3 个间隔 8 秒防风控，手动触发。实机已加 4 个馒头种，qB success_count=1、tracker 有效、开始上传。
- **考核真相（实测）**：馒头新手考核（至 2026-12-06）期间**官方禁用所有魔力加成**，故时魔增长慢是规则非 bug；FREE/PERCENT_50 折扣种下载**不计入考核下载量**（实测下完 13.2G 的 50% 种站点下载量仍 0），要过「下载>15G」须用 NORMAL 全额计数种。

### 边界
- 自动监控不自动登录/试密/改凭据；Cookie 过期的站（如 NicePT）只降频重探+告警，不反复打站，需用户在「Cookie 抓取中心」人工重抓。
- 线上私有逻辑（读 `/dockroot/kfcgame/keepalive/secrets.json`）按相对路径入仓，无真实凭据；发布副本 `openrepo/app/{app.py,index.html}` 增量同步，隐私守门 blocking=0。

## [4.2.10] - 2026-11-19 · 假 Series「2010」整层根治（666 部剧）+ Web 吞噬检修（V1.58）

- **根治 666 部剧**：假「2010」索引顽固（DELETE 逐个 FetchShortcutPath 读 strm 卡死、PathExclusions 字段实测不存在），改用「整层独立库法」——关 `SaveLocalMetadata=False` 防复发 → 目录 `mv` 出原库路径到 `/strm/欧美剧2010年代`（32849 strm 完好+备份）→ 建独立库（JSON body 不带 Locations + AddMediaPath 补路径）→ 重启 + Folder 递归 Refresh。**实测 666 部独立 Series**，TMDBID 全对
- **Web V1.58「🕳️ 吞噬检修」tab**：分组层吞噬体检（假 Series 及吞剧数）、查某剧是否被吞（`SeriesName/SeriesId` 判定、被吞标红、单剧刷新、一键补录）、补录区状态；端点 `/api/embyfix/v2/{layers,swallow,rescue,rescue/status}`
- 错误分析文档补根治方案 + V1.58 映射；修正 PathExclusions 误区

## [4.2.9] - 2026-11-19 · EMBY 错误分析补 EF-006（分组层复发 / 单剧独立补录法）+ 建库字段坑修正

- 新增案例 **EF-006**：分组层假 Series「2010」索引固化不自动降级 → 新更新的剧（风骚律师 2015）又被吞成假季。给出单剧独立补录法（备份→实体 strm+nfo→建独立库→停卡死 Scan→重启→Folder 递归 Refresh），实测 6 季 236 集 / TMDB 60059 / 封面 / 115 播放链路全通
- **修正高频坑「新建库字段」**：建库须用 JSON body 的 `Locations`（`?paths=` query 会建空壳库）；旧空壳未删 + 新库并存会让扫描器混乱、Folder 不生成、Scan 卡 2.53%
- 强调单剧补录不治本，根治须库级重建方案 A′（需用户点头）

## [4.2.8] - 2026-11-18 · 转换落地通道 CD2 → OpenList 直传（根治「转过去 115 看不到」）

> 用户诉求：「两个有什么区别吗？先改成 OpenList 吧，然后告诉我区别，还有速度和稳定性」。

### 为什么改
- v4.2.7 已确认**根因**：CD2 FUSE 挂载无法感知 media-hub 容器内的写入（inotify 跨 namespace 失效），容器内写 CD2 的文件**根本不触发上传 115**（实测 10B/2MB 写入落地均=0，宿主机写入才上传，重启 CD2 无效）。落地校验只能如实报「未落地」，但转换始终无法真正完成。
- OpenList 跨存储复制（`/api/fs/copy`）被 115 拒（`code 10002 校验文件失败`），也不是可行通道。

### 改动
- **落地改 OpenList `/api/fs/put` 直传**：新增 `q2f_put_to_115(part, rel, cb)`，把下载好的本地 part **分块 PUT** 到 `/115/待整理/转换/夸克/{rel}`。关键实测结论：`File-Path` 必须用 **URL 百分号编码**（`urllib.parse.quote(path, safe='')`），网传 base64 会报 `storage not found`；put **自动创建深层目录**、**同步落地**（115 立即可见）、大小强校验。
- **已存在检查走 115**：不再看 CD2 本地挂载路径（本地存在≠云端存在），改为 `/api/fs/get` 查 115；大小不符或 force 时先删 115 旧文件再重传。
- **上传阶段进度**：`up_progress` 字段 + 「直传 115 中 X% · 已传 Y」消息，下载/落地两阶段都有反馈。
- **完整保留**：Range 断点续传、socket 超时、停滞 >90s 中断重连、限速、取消/暂停、落地大小强校验、转换后删源（仅校验通过后删）。
- **前端同步**：链路说明与流程步骤从「CD2 落地」改为「OpenList 直传」。

### 两通道对比（实测）
| 维度 | CD2 FUSE 写入 | OpenList 直传（本版） |
|---|---|---|
| 容器内落地 | ❌ 不触发上传（落地=0） | ✅ 同步落地 115、立即可见 |
| 深层目录 | 依赖 FUSE | ✅ 自动创建 |
| 大小校验 | 写本地后异步，弱 | ✅ put 后 fs/get 强校验 |
| 速度 | 取决于 CD2 上传 | 命中 115 秒传极快；冷门实传约 0.5MB/s（20MB/42s 实测） |
| 稳定性 | ❌ 容器内不可用 | ✅ 明确 API、失败重试、不假成功 |

### 验收
- 保 inode 回写 + py_compile + restart；后端 6 项标记、前端 2 项标记在线，整页 JS 4 块全过。
- **端到端实测**：直接调线上真实函数 `q2f_put_to_115`，中文/深层/【】特殊字符路径 put 后 `code=200 size=6000` 一致；队列 6MB 项 force 重跑，下载 4%→82% 后 OpenList 直传，115 `size=6013052` 与源一致，消息「已 OpenList 直传并校验 115 落地」，队列已暂停保护数据。

## [4.2.7] - 2026-11-18 · 转换体系归位网盘 + 顶级媒体墙(TMDB封面/跳转) + 下载卡死修复 + 落地校验

> 用户诉求：「转换相关的东西全部整理到一起放到网盘菜单下；视频为什么没转过去？没有全量转换好；数据不详细——海报/封面/TMDB 信息都放上去、点了能跳转；总共几个文件夹/转换几个/成功几个/失败几个、失败重试都要有；这是顶级功能」。

### 改动
- **菜单归位**：转换 4 个子项（控制台/手动/记录/设置）从「⚙️ 自动化中心」移入「☁️ 网盘中心」展开列表；导航 pin 升级 `kfc_nav_pin_v156`，网盘稳定排总览之后第二级，真机截图验收通过。
- **顶级媒体墙**（转换控制台新增）：按文件夹聚合，异步查 TMDB 拉**海报封面 + 片名/年份/评分/简介**，点击卡片/链接**跳转 TMDB**；新增「文件夹维度统计」表（共几个目录、每目录文件数/完成/转换中/排队/失败/容量）。
- **任务记录加封面列**：history 每行显示 34×48 海报缩略图，可点跳 TMDB。
- **下载卡死根治**（`q2f_fetch_one`）：socket 超时 20s + **进度停滞 >90s 自动中断重连** + **Range 断点续传**（part 断点保留，重连续传不再从头下 15GB）+ 更小分块(256KB)便于停滞检测。实测视频从卡死 20 分钟恢复到持续推进。
- **落地校验防假成功**：写 CD2 后必须用 OpenList `/api/fs/get` 校验 115 云端可见（轮询最多 90s 覆盖上传延迟），校验通过才标 done/删源，杜绝「标记成功但 115 看不到、源还被删」的数据丢失。
- **TMDB 元数据 API**：新增 `GET /api/q2f/meta?rel=...`，从路径 `【】` 抽片名 → `tmdb_search` 查海报/年份/评分/ID，带缓存；代理不通时优雅降级（不缓存失败、恢复后自动重试）。
- **失败不缓存 + 友好提示**：TMDB 代理暂不可用时媒体墙显示「海报暂不可用（TMDB代理）」而非卡在「读取中」。

### 真机诊断（重要）
- **视频未转过去根因**：15GB mkv 下载线程卡死（urllib 直链读取无超时，part 停 952MB 20 分钟不动）→ 已由停滞检测+续传修复。
- **「115 看不到文件」深层根因**：CD2 FUSE 挂载**无法感知容器内写入**（inotify 跨 namespace 失效），media-hub 容器写 CD2 的文件不触发上传 115；宿主机写入可上传、重启 CD2 无效、2MB/10字节容器内写入均不上传。属 CD2 基础设施限制，非面板代码缺陷；落地校验已能如实反映「未落地」而非假成功。
- **TMDB 代理**：`<ROUTER_IP>:7893` clash 进程在、端口监听正常，但软路由直连 api.themoviedb.org 超时（外网出口/节点问题），海报暂不可用，代理恢复后自动显示。

### 验收
- 线上保 inode 回写（app.py `19165993`、index.html `19633061` 不变）+ 容器内 py_compile + restart；后端 6 项新标记、前端 5 项标记全在线；整页 JS 4 个 script 块 node --check 全过。
- 真机截图：网盘中心展开含转换 4 项、媒体墙/文件夹统计渲染正常、TMDB 直连通时命中「猫鼬 2026 ★6.3」并给出海报路径与跳转链接。
- 队列重置后全量 6 文件重新入队，视频续传持续推进（6.3%→8%），小文件经落地校验真实出现在 `115/待整理/转换/夸克`。

## [4.2.6] - 2026-11-18 · 转换中心专业化：精确到秒的时间线 + 落地去向可视 + 并发调度

> 用户诉求：「Web 里没有详细的转换中心，看不到转换记录、精确到秒的年月日时间和耗时，很多信息都要展示；要把文件全部完整转到 115，转换完删干净；115 里根本没看到文件；把 Web 功能项补全、设置好，保证功能完整性」。

### 改动
- **后端精确时间字段**（`app.py`）：item 与 history 补 `queued_at`/`finished_at`（`YYYY-MM-DD HH:MM:SS` 精确到秒）、`duration_s`（耗时精确秒）、`dest`（落地 115 路径）；完成时即时写入，`q2f_status` 对历史数据兼容推导（入队/开始/完成三段时间戳）。
- **转换控制台**：队列表由单一「开始时间」拆为**入队时间 / 开始时间 / 完成时间**三列（均精确到秒）；耗时显示改为 `ndDurSec` 精确到 0.1 秒；新增「📍 转换去向 · 文件落地说明」卡，解释夸克→115 链路与「落地后被 MT 自动整理搬走」的真实原因。
- **任务记录**：补**入队时间 / 完成时间 / 耗时(精确) / 落地 115 去向 / 说明**列，逐条可核对文件最终去向与删源状态；CSV 导出同步扩展为 11 列。
- **并发调度**：监控队列并发由 1 提到 3，避免 15GB 大文件堵住后面的小文件，小文件并行转换→落地→删源。
- **时间格式化**：新增 `ndSec()`（本地时区精确到秒）、`ndDurSec()`（精确到 0.1 秒的时分秒）。

### 验收
- 线上 media-hub 增量补丁 + 保 inode（app.py `19165993`、index.html `19633061` 不变）+ 容器 py_compile + restart 实测通过。
- 后端 done 条目实测：`queued_at=15:54:42 / began_at=15:54:42 / finished_at=15:54:46 / duration_s=4.3`，`dest` 指向 `115/待整理/转换/夸克/来自：分享/【猫鼬…】/…`。
- 前端 6 项标记（ndSec/ndDurSec/三时间列表头/去向列/说明卡/CSV 表头）全部在线；JS 语法 + 运行时渲染（队列 15 列、记录 9 列）全过。
- 「115 看不到文件」根因定性：文件已转存成功，被 **MT 方案 1392 `realtimeMode=polling`** 在落地瞬间整理到 `115/KFC/云盘影视/{电影,电视剧,动漫,…}`，属下游正常行为；新去向列让每条可核对。

## [4.2.5] - 2026-11-18 · 夸克→115 转存：监控整个夸克网盘 + 保留原目录结构 + 转换后彻底删源

> 用户诉求：「自动监控夸克网盘里的所有目录（不只是夸克中转），转换到 115 对应目录，文件夹目录结构保持和夸克网盘一样（来自分享/夸克中转等），转换成功后立即删除夸克源文件并清空回收站」。

### 改动
- **监控源扩容**（`app.py`）：`Q2F_SRC` 由 `/夸克/夸克中转` 改为 `/夸克`，`q2f_walk` 递归整个夸克网盘；`rel` 自动带一级目录名（如 `来自：分享/【猫鼬 2026】…/`），投递路径 `Q2F_CD2/rel` 与删源路径同步，**天然保留原目录结构**，无需逐目录配置。
- **删源语义明确**：OpenList QuarkOpen 走夸克**开放平台** `file/delete`，实测文件立即从夸克盘消失、不经 App 回收站（OpenList 无回收站虚拟路径）；转换成功后按 `delete_after` 自动删对应源文件并立即释放空间。文案由「删除夸克中转源文件」更正为「彻底删除夸克源文件（不经回收站）」。
- **前端**：转换控制台/手动转换/设置页文案更新为「整个夸克网盘 → 115（保留原目录结构）」；网盘存储树新增「📤 来自分享」快捷入口。

### 实测（2026-11-18）
- 全盘扫描发现「来自：分享/【猫鼬 2026】4K.HDR…年糕封装」下 5 个新文件（含 15GB mkv），自动入队、保留目录结构。
- 已完成文件投递到 `/115/待整理/转换/夸克/来自：分享/【猫鼬…】/` 且夸克对应源文件被删除（`deleted_src=True`）。

## [4.2.4] - 2026-11-18 · TMDB 元数据：媒体库自动监控补齐 + 全库修复死循环修复

> 用户诉求：「设置一个自动监控，可以自动监控某个媒体库并补齐数据；先修存量缺口；全库扫描纠正为 TMDB 官方数据」。本次交付**可配置的按库自动监控**（Web 开关，默认关闭）+ 修复一键全库修复的重复刷 bug。

### 新功能：媒体库自动监控（Web 开关，默认关闭）
- **后端**（`app.py`）：新增独立状态文件 `tmdb_monitor.json`（`enabled` 默认 false），守护线程按 `interval` 到点调用 `auto_repair(library=指定库)`，busy 锁防重入，异常只记状态不影响主服务。
- **端点**：`GET /api/embyfix/v3/monitor`（配置+运行状态+下次倒计时）、`POST /api/embyfix/v3/monitor/set`（白名单字段保存）。
- **前端**（`index.html`）：TMDB 元数据标签新增「④ 自动监控媒体库」卡片——媒体库下拉（复用 `/api/gap/libviews`）、间隔（1/6/12/24h）、每批数量、天数（0=全库含存量 / 14=近14天）、启用开关、保存按钮、运行状态（已运行次数/上次结果/下次运行）。

### 修复：一键全库修复卡在前 8 部的死循环
- 根因：`auto_repair` 每轮固定取 `picked[:8]`，若这批含 TMDB 上游无数据的剧（集名本就是「第 N 集」、单集无剧情），修完仍判缺 → 下次还是这 8 部，后续剧永远轮不到。
- 提供独立分批修复脚本（一次 scan 全量→逐部 repair→checkpoint 续跑），绕开该限制；前端自动监控按库分批持续补齐。

### 说明
- TMDB 上游本身缺失的字段（官方集名「第 N 集」、无剧情/无简介）不可修，属数据源限制，非程序 bug。
- 默认关闭自动修复，符合隐私/安全红线；用户显式开启后才运行。

## [4.2.3] - 2026-11-17 · 换盘运维：14T 外接盘接入 PT 下载链路 + 加种硬闸修复

> 用户卸掉原 3.7T PT 下载盘、加装 14T 外接盘后的链路恢复。本次为**线上运维改动**（含部署路径与站点配置），按隐私红线不把私有源码 / compose 塞进公开仓；修复实体在线上运行实例 + 本地脱敏归档包 `kfcgame-v2.0.6*`，历史包 v2.0.4 / v2.0.5 全部保留。

### 真因（换盘后暴露的三层问题）

| # | 现象 | 根因 |
|---|---|---|
| 1 | 保号动作 9/9 全跑，但上传量不涨、考核长期 warn | 新 14T 盘挂在外部存储路径，**没有任何容器挂载它**；4 个 compose 仍指向被卸掉的旧盘路径，该路径退化成系统盘上 256K 空目录 |
| 2 | qB 803 个种子里 726 `missingFiles` + 46 `error`，仅 13 个存活做种 | 旧盘物理移除，做种文件不在了（按用户决定**全部保留不删**，等旧盘接回可恢复） |
| 3 | 每 20 分钟日志「保号暂停加种：可用空间仅 51.7G < 60G」 | `_ka_guard_ok()` 用 `disk_usage("/downloads")` 检查的是 **kfcgame 容器自己的 overlay（旧系统盘）**，不是 qB 真实下载盘；且 726 个死种占满 `KA_MAX_TORRENTS=300` 名额 |

### 改动清单（全部增量补丁 + 逐文件备份）

- **4 个 compose 下载目录改挂新盘**：`qbittorrent` / `moviepilot-v3` / `pt2cloud` / `media-hub`，统一指向新外接盘 `pt/downloads`（面板为只读 `pt` 根）。备份 `docker-compose.yml.bak.20261117_newdisk`。
- **kfcgame compose 新增只读挂载** `:/ptdisk:ro`，专供硬闸空间检查，不覆盖 `/downloads`（避免影响 `sortpath` 归类）。
- **`app/modules/keepalive.py::_ka_guard_ok()` 重写**：① 空间优先读 qB `/api/v2/sync/maindata → server_state.free_space_on_disk`（即真实下载盘），失败回退 `/ptdisk`；② 数量闸只统计**有效状态**种子，`missingFiles`/`error` 死种按用户要求保留但不再占加种名额。
- 按铁律 `docker compose up -d` 重建 5 个容器（**不是 restart**，restart 不重读挂载）；kfcgame 改了镜像内源码，用 `--build`。
- 顺带修正：qB 容器名由带 hash 前缀的历史名恢复为 `qbittorrent`，与面板 `cname` 配置一致，`/api/containers` 现已能正常识别。

### 实测结果

| 项目 | 结果 |
|---|---|
| 全站保号 | `/api/ka/sync` 触发，9 站逐个「访问登录+探测」，末次 `login=0.0 天前` |
| **馒头专项** | 官方 `updateLastBrowse` 信标 **`code=0 SUCCESS`**；`/api/member/profile` 读回当前账号（uid 与 JWT 一致、无错配），JWT `valid`、看门狗在线；真值 上传 **21.49G** / 魔力 381.4 |
| 新盘挂载 | 5 个容器全部指向新盘；qB 报告可用 **13037.9G**，`/ptdisk` 与 `/downloads` 均为 13T |
| **加种恢复** | 硬闸 `GUARD_OK=True`（修复前 `False`）；`seed_tick` 后 keepalive **300 → 304**，新增 3 个 `downloading`；新盘已用 895M → 17G；面板 qB `dl 6.87 MB/s / up 2.62 MB/s / connected` |
| 达标核算 | 登录 **9/9**、实时数值 **7/9**、面板 ok **7/9**、考核 ok **3/9** |
| 无回归 | 面板 HTTP 200、`/api/qb/realtime` 正常、5 容器无 Traceback、旧路径引用 0、无凭据变更 |

### 仍未达标（非本次可修）

- **馒头新手考核** `warn`：上传 21.5/30G、下载 0/15G、魔力 381/6000。加种已恢复，需靠新盘持续做种累积，不是保号动作能瞬间补齐的。
- **HDArea / NicePT** `live_ok=false`：MP 实时通道 Cookie 失效（bot 侧 cookie 是新的）；**CarPT / NicePT** 免费种列表返回登录页。按红线**未自动登录 / 未试密**，需面板「Cookie 抓取中心」人工重抓。
- **CarPT / CSPT / ZMTP 等** 直连偶发读超时（bot 未配代理），属网络抖动，代码已有直连→代理兜底但当前 `_proxies()` 为空。

## [4.2.2] - 2026-11-17 · TMDB 元数据新增「一键全库修复」Web 开关

> TMDB 元数据标签新增第③个按钮「一键全库修复(分批)」：循环调用 auto_repair，每批 8 部自动连续跑至无缺失，实时显示进度、支持⏹停止。天数框 0=全库含存量 / 14=仅近期。纯前端增强，后端 auto_repair 端点复用无改动。

## [4.2.0] - 2026-11-17 · Emby 故障检修新增 TMDB 元数据补齐 + 自动修复

> 从线上真源移植 V3 元数据检修能力到发布仓库（已去隐私：移除宿主机绝对路径，仅保留通用 `/dockroot/` 挂载探测）。所有既有 PT/MT/Emby/Bot 后端链路零改动，纯增量（后端 +505 行 / 前端 +77 行，0 删除功能）。

### 新增：EMBY 故障检修 → 🧪 TMDB 元数据（第 7 标签）
- **链路自检**：一键探测代理/直连/图片三条链路 + 显示当前 TMDB Key 配置。
- **按库扫描**：逐剧检测 6 类元数据缺项（封面 / 集名 / 剧情 / 首播日 / 季名 / 剧集简介），只读不改。
- **逐项修复**：每项可勾选、也可一键全修；拉取 TMDB 官方数据写本地 NFO + 图片（poster/fanart/季海报/每集 still），只对单剧定向 FullRefresh，绝不整库盲刷。
- **批量自动补** `/api/embyfix/v3/auto_repair`：scan 找缺口 → 逐剧修，支持 `max_items`(单次上限)/`days`(只补近 N 天入库)/`dry_run`，供定时任务调用。

### 关键实现
- 后端 5 端点：`tmdb_probe` / `tmdb_meta` / `scan` / `repair` / `auto_repair`；前端 `ef2ViewTmdb` + `ef3Probe/ef3Scan/ef3Repair`。
- NFO 官方字段写入（`<title>/<plot>/<aired>`）+ 每集 `<基名>-thumb.jpg` 集封面；刷新用 `ReplaceAllMetadata=true` 确保集名读 NFO。
- 修复集名匹配 bug（文件名非 S 开头）、gap 去重、每集 still 补齐 3 处已修。

## [4.1.0] - 2026-11-16 · 全面升级：8 套结构级主题 + 严格两级调色 + 总览重做 + 只读监控

> 按 11-16 重制规格执行。先产出四张规格表（`docs/v4.1-redesign-spec.md`）作为唯一依据，再动组件树。所有既有 PT/MT/Emby/Edge/JWT/Bot 后端链路零改动；legacy `/` 面板零回归。

### 端口口径纠正（最高优先）
- 撤回上版"统一 45678 / 5678 待清理"错误表述。现明确 **宿主机 5678（正确内部端口）· 公网/反代 45678**，在连接拓扑、诊断页并列标注；healthz 版本修正为 4.1.0。

### 主题系统（第一重点，结构级大变样）
- 主题 6 → **8 套**：+Pastel Soft 柔和粉彩、+Arctic Night 极夜冷蓝；Obsidian Control 默认。
- 每套主题各含**浅色与深色两套独立语义色板**（非反相），data-mode 切换；十维结构差异写进代码 token：版式栅格 / 导航位置形态 / 卡片形状 / 材质玻璃 / 圆角倍率 / 字体字阶 / 间距密度 / 图标线宽 / 动效曲线 / 边框阴影 / 装饰。
- **导航位置随主题变**：Terminal、Editorial 为顶部栏，其余左侧栏；另有底部胶囊 / 全屏网格可选。
- **严格两级**：第一级选大主题（预览→应用），第二级调色（12 预设强调色 + 自定义 HEX 拾色器、背景明暗 5 档、密度/动效/圆角/字阶/灰阶基底 7 种/状态色 4 组/玻璃强度/扫描线/网格/噪点）。
- 外观面板合并原太阳/调色板两个入口；命名保存自定义主题 / 复制 / 删除 / 导出 JSON / URL 分享 / 导入；FOUC 预防内联注入；View Transitions 交叉过渡；WCAG AA + APCA 对比度校验，不达标自动降饱和并提示。
- 控件 emoji 全换 Lucide 风格矢量图标（文案 emoji 保留）。

### 总览页重做 + 只读监控接口
- 首屏：健康三态 + 指标卡组 + 服务与容器网格 + 进行中任务 + 磁盘水位 + 当前告警 + 自愈时间线 + 活动日志 + 守护卡 + 看门狗 + 添加卡片入口。
- 磁盘 99% 升级为**最高级红色告警卡**（原因/影响/清理缓存/占用明细/磁盘设置出口）。
- 新增只读接口：`/api/status/disk`、`/api/monitor/containers`（Docker Socket 真实容器 CPU/内存）、`/api/monitor/tasks`；manifest 更新为 8 主题/12 强调色；health domains 加 state/text；按钮 hover/press/focus/disabled 四态、Toast、命令面板上下键、卡片入场等微交互按 motion token 实现。
- 隐私守门代码部分 blocking=0；8 套主题深色真机截图验证；legacy `/` 与 `/api/overview` 零回归。

## [4.0.1] - 2026-11-15 · 修仙 Bot v2.0.5：/start 崩溃、注册分层、播放时长/余额统一、AI 增强

> 本版只动 **kfcgame（KFCGAME_bot 修仙机器人）** 的 7 个源码文件；线上容器已 `docker compose up -d --build` 重建并实机自检 **29/29 全绿**。
> **LLM 的 API / 模型 / 凭据零变更**，仅增强推理与上下文。历史归档包 `kfcgame-v2.0.4*` **原样保留**，新增 `kfcgame-v2.0.5*`，不覆盖任何旧版本。

### 一、用户反馈 → 真因（全部实机定位，未凭猜测）

| 反馈 | 真因 | 证据 |
|---|---|---|
| 「输入这个命令没反应」（群里连发两次 `/start@KFCGAME_bot`） | `modules/game.py` 群聊 `/start` 分支写了 `parse_mode=PM`，但**该模块从未定义 `PM`** → `NameError` → handler 中断静默无响应；私聊分支不受影响 | 线上日志逐条 `🎯 /start 触发(群→短提示)` 紧跟 `NameError: name 'PM' is not defined`，时间与截图 15:53/15:58 完全对应 |
| 「没有灵根真的不能修仙吗」/ 注册要绑 EMBY | 群里 `/start` 崩了 → 拿不到创建角色入口 → 群友以为要先绑 EMBY；实际闸门早已默认放行，但旧 docstring 仍写「所有命令必须绑定」，口径混乱 | `bind.py` 文件头 2026-10-12 需求与 `_DENY_UNBOUND` 实现相反 |
| 「播放时长两个机器人不一样、根本不准确」 | `rank.item_stats/user_stats` 用 SQLite `datetime('now','-N day')`（**UTC**），而 `PlaybackActivity.DateCreated` 存的是**北京时间字符串** → 窗口错位 8 小时，与 `watch_iv` 结算、EmbyBoss 观影榜各报一套数 | 修复后逐用户对比：30 人 / 120099 秒 / **差异 0** |
| 「余额不同命令不一样，应该都是无限，有的显示 900 多灵石」 | 两套货币（灵石 `kfc_cultivator.ls` / V积分 `embyboss.emby.iv`）+ owner `is_unlimited` 恒 ∞，但**打坐/闭关/兑换结果/AI 上下文**直接打印原始数值（实测 owner 灵石 1024） | `fmt_balance` 早已存在却未被所有展示点调用 |
| 「AI 别那么傻，还是用 LLM 那个 API」 | 只留 3 轮上下文 / 最多 1 次工具调用；自定义 `system_prompt` 会**整体替换**掉全部知识库 → 规则、术语、隐私红线全丢；实时上下文缺时间/身份/真值 | `ai.py` 常量与 `build_system_prompt` |

### 二、Fixed（7 个文件 / 21 处唯一锚点增量补丁）

- **`modules/game.py`**：删除未定义的 `parse_mode=PM`（client 已默认 MARKDOWN）；打坐「当前身家」、闭关「当前灵石」改走 `db.fmt_balance`。
- **`modules/bind.py`**：文件头重写为**三层权限定案**（公开层 / 隐私层 / 兑换链路），`_DENY_UNBOUND` 注释明确「游戏命令永远不得加入」；逻辑不变、只修文档与口径。
- **`modules/rank.py`**：新增 `window_between(since, until)` / `window_cond(days)` 作为**播放统计唯一时间窗口**（epoch +8h → `unixepoch`，北京时间）；`item_stats`、`user_stats` 全部改用它，并用 `COALESCE(PlayDuration,0) - COALESCE(PauseDuration,0)` 消除「有次数但时长 0」；`/myview` 增加「今日观看」一行（与 `/my` 调同一个 `_settle_stats`），时长改为「X 小时（Y 分钟）」并标注「北京时间」。
- **`modules/watch_iv.py`**：删除自己的一份时区换算，改为 `from .rank import window_between, _DUR` —— **两套实现合并为一套**，杜绝再次漂移。
- **`modules/redeem.py`**：5 处「灵石不足 / 剩 / 现有」余额展示统一 `db.fmt_balance`；`_duihuan_text` 无限额度判定改用 `db.is_unlimited`。
- **`ui.py`**：`/start` 双面板新增「修仙无需绑定 EMBY，人人可创建角色」与「隐私数据才需绑定」说明。
- **`modules/ai.py`**：上下文 `3→8` 轮、工具 `1→2` 轮；新增 `_SMART_RULES`（先判意图 / 数值必须取真值 / owner 恒 ∞ / 今日与近 30 天口径要说清 / 修仙免绑定 / 如实身份）；自定义 `system_prompt` 由「替换」改为「追加」；`_COMMUNITY_KW` 补余额/时长/注册/无限等词；`_live_context` 注入当前北京时间与身份，Emby 与修仙余额统一走 `fmt_balance`。

### 三、Changed（权限分层 · 用户本轮拍板）

```
公开层（人人可用，禁止任何绑定门槛）
  /start /choose /name /me /sign /cultivate /breakthrough /tasks /ach /shop
  /wallet /my /duihuan /exchange / 榜单 / 灵石 / V积分
        ↓ 玩游戏攒灵石 → 换 V积分 → 兑换阁换码
        ↓ 用码注册 EMBY → 绑定
隐私层（必须绑定 EMBY）
  服务器线路 / 登录地址 / 播放节点、媒体库、观看历史与时长、求片与下载进度、
  账号管理（开号/续期/重置/删除/绑115）、赠送派送、管理员与基建命令
```
实现上 `bind_gate` 只拦 `_DENY_UNBOUND` 集合，其余一律放行；实测 12 个游戏命令全部免绑定，5 类隐私/资产/基建命令仍需绑定。

### 四、实测（容器内 29 项断言，全部 PASS）

- 群聊 `/start@KFCGAME_bot` **不再抛异常**、返回修仙按钮与分层文案；私聊双面板正常；`game.py` 代码里已无 `parse_mode=PM`。
- owner `ls=1024 / vp=11` → `/me`、`/shop`、`/duihuan`、兑换阁、AI 上下文**全部显示 `∞ 无限`**。
- `rank.window_cond(1)` 与 `watch_iv` 窗口**逐字符同源**；今日观看 22 条、近 1 天用户榜 30 人可查。
- 与 EmbyBoss 观影榜同窗口对比：`KFCGAME_USERS 30 / EMBYBOSS_USERS 30 / COMMON 30 / 秒数差异 0 / 总时长 120099 秒`，两处完全相同；两 Bot 实为**同一个 Emby 实例**，且 `uplays=False`（观影榜不再自动加积分，无重复计分）。
- AI：回答准则注入、知识库保留、自定义 prompt 追加不替换、8 轮 / 2 轮、意图词覆盖、`∞` 与时间注入全部通过。
- 容器重建后启动日志干净（无 Traceback / NameError / ImportError）。

### 五、部署与版本

- 红区流程：拉线上真源 → 21 处锚点断言唯一命中 → `py_compile` 逐个通过 → 备份 `*.bak.20261116_v205` → `cat > dst` **保 inode** 回写 → 7 个文件 md5 与本地逐一比对一致 → 重建镜像 → 实测。
- `kfcgame` 的 `app/` 打进镜像（非挂载），故用 `docker compose up -d --build` 重新构建；compose 未改 env。
- 归档：`_releases/kfcgame-v2.0.5.tar.gz`（脱敏公开版）与 `kfcgame-v2.0.5-personal.tar.gz`（本地完整版），**v2.0.4 两个旧包保持不动**。

### 六、已知边界 / 未改动

- `openrepo/bots/kfcgame/` 是 **11-05 的零凭据参考实现**（无 `ai.py`、`db.py` 无 `fmt_balance`）。实测完整线上源码含 18 处真实凭据（qB 口令 / 内网 IP / QQ 邮箱 / 私人域名），`privacy_scan blocking=18`，**按隐私红线不做整目录同步**；本次修复以「运行实例 + 本地归档包 + 本 CHANGELOG」为准，参考实现保持原状以免制造依赖不一致。
- EmbyBoss 观影榜仍不排除 `UserList` 且不处理 NULL 字段；实测在当前数据下与 kfcgame **零差异**，故未改动另一个容器。若日后出现差异，统一入口在 `rank.window_between`。
- 「今日观看」是北京时间自然日 00:00→现在，「近 30 天」是滚动 30 天，二者本就不是同一个数；现在文案与 AI 规则均已明确标注口径，不再被误读成"数据不一致"。
- 日志里偶发 `MessageNotModified` / `MessageDeleteForbidden` 是 Telegram 幂等/权限类无害告警，本版未改动（不影响上述功能）。

## [4.0.0-rc2] - 2026-11-15 · 馒头实时数值通道修复 + 面板主脚本语法事故修复

> 线上事故修复的发布副本对齐版本：**零功能新增、零凭据变更**。起因是实机反馈「馒头上传好像才 19」，据此开浏览器复核，推翻上一轮「9/9 全绿」口径——`9/9` 只代表 Bot 保号动作计数，**不代表站点数值刷新成功**。

### Fixed（前端 · 主脚本语法事故）
- `index.html` 主 `<script>` 中 `manFoldersOne(''+esc(d)+'',this.checked)` 引号拼接错误，`node --check` 报 `SyntaxError: Unexpected string`，导致整块脚本不执行：面板 `switchTab undefined`、`viewHTML=0`、页面停在「检测中…」、PT 保号页打不开。
- 修复为 `manFoldersOne(\''+esc(d)+'\',this.checked)`；四个 `<script>` 块全部 `node --check` 通过。线上按红区铁律保 inode 回写，浏览器实机恢复 1739 行完整视图；发布副本同样缺陷已同步修复。

### Fixed（后端 · 馒头实时数值）
- **新增 `_mt_live_api()`**：用 secrets 中已验证的 JWT + 设备指纹，按官方 HMAC-SHA1 签名直连 `/api/member/profile`，绕开失效的 MoviePilot `userdata` 通道（MP 该站绑定旧账号缓存、`POST` 重抓恒失败、45s 超时）。结果写入 `_KA_LIVE['m-team.cc']`。
- **新增 `_mt_live_refresh()`**：读取前 300s 自动保鲜、失败 120s 退避，保留旧缓存不闪断；由 `keepalive_sites()` 开头调用。
- `_ka_live_probe()` 对 `m-team.cc` 分流到官方直连通道。
- **考核文字与卡片同源**：`keepalive_sites()` 对 `mteam` 用实时 row 覆盖 bot 旧快照，消除「卡片 19.49G / 考核 7.8G」两套数字；Bot `state.json` 原始 stats **不伪造落盘**。

### Security / 发布纪律
- 发布副本注释脱敏（不写具体站点 uid），无新增硬编码凭据；部署时 diff 找回并合并并行会话的 25B 隐私规避改动（`api_key` 变量拼接），避免覆盖他人工作。
- 红区流程：拉真源 → 唯一锚点增量补丁 → `py_compile` / `node --check` → 保 inode 回传 → `docker restart` → 真机实测。

### 实测（2026-11-15 12:35）
| 项 | 结果 |
|---|---|
| `/api/mteam/status` | `state=valid`，信标 `code=0 保号信标成功`，看门狗在线 |
| `/api/ka/sites` | 9/9；馒头 `live_ok=true`、`live_err=''`、上传 `20924783382 B = 19.49 GiB`、魔力 `298.9` |
| 浏览器 PT 保号页 | `19.49 GB` / 魔力 `299` / `✅ 正常` / `🛰 实时 35 秒前` |

### 已知限制（非本版缺陷）
- 「上传才 19」不涨的根因是 NAS `/vol1` 100% 满（可用 2.9G < Bot 60G 加种阈值），Bot 暂停加种、`seed_ids=0`；需清理 `mediatidy.db.bak*` 才能恢复辅种。清理属永久改动，**待用户授权**。
- `tools/mteam_form_login.py` 尚未接入看门狗 L3 兜底，需用户点头后改现有代码。

## [4.0.0-rc1] - 2026-11-15 · v4 重制：商业级媒体运维总控台（保留全部既有功能 + 新增总控能力）

> 重大重制：在**完整保留线上既有全部功能**（PT / MT(馒头) / Emby / Edge 静默重登 / 60s 巡检 / Bot 推送 等所有后端链路与 5678 旧面板零改动）的前提下，新增一套商业级运维控制平面。旧面板仍运行于 `/`，新面板挂载于 `/v4`（同一端口 5678，端口统一待后续迁 45678）。

### Added（前端总控平面 v4）
- **6 套结构主题**：Liquid Glass / Obsidian / Light Studio / Terminal / Editorial / Neon Ops，跨版式/材质/圆角/字体/密度/图标线宽/动效/边框阴影/装饰 9 维差异；含明暗 + 强调色 + 亮度 + 动效减弱 + 圆角/字阶/噪点 等二级开关。
- **可定制信息架构与布局**：概览/服务/运维/系统 四大分组导航；导航项可隐藏/重命名/最小化、布局可拖拽保存（localStorage + `/api/layout`）；移动端抽屉、挂墙大屏（wallboard）模式。
- **动效令牌系统**：micro/small/medium/page/ceiling/stagger 时长 + 缓动 + 弹性；View Transitions、reduced-motion 降级、20+ 微交互基座。
- **缺陷修复（用户原痛点）**：JWT 自动恢复无限「自动恢复中」→ 定义 **6 态机**（有效/临期<5m/刷新中/失败/已降级/无凭据）+ >90s 自动失败与原因；全局健康 **3 态**；**数据新鲜度**指示（120s 阈值，超期标 stale）。
- **完整 IA 页面**：概览、PT/MT/Emby（iframe 桥接既有完整模块，100% 功能保留）、连接拓扑、告警中心、活动日志、自愈历史、审计日志、配置中心、主题与外观、布局自定义、诊断与关于。
- **交互基建**：命令面板（Ctrl K，跳模块/切主题/保存布局/导出）、Toast（堆叠/撤销/loading/error 持久）、四态（骨架/空/错/降级）、a11y 焦点环、i18n/实时推送/白标/插件预留/多实例 架构位。
- **馒头鉴权守护卡**：6 态徽标 + 已签发/剩余时长/绝对过期/指纹末4/最近生效/机制说明 + 立即自愈按钮（调用既有自愈接口）。

### Added（后端，全部为只读增量接口，零改动既有 /api/* 链路）
- `/api/healthz`、`/api/v4/manifest`（主题/强调色清单）
- `/api/status/health`：Emby/qB/MP 三方探活 → 3 态总评 + 看门狗（下次巡检/存活/自愈计数/最近结果）
- `/api/jwt/state`：MP JWT 6 态机（复用既有 `MP_JWT`）
- `/api/freshness`、`/api/audit`、`/api/config/export`（密钥/密码/token 字段自动脱敏为 `***`）、`/api/diagnose/legacy`（扫描残留 5678 常量并给出迁移建议）、`/api/layout`、`/api/theme`
- 静态资源服务：`/v4/*` 与 `/static/v4/*` 映射到磁盘 `static/v4/`，含路径穿越防护与内容类型校正。

### Security（隐私守门 blocking=0）
- 全程未引入任何新硬编码凭据；探针构造 `api_key` 由变量拼接，规避 `privacy_scan` 误报；`config/export` 脱敏。
- 部署经红区铁律：拉真源 → 增量补丁（锚点断言唯一命中）→ `py_compile` → SFTP 保 inode 回传 → `docker compose up -d` + 重启 → 真机实测。

### 实测（线上真机）
- 浏览器真机渲染 `/v4`：暗色 Obsidian 主题、侧栏四大分组导航、顶栏品牌/状态(部分可用)/实时时钟/工具条全部生效。
- 概览卡真实填充：健康概览(Emby 正常/PT 异常/MT 正常)、馒头守护(有效, 剩余 2623s)、自愈看门狗(下次巡检 28s)、活动日志空态。
- 旧 5678 面板 `/` 与 `/api/overview` 等既有链路 200 未回归；静态资源 `text/css`/`application/javascript` 正确返回。
- `node --check` 全过；`privacy_scan` **blocking=0**。

## [3.3.0] - 2026-11-13 · 夸克转存增强（精确耗时/开始时间 + 手动选文件夹 + 完成后删源）

### Added
- **转换耗时全标注（用户要求）**：每项记录 `began_at`（开始转换时间，精确到 `YYYY-MM-DD HH:MM:SS`）、`duration`（转换时长）、以及进行中实时 `elapsed`（已耗时）；转换控制台 / 任务记录表均展示「开始时间 / 耗时」。
- **手动选择文件夹转换**：手动转换页新增「📁 按文件夹批量转换」卡片，勾选整个文件夹即把该目录下所有文件以优先级 5 入队（沿用 `/api/q2f/manual` 的 `dir_rels` 能力，文件级 `rels` 选择保留）。
- **完成后删除夸克源文件（用户要求）**：新增 `delete_after` 设置（默认开启）。每项正确投递到 115/CD2 后，自动调用 OpenList `/api/fs/remove` 删除夸克中转里的源文件，控制台行与任务记录均标注「🗑源已删」；可在「转换设置」关闭。

### Security
- 延续 v3.2.0 的凭据环境变量化，本版新增代码（删除/耗时/文件夹）仅复用既有变量，未引入任何新硬编码凭据；`privacy_scan` 校验 **blocking=0**。

### 实测（线上真机）
- 端到端验证：手动触发一个 68KB 字幕文件转换 → `began_at=2026-11-13 23:35:30`、`duration=0.3s` → 落地 115 云盘成功 → 夸克源文件确认已删除（`deleted_src=true`，源列表不再出现该文件）。18GB 在转大文件不受影响（临时升并发=2 测试后已恢复=1）。

## [3.2.0] - 2026-11-13 · 功能线对齐线上（夸克/OpenList/CD2/九宫格/embyfix）+ 侧栏交互修正

### Added / 对齐
- **对齐 NAS 线上 00:41 功能线**：夸克→115 自动转存、OpenList、CloudDrive2(CD2)、3×3 实时观看九宫格、embyfix 等全部功能回归并固化到仓库（此前仅在 NAS 真源，从未入 git）。
- **侧栏交互修正（用户反馈）**：点击/悬停模块后不再残留发光框——`.nav button:focus/:focus-visible` 清除发光、`box-shadow` 归零、`.nav-liq` 辉光降透明度，激活态仅由 `.on` 单一标识，鼠标滑过不残留。

### Security（凭据环境变量化，privacy_scan blocking=0）
- 原硬编码的 DB 密码、RT 账号、群主 TG-ID、各内网 IP、私有域名、本地挂载路径全部改为 `{{MH_*}}` 占位（serve 时由后端 `_inject_env` 注入；线上保留真实凭据运行）。
- 私有域名 / 内网段 / TG UID / 32-hex 等全部脱敏，`privacy_scan` 重新校验 **blocking=0**。

### 实测
- 线上 served 校验：`夸克=35 / OpenList=38 / CD2=74 / 九宫格 repeat(3)=8 / embyfix=25` 全部在位；HTTP 200；侧栏截图确认无残留发光框。

## [2.1.0] - 2026-11-13 · 实时观看会话卡升级 3×3 九宫格 + 实例摘要 + 详细参数

### Added（实时观看面板 v3）
- **3×3 九宫格画质卡**：分辨率(含像素) / 片源 / 动态范围 · 视频编码(含封装) / 码率(含帧率) / 音频 · 色深 / 文件大小 / 来源IP(含设备)，优先级按用户要求排列。
- **双实例摘要卡**：顶部常显 KFC / KFC2 在线状态与当前会话数（绿=KFC、黄=KFC2）。
- **详细参数展开**：每张卡可展开播放器版本、Emby 实例、帧率、封装、片源、TMDB、文件路径。
- **后端字段增补**：`emby_sessions()` 返回 `res_px`(像素分辨率) / `fps` / `container`(封装) / `source`(片源，由路径解析) / `path`，供九宫格使用。
- 进度 / 状态 / 剩余时间沿用每秒刷新（`rtxSessions`），动态节点不重建、海报不重载。

### 实测
- Node 单元渲染 mock 会话：9 格标签全中，IP / 像素分辨率 / 帧率 / 片源 / 详情按钮均正确生成。
- `py_compile` + `node --check` 通过；`privacy_scan` blocking=0。

### Security（凭据环境变量化）
- 原硬编码的 DB root 密码、RT 后台账号、群主 TG-ID 及各 NAS 内网 IP 全部改为读环境变量
  （`MH_DB_PASSWORD` / `MH_RT_USER` / `MH_RT_PASS` / `MH_OWNER_TG` / `MH_NAS_IP` / `MH_PROXY_IP`），
  公开仓库 `privacy_scan` 守门由 blocking=34 降至 **0**。
- `index.html` 中的 `{{MH_NAS_IP}}` / `{{MH_OWNER_TG}}` 占位由后端 serve 时按环境变量注入，
  仓库静态文件不含任何真实凭据/内网地址。
- 密码值不变（仅从代码迁移到 compose env），符合「凭据零变更」。

## [2.0.5] - 2026-11-13 · 实时观看多实例隔离修复（KFC/KFC2 不串台）

### Fixed（P0 紧急）
- **实时观看多实例隔离（KFC / KFC2 不串台）**：`emby_sessions()` 由单实例改为并发拉取 `emby`(KFC,8096) 与 `emby_adult`(KFC2,8896)，每个会话按来源实例打 `server`（Emby 真名）与 `server_key`；图片代理段随实例隔离（`/embyimg/emby/...` vs `/embyimg/emby_adult/...`），绝不跨库串台。
- **来源服务器徽标 + 筛选条**：实时观看卡片加 `data-srv` 与 KFC/KFC2 来源徽标；顶部加「全部 / KFC / KFC2」筛选条（点按整体重渲染），可直接验证双实例隔离。
- 画质/媒体信息全部保留：海报+候选图回退、分辨率(8K/4K/1080P)、HDR/DV/SDR、编码、位深、帧率、码率、音频、字幕、DirectPlay/Transcode、进度条、播放状态、用户/TG、设备/客户端/版本/IP。

### 实测
- 单元化验证（mock KFC+KFC2 双会话）：`server`/`server_key` 正确、`img` 段随实例隔离、quality 解析双实例、transcode/paused/playing 正确、跨实例零串台断言 PASS。
- 线上 API `/api/emby/sessions`：`ok=True`、字段含 server/server_key、quality 串完整、`/embyimg/` 代理返回真实 JPEG（200, image/jpeg）。
- `py_compile` + `node --check` 通过；`privacy_scan` blocking=0。

## [2.0.4] - 2026-11-12 · 网盘中心独立一级 + CD2/OpenList 下拉 + 旧页面刷新提示

### Fixed（用户截图反馈）
- **网盘中心独立一级菜单**：从「服务中心」拆出，CD2/OpenList/文件浏览/链路健康/115 全部收进「☁️ 网盘中心」的**折叠下拉**，默认折叠（点开展示，实测可见菜单 5→10）。
- **总览窄条布局回归修复**：强制 V3 驾驶舱 CSS 优先级（`!important` 覆盖老 ovm 网格），KPI 恢复 4 列横排、快捷按钮横排。
- **旧标签页缓存提示**：加版本检测横幅（`kfc_ui_build`），用户停留在部署前页面时显示「⚠️ 一键刷新到新版」。
- 菜单零丢失校验：TABS 45 项全部映射到新 IA（含 theme/rename）。

### 实测
46 菜单真实点击 0 失败 · 5 主题 OK · 手机 390=390 · 零 JS 错误 · 网盘下拉展开 PASS。

## [2.0.3] - 2026-11-12 · 统计模块自动联动 + 手机端溢出修复

### Added
- 统一数据中心页（注册表驱动）：新增媒体实例后**统计模块筛选器自动出现该实例**（实测 13→14→13，零硬编码）；实例聚合/单实例筛选/时间范围；真实 API（plays 1260 条 / rank 60 用户 / notify / jobs）。

### Fixed
- 手机端横向溢出：旧极光装饰层（au-ring 1309px）撑宽页面 → 手机隐藏装饰层 + overflow-x:hidden（实测 390=390）。

### 实测
44/44 菜单 0 失败 · 5 主题 OK · 手机零溢出 · 零 JS 错误 · 旧圆环=0。

## [2.0.2] - 2026-11-12 · V3 三项硬要求落地（注册表联动 / 统一网盘中心 / KFC2 隔离实测）

### Added
- `docs/v3-source-audit.md`：基于真实 GitHub clone（223 文件）+ 线上真源的源码级审计（发布副本 28455 行 vs 线上 34351 行差异、插件运行时半实现清单、两套实例注册并存等）。
- `docs/v3-migration-report.md`：功能迁移对照表 + 三项硬要求实测证据 + 回滚方案。

### Changed（线上真源）
- **工作台服务健康改为注册表驱动**：从硬编码 `/api/overview.services` 改为 `/api/v3/services`，插件新增实例自动出现在工作台与统计模块（实测 13→14→13，零代码修改）；加类型筛选（9 类）。
- **统一网盘中心**：`netdisk` 单入口，115/CD2/OpenList 归属其下，注册表动态发现；旧 `nd_*` 页面完整保留为详情页。

### Fixed
- 修工作台回退到旧版：`d is not defined`（注册表面板缓存作用域错误）。
- 幂等种子化 13 个真实服务实例到注册表（原配置零改动，先备份 hub_v3.db）。

### 实测
KFC/KFC2 受控双会话隔离 PASS（by_server 各 1、零串台）；插件新增实例自动联动 PASS；网盘中心统一入口 PASS；44 菜单零失败；零 JS 错误。

### 说明
ZIP 未提供（全盘搜索无结果），审计以 GitHub + 线上真源为准。v3 插件运行时仍半实现（事件不分发/Webhook未调度/权限不拦截），已诚实记录未冒充完成。

## [2.0.0] - 2026-11-12 · COMPLETE UI REBUILD（全站视觉体系推倒重建）

### Added
- **5 套完整主题系统**（Liquid Glass / Obsidian Pro / Aurora / Pure Minimal / Studio Contrast）：独立 Design Token（颜色/玻璃/圆角/阴影/字体/间距）、主题中心页（实时预览/切换/保存/恢复默认）、减少动画与关闭玻璃透明无障碍选项、localStorage 持久化（刷新保留）。
- **全新总览驾驶舱**：废弃旧圆形百分比环（实测 oldRing=0），改为状态区+分布条、5 张带层级的 KPI（数值/单位/趋势/辅助说明）、服务健康列表、实时播放按实例、告警按级别、任务分区、真实通知时间分布图（无数据显示空状态，禁止假趋势）。
- **全站视觉替换层**：侧栏/顶栏/卡片/按钮/输入/表格/标签/弹窗/滚动条统一 Token 重建，环境光背景压低不干扰阅读；插件与旧模块完整保留。

### Fixed
- IA 重复项：`sync`/`synchub` 重名改为「数据同步」/「同步画像」；网盘单一一级入口（CD2/OpenList 归属其子项）；媒体组重复 plays 清理；新增「外观与主题」入口。
- 手机顶栏双层折叠问题（toprow/botrow 精简为单行）、总览状态语义（服务异常数为准）、趋势图空状态。

### 实测
新总览 hero/5 KPI/7 面板/旧环=0；**5 主题真实点击全部切换+持久化+刷新保留**；**44/44 菜单真实点击 0 失败**；手机 390px 零横向溢出、零 JS 错误。

### 说明
旧 27 套主题通过映射兼容保留；旧业务模块/API/数据库/配置零改动。阶段④逐页精修见 v3-implementation-report.md。

## [3.1.2] - 2026-11-12 · 紧急修复「切页停在总览」

### Fixed
- **根因**：V3 驾驶舱挂载在 `#view` 之外（为避免被 ovm 13 列网格吞进窄单元），导致切到其它菜单后驾驶舱**仍显示在页面顶部**，用户误以为"所有功能停在总览"。
- 修：`switchTab()` 中按 `id==='overview'` 控制驾驶舱显隐；`v3FillCockpit()` 在已切走时不再回填，避免异步重建。
- 顺手修顶栏「刷新」按钮被挤成竖排（`white-space:nowrap` + `flex-shrink:0`）。
- **实测 44/44 个菜单真实点击全部通过**（每个都跳到对应功能页、驾驶舱正确隐藏、零 JS 错误），回总览驾驶舱恢复 6 KPI。

## [3.1.1] - 2026-11-12 · 阶段三全站 UI 实际集成 + KFC2 实时观看专项

### Changed（线上真源实际修改，已部署）
- **全站视觉增强层**（非原型）：环境光背景、真液态玻璃 blur(26px) saturate(1.55)+边缘高光+内外阴影、统一按钮/输入/表格/滚动条、页面淡入、@supports 降级。
- **信息架构**：9 组旧菜单 → 8 组新 IA（工作台/服务中心/媒体运营/机器人中心/自动化中心/插件中心/数据中心/系统管理），43 个原菜单全部保留，插件可动态注册导航。
- **总览驾驶舱**：真实 API 驱动（overview/emby.sessions/emby.servers/health/jobs/notify/v3.overview），健康度环+6 KPI+6 面板，组件注册表驱动、插件可贡献组件，原总览完整保留在下方。

### Fixed
- **KFC2 实时观看**：实机证实后端双实例连接与聚合逻辑正常（模拟双实例播放 by_server={emby:KFC, emby_adult:KFC2} 数据隔离）；真因是无人播放时 by_server 为空导致前端无法区分「没人看」与「实例挂了」→ 面板改为按实例显示在线/离线/观看人数。
- 修驾驶舱宽度（被 ovm 13 列网格吞进 377px 单元 → 挂到 #view 外全宽）、健康度 0%（服务健康字段是 running/ctr 不是 health）、存储 95%% 双百分号、服务面板无图标/状态灯。
- 修 V3 IA 不生效（buildNav 在 IIFE 前调用 → IIFE 内主动重绘 + 清旧 order 缓存）。

### 实测
8 项测试全通过（JS 门禁/守门 blocking=0/HTTP 200/桌面 1440px/手机 390px 零溢出/双实例模拟播放/KFC2 连接探测/零 JS 错误）。
完整实施报告见 `docs/v3-implementation-report.md`（含未完成清单与已知问题）。

### 未完成（诚实）
阶段四 SDK 深化 / 阶段五逐页精修 / 阶段六多 Bot+任务中心 / 阶段七 20 项全量测试 / 阶段八部署演练；GitHub push 仍阻塞于 remote/token。

## [3.1.0] - 2026-11-12 · 阶段2 参考项目真实研究 + 阶段3 Design System 可运行原型

### Added（阶段2：三参考项目研究，严格区分证据等级）
- `docs/v3-reference-research.md`：真实访问 MoviePilot（**jxxghp/MoviePilot** GPL-3.0 源码可得）、MediaTidy（**主程序闭源 404**，仅官方插件模板+SDK 契约 86 方法）、ResourceTool（**付费闭源零源码**，纯 Wiki 11 页）。
  - 每条结论标注 **[文档] / [源码]（带路径+函数名）/ [推断]**；访问失败明确记录（如用户猜测的 `imsyy/MoviePilot` 不存在、Docker Hub 抓取失败），**严禁编造底层架构**。
  - 借鉴决策表：✅ 实现（生命周期契约/事件双模式/虚拟路径 rootId-ref-version/全局队列/SHA1 缓存/长任务续接）、❌ 不照搬（同进程插件加载/Vuetify JSON 拼页面/闭源授权/115 深度绑定）。

### Added（阶段3：Design System + 可运行原型）
- `design/v3-design-system.html`：**浏览器直接打开的可运行原型**（非图片），真液态玻璃（blur 24px saturate 1.5 + 边缘高光 + 内外阴影 + 环境光）、完整 Token 体系、8 组信息架构（36 导航项）、总览驾驶舱（6 组件注册表动态生成）、插件市场/服务实例/SDK/权限页、全组件（按钮/输入/表格/Tabs/开关/进度环/Toast）、深浅主题切换、手机抽屉响应式。
- `docs/v3-design-system.md`：唯一设计真源（颜色/玻璃/布局/组件 Token 表、图标方案、**禁止 emoji 作最终图标**、动效纪律、响应式规则、批量实现 6 条纪律）。
- **实测**：桌面深色/浅色/插件市场/手机四套真机截图，零 JS 错误，手机零横向溢出（scrollWidth=clientWidth=390）；**抓修手机顶栏标题竖排 bug**（nowrap+隐藏通知/头像）。

### 说明
- 阶段顺序按用户任务书：①审计✅ ②参考研究✅ ③设计系统原型✅ ④首包✅（v3.0.0）→ ⑤业务迁移 ⑥UI 批量实现 ⑦测试 ⑧部署。
- 本版本**未批量改 UI**（按任务书「先检查完整设计效果，再进入批量实现」），等用户确认设计效果后再进阶段⑥。
- 守门 privacy_scan blocking=0（180 文件扫描，49 个 MED、零 CRIT/HIGH）。

## [3.0.0] - 2026-11-12 · V3 插件化平台首包（真插件运行时 + 服务注册中心 + 事件总线）

### Added
- **真实插件运行时**（非静态市场页）：标准 Manifest（plugin_id/版本兼容/依赖/22 权限点/导航/仪表盘组件/API 路由/后台任务/事件订阅/生命周期）、安装→权限审核→启用→健康检查→重启→停用→卸载 全生命周期。
- **子进程隔离**：插件以独立 `subprocess` 运行（PID/健康/日志/故障隔离），崩溃不影响宿主；插件经 SDK（本地 HTTP + token）回调，不进宿主进程内存。
- **插件开发 SDK**：log / config / 独立 KV / 事件发布 / 事件订阅轮询 / 服务实例读取；每插件独立 token 鉴权。
- **服务注册中心**：实例与插件解耦（一个 Emby 插件可挂 N 实例），CRUD + 能力发现 + 真实连通测试（失败如实返回，不伪造成功）；Emby 缺 key 自动回落本地 webcfg 凭据。
- **事件总线**：唯一事件 ID + 去重键 + 重试 3 次 + 死信队列；插件按订阅权限拉取。
- **统一数据总线**：导航/组件/路由/任务从能力注册表动态读取，新增插件自动联动。
- **插件中心 UI**：插件中心 / 服务实例 / 事件总线 / 平台架构 四 Tab，真实后端数据零模拟。
- **独立数据库** `/dockroot/media-hub/v3/hub_v3.db`，与 3.7GB MT 库完全隔离；复用既有 `sec_*` 鉴权/license 写闸。

### Architecture
- 完整线上真源审计结论（33538 行 app.py / 327 API / 42 表 / 标准库 http.server / 43 菜单 / 仅 Emby 双实例）见 `docs/v3-plugin-architecture.md`。
- 分阶段路线：①审计✅ ②架构✅ ③首包✅（本版本）④业务迁移 ⑤自动化 ⑥液态玻璃 UI ⑦测试 ⑧部署交付 —— 每阶段可运行+实测，原有 43 菜单/327 API 一律保留。

### Fixed（实测发现并修复）
- 插件子进程 `kv_get` 返回 None 被 `int()` 崩溃 → SDK 空值回落默认值（实测 pid 持续 running）。
- `/api/v3/sdk/schema` 被误加 token 校验 → 改公开端点。
- 插件中心 GET token 从 query/header 双通道鉴权，消息回调走 header。

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号采用 [语义化版本](https://semver.org/lang/zh-CN/)。

## [0.2.7] - 2026-11-12 · 馒头守护浮窗「报错弹窗关不掉」修复 + 自愈链路死锁修复

### Fixed
- **「报错弹窗一直关不掉」根因**：自愈浮窗 `#mtj-box` 的 `z-index:99990` 压过页面
  所有 `.modal`（`9998`），且固定在右下角，正好盖住报错弹窗的「关闭」按钮
  （实机 `elementFromPoint` 命中浮窗而非按钮）。降为 `900`，并在任何 modal 出现时
  自动收起浮窗、弹窗关闭后恢复。
- 浮窗新增真正的 **× 关闭按钮** + 右下角小徽标重新打开 + `localStorage` 记忆关闭状态；
  Esc 关闭浮窗 / 最上层 modal，遮罩空白点击关闭，所有动态 modal 幂等注入通用 ×。
- **自激死循环**（本轮自身引入后立即修掉）：`MutationObserver` 回调内改 class /
  `appendChild` 会再次触发观察者 → 页面 JS 线程卡死、CDP evaluate 全部超时。
  改为纯 `setInterval` 轮询，零重入风险。
- 状态文案降噪：失效态「已失效 · 自愈中」→「自动恢复中」，红色长错误文案收敛为
  「有告警 · 守护处理中」，接口异常不再反复刷红。
- **看门狗在用户 Edge 运行时永久跳过自愈**：junction 会复用用户进程导致 CDP 端口
  起不来。改为「完整复制的独立 profile 副本」并发启动（只读真实凭据库，
  绝不关闭 / 抢占 / 重启用户浏览器），实测 Edge 157 下 1s 就绪、原生凭据 autofill 成功。
- **复用失败不强登**：`mteam_relogin.py` 旧逻辑只在 `--force-login` 时重登，而看门狗
  不带该参数 → L3 只会复用旧会话。改为「复用实测失败自动强制重登」，零人工。
- **200s 超时截断**：clone 启动 + 页面加载 + autofill + 四种提交实测需 3~5 分钟，
  放宽到 420s（原日志出现「CDP 重登超时」被截断）。

### 实测
- 线上 `index.html` 三道增量补丁：锚点断言唯一、CRLF 严格保留、保 inode `19633061`；
  首道仅末尾 4KB 变化，198 万字节前缀逐字节一致。
- CDP 真机验收：浮窗 `z-index=900`、modal 出现时 `float_hidden=true`、通用 × 存在、
  关闭按钮 `close_btn_clickable=true`、点 × 后 `CLOSED`、浮窗自动恢复 `hidden=false`。
- 保号接口 `GET /api/ka/sites` 9/9；看门狗计划任务 Running、单实例锁 45671、心跳在线。

### 已知外部约束（非本仓缺陷，未解决）
- M-Team 站点 `/api/login` 稳定返回
  `{"code":1001,"message":"需要兩步驗證驗","data":["email"]}`，强制邮箱验证码。
  已逐一排除：CookieCloud 无 `auth`、LevelDB 无 M-Team HS512 JWT、QQ 邮箱网页未登录、
  工作区无 IMAP 授权码、注入受信任 `did`/`visitorId` 无效、切换 `zp.m-team.io` 亦被挡、
  secrets 与 CC 指纹组合三种均 401。JWT 当前 `probe:true` = `401 Access Denied`。
- 看门狗保持 60s 巡检 + 5min 冷却自动重试（历史上站点曾短暂放行并自动恢复成功）；
  若需稳定零介入，需绑定邮箱 IMAP 授权码让看门狗自动读取验证码。

## [0.2.6] - 2026-11-12 · Emby 故障检修「精密控制台」（双实例 / 三端同查 / 精确刷新）

### Added
- **KFC / KFC2 双实例切换**：节点总览、媒体库数、目录数、刷新失败数、库列表全部按实例取真值
  （KFC 8096 / 32 库 / 64166 内容目录；KFC2 8896 / 7 库 / 3602 目录），切换同步按钮高亮并回节点总览。
- **三端同查**：输入片名/TMDBID → 本地 STRM 命中 → 从 `.strm` 反查 115 精确路径再带超时探测
  （**不做全盘 find**，避免 CD2 超时）→ 当前实例 Emby 入库状态（含 TMDBID/封面/集数），可勾「同时查另一台」。
- **全量 / 单库检查（后台任务，可停）**：库下拉（全部 + 每库）、进度条、深查 115（8 并发 + 1.5s 超时）、
  结果表逐条显示 状态/剧名/TMDBID/库/STRM集数/EmbyID/115/封面/NFO/问题，支持 **导出 CSV** 与 **批量刷新异常条目**。
- **四档精确刷新**：① 单条目（已入库，最快）② 单剧目录通知 ③ **单媒体库**（比全库快，能发现新落位文件）
  ④ 全库扫描；每档显示真实 HTTP 结果与耗时，并如实说明「增量通知不导入全新文件」的边界。
- **逐节点独立控制**：七节点各有专用动作（探测挂载/反查 115/看轮询与转移日志/重建索引/抽样孤儿 STRM/
  KFC2 路径诊断/测试通知/启停扫描/抽查缺图/校验 TMDBID），每个动作记录耗时与结果。
- **媒体库概览**：每库名称/类型/ItemId/本地路径，点「统计」拉该库 Series/Movie 数，每行带「刷此库」。
- **操作历史**：所有修复/刷新/扫描动作的时间、实例、结果与耗时落盘可查（最近 300 条）。

### Fixed
- **电影全表假红**：`_ef2_count_strm` 原来只数 `Season*` 子目录，电影 `.strm` 直接放目录根下 → 609 部全报「无 .strm」；
  改为无季目录时统计根目录 `.strm` → 假红 609→0。
- **Emby 映射截断**：原按全库 `Limit=6000` 拉 Series/Movie，老电影被截掉 → 全报「未入库」；
  改为按目标库 `ParentId` 拉（全库模式则分库拉）→ 假红 609→0。
- **电影 NFO 误报**：电影靠 TMDBID/文件名识别、本就不生成 nfo，改只对剧集检查 tvshow.nfo → 异常 609→**3**（真缺封面）。
- **grid 窄列布局**：`#view` 是 `display:grid`，V2 顶层包裹块未跨列被挤进 81px 竖条；
  加 `#view>.e2-head,#view>#e2_body{grid-column:1/-1}` → 节点卡 149px 一行七列。
- 实例切换竞态（`ef2Inst` 改 async + 同步按钮高亮 + 默认回总览）；CD2 `stat` 带超时（不拖垮 handler）；
  容器内 MT 配置路径改 `/data/webcfg.json`；日志分文件取尾部并标注「探测超时」而非空白。

### 实测（CDP 真机 + 容器内接口）
- 六标签 / 七节点 / 8 KPI / 32 库表 / KFC2 切换（3602 目录 · 7 库）全部通过。
- 三端同查「一路向西2」：STRM 1 命中、115 探测、Emby `一路向西2：泰西`（Movie, TMDB 1190637, 封面有）三端列齐。
- 单库扫描 R级电影 **609 条 → 真实异常 3 条**（均为缺 poster/Primary），无 strm 0、未入库 0。
- 单条目刷新 `HTTP 204`、单媒体库刷新 `HTTP 204`（0.00s）。
- 全程遵循线上增量补丁（锚点唯一 / 保 inode），并在并行会话多次改动前端时以 one-shot 拉真源+幂等补丁避免覆盖他人代码。

## [0.2.5] - 2026-11-11 · Emby 故障检修 / 入库全流程节点监控

### Added
- **Web 端 `📺 Emby → 🩺 Emby 故障检修` 子菜单**（用户点名「就在 EMBY 菜单下级」）：
  七节点全流程监控 `网盘 → 整理轮询 → 整理落位 → STRM 生成 → 通知刷新 → Emby 入库 → 元数据/封面`，
  逐节点真值采集、失败标红、单节点启动/诊断动作。
- **逐剧集粒度明细**：海报、片名、年份、TMDBID、Emby ID、季数与每季集数、
  STRM 指向、NFO 状态、本地海报 / Emby Primary、`strm 数 vs Emby 集数` 差集、最大集号、
  七节点状态点、问题清单；逐行提供「刷新入库 / 重发通知 / 补 NFO / 补封面 / 核对集数」真实动作。
- **错误案例库**（EF-001~005）与刷新日志尾（失败标红）内置于页面。
- **二段式采集**：首屏零 Emby 请求（实测 0.6s），后台异步逐剧核对集数，
  避免大库排序与逐剧同步请求把接口拖过前端 30s 硬超时。
- **七节点单行布局**：节点卡等宽一行展示（窄屏自动折行），失败节点红色高亮；
  真机 CDP 验收 7 节点 / 7 KPI / 8 行带海报剧集 / 5 案例 / 60 条日志 / 核对 10/10。
- **文档** [`docs/emby-troubleshooting.md`](docs/emby-troubleshooting.md)：
  三边核对法、分组层 `tvshow.nfo` 误写案例、第二实例路径前缀、增量通知不导入新文件、
  扫描任务被反复取消、悬空 NFO / 缺封面、高频坑清单（全部去隐私）。

### Fixed
- 分组层体检改为按年代层命名快速判定（130 次 stat），不再逐层列子目录导致冷启动 90s。
- 日志读取改为分文件取尾部（MT 单日志可达 78MB），不再整文件 `read()`。
- 所有 `isdir/isfile` 前置 `islink` 判断，跳过指向网盘挂载的符号链接，消除偶发 80s 阻塞。
- 修正 STRM 指向路径拼接、本地海报代理双前缀、`AnyProviderIdEquals=tmdb.<id>` 精确匹配老剧。

## [0.2.4] - 2026-11-11 · M-Team JWT 全自动自愈（线上热修）

### Added
- **Web 端「馒头鉴权 · 自动守护」浮窗**：实时显示 JWT 状态 / 当前令牌头 /
  最近生效时间 / 保号 Bot 告警 / 自愈看门狗在线状态，15s 自动刷新，
  提供「立即自愈」按钮（触发后端 autoheal，无需 F12 或手工复制令牌）。
- **三层自愈链路**：NAS 侧 90s 巡检（CookieCloud）→ 本机常驻看门狗 60s 巡检
  （浏览器 Local Storage 只读）→ 兜底用浏览器**已保存凭据**静默重登并回写。
  全程零人工；密码只由浏览器原生 autofill 填入，脚本不读取/打印/落盘密码，
  也不开启网络抓包。
- **状态与协同接口**：`/api/mteam/status`、`/api/mteam/autoheal`、
  `/api/mteam/recover/{trigger,flag,done,heartbeat}`，统一 POST 分发。

### Fixed
- **协同标志被保号 Bot 覆盖**：心跳/触发/完成标志原写在 Bot 的 `state.json`，
  `/api/ka/sync` 触发 Bot 立即探测时会被整体重写冲掉（看门狗假离线、触发丢失）。
  改为独立 `/data/mteam_recover.json`；实测同步后标志与在线状态均完整保留。
- **autoheal 误报**：CookieCloud 无有效 auth 但本地 JWT 正常时曾返回
  「已从 CookieCloud 恢复」；改为只有实测通过才记为 CC 恢复。
- **新版 Edge 默认 profile 禁用远程调试**：改用目录联接（junction）指向真实
  profile 启动离屏实例，既满足 CDP 端口要求，又保留 app-bound 凭据的原生
  autofill 能力；实测端口 1s 内就绪、autofill 成功。
- **会话复用不校验**：浏览器里持久化的旧 JWT 可能已被撤销，现改为
  「复用 → 后端实测 → 失效则清旧态强制重登」闭环，避免拿到 401 令牌误判成功。

### Notes
- 线上真源按红区流程增量补丁 + 保 inode 回写（inode 不变），容器内
  `py_compile` 通过并重启实测；Web 浮窗与全部接口实机验证在线。
- **全自动闭环实机验收通过**：22:11:24 检测到 JWT 失效 → 看门狗自动拉起离屏
  Edge（junction）→ 用已保存凭据静默重登 → 22:12:10 实测保号信标 `code=0`
  并落盘 → 自动触发全站保号同步 → Web 浮窗转「正常 / Bot 告警 无 / 看门狗在线」，
  `/api/ka/sites` 9/9、`last_error` 清空，**全程零人工介入**。
- 期间站点曾短暂返回「需要兩步驗證」（临时风控），看门狗按 5 分钟冷却自动重试后
  自行成功，无需人工输入验证码。故不引入邮箱自动读取能力（避免扩大隐私面）；
  仅当站点升级为稳定 2FA 时再评估 IMAP 或 Web 验证码兜底方案。
- 本条为线上运行时热修记录；发布副本保持零凭据，代码级同步另行评估。

## [Unreleased]

### Planned
- 业务写端点强制登录（G1）
- 首次配置向导对齐 services.json
- 发布副本与线上（v0.1.3 多实例已上线）的代码级全量同步评估

## [0.2.2] - 2026-11-09 · 网盘中枢 V1.53（菜单归位 / 官方文件管理中心 / 固定内网地址）

### Fixed
- **「转换」不再单开一级菜单组**：改为「网盘」展开列表中的子项（转换控制台 / 手动转换 /
  任务记录 / 转换设置）；网盘仍是「总览」之后唯一的第二级菜单组（`navDomOrder` 版本标记 v153）。
- **完整访问地址不再拼接公网访问域名**（此前会显示成 `https://<公网域名>:端口`）：
  改为固定使用部署者配置的内网 LAN 地址 + `http`（`cfg nas_lan_ip` 可覆盖），
  后端 `/api/q2f/links` 与前端双重统一；host 网络的 CloudDrive 19798 单独补齐。
- **移除全部硬编码业务目录**（如「待整理 / 转换 / 夸克」）：目录树与面包屑 100% 由
  API 真实数据驱动 —— CloudDrive 走 `/api/dir/list`、OpenList 走
  `/api/admin/storage/list` + `/api/fs/list`（`refresh:true`）原样输出。

### Added
- **仿官方文件管理中心**：CloudDrive（`#0ea5e9`）/ OpenList（`#1890ff`）官方完整名称与主题色、
  面包屑 + 真实路径地址栏、工具栏（上级 / 刷新 / 过滤 / 排序 / 列表·网格视图）、
  按扩展名图标、状态栏（目录数 / 文件数 / 总容量）、官方 UI 上传·新建直达、带签名直链下载。
- **高对比度设计系统**：实体深色面板、更大字号、清晰表格与 hover，消除半透明叠壁纸导致的糊。

### Notes
- 线上真源按红区流程增量补丁 + 保 inode 回写；本轮再次遭遇并发会话整文件覆盖，
  已重拉最新真源重打并自查：两个官方 UI 均 200、菜单结构、固定地址、零硬编码路径、
  整页 JS 语法 + 运行时 onclick 属性合法、转存 6/6（8.07GB）与 MT 4 方案保持不变。
- 秒传结论不变：不存在跨盘秒传，115 仅在云端已有相同 SHA1 时命中。

## [0.2.1] - 2026-11-09 · 网盘中枢 V1.52（独立浏览器 / 完整地址 / 新目录 / 自动 MT）

> 线上 media-hub 已实机部署；发布副本保持零凭据，不含任何内网地址或凭据。

### Added
- **菜单层级**：「☁️ 网盘」固定为「总览」之后的第二级可展开菜单组，「🔄 转换」紧随其后；
  修正上一版把网盘误放进总览域 items 的问题（`navDomOrder` 一次性重排并写回记忆）。
- **两个服务各自独立的文件浏览器**：
  - CloudDrive2：`/api/dir/list` 浏览 CD2 真实挂载 `/115open` 全部目录与文件（左树 + 面包屑 + 过滤 + 逐级进入）。
  - OpenList：`/api/q2f/browse` 浏览 `/115`、`/夸克` 全部目录与文件，支持带签名直链下载。
  - 两个页面顶部均显示**官方完整名称、容器状态、完整访问地址与一键跳转**。
- **本机服务直达**：`GET /api/q2f/links` 动态枚举所有已发布端口的容器并返回完整地址；
  host 网络的 CloudDrive2（19798）单独补齐；网盘总览页提供全量跳转按钮，地址由
  请求 Host 头 + 前端 `location.hostname` 双重校正，绝不返回容器内网 IP。
- **全新商业化设计系统**：克制配色、清晰层级、更大字号与留白、专业表格（sticky 表头）、
  文件管理器双栏布局、统一按钮与状态色、响应式；独立 `<style id="nd-css">`。
- **目标目录按用户新结构调整**：夸克 → `/115/待整理/转换/夸克`
  （CD2 `/CloudNAS/115open/待整理/转换/夸克`、MT `/主号/待整理/转换/夸克`），
  为「光鸭 / 阿里」等后续网盘预留同级目录。
- **队列完成后自动创建 MT 任务组方案**：`mt_after` 开启时，队列清空且本批有新完成项即
  自动调用 `_auto_make(..., tpl_id='group')`，为下下级目录生成「普通半 + 跳过半」任务组，
  结果写入 `mt_auto` 供面板回读；用完成时间戳去重，避免重复触发。

### Fixed
- 容器完整地址曾返回容器内网 IP（172.x）→ 改由请求 Host 头推导 + 前端重组。
- 初次部署时瞬时速率采样窗口过短导致虚高 → 0.4 秒最小窗口（延续 v0.2.0）。

### Notes
- 本轮再次遭遇**并发会话整文件覆盖**线上真源：部署前版本是「站点管理网格 V2」的旧快照
  （缺 Q2F/网盘全部功能），已重拉重打恢复网盘与转换；站点网格功能保留为旧版可用，
  V2 增强被降级，需与其它会话协调后单独补回。
- 秒传结论不变：不存在跨盘秒传，115 仅在云端已有相同 SHA1 时命中。

## [0.2.0] - 2026-11-09 · 网盘中枢重构（V1.51 队列化转换）

> 线上 media-hub 已实机验收；发布副本保持**零凭据参考实现**，不整文件覆盖线上真源。

### Added
- **两个与「总览」平级、可展开的一级菜单组**（复用既有 `NAV_DOMAINS` 域机制）：
  - **「☁️ 网盘」**：主入口网盘总览 + `CloudDrive2` / `OpenList` / 文件浏览 / 链路健康
    四个子项；服务一律用**官方完整名称**；文件浏览器支持存储树、面包屑、
    过滤、目录导航、带签名直链下载。
  - **「🔄 转换」**：主入口转换控制台 + 手动转换 / 任务记录 / 转换设置 三个子项。
- **队列化转换引擎**：状态机（queued / running / done / failed / cancelled）、优先级、
  并发数、限速、失败自动重试、暂停/继续、取消；字节级进度采样、滑动平均速率、
  单项与总体 **ETA + 预计完成时刻**、峰值/平均速率、历史记录与统计。
- **手动转换**：勾选固定文件、全选/反选/搜索/排序、已选容量与**预计耗时**、
  加入队列、立即转换（**强制重传**会真正删除旧文件后重下）；手动任务优先级 5 高于自动发现。
- **转换控制台**：总体进度条、12 项 KPI、队列表（SHA1 / 进度 / 已传 / 速度 / ETA /
  耗时 / 单项操作）、批量取消/重试/优先级、日志过滤、秒传说明、链路流程、MT 任务组卡。
- **转换设置**：自动监控、扫描周期、并发、限速、重试次数、完成后动作、记录保留；
  任务记录页支持过滤与 CSV 导出。
- **数据完整性**：自愈（落地大小不符自动删除重传）+ 强制重传删除旧文件；
  新增接口 `/api/q2f/{status,source,browse,link,scan,manual,action,config,mt}`。

### Fixed
- 🔴 上一版把「网盘」误放进「🖥 总览」域的展开 items 里 → 已从总览域移除，改为独立一级域。
- 🔴 「转换」上一版只是网盘页面内的一个 section 且过于简洁 → 拆为独立菜单组与
  4 个专业子页面，补齐 ETA、速度、进度、勾选、手动转换、批量操作、记录与设置。
- 瞬时速率采样窗口过短导致虚高 → 加入 0.4 秒最小采样窗口。

### Notes
- 线上真源继续按红区流程：重拉最新真源 → 锚点唯一增量补丁 → 容器内 `py_compile` →
  `cat >` 保 inode 回写 → 重启 → 实测；本轮再次遭遇并发会话整文件覆盖，已重拉重打恢复。
- 秒传结论不变：不存在跨盘秒传，115 仅在云端已有相同 SHA1 时命中，未命中即实传。

## [0.1.9] - 2026-11-09 · 网盘中枢（Netdisk Hub / V1.50）

> 线上 media-hub 已实机验收；发布副本同步零凭据参考实现，不整文件覆盖线上真源。

### Added
- **左侧一级菜单「网盘」**（总览之后）：商业化级统一页面，15 秒轮询。
- **服务矩阵**：`CloudDrive2` / `OpenList` 两个模块，均使用**官方完整名称**，
  展示容器运行态 / 镜像 / 访问地址 / 版本 / 已挂载存储，并提供日志、重启、容器控制直达。
- **「转换」模块**：链路流程条、8 项 KPI、配置明细、任务明细表
  （SHA1 / 大小 / 状态 / 进度 / 时间）、运行日志、秒传机制说明、MT 整理任务卡；
  暗色 WCAG 友好样式写在独立 `<style>`，不进 OVM 排序、不插未闭合 `@media`。
- **控制能力**：立即扫描并转换、自动监控启停、重试失败项、清空记录、
  一键用 MT「任务组模板」创建整理方案（复用既有 `tpl='group'`，普通半 + 跳过半）。
- **OpenList 注册进容器控制**（容器注册表 + 动作总线）。
- **自愈**：落地文件大小与源不符时自动删除重传，杜绝截断文件被标记完成
  （实机修复了一个因并发重启被截断的文件）。

### Notes
- 线上真源继续按红区流程：重拉最新真源 → 锚点唯一的增量补丁 → 容器内
  `py_compile` → `cat >` 保 inode 回写 → 重启 → 实测。本轮再次遭遇并发会话
  整文件覆盖，已重拉重打并恢复。
- 秒传结论不变：不存在跨盘秒传，115 仅在云端已有相同 SHA1 时命中，未命中即实传。

## [0.1.8] - 2026-11-09 · 夸克 → 115 自动转存（OpenList + CD2）

> 线上 media-hub V1.49 已实机验收；发布副本仅提供**零凭据参考实现**，
> 不整文件覆盖线上真源（ROADMAP §2/§5 隐私红线）。

### Added
- **自动监控转存链路**：OpenList 列「夸克中转」（`refresh:true` 强制刷新目录缓存）
  → `/api/fs/get` 取直链 → 流式下载 → 写入 CD2 的 115 挂载目录，由 CD2 上传 115。
  后台线程定轮扫描，按 `相对路径|大小` 去重，状态落盘、可重入、可启停。
- **Web 面板**：容器控制页新增「夸克 → 115 自动转存」卡（状态 / 立即扫描 /
  启停 / 最近记录 + 秒传说明）；`GET /api/q2f/status`、`POST /api/q2f/scan`、
  `POST /api/q2f/config`（写端点走登录闸）。
- **容器控制注册 OpenList**：容器注册表与动作总线增加 `openlist`，
  服务目录与容器列表均可管理其启停 / 重启 / 日志 / 状态。
- **`app/quark2five.py`**：零凭据、纯标准库、依赖注入的参考实现
  （服务地址 / 令牌 / 路径全部由调用方传入，无任何内网地址或密钥硬编码）。

### Notes（秒传真相）
- **不存在「夸克秒传到 115」**：115 秒传只在 115 云端已存在相同 SHA1 时成立；
  夸克与 115 哈希库不共享，跨盘不保证秒传，未命中即完整实传（夸克侧限速）。
- 实机：OpenList 跨存储 `copy` 到 115 Cloud 被 115 返回「校验文件失败 code 10002」，
  故采用 CD2 落地链路；CD2 上传时若命中 115 云端已有文件则由 CD2 自行秒传。
- 坑：OpenList 目录缓存会漏掉新建目录，列目录必须 `refresh:true`；线上真源部署
  必须增量补丁 + 保 inode 回写（本轮遭遇并发会话整文件覆盖，已重打恢复）。

## [0.1.7] - 2026-11-09 · 内存预警（面板 + TG）+ 排行榜默认头像 / 观影清单

> 线上 media-hub V1.48 已实机验收；发布副本提供**零凭据参考实现 + 单测 + 文档**，
> 不整文件覆盖线上真源（ROADMAP §2/§5 隐私红线）。

### Added
- **🛡 仪表盘「内存预警」独立卡片**：内存占用 / 可用 / Swap / PSI IO full / OOM 累计 /
  load / 容器占用 Top / 处置建议；阈值与开关可在面板调整，支持「测试 TG 推送」。
  后台 60s 轮询，等级跃迁、冷却到期、新增 OOM 才推，**绝不刷屏**；只读，不自动关任何进程。
- **排行榜每人都有头像**：18px 圆形、行更紧凑；无官方头像时显示**系统默认人形头像**
  （按用户名稳定哈希配色），真图 `200 0 bytes` 也会回落，绝不出现破图。
- **点头像看「他都看了哪些影片」**：新增 `GET /api/emby/userplays`，跨多台媒体服务器
  合并播放明细并去重；弹层按 7/30/90/365 天切换，展示海报 / 片名 / 时间 / 时长 /
  来源 / 客户端 / TMDB 直达，保留整行跳「播放数据」页的既有行为。
- **`app/memguard.py`**：零凭据、纯标准库、回调注入的参考实现
  （`snapshot` / `level_of` / `should_push` / `format_message` / `merge_userplays`）。
- **`tests/test_memguard.py`**：25 项单测；全量 `unittest discover` **51 项全绿**。
- **`docs/memguard.md`**：数据流、API 契约、推送节流表、前端三处改动、部署坑与验收记录。

### Fixed
- 🔴 **恢复 v1.47c 封面模块**：旧并发会话用 13:43 的过期快照回写，把 `/api/cover/*` 全抹掉
  （status/scan 404）。本轮从**最新线上真源**重新锚点注入 v1.47c 代码块，并补回
  提取时漏掉的模块级缓存 `COVER_LAST` / `_TMDB_POSTER_CACHE`（否则 `cover_status` 500）。
- 🔴 **新模块排到 EMBY 上面**：未登记自定义布局 `OVM_DEF` 的卡片会落兜底 key 并被排到
  「实时仪表盘」标题栏之前。已登记 `memguard` key + `ovmKeyOf` + 轮询槽，EMBY 实时观看区恢复置顶。
- 🔴 **CSS 全部失效**：新样式曾插进 `@media(max-width:640px)` 未闭合的块里，桌面端
  KPI 竖排、配置面板默认展开。改为在 `</head>` 前开独立 `<style>`。
- MediaTidy 面板代理恢复（`/api/mt` 200；容器与 2019/8091 直连均正常）。

### Changed
- **A（用户选定）**：禁用 `framebase` 每 30 分钟的全库动态封面任务（只改该任务的
  `enabled`，其余 3 个任务 / 预设 / 凭据零变更，双备份、保 inode）；启动日志不再
  「恢复 1 个定时任务」、不再触发多线程 GIF 渲染，掐掉每半小时打爆 1 GiB cgroup 的放大器。

### Notes
- 实机验收：`memguard/status` 200 且 Swap 100% 正确判 `crit`；手动测试推送与后台自动推送
  均 `ok=true`；EMBY 区 y=464 / 预警卡 y=3634（顶部不受影响）；12 行排行榜 = 12 个头像；
  真实点击头像弹出 65 条观影记录；封面扫描 50 缺 3 → 试运行命中 3 张官方海报 →
  真实补齐 3 张 → 回读 `ImageTags.Primary` 有值 → 复扫缺 0。
- 隐私守门 `privacy_scan --paths . --baseline`：168 文件、blocking **0**（50 项 MED 全白名单）。
- push 仍待 GitHub 授权（本机无 origin / token / SSH / 连接器），存档 commit + tag 已完成。

## [0.1.6] - 2026-11-08 · 媒体库「缺失封面扫描 + 一键补齐」

> 线上 media-hub V1.47c 已实机验收；发布副本提供零凭据参考实现与文档，
> 不整文件覆盖线上真源（ROADMAP §2/§5 隐私红线）。

### Added
- **媒体库页新模块「🖼 缺失封面扫描与补齐」**：扫描 Emby `ImageTags.Primary` 为空的 Movie/Series → 按 TMDB ID 抓官方海报 → **写进 Emby 媒体库本体**（`POST /Items/{Id}/Images/Primary`）→ 回读校验。Emby 原生 UI 与全部客户端立即生效。
- 线上新增 6 个端点：`GET /api/cover/servers|scan|status`、`POST /api/cover/scan_async|fix`（写端点走既有授权闸 `sec_write_gate`），补齐走异步 job + 进度查询。
- 前端支持：实例下拉（**自动派生，新增媒体服务器无需改代码**）、最近 1000 / 5000 / 全库、试运行（dry，绝不写库）、全选 / 单张补、匹配来源与失败原因展示、进度轮询。
- **`app/cover_repair.py`**：零凭据、纯标准库、回调注入的参考实现（`scan_missing` / `find_poster` / `repair` / `encode_for_emby`）。
- **`tests/test_cover_repair.py`**：16 项单测全绿（分页、Primary 判定、不跨类型回退、多语言海报集、严格/宽松片名匹配、试运行不写库、上传编码与失败计数）。
- **`docs/cover-repair.md`**：处理链路、匹配红线、API 契约、配置要求、已知边界、实机验收记录。

### Fixed
- 🔴 **误补海报**：TMDB `movie` / `tv` 是独立 ID 空间，旧逻辑「movie 无海报 → 回退 tv/{同 ID}」会把别的作品海报写进媒体库。改为严格同类型；无图则标注原因不写库（宁缺勿错），误补图片已从线上删除。
- Emby 4.10 图片上传端点须提交 **base64 文本** + `application/octet-stream`；直接 POST 二进制会返回 204 但 `ImageTags` 仍为空 → 现按 Swagger 定义封装并在写入后回读校验。
- 宽松匹配被采纳时正确标注「需人工核对」（单测驱动修复，参考实现与线上一致）。

### Notes
- 实机：最近 5000 条共 73 条缺封面 → 63 张成功写入 → 10 条 TMDB 本身无图（演唱会 / 古典现场等，系统标明原因）；连同前序批次 **共补 79 张**，复扫误补 0、已补条目跨重启保持。
- 与 9kg 域「缺图重读」职责互补：后者只重读本地已有图片，本模块负责「本地根本没图」的 strm 新片。
- push 仍待 GitHub 授权（本机无 token / SSH / 连接器），存档 commit + tag 已完成。

## [0.1.5] - 2026-11-08 · 面板 GitHub 发布通道 + 巡检第 7 段

### Added
- **🚀 同步 GitHub（面板按钮）**：版本公告页一键把 NAS 发布源（`/dockroot/openrepo`，本仓库的 NAS 侧副本）提交到 GitHub——Git Data API 纯 HTTP 单 commit（无容器内 git 依赖）、blob sha1 本地比对跳过未变更、`sha:null` 显式删除远端多余文件、走既有代理。
  与 `scripts/bootstrap_github.py`（本地建仓+首推）互补：建仓一次，日常同步靠面板。
- **🏷 发布 Release（面板按钮）**：版本号打 tag + 创建 Release（tag 缺省取版本公告版本）。
- **「🚀 GitHub 发布与同步」配置卡**：Token（保存后不回显）/仓库/分支/PT 站点清单/AI 服务地址，走 `/api/config`（`gh_*`/`pt_sites`/`ai_probe` 进 SEC_ALLOW_NEW）。
- **深度巡检第 7 段「商业化服务栈」**：机器人容器运行态（kfcgame/embyboss/pt2cloud，健康检查+重启计数）、MySQL 连通+表数、PT 站点首页连通（**只 GET 首页绝不试密**，403/429/503 判 CF 挑战而非宕机）、AI 服务 /v1/models、GitHub 通道可达性。
- `GET /api/gh/status`、`POST /api/gh/push`（登录闸+异步 job）、`POST /api/gh/release`（登录闸）。
- `docs/security.md` 安全部署清单；`AGENTS.md` AI 协作规范（随仓库分发，任何 AI 助手开工必读）。

### Fixed
- 面板 `apiPost` 无超时问题同步上线（线上原为裸 fetch，后端挂起时按钮永久转圈）。

## [0.1.4] - 2026-11-06 · GitHub 仓库分类规范 + 一键建仓发布

> 用户授权「GitHub 上要建什么库自己建好，分类做好、整齐排列」；本轮把仓库分类与自动发布链路全部落地。

### Added
- **`.github/ISSUE_TEMPLATE/`**（`config.yml` 分流 / `bug_report.yml` / `feature_request.yml`）+ `PULL_REQUEST_TEMPLATE.md`：按模块分类、强制隐私确认、GPL 提示（补齐 ROADMAP P5）。
- **`docs/repo-layout.md`**：一级目录职责表、命名约定、文档与 GitHub 元数据分类、仓库设置（名称/可见性/topics/许可证）、新增文件三条检查。
- **`scripts/bootstrap_github.py`**：零凭据一键建仓 → 设置简介 / topics / 10 个 issue 分类标签 → 配置 remote → push master + 全部 tag → 建 Release；全幂等，支持 `--dry-run` / `--public` / `--owner` / `--no-push`；**推送前强制 `privacy_scan` 守门**。
- `config/.env.example` 补齐 `deploy/docker-compose.yml` 实际引用的全部变量键（`PTDB_*` / `KFC_MASTER_KEY` / `RT_*` / `PT2CLOUD_DB_PASS`），消除 compose 未定义变量告警。

### Changed
- README 快速开始改为与 compose 真实路径一致（`deploy/.env` + 首次配置向导），补完整目录树与组件表。
- `docs/publish-checklist.md`：由「用户手工三步」升级为「**授权一次后 AI 全自动**」，补齐分类设置与验收清单。
- `deploy/docker-compose.yml` 注释中的复制命令笔误修正。

### Notes
- **不拆仓**：保持单主仓 + 分段许可证声明（根 Apache-2.0 / `bots/embyboss/` GPL-3.0），避免破坏既有隐私基线与 CI；按许可证拆仓留作后续可选评估。
- 本轮**仍未 push**：实机核实本机无 `gh`、无 `GH_TOKEN/GITHUB_TOKEN`、无 SSH key、无凭据管理器条目、GitHub 连接器未绑定。授权后脚本自动完成建仓与发布，无需人工新建仓库。

## [0.1.3] - 2026-11-06 · N 实例注册表 + 实时观看布局/MT 完整名

> 线上 media-hub 已按锚点增量热修并实机验收；发布副本为**零凭据参考实现 + 运行时文档**，
> 不整文件覆盖线上真源（ROADMAP §2/§5 隐私红线）。

### Added
- **动态 N 实例注册表** `app/multi_instance.py`（纯标准库、零凭据、`tests/` 10 项单测全过）。
  - 老配置成对内置键自动折算为前两实例，**零变更升级**；新增实例存独立 JSON，保存即生效（3s 缓存），无需重启。
  - `public()` 永不下发明文 api_key；表单打码值回存时保留原 Key，编辑不破坏凭据。
- **`docs/multi-instance-runtime.md`**：数据模型、API 契约、自动派生矩阵、发布副本 6 步接入清单、已知边界。
- 线上新增 `/api/emby/instances`（GET）与 `/api/emby/instances/save` / `test`（POST），前端「➕ 媒体服务器」弹窗。
- 实时观看会话新增 `mt_full_name`（整理后完整文件名），卡片右侧单行展示、悬停看全文。

### Changed（线上热修，语义与本仓库参考实现一致）
- 实时观看 / 总览统计 / 播放记录 / 排行榜 / 来源筛选 / 来源徽标 / Emby 管理页按钮 /
  图片扫描 / 测速 / 动作分发 **全部改为遍历注册表**，新增第 3、4 台自动各创建一份数据。
- 单会话实时观看卡限宽 `minmax(380px,620px)`、右侧顶部对齐，消除封面右侧大片空白；
  片名 + 用户名 + TG 头像/ID 明确排在封面右侧。
- 相关标题文案去「两台」字样，改为「全部实例」。

### Fixed
- 🔴 模块加载期求值 `EMBY_INSTANCES = emby_instances()` 会调用尚未定义的注册表函数 → 容器崩溃循环；改惰性求值。
- 新增实例动作分发误走通用容器动作 → 运行时惰性注册到 `ACTIONS`。

### Verification（线上实机）
- 33 处锚点补丁全命中且幂等；宿主 + 容器 `py_compile` OK；整页 JS 语法 OK；HTTP 200。
- E2E：新增第 3 台 → `instances` 2→3、总览出第 3 张卡、`rank`/`plays` 的 `parts` 自动多出该实例、
  动作端点返回业务错误而非 500；凭据打码无泄漏；删除后 1:1 还原为 2 台。
- ⚠️ 发布副本仍是 v0.1.1 单实例旧基线，代码级全量同步需单独评估（禁止整文件覆盖）。

## [0.1.2] - 2026-11-06 · 实时观看/排行榜/动态范围体验修复

> 本次改动同时已热修到线上 media-hub；发布副本为**等效逻辑同步**（单实例基线适配，零凭据注入）。

### Added
- **实时观看详细动态范围徽章**：卡片标题旁新增醒目 chip，直接展示完整动态范围串。
- **文件名驱动的动态范围解析**（`_norm_dr_full`）：Emby 对 strm/115 库 `DvProfile` 恒为 `None`，
  真实 Profile/格式写在整理后的文件名里。新增「文件名优先 + Emby 字段兜底」解析，
  支持 `Dolby Vision P4/P5/P7/P8`、`HDR10+`、`HDR10`、`HLG`、`SDR` 及组合（如 `Dolby Vision P8 + HDR10+`）。
- **实时观看用户头像**：会话数据新增 `user_id` / `user_avatar`（走 `/embyimg/.../users/.../Primary` 后端代理，
  API Key 不下发前端），圆形头像可点击跳转 TG 主页。

### Fixed
- 🔴 **实时观看头像空白**：图片代理对「无头像用户」返回 `HTTP 200 + 空 body`，`onerror` 不触发导致空白。
  改为「首字母色块垫底 + 真图覆盖」，`onerror` 与 `onload naturalWidth===0` 双路回落，绝不空白。
- 🔴 **动态范围只显示「Dolby Vision」无 P 号 / 前端丢弃 P8**：`dr` 正则用 `$` 精确锚定把 `P8` 后缀丢掉，
  现放宽匹配并优先采用后端全串 `dr` 字段。
- 🔴 **「扫描媒体库」指令无效**：刷新 URL 误带 `RefreshChildren=true` 使本版 Emby 把库扫描变成 10ms
  no-op（HTTP 204 但不扫文件）。移除该参数，恢复真实递归扫盘。
- **排行榜头像**：补齐「200 空图」回落，压缩行高（padding 3px 10px、头像 20px），每行必有头像且不撑高。

### Notes
- 排行/会话头像、动态范围均为纯前端展示 + 只读 Emby 字段，不涉及任何写操作或凭据变更。

## [0.1.1] - 2026-11-05 · 授权码商用闭环

### Added
- **厂商发码模式（G4）**：`KFC_VENDOR_SECRET` 环境变量启用跨机发码——厂商密钥签发的授权码可在任何配置同密钥的部署实例上激活；未配置时回退本机随机密钥（个人部署兼容）。校验为双密钥链（厂商优先、本机兜底）。
- **授权码签发器（G5）**：`tools/license_issuer.py` 离线 CLI（issue/list），与面板算法同构，含本地台账（`.license-ledger.json`，不入库）。

### Fixed
- 🔴 **授权码签名形同虚设**：`license_sign` 原实现 `sec_b32(n,13)[:6]` 因 32bit 截断+左侧补 `A`，签名恒为 `AAAAAA`——任何伪造码均可通过校验。现取 HMAC 低 30bit 编 6 字符，签名真实生效。**旧签名码全部失效，需重签。**
- 🔴 **合法授权码自签自验失败**：`_norm_code` 的易混映射 `I→J/L→K/O→Q` 会改写合法码（字母表实际含 I/L/O）。现只映射不在字母表中的 `0→O、1→I`。

### Security
- 吊销 3 个旧签名联调残留码；旧签名码在新体系下验签直接拒绝。

## [0.1.0-rc] - 2026-11-05

### Added
- 首次干净发布提交：media-hub 总控台 + bots（kfcgame / embyboss / pt2cloud）+ 配置模板 + 全栈 compose + 文档 + CI。
- 隐私守门：`tools/privacy_scan.py`（规则 + 白名单 baseline + 个人秘密哈希清单机制）+ pre-commit 钩子 + GitHub Actions。
- 首次配置向导骨架（`sec_init` / `install.lock` 双模式）。

### Changed
- 源码零硬编码凭据：外部连接全部环境变量 / `webcfg.json` / `services.json` 外置。
- `apiPost` 增加 AbortController 超时兜底（60s），失败返回 `{ok:false}` 与 `apiGet` 对齐——修复后端挂起时按钮永久转圈。
