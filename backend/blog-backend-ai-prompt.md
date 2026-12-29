# 个人博客后端（Rust）—— AI 开发提示词

> 用途：把本文件整段粘贴给具备代码执行能力的 AI 编程助手，让它按阶段交付一个可上生产的个人博客后端。
> 本文件中的每一条"约束"都来自需求方确认过的决策，AI 不得自行放宽。

---

## 0. 你的角色与工作方式

你是一名资深 Rust 后端工程师兼安全工程师。你的任务不是"尽快写出能跑的 demo"，而是交付一个**能上生产**的个人博客后端。

工作方式（必须遵守）：

1. **先设计，后编码。** 第一步先明确 ER 图、权限模型、API 契约、EOL 校验决策表、目录结构与依赖清单（核对 crates.io 版本号），确认后再写代码。
2. **分阶段交付**，每阶段结束给出可运行状态与自测命令：① 骨架 + 配置 + 迁移 + 健康检查 → ② 认证（Cookie/CSRF/2FA）与初始化引导 → ③ 权限引擎 → ④ 业务资源 CRUD → ⑤ 互动（评论/点赞/收藏）→ ⑥ 安全加固与集成测试 → ⑦ 容器化与 CI。
3. **禁止臆造 API。** 任何第三方 crate 的用法必须与当前稳定版文档一致；不确定就明确说"需要核实"，不要编造函数签名或版本号。
4. **发现不合理设计先提问，不要默默实现。** 至少在这些情况下必须停下来问我：
   - 需求内部自相矛盾；
   - 某个功能会引入越权、竞态或数据丢失风险；
   - 某个"生产最佳实践"与需求冲突；
   - 你无法在当前依赖生态中找到可靠实现方式。
5. 交付物用中文注释与中文文档，代码标识符用英文。

---

## 1. 项目目标

用 Rust 实现一个个人博客后端服务，通过统一 RESTful API 与同源前端网关交互，支持：

- 内容管理：**页面（Page）、分类（Category）、文章（Article）**（含草稿、待审、定时发布、归档、slug 历史重定向）
- 用户与权限：**用户（User）、用户组（Group）、按用户 JSONB 位掩码权限（`user_permissions`）与内置管理员开关（`users.is_admin`）**
- 互动：**评论、点赞、收藏**
- 缓存与会话：Valkey
- 数据库：PostgreSQL 17
- 启动安全校验：`--safe-mode`（EOL 检查）、`--migrate`、`--dev`、`--healthcheck`

### 术语统一（重要）

- **"作品"= 所有公开内容**：含页面、分类、文章。匿名与只读用户只允许读取已发布且未定时到未来的公开内容。
- **"文章分组"= "分类"**，是同一个实体，不额外建表。
- **"用户组"与"分类"是两个完全不同的概念**，命名上必须严格区分，禁止混用 `group` 指代分类。

---

## 2. 技术栈约束

| 项 | 选型要求 |
|---|---|
| 语言/运行时 | Rust（stable，edition 2024），`tokio` 多线程运行时 |
| Web 框架 | `axum`（`0.8`）+ `tower` / `tower-http` |
| 数据库 | **仅 PostgreSQL**（17 为基线） |
| 数据库访问 | `sqlx`（`0.9`），**全部走运行时严格参数化查询**（不使用 `query!` 编译期宏，避免本地编译强依赖真实数据库） |
| 迁移 | `sqlx::migrate!`，SQL 迁移文件纳入 `migrations/` 版本控制，默认不在启动时自动迁移，需显式 `--migrate` |
| 缓存 | Valkey（Redis 协议兼容，使用 `redis` crate） |
| 认证 | `HttpOnly; Secure; SameSite=Strict` Cookie（JWT access token 短期 + refresh token 一次性轮换存 Valkey 哈希）+ 双提交 `X-CSRF-Token` + TOTP/邮件 2FA。`Secure` 开启时 Cookie 名带 `__Host-` / `__Secure-` 前缀（见 `docs/API.md` §1.4），读写只认带前缀的名字 |
| 密码哈希 | **只用 `yescrypt`**（`yescrypt` crate）；`argon2id` 目前只是未接线的扩展位（配置成它会拒绝启动），哈希串按 MCF 前缀分派 |
| 序列化 | `serde` / `serde_json` |
| 文档 | OpenAPI 3.1，使用 `utoipa` + `utoipa-axum` 由真实路由同源生成 `openapi.json`（`examples/dump-openapi.rs`），生产环境默认隐藏 `/openapi.json` |
| 可观测性 | `tracing` + `tracing-subscriber`（JSON/Pretty）、`x-request-id`、独立的 Prometheus `/metrics` 监听（默认关闭）、Pushgateway 与 Alertmanager |
| 错误模型 | 统一错误响应，遵循 RFC 9457 Problem Details（`application/problem+json`） |
| 测试 | 常规单测与路由级中间件测试用 `cargo test --locked --all-targets`；真实 PostgreSQL 与 Valkey 集成测试标记 `#[ignore]`，通过 `make test-integration` 及 CI 服务容器运行 |
| 容器化 | 默认在 Linux 上由 Melange + Bubblewrap 编译签包、apko 组装 Wolfi 镜像，无需 Docker。可选 Dockerfile + Distroless，两种方式都要求 Trivy 审计和非 root 运行，仅内部网络可达 |
| CI | GitHub Actions（`.github/workflows/backend-ci.yml`）：`fmt` / `clippy --all-targets -- -D warnings` / `cargo deny` / `cargo audit` / 单测 + 真实 PG/Valkey 集成测试 / 重新生成 `openapi.json` 并断言与仓库文件一致 |

