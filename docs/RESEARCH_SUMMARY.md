# VedioMind 研发总结

求职阶段冻结于 **`harness-v12`**，提交 **`f5ce24162cb9b40cd095c28134f28ca259c70032`**（2026-11-26），跨视频笔记 Runtime 为 **`bounded-study-v12`**。后续复盘以 Tag 中的源码与实验各自的冻结清单为准。暂缓事项见 [Backlog](BACKLOG.md)。

## 当前系统状态

| 链路 | 冻结版本中的能力与验证 |
| --- | --- |
| 视频处理与证据 | Vue 工作台支持本地分片直传、续传和去重。Spring Boot 经 RocketMQ 调度分析，本地视频并行执行 ASR 与抽帧、去重、OCR，外链入口读取平台字幕。MySQL 保存任务与版本化来源，MinIO 保存对象，Qdrant 保存可重建索引，Redis/Redisson 支持限流和并发控制。已有本机上传、解析及检索实测。 [异步链路](ASYNC_ANALYSIS_REFACTOR.md) · [当前架构与接口](../README.md) |
| 快速问答与笔记 | 助手按任务和范围路由快速问答、单视频笔记或跨视频深度笔记。跨视频 NOTE 先冻结学员、材料与版本、预算及输出槽，再进入有界工具循环。v12 由宿主预加载必读 Skill，模型自主搜索、选择读取和写笔记，宿主负责边界检查、条件补读与交付。 [分流入口](../server/src/main/java/com/example/server/service/AssistantDispatchService.java) · [有界循环](../server/src/main/java/com/example/server/service/StudyAgentRuntime.java) |
| 执行保障 | Checkpoint 与调用账本支持同指纹响应复用，执行代次隔离过期执行，结果未知的出网调用停止自动重投。保存按决策前可见原文验收，正式成果、Run 终态及完成事件在同一事务提交，可交付带缺口的部分笔记。权限、恢复、预算和并发边界有隔离回归，真实内容质量另见逐例审核。 [后端回归](experiment/fix-report-agent-backend-2026-11-25.md) · [课内评测](experiment/eval-report-notes-within-course-v12-001.md) |

## 研发历程索引

