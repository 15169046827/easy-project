# EasyProject 对 GP-ARCH-001 v2.2 的确认与需求清单

> **文档性质**：EasyProject 工作区（产品经理角色）提交给最高统筹任务的**输入材料**：确认、异议、需求、约束与风险。**本文不是部署方案**，不包含服务器架构、迁移步骤或执行命令。
>
> **权威来源**：思源文档 `GP-ARCH-001`（`LeSpace/Ym_Li/记事/灵光一闪/全局架构与迁移统筹方案`，文档 ID `20261227154231-btb261h`，当前版本 **v2.2**，2026-12-27）。本工作区对该文档**只读**，不得直接修改；本文提出的调整诉求一律以“需求清单（第 7 章 REQ）”形式提交，待统筹侧升版发布后再按新版执行。
>
> **结论口径**：本文已于 2026-12-30 按 `GP-ARCH-001` **v2.2** 重新核对；v2.0→v2.1 完成 M0，v2.1→v2.2 仅做文档源清理，服务器架构、资源预算、红线与里程碑未变。凡本文与思源当前有效版冲突，一律以当前有效版为准；本文只标注“与项目实际不符/需澄清”的条目，并给出依据；REQ-05 已由 v2.1 M0 事实关闭，其余 13 条 REQ 仍待统筹回执。

## 0. 文档控制

| 字段 | 内容 |
|---|---|
| 文档编号 | `EP-REQ-GPARCH-001-v2.2-01`（承接 `EP-REQ-GPARCH-001-v2.0-01`） |
| 版本 / 日期 | v1.1 / 2026-12-30 |
| 编制角色 | EasyProject 产品经理（需求/约束/风险；不负责服务器架构与部署） |
| 上游文档 | `GP-ARCH-001` v2.2（2026-12-27），唯一服务器侧权威 |
| 仓库基线 | `E:\Project\easy-project`；分支 `codex/audit-release-20261006-api`；`e637121d2367954c23cfddb95e43579620faa910` + 路径迁移提交 `0167c022110e03d8999af344efca15c9cdf2f25f`（2026-12-30）；本轮无代码改动 |
| 产品事实版本 | 应用 0.1.2；账号 schema3 / 业务 schema8；本地与远端各 23 个 MCP 工具；交接规则 1.25 |
| 交接依据 | `docs/handoff/HANDOFF_READY.md`、`README.md`、`RULES.md`、`ARCHITECTURE.md`、`CURRENT_STATE.md`；`docs/RELEASING.md` |
| 结论总览 | 6 项裁决结论不变：**3 项确认（D-3/D-4/D-6）、2 项条件确认（D-1/D-2）、1 项部分异议（D-5）**；M0 已关闭；M1 `nginx-loopback` 仍为下一步开发项；**REQ-05 关闭，其余 13 条 REQ 与 17 条风险（R-01…R-17）待统筹回执**；截至 2026-12-30 思源检索未发现统筹回执 |
| 收录与同步 | 本文件已重命名并按 v2.2 更新，随本次文档提交推送；项目文档平台为**思源**（`LeSpace/Ym_Li/记事/灵光一闪/EasyProject｜项目定义与路线图`）；交接副本及项目根文档已同步本次核对 |
| WACAS | 未定义/待确认。本轮实际适用：仓库 `AGENTS.md` + `docs/handoff` 长期规则；未执行任何代码变更、服务器操作或部署 |

## 1. 核对范围与方法（全部只读）

| 证据来源 | 核对内容 | 结果 |
|---|---|---|
| `GP-ARCH-001` v2.2 全文（约 810 行；含 §2.4 M0 基线、v2.2 修订记录） | 3.1/3.5 资源、4.1–4.4 共存与否决、第 5 章端口、第 6 章备份、第 9 章风险、M1/M3/M4/M6、第 11 章 `TRUSTED_PROXY`（实际即 8.1 注） | 已逐条比对，见 1.1/2/5 章 |
| `GP-ARCH-001` v2.0→v2.2 修订记录与 §2.4 | M0 完成情况、v2.2 文档源清理范围 | 仅 M0（v2.1）与文档源清理（v2.2）；架构/预算/红线/里程碑未改 |
| 项目根目录清单 + `docs/handoff/*` | Codex 交接手册与当前状态 | 交接入口为 `HANDOFF_READY.md`（README 已声明“当前唯一接手入口”） |
| `server/src/rate_limit.rs`、`server/src/http.rs`、`server/src/main.rs`、`server/src/workspace.rs`、`server/src/storage_budget.rs` | 反代策略、限流分桶、回环绑定、写前预算、备份动作 | 与 v2.2 第 8 章基本一致；两处需细化（见 2.2/2.3） |
| `server/deploy/*`（unit、timer、`safety@`、`STORAGE_BUDGET.md`、`TRUSTED_PROXY.md`） | 现网单元、预算、定时任务、代理说明 | 现网 512M / 部署文档仍 8GiB / `tailscale-loopback`；v2.2 目标 384M / 6GiB |
| `server/ops/safety.py` + `ops/README.md` | 备份实现、保留、容量预留、无站外通知 | 全量 DB 复制、不压缩、不自动清理 |
| `src-tauri/src/services/data_service.rs`、`calendar_service.rs`、`src/api/remote.js`、`src-tauri/tauri.conf.json`、`dist/` | 快照行为、ICS 出站、桌面 origin/CSP、首屏体积 | 见 R-01/R-03/R-10 与 2.7 |
| `.github/workflows/server.yml`、`docs/RELEASING.md` | Linux 产物构建位置、发布与签名状态 | 见 2.6（与“Windows 构建”表述不符） |
| 思源 `LeSpace/Ym_Li/记事/灵光一闪/EasyProject｜项目定义与路线图` | 产品定位、P0–P2 范围、长期方向；检索统筹回执 | 部署相关表述为“P2 云同步/多端”与“服务端已存在”；未发现与 v2.2 冲突的部署裁决；未检索到 REQ/统筹回执 |
| `docs/FUNNEL_PUBLIC_ACCESS_CHECKPOINT.md`、`CURRENT_STATE.md` | 现网真实入口与数据规模（3 账号 / schema3+8） | Funnel 443→`127.0.0.1:8080` 仍开放；见 R-11 |

**本轮明确未核实（不臆测）**：本项目未连接 home-host，未执行任何远端命令；2.1–2.5 引用的现网数值（含 M0 基线）来自统筹侧 `GP-ARCH-001` v2.2 §2.4 的只读采集记录，不是本项目独立复测；真实数据体积与 RSS 曲线、Ubuntu 26.04 的 systemd 版本与 glibc 兼容、Ubuntu 官方源是否提供 Nginx brotli 模块、Let’s Encrypt 签发/续期实测、备案/域名现状、云端实际磁盘可用量，仍需在 M2/M4/M6 实测。

### 1.1 v2.0 → v2.2 对齐结论（2026-12-30）

