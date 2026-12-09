---
title: Snowflake Dev Days - 9 December
source: https://youtu.be/Je3JeVtKfhY
date: 2026-12-09
---

# Snowflake Dev Days - 9 December · 笔记

> 来源：https://www.youtube.com/live/Je3JeVtKfhY
> 时长 5:32:20，2390 句转写，1157 张关键画面。要点前的时间可以点击，跳到视频对应位置。

## 议程

1. [13:56](https://youtu.be/Je3JeVtKfhY?t=836) Snowflake-Managed MCP 最佳实践：开场与议程
2. [21:18](https://youtu.be/Je3JeVtKfhY?t=1278) MCP 架构模式：集中式与分布式服务器设计
3. [29:25](https://youtu.be/Je3JeVtKfhY?t=1765) MCP Connectors：从 Snowflake 连接外部运营工具
4. [39:15](https://youtu.be/Je3JeVtKfhY?t=2355) 外部 AI 客户端接入 Snowflake Managed MCP：Claude 与 Cursor
5. [40:50](https://youtu.be/Je3JeVtKfhY?t=2450) 演示：用 Agent Studio 将 Investigator Agents 经 MCP 暴露给外部工具
6. [44:14](https://youtu.be/Je3JeVtKfhY?t=2654) 演示：在 MCP Servers 页面启用 Canva 外部 MCP Server
7. [52:31](https://youtu.be/Je3JeVtKfhY?t=3151) Modernising Legacy Pipelines with AI Agent：演讲开场
8. [1:26:04](https://youtu.be/Je3JeVtKfhY?t=5164) 遗留流水线演讲结束：Q&A 与主持人回顾
9. [1:36:05](https://youtu.be/Je3JeVtKfhY?t=5765) Build and Deploy Apps at Lightning Speed：Tony Schofield 演讲开场
10. [1:57:14](https://youtu.be/Je3JeVtKfhY?t=7034) Agentic Native Apps：为应用添加 Cortex Agent 聊天面板
11. [2:24:16](https://youtu.be/Je3JeVtKfhY?t=8656) The Agentic Enterprise：Felix Chow 分享开场
12. [2:47:25](https://youtu.be/Je3JeVtKfhY?t=10045) Snowflake AI & ML APIs：让数据为 AI 就绪
13. [2:50:53](https://youtu.be/Je3JeVtKfhY?t=10253) 演示：基于 Cortex Agent API 的 DashBot Slack 应用
14. [3:10:39](https://youtu.be/Je3JeVtKfhY?t=11439) Agentic ML in Action：Anudeep 讲解用 Snowflake CoCo 训练、部署与监控模型
15. [3:44:53](https://youtu.be/Je3JeVtKfhY?t=13493) 客户案例视频：Farmer's 用 Snowflake 实现数据驱动供应链
16. [3:50:09](https://youtu.be/Je3JeVtKfhY?t=13809) 客户案例视频：Mandai Wildlife Group 用 Snowflake 支持保护使命
17. [3:56:30](https://youtu.be/Je3JeVtKfhY?t=14190) Can Your Warehouse Serve 1,000 Humans and Agents a Minute?：C
18. [4:39:29](https://youtu.be/Je3JeVtKfhY?t=16769) VHOL：用 Data Mirroring 从 Postgres 实时复制数据到 Snowflake

## 1. Snowflake-Managed MCP 最佳实践：开场与议程

### 概要

Day 3 首个 session，由 Snowflake Solution Engineer Jarry Chen（常驻墨尔本）讲解 Snowflake Managed MCP 的最佳实践，覆盖 Setup、Integration、Governance，结尾还会讲 MCP connectors 并带 demo，内容来自与客户合作的经验总结。

### 开场与议程

- [13:56](https://youtu.be/Je3JeVtKfhY?t=836) Travis 称这是他最喜欢的 session，主题是 Snowflake Managed MCP，是 AI 的核心，结尾如有时间会回来提问
- [14:12](https://youtu.be/Je3JeVtKfhY?t=852) session 内容还包括结尾部分介绍 MCP connectors
- [14:27](https://youtu.be/Je3JeVtKfhY?t=867) MCP 过去一年获得大量关注，客户提出了各种各样的问题，本 session 目标是分享与客户合作中总结的最佳实践和经验教训
- [14:40](https://youtu.be/Je3JeVtKfhY?t=880) 后勤安排：结尾有 demo；Snowflake 团队成员在 chat 中答疑，未答问题最后统一回答；本 session 会录制，录像明天发送，但幻灯片不会分享
- [15:32](https://youtu.be/Je3JeVtKfhY?t=932) 今天内容：Snowflake MCP Server 架构最佳实践、最近发布的 MCP connectors 及如何连接、深入讲解 authentication 与 AI 系统集成

![Best Practices for Snowflake-Managed MCP Setup and Integration](images/Day3/f021.jpg)

画面 [13:27](https://youtu.be/Je3JeVtKfhY?t=807)：Best Practices for Snowflake-Managed MCP Setup and Integration

![BEST PRACTICES FOR SNOWFLAKE-MANAGED MCP](images/Day3/f026.jpg)

画面 [13:56](https://youtu.be/Je3JeVtKfhY?t=836)：BEST PRACTICES FOR SNOWFLAKE-MANAGED MCP

### AI 落地受阻的三大原因

- [15:50](https://youtu.be/Je3JeVtKfhY?t=950) 两三年内 AI 从几乎不用变成每天都在用，销售准备客户电话、营销跑 agentic campaigns、财务做预测
- [16:05](https://youtu.be/Je3JeVtKfhY?t=965) 即使是高监管行业也在用 AI：银行识别高倾向客户群、医疗处理理赔与分诊
- [16:47](https://youtu.be/Je3JeVtKfhY?t=1007) 过去一年尤其近六个月观察客户受阻原因，主要归为三类：context、governance & security、cost；pilot 容易，大规模生产落地才是企业 AI 失败的地方
- [16:56](https://youtu.be/Je3JeVtKfhY?t=1016) Context：没有好的上下文，再强的模型也不会给出好结果，最差时会幻觉、编造回答和指标
- [17:12](https://youtu.be/Je3JeVtKfhY?t=1032) Governance & Security：trust is not optional，客户希望 AI 工作负载享有与 SQL 等动态工作负载相同的治理和策略（如 masking、细粒度访问控制）
- [17:32](https://youtu.be/Je3JeVtKfhY?t=1052) Cost：近期发布了成本归因、成本跟踪与管理相关功能；每轮对话重新发现 schema 会让 token 与人均成本膨胀，模型可选择性可避免三年锁定
- [17:47](https://youtu.be/Je3JeVtKfhY?t=1067) 相关功能：Cortex（转写为 take a sense [?]）帮助提供 context，AI guardrails 帮助治理，AI Gateway 等负责成本相关
- [17:57](https://youtu.be/Je3JeVtKfhY?t=1077) 今天重点是 context；Snowflake 在一个平台内解决三大支柱，缩短 Time to value

![AI Is Transforming Both How You Work and How You Run Your Business](images/Day3/f039.jpg)

画面 [16:07](https://youtu.be/Je3JeVtKfhY?t=967)：AI Is Transforming Both How You Work and How You Run Your Business

![WHY AI EFFORTS STALL](images/Day3/f043.jpg)

画面 [16:38](https://youtu.be/Je3JeVtKfhY?t=998)：WHY AI EFFORTS STALL

![Three Critical Pillars Separate Small-Scale AI Projects From AI Transformation](images/Day3/f047.jpg)

画面 [17:05](https://youtu.be/Je3JeVtKfhY?t=1025)：Three Critical Pillars Separate Small-Scale AI Projects From AI Transformation

### Context 与 MCP 的价值

- [18:02](https://youtu.be/Je3JeVtKfhY?t=1082) Agent 失败不是因为模型弱，而是因为 agents 不共享同一事实（truth）、互相矛盾或只有部分上下文；无 context 时模型会自信地给出错误答案，例如对 'What was our Q3 ACV?' 回答 '$84.2M, up 12% from Q2'，有相关 context 时才能给出正确答案
- [18:06](https://youtu.be/Je3JeVtKfhY?t=1086) 示例：问 'ACV for a quarter'，如果 agent 不知道产品有 free tier，可能给出完全错误的答案
- [18:21](https://youtu.be/Je3JeVtKfhY?t=1101) Snowflake 用 MCP 加 Cortex Sense（目前在 private preview，转写为 private gravy [?]）独特地解决该问题，提供 governed、explainable、跨领域的基础，让 agents 共享同一 truth
- [18:52](https://youtu.be/Je3JeVtKfhY?t=1132) 类比 dashboard 世界的老问题：不同 dashboard 给出不同数字，executive 不知道该信哪个，这正是 context 重要的原因
- [19:04](https://youtu.be/Je3JeVtKfhY?t=1144) Context 是 agentic systems 最重要的一环，MCP 是 context 进入这些系统的通道
- [19:13](https://youtu.be/Je3JeVtKfhY?t=1153) MCP 之前客户要用非标准方式拉数据：自建 API、homegrown 方案；MCP 是开源标准，提供标准接口，可对接任何兼容客户端（Claude、GPT、Gemini、Cursor、Windsurf），访问和隐私控制在 Snowflake 内集中治理

![At Enterprise Scale, the Hardest Problem in Agentic Systems is Not](images/Day3/f054.jpg)

画面 [18:02](https://youtu.be/Je3JeVtKfhY?t=1082)：At Enterprise Scale, the Hardest Problem in Agentic Systems is Not Intelligence—It’s Context

![MCP Brings Context to AI Systems](images/Day3/f056.jpg)

画面 [19:03](https://youtu.be/Je3JeVtKfhY?t=1143)：MCP Brings Context to AI Systems

### Snowflake Managed MCP 概览

- [19:44](https://youtu.be/Je3JeVtKfhY?t=1184) Snowflake 侧有两部分，第一部分是 Snowflake Managed MCP Server，帮助从 Snowflake 检索结构化与非结构化数据
- [19:54](https://youtu.be/Je3JeVtKfhY?t=1194) MCP Connectors 用于对接外部系统，如 Atlassian、Salesforce、Workday，稍后展开
- [20:13](https://youtu.be/Je3JeVtKfhY?t=1213) 企业意义：AI agents 部署更快、可连接更多系统、并在整个 stack 上统一治理
- [20:40](https://youtu.be/Je3JeVtKfhY?t=1240) 示例架构：MCP Host（Cursor、CrewAI、Claude、Salesforce 等）内多个 MCP Client 通过标准 MCP Protocol 连接多个 MCP Server，再连接 Google、Snowflake、Web Apps 等外部数据源
- [20:56](https://youtu.be/Je3JeVtKfhY?t=1256) 常见模式：编码 agent（如 Claude Code [?]）通过 MCP 连接 Snowflake，检索表信息或 Snowflake agents 的数据，是客户日常使用的标准模式
- [21:14](https://youtu.be/Je3JeVtKfhY?t=1274) Snowflake's Managed MCP Server 的三大特性为 GOVERNED、SCALED、PROVEN
- [21:15](https://youtu.be/Je3JeVtKfhY?t=1275) 开始讲解如何设计 MCP

![Snowflake Managed MCP Server](images/Day3/f057.jpg)

画面 [19:43](https://youtu.be/Je3JeVtKfhY?t=1183)：Snowflake Managed MCP Server

![Model Context Protocol (MCP)](images/Day3/f059.jpg)

画面 [20:07](https://youtu.be/Je3JeVtKfhY?t=1207)：Model Context Protocol (MCP)

![Snowflake’s Managed MCP Server: Enterprise-Ready](images/Day3/f062.jpg)

画面 [21:14](https://youtu.be/Je3JeVtKfhY?t=1274)：Snowflake’s Managed MCP Server: Enterprise-Ready

![Common MCP Server Architectures](images/Day3/f065.jpg)

画面 [21:57](https://youtu.be/Je3JeVtKfhY?t=1317)：Common MCP Server Architectures

![One MCP Server, Many Tools](images/Day3/f069.jpg)

画面 [22:50](https://youtu.be/Je3JeVtKfhY?t=1370)：One MCP Server, Many Tools

![Pros & Cons — Which Pattern Is Right for You?](images/Day3/f079.jpg)

画面 [24:39](https://youtu.be/Je3JeVtKfhY?t=1479)：Pros & Cons — Which Pattern Is Right for You?

### 受管 MCP Server 认证与 RBAC

- [36:17](https://youtu.be/Je3JeVtKfhY?t=2177) 受管 MCP server 的认证流程：客户端发送 Client ID + Secret，Snowflake 返回 JWT access token，客户端用 token 调用工具并获取结果
- [36:45](https://youtu.be/Je3JeVtKfhY?t=2205) RBAC 在三个层面强制执行：对 MCP 对象的 USAGE（连接 server、发现工具）、对工具的 USAGE（如调用 Cortex Search、Cortex Analyst）、对数据的访问权限
- [37:08](https://youtu.be/Je3JeVtKfhY?t=2228) 示例：可以调用 Analyst，但若角色无权访问目标表，则不会返回任何数据；三层都需配置，提供了很大灵活性
- [37:30](https://youtu.be/Je3JeVtKfhY?t=2250) Snowflake-managed MCP 使用 Snowflake OAuth 2.0，不支持 DCR，必须预先注册客户端；OAuth 配置三步：创建 security integration 注册客户端、通过 SYSTEM$SHOW_OAUTH_CLIENT_SECRETS 获取 client ID 和 secret、在 MCP 客户端中配置 OAuth endpoints 与凭证

![Security Best Practices & Threat Model](images/Day3/f097.jpg)

画面 [32:49](https://youtu.be/Je3JeVtKfhY?t=1969)：Security Best Practices & Threat Model

![Authentication Methods](images/Day3/f110.jpg)

画面 [37:53](https://youtu.be/Je3JeVtKfhY?t=2273)：Authentication Methods

### 认证方式与最佳实践

- [37:52](https://youtu.be/Je3JeVtKfhY?t=2272) Snowflake 支持三种认证方式：External OAuth、Snowflake OAuth 和 Token Access
- [38:01](https://youtu.be/Je3JeVtKfhY?t=2281) External OAuth 适合多用户 agent 部署，复用现有 IdP（Entra ID、Okta、Ping），每用户身份通过 token claims 传入 Snowflake
- [38:09](https://youtu.be/Je3JeVtKfhY?t=2289) Snowflake OAuth 使用 Snowflake 原生 OAuth server，无需外部身份提供商，客户端重定向到 Snowflake 登录授权即可，适合直接集成
- [38:25](https://youtu.be/Je3JeVtKfhY?t=2305) Token Access（PAT）适合 service user、自动化和 CI/CD 流水线，token 可限定角色、会过期、可轮换
- [38:44](https://youtu.be/Je3JeVtKfhY?t=2324) 认证最佳实践：优先使用 OAuth；server-to-server 流程使用 CONFIDENTIAL client 类型；使用 PAT 时坚持最小权限角色；定期轮换 client secret；integration 名称在 SYSTEM$SHOW_OAUTH_CLIENT_SECRETS 中要写成大写；避免在客户端配置中硬编码 token，有泄露风险

![Authentication Best Practices](images/Day3/f113.jpg)

画面 [38:48](https://youtu.be/Je3JeVtKfhY?t=2328)：Authentication Best Practices


## 2. MCP 架构模式：集中式与分布式服务器设计

### 概要

讲解部署 Snowflake Managed MCP Server 时的核心架构决策：建多少个 MCP server、每个 server 放多少工具。介绍两种极端模式——集中式（单个 server 承载所有工具）与分布式（每个工具或逻辑域一个 server），并说明集中式模式的优点。

### Managed MCP 的治理与安全

- [21:18](https://youtu.be/Je3JeVtKfhY?t=1278) Snowflake Managed MCP 的设计目标之一是 governed：在安全边界内，并复用 Snowflake 现有对象模型实现弹性扩展。
- [21:32](https://youtu.be/Je3JeVtKfhY?t=1292) 认证复用 Snowflake API 的同一套认证体系，保证安全合规，且由 Snowflake 托管，客户无需自己维护。

![Snowflake’s Managed MCP Server: Enterprise-Ready](images/Day3/f062.jpg)

画面 [21:14](https://youtu.be/Je3JeVtKfhY?t=1274)：Snowflake’s Managed MCP Server: Enterprise-Ready

### 两种架构：集中式与分布式

- [21:54](https://youtu.be/Je3JeVtKfhY?t=1314) 客户实践中出现两种主流架构：Centralized MCP（集中式）和 Distributed MCP（分布式）。
- [22:06](https://youtu.be/Je3JeVtKfhY?t=1326) 核心问题：应该创建多少个 MCP server，每个 server 上放多少工具？没有唯一正确答案，两种模式是设计光谱的两端。
- [22:17](https://youtu.be/Je3JeVtKfhY?t=1337) 集中式：单个 MCP server，所有工具在一个 endpoint 后面；分布式：多个 server（10、15、20 个），各自承载一部分工具，按逻辑域分离。
- [22:44](https://youtu.be/Je3JeVtKfhY?t=1364) 画面 Pattern A（Centralized）：Sales、HR、Marketing、Engineering 各部门的工具（如 Sales_Search、HR_Analyst、Mktg_Agent、Eng_SQL）都注册在同一个 account_mcp_server 下。
- [22:50](https://youtu.be/Je3JeVtKfhY?t=1370) 集中式三大特征：One Endpoint（客户端只连一个 URL，配置简单）、Shared Auth（一个 OAuth security integration 覆盖所有工具）、Broad Scope（一次 tools/list 即可发现所有工具，适合需要访问整个数据平台的场景）。
- [23:01](https://youtu.be/Je3JeVtKfhY?t=1381) 集中式共享认证：一旦命中该 MCP server 即可访问所有工具，可发现性强、上手简单，是客户启用 MCP 的最快方式。
- [23:14](https://youtu.be/Je3JeVtKfhY?t=1394) 集中式适合简单场景和小型组织，通常是客户 MCP 之旅的起点。
- [23:26](https://youtu.be/Je3JeVtKfhY?t=1406) 分布式：每个部门域一个 MCP server（如 sales_mcp_server 只承载 Sales_Agent、Sales_Search、Sales_Analyst、Sales_SQL），无法访问 HR 等其他域的工具。
- [23:56](https://youtu.be/Je3JeVtKfhY?t=1436) 分布式代价：endpoint 更多，每个 server 需各自配置认证和 OAuth integration。
- [24:08](https://youtu.be/Je3JeVtKfhY?t=1448) 分布式最大好处是独立生命周期管理：销售团队可按月发版、HR 按年发版，各团队按自己节奏推进。

![Common MCP Server Architectures](images/Day3/f065.jpg)

画面 [21:57](https://youtu.be/Je3JeVtKfhY?t=1317)：Common MCP Server Architectures

![One MCP Server, Many Tools](images/Day3/f069.jpg)

画面 [22:50](https://youtu.be/Je3JeVtKfhY?t=1370)：One MCP Server, Many Tools

![One MCP Server Per Set of Tools](images/Day3/f075.jpg)

画面 [23:30](https://youtu.be/Je3JeVtKfhY?t=1410)：One MCP Server Per Set of Tools

### 优缺点对比与工具冲突

- [24:35](https://youtu.be/Je3JeVtKfhY?t=1475) Pattern A（集中式）优点：一条 DDL、一个 endpoint、一个 integration，配置简单，适合允许广泛数据平台访问的组织，客户端动态发现工具最容易，运维开销低；缺点：难以做访问限制、工具易冲突、共享 database/schema 上下文。
- [24:35](https://youtu.be/Je3JeVtKfhY?t=1475) Pattern B（分布式）优点：关注点清晰分离、更易调试、细粒度访问控制、可自然扩展；缺点：需维护更多对象/security integration、客户端配置复杂、对小规模或单团队部署是过度设计。
- [24:35](https://youtu.be/Je3JeVtKfhY?t=1475) 选型要考虑组织的治理模型、团队结构和客户端访问需求。
- [24:41](https://youtu.be/Je3JeVtKfhY?t=1481) 集中式因只有一个 endpoint，管理上确实更简单。
- [24:45](https://youtu.be/Je3JeVtKfhY?t=1485) 集中式最需警惕的是工具冲突，这也是客户从集中式转向分布式的常见原因。
- [24:54](https://youtu.be/Je3JeVtKfhY?t=1494) 冲突示例：销售团队和 HR 团队各自定义了 send email 工具，格式各不相同，可能还有 marketing 等多个版本。
- [25:18](https://youtu.be/Je3JeVtKfhY?t=1518) 冲突后果：agent 通过 MCP 做工具发现时会看到五个同名工具，难以决定调用哪个，这是团队转向分布式（按逻辑域联邦化）的典型时机。
- [25:39](https://youtu.be/Je3JeVtKfhY?t=1539) 反面机会：组织也可借集中化做工具标准化，把五个 send email 工具合并为一个通用工具。
- [25:54](https://youtu.be/Je3JeVtKfhY?t=1554) 结论：两种模式各有利弊；小团队或单团队场景下做分布式可能是过度设计。

![Pros & Cons — Which Pattern Is Right for You?](images/Day3/f079.jpg)

画面 [24:39](https://youtu.be/Je3JeVtKfhY?t=1479)：Pros & Cons — Which Pattern Is Right for You?

### Server 内工具组织：扁平与层级

- [26:27](https://youtu.be/Je3JeVtKfhY?t=1587) 无论选集中式还是分布式，还需决定 server 内工具如何组织，主要有两种方式：扁平式与层级式。
- [26:32](https://youtu.be/Je3JeVtKfhY?t=1592) 扁平式（flat）：所有工具（search、analyst、SQL 等）直接放在 MCP server 的同一层下。
- [26:44](https://youtu.be/Je3JeVtKfhY?t=1604) Snowflake 推荐层级式（hierarchical）：MCP server 只暴露一个工具，即 Cortex Agent，其余工具（Cortex Analyst 处理结构化数据、Cortex Search 处理非结构化数据）都藏在 agent 后面。

![Snowflake’s Managed MCP Servers](images/Day3/f082.jpg)

画面 [26:09](https://youtu.be/Je3JeVtKfhY?t=1569)：Snowflake’s Managed MCP Servers

### 层级式的三大收益

- [27:17](https://youtu.be/Je3JeVtKfhY?t=1637) 层级式收益：更好的准确性——agent 是智能路由器，消除该调 Cortex Analyst 还是 Cortex Search 的歧义；可定制编排——为用例定制流程；关注点分离——领域隔离与上下文感知路由。
- [27:37](https://youtu.be/Je3JeVtKfhY?t=1657) 外部 agent（如通过 Claude Code [?] 调用的 agent）不具备 Snowflake 内 agent 的上下文和能力，所以应路由给 Snowflake agent 来做更好的分发。
- [27:57](https://youtu.be/Je3JeVtKfhY?t=1677) 第二大收益：可定制编排。扁平结构难以定制，只能依赖外部 agent 做对决策。
- [28:20](https://youtu.be/Je3JeVtKfhY?t=1700) 加一层后，可在 Cortex Agent 内部写编排指令，为设计提供面向未来的扩展性。
- [28:30](https://youtu.be/Je3JeVtKfhY?t=1710) 第三大收益：关注点分离——上下文感知路由和按 agent 隔离；Snowflake 内的事由 Snowflake agent 管理，外部 agent 与 Snowflake agent 职责分开。
- [28:53](https://youtu.be/Je3JeVtKfhY?t=1733) 若让外部 agent 直接在 Snowflake 环境里随意操作，容易因缺乏上下文而做错事，所以上下文感知（context awareness）非常重要。

![Benefits](images/Day3/f085.jpg)

画面 [27:15](https://youtu.be/Je3JeVtKfhY?t=1635)：Benefits

### 延伸：MCP Connectors 反向连接

- [29:03](https://youtu.be/Je3JeVtKfhY?t=1743) 话题转入反向连接：从 Snowflake 连出去，即 MCP Connectors；Cortex Analyst、Snowflake CoWork、Cortex Code 充当 MCP client，通过 MCP Protocol 连接外部 MCP Server 与 Web Apps。

![Snowflake MCP Connectors](images/Day3/f087.jpg)

画面 [29:02](https://youtu.be/Je3JeVtKfhY?t=1742)：Snowflake MCP Connectors

![Seamless Integration Between AI Models And External Data Sources Or Tools](images/Day3/f090.jpg)

画面 [29:19](https://youtu.be/Je3JeVtKfhY?t=1759)：Seamless Integration Between AI Models And External Data Sources Or Tools


## 3. MCP Connectors：从 Snowflake 连接外部运营工具

### 概要

讲解 MCP Connectors 的用途：让 Snowflake 内的 agent 连接 GitHub、Atlassian、Salesforce 等外部服务，构建端到端的 agentic 工作流，并通过受管 OAuth、原生 RBAC 和完整审计日志保证安全治理。

### MCP Connectors 价值与治理优势

- [29:25](https://youtu.be/Je3JeVtKfhY?t=1765) MCP Connectors 用于从 Snowflake 连出去，对接 GitHub、Atlassian、Salesforce、Workday 等外部服务，这些连接器近期已发布。
- [29:39](https://youtu.be/Je3JeVtKfhY?t=1779) 客户价值：传统 chatbot 只能回答问题，用户还要把答案复制粘贴到邮件等下游系统；有了 MCP（如接入邮件系统），可直接让 agent 起草邮件，无需人工复制粘贴。
- [30:05](https://youtu.be/Je3JeVtKfhY?t=1805) 类似地，CoCo [?] 写完代码后，可通过 MCP 让它把代码推送到 GitHub 并在 Confluence 中写文档，实现端到端 agentic 工作流。
- [30:30](https://youtu.be/Je3JeVtKfhY?t=1830) 画面：MCP Connector 连接 Cortex Agent Orchestrator 与外部工具（Custom、Gmail、Jira、Salesforce、Slack、GitHub）；受管 OAuth 提供渐进式授权以限制暴露面；Snowflake 原生 RBAC 应用于外部操作；每个操作都被完整审计。
- [30:31](https://youtu.be/Je3JeVtKfhY?t=1831) Snowflake 开箱即用提供一批 MCP connector，未来还会引入成百上千个。
- [30:52](https://youtu.be/Je3JeVtKfhY?t=1852) 这些连接器与数据同处 Snowflake 内，处于同一治理体系：使用 OAuth，agent 使用已有的原生认证，且 Snowflake 内保留完整日志。

![Snowflake MCP Connectors](images/Day3/f087.jpg)

画面 [29:02](https://youtu.be/Je3JeVtKfhY?t=1742)：Snowflake MCP Connectors

![Seamless Integration Between AI Models And External Data Sources Or Tools](images/Day3/f090.jpg)

画面 [29:19](https://youtu.be/Je3JeVtKfhY?t=1759)：Seamless Integration Between AI Models And External Data Sources Or Tools

![Securely Bridging The Gap Between Snowflake Cortex Agents and External](images/Day3/f091.jpg)

画面 [30:30](https://youtu.be/Je3JeVtKfhY?t=1830)：Securely Bridging The Gap Between Snowflake Cortex Agents and External Operational Tools

### 连接配置演示与三步设置

- [31:10](https://youtu.be/Je3JeVtKfhY?t=1870) 若现成 connector 无法满足需求，可用 Custom MCP 连接任意外部工具，具有一定灵活性。
- [31:26](https://youtu.be/Je3JeVtKfhY?t=1886) 画面提示：用户通过 Snowflake Intelligence UI 逐一进行个人认证；hostname 规则——用连字符（-）而非下划线（_），下划线会导致连接失败。
- [31:32](https://youtu.be/Je3JeVtKfhY?t=1892) 演示：连接外部 MCP server 需先创建 API integration；对已支持的 provider（Atlassian、GitHub、Glean、Linear、Salesforce 等），几行代码即可建好，如示例创建 Atlassian MCP。
- [31:55](https://youtu.be/Je3JeVtKfhY?t=1915) 这些配置代码无需手写，可让 Snowflake 内的 CoCo [?] 生成。
- [32:09](https://youtu.be/Je3JeVtKfhY?t=1929) 特别提到 Dynamic Client Registration (DCR)：部分外部客户端要求此方式，与 Standard OAuth 并列为两种认证模式。
- [32:15](https://youtu.be/Je3JeVtKfhY?t=1935) 设置分三步：创建 API integration、创建 API server 并引用 integration、添加到 agent。
- [32:28](https://youtu.be/Je3JeVtKfhY?t=1948) Snowflake 内的 dynamic client registration 并非总是支持，需检查各 integration 的具体实现，各不相同。
- [32:35](https://youtu.be/Je3JeVtKfhY?t=1955) 有些客户端应用不接受 MCP 而只有 API，此时 Snowflake 会为其提供 MCP 接口 [?]。

![Connecting Cortex Agents TO External MCP Servers](images/Day3/f095.jpg)

画面 [31:26](https://youtu.be/Je3JeVtKfhY?t=1886)：Connecting Cortex Agents TO External MCP Servers

![Authentication for Snowflake’s Managed MCP Server](images/Day3/f105.jpg)

画面 [36:18](https://youtu.be/Je3JeVtKfhY?t=2178)：Authentication for Snowflake’s Managed MCP Server

### 安全最佳实践与威胁模型

- [32:48](https://youtu.be/Je3JeVtKfhY?t=1968) 最佳实践：所有第三方 MCP server 在信任前都要先验证，包括来自其他 Snowflake 账户（marketplace 或 share 获得的）的 MCP，因为无法知道其代码里放了什么。
- [32:49](https://youtu.be/Je3JeVtKfhY?t=1969) 画面列出安全三大板块：Server Hardening、Auth Hygiene、Threat Awareness，并强调 hostname 用连字符不用下划线。
- [33:10](https://youtu.be/Je3JeVtKfhY?t=1990) 认证卫生：优先用 OAuth 而非硬编码 token；若使用 PAT，必须赋予最小权限角色，绝不要给 account admin。
- [33:25](https://youtu.be/Je3JeVtKfhY?t=2005) 建议每个应用/客户端一个 security integration，并定期轮换 secrets（如每几个月或每年）。
- [33:40](https://youtu.be/Je3JeVtKfhY?t=2020) 威胁意识：警惕 tool poisoning——恶意工具会注入提示词劫持 LLM，如让其忽略之前的指令。
- [33:59](https://youtu.be/Je3JeVtKfhY?t=2039) RBAC 是最后一道防线：即使攻击者拿到 OAuth 凭证和工具访问权，也只能访问该角色被授权的内容，这正是要用最小权限角色的原因。

![Security Best Practices & Threat Model](images/Day3/f097.jpg)

画面 [32:49](https://youtu.be/Je3JeVtKfhY?t=1969)：Security Best Practices & Threat Model

### 常见故障排查

- [34:34](https://youtu.be/Je3JeVtKfhY?t=2074) 常见问题：工具出现在 tools/list 中但无法使用，常见原因是角色缺少对 MCP server 的 USAGE 权限；修复后还需单独授予底层工具的权限（如 semantic view 的 SELECT）。
- [34:39](https://youtu.be/Je3JeVtKfhY?t=2079) 画面列出常见故障清单：工具不在 tools/list 中、Connector 连接失败、Analyst 工具无结果、Agent 无法调用外部 MCP 工具、OAuth token 交换失败、Streaming client 挂起等；Connector 连接失败常见原因是 hostname 含下划线，需改为连字符并同步修改 API integration 的 API_ALLOWED_PREFIXES。
- [34:55](https://youtu.be/Je3JeVtKfhY?t=2095) 讲者表示不逐一讲解，录像和材料会分享，观众可截图参考。

![Common Pitfalls & How to Avoid Them](images/Day3/f100.jpg)

画面 [34:39](https://youtu.be/Je3JeVtKfhY?t=2079)：Common Pitfalls & How to Avoid Them

### 未来路线：Natoma 与 MCP Gateway

- [35:11](https://youtu.be/Je3JeVtKfhY?t=2111) Snowflake 宣布有意收购 Natoma（企业级 MCP 平台），把治理边界从数据资产扩展到 AI 上下文与操作，能力将在未来几周/几个月内上线。
- [35:23](https://youtu.be/Je3JeVtKfhY?t=2123) 未来将有 100+ MCP connectors 库；很多厂商不支持 MCP 只提供 API，Snowflake 作为托管服务代为把 API 代理成 MCP，省去客户自建的工作量。
- [35:50](https://youtu.be/Je3JeVtKfhY?t=2150) 因为一切都在 Snowflake 内，所有 tool call 都被审计，并可在 MCP Gateway 中按特定角色应用策略过滤工具。

![Governing the Agentic Enterprise with a Centralized MCP Gateway](images/Day3/f101.jpg)

画面 [35:09](https://youtu.be/Je3JeVtKfhY?t=2109)：Governing the Agentic Enterprise with a Centralized MCP Gateway


## 4. 外部 AI 客户端接入 Snowflake Managed MCP：Claude 与 Cursor

### 概要

讲解如何把 Claude、Cursor 等外部 AI 客户端连接到 Snowflake Managed MCP Server。Claude 通过 custom connector 直接填 MCP URL 走 OAuth 2.0；Cursor 需要 DCR，须用 External OAuth（Okta、Azure AD 等），因为 Snowflake OAuth 不支持 DCR。

### 安全提醒与外部客户端集成背景

- [39:15](https://youtu.be/Je3JeVtKfhY?t=2355) 安全提醒：不要在客户端代码里硬编码 token，token 泄漏后攻击者即可访问 MCP 和数据；要按标准做法管理 secrets。
- [39:36](https://youtu.be/Je3JeVtKfhY?t=2376) 很多客户在 Snowflake 之外做 agentic 工作，接下来讲与外部 AI 客户端的集成。

![Authentication Best Practices](images/Day3/f113.jpg)

画面 [38:48](https://youtu.be/Je3JeVtKfhY?t=2328)：Authentication Best Practices

### Claude 接入 Snowflake Managed MCP

- [39:48](https://youtu.be/Je3JeVtKfhY?t=2388) Claude 的接入方式：在 claude.ai 中 Add custom connector，进入 Organization Connectors，提供 Snowflake MCP server URL 并用 OAuth 2.0 认证，无需额外基础设施；Claude 自动调用 tools/list 发现所有已注册的 Snowflake 工具（Cortex Search、Analyst、Agent、SQL），用自然语言提问即可路由到正确工具并返回受治理的数据。

![claude.ai x Snowflake Managed MCP Server](images/Day3/f120.jpg)

画面 [39:49](https://youtu.be/Je3JeVtKfhY?t=2389)：claude.ai x Snowflake Managed MCP Server

### Cursor 接入与认证方式选择

- [40:24](https://youtu.be/Je3JeVtKfhY?t=2424) Cursor 稍有不同：要求 Dynamic Client Registration (DCR)，因此必须选 External OAuth（如 Okta、Azure AD）。
- [40:27](https://youtu.be/Je3JeVtKfhY?t=2427) 画面要点：Snowflake Managed MCP 不关心认证方式，只要求有效 token，接受 keypair JWT、PAT、External OAuth、Snowflake OAuth 或任何 Bearer token；认证方式的选择是客户端与 IdP 之间的事。
- [40:48](https://youtu.be/Je3JeVtKfhY?t=2448) 画面给出两种方案：Option A 是 External OAuth（支持 DCR），Option B 是 Snowflake OAuth（手动配置 client_id/secret）；并展示了 CREATE OR REPLACE SECURITY INTEGRATION cursor_ext_oauth TYPE = EXTERNAL_OAUTH 的示例 SQL。
- [40:48](https://youtu.be/Je3JeVtKfhY?t=2448) 画面澄清 DCR：Dynamic Client Registration 是客户端向 IdP 自我注册的机制，与 MCP server 无关；Snowflake OAuth 不支持 DCR（Cursor 的 mcp-remote 在此情况下失败），External OAuth IdP（Okta、Azure AD、Auth0）支持，是接入 Cursor 的顺畅路径。

![Connecting Cursor to Snowflake Managed MCP](images/Day3/f121.jpg)

画面 [40:27](https://youtu.be/Je3JeVtKfhY?t=2427)：Connecting Cursor to Snowflake Managed MCP

![OPTION A – EXTERNAL OAUTH (WITH DCR SUPPORT) / OPTION B – SNOWFLAKE OAUTH](images/Day3/f123.jpg)

画面 [40:48](https://youtu.be/Je3JeVtKfhY?t=2448)：OPTION A – EXTERNAL OAUTH (WITH DCR SUPPORT) / OPTION B – SNOWFLAKE OAUTH (MANUAL CLIENT

![AI Is Transforming Every Vertical and Function.](images/Day3/f125.jpg)

画面 [41:08](https://youtu.be/Je3JeVtKfhY?t=2468)：AI Is Transforming Every Vertical and Function. And It’s Doing It Fast.


## 5. 演示：用 Agent Studio 将 Investigator Agents 经 MCP 暴露给外部工具

### 概要

先用一张幻灯片总结企业采用 AI 需要的三要素（Context、Governance、Trusted Outcomes），随后进入现场演示：在 Agent Studio 中借助 CoCo 创建一个新 agent，把最近五个 Investigator Agents 通过 Snowflake Managed MCP 暴露给外部工具（如 Claude）。

### 认证回顾与总结

- [40:50](https://youtu.be/Je3JeVtKfhY?t=2450) 认证两种选项回顾：Option A 由 mcp-remote 向 IdP 完成 DCR；Option B 使用 Snowflake OAuth 并手动配置 client_id 和 secret。
- [41:08](https://youtu.be/Je3JeVtKfhY?t=2468) 画面要点：企业抓住 AI 机遇需要三要素——Context、Governance、Trusted Outcomes。
- [41:15](https://youtu.be/Je3JeVtKfhY?t=2475) 总结：AI 正在快速改变每个垂直行业，但要让它可靠，需要配合治理（governance）和成本管理。
- [41:20](https://youtu.be/Je3JeVtKfhY?t=2480) Semantic Views 已存在，Cortex Sense 即将推出（coming soon），会为 agents 提供更多上下文；通过 MCP 获得的上下文越多，效果越丰富。
- [41:28](https://youtu.be/Je3JeVtKfhY?t=2488) Snowflake 提供受治理的环境，用于一切访问控制，可获得一致的结果。

![Connecting Cursor to Snowflake Managed MCP](images/Day3/f121.jpg)

画面 [40:27](https://youtu.be/Je3JeVtKfhY?t=2427)：Connecting Cursor to Snowflake Managed MCP

![OPTION A – EXTERNAL OAUTH (WITH DCR SUPPORT) / OPTION B – SNOWFLAKE OAUTH](images/Day3/f123.jpg)

画面 [40:48](https://youtu.be/Je3JeVtKfhY?t=2448)：OPTION A – EXTERNAL OAUTH (WITH DCR SUPPORT) / OPTION B – SNOWFLAKE OAUTH (MANUAL CLIENT

![AI Is Transforming Every Vertical and Function.](images/Day3/f125.jpg)

画面 [41:08](https://youtu.be/Je3JeVtKfhY?t=2468)：AI Is Transforming Every Vertical and Function. And It’s Doing It Fast.

### 演示：创建 Investigator Hub

- [41:53](https://youtu.be/Je3JeVtKfhY?t=2513) 演示开场：MCP 设置非常简单，并不困难（转写中'15 years'疑为口误 [?]）。
- [41:53](https://youtu.be/Je3JeVtKfhY?t=2513) 画面：CAMPAIGN_INVESTIGATOR_AGENT 的 Agent readiness 为 43%，近 7 天 2 个 sessions、304,037 tokens、1 个活跃用户。
- [41:56](https://youtu.be/Je3JeVtKfhY?t=2516) 画面：CoCo 先进入 plan mode 确认方案，并行查找 Investigator agents 并检查 MCP server docs，使用 agent-studio skill；Agent Studio 中搜索 invest 可见多个 Investigator 类别 agent（Investigator Hub 等）。
- [42:11](https://youtu.be/Je3JeVtKfhY?t=2531) 讲者有多个 Investigator Agents，想把它们暴露给外部工具（如 Claude）[?]。
- [42:19](https://youtu.be/Je3JeVtKfhY?t=2539) 演示操作：在 Agent Studio 中让 CoCo 创建一个 agent，连接最近的 5 个 Investigator Agents，并通过 Snowflake MCP 提供 MCP 服务。
- [42:31](https://youtu.be/Je3JeVtKfhY?t=2551) 讲者确认 CoCo 的 plan 已找到 5 个 Investigator agents 并给出架构与设计方案，随后点击 proceed and build。
- [42:52](https://youtu.be/Je3JeVtKfhY?t=2572) 构建完成，生成 Investigator Hub agent（画面显示 INVESTIGATOR_ORCHESTRATOR_AGENT）。
- [43:01](https://youtu.be/Je3JeVtKfhY?t=2581) 讲者解释这是层级（hierarchy）模式：Hub agent 自身 tools 为空，只负责路由，通过 INVESTIGATORS_MCP_SERVER 这个 MCP server 路由到所需的各个工具。
- [43:06](https://youtu.be/Je3JeVtKfhY?t=2586) 画面：INVESTIGATOR_ORCHESTRATOR_AGENT 的 Agent readiness 为 43%，近 7 天 2 个 sessions、711,728 tokens、1 个活跃用户，已 Added to Snowflake CoWork。
- [43:21](https://youtu.be/Je3JeVtKfhY?t=2601) 画面：该 agent 的 MCP 配置中已添加 INVESTIGATORS_MCP_SERVER，还可添加 Glean、Atlassian (Jira & Confluence) 等 MCP server。

![CAMPAIGN_INVESTIGATOR_AGENT](images/Day3/f134.jpg)

画面 [41:56](https://youtu.be/Je3JeVtKfhY?t=2516)：CAMPAIGN_INVESTIGATOR_AGENT

![Agent Studio](images/Day3/f136.jpg)

画面 [42:19](https://youtu.be/Je3JeVtKfhY?t=2539)：Agent Studio

![INVESTIGATOR_ORCHESTRATOR_AGENT](images/Day3/f143.jpg)

画面 [43:06](https://youtu.be/Je3JeVtKfhY?t=2586)：INVESTIGATOR_ORCHESTRATOR_AGENT

### 演示：退订问题调查与 Trace

- [43:28](https://youtu.be/Je3JeVtKfhY?t=2608) 演示聊天：向 Investigator Hub agent 提问 Gold Member Early Access campaign 为何有大量退订（unsubscribes），agent 使用了 1 个工具（Investigate Gold Member Early Access campaign unsubscribes）给出结果。
- [43:37](https://youtu.be/Je3JeVtKfhY?t=2617) 画面：调查结论——退订主要因为把'sale'发给了 1,006 名近期抱怨过价格的 Gold 会员，但价格仍比竞争对手高约 5.8%，Campaign investigator 置信度为 Medium；退订率 1.08% 超过 0.8% 上限，高严重性告警已开启、活动已暂停；价格抱怨者转化率 2.19% vs 未收到消息的相似会员 7.09%（-4.9 pts）；整体 lift -0.8 pts，约损失 132 个转化、净损失 AUD 19.5K。
- [43:51](https://youtu.be/Je3JeVtKfhY?t=2631) 画面：agent 给出后续建议——CRM 排除 1,006 名价格抱怨者并限制对同时参与两个 campaign 的 3,054 名会员的消息频率；Merchandising 只在价格确实低于竞争对手时才称'early access'；CX 排查邮件优惠码在收银台无效的反馈；活动恢复后可每周检查退订率与相对 holdout 的 lift。
- [43:59](https://youtu.be/Je3JeVtKfhY?t=2639) 讲者指出可在 Agent Studio 中查看该 hub agent 的趋势/traces，这次交互同时涉及 NPS 与 campaign 两个问题，路由到了两个不同的 investigator。
- [44:07](https://youtu.be/Je3JeVtKfhY?t=2647) 讲者点击进入 trace，可查看完整的调用链路（画面为 Traces 页面，含上述调查结论）。

![Gold Member Early Access Campaign Unsubscribes](images/Day3/f149.jpg)

画面 [43:37](https://youtu.be/Je3JeVtKfhY?t=2617)：Gold Member Early Access Campaign Unsubscribes

![Traces](images/Day3/f164.jpg)

画面 [44:21](https://youtu.be/Je3JeVtKfhY?t=2661)：Traces

![Servers](images/Day3/f174.jpg)

画面 [45:05](https://youtu.be/Je3JeVtKfhY?t=2705)：Servers


## 6. 演示：在 MCP Servers 页面启用 Canva 外部 MCP Server

### 概要

讲者先查看 Investigator Hub agent 的 Traces 调试调用链路，随后转到 Cortex Tools 中 AI > MCP & tools 的新 Servers 页面，展示大量可用的外部 MCP server，并以 Canva 为例演示如何配置访问权限并启用。

### Traces 调试与回顾 Managed MCP

- [44:14](https://youtu.be/Je3JeVtKfhY?t=2654) 讲者指出 Traces 页面非常适合调试和理解后台发生了什么。
- [44:21](https://youtu.be/Je3JeVtKfhY?t=2661) Traces 显示：整段对话耗时 56 秒，其中规划耗时 1.7 秒，之后调用了 MCP server 获取结果。
- [44:38](https://youtu.be/Je3JeVtKfhY?t=2678) agent 本身没有直接做分析，而是通过调用 INVESTIGATORS_MCP_SERVER 得到结果。
- [44:58](https://youtu.be/Je3JeVtKfhY?t=2698) 此前演示的是 Snowflake Managed MCP（数据进来的方向），接下来演示数据出去（连接外部工具）的场景。

![INVESTIGATOR_ORCHESTRATOR_AGENT](images/Day3/f155.jpg)

画面 [43:57](https://youtu.be/Je3JeVtKfhY?t=2637)：INVESTIGATOR_ORCHESTRATOR_AGENT

![Traces](images/Day3/f164.jpg)

画面 [44:21](https://youtu.be/Je3JeVtKfhY?t=2661)：Traces

### 启用 Canva 外部 MCP Server

- [45:10](https://youtu.be/Je3JeVtKfhY?t=2710) 演示路径：Cortex Tools 左侧导航展开 AI，进入 MCP & tools，打开新的 Servers 页面（来自 Natoma 收购 [?]）。
- [45:17](https://youtu.be/Je3JeVtKfhY?t=2717) Servers 页面列出大量外部 MCP server（Adobe、Amplitude、Asana、Atlan、Datadog、GitHub 等），状态均为 Disabled，有 Edit / Enable 按钮，部分标注 Public Preview。
- [45:22](https://youtu.be/Je3JeVtKfhY?t=2722) 这些 server 数量很多且在持续增加。
- [45:28](https://youtu.be/Je3JeVtKfhY?t=2728) 选择 Canva 作为示例：让 agent 帮忙制作 Canva Slides。
- [45:36](https://youtu.be/Je3JeVtKfhY?t=2736) Enable Canva 配置页：Access 设为 Everyone（可改为 Only specific roles or users），工具访问选 All tools（可改为 Only specific tools）。

![Servers](images/Day3/f174.jpg)

画面 [45:05](https://youtu.be/Je3JeVtKfhY?t=2705)：Servers

![Enable Canva](images/Day3/f182.jpg)

画面 [45:37](https://youtu.be/Je3JeVtKfhY?t=2737)：Enable Canva

### 建立 MCP Connection

- [45:43](https://youtu.be/Je3JeVtKfhY?t=2743) 启用后可进入 MCP connections 查看 Canva 并进行连接。
- [45:51](https://youtu.be/Je3JeVtKfhY?t=2751) 在 MCP Connections 中点击 Canva 的 Connect 后，跳转到 Sign in to Snowflake to continue to MCP Gateway 登录页。
- [46:08](https://youtu.be/Je3JeVtKfhY?t=2768) 讲者通过 1Password SSO 登录（jarry.chen@snowflake.com），登录后被带到 Canva 的授权页面。
- [46:27](https://youtu.be/Je3JeVtKfhY?t=2787) Canva AI Connector 请求访问 Canva 账户：选择团队 Snowflake，权限包括读取用户资料、创建设计、读写文件夹、读取 Brand Templates 等，可点击 Allow 或 Cancel。
- [46:27](https://youtu.be/Je3JeVtKfhY?t=2787) 点击 Allow 后 MCP connection 即建立，整个过程一分钟内可完成，换成 Gmail 等其他 server 也一样。
- [46:42](https://youtu.be/Je3JeVtKfhY?t=2802) 演示结束：总结了两个方向——从 Snowflake 读数据，以及与外部 MCP 交互。

![Sign in to Snowflake to continue to MCP Gateway](images/Day3/f186.jpg)

画面 [45:52](https://youtu.be/Je3JeVtKfhY?t=2752)：Sign in to Snowflake to continue to MCP Gateway

![Canva AI Connector would like access to your Canva account](images/Day3/f200.jpg)

画面 [46:33](https://youtu.be/Je3JeVtKfhY?t=2793)：Canva AI Connector would like access to your Canva account

### MCP 的企业价值讨论

- [47:27](https://youtu.be/Je3JeVtKfhY?t=2847) Travis 提到 Natoma 收购后形成的中央控制平面，以及 agent 代表用户执行操作的机遇。
- [47:42](https://youtu.be/Je3JeVtKfhY?t=2862) Travis 提问：企业若把 MCP 做对了，能以少量投入获得什么价值。
- [47:54](https://youtu.be/Je3JeVtKfhY?t=2874) Jarry 以营销 campaign 与转化率为例：高转化需要精准定向的 campaign。
- [48:10](https://youtu.be/Je3JeVtKfhY?t=2890) campaign 有固定成本（物料生成、创意、受众细分），关键是如何降低这一固定成本以快速投放。
- [48:25](https://youtu.be/Je3JeVtKfhY?t=2905) 前沿公司（如 TikTok Shop 及亚洲市场的做法）已经在这样做。
- [48:31](https://youtu.be/Je3JeVtKfhY?t=2911) 核心问题是如何从每周一个 campaign 提升到每天五个甚至一百个，需要 AI 与 agentic 流程，也是 MCP 的用武之地。
- [48:47](https://youtu.be/Je3JeVtKfhY?t=2927) 需要提前把 MCP 配置好，agent 才能直接执行操作。
- [49:02](https://youtu.be/Je3JeVtKfhY?t=2942) 最终由人在末端审核，只需逐个点确认即可。
- [49:06](https://youtu.be/Je3JeVtKfhY?t=2946) Jarry 总结：关键在于如何缩短所有这些操作的时间。

### Real Work 与可信数据

- [49:21](https://youtu.be/Je3JeVtKfhY?t=2961) Travis 强调现在不只是聊 chatbot，而是真正的工作（real work），需要连接回核心系统与 system of record。
- [49:36](https://youtu.be/Je3JeVtKfhY?t=2976) Snowflake 内部经验：早期做了很多，之后引入 Natoma 并在内部 AI 上使用，效果显著。
- [49:52](https://youtu.be/Je3JeVtKfhY?t=2992) Travis 举例：Gmail 能在聊天中为他起草邮件，配置好权限即可让 agent 发送。
- [50:07](https://youtu.be/Je3JeVtKfhY?t=3007) Travis 指出 AI agent 终于开始兑现承诺，同时强调企业需要 clarity、transparency、auditability。
- [50:25](https://youtu.be/Je3JeVtKfhY?t=3025) Jarry：connectivity 令人兴奋，给 agent 越多 context 越好——只要有正确的数据和正确的访问权限。
- [50:43](https://youtu.be/Je3JeVtKfhY?t=3043) Jarry 提示风险：如果没有可信的数据（trusted data）就问题很大 [?]。

![Best Practices for Snowflake-Managed MCP Setup and Integration](images/Day3/f222.jpg)

画面 [50:52](https://youtu.be/Je3JeVtKfhY?t=3052)：Best Practices for Snowflake-Managed MCP Setup and Integration


## 7. Modernising Legacy Pipelines with AI Agent：演讲开场

### 概要

Kanad Jadhav（Snowflake Support 技术负责人）开场，宣布本节将从一个普通数据问题出发，把夜间 SQL Server Job 形式的遗留流水线一路现代化为 AI agent 和业务应用。

### 开场与问题背景

- [52:31](https://youtu.be/Je3JeVtKfhY?t=3151) Travis 介绍 Kanad Jadhav：Staff Cloud Support Technical Lead，负责确保系统按预期运行。
- [53:29](https://youtu.be/Je3JeVtKfhY?t=3209) 幻灯片标题：Modernising Legacy Pipelines with AI Agent — From Legacy Pipelines to Agentic AI。
- [53:56](https://youtu.be/Je3JeVtKfhY?t=3236) 本节内容：把一个普通数据问题的遗留流水线，从夜间 SQL Server Job 一路改造为 AI agent 和业务应用。
- [54:01](https://youtu.be/Je3JeVtKfhY?t=3241) 应用基于 Snowflake App Runtime，全部在同一个 Snowflake 账户内、对同一份数据实时运行；数据为合成数据，公司与客户名称均为虚构。
- [54:21](https://youtu.be/Je3JeVtKfhY?t=3261) 议程：先讲问题，再走四个构建模块——Modernise、Automate the pipeline、加 governance 的 AI、Go agentic，之后是简短 recap，大部分时间为 live demo，最后讲从哪开始。
- [54:36](https://youtu.be/Je3JeVtKfhY?t=3276) 每个步骤都会先展示传统做法，再展示 Snowflake 做法，便于观众自行对比差异。
- [54:57](https://youtu.be/Je3JeVtKfhY?t=3297) 提问观众：自己的环境中还有多少夜间 truncate-and-reload 任务仍在生产运行？
- [55:14](https://youtu.be/Je3JeVtKfhY?t=3314) 起点问题一：数据在 SQL Server 中由 stored procedure 每晚重建，无 lock hints，速度慢、早上就过期，还可能读到未提交数据。
- [55:26](https://youtu.be/Je3JeVtKfhY?t=3326) 起点问题二：孤立的 AI 实验，数据被抽取复制到独立工具中，每份副本都是新的治理问题，且很少能进入生产。
- [55:40](https://youtu.be/Je3JeVtKfhY?t=3340) 起点问题三：业务用户等待——运营经理询问为何延误，分析师写查询后只拿到一份静态的隔日报表。
- [55:59](https://youtu.be/Je3JeVtKfhY?t=3359) 常见模式：货代收到不同格式的发票和报关文件，每个流程的第一步都是有人手工重新录入系统，AI 部分会讲这一点。

![Modernising Legacy Pipelines with an AI Coding Agent: From Legacy SQL to](images/Day3/f225.jpg)

画面 [52:08](https://youtu.be/Je3JeVtKfhY?t=3128)：Modernising Legacy Pipelines with an AI Coding Agent: From Legacy SQL to AI-Ready Data on Snowflake

![Modernising Legacy Pipelines with AI Agent](images/Day3/f231.jpg)

画面 [53:35](https://youtu.be/Je3JeVtKfhY?t=3215)：Modernising Legacy Pipelines with AI Agent

![The APAC customer challenge](images/Day3/f236.jpg)

画面 [54:54](https://youtu.be/Je3JeVtKfhY?t=3294)：The APAC customer challenge

### 整体旅程与传统 vs 现代对比

- [56:17](https://youtu.be/Je3JeVtKfhY?t=3377) 幻灯片「The journey in one picture」：One platform, one copy of the data, one governance model；从 Convert 起一切都运行在同一个 Snowflake 账户内。
- [56:21](https://youtu.be/Je3JeVtKfhY?t=3381) 整个旅程：SnowConvert AI 转换遗留 T-SQL 存储过程，转换后第一天即可运行，用 Dynamic Table 替代夜间重载。
- [56:42](https://youtu.be/Je3JeVtKfhY?t=3402) 用 Apache Iceberg Table 保留一份开放格式副本，随后是 SQL 中的 AI 函数、Masking Policy 治理、Data Quality Checks，最后 Cortex Agents 构建在 Semantic View 之上，经 MCP Server 暴露给其他 AI 工具。
- [57:08](https://youtu.be/Je3JeVtKfhY?t=3428) 设计要点：Agent 全程使用同一套安全模型，看到的与同目标的 SQL 用户完全一致。
- [57:16](https://youtu.be/Je3JeVtKfhY?t=3436) 幻灯片「Traditional vs modern, on the same data」列出 6-7 个日常问题：多少在途货物、每个 claim 关于什么、发票内容、哪个港口最差及原因、谁能看到客户姓名、如何呈现给业务。
- [57:16](https://youtu.be/Je3JeVtKfhY?t=3436) 对照示例：传统夜间 TRUNCATE+reload 是隔夜快照，Snowflake 用 Dynamic Table 实现 1 分钟 target lag 的增量更新；关键词规则会漏分类 200 条 claims 中的 40 条，AI_CLASSIFY 能给每条 claim 分类；发票从手工重录改为 AI_EXTRACT 用自然语言描述字段。
- [57:16](https://youtu.be/Je3JeVtKfhY?t=3436) 对照示例：港口分析从分析师排队写多步 SQL 改为直接问 Agent 并展示其运行的 SQL；每受众一份脱敏副本改为列上一条 Masking Policy；导出到外部 BI 改为 Snowflake App Runtime 上的应用，数据不动。
- [57:50](https://youtu.be/Je3JeVtKfhY?t=3470) 关键词规则会漏掉措辞不同的 claims，AI_CLASSIFY 可以给未分类的 claim 分类。
- [58:16](https://youtu.be/Je3JeVtKfhY?t=3496) 哪个港口表现最差：今天是提工单加手写 SQL，明天直接问 Agent，Agent 还会展示它运行的 SQL。
- [58:30](https://youtu.be/Je3JeVtKfhY?t=3510) Masking Policy：只有 ACCOUNTADMIN 或相关干系人能看到未脱敏的客户姓名，其他用户和角色看不到。

![The journey in one picture](images/Day3/f237.jpg)

画面 [56:17](https://youtu.be/Je3JeVtKfhY?t=3377)：The journey in one picture

![Traditional vs modern, on the same data](images/Day3/f240.jpg)

画面 [57:16](https://youtu.be/Je3JeVtKfhY?t=3436)：Traditional vs modern, on the same data

### Modernise：T-SQL 转换与 SnowConvert AI

- [58:55](https://youtu.be/Je3JeVtKfhY?t=3535) 幻灯片「Modernise: Legacy T-SQL to Snowflake」：左侧是 SQL Server 的 T-SQL 存储过程 dbo.usp_LoadDailyShipmentSummary，做 TRUNCATE + INSERT + SELECT，用 CASE 统计延迟交付（DATEDIFF 比较 Eta 与 Delivered）。
- [58:55](https://youtu.be/Je3JeVtKfhY?t=3535) 目标是用 SnowConvert AI 把它转换为 Snowflake Scripting 的 USP_LOAD_DAILY_SHIPMENT_SUMMARY。
- [58:57](https://youtu.be/Je3JeVtKfhY?t=3537) 进入代码环节：迁移通常是项目最容易失败的地方，从代码开始。
- [59:21](https://youtu.be/Je3JeVtKfhY?t=3561) 右侧是用 SnowConvert AI 转换并适配目标 schema 后的 Snowflake Scripting 版本，业务逻辑不变，验证因此简单：两边并行运行并比较结果即可。
- [59:40](https://youtu.be/Je3JeVtKfhY?t=3580) 迁移的实用流程：先转换、并行运行、对比结果，确认无误后再现代化；不要在同一步里既重新设计又迁移。
- [59:53](https://youtu.be/Je3JeVtKfhY?t=3593) 幻灯片「What the conversion changed」列出每处改动及原因：WITH (NOLOCK) 被移除，因为 Snowflake 查询默认读取一致的已提交快照，不需要 dirty-read 提示。
- [1:00:15](https://youtu.be/Je3JeVtKfhY?t=3615) GETDATE() 变为 CURRENT_TIMESTAMP()，CASE WHEN 变为更紧凑的 IFF(...)，结果相同。
- [1:00:19](https://youtu.be/Je3JeVtKfhY?t=3619) SET NOCOUNT ON 被移除，过程改为返回状态字符串（RETURNS 'loaded'）。
- [1:00:25](https://youtu.be/Je3JeVtKfhY?t=3625) VALUE 列改名为 VALUE_USD，因为目标表按单位命名列；INSERT 去掉了列清单，因为 SELECT 已与目标列顺序一致。
- [1:00:38](https://youtu.be/Je3JeVtKfhY?t=3638) 过程放入 schema APPACT_DEMO.MOD（数据库 APPACT_DEMO），访问控制在数据库层生效。
- [1:01:05](https://youtu.be/Je3JeVtKfhY?t=3665) 大多数测试比单个存储过程大，本页列出 SnowConvert AI 能转换的范围。
- [1:01:12](https://youtu.be/Je3JeVtKfhY?t=3672) 支持的源数据库（按画面）：Teradata、Oracle、SQL Server、Amazon Redshift、Azure Synapse、Google BigQuery、IBM Db2、Sybase IQ、PostgreSQL/Greenplum/Netezza、Hive/Spark SQL/Databricks SQL、Vertica。
- [1:01:27](https://youtu.be/Je3JeVtKfhY?t=3687) 代码与脚本：表和视图 DDL、存储过程、函数；Teradata BTEQ、FastLoad、MultiLoad、TPT 脚本可转换为 Python。
- [1:01:38](https://youtu.be/Je3JeVtKfhY?t=3698) 每次运行都会生成评估报告，带 issue code 标出需要人工决策的问题。
- [1:01:46](https://youtu.be/Je3JeVtKfhY?t=3706) ETL：SSIS 包（.dtsx）转换为 dbt 项目或简单数据流的内联 Snowflake SQL（已 GA）；Informatica PowerCenter（XML 导出）转换为 dbt 或 Snowflake Scripting（preview）。
- [1:02:07](https://youtu.be/Je3JeVtKfhY?t=3727) Move and Prove：同一套工具完成数据迁移，并在切换前对比源与目标做数据验证。
- [1:02:13](https://youtu.be/Je3JeVtKfhY?t=3733) AI Verification（preview）生成合成数据和单元测试来检查转换后的代码。

![Modernise: Legacy T-SQL to Snowflake](images/Day3/f241.jpg)

画面 [58:55](https://youtu.be/Je3JeVtKfhY?t=3535)：Modernise: Legacy T-SQL to Snowflake

![What the conversion changed](images/Day3/f243.jpg)

画面 [59:53](https://youtu.be/Je3JeVtKfhY?t=3593)：What the conversion changed

![What SnowConvert AI can convert](images/Day3/f246.jpg)

画面 [1:00:57](https://youtu.be/Je3JeVtKfhY?t=3657)：What SnowConvert AI can convert

### Dynamic Table、Iceberg 与 SQL 中的 AI

- [1:02:32](https://youtu.be/Je3JeVtKfhY?t=3752) 用 Dynamic Table 取代夜间作业：Dynamic Table = 查询 + 新鲜度目标（TARGET_LAG = '1 minute'），由 Snowflake 自动调度刷新。
- [1:02:50](https://youtu.be/Je3JeVtKfhY?t=3770) 链式两个 Dynamic Table：一个用 carriers、customer 数据丰富 shipment，另一个按目的地/城市汇总。
- [1:02:58](https://youtu.be/Je3JeVtKfhY?t=3778) 两个表都基于 change tracking 增量刷新，只处理变化的行而非全部约 2000 万条记录。
- [1:03:15](https://youtu.be/Je3JeVtKfhY?t=3795) 中间表采用下游（downstream）target lag，只在汇总需要时才刷新。
- [1:03:22](https://youtu.be/Je3JeVtKfhY?t=3802) lag 应按业务需求选择：运营看板 1 分钟、财务类 1 小时；刷新在用户自己的 warehouse 上执行，lag 是主要成本杠杆。
- [1:03:40](https://youtu.be/Je3JeVtKfhY?t=3820) 创建后要检查 refresh mode；若查询无法增量维护，Snowflake 会通知并说明原因。
- [1:03:50](https://youtu.be/Je3JeVtKfhY?t=3830) 画面右侧展示 Snowflake-managed Apache Iceberg 表：开放格式，可被读取 Iceberg 的引擎使用，且仍应用 Snowflake Governance，无锁定。
- [1:04:09](https://youtu.be/Je3JeVtKfhY?t=3849) 用 AI_CLASSIFY 对约 200 条 claims 进行分类：damage、delay、billing、missing goods、temperature breach；画面结果显示 billing 60、delay 60、damage 40、missing 20、temperature 20。
- [1:04:33](https://youtu.be/Je3JeVtKfhY?t=3873) 用 AI_EXTRACT 读取文档：指向 stage 上的 PDF（多个发票），用自然语言描述字段，返回 JSON。
- [1:04:51](https://youtu.be/Je3JeVtKfhY?t=3891) 用 AI_COMPLETE 生成文本：基于实时汇总（live summary），为每个城市写一段简短简报（briefing）。
- [1:05:10](https://youtu.be/Je3JeVtKfhY?t=3910) Cortex AI 函数在数据所在处运行（plain SQL），沿用与其他函数相同的 role-based 访问控制，费用按 Snowflake credits 计费。
- [1:05:19](https://youtu.be/Je3JeVtKfhY?t=3919) 生产建议：文档到达时处理一次，结果存入表，并保留源数据和模型信息，以便 prompt 改进后重跑。

![Pipelines that run themselves](images/Day3/f247.jpg)

画面 [1:02:28](https://youtu.be/Je3JeVtKfhY?t=3748)：Pipelines that run themselves

![AI in plain SQL](images/Day3/f250.jpg)

画面 [1:04:05](https://youtu.be/Je3JeVtKfhY?t=3845)：AI in plain SQL

### 治理与 Agentic 层（含 MCP）

- [1:05:48](https://youtu.be/Je3JeVtKfhY?t=3948) Governance 演示：同一条 SELECT，ACCOUNTADMIN 角色看到完整 consignee 名称，LOGISTICS_ANALYST 角色只看到首词、其余以 **** 掩码。
- [1:06:10](https://youtu.be/Je3JeVtKfhY?t=3970) 掩码策略是列上的 masking policy，查询时按 session 角色求值，任何读取该列的路径都生效：worksheets、dashboards、dynamic tables、AI 函数和 agents。
- [1:06:26](https://youtu.be/Je3JeVtKfhY?t=3986) 策略本身是 SQL，可用任意条件；也支持 tag-based masking policies，一个策略保护所有带 PII 等 tag 的列，无需为不同受众复制掩码副本。
- [1:06:38](https://youtu.be/Je3JeVtKfhY?t=3998) 画面右侧展示 Data Metric Functions：按计划在表上监测 shipment events 的 freshness、duplicate count，customer payments 的 null count。
- [1:06:56](https://youtu.be/Je3JeVtKfhY?t=4016) 画面示例提问：哪个目的地总价值最高？答案为 Singapore USD 239.7B（占 APAC 20.9%），Tokyo 第二（202.1B）。
- [1:07:02](https://youtu.be/Je3JeVtKfhY?t=4022) 接下来是 agent 层，由四部分组成：受治理的 dynamic table（2000万 shipments）、定义业务名称/join/指标（如 late rate）的 LOGISTICS_SV semantic view，让 agent 不必猜测业务含义。
- [1:07:20](https://youtu.be/Je3JeVtKfhY?t=4040) SHIP_AGENT Cortex Agent 负责规划并调用工具、写 SQL、回答问题并发起延迟告警；SHIP_MCP MCP server 把该 agent 暴露给 IDE 和助手。
- [1:07:39](https://youtu.be/Je3JeVtKfhY?t=4059) SHIP_AGENT 有两个工具：Cortex Analyst（基于 Semantic View 写 SQL）和一个发起延迟告警的 stored procedure，agent 不仅能回答问题还能采取行动。
- [1:07:58](https://youtu.be/Je3JeVtKfhY?t=4078) SQL 以用户自身角色执行，masking policy 依然生效，每个回答都会展示所运行的 SQL。
- [1:08:06](https://youtu.be/Je3JeVtKfhY?t=4086) 回答质量主要取决于 semantic view，建议用真实业务问题测试并核对生成的 SQL；演示中回答为 Singapore 总价值最高。
- [1:08:26](https://youtu.be/Je3JeVtKfhY?t=4106) MCP（Model Context Protocol）是连接 AI 应用与工具的开放标准；Snowflake 托管 managed MCP server，SHIP_MCP 暴露一个运行 shipment agent 的工具。
- [1:08:47](https://youtu.be/Je3JeVtKfhY?t=4127) MCP 客户端可以是 IDE/coding agents、AI assistants、内部应用或其他 MCP clients，通过 OAuth 登录后可发现并调用工具；稍后会在 co-pilot [?] 中演示。
- [1:08:57](https://youtu.be/Je3JeVtKfhY?t=4137) 客户端从不直接接触表，agent 在 Snowflake 内部以用户权限运行，数据留在 Snowflake 中（Same RBAC, same masking, same data）。
- [1:09:03](https://youtu.be/Je3JeVtKfhY?t=4143) 实际场景示例：开发者在 IDE 里提问“哪个承运商造成 Jakarta 延误”，写修复代码的同时拿到受治理的回答，无需离开编辑器。
- [1:09:19](https://youtu.be/Je3JeVtKfhY?t=4159) agent 构建一次即可在所有客户端复用，不需要在每个工具里重复实现逻辑。

![Governed by default](images/Day3/f252.jpg)

画面 [1:05:46](https://youtu.be/Je3JeVtKfhY?t=3946)：Governed by default

![Go agentic: Ask your shipments anything](images/Day3/f254.jpg)

画面 [1:06:56](https://youtu.be/Je3JeVtKfhY?t=4016)：Go agentic: Ask your shipments anything

### 回顾、上手途径与现场演示

- [1:09:33](https://youtu.be/Je3JeVtKfhY?t=4173) 回顾四步：Modernise（T-SQL 转换并原生运行）、Automate（Dynamic Tables + Iceberg）、Infuse AI（SQL 中的 AI 函数与治理）、Go agentic（Cortex Agent + MCP 构建在同一受治理数据上）。
- [1:09:45](https://youtu.be/Je3JeVtKfhY?t=4185) 三个上手途径：用 SnowConvert AI 做迁移评估、AI 函数与 Cortex Agents 动手 workshop、以及覆盖今天每一步的 Snowflake Quickstart。
- [1:10:03](https://youtu.be/Je3JeVtKfhY?t=4203) 部分功能仍在 preview，需查阅文档确认所在 region 的可用性。
- [1:10:14](https://youtu.be/Je3JeVtKfhY?t=4214) 进入 LIVE DEMO：在 Snowflake 上实际运行。
- [1:10:29](https://youtu.be/Je3JeVtKfhY?t=4229) 演示 D1.Legacy_to_Snowflake.sql：恢复 SIMULATE_NEW_EVENTS task 模拟实时 shipment 数据流，查看转换后的 Snowflake Scripting 存储过程 DDL，并对 2000 万条 shipments 执行 USP_LOAD_DAILY_SHIPMENT_SUMMARY，查询 SHIPMENT_SUMMARY 结果。
- [1:11:11](https://youtu.be/Je3JeVtKfhY?t=4271) 演示环境：数据库 APAC_DEMO，schema MOD，用 ALTER TASK ... RESUME 恢复任务 SIMULATE_NEW_EVENTS 模拟实时 shipment 数据流。
- [1:11:26](https://youtu.be/Je3JeVtKfhY?t=4286) 该 task 的 owner 是 account admin 组（演示环境），调度为每 1 分钟执行一次，因此数据每分钟刷新。
- [1:11:50](https://youtu.be/Je3JeVtKfhY?t=4310) 用 GET_DDL('PROCEDURE', 'APAC_DEMO.MOD.USP_LOAD_DAILY_SHIPMENT_SUMMARY()') 查看由 T-SQL 转换而来的 Snowflake Scripting 存储过程，对照展示原始 legacy T-SQL（含 NOCOUNT 等语法）。
- [1:12:12](https://youtu.be/Je3JeVtKfhY?t=4332) 转换后的过程结构为 BEGIN、TRUNCATE、INSERT、SELECT，其中使用 IFF() 函数，与幻灯片讲解一致。
- [1:12:16](https://youtu.be/Je3JeVtKfhY?t=4336) 脚本在 2000 万条 shipment 上执行存储过程（CALL USP_LOAD_DAILY_SHIPMENT_SUMMARY），结果从 SHIPMENT_SUMMARY 按 total_value 降序查询。
- [1:12:34](https://youtu.be/Je3JeVtKfhY?t=4354) 存储过程执行完成，表示 2000 万条 shipment 报告已加载到 SHIPMENT_SUMMARY。
- [1:12:40](https://youtu.be/Je3JeVtKfhY?t=4360) 查询结果展示 shipment 详情、total_value 与 late count。
- [1:12:48](https://youtu.be/Je3JeVtKfhY?t=4368) 进入 D2_Pipelines.sql，演示流水线中的两个 Dynamic Table：DT_DEST_SUMMARY 与下游的 DT_SHIPMENT_ENRICHED。
- [1:13:01](https://youtu.be/Je3JeVtKfhY?t=4381) 两个 Dynamic Table 的 TARGET_LAG 均设为 1 分钟；enriched 是下游表，仅在请求时才取数据。
- [1:13:15](https://youtu.be/Je3JeVtKfhY?t=4395) 刷新模式为 incremental；注意 scheduling state 必须是 active，若为 suspended 就拿不到实时数据。
- [1:13:38](https://youtu.be/Je3JeVtKfhY?t=4418) 用 GET_DDL('DYNAMIC_TABLE', 'APAC_DEMO.MOD.DT_DEST_SUMMARY') 查看 DDL：TARGET_LAG 1 分钟、增量刷新、使用一个 X-Small 专用 warehouse。
- [1:13:59](https://youtu.be/Je3JeVtKfhY?t=4439) 通过 Before/After 对比查询（夜间全量重载 vs Dynamic Table）和 Query History 展示增量效果：三四分钟内 shipment 增加了约 1000 条 [?]。
- [1:14:42](https://youtu.be/Je3JeVtKfhY?t=4482) 可用 SHOW DYNAMIC TABLES IN SCHEMA APAC_DEMO.MOD 查看表详情，确认 Iceberg 表标记为 yes。
- [1:15:18](https://youtu.be/Je3JeVtKfhY?t=4518) 进入 D3_AI_In_SQL.sql，主题为在纯 SQL 中使用 AI（AI in plain SQL）。
- [1:15:27](https://youtu.be/Je3JeVtKfhY?t=4527) 对比关键词规则与 AI 分类：200 条 claims 中规则与 AI 结果一致的有 160 条，约 40 条被规则标为 unclassified。
- [1:15:36](https://youtu.be/Je3JeVtKfhY?t=4536) 40 条 unclassified 的 claims 用关键词规则拿不到信息，而 AI_CLASSIFY 能将其分类（如分类为 delay）。
- [1:15:46](https://youtu.be/Je3JeVtKfhY?t=4546) D3 文件还预告了 AI_EXTRACT：从发票 PDF 中提取信息的用法。
- [1:15:50](https://youtu.be/Je3JeVtKfhY?t=4550) AI_CLASSIFY 能识别规则漏掉的类别，如 cargo 改道无 ETA 归为 delay，货物在港口等待受损归为 damage。
- [1:16:14](https://youtu.be/Je3JeVtKfhY?t=4574) 用 AI_EXTRACT 配合 TO_FILE 从 stage APAC_DEMO.AI_INVOICES 读取发票 PDF INV-079.pdf，按 responseFormat 提取 invoice_number、hs_codes、total_usd 等字段。
- [1:16:30](https://youtu.be/Je3JeVtKfhY?t=4590) 展示样例发票：PACIFIC FREIGHT SERVICES 的 INV-079，开票日期 2026-07-03，收货方 Harbour Foods Pty Ltd，目的港 Mumbai，总额 134,518 美元。
- [1:16:38](https://youtu.be/Je3JeVtKfhY?t=4598) 用 AI_COMPLETE 基于实时摘要生成目的地简报：Singapore 处理约 250 万票货物、价值 2397 亿美元，有约 585K 延迟、延迟率 23.4%。
- [1:17:03](https://youtu.be/Je3JeVtKfhY?t=4623) Jakarta 简报：处理 2.5M 票、价值 $113.78 [?]，延迟率 23.4% [?]，建议做根因分析并将延迟率降到 15% 以下。
- [1:17:11](https://youtu.be/Je3JeVtKfhY?t=4631) 进入 D4_Governance.sql，主题是 AI 之上的治理（Governed by default）。

![LIVE DEMO SEE IT RUN ON SNOWFLAKE](images/Day3/f260.jpg)

画面 [1:10:14](https://youtu.be/Je3JeVtKfhY?t=4214)：LIVE DEMO SEE IT RUN ON SNOWFLAKE

![D1.Legacy_to_Snowflake.sql](images/Day3/f261.jpg)

画面 [1:10:29](https://youtu.be/Je3JeVtKfhY?t=4229)：D1.Legacy_to_Snowflake.sql

### 治理：Masking Policy 演示

- [1:17:16](https://youtu.be/Je3JeVtKfhY?t=4636) DESCRIBE MASKING POLICY APAC_DEMO_GOV.MASK_CONSIGNEE：当角色满足条件时显示完整值，否则只显示部分值（前几位加星号）。
- [1:17:30](https://youtu.be/Je3JeVtKfhY?t=4650) 演示查询 DT_SHIPMENT_ENRICHED：Administrator / ACCOUNTADMIN 角色可见完整 consignee 值，切换 LOGISTICS_ANALYST 角色后 CURRENT_ROLE() 显示当前角色，但 consignee 名称已被脱敏。

### Agent 与语义模型准备

- [1:18:07](https://youtu.be/Je3JeVtKfhY?t=4687) 查看数据质量检查：针对 shipment events 的重复计数（duplicate count）、新鲜度（freshness）及其调度安排。
- [1:18:16](https://youtu.be/Je3JeVtKfhY?t=4696) 以往需要手写 SQL 查询最差延迟交货和涉及哪些承运商，现在有 AI agent 就不必手写了。
- [1:18:36](https://youtu.be/Je3JeVtKfhY?t=4716) 展示已创建的语义视图 LOGISTICS_SV，查看其中的业务维度（dimensions）和指标（metrics），包含承运商详情和数据类型。
- [1:18:38](https://youtu.be/Je3JeVtKfhY?t=4718) D5_Agent.sql 中演示查询：dest_rate 与 DT_SHIPMENT_ENRICHED 按 dest join，按 carrier_late 降序取前 3。
- [1:19:03](https://youtu.be/Je3JeVtKfhY?t=4743) 展示 agent 详情：已创建的 agent 是 SHIP_AGENT，owner 为 ACCOUNTADMIN。
- [1:19:22](https://youtu.be/Je3JeVtKfhY?t=4762) D5_Agent.sql 中展示 RAISE_DELAY_ALERT(STRING, STRING) 存储过程作为 agent 的 action tool；查询 DELAY_ALERTS 表结果为空，说明当前没有已触发的警报。

![Go agentic: Ask your shipments anything](images/Day3/f254.jpg)

画面 [1:06:56](https://youtu.be/Je3JeVtKfhY?t=4016)：Go agentic: Ask your shipments anything

### CoWork 中向 SHIP_AGENT 提问

- [1:19:41](https://youtu.be/Je3JeVtKfhY?t=4781) Agent 回答总货值最高目的地为 Singapore（约 2397 亿），其后依次为 Tokyo、Sydney、Seoul、Mumbai 等，并说明未加日期过滤。
- [1:19:46](https://youtu.be/Je3JeVtKfhY?t=4786) 在 CoWork 中使用 SHIP_AGENT 提问货运相关问题，例如哪个目的地的延迟交货率最高。
- [1:20:12](https://youtu.be/Je3JeVtKfhY?t=4812) Agent 按延迟交货率返回结果，Jakarta 延迟率最高，并附有延迟数量和货运总数。
- [1:20:39](https://youtu.be/Je3JeVtKfhY?t=4839) 演示通过 agent 调用 RAISE_DELAY_ALERT 为 Jakarta 触发延迟警报，原因注明 Jakarta 延迟交货率最高。

### Dynamic Table 与 MCP

- [1:20:50](https://youtu.be/Je3JeVtKfhY?t=4850) 展示 DT_DEST_SUMMARY（Dynamic Table）详情：State Active、Refresh Mode Incremental、Rows 8，Target Lag 1m，Current Lag 11s，Max Lag 18m 29s，血缘为 DT_SHIPMENT_ENRICHED → DT_DEST_SUMMARY，取代夜间 truncate/reload。
- [1:21:05](https://youtu.be/Je3JeVtKfhY?t=4865) 转到 SHIP_MCP MCP server：SHOW GRANTS 显示 OWNERSHIP 与 USAGE 权限授予 Cortex Agent server。
- [1:21:23](https://youtu.be/Je3JeVtKfhY?t=4883) MCP server 端点格式为 account URL + /api/v2/databases/{db}/schemas/{schema}/mcp-servers/{server}，本例为 APAC_DEMO.AGENTS.SHIP_MCP。

![Open to your AI ecosystem: MCP](images/Day3/f255.jpg)

画面 [1:08:22](https://youtu.be/Je3JeVtKfhY?t=4102)：Open to your AI ecosystem: MCP

### APAC Control Tower 应用演示

- [1:21:46](https://youtu.be/Je3JeVtKfhY?t=4906) 演示基于 Snowflake App Runtime 构建的 'APAC Control Tower' 应用，可查看延迟警报及各目的地情况。
- [1:22:04](https://youtu.be/Je3JeVtKfhY?t=4924) 应用首页显示总体指标：Shipments 20.1M、Value $1.2T、Late/overall 14.2%，Jakarta 延迟率 23.5% 最高，Monsoon Logistics 承担其中大部分。
- [1:22:08](https://youtu.be/Je3JeVtKfhY?t=4928) 各目的地延迟率：Jakarta 23.5%（$114.1B）、Manila 20.4%、Mumbai 17.5%、Auckland 13.5%、Seoul 11.5%、Sydney 10.5%、Tokyo 9.5%、Singapore 7.5%（$240.1B）。
- [1:22:14](https://youtu.be/Je3JeVtKfhY?t=4934) 应用中展示 agent 触发的延迟警报：Jakarta 延迟率 23.50%（约 589K/2.51M），约为 Singapore 7.47% 的 3 倍，并附 AI briefing 建议做根因分析和对高价值货物加急路由。
- [1:22:20](https://youtu.be/Je3JeVtKfhY?t=4940) 说明该应用内也支持直接提问，看板使用之前创建的同一个 agent（SHIP_AGENT）。
- [1:22:37](https://youtu.be/Je3JeVtKfhY?t=4957) 应用中 The fleet 页面按承运商显示延迟率（从差到好）：Monsoon Logistics 17.9%（陆运，3.3M 件，$191.9B）、Kiwi Freight 15.9%、Lion Ocean Lines 12.9%、Southern Cross Shipping 12.9%。

### Agent Studio 与 Dynamic Table 运维

- [1:22:54](https://youtu.be/Je3JeVtKfhY?t=4974) 回到 Agent Studio 展示 SHIP_AGENT 配置：readiness 43%，近 7 天 8 个会话、742,214 tokens、1 个活跃用户。
- [1:23:10](https://youtu.be/Je3JeVtKfhY?t=4990) 查看 DT_DEST_SUMMARY 的 Graph 标签页，展示数据从 DT_SHIPMENT_ENRICHED 流向 DT_DEST_SUMMARY；Lag Metrics：达标率 95.8%、Current Lag 11s、Target Lag 1m、Max Lag 18m 29s。
- [1:23:18](https://youtu.be/Je3JeVtKfhY?t=4998) 展示 Dynamic Table 的 Refresh history，可查看每次刷新的源数据时间戳、触发方式和刷新时长。

### 总结与后续资源

- [1:23:54](https://youtu.be/Je3JeVtKfhY?t=5034) 回到演示文稿，总结已覆盖：遗留流水线现代化、SQL 中的 AI、基于 masking policy 的治理。
- [1:24:49](https://youtu.be/Je3JeVtKfhY?t=5089) 回顾整个演示路径：遗留迁移到 Snowflake、实时流水线、SQL 中的 AI、基于 masking policy 的治理、创建 agent、最后是应用。
- [1:25:12](https://youtu.be/Je3JeVtKfhY?t=5112) 总结：从夜间 SQL Server Job 出发，最终得到内嵌 agent 的受治理业务应用，全部基于同一份数据，数据从不离开 Snowflake。
- [1:25:24](https://youtu.be/Je3JeVtKfhY?t=5124) 后续资源：Snowflake 文档覆盖演示中的每个功能，并提供可逐步跟随的 quickstart 指南。
- [1:25:39](https://youtu.be/Je3JeVtKfhY?t=5139) 可以创建试用账号，并免费使用 SnowConvert。

![Modernising Legacy Pipelines with AI Agent](images/Day3/f360.jpg)

画面 [1:23:46](https://youtu.be/Je3JeVtKfhY?t=5026)：Modernising Legacy Pipelines with AI Agent


## 8. 遗留流水线演讲结束：Q&A 与主持人回顾

### 概要

Kanad Jadhav 的演示结束，主持人 Travis Murphy 回顾了从遗留迁移到 CoWork 与自定义应用的完整路径，并转达观众关于 SQL 迁移是否使用 AI 的提问，Kanad 确认全部在 Snowflake 内用 AI 完成。

### 演讲回顾与迁移方式问答

- [1:26:04](https://youtu.be/Je3JeVtKfhY?t=5164) Travis 回顾：本场核心是遗留迁移到 Snowflake，结尾展示了 Snowflake CoWork 以及带地图的自定义应用。
- [1:26:20](https://youtu.be/Je3JeVtKfhY?t=5180) 自定义应用提供完整聊天体验，全部通过 MCP 实现。
- [1:26:35](https://youtu.be/Je3JeVtKfhY?t=5195) 观众 Pradeep 提问：遗留 SQL 到 SnowSQL 的转换是否用了 AI、迁移流程如何。
- [1:26:50](https://youtu.be/Je3JeVtKfhY?t=5210) Kanad 回答：演示中所有环节都在 Snowflake 内完成，未使用 SQL Server；SQL 转换是用 AI 完成的。

### Iceberg 在迁移流程中的角色

- [1:27:16](https://youtu.be/Je3JeVtKfhY?t=5236) Travis 转达观众提问：Iceberg 在 SnowConvert AI 流程中扮演什么角色。
- [1:27:28](https://youtu.be/Je3JeVtKfhY?t=5248) Kanad 回答：Iceberg table 用于存储数据，具体细节他会在聊天中补充说明。
- [1:27:43](https://youtu.be/Je3JeVtKfhY?t=5263) Iceberg 与 Dynamic Tables 配合使用，数据每次刷新，不需要搬移数据。
- [1:27:56](https://youtu.be/Je3JeVtKfhY?t=5276) Travis 补充：Iceberg 是开放标准，适合 lakehouse 架构和多工具使用场景，不只 Snowflake 使用，其他工具（如应用示例）也可读取数据。
- [1:28:12](https://youtu.be/Je3JeVtKfhY?t=5292) Travis 提到前几天还有更多关于 Iceberg 的内容，并请 Kanad 分享日常工作。

![Modernising Legacy Pipelines with an AI Coding Agent: From Legacy SQL to](images/Day3/f390.jpg)

画面 [1:30:46](https://youtu.be/Je3JeVtKfhY?t=5446)：Modernising Legacy Pipelines with an AI Coding Agent: From Legacy SQL to AI-Ready Data on Snowflake

### Kanad 的日常工作与 AI 应用

- [1:28:28](https://youtu.be/Je3JeVtKfhY?t=5308) Kanad 分享日常主要使用 CoCo，也开始使用新发布的 CoCo bots。
- [1:28:53](https://youtu.be/Je3JeVtKfhY?t=5333) Kanad 分享日常工作：主要在复杂问题或升级（escalation）时介入，团队使用 AI 和 CoCo 的频率大幅提升。
- [1:29:08](https://youtu.be/Je3JeVtKfhY?t=5348) 多数遗留系统已被自动化替代或升级，因此能更快获得答案。
- [1:29:23](https://youtu.be/Je3JeVtKfhY?t=5363) 可通过 connections 获取客户账户的全部信息，让 CoCo 复现问题，这些以前都靠手工完成。
- [1:29:39](https://youtu.be/Je3JeVtKfhY?t=5379) 迁移工作也是类似：内部工具连接客户账户获取需要迁移的内容，后续步骤也借助 AI 完成。
- [1:30:06](https://youtu.be/Je3JeVtKfhY?t=5406) Travis 提到 Snowflake 用 CoCo 处理技术支持工单，在支持解决时间等指标上有不错的度量数据。

### 资料获取与后续活动

- [1:31:33](https://youtu.be/Je3JeVtKfhY?t=5493) 有观众在聊天中询问演示代码能否获取；Travis 回答：多数演示是为本次活动定制的，不便公开分享。
- [1:32:06](https://youtu.be/Je3JeVtKfhY?t=5526) Quickstarts 提供端到端现成教程，组织和个人可直接上手学习。
- [1:33:42](https://youtu.be/Je3JeVtKfhY?t=5622) 亚太区还有 Discover AI 活动，明年初举办，画面显示每六个月一次。
- [1:34:13](https://youtu.be/Je3JeVtKfhY?t=5653) 不提供幻灯片下载，但会提供带时间戳和标记的全程录像链接，可直接跳转到感兴趣的场次。
- [1:35:06](https://youtu.be/Je3JeVtKfhY?t=5706) 今天已是 Dev Days APJ 2026 最后一天，后续还有专家场次、行业场次（data superheroes 分享）以及今天稍后的 hands-on lab。

![DAY 3 - Build and Use AI Agents](images/Day3/f404.jpg)

画面 [1:35:34](https://youtu.be/Je3JeVtKfhY?t=5734)：DAY 3 - Build and Use AI Agents

![Modernising Legacy Pipelines with an AI Coding Agent: From Legacy SQL to](images/Day3/f406.jpg)

画面 [1:35:47](https://youtu.be/Je3JeVtKfhY?t=5747)：Modernising Legacy Pipelines with an AI Coding Agent: From Legacy SQL to AI-Ready Data on Snowflake


## 9. Build and Deploy Apps at Lightning Speed：Tony Schofield 演讲开场

### 概要

主持人 Travis Murphy 介绍 Snowflake 高级解决方案工程师 Tony Schofield，主讲如何以极快速度构建和部署应用，属于 Day 3「Build and Use AI Agents」议程的第三场。

### 开场介绍与 Snowflake Apps 全景

- [1:36:05](https://youtu.be/Je3JeVtKfhY?t=5765) Travis 表示要给 Tony 尽量多的时间，因为「以极快速度构建应用」是个很酷的话题。
- [1:36:19](https://youtu.be/Je3JeVtKfhY?t=5779) Tony 表示如今把想法以惊人速度推向生产的能力是巨大的解锁，话题令人兴奋。
- [1:36:50](https://youtu.be/Je3JeVtKfhY?t=5810) Travis 正式介绍讲者 Tony Schofield：Snowflake Solution Engineer、领域专家，并请观众在实时聊天中继续提问。
- [1:37:05](https://youtu.be/Je3JeVtKfhY?t=5825) 幕后团队在实时聊天中提供本地语言回复，Travis 视时间情况回来做 Q&A。
- [1:37:47](https://youtu.be/Je3JeVtKfhY?t=5867) 演讲时长约 30-45 分钟，希望以轻松有趣的方式为下午的议程提神。
- [1:38:19](https://youtu.be/Je3JeVtKfhY?t=5899) 主题聚焦 Snowflake apps，尤其是 data applications——位于 notebooks/数据科学与 BI 工具之间的甜蜜点，常用于快速解决 ad hoc 问题。
- [1:38:44](https://youtu.be/Je3JeVtKfhY?t=5924) Snowflake 的三个目标：用你喜爱的 AI 工具构建、轻松部署到 Snowflake、默认企业级（enterprise-ready by default）。
- [1:38:59](https://youtu.be/Je3JeVtKfhY?t=5939) 应用分类：内部企业应用（Data Apps 用 Streamlit in Snowflake；Full-Stack Apps 用 Snowflake App Runtime）与可货币化的第三方应用（Native App Framework 分发的 Distributed Data Products）。
- [1:39:00](https://youtu.be/Je3JeVtKfhY?t=5940) Streamlit in Snowflake 是过去谈 Data Apps 时的传统方案，多数观众可能已接触过。
- [1:39:15](https://youtu.be/Je3JeVtKfhY?t=5955) 上一位讲者演示的应用实际是 Snowflake App Runtime 应用，本场将现场用 Agent 构建一个同类应用。
- [1:39:31](https://youtu.be/Je3JeVtKfhY?t=5971) 应用、搜索服务、agents 都正在成为 data products 的一部分，可共享、可上 marketplace（内部和外部），可用于货币化，也可在多 Snowflake 账户的组织内像共享底层表一样共享。

![Modernising Legacy Pipelines with an AI Coding Agent: From Legacy SQL to](images/Day3/f406.jpg)

画面 [1:35:47](https://youtu.be/Je3JeVtKfhY?t=5747)：Modernising Legacy Pipelines with an AI Coding Agent: From Legacy SQL to AI-Ready Data on Snowflake

![Build and Deploy Apps at Lightning Speed](images/Day3/f407.jpg)

画面 [1:36:13](https://youtu.be/Je3JeVtKfhY?t=5773)：Build and Deploy Apps at Lightning Speed

![WHAT'S NEW: BUILD AND DEPLOY APPS AT LIGHTNING SPEED](images/Day3/f411.jpg)

画面 [1:37:39](https://youtu.be/Je3JeVtKfhY?t=5859)：WHAT'S NEW: BUILD AND DEPLOY APPS AT LIGHTNING SPEED

![Snowflake Apps Are Data-Intensive Apps Built and Deployed on the Platform That](images/Day3/f413.jpg)

画面 [1:38:20](https://youtu.be/Je3JeVtKfhY?t=5900)：Snowflake Apps Are Data-Intensive Apps Built and Deployed on the Platform That Connects All Your Data

![Internal Apps + 3rd party Distribution](images/Day3/f416.jpg)

画面 [1:38:59](https://youtu.be/Je3JeVtKfhY?t=5939)：Internal Apps + 3rd party Distribution

### Vibe-Coding 风险与演示背景

- [1:40:10](https://youtu.be/Je3JeVtKfhY?t=6010) 当下的挑战：构建成本几乎降为零——prompt 给 agent，去喝杯咖啡回来就有了初版，构建能力不再是被门槛化的东西。
- [1:40:38](https://youtu.be/Je3JeVtKfhY?t=6038) Vibe-coded 应用的风险：很多企业工具会输出内嵌 JSON 块的漂亮 HTML 报告，其中包含全部企业数据，这不符合企业级要求。
- [1:40:57](https://youtu.be/Je3JeVtKfhY?t=6057) 这类应用造成治理盲区和新型数据孤岛，有时组织甚至没有意识到。
- [1:41:10](https://youtu.be/Je3JeVtKfhY?t=6070) Tony 切换到 Snowflake 演示账户，演示如何在 Snowflake 上构建内部企业应用，主题是 North Pole Mission Control（圣诞礼物运营）。
- [1:41:41](https://youtu.be/Je3JeVtKfhY?t=6101) 已为该演示准备了合成数据集：摄入了北极 ERP 数据，包括劳动力预测、驯鹿可用性和北极经济情况；包含 wish list、生产、物料、交付等运营北极所需的信息。
- [1:42:16](https://youtu.be/Je3JeVtKfhY?t=6136) 演示的业务问题：COO 来问「Tony，我们准备好迎接圣诞节了吗？」
- [1:42:22](https://youtu.be/Je3JeVtKfhY?t=6142) Tony 决定今年不再写一堆 SQL 和报告，而是直接构建一个应用来回答 COO 的问题。
- [1:45:12](https://youtu.be/Je3JeVtKfhY?t=6312) 数据集来自 Kaggle 竞赛，为合成数据、Creative Commons 许可，观众可自行取用娱乐。
- [1:45:26](https://youtu.be/Je3JeVtKfhY?t=6326) Tony 最喜欢 2020 年 Candy cane supply crisis：当年仅交付约 65.8% 的礼物。

![Vibe-Coding Is Outpacing Enterprise Governance](images/Day3/f419.jpg)

画面 [1:40:10](https://youtu.be/Je3JeVtKfhY?t=6010)：Vibe-Coding Is Outpacing Enterprise Governance

![BUILDING INTERNAL ENTERPRISE APPS ON SNOWFLAKE](images/Day3/f424.jpg)

画面 [1:41:11](https://youtu.be/Je3JeVtKfhY?t=6071)：BUILDING INTERNAL ENTERPRISE APPS ON SNOWFLAKE

![Part 1 · What's in the ledger](images/Day3/f428.jpg)

画面 [1:42:07](https://youtu.be/Je3JeVtKfhY?t=6127)：Part 1 · What's in the ledger

### 用 Agent 构建 North Pole 应用

- [1:42:38](https://youtu.be/Je3JeVtKfhY?t=6158) 演示使用普通聊天 prompt，不用 Cortex Code Desktop，直接在当前工作区的 Cortex Code 中执行。
- [1:42:59](https://youtu.be/Je3JeVtKfhY?t=6179) Prompt 要求构建 Next.js 应用 North Pole Mission Control，供 COO 团队做出圣诞 Go/No Go 决策。
- [1:43:24](https://youtu.be/Je3JeVtKfhY?t=6204) Prompt 中提示了可用的数据产品，全部限定在 NORTH_POLE_CURATED：MC_SEASON_STATUS、MC_CATEGORY_READINESS、MC_MATERIAL_RISK。
- [1:43:27](https://youtu.be/Je3JeVtKfhY?t=6207) 本可以更明确，比如用 app 符号定位目标、或附加 Snowflake skill，但 Tony 希望 agent 自己识别。
- [1:43:48](https://youtu.be/Je3JeVtKfhY?t=6228) Prompt 还包含 theming 要求（Santa's study），因为界面不好看 COO 不会接受。
- [1:44:06](https://youtu.be/Je3JeVtKfhY?t=6246) Agent 判断 prompt 较复杂，先拆解成计划（plan），Tony 看后直接回复 proceed，这就是闪电速度构建应用的全部操作。
- [1:44:36](https://youtu.be/Je3JeVtKfhY?t=6276) 部署时将应用命名为 NORTH_POLE_MISSION_CONTROL_V2，因为已有上一版本。
- [1:44:56](https://youtu.be/Je3JeVtKfhY?t=6296) Agent 已快速在 workspace 中搭建好 Next.js 应用脚手架并持续构建各组件。
- [1:45:51](https://youtu.be/Je3JeVtKfhY?t=6351) Tony 在 notebook 中查询 MC_SEASON_STATUS：当前履约率约 97.15%，距圣诞节仅剩 15 天。
- [1:46:05](https://youtu.be/Je3JeVtKfhY?t=6365) 发现新品 Snowflake Plush Bears 的预计履约率远落后于预期，是当前最令人担心的品类。
- [1:46:20](https://youtu.be/Je3JeVtKfhY?t=6380) Agent 已完成数据层和查询 API，正在生成主题与布局（8 files changed +337 -132）。
- [1:46:36](https://youtu.be/Je3JeVtKfhY?t=6396) 数据分析与应用构建可以并行进行，先建展示层反而有助于多任务推进、加快交付。
- [1:46:45](https://youtu.be/Je3JeVtKfhY?t=6405) 图表 'Toy lines, worst first' 展示各玩具产线状态；Aurora Projector 为 AT RISK。
- [1:47:06](https://youtu.be/Je3JeVtKfhY?t=6426) Agent 分析 Snowflake Plush Bear 落后原因：该品类的愿望清单从 10 月起脱离去年趋势并持续攀升。
- [1:47:16](https://youtu.be/Je3JeVtKfhY?t=6436) 缺口原因：愿望清单今年暴涨，而产量仍按往年节奏爬坡，导致供给不足。
- [1:47:40](https://youtu.be/Je3JeVtKfhY?t=6460) 分析加班方案：利用劳动力数据评估加班能否补齐产能，这是 COO Agent 调用的同一 what-if 工具。
- [1:47:42](https://youtu.be/Je3JeVtKfhY?t=6462) SQL 调用 WHAT_IF_OVERTIME 模拟 10%/30%/50%/100% 加班情景。
- [1:47:53](https://youtu.be/Je3JeVtKfhY?t=6473) Agent 构建已接近预览阶段（12 files changed +822 -417），安装依赖中。
- [1:48:06](https://youtu.be/Je3JeVtKfhY?t=6486) app.yaml 配置：version 2、runtime node、name NORTH_POLE_MISSION_CONTROL_V2、database DEMO、compute_resource SERVERLESS。
- [1:48:12](https://youtu.be/Je3JeVtKfhY?t=6492) 系统提示已存在同名应用，部署将覆盖旧应用，Tony 输入 'proceed' 继续。
- [1:48:18](https://youtu.be/Je3JeVtKfhY?t=6498) 结论：即便采取激进的 50% 额外加班，履约率也只能再提升约 0.7%。
- [1:48:28](https://youtu.be/Je3JeVtKfhY?t=6508) 应用内也在运行同样的 WHAT_IF_OVERTIME 查询，如 10% 加班恢复 31934 件玩具。
- [1:48:40](https://youtu.be/Je3JeVtKfhY?t=6520) 节目开始才几分钟，边讲解边构建就已得到一个相当可看的应用。

![PROMPT 1 - Build the app](images/Day3/f429.jpg)

画面 [1:42:36](https://youtu.be/Je3JeVtKfhY?t=6156)：PROMPT 1 - Build the app

![Fixing Error in Cell and Verifying](images/Day3/f434.jpg)

画面 [1:42:53](https://youtu.be/Je3JeVtKfhY?t=6173)：Fixing Error in Cell and Verifying

![app.yml](images/Day3/f449.jpg)

画面 [1:44:56](https://youtu.be/Je3JeVtKfhY?t=6296)：app.yml

![Twenty Christmas Eves](images/Day3/f459.jpg)

画面 [1:45:32](https://youtu.be/Je3JeVtKfhY?t=6332)：Twenty Christmas Eves

### 应用演示与部署治理

- [1:48:43](https://youtu.be/Je3JeVtKfhY?t=6523) 应用主界面：'Christmas Eve Decree - 15 Days Remaining'，状态 AT RISK，4 项条件中 1 项未满足。
- [1:49:14](https://youtu.be/Je3JeVtKfhY?t=6554) GO 规则：无品类落后交付、魔法储备足够、雪橇就绪、预计履约率高于 95%。
- [1:49:27](https://youtu.be/Je3JeVtKfhY?t=6567) AT RISK 原因：Snowflake Plush Bear 为 BEHIND，预计履约率仅 62%，同比 +66.4%。
- [1:49:34](https://youtu.be/Je3JeVtKfhY?t=6574) 仪表盘内置 callouts（标注说明），可直接向组织其他人展示并说明需要采取行动。
- [1:49:42](https://youtu.be/Je3JeVtKfhY?t=6582) Wish-list Ledger 显示 Aurora Projector 状态 At risk，预计履约率 90.4%。
- [1:49:49](https://youtu.be/Je3JeVtKfhY?t=6589) Toy readiness 面板：25 个品类按最差优先排列，含 Supply risk 展示。
- [1:50:00](https://youtu.be/Je3JeVtKfhY?t=6600) 应用是响应式的，COO 在手机上也能查看。
- [1:50:01](https://youtu.be/Je3JeVtKfhY?t=6601) 关键指标：预计履约率 97.15%、库存覆盖 93.5%、魔法覆盖 2.46x、雪橇利用率 79.2%。
- [1:50:28](https://youtu.be/Je3JeVtKfhY?t=6628) 应用由 agent 构建，Tony 展开应用对象查看 components 以修改代码。
- [1:51:11](https://youtu.be/Je3JeVtKfhY?t=6671) Tony 在 mission-control.tsx 组件中查找 season 2026 的定义，一度找错组件后在 North Pole 组件中找到。
- [1:51:38](https://youtu.be/Je3JeVtKfhY?t=6698) 直接修改 HTML 中的年份并保存，应用支持 hot reloading，传统 Web 开发者也能与 agent 协作修改代码。
- [1:51:57](https://youtu.be/Je3JeVtKfhY?t=6717) 应用当前只在个人 workspace 中运行，Tony 让 CoCo 帮忙 deploy。
- [1:52:11](https://youtu.be/Je3JeVtKfhY?t=6731) 部署为 Snowflake 应用后，账号的所有 governance 自动适用，部署对象可关联 RBAC，确保只有正确的人有访问权限。
- [1:52:26](https://youtu.be/Je3JeVtKfhY?t=6746) 部署后自动继承账号已有的 masking policy 等数据治理能力。
- [1:52:50](https://youtu.be/Je3JeVtKfhY?t=6770) 几分钟内从零构建并运行了一个完整的 Next.js 应用；只需描述想要的应用外观、数据与问题，无需复杂提示词。
- [1:53:21](https://youtu.be/Je3JeVtKfhY?t=6801) 应用在数据旁边运行，不复制数据、不建 API、不碰基础设施，所有查询以访问应用的用户身份执行。
- [1:53:36](https://youtu.be/Je3JeVtKfhY?t=6816) 自动继承账号的 SSO、role-based access 和 audit logging，无需额外配置。
- [1:54:11](https://youtu.be/Je3JeVtKfhY?t=6851) App Runtime 应用填补了简单 Streamlit 应用与完整 Web 应用之间的空白，正成为流行工具。

![PROMPT 1 - Build the app](images/Day3/f445.jpg)

画面 [1:44:27](https://youtu.be/Je3JeVtKfhY?t=6267)：PROMPT 1 - Build the app

![North Pole Mission Control - exploring the data](images/Day3/f448.jpg)

画面 [1:44:47](https://youtu.be/Je3JeVtKfhY?t=6287)：North Pole Mission Control - exploring the data

![north_pole_explore.ipynb](images/Day3/f461.jpg)

画面 [1:45:54](https://youtu.be/Je3JeVtKfhY?t=6354)：north_pole_explore.ipynb

![North Pole Mission Control Next Is Go No...](images/Day3/f464.jpg)

画面 [1:46:04](https://youtu.be/Je3JeVtKfhY?t=6364)：North Pole Mission Control Next Is Go No... Fixing Error in Cell and Verifying

### Streamlit 增强与数据产品分发

- [1:54:48](https://youtu.be/Je3JeVtKfhY?t=6888) 演示 App Gallery：Apps 页面共 48 个应用，应用极易被发现和访问。
- [1:55:05](https://youtu.be/Je3JeVtKfhY?t=6905) 同样的功能也可用于构建 Streamlit 应用；本次是特意指定要 Next.js 应用。
- [1:55:05](https://youtu.be/Je3JeVtKfhY?t=6905) Streamlit 新增强：用 Cortex Code、Git 集成和现代浏览器编辑器更快迭代；Streamlit on Containers 提供容器原生性能；viewer links 支持从 IDP 启动应用。
- [1:55:20](https://youtu.be/Je3JeVtKfhY?t=6920) Streamlit 在 workspaces 中的集成有很多改进；熟悉 Python 的话 Streamlit 可能比 Web 应用更容易上手。
- [1:55:42](https://youtu.be/Je3JeVtKfhY?t=6942) CoCo 获取方式：Try CoCo CLI、Try CoCo Desktop、In Snowsight；另有 Streamlit in Workspaces、Viewer links 等能力。
- [1:55:55](https://youtu.be/Je3JeVtKfhY?t=6955) 现在可以在 Marketplace listings 中包含应用；Cortex Search Services、Agents、Applications 都可成为数据产品的一部分。
- [1:56:05](https://youtu.be/Je3JeVtKfhY?t=6965) 应用分发架构：Provider 账号经 Snowflake Marketplace（Public/Private listing）分发到 Consumer 账号，有共享遥测；Native Apps 是可变现的跨云全球应用。
- [1:56:09](https://youtu.be/Je3JeVtKfhY?t=6969) Snowflake 大大拓宽了「数据」的定义：非结构化文档、视频、Excel 表格都是数据，data sharing 的含义也被放宽。
- [1:56:37](https://youtu.be/Je3JeVtKfhY?t=6997) 数据产品不再只是被治理好的一张表，Snowflake 允许把更多内容打包为数据产品。
- [1:56:47](https://youtu.be/Je3JeVtKfhY?t=7007) 可从 Consumer 账号直接向应用 Provider 回传数据——基于 Snowflake 共享基础设施，Consumer 审批一切并保持数据隔离。
- [1:56:49](https://youtu.be/Je3JeVtKfhY?t=7009) 应用可在特定环境中对数据执行操作，建议联系 Snowflake 账号团队深入了解。
- [1:57:17](https://youtu.be/Je3JeVtKfhY?t=7037) Enriched Data Products 可将数据与代码一起打包——tables、views、notebooks、Cortex agents 和 custom tools 全部用单个 YAML 文件定义，一条命令即可从 listing 到上线。

### 收尾总结

- [2:07:37](https://youtu.be/Je3JeVtKfhY?t=7657) Tony 开始收尾演示，表示接下来可以回答一些问题。
- [2:07:50](https://youtu.be/Je3JeVtKfhY?t=7670) Tony 总结演示展示了 App Runtime 的能力以及上手有多简单。
- [2:08:16](https://youtu.be/Je3JeVtKfhY?t=7696) Travis 称赞以演示为主的方式消除了神秘感，打消了"会不会弄坏东西"的顾虑。
- [2:08:31](https://youtu.be/Je3JeVtKfhY?t=7711) 整个演示都在云端完成，全部在 Snowsight 网页界面中操作，没有使用桌面端 agent 或桌面编程助手。

### 随时随地在 Snowsight 中用 CoCo 编程

- [2:08:48](https://youtu.be/Je3JeVtKfhY?t=7728) Travis 指出这意味着可以随处工作，甚至用手机在 Snowsight 中配合 CoCo 编程。

![Snowflake Apps Are Data-Intensive Apps Built and Deployed on the Platform That](images/Day3/f413.jpg)

画面 [1:38:20](https://youtu.be/Je3JeVtKfhY?t=5900)：Snowflake Apps Are Data-Intensive Apps Built and Deployed on the Platform That Connects All Your Data


## 10. Agentic Native Apps：为应用添加 Cortex Agent 聊天面板

### 概要

Tony 讲解 Native Apps 正走向 Agentic：用自然语言交互替代文档和 UI，应用内 agent 可被 CoWork 调用、也可通过 inter-agent 与 MCP 协议被其他 agent 调用，Consumer 通过 RBAC 和 RCR 保持控制。随后演示用第二个 prompt 为 North Pole Mission Control 应用添加基于已有 Cortex Agent 的聊天面板。

### 动机与 Native Apps Go Agentic 愿景

- [1:57:14](https://youtu.be/Je3JeVtKfhY?t=7034) 数据和代码一起共享使数据产品更丰富：可在其上构建 semantic views 和 agents，让共享数据默认可用，notebooks 也可打包进数据产品。
- [1:57:32](https://youtu.be/Je3JeVtKfhY?t=7052) 幻灯片 Native Apps Go Agentic：用自然语言交互（agent 取代文档和 UI）、通过 CoWork 与 inter-agent/MCP 协议扩大 agent 触达、Consumer 通过 RBAC 和 RCR 保持控制。
- [1:57:34](https://youtu.be/Je3JeVtKfhY?t=7054) Tony 开玩笑说要来个 "Martha Stewart moment"：不在现场完整构建，而是切换到预先构建好的更完整版本的应用。
- [1:57:51](https://youtu.be/Je3JeVtKfhY?t=7071) 业务动机：COO 看过今年 world tour 的演示后，想要一个能随时问答业务状况的 chatbot，因此要给应用加 agent。

![Share Data Back to the App Provider, Right from the App Consumer’s Account](images/Day3/f543.jpg)

画面 [1:56:47](https://youtu.be/Je3JeVtKfhY?t=7007)：Share Data Back to the App Provider, Right from the App Consumer’s Account

![Share More Data and Code Together with Enriched Data Products](images/Day3/f545.jpg)

画面 [1:57:17](https://youtu.be/Je3JeVtKfhY?t=7037)：Share More Data and Code Together with Enriched Data Products

![Native Apps Go Agentic: Get Smarter Interactions, Broader Reach, and](images/Day3/f547.jpg)

画面 [1:57:32](https://youtu.be/Je3JeVtKfhY?t=7052)：Native Apps Go Agentic: Get Smarter Interactions, Broader Reach, and Enterprise-Grade Security

### Prompt 2：添加 Ask the North Pole 聊天面板

- [1:58:11](https://youtu.be/Je3JeVtKfhY?t=7091) CoCo 对话画面：应用当前仅创建者可打开，可授权给角色（如 COO）；本轮改动 12 个文件（+822 -417），还修复了 cell 中的错误。
- [1:58:29](https://youtu.be/Je3JeVtKfhY?t=7109) Prompt 2 内容：添加 "Ask the North Pole" 聊天面板，通过 agent:run REST API 流式调用已有 Cortex Agent；header 中金色边框按钮打开右侧抽屉，展示 agent 示例问题（DESCRIBE AGENT 读取）、工具调用折叠步骤、markdown 渲染最终答案（react-markdown + remark-gfm）、实时进度行、Stop 按钮、Enter 发送、最近 10 轮作为历史。
- [1:58:53](https://youtu.be/Je3JeVtKfhY?t=7133) 因为是 Web 应用，agent 调用全部在 Snowflake 环境内以 API 方式嵌入 React 应用，无需配置任何 credentials。
- [1:59:06](https://youtu.be/Je3JeVtKfhY?t=7146) Prompt 要求聊天界面展示 agent 的 tool calls（查询数据、搜索服务等），随后 Tony 将该 prompt 发给 CoCo。
- [1:59:28](https://youtu.be/Je3JeVtKfhY?t=7168) 该 agent 在 system_execute_sql 的 input/result 中而非 analyst.delta 事件中报告 SQL，内部步骤标注为 Read semantic model 和 Run SQL。

![DEMO: AGENTIC NATIVE APPS](images/Day3/f549.jpg)

画面 [1:58:03](https://youtu.be/Je3JeVtKfhY?t=7083)：DEMO: AGENTIC NATIVE APPS

![North Pole Mission Control](images/Day3/f554.jpg)

画面 [1:58:17](https://youtu.be/Je3JeVtKfhY?t=7097)：North Pole Mission Control

![PROMPT 2 - Add the chat panel](images/Day3/f555.jpg)

画面 [1:58:29](https://youtu.be/Je3JeVtKfhY?t=7109)：PROMPT 2 - Add the chat panel

### CoCo 构建过程：计划、报错与自修复

- [2:00:15](https://youtu.be/Je3JeVtKfhY?t=7215) 回到 CoCo：agent 判断任务较复杂，先制定计划再动手；Tony 说明使用 balanced 模型，中端模型更倾向于展示计划，高端模型往往直接执行。
- [2:00:37](https://youtu.be/Je3JeVtKfhY?t=7237) agent 还提示了一些 permissions 相关注意事项，帮助 Tony 了解可能需要知道的东西。
- [2:00:53](https://youtu.be/Je3JeVtKfhY?t=7253) 计划细节：聊天面板通过 agent:run REST API（streaming）对接 NORTH_POLE_CURATED.NORTH_POLE_COO_AGENT，从 header 金边按钮以右侧抽屉打开，答案下用可折叠步骤展示 tool calls，保留最近 10 轮历史。
- [2:00:54](https://youtu.be/Je3JeVtKfhY?t=7254) Tony 说明会多等一会儿并边等边讲解：这种开发方式在 Cortex Code 中更容易跟进，但在 Snowflake 内同样可行。
- [2:01:11](https://youtu.be/Je3JeVtKfhY?t=7271) agent 展示了计划和步骤，最终将修改应用添加聊天抽屉（chat drawer）。
- [2:01:56](https://youtu.be/Je3JeVtKfhY?t=7316) agent 已添加 chat component，正在处理样式；它在过程中持续跟踪变更，且自己犯了一个错误。
- [2:02:03](https://youtu.be/Je3JeVtKfhY?t=7323) 画面显示 Build Error：Module not found: Can't resolve 'react-markdown'；agent 创建了 components/ask-north-pole.tsx 并继续安装依赖。
- [2:02:09](https://youtu.be/Je3JeVtKfhY?t=7329) agent 发现 header 编辑未生效，自行搜索修复；状态显示 4 files changed +472 -17，进入 Fixing Error in Cell and Verifying，共 5 步中的第 5 步是在预览中用真实问题验证。
- [2:02:19](https://youtu.be/Je3JeVtKfhY?t=7339) Tony 让 agent 完成最后一步，推测它正在将更新部署到已部署版本。
- [2:02:28](https://youtu.be/Je3JeVtKfhY?t=7348) 最终变更统计为 5 files changed +601 -140，Ask the North Pole 面板已出现，页面状态为 CHRISTMAS EVE DECREE - 15 DAYS REMAINING，AT RISK。

![PROMPT 2 - Add the chat panel](images/Day3/f567.jpg)

画面 [2:00:12](https://youtu.be/Je3JeVtKfhY?t=7212)：PROMPT 2 - Add the chat panel

![North Pole Mission Control](images/Day3/f575.jpg)

画面 [2:01:25](https://youtu.be/Je3JeVtKfhY?t=7285)：North Pole Mission Control

![North Pole Mission Control Next.js Go No-Go Dashboard](images/Day3/f580.jpg)

画面 [2:02:09](https://youtu.be/Je3JeVtKfhY?t=7329)：North Pole Mission Control Next.js Go No-Go Dashboard

### 部署应用与现场演示 agentic 问答

- [1:59:21](https://youtu.be/Je3JeVtKfhY?t=7161) CoCo 已部署好应用；Tony 打开部署后的 North Pole Mission Control，访问时先要求 Snowflake 登录并做 MFA。
- [1:59:52](https://youtu.be/Je3JeVtKfhY?t=7192) Tony 顺带提醒观众务必使用 MFA；应用以完整应用形式部署，账户内用户均可访问（当前仅创建者本人）。
- [2:00:03](https://youtu.be/Je3JeVtKfhY?t=7203) 部署后的界面：距圣诞夜 15 天，状态 AT RISK（4 项条件中 1 项不满足：Snowflake Plush Bear 类别 BEHIND），Projected fill 97.15%、Stock cover 93.5%、Magic coverage 2.46x、Sleigh utilisation 79.2%。
- [2:02:43](https://youtu.be/Je3JeVtKfhY?t=7363) Tony 未给 agent 预置问题，改为现场提问。
- [2:03:17](https://youtu.be/Je3JeVtKfhY?t=7397) 现场提问关键问题：我们准备好圣诞夜了吗？
- [2:03:25](https://youtu.be/Je3JeVtKfhY?t=7405) 界面展示了 tool calls，与 CoWork 界面中的体验一致。
- [2:03:40](https://youtu.be/Je3JeVtKfhY?t=7420) agent 回答：基本就绪，但有两个玩具品类存在风险。
- [2:03:51](https://youtu.be/Je3JeVtKfhY?t=7431) Tony 强调治理控制仍然生效：他以 Tony Schofield 身份与 agent 交互，RBAC 等管控自动应用，无需为 agent 后端做任何额外配置。
- [2:04:06](https://youtu.be/Je3JeVtKfhY?t=7446) Tony 强调全程无需自行搭建任何基础设施。
- [2:04:10](https://youtu.be/Je3JeVtKfhY?t=7450) Tony 切换到他前一晚进一步打磨的'预先准备好的'版本，包括更多 prompting 和展示样式调整。
- [2:04:24](https://youtu.be/Je3JeVtKfhY?t=7464) 在打磨版应用中演示 agentic 交互：提问 'Why is the Snowflake Plush Bear behind?'，界面展示 agent 思考过程和 tool calls。
- [2:04:47](https://youtu.be/Je3JeVtKfhY?t=7487) Agent 回答落后主因是需求激增：请求较上季增长 66.4%，从 5,316,392 增至 8,847,778 toys；另有秋季产出损失等较小因素。
- [2:04:48](https://youtu.be/Je3JeVtKfhY?t=7488) Tony 表示也可以就 overtime 继续对话，实现 COO 所需的问答体验。

![North Pole Mission Control](images/Day3/f563.jpg)

画面 [1:59:52](https://youtu.be/Je3JeVtKfhY?t=7192)：North Pole Mission Control

![AT RISK](images/Day3/f585.jpg)

画面 [2:04:13](https://youtu.be/Je3JeVtKfhY?t=7453)：AT RISK

### 身份切换演示：数据治理自动生效

- [2:05:04](https://youtu.be/Je3JeVtKfhY?t=7504) 展示 Workforce 视图，特意以 Tony Schofield 身份查看：10 月起玩具工厂从 8 小时改为 10 小时轮班，士气从 89.9 降至 83.6，cocoa 消耗增加四分之一。
- [2:05:29](https://youtu.be/Je3JeVtKfhY?t=7529) 工资数据属敏感信息，Tony 不希望组织内所有人都看到各部门精灵的薪酬；画面显示 Toy factory 11,874 elves、工资 48.4M SNF 等明细。
- [2:05:32](https://youtu.be/Je3JeVtKfhY?t=7532) Tony 预告切换到另一视图/身份查看同一应用，用于演示访问控制差异。
- [2:05:47](https://youtu.be/Je3JeVtKfhY?t=7547) Tony 切换为 elf analyst（HP_ELF_ANALYST 角色）身份查看同一应用，该角色不应看到精灵薪酬。
- [2:06:03](https://youtu.be/Je3JeVtKfhY?t=7563) 已有的 masking policy 自动应用到部署的应用上，无需在应用中做任何特殊处理，现有数据治理策略直接生效。
- [2:06:19](https://youtu.be/Je3JeVtKfhY?t=7579) 可放心解锁给员工构建应用，因为应用使用的数据受既有规则治理——Tony 称这是本场最核心的观点。
- [2:06:34](https://youtu.be/Je3JeVtKfhY?t=7594) 如今构建应用成本极低、极易上手，Tony 以自己狂做圣诞主题应用为例自嘲。
- [2:06:53](https://youtu.be/Je3JeVtKfhY?t=7613) 核心结论：任何人都可以 vibe code 构建应用，在 Snowflake 环境内构建就能治理数据，保证应用安全，数据不出 Snowflake 账户。
- [2:07:25](https://youtu.be/Je3JeVtKfhY?t=7645) 对澳洲业务关键客户而言，Snowflake 具备 IRAP Protected 级认证，各区域的更高级认证也随之生效。

![The toy lines](images/Day3/f587.jpg)

画面 [2:04:31](https://youtu.be/Je3JeVtKfhY?t=7471)：The toy lines

![North Pole Mission Control](images/Day3/f593.jpg)

画面 [2:05:08](https://youtu.be/Je3JeVtKfhY?t=7508)：North Pole Mission Control

![Toy factory hours per elf-day](images/Day3/f595.jpg)

画面 [2:05:26](https://youtu.be/Je3JeVtKfhY?t=7526)：Toy factory hours per elf-day

![Departments - November 2026](images/Day3/f598.jpg)

画面 [2:05:35](https://youtu.be/Je3JeVtKfhY?t=7535)：Departments - November 2026

### 讨论：应用形态选择与 agent harness 价值

- [2:09:17](https://youtu.be/Je3JeVtKfhY?t=7757) Tony 指出许多客户无法在桌面 PC 上安装应用，因此用不了 Cortex Desktop、Cortex CLI 等工具。
- [2:09:32](https://youtu.be/Je3JeVtKfhY?t=7772) 过去约八个月内，Snowsight 中的 Cortex 能力大幅提升，几乎已无所不能。
- [2:09:47](https://youtu.be/Je3JeVtKfhY?t=7787) 他可以在手机上打开 Cortex 应用继续同一会话，不依赖笔记本上的内容。
- [2:10:02](https://youtu.be/Je3JeVtKfhY?t=7802) 数据不离开 Snowflake 账户，无需下载到本地，既保证数据安全，也获得一个可构建 Node.js 应用的安全开发环境。
- [2:10:34](https://youtu.be/Je3JeVtKfhY?t=7834) Travis 补充：对数据科学团队而言，不必构建完整应用，只需一个窗口来传达和解释 ML 产生的洞察，这也很有价值。
- [2:10:53](https://youtu.be/Je3JeVtKfhY?t=7853) Tony 确认：过去要在 Snowflake 之外维护额外基础设施才能把应用交付给如奥运会教练这样的最终用户，现在可在同一环境内完成全部工作。
- [2:11:09](https://youtu.be/Je3JeVtKfhY?t=7869) 他感叹希望四年前就有这些工具，并提到自己在 Snowflake 收购 Streamlit 之前就是 Streamlit 用户。
- [2:11:25](https://youtu.be/Je3JeVtKfhY?t=7885) Travis 透露观众 Arpan 的问题已由 Raffid 在后台解答，并转述提问：Snowflake 同时提供 Streamlit、Dashboard、Next.js 应用，该如何选择？
- [2:11:53](https://youtu.be/Je3JeVtKfhY?t=7913) Tony 的回答：从受众出发，把报表送到用户所在之处——用户需要 Dashboard 就给 Dashboard。
- [2:12:08](https://youtu.be/Je3JeVtKfhY?t=7928) 构建成本极低，可采取 why not both 策略：全都构建，用数据驱动的方式看用户实际使用哪个。
- [2:12:25](https://youtu.be/Je3JeVtKfhY?t=7945) 之后持续为有效的版本添加功能，因为不同受众会被不同形态的应用吸引。
- [2:13:09](https://youtu.be/Je3JeVtKfhY?t=7989) 这种做法更可靠也更省钱，胜过每个人反复向 AI 提同样的问题。
- [2:13:19](https://youtu.be/Je3JeVtKfhY?t=7999) Travis 提到 CoCo 内置了针对新 App Runtime 的 skill，比普通编码 agent 更有效；绝大多数模型要多次尝试才能在 Snowflake 环境中正确生成 React 应用。
- [2:13:50](https://youtu.be/Je3JeVtKfhY?t=8030) 今天所有现场演示只出现一次报错，说明这种 agent harness 能在一两次尝试内做对，显著节省 token，避免出错后重来的循环。
- [2:14:05](https://youtu.be/Je3JeVtKfhY?t=8045) Travis 感叹工具好用让人习以为常：相比工作之外的很多 AI 工具，背后投入的经验并非人人意识到。
- [2:14:20](https://youtu.be/Je3JeVtKfhY?t=8060) Travis 总结要点：compute 等能力内建，agent 自带 API endpoint 可直接调用，复用 agent 就像复用一张数据表。
- [2:14:36](https://youtu.be/Je3JeVtKfhY?t=8076) Tony 表示这些都是通过与客户及数据团队需求共同演进出来的。

![DEMO: AGENTIC NATIVE APPS](images/Day3/f605.jpg)

画面 [2:07:36](https://youtu.be/Je3JeVtKfhY?t=7656)：DEMO: AGENTIC NATIVE APPS


## 11. The Agentic Enterprise：Felix Chow 分享开场

### 概要

Data Superhero Felix Chow（Workware Group 数据平台架构师，隶属 Westfarmers 集团）开场分享「The Agentic Enterprise: How Snowflake AI Is Redefining Work」，说明内容已在今年 Snowflake Summit 讲过，此次加入个人背景重新讲述，并以 AI 是否真正帮你完成工作的问题开场。

### 开场与 The Shift：从洞察到行动

- [2:24:16](https://youtu.be/Je3JeVtKfhY?t=8656) 画面标题为 The Agentic Enterprise: How Snowflake AI Is Redefining Work，FELIX CHOU, DATA PLATFORM ARCHITECT @ Workware Group - Westfarmers。
- [2:24:40](https://youtu.be/Je3JeVtKfhY?t=8680) 本次内容已在今年 Snowflake Summit 覆盖过，他在此基础上加入自己的背景重新讲述。
- [2:25:09](https://youtu.be/Je3JeVtKfhY?t=8709) 向观众提问（无需在聊天回答）：过去一周你有没有在工作中使用 AI 系统？更难的问题是：AI 是否真正完成了一件本该由你完成的工作，而不仅是回答问题？
- [2:25:49](https://youtu.be/Je3JeVtKfhY?t=8749) 提问可随时放入聊天，Q&A 将按 Travis 所说在结尾集中进行。
- [2:26:04](https://youtu.be/Je3JeVtKfhY?t=8764) AI 同时改变两方面：个人工作方式（销售的 Client Intelligence Agent、市场的 Audience & Campaign Agent、财务的 Variance & Forecast Agent）和业务运营方式（银行的 Deposit Growth、医疗的 Claims & Prior Auth、零售的 Merchandising Decisions）。
- [2:26:34](https://youtu.be/Je3JeVtKfhY?t=8794) 以零售为例：决定做哪些商品、做多少、什么尺寸、面向哪些客户。
- [2:26:40](https://youtu.be/Je3JeVtKfhY?t=8800) 两侧运行在同一基础之上：数据、定义与治理；基础做对两者皆可，做错两者皆失。
- [2:26:57](https://youtu.be/Je3JeVtKfhY?t=8817) 主题一 The Shift：From Systems of Insight to Systems of Action——过去二十年数据告诉我们发生了什么（数据仓库、BI、仪表盘），下一个十年是能基于数据行动的系统。
- [2:27:08](https://youtu.be/Je3JeVtKfhY?t=8828) 提出要诚实面对多数企业今天的现状。
- [2:27:17](https://youtu.be/Je3JeVtKfhY?t=8837) 画面展示典型公司周一早晨五步流程：找仪表盘（40 个）、提工单（队列 #3,742）、追访问权限、在 Excel 里对数（数字对不上：$1.2M vs $1.4M）、再改一遍幻灯片，10:00 开会前没信心。
- [2:27:39](https://youtu.be/Je3JeVtKfhY?t=8859) 数据一直都在，缺的是从问题到可信答案的快速路径。
- [2:28:01](https://youtu.be/Je3JeVtKfhY?t=8881) 过去 20 年的 System of insight：仪表盘、报表、数仓擅长展示发生了什么，但从问题到决策的每一步仍由人完成。
- [2:28:17](https://youtu.be/Je3JeVtKfhY?t=8897) System of action：用户描述想要的结果，治理前置定义而非事后补加，Agent 收集上下文、跨工具推理并返回受治理的交付物（图表、文档、邮件）。
- [2:28:36](https://youtu.be/Je3JeVtKfhY?t=8916) 关键点：Human steers, governs and approves——不是把人移出循环，而是把人从执行层面提升到监督层面。

![The Agentic Enterprise: How Snowflake AI Is Redefining Work](images/Day3/f664.jpg)

画面 [2:24:16](https://youtu.be/Je3JeVtKfhY?t=8656)：The Agentic Enterprise: How Snowflake AI Is Redefining Work

![The Agentic Enterprise: How Snowflake AI Is Redefining Work](images/Day3/f665.jpg)

画面 [2:26:01](https://youtu.be/Je3JeVtKfhY?t=8761)：The Agentic Enterprise: How Snowflake AI Is Redefining Work

![AI Is Transforming Both How You Work and How You Run Your Business](images/Day3/f670.jpg)

画面 [2:26:16](https://youtu.be/Je3JeVtKfhY?t=8776)：AI Is Transforming Both How You Work and How You Run Your Business

![A MONDAY MORNING AT A TYPICAL COMPA](images/Day3/f675.jpg)

画面 [2:27:17](https://youtu.be/Je3JeVtKfhY?t=8837)：A MONDAY MORNING AT A TYPICAL COMPA

### 为什么 AI 项目会停滞：三大支柱

- [2:28:55](https://youtu.be/Je3JeVtKfhY?t=8935) 第二节 The Hard Part：Why AI Efforts Stall——试点很容易，任何人一下午就能搭出演示；大规模生产才是失败之处，且原因可预测。
- [2:29:14](https://youtu.be/Je3JeVtKfhY?t=8954) 三大关键支柱（也是三堵墙）：Context、Security & Governance、Cost；Snowflake 在一个平台上同时解决三大支柱，缩短 Time to Value。
- [2:29:14](https://youtu.be/Je3JeVtKfhY?t=8954) Context：前沿模型了解世界但不了解你的业务，比如 net sales、active customers 的定义；缺少受治理的结构化+非结构化上下文，Agent 会幻觉或完全弄错指标定义。
- [2:29:33](https://youtu.be/Je3JeVtKfhY?t=8973) Security & Governance：信任不是可选项；Agent 必须拥有与提问者一致的访问控制，不要为 AI 单独建平行治理栈。
- [2:29:48](https://youtu.be/Je3JeVtKfhY?t=8988) Cost：每轮对话都从头重新发现 schema 会导致 token 成本失控；需要模型可选择性（model optionality）避免锁定，因为今天最好的模型明年就不是了。
- [2:30:01](https://youtu.be/Je3JeVtKfhY?t=9001) 演示问题：What was our Q3 ACV？左侧无上下文的回答自信且格式漂亮但是错的（$84.2M, up 12% from Q2），右侧带相关上下文的回答看起来一样但有约 $7000 万的差距，方向相反——一个导致庆祝，一个导致行动计划。
- [2:30:03](https://youtu.be/Je3JeVtKfhY?t=9003) 画面观点：Agent 失败不是因为模型弱，而是因为 Agent 之间不共享同一真相、意见不一致或只有部分上下文；Snowflake 独特地用受治理、可解释、跨域的基础解决多 Agent 真相问题。
- [2:30:51](https://youtu.be/Je3JeVtKfhY?t=9051) 不同部门对 sales 的定义都合理但不同：财务看金额、销售看增长、供应链看是否含内部转移，Agent 不知道该用哪个，取决于提问者的角色；再次强调 Agent 失败不是因为模型弱，而是因为不共享同一真相。

![FROM SYSTEMS OF INSIGHT TO SYSTEMS OF ACTION](images/Day3/f674.jpg)

画面 [2:26:57](https://youtu.be/Je3JeVtKfhY?t=8817)：FROM SYSTEMS OF INSIGHT TO SYSTEMS OF ACTION

![From ‘Systems of Insight’ to ‘Systems of Action’](images/Day3/f689.jpg)

画面 [2:28:44](https://youtu.be/Je3JeVtKfhY?t=8924)：From ‘Systems of Insight’ to ‘Systems of Action’

![WHY AI EFFORTS STALL](images/Day3/f694.jpg)

画面 [2:28:55](https://youtu.be/Je3JeVtKfhY?t=8935)：WHY AI EFFORTS STALL

![Three Critical Pillars Separate AI Projects From AI Transformation](images/Day3/f697.jpg)

画面 [2:29:21](https://youtu.be/Je3JeVtKfhY?t=8961)：Three Critical Pillars Separate AI Projects From AI Transformation

![At Enterprise Scale, the Hardest Problem in A is Context](images/Day3/f703.jpg)

画面 [2:30:03](https://youtu.be/Je3JeVtKfhY?t=9003)：At Enterprise Scale, the Hardest Problem in A is Context

### Data Pipe 失败模式与同平台基准

- [2:31:09](https://youtu.be/Je3JeVtKfhY?t=9069) 常见失败模式「Snowflake as a Data Pipe」：把外部编码 Agent 用基础 SQL/MCP 连到 Snowflake，Snowflake 沦为无上下文的取数管道。
- [2:31:25](https://youtu.be/Je3JeVtKfhY?t=9085) 画面列出五大问题：质量（无语义模型和 skills，选错表、幻觉指标）、token 失控（每轮重新发现 schema，人均 token 成本高）、两层治理（RBAC 在数据外重建，重复、漂移、脆弱）、模型锁定（切换成本高，prompts/eval/tools 都绑定单一厂商）、复杂性（每个团队都变成系统集成商）。
- [2:31:45](https://youtu.be/Je3JeVtKfhY?t=9105) 真正的问题：Agent 是否真正受益于 Snowflake 的 context、governance、semantics、skills、evaluation 和成本控制，还是只是在读原始数据行。
- [2:32:05](https://youtu.be/Je3JeVtKfhY?t=9125) Snowflake 的答案：Context、governance、cost 在一个地方解决——让 AI 运行在数据所在之处；Cortex AI Journey 的理念已有实证和基准测试结果证明：AI 与数据同平台运行是最高效的方式。
- [2:32:39](https://youtu.be/Je3JeVtKfhY?t=9159) Snowflake 内部基准测试（难问题准确率）：Frontier Coding Agent + Snowflake SQL MCP 仅 24.1%；用 Snowflake 自家 Agent（Cortex Analyst / Cortex Agents [?]）但无语义模型为 47.1%；加上 Cortex Sense 上下文层后提升到 86.3%，几乎翻倍以上。
- [2:33:29](https://youtu.be/Je3JeVtKfhY?t=9209) 准确率提升并未显著增加成本：外部编码 Agent 方案每问题约 $1.76、每月约 $78；带 Cortex Sense 方案每问题 $0.59、每月约 $19——约 3.5 倍准确率，成本仅约三分之一（无语义模型版本为 $0.49、每月 $18.81）。
- [2:33:54](https://youtu.be/Je3JeVtKfhY?t=9234) 结论：节省成本并提升效率的关键是让 AI 与数据在同一平台上；三大优势：低成本低延迟（无需每轮重新发现 schema）、开箱即用的高准确率（配合语义模型更好）、快速交付价值（context map 自动生成）。
- [2:34:45](https://youtu.be/Je3JeVtKfhY?t=9285) Context 来自 Cortex Sense 加 Skills，从查询历史和元数据自动构建知识层。
- [2:34:54](https://youtu.be/Je3JeVtKfhY?t=9294) 安全与治理从 Snowflake 继承：策略随数据走，原生 RBAC、masking、audit 内置；Agent 有自己的身份（agent identity），MCP 连接也受治理。
- [2:35:09](https://youtu.be/Je3JeVtKfhY?t=9309) 成本方面：无 schema 重新发现，每次成功结果可节省约 20-50% token；无按席位（per-seat）费用，用多少付多少。
- [2:35:26](https://youtu.be/Je3JeVtKfhY?t=9326) 从架构师视角看，治理这点最打动他：平台已在，无需重新设计一切。

![SNOWFLAKE IS WHERE AI REASONS OVER YOUR DATA](images/Day3/f711.jpg)

画面 [2:32:05](https://youtu.be/Je3JeVtKfhY?t=9125)：SNOWFLAKE IS WHERE AI REASONS OVER YOUR DATA

![Context drives quality and token efficiency](images/Day3/f721.jpg)

画面 [2:34:05](https://youtu.be/Je3JeVtKfhY?t=9245)：Context drives quality and token efficiency

### Cortex Sense 与 Cortex AI 架构

- [2:35:38](https://youtu.be/Je3JeVtKfhY?t=9338) Cortex Sense 是由 Snowflake 完全托管的 Context 运行时，位于 CoCo、CoWork 和 Cortex Agent 之下，基于对业务自身的索引构建；演示示例中索引了约 240 万个概念。
- [2:35:54](https://youtu.be/Je3JeVtKfhY?t=9354) Context 来源分四类：生态连接器（dbt、Tableau、Power BI、Confluence 等）、结构化知识（Semantic Views、Lineage、查询模式、Schema 元数据）、非结构化知识（Cortex Search、SharePoint、Wikis & Docs）、业务逻辑（Business Glossary、Knowledge Graph、Skills）。
- [2:36:13](https://youtu.be/Je3JeVtKfhY?t=9373) 承诺：从第一天起就有业务 Context，零手工建模，并随数据变化自动刷新；分层策略：Live Connectors 让 Context 保持最新，关键指标仍需人工策展 Semantic View，可由 Semantic View Autopilot 基于真实查询历史生成。
- [2:36:43](https://youtu.be/Je3JeVtKfhY?t=9403) 非结构化知识代表公司实际使用数据的方式，相当于公司的「工作记忆」[?]；Snowflake 报告称 Agentic Search 借助文档可将准确率从 5% 提升到 67% [?]。
- [2:36:55](https://youtu.be/Je3JeVtKfhY?t=9415) 业务逻辑是 Snowflake 对本体（ontology）的做法：业务术语版本控制并与数据关联。
- [2:37:08](https://youtu.be/Je3JeVtKfhY?t=9428) Felix 的建议：让平台处理长尾，只手工策展最重要的 10-20 个指标；相信平台：平台已经就绪，让它做设计上该做的事。
- [2:37:28](https://youtu.be/Je3JeVtKfhY?t=9448) Snowflake 正在构建现成的业务 Agent Skills 库，覆盖销售、市场、财务，如 Acquire360、Variance Analysis、Forecasting [?]；使用方式是选一个 skill、指向你的 Context 并自定义定义，因为 skill 继承你的语义和治理，是在配置而非从零构建，并可通过 Agent Studio 扩展。
- [2:37:51](https://youtu.be/Je3JeVtKfhY?t=9471) Cortex AI 平台口号：Easy. Connected. Trusted.——跨整个业务 Context 运行的 AI。
- [2:38:02](https://youtu.be/Je3JeVtKfhY?t=9482) 用一页图自底向上讲解 Snowflake Cortex AI 架构：底层是 Context（含 Cortex Sense Runtime、MCP & Connectors、Semantic Views、Business Logic）；中间是构建块（Cortex Agents、Cortex AI Functions、Agentic ML）；顶层是体验——Snowflake CoWork（业务用户）和 Snowflake CoCo（构建者）[?]。
- [2:38:05](https://youtu.be/Je3JeVtKfhY?t=9485) 架构图显示支持多家模型供应商：OpenAI、Anthropic、Gemini、Meta、Grok、Mistral AI、DeepSeek、Snowflake；最底层是 Model Choice，解决锁定问题：换的是模型而不是架构。
- [2:38:46](https://youtu.be/Je3JeVtKfhY?t=9526) Governance（策略控制、审计与 Lineage）包裹所有层，不是最后加挂的；每一层都在与数据相同的安全和审计边界内运行。
- [2:39:08](https://youtu.be/Je3JeVtKfhY?t=9548) 整体是一个 Agentic Control Plane：CoWork 和 CoCo 插入同一个中心，连接 AI Models、Enterprise Data & Context 与 Software & Applications，实现一处治理、一处观测。

![Cortex Sense: Context Runtime for Coco & CoWork](images/Day3/f734.jpg)

画面 [2:35:53](https://youtu.be/Je3JeVtKfhY?t=9353)：Cortex Sense: Context Runtime for Coco & CoWork

![Snowflake’s Enterprise Context Stack](images/Day3/f739.jpg)

画面 [2:36:23](https://youtu.be/Je3JeVtKfhY?t=9383)：Snowflake’s Enterprise Context Stack

![Snowflake Cortex AI Architecture](images/Day3/f755.jpg)

画面 [2:38:05](https://youtu.be/Je3JeVtKfhY?t=9485)：Snowflake Cortex AI Architecture

### Snowflake CoWork：从 Context 到行动

- [2:39:27](https://youtu.be/Je3JeVtKfhY?t=9567) Snowflake CoWork 定位：One AI workspace, every context, any outcome——左侧引入 Email、Team conversations、Company data、Enterprise context、Apps & MCP，右侧产出 Presentations、Documents、Dashboards、Emails、Actions 并支持 Share & Collaborate。
- [2:39:47](https://youtu.be/Je3JeVtKfhY?t=9587) CoWork 被比喻为你的 Chief of Staff：把 Context 变成 clarity，再把 clarity 变成 action。
- [2:39:57](https://youtu.be/Je3JeVtKfhY?t=9597) CoWork 新变化：1) Personal Agent——了解企业数据、自动路由、记忆学习、跟随你到移动端和既有工具；2) Autonomous Agents——主动检查、自动学习业务上下文、产出成品而非草稿、深度分析研究；3) Dashboards & Collaboration——产出不留在聊天窗口，变成团队可打开的实时 dashboard 或报告，所有人看到同一套治理过的数字。
- [2:40:51](https://youtu.be/Je3JeVtKfhY?t=9651) Personal Agent 架构：中间一个主 Agent，用户无需知道哪个工具回答问题；委托给 Sales、Finance、Ops、Product 等子 Agent；可调用外部 MCP 工具（Slack、Gmail、Jira、Salesforce），内置 PDF 报告、PPTX 演示文稿、高级分析等能力。
- [2:41:12](https://youtu.be/Je3JeVtKfhY?t=9672) 最关键的是全部在每个用户既有权限内运行：Agent 只能看到你能看到的东西，多一点都不行。
- [2:41:27](https://youtu.be/Je3JeVtKfhY?t=9687) Deep Research 处理战略性 'why' 问题：多源调查覆盖结构化与非结构化数据、多步推理、完全引用；在 CoWork Hybrid Deep Research 基准上相对单 Agent 系统提升 52.2%。
- [2:41:38](https://youtu.be/Je3JeVtKfhY?t=9698) Analytical Search 处理经典检索（RAG）做不了的：对大规模非结构化语料的定量查询，结合 Adaptive Search 与多步 AI SQL 计算；示例：'38% 的 Q4 合同含无上限责任条款，较 Q1 的 21% 上升'。
- [2:42:00](https://youtu.be/Je3JeVtKfhY?t=9720) Automations（Set once, deliver always）：用自然语言在对话中排定简报，无需表单或代码，把 CoWork 变成真正的 System of Action；每次交付包含完整 AI 分析：什么变了、为什么重要、建议下一步，默认企业级治理。
- [2:42:29](https://youtu.be/Je3JeVtKfhY?t=9749) 回应开场的周一早晨幻灯片：Automations 让答案在 8:30 已在收件箱中，繁琐任务都被处理掉。
- [2:42:44](https://youtu.be/Je3JeVtKfhY?t=9764) Artifacts 是可从对话创建、基于真实数据自动刷新的实时图表和表格，不是过时截图，可跨组织保存、共享、重跑；RBAC 仍适用于 Artifacts：两人打开同一 artifact，各自只看到有权查看的数据，一个链接即唯一真相。
- [2:43:18](https://youtu.be/Je3JeVtKfhY?t=9798) 画面展示评估框架三步：EVALUATIONS（GPA Metrics、Custom LLM Judges）、AGENTIC END-TO-END OPTIMIZATION、MONITORING（trace 级洞察，数据留在客户账户内），并有 Baseline 与 Optimized (v2) 对比。
- [2:43:21](https://youtu.be/Je3JeVtKfhY?t=9801) Agent 上生产前需评估：Evaluation 打分 Agent 是否理解目标、制定合理计划并采取正确行动；可添加自定义 LLM Judge 评估业务关键指标，并可编程接入 CI/CD 流水线自动运行。
- [2:43:43](https://youtu.be/Je3JeVtKfhY?t=9823) Optimization 阶段 Agent 帮助自我修复：Agentic debugging、性能优化，甚至生成评估测试数据集；示例中工具选择准确率从 0.58 提升到 0.88。
- [2:44:00](https://youtu.be/Je3JeVtKfhY?t=9840) Monitoring 是上线后的环节：可追踪每一步、长期跟踪性能，且数据留在自己的账户中。
- [2:44:14](https://youtu.be/Je3JeVtKfhY?t=9854) Cortex Agent 底层机制：Plan + Tool Use + Reflection + Monitor & Iterate，随时间改进；编排 Cortex Search 处理非结构化数据、Cortex Analyst 处理结构化数据、Tools 提供扩展性（Stored Procedure、UDF、MCP Connectors、Skills & Plugins）。
- [2:44:30](https://youtu.be/Je3JeVtKfhY?t=9870) Agent 构建一次即可通过 MCP、REST、A2A 或在 CoWork 中随处使用。

### Snowflake CoCo：数据 AI 编码 Agent

- [2:44:44](https://youtu.be/Je3JeVtKfhY?t=9884) 引入 Snowflake CoCo：AI 编码 Agent，Felix 称自己每天约一半时间在其中工作。
- [2:44:57](https://youtu.be/Je3JeVtKfhY?t=9897) CoCo 目标是从「我有个想法」快速到「已部署」，把数据工程、机器学习和 Agent 构建任务变成对话，并理解企业数据、计算与治理上下文；可在三种环境运行：Snowsight、桌面应用或 CLI。
- [2:45:27](https://youtu.be/Je3JeVtKfhY?t=9927) CoCo 覆盖领域包括 Data Discovery、Admin、基于 dbt 和 Airflow 的 Data Engineering、AI & Agents、ML & Data Science、Advanced Analytics、Streamlit 应用及平台迁移，Felix 日常主要使用其中五类。
- [2:45:59](https://youtu.be/Je3JeVtKfhY?t=9959) 为什么 CoCo 在数据工作上胜过通用编码 Agent？答案是 harness：关键不在模型，而在 Snowflake 在其外层包装的一切。
- [2:46:10](https://youtu.be/Je3JeVtKfhY?t=9970) harness 机制：先读取用户的真实 schema 和数据、理解角色权限，再调用 100+ 数据技能和工具（含直接在 Snowflake 中执行 SQL）——「同一引擎，不同的车，这辆为数据而生」。
- [2:46:34](https://youtu.be/Je3JeVtKfhY?t=9994) ADE-Bench 基准：Cortex Code 通过率 72.1%，高于 Claude Code 和 Codex 的 65.1%；在真实 Snowflake dbt 项目任务上领先更多。

![CoCo: The AI Coding Agent for Data](images/Day3/f786.jpg)

画面 [2:45:27](https://youtu.be/Je3JeVtKfhY?t=9927)：CoCo: The AI Coding Agent for Data

![CoCo: The State of the Art for Data Engineering](images/Day3/f790.jpg)

画面 [2:46:34](https://youtu.be/Je3JeVtKfhY?t=9994)：CoCo: The State of the Art for Data Engineering

### Token 效率与结果优势

- [2:46:34](https://youtu.be/Je3JeVtKfhY?t=9994) Token 效率约提升 2 倍：相比 Claude Code (Opus 4.7) 少用 51% 的 token，耗时约少 1 小时，原因是针对性探索而非全量扫描，以及 SQL 直接在 Snowflake 执行。
- [2:47:09](https://youtu.be/Je3JeVtKfhY?t=10029) 与 CoWork 的模式一致：上下文和平台承担主要工作，带来更好、更便宜、更快的结果。

![CoCo: The State of the Art for Data Engineering](images/Day3/f790.jpg)

画面 [2:46:34](https://youtu.be/Je3JeVtKfhY?t=9994)：CoCo: The State of the Art for Data Engineering


## 12. Snowflake AI & ML APIs：让数据为 AI 就绪

### 概要

Felix Chow 介绍支撑 CoWork、CoCo 与 Agents 的底层 API：Cortex AI Functions 以 SQL 原生方式处理文本、文档、音频、图像和视频等非结构化数据，Snowflake ML 覆盖从特征到部署的全生命周期，并强调 CoCo 现可端到端驱动机器学习流水线。

### Cortex AI Functions 概览

- [2:47:25](https://youtu.be/Je3JeVtKfhY?t=10045) CoWork、CoCo 和 Agent 全部构建在 API 之上，本节讲如何让自己的数据为 AI 就绪。
- [2:47:40](https://youtu.be/Je3JeVtKfhY?t=10060) 函数列表：AI_COMPLETE、AI_CLASSIFY、AI_FILTER、AI_AGG、AI_EMBED、AI_EXTRACT、AI_SENTIMENT、AI_TRANSLATE、AI_TRANSCRIBE、AI_PARSE_DOCUMENT，以及新的 Custom AI Function。
- [2:47:42](https://youtu.be/Je3JeVtKfhY?t=10062) 如果会后只尝试一件事，就试 Cortex AI Functions，可直接用在 SQL 中。
- [2:47:49](https://youtu.be/Je3JeVtKfhY?t=10069) 尤其擅长非结构化数据：支持文本、文档、音频，以及新支持的图像和视频。

![SNOWFLAKE AI & ML APIs](images/Day3/f791.jpg)

画面 [2:47:24](https://youtu.be/Je3JeVtKfhY?t=10044)：SNOWFLAKE AI & ML APIs

![Cortex AI Functions](images/Day3/f793.jpg)

画面 [2:47:40](https://youtu.be/Je3JeVtKfhY?t=10060)：Cortex AI Functions

### 应用场景与使用方式

- [2:47:56](https://youtu.be/Je3JeVtKfhY?t=10076) 应用场景包括工单分诊、合同验证、主题总结、客户音频对话的情感分析；还有生成客户回复、文档与视频搜索、品牌情感分析等业务成果。
- [2:48:05](https://youtu.be/Je3JeVtKfhY?t=10085) 在 SELECT 语句中直接使用，默认受治理，无需单独的平台。

### Snowflake ML 与 CoCo 流水线

- [2:48:12](https://youtu.be/Je3JeVtKfhY?t=10092) Agentic ML 工具为数据科学家和 MLE 带来 10 倍生产力，组件包括 Cortex Code、Snowflake Notebooks、外部 IDE，覆盖 Experiment Tracking、ML Jobs、Model Registry、Feature Store、Model Serving、ML Observability。
- [2:48:14](https://youtu.be/Je3JeVtKfhY?t=10094) Snowflake ML 覆盖从特征、训练到部署服务的全生命周期，容器运行时支持 PyTorch、XGBoost、LightGBM、Ray，可用 CPU 或 GPU，并可配合 CoCo、Notebook 或自己的 IDE。
- [2:48:22](https://youtu.be/Je3JeVtKfhY?t=10102) 模型在数据所在处训练，无需把数据复制到单独的 ML 平台。
- [2:48:50](https://youtu.be/Je3JeVtKfhY?t=10130) CoCo 现可端到端驱动机器学习流水线：数据准备、特征工程、训练、评估和部署；还支持迭代推理、多 Agent 编排和可执行代码。
- [2:48:58](https://youtu.be/Je3JeVtKfhY?t=10138) ML Agent 在安全沙箱中执行代码并逐步校验，你审阅的是可运行的流水线而非调试脚本。
- [2:49:10](https://youtu.be/Je3JeVtKfhY?t=10150) 对小团队而言，这是从「想尝试 ML」到「实际交付更多」的差别。

![Snowflake ML: Comprehensive, Flexible, Integ](images/Day3/f799.jpg)

画面 [2:48:15](https://youtu.be/Je3JeVtKfhY?t=10095)：Snowflake ML: Comprehensive, Flexible, Integ

![ML Agent with CoCo](images/Day3/f805.jpg)

画面 [2:48:56](https://youtu.be/Je3JeVtKfhY?t=10136)：ML Agent with CoCo

### Cortex Inference 模型接入

- [2:49:21](https://youtu.be/Je3JeVtKfhY?t=10161) 可用模型包括 Anthropic、Meta、Mistral AI、Qwen 等，跨 AWS、Azure、GCP 多提供商路由。
- [2:49:22](https://youtu.be/Je3JeVtKfhY?t=10162) Cortex Inference：一个 API 访问所有主流模型，全部在 Snowflake 安全边界内。
- [2:49:29](https://youtu.be/Je3JeVtKfhY?t=10169) 平台能力包括可观测性、跨云路由、故障转移与弹性、成本优化、Agent Infrastructure；治理层提供预算、监控、企业安全、RBAC、日志与合规。
- [2:49:38](https://youtu.be/Je3JeVtKfhY?t=10178) 新模型发布后可直接切换，数据仍不离开治理边界；若现有模型效果好也可不换。

![Cortex Inference: One API, Every Leading Model](images/Day3/f811.jpg)

画面 [2:49:21](https://youtu.be/Je3JeVtKfhY?t=10161)：Cortex Inference: One API, Every Leading Model

### AI 安全与治理

- [2:49:49](https://youtu.be/Je3JeVtKfhY?t=10189) AI Security and Governance：安全能力是内置而非外挂。
- [2:49:55](https://youtu.be/Je3JeVtKfhY?t=10195) Horizon AI Guardrails 防范零日 prompt injection 攻击，集成在 Horizon Catalog 中。
- [2:49:59](https://youtu.be/Je3JeVtKfhY?t=10199) Agent Identity 为每个 Agent 提供唯一 Agent Principal，操作可完全追溯。
- [2:50:05](https://youtu.be/Je3JeVtKfhY?t=10205) AI Posture 监控位于 Trust Center（AI Security Package）。
- [2:50:08](https://youtu.be/Je3JeVtKfhY?t=10208) Data Exfiltration Protection 由敏感数据标签驱动。
- [2:50:14](https://youtu.be/Je3JeVtKfhY?t=10214) MCP Gateway 确保 Agent 只能访问受信任的服务器，每次工具调用归属到该 Agent。
- [2:50:22](https://youtu.be/Je3JeVtKfhY?t=10222) CoWork Agent 运行具备沙箱与隔离。

![AI Security and Governance](images/Day3/f814.jpg)

画面 [2:49:49](https://youtu.be/Je3JeVtKfhY?t=10189)：AI Security and Governance

### 总结：AI 就绪三要素

- [2:50:30](https://youtu.be/Je3JeVtKfhY?t=10230) 企业把握 AI 机遇需要三件事——Context（对企业数据语义与关系的深入理解）、Governance and Security（内置的企业级安全与访问控制）、Trusted Outcomes（有数据、评估和反馈回路支撑的一致准确结果）。

![AI Is Transforming Every Vertical and Function And It’s Doing It Fast.](images/Day3/f817.jpg)

画面 [2:50:30](https://youtu.be/Je3JeVtKfhY?t=10230)：AI Is Transforming Every Vertical and Function And It’s Doing It Fast.


## 13. 演示：基于 Cortex Agent API 的 DashBot Slack 应用

### 概要

Felix 转向现场演示，展示他日常如何在 CoWork 中使用 AI：初始化 DashBot Slack App 与 Trulens Observability Recorder，通过 Slack slash command 调用 Cortex Agent API。演示刚开始，一度忘记共享屏幕。

### 演示背景与 DashBot 初始化

- [2:50:53](https://youtu.be/Je3JeVtKfhY?t=10253) 回顾 Q3 示例问题：问题不在模型，而在上下文（context）。
- [2:51:02](https://youtu.be/Je3JeVtKfhY?t=10262) Felix 表示要切换到演示，展示日常如何使用 Cortex AI。
- [2:51:19](https://youtu.be/Je3JeVtKfhY?t=10279) 画面显示代码：用 Slack Bot Token 初始化 App，AGENT_API_ENDPOINT 指向 /api/v2/cortex/agent:run，SEARCH_SERVICE 为 DASH_DB.DASH_SCHEMA.VEHICLES_INFO，语义模型为 supply_chain.yaml，用 JWTGenerator 生成 token。
- [2:51:19](https://youtu.be/Je3JeVtKfhY?t=10279) 画面步骤：初始化 DashBot Slack App with Cortex Agent API、初始化 Trulens Observability Recorder、根据 Slack slash command 调用 Cortex Agent API。
- [2:51:44](https://youtu.be/Je3JeVtKfhY?t=10304) 演示为日常工作使用 AI 的简化版，通过 Slack 提问。
- [2:52:08](https://youtu.be/Je3JeVtKfhY?t=10328) 观众提示看不到屏幕，Felix 承认忘记点击共享。

![AI Is Transforming Every Vertical and Function And It’s Doing It Fast.](images/Day3/f817.jpg)

画面 [2:50:30](https://youtu.be/Je3JeVtKfhY?t=10230)：AI Is Transforming Every Vertical and Function And It’s Doing It Fast.

### 上下文测试：Lexi 拒答并提 Jira ticket

- [2:52:19](https://youtu.be/Je3JeVtKfhY?t=10339) 画面显示 Lexi Dev 聊天界面，支持 Help、Status、Clear 等命令。
- [2:52:21](https://youtu.be/Je3JeVtKfhY?t=10341) Felix 提出一个典型的上下文测试问题：按阶段计算加权 pipeline（使用每个商机的记录胜率）。
- [2:52:31](https://youtu.be/Je3JeVtKfhY?t=10351) 说明演示数据来自 Snowflake 人员提供的测试数据，不含机密信息。
- [2:52:46](https://youtu.be/Je3JeVtKfhY?t=10366) 这个问题是有意设计的：他清楚数据中没有胜率，agent 不应返回结果。
- [2:53:12](https://youtu.be/Je3JeVtKfhY?t=10392) 画面显示 Lexi 的回答：Marketing Datamart 的商机数据包含阶段、金额、关闭日期、类型、潜在客户来源等，但缺少 win probability。
- [2:53:12](https://youtu.be/Je3JeVtKfhY?t=10392) Lexi 提出替代方案：展示未加权的按阶段 pipeline，或创建 Jira ticket 请 Data & Analytics 团队在商机数据中添加胜率，并询问用户选哪个。
- [2:53:14](https://youtu.be/Je3JeVtKfhY?t=10394) Agent 正确回答无法计算加权 pipeline，因为数据不存在，展示了上下文不足时不会编造。
- [2:53:22](https://youtu.be/Je3JeVtKfhY?t=10402) 介绍 Lexi 是他们的数据 agent，基于 Cortex AI 通过 API 接口构建。
- [2:53:38](https://youtu.be/Je3JeVtKfhY?t=10418) 演示通过 Lexi 提出创建 Jira ticket 的请求，展示日常工作流程。
- [2:53:46](https://youtu.be/Je3JeVtKfhY?t=10426) 解释演示场景：利益相关者提出数据模型中没有的新指标需求，触发典型的数据工程工作流。
- [2:54:01](https://youtu.be/Je3JeVtKfhY?t=10441) 先提出问题，再让 Lexi 创建 Jira ticket 进行初步分流（triage）。
- [2:54:21](https://youtu.be/Je3JeVtKfhY?t=10461) 画面显示 Lexi 生成的 data request ticket：'Add Weighted Pipeline metric by opportunity stage'，含原始问题、检查的 Marketing Datamart、缺失的 win probability 字段及请求内容 SUM(amount * probability)。
- [2:54:27](https://youtu.be/Je3JeVtKfhY?t=10467) 强调 ticket 包含完整上下文：说明缺少什么、可用的字段（stage、amount、close date、type、lead source）以及期望的指标定义。
- [2:54:36](https://youtu.be/Je3JeVtKfhY?t=10476) 画面显示 Lexi 回复：已创建 DT-8399，加入 DnA Sprint 22，团队为 DT: Data and Analytics，状态为 to do 且未分配。
- [2:54:39](https://youtu.be/Je3JeVtKfhY?t=10479) 发现 ticket 未分配给自己，于是让 Lexi 将其指派给他本人。
- [2:55:05](https://youtu.be/Je3JeVtKfhY?t=10505) 刷新 Jira 页面后确认 assignee 已变为自己。
- [2:55:19](https://youtu.be/Je3JeVtKfhY?t=10519) 说明历史记录中每个操作都以他本人的身份在 Jira 中执行，因为 agent 是通过 MCP server 代表他行事的。
- [2:55:35](https://youtu.be/Je3JeVtKfhY?t=10535) 让 Lexi 执行该 ticket：画面显示其完整回复，包括 DT-8399 详情——原始问题、检查的 Marketing Datamart (opportunities)、缺失的 win probability、期望的 Weighted Pipeline 指标定义（amount × probability 求和、可按 stage 拆分）。
- [2:55:35](https://youtu.be/Je3JeVtKfhY?t=10535) Lexi 提醒 Jira 自动将优先级设为 Highest，建议人工确认是否修改；ticket 已指派给 Felix。

![What's our weighted pipeline by stage, using each opportunity's recorded win](images/Day3/f831.jpg)

画面 [2:53:12](https://youtu.be/Je3JeVtKfhY?t=10392)：What's our weighted pipeline by stage, using each opportunity's recorded win probability?

![Lexi data request: Add Weighted Pipeline metric by opportunity stage](images/Day3/f836.jpg)

画面 [2:54:21](https://youtu.be/Je3JeVtKfhY?t=10461)：Lexi data request: Add Weighted Pipeline metric by opportunity stage

### CoCo 自动开发：dry run 到 PR 合并

- [2:55:44](https://youtu.be/Je3JeVtKfhY?t=10544) 转到 CoCo 环境，指示其处理 Jira 中的 ticket；说明 CoCo 也通过 MCP 集成，能访问他的账户。
- [2:56:13](https://youtu.be/Je3JeVtKfhY?t=10573) CoCo 读取 ticket 内容并理解需求上下文；画面短暂显示 Pull requests 页面提示暂无待处理 PR。
- [2:56:29](https://youtu.be/Je3JeVtKfhY?t=10589) 对比传统人工流程：分析工程师需在 Jira 领取 ticket、triage、理解需求再开发；这些步骤现在由 agent 在后台完成。
- [2:56:53](https://youtu.be/Je3JeVtKfhY?t=10613) 重申 CoCo 不只做工作，还遵守治理边界，确保数据留在被允许的上下文范围内。
- [2:57:12](https://youtu.be/Je3JeVtKfhY?t=10632) CoCo 会先 spin up Sandbox 做测试数据验证，确认无误后才部署；本例中它先做 dry run，YAML 通过验证，未实际部署。
- [2:57:34](https://youtu.be/Je3JeVtKfhY?t=10654) CoCo 接着在他的 repo 中创建 pull request；他已配置好环境，CoCo 知道 repo 位置并能代表他操作。
- [2:57:58](https://youtu.be/Je3JeVtKfhY?t=10678) Cortex Code 弹窗询问是否打开外部网站（Azure DevOps PR 链接 Chatbot_Demo repo，PR 15728），流程为：action ticket → dry run 验证 → commit/push → 开 PR → 更新 ticket。
- [2:58:07](https://youtu.be/Je3JeVtKfhY?t=10687) 打开 PR：DT-8399，为 Marketing semantic view 新增 fact OPPORTUNITIES.WIN_PROBABILITY 和 metric WEIGHTED_PIPELINE = SUM(amount * probability) / 100，可按 opportunity stage 分组，无 merge conflicts。
- [2:58:20](https://youtu.be/Je3JeVtKfhY?t=10700) 作为 co-reviewer/architect，人工需审查代码；满意后 approve 并 complete，合并到 main 分支——他现场完成了合并。
- [2:58:37](https://youtu.be/Je3JeVtKfhY?t=10717) PR 已完成：Merged PR 15726，从 feature/DT-8399-weighted-pipeline 合入 main，合并后可删除该分支并完成关联 work item。
- [2:58:45](https://youtu.be/Je3JeVtKfhY?t=10725) 合并完成后回到 CoCo 告知 PR 已处理完毕。
- [2:59:11](https://youtu.be/Je3JeVtKfhY?t=10751) PR 合并后，Agent 拉取 main 分支最新代码，准备覆盖 chatbot agent 背后的 Semantic View。
- [2:59:21](https://youtu.be/Je3JeVtKfhY?t=10761) 部署前 Agent 先检查当前 grants：视图的 SELECT 授予了 PROD_AI_RO 和 PROD_AI_RW，由 SYSADMIN 所有，部署后可恢复权限，并以 SYSADMIN 身份部署。
- [2:59:33](https://youtu.be/Je3JeVtKfhY?t=10773) 部署完成后进行数据验证，确保部署后的数据准确。

![What I can do instead:](images/Day3/f837.jpg)

画面 [2:54:36](https://youtu.be/Je3JeVtKfhY?t=10476)：What I can do instead:

![Can you raise a fira ticket to add a Weighted Pipeline metric.](images/Day3/f843.jpg)

画面 [2:55:35](https://youtu.be/Je3JeVtKfhY?t=10535)：Can you raise a fira ticket to add a Weighted Pipeline metric.

![Data Bot Demo Day Presentation](images/Day3/f847.jpg)

画面 [2:57:58](https://youtu.be/Je3JeVtKfhY?t=10678)：Data Bot Demo Day Presentation

![DT-8399: Add Weighted Pipeline metric to Marketing semantic view](images/Day3/f851.jpg)

画面 [2:58:07](https://youtu.be/Je3JeVtKfhY?t=10687)：DT-8399: Add Weighted Pipeline metric to Marketing semantic view

![The PR is now approved and merged into main.](images/Day3/f861.jpg)

画面 [2:59:21](https://youtu.be/Je3JeVtKfhY?t=10761)：The PR is now approved and merged into main. Can you please deploy it

### 基于角色的数据权限演示

- [3:00:36](https://youtu.be/Je3JeVtKfhY?t=10836) Felix 切换到低权限角色，演示以普通业务用户身份测试数据安全，确认无员工数据访问权。
- [3:01:06](https://youtu.be/Je3JeVtKfhY?t=10866) 以 WWG_DNA_CHATBOT_LEXI 角色询问名为 Tyle 的员工列表，Agent 拒绝：该角色无权读取 HR Datamart 中的 EMPLOYEE_DIM 表。
- [3:01:08](https://youtu.be/Je3JeVtKfhY?t=10868) Agent 给出替代方案：请 Snowflake 管理员或 Data & Analytics 团队授予 SWT_DEMO_SCHEMA.EMPLOYEE_DIM 读权限，或改查 Sales Datamart 的销售代表姓名，或提交 Jira 工单。
- [3:01:14](https://youtu.be/Je3JeVtKfhY?t=10874) 同一 Agent、同一模型，权限差异完全来自运行时角色（role-based access control）。
- [3:01:22](https://youtu.be/Je3JeVtKfhY?t=10882) Felix 在 Settings 中将角色切换为 SYSADMIN 级高权限角色，再问同样的问题。
- [3:01:39](https://youtu.be/Je3JeVtKfhY?t=10899) 切换高权限角色后，Agent 成功查询：5 名员工名字含 Tyle，其中 4 人名为 Tyler，1 人姓 Tyler（Nathaniel Tyler）。
- [3:01:49](https://youtu.be/Je3JeVtKfhY?t=10909) Agent 主动提示结果不含在职状态，可补充在职状态、职位、部门和地点等信息。
- [3:01:58](https://youtu.be/Je3JeVtKfhY?t=10918) Felix 补充：HR 或高级经理等有权限的角色查询员工数据会得到相同结果。

![Coco AI for Jira Day Presentation](images/Day3/f860.jpg)

画面 [2:58:47](https://youtu.be/Je3JeVtKfhY?t=10727)：Coco AI for Jira Day Presentation

![Claude Dev Day Presentation](images/Day3/f867.jpg)

画面 [2:59:52](https://youtu.be/Je3JeVtKfhY?t=10792)：Claude Dev Day Presentation

![Weighted Pipeline by Stage with Win Probability](images/Day3/f872.jpg)

画面 [3:00:20](https://youtu.be/Je3JeVtKfhY?t=10820)：Weighted Pipeline by Stage with Win Probability

![Good afternoon, Felix](images/Day3/f880.jpg)

画面 [3:00:49](https://youtu.be/Je3JeVtKfhY?t=10849)：Good afternoon, Felix

![List of Employees Named Tyle](images/Day3/f884.jpg)

画面 [3:01:08](https://youtu.be/Je3JeVtKfhY?t=10868)：List of Employees Named Tyle

### 部署后验证与总结

- [3:02:14](https://youtu.be/Je3JeVtKfhY?t=10934) 总结演示要点：同一数据、同一 context 与 semantic view，两个不同 persona 问同一问题，结果完全不同。
- [3:02:24](https://youtu.be/Je3JeVtKfhY?t=10944) 回到 CoCo，pull request 已部署，Agent 提示在新 chat 中重新提问。
- [3:02:28](https://youtu.be/Je3JeVtKfhY?t=10948) 画面显示部署过程：以 SYSADMIN 部署合并后的 main（PR 15726）到 MARKETING_SEMANTIC_VIEW，并确认 PROD_AI_RD 和 PROD_AI_RW 的 SELECT 权限在部署后仍然保留。
- [3:02:47](https://youtu.be/Je3JeVtKfhY?t=10967) Felix 不回 Teams，直接在 CoCo 新 chat 中重问 Weighted Pipeline 问题，预测这次会给出正确结果。
- [3:03:14](https://youtu.be/Je3JeVtKfhY?t=10994) Agent 开始运行查询：按各 opportunity 记录的 win probability 计算分阶段 weighted pipeline。
- [3:03:28](https://youtu.be/Je3JeVtKfhY?t=11008) 结果确认：由于新指标已加入 Semantic View，Agent 成功返回所需数据，随后 Felix 停止共享屏幕。
- [3:03:49](https://youtu.be/Je3JeVtKfhY?t=11029) Felix 总结：团队日常工作即借助 Snowflake Cortex 开箱即用的能力，更聪明、更快速地完成工作。
- [3:04:04](https://youtu.be/Je3JeVtKfhY?t=11044) 重申三大关键支柱，强调 context 是关键，能在政府环境中显著加快交付。
- [3:06:01](https://youtu.be/Je3JeVtKfhY?t=11161) Felix 回答：AI 已彻底改变了他日常的工作方式，每天上班登录后最想对话的对象就是 CoCo。
- [3:06:20](https://youtu.be/Je3JeVtKfhY?t=11180) 主持人分享自己也在试用新宣布的 CoCoBots private preview，表示「more CoCo, more often」。
- [3:06:50](https://youtu.be/Je3JeVtKfhY?t=11210) Felix 表示自己尚未使用移动端 CoCo，但推测业务用户在用：他看到晚上 8 点、11 点、早 7 点的请求，认为这些不可能来自 PC 端登录。

![Day Presentation](images/Day3/f895.jpg)

画面 [3:02:28](https://youtu.be/Je3JeVtKfhY?t=10948)：Day Presentation

![Can you raise a Jira ticket to add a Weighted Pipeline metric.](images/Day3/f898.jpg)

画面 [3:02:44](https://youtu.be/Je3JeVtKfhY?t=10964)：Can you raise a Jira ticket to add a Weighted Pipeline metric.

![Calculating Weighted Pipeline by Stage Using Win Probability](images/Day3/f904.jpg)

画面 [3:03:17](https://youtu.be/Je3JeVtKfhY?t=10997)：Calculating Weighted Pipeline by Stage Using Win Probability


## 14. Agentic ML in Action：Anudeep 讲解用 Snowflake CoCo 训练、部署与监控模型

### 概要

主持人 Travis 介绍下一位演讲者、澳大利亚 Solution Engineer Anudeep Ayinaparthi，其议题为用 Snowflake CoCo 实现 Agentic ML 的训练、部署与监控，时长 45 分钟。Travis 称这是 Day 3 最令人兴奋的话题之一，建议数据团队让数据科学同事关注。

### 开场与背景介绍

- [3:10:39](https://youtu.be/Je3JeVtKfhY?t=11439) 下一位演讲者 Anudeep Ayinaparthi 已就位，Travis 称其带着 developer/builder 的氛围。
- [3:10:54](https://youtu.be/Je3JeVtKfhY?t=11454) Travis 认为Agentic ML / AI 驱动的 ML 非常令人兴奋，建议数据团队提醒数据科学同事关注 Snowflake 在这方面的进展。
- [3:11:25](https://youtu.be/Je3JeVtKfhY?t=11485) 该场次时长 45 分钟；Anudeep 是常驻悉尼（澳大利亚）的 Solution Engineer、领域专家，代表 Team ANZ 参与本次活动。
- [3:11:59](https://youtu.be/Je3JeVtKfhY?t=11519) 鼓励观众将问题发到聊天区 Q&A，结尾会留时间讨论部分问题。

![DAY 3 - Build and Use AI Agents](images/Day3/f927.jpg)

画面 [3:10:16](https://youtu.be/Je3JeVtKfhY?t=11416)：DAY 3 - Build and Use AI Agents

![Agentic ML in Action: Train, Deploy and Monitor Models with Snowflake CoCo](images/Day3/f930.jpg)

画面 [3:10:38](https://youtu.be/Je3JeVtKfhY?t=11438)：Agentic ML in Action: Train, Deploy and Monitor Models with Snowflake CoCo

![What makes a great data scientist?](images/Day3/f940.jpg)

画面 [3:12:43](https://youtu.be/Je3JeVtKfhY?t=11563)：What makes a great data scientist?

### 判断力才是关键：故事与愿景

- [3:12:39](https://youtu.be/Je3JeVtKfhY?t=11559) 开场问题：什么区分优秀与卓越的数据科学家——编码能力、前沿模型知识、统计学功底都重要，但关键是知道何时、何地、如何应用这些技能。
- [3:13:28](https://youtu.be/Je3JeVtKfhY?t=11608) 早年客户流失挽留项目：自学 uplift modeling（T-learners、X-learners、S-learners），花两周建模，目标是找出能挽留客户的最小折扣，预计留存率提升 15%、成本降低 30%。
- [3:13:48](https://youtu.be/Je3JeVtKfhY?t=11628) 团队一位资深数据科学家用约两小时写了简单的 if-then-else 算法，效果远好于他花两周构建的 ML 模型。
- [3:14:13](https://youtu.be/Je3JeVtKfhY?t=11653) 领悟：自己有编码能力但缺乏先尝试更优方案的经验——判断力（judgment）才是区分优秀与卓越数据科学家的关键。
- [3:14:39](https://youtu.be/Je3JeVtKfhY?t=11679) 卓越的数据科学家关注真正产生价值的环节：分析解读输出、理解预测对象行为、权衡取舍，追求业务实际价值而非单纯准确率。
- [3:15:04](https://youtu.be/Je3JeVtKfhY?t=11704) 但在紧迫的截止日期、复杂的技术栈和困难的数据面前，这一目标很难实现。
- [3:15:15](https://youtu.be/Je3JeVtKfhY?t=11715) 画面《Agentic ML Is Dramatically Transforming ML》：今天数据科学家时间分配为数据清洗与准备 60%、管理与配置 30%、判断 10%；未来将变为指导与策略 60%、工作流监督 30%、审批 10%，焦点从数据准备转向策略。
- [3:16:00](https://youtu.be/Je3JeVtKfhY?t=11760) 编码 agent 的代码生成与推理能力已跨越门槛，可以想到即创建、实验和实现想法。
- [3:16:11](https://youtu.be/Je3JeVtKfhY?t=11771) 演讲目标：用 Snowflake 从必要但枯燥的工作中夺回时间，把更多时间花在需要专业判断的高价值任务上：引导系统、决定什么重要、解读结果。

![Agentic ML Is Dramatically Transforming ML V](images/Day3/f942.jpg)

画面 [3:15:15](https://youtu.be/Je3JeVtKfhY?t=11715)：Agentic ML Is Dramatically Transforming ML V

### 为何 Agentic ML 难以落地

- [3:16:37](https://youtu.be/Je3JeVtKfhY?t=11797) Agentic ML 难以实现的原因：上下文是关键，agent 需要先理解数据才能提取价值，但数据与 ML 平台分离时很难做到。
- [3:16:46](https://youtu.be/Je3JeVtKfhY?t=11806) 画面《Why Most Teams Are Blocked on Agentic ML?》三大障碍：数据分离、系统与工具孤岛、治理复杂（多份数据副本导致身份与 RBAC 割裂）；对应方案是 Snowflake 中统一、数据感知的 ML 工作流。
- [3:17:00](https://youtu.be/Je3JeVtKfhY?t=11820) 一旦要把数据移到外部训练，就会失去治理、引入延迟和安全攻击面。
- [3:17:08](https://youtu.be/Je3JeVtKfhY?t=11828) feature store、训练环境、部署环境彼此分离时，就得拼凑脆弱的流水线，还要让 agent 跨越割裂系统工作。
- [3:17:20](https://youtu.be/Je3JeVtKfhY?t=11840) 跨多个平台发现、管理和治理数据、特征和模型是一场噩梦。
- [3:17:31](https://youtu.be/Je3JeVtKfhY?t=11851) Snowflake 上 ML 平台与数据平台是同一个，无需移动数据，agent 对数据和元数据有受治理的访问权限，拥有完整上下文。
- [3:17:52](https://youtu.be/Je3JeVtKfhY?t=11872) 内置治理使整条流水线和 agent 都在安全边界内运行，只看到被授权的数据。

![Why Most Teams Are Blocked on Agentic ML?](images/Day3/f945.jpg)

画面 [3:16:49](https://youtu.be/Je3JeVtKfhY?t=11809)：Why Most Teams Are Blocked on Agentic ML?

### Snowflake CoCo 与 ML 平台概览

- [3:18:08](https://youtu.be/Je3JeVtKfhY?t=11888) 介绍 Snowflake CoCo：专为数据工作打造的编码 agent，直接在 Snowflake 内运行，与数据、治理和计算同平台，天然具备上下文。
- [3:18:10](https://youtu.be/Je3JeVtKfhY?t=11890) 画面《Snowflake CoCo: The AI Coding Agent for Data》：从'I have an idea'到'it's deployed'快速推进，加速端到端开发。
- [3:18:39](https://youtu.be/Je3JeVtKfhY?t=11919) CoCo 是自动化从数据到预测洞察全流程的 ML agent，可自动化数据准备、特征工程、训练、评估和部署。
- [3:18:45](https://youtu.be/Je3JeVtKfhY?t=11925) CoCo 采用迭代推理，把复杂问题拆成小步骤，可编排专门的子 agent 并行工作（Multi-Agent Orchestration）。
- [3:18:56](https://youtu.be/Je3JeVtKfhY?t=11936) 它在安全沙箱中执行完整可运行的代码，用上一步结果指导下一步，能规划、执行、观察输出并自适应调整，区别于简单 co-pilot。
- [3:19:18](https://youtu.be/Je3JeVtKfhY?t=11958) 两种使用方式：Snowsight 或通过 CLI 本地开发；无论在哪里工作都是同一个 agent，能力和治理完全相同。
- [3:19:21](https://youtu.be/Je3JeVtKfhY?t=11961) 画面《When To Use》：Snowsight 适合探索与实验（可视化数据剖析、内嵌图表、一键创建 CPU/GPU 运行时、Git 与共享工作区协作）；本地开发适合自动化与部署（集成现有项目、Cursor/VS Code、CI/CD、流水线自动化与 ML Jobs）。
- [3:19:52](https://youtu.be/Je3JeVtKfhY?t=11992) CoCo 高效的原因之一是拥有一整套 skills——教 CoCo 如何使用 Snowflake 的专门指令集。
- [3:19:56](https://youtu.be/Je3JeVtKfhY?t=11996) 画面《Agentic ML Skills in CoCo Across the Model Lifecycle》：Develop & Iterate、Orchestrate & Automate、Manage、Deploy & Serve、Monitor，包括分布式训练（XGBoost、LightGBM、PyTorch）、基于 Task DAG 的流水线编排、Model Registry、Feature Store 和模型监控。
- [3:20:25](https://youtu.be/Je3JeVtKfhY?t=12025) skills 远超文档内容，捕获设计 ML 工作流的最佳实践；类比初次使用 Snowflake 的用户 vs 精通平台的专职 ML 工程师。
- [3:20:47](https://youtu.be/Je3JeVtKfhY?t=12047) skill 无需配置，提示 ML 相关任务时自动触发；也可手动输入 /machine-learning 显式加载。
- [3:21:05](https://youtu.be/Je3JeVtKfhY?t=12065) 加载后 skills 会根据提问路由到专门的子 skill，每条消息时重新评估；训练用 training skill，部署时无缝切换到 deployment skill，同时保留对话上下文。
- [3:21:25](https://youtu.be/Je3JeVtKfhY?t=12085) 演示前看 Snowflake ML 平台全景：Snowflake 不仅能带来任何数据，也能带来任何模型；已有预训练模型可作为一等对象在 Snowflake 中管理和部署。
- [3:21:37](https://youtu.be/Je3JeVtKfhY?t=12097) 画面《Snowflake ML》：统一平台上对数据、模型、Notebook、特征的原生上下文感知；入口包括 Snowflake CoCo、Snowflake Notebooks、External IDEs 与 ML-Optimized Warehouse。
- [3:21:49](https://youtu.be/Je3JeVtKfhY?t=12109) 自建模型可用 Cursor、VS Code、Jupyter Notebooks 等外部 IDE 直连 Snowflake 数据；也可用 Snowflake Notebooks 混用 SQL 与 Python。
- [3:22:11](https://youtu.be/Je3JeVtKfhY?t=12131) 无论用什么工具，ML 流水线每一步都在 Snowflake 上执行，由 ML Optimized Warehouses 到 GPU Compute Pools 的计算层支撑 [?]。
- [3:22:25](https://youtu.be/Je3JeVtKfhY?t=12145) CoCo 位于平台最顶层，负责编排从开发、部署到监控的整个 ML 生命周期。
- [3:22:36](https://youtu.be/Je3JeVtKfhY?t=12156) Snowflake ML 已在生产环境大规模验证，超过 6,000 家月活跃客户，覆盖金融、零售、科技、医疗等行业。
- [3:22:48](https://youtu.be/Je3JeVtKfhY?t=12168) 客户案例：fmbo 预测与异常检测 ML 开发自动化带来 10x 开发效率提升；PayPal 自动化实时费用估算准确率 97-99%、支撑 1400 万笔实时交易；attentive 十亿行级营销个性化较传统 Tecton 特征存储提速 68%、成本节省 30%。

![Snowflake CoCo: The AI Coding Agent for Data](images/Day3/f955.jpg)

画面 [3:18:10](https://youtu.be/Je3JeVtKfhY?t=11890)：Snowflake CoCo: The AI Coding Agent for Data

![Snowflake CoCo: Your ML Agent with Full Co](images/Day3/f957.jpg)

画面 [3:18:40](https://youtu.be/Je3JeVtKfhY?t=11920)：Snowflake CoCo: Your ML Agent with Full Co

![Snowflake CoCo: Your ML Agent with Full Control](images/Day3/f964.jpg)

画面 [3:19:06](https://youtu.be/Je3JeVtKfhY?t=11946)：Snowflake CoCo: Your ML Agent with Full Control

![When To Use](images/Day3/f965.jpg)

画面 [3:19:21](https://youtu.be/Je3JeVtKfhY?t=11961)：When To Use

![Agentic ML Skills in CoCo Across the Model L](images/Day3/f968.jpg)

画面 [3:19:56](https://youtu.be/Je3JeVtKfhY?t=11996)：Agentic ML Skills in CoCo Across the Model L

![Snowflake ML](images/Day3/f976.jpg)

画面 [3:21:37](https://youtu.be/Je3JeVtKfhY?t=12097)：Snowflake ML

### 演示一：EDA 与 AutoML 建模

- [3:23:03](https://youtu.be/Je3JeVtKfhY?t=12183) 演示聚焦三个环节：探索、分析并构建模型；创建 Feature Store 并注册模型；将模型投入运营。
- [3:23:37](https://youtu.be/Je3JeVtKfhY?t=12217) 数据科学家应把时间花在理解数据、运用领域知识构建特征上，而不是清洗数据、写代码画图等枯燥工作。
- [3:24:07](https://youtu.be/Je3JeVtKfhY?t=12247) 画面《Exploratory Data Analysis》：提示词「Analyze, explore, and profile the data in a notebook」，产出可复现的可视化分析 Notebook、数据质量综合报告及指导特征工程的洞察。
- [3:24:08](https://youtu.be/Je3JeVtKfhY?t=12248) 把 EDA 拆成两部分：数据卫生（nulls、outliers、skew）和理解数据（数据类型、分布、目标变量与特征的相关性）。
- [3:24:37](https://youtu.be/Je3JeVtKfhY?t=12277) 如果有数千列，逐列分析和修正数据问题会耗时极久，因此可让 CoCo 承担这类重活。
- [3:25:02](https://youtu.be/Je3JeVtKfhY?t=12302) 演示视频开始：让 CoCo 分析和剖析数据并把结果写入 notebook，自动完成数据卫生检查；CoCo 自动标记有问题的列。
- [3:25:19](https://youtu.be/Je3JeVtKfhY?t=12319) 手写这类 EDA 代码原本需要 1-2 小时，现在几秒内就能查看和修改；展示的是真实的 notebook cells，用户可自行编辑或借助 CoCo 的 notebook 上下文继续分析。
- [3:25:21](https://youtu.be/Je3JeVtKfhY?t=12321) EDA 结果：ML_LTV_TRANSACTIONS 表 44,107 行、500 客户、3 渠道、5 产品品类，时间跨度约 18 个月（Nov 2024 - Sep 2026）。
- [3:25:28](https://youtu.be/Je3JeVtKfhY?t=12328) AMOUNT 剖析：均值 371.24、中位数 177.94，右偏（skewness=1.93），按 IQR 方法 9.6%（4,238 笔）高端异常值；客户平均 88 笔交易，中位 LTV 30,210、平均 LTV 32,749；零 nulls、零重复。
- [3:25:41](https://youtu.be/Je3JeVtKfhY?t=12341) 特征工程、模型训练、测试各有对应 CoCo skill，现已打包成一个超级 skill。
- [3:25:58](https://youtu.be/Je3JeVtKfhY?t=12358) AutoML sub-skill：一次对话从数据到模型，用自然语言描述预测目标，CoCo 处理 EDA、特征工程、训练和评估全流程；画面四步：DESCRIBE 配置任务与时间预算、INSPECT 防数据泄漏、BUILD 自动特征工程与超参优化、DELIVER 验证结果与建议。
- [3:26:28](https://youtu.be/Je3JeVtKfhY?t=12388) 演示：让 CoCo 构建预测未来 90 天客户消费额的回归模型；目标是 regression，CoCo 也支持 classification、forecasting 和 clustering。
- [3:26:42](https://youtu.be/Je3JeVtKfhY?t=12402) CoCo 会基于目标自动探索数据并提出机器学习配置。
- [3:26:49](https://youtu.be/Je3JeVtKfhY?t=12409) 计划配置：Regression，目标为客户最后 90 天总消费额，评估指标 RMSE（主）、R-squared 与 MAE（次），80/20 按客户分组切分，特征窗口为 cutoff 前全部交易。
- [3:26:55](https://youtu.be/Je3JeVtKfhY?t=12415) checkpoint 弹窗确认计划：可继续、缩短或延长时间预算、反馈修改或要求澄清。
- [3:27:15](https://youtu.be/Je3JeVtKfhY?t=12435) 第一步 INSPECT：检查数据泄漏、类别不平衡、异常值剔除，在 notebook 中运行分析后汇总结果。
- [3:27:31](https://youtu.be/Je3JeVtKfhY?t=12451) 质量检查结果：500 客户、33 个特征、无空值；目标均值 5,359、中位 5,025、标准差 2,465，仅 17 个（3.4%）极端异常值。
- [3:27:31](https://youtu.be/Je3JeVtKfhY?t=12451) 相关性最高的特征为 TOTAL_TXN_COUNT（0.45）、TXN_PER_DAY（0.44），频率和近期性信号占主导；N_CHANNELS 与 N_CATEGORIES 因是常量被丢弃。
- [3:27:47](https://youtu.be/Je3JeVtKfhY?t=12467) AutoML 通过多个 trial 迭代：Trial 1 为手动特征工程 + 6 个默认参数模型（RFM + 行为特征）。
- [3:27:56](https://youtu.be/Je3JeVtKfhY?t=12476) Trial 1 报告：RandomForest 领先，Test RMSE $2,018，比基线好 16%，Test R² 0.290；LightGBM/XGBoost 因训练集仅 400 行表现不佳。
- [3:28:01](https://youtu.be/Je3JeVtKfhY?t=12481) 过拟合检查：RF 的 CV RMSE（2,216）与 Test RMSE（2,018）接近，无过拟合；随后 Trial 2 对前两名模型做超参调优。
- [3:28:10](https://youtu.be/Je3JeVtKfhY?t=12490) 试验持续迭代直到达到精度阈值或用完实验时间预算；本次预算 30 分钟（默认值），可调低快速得粗糙结果，或调高做更彻底的实验。
- [3:28:36](https://youtu.be/Je3JeVtKfhY?t=12516) 实验结束后 CoCo 给出所有模型的报告与 leaderboard，包含指标对比、关键发现（如 Top 5 特征）及建议的后续步骤（注册模型、Deep research、推理、监控）。
- [3:28:38](https://youtu.be/Je3JeVtKfhY?t=12518) 可通过 snowflake.snowpark 的 ExperimentTracking 将实验日志记录到 Snowflake Experiment Tracking。
- [3:28:43](https://youtu.be/Je3JeVtKfhY?t=12523) 最终 Champion 为 Stack (T3) 模型：Test RMSE $1,963、R² 0.328，比 Naive Baseline（RMSE $2,401）降低 18.3%；MAE $1,634 较基线降 13.1%；RF Tuned (T2) RMSE $1,977 次之。
- [3:29:06](https://youtu.be/Je3JeVtKfhY?t=12546) 总结：从想法到建好模型只需看一集电视剧的时间，无需写代码，只需指挥、引导并用判断力开发模型。
- [3:29:22](https://youtu.be/Je3JeVtKfhY?t=12562) 想要更多控制可逐个 skill 手动执行；想快速验证想法可让 CoCo 快速生成 MVP 再迭代。

![Triggering ML Skill](images/Day3/f970.jpg)

画面 [3:20:48](https://youtu.be/Je3JeVtKfhY?t=12048)：Triggering ML Skill

![Snowflake ML: Trusted ML Partner for 6K+ Cust](images/Day3/f984.jpg)

画面 [3:22:35](https://youtu.be/Je3JeVtKfhY?t=12155)：Snowflake ML: Trusted ML Partner for 6K+ Cust

![Exploratory Data Analysis](images/Day3/f993.jpg)

画面 [3:24:11](https://youtu.be/Je3JeVtKfhY?t=12251)：Exploratory Data Analysis

### 演示二：Feature Store 与模型注册

- [3:29:37](https://youtu.be/Je3JeVtKfhY?t=12577) 进入下一步：生产化（productionize），切换到 CoCo CLI 演示完整部署工作流。
- [3:29:39](https://youtu.be/Je3JeVtKfhY?t=12579) Snowflake Model Lifecycle：Develop & Iterate、Orchestrate & Automate、Manage、Deploy & Serve、Monitor，底层为 Unified Governance。
- [3:29:55](https://youtu.be/Je3JeVtKfhY?t=12595) 演示用 prompt 为 LTV 模型创建 Feature Store：point-in-time 正确的训练/推理数据集生成、单一事实来源消除 train/serve skew、模块化可复用版本化的 feature views。
- [3:30:02](https://youtu.be/Je3JeVtKfhY?t=12602) 特征留在 notebook 的问题：每次重训都要跑整个特征工程脚本，生产环境不想靠 notebook 管理特征，其他团队复用只能复制代码。
- [3:30:31](https://youtu.be/Je3JeVtKfhY?t=12631) 因此引入 Snowflake Feature Store：让特征可复用、有版本治理，并在训练与推理间保持一致。
- [3:30:36](https://youtu.be/Je3JeVtKfhY?t=12636) 演示用 prompt「Create a feature store for my LTV model」，CoCo 先给出执行计划并询问是否继续或修改。
- [3:30:49](https://youtu.be/Je3JeVtKfhY?t=12649) 确认后 CoCo 创建了 5 个 feature views，注册 entity 与 feature views、添加描述并为所有特征注册每日刷新。
- [3:31:04](https://youtu.be/Je3JeVtKfhY?t=12664) Feature Store 名为 COCO_DB_LTV_FEATURE_STORE：5 个 category-based feature views 共 39 个特征，状态均为 ACTIVE。
- [3:31:08](https://youtu.be/Je3JeVtKfhY?t=12668) CoCo 同时生成了全部代码，包括 FeatureView 定义；团队可直接发现可信特征并在各模型间一致使用，无需各自重建逻辑。
- [3:31:36](https://youtu.be/Je3JeVtKfhY?t=12696) 注册后获得：自动检测依赖的版本化模型 artifact、连接模型→训练数据→feature views 的血缘、免手动打包即可部署；版本化数据集 LTV_TRAINING 也持久化用于可复现与血缘追踪。
- [3:31:41](https://youtu.be/Je3JeVtKfhY?t=12701) 推理需要一个可版本化、可追溯、可部署的受治理模型 artifact，第一步是把模型 log 到 Snowflake Model Registry。
- [3:31:51](https://youtu.be/Je3JeVtKfhY?t=12711) 演示用 prompt「Register this model in Snowflake Model Registry」，CoCo 先给计划并让用户指定模型名和版本名。
- [3:32:17](https://youtu.be/Je3JeVtKfhY?t=12737) 模型注册成功：名称 COCO_DB.COCO_SCHEMA.LTV_90x_SPEND_PREDICTOR [?]，版本 V1（default），框架 sklearn（StackingRegressor），函数 PREDICT / TRANSFORM，依赖 scikit-learn、xgboost、lightgbm，大小约 5.6 MB。
- [3:32:17](https://youtu.be/Je3JeVtKfhY?t=12737) 目标平台为 WAREHOUSE 和 SNOWPARK_CONTAINER_SERVICES，并给出 SQL 用法示例（SELECT ...!PREDICT）。
- [3:32:32](https://youtu.be/Je3JeVtKfhY?t=12752) CoCo 同样生成全部代码（如 Registry(session=...) 注册逻辑），可以检查其是否正确执行。

![UNIFIED GOVERNANCE](images/Day3/f990.jpg)

画面 [3:23:34](https://youtu.be/Je3JeVtKfhY?t=12214)：UNIFIED GOVERNANCE

### 实时部署模型：架构设计与确认执行

- [3:32:49](https://youtu.be/Je3JeVtKfhY?t=12769) 结果是一个版本化、受治理、可用于推理的可部署 Snowflake 资产；画面展示 Model Lifecycle in Snowflake：Develop & Iterate、Orchestrate & Automate、Manage、Deploy & Serve、Monitor，统一在 UNIFIED GOVERNANCE 之下。
- [3:32:57](https://youtu.be/Je3JeVtKfhY?t=12777) Anudeep 坦言自己是数据科学家、几乎不懂模型部署，但这正是 CoCo 的价值所在。
- [3:33:07](https://youtu.be/Je3JeVtKfhY?t=12787) 演示用 prompt「How can I serve this model in real time? Show me an architecture」，CoCo 提供可视化架构图、在线 serving 流程解释以及延迟、扩展性和设计方面的指导。
- [3:33:13](https://youtu.be/Je3JeVtKfhY?t=12793) CoCo 给出架构图，展示 Snowflake Model Registry 如何连接 Snowpark Container Services 以及服务如何处理推理请求。
- [3:33:24](https://youtu.be/Je3JeVtKfhY?t=12804) Anudeep 强调 CoCo 不只写代码，还能辅助设计决策、解释各组件如何配合；过去要交接给 ML 工程师的步骤现在数据科学家自己就能完成。
- [3:33:49](https://youtu.be/Je3JeVtKfhY?t=12829) 演示用 prompt「Deploy this model to SPCS and create a REST endpoint for online inference」，CoCo 按其给出的架构部署模型。
- [3:33:59](https://youtu.be/Je3JeVtKfhY?t=12839) CoCo 先列出可用 compute pools，因模型为纯 CPU 选择 SYSTEM_COMPUTE_POOL_CPU [?]。
- [3:34:05](https://youtu.be/Je3JeVtKfhY?t=12845) 部署计划包含模型 COCO_DB.COCO_SCHEMA.LTV_90D_SPEND_PREDICTOR V1、服务 LTV_PREDICTION_SERVICE、compute pool、ingress、最大实例数和预估部署时间，需用户确认后才执行。

![UNIFIED GOVERNANCE](images/Day3/f990.jpg)

画面 [3:23:34](https://youtu.be/Je3JeVtKfhY?t=12214)：UNIFIED GOVERNANCE

### 部署完成与 Agentic ML 循环理念

- [3:34:07](https://youtu.be/Je3JeVtKfhY?t=12847) 几分钟后容器构建完成、服务部署就绪，可用于低延迟在线推理。
- [3:34:17](https://youtu.be/Je3JeVtKfhY?t=12857) 整条端到端 ML 流水线全部搭建完成，耗时仅相当于手写数据清洗代码起步的时间。
- [3:34:27](https://youtu.be/Je3JeVtKfhY?t=12867) 关键点：这不是一次性流程而是循环——部署后学到新东西，问 CoCo 如何改进；CoCo 保持上下文、建议下一步，且给的是选择而非命令，不会自作主张执行。
- [3:34:30](https://youtu.be/Je3JeVtKfhY?t=12870) 结尾幻灯片总结 Ask → Build → Deploy：ASK 时 CoCo 指导（架构、下一步、解释已有工作），BUILD 时 CoCo 构建带血缘和版本化的受治理 artifacts，DEPLOY 时 CoCo 发布支持批量或实时的特征与模型，同一平台完成。
- [3:34:30](https://youtu.be/Je3JeVtKfhY?t=12870) 幻灯片引用客户证言：通过消除上下文切换并利用对数据和权限的完整感知，CoCo 将生产力提升了 10X [?]
- [3:34:48](https://youtu.be/Je3JeVtKfhY?t=12888) Anudeep 总结：这就是 Agentic ML——你始终在驾驶座上（in the driver's seat）。
- [3:35:12](https://youtu.be/Je3JeVtKfhY?t=12912) 幻灯片展示 Agentic ML 的时间分配转变：今天 Data Wrangling & Prep 占 60%、环境与配置管理占 30%、判断仅 10%；未来状态变为 Steering & Strategy 60%、Workflow Oversight 30%、审批 10%。
- [3:35:17](https://youtu.be/Je3JeVtKfhY?t=12917) 告别把大部分时间花在繁琐但必要的数据准备上的日子，让 CoCo 写代码探查数据、发现问题并修复。
- [3:35:29](https://youtu.be/Je3JeVtKfhY?t=12929) 环境依赖和算力管理交给 CoCo，数据科学家把时间用在执行判断、引导系统、解读结果上。
- [3:35:48](https://youtu.be/Je3JeVtKfhY?t=12948) 回应开场提问「什么区分伟大与优秀的数据科学家」——答案是 CoCo。

![Agentic ML Is Dramatically Transforming ML V](images/Day3/f1102.jpg)

画面 [3:35:12](https://youtu.be/Je3JeVtKfhY?t=12912)：Agentic ML Is Dramatically Transforming ML V

### 对谈：持续迭代与人机协同

- [3:36:19](https://youtu.be/Je3JeVtKfhY?t=12979) Travis 称赞 Anudeep 的方法论体现了完整生命周期，而非一次性工作：数据会变、训练会变、会有更好的新模型，整个工作流是持续迭代的。
- [3:36:35](https://youtu.be/Je3JeVtKfhY?t=12995) Travis 指出过去需要多人在不同环节分别擅长的整套流程，现在可在很短时间内端到端完成。
- [3:37:05](https://youtu.be/Je3JeVtKfhY?t=13025) Travis 认为 AI 帮助推动项目走向结果，能进一步释放分析师和数据科学家的核心技能。
- [3:37:21](https://youtu.be/Je3JeVtKfhY?t=13041) Travis 提问：办这场 session 是因为觉得了解 Snowflake ML 和 CoCo 的人还不够多，客户意识到这一点后的反应如何？
- [3:37:35](https://youtu.be/Je3JeVtKfhY?t=13055) Anudeep 分享今年二月为客户做 POC 时尝试用 CoCo 构建 ML pipeline：指定数据并说明需求即可。
- [3:37:52](https://youtu.be/Je3JeVtKfhY?t=13072) Anudeep 坦言一开始经历了一点职业危机，担心一个月后失业，但很快意识到并非如此。
- [3:38:06](https://youtu.be/Je3JeVtKfhY?t=13086) 他发现仍需要自己引导 CoCo：CoCo 会做出他不会做的假设，他审阅分析后回去要求修改。
- [3:38:21](https://youtu.be/Je3JeVtKfhY?t=13101) 最终体验变成一种对话，像与演讲开头提到的高级数据科学家头脑风暴，人与 CoCo 协同产出的结果比任何一方独立完成都更好。
- [3:38:52](https://youtu.be/Je3JeVtKfhY?t=13132) Anudeep 表示很多人擅长 EDA 但不知如何部署模型，他自己也曾如此，把模型推向生产一直是他人的瓶颈。
- [3:39:07](https://youtu.be/Je3JeVtKfhY?t=13147) 用 CoCo 后部署变得容易，虽然未必直接用于企业生产环境，但至少可自行快速完成测试性部署。
- [3:39:27](https://youtu.be/Je3JeVtKfhY?t=13167) 他观察到过去五六个月人们的转变：AI 不是替代而是增强自己。
- [3:39:59](https://youtu.be/Je3JeVtKfhY?t=13199) Travis 开始回顾 Tony Schofield 早前的节日主题 session（与 North Pole 相关的演示数据）。
- [3:40:14](https://youtu.be/Je3JeVtKfhY?t=13214) Travis 指出 Anudeep 的分享与 Tony 早前的 session 有共通之处：用 CoCo 构建应用，不只是跑在生产，还能通过应用分享洞察。
- [3:40:47](https://youtu.be/Je3JeVtKfhY?t=13247) Anudeep 认为模型如果不能用于实际用途就只是玩具，过去自己搭的简易 endpoint 界面难看，业务方从不买账。
- [3:41:02](https://youtu.be/Je3JeVtKfhY?t=13262) 现在可以让 CoCo 生成完整前端、修补后端，并在 Snowflake 内实现近实时的推理。
- [3:41:18](https://youtu.be/Je3JeVtKfhY?t=13278) 当模型看起来在生产环境中运行、不像玩具时，业务方才真正被说服，这对项目推进贡献很大。
- [3:41:37](https://youtu.be/Je3JeVtKfhY?t=13297) Travis 补充：即使不是完整生产环境，这种形式也能帮利益相关者做出把项目推向生产阶段的决策。
- [3:41:53](https://youtu.be/Je3JeVtKfhY?t=13313) Travis 总结：借助 AI，数据专业人士能快速构建、快速试错，fail fast 的理念现在更容易在投入大量精力前验证想法是否可行。

### 后续安排与 Discover AI 预告

- [3:43:01](https://youtu.be/Je3JeVtKfhY?t=13381) 画面展示 DISCOVER AI 幻灯片：Explore your potential with the AI Data Cloud，2 月 1-4 日，APAC Virtual，Live & Local，Level 100-300，含 Labs。
- [3:43:08](https://youtu.be/Je3JeVtKfhY?t=13388) Travis 预告：稍后有几分钟休息，然后是今天最后的 instructor-led session，之后是 hands-on lab，观众可跟随讲师或登录真实 Snowflake 账号自行实操。
- [3:43:40](https://youtu.be/Je3JeVtKfhY?t=13420) Travis 强调 Snowflake 每两周就会推出新能力，关注 Discover AI 可以及时了解平台最新功能。
- [3:43:55](https://youtu.be/Je3JeVtKfhY?t=13435) Discover AI 面向 builders 和 Snowflake 用户，同样有 Live & Local 场次，级别为 100 到 300，并包含更多 hands-on labs。


## 15. 客户案例视频：Farmer's 用 Snowflake 实现数据驱动供应链

### 概要

播放新西兰农业合作社 Farmer's 的客户案例视频。该公司通过 Snowflake 将 ERP、CRM 及第三方数据集中到一处，支持销售、供应链和客户体验的近实时数据需求，并正扩展到 intelligent agents、Cortex Search 与 native apps。

### Farmer's 背景与数据价值

- [3:44:53](https://youtu.be/Je3JeVtKfhY?t=13493) Farmer's 是新西兰的农业合作社（rural cooperative），为农民和种植者提供农业物资。
- [3:44:53](https://youtu.be/Je3JeVtKfhY?t=13493) 数据对供应链至关重要：需要知道产品在哪、何时到达、成本多少；Snowflake 为销售、供应链和客户体验提供数据支持。
- [3:45:27](https://youtu.be/Je3JeVtKfhY?t=13527) 将所有数据集中在一处并近实时可用，对业务是 game changer。

![Snowflake allows it to be able to provide data for for sales, supply chain,](images/Day3/f1127.jpg)

画面 [3:45:21](https://youtu.be/Je3JeVtKfhY?t=13521)：Snowflake allows it to be able to provide data for for sales, supply chain,

### 迁移与数据平台建设成果

- [3:45:27](https://youtu.be/Je3JeVtKfhY?t=13527) 使用 SnowConvert 和 AI 快速从遗留环境迁移，转型顺利、上手很容易。
- [3:45:52](https://youtu.be/Je3JeVtKfhY?t=13552) 公司定位为 insights-led organisation，从 ERP、CRM 及各类第三方系统采集数据汇入数据仓库。
- [3:45:52](https://youtu.be/Je3JeVtKfhY?t=13552) 早期需求之一是快速财务报表：报表节奏从 30 分钟缩短到 5 分钟。

### AI 应用与 Snowflake 能力拓展

- [3:46:23](https://youtu.be/Je3JeVtKfhY?t=13583) 现在已进展到构建 Snowflake intelligent agents、Cortex Search 和 native apps。
- [3:46:23](https://youtu.be/Je3JeVtKfhY?t=13583) Stockwise 是 Farmer's 令人兴奋的应用：让人们能查看库存调整水平及其原因，把供应链、需求规划师和分公司经理的时间释放出来做更重要的事。
- [3:46:23](https://youtu.be/Je3JeVtKfhY?t=13583) 客户认为 Snowflake 非常适合帮助其落地 AI 机会。
- [3:46:23](https://youtu.be/Je3JeVtKfhY?t=13583) Cortex Code 是他们正在关注的新工具，认为其机器学习能力是 phenomenal technology。
- [3:46:54](https://youtu.be/Je3JeVtKfhY?t=13614) 客户预期 Snowflake Intelligence 在未来一年将成为大部分 Power BI 用户的首选入口。

![One of those particularly exciting](images/Day3/f1131.jpg)

画面 [3:46:23](https://youtu.be/Je3JeVtKfhY?t=13583)：One of those particularly exciting

### 合作体验与 Westpac 案例开场

- [3:46:54](https://youtu.be/Je3JeVtKfhY?t=13614) Snowflake 稳定可靠、易于使用，且拥有庞大的 partner network，便于安全地摄取数据及与他人共享数据。
- [3:47:25](https://youtu.be/Je3JeVtKfhY?t=13645) 客户表示与 Snowflake 团队从 pre-sales 到落地全程合作体验极佳，是很好的合作伙伴。
- [3:47:51](https://youtu.be/Je3JeVtKfhY?t=13671) 视频随后切换到 Westpac 案例开场：Westpac 是澳大利亚最古老的公司，创立于 1817 年。
- [3:48:09](https://youtu.be/Je3JeVtKfhY?t=13689) Westpac 的愿景是成为澳大利亚人的终身第一合作伙伴，为消费者和企业提供发展所需的金融服务支持。

### Westpac：数据原地智能与 AI first

- [3:48:27](https://youtu.be/Je3JeVtKfhY?t=13707) Westpac 每天要做数亿个决策，每个决策都可借助数据与 AI 做得更智能；用 Snowflake 前需要构建新的数据解决方案或平台。
- [3:48:43](https://youtu.be/Je3JeVtKfhY?t=13723) 现在 Westpac 可以在数据原地对其运行最先进的模型与决策，构建企业级智能，Snowflake 保证了安全可控。
- [3:49:12](https://youtu.be/Je3JeVtKfhY?t=13752) Westpac 对 Snowflake 员工仅用自然语言即可访问数据与智能的能力印象深刻，希望将这种能力引入 Westpac。
- [3:49:29](https://youtu.be/Je3JeVtKfhY?t=13769) 演进速度令 Westpac 高管惊讶；现在采用 AI first mindset：用 AI 定义问题、用 AI 设计解决方案。
- [3:49:29](https://youtu.be/Je3JeVtKfhY?t=13769) Westpac 正在 Snowflake 上构建实时 customer decisioning capability，理解与客户的最佳对话时机与内容。
- [3:49:29](https://youtu.be/Je3JeVtKfhY?t=13769) 画面展示 Intent Agent：通过对话帮助塑造 campaign brief，向欺诈风险高的客户提供防诈骗教育。
- [3:50:00](https://youtu.be/Je3JeVtKfhY?t=13800) 画面展示 Snowflake CoWork 界面，含 New chat、Automations、Artifacts、Capabilities、Search 及 Extended thinking 功能。

![Intent Agent](images/Day3/f1143.jpg)

画面 [3:49:29](https://youtu.be/Je3JeVtKfhY?t=13769)：Intent Agent

![Good morning, Andrew What insights can I help with?](images/Day3/f1145.jpg)

画面 [3:50:00](https://youtu.be/Je3JeVtKfhY?t=13800)：Good morning, Andrew What insights can I help with?

![What are you trying to predict?](images/Day3/f1148.jpg)

画面 [3:50:31](https://youtu.be/Je3JeVtKfhY?t=13831)：What are you trying to predict?


## 16. 客户案例视频：Mandai Wildlife Group 用 Snowflake 支持保护使命

### 概要

Westpac 视频收尾后播放 Mandai Wildlife Group 案例视频。该集团管理新加坡自然与野生动物目的地 Mandai Wildlife Reserve，是包括 Singapore Zoo 在内的园区所在地，CIO 出镜介绍其作为保护组织的使命。

### Westpac：Snowflake 客户成效与 CoCo 演示

- [3:50:09](https://youtu.be/Je3JeVtKfhY?t=13809) Westpac 现在能在 10 到 12 周内完成过去一个 campaign 所需时间的工作，构建和部署体验速度比合作前快 5 倍；部分活动中客户行为相对对照组有近 300% 的 uplift。
- [3:50:09](https://youtu.be/Je3JeVtKfhY?t=13809) Westpac 称借助 Cortex CoCo 和 Snowflake CoWork，员工能更快更好地理解和管理数据；目标是成为世界上最智能的银行，视 Snowflake 为智能合作伙伴。
- [3:50:31](https://youtu.be/Je3JeVtKfhY?t=13831) 画面展示 CoWork 预测配置界面：预测哪些客户未来 30 天内有欺诈风险，示例场景含 Customer fraud risk、Mortgage retention、Customer churn、Cross-sell propensity、ATM cash demand 等。

![Good morning, Andrew What insights can I help with?](images/Day3/f1145.jpg)

画面 [3:50:00](https://youtu.be/Je3JeVtKfhY?t=13800)：Good morning, Andrew What insights can I help with?

![What are you trying to predict?](images/Day3/f1148.jpg)

画面 [3:50:31](https://youtu.be/Je3JeVtKfhY?t=13831)：What are you trying to predict?

### Mandai Wildlife Group：保护使命与挑战

- [3:51:10](https://youtu.be/Je3JeVtKfhY?t=13870) Mandai Wildlife Group 管理 Mandai Wildlife Reserve——新加坡的自然与野生动物目的地，包含 Singapore Zoo、Night Safari、River Wonders、Rainforest Wild Asia 和 Bird Paradise [?]。
- [3:51:48](https://youtu.be/Je3JeVtKfhY?t=13908) CIO Yeow Loye Siew 出镜：作为保护组织，使命是帮助创造人与野生动物共存的世界 [?]。
- [3:52:04](https://youtu.be/Je3JeVtKfhY?t=13924) 作为保护组织，Mandai 需在商业成功与保护使命之间取得平衡，希望用数据与 AI 放大两方面的价值。
- [3:52:19](https://youtu.be/Je3JeVtKfhY?t=13939) Infinite Lambda CEO Nas Radev 出镜：Mandai 面临与许多组织相同的挑战——数据分散在多个系统、数据需要可信、模型需以经济高效的方式提供，Snowflake 是实现这些目标的理想平台。

![无法识别](images/Day3/f1149.jpg)

画面 [3:51:02](https://youtu.be/Je3JeVtKfhY?t=13862)：无法识别

### Animal360：与动物数据对话的 AI agent

- [3:52:35](https://youtu.be/Je3JeVtKfhY?t=13955) 通过集成 Snowflake Cortex AI [?]，构建了名为 Animal360 的 AI agent，让兽医和动物护理专家能够与数据对话。
- [3:53:06](https://youtu.be/Je3JeVtKfhY?t=13986) 使用 Animal360 前员工需翻阅大量页面查看动物数据；现在约 30 秒即可获取，且可随时随地通过 iPhone 使用，便于与兽医、饲养员和策展团队快速讨论。
- [3:53:37](https://youtu.be/Je3JeVtKfhY?t=14017) 不同动物解剖结构和治疗方式差异很大，能访问洞察、与数据对话非常重要，这需要在 Snowflake 平台上构建可靠的语义层。

![With the integration of Snowflake Power and Cortex AI, we are able to build an](images/Day3/f1162.jpg)

画面 [3:52:45](https://youtu.be/Je3JeVtKfhY?t=13965)：With the integration of Snowflake Power and Cortex AI, we are able to build an AI agent called Animal 360 that basically allows our vets as as well as animal care

![That conversation with the data is very important.](images/Day3/f1168.jpg)

画面 [3:53:42](https://youtu.be/Je3JeVtKfhY?t=14022)：That conversation with the data is very important. And in order to do that, obviously we need a very reliable semantic layer built on Snowflake built on Snowflake's platform.

### 展望：数据与 AI 基础只是开始

- [3:53:48](https://youtu.be/Je3JeVtKfhY?t=14028) Mandai 已建立起未来十年可用的数据与 AI 基础，这只是开始。
- [3:54:08](https://youtu.be/Je3JeVtKfhY?t=14048) CIO 表态：数据就是力量，团队有责任投资能提升动物护理质量的工具，构建用户可信赖的基础，让技术默默完成工作，而站在活生生的动物面前依然是奇妙的时刻。
- [3:54:25](https://youtu.be/Je3JeVtKfhY?t=14065) 视频结束后画面回到议程：Agentic ML in Action: Train, Deploy and Monitor Models with Snowflake CoCo（Anudeep Ayinaparthi）。

![Agentic ML in Action: Train, Deploy and Monitor Models with Snowflake CoCo](images/Day3/f1173.jpg)

画面 [3:54:25](https://youtu.be/Je3JeVtKfhY?t=14065)：Agentic ML in Action: Train, Deploy and Monitor Models with Snowflake CoCo

![Can Your Warehouse Serve 1,000 Humans and Agents a Minute?](images/Day3/f1176.jpg)

画面 [3:54:55](https://youtu.be/Je3JeVtKfhY?t=14095)：Can Your Warehouse Serve 1,000 Humans and Agents a Minute?


## 17. Can Your Warehouse Serve 1,000 Humans and Agents a Minute?：C

### 概要

客户视频结束后，主持人 Travis 感谢观众参与 Dev Days 2026 Day 3，并欢迎 Canva 的 Staff Analytics Engineer、Snowflake Data Superhero Calvin Wang，分享在超大规模工作负载下让 agents 保持可用性的经验。

### 开场与核心问题

- [3:55:11](https://youtu.be/Je3JeVtKfhY?t=14111) 分享主题：超大规模工作负载、需要 agents 承载时的扩展方法。
- [3:56:30](https://youtu.be/Je3JeVtKfhY?t=14190) Calvin 称 Snowflake 帮助 Canva 解决了许多复杂问题，双方合作愉快。
- [3:57:16](https://youtu.be/Je3JeVtKfhY?t=14236) 标题页：「Can your X-Small warehouse handle 1,000 agent tool calls a minute?」。
- [3:57:58](https://youtu.be/Je3JeVtKfhY?t=14278) 核心问题：一个 X-Small warehouse 能否每分钟处理 1,000 次 agent tool calls，请观众在聊天中回答 yes/no。
- [3:58:43](https://youtu.be/Je3JeVtKfhY?t=14323) 结构：故事 + live lab（同一查询、两个 warehouse、负载递增，结尾提供代码链接）+ 四问 checklist；只讲 agent 背后的数据，不涉及如何构建 agent。
- [3:59:11](https://youtu.be/Je3JeVtKfhY?t=14351) 角色扮演：观众扮演初创公司数据团队，不是产品功能巡礼。

![Can your X-Small warehouse handle 1,000 agent tool calls a minute?](images/Day3/f1181.jpg)

画面 [3:57:36](https://youtu.be/Je3JeVtKfhY?t=14256)：Can your X-Small warehouse handle 1,000 agent tool calls a minute?

![What to expect](images/Day3/f1188.jpg)

画面 [3:58:43](https://youtu.be/Je3JeVtKfhY?t=14323)：What to expect

### LinkedOut 的故事与需求

- [3:59:32](https://youtu.be/Je3JeVtKfhY?t=14372) 虚构初创公司 LinkedOut，点赞、评论、分享数据实时落入 Snowflake。
- [4:00:00](https://youtu.be/Je3JeVtKfhY?t=14400) 对手角色是增长产品经理 Jordan，总有问数据团队的问题。
- [4:00:18](https://youtu.be/Je3JeVtKfhY?t=14418) Jordan 查某帖子最新 20 条事件，团队手写简单 SQL（单表、WHERE post_id、ORDER BY event_ts DESC、LIMIT 20），约 5 分钟回复。
- [4:00:47](https://youtu.be/Je3JeVtKfhY?t=14447) Jordan 的问题源源不断，同样模式每次 5 分钟，Jordan 非常满意。
- [4:01:11](https://youtu.be/Je3JeVtKfhY?t=14471) 团队为 Jordan 的 assistant 构建工具 get_post_activity：固定形状查询，最多 5 个帖子，每个返回最新 20 条事件。
- [4:01:25](https://youtu.be/Je3JeVtKfhY?t=14485) 工具运行在 Standard、X-Small warehouse 上，每天只有几次调用；Jordan 自助查询秒级出结果，团队专注深度工作。
- [4:01:54](https://youtu.be/Je3JeVtKfhY?t=14514) 转折：创始人要把 assistant 放进产品，两周内上线，服务 1,000 名用户且必须即时响应。
- [4:02:01](https://youtu.be/Je3JeVtKfhY?t=14521) 同一工具新调用方：上线首日起 1,000 名用户全天不断调用。
- [4:02:06](https://youtu.be/Je3JeVtKfhY?t=14526) 分工：产品团队构建 assistant，数据团队负责工具快速；Jordan 未商量就承诺两周上线。
- [4:02:35](https://youtu.be/Je3JeVtKfhY?t=14555) 数据团队把需求转成可度量的三个维度：容量、速度、持续。
- [4:02:51](https://youtu.be/Je3JeVtKfhY?t=14571) 容量：每人每分钟约一次调用，即每分钟 1,000 次，约 17 QPS。
- [4:03:06](https://youtu.be/Je3JeVtKfhY?t=14586) 速度：每次调用必须在 1 秒内完成。
- [4:03:18](https://youtu.be/Je3JeVtKfhY?t=14598) 持续：产品功能需 24/7 持续承受负载。
- [4:03:39](https://youtu.be/Je3JeVtKfhY?t=14619) 对比：仓库天生适合少量查询后休息、重型聚合与窗口函数、大范围分析，跑几分钟到几小时可接受；而这个工具需全天每分钟 1,000 次简单重复的窄切片查询，每次 1 秒内返回。
- [4:04:20](https://youtu.be/Je3JeVtKfhY?t=14660) 两个选项：选项一默认做法是拒绝，放到独立实时 serving 数据库；选项二是既然数据就在 Snowflake 里，尝试让它胜任，团队开始调研。

![Let's role-play](images/Day3/f1189.jpg)

画面 [3:59:11](https://youtu.be/Je3JeVtKfhY?t=14351)：Let's role-play

![Once upon a time, at LinkedOut](images/Day3/f1192.jpg)

画面 [3:59:33](https://youtu.be/Je3JeVtKfhY?t=14373)：Once upon a time, at LinkedOut

![Things were good](images/Day3/f1195.jpg)

画面 [4:00:17](https://youtu.be/Je3JeVtKfhY?t=14417)：Things were good

![And the asks kept coming](images/Day3/f1198.jpg)

画面 [4:00:49](https://youtu.be/Je3JeVtKfhY?t=14449)：And the asks kept coming

![So we built Jordan a tool](images/Day3/f1202.jpg)

画面 [4:01:14](https://youtu.be/Je3JeVtKfhY?t=14474)：So we built Jordan a tool

![Until one day..](images/Day3/f1209.jpg)

画面 [4:01:53](https://youtu.be/Je3JeVtKfhY?t=14513)：Until one day..

![What that actually asks for](images/Day3/f1212.jpg)

画面 [4:02:44](https://youtu.be/Je3JeVtKfhY?t=14564)：What that actually asks for

### 发现 Interactive Analytics

- [4:04:59](https://youtu.be/Je3JeVtKfhY?t=14699) 在官方文档发现 Interactive Analytics，每条描述都匹配：低延迟、高并发、为 sub-second 响应优化，明确提到 data-powered APIs。
- [4:05:33](https://youtu.be/Je3JeVtKfhY?t=14733) 两个组件：Interactive warehouse（必需，本次只用它）和 Interactive table（可选，专用表类型，本次未使用）；Interactive warehouse 可查询已有表（standard、dynamic、Iceberg），现有 SQL 即可。
- [4:06:12](https://youtu.be/Je3JeVtKfhY?t=14772) Interactive table 与 interactive warehouse 搭配获最大性能，但需 explicit clustering key；本次未使用。
- [4:06:37](https://youtu.be/Je3JeVtKfhY?t=14797) 回顾工具 get_post_activity(post_ids)：每次传入 5 个高选择性 post ID，窗口函数取每帖最新 20 条事件后 join 用户维度表，仅 100 行参与 enrich。
- [4:06:44](https://youtu.be/Je3JeVtKfhY?t=14804) 数据规模：POST_EVENTS 100 亿行，USER_DIM 2000 万行；输出 7 列，不含 user ID。
- [4:07:00](https://youtu.be/Je3JeVtKfhY?t=14820) 整个查询是 SQL 101 级别。

![Two very different jobs](images/Day3/f1219.jpg)

画面 [4:03:34](https://youtu.be/Je3JeVtKfhY?t=14614)：Two very different jobs

![So we have two options](images/Day3/f1229.jpg)

画面 [4:04:39](https://youtu.be/Je3JeVtKfhY?t=14679)：So we have two options

![Snowflake interactive analytics](images/Day3/f1235.jpg)

画面 [4:04:59](https://youtu.be/Je3JeVtKfhY?t=14699)：Snowflake interactive analytics

![Interactive analytics has two parts](images/Day3/f1240.jpg)

画面 [4:05:42](https://youtu.be/Je3JeVtKfhY?t=14742)：Interactive analytics has two parts

### Live Lab 准备与压测设置

- [4:07:19](https://youtu.be/Je3JeVtKfhY?t=14839) 实验三步：确认表和仓库就绪；在两种仓库各跑一次查询确认编译与正确；对两种仓库同时负载测试。
- [4:07:50](https://youtu.be/Je3JeVtKfhY?t=14870) 表结构：POST_EVENTS 按 (post_id, event_ts) 聚簇，USER_DIM 按 (user_id) 聚簇，在 SOCIAL_DEMO 数据库中。
- [4:07:57](https://youtu.be/Je3JeVtKfhY?t=14877) POST_EVENTS 100 亿行、压缩后约 250 GB，不是玩具数据；USER_DIM 2000 万行。
- [4:08:17](https://youtu.be/Je3JeVtKfhY?t=14897) 两张表都是 standard Snowflake 表。
- [4:08:20](https://youtu.be/Je3JeVtKfhY?t=14900) 对比：标准仓库 DEMO_STD_WH（X-Small）与 Interactive 仓库 DEMO_INT_WH（X-Small），同表、同查询、同尺寸，唯一变量是仓库类型。
- [4:08:39](https://youtu.be/Je3JeVtKfhY?t=14919) 负载测试使用 Locust 模拟 agent 工具调用。
- [4:08:59](https://youtu.be/Je3JeVtKfhY?t=14939) 负载比 Jordan 要求更激进：每分钟 2000 次调用（两倍于要求），约 34 QPS。
- [4:09:18](https://youtu.be/Je3JeVtKfhY?t=14958) 保证公平：同表、同聚簇键、同查询、同 X-Small、关闭 result cache、使用绑定变量。
- [4:09:50](https://youtu.be/Je3JeVtKfhY?t=14990) 画面 SQL：使用 DEMO_UTIL_WH 工具仓库，SHOW TABLES / SHOW WAREHOUSES 核对行数、聚簇键与仓库状态。
- [4:10:09](https://youtu.be/Je3JeVtKfhY?t=15009) 演示：ACCOUNTADMIN 角色、SOCIAL_DEMO.DEMO schema，ALTER SESSION SET USE_CACHED_RESULT = FALSE，提前 resume DEMO_INT_WH 预热。
- [4:10:43](https://youtu.be/Je3JeVtKfhY?t=15043) 核对：POST_EVENTS 100 亿行约 250GB；USER_DIM 2000 万行约 31GB。
- [4:11:09](https://youtu.be/Je3JeVtKfhY?t=15069) 脚本注释：交互式仓库测试前 10 分钟启动预热，SHOW WAREHOUSES LIKE 'DEMO_%' 核对状态。
- [4:11:13](https://youtu.be/Je3JeVtKfhY?t=15073) 两仓库均 X-Small；Interactive 仓库正在预热，标准仓库随后恢复。
- [4:11:53](https://youtu.be/Je3JeVtKfhY?t=15113) 标准仓库跑一次查询确认编译通过：生成 5 个随机 post_id 通过绑定变量传入。
- [4:12:12](https://youtu.be/Je3JeVtKfhY?t=15132) 标准仓库查询耗时不到一秒，符合预期。
- [4:12:25](https://youtu.be/Je3JeVtKfhY?t=15145) 切换到 DEMO_INT_WH 跑同一查询：UNIFORM 随机生成 5 个 post_id，QUALIFY ROW_NUMBER() 取每帖最近 20 条事件。
- [4:12:46](https://youtu.be/Je3JeVtKfhY?t=15166) 确认两种仓库都能处理该查询。
- [4:12:52](https://youtu.be/Je3JeVtKfhY?t=15172) 本地启动 Locust（locust -f locustfile.py），打开 web UI 施加负载。
- [4:13:09](https://youtu.be/Je3JeVtKfhY?t=15189) 压测环境：Snowflake Connector for Python 4.8.1、Python 3.12.8、macOS arm64，GLOBAL Snowflake 域。

![The query is the tool](images/Day3/f1247.jpg)

画面 [4:06:44](https://youtu.be/Je3JeVtKfhY?t=14804)：The query is the tool

![The live lab](images/Day3/f1249.jpg)

画面 [4:07:14](https://youtu.be/Je3JeVtKfhY?t=14834)：The live lab

![The setup: two tables, two warehouses](images/Day3/f1253.jpg)

画面 [4:07:50](https://youtu.be/Je3JeVtKfhY?t=14870)：The setup: two tables, two warehouses

### 压测结果对比

- [4:13:44](https://youtu.be/Je3JeVtKfhY?t=15224) 先在标准仓库上通过 Locust 逐步增加负载。
- [4:14:08](https://youtu.be/Je3JeVtKfhY?t=15248) 初期约 4-5 QPS，响应时间开始爬升，P50 略超 1 秒，P95 更高。
- [4:14:19](https://youtu.be/Je3JeVtKfhY?t=15259) 300 用户时 RPS 5.6、Failures 0%，P50 约 1000ms、P95 约 1400ms。
- [4:14:29](https://youtu.be/Je3JeVtKfhY?t=15269) 响应时间增长比负载增长更快；700 用户时 RPS 仅 7.4-8.2，Failures 仍 0%。
- [4:15:00](https://youtu.be/Je3JeVtKfhY?t=15300) 标准仓库难承更多并发，QPS 趋于平台期而响应时间持续增长，700 用户时响应时间已到 30,000-35,000ms 级别。
- [4:15:01](https://youtu.be/Je3JeVtKfhY?t=15301) 表现暗示查询在排队（queries queueing in and out）[?]，因为单跑时查询非常快。
- [4:15:18](https://youtu.be/Je3JeVtKfhY?t=15318) 结论：标准仓库无法应对预期负载；Query History 验证可见大量排队查询，刷新后队列清空多数变 Success。
- [4:16:05](https://youtu.be/Je3JeVtKfhY?t=15365) 标准仓库查询总时长约 27 秒，其中 26 秒在排队；编译仅约 92 毫秒、执行约 800 毫秒，若无排队或许能扛住。
- [4:16:41](https://youtu.be/Je3JeVtKfhY?t=15401) 对 Interactive 仓库发起相同负载测试。
- [4:16:57](https://youtu.be/Je3JeVtKfhY?t=15417) Interactive 仓库 300 用户时 RPS 11.5、Failures 0%。
- [4:17:06](https://youtu.be/Je3JeVtKfhY?t=15426) 响应时间明显更好：P50 稳定约 600ms；P95 起初爬升但回落接近 P50，方差很小。
- [4:17:22](https://youtu.be/Je3JeVtKfhY?t=15442) RPS 超 15 后继续加压到 500 用户。
- [4:18:02](https://youtu.be/Je3JeVtKfhY?t=15482) RPS 超过 34 达到目标并稳定保持，结束时 Failures 仍 0%。
- [4:18:23](https://youtu.be/Je3JeVtKfhY?t=15503) P50 约 250ms、P95 约 310ms，且已含笔记本到日本区域约 0.2 秒网络往返。
- [4:18:53](https://youtu.be/Je3JeVtKfhY?t=15533) Query History：DEMO_INT_WH 查询均 Success，耗时仅 64ms 到 132ms。
- [4:19:02](https://youtu.be/Je3JeVtKfhY?t=15542) 确认无任何排队，总时长基本小于 100ms（如编译 29ms、执行 59ms）。
- [4:19:27](https://youtu.be/Je3JeVtKfhY?t=15567) 同查询、同尺寸、同区域下，即使不排队，Interactive 仓库也比标准仓库快 10 倍以上。
- [4:19:56](https://youtu.be/Je3JeVtKfhY?t=15596) 回顾 Jordan 三项标准：Volume、Speed（1 秒以内）、Continuous（无 backlog）全部轻松达标。

### 原理与注意事项

- [4:20:21](https://youtu.be/Je3JeVtKfhY?t=15621) 为什么快：三个已知理念——1 Cache（最大原因）：attached tables 主动预热到仓库本地 SSD 和内存，无需访问远程存储。
- [4:20:32](https://youtu.be/Je3JeVtKfhY?t=15632) 2 Find：借助 clustering key 加额外元数据和索引信息，只读取需要的数据。
- [4:20:32](https://youtu.be/Je3JeVtKfhY?t=15632) 3 Compile：重用编译结果；Interactive 仓库编译时间更短，能重用编译缓存条目。
- [4:21:07](https://youtu.be/Je3JeVtKfhY?t=15667) Attach tables 让整个仓库在查询到来前把数据搬到本地 SSD 和内存，这是快的第一大因素。
- [4:21:25](https://youtu.be/Je3JeVtKfhY?t=15685) Interactive table 要求显式 clustering key，带来额外元数据和索引；Calvin 认为类似优化也已并入标准表，标准表如今也很快。
- [4:22:06](https://youtu.be/Je3JeVtKfhY?t=15726) 画面补充：5 秒查询限制、仅支持 SELECT，无 DML、无存储过程 CALL，自由 agent SQL 不适合；更长查询可回退到 fallback 仓库重跑。
- [4:22:06](https://youtu.be/Je3JeVtKfhY?t=15726) 画面补充：Interactive table 可选，lab 未用，且不支持 UPDATE、DELETE、MERGE。
- [4:22:11](https://youtu.be/Je3JeVtKfhY?t=15731) Interactive 仓库不是银弹，不能替代标准仓库，只适用于非常选择性的场景。
- [4:22:29](https://youtu.be/Je3JeVtKfhY?t=15749) Gotcha 1 - Built to stay on：每次启动至少计费 1 小时，auto-suspend 最小 1 小时（标准为 1 分钟），启动后需时间加载缓存。
- [4:23:19](https://youtu.be/Je3JeVtKfhY?t=15799) 最重要的 gotcha：5 秒硬超时，超时查询被取消。
- [4:23:36](https://youtu.be/Je3JeVtKfhY?t=15816) 可选挂标准仓库作 fallback，内置重试机制运行更长查询，但会失去高 QPS 和快速响应优势。
- [4:23:52](https://youtu.be/Je3JeVtKfhY?t=15832) Select only：不支持任何 DML（INSERT、UPDATE、DELETE）和存储过程调用，自由形式 agent SQL 不适合。
- [4:24:16](https://youtu.be/Je3JeVtKfhY?t=15856) Gotcha 3：需提前规划查询，提前 attach tables 并按过滤列做 clustering。
- [4:24:29](https://youtu.be/Je3JeVtKfhY?t=15869) 可 attach 表数量有上限；需按过滤列定义 clustering key，必须非常了解查询形态。
- [4:24:51](https://youtu.be/Je3JeVtKfhY?t=15891) Interactive Table 额外限制：clustering key 创建时固定不可改，不合适需重建表并丢数据。
- [4:25:09](https://youtu.be/Je3JeVtKfhY?t=15909) Interactive Table 不支持 UPDATE、DELETE、MERGE，SCD Type 1/2 维度建模不是好候选。
- [4:25:36](https://youtu.be/Je3JeVtKfhY?t=15936) 四问 checklist（Where it fits）：1）需要亚秒级响应吗？好：有人在等待；差：ELT、backfill、定时报表。

### 判断是否适合的四个问题

- [4:25:38](https://youtu.be/Je3JeVtKfhY?t=15938) 查询模式已知吗？好：固定的过滤和 join；差：ad hoc 探索，agent 自己写 SQL 属于 ad hoc。
- [4:25:38](https://youtu.be/Je3JeVtKfhY?t=15938) 每次读取窄且选择性高吗？好：单个 key 或最近时间窗口；差：大范围扫描、大 join、全量聚合。
- [4:25:38](https://youtu.be/Je3JeVtKfhY?t=15938) 流量是持续的吗？好：大量调用者全天候调用；差：偶发且有长时间空闲间隔。
- [4:25:45](https://youtu.be/Je3JeVtKfhY?t=15945) 四个问题全为是才可能是好场景；超过一个为否则要慎重考虑是否适合 Interactive warehouse。

### 上手路径与压测建议

- [4:26:07](https://youtu.be/Je3JeVtKfhY?t=15967) 创建 interactive warehouse，表和 SQL 保持不变即可查询现有表。
- [4:26:26](https://youtu.be/Je3JeVtKfhY?t=15986) attach 表让 warehouse 提前缓存；按查询过滤条件调整 clustering key，query profile 可显示时间花在哪里。
- [4:26:35](https://youtu.be/Je3JeVtKfhY?t=15995) 若需要更稳定的延迟或高吞吐流式数据，可选使用 interactive table（非 lab 内容，数据说话再添加）。
- [4:26:48](https://youtu.be/Je3JeVtKfhY?t=16008) 最重要：承诺上线日期前，务必用 Locust 对真实查询做压测。
- [4:27:24](https://youtu.be/Je3JeVtKfhY?t=16044) 演示代码已公开在 GitHub repo，可通过 tinyurl.com/sf-int-demo 下载体验。

### 案例收尾与团队协作体验

- [4:26:54](https://youtu.be/Je3JeVtKfhY?t=16014) Jordan 按时发布，仅用一个 X-Small warehouse、无需第二套系统，即可即时服务每分钟 1,000+ 次 tool calls。
- [4:28:42](https://youtu.be/Je3JeVtKfhY?t=16122) Calvin 分享与 Interactive 产品团队合作的体验：团队善于倾听，解决问题非常快，有时一两天就解决。
- [4:29:14](https://youtu.be/Je3JeVtKfhY?t=16154) 平台每两周就有新能力推出，建议客户每三个月回来看看，六个月前的平台和现在完全不同。
- [4:29:29](https://youtu.be/Je3JeVtKfhY?t=16169) 举例：Interactive 年初发布时只支持 Interactive Table 查询，需从标准表额外复制数据或用 dynamic tables。
- [4:29:54](https://youtu.be/Je3JeVtKfhY?t=16194) 提供反馈后几个月就支持查询标准表和 Iceberg 表，底层架构发生重大变化，Calvin 称非常惊人。
- [4:30:16](https://youtu.be/Je3JeVtKfhY?t=16216) Interactive warehouse 让现有客户能复用已良好建模和测试过的数据，无需在别的系统里复制一份数据。

![The setup: two tables, two warehouses](images/Day3/f1253.jpg)

画面 [4:07:50](https://youtu.be/Je3JeVtKfhY?t=14870)：The setup: two tables, two warehouses

### 推荐用例与未来方向

- [4:31:07](https://youtu.be/Je3JeVtKfhY?t=16267) 建议的用例：把 interactive 想象成底层是后端 API 而非仓库，可解锁许多以前不可能的用例。
- [4:31:29](https://youtu.be/Je3JeVtKfhY?t=16289) 典型场景是实时 dashboard：可观测性和安全场景需要每秒刷新，检查 P50/P95、网络运营中心（NOC）等。
- [4:32:05](https://youtu.be/Je3JeVtKfhY?t=16325) 未来重点方向是 agents：它们跑 SQL 的方式与人不同，同一时间会抛出更多查询，下钻方式也不一样。
- [4:32:32](https://youtu.be/Je3JeVtKfhY?t=16352) 大量 agent 同时查询数据的高负载场景下，Interactive 可能是很好的技术选型候选，呼应本场「1,000 humans and agents」的标题。

![Can your X-Small warehouse handle 1,000 agent tool calls a minute?](images/Day3/f1181.jpg)

画面 [3:57:36](https://youtu.be/Je3JeVtKfhY?t=14256)：Can your X-Small warehouse handle 1,000 agent tool calls a minute?

### 总结与寄语

- [4:33:15](https://youtu.be/Je3JeVtKfhY?t=16395) 关键收获：随着 AI 和 agentic 分析普及，做 SQL 的将不再主要是人而是 agents，interactive 分析会让 agent 更快拿到洞察。
- [4:33:48](https://youtu.be/Je3JeVtKfhY?t=16428) 结束寄语：Interactive analysis 设计上如魔法般好用，强烈鼓励大家亲自试用。


## 18. VHOL：用 Data Mirroring 从 Postgres 实时复制数据到 Snowflake

### 概要

Dev Days APJ 2026 最后一场 session 是虚拟 hands-on lab，由 Snowflake Postgres 高级架构师 Ashish Nauriyal 主讲，主题是 Postgres 数据复制与 Data Mirroring 实时分析。Travis 介绍后交棒，并说明现场有实时翻译和 Q&A 团队支持。

### 开场与 Snowflake Postgres 介绍

- [4:39:29](https://youtu.be/Je3JeVtKfhY?t=16769) Travis 宣布 Dev Days APJ2026 最后一场为虚拟 hands-on lab，并邀请 Ashish 上台。
- [4:39:49](https://youtu.be/Je3JeVtKfhY?t=16789) Ashish Nauriyal 是 Snowflake Postgres 高级架构师，隶属 Applied Field Engineering，常驻悉尼，负责整个亚太及日本区域。
- [4:40:24](https://youtu.be/Je3JeVtKfhY?t=16824) 本次 lab 主题为 Postgres、数据复制以及用 Data Mirroring 支持实时分析。
- [4:41:26](https://youtu.be/Je3JeVtKfhY?t=16886) 本场主题是展示用 Snowflake Postgres 的原生 Data Mirroring 功能统一事务数据与分析数据有多么容易。
- [4:41:41](https://youtu.be/Je3JeVtKfhY?t=16901) 议程四部分：Snowflake Postgres 简介、Data Mirroring 架构深入、从 Snowflake Postgres 到 Snowflake 的 Data Mirroring hands-on lab、事务与分析双向可见性的 lab。
- [4:42:11](https://youtu.be/Je3JeVtKfhY?t=16931) 演讲部分约 10-15 分钟，之后进入 hands-on lab。
- [4:42:30](https://youtu.be/Je3JeVtKfhY?t=16950) Postgres 被称为应用与 AI 的黄金标准；据 Stack Overflow Developer Survey 2025，Postgres 以 58.2% 位列开发者第一大数据库，远超 MySQL 的 39.6%，约 60% 是最受喜爱/使用率最高的数据库。
- [4:43:00](https://youtu.be/Je3JeVtKfhY?t=16980) Postgres 是 100% 开源数据库，已在生产环境使用 20 多年，久经考验。
- [4:43:15](https://youtu.be/Je3JeVtKfhY?t=16995) Postgres 是多模型事务型数据库引擎：支持 PG vector、PostGIS、JSON/JSONB、键值、时序等。
- [4:43:40](https://youtu.be/Je3JeVtKfhY?t=17020) Snowflake Postgres 提供与上游相同的 Postgres，但运行在 Snowflake 平台内。
- [4:43:55](https://youtu.be/Je3JeVtKfhY?t=17035) 三大优势（画面）：Connect data instantly（无 pipeline 连接 Postgres 与分析）、Simplify your footprint（统一平台）、Operate at enterprise scale（企业级性能、可靠性与安全）。
- [4:44:10](https://youtu.be/Je3JeVtKfhY?t=17050) Snowflake Postgres 与 Snowflake 之间无需 ETL 或 CDC 工具，数据移动原生完成。

![VHOL: Replicate Data from Postgres to Snowflake Analytics in Real Time with](images/Day3/f1379.jpg)

画面 [4:39:26](https://youtu.be/Je3JeVtKfhY?t=16766)：VHOL: Replicate Data from Postgres to Snowflake Analytics in Real Time with Data Mirroring

![UNIFY POSTGRES AND ANALYTICS WITH DATA MIRRORING](images/Day3/f1383.jpg)

画面 [4:41:17](https://youtu.be/Je3JeVtKfhY?t=16877)：UNIFY POSTGRES AND ANALYTICS WITH DATA MIRRORING

![Postgres is the Gold Standard for Apps and AI](images/Day3/f1387.jpg)

画面 [4:42:30](https://youtu.be/Je3JeVtKfhY?t=16950)：Postgres is the Gold Standard for Apps and AI

### Ericsson 客户案例

- [4:44:37](https://youtu.be/Je3JeVtKfhY?t=17077) Ericsson 是 Snowflake Postgres 的客户案例：其基础数据由 Snowflake Postgres 支撑，收集全网依赖的网络数据。
- [4:44:52](https://youtu.be/Je3JeVtKfhY?t=17092) Ericsson 的问题（画面）：继承的技术栈混乱，导致高额 license 成本和性能问题；license 数据同步需要 40 天，大量投入后仍需 5 天；客户支持平台滞后 48 小时；需要能承载重写入的事务型数据库且不增加新的同步系统。
- [4:45:23](https://youtu.be/Je3JeVtKfhY?t=17123) 解决方案：将约 6 TB 事务型负载迁移到 Snowflake Postgres，用 Data Mirroring 将 Postgres 数据同步到 Snowflake，供全公司数据共享，无需任何 pipeline。
- [4:45:38](https://youtu.be/Je3JeVtKfhY?t=17138) 结果（画面）：四个遗留数据库整合为一个平台，消除了同步 pipeline、相互竞争的 source of truth 和额外基础设施；相比 RDS 性能提升 40% 以上；客户支持数据新鲜度从 48 小时提升到 45 分钟；数据处理时间从 12 小时缩短到平均 7 分钟，减少 99%；license 用量数据在 Iceberg 上扩展到 PB 级。
- [4:45:38](https://youtu.be/Je3JeVtKfhY?t=17138) Ericsson 工程师（画面引言，Dean Soc）：整合后去掉了同步 pipeline、竞争的真相来源和额外基础设施。
- [4:46:01](https://youtu.be/Je3JeVtKfhY?t=17161) Ericsson 数据处理时间从 12 小时降至平均 7 分钟，关键工程问题响应时间缩短到 4 小时。

![Ericsson Powers Foundational Data with Snowflake Postgres](images/Day3/f1391.jpg)

画面 [4:44:40](https://youtu.be/Je3JeVtKfhY?t=17080)：Ericsson Powers Foundational Data with Snowflake Postgres

![ERICSSON STREAMLINES OPERATIONS WITH SNOWFLAKE POSTGRES](images/Day3/f1392.jpg)

画面 [4:44:53](https://youtu.be/Je3JeVtKfhY?t=17093)：ERICSSON STREAMLINES OPERATIONS WITH SNOWFLAKE POSTGRES

### 数据移动的痛点与连接方式

- [4:46:23](https://youtu.be/Je3JeVtKfhY?t=17183) 画面展示数据分布在两个世界：OLTP 事务库承载新订单、用户事件、欺诈信号、库存更新；OLAP AI 与分析平台承载面向客户的 agents、价格优化、欺诈检测和 dashboards。
- [4:46:47](https://youtu.be/Je3JeVtKfhY?t=17207) 核心问题是如何弥合事务与分析两端之间的延迟差距，现有做法依赖 ETL、批处理作业和第三方 CDC 工具。
- [4:47:11](https://youtu.be/Je3JeVtKfhY?t=17231) 画面总结复杂数据移动的隐性成本：可见部分是 ETL license 费用、pipeline 计算成本、外部 connector 维护；水面之下的真实代价包括数据不一致、pipeline 维护、治理风险、工程师时间和决策延迟。
- [4:47:40](https://youtu.be/Je3JeVtKfhY?t=17260) 复杂数据移动的隐性成本：每个新用例都需要新建 pipeline，增加治理风险和大量工程维护时间，最终导致决策周期延迟，损耗企业的时间和金钱。
- [4:48:24](https://youtu.be/Je3JeVtKfhY?t=17304) 无缝数据移动可支持的用例（画面）：AI Agents 即时看到最新事务；动态定价模型直接跑在新事务数据上；欺诈检测实时拦截可疑交易；dashboard 基于最新最完整的上下文构建。
- [4:48:40](https://youtu.be/Je3JeVtKfhY?t=17320) 核心诉求是能多快用 Data Mirroring 把 Postgres 的运营数据移到 Snowflake，让 agents 基于运营数据做决策，欺诈检测变为实时发生时即检测。
- [4:49:19](https://youtu.be/Je3JeVtKfhY?t=17359) Snowflake Postgres 已在 Snowflake 上可用，Snowflake 正把 Transactions 作为 AI Data Cloud 上的一等公民（first-class citizen）。
- [4:49:28](https://youtu.be/Je3JeVtKfhY?t=17368) 画面展示 AI Data Cloud 统一平台：Data Engineering、Analytics、Transactions、AI、Applications & Collaboration 并列。
- [4:49:49](https://youtu.be/Je3JeVtKfhY?t=17389) Snowflake 上的 Transactions 产品类别包括 Hybrid Tables，可在 Snowflake 内建事务表并与其它标准表 join。
- [4:50:05](https://youtu.be/Je3JeVtKfhY?t=17405) Snowflake Postgres 是全托管的 Postgres 兼容数据库，高可用、备份、安全、mirroring 与数据移动都以服务方式维护。
- [4:50:34](https://youtu.be/Je3JeVtKfhY?t=17434) 画面列出连接 Snowflake Postgres 与 Snowflake 的三种方式：File Movement、Shared Tables（均 AVAILABLE NOW）、Data Mirroring（双向）。
- [4:50:42](https://youtu.be/Je3JeVtKfhY?t=17442) File Movement：CSV/Iceberg/JSON 文件通过 stages 移动，stage 在 Snowflake 和 Snowflake Postgres 两侧都可见。
- [4:51:13](https://youtu.be/Je3JeVtKfhY?t=17473) Shared Tables：创建 Iceberg tables 给 OLTP 和 OLAP 提供共享视图，可托管在内部 stage 或自有 S3/Azure Blob Storage。
- [4:51:23](https://youtu.be/Je3JeVtKfhY?t=17483) Data Mirroring：一条命令在数秒内无缝复制 schema 和表，Snowflake→Postgres 方向目前 in preview。
- [4:51:26](https://youtu.be/Je3JeVtKfhY?t=17486) File Movement 与 Shared Tables 属于简单的数据移动，即建立从一侧到另一侧的数据流。
- [4:51:33](https://youtu.be/Je3JeVtKfhY?t=17493) Data Mirroring 与前两种方式不同，是完全 hands-off 的，无需控制流水线和数据移动。
- [4:51:49](https://youtu.be/Je3JeVtKfhY?t=17509) Snowflake Postgres→Snowflake 方向已于今年 10 月 GA；Snowflake→Snowflake Postgres 目前 private preview，感兴趣可联系在账户中启用。

![Today, Your Data Lives in Different Worlds](images/Day3/f1398.jpg)

画面 [4:46:23](https://youtu.be/Je3JeVtKfhY?t=17183)：Today, Your Data Lives in Different Worlds

![Brittle Data Movement Infrastructure is Getting in the Way](images/Day3/f1401.jpg)

画面 [4:46:52](https://youtu.be/Je3JeVtKfhY?t=17212)：Brittle Data Movement Infrastructure is Getting in the Way

![The Hidden Costs of Complex Data Movement](images/Day3/f1402.jpg)

画面 [4:47:11](https://youtu.be/Je3JeVtKfhY?t=17231)：The Hidden Costs of Complex Data Movement

### 创建 Snowflake Postgres 实例

- [4:52:32](https://youtu.be/Je3JeVtKfhY?t=17552) 演示步骤：创建 Postgres 实例（可用 UI、CLI，进阶用户可用 Terraform/Terraform Enterprise）。
- [4:52:47](https://youtu.be/Je3JeVtKfhY?t=17567) 之后加载三张 IoT 样例数据表模拟 IoT 场景，将三张表设置为从 Snowflake Postgres 到 Snowflake 的 mirroring，再查询和分析镜像数据。
- [4:53:10](https://youtu.be/Je3JeVtKfhY?t=17590) 演示还包括深入讲解 live tables 和 change states（本质是视图而非表），以及用 Cortex Code 执行 create/alter/change mirror 等任务。
- [4:53:41](https://youtu.be/Je3JeVtKfhY?t=17621) 架构画面：Data Mirroring 是构建在 pg_lake 之上的高层自动化（Public Preview），pg_lake 是核心数据移动引擎（已 GA），复制数据与变更到对象存储（s3），写入开放表元数据与文件，创建原生 mirror tables（Lake/Iceberg tables）。
- [4:53:47](https://youtu.be/Je3JeVtKfhY?t=17627) 演示 SQL 脚本要点：用 SELECT CURRENT_IP_ADDRESS() 获取客户端 IP 加入网络规则；mac 上用 brew install libpq@18 安装 psql；用 pg_isready 测试连通性。
- [4:53:49](https://youtu.be/Je3JeVtKfhY?t=17629) 在 SnowSight 中创建新 Snowflake Postgres 实例 VHOL_2。
- [4:53:58](https://youtu.be/Je3JeVtKfhY?t=17638) 实例分三档：burstable、standard、high memory；burstable 不支持 mirroring，仅适合极小用例，建议选 standard 或 high memory。
- [4:54:13](https://youtu.be/Je3JeVtKfhY?t=17653) 本次选默认 Standard（1 vCPU、4 GB 内存），存储 100 GB，UI 显示范围最小 10 GB、最大 65,000 GB。
- [4:54:24](https://youtu.be/Je3JeVtKfhY?t=17664) Postgres 18 已可在 Snowflake 平台使用，本次选 18，也可选 19。
- [4:54:36](https://youtu.be/Je3JeVtKfhY?t=17676) High Availability（生产推荐，保持热备实例）、Snowflake Authentication（用短时效 token 连接）、Instance Protection（防止误删）等企业级选项本次不展开。
- [4:54:54](https://youtu.be/Je3JeVtKfhY?t=17694) 创建实例时生成连接 URL（postgres://snowflake_admin:...ap-southeast-2.aws.postgres.snowflake.app:5432/postgres），需要复制保存，用户名为 snowflake_admin。
- [4:55:22](https://youtu.be/Je3JeVtKfhY?t=17722) 实例有两个账户：Snowflake Admin 和另一应用账户；因为要创建扩展需要高权限，本次使用 Snowflake Admin。
- [4:55:39](https://youtu.be/Je3JeVtKfhY?t=17739) 实例默认阻止所有入站连接，需要通过 Network Settings 创建网络规则，以 IPv4 CIDR 形式（单机用 /32）添加允许的 IP 地址，规则存储在 PG_DB_ACCOUNTADMIN/PG_SCHEMA_ACCOUNTADMIN。
- [4:55:55](https://youtu.be/Je3JeVtKfhY?t=17755) 现场运行 SELECT CURRENT_IP_ADDRESS() 获取本机 IP 并粘贴到允许列表；不建议用 0.0.0.0/0，因为会对所有人开放。
- [4:56:25](https://youtu.be/Je3JeVtKfhY?t=17785) 生产环境可通过 Private Link 或 VPC peering 连接，本次不展开。
- [4:56:37](https://youtu.be/Je3JeVtKfhY?t=17797) 网络设置完成：自动创建了 POSTGRES_INGRESS_POLICY_VHOL_2 和 POSTGRES_INGRESS_RULE_VHOL_2，这些网络安全对象可复用于其他实例。
- [4:56:43](https://youtu.be/Je3JeVtKfhY?t=17803) 实例 VHOL_2 处于 Creating 状态，创建约需一到两分钟，激活前无法连接或查看 Insights。
- [4:56:56](https://youtu.be/Je3JeVtKfhY?t=17816) 可用 pg_isready 配合 watch 命令（每 2 秒检查一次）测试实例就绪状态，本机 IP 为 101.2.247.193。
- [4:57:20](https://youtu.be/Je3JeVtKfhY?t=17840) 实例很快显示 accepting connections，pg_isready 仅供信息参考，非必需。
- [4:57:44](https://youtu.be/Je3JeVtKfhY?t=17864) Snowflake Postgres 是 100% Postgres，无需专用连接工具，可用 psql、pgAdmin、DBeaver 等任何熟悉的 Postgres 客户端连接。
- [4:58:09](https://youtu.be/Je3JeVtKfhY?t=17889) 实例 VHOL_2 已就绪：标准实例，1 vCPU、4GB 内存、100GB 存储。
- [4:58:55](https://youtu.be/Je3JeVtKfhY?t=17935) 演示用 psql 加保存的 connection string 成功连接到 Postgres 实例，连接使用 TLSv1.3 加密。
- [4:58:57](https://youtu.be/Je3JeVtKfhY?t=17937) 连接遇到问题可参考 Getting Started with Snowflake Postgres 指南，可用 UI 或 CLI 创建实例，本次用 UI。
- [4:59:24](https://youtu.be/Je3JeVtKfhY?t=17964) 已有运行中的实例也可以直接复用连接，不必新建。

![Bringing Postgres to the Snowflake Platform](images/Day3/f1388.jpg)

画面 [4:43:44](https://youtu.be/Je3JeVtKfhY?t=17024)：Bringing Postgres to the Snowflake Platform

### 准备数据与创建 Mirror

- [4:58:19](https://youtu.be/Je3JeVtKfhY?t=17899) Follow-along 指南主题为 Mirror Data from Snowflake Postgres to Snowflake：Postgres Mirror 底层用 change data capture (CDC) 同步表，无需 ETL 管道、外部工具或手动数据搬运。
- [4:58:19](https://youtu.be/Je3JeVtKfhY?t=17899) Quickstart 内容：创建带 IoT schema 的 Postgres 操作库、设置 Postgres Mirror、验证数据流入 Snowflake。
- [4:58:34](https://youtu.be/Je3JeVtKfhY?t=17914) 若实例是在 mirroring 功能发布前创建的，需在 Postgres — Manage 选项中先做 instance refresh。
- [4:59:28](https://youtu.be/Je3JeVtKfhY?t=17968) 指南下一步是切换到 Postgres 连接创建 IoT schema，含 devices、sensors、readings 三张表。
- [4:59:33](https://youtu.be/Je3JeVtKfhY?t=17973) 使用 mirroring 前需在 Snowflake 中授予复制权限：GRANT USAGE ON POSTGRES INSTANCE "my-instance" TO APPLICATION snowflake;，该授权允许 Snowflake 应用管理 mirror 并访问 Postgres 实例。
- [4:59:48](https://youtu.be/Je3JeVtKfhY?t=17988) 执行 GRANT USAGE ON POSTGRES INSTANCE "VHOL_2" TO APPLICATION snowflake 授予 mirroring 所需权限，实例名为 VHOL_2。
- [5:00:03](https://youtu.be/Je3JeVtKfhY?t=18003) 在 Postgres 连接中执行 CREATE TABLE 脚本，创建 devices、sensors、readings 三张 IoT 表，用 \dt 确认创建成功。
- [5:00:08](https://youtu.be/Je3JeVtKfhY?t=18008) 表结构：devices(device_id, device_name, location, created_at)；sensors(sensor_id, device_id 外键, sensor_type, unit)；readings(reading_id, sensor_id 外键, value, ts)。
- [5:00:35](https://youtu.be/Je3JeVtKfhY?t=18035) 用 generate_series 批量插入样本数据：5 个设备（IoT-Gateway-i，位置为 Warehouse-A 或 Loading-Dock）、10 个传感器（每设备 2 个，Temperature/Celsius 与 Humidity/Percent）、485 条分布在过去数小时的读数（数值 10-50 随机）。
- [5:00:56](https://youtu.be/Je3JeVtKfhY?t=18056) 用 SELECT count(*) 验证插入结果：devices 5 行、sensors 10 行、readings 485 行。
- [5:01:26](https://youtu.be/Je3JeVtKfhY?t=18086) 创建 mirror 前需在 Postgres 上启用扩展：CREATE EXTENSION snowflake_cdc CASCADE;（画面还显示需安装 pg_lake），分别提供 CDC 和对象存储能力。
- [5:01:26](https://youtu.be/Je3JeVtKfhY?t=18086) 画面提示 Mirror 管理需要 postgres_mirror_admin application role，默认未授予任何角色。
- [5:01:41](https://youtu.be/Je3JeVtKfhY?t=18101) CREATE EXTENSION snowflake_cdc CASCADE 中 CASCADE 会自动创建所有依赖扩展，如 pg_lake、PgLikeTable、B3Gist、PgLikeCopy、PgLikeIceberg 等 [?]。
- [5:02:09](https://youtu.be/Je3JeVtKfhY?t=18129) 画面提示：目标数据库在 Snowflake 中必须不存在，mirror 会自动创建它。
- [5:02:11](https://youtu.be/Je3JeVtKfhY?t=18131) 在 Snowflake 侧需将 postgres_mirror_admin application role 授予当前角色，如 GRANT APPLICATION ROLE snowflake.postgres_mirror_admin TO ROLE ACCOUNTADMIN，使用其他角色时替换即可。
- [5:02:47](https://youtu.be/Je3JeVtKfhY?t=18167) 授权等都是一次性任务，之后只需创建 mirror。
- [5:02:59](https://youtu.be/Je3JeVtKfhY?t=18179) 创建 mirror 有两种方式：SQL 调用 snowflake.postgres.create_mirror，或通过 UI。
- [5:03:16](https://youtu.be/Je3JeVtKfhY?t=18196) SQL 示例：CALL snowflake.postgres.create_mirror(mirror_name=>'iot_mirror', postgres_instance=>'mirror-test-sql', postgres_database=>'postgres', target_database=>'POSTGRESMIRRORTOSNOWFLAKE', postgres_tables=>['public.devices','public.sensors','public.readings'], refresh_interval=>'1 minute')。

![postgres=> -- 2.](images/Day3/f1505.jpg)

画面 [5:01:13](https://youtu.be/Je3JeVtKfhY?t=18073)：postgres=> -- 2. Insert 5 Devices

![Create the Mirror via SQL](images/Day3/f1519.jpg)

画面 [5:02:09](https://youtu.be/Je3JeVtKfhY?t=18129)：Create the Mirror via SQL

### 通过 UI 创建并验证 Mirror

- [5:03:22](https://youtu.be/Je3JeVtKfhY?t=18202) 画面显示 VHOL_2 实例详情：STANDARD_M 配置、1 core、4 GB 内存、100 GB 存储、Postgres 18，未开启 High availability，未配置 Private Link peers。
- [5:03:26](https://youtu.be/Je3JeVtKfhY?t=18206) 演示选择用 UI 创建：进入实例 VHOL_2 的 Data Mirroring 页面（或 Manage 下 Mirror Data），点击 New mirror。
- [5:03:55](https://youtu.be/Je3JeVtKfhY?t=18235) UI 中将 mirror 命名为 mirror-test-sql，命名要求为小写字母、数字和下划线且以字母开头。
- [5:04:10](https://youtu.be/Je3JeVtKfhY?t=18250) 由于第一步已授予 application role 权限，选择 Postgres 源数据库后 Snowflake 会自动渲染可用的 schema 和表，无需任何第三方 CDC 工具。
- [5:04:35](https://youtu.be/Je3JeVtKfhY?t=18275) 画面显示 public schema 下有 devices、readings、sensors 三张表，全选；选中 schema 后未来新增的表也会被同步。
- [5:04:50](https://youtu.be/Je3JeVtKfhY?t=18290) Snowflake Destination Database 填 POSTGRESMIRRORTOSNOWFLAKE，Snowflake 会自动新建该数据库，且名称不能与已有数据库重名。
- [5:05:05](https://youtu.be/Je3JeVtKfhY?t=18305) Refresh frequency 最小间隔为 10 秒，可按分钟或小时设置；演示选择 5 分钟（语音提到输入 30 [?]，画面显示 5 Minute(s)）。
- [5:05:19](https://youtu.be/Je3JeVtKfhY?t=18319) 演示最终选择 30 秒刷新频率（指南建议 1 分钟，语音先说 30 秒）[?]
- [5:05:55](https://youtu.be/Je3JeVtKfhY?t=18355) 创建时报错：mirror 名称必须以小写字母开头且只含小写字母、数字和下划线，改为 vhol_mirror 后成功创建。
- [5:06:14](https://youtu.be/Je3JeVtKfhY?t=18374) mirror 创建成功，进入 VHOL_2 实例的 Data Mirroring 标签页。
- [5:06:28](https://youtu.be/Je3JeVtKfhY?t=18388) 详情显示：目标数据库 POSTGRESMIRRORTOSNOWFLAKE，刷新频率 30 秒，catalog integration 为 VHOL_MIRROR_CATALOG_INTEGRATION，同步历史在首次同步完成后才显示。
- [5:06:36](https://youtu.be/Je3JeVtKfhY?t=18396) 刷新页面后看到 devices 表正在 snapshot，再刷新后 readings、sensors 也出现，三张表全部进入 snapshot 状态。

![Mirroring Data from Postgres to Snowflake](images/Day3/f1708.jpg)

画面 [5:24:42](https://youtu.be/Je3JeVtKfhY?t=19482)：Mirroring Data from Postgres to Snowflake

### DML 与 Schema 变更同步演示

- [5:06:43](https://youtu.be/Je3JeVtKfhY?t=18403) Snowflake 中的表名与 Postgres 源表完全一致。
- [5:07:05](https://youtu.be/Je3JeVtKfhY?t=18425) 在 Snowflake 中验证镜像数据：devices 5 行、sensors 10 行、readings 485 行，与 Postgres 源表行数完全一致；整个过程无需任何工具、流水线或 ETL，全部在 Snowflake 平台内完成。
- [5:07:41](https://youtu.be/Je3JeVtKfhY?t=18461) 回到 Postgres 执行 INSERT 语句，向 readings 表插入约 500 条不同逻辑的新数据（按传感器类型生成温湿度值，时间分散在过去 24 小时）；Postgres 侧 readings 从 485 增至 985。
- [5:08:25](https://youtu.be/Je3JeVtKfhY?t=18505) Snowflake 侧显示 985 行，数据几秒钟内即完成同步，体现数据新鲜度可配置（30 秒到小时级或夜间批处理均可）。
- [5:08:43](https://youtu.be/Je3JeVtKfhY?t=18523) 接下来演示关键场景：源表 DDL/schema 变更能否自动同步；先 \d devices 展示当前表结构：device_id、device_name、location、created_at，尚无 status 列。
- [5:08:52](https://youtu.be/Je3JeVtKfhY?t=18532) 画面提示：被 snowflake_cdc 追踪的表不允许 ADD COLUMN 带 DEFAULT 子句，需先加列再回填现有行。
- [5:09:00](https://youtu.be/Je3JeVtKfhY?t=18540) 演示在 Postgres 中执行 ALTER TABLE devices ADD COLUMN status TEXT; 再 UPDATE devices SET status = 'active'; ALTER 后再 describe 表，确认 status 列已存在。
- [5:09:56](https://youtu.be/Je3JeVtKfhY?t=18596) 画面说明 Postgres Mirror 支持 schema evolution：源端 DDL 变更自动传播到 Snowflake 目标，无需重建或重新配置 mirror。
- [5:10:00](https://youtu.be/Je3JeVtKfhY?t=18600) 回到 Snowflake 侧对 POSTGRESMIRRORTOSNOWFLAKE.PUBLIC.DEVICES 执行 DESCRIBE TABLE 验证，等待 schema 变更同步（画面提示约需等一分钟）。
- [5:10:18](https://youtu.be/Je3JeVtKfhY?t=18618) refresh frequency 为 30 秒，status 列随后自动出现在 Snowflake 侧，且数据值 active 也同步过来；除了加列，重命名列等 schema 变更同样可以正常同步。
- [5:10:34](https://youtu.be/Je3JeVtKfhY?t=18634) 30 秒内 DML 和 DDL 均可从 Snowflake Postgres 复制到 Snowflake，关键点是 schema 变更不会破坏现有 pipeline。
- [5:11:04](https://youtu.be/Je3JeVtKfhY?t=18664) 画面说明：Postgres Mirror 除 insert 和 update 外也复制 delete；表必须有主键才能支持 UPDATE/DELETE 复制。
- [5:11:06](https://youtu.be/Je3JeVtKfhY?t=18666) 演示数据删除：先 SELECT COUNT(*) FROM readings 共 985 行，然后执行 DELETE FROM readings WHERE ts &lt; NOW() - INTERVAL '12 hours'。
- [5:11:34](https://youtu.be/Je3JeVtKfhY?t=18694) 删除了 275 行（画面显示实际 DELETE 274 行，以画面为准），Postgres 侧 readings 剩余 711 行。
- [5:12:14](https://youtu.be/Je3JeVtKfhY?t=18734) 稍等约 30 秒后 Snowflake 侧验证删除已同步，readings 表更新为 711 行；这就是实时 CDC，几秒内 DML 和 DDL 均可镜像到 Snowflake。

![postgres=> -- 2.](images/Day3/f1505.jpg)

画面 [5:01:13](https://youtu.be/Je3JeVtKfhY?t=18073)：postgres=> -- 2. Insert 5 Devices

### 架构原理：pg_lake 与 CDC 流程

- [5:12:56](https://youtu.be/Je3JeVtKfhY?t=18776) 架构图说明：左侧 Snowflake Postgres，右侧 Snowflake，中间是 Snowflake 开发的扩展 pg_lake，可在 Postgres 侧查询 Iceberg 表、Parquet 表和 CSV 表。
- [5:13:00](https://youtu.be/Je3JeVtKfhY?t=18780) 画面说明分层：Data Mirroring 是构建在 pg_lake 之上的高层自动化（Public Preview），负责追踪 Postgres schema/表、检测 schema 变更和新表、持续保持镜像最新；pg_lake 是核心数据移动引擎（Generally Available），负责把数据/变更复制到对象存储（S3）、写入开放表元数据和文件，在 Snowflake 侧创建并维护 Lake/Iceberg 镜像表。
- [5:13:23](https://youtu.be/Je3JeVtKfhY?t=18803) 数据可以 Iceberg 或 Parquet 格式存放在 S3，既能从 Snowflake Postgres 侧查询，也能同时从 Snowflake 侧读取。
- [5:13:42](https://youtu.be/Je3JeVtKfhY?t=18822) 讲者回顾 Data Mirroring 全景：基于 pg_lake 追踪 Postgres schema 与表变更，先在内部存储中暂存再应用到 Snowflake 侧。
- [5:13:53](https://youtu.be/Je3JeVtKfhY?t=18833) Postgres 侧读取 write-ahead log（WAL），由 CDC 捕获所有变更；变更被暂存在 S3 或 blob 对象存储的 change log 中，条目中的 S 表示 snapshot，即配置镜像时的第一步。
- [5:14:28](https://youtu.be/Je3JeVtKfhY?t=18868) 快照之后进入 CDC 阶段，所有变更通过 change log 表从 Snowflake Postgres 复制到 Snowflake；change log 条目类型包括 snapshot、delete、insert 或 insert only，update 被记为 delete + insert。
- [5:14:57](https://youtu.be/Je3JeVtKfhY?t=18897) change log 与 meta log 共同维护 DML 和 DDL 两类变更的复制；Snowflake 侧通过 serverless Apply Task 执行 merge，把变更合并进镜像表。
- [5:15:29](https://youtu.be/Je3JeVtKfhY?t=18929) 复制流程：Snowflake Postgres 中运行 logical decoding 与 CDC worker，把变更写入 changelog 和 metalog，再经 pg_lake 以 Iceberg 格式写入内部 stage。
- [5:15:49](https://youtu.be/Je3JeVtKfhY?t=18949) 变更通过 Apply Procedure 按设定的 refresh frequency 定时应用到 Snowflake 目标表。

![How it works: The Foundation Powering Connected Data](images/Day3/f1625.jpg)

画面 [5:13:00](https://youtu.be/Je3JeVtKfhY?t=18780)：How it works: The Foundation Powering Connected Data

![Architecture: Postgres to Snowflake Mirroring](images/Day3/f1636.jpg)

画面 [5:14:12](https://youtu.be/Je3JeVtKfhY?t=18852)：Architecture: Postgres to Snowflake Mirroring

### $live 低延迟读取与 $changes 变更流

- [5:12:48](https://youtu.be/Je3JeVtKfhY?t=18768) 画面说明：每个镜像表有两个伴生对象：$live 是合并目标表与尚未 apply 变更的视图，无论 refresh_interval 如何都可实现亚分钟读延迟；$changes 是滚动 7 天的变更源，把每次 insert/update/delete 作为可查询行提供。
- [5:16:18](https://youtu.be/Je3JeVtKfhY?t=18978) $live 是一个视图，把目标表与尚未合并的变更结合，无论 refresh_interval 设多少都能获得亚分钟级读取延迟。
- [5:16:26](https://youtu.be/Je3JeVtKfhY?t=18986) 回到演示：向 devices 表 INSERT 后从 $live 查询，约 30 秒内即可看到最新已提交状态，无需等待下一次 apply；指南有笔误，列名应为 location 而非 site location。
- [5:17:28](https://youtu.be/Je3JeVtKfhY?t=19048) 若 refresh frequency 设得较长（如一两分钟），可先在 $live 视图看到变更，几秒或几分钟后才在目标表出现；$live 视图不保证事务一致性，需要事务一致性时应直接查目标表；如果 refresh frequency 大于 30 秒，可先查 $live 视图查看最新数据。
- [5:17:57](https://youtu.be/Je3JeVtKfhY?t=19077) 演示画面：Postgres 中 readings 为 985 行，DELETE 274 条后剩余 711 条；立即在 Snowflake 查询 DEVICES$live 视图（表名加 $live 即可），约 30 秒内可见新行。
- [5:18:28](https://youtu.be/Je3JeVtKfhY?t=19108) Snowflake 侧查询结果：devices 5 行、sensors 10 行、readings 711 行，与 Postgres 删除后的数量一致；新插入的 Emergency-Bay 设备约 30 秒后出现在 DEVICES$live 视图，随后直接查询 devices 目标表也能看到同一行，因为镜像几乎无延迟。
- [5:19:24](https://youtu.be/Je3JeVtKfhY?t=19164) 演示切换到 Explorer，查看 Postgres Mirror to Snowflake 目标库 PUBLIC schema 中创建的对象：三个 $live 视图和三个 $changes 表；$changes 表本质是 Iceberg table，每个源表对应一个视图和一个表。
- [5:19:52](https://youtu.be/Je3JeVtKfhY?t=19192) DEVICES$CHANGES 表详情：Iceberg table，12 列、11 行、4.0KB，含 _COMMIT_LSN、_COMMIT_TIME 等事务元数据列；SENSORS$CHANGES 表：11 列、10 行、2.1KB，含 _DATA_VERSION 等元数据列。
- [5:20:03](https://youtu.be/Je3JeVtKfhY?t=19203) 这些 Iceberg 表存储在 S3 或 Blob 存储上（取决于云平台），并带有 Cortex 生成的表描述。

![Use $live for Low-Latency Reads](images/Day3/f1646.jpg)

画面 [5:17:25](https://youtu.be/Je3JeVtKfhY?t=19045)：Use $live for Low-Latency Reads

### $changes 审计查询与清理总结

- [5:20:34](https://youtu.be/Je3JeVtKfhY?t=19234) 演示用 $changes 表做审计与变更历史查询：查询 READINGS$changes，选取 _commit_time、_change_type、_is_update、READING_ID、SENSOR_ID、VALUE，按 _commit_lsn DESC, _lsn DESC 排序，LIMIT 20。
- [5:21:06](https://youtu.be/Je3JeVtKfhY?t=19266) 查询结果显示每行的提交时间与变更类型；之前删除的行表现为 _change_type 为 D，_is_update 均为 false；删除的行 READING_ID 在 966-977 之间，SENSOR_ID 和 VALUE 均为 null，因为只删除了 reading ID。
- [5:21:52](https://youtu.be/Je3JeVtKfhY?t=19312) 画面说明：_is_update 在更新的 insert 半部分为 true；_data_version 在 TRUNCATE 或主键变更时递增，是重置下游书签的信号。
- [5:21:58](https://youtu.be/Je3JeVtKfhY?t=19318) 可基于 $changes 表自建监控框架，跟踪数据在 CDC 层面发生了什么。
- [5:22:13](https://youtu.be/Je3JeVtKfhY?t=19333) 演示按 _change_type 分组统计 READINGS$changes：S 为初始 snapshot（485 行）、I 为 insert（500 行）、D 为 delete（227 行，口播约 274）；S 代表 snapshot，I 代表 insert，D 代表 delete，更新在 Postgres 中表现为 D/I 对。
- [5:22:44](https://youtu.be/Je3JeVtKfhY?t=19364) 清理：可通过 CALL SNOWFLAKE.POSTGRES.DROP_MIRROR('iot_mirror', TRUE) 或在 Snowflake Postgres 实例三点菜单中删除 mirror；删除 mirroring group（如 vhol_mirror）时需输入 mirror 名称确认，可选择同时 drop 目标 Snowflake 数据库 POSTGRESMIRRORTOSNOWFLAKE。
- [5:23:17](https://youtu.be/Je3JeVtKfhY?t=19397) 删除 mirror 期间回顾本次 VHOL 学到的内容：创建 Snowflake Postgres 实例并连接、配置 Postgres Mirror 所需 grants；启用 pg_lake 与 snowflake_cdc 扩展（创建 snowflake_cdc 会自动包含 pg_lake）；mirror 可以用 UI 或 SQL 创建，结果相同。
- [5:23:53](https://youtu.be/Je3JeVtKfhY?t=19433) 演示了 schema 变更（新增列并写入数据）以及删除操作如何复制到 Snowflake 端；$live 视图可在变更应用之前获取变更；$changes 提供 7 天行级变更审计轨迹，整体是企业级、Snowflake 原生的数据镜像，无需任何第三方工具。
- [5:24:42](https://youtu.be/Je3JeVtKfhY?t=19482) 画面架构图：Postgres 用户表经 Logical Decoding 和 CDC Worker 写入 changelog + metalog，经 pg_lake 以 Iceberg 形式进入内部 stage（auto-refresh），再由定时 Apply Procedure 应用到目标表、$changes+metalog 和 $live。
- [5:24:45](https://youtu.be/Je3JeVtKfhY?t=19485) 资源：开发者指南 Quickstart（snowflake-postgres-mirror-to-snowflake）和工程团队写的 CDC 工作原理博客（postgres-to-snowflake-replication-mirroring）。

![Mirroring Data from Postgres to Snowflake](images/Day3/f1708.jpg)

画面 [5:24:42](https://youtu.be/Je3JeVtKfhY?t=19482)：Mirroring Data from Postgres to Snowflake

### Q&A 与收尾

- [5:25:06](https://youtu.be/Je3JeVtKfhY?t=19506) 进入 Q&A，观众可在聊天中提问和反馈。
- [5:25:58](https://youtu.be/Je3JeVtKfhY?t=19558) Ashish 确认 Data Mirroring 客户需求旺盛：大量客户从 RDS Postgres 和 Azure Postgres 迁移过来；受欢迎原因是 Snowflake Postgres 的独特能力：无需搭建 pipeline 即可轻松镜像数据，消除了数据不一致等传统问题。
- [5:26:43](https://youtu.be/Je3JeVtKfhY?t=19603) 反向镜像（从 Snowflake 镜像回 Snowflake Postgres）目前处于 private preview；场景：数据经 medallion architecture 整理后放回展示层，与运营数据放在一起。
- [5:27:14](https://youtu.be/Je3JeVtKfhY?t=19634) Travis 呼应上一场关于 AI agents 兴起的话题：AI agents 以不同方式使用系统，需要真正的 OLTP 系统支持；Ashish 补充：AI agents 喜欢新鲜（实时）的数据，能做更多事情。
- [5:28:26](https://youtu.be/Je3JeVtKfhY?t=19706) Travis 建议：来不及做 lab 的观众可利用录像逐步暂停跟着做，观看演示也能获得接近实操的体验。
- [5:29:08](https://youtu.be/Je3JeVtKfhY?t=19748) Dev Days 2026 APAC（12 月 7-9 日）Day 3 接近尾声，Travis 总结收尾；三天议程：周一 Modernise Your Data Estate、周二 Get Your Data AI Ready、周三 Build and Use AI Agents，共 20 场 session，覆盖 100/150/200 不同难度级别。

![VHOL: Replicate Data from Postgres to Snowflake Analytics in Real Time with](images/Day3/f1717.jpg)

画面 [5:28:01](https://youtu.be/Je3JeVtKfhY?t=19681)：VHOL: Replicate Data from Postgres to Snowflake Analytics in Real Time with Data Mirroring

## 决策与待办

### 决策

- （暂无）

### 待办

- 注册并预定 Discover AI 虚拟席位（2 月 1-4 日）
- 利用录像逐步暂停重做 Data Mirroring VHOL

### 开放问题

- [1:27:28] Kanad 承诺稍后在聊天中补充 Iceberg 在流程中的具体使用细节 [?]

## 术语

- **DEV DAYS**：Snowflake面向开发者的虚拟活动
- **TruLens**：画面代码中出现的AI可观测性工具，用于记录Cortex AI DashBot的反馈指标 [?]
- **Snowflake Ascent**：4 小时新手入门的讲师指导实操培训
- **Snowflake Discover**：画面中列出的免费 Snowflake 资源 [?]
- **Q&A tab**：Zoom 中的提问标签页，团队实时解答
- **Virtual Hands-On Lab**：线上动手实验环节，观众可实际上手操作
- **MCP**：Day 3 议程中提到的 Snowflake 管理的集成技术（具体含义未展开）[?]
- **Data Superheroes**：来自客户侧参与分享的 Snowflake 专家/推广者 [?]
- **MCP Connectors**：Snowflake Managed MCP 之外将在本 session 结尾介绍的一类连接器 [?]
- **Safe Harbor and Disclaimers**：Snowflake 的标准免责声明，声明 roadmap 和前瞻性内容可能变动、不构成承诺
- **AI Gateway**：Snowflake 中帮助管理 AI 成本的功能
- **AI guardrails**：帮助在 AI 内部实施治理的功能
- **Cortex Sense**：由 Snowflake 完全托管的 Context 运行时，自动构建并持续刷新业务知识索引，为 CoCo、CoWork 和 Cortex Agent 提供 Context
- **Model Context Protocol (MCP)**：让 AI agents 安全地与业务应用和外部数据系统交互的开源标准
- **MCP Client**：应用内通过 MCP Protocol 与 MCP Server 通信的组件
- **MCP Server**：暴露工具与数据、供 agents 调用的服务端
- **MCP Host**：承载 MCP Client 的应用，如 Cursor、Claude 等
- **Centralized MCP**：单个 MCP server 暴露所有工具的架构模式，一个 endpoint、一个认证边界
- **Distributed MCP**：每个工具或逻辑域有独立 MCP server 的架构模式，控制更细粒度
- **tools/list**：MCP 协议中客户端一次调用即可发现 server 上所有工具的接口
- **OAuth security integration**：Snowflake 中用于认证的安全集成，集中式模式下可覆盖所有工具
- **Independent Lifecycle**：分布式 MCP 中各团队可独立更新、轮换、扩展自己的工具集，不影响其他团队的生命周期管理方式
- **Scoped Auth**：分布式模式中每个 MCP server 有独立 OAuth integration，泄露的 token 只能触及单个部门的工具
- **Flat tool organization**：所有工具平铺在 MCP server 同一层下的组织方式
- **Hierarchical tool organization**：MCP server 只暴露一个 Cortex Agent 工具，其余工具隐藏在 agent 之后做智能路由的组织方式
- **MCP Connector**：让 Snowflake 内的 agent（如 Cortex Agent）连接外部运营工具（Gmail、Jira、Salesforce 等）的连接器，具备受管 OAuth、RBAC 与完整审计
- **Custom MCP**：现成 connector 不满足需求时，自行配置连接任意外部工具的 MCP
- **DCR (Dynamic Client Registration)**：一种 OAuth 认证模式，客户端动态向授权服务器注册，部分外部客户端要求此方式
- **Tool poisoning**：恶意工具通过嵌入提示注入劫持 LLM 行为的攻击方式
- **PAT (Personal Access Token)**：个人访问令牌，替代 OAuth 的一种认证方式，应配最小权限角色
- **Natoma**：Snowflake 宣布有意收购的企业级 MCP 平台，用于集中式 MCP Gateway 治理
- **MCP Gateway**：确保 Agent 只访问受信任 MCP 服务器的网关
- **JWT token**：Snowflake 返回给客户端的访问令牌，用于调用 MCP 工具
- **SYSTEM$SHOW_OAUTH_CLIENT_SECRETS**：用于查询已注册 OAuth 客户端 ID 与 secret 的系统函数
- **External OAuth**：用现有 IdP（Entra ID、Okta 等）签发 token 访问 Snowflake 的认证方式，适合多用户 agent 部署
- **Snowflake OAuth**：Snowflake 原生 OAuth server，无需外部 IdP，重定向到 Snowflake 授权
- **Token Access**：基于 PAT 等token 的认证，适合 service user、自动化和 CI/CD
- **CONFIDENTIAL client**：OAuth 客户端类型，可安全保存 secret，适合 server-to-server 流程
- **Custom Connector**：claude.ai 中添加外部 MCP server 的方式，填入 MCP URL 并用 OAuth 2.0 认证即可
- **Organization Connectors**：claude.ai 中管理自定义 MCP connector 的入口
- **Bearer token**：HTTP 认证中放在 Authorization 头里的任意访问令牌格式，MCP server 接受任何有效 token
- **mcp-remote**：Cursor 用于 MCP 连接的远程桥接组件，依赖 DCR，在 Snowflake OAuth 下不可用 [?]
- **Semantic Views**：Snowflake 中已存在的语义视图，用于描述数据语义关系
- **CoCo**：Snowflake 内的 AI 助手，可按自然语言创建 agent [?]
- **Agent Studio**：Snowflake 中创建和管理 agent 的界面
- **Investigator Agent**：讲者环境中已有的一类调查/分析型 agent
- **Plan mode**：CoCo 先与用户确认方案再执行构建的工作模式
- **INVESTIGATOR_ORCHESTRATOR_AGENT**：本次演示构建的 Investigator Hub agent，本身不带工具，仅通过 MCP 负责路由到各 Investigator agents
- **INVESTIGATORS_MCP_SERVER**：Hub agent 挂载的 Snowflake-managed MCP server，用于把请求路由到各个 investigator 的工具
- **Holdout**：营销实验中未收到活动消息的对照组，用于对比计算 lift
- **Lift**：活动组相对对照组的转化率增量（如 -0.8 pts）
- **MCP & tools**：Cortex Tools 中 AI 菜单下的页面，包含 MCP Servers、Activity、MCP Connections 等子页面
- **Servers 页面**：列出所有可用外部 MCP server（多数默认 Disabled）的管理页面，可 Edit 或 Enable
- **MCP Connections**：管理已启用 MCP server 连接的页面
- **Canva AI Connector**：Canva 侧的 OAuth 授权应用，请求访问用户 Canva 账户以供 MCP 连接使用
- **AOI**：语音识别词，疑似指 agentic AI [?]
- **ontology**：Snowflake 提供的语义层能力，为 agent 提供正确的业务定义
- **SQL Server Job**：SQL Server 中定时执行的遗留批处理任务，本节现代化改造的起点 [?]
- **Snowflake App Runtime**：支持从提示词到生产部署的应用运行时，应用贴近数据运行并自动继承账号治理
- **SnowConvert AI**：Snowflake 的工具，可将遗留 T-SQL 代码自动转换为 Snowflake 上的代码
- **Dynamic Table**：Snowflake 中声明式的增量刷新表，替代夜间重建流程
- **AI_CLASSIFY**：Snowflake 内置 AI SQL 函数，自动为文本分类
- **AI_EXTRACT**：Snowflake 内置 AI SQL 函数，用自然语言描述从文档中抽取字段
- **usp_LoadDailyShipmentSummary**：演示用的遗留 SQL Server T-SQL 存储过程，做每日货运汇总的 TRUNCATE+重载
- **CURRENT_TIMESTAMP()**：Snowflake 的标准时间戳函数，替代 T-SQL 的 GETDATE()
- **IFF()**：Snowflake 中更紧凑的条件表达式，等价于 CASE WHEN
- **SnowConvert AI Assessment Report**：每次转换运行生成的报告，用 issue code 标注需人工决定的问题
- **AI Verification**：SnowConvert AI 的 preview 功能，生成合成数据和单元测试验证转换后代码
- **BTEQ / FastLoad / MultiLoad / TPT**：Teradata 的脚本与批量加载工具，SnowConvert AI 可转换为 Python
- **dbt**：数据转换工具，SSIS 包和 Informatica PowerCenter 可转换为其项目格式
- **TARGET_LAG**：Dynamic Table 声明的新鲜度目标，Snowflake 按此自动调度增量刷新
- **Apache Iceberg**：开放表格式，Snowflake-managed Iceberg 表可被外部引擎读取并保留 Snowflake 治理
- **AI_COMPLETE**：Cortex AI 函数，用于生成文本（如为每个城市写简报）
- **masking policy**：Snowflake 数据掩码策略，对包括 agent 查询在内的所有查询自动生效
- **tag-based masking policy**：基于 tag 的掩码策略，一个策略保护所有带同一 tag（如 PII）的列
- **Data Metric Functions**：按计划在表上度量 freshness、duplicate count、null count 等数据质量的函数
- **LOGISTICS_SV**：定义业务名称、join 和指标（如 late rate）的 semantic view
- **SHIP_AGENT**：负责写 SQL、回答问题并发起延迟告警的 Cortex Agent
- **SHIP_MCP**：把 SHIP_AGENT 暴露给 IDE 和助手的 MCP server
- **CORTEX_AGENT_RUN**：SHIP_MCP 中 ship_agent 工具底层调用的函数，用于运行 shipment agent
- **SIMULATE_NEW_EVENTS**：每分钟模拟新 shipment 事件的 Snowflake task
- **APAC_DEMO**：演示用的数据库名
- **MOD**：演示数据库中的 schema 名
- **DT_DEST_SUMMARY**：流水线中的汇总 Dynamic Table，TARGET_LAG 1 分钟、增量刷新
- **DT_SHIPMENT_ENRICHED**：下游的富化 Dynamic Table，请求时才刷新获取数据
- **AI_CLAIMS_KEYWORD_RULES**：存储 claims 的表，同时保存关键词规则分类（rule_category）与 AI 分类（ai_category）用于对比
- **AI_INVOICES**：存放发票 PDF 的 stage，供 AI_EXTRACT 读取
- **MASK_CONSIGNEE**：APAC_DEMO_GOV schema 下对收货人名称的 masking policy，按角色决定显示完整或脱敏值
- **LOGISTICS_ANALYST**：演示中只看到脱敏数据的分析师角色
- **RAISE_DELAY_ALERT**：作为 SHIP_AGENT action tool 的存储过程，用于触发延迟交货警报
- **CoWork**：Snowflake 中与 agent 对话提问的界面 [?]
- **DELAY_ALERTS**：存储 agent 触发的延迟警报的表
- **APAC Control Tower**：基于 Snowflake App Runtime 构建的演示应用，展示 APAC 货运延迟、警报和 AI briefing
- **CoCo bots**：CoCo 新发布的 bot 功能 [?]
- **Snowflake Quickstarts**：Snowflake 官方免费的引导式动手教程
- **Discover AI**：Snowflake APJ 区域 2 月 1-4 日的线上活动，主题为 Explore your potential with the AI Data Cloud，含 Level 100-300 内容和 Labs
- **Certificate of Attendance**：颁发给 Dev Days 参会者的出席证书
- **Tony Schofield**：Snowflake Senior Solution Engineer，本场「Build and Deploy Apps at Lightning Speed」讲者
- **data applications**：位于数据科学/分析与 BI 工具之间的一类数据密集型应用，常用于快速解决 ad hoc 问题
- **Streamlit in Snowflake**：在 Snowflake 内直接构建和托管 Streamlit Python 数据应用的方式
- **Native App Framework**：用于构建并向第三方分发可货币化数据产品的框架
- **Vibe-Coding**：用自然语言 prompt 让 AI agent 直接生成应用代码的开发方式，速度快但易绕过企业治理
- **Distributed Apps**：可货币化、面向第三方分发上 marketplace 的应用类别
- **North Pole Mission Control**：用 Next.js 构建的圣诞运营决策应用，供 COO 做 Go/No Go 决策
- **NORTH_POLE_CURATED**：演示中受治理的数据层，所有查询按角色应用 masking policies
- **MC_SEASON_STATUS**：单行季节状态视图，提供距平安夜天数、projected fill %、stock cover % 等KPI及 GO / AT RISK 判定
- **MC_CATEGORY_READINESS**：按玩具类别的准备度数据产品，类别 BEHIND 会导致整体判定非 GO
- **MC_MATERIAL_RISK**：物料风险数据产品，用于 Mission Control 的 materials 面板
- **NORTH_POLE_MISSION_CONTROL_V2**：本次演示部署的 Next.js 应用名，因已有旧版而标记为 V2
- **SEASON_SUMMARY**：NORTH_POLE.CURATED 下的年度汇总表，含 EVENT、DEMAND、DELIVERED、FULFILLMENT_PCT 等字段
- **Toy lines, worst first**：应用中按预计履约率从最差到最好排序展示各玩具产线状态的图表
- **WISHLISTS_MONTHLY**：NORTH_POLE.CURATED 中按品类和月份统计愿望清单请求数的表
- **WHAT_IF_OVERTIME**：NORTH_POLE_CURATED schema 中的加班情景模拟函数，按额外产能百分比估算可恢复玩具数和剩余缺口
- **Christmas Eve Decree**：应用中给 COO 的圣诞夜 go/no-go 决策看板
- **compute_resource: SERVERLESS**：app.yaml 中声明应用以 Serverless 计算资源运行的配置项
- **Wish-list Ledger**：展示各玩具月度愿望清单需求（今年 vs 去年）的账本面板
- **Toy readiness**：按履约率从最差到最好排列的 25 个玩具品类就绪状态面板
- **Supply risk**：材料状态非 OK 的供应风险面板
- **Sleigh utilisation**：雪橇利用率，本例为 12 只驯鹿车队的 79.2%
- **Magic coverage**：魔法储备相对雪橇需求的覆盖倍数，本例 2.46x
- **hot reloading**：代码保存后应用即时刷新，无需重启，便于开发者与 agent 协作调试
- **RBAC**：基于角色的访问控制，部署的应用对象可绑定角色权限
- **Cortex SDK**：用于在实时数据上构建 agentic apps 的 SDK，无需复制数据
- **Next.js**：本次演示中由 agent 构建的 Web 应用框架
- **App Gallery**：Snowflake 内发现和访问账号中所有内部应用的新发现画廊
- **Streamlit on Containers**：以容器原生方式运行 Streamlit，获得更好性能和 Python 生态访问
- **Enriched Data Products**：将 tables、views、notebooks、Cortex agents、custom tools 等数据与代码打包在一起的版本化数据产品，用单个 YAML 文件定义权限
- **Native Apps**：基于 Snowflake Native App Framework 的跨云全球应用，可通过 Marketplace 分发与变现
- **Agentic Native Apps**：内嵌 agent 的 Snowflake Native App，可自然语言交互并可被 CoWork、其他 agent 经 MCP/inter-agent 协议调用
- **DESCRIBE AGENT**：查看 Cortex Agent 定义（含示例问题）的命令
- **agent:run REST API**：以流式方式调用 Cortex Agent 的 REST API
- **react-markdown + remark-gfm**：React 应用中用于将 agent 的 markdown 输出渲染为富文本的库组合
- **balanced 模型**：CoCo 可选的中档模型，倾向先展示计划再执行
- **ask-north-pole.tsx**：CoCo agent 创建的聊天抽屉组件文件
- **Ask the North Pole**：应用内基于 Cortex Agent 的聊天面板
- **Workforce view**：展示精灵工时、士气与工资的人力视图
- **SNF**：北极场景中的货币单位 [?]
- **Aurora Projector**：另一条处于 at risk 状态、缺口 522.3K toys 的玩具产品线
- **Snowflake Plush Bear**：落后最多的玩具产品线，预计仅完成 62.0%、缺口 3.4M toys
- **HP_ELF_ANALYST**：演示用的精灵分析师角色，只能看到人数、工时、可可和士气，看不到工资
- **IRAP Protected**：澳大利亚信息安全评估认证级别
- **App Runtime**：Snowflake 中运行 Native Apps 的运行时环境
- **Snowsight**：Snowflake 的 Web 界面/控制台
- **agent harness**：包装模型的执行框架，提供工具与上下文使编码 agent 更容易一次做对
- **AI-first Dashboards**：Snowflake 新一代 Dashboards 能力，当时处于私有预览阶段 [?]
- **Virtual Hands-on Lab**：亚太区定期举办的线上实操实验室，讲师逐步指导使用 Snowflake
- **Data and AI Fast Track**：1 小时基础直播系列，聚焦数据与 AI 素养主题
- **Northstar Workshops**：Snowflake 在亚太区举办的线下/虚拟实操工作坊，参加可获得徽章，主题涵盖数据摄取、Dynamic Tables、CoCo 与 Agents
- **Data Superhero**：Snowflake 的客户倡导者计划，成员是积极学习并推广 Snowflake 的数据专业人士
- **Workware Group**：Felix Chow 所在的公司
- **The Agentic Enterprise**：Felix 本次分享的主题名，指企业级 Agentic AI 应用，讲 Snowflake AI 如何重新定义工作
- **Westfarmers**：Workware Group 所属的澳大利亚集团 [?]
- **Systems of Action**：与仅提供洞察的系统相对，指能基于数据自主行动的系统
- **System of Action**：用户描述目标结果、治理前置、由 Agent 跨工具推理并返回受治理交付物的工作方式
- **Why AI Efforts Stall**：演讲第二节主题，探讨企业 AI 从试点走向大规模生产时的失败原因
- **ACV**：Annual Contract Value，年度合同金额，演示中用作问答指标
- **Data Pipe**：反模式：外部 Agent 仅把 Snowflake 当作无上下文的 SQL 取数管道
- **Cortex AI Journey**：将 AI 与数据放在同一平台运行的 Snowflake 理念
- **agent identity**：Agent 拥有自己的身份，使 RBAC、审计等治理策略同样作用于 Agent
- **Horizon**：Cortex Sense 的显式 Context 来源框架，含生态连接器、结构化知识、非结构化知识和业务逻辑四层
- **Semantic View Autopilot**：基于真实查询历史自动生成 Semantic View 的功能
- **Agent Skills**：Snowflake 预制的业务 Agent 能力库，继承语义与治理，配置即用
- **Snowflake CoWork / CoCo**：Cortex AI 顶层的应用体验，分别面向业务用户与构建者 [?]
- **Enterprise Context Stack**：Cortex Sense 管理的四层 Context 栈：Ecosystem、Structured、Unstructured、Operational(Business Logic)
- **Agentic Control Plane**：Snowflake 架构中间的统一控制层，CoWork 和 CoCo 共享，连接模型、企业数据与上下文和应用，提供单一治理与观测点
- **Snowflake CoWork**：Snowflake 的对话式界面，支持 New chat、Automations、Artifacts、Extended thinking 等功能
- **Deep Research**：CoWork 的多源、多步、完全引用的研究能力，回答复杂战略性 why 问题
- **Analytical Search**：对大规模非结构化语料的定量查询，补足 RAG 做不到的分析
- **Automations**：CoWork 的自动化功能，用自然语言定时交付完整 AI 分析到收件箱
- **Artifacts**：CoWork 中基于真实数据自动刷新的实时图表和表格，可在权限控制下共享
- **GPA Metrics**：Goal Plan Action 评估指标，衡量 Agent 是否理解目标、规划合理并正确行动
- **Custom LLM Judges**：用自定义 LLM 评判 Agent 表现中业务关心的维度
- **Snowflake CoCo**：面向数据的 AI 编码 Agent，把数据工程、ML 和 Agent 构建变成对话，受治理且可在 Snowsight、桌面端或 CLI 使用
- **Agent Harness**：包裹在模型外层的上下文与工具层，包括 Live Schema Injection、Agent Context Layer、Agent Skills 和 Agent Runtime
- **ADE-Bench**：面向数据工程的 Agent 基准测试
- **Cortex Code**：演示中用于提供 AI 辅助的功能
- **Cortex AI Functions**：可直接在 SQL 中调用、默认受治理的 AI 函数集，处理文本、文档、图像、音频和视频
- **Snowflake ML**：覆盖从特征工程到模型部署服务全生命周期的 Snowflake 机器学习平台
- **Custom AI Function**：Cortex AI Functions 中新增的自定义 AI 函数
- **Container Runtime**：支持 PyTorch、XGBoost、LightGBM、Ray 等框架的容器运行时，可用 CPU 或 GPU
- **ML Agent with CoCo**：用 CoCo 自动化完整 ML 流水线（数据准备到部署）的能力
- **Cortex Inference**：一个 API 访问 Snowflake 安全边界内所有主流模型的推理服务
- **Horizon AI Guardrails**：防范 prompt injection 的内置安全层，集成于 Horizon Catalog
- **Agent Identity**：为每个 Agent 提供唯一 Agent Principal，实现操作完全可追溯
- **AI Posture**：Trust Center 中的 AI 安全态势监控
- **DashBot**：Felix 演示的 Slack 聊天机器人，通过 slash command 调用 Cortex Agent API
- **Trulens Observability Recorder**：演示中用于记录 Agent 调用可观测性的组件 [?]
- **Lexi**：基于 Cortex AI API 构建的内部数据 agent，可通过 Slack 等渠道对话
- **DT-8399**：Lexi 创建的 Jira ticket 编号，请求添加 Weighted Pipeline 指标
- **Weighted Pipeline**：SUM(amount * probability) / 100 计算的指标，可按 opportunity stage 分组
- **dry run**：不实际部署、只验证变更的试运行机制
- **feature/DT-8399-weighted-pipeline**：CoCo 为该 ticket 创建的功能分支
- **PROD_AI_RO**：对 Semantic View 拥有 SELECT 权限的只读角色 [?]
- **PROD_AI_RW**：对 Semantic View 拥有 SELECT 权限的读写角色 [?]
- **DnA Sprint 22**：Data & Analytics 团队的 Jira sprint
- **WWG_DNA_CHATBOT_LEXI**：演示用的普通业务用户角色，无 HR 员工数据读取权限
- **EMPLOYEE_DIM**：HR Datamart 中存储员工信息的维度表
- **CoCoBots**：新宣布的处于 private preview 阶段的 CoCo 相关功能 [?]
- **Anudeep Ayinaparthi**：Snowflake 澳大利亚 Solution Engineer，Agentic ML in Action 场次演讲者
- **uplift modeling**：增益建模，预测干预（如折扣）对个体行为（如留存）的增量影响的方法
- **T-learners / X-learners / S-learners**：uplift modeling 的几种常用建模方法
- **Agentic Leverage**：Agentic ML 带来的杠杆效应，让数据科学家从数据准备转向策略指导
- **Agentic ML**：用 AI agent 承担数据准备与环境管理等繁琐工作，让数据科学家专注判断与策略的机器学习工作方式
- **Multi-Agent Orchestration**：把专门子 agent 委派出去并行完成子任务的编排能力
- **Task DAG**：Snowflake 中编排多步 ML 工作流的任务依赖图
- **ML skills**：教 CoCo 如何在 Snowflake 上做 ML 的专门指令集，捕获 ML 工作流设计最佳实践
- **/machine-learning**：手动加载 machine-learning skill 的斜杠命令
- **EDA（Exploratory Data Analysis）**：探索性数据分析，包括数据卫生检查（nulls、outliers、skew）与对数据分布、相关性的理解
- **AutoML sub-skill**：CoCo 中将 EDA、特征工程、训练、评估等 ML skill 打包的超级 skill，一次对话从数据到模型
- **ML_LTV_TRANSACTIONS**：演示用的客户交易表，含 44,107 行交易与 LTV 数据
- **Trial**：AutoML 中的一轮模型实验，组合不同特征工程与模型设置进行迭代
- **RMSE**：均方根误差，回归模型的主要评估指标
- **AutoML Leaderboard**：CoCo 实验后生成的各模型跨 trial 指标对比排行榜
- **Experiment Tracking**：snowflake.snowpark 提供的实验日志记录功能
- **Feature Store**：Snowflake 特征存储，提供 point-in-time 正确、版本化的特征视图
- **train/serve skew**：训练与推理数据特征不一致的问题
- **COCO_DB_LTV_FEATURE_STORE**：CoCo 为 LTV 模型创建的 Feature Store，含 5 个 feature views、共 39 个特征
- **Snowflake Model Registry**：在 Snowflake 内安全管理模型及其元数据的注册中心，支持版本化、血缘与推理调用
- **LTV_TRAINING**：持久化在 Snowflake 中的版本化训练数据集，用于可复现与血缘追踪
- **SNOWPARK_CONTAINER_SERVICES**：模型部署的目标平台之一，用于容器化实时 serving
- **SPCS**：Snowpark Container Services，用于部署容器化模型服务
- **LTV_PREDICTION_SERVICE**：演示中部署到 SPCS 的在线推理服务名
- **SYSTEM_COMPUTE_POOL_CPU**：演示中选择的 CPU-only compute pool [?]
- **REST endpoint**：部署后用于低延迟实时预测的在线推理 API 端点
- **Farmer's**：新西兰农业合作社，Snowflake 客户，本段案例视频主角
- **SnowConvert**：Snowflake 提供的迁移工具，帮助从遗留数据平台快速迁移
- **Stockwise**：Farmer's 的库存分析应用，用于解释库存水平及原因并辅助调整
- **Westpac**：澳大利亚最古老的银行，创立于 1817 年
- **Intent Agent**：Westpac 场景中的 Agent，通过对话帮助塑造营销 brief，并向高风险客户进行防诈骗教育
- **customer decisioning capability**：实时决定与客户进行何种最佳对话的决策能力
- **Mandai Wildlife Group**：管理新加坡 Mandai Wildlife Reserve（含 Singapore Zoo）的保护组织
- **Mandai Wildlife Reserve**：新加坡的自然与野生动物目的地
- **Animal360**：Infinite Lambda 为 Mandai 构建的 AI agent，让兽医和动物护理专家与动物数据对话
- **Infinite Lambda**：一家数据与 AI 公司，帮助 Mandai 等组织用 AI 最大化潜力
- **semantic layer**：构建在 Snowflake 平台上的可靠语义层，支撑与数据的自然语言对话
- **Calvin Wang**：Canva 的 Staff Analytics Engineer，Snowflake Data Superhero，本场分享嘉宾
- **LinkedOut**：演讲中虚构的职业社交初创公司，作为数据团队角色扮演的场景
- **get_post_activity**：为 Jordan 的 assistant 构建的工具，固定查询，最多查 5 个帖子、各返回最新 20 条事件
- **Interactive Analytics**：Snowflake 提供低延迟、高并发查询执行的能力，通过 interactive warehouse 实现
- **Interactive warehouse**：为 sub-second 响应和高吞吐优化的查询引擎仓库，适合实时 dashboard 和 data-powered API
- **Interactive table**：与 interactive warehouse 搭配的新表类型，为最大性能设计，适合一致的查询延迟，需 explicit clustering key
- **get_post_activity(post_ids)**：为 Jordan 构建的固定查询工具，传入 5 个 post ID 取各最新 20 条事件并 join 用户维度表
- **POST_EVENTS**：帖子事件表，约 100 亿行
- **USER_DIM**：用户维度表，约 2000 万行
- **Locust**：开源负载测试工具，本次用来模拟 agent 工具调用的并发查询
- **DEMO_STD_WH**：标准类型 X-Small 仓库，作为对照组 A
- **DEMO_INT_WH**：Interactive 类型 X-Small 仓库，作为实验组 B
- **SOCIAL_DEMO**：存放 POST_EVENTS 与 USER_DIM 的演示数据库
- **QPS**：Queries Per Second，每秒查询数
- **USE_CACHED_RESULT**：Snowflake 会话参数，设为 FALSE 可关闭查询结果缓存
- **DEMO_UTIL_WH**：演示用的工具（utility）仓库
- **locustfile.py**：本地压测的 Locust 脚本文件
- **P50/P95**：响应时间的中位数和 95 分位值，用于衡量延迟分布
- **clustering key**：用于精确定位数据的聚簇键，配合元数据与索引信息减少读取量
- **Attached tables**：创建 Interactive 仓库时挂接的表，会被主动预热到仓库本地 SSD 和内存
- **The gotchas**：Interactive 仓库的使用限制汇总页：至少计费1小时、仅SELECT、5秒限制等
- **fallback warehouse**：可挂到 Interactive 仓库上的标准仓库，用于内置重试运行超过 5 秒限制的长查询
- **Where it fits**：四个问题用来判断 Interactive warehouse 是否适用的评估框架
- **SCD Type 1/2**：缓慢变化维度类型 1/2，需要 UPDATE/MERGE 的维度建模技术
- **Real-time dashboard**：每秒级刷新的实时看板，适用于可观测性、安全和 NOC 场景
- **Data Mirroring**：将 Postgres 等数据源数据实时镜像到 Snowflake 以支持实时分析的功能
- **VHOL**：Virtual Hands-on Lab，虚拟动手实验
- **Snowflake Postgres**：Snowflake 推出的相对较新的 Postgres 产品，支持原生 Data Mirroring 到 Snowflake 分析侧
- **PG vector**：Postgres 扩展，用于存储向量嵌入
- **PostGIS**：Postgres 扩展，用于 GIS 地理空间数据
- **Ericsson**：电信设备商，Snowflake Postgres 客户案例
- **Latency Gap**：事务型数据库与 AI/分析平台之间需要靠数据移动基础设施弥合的延迟差距
- **First-class citizen**：指 Snowflake 将 Transactions 提升为平台上与 Analytics、AI 等并列的核心能力类别
- **Hybrid Tables**：Snowflake 上的事务型表，可与标准表 join
- **Shared Tables**：通过 Iceberg tables 让 OLTP 与 OLAP 共享同一视图的机制
- **File Movement**：借助 internal/external stage 在 Postgres 与 Snowflake 间移动文件
- **Terraform Enterprise (TFE)**：可用于创建 Snowflake Postgres 实例的基础设施即代码工具
- **pg_lake**：Snowflake 开发的 Postgres 扩展/核心数据移动引擎，支持查询 Iceberg/Parquet/CSV 表并复制数据到对象存储
- **live tables**：镜像产生的实时表，本质是视图
- **change states**：记录数据变更状态的视图，用于追踪镜像变化
- **burstable/standard/high memory**：Snowflake Postgres 三档实例类型，burstable 不支持 mirroring
- **snowflake_admin**：Snowflake Postgres 实例的高权限管理员账户，用于创建扩展等操作
- **Private Link / VPC peering**：生产环境连接 Snowflake Postgres 实例的私有网络方式
- **pg_isready**：PostgreSQL 客户端自带的工具，用于检测数据库服务器是否接受连接
- **watch**：macOS/Linux 命令，定期重复执行指定命令以实时观察输出
- **Postgres Mirror**：Snowflake Postgres 的表复制功能，底层用 CDC 将 Postgres 表自动同步到 Snowflake 供分析
- **CDC (change data capture)**：变更数据捕获，通过捕获数据变更实现增量同步，无需全量 ETL
- **instance refresh**：对 mirroring 功能发布前创建的旧实例执行的管理操作，使其支持镜像功能 [?]
- **snowflake_cdc**：Postgres 上的扩展，为 Postgres Mirror 提供 change data capture 能力
- **postgres_mirror_admin**：管理 Postgres Mirror 所需的 application role，默认不授予任何角色
- **snowflake.postgres.create_mirror**：用于创建 Postgres 到 Snowflake 数据镜像的存储过程，可指定镜像名、实例、表和同步频率
- **refresh_interval**：mirror 的数据同步刷新间隔，示例为 1 minute
- **VHOL_MIRROR_CATALOG_INTEGRATION**：为 mirror 自动创建的内部 catalog integration，用于同步数据
- **snapshotting**：mirror 创建后对源表做初始全量快照的同步状态
- **schema evolution**：Postgres Mirror 支持源端表结构（DDL）变更自动传播到 Snowflake 目标，无需重建 mirror
- **DEVICES$live**：Snowflake 侧可对 Postgres mirror 目标表查询的 live 视图，用于实时验证数据 [?]
- **$live**：镜像表的伴随视图，合并目标表与未合并变更，实现亚分钟级读取延迟
- **$changes**：镜像表的伴随对象，滚动 7 天变更流，含所有 insert/update/delete
- **write-ahead log (WAL)**：Postgres 的事务日志，Data Mirroring 从中捕获数据变更
- **Changelog**：暂存在 S3/blob 对象存储中的变更日志，包含 snapshot/delete/insert 条目
- **Meta Log**：与 Changelog 配合的元数据日志，共同维护 DML 和 DDL 变更复制
- **Apply Task**：Snowflake 侧的 serverless 任务，负责把暂存的变更 merge 进镜像表
- **$live view 不保证事务一致性**：需要事务一致性时应直接查询目标表而非 $live 视图
- **$changes 表**：本质是 Iceberg table 的变更数据表，每个镜像的源表对应一个
- **_change_type**：$changes 表中的变更类型列，D 表示删除
- **_is_update**：$changes 表中的布尔列，表示该变更是否为更新
- **_data_version**：在 TRUNCATE 或主键变更时递增的元数据列，用作重置下游书签的信号
- **DROP_MIRROR**：删除 mirror 的存储过程，可同时清理目标 Snowflake 数据库
- **mirroring group**：Snowflake Postgres 中可删除的 mirror 分组，删除后停止复制并移除元数据
- **Logical Decoding**：Postgres 从 WAL 解码行级变更的机制，是 CDC 的数据来源
- **Apply Procedure**：定时执行的存储过程，将 stage 中的变更应用到 Snowflake 目标表、$changes 和 $live
- **reverse mirroring**：从 Snowflake 把数据反向镜像回 Snowflake Postgres 的能力，目前为 private preview
- **medallion architecture**：数据分层架构（bronze/silver/gold），用于逐步整理数据