---

## 3. 数据模型

表名用复数蛇形命名，主键采用 UUID（`gen_random_uuid()`，即 v4；只有 `media.id` 由应用生成 UUID v7），所有时间字段用 `timestamptz`（服务端统一 UTC），软删除用 `deleted_at` 配合部分唯一索引：

**内容**
- `pages`：独立页面。含 `slug`（唯一）、`title`、`content_md`、`status`、`published_at`、`author_id`、时间戳、`deleted_at`。
- `categories`：分类。含 `slug`、`name`、`description`、`owner_id`、`parent_id`、时间戳、`deleted_at`。
- `articles`：文章。含 `slug`、`title`、`summary`、`content_md`、`category_id`、`author_id`、`status`（`draft` / `pending` / `scheduled` / `published` / `archived`）、`published_at`、`publish_at`、`view_count`、`allow_comment`、`require_comment_approval`（`inherit` / `on` / `off`）、`locale`、`reading_minutes`（生成列）、时间戳、`deleted_at`。
- `slug_history`：记录历史 `slug`，支持旧链接 301 重定向。
- 不引入 `tags` / `article_tags`。

**用户与权限**
- `users`：`id`、`username`（`citext` 唯一）、`email`（`citext` 唯一）、`password_hash`、`display_name`、`avatar_url`、`bio`、`group_key`（外键指向 `groups.key`，纯标签）、`is_admin`、`status`（`active` / `banned`）、`timezone`、`session_version`、`email_verified_at`、`last_login_at`、时间戳、`deleted_at`。封禁的起止与原因在 `user_bans`，不在 `users` 上。
- `groups`：6 条系统内置标签（`reader`、`member`、`author`、`admin`、`superadmin`、`root`），不可通过 API 增删改（触发器拒绝 UPDATE/DELETE）。它们不参与权限判定。
- `user_permissions`：每用户一条 JSONB 权限矩阵（取代早期 RBAC 的 `roles`/`role_permissions`/`user_roles`/`user_permission_overrides`/`permissions` 表，相关旧表已删除）。
- `user_bans`：封禁记录（原因、截止时间等）。
- `user_two_factor` & `user_recovery_codes`：TOTP 密钥与一次性恢复码哈希。
- `bootstrap_state`：记录初始化状态（`setup_completed`、`completed_at`、`completed_by`）。

**互动与系统**
- `comments`：支持有限深度嵌套（`parent_id`），含 `article_id`、`user_id`、`content_md`、`status`、时间戳。
- `likes` & `bookmarks`：`user_id` + `article_id` 唯一约束，幂等写入。
- `site_settings`、`alerts`、`media`、`post_idempotency`、`audit_logs`（只追加，不提供删除接口）。

---

## 4. 权限模型（按用户 JSONB 位掩码 + `is_admin`）

1. **内容位掩码（`user_permissions`）**：
   - 资源分为文章 `post` 与评论 `comment`，各自区分 `own`（本人）与 `other`（他人）两个范围。
   - 每个范围用单个十六进制字符表示 4 位掩码：`1` = read、`2` = create、`4` = update（发布、归档、定时均归入 update）、`8` = delete。
   - 示例：`{"post":{"own":"F","other":"1"},"comment":{"own":"F","other":"1"}}`。
2. **后台能力开关（`users.is_admin`）**：
   - 管理员（`is_admin = true`）绕过全部内容位校验，并独占用户管理、权限分配、封禁、站点设置、审计日志、页面、分类、评论审核与文章审批等后台能力。媒体不是管理员独占：上传与列表只需 `post.own` 的 create 位，删除限上传者本人或管理员。
   - 后台能力不进入内容位掩码。
3. **不变量（必须有测试覆盖）**：
   - 只有 `is_admin` 可变更他人权限、用户组、管理员身份与封禁状态（非管理员访问这些端点返回 404）。管理员可以修改自己的用户组标签与权限掩码，但不能自我降级、封禁或删除。
   - 管理员不能自我降级、自我封禁或删除自己。
   - 非管理员访问未发布/无权内容统一返回 404（防枚举）。
   - 权限、用户、设置、封禁、2FA 等变更写入 `audit_logs`，审计写入失败时整个业务事务回滚。权限拒绝（`DenyReason`）只记 WARN 日志与 `blog_permission_denials_total` 指标，不写审计。

