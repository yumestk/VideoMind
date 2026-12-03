# 确定性 RAG Workflow 与 v12 Agent 对照草案

2026-11-26 · 待确认。Agent 基线为 `harness-v12` / `f5ce24162cb9b40cd095c28134f28ca259c70032`。对照使用冻结 `notes-quality-0.1`，接受同义表述。C01.3 的原评分及本次等价复核分别保留。 [C01.3 复核](eval-review-c01-capacity-v12-001.md)

比较跨视频笔记的两个完整流程。在相同材料、模型和验收边界下，观察 Agent 的自主查询、选读和纠错能否多交付有证据的必要目标，以及相应资源代价。候选 Workflow 仅用于评测，通过现有私有 Runner 入口接入。准备阶段只用 Development Set 或合成数据检查规则。C01、C03 的原题、Trace、锚点与历史失败不得用于选择 Workflow 的检索词、读窗、排序或装包参数。

## 最小 Workflow

| 步骤 | 固定规则与源码复用 |
| --- | --- |
| 任务与权限 | 沿用 `StudyTaskPreparationService` 冻结相同双讲范围、课程版本、NOTE 槽和硬预算，使用单独试验身份与空学习状态。沿用 `VideoAgentRunService` 的执行租约及 `StudyAgentSkills.initializeNote` 的 Skill 校验，正文按 v12 组装。 |
| 查询与检索 | 仅 `task.originalRequest().strip()` 一条查询。调用 `StudyEvidenceService.search`，由 `VideoKnowledgeRetriever.searchMaterials` 生成一次查询 Embedding，分别按获准材料、来源版本和 V1 索引检索。复用现有关键词补候选、余弦与关键词排序、每材料 Top 4 块。对候选不足保留现有 MySQL 回退；隔离索引服务不可用时，两臂按现有 Eval Runner 停批。记录实际检索路径。 |
| 排序与去重 | 用 `VideoEvidenceContextService.searchLeads` 的窗口及锚点词匹配排序。沿用块内相同模态的 30 秒近邻／重复文本抑制、块间与材料间轮转，以及版本化 `ref` 去重。与 Agent 一样截取前 12 个线索。按返回优先级取前 4 个不同锚点；两侧均有线索时，轮转先给每侧一次候选机会。跨材料相同文本仍保留独立来源 ID。 |
| 读取与装包 | 一次调用 `StudyEvidenceService.read`。复用前后 90 秒、每侧至多 6 段字幕及 1 条 OCR 和整批 14,000 的原文序列化估算上限。保留加入的完整窗口和重叠去重，按服务返回的材料、时间和 ID 顺序装包。记录容量延后及未选锚点。无可用窗口则结束并记录。 |
| 一次生成 | `DeepSeekChatClient.tools` 使用相同模型、原生消息协议及思考配置，仅暴露 v12 原样 `save_note` Schema，输出上限 4,096。沿用原系统 Prompt 和 Skill，附加 Workflow 宿主状态 `FINALIZE`，说明预读数据由同一原文服务提供、本次允许的引用来自该数据。预读原文用单独数据消息携带，无伪造的 assistant/tool 对话历史。完整请求走 `AiPromptBudget` 和 Call Ledger，完成输入、保存预留与执行代次检查后发送。 |
| 验收与交付 | 单轮响应只接受一个原生 `save_note`，沿用 `StudyAgentToolDispatcher.validate/execute` 和 `StudyArtifactService.saveAndDeliver`。验收引用集合取发出请求前实际装入的原文。沿用来源与权限校验、覆盖材料校验、候选幂等和同事务终态。参数、引用或结构错误照实记账并结束该例，保留拒绝及原始响应。 |

`VideoAgentWorkflowService` 的普通笔记路径可供参考，但其短流程合同、修订行为与跨视频 NOTE 不同。直接调用它无法保持同一成果验收口径。最小间接点是私有 Runner 取得任务的执行租约后复用上表组件。工作流保持 `BOUNDED_AGENT` 的任务合同，使权限、硬预算及输出验证不变，编排本身由试验入口决定。Agent 臂依旧走现有 `StudyAgentRuntime`。Workflow 新增的模型可见内容限于预读数据及其解释，需随实验清单冻结。

