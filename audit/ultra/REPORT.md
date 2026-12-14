# ARTEX-Ultra 只读审计报告

- 仓库：https://github.com/Silver-cybersec/ARTEX-Ultra （fork，parent 为 https://github.com/markmini1234/ARTEX-Ultra ）
- 基准：`main` @ `c7e7e50efb6cd4922937d74c550eff3351589436`
- 基准提交时间：2026-12-14 10:03:55 香港时间（Asia/Hong_Kong，UTC+8；原记录 `2026-12-14T10:03:55+08:00`）
- 基准作者：markmini1234
- 基准说明：`docs(readme): redesign the header with X link, badges and a hero screenshot`
- 开工核对：2026-12-14 23:10:59 香港时间，工作区 HEAD 与上述 SHA 相同，未改切分支、未改切上游
- 证据查询时间：2026-12-14 23:10:59–23:17:17 香港时间
- 方法：静态阅读该提交的树；`git merge-base` 与 `git rev-list` 对照上游；公开 GitHub 提交对象对照谱系；只读查询 OSV。未编译、未安装依赖、未构建、未启动进程、未做动态验证。本单不称为已验证可部署。

## 总结论

在基准 `c7e7e50efb6cd4922937d74c550eff3351589436` 上，Silver-cybersec/ARTEX-Ultra 与 parent 的 `main` 在该提交处为同一提交；parent 在查询时另有 5 个后续提交，本单标为未审计。这是一套以 Go 后端为中心的自主渗透测试平台：智能体通过 norma 的 Bash 在部署环境里执行命令，并带有威胁情报拉取、流量记录代理和一键更新。首次设密有控制台令牌，默认监听回环，情报正文先进入隔离区。对部署者的主要风险是：该提交没有内核级沙箱，默认镜像以 root 运行并把宿主机的 `./data` 与 `./skills` 可写挂入，未命中规则的 shell 默认放行；MISP/TAXII 凭据与 LLM 密钥以明文落在数据库；更新与默认镜像指向 `jiwoochris/artex-global` 的浮动标签，校验和与二进制同源且无签名。

发现：高 1、中 5、低 3。供应链恶意包结论为「未发现问题」（查询集合没有 MAL- 记录，查询未命中不等于已证明无恶意）；已知漏洞结论为「已确认」若干依赖版本低于 OSV 修复线，默认可达性另有未核实项。

| 级别 | 数量 | id |
|---|---|---|
| 高 | 1 | ULTRA-01 |
| 中 | 5 | ULTRA-02、ULTRA-03、ULTRA-04、ULTRA-05、ULTRA-06 |
| 低 | 3 | ULTRA-07、ULTRA-08、ULTRA-09 |

## 上游未审计提交

parent `main` @ `e71b3b3cc66435c99a406b46b704ac3c57145401`（2026-12-14 22:17:20 香港时间，作者 jie）比本基准新。`git merge-base` 等于本基准，fork 相对 parent 为 0 领先、5 落后，两棵树不同。这 5 个提交不并入本单结论。

- `5c2e0a9`（2026-12-14 10:42:39 香港时间，markmini1234）：情报结论、MISP、凭据加密。范围含 `security/intel/`、`security/secretbox/`、`security/policy/assess.go`、`guard/risk.go`、`db/security_intel.go`、`server/security_intel_pull.go`、威胁情报页面。
- `4e1a44c`（2026-12-14 19:16:16 香港时间，jie）：可选 bubblewrap 沙箱。范围含 `security/sandbox/`、`Dockerfile`、`docker-compose.yml`、`agent/`、`guard/`、`.github/workflows/ci.yml`。
- `649ecf1`（2026-12-14 20:18:01 香港时间，jie）：蜜罐目标评估。范围含 `security/policy/honeypot.go`、`guard/risk.go`、`db/security_honeypot.go`、`server/assets.go`。
- `f580ff6`（2026-12-14 21:12:21 香港时间，jie）：README 蜜罐说明。仅 `README.md`、`README.zh.md`。
- `e71b3b3`（2026-12-14 22:17:20 香港时间，jie）：本地模型网关。范围含 `server/local_gateways.go`、`web/src/app/(main)/system/llm/page.tsx`、README。

合计 5 个提交、75 个文件、+2700/−151 行。其中沙箱与凭据加密只存在于这批未审计提交。

## 1. 概览与源

