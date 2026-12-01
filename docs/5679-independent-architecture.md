# 5679 独立架构 · 实施方案与工作量评估

> 日期：2026-12-01　用户指令：执行 B 方案，但 5679 必须**完全独立**——不代理 5678、关掉或删除 5678 后 5679 照常工作、功能与 5678 一模一样。

---

## 一、客观现实：需要搬迁的能力（实测统计）

| 项目 | 数量 | 来源 |
|---|---|---|
| 后端 API 业务域 | **73 个** | app.py 路径统计（emby/qb/mt/pt/ka/bot/docker/auth…） |
| 前端调用的 API 路径 | **218 个** | index.html 引用统计 |
| 后端总 API 路径 | **450 个** | 上一轮审计 |
| 守护线程 | **49 个** | q2f 下载 / PT 保号 / MT 整理 / 订阅同步 / TMDB 监控… |
| SQLite 表 | 15 内置 + 外部 Emby library.db / MT db | 上一轮审计 |
| 外部集成 | Emby/qB/MP/MT/CD2/OpenList/115/TMDB/TG/PT/M-Team | 上一轮审计 |
| Python 代码量 | 约 3.8 万行 | app.py |

**结论**：把 5678 的 100% 功能用 Go 重写为完全独立系统，等同于重新实现整个项目。这不是一次会话能完成的工作量，而是一个持续数周的工程。

---

## 二、三种可行路径对比

| 路径 | 5679 是否独立 | 功能 100% | 工作量 | 风险 |
|---|---|---|---|---|
| **A. 反向代理 5678** | ❌ 不独立（关 5678 即失效） | ✅ 立即 | 小时级 | 低（已否决，用户要求独立） |
| **B. Go 全量重写** | ✅ 完全独立 | ✅ 最终 | **数周**（73 域 × 迁移+测试） | 高（业务细节多） |
| **C. Python 代码复制为独立实例** | ✅ 完全独立 | ✅ 立即 | 小时级 | 中（双份代码维护，非新架构） |
| **D. 渐进式 Go 迁移（推荐）** | ✅ 最终独立 | ✅ 逐步 | 分阶段 | 低（每阶段可回滚） |

---

## 三、推荐方案 D：渐进式独立迁移

### 阶段 0：并行独立实例（立即，小时级）
- 把现有 Python 后端 + 前端**完整复制**到独立目录 `/vol1/1000/docker/media-hub-v2/`
- 独立数据库、独立配置、独立容器、监听 **5679**
- 验证：关闭 5678 容器后，5679 全部功能正常 → **立即满足"完全独立"**
- 这是保底交付：你随时可以只用 5679，删掉 5678 不受影响

### 阶段 1：Go 骨架 + 前端 Vue 壳（本轮可开始）
- 建 `media-hub-v2/backend`（Go/Gin）+ `frontend`（Vue3/Vite）
- Go 先实现：健康检查、静态托管、WebSocket 基础
- Vue 先实现：总览页框架 + 实时观看组件（复用 v5.5 的品牌图标/进度条动效）
- 监听 5679，与 5678 完全隔离

### 阶段 2：按业务域逐个迁移（持续）
- 优先级：emby（实时观看/服务器）→ host/docker（容器管理）→ wallpaper（壁纸）→ theme（主题）→ auth（认证）→ 其余 67 域
- 每迁移一个域，Go 侧实现等价 API，前端 Vue 组件切换调用
- 每阶段 CDP 实测 + 保留回滚

### 阶段 3：守护线程迁移 + 数据迁移
- 49 个守护线程逐个改为 Go goroutine
- SQLite 表结构迁移（modernc.org/sqlite）
- 凭据零变更：从原配置只读迁移，绝不重置

### 阶段 4：切换与清理
- 全部 73 域验收通过后，5679 成为主系统
- 5678 保留存档不删除（可回滚）

---

## 四、本轮执行范围（需用户确认）

由于环境未安装 Go（本地 `go: command not found`），且全量重写工作量巨大，本轮建议：

1. **立即执行阶段 0**：复制独立实例到 5679，达成"完全独立、关 5678 不影响"的硬性要求
2. **同时搭建阶段 1 的 Go+Vue 项目骨架代码**（不部署，先落地代码结构）
3. 后续会话逐阶段迁移

请确认是否按此执行。

---

## 五、阶段 0 已完成（2026-12-01 实测）

| 项目 | 实现 | 验证 |
|---|---|---|
| 独立目录 | `/vol1/1000/docker/media-hub-v2/` | 独立 app.py/index.html/static/data |
| 独立容器 | `media-hub-v2`，镜像 `media-hub-v2:local` | Up healthy |
| 独立端口 | **5679**（`PORT=5679`） | 0.0.0.0:5679→5679/tcp |
| 独立配置 | `./data/webcfg.json`（从 5678 复制，凭据零变更） | MT_CFG=/data/webcfg.json |
| 独立 compose | 对 5678 目录**零引用**（grep=0） | 删 5678 文件夹不影响 |
| 视觉同步 | 继承 v5.5 品牌图标 + v5.4 进度条动效 | CDP: icons=2, ld-progmeta 存在 |

