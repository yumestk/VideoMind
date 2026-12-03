# Xiaoc7r/DOVideo-AI：AI 限流与重试实现核对

- 调研日期：2026-10-13
- 仓库：https://github.com/Xiaoc7r/DOVideo-AI
- 检查提交：`df4fa83a78a51dfa1718606bf47cf49942e1112e`

## 上游实现

- `AnalysisDispatchService` 使用 Redisson `RRateLimiter`，为每个用户配置 5 次/分钟、全局配置 30 次/分钟，使用 `RateType.OVERALL`；分析提交与问答共用该配额。
- 自动模式路由使用独立的用户 10 次/分钟、全局 60 次/分钟配额；Redis 不可用或配额不足时回退通用模式。
- DeepSeek 与阿里云 ASR 最多执行 3 次尝试；连接异常、HTTP 429 和 5xx 才重试，普通 4xx 立即失败。
- 退避时间为 `1s、2s` 的确定性指数退避，没有随机抖动，也没有读取供应商 `Retry-After`。

## 可借鉴点

- 项目已经依赖 Redisson，直接使用 `RRateLimiter` 比自写 Redis Lua 令牌桶更简单。
- 用户级与全局配额同时存在：前者保证公平，后者形成真实成本上限。
- 限流放在昂贵动作之前；输入校验、所有权校验和重复任务复用不应消耗配额。
- 只重试瞬时错误，并限制总次数；鉴权、参数和格式错误不能交给 MQ 反复重投。

## 不直接照搬的点

- 一个 Agent 提交会产生多次模型与 Embedding 调用，仅限制入口请求不能精确限制实际供应商调用数。
- 确定性退避可能让多个消费者同时重试，应增加随机抖动。
- 供应商返回 `Retry-After` 时应优先遵守，并受总重试预算约束。
- VedioMind 的 RocketMQ 还会重试整个任务；必须区分可重试与不可重试异常，避免客户端重试与消息重投相乘。

## VedioMind 建议

- 使用 Redisson 完成用户级与全局入口限流，并增加供应商级全局调用限流。
- 使用统一 AI 调用执行器实现最多 3 次的有界随机指数退避；只覆盖 DeepSeek、阿里云 ASR 与 Embedding。
- 以类型化异常告诉同步接口和 RocketMQ 消费者错误是否可重试；401、403、普通 4xx 直接进入失败终态。
- Redis 故障时，涉及付费 AI 的入口采用 fail-closed；当前 AI 工作流本就依赖 Redisson 锁，因此不会新增独立的可用性前提。