结论：本 fork 在基准上与 parent 为同一提交，历史从 Autumn-27 的根提交延续，经 `jiwoochris/artex-global` 的当时 HEAD 再增加 25 个提交；与 RuoJi6、failsafe-security、BaaRai 共享同一根提交对象，当前树已经分叉。未见整库历史改写。

- 规模：826 个提交，单一根 `0ef8561411dd1757e41ba3c45d1436e1fd3774f1`。Go 文件 470 个，另有 `web/` 的 TypeScript/React。`go.mod` 模块路径 `github.com/Autumn-27/artex`，Go 版本行 `go 1.26.3`。无子模块。GitHub API 查询时该 fork 的 description 为空，`language` 字段为 null；树内主语言是 Go。许可证文件为 GNU AGPL-3.0 全文。
- 与 parent：GitHub `parent`/`source` 均为 `markmini1234/ARTEX-Ultra`。fork 创建时间 2026-12-14 10:31:43 香港时间（`2026-12-14T02:31:43Z`）。递归关系以 merge-base 为准，不用 GitHub compare 页面。
- 与 `jiwoochris/artex-global`：其 `main` HEAD `06b36d7219244c5e2b6467394f60eca160c785cf`（2026-11-19 23:55:08 香港时间，`2026-11-19T15:55:08Z`）是本基准的祖先。其后 25 个提交留在本树内，已纳入本单。本基准 SHA 不在该仓库。
- 与 RuoJi6/ARTEX、failsafe-security/artex、BaaRai/ARTEX：三仓都含根提交 `0ef85614`，树对象同为 `314812f8dc5989bec1e5adcc9bb0af3f4acfe0ac`，作者 Autumn-27，时间 2026-07-26 16:27:45 香港时间（`2026-07-26T08:27:45Z`），说明 `chore: ARTEX 初始化`。三仓 GitHub 记录均为 `fork: false`。它们的 `main` HEAD 与树都不同于本基准，且 HEAD SHA 不在本仓库：RuoJi6 `c5561957`（2026-12-09 14:18:36 香港时间）、failsafe-security `e4d45ea5`（2026-12-09 18:53:07 香港时间）、BaaRai `59971174`（2026-12-14 23:09:27 香港时间）。`06b36d72` 与本基准不在这三仓。共同证据停在根提交，未做三仓全历史 merge-base。
- Autumn-27/ARTEX：公开 API 返回 404。根提交作者名与模块路径仍指向 Autumn-27。该上游仓库对象本身未核实仍在线。Autumn-27/Norma 存在，`go.mod` 的 `github.com/Autumn-27/norma v0.4.4` 在 proxy.golang.org 上的 origin 为该仓库标签 `v0.4.4`（模块时间 2026-10-13 20:46:07 香港时间，`2026-10-13T12:46:07Z`）。
- 历史形态：826 条中 790 条作者时间与提交者时间相差小于 2 秒。80 条提交者名为 GitHub，符合网页合并。`133f3cf97f2d` 作者 realbrotha、提交者 jiwoochris，时间差约 154 小时，是单笔拣选或改写。根 SHA 在多个仓库保持不变，说明共享前缀没有被整体重写。
- 签名：747 条无签名（`%G? = N`）。79 条带 PGP 签名但本环境没有对应公钥，`git` 状态为 `E`（未能校验）。抽到的 `06b36d72` 签名密钥 ID 为 `B5690EEEBB952194`，签名创建子包时间为 2026-11-19。未把 `E` 写成验签通过。
- 作者计数（`git shortlog`，前几名）：Autumn-27 335、jiwoochris 322、pphua 44、Autumn 41、markmini1234 26、Jiwoo Chris Jung 12、ji ruo 12、RuoJi6 10。许可文本版权行是自由软件基金会对 AGPL 文本的版权；本单未逐文件统计源码版权人。

## 2. 架构

结论：信任边界在「已登录的操作者 API」和「智能体在本机/容器内执行的工具」之间；情报拉取和更新是另外两条出站通道。默认策略把未命中规则的工具调用放行。

