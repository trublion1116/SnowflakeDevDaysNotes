---
title: Snowflake Dev Days - 8 December
source: https://youtu.be/SEtvVtmC9rs
date: 2026-12-08
---

# Snowflake Dev Days - 8 December · 核心内容整理

> 来源：https://www.youtube.com/live/SEtvVtmC9rs（时长 5:39:01）。本文由实时转写整理，要点前的时间可以点击跳到视频对应位置。
> 主题：Snowflake AI 数据云技术分享：从数据工程、语义层、搜索与智能体构建到多模态数据产品、开放目录治理与 ML 实操的全栈实践。共 7 个环节。
> 环节名称、级别和官方要点取自官方议程；「视频时间」是它在录像里的实际位置。
> 说明：转写是语音识别结果，个别产品名和数字可能有误，存疑处用「⚠️」标出，完整细节见 notes.md。

<a id="session-1"></a>

## 1. 面向 AI 的数据工程：dbt 项目、语义视图（Semantic Views）与 Snowflake CoCo（15:58 – 1:01:42）

> 官方议程要点：dbt 里 SQL + Python DataFrame；开放语义倡议 Open Semantic Initiative（OSI）；语义视图生命周期管理；CoCo 现场加速 dbt 开发；Snowflake CLI 自动化部署

这一场回答如何为 AI agent 供给可信数据：讲者主张 AI 并未改变数据工程的 ingest/transform/deliver 流程，只是提高了交付要求，解法是把 dbt、Semantic Views、DCM 与 Cortex Code 放在同一平台上统一治理。

### Medallion 是迷思，现代化由平台能力定义

- 所谓必须建 bronze/silver/gold 的 Medallion 架构只是换了名字的 data zones，不是真正架构。
- 其 gold 层只放业务聚合，违反 Kimball 原则，缺少下钻所需的细粒度数据。
- Snowflake 参考架构以 Horizon Catalog 为中心，承担互操作、上下文与治理三职。
- Spark、Trino 等引擎可经 Iceberg REST 读写 Snowflake 托管的 Iceberg 表，治理策略依然生效。
- 治理定义一次即处处生效，无论 SQL、agent 还是外部引擎访问。

