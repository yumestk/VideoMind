# Xiaoc7r DOVideo-AI：问答与 Agent 交互设计调研

调研仓库：`Xiaoc7r/DOVideo-AI`  
调研版本：`df4fa83a78a51dfa1718606bf47cf49942e1112e`

## 它是怎么设计的

- 用户先在同一个 Agent 工作区输入分析目标，可手动选择通用、学习、审查、创作模式，也可让模型自动路由。
- 首次任务统一进入 Planner → Executor → Critic，模式只通过不同 `ModeProfile` 改变提示词、校验规则和结构化产物。
- 结果页直接提供“继续追问”，没有再单独开一个视频问答页。
- 追问使用独立 `/analysis/follow-up` 接口，但会继承原始目标、分析模式、已有结果与最近对话历史，并先检索视频证据。
- 追问最终仍会再次运行 `AgentLoopService`，并非一条低成本的普通问答链路。
- 最近 10 轮追问保存在 Redis，TTL 为 7 天；它不是长期持久化的完整会话模型。

## 自动模式识别路由

- `AUTO` 只是前端临时选项，不属于后端 `AnalysisMode`；用户提交时，前端先调用 `/analysis/route`，再用返回的具体模式提交正式分析。
- 路由器只读取不超过 500 字的用户目标，不读取视频内容、历史对话或已有分析结果。
- 模型被要求输出结构化 JSON：`mode` 只能是 `GENERAL`、`LEARNING`、`REVIEW`、`CREATION`，并附带一条不超过 40 字的理由。
- 分类依据分别对应通用理解、学习复习、内容审查和内容创作；提示词要求按真实意图判断，无法明确分类时选择 `GENERAL`。
- 模型返回先进入字符串 DTO，再进行去空格、大小写归一和枚举解析；非法值、空结果、调用异常、Redis 限流器异常都会回退 `GENERAL`。
- 路由调用单独使用 Redisson 配额：每用户每分钟 10 次、全局每分钟 60 次。路由增强不可用时不阻断正式分析。
- 模式必须在正式任务提交和幂等 key 生成前落定。前端把结果写回当前工作区，后续提交、状态查询和重跑都携带同一个具体模式。
- 路由决定的是 `ModeProfile`，即 Planner、Executor、Critic 的附加指令及必需产物；四种模式最终仍复用同一个 AgentLoop，并不负责在普通 RAG 问答与深度 Agent 工作流之间选择执行器。

## 对当前 VideoMind 的启示

可以借鉴其“统一入口、模式路由、结果后继续追问”的产品设计，但不建议原样照搬执行方式。

当前 VideoMind 已有两条职责清楚的链路：

- `VideoConversationService`：低延迟、多轮、持久化、RAG 引用，适合日常问答。
- `VideoAgentWorkflowService`：异步、Planner-Executor-Critic、Checkpoint、结构化学习产物，适合深度任务。

建议先采用方案 B：前端合并为一个“AI 学习助手”，提供快速问答、深度学习任务和自动选择；后端继续保留两套执行器。以后再增加轻量意图路由器，演进到方案 C。这样既复用现有能力，也避免让每个简单问题都承担完整 Agent 的延迟与 Token 成本。

## 不建议照搬的部分

- 不把所有追问都送入完整 AgentLoop。
- 不用 Redis 临时历史替换现有 MySQL 持久化对话。
- 不先合并问答消息与 Agent Run 的数据模型；统一产品界面不等于统一任务状态。

## Agent 上下文、压缩与工具调用

### 上下文管理

- 使用显式 `AgentState` 保存目标、计划、当前产物、Critic 反馈和执行轮次。
- Plan、Executor 草稿、Critic 状态、最终结果分别建立 Checkpoint；MySQL 是恢复真源，Redis 是 7 天热缓存。
- 追问上下文由原始目标、最多 4000 字的已有结果、最近 10 轮 Redis 对话历史、当前检索证据共同拼接。
- 没有独立的长期记忆、对话摘要记忆或实体记忆，因此属于受控任务状态管理，不是完整 Agent Memory 系统。

### 上下文压缩

- 长视频按固定 5 分钟构建知识块，每块由模型生成不超过 200 字的摘要和关键词，并生成 Embedding。
- 检索先选 Top 3 知识块，再使用块内原始 ASR/OCR 片段；最终送模上下文限制为 24000 字符。
- Critic 发现证据缺口时，会用反馈、遗漏项和未支持结论重新检索，再补入相关片段。
- 对话历史本身没有摘要压缩，只是限制轮数；已有分析结果只做 4000 字硬截断。

### 工具调用

- 存在真实的 LangChain4j Function Calling：向模型注册 `searchEvidence`，接收 tool call、执行检索并把 `ToolExecutionResultMessage` 回填模型。
- 最多执行 3 轮，且会拒绝模型请求未注册工具。
- 当前只在追问的证据检索阶段使用一个工具；Planner、Executor、Critic 仍是固定 Java 编排，不是开放式 ReAct 工具 Agent。

### 借鉴判断

- 显式状态与阶段 Checkpoint 值得保留，但 VideoMind 已有对应结构，不必重做。
- 长视频分块摘要、Embedding 检索和原文回填也已在 VideoMind 的知识索引中实现。
- `searchEvidence` Function Calling 可以作为以后复杂追问的增强，但不应替换快速问答的直接 Top-K 检索，否则会平白增加一次模型调用和延迟。
