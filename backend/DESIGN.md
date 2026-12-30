# 个人博客后端 —— 设计文档（阶段 0）

> 状态：**已实现并与代码对齐（2026-12-23）**。本文档对应规格书 §0 第 1 条「先设计，后编码」。
> 第 2–9 节保留设计初稿的推演过程；**与代码不一致的地方以各节的「落地注」和第 10–11 节为准**。
> 依赖版本取自 `backend/Cargo.lock`。接口契约的权威来源是应用仓库的 `backend/docs/API.md` 与 `openapi.json`。

---

## 1. 范围与术语复核

| 术语 | 定义 | 对应表 |
|---|---|---|
| 作品（work） | 所有公开内容 = 页面 + 分类 + 文章 | `pages` / `categories` / `articles` |
| 分类（category） | 文章的归属分组。**不叫 group**；只有管理员能增删改 | `categories` |
| 用户组（group） | 6 条系统内置**标签**，不参与任何权限判定 | `groups` |
| 角色（role） | **已删除**（迁移 `0012`）：早期设计里的 allow/deny 差量模板没有实现 | — |

规格书 §1 的术语统一已落实：代码中 `group` 只出现于用户组相关标识符（`group_key`、`PUT /users/{id}/group`、
登录响应里的 `group`），`category` 只出现于分类；数据库表名用 `groups` / `categories`，不存在 `article_groups`。
权限由每用户的 JSONB 位掩码与 `users.is_admin` 决定，见 §4。

---

## 2. 技术选型核对结果

选型全部保持规格书要求，未替换框架。以下为**实际核对过的版本（最新稳定版）**：

| crate | 版本 | 用途 / features |
|---|---|---|
| tokio | 1.54.1 | `rt-multi-thread, macros, signal, net, time, sync, fs, io-util` |
| axum | 0.8.9 | `json, query, macros, http2, original-uri, matched-path` |
| tower | 0.5.3 | `util` |
| tower-http | 0.7.1 | `trace, request-id, timeout, limit, catch-panic` |
| hyper-util | 0.1.21 | `client-legacy, http1, tokio`（EOL 查询的 HTTP 客户端） |
| hyper-rustls | 0.27.10 | `http1, ring, tls12, webpki-tokio`（EOL 查询的 TLS） |
| sqlx | 0.9.1 | `runtime-tokio, tls-rustls-ring, postgres, uuid, json, migrate, macros` |
| serde | 1.0.230 | `derive` |
| serde_json | 1.0.157 | — |
| utoipa | 6.0.0 | `macros, jiff_0_2, uuid` |
| utoipa-axum | 0.3.0 | 路由与 OpenAPI 绑定 |
| tracing | 0.1.44 | — |
| tracing-subscriber | 0.3.23 | `env-filter, json, fmt, time` |
| metrics | 0.24.6 | — |
| metrics-exporter-prometheus | 0.18.3 | 默认特性关闭（不用 `http-listener` 与 push gateway），只用 recorder + `render()` |
| yescrypt | 0.1.0 | `password-hash`；当前唯一的密码哈希实现 |
| jsonwebtoken | 11.1.0 | 只用 HS256；`aws_lc_rs` 后端 |
| uuid | 1.29.3 | `v7, v4, serde` |
| jiff | 1.1.1 | `std, serde, tzdb-bundle-always`，内置 IANA 时区数据 |
| jiff-sqlx | 1.0.0 | `postgres, serde`，适配 PostgreSQL 时间戳 |
| thiserror | 2.0.21 | 领域错误 |
| anyhow | 1.0.105 | 仅 `main` 与启动期 |
| dotenvy | 0.15.7 | `.env` 加载 |
| ipnet | 2.12.2 | `serde`；可信代理 CIDR |
| redis | 1.8.3 | `tokio-comp, connection-manager`（Valkey 走 RESP，兼容） |
| rand | 0.10.4 | CSPRNG（bootstrap / refresh / CSRF 令牌） |
| sha2 | 0.11.0 | refresh token、CSRF、恢复码、验证码的哈希；TOTP 的 HMAC-SHA1/SHA256 |
| subtle | 2.6.1 | 常量时间比较（token 校验） |
| http-body-util | 0.1.5 | 测试中收集响应体 |

上表是 `backend/Cargo.toml` 与 `Cargo.lock` 的实际内容（版本取自锁文件），没有 `[dev-dependencies]`：
集成测试直接用 `sqlx` 与 `redis` 连接外部 PostgreSQL / Valkey（`#[ignore]`，`make test-integration`）。

**已明确不引入**：SeaORM / Diesel（换取编译期 SQL 校验，不换）、`config` 之外的配置框架、
重量级 DI 框架、`tera`/`askama`（v1 不做服务端模板渲染）、`tower_governor`（限流自己基于 Valkey 实现，
因为要求按 IP 与按账号两个维度计数，且失败计数要在窗口内持久存在）。
落地时的两处偏离：密码哈希只用 yescrypt（见 §11.1 注），TOTP 与邮件发送是项目内实现（见 §11.2.1 注、§11.2.2 注），
所以没有引入 `totp-rs`、`aes-gcm`、`zeroize`、`qrcode`、`lettre`；`validator`、`config`、`regex`、`once_cell`、
`url`、`data-encoding`、`clap` 也改由标准库与手写代码完成。

### 2.1 关于「编译期校验宏 vs 严格参数化查询」

§2 原文允许二选一（"必须使用编译期校验的宏查询**或**严格参数化查询"）。本设计选择后者：

- 全部走 `sqlx::query_as::<_, T>(...).bind(...)` 的运行时严格参数化查询，`T: FromRow`；
- 理由 1：`query!` 宏需要在编译期连一个真实 PostgreSQL；交付环境（本机）无 Docker/PG，
  编译期宏会让项目**无法在本机编译与验证**，这与「交付可运行状态」冲突。
- 理由 2：repository trait 抽象要求 SQL 集中在 `repo` 层，运行时查询更容易做方言隔离。
- 补偿措施：① SQL 集中在 `src/repo/*.rs` 与 `src/repo/{articles,catalog,users}/*.rs`，handler 里不放业务 SQL；
  ② 动态部分只允许白名单枚举映射（排序、筛选列）；③ 集成测试在真实 PG 上跑（`tests/*.rs`，`#[ignore]`）；
  ④ `sqlx::migrate!` 仍然在编译期嵌入迁移文件。
- 落地时的三处例外（都在 `src/repo/` 之外，仍是参数化查询）：`src/eol.rs` 读 `SHOW server_version_num`，
  `src/deps.rs` 的就绪探针 `SELECT 1`；`src/api/handlers/admin/access.rs`
  的 `PUT /users/{id}/group` 直接 `UPDATE users SET group_key`。
- `src/repo/catalog/{roles,overrides}.rs` 仍在编译，但它们查询的 `roles` / `user_roles` /
  `user_permission_overrides` 表已被迁移 `0012` 删除，且没有任何调用方——是死代码。

> 若你坚持 `query!` 宏，请在确认时说明，我会改为宏 + `.sqlx/` 离线元数据，代价是本地必须跑 `cargo sqlx prepare`。

---

## 3. 数据模型

### 3.1 主键与时间约定

- **主键：UUID**，列类型 `uuid`，`DEFAULT gen_random_uuid()`（UUID v4）。只有 `media.id` 由应用层
  `Uuid::now_v7()` 生成——设计初稿写的「全部 UUID v7」没有落地，理由（时间有序、不暴露自增规模、
  多实例无需协调序列）仍然成立，但 v4 对本项目的写入量没有可测量的影响。`audit_logs` 与 `alerts` 用
  `bigint GENERATED ALWAYS AS IDENTITY`，因为它们只追加、天然有序，且需要高效的「按时间倒序」分页。
- 所有时间列 `timestamptz`，值由应用层以 UTC 写入；连接层**没有**执行 `SET TIME ZONE 'UTC'`，
  依赖 `timestamptz` 自身不携带时区这一点。
- 软删除 `deleted_at timestamptz`；带软删除的表（`users` / `pages` / `categories` / `articles` / `comments` /
  `likes` / `bookmarks` / `media`）的唯一索引都是部分索引并带 `WHERE deleted_at IS NULL`。
  例外：`users_single_root` 不带该条件（软删除的 root 仍占用唯一名额）；`media.object_key` 是普通 `UNIQUE` 约束。
- 枚举用 PG 原生 enum 类型（`content_status` / `article_status` / `comment_status` / `user_status`）。
- 列表查询一律游标分页：默认 `page_size=20`，上限 100；SQL 用行值比较 `(sort_key, id) < ($1, $2)`，
  避免 offset 深分页。排序字段走白名单枚举。游标格式因端点而异（见 §5 末尾），都是不透明串，客户端原样回传。


### 3.2 ER 图

```mermaid
erDiagram
    groups ||--o{ users : "group_key"
    users ||--o| user_permissions : "user_id"
    users ||--o{ user_bans : "user_id"
    users ||--o| user_two_factor : "user_id"
    users ||--o{ user_recovery_codes : "user_id"
    users ||--o{ pages : "author_id"
    users ||--o{ categories : "owner_id"
    categories ||--o{ categories : "parent_id 最多 2 层"
    categories ||--o{ articles : "category_id 可空"
    users ||--o{ articles : "author_id"
    pages ||--o{ slug_history : "resource_id 无外键"
    articles ||--o{ slug_history : "resource_id 无外键"
    categories ||--o{ slug_history : "resource_id 无外键"
    articles ||--o{ comments : "article_id"
    users ||--o{ comments : "user_id"
    comments ||--o{ comments : "parent_id 最多 1 层回复"
    articles ||--o{ likes : "article_id"
    users ||--o{ likes : "user_id"
    articles ||--o{ bookmarks : "article_id"
    users ||--o{ bookmarks : "user_id"
    users ||--o{ media : "owner_id"
    users ||--o{ site_settings : "updated_by"
    users ||--o{ alerts : "acknowledged_by"
    users ||--o{ audit_logs : "actor_id ON DELETE RESTRICT"
    users ||--o| bootstrap_state : "completed_by"

    groups {
        smallint id PK
        text key UK "reader member author admin superadmin root"
        text name
        text description
        boolean is_system "恒 true"
    }
    users {
        uuid id PK
        citext username UK
        citext email UK
        text password_hash
        text display_name
        text avatar_url "CHECK http(s)"
        text bio
        text group_key FK "纯标签"
        user_status status "active 或 banned"
        text timezone "默认 UTC"
        boolean is_admin "内置管理员开关"
        bigint session_version "改密 封禁 登出全部时递增"
        timestamptz email_verified_at
        timestamptz last_login_at
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }
    user_permissions {
        uuid user_id PK "兼外键"
        jsonb permissions "post 与 comment 各有 own 与 other 的十六进制掩码"
        timestamptz updated_at
        uuid updated_by FK
    }
    user_bans {
        uuid id PK
        uuid user_id FK
        text reason "不超过 500 字符"
        timestamptz banned_at
        timestamptz banned_until "NULL 表示永久"
        timestamptz lifted_at "NULL 表示生效中"
        uuid lifted_by FK
        uuid created_by FK
    }
    user_two_factor {
        uuid user_id PK "兼外键"
        text totp_secret_enc "封存后的 TOTP 密钥"
        timestamptz totp_confirmed_at
        boolean email_enabled "恒 false 没有写入路径"
        timestamptz created_at
        timestamptz updated_at
    }
    user_recovery_codes {
        uuid user_id PK "兼外键"
        text code_hash PK "恢复码的 SHA-256"
        timestamptz used_at
    }
    bootstrap_state {
        boolean id PK "单行 CHECK(id)"
        boolean setup_completed
        timestamptz completed_at
        uuid completed_by FK
        timestamptz token_rotated_at
    }
    pages {
        uuid id PK
        citext slug UK
        text title
        text content_md
        content_status status "draft 或 published"
        timestamptz published_at
        uuid author_id FK
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }
    categories {
        uuid id PK
        citext slug UK
        text name
        text description
        uuid owner_id FK
        uuid parent_id FK "可空 最多 2 层"
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }
    articles {
        uuid id PK
        citext slug UK
        text title
        text summary
        text content_md
        uuid category_id FK "可空"
        uuid author_id FK
        article_status status "draft pending scheduled published archived"
        timestamptz published_at
        timestamptz publish_at
        bigint view_count
        boolean allow_comment
        text require_comment_approval "inherit on off"
        text locale "zh-CN 或 en"
        integer reading_minutes "生成列"
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }
    slug_history {
        text resource_type PK "page article category"
        citext old_slug PK
        uuid resource_id "无外键"
        timestamptz changed_at
    }
    comments {
        uuid id PK
        uuid article_id FK
        uuid user_id FK
        uuid parent_id FK
        smallint depth "0 或 1"
        text content_md
        comment_status status "pending visible hidden deleted"
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }
    likes {
        uuid id PK
        uuid user_id FK
        uuid article_id FK
        timestamptz created_at
        timestamptz deleted_at
    }
    bookmarks {
        uuid id PK
        uuid user_id FK
        uuid article_id FK
        timestamptz created_at
        timestamptz deleted_at
    }
    media {
        uuid id PK "UUID v7"
        uuid owner_id FK
        text storage_backend "local 或 s3 s3 未实现"
        text object_key UK
        bytea sha256 "只存不查重"
        text mime
        integer size_bytes "不超过 2 MiB"
        integer width
        integer height
        timestamptz created_at
        timestamptz deleted_at
    }
    site_settings {
        text key PK "13 个白名单键"
        jsonb value
        uuid updated_by FK
        timestamptz updated_at
    }
    alerts {
        bigint id PK "IDENTITY 只追加"
        text severity "warning 或 critical"
        text kind "eol dependency security"
        text subject
        text message
        jsonb details
        timestamptz created_at
        timestamptz acknowledged_at
        uuid acknowledged_by FK
    }
    audit_logs {
        bigint id PK "IDENTITY 只追加"
        uuid actor_id FK
        text action
        text target_type
        text target_id
        jsonb before "恒为 NULL"
        jsonb after
        inet ip
        text request_id
        timestamptz created_at
    }
    post_idempotency {
        text scope PK
        text key PK
        bytea request_hash
        jsonb response
        timestamptz expires_at "24 小时"
    }
```

### 3.3 关键约束与索引