**独立性硬验证**：
- 停掉 5678 容器 → 5679 `/api/emby/servers` 仍返回 2 台实例 ✅ → 5678 已恢复
- CDP：0 JS 异常、viewLen=15451、ldWrap=1 ✅

**共享基础设施说明**（非 5678 专属，是其他服务的数据）：
- `/CloudNAS`（115 网盘挂载）、`/var/run/docker.sock`（Docker 管理）、`/dockroot`（容器目录）、`/cd2config`（CD2 配置）、`/ptdownloads`（PT 下载盘）
- 这些必须共享，否则无法实现"功能一模一样"（管理容器、看媒体库）

**当前状态**：5679 = 5678 的完整独立副本（Python 架构）。Go+Vue 新架构（阶段 1-4）待后续迁移。

---

## 六、阶段 1 完成（2026-12-01）：Go + Vue 3 骨架已运行

| 项目 | 实现 | 验证 |
|---|---|---|
| 后端 | Go 1.22 + Gin，`/healthz`、`/api/v2/status`、`/api/healthz`、WebSocket `/ws` 心跳 | HTTP 200，JSON 正确 |
| 前端 | Vue 3 + TypeScript + Pinia + Vite，单页总览壳 + 主题 store | CDP 0 异常，appLen=994 |
| 构建 | Docker 多阶段（node:20 构建前端 → golang:1.22 编译+embed → golang 运行） | `media-hub-v2-go:local` Built |
| 静态资源 | `go:embed dist/*`，前端 JS/CSS 嵌入单二进制 | `./assets/index-Rn312PfL.js` |
| 端口 | 容器内 5679，宿主映射 **5680**（避免与阶段 0 的 5679 冲突） | 0.0.0.0:5680→5679 |
| 独立性 | 不调用 5678/5679 任何 API；NoRoute 由 embed 前端兜底 | 无 proxy 代码 |

**构建踩坑（已解决）**：
1. fnnas 镜像源 401 → 用 `docker.io/library/xxx` 全名 + 手动 pull
2. vue-tsc 1.8 与 TS5.3 不兼容 → 升级 2.0.29
3. tsconfig 缺 baseUrl → 加 `"baseUrl": "."`
4. go.mod 模块路径错（`go-sql-driver/mysql` 缺 github.com）→ 精简为实际 3 依赖
5. `RouterGroup.NoRoute` 不存在 → 删除 catch-all
6. fnOS 地址池耗尽 → `network_mode: bridge`
7. `proxy.golang.org` 超时 → `GOPROXY=https://goproxy.cn,direct`
8. alpine apk 源被墙 → 运行阶段直接用 golang 镜像

**当前三个实例并存**：
- 5678：原 Python media-hub（v5.5.0）
- 5679：Python 独立副本 media-hub-v2（阶段 0，功能 100%）
- 5680：Go+Vue 骨架 media-hub-v2-go（阶段 1，骨架）

**下一步（阶段 2）**：按业务域逐个迁移 73 个域到 Go，前端 Vue 组件逐个替换。

---

## 七、阶段 2 第一批完成（2026-12-01）：5680 实时观看可用

| 能力 | Go 后端实现 | 前端 Vue |
|---|---|---|
| Emby 服务器统计 | `/api/v2/emby/servers` — 直连 Emby `/System/Info`+`/Items/Counts`+`/Users/Query`+`/Sessions` | KFC/KFC2 玻璃数据卡（2×2 数字+容器内存） |
| Emby 会话 | `/api/v2/emby/sessions` — 直连 `/Sessions?ActiveWithinSeconds=600` | 会话卡：剧名/徽标/进度条/百分比/剩余/播放器品牌图标/用户名 |
| 容器资源 | `/api/v2/container/resource` — Docker Engine API over unix socket | 实例卡内存% / MB |
| 实时刷新 | 前端每秒 load（等价 5678 的 ldTick） | CDP 实测 3 秒间隔时间递增 ✅ |

**实测数据**：KFC 129 用户/2 播放中/68778 电影/16364 剧集/750713 集/版本 4.10.2.0；KFC2 9/0/11780/34/3019。与 5678 完全一致。

**独立性**：Go 后端直接读挂载的 webcfg.json（Emby 凭据不进代码），直连 Emby/Docker，**零调用 5678/5679**。

**构建新增 4 坑**：embyGet 返回类型（map→interface）/`strconv` 未用 import/Emby 4.10 的 System/Info.ItemCounts 为空（改 `/Items/Counts`）/配置端口字符串拼接。均已解决。

**CDP 验证**：0 异常、appLen=4152、sessions=2、insts=2、进度条每秒变化、截图确认。
