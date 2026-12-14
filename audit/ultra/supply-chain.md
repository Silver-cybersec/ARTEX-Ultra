# 供应链

- 基准：`c7e7e50efb6cd4922937d74c550eff3351589436`（Silver-cybersec/ARTEX-Ultra）
- 查询时间：2026-12-14 23:10:59–23:17:17 香港时间（Asia/Hong_Kong，UTC+8）
- OSV：`https://api.osv.dev/v1/querybatch` 与若干 `/v1/vulns/{id}`，只读。未执行 `go mod download`、`npm ci`，未拉取镜像层。
- 结论用词只使用：未发现问题、可疑、已确认、未核实。查询没有命中不等于已证明无恶意。

## 7a 依赖是否恶意

结论：未发现问题。已查询的版本没有返回 MAL- 记录。`skills/api-recon/scripts/package-lock.json` 的解析主机与包名不一致，来源标为可疑，字节内容未经本环境下载核对，不升为已确认恶意。

- Go 直接依赖与抽查的间接模块（norma、jwt、uuid、pgx、compress、go-mitmproxy、dns、dnsx、stdlib、x/net、x/crypto、sqlite、bluemonday、yaml.v3、gorilla/websocket）的 OSV 结果中没有 MAL- 编号。
- npm 的 next@16.2.9、react@19.2.7、react-dom@19.2.7、puppeteer-core@23.11.1 同样没有 MAL-。
- 全库 `go.mod` 无 `replace`。`github.com/Autumn-27/norma v0.4.4` 不是被换名的 replace。proxy.golang.org 的 `.info` 给出 Origin `https://github.com/Autumn-27/norma`，标签 `v0.4.4`，Git 哈希 `70d12d96de11030137b968e7637385fb09529109`，时间 2026-10-13 20:46:07 香港时间（`2026-10-13T12:46:07Z`）。该仓库公开存在，Apache-2.0，查询时 `pushed_at` 为 2026-12-09 09:39:51 香港时间。
- 未见第二套模块路径冒充 norma 或 artex。Bash 的具体实现在该模块内，本单未下载模块源码，其内部行为标为未核实；本仓库只确认了调用点。

## 7b 已知漏洞

结论：已确认下列版本低于 OSV 给出的修复线。默认可达性对 zstd 调用点为「库已被本仓 import」；对 Go HTTP/2、x/net html、x/crypto ssh 与 next 服务端公告为未核实。无 MAL-。