| 表 | 约束 / 索引 |
|---|---|
| `users` | `UNIQUE (username) WHERE deleted_at IS NULL`、`UNIQUE (email) WHERE deleted_at IS NULL`（citext 大小写不敏感）；**`UNIQUE (group_key) WHERE group_key='root'`**——不带 `deleted_at IS NULL`，所以软删除的 root 仍占用唯一名额，把第二个用户设成 `root` 会撞索引（`500`）；`idx (group_key) WHERE deleted_at IS NULL`、`idx (created_at DESC)`；`CHECK` 用户名 `^[a-z0-9_-]{3,32}$`、邮箱形状、昵称 1–64、简介 ≤2000、头像 `http(s)`、时区 1–64 |
| `groups` | `key UNIQUE`、`CHECK (key ~ '^[a-z][a-z0-9_]*$')`；**触发器 `groups_immutable` 拒绝 UPDATE/DELETE**（语句级） |
| `user_permissions` | PK `(user_id)`；`CHECK` 形状（必须含 `post` / `comment` 各自的 `own` / `other`）；**触发器 `user_permissions_mask`** 要求每个掩码是单个十六进制字符 `0-9A-Fa-f` |
| `user_bans` | `UNIQUE (user_id) WHERE lifted_at IS NULL`（每账号至多一条生效中的封禁，再次封禁是 `UPDATE` 而不是新增行）；`idx (user_id, banned_at DESC)`；`CHECK (banned_until IS NULL OR banned_until > banned_at)` |
| `user_two_factor` / `user_recovery_codes` | PK `(user_id)` / PK `(user_id, code_hash)`；恢复码只存 SHA-256 |
| `pages` | `UNIQUE (slug) WHERE deleted_at IS NULL`；`CHECK` 草稿无 `published_at`、已发布必有；`idx (status, published_at DESC, id DESC)`、`idx (author_id, created_at DESC)`（均带 `WHERE deleted_at IS NULL`） |
| `articles` | `UNIQUE (slug) WHERE deleted_at IS NULL`；**`CHECK article_status_timing`**：草稿与待审的 `publish_at` / `published_at` 均为空，定时只有 `publish_at`，已发布与已归档必须有 `published_at`（不校验 `publish_at` 是否在未来）；`CHECK require_comment_approval IN ('inherit','on','off')`、`CHECK locale IN ('zh-CN','en')`；`idx (status, published_at DESC, id DESC)`、`idx (category_id, published_at DESC)`、`idx (author_id, created_at DESC)`、`idx (publish_at) WHERE status='scheduled'`、`idx (view_count DESC, id DESC)`、标题与正文的 `pg_trgm` GIN 索引 |
| `categories` | `UNIQUE (slug) WHERE deleted_at IS NULL`；`CHECK (parent_id IS NULL OR parent_id <> id)`；**触发器 `categories_depth_guard`** 保证最多 2 层（父节点必须 `parent_id IS NULL`）；`idx (parent_id)`、`idx (owner_id)`、`idx (name, id)` |
| `comments` | `CHECK ((depth = 0) = (parent_id IS NULL))`、`CHECK (depth IN (0,1))`、`CHECK` 正文 1–10000 字符；**触发器 `comments_depth_guard`** 保证 `parent_id` 的 `article_id` 与被回复对象一致、父评论 `depth=0`；`idx (article_id, created_at, id) WHERE deleted_at IS NULL AND status='visible'`、`idx (created_at, id) WHERE status='pending'`、`idx (user_id, created_at DESC)`、`idx (parent_id)` |
| `likes` / `bookmarks` | `UNIQUE (user_id, article_id) WHERE deleted_at IS NULL`；`PUT` 的幂等复活是「先 `UPDATE … SET deleted_at = NULL`，再 `INSERT … WHERE NOT EXISTS`」，不是 `ON CONFLICT` |
| `media` | `object_key UNIQUE`（普通约束）；`CHECK` 字节数 1–2 MiB、类型白名单（表约束仍含 `image/avif`，代码不接受）、宽高为正、像素 ≤ 5000 万、哈希 32 字节；`idx (owner_id, created_at DESC)`、`idx (sha256)` |
| `alerts` | **触发器 `alerts_guard_update`**：拒绝 DELETE，除确认字段外的列不可改，确认不可撤销；`idx (created_at DESC) WHERE acknowledged_at IS NULL`、`idx (kind, created_at DESC)` |
| `audit_logs` | **触发器 `audit_logs_append_only` 拒绝 UPDATE/DELETE**（语句级）；`idx (created_at DESC)`、`(actor_id, created_at DESC)`、`(target_type, target_id, created_at DESC)`；`actor_id` 外键是 `ON DELETE RESTRICT`。迁移里**没有任何 `GRANT` 语句**——「应用账号只被授予 INSERT/SELECT」靠部署时的角色配置，不靠迁移 |
| `slug_history` | PK `(resource_type, old_slug)`；`idx (resource_type, resource_id)`；`resource_id` 没有外键。live 记录查不到时回落到这里：命中 `301`，未命中 `404` |
| `site_settings` | `key` 有 13 个键的白名单 `CHECK`（见 §7）；触发器 `site_settings_touch` 维护 `updated_at` |
| `post_idempotency` | PK `(scope, key)`；`idx (expires_at)`；记录 24 小时后由调度循环清理 |


### 3.4 规格书未列出但设计上必需的补充表

> 规格书 §3 声称「至少包含以下表」。实现里在规格书之外增补的表如下，全部已在迁移中。

| 表 | 为什么需要 |
|---|---|
| `site_settings` | §5 要求 `GET/PATCH /settings`，但规格书 §3 没有对应表 |
| `slug_history` | slug 变更后旧链接 `301`；不做历史表就只能 `404` |
| `user_permissions` | 按用户 JSONB 位掩码的载体（§4.1），取代 RBAC 的角色与覆盖表 |
| `user_bans` | 封禁记录与到期时间（§4.4） |
| `user_two_factor` / `user_recovery_codes` | TOTP 密钥与一次性恢复码（§11.2.1） |
| `alerts` | 历史数据归档与非 EOL 告警兼容接口（§10.9） |
| `media` | 上传文件的元数据（§10.6） |
| `post_idempotency` | `Idempotency-Key` 的 24 小时去重 |
| `bootstrap_state` / `audit_logs` | 初始化状态单行表与只追加审计 |

设计初稿里的 `permissions` 镜像表（「权限点清单，仅供外键完整性」）随角色模型一起在迁移 `0012` 中删除：
位掩码是 JSONB，数据库没有可校验的权限点清单，代码里的 `Resource` / `Scope` / `Action` 枚举是唯一真源。

**明确不加**：`tags` / `article_tags`（规格书默认不引入）、`refresh_tokens` 表（令牌只存 Valkey 哈希）。


### 3.5 Valkey key 设计（不带表，但属于数据模型）

下表是代码里实际使用的键（`backend/src`），不是设计初稿。`<…>` 为变量。窗口类键的 TTL 在**首次写入**时设置，
后续自增不再续期，所以每个窗口是固定长度而不是滑动窗口。

| key | 值 | TTL | 用途 |
|---|---|---|---|
| `auth:rt:<user_id>:<token_id>` | `sha256(secret)` + `:` + 签发时的 `session_version` | `BLOG_REFRESH_TTL_SECS`（7–30 天） | refresh token；一次性轮换 |
| `auth:rt_used:<user_id>:<token_id>` | 同上（原值） | 与原令牌相同 | 已轮换的旧令牌；再次提交即判定复用 → 吊销该用户全部会话 |
| `auth:rt_owner:<token_id>` | `user_id` | 同上 | token_id → 用户 的反向索引（刷新请求只带令牌） |
| `auth:sessions:<user_id>` | 集合，成员为 `token_id` | 无 | 该用户现存会话，"登出全部设备"与复用检测据此清理 |
| `auth:csrf:<user_id>:<token_id>` | CSRF token 的 SHA-256 | 与 refresh token 相同 | 双提交校验的服务端绑定；登出即删除 |
| `auth:2fa:<challenge_id>` | `<user_id>:<剩余次数>` | 5 分钟 | 两步验证挑战；每个挑战 5 次 |
| `auth:2fa-user-attempts:<user_id>` | 计数 | 5 分钟 | 第二阶段每账号 15 次 |
| `auth:2fa-email-send:<user_id>` | 计数 | 60 秒 | 邮箱验证码 60 秒内只发 1 次 |
| `auth:2fa-email-hour:<user_id>` | 计数 | 1 小时 | 邮箱验证码每账号每小时 5 次 |
| `auth:email-otp:<challenge_id>` | 6 位验证码的 SHA-256 | 5 分钟 | 邮箱验证码，只存哈希 |
| `auth:totp-pending:<user_id>` | 封存的待确认 TOTP 密钥 | 10 分钟 | 绑定流程的第一步 |
| `auth:totp-used:<user_id>:<sha256(code)>` | `1` | 90 秒 | 已用过的 TOTP 码，窗口内拒绝重放 |
| `auth:verify:<sha256(token)>` | `user_id` | 24 小时 | 邮箱验证令牌，单次使用 |
| `auth:verify-send:<user_id>` | 计数 | 1 小时 | 验证邮件每账号每小时 3 次 |
| `auth:fail:<username>` | 计数 | 15 分钟 | 登录失败，账号级（50 次封顶） |
| `auth:fail:<username>:src:<ip>` | 计数 | 15 分钟 | 登录失败，账号 + 来源 IP 级（10 次封顶） |
| `bootstrap:invalid:<ip>` | 计数 | 15 分钟 | 引导令牌错误，10 次封顶 |
| `http:rate:<bucket>:<ip>` | 计数 | 60 秒 | 按 IP 的接口限流；`bucket` 是路径或 `api-write` / `api-public-read` / `media` / `article-view` |
| `views:<article_id>:<viewer>` | 计数 | 60 秒 | 阅读计数去重（`viewer` 是用户 id 或 `sha256(ip:UA)`） |
| `eol:cache:<product>` | `{fetched_at, cycles}` | 1 小时 | EOL 查询缓存；键缺失时立即回源 |

没有实现的两类设计：不存在"锁定键"（限流与登录失败都是直接读计数，达到阈值即 `429`），
也没有文章内容缓存（`cache:article:*`）与 `/setup` 的 Valkey 锁（初始化互斥靠 `bootstrap_state` 单行表
`SELECT … FOR UPDATE`，见 `repo/bootstrap.rs`）。幂等键存在 PostgreSQL 的 `post_idempotency` 表里（24 小时），不在 Valkey。

---

## 4. 权限模型（按用户 JSONB 十六进制掩码）

### 4.1 数据结构

每个用户在 `user_permissions.permissions` 中存一个 JSONB 矩阵：

```json
{
  "post":    { "own": "F", "other": "1" },
  "comment": { "own": "F", "other": "1" }
}
```

- 位：`1` 读、`2` 增、`4` 改（发布/归档/定时归入修改）、`8` 删；可叠加（`3` = 读+增，`7` = 读+增+改，`F` = 全部）。
- `own` 作用于自己创建的资源，`other` 作用于他人的资源。
- 掩码必须是单个十六进制字符（大小写均可，首尾空白会被去掉）；数据库 `CHECK` + 触发器兜底，
  API 写入时由 serde 校验，非法值是 `422`（框架的纯文本拒绝）。
- `users.is_admin` 是内置管理员开关：管理员无视内容位掩码，并独占用户管理、站点设置、审计、告警、页面、分类、
  评论审核与文章审批。媒体不是管理员独占：上传与列表只要 `post.own` 的 create 位，删除限上传者本人或管理员。
- `groups` / `users.group_key` 保留为**纯标签**（注册时的默认组、后台展示），不参与任何判定；`GET /users` 也不按组筛选。
- 角色模板、`user_roles`、`user_permission_overrides`、`permissions` 镜像表已在迁移 `0012` 中删除。

### 4.2 判定规则

| 动作 | 要求 |
|---|---|
| 创建文章 | `post.own` 含 `2`；CSRF |
| 修改 / 发布 / 归档 / 定时 | 自己的文章 `post.own` 含 `4`；他人文章 `post.other` 含 `4`；CSRF |
| 删除文章 | 对应范围的 `8`；CSRF |
| 创建评论 | `comment.own` 含 `2`；评论他人文章需 `post.other` 读位；回复他人评论需 `comment.other` 读位；另需已验证邮箱、CSRF，且文章未关闭评论 |
| 删除评论 | 对应范围的 `8`；CSRF |
| 查看草稿 / 待审 | 自己的：`post.own` 读位（`1`）；**他人的：`post.other` 改位（`4`）**；或 `is_admin`。公开内容匿名可读 |
| 点赞 / 收藏 | 登录即可；`PUT` 另需已验证邮箱，`DELETE` 不需要。不检查文章是否可见，但文章不存在或已软删除时 `PUT` 返回 `404` |
| 页面、分类的写操作；评论审核；文章审批 | `is_admin` |
| 媒体上传 / 列表 | `post.own` 含 `2`，或 `is_admin` |
| 媒体删除 | 上传者本人，或 `is_admin` |
| 用户、设置、审计、告警 | `is_admin`（`GET` / `PATCH /users/{id}` 本人也可访问；`GET /settings` 公开） |

判定实现是纯函数：`Principal::can(resource, action, owner_id)`、`can_create`、`can_view_non_public`、
`can_create_comment`（`src/perm/permission.rs`）。拒绝时 `DenyReason` 写进 WARN 日志并计入
`blog_permission_denials_total`，**不写审计**。

### 4.3 审批流程（优化建议的落点）

- 站点设置 `content.post_requires_approval` 控制文章是否需要审批；评论另有 `comment.moderation_enabled`（§10.4）。
- 开启后，非管理员创建的文章进入 `pending` 状态，公开接口不可见，作者本人可见；管理员通过
  `PUT /articles/{id}/status` 提交 `approved` 或 `rejected` 审批（早期设计的 `POST /articles/{id}/approve|reject`
  没有实现）。审批写审计，并禁止作者审批自己的内容（`422`）。
- `approved` 只对 `pending` 或 `draft` 生效，`rejected` 只对 `pending` 生效；对其它状态调用会返回 `200`
  但不改动任何行（§10.5）。
- 审批人与后台能力一样由 `is_admin` 决定，不占用内容位掩码。
- 若将来把审批下放到非管理员：在 `other` 范围增加 `0x10` 位（`"post":{"own":"F","other":"1F"}`），JSON 向后兼容。
  **未实现**。


### 4.4 封禁生命周期

- 封禁记录存放在独立的 `user_bans` 表：每账号至多一条生效中的封禁（`lifted_at IS NULL`），再次封禁是原地
  `UPDATE` 原因与截止时间；`banned_until` 已过的行视为未生效。
- `banned_until IS NULL` 表示永久封禁；`reason` 可选（≤500 字符）。
- `users.status` 是与生效记录同步的账号状态标志（`active` / `banned`），仅用于快速判定。
- 到期自动解封：登录、刷新令牌与每次认证请求都会先清理到期记录（写 `lifted_at`、恢复 `status`）。
- 管理员可随时解封（`DELETE /users/{id}/ban`）或修改生效中的封禁（再次 `PUT /users/{id}/ban`）。
- 被封账号登录返回 `403 account-banned`，携带 `banned_until` 与 `ban_reason`，由后台封禁页展示。