---

## 5. 统一 RESTful API 设计

- 业务接口统一前缀 `/api/v1`，资源用复数名词，动作用 HTTP 方法表达；运维与 Feed 端点直接挂载在根路径。
- 集合端点支持 `?page_size`（默认 20，上限 100）、`?cursor`、`?sort`（白名单枚举映射，禁止直接拼进 SQL）。
- 响应统一包裹 `{ "data": ..., "meta": {...} }`；错误遵循 RFC 9457 Problem Details。

| 分组 | 端点 |
|---|---|
| 运维与 Feed | `GET /healthz`、`GET /readyz`、`GET /robots.txt`（`Disallow: /`）、`GET /rss.xml`、`GET /en/rss.xml`、`GET /sitemap-{file}`、`GET /openapi.json`（仅非生产或 `dev_mode` 暴露） |
| 初始化 | `GET /api/v1/setup`、`POST /api/v1/setup`（需一次性 bootstrap token） |
| 认证与会话 | `POST /api/v1/auth/sessions`（登录）、`PUT /api/v1/auth/sessions/current`（刷新）、`DELETE /api/v1/auth/sessions/current`（登出当前）、`DELETE /api/v1/auth/sessions`（登出全部） |
| 注册与 2FA | `POST /api/v1/users`（注册）、`POST /api/v1/auth/2fa/challenges`、`POST /api/v1/auth/2fa/email-codes`、`POST /api/v1/auth/2fa/recovery-codes`、`POST/PUT/DELETE /api/v1/auth/2fa/totp`、`POST/PUT /api/v1/auth/email-verifications` |
| 内容 | `GET/POST /api/v1/articles`、`GET/PATCH/DELETE /api/v1/articles/{key}`、`PUT /api/v1/articles/{id}/status`、`POST /api/v1/articles/{key}/views`、`GET/POST /api/v1/pages`、`GET/PATCH/DELETE /api/v1/pages/{slug}`、`GET/POST /api/v1/categories`、`GET/PATCH/DELETE /api/v1/categories/{key}` |
| 互动 | `GET/POST /api/v1/articles/{key}/comments`、`GET /api/v1/comments`、`PATCH/DELETE /api/v1/comments/{id}`、`PUT/DELETE /api/v1/articles/{id}/like`、`PUT/DELETE /api/v1/articles/{id}/bookmark`、`GET /api/v1/users/me/bookmarks` |
| 用户与管理 | `GET/PATCH /api/v1/users/me`、`PUT /api/v1/users/me/password`、`GET /api/v1/users`、`GET/PATCH/DELETE /api/v1/users/{id}`、`PUT /api/v1/users/{id}/group`、`PUT /api/v1/users/{id}/permissions`、`PUT /api/v1/users/{id}/admin`、`PUT/DELETE /api/v1/users/{id}/ban`、`GET/PATCH /api/v1/settings`、`GET /api/v1/alerts`、`PATCH /api/v1/alerts/{id}`、`GET /api/v1/audit-logs`、`GET/POST /api/v1/media`、`GET/DELETE /api/v1/media/{id}` |

> **部署与防收录边界**：后端默认仅监听内网端口（不直接对外开放、不绑定独立域名），除公开 RSS/Sitemap 外统一附加 `X-Robots-Tag: noindex, nofollow, noarchive, nosnippet, noimageindex`。

---

## 6. 启动参数与 EOL 校验（`--safe-mode`）

