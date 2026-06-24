# OPCbase 技术架构设计

## 1. 架构目标

OPCbase 的技术架构要同时满足四件事：

1. 面向 AI 友好：结构化、可 diff、可验证、可解释。
2. 面向开发者友好：SDK 简洁，CLI 清晰，生成代码可读。
3. 面向生产友好：数据库迁移、权限、发布和回滚可治理。
4. 面向未来开放：底层 provider 可替换，不锁死在 Supabase。

## 2. 总体架构

```mermaid
flowchart TD
  User["OPC 用户 / AI Agent"] --> Spec["App Spec"]
  Spec --> Core["@opc/core"]
  Core --> Codegen["@opc/codegen"]
  Core --> Adapter["Provider Adapter"]

  Codegen --> Web["Web Template"]
  Codegen --> Types["Typed SDK Types"]
  Codegen --> Functions["Server Functions"]

  Adapter --> Supabase["@opc/adapter-supabase"]
  Supabase --> Auth["Supabase Auth"]
  Supabase --> DB["Postgres + RLS"]
  Supabase --> Storage["Supabase Storage"]
  Supabase --> Edge["Edge Functions"]

  Web --> Client["@opc/client"]
  Functions --> Server["@opc/server"]
  Client --> Runtime["OPC Runtime API"]
  Server --> Runtime
  Runtime --> Supabase
```

## 3. 核心概念

### 3.1 App Spec

App Spec 是应用的结构化源描述，包含：

- identity
- data model
- permissions
- storage
- server functions
- pages
- integrations
- deployment

它既服务 AI，也服务代码生成和版本治理。

### 3.2 Provider Adapter

Provider Adapter 把 OPCbase 的通用能力翻译为具体底层能力。

Supabase Adapter 示例：

| OPCbase 能力 | Supabase 映射 |
| --- | --- |
| identity.email | Supabase Auth email |
| model | Postgres table |
| relation | foreign key |
| permission | RLS policy |
| storage.bucket | Supabase Storage bucket |
| server function | Edge Function |
| realtime | Supabase Realtime channel |

### 3.3 Runtime API

Runtime API 是业务应用调用的稳定接口。业务代码不应该到处直接调用 Supabase SDK，而应该优先依赖 OPCbase SDK。

```ts
const opc = createOpcClient()

await opc.auth.signInWithEmail({ email, password })
await opc.data.customer.create({ name: 'Alice' })
await opc.storage.image.upload(file)
```

## 4. 分层设计

### 4.1 产品层

面向用户：

- Console。
- CLI。
- Templates。
- Examples。

### 4.2 应用描述层

面向 AI 和开发者：

- App Spec。
- schema validator。
- spec diff。
- spec compiler。

### 4.3 能力抽象层

面向 SDK：

- Auth Kit。
- Data Kit。
- Permission Kit。
- Storage Kit。
- Function Kit。
- Version Kit。

### 4.4 Provider 层

面向底层实现：

- Supabase Adapter。
- Future: Cloudflare Adapter。
- Future: Firebase Adapter。
- Future: Postgres Adapter。

### 4.5 运行层

面向真实应用：

- Web runtime。
- Server runtime。
- Edge function runtime。
- CLI runtime。

## 5. App Spec v0.1 草案

```ts
export type OpcAppSpec = {
  version: '0.1'
  app: {
    id: string
    name: string
    description?: string
  }
  auth?: AuthSpec
  models: Record<string, ModelSpec>
  permissions?: PermissionSpec
  storage?: StorageSpec
  functions?: Record<string, FunctionSpec>
}
```

### 5.1 ModelSpec

```ts
export type ModelSpec = {
  displayName?: string
  fields: Record<string, FieldSpec>
  indexes?: IndexSpec[]
  ownership?: 'user' | 'organization' | 'public'
}
```

### 5.2 FieldSpec

```ts
export type FieldSpec =
  | { type: 'string'; required?: boolean; unique?: boolean }
  | { type: 'text'; required?: boolean }
  | { type: 'number'; required?: boolean }
  | { type: 'boolean'; required?: boolean; default?: boolean }
  | { type: 'datetime'; required?: boolean }
  | { type: 'enum'; values: string[]; required?: boolean }
  | { type: 'json'; required?: boolean }
  | { type: 'image'; required?: boolean }
  | { type: 'relation'; model: string; required?: boolean }
```

### 5.3 PermissionSpec

```ts
export type PermissionSpec = {
  default: 'deny' | 'allow'
  roles: Record<string, RoleSpec>
}

export type RoleSpec = {
  can: Array<{
    action: 'create' | 'read' | 'update' | 'delete'
    resource: string
    where?: 'own' | 'organization' | 'public'
  }>
}
```

## 6. Supabase Adapter 设计

### 6.1 编译流程

```txt
App Spec
  -> validate
  -> normalize
  -> build resource graph
  -> generate SQL migration
  -> generate RLS policies
  -> generate storage policies
  -> generate typed client
  -> generate release manifest
```

