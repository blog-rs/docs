# 个人博客后端 —— 设计文档（阶段 0）

> 状态：**待确认（v2）**。本文档对应规格书 §0 第 1 条「先设计，后编码」。
> **第 10 节（v2 修订）覆盖第 2–7 节中与之冲突的内容**；第 1、8、9 节仍然有效。
> 版本核对时间：本次会话；版本号来自 rsproxy.cn 的 crates.io 稀疏索引（等价于 crates.io 官方索引），非记忆值。
> 确认本文档（尤其第 9 节的 10 个问题）后进入阶段 ① 骨架实现。

---

## 1. 范围与术语复核

| 术语 | 定义 | 对应表 |
|---|---|---|
| 作品（work） | 所有公开内容 = 页面 + 分类 + 文章 | `pages` / `categories` / `articles` |
| 分类（category） | 文章的归属分组，作者可自建自管。**不叫 group** | `categories` |
| 用户组（group） | 6 条系统内置权限基线 | `groups` |
| 角色（role） | 在组基线上做 allow/deny 差量的模板 | `roles` + `role_permissions` |

规格书 §1 的术语统一已落实：代码中 `group` 只出现于用户组相关标识符，`category` 只出现于分类；
数据库表名用 `groups` / `categories`，不存在 `article_groups`。

---

## 2. 技术选型核对结果

选型全部保持规格书要求，未替换框架。以下为**实际核对过的版本（最新稳定版）**：

| crate | 版本 | 用途 / features |
|---|---|---|
| tokio | 1.53.2 | `rt-multi-thread, macros, signal, net, time, sync, fs` |
| axum | 0.8.9 | `json, query, macros, http2, original-uri, matched-path` |
| tower | 0.5.3 | `util` |
| tower-http | 0.7.1 | `trace, request-id, timeout, limit, catch-panic, cors, compression-gzip` |
| sqlx | 0.9.0 | `runtime-tokio, tls-rustls-ring, postgres, uuid, chrono, json, migrate, derive` |
| serde | 1.0.229 | `derive` |
| serde_json | 1.0.152 | `preserve_order`（可选，不开启） |
| validator | 0.21.0 | `derive` |
| utoipa | 6.0.0 | `axum_extras, uuid, chrono, preserve_order` |
| utoipa-axum | 0.3.0 | 路由与 OpenAPI 绑定 |
| utoipa-swagger-ui | 10.0.1 | 仅 debug/`swagger-ui` feature 启用 |
| tracing | 0.1.44 | — |
| tracing-subscriber | 0.3.23 | `env-filter, json, fmt, time` |
| metrics | 0.24.6 | — |
| metrics-exporter-prometheus | 0.18.3 | `http-listener` 关闭，走 axum 端点 |
| argon2 | 0.6.0 | `std, password-hash` |
| password-hash | 0.6.1 | `rand_core` |
| jsonwebtoken | 11.1.0 | HS256/EdDSA，`rust_crypto` 重新启用 |
| uuid | 1.28.0 | `v7, v4, serde` |
| chrono | 0.4.45 | `serde, clock` |
| time | 0.3.x | 仅 `tracing-subscriber` 的 RFC3339 输出 |
| thiserror | 2.0.21 | 领域错误 |
| anyhow | 1.0.104 | 仅 `main` 与启动期 |
| dotenvy | 0.15.7 | `.env` 加载 |
| config | 0.15.27 | `toml` 可选配置文件 |
| redis | 1.7.1 | `tokio-comp, connection-manager, aio, keep-alive`（Valkey 走 RESP，兼容） |
| rand | 0.10.3 | CSPRNG（bootstrap token） |
| data-encoding | 2.11.1 | Base32 编码（替代 `base32` crate，维护更活跃） |
| reqwest | 0.13.5 | `json, rustls-tls, gzip, http2`；仅 EOL 查询使用 |
| sha2 | 0.11.0 | refresh token 哈希 |
| hmac | 0.13.0 | 常量时间比较辅助 |
| subtle | 2.x | 常量时间比较（token 校验） |
| ammonia | 4.1.7 | Markdown 渲染白名单清洗 |
| pulldown-cmark | 0.13.4 | Markdown 解析（`html` 选项**关闭**） |
| testcontainers | 0.28.0 | 集成测试，`blocking` 关闭 |
| regex | 1.13.1 | 输入校验 |
| once_cell | 1.21.4 | 静态白名单 |
| url | 2.5.8 | URL scheme 校验 |
| http-body-util | 0.1.5 | 测试中收集响应体 |
| clap | 4.6.7 | `blogctl` 子命令（`bootstrap-token show`） |

**已明确不引入**：SeaORM / Diesel（换取编译期 SQL 校验，不换）、`config` 之外的配置框架、
重量级 DI 框架、`tera`/`askama`（v1 不做服务端模板渲染）、`tower_governor`（限流自己基于 Valkey 实现，
因为要求 IP + 账号双维度且要有"失败 10 次锁 15 分钟"的持久状态）。

### 2.1 关于「编译期校验宏 vs 严格参数化查询」

§2 原文允许二选一（"必须使用编译期校验的宏查询**或**严格参数化查询"）。本设计选择后者：

- 全部走 `sqlx::query_as::<_, T>(...).bind(...)` 的运行时严格参数化查询，`T: FromRow`；
- 理由 1：`query!` 宏需要在编译期连一个真实 PostgreSQL；交付环境（本机）无 Docker/PG，
  编译期宏会让项目**无法在本机编译与验证**，这与「交付可运行状态」冲突。
- 理由 2：repository trait 抽象要求 SQL 集中在 `repo` 层，运行时查询更容易做方言隔离。
- 补偿措施：① 全部 SQL 集中在 `src/repo/pg/*.rs`，禁止 handler 内出现 SQL；
  ② 动态部分只允许白名单枚举映射（§7.1）；③ 每条 SQL 都有对应集成测试，在真实 PG 上跑；
  ④ `sqlx::migrate!` 仍然在编译期嵌入迁移文件。

> 若你坚持 `query!` 宏，请在确认时说明，我会改为宏 + `.sqlx/` 离线元数据，代价是本地必须跑 `cargo sqlx prepare`。

---

## 3. 数据模型

### 3.1 主键与时间约定

- **主键：UUID v7**，由应用层 `Uuid::now_v7()` 生成，列类型 `uuid`，`DEFAULT gen_random_uuid()` 作为兜底。
  理由：时间有序（B-tree 顺序插入，避免 v4 的随机写放大）、不暴露自增规模、多实例无需协调序列。
  代价：16 字节 vs 8 字节；`audit_logs` 这类纯追加高写入表改用 `bigint GENERATED ALWAYS AS IDENTITY`，
  因为审计表只追加、天然有序，且需要高效的"按时间倒序"分页。
- 所有时间列 `timestamptz`，服务端统一 UTC（`SET TIME ZONE 'UTC'` 于连接层）。
- 软删除 `deleted_at timestamptz`；**所有唯一约束都用部分唯一索引并带 `WHERE deleted_at IS NULL`**
  （`groups` / `user_roles` / `role_permissions` 等无软删除的表除外）。
- 枚举用 PG 原生 enum 类型（`content_status` 等），便于约束与索引。
- 列表查询一律游标分页：默认 `page_size=20`，上限 100；游标 = base64url(`(sort_key, id)`)，
  SQL 用行值比较 `(published_at, id) < ($1, $2)`，避免 offset 深分页。排序字段走白名单枚举。

### 3.2 ER 图

