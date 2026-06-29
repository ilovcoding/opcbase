# OPCbase 产品需求文档 PRD

## 1. 产品概述

### 1.1 产品名称

OPCbase

### 1.2 产品一句话

让一个人用 AI 做产品时，不再被工程底座拖住。

### 1.3 产品定义

OPCbase 是面向 OPC 工作者、AI 原生开发者、独立开发者和小团队的应用基础能力 SDK 与运行平台。它通过统一的 App Spec、SDK、CLI、控制台和 Provider Adapter，把登录、数据、权限、文件、服务端函数、版本管理、发布、回滚和多端交付抽象为稳定的产品能力。

### 1.4 第一底座

一期以 Supabase 为首个底层 provider，复用 Supabase Auth、Postgres、RLS、Storage、Edge Functions、Realtime 等能力。但 OPCbase 的核心模型不绑定 Supabase，后续可以接入其他 provider。

## 2. 背景与问题

### 2.1 时代背景

AI 编程工具让单人开发能力快速提升。一个人可以通过 AI 生成页面、组件、接口和脚本，但从 demo 到可长期运营的产品，中间仍然有大量工程底座工作。

百度秒哒、飞书妙搭等产品已经证明“自然语言生成应用”有明确市场需求。它们降低了非专业开发者搭建系统的门槛，但 OPCbase 的机会不只是做应用生成，而是提供可以被 AI 和开发者共同使用的工程底座 SDK。

### 2.2 目标用户的核心痛点

OPC 工作者通常不是没有想法，也不是完全不会写代码，而是缺少稳定的工程化底座：

- 登录接入复杂，微信、小程序、邮箱、手机号、企业身份各有差异。
- 数据库变更缺少规范，AI 频繁改表容易导致数据丢失或线上故障。
- 权限体系难以设计，RLS、RBAC、多租户、组织权限容易出错。
- 服务端逻辑不稳定，支付回调、Webhook、异步任务、并发更新缺少标准处理。
- 代码版本和数据库版本脱节，无法可靠回滚。
- 云端执行代码生成和文件修改会产生大量磁盘 IO、依赖安装、构建缓存和测试开销，成本高且延迟大。
- 多端应用重复开发，Web、H5、小程序、App 的能力模型不统一。
- AI 生成代码可读但不可治理，后续维护成本高。

### 2.3 现有方案不足

| 方案类型 | 优点 | 不足 |
| --- | --- | --- |
| AI IDE / 代码助手 | 生成代码快，灵活度高 | 工程底座仍需用户自己处理 |
| AI 建站/应用生成平台 | 上手快，可快速预览 | 底层可控性、版本治理、数据治理有限 |
| Supabase/Firebase/BaaS | 后端能力成熟 | 面向开发者，不直接解决 AI 产品生产流程 |
| 低代码/aPaaS | 内置数据和流程能力 | 代码开放性、多端自由度、AI 友好程度有限 |

OPCbase 的差异点是：以 SDK 和 App Spec 为核心，把工程底座产品化，同时保持底层开放和可迁移。

同时，OPCbase 不应把所有代码操作都放到云端。代码生成、文件修改、依赖安装、测试、构建和 Git diff 都是高频本地 IO 操作。如果全部在云端执行，会显著增加服务器磁盘 IO、缓存、隔离和成本压力。因此 OPCbase 需要 local-first 的本地工具客户端：云端负责账号、协同、任务、版本和发布控制，本地负责代码数据面执行。

## 3. 目标用户

### 3.1 核心用户

1. OPC 工作者
   - 一个人完成产品定义、开发、运营和商业化。
   - 希望用 AI 提升开发效率，但不想被底层工程拖慢。

2. AI 原生开发者
   - 已经用 Cursor、Codex、Claude Code、v0 等工具开发。
   - 需要一个可被 AI 理解和操作的稳定后端/工程底座。

3. 小型软件工作室
   - 2 到 10 人团队。
   - 高频交付 CRM、预约、电商、内容、会员、内部系统等项目。

