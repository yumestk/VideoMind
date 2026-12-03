# Study Agent P0：基线、任务契约与实施决策

- 日期：2026-11-03。状态：P0 完成，P1 尚未开始。
- 范围：[实现计划](../plans/2026-11-03-study-agent-harness-plan.md) 的 P0。本阶段不修改业务接口、运行流程、数据库结构或现有数据。
- 交付：回归基线、任务/交付/状态/预算契约、合成课程样例、只读盘点脚本和实际报告、已确认决策及 P1 数据处理边界。

## 1. 当前实现基线

| 能力 | 当前代码事实 | 回归入口 |
| --- | --- | --- |
| 普通问答 | 原文放得下优先全文，超预算转检索；事实来自字幕；保留必要追问关系 | VideoQuestionServiceTest、VideoConversationServiceTest |
| 简明笔记 | 固定检索与笔记流程，gaps 驱动一次补检索，最多两轮；没有强制 Planner/Executor/Critic | VideoAgentWorkflowServiceTest |
| 按需自测 | 明确要求才在结果中生成至多三道题；当前题目和答案一起返回，尚无真实提交与计分业务 | VideoAgentWorkflowServiceTest.optionalQuizIsGeneratedOnlyOnRequest |
| 引用和边界 | 验证原文 ID，检索后补邻域，按类型去重、保留完整窗口；单视频跳转 | VideoEvidenceContextServiceTest、VideoQuestionServiceTest、前端 contentTimeline/externalVideoEmbed 测试 |
| 调用与上下文 | Run 3 次生成、6 次检索；首次执行起固定 120 秒；上下文预算估算；usage 已有未知标志 | VideoAgentBudgetPersistenceTest、AiPromptBudgetTest、DeepSeekChatClientTest |
| 快照和恢复 | Run/Step 保存检索与笔记检查点；MQ 重复投递/恢复保留累计次数；额度等待不吃失败重试 | BackgroundTaskRecoveryServiceTest、VideoAgentWorkflowServiceTest |
| 交付和隔离 | 结构/引用验收，已有可用笔记时可 PARTIAL；身份来自 Spring Security，资源主要按媒体作者隔离 | VideoAgentRunServiceTest、SecurityIntegrationTest |

边界：当前没有原生自主工具协议、课程/学生学习空间、独立成果槽、真实答卷、调用级 Token 预留账本或活动/等待时间拆分。上述新能力的验收不能由现有测试代替。

另一个成本入口是 AssistantModeRouter：AUTO 模式可能单独调用模型。现有路由调用不受笔记 Run 的 3 次生成计数覆盖；P3 必须把准备/路由的实际尝试纳入同一请求的费用记录，不能只统计主循环。

## 2. 本次实际验证结果

| 检查 | 结果与边界 |
| --- | --- |
| 后端完整测试 `cd server && ./mvnw -q test` | 43 个测试类，201 项：200 通过，0 失败/错误，1 跳过 |
| 跳过项 | AuthMigrationMySqlTest：未配置专用测试库环境；本次不将其列为 Flyway/MySQL 集成验证通过 |
| 前端测试 | Node 24.22.1 下 22/22 通过 |
| 前端构建 | 同一 Node 24 环境下构建通过 |
| 环境问题 | 默认 shell Node 18.20.8 运行前端测试时 7 项失败，主要为缺少 crypto.randomUUID；换 Node 24 后全过，未修改前端生产代码 |
| 只读审计脚本 | 实际本地库审计成功，事务 read_only=1；无 Spring/MQ/AI 进程启动 |
| 审计脚本自检 | 独立临时 MySQL 库中验证缺归属、孤儿、跨媒体关联、缺时间线、隐私、预览上限，以及写入被只读事务拒绝；结束删除临时库 |

后端日志位于忽略的 server/target/study-agent-p0-test.log，JUnit 结果位于 server/target/surefire-reports。测试模型均为已有桩/本地测试；没有为本阶段调用真实付费模型。测试通过不代表真实课程学习效果已经验证。

引用相关自动化覆盖数据映射和官方链接构建，不作为浏览器真实播放器点击验收；该人工场景留在后续前端阶段。

## 3. 冻结的任务契约：study-task-v1

这是 P2/P3 实现的输入与持久化要求，目前只冻结规格，不预先生成未使用的 Java DTO。

### 3.1 准备结果与身份范围

准备结果只有 READY 或 NEEDS_INPUT。缺少关键条件先保存草稿，可不创建 Run；执行中需要补条件时结束为 NEEDS_INPUT，补充后新建任务。