![Both SQL and Python Models](images/Day2/f063.jpg)
*[26:44](https://youtu.be/SEtvVtmC9rs?t=1604) dbt 同一 pipeline 中可混用 SQL Model 与 Python DataFrame Model*

### dbt 是 Snowflake 数据工程的标准，SQL 与 Python 可混用

- dbt 本质是 materialization engine，你只写业务逻辑，目标状态由 SQL 或 Python 声明。
- Python model 经 Snowpark 原生在 Snowflake 内执行，SQL 不够用时可调用 Python 库。
- demo：仅运行 4 个 Python 脚本即建出 4 张表和 1 个 Semantic View，build 成功。

### Semantic Views 让人与 agent 用同一定义

- 过去 36 年语义层都锁在 BI 工具内，Semantic Views 把它移到平台，所有工具共享。
- OSI 已成为 Apache Ossie 孵化项目，是交换格式而非引擎，避免 vendor lock-in。
- 指标改动即生产变更，应入 Git 并经 DCM Projects 的 plan/deploy 审阅后跨环境推广。
- Cortex Sense（private preview）自动从数据使用方式补齐业务上下文，开箱即用。
- 内部基准：CoCo/CoWork 加上 Cortex Sense 后难题准确率从 47.1% 升到 **86.3%**，成本仅略增。

![Context drives quality and token efficiency](images/Day2/f163.jpg)
*[41:57](https://youtu.be/SEtvVtmC9rs?t=2517) 上下文显著提升 agent 准确率而成本相近*

- demo：同一营收问题，直查原始表的 agent 把退货和取消订单也算进去。

| 查询方式 | 总营收 | 原因 |
|---|---|---|
| 直接查原始表 | **$20,492,066** | 统计所有状态订单 |
| 经语义视图 | **$16,364,942** | 仅计 Completed 订单（官方定义） |

### Cortex Code 的价值在可复现

- Cortex Code 位于 Snowflake 安全边界内，AI 和数据不外流，可切换多种前沿模型。
- AGENTS.md、Skills、Tools 三要素把个人经验变成一致结果；AGENTS.md 应控制在百行内。
- demo：调用自定义 Revenue Report Skill，一句话生成与语义视图口径一致的受治理 dashboard。
- agent 不能替代生产级部署工具，始终保留 human in the loop。

![Snowflake CoCo: The AI Coding Agent for Builders](images/Day2/f211.jpg)
*[47:21](https://youtu.be/SEtvVtmC9rs?t=2841) Cortex Code 定位：从想法到构建部署，数据不离开安全边界*

### Q&A

- dbt 为何在 Snowflake 如此流行？→ 它让数据工程复用软件工程的 SDLC 方法，且跨平台可用。
- dbt projects 要额外付费吗？→ 不需要，托管在 Snowflake 内，无单独 license。
- 什么时候需要 Business Ontology？→ 单一业务线的小企业可能不需要，大型组织对定义有分歧时才关键，它把各 domain 的定义落实到 Semantic Views。

<a id="session-2"></a>

## 2. Snowflake 搜索技术栈：用于大型智能体驱动型 AI 的非结构化数据（1:03:52 – 1:45:38）

> 官方议程要点：Openflow + AI enrichment + Cortex Search 端到端管道；四种模式：交互式 RAG / 批量匹配 / 穷尽式分析查询 / 联邦检索；十亿级索引规模

这一场要解决的问题是：企业 **90%** 的非结构化数据未被索引、无法被 agent 找到；讲者的核心主张是用 Cortex Search 一个统一引擎覆盖 agent 的全部检索场景，从摄取到治理都在 Snowflake 内完成。

### 混合搜索是一个引擎，不是六个零件

- 纯关键词会漏语义，纯向量会漏精确词条，混合加 re-ranker 才能两者兼顾。
- Cortex Search 用一条 SQL 创建，embedding、索引、刷新、serving 全由平台负责。
- 自建方案需六个组件各自治理、各自存副本，故障点和治理成本都更多。
- 治理提醒：服务以 owner's rights 运行，授权须与源文档同等谨慎。
- Embedding 模型是影响相关性的最大杠杆；有领域微调模型可 Bring-Your-Own-Vectors，索引零 embedding 成本。
- 建议过滤列（region、文档类型）加为 attributes，排序可用 named scoring profile 固化复用。

![Native vs Assembled Pipelines](images/Day2/f314.jpg)
*[1:12:25](https://youtu.be/SEtvVtmC9rs?t=4345) 原生单一引擎与自建六步管线的对比*

### 成本与运维要点

- Serve 按索引数据每 GB 每月计费，服务存在就收费，即使无人查询，是最需关注的成本项。
- Embedding 只对新增或变更行收费；Auto-Suspend 可避免闲置服务持续计费。
- 设置 target lag 后服务自动增量刷新，有主键时只处理变更，基本免运维。

### 四种模式，按问题类型选择

| 模式 | 适用场景 | 关键点 |
|---|---|---|
| Interactive | RAG、企业搜索 | 亚秒级混合检索，三种部署模式 |
| Batch | 实体解析、去重、打标签 | 表函数 join，数百万行模糊匹配 |
| Analytical | 需要"全部相关文档"的问题 | Adaptive Depth 剪枝后用 SQL + AI 函数聚合 |
| Federated | 跨源回答 | 一个 agent 挂多个 Search Service、Semantic View、MCP |

- 标准 RAG 只取 top 10 段落，会给出自信但不完整的答案；"列出所有"类问题必须走 Analytical Search。
- Analytical Search 通常耗时 **2 到 6 分钟**，不能给聊天速度的答案，且目前为 public preview、默认关闭。
- 同一模型下，Analytical Search 在 Logistics、arXiv 数据集得分约 66%–71%，标准 RAG 仅 **5.6%–17.2%**。
- Batch Search 不走 re-ranker；2000 条以内用交互式 API 更快。
- 写好列描述对质量影响最大，agent 依赖它决定过滤和提取。

![From Retrieval to Analysis](images/Day2/f350.jpg)
*[1:25:52](https://youtu.be/SEtvVtmC9rs?t=5152) 从检索到 RAG 到分析的三层能力对比*

### 管道与落地路径

- Pipeline 产出两类输出：Searchable（chunk 进索引）与 Queryable（实体属性进表，可与结构化数据 join）。
- 判断准则：用户用自己的话提问的内容做索引，需计数聚合的内容提取进表。
- 文件已在 S3/Blob/GCS 时可原地零拷贝建索引；SaaS 源用 Openflow 连接器，SharePoint 等可同步文档权限。
- 解析与富化全部用 SQL AI 函数（AI_PARSE_DOCUMENT、AI_EXTRACT、AI_CLASSIFY 等），可嵌入现有调度。
- 落地三原则：先验证价值再扩平台；并非所有内容都该进索引；治理要跟随派生数据而非只看文件。
- 起步建议用已知答案的真实文档验证，这是判断管线质量最快的方法。

![The Unstructured Data Pipeline](images/Day2/f368.jpg)
*[1:30:55](https://youtu.be/SEtvVtmC9rs?t=5455) 非结构化数据管道的两类输出*

### Q&A

- 如何评估 agent 或 RAG 的性能与准确率？→ 用 Snowflake 内置评估能力，搭建 Cortex Agent 时同步准备评估数据集，可衡量 groundedness 与准确性并持续监控漂移，评估集可随用例扩充；配套评估模型的说明被截断 ⚠️
- 文档持续更新时如何确保返回最新信息？→ 按用例设置 target lag，源变化频繁就设得更激进，月度报告类无需如此；可通过 UI 或 logging tables 查看索引状态和最近刷新时间。
- （补充举例）医疗等行业已有预构建的 biomedical research 类 Knowledge Extensions，具体名称未确认 ⚠️

<a id="session-3"></a>

## 3. 在 Snowflake 上构建 AI 智能体、提供事实依据（Grounding）并进行评估（1:48:44 – 2:30:17）

> 官方议程要点：Cortex Agents = Cortex Analyst（结构化）+ Cortex Search（文档）；智能体指令、版本 / 权限 / 性能；生产级 RAG：分块、来源引用；可观测性与内置评估

这一场讲如何在 Snowflake 上用 Cortex Agents 构建落地到生产的 AI 智能体：核心主张是「grounding + 版本管理 + 可观测性与评估」四步走，每个答案来自你的数据并可追溯来源。

### 工具层决定回答质量

- Cortex Agent 是 LLM orchestrator，作为 Snowflake 对象自带 RBAC、版本和 traces。
- 结构化数据走 Cortex Analyst，靠 Semantic View 保证同一问题得到确定性答案。
- 表太多建不完 Semantic View 时，用 Cortex Sense 和 Business Ontology 规模化，今天刚进 public preview。
- Cortex Sense 学习全仓库上下文，Business Ontology 受治理地定义业务术语，二者配合让 agent 能答 ad-hoc 问题。
- 非结构化文档走 Cortex Search 的 hybrid search（语义 + 关键词）。
- 生产 RAG 的关键是 chunking：每块约 **500** 字符，并保留标题作为上下文。
- Search service 要设置 Attributes 供 agent 过滤，否则同名术语跨领域会返回混杂结果。
- 还可接 MCP（双向）、自定义 procedure/UDF、code execution 等工具。

![Tool: Cortex Sense, Business Ontology and Semantic Views](images/Day2/f464.jpg)
*[1:53:14](https://youtu.be/SEtvVtmC9rs?t=6794) 三层互补：Cortex Sense 推断上下文、Business Ontology 拥有业务含义、Semantic Views 执行受治理计算*

![3.](images/Day2/f523.jpg)
*[2:12:25](https://youtu.be/SEtvVtmC9rs?t=7945) Attributes 是 agent 可用的过滤列，加了 filter 才能命中正确文档*

### 上生产四步与权限

- 流程固定为：冻结版本并用 alias 指向 → 授权 → observability → evaluation，满意再发布。
- agent 始终以调用者角色运行，需授予模型、工具、表、warehouse 等一整套权限。
- 创建方式有 Snowsight UI、REST API、SQL 三种，产出同一个 agent 对象。
- orchestration budget 限制时间和 token，防止模型异常时无限运行。

![Taking an agent to production: Four steps](images/Day2/f476.jpg)
*[2:02:06](https://youtu.be/SEtvVtmC9rs?t=7326) 版本、访问、可观测、评估是上生产的固定四步*

### Demo：Acme Retail Assistant

- 场景是零售店经理：销售数字在表里、门店规则在 PDF 里，agent 统一回答两类问题并引用政策文档。
- 结果：混合问题（Q3 退货数 + 退货窗口）能同时调用两个工具并给出带来源的答案。

### 排障与评估

- 观测层级为 Thread → Turn → Span，可查每个问题的成本、延迟和版本。
- 延迟下钻示例：**13** 秒中约 9 秒花在 LLM planning，应通过换模型或微调优化。
- 失败请求若 token 数为 0，说明模型根本没执行，多半是未授权模型访问。
- Evaluation 用带 ground truth 的数据集（**10** 个测试问题）让 LLM judge 按 **0–1** 打分。
- 四个指标：Answer correctness、Tool execution、Logical consistency、Tool selection，可跨版本比较。
- 评估不做实时监控、不修复 agent，效果受限于 ground truth 质量；某题 0.67 分是因答案漏了细节。

![RETAIL_ASSISTANT › Retail_analytics_eval](images/Day2/f508.jpg)
*[2:09:45](https://youtu.be/SEtvVtmC9rs?t=7785) 评估结果示例：correctness 0.93，但 tool selection 只有 0.50，可逐题下钻找原因*

<a id="session-4"></a>

## 4. 利用 Horizon Catalog 为智能体驱动型 AI 实现数据发掘与语义上下文（2:34:35 – 3:12:42）

> 官方议程要点：什么是「AI 就绪型数据」；quality-aware 上下文喂给智能体；外部数据编目、端到端血缘、自动文档与语义建模

这一场讲的是如何让 AI agent 拿到可信的企业数据上下文：Snowflake 基于 Horizon Catalog 推出 Horizon Context（public preview），用 Collect、Enrich、Activate 三步把散落的元数据变成 agent 可用的语义上下文。

### Agent 不可信的根源是缺企业上下文

- LLM 用互联网公开数据训练，不了解你的组织数据，回答会回退到训练知识。
- 上下文散落在数据库、云存储、BI、代码库和专家头脑里，形成 Context Silo。
- 仅集中还不够，还需关联信息并教 agent 如何解读，这正是 context engineering 要解决的问题。

![AI struggles with enterprise context](images/Day2/f648.jpg)
*[1:35:10](https://youtu.be/SEtvVtmC9rs?t=5710) 上下文散落各处、无单一事实来源的示意*

### Horizon Context：Collect → Enrich → Activate

- Horizon Catalog 是 Snowflake 全托管元数据与治理服务，收购 Select Star 后其采集与增强能力原生内置。
- Collect 提供开箱即用连接器，拉取数据库、BI、dbt、Airflow 等元数据并每日刷新，连接不收费。
- Enrich 产出跨平台列级端到端血缘、Popularity 分数、认证徽章、AI 生成的描述与标签。
- Semantic View Autopilot 可把 Tableau 或 Power BI 已建模的语义直接导入为 Semantic View。
- 全程遵循「AI suggests, people certify」，由 steward 审批或编辑。

![Enrich: End-to-end Lineage](images/Day2/f669.jpg)
*[1:40:18](https://youtu.be/SEtvVtmC9rs?t=6018) 跨平台列级血缘通过解析查询日志与血缘 API 生成*

### Activate：搜索驱动，且不止服务 AI

- 搜索是 agent 使用上下文的基础：关键词、语义向量、Popularity 加权限过滤，再由 LLM 重排。
- CoCo 与 CoWork 用搜索自动发现最佳 Semantic View 并把问题路由到正确的 agent，用户无需记对象名。
- 同一治理上下文对人类、BI 工具和 agent 一致生效，访问控制、masking 对所有消费者不变。
- 上万个对象不必全建 Semantic View，只在需精确计算指标处创建；Business Ontology（private preview）负责概念含义。

### Demo 说明了什么

- 在 Horizon Catalog 搜索一个业务词（如 delinquency）即可跨 Snowflake、Tableau、Postgres、dbt 命中相关对象。
- 列级血缘可从 Postgres 源头一路展开到 Tableau 报表，点击箭头还能看到构建对象的 SQL。
- 上传 Power BI 模板文件，约 **1 分钟**自动生成含表关系和指标的语义视图。
- 在 CoWork 中提问后，agent 自动搜索、选用 certified 的数据表回答 arrears 业务问题，并注明数据可信来源，完成三步闭环。

### Q&A

- Horizon Catalog 是否支持 Iceberg REST specification？→ 原生支持，Snowflake managed 与 externally managed 两种模式都支持，引擎如 Spark、Flink、Trino 均可对接。

<a id="session-5"></a>

## 5. 如何构建与共享 AI 驱动的多模态数据产品（3:13:55 – 3:58:07）

> 官方议程要点：结构化 / 半结构化 / 非结构化融合；开放表格式 + catalog-linked database；打包语义视图 / Cortex Search / 托管 MCP 服务器；安全共享

这一场要解决的问题是：如何把分散在各处的结构化与非结构化数据，统一打包成受治理、可被 AI 消费、又能安全共享的数据产品；讲者的主张是这件事可以在 Snowflake 单一平台内端到端原生完成，无需外接其他系统。

### 单一平台统一所有模态

- 任何实体的完整记录天然是多模态的，如 Patient 360 涉及 **8** 种以上数据类型。
- AI 与多模态数据构成互相增强的飞轮：AI 让数据可理解，数据让 AI 更准确。
- 协作的七大理由核心是网络效应、治理与 grounding，共享智能比数据护城河更有价值。
- 数据产品不只是数据集，还包含业务语义、搜索上下文、agent 动作与安全共享。

![The AI + Multimodal Flywheel](images/Day2/f884.jpg)

*[3:19:58](https://youtu.be/SEtvVtmC9rs?t=11998) AI 与多模态数据相互增强的飞轮*

### 五步构建路径

- 完整路径是：接入、AI 转换、启用 AI 消费、激活 agent、安全共享，治理贯穿全局。
- 所有模态落入同一加密 stage，非结构化文件以 FILE 类型受治理存储，无需移动文件。
- AI SQL function 按模态各司其职，一条 SQL 即把非结构化内容变成结构化行。
- 每条 AI 输出都记录 AI_MODEL 和 AI_AT，保证洞察可审计、有 lineage。
- IoT 类 JSON 数据用 FLATTEN 即可，不需要 AI。

| 模态 | 处理方式 |
|---|---|
| PDF 文档 | AI_PARSE_DOCUMENT → AI_CLASSIFY → AI_EXTRACT |
| 图片 / CCTV 视频 | AI_COMPLETE（vision / video） |
| 多语言通话 | AI_TRANSCRIBE → AI_TRANSLATE → AI_REDACT 脱敏 |

- 结构化数据走语义视图（**14** 个受治理指标）回答 what，非结构化走 Cortex Search（**28** 条证据）回答 why。
- Cortex Search 原生可用，无需自建向量库和分块策略；服务建好后还须为 agent 显式激活。

![Step 2 \| Transform Content into Auditable AI Insights](images/Day2/f949.jpg)

*[3:37:09](https://youtu.be/SEtvVtmC9rs?t=13029) 每种模态经 AI SQL function 变成可审计的结构化洞察*

### Demo：FreshMart 冷链故障

- 一家门店假日周冷柜故障，证据散落在 POS、传感器、PDF、图片、视频、多语言通话等 **8** 种数据源。
- 用自然语言向 Cortex Agent 提一个问题，即得到根因、损失、跨店对比和建议行动的完整回答。
- Agent 整合了发票、司机备注、货架照片、CCTV 与西语来电，乳制品销售环比下降 **69%**。
- 根因有二：签收了超温的供应商热交付且冷柜一周未修，且是全网唯一一次热交付。

![Store 104 Cold-Chain Failure Last Week](images/Day2/f916.jpg)

*[3:28:41](https://youtu.be/SEtvVtmC9rs?t=12521) 一次提问返回跨模态、有证据支撑的根因分析*

### 共享的是整个 AI-ready 产品

- 共享时 agent 必须连同语义视图、Cortex Search、UDF 等依赖对象一起打包，否则无法工作。
- 共享以 zero-copy 方式进行，刻意排除原始音频、未脱敏转写和原始表，PII 不离开提供方。
- share 是账户级对象，可在组织内外复用，支持五种消费方式（direct share、marketplace、reader account 等）。

![Step 5 \| Share the Entire AI-Ready Product](images/Day2/f959.jpg)

*[3:39:03](https://youtu.be/SEtvVtmC9rs?t=13143) 整个 agent 与依赖对象以 zero-copy 方式受治理共享*

### Q&A

- AI token 消耗如何监控？→ 各能力分开计量，提供日志、credits 与 token 统计，还可设消费上限。
- 视频和音频格式是否支持？→ MP4、WAV 等可无缝摄取到 stage 并用 AI SQL function 分析，模型与 context window 见官方文档。
- Business Ontology 是什么状态？→ 刚进入 public preview，正逐区域推出，为同一业务问题提供治理后的统一答案。

<a id="session-6"></a>

## 6. 您的数据，您的规则：Horizon 将 Iceberg 引入任意存储（3:58:22 – 4:31:26）

> 官方议程要点：官网未给简介，现场记

这一场要解决的问题是：数据必须按主权要求留在各区域，又要有一个组织级的统一治理和 AI 消费入口。讲者的核心主张是——前沿模型已商品化，你的数据和上下文才是 alpha；用 Snowflake Horizon Catalog 连接任意 S3 兼容存储上的 Iceberg，可以做到「策略统一、数据隔离」的零拷贝架构。

### 模型商品化，Catalog 是 alpha 所在

- 前沿模型人人可得，不构成竞争优势。
- 通用模型加通用上下文只会产出商品化输出。
- 数据和上下文才是差异化来源，catalog 是可用性、上下文、治理和成本的交汇点。
- AI-ready 平台四大能力（Data、Context、Cost Management、Governance）相互依赖，包裹在 Trust 之下。

![Why Are We Talking About Catalogs?](images/Day2/f1099.jpg)
*[4:01:06](https://youtu.be/SEtvVtmC9rs?t=14466) 商品化模型加通用上下文只能得到商品化输出，数据和上下文才是 alpha*

### 从跨云复制到本地写入、全局治理

用例是一家在美、欧、澳设有业务单元的跨国组织：数据必须留在各自地理区域，同时需要组织级的 AI 分析统一视图。

| 维度 | 传统做法 | 新架构（Horizon + R2） |
| --- | --- | --- |
| 共享方式 | Listings Auto-Fulfillment / Replication Groups 物理复制 | 本地写入本地 R2 bucket，零拷贝 |
| 成本 | 复制算力、跨云传输、重复存储累积 | R2 **$0** egress |
| 延迟 | 复制同步延迟 | 写入后即可跨区访问 |
| 引擎访问 | 外部 Spark/DuckDB 无法统一治理 | 通过单一 Horizon IRC endpoint 读写 |

- Cloudflare R2 自带 Iceberg REST catalog，Horizon 可直接对接，该功能约一个月前 GA。
- 不一定用 R2，任何 S3 兼容存储（如 on-prem 的 MinIO）都可以。

![Local Writes on R2.](images/Day2/f1113.jpg)
*[4:07:49](https://youtu.be/SEtvVtmC9rs?t=14869) 新架构：三区域本地写 R2，Horizon 做统一全球治理，无需复制副本*

### 演示结果与实现要点

- 三个区域的 DuckDB writer 各自向本地 R2 Data Catalog 提交 Iceberg v2 表，无中心化 ingest 集群。
- 在 Snowflake 侧创建 external volume（S3COMPAT）、catalog integration（iceberg_rest）和三个 catalog-linked databases。
- Row Access Policy 和 Dynamic Masking 直接附加到 Iceberg 基表上，再用 Secure View 做三区域的 UNION ALL。
- 验证结果：PII_ADMIN 看到全部区域和明文邮箱；GLOBAL_EXEC 看全部行但邮箱被掩码；AU 分析师只看到本区域行。
- 演示中途因忘了创建 role grants 报权限错误，说明 grants 配置非常关键。
- 本地 DuckDB 以 Arrow 流式消费统一 Secure View，查询约 **2 秒**完成。

![Edge Producers → R2 Catalog → Unified Governance via Horizon](images/Day2/f1211.jpg)
*[4:23:22](https://youtu.be/SEtvVtmC9rs?t=15802) 整体架构：区域边缘写入方 → R2 Catalog → Horizon 统一治理、零拷贝消费*

### 边界与经验教训

- Location Hints 只是 best-effort 的延迟偏好，不构成合规保证；有数据驻留要求必须用 Jurisdictions。
- DuckDB 直连 Horizon 的 Iceberg REST Catalog 未成功，讲者认为理论可行、计划找 PM 跟进；当前经 Snowflake Connector 消费仍保留 Secure View 与 masking 的全部收益 ⚠️。
- 全局视图不必暴露所有行，业务单元可在本地先做聚合，保留各自的本地 catalog。

![Two Practical Learnings Along the Way](images/Day2/f1215.jpg)
*[4:25:43](https://youtu.be/SEtvVtmC9rs?t=15943) Location Hints 不等于 Jurisdictions，合规要靠后者*

### Q&A

- 跨区域元数据与策略如何同步？→ 策略统一放在中心 Horizon Catalog，生产上用 Terraform 等工具推送变更，即「策略统一、数据隔离」。
- 跨区延迟怎么办？→ 本地写入无 ETL 与复制延迟，写入后立即可跨区访问，只剩无法避免的网络延迟；Cloudflare 边缘节点可分发数据 ⚠️。
- 单点故障？→ 各区域保留本地 catalog 与数据，本地业务单元自主控制共享范围。

<a id="session-7"></a>

## 7. 线上动手实验（VHOL）：Online Feature Store（4:37:21 – 5:38:30）

> 官方议程要点：动手实验：基于 key 的低延迟特征检索，端到端实时 ML 推理工作流

本场通过一个欺诈检测用例的动手实验，演示如何用 Snowflake Feature Store 到 Model Registry 再到监控，跑通端到端的 MLOps 闭环。讲者的核心主张是：模型的价值在于长期在生产中稳定运行，而这一切都始于 Feature Store。

### 没有 Feature Store，模型会“悄无声息地失效”
- ML 模型由数据驱动，数据漂移会导致模型性能漂移，需要持续监控。训练数据约 10 万条，欺诈率会随时间变化，模型必须跟上。
- 讲者见过太多模型“dying in silence”：训练完无人关注，最终悄无声息地失效。

| 没有 Feature Store 的问题 | Feature Store 的对应能力 |
|---|---|
| 特征被重复构建 | 特征复用 |
| 特征过期 | Managed refresh |
| 数据泄漏 | Point-in-time correctness |
| 训练/预测不一致 | 单一版本化定义 |

![THE FEATURE STORE](images/Day2/f1313.jpg)
*[4:51:09](https://youtu.be/SEtvVtmC9rs?t=17469) 四大痛点与对应能力的对照总览。*

### Feature View 是核心，托管刷新可选
- Feature Store 本质是对 Snowflake 能力的一层抽象，底层就是数据库 schema，只应通过接口管理，不要手工修改。
- Feature View 是有名称、有版本的 pipeline，指定 refresh_freq 后以 dynamic table 方式由 Snowflake 自动刷新、backfill 和编排。演示中 lag 全程在 1 天目标内。
- 也可以不托管：去掉 refresh_freq 后 dynamic table 退化为普通 view，客户可自行用 dbt 等工具管理。
- 时间窗口聚合用 Feature 类声明即可（如过去 24 小时消费额），无需手写窗口 SQL。
- 训练数据集通过 spine（每笔交易一行）做 point-in-time join 生成，不可变且带版本，从根源上防止泄漏。

### Experiments、Registry 与监控形成闭环
- 训练两个 XGBoost 候选模型，Experiments 并排比较 test AUC 与 average precision，自动把更优版本打上 PRODUCTION alias，测试 average precision 为 **0.8510**。
- 下游应用只需指向 alias，模型升级时应用零改动；注册模型自带 predict 和 explain（SHAP 值）内置函数，SQL 也能调用。
- Model monitor 把评分数据与基线对比，按特征和预测报告 drift，**每天**刷新一次，可接入自动重训练管道。
- 所有对象都是 securable，lineage 可从生产模型向上游追溯到源表，治理控制随之自然获得。

![See the multi-environment reference architecture](images/Day2/f1307.jpg)
*[4:50:47](https://youtu.be/SEtvVtmC9rs?t=17447) 多环境参考架构：只有批准的版本才进入 PROD。*

### Q&A
- 示例代码如何获取？→ 讲者稍后会在创建的代码仓库中补充 Q&A 答案和代码。
- lab 环境可用多久？→ 环境保留至本周末，可随时重做，Start over 会清理全部环境。

## 全天核心结论（一页版）

1. AI 未改变数据工程流程，只是提高交付要求，**dbt + Semantic Views + DCM + Cortex Code** 统一治理是解法
2. **Medallion** 分层只是换名的 data zones，不是真正架构，现代化由平台能力定义
3. 语义层移到平台后人与 agent 共用定义，**Cortex Sense** 使难题准确率从 47.1% 升至 86.3%
4. **Cortex Search** 一个引擎覆盖四种检索模式，Analytical Search 得分远超标准 RAG
5. agent 上生产固定四步：**版本 → 授权 → 可观测 → 评估**，始终保留 human in the loop
6. **数据与上下文才是 alpha**，Horizon Catalog 做到策略统一、数据隔离的零拷贝治理

## 与官方议程的核对结果

| 官方场次                                                    | 是否覆盖 | 说明                                                                                                         |
| ------------------------------------------------------- | ---- | ---------------------------------------------------------------------------------------------------------- |
| 面向 AI 的数据工程：dbt 项目、语义视图（Semantic Views）与 Snowflake CoCo | ⚠️   | dbt SQL+Python、OSI、语义视图经 DCM plan/deploy 的生命周期管理、CoCo 现场加速均有覆盖；与议程基本一致，另多讲了 Medallion 迷思与 Cortex Sense 基准。 |
| Snowflake 搜索技术栈：用于大型智能体驱动型 AI 的非结构化数据                   | ⚠️   | 四种模式与 Openflow、AI enrichment 管道一致；议程提到的『十亿级索引规模』在纪要中未明确出现，需核对。                                             |
| 在 Snowflake 上构建 AI 智能体、提供事实依据（Grounding）并进行评估           | ✅    | Cortex Analyst + Cortex Search、指令/版本/权限/性能、分块（约 500 字符）与来源引用均一致。                                           |
| 利用 Horizon Catalog 为智能体驱动型 AI 实现数据发掘与语义上下文              | ⚠️   | 外部编目、列级血缘、自动描述与语义建模一致；议程中『AI 就绪型数据』与『quality-aware 上下文』的表述在纪要中未直接出现。                                       |
| 如何构建与共享 AI 驱动的多模态数据产品                                   | ⚠️   | 三模态融合、打包语义视图/Cortex Search、安全共享一致；议程中的『开放表格式 + catalog-linked database』与『托管 MCP 服务器』本场纪要未展开。               |
| 您的数据，您的规则：Horizon 将 Iceberg 引入任意存储                      | ✅    | 官方未给简介，现场讲述 Horizon + R2 + Iceberg 的统一治理，无对照要点。                                                            |
| 线上动手实验（VHOL）：Online Feature Store                       | ⚠️   | 议程强调『基于 key 的低延迟特征检索与实时 ML 推理』，纪要侧重特征定义、托管刷新、训练集生成与监控，在线低延迟检索未明确讲到。                                        |

## 补充 A：各 Session 一句话总结

| Session | 一句话 |
|---|---|
| 面向 AI 的数据工程：dbt 项目、语义视图（Semantic Views）与 Snowflake CoCo | 用 dbt、Semantic Views、DCM 与 Cortex Code 在同一平台统一治理，为 AI agent 供给可信数据。 |
| Snowflake 搜索技术栈：用于大型智能体驱动型 AI 的非结构化数据 | 用 Cortex Search 单一引擎覆盖 agent 全部检索场景，从摄取到治理都在 Snowflake 内完成。 |
| 在 Snowflake 上构建 AI 智能体、提供事实依据（Grounding）并进行评估 | 以 Cortex Agents 构建 agent，经版本、授权、可观测、评估四步上生产，答案可溯源。 |
| 利用 Horizon Catalog 为智能体驱动型 AI 实现数据发掘与语义上下文 | Horizon Context 通过 Collect、Enrich、Activate 三步把散落元数据变成 agent 可用上下文。 |
| 如何构建与共享 AI 驱动的多模态数据产品 | 多模态数据经五步路径打包为受治理、可被 AI 消费并能 zero-copy 共享的数据产品。 |
| 您的数据，您的规则：Horizon 将 Iceberg 引入任意存储 | Horizon 连接任意 S3 兼容存储上的 Iceberg，实现本地写入、全局治理的零拷贝架构。 |
| 线上动手实验（VHOL）：Online Feature Store | 用 Feature Store 到 Model Registry 再到监控，跑通欺诈检测的端到端 MLOps 闭环。 |

## 补充 B：全天关键数字速查

| 数字 | 含义 | 出处 |
|---|---|---|
| 47,550 | dbt build 后 FCT_ORDER_SUMMARY 表的行数 | 面向 AI 的数据工程：dbt 项目、语义视图与 Snowflake CoCo |
| DBT_VERSION='2.0.0' | dbt project 定义中使用的 dbt 版本 | 面向 AI 的数据工程：dbt 项目、语义视图与 Snowflake CoCo |
| 16 | OSI 创始伙伴数量，已增长到 80 多家 | 面向 AI 的数据工程：dbt 项目、语义视图与 Snowflake CoCo |
| 24.1% | Frontier Coding Agent + Snowflake SQL MCP 在难问题上的准确率 | 面向 AI 的数据工程：dbt 项目、语义视图与 Snowflake CoCo |
| 47.1% | CoCo/CoWork 无语义模型时的准确率 | 面向 AI 的数据工程：dbt 项目、语义视图与 Snowflake CoCo |
| 86.3% | CoCo/CoWork 加上 Cortex Sense 后的准确率 | 面向 AI 的数据工程：dbt 项目、语义视图与 Snowflake CoCo |
| $1.76 | Frontier Coding Agent + SQL MCP 每 prompt 成本（每月 $78.08） | 面向 AI 的数据工程：dbt 项目、语义视图与 Snowflake CoCo |
| $0.49/$18.81 | CoCo/CoWork 每 prompt/每月成本 | 面向 AI 的数据工程：dbt 项目、语义视图与 Snowflake CoCo |
| $0.59/$19.47 | CoCo/CoWork + Cortex Sense 每 prompt/每月成本，精度大幅提高而成本相近 | 面向 AI 的数据工程：dbt 项目、语义视图与 Snowflake CoCo |
| $20,492,066 | 直接查原始表的 agent 得出的（错误的）总营收（24.6s、23k tokens） | 面向 AI 的数据工程：dbt 项目、语义视图与 Snowflake CoCo |
| $16,364,942 | 基于受治理语义视图的 agent 得出的正确总营收（仅 Completed 订单） | 面向 AI 的数据工程：dbt 项目、语义视图与 Snowflake CoCo |
| 39,968 | Revenue by Segment dashboard 中 Completed orders 数量（Avg order value $409.45） | 面向 AI 的数据工程：dbt 项目、语义视图与 Snowflake CoCo |
| 100 行 | AGENTS.md instructions 建议保持的最大长度 | 面向 AI 的数据工程：dbt 项目、语义视图与 Snowflake CoCo |
| 45-46% | 约近一半 Snowflake 客户以某种形式使用 dbt | 面向 AI 的数据工程：dbt 项目、语义视图与 Snowflake CoCo |
| 90% | 企业数据中非结构化数据的占比（IDC Global Datasphere, 2025），增速是结构化数据的 3 倍 | Snowflake 搜索技术栈：用于大型智能体驱动型 AI 的非结构化数据 |
| &lt;500ms | Cortex Search 原生引擎的低延迟（对比自建需 6 步组装） | Snowflake 搜索技术栈：用于大型智能体驱动型 AI 的非结构化数据 |
| 512 tokens | 即使使用长上下文模型也建议 chunk 保持约 512 tokens 以提升检索精度 | Snowflake 搜索技术栈：用于大型智能体驱动型 AI 的非结构化数据 |
| 30 分钟 | Auto-Suspend：30 分钟无查询后停止 Cortex Search 服务 | Snowflake 搜索技术栈：用于大型智能体驱动型 AI 的非结构化数据 |
| 2000 条 | 查询量在 2000 条以内时交互式 API 可能更快，Batch Search 面向更大规模 | Snowflake 搜索技术栈：用于大型智能体驱动型 AI 的非结构化数据 |
| 71.1% | OfficeQA Pro 上 Cortex Agent 得分（对比 RAG 67.1%、基线 54.1%）；Logistics 66.7% vs RAG 5.6%，arXiv 71.3% vs RAG 17.2% | Snowflake 搜索技术栈：用于大型智能体驱动型 AI 的非结构化数据 |

## 补充 C：术语表

| 术语 | 解释 |
|---|---|
| **dbt** | 声明式数据转换工具，本质是 materialization engine，用户只写业务逻辑。 |
| **Semantic Views** | 把语义层从 BI 工具移到平台，让人与 agent 共用同一受治理的指标定义。 |
| **Apache Ossie（OSI）** | Open Semantic Interchange，开放语义层交换格式，现为 Apache 孵化项目，避免 vendor lock-in。 |
| **DCM Projects** | Snowflake 内置的对象即代码机制，指标改动经 plan/deploy 审阅后跨环境推广。 |
| **Cortex Code** | Snowflake 的 AI 编码 Agent，在安全边界内通过 AGENTS.md、Skills、Tools 产出可复现结果。 |
| **Cortex Sense** | 从数据实际使用方式自动发现业务上下文，填补手工语义层缺口。 |
| **Business Ontology** | 受治理地定义业务术语，把各 domain 定义落实到 Semantic Views，现为 preview。 |
| **Cortex Search** | Snowflake 的混合搜索服务，embedding、索引、刷新、serving 全由平台负责。 |
| **Hybrid Search** | 结合 Full-Text Search 与向量检索并加 re-ranker，兼顾精确词条与语义。 |
| **Analytical Search** | 用 SQL 对整个语料做聚合、列表等穷尽式分析，回答 RAG 答不了的『列出所有』类问题。 |
| **Cortex Agents** | LLM orchestrator，作为 Snowflake 对象自带 RBAC、版本和 traces。 |
| **Chunking** | 把文档切成约 500 字符的小块并保留标题上下文，是生产 RAG 的关键。 |
| **Attributes** | Cortex Search 中供 agent 过滤的列，缺失会导致跨领域混杂结果。 |
| **LLM judge** | 由大模型按 correctness、tool selection 等指标对 agent 回答打 0–1 分。 |
| **Horizon Catalog** | Snowflake 全托管元数据与治理服务，承担互操作、上下文与治理三职。 |
| **Horizon Context** | 通过 Collect → Enrich → Activate 三步把散落元数据变成 agent 可用的语义上下文。 |
| **column-level lineage** | 列级血缘，可从源系统一路追溯到目标报表，由解析查询日志生成。 |
| **AI SQL function** | AI_PARSE_DOCUMENT、AI_CLASSIFY、AI_EXTRACT 等内置函数，一条 SQL 把非结构化内容变成结构化行。 |
| **zero-copy share** | 不复制数据的实时受治理共享，agent 须连同依赖对象一起打包。 |
| **Iceberg REST Catalog** | 开放规范，让多引擎以统一 REST API 访问 Iceberg 表元数据并保留治理。 |
| **Jurisdictions** | R2 强制管辖区域设置，保证数据驻留合规；Location Hints 只是延迟偏好。 |
| **Feature Store** | 创建与管理 ML 特征的平台功能，提供复用、托管刷新、point-in-time 正确性。 |
| **point-in-time correctness** | 保证训练与打分读到对应时间点的特征值，从根源防止数据泄漏。 |
| **PRODUCTION alias** | 指向当前生产模型版本的标签，切换版本只需移动 alias，下游零改动。 |

## 补充 D：Q&A 汇总（现场回答的问题）

**面向 AI 的数据工程：dbt 项目、语义视图（Semantic Views）与 Snowflake CoCo**

- dbt 为何在 Snowflake 如此流行？→ 它让数据工程复用软件工程的 SDLC 方法，且跨平台可用。
- dbt projects 要额外付费吗？→ 不需要，托管在 Snowflake 内，无单独 license。
- 什么时候需要 Business Ontology？→ 单一业务线的小企业可能不需要，大型组织对定义有分歧时才关键，它把各 domain 的定义落实到 Semantic Views。

**Snowflake 搜索技术栈：用于大型智能体驱动型 AI 的非结构化数据**

- 如何评估 agent 或 RAG 的性能与准确率？→ 用 Snowflake 内置评估能力，搭建 Cortex Agent 时同步准备评估数据集，可衡量 groundedness 与准确性并持续监控漂移，评估集可随用例扩充；配套评估模型的说明被截断 ⚠️
- 文档持续更新时如何确保返回最新信息？→ 按用例设置 target lag，源变化频繁就设得更激进，月度报告类无需如此；可通过 UI 或 logging tables 查看索引状态和最近刷新时间。
- （补充举例）医疗等行业已有预构建的 biomedical research 类 Knowledge Extensions，具体名称未确认 ⚠️

**利用 Horizon Catalog 为智能体驱动型 AI 实现数据发掘与语义上下文**

- Horizon Catalog 是否支持 Iceberg REST specification？→ 原生支持，Snowflake managed 与 externally managed 两种模式都支持，引擎如 Spark、Flink、Trino 均可对接。

**如何构建与共享 AI 驱动的多模态数据产品**

- AI token 消耗如何监控？→ 各能力分开计量，提供日志、credits 与 token 统计，还可设消费上限。
- 视频和音频格式是否支持？→ MP4、WAV 等可无缝摄取到 stage 并用 AI SQL function 分析，模型与 context window 见官方文档。
- Business Ontology 是什么状态？→ 刚进入 public preview，正逐区域推出，为同一业务问题提供治理后的统一答案。

**您的数据，您的规则：Horizon 将 Iceberg 引入任意存储**

- 跨区域元数据与策略如何同步？→ 策略统一放在中心 Horizon Catalog，生产上用 Terraform 等工具推送变更，即「策略统一、数据隔离」。
- 跨区延迟怎么办？→ 本地写入无 ETL 与复制延迟，写入后立即可跨区访问，只剩无法避免的网络延迟；Cloudflare 边缘节点可分发数据 ⚠️。
- 单点故障？→ 各区域保留本地 catalog 与数据，本地业务单元自主控制共享范围。

**线上动手实验（VHOL）：Online Feature Store**

- 示例代码如何获取？→ 讲者稍后会在创建的代码仓库中补充 Q&A 答案和代码。
- lab 环境可用多久？→ 环境保留至本周末，可随时重做，Start over 会清理全部环境。

## 补充 E：按角色的落地行动清单

| 角色 | 建议先做什么 |
|---|---|
| 数据工程师 | 把 dbt SQL/Python model 与 Semantic View 纳入 Git，经 DCM Projects 的 plan/deploy 管理指标变更。 |
| 平台架构师 | 以 Horizon Catalog 为中心规划开放架构，评估 Iceberg REST 与各区域 S3 兼容存储的零拷贝接入。 |
| 安全合规 | 核查 Cortex Search owner's rights 授权与数据驻留要求，合规必须用 Jurisdictions 而非 Location Hints。 |
| 分析与 BI | 把现有 Tableau/Power BI 语义模型经 Semantic View Autopilot 导入平台，共享同一指标定义。 |
| 应用开发 | 为 Cortex Agent 设 orchestration budget、Attributes 与 STAGING/PRODUCTION 别名，先评估满意再发布。 |
| 数据科学/ML 工程 | 从 Feature View 与 spine 生成带版本训练集，注册模型并用 Model Monitor 持续监控 drift。 |
| 管理者 | 先验证 agent 用例价值再扩平台，关注 Serve 按索引 GB 计费与 token credits 成本。 |

## 附：需要核对的存疑点

- [25:06] 开场所称『dbt with Python 贯通 declarative 与 programmatic 工作流』的具体表述需对照视频。
- [39:36] Enrich 层是否包含 Cortex Sense、Business Ontology 与 Semantic Views 的分层图需核实。
- [1:08:50] 非结构化侧是否确为 Cortex Search，画面未确认。
- [1:31:19] 结构化输出支撑的用例被识别为『VR』，疑为语音识别错误。
- [1:31:33] SQL 统计『故障阀数量』示例中的实体名称需核对。
- [1:42:32] 与评估配套的模型说明被语音截断，需查官方文档。
- [1:45:38] 医疗行业预构建 biomedical Knowledge Extensions 的具体名称未确认。
- [2:15:21] Agent Studio 中模型是否为 Claude Sonnet 4.6 需核对画面。
- [2:20:41] 每题 0.03–0.09 credits、平均 10.8 秒、正确率 0.967 等数字需对照画面确认。
- [4:29:18] Cloudflare 边缘节点分发数据的说法讲者自认非专家，需核实。
- [4:44:42] 笔记本预装 snowflake-ml-python、XGBoost 的 Python 环境细节需核对。
- [5:03:00 / 5:05:15] 训练集欺诈率 1.9% 与 7% 的归属，以及 Entity 以 tag 形式体现的说法待确认。
