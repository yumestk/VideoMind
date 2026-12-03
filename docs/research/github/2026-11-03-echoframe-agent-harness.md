# EchoFrame Agent Harness 调研与学生复习场景映射

调研日期：2026-11-03（Asia/Shanghai）。

研究对象：[blackirlsama/EchoFrame](https://github.com/blackirlsama/EchoFrame)，固定源码提交 [c6f9c5a](https://github.com/blackirlsama/EchoFrame/tree/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b)。

范围：静态审阅源码、资源配置、前端入口与测试断言。未启动完整应用、未运行其测试、未调用真实模型。本地业务代码未修改。目标是借鉴视频平台与 Agent 设计，用于学生期末复习原型，不以实际公网运营为前提。

## 结论

EchoFrame 值得借鉴的是把 Agent 组织成受控运行时：先明确任务，再由模型选择下一步，宿主执行工具、维护证据并决定能否交付。它采用 Java / Spring Boot 自建这一套机制，核心执行链路未依赖 LangGraph、Spring AI 等 Agent 编排框架。一个主决策循环之外还有准备、视觉和后台反馈模型调用，不宜描述为 Planner / Executor / Critic 三个 Agent 协作。

面向学生的迁移需要改变任务、材料范围、工具、学习状态和成果验收。仅替换系统提示词，不能获得课程复习、学生作答、查漏补缺等业务能力。

VedioMind 已有字幕、OCR、视频检索、引用快照、任务预算和检查点。可以在现有单体中组织学习 Harness，复用这些能力；是否独立部署不影响 Harness 的核心机制。

## 1. 产品和服务边界

- 视频业务后端：上传、播放、分类、搜索、弹幕、评论和用户互动。
- 独立 Agent 服务：通过鉴权业务接口读取数据，分析反馈、理解采样画面、生成报告与互动草稿。
- 前端：视频页面提供创作者助手，Agent 页面提供任务与历史；SSE 展示任务进度和最终结果。
- Trace Studio：支持导入日志作离线分析；不能把它描述为已经接通在线 Trace 查询的运维平台。

出处：[项目说明](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/README.md)、[架构说明](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/docs/ARCHITECTURE.md)。

## 2. 从请求到模型循环

~~~mermaid
flowchart TD
    U[用户消息与当前视频环境] --> P[身份校验与任务准备]
    P -->|条件不足| Q[澄清并等待新请求]
    P -->|FAQ 命中| F[直接交付]
    P -->|条件齐全| T[固定 PreparedTask]
    T --> C[组装本轮上下文与可用工具]
    C --> M[模型决策]
    M -->|调用工具| A[工具准入 参数 权限与预算检查]
    A --> X[执行可信 Java Handler]
    X --> O[保存工具结果与证据]
    O -->|结果就绪| C
    O -->|后台任务未完成| W[持久化等待状态]
    W -->|后台完成并恢复| C
    M -->|回答或澄清| V[交付验收]
    O -->|工具已有最终产物| V
    V --> D[正式记录与前端事件]
~~~

准备阶段优先规则解析，必要时才使用理解和意图模型；情绪识别可选。页面视频标题与播放位置是环境资料，不直接等于已读取内容。后端补全页面元数据，维护当前会话的指代对象，并校验任务条件。

PreparedTask 保存原问题、准备后的问题、任务类型、明确的数据条件、调用者范围、工具注册快照、资源版本、截止时间和调用限额。模型改写不能授予权限，也不能悄悄改变已经固定的视频或时间范围。

TaskAssembler 固定 Skill 版本及内容指纹、工具 Schema 指纹与 Prompt 显式版本。恢复时检查版本，不一致报 RESOURCE_VERSION_MISMATCH。Prompt 并非全部按内容 hash 固定，也没有证明任意工具实现升级后可以无缝恢复旧任务。

出处：[RequestOrchestrator:30](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/runtime/RequestOrchestrator.java#L30)、[PreparationService:58](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/preparation/PreparationService.java#L58)、[TaskAssembler:26](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/application/TaskAssembler.java#L26)。

## 3. Harness 与模型分别负责什么

AgentRuntime 每轮创建 ModelContext，调用 ModelPort，处理 TOOL、ANSWER、CLARIFY。DeepSeek 适配器使用原生 messages / tools / tool_calls，保留调用 ID 与工具结果配对关系。支持同轮 2–4 个受限读取调用，但实际串行执行，不是并行多 Agent。

RuntimeHarness 包装各执行阶段，统一挂接 Hook、Transform、Trace、checkpoint、超时和取消。HarnessSession 管理单个 Run 的生命周期，正常、异常和取消共用终态控制。模型可以提出行动，正式状态、访问权限、预算和交付条件由代码决定。

重复成功的同名同参数工具调用会因 NO_PROGRESS 停止。可恢复工具错误回到模型供下一轮调整；同一工具连续失败有上限，入参纠错最多两次。轮数耗尽后，已有证据且允许收尾时移除工具，仅整理已有信息；仍须通过交付检查。

出处：[AgentRuntime:92](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/runtime/AgentRuntime.java#L92)、[RuntimeHarness:41](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/harness/RuntimeHarness.java#L41)、[DeepSeekHarnessModel:26](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/model/deepseek/DeepSeekHarnessModel.java#L26)。

## 4. Skill 与 Tool：渐进披露和执行准入一致

当前有 7 个资源 Skill、13 个 Java 工具。默认可见的通用工具是 list_skills、read_skill、read_result、read_history。视频分析、业务查询、反馈分析、报告和互动草稿等业务工具需先激活对应 Skill。

SkillCatalog 从 classpath 加载 skill.json、SKILL.md 和声明的参考文档；ToolCatalog 加载工具 Schema；ToolRegistry 校验 Schema、Java Handler 和 Skill 引用相互匹配。read_skill 返回能力说明及工具 Schema，并激活该 Skill。下一轮暴露相应工具；执行时再次检查，不能通过猜出工具名绕过。

Skill 是受控文档与工具集合，不是子 Agent、MCP 服务或可执行脚本沙箱。资源为启动时快照，Java 工具是进程内可信代码。ToolArguments 只实现明确的小型 Schema 子集，不能当成完整 JSON Schema 引擎。

Skill 激活与数据授权是两层检查：激活不能扩大 owner/videoIds、已确认对象、来源与时间范围。ToolContext 只给工具必要能力；工具结果注册证据时再次检查范围。

出处：[ToolRegistry:15](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/tool/ToolRegistry.java#L15)、[ReadSkillTool:25](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/tool/builtin/ReadSkillTool.java#L25)、[ToolDispatcher:47](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/tool/ToolDispatcher.java#L47)。

## 5. 上下文管理

HarnessContextBuilder 按原生消息角色组装系统指令、少量近期历史、当前问题、已确认条件、当前页面与工具结果。默认近期窗口最多四条历史消息，并按完整 Run 移除旧轮次；更早历史按需 read_history。

大结果通过 read_result 分页；参考文档通过声明别名按需读取。工具调用与结果按执行记录配对，不靠相同文本猜测关联。构建的是一次性模型视图，不修改已经持久化的原始记录和证据。

默认输入检查为 98,304 字节，不是模型 tokenizer 的精确 Token 上限。可裁剪旧历史，但必要任务与证据仍超过限制会直接失败。ModelBudget 的累计费用额度与单次请求上下文字节限制是两个不同约束。

出处：[HarnessContextBuilder:29](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/model/HarnessContextBuilder.java#L29)、[ModelContextBuilder:20](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/model/ModelContextBuilder.java#L20)、[ContextPolicy](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/model/ContextPolicy.java)。

## 6. 证据与交付：把“完成”落实为检查

宿主为事实创建证据 ID，绑定 Run 与访问者。最终答案只能使用本轮可访问证据。数据任务需要证据；普通 conversation 允许无业务证据。代码校验所选来源的覆盖与真实报告是否已持久化。

非报告反馈分析要求从 offset=0 连续读完全部顶层主题；宿主从真实工具记录重建读取覆盖，不能仅凭 READY、摘要或最后一页声称已读完。报告则由代码读取资产并渲染，不依赖模型编造已生成的链接。

这是结构、归属、范围、覆盖与产物验收，不能证明模型结论语义正确。反馈每个成员都被分组，不等于分组和归纳正确。迁移到复习场景后仍需题目正确性、评分依据与知识点覆盖评估。

出处：[DeliveryService:47](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/application/DeliveryService.java#L47)、[AnalysisExecutionPolicy:35](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/application/AnalysisExecutionPolicy.java#L35)、[BusinessEvidencePolicy](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/application/BusinessEvidencePolicy.java)。

## 7. 后台分析与恢复的精确边界

当前反馈链路是：激活 Skill → 按来源需要读取视频 → analyze_feedback → PENDING / WAITING_OPERATION → 后台快照、分批分类和层级归并 → READY → read_result 或 create_feedback_report → 交付。

主 Run 持久化等待后才派发后台工作。后台完成后，Coordinator 用 READY ToolResult 替换原来的 PENDING 观察结果，再带着原 Skill、工具历史、预算与 Trace 续接模型循环。

| 状态或机制 | 实际语义 |
| --- | --- |
| 已完成 Run | 可读取持久结果 |
| QUEUED | 重启后可以重新调度 |
| 普通 RUNNING | 重启后失败为 RUNNER_LOST，不自动重放任意工具 |
| WAITING_OPERATION | 保存续接数据，可恢复专门的后台反馈分析 |
| MySQL Run 存储 | 使用单写实例锁，第二个写实例不能同时启动 |
| 后台租约与 fence | 过期工作可重领，旧 worker 不能提交新结果 |
| 外部模型调用 | 新租约仍可能再次调用，不能保证供应商只收费一次 |

普通 Run 默认 6 轮、16 次模型调用、64,000 Token；普通配置总时限 30 秒，DeepSeek profile 覆盖为 120 秒。后台反馈分析有独立预算，默认 20,000 原文单位、64 MiB 快照、2000 次模型调用、1600 万 Token、1 小时，不能把所有模型工作笼统说成共用单个 64k 限额，也不应照抄到学生交互。

ModelBudget 在出网前预留额度，usage 完整回报后结算。网络异常或未知 usage 保留预留，避免把不确定调用当成免费。额度控制不是准确金额计费。

出处：[FeedbackOperationCoordinator:26](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/application/FeedbackOperationCoordinator.java#L26)、[MysqlRunRepository:427](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/adapters/storage/MysqlRunRepository.java#L427)、[LoopPolicy](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/runtime/control/LoopPolicy.java)、[ModelBudget:26](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/runtime/control/ModelBudget.java#L26)、[FeedbackPolicy](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/feedback/FeedbackPolicy.java)。

## 8. 可观测性、取消和测试

RuntimeHarness.stage 贯穿准备、模型、工具与交付，生成 OpenTelemetry Span，跨线程传递上下文，记录耗时、用量、状态和失败点。模型、视频工作、SSE、维护与终止使用隔离执行资源。终态、正式回答、最终事件等在持久层事务中提交，避免界面已显示成功但正式记录不一致。

SSE 提供进度与事件回放，断开订阅不自动取消任务；取消有独立控制。模型请求本身显式为非逐 Token 流式。Trace 本地 spool + 后台输出有容量与重复边界，不能声称所有日志绝不丢或 exactly-once。

仓库有渐进工具、上下文、恢复、取消、预算等工程测试与评测脚手架。脚本模型基线的 7 个工程绑定不代表真实模型语义成功率；24 条场景清单仍有 draft。真实模型样例绑定旧提交和特定环境，不能直接外推到本次快照。此次只审阅这些断言，没有重新运行。

出处：[HarnessSession](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/harness/HarnessSession.java)、[SseEventStreams](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/src/main/java/com/tianmu/agent/api/SseEventStreams.java)、[工程与真实质量说明](https://github.com/blackirlsama/EchoFrame/blob/c6f9c5a75f7e51a1cd3453a7b8a1557f4eec081b/tianmu-agent/eval/README.md)。

## 9. 文档和源码差异

- Agent README 仍有 create_danmaku_report、query_video_comments 等旧工具名，当前应按注册表和 Handler 判断。
- README 的 5000 原文、串行且不支持后台续跑描述落后于当前 FeedbackAnalysisService 与 WAITING_OPERATION。
- 早期架构文档中的直播 Skill 名、requiresSkill 属性与现行目录和 AgentTool.Exposure 不一致。
- 系统提示词也保留部分旧互动入口描述，现行工具准入与新 Skill 路径优先。
- 当前根 docs/ARCHITECTURE.md 的统一后台反馈链路较贴近源码；不宜因此判断全部文档都不可信。

## 10. 与 VedioMind 的实际差异

| 维度 | EchoFrame | VedioMind 当前 |
| --- | --- | --- |
| 执行模型 | 模型选择工具，宿主控制循环 | 固定检索、笔记、按 gaps 补检，最多两轮 |
| 工具目录 | 资源 Schema + Java Handler + Skill 激活 | 固定服务调用，尚无模型自主工具协议 |
| 任务范围 | PreparedTask 固定对象、来源和资源版本 | 单 mediaId + VideoContext 版本 |
| 证据 | 业务事实、反馈资产、报告和采样画面 | 原始字幕、OCR、片段与引用快照 |
| 长任务 | 特定后台操作可持久等待和续接 | MQ、步骤检查点、额度等待与阶段恢复 |
| 成本 | 主循环和后台反馈有不同预算 | 3 次生成、6 次检索、首次执行后 120 秒 |
| 学习闭环 | 创作者分析与互动草稿 | 笔记和按需自测，尚无作答、判分和薄弱点记录 |

本地依据：[实际学习循环](/Users/yumestk/code/VedioMind/server/src/main/java/com/example/server/service/VideoAgentWorkflowService.java:70)、[预算与检查点](/Users/yumestk/code/VedioMind/server/src/main/java/com/example/server/service/VideoAgentRunService.java:25)、[任务恢复](/Users/yumestk/code/VedioMind/server/src/main/java/com/example/server/service/BackgroundTaskRecoveryService.java:80)、[当前自测结构](/Users/yumestk/code/VedioMind/server/src/main/java/com/example/server/dto/VideoAgentResult.java:30)。

VedioMind 首份可用笔记生成后，补充阶段异常可能终止为 PARTIAL；不是所有失败都继续自动重试。引用 ID 校验也不等于语义证明。模型成功但本地尚未保存时崩溃，仍可能产生重复付费窗口。

## 11. 面向期末复习的迁移建议

先以一门课、一组演示视频、用户指定章节或手工考纲形成闭环。保留视频浏览、搜索、合集和播放器交互；把助手目标改为理解、练习与复习成果。

| 原设计 | 学生产品中的对应物 |
| --- | --- |
| 创作者身份与本人视频 | 学生身份、可观看课程与个人学习空间 |
| 当前视频、日期、反馈来源 | 当前课程、视频、播放位置、章节与考纲范围 |
| 反馈主题和报告 | 知识点、笔记、题目、学生回答与复习计划 |
| 报告已生成的存储回执 | 笔记或练习已保存的真实回执 |
| 已读全部反馈主题 | 请求知识范围的覆盖、实际题目作答与反馈记录 |
| 评论发布确认 | 按写入影响决定确认，普通私人笔记不必强加确认 |

可作为讨论起点的少量工具：课程材料检索、读取片段、保存笔记、生成练习、记录作答、读取学习进度。名称和 Schema 尚未定案，不是现有实现。判分需要评分依据和可核验答案；客观判断由代码承担，开放题评语可由模型辅助。

建议先迁移：任务范围固定、受控工具准入、上下文按需读取、证据与真实产物验收、明确预算与停止状态。已有 MQ 和检查点可复用。普通提问继续保留短链路与全文能放下先全文、超预算再检索的策略。

面向复习的长任务应拆成有界子任务和可保存的学习状态。无需在一次无限 Agent 循环中完成整门课，也无需因为原项目有独立服务、Kafka Trace 或全量评论归并而同步引入这些组件。

最小演示主线：选择课程 → 观看并提问 → 根据指定范围生成笔记 → 出题并等待学生作答 → 给出有依据的反馈 → 定位需要重看的视频片段。学生作答等待应持久化学习状态，释放正在执行的模型任务。

验证这一主线时，应把工程正确性与学习质量分开：权限、参数、取消和恢复属于工程测试；题目是否有答案、判分是否合理、引用能否支持解释、是否覆盖用户指定章节，需要真实课程样例和人工标注。