- 入口：`cmd/artex` 提供 HTTP API 与嵌入的静态界面，默认 `127.0.0.1:8787`；流量记录代理默认 `127.0.0.1:8788`。数据在 PostgreSQL（`ARTEX_PG_DSN` 或 `config.json`），流量索引用 SQLite。
- 智能体：`agent/` 编排任务，工具实现来自 `github.com/Autumn-27/norma`。`server/assembly.go` 把 Bash 交给该库，并可按智能体打开交互式 shell。自定义脚本在 `server/customtool.go` 里用本机解释器执行。
- 鉴权：`/api/` 经 JWT 与角色权限。`/api/auth/*` 与 `/api/health` 在鉴权中间件外。CORS 默认只放行本机 5173 开发源。
- 情报：操作者登记 http/taxii/file/misp 源后，调度器按间隔外联拉取。解析结果进隔离区，提升后为 `validated`，再到 `approved`、`active`。运行时只消费 `status='active'` 的指标。
- 出站：工具 HTTP 经记录代理；模型请求使用独立客户端。强制白名单默认关闭（`sec_egress_mode` 默认 `off`）。
- 更新：登录后的 `/api/update/apply` 从写死的 GitHub 仓库拉 Release，校验 SHA256 后换装。启动脚本只按退出码 75 重启，不自行下载。

## 3. 代码安全

结论：渗透执行能力是产品功能；对部署者的已确认风险是默认缺少内核隔离、凭据明文、更新源不在本 fork，以及记录代理在容器网络中的暴露面。

### 产品功能（设计内的渗透能力）

- Bash、交互式 shell、自定义 Python 脚本，以及镜像里的 nmap、netcat、telnet 等，用来对已授权目标做侦察和验证。
- 记录代理对目标 TLS 做中间人解密（`SslInsecure: true`），供流量取证。
- 内置拦截规则默认拒绝一批破坏性命令（`rm -rf`、mkfs、DROP、HTTP DELETE 等）。数据外泄管道规则写入数据库时 `enabled=false`。
- 风险引擎默认开启、fail-closed 默认开启。单条弱信号保持放行或只读限制；权重大的信号会暂停或隔离任务。只读模式默认关闭。
- 情报、规则、实验室和签名发布包是平台自身的安全功能，不是对外部目标的利用代码。

### 对部署者与宿主机

见 `findings.json`。高与中的要点：

- ULTRA-01：该提交没有 `security/sandbox`。默认 Compose 不以 hardened 覆盖层启动。镜像未设置 `USER`，进程为 root，并把宿主机 `./data`、`./skills` 可写挂入。未命中规则且裁决器关闭时，工具调用返回允许。
- ULTRA-02：`sec_sources.auth_token` 与 `llm_profiles.api_key` 为数据库明文。列表接口不回显情报令牌。拉取只限制 http(s)，不拒绝内网或链路本地地址。
- ULTRA-03：自更新仓库常量是 `jiwoochris/artex-global`。SHA256SUMS 与 zip 来自同一次 Release，工作流未做签名。Compose 默认镜像标签为 `latest`，无 digest。
- ULTRA-04：镜像 `CMD` 使用 `:8787` 与 `:8788`（容器内所有接口）。记录代理选项里没有认证。Compose 把宿主端口默认发布到 `127.0.0.1`，同一 Docker 网络内的其他容器仍可访问容器内监听地址。
- ULTRA-05：`install.sh` 在操作者确认后执行 `curl | sh` 安装 Docker；镜像构建执行 NodeSource 安装脚本，并以 `@latest` 安装 Playwright 相关包。

低：CI Action 使用浮动主版本标签；`skills/api-recon/scripts/package-lock.json` 全部从 `registry.npmmirror.com` 解析，且 lock 包名与 `package.json` 不一致。JWT 可读自查询参数。主机逃逸检测是命令文本中的字面子串，文档写成了通配。

未见独立分析/遥测上报端点。出站标识主要是情报拉取与自更新的 User-Agent，以及操作者配置的模型和情报源。

## 4. 功能与使用

结论：README「What Ultra adds」里标为 shipped 的情报、守卫、审计、实验室和签名发布，在该提交的代码中有对应实现；内核沙箱与基准镜像路径未见实现。全部未实测。

入口与工作流（只读）：`./artex`（`-addr`、`-data`、`-proxy`）、`start.sh` 守护重启、`install.sh` 选择 Docker 或本地编译、`build.sh` 交叉编译、`docker compose` 使用 `docker-compose.yml`。配置见 `.env.example`、`config.example.json` 与 `ARTEX_*` 环境变量。典型流程是设置数据库与模型、打开本机 8787、用设置令牌完成 `/setup`、再创建任务。未运行。