### 4.5 不变量

| # | 不变量 | 实现位置 |
|---|---|---|
| 1 | 只有管理员能变更账号权限/状态 | `admin/authorization.rs::change_access`（非管理员返回 `404`） |
| 2 | 不得降级、封禁或删除自己 | 同上（目标 == actor 时 `403`）；`PUT /users/{id}/group` 与 `PUT /users/{id}/permissions` 不受此限制，可以作用于自己 |
| 3 | 最后一个活跃管理员不可移除 | `count_active_admins` 子查询 + advisory lock |
| 4 | 每次权限/管理员/状态/删除变更必写审计，写失败事务回滚 | 同一事务内 `audit::append` |
| 5 | 掩码格式在数据库与 API 两处校验 | `user_permissions_shape` CHECK + `user_permissions_mask` 触发器 + serde（`Mask::parse_hex`） |
| 6 | 无权限一律返回 404，不泄露资源是否存在 | `CurrentUser::deny`、`ArticleError::Forbidden` 映射、媒体/评论判定 |

---

## 5. API 设计

> 本节按当前路由（`openapi.json`，由 `utoipa-axum` 从真实路由生成）列出。初稿里的 RPC 路径
> （`/auth/login`、`/auth/register`、`/auth/refresh`、`/articles/{id}/publish` 等）已在 RESTful 统一中改写，
> 完整契约见应用仓库的 `backend/docs/API.md`。

- 前缀 `/api/v1`；响应统一 `{ "data": ..., "meta": {...} }`；错误 RFC 9457 `application/problem+json`。
- 认证只用 Cookie：HttpOnly 的 access / refresh 令牌 + 双提交 `X-CSRF-Token`（见 §10.10.1），**没有** `Authorization: Bearer`。
- 所有集合端点：`?page_size`（默认 20，上限 100）、`?cursor`、`?sort`（白名单枚举映射，禁止拼接）。
- 健康与运维（根路径，不带前缀）：

| 方法 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| GET | `/healthz` | 无 | 存活，纯进程检查，不碰依赖 |
| GET | `/readyz` | 无 | 就绪，探测 PG `SELECT 1` + Valkey `PING`，任一失败返回 503 |
| GET | `/robots.txt` | 无 | `Disallow: /` |
| GET | `/openapi.json` | 无 | 生产环境返回 404 |
| GET | `/rss.xml`、`/en/rss.xml`、`/sitemap-{file}` | 无 | 公开 Feed，由网关转发 |

- 独立的 `GET /metrics` 监听默认关闭。通过 `BLOG_METRICS_BIND` 与 `BLOG_GATEWAY_METRICS_BIND` 指定内网套接字。使用 `Authorization: Bearer <token>`，后端兼容单独的 `X-Metrics-Token`。
- 指标覆盖 HTTP 请求与延迟、访问拒绝、访客和 CI 限流、连接池、依赖探测、调度、审计、EOL 及推送结果。只允许固定枚举、路由模板等有界标签。
- 初始化：

| 方法 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| GET | `/api/v1/setup` | 无 | `{setup_completed, setup_available}` |
| POST | `/api/v1/setup` | bootstrap token | 创建唯一 root；成功后再调用 → `410 Gone` |

- 认证与会话：

| 方法 | 路径 | 关键鉴权 |
|---|---|---|
| POST | `/api/v1/users` | 站点开关 `registration.enabled`（默认关），关闭时 `403`；默认组 `reader` |
| POST | `/api/v1/auth/sessions` | 登录；失败信息统一，不区分"用户不存在"；失败计数见 §3.5 |
| PUT | `/api/v1/auth/sessions/current` | 用 refresh Cookie 轮换；复用检测 → 吊销全部会话 + 审计 |
| DELETE | `/api/v1/auth/sessions/current` | 登出当前设备（需 CSRF） |
| DELETE | `/api/v1/auth/sessions` | 登出全部设备（需 CSRF） |
| GET | `/api/v1/users/me` | 当前用户与权限矩阵 |

- 内容：

| 方法 | 路径 | 关键鉴权 |
|---|---|---|
| GET | `/api/v1/pages` | 公开，只返回 `published`；管理员可加 `?status=` 看草稿 |
| POST | `/api/v1/pages` | 管理员 + CSRF |
| GET / PATCH / DELETE | `/api/v1/pages/{slug}` | 读公开（草稿对非管理员 `404`，旧 slug `301`）；写需管理员 + CSRF |
| GET / POST | `/api/v1/categories` | 读公开；写需管理员 + CSRF |
| GET / PATCH / DELETE | `/api/v1/categories/{key}` | 读公开（slug 或 UUID）；写需管理员 + CSRF，只接受 UUID |
| GET / POST | `/api/v1/articles` | 读公开；未发布内容仅作者本人（`post.own` 读）、有 `post.other` 改位的用户与管理员可见。创建看 `post.own` 的 create 位 + CSRF。过滤：`category_id`、`author_id`、`status`、`q`；排序：`published_at:desc`（默认）、`created_at:desc`、`updated_at:desc`、`view_count:desc` |
| GET | `/api/v1/articles/{key}` | slug 或 UUID；不可见 `404`，旧 slug `301` |
| PATCH / DELETE | `/api/v1/articles/{slug}` | 只接受 slug；按 `post.own` / `post.other` 的 update、delete 位 + CSRF |
| PUT | `/api/v1/articles/{id}/status` | 只接受 UUID；`published` / `archived` / `scheduled` 需 update 位，`approved` / `rejected` 需 `is_admin`；CSRF |
| POST | `/api/v1/articles/{key}/views` | 公开；按 IP 限流 60 次/分钟，同一访客 60 秒内只计一次 |

- 互动：

| 方法 | 路径 | 关键鉴权 |
|---|---|---|
| GET | `/api/v1/articles/{key}/comments` | 公开（文章须对调用方可见）；返回 `visible` 评论与调用方自己的 `pending` 评论；管理员看到全部 |
| POST | `/api/v1/articles/{key}/comments` | `comment.own` 的 create 位 + CSRF + 已验证邮箱；`allow_comment=false` → `403` |
| GET | `/api/v1/comments` | 管理员；**只有待审队列**（`?status=pending`，其它值 `422`） |
| PATCH | `/api/v1/comments/{id}` | 管理员 + CSRF；`{"status": "visible" \| "rejected"}` |
| DELETE | `/api/v1/comments/{id}` | `comment.own` / `comment.other` 的 delete 位 + CSRF；软删除，返回 `200 { "deleted": true }` |
| PUT / DELETE | `/api/v1/articles/{id}/like` | 幂等，都返回 `200`；`PUT` 需已验证邮箱。不检查文章是否可见，但文章不存在或已软删除时 `PUT` 返回 `404`（不写任何行），`DELETE` 仍是 `200` |
| PUT / DELETE | `/api/v1/articles/{id}/bookmark` | 同上；`PUT` 的响应只有 `{article_id, bookmarked}`，没有计数 |
| GET | `/api/v1/users/me/bookmarks` | 本人的收藏 |

- 用户与管理（多数端点需 `is_admin`，例外已注明）：

| 方法 | 路径 | 关键鉴权 / 约束 |
|---|---|---|
| GET | `/api/v1/users/me` | 登录即可 |
| PATCH | `/api/v1/users/me` | 本人资料 + CSRF（`status` 字段被静默忽略） |
| PUT | `/api/v1/users/me/password` | 需当前密码；`session_version` 加 1，吊销其它会话，并为当前浏览器换发新 Cookie |
| GET | `/api/v1/users` | 管理员 |
| GET / PATCH | `/api/v1/users/{id}` | **本人或管理员**；`PATCH` 带 `status` 返回 `422` |
| DELETE | `/api/v1/users/{id}` | 管理员；受 §4.5 的不变量约束；返回 `200 { "deleted": true }` |
| PUT | `/api/v1/users/{id}/group` | 管理员；目标不存在或已删除 → `404` |
| PUT | `/api/v1/users/{id}/permissions` | 管理员；整体替换位掩码矩阵 |
| PUT | `/api/v1/users/{id}/admin` | 管理员；不能自我降级 |
| PUT / DELETE | `/api/v1/users/{id}/ban` | 管理员；不能封禁自己 |
| GET | `/api/v1/settings` | **公开**（12 个键）；管理员多看到 `eol.safe_mode_strict` |
| PATCH | `/api/v1/settings` | 管理员 + CSRF；键白名单，值做类型与范围校验 |
| GET | `/api/v1/alerts` | 管理员，按 `?resolved=` 过滤，仅返回非 EOL 记录 |
| PATCH | `/api/v1/alerts/{id}` | 管理员 + CSRF，仅可确认非 EOL 记录 |
| GET | `/api/v1/audit-logs` | 管理员；只读，无 DELETE 端点 |
| GET | `/api/v1/media` | `post.own` 的 create 位或管理员；列出**所有用户**上传的文件 |
| POST | `/api/v1/media` | `post.own` 的 create 位或管理员 + CSRF |
| GET | `/api/v1/media/{id}` | 公开（防盗链） |
| DELETE | `/api/v1/media/{id}` | 上传者本人或管理员 + CSRF |

没有角色与覆盖表：`roles` / `role_permissions` / `user_permissions_overrides` 已被按用户的 JSONB 位掩码取代（§4）。

- 所有写操作携带 `Idempotency-Key`（可选）：`PUT`/`DELETE` 本身幂等无需 key，`POST` 支持
  24h 去重（存在 PostgreSQL 的 `post_idempotency` 表，目前对 `/setup`、`/articles`、`/articles/{key}/comments` 启用）。
- slug 变更：文章与页面的 `PATCH` 带新 `slug` 时旧值写入 `slug_history`，`GET` 命中历史 → `301`；
  分类的 slug 变更不写历史，旧链接 `404`。
- 游标格式因端点而异（内容端点是 48 位十六进制串，页面再带 `p` / `d` 前缀，分类是 `<uuid>:<name>`，
  用户 / 审计 / 告警 / 媒体是 `<微秒时间戳>:<uuid>`），客户端必须原样回传。

---

## 6. EOL 校验（`--safe-mode`）决策表

### 6.1 数据来源与判定

1. 启动连接 PG 读 `SHOW server_version_num`（如 `160003` → `16.3`）。
2. 连接 Valkey 读 `INFO server`：优先 `valkey_version`，回退 `redis_version`；两者都无 → 视为未知版本。
3. 向 `https://endoflife.date/api/{product}.json` 取 cycles（`postgresql`；Valkey 与 Redis 按 `INFO` 里
   出现的是 `valkey_version` 还是 `redis_version` 决定），匹配顺序：版本号等于 `cycle` 或等于该 cycle 的
   `latest` → `主版本.次版本` 等于 `cycle` → 主版本号等于 `cycle`。
4. 判定：`today > eol` → EOL；`0 <= eol - today <= BLOG_EOL_ALERT_DAYS_BEFORE`（默认 30 天）→ 临近 EOL；
   `today > support` → 超出主流支持；无法映射 → 未知版本；取不到数据 → 数据不可用。
   启动期检查只在严格模式（`--safe-mode` 或 `BLOG_EOL_STRICT_PRODUCTS` 非空）下执行。

### 6.2 行为矩阵（默认值，可用配置对单个产品覆盖）

| 情况 | 有 `--safe-mode` | 无 `--safe-mode` |
|---|---|---|
| 版本已 EOL | **ERROR，退出码 3，拒绝启动** | WARN，继续启动 |
| 超出 support 未 EOL | WARN | WARN |
| 版本未知/无法映射 | **ERROR，退出码 3**（fail-closed） | WARN，继续 |
| endoflife.date 超时或不可达 | **ERROR，退出码 3**（fail-closed） | WARN，继续启动，不阻塞业务 |
| `eol.allow_stale_cache=false`（默认） | 严格模式下必须实时请求成功，否则拒绝启动 | 先读 Valkey 缓存，未过期即用；回源失败时用磁盘副本 |
| `eol.allow_stale_cache=true` | 严格模式回源失败时可用**未过期**（< 1 小时）的缓存 | 同上 |

严格模式可以按产品开启：`BLOG_EOL_STRICT_PRODUCTS`（取值 `postgresql` / `valkey` / `redis`，其它值拒绝启动）
让对应产品走「有 `--safe-mode`」那一列。

- 网络：连接超时 3s、总超时 10s、最多重试 2 次（退避 250 ms × 2ⁿ）、响应体上限 256 KiB、只走 HTTPS（webpki 根证书）、
  `User-Agent: blog-backend/<version>`。
- 缓存：Valkey `eol:cache:<product>`（TTL 1h）+ 本地文件 `${BLOG_EOL_CACHE_DIR}/<product>.json`（默认 `./run/eol-cache`）双写，
  记录 `fetched_at`；超过 1 小时的副本一律不用（stale 不被接受）。非严格模式先查 Valkey，键缺失立即回源；
  回源失败时非严格模式读磁盘副本，严格模式只有 `allow_stale_cache=true` 才读（先 Valkey 后磁盘）。
- 日志：每次判定把上述字段作为一个 JSON 放进 `eol.details`（`product`、`server_version`、`matched_cycle`、`support`、
  `eol`、`days_remaining`、`verdict`、`source`，其中 `source` 是 `live` / `cache` / `unavailable` / `version probe`）；
  启动时另打一条 `eol.allow_stale_cache` 与 `eol.safe_mode` 的取值。
- 可测试性：`trait EolSource { async fn fetch(&self, product) -> Result<Vec<Cycle>> }`，
  生产实现是 `HttpEolSource`，测试注入 `OfflineSource` / `StaticSource`，从而离线跑完判定矩阵。
- 退出码：配置错误 = 2，EOL 拒绝启动 = 3，依赖不可达 = 4（写进 README）。

---

## 7. 站点设置键（白名单）

`site_settings` 表的 `CHECK` 约束与 API 的白名单都是这 13 个键。`GET /settings` 对匿名调用方返回前 12 个，
管理员多看到 `eol.safe_mode_strict`。

| key | 类型 | 默认 | API 写入时的校验 |
|---|---|---|---|
| `site.title` | string | `"My Blog"` | 只校验类型 |
| `site.description` | string | `""` | 只校验类型 |
| `site.base_url` | string | `"http://127.0.0.1:8080"` | 必须是绝对 `http(s)` URL |
| `site.default_timezone` | string | `"UTC"` | 必须是 Jiff 认识的 IANA 时区 |
| `registration.enabled` | bool | `false` | 只校验类型 |
| `registration.default_group` | string | `"reader"` | **只校验类型**；注册时只接受 `reader` / `member`，其它值回退为 `reader` |
| `registration.require_email_verification` | bool | `false` | 只校验类型；邮件未配置时不生效 |
| `comment.moderation_enabled` | bool | `false` | 只校验类型 |
| `content.default_page_size` | int | `20` | 1–100，且不大于 `content.max_page_size` |
| `content.max_page_size` | int | `100` | 1–100，且不小于 `content.default_page_size` |
| `content.post_requires_approval` | bool | `false` | 只校验类型 |
| `csp.extra_directives` | string | `""` | 只校验类型 |
| `eol.safe_mode_strict` | JSON | `{"postgresql": false, "valkey": false}` | **只读**（`PATCH` 返回 `422`；`security.*` 前缀同样只读） |

