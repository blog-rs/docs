# 网关与镜像 —— 设计文档（pingora 系托管静态站点 + 完整 SBOM）

- **网关实现**：实际运行的是仓库内基于 Cloudflare Pingora 0.9.1 + `tower-http` 自研的 `blog-gateway`（源码见 [gateway/src/](https://github.com/blog-rs/blog-rs/tree/dev/frontend/gateway/src)），而非下文早期调研阶段讨论的 `pingap`。本文保留早期选型记录，并以本节与当前源码为准。
- **当前能力**：静态文件托管、中英文 CSR 外壳回退、文章深链接匿名抓取 SEO 元数据注入、同源反代 `/api/v1/**` 与实时 RSS/Sitemap、反爬 UA 拦截（纯黑名单，搜索引擎 UA 不在名单里因此不受影响）、媒体与静态资产防盗链、Exploit 路径/遍历拦截、按 IP 分级限流以及统一安全响应头（严格 CSP、`Permissions-Policy`、`COOP`/`CORP`、HTTPS HSTS、管理端/搜索页 `X-Robots-Tag: noindex`）。
- **Anthropic 爬虫**：静态 `robots.txt` 对 `ClaudeBot`、`Claude-User`、`Claude-SearchBot`、`Claude-Web` 和 `anthropic-ai` 逐一声明 `Disallow: /`。默认网关在静态文件和上游转发之前按 UA 拦截，仅允许这些标识通过 GET 或 HEAD 读取 `/robots.txt`。扫描器和自定义黑名单仍生效。网关和后端还会核对内置及额外配置的来源 IP 列表，命中后所有路径均返回 403，包含 `/robots.txt`。
- **自动构建**使用只读服务凭据和独立的有限配额。有效凭据仅适用于无会话公开 GET，受来源和路径检查约束。root 账号沿用常规限制。详见[构建配额](https://github.com/blog-rs/blog-rs/blob/dev/README.md#自动构建的独立读取配额)。
- **与后端隔离**：网关仅透传 `/api/v1/**`、`/rss.xml`、`/en/rss.xml`、`/sitemap-*.xml`，不暴露 `/metrics`、`/healthz`、`/readyz`、`/openapi.json`。

> **文档状态**：v1.1（已与 `frontend/gateway/` 实际实现对齐）。
> **配套文件**：[`frontend-design.md`](frontend-design.md)、[`frontend-ai-prompt.md`](frontend-ai-prompt.md)、[`gateway-ai-prompt.md`](gateway-ai-prompt.md)。
> **需求来源**：「前端使用 pingora 托管而不是 nginx；同时打包的镜像必须保留完整的 SBOM」。

---

## 1. 约束与目标

| 编号 | 约束 |
|---|---|
| C1 | 静态站点由 **pingora 系**托管，**不使用 nginx** |
| C2 | 同一个 origin 同时提供静态资源与 `/api/v1/**`（否则后端的 `SameSite=Strict` Cookie 与 `Origin` 校验会让登录失效，见 [`frontend-design.md`](frontend-design.md) §11） |
| C3 | 镜像内**保留完整 SBOM**，且该 SBOM 在镜像被搬运/镜像仓库不保留 attestation 的情况下依然存在 |
| C4 | 容器化运行，配置可热更新，不重启丢请求 |
| C5 | 与后端的安全设计对齐：透传 `X-Forwarded-*`，不改写 `Origin`/`Referer`/`Sec-Fetch-*` |

---

## 2. 选型：为什么是 pingap 而不是自研 pingora

三条路线，全部基于**本次实际核对**的结果：

| 路线 | 静态托管能力 | 代价 | 结论 |
|---|---|---|---|
| **A. 自研 pingora 0.9 网关** | pingora 本身是库，**没有**开箱的静态文件服务 | 需自己实现 `GET`/`HEAD`、`Range`、`If-Modified-Since`/`If-None-Match`、目录索引、404 页、MIME、压缩。这些是"看起来简单、边界很多"的活 | ✗ 不建议 |
| **B. 自研 pingora + `static-files-module`** | 该 crate 功能正好（含预压缩与 Range） | **版本不兼容**：`static-files-module` 最新 0.2.0 依赖 `pingora-core ^0.2.0`，而 pingora 最新是 **0.9.0**；用 0.2 意味着把整个网关锁在两年前的 pingora 上 | ✗ 不建议 |
| **C. pingap 0.15.0（pingora 二开）** | 官方 `category = "directory"` 插件，配置项含 `path` / `index` / `max_age` / `charset` / `headers` / `autoindex` | 只需写 TOML；额外白拿压缩、缓存、请求 ID、限流、IP 限制、Prometheus 指标 | ✓ **采用** |

补充理由：pingap 就是为"反向代理 + 静态托管"做的产品化封装（官方自述 "A reverse proxy like nginx"），README 里给出的静态托管示例与我们需要的形态完全一致：

```hcl
location "static" {
  plugin "staticServe" {
    category = "directory"
    path     = "~/Downloads"
    step     = "request"
  }
}
```

> 需求方原话允许"如果 pingora 实现比较困难可以改用 pingap"——**结论是困难且不划算**（A 要自己实现一堆 HTTP 细节，B 要降级 pingora 主版本），故选 C。

---

## 3. 架构

```mermaid
flowchart LR
  browser["浏览器"] -->|"443 或 80"| pingap
  subgraph ctr["容器：blog-frontend（pingap 0.15）"]
    pingap["pingap<br/>servers + locations"]
    static["directory 插件<br/>/opt/pingap/www"]
    pingap -->|"GET /_astro/* 与 HTML"| static
  end
  pingap -->|"/api/v1/** 反代<br/>+ X-Forwarded-For/Proto"| api["blog-backend :8080"]
  api --> pg[("PostgreSQL 17")]
  api --> vk[("Valkey 8")]
```

**路由表**

| 路径 | 处理 | 说明 |
|---|---|---|
| `/_astro/*` | directory 插件（独立实例） | 内容哈希文件名 → `max_age` 长缓存，`immutable` |
| `/api/v1/*` | upstream 反代到 `blog-backend:8080` | 不改写 `Origin`/`Referer`/`Sec-Fetch-*` |
| 其他 | directory 插件（站点根） | HTML 短缓存；注入安全响应头；`index = "index.html"` |

> **公共路由做语言感知的外壳回退，管理后台不做 fallback**：公共站已改为 CSR 外壳（只有 `/app/` 与 `/en/app/` 两份入口），因此 `/articles/**`、`/categories/**`、`/archive/**`、`/search/**`、`/out/**` 在静态文件未命中时，网关返回 200 并回退到对应语言的外壳（按 `/en/` 前缀判断选择 `/en/app/` 或 `/app/`，URL 原样保留）。`/admin/**`、`/rss.xml` 与静态资源（含 `/_astro/*`）**不回退**；其余未命中路径返回真实 404。管理后台路由在构建期仍是独立 HTML 入口（见 [`frontend-design.md`](frontend-design.md) §4.2），无需重写到 `index.html`。

---

## 4. 配置设计

pingap 的 `PINGAP_CONF` 指向一个**目录**，目录内按职责拆成多个 TOML（官方 `conf/` 采用 `basic.toml` / `upstreams.toml` / `plugins.toml` / `locations.toml` / `servers.toml` / `certificates.toml`）。我们沿用这个拆分。

### 4.1 `upstreams.toml`

```toml
[upstreams.blogApi]
# 容器网络内的后端地址；生产多实例时列多个
addrs = ["blog-backend:8080"]
# 健康检查与负载均衡策略的具体字段以官方文档为准（见 §10 待核实项）
```

### 4.2 `plugins.toml`

字段名取自 pingap 官方 `conf/plugins.toml` 的 `directory` / `compression` / `cache` / `request_id` / `limit` 段。

```toml
# --- 静态资源：内容哈希目录，长缓存 ---
[plugins.assetsServe]
category = "directory"
path = "/opt/pingap/www/_astro"
index = "index.html"
autoindex = false
max_age = "365d"
charset = "utf-8"
# 哈希文件名，可安全 immutable
headers = [
  "Cache-Control: public, max-age=31536000, immutable",
  "X-Content-Type-Options: nosniff",
]

# --- 站点根：HTML 短缓存 + 安全响应头 ---
[plugins.siteServe]
category = "directory"
path = "/opt/pingap/www"
index = "index.html"
autoindex = false
max_age = "5m"
charset = "utf-8"
headers = [
  "X-Content-Type-Options: nosniff",
  "X-Frame-Options: DENY",
  "Referrer-Policy: strict-origin-when-cross-origin",
  "Permissions-Policy: geolocation=(), microphone=(), camera=()",
  # CSP 草案见 §5；HSTS 只在确认全站 HTTPS 后启用
  "Content-Security-Policy: default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; base-uri 'none'; form-action 'self'; frame-ancestors 'none'; object-src 'none'",
]

# --- 压缩：gzip / brotli / zstd ---
[plugins.compress]
category = "compression"
gzip_level = 6
br_level = 5
zstd_level = 5

# --- 请求 ID：与后端日志关联 ---
[plugins.requestId]
category = "request_id"
algorithm = "uuid"
header_name = "X-Request-Id"

# --- 缓存：只缓存静态资源，明确跳过 API ---
[plugins.staticCache]
category = "cache"
namespace = "static"
skip = "^/api"
max_file_size = "4mb"
headers = ["Accept-Encoding"]

# --- 兜底限流（可选，防爬虫打静态资源）---
[plugins.assetLimit]
category = "limit"
tag = "ip"
type = "rate"
max = 600
interval = "1m"
```

> ⚠️ **`plugins/assetsServe` 是否真的按 `path` 前缀合并中间件**、以及 `headers` 与 `max_age` 同时存在时的优先级，
> 需要按官方文档核实（§10）。文档里的字段名是核实的，**组合行为不是**。

### 4.3 `locations.toml`

```toml
# 静态资源优先匹配（前缀 /_astro/*）
[locations.assets]
path = "/_astro"
plugins = ["assetsServe", "compress", "requestId", "staticCache"]

# API 反代
[locations.blogApi]
path = "/api"
# upstream 名称与 [upstreams.*] 对应
upstream = "blogApi"
plugins = ["requestId"]

# 其余交给静态站点
[locations.site]
path = "/"
plugins = ["siteServe", "compress", "requestId"]
```

> **匹配优先级**（`/_astro` 是否一定先于 `/` 命中）需要核实；若 pingap 按配置顺序匹配，则上面的书写顺序即为语义，需在文档里固化并写测试。

### 4.4 `servers.toml`

```toml
[servers.blog]
addr = "0.0.0.0:80"
locations = ["assets", "blogApi", "site"]
```

TLS 有两种形态，按部署环境二选一：

- **云负载均衡终止 TLS**：容器只监听 80，`X-Forwarded-Proto` 由 LB 注入。此时不要加 HSTS（除非 LB 已保证全站 HTTPS）。
- **pingap 自己终止 TLS**：用 `certificates.toml` 配置证书，或让 pingap 走 ACME。加了证书后容器再监听 443，并启用 HSTS。

> 不要把 HSTS 提前打开：一旦浏览器记住，HTTP 回退就会被自己锁死。

### 4.5 `basic.toml`

日志格式、`PINGAP_ADMIN_ADDR`、`PINGAP_ADMIN_USER` / `PINGAP_ADMIN_PASSWORD`（**用 secrets 注入，不要写进镜像**）、`PINGAP_AUTORELOAD`。

> **管理后台必须关闭或限制**：生产环境不要暴露 pingap 的 Web 管理界面（默认路径 `/pingap`）。要么不配 `adminWebPage` 插件，要么用 `ip_restriction`/`basic_auth` 插件把它限制在内网。这是一个真实且常见的暴露面。

---

## 5. 安全响应头（CSP 草案）

- SPI 响应（`/api/*`）的安全头由**后端**负责（后端已实现），网关不要重复覆盖。
- HTML 与静态资源的安全头由**网关的 directory 插件 `headers`** 注入（依据：官方 `plugins.toml` 中 directory 段的 `headers` 选项）。

起始 CSP（与 [`frontend-design.md`](frontend-design.md) §10.1 的"零第三方资源"约定配套）：

```
default-src 'none';
script-src 'self';
style-src 'self';
img-src 'self' data:;
font-src 'self';
connect-src 'self';
base-uri 'none';
form-action 'self';
frame-ancestors 'none';
object-src 'none'
```

- **不写 `'unsafe-inline'`**：主题初始化脚本改为外部小文件（`defer`），或用构建期 hash 加进 CSP。
- **不写 `'unsafe-eval'`**。
- `connect-src 'self'` 生效的前提是**同源部署**（C2），这也是同源架构的又一个收益。
- 若将来接 CDN/对象存储提供图片，需要把其域名加进 `img-src`，**不允许**用通配符。

**验证方式**（写成测试，见 §9）：对首页、文章页、`/_astro/*` 分别 `curl -I`，断言以上头部存在且内容与预期一致。

---

## 6. SBOM 设计（核心需求）

### 6.1 先澄清一个常见误解

BuildKit 的 `--sbom=true` / `--attest=type=sbom` 生成的是**镜像索引里的一个 attestation manifest**，不是镜像文件系统里的文件。
后果：

- 很多镜像仓库/代理在搬运时会**丢弃 attestation**；
- `docker save` / `container image save` / 导出 tar 后 attestation **不在里面**；
- 内网离线拷贝时 SBOM 直接丢失。

因此，要满足"**打包的镜像必须保留完整的 SBOM**"，**必须把 SBOM 文件放进镜像文件系统**。attestation 可以做，但只能作为**额外**手段，不能作为唯一手段。

### 6.2 分层 SBOM（"完整"的定义）

| 层 | 覆盖对象 | 生成方式 | 产物 |
|---|---|---|---|
| L1 前端依赖 | `pnpm-lock.yaml` 里的全部 npm 包（直接 + 传递） | `@cyclonedx/cyclonedx-npm` 或 `cdxgen` 对锁文件生成 | `npm.cdx.json` |
| L2 网关自身 Rust 依赖 | pingap 的全部 crate 依赖 | 下载**与镜像内二进制完全同版本**的 pingap crate 源码（官方 crate 包内含 `Cargo.lock`），用 `cargo cyclonedx` / `syft dir:` 生成；并在构建期断言 `pingap --version` 与该版本一致 | `pingap-rust.cdx.json` |
| L3 基础镜像 OS 包 | `ubuntu:24.04` 的 dpkg 包集合 | `syft` 扫基础镜像 | `os.spdx.json` |
| L4 最终镜像整体 | 前 3 层 + 镜像内所有文件 | `syft <image> -o spdx-json -o cyclonedx-json` | `image.spdx.json`、`image.cdx.json` |
| L5 清单与缺口声明 | 镜像 digest、各 SBOM 的工具与版本、生成时间、许可证汇总、**已知缺口** | 构建脚本生成 | `MANIFEST.json` |

**L2 是这条需求的关键**：只用 `syft` 扫官方预编译镜像时，Rust 二进制里的 crate 依赖**默认提取不到**（除非二进制是 `cargo auditable` 构建的，而官方镜像是普通 `cargo build --release`）。
用"同版本 crate 源码的 `Cargo.lock`"来补齐，是**零成本且可验证**的做法——验证点就是 `pingap --version` 必须等于 SBOM 里记录的版本。

> 若要更严格（供应链高保证场景），可选 **构建期自建 pingap**：用 `cargo auditable build --release` 编译，
> 这样 `syft` 能直接从二进制里读出完整 crate 列表，且 L2 与 L4 自洽。代价是构建时间显著增加（需要 cmake / libclang / protobuf / openssl 工具链）。
> 见 §11 Q1。

### 6.3 镜像内的位置与元数据

```
/usr/share/sbom/
├── MANIFEST.json          # 索引：镜像 digest、工具版本、生成时间、各文件校验和、已知缺口
├── npm.cdx.json
├── pingap-rust.cdx.json
├── os.spdx.json
├── image.spdx.json
└── image.cdx.json
```

同时写入 OCI 标签（便于不进入容器就能看到）：

```
org.opencontainers.image.title
org.opencontainers.image.version
org.opencontainers.image.revision          # git sha
org.opencontainers.image.created
org.opencontainers.image.source
org.opencontainers.image.licenses
org.opencontainers.image.base.name         # base image 名称+digest
dev.sbom.path=/usr/share/sbom
dev.sbom.formats=CycloneDX-1.6,SPDX-2.3
```

### 6.4 基线镜像必须按 digest 固定

`FROM vicanso/pingap:0.15.0` 这类标签是可变的。要保证 SBOM 与镜像一一对应，必须：

- 基础镜像按 **digest** 固定：`FROM vicanso/pingap@sha256:<digest>`；
- 在 `MANIFEST.json` 中记录基础镜像 digest 与最终镜像 digest；
- 构建脚本在 digest 变化时**输出 diff 提示**（基础镜像换了，SBOM 必须重新生成）。

**这必然与"自动跟随上游最新版"冲突**，是有意为之：SBOM 可复现的前提就是不可变输入。

---

## 7. Dockerfile 设计

关键事实（来自 pingap 官方 `Dockerfile`）：最终阶段是 **`ubuntu:24.04`**，`ENTRYPOINT ["/entrypoint.sh"]`，`CMD ["pingap"]`，配置目录 `/opt/pingap/conf`。
**基础镜像有 shell**，所以可以在构建期直接断言 SBOM 文件存在且非空——这比在 CI 里额外起容器去查更可靠。

```dockerfile
# syntax=docker/dockerfile:1.7

# ============================================================
# 阶段 1：构建前端静态产物
# 注意：构建期需要能访问后端 API（见 frontend-design.md §3.2）
# ============================================================
FROM node:26-alpine AS frontend-build
WORKDIR /app
RUN corepack enable
COPY package.json pnpm-lock.yaml ./
RUN --mount=type=cache,target=/root/.local/share/pnpm/store \
    pnpm install --frozen-lockfile
COPY . .
# 构建失败必须让整个构建失败，绝不产出空站点
RUN pnpm build && test -s dist/index.html

# ============================================================
# 阶段 2：前端依赖 SBOM（L1）
# ============================================================
FROM node:26-alpine AS sbom-frontend
RUN npm i -g @cyclonedx/cyclonedx-npm@<固定版本>
WORKDIR /app
COPY --from=frontend-build /app/package.json /app/pnpm-lock.yaml ./
RUN mkdir -p /out \
 && cyclonedx-npm --output-format json --output-file /out/npm.cdx.json \
 && test -s /out/npm.cdx.json

# ============================================================
# 阶段 3：网关 Rust 依赖 SBOM（L2）
# 从与镜像内二进制同版本的 crate 源码生成
# ============================================================
FROM rust:1.99-slim AS sbom-gateway
ARG PINGAP_VERSION=0.15.0
RUN apt-get update && apt-get install -y --no-install-recommends curl ca-certificates && rm -rf /var/lib/apt/lists/*
RUN curl -sSL -o /tmp/pingap.crate \
      "https://static.crates.io/crates/pingap/pingap-${PINGAP_VERSION}.crate" \
 && mkdir -p /src && tar xzf /tmp/pingap.crate -C /src
# 用 syft 扫 crate 源码目录（含 Cargo.lock），得到完整 crate 依赖清单
RUN --mount=type=cache,target=/root/.cache \
    curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b /usr/local/bin \
 && mkdir -p /out \
 && syft dir:/src/pingap-${PINGAP_VERSION} -o cyclonedx-json=/out/pingap-rust.cdx.json \
 && test -s /out/pingap-rust.cdx.json

# ============================================================
# 阶段 4：运行时镜像
# ============================================================
ARG PINGAP_BASE=vicanso/pingap@sha256:<填入实际 digest>
FROM ${PINGAP_BASE} AS runtime

ARG GIT_SHA=unknown
ARG BUILD_TIME=unknown
ARG IMAGE_VERSION=0.0.0
ARG PINGAP_VERSION=0.15.0
ARG SYFT_VERSION=<固定版本>

# 静态产物
COPY --from=frontend-build /app/dist /opt/pingap/www

# pingap 配置（不含任何机密）
COPY deploy/pingap/conf /opt/pingap/conf
ENV PINGAP_CONF=/opt/pingap/conf \
    PINGAP_AUTORELOAD=true

# 分层 SBOM（L1 + L2）
COPY --from=sbom-frontend /out/npm.cdx.json /usr/share/sbom/npm.cdx.json
COPY --from=sbom-gateway  /out/pingap-rust.cdx.json /usr/share/sbom/pingap-rust.cdx.json

# OS 层 + 最终镜像整体扫描（L3 + L4）+ 清单（L5）
# syft 以单文件方式带入，构建完成后删除，避免污染运行时镜像
COPY --from=sbom-gateway /usr/local/bin/syft /usr/local/bin/syft
RUN set -eux; \
    syft / -o spdx-json=/usr/share/sbom/image.spdx.json; \
    syft / -o cyclonedx-json=/usr/share/sbom/image.cdx.json; \
    syft / -o spdx-json=/usr/share/sbom/os.spdx.json; \
    # 断言：四个 SBOM 都存在且非空
    test -s /usr/share/sbom/npm.cdx.json; \
    test -s /usr/share/sbom/pingap-rust.cdx.json; \
    test -s /usr/share/sbom/image.spdx.json; \
    test -s /usr/share/sbom/image.cdx.json; \
    # 断言：镜像内二进制版本与 SBOM 记录的一致
    pingap --version | grep -F "${PINGAP_VERSION}"; \
    # 生成清单
    printf '%s\n' \
      '{' \
      "  \"imageVersion\": \"${IMAGE_VERSION}\"," \
      "  \"gitSha\": \"${GIT_SHA}\"," \
      "  \"buildTime\": \"${BUILD_TIME}\"," \
      "  \"pingapVersion\": \"${PINGAP_VERSION}\"," \
      "  \"tools\": { \"syft\": \"${SYFT_VERSION}\" }," \
      "  \"formats\": [\"CycloneDX\", \"SPDX\"]," \
      "  \"files\": [\"npm.cdx.json\",\"pingap-rust.cdx.json\",\"os.spdx.json\",\"image.spdx.json\",\"image.cdx.json\"]," \
      "  \"knownGaps\": [\"pingap 官方镜像由普通 cargo build 产出，未启用 cargo auditable；其 Rust 依赖清单取自同版本 crate 源码的 Cargo.lock\"]" \
      '}' > /usr/share/sbom/MANIFEST.json; \
    test -s /usr/share/sbom/MANIFEST.json; \
    rm -f /usr/local/bin/syft

LABEL org.opencontainers.image.title="blog-frontend" \
      org.opencontainers.image.version="${IMAGE_VERSION}" \
      org.opencontainers.image.revision="${GIT_SHA}" \
      org.opencontainers.image.created="${BUILD_TIME}" \
      dev.sbom.path="/usr/share/sbom" \
      dev.sbom.formats="CycloneDX,SPDX"

EXPOSE 80
```

> **注意**：`syft /` 在构建期对 `/` 全盘扫描会显著拖慢构建；可以把 L3/L4 移到 CI 的**构建后**步骤，
> 再以 `COPY`/多阶段的方式补进最终镜像。若保留在 Dockerfile 内，请确认构建超时设置。

### 7.1 可选的增强（不替代 §6.1 的结论）

- `buildx build --sbom=true --provenance=true`：保留为**附加**证明；
- `cosign attest --type cyclonedx --predicate image.cdx.json <image>`：把 SBOM 作为签名 attestation 推到仓库；
- `cosign sign` 签名镜像；
- 上述三者都**不能**取消 `/usr/share/sbom/` 内的文件——它们只是加分项。

---

## 8. 明确需要核实的点（不许臆造 API）

| # | 待核实 | 影响 |
|---|---|---|
| V1 | `vicanso/pingap:0.15.0` 的**具体 digest**，以及该仓库是否有 `-full` / `-rustls-full` 变体 | 决定 `FROM` 与 TLS 后端 |
| V2 | `entrypoint.sh` 是否会透传参数（决定用 `CMD ["pingap","--autoreload"]` 还是环境变量 `PINGAP_AUTORELOAD=true`） | 决定启动方式 |
| V3 | `locations` 的**匹配优先级**规则（最长前缀？配置顺序？） | 决定 `/_astro` 与 `/` 的书写顺序是否即语义 |
| V4 | 同一 location 挂多个插件时的**执行顺序**（`compress` 与 `staticCache` 谁先） | 决定压缩产物是否被缓存 |
| V5 | directory 插件的 `headers` 与 `max_age` 同时存在时是否冲突 / 后者是否覆盖 `Cache-Control` | 决定缓存头最终值 |
| V6 | 反代时 pingap 默认是否已发送 `X-Forwarded-For` / `X-Forwarded-Proto`；如需自定义应使用哪个配置键 | 直接关系到后端限流与审计的真实性（C5） |
| V7 | 健康检查/负载均衡相关键名（`upstreams` 的探活与策略） | 多后端部署 |
| V8 | pingap 是否支持"目录不存在时返回自定义 404 页"（`autoindex=false` 时的行为） | 404 体验 |
| V9 | Apple `container run` 的 `--entrypoint` 选项名 | 验收脚本怎么写 |

**处理原则**：V1–V9 必须以**官方文档或实际运行验证**为准；拿不准就先不改，不要靠猜写进生产配置。

---

## 9. 验收检查清单（必须逐条可执行）

构建产物层面：

1. `dist/` 是纯静态目录，用任意静态服务器也能跑（证明前端不依赖网关特性）。
2. 镜像内 `/usr/share/sbom/` 下 5 个文件**全部存在且非空**（`test -s`）。
3. `MANIFEST.json` 可被 `jq` 解析，且包含镜像 digest、pingap 版本、工具版本、knownGaps。
4. `syft` 扫描**导出的镜像 tar** 时，能在文件列表里看到 `/usr/share/sbom/*.json`（证明"搬运后 SBOM 仍在"）。
5. `pingap --version` 与 `MANIFEST.json` / `pingap-rust.cdx.json` 中的版本一致。

运行层面：

6. `curl -I https://<host>/` 返回全部安全头（§5），且 CSP 内容与预期**逐字符**一致。
7. `curl -I https://<host>/_astro/<hash>.js` 返回 `Cache-Control: public, max-age=31536000, immutable`。
8. `curl -I https://<host>/api/v1/healthz` 正常返回，且响应里能观察到 `X-Request-Id`。
9. 后端收到的 `X-Forwarded-For` 是真实客户端 IP（在 `/admin/audit` 里看 `ip` 字段验证），**不是**网关容器 IP。
10. 后端以 `BLOG_ENV=prod` + `BLOG_TRUSTED_PROXIES=<网关网段>` 启动成功（不配就是退出码 2）。
11. 登录 → 刷新页面 → 仍处于登录态（证明 Cookie 在同源下正常往返，没有被 `SameSite=Strict` 拦掉）。
12. 禁用 JS 时公共页面仍可阅读。
13. pingap 管理界面在生产**不可访问**（未配置或被 `ip_restriction` 限制）。

---

## 10. CI 设计

```yaml
# 关键步骤（伪代码，具体 action 版本以官方为准）
- 构建前端静态产物（需要后端可达；不可达则失败）
- 生成 L1 前端 SBOM
- 生成 L2 网关 Rust SBOM
- 构建并推送镜像（多架构时注意 SBOM 要按架构分别标注）
- syft 扫描最终镜像，与镜像内文件**逐项比对**
- grype/trivy 基于 SBOM 做漏洞扫描，按策略卡住高危
- cosign attest（可选）
- 镜像导出 tar → 再扫一次 → 断言 SBOM 文件仍在（对应验收 4）
```

**必须固化的两项检查**：

- `npm.cdx.json` / `pingap-rust.cdx.json` 的条目数**不得比上一次构建显著减少**（防止某天构建脚本静默失效，产出一个"看起来有 SBOM 其实是空的"镜像）；
- 基础镜像 digest 与 `MANIFEST.json` 记录不一致时**构建失败**（避免 SBOM 与镜像错配）。

---

## 11. 必须确认的问题

1. **"完整 SBOM"是否包含网关自身的 Rust 依赖？**
   *推荐：包含。*用"同版本 crate 源码的 `Cargo.lock`"补齐（零成本、可验证）；若你的合规要求更严，则改为用 `cargo auditable` 自建 pingap（构建时间显著增加）。

2. **SBOM 格式**：SPDX 2.3 + CycloneDX 1.6 两套都给，还是只要一套？
   *推荐两套都给*：SPDX 常用于法务/合规交付，CycloneDX 常用于漏洞扫描工具链。体积代价只有几百 KB。

3. **基础镜像是否允许按 digest 固定？**
   *推荐允许。*这是 SBOM 可复现的前提；代价是升级需要显式改 digest（我们把它做成一次有意识的变更，而不是自动跟随）。

4. **TLS 在哪里终止**：云负载均衡终止（容器只监听 80，不加 HSTS），还是 pingap 自己终止（监听 443，加 HSTS + ACME/自有证书）？

5. **是否启用 pingap 的 Web 管理界面**？*推荐生产关闭*，只在内网按需开启。

6. **是否需要把已发布的镜像再叠加一层"仅含 SBOM 的 launcher 层"**，以便不重建镜像就能追加 SBOM？
   *推荐不需要*：当前方案已经让 SBOM 与镜像天然同源，追加层反而会让两者不同步。
