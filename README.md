<div align="center">

<img src="./assets/hero.svg" width="100%" alt="Neo — AI Application & Agent Engineer · Full-Stack Developer" />

<br />

[![AI Application & Agent](https://img.shields.io/badge/AI_APPLICATION_%26_AGENT-15C39A?style=for-the-badge&labelColor=0B1020)](#核心能力)
[![Full-Stack Engineering](https://img.shields.io/badge/FULL--STACK_ENGINEERING-FF5D8F?style=for-the-badge&labelColor=0B1020)](#精选项目)
[![Open to Roles & Collab](https://img.shields.io/badge/OPEN_TO_ROLES_%26_COLLAB-7C5CFC?style=for-the-badge&labelColor=0B1020)](#联系交流)

### 把大模型与 Agent 能力，做成架构清晰、可观测、可端到端交付的生产级应用。

**AI 应用与 Agent 研发 · 全栈工程师｜Agent 运行时与工具治理 · 全栈产品构建 · 高并发后端底座**

[关于我](#关于我) · [精选项目](#精选项目) · [核心能力](#核心能力) · [工程实践](#工程实践) · [技术栈](#技术栈) · [联系交流](#联系交流)

</div>

<br />

## 关于我

我是一名专注 **AI 应用开发、Agent 工程化与全栈系统构建** 的研发工程师，拥有 **6 年** 高并发后端与复杂业务系统开发经验。

```text
产品交互 (Web / IM / 扩展)  ⇄  Agent 编排 · MCP · Skills · RAG  ⇄  高可靠后端 · 权限护栏 · Eval 评测
```

在构建 AI 应用时，我更关注模型调用之外的**端到端工程闭环**：从 Web 控制台与流式交互体验，到 Agent 上下文预算、MCP 工具协议治理、业务规则 Skill 化、权限隔离与人机协同（HITL），再到离线评测（Eval）与高并发后端稳定性。

我习惯用 **Python + Java + TypeScript** 跨栈协作，既能打磨贴近用户的 AI 应用产品，也能把 Agent 运行时与企业级后端服务稳定跑在生产环境里。

## 精选项目

<table>
<tr>
<td width="50%" valign="top">

### 🚀 [AgentFoundry](https://github.com/neobinary997/agent-foundry)

**面向企业内部的单机多 Agent 控制面与运行时平台**

- **原生 Agent 运行时**：同会话串行、跨会话虚拟线程并发，内置上下文预算管理（前缀缓存友好、渐进式观测折叠）与进展感知循环护栏。
- **模型网关 & 远程 MCP**：统一适配多协议大模型接口与 Prompt Cache 遥测；基于官方 MCP SDK 实现工具白名单隔离、Schema 精简与只读工具并发执行。
- **全栈开箱即用**：内置 PostgreSQL 17（`pgvector`）RAG 知识库、飞书流式卡片接入与 React 19 管理控制台，单容器统一交付。

<sub>`Java 25` · `Spring Boot 4.1` · `React 19` · `TypeScript` · `Tailwind CSS` · `PostgreSQL / pgvector` · `MCP`</sub>

</td>
<td width="50%" valign="top">

### 📖 [旁译 Marginalia](https://github.com/neobinary997/marginalia-x)

**面向 X（Twitter）的按需中文阅读与语境解读 Chrome 扩展**

- **克制的 AI 阅读体验**：浏览时保留原文，支持整帖翻译、划词翻译与随滚动连续译读，已读译文自动命中本地缓存。
- **上下文语境解读**：针对难懂术语、梗或回复语境提供「帮我理解」，自动结合页面上文做指代与语义解析。
- **隐私优先与开放接入**：纯本地存储配置与缓存，支持接入任意兼容标准 Chat Completions 协议的云端或本地大模型服务。

<sub>`JavaScript` · `Chrome Extension (MV3)` · `LLM API` · `Context Prompting` · `Local Cache`</sub>

</td>
</tr>
</table>

## 核心能力

<table>
<tr>
<td width="33%" valign="top">

### 🤖 AI Agent 工程化

精通基于 **LangGraph** 与原生 Agent Loop 的多步任务编排；擅长 **MCP 工具协议与统一网关**、**Agent Skills 业务规则渐进式加载**、上下文裁剪与记忆压缩、**HITL 人机协同**以及自动化 **Eval 评测回归**与多模型路由降本。

</td>
<td width="33%" valign="top">

### 🧩 AI 应用与全栈开发

具备从前端交互（Web 控制台 / 浏览器扩展）到后端 API 的端到端产品研发能力，熟悉 **React / TypeScript / FastAPI / Spring Boot**、SSE 流式输出、IM 流式卡片接入及 **pgvector RAG** 检索链路构建。

</td>
<td width="33%" valign="top">

### 🧱 高并发后端与系统架构

6 年大型 C 端电商、跨境 ERP 与企业安全审计后端经验；擅长高并发聚合、海量数据检索治理、多级缓存、限流降级、分布式调度与全链路可观测，用确定性的后端架构兜底 AI 系统稳定性。

</td>
</tr>
</table>

## 工程实践

<table>
<tr>
<td width="33%" valign="top">

### 📦 跨境 ERP · 企业级订单 Agent

从 0 到 1 主导订单 Agent 平台架构设计与上线：通过 **MCP 工具网关** 解耦存量 ERP 接口、以 **Agent Skills** 承载高精准业务 SOP、复用既有 RBAC 数据权限并结合飞书 **HITL 审批**与 **Eval 门禁回归**，将跨系统异常排查从分钟级缩短至秒级。

</td>
<td width="33%" valign="top">

### 🛍️ 千万级 C 端零售 · 高并发与 LLM 管道

负责大型会员电商首页 BFF 高并发重构、40 亿级商品评价检索治理与大促零故障保障；并在 C 端核心场景落地**商品评价大模型摘要与标签生产管道**，通过批处理限流、结构化输出校验与成本优化实现热销 SKU 全量覆盖。

</td>
<td width="33%" valign="top">

### 🛡️ 安全审计与高可靠基础设施

主导基于 **Netty** 的高并发 SSH/Telnet 透明代理与异步审计层、基于 **AST** 的亚毫秒级 SQL 指令拦截引擎，以及本地 + Redis Lua 多级限流防爆破与可配置分布式任务编排引擎。

</td>
</tr>
</table>

## 技术栈

<div align="center">

### AI & Agent 工程

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-7C5CFC?style=for-the-badge&logoColor=white)
![Agent Skills](https://img.shields.io/badge/Agent_Skills-2B7FFF?style=for-the-badge&logoColor=white)
![RAG & pgvector](https://img.shields.io/badge/RAG_%26_pgvector-15C39A?style=for-the-badge&logo=postgresql&logoColor=white)
![Agent Eval](https://img.shields.io/badge/Agent_Eval-FF5D8F?style=for-the-badge&logoColor=white)
![HITL](https://img.shields.io/badge/HITL_%26_Guardrails-0B1020?style=for-the-badge&logoColor=white)

### 开发语言

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)

### 全栈框架与后端底座

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)

</div>

## 联系交流

<div align="center">

### 欢迎技术交流，也在关注新的全职与项目合作机会

目前重点关注 **AI 应用开发**、**AI Agent 工程化** 与 **全栈研发** 相关方向，欢迎通过邮件或 GitHub Issue 随时交流。

[![Email](https://img.shields.io/badge/EMAIL_ME-15C39A?style=for-the-badge&logo=gmail&logoColor=white)](mailto:windman038154@gmail.com)
[![Start a Conversation](https://img.shields.io/badge/START_A_CONVERSATION-7C5CFC?style=for-the-badge&logo=github&logoColor=white)](https://github.com/neobinary997/neobinary997/issues/new)
[![Explore Repositories](https://img.shields.io/badge/EXPLORE_REPOSITORIES-0B1020?style=for-the-badge&logo=github&logoColor=white)](https://github.com/neobinary997?tab=repositories)

<br />

<sub>📧 <a href="mailto:windman038154@gmail.com">windman038154@gmail.com</a> &nbsp;·&nbsp; 📍 Shenzhen, China</sub>

</div>