| 依赖 | 本树版本 | OSV 结论 | 修复线（查询所见） | 本仓调用 |
|---|---|---|---|---|
| github.com/klauspost/compress | 1.18.6 | 已确认 | s2 越界读 GO-2026-5841 / GHSA-259r-337f-4rfw 修复 1.18.7；zstd 双块帧崩溃 GO-2026-6865 / GHSA-fpmh-frq8-7rj8 修复 1.20.2 | `server/skill_zip.go`、`server/task_archive_package.go` import zstd。能否用恶意帧触发未动态验证 |
| stdlib（go.mod 的 go 行） | 1.26.3 | 已确认版本受影响 | 多项 net/http 问题修复于 1.26.9 或 1.26.12，含 GO-2026-6603（HTTP/2 Trailer 内存）、GO-2026-6610、GO-2026-6611、GO-2026-6612、GO-2026-6617、GO-2026-7051（IDNA CPU）、GO-2026-7052（ReverseProxy trailer）。查询共 33 条 GO-2026 编号，此处列出已打开详情的条目 | 默认 `ListenAndServe` 为明文 HTTP。HTTP/2 服务端缺陷的默认可达性未核实 |
| golang.org/x/net | 0.58.0 | 已确认版本低于 html 修复线 | GO-2026-6860、GO-2026-6866 修复 0.62.0 | 本仓直接 import `idna` 与 `publicsuffix`（`db/company_scope.go`、`db/nkey.go`），未见 `x/net/html`。html 公告可达性未核实 |
| golang.org/x/crypto | 0.55.0 | 已确认版本低于 ssh 修复线 | GO-2026-6354、GO-2026-6355 修复 0.56.0。GO-2026-5932 将 openpgp 标为无人维护 | 本仓 `*.go` 未见 `crypto/ssh` 或 `openpgp` import。可达性未核实 |
| next | 16.2.9（lock） | 已确认 OSV 对该版本返回 25 条 | 摘要包括图像优化 RCE（GHSA-2464-fhr4-w9xw、GHSA-2xp9-vwfh-vxw4）、Server Actions、middleware/proxy 绕过、缓存投毒与 SSRF。完整 id：GHSA-2464-fhr4-w9xw、GHSA-2xp9-vwfh-vxw4、GHSA-39w2-rjm5-chcv、GHSA-4633-3j49-mh5q、GHSA-4c39-4ccg-62r3、GHSA-4jqv-mc3x-m676、GHSA-673q-mjm6-r5xr、GHSA-68g3-v927-f742、GHSA-6gpp-xcg3-4w24、GHSA-7qx7-33qx-rqx2、GHSA-89xv-2m56-2m9x、GHSA-955p-x3mx-jcvp、GHSA-cjq9-62q9-8jv4、GHSA-f3mh-rxg3-f5g2、GHSA-f87g-xv8r-7p7x、GHSA-m99w-x7hq-7vfj、GHSA-mcj8-r9mp-w47p、GHSA-p293-qw3h-jr36、GHSA-p3m5-59mp-jv5r、GHSA-p9j2-gv94-2wf4、GHSA-pc58-hwjq-p385、GHSA-q8wf-6r8g-63ch、GHSA-rhh4-g77r-r9qj、GHSA-vc7v-qv4w-wrv8、GHSA-vcvr-r3jv-pc5j | 生产文档路径是静态导出后由 Go 提供页面。这些公告描述 Next 服务端。静态导出是否仍暴露对应端点未核实。`dev.sh` 会启动 next dev，开发模式更接近公告场景 |

查询无漏洞记录的直接项：norma@0.4.4、jwt/v5@5.3.1、uuid@1.6.0、pgx/v5@5.10.0、go-mitmproxy@1.9.2、dns@1.1.72、dnsx@1.2.3、react@19.2.7、react-dom@19.2.7、puppeteer-core@23.11.1、gorilla/websocket@1.5.3、sqlite@1.52.0、bluemonday@1.0.27、yaml.v3@3.0.1。这是「未发现问题」，不是无漏洞证明。go.sum 中其余间接模块未逐条查询，标为未核实。

## (a) 清单与 lock

结论：Go 与两份 npm 清单都有 lock；没有 Python/Rust 依赖清单。

- `go.mod` 直接要求 12 个模块，`go.sum` 159 行、75 个模块路径，含间接依赖。
- `web/package-lock.json` lockfileVersion 3，921 条带 `resolved` 的记录，integrity 缺失 0。
- `skills/api-recon/scripts/package.json` 只依赖 `puppeteer-core`，同目录有 lockfileVersion 3。
- 仓库根目录无 `requirements.txt`、`Cargo.lock`、`pnpm-lock.yaml`、`yarn.lock`。Python 文件是脚本，不是单独的安装清单。

## (b) 版本钉、校验和、直装

结论：Go 与 npm lock 有内容校验和；镜像、Playwright 与 GitHub Action 使用浮动标签。无 `replace`，无 go.mod 中的裸 git URL 直装。

- `go.sum` 使用 h1 摘要。本环境未跑 `go mod verify`。
- web 与 skill 的 lock 记录均含 integrity。本环境未跑 `npm ci`，未核对摘要与 tarball。
- 伪版本只出现在间接要求中（如 govalidator、groupcache），由 go.sum 钉住。
- norma 的来源见 7a，是公开模块版本，不是 replace 换名。

## (c) 包名、安装钩子、镜像源

结论：web 依赖走官方 npm registry。skill lock 的镜像源为可疑。未见已确认的仿冒包名。