- **v2.1（2026-12-27）完成并关闭 M0（§2.4）**：home-host 实测为 **Ubuntu 22.04.4 LTS 物理机**（内核 5.15.0-208-generic，systemd 249，Python 3.10.12，4C/7829 MiB/98G，已用 28G），不使用 Ubuntu 24.04 虚拟机；系统 unit `easyproject.service` enabled+active，用户 unit disabled/inactive 且 `Linger=yes`；`MemoryMax=512M`、`MemoryHigh=infinity`、`TasksMax=128`，当前 RSS≈6.2 MiB（cgroup 7.5 MiB）；`/api/health`→200、`/health`→404；Funnel 443→`127.0.0.1:8080` 仍开放；备份/健康 timer 均 active；`/var/lib/easyproject-staging`、`/opt/easyproject-staging` 尚不存在；M0 root700 副本 sha256 为 `0e7b8fdf2caea49d1cd2501a5cc003767f57a17136005bd52503c3f16b89d589`。据此 **REQ-05 关闭**，并以 v2.2 的 22.04 本地预演 / 26.04 云上验收分界为准。
- **v2.2（2026-12-27）文档源清理**：移除本地 `E:\Project\summary` 草稿；§6.1 L3 异地拉取位置改为 `E:\Project\backups\<YYYYMMDD>\`；明确思源 `GP-ARCH-001` 为唯一有效文档。未改服务器架构、内存/磁盘预算、红线与里程碑。
- **对产品清单的影响**：D-1…D-6 结论不变；M0 为 R-15 提供现网实际基线，但不替代云端 2C2G/26.04 的 M2/M4 实测；R-02/REQ-06、R-03/REQ-02/03、R-09/REQ-04、R-11/REQ-10 及 REQ-01/07/08/09/11/12/13/14 仍未获统筹书面处理。
- **补充观察（不新增 REQ）**：v2.2 §2.1 表格仍描述“`E:\Project` 下实际只存在 `Project`（EasyProject）与 `watch-app`”，与本机 2026-12-28 已迁至 `E:\Project\easy-project` 且 `E:\Project` 存在多个目录的现状不符；属于上游文档现状描述滞后，建议下次升版顺带更新，不影响部署裁决或 M4 放行。

## 2. 逐项裁决确认

### 2.1 总表

| 编号 | 既定裁决 | 项目结论 | 关键条件 / 异议 |
|---|---|---|---|
| D-1 | `MemoryMax` 512M → **384M** | **条件确认** | 仅在云上/Stage B 生效；home-host 生产保持现有 512M；M0 实测 RSS≈6.2 MiB（cgroup 7.5 MiB，2026-12-27）不替代 Stage B；需实测 `memory.events high` 与 RSS 峰值；备份作业内存口径需统一（REQ-01） |
| D-2 | 数据总池 8 GiB → **6 GiB**（`EASYPROJECT_DATA_BUDGET_BYTES=6442450944`） | **条件确认** | 6 GiB 本身够用（3 账号最坏 1.5 GiB；M0 实测 `/var/lib` <0.3 GB、`/var/backups` <0.2 GB），但**必须先解决 Web 快照无上限增长**与 L2 保留容量，否则会提前触发 507（REQ-02/REQ-03） |
| D-3 | 云上 **Nginx 唯一入口 80/443**，server 绑 `127.0.0.1:8080` | **确认** | 代码已强制回环（`main.rs:57-59`）；Nginx 侧还需固定 XFF/Host 头与缓存策略（第 3 章、REQ-13） |
| D-4 | home-host 预演 = **8088 + 独立数据目录** | **确认** | M0 已确认系统 unit active、用户 unit disabled/inactive、staging 目录尚不存在；需同时独立 unit 名、独立 release 目录；桌面端**不得**指向预演实例（CSP/origin 硬编码，见 R-01） |
| D-5 | 构建在 **Windows 本地**完成，只上传产物 + sha256；服务器不装构建链、不构建 | **部分异议** | 前端/桌面成立；**Linux server 二进制当前由 GitHub Actions ubuntu-22.04 + Rust 1.90 构建**（`.github/workflows/server.yml`），Windows 无既有可复现的 Linux 交叉链（REQ-04） |
| D-6 | 桌面安装包一律 **GitHub Releases**，服务器只挂外链 | **确认** | 现网已按此执行；但当前 Windows 包**未签名**、正式发布验收未通过，对外须同时披露（2.7） |

### 2.2 D-1：`MemoryMax` 384M（条件确认）

**项目实际证据**

- 现网系统 unit 写 `MemoryMax=512M`（`server/deploy/easyproject-system.service:31`）；v2.2 3.1 也确认“现有 unit 写 512M”。M0 §2.4 进一步确认现网 `MemoryMax=512M`、`MemoryHigh=infinity`、`TasksMax=128`、无 `CPUQuota`/`AllowedCPUs`，2026-12-27 06:53:34 UTC 启动后 RSS≈6.2 MiB（cgroup 7.5 MiB）、Tasks 5。
- 进程内并发位：密码哈希 **2** 个、业务 **8** 个（`server/src/http.rs:118-119`）；请求体上限 2 MiB（API）、256 KiB（认证）。
- 密码哈希用 `Argon2::default()`（`server/src/auth.rs:48/56`，Argon2id，m=19456 KiB、t=2、p=1），两路并发时仅哈希约 38 MiB，属可接受峰值。
- 外部 ICS 拉取上限 5 MB 文本（`calendar_service.rs:121-125`），会和 8 业务位叠加。
- 运维作业模板写 `MemoryMax=256M`（`server/deploy/easyproject-safety@.service:22`），而 v2.2 3.1 与 §8.2 仍写“瞬时 120 MB”。两者口径不同且本轮**仍未统一**（REQ-01 继续开放）。

**结论**：在“3–5 在线、8 业务并发、MCP 写偶发”的产品画像下，384M 上限有合理余量（目标实测 60–120 MB），**同意**，但附四条约束：

1. 384M/320M 只用于**云上常态与 Stage B**；home-host 生产单元保持 512M，Stage A 不引入更严上限（v2.2 5.6 亦如此）。M0 当前 RSS≈6.2 MiB 仅作基线，不替代 Stage B 压测。
2. `MemoryHigh=320M` 会先触发回收与节流，需在 Stage B 同时采集 `memory.events`（`high`/`max` 计数）与 RSS 曲线，不能只看是否 OOM。
3. 若 Stage B 出现持续 `high` 事件、p95 首屏 > 8 s 或任意一次 OOM，**回退 512M 并升版**，不得直接把限制改成“无限制”。
4. 备份/健康作业按 256M 上限预留（不是 120M）；若实测常态 < 120M，应在文档中同时写“上限 256M / 实测 ≤ 120M”，避免预算表被误读为硬上限。

### 2.3 D-2：数据总池 6 GiB（条件确认）

**6 GiB 数值本身**：`6 × 1024³ = 6442450944`，与裁决一致；校验约束为“总池 ≥ 单工作区预算、≤ 1 TiB、纯正整数”（`storage_budget.rs:101-107`）。3 个账号 × 512 MiB 最坏 = 1.5 GiB，仍在 6 GiB 内。

**但存在一个必须先处理的项目事实（高优先级）**：

服务端每个 Web 写操作在业务提交前都会生成一次**完整业务库副本**：

- 调用点：`server/src/workspace.rs:108-119`（预算检查 → 审计 → `data_service::create_backup(&self.db, "web")` → revision → 业务提交）。
- 命名与保留：`src-tauri/src/services/data_service.rs:395-423`。只有 `reason == "auto"` 会裁剪到 10 份；`web` / `mcp` 带 UUID 后缀且**永不自动清理**。
- 存放位置：`data_service.rs:272-276` 的 `db.1.parent()/backups`，即 `<workspace>/backups/`，**计入**工作区 512 MiB 与 6 GiB 池（`storage_budget.rs:148-171`，阈值还预留“最大单文件 × 2 + 8 MiB”）。
- 清理入口：动作白名单只有 `list_backups` / `preview_backup` / `restore`（`server/src/workspace.rs:256-263`），**没有删除备份动作**（全仓检索 `delete_backup`/`remove_backup` 为空）；网页用户无法自助清理。

**后果**：单个 30 MB 库在十余次写入后即可占 300–400 MB；随库增长，“有效可写次数”快速下降，最后返回 **507**（读不受影响）。6 GiB 池不是问题，**512 MiB 单工作区预算 + 无上限快照**才是问题；下调总池会让触顶时间提前。

**结论**：同意 6 GiB，但必须同时满足：

1. **预检**：M0 §2.4 已给出 `/var/lib/easyproject` <0.3 GB、`/var/backups/easyproject` <0.2 GB 的估测（受非 root 采集限制，需精确复核）；M4/M6 前仍需以只读方式实测两个目录，并用新预算跑 `easyproject-server check-storage`（只读、不初始化）核对现有工作区可通过。
2. **轮换纪律**：定义 `web`/`mcp` 快照的保留份数与人工清理责任（谁删、何时删、删前留哪份），写入运维手册；这是产品侧可接受的“人工纪律”，但必须显式存在。
3. **或批准受控代码改动**：把既有 `auto` 的“保留 N 份”逻辑扩展到 `web`（最小改动、不碰手动/mcp），并在单测与 512 MiB 预算用例中覆盖；不批准则需接受“某工作区提前只读”的产品后果。
4. **L2 容量核算**：`safety.py backup` 为**全量 DB 复制且不压缩**（`server/ops/safety.py:112-135`）。v2.2 的“L2 2.0 GB / 保留 14 天”仍隐含“实测数据 ≤ 约 140 MB”；M0 实测 `/var/backups` <0.2 GB 仅说明当前有余量，若真实数据增长须把保留降到 7 天或上调 L2 上限（REQ-02 仍未纳入）。
5. **文档同步**：v2.2 §3.2/§8.2 已写 6 GiB，但仓库 `server/deploy/STORAGE_BUDGET.md`、`server/README.md`、`server/deploy/easyproject-system.service:18` 仍写 8 GiB（v2.2 §2.1 也仍引用“总池 8 GiB”）；需随 6 GiB 一起更新，否则运维会按错值预检（REQ-03）。
### 2.4 D-3：云上 Nginx 唯一入口（确认）

**代码事实**：`server/src/main.rs:56-59` 对 `EASYPROJECT_LISTEN` 做回环强校验，非回环直接启动失败；现网 unit 已是 `127.0.0.1:8080`。v2.2 第 8.1 端口表与 M0 §2.4 实测一致。

**补充事实（决定 Nginx 模板怎么写）**：

- 转发头校验比对的“受控 origin”来自 `EASYPROJECT_ORIGIN` 的 host:port（`server/src/http.rs:100-102` 构造 `proxy_authority`，`:171` 传给 `client_ip`）。因此 `X-Forwarded-Host` 必须等于配置域名（含端口规则），不是任意客户端 Host —— 这与 v2.2 8.1 注的表述一致。
- MCP 端点由 origin 拼出（`http.rs:397` 返回 `{origin}/mcp`）：**换域名即换 MCP base URL**，客户端需重配（R-02）。
- `/api/health` 匿名、`/mcp` 走 Bearer、`/api/*` 走 Cookie/Bearer + Origin 校验；v2.1 M0 已确认 `GET /api/health`→200、`GET /health`→404，并修正上游旧引用；Nginx **不得缓存** `/api`、`/mcp`、`/api/health`，不得改写 `Authorization`。
- 请求体上限由应用自身执行（API 2 MiB、认证 256 KiB，`http.rs:233/249`）；Nginx `client_max_body_size` 建议略高（如 4 MiB）以免先于应用返回 413 而丢失语义。
- `X-Forwarded-For` 必须由 Nginx **覆盖**为 `$remote_addr`（不要用 `$proxy_add_x_forwarded_for`），否则会把客户端自带 XFF 串成列表而触发回退（回退=全部共用回环桶，限流失效）。

**结论**：确认 D-3。Nginx 模板的三项硬要求（XFF 覆盖、XFH 固定、不缓存 API）作为 M1 交付物的一部分验收。

### 2.5 D-4：home-host 预演 8088 + 独立目录（确认，附 4 条前置）

**现状事实**：home-host 上 EasyProject 已有**系统 unit** 在 8080 运行（`/opt/easyproject` + `/var/lib/easyproject`），公网经 Funnel 443→8080；M0 §2.4 确认系统 unit enabled+active、用户 unit 文件存在但 disabled/inactive 且 `Linger=yes`。文档要求用户 unit 必须停用（`server/README.md:66`），现网为系统 unit（`CURRENT_STATE.md:301`）。443 由 tailscaled 持有。

**确认**：预演用 `8088` + `/var/lib/easyproject-staging` + `/opt/easyproject-staging/` + `easyproject-staging.service`，与生产完全隔离，符合 v2.2 5.7 与 8.4。

**四条前置（产品侧要求，供 M1 执行）**：

1. 预演单元不得复用生产 unit 名/目录/账户数据；M0 已确认系统 unit 为生产态、用户 unit 停用、两个 staging 目录尚不存在；M1 启动前仍只读确认 unit 形态（`systemctl status` 不重启），避免 8080 抢占。
2. 预演 `EASYPROJECT_ORIGIN=https://localhost:8443`（mkcert），`EASYPROJECT_LISTEN=127.0.0.1:8088`，`EASYPROJECT_TRUSTED_PROXY=nginx-loopback`（M1 代码交付后）。
3. **桌面端不得连预演实例**：`src/api/remote.js:5` 的 `DESKTOP_SERVER_ORIGIN` 与 `src-tauri/tauri.conf.json:25` 的 `connect-src` 都硬编码现网域名，预演只能以**浏览器 + curl**验证；如需桌面联调，必须单独受控构建，不得把测试构建分发给用户。
4. mkcert 根证书与浏览器例外**只留在 home-host/本机**，不得随发布物进入云上；云上证书在备案通过后另行签发。

### 2.6 D-5：构建位置（部分异议，需统筹裁决，REQ-04）

**与 v2.2 表述不符的事实**：

- 仓库现状：前端/桌面（NSIS）在 Windows 构建；**Linux `easyproject-server` 由 GitHub Actions `ubuntu-22.04` + Rust `1.90.0` 构建并上传产物**（`.github/workflows/server.yml` 的 “Build headless Linux server” 步骤）。
- 仓库未提供 Windows 侧可复现的 Linux 交叉编译链；引入 musl/zigbuild 属于新增工具链，且会改变 SQLite/链接行为，需要重新建立 26.04 冒烟证据。
- v2.2 §4.4 否决项与 §5.7-7 仍写“构建一律在 Windows 本地完成 / 不在 home-host 上编译：构建仍回 Windows 本地”，未提及 CI 产物作为正式来源。

**同意**：服务器上不装构建链、不执行构建、只上传产物 + `sha256` 双端核对（与 v2.2 4.4/8.8 一致）。

**异议**：v2.2 写“构建在 Windows 本地完成”对 server 侧不成立。请统筹二选一并升版：

- **A（推荐）**：正式来源允许 **CI 产物**（GitHub Actions，固定提交 + 工具链版本 + 产物 `sha256`），Windows 只构建前端与桌面；这满足“不在服务器构建 + L4 可重现”的本意。
- **B**：在 Windows 建立并固化交叉编译链（目标三元组、glibc/musl 策略、`SQLite` 绑定方式），并补 26.04 冒烟与回归；成本高于 A。

无论哪种，产物清单必须记录：源码提交、Rust/Node 版本、构建机、产物 `sha256`、依赖锁文件摘要（`server/Cargo.lock`、`package-lock.json`）。

**补充实测（供 v2.2 3.3 引用）**：当前 `dist/` 共 72 个文件 5,150,959 字节；其中 JS/CSS 57 个文件未压缩 4,220,338 字节、**gzip 合计 988,291 字节**。即首屏 gzip 体积大概率低于 v2.2 估计的 1.2–2.0 MB（`workCalendar` 1.37 MB 与 `xlsx` 0.94 MB 为路由/功能分包）。仍需在 M2/M4 用真实链路测 p95 首屏，不能用构建体积代替。

### 2.7 D-6：安装包走 GitHub Releases（确认）

- 现网已按此执行：官网只做静态下载索引，Release 资产在 GitHub；`release-info.json` 由页面读取（`src/utils/releaseCheck.js:11` 在桌面端使用 `DESKTOP_SERVER_ORIGIN`）。
- **必须同时披露**：当前 Windows 包为**未签名**（Authenticode 缺省），正式发布验收（干净设备、断网首装、跨版本迁移、卸载回滚、签名）**仍未通过**（`docs/RELEASING.md:3-7`、`HANDOFF_READY.md:62`）。上云不等于发布通过，二者在对外文案中不得合并。

## 3. M1 开发项确认：`TRUSTED_PROXY=nginx-loopback`

**结论：确认列入本项目下一步开发计划，并将其作为公网放开的硬闸门**（与 v2.2 7.3 第 3 项、7.6 一致；不放行则回退 Tailscale Serve，不得“先上线再修限流”）。

### 3.1 现状核对

- `server/src/rate_limit.rs:8-21`：`ProxyPolicy` 仅有 `None`（默认）与 `TailscaleLoopback`，其它字符串在 `parse()` 直接返回错误、进程启动失败。v2.2 8.1 注的描述**准确**。
- 现有 `TailscaleLoopback` 已实现：peer 必须回环；`X-Forwarded-For` 恰为单值且可解析为 IP；`X-Forwarded-Host` 单值且与受控 origin（`EASYPROJECT_ORIGIN` 的 host:port）忽略大小写一致；`X-Forwarded-Proto` 单值 `https`；任一异常回退真实 peer；IPv4-mapped IPv6 归一为同一桶（`:23-48`）。
- 既有单测 6 组：默认/非回环不信任、显式回环采用单值、畸形/重复/缺失回退、客户端窗口独立与过期、全局预算不可用换 IP 绕过、1024 键满载保护（`:106-241`）。
- 进程级独立全局预算（登录 300/15min、注册 100/h、重置 100/15min）与 1024 键上限仍在，换 IP 不能绕过总量。

### 3.2 实现建议（关键，避免两套逻辑漂移）

Nginx 场景所需校验与 `TailscaleLoopback` **完全相同**。建议：

- 新增枚举值 `nginx-loopback`，**复用同一校验函数**（等价策略，仅名字不同），不新增任何信任条件；
- 不把 `Forwarded`、`X-Real-IP`、Tailscale 身份头纳入信任；
- 不提供“信任任意 XFF”“信任 0.0.0.0/0”等的可配置放宽；
- 文档（`server/deploy/TRUSTED_PROXY.md`）与 unit 示例同步改为按反代类型二选一（Funnel→`tailscale-loopback`，Nginx→`nginx-loopback`）。

### 3.3 验收清单（产品侧要求的证据，全部只读可核对）

| 项 | 判定 |
|---|---|
| 单测 | 默认不信任；非回环不信任；XFF 列表/重复/非 IP 回退；XFH 多值/不符回退；XFP `http`/多值回退；IPv4-mapped 归一；每项断言“回退后与真实 peer 同桶” |
| 双源 IP 实测 | 两个**不同公网源 IP**各触发登录 30 次窗口，各自独立 429；第三 IP 不受前两者影响；注册/重置分别计数 |
| 全局预算 | 轮换多个 IP 仍触达进程总量上限（不能只测单 IP） |
| Nginx 头 | `X-Forwarded-For $remote_addr`、`X-Forwarded-Host` 固定为受控 origin、`X-Forwarded-Proto https`；不得追加客户端自带 XFF |
| 回归 | 23 个 MCP 工具发现不变、Web 关键 HTTP 冒烟、匿名 401、恶意 Origin 403、`Cache-Control: no-store` 保持 |
| 日志 | `journalctl` 不出现凭据、完整 IP 列表或请求正文 |
| 回退 | 移除环境变量即回到 `none`（真实 peer），行为可复现 |

### 3.4 时点

M5 备案期仍用 `tailscale-loopback`；**只有 M4 的双源分桶验证通过后**，M6 才切 `nginx-loopback` + 域名 + LE。切换属 5.4“人工执行”范围，AI 只生成模板与核对清单。
## 4. 合规材料清单

### 4.1 已由 v2.2 覆盖、本项目不重复准备

| 事项 | 覆盖位置 | 本项目只需提供的输入 |
|---|---|---|
| 网站 ICP 备案策略（主体、包年时长、备案服务号、1–3 周审核） | v2.2 第 6 章、9.3、决策项 D2 | 网站名称候选、首页内容定位说明（“个人工具/作品展示”，不含社区/论坛/直播/新闻/出版字样） |
| 未备案不得对公网提供 80/443、非标端口也拦 | v2.2 2.3、4.6 | 无（已接受） |
| 证书在备案通过、解析生效后再签发 | v2.2 4.6、9.3 | 无 |
| 公安联网备案（开通后 30 日内） | v2.2 9.3-6 | 网站负责人信息、域名/IP、联系方式（由维护者提交，不进代码/云文档） |
| Tailscale Serve 作为备案期过渡入口 | v2.2 7.6 | 保持 `tailscale-loopback` 不改代码 |

> 结论：**ICP 备案不需要本项目另写材料**；以下 4.2 才是 EasyProject 需要对“应用商店/小程序/桌面分发/开源合规”准备的技术文档与检查项。

### 4.2 本项目需准备的材料与检查项（含周期预估，均为经验值，不是承诺）

| 类别 | 材料 / 检查项 | 归属 | 预估周期 | 阻塞关系 |
|---|---|---|---|---|
| 隐私与协议（网站开放注册） | 隐私政策、用户协议、个人信息收集清单（用户名、密码摘要、头像、IP/审计元数据）、保存期限、共享方（无）、联系方式、未成年人声明 | 产品出草案，维护者发布 | 0.5–1 人日草案；法律审阅视预算 | 不阻塞 M4；**阻塞面向公众推广与公安备案核查** |
| 账号注销与数据删除 | 当前**无自助注销、无删除账号接口**（账户接口仅注册/登录/改密/资料/管理员发一次性码）；需二选一：人工工单流程（0 开发，写进隐私政策）或产品化注销（含工作区与备份清理、审计留痕） | 产品决策 + 服务端开发 | 人工流程 0.5 人日；自助注销 2–5 人日 | 与 4.2 首行绑定；**当前为合规缺口** |
| 软件著作权（软著） | 源码/说明书/登记表；用于应用商店上架、小程序名称争议、部分类目证明 | 维护者申请 | 普通 30–60 工作日；付费加急约 3–15 工作日 | 不阻塞服务器；阻塞移动端/小程序发布节奏（v2.2 R9/D5） |
| App 备案（工信部移动互联网应用程序备案） | 主体、App 名称、包名、公钥、签名 MD5、域名、服务器 IP；经接入商/云厂商提交 | Watch/移动端负责人 | 1–3 周（含补正） | 不阻塞服务器；阻塞 Android 分发 |
| 微信小程序主体与类目 | 主体注册+认证（约 300 元/年）、类目（工具/效率或办公）、隐私保护指引、名称可用性 | Anki/小程序负责人 | 主体 1–3 工作日；类目 1–7 工作日 | 不阻塞服务器；阻塞 Anki 小程序（v2.2 9.4） |
| Android 应用商店 | 开发者实名（华为/小米/OPPO/vivo 等）、上架审核、软著或版权证明、隐私合规检测（权限最小化、第三方 SDK 清单、隐私政策链接） | Watch/移动端负责人 | 实名 1–3 工作日；各商店审核 1–7 工作日 | 不阻塞服务器 |
| Windows 代码签名 | OV/EV Authenticode 证书、身份/组织核验、硬件令牌（EV）；签名后校验 `sha256` 与时间戳 | 维护者 | OV 1–3 工作日；EV 5–10 工作日；年费 | 不阻塞服务器；阻塞桌面“正式发布”口径 |
| 开源合规 | 已有 MIT `LICENSE`；需生成 Rust crates + npm 依赖许可证清单，确认无 GPL/AGPL 进入分发包；字体（如含 OFL）单独声明；`NOTICE`/第三方声明页 | 开发 | 0.5–1 人日 + 每次大版本复核 | 不阻塞；对外分发前必须有 |
| 云厂商备案配套 | 《信息安全承诺书》等接入商表单；备案服务号 | 维护者 | 随 ICP 同步 | 随 ICP |
| 等保测评 | **不适用**（非关键信息基础设施、单机个人项目、无多租户敏感数据） | — | — | — |
| 数据出境 | **无**（境内服务器、无境外传输）；Tailscale 中继链路可能经境外，**仅用于 M5 内网验收**，M6 关闭 | 统筹 | — | 与 R-11 绑定 |

### 4.3 关键路径（合规）

1. ICP（1–3 周，v2.2 已排）→ 开通后 30 日内公安联网备案；
2. 隐私政策/用户协议**在开放注册对外推广前**必须存在，建议 M5 备案期并行完成草案；
3. 软著是唯一“月级”长周期项，若 2027 年要上移动端/小程序，应在 M3 期间启动（与 v2.2 D5 建议一致）；
4. 桌面签名与服务器上云**互不阻塞**，但“正式发布通过”必须等签名与干净设备矩阵，不能因上云而宣称完成。

## 5. 不可妥协项 / 可妥协项

前提：产品功能层面已完善，**不为省资源删除功能**；只允许“适配 2C2G 的运行参数”与“延后非核心能力”。以下两项清单是产品侧底线。

### 5.1 必须保留（省资源也不能砍）

| # | 能力 | 为什么不能砍 | 资源影响 |
|---|---|---|---|
| 1 | 每账号独立工作区库 + 账号/业务分库 + 服务端生成路径 | 数据隔离与审计边界；请求不能传路径 | 已实现，几乎零额外成本 |
| 2 | 跨端 `revision` 并发保护（409 陈旧拒绝、进程 epoch 失效） | 多端同时编辑是既有产品能力；去掉会造成静默覆盖 | 低 |
| 3 | 精确 Origin / CSRF / 专用请求头；桌面精确 Tauri origin 与 CSP nonce | 公网化后这是唯一可靠的写入口防线 | 低（CPU 可忽略） |
| 4 | 会话 HttpOnly/Secure/SameSite=Strict + 桌面内存 Bearer | 凭据不得落入 localStorage/URL | 低 |
| 5 | 密码 Argon2id、6–31 字符、15 分钟一次性重置码、改密撤销会话与 Token | 安全与账号恢复闭环 | 2 路哈希并发约 38 MiB 峰值 |
| 6 | 远端 MCP 7/14/18 工具权限分层、Token 仅摘要、7/30/90 天、20 个上限、默认只读 | 远端写能力的唯一闸门 | 低 |
| 7 | 写入准入预算（512 MiB/工作区 + 总池）+ 507/503 语义 + 读不封禁 | 40 G 磁盘上的硬保护 | 每次写前元数据扫描，成本低 |
| 8 | 限流分桶（`nginx-loopback`）+ 进程级全局预算 | 公网匿名入口的暴力破解防护 | 低 |
| 9 | 备份/恢复（L2 `safety.py` + `verify` 逐库演练）+ 审计 `jsonl` 10 MiB 停写 | 数据可恢复与可追溯的底线 | 瞬时 120–256 MB、磁盘 2 GB 级 |
| 10 | 状态字典 / 优先级 / 类型共享校验、父子与依赖约束、软删除引用阻止 | 产品数据完整性，MCP/导入/Web 共用同一套规则 | 低 |
| 11 | 2 MiB 请求上限、2 哈希/8 业务并发、`TasksMax=128` | 内存与 CPU 的主要保险丝 | 已在预算内 |
| 12 | 桌面“不登录，本地使用”离线模式与本地库不被自动上传/合并/替换 | 产品定位与用户数据主权 | 完全不占服务器 |
| 13 | 三语（中/英/西）界面与 `TZ=Asia/Shanghai` 业务时间字符串 | 既有发布口径；时区变化会破坏日期语义 | 低 |
| 14 | JSON/CSV/XLSX 导入导出、备份恢复中心、私有 ICS 拉取 | 用户数据可迁移性（核心卖点） | 客户端侧为主；ICS 出站见 R-10 |

### 5.2 可为 2C2G 简化或延后（逐项写明前置条件）

| # | 项 | 允许的简化/延后 | 前置条件与影响 |
|---|---|---|---|
| 1 | 远端 MCP **写**（14/18 工具） | 压力下先收敛为只读（v2.2 3.6 已授权“关闭远端 MCP 写”） | 需公告与 UI 提示；不得悄悄改权限语义 |
| 2 | 前端轮询 15 s | 可评估放宽到 30/60 s | **属产品语义变化**（多端感知变慢），须产品批准并同步契约/文案 |
| 3 | 首屏进一步代码分包 | 延后（当前 gzip 合计 988 KB 已达标） | M4 实测 p95 > 8 s 时再做，优先 `workCalendar`/`xlsx` 按需加载 |
| 4 | 官网截图/GIF、下载聚合、示例展示 | 可减静态资源、延后视频 | 不占应用内存；只影响带宽与首屏 |
| 5 | 头像像素处理 | 可只在客户端裁剪压缩，服务端仅校验 | 服务端仍需解码校验与去元数据（安全要求），不可省 |
| 6 | 备份保留 14 天 | 可降为 7 天 | 需按实测数据量核算 L2 ≤ 2 GB（REQ-02） |
| 7 | 远端 ICS 拉取 | 云端可先关闭/仅桌面可用 | 需产品确认“云端用户不可用外部日历同步”的口径（R-10） |
| 8 | 云上撤销/重做 | 已关闭（远端），本地保留 | 既有决定，不需改 |
| 9 | 多租户/团队协作/实时同步/通知评论 | 不在当前范围（P2、M7） | 与 2C2G 无关，属产品路线 |
| 10 | 完整键盘/无障碍/跨平台矩阵 | 不影响服务器，按发布节奏排 | 属客户端质量门，不可用“上云”替代 |

### 5.3 与 v2.2 4.4 被否决项逐条核对

| v2.2 被否决项 | 本项目结论 | 说明 |
|---|---|---|
| Docker / Podman + compose | **同意否决** | 现有 systemd 硬化已覆盖隔离需求；家用/云上均不引入 |
| MySQL / MariaDB 替代 SQLite | **同意否决** | 既有 schema 就是 SQLite（`accounts.db` + 每账号 `project_manager.db`），零迁移收益 |
| Prometheus + Grafana | **同意否决** | 用云监控 + `journalctl` + `safety.py health` 替代；本项目不新增指标服务 |
| 在服务器上 `cargo build` / `flutter build` | **同意否决** | 与 D-5 一致；但“Windows 本地构建 server”需按 REQ-04 澄清 |
| Anki 同步后端与 EasyProject 同机 | **同意否决** | 本项目不承载；M7 新实例 |
| 把安装包/媒体放服务器 | **同意否决** | 一律 GitHub Releases + 外链；单文件 2 MiB 上限 |
| 未备案先开公网（含非标端口） | **同意否决** | 备案期只用 Tailscale Serve 内网验收 |
| 用 WSL2 / Hyper-V **虚拟机**做模拟 | **同意否决** | 原任务说明的“Ubuntu 24.04 虚拟机”已被 M0 事实取代（见下方 REQ-05 关闭说明） |
| 对本实例升配/换代/重建 | **同意否决** | 扩容一律新开实例 |
| 依赖自动续费 | **同意否决** | 手动 99 计划专场续费 |
| （隐含）在服务器跑数据库/缓存等额外守护进程 | **同意否决** | 3.1“禁止项”覆盖 docker/MySQL/Prometheus/ES/Java |

**冲突条目处置（REQ-05，已由 v2.1 M0 关闭）**：

- v2.2 5.0-1 与 4.4 明确“预演直接用 home-host 真实 Linux，**不使用 Hyper-V / WSL2 / 任何虚拟机**”；
- v2.1 §2.4（2026-12-27 现场只读采集）确认 home-host 为 **Ubuntu 22.04.4 LTS 物理机**（内核 5.15.0-208-generic，systemd 249，x86-64，4C/7829 MiB/98G），不存在 Ubuntu 24.04 虚拟机；
- 原任务说明“home-host 上的 Ubuntu 24.04 虚拟机”与现行有效版不符，**以 v2.2 为准并关闭 REQ-05**；M4/M6 仍按“22.04 本地预演 ≠ 26.04 云上验收”保留迁移冒烟门（v2.2 §2.2/§9.5）。

## 6. 风险补充（v2.2 仍未覆盖或需细化）

> 分级：**高** = 会导致公网不可用/数据分叉/写入被拒；**中** = 影响可用性或运维纪律；**低** = 文档或体验层面。风险 ID 为稳定编号（便于 REQ 交叉引用），同一小节内按 ID 升序，跨小节不代表严重度排序。除 REQ-05（M0 已关闭）外，其余风险仍需统筹处理。

### 6.1 高

| ID | 风险 | 事实依据 | 影响 | 建议处置 |
|---|---|---|---|---|
| R-01 | **换域名的客户端生效链**：桌面端 origin 与 CSP 硬编码 | `src/api/remote.js:5` `DESKTOP_SERVER_ORIGIN='https://home-host.tail2956dd.ts.net'`；`src-tauri/tauri.conf.json:25` `connect-src` 同域；`releaseCheck.js:11` 也用它 | 改域名后**旧桌面版本无法连接新服务器**（CSP 直接阻断），不是“只换证书文件” | 新桌面版本 + GitHub Release + 用户更新说明；切换窗口内公告；M6 前完成发版演练（REQ-06） |
| R-02 | **`EASYPROJECT_ORIGIN` 必须变更**，且不只影响 Nginx | unit `Environment=EASYPROJECT_ORIGIN=...`；`http.rs` 用它构造 `proxy_authority`、Origin 校验、Cookie 语义、MCP endpoint（`:397`） | 换域名=改 unit + 重启服务；全体用户重新登录（Cookie 域变）；MCP 客户端需改 base URL | v2.2 7.3-4 的“仅替换证书文件、`server{}` 不改”只适用于 Nginx 层；需补“应用 env + 客户端发版”两步（REQ-06） |
| R-03 | **Web/MCP 快照无上限**（见 2.3） | `workspace.rs:119`、`data_service.rs:374-423`、动作白名单无删除 | 512 MiB 工作区预算被快照吃满 → 507，网页无法自助清理；6 GiB 下调会提前触顶 | 轮换纪律或受控裁剪（REQ-02）；M4 前实测现有备份目录体积 |
| R-09 | **Linux 产物来源与工具链**：v2.2 要求 Windows 构建，仓库实际由 CI 构建 | `.github/workflows/server.yml`（ubuntu-22.04 / Rust 1.90 / 上传 artifact）；v2.2 §4.4/§5.7-7 仍写 Windows 本地构建 | 若强行在 Windows 交叉编译，缺少既有证据链，可能引入 glibc/SQLite 行为差异 | 采用 CI 产物为正式来源（推荐）或建立交叉链并补冒烟（REQ-04） |
| R-11 | **双活分叉**：home-host Funnel 仍对公网开放 | `docs/FUNNEL_PUBLIC_ACCESS_CHECKPOINT.md`：443→`127.0.0.1:8080`、`AllowFunnel=true`；现网 3 个真实账号 | 云上上线后若 home-host 继续开放，将出现两套库/两套会话，用户数据分叉且无法自动合并 | M6 定义**单一权威库**、切换时点、home-host Funnel 关闭与回滚窗口；旧入口只读/公告迁移（REQ-10） |
| R-12 | **真实数据迁移细节**：账号库包含 Argon2id 哈希、会话、MCP Token 摘要、重置码、`workspace_key` | `server/src/auth.rs`、`workspace.rs`；`workspaces/<32hex>/` | 复制不完整/目录 key 错位会导致“账号在但工作区丢失”；旧会话/Token 跨域语义变化 | 迁移清单逐表/逐目录核验；`check-storage` 预检；改域后统一失效会话并公告 Token 端点变化（并入 REQ-10） |

### 6.2 中

| ID | 风险 | 事实依据 | 影响 | 建议处置 |
|---|---|---|---|---|
| R-04 | L2 保留与容量 | `safety.py` 全量复制不压缩、不自动清理；v2.2 L2 2.0 GB / 14 天 | 数据增长后 14 天副本超额占盘，触发磁盘水位 | 按实测数据量定 7/14 天；保留人工轮换责任表（REQ-02/REQ-12） |
| R-05 | 定时任务时区 | timer `OnCalendar=*-*-* 03:00:00`（`easyproject-backup.timer`）用**系统时区**；unit 的 `TZ` 只作用于进程 | 云默认 UTC 时，备份实际在 11:00 CST（业务高峰）执行 | 设系统时区为 Asia/Shanghai，或 `OnCalendar=... Asia/Shanghai`；M6 用 `systemctl list-timers` 验证 NEXT（REQ-07 附带） |
| R-06 | 云上 Tailscale 未计入资源预算 | v2.2 3.1 无 tailscaled 行；M5 备案期需要 Serve 验收；tailscaled 占 443 | M5 期需额外 40–60 MB 且 443 被占，Nginx 只能回环 8443 | 预算表补一行“M5 临时”，并明确 M6 关闭 Funnel/Serve（REQ-07） |
| R-07 | 证书续期资源与 80 端口 | v2.2 只在 M6 提 LE；未列 acme/certbot 依赖与续期方式 | 续期失败 → 全站证书过期；续期需 80 可达 | 明确续期工具、timer、80 端口策略与告警；预算补瞬时内存/磁盘（REQ-07） |
| R-08 | Nginx 日志与“仅 journald”冲突 | v2.2 8.6 要求统一 journald、不建应用日志目录；Nginx 默认落文件 | 与日志规范/磁盘预算不一致；排障分散 | 明确：access log 落文件 + logrotate 7 天并计入 0.7 GB 临时区，或关闭 access 仅留 error（REQ-08） |
| R-10 | 对外 ICS 拉取（出站） | `calendar.fetch_ics` 在远端动作白名单（`workspace.rs:255`）；实现禁 localhost/私有/凭据、5 MB、重定向校验（`calendar_service.rs`） | 服务器被当作出站代理；不可达目标占用业务位；用户内网日历 URL 不可用 | 云端先关闭或仅桌面；若开放，明确超时/并发/出站白名单与文案（REQ-09） |
| R-13 | 公网暴露面变化 | 现网 Tailscale 身份边界 → 匿名公网 + 开放注册；应用限流按 IP 内存 Map（最多 1024 键、重启清空） | 匿名扫描/撞库成本下降；Nginx 层无限速 | Nginx 加保守 `limit_req`/连接数上限，仅开 80/443；保留应用内分桶为第二道（REQ-13） |
| R-14 | 384M 内存的叠加峰值 | 8 业务位 + 2 哈希位（38 MiB）+ 5 MB ICS 文本 + SQLite 页缓存 | Stage B 可能出现 `high` 事件或 5xx | 按 2.2 采集 `memory.events`；超阈值回退 512M 并升版 |
| R-16 | 备案内容一致性 | v2.2 9.3 原则已列；本项目首页含“在线工作区/注册/下载” | 备案核验抓取首页时可能出现名称/内容类别不符 | 上线前自查首页文案与主体；名称不含社区/论坛/直播字样（4.1） |

### 6.3 低

| ID | 风险 | 说明 | 处置 |
|---|---|---|---|
| R-15 | 磁盘核算细节 | v2.2 M0 现网基线：98G 根分区已用 28G、swap 4095 MiB、releases 31 个约 1.1G；云端 40 GB 仍为不同规格，swap 1 GB、journald 800 MB、release 0.5 GB、L2 2 GB 需实测；`safety.py` 备份峰值 = 数据 + 最大单库 | M4 前实测云端 `df -h`，按实际调整预留 |
| R-17 | “上云 = 正式发布”口径混用 | 安装包未签名、干净设备/断网/跨版本/卸载矩阵未验（`RELEASING.md`） | 对外文案分列“可访问”“正式发布”，不得合并 |

## 7. 提交统筹侧的需求清单（REQ）

| ID | 主题 | 请求内容 | 是否影响 M4 放行 | v2.2 核对状态（2026-12-30） |
|---|---|---|---|---|
| REQ-01 | 运维作业内存口径 | v2.2 3.1 写“瞬时 120 MB”，模板 `easyproject-safety@.service` 写 `MemoryMax=256M`。请统一为“上限 256M / 实测目标 ≤120M”，或调整预算表 | 否（但影响水位核算） | **未纳入**：v2.2 §3.1/§8.2 仍写 120 MB，模板仍 256M |
| REQ-02 | 6 GiB 与快照/L2 容量 | 批准以下之一：①仅靠人工轮换（需给保留份数与责任）＋L2 降到 7 天；②批准受控代码改动（`web` 快照保留 N 份，不碰手动/mcp）；③维持 14 天但上调 L2 上限（需磁盘重算） | **是**（写入被拒 507 属回滚触发条件） | **未纳入**：v2.2 §6.2 仍为 14 天/2.0 GB，未定义 `web`/`mcp` 快照轮换 |
| REQ-03 | 预算文档同步 | `STORAGE_BUDGET.md`、`server/README.md`、unit 示例中的 8 GiB 统一改为 6 GiB（6442450944），并保留“默认值 8 GiB”说明以免误读 | 否 | **部分**：v2.2 §3.2/§8.2 已写 6 GiB；仓库部署文档/unit 示例仍写 8 GiB |
| REQ-04 | 构建来源 | 明确 server 产物正式来源：A）CI 产物 + 提交/工具链/sha256 记录（推荐）；B）Windows 交叉链 + 26.04 冒烟。二者都满足“服务器不构建” | **是**（M6 迁移依赖产物） | **未纳入**：v2.2 §4.4/§5.7-7 仍写 Windows 本地构建，未提 CI 产物 |
| REQ-05 | 预演载体与系统版本 | 澄清“home-host 物理机直跑（v2.2 5.0/4.4）”与“Ubuntu 24.04 虚拟机（任务说明）”的冲突，并统一 home-host 版本与云上 26.04 的关系 | **否（已关闭）** | **已关闭**：v2.1 §2.4 实测 home-host 为 Ubuntu 22.04.4 LTS 物理机、systemd 249；原“24.04 虚拟机”说明失效 |
| REQ-06 | 换域名应用侧步骤 | 在 7.3-4/7.6 增补：①改 unit 的 `EASYPROJECT_ORIGIN` 并重启；②桌面端 `DESKTOP_SERVER_ORIGIN` + CSP 需**先发版**；③全体重新登录；④MCP base URL 变更公告。明确“仅换证书文件”只针对 Nginx | **是**（M6 顺序） | **未纳入**：v2.2 §7.3-4 仍表述“仅替换证书文件”，未增应用 env/客户端发版/重登/Token 步骤 |
| REQ-07 | 临时进程预算与定时任务时区 | 预算表补 tailscaled（M5 临时 40–60 MB、占 443）与证书续期工具行；明确备份 timer 时区实现（系统时区或 `OnCalendar ... Asia/Shanghai`），M6 验证 NEXT 时间 | 否（影响 Stage B 结论） | **未纳入**：v2.2 §3.1 无 tailscaled/证书续期行；定时任务时区仍未指定 |
| REQ-08 | Nginx 日志落地 | 明确 access/error 日志文件位置、logrotate 保留天数与磁盘归属，或关闭 access；解决与 8.6“仅 journald”的表述冲突 | 否 | **未纳入**：v2.2 §8.6 仍要求统一 journald，未定义 Nginx 日志/轮转 |
| REQ-09 | ICS 出站策略 | 明确云端是否开放 `calendar.fetch_ics`；若开放，给超时/并发/出站限制与文案；若不开放，产品侧需公告“云端无外部日历同步” | 否（但影响功能口径） | **未纳入**：v2.2 未明确云端是否开放 ICS 出站 |
| REQ-10 | 单一权威库与旧入口窗口 | 定义 M6 切换期间：home-host Funnel 关闭时点、数据冻结窗口、会话/Token 处理、回滚窗口；禁止长期双活 | **是**（数据分叉属 S1） | **未纳入**：v2.2 未定义单一权威库、旧 Funnel 关闭时点与切换/回滚窗口 |
| REQ-11 | Stage B 时点矛盾 | 5.6 写“云服务器采购完成、正式迁移之前（M4）”，与 7.2/7.4“M4 通过才采购”矛盾。请统一为“M4 在 home-host 用 systemd 模拟 2C2G”（推荐）或改 M4 定义 | **是**（放行闸门定义） | **未纳入**：v2.2 §5.6 仍写云服务器采购完成后、正式迁移前做 Stage B，与“M4 通过才采购”矛盾 |
| REQ-12 | 备份保留执行人 | v2.2 6.2 明确“不自动清理、人工轮换”，请指定执行人/频次/失败升级（当前无站外告警） | 否 | **部分**：M0 已证实备份/健康 timer 正常；v2.2 §6.2 仍仅写“人工按 6.2 表执行”，执行人/频次/失败升级未指定 |
| REQ-13 | Nginx 层规范 | 明确 `limit_req`/连接数、`X-Forwarded-For $remote_addr`、`/api`、`/mcp`、`/api/health` 不缓存、hash 静态 `immutable`、`client_max_body_size` ≥ 4 MiB | 否（安全加固） | **未纳入**：v2.2 未给 Nginx `limit_req`/连接数/缓存/请求体上限规范 |
| REQ-14 | 合规材料归属与时点 | 确认隐私政策/用户协议/账号注销由产品出草案、维护者发布，并排在 M5 备案期；软著是否启动由统筹决定（影响移动端节奏） | 否 | **未纳入**：v2.2 §9.4 仅列成本与资质，未确认材料归属/时点 |

## 8. 结论与下一步

1. **接受 v2.2 为唯一服务器侧权威**；本文件不提出任何替代部署方案。
2. 既定裁决不变：**D-1 / D-2 条件确认，D-3 / D-4 / D-6 确认，D-5 部分异议**（见第 2 章）。
3. **M0 已由统筹侧关闭**（home-host 为 Ubuntu 22.04.4 LTS 物理机、系统 unit active、`/api/health` 200、Funnel 仍开放），据此关闭 **REQ-05**；M1 `nginx-loopback` 仍确认列入下一步开发计划，并作为公网放开的硬闸门。
4. 本项目**真正的阻塞项仍集中在** R-03（快照增长导致写入 507，REQ-02）与 R-11/R-12（迁移与单库权威，REQ-10）；其余为文档口径与运维纪律。v2.2 尚未纳入/仅部分纳入 13 条 REQ（REQ-01/02/03/04/06/07/08/09/10/11/12/13/14），需统筹侧回执。
5. 待统筹回执后我方下一步（**不写代码、不部署、不改现网 unit 或真实数据**）：
   - 依据 REQ-01/02/04/06/10/11 的答复更新本项目检查点；
   - 获批后实施 M1 代码与测试（不改生产数据、不改现网 unit）；
   - 起草“容量预检 + 快照轮换”手册草案与隐私政策/注销流程草案；
   - 在 M5 前完成一次桌面端换域发版演练（不改真实域名，只演练产物与公告）。

## 9. 未核实声明（诚实边界）

- 本轮未连接 home-host，未执行任何远端命令；2.1–2.5 及 1.1 中的现网数值（含 M0 基线）来自统筹侧 `GP-ARCH-001` v2.2 §2.4 的只读采集记录，非本项目今日独立实测。
- 未实测云端 2C2G 的 RSS/首屏/磁盘；384M、6 GiB 与 512M 现网基线不能互相替代，最终结论以 M2/M4 曲线为准。
- 未验证 Ubuntu 26.04 的 systemd 版本、Nginx brotli 模块可用性、LE 续期链路、备案与域名现状。
- 未读取任何真实用户数据或凭据；文中不含账号、Token、路径正文。
- 思源检索截至 2026-12-30 未发现统筹侧对本清单或 `EP-REQ-GPARCH` 的回执；本文件为产品侧输入材料，不构成部署方案、变更单或放行结论。

## 10. 证据索引

| 结论 | 证据位置 |
|---|---|
| 限流策略仅 `None`/`TailscaleLoopback`，异常值启动失败；单值/回环/Host/Proto 校验 | `server/src/rate_limit.rs:8-48`、`:106-241` |
| `EASYPROJECT_LISTEN` 强制回环 | `server/src/main.rs:56-59` |
| `proxy_authority` 来自 `EASYPROJECT_ORIGIN`；MCP 端点由 origin 拼出 | `server/src/http.rs:100-102`、`:171`、`:397` |
| 2 哈希 / 8 业务并发；2 MiB 与 256 KiB 请求上限 | `server/src/http.rs:118-119`、`:233`、`:249` |
| 每次 Web 写前预算检查 + 审计 + `create_backup(...,"web")` | `server/src/workspace.rs:108-119` |
| 备份命名/保留：仅 `auto` 裁剪 10 份，`web`/`mcp` 唯一后缀 | `src-tauri/src/services/data_service.rs:374-423` |
| 备份目录在 `<workspace>/backups`，计入预算 | `data_service.rs:272-276`、`server/src/storage_budget.rs:145-171` |
| 预算默认 512 MiB / 8192 MiB，6 GiB 仅 env 覆盖 | `server/src/storage_budget.rs:18-25`、`:101-107` |
| 现网 unit 512M、8 GiB、`tailscale-loopback`、127.0.0.1:8080 | `server/deploy/easyproject-system.service:12-31` |
| 备份 timer 03:00（系统时区）、健康 timer 每 15 分钟；`safety@` 256M | `server/deploy/easyproject-backup.timer:5`、`easyproject-health.timer:5-6`、`easyproject-safety@.service:22` |
| `safety.py` 全量复制、逐库完整性/外键/内容摘要、不自动清理、无站外通知 | `server/ops/safety.py:84-135`、`server/ops/README.md:19-31` |
| Linux server 由 CI ubuntu-22.04 + Rust 1.90 构建并上传 | `.github/workflows/server.yml` |
| 桌面 origin 与 CSP 硬编码现网域名 | `src/api/remote.js:5`、`src-tauri/tauri.conf.json:25`、`src/utils/releaseCheck.js:11` |
| 首屏体积证据：dist 72 文件 5,150,959 B；JS/CSS 4,220,338 B；gzip 988,291 B | 本机只读测量（2026-12-24） |
| 正式发布未通过、安装包未签名 | `docs/RELEASING.md:3-7`、`docs/handoff/HANDOFF_READY.md:62` |
| Funnel 443→8080 仍开放、真实账号 3/业务 schema8 | `docs/FUNNEL_PUBLIC_ACCESS_CHECKPOINT.md:13-19`、`docs/handoff/CURRENT_STATE.md:165` |
| M0 现网基线（Ubuntu 22.04.4 物理机、systemd 249、512M、`/api/health` 200、root700 副本 sha256 `0e7b8fdf…`） | 统筹侧 `GP-ARCH-001` v2.2 §2.4（2026-12-27 只读采集，本项目未独立复测） |
| 仓库基线 | `e637121d2367954c23cfddb95e43579620faa910`（2026-11-08）+ 路径迁移提交 `0167c022110e03d8999af344efca15c9cdf2f25f`（2026-12-30，文档/路径收尾，无产品代码改动） |

---

- **提交对象**：最高统筹任务（`GP-ARCH-001` 维护方）
- **编制**：EasyProject 产品经理
- **日期**：2026-12-30
- **状态**：已按 `GP-ARCH-001` v2.2 重新核对，待统筹侧回执（REQ-05 已关闭；其余 13 条 REQ 与 R-01…R-17 见第 6/7 章）。