```mermaid
erDiagram
    groups ||--o{ users : "group_key (1 用户 1 组)"
    users ||--o{ user_roles : "被授予"
    roles ||--o{ user_roles : "被授予"
    roles ||--o{ role_permissions : "差量"
    permissions ||--o{ role_permissions : "FK 校验"
    permissions ||--o{ user_permission_overrides : "FK 校验"
    users ||--o{ user_permission_overrides : "个人覆盖"
    users ||--o{ roles : "created_by"

    users ||--o{ pages : author
    users ||--o{ categories : owner
    categories ||--o{ categories : "parent_id (<=2 层)"
    users ||--o{ articles : author
    categories ||--o{ articles : "category_id (可空)"
    pages ||--o{ slug_history : "旧 slug"
    articles ||--o{ slug_history : "旧 slug"
    categories ||--o{ slug_history : "旧 slug"

    articles ||--o{ comments : "article_id"
    users ||--o{ comments : user
    comments ||--o{ comments : "parent_id (最多 1 层回复)"
    articles ||--o{ likes : "article_id"
    users ||--o{ likes : user
    articles ||--o{ bookmarks : "article_id"
    users ||--o{ bookmarks : user

    users ||--o{ audit_logs : actor
    users ||--o{ bootstrap_state : completed_by

    groups {
        smallint id PK
        text key UK "reader|member|author|admin|superadmin|root"
        text name
        text description
        bool is_system "恒 true，只读"
    }
    permissions {
        text key PK "代码常量的镜像，只为 FK 完整性"
        text category
    }
    users {
        uuid id PK
        citext username UK
        citext email UK
        text password_hash
        text display_name
        text avatar_url "CHECK http(s)"
        text bio
        text group_key FK
        user_status status
        timestamptz email_verified_at
        timestamptz last_login_at
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }
    roles {
        uuid id PK
        citext key UK
        text name
        text description
        uuid created_by FK
        bool is_system
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }
    role_permissions {
        uuid role_id PK_FK
        text permission PK_FK
        perm_effect effect "allow|deny"
    }
    user_roles {
        uuid user_id PK_FK
        uuid role_id PK_FK
        uuid granted_by FK
        timestamptz granted_at
        timestamptz expires_at "可空"
    }
    user_permission_overrides {
        uuid user_id PK_FK
        text permission PK_FK
        perm_effect effect
        text reason
        uuid granted_by FK
        timestamptz granted_at
    }
    bootstrap_state {
        bool id PK "单行，CHECK(id)"
        bool setup_completed
        timestamptz completed_at
        uuid completed_by FK
        timestamptz token_rotated_at
    }
    pages {
        uuid id PK
        citext slug UK
        text title
        text content_md
        content_status status "draft|published"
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
        uuid parent_id FK "可空，最多 2 层"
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
        article_status status "draft|published|archived"
        timestamptz published_at
        bigint view_count
        bool allow_comment
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }
    slug_history {
        text resource_type PK "page|article|category"
        citext old_slug PK
        uuid resource_id
        timestamptz changed_at
    }
    comments {
        uuid id PK
        uuid article_id FK
        uuid user_id FK
        uuid parent_id FK
        smallint depth "0|1"
        text content_md
        comment_status status "visible|hidden|deleted"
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
    site_settings {
        text key PK
        jsonb value
        uuid updated_by FK
        timestamptz updated_at
    }
    audit_logs {
        bigint id PK "IDENTITY，只追加"
        uuid actor_id FK
        text action
        text target_type
        text target_id
        jsonb before
        jsonb after
        inet ip
        text request_id
        timestamptz created_at
    }
```

### 3.3 关键约束与索引

| 表 | 约束 / 索引 |
|---|---|
| `users` | `UNIQUE (username) WHERE deleted_at IS NULL`（citext 天然大小写不敏感）；`UNIQUE (email) WHERE deleted_at IS NULL`；**`UNIQUE (group_key) WHERE group_key='root'`**（§4.4.6 的"root 最多一条"，比"未删除的 root 最多一条"更强）；`idx users(group_key)` |
| `groups` | `key` 有 `CHECK (key IN (...))`；**触发器 `groups_immutable` 拒绝 UPDATE/DELETE**（§4.2「不可通过 API 增删改」的数据库兜底） |
| `roles` | `UNIQUE (key) WHERE deleted_at IS NULL`；`CHECK (key ~ '^[a-z][a-z0-9_]{2,63}$')` |
| `role_permissions` | PK `(role_id, permission)`；`permission` FK → `permissions(key)` |
| `user_roles` | PK `(user_id, role_id)`；**触发器 `forbid_root_role_or_override` 拒绝给 `group_key='root'` 的用户授角色/覆盖**（§4.4.5 数据库兜底） |
| `user_permission_overrides` | PK `(user_id, permission)`；同上触发器 |
| `pages` / `articles` | `UNIQUE (slug) WHERE deleted_at IS NULL`；`CHECK (status <> 'published' OR published_at IS NOT NULL)`；`CHECK (status <> 'draft' OR published_at IS NULL)`；文章列表索引 `(status, published_at DESC, id DESC) WHERE deleted_at IS NULL`、`(category_id, published_at DESC) WHERE deleted_at IS NULL`、`(author_id, created_at DESC) WHERE deleted_at IS NULL` |
| `categories` | `UNIQUE (slug) WHERE deleted_at IS NULL`；`CHECK (parent_id IS NULL OR parent_id <> id)`；触发器 `categories_max_depth` 保证最多 2 层（父节点必须 `parent_id IS NULL`）；`CHECK (owner_id IS NOT NULL)` |
| `comments` | `CHECK ((depth = 0) = (parent_id IS NULL))`；`CHECK (depth IN (0,1))`；触发器保证 `parent_id` 的 `article_id` 与被回复对象一致、父评论 `depth=0`；索引 `(article_id, created_at DESC, id DESC) WHERE deleted_at IS NULL AND status='visible'` |
| `likes` / `bookmarks` | `UNIQUE (user_id, article_id) WHERE deleted_at IS NULL`；`PUT` 用 `ON CONFLICT (user_id, article_id) WHERE deleted_at IS NULL DO UPDATE SET deleted_at = NULL, created_at = now()` 实现幂等复活 |
| `audit_logs` | 触发器拒绝 UPDATE/DELETE；索引 `(created_at DESC)`、`(actor_id, created_at DESC)`、`(target_type, target_id, created_at DESC)`；应用角色在 DB 层只被授予 `INSERT, SELECT` |
| `slug_history` | PK `(resource_type, old_slug)`；查询不到 live 记录时回落到这里命中则 `301`，未命中 `404`（§5「不要静默 500」） |
| `site_settings` | `key` 有白名单 CHECK（见 §7 设置键表） |

### 3.4 规格书未列出但设计上必需的补充表

> 规格书 §3 声称"至少包含以下表"，因此以下 3 张为设计阶段的**主动增补**，请确认。

1. **`permissions`**：权限点清单（§4.3）的镜像表，由迁移播种，**无任何 API**。
   仅用于 `role_permissions` / `user_permission_overrides` 的外键完整性——否则数据库里可能写入拼错的权限点。
   代码侧的 `Permission` 枚举仍是唯一真源，迁移文件里的一致性由单元测试断言（枚举 ↔ 迁移 CHECK 列表逐项比对）。
2. **`site_settings`**：§5 要求 `GET/PATCH /settings`，但 §3 没有对应表。
3. **`slug_history`**：§5 要求 slug 变更后"旧链接可 301 或明确 404"；不做历史表就只能 404。
   成本很低（一张两列主键的小表 + 变更时插一行），对 SEO 有价值。

**明确不加**：`tags` / `article_tags`（§3 默认不引入）、`refresh_tokens` 表（令牌只存 Valkey 哈希）。

### 3.5 Valkey key 设计（不带表，但属于数据模型）

| key | 值 | TTL | 用途 |
|---|---|---|---|
| `auth:rt:<user_id>:<token_id>` | refresh token 哈希 + 元数据(JSON) | 7–30 天 | 一次性轮换；重复使用 → 吊销该用户全部会话 |
| `auth:rt_used:<token_id>` | `1` | 与 rt 同长 | 检测旧 token 复用 |
| `auth:session_count:<user_id>` | 计数 | 滚动 | "登出全部设备" |
| `rate:<scope>:<dimension>:<bucket>` | 计数 | 窗口长度 | 限流（IP + 账号双维度） |
| `lock:rate:<scope>:<dimension>` | `1` | 15 分钟 | 连续失败锁定 |
| `lock:setup` | `1` | 完成即写 | `POST /setup` 的 `SET NX` 分布式锁 |
| `eol:cache:<product>` | `{fetched_at, cycles}` | 1h | EOL 查询缓存；Valkey 键缺失时立即回源，本地文件仅供严格模式回源失败兜底 |
| `cache:article:<slug>` | 序列化文章 | 5 分钟 | 可选读缓存（v1 只做 readiness 探测，不强制启用） |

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
- 掩码必须是单个十六进制字符 `0-9A-F`；数据库 CHECK + 触发器兜底，API 写入时同样校验（422）。
- `users.is_admin` 是内置管理员开关：管理员无视内容位掩码，并独占用户、设置、审计、媒体、页面、分类、审批等后台能力。
- `groups` / `users.group_key` 保留为**纯标签**（注册默认组、筛选、展示），不参与任何判定。
- 角色模板、`user_roles`、`user_permission_overrides`、`permissions` 镜像表已在迁移 `0012` 中删除。

