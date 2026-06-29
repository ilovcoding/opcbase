# OPCbase 一期交付范围

## 1. 一期目标

一期目标是打通 OPCbase 的最小可信产品闭环：

> 一个 OPC 工作者可以基于 App Spec，用 OPCbase 在本地创建一个带登录、数据库、权限、文件上传和 Web 管理后台的应用，并可以生成 migration、运行、预览和发布。

一期不追求覆盖全部多端和完整商业平台，重点证明 OPCbase 的核心假设：

- App Spec 可以成为 AI 产品生成的稳定中间层。
- Supabase Adapter 可以把 App Spec 编译成可用的后端资源。
- SDK 可以屏蔽底层工程复杂度。
- CLI 可以让版本、迁移和发布流程可控。
- 本地工具客户端可以承接高频文件 IO、依赖安装、测试、构建和 Git diff，云端只做任务、协同、版本和发布控制面。

## 2. 一期用户故事

### 2.1 预约管理应用

作为一个独立服务提供者，我想创建一个预约管理系统，用来管理客户、预约时间和预约状态。

我需要：

- 邮箱登录后台。
- 客户表。
- 预约表。
- 只有登录用户能访问自己的数据。
- 后台列表、详情、创建和编辑。
- 可以上传客户头像或附件。
- 可以本地开发和预览。

### 2.2 小型 CRM

作为一个一人销售工作室，我想管理客户、跟进记录和客户等级。

我需要：

- 客户 CRUD。
- 跟进记录 CRUD。
- 按客户等级筛选。
- 基础权限隔离。
- 自动生成数据库表和索引。

### 2.3 内容管理后台

作为一个内容创作者，我想管理文章、分类、封面图和发布状态。

我需要：

- 文章 CRUD。
- 分类关系。
- 封面图上传。
- 草稿/发布状态。
- 管理后台模板。

## 3. 一期必须交付

### 3.1 `@opc/core`

交付内容：

- App Spec 类型定义。
- model、field、relation、auth、permission、storage 的基础 schema。
- App Spec validator。
- App Spec diff 的基础结构。

验收标准：

- 可以定义至少 3 个示例应用。
- 非法字段类型、重复 model、缺失 relation 目标可以被校验出来。
- TypeScript 类型可以给开发者和 AI 明确提示。

### 3.2 `@opc/adapter-supabase`

交付内容：

- 将 App Spec model 编译为 Postgres migration。
- 将 permission 编译为基础 RLS policy。
- 将 storage 编译为 Supabase bucket 配置说明或 SQL。
- 生成 Supabase client 配置。

一期支持字段类型：

- string
- text
- number
- boolean
- datetime
- enum
- json
- image
- relation

一期支持 relation：

- one-to-many
- many-to-one

一期暂不支持：

- many-to-many 自动中间表。
- 复杂唯一约束组合。
- 多 schema。
- 数据库函数自动生成。

验收标准：

- 预约应用可以生成可执行 migration。
- CRM 应用可以生成客户和跟进记录表。
- 内容应用可以生成文章、分类和封面图字段。
- migration 可重复生成且结果稳定。

### 3.3 Auth Kit v0.1

交付内容：

- 邮箱密码登录。
- 当前用户获取。
- 登出。
- profile 表生成。
- 微信登录接口设计文档和占位 adapter。

验收标准：

- Web 模板可以完成邮箱注册、登录、退出。
- 浏览器端不会暴露 service role key。
- 自托管 Supabase 和云 Supabase 均有配置路径。

### 3.4 Data Kit v0.1

交付内容：

- `create`
- `update`
- `delete`
- `get`
- `list`
- 分页、排序、简单过滤。

示例：

```ts
const opc = createOpcClient()

await opc.data.customer.create({
  name: 'Alice',
  phone: '13800000000',
})

const result = await opc.data.customer.list({
  page: 1,
  pageSize: 20,
  orderBy: 'created_at',
})
```

验收标准：

- 示例应用所有 CRUD 使用 OPCbase SDK，而不是直接调用 Supabase SDK。
- SDK 错误消息能提示 model、字段和底层 provider 错误。

### 3.5 Permission Kit v0.1

交付内容：

- 默认用户私有数据策略。
- owner/admin/member 角色模型。
- RLS policy 生成。
- 权限测试模板。

验收标准：

- 用户 A 不能读取用户 B 的私有数据。
- 未登录用户默认不能访问私有表。
- 管理员权限策略可通过测试验证。

### 3.6 Storage Kit v0.1

交付内容：

- 图片上传。
- 文件 URL 获取。
- 私有 bucket 与公开 bucket 的基础配置。

验收标准：

- 内容管理示例可以上传封面图。
- 上传接口走 OPCbase SDK。

### 3.7 CLI v0.1

一期命令：

```bash
opc init
opc dev
opc generate
opc migrate
opc doctor
```

命令说明：

- `opc init`：初始化项目，选择模板和 provider。
- `opc dev`：启动本地开发。
- `opc generate`：从 App Spec 生成 migration、SDK 类型和模板代码。
- `opc migrate`：应用数据库变更。
- `opc doctor`：检查环境变量、Supabase 连接、migration 状态。

验收标准：

- 新用户可以跟随 README 在 30 分钟内跑起 demo。
- `opc doctor` 能发现缺少 Supabase URL、anon key、service role key 等配置。

### 3.8 Local Tool Client v0.1

一期先不做完整桌面客户端，先以 CLI + local daemon 的形式验证本地/云端协同。

交付内容：

