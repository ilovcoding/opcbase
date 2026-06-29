# OPCbase 本地与云端协同方案

## 1. 核心判断

OPCbase 不应该默认把所有代码生成、文件修改、依赖安装、测试和构建都放到云端。

原因很直接：

- AI 写代码会产生大量文件读写。
- 代码生成会频繁扫描目录、读取上下文、写入文件、生成 diff。
- Node.js、前端框架和移动端工具链会产生大量依赖、缓存和构建产物。
- 如果全部在云端执行，服务器磁盘 IO、缓存隔离、队列调度和租户安全成本会很高。
- 用户代码、密钥、私有接口和本地调试环境默认上云，会增加信任门槛。

因此 OPCbase 应采用 local-first 架构：

> 云端做控制面，本地做代码数据面。

## 2. 角色分工

### 2.1 本地工具客户端

本地工具客户端负责高频工程执行。

职责：

- 管理本地 workspace。
- 读取和修改项目文件。
- 运行代码生成。
- 安装依赖。
- 运行 dev server。
- 运行 lint、test、typecheck、build。
- 操作 Git diff、commit、branch。
- 管理本地 Supabase。
- 生成 release manifest。
- 与云端 Console 同步任务和状态。

形态演进：

1. v0.1：CLI + local daemon。
2. v0.2：菜单栏/托盘本地客户端。
3. v0.3：桌面客户端，内置任务面板、diff 预览、日志和本地环境检查。

### 2.2 云端 Console

云端 Console 负责协同、调度和商业化。

职责：

- 用户账号和团队。
- 应用注册表。
- App Spec 快照。
- AI 任务计划。
- 版本记录。
- 发布编排。
- 模板市场。
- 监控和日志聚合。
- 账单和订阅。

云端不默认做：

- 不长期保存完整代码仓库。
- 不默认执行大量文件 IO。
- 不默认安装用户项目依赖。
- 不绕过用户确认执行本地命令。

### 2.3 可选云端 Sandbox

云端 sandbox 可以作为可选能力，用于：

- 在线 demo。
- 临时 preview。
- 教程环境。
- 企业托管场景。
- 用户没有本地环境时的兜底。

但它不应成为默认执行路径。

## 3. 协同模型

推荐使用 task + manifest，而不是全量同步工作区。

```txt
Cloud Console
  -> 创建结构化 task
  -> Local Client 拉取 task
  -> Local Client 在本地 workspace 执行
  -> 生成 diff、日志、manifest
  -> 用户确认
  -> Git commit / push / deploy
  -> 云端记录 release
```

## 4. Task 协议

### 4.1 Task 类型

```ts
type LocalTaskType =
  | 'generate'
  | 'migrate'
  | 'test'
  | 'build'
  | 'preview'
  | 'release'
  | 'doctor'
```

### 4.2 Task 数据结构

```ts
export type LocalTask = {
  id: string
  appId: string
  workspaceId: string
  type: LocalTaskType
  title: string
  input: unknown
  requiresApproval: boolean
  allowedCommands: string[]
  createdAt: string
}
```

### 4.3 Task Result

```ts
export type LocalTaskResult = {
  taskId: string
  status: 'success' | 'failed' | 'cancelled'
  summary: string
  changedFiles: string[]
  diff?: string
  manifest?: ReleaseManifest
  logs?: Array<{
    level: 'info' | 'warn' | 'error'
    message: string
  }>
}
```

## 5. 安全边界

### 5.1 命令安全

- 云端只能下发结构化 task。
- 本地 agent 只执行 allowlist 内的动作。
- 任意 shell 命令必须用户确认。
- 删除文件、数据库破坏性迁移、发布生产环境必须二次确认。

### 5.2 密钥安全

- `.env` 默认不上传。
- service role key 只在本地或服务端安全环境使用。
- 微信 app secret 不进入浏览器端。
- local device token 可撤销。

### 5.3 代码隐私

- 默认不上传完整仓库。
- 默认只同步 App Spec、diff、manifest、日志摘要和必要 artifact metadata。
- 团队协作场景可以显式开启代码仓库同步。

## 6. 本地客户端能力清单

### 6.1 v0.1

- `opc local start`
- `opc local link`
- `opc local status`
- `opc local run <task-id>`
- workspace 扫描。
- project link。
- task pull。
- task 执行日志。
- diff 输出。
- release manifest 生成。

### 6.2 v0.2

- 本地任务队列。
- WebSocket 实时任务。
- 桌面通知。
- 本地 diff UI。
- 一键打开 IDE。
- 本地环境自动修复建议。

### 6.3 v0.3

- 桌面客户端。
- 内置 AI 任务面板。
- 可视化 App Spec diff。
- 发布前检查。
- 多项目管理。
- 本地 secret vault。

## 7. 云端能力清单

### 7.1 v0.1

- 项目注册。
- task 创建。
- manifest 存储。
- 发布记录草案。

### 7.2 v0.2

- Console 中查看本地客户端在线状态。
- 云端创建 AI task。
- task 执行状态同步。
- release history。

### 7.3 v0.3

- 团队协作。
- 发布审批。
- 远端 preview。
- 日志聚合。
- 账单。

## 8. 推荐一期实现

一期先做最小可用链路：

1. CLI 初始化项目。
2. `opc local link` 绑定云端 project id。
3. 云端生成 task。
4. 本地 `opc local run <task-id>` 执行。
5. 本地生成 diff 和 release manifest。
6. 用户确认后 commit。
7. 云端记录 release manifest。

一期不用做完整桌面客户端，也不用做云端实时协作。先把边界和协议跑通。

## 9. 产品价值

这种架构可以带来几个明确价值：

- 降低云端基础设施成本。
- 保护用户代码和密钥。
- 更好融入本地 IDE、Git 和调试环境。
- 让 AI 任务可审查、可确认、可回滚。
- 云端可以专注做控制面、协同面和商业化。

## 10. 未来扩展

未来可以支持三种执行模式：

1. Local-first：默认模式，代码操作在本地。
2. Cloud sandbox：临时云端环境，适合 demo 和教学。
3. Managed workspace：企业托管环境，适合强管控团队。

OPCbase 应默认选择 Local-first，同时保留 Cloud sandbox 和 Managed workspace 作为增值能力。
