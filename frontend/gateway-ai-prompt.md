# 网关与镜像 —— AI 开发提示词

> **用途**：把本文件整段粘贴给具备代码执行能力的 AI 编程助手，让它交付或演进"基于 Cloudflare Pingora 的同源静态托管与安全反向代理网关 + 固定摘要可审计容器镜像"。
> **前置**：先读 [`gateway-design.md`](gateway-design.md)（顶部现状说明与安全头基线）与 [`README.md`](https://github.com/blog-rs/blog-rs/blob/dev/frontend/README.md)（前端与镜像构建说明）。
> 本文件中的每一条"约束"都来自需求方确认过的决策，AI 不得自行放宽。

---

## 0. 你的角色与工作方式

你是一名资深 Rust 基础设施 / 供应链安全工程师。

1. **以真实代码与官方文档为准**，禁止臆造 crate API、环境变量或镜像 digest。
2. **分阶段交付与验证**，每次改动给出可运行的检查命令与实际执行结果。
3. **语言约定**：**代码与配置注释用中文**，标识符与字段名用英文；日志与错误输出用英文。

---

## 1. 目标

交付基于 Pingora 的网关二进制（`frontend/gateway/`）及容器镜像（`frontend/Dockerfile`、`scripts/build_images.sh`），满足：

| 编号 | 要求 |
|---|---|
| C1 | 用 **Cloudflare Pingora `0.9.1`** 自研网关 `blog-gateway` 托管静态站点与反代，**不用 nginx** |
| C2 | 同一 origin 同时提供静态资源与 `/api/v1/**` 反向代理（否则后端 `SameSite=Strict` Cookie 与 `Origin`/`Sec-Fetch-Site` 校验会让登录失效） |
| C3 | 基础镜像按 SHA-256 digest 固定；构建脚本生成可验证的 CycloneDX SBOM、CIS 合规审计与签名清单 |
| C4 | 网关是唯一对外入口，后端、PostgreSQL、Valkey 全内网隔离；绝不暴露 `/metrics`、`/healthz`、`/readyz`、`/openapi.json` |
| C5 | 剥离客户端伪造的转发头后注入真实 `X-Forwarded-For` / `X-Forwarded-Proto` / `X-Real-IP`；**不得**改写或剥离 `Origin` / `Referer` / `Sec-Fetch-*` |

---

## 2. 选型与实现架构（已定）

**采用自研 `blog-gateway`（`pingora = "0.9.1"` + `tower-http` `ServeDir`/`ServeFile` + `hyper`），不采用 `pingap`。**

核心职责（对应 `gateway/src/main.rs`、`gateway/src/article.rs`、`gateway/src/security.rs`）：

1. **静态文件托管与压缩**：
   - 使用 `ServeDir` 服务 `BLOG_GATEWAY_STATIC_ROOT`（默认 `/var/www/blog`），启用 Pingora `ResponseCompression`。
   - `/_astro/*` 注入 `Cache-Control: public, max-age=31536000, immutable`，其余静态/HTML 响应使用 `no-cache`。
2. **语言感知的公共外壳回退**：
   - 静态文件未命中时，中文公共路径（`/`、`/articles`、`/articles/{slug}`、`/categories`、`/categories/{slug}`、`/pages/{slug}`、`/archive`、`/search`）回退到 `app/index.html`，`/en/*` 回退到 `en/app/index.html`（保留原 URL，尾斜杠做 308 规范化重定向）。
   - `/admin/**`、`/rss.xml`、`/_astro/*` 等**不回退**，未命中返回 `404.html`（404）。
3. **文章深链接 SEO 元数据注入（`article.rs`）**：
   - 直达 `/articles/{slug}` 或 `/en/articles/{slug}` 时，网关匿名请求同源后端，按文章正文语言向 HTML 外壳（`<!--blog:seo-head:start/end-->`）注入 `canonical`、标题、描述、Open Graph / Twitter Card。
   - 遇到历史 slug 重定向（308），文章不存在返回 404，后端不可用返回 503。
4. **同源反代与运维隔离**：
   - 仅将 `/api/v1`、`/api/v1/**`、`/rss.xml`、`/en/rss.xml`、`/sitemap-index.xml`、`/sitemap-{n}.xml` 转发到 `BLOG_GATEWAY_UPSTREAM`（默认 `app:8080`）。
   - `/metrics`、`/healthz`、`/readyz`、`/openapi.json` 不转发到后端。
   - 支持 `--healthcheck` CLI 参数用于容器探活。

---

## 3. 安全防护与响应头（`security.rs`）

1. **防 Exploit 与扫描探测**：拦截路径遍历、NUL 字节、超长 URI、`TRACE` 等非法方法及 `/.env`、`/.git`、`/wp-*`、`*.php`/`*.sql`/`*.map` 探测。
2. **反爬 UA 拦截**：拦截常见漏洞扫描器与 AI/恶意爬虫 UA（由 `BLOG_GATEWAY_ANTI_SCRAPE` / `BLOG_GATEWAY_BLOCKED_UA` 控制）。**只有黑名单**：UA 是客户端自报的字符串，"白名单优先"等于在 UA 里带一个 `Googlebot` 就能绕过整个名单；Googlebot、Bingbot、Baiduspider 的 UA 不含名单里的标记，所以照常放行。
3. **按 IP 分级限流**：区分全站与抓取敏感路径的每分钟限流桶，超限返回 `429` + `Retry-After: 60`。
4. **防盗链**：对媒体与静态图片/字体资产校验 `Referer` 与 `Sec-Fetch-Site`。
5. **统一安全响应头**：
   - `Content-Security-Policy`: `default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; base-uri 'none'; form-action 'self'; frame-ancestors 'none'; object-src 'none'`
   - `X-Content-Type-Options: nosniff`、`X-Frame-Options: DENY`、`Referrer-Policy: strict-origin-when-cross-origin`、`Permissions-Policy`、`Cross-Origin-Opener-Policy: same-origin`、`Cross-Origin-Resource-Policy: same-origin`
   - 当 `BLOG_GATEWAY_PUBLIC_SCHEME=https` 时注入 `Strict-Transport-Security: max-age=31536000; includeSubDomains`
   - 管理端与搜索页等路径注入 `X-Robots-Tag: noindex, nofollow, noarchive`

> **禁止**：不要在网关重复实现 CSRF 校验（后端已做双提交校验），也不要改写 `Origin` / `Referer` / `Sec-Fetch-*`。

---

## 4. 容器镜像（`frontend/Dockerfile`、`packaging/`）

默认 `./scripts/build_images.sh` 在 Linux 上通过 Bubblewrap 运行 Melange，直接编译 Rust、构建 Astro、签署 APK 和索引。apko 组装 Wolfi 单层镜像，Trivy 直接扫描归档，ORAS 负责发布，全程无需 Docker。

可选 `./scripts/build_images.sh --builder docker` 使用原多阶段 Dockerfile。Node.js 构建静态站，Rust 编译网关，运行阶段使用 Distroless。两种模式都校验 pnpm 的 SHA-512，使用冻结的 pnpm 和 Cargo 锁文件。

网关以 `USER 65532:65532` 运行 `/usr/local/bin/blog-gateway`，静态文件位于 `/var/www/blog/`，监听 `0.0.0.0:8080`，`HEALTHCHECK` 调用 `["/usr/local/bin/blog-gateway", "--healthcheck"]`。

---

## 5. SBOM 与供应链安全审计（`scripts/build_images.sh`）

1. **基础镜像校验**：默认核对 Wolfi 公钥、APK 签名和 apko 镜像层摘要，CI 用 Cosign 验证 Melange 和 apko 发布签名。Docker 模式核对编译和运行基座摘要、Distroless 签名及基础层。
2. **CycloneDX SBOM 生成**：使用锁文件（`frontend/pnpm-lock.yaml`、`frontend/gateway/Cargo.lock`、`backend/Cargo.lock`）通过 `trivy fs --include-dev-deps --format cyclonedx` 生成三份 SBOM（`frontend-node.cdx.json`、`pingora-rust.cdx.json`、`backend-rust.cdx.json`），存放在 `artifacts/image-security/run.*/`。
3. **漏洞与 CIS 合规扫描**：Trivy 扫描三份清单与两张最终镜像，执行 `docker-cis-1.6.0` 检查、OCI 单层归档或 `docker export` 文件系统审计（含 setuid/setgid 检查），并对全部报告与镜像 ID 生成 `SHA256SUMS` 与签名（`SHA256SUMS.sig`、`audit.pub`）。

---

## 6. 验收标准

1. `cd frontend/gateway && cargo fmt --all -- --check && cargo clippy --locked --all-targets -- -D warnings && cargo test --locked --all-targets` 全绿。
2. 静态页面、`/_astro/*`、`/api/v1/**`、`/rss.xml`、`/en/rss.xml`、`/sitemap-*.xml` 均可在同源下正常访问，且 `/metrics`、`/healthz`、`/readyz`、`/openapi.json` 不对外透传。
3. 文章深链接直达与刷新返回正确语言与 SEO 元数据；UA 反爬、防盗链、Exploit 拦截与 429 限流生效。
4. 后端日志与审计记录中的客户端 IP 为真实 IP，且后端在 `BLOG_ENV=prod` + `BLOG_TRUSTED_PROXIES=<网关网段>` 下正常启动。
5. `./scripts/build_images.sh` 产出的 SBOM、漏洞扫描与 CIS 审计全部通过。