### 4.2 判定规则

| 动作 | 要求 |
|---|---|
| 创建文章 | `post.own` 含 `2` |
| 修改 / 发布 / 归档 / 定时 | 自己的文章 `post.own` 含 `4`；他人文章 `post.other` 含 `4` |
| 删除文章 | 对应范围的 `8` |
| 创建评论 | `comment.own` 含 `2`；评论他人文章需 `post.other` 读位；回复他人评论需 `comment.other` 读位 |
| 删除评论 | 对应范围的 `8` |
| 查看草稿 / 待审 | 对应范围的读位（`1`）；公开内容匿名可读 |
| 点赞 / 收藏 | 登录即可 |
| 后台管理 | `is_admin = true` |

判定实现是纯函数：`Principal::can(resource, action, owner_id)`、`can_create`、`can_view_non_public`、
`can_create_comment`（`src/perm/permission.rs`）。`DenyReason` 可记录进日志与审计。

### 4.3 审批流程（优化建议的落点）

- 站点设置 `content.post_requires_approval` 控制文章是否需要审批；评论复用 `comment.moderation_enabled`。
- 开启后，非管理员创建的文章进入 `pending` 状态，公开接口不可见，作者本人可见；管理员通过
  `POST /articles/{id}/approve|reject` 审批，审批写审计并禁止作者审批自己的内容。
- 审批人与后台能力一样由 `is_admin` 决定，不占用内容位掩码。
- 若将来把审批下放到非管理员：在 `other` 范围增加 `0x10` 位（`"post":{"own":"F","other":"1F"}`），JSON 向后兼容。

### 4.4 封禁生命周期

- 封禁记录存放在独立的 `user_bans` 表：每次封禁一行，`lifted_at IS NULL` 且未到期的行是生效中的封禁。
- `banned_until IS NULL` 表示永久封禁；`reason` 可选（≤500 字符）。
- `users.status` 是与生效记录同步的账号状态标志（`active` / `banned`），仅用于快速判定。
- 到期自动解封：登录、刷新令牌与每次认证请求都会先清理到期记录（写 `lifted_at`、恢复 `status`）。
- 管理员可随时解封（`DELETE /users/{id}/ban`）或修改生效中的封禁（再次 `PUT /users/{id}/ban`）。
- 被封账号登录返回 `403 account-banned`，携带 `banned_until` 与 `ban_reason`，由后台封禁页展示。

### 4.5 不变量

| # | 不变量 | 实现位置 |
|---|---|---|
| 1 | 只有管理员能变更账号权限/状态 | `admin/authorization.rs::change_access`（actor.is_admin） |
| 2 | 不得降级、禁用或删除自己 | 同上（目标 == actor 时 403） |
| 3 | 最后一个活跃管理员不可移除 | `count_active_admins` 子查询 + advisory lock |
| 4 | 每次权限/管理员/状态/删除变更必写审计，写失败事务回滚 | 同一事务内 `audit::append` |
| 5 | 掩码格式在数据库、迁移、API 三处校验 | `user_permissions_shape` CHECK + `user_permissions_mask` 触发器 + serde |
| 6 | 无权限一律返回 404，不泄露资源是否存在 | `CurrentUser::deny`、`ArticleError::Forbidden` 映射、媒体/评论判定 |

---

## 5. API 设计

- 前缀 `/api/v1`；响应统一 `{ "data": ..., "meta": {...} }`；错误 RFC 9457 `application/problem+json`。
- 令牌方案见 §9 问题 10；默认：`Authorization: Bearer <access_jwt>` +
  refresh token 放 `HttpOnly; Secure; SameSite=Strict` Cookie（同域部署时），并校验自定义头 `X-Requested-With`。
- 所有集合端点：`?page_size`（默认 20，上限 100）、`?cursor`、`?sort`（白名单枚举映射，禁止拼接）。
- 健康与运维：

| 方法 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| GET | `/healthz` | 无 | 存活，纯进程检查，不碰依赖 |
| GET | `/readyz` | 无 | 就绪，探测 PG `SELECT 1` + Valkey `PING`，任一失败返回 503 |
| GET | `/metrics` | 内网或 `X-Metrics-Token` | Prometheus 文本 |
| GET | `/openapi.json` | 无 | 由 utoipa 生成，与路由同一来源 |

- 初始化：

| 方法 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| GET | `/setup/status` | 无 | `{setup_completed, setup_available}` |
| POST | `/setup` | bootstrap token | 创建唯一 root；成功后再调用 → `410 Gone` |

- 认证（`POST /auth/logout` 需 access token；其余不需要）：

| 方法 | 路径 | 关键鉴权 |
|---|---|---|
| POST | `/auth/register` | 站点开关 `registration.enabled`，关闭时 `403`；默认组 `reader` |
| POST | `/auth/login` | 限流；失败信息统一，不区分"用户不存在" |
| POST | `/auth/refresh` | 一次性轮换；复用检测 → 吊销全部会话 + 审计 |
| POST | `/auth/logout` | 吊销当前 refresh token |
| POST | `/auth/logout-all` | 吊销该用户全部会话 |

- 内容：

| 方法 | 路径 | 关键鉴权 |
|---|---|---|
| GET | `/pages` | `page:read`；非管理员只能看到 `published` |
| POST | `/pages` | `page:create` |
| GET | `/pages/{slug}` | `page:read`（草稿需 `page:update:any`） |
| PATCH | `/pages/{slug}` | `page:update:own` 或 `page:update:any` |
| DELETE | `/pages/{slug}` | `page:delete:any` |
| GET | `/categories` | `category:read` |
| POST | `/categories` | `category:create` |
| GET | `/categories/{id}` | `category:read` |
| PATCH | `/categories/{id}` | `category:update:own` / `:any` |
| DELETE | `/categories/{id}` | `category:delete:own` / `:any` |
| GET | `/articles` | `article:read`；支持 `?category_id` `?author_id` `?status` `?q` |
| POST | `/articles` | `article:create` |
| GET | `/articles/{slug}` | `article:read` |
| PATCH | `/articles/{slug}` | `article:update:own` / `:any` |
| DELETE | `/articles/{slug}` | `article:delete:own` / `:any` |
| POST | `/articles/{id}/publish` | `article:publish`，幂等（已发布返回 200） |
| POST | `/articles/{id}/archive` | `article:publish`，从 published → archived |

- 互动：

| 方法 | 路径 | 关键鉴权 |
|---|---|---|
| GET | `/articles/{id}/comments` | `comment:read`，游标分页，只返回 `visible` |
| POST | `/articles/{id}/comments` | `comment:create`；`parent_id` 只能是顶层；`allow_comment=false` → 403 |
| PATCH | `/comments/{id}` | `comment:update:own`（`comment:delete:any` 不能改内容，只能隐藏） |
| DELETE | `/comments/{id}` | `comment:delete:own` / `:any`（软删除，保留占位） |
| PUT | `/articles/{id}/like` | `like:create`；**幂等**，重复 PUT 返回 200（不返回 409） |
| DELETE | `/articles/{id}/like` | `like:create`；幂等，未点赞也返回 204 |
| PUT | `/articles/{id}/bookmark` | `bookmark:create`；幂等 |
| DELETE | `/articles/{id}/bookmark` | `bookmark:create`；幂等 |

- 用户与权限：

| 方法 | 路径 | 关键鉴权 / 约束 |
|---|---|---|
| GET | `/users/me` | `user:update:own`（自己的资料恒定可读） |
| PATCH | `/users/me` | `user:update:own`；不可改自己的 `group_key` |
| PUT | `/users/me/password` | 需当前密码；成功后吊销其他会话 |
| GET | `/users` | `user:read` |
| GET | `/users/{id}` | `user:read` |
| PATCH | `/users/{id}` | `user:update:any`；受 §4.4-2/3/4/7 约束 |
| DELETE | `/users/{id}` | `user:delete:any`；受 §4.4-2/3/4/7 约束 |
| PUT | `/users/{id}/group` | `group:assign`；受 §4.4-2/3/4/7 约束 |
| PUT | `/users/{id}/roles` | `role:assign`；整体替换；子集校验；root 目标 → 403 |
| PUT | `/users/{id}/overrides` | `permission:override`；整体替换；子集校验；root 目标 → 403 |
| GET | `/groups` | 任何已认证用户可读（只读资源） |
| GET | `/roles` | `role:read` |
| GET | `/roles/{id}` | `role:read` |
| POST | `/roles` | `role:create`（superadmin/root） |
| GET | `/settings` | `setting:read` |
| PATCH | `/settings` | `setting:update`；键白名单，值做类型与范围校验 |
| GET | `/audit-logs` | `audit:read`；只读，无 DELETE 端点 |

