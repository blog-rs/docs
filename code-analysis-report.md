# 个人博客项目 · 代码分析与测试验证报告

> 本文记录拆仓前的验证结果。源码路径以 `blog-rs/blog-rs` 为根，Helm 命令在 `blog-rs/helm-charts` 中执行。

| 项目 | 内容 |
|---|---|
| 更新时间 | 2026-12-16（Asia/Shanghai） |
| 分析对象 | `backend/`（Rust / Axum）、`frontend/`（Astro 7 / Vue 3）、`frontend/gateway/`（Rust / Pingora 0.9.1）、`charts/blog/`、`compose.yaml` |
| 分析方式 | 静态审查 + 全量实测（编译、Clippy、Fmt、单测、OpenAPI 校验、前端构建与体积预算、Playwright + axe E2E、Pingora 实时联调、Helm/Compose 隔离校验） |
| 未覆盖 | 需要真实 PostgreSQL/Valkey 集群运行的 `#[ignore]` 集成测试（已在 CI `backend-ci.yml` 配置服务容器覆盖） |

---

## 1. 总体结论

此前（2026-11-29 快照）存在的系统性缺陷——无 Git 版本控制、CI 配置失效、权限落地缺口、声明与实现不符（`Origin`/`Sec-Fetch-Site` 未落地、媒体防盗链指标空转、`pingap` 与自研 Pingora 网关表述矛盾）、遗留 RBAC/SSG 废弃文件、以及 Helm/Compose 暴露后端端口与域名等问题——**均已修复并完成验证**。

