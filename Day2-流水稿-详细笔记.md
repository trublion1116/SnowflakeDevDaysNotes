---
title: Snowflake Dev Days - 8 December
source: https://youtu.be/SEtvVtmC9rs
date: 2026-12-08
---

# Snowflake Dev Days - 8 December · 笔记

> 来源：https://www.youtube.com/live/SEtvVtmC9rs
> 时长 5:39:01，2056 句转写，936 张关键画面。要点前的时间可以点击，跳到视频对应位置。

## 议程

1. [15:58](https://youtu.be/SEtvVtmC9rs?t=958) Data Engineering for AI：dbt Projects、Semantic Views 与 Cortex
2. [1:03:52](https://youtu.be/SEtvVtmC9rs?t=3832) Snowflake Search Stack：为 Agentic AI 检索非结构化数据
3. [1:48:44](https://youtu.be/SEtvVtmC9rs?t=6524) 在 Snowflake 上构建、接地与评估 AI Agents
4. [1:51:44](https://youtu.be/SEtvVtmC9rs?t=6704) Cortex Analyst：基于语义视图的 Text-to-SQL
5. [1:53:14](https://youtu.be/SEtvVtmC9rs?t=6794) Cortex Sense 与 Business Ontology：三层互补的语义建模
6. [1:57:01](https://youtu.be/SEtvVtmC9rs?t=7021) Cortex Search、RAG 与 MCP：处理非结构化数据和外部工具
7. [2:14:26](https://youtu.be/SEtvVtmC9rs?t=8066) 运行 Agent：配置工具与编排指令
8. [2:19:37](https://youtu.be/SEtvVtmC9rs?t=8377) AI Observability and Evaluation：监控与评估 agent
9. [2:34:35](https://youtu.be/SEtvVtmC9rs?t=9275) Horizon Catalog：为 Agent 提供数据发现与语义上下文
10. [3:13:55](https://youtu.be/SEtvVtmC9rs?t=11635) 构建与共享 AI 驱动的多模态数据产品
11. [3:58:22](https://youtu.be/SEtvVtmC9rs?t=14302) Horizon Catalog 与 Apache Iceberg：开放数据与统一治理
12. [4:37:21](https://youtu.be/SEtvVtmC9rs?t=16641) Snowflake 上的模型生命周期：Feature Store 与 Model Registry 实操

## 1. Data Engineering for AI：dbt Projects、Semantic Views 与 Cortex

### 概要

Arthur Apalis 开始 Data Engineering for AI 演讲，题目为 dbt Projects、Semantic Views 和 Cortex Code。他分享最喜欢的功能是 Business Ontology（可可视化业务知识并连接不同领域），并说明部分演示功能处于 private/public preview，正式发布前可能变化。

### 开场与数据工程总览

- [15:58](https://youtu.be/SEtvVtmC9rs?t=958) Business Ontology 可连接不同业务域（domains），今天会做简短演示。
- [16:50](https://youtu.be/SEtvVtmC9rs?t=1010) 演示的部分功能处于 private 或 public preview（如 Business Ontology），GA 前可能变化。
- [17:35](https://youtu.be/SEtvVtmC9rs?t=1055) Arthur 的工作是帮助客户借助 AI Data Platform 将 AI 负载投入生产；本场为 intermediate 级别，约 45 分钟。
- [17:58](https://youtu.be/SEtvVtmC9rs?t=1078) 议程：Data Engineering Overview、dbt + Snowpark DataFrames、Semantic Layers、Cortex Code，每部分都配演示。
- [18:13](https://youtu.be/SEtvVtmC9rs?t=1093) 加速 AI agents 时需要一个能随之扩展的平台。
- [18:54](https://youtu.be/SEtvVtmC9rs?t=1134) 所有数据平台都遵循 ingest、transform、deliver 三步，AI 不改变流程，但提高了对最后一步的要求；Raw 层是源数据 1:1 拷贝不做转换，Transformed 层可任意建模。
- [19:15](https://youtu.be/SEtvVtmC9rs?t=1155) Agent 只有在数据干净、定义清晰、正确供给时才能给出正确答案。
- [19:37](https://youtu.be/SEtvVtmC9rs?t=1177) 检验流行观点：必须建 Medallion 架构（bronze/silver/gold）是个迷思，它不是真正的架构而是方法论，本质是给存在几十年的 data zones 换新名字。
- [19:59](https://youtu.be/SEtvVtmC9rs?t=1199) 该架构 gold 层只有业务级聚合而缺少下钻所需细粒度数据，违反 Kimball 101，这种排列并不好。
- [20:14](https://youtu.be/SEtvVtmC9rs?t=1214) 现代化不由文件夹命名决定，而由平台能力（compute、storage、features）定义，随后介绍 Snowflake 推荐参考架构。

![Data Engineering for AI](images/Day2-流水稿/f028.jpg)

画面 [16:46](https://youtu.be/SEtvVtmC9rs?t=1006)：Data Engineering for AI

![Modern DE Myth](images/Day2-流水稿/f042.jpg)

画面 [19:40](https://youtu.be/SEtvVtmC9rs?t=1180)：Modern DE Myth

### 参考架构与 Horizon Catalog

- [20:33](https://youtu.be/SEtvVtmC9rs?t=1233) 架构最底层是 Snowflake Managed Storage 中的 Iceberg Tables，分区命名随意（可叫 bronze/silver/gold），本例使用 raw、enriched、curated；在 Snowflake 存储内使用 Iceberg 可省去自管存储的风险与复杂性。
- [21:10](https://youtu.be/SEtvVtmC9rs?t=1270) 向上一层是 Horizon Catalog：业界最先进的数据平台 catalog，通过标准 Iceberg REST API 完全开放支持 Apache Iceberg。
- [21:26](https://youtu.be/SEtvVtmC9rs?t=1286) Spark、Trino、Flink、DuckDB 等引擎可读写 Snowflake 托管的 Iceberg Table，治理、访问策略、masking policies 依然生效；同一端点还能覆盖其他 catalog 管理的 Iceberg Tables，无需移动或迁移存储。
- [22:11](https://youtu.be/SEtvVtmC9rs?t=1331) 支持跨组织、跨云协作，zero-copy cloning 让这成为可能，可使用 CoCo 与 CoWork 等 AI 能力。
- [22:34](https://youtu.be/SEtvVtmC9rs?t=1354) 业务连续性内建于平台：跨区域跨云 Replication 与 Failover（含 client redirects），区域宕机时 pipeline 及 AI 仍持续运行。
- [22:53](https://youtu.be/SEtvVtmC9rs?t=1373) 用 AI 加速开发时平台可随之扩展，Horizon Catalog 位于整个平台的中心。
- [23:06](https://youtu.be/SEtvVtmC9rs?t=1386) Horizon Catalog 构建在 Apache Polaris 之上，三项职责：Interoperability、Context、Governance；Interoperability 指数据在 Snowflake 内部或外部都可使用，可把外部应用、数据库、BI 和 pipeline 工具的数据源汇聚进来。
- [23:53](https://youtu.be/SEtvVtmC9rs?t=1433) Context 层提供 search、lineage、data quality、Semantic Views，让人和 agent 理解数据含义并判断是否可信。
- [24:08](https://youtu.be/SEtvVtmC9rs?t=1448) Governance 包括 platform governance：access control、AI governance、AI security 与 guardrails；所有应用（Snowflake SQL、CoCo、CoWork、Spark、通过 MCP 的 agent）共享同一上下文和规则，治理框架定义一次处处生效。

![Data Engineering Simplified](images/Day2-流水稿/f040.jpg)

画面 [18:37](https://youtu.be/SEtvVtmC9rs?t=1117)：Data Engineering Simplified

![Snowflake Reference Architecture](images/Day2-流水稿/f044.jpg)

画面 [20:25](https://youtu.be/SEtvVtmC9rs?t=1225)：Snowflake Reference Architecture

![SNOWFLAKE HORIZON CATALOG](images/Day2-流水稿/f045.jpg)

画面 [23:03](https://youtu.be/SEtvVtmC9rs?t=1383)：SNOWFLAKE HORIZON CATALOG

### dbt：声明式与 Python Model

- [25:06](https://youtu.be/SEtvVtmC9rs?t=1506) 今天聚焦：dbt with Python（贯通 declarative 与 programmatic 工作流）[?]、Semantic View 等。
- [25:25](https://youtu.be/SEtvVtmC9rs?t=1525) 讲者认为 dbt 是最优雅的数据工程方案，已成为 Snowflake 数据工程的标准工具；核心是一个 materialization engine。
- [25:46](https://youtu.be/SEtvVtmC9rs?t=1546) dbt 之前需以命令式风格手动管理至少四类数据库对象（每目标表通常 2 张表和 2 个代码对象），工作量大且风险高；dbt 把这些抽象掉，只需用 SQL 或 Python 定义 target state，materialization 由 dbt 处理（views、full/incremental table loads）。
- [26:48](https://youtu.be/SEtvVtmC9rs?t=1608) 标准 SQL model 是大家熟悉的 dbt 工作流，但很多人不知道 dbt 里可以直接写原生 Python model；两者不必二选一，可在同一条 pipeline 中无缝混用。
- [27:24](https://youtu.be/SEtvVtmC9rs?t=1644) Python model 通过 Snowpark 原生在 Snowflake 内执行，已存在几年；好处包括：声明式 pipeline、Snowpark 原生运行、SQL 与 Python 无缝互操作、解锁高级分析。
- [28:33](https://youtu.be/SEtvVtmC9rs?t=1713) Python model 需定义 def model(dbt, session)，转换逻辑只需返回一个 DataFrame；点击 Run 后 Snowflake 把 Python 逻辑包装成匿名存储过程执行，最终 DataFrame 自动物化为目标表，全程在 Snowpark 中无缝运行。

![SNOWFLAKE HORIZON CATALOG](images/Day2-流水稿/f054.jpg)

画面 [24:44](https://youtu.be/SEtvVtmC9rs?t=1484)：SNOWFLAKE HORIZON CATALOG

![Data Engineering in Snowflake](images/Day2-流水稿/f058.jpg)

画面 [25:18](https://youtu.be/SEtvVtmC9rs?t=1518)：Data Engineering in Snowflake

![Declarative Pipelines](images/Day2-流水稿/f062.jpg)

画面 [26:10](https://youtu.be/SEtvVtmC9rs?t=1570)：Declarative Pipelines

![Both SQL and Python Models](images/Day2-流水稿/f063.jpg)

画面 [26:44](https://youtu.be/SEtvVtmC9rs?t=1604)：Both SQL and Python Models

### dbt Demo

- [29:37](https://youtu.be/SEtvVtmC9rs?t=1777) 演示使用 AAPALIS_AWS2 > UNIQUE_DEMO database，DEV schema 作为 DE214 demo 的 dbt 开发目标，目前只有 2 个对象：dbt project 和 Git repository；DEV schema 支持 Monitor this schema，可自动补充 freshness 和 volume 检查；dbt project owner 为 SYSADMIN，Git repository owner 为 ACCOUNTADMIN。
- [30:13](https://youtu.be/SEtvVtmC9rs?t=1813) 打开集成 Git 的 workspace，本质是通过 Snowsight 查看自己的 Git repository；画面显示私有 GitHub 仓库 de214-dbt-demo（Python 100%），含 .cortex/skills、dashboards、dcm_semantic、models 等目录。
- [30:46](https://youtu.be/SEtvVtmC9rs?t=1846) 在 models/marts 下打开 fct_order_summary.py，与 Snowsight 中是同一份带 incremental 逻辑的 Python 脚本。
- [31:09](https://youtu.be/SEtvVtmC9rs?t=1869) 可直接按按钮执行，选择任意 dbt 命令，演示使用 build。
- [31:24](https://youtu.be/SEtvVtmC9rs?t=1884) 高级设置可选 dbt 版本，默认 1.9.4，可选 1.10.15、1.11.11、1.12.3 及多个 2.0.0-preview 版本，演示选用 2.0.0-preview.186；dbt v2 命令可能需要 External Access Integration，可用 dbt State 减少构建运行时间。
- [31:32](https://youtu.be/SEtvVtmC9rs?t=1892) 执行 execute dbt project 命令（args="build --target dev"），Finished build successfully：5 个模型处理、1 个无操作，DAG 显示 9/9 节点。
- [31:54](https://youtu.be/SEtvVtmC9rs?t=1914) build 完成后刷新 DEV schema，可看到 4 张表（FCT_ORDER_SUMMARY、STG_CUSTOMERS、STG_ORDERS、STG_ORDER_ITEMS）和 1 个 Semantic View。
- [32:06](https://youtu.be/SEtvVtmC9rs?t=1926) 画面显示 dbt project definition：DBT_VERSION='2.0.0'、DEFAULT_TARGET='dev'、EXTERNAL_ACCESS_INTEGRATIONS=(DBT_HUB_ACCESS)。
- [32:22](https://youtu.be/SEtvVtmC9rs?t=1942) 无需手写 SQL，只需运行 4 个 Python 脚本就创建了 4 张表，FCT_ORDER_SUMMARY 有 47,550 行、1.4MB，owner 为 SYSADMIN。

![Benefits of using dbt with Python](images/Day2-流水稿/f067.jpg)

画面 [27:40](https://youtu.be/SEtvVtmC9rs?t=1660)：Benefits of using dbt with Python

![How dbt Python Models Work](images/Day2-流水稿/f074.jpg)

画面 [28:20](https://youtu.be/SEtvVtmC9rs?t=1700)：How dbt Python Models Work

![dbt Demo!](images/Day2-流水稿/f076.jpg)

画面 [29:22](https://youtu.be/SEtvVtmC9rs?t=1762)：dbt Demo!

### 语义层简史与 Semantic Views

- [32:36](https://youtu.be/SEtvVtmC9rs?t=1956) semantic layers 和 ontology 最近成为热门话题，但语义层已存在约 36 年却未获关注，讲者先讲历史。
- [33:16](https://youtu.be/SEtvVtmC9rs?t=1996) 1990 年 Business Objects 的 Universes 是首个专用语义层，首次尝试向业务人员解释数据的业务含义；之后有 Essbase、OLAP 一词（1993 E.F. Codd）、Microsoft OLAP Services/SSAS、AtScale、LookML 等。
- [33:36](https://youtu.be/SEtvVtmC9rs?t=2016) 几年后 Ralph Kimball 出版 Data Warehouse Toolkit，奠定至今的维度建模方式。
- [33:51](https://youtu.be/SEtvVtmC9rs?t=2031) 这些工具的共同局限是语义层内嵌在 BI 工具内，只有该 BI 工具能使用它。
- [34:11](https://youtu.be/SEtvVtmC9rs?t=2051) 2025 年 Snowflake 发布 Semantic Views，把语义层从 BI 工具移到数据平台本身，每个工具、每个 agent 可使用同一套定义，讲者认为是重大架构转变。
- [34:33](https://youtu.be/SEtvVtmC9rs?t=2073) 为回应 vendor lock-in 担忧，Snowflake 去年联合创建 Open Semantic Interchange（OSI）；OSI 现为 Apache Ossie（incubating）项目，生态从 16 家创始伙伴增长到 80 多家，规范已定稿以 Apache 2.0 发布在 GitHub（https://ossie.apache.org/），原则为 Standardization、Interoperability、Extensibility。
- [35:10](https://youtu.be/SEtvVtmC9rs?t=2110) OSI 不是数据库或查询引擎，而是交换格式，采用 Hub and Spoke 模式，业务定义可在工具间流转，无需为每个 dashboard 或 agent 重写；语义上下文不应被锁定在一个平台。
- [35:46](https://youtu.be/SEtvVtmC9rs?t=2146) 定义 Semantic Views 有两种方式：SQL（CREATE OR REPLACE SEMANTIC VIEW）或 YAML，两者功能几乎对等、可相互转换，并可导出 Apache Ossie 格式分享给其他工具；更重要的是把定义放在 Git 中通过流水线部署。
- [36:23](https://youtu.be/SEtvVtmC9rs?t=2183) 查询 Semantic View 的主要方法是 SEMANTIC_VIEW() 子句，指定 DIMENSIONS 和 METRICS，输出可用于 joins、PIVOT 和 CTEs；Alternate Syntax 可像标准视图一样查询（指标用 AGG() 包裹），但不支持 joins、窗口函数、PIVOT、QUALIFY。
- [36:39](https://youtu.be/SEtvVtmC9rs?t=2199) Snowflake 根据定义自动生成 joins 和聚合；也可把 Semantic View 当普通表查询，指标用 AGGREGATE 函数包裹复用定义；Cortex Agents 和 BI 工具查询同一对象，所有人得到一致答案。

![The future of semantic context is interoperable](images/Day2-流水稿/f133.jpg)

画面 [34:56](https://youtu.be/SEtvVtmC9rs?t=2096)：The future of semantic context is interoperable

### DCM Projects 与 Horizon Context

- [37:06](https://youtu.be/SEtvVtmC9rs?t=2226) 如何从 Git 安全部署到 Dev/Test 和生产？答案是 DCM Projects；六个月前还没有好方法，只能推荐 dbt 的 Semantic View 包。
- [37:38](https://youtu.be/SEtvVtmC9rs?t=2258) Agents 和 dashboards 都依赖 Semantic Views，改动指标就是生产变更，需要与代码相同的工程纪律。
- [37:45](https://youtu.be/SEtvVtmC9rs?t=2265) DCM Projects 是 Snowflake 内置的 objects-as-code 方式，与 dbt 声明式理念相同：dbt 声明数据样子，DCM 声明周围对象（warehouses、roles、grants、semantic views）；通过 EXECUTE DCM PROJECT 的 PLAN → DEPLOY → TEST/PREVIEW 流程，目标对象包括 Warehouse、Tables、Tasks（可运行 dbt）、Semantic View、Roles & Grants。
- [38:11](https://youtu.be/SEtvVtmC9rs?t=2291) DCM Projects 可部署运行 dbt project 的 task；不写变更脚本，只为每个对象写一条声明式 DEFINE 语句。
- [38:26](https://youtu.be/SEtvVtmC9rs?t=2306) 运行 plan 时 Snowflake 将文件与账户实际状态对比，生成含 CREATE、ALTER、DROP 的计划，此时尚不做变更；计划像 pull request 一样可审阅，满意后运行 deploy，Snowflake 按正确顺序精确应用；同一批文件可部署到各环境，业务定义可像代码一样在 Git 中版本化并跨环境推广。
- [39:36](https://youtu.be/SEtvVtmC9rs?t=2376) Semantic Views 只是更大图景的一部分，这一层称为 Horizon Context：Collect → Enrich → Activate，Enrich 层包含 Cortex Sense*、Business Ontology*（governed business meaning）和 Semantic Views（executable analytical definitions），Activate 层通过 MCP 服务 ChatGPT、Claude、Cursor、Snowflake CoCo/CoWork 等第三方。[?]
- [39:48](https://youtu.be/SEtvVtmC9rs?t=2388) Collect 层从 Snowflake、Data Lake、SaaS 应用、其他数据库和 BI 工具汇聚元数据。
- [40:06](https://youtu.be/SEtvVtmC9rs?t=2406) Enrich 分三层：Semantic Views 定义可执行含义、Business Ontology 是业务知识图谱、Cortex Sense 从数据实际使用方式中自动发现上下文。
- [40:29](https://youtu.be/SEtvVtmC9rs?t=2429) Activate 层将同一份上下文提供给 Cortex Agents、CoCo、CoWork、BI 工具和第三方应用。
- [40:40](https://youtu.be/SEtvVtmC9rs?t=2440) 底层 Horizon Catalog 统一执行访问控制、数据保护和 AI guardrails，治理在 Snowflake 定义一次、处处生效。

![Build Governed Data Products For AI & BI](images/Day2-流水稿/f156.jpg)

画面 [39:15](https://youtu.be/SEtvVtmC9rs?t=2355)：Build Governed Data Products For AI & BI

### Cortex Sense：自动构建业务上下文

- [40:56](https://youtu.be/SEtvVtmC9rs?t=2456) Business Ontology 和 Cortex Sense 目前处于 private preview。
- [41:04](https://youtu.be/SEtvVtmC9rs?t=2464) 画面：Cortex Sense 连接 Redshift、Databricks、Power BI、dbt、Confluence；结构化知识含 Semantic views、Lineage 与查询模式、Schema Metadata；非结构化知识含 Cortex Search (PDFs)、SharePoint、Drive MCP、内部 Wiki/文档；业务逻辑含 Business Glossary（Knowledge Graph）和 Reusable Skills。
- [41:04](https://youtu.be/SEtvVtmC9rs?t=2464) 以上内容从 Horizon Context 持续索引，已有 2.4M 个概念。
- [41:07](https://youtu.be/SEtvVtmC9rs?t=2467) Semantic Views 和 Business Ontology 需手工或用 CoCo AI 构建，通常只能覆盖最重要的部分数据集；Cortex Sense 是后台运行时，自动填补缺口。
- [41:36](https://youtu.be/SEtvVtmC9rs?t=2496) Cortex Sense 从数据及实际使用方式自动构建业务上下文，第一天即可用，无需建模或设置，可配置更新刷新计划。
- [41:52](https://youtu.be/SEtvVtmC9rs?t=2512) 内部基准：Frontier Coding Agent + Snowflake SQL MCP 难问题准确率仅 24.1%，CoCo/CoWork 无语义模型 47.1%，加 Cortex Sense 达 86.3%。
- [41:57](https://youtu.be/SEtvVtmC9rs?t=2517) 成本对比：Frontier Coding Agent + SQL MCP 每 prompt $1.76、每月 $78.08；CoCo/CoWork $0.49/$18.81；CoCo/CoWork + Cortex Sense $0.59/$19.47，精度远高且成本相近。
- [42:06](https://youtu.be/SEtvVtmC9rs?t=2526) Cortex Sense 省去每次模型调用中昂贵的 schema 重新发现，降低成本与延迟，并通过自动元数据映射节省开发和分析时间。

![Context drives quality and token efficiency](images/Day2-流水稿/f163.jpg)

画面 [41:57](https://youtu.be/SEtvVtmC9rs?t=2517)：Context drives quality and token efficiency

### 演示：原始表 vs Semantic View

- [42:27](https://youtu.be/SEtvVtmC9rs?t=2547) 演示：Streamlit 应用用同一问题 'What is total revenue by customer segment?' 对比两个 agent。
- [42:46](https://youtu.be/SEtvVtmC9rs?t=2566) Agent 1 直接对 PROD.STG_* 原始表写 SQL；Agent 2 用 Cortex Analyst 基于受治理的 PROD.SALES_ANALYSIS semantic view 查询，结果不同。
- [43:17](https://youtu.be/SEtvVtmC9rs?t=2597) 结果：原始表 agent 得出总营收 $20,492,066（24.6s、1步、23k tokens）；语义视图 agent 得出 $16,364,942（22.6s、4步、136k tokens）。
- [43:41](https://youtu.be/SEtvVtmC9rs?t=2621) 差异原因：语义视图 agent 只统计 Completed 状态订单（官方营收定义），排除 In Transit/Returned；原始表 agent 统计所有订单，金额是错的。
- [43:47](https://youtu.be/SEtvVtmC9rs?t=2627) 没有语义视图的指令，agent 无法自行知道业务定义（如仅计已完成订单），这是原始表结果不可靠的根本原因。

### Business Ontology 与指标定义

- [44:12](https://youtu.be/SEtvVtmC9rs?t=2652) Snowflake 侧演示：Catalog explorer 显示 DEV schema（DE214 demo 的 dbt 开发目标），含 1 个已认证的 Semantic view SALES_ANALYSIS，并可开启 schema 监控。
- [44:14](https://youtu.be/SEtvVtmC9rs?t=2654) Business Ontology 为 private preview，即将进入 public preview。
- [44:22](https://youtu.be/SEtvVtmC9rs?t=2662) Business Ontology 顶层是 Domain（如 Sales），企业可有 finance、marketing、operations 等多个 domain，演示中只有一个 Retail Sales (UNIQUE) domain。
- [44:52](https://youtu.be/SEtvVtmC9rs?t=2692) 界面显示 18 个节点、24 个关系，节点包括 Average Order Value、Booked Sales、Campaign、Customer 等。
- [44:57](https://youtu.be/SEtvVtmC9rs?t=2697) Revenue 由 Booked Sales 派生，只统计 Completed 订单，因此 revenue recognition 非常重要。
- [45:17](https://youtu.be/SEtvVtmC9rs?t=2717) Revenue 节点还连接 Revenue Recognition Policy，可延伸到其他指标和定义。
- [45:24](https://youtu.be/SEtvVtmC9rs?t=2724) Revenue 定义为受治理的营收数字：仅 Completed 订单的 order header 总和，以 USD 计，Owner 为 Finance；SALES_ANALYSIS 语义视图、Cortex Analyst 和 CoCo 返回的都是这个数字。
- [45:34](https://youtu.be/SEtvVtmC9rs?t=2734) 该节点是 metric 类型，属 Retail Sales domain；可为指标添加同义词（如 sales、total revenue、recognised revenue），因为用 AI Agent 的人不一定输入准确词汇。
- [46:00](https://youtu.be/SEtvVtmC9rs?t=2760) 表达式：SUM(CASE WHEN status = 'Completed' THEN order_total ELSE 0 END)，这是业务定义映射到 Snowflake 实际数据的方式，本例映射到语义视图。
- [46:17](https://youtu.be/SEtvVtmC9rs?t=2777) 打开 SALES_ANALYSIS 语义视图可查看指标：TOTAL_REVENUE（仅 Completed，排除 In Transit 和 Returned）、ORDER_COUNT、Average Order Value 等，右侧 agent 用的正是这个公式。
- [46:20](https://youtu.be/SEtvVtmC9rs?t=2780) 语义视图概览：包含 Customer master data 和 ORDERS 表（含所有状态订单），Dimensions 4、Facts 1。
- [46:40](https://youtu.be/SEtvVtmC9rs?t=2800) 指标定义：Average order value 为 AVG(CASE WHEN status = 'Completed' THEN order_total END)，ORDER_COUNT 为 COUNT(CASE WHEN status = 'Completed' THEN order_id END)。
- [46:48](https://youtu.be/SEtvVtmC9rs?t=2808) Semantic View 演示确认：只计算 Completed 状态订单。

### Cortex Code / CoCo 能力与界面

- [46:53](https://youtu.be/SEtvVtmC9rs?t=2813) Cortex Code 是 Snowflake 中的生产力工具，带你从'我有一个想法'到'已构建并部署'。
- [47:13](https://youtu.be/SEtvVtmC9rs?t=2833) 无法用自然语言描述项目时 CoCo 可代劳；覆盖数据工程、机器学习、Agent 构建等任务，通过对话完成，并理解你的数据。
- [47:31](https://youtu.be/SEtvVtmC9rs?t=2851) 为什么选 Cortex Code 而非通用编码 Agent：了解你的数据和 Snowflake 环境，具备生产中安全使用数据的治理能力。
- [47:41](https://youtu.be/SEtvVtmC9rs?t=2861) Cortex Code 位于 Snowflake 安全边界内，除非故意导出，AI 和数据都不离开安全边界。
- [47:56](https://youtu.be/SEtvVtmC9rs?t=2876) 自带大量面向 Snowflake 的内置 Skills，也可自建 Skills，可在多个顶级前沿模型间选择。
- [48:06](https://youtu.be/SEtvVtmC9rs?t=2886) 市场不断有新模型，可为特定任务在顶级前沿模型和开源模型间选择。
- [48:23](https://youtu.be/SEtvVtmC9rs?t=2903) 数据工程内置 Skills：dbt Projects（在 Snowflake 上部署原生 dbt Projects）、Dynamic Tables（创建、调优、排查 target lag、refresh mode、增量化）、Openflow（连接器部署、配置、诊断与自定义 flow）、Snowpark（部署 Python 脚本——UDF、UDAF、UDTF 和存储过程）、DCM Projects（声明式基础设施管理）。
- [48:45](https://youtu.be/SEtvVtmC9rs?t=2925) 可选 CoCo CLI 或 CoCo Desktop；讲者偏爱 Desktop，全球客户也常使用 CoCo。
- [49:04](https://youtu.be/SEtvVtmC9rs?t=2944) 可用界面：CoCo CLI、Snowsight 中的 CoCo、CoCo Desktop & Mobile、VS Code 扩展、Claude Code 插件和 Excel 插件。
- [49:06](https://youtu.be/SEtvVtmC9rs?t=2946) CoCo 可作为 VS Code 或 Claude Code 插件安装；Excel 的 CoCo 插件最近进入 public preview，可在 Excel 体验中使用 Snowflake Compute 能力。

![Snowflake CoCo: The AI Coding Agent for Builders](images/Day2-流水稿/f211.jpg)

画面 [47:21](https://youtu.be/SEtvVtmC9rs?t=2841)：Snowflake CoCo: The AI Coding Agent for Builders

### 最佳实践：可复现性与 Skills

- [49:31](https://youtu.be/SEtvVtmC9rs?t=2971) 任何人都能写 prompt 得到结果，但专业人士要确保每次都正确，接下来讲最佳实践。
- [49:48](https://youtu.be/SEtvVtmC9rs?t=2988) 从最小化开始，从失败中迭代，不要一开始就过度设计；运行 prompt、观察 agent 出错处、再加一条规则（KISS）。
- [49:57](https://youtu.be/SEtvVtmC9rs?t=2997) 模型本身已很智能，只需告诉它无法自行推断的内容。
- [50:11](https://youtu.be/SEtvVtmC9rs?t=3011) 简洁是硬性约束，上下文窗口是共享的；质疑每句话 agent 是否真的需要。
- [50:17](https://youtu.be/SEtvVtmC9rs?t=3017) 可复现性是目标：Instructions、Skills 和 Tools 把个人经验转化为可重复的高质量结果。
- [50:27](https://youtu.be/SEtvVtmC9rs?t=3027) 始终保留 human in the loop，未经人工审批不要把数据或 pipeline 放到生产环境。
- [50:30](https://youtu.be/SEtvVtmC9rs?t=3030) Agents 不能替代生产级数据工程工具（部署或执行），也不应直接在生产环境做变更。
- [50:46](https://youtu.be/SEtvVtmC9rs?t=3046) One-Off 每次从头写 prompt、agent 重新摸索、猜表和逻辑、结果不同、重复消耗 credits；Reproducible 结果一致，并用 dbt 和 DCM 审查和部署。
- [50:46](https://youtu.be/SEtvVtmC9rs?t=3046) Reproducible 的构成：Instructions（AGENTS.md 中的标准）、Skills（可复用的成熟工作流）、Tools（受治理的 semantic views 和 MCP）。
- [50:48](https://youtu.be/SEtvVtmC9rs?t=3048) 没有结构就没有可复现性：每次从零开始，花更多 token、成本和时间，agent 会猜表；AI 本质上是非确定性的。
- [51:18](https://youtu.be/SEtvVtmC9rs?t=3078) AGENTS.md 保存约定、命令和项目结构，每个会话都加载；要保持简短，不超过 100 行。
- [51:34](https://youtu.be/SEtvVtmC9rs?t=3094) Tools 是 agent 执行动作的手段，如 MCP、Semantic Views、CLI 等。
- [51:47](https://youtu.be/SEtvVtmC9rs?t=3107) Skills 是可重复的工作流，只在任务需要时加载；讲者认为 Skills 是三要素中最强大的。
- [51:58](https://youtu.be/SEtvVtmC9rs?t=3118) 画面：Skill 目录结构——SKILL.md 必需（metadata + instructions），scripts、references、assets 为可选目录。
- [52:01](https://youtu.be/SEtvVtmC9rs?t=3121) Skill 本质是一个文件夹，可只有一个 SKILL.md，也可附加脚本、文档和模板等资源。
- [52:20](https://youtu.be/SEtvVtmC9rs?t=3140) 画面示例 pdf/SKILL.md：name 为 pdf，description 描述 PDF 提取、合并拆分、填表等能力，Markdown 含 Overview 和 Quickstart（PyPDF 代码示例）。
- [52:23](https://youtu.be/SEtvVtmC9rs?t=3143) SKILL.md 头部是 YAML frontmatter（name 和 description），后面是 Markdown 写的技能说明。

### Revenue Report Skill 现场演示

- [52:41](https://youtu.be/SEtvVtmC9rs?t=3161) 现场演示自建 Skill：Revenue Report（Revenue dashboard，governed）。
- [53:00](https://youtu.be/SEtvVtmC9rs?t=3180) Skill 定义：基于受治理的 semantic view UNIQUE_DEMO.PROD.SALES_ANALYSIS 构建 Snowflake Dashboard（.dash），支持 'by segment'、'by channel'、'monthly trend' 等焦点。
- [53:04](https://youtu.be/SEtvVtmC9rs?t=3184) 规则：每个 tile 只查询 UNIQUE_DEMO.PROD.SALES_ANALYSIS，指标用 AGG() 包裹，禁止硬编码数字，保存为 dashboards/revenue_&lt;focus>.dash。
- [53:04](https://youtu.be/SEtvVtmC9rs?t=3184) 要求使用内置的 /dashboard skill 创建并写入 .dash 文件。
- [53:09](https://youtu.be/SEtvVtmC9rs?t=3189) 演示：不写长脚本，直接打开 CoCo 调用该 Skill 并说 by segment。
- [53:24](https://youtu.be/SEtvVtmC9rs?t=3204) 布局：12 列栅格，第一行 header，第二行三个 scorecard（Total Revenue、Completed Orders、Avg Order Value），第三行月度趋势图和按 channel 环形图，第四行按 segment 条形图和明细表。
- [53:24](https://youtu.be/SEtvVtmC9rs?t=3204) 配色用 Snowflake 色板（primary #29B5E8、navy #11567F 等），同一 segment/channel 在所有 tile 中颜色一致。
- [53:42](https://youtu.be/SEtvVtmC9rs?t=3222) CoCo 加载 Skill、理解指令后开始任务：访问数据，可能调用其他 skills 构建报告。
- [53:51](https://youtu.be/SEtvVtmC9rs?t=3231) 用户给出 focus（如 by channel）时，保留第 1-2 行，第 3-4 行以该 focus 为主体。
- [54:15](https://youtu.be/SEtvVtmC9rs?t=3255) CoCo 显示每一步过程，如获取维度、访问 Semantic View。
- [54:31](https://youtu.be/SEtvVtmC9rs?t=3271) 建议把 AI 当作热情的实习生对待（有时会犯错）。
- [54:46](https://youtu.be/SEtvVtmC9rs?t=3286) 与 AI 和 CoCo 协作像当团队领导：有耐心、讲清楚需求，做错了就让 AI 修。
- [55:05](https://youtu.be/SEtvVtmC9rs?t=3305) 演示结果：成功构建并运行 Revenue by Segment dashboard。
- [55:20](https://youtu.be/SEtvVtmC9rs?t=3320) 结果与之前一致：Total revenue $16,364,942，Completed orders 39,968，Avg order value $409.45。
- [55:25](https://youtu.be/SEtvVtmC9rs?t=3325) dashboard 支持按 segment（如 Digital Native）筛选；含月度收入堆叠面积图和收入占比饼图。
- [55:49](https://youtu.be/SEtvVtmC9rs?t=3349) 总结：dbt 构建数据，Semantic Views 定义含义，DCM projects 安全部署，Cortex Code + skills 让一切可重复——这就是 Data Engineering for AI，全在一个平台。

### 问答：dbt 流行原因与 Ontology 价值

- [57:34](https://youtu.be/SEtvVtmC9rs?t=3454) 近一半 Snowflake 客户（约 45-46%）以某种形式的 dbt 使用 Snowflake，可在 Snowflake 内运行 dbt，也可用托管在外的 dbt Cloud。
- [57:49](https://youtu.be/SEtvVtmC9rs?t=3469) dbt 流行原因：遵循软件开发生命周期（SDLC）方法。
- [58:20](https://youtu.be/SEtvVtmC9rs?t=3500) Arthur 补充：SDLC 已存在几十年，但数据工程长期没得到应有重视，过去大家写 SQL 脚本并自己想办法管理。
- [58:45](https://youtu.be/SEtvVtmC9rs?t=3525) dbt 解决数据工程根本问题：让数据工程师直接利用软件工程已有方法，简化工作。
- [59:00](https://youtu.be/SEtvVtmC9rs?t=3540) dbt 支持 macros，可复用脚本片段而不必复制粘贴重复代码，也可创建模板。
- [59:31](https://youtu.be/SEtvVtmC9rs?t=3571) dbt 不限于 Snowflake，可在任何平台使用；因其流行，Snowflake 开发了 dbt projects。
- [59:46](https://youtu.be/SEtvVtmC9rs?t=3586) dbt projects 是托管在 Snowflake 上的 dbt，在 Snowflake 内使用无需单独 license。
- [1:00:39](https://youtu.be/SEtvVtmC9rs?t=3639) Arthur：小企业为单一业务线建 agent 可能不需要 Business Ontology；大型组织中不同人对定义有分歧时它就变得关键。
- [1:01:11](https://youtu.be/SEtvVtmC9rs?t=3671) 以 Snowflake 内部为例：客户对销售（辖区内组织）、财务（活跃合同方）、营销（可接收邮件的组织）含义各不相同，仅靠 Semantic Views 管理会非常复杂。
- [1:01:42](https://youtu.be/SEtvVtmC9rs?t=3702) Business Ontology 可可视化各领域的客户定义及其关联，并将定义落实到 Semantic Views，让 agent 和业务人员都理解报表和仪表盘该用什么。


## 2. Snowflake Search Stack：为 Agentic AI 检索非结构化数据

### 概要

主持人介绍下一场演讲：企业最有价值的信息往往在文档、图像等非结构化内容中，agent 需要在正确时机找到正确信息。Principal Solution Engineer Andrew Pietruschka（画面拼写）将讲解背后的 Snowflake Search Stack，包括非结构化数据的准备与丰富，以及面向 agent 和 RAG 用例的规模化可搜索方案。

### 开场与背景：非结构化数据战略

- [1:03:52](https://youtu.be/SEtvVtmC9rs?t=3832) Agent 需要一种方式在正确时刻找到正确信息。
- [1:03:57](https://youtu.be/SEtvVtmC9rs?t=3837) 介绍讲者 Andrew（画面拼写为 ANDREW PIETRUSCHKA），Snowflake Principal Solution Engineer，18 年行业经验；位于南澳大利亚阿德莱德，负责南澳客户。
- [1:04:12](https://youtu.be/SEtvVtmC9rs?t=3852) 演讲内容：从非结构化数据的准备与丰富，到面向 agent 和 RAG 用例的规模化可搜索化；主题为 Snowflake Search Stack，基于 Summit 上非结构化数据产品经理的演讲并做了扩展。
- [1:05:44](https://youtu.be/SEtvVtmC9rs?t=3944) 团队会在聊天区同步回答观众提问。
- [1:06:14](https://youtu.be/SEtvVtmC9rs?t=3974) 核心观点：没有数据战略就没有 AI 战略，而没有非结构化数据战略就没有完整的数据战略；多数企业已掌握结构化数据的战略，但合同、报告、通话转录、图像等非结构化数据部分通常缺失。
- [1:06:52](https://youtu.be/SEtvVtmC9rs?t=4012) 画面数据（IDC Global Datasphere, 2025）：90% 的企业数据是非结构化的，增速是结构化数据的 3 倍。
- [1:07:07](https://youtu.be/SEtvVtmC9rs?t=4027) 多数数据在首次使用后就进入 dark 状态，且几乎全部未被索引——索引不了就找不到，agent 也一样。
- [1:07:25](https://youtu.be/SEtvVtmC9rs?t=4045) 数据碎片化在 Sharepoint、GDrive、Confluence、Slack、S3、本地系统等多个系统中，形成 fragmented context 问题，agent 可能基于不同版本的'现实'运作。
- [1:07:40](https://youtu.be/SEtvVtmC9rs?t=4060) Snowflake 的价值在于打破结构化与非结构化数据源之间的壁垒。
- [1:07:55](https://youtu.be/SEtvVtmC9rs?t=4075) 画面演示 Same User, Same Agent, Complete World-view：结构化问题走 SQL（各地区营收），非结构化问题走 RETRIEVAL（EMEA 丢单原因：定价高出竞争对手 20%）。
- [1:08:15](https://youtu.be/SEtvVtmC9rs?t=4095) 演示第二个问题：为什么 EMEA 的 ACME 交易失败了——答案在通话转录和交易复盘文档中，agent 需检索正确片段并带引用总结。
- [1:08:34](https://youtu.be/SEtvVtmC9rs?t=4114) 本场目标：通过 Snowflake 统一的治理平台，让非结构化问题像结构化问题一样可靠；结构化侧用 semantic view，非结构化侧使用 Cortex（Cortex Search 等，画面未确认 [?]）。
- [1:09:05](https://youtu.be/SEtvVtmC9rs?t=4145) 单个 Cortex Agent 可自行决定哪类问题用哪个工具，并可组合多个工具回答复杂多步问题。
- [1:09:23](https://youtu.be/SEtvVtmC9rs?t=4163) 画面 Session Map：Part 1 The Search Stack（Full Text Search、Vector、Hybrid 及四种使用方式），Part 2 The Search Pipeline（Ingest → Parse → Materialise → Apply）；本段先深入 The Search Stack。

![The Snowflake Search Stack: Unstructured Data for Agentic AI at Scale](images/Day2-流水稿/f282.jpg)

画面 [1:03:35](https://youtu.be/SEtvVtmC9rs?t=3815)：The Snowflake Search Stack: Unstructured Data for Agentic AI at Scale

![THE SNOWFLAKE SEARCH STACK](images/Day2-流水稿/f286.jpg)

画面 [1:05:05](https://youtu.be/SEtvVtmC9rs?t=3905)：THE SNOWFLAKE SEARCH STACK

![There is no AI strategy without a data strategy.](images/Day2-流水稿/f294.jpg)

画面 [1:06:17](https://youtu.be/SEtvVtmC9rs?t=3977)：There is no AI strategy without a data strategy. There is no data strategy without an unstructured data strategy.

![State of Unstructured Data](images/Day2-流水稿/f295.jpg)

画面 [1:06:51](https://youtu.be/SEtvVtmC9rs?t=4011)：State of Unstructured Data

![Making Unstructured Data Agent-Ready](images/Day2-流水稿/f301.jpg)

画面 [1:07:55](https://youtu.be/SEtvVtmC9rs?t=4075)：Making Unstructured Data Agent-Ready

### Cortex Search：混合搜索原语

- [1:10:09](https://youtu.be/SEtvVtmC9rs?t=4209) 把非结构化数据变为可消费数据的核心能力是 Cortex Search。
- [1:10:19](https://youtu.be/SEtvVtmC9rs?t=4219) 四类输入：Structured（含文本列的表）、Text-heavy（文档、转录）、Visual-heavy（图像、扫描件、图表）、Multimodal（音视频，需转写或嵌入后使用）。
- [1:10:36](https://youtu.be/SEtvVtmC9rs?t=4236) 四类用例：Enterprise Chatbots、Document Research（合同、法务、尽职调查、合规）、AI Agents & RAG（Cortex Agents、Snowflake CoWork）、Knowledge Analytics。
- [1:11:06](https://youtu.be/SEtvVtmC9rs?t=4266) Full-Text Search：基于 token 匹配和倒排索引，适合精确关键词查找，SQL 示例 WHERE SEARCH(msg, 'Dev Days')。
- [1:11:18](https://youtu.be/SEtvVtmC9rs?t=4278) Vector search 基于嵌入相似度按距离排序；擅长语义，但对产品代码、名称等精确词条较弱。
- [1:11:32](https://youtu.be/SEtvVtmC9rs?t=4292) Cortex Search 是混合搜索：同时跑关键词和向量检索，融合后用语义 re-ranker 对头部结果重排，输入自然语言返回排名列表。
- [1:11:49](https://youtu.be/SEtvVtmC9rs?t=4309) 纯向量搜索会漏掉精确匹配，纯关键词搜索会漏掉语义；混合加 re-ranker 能同时覆盖两类场景。
- [1:12:01](https://youtu.be/SEtvVtmC9rs?t=4321) 例子：问 Dev Days 哪些 session 覆盖 AI，关键词搜索只能找到标题含 AI 的，向量搜索还能找到讲机器学习和 agent 的 session，混合重排把最相关的放到顶部。
- [1:12:25](https://youtu.be/SEtvVtmC9rs?t=4345) 自建混合搜索需要六个部件：embedding model、vector store、keyword engine、fusion logic、re-ranker 和同步 pipeline，每个都是可能的故障点；Cortex Search 是单一统一引擎，1 次调用，低延迟 &lt;500ms。
- [1:12:48](https://youtu.be/SEtvVtmC9rs?t=4368) Cortex Search 用单条语句即可创建，Snowflake 负责 embedding、索引、刷新和 serving。
- [1:13:00](https://youtu.be/SEtvVtmC9rs?t=4380) 自建 pipeline 还有治理成本：每个组件需要各自的安全模型，且往往各自保留一份内容副本。
- [1:13:12](https://youtu.be/SEtvVtmC9rs?t=4392) Cortex Search 运行在 Snowflake 账户内，复用统一的 role-based access control。
- [1:13:20](https://youtu.be/SEtvVtmC9rs?t=4400) 会写 SQL 就能创建服务，无需专门的搜索团队；也可通过 Snowsight UI 引导创建，或让 CoWork 帮忙构建。

![Session Map](images/Day2-流水稿/f306.jpg)

画面 [1:09:27](https://youtu.be/SEtvVtmC9rs?t=4167)：Session Map

![From Unstructured to Consumable Data](images/Day2-流水稿/f309.jpg)

画面 [1:10:10](https://youtu.be/SEtvVtmC9rs?t=4210)：From Unstructured to Consumable Data

![Search in Snowflake](images/Day2-流水稿/f312.jpg)

画面 [1:10:58](https://youtu.be/SEtvVtmC9rs?t=4258)：Search in Snowflake

![Native vs Assembled Pipelines](images/Day2-流水稿/f314.jpg)

画面 [1:12:25](https://youtu.be/SEtvVtmC9rs?t=4345)：Native vs Assembled Pipelines

### 向量、多索引与排序调优

- [1:13:40](https://youtu.be/SEtvVtmC9rs?t=4420) embedding 模型是影响相关性最大的单一杠杆；Cortex Search 提供托管 embedding 模型或自带向量两种选择。
- [1:13:56](https://youtu.be/SEtvVtmC9rs?t=4436) 四个托管模型——arctic-embed-m-v1.5（默认，768d，英文）、arctic-embed-l-v2.0（1024d，多语言）、arctic-embed-l-v2.0-8k（1024d，长上下文）、voyage-multilingual-2（1024d，多语言，最多 32,000 tokens 上下文）。
- [1:14:14](https://youtu.be/SEtvVtmC9rs?t=4454) 即使使用长上下文模型，仍建议 chunk 保持在约 512 tokens，较小的 chunk 检索更精确。
- [1:14:31](https://youtu.be/SEtvVtmC9rs?t=4471) Bring-Your-Own-Vectors：可用任意模型（Gemini、OpenAI、Cohere、Jina 或微调模型），向量存为 VECTOR 列并在 VECTOR INDEXES 中引用，索引时零 embedding 成本，叠加 Lexical Retrieval + Reranker，适用于领域微调 embedding 更优的场景，且仍可与关键词索引组合使用。
- [1:15:04](https://youtu.be/SEtvVtmC9rs?t=4504) Multi-Index Search Service：一个服务内对不同列采用不同索引方式，如产品目录中 name、sku 用 TEXT 精确匹配，description 和 review 用 VECTOR 语义匹配，brand 兼顾两者。
- [1:15:28](https://youtu.be/SEtvVtmC9rs?t=4528) 查询时可针对单个索引并加权，例如产品名称的匹配权重高于评论匹配；这也是 Snowflake 推荐用于分析型搜索的服务形态。
- [1:15:42](https://youtu.be/SEtvVtmC9rs?t=4542) 把用于过滤的列（如 region、document type）加为 attributes，便于查询和 agent 缩小搜索范围；每次查询只针对需要的索引可减少平台资源消耗。
- [1:16:00](https://youtu.be/SEtvVtmC9rs?t=4560) 索引建好后可按查询调优 ranking 而无需重建：numeric boost、time decay、component weights，diversity 参数防止一篇长文档占满结果。
- [1:16:27](https://youtu.be/SEtvVtmC9rs?t=4587) 合适的组合可保存为 named scoring profile 供所有应用和 agent 使用；可对单个查询关闭 re-ranker 降低延迟，但牺牲质量。

![Vectors Are Vectors](images/Day2-流水稿/f315.jpg)

画面 [1:13:39](https://youtu.be/SEtvVtmC9rs?t=4419)：Vectors Are Vectors

![Multi-Index Search Services](images/Day2-流水稿/f320.jpg)

画面 [1:14:58](https://youtu.be/SEtvVtmC9rs?t=4498)：Multi-Index Search Services

### 生产运维与成本治理

- [1:16:47](https://youtu.be/SEtvVtmC9rs?t=4607) 生产环境几乎免运维：设置 target lag 后服务自动从源刷新，类似 dynamic tables。
- [1:17:00](https://youtu.be/SEtvVtmC9rs?t=4620) 有 primary key 时每次刷新只处理变更，索引在后台自动压缩。
- [1:17:11](https://youtu.be/SEtvVtmC9rs?t=4631) Auto-Suspend & Auto-Resume（public preview）：30 分钟无查询后停止服务，下次查询自动恢复，恢复后首次查询需等待。
- [1:17:26](https://youtu.be/SEtvVtmC9rs?t=4646) Request Logging（public preview）：每次查询及其延迟写入 event table，用于分析查询模式。
- [1:17:36](https://youtu.be/SEtvVtmC9rs?t=4656) 治理提醒：Cortex Search 以 owner's rights 运行，对服务有 USAGE 权限的人可看到索引全部内容，授权需与源文档同等谨慎。
- [1:17:51](https://youtu.be/SEtvVtmC9rs?t=4671) 成本四部分：warehouse 仅在源数据变更刷新时消耗 credits；Embeddings 按 token 计费且只对新增或变更的行收费。
- [1:18:08](https://youtu.be/SEtvVtmC9rs?t=4688) Serve 按索引数据每 GB 每月计费，只要服务存在就收费即使无人查询——最需要关注的成本项，也是 Auto-Suspend 重要的原因；第四部分是索引存储，按标准费率计费。

![Running It In Production](images/Day2-流水稿/f330.jpg)

画面 [1:16:45](https://youtu.be/SEtvVtmC9rs?t=4605)：Running It In Production

### 四种使用方式：Interactive 与 Batch

- [1:18:43](https://youtu.be/SEtvVtmC9rs?t=4723) 四种使用方式：Interactive Search（亚秒级混合检索，RAG、Enterprise Search、Catalog Search）、Batch Search（高吞吐离线匹配，实体解析、打标签、去重）、Analytical Search（SQL 全语料聚合分析）、Federated Retrieval（Cortex Agent 跨多源检索）；共用同一引擎。
- [1:19:49](https://youtu.be/SEtvVtmC9rs?t=4789) Federated Retrieval 还可使用 Cortex Knowledge Extensions（Snowflake Marketplace 专有数据），后面详讲。
- [1:20:04](https://youtu.be/SEtvVtmC9rs?t=4804) Interactive Search 三步：Create Service（单条 SQL DDL）、Build Index（支持 Multi-Index 和自带向量）、Query Service（REST endpoint、Python 或 SQL）。
- [1:20:20](https://youtu.be/SEtvVtmC9rs?t=4820) SQL 侧可用 CORTEX_SEARCH_RETRIEVE 直接跑低延迟检索；SEARCH_PREVIEW 函数可用于测试验证，生产环境使用 API、Python 或 retrieve。
- [1:20:45](https://youtu.be/SEtvVtmC9rs?t=4845) 三种部署模式：Search Direct（App 直接调用，搜索栏/知识库）、Agent + Search（经典 RAG）、Agent + Search + CoWork（零代码，即开即得带引用和可视化的聊天界面）。
- [1:21:54](https://youtu.be/SEtvVtmC9rs?t=4914) Batch Search 解决杂乱记录问题：供应商名称多种拼写、地址错别字、产品描述与主目录不匹配。
- [1:22:08](https://youtu.be/SEtvVtmC9rs?t=4928) CORTEX_SEARCH_BATCH 是表函数，与杂乱记录表 join，一条 SQL 让每行匹配搜索服务，支持数百万次查询。
- [1:22:25](https://youtu.be/SEtvVtmC9rs?t=4945) Batch Search 三大特性：复用同一搜索服务、在独立于交互式检索的计算上运行、服务被挂起时仍可运行；实现上是 lateral join，返回每行的 top 匹配及分数，结果为可过滤的表。
- [1:23:02](https://youtu.be/SEtvVtmC9rs?t=4982) 增加副本数可缩短运行时间，但总成本不变（机器小时数相同）；不走 re-ranker，query embedding 仍计费。
- [1:23:29](https://youtu.be/SEtvVtmC9rs?t=5009) 若查询量在 2000 条以内，交互式 API 可能更快，Batch Search 真正面向大规模批处理。

![The Cortex Search Stack](images/Day2-流水稿/f331.jpg)

画面 [1:18:42](https://youtu.be/SEtvVtmC9rs?t=4722)：The Cortex Search Stack

### Analytical Search：穷尽式分析

- [1:23:40](https://youtu.be/SEtvVtmC9rs?t=5020) Analytical Search 覆盖 RAG 无法覆盖的场景。
- [1:23:46](https://youtu.be/SEtvVtmC9rs?t=5026) 标准 RAG 只返回 top 若干段落让模型总结，适合『政策说了什么』，但对『去年有多少起事故』『列出所有含某条款的合同』『过去两年趋势如何』等需要全部相关文档的问题会失效。
- [1:24:16](https://youtu.be/SEtvVtmC9rs?t=5056) 只取 top 10 段落做总结会给出自信但不完整的答案，Analytical Search 用 SQL 计算做穷尽式搜索解决。
- [1:24:29](https://youtu.be/SEtvVtmC9rs?t=5069) 通过 Cortex Agents 开启，目前为 public preview 且默认关闭，需在 agent 中显式声明使用。
- [1:24:44](https://youtu.be/SEtvVtmC9rs?t=5084) agent 会先展示计划供用户检查范围和过滤条件，再分两阶段执行：第一阶段用 Cortex Search 把语料剪枝到相关文档。
- [1:24:59](https://youtu.be/SEtvVtmC9rs?t=5099) 第一阶段采用 Adaptive Depth：只要结果保持相关就持续检索，不相关时停止，而不是固定取 top 10。
- [1:25:14](https://youtu.be/SEtvVtmC9rs?t=5114) 第二阶段用 SQL 调用 AI 函数：AI filter 逐文档检查条件，AI extract 提取字段，AI summarize 总结，SQL 做计数和趋势分析。
- [1:25:33](https://youtu.be/SEtvVtmC9rs?t=5133) 代价：多数运行耗时 2 到 6 分钟，不能给出聊天速度的答案，但能回答 RAG 答不了的问题。
- [1:26:06](https://youtu.be/SEtvVtmC9rs?t=5166) 能给出『800 多份文档中 42% 提到 X，且从 Q3 起呈上升趋势』这样的答案，因为穷尽了全集并计算。
- [1:26:26](https://youtu.be/SEtvVtmC9rs?t=5186) Cortex Agent 会自动选路径：简单问题走快速检索，只有需要全语料回答的问题才触发 Analytical Search 循环。
- [1:26:44](https://youtu.be/SEtvVtmC9rs?t=5204) 实践建议一：使用 Multi-Index Search Service 并允许 agent 检索最多 1000 条结果，Adaptive Depth 只会按需使用。
- [1:26:53](https://youtu.be/SEtvVtmC9rs?t=5213) 实践建议二：写好 column descriptions，agent 依赖它们决定过滤和提取什么，文档称这是对质量影响最大的事情。
- [1:27:08](https://youtu.be/SEtvVtmC9rs?t=5228) Nikolai 在 Summit 的对比图：四种方法（Claude Code、Cortex Code、标准 RAG agent、带 Analytical Search 的 Cortex Agent）都跑在 Claude Opus 4.6 上，差异来自方法而非模型。

![From Retrieval to Analysis](images/Day2-流水稿/f350.jpg)

画面 [1:25:52](https://youtu.be/SEtvVtmC9rs?t=5152)：From Retrieval to Analysis

![Quality State-of-the-art Multi-hop Reasoning over Unstructured Data](images/Day2-流水稿/f351.jpg)

画面 [1:27:11](https://youtu.be/SEtvVtmC9rs?t=5231)：Quality State-of-the-art Multi-hop Reasoning over Unstructured Data

### Benchmark 结果与 Analytical Search

- [1:27:11](https://youtu.be/SEtvVtmC9rs?t=5231) 画面数据：OfficeQA Pro 上 Cortex Agent 71.1%，对比 Claude Code 63.0%、Cortex Code 65.0%、RAG 67.1%，报告基线 54.1%
- [1:27:11](https://youtu.be/SEtvVtmC9rs?t=5231) Logistics Documents 上 Cortex Agent 66.7%，RAG 仅 5.6%；arXiv Papers 上 Cortex Agent 71.3%，RAG 仅 17.2%
- [1:27:39](https://youtu.be/SEtvVtmC9rs?t=5259) Logistics 和 arXiv 两个数据集用 LLM judge 加 list F1 评分，奖励找全正确项且不引入错误项，对应『列出所有』类问题
- [1:27:59](https://youtu.be/SEtvVtmC9rs?t=5279) 标准 RAG 在这两个新用例上仅得 5.6%–17.2%，正是 top 10 检索失败模式：没检索到的内容无法列出
- [1:28:14](https://youtu.be/SEtvVtmC9rs?t=5294) 编码类 agent 表现更好，约 46%–60%，原因可能是 grep 能看到每个文件，但它只匹配字符串而非语义
- [1:28:27](https://youtu.be/SEtvVtmC9rs?t=5307) Analytical Search 得分 66%–71%，因为它先搜索找出相关集合，再在其上提取和计数
- [1:28:37](https://youtu.be/SEtvVtmC9rs?t=5317) OfficeQA Pro 使用严格的确定性评判器、无误差容限；各方法都超过基线但差距较小
- [1:28:48](https://youtu.be/SEtvVtmC9rs?t=5328) 标准 RAG 对很多问题已经够用，agent 只在需要时切换到 Analytical Search；当问题需要整个语料时，方法比所用模型更重要

![Quality State-of-the-art Multi-hop Reasoning over Unstructured Data](images/Day2-流水稿/f351.jpg)

画面 [1:27:11](https://youtu.be/SEtvVtmC9rs?t=5231)：Quality State-of-the-art Multi-hop Reasoning over Unstructured Data

### Federated Retrieval 多源检索

- [1:29:02](https://youtu.be/SEtvVtmC9rs?t=5342) 第四个模态：Federated Retrieval，不是产品或功能命名，而是描述 Cortex Agent 从多个来源回答
- [1:29:12](https://youtu.be/SEtvVtmC9rs?t=5352) 单个 agent 可同时挂载一个或多个 Cortex Search services 和一个或多个 Semantic Views，为问题的每部分选择正确的来源和工具
- [1:29:35](https://youtu.be/SEtvVtmC9rs?t=5375) 可接入 Search Services、Semantic Views、Knowledge Extensions、MCP；Knowledge Extensions 让提供方通过 marketplace 共享 search service，授权的第三方内容可与自有数据并排检索
- [1:29:47](https://youtu.be/SEtvVtmC9rs?t=5387) Snowflake 管理的 MCP server 可将同样的服务甚至整个 Cortex Agent 暴露给 Snowflake 之外的 agent
- [1:29:56](https://youtu.be/SEtvVtmC9rs?t=5396) 以 Acme EMEA 问题为例：可在同一答案中综合 CRM、通话转录和授权的 market feed，且全部由 Snowflake 治理

### Search Pipeline 与两类输出

- [1:30:10](https://youtu.be/SEtvVtmC9rs?t=5410) 进入第二部分 The Search Pipeline：第一部分假设内容已建好索引，现在讲如何把数据带上平台
- [1:30:24](https://youtu.be/SEtvVtmC9rs?t=5424) 团队起步时面临三个问题：没人有非结构化文档的完整清单；parsing、chunking、embedding、indexing 由不同工具完成，如何处理数千万文件；如何连接 SharePoint、S3、Slack 等各有 API 和认证方式的系统
- [1:30:54](https://youtu.be/SEtvVtmC9rs?t=5454) 并非所有数据和用例都相同，unstructured data pipeline 需要产出两类输出
- [1:30:55](https://youtu.be/SEtvVtmC9rs?t=5455) 画面显示 pipeline：Ingest → Transform → Transform → Materialise → Apply，输出分 Queryable（提取的实体和属性落到 Snowflake 表，可与结构化数据 join，支持分析和 BI）和 Searchable（向量、索引、自然语言）
- [1:31:03](https://youtu.be/SEtvVtmC9rs?t=5463) Queryable 输出是结构化的：从文档（如设备检查报告）中提取 failure mode、asset ID 等实体和属性，落到普通关系表
- [1:31:24](https://youtu.be/SEtvVtmC9rs?t=5484) Searchable 输出是 chunk 文本，供 Cortex Search service 使用，支持 agent 和 copilot 的自然语言检索
- [1:31:33](https://youtu.be/SEtvVtmC9rs?t=5493) 大多数真实用例需要两类输出；示例中对同一批检查报告，一次搜索查『北海的轴承磨损』，一条 SQL 统计故障阀 [?] 数量
- [1:31:50](https://youtu.be/SEtvVtmC9rs?t=5510) 判断准则：用户会用自己的话提问的内容需要 Searchable；需要计数、聚合、过滤、可视化的内容应提取到表中
- [1:32:07](https://youtu.be/SEtvVtmC9rs?t=5527) Pipeline 第一步往往最简单：文件已在 AWS S3、Azure Blob 或 Google Cloud Storage 中时无需搬移，创建 external stage、开启 directory tables、使用 file references 即可（in-place, zero-copy）
- [1:32:22](https://youtu.be/SEtvVtmC9rs?t=5542) 文件保留在原有存储管控下，directory table 维护文件清单，回答『我们有哪些文件』这一首要问题
- [1:32:41](https://youtu.be/SEtvVtmC9rs?t=5561) 若文档不在普通对象存储中，可使用 Snowflake Openflow（基于 Apache NiFi 构建的数据集成服务）
- [1:32:53](https://youtu.be/SEtvVtmC9rs?t=5573) Openflow 为 SharePoint、Google Drive、Slack、Box 等提供开箱即用的连接器，各连接器有可直接打通到 Cortex Search Service 的变体
- [1:33:08](https://youtu.be/SEtvVtmC9rs?t=5588) Openflow 会摄取文件、解析、分块并构建搜索索引；SharePoint、Drive、Slack 变体还能同步文档权限
- [1:33:24](https://youtu.be/SEtvVtmC9rs?t=5604) 文件进入平台后可用 Snowflake AI 函数转化内容：AI_PARSE_DOCUMENT 做文本与版面提取，AI_TRANSCRIBE 将音频转文字
- [1:33:39](https://youtu.be/SEtvVtmC9rs?t=5619) AI_EXTRACT 提取定义字段，AI_CLASSIFY 按类型或主题给文档打标签
- [1:33:46](https://youtu.be/SEtvVtmC9rs?t=5626) AI_COMPLETE 处理其他任务含多模态输入；图像和视频可直接用 AI_EMBED 和 AI_MULTI-EMBED 生成向量，作为自带向量索引
- [1:34:01](https://youtu.be/SEtvVtmC9rs?t=5641) 所有这些函数都以 SQL 运行，可轻松嵌入现有数据管道和调度
- [1:34:12](https://youtu.be/SEtvVtmC9rs?t=5652) 整页流程总结：Ingest（External Stage、Internal Stage、Openflow）→ Transform（解析与 AI 函数富化）→ Materialize（Cortex Search 的 Searchable 数据或表/视图的 Queryable 数据）→ Apply（Agents、应用、Dashboards）
- [1:34:45](https://youtu.be/SEtvVtmC9rs?t=5685) 整个流程从摄取到 agent 都在 Snowflake 平台内，统一治理与成本模型，无需交付到其他平台，更易管理

![Native Unstructured Data Processing](images/Day2-流水稿/f377.jpg)

画面 [1:34:09](https://youtu.be/SEtvVtmC9rs?t=5649)：Native Unstructured Data Processing

### 三条落地路径与演示

- [1:35:00](https://youtu.be/SEtvVtmC9rs?t=5700) 第一条路径：Openflow Cortex Connector 从 SharePoint 等源拉取文件到 external stage，解析并构建 Cortex Search service，只需配置无需写代码
- [1:35:20](https://youtu.be/SEtvVtmC9rs?t=5720) 该路径适合位于 SaaS 或其他不易访问的专有工具中的内容
- [1:35:30](https://youtu.be/SEtvVtmC9rs?t=5730) 视频演示：在 Snowsight 的 Openflow UI 中进入 Connector Catalog 选择 SharePoint connector 和 runtime
- [1:35:42](https://youtu.be/SEtvVtmC9rs?t=5742) 选择了可索引到 Cortex Search 并同步文档权限的变体，NiFi canvas 上已有多个预构建步骤和逻辑
- [1:36:01](https://youtu.be/SEtvVtmC9rs?t=5761) 配置 SharePoint 站点、目标 database 和 schema 后启动 connector，自动摄取文件及权限、解析分块并创建 Cortex Search service
- [1:36:16](https://youtu.be/SEtvVtmC9rs?t=5776) 第一条路径无需编写或维护任何 pipeline 代码，全部由开箱即用的 connector 处理
- [1:36:22](https://youtu.be/SEtvVtmC9rs?t=5782) 第二条路径最容易上手：对已在 stage 中的文件原地创建搜索服务，External Stage 无需复制数据（in-place, no copy）
- [1:36:49](https://youtu.be/SEtvVtmC9rs?t=5809) 演示：在 Cortex Search Service Wizard 中从存放 PDF 的 stage 创建服务，先选择 role、warehouse 和数据源 stage
- [1:37:03](https://youtu.be/SEtvVtmC9rs?t=5823) 选择并预览要索引的文件，示例是 PDF 格式的美国 10K 表格，做 text embedding，并启用增量更新
- [1:37:07](https://youtu.be/SEtvVtmC9rs?t=5827) 配置自动化处理：指定目标 schema（TEMP_NSCHOLZ）、新对象前缀（demo），chunking 策略 Split by page 并可设 overlap，系统自动创建存储解析内容的表
- [1:37:11](https://youtu.be/SEtvVtmC9rs?t=5831) 配置搜索服务：Target Lag（画面显示 12 小时）、embedding 模型 snowflake-arctic-embed-v1.5、索引用 warehouse 及 auto suspend
- [1:37:29](https://youtu.be/SEtvVtmC9rs?t=5849) 点击 Create 后服务开始构建，可在 Query History 跟踪进度，从非结构化文档到可工作的搜索服务只需几分钟
- [1:37:46](https://youtu.be/SEtvVtmC9rs?t=5866) 第三条路径是 Analytical Search Layer：同一个 Cortex Search Service 加上 AI Extract、Classify、Complete，把结构化属性写入表，agent 同时跨可搜索与可查询数据工作
- [1:38:07](https://youtu.be/SEtvVtmC9rs?t=5887) 演示用 CoWork 分屏展示：左侧 thinking and planning，右侧 response，Cortex agent 选择 analytical search 对生物分子研究数据集做多步推理
- [1:38:22](https://youtu.be/SEtvVtmC9rs?t=5902) 演示为加速播放，真实运行通常需要约 2 到 6 分钟
- [1:38:32](https://youtu.be/SEtvVtmC9rs?t=5912) 提问内容：基于一批非结构化论文，分析生物分子研究领域随时间的趋势
- [1:38:41](https://youtu.be/SEtvVtmC9rs?t=5921) agent 先展示执行计划，再对结果集做剪枝，然后通过 SQL 调用 AI 函数
- [1:38:52](https://youtu.be/SEtvVtmC9rs?t=5932) 响应是基于全部相关文档（而非仅 top 结果）生成的 2025 年逐月出版物图表，如 Topic Evolution Insights 所示

![Running It In Production](images/Day2-流水稿/f330.jpg)

画面 [1:16:45](https://youtu.be/SEtvVtmC9rs?t=4605)：Running It In Production

### 三条原则与 Getting Started

- [1:39:04](https://youtu.be/SEtvVtmC9rs?t=5944) 三条非结构化数据策略：Solve First. Scale Second. / Index to search. Structure to query. Connect the rest. / Governance follows intelligence, not just the file.
- [1:39:09](https://youtu.be/SEtvVtmC9rs?t=5949) 第一条原则：先选一个重要的非结构化语料和问题验证价值，再去构建整个平台
- [1:39:20](https://youtu.be/SEtvVtmC9rs?t=5960) 第二条原则：并非所有内容都应进 Cortex Search 索引，有些应进表、有些留在原地由 agent 通过合适模式访问
- [1:39:37](https://youtu.be/SEtvVtmC9rs?t=5977) 第三条原则：内容被索引和抽取后，派生数据需要与源文档相同的治理，要考虑谁能查询服务而不只是谁能打开文件
- [1:39:52](https://youtu.be/SEtvVtmC9rs?t=5992) 三条原则都不需要大项目启动，只需一个好用例加上端到端认真做的纪律
- [1:40:00](https://youtu.be/SEtvVtmC9rs?t=6000) Getting Started 三步：Bring in some sample documents / Create a Search Service, try some AI Functions / Attach to an agent and launch in CoWork
- [1:40:17](https://youtu.be/SEtvVtmC9rs?t=6017) 建议：用自己已知答案的真实文档来验证，这是判断非结构化管线结果是否符合预期最快的方法

### Q&A：评估与数据新鲜度

- [1:41:33](https://youtu.be/SEtvVtmC9rs?t=6093) 观众提问：创建 agent 或 RAG 后，如何评估性能或准确率？
- [1:41:57](https://youtu.be/SEtvVtmC9rs?t=6117) Andrew 回答：Snowflake 内置评估能力，搭建 Cortex Agent 做 RAG 用例时应同时准备配套的评估数据集
- [1:42:12](https://youtu.be/SEtvVtmC9rs?t=6132) 从已知用例出发，可通过 Cortex Agent 接口设置评估，持续监控 agent 的漂移（drift）和性能
- [1:42:32](https://youtu.be/SEtvVtmC9rs?t=6152) Snowflake 还提供了与评估配套的模型（语音被截断）[?]
- [1:42:42](https://youtu.be/SEtvVtmC9rs?t=6162) 评估可衡量答案的 groundedness 与准确性，给 Cortex Agent 挂接 Cortex Search 作为工具时，也应同步建立评估数据集并持续跟踪
- [1:42:57](https://youtu.be/SEtvVtmC9rs?t=6177) 评估可以定期运行，也可随用例变复杂、问题变化逐步扩充新的评估数据集
- [1:43:44](https://youtu.be/SEtvVtmC9rs?t=6224) 观众提问：当文档持续新增或更新时，如何确保 Cortex Search 返回最新信息？
- [1:43:55](https://youtu.be/SEtvVtmC9rs?t=6235) Andrew 回答：首先将 target lag 设置为符合用例的值，若文档更新不频繁就不需要激进的 target lag
- [1:44:06](https://youtu.be/SEtvVtmC9rs?t=6246) UI 会提供 Cortex Search 服务的运行统计，包括 target lag 和索引状态等信息
- [1:44:35](https://youtu.be/SEtvVtmC9rs?t=6275) 若源数据经常变化就设置更激进的 target lag；月度报告之类的文件夹不需要 60 分钟这样的 target lag，应按用例调整
- [1:44:50](https://youtu.be/SEtvVtmC9rs?t=6290) 可查看 Cortex Search 服务保留的日志，通过 UI 或直接查询 logging tables 了解服务当前状态
- [1:45:38](https://youtu.be/SEtvVtmC9rs?t=6338) Andrew 举例：医疗等行业有预构建的生物医学研究（语音识别，具体名称 [?]）等 Knowledge Extensions


## 3. 在 Snowflake 上构建、接地与评估 AI Agents

### 概要

Sujan Ghosh（Principal Support Engineer）讲解如何构建、运行并评估 Cortex AI agents，重点在于如何评估和观察 agent，覆盖工具搭建、生产运行与 AI 可观测性。

### 主旨与议程

- [1:48:44](https://youtu.be/SEtvVtmC9rs?t=6524) 本场主旨：如何评估和观察 AI agents
- [1:48:51](https://youtu.be/SEtvVtmC9rs?t=6531) Agenda 四部分：Building the agent's tools（Semantic view 管数据、Cortex Search 管文档/属性/过滤）、Running the agent（工具与指令、带 alias 的版本、按角色控制访问）、AI observability and evaluation（监控 agent 活动、构建测试数据集、衡量答案准确性）、Takeaways
- [1:49:08](https://youtu.be/SEtvVtmC9rs?t=6548) 第三部分讲如何运行 agent，并借助 observability 和 evaluation 追踪、评估 agent 的每一步
- [1:49:18](https://youtu.be/SEtvVtmC9rs?t=6558) 最后讲如何在你已有的项目中实现同样的方案

![BUILDING, GROUNDING AND EVALUATING AI AGENTS ON SNOWFLAKE](images/Day2-流水稿/f454.jpg)

画面 [1:48:18](https://youtu.be/SEtvVtmC9rs?t=6498)：BUILDING, GROUNDING AND EVALUATING AI AGENTS ON SNOWFLAKE

### Cortex Agents 是什么

- [1:49:26](https://youtu.be/SEtvVtmC9rs?t=6566) Agent 对每个问题的循环流程：Question（用户提问）→ Plan（选择哪些工具）→ Call a tool（SQL、search 等）→ Read result（证据是否足够）→ Answer（组合答案并引用来源）
- [1:49:26](https://youtu.be/SEtvVtmC9rs?t=6566) 通过 YAML / JSON 定义 agent spec：Model 指定编排用 LLM（如 auto 或 claude-sonnet-4-6）；Instructions 分三类：system（角色定位）、orchestration（工具路由）、response（输出格式）
- [1:49:29](https://youtu.be/SEtvVtmC9rs?t=6569) Cortex Agents 是一个 LLM orchestrator，是 Snowflake 中的一个对象，自带 RBAC、版本和 traces

![What is a Cortex Agent?](images/Day2-流水稿/f460.jpg)

画面 [1:49:26](https://youtu.be/SEtvVtmC9rs?t=6566)：What is a Cortex Agent?


## 4. Cortex Analyst：基于语义视图的 Text-to-SQL

### 概要

介绍 Cortex Analyst 如何处理数值型结构化数据：将英文问题生成 SQL 并在数仓执行。SQL 生成的可靠性来自 semantic view，它保存业务术语、关系、指标等，确保重复问题得到确定性答案。

### Cortex Analyst 与 semantic view

- [1:51:44](https://youtu.be/SEtvVtmC9rs?t=6704) Agent 首先要处理数值型数据，如 Oracle、Snowflake 等结构化数据库中的数据，需要 Cortex Analyst 来分析
- [1:52:05](https://youtu.be/SEtvVtmC9rs?t=6725) Cortex Analyst 将用户的英文提问生成 SQL，并在数仓（warehouse）中执行并返回结果
- [1:52:25](https://youtu.be/SEtvVtmC9rs?t=6745) SQL 生成的关键在于 semantic view，包含业务名称、术语、关系、表、指标和维度，相当于业务数据的蓝图（blueprint）
- [1:52:48](https://youtu.be/SEtvVtmC9rs?t=6768) 组织使用的业务术语、同义词、已验证查询等以 YAML 文件形式捕获在 semantic view 中
- [1:53:02](https://youtu.be/SEtvVtmC9rs?t=6782) 使用 semantic view 的原因：同一问题被反复提问时应返回相同的确定性答案，而不是猜测

![Tool: Cortex Analyst and semantic views](images/Day2-流水稿/f462.jpg)

画面 [1:51:46](https://youtu.be/SEtvVtmC9rs?t=6706)：Tool: Cortex Analyst and semantic views

![Tool: Cortex Sense, Business Ontology and Semantic Views](images/Day2-流水稿/f464.jpg)

画面 [1:53:14](https://youtu.be/SEtvVtmC9rs?t=6794)：Tool: Cortex Sense, Business Ontology and Semantic Views


## 5. Cortex Sense 与 Business Ontology：三层互补的语义建模

### 概要

针对为所有表手工创建 semantic view 不可行的问题，Snowflake 推出 Cortex Sense 和 Business Ontology 两个新功能（当天进入 public preview）。三个层级互补、可按任意顺序采用：Cortex Sense 从整个数据资产推断上下文，Business Ontology 审批并拥有业务含义，Semantic Views 执行受治理的计算。

### 三层互补架构与新产品发布

- [1:53:14](https://youtu.be/SEtvVtmC9rs?t=6794) 画面总结三层互补、可任意顺序采用：Cortex Sense 负责在全数据资产推断上下文，Business Ontology 负责审批并拥有业务含义，Semantic Views 负责执行受治理的计算
- [1:53:14](https://youtu.be/SEtvVtmC9rs?t=6794) Cortex Agent 从三层获取：inferred context、approved definitions、computed metrics（GA）
- [1:53:21](https://youtu.be/SEtvVtmC9rs?t=6801) 讲者提出疑问：表和 schema 那么多，不可能为每张表都创建 semantic view
- [1:53:34](https://youtu.be/SEtvVtmC9rs?t=6814) 为此 Snowflake 推出新功能 Cortex Sense 和 Business Ontology，今天刚进入 public preview 并陆续推出，预计到一月中旬对所有客户完全可用

![Tool: Cortex Sense, Business Ontology and Semantic Views](images/Day2-流水稿/f464.jpg)

画面 [1:53:14](https://youtu.be/SEtvVtmC9rs?t=6794)：Tool: Cortex Sense, Business Ontology and Semantic Views

### Cortex Sense 与 Business Ontology 定位

- [1:53:58](https://youtu.be/SEtvVtmC9rs?t=6838) Cortex Sense 解决的场景：Agent 被问到 semantic view 中未捕获的问题时，由 Cortex Sense 帮助回答
- [1:54:14](https://youtu.be/SEtvVtmC9rs?t=6854) Cortex Sense 是业务文档、会议页面、查询历史、dashboard、transformation、已有 semantic view 和 business ontology 的仓库，从中学习并猜测答案
- [1:54:30](https://youtu.be/SEtvVtmC9rs?t=6870) Cortex Sense 通过阅读所有文档学习，将 draft ontology 呈现给 Business Ontology
- [1:54:45](https://youtu.be/SEtvVtmC9rs?t=6885) Business Ontology 是定义所有业务术语的单一仓库，是业务实体及其关系的受治理模型，以概念化、有组织的方式覆盖整个业务域

![Tool: Cortex Sense, Business Ontology and Semantic Views](images/Day2-流水稿/f464.jpg)

画面 [1:53:14](https://youtu.be/SEtvVtmC9rs?t=6794)：Tool: Cortex Sense, Business Ontology and Semantic Views

### 查询流程与规模化优势

- [1:55:09](https://youtu.be/SEtvVtmC9rs?t=6909) 查询流程：用户提问后先看术语是否存在于 Business Ontology，存在则走 Semantic View 生成 SQL 并在 warehouse 上执行
- [1:55:31](https://youtu.be/SEtvVtmC9rs?t=6931) 如果术语不在 Business Ontology 中，则转到 Cortex Sense，它已对整个仓库建立索引，agent 从中获取线索回答问题
- [1:55:52](https://youtu.be/SEtvVtmC9rs?t=6952) 三者结合的优势：帮助 agent 回答任意 ad-hoc 问题，并让 semantic view 能扩展到海量数据
- [1:56:07](https://youtu.be/SEtvVtmC9rs?t=6967) 当有数千张表、大量非结构化文档时，不可能为每个 schema 建 semantic model，此时 Cortex Sense 帮助规模化
- [1:56:28](https://youtu.be/SEtvVtmC9rs?t=6988) 性能也更好：Cortex 引擎只使用单一索引，没有 subagent 参与，因此没有多 subagent 带来的延迟，回答更快
- [1:56:46](https://youtu.be/SEtvVtmC9rs?t=7006) 结论：需要规模化并在不同团队间共享同一套术语时，就应使用 Cortex Sense 和 Business Ontology

![Tool: Cortex Search and RAG](images/Day2-流水稿/f466.jpg)

画面 [1:57:01](https://youtu.be/SEtvVtmC9rs?t=7021)：Tool: Cortex Search and RAG


## 6. Cortex Search、RAG 与 MCP：处理非结构化数据和外部工具

### 概要

介绍 Cortex Search 如何通过混合检索处理非结构化文档，以及 RAG 的检索-增强-生成流程；最后引入 MCP，说明 Cortex Agent 如何双向连接 Snowflake 内外的工具。

### Cortex Search 与 RAG 基础

- [1:57:01](https://youtu.be/SEtvVtmC9rs?t=7021) 90% 的数据是非结构化的，组织需要处理大量非结构化文档，Cortex Search 用于此场景。
- [1:57:21](https://youtu.be/SEtvVtmC9rs?t=7041) Cortex Search 使用 hybrid search，即 semantic search 与 keyword search 的结合。
- [1:57:34](https://youtu.be/SEtvVtmC9rs?t=7054) Semantic search 基于向量嵌入按含义聚类数据（如食品和汽车分属不同簇），提问时按含义而非静态关键词选取簇来获取上下文。
- [1:58:04](https://youtu.be/SEtvVtmC9rs?t=7084) 使用方法：把文档上传到 stage，切分成约 500 字符的 chunk（推荐值，不宜过多或过少），再基于 chunk 创建 search service。
- [1:58:27](https://youtu.be/SEtvVtmC9rs?t=7107) RAG 即 Retrieve、Augment、Generate：用户提问针对组织特定文档时，先检索这些文档作为上下文传给 LLM，由 LLM 只基于选中的文档生成答案。
- [1:59:16](https://youtu.be/SEtvVtmC9rs?t=7156) 使用 Cortex Search service 时，chunking 最关键，chunk 大小建议约 500 字符。

![Tool: Cortex Search and RAG](images/Day2-流水稿/f466.jpg)

画面 [1:57:01](https://youtu.be/SEtvVtmC9rs?t=7021)：Tool: Cortex Search and RAG

### Agent 的工具生态与 MCP

- [1:59:26](https://youtu.be/SEtvVtmC9rs?t=7166) Cortex Agent 还可使用 MCP 等其他工具；数据不一定都在 Snowflake 内，也可能在外部系统。
- [1:59:26](https://youtu.be/SEtvVtmC9rs?t=7166) MCP（Model Context Protocol）双向连接 agent 与工具：向外，agent 通过 MCP connectors 调用远程 MCP server 上的工具（如 Jira、Salesforce）；向内，Claude、Cursor 或自建应用通过 Snowflake MCP server 调用 Snowflake 工具（如 Search、Analyst）。
- [1:59:26](https://youtu.be/SEtvVtmC9rs?t=7166) Cortex Agent 还可使用自定义工具（procedure/UDF）、Charts（data_to_chart）、Web search（公共网页）、Code execution（sandbox 中的 Python）等。
- [2:00:14](https://youtu.be/SEtvVtmC9rs?t=7214) Code execution 工具用于 agent 回答前在 sandbox 中执行 Python 做临时计算。

![Tool: MCP and others](images/Day2-流水稿/f469.jpg)

画面 [1:59:31](https://youtu.be/SEtvVtmC9rs?t=7171)：Tool: MCP and others

### 架构、可观测性与上生产

- [2:00:25](https://youtu.be/SEtvVtmC9rs?t=7225) 整体架构：可通过 Snowsight chat、CoWork、REST API（agents/&lt;name>:run）和 SQL（DATA_AGENT_RUN）四种方式调用 Cortex Agent。
- [2:00:40](https://youtu.be/SEtvVtmC9rs?t=7240) Cortex Agent 是一个 DDL 对象，内部由 orchestration model 规划并选择工具，如 Cortex Analyst（基于 Semantic View 处理结构化数据）或 Cortex Search（基于 chunk 文档做 RAG）。
- [2:01:08](https://youtu.be/SEtvVtmC9rs?t=7268) 底层有 Observe and Evaluation：agent 的每一步活动和用户的每个提问都会被 traced 并记录成本（traces、cost、evaluation）。
- [2:01:23](https://youtu.be/SEtvVtmC9rs?t=7283) 可通过 AI observability 相关 table functions 追踪 agent 的每一步活动。
- [2:01:35](https://youtu.be/SEtvVtmC9rs?t=7295) 成本追踪用 Cortex Agent user history view（public preview），可查每个用户提问的成本。
- [2:01:45](https://youtu.be/SEtvVtmC9rs?t=7305) Evaluation 用 Execute evaluation 函数（table function）评估答案是否正确及得分，细节在 demo 部分讲解。
- [2:02:06](https://youtu.be/SEtvVtmC9rs?t=7326) Agent 上生产四步：Versions（冻结版本并让 alias 指向它）、Access（授权）、Observability（每个提问都被 trace 和计费）、Evaluation（发布前给答案打分）。
- [2:02:21](https://youtu.be/SEtvVtmC9rs?t=7341) 提交版本后即冻结；需给调用者授予模型、工具（Cortex Search、Cortex Analyst）及 Database、Schema 等访问权限。
- [2:02:42](https://youtu.be/SEtvVtmC9rs?t=7362) 授权后即可运行 agent，并观察其性能、延迟、成本表现。
- [2:02:54](https://youtu.be/SEtvVtmC9rs?t=7374) Evaluation 对 agent 的答案打 0 到 1 的分数，满意即可上线生产。
- [2:03:10](https://youtu.be/SEtvVtmC9rs?t=7390) 不满意则回到版本，修改 prompt、model、tool 或 instruction，循环直到得到期望答案。

![Architecture: AI agents on Snowflake](images/Day2-流水稿/f474.jpg)

画面 [2:00:28](https://youtu.be/SEtvVtmC9rs?t=7228)：Architecture: AI agents on Snowflake

![Taking an agent to production: Four steps](images/Day2-流水稿/f476.jpg)

画面 [2:02:06](https://youtu.be/SEtvVtmC9rs?t=7326)：Taking an agent to production: Four steps

### 创建与调用 Agent 的三种方式

- [2:03:25](https://youtu.be/SEtvVtmC9rs?t=7405) 各方式适用场景：Snowsight UI 适合首次构建、探索和业务人员（表单形式）；REST API 适合应用、CI/CD、自动化（JSON body）；SQL 适合脚本和版本化代码（YAML/JSON spec）。
- [2:03:26](https://youtu.be/SEtvVtmC9rs?t=7406) 创建 agent 有三种方式：Snowsight UI、REST API、SQL，产出的是同一个 agent 对象。
- [2:03:42](https://youtu.be/SEtvVtmC9rs?t=7422) 前提是需要 schema 上的 CREATE AGENT 权限，并给调用者授予工具相关 USAGE 权限（semantic view、Cortex Search service、自定义工具的 procedures/UDFs、模型访问等）。
- [2:03:57](https://youtu.be/SEtvVtmC9rs?t=7437) SQL 示例：CREATE OR REPLACE AGENT ... FROM SPECIFICATION $$ yaml $$，包含四类参数：models（指定编排用的 LLM）、orchestration（如 budget: 60 秒、32000 tokens）、instructions（orchestration 指定路由到哪个工具，response 指定回答风格如简洁并引用 policy 文档）、tools/tool_resources。
- [2:04:08](https://youtu.be/SEtvVtmC9rs?t=7448) orchestration 的 budget 用于防止模型在出问题时无限运行。
- [2:04:38](https://youtu.be/SEtvVtmC9rs?t=7478) YAML spec 中的 tools 指定 agent 可用工具，tool resources 指向实际的 Snowflake 对象，还需指定执行环境（如查询用的 warehouse）。
- [2:05:09](https://youtu.be/SEtvVtmC9rs?t=7509) 也可用 REST API 创建并调用 agent：先 POST /api/v2/databases/{db}/schemas/{schema}/agents 创建一次，之后每次调用 POST ../agents/RETAIL_ASSISTANT:run 提问。
- [2:05:22](https://youtu.be/SEtvVtmC9rs?t=7522) REST 调用使用 PAT 或 OAuth token 认证，角色通过 X-Snowflake-Role header 传递，payload 中传入问题（示例为 revenue last year）。
- [2:05:38](https://youtu.be/SEtvVtmC9rs?t=7538) 内置工具或连接器不够用时，可把自定义逻辑封装成 stored procedure 或 UDF 作为 custom tool。
- [2:05:58](https://youtu.be/SEtvVtmC9rs?t=7558) Custom tool 三步：CREATE OR REPLACE PROCEDURE 写逻辑（示例 ORDER_STATUS 查询订单状态），GRANT USAGE 授权给角色，再像其他工具一样配置进 agent。
- [2:06:17](https://youtu.be/SEtvVtmC9rs?t=7577) Custom tool 的定位：当其他工具覆盖不到特定场景时才需要自己写。

![Creating an agent: Three ways](images/Day2-流水稿/f480.jpg)

画面 [2:03:29](https://youtu.be/SEtvVtmC9rs?t=7409)：Creating an agent: Three ways

![Create an agent with SQL](images/Day2-流水稿/f486.jpg)

画面 [2:03:59](https://youtu.be/SEtvVtmC9rs?t=7439)：Create an agent with SQL

![Create and call an agent with the REST API](images/Day2-流水稿/f487.jpg)

画面 [2:05:09](https://youtu.be/SEtvVtmC9rs?t=7509)：Create and call an agent with the REST API

### 演示场景与 Semantic View 工具

- [2:06:32](https://youtu.be/SEtvVtmC9rs?t=7592) 进入现场演示：端到端创建一个带两个工具的 agent，包括创建工具、创建 agent、trace 以及 observe and evaluation。
- [2:06:50](https://youtu.be/SEtvVtmC9rs?t=7610) 演示场景为 Acme Retail Assistant：零售连锁店经理需要快速回答销售数字和门店政策两类问题。
- [2:06:50](https://youtu.be/SEtvVtmC9rs?t=7610) 当前的痛点：销售数字在表里、门店规则在 PDF 里，经理要分别找分析师查数和自己翻 PDF 找规则。
- [2:06:50](https://youtu.be/SEtvVtmC9rs?t=7610) 三类问题示例：纯数字问题（如 Q3 退回了多少 Electronics 订单）走 Cortex Analyst；纯规则问题（如 Electronics 的退货窗口）走 Cortex Search；混合问题则 agent 同时用两个工具并引用政策文档。
- [2:07:31](https://youtu.be/SEtvVtmC9rs?t=7651) 目标是创建一个 chat assistant/agent 统一回答这两类问题。
- [2:07:41](https://youtu.be/SEtvVtmC9rs?t=7661) 演示数据：3 张表 + 5 份政策文档；表为 PRODUCTS(10)、ORDERS(600)、CUSTOMERS(40)，2025 年销售数据用于数字，Policy PDF 用于规则。
- [2:07:41](https://youtu.be/SEtvVtmC9rs?t=7661) 表的关联：每个订单指向一个 product 和一个 customer；收入 = quantity × unit price，且只统计 Delivered 订单。
- [2:08:08](https://youtu.be/SEtvVtmC9rs?t=7688) 构建 agent 分两步：先创建工具，再把工具集成到 agent。
- [2:08:20](https://youtu.be/SEtvVtmC9rs?t=7700) 画面列出语义视图内容：表关系 ORDERS → PRODUCTS、CUSTOMERS；维度 CATEGORY、STATUS、CHANNEL、REGION；事实 QUANTITY、UNIT_PRICE；指标 TOTAL_ORDERS、RETURNED_ORDERS；同义词 "returns" = Returned orders。
- [2:08:20](https://youtu.be/SEtvVtmC9rs?t=7700) 语义视图只需定义一次，所有问题都使用相同的 join 和指标定义。
- [2:08:21](https://youtu.be/SEtvVtmC9rs?t=7701) 第一个工具是 Semantic View（RETAIL_ANALYTICS）：作为表之上的业务层，包含业务名称、关系、维度、事实、指标、同义词和 Verified Queries，Cortex Analyst 据此生成并执行 SQL。
- [2:08:49](https://youtu.be/SEtvVtmC9rs?t=7729) 演示：Semantic View 既可以用 SQL 创建，也可以用 UI 创建，讲者选择演示 SQL 方式。
- [2:08:51](https://youtu.be/SEtvVtmC9rs?t=7731) 演示 SQL 脚本创建 AGENT_DEMO 数据库，含 RETAIL、DOCS、AGENTS 等 schema，脚本可重复执行；标注 [CLI] 的步骤原本用 Cortex Code CLI 完成，SQL 展示的是等效操作。
- [2:09:08](https://youtu.be/SEtvVtmC9rs?t=7748) SQL 命令中指定所有维度、事实、表和关系后创建；用 DESCRIBE 可查看其中的 Verified Queries 以及 customer、order、product 三张表。
- [2:09:29](https://youtu.be/SEtvVtmC9rs?t=7769) 演示用 SYSTEM$CREATE_SEMANTIC_VIEW_FROM_YAML 函数从 YAML 创建语义视图，DESCRIBE 返回 151 行属性，耗时 229ms。
- [2:09:45](https://youtu.be/SEtvVtmC9rs?t=7785) 画面展示 RETAIL_ASSISTANT 的评估结果：Answer Correctness 0.93、Logical Consistency 0.78、Tool Execution Accuracy 0.98、Tool Selection Accuracy 0.50。
- [2:10:00](https://youtu.be/SEtvVtmC9rs?t=7800) UI 中右键 worksheet 也可创建 semantic view，共三种方式：Create with CoCo（推荐，自动发现 schema 生成）、Create with Autopilot（分步向导，无需 YAML）、Start blank（直接写 YAML）。
- [2:10:15](https://youtu.be/SEtvVtmC9rs?t=7815) 语义视图是静态的，只覆盖已定义的数值计算；缺失的内容不会给出答案。

![Custom tools: Agent calls procedure or UDF](images/Day2-流水稿/f490.jpg)

画面 [2:05:40](https://youtu.be/SEtvVtmC9rs?t=7540)：Custom tools: Agent calls procedure or UDF

![DEMO: ACME RETAIL ASSISTANT](images/Day2-流水稿/f491.jpg)

画面 [2:06:28](https://youtu.be/SEtvVtmC9rs?t=7588)：DEMO: ACME RETAIL ASSISTANT

![The demo scenario: Acme Retail Assistant](images/Day2-流水稿/f494.jpg)

画面 [2:06:50](https://youtu.be/SEtvVtmC9rs?t=7610)：The demo scenario: Acme Retail Assistant

![The demo data: 3 tables and 5 policy documents](images/Day2-流水稿/f496.jpg)

画面 [2:07:41](https://youtu.be/SEtvVtmC9rs?t=7661)：The demo data: 3 tables and 5 policy documents

![BUILDING THE AGENT'S TOOLS](images/Day2-流水稿/f498.jpg)

画面 [2:08:10](https://youtu.be/SEtvVtmC9rs?t=7690)：BUILDING THE AGENT'S TOOLS

![1.](images/Day2-流水稿/f500.jpg)

画面 [2:08:20](https://youtu.be/SEtvVtmC9rs?t=7700)：1. Structured data: Semantic view RETAIL_ANALYTICS

### 非结构化文档：Chunking 与 Cortex Search

- [2:10:26](https://youtu.be/SEtvVtmC9rs?t=7826) 第二个工具针对非结构化文档：先上传文档到 stage，再解析、切分（chunking），并按场景为每类 policy 打标签。
- [2:10:30](https://youtu.be/SEtvVtmC9rs?t=7830) 画面总结 Production RAG 流程：Parse（AI_PARSE_DOCUMENT）→ Chunk（SPLIT_TEXT，一节一块）→ Label（文档标题和 policy 类型）→ Index（Cortex Search service）→ Cite（答案显示来源）。
- [2:10:30](https://youtu.be/SEtvVtmC9rs?t=7830) 提醒要检查 chunks：漏掉标题会把两个小节合并成一块。
- [2:10:42](https://youtu.be/SEtvVtmC9rs?t=7842) 5 个文档共切出约 16 个 chunks。
- [2:11:04](https://youtu.be/SEtvVtmC9rs?t=7864) 演示用 AI_PARSE_DOCUMENT 解析 stage 中的文档内容，再用 SPLIT_TEXT_RECURSIVE_CHARACTER 进行分块。
- [2:11:18](https://youtu.be/SEtvVtmC9rs?t=7878) 画面 SQL：CREATE OR REPLACE TABLE AGENT_DEMO.DOCS.POLICY_CHUNKS，每个 chunk 约 500 字符、基本一小节一块，并标注文档标题和 policy_type 作为上下文（如 "30 days" 仍可追溯到所属 policy）。
- [2:11:36](https://youtu.be/SEtvVtmC9rs?t=7896) 5 个文档共 16 个 chunks：Returns 5、Shipping 4、Warranty 3、Pricing 2、Loyalty 2。
- [2:11:44](https://youtu.be/SEtvVtmC9rs?t=7904) 推荐的 chunk 大小约 500 字符，演示中 chunk 平均长度 264-395、最大长度 366-467，基本符合建议。
- [2:11:56](https://youtu.be/SEtvVtmC9rs?t=7916) 接下来基于 chunks 创建 Cortex Search Service，可从 UI 或 SQL 创建。
- [2:12:08](https://youtu.be/SEtvVtmC9rs?t=7928) 画面 SQL：CREATE CORTEX SEARCH SERVICE AGENT_DEMO.DOCS.POLICY_SEARCH ON chunk_with_context，ATTRIBUTES policy_type, doc_title，WAREHOUSE='CUSTOMER_WH'，TARGET_LAG='1 day'。
- [2:12:22](https://youtu.be/SEtvVtmC9rs?t=7942) 设置 Attributes 的原因：当问题涉及多个领域（同一术语属于不同 policy）时，agent 无法判断归属，会把所有领域的结果都返回而不做过滤。
- [2:12:25](https://youtu.be/SEtvVtmC9rs?t=7945) 画面总结：Attributes 是 agent 可用来过滤的列，让检索只命中正确文档；无 filter 返回错误结果，加 POLICY_TYPE=Warranty 后返回正确结果；没有 attribute 就无法 filter，应把用户会问到的列都加上。
- [2:12:49](https://youtu.be/SEtvVtmC9rs?t=7969) 建议始终设置 Attributes 以提升性能、节省时间；Attributes 就是预期用户提问时会用到的过滤列。
- [2:13:09](https://youtu.be/SEtvVtmC9rs?t=7989) 演示：问 "How long does it last"，不加 filter 时结果指向 Loyalty 政策，属于错误答案，正确应命中 Warranty。
- [2:13:31](https://youtu.be/SEtvVtmC9rs?t=8011) Cortex Search 可通过 UI（Playground）或 SQL 两种方式使用，演示在 Playground 中测试同一个 POLICY_SEARCH 服务。
- [2:13:43](https://youtu.be/SEtvVtmC9rs?t=8023) 不加 filter 时返回 3 个结果：一个来自 Loyalty、两个来自 Warranty，结果混杂不正确。
- [2:14:07](https://youtu.be/SEtvVtmC9rs?t=8047) 加 POLICY_TYPE=Warranty 的 filter 后，只返回 Acme Retail Product Warranty Policy 的正确结果（如 Acme Protect 延保内容）。
- [2:14:14](https://youtu.be/SEtvVtmC9rs?t=8054) 至此已创建两个工具：Semantic View 和 Cortex Search 服务（POLICY_SEARCH）。

![Agent_demo_sfcsupport2.sql](images/Day2-流水稿/f504.jpg)

画面 [2:08:51](https://youtu.be/SEtvVtmC9rs?t=7731)：Agent_demo_sfcsupport2.sql

![RETAIL_ASSISTANT › Retail_analytics_eval](images/Day2-流水稿/f508.jpg)

画面 [2:09:45](https://youtu.be/SEtvVtmC9rs?t=7785)：RETAIL_ASSISTANT › Retail_analytics_eval

![3.](images/Day2-流水稿/f524.jpg)

画面 [2:12:25](https://youtu.be/SEtvVtmC9rs?t=7945)：3. Improving search results: Attributes and Filters


## 7. 运行 Agent：配置工具与编排指令

### 概要

讲解运行 agent 前如何配置工具和指令：Orchestration instructions 决定问题如何路由到 Cortex Analyst（结构化数据）或 Cortex Search（非结构化政策文档），以及两者都涉及时如何组合回答；并演示 Agent Studio 中 RETAIL_ASSISTANT 的配置。

### 运行 agent 前的准备与指令配置

- [2:14:26](https://youtu.be/SEtvVtmC9rs?t=8066) 运行 agent 前需要提供所有工具和指令，还要指定版本并授予所有访问权限。
- [2:14:39](https://youtu.be/SEtvVtmC9rs?t=8079) Tools 部分需集成之前创建的所有工具（四个参数），并给出 agent 如何行为、如何回答问题的具体指令。
- [2:14:43](https://youtu.be/SEtvVtmC9rs?t=8083) 指令路由规则：数值类问题（counts、revenue、returns）走 retail_data → Cortex Analyst；规则类问题（return window、fees、warranty）走 policy_docs → Cortex Search；两类都涉及时先用 retail_data，再用 policy_docs，最后合并回答。
- [2:14:48](https://youtu.be/SEtvVtmC9rs?t=8088) 其他指令：System 设定为 Acme Retail 运营助手（2025 数据）；Response 要求简短表格、引用确切规则并注明文档来源；示例问题为 2025 Q3 电子品类退货单数及退货窗口。

![Cortex Search > Playground](images/Day2-流水稿/f534.jpg)

画面 [2:14:07](https://youtu.be/SEtvVtmC9rs?t=8047)：Cortex Search > Playground

![3.](images/Day2-流水稿/f536.jpg)

画面 [2:14:17](https://youtu.be/SEtvVtmC9rs?t=8057)：3. Improving search results: Attributes and Filters

![RUNNING THE AGENT](images/Day2-流水稿/f538.jpg)

画面 [2:14:26](https://youtu.be/SEtvVtmC9rs?t=8066)：RUNNING THE AGENT

![4.](images/Day2-流水稿/f542.jpg)

画面 [2:14:48](https://youtu.be/SEtvVtmC9rs?t=8088)：4. The agent: Tools and Instructions

### Agent Studio 配置演示

- [2:15:21](https://youtu.be/SEtvVtmC9rs?t=8121) Agent Studio 配置页，Model 选择为 Claude Sonnet 4.6 [?]，Orchestration instructions 定义问题路由规则。
- [2:15:22](https://youtu.be/SEtvVtmC9rs?t=8122) 演示已创建的 RETAIL_ASSISTANT，Instructions 部分定义问题路由：revenue 相关、search 相关分别如何响应。
- [2:15:36](https://youtu.be/SEtvVtmC9rs?t=8136) Response instructions 要求简洁、数值结果用表格、退货率以百分比报告、引用 policy_docs。
- [2:15:40](https://youtu.be/SEtvVtmC9rs?t=8140) 指令中还设置了 token budget（orchestration budget），避免 agent 无限运行。

![RETAIL_ASSISTANT](images/Day2-流水稿/f544.jpg)

画面 [2:15:21](https://youtu.be/SEtvVtmC9rs?t=8121)：RETAIL_ASSISTANT

### 工具配置

- [2:15:48](https://youtu.be/SEtvVtmC9rs?t=8148) 结构化数据用 Cortex Analyst，其背后绑定 Semantic View。
- [2:15:58](https://youtu.be/SEtvVtmC9rs?t=8158) Cortex Analyst 工具配置：Semantic view 为 AGENT_DEMO_RETAIL_ANALYTICS（别名 RETAIL_DATA），Warehouse 为 SUJAN_WH，用于 counts、revenue、returns、cancellations 等查询。
- [2:16:03](https://youtu.be/SEtvVtmC9rs?t=8163) 非结构化数据工具配置为 Cortex Search service；Custom Tool 未使用，留空。
- [2:16:18](https://youtu.be/SEtvVtmC9rs?t=8178) MCP server 可添加 Snowflake Managed MCP Server（用于外部系统进入或 Snowflake 外调），本演示未使用。
- [2:16:41](https://youtu.be/SEtvVtmC9rs?t=8201) 保存后得到名为 Retail Assistant 的 agent。

### 版本管理与发布流程

- [2:16:47](https://youtu.be/SEtvVtmC9rs?t=8207) SQL 脚本用 CASE 按步骤类型分类 agent 运行记录（ReasoningAgentStep→llm、SemanticContextTool→analyst_view、SystemExecuteSQLTool→sql、CortexSearchService→search、AgentV2RequestResponseInfo）。
- [2:17:00](https://youtu.be/SEtvVtmC9rs?t=8220) 需要版本管理的原因：agent 的规格、模型、响应格式或指令会变更，以匹配最终期望的答案。
- [2:17:04](https://youtu.be/SEtvVtmC9rs?t=8224) 版本流程：1. Edit LIVE draft → 2. Freeze VERSION$2（ALTER AGENT RETAIL_ASSISTANT COMMIT）→ 3. Test alias STAGING → 4. Release alias PRODUCTION；用户始终停留在 PRODUCTION 上。
- [2:17:16](https://youtu.be/SEtvVtmC9rs?t=8236) 变更后 commit 即生成新版本；可用别名（如 STAGING、PRODUCTION，名称可自定义）打标签。
- [2:17:33](https://youtu.be/SEtvVtmC9rs?t=8253) 发布到 production 前先在 staging 测试；出问题可随时回滚。
- [2:18:42](https://youtu.be/SEtvVtmC9rs?t=8322) SHOW VERSIONS 显示 RETAIL_ASSISTANT 目前有三个版本，分别标记为 production 和 staging，staging 为默认版本。

![Agent_demo_Building_Grounding_Evaluating_AI_Agents_2026-11-28.sql](images/Day2-流水稿/f550.jpg)

画面 [2:16:47](https://youtu.be/SEtvVtmC9rs?t=8207)：Agent_demo_Building_Grounding_Evaluating_AI_Agents_2026-11-28.sql

![5.](images/Day2-流水稿/f552.jpg)

画面 [2:17:04](https://youtu.be/SEtvVtmC9rs?t=8224)：5. Versions: Release a change in agent without ri

### 访问权限与运行 agent

- [2:17:38](https://youtu.be/SEtvVtmC9rs?t=8258) 给 agent 打版本标签便于随时回滚；之后需给调用用户授予所有必要权限。
- [2:17:53](https://youtu.be/SEtvVtmC9rs?t=8273) agent 运行时始终以调用者（caller）角色运行，而不是 owner 角色。
- [2:17:59](https://youtu.be/SEtvVtmC9rs?t=8279) 所需权限覆盖：Cortex AI 与模型（CORTEX_USER + model application role）、agent 的 USAGE、Analyst 工具的 SELECT（semantic view 和表）、Search service 的 USAGE、warehouse 的 USAGE。
- [2:18:13](https://youtu.be/SEtvVtmC9rs?t=8293) 未授模型权限会报错 399504（语音识别为 3.99504，以画面为准），后续 demo 会演示排查方法。
- [2:18:13](https://youtu.be/SEtvVtmC9rs?t=8293) 应以真实角色测试，而非 ACCOUNTADMIN。
- [2:18:52](https://youtu.be/SEtvVtmC9rs?t=8332) 演示从三种界面运行 agent，首先是 SQL worksheet：使用 DATA_AGENT 函数执行 agent，传入用户问题（如 Electronics Q3 2025 退货数量与退货窗口），用 LATERAL FLATTEN 解析返回 JSON 中的 text 内容。

![6.](images/Day2-流水稿/f554.jpg)

画面 [2:17:48](https://youtu.be/SEtvVtmC9rs?t=8268)：6. Access: What a user's role needs


## 8. AI Observability and Evaluation：监控与评估 agent

### 概要

演示从 Agent Studio、SQL worksheet 和 CoWork 三种界面运行 RETAIL_ASSISTANT，然后进入第三部分：通过 usage history、traces 和 evaluation 三个维度观察 agent 的成本、性能与准确性。

### 多界面运行验证与观测概览

- [2:19:37](https://youtu.be/SEtvVtmC9rs?t=8377) 同一个 agent 可在 Agent Studio 中预览运行，也可从 Snowflake CoWork 运行，共演示三种界面（Agent Studio、SQL worksheet、CoWork），为后面 troubleshooting 部分展示如何区分来源做准备
- [2:20:09](https://youtu.be/SEtvVtmC9rs?t=8409) 画面显示回答：Q3 2025 Electronics 共 44 笔订单中 7 笔退货，退货率 15.9%；退货窗口为送达后 30 天，开封商品收取 15% 重新上架费（缺陷品除外），超期不可退款但可能获店内积分
- [2:20:18](https://youtu.be/SEtvVtmC9rs?t=8418) SQL 侧用 DATA_AGENT_RUN 返回相同结果，验证各界面回答一致
- [2:20:30](https://youtu.be/SEtvVtmC9rs?t=8430) 进入第三部分 Observe and Evaluation：观察 agent 的成本、性能、延迟、版本使用及每个 span 耗时
- [2:20:41](https://youtu.be/SEtvVtmC9rs?t=8441) 三个检查维度：usage and cost（每问题约 0.03-0.09 credits）、traces 监控（如平均 10.8 秒、2 次失败调用）、evaluation 测试（10 个测试问题正确率 0.967）[?]
- [2:20:53](https://youtu.be/SEtvVtmC9rs?t=8453) 用户可通过公开视图查看每个问题的成本
- [2:21:04](https://youtu.be/SEtvVtmC9rs?t=8464) 用 AI observability 表函数（AI_OBSERVABILITY_EVENTS）查看 agent 每个活动耗时与成本
- [2:21:16](https://youtu.be/SEtvVtmC9rs?t=8476) 用 Execute AI Evaluation 表函数评估回答是否正确，获取评估数据
- [2:21:26](https://youtu.be/SEtvVtmC9rs?t=8486) Demo 示例展示每个问题消耗的 credits 和总耗时

![New Chat](images/Day2-流水稿/f557.jpg)

画面 [2:19:53](https://youtu.be/SEtvVtmC9rs?t=8393)：New Chat

![Electronics Returns Q3 2025 and Policy](images/Day2-流水稿/f560.jpg)

画面 [2:20:09](https://youtu.be/SEtvVtmC9rs?t=8409)：Electronics Returns Q3 2025 and Policy

![Part 3 Overview: Observe and evaluate the agent](images/Day2-流水稿/f566.jpg)

画面 [2:20:41](https://youtu.be/SEtvVtmC9rs?t=8441)：Part 3 Overview: Observe and evaluate the agent

### 观测层级：Thread/Turn/Span

- [2:21:44](https://youtu.be/SEtvVtmC9rs?t=8504) 关键概念：一次对话称为 thread，用户提的每个问题称为 turn；Thread → Turn → Trace → Span 层级示例（Thread T-100 含 Turn 1、Turn 2）
- [2:21:44](https://youtu.be/SEtvVtmC9rs?t=8504) 示例：一个问题共 12.6 秒，大部分时间花在模型的 planning 和 writing 上，可在 Snowsight 或通过 SQL 视图查询
- [2:22:01](https://youtu.be/SEtvVtmC9rs?t=8521) 提交 turn 后 agent 进行思考、评估、执行并生成响应，这些步骤称为 span
- [2:22:20](https://youtu.be/SEtvVtmC9rs?t=8540) 层级关系：Thread 对应整段对话，Turn 对应单个问题，Span 是每个问题内的具体活动
- [2:22:34](https://youtu.be/SEtvVtmC9rs?t=8554) 观测数据可展示 trace、成本、错误、版本和延迟

![7.](images/Day2-流水稿/f568.jpg)

画面 [2:21:44](https://youtu.be/SEtvVtmC9rs?t=8504)：7. Observability: What happened, how long, how much

### 查询观测数据与来源区分

- [2:23:05](https://youtu.be/SEtvVtmC9rs?t=8585) 演示通过 get observation event 相关表函数获取观测数据，返回所有执行过的问题与答案
- [2:23:30](https://youtu.be/SEtvVtmC9rs?t=8610) Demo 显示 12 月 8 日约 9:13-9:41 的三个问题，均使用 version 2 的 agent
- [2:23:43](https://youtu.be/SEtvVtmC9rs?t=8623) 三个问题分别来自 CoWork、Agent Studio 和 SQL Worksheet，结果中 interface 字段标识来源（cowork、agent_admin_ui、sql_function）
- [2:23:53](https://youtu.be/SEtvVtmC9rs?t=8633) 查询结果同时显示每个问题的 token 用量、token credits 和延迟（如 12.3s、11.4s）

![Agent_demo_Building_Grounding_Evaluating_AI_Agents_2026-11-28.sql](images/Day2-流水稿/f576.jpg)

画面 [2:23:45](https://youtu.be/SEtvVtmC9rs?t=8625)：Agent_demo_Building_Grounding_Evaluating_AI_Agents_2026-11-28.sql

### Troubleshooting：耗时与失败排查

- [2:24:05](https://youtu.be/SEtvVtmC9rs?t=8645) 排查某个问题的耗时时，先用观测事件表查出该问题的 request ID
- [2:24:46](https://youtu.be/SEtvVtmC9rs?t=8686) 演示：某问题总耗时 13.4 秒，其中 LLM planning 占约 9.6 秒
- [2:25:01](https://youtu.be/SEtvVtmC9rs?t=8701) 用 request ID 作为过滤条件在 GET_AI_OBSERVABILITY_EVENTS 表函数上进一步下钻
- [2:25:11](https://youtu.be/SEtvVtmC9rs?t=8711) 下钻结果显示各 planning 阶段（ReasoningAgentStep 等）分别耗时约 2 秒、2 秒、4 秒
- [2:25:18](https://youtu.be/SEtvVtmC9rs?t=8718) 结论：13 秒中有约 9 秒花在模型思考和规划上，可通过更换模型或微调来优化，这正是 troubleshooting 的目的
- [2:25:40](https://youtu.be/SEtvVtmC9rs?t=8740) 排查失败请求：Query 8 在 GET_AI_OBSERVABILITY_EVENTS 中筛选 RECORD:name = 'AgentV2RequestResponseInfo' 且 status code &lt;> 200 的轮次，与 CORTEX_AGENT_USAGE_HISTORY 按 REQUEST_ID 关联
- [2:25:56](https://youtu.be/SEtvVtmC9rs?t=8756) 拿到失败请求的 request ID 后，用 Query 9 下钻根因：用 LATERAL FLATTEN 展开该 request 的所有属性
- [2:26:22](https://youtu.be/SEtvVtmC9rs?t=8782) 演示搜索 token 属性，发现 CORTEX.AGENT.REQUEST 的 token_count.total = 0
- [2:26:26](https://youtu.be/SEtvVtmC9rs?t=8786) 结论：token cost 为 0 说明模型根本没有执行，原因要么是模型不可用，要么是用户没有模型访问权限（本例是未授权）
- [2:26:41](https://youtu.be/SEtvVtmC9rs?t=8801) 以上即用 AI observability events 表函数做 troubleshooting 的完整流程

![Agent_demo_Building_Grounding_Evaluating_AI_Agents_2026-11-28.sql](images/Day2-流水稿/f584.jpg)

画面 [2:25:29](https://youtu.be/SEtvVtmC9rs?t=8729)：Agent_demo_Building_Grounding_Evaluating_AI_Agents_2026-11-28.sql

![Agent_demo_Building_Grounding_Evaluating_](images/Day2-流水稿/f592.jpg)

画面 [2:26:11](https://youtu.be/SEtvVtmC9rs?t=8771)：Agent_demo_Building_Grounding_Evaluating_

### Evaluation：发布前评估

- [2:22:45](https://youtu.be/SEtvVtmC9rs?t=8565) Evaluation：用已知答案的 ground truth 问题（10 个，各带期望答案和期望工具）测试 agent，Judge 打 0-1 分并给出理由，可跨版本比较
- [2:22:45](https://youtu.be/SEtvVtmC9rs?t=8565) Evaluation 衡量 Answer correctness、Logical consistency、Tool selection and execution；不做实时监控、不修复 agent、效果受限于 ground truth 质量
- [2:26:48](https://youtu.be/SEtvVtmC9rs?t=8808) 用已知问题和答案（ground truth 数据集）测试 agent，比较其回答并按参数给出 0-1 的分数
- [2:27:25](https://youtu.be/SEtvVtmC9rs?t=8845) 打分基于四个参数：Answer correctness、Tool execution、Logical consistency、Tool selection，均由 LLM judge 打 0-1 分
- [2:27:47](https://youtu.be/SEtvVtmC9rs?t=8867) 四个指标含义：正确性=答案对不对，工具执行=工具输入是否正确，逻辑一致性=推理是否连贯，工具选择=是否选对工具
- [2:27:47](https://youtu.be/SEtvVtmC9rs?t=8867) 评估结果示例（Production vs Staging）：Correctness 均 0.97；Tool execution 0.99 / 0.98；Consistency 0.84 / 0.80；Tool selection 均 0.50*
- [2:27:59](https://youtu.be/SEtvVtmC9rs?t=8879) 调用 EXECUTE_AI_EVALUATION 表函数返回上述评分数据，可进一步下钻
- [2:28:04](https://youtu.be/SEtvVtmC9rs?t=8884) 第三部分总结：Usage and cost（每问题约 0.03-0.09 credits）、Traces（平均 10.8 秒、2 次失败调用）、Evaluation（10 个测试问题，0.967 正确）
- [2:28:18](https://youtu.be/SEtvVtmC9rs?t=8898) 演示评估流程：先创建包含已知问题与期望答案（ground truth）的数据集，共 10 个测试问题，涵盖数据、文档及应拒答的问题
- [2:28:29](https://youtu.be/SEtvVtmC9rs?t=8909) 数据集建在 AGENT_DEMO.EVALS.RETAIL_ASSISTANT_EVAL_DS 表中，用 UNION ALL SELECT 构建各问题的 ground truth
- [2:28:47](https://youtu.be/SEtvVtmC9rs?t=8927) 创建后需将数据集注册到 schema，然后可开始评估；可用 EXECUTE_AI_EVALUATION('STATUS', ...) 查看评估运行状态
- [2:29:05](https://youtu.be/SEtvVtmC9rs?t=8945) 演示用 SNOWFLAKE.LOCAL.GET_AI_EVALUATION_DATA 查询每题得分，可对四个指标（answer_correctness、logical_consistency、tool_execution_accuracy、tool_selection_accuracy）逐题下钻
- [2:29:18](https://youtu.be/SEtvVtmC9rs?t=8958) 某题 answer correctness 只有 0.67 而非 1，可按指标名进一步下钻查看原因
- [2:29:32](https://youtu.be/SEtvVtmC9rs?t=8972) 对比 agent 回答与 ground truth：agent 回答中缺少 'out of 600' 这一信息，因此正确性得分为 67%
- [2:29:48](https://youtu.be/SEtvVtmC9rs?t=8988) 在对 agent 回答满意之前，要持续评估并调整 agent 的指令和模型，测试充分后才能发布到生产

![-- SLIDE 22: tools and instructions (hybrid question)](images/Day2-流水稿/f572.jpg)

画面 [2:22:52](https://youtu.be/SEtvVtmC9rs?t=8572)：-- SLIDE 22: tools and instructions (hybrid question)

![8.](images/Day2-流水稿/f599.jpg)

画面 [2:26:58](https://youtu.be/SEtvVtmC9rs?t=8818)：8. Evaluation: Test the agent before you ship it

![Evaluation results: What the scores mean](images/Day2-流水稿/f602.jpg)

画面 [2:27:47](https://youtu.be/SEtvVtmC9rs?t=8867)：Evaluation results: What the scores mean

### 全场总结与发布流程

- [2:29:54](https://youtu.be/SEtvVtmC9rs?t=8994) Takeaways：Grounded 意味着每个答案来自你的数据并展示来源；Ground 用语义视图管数值、带标题的 chunk 和过滤器管规则；Instruct 说明哪个工具回答什么并引用来源；Release 提交版本、移动别名、以真实角色测试；Evaluate 追踪每个问题、发布前对已知答案打分
- [2:30:01](https://youtu.be/SEtvVtmC9rs?t=9001) 全场总结：先构建语义层和各类工具（Semantic View、MCP Connector、Cortex Search 等 grounding 数据），再创建带编排指令与模型的 agent
- [2:30:17](https://youtu.be/SEtvVtmC9rs?t=9017) 发布流程：给版本、授权、运行、评估答案正确性，满意后再发布到生产环境；随后进入问答环节

![Part 3 Overview: Observe and evaluate the agent](images/Day2-流水稿/f604.jpg)

画面 [2:28:04](https://youtu.be/SEtvVtmC9rs?t=8884)：Part 3 Overview: Observe and evaluate the agent

![Agent_demo_Building_Grounding_Evaluating_AI_Agents_2026-11-28.sql](images/Day2-流水稿/f605.jpg)

画面 [2:28:18](https://youtu.be/SEtvVtmC9rs?t=8898)：Agent_demo_Building_Grounding_Evaluating_AI_Agents_2026-11-28.sql

![Agent_demo_sfcsupport2.sql](images/Day2-流水稿/f608.jpg)

画面 [2:28:29](https://youtu.be/SEtvVtmC9rs?t=8909)：Agent_demo_sfcsupport2.sql

![Takeaways](images/Day2-流水稿/f616.jpg)

画面 [2:29:54](https://youtu.be/SEtvVtmC9rs?t=8994)：Takeaways


## 9. Horizon Catalog：为 Agent 提供数据发现与语义上下文

### 概要

新议题开场：主持人介绍 Srini（Srinivasan Kuppusamy），将讲解 Horizon Catalog 如何整合数据质量、血缘、使用情况与清晰定义等信号，包括数据发现和语义上下文，让 agent 基于更可信的企业数据全貌工作。

### 背景：Agent 为何需要企业上下文

- [2:34:35](https://youtu.be/SEtvVtmC9rs?t=9275) 议题为“帮助 agent 选择正确数据并理解其含义的上下文”；Srini 是常驻新西兰的 Snowflake Senior Solution Engineer。
- [2:35:05](https://youtu.be/SEtvVtmC9rs?t=9305) 演示 Horizon Catalog 如何整合数据发现与语义上下文信号，让 agent 基于更可信的企业数据全貌工作。
- [2:35:39](https://youtu.be/SEtvVtmC9rs?t=9339) 核心收获：如何让 AI agent 给出可信任的回答并执行可信任的操作；agent 不只回答问题还要采取行动。
- [2:36:07](https://youtu.be/SEtvVtmC9rs?t=9367) Srini 支持银行、财富管理等金融服务客户，背景是数据治理与 Data Products，分享上下文如何从纯元数据演进为 AI 可利用的信号。
- [2:36:51](https://youtu.be/SEtvVtmC9rs?t=9411) 问题：向 agent 提问并获得可信答案本应很简单，为什么实际很难？
- [2:37:23](https://youtu.be/SEtvVtmC9rs?t=9443) 困难根源在 LLM 的构建方式：agent 依靠 LLM 加一组指令完成任务。
- [2:37:31](https://youtu.be/SEtvVtmC9rs?t=9451) LLM 是通用模型，用互联网公开信息训练，而非你的组织数据。
- [2:37:48](https://youtu.be/SEtvVtmC9rs?t=9468) 要让 agent 给出符合组织事实（grounded）的答案，必须喂给它大量业务上下文。
- [2:38:04](https://youtu.be/SEtvVtmC9rs?t=9484) 一个叫 context engineering 的领域正在兴起。
- [2:38:19](https://youtu.be/SEtvVtmC9rs?t=9499) 接下来约 40-50 分钟演示如何在 Snowflake 中轻松实现。
- [2:38:28](https://youtu.be/SEtvVtmC9rs?t=9508) 上下文构成复杂：数据库、schema、SharePoint、云存储文档、业务专家头脑中的隐性知识，并不集中在一处。
- [2:39:03](https://youtu.be/SEtvVtmC9rs?t=9543) 即使集中也不够，还需关联各类信息并教 agent 解读，否则出现 Context Silo 问题。
- [2:39:13](https://youtu.be/SEtvVtmC9rs?t=9553) 画面：上下文散落在 Databases、Cloud Storage、Code & Repositories 等各处，把原始元数据转成可用上下文需持续投入。

![DATA DISCOVERY AND SEMANTIC CONTEXT FOR AGENTIC AI WITH HORIZON CATALOG](images/Day2-流水稿/f635.jpg)

画面 [2:34:47](https://youtu.be/SEtvVtmC9rs?t=9287)：DATA DISCOVERY AND SEMANTIC CONTEXT FOR AGENTIC AI WITH HORIZON CATALOG

![Enabling your AI Agents to give answers and take actions you can trust](images/Day2-流水稿/f638.jpg)

画面 [2:35:42](https://youtu.be/SEtvVtmC9rs?t=9342)：Enabling your AI Agents to give answers and take actions you can trust

![What you want to do is simple](images/Day2-流水稿/f643.jpg)

画面 [2:36:51](https://youtu.be/SEtvVtmC9rs?t=9411)：What you want to do is simple

![AI struggles with enterprise context](images/Day2-流水稿/f648.jpg)

画面 [2:38:30](https://youtu.be/SEtvVtmC9rs?t=9510)：AI struggles with enterprise context

### Horizon Catalog 与 Horizon Context 概览

- [2:39:33](https://youtu.be/SEtvVtmC9rs?t=9573) Select Star：从数据创建、摄取、存储、转换到使用各触点收集信息，产出端到端血缘、popularity、目录和 glossary 等增强产物。
- [2:40:05](https://youtu.be/SEtvVtmC9rs?t=9605) Snowflake 收购 Select Star，将元数据采集加工能力原生带入平台。
- [2:40:28](https://youtu.be/SEtvVtmC9rs?t=9628) Horizon Catalog 是完全托管的元数据管理与治理服务，基于 Apache Polaris 构建，涵盖 Search、Lineage、Semantic Views、Data Quality、Access Control、AI Guardrails 等功能。
- [2:41:13](https://youtu.be/SEtvVtmC9rs?t=9673) 支持 role-based access control（RBAC），跨包括 AI 在内的多个使用面统一治理与安全。
- [2:41:30](https://youtu.be/SEtvVtmC9rs?t=9690) 宣布推出 Horizon Context：在单一栈中管理整个上下文生命周期，服务于 AI agents。
- [2:41:46](https://youtu.be/SEtvVtmC9rs?t=9706) Horizon Context 分 Collect、Enrich、Activate 三步：第一步用原生插件从关系型数据库、BI、dbt、Airflow 等采集信息。
- [2:42:04](https://youtu.be/SEtvVtmC9rs?t=9724) 第二步 Enrich：结合查询日志与访问日志构建端到端血缘，生成 Popularity 标签，并提供认证（certification）。
- [2:42:20](https://youtu.be/SEtvVtmC9rs?t=9740) Business Ontology 已开启 Private Preview，让 AI 理解术语含义及其与不同团队数据的关系。
- [2:42:36](https://youtu.be/SEtvVtmC9rs?t=9756) 第三步 Activate：将上下文分发给人类、BI、AI 等多种消费者。
- [2:42:51](https://youtu.be/SEtvVtmC9rs?t=9771) Horizon Context 解决 Context Silo 问题：统一收集、增强为洞察、再分发。

![Why AI needs your context](images/Day2-流水稿/f645.jpg)

画面 [2:37:21](https://youtu.be/SEtvVtmC9rs?t=9441)：Why AI needs your context

![Select Star](images/Day2-流水稿/f652.jpg)

画面 [2:39:31](https://youtu.be/SEtvVtmC9rs?t=9571)：Select Star

![Horizon Catalog](images/Day2-流水稿/f654.jpg)

画面 [2:40:27](https://youtu.be/SEtvVtmC9rs?t=9627)：Horizon Catalog

![Snowflake Horizon Catalog: Built for Trusted Answers](images/Day2-流水稿/f656.jpg)

画面 [2:40:56](https://youtu.be/SEtvVtmC9rs?t=9656)：Snowflake Horizon Catalog: Built for Trusted Answers

![Introducing Horizon Context](images/Day2-流水稿/f658.jpg)

画面 [2:41:36](https://youtu.be/SEtvVtmC9rs?t=9696)：Introducing Horizon Context

### Collect：元数据连接器与全资产搜索

- [2:43:10](https://youtu.be/SEtvVtmC9rs?t=9790) Collect 阶段用内置连接器通过 service account 或 programmatic access token 拉取元数据，每日刷新；OpenLineage API push 模式外部血缘已 GA，连接不收费。
- [2:43:26](https://youtu.be/SEtvVtmC9rs?t=9806) 提供 20 多个开箱即用的连接器（public preview），pull 机制每日刷新。
- [2:43:44](https://youtu.be/SEtvVtmC9rs?t=9824) 暂无连接器的来源可通过兼容 OpenLineage 的 API push 元数据；存储在对齐 OpenLineage 标准的元模型中。
- [2:44:22](https://youtu.be/SEtvVtmC9rs?t=9862) 采集后 Universal Search 与 Horizon Catalog 可展示 Snowflake 之外的数据，如 Power BI 血缘、dbt 模型服务 Tableau 报表、Postgres 数据源，全部在单一界面呈现。
- [2:44:38](https://youtu.be/SEtvVtmC9rs?t=9878) agent 或人类都能通过搜索获取整个数据资产的上下文。

![Collect: leverage built-in connectors to ingest metadata & logs](images/Day2-流水稿/f659.jpg)

画面 [2:43:10](https://youtu.be/SEtvVtmC9rs?t=9790)：Collect: leverage built-in connectors to ingest metadata & logs

![Browse and Search Across Your Entire Data Estate](images/Day2-流水稿/f663.jpg)

画面 [2:44:23](https://youtu.be/SEtvVtmC9rs?t=9863)：Browse and Search Across Your Entire Data Estate

### Enrich：增强上下文的多种方式

- [2:44:54](https://youtu.be/SEtvVtmC9rs?t=9894) Enrich 阶段提供多种原生增强方式，遵循 AI 建议、人工审核批准的模式。
- [2:45:09](https://youtu.be/SEtvVtmC9rs?t=9909) Semantic Views 定义表间关系和具体指标，让 agent 或 BI 每次以相同计算方式产出同一指标。
- [2:45:39](https://youtu.be/SEtvVtmC9rs?t=9939) 自动生成描述和标签（Cortex 生成文档并向下游传播），支持认证作为信任信号，由人工批准或拒绝。
- [2:45:54](https://youtu.be/SEtvVtmC9rs?t=9954) 自动拼接跨平台端到端列级血缘，并收集使用信号计算 Popularity 分数。
- [2:46:07](https://youtu.be/SEtvVtmC9rs?t=9967) Popularity 基于使用频率和近期用户数计算，UI 以柱状条展示，悬停可查看访问人数和次数。
- [2:46:37](https://youtu.be/SEtvVtmC9rs?t=9997) 认证加高 Popularity 可作为信任信号，人类或 agent 搜索时即可知这是可信副本。
- [2:46:58](https://youtu.be/SEtvVtmC9rs?t=10018) 端到端跨平台血缘是 Enrich 最重要的一项；多数厂商缺 BI 侧或数据源侧血缘，很多技术难以做到列级血缘。
- [2:47:13](https://youtu.be/SEtvVtmC9rs?t=10033) 这是 Snowflake 收购 Select Star 并内置到 Horizon Catalog 的原因。
- [2:47:58](https://youtu.be/SEtvVtmC9rs?t=10078) Semantic View Autopilot：无需手工编码，可上传 Power BI 或 Tableau 报表自动创建 Semantic Views。
- [2:48:28](https://youtu.be/SEtvVtmC9rs?t=10108) 把 BI 系统的语义模型带入 Snowflake 统一到一处，是重大的 enrichment。
- [2:48:49](https://youtu.be/SEtvVtmC9rs?t=10129) AI 会建议描述、PII 分类、tags、列级血缘、质量检查及 Semantic View Autopilot。
- [2:49:21](https://youtu.be/SEtvVtmC9rs?t=10161) 总体模式是 "AI suggests, people certify"，人类 steward 始终在环审批或编辑。

![How Snowflake enriches context](images/Day2-流水稿/f665.jpg)

画面 [2:44:58](https://youtu.be/SEtvVtmC9rs?t=9898)：How Snowflake enriches context

![Enrich:End-to-end Lineage](images/Day2-流水稿/f672.jpg)

画面 [2:47:02](https://youtu.be/SEtvVtmC9rs?t=10022)：Enrich:End-to-end Lineage

![Enrich: Semantic model understanding](images/Day2-流水稿/f680.jpg)

画面 [2:48:01](https://youtu.be/SEtvVtmC9rs?t=10081)：Enrich: Semantic model understanding

### Activate：CoCo、CoWork 与搜索演进

- [2:49:36](https://youtu.be/SEtvVtmC9rs?t=10176) Activate：元数据要能送到消费者手中，第一项新功能是编码 harness CoCo（Snowflake CoWork）。
- [2:49:51](https://youtu.be/SEtvVtmC9rs?t=10191) CoCo 使用 Universal Search 自动发现最合适的 Semantic View（已 GA），无需分析师记住名称。
- [2:50:22](https://youtu.be/SEtvVtmC9rs?t=10222) CoWork 通过 profiles 自动把问题路由到正确的 agent，例如组合 finance、sales、marketing agent 为 Go to Market profile。
- [2:50:38](https://youtu.be/SEtvVtmC9rs?t=10238) 用户无需指定具体 agent，CoWork 借助 Intelligence Search 与 Metadata Enrichment 自动路由。
- [2:50:53](https://youtu.be/SEtvVtmC9rs?t=10253) 一切由搜索驱动，回顾 Snowflake 中搜索的演进：搜索是消费者使用元数据的基础方式。
- [2:51:03](https://youtu.be/SEtvVtmC9rs?t=10263) 最基础是按对象类型/名称查找（如问哪里有某类数据集、我是否有权限）。
- [2:51:34](https://youtu.be/SEtvVtmC9rs?t=10294) 搜索延伸到任务型问题，例如「发货延迟对客户流失的影响」，无需指定表名或 Semantic View。
- [2:51:50](https://youtu.be/SEtvVtmC9rs?t=10310) CoCo/CoWork 自动理解意图，借助 Horizon Catalog 在后台搜索并返回结果。
- [2:52:08](https://youtu.be/SEtvVtmC9rs?t=10328) 搜索输入包括搜索词、过滤器（如近一年活跃客户）以及来自用户和 agent 的权限（privileges）。
- [2:52:39](https://youtu.be/SEtvVtmC9rs?t=10359) 第一层是关键词搜索；第二层是向量嵌入的语义搜索，例如搜 customer 也匹配 party、applicant。
- [2:53:09](https://youtu.be/SEtvVtmC9rs?t=10389) 排序使用启发式信号：Popularity、是否认证、标签等置顶，最后有基于 LLM 的 re-ranking。
- [2:53:25](https://youtu.be/SEtvVtmC9rs?t=10405) 画面：Universal Search 持续改进——结果更相关、速度提升最高 30%、覆盖新增 Tableau dashboards、dbt models、external tables 和 Glue Iceberg。
- [2:53:35](https://youtu.be/SEtvVtmC9rs?t=10415) Horizon Context 跨多个 surface 复用：人工搜索、steward 查看血缘打标签、BI 工具、Cortex Agents 和 CoCo。
- [2:53:36](https://youtu.be/SEtvVtmC9rs?t=10416) 画面：定义一次，所有消费者共用同一治理上下文；访问控制、masking 和 row-access policy 对所有消费者一致。

### 演示：Snowsight 中的 Collect 与 Enrich

- [2:53:58](https://youtu.be/SEtvVtmC9rs?t=10438) 进入演示：Snowsight 左侧有 Horizon Catalog 菜单，聚焦 Catalog 子菜单。
- [2:54:32](https://youtu.be/SEtvVtmC9rs?t=10472) 演示画面：Horizon Catalog 首页为改版后的 Universal Search 页面，含 Catalog explorer（Data Products 141、Databases 74）与 Recently viewed。
- [2:54:52](https://youtu.be/SEtvVtmC9rs?t=10492) Universal Search 可直接搜索 loan performance 或 customer orders 等关键词。
- [2:55:08](https://youtu.be/SEtvVtmC9rs?t=10508) 演示按 collect、enrich、activate 三步展开，首先查看 Connections 采集连接。
- [2:55:24](https://youtu.be/SEtvVtmC9rs?t=10524) 数据连接支持 AWS Glue、Google、Microsoft OneLake、Databricks Unity Catalog 等外部 Iceberg catalog，externally managed Iceberg metadata 已 GA，可无需复制数据直接查询。
- [2:55:37](https://youtu.be/SEtvVtmC9rs?t=10537) Metadata connections（PREVIEW）支持超过 20 个元数据来源，演示中已建好 Postgres、dbt、Tableau 连接。
- [2:55:59](https://youtu.be/SEtvVtmC9rs?t=10559) 演示画面：编辑 Tableau 连接，填服务器信息后选择要采集的 projects（如 Admin Insights、LENDING_REPORTS）。
- [2:56:08](https://youtu.be/SEtvVtmC9rs?t=10568) 配置 dbt 连接：新建连接、选择 dbt 类型、上传或指向相关信息。
- [2:56:24](https://youtu.be/SEtvVtmC9rs?t=10584) 除拉取外还支持推送：OpenLineage 兼容血缘（如 Airflow）可通过 API 推送到 Snowflake。
- [2:56:37](https://youtu.be/SEtvVtmC9rs?t=10597) 画面：PostgreSQL 显示 Error（实例已关闭但元数据仍有效），dbt 和 Tableau 为 Connected。
- [2:56:52](https://youtu.be/SEtvVtmC9rs?t=10612) Tableau 错误详情：无法访问 Admin Insights datasources，不影响演示场景。
- [2:57:08](https://youtu.be/SEtvVtmC9rs?t=10628) 采集后通过 Universal Search 或 Catalog explorer 探索；进入 LENDING_ARREARS_REPORT。
- [2:57:21](https://youtu.be/SEtvVtmC9rs?t=10641) 画面提示 Lineage Unavailable 的两种原因：无上下游血缘；超过一年的血缘不再保留。
- [2:57:40](https://youtu.be/SEtvVtmC9rs?t=10660) PostgreSQL applications 表的 Lineage 因最近一次刷新而暂不可用。
- [2:57:54](https://youtu.be/SEtvVtmC9rs?t=10674) 画面：applications 表含 8 列（applicant_name、credit_score 等），创建于 Nov 22, 2026。
- [2:57:58](https://youtu.be/SEtvVtmC9rs?t=10678) 搜索 FCT_LOAN_APPLICATIONS 可发现 Snowflake 表，显示已认证（certified）及流行度：被 3 个用户查询过 50 次。
- [2:58:13](https://youtu.be/SEtvVtmC9rs?t=10693) 搜索结果还聚合 dbt 报告、代码文件、Tableau 报告、Streamlit 应用（如 CORTEX_AGENT_CHAT_APP）及 Postgres 信息。
- [2:58:29](https://youtu.be/SEtvVtmC9rs?t=10709) 可按类型筛选（如仅 tables and views），采集完成后即可在 Catalog 中探索。
- [2:58:47](https://youtu.be/SEtvVtmC9rs?t=10727) 进入 Enrich 步骤：导航到 FCT_LOAN_APPLICATIONS，展示列级基本信息。
- [2:59:13](https://youtu.be/SEtvVtmC9rs?t=10753) 画面：FCT_LOAN_APPLICATIONS 共 12 列（含 RISK_BAND、IS_APPROVED 等），500 行、25.0KB。
- [2:59:17](https://youtu.be/SEtvVtmC9rs?t=10757) CUSTOMER_ID 列带有 PII 标签和 MASK_PI_STRING 掩码策略，按角色访问时看到掩码后的值。
- [2:59:33](https://youtu.be/SEtvVtmC9rs?t=10773) 掩码按角色生效：演示者角色看到的是掩码后的乱码而非明文；列描述当前为空。

![Metadata Connectors](images/Day2-流水稿/f661.jpg)

画面 [2:44:10](https://youtu.be/SEtvVtmC9rs?t=9850)：Metadata Connectors

### AI 生成列描述与批准流程

- [2:59:48](https://youtu.be/SEtvVtmC9rs?t=10788) 点击 Generate descriptions，用 Cortex AI 基于样本值和采集时获取的元数据生成列描述；需选择 warehouse（DASH_WH_SI），并可开启“使用样本值提升准确性”。
- [2:59:53](https://youtu.be/SEtvVtmC9rs?t=10793) 大表每次最多生成 50 列描述，只包含尚无描述的列，通常耗时约 1 分钟。
- [3:00:04](https://youtu.be/SEtvVtmC9rs?t=10804) 作为 steward 可接受、编辑生成的描述，并可向 Snowflake 反馈准确与否及原因；演示中选择“准确”并批准保存。
- [3:00:19](https://youtu.be/SEtvVtmC9rs?t=10819) 点击保存后提示“12 descriptions have been saved”，流程为 AI 建议、人工批准；表级别描述同样可用此方式生成。
- [3:00:32](https://youtu.be/SEtvVtmC9rs?t=10832) 表级别还有 Snowflake 原生自动附带的增强信息：认证标签（certification）、流行度分数，以及 domain（LENDING）和 data layer（MART）等标签，帮助消费者定位数据。

![Enrich: Popularity and Certification](images/Day2-流水稿/f668.jpg)

画面 [2:46:06](https://youtu.be/SEtvVtmC9rs?t=9966)：Enrich: Popularity and Certification

### 数据质量检查

- [3:00:47](https://youtu.be/SEtvVtmC9rs?t=10847) 第二层增强是数据质量：可创建数据质量规则并绑定到具体对象。
- [3:01:01](https://youtu.be/SEtvVtmC9rs?t=10861) FCT_LOAN_APPLICATIONS 显示 1/4 质量检查失败，质量维度含 Freshness（正在建立基线）和 Volume（Row count 检查全部通过）。
- [3:01:08](https://youtu.be/SEtvVtmC9rs?t=10868) 演示了 4 个数据质量检查中 1 个失败：规则设定期望无高风险贷款获批，但实际有若干条被批准。
- [3:01:19](https://youtu.be/SEtvVtmC9rs?t=10879) 失败检查为 APPROVED_HIGH_RISK_COUNT（基于 RISK_BAND、IS_APPROVED 列），期望 NO_HIGH_RISK_APPROVALS（value=0）失败，当前值 73，上次运行约 47 分钟前。
- [3:01:24](https://youtu.be/SEtvVtmC9rs?t=10884) 其他质量指标包括行数（500，通过）、LOAN_ID 重复计数（0，通过）、Freshness（建立基线中）；新建检查可让 Cortex Data Quality 自动生成，也可手动设置或自行编写策略（policy）。
- [3:01:40](https://youtu.be/SEtvVtmC9rs?t=10900) Set up a quality check 面板提供的检查类型包括 Freshness、Volume、Nulls、Blanks、Uniqueness、Accepted values。

### 端到端血缘与访问治理

- [3:02:01](https://youtu.be/SEtvVtmC9rs?t=10921) 端到端血缘中，若下游对象无访问权限，只能看到存在下游依赖但看不到对象本身；这一元数据本身已很有价值。
- [3:02:23](https://youtu.be/SEtvVtmC9rs?t=10943) 打开 FCT_LOAN_APPLICATIONS 的血缘视图，可见 STG_APPLICATIONS、STG_CREDIT_NOTES 等源表及 LENDING_DB、LENDING_DEMO 间关联；接着查看 FCT Loan Performance 表的列级端到端血缘。
- [3:02:39](https://youtu.be/SEtvVtmC9rs?t=10959) 血缘图支持 Expand everything upstream，可追溯到源头 Postgres 的 LoanID 字段，经多个数据库最终落入 Data Mart，并可从 Postgres 一路看到 Tableau。
- [3:03:09](https://youtu.be/SEtvVtmC9rs?t=10989) 这是列级血缘（column-level lineage）；点击节点间的箭头可查看构建该数据资产的实际逻辑（SQL 查询详情），对依赖分析很有价值。
- [3:03:17](https://youtu.be/SEtvVtmC9rs?t=10997) STG_APPLICATIONS 到 FCT_LOAN_APPLICATIONS 的血缘详情，含 Duration 0.4s、Query ID、Row count 1000 及 create or replace transient table 的 SQL。
- [3:03:26](https://youtu.be/SEtvVtmC9rs?t=11006) Access 页签属于治理功能而非 enrichment：Applied policies 有 MASK_PII_STRING 掩码策略（对风险分析师以外的角色屏蔽 PII 字符串）；Privileges 含 ACCOUNTADMIN/DBT_ROLE 的 OWNERSHIP、TABLEAU_ROLE 的 SELECT；还有近 30 天访问历史。
- [3:03:28](https://youtu.be/SEtvVtmC9rs?t=11008) 若数据集由 ETL pipeline 管理，Copy history 页签还能看到加载历史；本次演示为一次性创建，故显示 No copies found。

![Enrich:End-to-end Lineage](images/Day2-流水稿/f672.jpg)

画面 [2:47:02](https://youtu.be/SEtvVtmC9rs?t=10022)：Enrich:End-to-end Lineage

### Semantic View Autopilot

- [3:03:46](https://youtu.be/SEtvVtmC9rs?t=11026) 另一种 enrichment 是 Semantic View Autopilot：在 workspace 新建 Semantic view（示例命名 Lending_test），有三种方式——AI 创建、手动创建、或用 Autopilot 从已连接的 BI 工具导入。
- [3:04:12](https://youtu.be/SEtvVtmC9rs?t=11052) Create semantic view 流程为 Provide context、Select tables、Select columns、命名；可从 Connected BI tools 导入（SQL queries、Tableau、Power BI、Looker 等）。
- [3:04:19](https://youtu.be/SEtvVtmC9rs?t=11059) 已配置 Tableau 连接可直接导入 BI 语义模型，也可上传本地文件；本次上传仅含元数据的 Power BI 模板文件（LENDING_Portfolio.pbix），由 Semantic View Autopilot 自动生成语义视图。
- [3:04:50](https://youtu.be/SEtvVtmC9rs?t=11090) 语义视图命名 LENDING_TEST，存放于 LENDING_DB 的 LENDING_DEMO schema，点击 Deploy 开始生成。
- [3:05:21](https://youtu.be/SEtvVtmC9rs?t=11121) Autopilot 解析了 Power BI 语义模型，转换为多个逻辑表（FCT_LOAN_APPLICATIONS、FCT_LOAN_PERFORMANCE、DIM_CUSTOMER）并识别出表间关系及指标，约一分钟完成。
- [3:05:31](https://youtu.be/SEtvVtmC9rs?t=11131) 生成完成后提示下一步可从建议面板添加 verified queries 以提升模型质量；Custom instructions（问题分类、SQL 生成）默认未设置，可点击编辑添加规则。
- [3:05:36](https://youtu.be/SEtvVtmC9rs?t=11136) 语义视图就绪后可直接到 playground 提问（如“解释这个数据集”），enrichment 立刻见效，无需花大量时间手工构建。
- [3:05:52](https://youtu.be/SEtvVtmC9rs?t=11152) 回顾：Collect（推拉信息）与 Enrich（Semantic View Autopilot、Lineage、Data Quality、Popularity score 等启发式）已讲完，最后一步是 Activate（激活使用）。

![Enrich: Semantic model understanding](images/Day2-流水稿/f680.jpg)

画面 [2:48:01](https://youtu.be/SEtvVtmC9rs?t=10081)：Enrich: Semantic model understanding

### 激活：搜索与 Agent 数据发现

- [3:06:03](https://youtu.be/SEtvVtmC9rs?t=11163) 在 Horizon Catalog 搜索“loan performance”这类自由字符串即可匹配出对象（FCT_LOAN_PERFORMANCE、FCT_LOAN_APPLICATIONS、FHFA_MORTGAGE_PERFORMANCE_* 等），有权限即可 Quick view 并跳转。
- [3:06:19](https://youtu.be/SEtvVtmC9rs?t=11179) 搜索还能带出不在 Snowflake 内、但已被索引到 Snowflake 的对象；也可直接输入精确对象名，通过 deep link 跳转到该对象。
- [3:06:35](https://youtu.be/SEtvVtmC9rs?t=11195) 演示语义搜索：输入与表名和元数据无关的业务概念 delinquency（拖欠），仍能匹配到相关对象。
- [3:06:45](https://youtu.be/SEtvVtmC9rs?t=11205) 搜 delinquency 时 FCT_LOAN_PERFORMANCE 排在首位，因为其元数据和数据可用于推导拖欠指标；搜索既可以是字面搜索也可以是理解语义的 Semantic Search。
- [3:06:57](https://youtu.be/SEtvVtmC9rs?t=11217) delinquency 搜索结果（Tables & views 类型）包括 FCT_LOAN_PERFORMANCE、HOME_LOAN_SNAPSHOT、FCT_LOAN_APPLICATIONS、LOAN_RISK_SCORE，可按 Type/Source/Database/Created/Updated 过滤。
- [3:07:18](https://youtu.be/SEtvVtmC9rs?t=11238) 转为演示 agent 如何做：在 CoWork（识别为 CoCo）中提问“where can I find loan performance data? list the tables”。
- [3:07:34](https://youtu.be/SEtvVtmC9rs?t=11254) CoWork 触发了 Snowflake Object Discovery 子 agent，底层执行 Horizon Catalog Search 查找与 loan performance 相关的对象。
- [3:08:08](https://youtu.be/SEtvVtmC9rs?t=11288) 搜索结果返回后，可继续向 agent 提出面向行动/业务的问题，如 what's driving arrears in our lending portfolio、what's driving high risk approval。
- [3:08:34](https://youtu.be/SEtvVtmC9rs?t=11314) Agent 推荐最佳数据源为 Loan Performance，并基于已有搜索上下文使用 loan applications 与 loan performance 回答业务问题。
- [3:08:49](https://youtu.be/SEtvVtmC9rs?t=11329) 无论是业务问题还是目录列举，agent 都会执行有针对性的搜索，查找已被授权访问的 semantic view 并返回结果。
- [3:09:04](https://youtu.be/SEtvVtmC9rs?t=11344) 结果返回并注明数据来自 FCT Loan Performance 且为 certified，让用户知道使用的是可信数据副本。
- [3:09:04](https://youtu.be/SEtvVtmC9rs?t=11344) Agent 生成了按产品统计月度 arrears 趋势的 SQL，给出业务洞察：商业贷款和中高风险借款人驱动，2025 年 10 月拖欠率 14.1%，拖欠余额 $3.78M。
- [3:09:20](https://youtu.be/SEtvVtmC9rs?t=11360) certified 标签来自 Enrich 阶段的标记，由此完成从 Collect、Enrich 到 Activate 的闭环，演示结束。

![Browse and Search Across Your Entire Data Estate](images/Day2-流水稿/f663.jpg)

画面 [2:44:23](https://youtu.be/SEtvVtmC9rs?t=9863)：Browse and Search Across Your Entire Data Estate

### 现状与路线图

- [3:09:34](https://youtu.be/SEtvVtmC9rs?t=11374) Horizon Context 现已 public preview，对所有账户开放；已有 20 多个 connectors 可接入数据。
- [3:09:39](https://youtu.be/SEtvVtmC9rs?t=11379) Metadata connectors 共 20 个来源——10 个 BI 工具（Tableau、Power BI、Looker 等）、9 个源数据库（PostgreSQL、SQL Server 等）、1 个管道工具（dbt，另支持 OpenLineage push 如 Airflow）；public preview、AWS 与 Azure 商业区域、连接免费、每 24 小时刷新，支持跨平台 column-level lineage 与编辑外部资产描述/标签/联系人。
- [3:09:53](https://youtu.be/SEtvVtmC9rs?t=11393) 路线图分三步——Collect（Snowflake 原生元数据、Metadata Connectors、非结构化内容）、Enrich（Business Ontology、Cortex Sense、Semantic Views、Horizon Context、Horizon Catalog）、Activate（CoWork/CoCo/Streamlit/Dashboards、外部 Agents（MCP、Cortex Code Plugins）、BI 伙伴与数据应用）。
- [3:10:05](https://youtu.be/SEtvVtmC9rs?t=11405) 下一步扩展方向之一是 Business Ontology：教 agent 理解 customer、product、loan 等业务概念及其映射关系，进一步丰富检索；目前为 private preview。
- [3:10:21](https://youtu.be/SEtvVtmC9rs?t=11421) 面对上万个对象不可能全部建 semantic view，只在需要精确计算指标处创建；Ontology 提供概念含义，其余由 Cortex Sense 托管上下文运行时覆盖。
- [3:10:53](https://youtu.be/SEtvVtmC9rs?t=11453) Cortex Sense 汇总 Semantic View、Ontology、connector 带入的上下文，并自动学习整个数据平台的上下文，即 full context management within Snowflake。
- [3:11:25](https://youtu.be/SEtvVtmC9rs?t=11485) 上手路径：Snowsight > Catalog > Connections（public preview），可立即开始实验。
- [3:12:19](https://youtu.be/SEtvVtmC9rs?t=11539) 观众提问：Horizon Catalog 是否支持 Iceberg REST specification？回答：原生支持 Iceberg REST Catalog，Snowflake managed 和 externally managed 两种模式都支持。
- [3:12:42](https://youtu.be/SEtvVtmC9rs?t=11562) Snowflake 文档中有受支持引擎列表，如 Spark、Flink、Trino 等。

![Metadata Connectors](images/Day2-流水稿/f661.jpg)

画面 [2:44:10](https://youtu.be/SEtvVtmC9rs?t=9850)：Metadata Connectors


## 10. 构建与共享 AI 驱动的多模态数据产品

### 概要

新议题开场：主持人 Louis 介绍 Accenture 的 Somen Swain（Snowflake Data Superhero），将讲解如何构建可共享的 AI 驱动多模态数据产品，把结构化、半结构化与非结构化数据整合起来，并兼顾安全与互操作性。

### 主题引入：多模态数据产品与协作

- [3:13:55](https://youtu.be/SEtvVtmC9rs?t=11635) 议题从上下文转向可构建、可共享的内容：AI 驱动的数据产品，将结构化、半结构化与非结构化数据整合，兼顾安全与互操作性
- [3:14:26](https://youtu.be/SEtvVtmC9rs?t=11666) 演讲涵盖多模态数据产品背后的设计选择，包括 catalogs、open table formats（如 Iceberg）与 AI 能力如何协同
- [3:16:15](https://youtu.be/SEtvVtmC9rs?t=11775) 演讲标题为 Build and Share AI-Powered Multimodal Data Products，副标题为将所有数据模态统一为受治理的 AI-ready 产品并安全地大规模共享，约 30 分钟
- [3:16:54](https://youtu.be/SEtvVtmC9rs?t=11814) 演讲结构：先讲概念与设计思路，随后演示如何创建和处理多模态数据产品
- [3:17:04](https://youtu.be/SEtvVtmC9rs?t=11824) 将展示如何激活 Snowflake AI 技术栈中的关键能力，最后讲解如何把所有组件打包成 share 跨平台共享
- [3:17:32](https://youtu.be/SEtvVtmC9rs?t=11852) 任何实体的完整记录天然是多模态的：Patient 360 病患记录包含 9+ 种数据模态；单家门店运营产生 10+ 种数据模态
- [3:17:35](https://youtu.be/SEtvVtmC9rs?t=11855) 以医疗行业 Patient 360 为例：数据来自异构系统，包括 CSV 文件、音频、视频等多种形式
- [3:18:06](https://youtu.be/SEtvVtmC9rs?t=11886) 零售行业示例：门店内实体组件可能故障，仍需依赖多源数据集做分析
- [3:18:43](https://youtu.be/SEtvVtmC9rs?t=11923) 这些场景的数据可能来自 IoT 设备、音频、视频文件，甚至包含不同语言的人声交互，这正是 Multimodal Data Processing 的用武之地
- [3:19:15](https://youtu.be/SEtvVtmC9rs?t=11955) 需要一个单一平台统一处理所有多模态数据，而不是音频一个平台、视频另一个平台——对 Accenture 而言这个平台就是 Snowflake
- [3:19:58](https://youtu.be/SEtvVtmC9rs?t=11998) AI + Multimodal Flywheel：AI 让多模态数据可理解（从被动存储到主动智能），多模态数据让 AI 更准确（从局部图景到完整现实），构成相互增强的飞轮
- [3:20:15](https://youtu.be/SEtvVtmC9rs?t=12015) 理解（Understand）：例如从一张图片中提取所需洞察
- [3:20:46](https://youtu.be/SEtvVtmC9rs?t=12046) 准确性（Accuracy）：图片单独看意义有限，需与其他数据集整合，AI 组件的准确性在多模态场景下很关键
- [3:21:08](https://youtu.be/SEtvVtmC9rs?t=12068) 协作七大理由：Network Effects、Contextual AI、Velocity、Trust、Governance、Ecosystem、Grounding（减少 AI 幻觉）
- [3:21:17](https://youtu.be/SEtvVtmC9rs?t=12077) 协作（Collaborate）：如何把数据集访问权提供给合作伙伴并推广到生态系统，同时保持信任；共享的数据集也需要做好 grounding
- [3:21:47](https://youtu.be/SEtvVtmC9rs?t=12107) 协作的重要工具是 Snowflake 的 share 能力；[3:22:02] 沿 medallion architecture 构建数据产品，之后通过 share 打包推送下游
- [3:22:19](https://youtu.be/SEtvVtmC9rs?t=12139) 在 Snowflake 中构建与共享多模态数据产品可按五步方法完成，全部原生支持
- [3:22:29](https://youtu.be/SEtvVtmC9rs?t=12149) 五步：1 Onboard Multimodal Data (Access or Ingest)；2 Transform with AI (Extract, Enrich & Store)；3 Enable AI Consumption (Semantics & Context)；4 Activate via Agents (Agents & Orchestration)；5 Share Securely (Data Products, Agents & Collaboration)；外加 Data & AI Governance 贯穿全局
- [3:24:25](https://youtu.be/SEtvVtmC9rs?t=12265) Components of Collaboration：可共享 Data、Code、Agents、Metadata、Documentation；共享对象包括内部团队及 Clients、Partners、Vendors、Franchises、Regulators；共享应 Secure、Resilient、Automated、Observable、Discoverable、Interoperable、Cost-Effective、Compliant

![How to Build and Share AI-Powered Multimodal Data Products](images/Day2-流水稿/f870.jpg)

画面 [3:13:57](https://youtu.be/SEtvVtmC9rs?t=11637)：How to Build and Share AI-Powered Multimodal Data Products

![Build and Share AI-Powered Multimodal Data Products](images/Day2-流水稿/f878.jpg)

画面 [3:15:38](https://youtu.be/SEtvVtmC9rs?t=11738)：Build and Share AI-Powered Multimodal Data Products

![Why AI-Powered Multimodal Data Product](images/Day2-流水稿/f882.jpg)

画面 [3:17:32](https://youtu.be/SEtvVtmC9rs?t=11852)：Why AI-Powered Multimodal Data Product

![The AI + Multimodal Flywheel](images/Day2-流水稿/f884.jpg)

画面 [3:19:58](https://youtu.be/SEtvVtmC9rs?t=11998)：The AI + Multimodal Flywheel

![What Does It Take to Build?](images/Day2-流水稿/f890.jpg)

画面 [3:22:29](https://youtu.be/SEtvVtmC9rs?t=12149)：What Does It Take to Build?

### 演示用例：FreshMart 冷链故障

- [3:24:39](https://youtu.be/SEtvVtmC9rs?t=12279) 用端到端用例 FreshMart 演示在 Snowflake 治理边界内如何实现
- [3:25:04](https://youtu.be/SEtvVtmC9rs?t=12304) 用例背景：零售店 Metro Flagship 在假日周发生冷链故障，证据散落在 8 个异构数据源（POS、传感器、政策文档、图像、视频、通话、评论等），VP 想知道发生了什么、损失多少、该怎么办
- [3:25:10](https://youtu.be/SEtvVtmC9rs?t=12310) 冷藏柜超 5°C 达 154 小时，乳制品销售额较基线下降 69%
- [3:25:24](https://youtu.be/SEtvVtmC9rs?t=12324) 冷藏柜要求保持 5°C 以下，超过 150 小时冷藏柜无法工作
- [3:25:55](https://youtu.be/SEtvVtmC9rs?t=12355) 结构化与非结构化数据需汇总到一处才能得出指标
- [3:26:10](https://youtu.be/SEtvVtmC9rs?t=12370) 分析目标：端到端发生了什么、营收影响、该店相对其他门店的表现
- [3:26:32](https://youtu.be/SEtvVtmC9rs?t=12392) 新增关键数字：$6.1K 的销售损失+损耗，$650 可追回的供应商赔偿
- [3:27:07](https://youtu.be/SEtvVtmC9rs?t=12427) 演示使用 Snowflake CoWork，通过自然语言提问即可获得综合洞察
- [3:27:08](https://youtu.be/SEtvVtmC9rs?t=12428) 结构化数据通过语义视图 STORE_OPS_SV（含 14 个指标、同义词和 AI_SQL_GENERATION 规则）回答『发生了什么』；非结构化数据通过 Cortex Search STORE_OPS_SEARCH（28 条证据的混合检索，可按 STORE_ID、SOURCE_TYPE 过滤）回答『为什么』
- [3:27:11](https://youtu.be/SEtvVtmC9rs?t=12431) 演示界面为 FreshMart Store Ops Copilot，提供 Get Morning Brief、Key metrics check-in 等自动化及示例问题
- [3:28:08](https://youtu.be/SEtvVtmC9rs?t=12488) 自然语言问题最终交给 Cortex Agent 处理，它汇总多个源系统给出答案

![Why Collaborate?](images/Day2-流水稿/f886.jpg)

画面 [3:21:08](https://youtu.be/SEtvVtmC9rs?t=12068)：Why Collaborate?

![Components of Collaboration](images/Day2-流水稿/f892.jpg)

画面 [3:24:25](https://youtu.be/SEtvVtmC9rs?t=12265)：Components of Collaboration

![BUILDING ON SNOWFLAKE](images/Day2-流水稿/f894.jpg)

画面 [3:24:39](https://youtu.be/SEtvVtmC9rs?t=12279)：BUILDING ON SNOWFLAKE

![The Business Challenge at Metro Flagship](images/Day2-流水稿/f895.jpg)

画面 [3:25:04](https://youtu.be/SEtvVtmC9rs?t=12304)：The Business Challenge at Metro Flagship

![Good morning, Somen What insights can I help with?](images/Day2-流水稿/f912.jpg)

画面 [3:27:11](https://youtu.be/SEtvVtmC9rs?t=12431)：Good morning, Somen What insights can I help with?

### Agent 分析结果与建议行动

- [3:28:40](https://youtu.be/SEtvVtmC9rs?t=12520) Agent 回答摘要：11 月 22-28 日 store 104 Riverside 发生乳制品冷链故障，感恩周期间货架清空、销售下滑，5 名顾客投诉食品安全，其他门店无类似问题
- [3:28:55](https://youtu.be/SEtvVtmC9rs?t=12535) 根因一：11 月 23 日接受了温度 6.1°C 的供应商热交付（Alpine Dairy 发票 INV-AD-33021，卡车 #RT-11），员工仍签收，违反 SOP 要求拒收 4°C 以上乳制品交付
- [3:29:11](https://youtu.be/SEtvVtmC9rs?t=12551) 根因二：乳制品冷柜故障且一周内未修复，记录到 152 小时高于 5°C（其他门店为 0 小时）
- [3:29:18](https://youtu.be/SEtvVtmC9rs?t=12558) 总成本 $6,756.78：乳制品销售损失 $3,969.78、损耗 $2,137.00、Alpine Dairy 应赔 $650.00
- [3:29:25](https://youtu.be/SEtvVtmC9rs?t=12565) $650 为热交付的全额赔偿：合同要求 4°C 以上的交付 100% 赔付，即使门店已签收，索赔须在交付后 30 天内（12 月 23 日前）提交
- [3:29:34](https://youtu.be/SEtvVtmC9rs?t=12574) 与其他门店对比：store 104 乳制品销售仅 $1,473、环比下降 69.4%，在架率 14.3%（目标 97.5%）
- [3:29:50](https://youtu.be/SEtvVtmC9rs?t=12590) 这是全网唯一一次热交付，共 6 条顾客反馈全部负面、其中 5 条为食品安全投诉
- [3:30:04](https://youtu.be/SEtvVtmC9rs?t=12604) Agent 回答整合了文档（发票、司机备注）、货架相机照片和 CCTV 视频中的信息
- [3:30:16](https://youtu.be/SEtvVtmC9rs?t=12616) 货架相机（11 月 25 日）：critical，75% 排面空置（32 个仅填 8 个），对比 store 101 空置率 18.8%；CCTV：乳制品通道缺货、挂 out-of-order 标识，两名顾客空手离开
- [3:30:28](https://youtu.be/SEtvVtmC9rs?t=12628) 顾客来电为西班牙语（已翻译）：牛奶温热结块、孩子生病、要求退款；评论区多条负面反馈（含西语、法语）
- [3:30:28](https://youtu.be/SEtvVtmC9rs?t=12628) 建议行动：立即开食品安全事件（3 起投诉触发政策）、12/23 前提交 $650 索赔、修冷柜、重新培训收货员工拒收 4°C 以上交付
- [3:30:37](https://youtu.be/SEtvVtmC9rs?t=12637) 回答这一个问题的背后是 Snowflake 的大量工程工作，平台原生处理音频、视频、传感器、结构化与非结构化数据
- [3:30:38](https://youtu.be/SEtvVtmC9rs?t=12638) Agent 主动提议可设置为每周一早覆盖所有门店的报告，尽早发现冷链问题
- [3:30:49](https://youtu.be/SEtvVtmC9rs?t=12649) 音频文件中语言不一定是英语（本例含西语、法语），agent 应用仍给出很好的洞察
- [3:31:31](https://youtu.be/SEtvVtmC9rs?t=12691) 修冷柜建议：升级至维修商和区域经理，用备用或租赁冷藏挂车过渡；追查为何传感器告警未得到 SOP 要求的 2 小时和 4 小时响应
- [3:31:31](https://youtu.be/SEtvVtmC9rs?t=12691) 后续可追问：store 104 每日乳制品超标时长/在架率/销售趋势，PRODUCE、BAKERY、FROZEN 是否也受影响，其他门店从 TRK-17 收货的温度合规情况

![The Business Challenge at Metro Flagship](images/Day2-流水稿/f908.jpg)

画面 [3:26:59](https://youtu.be/SEtvVtmC9rs?t=12419)：The Business Challenge at Metro Flagship

![The Answer: Evidence-Backed and Actionable](images/Day2-流水稿/f958.jpg)

画面 [3:38:44](https://youtu.be/SEtvVtmC9rs?t=13124)：The Answer: Evidence-Backed and Actionable

### 方案架构与五步构建路径

- [3:31:47](https://youtu.be/SEtvVtmC9rs?t=12707) 「From Challenges to Solutions」列出痛点与解法：数据分散在 8 种模态和系统、PDF/图片/视频/通话无法查询、指标与证据孤立、根因分析需人工拼接、共享意味着复制数据并暴露原始 PII
- [3:32:15](https://youtu.be/SEtvVtmC9rs?t=12735) 最终整个 agent 要打包进 share 交付，且根因分析需要覆盖数据的 360 度视角
- [3:32:31](https://youtu.be/SEtvVtmC9rs?t=12751) 整体架构「One Platform, Every Modality」：8 种源格式经过 5 个步骤（Onboard、Transform with AI、Enable AI use、Activate via agents、Share），全部在同一个治理 schema 内
- [3:32:31](https://youtu.be/SEtvVtmC9rs?t=12751) 8 种数据源：POS CSV.gz、供应商交付 CSV、多语言评论 CSV、冷柜 IoT NDJSON、SOP 与合同 PDF、货架相机 PNG、CCTV MP4、呼叫中心 MP3
- [3:32:33](https://youtu.be/SEtvVtmC9rs?t=12753) Transform with AI 使用 AI SQL 函数：AI_PARSE_DOCUMENT、AI_CLASSIFY、AI_EXTRACT、AI_COMPLETE（vision/video）、AI_TRANSCRIBE、AI_TRANSLATE、AI_SENTIMENT、AI_FILTER
- [3:32:46](https://youtu.be/SEtvVtmC9rs?t=12766) 所有模态都可轻松接入 Snowflake，无需依赖其他源系统
- [3:33:34](https://youtu.be/SEtvVtmC9rs?t=12814) AI_CLASSIFY 用于数据集分类，AI_PARSE_DOCUMENT 提取 PDF 指标，AI_TRANSCRIBE 从音频获取洞察；评论类数据也可用 AI SQL 函数做情感分析
- [3:35:38](https://youtu.be/SEtvVtmC9rs?t=12938) 创建服务后还必须为 agent 激活，agent 才能工作
- [3:36:23](https://youtu.be/SEtvVtmC9rs?t=12983) Step 5：agent 必须连同依赖对象一起打包进 share，否则单独打包无法工作；同一 share 可在组织内外使用
- [3:37:00](https://youtu.be/SEtvVtmC9rs?t=13020) Step 1：11 个暂存文件，约 4.6K 结构化行，7 个非结构化 FILE 对象，全部落在同一受治理、加密的 landing zone
- [3:37:09](https://youtu.be/SEtvVtmC9rs?t=13029) Step 2：PDF 走 AI_PARSE_DOCUMENT → AI_CLASSIFY → AI_EXTRACT（SLA 24h、合同 ≤4°C、$650 发票）；图像走 AI_COMPLETE（vision + JSON schema），Metro Flagship 75% 空架 CRITICAL；CCTV 走 AI_COMPLETE（video）；西班牙语通话走 AI_TRANSCRIBE → AI_TRANSLATE 并脱敏 PII
- [3:37:09](https://youtu.be/SEtvVtmC9rs?t=13029) 每个 AI 输出都带 AI_MODEL 和 AI_AT 时间戳存储，保证洞察可审计
- [3:37:46](https://youtu.be/SEtvVtmC9rs?t=13066) Step 3：Semantic View 接入 Cortex Analyst 回答『发生了什么』，Cortex Search 针对非结构化数据回答『为什么』；无需自己搭建向量库和分块策略，还可集成自定义工具与函数（本用例使用一个 UDF）
- [3:38:21](https://youtu.be/SEtvVtmC9rs?t=13101) Step 4：激活 Cortex Agent，可通过自然语言直接在 Snowflake 内提问；Agent 组件包括 StoreOpsAnalyst、StoreOpsSearch、EstimateLostSales（安全 SQL UDF），可通过 CoWork、Agents REST API 或 DATA_AGENT_RUN 使用，并集成到 Snowflake CoWork 作为交互体验层
- [3:38:44](https://youtu.be/SEtvVtmC9rs?t=13124) 演示答案：根因是冷柜故障及 6.1°C 高温配送；损失约 $3,970 销售损失 + $2,137 报损；可索回 $650 赔偿；5 起食安投诉（触发阈值为 3）；推荐行动：开食安事件单、确认维修、索赔、自动化告警、重新培训收货流程
- [3:39:03](https://youtu.be/SEtvVtmC9rs?t=13143) FRESHMART_STORE_OPS_DP 以 zero-copy 方式作为受治理的实时产品共享，包含 Cortex Agent、Semantic View、Cortex Search 服务、安全的 lost-sales UDF 和 6 张精选表，不复制数据、不暴露敏感原始内容
- [3:40:18](https://youtu.be/SEtvVtmC9rs?t=13218) 所有模态落在同一个加密 stage：CSV → COPY INTO TABLE，IoT NDJSON → VARIANT（alerts 保持 ARRAY），PDF/图片/视频/音频 → 通过 TO_FILE() 存为 FILE 数据类型

![From Challenges to Solutions](images/Day2-流水稿/f942.jpg)

画面 [3:31:54](https://youtu.be/SEtvVtmC9rs?t=12714)：From Challenges to Solutions

![Architecture: One Platform, Every Modality](images/Day2-流水稿/f946.jpg)

画面 [3:32:33](https://youtu.be/SEtvVtmC9rs?t=12753)：Architecture: One Platform, Every Modality

![Step 2 | Transform Content into Auditable AI Insights](images/Day2-流水稿/f949.jpg)

画面 [3:37:09](https://youtu.be/SEtvVtmC9rs?t=13029)：Step 2 | Transform Content into Auditable AI Insights

### Notebook 回顾

- [3:39:34](https://youtu.be/SEtvVtmC9rs?t=13174) 讲者切到 Jupyter Notebook（FreshMart_Multimodal_Demo.ipynb），快速回顾整个构建过程
- [3:39:47](https://youtu.be/SEtvVtmC9rs?t=13187) 回顾 Step 3：STORE_OPS_SV 含 14 个指标、同义词（OSA、shrink、OTD、warm deliveries）和 AI_SQL_GENERATION 规则；STORE_OPS_SEARCH 对 28 个证据条目做混合检索
- [3:39:55](https://youtu.be/SEtvVtmC9rs?t=13195) VP 的问题是 2026 年感恩节周（11/22-28）Store 104 Riverside 业绩未达标；一次冷柜故障留下 8 种模态的证据
- [3:40:04](https://youtu.be/SEtvVtmC9rs?t=13204) Step 1 首先创建 Database、Schema 和 Virtual Warehouse，然后 onboarding 多模态数据集，全部可直接载入 Snowflake，无需依赖其他平台

### 用 SQL 函数转换多模态数据

- [3:40:29](https://youtu.be/SEtvVtmC9rs?t=13229) 演示查询 DIRECTORY(@DEMO_DB.DEMO_SCHEMA.MM_STAGE) 列出 data/docs/images/video 目录下 11 个文件（customer_reviews.csv、iot_cooler_telemetry.ndjson.gz、sales_daily.csv.gz 等）及大小和修改时间。
- [3:40:51](https://youtu.be/SEtvVtmC9rs?t=13251) 画面：MULTIMODAL_FILES 表以受治理的 FILE 行保存非结构化文件，用 FL_GET_CONTENT_TYPE / FL_GET_SIZE 从 FILE_REF 读取 content type、大小、ETAG 等元数据，涵盖 mp3、pdf、png。
- [3:41:04](https://youtu.be/SEtvVtmC9rs?t=13264) 讲者跳过部分单元格，只展示转换（transform）环节的增量单元格：PDF 用 AI_PARSE_DOCUMENT 解析，输出可按自选建模方式拆到不同表。
- [3:41:17](https://youtu.be/SEtvVtmC9rs?t=13277) 画面：每种模态经一个 SQL 函数变成结构化、可审计的行，文件无需移动；每个 AI 表记录 AI_MODEL 和 AI_AT 以支持 lineage。
- [3:41:28](https://youtu.be/SEtvVtmC9rs?t=13288) AI_PARSE_DOCUMENT 本身足够提取洞察，非结构化数据可仅靠一个 SQL 函数变成结构化数据集。
- [3:41:52](https://youtu.be/SEtvVtmC9rs?t=13312) 画面模态映射表：PDFs → AI_PARSE_DOCUMENT (LAYOUT) → AI_CLASSIFY → AI_EXTRACT → DOC_INSIGHTS；Shelf images → AI_COMPLETE vision + JSON schema → SHELF_AUDIT；CCTV video → AI_COMPLETE gemini-3.7-flash (video) → CCTV_INSIGHTS；Spanish call → AI_TRANSCRIBE → AI_TRANSLATE → AI_REDACT → AI_SENTIMENT / AI_CLASSIFY / AI_FILTER → AI_COMPLETE → CALL_TRANSCRIPTS（受限）→ CALL_INSIGHTS；Reviews → AI_TRANSLATE · AI_SENTIMENT · AI_CLASSIFY · AI_FILTER → REVIEWS_ENRICHED；IoT JSON → FLATTEN / path notation（无需 AI）→ COLD_CHAIN_DAILY。
- [3:41:59](https://youtu.be/SEtvVtmC9rs?t=13319) 图像与 CCTV 视频用 AI_COMPLETE，音频通话用 AI_TRANSCRIBE，还可做情感分析，产物分别存入独立表。

![Step 2 | Transform Content into Auditable AI Insights](images/Day2-流水稿/f949.jpg)

画面 [3:37:09](https://youtu.be/SEtvVtmC9rs?t=13029)：Step 2 | Transform Content into Auditable AI Insights

### 转换结果与分析查询

- [3:42:26](https://youtu.be/SEtvVtmC9rs?t=13346) 画面：执行 AI_EXTRACT 从合同 PDF（contract_alpine_dairy.pdf）提取 DOC_TYPE、SUPPLIER_NAME、SLA_HOURS 等合同条款。
- [3:42:32](https://youtu.be/SEtvVtmC9rs?t=13352) 画面：用 PIL/matplotlib 对比 Store 104 与 Store 101（健康对照）的 dairy 货架图像，Store 104 显示 'OUT OF ORDER Cooler repair pending'。
- [3:42:41](https://youtu.be/SEtvVtmC9rs?t=13361) 画面：SHELF_AUDIT 查询结果，Store 104 严重程度 CRITICAL，空置率 75.0%，填充面数 8/32，存在 'OUT OF ORDER Cooler repair' 标识。
- [3:42:47](https://youtu.be/SEtvVtmC9rs?t=13367) 画面：CALL_TRANSCRIPTS 将西班牙语通话转录为英语并脱敏 PII（如 [NAME]、[PHONE]）；CALL_INSIGHTS 提取情感、问题类别、食品安全标记。
- [3:42:53](https://youtu.be/SEtvVtmC9rs?t=13373) 画面：REVIEWS_ENRICHED 表展示多语言客户评论（en、es、fr），含英文翻译、情感和食品安全标记，按 IS_FOOD_SAFETY DESC 排序。
- [3:43:09](https://youtu.be/SEtvVtmC9rs?t=13389) 转换完成后在其上运行自定义查询做分析，然后进入 Enable AI Consumption 环节：结构化数据走语义视图（对应 Cortex Analyst），非结构化走 Cortex Search。
- [3:43:12](https://youtu.be/SEtvVtmC9rs?t=13392) 画面：COLD_CHAIN_DAILY 的 IoT 根因分析，Store 104 温度自 2026-11-21 起异常（如 10.2°C），其他门店保持约 4.2°C，确认冷链故障。

### 语义视图与 Cortex Search

- [3:43:18](https://youtu.be/SEtvVtmC9rs?t=13398) 画面：结构化 → 语义视图 STORE_OPS_SV，含 14 个指标、同义词（OSA、shrink、OTD、warm deliveries）和 AI_SQL_GENERATION 规则，回答 what happened；非结构化 → Cortex Search STORE_OPS_SEARCH 对 28 条证据项做混合检索，可按 STORE_ID 和 SOURCE_TYPE 过滤，回答 why。
- [3:43:40](https://youtu.be/SEtvVtmC9rs?t=13420) 演示在 Agent Studio 中点击 Analyst 查看语义视图，提供三种浏览方式；Diagram 视图展示逻辑表如何由一到多张物理表派生。
- [3:43:49](https://youtu.be/SEtvVtmC9rs?t=13429) 画面：STORE_OPS_SV 含 4 个逻辑表、0 个变量；SQL 生成规则规定日期在 2026 年、Thanksgiving 周为 2026-11-22 至 11-28、基线为前 4 周、单店与全网络对比、Store 104 是 Riverside、金额保留 2 位小数。
- [3:44:10](https://youtu.be/SEtvVtmC9rs?t=13450) 演示 STORE_OPS_SV 的 Visual 视图：可添加任意多个逻辑表，并包含大量关键指标，agent 会隐式地与这些指标交互并给出答案。
- [3:44:40](https://youtu.be/SEtvVtmC9rs?t=13480) 画面：STORE_OPS_SV 中 SPOILAGE_COST = SUM(store_days.spolage_amt)（同义词 shrink、waste、write-offs、spoilage），TOTAL_UNITS_SOLD = SUM(store_days.units_sold_qty)（同义词 units、volume）；Derived Metrics、Level of Detail Fields、Verified queries 均为 0。
- [3:44:41](https://youtu.be/SEtvVtmC9rs?t=13481) 结构化数据由 Cortex Analyst 覆盖后，非结构化数据同样需要启用 Cortex Search 服务，覆盖 28 条证据项（文档文本、视觉与视频发现、脱敏通话与评论），可按 STORE_ID 和 SOURCE_TYPE 过滤，回答 why。

### Agent 配置与演示

- [3:45:08](https://youtu.be/SEtvVtmC9rs?t=13508) 画面：STORE_OPS_AGENT（FreshMart Store Ops Copilot）以 orchestration auto 运行，配 3 个工具：StoreOpsAnalyst、StoreOpsSearch、EstimateLostSales（安全的 SQL UDF）；可通过 Snowflake Intelligence、Agents REST API 或 SNOWFLAKE.CORTEX.DATA_AGENT_RUN 调用。
- [3:45:08](https://youtu.be/SEtvVtmC9rs?t=13508) 演示提问 "What happened at store 104 last week? Use every data source you have."，约需 1-2 分钟；agent 以字面量参数逐店调用 ESTIMATE_LOST_SALES UDF（如 104 Riverside、101 Downtown、108 Lakeview、112 Desert Ridge、117 Harbor Point，DAIRY，2026-11-22 至 11-28）。
- [3:45:17](https://youtu.be/SEtvVtmC9rs?t=13517) 进入 Agent Studio，Agents 列表中可见 FreshMart Store Ops Copilot（STORE_OPS_AGENT），2 小时前由 ACCOUNTADMIN 更新，Source 为 Local，未添加到 CoWork。
- [3:45:28](https://youtu.be/SEtvVtmC9rs?t=13528) 画面：STORE_OPS_AGENT 概览显示 Agent readiness 57%（4 of 7 步骤完成），提示创建第一个 eval set 以定义预期行为。
- [3:45:32](https://youtu.be/SEtvVtmC9rs?t=13532) 演示进入该 agent 的 Configuration → Tools，查看所有已配置的工具，并讲解 agent 如何查询。
- [3:45:40](https://youtu.be/SEtvVtmC9rs?t=13540) 画面：Tools 区域可添加工具：Web search（需管理员启用）、Analytical search（对搜索索引做深入分析，AI Functions 有额外费用）、Code Execution 等。
- [3:45:48](https://youtu.be/SEtvVtmC9rs?t=13548) 结构化数据通过 Cortex Analyst / Semantic View 查询，非结构化数据通过 Cortex Search 查询；EstimateLostSales 是自定义工具，可创建很多自定义工具。
- [3:46:03](https://youtu.be/SEtvVtmC9rs?t=13563) 通过 Snowflake CoWork 激活 agent，演示中提问的就是这个 agent。
- [3:46:08](https://youtu.be/SEtvVtmC9rs?t=13568) 画面：agent 对 store 104 冷链故障的回答给出修复与再培训建议，并主动提出设置每周一早间全店报告，还展示后续追问示例（如 PRODUCE/BAKERY/FROZEN 是否也受影响）。
- [3:46:19](https://youtu.be/SEtvVtmC9rs?t=13579) 画面：agent 可通过 Snowflake Intelligence、Agents REST API 或 SNOWFLAKE.CORTEX.DATA_AGENT_RUN 访问；agent 用字面量参数逐店调用 ESTIMATE_LOST_SALES（如 104 Riverside、101 Downtown、108 Lakeview、112 Desert Ridge、117 Harbor Point）。

![The Answer: Evidence-Backed and Actionable](images/Day2-流水稿/f958.jpg)

画面 [3:38:44](https://youtu.be/SEtvVtmC9rs?t=13124)：The Answer: Evidence-Backed and Actionable

### 通过 data share 共享产品

- [3:46:18](https://youtu.be/SEtvVtmC9rs?t=13578) 激活后工作尚未完成，还需通过 data share 打包 agent 及其依赖对象共享给下游。
- [3:46:39](https://youtu.be/SEtvVtmC9rs?t=13599) share 是账户级对象，其中包含 Cortex Agent、Cortex Search 以及 Semantic View、Table 等所有依赖对象。
- [3:46:57](https://youtu.be/SEtvVtmC9rs?t=13617) 画面：SHOW GRANTS TO SHARE FRESHMART_STORE_OPS_DP 返回 13 行，权限包括 USAGE、REFERENCES、SELECT，对象类型含 DATABASE、FUNCTION、SCHEMA、SEMANTIC_VIEW、TABLE。
- [3:47:05](https://youtu.be/SEtvVtmC9rs?t=13625) 画面：整个 AI-ready 产品以 live、zero-copy 方式共享：agent、semantic view、search service、UDF 和 6 张 curated 表；刻意排除原始音频、未脱敏转写、stage 和原始表，PII 不离开提供方。
- [3:47:05](https://youtu.be/SEtvVtmC9rs?t=13625) 添加消费者可用 ALTER SHARE FRESHMART_STORE_OPS_DP ADD ACCOUNTS = &lt;org.account>，或发布 internal Marketplace listing。
- [3:47:15](https://youtu.be/SEtvVtmC9rs?t=13635) 至此 agentic data product 的创建与共享流程讲解完毕。
- [3:47:30](https://youtu.be/SEtvVtmC9rs?t=13650) share 的消费方式有五种：direct share、internal marketplace、private listing、public marketplace 和 reader account，端到端 data share 同样如此。
- [3:47:45](https://youtu.be/SEtvVtmC9rs?t=13665) 总结：data product 不只是一个数据集，它结合了受治理的事实、解读后的内容、业务语义、搜索上下文、agent 动作与安全共享。
- [3:47:54](https://youtu.be/SEtvVtmC9rs?t=13674) 画面：流程回顾为五步——ONBOARD、UNDERSTAND、CONTEXTUALIZE、ACT、SHARE。
- [3:48:15](https://youtu.be/SEtvVtmC9rs?t=13695) 回顾近 30 分钟内容：如何接入数据集、理解数据集、用 AI 能力做上下文化、并基于理解做出知情决策和行动，最后是安全共享。

![WHAT DOES IT TAKE TO BUILD & SHARE?](images/Day2-流水稿/f888.jpg)

画面 [3:22:20](https://youtu.be/SEtvVtmC9rs?t=12140)：WHAT DOES IT TAKE TO BUILD & SHARE?

### 问答：token 监控、格式与 Ontology

- [3:50:06](https://youtu.be/SEtvVtmC9rs?t=13806) 观众提问：搭建这类方案会消耗大量 AI token，是否有办法监控 token 消耗？结果是否是确定性的？
- [3:50:24](https://youtu.be/SEtvVtmC9rs?t=13824) Somen 开始回答：平台提供 AI 能力，并且允许用户按需挑选使用（pick and choose）。
- [3:50:45](https://youtu.be/SEtvVtmC9rs?t=13845) Somen 回答 token 监控问题：平台提供有弹性的 metadata 对象，可持续治理和查看每次使用 AI 能力时的 token 消耗。
- [3:51:11](https://youtu.be/SEtvVtmC9rs?t=13871) 平台上的 AI 能力（如 AI SQL function）是分开计量的，不会把三四种能力的消耗混在一起。
- [3:51:26](https://youtu.be/SEtvVtmC9rs?t=13886) Cortex Analyst、Cortex Search、AI SQL function 各自提供分离的分析和 token 消耗统计。
- [3:52:10](https://youtu.be/SEtvVtmC9rs?t=13930) 平台可查看日志，了解消耗了多少 credits、warehouse credits 和 token，还可设置消费上限，避免超出固定预算。
- [3:53:12](https://youtu.be/SEtvVtmC9rs?t=13992) Somen 回答：支持多种格式，MP4 是其中之一，WAV 是第二种，均可无缝摄取到 Snowflake 的 internal stage 或 external stage。
- [3:53:33](https://youtu.be/SEtvVtmC9rs?t=14013) 摄取后可用 AI SQL function 直接运行分析，整个流程也可以被编排（orchestrate），在他自己的测试中都运行正常。
- [3:53:51](https://youtu.be/SEtvVtmC9rs?t=14031) Snowflake 官方文档中有 AI multimodal 能力的说明，可搜索 Cortex AI function multimodal 查到完整模型列表、支持的文件格式等信息。
- [3:54:22](https://youtu.be/SEtvVtmC9rs?t=14062) 文档还标注各模型的 context window（对应 token 数），不同模型的 context window 不同。
- [3:55:07](https://youtu.be/SEtvVtmC9rs?t=14107) 将视频分析结果与结构化数据（如演唱会入场人数）结合，可在 Snowflake 上构建分析型 dashboard。
- [3:55:38](https://youtu.be/SEtvVtmC9rs?t=14138) Somen 回答：Business Ontology 非常新，仍是 private preview（PR）功能，最近才发布，可与 Cortex Sense、Semantic View 结合看待。
- [3:56:05](https://youtu.be/SEtvVtmC9rs?t=14165) Business Ontology 的价值在于治理：不同角色（persona）问同一个问题，现在可能得到不同答案，缺乏治理层和审批。
- [3:56:20](https://youtu.be/SEtvVtmC9rs?t=14180) Horizon 相关能力即将推出，data steward 可对特定业务含义进行审批。
- [3:56:35](https://youtu.be/SEtvVtmC9rs?t=14195) 审批后，无论提问者来自 sales、finance 还是 ops，同一问题只会得到一个答案；但目前该能力仍处于 private preview。
- [3:56:51](https://youtu.be/SEtvVtmC9rs?t=14211) Somen 补充分享：Business Ontology 自几周前发布以来非常受欢迎，今天早上刚刚进入 public preview。
- [3:57:06](https://youtu.be/SEtvVtmC9rs?t=14226) Public preview 正在各区域逐步推出，APAC 区域预计 1 月份可在 Snowflake 环境中使用 Business Ontology。
- [3:57:21](https://youtu.be/SEtvVtmC9rs?t=14241) Business Ontology 定义业务术语表（glossary）以及实体间关系，这对跨域（cross domain）分析非常重要。
- [3:57:36](https://youtu.be/SEtvVtmC9rs?t=14256) Semantic view 提供如何计算指标的指引，通常绑定在单一领域内。
- [3:57:52](https://youtu.be/SEtvVtmC9rs?t=14272) Business Ontology 提供关系，Semantic view 提供如何从各领域获取答案；两者之外的内容由 Cortex Sense 处理。
- [3:58:07](https://youtu.be/SEtvVtmC9rs?t=14287) Cortex Sense 类似一种隐式 ontology，基于日志和使用模式自动构建。


## 11. Horizon Catalog 与 Apache Iceberg：开放数据与统一治理

### 概要

Somen 议题收尾后，主持人 Louis 引出下一场：由 Andrew 的高级分析工程师、Snowflake Data Superhero Krishna 讲解如何借助 Horizon Catalog 与 Apache Iceberg，在保持数据跨存储与引擎开放的同时不让治理分散。

### 为什么谈 Catalog：你的数据才是 alpha

- [3:58:22](https://youtu.be/SEtvVtmC9rs?t=14302) Somen 补充：非结构化数据可用，是因为可以从中提取信息转为更结构化的形式再加以使用。
- [3:58:37](https://youtu.be/SEtvVtmC9rs?t=14317) 关于用 Business Ontology 构建关系的依据，Somen 表示有多种方法和技术，目标是获得最准确的答案，尤其是在调用 AI agent 时。
- [3:59:17](https://youtu.be/SEtvVtmC9rs?t=14357) 引出下一议题：跨存储与引擎保持数据开放，同时不让治理分散（governance scattering）。
- [4:01:08](https://youtu.be/SEtvVtmC9rs?t=14468) 为什么谈 catalog？前沿模型已成标配，任何团队用 API key 和信用卡即可获得相同推理能力，不构成竞争优势。
- [4:01:09](https://youtu.be/SEtvVtmC9rs?t=14469) 画面观点：前沿模型包括 Claude、GPT、Gemini、Llama、Mistral，模型权重可互换；商品化模型 + 通用上下文 = 商品化输出，你的数据和上下文才是 alpha，Catalog 是可用性、上下文、治理和成本的交汇点。
- [4:01:53](https://youtu.be/SEtvVtmC9rs?t=14513) 通用模型加上随意拼凑的通用上下文，只会得到商品化的输出，无法构成竞争优势。
- [4:02:04](https://youtu.be/SEtvVtmC9rs?t=14524) 讲 catalog 的意义在于如何构建竞争优势（alpha）。

![Your Data, Your Rules: Horizon Brings Iceberg to Any Storage](images/Day2-流水稿/f1098.jpg)

画面 [4:00:46](https://youtu.be/SEtvVtmC9rs?t=14446)：Your Data, Your Rules: Horizon Brings Iceberg to Any Storage

![Why Are We Talking About Catalogs?](images/Day2-流水稿/f1102.jpg)

画面 [4:01:09](https://youtu.be/SEtvVtmC9rs?t=14469)：Why Are We Talking About Catalogs?

### AI-ready 平台四大能力与用例设定

- [4:02:15](https://youtu.be/SEtvVtmC9rs?t=14535) 本次用例展示如何将 Horizon Catalog 与非超大规模厂商（hyperscaler）的对象存储集成，特别是 Cloudflare R2。
- [4:02:46](https://youtu.be/SEtvVtmC9rs?t=14566) 该功能大约一个月前 GA，讲者一直在关注 R2，对此非常兴奋。
- [4:03:03](https://youtu.be/SEtvVtmC9rs?t=14583) 是 catalog 把数据（无论在哪）汇聚起来并使其可用，添加上下文、语义、含义和元数据，并进行访问控制与成本管理的治理。
- [4:03:33](https://youtu.be/SEtvVtmC9rs?t=14613) 画面展示 AI-ready 平台的四大相互依赖的能力（包裹在 Trust 之下）：Data、Context、Cost Management、Governance，讲者逐一展开。
- [4:03:50](https://youtu.be/SEtvVtmC9rs?t=14630) Data 层指数据分布在多个区域和源系统中，需要让其在任意位置都可达。
- [4:03:59](https://youtu.be/SEtvVtmC9rs?t=14639) 在数据之上要添加含义、语义与可信元数据（Context），并且随 agent 使用规模可扩展。
- [4:04:16](https://youtu.be/SEtvVtmC9rs?t=14656) Cost Management 包括为工作负载选对算力、选择合适的模型，甚至优化存储与出网（egress）费用。
- [4:04:35](https://youtu.be/SEtvVtmC9rs?t=14675) 纵向维度强调访问控制与审计至关重要。
- [4:04:45](https://youtu.be/SEtvVtmC9rs?t=14685) 本次用例聚焦三点：数据随处可用、以 Row Access Policies 和 Dynamic Masking 实现治理与访问控制、存储与出网成本管理（R2 在此登场）。
- [4:05:18](https://youtu.be/SEtvVtmC9rs?t=14718) 用例设定：一家在美国、欧洲、澳大利亚设有业务单元的跨国组织，需满足数据主权（数据留在各自地理区域）和运营独立（如 COVID 和伊朗战争造成的供应链中断），同时仍需要一个组织级的 AI 分析统一治理视图。

![What You Need for an AI-Ready Platform](images/Day2-流水稿/f1104.jpg)

画面 [4:03:33](https://youtu.be/SEtvVtmC9rs?t=14613)：What You Need for an AI-Ready Platform

![One Multinational Organization.](images/Day2-流水稿/f1109.jpg)

画面 [4:05:19](https://youtu.be/SEtvVtmC9rs?t=14719)：One Multinational Organization. Autonomous Regional Business Units.

### 传统做法 vs Horizon + R2 新架构

- [4:06:31](https://youtu.be/SEtvVtmC9rs?t=14791) 传统做法是在各区域分别部署 Snowflake（美国、欧洲、澳大利亚各一套账号）。
- [4:06:31](https://youtu.be/SEtvVtmC9rs?t=14791) 画面说明现状：没有 S3-compatible 集成、R2 和 Horizon IRC 时，跨区域共享只能靠带 Auto-Fulfillment 的 Snowflake Listings 或 Replication Groups，物理复制数据到各目标区域，成本（复制算力、跨云传输、重复存储）与同步延迟不断累积；外部 Spark、DuckDB 和远程 GPU 引擎无法以统一治理查询非超大规模云厂商存储。
- [4:07:09](https://youtu.be/SEtvVtmC9rs?t=14829) 传统跨区域共享做法：Snowflake Listings with Auto-Fulfillment 或手动 Replication Groups 复制数据，敏感数据靠聚合等方式隐藏。
- [4:07:25](https://youtu.be/SEtvVtmC9rs?t=14845) 但这需要物理拷贝数据，带来成本和延迟；小数据集跨云传输费用不高，但到 GB、TB 级别费用会显著累积。
- [4:07:49](https://youtu.be/SEtvVtmC9rs?t=14869) 画面展示新架构：美国、欧洲、澳大利亚各自独立写入本地 R2 bucket 与本地 R2 Data Catalog，由 Snowflake Horizon 提供统一的全球治理层；Snowflake 通过 S3COMPAT 和 ICEBERG_REST 连接各区域 R2 catalog，集中执行 Row Access Policies 和 PII Masking；无需 Replication Groups 或 Auto-Fulfillment 副本，所有引擎（Snowflake & Cortex AI、Spark、DuckDB、远程 GPU）通过单一 Horizon IRC endpoint 读写，实现 Zero Copy、零 egress 成本。
- [4:08:11](https://youtu.be/SEtvVtmC9rs?t=14891) R2 是 Cloudflare 提供的对象存储，亮点是不收取 egress 费用，无论从哪里访问数据。
- [4:08:38](https://youtu.be/SEtvVtmC9rs?t=14918) Horizon Catalog 可以连接到 R2，意味着 Snowflake 能直接使用 R2 上的数据。
- [4:08:50](https://youtu.be/SEtvVtmC9rs?t=14930) R2 自带一个 Iceberg REST catalog（IRC catalog），Horizon 可以直接与其对话。
- [4:09:12](https://youtu.be/SEtvVtmC9rs?t=14952) 新架构下各区域（美国、欧洲、澳大利亚）使用各自的 R2 bucket，本地源系统直接写入本地 bucket，实现本地写入（local writes）。
- [4:09:21](https://youtu.be/SEtvVtmC9rs?t=14961) 由一个全局的 Snowflake Horizon Catalog 对接所有本地区域 catalog，全局治理（Row Access Policies、Masking）集中放在 Horizon Catalog 中执行。
- [4:09:52](https://youtu.be/SEtvVtmC9rs?t=14992) 因为构建在 R2 之上，整个方案受益于 zero copy、zero egress，是两家公司不同能力组合出的独特组合。

![The Standard Snowflake Architecture: Cross-Cloud Replication, Not Zero Copy](images/Day2-流水稿/f1112.jpg)

画面 [4:06:31](https://youtu.be/SEtvVtmC9rs?t=14791)：The Standard Snowflake Architecture: Cross-Cloud Replication, Not Zero Copy

![Local Writes on R2.](images/Day2-流水稿/f1113.jpg)

画面 [4:07:49](https://youtu.be/SEtvVtmC9rs?t=14869)：Local Writes on R2. Global Governance via Horizon Catalog.

### 演示一：用 DuckDB 向三区域 R2 写数据

- [4:10:09](https://youtu.be/SEtvVtmC9rs?t=15009) 画面展示实现方案：三个区域的 DuckDB Writer，各自直接对本地 R2 Data Catalog 提交 Apache Iceberg v2 表，无需中心化 ingest 集群；AU（au-demo，4 订单/200 事件）、US（us-demo，3 订单/200 事件）、EU（eu-demo，3 订单/200 事件）。
- [4:10:16](https://youtu.be/SEtvVtmC9rs?t=15016) 进入演示环节，重申背景是三个不同地区的业务单元，切换到 demo 屏幕展示 R2。
- [4:10:38](https://youtu.be/SEtvVtmC9rs?t=15038) R2 控制台画面：au-demo 34 个对象 69.9 kB，eu-demo 30 个对象 55.05 kB，us-demo 30 个对象 54.34 kB；总存储 179.3 kB，账单为 $0.00。
- [4:11:00](https://youtu.be/SEtvVtmC9rs?t=15060) 为了证明数据真实分布，展示 au-demo bucket 位于 Oceania，eu-demo 在 Western Europe，us-demo 在 North America，即不同区域各有独立 bucket。
- [4:11:17](https://youtu.be/SEtvVtmC9rs?t=15077) au-demo bucket 内含 _r2_data_catalog/ 和 global_iceberg/ 两个目录。
- [4:11:29](https://youtu.be/SEtvVtmC9rs?t=15089) us-demo 设置页：Location 为 Western North America (WNAM)，并展示 S3 API URL 和 Catalog URL。
- [4:11:32](https://youtu.be/SEtvVtmC9rs?t=15092) 接下来将在这些不同 bucket 中模拟多个 writer 写入，AU 的 SQL 脚本使用 DuckDB 写入 R2。
- [4:11:44](https://youtu.be/SEtvVtmC9rs?t=15104) 展示 01_seed_au.sql 脚本：DuckDB 安装并加载 iceberg 与 httpfs 扩展，创建 r2_catalog_secret（token 来自 R2_API_TOKEN），通过 attach 将 R2 warehouse 以 r2_cat 名称挂载为 Iceberg catalog。
- [4:11:53](https://youtu.be/SEtvVtmC9rs?t=15113) DuckDB 在写入 R2 前先 attach 到 catalog，相关参数均以本地环境变量配置。
- [4:12:05](https://youtu.be/SEtvVtmC9rs?t=15125) 脚本先创建 orders 表并插入种子数据，再创建 edge_events 表（含 event_id、region、device_id、event_type、latency_ms、payload、recorded_at），用 select 和 case (i % 4) 生成模拟事件数据。
- [4:12:25](https://youtu.be/SEtvVtmC9rs?t=15145) 该脚本针对 AU、EU、US 各有一份（01_seed_au.sql、01_seed_eu.sql 等），仓库目录为 krishbox/ollo 的 snowflake/storage/sql。
- [4:12:42](https://youtu.be/SEtvVtmC9rs?t=15162) 在终端执行 ./seed_r2_with_duckdb.sh seed all，一次性为三个地区写入数据。
- [4:13:05](https://youtu.be/SEtvVtmC9rs?t=15185) 输出显示：AU 写入成功，order_count 4，total_aud 606.45，event_count 200，avg_latency_ms 34.0，随后继续写入 US。
- [4:13:24](https://youtu.be/SEtvVtmC9rs?t=15204) 说明之前 R2 控制台里看到的对象是此前一次运行的结果，因此 bucket 中已有少量数据。
- [4:13:32](https://youtu.be/SEtvVtmC9rs?t=15212) 种子脚本继续执行，US 写入成功：order_count 3，total_aud 854.15，event_count 200，avg_latency_ms 31.5。
- [4:13:34](https://youtu.be/SEtvVtmC9rs?t=15214) 说明这一步只是为之前看到的三地区 bucket 写入各业务单元的初始数据。
- [4:14:09](https://youtu.be/SEtvVtmC9rs?t=15249) EU 也写入成功：order_count 3，total_aud 874.7，event_count 200，avg_latency_ms 29.5，脚本显示 Done!

![Three Regional DuckDB Writers.](images/Day2-流水稿/f1116.jpg)

画面 [4:10:09](https://youtu.be/SEtvVtmC9rs?t=15009)：Three Regional DuckDB Writers. Zero Central Bottleneck.

![Settings](images/Day2-流水稿/f1125.jpg)

画面 [4:11:29](https://youtu.be/SEtvVtmC9rs?t=15089)：Settings

![01_seed_au.sql](images/Day2-流水稿/f1129.jpg)

画面 [4:11:48](https://youtu.be/SEtvVtmC9rs?t=15108)：01_seed_au.sql

![/seed_r2_with_duckdb.sh seed all](images/Day2-流水稿/f1138.jpg)

画面 [4:13:05](https://youtu.be/SEtvVtmC9rs?t=15185)：/seed_r2_with_duckdb.sh seed all

### 演示二：Horizon 设置与集中治理

- [4:13:51](https://youtu.be/SEtvVtmC9rs?t=15231) 第二步是 Unification（统一），需要先在 Snowflake 中创建 volumes、Catalog Integrations 和 databases，以便与各地区业务单元对话。
- [4:14:12](https://youtu.be/SEtvVtmC9rs?t=15252) 幻灯片 07：三个 R2 Data Catalog 对应三个 Catalog-Linked Databases，策略直接挂到 Iceberg base tables 上，再通过 Secure View 统一；架构三部分：Regional Catalogs（3x R2 IRC，存储卷 r2_au_vol、r2_us_vol、r2_eu_vol 经 S3COMPAT，$0 egress）、Base-Table Policies、Global Consumption（Unified View、Snowflake SQL & AI、本地 DuckDB via Arrow）。
- [4:14:46](https://youtu.be/SEtvVtmC9rs?t=15286) 随后创建 Row Access Policy 和 Dynamic Masking，证明治理层是在 Horizon Catalog 中完成的。
- [4:14:59](https://youtu.be/SEtvVtmC9rs?t=15299) 为便于使用，最后创建一个 secure view 统一三地区数据。
- [4:15:05](https://youtu.be/SEtvVtmC9rs?t=15305) 统一视图按访问权限返回数据：可能只看到澳大利亚数据，邮箱字段按权限决定是否被掩码。
- [4:15:31](https://youtu.be/SEtvVtmC9rs?t=15331) 讲解进入 Horizon setup 阶段，即创建 volumes、catalog integrations 和 databases 三部分。
- [4:15:48](https://youtu.be/SEtvVtmC9rs?t=15348) 解释 External Volume 概念：它让 Snowflake 能访问对象存储，本例不是 S3 而是Cloudflare R2，端点从 R2 控制面板复制而来。
- [4:15:52](https://youtu.be/SEtvVtmC9rs?t=15352) 演示 GitHub 仓库 krishbox/ollo 的 snowflake/storage/sql 目录，打开 03_snowflake_horizon_setup.sql；脚本先 drop 三个 catalog-linked databases（au/us/eu_edge_lakehouse），保证重跑时 volumes 和 catalog integrations 可干净替换。
- [4:15:57](https://youtu.be/SEtvVtmC9rs?t=15357) 脚本用 create or replace external volume r2_au_vol，存储 provider 为 S3COMPAT，并设置 allow_writes = false。
- [4:16:16](https://youtu.be/SEtvVtmC9rs?t=15376) 需要为 AU、US、EU 各创建一个 external volume。
- [4:16:29](https://youtu.be/SEtvVtmC9rs?t=15389) 之后创建 Catalog Integration，因为 Iceberg 除存文件的对象存储外还有独立的元数据层。
- [4:16:54](https://youtu.be/SEtvVtmC9rs?t=15414) Iceberg 除对象存储外还有独立的元数据层，这里连接的是 Cloudflare R2 自带的目录（R2 Data Catalog），它与 Snowflake Horizon 兼容。
- [4:17:06](https://youtu.be/SEtvVtmC9rs?t=15426) 需为 AU、US、EU 各创建一个 catalog integration，如 r2_au_catalog_int：catalog_source = iceberg_rest，catalog_namespace = 'sales'，rest_config 指定 catalog_url 和 warehouse，认证用 bearer_token。
- [4:17:14](https://youtu.be/SEtvVtmC9rs?t=15434) 第三步创建 catalog-linked databases（au/us/eu_edge_lakehouse），作为各业务单元 Iceberg 表在 Snowflake 中的'家'，它们引用前面创建的 external volume 和 catalog integration，并设置 catalog_case_sensitivity = case_insensitive。
- [4:17:53](https://youtu.be/SEtvVtmC9rs?t=15473) 最后创建 global_edge_lakehouse 数据库和 sales schema，为 AI agent 提供全局视图，这是整个演练的目的。
- [4:18:08](https://youtu.be/SEtvVtmC9rs?t=15488) 在全局数据库中创建行访问策略 regional_isolation_policy：ACCOUNTADMIN、GLOBAL_EXEC、PII_ADMIN 可看全部，AU_ANALYST、US_ANALYST 等只能看本区域行。
- [4:18:14](https://youtu.be/SEtvVtmC9rs?t=15494) 还创建掩码策略 email_pii_mask，并把行访问与掩码策略附加到各国的 Iceberg 表（如 au_edge_lakehouse.sales.orders、us_edge_lakehouse.sales.orders）上。
- [4:18:26](https://youtu.be/SEtvVtmC9rs?t=15506) 脚本最后为 orders 和 edge events 各创建一个全局视图，即三个区域表的 UNION ALL，创建为 global_edge_lakehouse 下的 secure view。
- [4:18:48](https://youtu.be/SEtvVtmC9rs?t=15528) 用一个 shell 脚本（setup_snowflake_horizon.sh）依次执行这些 SQL，跑在包含全部三个区域的账号上。
- [4:19:15](https://youtu.be/SEtvVtmC9rs?t=15555) 通过浏览器登录 Snowflake（账号 ODB75844），身份确认后传播给 SNOWCLISQL。
- [4:19:22](https://youtu.be/SEtvVtmC9rs?t=15562) 脚本正在创建 external volume、catalog integration 等，输出显示 R2_EU_CATALOG_INT、AU/US_EDGE_LAKEHOUSE 等创建成功。
- [4:19:40](https://youtu.be/SEtvVtmC9rs?t=15580) 脚本末尾跑验证查询确认数据齐全：US order_count 3、total_aud 854.15、event_count 200、avg_latency_ms 31.5；EU order_count 3、total_aud 874.7、event_count 200、avg_latency_ms 29.5。

![github.com/krishbox/ollo/blob/main/snowflake/storage/sql/01_seed_au.sql](images/Day2-流水稿/f1132.jpg)

画面 [4:12:15](https://youtu.be/SEtvVtmC9rs?t=15135)：github.com/krishbox/ollo/blob/main/snowflake/storage/sql/01_seed_au.sql

![github.com/krishbox/ollo/tree/main/snowflake/storage/sql](images/Day2-流水稿/f1134.jpg)

画面 [4:12:27](https://youtu.be/SEtvVtmC9rs?t=15147)：github.com/krishbox/ollo/tree/main/snowflake/storage/sql

![ollo/snowflake/storage on main via v3.13.10](images/Day2-流水稿/f1135.jpg)

画面 [4:12:41](https://youtu.be/SEtvVtmC9rs?t=15161)：ollo/snowflake/storage on main via v3.13.10

### 演示三：角色访问治理效果与现场排错

- [4:19:50](https://youtu.be/SEtvVtmC9rs?t=15590) 验证通过后，将模拟以不同角色连接来演示行访问与掩码策略的效果。
- [4:20:04](https://youtu.be/SEtvVtmC9rs?t=15604) Krishna 说明演示脚本全部在其 GitHub 上可获取，链接稍后会再次分享。
- [4:20:30](https://youtu.be/SEtvVtmC9rs?t=15630) 用 DuckDB 通过脚本 query_horizon_arrow_duckdb.py 以 PII_ADMIN 角色连接 Snowflake 访问数据。
- [4:20:38](https://youtu.be/SEtvVtmC9rs?t=15638) 现场演示出错：报错 002003，PII_ADMIN 对 GLOBAL_EDGE_LAKEHOUSE.SALES_ORDERS 无权限。
- [4:21:05](https://youtu.be/SEtvVtmC9rs?t=15665) 换用 GLOBAL_EXEC 角色重试仍报同类权限错误，Krishna 自嘲'现场演示别轻易做'。
- [4:21:21](https://youtu.be/SEtvVtmC9rs?t=15681) 定位到问题：忘了创建角色授权（role grants），随后修复成功。
- [4:21:33](https://youtu.be/SEtvVtmC9rs?t=15693) 确认之前的报错原因是忘了创建和授予演示用的角色，跑 04_snowflake_roles_and_grants.sql 补齐后修复。
- [4:21:59](https://youtu.be/SEtvVtmC9rs?t=15719) 以 PII_ADMIN 角色通过 DuckDB 查询成功，可看到所有区域的完整客户邮箱，数据经 Arrow 流式传输到本地 DuckDB 后聚合。
- [4:22:18](https://youtu.be/SEtvVtmC9rs?t=15738) 强调这些数据实际来自不同区域的 R2 bucket，跨区域访问没有 egress 费用，规模化后差异会很明显。
- [4:22:50](https://youtu.be/SEtvVtmC9rs?t=15770) 以 GLOBAL_EXEC 角色查询 global 视图：所有行可见，但邮箱被 Dynamic Masking 掩码为 ***@***。
- [4:22:56](https://youtu.be/SEtvVtmC9rs?t=15776) 演示澳大利亚区域视图：Row Access Policy 生效，只返回 AU 区域的行，且邮箱同样被掩码。
- [4:23:15](https://youtu.be/SEtvVtmC9rs?t=15795) 回顾演示结果：本地 DuckDB 对经治理的 Arrow 表做聚合，AU 4 单 606.45 AUD、EU 3 单 874.7、US 3 单 854.15，命令为 ./query_horizon_arrow_duckdb.py au，约 2 秒完成。

### 总结与经验教训

- [4:23:19](https://youtu.be/SEtvVtmC9rs?t=15799) 总结实现路径：三个 R2 Data Catalog 创建三个 Catalog-Linked Database，把 Row Access Policy 和 PII Masking 策略直接附加到 Iceberg 基表上，再通过 Secure View 统一。
- [4:23:22](https://youtu.be/SEtvVtmC9rs?t=15802) 展示整体架构图：Regional Edge Writers（DuckDB，SYD/IAD/FRA）→ Cloudflare R2（Managed R2 Data Catalogs，IRC，$0 Read Egress）→ Snowflake Horizon Catalog 全局治理层，治理后的消费零数据拷贝。
- [4:23:58](https://youtu.be/SEtvVtmC9rs?t=15838) 治理策略和 Secure View 都定义在 Horizon Catalog 中，通过它对接三个 Iceberg REST 兼容的 Catalog。
- [4:24:08](https://youtu.be/SEtvVtmC9rs?t=15848) 数据保持本地留在各区域，写入方也在本地，并可自主控制要共享什么；业务单元与全局视图之间的摩擦由这套架构化解。
- [4:24:34](https://youtu.be/SEtvVtmC9rs?t=15874) 全局视图不一定包含所有行，如不希望全部暴露，可在本地视图中做更多聚合，各业务单元保留各自的本地 catalog。
- [4:24:58](https://youtu.be/SEtvVtmC9rs?t=15898) 不一定要用 Cloudflare R2，其他 S3 兼容对象存储也可以；选择 R2 只是因为其无 egress 费用。
- [4:25:25](https://youtu.be/SEtvVtmC9rs?t=15925) 提到 MinIO：可在自有硬件上运行私有对象存储，适合 on-prem 场景，可能是下次可以讲的内容。
- [4:25:43](https://youtu.be/SEtvVtmC9rs?t=15943) 经验教训二（画面）：DuckDB 通过 snowflake-connector-python 以流式 Apache Arrow batch 消费统一 Secure View，而不是直接连接 Horizon 的 Iceberg REST Catalog。
- [4:25:45](https://youtu.be/SEtvVtmC9rs?t=15945) 经验教训一：Location Hints 不等于 Jurisdictions——Location Hints（如 APAC、WNAM、WEUR）只是 best-effort 的延迟优化偏好，不构成合规保证；Jurisdictions（如 eu）则强制保证该法律区域内的物理存储和处理边界。
- [4:26:12](https://youtu.be/SEtvVtmC9rs?t=15972) 主权合规建议：数据驻留是监管要求时务必使用 Jurisdictions，Location Hints 只用于性能调优。

![Edge Producers → R2 Catalog → Unified Governance via Horizon](images/Day2-流水稿/f1212.jpg)

画面 [4:23:22](https://youtu.be/SEtvVtmC9rs?t=15802)：Edge Producers → R2 Catalog → Unified Governance via Horizon

![Two Practical Learnings Along the Way](images/Day2-流水稿/f1215.jpg)

画面 [4:25:43](https://youtu.be/SEtvVtmC9rs?t=15943)：Two Practical Learnings Along the Way

### 经验教训与演示结果

- [4:26:16](https://youtu.be/SEtvVtmC9rs?t=15976) 经验教训三：尝试将 DuckDB 直连 Horizon Catalog 未成功，讲者认为理论上可行，计划找 PM 跟进；若可行即可只用笔记本本地算力，无需 Snowflake Compute
- [4:26:44](https://youtu.be/SEtvVtmC9rs?t=16004) 演示中最终通过 Snowflake Connector 连接 Horizon 与 Snowflake 账户，仍获得 Secure View 及各表上 masking 的全部收益
- [4:27:16](https://youtu.be/SEtvVtmC9rs?t=16036) 主持人 Louis 指出演示中临时修复的问题源于 role-based access control 的角色定义与授权，说明 grants 非常重要

![Two Practical Learnings Along the Way](images/Day2-流水稿/f1215.jpg)

画面 [4:25:43](https://youtu.be/SEtvVtmC9rs?t=15943)：Two Practical Learnings Along the Way

### 总结：零拷贝与全局治理

- [4:27:07](https://youtu.be/SEtvVtmC9rs?t=16027) 结束页：本地写入 Cloudflare R2、通过 Snowflake Horizon Catalog 做全局治理、零数据拷贝、$0 R2 egress
- [4:27:07](https://youtu.be/SEtvVtmC9rs?t=16027) 代码与幻灯片在 GitHub：github.com/krishbox/ollo，路径 snowflake/storage/
- [4:31:26](https://youtu.be/SEtvVtmC9rs?t=16286) 讲者表示代码在个人 GitHub（github.com/krishbox/ollo），发现问题可以提 issue 甚至提 PR

![Local Writes on R2.](images/Day2-流水稿/f1113.jpg)

画面 [4:07:49](https://youtu.be/SEtvVtmC9rs?t=14869)：Local Writes on R2. Global Governance via Horizon Catalog.

![Edge Producers → R2 Catalog → Unified Governance via Horizon](images/Day2-流水稿/f1212.jpg)

画面 [4:23:22](https://youtu.be/SEtvVtmC9rs?t=15802)：Edge Producers → R2 Catalog → Unified Governance via Horizon

### 问答：元数据与策略同步

- [4:28:28](https://youtu.be/SEtvVtmC9rs?t=16108) 观众提问：跨区域 catalog 与本地存储统一查询时，如何同步元数据、语义定义和访问策略，同时避免跨区延迟和单点故障？
- [4:28:46](https://youtu.be/SEtvVtmC9rs?t=16126) 讲者回答：策略统一应用在中心的 Horizon Catalog 上，演示中用 DDL，生产上可用 Terraform 等工具推送变更保持同步，即「策略统一、数据隔离」

### 问答：延迟与数据可用性

- [4:29:18](https://youtu.be/SEtvVtmC9rs?t=16158) 延迟方面：Cloudflare 有边缘节点网络分发数据（讲者自称不是 Cloudflare 专家）[?]
- [4:29:53](https://youtu.be/SEtvVtmC9rs?t=16193) 本地写入且不拷贝数据，没有 ETL 拷贝延迟，也没有复制延迟；唯一无法避免的是跨地理访问（如在 US 访问 AU 数据）的网络延迟
- [4:30:16](https://youtu.be/SEtvVtmC9rs?t=16216) 数据写入本地 R2 后立即可被其他地区访问，无需等待批处理复制

![R2 Object Storage](images/Day2-流水稿/f1120.jpg)

画面 [4:10:38](https://youtu.be/SEtvVtmC9rs?t=15038)：R2 Object Storage


## 12. Snowflake 上的模型生命周期：Feature Store 与 Model Registry 实操

### 概要

当天最后一场 hands-on session，由高级解决方案工程师 Neel Sengupta 讲解 Snowflake 中的模型生命周期：用 Feature Store 创建特征、用 experiments 跟踪与比较模型、用 Model Registry 管理模型，展示从构建到生产的完整链路。

### 开场与 Lab 介绍

- [4:37:21](https://youtu.be/SEtvVtmC9rs?t=16641) 讲者 Neel Sengupta 是 Snowflake 高级解决方案工程师，工作领域在 AI、云和产品的交叉点。
- [4:37:21](https://youtu.be/SEtvVtmC9rs?t=16641) 本次内容涵盖 Snowflake 中的模型生命周期：用 Feature Store 创建特征、用 experiments 跟踪比较模型、用 Model Registry 管理模型。
- [4:39:13](https://youtu.be/SEtvVtmC9rs?t=16753) 讲者分享背景：转型产品和机器学习/AI 工具构建前有约 10 年数据科学家经验，本主题内容来自亲身实践中的痛点。
- [4:39:45](https://youtu.be/SEtvVtmC9rs?t=16785) 本场为 Level 200 hands-on lab，内容涵盖：用 Snowflake Feature Store 创建特征、用 Experiments 跟踪比较模型、用 Model Registry 管理模型、用 ML Observability 监控生产环境模型。
- [4:40:14](https://youtu.be/SEtvVtmC9rs?t=16814) 讲者计划稍后在其创建的代码仓库中补充 Q&A 问题的答案。
- [4:41:35](https://youtu.be/SEtvVtmC9rs?t=16895) 画面显示操作步骤：在 Snowsight 中打开 vhol-mlops-feature-store 工作区，打开 fraud_feature_store_ml.ipynb 笔记本，笔记本未连接计算环境需先完成步骤 2.2.1。
- [4:42:17](https://youtu.be/SEtvVtmC9rs?t=16937) 注册时输入个人或工作邮箱，随后会收到邮件并按流程创建密码。
- [4:42:47](https://youtu.be/SEtvVtmC9rs?t=16967) 注册邮件可能进入垃圾邮件文件夹，若收不到请检查 spam。
- [4:43:42](https://youtu.be/SEtvVtmC9rs?t=17022) 讲者给出约 5 分钟供大家完成注册登录流程，期间讲解 lab 背景。
- [4:44:15](https://youtu.be/SEtvVtmC9rs?t=17055) 讲者确认账户正在批量创建，预计留 5-10 分钟，随后讲 MLOps 概念和本节课要解决的问题。
- [4:44:37](https://youtu.be/SEtvVtmC9rs?t=17077) 画面显示 lab 页面标题为「LAB — FROM FEATURES TO A MONITORED MODEL」：从一个笔记本从头到尾操作，步骤编号与笔记本一一对应，需按顺序逐个运行 cell。
- [4:44:37](https://youtu.be/SEtvVtmC9rs?t=17077) 步骤 2.1 在 Snowsight 的 Projects > Workspaces 中打开指定笔记本；若工作空间未列出，需检查角色是否为 ACCOUNTADMIN。
- [4:53:42](https://youtu.be/SEtvVtmC9rs?t=17622) 该 lab 环境对观众开放三天，可随时自行完成；环境可复现，且有 reset 能力，跟不上可事后自己重做。
- [4:54:38](https://youtu.be/SEtvVtmC9rs?t=17678) 讲者建议想深入了解概念的观众回到 Lab 指南文档，其中有详细的文字说明和分步图表。

![VHOL: Online Feature Store](images/Day2-流水稿/f1243.jpg)

画面 [4:37:08](https://youtu.be/SEtvVtmC9rs?t=16628)：VHOL: Online Feature Store

![MLOPS WITH THE SNOWFLAKE FEATURE STORE](images/Day2-流水稿/f1249.jpg)

画面 [4:38:40](https://youtu.be/SEtvVtmC9rs?t=16720)：MLOPS WITH THE SNOWFLAKE FEATURE STORE

![LAB – FROM FEATURES TO A MONITORED MODEL](images/Day2-流水稿/f1257.jpg)

画面 [4:41:35](https://youtu.be/SEtvVtmC9rs?t=16895)：LAB – FROM FEATURES TO A MONITORED MODEL

### MLOps 概念与成熟度演进

- [4:41:02](https://youtu.be/SEtvVtmC9rs?t=16862) 画面显示 Snowflake 上的 MLOps 流程：数据科学家探索与实验，管道从 Feature Store 构建 Dataset、训练检查模型、在 Experiments 记录运行、在 Model Registry 记录模型，并向应用提供已批准版本，监控预测。
- [4:44:44](https://youtu.be/SEtvVtmC9rs?t=17084) 讲者开始介绍 machine learning operations（MLOps）背景。
- [4:45:01](https://youtu.be/SEtvVtmC9rs?t=17101) 讲者强调构建模型只是机器学习生命周期的开始，真正的价值来自模型长期在生产环境中稳定运行并产生预测。
- [4:45:34](https://youtu.be/SEtvVtmC9rs?t=17134) 画面说明蓝色标注的部分为本 lab 中手动执行的环节；随着体系成熟，可由 task graph 和 CI/CD pipeline 自动执行同样的步骤。
- [4:45:40](https://youtu.be/SEtvVtmC9rs?t=17140) MLOps 的核心问题包括：如何保持数据新鲜、如何管理模型、数据集、推理和监控服务，需要运营的服务数量会显著增长。
- [4:45:46](https://youtu.be/SEtvVtmC9rs?t=17146) 与传统软件不同，ML 模型由数据驱动而数据会随时间变化，因此必须持续保持数据新鲜并准确记录训练所用的数据。
- [4:46:22](https://youtu.be/SEtvVtmC9rs?t=17182) 持续发布（continuous release）在 DevOps 中已解决，但 MLOps 相当于 DevOps 的加强版，需要解决模型持续滚动发布的问题。
- [4:46:48](https://youtu.be/SEtvVtmC9rs?t=17208) 传统软件不会随时间退化，但 ML 模型会因底层数据漂移而性能漂移，MLOps 的核心就是处理这类问题，让模型在生产中可重复、可治理、可扩展并长期运行。
- [4:47:04](https://youtu.be/SEtvVtmC9rs?t=17224) 讲者称见过太多模型“dying in silence”：模型训练完成后无人再关注，最终悄无声息地失效，MLOps 正是要解决这一问题。
- [4:47:26](https://youtu.be/SEtvVtmC9rs?t=17246) 从成熟度看，多数团队从在 notebook 中手动训练模型开始，随后自动化训练流水线（定时任务），最终实现类似 DevOps 的 CI/CD 流程，自动化版本管理、发布、测试、审批和部署。
- [4:48:05](https://youtu.be/SEtvVtmC9rs?t=17285) 画面描述完整闭环：registry 向应用提供已批准的模型版本，monitor 监控该版本的预测，当监控发现问题或到达计划时间时流水线重新训练，循环重启；一切都始于 Feature Store。
- [4:48:39](https://youtu.be/SEtvVtmC9rs?t=17319) 讲者强调 experimentation 是 ML 特有、软件开发中没有的环节：需要不断调整参数和数据集以找到性能最佳的模型，之后还涉及 explainability——如何解释模型预测。
- [4:49:10](https://youtu.be/SEtvVtmC9rs?t=17350) 成熟体系中，ML 开发流程会集成 Git workspace 和 CI/CD pipeline，走向自动化的训练与再训练。
- [4:49:34](https://youtu.be/SEtvVtmC9rs?t=17374) 自动化训练机制会构建数据集、训练、评估、验证，并记录 experiments；实验完成后进入后续环节（记录到 Model Registry）。
- [4:49:50](https://youtu.be/SEtvVtmC9rs?t=17390) 实验完成后需将模型放入 Model Registry，模型的版本管理和服务部署都在 registry 中进行，serving 也连接 registry 获取正确版本并生成预测供下游应用使用。
- [4:50:05](https://youtu.be/SEtvVtmC9rs?t=17405) Model monitoring 服务逐日、逐月跟踪模型表现，并常帮助重新训练以改进模型。
- [4:50:33](https://youtu.be/SEtvVtmC9rs?t=17433) 指导文档中有折叠块包含更详细内容，例如 Snowflake 完整成熟的 MLOps 参考架构和 Snowflake Machine Learning Platform 的端到端能力，供课后自行阅读。
- [4:50:47](https://youtu.be/SEtvVtmC9rs?t=17447) 画面给出多环境参考架构：数据科学家在 DEV 中实验，CI/CD（如 GitHub Actions）在 STAGE 训练并检查候选模型，只有批准的版本才进入 PROD 提供预测并监控；每个环境有独立的 database、Feature Store 和 Model Registry，但受同一套治理控制。

![MLOPS WITH THE SNOWFLAKE FEATURE STORE](images/Day2-流水稿/f1254.jpg)

画面 [4:40:53](https://youtu.be/SEtvVtmC9rs?t=16853)：MLOPS WITH THE SNOWFLAKE FEATURE STORE

![MLOPS WITH SNOWFLAKE FEATURE STORE - APAC DEV DAY 2026](images/Day2-流水稿/f1260.jpg)

画面 [4:41:54](https://youtu.be/SEtvVtmC9rs?t=16914)：MLOPS WITH SNOWFLAKE FEATURE STORE - APAC DEV DAY 2026

![MLOPS WITH SNOWFLAKE FEATURE STORE - APAC DEV DAY 2026](images/Day2-流水稿/f1271.jpg)

画面 [4:43:26](https://youtu.be/SEtvVtmC9rs?t=17006)：MLOPS WITH SNOWFLAKE FEATURE STORE - APAC DEV DAY 2026

![Home](images/Day2-流水稿/f1280.jpg)

画面 [4:43:45](https://youtu.be/SEtvVtmC9rs?t=17025)：Home

![MLOPS WITH THE SNOWFLAKE FEATURE STORE](images/Day2-流水稿/f1293.jpg)

画面 [4:44:51](https://youtu.be/SEtvVtmC9rs?t=17091)：MLOPS WITH THE SNOWFLAKE FEATURE STORE

![MLOPS ON SNOWFLAKE](images/Day2-流水稿/f1300.jpg)

画面 [4:47:25](https://youtu.be/SEtvVtmC9rs?t=17245)：MLOPS ON SNOWFLAKE

![See the multi-environment reference architecture](images/Day2-流水稿/f1307.jpg)

画面 [4:50:47](https://youtu.be/SEtvVtmC9rs?t=17447)：See the multi-environment reference architecture

### Feature Store 的价值与核心问题

- [4:49:25](https://youtu.be/SEtvVtmC9rs?t=17365) Feature Store 驱动 ML 模型的输入，本次 session 将展开讲解。
- [4:50:59](https://youtu.be/SEtvVtmC9rs?t=17459) 画面强调没有 Feature Store 的问题：特征被重复构建、特征过期（stale）、不一致、数据泄漏；Snowflake Feature Store 提供特征复用、托管刷新、point-in-time correctness 和统一的版本化定义。
- [4:51:05](https://youtu.be/SEtvVtmC9rs?t=17465) 讲者提到数据工程界的常见说法：特征就是表中的列（features are just columns in a table）。
- [4:51:20](https://youtu.be/SEtvVtmC9rs?t=17480) 讲者指出特征本质上是表中的列，但围绕它有很多附加能力，才使 feature store 与单纯维护一张表不同。
- [4:51:48](https://youtu.be/SEtvVtmC9rs?t=17508) 无 feature store 时每个模型都需要自己的 pipeline 重复构建特征，可复用性（reuse）无法解决。
- [4:52:03](https://youtu.be/SEtvVtmC9rs?t=17523) Stale features 是核心问题：训练数据会过期，需要持续 backfill 和刷新，Snowflake 提供 Managed refresh 解决。
- [4:52:19](https://youtu.be/SEtvVtmC9rs?t=17539) 数据泄漏（data leakage）指未来数据混入训练集，导致预测时这些数据点不可用、模型性能下降，用 point-in-time correctness 解决。
- [4:52:50](https://youtu.be/SEtvVtmC9rs?t=17570) 不一致问题：训练与预测时业务逻辑不同会产生 training/serving skew，Feature Store 通过单一版本化定义解决。

![MLOPS WITH THE SNOWFLAKE FEATURE STORE](images/Day2-流水稿/f1298.jpg)

画面 [4:46:30](https://youtu.be/SEtvVtmC9rs?t=17190)：MLOPS WITH THE SNOWFLAKE FEATURE STORE

![THE FEATURE STORE](images/Day2-流水稿/f1316.jpg)

画面 [4:51:15](https://youtu.be/SEtvVtmC9rs?t=17475)：THE FEATURE STORE

### Lab 环境与 Notebook 准备

- [4:53:19](https://youtu.be/SEtvVtmC9rs?t=17599) 画面展示 lab 内容：构建、部署并监控一个欺诈检测模型，每一步使用一项 Snowflake ML 能力：Feature Store（定义、管理、存储和发现特征）、Experiments（记录训练结果并选出最佳模型）、Model Registry（用 alias 标记生产版本）。
- [4:54:07](https://youtu.be/SEtvVtmC9rs?t=17647) 画面展示具体步骤：定义 customer profile 和 rolling transaction aggregates 两个 feature view，构建 point-in-time correct 的训练 Dataset；训练两个候选模型并比较 run；记录模型 signatures 和 metrics 并把 PRODUCTION alias 指向更好的版本。
- [4:54:34](https://youtu.be/SEtvVtmC9rs?t=17674) 画面列出 lab 六大步骤：Features、Experiment、Promote、Serve、Monitor、Lineage；前置要求为浏览器、邮箱、基础 Python/SQL 和 ML 概念。
- [4:54:46](https://youtu.be/SEtvVtmC9rs?t=17686) 画面展示 Step 2.1/2.2：在 Snowsight 打开 notebook 并连接 Python 环境；notebook 使用带 snowflake-ml-python、XGBoost、scikit-learn 的默认 runtime。
- [4:54:56](https://youtu.be/SEtvVtmC9rs?t=17696) 讲者介绍 Snowflake 环境：侧边栏按角色分区，数据/ML 工程师主要用 Work with data，治理相关的 Data Governance 和 AI Governance 由 Horizon Catalog 管理，另有管理员功能。
- [4:56:01](https://youtu.be/SEtvVtmC9rs?t=17761) 本次 lab 主要在 workspaces 和 machine learning 区域操作，第一步是进入 workspace 打开 notebook。
- [4:56:17](https://youtu.be/SEtvVtmC9rs?t=17777) 讲者解释 workspace 概念：类似 GitHub/Git 但为 Snowflake 原生，用于存放代码库；默认进入 My workspace。
- [4:56:33](https://youtu.be/SEtvVtmC9rs?t=17793) 本次 lab 的代码库位于下拉列表中的 vhol-mlops-feature-store workspace。
- [4:56:48](https://youtu.be/SEtvVtmC9rs?t=17808) 整个 setup 将在单个 notebook 中完成，全程基本停留在该 notebook 内。
- [4:57:11](https://youtu.be/SEtvVtmC9rs?t=17831) 讲者请观众点击打开 notebook 并确认能正常进入，因看不到反馈请观众有问题及时示意。
- [4:57:30](https://youtu.be/SEtvVtmC9rs?t=17850) notebook 混合代码与文档，适合有 ML/数据科学背景的人逐步展示能力。
- [4:57:51](https://youtu.be/SEtvVtmC9rs?t=17871) 第一步在 notebook 环境点击 connect，notebook 在 Snowflake 中运行必须连接一个 runtime。
- [4:58:23](https://youtu.be/SEtvVtmC9rs?t=17903) 建议在 advanced 部分把 idle timeout 从 24 小时改为 1 小时，超时后可随时重启，其余参数保持默认。
- [4:58:38](https://youtu.be/SEtvVtmC9rs?t=17918) 画面显示 Edit service 配置：CPU compute、Runtime v3.1 - Python 3.12（Auto upgrades）、Artifact repositories 为 SNOWFLAKE.SNOWPARK.PYPI_SHARED_REPOSITORY。
- [4:59:03](https://youtu.be/SEtvVtmC9rs?t=17943) 两个关键注意事项：确保使用 ACCOUNTADMIN 角色（沙盒账户，使用宽权限没问题），并确认 warehouse 设为 FSDemo Warehouse。
- [5:00:17](https://youtu.be/SEtvVtmC9rs?t=18017) 运行 Step 2.2.2 启动 Snowflake session：设置 warehouse、database 和 schema 上下文。
- [5:00:35](https://youtu.be/SEtvVtmC9rs?t=18035) notebook 可用 Shift-Enter 或运行按钮执行 cell，也支持运行下方全部 cell（讲师不推荐）。
- [5:00:50](https://youtu.be/SEtvVtmC9rs?t=18050) 出问题时可用 notebook 内置的 AI 助手（Cortex Assistant），它了解当前 notebook 内容；本次 lab 不使用。
- [5:00:58](https://youtu.be/SEtvVtmC9rs?t=18058) 画面显示运行结果：Session ready: ACCOUNTADMIN / FRAUD_OFS_DEMO_DB，snowflake-ml-python 版本 2.10.0，会话时区设为 UTC 以保证 Feature Store 时间戳读写一致。

![Home](images/Day2-流水稿/f1333.jpg)

画面 [4:54:22](https://youtu.be/SEtvVtmC9rs?t=17662)：Home

![fraud_feature_store_ml.ipynb](images/Day2-流水稿/f1476.jpg)

画面 [5:21:33](https://youtu.be/SEtvVtmC9rs?t=19293)：fraud_feature_store_ml.ipynb

### 探索源数据与创建 Feature Store

- [4:54:46](https://youtu.be/SEtvVtmC9rs?t=17686) 画面展示 Step 2.3 数据说明：特征来自 FRAUD_OFS_DEMO_DB.SOURCE_DATA 的 CUSTOMER_PROFILES（每客户一行，含账户年龄和信用分）和 TRANSACTIONS（2026-09-01 至 12-06 的带 IS_FRAUD 标签的卡交易）；11 月 29 日之前用于训练和测试，11 月 30 日起的最后一周作为 holdout 预测集。
- [4:57:30](https://youtu.be/SEtvVtmC9rs?t=17850) 画面展示 Step 2.3 代码：HOLDOUT_START = "2026-11-30"，HOLDOUT_END = "2026-12-07"，通过 TRANSACTION_TS 判断是否属于 holdout。
- [4:59:24](https://youtu.be/SEtvVtmC9rs?t=17964) 本次 lab 聚焦欺诈检测用例：基于客户交易预测某笔交易是否为欺诈。
- [4:59:26](https://youtu.be/SEtvVtmC9rs?t=17966) notebook 首页说明 lab 目标：在单个 notebook 中用 Feature Store 定义特征、构建 point-in-time 正确的训练数据、用 Experiments 比较模型、在 Model Registry 中推广最优模型并监控 drift，需按顺序运行 cell。
- [4:59:52](https://youtu.be/SEtvVtmC9rs?t=17992) 工作数据库为 FRAUD_OFS_DEMO_DB，其中 feature store、ML pipeline 等 schema 初始为空，将在 lab 中填充。
- [5:01:23](https://youtu.be/SEtvVtmC9rs?t=18083) 讲师运行 Step 2.3 探索源数据：SOURCE_DATA schema 下有两个数据集 CUSTOMER_PROFILES 和 TRANSACTIONS。
- [5:01:39](https://youtu.be/SEtvVtmC9rs?t=18099) CUSTOMER_PROFILES 是客户基本信息，包括账户时长、信用评分等，并带有观察该信息的时间戳。
- [5:01:59](https://youtu.be/SEtvVtmC9rs?t=18119) 时间戳是机器学习中的关键概念：不同数据集有更新时间、加载时间、观察时间等不同含义的时间戳，特征本质上是在某个时间点对实体的观察。
- [5:02:15](https://youtu.be/SEtvVtmC9rs?t=18135) 本 lab 的客户实体约有 2,000 个客户（画面确认 CUSTOMER_PROFILES 有 2,000 行）。
- [5:02:24](https://youtu.be/SEtvVtmC9rs?t=18144) TRANSACTIONS 是客户在任意时间点发生的连续交易，每条含交易时间戳和商户类别（如电子产品类）。
- [5:02:40](https://youtu.be/SEtvVtmC9rs?t=18160) 演示代码计算交易时间范围 FIRST_TS / LAST_TS，并预览 SOURCE_DATA.TRANSACTIONS 的前几行数据。
- [5:02:59](https://youtu.be/SEtvVtmC9rs?t=18179) 画面说明：Feature Store 的目标是特征只定义一次，训练和打分使用同一套定义；Entity 命名特征所描述的事物及其标识键，本 lab 中所有特征都描述客户，以 CUSTOMER_ID 为键。
- [5:03:00](https://youtu.be/SEtvVtmC9rs?t=18180) 约 100,000 条数据点用于训练，约 8,000 条作为 holdout；训练集中的欺诈交易率约为 1.9% 和 7%（语音识别可能不准，画面为 1.9% 和 7%）[?]。
- [5:03:15](https://youtu.be/SEtvVtmC9rs?t=18195) 讲师指出：上线后时间点不同，欺诈率会发生变化，模型必须跟上这种变化。
- [5:03:33](https://youtu.be/SEtvVtmC9rs?t=18213) 讲师定义：Feature Store 本质上是对 Snowflake 已有诸多能力的一层抽象，从根本上说就是一个数据库中的 schema。
- [5:03:47](https://youtu.be/SEtvVtmC9rs?t=18227) 该 schema 存放 feature pipelines、datasets 以及大量由 Snowflake 管理的元数据，一般不应人工干预。
- [5:03:56](https://youtu.be/SEtvVtmC9rs?t=18236) Feature Store 通过接口进行管理，不建议对该 schema 做手工修改。
- [5:04:12](https://youtu.be/SEtvVtmC9rs?t=18252) 演示在 FRAUD_OFS_DEMO_DB 中创建名为 FEATURE_STORE 的 schema（Step 2.4）。
- [5:04:36](https://youtu.be/SEtvVtmC9rs?t=18276) 讲师展示 Feature Store schema 创建完成后，Snowflake 自动开始往里放一些元数据表（如快照表，用于追踪数据随时间的变化），对用户不透明且无需理解。

![STEP 2.3: EXPLORE THE SOURCE DATA](images/Day2-流水稿/f1340.jpg)

画面 [4:54:46](https://youtu.be/SEtvVtmC9rs?t=17686)：STEP 2.3: EXPLORE THE SOURCE DATA

![2.3 Explore the Source Data](images/Day2-流水稿/f1350.jpg)

画面 [4:57:30](https://youtu.be/SEtvVtmC9rs?t=17850)：2.3 Explore the Source Data

### Entity 与 Feature View 基础概念

- [5:04:30](https://youtu.be/SEtvVtmC9rs?t=18270) 演示创建 Entity(name="CUSTOMER", join_keys=["CUSTOMER_ID"]) 并用 fs.register_entity 注册；Entity 是特征所描述的事物，一个 Feature Store 可有多个 entity
- [5:05:15](https://youtu.be/SEtvVtmC9rs?t=18315) Entity 在 Snowflake 中以 tag 的形式体现 [?]
- [5:05:33](https://youtu.be/SEtvVtmC9rs?t=18333) 讲师演示在 Snowsight 的 Machine Learning > Features 页面中查看刚创建的 FRAUD OFS feature store，目前还是空的
- [5:05:37](https://youtu.be/SEtvVtmC9rs?t=18337) Feature view 是一个有名称、有版本的 pipeline，把源数据转化为某个 entity 的特征；指定 refresh_freq 后 Snowflake 以 dynamic table 方式运行并自动随源数据更新，无需人工调度
- [5:05:58](https://youtu.be/SEtvVtmC9rs?t=18358) Entity 标识键（如 CUSTOMER_ID）之后会被用于自动化 join 等能力
- [5:06:19](https://youtu.be/SEtvVtmC9rs?t=18379) 讲师强调 feature view 是 Feature Store 中最重要的概念，本质是由 Snowflake 管理（或自管理）的表，可供下游训练和预测使用
- [5:06:38](https://youtu.be/SEtvVtmC9rs?t=18398) 最简单的 feature view 是列透传；profile view 暴露 account age 和 credit score，refresh_freq="1 day" 对很少变化的属性已足够并可降低刷新成本；attach_feature_desc 为每个特征添加描述，其他团队可通过 Snowsight 搜索找到特征
- [5:06:49](https://youtu.be/SEtvVtmC9rs?t=18409) 创建 feature view 时需指定名称和所属 entity；本例 customer profile feature view 关联已注册的 customer entity

### 创建托管 Feature View 与刷新

- [5:07:03](https://youtu.be/SEtvVtmC9rs?t=18423) 讲师展示 Snowpark transformation 代码，包含 CUSTOMER_ID、account age、credit score 和 updated_at 时间戳等列
- [5:07:17](https://youtu.be/SEtvVtmC9rs?t=18437) 时间戳在 feature store 中非常关键：entity 说明特征描述的对象，时间戳说明在哪个时间点观察到该特征
- [5:07:35](https://youtu.be/SEtvVtmC9rs?t=18455) 刷新频率是让 Snowflake 托管特征能力的关键部分，讲师边讲解边运行创建 feature view 的代码
- [5:07:51](https://youtu.be/SEtvVtmC9rs?t=18471) 为特征添加描述非常重要，尤其当 AI Agent 构建在此能力之上，或需要特征的搜索与发现时
- [5:08:18](https://youtu.be/SEtvVtmC9rs?t=18498) 创建 customer profile feature view 后，后台生成了 customer profile V1，其底层是 dynamic table，自动处理刷新、backfill 和编排，完全由 Snowflake 托管
- [5:09:01](https://youtu.be/SEtvVtmC9rs?t=18541) 在 Snowsight 的 Feature Store > Features 页面可看到该 feature view：属于 customer profile、版本 V1，包含 account_age_days 和 credit score 特征，并带有 entity 信息
- [5:09:16](https://youtu.be/SEtvVtmC9rs?t=18556) 讲师展示底层 dynamic table（CUSTOMER_PROFILE$V1），由 Snowflake 提供托管式声明式编排；该 lab 已多次运行，正在增量刷新（Incremental）
- [5:09:52](https://youtu.be/SEtvVtmC9rs?t=18592) 机器学习的核心难题之一是 backfill 和保持数据新鲜：模型基于历史数据训练，但预测总在最新数据上运行，特征需持续刷新；Snowflake 保证在 1 天目标周期内完成刷新
- [5:10:22](https://youtu.be/SEtvVtmC9rs?t=18622) 画面 Lag Metrics：目标 lag 1d、当前 lag 1m 55s、最大 lag 1h 27m 1s、100% 时间在目标 lag 内
- [5:10:41](https://youtu.be/SEtvVtmC9rs?t=18641) 讲师演示向已有 feature view 添加新特征：重新运行后新特征逻辑生效，出现新的 Account Age 相关特征，底层生命周期仍由 Feature Store 管理
- [5:11:06](https://youtu.be/SEtvVtmC9rs?t=18666) 这正是 backfill 能力的体现：Feature Store 可随时间自动回填并更新特征

### 自管理与时间窗口聚合特征

- [5:11:00](https://youtu.be/SEtvVtmC9rs?t=18660) 每个时间窗口聚合用 Feature 类声明，无需手写窗口 SQL；Feature Store 按固定间隔（tiles）预计算部分结果并按窗口组合；feature_granularity="1h" 设定 tile 大小，offset 参数可把窗口向过去平移（如 SPEND_PREV_7D 表示当前 7 天之前的 7 天），便于对比本周与上周
- [5:11:25](https://youtu.be/SEtvVtmC9rs?t=18685) 常见问题：feature 表能否不交给 Snowflake 管理？可以——把 refresh_freq 注释掉后重新注册，dynamic table 会变成普通 view，客户可自行用 dbt 等工具保持特征逻辑更新
- [5:12:11](https://youtu.be/SEtvVtmC9rs?t=18731) 讲师重新运行并确认该 dynamic table 已变为 view，由客户自行管理；Feature Store 还支持更多高级特征工程能力，讲师未展开
- [5:12:31](https://youtu.be/SEtvVtmC9rs?t=18751) Feature Store 还有 online serving、Iceberg Managed Table 等更多高级能力，讲师未逐一展开
- [5:12:59](https://youtu.be/SEtvVtmC9rs?t=18779) 机器学习中经常需要随时间变化的聚合特征，例如过去 24 小时消费额、过去 7 天平均金额、7 天内最大金额
- [5:13:16](https://youtu.be/SEtvVtmC9rs?t=18796) 画面显示注册名为 CUSTOMER_TXN_WINDOWS 的时间窗口 feature view，基于 SOURCE_DATA.TRANSACTIONS 构建，特征包括交易数量、总金额、平均金额、最大金额等 24 小时与 7 天窗口聚合；由 Snowflake 自动管理并按日刷新
- [5:13:57](https://youtu.be/SEtvVtmC9rs?t=18837) 执行后现在有两个 feature view：简单的托管 CUSTOMER_PROFILES/V1 和带高级特征工程的时间聚合视图，均为 FEATURE_STORE schema 下的 dynamic table，可在 Snowsight 的 AI & ML » Features 中按实体浏览、查看特征与描述并跨实体搜索

### 版本管理与 Point-in-Time 训练集

- [5:14:17](https://youtu.be/SEtvVtmC9rs?t=18857) 进入 2.5.3 查看 feature views：目前有 CUSTOMER_PROFILE 和 CUSTOMER_TXN_WINDOWS 两个，均为 V1 版本
- [5:14:41](https://youtu.be/SEtvVtmC9rs?t=18881) 版本是 Feature Store 的核心能力：training/serving skew 常因特征逻辑演进导致训练与预测分布不一致，versioning 就是解决手段
- [5:15:15](https://youtu.be/SEtvVtmC9rs?t=18915) 注册时可声明版本：先创建 V1，更新特征定义时注册为新版本，依赖旧定义的模型继续可用且 Snowflake 持续刷新；新模型则使用新定义
- [5:15:36](https://youtu.be/SEtvVtmC9rs?t=18936) 画面：可用 fs.list_feature_views() 列出 feature view 详情，如 CUSTOMER_PROFILE（V1，1 天）与 CUSTOMER_TXN_WINDOWS（V1，1 天）
- [5:15:39](https://youtu.be/SEtvVtmC9rs?t=18939) 下一步：基于已有 features 与 transactions 创建训练数据集，调用 generate_dataset 生成名为 fraud training data 的数据集并指定版本，保证不可变性与可审计性
- [5:16:34](https://youtu.be/SEtvVtmC9rs?t=18994) 解释 Spine 概念：历史交易及其标识符和观察时间点构成 spine，所有特征都挂接到 spine 上；本例每笔交易一行，含 TRANSACTION_ID、CUSTOMER_ID 和交易时间戳；spine 还携带 TRANSACTION_AMOUNT 和 IS_RISKY_MERCHANT，描述交易本身而非客户
- [5:17:05](https://youtu.be/SEtvVtmC9rs?t=19025) 有了 spine 后按每笔交易的时间点把特征挂接上去，这正是 point-in-time 正确性的核心；用今天的特征值训练会造成 data leakage
- [5:17:14](https://youtu.be/SEtvVtmC9rs?t=19034) 特征分布在不同表中且刷新频率各异——有的每天、有的每分钟、有的完全静态，且时间戳处于不同时点无法精确匹配，导致 join 极其复杂；Snowflake 让你只需给出 spine、特征和观察时点，自动完成 join
- [5:17:50](https://youtu.be/SEtvVtmC9rs?t=19070) 画面代码：FEATURES 列表包含 TRANSACTION_AMOUNT、ACCOUNT_AGE_DAYS、CREDIT_SCORE、TXN_COUNT_24H、SPEND_24H 等 10 个特征；spine(period) 函数从 SOURCE_DATA 返回周期内每笔交易一行；model_features 定义模型输入，训练和 2.9 评分时都用，每个特征为 decimal，无交易窗口填 0
- [5:17:58](https://youtu.be/SEtvVtmC9rs?t=19078) 本例解决二分类问题，生成数据集时同时带上标签（IS_FRAUD），dataset_version 用当前时间戳
- [5:18:28](https://youtu.be/SEtvVtmC9rs?t=19108) 生成的数据集 FRAUD_TRAINING_DATA/V20261208_071111 共 100,000 行，含 TRANSACTION_ID、TRANSACTION_TS、IS_FRAUD 等列
- [5:18:34](https://youtu.be/SEtvVtmC9rs?t=19114) Query History 显示后台生成了带 WITH SPINE CTE 的 INSERT 语句写入临时表，耗时 2.4s；后台 SQL 使用 ASOF JOIN（基于时间的 join）把 spine 与所有特征连接，IS_RISKY_MERCHANT 由 MERCHANT_CATEGORY 属于 crypto_exchange/jewelry/electronics 推导，建模用户无需关心这些细节
- [5:19:23](https://youtu.be/SEtvVtmC9rs?t=19163) 生成的训练数据集包含交易 ID、交易时间点、金额以及 Feature View 中的所有特征

### 实验跟踪与模型比较

- [5:19:50](https://youtu.be/SEtvVtmC9rs?t=19190) 2.7 节进入建模阶段：通常要大量实验，调整超参数、数据集和算法配置，才能确定可上生产的最佳模型；使用 Snowflake 的 Experiments 能力把所有实验统一记录在一处，便于随时间比较
- [5:20:19](https://youtu.be/SEtvVtmC9rs?t=19219) 画面：2.7 代码从 snowflake.ml.experiment 导入 ExperimentTracking，并用 XGBClassifier、roc_auc_score、average_precision_score 评估
- [5:20:44](https://youtu.be/SEtvVtmC9rs?t=19244) 讲解 2.7 cell：先创建训练数据集，再连接 ExperimentTracking 并用 exp.set_experiment("FRAUD_DETECTION") 设定实验，后续所有反欺诈实验都记录在该实验下
- [5:21:13](https://youtu.be/SEtvVtmC9rs?t=19273) 讲解日志记录逻辑：用 exp.log_metrics 记录 AUC、average precision 等指标，再记录模型参数，最后用 exp.log_model 记录模型本身，便于后续预测、挂监控和观察表现
- [5:21:33](https://youtu.be/SEtvVtmC9rs?t=19293) 画面：candidates 参数为 shallow（max_depth=3, n_estimators=100）与 deep（max_depth=6, n_estimators=200），learning_rate=0.1、eval_metric="aucpr"，在 exp.start_run() 上下文中训练；浅层模型训练完成并记录成功，输出 run 链接（GOOD_RATTLESNAKE_4），结果为版本 SLIMY_BEETLE_3、AUC 0.9945、average precision 0.8510
- [5:22:01](https://youtu.be/SEtvVtmC9rs?t=19321) 第一个模型已建好，notebook 正在训练第二个（深层）模型，训练时间约 34 秒；完成后可直接查看实验结果
- [5:22:31](https://youtu.be/SEtvVtmC9rs?t=19351) 在 Snowsight 的 Experiments » FRAUD_DETECTION » Compare 页面可同时选中多个 run 并排比较，画面显示 Runs 2（ROTTEN_SHEEP_3 与 GOOD_RATTLESNAKE_4）
- [5:22:44](https://youtu.be/SEtvVtmC9rs?t=19364) Compare 视图含 Charts / Details / Artifacts / Logs 等标签页，Metrics 下展示 test_auc、test_avg_precision、validation_0:aucpr 等指标的柱状图，可按 deep/shallow candidate 区分，支持 Configure axes
- [5:22:57](https://youtu.be/SEtvVtmC9rs?t=19377) 可直接看到 test AUC、AUCPR 等指标来比较模型，这正是数据科学家花大量时间做的事——判断哪个模型最好

![fraud_feature_store_ml.ipynb](images/Day2-流水稿/f1476.jpg)

画面 [5:21:33](https://youtu.be/SEtvVtmC9rs?t=19293)：fraud_feature_store_ml.ipynb

### Model Registry 与模型晋升

- [5:23:17](https://youtu.be/SEtvVtmC9rs?t=19397) exp.log_model 记录的模型进入 AI & ML » Models 页面，画面显示 FRAUD_MODEL（FRAUD_OFS_DEMO_DB.ML_PIPELINE）与 QWEN3.8-27B 两个 User Model
- [5:23:33](https://youtu.be/SEtvVtmC9rs?t=19413) FRAUD_MODEL 详情页显示 2 个版本，其中 SLIMY_BEETLE_3 标记为 Default，描述为 XGBoost fraud classifier；页面含 Monitors 与 Inference Services 列
- [5:23:42](https://youtu.be/SEtvVtmC9rs?t=19422) 模型详情页可查看其暴露的接口：explain 接口用于解释模型，predict 接口用于预测，还有 prediction probability 接口输出欺诈概率
- [5:24:00](https://youtu.be/SEtvVtmC9rs?t=19440) 画面：EMPTY_WALRUS_3 版本为 XGBoost fraud classifier（deep trees），训练框架 xgboost，Runtime Python 3.12，大小 569.2KB，别名 LAST，可在 WAREHOUSE 和 SNOWPARK_CONTAINER_SERVICES 中运行；输入特征包括 TRANSACTION_AMOUNT、IS_RISKY_MERCHANT、ACCOUNT_AGE_DAYS
- [5:24:12](https://youtu.be/SEtvVtmC9rs?t=19452) 模型注册库中还有 alias 概念，对模型晋升（promotion）非常重要；模型带版本并保存完整信息
- [5:24:27](https://youtu.be/SEtvVtmC9rs?t=19467) 注册后的模型自带 explain、predict 等内置函数，可直接调用，简化模型生命周期后续步骤
- [5:24:52](https://youtu.be/SEtvVtmC9rs?t=19492) 进入 notebook 2.8：模型晋升策略——现有多个模型，最终要把某些模型投入生产；晋升可以自动化也可以手动，自动化策略示例：监控特定指标，发现提升就自动推向生产
- [5:25:25](https://youtu.be/SEtvVtmC9rs?t=19525) 晋升机制基于 alias：给模型版本打标签，下游应用始终通过 PRODUCTION alias 调用，底层版本可随时切换
- [5:25:55](https://youtu.be/SEtvVtmC9rs?t=19555) notebook 2.8.2 讲解可解释性：模型登记时启用了 explainability，explain 函数按特征返回 SHAP 值，显示该特征把预测推高或拉低多少；'平均'基线来自 1000 行随机采样的背景数据
- [5:25:59](https://youtu.be/SEtvVtmC9rs?t=19559) 演示自动晋升：代码遍历所有已登记版本，比较测试集 average precision，择优者打上 PRODUCTION tag 并设为默认；结果 SLIMY_BEETLE_3 被提升为生产版本（average precision 0.8510），alias 更新到界面略有延迟；对比 EMPTY_WALRUS_3 仅带 LAST alias
- [5:26:24](https://youtu.be/SEtvVtmC9rs?t=19584) 画面：模型函数签名——predict 输出 IS_FRAUD_PRED，predict_proba 输出 PROB_LEGIT 和 PROB_FRAUD，explain 输出各特征的 SHAP 解释
- [5:26:43](https://youtu.be/SEtvVtmC9rs?t=19603) 晋升后应用不需要硬编码版本名，通过 alias 拿到当前生产模型，模型版本更新后应用无需改动即可使用新版本
- [5:27:26](https://youtu.be/SEtvVtmC9rs?t=19646) 演示通过 mv.run(..., function_name="explain") 生成解释并绘制 SHAP beeswarm plot：每个特征一列，点位置是 SHAP 值、颜色是特征值，特征按重要性排序

### 生产评分与 Point-in-Time 评分流程

- [5:27:26](https://youtu.be/SEtvVtmC9rs?t=19646) notebook 2.9 讲解对 holdout 周（11 月 30 日至 12 月 6 日）评分：需用与训练完全相同的特征；load_feature_views_from_dataset 返回 Dataset 记录的确切 feature view 版本，避免选错版本
- [5:27:26](https://youtu.be/SEtvVtmC9rs?t=19646) retrieve_feature_values 以新交易作为 spine 进行 point-in-time join，然后 mv.run 通过 PRODUCTION alias 在 warehouse 上完成评分
- [5:27:31](https://youtu.be/SEtvVtmC9rs?t=19651) 评分产出两份数据：FRAUD_BASELINE（test split，用生产模型）和 FRAUD_SCORES（holdout 周，带标签）
- [5:27:53](https://youtu.be/SEtvVtmC9rs?t=19673) 演示预测调用：模型指向某个版本，指定数据集并调用 predict_proba 函数即可生成概率

### 模型评分与安全治理

- [5:28:08](https://youtu.be/SEtvVtmC9rs?t=19688) 讲者强调流程已极大简化：从 Feature Store 构建数据集，直接交给模型评分。
- [5:28:33](https://youtu.be/SEtvVtmC9rs?t=19713) 演示运行评分单元：模型在 holdout 集上生成预测，并将能力调用记录到监控日志中。
- [5:28:53](https://youtu.be/SEtvVtmC9rs?t=19733) 讲者指出模型是 Snowflake 中的 secure object，可像其他安全对象一样应用 RBAC 治理控制。
- [5:29:36](https://youtu.be/SEtvVtmC9rs?t=19776) 预览评分结果：每笔交易包含时间戳、真实标签、全部特征以及最终的欺诈可能性预测值。
- [5:29:53](https://youtu.be/SEtvVtmC9rs?t=19793) 这些功能也可通过 SQL 使用，与 Python 中完成的操作等价。

![fraud_feature_store_ml.ipynb](images/Day2-流水稿/f1476.jpg)

画面 [5:21:33](https://youtu.be/SEtvVtmC9rs?t=19293)：fraud_feature_store_ml.ipynb

### SHAP 可解释性与模型 lineage

- [5:29:57](https://youtu.be/SEtvVtmC9rs?t=19797) notebook 2.9.2 讲解解释单笔被标记的交易：每个 SHAP 值表示该特征使此交易的评分偏离平均值的程度。
- [5:30:02](https://youtu.be/SEtvVtmC9rs?t=19802) explain 也可在 SQL 中调用，分析员无需 Python：查询对 FRAUD_SCORES 中评分最高的交易通过 PRODUCTION alias 调用 explain，柱状图按大小排序展示各特征的 SHAP 值并标注特征值。
- [5:30:11](https://youtu.be/SEtvVtmC9rs?t=19811) explain 可通过 SQL 方言调用：指定模型版本并传入单笔交易，返回各特征对该笔交易的 SHAP 解释。
- [5:30:34](https://youtu.be/SEtvVtmC9rs?t=19834) 演示解释交易 TXN_NW_004846（PROB_FRAUD 0.999，IS_FRAUD 1）：TRANSACTION_AMOUNT +7.38、IS_RISKY_MERCHANT +3.36、AVG_AMOUNT_7D +0.61 等贡献最大。
- [5:30:41](https://youtu.be/SEtvVtmC9rs?t=19841) 由于所有对象都是可安全治理的（securable），lineage 追踪随之自然获得。
- [5:30:53](https://youtu.be/SEtvVtmC9rs?t=19853) 演示模型 lineage：欺诈模型上游有训练数据集、experiments 和 feature views，再往上是源表；下游有 FRAUD_SCORES 等数据集。
- [5:30:57](https://youtu.be/SEtvVtmC9rs?t=19857) ML Lineage 自动记录链接，GET_LINEAGE 从生产模型向上游追溯三步到源表；Snowsight 中 AI & ML » Models 打开模型并选择 Lineage tab 可看到同样的图。

### Model monitor 与漂移监控

- [5:31:20](https://youtu.be/SEtvVtmC9rs?t=19880) Model monitor 将模型评分的数据与基线对比，按特征和预测报告 drift；示例监控 FRAUD_SCORES 中 holdout 周数据对比 FRAUD_BASELINE 基线，每天刷新一次，提升新版本后重跑单元即可替换监控。
- [5:31:23](https://youtu.be/SEtvVtmC9rs?t=19883) 讲者强调软件不会随时间退化，而机器学习模型会退化，因此监控至关重要。
- [5:31:44](https://youtu.be/SEtvVtmC9rs?t=19904) Snowflake 可为模型附加 monitor 功能，提供多种监控：输入统计监控、输出统计监控、数据漂移（相对训练时数据）监控以及性能漂移监控等。
- [5:32:17](https://youtu.be/SEtvVtmC9rs?t=19937) 演示为 FRAUD_MODEL 最新版本创建 monitor：baseline 数据集对应训练时点，source 数据集对应模型实际产出预测的时点，二者对比判断是否发生 drift，还有其他参数暂不展开。
- [5:32:59](https://youtu.be/SEtvVtmC9rs?t=19979) 执行后针对 PRODUCTION 指向的版本附加 monitor，每天刷新一次，持续跟踪模型行为变化。
- [5:33:07](https://youtu.be/SEtvVtmC9rs?t=19987) 画面显示 monitor 名为 FRAUD_MODEL_MONITOR，版本 SLIMY_BEETLE_3，聚合状态 SOURCE_AGGREGATED 与 ACCURACY_AGGREGATED 均为 ACTIVE，含 TRANSACTION_TS、TRANSACTION_ID 等监控列，REFRESH_INTERVAL = '1 day'。
- [5:33:18](https://youtu.be/SEtvVtmC9rs?t=19998) Snowsight 的 FRAUD_MODEL 页面显示两个版本，SLIMY_BEETLE_3 为 Default/Active，描述为 XGBoost fraud classifier，讲者随后进入 Monitoring 页面查看。
- [5:33:46](https://youtu.be/SEtvVtmC9rs?t=20026) 刷新后可在 Snowsight 监控图表中直接看到 PROB_FRAUD 从 December 1 到 December 7 期间欺诈可能性的变化趋势。
- [5:34:01](https://youtu.be/SEtvVtmC9rs?t=20041) 监控的价值在于可自动化训练管道：将训练能力挂接到 monitor，当性能随时间漂移时自动触发重新训练。
- [5:34:17](https://youtu.be/SEtvVtmC9rs?t=20057) 可通过 SQL 查询 drift，查看相对基线的每日欺诈可能性漂移程度以及输入特征随时间的变化。
- [5:34:22](https://youtu.be/SEtvVtmC9rs?t=20062) 画面显示 2.11.2 Query the drift：MODEL_MONITOR_DRIFT_METRIC 对每列每天返回一个漂移值，Difference of means 表示当日均值偏离基线均值的程度；PROB_FRAUD 为正值表示模型标记的交易比基线期更多，TRANSACTION_AMOUNT 的同步跳升解释了原因。
- [5:34:33](https://youtu.be/SEtvVtmC9rs?t=20073) 还可监控 AUCPR 等衡量模型质量的指标，观察其漂移并接入自动化训练管道。

### Lab 说明、问答与收尾

- [5:34:51](https://youtu.be/SEtvVtmC9rs?t=20091) 讲者在此结束讲解部分；lab 可随时重新运行，并有 Start over 功能会清理全部环境。
- [5:35:09](https://youtu.be/SEtvVtmC9rs?t=20109) Start over 会清理全部环境，可重新运行并逐步理解各个环节如何运作。
- [5:35:34](https://youtu.be/SEtvVtmC9rs?t=20134) 观众提问主要集中在 GitHub 示例代码的获取渠道以及 lab 环境可用时长；环境将保留至本周末。
- [5:35:57](https://youtu.be/SEtvVtmC9rs?t=20157) 没完成 lab 的观众可在接下来几天继续使用环境。
- [5:37:25](https://youtu.be/SEtvVtmC9rs?t=20245) 当天的核心结论：让数据 AI-ready 是实际的工程工作，包括上下文、发现与治理，不必等 AI 完美再开始，选一个真实用例边做边学。
- [5:38:14](https://youtu.be/SEtvVtmC9rs?t=20294) 偏好有人带学的观众可参加 live guided tour（Virtual Hands-on Lab），由讲师逐步讲解关键功能。
- [5:38:30](https://youtu.be/SEtvVtmC9rs?t=20310) QR 码太多可以直接拍照，之后随时访问网站。

## 决策与待办

### 决策

- （暂无）

### 待办

- Horizon Context 已 public preview，建议尽快在自己的账户中试用
- 找 PM 跟进 DuckDB 直连 Horizon Catalog 的问题
- 明天参加 Dev Days Day 3，主题为部署 AI agents
- lab 环境三天内可用，可自行完成并 reset 重做

### 开放问题

- 为什么向 agent 提问并获得可信答案如此困难？
- 如何监控构建多模态数据产品过程中的 AI token 消耗？结果是否具有确定性？
- DuckDB 是否能直接连接 Horizon Catalog？

## 术语

- **Snowflake Dev Days**：Snowflake 面向开发者的技术活动，本段为第二天
- **Quickstarts**：Snowflake 提供的免费动手教程
- **Snowflake University**：Snowflake 的官方学习平台
- **Snowflake Ascent**：画面列出的免费学习资源之一 [?]
- **SnowPro certifications**：Snowflake 的专业认证，助力数据与 AI 职业发展
- **Snowflake CoCo**：session 中提到的与 dbt、semantic views 配套、用于加速工程工作流的 Snowflake 能力[?]
- **Semantic Views**：在 dbt 项目中使用的语义视图功能[?]
- **Horizon Catalog**：Day 2 议程中用于 agentic AI 数据发现与语义上下文的目录产品[?]
- **Business Ontology**：Snowflake 功能，可可视化业务知识并连接不同业务域，目前为 preview [?]状态
- **Expedition**：几周前 Snowflake 的一次新功能发布活动 [?]
- **Snowpark DataFrames**：Snowflake 中基于 Python DataFrames 的编程接口，可在 dbt 中使用
- **Data Vault**：一种数据仓库建模技术
- **Medallion architecture**：Bronze/Silver/Gold 三层的数据分层方式，Arthur 认为它是方法论而非真正的架构
- **Kimball 101**：Kimball 维度建模的基本原则，强调保留细粒度数据以支持下钻
- **Snowflake Reference Architecture**：Snowflake 官方推荐的分层参考架构，从 Snowflake Managed Storage（Iceberg Tables）到 Horizon Catalog、各类 workload 与 AI（Cortex）
- **Iceberg REST API**：Apache Iceberg 标准接口，Horizon Catalog 借此实现对各种引擎和其他 catalog 的开放互操作
- **Apache Polaris**：开源的 Iceberg catalog 项目，Horizon Catalog 基于它构建
- **zero-copy cloning**：零拷贝克隆，无需复制数据即可共享数据，支持跨组织跨云协作
- **CoWork**：Snowflake 的 AI 能力之一，演讲中与 CoCo 并列提及 [?]
- **Failover**：故障转移，配合跨区域跨云复制保障业务连续性
- **MCP**：一种协议，外部 agent 通过它访问 Snowflake 并受同一套治理约束
- **Openflow**：Snowflake 的数据接入/流式摄取组件（画面列出，细节未讲）[?]
- **Snowpark Connect**：Snowflake 的编程式工作流组件之一（画面列出，细节未讲）[?]
- **dbt**：声明式数据转换工具，本质是 materialization engine，用户只写业务逻辑，由它处理物化过程
- **materialization engine**：把声明的目标状态实际落到表/视图等存储形态的引擎
- **plumbing code**：命令式 pipeline 中仅负责搬动和更新数据的技术性代码，与业务逻辑无关
- **SCD**：Slowly Changing Dimension，维度表历史变化处理方式，分 type 1 和 type 2
- **dbt Python model**：在 dbt 中直接用 Python（Snowpark DataFrame）定义的数据模型，与 SQL model 可混用于同一 pipeline
- **anonymous stored procedure**：dbt Python model 运行时由 Snowflake 自动包装并执行的匿名存储过程
- **dbt State**：用于减少 dbt 构建运行时间的机制 [?]
- **Universes**：Business Objects 于 1990 年发布的首个专用语义层产品
- **OLAP**：E.F. Codd 于 1993 年提出的术语（联机分析处理）
- **SSAS**：Microsoft SQL Server Analysis Services，前身是 SQL Server 7.0 中的 OLAP Services
- **MDX**：SSAS 使用的多维查询语言
- **AtScale**：2015 年发布的面向 Hadoop 的 OLAP 语义层平台
- **Apache Ossie（OSI）**：Open Semantic Interchange，Snowflake 联合创建的开放语义层规范，现为 Apache 孵化项目
- **vendor lock-in**：供应商锁定，指被单一厂商技术绑定的风险
- **LookML**：Looker 的语义建模语言
- **interchange format**：一种在不同工具间交换语义定义的格式，OSI 即采用此形态而非数据库或查询引擎
- **Hub and Spoke**：中心辐射式交换模式，业务定义通过统一中心格式在多工具间流转，避免两两转换
- **SEMANTIC_VIEW()**：Snowflake 中查询语义视图的主要 SQL 子句，可列出所需维度和指标
- **DCM Projects**：Snowflake 内置的声明式对象即代码（objects-as-code）机制，用 Git 中的 SQL 定义管理 warehouse、role、grant、Semantic View 等对象的部署生命周期
- **Horizon Context**：汇聚并增强业务上下文的层，Collect → Enrich → Activate 中的增强部分
- **Cortex Sense**：后台运行时，从数据实际使用方式自动发现并索引业务上下文，填补手工构建语义层的缺口
- **plan/deploy**：DCM Projects 的执行步骤：plan 对比定义与账户现状生成变更计划，deploy 按计划应用变更
- **Reusable Skills**：Cortex Sense 中可复用的业务逻辑，private preview soon
- **Cortex Analyst**：基于 Semantic View 回答自然语言数据问题的分析智能体
- **Revenue Recognition Policy**：连接到 Revenue 节点的收入确认政策概念
- **TOTAL_REVENUE**：SALES_ANALYSIS 语义视图中的总营收指标，仅统计 Completed 订单
- **Cortex Code**：Snowflake 的 AI 编码 Agent，了解数据环境与治理上下文，通过对话完成数据工程、ML 与 Agent 构建任务
- **CoCo Desktop**：Snowflake CoCo 的桌面客户端，讲者偏好的使用界面
- **CoCo plugin for Excel**：Excel 中的 CoCo 插件，public preview，可在电子表格中使用 Snowflake Compute
- **snow dcm**：DCM Projects 使用的声明式基础设施管理工具命令
- **AGENTS.md**：存放项目约定、命令和结构的指令文件，每个 agent 会话都会加载
- **SKILL.md**：Skill 的必需文件，含 YAML frontmatter（name、description）和 Markdown 说明
- **frontmatter**：文件头部的 YAML 元数据块，保存 name 和 description
- **Revenue Report**：演讲者自建的 Skill，基于受治理 semantic view 生成收入仪表板
- **/dashboard skill**：Cortex Code 内置技能，用于创建并写入 Snowflake Dashboard 的 .dash 文件
- **dbt projects**：托管在 Snowflake 上的 dbt，在 Snowflake 内使用无需额外 license
- **macros**：dbt 中可复用脚本片段的机制，避免复制粘贴代码
- **Snowflake Search Stack**：支撑非结构化数据检索的 Snowflake 搜索技术栈，服务于 Agentic AI 用例
- **RAG**：检索增强生成，为 LLM 提供外部上下文信息的用例模式 [?]
- **public preview**：Snowflake 功能的公开预览阶段，功能与时间线可能变动
- **dark data**：首次使用后再被访问/利用的数据，通常未被索引
- **fragmented context**：数据分散在多个系统中，导致 agent 获取的上下文不一致的问题
- **Hybrid Search**：结合 Full Text Search 与 Vector 的混合搜索方式
- **Search Pipeline**：将非结构化数据转为 AI-Ready Data 的流程：Ingest → Parse → Materialise → Apply
- **Cortex Search**：Snowflake 的混合搜索/语义匹配服务，输入自然语言返回排名结果
- **Full-Text Search (FTS)**：基于 token 匹配和倒排索引的精确关键词搜索
- **Vector Search**：通过 AI_EMBED 嵌入和余弦相似度等距离计算的相似度搜索
- **re-ranker**：对初步检索结果做语义重排的模型，提升相关性排序
- **RRF（Reciprocal Rank Fusion）**：把多路检索结果按排名倒数融合的算法
- **Assembled pipeline**：自行拼装多个系统组成的搜索管道，对应 Cortex Search 的 Native 单引擎方案
- **Bring-Your-Own-Vectors**：Cortex Search 中使用任意自有 embedding 模型生成向量并存为 VECTOR 列的模式
- **Arctic Embed**：Snowflake 托管的 embedding 模型系列，arctic-embed-m-v1.5 为默认英文模型
- **Multi-Index Search Service**：在一个 Cortex Search 服务中对不同列分别建立 TEXT 或 VECTOR 索引（或两者兼有）的服务形态
- **scoring profile**：保存在 Cortex Search service 上的命名排序配置，供所有应用和 agent 复用
- **Auto-Suspend & Auto-Resume**：长时间无查询时自动挂起服务、下次查询自动恢复的机制
- **Request Logging**：将查询与延迟记录到 Snowflake event table 的功能
- **owner's rights**：服务以所有者权限运行，被授权者可访问其索引的全部数据
- **Interactive Search**：亚秒级混合检索，用于 RAG、Enterprise Search 等低延迟用例
- **Batch Search**：高吞吐离线批量匹配，用于实体解析、打标签、去重
- **Analytical Search**：用 SQL 对整个语料做聚合、列表等分析型查询
- **Federated Retrieval**：通过 Cortex Agent 让一个 agent 跨多个数据源检索
- **Cortex Knowledge Extensions**：通过 Snowflake Marketplace 获取的专有数据，可被 agent 在 Federated Retrieval 中使用
- **CORTEX_SEARCH_RETRIEVE**：在 SQL 中直接执行低延迟 Cortex Search 检索的函数 [?]
- **SEARCH_PREVIEW**：文档中用于测试和验证 Cortex Search 服务的 SQL 函数 [?]
- **Search Direct**：应用直接调用 Cortex Search 服务的部署模式
- **Agent + Search**：App 经 Cortex Agent 调用 Cortex Search 的经典 RAG 模式
- **Agent + Search + CoWork**：通过 CoWork 经 Cortex Agent 使用 Cortex Search 的零代码模式
- **CORTEX_SEARCH_BATCH**：用于 Batch Search 的表函数，通过 lateral join 将脏记录表与搜索服务匹配，返回每行的 top 匹配及分数
- **Fuzzy Matching at Scale**：Batch Search 的核心场景：对数百万杂乱记录做规模化模糊匹配与去重
- **Analytical Search（穷尽式搜索）**：用 SQL 计算回答 RAG 无法回答的聚合、列表、趋势分析类问题
- **Adaptive Depth**：按相关性（relevant/boundary/irrelevant）自适应截断的检索深度机制
- **AI filter**：SQL 中的 AI 函数，逐文档检查是否满足条件
- **AI extract**：SQL 中的 AI 函数，从文档中抽取日期、问题类型等字段
- **list F1**：一种评分指标，奖励找全所有正确结果且不引入错误结果
- **Multi-hop Reasoning**：需要多步推理才能回答的问题类型
- **Knowledge Extensions**：让提供方通过 marketplace 共享 search service 的机制，可引入授权的第三方内容。
- **Snowflake-managed MCP server**：Snowflake 托管的 MCP 服务器，把 search services 或整个 Cortex Agent 暴露给外部 agent。
- **Queryable / Searchable**：非结构化 pipeline 的两类输出：可查询（表、SQL）与可搜索（向量、索引、自然语言）。
- **Directory Table**：Snowflake 中维护外部 stage 文件清单的表，回答“有哪些文件”
- **External Stage**：指向 AWS S3 / Azure Blob / GCS 等外部存储的引用，文件可原地处理无需搬移
- **Snowflake Openflow**：基于 Apache NiFi 构建的 Snowflake 数据集成服务，含面向非结构化数据的托管连接器
- **AI_PARSE_DOCUMENT**：从原始文档提取文本和版面布局的 AI 函数
- **AI_TRANSCRIBE**：将音频录音转写为文本的 AI 函数
- **AI_COMPLETE**：通用多模态操作的 AI 函数
- **AI_EXTRACT**：提取预定义实体和属性的 AI 函数
- **AI_CLASSIFY**：在摄取时或管道中为文件分类打标签的 AI 函数
- **AI_EMBED / AI_MULTI-EMBED**：为图像、视频等生成向量嵌入的 AI 函数
- **Openflow Cortex Connector**：Openflow 中面向非结构化数据的连接器，可自动摄取、解析文件并构建 Cortex Search service 并同步权限
- **Connector Catalog**：Snowsight 中 Openflow UI 的连接器目录
- **NiFi canvas**：展示 connector 预构建处理步骤与逻辑的可视化画布
- **CREATE FROM STAGE**：从已有 stage 中的文件直接创建 Cortex Search 服务的路径，External Stage 支持原地（in-place）不复制
- **Cortex Search Service Wizard**：Snowsight UI 中引导创建 Cortex Search 服务的向导，可从 table/view 或 stage 选择数据源
- **Target Lag**：搜索服务检查并物化源数据更新的最大间隔时间
- **snowflake-arctic-embed-v1.5**：向导中可选的 Snowflake 嵌入模型
- **Analytical Search Layer**：在 Cortex Search 基础上用 AI Extract/Classify/Complete 生成结构化属性，供 agent 跨搜索与查询做分析推理的路径
- **evaluation（评估能力）**：Snowflake 内置能力，用配套评估数据集监控 Cortex Agent 的漂移与性能
- **groundedness（groundliness）**：评估指标之一，衡量答案是否有据可依、与事实依据一致的程度
- **Cortex Agents**：Snowflake 的 agent 能力，可对文档做自然语言问答与排障 [?]
- **AI Observability**：对 AI agent 运行活动的监控与追踪能力
- **Semantic view**：为 agent 提供结构化数据的语义层视图
- **LLM orchestrator**：负责规划并调用工具、编排 LLM 工作流的引擎，Cortex Agent 即基于此
- **Semantic View**：保存业务术语、同义词、表关系、指标维度等的业务数据蓝图文件（YAML 形式）
- **Vector Embedding**：把数据按含义映射到向量空间并进行聚类的表示方法
- **Chunking**：把文档切成小段（建议约 500 字符）以构建检索索引的过程
- **data_to_chart**：Cortex Agent 用于对 Snowflake 数据生成图表的 Charts 工具 [?]
- **Snowflake Managed MCP Server**：Snowflake 托管的 MCP 服务器，让外部 AI 应用（如 Claude、Cursor）调用 Snowflake 内的工具
- **Observe and Evaluation**：对 agent 活动进行 trace、成本记录和评估的观测工具
- **DATA_AGENT_RUN**：SNOWFLAKE.CORTEX.DATA_AGENT_RUN，用于运行 agent 的 SQL 方式
- **Cortex Agent user history view**：记录 Cortex Agent 使用历史的视图，用于查看每个提问的成本
- **Execute evaluation**：用于获取 agent 回答评估数据的 table function
- **CREATE AGENT**：在 schema 上创建 Cortex Agent 的 SQL 权限/语句，也可通过 Snowsight UI 或 REST API 创建
- **orchestration budget**：对 agent 运行设置的时间（秒）和 token 上限，防止失控
- **Custom Tool**：当内置工具不满足需求时，由用户编写 stored procedure 或 UDF 封装自定义逻辑并挂给 agent 的工具
- **RETAIL_ANALYTICS**：演示中为零售销售表创建的 Semantic View 名称
- **Verified Queries**：预先验证过的示例问题-SQL 对，放入语义视图帮助 Cortex Analyst 生成正确 SQL
- **Cortex Code CLI**：可用命令行完成建语义视图等操作的 Snowflake 工具 [?]
- **CoCo**：Snowflake 的 AI 助手，可自动发现 schema 并生成语义视图
- **Autopilot**：分步引导式设置语义视图的方式，无需手写 YAML
- **SPLIT_TEXT**：把文本按小节切分成 chunk 的函数
- **Answer Correctness**：评估指标，衡量 agent 回答是否正确
- **Tool Selection Accuracy**：评估指标，衡量 agent 是否选对了工具
- **SPLIT_TEXT_RECURSIVE_CHARACTER**：Snowflake Cortex 提供的递归字符切分函数，把文档切成约固定长度的片段
- **POLICY_CHUNKS**：演示中存放分块结果的表（AGENT_DEMO.DOCS.POLICY_CHUNKS）
- **Attributes**：Cortex Search Service 中可供 agent 过滤的列，无 attribute 则无法做检索过滤
- **tool_resources**：将 Cortex Search 服务连接到 agent 的配置，可指定 filterable columns 或固定 filter
- **RETAIL_ASSISTANT**：本演示中创建的 agent 名称，在 Agent Studio 中配置
- **Orchestration instructions**：定义 agent 如何推理任务、选择工具和排序动作的指令
- **retail_data**：指向 Semantic View AGENT_DEMO_RETAIL_ANALYTICS 的工具别名，处理结构化数据
- **policy_docs**：指向 Cortex Search 服务的工具别名，处理非结构化政策文档
- **STAGING / PRODUCTION 别名**：给 agent 版本打的标签，用于测试与发布隔离
- **ALTER AGENT ... COMMIT**：将当前草稿冻结为一个新 agent 版本的 SQL 命令
- **caller role**：agent 执行时使用的调用者角色，需显式授予模型、agent、工具、search service、warehouse 等权限
- **399504**：未授予模型访问权限时 agent 运行报的错误码
- **DATA_AGENT**：SQL 中执行 agent 的函数
- **AI_OBSERVABILITY_EVENTS**：记录 agent 每次回答中工具调用、耗时、token、成本的追踪事件数据 [?]
- **Thread**：一次完整的对话会话
- **Turn**：用户在对话中提出的一个问题及其处理过程
- **Trace**：一次请求中 agent 的完整执行记录
- **Span**：trace 内的单个步骤，如工具调用、思考、写响应等
- **CORTEX_AGENT_USAGE_HISTORY**：SNOWFLAKE.ACCOUNT_USAGE 下记录 agent 调用（token、credits、接口等）的用量视图
- **SNOWFLAKE_COWORK_USAGE_HISTORY**：记录通过 CoWork 调用 agent 的用量历史视图
- **interaction_interface**：metadata 中标识调用来源界面的字段（如 cowork、agent_admin_ui、sql_function）
- **Ground Truth**：评估用的问题集，每个问题附期望答案和期望使用的工具
- **GET_AI_OBSERVABILITY_EVENTS**：SNOWFLAKE_LOCAL 下的表函数，按数据库/agent 过滤获取 AI 观测事件，支持 record_id 下钻查询
- **AgentV2RequestResponseInfo**：观测事件中记录 agent 请求/响应信息的 span 类型，可按其 status code 筛选失败轮次
- **LLM judge**：由大语言模型充当评判者，对 agent 回答按指标打 0-1 分
- **RETAIL_ASSISTANT_EVAL_DS**：存放 10 个测试问题及 ground truth 的评估数据集表
- **Tool execution**：评估指标，检查工具调用时输入参数是否正确
- **Logical consistency**：评估指标，检查推理过程是否连贯一致
- **EXECUTE_AI_EVALUATION**：执行/查看 AI agent 评估的表函数
- **GET_AI_EVALUATION_DATA**：获取 AI 评估明细数据的表函数，可按题目和指标下钻评分
- **Snowflake Developer Guides**：Snowflake 官方开发者指南网站，包含数百个可跟随实践的演示与示例代码
- **Discover AI**：Snowflake 即将举办的活动 [?]
- **Srinivasan Kuppusamy**：下一位出场的讲者，昵称 Sreeny [?]
- **Srini**：Srinivasan Kuppusamy 的昵称，本场 Horizon Catalog 议题讲者
- **context engineering**：正在兴起的领域，研究如何为 agent/LLM 提供充足的业务上下文使其输出贴合企业事实
- **Context Silo**：上下文像数据孤岛、元数据孤岛一样分散在各处，难以被 agent 统一获取
- **Select Star**：Snowflake 收购的数据目录公司，自动化收集元数据并生成血缘、流行度、目录和 glossary 等上下文
- **Popularity**：基于资产被使用的人数和频率推导出的流行度指标
- **ERD**：实体关系图（Entity Relationship Diagram）
- **Horizon Iceberg REST Catalog**：Horizon Catalog 中提供的服务，支持外部管理的 Iceberg 表（public preview）
- **Active Context**：Horizon Context 产出的可供 AI、BI 和应用使用的活跃上下文（Lineage、Popularity、Semantic Views 等）
- **RBAC**：role-based access control，基于角色的访问控制
- **Enrich**：结合日志构建血缘、Popularity 和认证，增强采集到的元数据
- **Activate**：Horizon Catalog 第三阶段，确保正确的上下文被 agent 和用户实际使用
- **OpenLineage API**：用于推送式（push-model）外部血缘的开放接口
- **Metadata Connectors**：基于 Select Star 技术的原生元数据连接器，连接外部数据库、BI 平台和 ETL/ELT 工具
- **CERTIFICATION_STATUS**：对象认证状态标签，取值 CERTIFIED 或 DEPRECATED，作为信任信号
- **Popularity score**：基于数据使用频率和近期用户数计算的资产热度分
- **Semantic View Autopilot**：从 BI 工具或文件导入语义模型，自动在 Snowflake 中生成语义视图的功能
- **Semantic Studio**：手工构建 Semantic View 的工具
- **PII classification**：AI 自动建议的敏感数据分类标签
- **CoWork profiles**：把多个团队（如 finance、sales、marketing）的 agent 组合成一个 profile（如 Go to Market），CoWork 据此自动路由问题到正确的 agent
- **Hybrid search**：结合关键词搜索与语义（向量嵌入）搜索并按 Popularity 重排的混合搜索
- **Semantic search**：基于向量嵌入、按含义而非名称匹配的搜索
- **re-ranking**：搜索结果在最终呈现前用 LLM 重新排序的步骤
- **MASK_PI_STRING**：应用于 PII 列的掩码策略，非授权角色查询时返回掩码值而非明文
- **Data connections**：连接外部 Apache Iceberg catalog，无需复制数据即可发现和查询表
- **Metadata connections**：连接 BI 工具、数据库和数据管道以追踪端到端血缘的连接（PREVIEW）
- **Admin Insights**：Tableau Cloud 的管理洞察数据源，用于采集 view/workbook 使用数据
- **Lineage Unavailable**：血缘不可用状态，可能因无上下游血缘或血缘超过一年未保留
- **Generate descriptions**：用 Cortex AI 基于样本值和元数据自动生成列/表描述的功能
- **Steward**：负责审核、编辑并批准 AI 生成元数据的数据管理角色
- **Data quality rules**：可绑定到表等对象上的质量检查规则，含 Freshness、Volume 等维度
- **APPROVED_HIGH_RISK_COUNT**：自定义数据质量指标，统计获批的高风险贷款数量
- **Cortex Data Quality**：用 AI 自动生成数据质量检查的功能
- **column-level lineage**：列级数据血缘，可追溯到某列从源系统到目标资产的完整流转路径
- **MASK_PII_STRING**：FCT_LOAN_APPLICATIONS 上的掩码策略，对风险分析师以外的角色屏蔽 PII 字符串
- **verified queries**：经验证的示例问题与 SQL 对，可提升语义视图的问答质量
- **Snowflake Object Discovery**：CoWork 中的子 agent，底层调用 Horizon Catalog Search 发现相关数据对象
- **certified**：Enrich 阶段为可信数据打上的认证标签，agent 返回结果时会展示给用户
- **Iceberg REST Catalog**：一种开放规范，让多引擎以统一 REST API 访问 Iceberg 表元数据
- **Somen Swain**：Accenture Data and AI 高级经理、Snowflake Data Superhero，本场数据产品议题讲者
- **Data Superhero**：Snowflake 社区的荣誉头衔 [?]
- **Multimodal data products**：整合结构化、半结构化与非结构化数据的 AI 驱动数据产品
- **Patient 360**：病患 360 度视图，整合来自异构系统的多种模态病患数据
- **Hyper-Personalization**：超个性化，基于多模态数据理解“服务谁”的用例
- **The AI + Multimodal Flywheel**：AI 与多模态数据相互增强的飞轮：AI 让多模态数据可理解，多模态数据让 AI 更准确
- **Why Collaborate?**：幻灯片标题，论证 AI 时代智能通过协作扩展最快的七大理由
- **share**：Snowflake 的数据共享能力，用于把数据产品打包推送给下游协作者
- **medallion architecture**：按 bronze/silver/gold 层级逐步加工数据产品的数据架构模式
- **Onboard Multimodal Data**：构建多模态数据产品的第一步：接入或摄取多模态数据
- **Transform with AI**：第二步：用 AI 提取、富化并存储多模态数据
- **Enable AI Consumption**：第三步：为 AI 消费提供语义与上下文
- **Activate via Agents**：第四步：通过 agent 与编排激活数据
- **Share Securely**：第五步：安全共享数据产品与 agent
- **Data & AI Governance**：贯穿各环节的治理：安全、访问、成本与合规
- **FreshMart**：端到端演示用例：零售店多模态数据产品
- **Metro Flagship**：用例中的零售门店，假日周发生冷链故障
- **cold chain failure**：冷链故障，即冷藏温度失控导致商品变质
- **Components of Collaboration**：协作三要素：共享什么、与谁共享、共享应具备的特性
- **Supplier credit recoverable**：可从供应商处追回的赔偿金额
- **Snowflake CoWork**：Snowflake 平台的 agentic 应用控制台，支持自然语言交互获取洞察
- **FreshMart Store Ops Copilot**：演示中的门店运营助手界面，提供自动化与示例问题
- **STORE_OPS_SV**：FreshMart 门店运营语义视图，含 14 个指标和 SQL 生成规则，回答'发生了什么'
- **STORE_OPS_SEARCH**：对 28 条非结构化证据项的混合检索服务，回答'为什么'
- **Cortex Agent**：接收自然语言问题并跨源系统汇总给出答案的 agent
- **cold-chain SOP**：冷链标准作业程序，要求员工拒收 4°C 以上的乳制品交付
- **On-shelf availability**：在架率，货架上有货时间占比，目标为 97.5%
- **AI SQL function**：Snowflake 内置的 AI 函数（如 AI_PARSE_DOCUMENT、AI_CLASSIFY 等），用 SQL 对多模态数据做解析、分类、提取和情感分析等转换
- **MM_STAGE**：演示中用于接入多模态原始文件的内部 stage（SSE + directory）
- **DEMO_DB.DEMO_SCHEMA**：演示中承载全部多模态数据产品对象的统一治理 schema
- **FRESHMART_STORE_OPS_DP**：演示中最终通过 SHARE 共享的数据产品名（含 agent + 语义视图 + search + UDF + 6 张表）
- **AI_TRANSLATE**：用于翻译（如西班牙语通话转写文本）的 Cortex AI 函数
- **AI_MODEL / AI_AT**：存储每条 AI 输出所用模型与时间戳的元数据字段，保证可审计
- **StoreOpsAnalyst**：Cortex Agent 中通过 Semantic View 提供指标的组件
- **StoreOpsSearch**：Cortex Agent 中通过 Cortex Search 提供证据的组件
- **EstimateLostSales**：用于估算销售损失的安全 SQL UDF
- **zero-copy share**：不复制数据的实时受治理共享方式
- **SNOWFLAKE_SSE**：Snowflake 托管的服务端加密方式，用于加密 stage 中的文件
- **TO_FILE()**：将文件封装为 Snowflake FILE 数据类型的函数
- **FL_GET_CONTENT_TYPE / FL_GET_SIZE**：从 FILE 列中读取内容类型和文件大小的函数
- **MULTIMODAL_FILES**：以 FILE 类型行存储非结构化文件（音频、文档、图像）并带元数据的演示表
- **Store 104 Riverside**：演示中感恩节周冷柜故障导致业绩未达标的问题门店
- **DOC_INSIGHTS**：PDF 解析输出表，含合同等文档洞察
- **SHELF_AUDIT**：货架图像经 AI_COMPLETE vision 审计后的输出表
- **CCTV_INSIGHTS**：CCTV 视频经 AI_COMPLETE 分析后的输出表
- **CALL_TRANSCRIPTS**：客服通话经转写、翻译、脱敏后的受限访问转录表
- **CALL_INSIGHTS**：基于通话转录进一步分析（情感、分类）的输出表
- **AI_REDACT**：对文本中敏感信息做脱敏的 AI SQL 函数
- **AI_SENTIMENT**：对文本做情感分析的 AI SQL 函数
- **AI_FILTER**：按条件过滤内容的 AI SQL 函数
- **REVIEWS_ENRICHED**：客户评论经翻译与情感、分类富化后的输出表
- **COLD_CHAIN_DAILY**：IoT JSON 用 FLATTEN 展平得到的冷链日度数据表
- **STORE_OPS_AGENT**：FreshMart Store Ops Copilot 的 agent 名称，编排 auto，含 3 个工具
- **ESTIMATE_LOST_SALES**：安全的 SQL UDF，按门店、品类和日期区间估算销售损失
- **Agent readiness**：Agent Studio 中的就绪度指标，显示完成推荐设置步骤的进度（本例 57%，4 of 7）
- **agentic data product**：打包了 agent 及其依赖对象（语义视图、搜索服务、UDF、表）的可共享数据产品
- **context window**：模型单次可处理的上下文长度，对应一定数量的 token
- **data steward**：负责审批数据业务含义的数据管理角色，将可在 Horizon 中批准业务定义 [?]
- **Apache Iceberg**：开放表格式，与 Horizon Catalog 配合支持跨引擎的开放数据与统一治理 [?]
- **Frontier Models Are Table Stakes**：前沿 AI 模型已人手可得，不再是差异化因素
- **Cloudflare R2**：Cloudflare 提供的对象存储，不收取 egress 费用
- **The AI-Ready Platform**：AI 平台四大支柱：Data、Context、Cost Management、Governance，统一包裹在 Trust 之下
- **Row Access Policy**：行级访问控制策略，按用户/角色限制可见数据行
- **Dynamic Masking**：动态数据掩码，按权限对敏感数据实时脱敏
- **egress**：数据出网流量，即数据离开存储/云平台产生的传输费用
- **data sovereignty**：法规要求数据必须存放在特定地理区域内
- **Auto-Fulfillment**：Snowflake Listing 的自动履约机制，将数据复制到消费区域
- **Replication Groups**：跨区域手动复制数据的账号级机制
- **S3COMPAT**：S3-compatible 存储（如 Cloudflare R2）集成，用于消除跨云复制
- **Horizon IRC**：Horizon Catalog 中实现跨引擎/跨存储统一治理查询的组件
- **ICEBERG_REST**：Snowflake 连接各区域 R2 catalog 的 Iceberg REST 协议接口 [?]
- **Zero Copy, Zero Egress Tax**：新架构口号：不做数据副本且无出网费用
- **R2 Data Catalog**：Cloudflare R2 自带的 Iceberg REST catalog，可供 Horizon Catalog 直接对接
- **DuckDB Writer**：各区域本地运行的轻量写入器，直接向本地 R2 Data Catalog 提交 Iceberg v2 表
- **au-demo / eu-demo / us-demo**：三个区域各自的 R2 bucket 与 Data Catalog 名称，分别位于 Oceania、Western Europe、North America
- **r2_catalog_secret**：DuckDB 中创建的 Iceberg secret，用 R2 API token 认证 R2 catalog
- **01_seed_au.sql**：澳大利亚区域 writer 的 DuckDB 脚本，用于向 au-demo 写入 Iceberg 表
- **edge_events**：脚本中创建的边缘事件模拟表，包含事件类型与延迟等字段
- **seed_r2_with_duckdb.sh**：用 DuckDB 为三个地区批量写入种子数据到 R2 的 shell 脚本
- **r2_au_vol / r2_us_vol / r2_eu_vol**：指向三个地区 R2 存储的 Storage Volumes，通过 S3COMPAT 访问
- **Catalog-Linked Database**：Snowflake 中关联到外部 catalog（如 R2 Data Catalog）的数据库
- **Global Consumption**：统一后数据的消费层，包括 Unified View、Snowflake SQL & AI 和本地 DuckDB（Arrow）
- **External Volume**：让 Snowflake 与外部对象存储（如 Cloudflare R2）通信的对象，经 S3COMPAT 配置
- **03_snowflake_horizon_setup.sql**：GitHub 仓库中的脚本，创建 external volumes、catalog integrations、策略和统一 secure view
- **au_edge_lakehouse / us_edge_lakehouse / **：三个地区的 catalog-linked databases
- **r2_au_catalog_int**：连接 R2 Data Catalog 的区域 Iceberg REST catalog integration
- **global_edge_lakehouse**：存放全局视图与治理策略（行访问、掩码）的 Snowflake 数据库
- **regional_isolation_policy**：按角色和行区域列控制可见行的行访问策略
- **email_pii_mask**：对邮箱等 PII 字段做掩码的 masking policy
- **catalog_case_sensitivity**：catalog-linked database 的大小写敏感设置，本例设为 case_insensitive
- **setup_snowflake_horizon.sh**：按顺序执行 Horizon Catalog 配置 SQL 的 shell 脚本
- **query_horizon_arrow_duckdb.py**：用 DuckDB 通过 Arrow 接口查询 Snowflake 中 Horizon Catalog 数据的演示脚本
- **04_snowflake_roles_and_grants.sql**：创建演示所需角色与授权的 SQL 脚本
- **PII_ADMIN**：可查看所有区域完整邮箱（含 PII）的角色
- **GLOBAL_EXEC**：通过 global 视图可看全部行但邮箱被掩码的角色
- **Secure View**：把三个区域治理后的表统一起来的安全视图，屏蔽基表直接访问
- **Location Hints**：R2 的 best-effort 数据放置提示，仅优化延迟，不保证驻留
- **Jurisdictions**：R2 的强制管辖区域设置，保证物理存储与处理边界的合规隔离
- **MinIO**：可自托管于自有硬件的 S3 兼容对象存储
- **snowflake-connector-python**：Python 连接器，本演示中用它从 Secure View 流式读取 Arrow batch 给 DuckDB
- **github.com/krishbox/ollo**：本次演示代码与幻灯片的 GitHub 仓库，路径 snowflake/storage/
- **Terraform**：基础设施即代码工具，讲者建议用于向 Horizon Catalog 推送策略变更以保持同步
- **PR**：Pull Request，代码托管平台上的代码合并请求
- **level 200**：技术会议常用难度分级，指中级（intermediate）内容
- **Feature Store**：用于创建和管理机器学习特征的平台功能
- **experiments**：用于跟踪和比较模型实验的工具
- **Model Registry**：用于集中管理模型的生命周期组件
- **ML Observability**：Snowflake 中用于监控生产环境机器学习模型的功能
- **vhol-mlops-feature-store**：本次 lab 的 Snowsight 工作区名称
- **fraud_feature_store_ml.ipynb**：本次 lab 从头到尾使用的一个笔记本文件
- **Entity**：Feature Store 中定义特征所属对象的实体概念 [?]
- **DataOps.live**：用于交付 Snowflake hands-on labs 的注册与账户管理平台
- **From Features to a Monitored Model**：本 lab 的名称，指从特征构建到模型监控的完整流程
- **ACCOUNTADMIN**：Snowflake 的账户管理员角色，看不到工作空间时需切换到该角色
- **MLOps**：Machine Learning Operations，让机器学习在生产环境中可重复、可治理、可扩展的工程实践
- **continuous release**：持续发布，模型新版本持续测试、批准并部署上线的自动化流程
- **task graph**：Snowflake 中用于编排任务的结构，成熟后可自动执行训练与发布步骤
- **dying in silence**：模型训练上线后无人维护、悄然失效的现象
- **drift**：底层数据随时间变化导致模型性能漂移
- **experimentation**：ML 中通过调整参数和数据集反复试验以找到最佳模型的过程，是软件开发中不存在的概念
- **explainability**：解释模型如何做出预测的能力
- **feature engineering**：决定模型需要哪些特征以及如何从原始数据推导它们的工作
- **point-in-time correctness**：保证训练和打分时读到的是对应时间点的正确特征值，避免数据泄漏
- **Snowflake Machine Learning Platform**：Snowflake 提供的端到端 ML 能力平台
- **Managed refresh**：Feature Store 托管的特征刷新机制，随新数据到达自动保持特征最新
- **training/serving skew**：训练时与预测时特征逻辑不一致导致的模型问题
- **One versioned definition**：特征在中心位置只定义一次并版本化，供所有团队复用
- **PRODUCTION alias**：给当前生产模型版本打的稳定标签，下游应用通过它调用模型，切换版本只需移动标签
- **Feature View**：Feature Store 中定义和管理特征的视图对象
- **FRAUD_OFS_DEMO_DB**：本次 lab 使用的工作数据库，包含 feature store、ML pipeline 等 schema
- **CUSTOMER_PROFILES**：客户画像表，约 2000 行，含账户时长、信用评分等属性及观察时间戳
- **TRANSACTIONS**：交易表，记录客户在某个时间点的交易及商户类别，带 TRANSACTION_TS 时间戳
- **holdout**：保留的最后一周（11 月 30 日起）交易数据，用于最终预测验证
- **XGBoost / scikit-learn**：notebook 默认 runtime 中可用的 Python 机器学习库
- **workspace**：Snowflake 原生的代码库存放位置，类似 GitHub/Git，默认为 My workspace
- **idle timeout**：notebook runtime 的空闲超时时间，到期后自动关闭，可随时重启
- **FSDemo Warehouse**：本 lab 使用的 Snowflake warehouse
- **USER_SERVICE_1**：notebook 连接 runtime 时的默认服务名
- **FS_DEMO_WH**：lab 中会话使用的 warehouse
- **snowflake-ml-python**：Snowflake 的 ML Python 包，lab 中使用 2.10.0 版本
- **IS_FRAUD**：TRANSACTIONS 表中标记交易是否欺诈的标签列
- **SOURCE_DATA**：存放 lab 原始数据集的 schema，含 CUSTOMER_PROFILES 和 TRANSACTIONS 两张表
- **FEATURE_STORE schema**：数据库中存放特征定义、pipeline 和 dataset 的 schema，由 Snowflake 通过接口管理，一般不手工干预
- **refresh_freq**：Feature view 的刷新频率参数，指定后 Snowflake 将其作为 dynamic table 自动保持最新
- **attach_feature_desc**：为 feature view 中的每个特征附加描述信息的功能，便于他人在 Snowsight 搜索理解
- **time-windowed aggregation**：按时间窗口滚动计算的聚合指标（如过去 24 小时消费额），用于刻画行为变化。
- **Current Lag**：当前数据落后源表的时长
- **Maximum Lag**：历史最大延迟，本例为 1h 27m 1s
- **tiles**：Feature Store 按固定间隔预计算部分结果的分块单元
- **feature_granularity**：设定 tile 大小的参数，如 "1h"
- **offset**：把时间窗口向过去平移的参数，如 SPEND_PREV_7D
- **SPEND_PREV_7D**：当前 7 天之前的 7 天消费额特征，用于本周与上周对比
- **online serving**：将特征以低延迟方式提供给在线推理服务的能力
- **CUSTOMER_TXN_WINDOWS**：包含 24 小时和 7 天交易窗口聚合特征的时间窗口 feature view
- **AI & ML » Features**：Snowsight 中浏览 feature view 及其特征和描述的界面
- **Spine**：定义训练数据集每行一实体事件（如每笔交易）的骨架表，含键、时间戳与标签，用于按时间点拼接特征
- **generate_dataset**：按 spine 时间戳拼接 feature view 生成不可变、带版本训练数据集的 Feature Store 函数
- **IS_RISKY_MERCHANT**：spine 中描述交易本身的字段之一
- **model_features**：定义模型输入特征列表的函数，训练与评分共用，特征为 decimal，空窗口填 0
- **spine(period)**：从 SOURCE_DATA 返回指定周期内每笔交易一行的函数，作为特征挂接的骨架
- **FRAUD_TRAINING_DATA**：由 generate_dataset 生成的带版本训练数据集，含特征与 IS_FRAUD 标签
- **ASOF JOIN**：Snowflake 基于时间的 join 能力，用于把 spine 与不同时间点的特征按最近时点关联
- **ExperimentTracking**：Snowflake ML 的实验跟踪对象，把参数、指标和模型记录为 run
- **SnowflakeXgboostCallback**：训练 XGBoost 时自动把实验指标写回 experiment 的回调
- **FRAUD_DETECTION**：本 demo 中设定的 experiment 名称
- **Compare（Experiments）**：实验页面中并排比较多个 run 的指标图表的视图
- **alias**：模型版本的可命名引用，用于模型晋升（如 LAST、PRODUCTION）
- **model promotion**：把选定模型版本推向生产环境的过程
- **SHAP values**：每个特征对单次预测的 push 值，说明其把预测推高或拉低的幅度
- **average precision**：二分类模型评估指标，此处作为自动晋升的择优标准
- **beeswarm plot**：SHAP 提供的可视化图，每点代表一个样本，位置为 SHAP 值、颜色为特征值，特征按重要性排序
- **load_feature_views_from_dataset**：根据 Dataset 记录加载构建它的确切 feature view 版本的函数
- **retrieve_feature_values**：以新数据为 spine 进行 point-in-time join 取回特征值的函数
- **FRAUD_BASELINE**：用生产模型对 test split 评分的结果表
- **FRAUD_SCORES**：对 holdout 周数据评分的结果表（带标签）
- **predict_proba**：模型函数，输出 PROB_LEGIT 和 PROB_FRAUD 两个概率
- **secure object**：Snowflake 中的安全对象，可施加 RBAC 等治理控制，模型也属于此类对象
- **ML Lineage**：自动记录源表、feature views、数据集与模型之间上下游链接的血缘能力
- **GET_LINEAGE**：Snowflake 函数，从指定模型按步数向上游遍历血缘链接
- **Model Monitor**：附加在模型上的监控对象，将模型打分数据与基线对比，按特征和预测报告 drift
- **statistical monitoring**：对模型输入或输出数据做统计分布监控
- **performance drift monitoring**：监控模型性能随时间的退化
- **MODEL_MONITOR_DRIFT_METRIC**：Model Monitor 提供的表函数，按列按天返回相对基线的漂移值
- **AUCPR**：Area Under the Precision-Recall Curve，衡量分类模型质量的指标
- **Data and AI Fast Track**：Snowflake 的 1 小时基础级直播系列，提升数据与 AI 素养