| 字段 | 类型/约束 | 来源 |
| --- | --- | --- |
| contractVersion | 固定 study-task-v1 | 宿主 |
| requestId | 非空、稳定关联一次用户请求 | 首次准备前由宿主建立 |
| actorId | 有效用户 ID，不接受模型或客户端覆盖 | Spring Security |
| conversationId | 本学生的学习会话 | 数据库验证 |
| taskTypes | ANSWER / NOTES / QUIZ / ASSESSMENT / REVIEW_PLAN 非空去重列表 | 宿主确认 |
| executionStrategy | QUICK_QA / SINGLE_VIDEO_NOTES / BOUNDED_AGENT | 宿主按业务条件选择 |
| scope.courseId / sectionIds / materialIds | 课程与限定范围，materialIds 为经过授权的最终集合 | 宿主解析、验证、固定 |
| scope.structureVersion / materialVersions | 课程结构及字幕/OCR/索引所用版本 | 宿主读取 |
| originalRequest / normalizedRequest / confirmedConditions | 原请求、明确目标和已确认条件 | 保留原文，候选改写须验收 |
| evidencePolicy | 固定 COURSE_MATERIAL_ONLY | 本版产品规则 |
| currentVideoId / playbackMs | 可选，视频在范围内，时间非负且不超已知长度 | 经校验页面上下文 |
| deliverables | 1—2 个明确成果槽 | 宿主，不由模型任意新增 |
| budgetProfile / budgetSnapshot | 本次选定额度与时限 | 宿主固定，不随恢复重置 |
| skillVersions / promptFingerprint / toolSchemaFingerprint / runtimeVersion | 本次执行所用资源指纹和版本 | 宿主固定，恢复复验 |

第一版允许单种任务，或 NOTES + QUIZ 两种组合。组合是否完成始终检查 deliverables，不靠主任务名推断。其他组合要先扩充明确契约，不能由模型随意拼接任务图。

模型只填写目标候选、范围内过滤条件和学习内容。允许材料、学生身份、输出槽与权限来自宿主，Skill 激活也不能扩大范围。准备阶段若使用模型，调用先关联 requestId；后续创建 Run 时结转其消耗。准备未成功也不能丢掉费用记录。

### 3.2 交付槽与成果

| kind | 必需交付 | 宿主机械检查 |
| --- | --- | --- |
| ANSWER | 回答、引用、具体缺口 | 已授权原文、有效来源/时间、真实消息回执 |
| NOTE | 标题、结论、简明知识点、引用、覆盖与缺口 | 结构、范围、有效引用、成果持久化回执 |
| QUIZ | 题目、选项、参考答案、评分规则、依据 | 约定题数/题型、版本、保存回执，答案仅服务端可见 |
| ASSESSMENT | 对真实提交的分项/总分、解释和引用 | 本人答卷与题目版本、合法分数、真实记录，不改学生答案 |
| REVIEW_PLAN | 指定范围、时间约束、安排及依据 | 课程/时间合法，引用存在记录，不虚构考纲或掌握度 |

每个槽包含稳定 slotId、kind、必要 constraints。显式自测默认三题，允许一至三题；第一批实现 SINGLE_CHOICE。没有用户自测意图时不自动创建 QUIZ 槽。默认笔记通常五至八个要点，证据不足时允许更少，不能凑数。

服务端生成 operationId = runId + slotId + revision，绑定 payloadFingerprint、baseVersion。相同操作同参返回原回执，异参冲突；修订显式新版本，不静默覆盖学生手改。候选快照与正式交付分开，最终可见性、Run 终态和完成事件在同事务提交。

最终验收可证明结构、归属、范围、回执和部分覆盖，不证明题意、答案或引用支持关系一定正确。客观题的代码计分与参考答案正确性也须分别验证。

### 3.3 Run 状态与阶段

未来 status 固定为：

- 可执行/等待：QUEUED、RUNNING、WAITING_FOR_QUOTA、RETRY_WAIT、WAITING_OPERATION。
- 终态：SUCCEEDED、PARTIAL、FAILED、CANCELLED、NEEDS_INPUT。

RETRIEVING、DRAFTING、REVISING 等作为 phase 展示，不继续混作全局生命周期。P3 同步替换服务、SQL、消费者、恢复器和前端的状态判断；P0 不提前改变当前 status 值。

| 终态 | 判定 |
| --- | --- |
| SUCCEEDED | 所有约定槽均通过检查并正式交付 |
| PARTIAL | 至少一个可用成果/回答已正式交付，但缺成果或必要信息；明确缺口 |
| FAILED | 没有可用成果且无法继续 |
| CANCELLED | 用户取消获胜；不再追加正式成果，允许补记已发生 usage |
| NEEDS_INPUT | 缺少不可推断的关键条件，保存草稿，结束此次执行 |

模型提出完成，宿主决定终态。学生等待答题属于学习会话；出题 Run 已完成，提交后新建评价 Run。

### 3.4 预算字段与初始 profile