> **与设计初稿的三处出入**：
>
> 1. `csp.extra_directives` 会被存下来，但**没有任何组件读取它**——HTML 的 CSP 是网关里编译进去的常量
>    （`frontend/gateway/src/responses.rs`）。初稿承诺的「只能追加受控指令，不能放开 `script-src`」没有实现，
>    现在它只是一个未被消费也未被校验的字符串。
> 2. `eol.safe_mode_strict` API 只读是对的，但 EOL 检查器**也不读它**：严格模式只来自 `--safe-mode` 与
>    `BLOG_EOL_STRICT_PRODUCTS`。
> 3. 文章是否允许评论没有站点级默认值（初稿的 `comment.allow_comment_default` 不存在），
>    `articles.allow_comment` 建表时默认 `true`。

---

## 8. 目录结构

```
backend/
├── Cargo.toml / Cargo.lock
├── Makefile                       # db-up / migrate / run / test-integration / stack-*
├── justfile
├── Dockerfile                     # 可选 Docker 路径，支持离线构建。默认使用仓库根目录的 packaging/
├── compose.yaml                   # PG + Valkey + 服务
├── .dockerignore
├── .cargo/config.toml             # crates.io 源替换为 rsproxy 稀疏索引
├── .env.example
├── deny.toml
├── openapi.json                   # utoipa 生成，CI 重新生成并断言无差异
├── docs/API.md                    # 人类可读 API 文档（没有 SECURITY.md / DESIGN.md / build.rs）
├── examples/dump-openapi.rs       # 由真实路由导出 openapi.json
├── scripts/verify-db-invariants.sql
├── run/                           # 运行时目录：bootstrap-token、eol-cache、media
├── migrations/                    # sqlx::migrate! 嵌入，0001–0018
│   ├── 0001_extensions_and_enums.sql
│   ├── 0002_permissions_groups_users.sql
│   ├── 0003_roles_and_audit.sql
│   ├── 0004_content.sql
│   ├── 0005_interactions.sql
│   ├── 0006_settings_alerts_media.sql
│   ├── 0007_triggers.sql
│   ├── 0008_audit_fk_restrict.sql
│   ├── 0009_two_factor.sql
│   ├── 0010_content_queries.sql
│   ├── 0011_post_idempotency.sql
│   ├── 0012_user_permissions.sql          # 删除 roles / user_roles / user_permission_overrides
│   ├── 0013_article_pending.sql
│   ├── 0014_article_pending_constraint.sql
│   ├── 0015_ban_status.sql
│   ├── 0016_user_bans.sql
│   ├── 0017_session_version.sql
│   └── 0018_fix_pending_article_constraint.sql
├── src/
│   ├── main.rs                    # CLI、依赖装配、后台任务（定时发布、幂等键清理）、serve
│   ├── lib.rs                     # 供集成测试复用
│   ├── server.rs                  # 路由装配与优雅停机
│   ├── startup.rs                 # 配置、连接、密钥文件、启动期校验
│   ├── deps.rs                    # /readyz 的依赖探针
│   ├── kv.rs / kv/{memory,valkey,tests}.rs   # KvStore trait 与两种实现
│   ├── eol.rs / eol/{cache,report,tests}.rs   # EolSource、缓存、判定与推送
│   ├── config/                    # 仅环境变量（没有 TOML）：load / environment / validate / secret / redacted
│   ├── error/                     # AppError、ProblemDetails(RFC 9457)、IntoResponse
│   ├── telemetry/                 # tracing、request-id、Prometheus 指标描述
│   ├── auth/                      # yescrypt、JWT、refresh 轮换、TOTP、邮件、bootstrap token
│   ├── perm/                      # Resource / Scope / Action、位掩码解析、can / can_view_non_public
│   ├── repo/                      # SQL（运行时参数化查询，FromRow）
│   │   ├── articles/{content,listing,lookup,pagination,publication,slugs}.rs
│   │   ├── catalog/{accounts,alerts,audit_log,categories,comments,media,pages,settings}.rs
│   │   ├── catalog/{roles,overrides}.rs      # 死代码：查询已删除的表，无调用方
│   │   ├── users/{access,bans,lookup,sessions}.rs
│   │   └── audit / bootstrap / factors / feeds / idempotency / social
│   ├── service/                   # 用例编排：事务边界、审计写入、越权校验
│   │   ├── articles/{content,publication,validation,visibility}.rs
│   │   └── auth/{access,csrf,login,refresh,registration,sessions,setup}.rs
│   └── api/
│       ├── router.rs              # 路由装配（utoipa-axum 单一来源）
│       ├── state.rs / cookies.rs / idempotency.rs / image.rs / json.rs / timezone.rs
│       ├── handlers/              # account / admin / auth / content / feeds / health / setup
│       ├── dto/                   # 请求/响应 + ToSchema
│       └── middleware/            # auth / exploit / origin / rate_limit / response_headers / second_factor
└── tests/                         # 真实 PG + Valkey 的集成测试（#[sqlx::test]，全部 #[ignore]）
    ├── content_queries.rs
    ├── permission_writes.rs
    └── valkey_kv.rs
```

---

## 9. 开工前必须确认的 10 个问题（附我的推荐与理由）

> 本节是开工前的问答记录，结论已被 §10、§11 覆盖，保留下文只为说明取舍的由来。
> 其中提到的 `blogctl` 命令行**没有实现**，root 密码重置也没有 CLI（见 §10.3 的落地注）。

### 10 个问题的落地现状（2026-12-23 与代码核对）

| # | 落地 |
|---|---|
| 1 | `registration.default_group` 只接受 `reader` / `member`，其它值回退为 `reader`；但新用户的权限掩码**一律是只读**，与组无关。提权只能由管理员写掩码 |
| 2 | root 不可禁用、不可删除（§4.5）。没有 CLI：密码遗失只能由运维直接改库，并把 `session_version` 加 1。`users_single_root` 唯一索引覆盖软删除行 |
| 3 | 文章与页面保留 301；分类的 slug 变更不写历史，旧链接 404 |
| 4 | 有待审队列（`GET /api/v1/comments?status=pending`），但**只有管理员**能审批（§10.4） |
| 5 | 定时发布与草稿已做（§10.5）；没有预览链接 |
| 6 | 图片上传已做，仅本地存储（§10.6）；没有对象存储、没有重编码与 EXIF 剥离 |
| 7 | 会话、限流、EOL 缓存在 Valkey；媒体在本机磁盘；调度器没有锁；bootstrap token 文件每实例各自；站点默认时区有 30 秒进程内缓存 |
| 8 | 时区按方案 C 做了（§11.4），不是「不做」 |
| 9 | 13 个设置键（§7）；EOL 严格模式与 CSP 主体确实不能通过 API 修改 |
| 10 | 同域 SPA + Cookie 会话；没有 `Authorization` 头的令牌通道 |

| # | 问题 | 我的推荐 | 理由 / 备注 |
|---|---|---|---|
| 1 | 注册开放时新用户的默认组与角色 | 组 `reader`，**无角色** | 最小权限起点；提权必须显式发生。`registration.default_group` 允许改成 `member`，但不允许 `author` 及以上 |
| 2 | root 是否允许被禁用 / 密码遗失怎么办 | **不允许禁用、不允许删除**；break-glass = 停止服务 → 运维执行文档中的 SQL/CLI 重置 root 密码 → 重启 | 有了 break-glass 就不需要"可禁用"这条危险后门。CLI `blogctl root reset-password` 需 shell 权限，等价于已有主机控制权 |
| 3 | 改名/改 slug 是否保留旧链接 | **保留，301**（`slug_history` 小表） | 成本极低，SEO 收益明确。用户改名不影响 URL（用户名不在 URL 里） |
| 4 | 评论是否需要审核队列 | **不做审核队列**，`member` 以上直接可见；保留 `visible/hidden/deleted` 供管理员事后隐藏 | 个人博客没有 7×24 审核人力；审核队列会引入"作者看不到自己评论"的体验问题。这是典型的个人博客场景过度设计 |
| 5 | 是否需要定时发布 / 草稿预览链接 | **都不做**。发布 = `POST /publish`；草稿预览 = 作者/管理员用自己的登录态读 `GET /articles/{slug}` | 定时发布需要调度器（Cron/延迟队列），预览 token 需要签名与过期管理，对单作者站点收益低。`published_at` 仍可手工回填（"补发旧文"） |
| 6 | 是否需要图片上传/对象存储 | **不做**。`content_md` 与 `avatar_url` 只接受 `http(s)` 外链 | 上传要配套：类型嗅探、magic bytes 校验、EXIF 剥离、存储型 XSS 防护、签名 URL、配额与清理。改天要用建议直接接 S3 兼容对象存储 + 独立服务，而不是塞进博客后端 |
| 7 | 单实例还是多实例 | **按多实例安全设计，默认部署单实例** | 会话、限流、EOL 缓存、bootstrap 锁全部放 Valkey，不依赖进程内存；只有 `--safe-mode` 的 EOL 本地文件缓存是每实例各自的，不影响正确性 |
| 8 | i18n / 时区展示 | **不做 i18n**；存储与 API 全部 UTC RFC3339，时区本地化交给前端 | 后端做时区展示需要用户时区字段 + 所有时间输出改造，对个人博客是纯负担 |
| 9 | 「站点设置」具体包含哪些键 | 见 §7 表格的 10 个键；**EOL 严格模式与 CSP 主体不可通过 API 修改** | 理由见 §7 下方"安全边界" |
| 10 | API 客户端是 SPA 还是 SSR/移动端 | 若**同域 SPA**：access token 在内存 + refresh token 放 `HttpOnly; Secure; SameSite=Strict` Cookie，另校验 `X-Requested-With`（双提交的轻量替代）。若**跨域 SPA / 移动端**：refresh token 也给前端存（`Authorization` 头），靠短有效期 + 轮换 + 复用检测兜底 | Cookie 方案能挡住 XSS 窃取 refresh token，但要求同域部署（反向代理同源）。跨域时 `SameSite=Strict` 反而会让 refresh 失效。**这条必须你回答部署形态** |

### 额外需要你拍板的 3 处设计偏离

1. §3 写 `users.group_id`，我改为 `users.group_key text`（外键指向 `groups.key`）。
   原因：§4.4.6 要求"数据库层面用部分唯一索引保证 root 最多一条"，用 key 才能在单表内建这个索引。
2. §4.3 没有 `page:delete:own`，我据此把页面写入整体归到 admin 及以上（见 §4.2 下方说明）。
3. 新增 `permissions` / `site_settings` / `slug_history` 三张表（见 §3.4）。

### 环境限制（重要）

> 落地注：以下是开工前的环境记录。集成测试的现状见 §12 的落地注（`#[sqlx::test]` + `#[ignore]`，没有 testcontainers）。

本机**没有 Docker、没有 PostgreSQL、没有 Valkey**，因此：

- `cargo fmt --check` / `cargo clippy -D warnings` / 全部单元测试（权限真值表、EOL 判定、JSON 转义）**本机会跑通**；
- `tests/` 下的 testcontainers 集成测试（§8 的 A–E 全部场景）**代码完整交付，但需要 Docker 才能执行**，
  我不会声称它们"已通过"，只会在有 Docker 的环境里给你一条 `just test-integration` 命令。

---

## 10. v2 修订（基于需求方第 2 轮答复）

> 本节是**最新决策**，与第 2–7 节冲突时以本节为准。带「落地注」的段落以落地注为准（2026-12-23 与代码核对）。
> 标注 🔴 的是**与规格书原文冲突、需要需求方书面改口径**的点；标注 🟡 的是**需要补答**的点。

### 10.1 已确认的决策

| # | 决策 | 对设计的影响 |
|---|---|---|
| 1 | 注册默认 `reader`，可配置为 `member` | `site_settings['registration.default_group']` 枚举收窄为 `reader\|member`。**落地**：`PATCH /settings` 不校验这个键；注册时只接受 `reader` / `member`，其它值回退为 `reader`；新用户的掩码一律只读 |
| 2 | root 不可禁用；**只能用 CLI 重置密码，不走 SQL**；密码哈希用 **yescrypt** | 见 §10.2（🔴 冲突点）与 §10.3（可行性） |
| 3 | slug 变更保留 301 | `slug_history` 表确认保留 |
| 4 | 评论默认免审批；开启审批后需**文章作者或 admin+** 批准 | 见 §10.4 |
| 5 | 做**定时发布**与**草稿**；草稿/定时对作者本人与 admin+ 可见 | 见 §10.5 |
| 6 | 做**图片上传**：对象存储或本地，≤ 2 MiB，配置防盗链 | 见 §10.6（🔴 与 HA 冲突） |
| 7 | 默认单实例，但做 **LB/HA 适配** | 见 §10.7 |
| 8 | 做时区（i18n 归前端，本阶段不做前端） | 见 §10.8（🟡 需选语义） |
| 9 | **EOL 前 30 天告警**；EOL 后必须移除 `--safe-mode` 才能启动 | 见 §10.9，与规格书 §6.2 一致（safe-mode 下 EOL 拒绝启动），仅新增告警 |
| 10 | 走 **Cookie** 校验；非 dev 模式防 Postman 等工具调试；前端持有唯一 token 校验且自动轮转 | 见 §10.10（🟡 需确认强度预期） |

### 10.2 🔴 冲突 1：yescrypt 替换 Argon2id

规格书 §2 表格把「密码哈希 = Argon2id（参数需给出理由并压测）」列为需求方确认过的硬约束；
§0 又明确「AI 不得自行放宽」。你现在的答复是 yescrypt。**这条冲突必须由你明确改口径**，我按你的新口径执行。

**可行性结论：可以做，且不用 C 绑定、不用 unsafe。**

实测核对（本次会话从 rsproxy 索引与 crate 源码核实）：

- crate：`yescrypt` **0.1.0**，作者 `RustCrypto Developers`，仓库 `RustCrypto/password-hashes`，`MIT OR Apache-2.0`，`edition = "2024"`，MSRV 1.85。
- 源码 `src/lib.rs` 顶部有 `#![deny(unsafe_code)]`，依赖全为纯 Rust（`ctutils` / `hmac` / `mcf` / `password-hash` / `pbkdf2` / `salsa20` / `sha2`）。
- 已实现 `CustomizedPasswordHasher<PasswordHash>` / `PasswordVerifier`，输出标准 MCF `$y$...`；
  `Params::default()` = `N=4096, r=32, p=1, t=0`（上游 `PARAMETERS` 注释标注约 16 MiB、10–30 ms）。