- 所有写操作携带 `Idempotency-Key`（可选）：`PUT`/`DELETE` 本身幂等无需 key，`POST` 支持
  在 Valkey 中做 24h 去重（v1 仅对 `/setup`、`/articles`、`/comments` 启用）。
- slug 变更：`PATCH` 带新 `slug` 时旧值写入 `slug_history`；`GET /{resource}/{old_slug}` 命中历史 → `301 Location: /api/v1/{resource}/{new_slug}`。

---

## 6. EOL 校验（`--safe-mode`）决策表

### 6.1 数据来源与判定

1. 启动连接 PG 读 `SHOW server_version_num`（如 `160003` → `16.3`）。
2. 连接 Valkey 读 `INFO server`：优先 `valkey_version`，回退 `redis_version`；两者都无 → 视为未知版本。
3. 向 `https://endoflife.date/api/{product}.json` 取 cycles，取 `cycle` 与 `latest` 匹配：
   先精确匹配 cycle，再回退主版本号匹配。
4. 判定：`today > eol` → EOL；`support < today <= eol` → 超出主流支持；无法映射 → 未知版本。

### 6.2 行为矩阵（默认值，可用配置对单个产品覆盖）

| 情况 | 有 `--safe-mode` | 无 `--safe-mode` |
|---|---|---|
| 版本已 EOL | **ERROR，退出码 3，拒绝启动** | WARN，继续启动 |
| 超出 support 未 EOL | WARN | WARN |
| 版本未知/无法映射 | **ERROR，退出码 3**（fail-closed） | WARN，继续 |
| endoflife.date 超时或不可达 | **ERROR，退出码 3**（fail-closed） | WARN，继续启动，不阻塞业务 |
| `eol.allow_stale_cache=false`（默认） | safe-mode 下必须实时请求成功 | 允许用缓存 |
| `eol.allow_stale_cache=true` | safe-mode 下允许用**未过期**缓存 | 允许用缓存 |

- 网络：连接超时 3s、总超时 10s、最多重试 2 次（指数退避）、`User-Agent: blog-backend/<version>`，不发敏感信息。
- 缓存：Valkey `eol:cache:<product>`（TTL 24h）+ 本地文件 `./run/eol-cache/<product>.json` 双写，
  记录 `fetched_at`；TTL 过期即视为不可用（stale 不被接受）。
- 启动日志结构化字段：`eol.product`、`eol.server_version`、`eol.matched_cycle`、`eol.support`、
  `eol.eol`、`eol.verdict`、`eol.source`(live|cache)，以及 `eol.allow_stale_cache`、`eol.safe_mode` 的取值
  （§6.2 明确要求打印 `allow_stale_cache` 取值）。
- 可测试性：`trait EolSource { async fn fetch(&self, product) -> Result<Vec<Cycle>> }`，
  生产实现是 `HttpEolSource`，测试注入 `StubEolSource`，从而离线跑完 4 种情况 × 2 种模式的矩阵。
- 退出码：配置错误 = 2，EOL 拒绝启动 = 3，依赖不可达 = 4（写进 README）。

---

## 7. 站点设置键（白名单）

| key | 类型 | 默认 | 可否 API 修改 |
|---|---|---|---|
| `site.title` | string | `"My Blog"` | ✓ |
| `site.description` | string | `""` | ✓ |
| `site.base_url` | string(https) | — | ✓ |
| `registration.enabled` | bool | `false` | ✓ |
| `registration.default_group` | enum(reader/member) | `reader` | ✓ |
| `content.default_page_size` | int(1..100) | `20` | ✓ |
| `content.max_page_size` | int(1..100) | `100` | ✓ |
| `comment.allow_comment_default` | bool | `true` | ✓ |
| `csp.extra_directives` | string | `""` | ✓（仅拼接受控指令，不放开 `script-src`） |
| `eol.safe_mode_strict` | JSONB | `{"postgresql":false,"valkey":false}` | **只读展示**，由配置文件/环境变量决定 |

> **安全边界**：§6.2 说「允许在配置文件中覆盖单个产品」——我按"配置文件覆盖"，**不**把这个开关做成
> 运行时 API 可改，因为让应用自己放宽启动期的 fail-closed 策略等于把安全边界交给业务接口。
> CSP 同理：`setting:update` 只能追加受控指令，不能把 `script-src` 放开成 `'unsafe-inline'`。

---

## 8. 目录结构

```
backend/
├── Cargo.toml
├── build.rs                       # 注入 git sha / 版本号给 User-Agent 与 metrics
├── README.md                      # 本地启动/迁移/初始化/部署/排障/退出码
├── DESIGN.md                      # 本文件
├── docs/
│   ├── API.md                     # 人类可读 API 文档（由 openapi.json 与手写说明合成）
│   └── SECURITY.md                # 威胁模型与 break-glass 流程
├── openapi.json                   # utoipa 生成，CI 断言与路由一致
├── Dockerfile                     # 可选 Docker 路径，支持离线构建。默认使用仓库根目录的 packaging/
├── compose.yaml                   # PG + Valkey + 服务
├── justfile
├── .env.example
├── deny.toml
├── .github/workflows/ci.yml
├── migrations/                    # sqlx::migrate! 嵌入
│   ├── 0001_extensions_and_enums.sql
│   ├── 0002_permissions_groups_users.sql
│   ├── 0003_roles_and_audit.sql
│   ├── 0004_content.sql
│   ├── 0005_interactions.sql
│   ├── 0006_settings_and_slug_history.sql
│   └── 0007_triggers_immutability.sql
├── src/
│   ├── main.rs                    # 只做：解析 CLI → 加载配置 → 初始化遥测 → 组装 AppState → serve
│   ├── bin/blogctl.rs             # bootstrap-token show / eol check / openapi dump
│   ├── lib.rs                     # 供集成测试复用
│   ├── config/                    # 环境变量 + 可选 TOML，全部默认值 + 校验 + 脱敏打印
│   ├── error/                     # AppError、ProblemDetails(RFC 9457)、IntoResponse
│   ├── telemetry/                 # tracing JSON、request-id、Prometheus 指标注册
│   ├── auth/                      # argon2、JWT 签发/校验、refresh 轮换、密码策略
│   ├── perm/                      # Permission 枚举、GROUP_BASELINE、resolve/can、子集校验
│   ├── eol/                       # EolSource trait、HttpEolSource、缓存、判定与日志
│   ├── domain/                    # 领域结构体与值对象（无 SQL、无 axum 依赖）
│   ├── repo/                      # trait 定义（仓储抽象）
│   │   └── pg/                    # sqlx 实现（所有 SQL 只在这一层）
│   ├── service/                   # 用例编排：事务边界、审计写入、越权校验
│   └── api/
│       ├── router.rs              # 路由装配（utoipa-axum 单一来源）
│       ├── handlers/              # 各资源 handler
│       ├── dto/                   # 请求/响应 + validator 规则 + ToSchema
│       └── middleware/            # 认证、请求ID、大小限制、超时、安全头、限流、setup 门禁
└── tests/
    ├── common/                    # testcontainers 夹具（PG + Valkey）
    ├── auth_flow.rs
    ├── bootstrap.rs               # 场景 D
    ├── eol_matrix.rs              # 场景 E（注入 stub）
    ├── permissions_matrix.rs      # 场景 C（真实 HTTP 断言 + 直连 DB 断言）
    ├── security_sqli.rs           # 场景 A（不可 skip / 不可 ignore）
    └── security_xss.rs            # 场景 B（不可 skip / 不可 ignore）
```

---

## 9. 开工前必须确认的 10 个问题（附我的推荐与理由）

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

本机**没有 Docker、没有 PostgreSQL、没有 Valkey**，因此：

- `cargo fmt --check` / `cargo clippy -D warnings` / 全部单元测试（权限真值表、EOL 判定、JSON 转义）**本机会跑通**；
- `tests/` 下的 testcontainers 集成测试（§8 的 A–E 全部场景）**代码完整交付，但需要 Docker 才能执行**，
  我不会声称它们"已通过"，只会在有 Docker 的环境里给你一条 `just test-integration` 命令。

---

## 10. v2 修订（基于需求方第 2 轮答复）

