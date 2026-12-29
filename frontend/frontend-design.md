# 个人博客前端 —— 设计文档

> **文档状态**：v1.0（设计阶段，未开始编码）。
> **实现现状（2026-12）**：公共站已从构建期 SSG 改为**运行时 CSR 外壳**（`src/pages/[...language]/app.astro` + `src/scripts/public-app.ts`，构建产物中中英各一份外壳）。本文 §3、§4.1、§10.3 里「逐篇预渲染文章、客户端不解析 Markdown」属于设计初稿，现状以 [`gateway-design.md`](gateway-design.md) §3 与 [`README.md`](https://github.com/blog-rs/blog-rs/blob/dev/frontend/README.md) 的网关要点为准；管理后台仍为构建期独立 HTML 入口。
> **网关名称**：全文的「pingap」指实际运行的 `blog-gateway`（自研 Pingora，见 [`gateway-design.md`](gateway-design.md) 顶部），接口路径以 `API.md` 为准（`/auth/sessions` 等），下文的初稿路径仅作历史记录。
> **对应后端**：[`../backend/DESIGN.md`](../backend/DESIGN.md)（v3）与 [`API.md`](https://github.com/blog-rs/blog-rs/blob/dev/frontend/API.md)（v0.1）。
> **配套文件**：[`frontend-ai-prompt.md`](frontend-ai-prompt.md)、[`gateway-design.md`](gateway-design.md)、[`gateway-ai-prompt.md`](gateway-ai-prompt.md)。
> **语言约定**：本设计文档用中文；**代码注释用中文，代码标识符用英文**；**所有面向用户的界面文案由前端 i18n 决定**（zh-CN 与 en 两套，默认 zh-CN）；**后端 API 的一切输出是英文**，前端不得直接把后端的 `detail` 当界面文案用（见 §5）。

---

## 1. 目标与范围

### 1.1 目标

交付一个个人博客的**前端**，满足三条硬约束：

1. **编译产物是纯静态站点**，可以用任何静态托管方式运行（不依赖 Node 运行时、不依赖 SSR 服务器）。
2. **由 pingora 系托管，不用 nginx**（选型见 [`gateway-design.md`](gateway-design.md)）。
3. **打包的镜像保留完整 SBOM**（见 [`gateway-design.md`](gateway-design.md) §6）。

### 1.2 范围

| 部分 | 形态 | 说明 |
|---|---|---|
| **公共站点** | 静态外壳 + 客户端渲染（CSR） | 首页、文章列表、文章详情、分类、独立页面、归档、搜索、RSS、sitemap、404（正文由浏览器端按 `location.pathname` 取数渲染） |
| **管理后台** | 静态托管 + 客户端渲染（CSR） | 登录/2FA、文章与草稿、定时发布、评论审批、媒体库、分类、页面、用户、角色、站点设置、审计日志 |
| **不做** | — | 后端逻辑、Markdown 存储、图片处理（都在后端）；不做 SSR 运行时；不做多租户 |

### 1.3 明确不做的事（避免过度设计）

- 不做搜索服务（用后端 `?q=` 的模糊匹配足够；个人博客文章量级不需要 Meilisearch）。
- 不做评论的实时推送 / WebSocket（轮询或手动刷新足够）。
- 不做多主题皮肤系统（亮/暗两套即可）。
- 不引入任何第三方 CDN、统计脚本、在线字体（理由：CSP 需要收紧，见 §10）。

---

## 2. 技术选型

版本均为**本次实际查询得到的当前最新稳定版**（npm 镜像 `registry.npmmirror.com`），实施时需再核对一次。

| 项 | 选型 | 版本 | 理由 |
|---|---|---|---|
| 站点框架 | **Astro** | 7.3.8 | 内容优先、默认零客户端 JS、`output: 'static'` 直接产出纯静态目录；岛屿架构让「公共页几乎无 JS + 后台是完整 SPA」在同一工程内共存 |
| 语言 | TypeScript | 7.0.2 | 后端有 `openapi.json`，可用它生成请求/响应类型 |
| 构建 | Vite | 8.3.4 | Astro 内置，不单独配置 |
| 样式 | Tailwind CSS | 4.3.3 | 原子化、产物体积可控；v4 是 CSS-first 配置 |
| 岛屿/后台 UI | **Vue 3** | 3.5.43 | 表单与表格生态成熟；`@astrojs/vue` 官方集成；产物体积小于 React。**允许替换**（见 §17 Q2） |
| 内容增强 | `@astrojs/mdx` | 8.0.3 | 静态内容页（关于我等）可用 MDX 写；**文章正文不落盘到前端仓库**，仍从 API 取 |
| sitemap | `@astrojs/sitemap` | 3.7.4 | 官方集成 |
| RSS | `@astrojs/rss` | 4.0.19 | 官方集成 |
| 包管理 | pnpm | 10.x | 本机已提供（`~/.dsh/.../pnpm/bin/pnpm.mjs`）；锁文件即 SBOM 的输入之一 |
| 单元/组件测试 | Vitest + `@testing-library/vue` | 最新稳定 | 与 Vite 同栈，零额外配置 |
| 端到端测试 | Playwright | 最新稳定 | 静态产物 + 同源 mock API；真实后端需另起环境 |
| 无障碍测试 | `@axe-core/playwright` | 最新稳定 | 在 E2E 里断言 |
| Lint/格式化 | ESLint 9（flat config）+ Prettier | 最新稳定 | 或改用 Biome，但**必须二选一并说明理由**，不得两套并存 |
| Markdown 渲染 | `remark` + `rehype`（构建期） | 最新稳定 | 见 §10.3：**渲染发生在构建期，客户端不引入 Markdown 解析器** |

> **版本纪律**：Astro 7 / Vite 8 / TypeScript 7 / Tailwind 4 都是跨大版本的，配置字段与 API 与旧版差异很大。
> 实施时**必须**以官方文档核对后使用，**不得凭记忆写配置**。若某个 API 拿不准，明确写"需要核实"并停下来。

---

## 3. 架构决策：静态站点如何拿到"随时更新"的内容

这是本项目**最关键的架构张力**：后端支持随时发布与**定时发布**，而前端要求是**静态产物**。静态产物无法在运行时从数据库取最新数据。

### 3.1 候选方案

| 方案 | 做法 | 优点 | 缺点 |
|---|---|---|---|
| A. 构建期抓取（纯 SSG） | `astro build` 时调 `GET /api/v1/articles` 枚举全部已发布文章并逐篇预渲染 | SEO/Core Web Vitals 最佳；运行时零 API 调用；天然可被 CDN 缓存 | 内容更新需要重新构建；定时发布的文章要等下一次构建 |
| B. 客户端抓取（SPA 化） | 只预渲染骨架，数据全部由浏览器调 API | 内容永远最新 | 首屏依赖 JS、SEO 弱、CWV 差；把后端的公开读接口暴露给浏览器直连 |
| C. 混合：A + 客户端二次拉取 | 页面静态预渲染，同时客户端再拉一次做增量更新 | 兼顾 | 复杂度上升；两次渲染可能闪烁 |

### 3.2 推荐方案：A + 发布触发重建

**采用 A**，并把"内容更新延迟"交给流水线解决：

1. 公共页面在构建期从后端 API 抓取并预渲染为**真正的静态 HTML**（SEO、CWV、可离线校验都最优）。
2. 内容更新通过**两种触发**重建：
   - **定时重建**：CI 每 5 分钟跑一次（覆盖"定时发布"到点后自动上线，后端调度器精度是 30 秒，构建周期决定实际上线延迟）。
   - **事件重建**：后端在文章 `publish` / `archive` / `delete` 时调用一个 CI webhook（阶段 ⑧ 的 CI 里配置）。
3. 构建期抓取失败（后端不可达）**必须让构建失败**，绝不能产出"空站点"——这是最容易出的生产事故。

**代价（必须让需求方知情）**：文章发布到公开可见之间有最长约 5 分钟延迟。若不能接受，走 §3.3 的备选。

### 3.3 备选：需要"秒级可见"时

在方案 A 基础上，给文章详情页加一个**渐进增强的客户端刷新**：页面加载后请求 `GET /api/v1/articles/{slug}`，若返回的 `updated_at` 比内联的更新，则替换正文。代价是需要客户端 Markdown 渲染与清洗（见 §10.3），并多引入约 15–25 KB JS。

> **需确认**：见 §17 Q1。

### 3.4 🔴 一个必须先解决的后端问题：匿名读取

[`API.md`](https://github.com/blog-rs/blog-rs/blob/dev/frontend/API.md) §2 把读取权限写成 `page:read` / `article:read`，而权限矩阵里的组基线**从 `reader` 开始**——也就是说**匿名（未登录）访问在现有设计里没有定义**。

公共博客站点**必须允许匿名读取已发布内容**，否则静态构建期抓取和搜索引擎都拿不到内容。请后端侧明确：

- 匿名 `GET /pages`、`GET /categories`、`GET /articles`、`GET /articles/{slug}`、`GET /articles/{id}/comments` **返回 200**；
- 匿名只能看到 `status = published`（且 `published_at <= now()`）的内容；
- 匿名**不能**访问 `/users/me`、`/media` 上传、任何写操作。

在其确定之前，本设计按"匿名可读已发布作品"前置假设推进。**这是前后端联调的阻塞项。**

> **已解决（2026-12-23 与后端代码核对）**：匿名 `GET /pages`、`/categories`、`/articles`、`/articles/{slug}`、
> `/articles/{id}/comments`、`/settings` 以及 RSS/Sitemap 返回 200，只返回 `status = published` 且 `published_at <= now()`
> 的内容（详情、评论、浏览计数与 Feed 也接受已到点但调度器尚未处理的 `scheduled` 文章）。匿名访问 `/users/me` 返回 401，
> 写操作与 `/media` 上传需要登录与 CSRF。

---

## 4. 页面与路由

### 4.1 公共站点（全部预渲染）

| 路径 | 页面 | 数据来源 |
|---|---|---|
| `/` | 首页：最新文章 + 站点信息 | `GET /api/v1/settings`（公开子集）、`GET /api/v1/articles?page_size=10` |
| `/articles` | 文章列表（游标分页） | `GET /api/v1/articles` |
| `/articles/{slug}` | 文章详情 | `GET /api/v1/articles/{slug}` |
| `/categories` | 分类总览 | `GET /api/v1/categories` |
| `/categories/{slug}` | 分类下文章 | `GET /api/v1/categories/{id}` + `GET /api/v1/articles?category_id=` |
| `/pages/{slug}` | 独立页面（关于我、友链等） | `GET /api/v1/pages/{slug}` |
| `/archive` | 按年月归档 | `GET /api/v1/articles?sort=published_at:desc` 后在前端聚合 |
| `/search` | 搜索结果 | `GET /api/v1/articles?q=`（**客户端**调用，不预渲染） |
| `/rss.xml` | RSS 2.0 | 构建期生成 |
| `/sitemap-index.xml` | sitemap | `@astrojs/sitemap` |
| `/robots.txt` | 爬虫规则 | 静态文件 |
| `/404` | 404 | 静态 |

> **注意**：后端**没有 tags 概念**（`tags` / `article_tags` 在设计阶段被明确排除）。前端**不得**自行引入标签页或标签过滤，否则会与后端能力不一致。

### 4.2 管理后台

**所有管理路由都在构建期预渲染为独立 HTML 入口**，客户端挂载同一个 SPA 岛。这样做的好处是**不需要网关配置 SPA fallback**（静态托管最怕的"深链接 404"问题被绕开），代价是每个入口有一个小 HTML 壳。

| 路径 | 功能 | 关键 API |
|---|---|---|
| `/admin/login` | 登录 + 2FA 两阶段 | `POST /auth/sessions`、`POST /auth/2fa/challenges`、`POST /auth/2fa/email-codes` |
| `/admin` | 仪表盘（最近文章、待审评论） | `GET /articles`、`GET /comments?status=pending` |
| `/admin/articles` | 文章列表（含草稿/定时） | `GET /articles?status=` |
| `/admin/articles/new`、`/admin/articles/{id}` | 编辑器（Markdown 源码 + 预览） | `POST/PATCH /articles/{key}`、`PUT /articles/{id}/status` |
| `/admin/comments` | 待审评论 + 审批 | `GET /comments?status=pending`、`PATCH /comments/{id}` |
| `/admin/media` | 媒体库（上传 ≤ 2 MiB、复制链接） | `GET/POST /media`、`DELETE /media/{id}` |
| `/admin/categories` | 分类管理 | `/categories`、`/categories/{key}` |
| `/admin/pages` | 独立页面管理 | `/pages`、`/pages/{slug}` |
| `/admin/users` | 用户管理、用户组、位掩码权限、封禁 | `/users`、`/users/{id}/group\|permissions\|admin\|ban` |
| `/admin/settings` | 站点设置（白名单键） | `GET/PATCH /settings` |
| `/admin/audit` | 审计日志 | `GET /audit-logs` |
| `/admin/profile` | 个人资料、改密、2FA 绑定/恢复码 | `/users/me`、`/users/me/password`、`/auth/2fa/*` |

没有角色页：后端已用按用户的位掩码权限取代角色模型。

**权限感知**：后台菜单与按钮必须按后端返回的权限集合渲染，但**前端隐藏 ≠ 授权**。每个写操作的 403 都必须被正确处理并给出可读提示（见 §5）。

> **已解决（2026-12-23 与后端代码核对）**：`GET /users/me` 返回 `group`、`is_admin` 与 `permissions`——
> 后者是十六进制位掩码矩阵对象（`{"post":{"own":"F","other":"1"},"comment":{"own":"F","other":"1"}}`），
> 不是 `string[]`。前端据此判断 `post` / `comment` × `own` / `other` 的 read(1) / create(2) / update(4) / delete(8) 位，
> 后台能力看 `is_admin`。原问题的背景见 §17 Q3。

---

## 5. 错误处理与 i18n 的边界（重要）

后端**所有输出是英文**（`title` / `detail` / `errors[].message`），且**不做 i18n**。界面文案由前端负责。因此：

### 5.1 规则

1. **不直接把 `detail` 展示给用户**。`detail` 是英文的，直接展示会让中文界面夹英文，且未来后端改文案会改变界面。
2. 前端维护 `problem.type`（URI）→ i18n key 的映射表：

   ```
   "https://blog-backend.local/problems/validation-failed" → errors.validationFailed
   "https://blog-backend.local/problems/forbidden"          → errors.forbidden
   "https://blog-backend.local/problems/not-found"          → errors.notFound
   "https://blog-backend.local/problems/rate-limited"       → errors.rateLimited
   "https://blog-backend.local/problems/two-factor-enrollment-required" → errors.twoFactorEnrollmentRequired
   "https://blog-backend.local/problems/email-verification-required"    → errors.emailVerificationRequired
   ...
   ```
3. **未知 `type` 回退**：按 HTTP `status` 取通用文案（`errors.status4xx` / `errors.status5xx`）。
4. **未知 `type` 必须上报**：开发模式下 `console.warn`，生产模式下计入本地计数器并在 `/admin` 显示（便于发现后端新增了 type 而前端没跟上）。
5. `errors[]` 按 `field` 映射到表单字段错误；无法映射的渲染在表单顶部。
6. `type` 里带 `/problems/` 前缀，映射表按**后缀**匹配，避免域名变化导致整表失效（后端 type URI 的域名是 `blog-backend.local` 占位）。

### 5.2 认证相关的特殊处理

| 情况 | 处理 |
|---|---|
| 401（会话过期） | 触发一次静默 refresh，成功则重放原请求；失败则跳 `/admin/login?next=<当前路径>` |
| 403 `two-factor-enrollment-required` | 强制跳 `/admin/profile#2fa`，除绑定与登出外的所有请求不发 |
| 403 `email-verification-required` | 顶部横幅 + 禁用受限按钮（评论/点赞/收藏/发文） |
| 409 | 提示"数据已被他人修改"，引导刷新 |
| 410 | 初始化已完成，显示引导页 |
| 503（站点未初始化） | 全局拦截，显示"站点尚未初始化"说明页 |

---

## 6. API 客户端设计

### 6.1 传输层

- **同源部署**：页面与 API 由同一个 pingap 提供（`/` 静态、`/api/*` 反代到后端），因此：请求用相对路径 `/api/v1/...`；Cookie 自动携带；`same-origin` 即可。
- 所有请求 `credentials: 'same-origin'`，`headers.Accept = 'application/json'`。
- **非幂等请求必须带 `X-CSRF-Token`**：值从 CSRF Cookie 读取（唯一非 HttpOnly 的认证相关 Cookie）。Cookie 名在 `Secure` 环境下是 `__Host-csrf_token`、dev 下是 `csrf_token`，前端两个名字都读、`__Host-` 优先（`src/lib/api/csrf-cookie.ts`）。
- 请求头 `X-Timezone`：取自 `Intl.DateTimeFormat().resolvedOptions().timeZone`，让后端渲染 `*_local` 字段。
- `POST` 写操作带 `Idempotency-Key`（`crypto.randomUUID()`），防网络重试导致重复创建。

### 6.2 会话刷新：必须做单飞（single-flight）

这是最容易踩的坑：access token 15 分钟过期，页面打开时有 5 个并发请求，401 会同时到达，如果各自去 refresh，**refresh token 是一次性轮换的**，多个并发 refresh 会互相作废，甚至触发后端的"令牌复用 = 泄露"逻辑**吊销全部会话**，用户被强制登出。

因此：

- 401 处理器必须是**单例**：第一个 401 发起 refresh，其余请求**排队等待**同一个 Promise；
- refresh 成功 → 所有排队请求重放一次；失败 → 全部拒绝并跳登录；
- **每个请求只重放一次**，避免死循环；
- 刷新接口 `PUT /api/v1/auth/sessions/current` 自身返回 401 时不再尝试 refresh。

这条必须有**自动化测试**（见 §13），不能靠 review。

### 6.3 类型安全

- 用后端的 `openapi.json` 生成 TypeScript 类型（`openapi-typescript` 或等价工具），生成物提交到仓库并在 CI 中校验与后端 `openapi.json` 一致（后端更新契约时前端会**编译失败**，而不是运行时才发现）。
- 手写一层薄封装（`apiFetch`），**不引入重型数据层**（不需要 React Query 级别的东西；管理后台用一个轻量的 `useAsync` composable 即可）。

### 6.4 游标分页

- 列表状态只保存 `cursor` 栈（用于"上一页"）与 `next_cursor`（用于"下一页"）；
- **不做页码跳转**（后端不支持 offset 分页，硬做会在深分页下崩）；
- `page_size` 上限 100，前端默认 20。

---

## 7. 时区与日期显示

后端方案 C 已经在响应里同时给出 `published_at`（UTC `Z`）与 `published_at_local`（带偏移）+ `timezone`。

**前端规则**：

1. 展示时**优先直接用 `*_local` 字符串**，不要再做一次时区换算——否则会**双重偏移**（这是最容易出的显示 bug）。
2. `*_local` 缺失时才回退到 `published_at` + `Intl.DateTimeFormat` 按用户本地时区渲染。
3. 需要相对时间（"3 小时前"）时，以 `published_at`（绝对 UTC 时刻）为基准计算，与用户时区无关。
4. 表单里的**日期时间输入**必须带偏移量提交（后端拒绝裸时间，返回 422）。前端用 `datetime-local` 时要在提交前补上本地偏移，或直接改用带时区的选择器。

---

## 8. i18n

- **界面语言**由前端 i18n 决定：`zh-CN`（默认）与 `en`。
- 路由策略：默认语言不带前缀（`/articles/x`），英文带前缀（`/en/articles/x`），`<html lang>` 与之一致。
- 语言包为**纯 JSON**，按命名空间拆分（`common` / `blog` / `admin` / `errors`）。
- **内容语言 ≠ 界面语言**：文章正文的语言由作者决定，前端不翻译正文；只在列表/详情页显示语言标记（若后端提供）。
- **禁止**：把界面文案硬编码在组件里；缺 key 时必须回退到默认语言并在开发模式下报警。

---

## 9. 样式、可访问性与性能预算

### 9.1 样式

- Tailwind CSS 4（CSS-first 配置）+ 一小组 CSS 变量承载主题（亮/暗）。
- 亮/暗：跟随 `prefers-color-scheme`，允许手动覆盖（存 `localStorage`），并在 `<head>` 内联一段**极小的**脚本来消除主题闪烁（FOUC）。

### 9.2 可访问性（硬性）

- 全部交互元素键盘可达，focus 可见；
- 语义化标签（`nav` / `main` / `article` / `aside`），标题层级不跳级；
- 文本对比度 ≥ 4.5:1（大字 ≥ 3:1）；
- 表单 `<label>` 关联、错误用 `aria-describedby` 关联；
- 图片 `alt` 必填（装饰图 `alt=""`）；
- E2E 里跑 `@axe-core/playwright`，**严重级别违规即失败**。

### 9.3 性能预算（CI 强制，超标即失败）

| 指标 | 预算 |
|---|---|
| 公共页首屏 JS（gzip） | ≤ 30 KB |
| 公共页首屏 CSS（gzip） | ≤ 20 KB |
| 管理后台入口 JS（gzip） | ≤ 250 KB（可代码分割） |
| LCP（移动端 4G 模拟） | ≤ 2.5 s |
| CLS | ≤ 0.1 |
| INP | ≤ 200 ms |

所有图片必须有显式 `width`/`height`（防 CLS）；列表页图片用 `loading="lazy"`，首屏主图用 `fetchpriority="high"`。

---

## 10. 安全设计

静态站点**不是**"没有安全问题"。以下是硬性要求。

### 10.1 CSP 由网关注入，不由前端负责

API 响应上的安全头只保护 API。**HTML 响应的 CSP 由自研网关 `blog-gateway` 注入**（`frontend/gateway/src/responses.rs` 里的常量，见 [`gateway-design.md`](gateway-design.md) §5）。后端站点设置里的 `csp.extra_directives` 目前**没有被任何组件读取**，不要指望它能放宽 CSP。前端要把自己的资源外链控制在 CSP 允许范围内：

- 不引用第三方脚本、第三方字体、第三方 CSS、第三方分析；
- 不写内联 `<script>`（主题初始化那一段用 nonce 或改为外部小文件 + `defer`）；
- 所有外链 `rel="noopener noreferrer"` 且 `target="_blank"`。

### 10.2 认证信息只走 HttpOnly Cookie

- **禁止**把 access/refresh token 放到 `localStorage` 或 `sessionStorage`；
- 前端只读 CSRF Cookie（`__Host-csrf_token`，dev 下 `csrf_token`；它本来就要能被 JS 读到）；
- 登出调用 `DELETE /api/v1/auth/sessions/current`，并清空前端缓存（权限、用户信息、列表数据）。

### 10.3 Markdown 渲染：只允许在构建期（除非启用 §3.3 备选）

后端只存 Markdown 原文，`<script>` 是合法文本。因此**渲染在哪做，决定 XSS 风险在哪**。

- **默认（推荐）**：Markdown 在**构建期**用 `remark` + `rehype-sanitize`（白名单）渲染为 HTML，产物是静态 HTML。客户端**不引入任何 Markdown 解析器**，也就不存在运行时 XSS 面。
- **若启用 §3.3 的客户端增量刷新**：客户端必须引入 Markdown 解析 + `DOMPurify` 白名单清洗，并**禁止** `v-html`/`dangerouslySetInnerHTML` 直接插入未清洗内容。这条要在代码里加注释说明原因。
- 无论哪种方式：**禁止** `javascript:` / `data:` / `vbscript:` 链接；外链自动加 `rel="noopener noreferrer nofollow"`。

### 10.4 其他

- 上传前在客户端做**预检**（类型白名单 + 2 MiB 上限），但**服务端校验才是权威**，前端预检只为体验；
  （落地注：`MediaView.vue` 的预检白名单目前包含 `image/avif`，而服务端只接受 png / jpeg / gif / webp，AVIF 会在服务端被 `415` 拒绝——预检应与 `backend/docs/API.md` §17 的类型列表保持一致）；
- 不在 URL 或日志里放敏感信息；
- 用户可控文本（昵称、简介）渲染为**文本**而非 HTML。

---

## 11. 部署架构

```mermaid
flowchart LR
  browser["浏览器"] -->|"https://blog.example.com"| gw["blog-gateway（Pingora 0.9.1）<br/>静态托管 + 反向代理"]
  gw -->|"GET /_astro/*、/*.html"| www["静态站点产物 /var/www/blog"]
  gw -->|"/api/v1/** 反代 + XFF"| api["blog-backend<br/>:8080"]
  api --> pg[("PostgreSQL 17")]
  api --> vk[("Valkey 8")]
```

**为什么必须同源**（不是可选项）：后端用 `SameSite=Strict` Cookie，并由后端校验 `Origin`/`Referer` 与 `Sec-Fetch-Site: same-origin`。跨域部署下 refresh Cookie 根本不会被发送，登录直接失效。网关把静态资源与 `/api` 放在同一个 origin 下，正好满足。

**必须同时改的后端配置**（否则生产启动会被后端自己的安全校验拒绝，退出码 2）：

```
BLOG_TRUSTED_PROXIES=<网关的容器/负载均衡地址 CIDR>
BLOG_ENV=prod
```

对应后端 [DESIGN.md](../backend/DESIGN.md) §10.7 的信任边界要求：不配置 `BLOG_TRUSTED_PROXIES` 而信任 `X-Forwarded-For`，任何人都能伪造客户端 IP 绕过限流与审计。

**其他集成约束**：

- 网关**不得**改写或剥离 `Origin`、`Referer`、`Sec-Fetch-*` 请求头（后端依赖它们）。
- 网关必须设置 `X-Forwarded-For` / `X-Forwarded-Proto` / `X-Real-IP`。
- **不要在网关重复实现 CSRF 防护**：后端已实现双提交校验，网关再加一层只会导致合法请求被拦。
- 缓存策略：`/_astro/*`（内容哈希文件名）`Cache-Control: public, max-age=31536000, immutable`；HTML 用短 TTL 或 `no-cache`。
- 压缩：由网关的 Pingora `ResponseCompression` 模块按请求的 `Accept-Encoding` 动态压缩（gzip）。

---

## 12. 目录结构

```
frontend/
├── astro.config.mjs
├── package.json
├── pnpm-lock.yaml                 # SBOM 输入之一
├── tsconfig.json
├── eslint.config.js
├── src/
│   ├── pages/                     # 路由 = 文件路径
│   │   ├── index.astro
│   │   ├── articles/[...slug].astro
│   │   ├── categories/[...slug].astro
│   │   ├── pages/[...slug].astro
│   │   ├── archive.astro
│   │   ├── search.astro
│   │   ├── rss.xml.ts
│   │   ├── 404.astro
│   │   └── admin/                 # 后台每个入口都预渲染 HTML 壳
│   ├── layouts/                   # BaseLayout / BlogLayout / AdminLayout
│   ├── components/                # 展示组件（服务端渲染，零 JS）
│   ├── islands/                   # 需要客户端交互的小岛（Vue）
│   │   ├── SearchBox.vue
│   │   ├── ThemeToggle.vue
│   │   └── admin/                 # 后台 SPA
│   ├── lib/
│   │   ├── api/                   # apiFetch、单飞刷新、CSRF、游标
│   │   ├── problem/               # problem.type → i18n key 映射
│   │   ├── markdown/              # 构建期 remark/rehype 管线（含白名单）
│   │   └── datetime/              # *_local 优先的日期格式化
│   ├── i18n/                      # zh-CN.json / en.json
│   ├── content/                   # 仅站点静态内容（关于我模板等），非文章
│   └── styles/
├── public/                        # robots.txt、favicon 等原样拷贝
├── tests/                         # Vitest 单测/组件测试
├── e2e/                           # Playwright
├── deploy/                        # 交给 gateway 目录（见 gateway-design.md）
└── docs/                          # 本设计文档与 AI 提示词
```

> `deploy/` 目录（Dockerfile、pingap 配置、SBOM 脚本）由 [`gateway-design.md`](gateway-design.md) 定义，
> 实现时可以放在本目录下，也可以独立成仓库；**设计要求不变**。

---

## 13. 测试策略

| 层 | 工具 | 覆盖 |
|---|---|---|
| 单元 | Vitest | `problem.type` → i18n 映射（含未知 type 回退）、CSRF 头注入、游标栈、日期格式化（`*_local` 优先、无 `*_local` 回退） |
| 组件 | Vitest + Testing Library | 登录表单（含 2FA 两阶段）、文章编辑器（草稿/定时/发布状态机）、评论审批列表 |
| E2E | Playwright | 匿名浏览路径、登录 + 2FA、发文 + 定时发布 + 审批评论、媒体上传、权限受限用户看到的行为 |
| 无障碍 | axe-core | 公共页与后台主要页面 |
| 契约 | 类型生成 + `tsc` | 后端 `openapi.json` 变化必须导致前端类型检查失败 |

**不可跳过的用例**（`skip` / `ignore` 一律视为不通过）：

1. **并发 401 只触发一次 refresh**：模拟 5 个并发请求同时 401，断言 `PUT /api/v1/auth/sessions/current` 只被调用 1 次，且 5 个请求都成功重放。
2. **CSRF 缺失必须失败**：不带 `X-CSRF-Token` 的写请求返回 401/403，且界面提示可读。
3. **422 字段错误映射到表单字段**。
4. **i18n 缺 key 回退**且开发模式有告警。
5. **`*_local` 优先渲染**：注入一个 `+08:00` 时间，断言界面显示的不是再偏移一次的结果。

E2E 默认跑在静态产物 + 同源 mock API 上（`scripts/mock-api-server.mjs`）；要对着真实后端跑，需要另起 PostgreSQL + Valkey + 后端 + 网关。

---

## 14. 阶段计划

| 阶段 | 内容 | 可验证产物 |
|---|---|---|
| ① | 工程骨架 + Astro/Tailwind/TS 配置 + i18n 骨架 + 布局与样式系统 | `pnpm build` 产出 `dist/`，公共页零 JS；Lighthouse 基线 |
| ② | API 客户端：`apiFetch`、单飞刷新、CSRF、游标分页、问题映射 | Vitest 覆盖 §13 的 1/2/3/4/5 全部用例 |
| ③ | 公共站点：首页、列表、详情、分类、独立页面、归档、搜索 | 构建期抓取真实后端产出静态 HTML；sitemap/RSS/OG 正确 |
| ④ | 管理后台：登录 + 2FA → 文章编辑/定时发布 → 评论审批 | E2E 全绿 |
| ⑤ | 管理后台剩余：媒体、分类、页面、用户/角色/权限、设置、审计 | E2E 全绿；权限感知菜单 |
| ⑥ | SEO/可访问性/性能收敛 | Lighthouse 与 axe 达标；体积预算达标 |
| ⑦ | 交付网关与镜像（见 gateway-design.md） | 镜像内含完整 SBOM；`curl` 校验安全头与缓存 |

---

## 15. 验收标准（Definition of Done）

1. `pnpm build` 产出的 `dist/` 是**纯静态目录**，用任意静态服务器都能跑，不需要 Node 运行时。
2. 公共页面**禁用 JS 后仍可阅读**（内容、导航、链接可用）。
3. 登录、2FA、发文、定时发布、评论审批、媒体上传在真实后端上端到端可用。
4. §13 的 5 条不可跳过用例全部通过。
5. 性能预算（§9.3）与 axe 严重级违规（§9.2）全部达标，且在 CI 中强制。
6. 所有界面文案来自 i18n，中英切换无遗漏；后端 `detail` 不出现在界面上。
7. 网关镜像通过 [`gateway-design.md`](gateway-design.md) §9 的全部检查（含 SBOM 在镜像内可读）。
8. README 里的每一步都能在干净机器上复现。

---

## 16. 风险登记

| 风险 | 影响 | 缓解 |
|---|---|---|
| ~~匿名读取在后端未定义~~ | 静态构建抓不到数据，整站不可用 | 已解决：后端允许匿名读取已发布内容（§3.4） |
| 静态构建需重新触发才能上线新文章 | 最长约 5 分钟延迟 | 定时重建 + 发布 webhook；必要时走 §3.3 备选 |
| Astro 7 / Tailwind 4 / TS 7 都是新大版本 | 凭记忆写配置会直接失败 | 强制核对官方文档；不确定就停下来问 |
| 一次性 refresh token + 并发 401 | 用户被强制登出 | 单飞刷新 + 专门测试（§13.1） |
| `*_local` 与本地换算重复偏移 | 时间显示错乱 | 规则固化 + 专门测试（§13.5） |
| 早期方案依赖 pingap 的插件能力 | CSP 或压缩方案落空 | 已改为自研网关，响应头与压缩由 `responses.rs` / `ResponseCompression` 直接实现 |
| ~~后端 `GET /users/me` 不含权限集合~~ | 后台菜单无法正确渲染 | 已解决：返回 `group` / `is_admin` / `permissions` 位掩码矩阵（§4） |

---

## 17. 开工前必须确认的问题

> 逐条给推荐方案与理由，**不要替需求方决定**。

1. **内容更新延迟**：接受"发布后最长约 5 分钟上线"（方案 A + 定时重建），还是必须秒级可见（走 §3.3 备选，代价是客户端 Markdown 渲染 + 15–25 KB JS）？
   *推荐：先做 A，个人博客场景 5 分钟延迟可接受，且换来最好的 SEO 与首屏。*

2. **后台 UI 框架**：Vue 3 还是 Svelte 5？
   *推荐 Vue 3*：表单/表格组件生态成熟，`@astrojs/vue` 官方维护，上手成本低。Svelte 5 产物体积更小但组件库选择少。

3. **后端需要补的字段**：`GET /users/me` 是否返回 `permissions: string[]`（已解析的最终权限）？
   *推荐必须返回*，否则前端只能根据组名硬编码菜单可见性，一旦后端调整基线权限，前端就会撒谎。
   **已落地**：返回的是位掩码矩阵对象而非 `string[]`（见 §4）。

4. **匿名读取**（§3.4）：确认匿名可读已发布内容，且只读 `published`。**已确认并落地**。

5. **默认语言**：`zh-CN` 为默认、英文走 `/en/` 前缀，是否同意？
   *推荐同意*：本站以中文为主，默认语言不带前缀对 SEO 与分享链接最友好。

6. **管理后台的语言**：跟随界面语言，还是固定中文？
   *推荐跟随界面语言*，保持一致性，成本很低。

7. **是否需要暗色模式**：需要的话是否要"跟随系统 + 手动覆盖 + 持久化"？
   *推荐做*：成本很低，阅读体验收益明显。

8. **RSS 全文还是摘要**：*推荐摘要 + 链接*，避免 RSS 阅读器把全文缓存后站点统计失真，也避免正文样式在阅读器里错乱。

9. **搜索**：接受"后端 `?q=` 模糊匹配 + 客户端渲染结果页"，还是要预建静态搜索索引？
   *推荐前者*：个人博客文章量级下，构建一个 JS 索引的复杂度不值得。