4. 企业内部创新团队
   - 快速构建内部工具、运营后台、数据看板。
   - 需要权限、审计、数据安全和发布治理。

### 3.2 早期种子用户画像

- 熟悉基本前端或 AI 编程。
- 愿意用 CLI、SDK 和模板。
- 痛点是“能做 demo，但上线和持续维护困难”。
- 愿意为了省掉登录、数据库、权限、发布、回滚等工程工作付费。

## 4. 产品目标

### 4.1 长期目标

成为 AI 时代 OPC 工作者的应用操作系统，让一个人可以稳定地创建、发布和运营软件产品。

### 4.2 一期目标

打通“App Spec -> Supabase 底座 -> Web 应用 -> 登录 -> 数据 CRUD -> 权限 -> 发布/回滚”的最小闭环。

### 4.3 成功指标

一期产品指标：

- 1 小时内完成本地初始化和第一个应用启动。
- 1 天内完成一个可上线的业务应用 MVP。
- App Spec 生成数据库 migration 的成功率达到 90% 以上。
- 自动生成的基础 RLS 权限通过测试用例覆盖。
- CLI 支持至少 3 个核心命令：`init`、`dev`、`migrate`。
- 至少完成 3 个示例应用：预约、CRM、内容管理。

中期产品指标：

- 30 日留存超过 25%。
- 每个活跃用户平均创建 2 个以上应用。
- 生产发布成功率超过 95%。
- 数据库迁移失败可回滚比例达到 100%。

## 5. 产品原则

### 5.1 App Spec 是源代码之一

OPCbase 不应该只保存生成后的代码。App Spec 是产品意图、数据模型、权限、页面和部署配置的结构化表达。AI 修改应用时，应优先修改 App Spec，再编译到底层实现。

### 5.2 生产治理优先于炫酷生成

生成一个页面很容易，长期运营一个产品很难。OPCbase 的优先级是：

1. 数据安全
2. 权限正确
3. 迁移可追踪
4. 发布可回滚
5. 代码可理解
6. 多端可扩展

### 5.3 Provider 可替换

第一阶段支持 Supabase，但核心抽象不能直接暴露为 Supabase API 的简单重命名。OPCbase 需要有自己的 identity、data、permission、storage、workflow 和 deployment 模型。

### 5.4 AI 可操作

每个资源都应该有稳定的结构化描述、diff、校验规则和错误解释，便于 AI 参与生成、修改和修复。

### 5.5 本地优先，云端协同

代码工作区默认在用户本地。云端 Console 不直接承担大规模文件 IO，不长期持有完整代码工作区。云端只下发任务、保存 App Spec 快照、版本元数据、发布记录和必要 artifact。本地工具客户端负责执行文件读写、代码生成、包管理、测试、构建、Git commit 和本地预览。

## 6. 核心产品模块

### 6.1 App Spec

App Spec 是 OPCbase 的统一应用描述。

包含：

- 应用基本信息：名称、描述、环境、域名。
- 身份模型：登录方式、用户 profile、组织、角色。
- 数据模型：实体、字段、关系、索引、约束。
- 权限模型：角色、资源、动作、行级条件。
- 文件模型：bucket、文件类型、访问策略。
- 服务端函数：触发方式、输入输出、幂等策略。
- 页面模型：列表、表单、详情、仪表盘。
- 集成模型：微信、支付、邮件、短信、Webhook。
- 部署模型：环境、版本、发布策略、回滚点。

示意：

```ts
defineApp({
  name: 'booking-crm',
  auth: {
    providers: ['email', 'wechat'],
    profile: {
      fields: {
        nickname: 'string',
        avatarUrl: 'image',
      },
    },
  },
  models: {
    customer: {
      fields: {
        name: 'string',
        phone: 'string',
        level: { type: 'enum', values: ['normal', 'vip'] },
      },
    },
    booking: {
      fields: {
        customerId: { type: 'relation', model: 'customer' },
        startAt: 'datetime',
        status: { type: 'enum', values: ['pending', 'confirmed', 'done'] },
      },
    },
  },
})
```

### 6.2 Auth Kit

目标：统一登录和用户身份模型。