> 本节是**最新决策**，与第 2–7 节冲突时以本节为准。
> 标注 🔴 的是**与规格书原文冲突、需要需求方书面改口径**的点；标注 🟡 的是**需要补答**的点。

### 10.1 已确认的决策

| # | 决策 | 对设计的影响 |
|---|---|---|
| 1 | 注册默认 `reader`，可配置为 `member` | `site_settings['registration.default_group']` 枚举收窄为 `reader\|member`，写入时校验，其它值 400 |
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
  - 免审批：`comment:create` 通过即 `visible`。
  - 开启审批：新评论 `pending`。**作者本人能看到自己的 pending 评论**（带 `pending` 标记，前端提示"待审核"）；
    其他人的评论列表不返回 `pending`。
  - 审批权限：该文章的**作者本人**，或 `comment:delete:any`（admin+）。
  - `pending` 的父评论下的回复一律 `pending`；父评论未通过时，整条子树对外不可见（避免"通过回复暴露未通过父评论"）。
- 新增端点：

| 方法 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| GET | `/comments/pending` | `comment:delete:any` | 全站待审列表（admin+） |
| GET | `/articles/{id}/comments/pending` | 文章作者或 `comment:delete:any` | 单篇待审列表（给作者用） |
| POST | `/comments/{id}/approve` | 文章作者或 `comment:delete:any` | `pending → visible`，幂等 |
| POST | `/comments/{id}/reject` | 文章作者或 `comment:delete:any` | `pending → hidden`，幂等 |

> 🟡 确认一下：**作者能否看到自己文章下所有待审评论并审批**（我的实现是「能」，这正是你要的语义）。

### 10.5 定时发布与草稿（原 §3、§5 的修订）

- `article_status` 变为：`draft | scheduled | published | archived`。
- 新增列 `articles.publish_at timestamptz NULL`（定时发布时间），约束：
  - `status='scheduled'` ⇒ `publish_at IS NOT NULL AND publish_at > now()`；
  - `status='published'` ⇒ `published_at IS NOT NULL`；
  - `status='draft'` ⇒ `publish_at IS NULL AND published_at IS NULL`；
  - `archived` 保留 `published_at`。
- 状态机：`draft → scheduled`（带 `publish_at`）、`scheduled → draft`（取消）、`scheduled → published`（到点或手动立即发布）、`published ⇄ archived`。
- 调度器：tokio 后台任务，每 **30 秒**扫描一次；
  **HA 安全**：执行前抢 Valkey 锁 `lock:scheduler:publish`（`SET NX PX 25000`），抢到的实例才执行；
  SQL 幂等：`UPDATE articles SET status='published', published_at=publish_at WHERE status='scheduled' AND publish_at <= now() AND deleted_at IS NULL RETURNING ...`。
- **错过补发**：服务停机期间到点的文章，重启后第一次扫描即补发（因为条件是 `publish_at <= now()`，不依赖调度器连续运行）。
- 可见性（你的要求）：
  - `draft` / `scheduled`：只有具备本人读权限的作者、具有 `post.other.update` 的用户或管理员能读到；
  - 对其他所有人返回 **404**（不是 403）——不泄露"存在一篇草稿"这个事实。
- 新增/调整端点：

| 方法 | 路径 | 变更 |
|---|---|---|
| POST | `/articles/{id}/schedule` | 新增，body `{publish_at}`，`article:update:own`（作者）/`:any`；也可用 `PATCH /articles/{slug}` 设 `status=scheduled` + `publish_at` |
| POST | `/articles/{id}/publish` | 语义扩展：`draft`/`scheduled` → 立即 `published`（幂等） |
| POST | `/articles/{id}/archive` | 不变 |
| GET | `/articles?status=draft` | 按上述可见性规则过滤，普通读者看不到他人草稿 |

> 🟡 确认：调度精度 **30 秒**是否够用？（想要秒级就需要 5s 扫描，HA 下会增加 Valkey 锁竞争。）

### 10.6 🔴 冲突 3：图片上传、防盗链、本地存储 vs HA

#### 10.6.1 与规格书的冲突

规格书 §3 没有媒体表、§10 的目录结构没有 storage 模块，§7.2 反过来要求严防存储型 XSS。
你新增的上传需求会让 API 面和安全面都扩大。我按 §10.6.2 的方案做，请确认。

#### 10.6.2 存储后端（含 HA 冲突）

- 抽象：`trait ObjectStore`，两个实现 `LocalStore` 与 `S3Store`。
- 🔴 **本地存储与 §7「多实例 HA」不可兼容**：本地文件只存在于一个节点，LB 轮询时另一个节点返回 404。
  落地约束：启动期校验 —— 若 `storage.backend = local` **且** `ha.multi_instance = true` → **拒绝启动，退出码 2**（配置错误）。
  多实例必须用对象存储（S3 兼容：MinIO / 阿里云 OSS / 腾讯 COS / AWS S3），或把本地目录挂成共享卷并自行承担一致性风险。
- 我倾向 `object_store` 0.14.2（Apache Arrow 项目，S3/OSS/COS/GCS/Azure 统一接口，编译比 `aws-sdk-s3` 1.152.0 轻得多）；
  若你要求 AWS 官方 SDK 就换 `aws-sdk-s3`（代价：编译时间与二进制体积显著增加）。
  > 🟡 请告诉我实际用哪家对象存储（MinIO / 阿里云 OSS / 腾讯 COS / AWS S3 / 其它），我按它的 endpoint 与签名方式写配置模板。

#### 10.6.3 安全处理链（防存储型 XSS，§7.2 的硬要求）

1. 请求体：仅 `/media` 上传路由放宽到 `2 MiB + 8 KiB`（multipart 边界开销），**文件字节数 ≤ 2 MiB**，超出 413。
2. 白名单 MIME：`image/jpeg`、`image/png`、`image/webp`、`image/gif`、`image/avif`。
   **明确拒绝 `image/svg+xml`**（SVG 可内嵌 `<script>`，是典型的存储型 XSS 载体）。
3. **magic bytes 校验**（`infer` 0.22.0）与声明的 Content-Type / 扩展名必须一致，不一致 415。
4. **全量解码再重编码**（`image` 0.25.10）：顺带剥离 EXIF/GPS/ICC 中的元数据，重新生成像素数据。
   - 解压炸弹防护：先查 `image::ImageReader::into_dimensions()`，限制 `宽 × 高 ≤ 5000 万像素` 且边长 ≤ 10000，超限 413。
5. 落盘路径不使用用户输入：`media/{ulid_or_uuid}/{sha256}.{ext}`，文件名由服务端生成（消除路径穿越）。
6. 响应头（本地存储直出时）：`Content-Type` 来自服务端重编码结果、`X-Content-Type-Options: nosniff`、
   `Content-Disposition: inline`、`Content-Security-Policy: default-src 'none'; sandbox`、`Cache-Control: public, max-age=31536000, immutable`。
7. 新增表 `media`：

| 列 | 类型 | 说明 |
|---|---|---|
| `id` | uuid PK | |
| `owner_id` | uuid FK users | 上传者 |
| `storage_backend` | text | `local` / `s3` |
| `object_key` | text | 服务端生成的存储键，`UNIQUE` |
| `sha256` | bytea | 内容哈希，用于秒传去重与完整性校验 |
| `mime` | text | 重编码后的真实类型 |
| `size_bytes` | integer | `CHECK (size_bytes > 0 AND size_bytes <= 2097152)` |
| `width` / `height` | integer | |
| `created_at` / `deleted_at` | timestamptz | 软删除 |

#### 10.6.4 防盗链（你明确要求）

Referer 白名单单独用会有严重误伤：**RSS 阅读器、邮件客户端、原生 App、搜索引擎抓取、以及被隐私设置剥离 Referer 的浏览器，全都拿不到图**。我的方案是「软防盗链 + 签名 URL 兜底」：

| 场景 | 处理 |
|---|---|
| 浏览器站内引用（有 Referer/Origin，同域） | 放行 |
| Referer 为**黑名单**外站（配置的盗链域名） | 403 + 返回提示图 |
| Referer 缺失 | **放行**（否则 RSS/邮件/App 全废），并计入指标 `media_referer_missing_total` |
| 需要稳定外链（RSS / 邮件 / 第三方引用） | 用 **HMAC 签名 URL**：`?e=<unix_exp>&s=<hmac_sha256(path|exp, media_signing_key)>`，校验通过则忽略 Referer |
| 对象存储后端 | 优先在**存储侧/ CDN 侧**开启防盗链（如 OSS 的 Referer 白名单），应用只负责签发签名 URL |