| 阶段 | 问题 | 采用方案与结论 | 设计、验证与源码入口 |
| --- | --- | --- | --- |
| 11-03 至 11-04 · Harness P0/P1 | 单视频会话如何扩展到课程范围，并保护学生自己的学习过程？ | 分离课程资源、个人学习会话和单次执行，先冻结任务契约，再落地所有权与授权。隔离测试验证资源归属和拒绝路径。 | [初始设计](architecture/study-agent-harness-v1.md) · [P0 契约](architecture/study-agent-p0-baseline-and-contract.md) · [P1 实现与验收](architecture/study-agent-p1-implementation.md) · [权限入口](../server/src/main/java/com/example/server/service/StudyAccessService.java) |
| 11-04 · P2 课程证据 | 跨视频检索如何保持来源、权限和上下文容量边界？ | 用冻结任务驱动按材料检索与读窗，区分线索和可引用原文，使用包含材料和版本的引用身份。回归覆盖邻域、全文回退及授权。 | [P2 实现与验收](architecture/study-agent-p2-implementation.md) · [任务准备](../server/src/main/java/com/example/server/service/StudyTaskPreparationService.java) · [搜索和读窗](../server/src/main/java/com/example/server/service/StudyEvidenceService.java) |
| 11-04 · P3/P4 执行与交付 | 如何允许模型自主决策，同时控制重试、预算和持久化副作用？ | 采用原生工具的有界循环、持久 Checkpoint、调用账本与确定性笔记验收。先完成执行治理，再接入工具和私人笔记。 | [P3 治理](architecture/study-agent-p3-implementation.md) · [P4 工具与成果](architecture/study-agent-p4-implementation.md) · [调用账本](../server/src/main/java/com/example/server/service/ai/AiCallLedger.java) · [成果交付](../server/src/main/java/com/example/server/service/StudyArtifactService.java) |
| 11-13 至 11-25 · Development Set 与 v9 | 早期试跑用完预算仍未保存，读窗超限、同轮引用和终态竞争也会中断交付。 | 增加读取及保存预留，保留延后窗口与部分交付。冻结决策前模型可见的引用集合，按决策轮计纠错，并收紧交付事务及任务接管。v9 的 N01 走通部分交付，N02 取得原文后仍卡在参数契约。 | [早期分阶段修复](../evals/runs/notes-hardening-20261115/REPORT.md) · [恢复回放](../evals/runs/notes-recovery-20261115/REPORT.md) · [定点修复](experiment/fix-report-agent-backend-2026-11-25.md) · [006 实测](experiment/eval-report-bounded-study-v9-006.md) · [Run 控制](../server/src/main/java/com/example/server/service/StudyRunControl.java) |
| 11-26 · T1 / v10 | 通用错误无法指出保存字段错层或对应的未读引用。 | 保留工具契约和整批准入，提供稳定错误类型、JSON Pointer 和修正提示。007 观察到模型修正未读主张，006 的字段错层未重现。 | [006 失败原样](experiment/eval-report-bounded-study-v9-006.md#n02) · [007 实测](experiment/eval-report-bounded-study-v10-t1-007.md) · [工具验收](../server/src/main/java/com/example/server/service/StudyAgentToolDispatcher.java) · [错误反馈](../server/src/main/java/com/example/server/service/StudyToolFeedback.java) |
| 11-26 · B1-B / v11 | 已经发现的关键来源在首读后仍缺原文，收尾前再问模型会消耗一次决策。 | 从 B1-A 的模型选择改为宿主一次限时补读，区分已选延后与从未选读，只有通过容量与首存预留的原文才装入请求。008 实际补齐第 14 讲证据。 | [ADR-0029](adr/0029-use-host-led-bounded-evidence-supplement.md) · [008 实测](experiment/eval-report-bounded-study-v11-b1b-008.md) · [补读实现](../server/src/main/java/com/example/server/service/StudyHostSupplement.java) |
| 11-26 · S2 / v12 | 跨视频 NOTE 的必读 Skill 已确定，单独调用工具加载占用执行机会。 | 宿主在首轮前校验并加载原版 `course-notes`，用初始化 Checkpoint 记录，保留五个业务工具。009 首轮直接搜索，三轮交付，补读因两讲已有原文跳过。 | [设计与离线回放](experiment/eval-design-s2-host-load-course-notes-2026-11-26.md) · [009 实测](experiment/eval-report-bounded-study-v12-s2-009.md) · [Skill 加载](../server/src/main/java/com/example/server/service/StudyAgentSkills.java) · [Runtime 资源契约](../server/src/main/java/com/example/server/service/StudyAgentSpec.java) |
| 11-26 · 课内新任务 | 开发案例反复参与设计，能否在同课程的新题中得到有依据的完整内容？ | N01–N03 归入 Development Set。对 C01/C03 冻结七项必要事实和多维 Rubric，先复核成果再查 Trace。两题均交付，完整内容 0/2。追加核定 C01.3 的等价措辞，保留原评分。 | [Dataset 审查](experiment/generalization-prep-bounded-study-v12.md) · [证据审核](experiment/c01-c03-ai-evidence-review-v12.md) · [评测报告](experiment/eval-report-notes-within-course-v12-001.md) · [追加复核](experiment/eval-review-c01-capacity-v12-001.md) |
| 11-26 · Workflow 历史对照 | 固定编排与自主循环的质量及成本差异有多大？ | 在私有 Runner 复用同一证据与保存契约，固定原题检索、选窗及一次生成。修复账本停批边界后执行两个 Workflow Trial。Workflow 成本较低，Agent 在两题中完整覆盖更多必要事实。 | [对照设计](experiment/eval-design-workflow-vs-agent-v12.md) · [原停批记录](experiment/eval-preflight-stop-workflow-v12-001.md) · [最终报告](experiment/eval-report-workflow-v12-001-guard-r1.md) · [私有 Workflow 入口](../tmp/evals/notes-workflow-v12-001-guard-r1/source/evals/WorkflowTrial.java) |

## 关键实验索引

历史单视频 RAG 与后期跨视频笔记使用各自的题集、索引和评估口径。009 及课内对照沿用冻结的 V1 索引，历史 RAG v3 的指标只属于其消融配置。两类题集中的 C01/C03 编号各自独立。

| 编号／配置 | 测量对象 | 关键结果与结论边界 | 原始报告 |
| --- | --- | --- | --- |
| 历史上传 · 2026-11-22 | HTTP 分片、超时恢复、断点续传与 SHA-256 去重 | 130 MiB 五片。两种注入故障均恢复且回读一致，续传未重传已完成三片，重复上传保留一个有效对象。限本机夹具，未测浏览器 CORS、生产认证或 GB 级成功率。 | [上传实测](experiment/eval-report-upload.md) |
| 历史多模态 v1/v2 · 2026-11-22 | 同一约 90 分钟视频的 ASR、抽帧及 OCR | PCM 就绪后的并行墙钟 **1,120.390 → 254.413 s**，v2 为五路 ASR、六路 OCR。同一视频单次配置对比，时延会随素材与环境变化。 | [原基线](experiment/eval-report.md#多模态解析) · [解析 v2](experiment/eval-report-multimodal-v2.md) |
| 历史长视频 RAG v1/v2 · 2026-11-22 | 单视频 30 道锁定题、窗口粒度与混合排序 | v1 混合 K=4 命中 **30/30**，平均估算输入 **53,290**。v2 最终混合 K=6 为 **29/30**、**29,822**，跨章节最终原文全覆盖 **8/10**。两代块粒度和 K 不同，测的是检索与装包。 | [v1 对照](experiment/eval-report.md#长视频-rag) · [v2 消融](experiment/eval-report-v2.md) |
| 历史 RAG v3 · 2026-11-22 | 同一 30 题的紧凑装包、精排及覆盖保护 | 最终组 Hit@6 **29/30**，MRR **0.7500**，跨章节原文全覆盖 **10/10**，平均估算输入 **23,325**。视觉组下降至 9/10，部分预定目标未达。该实验只测检索和装包。 | [v3 四组对照](experiment/eval-report-v3.md) |
| 历史 Agent E2E · 2026-11-23 | 9 道快速问答、1 份单视频笔记、1 份课程笔记及确定性守卫 | 首次结构和引用同过 **9/11**，末次 **10/11**，已保存引用身份合规 **55/55**。两份笔记均为 PARTIAL。引用合规验证的是来源、可见性与时间戳，语义支持另评。 | [真实生成与守卫](experiment/eval-report-agent-e2e.md) |
| Development · 001–006，早期至 v9 | N01/N02/N03 的探索、首读、保存与恢复 | 001 **0/3 交付**。004 v7 仅 N03 宿主成功。005 在冻结检查停批，未运行。006 v9 N01/N03 部分交付，N02 首读恢复后仍因契约失败。题目已参与优化。 | [001](../evals/runs/notes-exploration-001/REPORT.md) · [002](../evals/runs/notes-exploration-002/REPORT.md) · [003](../evals/runs/notes-exploration-003/REPORT.md) · [004](../evals/runs/notes-exploration-004/REPORT.md) · [005](experiment/eval-report-bounded-study-v9-005.md) · [006](experiment/eval-report-bounded-study-v9-006.md) |
| Development · 006–009，v9 → v12 | 同一 N02 对照 T1、B1-B 和 S2 | 决策轮 **6／5／4／3**，保存拒绝 **3／1／0／0**，交付状态 **FAILED／PARTIAL／SUCCEEDED／SUCCEEDED**。每版一次，保留模型、硬预算、材料与检索配置，搜索与缓存有差异。 | [006 v9](experiment/eval-report-bounded-study-v9-006.md) · [007 v10](experiment/eval-report-bounded-study-v10-t1-007.md) · [008 v11](experiment/eval-report-bounded-study-v11-b1b-008.md) · [009 v12](experiment/eval-report-bounded-study-v12-s2-009.md) |
| 当前 v12 · `notes-within-course-v12-001` | C01/C03 课内新题和七项必要事实 | 交付 **2/2**，完整内容 **0/2**。C01.3 追加复核为 FULL，仍保留原评分。仅有两道课内题，参考及结果均为 AI 辅助审核。 | [Agent 评测与 Trace](experiment/eval-report-notes-within-course-v12-001.md) · [追加复核](experiment/eval-review-c01-capacity-v12-001.md) |
| 当前 v12 · `notes-workflow-v12-001-guard-r1` | 同两题的单轮固定 Workflow 对历史 Agent | 同为 **2/2 交付、0/2 完整内容**。Workflow **2** 次生成、峰值全未缓存估算 **¥0.048139**，历史 Agent 为 **9** 次、**¥0.192839**。Agent 在 C01/C03 分别多完整覆盖一项／两项。历史对照、每臂每题一次，费用非账单。 | [双臂质量与资源](experiment/eval-report-workflow-v12-001-guard-r1.md) · [原始 Trace 索引](../tmp/evals/notes-workflow-v12-001-guard-r1/TRACE_INDEX.md) |

## 最终架构结论

- **编排取舍。** 固定 Workflow 适合检索路径明确、一次装包能提供所需证据的任务。跨材料、证据分散或可能需要修正时，自主查询和选窗有价值，代价是额外请求和更长历史。C03 支持这一机制解释，两题的历史对照不足以确定自动路由阈值。
- **交付与语义。** 冻结快照、账本、代次校验和事务保护的是副作用与交付一致性。宿主成功、合法引用、事实正确和目标完整需要分别查证。课内 C03 宿主成功且仍有语义缺口。
- **证据链。** 按“候选线索 → 选窗 → 实际可见原文 → 最终引用 → 主张支持”定位遗漏。B1-B 只处理强来源缺口，两侧都有原文时仍可能漏掉关键步骤或限定条件。C01/C03 的 Agent 都走了这一跳过分支，软收尾仍保留了首存但缩短了继续探索的空间。
- **边界。** 跨视频深度交付目前是 NOTE。运行主要读取字幕及已入库 OCR，没有在笔记循环中主动查看原始画面。当前真实质量证据限于开发样本和同课程两道新题。尚未验证跨课程泛化、语义完备性保证或更强 Workflow 的收益。

## 项目复盘导航

| 主题 | 推荐阅读顺序 |
| --- | --- |
| 整体架构与核心调用链 | [README](../README.md) → [助手路由](../server/src/main/java/com/example/server/service/AssistantDispatchService.java) → [视频分析消费者](../server/src/main/java/com/example/server/consumer/VideoAnalysisConsumer.java) |
| 视频处理与多模态证据检索 | [异步分析链路](ASYNC_ANALYSIS_REFACTOR.md) → [关键帧与 OCR](../server/src/main/java/com/example/server/service/VisualEvidenceService.java) → [版本化索引](adr/0018-build-a-versioned-long-video-knowledge-index.md) → [检索实现](../server/src/main/java/com/example/server/service/VideoKnowledgeRetriever.java) |
| Agent Runtime 与 Context Engineering | [P4 工具与成果](architecture/study-agent-p4-implementation.md) → [有界决策循环](../server/src/main/java/com/example/server/service/StudyAgentRuntime.java) → [请求估算](../server/src/main/java/com/example/server/service/ai/AiPromptBudget.java) → [宿主补读 ADR](adr/0029-use-host-led-bounded-evidence-supplement.md) |
| 分布式可靠性与任务治理 | [RocketMQ 事务消息 ADR](adr/0001-use-rocketmq-transactional-messages.md) → [任务接管](../server/src/main/java/com/example/server/service/BackgroundTaskRecoveryService.java) → [调用账本](../server/src/main/java/com/example/server/service/ai/AiCallLedger.java) → [原子交付](../server/src/main/java/com/example/server/service/StudyArtifactService.java) |
| Eval、实验设计与架构取舍 | [Eval 方法论](../evals/METHODOLOGY.md) → [v12 课内评测](experiment/eval-report-notes-within-course-v12-001.md) → [Workflow 历史对照](experiment/eval-report-workflow-v12-001-guard-r1.md) |