一期能力：

- 邮箱密码登录。
- Magic Link 预留。
- 微信登录 adapter 设计。
- 用户 profile 表生成。
- session 获取和刷新。
- 前端 SDK 登录状态 hooks。

后续能力：

- 微信网页 OAuth。
- 微信小程序 `code2session`。
- 手机号验证码。
- 企业微信、飞书、钉钉。
- 多账号绑定。
- 组织成员邀请。

### 6.3 Data Kit

目标：让用户用业务实体操作数据，而不是直接面对表、SQL 和 RLS。

一期能力：

- model 定义。
- 字段类型。
- relation 定义。
- migration 生成。
- 基础 CRUD SDK。
- 查询过滤、分页、排序。
- 数据校验 schema。

示例：

```ts
await opc.data.customer.create({ name: 'Alice', phone: '13800000000' })
const customers = await opc.data.customer.list({ page: 1, pageSize: 20 })
```

### 6.4 Permission Kit

目标：把角色权限映射到底层 provider 的权限系统。

一期能力：

- owner/member/admin 三种默认角色。
- resource-action 权限模型。
- 基础 RLS 策略生成。
- 用户只能访问自己的数据。
- 管理员可访问组织内数据。

后续能力：

- RBAC + ABAC。
- 多租户组织权限。
- 字段级权限。
- 审计日志。
- 权限模拟器。

### 6.5 Storage Kit

目标：统一文件上传、访问、权限和转换。

一期能力：

- 图片 bucket。
- 私有/公开访问策略。
- 文件上传 SDK。
- 文件元数据记录。

后续能力：

- 图片处理。
- 大文件分片上传。
- CDN。
- 文件病毒扫描。
- 多 provider 存储适配。

### 6.6 Function Kit

目标：统一服务端逻辑。

一期能力：

- 定义 server function。
- 生成 Supabase Edge Function 模板。
- 支持 HTTP 触发。
- 内置鉴权上下文。

后续能力：

- Webhook。
- 定时任务。
- 队列任务。
- 幂等 key。
- 重试和死信队列。
- 支付回调模板。

### 6.7 Version Kit

目标：绑定 App Spec、代码、数据库 migration 和发布版本。

一期能力：

- 本地版本记录。
- migration 文件生成。
- preview 环境概念。
- release manifest。
- 手动回滚到上一版本。

后续能力：

- Git 自动 commit。
- 版本 diff 可视化。
- 数据库变更影响分析。
- 灰度发布。
- 自动回滚。

### 6.8 CLI

一期命令：

```bash
opc init
opc dev
opc db diff
opc db migrate
opc generate
opc deploy preview
opc rollback
```

一期可以先实现最小子集：

```bash
opc init
opc dev
opc migrate
```

### 6.9 Local Tool Client

Local Tool Client 是 OPCbase 的本地执行层，可以先以 CLI + local daemon 形态出现，后续演进为桌面客户端。

职责：

- 管理本地工作区。
- 执行代码生成和文件修改。
- 安装依赖、启动 dev server、运行测试和构建。
- 生成 Git diff、commit、release manifest。
- 与云端 Console 建立安全连接，接收 AI 任务和发布指令。
- 在用户确认后上传必要的 App Spec、diff、构建产物或发布元数据。

不做：

- 不把完整本地仓库默认同步到云端。
- 不允许云端无确认执行任意 shell 命令。
- 不把本地密钥上传到云端。

### 6.10 Console

一期可以不做完整 Console，但需要预留控制台方向。

未来 Console 包含：

- 应用列表。
- App Spec 编辑器。
- 数据模型管理。
- 权限可视化。
- 环境变量。
- 发布记录。
- 日志和监控。
- AI 修改记录。

## 7. 用户核心流程

### 7.1 从零创建应用

1. 用户执行 `opc init booking-crm`。
2. 选择底座：Supabase。
3. 选择模板：管理后台。
4. 编辑 `opc.app.ts` 或由 AI 生成 App Spec。
5. 执行 `opc generate`。
6. 执行 `opc migrate` 生成并应用数据库变更。
7. 执行 `opc dev` 启动本地应用。
8. 登录并操作业务数据。
9. 执行 `opc deploy preview`。

