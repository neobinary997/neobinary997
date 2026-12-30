<img src="./assets/hero.svg" width="100%" alt="Neo — AI Application & Agent Engineer · Full-Stack Developer" />

<br />

嗨，我是 **Neo**，在深圳做 AI 应用和全栈开发，有 6 年后端开发与系统架构经验。最近在做两个项目。 [Reins](https://github.com/neobinary997/reins) 帮开发者检测 Agent 更新后的行为回归， [AgentFoundry](https://github.com/neobinary997/agent-foundry) 帮团队在内网部署和调试 Agent。

## [Reins](https://github.com/neobinary997/reins) · Go Agent Harness SDK

在 Go 应用里接入模型和工具后，Reins 负责多轮调用、超时控制和会话历史。Reins 只依赖 Go 标准库。你可以保存模型和工具的调用轨迹，离线比较不同版本的表现。

**两份修复都通过了公开测试，哪一份破坏了兼容性？** 在 Reins 仓库根目录运行 `go run ./examples/coding`，就能看到独立测试如何找出改变了 CSV 空行处理逻辑的那份修复。示例无需 API 密钥或 Docker。

[运行示例](https://github.com/neobinary997/reins/tree/main/examples/coding) · [接入 Go 应用](https://github.com/neobinary997/reins#在-go-应用里使用-reins) · [在 CI 中拦截回归](https://github.com/neobinary997/reins/blob/main/examples/coding/README.md#用退出码拦截回归) · [v0.1.0 发布说明](https://github.com/neobinary997/reins/blob/main/docs/releases/v0.1.0.md)

## [AgentFoundry](https://github.com/neobinary997/agent-foundry) · 企业内部多 Agent 平台

团队可以在控制台为每个 Agent 配置模型、知识库和 MCP 工具，在 Playground 调试后接入飞书，供成员在私聊或群聊中使用。

- **多轮任务**　查完订单再追问物流，Agent 可以沿用上一步查到的运单号。工具停用或解绑后，模型也能获知原因。
- **运行调试**　逐步查看模型回复、工具调用和检索来源，对照每一步的耗时、Token 用量和缓存命中率。
- **自托管**　一个镜像包含 Java 后端和 React 控制台，业务数据和知识库向量共用 PostgreSQL。

[快速启动](https://github.com/neobinary997/agent-foundry#快速启动) · [运行时设计](https://github.com/neobinary997/agent-foundry/blob/main/docs/design/agent-runtime.md) · [MCP 工具权限](https://github.com/neobinary997/agent-foundry/blob/main/docs/design/mcp-integration.md#工具权限)

**其他项目** · [旁译 Marginalia](https://github.com/neobinary997/marginalia-x)，为 X 帖子提供中文翻译和语境解读的 Chrome 扩展 · [全部仓库](https://github.com/neobinary997?tab=repositories)

## 生产级实践

- **跨境电商 ERP · 订单 Agent 平台**：设计并落地企业内部订单 Agent，以 **MCP 工具网关**解耦存量 ERP 接口、**Agent Skills** 承载业务 SOP，复用既有 RBAC 数据权限并接入飞书 **HITL 审批**、**Eval 回归集**与多模型路由。
- **千万级 C 端零售 · 高并发与 LLM 管道**：负责大型会员电商首页 BFF 高并发聚合重构与 40 亿级商品评价检索治理；落地热销 SKU 商品评价的大模型摘要与标签生产管道（限流批处理、结构化输出校验与成本控制）。
- **安全审计与基础设施**：开发基于 **Netty** 的高并发 SSH/Telnet 透明代理与异步审计层、基于 **AST** 的低延迟 SQL 指令拦截引擎，以及多级限流防爆破与分布式任务编排引擎。

## 常用技术栈

| 方向 | 技术栈 |
| :--- | :--- |
| **AI & Agent** | `LangGraph` · `MCP` · `Agent Skills` · `RAG (pgvector)` · `Context Engineering` · `HITL` · `Eval` |
| **语言与全栈** | `Python` · `Java` · `TypeScript` · `Go` · `FastAPI` · `Spring Boot` · `React` · `Tailwind CSS` |
| **数据与基座** | `PostgreSQL` · `MySQL` · `Redis` · `Elasticsearch` · `Kafka` · `Netty` · `Docker` · `Kubernetes` |

---

<sub>正在关注 **AI 应用开发 / AI Agent 工程化 / 全栈研发** 相关的全职与项目合作机会，欢迎发邮件至 <a href="mailto:windman038154@gmail.com">windman038154@gmail.com</a> 或直接 <a href="https://github.com/neobinary997/neobinary997/issues/new">提 Issue 交流</a>。</sub>