| README 宣称 | 结论 |
|---|---|
| 情报源、隔离区、审批后才 active | 已实现。提升写入 `validated`（`db/security_intel.go`），`draft→validated→approved→active` |
| http/taxii/file 定时拉取与 `added_after` | 已实现（`security/intel/fetch.go`）。同页后文又把 TAXII pull 列为未交付，该句与代码不一致 |
| MISP `attributes/restSearch` 与 TAXII discovery | 已实现 |
| Sigma/YARA/Suricata 解析且不在此执行引擎 | 已实现（`security/intel/` 下对应解析器；未见引擎执行） |
| STIX 与 IOC 去重 | 已实现（`UNIQUE (tenant_id, type, value_hash)`） |
| 运行时风险评估 | 已实现 |
| 凭据环境隔离 | 已实现于本进程环境。容器 PID 1 仍保留原始环境，见 ULTRA-01 |
| 只读首次接触与 fail-closed | 已实现为开关。只读默认关，fail-closed 默认开 |
| 九类问题域覆盖 | 已实现（`db/class_coverage.go` 与任务 coverage API）。未实测 |
| 带过期时间的放行 | 已实现 |
| 紧急停止与会话纪元 | 已实现 |
| 出站白名单 | 已实现。默认 `off` |
| 主机逃逸信号单条即隔离 | 部分。字面子串且权重 0.9 时会到 critical；文档中的 `/proc/*/environ` 通配在代码中未见 |
| 七种角色与双人审批 | 已实现于 API 权限与提案/验证计划路径。未实测 |
| 哈希链审计与时间线 | 已实现（`security/audit/event.go`） |
| 不可信内容污点 | 已实现（`security/policy/content.go`） |
| 安全实验室、验证计划、连接器导入 | 已实现（对应包与路由存在）。未实测 |
| Ed25519 发布包、回归门、密钥轮换 | 已实现（`security/release/` 与对应路由）。未实测 |
| 每任务内核沙箱 | 未见实现。与 README 后段及 `docs/security-evolution/07-sandbox-and-egress.md` 一致 |
| `docker-compose.bench.yml` 的一键测评镜像 | 未见实现。文件引用 `Dockerfile.bench` 与 `bench/.env`，树内不存在 |
| `docs/security-evolution/02-gap-analysis.md` | 文档与当前树不符。文首写对照提交 `06b36d7`，多条仍标 missing，而当前树已有对应表与代码。不作为本基准的实现结论 |
| 架构长文中的图边与规划器细节 | 部分。目录与主要类型能对上；未逐条核对每一种边，未实测 |

## 5. 编译与部署要求

结论：构建要求写在 `go.mod`、`build.sh` 和 CI 里；运行镜像不在镜像内编译。本环境未编译、未安装、未拉取镜像，不能写成可部署。

- Go：`go.mod` 为 `go 1.26.3`。`build.sh` 文本要求 Go 1.26 或更高。CI `actions/setup-go` 写 `go-version: "1.26"`，实际补丁版本由运行器决定，本单未观察运行器。
- Node：CI web 作业为 Node 22。镜像用 NodeSource 安装 20.x。`web/package.json` 无 `engines`。前端生产路径是 `npm run build:static` 后嵌入 Go 二进制。
- 数据库：Compose 为 `postgres:16-alpine`，无 digest。流量库为 SQLite（`modernc.org/sqlite`）。
- 镜像：构建基座 `python:3.12-slim-bookworm`，无 digest；运行时复制预先编译的 `dist/<arch>/artex`。发布目标为 `ghcr.io/jiwoochris/artex-global`，标签含 `latest`。
- 外网：构建期 apt、NodeSource、npm、Playwright 浏览器；运行期模型 API、可选情报源、可选 GitHub Release。无模型权重随仓库分发。
- 硬件：README 与 Compose 未写最低 CPU、内存或磁盘。此项未覆盖。
- 不符：镜像 `CMD` 的监听地址宽于二进制默认值；bench Compose 指向缺失文件；差距分析文档旧于当前树。

## 6. 供应链

结论见 `audit/ultra/supply-chain.md`。恶意包：未发现问题。已知漏洞：已确认 klauspost/compress、Go 标准库、`golang.org/x/net`、`golang.org/x/crypto` 与 next 的查询版本低于对应修复线；其中 next 的服务端公告对静态导出生产路径的可达性未核实。

## 本单未启用

拓扑全表、部署方案、性能、许可证深挖、私库留存、动态验证、对旧审计的整体重做。未做，报告中不将其写成已完成。用户原话里的多仓库专题页与飞书同步不在本单。