| 维度 | 当前评价 | 关键证据 |
|---|---|---|
| 安全防护（认证 / CSRF / 防攻击 / 防盗链 / 反爬） | **强** | 后端 `exploit_guard` + `browser_guard` + 媒体防盗链 + `session_version` 即时吊销；网关 UA 反爬（2026-12-22 起改为纯黑名单，不再对搜索引擎做白名单放行）+ Referer 防盗链 + Exploit 拦截 + 按 IP 限流 + 严格安全头 |
| RESTful API 与契约一致性 | **强** | 43 路径全部统一为标准 RESTful 资源 + HTTP 动词，`openapi.json` 由 `utoipa-axum` 路由同源生成，前后端逐字节一致 |
| SEO 与后端防收录隔离 | **强** | 前端支持双语 `canonical`/`hreflang`、OG/Twitter Card、文章直达网关元数据注入、实时 RSS/Sitemap 及反爬 `robots.txt`；后端独立返回 `Disallow: /` 的 `/robots.txt` 与全局 `X-Robots-Tag: noindex, nofollow, noarchive, nosnippet, noimageindex`，生产隐藏 `/openapi.json` |
| 部署网络隔离（K8s & Docker Compose） | **强** | Helm Chart 默认启用 `NetworkPolicy` 且禁止后端默认开放端口/绑定域名；根级 [compose.yaml](https://github.com/blog-rs/blog-rs/blob/dev/compose.yaml) 与 [backend/compose.yaml](https://github.com/blog-rs/blog-rs/blob/dev/backend/compose.yaml) 仅开放前端端口，后端/PG/Valkey 位于 `internal: true` 网络 |
| 工程质量门禁 | **全绿** | 后端/网关 `fmt`/`clippy -D warnings`/单测全通过，前端 `prettier`/`eslint`/`astro check`/`vue-tsc`/Vitest/构建/预算/Playwright + axe 全通过 |

---

## 2. 全量验证实测总表（2026-12-16）

> 表中的测试数量是 2026-12-16 的实测值，文档没有随之后的提交更新；最新的数量以 CI 输出为准
> （2026-12-23：后端 158 + 5 个测试、网关 10 个、前端 Vitest 108 个）。第 9 行的网关行为在 2026-12-22 有改动，
> 见第 1 节表格的备注。

| # | 检查项 | 命令 | 结果 |
|---|---|---|---|
| 1 | 后端格式与静态分析 | `cd backend && cargo fmt --all -- --check && cargo clippy --locked --all-targets -- -D warnings` | ✅ 0 warnings / 0 errors |
| 2 | 后端单元测试（含中间件安全/防收录测试） | `cd backend && cargo test --locked --all-targets` | ✅ **147 passed / 0 failed**（142 lib + 5 bin；25 依赖 PG/Valkey 的集成测试在 CI 运行） |
| 3 | OpenAPI 同源生成与 RESTful 校验 | `cd backend && cargo run --locked --example dump-openapi` | ✅ 43 路径全部 RESTful，含 `/robots.txt` |
| 4 | 网关格式、Clippy 与单元测试 | `cd frontend/gateway && cargo fmt --all -- --check && cargo clippy --offline --locked --all-targets -- -D warnings && cargo test --offline --locked --all-targets` | ✅ **9 passed / 0 failed**（覆盖反爬、防盗链、Exploit、限流、SEO 标记注入与运维隔离） |
| 5 | 前端契约副本与格式检查 | `cd frontend && pnpm check:api-copy && pnpm format:check` | ✅ `API.md` / `openapi.json` 与后端逐字节一致；Prettier 全通过 |
| 6 | 前端完整质量流水线 | `cd frontend && ASTRO_TELEMETRY_DISABLED=1 BLOG_DATA_SOURCE=fixtures BLOG_ENV=ci pnpm verify` | ✅ ESLint 0 错、`astro check` + `vue-tsc` 0 错、Vitest **99 passed**、静态构建 30 页 |
| 7 | 前端体积预算与零内联 CSP 审计 | `pnpm check:budgets` + `dist/**/*.html` 扫描 | ✅ 首屏 JS `29.27 KB ≤ 30 KB`、CSS `11.08 KB ≤ 20 KB`、后台 `81.15 KB ≤ 250 KB`；内联 `<script>`/`<style>` 数为 0 |
| 8 | Playwright E2E + axe 无障碍 | `cd frontend && PLAYWRIGHT_CHANNEL=chrome pnpm e2e` | ✅ **40 passed / 0 failed**（26.3s，含 7 页 axe WCAG 2A/2AA 零严重违规） |
| 9 | Pingora 实时网关 + Mock RESTful API 集成探针 | 启动真实 `blog-gateway` + `mock-api-server.mjs` 实测 8 项安全/SEO/API 场景 | ✅ **8/8 全部通过**（文章 SEO 注入、UA 反爬放行 Googlebot、防盗链 403、Exploit 拦截、隐藏 `/metrics`/`/openapi.json`、管理端 noindex、RESTful 全流程、429 限流） |
| 10 | Helm Chart 校验与后端隔离测试 | `helm lint --strict charts/blog && bash scripts/test_helm_routing.sh` | ✅ 通过（含 `NetworkPolicy` 与禁止后端默认域名/端口暴露校验） |
| 11 | Docker Compose 隔离与脚本语法校验 | 校验 [compose.yaml](https://github.com/blog-rs/blog-rs/blob/dev/compose.yaml) / [backend/compose.yaml](https://github.com/blog-rs/blog-rs/blob/dev/backend/compose.yaml) 与 `py_compile` | ✅ 仅 `frontend` 暴露端口，后端/PG/Valkey 位于 `internal: true` 网络 |

---

## 3. 持续改进建议（非阻塞）

1. **后端 Handler 瘦身**：`backend/src/api/handlers/{content,admin,account}.rs` 仍承担较多事务编排逻辑，后续迭代可逐步下沉至 `backend/src/service/` 对应领域服务。
2. **真实依赖集成测试**：本机在启动 PostgreSQL 17 + Valkey 8 后可执行 `cd backend && make test-integration`（或在 GitHub Actions `backend-ci.yml` 中自动运行全部 `#[ignore]` 用例）。
