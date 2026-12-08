# Snowflake Dev Days APJ · Day 2 核心内容整理

> 来源:Day 2 英文实时转写(约 5.5 小时),主题"让数据实现 AI 就绪"。Day 1 讲现代化数据底座,Day 2 讲数据工程、检索、上下文与治理,Day 3 讲构建和使用 AI agent。 **怎么读这份文档**:按 7 个议题(官方 Session)分章。每章先给讲者的核心主张,再按"核心痛点 / 技术方案 / 避坑与反直觉"提取观点。 **可追溯**:每条观点末尾的〔h:mm:ss〕是转写文件里的累计时长,可直接回查原文或录像。引号内是转写原话片段。 **区分口径**:正文是讲者观点;标"💡 归纳"的是整理者的提炼,不是讲者原话;「⚠️」是转写存疑处。 **数据口径**:讲者均为 Snowflake 员工或其合作伙伴,文中的性能、准确率数字属于厂商口径,未经独立验证。 **截图**:只保留整体架构图、流程图,共 11 处,每张下方的时间可点击跳到视频。

---

## 全天核心结论(一页版)

**一句话**:AI 能不能用,取决于数据是否"可用、含义统一、治理统一"。7 场分享分别回答这三件事怎么做。

1. **数据要先建好再交给 AI**:AI 没改变"接入、转换、交付"三步,只是抬高了交付标准(Session 1)。
2. **非结构化数据成为一等公民**:合同、通话、文档大多没建索引;检索也不止一种,不同问题要用不同模式(Session 2)。
3. **agent 上线要像软件发布**:版本、授权、运行、观测、评估形成闭环(Session 3)。
4. **上下文分三层**:Semantic View 管指标怎么算,Business Ontology 管业务含义,Cortex Sense 自动补长尾;Horizon 把采集、增强、供给做成托管流程(Session 1、3、4)。
5. **开放存储 + 集中治理**:数据留在区域本地的 Iceberg 存储,策略和语义集中放在全局 Horizon(Session 6)。
6. **从数据到产品、再到模型**:多模态数据可打包成"数据 + 语义 + agent"共享(Session 5);ML 全生命周期可在平台内完成(Session 7)。

### 7 场之间的逻辑

|环节|要解决的问题|一句话答案|
|---|---|---|
|1 数据工程|数据怎么建、定义怎么管|dbt 建数据,Semantic View 定含义,DCM 安全发布,CoCo 提速|
|2 非结构化检索|文档、录音怎么让 agent 找得到|一个 Cortex Search 服务,四种使用模式,一体化摄取管道|
|3 agent 与评估|agent 怎么上线并保证靠谱|版本、授权、观测、评估闭环|
|4 Horizon 上下文|agent 怎么选对数据、读懂含义|采集、增强、激活三步|
|5 多模态数据产品|怎么把结果打包共享|AI 函数 + semantic view + search + agent 一起放进 share|
|6 Iceberg 开放存储|多地数据怎么统一治理|数据留本地,策略放全局|
|7 MLOps 实验|模型怎么从特征走到上线|Feature Store、Experiments、Model Registry 一条线|

---

## 1. 面向 AI 的数据工程:dbt + Semantic Views + CoCo(0:14:30 – 1:02:54)

> 官方议程要点:dbt 里 SQL + Python DataFrame;Open Semantic Initiative(OSI);语义视图生命周期;CoCo 现场加速 dbt 开发;Snowflake CLI 部署

**讲者主张**:数据工程还是"接入、转换、交付"三步,AI 只是抬高了最后一步的门槛:"An agent can only give you the right answer if the data is served clean and clearly defined"〔0:19:15–0:19:28〕。所以要把建数据(dbt)、定含义(Semantic View)、安全发布(DCM)、提速(CoCo)连成一条线。

### 1.1 架构:"现代"由平台能力决定,不由分区命名决定

- **讲者观点**:medallion 是方法论,不是架构,只是给数据区起了新名字;还认为 gold 层的业务级聚合违背 Kimball,因为会丢掉业务要下钻的粒度〔0:19:37–0:20:14〕。
- **技术方案**:
    - Iceberg 表放在 Snowflake 托管存储,免去自管存储和集成的风险与复杂度〔0:20:33–0:21:08〕。
    - Horizon Catalog 通过标准 Iceberg REST 对外开放,Spark、Trino、Flink、DuckDB 都能读写 Snowflake 托管的 Iceberg 表,治理角色、访问策略、脱敏策略依然生效;同一端点还能覆盖其他 catalog 管理的 Iceberg 表,"一处发现、治理、访问"〔0:21:10–0:21:58〕。
    - 业务连续性内置:跨区域、跨云复制与 failover,client redirect 让管道和 AI 在区域故障时继续运行〔0:22:34–0:22:53〕。
- **Horizon 三职责**:interoperability、context、governance;基于 Apache Polaris;治理不只是数据治理,还含平台治理和 AI 治理;"定义一次,处处生效"〔0:23:06–0:25:06〕。
- **注意**:"the most advanced data platform catalog in the industry"是讲者自述,非对比结论〔0:21:10〕。