- 签名 URL 有效期默认 24h（可配 `media.signed_url_ttl`），签名密钥从密钥文件读取。
- 「允许 Referer 缺失」是一个**刻意的取舍**，我会在 README 写明：防盗链是防资源盗用，不是访问控制；
  真要收敛就把 `media.allow_missing_referer` 设为 `false`，代价是 RSS/邮件图全挂。

新增端点：

| 方法 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| POST | `/media` | `article:create` 或 `page:create`（即有内容写权限者） | multipart 上传，返回 `{id, url, width, height, size_bytes}` |
| GET | `/media/{id}` | 无（公开） | 302 重定向到对象存储/CDN，或直出本地文件，带防盗链与签名校验 |
| DELETE | `/media/{id}` | 本人上传的 `article:create`，或 `article:moderate`（admin+） | 软删除 |

### 10.7 LB/HA 适配（确认项 7 的落地清单）

单实例默认，但下列状态**全部不放在进程内存**，因此可以直接横扩：

| 状态 | 位置 | HA 机制 |
|---|---|---|
| 会话 / refresh token / 复用检测 | Valkey | 无粘性会话要求 |
| 限流计数与锁定 | Valkey | 跨实例共享 |
| bootstrap token 轮转与 `/setup` 锁 | Valkey + 本机文件 | 文件是每实例各自的，`SET NX` 保证只有一个实例能完成初始化 |
| 定时发布调度器 | Valkey `SET NX PX 25000` | 同时只有一个实例执行，抢锁失败静默跳过 |
| EOL 缓存的权威副本 | Valkey | 本地文件缓存是每实例的，仅作 Valkey 不可用时的降级（且 safe-mode 下默认不降级） |
| 站点设置缓存 | 无（每次读 DB，带 Valkey 短缓存） | 修改后失效广播通过 Valkey pub/sub 可选（v1 用 5s TTL，够用） |
| 上传的媒体 | 对象存储 | 本地存储被 §10.6.2 的启动校验挡在多实例之外 |

另外三项 LB 必备：

1. **优雅停机**：`SIGTERM` → 停止接受新连接 → drain 在途请求（最长 `shutdown_timeout`，默认 30s）→ 释放 Valkey 连接 → 退出。
2. **探针分离**：`/healthz` 只反映进程存活（不查依赖，避免依赖抖动导致全集群重启）；`/readyz` 查 PG + Valkey，失败时从 LB 摘除。
3. **🔴 信任边界**：`X-Forwarded-For` / `Forwarded` 只在 `http.trusted_proxies`（CIDR 列表）内的直连对端发来时采信，否则用 socket 对端 IP。
   不做这一步，任何人都能伪造 XFF 绕过 IP 限流与审计里的 `ip` 字段。这也是 §7 的要求之一。

### 10.8 🟡 时区：需要你选一种语义

存储一律 UTC 不变。区别只在**输出**：

| 方案 | 行为 | 代价 |
|---|---|---|
| **A（我推荐）** | 新增 `users.timezone`（IANA，默认取 `site.default_timezone`）；API 输出的时间戳用 **RFC3339 带偏移量**在该用户时区渲染（如 `2026-10-11T15:42:00+08:00`）；输入接受任意偏移并归一化为 UTC；匿名请求可用 `?tz=Asia/Shanghai`，值必须在 `chrono-tz` 白名单内，非法值 400 | 同一资源的响应随用户变化，**ETag/HTTP 缓存要按 `Vary: Cookie` 处理** |
| B | 恒返回 UTC `Z`，另外在响应里附 `timezone` 字段，前端自己换算 | 后端工作量最小，但你说「做时区」的意图可能没被满足 |
| C | 方案 A + 响应同时给 `published_at`（UTC）与 `published_at_local`（带偏移） | 冗余但兼容性最好，响应体更大 |

> 我倾向 **A**：前端不做 i18n，那时间格式化放在后端更符合你的分工。
> 但 A 会让「匿名 + 多用户 + CDN 缓存」需要 `Vary`，请确认你能接受。

### 10.9 EOL 30 天告警（确认项 9 的落地）

与规格书 §6.2 **不冲突**：safe-mode 下 EOL 仍然拒绝启动（即你说的"EOL 后需要移除 safe-mode 才能启动"）。新增内容：

1. **30 天窗口告警**：`0 < (eol_date - today) <= 30` 时产生告警（结构化 `WARN`）。
2. 告警渠道（三层，第一层必做，后两层可选）：
   - 结构化日志：`eol.verdict=EOL_APPROACHING`、`eol.days_remaining`；
   - Prometheus gauge：`blog_dependency_eol_days_remaining{product,cycle,server_version}`，配合 `deploy/alerts.yml` 里的示例告警规则；
   - 🟡 **可选 webhook**：`eol.alert_webhook`（generic JSON POST，内容含 product / server_version / cycle / eol / days_remaining / 判定）。
     **你要"发送告警"到哪个渠道（Slack / 钉钉 / 企业微信 / 邮件 / 只靠 Prometheus Alertmanager）？** 我只做你指定的那个。
3. 检查频率：启动时必检 + 后台每 **1 小时**复查一次（HA 锁 `lock:eol:check`）；结果缓存在 Valkey `eol:cache:<product>`（TTL 1h），缓存键丢失时立即回源，复查结果进指标与日志。
4. 行为矩阵（保留 §6.2，唯一新增是 30 天窗口的告警行）：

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

| Cookie | 属性 | 有效期 |
|---|---|---|
| `access_token` | `HttpOnly; Secure; SameSite=Strict; Path=/` | ≤ 15 分钟 |
| `refresh_token` | `HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth` | 7–30 天，一次性轮换 |
| `csrf_token` | **非 HttpOnly**（前端 JS 必须能读）`; Secure; SameSite=Strict; Path=/` | 与会话同长，**自动轮换** |

- 请求必须带 `X-CSRF-Token: <csrf_token cookie 的值>`，服务端做双提交比对，且 `csrf_token` 是
  `HMAC(session_id || issued_at, csrf_key)` 的形式，**绑定到会话**而不是随机裸值。
- **自动轮转**：登录、refresh、改密、权限变更后立即轮换；平时每 **10 分钟**轮换一次。
  为避免并发请求被误杀，**旧 CSRF token 有 60 秒宽限期**（同时接受新旧两个值）。

#### 10.10.2 「非 dev 模式防 Postman 等工具调试」——能力边界（必须知情）

这三层可以做到「随手用 Postman 打不通」，但**不是安全边界**：

| 检查 | 浏览器 | Postman/curl 默认 |
|---|---|---|
| `Origin` / `Referer` 必须匹配 `BLOG_PUBLIC_BASE_URL`（非 dev 模式） | ✅ 自动 | ❌ 不带 → **403** |
| 必须带 `Sec-Fetch-Site: same-origin` | ✅ 自动 | ❌ 不带 → **403** |
| `X-CSRF-Token` 双提交比对 | ✅ 前端读 cookie 回填 | ❌ 需要手工 |

诚实结论：**Postman 可以手工补上这三个头**（CSRF cookie 本身是 JS 可读的，工具同样能读 Cookie jar），
所以这是"提高门槛 + 增加可观测性"，不是"阻止有心人"。真正阻止工具访问需要 mTLS 或客户端证书，属于过度设计。
我会在 SECURITY.md 里把这句话原样写下，不夸大战果。

非 dev 模式下缺失或无效的来源及 Fetch Metadata 会导致写请求返回 403。非浏览器客户端也需提供这两个头。

#### 10.10.3 dev 模式

- 判定：`APP_ENV=dev` 或 `--dev`。dev 下关闭 Origin / Sec-Fetch 检查、放宽 Secure 属性（便于 `http://localhost`），
  但 **CSRF 双提交仍然保留**。
- 🔴 生产保护：当 `APP_ENV=prod` 且检测到 dev 模式开关为真时，**拒绝启动，退出码 2**；
  若你在受控内网要临时放开，需要显式设置 `auth.allow_dev_mode_in_prod=true`，此时启动日志打 `WARN` 且 `/metrics` 暴露 `blog_dev_mode_enabled 1`。

#### 10.10.4 与 OpenAPI 的关系