| 字段 | 定义 |
| --- | --- |
| maxDecisionRounds | 主决策轮上限，区别于实际请求次数 |
| maxModelAttempts / maxRetrievalAttempts / maxToolCalls | 所有实际生成尝试、检索/Embedding 尝试、工具请求分别计数；重试也计 |
| maxInputEstimate / maxOutputTokens | 完整请求估算上限及输出预留，包含工具 Schema 和原生消息 |
| maxAccountedTokens | 已知真实 usage + 未知调用预留 + 新调用预估的累计治理上限 |
| activeLimitMs / activeRemainingMs / activeStartedAt | 活动时间预算、余额与结算点 |
| wallDeadlineAt | 自创建起总截止，等待和恢复不延长 |
| maxArgumentCorrections | 参数纠错上限，拒绝无限试错 |

现有普通问答保持短流程；单视频笔记保留 3 次实际生成、6 次实际检索、两轮的调用边界。其当前固定 120 秒截止是现有行为，活动/等待计时拆分要到 P3 才实现。

新 BOUNDED_STUDY_V1 采用如下可配置起点：6 决策轮、8 次模型尝试、6 次检索尝试、10 次工具请求、96,000 累计治理 Token、120 秒活动时间、创建起 10 分钟总截止、最多两次参数修正。需要模型收尾时，在 8 次内部预留一次；验收和保存也预留时间。

这些值在 P0 固定为首批评测配置，不作为已测可用性或准确费用承诺。当前上下文源码默认是 64,000 估算总量，输出 8,192、安全量 512，按 UTF-8 字节保守估算，不能称模型 tokenizer 精确计数。

每次实际付费尝试出网前预留，已知 usage 幂等结算；超过预留如实记账并停止后续调度，不篡改用量。结果状态与 usage 是否已知分轴记录。未知保留预留，仅能证明未执行时释放。恢复/取消不抹去消耗，学生累计用量归属与预处理费用分开。跨 Run 先有记录，若启用累计额度再固定周期和结转规则。

### 3.5 错误 code 和停止原因

以下是新任务接口/工具/Run 的固定 code 名称，不在 P0 改写已有控制器响应。

| code | 同步接口语义 / 异步处理 |
| --- | --- |
| TASK_INVALID | 400，目标、范围或成果约束非法 |
| TASK_SCOPE_DENIED | 404，不暴露他人或不可读对象；拒绝前无收费副作用 |
| TASK_ACTIVE_CONFLICT | 409，同学生/会话的冲突执行，不做公开视频全站互斥 |
| TASK_RESOURCE_CHANGED | 409 或 Run 停止，材料/执行资源版本变化，需要重新准备 |
| TASK_SOURCE_UNAVAILABLE | 409 或 Run 停止，材料未就绪或来源撤回；不偷偷触发付费重分析 |
| AI_RATE_LIMITED | 保留现有 429；已接受后台任务额度不足则 WAITING_FOR_QUOTA，不让客户端重提 |
| AI_RATE_LIMIT_UNAVAILABLE | 保留现有 503，不跳过限流放行 |
| TASK_BUDGET_EXHAUSTED / TASK_DEADLINE_EXCEEDED | Run 停止，已有成果决定 PARTIAL/FAILED |
| MODEL_OUTCOME_UNKNOWN | Run 停止，保留预留，不自动整链重投 |
| INVALID_TOOL_ARGUMENTS | 仅在剩余预算内有限修正 |
| TOOL_NOT_ALLOWED | 拒绝执行并停止，不让模型换 ID 绕过 |
| ARTIFACT_WRITE_CONFLICT | 409 或 Run 停止，操作同键异参或目标版本冲突 |
| NO_PROGRESS | 重复成功调用/补检索无新结果，停止并列缺口 |
| TASK_CANCELLED | 取消终态的原因，拒绝迟到正式成果 |

NEEDS_INPUT 作为准备结果/Run 终态，不把正常澄清当供应商失败重试。阶段性工具错误与最终 Run 失败分别记录。

## 4. 隔离样例

机器可读文件：[p0-course-fixture.json](/Users/yumestk/code/VedioMind/server/src/test/resources/study-agent/p0-course-fixture.json)。一位作者、两位学生、一门课程第三章、两个视频，附一个范围外私人视频。

覆盖：跨视频重复 sourceId、字幕/OCR 同号、五分钟边界前后条件、笔记加三题、学生相互隔离、题目与真实提交、来源撤回后的成果保留。

样例为合成测试资料，不导入现有库、不注册账号、不建真实课程、不消耗模型额度。它定义后续自动化与人工演示的共同场景，当前课程功能尚未实现，也不将这些预期写成已通过。

## 5. 实际数据盘点

