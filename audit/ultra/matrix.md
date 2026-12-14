# 验收矩阵

- 基准：`c7e7e50efb6cd4922937d74c550eff3351589436`
- 查询时间：2026-12-14 23:10:59–23:17:17 香港时间（Asia/Hong_Kong，UTC+8）
- 证据列只指向已读文件、已执行的 git 对比或已返回的只读 API。未做的项写在「未覆盖」。

| 需求 | 检查项 | 证据 | 结论 | 未覆盖 |
|---|---|---|---|---|
| 1 仓库身份 | fork、默认分支、简介、语言、许可证 | GitHub API：fork=true，parent=`markmini1234/ARTEX-Ultra`，default_branch=main，description=null，language=null，license=AGPL-3.0。树内 `LICENSE`、`go.mod` | 身份与派工一致。API 的 language 字段为空，源码主语言为 Go | 无 |
| 1 基准 SHA | 开工 HEAD 是否仍为指定提交 | `git rev-parse HEAD` = `c7e7e50efb6cd4922937d74c550eff3351589436`；作者 markmini1234；时间 2026-12-14 10:03:55 香港时间 | 未变化，按该 SHA 审计 | 无 |
| 1 上游关系 | 是否同一提交、领先/落后、树是否相同 | `git merge-base HEAD upstream/main` 等于本 HEAD；`rev-list --count` 为 0 领先、5 落后；两棵树 SHA 不同 | 本 fork 是 parent 的严格祖先提交，不是同一 tip。5 个后续提交未审计 | 未使用 GitHub compare 页面，避免历史分叉误报 |
| 2 范围 | 只做预设代码审计 | 本目录四份交付；未改产品文件 | 按本单执行 | 专题页、飞书同步、ARTEX-CC、artex_failsafe 不在本单 |
| 3 谱系 | 与 Autumn-27/ARTEX、RuoJi6/ARTEX、failsafe-security/artex、BaaRai/ARTEX 的共同提交或树 | 根提交 `0ef85614` 与树 `314812f8` 存在于后三仓。Autumn-27/ARTEX 公开 API 404。`jiwoochris/artex-global` HEAD `06b36d72` 是本基准祖先 | 与三仓共享根对象，当前树已分叉。原仓对象未核实仍在线 | 未拉取三仓全历史做 merge-base |
| 3 历史与签名 | 是否整库改写；签名是否可验 | 单根；790/826 作者时间与提交者时间接近；79 条 `%G? = E`，747 条 `N` | 未见整库改写。签名存在的提交未能在本环境验签 | 未导入公钥，不能把 E 写成有效签名 |
| 3 情报外联 | MISP restSearch、TAXII discovery、`added_after`、凭据、正文信任 | `security/intel/fetch.go`；`db/schema.sql` 的 `auth_token`；`db/security_intel.go` 状态机；`db/security_policy.go` `ActiveIndicators` | 拉取与游标已实现。凭据明文。正文须到 `active` 才进入运行时匹配。拉取无内网地址限制 | 未对真实 MISP/TAXII 服务器发包 |
| 3 更新、遥测、设密、拦截、工具权限 | 对应代码默认值 | `selfupdate/github.go`；全库检索未见分析上报端点；`server/auth.go`；`db/security_policy.go`；`intercept/intercept.go`；`guard/guard.go` | 更新源写死且无签名。未见独立遥测。首次设密有令牌。拦截对未命中规则默认放行。工具在本机/容器执行 | 未实测令牌、审批超时和换装 |
| 4 交付 | 中文报告、矩阵、发现、供应链章、每条发现含仓名与 SHA | 本目录四个文件 | 已写 | 无 |
| 基础 1 概览 | 目录、语言、规模、许可与署名事实 | 顶层 `cmd/` `agent/` `server/` `security/` `web/` 等；826 提交；AGPL-3.0 文件 | 见报告第 1 节 | 未逐文件摘录版权人 |
| 基础 2 架构 | 组件与信任边界 | `cmd/artex/main.go`、`server/server.go`、`agent/`、`traffic/`、`security/` | 见报告第 2 节 | 未画拓扑全表（本单未启用） |
| 基础 3 代码安全 | 危险执行、默认凭据、硬编码密钥、外传、默认策略、隔离、监听、挂载、更新 | 报告第 3 节与 `findings.json` | 高 1、中 5、低 3 | 未动态确认绕过是否成功 |
| 基础 4 功能 | README 逐项对照 | `README.md`「What Ultra adds」与对应 Go 包 | 多数 shipped 项已实现；沙箱与 bench 镜像未见实现；差距分析文档过时 | 未运行界面，未实测 |
| 基础 5 构建 | 版本依据、外网、硬件、文档不符 | `go.mod`、`build.sh`、`Dockerfile`、CI、Compose | 版本有书面依据。未实测。硬件需求文档未写 | 硬件需求未覆盖。未编译 |
| 基础 6a 清单 | 各语言清单与 lock，含间接 | `go.mod`/`go.sum`（75 个模块路径）；`web/package-lock.json`（921 条 resolved）；`skills/api-recon/scripts/package-lock.json`（85 条）。无 Python requirements、无 Cargo/pnpm | 有 lock 的语言已钉住解析结果 | 未把 go.sum 每一条间接模块送入 OSV |
| 基础 6b 钉扎 | 版本、校验和、git/URL 直装 | `go.sum` 含 h1；npm lock 含 integrity，缺失 0。`go.mod` 无 replace。norma 为版本号要求，proxy 给出 git origin | 直接依赖有校验和。镜像与 `@latest`、Action 主版本未钉提交 | 未执行 `go mod verify` / `npm ci` |
| 基础 6c 仿冒与钩子 | 包名、postinstall、非官方源 | web lock 主机只有 `registry.npmjs.org`。skill lock 全部 `registry.npmmirror.com`，包名 `spa-api-recon-runtime` 与 `package.json` 的 `api-recon-runtime` 不同。web `prepare` 为 husky | 镜像源与包名不一致标为可疑来源。未见已确认仿冒包 | 未下载 tarball 比对 integrity |
| 基础 6d 镜像 | 来源、标签、digest | `Dockerfile`、`docker-compose.yml`、`release.yml` | 标签浮动，无 digest。层内容未拉取 | 未拉取镜像层，不能写成层内安全 |
| 基础 6e 远程执行与更新锚 | 子模块、curl\|bash、运行时拉取、更新校验 | 无 `.gitmodules`。`install.sh`、`Dockerfile`。`selfupdate/stage.go` 比对同 Release 的 SHA256SUMS | 有远程脚本与自更新。校验锚与工件同源，无签名 | 未执行这些脚本 |
| 基础 6f CI | Action SHA、密钥、危险触发、发布签名 | `.github/workflows/*.yml`。无 `pull_request_target`。Release 使用 `GITHUB_TOKEN` 登录 ghcr，并在同作业生成 SHA256SUMS | Action 未钉提交 SHA。发布无签名 | 未查看 Actions 运行日志 |
| 基础 6g OSV | 只读漏洞与恶意包查询 | 2026-12-14 23:17 前对 `https://api.osv.dev/v1/querybatch` 的返回，详见供应链章 | 查询集合无 MAL-。多个版本有 GHSA/GO 编号 | 未查询 go.sum 全部间接模块；未做可达性证明 |
| 基础 6h 维护状态 | 主要依赖是否仍维护 | norma 仓库 `pushed_at` 2026-12-09 09:39:51 香港时间（`2026-12-09T01:39:51Z`）。OSV 将 `golang.org/x/crypto/openpgp` 标为无人维护 | norma 近期仍有推送。openpgp 子包为无人维护。本仓 Go 源码未见 import openpgp | 其余模块未逐个查维护者 |
| 7a 依赖是否恶意 | 见供应链章专节 | OSV 对所列版本无 MAL-；源码与 lock 的钩子见上 | 未发现问题。skill lock 来源可疑，不是已确认恶意 | 查询未命中不等于已证明无恶意 |
| 7b 已知漏洞 | 见供应链章专节 | compress、Go 1.26.3、x/net、x/crypto、next 的 OSV 记录 | 已确认版本低于修复线。默认可达性对一部分公告为未核实 | 未升级、未复现 |
| 本单未启用 | 拓扑全表、部署方案、性能、许可证深挖、私库留存、动态验证、旧审计整体重做 | 派工范围 | 本单未启用 | 整项未覆盖 |