**必须让你知情的风险（这三点会写进 README 与 SECURITY.md，不藏起来）：**

1. 该 crate README 原文：*"The implementation contained in this crate has never been independently audited! USE AT YOUR OWN RISK! ... in an early stage of implementation and may contain bugs or features which do not work correctly."*
   —— 这是**未经独立审计的 0.x 实现**。用不用它当生产密码哈希，是你的风险决定。
   RustCrypto 的 `argon2` 是 0.5.x 稳定线、被大量生产项目使用；两者都没有第三方公开审计报告，但 `argon2` 的成熟度与使用面显著更高。
2. 上游测试向量文件 `tests/mcf.rs` 中有一条向量被标注 `// TODO`，说明部分 MCF 参数变体尚未完全对齐上游 C 实现。我只会用 `Params::default()` 路径，并额外加一组**上游 `TESTS-OK` 向量回归测试**验证。
3. 0.1.0 属于 0.x，MSRV 抬升不算破坏性变更，小版本可能引入行为变化。

**我推荐的落地方式（无论你选哪个算法都适用）：**

- 定义 `trait PasswordHasher`（项目自己的），实现 `YescryptHasher`，**并把算法标识写进哈希串前缀**（`$y$` / `$argon2id$`）。
- 校验时按前缀分派，因此**未来可以在不停机、不强制改密的情况下迁移算法**（登录成功时检测到旧前缀就 rehash）。
- 若你同意，我把 `argon2` 也接进同一个 trait 作为 fallback，配置项 `auth.password.algo = yescrypt | argon2id`，**默认 yescrypt**。

> 请选：**(a)** 确认全面切 yescrypt（默认值也改 yescrypt）；**(b)** 保留 Argon2id，yescrypt 作为可选项；**(c)** yescrypt + argon2id 双实现、可配置。

### 10.3 🔴 冲突 2：「不允许通过 SQL 重置」技术上无法强制

> **落地注**：仓库里没有 `blogctl`，也没有任何密码重置命令。下面描述的 CLI 路径尚未实现；
> 目前 root 密码遗失只能由运维直接改数据库（同时把 `session_version` 加 1 以吊销旧会话）。

必须诚实说明：**任何持有数据库凭据的人都能 `UPDATE users SET password_hash=...`**，应用层无法阻止这件事。
同样，`blogctl root reset-password` 内部也必然是执行一条 UPDATE。所以「不走 SQL」能落地的含义是**流程约束**，不是技术约束。我会这样落实：

1. **不提供**任何 SQL 重置脚本、不在文档里写 SQL 步骤（README 只写 CLI 路径）。
2. 唯一受支持的路径是 `blogctl root reset-password`，它要求同时具备：
   - 主机 shell 访问（能读到 `DATABASE_URL`）；
   - 显式确认参数 `--yes-i-have-host-access`（防误操作）；
   - 新密码符合强度策略，且**不复用**最近 N 次密码哈希。
3. 该 CLI 执行时会：新密码以 yescrypt 重哈希 → 更新 `password_hash` → 写 `audit_logs`（`action='root.password.reset'`，`actor_id=NULL`）→ **吊销 root 全部会话**（Valkey）→ 轮换 CSRF 密钥 → 在 stdout 打印一次性提示。
4. 如果你想在 DB 层加一道**真实的**技术约束，唯一干净的做法是：应用运行账号对 `users` 表的 `password_hash` 列**没有直接 UPDATE 权限**，改密走 `SECURITY DEFINER` 函数；
   但 CLI 与在线改密仍需授权，只能做到「必须经过受审计的函数」，做不到「区分 CLI 与 SQL」。这属于额外的复杂度，**我建议不做**，除非你要。

### 10.4 评论审批（原 §3、§5 的修订）

- `comment_status` 增加 `pending`：`pending | visible | hidden | deleted`。
- 站点级开关 `site_settings['comment.moderation_enabled']`，**默认 `false`**（免审批）；
  文章级 `articles.require_comment_approval`（三态：`inherit | on | off`）可覆盖站点设置。
- 规则：
  - 免审批：`comment.own` 的 create 位通过即 `visible`（还要已验证邮箱、文章未关闭评论）。
  - 开启审批：新评论 `pending`。**作者本人能看到自己的 pending 评论**；管理员看到全部；其他人只看到 `visible`。
  - **落地**：审批权限只有 `is_admin`（初稿的「文章作者可审批」没有实现）。
  - 回复的父评论必须是可见的顶层评论，否则 `422`。
- 端点（落地现状）：

| 方法 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| GET | `/api/v1/comments?status=pending` | `is_admin` | 全站待审队列；`status` 只接受 `pending` |
| PATCH | `/api/v1/comments/{id}` | `is_admin` + CSRF | `{"status": "visible" \| "rejected"}`（也接受 `approved` / `hidden`，分别存为 `visible` / `hidden`） |
| DELETE | `/api/v1/comments/{id}` | `comment.own` / `comment.other` 的 delete 位 + CSRF | 软删除，返回 `200 { "deleted": true }` |

> 🟡 确认一下：**作者能否看到自己文章下所有待审评论并审批**（我的实现是「能」，这正是你要的语义）。
> **落地注**：作者只能看到自己的待审评论，不能审批；审批是管理员专属。

### 10.5 定时发布与草稿（原 §3、§5 的修订）

- `article_status` 实际取值：`draft | pending | scheduled | published | archived`（`pending` 来自 §4.3 的审批流）。
- 列 `articles.publish_at timestamptz NULL`。约束 `article_status_timing`（落地）：草稿与待审的 `publish_at` / `published_at`
  均为空；定时只有 `publish_at`；已发布与已归档必须有 `published_at`。**不校验 `publish_at` 是否在未来**。
- 状态机：`draft → scheduled`（带 `publish_at`）、`scheduled → published`（到点或手动立即发布）、`published ⇄ archived`；
  另有 `draft` / `pending` → `published`（直接发布或审批通过）与 `pending → draft`（驳回）。
- 调度器（落地）：`src/main.rs` 里的 tokio 后台任务，**启动后立即执行一次**，之后每 **30 秒**一次；
  **没有分布式锁**（初稿的 Valkey 锁没有实现），靠带条件的 `UPDATE` 幂等；同一循环顺带清理过期的幂等键。
  定时发布**不写审计**。
- **错过补发**：服务停机期间到点的文章，重启后第一次扫描即补发。
- 发布语义（落地）：`published_at = LEAST(COALESCE(published_at, publish_at), now())` 并清空 `publish_at`；
  审批通过用 `COALESCE(published_at, publish_at, now())`。
- 可见性（落地）：
  - `draft` / `pending` / 未到点的 `scheduled`：只有作者本人（`post.own` 读位）、有 `post.other` 改位的用户或管理员能读到；
    对其他所有人返回 **404**。
  - **到点但调度器还没跑**的 `scheduled` 文章：详情、评论、浏览计数与 RSS/Sitemap 已按公开处理，
    但 `GET /articles` 列表与搜索仍不返回它（最多 30 秒的窗口）。
- 端点（落地现状）：没有 `/schedule`、`/publish`、`/archive` 这三个独立端点，状态变更统一走
  `PUT /api/v1/articles/{id}/status`，body `{"status": "published" | "archived" | "scheduled" | "approved" | "rejected", "publish_at"?}`；
  前三个值要 update 位，后两个要 `is_admin`。`ArticleService::cancel_schedule`（取消定时）已实现但**没有任何调用方**。
  列表按 `?status=` 过滤时遵守上面的可见性规则。

### 10.6 🔴 冲突 3：图片上传、防盗链、本地存储 vs HA

#### 10.6.1 与规格书的冲突

规格书 §3 没有媒体表、§10 的目录结构没有 storage 模块，§7.2 反过来要求严防存储型 XSS。
你新增的上传需求会让 API 面和安全面都扩大。我按 §10.6.2 的方案做，请确认。

#### 10.6.2 存储后端（含 HA 冲突）

- **现状**：只有本地实现（`BLOG_MEDIA_DIR`，默认 `./run/media`）。`BLOG_STORAGE_BACKEND` 仍保留 `local` / `s3`
  两个取值，但 `s3` 在启动校验时直接报错（"unavailable in this build"），因此目前等价于只支持 local。
- 🔴 **本地存储与 §7「多实例 HA」不可兼容**：本地文件只存在于一个节点，LB 轮询时另一个节点返回 404。
  落地约束：启动期校验 —— 若 `storage.backend = local` **且** `ha.multi_instance = true` → **拒绝启动，退出码 2**（配置错误）。
  多实例必须用对象存储（S3 兼容：MinIO / 阿里云 OSS / 腾讯 COS / AWS S3），或把本地目录挂成共享卷并自行承担一致性风险。
- 仍未接入对象存储：真要多实例，需要先选定一家并引入 SDK（`object_store` 或 `aws-sdk-s3`），这不在当前依赖里。

#### 10.6.3 安全处理链（防存储型 XSS，§7.2 的硬要求）

1. 请求体：整个请求受 `BLOG_HTTP_BODY_LIMIT_BYTES`（默认 3 MiB）限制，没有按路由放宽；**文件字节数 ≤ 2 MiB**，超出 413。
   鉴权与 CSRF 校验在读请求体**之前**完成，未授权的请求不会让服务端缓冲数据。
2. 只认文件头：`image/jpeg`、`image/png`、`image/webp`、`image/gif`。**不信任客户端声明的 `Content-Type`**，
   其余一律 415 —— 包括 `image/svg+xml`（SVG 可内嵌 `<script>`，是典型的存储型 XSS 载体）。
   注意：表约束与本节初稿里的 `image/avif` 代码并不接受，代码以这里为准。
3. **只解析文件头**（`api/image.rs`，手写、无第三方图像库），不解码像素：解压炸弹没有机会在进程内展开。
   限制 `宽 × 高 ≤ 5000 万像素`，超限 413。
4. **没有重编码**，因此也不会剥离 EXIF/GPS/ICC —— 上传者放进图里的元数据会原样保存。响应靠
   `X-Content-Type-Options: nosniff`、`Cross-Origin-Resource-Policy: same-origin` 与沙箱 CSP 保证浏览器只把它当图片渲染。
5. 落盘路径不使用用户输入：对象键是 UUID v7（无扩展名），文件名为服务端生成（消除路径穿越）。
6. 响应头（本地存储直出时）：`Content-Type` 来自文件头识别结果、`X-Content-Type-Options: nosniff`、
   `Cross-Origin-Resource-Policy: same-origin`、`Content-Security-Policy: default-src 'none'; sandbox`、
   `Cache-Control: public, max-age=86400`。
7. 新增表 `media`：

| 列 | 类型 | 说明 |
|---|---|---|
| `id` | uuid PK | |
| `owner_id` | uuid FK users | 上传者 |
| `storage_backend` | text | `local` / `s3` |
| `object_key` | text | 服务端生成的存储键，`UNIQUE` |
| `sha256` | bytea | 内容哈希。**落地**：只存不查——没有秒传去重，也没有完整性校验 |
| `mime` | text | 文件头识别出的真实类型 |
| `size_bytes` | integer | `CHECK (size_bytes > 0 AND size_bytes <= 2097152)` |
| `width` / `height` | integer | |
| `created_at` / `deleted_at` | timestamptz | 软删除 |

#### 10.6.4 防盗链（你明确要求）

落地实现是「同源放行 + 无 Referer 放行」，没有签名 URL，也没有域名黑名单：

| 场景 | 处理 |
|---|---|
| `Sec-Fetch-Site: cross-site` | `403`（dev 模式放行） |
| 有 `Referer`，且与 `BLOG_PUBLIC_BASE_URL` 同源，或与请求自身的 `Host` 同源（协议取 `X-Forwarded-Proto`，仅在信任代理头时；否则按 `Secure` Cookie 推断） | 放行 |
| 有 `Referer` 但不是同源 | `403` + WARN 日志（dev 模式放行） |
| 无 `Referer` | **放行**，并计入 `blog_media_referer_missing_total` |

- 没有 `media.signed_url_ttl`、`media_signing_key`、`media.allow_missing_referer` 这三个配置；
  「允许 Referer 缺失」是写死在代码里的取舍：防盗链是防资源盗用，不是访问控制。
- 对象存储后端不存在，因此没有存储侧防盗链。

端点（落地现状）：

| 方法 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| POST | `/api/v1/media` | `post.own` 的 create 位或 `is_admin` + CSRF | multipart 上传；鉴权在读请求体之前；`201`，返回 `{id, url, mime, size_bytes, width, height, uploaded_by, created_at}` |
| GET | `/api/v1/media` | `post.own` 的 create 位或 `is_admin` | 列出**所有用户**上传的文件（初稿没有这个端点） |
| GET | `/api/v1/media/{id}` | 无（公开，受上面的防盗链约束） | 直出本地文件；文件缺失时 `404` |
| DELETE | `/api/v1/media/{id}` | 上传者本人或 `is_admin` + CSRF | 先提交行删除与审计，再删文件；文件已不存在时忽略 |

### 10.7 LB/HA 适配（确认项 7 的落地清单）

单实例默认，但下列状态**全部不放在进程内存**，因此可以直接横扩：

| 状态 | 位置 | HA 机制 |
|---|---|---|
| 会话 / refresh token / 复用检测 | Valkey | 无粘性会话要求 |
| 限流计数与锁定 | Valkey | 跨实例共享 |
| bootstrap token 轮转与 `/setup` 互斥 | 本机文件 + PostgreSQL | 文件是每实例各自的；初始化靠 `bootstrap_state` 单行表 `SELECT … FOR UPDATE` 串行化 |
| 定时发布调度器 | PostgreSQL | 每个实例各自每 30 秒执行一条带条件的 `UPDATE … WHERE status = 'scheduled' AND publish_at <= now()`；**没有分布式锁**，并发执行靠条件幂等（先到先得），结果一致 |
| EOL 缓存的权威副本 | Valkey | 本地文件缓存是每实例的，仅作 Valkey 不可用时的降级（且 safe-mode 下默认不降级） |
| 站点设置 | PostgreSQL | 每次读库；只有 `site.default_timezone` 在进程内缓存 30 秒 |
| 上传的媒体 | 本机磁盘 | 本地存储被 §10.6.2 的启动校验挡在多实例之外 |

另外三项 LB 必备：

