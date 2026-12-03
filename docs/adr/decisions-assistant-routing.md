# AI 助手路由决策：统一对话框与双执行链路

- 状态：Accepted
- 日期：2026-10-16
- 背景：快速 RAG 问答与深度 Agent 已经共享产品入口，并已支持从 Agent 结果进入持久化追问，但用户仍需在两个面板之间手动切换。

## 决策

采用“统一 Conversation 时间线 + 轻量模式识别”方案：前端只展示一条助手时间线和一个输入框，用户可选择自动、快速或深度；后端继续保留快速问答与 Agent Workflow 两套执行器。

1. 显式选择优先，只有 `AUTO` 才进行模式识别。
2. 明确的事实查询、解释和 Agent 结果追问路由到 `QUICK`；要求整课整理、结构化学习产物或重新系统分析的目标路由到 `DEEP`。
3. 先用确定性规则处理明显意图，只有歧义请求才调用模型分类，避免每次快速问答额外增加一次模型调用。
4. 路由失败、输出非法或置信度不足时回退 `QUICK`，并允许用户手动改为深度任务。
5. `QUICK` 根据输入预算选择完整字幕或全片 RAG，复用持久化多轮对话；`DEEP` 继续复用 RocketMQ、Agent Run、Planner–Executor–Critic 和 Checkpoint。
6. 深度任务以 `AGENT_RUN` 类型消息进入当前 Conversation；任务状态、Checkpoint 和结构化结果仍由 `video_agent_runs` 管理。
7. 深度任务完成后的普通追问留在原 Conversation，快速 RAG 可读取最近对话与已完成 Agent 结果，不重复执行 Agent Workflow。
8. 删除“一段新会话只关联一次 Agent Run”的 `source_agent_run_id` 路径；一段 Conversation 可以按时间顺序包含多次快速问答和多次 Agent Run。

## 理由

该方案借鉴 Xiaoc7r/DOVideo-AI 的统一输入、自动模式选择和手动覆盖体验，同时避免让简单事实问题承担完整 AgentLoop 的延迟与 Token 成本。Conversation 只统一交互顺序，不合并快速 RAG 与 Agent Workflow 的执行状态。

## 执行顺序

1. 调整消息模型：将 `video_messages.role` 收敛为消息类型，并增加可空 `agent_run_id`；移除 `video_conversations.source_agent_run_id`。
2. 统一分发契约：每次请求都先落到一个 Conversation；QUICK 追加用户与回答消息，DEEP 通过 RocketMQ 本地事务原子创建 Agent Run、用户消息与任务卡片消息。
3. 调整上下文：普通消息进入多轮历史，`AGENT_RUN` 消息不直接送模；快速 RAG 从当前 Conversation 最近成功的 Agent Run 提取结构化结果。
4. 统一接口响应：QUICK 与 DEEP 都返回本次追加的时间线消息，消息读取接口负责把 `AGENT_RUN` 引用展开为最新任务状态。
5. 重做前端时间线：移除 QUICK/DEEP 面板互斥切换，按消息类型渲染普通回答或可原地刷新的 Agent 任务卡片，继续复用现有任务轮询接口。
6. 删除旧路径并验收：移除 `sourceAgentRunId` 参数、旧 Agent 结果下的“新建追问会话”流程和独立任务选择面板，验证 QUICK → DEEP → QUICK、刷新恢复、失败任务与重复提交。

## 不采用

- 不把所有请求都送入 Agent Workflow。
- 不由前端关键词直接决定最终业务路由。
- 不用一次模型分类替代用户的显式模式选择。
- 不在本阶段扩展学习、审查、创作等多种 Agent 产物模式。
