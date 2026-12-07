# Snowflake Dev Days APJ · Day 1 核心内容整理

> 来源：你提供的英文实时字幕（约 6 小时，时间戳为 `时:分:秒` 或 `分:秒`）。
> 主题：Making AI real for business。Day 1 主线是 **Modernizing your data estate**，共 7 个官方 Session（其中第 6 个含动手实验）。
> 说明：字幕是 ASR 自动转写，个别产品名和数字可能有误，文中用「⚠️」标出了存疑处。
> **截图说明**：各节末尾「建议截图」的位置已按时间点从录像中补上截图（画面裁剪到直播窗口内），每张截图下方的时间可以点击跳到视频对应位置。

---

## 0. 全天日程速览

| 官方时间 | 级别 | 环节（官方名称） | 字幕时间 | 讲者 |
|---|---|---|---|---|
| 10:00 | L100 | Opening Keynote: What's New. What's Next | 05:00–1:01:00 | Travis Murphy + Kathy Hsu |
| 11:00 | L200 | 深入解析 Hybrid Tables | 1:05:00–1:45:00 | Somesh（Principal SE） |
| 11:45 | L200 | 在统一受治理的数据副本上构建多引擎技术栈 | 1:48:00–2:38:00 | Priyanka（Data Superhero） |
| 12:30 | L200 | 更低 TCO 的湖仓优化 | 2:40:00–3:19:00 | Irfan Likman（SE） |
| 13:15 | L100 | Business Ontology 与 AI 上下文 | 3:20:00–4:01:00 | Noah |
| 14:00 | L200 | 用 Snowflake App Runtime 构建全栈应用（含动手实验） | 4:04:00–5:04:00 | Alex（Perth） |
| 15:00 | L300 | Truly Open, Interoperable Lakehouse | 5:05:00–6:07:00 | Veenu（Senior Architect） |

> 官方时间取自官方议程（未标注时区，请以你所在时区为准）；各环节时长与字幕时间轴吻合。开场（00:00–05:00）不在官方议程里。

| 字幕时间 | 环节 | 讲者 |
|---|---|---|
| 00:00–05:00 | 开场、活动说明（实时翻译、多语言 Q&A、出席证书） | Farhan Chaudhary |
| 05:00–1:01:00 | Keynote：What's new / what's next | Travis Murphy + Kathy Hsu |
| 1:05:00–1:45:00 | Hybrid Tables under the hood | Somesh（Principal SE） |
| 1:48:00–2:38:00 | 在单一受治理数据副本上构建多引擎栈（Iceberg V3 + Horizon） | Priyanka（Data Superhero） |
| 2:40:00–3:19:00 | 优化 Lakehouse、降低 TCO（Connect / Enhance / Zero-Ops） | Irfan Likman（SE） |
| 3:20:00–4:01:00 | Horizon Context、Business Ontology、Cortex Sense | Noah |
| 4:04:00–5:04:00 | 动手实验：用 Cortex Code 构建全栈应用 ChurnGuard | Alex（Perth） |
| 5:05:00–6:07:00 | 开放、可互操作的 Lakehouse + Horizon 统一治理（含你之前截图的敏感数据分类） | Veenu（Senior Architect） |

---

## 1. 开场与活动信息（00:00–05:00）

- 本届首次提供 **Zoom 实时翻译字幕**，并有印尼、菲律宾、韩国等地专家用本地语言做 Q&A。
- 3 天共 5 个 session，看完可获得**出席证书**；录像和资源包会在活动后发到邮箱。
- 学习资源：Quickstarts、Snowflake University、Snowflake User Group。
- 后续活动：Snowflake Ascent 培训、Data & AI Fast Track、1 月的虚拟动手工作坊、2 月 1–4 日的 Snowflake Discover。

---

## 2. Keynote：What's new, what's next（05:00–1:01:00）

> 与官方摘要的差异：官方摘要写的是用 Cortex / Snowpark / Streamlit / Snowflake Intelligence 构建受治理的 AI 应用与智能体；字幕里 Travis 讲的产品重心是 **CoCo（Cortex Code）与 CoWork**，没有出现 "Snowflake Intelligence" 一词（⚠️ 可能是产品命名变化或 ASR 未转出，请对照视频确认）。治理 / 性能 / 成本三者兼顾，在字幕里对应"可信 AI、规模化、成本可控"三个主题。

### 2.1 主旨：AI agent 不会自己把数据搞定

- 反对"部署 agent，数据自然就好了"的说法：agent 只能用它**能访问到**的数据，且需要**统一的业务语义**。
- 模型不是 AI 规模化的唯一决定因素，水面下还有：数据与上下文、内置信任、一次治理、模型路由、系统集成、成本透明。
- "Agentic enterprise" 四根支柱：
  1. **企业数据与上下文**：一个受治理的真相来源，而不是每个项目一份副本
  2. **模型选择**：任意模型、任意厂商，不锁定
  3. **软件与应用集成**：连接系统记录，让 agent 能执行动作
  4. **Agentic 控制平面**：在一处构建、部署、治理所有 agent
- 数据点：9000+ 客户在使用 Snowflake AI；今年已发布 **450+ 个 GA 功能**。
- 三个主题：**Trusted AI（可信）→ Scale Intelligence（规模化）→ Build Faster & Work Smarter（构建与协作）**。

