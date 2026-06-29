# OPCbase

OPCbase 的产品北极星：

> 让一个人用 AI 做产品时，不再被工程底座拖住。

这个仓库用于沉淀 OPCbase 的产品、技术、项目和商业规划。OPCbase 不是一个简单的 Supabase 封装，也不是只会生成页面的 AI 建站工具。它的目标是成为面向 OPC 工作者和 AI 原生开发者的应用基础能力 SDK 与运行平台，统一提供登录、数据管理、权限、文件、服务端函数、版本管理、发布、回滚、多端交付等能力。

## 为什么做

AI 已经显著降低了代码生成门槛，但真正把一个产品跑起来，仍然会被下面这些工程底座问题卡住：

- 登录、账号、会话、微信/邮箱/手机号等身份接入
- 数据库建模、迁移、索引、权限、备份和数据安全
- 服务端接口、并发、幂等、任务重试、Webhook 和支付回调
- 代码托管、版本控制、预览环境、生产发布和回滚
- Web、H5、小程序、App 多端一致性
- 日志、监控、用量、错误追踪和运维可见性

OPCbase 要解决的不是“AI 能不能写代码”，而是“AI 生成的产品能不能被一个人持续维护、上线和运营”。

## 产品定位

OPCbase 是一个 App Foundation SDK / Runtime：

- 对上：面向 OPC 工作者、AI 产品构建者、独立开发者、小团队。
- 对中：提供统一的 App Spec、SDK、CLI、本地工具客户端、控制台和模板体系。
- 对下：通过 Provider Adapter 接入 Supabase、Postgres、Cloudflare、Firebase、自建服务等底层。

第一阶段以 Supabase 作为首个底座，但 OPCbase 本身保持 provider-agnostic。

## 文档导航

- [产品需求文档 PRD](./docs/PRD.md)
- [一期交付范围](./docs/PHASE_1_SCOPE.md)
- [项目规划](./docs/PROJECT_PLAN.md)
- [技术架构设计](./docs/TECHNICAL_ARCHITECTURE.md)
- [本地与云端协同方案](./docs/LOCAL_CLOUD_COLLABORATION.md)
- [商业计划书](./docs/BUSINESS_PLAN.md)
- [外部背景与参考](./docs/RESEARCH_NOTES.md)

## 一期目标

一期不追求做成完整的 AI 应用平台，而是打通最小可信闭环：

1. 用户用 App Spec 定义一个业务应用。
2. OPCbase 生成 Supabase 数据库 schema、migration、RLS 权限和基础配置。
3. Web SDK 可以完成登录、CRUD、文件上传。
4. 本地 CLI/工具客户端可以初始化、生成代码、运行文件 IO、预览、迁移、发布和回滚。
5. 生成一个可运行的 PC Web 管理后台模板。
6. 支持邮箱登录，并预留微信登录适配接口。

一期成功的标志：一个人可以用 OPCbase 在 1 天内搭出并上线一个带登录、数据库、权限和后台管理的真实小应用。

## 核心原则

- App Spec 优先：AI 先产出结构化应用规格，再生成代码和底层资源。
- Local-first：代码生成、文件读写、依赖安装、测试、Git diff 等高频 IO 操作默认在本地完成，云端做控制面和协同面。
- 底层可替换：Supabase 是第一个 adapter，不是唯一选择。
- 生产可用优先：版本、迁移、权限、发布、回滚比炫酷生成更重要。
- 面向 OPC 的抽象：用户理解的是客户、订单、预约、文章、权限、发布，不应该被迫理解 JWT、RLS、migration、CI/CD 的全部细节。
- AI 友好：所有核心能力都应该可以被 AI 读取、修改、diff、验证和解释。

## 建议仓库形态

后续代码可以采用 monorepo：

```txt
opcbase/
  apps/
    console/
    playground/
  packages/
    core/
    client/
    server/
    cli/
    local-agent/
    adapter-supabase/
    codegen/
    auth/
    permissions/
  templates/
    next-web/
    admin-dashboard/
    h5/
    miniapp/
  examples/
    booking-app/
    crm/
    content-app/
  docs/
```

当前仓库先沉淀方向、规划和产品设计，再进入工程实现。
