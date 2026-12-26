# blog-rs 文档

> **blog-rs 采用源码可用（Source Available）许可证，不是开源软件。**
> 项目采用 [MIT + NO CLAUDE 许可证（MITNC-1.0）](LICENSE)。第 2 条明确排除 Anthropic 及其关联方，因此不符合 [OSI 开源定义第 5 条](https://opensource.org/osd)。第三方组件和素材保留各自的许可证。

## 开发与部署

- [应用仓库](https://github.com/blog-rs/blog-rs)提供 Docker Compose 配置和开发环境说明。前端启动命令见[前端开发说明](https://github.com/blog-rs/blog-rs/blob/dev/frontend/README.md)。
- [API 说明](https://github.com/blog-rs/blog-rs/blob/dev/backend/docs/API.md)与 [OpenAPI 契约](https://github.com/blog-rs/blog-rs/blob/dev/backend/openapi.json)随应用源码维护。接口变更时，在应用仓库按[协作指南](https://github.com/blog-rs/blog-rs/blob/dev/AGENTS.md)更新前端副本。
- [Helm 部署说明](https://github.com/blog-rs/helm-charts/blob/dev/charts/blog/README.md)涵盖镜像、集群入口、初始化和验证。

## 架构与开发约定

| 组件 | 设计 | 开发提示词 |
| --- | --- | --- |
| Rust / Axum 后端 | [数据模型与权限](backend/DESIGN.md) | [后端](backend/blog-backend-ai-prompt.md) |
| Astro / Vue 前端 | [路由、渲染与性能](frontend/frontend-design.md) | [前端](frontend/frontend-ai-prompt.md) |
| Pingora 网关 | [同源代理与镜像](frontend/gateway-design.md) | [网关](frontend/gateway-ai-prompt.md) |

设计稿保留了早期方案。当前实现请以各文档开头的现状说明和对应版本的源码为准。

## 历史记录

[代码分析与测试报告](code-analysis-report.md)和[修复记录](fix-proposals.md)记录拆分前的项目状态。文中的测试结果仅适用于当时的版本。