1. **优雅停机**：`SIGTERM` → 停止接受新连接 → drain 在途请求（最长 `shutdown_timeout`，默认 30s）→ 释放 Valkey 连接 → 退出。
2. **探针分离**：`/healthz` 只反映进程存活（不查依赖，避免依赖抖动导致全集群重启）；`/readyz` 查 PG + Valkey，失败时从 LB 摘除。
3. **🔴 信任边界**：`X-Forwarded-For` / `Forwarded` 只在 `http.trusted_proxies`（CIDR 列表）内的直连对端发来时采信，否则用 socket 对端 IP。
   不做这一步，任何人都能伪造 XFF 绕过 IP 限流与审计里的 `ip` 字段。这也是 §7 的要求之一。

### 10.8 🟡 时区：需要你选一种语义

存储一律 UTC 不变。区别只在**输出**：

| 方案 | 行为 | 代价 |
|---|---|---|
| **A（我推荐）** | 新增 `users.timezone`（IANA，默认取 `site.default_timezone`）；API 输出的时间戳用 **RFC3339 带偏移量**在该用户时区渲染（如 `2026-10-11T15:42:00+08:00`）；输入接受任意偏移并归一化为 UTC；匿名请求可用 `?tz=Asia/Shanghai`，值必须在 Jiff 白名单内，非法值 400 | 同一资源的响应随用户变化，**ETag/HTTP 缓存要按 `Vary: Cookie` 处理** |
| B | 恒返回 UTC `Z`，另外在响应里附 `timezone` 字段，前端自己换算 | 后端工作量最小，但你说「做时区」的意图可能没被满足 |
| C | 方案 A + 响应同时给 `published_at`（UTC）与 `published_at_local`（带偏移） | 冗余但兼容性最好，响应体更大 |

> 我倾向 **A**：前端不做 i18n，那时间格式化放在后端更符合你的分工。
> 但 A 会让「匿名 + 多用户 + CDN 缓存」需要 `Vary`，请确认你能接受。

### 10.9 EOL 告警

`BLOG_EOL_ALERT_DAYS_BEFORE` 默认 30 天。严格模式在启动阶段先检查，其他模式启动后立即检查，之后按 `BLOG_EOL_RECHECK_INTERVAL_HOURS` 定期复查，默认为一小时。两项依赖均检查完毕后替换一次完整快照。生命周期判断保留结构化日志，监控开启时还可通过独立的抓取地址和 Pushgateway 观察结果。管理员页面移除了告警菜单、卡片和请求。历史 `kind='eol'` 数据不再通过 API 返回或确认，也不新增 EOL 记录。

| 情况 | 有 `--safe-mode` | 无 `--safe-mode` |
|---|---|---|
| **距 EOL ≤ 30 天** | **告警（WARN_ALERT）+ 继续启动** | **告警 + 继续启动** |
| 已 EOL | **ERROR，退出码 3，拒绝启动** | WARN，继续启动 |
| 超出 support 未 EOL | WARN | WARN |
| 版本未知/无法映射 | **ERROR，退出码 3** | WARN，继续 |
| endoflife.date 超时/不可达 | **ERROR，退出码 3** | WARN，继续 |

> 注：`eol.allow_stale_cache` 的语义按 §6 保持默认 `false`，并在启动日志打印其取值。

### 10.10 🟡 认证：Cookie + CSRF + 「防 Postman」

#### 10.10.1 令牌布局

| 用途 | `Secure` 开启（默认，非 dev） | `Secure` 关闭（dev） | 属性 | 有效期 |
|---|---|---|---|---|
| 访问令牌 | `__Host-access_token` | `access_token` | `HttpOnly; SameSite=Strict; Path=/` | ≤ 15 分钟 |
| 刷新令牌 | `__Secure-refresh_token` | `refresh_token` | `HttpOnly; SameSite=Strict; Path=/api/v1/auth` | 7–30 天，一次性轮换 |
| CSRF 令牌 | `__Host-csrf_token` | `csrf_token` | **非 HttpOnly**（前端 JS 必须能读）`; SameSite=Strict; Path=/` | 与刷新令牌同长 |
| 两步验证挑战 | `__Secure-2fa_challenge` | `2fa_challenge` | `HttpOnly; SameSite=Strict; Path=/api/v1/auth` | 5 分钟 |

`Secure` 由 `BLOG_COOKIE_SECURE` 决定（默认"非 dev 即开启"，生产环境不允许关闭）。

- **名称前缀**：`__Host-` 让浏览器拒绝没有 `Secure`、`Path=/` 或带 `Domain` 的 Cookie，兄弟子域因此无法伪造或覆盖
  会话 Cookie；刷新令牌与挑战 Cookie 为了把 `Path` 收窄到 `/api/v1/auth` 而不能用 `__Host-`，退而用 `__Secure-`。
  没有 `Secure` 的带前缀 Cookie 会被浏览器直接丢弃，所以 dev 下用不带前缀的名字。
- **读写只认一个名字**：服务端按配置取名，不做"带前缀的找不到就退回不带前缀"的兼容，否则前缀挡住的伪造又被放进来。
  代价是改名上线后旧会话失效一次；签发与登出时会顺手把旧名字过期掉。
- 请求必须带 `X-CSRF-Token: <CSRF cookie 的值>`，服务端做双提交比对，并且**在服务端再校验一次**：
  Valkey 里存 `auth:csrf:<user_id>:<access_token_id>` → token 的 SHA-256（32 字节 CSPRNG，只存哈希），
  所以 token 绑定到具体会话，可随登出吊销。实现不是初稿的 `HMAC(session_id || issued_at, csrf_key)`。
- **轮换时机**：登录与每次 refresh 各签发一个新的 CSRF token（随 access token 的 `jti` 一起换）。
  **落地**：refresh 不会删除旧的 Valkey 键——旧值与它绑定的那张 access token 一起继续有效，
  直到那张 token 过期（最多 15 分钟）；**没有**"每 10 分钟轮换"和"60 秒宽限期"。登出时删除对应的键。

#### 10.10.2 「非 dev 模式防 Postman 等工具调试」——能力边界（必须知情）

这三层可以做到「随手用 Postman 打不通」，但**不是安全边界**：

| 检查 | 浏览器 | Postman/curl 默认 |
|---|---|---|
| `Origin` / `Referer` 必须匹配 `BLOG_PUBLIC_BASE_URL`（非 dev 模式） | ✅ 自动 | ❌ 不带 → **403** |
| 必须带 `Sec-Fetch-Site: same-origin` | ✅ 自动 | ❌ 不带 → **403** |
| `X-CSRF-Token` 双提交比对 | ✅ 前端读 cookie 回填 | ❌ 需要手工 |

诚实结论：**Postman 可以手工补上这三个头**（CSRF cookie 本身是 JS 可读的，工具同样能读 Cookie jar），
所以这是"提高门槛 + 增加可观测性"，不是"阻止有心人"。真正阻止工具访问需要 mTLS 或客户端证书，属于过度设计。
这句话在 `backend/docs/API.md` §1.4 里原样写下，不夸大战果（仓库里没有 `SECURITY.md`）。

非 dev 模式下缺失或无效的来源及 Fetch Metadata 会导致写请求返回 403。非浏览器客户端也需提供这两个头。

#### 10.10.3 dev 模式

- 判定：`BLOG_ENV=dev`（默认）或 `--dev` / `BLOG_DEV_MODE=true`。dev 下关闭 Origin / Sec-Fetch 检查、
  放宽 Secure 属性（便于 `http://localhost`），但 **CSRF 双提交仍然保留**。
- 🔴 生产保护：当 `BLOG_ENV=prod` 且 `BLOG_DEV_MODE=true` 时，**拒绝启动，退出码 2**；
  若在受控内网要临时放开，需要显式设置 `BLOG_ALLOW_DEV_MODE_IN_PROD=true`。
  生产环境拒绝 `BLOG_COOKIE_SECURE=false`。未启用指标监听时无需令牌。非回环监听必须配置令牌，生产环境后端仅可在回环地址显式允许匿名抓取。

#### 10.10.4 与 OpenAPI 的关系

**现状**：`openapi.json` 里没有声明 `securitySchemes`，认证方式写在 `docs/API.md` §1.4 与各端点的 `#[utoipa::path]` 描述里。
§11 验收第 3 条「可用 openapi.json 生成客户端」仍成立（生成的客户端需要允许用户注入 CSRF 头与 Cookie），
但**不能用 Swagger UI 在浏览器里直接试**（`SameSite=Strict` + CSRF 头在 Swagger UI 的跨源 iframe 下不工作）。
**落地**：没有引入 `utoipa-swagger-ui`，也没有 `swagger-ui` feature；`openapi.json` 由 `cargo run --example dump-openapi` 生成，CI 会重新生成并断言与仓库文件一致。

### 10.11 修订后的阶段计划

| 阶段 | 内容 | 本机可验证 |
|---|---|---|
| ① | 骨架 + 配置 + 迁移 + `/healthz` `/readyz` + 遥测 | ✅ cargo check/fmt/clippy + 单元测试 |
| ② | 认证与初始化引导（Cookie + CSRF + yescrypt + bootstrap） | ✅ 单元测试（哈希/CSRF/令牌轮换） |
| ③ | 权限引擎（**落地**：4 个掩码 × 4 个位 = 16 个权限位 + `is_admin`，不是 41 个权限点；真值表测试 + §4.5 的不变量） | ✅ 单元测试全绿 |
| ④ | 业务资源 CRUD + 定时发布调度器 + 草稿可见性 | ⚠️ 需 Docker 跑集成测试 |
| ⑤ | 互动：评论（含审批）+ 点赞 + 收藏 | ⚠️ 需 Docker |
| ⑥ | 媒体上传（本地存储 + 文件头校验 + 防盗链） | ⚠️ 需 Docker |
| ⑦ | 安全加固（安全头、限流、日志脱敏）+ smoke test A–E | ⚠️ 需 Docker |
| ⑧ | 部署与 CI（Dockerfile / compose / GitHub Actions / deny / audit）+ **API docs（openapi.json + docs/API.md）** | ✅ 文件交付 |

> API 文档在阶段⑧产出（`openapi.json` 由 utoipa 从真实路由生成 + `docs/API.md` 人类可读版），已落地；
> 但每个阶段的端点都会先出现在设计文档里，避免文档滞后于实现。

### 10.12 本轮仍需你回答的问题（5 个，已在 §11 全部作答）

1. **§10.2**：密码哈希最终口径 —— (a) 全面 yescrypt / (b) 保留 Argon2id / (c) 双实现可配置？
2. **§10.6.2**：对象存储用哪家（MinIO / 阿里云 OSS / 腾讯 COS / AWS S3 / 其它）？还是只做本地存储（那就锁死单实例）？
3. **§10.8**：时区输出方案 A / B / C？
4. **§10.9** 已确定使用 Prometheus 和 Alertmanager。由部署方选择外部通知接收端。
5. **§10.5**：定时发布精度 30 秒可以接受吗？

---

## 11. v3 修订（第 3 轮答复：2FA 与邮件）

> 本节覆盖第 10 节中与之冲突的内容。**第 10 节 unanswered 的 5 个问题已全部作答**。

### 11.1 本轮确认结果

| # | 决策 | 落点 |
|---|---|---|
| 1 | 密码哈希**默认 yescrypt，保留 argon2id** | 方案 (c)：`auth.password.algo = yescrypt \| argon2id`，默认 `yescrypt`；哈希串前缀分派，登录时自动 rehash 升级 |
| 2 | 对象存储**可自行配置**，先实现 **local + S3** | `StorageBackend::{Local, S3}`（已落在 `config::StorageBackend`）。**落地**：配置成 `s3` 会在启动校验时直接报错退出（见 §10.6.2），没有 endpoint / path-style 开关 |
| 3 | 时区**两者都给** | 方案 C：响应同时给 UTC 与本地渲染值；`users.timezone` + `site.default_timezone`；见 §11.4 |
| 4 | EOL 由 Prometheus 判定并转发给 Alertmanager | 快照可在严格模式退出前推送，详见 §11.3 |
| 5 | 定时发布精度 30 秒 | 采用，§10.5 不变 |
| 6 | **admin 及以上默认强制 2FA**，支持 TOTP 与邮箱 | 见 §11.2.1 |
| 7 | 注册可强制邮箱验证；**邮箱未启用时验证自动关闭** | 见 §11.2.2 |

> **落地注（密码哈希）**：只有 yescrypt 已实现（`BLOG_PASSWORD_ALGORITHM=yescrypt`）。`argon2id` 只是
> `PasswordAlgorithm` 枚举里的占位：配置成它会在启动时报 "not implemented yet" 并以退出码 2 结束，
> 登录时也不会自动 rehash。`needs_rehash` 的接口已就位，等 argon2 接线后启用。

### 11.2 新增能力设计

#### 11.2.1 双因素认证（TOTP + 邮箱 OTP）

**策略：由管理员标志驱动 + 可配置。** `BLOG_2FA_POLICY`：

| 值 | 语义 |
|---|---|
| `off` | 任何人都不强制 |
| `admins` | **默认**。`users.is_admin = true` 一律强制；其余用户可用但不强制 |
| `all` | 所有用户强制 |

- 强制名单由 **`is_admin` 标志**决定，不是组名 —— 组只是显示用的标签，"把某人提为管理员"就自动带上 2FA 要求。
  取值非法时启动失败（退出码 2），不会被静默忽略。

**登录流程（两阶段）：**

1. `POST /auth/sessions` → 密码校验通过后，若该用户已登记 TOTP：
   返回 `200 { "status": "2fa_required", "challenge_id": "...", "methods": ["totp","recovery_code"] }`（只有 `user_two_factor.email_enabled` 为真时才多一个 `"email"`，而代码里没有任何把它设为真的路径），
   并种一个**短期（5 分钟）HttpOnly 的挑战 Cookie**（`__Secure-2fa_challenge`，dev 下 `2fa_challenge`）；
   此时**不发放**会话 Cookie。
2. `POST /auth/2fa/challenges` body `{ method, code, trust_device }` → 校验通过后才签发正常会话。
   `trust_device` 字段被接受但忽略。

- 未登记因子但被策略强制：登录照常成功，但中间件（`require_second_factor`）只放行：
  `/api/v1/users/me`、`/api/v1/auth/2fa/totp`、`/api/v1/auth/sessions/current`、`/api/v1/auth/sessions`、
  `/healthz`、`/readyz`、`/robots.txt`、`/openapi.json`、`/rss.xml`、`/en/rss.xml`、`/sitemap-*`，
  `POST /api/v1/articles/{key}/views`，以及对 `/api/v1/articles`、`/api/v1/pages`、`/api/v1/categories`、
  `/api/v1/settings`、`/api/v1/media/` 的 `GET`；其余一律 `403` +
  Problem `type=.../two-factor-enrollment-required`。前端据此强制跳转绑定页。