### 2.2 主题一：可信 AI

**Business Ontology（业务本体）**，Expedition 大会上发布，即将进入 Public Preview。

- 解决的是"含义缺口"：Semantic View 定义**指标怎么算**，Ontology 定义**业务含义是什么、什么时候用**。
- Kathy 的 Demo（B2B 软件公司，销售、财务、RevOps 对 ARR 数字不一致）：
  - 只有 Semantic View 的 agent：问"有多少 at-risk 账户"，**自己猜**阈值 70%，答案 **14 个**。
  - 用 CoCo 的 Business Ontology skill 定义"at-risk = 目标达成率低于 80%"后，同一问题答案变成 **22 个**，且 agent 先查本体再去查表。
  - 要点：**定义一次，所有 agent 共用**；改一处，处处生效。
- 可以导入现有文档和已有术语，不必从头重建。
- Q&A 一句话回答"为什么不直接写 prompt"：不想在多个 agent 里重复写同样的指令；大型组织的术语体系用文本写不准确、不一致。

**Cortex AI Gateway**：把现有 Snowflake 访问策略扩展到工具调用、MCP 连接、模型调用，并提供路由、成本控制和可观测性（后续日程会展开）。

**截图**

![Ontology 与 Semantic View 的关系图](images/Day1-精炼版/075-1.jpg)
*[22:47](https://youtu.be/msyDvZUYtxA?t=1367) Ontology 与 Semantic View 的关系图*

![两个 agent 答案 14 vs 22 的对比](images/Day1-精炼版/075-2.jpg)
*[28:50](https://youtu.be/msyDvZUYtxA?t=1730) 两个 agent 答案 14 vs 22 的对比（未核实）*


### 2.3 主题二：高效规模化（数据侧）

- **自主数据工程（Autonomous Data Engineering）**：用自然语言让 CoCo 设计、部署、修复管道。
- **Pipeline Builder** Demo：
  - 场景：CRM 与账单数据脏（同一区域有 10 种拼写、重复行导致收入重复计算）。
  - 用 CoCo 的 pipeline builder skill 一句话生成**可视化管道**：清洗 → 数据质量门禁（失败即通知并终止）→ 分析表 → 预测 notebook 与异常检测 notebook **并行** → 标记 at-risk 账户 → 每月 6 点调度。
  - SQL 与 Python notebook 在**同一个图**里，调度、重试、错误处理都在一个对象里。
  - 画布上的内容同步生成 **YAML**，可放进 Git、做 PR 评审、从 dev 推到 prod。
- **Data Streams**：即将进入 Public Preview，用于实时入湖。

**截图**

![可视化管道图](images/Day1-精炼版/087-1.jpg)
*[39:06](https://youtu.be/msyDvZUYtxA?t=2346) 可视化管道图*

![YAML 定义](images/Day1-精炼版/087-2.jpg)
*[43:11](https://youtu.be/msyDvZUYtxA?t=2591) YAML 定义*


### 2.4 主题三：构建更快、协作更聪明

- **CoCo（Cortex Code）**面向构建者，**CoWork** 面向业务用户，二者共享能力：
  - Always-on agents（不用开着笔记本跑）
  - Profiles、Skills Catalog、Plugins Catalog（对 skill 和插件做**治理**，而不是发 zip 包）
  - CoCo 直接嵌入 Excel / Google Sheets
  - 移动端 App 同时含 CoCo 与 CoWork，iOS 之外**新增 Android**
  - **CoCo Automations**（Public Preview）：在 Snowflake 托管沙箱里无人值守跑重复任务
- **AI-first Dashboards**（Preview）：
  - 在 Workspaces 里新建 Dashboard / Report，由 CoCo 通过对话生成，保存为 `.dash` 文件。
  - 图表基于 Vega-Lite；支持层级钻取。
  - 发布后在 CoWork 里可以**直接跟仪表盘对话**，传统交互不额外消耗 token。

**截图**

![CoCo 与 CoWork 共有能力表](images/Day1-精炼版/102-1.jpg)
*[48:49](https://youtu.be/msyDvZUYtxA?t=2929) CoCo 与 CoWork 共有能力表*

![CoWork 中与仪表盘对话](images/Day1-精炼版/102-2.jpg)
*[55:38](https://youtu.be/msyDvZUYtxA?t=3338) CoWork 中与仪表盘对话*


---

## 3. Hybrid Tables Under the Hood（1:05:00–1:45:00）

**为什么做**：OLTP 与 OLAP 两套系统意味着两套安全治理、ETL 管道、数据延迟。Unistore / Hybrid Tables 把二者合在一处：减少 ETL、统一 RBAC 与脱敏、降低延迟。

**对用户只有一个关键字：`HYBRID`。** 与标准表的差异：

| 维度 | 标准表 | Hybrid Table |
|---|---|---|
| 底层存储 | 对象存储（S3/Blob/GCS）上的文件 | SSD 上的 **FoundationDB**（键值存储，B+ 树引擎） |
| 单次操作延迟 | 数百毫秒到数秒 | 个位数到几十毫秒 |
| 主键 / 外键 | 声明但**不强制** | **强制**，含引用完整性、唯一约束 |
| 锁粒度 | micro-partition | **行级锁** |
| 并发 | 低并发、高吞吐 | 每秒数千查询 |

> 官方议程把本节概括为"最新更新让事务型负载性能提升 10 倍"；字幕里明确出现的 10 倍是下面**大批量加载路径**的吞吐提升（先写 Blob 再异步入 FDB），两者可能是同一组更新，但字幕没有把"事务型负载 10 倍"单独讲出来。

**读写路径（自动选择）**
- 小范围点查 → 直接读 FDB。
- 大范围扫描（如上亿行）→ 自动**卸载到 Blob 副本**，不压垮 FDB 集群。
- 小写入 → 直写 FDB；大批量加载 → 先写 Blob，再**异步**写入 FDB（吞吐约 **10 倍**）。
- 批量路径原来只支持 CTAS / 空表，现在支持 **INSERT 与 COPY（非空表）**；DELETE / UPDATE / MERGE 的大批量支持即将推出。
- **Adaptive Planning**：根据基数估计自动选 FDB 或列式 OLAP 引擎。
- 计算仍用同一套 Virtual Warehouse，存储与计算解耦。

**Demo 要点**：约 3000 行/秒批量写入；重复主键/唯一约束/外键违例都被拒绝（标准表会放行）；开启"stable path"参数后 100 并发查询约 **93.7 QPS，P50 77 ms，P95 144 ms**。

**Q&A 重点**
- 要完整 Postgres 能力（如 LISTEN/NOTIFY）→ 选 **Snowflake Postgres**；Hybrid Tables 面向极高吞吐、极低延迟、可接受功能子集的场景。
- 同步：FDB 与 Blob 之间异步同步，由 Snowflake 管理，查询始终返回最新已提交数据。
- Time Travel 支持，但有限制；**不能**与 Iceberg 结合；不能在 Hybrid Table 上建 Stream；Semantic View 支持情况讲者当场未确认。
- **成本**：存储比标准表**更贵**；计算仍按 warehouse 秒计费。
- 选型：点查、高并发、低延迟 → Hybrid；批量分析、BI、语义视图 → 标准表。

**截图**

![对比表](images/Day1-精炼版/139-1.jpg)
*[1:08:56](https://youtu.be/msyDvZUYtxA?t=4136) 对比表（未核实）*

![读写路径图](images/Day1-精炼版/139-2.jpg)
*[1:22:42](https://youtu.be/msyDvZUYtxA?t=4962) 读写路径图*

![QPS 与延迟结果](images/Day1-精炼版/139-3.jpg)
*[1:30:29](https://youtu.be/msyDvZUYtxA?t=5429) QPS 与延迟结果*


---

## 4. 在单一受治理副本上构建多引擎栈（1:48:00–2:38:00）

**讲者**：Priyanka（Snowflake Data Superhero，咨询公司 Principal Consultant）。**案例**：虚构的低成本航空 **Skyhop Air**。

**问题**
- 同一份订票数据存在 **4 份副本**（Snowflake、湖上 Parquet、Spark 临时表、SFTP 导出），**4 套安全模型、3 个冲突的"载客率"定义**（87% vs 82%）。
- 护照号在 Spark 临时表里未脱敏泄露。
- 根因：**互操作性不足**，被迫复制数据，带来成本高、治理碎片化、业务语义漂移。

**目标架构**
- 一份 **Apache Iceberg V3** 表，存放在 **Snowflake 托管存储**；
- **Horizon Catalog**（基于 Apache Polaris）作为唯一控制平面：RBAC、行访问、脱敏、标签、语义视图、统一审计；
- 上层任意引擎（Snowflake SQL、PyIceberg/Spark、Trino、Flink、Cortex Agent）通过 Iceberg REST 接入，**无需拷贝**。

**Iceberg V3 的四个升级**：删除向量（Deletion Vectors）、原生 VARIANT、行级血缘（Row Lineage，利于 CDC）、地理空间类型；另有纳秒时间戳、列默认值。启用方式只需在建表时指定 Iceberg V3。

**Snowflake Storage for Iceberg**：一条命令建表（`CREATE ICEBERG TABLE ... EXTERNAL_VOLUME = 'SNOWFLAKE_MANAGED'`），无需自己配 bucket、IAM、合并（compaction）。讲者给出的 TCO 参考：约 **23.3 美元/TB/月**（⚠️ 随区域略有差异，字幕数字请核对原视频）。

**一致的策略执行（外部引擎也生效）**
- Spark：**Snowflake Connector for Spark**（已 GA）。
- Flink / PyIceberg 等：**Iceberg REST Scan Planning API**（Private Preview，客户端需支持 Iceberg 1.11）。
- 外部引擎用自己的算力，Horizon 在后台下推行/列策略，**不需要改写查询，也拿不到未脱敏数据**。

**Demo**：Arjun 的 ML 作业能读 Iceberg 表，但访问原始护照数据被 Horizon 拒绝；账户管理员可在 Access History 里看到其读写行为；Semantic View 里定义一次载客率，BI 与 AI 助手查到同一个值。

**一周后的变化**：4 份副本 → 1 份；4 条夜间管道 → 1 条实时流；策略定义一次；SFTP CSV 被受治理的零拷贝共享取代。

**三个带走的结论**
1. 用 Iceberg V3 开放存储，让所有引擎就地使用同一份数据；
2. 目录是控制平面，Horizon 决定谁能看什么；
3. 先治理一次，再信任 AI。
- 起步建议：选一个会被 **2 个以上引擎**使用的业务域，退役其副本。

**截图**

![4 份副本的混乱架构](images/Day1-精炼版/176-1.jpg)
*[1:58:06](https://youtu.be/msyDvZUYtxA?t=7086) 4 份副本的混乱架构*

![目标架构](images/Day1-精炼版/176-2.jpg)
*[2:04:36](https://youtu.be/msyDvZUYtxA?t=7476) 目标架构*

![V3 四大升级](images/Day1-精炼版/176-3.jpg)
*[2:10:19](https://youtu.be/msyDvZUYtxA?t=7819) V3 四大升级*

![Horizon 拒绝未授权访问](images/Day1-精炼版/176-4.jpg)
*[2:27:54](https://youtu.be/msyDvZUYtxA?t=8874) Horizon 拒绝未授权访问*


---

## 5. 优化 Lakehouse 与降低 TCO（2:40:00–3:19:00）

**为什么要互操作**：复制数据会带来成本（管道、存储、重复上下文使每次推理更贵）、治理（策略不随数据走）、语义碎片化（同一指标在不同平台含义不同）。

**Snowflake 的开放生态投入**（讲者所述）：
- 数据层：Apache Iceberg（5 位 PMC 成员，80% 的 Iceberg PR 经其评审，牵头 Iceberg V4 提案）；
- 目录层：Apache Polaris（已捐给 ASF）；
- 语义层：与 55 家厂商共同发起开放语义标准（Ossie）。

**三种落地路径（越往右越简单、TCO 越低、依然开放）**

| 模式 | 目录 | 存储 | 适用 |
|---|---|---|---|
| **Connect** | 外部目录（Glue / Unity / Polaris / OneLake 等） | 自有 bucket | 已有数据、零迁移；用 **Catalog-Linked Database** 实时挂接 |
| **Enhance** | Snowflake Horizon | 自有 bucket | 合规/数据驻留要求，bucket 必须自管 |
| **Zero-Ops** | Snowflake Horizon | Snowflake 托管 | **新建默认选择**，最简单、TCO 最低 |

- 三种模式都保证：Iceberg REST（IRC）、凭证下发、Marketplace 可用。
- Zero-Ops 自动做：数据合并、元数据合并、自动聚簇（讲者称扫描效率约 10 倍提升）、快照过期、孤儿文件清理；无存储 API 请求费和孤儿文件费；讲者给出的结论是比另外两种**便宜约 25–30%**。
- **迁移只需一条 SQL**、近零停机：
  - Connect → Enhance：`ALTER ICEBERG TABLE ... CONVERT TO MANAGED`
  - Enhance → Zero-Ops：`ALTER ICEBERG TABLE ... CONVERT TO SNOWFLAKE STORAGE`（有文件搬迁但不扫描数据）
- Snowsight 中 Horizon 的 **External data** 页面有向导：连接外部目录，之后可以直接 **Talk to your data**。
- 选型前自问的五个问题（含：策略是否要覆盖所有引擎？是否需要跨区域 DR？数据是否必须留在自有 bucket？）。
- 4 周验证方案：第 1 周用 Connect；第 2–3 周挑几个热点表转 Enhance；之后在 Zero-Ops 上建新负载，对比成本和运维工时。
- 演示：在 Snowflake 存储上建 Iceberg 表，Databricks 通过 Horizon 读写同一张表。

**截图**

![三种模式对比](images/Day1-精炼版/207-1.jpg)
*[2:50:38](https://youtu.be/msyDvZUYtxA?t=10238) 三种模式对比*

![迁移命令](images/Day1-精炼版/207-2.jpg)
*[3:05:06](https://youtu.be/msyDvZUYtxA?t=11106) 迁移命令*

![TCO 对比](images/Day1-精炼版/207-3.jpg)
*[3:06:58](https://youtu.be/msyDvZUYtxA?t=11218) TCO 对比*


---

## 6. Horizon Context、Business Ontology、Cortex Sense（3:20:00–4:01:00）

**目标**：让 AI 给出可信答案，需要把分散在数据库、BI、代码、人脑里的上下文**收集 → 增强 → 供给**。

### 6.1 Horizon Context
- **Metadata Connectors**（Public Preview）：从 Postgres、SQL Server、Power BI、Tableau 等每天拉取 schema、依赖和使用情况，生成**端到端跨平台血缘**；没有连接器时可用 **OpenLineage** 兼容接口自行推送。
- **Universal Search** 改版：含外部资产、**热度分**（例如"近 30 天被查询 99 次"）、认证状态、域标签。
- **Semantic View Autopilot**：上传 Power BI / Tableau 报告，自动引导生成 Semantic View。
- CoCo 现在会使用 Semantic View；CoWork 新增 **Agent Routing / Profiles**，把问题路由到合适的 agent。

### 6.2 Business Ontology
- 从"数据怎么存"转向"**业务概念是什么**及概念之间的关系"（客户→订单→产品→净收入）。
- 在 Snowsight 里点 **Generate Ontology**，由 Cortex Code 引导生成；可上传现有词汇表、文档、标准本体文件；**可复用现有 Semantic View**。
- 有**数据管家审批**流程。节点上有术语、描述、指向 Semantic View 中可信指标的链接。
- **定位**：补充 Semantic View，不是图数据库、MDM 或形式化推理引擎的替代品。建议"AI 起草 + 业务专家补充"。

### 6.3 Cortex Sense（新产品；官方议程摘要未提及，属于讲者在该 Session 中额外介绍的内容）
- 托管运行时，对 Snowflake 账户内的信号建索引：Semantic View、血缘、查询模式、元数据，以及 wiki、SharePoint/Drive（经 MCP）等非结构化知识。
- 学到的东西：指标和缩写含义（如 ACV、NRR）、粒度与可信过滤条件、表间连接键、业务玩法流程。
- **分层逻辑**：先用 Horizon 里显式策划的内容（Semantic View、Ontology）；找不到再回落到 Cortex Sense。没有 Cortex Sense 且没有 Semantic View 时，agent 会直接说找不到。
- **内部基准（困难问题）**：外部编码 agent + SQL MCP 准确率约 **24%**；CoCo/CoWork 无语义模型约 **50%**；加上 Cortex Sense 约 **83%**。单次 prompt 成本：外部 agent 约 1.76 美元，CoCo/CoWork 约 0.49 美元（⚠️ 字幕此处混杂了 0.9，需核对），加 Cortex Sense 会因上下文更多而略增。
- 开箱即用：启用并选范围即可，无需为每个域手工建大量 Semantic View。

### 6.4 选择指南（讲者总结）
- 想零策划起步 → **Cortex Sense**
- 想建立跨域共享含义 → **Business Ontology**
- 想让业务含义可被查询 → **Semantic View**（APJ 客户投入最多）
- 想让 agent 以一致方式行动 → **Skills**
- 可信基础 → **Horizon Catalog**，配合数据质量、敏感数据保护、AI 安全（agent identity、restricted session scope）。

**截图**

![跨平台血缘图](images/Day1-精炼版/241-1.jpg)
*[3:29:12](https://youtu.be/msyDvZUYtxA?t=12552) 跨平台血缘图*

![Ontology 画布与术语面板](images/Day1-精炼版/241-2.jpg)
*[3:35:10](https://youtu.be/msyDvZUYtxA?t=12910) Ontology 画布与术语面板*

![准确率基准对比](images/Day1-精炼版/241-3.jpg)
*[3:47:21](https://youtu.be/msyDvZUYtxA?t=13641) 准确率基准对比*


---

## 7. 用 Snowflake App Runtime 构建全栈应用（动手实验，4:04:00–5:04:00）

**讲者**：Alex。官方 Session 的主题是 **Snowflake App Runtime**（字幕里对应 quickstart "Build full-stack apps with Snowflake Runtime"）：在本地用 CoCo 构建数据层、中间层、前端，并叠加 AI，流程是 describe → build → deploy → iterate。

**官方列出的三类场景，与实验内容对应**
- 数据探索 → 步骤 2 的 ChurnGuard 仪表盘；
- 审批流工作流 → 步骤 3 的留存行动看板（审批 agent 建议的动作、共享状态）；
- Cortex Agents + MCP 的 AI 应用 → 步骤 3 中把 Cortex Agent 作为 MCP 工具嵌入应用。

**App Runtime 要点（字幕）**：前端可用 Next.js（相比 Streamlit 更灵活）；应用由 `app.yaml` 描述（字幕写作 yaml；官方议程写作 `app.yml`，以官方文档为准）；通过 service endpoint 访问，**固定 URL、原地升级**——功能迭代后重新部署仍是同一个 URL，`app.yaml` 无需改动。

- **准备**：使用 Resources 里的链接注册带 AI 功能的试用账户（普通试用账户可能没有 AI）；安装 Cortex Code CLI / Desktop；用 `connections.toml` 配置名为 `quickstart` 的连接，CoCo 会读取默认连接和角色。
- **流程**：三到四条 prompt，每条按"目标一句话 + 需求 + UI 描述"组织。
  1. 搭环境并生成数据（约 3 万客户）。
  2. 构建 Node（Next.js）前端的 **ChurnGuard** 流失风险仪表盘并部署到 Snowflake（CoCo 会用浏览器自测截图、发现移动端 bug 并修复）；首次部署前要求用户明确确认。
  3. 增加**留存工作流**：创建 Semantic View、Cortex Agent、行动看板（审批 agent 建议的挽留动作），应用在同一 URL 上升级。
- **提示**：不同人跑出来结果会略有不同；报错时直接把错误贴给 CoCo；可用一条命令清理资源；可上传 CSS 或做成 skill 来统一品牌风格；effort 设为 auto 以平衡成本。

**截图**

![CoCo 自动截图测试页面](images/Day1-精炼版/263-1.jpg)
*[4:38:08](https://youtu.be/msyDvZUYtxA?t=16688) CoCo 自动截图测试页面（未核实）*

![部署后的仪表盘](images/Day1-精炼版/263-2.jpg)
*[4:46:38](https://youtu.be/msyDvZUYtxA?t=17198) 部署后的仪表盘*

![行动看板](images/Day1-精炼版/263-3.jpg)
*[4:56:39](https://youtu.be/msyDvZUYtxA?t=17799) 行动看板*


---

## 8. 开放、可互操作的 Lakehouse 与统一治理（5:05:00–6:07:00）

**讲者**：Veenu（Senior Architect，约 15 年数据经验）。这是你前面那张"Automatic Sensitive Data Classification"幻灯片所在的环节。

### 8.1 为什么要开放 Lakehouse
- 数据湖便宜但容易变沼泽；数据仓库可靠但封闭 → Lakehouse 兼得。
- 客户五大痛点：**锁定**、**多副本孤岛**（AI 会得到不同答案）、**多云多模型复杂度**、**算力错配**（agent 可能发出上百查询，批处理引擎吃不消，成本飙升）、**数据基础不一致**（问题不在 AI 也不在数据，而在基础设施未整合）。
- 三条原则：**就地访问数据**、**通用治理层（一个"大脑"）**、**一次性捕获业务语境**。

### 8.2 Snowflake 的做法
- 存储用 Iceberg，目录用 Apache Polaris / Horizon，语义层参与开放标准；"**Easy、Connected、Trusted**"。
- 数据与 AI 旅程三阶段：
  - **Connect / Collect**："能连就连，必须搬才搬"。零拷贝集成、Marketplace、**目录联邦（Catalog-Linked Database，两侧改动互相可见）**，直读 Delta / Parquet；需要落地时用 PG Lake、Openflow、Data Streams、Snowpipe Streaming。
  - **Create**：Dynamic Table、dbt Projects、DCM Projects 等声明式，或 SQL / Python / Java / Scala / Spark / Streams / Tasks 等命令式；另提 **WAP（Write-Audit-Publish，"数据的 pull request"）** 和 **Autonomous Pipeline Repair**（AI 发现故障、提出修复、人工批准）。
  - **Consume**：CoWork、Tableau / Power BI、Streamlit、Cortex Agent；**Adaptive Compute**（无需选 warehouse，按价格性能目标自动调整；讲者给出吞吐约比 Gen1 高 2.2 倍、比 Gen2 高 1.8 倍，DML 密集负载约 3.x 倍 / 1.5 倍）；还有预算与异常成本监控。

### 8.3 Horizon Catalog 三大支柱：**Discover → Protect → Trust**

**Discover：自动敏感数据分类（对应你的幻灯片）**
- 150+ 开箱即用分类器，覆盖 PII 与 PCI；可自建分类器。
- 在 **Trust Center** 创建 Classification Profile 之后，Snowflake **自动、周期性**扫描与更新，把敏感列**事先**标记出来，而不是等别人举报。

**Protect：基于标签的策略**
- 列脱敏很简单；难点是按行、按表的访问控制。传统做法是"用户→角色→授权"。
- 讲者介绍的做法：**给数据打标签，给用户也打标签**，策略写成"用户标签与数据标签匹配则放行"；人员调岗时只改用户标签，策略不用动。
- **关键问题：数据在 Snowflake 之外被访问时策略还生效吗？** 答案：生效。通过 Spark Connector（GA）与 Iceberg REST Scan Planning API，Horizon 先应用策略，再把过滤后的数据交给引擎。

**Trust：监控与审计**
- **Trust Monitor**：持续的数据质量监控与血缘；
- 无论查询来自 Snowflake 还是外部引擎，都记录到 **Access History**，供审计使用，覆盖 AI agent 的访问。

**截图**

![自动敏感数据分类，即你之前的那页，幻灯片第 27 页](images/Day1-精炼版/298-1.jpg)
*[5:43:32](https://youtu.be/msyDvZUYtxA?t=20612) 自动敏感数据分类，即你之前的那页，幻灯片第 27 页*

![标签式策略](images/Day1-精炼版/298-2.jpg)
*[5:45:10](https://youtu.be/msyDvZUYtxA?t=20710) 标签式策略*

![外部引擎的一致执行](images/Day1-精炼版/298-3.jpg)
*[5:46:22](https://youtu.be/msyDvZUYtxA?t=20782) 外部引擎的一致执行*


### 8.4 现场 Demo（三个引擎：Databricks、Snowflake、本地 Spark）
1. **Catalog-Linked Database**：Databricks 里由 Unity Catalog 管理的 Iceberg 表（`customer_account`），在 Snowflake 里读取并写入。
2. **Snowflake 托管 Iceberg 表**（`sensor_readings`）：授予权限、生成 PAT token，本地 Spark 读到 3 行，并成功写入。
3. **细粒度访问控制**：建 `full_access` 与 `restricted` 两个角色并配置脱敏/行策略。用 Scan Planning API 和 Spark Connector 两种方式，受限角色只看到 **2 行**，完整权限角色看到全部 **6 行**，结果一致。
- Q&A 里有人质疑行数，原因是同步有轻微延迟，最终为 17 行。

**截图**

![创建 CLD 与读取](images/Day1-精炼版/306-1.jpg)
*[5:51:19](https://youtu.be/msyDvZUYtxA?t=21079) 创建 CLD 与读取*

![受限角色 2 行 vs 完整角色 6 行](images/Day1-精炼版/306-2.jpg)
*[6:01:29](https://youtu.be/msyDvZUYtxA?t=21689) 受限角色 2 行 vs 完整角色 6 行*


---

## 9. 全天核心结论（一页版）

1. **AI 要靠数据基础**：数据与上下文、治理、成本可见性，比选哪个模型更决定能否规模化。
2. **语义统一**：Semantic View（指标怎么算）+ Business Ontology（业务含义）+ Cortex Sense（自动学习）三层配合，用同一定义喂给所有 agent。
3. **开放与互操作**：Iceberg V3 + Horizon（Polaris）= 一份数据、多个引擎；新建表默认 Zero-Ops，已有数据先 Connect，一条 SQL 即可逐步迁移。
4. **治理一次，到处生效**：自动分类 → 标签 → 基于标签的策略 → 外部引擎同样执行 → 统一审计。
5. **交易与分析合一**：Hybrid Tables 面向高并发低延迟；要完整 Postgres 能力用 Snowflake Postgres。
6. **构建方式变了**：CoCo / CoWork 用自然语言完成管道、仪表盘、Ontology、全栈应用，同时保持 Git、PR、dev→prod 等工程流程。

---

## 10. 与你之前问题相关的官方资料（敏感数据分类）

- 总览（含 AI mode 与限制）：https://docs.snowflake.com/en/user-guide/classify-intro
- 原生类别列表：https://docs.snowflake.com/en/user-guide/classify-native
- 自定义分类与打分规则：https://docs.snowflake.com/en/user-guide/classify-custom
- 在 Trust Center 配置：https://docs.snowflake.com/en/user-guide/classify-ui-trust-center
- 查看分类结果：https://docs.snowflake.com/en/user-guide/classify-results

> 视频里讲者只提到"150+ 分类器 + 自定义分类器 + 在 Trust Center 完成后自动周期性更新"，没有展开内部判定算法；判定逻辑请以上述官方文档为准。

---

## 与官方议程的核对结果

| 官方 Session | 字幕是否覆盖 | 说明 |
|---|---|---|
| Opening Keynote | ✅ | 内容一致；产品名侧重点略有差异（见 2 节开头的说明） |
| Hybrid Tables | ✅ | 一致；"10 倍"的口径见第 3 节备注 |
| 多引擎技术栈 | ✅ | Iceberg v3、Snowflake 托管存储、Horizon 跨引擎行列级控制、开放数据共享均有讲到 |
| 更低 TCO 的湖仓优化 | ✅ | 目录 / 存储 / compaction / 安全托管、Connect→Zero-Ops、IRC 开放，均一致 |
| Business Ontology 与 AI 上下文 | ✅ 且更多 | 官方摘要里的术语表与图谱、链接语义视图、Cortex Code 创建/导入均有演示；字幕还额外讲了 Horizon Context 与 Cortex Sense |
| App Runtime 全栈应用 | ✅（已按官方名称修正） | 我之前把它当成泛泛的"动手实验"，现已改为按官方主题整理 |
| Truly Open, Interoperable Lakehouse | ✅ | Horizon + Polaris、IRC 跨引擎读写、Spark 上的行列级策略均有 demo；**Trino** 上的策略执行在字幕中只在口头提到，demo 用的是 Spark |

另外，官方议程里没有的部分：开场说明（活动安排、实时翻译、证书）和各环节后的 Q&A，这些在 md 里是字幕独有的补充。

---

## 补充 A：各 Session 一句话总结

| Session | 一句话 |
|---|---|
| Keynote | AI 能不能规模化，取决于数据基础：统一含义（Ontology）、统一治理（Horizon）、可控成本；工具侧由 CoCo 与 CoWork 承接 |
| Hybrid Tables | 加一个 `HYBRID` 关键字，同一平台同时拿到事务级延迟与并发，代价是存储更贵、功能是子集 |
| 多引擎技术栈 | 把 4 份副本收敛成 1 份 Iceberg V3，策略挂在 Horizon，Spark 等引擎读取时同样被限制 |
| 更低 TCO 的湖仓 | Connect、Enhance、Zero-Ops 三档，一条 SQL 即可逐级迁移，Zero-Ops 运维最省 |
| Ontology 与 AI 上下文 | 三层上下文各管一段：Semantic View 管算法，Ontology 管含义，Cortex Sense 管自动学习 |
| App Runtime | 用自然语言驱动 CoCo，从描述到部署一个带审批流与 agent 的全栈应用，URL 固定、原地升级 |
| 开放 Lakehouse | 数据可以放任何地方，算力可以用任何引擎，Horizon 在中间统一发现、保护、监控 |

---

## 补充 B：全天关键数字速查

| 数字 | 含义 | 出处 |
|---|---|---|
| 9000+ | 使用 Snowflake AI 的客户数 | Keynote |
| 450+ | 今年已 GA 的功能数 | Keynote |
| 14 → 22 | 加入 Ontology 后 at-risk 账户数（70% 阈值是 agent 猜的，80% 是定义的） | Keynote demo |
| 10 种 / 3 个 / 4000+ 行 | 脏数据：区域拼写、区域数、数据行 | Pipeline Builder demo |
| 约 10 倍 | 大批量加载吞吐（Blob 先行，再异步入 FDB） | Hybrid Tables |
| ~3000 行/秒 | demo 中批量写入速度（讲者称可到数万行/秒） | Hybrid Tables |
| 93.7 QPS · P50 77 ms · P95 144 ms | 100 并发查询 demo（开启 stable path） | Hybrid Tables |
| 87% vs 82% | Skyhop 两个团队算出的载客率 | 多引擎技术栈 |
| 4 / 4 / 3 | 副本数 / 安全模型数 / 载客率定义数 | 多引擎技术栈 |
| 约 $23.3/TB/月 | Snowflake 托管 Iceberg 的 TCO 参考（待核对） | 多引擎技术栈 |
| 30+ 步 | 自管 Iceberg 表从零开始的设置步骤 | TCO 优化 |
| 25–30% | Zero-Ops 相对其他模式更便宜（讲者口径） | TCO 优化 |
| 约 10 倍 | 自动聚簇带来的扫描效率提升（讲者口径） | TCO 优化 |
| 24% / 50% / 83% | 困难问题准确率：外部 agent / 无语义模型 / 加 Cortex Sense | Ontology 与上下文 |
| 150+ | 开箱即用的敏感数据分类器 | 开放 Lakehouse |
| 2 行 vs 6 行 | 受限角色与完整角色在 Spark 上看到的行数 | 开放 Lakehouse demo |
| 约 2.2× / 1.8× | Adaptive Compute 吞吐相对 Gen1 / Gen2 | 开放 Lakehouse |

---

## 补充 C：术语表

| 术语 | 解释 |
|---|---|
| CoCo / Cortex Code | 面向构建者的 AI 编码助手，有 CLI、Desktop 和 Snowsight 入口 |
| CoWork | 面向业务用户的 AI 协作界面，可发布仪表盘并与之对话 |
| Business Ontology | 业务术语、实体、关系的受治理模型，链接到 Semantic View |
| Semantic View | 用 SQL 表达指标与维度的语义层对象 |
| Cortex Sense | 对账户内各类信号建索引、为 agent 补上下文的托管运行时（新产品） |
| Horizon Catalog | Snowflake 的统一目录与治理层，基于 Apache Polaris |
| IRC | Iceberg REST Catalog，外部引擎访问 Iceberg 的开放接口 |
| Catalog-Linked Database | 与外部 Iceberg 目录实时同步的数据库对象 |
| Deletion Vectors | Iceberg V3 的删除向量，避免产生大量小删除文件 |
| WAP | Write-Audit-Publish，数据的"拉取请求"：新数据先落分支、审核后发布 |
| Adaptive Compute | 无需选 warehouse，按价格性能目标自动调度的算力 |
| Ossie | 开放语义标准，Snowflake 与多家厂商共同发起，目标是让业务逻辑随数据走 |
| App Runtime | 在 Snowflake 内运行自定义应用的运行时，应用以 `app.yaml` 描述 |
| Trust Center | 配置敏感数据分类、查看治理状况的界面 |

---

## 补充 D：Q&A 汇总（字幕里被现场回答的问题）

**Hybrid Tables**
- Hybrid 与 Postgres 怎么选？要完整 Postgres（含 LISTEN/NOTIFY 等）选 Snowflake Postgres；要极低延迟、可接受功能子集选 Hybrid。
- FDB 与 Blob 总是同步吗？异步同步，不由用户控制，查询始终返回最新已提交数据。
- 哪个更快？简单点查和插入，Hybrid 更快；大扫描与复杂 CTE，标准表可能更好。行列数相同不决定胜负。
- 能和 Iceberg 结合吗？不能，存储机制不同（键值对 vs 文件）。
- 成本？存储高于标准表；计算仍按 warehouse 秒计费。
- Time Travel？支持，有限制。能否建 Stream？不能。Semantic View？讲者当场未确认。

**Business Ontology 与上下文**
- 如何构建 agent？CoCo 里有 Agent Studio skill，也可在 Workspaces 手建，或把定义放进代码仓库。
- 没有 Semantic View 时怎么办？没开 Cortex Sense 会直接说找不到；开启后回落到它学到的信号。
- 外部工具的本体文件能迁入吗？能上传常见开放本体标准文件；也可把文档交给 CoCo 抽取。
- 外部"综合" agent 如何调用？REST API、MCP，或用 CoWork Profiles 的 Agent Routing。

**为什么不直接写 prompt 代替 Ontology？** 多个 agent 里重复写同样的指令不可维护；大型组织的术语关系用文本既不准确也不一致。

---

## 补充 E：按角色的落地行动清单

| 角色 | 建议先做什么 |
|---|---|
| 数据工程师 | 选一个有 2 个以上引擎使用的业务域，用 Connect 挂接，再试 Zero-Ops 新表；用 Pipeline Builder skill 重写一条脏数据管道 |
| 平台 / 架构师 | 把策略搬到 Horizon，验证 Spark Connector 或 Scan Planning 下的行列级策略；用 4 周方案比较三档成本 |
| 安全与合规 | 在 Trust Center 建 classification profile，用标签策略取代按角色堆叠的策略；确认 Access History 覆盖外部引擎 |
| 分析与 BI | 先把核心指标写进 Semantic View，再用 Generate Ontology 起草业务本体，请业务专家审批 |
| 应用开发 | 按 App Runtime quickstart 跑一遍实验，再把已有 Streamlit 应用与 Cortex Agent 以 MCP 方式组合 |
| 管理者 | 用 Account Overview、预算和异常成本监控，先给 AI 工作负载设护栏 |

---
