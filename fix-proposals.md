# 修复建议与落地方案跟踪（Fix Proposals）

> 本文记录拆仓前的验证结果。源码路径以 `blog-rs/blog-rs` 为根，Helm 命令在 `blog-rs/helm-charts` 中执行。

> 状态更新时间：2026-12-23。本文记录早期分析阶段（2026-11 / 2026-12-01）提出的全部修复项、2026-12-16 安全、RESTful、SEO 与部署隔离增强，以及 2026-12-22/23 安全审计与文档对齐的落地状态。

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
| 1. 前端反爬与防盗链 | 网关新增 [security.rs](https://github.com/blog-rs/blog-rs/blob/dev/frontend/gateway/src/security.rs)：拦截扫描器/AI 抓取 UA（当时是"白名单优先"；2026-12-22 改为纯黑名单，见 §3）、图片/字体/媒体 `Referer` & `Sec-Fetch-Site` 防盗链、按 IP 分级限流（429 + `Retry-After`）；同步增强前端 [robots.txt.ts](https://github.com/blog-rs/blog-rs/blob/dev/frontend/src/pages/robots.txt.ts) | 网关单测 + Pingora 实时 HTTP 集成测试 |
| 2. 前后端统一防攻击/防 Exploit | 后端与网关双层部署 `exploit_guard`（拦截路径遍历、NUL 字节、超长 URI、`TRACE` 等非法方法及 `/.env`、`/.git`、`/wp-*`、`*.php`/`*.sql`/`*.map` 探测）、`browser_guard`、统一安全响应头（严格 CSP、`Permissions-Policy`、`COOP`/`CORP`、HTTPS HSTS、认证接口 `Cache-Control: no-store, private`） | 后端路由级中间件单测 + 网关单测 + 实时 HTTP 集成测试 |
| 3. 后端统一 RESTful API | 消除全部 RPC 动词路径与前缀不一致：`/setup`、`/auth/sessions`、`/auth/sessions/current`、`POST /users`、`/auth/2fa/totp`、`/auth/2fa/challenges`、`/auth/2fa/email-codes`、`/auth/2fa/recovery-codes`、`/auth/email-verifications`、`POST /articles/{key}/views`、`PUT /articles/{id}/status`、`GET /comments`、`PATCH /comments/{id}`、`GET /alerts`、`PATCH /alerts/{id}`；同步 OpenAPI、文档、前端、Mock、E2E 与 QA 脚本 | `dump-openapi` + `check:api-copy` + `pnpm verify` + `pnpm e2e`（40/40） |
| 4. 前端 SEO 优化 & 后端防收录 | 前端补齐 Twitter Card、`og:image:alt`、动态 meta 更新、网关文章直达 SEO 注入与反爬 `robots.txt`；后端新增 `GET /robots.txt`（`Disallow: /`），除公开 RSS/Sitemap 外统一附加 `X-Robots-Tag: noindex, nofollow, noarchive, nosnippet, noimageindex`，生产隐藏 `/openapi.json`，网关绝不反代 `/metrics`/`/healthz`/`/readyz`/`/openapi.json` | 后端中间件测试 + 静态产物检查 + Pingora 实时集成测试 |
| 5. Helm Chart 仅开放前端 | 新增 [backend-network-policy.yaml](https://github.com/blog-rs/helm-charts/blob/dev/charts/blog/templates/backend-network-policy.yaml)（默认开启），限制后端 8080 仅接受前端与 smoke Pod 访问；[values.yaml](https://github.com/blog-rs/helm-charts/blob/dev/charts/blog/values.yaml) 与 [values-chickun.yaml](https://github.com/blog-rs/helm-charts/blob/dev/charts/blog/values-chickun.yaml) 默认不绑定后端域名，强制要求显式 `envoyGateway.exposeBackend=true` 才允许配置 `backendHostname` | `helm lint --strict` + `scripts/test_helm_routing.sh` |
| 6. Docker Compose 完整编排与隔离 | 新增根级 [compose.yaml](https://github.com/blog-rs/blog-rs/blob/dev/compose.yaml)、[.env.example](https://github.com/blog-rs/blog-rs/blob/dev/.env.example)、[compose_setup.py](https://github.com/blog-rs/blog-rs/blob/dev/scripts/compose_setup.py) 并加固 [backend/compose.yaml](https://github.com/blog-rs/blog-rs/blob/dev/backend/compose.yaml)：仅 `frontend` 暴露端口，后端/PostgreSQL/Valkey 全部挂载于 `internal: true` 隔离网络且不暴露宿主机端口，挂载 `backend-run:/app/run` 与只读根文件系统 | Compose 隔离断言脚本 + `py_compile` |

## 3. 2026-12-22/23 安全审计与文档对齐

全项目安全审计后落地的修复（均在 `blog-rs/blog-rs`，未提交），以及随后的文档对齐：

| 项 | 修复 | 位置 |
|---|---|---|
| 登录限流 | 拆成「账号」与「账号 + 来源 IP」两级计数（15 分钟内 50 次 / 10 次），避免知道用户名即可锁死对方账号 | `backend/src/service/auth/login.rs` |
| 密码长度封顶 | 4096 字节，超长密码不做哈希直接拒绝 | `backend/src/service/auth/registration.rs`（注册）、`backend/src/service/auth.rs`（登录） |
| JWT `iat` | 明显晚于当前时间的令牌直接拒绝（容忍 5 秒时钟偏差） | `backend/src/auth/token.rs` |
| TOTP 一次性 | 被接受的码在 90 秒窗口内再次提交即拒绝 | `backend/src/api/handlers/account.rs` 及调用它的登录、2FA 管理 handler |
| SMTP 错误信息 | 发送失败统一返回 `503 Email delivery is unavailable`，SMTP 错误文本只进日志 | `backend/src/auth/email.rs` |
| 上传鉴权顺序 | 鉴权与 CSRF 在读请求体之前完成 | `backend/src/api/handlers/admin/upload.rs` |
| Cookie 名称 | `Secure` 开启时用 `__Host-` / `__Secure-` 前缀，读写只认带前缀的名字，旧名字在签发与登出时过期 | `backend/src/api/cookies.rs` 及各读取点 |
| Mermaid 样式清洗 | 渲染前剔除 `@import`、非 `#` 的 `url()`、`expression()`、`-moz-binding`、`behavior` | `frontend/src/lib/markdown/mermaid-client.ts` |
| 网关限流器 | 桶满时淘汰最久未用的桶（不再整体 `clear()`），锁中毒后仍可恢复 | `frontend/gateway/src/security/rate_limit.rs` |
| 网关 UA 策略 | 改为纯黑名单（移除主流搜索引擎白名单） | `frontend/gateway/src/security.rs` |
| 文档对齐 | `backend/docs/API.md`（及 `frontend/API.md` 副本）、`docs/backend/DESIGN.md`、`docs/backend/blog-backend-ai-prompt.md`、`docs/frontend/frontend-design.md`、本文件与 `docs/code-analysis-report.md` 按代码逐条核对 | 见各文件 |

| 错误文案与契约 | `PATCH /users/{id}` 拒绝 `status` 的提示改为指向真实存在的 `PUT /users/{id}/ban`；`UserData.status` 的说明由 `disabled` 改为 `banned`，登录 `403` 的描述由 `Account disabled` 改为 `Account banned`；`GET /users/me` 的描述不再声称返回会话数 | `backend/src/api/handlers/admin/profile.rs`、`backend/src/api/dto/auth.rs`、`backend/src/api/handlers/auth.rs` |
| 点赞 / 收藏 | 文章不存在或已软删除时 `PUT` 返回 `404` 且不写任何行（原先触发外键冲突返回 `500`）；`DELETE` 仍是幂等的 `200` | `backend/src/repo/social.rs`、`backend/src/api/handlers/account/reactions.rs` |

> 审计中发现但**未修改**的实现问题（`csp.extra_directives` 无消费者、邮箱 2FA 无法启用、`GET /media` 向所有有发文权限的用户列出全部上传等）
> 见 `docs/backend/DESIGN.md` 各节的「落地注」。
