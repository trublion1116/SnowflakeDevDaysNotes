---
title: Snowflake Dev Days - 7 December
source: https://youtu.be/msyDvZUYtxA
date: 2026-12-07
---

# Snowflake Dev Days - 7 December · 笔记

> 来源：https://www.youtube.com/watch?v=msyDvZUYtxA&list=WL&index=5
> 时长 6:08:13，2340 句转写，310 张关键画面。要点前的时间可以点击，跳到视频对应位置。

## 议程

1. [00:05](https://youtu.be/msyDvZUYtxA?t=5) Snowflake Dev Days APAC 开场：议程与参会指南
2. [07:15](https://youtu.be/msyDvZUYtxA?t=435) 主题演讲：Agentic Enterprise 四大支柱与数据基础
3. [1:02:59](https://youtu.be/msyDvZUYtxA?t=3779) Hybrid Tables 技术深潜：统一 OLTP 与 OLAP
4. [1:47:48](https://youtu.be/msyDvZUYtxA?t=6468) Priyanka 分享：单一受治理数据副本上的多引擎架构
5. [2:37:16](https://youtu.be/msyDvZUYtxA?t=9436) Irfan 分享：用 Iceberg on Snowflake 优化 Lake House 与 TCO
6. [3:19:51](https://youtu.be/msyDvZUYtxA?t=11991) Noah 分享：Horizon Context 打通语义与元数据
7. [4:04:36](https://youtu.be/msyDvZUYtxA?t=14676) Alex 上手实验：在 Snowflake 构建全栈应用
8. [5:04:42](https://youtu.be/msyDvZUYtxA?t=18282) Veenu 分享开场：构建开放可互操作的 Lake House
9. [6:04:44](https://youtu.be/msyDvZUYtxA?t=21884) Day 1 收尾：互操作验证确认与后续活动预告

## 1. Snowflake Dev Days APAC 开场：议程与参会指南

### 概要

Snowflake Dev Days 亚太场（虚拟）的开场环节，主持人 Farhan Chaudhary 介绍为期三天的活动安排、本地化支持（多语言 Q&A 和 Zoom 翻译字幕）、学习资源与出勤证书，并引出第一天主题——数据栈现代化与 Snowflake 新特性主题演讲。

### 活动介绍与本地化支持

- [00:05](https://youtu.be/msyDvZUYtxA?t=5) 面向 APAC 观众的线上 Snowflake Dev Days，为期三天，涵盖最新发布、技术 sessions 和 live demos
- [00:32](https://youtu.be/msyDvZUYtxA?t=32) 主持人是 Farhan Chaudhary（Data and AI Evangelist），可通过 LinkedIn 联系他和各位讲者深入交流
- [01:09](https://youtu.be/msyDvZUYtxA?t=69) 本地化安排：印尼、菲律宾及 APJ 各地专家提供母语 live Q&A，Zoom 中可开启翻译字幕（captions 中的翻译功能）
- [02:15](https://youtu.be/msyDvZUYtxA?t=135) 观众可用自己的语言提问，例如用 Bahasa 提问会以 Bahasa 回复

### 出席奖励与学习资源

- [02:31](https://youtu.be/msyDvZUYtxA?t=151) 三天内观看任意 5 个及以上 session，将在下周收到 certificate of attendance
- [02:48](https://youtu.be/msyDvZUYtxA?t=168) 学习资源：YouTube 频道、quickstarts、Snowflake University、各地 user group（新加坡、首尔、新德里、孟买、班加罗尔、澳新等）
- [03:17](https://youtu.be/msyDvZUYtxA?t=197) 免费资源：Snowflake Ascent（教育赋能系列）和 Snowflake Discover（2 月举办，覆盖 data、AI 与 applications）

### Day 1 议程与开场安排

- [04:07](https://youtu.be/msyDvZUYtxA?t=247) 扫 QR 码查看详细议程，面向数据工程师、数据科学家、应用开发者等各类角色自选参加
- [04:42](https://youtu.be/msyDvZUYtxA?t=282) Day 1 主题是 modernizing your data stack，第一个环节是 Snowflake 的 what's new and what's next
- [05:01](https://youtu.be/msyDvZUYtxA?t=301) 该环节由 solution engineer Kathy Hsu（Kati）和来自澳大利亚的 Data & AI Evangelist Travis Murphy 主讲
- [06:04](https://youtu.be/msyDvZUYtxA?t=364) Travis Murphy 开始主题演讲，Kathy Hsu 稍后还会回来做 demos

![The biggest myth in enterprise AI](images/Day1-流水稿/f019.jpg)

画面 [07:52](https://youtu.be/msyDvZUYtxA?t=472)：The biggest myth in enterprise AI

![Models Alone are not an AI Strategy](images/Day1-流水稿/f022.jpg)

画面 [08:42](https://youtu.be/msyDvZUYtxA?t=522)：Models Alone are not an AI Strategy

![Govern AI from Data to Action on One Platform](images/Day1-流水稿/f024.jpg)

画面 [12:06](https://youtu.be/msyDvZUYtxA?t=726)：Govern AI from Data to Action on One Platform

![Trusted AI Actions and Outputs](images/Day1-流水稿/f042.jpg)

画面 [18:20](https://youtu.be/msyDvZUYtxA?t=1100)：Trusted AI Actions and Outputs

![How context layers work together for Trusted](images/Day1-流水稿/f052.jpg)

画面 [23:06](https://youtu.be/msyDvZUYtxA?t=1386)：How context layers work together for Trusted

![Creating Revenue Pulse Busines...](images/Day1-流水稿/f059.jpg)

画面 [27:04](https://youtu.be/msyDvZUYtxA?t=1624)：Creating Revenue Pulse Busines...

![Business Ontology](images/Day1-流水稿/f062.jpg)

画面 [27:50](https://youtu.be/msyDvZUYtxA?t=1670)：Business Ontology

![At-Risk Accounts in EMEA](images/Day1-流水稿/f067.jpg)

画面 [28:50](https://youtu.be/msyDvZUYtxA?t=1730)：At-Risk Accounts in EMEA

![Scale Intelligence Efficiently](images/Day1-流水稿/f072.jpg)

画面 [31:52](https://youtu.be/msyDvZUYtxA?t=1912)：Scale Intelligence Efficiently

![Autonomous Data Engineering](images/Day1-流水稿/f083.jpg)

画面 [35:20](https://youtu.be/msyDvZUYtxA?t=2120)：Autonomous Data Engineering

![SQL.sql](images/Day1-流水稿/f087.jpg)

画面 [35:54](https://youtu.be/msyDvZUYtxA?t=2154)：SQL.sql

![SQL.sql](images/Day1-流水稿/f094.jpg)

画面 [38:06](https://youtu.be/msyDvZUYtxA?t=2286)：SQL.sql

![Pipeline Builder: revenue_pulse_pipeline](images/Day1-流水稿/f097.jpg)

画面 [39:06](https://youtu.be/msyDvZUYtxA?t=2346)：Pipeline Builder: revenue_pulse_pipeline

![What did Snowflake announce at Expedition 2026?](images/Day1-流水稿/f139.jpg)

画面 [57:02](https://youtu.be/msyDvZUYtxA?t=3422)：What did Snowflake announce at Expedition 2026?

![Hybrid Tables — Under The Hood](images/Day1-流水稿/f172.jpg)

画面 [1:28:08](https://youtu.be/msyDvZUYtxA?t=5288)：Hybrid Tables — Under The Hood

### 演讲收尾与观众反馈

- [3:15:07](https://youtu.be/msyDvZUYtxA?t=11707) Irfan 演讲结束，进度准时，Farhan 请其留下回答未解决的问题，并感谢 Sankit 持续解答问题
- [3:15:38](https://youtu.be/msyDvZUYtxA?t=11738) 提醒可用本地语言（Bahasa、泰语、印地语等）提问，可联系 Snowflake 团队或 Irfan 进一步交流
- [3:16:19](https://youtu.be/msyDvZUYtxA?t=11779) Farhan 发起投票：对 Dev Days 的整体体验评价，以及今日内容的相关度反馈
- [3:16:57](https://youtu.be/msyDvZUYtxA?t=11817) 觉得内容不相关可反馈想听的主题，会在明年 2 月的 Snowflake Discover 中纳入
- [3:17:57](https://youtu.be/msyDvZUYtxA?t=11877) 参加五个及以上 session 可获得 attendance certificate
- [3:19:04](https://youtu.be/msyDvZUYtxA?t=11944) 投票结果初步：Loving it 41%，Pretty good 48%，It's okay 37 [?]
- [3:18:27](https://youtu.be/msyDvZUYtxA?t=11907) 下一位演讲者 Noah 已就位，表示听到了 Irfan 演讲的最后部分

![Final takeaways: one copy, many engines](images/Day1-流水稿/f199.jpg)

画面 [2:37:54](https://youtu.be/msyDvZUYtxA?t=9474)：Final takeaways: one copy, many engines


## 2. 主题演讲：Agentic Enterprise 四大支柱与数据基础

### 概要

Travis Murphy 主讲 what's new and what's next，先说明产品发布节奏（private preview → public preview → GA）及“方向非承诺”的免责声明，随后批驳“部署 agent 数据自会搞定”的说法，强调数据基础、治理与上下文，并提出 Snowflake 的 agentic enterprise 四大支柱：统一治理的数据源、模型选择自由、软件/应用集成、agentic control plane。

### 破除误解与 Agentic Enterprise 愿景

- [07:15](https://youtu.be/msyDvZUYtxA?t=435) Snowflake 创新流程：private preview → public preview → general availability。
- [07:30](https://youtu.be/msyDvZUYtxA?t=450) 演讲内容只代表方向，不保证发布日期，决策以已 GA 功能为准。
- [07:46](https://youtu.be/msyDvZUYtxA?t=466) 反驳"deploy the agents 数据就会自己搞定"：AI agent 只能使用它能访问的数据，需先搭好数据基础。
- [08:17](https://youtu.be/msyDvZUYtxA?t=497) 需要对业务含义有单一统一定义（single definition of meaning），跳过数据基础 AI 不会自动成功。
- [08:48](https://youtu.be/msyDvZUYtxA?t=528) 模型之争不是决定 AI 规模化的唯一因素，模型以下还有许多要素。
- [09:23](https://youtu.be/msyDvZUYtxA?t=563) 关键要素：agent 可访问的数据与上下文、内建信任、只治理一次（govern once）的数据、把对的模型路由到对的请求。
- [10:07](https://youtu.be/msyDvZUYtxA?t=607) 还要连接 AI 到 systems of record，并理解 AI 成本与回报，需可治理且有透明度。
- [10:37](https://youtu.be/msyDvZUYtxA?t=637) Snowflake 愿景是 unlocking AI for the enterprise，即 agentic enterprise，包含四个部分。
- [11:01](https://youtu.be/msyDvZUYtxA?t=661) 支柱一：所有企业数据与上下文作为单一治理的 source of truth，而非每个项目一份拷贝。
- [11:05](https://youtu.be/msyDvZUYtxA?t=665) 支柱二：模型选择自由，任意提供商、无锁定，proprietary 和开源均可。
- [11:20](https://youtu.be/msyDvZUYtxA?t=680) 支柱三：软件与应用集成，连接数据及 systems of record，让 agent 在实际工作的地方采取行动。
- [11:31](https://youtu.be/msyDvZUYtxA?t=691) 支柱四：agentic control plane，一处构建、部署和治理所有 agent。
- [12:11](https://youtu.be/msyDvZUYtxA?t=731) 更底层构建块视图：Snowflake 的 trusted boundary 包裹全部核心能力。
- [12:27](https://youtu.be/msyDvZUYtxA?t=747) 数据是多模态的，通过 Apache Iceberg 保持开放、无锁定。
- [12:42](https://youtu.be/msyDvZUYtxA?t=762) Compute Engine 不止做 BI，还覆盖 SQL 查询、事务型查找、GPU 访问等。
- [13:12](https://youtu.be/msyDvZUYtxA?t=792) context 与 governance 贯穿所有能力之上，trusted boundary 保护组织最有价值的资产。
- [13:30](https://youtu.be/msyDvZUYtxA?t=810) 超过 9000 家客户在 Snowflake 上使用 AI，覆盖 Cortex、Cortex Analyst、AI functions、Cortex Search 等。
- [14:18](https://youtu.be/msyDvZUYtxA?t=858) APJ 区域也有很多本地与全球品牌客户从 Snowflake AI Data Cloud 获得价值，还包括面向知识工作者的 Cortex Analyst [?]。
- [14:34](https://youtu.be/msyDvZUYtxA?t=874) Travis 称这是数据与 AI 生涯中最激动人心的时期，核心是客户获得价值而非炫技。
- [14:59](https://youtu.be/msyDvZUYtxA?t=899) 今年已发布超过 450 项 GA 功能，不含仍在 preview 中的功能。

![The biggest myth in enterprise AI](images/Day1-流水稿/f019.jpg)

画面 [07:52](https://youtu.be/msyDvZUYtxA?t=472)：The biggest myth in enterprise AI

![Models Alone are not an AI Strategy](images/Day1-流水稿/f022.jpg)

画面 [08:42](https://youtu.be/msyDvZUYtxA?t=522)：Models Alone are not an AI Strategy

### 主题一：Trusted AI 与控制鸿沟

- [15:45](https://youtu.be/msyDvZUYtxA?t=945) 三大主题串讲创新：Trusted AI Actions and Outputs、Scale Intelligence、Build Faster and Work Smarter。
- [16:37](https://youtu.be/msyDvZUYtxA?t=997) 第一个主题核心是信任：客户想让 agent 在数据上行动，但必须内建信任、理解答案上下文并对行动做治理。
- [18:00](https://youtu.be/msyDvZUYtxA?t=1080) 信任带来更快更好的决策：所有团队信任同一个答案，对 KPI 定义达成一致后即可自信行动。
- [18:45](https://youtu.be/msyDvZUYtxA?t=1125) AI 规模化必须满足合规与监管，合规团队问"那个 agent 做了什么"必须能快速回答。
- [19:21](https://youtu.be/msyDvZUYtxA?t=1161) 随着采用增长必须有成本控制让 AI 支出可预测，很多组织已因失控成本吃过亏。
- [19:45](https://youtu.be/msyDvZUYtxA?t=1185) 公告一：Business Ontology，弥合"含义鸿沟"——semantic view 定义指标如何计算，business ontology 定义业务含义及何时使用；即将 public preview。
- [20:28](https://youtu.be/msyDvZUYtxA?t=1228) 公告二：Cortex AI Gateway，弥合"控制鸿沟"；现有访问策略可扩展到 tool calls、MCP 连接、每个模型和工具乃至 reasoning step 的路由。
- [21:19](https://youtu.be/msyDvZUYtxA?t=1279) Cortex AI Gateway 提供 cost control 和完整 observability，后续议程会详细展开。
- [23:23](https://youtu.be/msyDvZUYtxA?t=1403) Business Ontology 位于 Snowflake catalog 能力体系中（与 Semantic Views 同列），用于跨领域建立共享含义。

![Govern AI from Data to Action on One Platform](images/Day1-流水稿/f024.jpg)

画面 [12:06](https://youtu.be/msyDvZUYtxA?t=726)：Govern AI from Data to Action on One Platform

![Trusted AI Actions and Outputs](images/Day1-流水稿/f042.jpg)

画面 [18:20](https://youtu.be/msyDvZUYtxA?t=1100)：Trusted AI Actions and Outputs

![How context layers work together for Trusted](images/Day1-流水稿/f052.jpg)

画面 [23:06](https://youtu.be/msyDvZUYtxA?t=1386)：How context layers work together for Trusted

### 演示：Business Ontology 统一业务含义

- [24:25](https://youtu.be/msyDvZUYtxA?t=1465) Kathy Hsu 演示 Business Ontology：月度收入复盘时 Sales、Finance、RevOps 对 ARR 说法不一，问题是各领域对 customer、account、revenue 等术语定义不同。
- [25:12](https://youtu.be/msyDvZUYtxA?t=1512) 对比实验：只用 semantic view 的 agent 回答『多少账户处于风险中』给出 14 个，并自行假设 at-risk 意味着收入低于 70%——这是含义问题而非 AI 问题。
- [26:30](https://youtu.be/msyDvZUYtxA?t=1590) 演示用 CoCo 的 Business Ontology skill，通过 prompt 定义 at-risk（target attainment 低于 80%）等术语，自动生成图谱，节点可跨领域关联 renewals、escalations 等。
- [27:51](https://youtu.be/msyDvZUYtxA?t=1671) 关键价值：定义一次，所有 agent 共用；修改定义只需改一处，全局生效。
- [28:28](https://youtu.be/msyDvZUYtxA?t=1708) 连接 ontology 的 agent 先查 Business Ontology 而非直接查表，得出 22 个 at-risk 账户并展示所依据的定义。
- [29:40](https://youtu.be/msyDvZUYtxA?t=1780) Travis 补充：可把已有文档和其他工具中的术语定义导入 Business Ontology，不必从零重建。

![Creating Revenue Pulse Busines...](images/Day1-流水稿/f059.jpg)

画面 [27:04](https://youtu.be/msyDvZUYtxA?t=1624)：Creating Revenue Pulse Busines...

![Business Ontology](images/Day1-流水稿/f062.jpg)

画面 [27:50](https://youtu.be/msyDvZUYtxA?t=1670)：Business Ontology

### 主题二：Scale Intelligence 与数据工程

- [30:28](https://youtu.be/msyDvZUYtxA?t=1828) AI 只有好到它背后的数据；agent 用过期数据、过期 schema 或断掉的管道会基于错误信息行动，治理解决不了数据陈旧问题。
- [31:10](https://youtu.be/msyDvZUYtxA?t=1870) scale intelligence efficiently 首先解放工程师，CoCo 可帮助加快开发、发现并修复数据管道问题。
- [31:53](https://youtu.be/msyDvZUYtxA?t=1913) 还要消除脆弱多工具栈的风险和成本；AI 需理解 lineage 和 governance，目标是更少事故、更快恢复。
- [32:26](https://youtu.be/msyDvZUYtxA?t=1946) 两大发布：autonomous data engineering，以及 Data Streams 即将 public preview（实时数据流入支撑 AI 工作负载）。
- [32:41](https://youtu.be/msyDvZUYtxA?t=1961) autonomous data engineering：用自然语言向 CoCo 描述管道，原生部署到 dev、staging、production，自动创建编排（Task Graph）。
- [34:23](https://youtu.be/msyDvZUYtxA?t=2063) 数据团队日常工作分三类：author、optimise、repair。

![At-Risk Accounts in EMEA](images/Day1-流水稿/f067.jpg)

画面 [28:50](https://youtu.be/msyDvZUYtxA?t=1730)：At-Risk Accounts in EMEA

![Scale Intelligence Efficiently](images/Day1-流水稿/f072.jpg)

画面 [31:52](https://youtu.be/msyDvZUYtxA?t=1912)：Scale Intelligence Efficiently

![Autonomous Data Engineering](images/Day1-流水稿/f083.jpg)

画面 [35:20](https://youtu.be/msyDvZUYtxA?t=2120)：Autonomous Data Engineering

### 演示：Pipeline Builder 自动化管道

- [35:52](https://youtu.be/msyDvZUYtxA?t=2152) Kathy 演示 Pipeline Builder：RevOps 每月导出 CRM 和 billing 数据做收入复盘。
- [36:22](https://youtu.be/msyDvZUYtxA?t=2182) 数据很乱：3 个地区有 10 种拼写，billing 文件重发导致重复行和收入重复计算，共 4,000 多行。
- [37:25](https://youtu.be/msyDvZUYtxA?t=2245) 目标：建每月自动运行、同样方式清洗、数据异常时终止、运行预测 notebook 的管道；传统做法要手写 DDL、引入外部 orchestrator。
- [37:55](https://youtu.be/msyDvZUYtxA?t=2275) Pipeline Builder 在 Snowflake 内原生完成，用 CoCo 的 pipeline builder skill 准确构建管道而非生成易碎的通用代码。
- [38:20](https://youtu.be/msyDvZUYtxA?t=2300) 提示词：清洗数据、不匹配时失败、建 analytics 表、运行 forecast notebook、标记 at-risk 账户、每月 6am 定时运行；CoCo 生成可视化管道。
- [39:03](https://youtu.be/msyDvZUYtxA?t=2343) load staging 节点清洗命名、删除无效条目和重复项；data quality gate 在质量失败时发通知并通过 finalizer task 终止任务。
- [39:42](https://youtu.be/msyDvZUYtxA?t=2382) 通过质量门后构建 analytics 表、调用 forecast revenue notebook；SQL 和 Python 在同一 graph 中运行。
- [40:12](https://youtu.be/msyDvZUYtxA?t=2412) 整条管道是一个对象：schedule、retry、error handling 都在一处；可拖拽、CoCo 提示词或脚本构建，全在 Snowflake 内运行。
- [40:28](https://youtu.be/msyDvZUYtxA?t=2428) CoCo 完成了 90%，但 forecast notebook 不解释收入为什么和何时变化——这是高管想知道的。
- [40:56](https://youtu.be/msyDvZUYtxA?t=2456) 复用数据科学团队检测收入骤降的 notebook，拖拽加入管道与 forecast 并行运行，flag at risk account 等待两者都完成。
- [41:51](https://youtu.be/msyDvZUYtxA?t=2511) EMEA VP 只要每月需升级处理的 at-risk 账户列表：末尾添加 SQL 节点 Escalate at-risk accounts，筛选 EMEA 账户并发送。
- [42:39](https://youtu.be/msyDvZUYtxA?t=2559) 画布上一切以 YAML 定义保存，可放 Git、通过 pull request 审查、从 dev 提升到 prod。
- [43:22](https://youtu.be/msyDvZUYtxA?t=2602) Travis 总结：借 CoCo 快速推进并结合领域知识在管道上迭代，兼容现有变更管理流程。

![SQL.sql](images/Day1-流水稿/f087.jpg)

画面 [35:54](https://youtu.be/msyDvZUYtxA?t=2154)：SQL.sql

![SQL.sql](images/Day1-流水稿/f094.jpg)

画面 [38:06](https://youtu.be/msyDvZUYtxA?t=2286)：SQL.sql

![Pipeline Builder: revenue_pulse_pipeline](images/Day1-流水稿/f097.jpg)

画面 [39:06](https://youtu.be/msyDvZUYtxA?t=2346)：Pipeline Builder: revenue_pulse_pipeline

![Pipeline Builder: revenue_pulse_pipeline](images/Day1-流水稿/f101.jpg)

画面 [41:30](https://youtu.be/msyDvZUYtxA?t=2490)：Pipeline Builder: revenue_pulse_pipeline

### CoCo、CoWork 与 AI-first Dashboards

- [44:04](https://youtu.be/msyDvZUYtxA?t=2644) 第四支柱 build faster and smarter：让 agents 为每个团队真正干活，通过治理访问、数据和 AI，以及易用界面、成本控制实现。
- [45:23](https://youtu.be/msyDvZUYtxA?t=2723) 两大产品：CoCo 面向 builders/开发者，CoWork 面向 knowledge workers，均每周持续创新。
- [45:54](https://youtu.be/msyDvZUYtxA?t=2754) CoCo 侧重点：skills and plugin catalog，skills 和插件在 Snowflake 内被治理，不再靠发 zip 或文本传播。
- [46:25](https://youtu.be/msyDvZUYtxA?t=2785) CoWork 面向业务用户，过去一年全球客户采用量巨大。
- [47:21](https://youtu.be/msyDvZUYtxA?t=2841) CoCo 和 CoWork 只是平台上使用 AI 的两个界面，底层能力共享；一是 always on agents——人不在电脑前也能运行任务。
- [48:06](https://youtu.be/msyDvZUYtxA?t=2886) 共同要素还包括 Profiles 与 Skills Catalog、Plugins Catalog：允许用户自带 skills，并让不同 profile 的成员使用经过认证的 skills。
- [48:36](https://youtu.be/msyDvZUYtxA?t=2916) CoCo 现可直接在 Excel 和 Google Sheets 中使用。
- [48:52](https://youtu.be/msyDvZUYtxA?t=2932) 移动应用已更新，CoCo 和 CoWork 集成在同一个 app；此前仅支持 iOS，现已扩展到 Android。
- [49:41](https://youtu.be/msyDvZUYtxA?t=2981) CoCo automations 已推出（CoWork 已有 automations），可让重复性任务无人值守运行，在 Snowflake Manage Sandbox 中执行，public preview。
- [50:23](https://youtu.be/msyDvZUYtxA?t=3023) 推出 AI-first dashboarding，用 CoCo 在 workspaces 中构建，发布给业务团队在 CoWork 中使用。
- [51:25](https://youtu.be/msyDvZUYtxA?t=3085) 演示在 Snowsight 中进行，workspace 新建项新增 dashboard 和 report（preview），需联系 Snowflake admin 开通。
- [52:48](https://youtu.be/msyDvZUYtxA?t=3168) 创建 dashboard 时 CoCo 使用 dashboard skill，通过对话访谈式提问构建仪表板，保存为 .dash 文件。
- [53:50](https://youtu.be/msyDvZUYtxA?t=3230) 演示多 tab、顶部过滤器的完整仪表板，图表间点击交互联动过滤已内建。
- [54:12](https://youtu.be/msyDvZUYtxA?t=3252) 视觉元素由 Vega-Lite 图表引擎驱动，可构建层级图表（region → segment → account）并逐级下钻。
- [54:59](https://youtu.be/msyDvZUYtxA?t=3299) 在 CoWork（web 或移动端）除 Artifacts 外还可直接查看 dashboards 和 HTML reports。
- [55:29](https://youtu.be/msyDvZUYtxA?t=3329) AI-first 体现在可直接对仪表板元素提问，如'为什么 EMEA 表现不佳'。
- [55:59](https://youtu.be/msyDvZUYtxA?t=3359) 演示：仪表板内可直接与背后数据对话；传统浏览不消耗额外 token，只有提问才消耗。
- [56:14](https://youtu.be/msyDvZUYtxA?t=3374) Travis 表示时间有限无法展示所有可视化类型，总结这就是 AI 时代 Snowflake 上的 dashboards。

![Detect unusual revenue swings](images/Day1-流水稿/f100.jpg)

画面 [41:02](https://youtu.be/msyDvZUYtxA?t=2462)：Detect unusual revenue swings

### 收尾与 Q&A

- [56:37](https://youtu.be/msyDvZUYtxA?t=3397) 收尾幻灯片由 CoCo 生成，汇总了几周前 Expedition 发布的所有 public announcements。
- [57:08](https://youtu.be/msyDvZUYtxA?t=3428) Dev Days 旨在深入核心能力，未覆盖的内容可联系 Snowflake 团队演示。
- [57:43](https://youtu.be/msyDvZUYtxA?t=3463) Travis 感谢观众和做演示的 Kathy Hsu（Kathy Cao [?]），指出半小时无法覆盖全部内容。
- [58:14](https://youtu.be/msyDvZUYtxA?t=3494) Q&A 链接将在接下来几天提供；主持人 Farhan [?] 回到直播间。
- [59:11](https://youtu.be/msyDvZUYtxA?t=3551) 观众提问：既然可以直接给 agent 输入指令（多试几次 prompt 也能做到），为什么还需要 Business Ontology？
- [59:25](https://youtu.be/msyDvZUYtxA?t=3565) Kathy 回答：与其在多个 agent 上重复写同样指令，不如在 Business Ontology 中一处定义。
- [59:40](https://youtu.be/msyDvZUYtxA?t=3580) Travis 补充：大型组织的参考术语体系极其复杂，纯文本 prompt 无法保证准确性和一致性。
- [1:00:00](https://youtu.be/msyDvZUYtxA?t=3600) 主持人举例：三人对'customer'有三种定义，企业规模上分歧会放大，统一口径即 Business Ontology 的价值。
- [1:01:21](https://youtu.be/msyDvZUYtxA?t=3681) Farhan Chaudhry 自我介绍为 Snowflake evangelist，欢迎在 LinkedIn 上联系他和 Travis、Kathy。
- [1:02:14](https://youtu.be/msyDvZUYtxA?t=3734) 首次推出 Zoom 实时字幕翻译，可用自己的语言查看转写；APJ 各地专家在线，可用 Bahasa、Thai 等本地语言提问。
- [1:02:44](https://youtu.be/msyDvZUYtxA?t=3764) 活动包含 live demos、hands-on labs 和 live Q&A，共五个单独 session [?]。

![What did Snowflake announce at Expedition 2026?](images/Day1-流水稿/f139.jpg)

画面 [57:02](https://youtu.be/msyDvZUYtxA?t=3422)：What did Snowflake announce at Expedition 2026?


## 3. Hybrid Tables 技术深潜：统一 OLTP 与 OLAP

### 概要

Somesh [?] 主讲 Hybrid Tables under the hood，解释 Snowflake 为何要构建 Hybrid Tables：客户通常用两套系统分别处理 OLTP 与 OLAP，需重复建设 ETL、治理与安全。Hybrid Tables 与 Unistore 的愿景是在一个平台上统一事务与分析负载，消除数据拷贝、简化治理并降低延迟。

### 开场与活动信息

- [1:02:59](https://youtu.be/msyDvZUYtxA?t=3779) 参加全部三天 Dev Days 的观众将于下周收到参会证书；活动有录像，本周内发送到邮箱。
- [1:03:27](https://youtu.be/msyDvZUYtxA?t=3807) 推荐免费资源：Snowflake Ascent（教育培训）与 Snowflake Discover（端到端实践）。
- [1:04:01](https://youtu.be/msyDvZUYtxA?t=3841) 扫二维码查看议程；今天末尾有 virtual hands-on lab，建议参加。
- [1:04:16](https://youtu.be/msyDvZUYtxA?t=3856) 本 session 属于 day one "modernizing your data estate" 第二场，主题是 Hybrid Tables；讲者 Somesh [?]（Principal Solution Engineer，在 Snowflake 7 年半）做免责声明：roadmap 内容无法承诺。
- [1:05:41](https://youtu.be/msyDvZUYtxA?t=3941) 议程：为什么构建 Hybrid Tables、后台架构、过去 12 个月 DML/adaptive querying/事务负载的改进，时间允许做 demo；偏技术、深入底层细节。

![DAY 1 - Modernize Your Data Estate](images/Day1-流水稿/f158.jpg)

画面 [1:04:26](https://youtu.be/msyDvZUYtxA?t=3866)：DAY 1 - Modernize Your Data Estate

### 痛点与 Unistore 愿景

- [1:06:11](https://youtu.be/msyDvZUYtxA?t=3971) 客户痛点：OLTP 用行存数据库（如 SQL Server），OLAP 用 Snowflake/Redshift，两套系统互不通信，安全治理各做一套。
- [1:06:43](https://youtu.be/msyDvZUYtxA?t=4003) 事务数据做分析需建复杂 ETL 管道复制数据，反向通过 API 提供分析数据也要建管道，带来成本、延迟和工程量。
- [1:07:17](https://youtu.be/msyDvZUYtxA?t=4037) Unistore 与 Hybrid Tables 愿景：用一份数据同时跑事务和分析，不再多副本、多方案。
- [1:07:35](https://youtu.be/msyDvZUYtxA?t=4055) 三大收益：消除 ETL 管道开销；治理与安全只做一次（同一 RBAC、masking 策略）；降低数据搬运延迟。
- [1:08:24](https://youtu.be/msyDvZUYtxA?t=4104) 分析存储常落后于操作存储（多数公司每天拷贝一次），会延误业务功能和数据决策。

![Unistore](images/Day1-流水稿/f165.jpg)

画面 [1:07:18](https://youtu.be/msyDvZUYtxA?t=4038)：Unistore

### Hybrid Tables 核心特性

- [1:08:56](https://youtu.be/msyDvZUYtxA?t=4136) Hybrid Tables 是 Snowflake 的新表类型，用户只需记住 hybrid 关键字，后台自动完成大量工作。
- [1:09:19](https://youtu.be/msyDvZUYtxA?t=4159) 解锁极高并发：每秒数千查询，同时大幅降低延迟。
- [1:09:37](https://youtu.be/msyDvZUYtxA?t=4177) Standard Table 底层把数据以文件形式存在 S3、Blob Storage 或 GCS 等对象存储；对象存储扩展快、成本低，但每次交互有数百毫秒到几秒的延迟开销。
- [1:10:27](https://youtu.be/msyDvZUYtxA?t=4227) Hybrid Tables 采用全新存储机制，把延迟从数百毫秒甚至秒级降到亚毫秒或几十毫秒，可用于 File Serving APIs 等应用。
- [1:10:46](https://youtu.be/msyDvZUYtxA?t=4246) Standard Table 创建主键/外键但不强制执行；Hybrid Tables 面向事务负载，真正强制主键、外键及参照完整性。
- [1:11:02](https://youtu.be/msyDvZUYtxA?t=4262) 演示：在 customer ID 上建主键后不能插入重复值，Standard Table 中则可以。
- [1:11:30](https://youtu.be/msyDvZUYtxA?t=4290) 多数分析平台不支持或不强制主键/外键，因为在文件存储上强制约束代价很高；Hybrid Tables 凭新存储机制可以做到。
- [1:11:39](https://youtu.be/msyDvZUYtxA?t=4299) 锁粒度不同：Hybrid Tables 支持行级锁定，单行操作极快；Standard Table 锁定整个 micro-partition，单行更新可能牵连分区里成千上万行。
- [1:12:23](https://youtu.be/msyDvZUYtxA?t=4343) 行级隔离简化了单行的 insert、update、delete。
- [1:12:38](https://youtu.be/msyDvZUYtxA?t=4358) Hybrid Table 可像普通表一样使用，可与任何其他表类型 join，SQL 无限制，但在延迟、并发和事务特性上更强。
- [1:13:03](https://youtu.be/msyDvZUYtxA?t=4383) OLTP 与 OLAP 是负载谱系两端：OLTP 是高并发、极低延迟的小操作（如网站或 React 应用后端）；OLAP 是大操作、低并发、高吞吐（如 BI 仪表盘或处理大量数据的自然语言 agent）。
- [1:14:16](https://youtu.be/msyDvZUYtxA?t=4456) 写入对比：OLTP 是单条或少量记录的快速更新/插入/删除（如前端修改邮箱或地址）；OLAP 是批量摄取数百万甚至数十亿行，多数客户每天加载一次或几次。
- [1:15:02](https://youtu.be/msyDvZUYtxA?t=4502) 读取对比：OLTP 是按 customer ID 加 where 条件的小查询；OLAP 是大分析，几秒返回可接受。

![Introducing Hybrid Tables](images/Day1-流水稿/f166.jpg)

画面 [1:08:56](https://youtu.be/msyDvZUYtxA?t=4136)：Introducing Hybrid Tables

![Introducing Hybrid Tables](images/Day1-流水稿/f167.jpg)

画面 [1:12:58](https://youtu.be/msyDvZUYtxA?t=4378)：Introducing Hybrid Tables

### 底层架构与读写路径

- [1:16:01](https://youtu.be/msyDvZUYtxA?t=4561) 用户只需记住 hybrid 关键字，背后是 Snowflake 团队 2-3 年的研发工作。
- [1:16:17](https://youtu.be/msyDvZUYtxA?t=4577) Snowflake 架构三层：cloud services 层、query processing 层、database storage。
- [1:16:32](https://youtu.be/msyDvZUYtxA?t=4592) Cloud services 层负责安全、RBAC、元数据和基础设施管理，用户感知不到。
- [1:16:56](https://youtu.be/msyDvZUYtxA?t=4616) Hybrid Tables 复用与标准表相同的计算层，用同一个 virtual warehouse 即可查询。
- [1:17:17](https://youtu.be/msyDvZUYtxA?t=4637) 关键差异在存储层：标准表存放在基于文件的存储上，Hybrid Tables 使用独立的存储机制。
- [1:17:47](https://youtu.be/msyDvZUYtxA?t=4667) Hybrid Tables 数据存放在云厂商基础设施上的 SSD 中，与基于文件的存储机制完全不同。
- [1:18:01](https://youtu.be/msyDvZUYtxA?t=4681) SSD 上的存储机制是 FoundationDB（FDB）——Apple 开源的 key-value 数据库；YouTube 上搜 Snowflake FDB 有详细演讲。
- [1:18:36](https://youtu.be/msyDvZUYtxA?t=4716) Snowflake 很早就在技术栈中使用 FoundationDB，认可其高性能、可扩展性、可靠性和持久性。
- [1:18:56](https://youtu.be/msyDvZUYtxA?t=4736) FDB 可创建多份数据副本；不是传统 OLTP 架构，可无缝扩展到数十亿甚至万亿行。
- [1:19:18](https://youtu.be/msyDvZUYtxA?t=4758) Snowflake 在开源 FDB 之上做了大量增强，包括基于 B+ 树数据结构的 Redfoot [?] 存储引擎。
- [1:19:52](https://youtu.be/msyDvZUYtxA?t=4792) FDB 与 Blob storage 无缝协作：写数据时后台异步把数据复制到 Blob storage 副本。
- [1:20:08](https://youtu.be/msyDvZUYtxA?t=4808) Blob 副本使 hybrid 表可快速进行高容量扫描和写入，无需锁住所有行。
- [1:20:45](https://youtu.be/msyDvZUYtxA?t=4845) 读取路径一：操作型小查询直接从账户内的 FDB 集群读取。
- [1:21:08](https://youtu.be/msyDvZUYtxA?t=4868) 读取路径二：扫描大量数据（如上亿行）时自动把扫描 offload 到 Blob storage 读取副本，避免给 FDB 集群施压。
- [1:21:58](https://youtu.be/msyDvZUYtxA?t=4918) 写入路径：小写入直接进 FDB 集群；大批量加载先写 Blob storage，再异步反向复制到 FDB 集群。
- [1:22:29](https://youtu.be/msyDvZUYtxA?t=4949) 期间数据可继续从 FDB 集群或 Blob 提供服务；用户只需 hybrid 关键字并定义 primary key 和 foreign key。
- [1:22:56](https://youtu.be/msyDvZUYtxA?t=4976) 多个 virtual warehouse 可同时读写 hybrid 表，可在 warehouse 层面独立扩展计算。
- [1:23:12](https://youtu.be/msyDvZUYtxA?t=4992) Snowflake 完全解耦存储与计算层，标准表早已如此，Hybrid Tables 同样架构。
- [1:23:39](https://youtu.be/msyDvZUYtxA?t=5019) 大型 DML 操作：与 bulk load 一样先写 Blob storage，再在 FDB 集群创建副本。
- [1:23:51](https://youtu.be/msyDvZUYtxA?t=5031) 大型 DML 走 Blob storage 路径可比直写 FDB 获得约 10 倍吞吐提升；此前仅支持 CTAS，现已支持 Insert 和 Copy 到非空表。
- [1:24:16](https://youtu.be/msyDvZUYtxA?t=5056) 即将推出 delete、update、merge、insert 的大规模 DML 支持。
- [1:24:30](https://youtu.be/msyDvZUYtxA?t=5070) Adaptive Planning：根据预估基数自动选择读取路径，约 1000 条直接从 FDB 读取，约 1 亿条走 OLAP 引擎的列式扫描，用户无需关心。

![Hybrid Tables — Under The Hood](images/Day1-流水稿/f170.jpg)

画面 [1:25:36](https://youtu.be/msyDvZUYtxA?t=5136)：Hybrid Tables — Under The Hood

### Demo 实测与选型建议

- [1:25:32](https://youtu.be/msyDvZUYtxA?t=5132) 用 Streamlit 应用演示各功能如何协同工作；客户喜爱 Hybrid Tables 的主要原因是统一了事务与分析负载。
- [1:25:53](https://youtu.be/msyDvZUYtxA?t=5153) 批量写入演示：加载约 10 万条记录，实测约 3000 行/秒，测试中最高可达数万行/秒，取决于写入量和频率；后台先写 Blob storage 再转移到基于 FDB 的 SSD 存储。
- [1:26:54](https://youtu.be/msyDvZUYtxA?t=5214) 约束演示：重复 primary key、重复 email（unique 约束）、破坏 foreign key 及关联删除都会被拒绝，标准表不强制这些约束。
- [1:28:00](https://youtu.be/msyDvZUYtxA?t=5280) 单行更新与点查延迟约 100-200 毫秒，可到两位数毫秒；标准表上同样操作需要 1 秒以上。
- [1:28:52](https://youtu.be/msyDvZUYtxA?t=5332) 延迟对终端用户体验很关键：面向客户的应用等待 2-5 秒会很糟糕；纯报表场景仍建议用标准表。
- [1:29:10](https://youtu.be/msyDvZUYtxA?t=5350) Stable Path [?]：可在 virtual warehouse 上启用的参数，通过减少查询规划开销降低延迟，适合 OLTP/快速 serving API 场景。
- [1:30:12](https://youtu.be/msyDvZUYtxA?t=5412) 并发压测（约 100 个查询）开启 Stable Path 后达到 93.7 QPS，P95 延迟 144ms，P50 77ms，标准表上几乎不可能达到。
- [1:30:44](https://youtu.be/msyDvZUYtxA?t=5444) 选型建议：先梳理工作负载需求（查询量、并发、延迟），小操作、高并发、低延迟选 Hybrid Tables，大批量写入、仪表盘或 semantic view 场景选 OLAP（标准表）。
- [1:31:35](https://youtu.be/msyDvZUYtxA?t=5495) 用户只需创建 Hybrid Tables，存储机制、offload scanning、DML、Stable Path 等全部由 Snowflake 自动管理。

![Hybrid Tables — Under The Hood](images/Day1-流水稿/f172.jpg)

画面 [1:28:08](https://youtu.be/msyDvZUYtxA?t=5288)：Hybrid Tables — Under The Hood

### 观众问答与收尾

- [1:32:12](https://youtu.be/msyDvZUYtxA?t=5532) Usman 问 OLTP 场景如何在 Snowflake Postgres 与 Hybrid Tables 之间选择：需要完整兼容 Postgres 引擎（如 LISTEN/NOTIFY）或从 Postgres 迁移时用 Snowflake Postgres。
- [1:33:05](https://youtu.be/msyDvZUYtxA?t=5585) Hybrid Tables 更适合追求极高吞吐、极低延迟且不依赖全部 Postgres 特性的场景；建议联系 Snowflake 团队进一步讨论。
- [1:34:12](https://youtu.be/msyDvZUYtxA?t=5652) 是否支持 Time Travel：支持，但在可执行的操作类型和 offset 上有一些限制，讲者本人未亲自测试 [?]。
- [1:34:59](https://youtu.be/msyDvZUYtxA?t=5699) 本次 sessions 正在录制，将于周四分享录像。
- [1:35:26](https://youtu.be/msyDvZUYtxA?t=5726) Samarjeet 问 FDB 与 Blob storage 是否始终同步：同步是后台异步过程，查询数据要么来自 FDB 集群要么来自 Blob storage，客户无需担心。
- [1:36:05](https://youtu.be/msyDvZUYtxA?t=5765) 同步完全由 Snowflake 托管，不是用户可调度的进程；查询始终返回已提交的最新数据，不妥协数据完整性。
- [1:36:43](https://youtu.be/msyDvZUYtxA?t=5803) Manan 问行列数相同时 Hybrid Table 与带索引和主键的标准表哪个更快：简单查询、按主键/索引快速查找和快速插入选 Hybrid Table；大规模扫描、复杂 CTE 和 SQL 逻辑标准表更好；不能只看行列数，query shape 和并发要求才决定哪种表更优。
- [1:38:12](https://youtu.be/msyDvZUYtxA?t=5892) Motu Kumar 问能否用 Iceberg 创建 Hybrid Tables：不能。Iceberg 是基于文件的开放表格式，Hybrid Tables 数据存在 FoundationDB 键值对中；未来开源 Iceberg 若支持才可能实现。
- [1:38:57](https://youtu.be/msyDvZUYtxA?t=5937) Prachi 问能否在 Hybrid Tables 上创建 Semantic Views：讲者不确定，会后续回复 [?]。
- [1:39:30](https://youtu.be/msyDvZUYtxA?t=5970) 成本：Hybrid Tables 存储成本高于标准表（存储机制不同）；计算成本按 virtual warehouse 使用秒数计费，与存储分开计价。
- [1:40:19](https://youtu.be/msyDvZUYtxA?t=6019) 详细定价在官网可查；如需进一步了解可联系 Snowflake 团队。
- [1:40:46](https://youtu.be/msyDvZUYtxA?t=6046) Matthew 问 streaming 支持：不应能在 Hybrid Table 上创建 stream，可能是限制之一；官方页面列出全部限制，链接将在聊天中分享。
- [1:41:32](https://youtu.be/msyDvZUYtxA?t=6092) Devanshu 问 FDB 复制到 Blob storage 的延迟：异步过程，时序由 Snowflake 管理，用户无需关心。
- [1:41:55](https://youtu.be/msyDvZUYtxA?t=6115) 设计原因：把大数据量操作分流到 Blob Storage，让大 DML 和大规模扫描更便宜。
- [1:42:16](https://youtu.be/msyDvZUYtxA?t=6136) FDB 与 Blob Storage 间的数据流转由 Snowflake 后台自动管理，具体机制目前不对外公开。
- [1:42:37](https://youtu.be/msyDvZUYtxA?t=6157) 观众 Samuel 的理解被确认正确：标准表依赖不可变的 micro-partition 和元数据快照，Hybrid Tables 使用行式存储、索引和事务日志。
- [1:43:01](https://youtu.be/msyDvZUYtxA?t=6181) 读写路由规则：基数估计很大（如约 1 亿行）时编译器自动从 Blob Storage 提供数据；大规模 DML/写操作则从 Blob Storage 写向 FDB。
- [1:44:02](https://youtu.be/msyDvZUYtxA?t=6242) Hybrid Tables 提问热烈，未来可能在 Snowflake Discover 上安排 level 200/300 的更深入专场；Somesh 会后继续回答遗留问题。
- [1:45:16](https://youtu.be/msyDvZUYtxA?t=6316) Session 结束，主持人 Farhan Chaudhry 回顾 Dev Days：今天是 Data Modernization 主题，三天活动覆盖治理、安全、事务负载等。
- [1:46:17](https://youtu.be/msyDvZUYtxA?t=6377) 首次提供多语言翻译：在 Zoom 字幕开启 translation 即可实时转写；各国家地区均有本地专家在线，可用 Bahasa、韩语、中文等提问。
- [1:47:26](https://youtu.be/msyDvZUYtxA?t=6446) 参加三天内任意一场（共五场）session 即可获得 attendance certificate，下周发到邮箱，未收到可联系主办方。

![Build a Multi-Engine Stack on a Single Governed Data Copy](images/Day1-流水稿/f186.jpg)

画面 [1:48:24](https://youtu.be/msyDvZUYtxA?t=6504)：Build a Multi-Engine Stack on a Single Governed Data Copy


## 4. Priyanka 分享：单一受治理数据副本上的多引擎架构

### 概要

Data Superhero Priyanka 主讲如何在单一受治理的数据副本上构建多引擎技术栈。以虚构航空公司 Skyhop Air 为例引出问题：不同团队和 AI 助手对同一指标（load factor）给出不一致数字，且数据安全存在隐患。session 约 40 分钟，包含问题、架构设计、open table format、实操构建和总结。

### 开场与 Skyhop Air 的问题

- [1:47:48](https://youtu.be/msyDvZUYtxA?t=6468) 主持人 Farhan 提示可扫描 QR 码查看完整议程，选择感兴趣的 session。
- [1:48:21](https://youtu.be/msyDvZUYtxA?t=6501) 本场由社区专家、Data Superhero Priyanka 主讲：如何在单一受治理数据副本上构建多引擎 stack。
- [1:49:00](https://youtu.be/msyDvZUYtxA?t=6540) 主持人预告本 session 期间会弹出 poll，让观众不要惊慌。
- [1:50:01](https://youtu.be/msyDvZUYtxA?t=6601) Priyanka 自我介绍：在 mental group [?] 担任 principal consultant，日常从事数据工程架构、梳理混乱的数据管道等工作。
- [1:50:31](https://youtu.be/msyDvZUYtxA?t=6631) session 时长约 40 分钟，议程：问题描述、理想架构、open table format、实操构建（build session）、总结（resolution）。
- [1:52:32](https://youtu.be/msyDvZUYtxA?t=6752) 以虚构低成本航空公司 Skyhop Air 为案例，其数据问题对数据工程师来说非常熟悉。
- [1:53:01](https://youtu.be/msyDvZUYtxA?t=6781) 解释 load factor（客座率）：已订座位数与总座位数之比等指标。
- [1:53:23](https://youtu.be/msyDvZUYtxA?t=6803) 问题演示：高管 dashboard 显示 load factor 为 87%，ML 团队算出 82%，AI Assistant 说 91%，数字互相矛盾。
- [1:54:07](https://youtu.be/msyDvZUYtxA?t=6847) 同时安全团队发出告警：乘客护照号完全未脱敏地出现在一个 Spark scratch table 中。
- [1:54:18](https://youtu.be/msyDvZUYtxA?t=6858) 现状：三个不同数字、一次重大 PII 泄漏，没人能说清哪份数据副本是 single source of truth。
- [1:54:43](https://youtu.be/msyDvZUYtxA?t=6883) 角色 Maya：数据工程师，负责 Snowflake 中的核心 booking 表，写了 dynamic masking 和 Row-Level Security，自认策略在 Snowflake 内是完美的。
- [1:54:58](https://youtu.be/msyDvZUYtxA?t=6898) ML 工程师 Arjun 每晚导出一份数据到 Spark scratch table，正是未脱敏护照号泄漏的来源。
- [1:55:28](https://youtu.be/msyDvZUYtxA?t=6928) CISO Leena 需向审计方证明跨所有引擎的乘客 PII 访问情况。
- [1:55:43](https://youtu.be/msyDvZUYtxA?t=6943) Head of Analytics 在推高管可信的新 AI agent，agent 质量取决于它读到的数据副本；没有人是恶意的，大家只是在做本职工作。

![Build a Multi-Engine Stack on a Single Governed Data Copy](images/Day1-流水稿/f186.jpg)

画面 [1:48:24](https://youtu.be/msyDvZUYtxA?t=6504)：Build a Multi-Engine Stack on a Single Governed Data Copy

![Monday, 8:30am at SkyHop Air →](images/Day1-流水稿/f190.jpg)

画面 [1:51:58](https://youtu.be/msyDvZUYtxA?t=6718)：Monday, 8:30am at SkyHop Air →

### Multi-engine mess 的根因

- [1:56:49](https://youtu.be/msyDvZUYtxA?t=7009) 架构展示：每采用一个新计算引擎或用例，就多复制一份同样的 booking 数据。
- [1:57:04](https://youtu.be/msyDvZUYtxA?t=7024) 四份数据副本：Snowflake 副本（有 masking/RLS，Power BI 算出 87%）；lake 副本（仅 bucket 级 IAM，无共享语义层）；Arjun 的 Spark scratch 副本（未脱敏泄漏，算出 82%）；SFTP 每晚导出给合作伙伴（24 小时后过期）。
- [1:58:09](https://youtu.be/msyDvZUYtxA?t=7089) 后果：4 条独立 pipeline、4 份存储、4 套安全模型、一个指标 3 种冲突定义，即 multi-engine mess。
- [1:58:32](https://youtu.be/msyDvZUYtxA?t=7112) 根因是缺乏互操作性：不同计算引擎就地读写同一份数据、无需转换格式或复制的能力。
- [1:59:02](https://youtu.be/msyDvZUYtxA?t=7142) 三大代价：成本高（重复 pipeline 和存储）；治理碎片化（安全规则不随副本传播）；业务上下文脱节（指标定义漂移、AI 与 dashboard 冲突、信任崩塌）。

### 理想架构与三大收益

- [2:00:17](https://youtu.be/msyDvZUYtxA?t=7217) 理想架构：只有一份数据副本，架构适配团队需求而非厂商。
- [2:00:32](https://youtu.be/msyDvZUYtxA?t=7232) 数据可存放在 AWS、Azure 或 GCP 任意位置，以 Apache Iceberg 等 open table format 存储，通过 catalog 管理；Snowflake、Flink、Spark、Databricks 等工具可直接就地读写同一份数据。
- [2:01:06](https://youtu.be/msyDvZUYtxA?t=7266) 中间的'胶水'是业务逻辑与通用元数据治理，使 masking 规则和指标定义随数据传播，无论哪个引擎查询都生效。
- [2:01:34](https://youtu.be/msyDvZUYtxA?t=7294) 三大收益：数据主权无锁定、统一治理防止 PII 泄漏、真正的互操作性——所有引擎基于同一份数据真相。
- [2:02:23](https://youtu.be/msyDvZUYtxA?t=7343) Skyhop 目标架构：booking 表只保留一份，存为 Apache Iceberg V3 表，由一套规则治理。
- [2:02:50](https://youtu.be/msyDvZUYtxA?t=7370) 底层用 Snowflake managed storage for Iceberg：加密、有 failsafe，可通过 Snowpipe streaming 等实时写入。
- [2:03:05](https://youtu.be/msyDvZUYtxA?t=7385) 关键层 Snowflake Horizon Catalog（基于 Apache Polaris 构建）作为单一控制平面：RBAC、row-level access、masking policy、tagging、semantic views 都放在这里。
- [2:03:35](https://youtu.be/msyDvZUYtxA?t=7415) 对 CISO Leena 来说这是一条跨所有引擎的统一审计访问记录。
- [2:03:51](https://youtu.be/msyDvZUYtxA?t=7431) 顶层各用喜爱的工具、不复制一个字节：Maya 用 Snowflake SQL 做 BI；Arjun 通过 PyIceberg、Spark 跑 ML，计算在外部；Trino 等开源客户端可通过 REST API 查询。
- [2:04:28](https://youtu.be/msyDvZUYtxA?t=7468) Raj 的 Cortex agent 可直接读取同一套受治理的 semantic views。
- [2:04:59](https://youtu.be/msyDvZUYtxA?t=7499) 完整架构图：底层存储可以是 Iceberg、Snowflake、Delta 表；上面是 Horizon Catalog（基于 Apache Polaris）和 Horizon Context 两层，统一处理 catalog metadata、安全策略、语义定义。
- [2:05:45](https://youtu.be/msyDvZUYtxA?t=7545) 三大核心成果：完整上下文只捕获一次让 AI 成功；通用治理跨引擎持久生效；就地访问数据消除重复存储和 pipeline 成本。
- [2:06:34](https://youtu.be/msyDvZUYtxA?t=7594) 四个构建块：Snowflake Storage for Apache Iceberg；Horizon Catalog 的通用治理；扩展互操作用例（Iceberg V3 支持半结构化、geo-spatial、CDC）；向任意工具开放共享。

![Interoperability Without Compromise](images/Day1-流水稿/f191.jpg)

画面 [2:04:36](https://youtu.be/msyDvZUYtxA?t=7476)：Interoperability Without Compromise

### Iceberg 与 Iceberg V3

- [2:07:53](https://youtu.be/msyDvZUYtxA?t=7673) 观众问 Iceberg 与直接把 Parquet 放 S3 的区别：只堆 Parquet 没有 ACID 事务、无 schema 演进，多引擎并发读写有损坏数据风险。
- [2:08:37](https://youtu.be/msyDvZUYtxA?t=7717) Iceberg 把 Parquet 包上智能 metadata 和 catalog，让 S3 表现得像真正的数据库表，支持 ACID 和 time travel。
- [2:09:28](https://youtu.be/msyDvZUYtxA?t=7768) V3 升级之一：deletion vectors，行更新/删除快速干净，不再产生大量小 delete 文件。
- [2:09:55](https://youtu.be/msyDvZUYtxA?t=7795) V3 升级之 variant：半结构化 JSON 成为原生一等列类型。
- [2:10:07](https://youtu.be/msyDvZUYtxA?t=7807) V3 升级之 row lineage：每行获得唯一 ID，CDC 场景下跟踪变更简单。
- [2:10:22](https://youtu.be/msyDvZUYtxA?t=7822) V3 升级之 Geospatial Types：原生支持地理空间类型，对航空业尤其重要。
- [2:10:37](https://youtu.be/msyDvZUYtxA?t=7837) Skyhop 把预订数据放进单一 Iceberg V3 表后，Snowflake、Python 脚本和所有 AI agent 都读写同一张表。
- [2:11:15](https://youtu.be/msyDvZUYtxA?t=7875) 自管 Iceberg 需自己设置 external volume、IAM、存储桶和 compaction；Snowflake Storage for Apache Iceberg 提供开放互操作性而无需运维。
- [2:11:30](https://youtu.be/msyDvZUYtxA?t=7890) 演示 SQL：一条 CREATE ICEBERG TABLE，CATALOG 指定 Snowflake、EXTERNAL VOLUME 指定 Snowflake Managed 即可。
- [2:12:16](https://youtu.be/msyDvZUYtxA?t=7936) 水线类比：水线上是透明标准存储定价，水线下的表维护、compaction、failsafe、加密、治理、跨云复制全由 Snowflake 自动处理。
- [2:12:45](https://youtu.be/msyDvZUYtxA?t=7965) TCO 对比：自管 Iceberg（S3、Unity Catalog、AWS S3 Table）还有 storage API 请求、compaction、orphan file、clustering 等隐藏成本。
- [2:13:37](https://youtu.be/msyDvZUYtxA?t=8017) Snowflake 托管 Iceberg 的 TCO 约 $23.3 每 TB 每月，各地区略有差异，基本无运维开销。
- [2:14:39](https://youtu.be/msyDvZUYtxA?t=8079) V3 还带来纳秒级时间戳、column-level default values；启用只需建表时声明 Iceberg version 3，零重构。

### Horizon Catalog：单一控制平面

- [2:15:41](https://youtu.be/msyDvZUYtxA?t=8141) Horizon Catalog 类比图书馆前台：任何引擎取表都经过它，检查身份、角色和策略后才放行。
- [2:16:18](https://youtu.be/msyDvZUYtxA?t=8178) Horizon Catalog 是统一 catalog：跟踪 Snowflake 原生表、Iceberg、Delta 表，可通过 federation 接入 Glue 或 Unity 等外部 catalog。
- [2:16:33](https://youtu.be/msyDvZUYtxA?t=8193) 通过开放的 Iceberg REST 标准对接，外部引擎无需安装任何 Snowflake 专有软件。
- [2:16:53](https://youtu.be/msyDvZUYtxA?t=8213) 解决 Leena 的问题：策略只需定义一次，在所有引擎上一致执行。
- [2:17:08](https://youtu.be/msyDvZUYtxA?t=8228) 集中审计：任何引擎的读写都记录到 access history，稍后在 console 中演示。
- [2:17:23](https://youtu.be/msyDvZUYtxA?t=8243) 零锁定：Horizon Catalog 基于开源 Apache Polaris 构建。
- [2:17:38](https://youtu.be/msyDvZUYtxA?t=8258) Arjun 的 Python 工具请求预订表时，Horizon 应用 Maya 定义的 passport masking 规则，就地拦截。
- [2:18:22](https://youtu.be/msyDvZUYtxA?t=8302) 对外部引擎执行 row access 与 column masking 有两种接入方式，无需改写用户查询。
- [2:18:37](https://youtu.be/msyDvZUYtxA?t=8317) 方式一：Spark（自建或 EMR/Dataproc）使用已 GA、可生产的 Snowflake Connector for Spark。
- [2:18:53](https://youtu.be/msyDvZUYtxA?t=8333) 方式二：Flink、PyIceberg 等通过 Iceberg scan plan API（Iceberg REST），目前 private preview，需客户端支持 Iceberg 1.11 [?]。
- [2:19:23](https://youtu.be/msyDvZUYtxA?t=8363) 两种方式体验无缝：外部引擎本地计算，Horizon 后台自动推断策略，无 query rewrite，不会看到未脱敏数据。

![We will make it real](images/Day1-流水稿/f192.jpg)

画面 [2:06:14](https://youtu.be/msyDvZUYtxA?t=7574)：We will make it real

### 实操演示：角色、策略与访问控制

- [2:20:42](https://youtu.be/msyDvZUYtxA?t=8442) 主持人请 Priyanka 放大屏幕字号与窗口，方便小屏观众观看。
- [2:21:26](https://youtu.be/msyDvZUYtxA?t=8486) 实操演示：创建 persona 角色——Maya 属于 Global Ops，Arjun 属于 ML Engine；Maya 和 Raj 用 Snowflake SQL 查询，Arjun 通过 PyIceberg 访问 Iceberg 表。
- [2:22:04](https://youtu.be/msyDvZUYtxA?t=8524) 演示建库：create database 后 alter 设为 Iceberg catalog，external volume 指向 Snowflake Managed storage，Iceberg 默认版本设为 3。
- [2:23:03](https://youtu.be/msyDvZUYtxA?t=8583) 为 Arjun 创建用户并绑定角色，用 RSA key pair 做认证，供其从外部系统访问。
- [2:23:44](https://youtu.be/msyDvZUYtxA?t=8624) Maya 的日常：基于 booking 表创建 dynamic table（增量刷新，target lag 可设 15 秒到 5 分钟等），并在其上创建 stream 自动捕获变更。
- [2:25:38](https://youtu.be/msyDvZUYtxA?t=8738) 观众再次要求放大字号，主持人建议快捷方式，并请 Priyanka 折叠左侧 Explorer 窗口。
- [2:26:12](https://youtu.be/msyDvZUYtxA?t=8772) 展示 Arjun 的 ML job 代码：通过 Iceberg REST API 连接 booking 表，尝试读取含 passport、email 等 PII 的数据并写回。
- [2:27:01](https://youtu.be/msyDvZUYtxA?t=8821) 实际运行 ML job，连接 Iceberg 表的过程完全无缝。
- [2:27:40](https://youtu.be/msyDvZUYtxA?t=8860) 由于表上定义了 policy，Horizon 拒绝该角色访问原始数据，不会把原始文件交给不受信任的外部引擎。
- [2:27:55](https://youtu.be/msyDvZUYtxA?t=8875) 对不含 PII 的聚合数据（如 total booking）允许正常读取。
- [2:29:13](https://youtu.be/msyDvZUYtxA?t=8953) access history 中，account admin 可看到 Arjun 的读写记录——细节不完整，但足以掌握外部引擎在做什么。
- [2:30:12](https://youtu.be/msyDvZUYtxA?t=9012) 提到 access policy：作为 CISO 的 Leena 需要审批部分策略。
- [2:30:38](https://youtu.be/msyDvZUYtxA?t=9038) 表上需定义 sensitivity，基于敏感度设定 masking policy：符合角色条件可访问，否则所有 PII 列被掩码。
- [2:30:59](https://youtu.be/msyDvZUYtxA?t=9059) 数据保持为 Iceberg 表的好处：无论从哪里使用数据，masking policy 都作用于同一份副本，消费者拿到的就是掩码后的结果。
- [2:31:25](https://youtu.be/msyDvZUYtxA?t=9085) 语义层同样遵循该流程：定义 semantic view 无需另写查询，语义表中还包含额外表支撑维度信息。
- [2:31:55](https://youtu.be/msyDvZUYtxA?t=9115) load factor 在 semantic view 中只定义一次，BI 和 AI assistant 直接查询，结果始终一致。

![Expanded Offering with Open Data Sharing](images/Day1-流水稿/f193.jpg)

画面 [2:20:12](https://youtu.be/msyDvZUYtxA?t=8412)：Expanded Offering with Open Data Sharing

![skyhop_demo](images/Day1-流水稿/f196.jpg)

画面 [2:29:28](https://youtu.be/msyDvZUYtxA?t=8968)：skyhop_demo

### 一周后的成效与总结

- [2:33:41](https://youtu.be/msyDvZUYtxA?t=9221) 一周后回顾：从 4 份 booking 表副本和 4 条 nightly pipeline，减少到一张 Iceberg 表加一条 live stream。
- [2:34:11](https://youtu.be/msyDvZUYtxA?t=9251) 安全策略在 Horizon 中定义一次，Leena 不必再跨 4 个系统拼接审计线索，单条 access history 查询即可。
- [2:34:33](https://youtu.be/msyDvZUYtxA?t=9273) 最大收益是指标定义集中在一处：有了一个受治理的 load factor 口径，且清楚其计算方式。
- [2:34:49](https://youtu.be/msyDvZUYtxA?t=9289) 面向合作伙伴的安全 CSV 流程取消，替换为 live 或 governed open data sharing with zero copies。
- [2:35:04](https://youtu.be/msyDvZUYtxA?t=9304) Arjun 可照常运行原来的 Spark job，无需关心能访问什么。
- [2:35:19](https://youtu.be/msyDvZUYtxA?t=9319) 各角色收获：Maya 得到基于 Snowflake storage 的 Iceberg v3 开放副本，无需管理 bucket 或同步副本；Leena 掩码规则设一次、处处生效且有统一审计；Arjun 保留原工具、被阻止访问原始敏感数据、可读取安全聚合并写回预测；Raz 终于得到可信的 load factor 数字。
- [2:36:12](https://youtu.be/msyDvZUYtxA?t=9372) 总结三点：副本只是表象；开放存储（Iceberg v3）让所有引擎就地使用同一数据，不再重复复制。
- [2:36:33](https://youtu.be/msyDvZUYtxA?t=9393) Catalog 是控制平面：Horizon 决定跨 Snowflake 和所有外部引擎谁能看到什么；策略可由产品负责人团队定义，但定义必须在一处。
- [2:37:01](https://youtu.be/msyDvZUYtxA?t=9421) 口号式总结：govern once，然后 trust your AI——统一规则和定义后，AI 读到的就是与其他人相同的受治理事实。

![Final takeaways: one copy, many engines](images/Day1-流水稿/f199.jpg)

画面 [2:37:54](https://youtu.be/msyDvZUYtxA?t=9474)：Final takeaways: one copy, many engines


## 5. Irfan 分享：用 Iceberg on Snowflake 优化 Lake House 与 TCO

### 概要

Snowflake 解决方案工程师 Irfan Likman 讲解如何用 Snowflake 优化 Lake House 并降低 TCO。核心论点是有限的互操作性是 AI 成功的根本障碍：每复制一份数据会带来成本、治理和语义碎片化三类问题，理想状态是单一受治理副本、策略与语义随数据流动且不锁定单一厂商。

### 开场与核心论点：数据复制的代价

- [2:37:16](https://youtu.be/msyDvZUYtxA?t=9436) Priyanka 给出落地建议：选一个会被 2 个以上引擎使用的 domain，落为 Iceberg v3 表，规则放在 Horizon Catalog，退役所有副本，看单一改动带来的差异。
- [2:40:11](https://youtu.be/msyDvZUYtxA?t=9611) Irfan Likman 自我介绍：Snowflake solutions engineer，入职约三年半，来自悉尼。
- [[2:40:26] 演讲主题：在 agentic 时代如何用 Snowflake 优化 Lake House、降低 TCO、减少 overhead；有限的 interoperability 会限制 AI 的成功。
- [2:41:45](https://youtu.be/msyDvZUYtxA?t=9705) 核心论点：无法就地使用数据就必须移动和复制，而每次复制带来三个问题。
- [2:42:00](https://youtu.be/msyDvZUYtxA?t=9720) 问题一成本：移动数据要为 pipeline、storage、compute 付费，产生多版本数据集，工程时间花在维持一致性上；副本越多、上下文噪声越大，per inference/agent/workflow 的成本越高。
- [2:42:26](https://youtu.be/msyDvZUYtxA?t=9746) 问题二治理：治理模型与单一系统紧耦合，策略不随数据移动，AI/agent 可能访问不该访问的数据——不仅是技术问题更是业务问题。
- [2:42:43](https://youtu.be/msyDvZUYtxA?t=9763) 问题三语义碎片化：如 churn rate 在分析平台与数据湖中定义不同，AI 只能给出低保真度回答。
- [2:43:14](https://youtu.be/msyDvZUYtxA?t=9794) 理想图景：一份受治理的单一数据副本，任何引擎可读写，access 与 semantic context 随数据流动，不锁定单一厂商的解释。

![Final takeaways: one copy, many engines](images/Day1-流水稿/f199.jpg)

画面 [2:37:54](https://youtu.be/msyDvZUYtxA?t=9474)：Final takeaways: one copy, many engines

### 生态投入与 Iceberg 三年时间线

- [2:43:48](https://youtu.be/msyDvZUYtxA?t=9828) Snowflake 认同该愿景，interoperability 需要生态级参与，Snowflake 正跨三个社区投入。
- [2:44:14](https://youtu.be/msyDvZUYtxA?t=9854) 语义层：联合创立 Apache Ozzy（55 家厂商共同参与），目标是让业务逻辑标准化并随数据流动。
- [2:44:31](https://youtu.be/msyDvZUYtxA?t=9871) 治理层：将 Apache Polaris 捐赠给 Apache Software Foundation，是首个捐赠 Iceberg catalog 给 ASF 的厂商。
- [2:44:48](https://youtu.be/msyDvZUYtxA?t=9888) 数据层：在 Apache Iceberg 有 5 名 PMC 成员，80% 的 pull request 由 Snowflake 审阅，并主导 Iceberg V4 提案。
- [2:45:13](https://youtu.be/msyDvZUYtxA?t=9913) Snowflake 愿景是 interoperability without compromise：数据就地访问、单一副本、统一治理跨引擎生效、可移植的语义上下文。
- [2:46:08](https://youtu.be/msyDvZUYtxA?t=9968) 回顾 Iceberg 三年投入时间线，均为已发布（GA）能力而非 roadmap。
- [2:46:23](https://youtu.be/msyDvZUYtxA?t=9983) 2024 年 6 月 Iceberg Tables GA，成为 Snowflake 一等表格式并获完整查询引擎支持。
- [2:46:54](https://youtu.be/msyDvZUYtxA?t=10014) 随后实现 Platform Parity：streams、tasks、dynamic tables 等能力原生作用于 Iceberg 表。
- [2:47:24](https://youtu.be/msyDvZUYtxA?t=10044) Catalog-linked databases GA；Apache Polaris 完整集成进 Snowflake Horizon，实现统一 catalog 与治理。
- [2:47:59](https://youtu.be/msyDvZUYtxA?t=10079) Snowflake 哲学：无论数据是 Snowflake 管理还是外部管理都能高效使用，并刚宣布以类 Iceberg 性能访问 Parquet 文件。

![Interoperability Without Compromise](images/Day1-流水稿/f205.jpg)

画面 [2:45:14](https://youtu.be/msyDvZUYtxA?t=9914)：Interoperability Without Compromise

![Access All Your Data In-Place](images/Day1-流水稿/f207.jpg)

画面 [2:48:02](https://youtu.be/msyDvZUYtxA?t=10082)：Access All Your Data In-Place

### 三种采用路径：Connect / Enhance / Zero Ops

- [2:48:33](https://youtu.be/msyDvZUYtxA?t=10113) 客户希望外部 Iceberg 表有与原生表相同体验：自管理 Iceberg overhead 大，需要存储管理员、成本不可预测、手动加密、自建业务连续性。
- [2:49:18](https://youtu.be/msyDvZUYtxA?t=10158) 从零建一张外部 Iceberg 表需 30 多个步骤；Snowflake 的答案是只需一条命令建表。
- [2:49:38](https://youtu.be/msyDvZUYtxA?t=10178) Snowflake Storage for Apache Iceberg 提供集成弹性、私有连接、原生 fail-safe 恢复，并通过 Horizon Catalog 保持完全互操作。
- [2:50:36](https://youtu.be/msyDvZUYtxA?t=10236) 三种采用路径 Connect / Enhance / Zero Ops：底层引擎不变，区别在于谁管理 catalog 和存储。
- [2:51:07](https://youtu.be/msyDvZUYtxA?t=10267) Connect：外部 catalog + 外部 bucket，即时接入；Enhance：Snowflake Horizon 作 catalog，仍用自己的 bucket。
- [2:51:37](https://youtu.be/msyDvZUYtxA?t=10297) Zero Ops：Snowflake Horizon 作 catalog、Snowflake Managed Iceberg Tables 作存储，降低 overhead 与 TCO。
- [2:52:10](https://youtu.be/msyDvZUYtxA?t=10330) 三种模型都是开放格式；越靠近 Zero Ops 管理越简单，TCO 和 overhead 越低。
- [2:52:26](https://youtu.be/msyDvZUYtxA?t=10346) Zero Ops 是官方推荐默认路径：一条 CREATE ICEBERG TABLE 命令即可，无需存储配置、catalog 设置或 provisioning。
- [2:52:54](https://youtu.be/msyDvZUYtxA?t=10374) Snowflake 后台处理 bucket 管理、provisioning、加密、安全策略、IAM、fail-safe。
- [2:53:04](https://youtu.be/msyDvZUYtxA?t=10384) 通过 Horizon Catalog 自动维护表：不为孤儿文件付费、自动 compaction、可选高级优化。
- [2:53:19](https://youtu.be/msyDvZUYtxA?t=10399) 企业级能力内置：高可用、灾难恢复、跨云复制、高级治理；任何支持 Iceberg REST API 的引擎（如 Spark）都可读写，不被锁定。
- [2:54:00](https://youtu.be/msyDvZUYtxA?t=10440) 对无法迁移数据（安全团队拥有 bucket、数据驻留、合规、既有 IAM 策略）的团队，Enhance 模式是答案：自有 bucket 保持不动，下游不变，Horizon Catalog 接管表操作；初次设置是一次性的。
- [2:55:18](https://youtu.be/msyDvZUYtxA?t=10518) 自管理 Iceberg 的开销：compaction 需调度调优监控、merge 后删除文件堆积拖慢查询、manifest 膨胀。
- [2:55:54](https://youtu.be/msyDvZUYtxA?t=10554) 数据 compaction：合并小 Parquet 文件减少扫描 IO；消除 merge-on-read 累积的 delete 文件。
- [2:56:34](https://youtu.be/msyDvZUYtxA?t=10594) 元数据 compaction 重写 manifest 保持精简，是繁忙表查询性能的隐形杀手。
- [2:56:50](https://youtu.be/msyDvZUYtxA?t=10610) Auto clustering 按查询过滤列重组 Parquet 文件，扫描效率提升约 10 倍；另有 snapshot expiry 等优化，现在也作用于你 bucket 上的 Iceberg 表。

![Snowflake Storage for Apache Iceberg™](images/Day1-流水稿/f209.jpg)

画面 [2:49:32](https://youtu.be/msyDvZUYtxA?t=10172)：Snowflake Storage for Apache Iceberg™

![Always Open. Progressively Simpler.](images/Day1-流水稿/f211.jpg)

画面 [2:50:38](https://youtu.be/msyDvZUYtxA?t=10238)：Always Open. Progressively Simpler.

### Connect 模式与 External Data 演示

- [2:58:00](https://youtu.be/msyDvZUYtxA?t=10680) Connect 模式：自有 catalog（Glue、Unity、Polaris）+ 自有存储，技术基础是 catalog-linked databases，一条 SQL 让 Snowflake 自动发现外部表并作为一等对象访问。
- [2:58:48](https://youtu.be/msyDvZUYtxA?t=10728) Auto-discovery：Spark 在 Glue 中新建表自动出现在 Snowflake，无需手动注册；通过 Iceberg REST catalog 支持完整读写互操作。
- [2:59:07](https://youtu.be/msyDvZUYtxA?t=10747) 可对外部数据应用 Horizon 治理栈：masking policies、row access policies、列级安全；已支持 Glue、Unity Catalog、Apache Polaris、Google Lakehouse、Microsoft OneLake。
- [2:59:37](https://youtu.be/msyDvZUYtxA?t=10777) 演示 Horizon Catalog 新的 External Data 页面：引导 wizard 逐步验证连接，也可用 Cortex 用自然语言描述配置；页面有 connect / manage / monitor 三个标签。
- [3:00:48](https://youtu.be/msyDvZUYtxA?t=10848) 整个过程只需几分钟，连接后 Snowflake 直接呈现 Talk to your data 入口。
- [3:01:00](https://youtu.be/msyDvZUYtxA?t=10860) 连接后可点击 Talk to Your Data，用自然语言对 Glue、Unity 中的数据集提问；输出为纯语言，数据留在原 bucket，无任何数据移动。
- [3:01:56](https://youtu.be/msyDvZUYtxA?t=10916) 核心信息：federate 到任意 catalog，然后直接与它对话，无需数据移动。
- [3:02:17](https://youtu.be/msyDvZUYtxA?t=10937) 三个层级的基础能力一致：Iceberg REST catalog、AI/ML、Credential Vending、Marketplace、Spark jobs 在所有层级都可用。
- [3:02:34](https://youtu.be/msyDvZUYtxA?t=10954) 层级之间的差异体现在流式管道、定时转换、优化功能和运维负担等维度的可用性不同。

![Access All Your Data In-Place](images/Day1-流水稿/f207.jpg)

画面 [2:48:02](https://youtu.be/msyDvZUYtxA?t=10082)：Access All Your Data In-Place

![Snowflake Managed Iceberg on Customer Storage](images/Day1-流水稿/f212.jpg)

画面 [2:54:06](https://youtu.be/msyDvZUYtxA?t=10446)：Snowflake Managed Iceberg on Customer Storage

### 迁移路径与 TCO

- [3:03:06](https://youtu.be/msyDvZUYtxA?t=10986) 无论选哪个层级都不会被锁定，迁移只需一条 SQL 命令。
- [3:03:37](https://youtu.be/msyDvZUYtxA?t=11017) Connect → Enhance：ALTER ICEBERG TABLE ... CONVERT TO MANAGED，近零停机：读取保持活跃、Spark reader 不中断、表名和 snapshot / time travel 历史保留，已 GA。
- [3:04:13](https://youtu.be/msyDvZUYtxA?t=11053) Enhance → Zero Ops：ALTER ICEBERG TABLE ... CONVERT TO SNOWFLAKE STORAGE，数据移动极轻量（只搬文件不扫描），过渡期对两个位置都 vending credentials，读写不中断。
- [3:04:43](https://youtu.be/msyDvZUYtxA?t=11083) 该设计消除 Big Bang 迁移风险：可从 Connect 起步验证，按自己的节奏逐步迁移。
- [3:05:10](https://youtu.be/msyDvZUYtxA?t=11110) 5 万张 Iceberg 表也一样，每张表一条命令，可脚本化；Zero Ops on Snowflake Storage 是市场上 TCO 最低的选项。
- [3:05:45](https://youtu.be/msyDvZUYtxA?t=11145) TCO 差异来自 CSP 收取的基础设施成本项；Zero Ops 对齐原生表体验，这些成本不用付。
- [3:06:12](https://youtu.be/msyDvZUYtxA?t=11172) Zero Ops 下 storage requests 为零、无 orphan files、compaction 免费（compaction 仅在 Snowflake 引擎写入时打包，外部引擎写入会收费）。
- [3:06:46](https://youtu.be/msyDvZUYtxA?t=11206) 数字结论：Zero Ops 比其他方案便宜约 25–30%，且没有 bucket 要管理，运维最简单。

![MIGRATION PATHS & TCO](images/Day1-流水稿/f213.jpg)

画面 [3:03:18](https://youtu.be/msyDvZUYtxA?t=10998)：MIGRATION PATHS & TCO

### 选型建议、落地计划与 Demo

- [3:07:41](https://youtu.be/msyDvZUYtxA?t=11261) 最终建议：数据已在外部 catalog 就从 Connect 起步；出于合规或组织原因需自管 bucket 时转到 Enhance，前期一次性投入换取持续运维节省。
- [3:08:29](https://youtu.be/msyDvZUYtxA?t=11309) 新建项目默认建议从 Zero Ops 起步：使用最简单、TCO 最优，Spark 用户仍可通过 Iceberg REST catalog 读写。
- [3:08:46](https://youtu.be/msyDvZUYtxA?t=11326) 三种模式都是 Iceberg，完全可移植、开放、无锁定，是可自由选择的光谱；迁移只需一条 SQL。
- [3:09:02](https://youtu.be/msyDvZUYtxA?t=11342) Snowflake 的职责是在每一步降低运维负担，按用户的时间线给出更低开销、更好性能、更低成本的路径。
- [3:09:37](https://youtu.be/msyDvZUYtxA?t=11377) 五个选型问题：谁负责表维护？是否多引擎写入同一张表？访问策略是否需在所有引擎生效？是否需要跨区域 DR？数据是否必须留在自己的 bucket？
- [3:10:08](https://youtu.be/msyDvZUYtxA?t=11408) 可自行验证 TCO：在同一账户对两种模式跑相同负载对比，用 storage account usage views、maintenance compute、query attribution/contribution、budget 与 cost insights 做度量。
- [3:10:55](https://youtu.be/msyDvZUYtxA?t=11455) 三周计划：Week 1 用 Connect 连接现有 catalog 零数据移动验证性能；Week 2-3 转 Enhance，挑几张繁忙表转 managed，对比维护成本与查询时间；之后新负载用 Zero Ops，看每月每 TB 总成本和节省的运维小时。
- [3:11:41](https://youtu.be/msyDvZUYtxA?t=11501) 每一步都是一条 SQL，表始终保持开放（Iceberg），可随时回退或进入下一步。
- [3:11:49](https://youtu.be/msyDvZUYtxA?t=11509) 播放 Demo 视频：创建 Snowflake Managed Iceberg Table，经 Horizon Catalog 联邦，Snowflake 与 Databricks Spark 两个引擎都能读写。
- [3:12:26](https://youtu.be/msyDvZUYtxA?t=11546) Demo 细节：零设置，一条 CREATE ICEBERG TABLE，external volume 为 Snowflake managed、catalog 为 Snowflake；插入数据后确认行已写入。
- [3:13:08](https://youtu.be/msyDvZUYtxA?t=11588) 切到 Databricks 环境，连接 catalog-linked database，select * 可查到刚从 Snowflake 插入的行。
- [3:13:53](https://youtu.be/msyDvZUYtxA?t=11633) 反向验证：从 Databricks 向 Horizon Catalog 中的表写入，操作成功后再查询确认该行存在。
- [3:14:21](https://youtu.be/msyDvZUYtxA?t=11661) 约五分钟即可建好 Managed Iceberg Tables 并通过 Horizon Catalog 分发，可推广到生态内任何引擎；全程无需管理任何基础设施。

![Demo: Zero-ops sneak peek!](images/Day1-流水稿/f216.jpg)

画面 [3:11:50](https://youtu.be/msyDvZUYtxA?t=11510)：Demo: Zero-ops sneak peek!

![Summit 2026 demo.sql](images/Day1-流水稿/f217.jpg)

画面 [3:12:24](https://youtu.be/msyDvZUYtxA?t=11544)：Summit 2026 demo.sql

![Demo: Zero-ops sneak peek!](images/Day1-流水稿/f218.jpg)

画面 [3:14:22](https://youtu.be/msyDvZUYtxA?t=11662)：Demo: Zero-ops sneak peek!


## 6. Noah 分享：Horizon Context 打通语义与元数据

### 概要

Snowflake 的 Noah（加入约两年半）接棒讲解 Horizon Context、Ontology 与 Cortex Sense 三大主题。核心问题是企业中上下文散落在数据库、BI 工具、代码和人脑中，元数据本身不够且彼此割裂；Horizon Context 通过收集、丰富、消费三阶段解决，Horizon Catalog 已内置 Universal Search、RBAC、lineage、data quality 等能力。

### 背景：企业 AI 的上下文难题与 Horizon 概览

- [3:19:51](https://youtu.be/msyDvZUYtxA?t=11991) 会前调研：24% 观众认为内容极其相关、可立即应用，多数人认为比较相关。
- [3:20:40](https://youtu.be/msyDvZUYtxA?t=12040) Noah 接棒，接下来约 45 分钟讲 Horizon Context、Ontology 和 Cortex Sense，目标是帮助从数据中获得 AI 价值。
- [3:21:08](https://youtu.be/msyDvZUYtxA?t=12068) 在数据上部署 AI 的目标很简单：提问并得到可信的答案，但在大型复杂企业中很难直接做到。
- [3:21:34](https://youtu.be/msyDvZUYtxA?t=12094) 三大障碍：上下文散落（数据库、数仓、云存储、代码、BI dashboard、人脑）；元数据本身不够、需大量手工加工；上下文彼此割裂。
- [3:22:24](https://youtu.be/msyDvZUYtxA?t=12144) Horizon Catalog 是一个总括性概念，包含 Universal Search、RBAC、lineage、data quality 等能力，较新的还有 semantic views，并支持外部元数据与外部 agent/compute（呼应 Irfan 的演示）。
- [3:23:23](https://youtu.be/msyDvZUYtxA?t=12203) Horizon Context 三个阶段：collection（从 Power BI、Tableau、Salesforce、Workday、SAP、数据库及 Snowflake 自身的表/列描述收集）、enrichment（lineage、表热度、semantic views、business ontology）、消费（Snowflake CoCo [?]、AI assistants、Cortex Agents、BI 工具）。

![AI struggles with enterprise context](images/Day1-流水稿/f228.jpg)

画面 [3:21:38](https://youtu.be/msyDvZUYtxA?t=12098)：AI struggles with enterprise context

### Metadata Connectors 与端到端 Lineage 演示

- [3:25:02](https://youtu.be/msyDvZUYtxA?t=12302) metadata connectors 可从 PostgreSQL、SQL Server 及 Power BI、Tableau 等外部系统抓取信息，用于追溯数据质量问题的源头、了解 BI 工具的消费情况。
- [3:25:50](https://youtu.be/msyDvZUYtxA?t=12350) metadata connectors 每天扫描一次外部系统的 schema、依赖和使用权，带入 Snowflake 以理解数据的端到端影响。
- [3:26:05](https://youtu.be/msyDvZUYtxA?t=12365) metadata connections 通过 service account 连接外部系统，Snowflake 界面中新增 metadata connections tab，可添加 Power BI、Tableau、Postgres 等连接并带入 lineage。
- [3:26:42](https://youtu.be/msyDvZUYtxA?t=12402) 若没有现成 connector，可用 external lineage 能力自行推送 lineage 到 Snowflake，兼容 Open Lineage API 规范。
- [3:27:04](https://youtu.be/msyDvZUYtxA?t=12424) Universal Search 已改版，可搜索整个数据资产，包括来自 metadata connectors 的外部资产。
- [3:27:42](https://youtu.be/msyDvZUYtxA?t=12462) popularity score 按使用频次排序，如某数据集近 30 天被查询 99 次，帮助确认找的是正确的表。
- [3:28:08](https://youtu.be/msyDvZUYtxA?t=12488) 可通过 tags 标记 certification status、分配 domains，均为 Horizon 默认体验的一部分。
- [3:28:17](https://youtu.be/msyDvZUYtxA?t=12497) Semantic View Autopilot：可上传 Power BI 或 Tableau 报表，自动帮助生成 Semantic View。
- [3:29:02](https://youtu.be/msyDvZUYtxA?t=12542) 演示实际 lineage 视图：从左侧 Postgres 实例 → Snowflake commerce 数据库中的表 → 一路流向 Power BI、Tableau 等平台；metadata connectors 目前处于 public preview。
- [3:29:46](https://youtu.be/msyDvZUYtxA?t=12586) Cortex Code 现在会使用已创建的 semantic views 以保证数字正确。
- [3:30:04](https://youtu.be/msyDvZUYtxA?t=12604) Snowflake CoWork 本就绑定 semantic view 和 Cortex Search，新增 Agent Routing（co-work profiles）能力，可将问题路由到正确的 agent。

![Metadata Connectors](images/Day1-流水稿/f233.jpg)

画面 [3:26:02](https://youtu.be/msyDvZUYtxA?t=12362)：Metadata Connectors

![Collect: leverage built-in connectors to ingest metadata & logs](images/Day1-流水稿/f234.jpg)

画面 [3:26:06](https://youtu.be/msyDvZUYtxA?t=12366)：Collect: leverage built-in connectors to ingest metadata & logs

![End-to-end Lineage](images/Day1-流水稿/f240.jpg)

画面 [3:29:12](https://youtu.be/msyDvZUYtxA?t=12552)：End-to-end Lineage

### Business Ontology：业务语义映射层

- [3:30:41](https://youtu.be/msyDvZUYtxA?t=12641) 进入 Business Ontology：从数据的存储方式转向数据的意义与业务概念及其关联。
- [3:31:36](https://youtu.be/msyDvZUYtxA?t=12696) agent 需要理解业务关系才能整合表格数据；agent 越多结果越不一致，业务变更时也需更新大量表，Business Ontology 用于解决这些问题。
- [3:32:28](https://youtu.be/msyDvZUYtxA?t=12748) 可定义 customer、order、product、contract 等术语及其关系来建模业务，如订单与产品贡献 net revenue。
- [3:32:57](https://youtu.be/msyDvZUYtxA?t=12777) 数据模型仍是最重要的基础：把数据引入并用 semantic view 定义好通用语义，Business Ontology 是最后的映射层，帮助 agent 找到已有数据。
- [3:34:00](https://youtu.be/msyDvZUYtxA?t=12840) 演示 Business Ontology 在 Snowflake 中的界面：可按 domain（域）组织，如 supplier domain（地址适用于供应商、供应商提供零件）与 flights domain 分属不同域，domain 概念用于描述业务的不同部分并关联回数据。
- [3:34:40](https://youtu.be/msyDvZUYtxA?t=12880) 入门方式是右上角的 Generate Ontology 按钮，会打开 Cortex Code 帮助 bootstrap Ontology，可上传已有业务资料并对话式生成。
- [3:35:06](https://youtu.be/msyDvZUYtxA?t=12906) 以 gross margin 为例：点击节点弹出右侧 flyout，类似 glossary，含术语、描述、类型（metric）、所属域（retail sales）及同义词。
- [3:35:35](https://youtu.be/msyDvZUYtxA?t=12935) 最重要的是 representations（表示）：gross margin 定义在 Retail Inventory Semantic View 中（total gross margin）；agent 通过 ontology 理解业务含义，并从 semantic view 取得工程团队定义的可信指标，保证全员使用同一套数字。
- [3:36:15](https://youtu.be/msyDvZUYtxA?t=12975) 起步建议：从已有知识开始，可上传 markdown、业务 glossary、spreadsheet 或文档，再 review 其中的 concepts、synonyms 和 relationships；务必让懂业务的业务人员参与建模业务术语和关系。
- [3:36:49](https://youtu.be/msyDvZUYtxA?t=13009) 可复用已有的 semantic views，Cortex Code 能读取企业已构建的 semantic views 并复用其中已精心维护的定义。
- [3:37:05](https://youtu.be/msyDvZUYtxA?t=13025) 用 AI 生成初稿后，一定要引入领域专家（domain experts）来补充和改进。
- [3:37:25](https://youtu.be/msyDvZUYtxA?t=13045) Business Ontology 角色小结：提供业务概念与定义、概念间的有意义关系、连接不同表示（同一指标可能分布在多个 domain），让人和 agent 都能使用这些定义。
- [3:38:21](https://youtu.be/msyDvZUYtxA?t=13101) 支持 steward review and approval，由业务人员审核批准以确保 ontology 正确；同时为 analytics 和 AI 提供上下文，兼具业务 glossary 和 AI 问答支撑两种用途。
- [3:38:50](https://youtu.be/msyDvZUYtxA?t=13130) 重要边界：Business Ontology 不是图数据库、MDM（Master Data Management）或正式 ontology inference engine 的替代品，也不替代 Semantic Views 或查询引擎，其作用是增强现有数据资产。

![Enrich: cross-platform lineage, popularity, and semantic model understanding](images/Day1-流水稿/f237.jpg)

画面 [3:28:04](https://youtu.be/msyDvZUYtxA?t=12484)：Enrich: cross-platform lineage, popularity, and semantic model understanding

![From how data is stored to what it means](images/Day1-流水稿/f244.jpg)

画面 [3:31:34](https://youtu.be/msyDvZUYtxA?t=12694)：From how data is stored to what it means

![As AI moves from answers to actions, business rules must be explicit](images/Day1-流水稿/f246.jpg)

画面 [3:31:50](https://youtu.be/msyDvZUYtxA?t=12710)：As AI moves from answers to actions, business rules must be explicit

![Business Ontology provides shared business meaning across agents and data models](images/Day1-流水稿/f250.jpg)

画面 [3:32:46](https://youtu.be/msyDvZUYtxA?t=12766)：Business Ontology provides shared business meaning across agents and data models

![Business Ontology](images/Day1-流水稿/f256.jpg)

画面 [3:34:20](https://youtu.be/msyDvZUYtxA?t=12860)：Business Ontology

![Business Ontology’s role](images/Day1-流水稿/f270.jpg)

画面 [3:38:22](https://youtu.be/msyDvZUYtxA?t=13102)：Business Ontology’s role

### Cortex Sense：隐式理解全量上下文

- [3:39:25](https://youtu.be/msyDvZUYtxA?t=13165) 进入 Cortex Sense：Snowflake 内置的新产品，作为 managed runtime 对 Snowflake 中的全部信息建立索引以提供可用的上下文。
- [3:39:48](https://youtu.be/msyDvZUYtxA?t=13188) Cortex Sense 能力：live connectors 持续获取新上下文（来自 transformation 工具、BI 工具及账户内的一切活动）。
- [3:40:11](https://youtu.be/msyDvZUYtxA?t=13211) 叠加结构化知识：Semantic View 中的内容（尤其 lineage、query patterns）以及 schema 级定义的 metadata。
- [3:40:28](https://youtu.be/msyDvZUYtxA?t=13228) 也支持非结构化知识，如上传描述业务和数据平台的 wiki；通过 agentic search，在内部 benchmark 上将 agent 在文档上的准确率从 5% 提升到 67%。
- [3:40:48](https://youtu.be/msyDvZUYtxA?t=13248) 非结构化知识检索依托 Cortex Search（Snowflake 的非结构化数据检索引擎）作为关键组件。
- [3:41:00](https://youtu.be/msyDvZUYtxA?t=13260) 还可通过 MCP 接入 SharePoint、Drive 等外部信息源，并支持上传 wiki 和文档，目标是把尽可能多的知识汇入 Cortex Sense 建立索引，供 agent 提问时使用。
- [3:41:34](https://youtu.be/msyDvZUYtxA?t=13294) 业务逻辑部分：Snowflake 内已构建较完善的 ontology 产品，业务术语可版本控制并关联到数据，这些业务逻辑同样供 Cortex Sense 使用。
- [3:42:01](https://youtu.be/msyDvZUYtxA?t=13321) Semantic Views 需要大量人工维护，很难覆盖账户中全部数据；Cortex Sense 的作用就是补上这些缺口。
- [3:42:17](https://youtu.be/msyDvZUYtxA?t=13337) Cortex Sense 收集各类信号建立索引后，向 Cortex Code 提问时能更快定位业务中相关数据的位置。
- [3:42:58](https://youtu.be/msyDvZUYtxA?t=13378) 目标一：理解数据含义，如用户问 ACV、NRR 等业务缩写指标时，能结合表 metadata、wiki 文档等推断定义，并对应到 semantic view、metric 定义和表。
- [3:43:29](https://youtu.be/msyDvZUYtxA?t=13409) 还能从查询行为推断 grain、keys 和 trusted filters，例如某列总以特定方式被过滤，则推断其为业务中的可信过滤器。
- [3:44:18](https://youtu.be/msyDvZUYtxA?t=13458) 目标二：理解业务如何连接，包括客户、产品、账户等数据间的关系、跨系统识别同一客户、使用的 keys 和 joins。
- [3:44:39](https://youtu.be/msyDvZUYtxA?t=13479) 目标三：理解工作如何开展，如可复用的 playbooks、多步流程，此时上传 wiki 类文档很有价值。
- [3:45:08](https://youtu.be/msyDvZUYtxA?t=13508) Horizon 可索引并看到账户中的一切并提供基于角色的访问控制，Cortex Sense 则把上下文范围扩展到 Horizon 中全部内容，而不限于 Semantic Views 和 Ontology。
- [3:45:38](https://youtu.be/msyDvZUYtxA?t=13538) 实际机制：agent 提问时优先使用 Horizon Context 中已显式编排（curated）的内容；若找不到（如未定义 NRR），则回退到 Cortex Sense，基于数据使用方式推断最可能的正确答案。

![Business Ontology's role](images/Day1-流水稿/f265.jpg)

画面 [3:37:24](https://youtu.be/msyDvZUYtxA?t=13044)：Business Ontology's role

![Business Ontology](images/Day1-流水稿/f269.jpg)

画面 [3:38:02](https://youtu.be/msyDvZUYtxA?t=13082)：Business Ontology

![Layered context scales better](images/Day1-流水稿/f274.jpg)

画面 [3:41:58](https://youtu.be/msyDvZUYtxA?t=13318)：Layered context scales better

![Cortex Sense learns your entire business](images/Day1-流水稿/f275.jpg)

画面 [3:42:40](https://youtu.be/msyDvZUYtxA?t=13360)：Cortex Sense learns your entire business

### 基准测试、落地建议与安全

- [3:46:37](https://youtu.be/msyDvZUYtxA?t=13597) Snowflake 内部基准测试：在难题（开放性强、LLM 难理解的问题）上对比三种方案。
- [3:47:13](https://youtu.be/msyDvZUYtxA?t=13633) 内部基准对比：外部编码 agent（无 semantic model）约 24% 准确率，CoWork 无语义模型约 50%（约翻倍），加上 Cortex Sense 后达到 83% 准确率。
- [3:47:47](https://youtu.be/msyDvZUYtxA?t=13667) 平均成本对比：外部编码 agent 约 $1.76 每 prompt，Cortex Code + CoWork 约 $0.49；加 Cortex Sense 后成本略升，因为输入更多上下文 tokens，但换来接近翻倍的准确率，整体成本与延迟更低。
- [3:48:27](https://youtu.be/msyDvZUYtxA?t=13707) 外部 agent 昂贵的原因是每次都要重新探索（show databases、schemas、tables、describe 等）；Cortex Code + Cortex Sense 通过底层 Horizon APIs 直接定位目标表并利用查询元数据生成查询，更快得到答案。
- [3:49:23](https://youtu.be/msyDvZUYtxA?t=13763) Cortex Sense Runtime 开箱即用：只需开启并选择范围，无需为所有内容手工构建大量 semantic views。
- [3:49:59](https://youtu.be/msyDvZUYtxA?t=13799) 总结上下文层次：不做额外数据 curation 时用 Cortex Sense 隐式理解业务；跨域建立共享语义并映射业务概念到指标定义时用 Business Ontology；让业务含义可查询时构建 semantic views——在 APJ 客户中 semantic views 是投入最多的，供 BI 和 AI 系统一致使用。
- [3:51:12](https://youtu.be/msyDvZUYtxA?t=13872) 建议会后从 Semantic Views 入手，再沿栈向上扩展其他 Horizon Context 能力。
- [3:51:25](https://youtu.be/msyDvZUYtxA?t=13885) 要让 agent 有一致的行为方式就构建 skills；Snowflake 内已有 skills catalog，可上传并分享 skills，把一致动作打包进 agent workflows。
- [3:51:55](https://youtu.be/msyDvZUYtxA?t=13915) 可信数据与 AI 基础是 Snowflake Horizon catalog，覆盖 Snowflake 内外的数据及元数据，是让数据 AI ready 的基石。
- [3:52:29](https://youtu.be/msyDvZUYtxA?t=13949) 推荐关注 Snowflake Horizon 的 data quality 与 sensitive data protection，为引入的外部数据度量质量、应用策略；AI 时代还可启用 AI security 与 guardrail 防止数据被恶意外泄，如 AI identity、agent identity、restricted session scope。
- [3:53:23](https://youtu.be/msyDvZUYtxA?t=14003) Noah 结束分享，总结 Business Ontology、Cortex Sense 与 Horizon Catalog。
- [3:54:12](https://youtu.be/msyDvZUYtxA?t=14052) 建议用 Semantic Views 的 curation 过程来指导下一步引入什么上下文；把 agent 开放给他人使用后，观察 Cortex Code、Snowflake CoWork 的提问日志，了解用户查询什么、用了什么上下文，以此确定优先级。
- [3:54:43](https://youtu.be/msyDvZUYtxA?t=14083) 如果 agent 把大量时间花在 orchestration（到处找东西），说明需要补充上下文、改进描述或调整 orchestration instructions，形成持续改进的循环。

![How context layers work together for AI](images/Day1-流水稿/f278.jpg)

画面 [3:49:48](https://youtu.be/msyDvZUYtxA?t=13788)：How context layers work together for AI

![How context layers work together for AI](images/Day1-流水稿/f281.jpg)

画面 [3:51:18](https://youtu.be/msyDvZUYtxA?t=13878)：How context layers work together for AI

### Q&A 与收尾

- [3:55:40](https://youtu.be/msyDvZUYtxA?t=14140) 观众 Jess 问 Business Ontology 能否基于现有 Snowflake 对象自动生成：回答是可以快速起步，用 Cortex Code 配合 Snowsight 的 Generate Ontology 按钮，基于平台已有内容迭代生成，不会成为巨大的新工程。
- [3:56:24](https://youtu.be/msyDvZUYtxA?t=14184) 观众问如何构建 Cortex agents：Cortex Code 内有 Agent Studio skill（/Agent Studio），也可以在 Workspaces 里 Add → Agents 手工构建，还可以把 agent 定义纳入源代码管理、以基础设施即代码方式发布；未来 Business Ontology 上线后可把 ontology 加到 agent。
- [3:57:30](https://youtu.be/msyDvZUYtxA?t=14250) 观众 Sujan 问没有 semantic view 时的流程：若未启用 Cortex Sense，agent 直接回答找不到信息；若启用，Cortex Sense 作为兜底（catch-all），用隐式理解的上下文回答，形成分层（tiered）结构。
- [3:58:18](https://youtu.be/msyDvZUYtxA?t=14298) 关于从其他工具（如开源 cube [?]）导入 ontology 文件：ontology builder 顶部的下拉按钮可上传部分主流开放 ontology 标准文件；也可把描述文档交给 Cortex Code 让其提取概念生成 ontology，共两条路径。
- [3:59:32](https://youtu.be/msyDvZUYtxA?t=14372) 澄清之前关于 agent 的问题：观众 Murti 的意思可能是指如何连接（connecting to）已有 agent，如 synthesizer agent。
- [3:59:53](https://youtu.be/msyDvZUYtxA?t=14393) 关于外部 agent 调用 Cortex agent：若 synthesizer agent 在 Snowflake 外部，可通过 REST API 或 MCP 集成，构建 Snowflake MCP server，让外部 agent 访问 Cortex Sense、Business Ontology 和 semantic views，这是外部集成的最佳方式。
- [4:00:28](https://youtu.be/msyDvZUYtxA?t=14428) Snowflake 内部已有原生的'synthesizer agent'：co-work profiles / agent routing，可定义 profile、orchestration instructions 并挂载多个 sub-agents。
- [4:01:14](https://youtu.be/msyDvZUYtxA?t=14474) 主持人请 Noah 在会后留在 Q&A 区继续回答观众问题，Noah 答应。
- [4:01:33](https://youtu.be/msyDvZUYtxA?t=14493) 主持人发起新一轮 poll：一是评估本场次技术难度（太基础/刚好/偏难但有价值/太难 level 300），二是会后行动（自己账号试用功能、hands-on lab 或 quickstart、找 Snowflake 聊用例、明天再来）。
- [4:02:47](https://youtu.be/msyDvZUYtxA?t=14567) 本次 Dev Days 提供翻译服务：隐藏字幕中可开启翻译，用母语阅读字幕；另有来自印尼、韩国等 APJ 各地的专家，可用本地语言提问并获得本地语言回答。
- [4:03:48](https://youtu.be/msyDvZUYtxA?t=14628) 主持人邀请下一位讲者 Alex 上台，回顾上午内容涵盖 Horizon、Ontology、Hybrid Tables 等新发布。


## 7. Alex 上手实验：在 Snowflake 构建全栈应用

### 概要

主持人先公布场次 poll 结果（难度反馈正态分布、多数人想自己试用或参加 hands-on lab），随后 Alex（资深解决方案工程师）带领观众做 hands-on lab：在 Snowflake 上构建包含数据层、中间层、前端的全栈应用并在其上应用 AI。实验前提包括通过 Resources 标签页链接注册 AI-enabled 试用账号，并获取账号标识符和登录名。

### 开场与实验介绍

- [4:04:36](https://youtu.be/msyDvZUYtxA?t=14676) 场次 poll 共收到 344 份回复；约一半观众认为难度'刚好'，另一半认为'偏难但有价值'，呈正态分布
- [4:05:19](https://youtu.be/msyDvZUYtxA?t=14719) 主持人提示：觉得太基础的可以后续几天再评估，觉得太难的可以借助 quickstart guides，链接都在下方，卡住可联系团队
- [4:05:35](https://youtu.be/msyDvZUYtxA?t=14735) 会后行动 poll 结果：多数人选择在自己的 Snowflake 账号试用功能，其次是参加 hands-on lab / quickstart
- [4:05:54](https://youtu.be/msyDvZUYtxA?t=14754) 接下来立即进行 virtual hands-on lab；有 105 人表示明天还会回来参加
- [4:06:26](https://youtu.be/msyDvZUYtxA?t=14786) Alex 开始实验：将共享整个桌面，因为会在多个工具间切换；本次构建包含 data layer、middle layer、front end 的全栈应用，并在其上应用 AI
- [4:07:04](https://youtu.be/msyDvZUYtxA?t=14824) 部分环节需要粘贴 prompt，整个流程可能要 10 分钟左右；跟不上可参考 Resources 标签页中的 lab guide
- [4:07:19](https://youtu.be/msyDvZUYtxA?t=14839) Alex 自我介绍：senior solution engineer，常驻 Perth（西澳）；Ivan 和 Alham Shah 在后台支持，问题可通过 Q&A 提交
- [4:07:58](https://youtu.be/msyDvZUYtxA?t=14878) 会议录像几天内会分享；提供多语言字幕转写，音频有问题可刷新浏览器
- [4:08:16](https://youtu.be/msyDvZUYtxA?t=14896) 建议使用 Resources 标签页中的链接注册 Snowflake 试用账号——该链接创建的是 AI-enabled trial account；直接 Google 搜到的试用账号不一定有全部 AI 功能
- [4:08:55](https://youtu.be/msyDvZUYtxA?t=14935) 使用已有账号的话，实验部分环节可能需要 ACCOUNTADMIN 权限，因此建议用试用账号
- [4:09:07](https://youtu.be/msyDvZUYtxA?t=14947) 实验前需准备账号信息：打开 Snowflake，点左下角自己的名字，选择 Connect a tool to Snowflake，可查看 account identifier 和 login name
- [4:10:09](https://youtu.be/msyDvZUYtxA?t=15009) 实验分三节：环境搭建并探索数据、构建可下钻透视的 dashboard、构建 workflow（标记客户、分配动作、跟踪）把洞察变成行动
- [4:10:39](https://youtu.be/msyDvZUYtxA?t=15039) 第三节需要 AI-enabled 账号：在应用内构建 Cortex agent 回答问题；整个全栈应用只用约三到四个 prompt 搭建
- [4:11:08](https://youtu.be/msyDvZUYtxA?t=15068) 不手工搭建基础设施，全部使用 Snowflake 的应用服务功能：tables、semantic views、Tasks、MCP Servers 等
- [4:11:12](https://youtu.be/msyDvZUYtxA?t=15072) 采用 intent driven development（意图驱动开发）：不精确告诉 AI 怎么做，而是给出结果、目标和准则，只验证软件是否符合意图
- [4:11:46](https://youtu.be/msyDvZUYtxA?t=15106) 多人运行同一 prompt 结果可能略有差异（如按钮位置不同），但最终目标一致；持久的 intent 是决策的稳定参照
- [4:12:13](https://youtu.be/msyDvZUYtxA?t=15133) 本次将学到：构建交互式应用、无需管理凭证、支持 shared state 与 approvals、把操作型数据写回 Snowflake、用 Dynamic Tables 承载告警逻辑使应用保持轻量
- [4:12:28](https://youtu.be/msyDvZUYtxA?t=15148) 嵌入 Cortex agent 并将其工具以 MCP 暴露，实现 agentic automation，让 agent 能代表用户处理 workflow；整个实验约 45 分钟

![Build Full-Stack Apps with Snowflake App Runtime](images/Day1-流水稿/f323.jpg)

画面 [4:09:50](https://youtu.be/msyDvZUYtxA?t=14990)：Build Full-Stack Apps with Snowflake App Runtime

![What You'll Learn](images/Day1-流水稿/f325.jpg)

画面 [4:12:50](https://youtu.be/msyDvZUYtxA?t=15170)：What You'll Learn

### 环境搭建与数据准备

- [4:13:04](https://youtu.be/msyDvZUYtxA?t=15184) 打开 Resources 标签页中的 lab guide 进入 quickstart：build full-stack apps with Snowflake Runtime；也可 Google 搜索该标题找到
- [4:13:15](https://youtu.be/msyDvZUYtxA?t=15195) quickstart 页面顶部有 GitHub repo 链接，第一节概述介绍了 IDD 和要构建的内容
- [4:13:29](https://youtu.be/msyDvZUYtxA?t=15209) 需要的工具有：Cortex Code Desktop、Cortex Code CLI、Snowflake CLI、Node.js 和 NPM，需在本机安装
- [4:14:10](https://youtu.be/msyDvZUYtxA?t=15250) Snowflake 新增 CoCo 入口，提供类似桌面环境，可直接在控制台粘贴并操作 GitHub repo；Alex 建议今天不要用它，留待以后尝试，本次全部本地运行
- [4:14:47](https://youtu.be/msyDvZUYtxA?t=15287) lab guide 包含安装脚本和验证工具的步骤
- [4:15:10](https://youtu.be/msyDvZUYtxA?t=15310) Alex 演示用 snow --version、node --version、cortex 等命令验证工具已安装（如 Snowflake CLI 版本 3.26/3.27），lab 页面上可复制这些检查命令
- [4:15:42](https://youtu.be/msyDvZUYtxA?t=15342) 从 quickstart 页面复制链接 git clone 仓库并进入文件夹，仓库很轻量，包含所有 setup 脚本；因为 lab 分三个迭代阶段，可随时用 git diff 查看差异
- [4:16:28](https://youtu.be/msyDvZUYtxA?t=15388) 用 Snowflake CLI 添加连接：粘贴 account identifier 和 login name，创建名为 quickstart 的 connection
- [4:17:06](https://youtu.be/msyDvZUYtxA?t=15426) 用 snow connection test 测试连接，会跳转到浏览器完成身份认证（Alex 已配置 key pair），显示身份已确认并传播到 Snowflake；若无 warehouse 可能报错，属正常，稍后脚本会创建 warehouse
- [4:17:44](https://youtu.be/msyDvZUYtxA?t=15464) 连接信息存储在本机的 connections.toml 文件中，可手动编辑账号等字段，但 connection 名称必须保持为 quickstart 以配合 lab
- [4:18:32](https://youtu.be/msyDvZUYtxA?t=15512) 运行 Script 1 setup 脚本：创建数据库（如 TPC 相关）、warehouse，并通过 --connection quickstart 指定连接；可配置多个连接对应多个账号并复用
- [4:19:18](https://youtu.be/msyDvZUYtxA?t=15558) 继续运行第二、第三个脚本（可一次粘贴全部三条），创建用户并授予权限（grant ownership），全部执行成功；建议在后面 prompt 运行的间隙浏览本地文件夹中的脚本
- [4:19:51](https://youtu.be/msyDvZUYtxA?t=15591) setup 脚本建好的数据是构建应用的基础；真实场景中数据本来就有，可能只需创建一些角色
- [4:20:07](https://youtu.be/msyDvZUYtxA?t=15607) 脚本创建 warehouse、数据库和角色，使用会自动挂起的 Gen 1 standard warehouse，并建了 churn metrics、churn trends 等小表
- [4:20:34](https://youtu.be/msyDvZUYtxA?t=15634) 用 snow sql 通过 quickstart 连接执行 select 验证数据：应看到 30,000 行 churn metrics 和 12 行 churn trends；查询结果显示一致，数据来自 2000 年代早期的旧数据集
- [4:21:22](https://youtu.be/msyDvZUYtxA?t=15682) 从 git 的 iteration one 分支创建自己的 my app 分支；其中包含 agents.md，告诉 Cortex Code 使用名为 quickstart 的 connection 和对应角色
- [4:21:45](https://youtu.be/msyDvZUYtxA?t=15705) 如果重命名了 connection，必须同步修改 agents.md 等文件，所以连接名务必保持为 quickstart
- [4:22:25](https://youtu.be/msyDvZUYtxA?t=15745) 设置环境变量：有 direnv 的话可直接运行，否则在终端执行第二行的 set-a source .env 类命令（Alex 用的是第二种）
- [4:22:44](https://youtu.be/msyDvZUYtxA?t=15764) 设置环境变量后再跑 snow connection test，无需指定连接名即自动使用 quickstart；角色从之前的 accountadmin/compute wh 变为 setup 脚本创建的角色和 warehouse
- [4:23:30](https://youtu.be/msyDvZUYtxA?t=15810) 也可以把这些配置写进 ~/.snowflake 隐藏文件夹下的 connections.toml，让脚本每次自动切换，避免反复设置
- [4:23:51](https://youtu.be/msyDvZUYtxA?t=15831) 该连接和角色不含 secrets，环境变量被 gitignore 排除，可放心使用

![Build Full-Stack Apps with Snowflake App Runtime](images/Day1-流水稿/f327.jpg)

画面 [4:13:04](https://youtu.be/msyDvZUYtxA?t=15184)：Build Full-Stack Apps with Snowflake App Runtime

![Overview](images/Day1-流水稿/f328.jpg)

画面 [4:13:14](https://youtu.be/msyDvZUYtxA?t=15194)：Overview

![After setup, you work as the dedicated SFQUICKSTART_CHURNGUARD_ROLE.](images/Day1-流水稿/f333.jpg)

画面 [4:14:06](https://youtu.be/msyDvZUYtxA?t=15246)：After setup, you work as the dedicated SFQUICKSTART_CHURNGUARD_ROLE.

![Environment Setup](images/Day1-流水稿/f336.jpg)

画面 [4:14:50](https://youtu.be/msyDvZUYtxA?t=15290)：Environment Setup

![Clone the Repository](images/Day1-流水稿/f343.jpg)

画面 [4:16:20](https://youtu.be/msyDvZUYtxA?t=15380)：Clone the Repository

![Add a Snowflake CLI Connection](images/Day1-流水稿/f346.jpg)

画面 [4:16:40](https://youtu.be/msyDvZUYtxA?t=15400)：Add a Snowflake CLI Connection

![Run the Setup Scripts](images/Day1-流水稿/f352.jpg)

画面 [4:17:44](https://youtu.be/msyDvZUYtxA?t=15464)：Run the Setup Scripts

![Check the tables:](images/Day1-流水稿/f364.jpg)

画面 [4:20:34](https://youtu.be/msyDvZUYtxA?t=15634)：Check the tables:

### Iteration 1：构建 Dashboard

- [4:24:00](https://youtu.be/msyDvZUYtxA?t=15840) 切换到 Cortex Code Desktop，添加本地项目（clone 下来的文件夹），并确认信任该文件夹的作者，作为后续工作的上下文
- [4:24:29](https://youtu.be/msyDvZUYtxA?t=15869) 在 Cortex Code 中可设置审批模式：custom（按配置）、auto（preview 模式，需确认次数大大减少）或 bypass approvals；实验中可用 auto，生产环境慎用 bypass
- [4:25:03](https://youtu.be/msyDvZUYtxA?t=15903) 在 Cortex Code 里通过 Manage Snowflake Connection 切换到 quickstart 连接，切换后需重新登录
- [4:25:27](https://youtu.be/msyDvZUYtxA?t=15927) 截图来自较旧版本，最新版 Cortex Code 中连接管理入口在左下角；切换后账号为 quickstart，角色和 warehouse（默认 checkout warehouse）也已对应设置
- [4:25:59](https://youtu.be/msyDvZUYtxA?t=15959) Cortex Code 会在本地生成应用（存在 churn guard 目录），每个 iteration 分支只叠加 prompts 和脚本，因此每次 merge 只改应用目录内的文件，可避免冲突
- [4:26:34](https://youtu.be/msyDvZUYtxA?t=15994) 粘贴 prompt 后不一定自动带上 skill；输入 / 可查看并选择可用 skills，这里选择 Snowflake Apps skill
- [4:27:09](https://youtu.be/msyDvZUYtxA?t=16029) 采用 intent-driven development：prompt 中描述目标（构建名为 churnguard 的 dashboard）、UI 要求（蓝灰配色）、约束和输出形式
- [4:27:29](https://youtu.be/msyDvZUYtxA?t=16049) Cortex Code 会先读取 Snowflake Apps skill 的指令，了解如何构建应用、常用命令和操作方式；Snowflake 提供一系列 skills 解释不同任务
- [4:27:51](https://youtu.be/msyDvZUYtxA?t=16071) 执行时会弹出审批提示（如检查 CLI），可选择 always allow 免得反复点确认；实验中这么做，生产环境可能不允许
- [4:28:10](https://youtu.be/msyDvZUYtxA?t=16090) 执行某些命令（如 CLI、connection list）时还会出现额外的审批提示
- [4:28:28](https://youtu.be/msyDvZUYtxA?t=16108) 可点击查看 Cortex Code 执行的每一步细节，包括它运行了哪些查询（如 application services 相关的 select），便于跟踪它在做什么
- [4:28:42](https://youtu.be/msyDvZUYtxA?t=16122) App Runtime 支持多种应用形式：除 Streamlit 外还可用 Node 构建，Alex 个人认为 Node 应用比 Streamlit 更美观
- [4:29:00](https://youtu.be/msyDvZUYtxA?t=16140) 演示中会先 dry run manifest 生成；可看到 Cortex Code 在迭代中自我对话、自我怀疑并验证（如确认早期方向变更是否正确）
- [4:29:35](https://youtu.be/msyDvZUYtxA?t=16175) 通过终端输出可确认运行细节：使用 quickstart 角色、snow setup 命令，应用名为 Churnguard，schema 为 Public
- [4:30:03](https://youtu.be/msyDvZUYtxA?t=16203) 按 app.yaml 所写，它会加载 skill 内的 design guide；可指定用蓝灰配色等，也可上传网站 CSS 文件让其沿用字体和颜色
- [4:30:29](https://youtu.be/msyDvZUYtxA?t=16229) 还可以把设计规范做成自定义 skill（包含字体、字号、颜色列表），随时输入 / 调用自定义或 Snowflake 官方 skills
- [4:31:13](https://youtu.be/msyDvZUYtxA?t=16273) 真实场景建议先用 plan mode：它会返回完整的执行计划清单，可与他人核对后再确认构建，避免直接 build 后再修改、浪费 tokens 和费用
- [4:32:16](https://youtu.be/msyDvZUYtxA?t=16336) 主题应用后开始构建组件；与 Streamlit 应用在 Snowflake 内查看不同，Node 应用产出的是一个 endpoint service，需先对该 endpoint 认证后再访问
- [4:32:50](https://youtu.be/msyDvZUYtxA?t=16370) 可在 Cortex Code Desktop 中查看生成的文件（如 hero.tsx），悬停即可看到各文件内容；界面还包含 file explorer、agentic browser、playground、内置终端和 Git 变更视图
- [4:33:31](https://youtu.be/msyDvZUYtxA?t=16411) 运行过程中可随时追加 follow-up 指令：可选择等当前任务结束后执行，或再次点击打断（interrupt）agent
- [4:33:56](https://youtu.be/msyDvZUYtxA?t=16436) 模型选择模式：auto 自动为任务匹配合适模型；AutoIntelligent 偏好最强模型，auto-efficient 偏好更便宜的模型以平衡成本
- [4:34:31](https://youtu.be/msyDvZUYtxA?t=16471) 还可设置 effort：强模型配合 low effort 即可快速完成简单任务，弱模型则需更多引导和迭代，核心是平衡成本

![Run the Setup Scripts](images/Day1-流水稿/f360.jpg)

画面 [4:19:48](https://youtu.be/msyDvZUYtxA?t=15588)：Run the Setup Scripts

![What each one does:](images/Day1-流水稿/f361.jpg)

画面 [4:20:10](https://youtu.be/msyDvZUYtxA?t=15610)：What each one does:

![Prepare Your Working Directory](images/Day1-流水稿/f365.jpg)

画面 [4:20:54](https://youtu.be/msyDvZUYtxA?t=15654)：Prepare Your Working Directory

![Environment Setup](images/Day1-流水稿/f368.jpg)

画面 [4:22:08](https://youtu.be/msyDvZUYtxA?t=15728)：Environment Setup

![Iteration 1: Build the Data Explorer](images/Day1-流水稿/f381.jpg)

画面 [4:26:00](https://youtu.be/msyDvZUYtxA?t=15960)：Iteration 1: Build the Data Explorer

![The Prompt](images/Day1-流水稿/f383.jpg)

画面 [4:26:22](https://youtu.be/msyDvZUYtxA?t=15982)：The Prompt

### 自动测试与首次部署

- [4:35:21](https://youtu.be/msyDvZUYtxA?t=16521) 构建完成后 agent 自动进入测试：sleep 几秒后测试，重启 dev server（复用 NPM 本地运行，因此需要安装 Node），本地端口为 3100
- [4:36:23](https://youtu.be/msyDvZUYtxA?t=16583) 重启后应用不随 OAuth 启动，需重新登录；登录凭据传给本地安装的 Node driver，由其完成登录
- [4:36:55](https://youtu.be/msyDvZUYtxA?t=16615) 测试结果：全部三个 API 路由均返回真实数据
- [4:37:09](https://youtu.be/msyDvZUYtxA?t=16629) 测试方式包括自动截图：agent 在本地执行应用、浏览页面并点击按钮验证功能，事后可查看截图作为验证依据
- [4:38:05](https://youtu.be/msyDvZUYtxA?t=16685) agent（CoCo）会在内置的 agentic browser 中自动浏览、滚动、点击并测试 filters，全程无需人操作，同时自动截图作为验证依据
- [4:38:20](https://youtu.be/msyDvZUYtxA?t=16700) 因屏幕放大，agent 误以为是在移动端设备上运行并据此测试；在正常分辨率屏幕上不会出现该问题
- [4:38:48](https://youtu.be/msyDvZUYtxA?t=16728) 所有测试均在本地机器上运行，通过 OAuth 连接到 Snowflake，AI 参与测试但执行发生在本地
- [4:39:10](https://youtu.be/msyDvZUYtxA?t=16750) 测试通过后 agent 会部署到 Snowflake 的 compute pool，并可根据用户量（如 1 到 100,000 用户）设置 scale up / scale down
- [4:39:32](https://youtu.be/msyDvZUYtxA?t=16772) agent 通过截图发现移动端 bug（flex basis 设置问题导致页面空白），并尝试自行修复
- [4:39:55](https://youtu.be/msyDvZUYtxA?t=16795) 部署后应用会获得 App.Snowflake.com 的 endpoint，可直接在浏览器中访问
- [4:40:13](https://youtu.be/msyDvZUYtxA?t=16813) 整个构建、测试、部署流程耗时较长，Alex 再次提醒观众耐心完成 prerequisites 和安装步骤
- [4:40:37](https://youtu.be/msyDvZUYtxA?t=16837) 若测试失败（如移动端布局问题），agent 会根据给定的设计要求自行修复，因为需求中已明确'想要的样子'
- [4:40:59](https://youtu.be/msyDvZUYtxA?t=16859) skill 设置了显式确认的停止点：未经用户明确同意不得部署；用户回复 deploy now 后 agent 才运行 snow deploy
- [4:41:16](https://youtu.be/msyDvZUYtxA?t=16876) 部署推送到 Snowflake 需要几分钟，之后会创建 endpoint service，可在 Chrome 中直接访问
- [4:41:34](https://youtu.be/msyDvZUYtxA?t=16894) Alex 表示要重新开始演示一遍流程
- [4:42:06](https://youtu.be/msyDvZUYtxA?t=16926) 部署时代码上传到 Snowflake，创建 artifact repository 后运行构建（npm install），约需一分钟左右
- [4:42:18](https://youtu.be/msyDvZUYtxA?t=16938) 构建完成后，之前在 agentic browser 中 localhost 运行的 dashboard 将原生运行在 Snowflake 上
- [4:42:33](https://youtu.be/msyDvZUYtxA?t=16953) Alex 回顾整个流程：除了开头给出 intent 和 guardrails（在 prompt 中），他几乎只点了 allow、allow、allow
- [4:42:43](https://youtu.be/msyDvZUYtxA?t=16963) 回顾 prompt 结构：goal 一句话描述目标，requirements 说明要做什么，UI 描述外观感受（现代卡片式布局、蓝灰配色、响应式网格、数据密集但不杂乱），而非指定具体组件
- [4:43:33](https://youtu.be/msyDvZUYtxA?t=17013) 生成的应用会与演示版本相似但不会完全相同，观众自己构建的也会如此
- [4:44:17](https://youtu.be/msyDvZUYtxA?t=17057) 部署流程：构建产物进入 artifact repository 后可部署多个实例，随后创建 endpoint service
- [4:44:39](https://youtu.be/msyDvZUYtxA?t=17079) agent 检查 deployed service 状态确认已部署，并会等待约 30 秒验证服务确实在运行
- [4:44:55](https://youtu.be/msyDvZUYtxA?t=17095) 完成后 agent 会回报 endpoint 链接，可点击在外部浏览器打开或复制
- [4:45:08](https://youtu.be/msyDvZUYtxA?t=17108) Alex 总结：传统方式构建这样的应用要很久，本次从 prompt 到部署完成约 30 分钟
- [4:45:30](https://youtu.be/msyDvZUYtxA?t=17130) Alex 复制 endpoint 链接并在外部 Chrome 中打开部署好的 dashboard，最快约 10 分钟可完成（本次因浏览器缩放等问题多花了几分钟）
- [4:46:07](https://youtu.be/msyDvZUYtxA?t=17167) Dashboard 展示 30,000 条客户记录和收入数据，可切换 segment 风险视图、筛选 customer work list，列表随筛选联动更新
- [4:46:37](https://youtu.be/msyDvZUYtxA?t=17197) agent 会检查日志确认服务正常，但不会替你确认 credentials
- [4:46:54](https://youtu.be/msyDvZUYtxA?t=17214) 生成的应用支持 dark mode / light mode 切换（跟随系统），并标注数据来源
- [4:46:59](https://youtu.be/msyDvZUYtxA?t=17219) 重新部署时 URL 保持不变，服务原地升级（upgrade in place），无需更换链接，也可另配友好域名
- [4:47:15](https://youtu.be/msyDvZUYtxA?t=17235) 可本地测试；app.yaml 中包含文件说明、auto suspend 等设置详情
- [4:47:34](https://youtu.be/msyDvZUYtxA?t=17254) 演示 git commit 保存当前成果以便后续合并；agent 报告应用已完成、已部署、正在运行，并说明页面内容、数字定义和检查项

### Iteration 2：Retention Workflow

- [4:48:12](https://youtu.be/msyDvZUYtxA?t=17292) 重新运行 grants 脚本（含一个 alert），并创建 actions table、dynamic table 和 notifications table 等表
- [4:48:42](https://youtu.be/msyDvZUYtxA?t=17322) 确认 Action Summary Dynamic Table 已创建，alert 通知会从这里产生
- [4:49:09](https://youtu.be/msyDvZUYtxA?t=17349) Phase 2 的目标不是新建应用，而是在已构建的 ChurnGuard 上添加 retention workflow 能力：对洞察采取行动、标记客户、分配任务、跟踪解决
- [4:49:19](https://youtu.be/msyDvZUYtxA?t=17359) 新功能需写入 Snowflake 表（dynamic table + alert），需求包括每个客户一个 open action、带 badge 的 action board 和 KPI 等，并给出架构、UI 和输出约束的要求
- [4:49:47](https://youtu.be/msyDvZUYtxA?t=17387) Agent 会先检查已存在的对象和 alert 状态，确认之前脚本创建的表是否可用
- [4:49:56](https://youtu.be/msyDvZUYtxA?t=17396) Agent 需要额外细节时会读取仓库中的 md 文件（如 retention workflow 的 .md）并检查文件内容
- [4:50:11](https://youtu.be/msyDvZUYtxA?t=17411) Agent 先构建 Actions.ts 等前端页面，然后先在本地写 server 端代码、本地测试，测试通过后再推送更新
- [4:50:38](https://youtu.be/msyDvZUYtxA?t=17438) 更新不会从头重来，只是增量升级；现有 dashboard 仍在运行（目前无顶部 tab 菜单，只有 dashboard）
- [4:50:57](https://youtu.be/msyDvZUYtxA?t=17457) 新增 KPI cards、action summary、notifications 等内容后重新部署；app.yaml 不变，因为通过同一连接访问新表
- [4:51:01](https://youtu.be/msyDvZUYtxA?t=17461) 应用在同一 URL 原地升级，完成后刷新页面即可看到新功能
- [4:51:31](https://youtu.be/msyDvZUYtxA?t=17491) Cortex Code 会展示所有改动的文件，可逐个浏览查看发生了什么变化
- [4:51:44](https://youtu.be/msyDvZUYtxA?t=17504) 再次提醒审批模式：bypass 会自动批准所有操作，适合演示但不适合生产，因为它可能执行删表等危险操作；可配置自定义审批行为
- [4:52:09](https://youtu.be/msyDvZUYtxA?t=17529) 即使设置全部自动批准，也可以拦截被定义为危险的操作（如 delete、drop、remove），这些操作仍会弹出审批
- [4:52:25](https://youtu.be/msyDvZUYtxA?t=17545) Cortex Code 继续构建 UI 层，包括 escalation notifications 弹窗和 flag 列，用于标记高风险客户
- [4:52:43](https://youtu.be/msyDvZUYtxA?t=17563) 演示当前应用：点击用户只能看到表格信息，不能执行任何操作，只适合展示、不适合在工作流中执行动作
- [4:53:15](https://youtu.be/msyDvZUYtxA?t=17595) 第二轮构建会比第一轮快很多，因为不需要重复所有配置；目标是找到高风险客户并标记
- [4:53:35](https://youtu.be/msyDvZUYtxA?t=17615) 生成的结果与 guide 中的示例相似但并不完全相同：因为 prompt 只要求找一个好看的可视化，AI 自行选择了不同类型的图表，不同用户会看到不同结果
- [4:58:12](https://youtu.be/msyDvZUYtxA?t=17892) 演示结果验证：Action Board、dynamic table、escalation alerts、notifications 都已生成，agent 对每个页面截图
- [4:58:40](https://youtu.be/msyDvZUYtxA?t=17920) 截图可能遮挡页面上的按钮，这与浏览器内缩放有关；主持人因超宽屏放大到约 200%，小屏幕上操作会更困难
- [4:59:43](https://youtu.be/msyDvZUYtxA?t=17983) 重新部署时 agent 不再询问确认：因为指令中写明重新部署到同一 application service URL，被视为明确授权
- [5:00:05](https://youtu.be/msyDvZUYtxA?t=18005) agent 也做了些生成式 AI 常见的顺带改动，例如创建了两个额外 section，不一定都是需要的
- [5:00:17](https://youtu.be/msyDvZUYtxA?t=18017) agent 询问是否删除测试用的 action 数据，主持人选择保留并继续 redeploy，部署约需一分钟
- [5:02:23](https://youtu.be/msyDvZUYtxA?t=18143) version 2 构建并发布完成，刷新后 Action Board 上线，可查看 escalation alert 和 open actions，并把 action 从 in progress 推进到下一阶段直至完成
- [5:03:03](https://youtu.be/msyDvZUYtxA?t=18183) dashboard 客户列表新增 flag 选项：可创建 action 并指派给 Alex（如处理 offer），dynamic table 触发后立即出现新的 escalation alert 和 open action

### Iteration 3 与收尾答疑

- [4:54:10](https://youtu.be/msyDvZUYtxA?t=17650) 由于时间关系，iteration three 不会在直播中演示，观众可以自行继续：主要是添加 MCP、按提示词让 Cortex Code 执行
- [4:54:28](https://youtu.be/msyDvZUYtxA?t=17668) Iteration three 会添加 custom tool 查看动作、semantic view 支持自然语言查询，与 Noah 讲的 ontology 思路类似，由 playbook 决定做什么
- [4:55:03](https://youtu.be/msyDvZUYtxA?t=17703) Iteration three 的步骤：合并、重跑 grants、创建 playbook，然后在 Agent Studio 中构建 agent（之前说三个 prompt，实际 section three 有两个 prompt，共四个）
- [4:55:39](https://youtu.be/msyDvZUYtxA?t=17739) 第一个 prompt 的内容：构建 semantic view 以便查询数据，创建 agent，把 Cortex Analyst 作为工具与 semantic view 对话，可创建图表、部署并注册基于存储过程的动作工具，然后测试 agent
- [4:56:00](https://youtu.be/msyDvZUYtxA?t=17760) 第二个 prompt 的内容：把 agent 添加到应用中，创建到 agent REST API 的 API route，加入会话线程的 chat drawer、entry points 建议问题和 agent 建议动作列表
- [4:56:27](https://youtu.be/msyDvZUYtxA?t=17787) 最终效果是 action board 页面，可以审批 agent 推荐的动作
- [4:56:35](https://youtu.be/msyDvZUYtxA?t=17795) 最终应用不只是聊天机器人式的 agent，而是会主动给出推荐动作、自行测试并截图验证
- [4:57:07](https://youtu.be/msyDvZUYtxA?t=17827) 由于时间关系 section three 不会在直播中完成，观众可自行运行：例如问 high risk for retention 相关问题，agent 会生成带标签的图表并给出观察和操作步骤
- [4:57:21](https://youtu.be/msyDvZUYtxA?t=17841) 应用还带 MCP server，可以在应用内执行操作，也可以从 CLI 调用这些工具
- [4:57:46](https://youtu.be/msyDvZUYtxA?t=17866) 排障技巧：出错时把报错粘贴给 Cortex Code，问 what's wrong and how do I fix it，能解决大部分问题
- [5:01:38](https://youtu.be/msyDvZUYtxA?t=18098) section 3 建议观众自行按 quickstart 完成；完成后可用一条命令清理实验环境中的全部资源
- [5:03:29](https://youtu.be/msyDvZUYtxA?t=18209) 下一步（section 3）是加入 AI agent，可对数据进行提问；Alex 演示结束，随后现场回答观众问题


## 8. Veenu 分享开场：构建开放可互操作的 Lake House

### 概要

Day 1 最后一场：主持人 Farhan 先做会务提醒（直播翻译、录播与知识包、出席证书、后续两天议程），随后由 APJ 高级架构师 Veenu 开讲如何构建开放、可互操作并交付 AI 价值的 lake house。

### 开场与活动说明

- [5:04:42](https://youtu.be/msyDvZUYtxA?t=18282) 这是 Day 1 的最后一场，Dev Days APAC 共三天，请观众继续参加明后两天的场次；poll 显示 115 人表示明天会继续参加。
- [5:05:02](https://youtu.be/msyDvZUYtxA?t=18302) 主持人 Farhan Chaudhry 自我介绍为 Snowflake evangelist，观众可通过任何 presenter 获取帮助。
- [5:05:29](https://youtu.be/msyDvZUYtxA?t=18329) 直播提供实时翻译：可在 Zoom 的 closed captions 中开启翻译；有印尼、菲律宾、韩国等地专家在线，可用本地语言提问。
- [5:06:26](https://youtu.be/msyDvZUYtxA?t=18386) Alex 的 hands-on lab 如未在直播内完成，可按自己的节奏在 Cortex Code 中继续 quickstart。
- [5:06:45](https://youtu.be/msyDvZUYtxA?t=18405) 本场为直播非录播；录像周四提供，三天录像整理成 knowledge pack 发到观众邮箱；观看任意五场可获得出席证书。
- [5:07:24](https://youtu.be/msyDvZUYtxA?t=18444) Day 1 主题为现代化数据栈，最后一场是 lake house 与互操作性；明后两天主题为 Getting your data AI ready 和构建企业级 AI agents。

### 讲者介绍与为什么需要 Lake House

- [5:07:45](https://youtu.be/msyDvZUYtxA?t=18465) 讲者 Veenu 来自 field engineering 团队，是互操作性方面的专家；Snowflake APJ 高级架构师，约 15 年数据领域经验。
- [5:09:07](https://youtu.be/msyDvZUYtxA?t=18547) 本场主题：不仅讲 lake house，还要让 lake house 开放且可互操作（open and interoperable）；欢迎在聊天窗口提问，结尾统一回答。
- [5:09:59](https://youtu.be/msyDvZUYtxA?t=18599) 背景：企业数据分散在多个平台、团队和工具中，即使是开放表格式，要让 AI 从中产出价值仍有挑战。
- [5:10:49](https://youtu.be/msyDvZUYtxA?t=18649) 免责声明：内容展示产品路线图，不构成对功能发布日期的承诺，细节以官方文档为准。
- [5:11:13](https://youtu.be/msyDvZUYtxA?t=18673) 议程：为什么企业转向开放 lake house；Snowflake 如何落地开放存储；Iceberg 数据的读、写和管理实操；Horizon Catalog 统一治理层；现场 demo 展示互操作性。
- [5:12:06](https://youtu.be/msyDvZUYtxA?t=18726) Data Lake 成本低、灵活、支持开放格式，但持续堆积后会退化为难以使用、性能不稳定的 data swamp。
- [5:12:42](https://youtu.be/msyDvZUYtxA?t=18762) Data Warehouse 可靠、快速、SQL 友好，但传统厂商多数把数据锁定在专有格式中；Lake house 核心动机是兼得两者优点。
- [5:13:47](https://youtu.be/msyDvZUYtxA?t=18827) 引用 CEO Sridhar：互操作性不再是可选项，而是必需项。
- [5:14:16](https://youtu.be/msyDvZUYtxA?t=18856) 痛点一 lock-in：专有格式，连接外部数据集受限；痛点二多平台共存：各有一份数据副本和治理规则，AI 得到不同答案。
- [5:15:04](https://youtu.be/msyDvZUYtxA?t=18904) 痛点三多云与模型复杂性：跨多云、不同 AI 模型提供商，一处失败整个生产系统可能宕机；痛点四 compute mismatch：批处理引擎无法应对 AI agent 的大量查询且成本失控。
- [5:16:22](https://youtu.be/msyDvZUYtxA?t=18982) 举例：问'上季度营收'得到两个不同答案——不是数据或 AI 问题，而是 data foundation 问题。

![Unlock the Full Potential of Your Data and AI with a Truly Open, Interoperable Lakehouse](images/Day1-流水稿/f454.jpg)

画面 [5:08:10](https://youtu.be/msyDvZUYtxA?t=18490)：Unlock the Full Potential of Your Data and AI with a Truly Open, Interoperable Lakehouse

![Enterprise AI Needs a Connected Foundation](images/Day1-流水稿/f466.jpg)

画面 [5:14:18](https://youtu.be/msyDvZUYtxA?t=18858)：Enterprise AI Needs a Connected Foundation

### 可互操作数据基础与开放生态

- [5:16:41](https://youtu.be/msyDvZUYtxA?t=19001) 要点一：access data in place，只保留一份弹性、可共享、优化的数据副本，停止到处复制。
- [5:17:03](https://youtu.be/msyDvZUYtxA?t=19023) 要点二：universal governance layer，用一个 catalog 治理所有表；要点三：Capture the Complete Context，业务含义只定义一次。
- [5:17:29](https://youtu.be/msyDvZUYtxA?t=19049) 存储层采用 Iceberg 开放表格式，数据可放在 Snowflake 存储或客户自有存储中；外部数据集可直接读取，无需复制进 Snowflake。
- [5:18:49](https://youtu.be/msyDvZUYtxA?t=19129) universal governance 由 Snowflake Horizon Catalog 实现，解决互操作性、context、治理与安全。
- [5:19:02](https://youtu.be/msyDvZUYtxA?t=19142) 任何遵循 Iceberg Rest Catalog spec [?] 的工具（如 Flink、Spark、Snowflake）都可对这些表进行读写。
- [5:19:34](https://youtu.be/msyDvZUYtxA?t=19174) 开放是根基：Iceberg 是开源表格式，Horizon Catalog 建立在开源 catalog Polaris 之上；互操作性需要整个生态共同参与，Snowflake 在每一层都支持开源技术栈。
- [5:20:44](https://youtu.be/msyDvZUYtxA?t=19244) 各层的开源参与：Iceberg 有 5 名 PMC 核心委员；Polaris 捐赠给 Apache 成为 ASF 顶级项目；语义层是 Apache Uzi，有 1 名常任 PMC 委员；Spark 是最大的社区。
- [5:21:29](https://youtu.be/msyDvZUYtxA?t=19289) 互操作逐层说明：云上支持 AWS、Azure、Google；catalog 层 Polaris 已集成进 Horizon Catalog；格式层支持 Iceberg、Delta、Hive、Parquet；工具层自由选择 dbt、Spark、Python、Jupyter 等。
- [5:22:15](https://youtu.be/msyDvZUYtxA?t=19335) 语义层 Apache Uzi 原则是业务定义只保留一份；模型层不锁定，可用 OpenAI、Meta、DeepSeek 或 Snowflake 自有模型。
- [5:23:04](https://youtu.be/msyDvZUYtxA?t=19384) 开放历程关键节点：2024 年 6 月 Apache Iceberg 在 Snowflake GA；一个月后将 Polaris 捐赠给 Apache。
- [5:23:25](https://youtu.be/msyDvZUYtxA?t=19405) 2026 年 2 月 [?] 将 Apache Polaris 集成进 Horizon Catalog；同年 6 月支持 Iceberg V3 spec 并开放 Snowflake 存储 [?]。
- [5:24:04](https://youtu.be/msyDvZUYtxA?t=19444) Snowflake 上使用 Iceberg 的差异化可概括为 easy、connected、trusted。
- [5:24:17](https://youtu.be/msyDvZUYtxA?t=19457) easy：无需管理集群、调优文件大小、调度 compaction，全部自动处理，流量翻倍（如黑五）也能自动扩容。
- [5:24:58](https://youtu.be/msyDvZUYtxA?t=19498) connected：数据以开放 Iceberg 格式存储，任何遵循 spec 的引擎都可读写。
- [5:25:16](https://youtu.be/msyDvZUYtxA?t=19516) trusted：面向受治理工作负载构建，masking policies、访问控制、lineage 等策略无论用 Snowflake 计算还是外部引擎访问都全程生效。

![Enterprise AI Needs a Connected Foundation](images/Day1-流水稿/f471.jpg)

画面 [5:16:00](https://youtu.be/msyDvZUYtxA?t=18960)：Enterprise AI Needs a Connected Foundation

![Build An Interoperable Data Foundation](images/Day1-流水稿/f474.jpg)

画面 [5:16:38](https://youtu.be/msyDvZUYtxA?t=18998)：Build An Interoperable Data Foundation

![Build An Interoperable Data Foundation](images/Day1-流水稿/f480.jpg)

画面 [5:18:38](https://youtu.be/msyDvZUYtxA?t=19118)：Build An Interoperable Data Foundation

![Interoperability Without Compromise](images/Day1-流水稿/f482.jpg)

画面 [5:19:50](https://youtu.be/msyDvZUYtxA?t=19190)：Interoperability Without Compromise

![Snowflake + Open Source Ecosystem](images/Day1-流水稿/f484.jpg)

画面 [5:23:42](https://youtu.be/msyDvZUYtxA?t=19422)：Snowflake + Open Source Ecosystem

### Connect/Create/Consume 三阶段架构

- [5:25:45](https://youtu.be/msyDvZUYtxA?t=19545) 数据与 AI 旅程分三个阶段：Connect/Collect、Create、Consume。
- [5:26:32](https://youtu.be/msyDvZUYtxA?t=19592) 贯穿全程的两条横向能力：Interoperate（每阶段数据都是开放格式）与 Control（一套安全治理覆盖所有阶段），全部位于 Snowflake Trust Boundary 内，跨阶段移动数据不破坏安全治理。
- [5:26:59](https://youtu.be/msyDvZUYtxA?t=19619) Connect 阶段原则："Connect when you can and move when you must"，首选就地访问数据所在位置。
- [5:27:14](https://youtu.be/msyDvZUYtxA?t=19634) 就地接入手段：zero-copy 共享、Snowflake Marketplace、catalog federation，或 Cortex AI Gateway [?]。
- [5:27:48](https://youtu.be/msyDvZUYtxA?t=19668) 数据非开放表格式时再落地：可用 Polaris [?]、Openflow、data streams、Snowpipe、pipe streaming 等工具。
- [5:28:19](https://youtu.be/msyDvZUYtxA?t=19699) 计算层无需运维：Adaptive Compute 自动伸缩，交互式计算支撑亚秒级延迟仪表盘，也可用 Python 或 Spark 风格编码。
- [5:29:09](https://youtu.be/msyDvZUYtxA?t=19749) 任何支持 Iceberg REST spec [?] 的工具（Spark、Flink、Databricks、Trino）均可读写，且都在 Trust Boundary 内、治理全程生效。
- [5:29:47](https://youtu.be/msyDvZUYtxA?t=19787) Catalog Linked Database (CLD)：解决已有 Iceberg 数据由其他 catalog 管理的问题，无需复制数据到 Snowflake。
- [5:30:18](https://youtu.be/msyDvZUYtxA?t=19818) CLD 一次性设置后充当双向镜像：源端增删改自动同步到 Snowflake，Snowflake 上的修改在源系统同样可见；创建只需一小段代码。
- [5:31:21](https://youtu.be/msyDvZUYtxA?t=19881) 接入全景：Snowflake 管理的 Iceberg 可通过 SQL、Snowpark、Spark 访问；非 Snowflake 管理的用 CLD；Hive、Parquet 可用 Delta Direct、Parquet Direct 就地查询无需复制。
- [5:32:26](https://youtu.be/msyDvZUYtxA?t=19946) Create 阶段遵循 Data Lakehouse Lifecycle（medallion 架构）：数据从 raw 到 silver 再到 gold 层。
- [5:32:53](https://youtu.be/msyDvZUYtxA?t=19973) 管道工具用你顺手即可：dynamic table 用一条 select query 定义管道、免除编排负担 [?]；声明式可用 dynamic table、DBT、dbt 项目；命令式可用 SQL、Python、Java、Scala、Spark、Stored Procedures、Streams、Tasks、DataFrame、Spark Job。
- [5:34:11](https://youtu.be/msyDvZUYtxA?t=20051) 无论声明式还是命令式，开发体验一致：包管理、编排、数据质量、可观测性与 CI/CD 支持。
- [5:34:44](https://youtu.be/msyDvZUYtxA?t=20084) WAP (Write-Audit-Publish)：相当于数据的 pull request，新数据先落入分支，经检查审批后才进入最终表，此功能即将更新 [?]。
- [5:35:30](https://youtu.be/msyDvZUYtxA?t=20130) Autonomous Pipeline Repair：AI agent 自动发现损坏的管道并建议修复，人工审批即可（human-in-the-loop）。
- [5:35:52](https://youtu.be/msyDvZUYtxA?t=20152) Consume 层工具全景：编码可用 Snowflake CoCo [?] 或 AI DevTools，协作有 Snowflake CoWork，可视化可接 Tableau、Power BI，也可用 Streamlit 或 HEX。
- [5:36:37](https://youtu.be/msyDvZUYtxA?t=20197) 编排与自动化可用 Cortex Agent，也开放接入外部 agent harness（画面提到 A2A 协议：Weather、Researcher、Flight、Travel agent 通过 A2A Server/Client 通信）[?]。
- [5:36:52](https://youtu.be/msyDvZUYtxA?t=20212) 核心原则：把 compute 带到数据旁而非把数据搬到 compute；SQL/Python/Java/Scala 之下是同一套受治理、优化、整合的计算平台。
- [5:37:35](https://youtu.be/msyDvZUYtxA?t=20255) Adaptive Compute 解决 AI 工作负载不可预测的问题：无需选型或调优 warehouse，只定义工作负载和性价比目标。
- [5:38:12](https://youtu.be/msyDvZUYtxA?t=20292) Adaptive Compute 基准：吞吐比 Gen 1 warehouse 高 2.2x、比 Gen 2 高 1.8x；DML 密集负载比 Gen 1 快 3.x、比 Gen 2 快 1.5x。
- [5:39:01](https://youtu.be/msyDvZUYtxA?t=20341) Control 层：account overview 统一查看花费，budgets 设置消费限额，cost anomalies 识别异常尖峰。

![Construct a Unified Trust Boundary for Data and AI](images/Day1-流水稿/f486.jpg)

画面 [5:25:48](https://youtu.be/msyDvZUYtxA?t=19548)：Construct a Unified Trust Boundary for Data and AI

![Connect When You Can, Move When You Must](images/Day1-流水稿/f487.jpg)

画面 [5:27:00](https://youtu.be/msyDvZUYtxA?t=19620)：Connect When You Can, Move When You Must

![Connect When You Can, Move When You Must](images/Day1-流水稿/f488.jpg)

画面 [5:29:30](https://youtu.be/msyDvZUYtxA?t=19770)：Connect When You Can, Move When You Must

![Connect across table "types"](images/Day1-流水稿/f490.jpg)

画面 [5:31:34](https://youtu.be/msyDvZUYtxA?t=19894)：Connect across table "types"

### Horizon Catalog 统一治理

- [5:39:56](https://youtu.be/msyDvZUYtxA?t=20396) Horizon Catalog 是治理核心，构建在 Polaris 之上，底层可对接 Snowflake 存储、外部存储或外部元数据。
- [5:40:38](https://youtu.be/msyDvZUYtxA?t=20438) 上层计算任意：Snowflake compute、Streamlit、CoCo，或自托管 Spark、Databricks、Trino、Flink 等外部引擎，AI agent 的访问也纳入治理。
- [5:41:33](https://youtu.be/msyDvZUYtxA?t=20493) Horizon Catalog 通过三大支柱实现：Discover、Protect、Trust/Monitor。
- [5:42:54](https://youtu.be/msyDvZUYtxA?t=20574) Discover：内置 150+ 开箱即用的分类器自动完成 PII/PCI 识别，也可构建自定义分类器；分类后在 Trust Center 中自动周期性扫描并更新，无需人工维护。
- [5:43:50](https://youtu.be/msyDvZUYtxA?t=20630) Protect：识别 PII 列后可建 masking policy；访问控制跨行和表时使用 ABAC。
- [5:44:31](https://youtu.be/msyDvZUYtxA?t=20671) 传统 RBAC 缺点：行更新/删除后需重写所有策略；ABAC 给数据和用户分别打 tag，tag 匹配才可见，人员变动只需改 tag。
- [5:45:35](https://youtu.be/msyDvZUYtxA?t=20735) 开放 lake house 架构的关键难点是策略在 Snowflake 外部是否仍生效；Horizon Catalog 给出肯定答案：跨生态一致的策略执行。
- [5:45:58](https://youtu.be/msyDvZUYtxA?t=20758) 一致执行分两步：已 GA 的 Snowflake Connector（针对 Spark 引擎）和可用于任意引擎的 Iceberg REST Scan Plan API [?]，查询先在 Horizon Catalog 应用策略，只返回过滤后数据。
- [5:46:43](https://youtu.be/msyDvZUYtxA?t=20803) Monitor：Trust Monitor 提供持续数据质量监控和端到端 lineage，可直接定位问题根因（RCA），无需额外写代码或建仪表板。
- [5:47:31](https://youtu.be/msyDvZUYtxA?t=20851) 全面审计历史：无论查询来自 Snowflake、外部引擎还是 AI agent，access history 都存在 Snowflake 中可回答审计追问。
- [5:47:55](https://youtu.be/msyDvZUYtxA?t=20875) 预告进入 demo，演示开放性、互操作和策略一致执行。

![Consume Using Any Surface](images/Day1-流水稿/f492.jpg)

画面 [5:36:50](https://youtu.be/msyDvZUYtxA?t=20210)：Consume Using Any Surface

![Consume Any Workload with Optimized Compute](images/Day1-流水稿/f494.jpg)

画面 [5:37:00](https://youtu.be/msyDvZUYtxA?t=20220)：Consume Any Workload with Optimized Compute

![Consume Adaptive Compute](images/Day1-流水稿/f497.jpg)

画面 [5:37:36](https://youtu.be/msyDvZUYtxA?t=20256)：Consume Adaptive Compute

![Managing Access at Scale with ABAC](images/Day1-流水稿/f508.jpg)

画面 [5:44:26](https://youtu.be/msyDvZUYtxA?t=20666)：Managing Access at Scale with ABAC

### 互操作与策略执行 Demo

- [5:48:30](https://youtu.be/msyDvZUYtxA?t=20910) Demo 环境有三个引擎：Databricks（表由 Unity Catalog 管理）、Snowflake（将创建 Snowflake Managed Iceberg Table）和本地 Spark 实例。
- [5:49:58](https://youtu.be/msyDvZUYtxA?t=20998) 第一个 demo：在 Snowflake 创建基于 Unity Catalog、使用 Winded Credentials [?] 的 Iceberg catalog integration，验证成功并列出可用 catalog。
- [5:50:36](https://youtu.be/msyDvZUYtxA?t=21036) 随后创建 Catalog Linked Database，只需指定 integration 名和 catalog 名；可见 Unity Catalog schema 下有 customer account 表。
- [5:51:39](https://youtu.be/msyDvZUYtxA?t=21099) Databricks 侧 select count 得到 12 行，Snowflake 中通过 CLD 读取同样为 12 行。
- [5:52:19](https://youtu.be/msyDvZUYtxA?t=21139) 在 Databricks 中向该表插入 5 行新数据（共 17 行），然后在 Snowflake 侧验证新数据是否实时可见。
- [5:53:28](https://youtu.be/msyDvZUYtxA?t=21208) 第二个 demo：在 Snowflake 中创建 Iceberg Managed Table（sensor readings 表），用本地 Spark 作为第三方引擎测试读写；先在 Snowflake 侧插入 3 行。
- [5:54:31](https://youtu.be/msyDvZUYtxA?t=21271) 为外部引擎设置访问控制：grant usage 和 grant select，随后生成访问 token [?]；本地 Spark 使用 Horizon Catalog 和 vended credentials 创建 session 读取该表。
- [5:56:00](https://youtu.be/msyDvZUYtxA?t=21360) Spark 侧查询确认读到 3 行：表由 Snowflake 管理但可被第三方引擎读取；Spark 再插入 3 行，两侧均查到 6 行，读写互操作验证成功。
- [5:57:17](https://youtu.be/msyDvZUYtxA?t=21437) 第三方面演示：对 Iceberg 表的细粒度访问控制，验证从 Spark 读写时策略是否生效；两种方式：Spark Connector for Snowflake 和 Iceberg Rescan Plan API [?]。
- [5:58:31](https://youtu.be/msyDvZUYtxA?t=21511) 创建新的 Snowflake Iceberg 表和两个角色：full access role 与 restricted role；创建 masking/行级策略：full access role 或 accountadmin 可看全部数据，restricted role 只能看 Sydney 和 Melbourne 的数据。
- [5:59:02](https://youtu.be/msyDvZUYtxA?t=21542) 先用 accountadmin 验证可看到全部 6 条记录；restricted 角色只能看到 Sydney 和 Melbourne 两地数据，符合预期；为两个角色分别生成 token。
- [6:00:27](https://youtu.be/msyDvZUYtxA?t=21627) 第一种策略执行方式：Spark 通过 Horizon Catalog 与 Iceberg REST 连接，使用 Iceberg Rescan Plan API [?]；验证 full access token 查到全部 6 行，restricted token 只查到 2 行，策略生效。
- [6:01:20](https://youtu.be/msyDvZUYtxA?t=21680) 第二种方式：Snowflake Connector for Spark，用两个 token 测试，输出一致（full access 6 行、restricted 2 行）。
- [6:01:40](https://youtu.be/msyDvZUYtxA?t=21700) Demo 总结：无论 Iceberg 表由外部 catalog 还是 Snowflake 管理均实现互操作；无论通过 Iceberg Rescan Plan API 还是 Snowflake Connector for Spark，策略执行都一致。

![Connect Snowflake to your Iceberg Ecosystem](images/Day1-流水稿/f489.jpg)

画面 [5:29:44](https://youtu.be/msyDvZUYtxA?t=19784)：Connect Snowflake to your Iceberg Ecosystem

### 收尾与答疑

- [6:02:50](https://youtu.be/msyDvZUYtxA?t=21770) 因超时，聊天区遗留问题由其他 panelist 回答；观众可通过 LinkedIn 联系 Veenu 或 Farhan 继续交流。
- [6:03:32](https://youtu.be/msyDvZUYtxA?t=21812) Dev Days 还有 Day 2 和 Day 3，将继续聚焦 AI 话题；Day 1 的互操作性主题到此结束。
- [6:04:25](https://youtu.be/msyDvZUYtxA?t=21865) 观众最关心的问题是 workshop labs 能否分享，Farhan 表示需要的话很乐意分享 [?]。


## 9. Day 1 收尾：互操作验证确认与后续活动预告

### 概要

Farhan 补充确认了外部插入数据在 Snowflake 中的查询验证结果，并致谢结束 Day 1。随后预告试用账号二维码、录播与资源发送安排、出席证书，以及 Data and AI Fast Track、Snowflake Ascent、Virtual Hands-on Labs、Snowflake Discover 等后续活动。

### 互操作验证与试用账号

- [6:04:44](https://youtu.be/msyDvZUYtxA?t=21884) 补充验证互操作演示：外部插入数据共 17 行（12 加 5），在 Snowflake 中查询确认可见，仅有轻微延迟。
- [6:05:19](https://youtu.be/msyDvZUYtxA?t=21919) 现场展示 Snowflake trial account 的二维码，供还没试用账号的观众扫码申请。

![Cleanup (Optional)](images/Day1-流水稿/f528.jpg)

画面 [6:04:52](https://youtu.be/msyDvZUYtxA?t=21892)：Cleanup (Optional)

### 参会资源与证书

- [6:05:35](https://youtu.be/msyDvZUYtxA?t=21935) 直播资源与录播将在周四发送给参会者。
- [6:05:50](https://youtu.be/msyDvZUYtxA?t=21950) 参加足够多 session 可获得 certificate of attendance，多参加几场即可达标。

### 后续活动预告

- [6:06:21](https://youtu.be/msyDvZUYtxA?t=21981) 预告 Data and AI Fast Track：邀请行业专家谈职业发展、AI for good 等话题。
- [6:07:04](https://youtu.be/msyDvZUYtxA?t=22024) Snowflake Ascent 提供讲师带教的课程，12 月 9、11 日有班次，另可扫码查看。
- [6:07:19](https://youtu.be/msyDvZUYtxA?t=22039) 明年 1 月 11 至 14 日举办 virtual hands-on workshops，含 data ingestion、dynamic tables、Cortex Code、Zero2Agents 四个 lab，完成可获得 badge。
- [6:07:56](https://youtu.be/msyDvZUYtxA?t=22076) Snowflake Discover 将于明年 2 月 1 至 4 日回归，为 APAC 虚拟直播活动，覆盖数据与 AI 各个层级。

### Day 1 结束

- [6:08:13](https://youtu.be/msyDvZUYtxA?t=22093) Day 1 正式结束，感谢参与 Snowflake Dev Days。

## 决策与待办

### 决策

- （暂无）

### 待办

- 回复 Prachi 关于 Hybrid Tables 是否支持 Semantic Views 的问题
- 向观众分享 Hybrid Tables 限制（limitations）官方页面链接
- Noah 会后留在 Q&A 继续回答观众问题
- 通过 Resources 标签页链接注册 AI-enabled Snowflake 试用账号（若还没有）
- 在 Snowflake 中通过 Connect a tool to Snowflake 记下 account identifier 和 login name
- 安装 Cortex Code Desktop、Cortex Code CLI、Snowflake CLI、Node.js、NPM 并验证
- 打开 Resources 中的 lab guide / quickstart：build full-stack apps with Snowflake Runtime
- git clone quickstart 的 GitHub repo 并进入文件夹
- 用 snow connection add 创建名为 quickstart 的连接并运行 snow connection test 验证
- 依次运行三个 setup 脚本（创建数据库、warehouse、用户与授权）
- 运行 select 验证数据：应为 30,000 行 churn metrics 和 12 行 churn trends
- 从 iteration one 分支创建自己的 my app 分支
- 设置环境变量（direnv 或手动执行 .env 加载命令）后再次 snow connection test 验证角色和 warehouse
- 可选：把角色等配置写入 ~/.snowflake/connections.toml 以免每次设置
- 在 Cortex Code Desktop 中添加本地项目文件夹并信任该文件夹
- 在 Cortex Code 中选择合适的审批模式（实验用 auto preview，生产慎用 bypass）
- 在 Cortex Code 中把连接切换为 quickstart 并重新登录，确认账号、角色和 warehouse
- 输入 / 选择 Snowflake Apps skill，粘贴 Phase 1 prompt（intent-driven，构建 churnguard dashboard）
- 运行过程中按需 always allow 审批提示，观察 Cortex Code 按 skill 指令生成应用
- 真实项目中先用 plan mode 核对完整计划再执行 build
- （可选）上传 CSS 文件或创建自定义设计规范 skill 来统一应用配色与字体
- 在外部浏览器打开 endpoint 链接验证部署的应用
- 对当前成果执行 git commit 以便后续合并
- 重新运行 grants 脚本并运行脚本创建 actions table、dynamic table、notifications table
- 刷新页面验证 ChurnGuard 新增的 Actions、KPI、notifications 功能
- 在 Cortex Code 中按需配置自定义审批行为，避免生产使用 bypass approvals
- （直播未演示）自行完成 iteration three：合并分支、重跑 grants、创建 playbook
- 在 Agent Studio 中运行 section three 的第一个 prompt：构建 semantic view、创建 agent（Cortex Analyst 作为工具、注册存储过程动作工具）并测试 agent
- 在 Agent Studio 中运行第二个 prompt：把 agent 添加到应用（API route、chat drawer、entry points、agent 建议动作、action board）
- 在 Cortex Code 中配置危险操作拦截（如 delete、drop）即使开启全部批准
- 出错时把完整报错粘贴给 Cortex Code 询问原因和修复方法
- 完成后运行清理命令删除实验创建的全部资源

### 开放问题

- Hybrid Tables 是否支持创建 Semantic Views [?]
- Hybrid Tables 上 stream 的具体限制细节待官方页面确认
- 已有外部 agent（如 synthesizer agent）如何接入/连接的细节 [?]
- Cortex AI Gateway、Polaris 等词为语音识别，具体名称待确认 [?]
- VAP/WAP 具体功能名称为语音识别，待确认（讲者称 write-audit-publish）[?]
- Snowflake CoCo、AIAp DevTools 等产品名待确认 [?]
- Iceberg Rescan Plan API 为语音识别，确切名称待确认 [?]
- Winded Credentials 为语音识别，确切术语待确认（可能是 scoped credentials）[?]
- Databricks 侧插入数据后在 Snowflake 中多久可见（延迟多久）待验证 [?]
- pad token 为语音识别，确切术语待确认（可能是 OAuth token / bearer token）[?]
- workshop labs 的具体分享方式与时间待确认 [?]

## 术语

- **Dev Days**：Snowflake 为期三天的线上技术大会，含技术分享、live demos 与最新发布
- **Snowflake Ascent**：Snowflake 的讲师带教培训课程
- **Snowflake Discover**：APAC 虚拟数据与 AI 大会
- **Snowflake University**：Snowflake 官方学习平台
- **agentic enterprise**：Snowflake 对企业 AI 未来的愿景，围绕四大支柱构建
- **agentic control plane**：在一个地方构建、部署和治理所有 AI agent 的控制平面
- **Apache Iceberg**：开放表格式，保证数据无锁定
- **trusted boundary**：Snowflake 包裹所有核心能力的安全/信任边界
- **Business Ontology**：用业务概念（customer、order 等）及其关系建模业务、供 agent 推理的语义层
- **Cortex AI Gateway**：面向 agentic control plane 的 AI 网关，将访问策略扩展到 tool calls、MCP、模型与工具调用，并提供成本控制与可观测性
- **Business Ontology skill**：CoCo 中用于自动生成 Business Ontology 的技能
- **target attainment**：演示中定义的业务指标，at-risk 账户即 target attainment 低于 80% 的客户账户
- **autonomous data engineering**：Snowflake 新发布的能力，让 CoCo 以自然语言描述自动构建、部署数据管道
- **Pipeline Builder**：Snowflake 内可视化构建数据管道的工具，SQL 与 Python 同一 graph 编排
- **pipeline builder skill**：CoCo 的技能，让 CoCo 准确高效地构建 Pipeline Builder 管道而非通用代码
- **Task Graph**：Snowflake 原生任务编排机制，CoCo 自动生成
- **Data Streams**：Snowflake 实时数据流入能力，即将进入 public preview
- **CoCo**：Snowflake 控制台内提供的类桌面 AI 编码环境，可直接操作 GitHub repo
- **CoWork**：面向知识工作者（非数据团队）的 AI 能力
- **always on agents**：无需人在电脑前即可持续运行任务的 agent
- **Skills and Plugins Catalog**：在 Snowflake 内集中治理 AI 所用 skills 与插件的目录
- **CoCo automations**：让 CoCo 中的重复性任务无人值守自动运行的功能，public preview
- **Vega-Lite**：业界标准的图表语法/渲染引擎，Snowflake dashboards 的视觉元素由它驱动
- **.dash 文件**：Snowflake 仪表板的定义文件格式
- **AI-first dashboarding**：Snowflake 的仪表板理念：用 CoCo 构建、发布到 CoWork 并支持对图表元素直接提问
- **Expedition**：几周前 Snowflake 的一场发布活动，发布了一系列 public announcements [?]
- **Farhan Chaudhry**：本场 Dev Days 主持人，Snowflake evangelist
- **Hybrid Tables**：Snowflake 的新表类型，创建时指定 hybrid 关键字，在同一份数据上支持高并发事务与分析负载
- **Unistore**：Snowflake 将事务与分析两类负载统一到一个平台的愿景/产品概念
- **OLTP/OLAP**：OLTP 是事务型处理（行存数据库），OLAP 是分析型处理（数仓类系统）
- **micro-partition**：Snowflake Standard Table 的存储与锁定粒度，一个分区可含数千行
- **cloud services layer**：Snowflake 架构中负责安全、RBAC、元数据与基础设施管理的隐藏层
- **File Serving APIs**：基于 Snowflake 构建的低延迟数据服务 API，是 Hybrid Tables 的应用场景之一
- **FoundationDB (FDB)**：Apple 开源的 key-value 分布式数据库，是 Hybrid Tables 底层 SSD 存储机制
- **Redfoot Storage Engine**：Snowflake 在 FoundationDB 上实现的基于 B+ 树的存储引擎 [?]
- **Blob storage replica**：Hybrid Tables 数据在 Blob storage 中的异步副本，用于大扫描和大批量写入
- **Adaptive Planning**：Hybrid Tables 根据查询预估基数自动选择 FDB 点查或 Blob 列式扫描路径的机制
- **Stable Path**：virtual warehouse 上可启用的参数，通过简化查询规划降低 OLTP 类查询延迟 [?]
- **Snowflake Postgres**：在 Snowflake 上运行的开源 Postgres 引擎，非自研实现，适合需要完整 Postgres 兼容性的场景
- **query shape**：查询的形态/模式，决定选 Hybrid Table 还是标准表的关键因素之一
- **attendance certificate**：观看 Dev Days 任意一场 session 即可获得的参会证书，下周发送到邮箱
- **Skyhop Air**：Priyanka 演示用的虚构低成本航空公司案例
- **load factor**：航空业指标，衡量已售座位占总座位的比例
- **Data Superhero**：Snowflake 社区专家称号
- **interoperability**：不同计算引擎就地读写同一份数据、无需转换格式或复制的能力
- **dynamic masking policy**：动态数据脱敏策略，按用户角色隐藏敏感字段
- **Row-Level Security (RLS)**：行级安全，按用户限制可访问的数据行
- **multi-engine mess**：每接入一个新引擎就复制一份数据导致的混乱局面
- **open table format**：如 Apache Iceberg 的开放表格式，让多引擎直接读写同一数据
- **Maya / Arjun / Leena**：案例中的三个角色：数据工程师、ML 工程师、CISO
- **Snowflake Horizon Catalog**：基于 Apache Polaris 构建的统一 catalog 控制平面，集中管理 RBAC、masking、semantic views 等策略
- **Apache Polaris**：Snowflake 构建并捐赠给 Apache 的开源 catalog，已集成进 Horizon Catalog
- **Horizon Context**：Horizon Catalog 中负责收集、丰富和消费上下文/元数据的部分
- **Snowflake managed storage for Iceberg**：由 Snowflake 管理的 Iceberg 表存储，提供加密与 failsafe
- **Snowpipe streaming**：Snowflake 的实时流式数据摄入方式
- **PyIceberg**：Python 客户端，用于直接访问 Iceberg 表
- **deletion vectors**：Iceberg V3 特性，通过删除向量加速行级更新/删除
- **Parquet**：列式存储文件格式，Iceberg 表底层数据文件格式
- **row lineage**：Iceberg V3 特性，为每行提供唯一 ID，便于 CDC 变更跟踪
- **Geospatial Types**：Iceberg V3 原生支持的地理空间数据类型
- **Iceberg REST catalog**：开放的 catalog 通信标准，外部引擎可据此直接连接 Horizon Catalog
- **access history**：Snowflake 功能，集中记录所有读写访问，用于审计
- **Snowflake Connector for Spark**：已 GA 的 Spark 连接器，让 Spark 查询经 Horizon 自动应用安全策略
- **Iceberg scan plan API**：开放的扫描规划 API，目前 private preview，供 Flink/PyIceberg 等引擎经 Horizon 规划查询
- **dynamic table**：Snowflake 中可增量刷新的表，需设定 target lag
- **key pair (RSA) 认证**：demo 中为外部用户 Arjun 配置的 RSA 密钥对认证方式
- **JWT token**：Arjun 外部访问时配合 key pair 使用的认证令牌
- **TCO**：Total Cost of Ownership，总拥有成本
- **semantic fragmentation**：同一指标在不同平台定义不一致导致的语义碎片化
- **low fidelity answers**：AI 基于碎片化数据给出的低质量/不准确回答
- **Apache Ozzy**：Snowflake 与 55 家厂商联合创立的语义层项目，目标是业务逻辑的标准化格式 [?]
- **Platform Parity**：streams、tasks、dynamic tables 等 Snowflake 原生能力可在 Iceberg 表上使用
- **catalog-linked databases**：Snowflake 与外部 Iceberg REST catalog 之间的实时链接，自动发现表并作为一等对象访问
- **Connect / Enhance / Zero Ops**：在 Snowflake 中采用 Apache Iceberg 的三种路径，区别在 catalog 与存储由谁管理
- **auto clustering**：按查询过滤列重组 Parquet 文件以提升扫描效率的自动优化
- **External Data page**：Horizon Catalog 内连接和管理外部数据源的统一页面
- **ALTER ICEBERG TABLE CONVERT TO MANAGED**：从 Connect 迁到 Enhance 的一条 SQL 命令，Snowflake 接管 catalog 管理，近零停机
- **ALTER ICEBERG TABLE CONVERT TO SNOWFLAKE**：从 Enhance 迁到 Zero Ops 的一条 SQL 命令，将文件从自有 bucket 移入 Snowflake 存储
- **orphan files**：Iceberg 表上未被任何 snapshot 引用的残留文件，会产生存储成本，Zero Ops 下不存在
- **catalog-linked database**：连接到外部 catalog（如 Horizon Catalog）的数据库，其他引擎可借此读写 Iceberg 表
- **cost insights**：Snowflake 提供的成本节省建议功能
- **query contribution**：按负载或团队拆解成本的视图，用于前后对比
- **business ontology**：构建在数据之上的业务本体/语义层，本次分享主题之一
- **Cortex Sense**：Snowflake 内置新产品的 managed runtime，索引账户内全部信息为 agent 提供 context（已有术语，此处补充定位说明）
- **semantic views**：在数据旁存储上下文/语义信息的视图能力
- **Universal Search**：Horizon Catalog 中搜索账户内任何对象的能力
- **metadata connectors**：每天从外部系统（数据库、BI 工具）抓取 schema 与依赖元数据进 Snowflake 的连接器
- **Cortex Agents**：Snowflake 的 AI agent 能力，作为上下文消费渠道之一
- **Noah**：本段主讲人，自称加入 Snowflake 约两年半
- **external lineage**：兼容 Open Lineage API 规范的能力，可自行向 Snowflake 推送 lineage
- **popularity score**：Universal Search 中按数据集使用频次给出的热度指标
- **Semantic View Autopilot**：上传 Power BI/Tableau 报表自动生成 Semantic View 的功能
- **Agent Routing / co-work profiles**：CoWork 中将问题路由到正确 agent 的能力
- **domain（域）**：Business Ontology 中组织业务概念的方式，如 supplier、flights 等不同业务域
- **Generate Ontology 按钮**：Snowflake Business Ontology 界面的入口，调用 Cortex Code 引导生成 ontology 初稿
- **representations**：ontology 术语对应的具体数据定义所在位置，如某指标定义在哪个 semantic view
- **steward review and approval**：由业务人员审核并批准 ontology 内容的治理机制
- **MDM (Master Data Management)**：主数据管理方案，Business Ontology 明确不替代它
- **Cortex Search**：Snowflake 的非结构化数据检索引擎，是 Cortex Sense 非结构化知识检索的关键组件
- **MCP**：Model Context Protocol，用于接入 SharePoint、Drive 等外部信息源
- **trusted filters**：从查询使用方式推断出的业务可信过滤列
- **playbooks**：团队遵循的可复用多步骤流程/操作手册
- **Cortex Sense Runtime**：开箱即用的 Cortex Sense 运行时，开启并选择范围即可自动发现和应用信号
- **skills catalog**：Snowflake 内的 skills 目录，可上传并分享 agent 技能
- **restricted session scope**：AI 安全特性之一，限制会话访问范围
- **Agent Studio**：Cortex Code 内的 skill，用于构建 agent（/Agent Studio）
- **sub-agents**：挂在 co-work profile 下、可被主 agent 调用的下级 agent
- **co-work profiles**：Snowflake 内定义 agent profile 与 orchestration instructions 的机制，可充当 synthesizer agent
- **AI-enabled trial account**：通过特定链接注册的、带有 AI 功能访问权限的 Snowflake 试用账号
- **account identifier**：Snowflake 账号的唯一标识，可在 Connect a tool to Snowflake 页面查看
- **intent driven development (IDD)**：意图驱动开发，只向 AI 描述期望结果与准则，而非具体实现步骤
- **Cortex Code Desktop**：Snowflake 的本地 AI 编码桌面工具
- **shared state and approvals**：应用内共享状态与审批机制，无需自行管理凭证
- **connections.toml**：Snowflake CLI 本地保存连接配置的文件，可手动编辑
- **agents.md**：仓库中的配置文件，告诉 Cortex Code 使用哪个 connection、角色和 warehouse
- **direnv**：自动加载目录环境变量的工具（可选替代方案）
- **auto mode**：Cortex Code 的 preview 审批模式，需人工确认的次数大幅减少
- **bypass approvals**：跳过所有审批提示的模式，实验方便但生产环境慎用
- **Snowflake Apps skill**：Snowflake 提供的 Cortex Code skill，说明如何构建应用、常用命令和操作方式
- **churnguard**：本实验要构建的 churn 分析 dashboard 应用名称
- **plan mode**：Cortex Code 的规划模式，先输出完整执行计划供确认后再构建
- **endpoint service**：Node 应用在 Snowflake 上运行后暴露的服务端点，需认证后访问
- **design guide**：skill 内的设计规范，定义颜色、字体等样式要求
- **App Runtime**：Snowflake 上运行应用（Streamlit 或 Node 等）的运行时
- **agentic browser**：Cortex Code Desktop 内置的浏览器，可自动浏览和点击验证应用
- **AutoIntelligent**：模型选择模式，倾向使用能力最强的模型
- **auto-efficient**：模型选择模式，倾向使用更便宜的模型以平衡成本
- **effort**：控制模型投入程度的设置，低 effort 适合简单任务以省成本
- **compute pool**：Snowflake 中运行已部署应用的计算资源池，可按用户规模扩展或缩减
- **snow deploy**：Snowflake CLI 命令，把本地构建的应用推送到 Snowflake 部署
- **app.yaml**：应用配置文件，包含文件说明、auto suspend 等设置
- **upgrade in place**：重新部署时 URL 不变，服务原地升级
- **retention workflow**：在 ChurnGuard 上新增的客户挽留行动流程，支持标记客户、分配任务、跟踪解决
- **Actions.ts**：应用中新增的行动看板（action board）前端页面文件
- **action board**：应用中展示并可审批 agent 推荐动作的页面
- **entry points**：聊天抽屉中预置的上下文或建议问题入口
- **certificate of attendance**：观看任意五场直播后可获得的出席证书
- **knowledge pack**：会后把三天全部录像整理打包通过邮件发送给观众
- **data swamp**：缺乏治理、堆积过多难以使用的数据湖
- **compute mismatch**：传统批处理引擎与 AI agent 高并发查询需求不匹配的问题
- **universal governance layer**：用一个 catalog 统一治理所有数据与引擎的治理层
- **Horizon Catalog**：Snowflake 的统一治理层，跨引擎治理 Iceberg 数据
- **ASF**：Apache 软件基金会，Polaris 捐赠后的归属组织
- **Apache Uzi**：Snowflake 参与共建的 Apache 语义层项目，目标是业务定义只保留一份
- **PMC**：Apache 项目的管理委员会（Project Management Committee）
- **Snowflake Trust Boundary**：Snowflake 的安全治理边界，数据在各阶段/各引擎间移动时策略始终生效
- **Catalog Linked Database (CLD)**：连接外部 Iceberg catalog 与 Snowflake 的镜像数据库，源端与 Snowflake 双向同步、无需复制数据
- **zero-copy integration**：业务应用无需复制数据即可共享数据的集成方式
- **catalog federation**：对由其他 catalog 管理的开放表格式数据进行联邦查询访问
- **Adaptive Compute**：无需手动选型/调优 warehouse，按性价比目标由 Snowflake 自动伸缩的计算
- **Delta Direct / Parquet Direct**：对 Hive/Delta/Parquet 等外部格式数据就地读取、无需复制的能力
- **medallion architecture**：raw→silver→gold 分层的经典数据湖仓架构
- **WAP (Write-Audit-Publish)**：数据版 pull request：新数据先进入分支，审计审批后才发布到最终表
- **Autonomous Pipeline Repair**：AI agent 自动发现并建议修复损坏管道，人工审批后生效
- **A2A protocol**：Agent 之间通信与任务委托的协议（A2A Server / A2A Client）
- **cost anomalies**：成本异常检测，识别花费尖峰以便及时干预
- **ABAC (attribute-based access control)**：基于属性的访问控制：给数据和用户分别打 tag，策略按 tag 匹配决定可见性，人员变动只需改 tag
- **Trust Monitor**：Horizon Catalog 的监控能力：持续数据质量监控、端到端 lineage 与根因分析
- **CLD (Catalog Linked Database)**：通过 catalog integration 把外部 catalog（如 Unity Catalog）中的 Iceberg 表以数据库形式链接到 Snowflake 中读取
- **vended credentials**：Snowflake 为外部引擎访问 Iceberg 表生成的临时凭证，用于建立外部 session
- **Data and AI Fast Track**：邀请专家谈职业发展与 AI 话题的系列活动 [?]
- **Zero2Agents**：Virtual Hands-on Labs 中的一个 agent 相关实验，名称为语音识别 [?]