### 6.2 表结构约定

默认字段：

- `id uuid primary key default gen_random_uuid()`
- `created_at timestamptz default now()`
- `updated_at timestamptz default now()`
- `created_by uuid references auth.users(id)`
- `organization_id uuid nullable`

ownership 为 `user` 时默认生成 `created_by` 权限策略。

### 6.3 RLS 策略约定

默认：

- enable row level security。
- 未声明权限则拒绝。
- 用户私有表只允许 owner 访问。

示例：

```sql
alter table public.customer enable row level security;

create policy "customer_select_own"
on public.customer
for select
to authenticated
using (created_by = auth.uid());
```

### 6.4 migration 命名

```txt
supabase/migrations/
  202606240001_opcbase_initial.sql
  202606240002_add_customer_level.sql
```

### 6.5 危险变更识别

需要识别：

- drop table。
- drop column。
- field type narrowing。
- enum value remove。
- relation required change。

危险变更默认只输出计划，不自动执行。

## 7. SDK 设计

### 7.1 Client SDK

```ts
const opc = createOpcClient({
  appId: 'booking-crm',
  provider: 'supabase',
})
```

模块：

- `opc.auth`
- `opc.data`
- `opc.storage`
- `opc.realtime`

### 7.2 Server SDK

```ts
export default defineOpcFunction('payment.callback', async (ctx) => {
  const { db, body, logger } = ctx
  logger.info('payment callback received')
  await db.order.update(body.orderId, { status: 'paid' })
})
```

上下文包含：

- current user。
- service client。
- typed db。
- env。
- logger。
- idempotency key。

## 8. CLI 设计

### 8.1 命令架构

```txt
opc init
opc dev
opc generate
opc db diff
opc migrate
opc doctor
opc deploy preview
opc deploy production
opc rollback
```

### 8.2 命令原则

- 默认 dry run。
- 输出人类可读和 AI 可读两种格式。
- 错误要包含修复建议。
- 所有生成结果写入 release manifest。

### 8.3 AI 友好输出

支持：

```bash
opc doctor --json
opc db diff --json
opc generate --explain
```

## 9. 版本模型

### 9.1 Release Manifest

```json
{
  "version": "0.1.3",
  "appSpecHash": "sha256:...",
  "provider": "supabase",
  "migrations": ["202606240001_initial.sql"],
  "generatedAt": "2026-06-24T00:00:00.000Z",
  "target": "preview"
}
```

### 9.2 版本绑定

每个发布版本绑定：

- App Spec。
- generated code。
- migration。
- env。
- provider config。

## 10. 测试策略

### 10.1 单元测试

- App Spec validator。
- SQL generator。
- RLS generator。
- SDK 参数校验。

### 10.2 集成测试

- 本地 Supabase。
- migration apply。
- RLS 行为。
- Auth + CRUD。

### 10.3 示例测试

每个 example 必须能：

- 安装。
- 生成。
- 迁移。
- 启动。
- 登录。
- 完成 CRUD。

## 11. 安全设计

### 11.1 密钥边界

- anon key 可在浏览器使用。
- service role key 只能在 server/CLI 使用。
- 微信 app secret 只能在 server function 使用。

### 11.2 权限默认值

- 默认拒绝。
- 默认开启 RLS。
- 默认用户隔离。
- 显式声明 public 才允许公开读取。

### 11.3 迁移安全

- 生产执行前检查危险变更。
- 支持备份提示。
- 支持 migration dry run。

## 12. 多端架构预留

一期只做 Web，但模型需要预留多端：

```txt
App Spec
  -> Web template
  -> H5 template
  -> Mini Program template
  -> Mobile app template
```

关键点：

- 多端都调用 OPCbase SDK。
- 小程序环境可能需要 API proxy。
- 微信登录需要 server adapter。
- 文件上传需要 provider capability check。

## 13. 未来 provider adapter

### 13.1 Cloudflare Adapter

映射：

- D1 / Hyperdrive / Workers。
- R2 storage。
- Access / custom auth。

### 13.2 Firebase Adapter

映射：

- Firebase Auth。
- Firestore。
- Cloud Storage。
- Cloud Functions。

### 13.3 Postgres Adapter

映射：

- 自建 Postgres。
- PostgREST。
- MinIO。
- 自建 auth。

## 14. 关键技术判断

### 14.1 为什么不是直接封装 Supabase SDK

薄封装无法解决 AI 时代的核心问题。OPCbase 需要解决的是 App Spec、权限、迁移、版本、发布和多端交付。

### 14.2 为什么先用 Supabase

Supabase 已经提供 Postgres、Auth、Storage、Edge Functions、Realtime、instant APIs 等成熟能力，适合作为第一底座。

### 14.3 为什么先做 CLI 而不是 Console

CLI 更快打通闭环，也更适合 AI Agent 操作。Console 是后续产品化入口，但不是一期的核心风险。
