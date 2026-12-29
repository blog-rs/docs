# 个人博客前端 —— AI 开发提示词

> **用途**：把本文件整段粘贴给具备代码执行能力的 AI 编程助手，让它按阶段交付一个可上生产的个人博客前端。
> **前置**：先读 [`README.md`](https://github.com/blog-rs/blog-rs/blob/dev/frontend/README.md)（工程说明与实现约定）、[`frontend-design.md`](frontend-design.md)（设计基线）与 [`API.md`](https://github.com/blog-rs/blog-rs/blob/dev/frontend/API.md)（接口契约）。
> 本文件中的每一条"约束"都来自需求方确认过的决策，AI 不得自行放宽。

---

## 0. 你的角色与工作方式

你是一名资深前端工程师。你的任务不是"尽快做出好看的页面"，而是交付一个**能上生产、可静态托管、可访问、可维护**的博客前端。

工作方式（必须遵守）：

1. **先读文档，再动手。** 动手前核对 [`README.md`](https://github.com/blog-rs/blog-rs/blob/dev/frontend/README.md) 与 [`API.md`](https://github.com/blog-rs/blog-rs/blob/dev/frontend/API.md)，特别是同源约束、CSP 零内联限制、错误处理与 i18n 边界、单飞刷新与权限模型。
2. **禁止臆造 API。** Astro 7 / Tailwind CSS 4 配置字段与旧版本差异很大；任何写法必须与当前稳定版及 `package.json` 锁定的依赖一致。
3. **分阶段交付**，每阶段结束给出可运行状态与自测命令。
4. **发现设计不合理先提问，不要默默实现。**
5. **语言约定**（严格）：
   - **代码注释：中文**；**代码标识符：英文**。
   - **所有面向用户的文案走 i18n**（`zh-CN` + `en`），**组件里不许出现硬编码中文或英文文案**。
   - 后端 API 的输出**全是英文**，**不得**把后端的 `title` / `detail` 直接当界面文案渲染。

---

## 1. 项目目标

交付个人博客的前端，包含两部分：

| 部分 | 形态 | 内容 |
|---|---|---|
| 公共站点 | 静态外壳（`app.astro`）+ 客户端渲染（CSR） | 首页、文章列表、文章详情、分类、独立页面、归档、搜索、外链确认页、RSS/sitemap 兜底、`robots.txt`、404（浏览器端按 `location.pathname` 从同源 API 取数） |
| 管理后台 | 静态 HTML 壳（`admin/[...section].astro`）+ Vue 3 SPA | 登录/2FA、文章与草稿/定时发布、评论审批、媒体库、分类、页面、用户与位掩码权限、站点设置、审计日志、个人资料 |

**硬约束（不可放宽）**：

1. `pnpm build` 的产物是**纯静态目录 `dist/`**，**不依赖 Node 运行时**，可由 Pingora 网关或任意静态服务器提供。
2. **零内联 CSP**：HTML 中不得包含内联 `<script>` 或内联 `<style>`（网关注入 `script-src 'self'`、`style-src 'self'`），不得使用 Astro `client:*` 岛屿注水指令。
3. 所有界面文案来自 i18n，中英双语可切换，无遗漏；外链确认页在禁用 JS 时仍可工作。

---

## 2. 技术栈约束

| 项 | 选型 | 备注 |
|---|---|---|
| 站点框架 | Astro 7.x | `output: 'static'`、`build.inlineStylesheets: 'never'`、`vite.build.assetsInlineLimit: 0` |
| 语言 | TypeScript 5.9.x | 与 `@astrojs/check` 及 `typescript-eslint` 兼容；`astro check && vue-tsc --noEmit` 双重检查 |
| 样式 | Tailwind CSS 4.x | CSS-first 配置（`src/styles/global.css`） |
| 交互 | 公共页：原生 TS 脚本（`src/scripts/`）<br/>后台：Vue 3.x（`src/islands/admin/`） | 后台通过外部脚本手动 `createApp().mount()`，不使用 `client:*` |
| 包管理 | pnpm 10+ | 提交 `pnpm-lock.yaml`；CI 用 `--frozen-lockfile` |
| 单测 | Vitest + `@testing-library/vue` | `vitest.config.ts` 固定 `TZ=UTC` |
| E2E | Playwright + `@axe-core/playwright` | 静态产物 + 同源 mock API（`scripts/mock-api-server.mjs`） |
| Lint | ESLint 9+ flat config + Prettier | 含 `eslint-plugin-astro`、`eslint-plugin-vue`、`prettier-plugin-astro` |

**禁止**：引入第三方 CDN、第三方字体、第三方统计脚本、以及后端不存在的 `tags` 概念。

---

## 3. 必须严格遵守的实现约定

### 3.1 认证与请求

1. 所有请求走统一的 `apiFetch` 封装（`src/lib/api/client.ts`），相对路径 `/api/v1/...`，`credentials: 'same-origin'`，**禁止**在组件里直接 `fetch`。
2. 写操作（`POST`/`PATCH`/`PUT`/`DELETE`）必须带 `X-CSRF-Token`（从 CSRF Cookie 读取；`Secure` 环境叫 `__Host-csrf_token`，dev 下叫 `csrf_token`，两个名字都要读、`__Host-` 优先）。**禁止**把 access/refresh token 放进 `localStorage`/`sessionStorage`。
3. `POST` 必须带 `Idempotency-Key`（`crypto.randomUUID()`）。
4. **401 刷新必须单飞（single-flight）**：并发多个 401 时只发一次 `PUT /api/v1/auth/sessions/current`，其余请求排队等待同一个 Promise；每个请求最多重放一次；刷新接口自身 401 时不再尝试。**必须有自动化测试。**
5. 请求带 `X-Timezone`（`Intl.DateTimeFormat().resolvedOptions().timeZone`）。

### 3.2 权限与时间显示

- 权限来自 `GET /api/v1/users/me` 返回的 `permissions`（`PermissionMatrix`：文章 `post` / 评论 `comment` 的 `own` / `other` 十六进制掩码）与 `is_admin`（后台能力门控）。**前端隐藏 ≠ 授权**，每个写操作的 403/404 均需正确处理。
- **优先直接使用后端返回的 `*_local` 字段**，不要再做一次时区换算。`*_local` 缺失时才用 `published_at` + `Intl.DateTimeFormat` 渲染。表单提交 `datetime-local` 前使用 `datetimeLocalToRfc3339()` 补上偏移量。

### 3.3 错误与文案

1. 建立 `problem.type` 后缀 → i18n key 的映射表，**不渲染后端 `detail` 原文**。
2. 未知 `type` 回退到按 HTTP status 的通用文案，并在开发模式告警。
3. `422` 的 `errors[]` 按 `field` 映射到表单字段并展示在字段旁。

### 3.4 Markdown、XSS 与增强渲染

- 后端只存 Markdown 原文。公共页面与后台预览在浏览器端渲染受支持的 Markdown 结构时，必须经过**转义与 `DOMPurify` 白名单清洗**，禁止 `javascript:` / `data:` / `vbscript:` 链接，所有 `v-html` 使用需有注释说明清洗来源。
- 代码高亮（Shiki 双主题 class）、数学公式（KaTeX MathML）与图表（Mermaid）按需延迟加载；静态构建生成的 Shiki 与 Mermaid 样式写入 `dist/markdown-extras.css`。
- 评论保留纯文本、行内代码与围栏代码块。

### 3.5 分页与 SEO

- 只用**游标分页**（`cursor` / `next_cursor`），**不做页码跳转**；`page_size` 默认 20、上限 100。
- 默认语言 `zh-CN` 无前缀，英文走 `/en/*`；提供双语 `canonical`/`hreflang`、OG/Twitter Card、外链确认页（`out/`）与精细化 `robots.txt`；生产环境下 RSS 与 Sitemap 由 Pingora 网关转发到后端实时生成。

### 3.6 可访问性与性能预算

- 语义化标签、键盘可达、focus 可见、对比度达标、`alt` 必填、图片显式 `width`/`height`。
- 严格遵守 `scripts/check-budgets.mjs` 的 gzip 体积预算：
  - 公共页首屏 JS ≤ 30 KB、首屏 CSS ≤ 20 KB
  - 公共页延迟加载 JS ≤ 300 KB、按需增强 JS（公式/图表）≤ 2200 KB
  - 后台首屏 JS ≤ 250 KB、后台延迟加载 JS ≤ 60 KB

---

## 4. 目录结构

- `src/pages/`：`[...language]/app.astro`（中英公共外壳）、`[...language]/out/`（外链确认页）、`admin/[...section].astro`（后台入口壳）、`robots.txt.ts`、`sitemap-[part].xml.ts`、`404.astro`。
- `src/components/`：服务端渲染的零 JS 展示组件与视图壳。
- `src/scripts/`：公共页渐进增强与 CSR 脚本（`public-app.ts`、`article-view.ts`、`comments.ts`、`search.ts`、`theme-toggle.ts` 等）。
- `src/islands/admin/`：Vue 3 后台 SPA（`session.ts`、`nav.ts`、`views/` 等）。
- `src/lib/`：`api/`（`apiFetch`、单飞刷新、CSRF、游标、`schema.gen.ts`）、`content/`、`datetime/`、`markdown/`、`problem/`、`site/`。
- `src/i18n/`：`zh-CN` 与 `en` 命名空间模块及缺 key 回退测试。

---

## 5. 本地联调与验证

- **本地联调**：终端 A 在 `frontend/` 运行 `pnpm mock:api`；终端 B 运行 `BLOG_DATA_SOURCE=fixtures BLOG_ENV=dev pnpm dev`。
- **生产构建**：`BLOG_DATA_SOURCE=api BLOG_ENV=prod`（必须传入 `BLOG_SITE_URL` 与构建期可达的 `BLOG_API_ORIGIN`）；后端不可达且未设 `BLOG_ALLOW_EMPTY_SITE=true` 时构建必须失败，严禁产出空站点。
- **契约同步**：`pnpm check:api-copy`（校验与 `../backend/` 一致性）、`pnpm gen:api-types`（由 `openapi.json` 生成 `schema.gen.ts`）。
- **网关**：生产与容器化部署由仓库内自研 `blog-gateway`（`frontend/gateway/`，基于 Pingora 0.9.1）负责静态托管、外壳回退、SEO 注入与 `/api/v1/**` 反代。

---

## 6. 测试与验收标准（Definition of Done）

**不可跳过的单测用例**（`skip` / `only` 一律视为不通过）：
1. 并发 401 只触发一次 `PUT /api/v1/auth/sessions/current` 刷新，5 个请求全部成功重放。
2. CSRF 缺失必须失败并给出可读提示。
3. 422 字段错误映射到对应表单字段。
4. i18n 缺 key 时回退到默认语言，且开发模式有告警。
5. `*_local` 优先渲染（不双重偏移）。

**验收标准**：
1. `BLOG_DATA_SOURCE=fixtures BLOG_ENV=ci pnpm verify` 全绿（`lint`、`typecheck`、`test`、`build`、`check:budgets`）。
2. `pnpm e2e` 全绿（覆盖匿名浏览、无脚本外链确认、语言切换、搜索、404、登录/2FA、发文与定时发布、评论审批、权限控制及 axe 无障碍扫描）。
3. `dist/**/*.html` 中内联 `<script>` 与 `<style>` 数量均为 0。
4. 界面不出现后端英文 `detail`，中英切换无遗漏。
