# 外部背景与参考

本文件记录 OPCbase 当前产品判断参考过的公开信息。它不是完整市场研究报告，只用于帮助项目早期建立背景共识。

## 1. 百度秒哒

地址：

- https://www.miaoda.cn/
- https://cloud.baidu.com/doc/MIAODA/index.html

公开信息要点：

- 定位为无代码/生成式应用开发平台。
- 强调用自然语言和拖拽式搭建应用。
- 百度智能云文档描述其提供应用开发全流程支持，包括在线编辑、实时预览、一键发布、上下线管理、域名绑定和后台管理。
- 这说明“非专业用户通过自然语言生成应用并发布”已经是明确方向。

对 OPCbase 的启发：

- 应用生成需求存在。
- 但 OPCbase 不应只做同类零代码产品，而应切入更开放、更工程化的应用底座层。

## 2. 飞书妙搭

地址：

- https://www.feishu.cn/content/article/7592171136612306139
- https://www.feishu.cn/content/article/7597741503372512473

公开信息要点：

- 飞书妙搭定位 AI 原生系统搭建工具。
- 强调自然语言生成网页、业务系统和自动化任务。
- 公开文章中提到数据可存储、功能可操作、权限可管控。

对 OPCbase 的启发：

- 企业和业务系统生成是强需求。
- 权限、数据、上线能力是应用生成平台的关键点。
- OPCbase 可以选择更开放的 SDK/API 路线，不绑定单一办公生态。

## 3. Supabase

地址：

- https://supabase.com/
- https://supabase.com/docs
- https://supabase.com/docs/guides/database/overview
- https://supabase.com/docs/guides/functions

公开信息要点：

- Supabase 定位为 Postgres development platform。
- 提供 Postgres database、Authentication、instant APIs、Edge Functions、Realtime subscriptions、Storage、Vector embeddings 等能力。
- Supabase 文档强调数据库是 Auth、Storage、Realtime 和 Edge Functions 的基础。

对 OPCbase 的启发：

- Supabase 很适合作为第一底座。
- OPCbase 应在 Supabase 之上抽象出应用生产层，而不是简单复制 Supabase Studio。
- 长期需要避免被 Supabase provider 锁死。

## 4. 当前判断

竞品和底层平台共同说明：

1. AI 应用生成需求正在被验证。
2. 纯生成 demo 不够，用户需要可上线、可治理、可持续维护。
3. 登录、数据、权限、发布是平台价值核心。
4. 开放 SDK 和 App Spec 可以成为 OPCbase 与大厂零代码平台的差异。

## 5. 待进一步调研

需要后续补充：

- 国内 OPC/独立开发者真实付费意愿。
- 微信登录、小程序登录在不同 provider 下的实现成本。
- Supabase 在国内网络和合规环境下的部署路径。
- 小型软件工作室的交付流程和模板复用需求。
- AI IDE 用户是否愿意采用 App Spec。
