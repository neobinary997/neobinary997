<img src="./assets/hero.svg" width="100%" alt="Neo — AI Application & Agent Engineer · Full-Stack Developer" />

<br />

嗨，我是 **Neo**，在深圳做 AI 应用和全栈开发，有 6 年后端开发与系统架构经验。

## 最近在做的项目

<table>
<tr>
<td width="50%" valign="top">

### 🧪 [Reins](https://github.com/neobinary997/reins)

**可嵌入 Go 应用的 Agent Harness SDK**，只依赖标准库，能离线对比不同版本的表现。

- 管理多轮工具调用、超时和会话历史
- 保存执行轨迹，逐步复查模型回复和工具调用结果
- 用独立测试发现公开测试遗漏的兼容性问题，示例无需密钥或 Docker

<sub>`Go 1.22+` · `Trace` · `Eval` · [v0.1.0](https://github.com/neobinary997/reins/blob/main/docs/releases/v0.1.0.md)</sub>

[运行示例](https://github.com/neobinary997/reins/tree/main/examples/coding) · [接入 Go](https://github.com/neobinary997/reins#在-go-应用里使用-reins) · [CI 回归检查](https://github.com/neobinary997/reins/blob/main/examples/coding/README.md#用退出码拦截回归)

</td>
<td width="50%" valign="top">

### 🚀 [AgentFoundry](https://github.com/neobinary997/agent-foundry)

**可自托管的企业多 Agent 平台**，用一个镜像部署后端和控制台，团队可在飞书里直接使用 Agent。

- 按需配置模型、知识库和 MCP 工具
- 跨轮复用工具结果，查完订单再追问物流时可沿用运单号
- 逐步查看工具调用、检索来源、耗时和 Token 用量

<sub>`Java 25` · `React 19` · `pgvector` · `MCP`</sub>

[快速启动](https://github.com/neobinary997/agent-foundry#快速启动) · [运行时设计](https://github.com/neobinary997/agent-foundry/blob/main/docs/design/agent-runtime.md) · [MCP 工具权限](https://github.com/neobinary997/agent-foundry/blob/main/docs/design/mcp-integration.md#工具权限)

</td>
</tr>
</table>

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