> ![Snowflake 推荐的数据架构分层图(Iceberg 表 → Horizon Catalog → 开发/协作/AI → 业务连续性)](images/Day2-精炼版/062-1.jpg)
> *1-1 · [22:48](https://youtu.be/SEtvVtmC9rs?t=1368) · Snowflake 推荐的数据架构分层图(Iceberg 表 → Horizon Catalog → 开发/协作/AI → 业务连续性)*


### 1.2 dbt:声明式构建,Python model 在 Snowflake 内执行

- **核心痛点**:过去以命令式手工管理至少四个环节,工作量大且风险高〔0:25:46–0:26:03〕。
- **讲者观点**:dbt 是"最优雅的数据工程方案",已成为 Snowflake 上的标准工具;它是物化引擎,只需描述目标状态〔0:25:25–0:26:46〕。
- **技术方案**:
    - Python model 是 `model(dbt, session)` 函数,返回 DataFrame;运行时被包装成匿名存储过程,结果自动物化成表;通过 Snowpark 在 Snowflake 内执行〔0:28:23–0:29:20〕。
    - SQL 与 Python model 可在同一条管道混用;SQL 不够时用 Python 库做高级分析〔0:27:16–0:28:06〕。
- **Demo**:在 Workspaces 里打开 Git 集成的 dbt 项目,选 build(可选 dbt 版本)执行,产出 **4 张表 + 1 个 semantic view**,"instead of running SQL, we just run four Python scripts"〔0:29:25–0:32:27〕。

### 1.3 语义层:从 BI 内置变成平台能力,OSI 防锁定

- **讲者观点**:
    - 语义层概念已有约 36 年但没获得多少关注〔0:32:52–0:33:05〕。
    - 历史:1990 年 BusinessObjects 的 universes;Kimball 的维度建模;OLAP cube、LookML。共同局限是语义活在 BI 工具里,只有该 BI 能用〔0:33:16–0:33:59〕。
    - 2025 年 Semantic Views 把语义层移到数据平台,所有工具和 agent 用同一定义,讲者称之为"significant architectural shift"〔0:34:06–0:34:31〕。
- **核心痛点**:市场担心厂商锁定〔0:34:33–0:34:42〕。
- **技术方案**:
    - **OSI**:Snowflake 去年联合发起 Open Semantic **Interchange**(议程写成 Initiative),今年成为 Apache 孵化项目,成员从 **16 家增至 80 多家**;不是数据库或查询引擎,是 hub-and-spoke 的交换格式〔0:34:48–0:35:37〕。
    - **定义**:SQL 或 YAML,两者创建同一对象,功能近乎对等,可互转、可导出 OSI;建议放 Git 并经管道部署〔0:35:46–0:36:14〕。
    - **查询**:用 `SEMANTIC_VIEW` 子句列出 dimensions 和 metrics,Snowflake 生成 join 与聚合;或当普通表 select + group by,指标用聚合函数包裹;Cortex Agents 与 BI 查同一对象,答案一致〔0:36:26–0:37:06〕。

### 1.4 DCM Projects:改指标就是生产变更

- **讲者观点**:agent 和仪表盘都依赖 Semantic View,改指标就是生产变更,需要代码级纪律〔0:37:23–0:37:45〕。半年前他会推荐 dbt semantic view 包,现在有了 DCM〔0:37:13–0:37:30〕。
- **技术方案**:声明想要的对象(warehouse、role、grant、semantic view)→ `plan` 比对账号现状,列出 create/alter/drop,此时不改任何东西 → 像 PR 一样 review → `deploy` 按正确顺序执行;同一份文件带各自设置推到 dev、test、prod;DCM 还可以部署运行 dbt 项目的 task〔0:37:45–0:38:55〕。
- **注意**:议程写"Snowflake CLI 部署",转写里讲的是 DCM,没有出现 CLI。

### 1.5 Horizon Context:三层上下文

- **讲者观点**:Semantic View 只是 Horizon Context 的一部分。它从 Snowflake、数据湖、SaaS、其他数据库、BI 采集元数据,用三层(semantic views → business ontology → Cortex Sense)加工,再供给 Cortex Agents、CoCo、CoWork、BI 和第三方应用;底层 Horizon 统一执行访问控制、数据保护和 AI 护栏〔0:39:17–0:40:56〕。
- **核心痛点(Cortex Sense 的出发点)**:Semantic View 和 Ontology 靠手工或 CoCo 建,通常只覆盖最重要的数据集〔0:41:07–0:41:36〕。
- **技术方案**:Cortex Sense 是后台 runtime,根据数据及其使用方式自动构建业务上下文,第一天无需建模,可设刷新计划〔0:41:36–0:41:50〕。
- **厂商口径**:内部 benchmark 显示带 Cortex Sense 的 AI 回答"far more accurate",且比前沿模型或没有 Cortex Sense 的 CoCo/CoWork"cheaper or pretty close"〔0:41:52–0:42:20〕。**会上没给具体数字**。
- **状态**:Business Ontology 和 Cortex Sense 为私有预览〔0:40:56〕,ontology 演示时说"coming to public preview soon"〔0:44:14〕。

> ![Horizon Context 架构图(左侧元数据来源 → 三层 → 右侧 Cortex Agents / CoCo / CoWork / BI)](images/Day2-精炼版/099-1.jpg)
> *1-2 · [40:53](https://youtu.be/SEtvVtmC9rs?t=2453) · Horizon Context 架构图(左侧元数据来源 → 三层 → 右侧 Cortex Agents / CoCo / CoWork / BI)*


### 1.6 Demo:没有语义定义,agent 会算错且看不出来

- **并排对比**:同一问题"各客户分群总收入",无语义视图的 agent 答 **20M**,有语义视图的答 **16M**;差异是后者只计已完成订单,"the agent cannot figure this out without these instructions"〔0:42:27–0:44:09〕。
- **Ontology 可视化**:domain → nodes 和 relationships。revenue 节点来自 booked sales,取决于订单状态(只算 completed),并连到 revenue recognition policy;节点是 metric,有同义词(用户不一定打出确切词)、公式表达式、以及映射到 semantic view 的 representations〔0:44:14–0:46:47〕。

### 1.7 CoCo:提速,并且要可重复

- **讲者观点**:为什么用 CoCo 而不是通用 coding agent:它懂你的数据和 Snowflake;在 Snowflake 安全边界内运行,数据和 AI 不会离开边界(除非你主动让它离开);内置大量 skills,可自建;可选前沿或开源模型〔0:47:31–0:48:22〕。
- **内置 skills**:dbt projects、Openflow、Snowpark、DCM 等〔0:48:22–0:48:45〕。入口:CLI、Desktop(讲者偏好)、Snowsight、VS Code 与 Claude Code 插件、公测中的 Excel 插件〔0:48:45–0:49:23〕。
- **最佳实践**:
    - 从最小开始迭代;模型已经聪明,只告诉它推断不了的;保持简洁〔0:49:44–0:50:17〕。
    - 人在回路,没有人工批准不要进生产〔0:50:22–0:50:46〕。
- **核心痛点(可重复性)**:没有结构,每次提示从零开始,花更多 token 与时间,agent 会瞎猜表,结果不一致(AI 本质非确定)〔0:50:48–0:51:11〕。
- **三类资产**〔0:51:11–0:52:41〕:

|资产|内容|讲者建议|
|---|---|---|
|Agents 指令|团队固定约定,每次会话加载|保持简短,不超过 100 行|
|Tools|MCP、Semantic View、CLI 等,让 agent 能执行动作|按需接入|
|Skills|按需加载的可重复工作流;一个文件夹,含 SKILL.md(YAML front matter + Markdown),可带脚本、文档、模板|讲者认为三者中最强|

- **Demo**:调用自建 revenue report skill,生成带 segment 筛选的 dashboard,结果同样是 16M〔0:52:47–0:55:44〕。讲者比喻:把 AI 当作"enthusiastic graduate",你成为 team leader,做错了就让它修〔0:54:31–0:55:01〕。

### 1.8 Q&A

- **dbt 有多普及?** 主持人称约 **45–46%** 的 Snowflake 客户以某种形式使用 dbt〔0:57:19–0:57:49〕。讲者补充:dbt 把软件开发生命周期引入数据工程,宏和模板避免复制粘贴〔0:58:20–0:59:31〕;dbt Projects on Snowflake 在 Snowflake 内使用不需要单独 license〔0:59:31–0:59:54〕。
- **Ontology 与 Semantic View 的区别?** 小团队、单一业务线可以不需要 Ontology。大组织里"客户"口径不同:销售指自己区域内的组织,财务指有有效合同的组织,市场指能收到邮件的组织。Ontology 为每个域定义客户及关系并映射到 semantic view;Semantic View 定义可查询的表、维度、事实、指标、关系〔1:00:24–1:02:18〕。

**💡 归纳**:本场的主线是"定义前置":先把口径写进平台(Semantic View),再用代码流程发布(DCM),最后才谈用 AI 加速(CoCo)。20M vs 16M 是这条主线的证据。

---

## 2. Snowflake 搜索技术栈:非结构化数据(1:03:42 – 1:46:22)

> 官方议程要点:Openflow + AI enrichment + Cortex Search 端到端管道;四种模式:交互式 RAG / 批量匹配 / 穷尽式分析 / 联邦检索;十亿级索引

**讲者主张**:"There's no AI strategy without a data strategy",而没有非结构化数据策略就不算完整的数据策略〔1:06:14–1:06:44〕。检索不止一种,不同类型的问题要用不同模式。

### 2.1 核心痛点:非结构化数据多,但几乎没建索引

- 非结构化数据占企业数据的绝大部分(转写为"约 9%",⚠️ 疑为 90%,Session 3 讲者说 90%),增速约为结构化数据的 **3 倍**〔1:06:52–1:07:07〕。
- 大部分在首次使用后"goes dark",几乎全部未索引:"if it's not indexed, nobody can find it, and neither can your agents"〔1:07:07–1:07:25〕。
- 同时分散在 SharePoint、Google Drive、Slack、S3 等处〔1:07:25–1:07:55〕。
- **例子**:同一个 agent 面对两类问题。"Q1 各区域收入"走 semantic view;"ACME 欧洲单为什么丢了"没有结构化列,答案在通话记录和复盘文档里,agent 要检索段落并带引用总结〔1:07:55–1:08:34〕。
- 本场要让第二类问题"和第一类一样可靠",靠一个统一受治理的平台〔1:08:34–1:08:50〕。

### 2.2 Cortex Search:把六个组件收成一个服务

- **三种搜索**〔1:11:01–1:12:25〕:全文(`search` 函数,倒排索引,适合精确关键词);向量(语义相似,弱于精确词如产品编码);Cortex Search 混合两者并用语义 re-ranker 重排。例子:搜"哪些 session 讲 AI",关键词只会找字面含 AI 的,向量能找到讲机器学习和 agent 的,混合加重排把两者最相关的放前面。
- **核心痛点**:自建混合检索要六个部件(embedding 模型、向量库、关键词引擎、融合逻辑、re-ranker、同步管道),每个都是故障点,各有各的安全模型和数据副本〔1:12:25–1:13:12〕。
- **技术方案**:
    - 一条语句创建,Snowflake 负责 embedding、索引、刷新、服务;在账号内按已有 RBAC 运行;会写 SQL 就能建,也可用 Snowsight 向导或让 CoWork 帮忙建〔1:12:48–1:13:39〕。
    - **Embedding**:4 个托管模型,Arctic Embed M(默认,英文、较小)、Arctic Embed L 2.0(多语言)及 8K 版、Voyage Multilingual 2(最长 **32,000** tokens);也可自带向量,此时无索引期 embedding 成本,仍可与关键词索引结合〔1:13:40–1:14:46〕。
    - **chunk**:即使用长上下文模型,仍建议约 **512 tokens**,"smaller chunks retrieve more precisely"〔1:14:14–1:14:31〕。
    - **多索引**:名称、SKU 用文本索引(要精确匹配),描述、评论用向量索引;把常用过滤列(如 region、文档类型)设为 attributes,查询时指定索引以降低资源消耗〔1:14:56–1:16:00〕。
    - **排序调优**:数值 boost、time decay、组件权重、结果多样性(限制单文档占满结果),可存为命名的 scoring profile,让所有应用和 agent 用同一配置;关闭 reranker 可降延迟但损失质量〔1:16:00–1:16:47〕。
    - **刷新**:设 target lag,有主键时只处理变更,后台自动压缩索引〔1:16:47–1:17:11〕。
- **避坑**:
    - **成本四块**:warehouse(仅数据变化时耗 credits)、embedding(按 token,仅新增或变更行)、serving、存储。**serving 按索引 GB 每月计费,即使没人查询也计费**,讲者称"that's the one to watch"〔1:17:51–1:18:29〕。
    - **auto suspend**(公测):至少 **30 分钟**无查询后停止 serving,下次查询时恢复,但首次查询要等恢复;**request logging**(公测)把查询与延迟写入事件表〔1:17:11–1:17:36〕。
    - **权限**:服务按 owner 权限运行,有使用权的人能看到全部被索引内容,"grant it with the same care you would the source document"〔1:17:36–1:17:51〕。

### 2.3 四种模式,对应四类问题

**(1)交互式**〔1:18:50–1:21:54〕

- 低延迟查找,用于 RAG 和企业搜索。一个服务三种用法:搜索直接嵌入应用(搜索栏、知识库);挂 Cortex Agent 做经典 RAG;再把同一 agent 接 CoWork,得到带引用和内置可视化的聊天界面,"零前端"。
- 调用方式:REST API、Python、SQL 的 Cortex Search Retrieve;`SEARCH_PREVIEW` 用于测试验证,生产用 API 或 Python。

**(2)批量**〔1:21:54–1:23:29〕

- **痛点**:供应商名称有五种拼写、地址有错、商品描述对不上主数据。
- **方案**:table function,把脏记录表 lateral join 上去,每行匹配一次,一条 SQL 可达**数百万**查询。复用同一服务无需新索引;算力与交互服务分开,用户感知不到;服务暂停 serving 时也能跑夜间批处理;要更快就加副本,总机器小时不变,费用不增。
- **限制**:不使用 reranker;query embedding 仍计费;**约 2000 条以下**,交互 API 更快。

**(3)穷尽式(analytical)**〔1:23:40–1:28:48〕

- **核心痛点**:标准检索返回前 8–10 段再总结,适合"政策怎么规定"。但"去年多少起事故涉及 X""列出所有含该条款的合同""两年趋势如何"需要**所有**相关文档,只取前 10 条会给出"confident answer that's incomplete"〔1:23:46–1:24:29〕。
- **方案**:在 Cortex Agents 里开启(公测,**默认关闭**);需要时 agent 先给出计划,让你核对范围和过滤条件〔1:24:29–1:24:44〕。分两层:
    - 第一层用 Cortex Search 把语料剪枝到相关文档,自适应深度:只要结果仍相关就继续取,不相关就停,而不是固定 top 10。
    - 第二层在这个集合上用 SQL 里的 AI 函数:AI_FILTER 按条件判断每篇文档,AI_EXTRACT 抽取日期、问题类型等字段,再用 SQL 计数、统计趋势〔1:24:59–1:25:33〕。
- **代价**:多数运行耗时 **2–6 分钟**,不是聊天速度〔1:25:33〕。agent 自行选路径:简单问题走快速检索,语料级问题才触发这个循环〔1:26:26–1:26:39〕。
- **配置建议**:用多索引服务,让 agent 最多取 **1000** 条结果,自适应深度只用需要的;写好 column 描述,文档称这是对质量影响最大的单项〔1:26:44–1:27:08〕。
- **厂商 benchmark(Summit 数据)**:四种方法同用 Claude Opus 4.6,差异来自方法而非模型;两个数据集(物流文档、学术论文,⚠️ 转写为"arts in papers")用 LLM judge 加列表 F1 评分〔1:27:08–1:27:55〕:

|方法|得分|
|---|---|
|标准 RAG|**5.6–17.2%**|
|coding agent(Claude Code、Cortex Code,在文件里搜索)|**46–60%**|
|穷尽式搜索|**66–71%**|

- 讲者解读:标准 RAG"can't list what it never retrieved";coding agent 靠 grep 能看到每个文件,但只是字符串匹配。另一个数据集 Office QA Pro 用严格确定性评分,各方法差距小得多,"standard RAG is fine for plenty of questions"〔1:28:14–1:29:02〕。

> ![穷尽式搜索两阶段流程(检索剪枝 + AI 函数 + SQL),以及 Retrieval / RAG / Analytical 三者对比](images/Day2-精炼版/194-1.jpg)
> *2-1 · [1:25:52](https://youtu.be/SEtvVtmC9rs?t=5152) · 穷尽式搜索两阶段流程(检索剪枝 + AI 函数 + SQL),以及 Retrieval / RAG / Analytical 三者对比*


**(4)联邦检索**〔1:29:02–1:30:09〕

- 不是产品名,是描述"一个 Cortex agent 从多个来源作答":可同时挂一个或多个 search service 和 semantic view,各自写好描述,agent 为问题的每一部分选工具。
- 两个扩展:**Cortex Knowledge Extensions**(提供方通过 Marketplace 共享 search service,使授权的第三方内容可与自有数据并用);**托管 MCP server** 可把这些服务或整个 agent 暴露给 Snowflake 之外的 agent。
- 例子:ACME 问题可同时用 CRM、通话记录、授权的市场数据,一个答案,全程受治理。

### 2.4 摄取管道:从文件到"可检索"和"可查询"

- **核心痛点**:三个问题:手里到底有哪些文件(没人有完整清单);几千万文档的解析、切块、embedding、索引通常分散在不同工具;SharePoint、S3、Slack 各有自己的 API 和认证〔1:30:10–1:30:54〕。
- **两类输出,多数场景都需要**〔1:30:54–1:32:07〕:
    - 可查询:抽取实体和属性(如检修报告里的失效模式、资产 ID)进关系表,与其他结构化数据 join。
    - 可检索:切块文本进 Cortex Search,供 agent 自然语言检索。
    - **讲者的判断规则**:用户会用自己的话问的,做成可检索;要计数、聚合、过滤、可视化的,抽取成表。
- **三条摄取路径**〔1:32:07–1:37:46〕:

|路径|适用|做法|
|---|---|---|
|外部 stage + directory table|文件已在 S3、Azure Blob、GCS|文件原地不动,directory table 维护清单,回答"我们有哪些文件"|
|Openflow(基于 Apache NiFi)|内容在 SharePoint、Google Drive、Slack、Box 等|连接器摄取、解析、切块并建 Cortex Search 服务;SharePoint、Drive、Slack 的变体可带文档权限;无需写管道代码|
|stage + Search 向导|文件在 Snowflake 内部 stage 或外部 stage,最快上手|Snowsight 向导选 stage、预览、选 chunk 策略与 overlap、target lag、auto suspend,"几分钟"得到可用服务|

- **AI 函数**(均在 SQL 里运行,可融入现有管道和调度)〔1:33:24–1:34:10〕:AI_PARSE_DOCUMENT(文本与版面提取);AI_TRANSCRIBE(音频转文本);AI_EXTRACT(抽定义字段);AI_CLASSIFY(按类型或主题打标签);AI_COMPLETE(其他任务,含多模态);AI_EMBED、AI_MULTI_EMBED(图像、视频向量)。
- **全链路**:ingest(外部 stage、内部 stage 或 Openflow)→ 解析与增强(AI 函数)→ 物化(表或 Cortex Search)→ 应用;从摄取到 agent,"under a single unified governance and cost model","no handoff to other platforms"〔1:34:10–1:34:45〕。

> ![非结构化数据平台全景图(Ingest → 解析/增强 → 物化 → 应用)](images/Day2-精炼版/220-1.jpg)
> *2-2 · [1:34:43](https://youtu.be/SEtvVtmC9rs?t=5683) · 非结构化数据平台全景图(Ingest → 解析/增强 → 物化 → 应用)*


- **演示**:Openflow SharePoint 连接器(选连接器、选带权限的 Cortex Search 变体,指定站点与库,启动即摄取并建服务)〔1:35:27–1:36:16〕;Snowsight 向导从 PDF stage(演示用 10-K 表格)建服务〔1:36:49–1:37:46〕;CoWork 中的穷尽式搜索,生物分子研究语料,先出计划再剪枝再跑 AI 函数,真实运行 2–6 分钟,最终输出 2025 年按月出版量图表,基于完整集合而非 top 结果〔1:38:01–1:39:04〕。

### 2.5 讲者的三条原则〔1:39:04–1:39:55〕

1. **Solve first, scale second**:选一个语料和一个重要问题,先验证,再建整个平台。
2. **Index to search, structure to query, and then connect the rest**:不是什么都进 Cortex Search 索引;有些该进表,有些留在原地通过 agent 触达。
3. **Governance follows intelligence, not just the file**:索引和抽取出的衍生数据需要与原文档同等的权限管理,要考虑"谁能查询服务,而不只是谁能打开文件"。

### 2.6 Q&A〔1:41:33–1:46:22〕

- **怎么评估 RAG 或 agent?** 配置 agent 时同时建评估数据集;Snowflake 的评估有配套模型,衡量 groundedness 和 accuracy;可定期运行并随用例演进扩充评估集,监控漂移〔1:41:48–1:43:14〕。
- **怎么保证返回最新文档?** 按更新频率设 target lag(文档很少变就不用激进);UI 显示 target lag、索引状态、最后刷新时间,日志在服务的日志表里〔1:43:51–1:44:50〕。
- **值得一试**:Marketplace 上的 Cortex Knowledge Extensions,例如医疗领域的 PubMed 生物医学研究与自有医疗数据联合;Snowflake 文档帮助的 Knowledge Extension 可做自然语言文档与排障〔1:45:38–1:46:22〕。
- ⚠️ 议程里的"十亿级索引"在转写中没有出现。

**💡 归纳**:本场的核心是"按问题类型选检索方式":语义理解类用交互式 RAG,批量匹配用 batch,需要全量统计用穷尽式,跨源用联邦。成本侧最该盯的是 serving 按 GB 计费。

---

## 3. 构建 AI 智能体、Grounding 与评估(1:47:00 – 2:31:52)

> 官方议程要点:Cortex Agents = Cortex Analyst(结构化)+ Cortex Search(文档);生产级 RAG:分块 / 来源引用;可观测性与内置评估

**讲者主张**:本场重点是"如何观测和评估 AI agent"〔1:48:44〕。agent 是带版本、权限、trace 的 Snowflake 对象,上线要走"版本 → 授权 → 运行 → 观测 → 评估"的循环,直到答案达到预期。

### 3.1 agent 由什么组成

- **技术方案**〔1:49:29–2:01:08〕:

|工具|处理什么|依赖|
|---|---|---|
|Cortex Analyst|数字类问题:用户用英文提问,生成 SQL 并在 warehouse 执行|Semantic View|
|Cortex Search|非结构化文档,混合检索|切块后的文档|
|MCP connector|agent 访问 Snowflake 之外的数据|外部 MCP|
|Snowflake 托管 MCP server|外部 AI 应用或 agent 访问 Snowflake 服务|托管 MCP|
|自定义工具|现有工具覆盖不了的逻辑,包成存储过程或 UDF|授权后挂到 agent|
|图表、网页搜索、代码执行|绘图、联网、答题前的临时计算|内置|

- **为什么需要 Semantic View**:同一问题反复问应得到确定的答案,不能靠猜〔1:52:55–1:53:15〕。
- **调用入口**:Snowsight、CoWork、REST API、SQL;**创建方式**:Snowsight、REST API、SQL〔2:00:25–2:00:40, 2:03:26–2:03:42〕。
- **创建参数**:model;orchestration(设预算和 token 上限,"我不想让模型出问题还一直运行");instructions(如何路由、如何回答);tools;tool_resources(对应的 Snowflake 对象及执行用的 warehouse)〔2:03:57–2:04:54〕。

> ![Cortex Agent 整体架构图(调用入口 → 工具 → 底层对象 → 观测与评估)](images/Day2-精炼版/264-1.jpg)
> *3-1 · [2:00:28](https://youtu.be/SEtvVtmC9rs?t=7228) · Cortex Agent 整体架构图(调用入口 → 工具 → 底层对象 → 观测与评估)*


### 3.2 长尾问题:Ontology 与 Cortex Sense 补位

- **核心痛点**:企业有成千上万的表和 schema,不可能每个都建 semantic view〔1:53:21–1:53:34〕。agent 可能被问到 semantic view 里没有的问题〔1:53:58–1:54:08〕。
- **技术方案**:Cortex Sense 是业务文档、Confluence 页面、查询历史、仪表盘、转换逻辑、现有 semantic view 与 ontology 的汇总库,会学习并向 Business Ontology 提出草稿〔1:54:08–1:54:45〕。
    - **回答流程**:先查 Business Ontology 是否有这个术语;有则走 Semantic View 生成 SQL 并在 warehouse 执行;没有则走 Cortex Sense 的索引取得线索再作答〔1:55:09–1:55:49〕。
    - 好处:能答临时问题、能把语义扩展到海量数据;Cortex Sense 是单一索引、没有子 agent,所以更快〔1:55:52–1:56:46〕。
- **状态(讲者口径)**:这些功能"just getting public preview today",正在推送,"by January mid, it will be fully public preview available to all the customers"〔1:53:41–1:53:48〕。⚠️ 与 Session 1 讲者说的私有预览不一致,见文末核对。

### 3.3 Cortex Search 与 chunk

- 讲者说约 90% 的组织数据是非结构化的〔1:57:01〕;Cortex Search 是语义 + 关键词的混合检索〔1:57:21–1:58:04〕。
- **chunk**:文档上传到 stage 后解析并切块,"approx **500 characters**. That is the recommendation. Not more and not less"〔1:58:04–1:58:19〕;"chunking matters the most"〔1:59:16〕。
- ⚠️ 与 Session 2 讲者建议的约 512 **tokens** 口径不同,需自行实测。
- RAG 的作用:需要组织专属文档时,只从选定文档取内容交给 LLM 作答〔1:58:27–1:59:10〕。

### 3.4 上线是闭环,不是一次提示词

- **四步**〔2:02:06–2:03:22〕:版本(模型、指令、工具、资源定稿后 commit,冻结)→ 授权(给调用者所有必要权限)→ 运行 → 观测与评估(得分 0 到 1,满意则上生产,否则回到版本阶段改提示、模型、工具或指令,循环到得到预期答案)。
- **版本**:改规格就 commit 成新版本;可打 staging、production 等标签,上线前测试,出问题回滚〔2:16:52–2:17:38〕。
- **权限**:agent 总是以**调用者**的身份运行,不是 owner。需要给调用者:模型权限、agent、工具、search service、warehouse 的使用权;漏授会报错(转写写作"3.99504",⚠️ 疑为错误码 399504)〔2:17:38–2:18:22〕。

> ![上线四步循环图(版本 → 授权 → 运行 → 观测与评估)](images/Day2-精炼版/287-1.jpg)
> *3-2 · [2:02:06](https://youtu.be/SEtvVtmC9rs?t=7326) · 上线四步循环图(版本 → 授权 → 运行 → 观测与评估)*


### 3.5 Demo:一个小设置决定答案对错

- **场景**:零售经理既要查订单数字,又要查退换货、保修、忠诚度等政策。三张表(order、product、customer)加 5 份政策 PDF〔2:06:32–2:08:06〕。
- **做法**:创建 semantic view(可用 SQL,或在 UI 里用 CoCo、Autopilot、从零开始三种方式)〔2:08:49–2:10:15〕;PDF 经 AI 解析函数、拆分函数切成 **16** 个 chunk 并按政策类型打标签,约 500 字符〔2:10:26–2:11:56〕;创建 search service,并把 policy type 设为 attribute〔2:12:00–2:12:25〕。
- **关键教训**:不设 attribute 过滤,问"保修多久"会同时返回忠诚度和保修结果,"If the agent doesn't know if this term belongs to two different areas, it will give you all the areas"〔2:12:25–2:14:03〕。
- agent 配置:instructions 写明数字类走 Cortex Analyst、文档类走 Cortex Search、两者都涉及时如何处理;预算与 token 限额;Semantic View 是静态的,缺什么就答不了〔2:14:26–2:16:41, 2:10:15–2:10:26〕。
- 同一个 agent 在 SQL worksheet、Agent Studio、CoWork 三处运行〔2:18:52–2:20:14〕。

### 3.6 观测:能看见,才能管

- **概念**:一次对话是 thread,一个问题是 turn,问题内部的思考、执行、回复步骤是 span;span 属于 turn,turn 属于 thread〔2:21:44–2:22:34〕。
- **工具**:AI observability 事件表函数(查 trace、延迟、版本、token、成本、调用入口);Cortex Agent usage 视图(每个问题的成本);`EXECUTE_AI_EVALUATION` 表函数(评估)〔2:20:30–2:21:44〕。
- **排障示例**:
    - 一个问题总延迟 **13.4 秒**,其中 LLM 规划约 **9.6 秒**,各规划阶段分别约 2、2、4 秒,说明慢在模型思考和规划,可换模型或优化〔2:24:16–2:25:32〕。
    - 如果 token 费用为 0,说明模型根本没执行,原因是模型不可用或调用者没有模型权限〔2:26:15–2:26:41〕。

### 3.7 评估:用标准答案打分

- **方法**:建带已知问题与答案的数据集并注册到 schema,agent 的回答与 ground truth 对比,按 0 到 1 打分〔2:26:48–2:28:51〕。
- **四个维度**:answer correctness(答案对不对)、logical consistency、tool selection(工具选得对不对)、tool execution(输入对不对)〔2:27:15–2:27:59〕。
- **示例**:某次得分 **67%**,下钻发现答案与标准答案不符,缺了一项数据〔2:29:03–2:29:48〕。
- **讲者结论**:不满意就继续调指令、模型,测试通过再发布〔2:29:48–2:30:32〕。

### 3.8 Q&A

- 主持人建议:想要示例代码,可搜索 Snowflake Developer Guides,有上百个可配合免费试用跟做;讲者还展示了 agent 如何晋级到下一阶段、CI/CD 与 GitHub 集成〔2:31:07–2:31:52〕。

**💡 归纳**:这场把"agent 上线"拆成可检查的步骤,最有操作价值的是三点:调用者权限(漏授会失败)、span 级耗时定位、带标准答案的评估集。

---

## 4. Horizon Catalog:数据发掘与语义上下文(2:34:35 – 3:13:12)

> 官方议程要点:什么是「AI 就绪型数据」;quality-aware 上下文喂给智能体;外部数据编目、血缘、自动文档与语义建模

**讲者主张**:他希望听众带走一点:怎么让 AI agent 给出值得信任的答案和动作〔2:35:39–2:36:07〕。LLM 没学过你的数据,所以要做上下文工程;上下文散落各处,需要统一的采集、增强、供给。

### 4.1 核心痛点:LLM 不懂你的数据,上下文又是孤岛

- LLM 是通用语言模型,训练数据来自公共互联网,不含组织数据,提问时会回落到训练时学到的东西〔2:37:23–2:38:04〕。要让 agent 给出贴合组织的回答,就要喂大量业务上下文,即"context engineering"〔2:38:04–2:38:28〕。
- 但上下文分散:数据库与 schema、本地或云存储、SharePoint 中的文档,最多的是"在某个人的头脑里"〔2:38:28–2:39:03〕。即使汇到一个平台,还要关联起来才有意义,"Metadata silo and context silo is a real problem"〔2:39:03–2:39:18〕。
- **Select Star**:这家公司从数据创建、摄取(dbt、Airflow、Spark)、转换、存储到使用的各触点收集信息,产出端到端血缘、基于使用量的热度、资产目录与术语表,再供给多种消费者。Snowflake 最近收购了它,并把这套能力放进 Horizon Catalog〔2:39:33–2:40:28〕。
- 讲者预告:Horizon Context 正式发布,在一个栈里管理整个上下文生命周期;**Horizon Context 已进入公测并面向所有账户**〔2:41:30, 3:09:34〕。

### 4.2 Horizon Context 三步:采集、增强、激活〔2:41:30–2:43:10〕

|步骤|做什么|具体能力|
|---|---|---|
|采集|把元数据汇到一处|原生插件从关系库、BI、dbt、Airflow 等采集|
|增强|让元数据有信息量|合并查询日志与访问日志建端到端血缘;用使用历史建热度标签;认证;Business Ontology(私有预览)|
|激活|供给人、BI、AI|人、BI、AI 同享一份上下文|

### 4.3 采集:20 多个连接器,拉取加推送

- 20 多个开箱连接器(公测),**每日刷新**;覆盖 BI、数据处理、Airflow 等〔2:43:10–2:44:16〕。
- 没有连接器的来源,可通过兼容 OpenLineage 的 API 推送;元数据存放在对齐 OpenLineage 的元模型里〔2:43:44–2:44:16〕。
- Universal Search 因此能展示 Snowflake 之外的数据:例如 Power BI 血缘、一个 dbt 模型落成 dynamic table 并服务一个 Tableau 报表、源头在 Postgres,"all of that from a single screen"〔2:44:22–2:44:54〕。
- 外部管理的 Iceberg 元数据已 **GA**〔2:55:24〕。

### 4.4 增强:血缘与"可信信号"

- **AI 建议 + 人审批**:自动生成描述、标签、PII 分类、列血缘,数据管家可接受或编辑;也能对建议给反馈〔2:45:09–2:45:54, 2:48:49–2:49:21, 3:00:04–3:00:19〕。
- **热度分与认证**:导入元数据后立即统计使用量(多少人、多少次),显示为对象旁的条形;数据管家可打 certified 标签。人或 agent 搜索时看到"高热度 + certified",就知道应选这份可信副本〔2:46:07–2:46:52〕。
- **跨平台列级血缘**:
    - **痛点**:多数厂商要么缺 BI 侧、要么缺源头侧;即使跨平台,也很难细到列级,因为很多技术不开放查询和访问日志〔2:46:58–2:47:29〕。
    - 讲者称这是最大的增强之一:agent 能准确知道依赖,并回溯出正确数据〔2:47:44–2:47:58〕。
    - 演示中,可展开全部上游,一直追到 Postgres 的 LoanID;点击两节点间的连线可看构成该数据资产的实际逻辑;你无权访问的下游对象,只会显示"存在下游依赖"这一事实〔3:02:01–3:03:26〕。
- **数据质量规则**:给对象设规则;演示里 4 项检查有 1 项失败,因为"高风险贷款不应被批准",但有的被批准了不止一次;可让 AI 创建规则,也可手工或用策略自定义〔3:01:04–3:01:45〕。
- **Semantic View Autopilot**:把 Tableau 或 Power BI 里已建的语义模型,不用手写就导入成 Snowflake 的 semantic view〔2:47:58–2:48:44〕。演示:上传无数据、只带元数据的 Power BI 模板,几次点击后生成含多个逻辑表、关系和指标的 semantic view〔3:03:46–3:05:36〕。

> ![列级血缘图(Postgres LoanID 一路到 Tableau,点击边可看转换逻辑)](images/Day2-精炼版/359-1.jpg)
> *4-1 · [3:03:17](https://youtu.be/SEtvVtmC9rs?t=10997) · 列级血缘图(Postgres LoanID 一路到 Tableau,点击边可看转换逻辑)*


### 4.5 激活:CoCo、CoWork 与搜索

- **CoCo**:提问时用 Universal Search 自动发现最合适的 semantic view,"你不能指望分析师记得 semantic view 的名字"〔2:49:36–2:50:07〕。
- **CoWork**:用 profile 把多个团队(财务、销售、市场)组合成一个入口(例如 go-to-market),提问时自动路由到合适的 agent〔2:50:07–2:50:53〕。
- **搜索怎么工作**〔2:52:08–2:53:25〕:搜索词带上过滤条件和用户或 agent 的权限 → 先关键词搜索 → 再向量(语义)搜索(搜"customer"也会找到 party、applicant)→ 用热度、是否认证、标签等启发式把结果排前 → LLM 重排。
- **演示**:搜与表名和元数据都无关的概念"delinquency",loan performance 被排在最前,因为其数据可用来推导逾期指标〔3:06:35–3:07:16〕。在 CoCo 里问"贷款表现数据在哪",它触发 Snowflake Object Discovery 子 agent 做搜索;再问"什么在驱动逾期",它用搜到的 loan applications 与 loan performance 加已授权的 semantic view 回答,并标注数据为 certified〔3:07:18–3:09:20〕。

> ![Universal Search 的检索流程图(关键词 → 向量 → 启发式 → LLM 重排)](images/Day2-精炼版/368-1.jpg)
> *4-2 · [2:53:22](https://youtu.be/SEtvVtmC9rs?t=10402) · Universal Search 的检索流程图(关键词 → 向量 → 启发式 → LLM 重排)*


### 4.6 路线图:三层上下文怎么分工〔3:09:34–3:11:25〕

- Horizon Context 公测,20 多个连接器,可经 OpenLineage 推送。
- **Business Ontology**:教 agent 理解客户、产品、贷款等概念及其在域内的映射,私有预览。
- **Cortex Sense**:托管的上下文运行时。"你不可能为 10,000 个对象建 10,000 个 semantic view,甚至 1,000 个都不会"。
- **分工**:需要精确计算的地方建 semantic view("whether a human does it or an AI system does it",算法一致);ontology 给概念含义;Cortex Sense 覆盖其余,吸收 semantic view、ontology、连接器带来的上下文并观察整个数据平台。

### 4.7 Q&A

- **Horizon Catalog 支持 Iceberg REST 吗?** "A hundred percent",原生支持,覆盖 Snowflake 管理和外部管理两种 Iceberg;主持人补充文档中列有 Spark、Flink、Trino 等受支持引擎〔3:12:19–3:12:57〕。

**💡 归纳**:这场的主线是"把上下文当成数据管理":采集(含血缘)、增强(热度、认证、质量、语义)、激活(搜索路由)。"AI 建议 + 人审批"在多处反复出现。

---

## 5. 构建与共享 AI 驱动的多模态数据产品(3:13:55 – 3:59:12)

> 官方议程要点:catalog-linked database + 开放表格式;打包语义视图 / Cortex Search / 托管 MCP;安全共享

**讲者主张**:现实问题的证据不会只在一种格式里,需要在一个平台内把多种数据一起处理,并把成果连同依赖一起安全共享〔3:16:15–3:17:20〕。

### 5.1 核心痛点:证据分散在多种格式里

- 例子:医疗的患者 360 度数据不会只来自一个系统,有 CSV、音频、视频等;零售门店设备故障后,分析也要依赖多种来源,还可能来自 IoT、多语种的通话录音〔3:17:35–3:19:15〕。
- 需要一个平台处理所有模态,不必为音频起一个平台、为视频再起一个〔3:19:15–3:19:45〕。
- 多模态飞轮三点:数据要能被理解;准确性要保证(残缺的图像无法与其他数据整合);要能协作,把结果安全、快速地共享给伙伴和高管,并做好 grounding〔3:20:00–3:21:47〕。

### 5.2 用例:一次冷链故障

- 门店 104 号店在感恩节周冷柜失效 **150 多小时**,冷链要求低于 5 摄氏度〔3:25:09–3:25:55〕。
- 证据来源:POS、传感器、政策、发票与司机笔记、货架摄像头照片、CCTV 视频、客服电话录音(含非英语)、评论〔3:26:10–3:26:41, 3:30:04–3:30:37〕。
- **结果**:在 CoWork 里问"104 号店上周发生了什么,用所有数据源给出综合结论"。agent 给出:11 月 22–28 日冷链故障;一批温度偏高的供应商来货被接收,乳制品冷柜在感恩节周失效,货架空了、销量下降,有 5 起食品安全投诉,其他门店无类似问题;根因是 23 日接收了偏暖的来货,冷柜故障一周内没修好;损失约 **6,756.78 美元**;乳制品销量 104 号店下降 1473,其他店基本正常〔3:27:38–3:29:49〕。

### 5.3 五步法:从接入到共享

- **技术方案**〔3:22:19–3:24:26, 3:32:30–3:39:18〕:

|步骤|做什么|对应能力|
|---|---|---|
|1 接入|把各类文件放进 Snowflake|stage(CSV、PDF、PNG、音视频)|
|2 AI 转换|把非结构化变成可用数据|PDF 用 AI_PARSE_DOCUMENT;图像、视频用 AI_COMPLETE;音频(含西班牙语通话)用 AI_TRANSCRIBE;评论做情感分析;分类用 AI_CLASSIFY|
|3 启用消费|答"发生了什么"和"为什么"|Semantic View + Cortex Analyst(what);Cortex Search(why);自定义 UDF|
|4 激活 agent|自然语言提问|Cortex Agent + CoWork|
|5 打包共享|交付内外部使用方|share|

- **讲者强调**:转换结果可存成表,"建模方式由你选";AI_PARSE_DOCUMENT 本身就足以得到好的结构化结果;整个流程可在平台内编排〔3:41:18–3:42:58〕。

> ![端到端架构图(数据源 → AI SQL 函数 → AI 服务 → agent → CoWork → share)](images/Day2-精炼版/417-1.jpg)
> *5-1 · [3:32:33](https://youtu.be/SEtvVtmC9rs?t=12753) · 端到端架构图(数据源 → AI SQL 函数 → AI 服务 → agent → CoWork → share)*


### 5.4 共享:agent 要连同依赖对象一起打包

- 只共享 agent 不够,"that agent might not work",要和依赖对象一起打包〔3:36:23–3:36:47〕。
- share 中包含:Cortex Agent、Cortex Search、Semantic View、secure UDF 和依赖的表,可做零拷贝共享〔3:39:03–3:39:18, 3:46:33–3:47:15〕。share 是账号级对象。
- 消费方式五种:direct share、internal marketplace、private listing、public marketplace、reader account〔3:47:30–3:47:45〕。
- ⚠️ 议程提到的"catalog-linked database"和"托管 MCP"在这场转写里没有明确讲到。

### 5.5 Q&A

- **AI token 消耗怎么监控?** 平台让你选择 LLM 模型,并提供元数据对象持续治理 token 消耗;不同 AI 能力(AI SQL 函数、Cortex Analyst、Cortex Search)会**分开计量**,不会混在一起〔3:50:24–3:51:40〕。主持人补充:有资源监控,可看 warehouse credits 与 token,还可设支出上限〔3:51:40–3:52:27〕。
- **视频怎么摄入、支持什么格式?** 讲者试过 MP4、WAV 等,落在内部或外部 stage,用 AI 函数分析,也可编排〔3:52:57–3:53:44〕。主持人建议搜文档 "Cortex AI function multimodal",查看支持的模型、文件格式与上下文窗口〔3:53:51–3:54:22〕。
- **能为非结构化数据建 Business Ontology 吗?** 讲者:可以,先把非结构化数据抽取成结构化形式再用〔3:58:07–3:58:22〕。主持人补充:Business Ontology 当天(Dec 8)上午进入公测,但在本区域约 **1 月**才可用〔3:56:51–3:57:21〕。

**💡 归纳**:这场的价值在"可复制的流程":各模态对应的 AI 函数、what 与 why 分别由 Analyst 与 Search 回答、共享时必须连带依赖对象。

---

## 6. 你的数据,你的规则:Horizon 将 Iceberg 引入任意存储(3:59:17 – 4:33:05)

> 官方议程要点:官网未给简介,现场记

**讲者主张**:前沿模型已是商品,任何团队都能用信用卡拿到同样的推理能力;竞争优势不在模型,而在 catalog 所承载的数据、语义、治理和成本控制〔4:01:14–4:02:15〕。

### 6.1 AI-ready 平台的四要素〔4:03:35–4:04:35〕

- **数据**:跨区域、跨源系统,要能在任何位置可达。
- **语义与可信元数据**:给数据加含义。
- **规模化与成本**:选对工作负载、选对模型,甚至优化存储和出口费。
- **访问控制与审计**:纵向贯穿。
- 本场聚焦三点:让数据可达、行访问与动态脱敏、存储与出口成本;其中成本靠 R2〔4:04:45–4:05:13〕。

### 6.2 核心痛点:数据主权、运营独立、全局视图要同时满足

- **需求**:跨美国、欧洲、澳大利亚的业务单元。法规要求数据留在本地;不同单元要能独立运营(讲者提到疫情和近期的供应链问题);总部又要一个**受治理的全局视图**给 AI 分析〔4:05:22–4:06:18〕。
- **旧做法**:每个区域各建 Snowflake 账号,再建一个全局账号,用 listing 自动复制或手工复制组搬数据;要隐藏的数据则先聚合〔4:06:33–4:07:21〕。
- **代价**:这是物理复制,有成本和延迟;"小数据集跨云传输花费不大,但到 GB、TB 级别会累加"〔4:07:25–4:07:53〕。

### 6.3 新架构:数据留本地,策略放全局

- **技术方案**〔4:07:55–4:10:01〕:
    - 新的 **S3 兼容集成**(讲者说约一个月前 GA)让 Horizon Catalog 能连接 R2 这类对象存储。
    - **Cloudflare R2** 的特点是**无论从哪里访问都没有出口费**;它自带一个 Iceberg REST catalog,Horizon 可以对接。
    - 美、欧、澳各一个 R2 bucket,各区域的写入方(讲者用 DuckDB 模拟)直接写本地 bucket。
    - 全局 Snowflake 的 Horizon 连接各区域 catalog;**行访问策略、动态脱敏**放在全局 Horizon;结合 R2 得到零拷贝加零出口费。
    - 不限于 R2:其他 S3 兼容存储都可以,本地部署可用 MinIO〔4:24:58–4:25:40〕。

> ![新架构图(三区域 R2 + 各自 catalog → 全局 Horizon → 策略与 secure view)](images/Day2-精炼版/465-1.jpg)
> *6-1 · [4:09:57](https://youtu.be/SEtvVtmC9rs?t=14997) · 新架构图(三区域 R2 + 各自 catalog → 全局 Horizon → 策略与 secure view)*


### 6.4 Demo:同一视图,不同角色看到不同内容〔4:10:25–4:23:10〕

- **搭建**:各区域 R2 bucket 的区域不同(AU 在大洋洲、EU 在西欧、US 在北美);DuckDB 往三地写 orders 与事件数据;在 Snowflake 里为每个区域建 external volume(让 Snowflake 访问对象存储)、catalog integration(连 R2 的 catalog)和 edge lakehouse 数据库;再建全局库,挂行访问策略和动态脱敏,最后建一个 union 全部区域的 secure view〔4:14:46–4:18:41〕。
- **结果**:PII admin 看到所有区域的全部邮箱;global 角色看全部区域但邮箱被掩码;AU 角色只看到澳洲行且邮箱被掩码〔4:21:49–4:22:56〕。
- **现场故障**:第一次查询失败,原因是没建 role grants,补上后恢复。主持人点评:这显示授权很关键〔4:21:06–4:21:33, 4:27:16〕。
- 讲者强调:屏幕上看像一张小表,实际是从不同区域 bucket 读数据,没有出口费,规模大时差别才显现〔4:22:09–4:22:33〕。

### 6.5 讲者的踩坑〔4:25:40–4:26:55〕

- **location hints 与 jurisdictions**:Cloudflare 的 location hints 只是尽力而为,jurisdictions 才保证隔离;受监管行业要谨慎选择。
- **DuckDB 直连 Horizon 未成功**:讲者认为理论上应该可以,可能要问 PM;如果能直连就能用笔记本算力,不用 Snowflake 计算。演示改走 Snowflake connector,仍获得 secure view 与脱敏的效果。

### 6.6 Q&A〔4:28:01–4:30:39〕

- **如何保持区域元数据、语义、策略同步,同时避免跨区域延迟和单点故障?**
    - 同步:策略主要在中心的 Horizon 上应用,演示用 DDL,实际可能用 Terraform 之类推送,保持统一;"策略统一,数据分隔"。
    - 延迟:数据不复制,所以没有 ETL 或复制带来的延迟,澳洲一写入 R2,美国就能访问;唯一避不开的是跨区域访问的地理延迟。讲者补充 Cloudflare 有边缘节点网络,但自称不是专家。
- 样例代码在讲者的 GitHub,已放进 Resources〔4:30:39–4:31:26〕。

**💡 归纳**:这场的结构是"需求 → 旧方案代价 → 新架构 → 现场验证 → 边界",讲者自己列出的未验证点(DuckDB 直连、location hints)比较坦率,可直接作为评估清单。

---

## 7. 🧪 VHOL:Online Feature Store(4:37:04 – 5:28:33,转写中断)

> 官方议程要点:动手实验:基于 key 的低延迟特征检索,端到端实时 ML 推理工作流

**讲者主张**:构建模型只是机器学习生命周期的开始,真正的价值和工程难度在模型长期稳定地运行在生产里〔4:44:44–4:45:34〕。

### 7.1 背景:MLOps 要解决什么

- **核心痛点**〔4:45:40–4:47:19〕:
    - 数据新鲜度:传统软件的红滚动条永远是红的,模型却由数据驱动,数据会变。
    - 要管理的不只是代码,还有模型、数据集、推理、监控,服务数量显著增加。
    - 持续发布:比软件的 DevOps 更复杂。
    - 漂移:软件不会随时间退化,模型会,因为底层数据漂移。
    - 讲者称很多模型"dying in silence":训练完没人关注就悄悄失效。
- **成熟度阶梯**:手工训练 → 自动化训练管道 → CI/CD(版本、发布、测试、审批、部署)→ 监控与重训〔4:47:26–4:47:57〕。
- **完整链路**:开发(探索)→ 实验 → feature store → model registry → serving → monitoring;实验在软件开发中不存在,但在 ML 里必需〔4:48:02–4:50:33〕。

> ![MLOps 端到端全链路图](images/Day2-精炼版/507-1.jpg)
> *7-1 · [4:48:05](https://youtu.be/SEtvVtmC9rs?t=17285) · MLOps 端到端全链路图*


### 7.2 Feature Store 解决的四个问题〔4:51:05–4:53:06〕

- 讲者说"features are just columns in a table",但配上周边能力才构成 feature store。

|问题|含义|feature store 的办法|
|---|---|---|
|重复造特征|每个模型都自建特征管道|特征可复用|
|特征陈旧|训练后数据过时,需不断回填刷新|托管刷新|
|数据泄露|训练集里混进"未来数据",上线后拿不到,效果下降|point-in-time correctness|
|train/serve skew|训练和预测时特征逻辑不一致|特征版本管理|

### 7.3 实验主线:从特征到预测

- **场景**:欺诈检测,约 2000 位客户;训练约 **100,000** 条数据,另留约 **8,000** 条做 holdout;欺诈比例在两组间有明显差异(转写为"1.9% 与 7%",⚠️ 存疑),讲者借此说明上线后欺诈率可能变化,模型要跟上〔5:02:15–5:03:15〕。

|步骤|做了什么|讲者要点|转写时间|
|---|---|---|---|
|1 建 feature store 与 entity|创建 schema 并自动生成元数据表;注册 customer entity|feature store 本质是一个 schema,由 Snowflake 管理;entity 以 tag 形式存在,ID 用于自动 join|5:03:27–5:06:16|
|2 建 Feature View|Snowpark 转换,指定 entity、时间戳、刷新频率、描述|托管的 Feature View 底层是 **dynamic table**,自动刷新与回填;描述对 AI agent 和搜索发现很重要|5:06:19–5:09:36|
|3 自管或托管|注释掉刷新频率|dynamic table 变成普通 view,可配合 dbt 等自行编排|5:11:25–5:12:16|
|4 时间窗聚合特征|如 24 小时花费、7 天均值与最大值|这类聚合在 ML 里很常见;同样托管刷新|5:12:48–5:13:47|
|5 特征版本|v1、v2|已有模型继续用旧定义,新模型用新定义,避免 skew|5:14:24–5:15:34|
|6 生成训练数据集|以交易为 **spine**(交易 ID、客户 ID、时间戳),附上特征|特征刷新频率不同,无法精确匹配时间戳;系统自动做点时间正确的 join,生成**不可变、带版本**的数据集;后台是一个 ASOF JOIN 大查询|5:15:39–5:19:35|
|7 Experiments|记录 XGBoost 超参、AUC、AUCPR、参数与模型|多次实验可并排比较|5:19:50–5:23:03|
|8 Model Registry|版本化模型,暴露 predict、predict_proba、explain 等接口|用 **alias**(如 production)标记晋级,下游应用按 alias 取模型,版本可变|5:23:07–5:26:39|
|9 解释与预测|SHAP 解释、在 holdout 上预测|从 registry 取 production 模型,直接用数据集推理|5:26:45–5:28:33|

### 7.4 转写覆盖范围

- ⚠️ 转写大约在 **5:28:33** 中断,停在 holdout 预测阶段。
- 议程写的"基于 key 的低延迟特征检索、端到端实时 ML 推理(online feature store)"**没有被覆盖**,讲者只在 5:12:31 提到 online serving 是高级能力之一。

**💡 归纳**:这场的结构清晰:先讲四个痛点,再用九个步骤逐个对应;"点时间 join + 不可变版本数据集"是最能体现 feature store 价值的一步。

---

## 补充 A:各 Session 一句话总结

|Session|一句话|
|---|---|
|1 数据工程|dbt 建数据、Semantic View 定含义、DCM 安全发布、CoCo 提速;没有语义定义,agent 会算错且看不出来|
|2 非结构化检索|一个 Cortex Search 服务覆盖四种模式;"找全再计算"的穷尽式搜索解决 RAG 解决不了的列举统计问题|
|3 agent 与评估|agent 上线是"版本、授权、运行、观测、评估"的闭环,评估集与观测是生产必备|
|4 Horizon 上下文|采集、增强、激活三步,把分散的元数据变成 agent 能用的可信上下文|
|5 多模态数据产品|用 AI 函数把各格式变成数据,配语义与检索成 agent,连同依赖一起共享|
|6 Iceberg 开放存储|数据留在区域本地,脱敏与行策略放全局 Horizon,不复制也能统一治理|
|7 MLOps 实验|Feature Store、Experiments、Model Registry 把特征到上线连成一条线|

---

## 补充 B:关键数字速查

|数字|含义|出处|转写时间|
|---|---|---|---|
|45–46%|使用某种形式 dbt 的 Snowflake 客户占比(主持人口径)|Session 1|0:57:34|
|16 → 80+|OSI 成员数变化|Session 1|0:35:03|
|20M vs 16M|无 / 有语义视图的 agent 算出的总收入|Session 1 demo|0:43:14|
|约 3 倍|非结构化数据增速相对结构化|Session 2|1:06:52|
|4 个|Cortex Search 托管 embedding 模型|Session 2|1:13:40|
|约 512 tokens / 约 500 字符|建议 chunk 大小(两位讲者口径不同)|Session 2 / 3|1:14:14 / 1:58:04|
|30 分钟|auto suspend 的最短闲置时间|Session 2|1:17:11|
|约 2000 条|批量搜索低于此量交互 API 更快|Session 2|1:23:14|
|2–6 分钟|穷尽式搜索通常耗时|Session 2|1:25:33|
|1000|穷尽式搜索建议的最大结果数|Session 2|1:26:44|
|5.6–17.2% / 46–60% / 66–71%|标准 RAG / coding agent / 穷尽式搜索|Session 2 benchmark|1:27:59–1:28:27|
|16 个|demo 中 5 份政策文档切成的 chunk 数|Session 3|2:10:42|
|13.4 秒 / 9.6 秒|一次提问总延迟 / 其中 LLM 规划耗时|Session 3 demo|2:24:46|
|67%|评估示例得分|Session 3 demo|2:29:10|
|20+|Horizon 元数据连接器|Session 4|2:43:26|
|150+ 小时 / 约 6,756.78 美元|冷柜失效时长 / 估算损失|Session 5|3:25:40 / 3:29:18|
|3 个区域|美、欧、澳,各一个 R2 bucket|Session 6|4:08:44|
|约 100,000 / 约 8,000|训练 / holdout 数据量|Session 7|5:03:00|

---

## 补充 C:术语表

|术语|解释|
|---|---|
|CoCo / Cortex Code|面向构建者的 AI 开发助手,有 CLI、Desktop、Snowsight 等入口|
|CoWork|面向业务用户的 AI 协作界面,可对话查数|
|dbt|声明式数据转换框架,只写目标状态,工具负责物化|
|Semantic View|在平台内定义指标、维度、关系的语义层对象|
|OSI|Open Semantic Interchange,开放的语义定义交换标准(Apache 孵化项目)|
|DCM Projects|以代码声明并发布 Snowflake 对象的方式,有 plan 与 deploy|
|Business Ontology|业务实体、概念及关系的受治理模型,链接到 semantic view|
|Cortex Sense|对账户内各类信号建索引、自动补上下文的托管运行时|
|Cortex Search|关键词 + 向量 + 重排的混合检索服务|
|Openflow|基于 NiFi 的数据集成服务,含 SharePoint、Slack 等连接器|
|Cortex Agent|LLM 编排器,可调用 Analyst、Search、MCP 等工具|
|Horizon Catalog / Context|统一目录与治理层;Context 负责元数据采集、增强、激活|
|Select Star|Snowflake 新收购的元数据与血缘公司,能力并入 Horizon|
|Iceberg REST catalog|外部引擎访问 Iceberg 的开放接口|
|external volume / catalog integration|让 Snowflake 访问对象存储 / 外部 catalog 的两类对象|
|Feature Store / Feature View|特征的统一管理 / 带刷新与版本的特征视图|
|Model Registry / alias|模型版本管理 / 用于晋级(如 production)的标签|

---

## 附:需要核对的存疑点

|项目|说明|
|---|---|
|Business Ontology / Cortex Sense 状态|讲者口径不一:Session 1 说私有预览(〔0:40:56〕);Session 3 说当天公测、1 月中旬面向全部客户(〔1:53:41–1:53:48〕);主持人说当天公测但本区域约 1 月可用(〔3:56:51–3:57:21〕)。以官方文档为准|
|议程与转写不符|"OSI"全称(转写为 Open Semantic **Interchange**);"Snowflake CLI 部署"(转写为 DCM);"十亿级索引";Session 5 的 catalog-linked database 与托管 MCP;Session 7 的 online feature store|
|chunk 口径|Session 2 约 512 tokens(〔1:14:14〕),Session 3 约 500 字符(〔1:58:04〕)|
|非结构化数据占比|转写为 9%(〔1:06:52〕),Session 3 讲者说 90%,应为识别误差|
|人名|Session 5、6、7 讲者姓名在转写里多种拼写,文中从略或取常见写法|
|其他数字|部分数字(如欺诈率、错误码)转写不清,文中已标 ⚠️|
|转写中断|Session 7 大约 5:28 处中断,后半段需看录像|

---

## 截图核对记录（视觉模型）

| 截图位 | 取用时间 | 结果 | 画面内容 | 判断依据 |
|---|---|---|---|---|
| 1-1 | 22:48 | ✅ 吻合 | Snowflake 参考架构图，含 Iceberg 表、Horizon Catalog、业务连续性 | 画面内容与截图说明及附近文字的架构分层、Iceberg、Horizon Catalog、业务连续性完全对应 |
| 1-2 | 40:53 | ✅ 吻合 | Horizon Context 架构图（左侧元数据来源→三层→右侧激活层） | 画面与截图说明、附近文字均围绕 Horizon Context 架构及各组件（Cortex Agents/CoCo/CoWork/BI）展开 |
| 2-1 | 1:25:52 | ✅ 吻合 | Retrieval/RAG/Analytical三阶段对比图 | 画面展示三阶段流程及穷尽式搜索相关技术，与附近文字主题一致 |
| 2-2 | 1:34:43 | ✅ 吻合 | 非结构化数据处理流程图 | 画面展示Ingest→Transform→Materialise→Apply流程，与附近文字的全链路描述一致 |
| 3-1 | 2:00:28 | ✅ 吻合 | AI agents on Snowflake架构图 | 画面展示Cortex Agent架构，与附近文字的调用入口、工具、创建方式等内容一致 |
| 3-2 | 2:02:06 | ✅ 吻合 | 上线四步流程图(版本→授权→观测→评估) | 画面与附近文字均围绕上线四步(版本、授权、观测、评估)展开，流程与内容一致 |
| 4-1 | 3:03:17 | ✅ 吻合 | 列级血缘图，展示数据转换逻辑 | 画面是列级血缘图，附近文字讲列级血缘及点击连线看转换逻辑，相符 |
| 4-2 | 2:53:22 | ✅ 吻合 | 搜索流程图(关键词/语义/启发式/重排) | 画面流程与附近文字的搜索步骤(关键词→向量→启发式→LLM重排)一致 |
| 5-1 | 3:32:33 | ✅ 吻合 | 端到端架构图(数据源→AI转换→AI服务→agent→share) | 画面架构与附近文字步骤(接入、AI转换、启用、激活、共享)完全对应 |
| 6-1 | 4:09:57 | ✅ 吻合 | 三区域 R2+Horizon Catalog 架构图 | 画面与附近文字均讲 R2 与 Horizon Catalog 的全局治理架构 |
| 7-1 | 4:48:05 | ✅ 吻合 | MLOps 端到端流程图 | 画面展示完整 MLOps 链路（开发、实验、Feature Store、Model Registry 等），与附近文字的完整链路描述一致 |

