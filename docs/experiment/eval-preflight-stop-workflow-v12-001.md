# notes-workflow-v12-001 执行前停止记录

正式授权后的边界复核发现，冻结 Runner 对某些供应商失败不会在创建下一例前停止。本批停在预检，C01、C03 均未启动，供应商调用和新增预留均为 0。冻结实现与历史评分未改动。

## 停批反例

以 HTTP 300 且无可跟随重定向、响应中带合法 `usage.prompt_tokens` 和 `usage.completion_tokens` 为例。账本会把尝试标为 `FAILED / PROVIDER_HTTP_ERROR`，同时将用量标为 `KNOWN`，随后抛出不可重试的 `AiProviderException`。`WorkflowTrial` 将异常包为 `MODEL_RESPONSE_INVALID`。该码不在立即停批集合中，随后查询只检查 `usage_status <> 'KNOWN' OR http_status >= 400`，遗漏该失败。外层可以进入 C03 并创建 Run，等到下一次预留才由 `providerFailed` 阻止出网。 [账本结算](../../tmp/evals/notes-workflow-v12-001/source/server/src/main/java/com/example/server/service/ai/AiCallLedger.java#L357) · [异常包装](../../tmp/evals/notes-workflow-v12-001/source/evals/WorkflowTrial.java#L147) · [停批查询](../../tmp/evals/notes-workflow-v12-001/source/evals/ExploratoryTrial.java#L343)

本地内存数据库以冻结 SQL 判定式复核三条合成账本记录。HTTP 300／`KNOWN` 未命中停批条件；HTTP 403／`KNOWN`、无 HTTP 状态的 `UNKNOWN` 均命中。该反例为代码边界复现，无供应商响应或真实 Trial。I/O 中断产生的 `MODEL_OUTCOME_UNKNOWN` 另在立即停批集合中。

## 其余边界

- HTTP 2xx 下，合法的非空助手文本可以在没有工具调用时通过客户端解析，且原始回复先保存到 `trace.response`。宿主随后仍记 `MODEL_RESPONSE_INVALID`。将来评测报告可根据回复内容单独标记诚实的证据不足，与非法 JSON、错误工具及空响应分别记录，保留宿主原始状态。 [客户端回复检查](../../tmp/evals/notes-workflow-v12-001/source/server/src/main/java/com/example/server/service/ai/impl/DeepSeekChatClient.java#L180) · [保存入口](../../tmp/evals/notes-workflow-v12-001/source/evals/WorkflowTrial.java#L147)
- 501 项冻结文件和本地配置指纹通过校验。冻结请求使用 `deepseek-v4-flash` 和北京 `text-embedding-v4`。DeepSeek 官方说明旧请求名仍按 Flash 路由及计价，峰值未缓存输入／输出为 ¥2／¥8 每百万 Token，北京 Embedding 输入为 ¥0.50 每百万 Token，与冻结预留口径一致。本轮实际供应商响应别名无观测。 [冻结清单](../../tmp/evals/notes-workflow-v12-001/manifest.json) · [DeepSeek 模型与计价](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/) · [阿里云北京计价](https://help.aliyun.com/zh/model-studio/text-embedding-synchronous-api/)

工作流目录无 `run.started`、`budget.json`、原始供应商请求或 C01／C03 结果目录。此前 Agent 结果及 C01.3 追加复核继续保留。