完整消息包含原系统消息、冻结任务、预读数据、原样保存 Schema 和宿主状态，按真实请求估算。上限沿用 v12 的 55,296 输入估算、96,000 累计治理 Token、既有时间限制。首存预留按完整请求估算加 4,096 输出及 512 余量计算。窗口已过整批校验但请求仍超预算时停止并记原因。没有数据进入请求的 `ref` 不进入保存白名单。记录一次 Embedding 的检索成本、读取与组装时长及一次生成的实际账本。批次环境、供应商及 UNKNOWN 停止规则沿用冻结 Runner；真实执行前另行确认金额上限。

源码入口均指向本地冻结副本。 [检索与原文读取](../../tmp/evals/notes-within-course-v12-001/source/server/src/main/java/com/example/server/service/StudyEvidenceService.java#L50) · [V1 检索与单次 Embedding](../../tmp/evals/notes-within-course-v12-001/source/server/src/main/java/com/example/server/service/VideoKnowledgeRetriever.java#L85) · [锚点去重](../../tmp/evals/notes-within-course-v12-001/source/server/src/main/java/com/example/server/service/VideoEvidenceContextService.java#L161) · [保存验收及事务](../../tmp/evals/notes-within-course-v12-001/source/server/src/main/java/com/example/server/service/StudyArtifactService.java#L146)

## 对照与资源公平性

- **主对照采用新配对。** 最小首批建议两道未用于编排设计的题，同题各跑 Workflow 一次、Agent 一次，共四个 Trial。两臂沿用 v12 同一三讲材料 SQL、47 点 V1 索引及原文版本，共用模型及参数、冻结题面、Rubric 和关闭 Rerank 的检索配置。每臂独立 Run、隔离课程和空学习状态。成对连续串行，交替两臂的先后顺序，保留全部结果。固定外层预算、费率口径和失败规则。记录供应商返回模型、缓存命中和实际运行时间，别名或后端模型漂移列为限制。正式执行前再确认样本及授权。
- **复用已有 Agent 结果适合低成本观察。** C01、C03 已有可审计的交付、语义评分和成本，适合将来只运行同题的 Workflow 并作历史对照。不同运行时段的供应商、缓存及请求随机性无法靠旧 Trace 对齐；而且题目和结果已知，结论应标为历史比较。若将来重跑这两题的双臂，可减少时间混杂，仍属于已观察案例的配对复测。旧结果保留为参考，未知案例用于评价外推。
- **资源作为对照结果。** 两臂共用外层治理与同一笔记验收，Workflow 固定一次搜索和一次生成，Agent 在同样上限内有更多动作机会，这是所测编排差异。按同题并列报告必要目标、事实正确性、引用语义支持、不确定性、正式交付及宿主状态。比较生成／Embedding Token、缓存、费用估算、活动／等待／总延迟及实际尝试，分别展示质量收益和额外资源；低成本但无成果的样本保留在分母。原生工具和宿主读窗分别计数，报告同一含义的资源指标。
- **结论边界。** 该设计估计固定 Workflow 与自主 Agent 的整体差异。固定查询、候选选择和纠错机会同时变化，不能独立归因到任一环节。同资源上限不保证同实际消耗。每例一次的配对只能定位机制或观察质量／成本变化，无法建立稳定提升或跨课程结论。语义先盲看成果和真实原文，再打开 Trace；参考事实来源和实际评分方式单独披露。

## 零付费可行性结果

用 `harness-v12` 的临时副本运行 **7 项检查，全部通过**。其中 5 项使用原有检索单元测试，覆盖课程查询只取一次向量、Qdrant 逐材料／版本过滤、排名及回退等既有逻辑。另 2 项使用合成双材料数据、临时 MySQL 和本机模拟 HTTP，走真实线索编排、读窗、原生请求构造、工具参数验收、引用验证与成果事务。向量检索输入由测试夹具模拟。

| 合成探针 | 观察结果 |
| --- | --- |
| 两侧各一个候选，生成引用已装包证据 | 2 个锚点读出 6 条原文，完整请求输入估算 10,429。一次模拟检索、一次模拟生成，保存为正式 NOTE，Run 结果随交付写入。 |
| 同输入，生成引用未装包原文 | 同样一次模拟检索、一次模拟生成。`UNREAD_REFERENCE` 拒绝，成果与 Run 结果均为空。 |

探针使用冻结生产组件，没有任务或材料来自 C01、C03。结果确认本地接口可接通；真实供应商对一次保存请求的执行、真实检索质量和业务收益均待对照。正式业务代码及历史成果未改动。 [合成探针日志](/tmp/vediomind-rag-workflow-probe.lTNTOC/probe.log)
