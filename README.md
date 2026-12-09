# Snowflake Dev Days Notes

Snowflake Dev Days 2026（APAC 场，2026-12-07 至 12-09）直播的学习笔记。直播是英文，笔记用中文整理。每天 10:00 开始（北京时间），每场约 45 分钟；官网议程见 <https://www.snowflake.com/dev-days-apac-china/#agenda>。级别：L100 入门 · L200 中级（含 demo 的技术最佳实践）· L300 Advanced（深度技术）。

## 直播链接

每天只有一路 YouTube 直播，当天 7 场在同一路里连播；开播前打开是排期页，开播后同一地址就是直播，结束后是回放。这三路直播是「不公开列出」的，频道页和搜索里搜不到，只能通过链接访问。

| Day | YouTube 直播 |
|---|---|
| Day 1 · 12/7 周一 · 数据资产现代化 | <https://youtube.com/live/msyDvZUYtxA> |
| Day 2 · 12/8 周二 · 让数据实现 AI 就绪 | <https://youtube.com/live/SEtvVtmC9rs> |
| Day 3 · 12/9 周三 · 构建并使用 AI 智能体 | <https://youtube.com/live/Je3JeVtKfhY> |

## 三天主线

| Day | 主题 | 笔记 | 一句话 |
|---|---|---|---|
| 12/7 周一 | 数据资产现代化 | [Day 1 精炼版](Day1-精炼版-核心内容.md) | 打地基：Hybrid Tables → Iceberg 多引擎互操作 → Horizon Catalog → App Runtime |
| 12/8 周二 | 让数据实现 AI 就绪 | [Day 2 精炼版](Day2-精炼版-核心内容.md) | 让数据能被 AI 用：dbt + Semantic Views、Cortex Search、Cortex Agents、多模态数据产品 |
| 12/9 周三 | 构建并使用 AI 智能体 | [Day 3 精炼版](Day3-精炼版-核心内容.md) | 在数据上跑智能体：托管 MCP、CoCo、CoWork、Agentic ML、Interactive Analytics |

三天是递进的：Day 1 数据底座 → Day 2 让数据 AI-ready → Day 3 在上面跑智能体。

## Day 1（2026-12-07，周一）：数据资产现代化