脚本：[只读入口](/Users/yumestk/code/VedioMind/scripts/study-agent-p0-audit.sh)、[SQL](/Users/yumestk/code/VedioMind/scripts/study-agent-p0-audit.sql)。结果：[本次完整报告](../reports/2026-11-03-study-agent-p0-data-audit.json)。报告包含执行时间、源码提交和 V1—V18 文件 SHA-256，避免后续把旧快照当当前数据。

| 项目 | 实际结果 |
| --- | --- |
| 数据库 | 本地配置目标 media_db，MySQL 8.0.46 |
| Flyway | 存在 baseline 0 与 V1—V18 成功记录，无失败记录；下一源码版本可用 V19，P1 开始仍须重查 |
| 记录数量 | 1 用户、23 视频、9 会话、50 消息、4 Run、14 Step、20 分析任务 |
| 材料数量 | 6,038 字幕条目、41 知识块 |
| 空/缺失作者 | 均 0 |
| 无视频会话/Run、无会话消息、无 Run 消息/Step、跨媒体 Run 消息 | 均 0 |
| 无时间线关联 Run | 3；不同于视频或用户孤儿，不能假设属于最新会话 |
| 活动任务 | 0 Run、0 分析任务 |
| 当前删除关系 | media→Conversation、media→Run、Run→Step/关联消息均存在 CASCADE |

九个会话和四个 Run 都可追到 media.user_id=1，但这只是历史作者候选映射，不等于新学习业务的学生身份已经被写入或验证。

三条无时间线关联的 Run 是：84f7b903-5a5e-45bb-93dd-bfa5d6361395、e22f775e-e7b4-4a61-a43c-8b95d81fa9d3、ea1a070b-cd2e-414d-8b71-0dc4f80fa100。它们目前均无可确定的原会话关联。P1 的转换清单必须单独列出；不能按时间最近猜测、合并进他人会话、删除历史或启动时自动回填。

P0 到此完成盘点而不处理数据。P1 在任何写入前重查活动任务与差异，明确无关联历史任务的保留/转换方式并在授权范围内执行。现有媒体保持私人归属，不按文件名推断课程，不自动公开。

只读脚本使用现有 MySQL 容器凭据，不回显凭据，只输出统计和各至多 20 行的 ID 映射/活动预览。READ ONLY 一致性快照无行更新锁，末尾 ROLLBACK；不调用 AuthAdmin.audit 中的 FOR UPDATE 路径。

## 6. 已固定的实施决策

1. **用户确认的删除/撤回语义**：保留其他学生已保存笔记、测验与作答；对失去访问权者禁用新原文读取/播放，引用标记来源失效。不主动改写已保存笔记；独立原文证据详情不能借快照继续暴露，作者身份也不授予他人学习记录访问权。已有地址存在到期窗口。
2. **历史数据**：P0 只盘点；P1 不保留旧鉴权兼容分支，也不靠猜测补学生/课程/会话。结构演进沿用 Flyway，不改 V1—V18；真实数据转换有单独清单及验证。
3. **执行策略**：一个入口，短问答/单视频简明笔记继续，组合任务才进入单 Agent 工具循环。
4. **来源与交付**：课程原文是事实依据，普通历史和生成笔记只帮助指代/导航；明确成果槽与实际回执后宿主才标记完成。
5. **费用不确定性**：未知调用保留预留并停止自动重投；预算是治理额度，不是准确账单或远端 exactly-once。
6. **技能和工具**：固定四种 Skill，逐阶段接入；受控 Java 工具严格准入，真实作答通过业务 API。测验隐藏答案不进入学生事件或后续聊天历史。
7. **观察和恢复**：复用 Run/Step/MQ，增加调用账本与有序事件；学生等待答题不占活跃 Run。先轮询，按需要再考虑 SSE。

## 7. 可重复执行的检查

```sh
# 仓库根目录：当前项目本地 MySQL V18 只读盘点
bash scripts/study-agent-p0-audit.sh

# 独立临时 MySQL 数据库验证审计脚本，结束自动删除临时库
python3 scripts/test-study-agent-p0-audit.py

# 后端
cd server
./mvnw -q test

# 在 client/ 且使用 Node 24（本次实际为 24.22.1）
cd ../client
npm test
npm run build
```

数据库入口支持 P0_MYSQL_CONTAINER、P0_MYSQL_DATABASE；默认 mysql-media / media_db，不修改 Docker 或应用配置。审计自检只允许自己随机生成的 vediomind_p0_test_ 前缀库，当前库不参与合成数据写入。自检按 V18 源脚本建临时结构并人工建立最小审计历史，因此不是正式 Flyway 校验和/升级验证。

当前 /docs/ 被忽略，保留本地文档与报告；脚本和合成样例为可跟踪文件，不擅自改变忽略规则。P0 没有提交或推送，按既定批次与 P1 验收后再组成第一批交付。