- 本地工作区识别。
- 本地任务执行协议草案。
- 本地文件修改、代码生成、测试、构建统一入口。
- 与云端 Console 的 project link 设计。
- release manifest 本地生成。
- Git diff 和 commit 前检查。

一期命令草案：

```bash
opc local start
opc local link
opc local status
opc local run <task-id>
```

验收标准：

- 所有代码生成和文件修改默认发生在本地。
- 云端任务只能以结构化 task 形式下发，不能直接执行任意 shell。
- 本地客户端可以输出 task 执行日志、diff 和 release manifest。
- 方案文档明确云端不默认保存完整代码仓库。

### 3.9 Web 模板 v0.1

交付内容：

- Next.js Web 管理后台模板。
- 登录页。
- 首页。
- 自动生成 CRUD 页面。
- 表单组件。
- 列表组件。
- 文件上传组件。

验收标准：

- 预约、CRM、内容管理 3 个示例都能基于同一模板跑通。
- 页面代码可读，可被 AI 修改。

### 3.10 示例应用

必须完成：

- `examples/booking-app`
- `examples/crm`
- `examples/content-app`

每个示例包含：

- App Spec。
- 生成后的 migration。
- 运行说明。
- 截图或 demo 路径。

## 4. 一期明确不做

- 完整云端 Console。
- 完整桌面客户端。
- 可视化拖拽搭建器。
- 多 provider。
- 小程序正式发布。
- 原生 App。
- 完整支付闭环。
- 企业级 SSO。
- 审计日志中心。
- 自动扩容和复杂运维。
- 完整模板市场。

## 5. 一期推荐技术栈

### 5.1 Monorepo

- pnpm
- Turborepo
- TypeScript

### 5.2 SDK

- TypeScript
- Zod
- tsup 或 tsdown
- Vitest

### 5.3 Web 模板

- Next.js
- React
- Tailwind CSS
- shadcn/ui 或自研轻量组件层
- TanStack Query

### 5.4 Provider

- Supabase
- Supabase CLI
- Postgres
- RLS
- Storage

### 5.5 CLI

- Node.js
- commander 或 cac
- prompts
- execa
- consola

## 6. 时间规划

### 第 1 到 2 周：基础设计

- 确定 App Spec v0.1。
- 搭建 monorepo。
- 完成 package 边界。
- 写出 3 个示例应用 spec。

产出：

- `packages/core`
- App Spec validator
- 示例 spec

### 第 3 到 4 周：Supabase Adapter

- model -> SQL migration。
- relation -> foreign key。
- enum -> enum/check 方案。
- RLS 基础策略。

产出：

- `packages/adapter-supabase`
- migration generator
- RLS generator

### 第 5 到 6 周：SDK 与 Auth

- client 初始化。
- 邮箱登录。
- 当前用户。
- CRUD SDK。
- 错误处理。

产出：

- `packages/client`
- `packages/auth`
- Data Kit v0.1

### 第 7 到 8 周：CLI

- `opc init`
- `opc generate`
- `opc migrate`
- `opc doctor`
- local daemon 原型。
- 本地/云端任务协议草案。

产出：

- `packages/cli`
- `packages/local-agent`
- 本地 demo 可跑通

### 第 9 到 10 周：Web 模板

- 登录页。
- CRUD 页面生成。
- 文件上传。
- 示例应用接入。

产出：

- `templates/next-web`
- `examples/booking-app`
- `examples/crm`
- `examples/content-app`

### 第 11 到 12 周：稳定性与发布

- 测试补齐。
- README 和教程。
- 录制 demo。
- 整理 v0.1 release。

产出：

- v0.1 alpha
- Demo 文档
- 第一批种子用户试用包

## 7. 一期验收清单

- [ ] 新用户可以执行 `opc init` 创建项目。
- [ ] 示例 App Spec 可以通过校验。
- [ ] 可以生成 Supabase migration。
- [ ] 可以应用 migration 到本地 Supabase。
- [ ] 邮箱注册登录可用。
- [ ] CRUD SDK 可用。
- [ ] 用户私有数据 RLS 生效。
- [ ] 图片上传可用。
- [ ] Web 管理后台可运行。
- [ ] 至少 3 个示例应用可运行。
- [ ] `opc doctor` 能发现关键配置问题。
- [ ] local daemon 原型可以在本地执行结构化任务并生成 diff。
- [ ] 文档明确本地执行层和云端控制面的边界。
- [ ] README 能让种子用户独立跑通。

## 8. 一期关键决策

### 8.1 不直接 fork Supabase

OPCbase 应独立建仓，Supabase 只是第一个 provider。这样可以避免战略上被底层平台绑定，也利于未来支持其他 provider。

### 8.2 不一开始做完整可视化搭建器

可视化搭建成本高，且容易把产品变成传统低代码。OPCbase 一期更应该服务 AI 和开发者，用 App Spec + CLI + SDK 打通底层闭环。

### 8.3 先 Web 后多端

PC Web 管理后台是最多 OPC 应用的基础形态。H5、小程序、App 放到后续阶段。

## 9. 一期失败信号

- 用户仍然需要直接读 Supabase 文档才能完成常见 CRUD。
- AI 修改 App Spec 后生成结果不可预测。
- RLS 策略经常出错。
- CLI 错误无法定位。
- 示例应用无法复用到真实业务。

## 10. 一期成功信号

- 用户能用一句业务描述，在 AI 帮助下生成 App Spec 并跑起应用。
- 用户不需要理解 RLS 细节，也能得到默认安全的数据隔离。
- 数据库变更可以被审查、提交和回滚。
- 示例应用能被真实用户改造成自己的产品。