- web：全部 `resolved` 主机为 `registry.npmjs.org`。`package.json` 的 `prepare` 为 `husky || true`。lock 中 `hasInstallScript` 为真的包是 `@parcel/watcher`、`fsevents`、`@swc/core`、`sharp`。
- skill：85 条 `resolved` 全部为 `registry.npmmirror.com`，无 `hasInstallScript`。lock 的 name 为 `spa-api-recon-runtime`，`package.json` 的 name 为 `api-recon-runtime`。
- 无 `.npmrc`。未发现 npmmirror 以外的第二镜像写在 web lock 中。

## (d) 镜像

结论：标签未固定到 digest。层内容未拉取，不能写成已确认安全。

- `Dockerfile`：`python:3.12-slim-bookworm`，无 digest。
- `docker-compose.yml`：`postgres:16-alpine` 与 `ghcr.io/jiwoochris/artex-global:${ARTEX_TAG:-latest}`，无 digest。`.env.example` 将 `ARTEX_TAG` 设为 `latest`。
- CI 的 Postgres 服务同样是 `postgres:16-alpine`。
- `docker-compose.bench.yml` 引用的 `Dockerfile.bench` 不在树内，该镜像未构成可审计的构建定义。

## (e) 子模块、下载脚本、运行时拉取、更新锚

结论：无子模块。安装与镜像构建包含远程脚本。自更新校验锚与工件来自同一 GitHub Release，没有独立签名。

- 无 `.gitmodules`。
- `install.sh` 第 22 行：`curl -fsSL https://get.docker.com | sh`（操作者确认后）。
- `Dockerfile` 第 20 行：NodeSource `setup_20.x` 管道给 bash；第 28 行全局安装三个 `@latest` npm 包，并 `playwright install` Chromium。
- 运行时：模型地址由配置决定；情报 URL 由操作者登记；自更新只访问 `selfupdate/github.go` 中的 GitHub 主机表。仓库不携带模型权重。
- 更新锚：`SHA256SUMS` 与 zip 同 Release。`release.yml` 在发布作业里生成该文件。没有 cosign/GPG。

## (f) CI

结论：Action 未钉提交 SHA。未见 `pull_request_target`。发布流程生成校验和并上传，不对工件签名。

- 触发：`ci.yml`、`web.yml`、`docs.yml` 为 push 与 pull_request；`detections.yml` 为路径过滤的 push/pull_request；`external-links.yml` 为每周 schedule 与 workflow_dispatch。permissions 在这些检查上为 `contents: read`。
- Release：`contents: write`；docker 作业另有 `packages: write`，使用 `secrets.GITHUB_TOKEN` 登录 ghcr。这是工作流默认令牌，不是把第三方密钥写进仓库。
- 使用的 Action 包括 `actions/checkout@v4`、`actions/setup-go@v5`、`actions/setup-node@v4`、`actions/upload-artifact@v4`、`actions/download-artifact@v4`、`softprops/action-gh-release@v2`、`docker/setup-qemu-action@v3`、`docker/setup-buildx-action@v3`、`docker/login-action@v3`、`docker/metadata-action@v5`、`docker/build-push-action@v6`。
- `ci.yml` 的数据库服务把 `POSTGRES_PASSWORD` 设为 `artex`，只用于该 CI 服务，不是产品默认口令。产品示例在 `.env.example` 写 `change-me-please`，Compose 在变量缺失时会失败插值。

## (g) 查询结果

结论：见 7a 与 7b。OSV 未返回恶意包编号；返回了已知漏洞编号。GHSA 编号来自 OSV 别名，本单没有另开一套漏洞库扫描。

## (h) 维护状态

结论：norma 上游仓库在 2026-12-09 仍有推送。`golang.org/x/crypto/openpgp` 被 OSV 标为无人维护，且本仓源码未见引用。其余 go.sum 模块的维护者状态未核实。

- jwt、pgx、Next、React 未逐个打开其发布频率。不把「流行」写成已核实仍在维护。