`securityScheme` 从 bearer 改为 `apiKey`(cookie `access_token`) + 全局 `X-CSRF-Token` 头参数。
§11 验收第 3 条「可用 openapi.json 生成客户端」仍成立（生成的客户端需要允许用户注入 CSRF 头与 Cookie），
但**不能用 Swagger UI 在浏览器里直接试**（`SameSite=Strict` + CSRF 头在 Swagger UI 的跨源 iframe 下不工作）。
`utoipa-swagger-ui` 因此只在 `--features swagger-ui` 且 dev 模式构建，**不进生产镜像**。

### 10.11 修订后的阶段计划

| 阶段 | 内容 | 本机可验证 |
|---|---|---|
| ① | 骨架 + 配置 + 迁移 + `/healthz` `/readyz` + 遥测 | ✅ cargo check/fmt/clippy + 单元测试 |
| ② | 认证与初始化引导（Cookie + CSRF + yescrypt + bootstrap） | ✅ 单元测试（哈希/CSRF/令牌轮换） |
| ③ | 权限引擎（41 权限点 + 真值表性质测试 + 8 条不变量） | ✅ 单元测试全绿 |
| ④ | 业务资源 CRUD + 定时发布调度器 + 草稿可见性 | ⚠️ 需 Docker 跑集成测试 |
| ⑤ | 互动：评论（含审批）+ 点赞 + 收藏 | ⚠️ 需 Docker |
| ⑥ | 媒体上传（对象存储/本地 + 重编码 + 防盗链/签名 URL） | ⚠️ 需 Docker + MinIO |
| ⑦ | 安全加固（安全头、限流、日志脱敏）+ smoke test A–E | ⚠️ 需 Docker |
| ⑧ | 部署与 CI（Dockerfile / compose / GitHub Actions / deny / audit）+ **API docs（openapi.json + docs/API.md）** | ✅ 文件交付 |

> API 文档仍在阶段⑧产出（`openapi.json` 由 utoipa 从真实路由生成 + `docs/API.md` 人类可读版），
> 但每个阶段的端点都会先出现在设计文档里，避免文档滞后于实现。

### 10.12 本轮仍需你回答的问题（5 个）

1. **§10.2**：密码哈希最终口径 —— (a) 全面 yescrypt / (b) 保留 Argon2id / (c) 双实现可配置？
2. **§10.6.2**：对象存储用哪家（MinIO / 阿里云 OSS / 腾讯 COS / AWS S3 / 其它）？还是只做本地存储（那就锁死单实例）？
3. **§10.8**：时区输出方案 A / B / C？
4. **§10.9**：EOL 告警发到哪个渠道（Prometheus Alertmanager / Slack / 钉钉 / 企业微信 / 邮件）？
5. **§10.5**：定时发布精度 30 秒可以接受吗？

---

## 11. v3 修订（第 3 轮答复：2FA 与邮件）

> 本节覆盖第 10 节中与之冲突的内容。**第 10 节 unanswered 的 5 个问题已全部作答**。

### 11.1 本轮确认结果

| # | 决策 | 落点 |
|---|---|---|
| 1 | 密码哈希**默认 yescrypt，保留 argon2id** | 方案 (c)：`auth.password.algo = yescrypt \| argon2id`，默认 `yescrypt`；哈希串前缀分派，登录时自动 rehash 升级 |
| 2 | 对象存储**可自行配置**，先实现 **local + S3** | `StorageBackend::{Local, S3}`（已落在 `config::StorageBackend`）；S3 走通用 endpoint + path-style 开关，MinIO/OSS/COS 都能配 |
| 3 | 时区**两者都给** | 方案 C：响应同时给 UTC 与本地渲染值；`users.timezone` + `site.default_timezone`；见 §11.4 |
| 4 | EOL 告警**进管理员页面 + Prometheus**；临近 EOL = Warning，EOL 后 = Critical | 新增 `alerts` 表 + `GET/PATCH /admin/alerts` + Prometheus；见 §11.3（含一个**必须先解决的矛盾**） |
| 5 | 定时发布精度 30 秒 | 采用，§10.5 不变 |
| 6 | **admin 及以上默认强制 2FA**，支持 TOTP 与邮箱 | 见 §11.2.1 |
| 7 | 注册可强制邮箱验证；**邮箱未启用时验证自动关闭** | 见 §11.2.2 |

### 11.2 新增能力设计

#### 11.2.1 双因素认证（TOTP + 邮箱 OTP）

**策略：组驱动 + 可配置。** `auth.two_factor.policy`：

| 值 | 语义 |
|---|---|
| `off` | 任何人都不强制 |
| `admins` | **默认**。`group_key ∈ {admin, superadmin, root}` 一律强制；其余用户可用但不强制 |
| `all` | 所有用户强制 |

- 强制名单由**组基线**决定，不是每用户开关 —— 这样"把某人提为 admin"就自动带上 2FA 要求，不存在提权绕过。

**登录流程（两阶段）：**

1. `POST /auth/login` → 密码校验通过后，若该用户需要 2FA 且已登记因子：
   返回 `200 { "status": "2fa_required", "challenge_id": "...", "methods": ["totp","email"] }`，
   并种一个**短期（5 分钟）HttpOnly 的 `2fa_challenge` Cookie**；此时**不发放** `access_token` / `refresh_token`。
2. `POST /auth/2fa/challenge` body `{ code, method }` → 校验通过后才签发正常会话。

- 未登记任何因子但被策略强制：登录后只允许访问
  `POST /auth/2fa/totp`、`PUT /auth/2fa/totp`、`POST /auth/logout`，其余一律 `403` +
  Problem `type=.../two-factor-enrollment-required`。前端据此强制跳转绑定页。
- **TOTP**：`totp-rs` 6.0.0。`SHA1` / 6 位 / 30 秒步长 / 允许 ±1 步漂移（`skew=1`）；
  secret 必须**加密存储**：AES-256-GCM（`aes-gcm` 0.11.1），密钥来自 `BLOG_SECRET_KEY_FILE`（32 字节，`0600`）。
  登记时返回 `otpauth://` URI 与一次性展示的 secret，**之后任何接口都不再返回**。
- **邮箱 OTP**：6 位数字，`Valkey` 存储**哈希**（不是明文），TTL 5 分钟，最多 5 次尝试，
  同一账号 60 秒内只能重发一次。**仅在邮件功能已启用时可用**。
- **恢复码**：登记 2FA 时一次性下发 10 个恢复码（每个 128 bit，Base32），只存 Argon2id/yescrypt 哈希，
  用掉即失效；用于设备丢失。
- **信任设备（可选，需你确认）**：`auth.two_factor.trusted_device_days`（默认 30，设 0 关闭）。
  以 `HttpOnly` Cookie 保存随机令牌，Valkey 中存哈希，绑定 UA 指纹 + IP /24（v6 /48）。
- 所有 2FA 相关变更（登记、启用、关闭、恢复码使用）**必须写 `audit_logs`**。
- `root` 的 2FA 丢失恢复：新增 `blogctl root reset-2fa`（与密码重置同一条 break-glass 路径）。

新增表与端点：

| 表 / 端点 | 说明 |
|---|---|
| `user_two_factor`（user_id PK、totp_secret_enc、totp_confirmed_at、email_enabled、created_at、updated_at） | TOTP 密钥**加密**存储 |
| `user_recovery_codes`（user_id、code_hash、used_at、PK(user_id, code_hash)） | 恢复码，哈希存储 |
| `POST /auth/2fa/totp` | 未强制/已登录用户获取 secret + otpauth URI（一次性） |
| `PUT /auth/2fa/totp` | 提交一次 TOTP 校验码，确认登记，返回恢复码（仅此一次） |
| `POST /auth/2fa/disable` | 需密码 + 当前 2FA 码；**被策略强制的用户不允许关闭**（返回 403） |
| `POST /auth/2fa/challenge` | 第二阶段校验 |
| `POST /auth/2fa/email/send` | 下发邮箱 OTP（限流） |
| `POST /auth/2fa/recovery-codes/regenerate` | 需 2FA + 密码 |

> 与"防 Postman"的关系：2FA 的 challenge 阶段同样受 §10.10.2 的 Origin / `Sec-Fetch-*` / CSRF 约束。

#### 11.2.2 邮箱验证

- 配置：`BLOG_EMAIL_ENABLED` 由「SMTP 配置是否完整」推导，**不是独立开关** ——
  这正好实现你说的「邮箱未启用时不开启邮箱验证」：
  `email_verification_effective = site_settings['registration.require_email_verification'] AND email_configured`。
- 邮件发送统一走 `lettre` 0.11.23 + 通用 SMTP（阿里云邮件推送 / 腾讯云 SES / Resend / AWS SES / Mailgun 都提供 SMTP 接口），
  配置项：host、port、username、password（[`Secret`]）、from、TLS 模式。
