# 修复建议与落地方案跟踪（Fix Proposals）

> 本文记录拆仓前的验证结果。源码路径以 `blog-rs/blog-rs` 为根，Helm 命令在 `blog-rs/helm-charts` 中执行。

> 状态更新时间：2026-12-16。本文记录早期分析阶段（2026-11 / 2026-12-01）提出的全部修复项以及 2026-12-16 安全、RESTful、SEO 与部署隔离增强的落地状态。

## 1. 历史遗留项落地总览

| 编号 | 原问题 | 当前状态 | 落地位置 |
|---|---|---|---|
| P0-1 | 仓库无提交、无版本控制 | ✅ 已解决 | 已建立 Git 仓库与清晰提交历史 |
| P0-2 | `backend-ci.yml` 的 services 缩进错误 | ✅ 已解决 | [.github/workflows/backend-ci.yml](https://github.com/blog-rs/blog-rs/blob/dev/.github/workflows/backend-ci.yml) |
| P0-3 | 网关缺少公共路由回退且文档仍写 `pingap` | ✅ 已解决 | [frontend/gateway/src/main.rs](https://github.com/blog-rs/blog-rs/blob/dev/frontend/gateway/src/main.rs)、[frontend/gateway-design.md](frontend/gateway-design.md) |
| P1-1 | 权限模型从 RBAC 迁至按用户 JSONB 位掩码，遗留旧组件/夹具 | ✅ 已解决 | 已移除 `RolesView.vue`、`fixtures/roles.json`、`fixtures/permissions.json` 与 6 个废弃 SSG 视图 |
| P1-2 | 声明的 `Origin`/`Sec-Fetch-Site` 校验与媒体防盗链未实现 | ✅ 已解决 | [backend/src/api/middleware/mod.rs](https://github.com/blog-rs/blog-rs/blob/dev/backend/src/api/middleware/mod.rs)（`browser_guard`、`check_media_hotlink`）、[backend/src/api/handlers/admin.rs](https://github.com/blog-rs/blog-rs/blob/dev/backend/src/api/handlers/admin.rs) |
| P1-3 | 网关文章 SEO 注入与 `BaseLayout.astro` 弱耦合 | ✅ 已解决 | 在 [BaseLayout.astro](https://github.com/blog-rs/blog-rs/blob/dev/frontend/src/layouts/BaseLayout.astro) 增加显式 `<!--blog:seo-head:start/end-->` 标记并由 [article.rs](https://github.com/blog-rs/blog-rs/blob/dev/frontend/gateway/src/article.rs) 优先解析 |

## 2. 2026-12-16 新增能力与加固清单

| 需求 | 实现摘要 | 验证方式 |
|---|---|---|
| 1. 前端反爬与防盗链 | 网关新增 [security.rs](https://github.com/blog-rs/blog-rs/blob/dev/frontend/gateway/src/security.rs)：拦截扫描器/AI 抓取 UA（放行 Googlebot/Bingbot 等主流搜索引擎）、图片/字体/媒体 `Referer` & `Sec-Fetch-Site` 防盗链、按 IP 分级限流（429 + `Retry-After`）；同步增强前端 [robots.txt.ts](https://github.com/blog-rs/blog-rs/blob/dev/frontend/src/pages/robots.txt.ts) | 网关单测 + Pingora 实时 HTTP 集成测试 |
| 2. 前后端统一防攻击/防 Exploit | 后端与网关双层部署 `exploit_guard`（拦截路径遍历、NUL 字节、超长 URI、`TRACE` 等非法方法及 `/.env`、`/.git`、`/wp-*`、`*.php`/`*.sql`/`*.map` 探测）、`browser_guard`、统一安全响应头（严格 CSP、`Permissions-Policy`、`COOP`/`CORP`、HTTPS HSTS、认证接口 `Cache-Control: no-store, private`） | 后端路由级中间件单测 + 网关单测 + 实时 HTTP 集成测试 |
| 3. 后端统一 RESTful API | 消除全部 RPC 动词路径与前缀不一致：`/setup`、`/auth/sessions`、`/auth/sessions/current`、`POST /users`、`/auth/2fa/totp`、`/auth/2fa/challenges`、`/auth/2fa/email-codes`、`/auth/2fa/recovery-codes`、`/auth/email-verifications`、`POST /articles/{key}/views`、`PUT /articles/{id}/status`、`GET /comments`、`PATCH /comments/{id}`、`GET /alerts`、`PATCH /alerts/{id}`；同步 OpenAPI、文档、前端、Mock、E2E 与 QA 脚本 | `dump-openapi` + `check:api-copy` + `pnpm verify` + `pnpm e2e`（40/40） |
| 4. 前端 SEO 优化 & 后端防收录 | 前端补齐 Twitter Card、`og:image:alt`、动态 meta 更新、网关文章直达 SEO 注入与反爬 `robots.txt`；后端新增 `GET /robots.txt`（`Disallow: /`），除公开 RSS/Sitemap 外统一附加 `X-Robots-Tag: noindex, nofollow, noarchive, nosnippet, noimageindex`，生产隐藏 `/openapi.json`，网关绝不反代 `/metrics`/`/healthz`/`/readyz`/`/openapi.json` | 后端中间件测试 + 静态产物检查 + Pingora 实时集成测试 |
| 5. Helm Chart 仅开放前端 | 新增 [backend-network-policy.yaml](https://github.com/blog-rs/helm-charts/blob/dev/charts/blog/templates/backend-network-policy.yaml)（默认开启），限制后端 8080 仅接受前端与 smoke Pod 访问；[values.yaml](https://github.com/blog-rs/helm-charts/blob/dev/charts/blog/values.yaml) 与 [values-chickun.yaml](https://github.com/blog-rs/helm-charts/blob/dev/charts/blog/values-chickun.yaml) 默认不绑定后端域名，强制要求显式 `envoyGateway.exposeBackend=true` 才允许配置 `backendHostname` | `helm lint --strict` + `scripts/test_helm_routing.sh` |
| 6. Docker Compose 完整编排与隔离 | 新增根级 [compose.yaml](https://github.com/blog-rs/blog-rs/blob/dev/compose.yaml)、[.env.example](https://github.com/blog-rs/blog-rs/blob/dev/.env.example)、[compose_setup.py](https://github.com/blog-rs/blog-rs/blob/dev/scripts/compose_setup.py) 并加固 [backend/compose.yaml](https://github.com/blog-rs/blog-rs/blob/dev/backend/compose.yaml)：仅 `frontend` 暴露端口，后端/PostgreSQL/Valkey 全部挂载于 `internal: true` 隔离网络且不暴露宿主机端口，挂载 `backend-run:/app/run` 与只读根文件系统 | Compose 隔离断言脚本 + `py_compile` |