### 7.2 本地与云端协同

1. 用户在云端 Console 或 AI 对话里提出需求。
2. 云端生成计划和结构化任务，不直接修改云端文件系统。
3. 本地工具客户端拉取任务或通过 WebSocket 接收任务。
4. 本地客户端在本地工作区修改 App Spec、生成代码、运行测试并生成 diff。
5. 用户在本地或 Console 审查 diff。
6. 用户确认后，本地客户端提交 Git commit，并同步 release manifest 到云端。
7. 云端负责发布编排、版本记录、团队协同和账单。

### 7.3 AI 修改应用

1. 用户说：“给客户增加会员等级和最近跟进时间。”
2. AI 修改 App Spec。
3. OPCbase 生成 migration diff。
4. 用户确认数据库变更。
5. 生成前端表单和列表变更。
6. 创建新版本。
7. 发布到 preview。

### 7.4 发布和回滚

1. 用户点击发布或执行 CLI 发布。
2. OPCbase 记录 release manifest。
3. 绑定代码版本、App Spec 版本、migration 版本。
4. 发布失败时回滚。
5. 发布成功后可恢复到历史版本。

## 8. 一期功能范围

一期必须完成：

- App Spec v0.1。
- Supabase Adapter v0.1。
- 邮箱登录。
- 基础数据模型与 migration。
- 基础 RLS。
- Web SDK CRUD。
- Storage 图片上传。
- CLI 初始化、本地运行、迁移。
- Local Tool Client v0.1：以 CLI + local daemon 形式完成本地代码操作和云端任务同步协议设计。
- Next.js 管理后台模板。
- 预约/CRM 示例应用。

一期不做：

- 完整云控制台。
- 完整桌面客户端。
- 多 provider。
- 原生 App。
- 完整小程序发布。
- 复杂可视化拖拽搭建。
- 完整支付系统。
- 企业级审计和合规。

## 9. 非功能需求

### 9.1 安全

- 默认私有数据不可跨用户访问。
- RLS 生成必须有测试。
- service role key 不暴露到浏览器。
- 所有 migration 可追踪。

### 9.2 可维护性

- App Spec 有版本号。
- 代码生成结果可重复。
- CLI 输出清晰错误。
- adapter 具备单元测试。

### 9.3 可扩展性

- provider adapter 接口稳定。
- Auth、Data、Storage、Function 模块可独立演进。
- 多端模板不直接依赖 Supabase SDK，而依赖 OPCbase client。

### 9.4 AI 友好

- 所有生成文件带来源标识。
- 支持 dry run。
- 支持 diff。
- 支持 schema validate。

## 10. 风险与对策

| 风险 | 影响 | 对策 |
| --- | --- | --- |
| 抽象过大，迟迟不能落地 | MVP 延迟 | 一期只支持 Supabase + Web + 邮箱登录 |
| AI 修改数据库导致破坏性变更 | 数据丢失 | migration dry run、危险变更确认、备份提示 |
| RLS 自动生成不安全 | 数据泄露 | 权限模板、测试生成、默认拒绝 |
| 云端承担大量代码 IO | 成本高、延迟大、隔离复杂 | local-first，本地客户端执行代码操作，云端只做控制面 |
| 多端目标过早 | 资源分散 | 一期只做 PC Web，H5/小程序进入二期 |
| SDK 变成薄封装 | 价值不足 | 坚持 App Spec、版本、权限、迁移和发布治理 |

## 11. 版本路线

### v0.1

开发者可在本地通过 CLI 和 Supabase 创建一个带登录、CRUD、权限的 Web 应用。

### v0.2

支持微信登录、组织、多角色、文件管理、release manifest、本地工具客户端与云端 Console 的协同。

### v0.3

支持云端 Console、preview 发布、版本 diff、应用模板市场。

### v1.0

形成稳定 SDK、CLI、Console、Supabase Adapter 和 Web/H5/小程序多端交付能力。