- 验证令牌：32 字节 CSPRNG，Base64url，**只把 SHA-256 哈希存 Valkey**，TTL 24 小时，一次性使用；
  端点 `POST /auth/verify-email`、`POST /auth/resend-verification`（限流 3 次/小时/账号）。
- 邮件正文**只含链接**，不含任何用户可控内容回显（避免 HTML 注入）；若将来加昵称问候，必须 HTML 转义。

### 11.3 🔴 必须先解决的矛盾：EOL 告警与 safe-mode 拒绝启动互相打架

你要的「EOL 后 Critical 告警 + 管理员页面提示」与规格书 §6.2 的「safe-mode 下 EOL 必须拒绝启动」
在**同一时刻**是冲突的：进程已经退出，管理员页面和 `/metrics` 都不存在，告警无处可见。

我的落地方案（请确认）：

1. **退出前落库**：EOL 判定完成后、`exit 3` 之前，先把告警写入 `alerts` 表（此时 PG/Valkey 已连上，是 §6.1 要求的顺序）。
   这样运维去掉 `--safe-mode` 重启后，**管理员页面立刻能看到这条 Critical 告警**。
2. **Prometheus 走 push**：进程退出后无法被 scrape，因此 EOL 拒绝启动这一条只能**推送**。
   新增可选配置 `BLOG_EOL_PUSHGATEWAY_URL`；未配置时该项降级为「只落库 + 只记日志」。
   运行期间的常规指标仍走 `/metrics` 被 scrape，两者不冲突。
3. **管理员页面告警**：新增 `alerts` 表 + 端点：

| 方法 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| GET | `/admin/alerts` | `setting:read`（superadmin+） | `?severity=warning\|critical&resolved=false` |
| POST | `/admin/alerts/{id}/ack` | `setting:update` | 标记已知悉（不删除，仍可审计） |

`alerts` 表：`id`(bigint identity) / `severity`(warning\|critical) / `kind`(eol\|dependency\|security) /
`subject`(如 `postgresql 15.4`) / `message` / `details`(jsonb) / `created_at` / `acknowledged_at` /
`acknowledged_by`。**只追加 + 只可 ack，不提供删除**。

严重级别映射：

| 情况 | severity |
|---|---|
| 距 EOL ≤ 30 天（`BLOG_EOL_ALERT_DAYS_BEFORE`） | `warning` |
| 已 EOL | `critical` |
| 超出 support 未 EOL | `warning` |
| 版本未知 / EOL API 不可达 | `warning`（safe-mode 下仍退出码 3，但级别是 warning） |

### 11.4 时区方案 C（两者都给）

- 新增 `users.timezone`（IANA 字符串，默认取 `site.default_timezone`，再默认 `UTC`）；
  写入时用 `chrono-tz` 0.10.4 校验合法性，非法值 422。
- 所有含时间的响应体同时给出两个字段：

| 字段 | 格式 | 例 |
|---|---|---|
| `published_at` | UTC，RFC3339 带 `Z` | `2026-10-11T07:42:00Z` |
| `published_at_local` | 在**有效时区**渲染，带偏移量 | `2026-10-11T15:42:00+08:00` |
| `timezone` | 本次渲染所用的 IANA 时区名 | `Asia/Shanghai` |

- 有效时区优先级：`X-Timezone` 请求头 → 已登录用户的 `users.timezone` → `site.default_timezone` → `UTC`。
  请求头值与用户名都必须在 `chrono-tz` 时区表内，否则 422（**不做静默回退**，避免"时间显示对了但时区错了"的隐蔽 bug）。
- 输入：接受任何带偏移量的 RFC3339，一律归一化为 UTC 存储；不带偏移量的输入**直接 422**
  （不接受"看起来像本地时间"的裸时间，那是数据事故的常见来源）。
- 缓存：带 `published_at_local` 的响应必须 `Vary: Cookie, X-Timezone`，并且在 CDN/网关层不要对已认证请求做共享缓存。

### 11.5 本轮新增依赖（已核对版本）

| crate | 版本 | 用途 |
|---|---|---|
| totp-rs | 6.0.0 | TOTP 生成与校验（`SHA1`/6 位/30 秒） |
| aes-gcm | 0.11.1 | TOTP secret 的 AES-256-GCM 加密存储 |
| zeroize | 1.9.1 | 密钥/明文 secret 用后清零 |
| qrcode | 0.14.1 | 可选：为 TOTP 生成 PNG 二维码（默认只返回 otpauth URI，二维码交前端） |
| lettre | 0.11.23 | 通用 SMTP 发信 |
| chrono-tz | 0.10.4 | IANA 时区校验与本地化渲染 |
| argon2 | 0.6.0 | 保留：可选的第二套密码哈希 + 恢复码哈希 |

### 11.6 本轮仍需你确认的 4 件事

1. **§11.3 的方案 1+2+3 是否同意**？（尤其是「EOL 拒绝启动时先落库再退出」和「需要 Pushgateway 才能推送」）
2. **信任设备**要不要做？默认 30 天免 2FA，绑定 UA + IP 段。不做的话管理员每次登录都要输 TOTP。
3. **未验证邮箱的用户能否登录**？我推荐「能登录，但不能评论/点赞/收藏/发文章」，且邮箱 2FA 不可用。
4. **邮件用通用 SMTP 是否可以**？（阿里云/腾讯云/Resend/SES 都提供 SMTP，一套代码通吃；
   若你要用某个厂商的私有 HTTP API，请指定厂商。）

---

## 12. 测试基础设施修订：Apple container 取代 testcontainers（本地）

### 12.1 为什么必须改

规格书 §2 要求「用 `testcontainers` 起真实 PostgreSQL 与 Valkey」。
但本机使用 **Apple `container` CLI 1.5.0**，它**不提供 Docker 兼容 socket**（实测 `/var/run/docker.sock` 不存在，
`container system start` 也没有 docker-compat 选项），因此依赖 Docker API 的 `testcontainers` 无法工作。

### 12.2 修订后的方案（两端都满足）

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
  CI 中拆成 `migrator` 与 `app` 两个角色，集成测试用 migrator 建表、用 app 角色跑被测代码。
- Apple container 的端口发布在 `127.0.0.1` 上即可访问，无需额外配置。

---

## 13. 语言策略（第 4 轮追加）

需求方明确：**所有运行时输出一律英文，不做 i18n**；API 文档第一版用英文。

| 类别 | 语言 | 说明 |
|---|---|---|
| API 响应文案（Problem Details 的 `title`/`detail`、`errors[].message`） | **英文** | `AppError::to_problem()` 是唯一定义处 |
| 日志（`tracing` 事件消息、错误 `Display`） | **英文** | 含启动配置、依赖失败、停机信号等 |
| CLI 输出（`--help`、`--version`、`eprintln!`、`blogctl`） | **英文** | |
| OpenAPI 文本（`info`、`summary`、`description`、schema 字段说明、tag） | **英文** | DTO 的 `///` 文档注释会直接进入 schema `description`，因此这部分必须英文 |
| 指标 HELP 文本（`metrics::describe_*`） | **英文** | |
| `docs/API.md` | **英文** | 第一版，见需求方要求 |
| 源码注释（`//`）、`DESIGN.md` | 中文 | 规格书 §0.5 的要求，需求方明确「代码注释可以不改」 |

**执行方式**：不引入任何 i18n 框架、不做语言协商——直接在代码里硬编码英文。
CI 里加了一条静态检查（见阶段 ⑦）：扫描 `src/` 下非注释代码中的 CJK 字符，命中即失败，
防止后续新增文案时语言策略被悄悄破坏。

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
- 请求体大小限制**未能实测**：当前唯一的 POST 路由 `/healthz` 会先返回 405，没有能真正接收 body 的端点，
  要等阶段 ② 有 POST 端点后再补测。
- `blog_dependency_up` 是**按需更新的 gauge**：只有 `/readyz` 被调用时才刷新。
  生产由负载均衡周期性探测，正常；但如果哪天没人探测，指标会停留在旧值。

**一个被顺带验证的设计决策：** 负向测试中 `blog-valkey` 的容器 IP 从 `192.168.64.2` 变成了 `192.168.64.10`，
而**后端毫发无损**——因为它连的是宿主机网关 `192.168.64.1` + 已发布端口。
这正好证实了当初「用宿主机网关而不是容器 IP」的选择是对的。