- **TOTP**：项目内实现（`auth/totp.rs`，HMAC-SHA1，`sha2`），`SHA1` / 6 位 / 30 秒步长 / 允许 ±1 步漂移。
  - **一次性使用**：码被接受后，把它的 SHA-256 记入 Valkey `auth:totp-used:<user_id>:<sha256(code)>`（TTL 90 秒），
    窗口内再次提交同一个码即拒绝（`401 Invalid authentication code`）。登录、关闭 2FA、重生成恢复码共用这条规则；
    绑定时用来确认的那个码不登记，仍可再用一次。
  - 密钥是 20 字节随机数；`otpauth://` URI 的 issuer 硬编码为 `Blog`。
- secret 封存后存库：密钥取自 JWT 密钥（`BLOG_JWT_SECRET_FILE`），用 SHA-256 派生，16 字节随机 nonce +
    HMAC-SHA256 计数器模式的密钥流加密，再加 HMAC-SHA256 认证标签（Encrypt-then-MAC）。**不是 AES-256-GCM**，
    也没有独立的 `BLOG_SECRET_KEY_FILE`。
  - 登记时返回 `otpauth://` URI 与一次性展示的 secret，**之后任何接口都不再返回**。
- **邮箱 OTP**：下发端点与发送限流（每账号 60 秒 1 次、每小时 5 次）都在，但 `user_two_factor.email_enabled`
  没有任何写入路径，所以邮箱 2FA **实际不可用**。
- 第二阶段的限流：每次提交都消耗挑战的 5 次机会之一（无论对错）；另有每账号每 5 分钟 15 次的上限
  （第 16 次返回 `429`，这次仍然消耗一次机会）。
- **恢复码**：登记 2FA 时一次性下发 10 个恢复码（每个 10 字节随机，Base32），只存 SHA-256 哈希，
  用掉即失效（`used_at`）；用于设备丢失。
- **信任设备：未实现**（请求里的 `trust_device` 被忽略，不存任何设备）。
- 写 `audit_logs` 的动作：`auth.2fa_enabled`、`auth.2fa_disabled`、`auth.2fa_recovery_codes_regenerated`。
  **恢复码的使用不写审计**。
- `root` 的 2FA 丢失恢复没有专用命令；走与密码重置相同的 break-glass 路径（停服务后由运维直接操作数据库）。

新增表与端点：

| 表 / 端点 | 说明 |
|---|---|
| `user_two_factor`（user_id PK、totp_secret_enc、totp_confirmed_at、email_enabled、created_at、updated_at） | TOTP 密钥**加密**存储 |
| `user_recovery_codes`（user_id、code_hash、used_at、PK(user_id, code_hash)） | 恢复码，哈希存储 |
| `POST /auth/2fa/totp` | 未强制/已登录用户获取 secret + otpauth URI（一次性） |
| `PUT /auth/2fa/totp` | 提交一次 TOTP 校验码，确认登记，返回恢复码（仅此一次） |
| `DELETE /auth/2fa/totp` | 需密码 + 当前 TOTP 或恢复码；**被策略强制的用户不允许关闭**（`403`）；密码错 `401`；没有登记因子时返回 `200 { "enabled": false }` |
| `POST /auth/2fa/challenges` | 第二阶段校验 |
| `POST /auth/2fa/email-codes` | 下发邮箱 OTP（限流） |
| `POST /auth/2fa/recovery-codes` | 需已启用 2FA + 密码；未启用时 `400` |

> 与"防 Postman"的关系：2FA 的 challenge 阶段同样受 §10.10.2 的 Origin / `Sec-Fetch-*` / CSRF 约束。

#### 11.2.2 邮箱验证

- 配置：`BLOG_EMAIL_TRANSPORT` 取 `log`（dev 默认）/ `smtp` / `off`（其它环境默认）；没有 `BLOG_EMAIL_ENABLED`。
  `email_configured` 的推导：`log` 恒为真，`smtp` 要求 host 与 from 非空。
  `email_verification_effective = site_settings['registration.require_email_verification'] AND email_configured`，
  正好实现你说的「邮箱未启用时不开启邮箱验证」。
- 邮件发送是项目内实现（`auth/email.rs`）：`BLOG_EMAIL_TRANSPORT=log` 把信写进日志（dev 默认），
  `smtp` 走**明文 SMTP**（`BLOG_SMTP_HOST` / `BLOG_SMTP_PORT` / `BLOG_SMTP_USERNAME` / `BLOG_SMTP_PASSWORD` /
  `BLOG_SMTP_FROM`，10 秒超时；默认 `off`）。没有引入 `lettre`，也不支持 TLS —— 需要 TLS 的服务商要在前面放一个明文中继。
  发送失败只返回 `503 Email delivery is unavailable`，SMTP 的错误文本只进日志。
- 验证令牌：32 字节 CSPRNG（hex），**只把 SHA-256 哈希存 Valkey**，TTL 24 小时，一次性使用；
  端点 `POST /auth/email-verifications`（下发）、`PUT /auth/email-verifications`（确认）；每账号每小时 3 次，另有按 IP 的每分钟限流。
- 邮件正文**只含链接**，不含任何用户可控内容回显（避免 HTML 注入）；若将来加昵称问候，必须 HTML 转义。

### 11.3 严格模式下的生命周期推送

配置 `BLOG_EOL_PUSHGATEWAY_URL` 后，应用用 PUT 替换 `/metrics/job/blog-eol/blog_site/<BLOG_MONITORING_SITE>`。严格模式拒绝启动前先在 4 秒预算内尝试两次。运行期间推送失败会保留可抓取的结果，每分钟重发最新快照，保持原时间戳。失败时记录日志，严格模式的判定不受通知链路影响。

Prometheus 按站点挑选直接抓取和推送中时间最新的一批结果。同一依赖只保留当前状态。超过两倍检查间隔加 5 分钟后，旧快照不再用于告警，改报检查缺失。告警规则将即将到期或主流支持结束设为 warning，已停止维护或严格判定失败设为 critical。版本未知和数据源不可用在普通模式持续 5 分钟才告警。