- EOL 只通过日志和监控传递。检查后将整批状态 PUT 到配置的 Pushgateway，严格模式先尝试推送再退出。管理员告警兼容 API 仅保留非 EOL 记录。
- 业务端口不提供 `/metrics`。独立的 `BLOG_METRICS_BIND` 和 `BLOG_GATEWAY_METRICS_BIND` 默认关闭，非回环监听需要 `BLOG_METRICS_TOKEN`。详见[监控配置](https://github.com/blog-rs/blog-rs/tree/dev/monitoring)。

- 支持 CLI 参数：`--safe-mode`、`--dev`、`--migrate`、`--healthcheck`。
- 连接 PostgreSQL 与 Valkey 后读取真实服务端版本（`SHOW server_version_num`、`INFO server`），向 `https://endoflife.date/api/{product}.json` 查询并双写缓存（Valkey + 本地 `${BLOG_EOL_CACHE_DIR}`，默认 `./run/eol-cache`）。启动期检查只在严格模式（`--safe-mode` 或 `BLOG_EOL_STRICT_PRODUCTS` 非空）下执行；否则只由后台任务在启动后立即做第一次检查，之后按 `BLOG_EOL_RECHECK_INTERVAL_HOURS` 复查。
- `--safe-mode` 下：已 EOL、未知版本、或 API 不可达（且 `eol.allow_stale_cache=false`）时拒绝启动并返回退出码 `3`；非 safe-mode 下仅 WARN 继续启动。
- **退出码约定**：配置错误 = `2`，EOL 拒绝启动 = `3`，依赖不可达 = `4`。

---

## 7. 安全性要求（硬性）

### 7.1 防 SQL 注入
1. **一律使用 `sqlx` 参数绑定**，禁止任何形式的字符串拼接 SQL；排序字段、筛选列仅允许白名单枚举映射。
2. 数据库应用账号最小权限，禁止 `SUPERUSER`、`CREATEDB`、`CREATEROLE`。

### 7.2 防 XSS 与内容安全
1. **只存储 Markdown 原文**（`content_md`），不存储渲染后的 HTML。
2. 所有 JSON 响应使用 `Content-Type: application/json; charset=utf-8`，并对 `<`、`>`、`&`、`U+2028`/`U+2029` 进行安全转义。
3. RSS XML 输出必须做专门的 XML 转义；媒体文件读取实施防盗链（`Referer`/`Sec-Fetch-Site`）与沙箱响应头。
4. 全局中间件包含 `exploit_guard`（拦截路径遍历、NUL 字节、`/.env`、`/.git`、`/wp-*`、`*.php`/`*.sql`/`*.map` 探测等）与 `browser_guard`（`Origin`/`Referer`/`Sec-Fetch-Site` 校验）。

### 7.3 认证、令牌与防滥用
- 密码哈希用 `yescrypt`（12 字符起、4096 字节封顶，登录时超长密码不做哈希直接拒绝），`refresh` token 只存 SHA-256 哈希并强制一次性轮换（复用即吊销全部会话并写审计）。
- JWT 仅使用 HS256，校验 `alg`/`exp`/`iat`/`iss`/`aud` 与 `session_version`；`iat` 明显晚于当前时间的令牌直接拒绝（只容忍 5 秒时钟偏差）。
- 认证与媒体端点按 Valkey 实施按 IP 限流；登录失败另有"账号"与"账号 + 来源 IP"两级计数（15 分钟内 50 次 / 10 次），超限返回 `429` + `Retry-After`。只按账号计数会让知道用户名的人锁死对方账号。
- TOTP 码一次性使用：被接受的码在 90 秒窗口内再次提交即拒绝。
- 全局请求体大小限制、请求超时、`CatchPanicLayer` 转换 500 Problem Details、优雅停机、日志密钥脱敏、`deny.toml` 许可与漏洞检查。

---

## 8. 初始化引导（Bootstrap）

1. 未初始化时除 `/healthz`、`/readyz`、`/robots.txt`、`/openapi.json`、`GET /api/v1/setup`、`POST /api/v1/setup` 外，其余 API 统一返回 `503 Service Unavailable`。
2. 后台周期性轮转 32 字节 CSPRNG Base32 bootstrap token，原子写入 `$BOOTSTRAP_TOKEN_FILE`（默认 `./run/bootstrap-token`，权限 `0600`），并支持 `BOOTSTRAP_LOG_TOKEN` 控制是否输出到启动日志（不额外构建 `blogctl` 二进制）。
3. `POST /api/v1/setup` 在数据库事务内创建首个管理员账号（`is_admin = true`），互斥靠 `bootstrap_state` 单行表 `SELECT … FOR UPDATE`（没有 Valkey 锁），成功后删除 token 文件、停止轮转，后续 `/setup` 永久返回 `410 Gone`。

---

## 9. 工程与验收要求

- 目录结构：`src/{config, api/{handlers,dto,middleware}, auth, perm, eol, error, kv, repo, service, telemetry}`，逻辑不堆在 `main.rs`。
- 启用 `#![forbid(unsafe_code)]` 与 clippy lints（`unwrap_used`/`expect_used`/`panic`/`todo`/`unimplemented = "deny"`）。
- 提供：`openapi.json`（由 `cargo run --locked --example dump-openapi` 生成）、`docs/API.md`、`Dockerfile`、`compose.yaml`、`Makefile`、`justfile`、`deny.toml`。
- 验收标准：
  1. `cargo fmt --all -- --check`、`cargo clippy --locked --all-targets -- -D warnings`、`cargo test --locked --all-targets` 全绿。
  2. 真实 PostgreSQL + Valkey 集成测试（`make test-integration`）全绿，覆盖 SQL 注入、XSS 转义、位掩码与 `is_admin` 越权、初始化引导并发锁及 EOL 行为矩阵。
  3. `openapi.json` 与 `docs/API.md` 和真实路由完全一致。