| 时间 | 级别 | Session | 要点 | 笔记（精炼版 · 总结稿 · 流水稿对应主题） |
|---|---|---|---|---|
| 10:00 | L100 | **Opening Keynote: What's New. What's Next** | 从原型到生产；用 Cortex / Snowpark / Streamlit / Snowflake Intelligence 构建受治理的 AI 应用与智能体；治理 · 性能 · 成本三者兼顾 | [精炼版](Day1-精炼版-核心内容.md#session-1) · 流水稿 [t1](流水稿/Day1-流水稿-详细笔记.md#topic-1) |
| 11:00 | L200 | 深入解析 Hybrid Tables（混合表） | 关键任务级性能与可靠性；与 Snowflake DB 原生集成；最新更新让事务型负载性能提升 10 倍 | [精炼版](Day1-精炼版-核心内容.md#session-2) · 流水稿 [t2](流水稿/Day1-流水稿-详细笔记.md#topic-2) |
| 11:45 | L200 | 在统一受治理的数据副本上构建多引擎技术栈 | Iceberg v3；Snowflake Storage for Apache Iceberg（免管 bucket）；Horizon Catalog 跨引擎行列级访问控制；Snowflake 内外共享开放数据 | [精炼版](Day1-精炼版-核心内容.md#session-3) · 流水稿 [t3](流水稿/Day1-流水稿-详细笔记.md#topic-3) |
| 12:30 | L200 | 更低 TCO 的湖仓优化 | 目录 / 存储 / compaction / 安全交给 Snowflake；从「即时连接」到「零运维」；通过 IRC（Iceberg REST Catalog）保持完全开放 | [精炼版](Day1-精炼版-核心内容.md#session-4) · 流水稿 [t4](流水稿/Day1-流水稿-详细笔记.md#topic-4) |
| 13:15 | L100 | Business Ontology 与 AI 上下文 | Horizon Catalog 中建模业务术语 / 指标 / 实体；链接语义视图；Cortex Code 创建或导入；Snowsight 术语表与图谱 | [精炼版](Day1-精炼版-核心内容.md#session-5) · 流水稿 [t5](流水稿/Day1-流水稿-详细笔记.md#topic-5) |
| 14:00 | L200 | 用 Snowflake App Runtime 构建全栈应用 | 三类场景（数据探索 / 审批流工作流 / Cortex Agents + MCP 的 AI 应用）；describe → build → deploy → iterate；`app.yml`；固定 URL + 原地升级 | [精炼版](Day1-精炼版-核心内容.md#session-6) · 流水稿 [t6](流水稿/Day1-流水稿-详细笔记.md#topic-6) |
| 15:00 | L300 | Truly Open, Interoperable Lakehouse | Horizon Catalog + Apache Polaris；IRC 跨引擎安全读写；Spark / Trino 上的行列级策略；无厂商锁定 | [精炼版](Day1-精炼版-核心内容.md#session-7) · 流水稿 [t7](流水稿/Day1-流水稿-详细笔记.md#topic-7) |

视频时长约 6 小时 08 分。

| 文件 | 类型 | 内容 |
| --- | --- | --- |
| `Day1-精炼版-核心内容.md` | **精炼版** | 按场次提炼核心观点：主旨、对比表、关键数字、选型建议、Q&A；另有全天核心结论、与官方议程的核对、关键数字速查、术语表、按角色的行动清单；配 27 张截图 |
| `流水稿/Day1-流水稿-详细笔记.md` | **流水稿** | 按主题分节，保留讲到的全部要点（564 条），每条带时间戳，可点击跳到视频对应位置；配 86 张截图 |

## Day 2（2026-12-08，周二）：让数据实现 AI 就绪

| 时间 | 级别 | Session | 要点 | 笔记（精炼版 · 总结稿 · 流水稿对应主题） |
|---|---|---|---|---|
| 10:00 | L200 | 面向 AI 的数据工程：dbt + Semantic Views + CoCo | dbt 里 SQL + Python DataFrame；Open Semantic Initiative（OSI）；语义视图生命周期；CoCo 现场加速 dbt 开发；Snowflake CLI 部署 | [精炼版](Day2-精炼版-核心内容.md#session-1) · [总结稿](总结稿/Day2-总结稿-核心内容.md#session-1) · 流水稿 [t1](流水稿/Day2-流水稿-详细笔记.md#topic-1) |
| 10:45 | L200 | Snowflake 搜索技术栈：非结构化数据 | Openflow + AI enrichment + Cortex Search 端到端管道；四种模式：交互式 RAG / 批量匹配 / 穷尽式分析 / 联邦检索；十亿级索引 | [精炼版](Day2-精炼版-核心内容.md#session-2) · [总结稿](总结稿/Day2-总结稿-核心内容.md#session-2) · 流水稿 [t2](流水稿/Day2-流水稿-详细笔记.md#topic-2) |
| 11:30 | L200 | 构建 AI 智能体、Grounding 与评估 | Cortex Agents = Cortex Analyst（结构化）+ Cortex Search（文档）；生产级 RAG：分块 / 来源引用；可观测性与内置评估 | [精炼版](Day2-精炼版-核心内容.md#session-3) · [总结稿](总结稿/Day2-总结稿-核心内容.md#session-3) · 流水稿 [t3](流水稿/Day2-流水稿-详细笔记.md#topic-3) [t4](流水稿/Day2-流水稿-详细笔记.md#topic-4) [t5](流水稿/Day2-流水稿-详细笔记.md#topic-5) [t6](流水稿/Day2-流水稿-详细笔记.md#topic-6) [t7](流水稿/Day2-流水稿-详细笔记.md#topic-7) [t8](流水稿/Day2-流水稿-详细笔记.md#topic-8) |
| 12:15 | L200 | Horizon Catalog：数据发掘与语义上下文 | 什么是「AI 就绪型数据」；quality-aware 上下文喂给智能体；外部数据编目、血缘、自动文档与语义建模 | [精炼版](Day2-精炼版-核心内容.md#session-4) · [总结稿](总结稿/Day2-总结稿-核心内容.md#session-4) · 流水稿 [t9](流水稿/Day2-流水稿-详细笔记.md#topic-9) |
| 13:00 | L200 | 构建与共享 AI 驱动的多模态数据产品 | catalog-linked database + 开放表格式；打包语义视图 / Cortex Search / 托管 MCP；安全共享 | [精炼版](Day2-精炼版-核心内容.md#session-5) · [总结稿](总结稿/Day2-总结稿-核心内容.md#session-5) · 流水稿 [t10](流水稿/Day2-流水稿-详细笔记.md#topic-10) |
| 13:45 | L200 | 你的数据，你的规则：Horizon 将 Iceberg 引入任意存储 | 官网未给简介，现场记 | [精炼版](Day2-精炼版-核心内容.md#session-6) · [总结稿](总结稿/Day2-总结稿-核心内容.md#session-6) · 流水稿 [t11](流水稿/Day2-流水稿-详细笔记.md#topic-11) |
| 14:30 | L200 | 🧪 VHOL：Online Feature Store | 动手实验：基于 key 的低延迟特征检索，端到端实时 ML 推理工作流 | [精炼版](Day2-精炼版-核心内容.md#session-7) · [总结稿](总结稿/Day2-总结稿-核心内容.md#session-7) · 流水稿 [t12](流水稿/Day2-流水稿-详细笔记.md#topic-12) |

视频时长约 5 小时 39 分；直播中途断开过一次（约 1:49–1:52 缺失），文档按合并后的内容整理。

| 文件 | 类型 | 内容 |
| --- | --- | --- |
| `Day2-精炼版-核心内容.md` | **精炼版** | 按官方场次整理：讲者主张、核心痛点、技术方案、避坑与反直觉；另有全天核心结论、各场一句话总结、术语表；配 11 张架构图 / 流程图截图，每张都经视觉模型核对与文字吻合 |
| `总结稿/Day2-总结稿-核心内容.md` | **总结稿** | 由实时转写自动提炼：每场 2–4 个观点小节、对比表、Q&A；另有全天核心结论、与官方议程的核对、关键数字、术语表、Q&A 汇总、按角色的行动清单；配 22 张截图 |
| `流水稿/Day2-流水稿-详细笔记.md` | **流水稿** | 按主题分节，保留讲到的全部要点（959 条），每条带时间戳，可点击跳到视频对应位置；配 154 张截图 |

## Day 3（2026-12-09，周三）：构建并使用 AI 智能体

| 时间 | 级别 | Session | 要点 | 笔记（精炼版 · 总结稿 · 流水稿对应主题） |
|---|---|---|---|---|
| 10:00 | L200 | Snowflake 托管 MCP 设置与集成最佳实践 | 服务器搭建、安全认证、工具集成、外部客户端连接；真实部署经验 | [精炼版](Day3-精炼版-核心内容.md#session-1) · 流水稿 [t1](流水稿/Day3-流水稿-详细笔记.md#topic-1) [t2](流水稿/Day3-流水稿-详细笔记.md#topic-2) [t3](流水稿/Day3-流水稿-详细笔记.md#topic-3) [t4](流水稿/Day3-流水稿-详细笔记.md#topic-4) [t5](流水稿/Day3-流水稿-详细笔记.md#topic-5) [t6](流水稿/Day3-流水稿-详细笔记.md#topic-6) |
| 10:45 | L200 | 借助 AI 编码智能体实现传统数据管道现代化 | SnowConvert + Cortex Code；批处理 → Dynamic Tables（Iceberg）；S3 / Azure Blob；质量 / 掩码 / 语义视图；最小权限 + 人工审查 + 审计 | [精炼版](Day3-精炼版-核心内容.md#session-2) · 流水稿 [t7](流水稿/Day3-流水稿-详细笔记.md#topic-7) [t8](流水稿/Day3-流水稿-详细笔记.md#topic-8) |
| 11:30 | L200 | 极速构建与部署应用 | Snowflake Apps 新增原生 React 支持；一句 prompt → 生产就绪应用；客户案例 | [精炼版](Day3-精炼版-核心内容.md#session-3) · 流水稿 [t9](流水稿/Day3-流水稿-详细笔记.md#topic-9) [t10](流水稿/Day3-流水稿-详细笔记.md#topic-10) |
| 12:15 | L200 | Agentic Enterprise：Snowflake AI 如何重塑工作方式 | 每人一个 work agent；CoCo 构建智能体 / CoWork 使用智能体；受治理、model-agnostic | [精炼版](Day3-精炼版-核心内容.md#session-4) · 流水稿 [t11](流水稿/Day3-流水稿-详细笔记.md#topic-11) [t12](流水稿/Day3-流水稿-详细笔记.md#topic-12) [t13](流水稿/Day3-流水稿-详细笔记.md#topic-13) |
| 13:00 | L200 | Agentic ML 实战：用 CoCo 训练 / 部署 / 监控模型 | Feature Store → Model Registry → Snowpark Container Services GPU 端点 → ML Jobs；对话驱动 MLOps | [精炼版](Day3-精炼版-核心内容.md#session-5) · 流水稿 [t14](流水稿/Day3-流水稿-详细笔记.md#topic-14) |
| 13:45 | L200 | 数仓能否每分钟同时服务 1,000 名用户与智能体？ | Interactive Analytics：interactive tables vs interactive warehouses 同负载对比 | [精炼版](Day3-精炼版-核心内容.md#session-6) · 流水稿 [t15](流水稿/Day3-流水稿-详细笔记.md#topic-15) |
| 14:30 | L200 | 🧪 VHOL：Postgres Data Mirroring | 动手实验：零 ETL 实时复制；insert / update / delete / schema 变更同步；`$live` 视图；`$changes` 变更流 | [精炼版](Day3-精炼版-核心内容.md#session-7) · 流水稿 [t16](流水稿/Day3-流水稿-详细笔记.md#topic-16) |

视频时长约 5 小时 22 分（转写从 0:08:49 到 5:25:36）。

| 文件 | 类型 | 内容 |
| --- | --- | --- |
| `Day3-精炼版-核心内容.md` | **精炼版** | 按官方场次整理：讲者主张、核心痛点、技术方案、避坑与反直觉；另有全天核心结论、各场一句话总结、术语表；配 9 张架构图 / 流程图截图，每张都经视觉模型核对与文字吻合 |
| `流水稿/Day3-流水稿-详细笔记.md` | **流水稿** | 按主题分节，保留讲到的全部要点（940 条），每条带时间戳，可点击跳到视频对应位置；配 200 张截图 |

## 说明

- 想快速了解讲了什么、要做什么决策，看精炼版；想查某个具体说法是几点讲的、原话怎么说的，查流水稿。
- 每天场次表最后一列是跳转链接：精炼版和总结稿按官方场次分节，直接跳到对应小节；流水稿按主题分节，列的是覆盖这场讲话的主题编号（t5、t6 这类），点编号即可跳到该主题。
- 目录：精炼版放在根目录；`总结稿/`、`流水稿/` 各放一类文档，截图在各自的 `images/<Day N>/` 下。
- 所有文档只保留技术内容：主持人的开场和串场、参会须知（字幕、投票、Q&A 怎么用）、证书和免费资源、讲者头衔和自我介绍、致谢和下一场预告，以及这些环节的截图，都已去掉。
- 内容由实时语音转写整理而成，个别产品名和数字可能有误。精炼版用 ⚠️ 标出存疑处；流水稿里对应原稿的 [?]。
- 截图取自 Snowflake 官方 YouTube 直播，版权归 Snowflake 所有，这里只作为个人学习笔记，请勿用于其他用途。
- 生成方式：Chrome 扩展加本地脚本实时采集转写和关键画面，再整理成文档。