[监控配置与规则](https://github.com/blog-rs/blog-rs/tree/dev/monitoring)包含默认隔离的抓取网络、Alertmanager 和关闭遥测的 Grafana。外部接收端由运营方配置。

Kubernetes 使用[监控 Chart](https://github.com/blog-rs/helm-charts/tree/dev/charts/blog-monitoring)。Trivy Operator 保留所有漏洞等级，包含 Low 和 Unknown。已完成的任务或旧版本可能仍有报告，启用 Pod 清单后可按运行状态筛选。合规看板按 CIS、NSA、PSS Baseline、PSS Restricted 展示结果，缺少自动判定的控制项单列为待复核。

### 11.4 时区方案 C（两者都给）

- 新增 `users.timezone`（IANA 字符串，列默认 `UTC`，**不取** `site.default_timezone`）；
  写入时用 Jiff 的内置 IANA 数据库 校验合法性，非法值 422。
- **落地**：只有 `/api/v1/` 下、且对象里出现这 9 个时间字段之一时才会渲染：`acknowledged_at`、`completed_at`、
  `created_at`、`email_verified_at`、`expires_at`、`last_login_at`、`publish_at`、`published_at`、`updated_at`
  （`user` 与 `roles` 子对象里的也算）。其它时间字段（如 `banned_until`）只有 UTC 值。渲染规则：

| 字段 | 格式 | 例 |
|---|---|---|
| `published_at` | UTC，RFC3339 带 `Z` | `2026-10-11T07:42:00Z` |
| `published_at_local` | 在**有效时区**渲染，带偏移量 | `2026-10-11T15:42:00+08:00` |
| `timezone` | 本次渲染所用的 IANA 时区名 | `Asia/Shanghai` |

- 有效时区优先级：`X-Timezone` 请求头 → 已登录用户的 `users.timezone` → `site.default_timezone` → `UTC`。
  请求头和用户设置中的时区名称都必须在 Jiff 时区表内，否则 422（**不做静默回退**，避免"时间显示对了但时区错了"的隐蔽 bug）。
- 输入：接受任何带偏移量的 RFC3339，一律归一化为 UTC 存储；不带偏移量的输入**直接 422**
  （不接受"看起来像本地时间"的裸时间，那是数据事故的常见来源）。
- 缓存：**落地**：响应不带 `Vary: Cookie, X-Timezone`；站点默认时区在进程内缓存 30 秒。要在 CDN/网关层缓存带 `*_local` 的响应，需要自己按 `Cookie` / `X-Timezone` 分区。

### 11.5 本轮新增依赖（落地情况）

| crate | 版本 | 用途 | 落地 |
|---|---|---|---|
| totp-rs | 6.0.0 | TOTP 生成与校验 | ❌ 未引入，改为 `auth/totp.rs` 手写 HMAC-SHA1 |
| aes-gcm | 0.11.1 | TOTP secret 加密 | ❌ 未引入，改为 HMAC-SHA256 密钥流 + 认证标签 |
| zeroize | 1.9.1 | 密钥用后清零 | ❌ 未引入 |
| qrcode | 0.14.1 | TOTP 二维码 | ❌ 未引入，只返回 `otpauth://` URI |
| lettre | 0.11.23 | SMTP 发信 | ❌ 未引入，改为 `auth/email.rs` 手写明文 SMTP |
| jiff-sqlx | 1.0.0 | `postgres, serde`，适配 PostgreSQL 时间戳 | ✅ 已引入 |
| argon2 | 0.6.0 | 第二套密码哈希 | ❌ 未引入，占位未接线（见 §11.1 注） |

实际依赖以 §2 的表为准。

### 11.6 落地情况

1. **§11.3 的方案** 已实现退出前推送，管理员页面已移除 EOL 告警。
2. **信任设备**：没有做（`trust_device` 被忽略）。
3. **未验证邮箱**：能登录；不能评论、`PUT` 点赞/收藏、发布文章（与推荐一致）；邮箱 2FA 不可用。
4. **邮件**：通用明文 SMTP，没有 TLS。

---

## 12. 测试基础设施修订：Apple container 取代 testcontainers（本地）

### 12.1 为什么必须改

规格书 §2 要求「用 `testcontainers` 起真实 PostgreSQL 与 Valkey」。
但本机使用 **Apple `container` CLI 1.5.0**，它**不提供 Docker 兼容 socket**（实测 `/var/run/docker.sock` 不存在，
`container system start` 也没有 docker-compat 选项），因此依赖 Docker API 的 `testcontainers` 无法工作。

### 12.2 修订后的方案（两端都满足）

> **落地注（2026-12-23）**：没有引入 `testcontainers`，也没有三级优先级的夹具。集成测试是三个文件
> （`tests/content_queries.rs`、`tests/permission_writes.rs`、`tests/valkey_kv.rs`），用 `#[sqlx::test(migrations = "./migrations")]`
> 标注并全部 `#[ignore]`；`sqlx::test` 读的是 `DATABASE_URL`（Makefile 会导出它），**`BLOG_TEST_DATABASE_URL` 没有任何代码读取**。
> 跑法是 `make test-integration`（`cargo test -- --ignored`），需要本机已有 PG 与 Valkey。
> CI 用单个 `blog:blog` 角色跑迁移和被测代码，没有拆 `migrator` / `app`。

集成测试夹具按**优先级**选择后端：

| 优先级 | 条件 | 行为 |
|---|---|---|
| 1 | 设置了 `BLOG_TEST_DATABASE_URL` / `BLOG_TEST_VALKEY_URL` | 直接用该端点，**不启动任何容器**（本地开发、Apple container 场景） |
| 2 | 未设置，且能连上 Docker socket | 用 `testcontainers` 起 PG + Valkey（**CI / GitHub Actions 场景**，与规格书一致） |
| 3 | 都不满足 | 测试**快速失败并给出可执行的修复命令**（`make db-up`），绝不静默跳过 —— §8 明确要求 SQL 注入与 XSS 用例不可 skip |

- 每个集成测试使用**独立的 schema 或数据库名**（`blog_test_<随机后缀>`），并在结束时 drop，保证可重复运行。
- 迁移由夹具在测试库上执行 `sqlx::migrate!`，因此**每个集成测试同时验证迁移 SQL**。

### 12.3 本地容器实测结果

| 项 | 值 |
|---|---|
| 容器运行时 | Apple `container` CLI 1.5.0 |
| PostgreSQL | `docker.io/library/postgres:17-alpine` → **PostgreSQL 17.11**（aarch64 musl） |
| Valkey | `docker.io/valkey/valkey:8-alpine` |
| 端口 | `5432`、`6379` 映射到宿主机 |

启动命令（已固化进 [`Makefile`](https://github.com/blog-rs/blog-rs/blob/dev/backend/Makefile) 的 `db-up` / `db-down` / `db-reset` / `db-shell` / `db-logs`）：

```sh
container run -d --name blog-postgres -p 5432:5432 \
  -e POSTGRES_USER=blog -e POSTGRES_PASSWORD=blog -e POSTGRES_DB=blog \
  docker.io/library/postgres:17-alpine
container run -d --name blog-valkey -p 6379:6379 docker.io/valkey/valkey:8-alpine
```

### 12.4 阶段 ① 的真实依赖验收记录

> 以下为当时版本的历史验收。现在业务端口已移除 `/metrics`，独立监听策略见 §5。

在 PostgreSQL 17.11 + Valkey 8 上实测（不再是"仅单元测试"）：

| 验证项 | 结果 |
|---|---|
| `--migrate` 应用 `0001` | ✅ `_sqlx_migrations` 记录 `version=1, success=t` |
| `citext` 扩展 | ✅ 1.6 已安装（PostgreSQL 13+ trusted extension，普通属主即可创建） |
| 5 个枚举类型 | ✅ 标签与设计完全一致（含 `article_status.scheduled`、`comment_status.pending`） |
| `GET /healthz` | ✅ 200 `{"data":{"status":"ok"},"meta":{}}` |
| `GET /readyz` | ✅ 200 `{"dependencies":{"postgresql":"up","valkey":"up"}}` |
| `GET /metrics` | ✅ 200，`blog_dependency_up{dependency="postgresql"} 1` |
| 未知路由 | ✅ 404 `application/problem+json` |
| 错误方法 | ✅ 405 `application/problem+json` + `allow: GET,HEAD` |
| 请求 ID | ✅ 响应头 `x-request-id` 存在 |

> 补充：PostgreSQL 17.11 的 `server_version_num = 170011`，阶段 ⑥ 的 EOL 判定现在可以用**真实版本号**验证，
> 不再需要靠伪造响应。

### 12.5 仍需注意

- 测试库与生产库**不能共用账号**：集成测试需要 DDL 权限，而应用运行账号按 §7.1 必须是最小权限账号。
  **落地**：CI 没有拆角色，迁移与被测代码都用同一个 `blog:blog` 账号；迁移里也没有 `GRANT` 语句。
  应用账号的最小权限要靠部署时的角色配置。
- Apple container 的端口发布在 `127.0.0.1` 上即可访问，无需额外配置。

---

## 13. 语言策略（第 4 轮追加）

需求方明确：**所有运行时输出一律英文，不做 i18n**；API 文档第一版用英文。

| 类别 | 语言 | 说明 |
|---|---|---|
| API 响应文案（Problem Details 的 `title`/`detail`、`errors[].message`） | **英文** | `AppError::to_problem()` 是唯一定义处 |
| 日志（`tracing` 事件消息、错误 `Display`） | **英文** | 含启动配置、依赖失败、停机信号等 |
| CLI 输出（`--help`、`--version`、`eprintln!`） | **英文** | |
| OpenAPI 文本（`info`、`summary`、`description`、schema 字段说明、tag） | **英文** | DTO 的 `///` 文档注释会直接进入 schema `description`，因此这部分必须英文 |
| 指标 HELP 文本（`metrics::describe_*`） | **英文** | |
| `docs/API.md` | **英文** | 第一版，见需求方要求 |
| 源码注释（`//`）、`DESIGN.md` | 中文 | 规格书 §0.5 的要求，需求方明确「代码注释可以不改」 |

**执行方式**：不引入任何 i18n 框架、不做语言协商——直接在代码里硬编码英文。
**落地**：这条静态检查没有进 CI。`scripts/quality/check.py` 里有同类检查的雏形，但后端 CI 工作流里没有这一步；
语言策略目前靠评审保证。

### 13.1 阶段 ① 的验证补记

| 验证项 | 结果 |
|---|---|
| `cargo fmt --check` / `cargo clippy -D warnings` | ✅ 0 warning |
| `cargo test` | ✅ 22 个测试全绿 |
| `GET /openapi.json` | ✅ OpenAPI **3.1.0**，3 条路径，8 个 schema，tag `ops` |
| 404 / 405 响应 | ✅ 英文 Problem Details |
| SIGTERM 优雅停机 | ✅ 记录 `shutdown signal received` → `HTTP server shut down gracefully` → 退出码 0 |

> 记录一个测试教训：用 `cd X && cmd &` 后台化时，`$!` 是**子 shell** 的 pid 而不是二进制的 pid，
> 直接 `kill -TERM $!` 会打偏，让人误判优雅停机失效。用 `workdir` 参数或 `exec` 才能拿到正确 pid。

---

## 14. 容器化构建与 crate 源审查（第 5 轮追加）

### 14.1 运行方式

本机用 **Apple `container`**（不是 Docker），已固化为 [`Makefile`](https://github.com/blog-rs/blog-rs/blob/dev/backend/Makefile) 的 `stack-*` 目标：

| 目标 | 作用 |
|---|---|
| `make stack-up` | 起 PG + Valkey → 构建镜像 → 起后端容器（带 `--migrate`）→ 自检 |
| `make stack-verify` | curl `/healthz`、`/readyz`、`/openapi.json` |
| `make stack-logs` | 查看后端容器日志 |
| `make stack-down` | 停后端容器（数据库保留） |
| `make stack-build-fast` | 本地/测试用的快速构建（放宽 release profile） |

**容器互联**：Apple container 的默认网络**不提供容器名 DNS 解析**（实测 `nslookup blog-postgres` 返回 NXDOMAIN），
`--network` 也不支持静态 IP。因此后端容器通过**宿主机网关**回连已发布的数据库端口：
`postgres://blog:blog@192.168.64.1:5432/blog`、`redis://192.168.64.1:6379/0`。
选它而不是数据库容器 IP 的原因：容器重建后 IP 会变，而 `-p` 发布的端口不会。

### 14.2 crate 源是否走国内镜像：审查结论

**结论：配置链路完整，cargo 必然读取 rsproxy 配置。** 证据链：

1. [`.cargo/config.toml`](https://github.com/blog-rs/blog-rs/blob/dev/backend/.cargo/config.toml) 内容为 `[source.crates-io] replace-with = "rsproxy-sparse"` +
   `sparse+https://rsproxy.cn/index/`。
2. [`.dockerignore`](https://github.com/blog-rs/blog-rs/blob/dev/backend/.dockerignore) **没有**排除 `.cargo/`（只排除了工作区内的 `CARGO_HOME` 目录 `.cargo-home/`）。
3. [Dockerfile](https://github.com/blog-rs/blog-rs/blob/dev/backend/Dockerfile) 第 21 行 `COPY .cargo/config.toml .cargo/config.toml`，在 `RUN cargo build` **之前**，
   且 `WORKDIR /src` —— cargo 会从当前目录向上查找 `.cargo/config.toml`，项目级配置对 source replacement 优先级高于 `$CARGO_HOME`。

### 14.3 一个值得记录的排查陷阱

排查时在构建容器的网络命名空间里观察到一条到 `151.101.194.132:80` 的连接，一度以为是绕过了镜像去了 crates.io。
**这是误判**：

- `crates.io` / `index.crates.io` / `static.crates.io` 与 **`deb.debian.org`** 都托管在 Fastly 的 `151.101.x.x` 段，
  光比对 IP 段无法区分；
- 反查确认 `deb.debian.org` 的地址**恰好包含** `151.101.194.132`，且端口是 **80**（Debian 镜像走 HTTP），
  而 crates.io 的下载走 **443**；
- 因此那条连接是运行阶段 `apt-get update` 产生的，与 cargo 无关。

**教训**：crates.io 与 Debian 镜像共用 CDN 网段，"看到 Fastly IP" 不能作为判断依据，必须结合**端口**与**反向解析**。

### 14.4 慢的根本原因（与镜像无关）

`container builder` 只有 `start/stop/delete/status`，**没有** `create`，构建器容器被固定在 **2 CPU / 2048 MB**
（`container list` 可见）。而 [`Cargo.toml`](https://github.com/blog-rs/blog-rs/blob/dev/backend/Cargo.toml) 的 `[profile.release]` 设置了 `lto = "thin"` +
`codegen-units = 1`，**对全部依赖生效**——这是低核机器上最慢的组合。~400 个依赖在 2 核上跑十几分钟属正常。

已落地的缓解措施：

- `BUILD_CPUS ?= 8` → `container build -c $(BUILD_CPUS)`（唯一可调杠杆；能否对已存在的 builder 生效需实测）；
- 构建日志用 `tee` 落盘到 `.build.log`（`container build | tail` 会把中间输出全部缓冲掉，看不到进度，
  也无法核对 `Downloading ... (registry \`rsproxy-sparse\`)`）；
- Dockerfile 新增 `CARGO_PROFILE_RELEASE_LTO` / `CARGO_PROFILE_RELEASE_CODEGEN_UNITS` 两个 build-arg，
  仅本地/测试构建传 `stack-build-fast` 使用，**生产镜像保持默认**。

**下次核对国内源的正确姿势**：`make stack-build` 后执行

```sh
grep -c 'registry `rsproxy-sparse`' .build.log   # > 0 即为确实走了国内源
grep -c 'registry `crates-io`'      .build.log   # 应为 0
```

### 14.5 第 6 轮：整栈实际打通（含两次误判的修正）

**最终状态**：`blog-postgres`、`blog-valkey`、`blog-backend` 三个 Apple container 全部 running；
`/healthz` → `{"status":"ok"}`、`/readyz` → `{"postgresql":"up","valkey":"up"}`、`/openapi.json` → `3.1.0`；
容器日志显示 `database migrations applied`，数据库侧 `_sqlx_migrations` 有 `version=1, success=t`。

**卡点有两个，先后被误判过，逐一修正：**

| 阶段 | 当时的判断 | 实际情况 |
|---|---|---|
| 第 1 次（35 min 无进展） | 以为在"慢编译" | **内存卡死**：CPU 0.4%、内存 1.87/2.00 GiB 顶格、Block I/O 完全冻结。根因是构建器默认仅 **2 CPU / 2048 MB**，而 `lto="thin"` + `codegen-units=1` 对全部依赖生效 |
| 第 2 次（8 G 内存后仍停滞） | 以为又是内存 | **网络超时重试**：日志 60 秒只涨 1 行，时间戳间隔 `196.8 → 315.6` ≈ 4×30s。根因是 rsproxy 对小体积冷门 crate **返回 200 但 30 秒零字节**，cargo 默认 `low-speed-limit=10B/s` + `timeout=30s` 判定超时并重试，**每次重试固定烧 30 秒**。该现象在宿主机上同样复现，与容器无关 |

**修正后的做法（已全部落地）：**

1. `container build` 的 **`-m/--memory`** 是关键参数（此前只用了 `-c`，漏看了被截断的帮助输出）。`container` 没有 `update`/`edit` 子命令，
   资源上限**只能在创建构建器时设定**，因此**无法不停机改内存**——必须重建构建器。
2. **离线构建**（`--target image-offline`）：先在宿主机把**容器目标平台**的依赖补进 cargo 缓存
   （`cargo fetch --locked --target aarch64-unknown-linux-gnu`，注意不带 `--target` 会去拉 wasm/windows 等所有平台而失败），
   再让容器 `CARGO_NET_OFFLINE=true` 构建。**构建耗时 1 分 21 秒**，且完全不受镜像抖动影响。
3. `.cargo/config.toml` 放宽 `[http] low-speed-limit = 1` / `timeout = 300` / `multiplexing = false`，
   让在线构建不再因慢传输反复重试（对 CI 同样有效）。

**镜像速度实测**（同一个 `bytes-1.12.1`，75 KB）：

| 镜像 | 速度 |
|---|---|
| USTC `mirrors.ustc.edu.cn/crates.io-index` | **357.8 KB/s** |
| NJU `mirror.nju.edu.cn` | 193.9 KB/s |
| SJTU `mirror.sjtu.edu.cn` | 87.5 KB/s |
| Aliyun `mirrors.aliyun.com/crates.io-index` | 44.7 KB/s |
| rsproxy.cn（当前默认） | 27.6 KB/s |

⚠️ **清华 TUNA 不能作为下载源**：其 `config.json` 里 `dl` 指向 **`https://static.crates.io/crates`**（官方 Fastly CDN），
索引在国内但下载仍走国外。

🔴 **一个被推翻的假设（重要）**：曾设想"多国内源 fallback，靠 cargo 累积缓存只补失败部分"。
实测 cargo 的 registry 缓存目录按 **registry URL 哈希**命名（`.cargo-home/registry/{index,cache}/rsproxy.cn-e3de039b2554c837`），
**换镜像 = 换目录 = 整份重新下载**。所以多源 fallback 的代价远高于直觉，不是廉价的补下载机制。

**需要 fallback 时的正确层次**：优先用离线缓存（本方案）；确实需要换源时，
换的是 `.cargo/config.toml` 里的默认源并**接受一次性重新下载**，而不是指望逐 crate 回退。

### 14.6 后端运行审查记录（第 7 轮）

> 以下保留当时的验证结果。当前版本将指标移到默认关闭的独立端口，生产配置以 §10.10 为准。

审查对象：Apple container 中运行的 `blog-backend:dev`。

**结论：运行正常。** 逐项证据：

| 类别 | 检查项 | 结果 |
|---|---|---|
| 容器 | 三容器状态 | postgres / valkey / backend 均 running |
| 资源 | 后端占用 | 16.62 MiB / 1 GiB，5 个进程，CPU 0% |
| 端点 | `/healthz` `/readyz` `/metrics` `/openapi.json` | 全部 200 |
| 端点 | 未知路由 / 错误方法 | 404 / 405，均为 `application/problem+json` |
| 契约 | 请求 ID | 每个响应带 `x-request-id` |
| 契约 | 容器内 `/openapi.json` 与仓库文件 | **逐字段一致**（无文档漂移） |
| 安全 | 运行身份 | `uid=10001(blog)` 非 root |
| 安全 | 日志敏感串 | `blog:blog` / `password` / `token=` / `Authorization` 命中均为 0 |
| 数据 | 迁移 | `_sqlx_migrations` 有 `version=1, success=t`；重启重跑无副作用（幂等） |
| 数据 | 扩展 | `citext`、`plpgsql` 已安装 |
| 代码 | TODO / FIXME / 桩实现 | 0 处 |

**负向测试（关键，证明探针不是摆设）：**

| 操作 | `/healthz` | `/readyz` |
|---|---|---|
| 停止 `blog-valkey` | **200**（存活探针不依赖外部依赖，符合设计意图） | **503**，problem+json 准确标注 `"valkey":"down"` |
| 重启 `blog-valkey` | 200 | 第 1 次尝试即恢复 200（`ConnectionManager` 自动重连有效） |

**审查中发现并修复的 1 个真实缺陷：**

`.env.example` 声称"未设置 `BLOG_METRICS_TOKEN` 时配置校验会拒绝 prod 下的这种组合"，
但 `Config::validate()` **并没有这条规则**——即生产环境忘记配令牌会**静默地**把 `/metrics` 暴露出去，
文档与实现不一致，且失败方向是"不安全"。

修复：新增 `BLOG_METRICS_ALLOW_UNAUTHENTICATED`（默认 false），
`prod` 下既无令牌又未显式承认时**拒绝启动（退出码 2）**，与 `dev_mode` 采用同一套「必须显式放行」的思路。
已用真实二进制验证：缺令牌 → 退出码 2 并给出明确英文提示；显式承认 → 越过配置校验。
单元测试同步补齐（现 18 个单元测试 + 4 个 bin 测试 + 1 个 doctest 全绿）。

**已知缺口（属阶段规划内，不是缺陷）：**

- 响应**尚无安全响应头**（`X-Content-Type-Options` / `X-Frame-Options` / `Referrer-Policy` / CSP / HSTS）——阶段 ⑦。
  （**已落地**：`security_headers` 中间件现在会加 `X-Content-Type-Options: nosniff`、`X-Frame-Options: DENY`、
  `Referrer-Policy: no-referrer`、`Permissions-Policy`、`Cross-Origin-Opener-Policy`、`Cross-Origin-Resource-Policy`、
  `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'` 与 `X-Robots-Tag`；没有 HSTS。HTML 的 CSP 由网关加。）
- 请求体大小限制**未能实测**：当前唯一的 POST 路由 `/healthz` 会先返回 405，没有能真正接收 body 的端点，
  要等阶段 ② 有 POST 端点后再补测。
- `blog_dependency_up` 是**按需更新的 gauge**：只有 `/readyz` 被调用时才刷新。
  生产由负载均衡周期性探测，正常；但如果哪天没人探测，指标会停留在旧值。

**一个被顺带验证的设计决策：** 负向测试中 `blog-valkey` 的容器 IP 从 `192.168.64.2` 变成了 `192.168.64.10`，
而**后端毫发无损**——因为它连的是宿主机网关 `192.168.64.1` + 已发布端口。
这正好证实了当初「用宿主机网关而不是容器 IP」的选择是对的。
