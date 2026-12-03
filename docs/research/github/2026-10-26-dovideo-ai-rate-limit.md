# DOVideo-AI 限流实现核对

核对版本：Xiaoc7r/DOVideo-AI，提交 df4fa83a78a51dfa1718606bf47cf49942e1112e。

## 结论

该仓库的 README 和面试文档称其为令牌桶，但实际直接使用 Redisson RRateLimiter。依赖版本为 3.52.0；对应实现依然通过 Redis 有序集合记录许可领取时间，经过 interval 后回收额度，不是按固定速率补充的经典令牌桶。

## 行为与调用链

- AnalysisDispatchService：先登记活动任务，再依次获取用户额度（5 次/分钟）和全局额度（30 次/分钟），通过后发送 MQ；重复活动任务提前返回。
- 用户与全局额度不是一次原子获取，全局拒绝时不会退还已领取的用户额度。
- 追问及证据检索通过 requireAiQuota 共享分析额度。
- AuthInterceptor 通过服务端会话解析身份，并由 Controller 的 RequestAttribute 获取 userId。身份会话保存在 Redis。
- ModeRouter 有独立的用户 10 次/分钟、全局 60 次/分钟额度；额度不足或 Redis 异常时跳过模型分类，回退 GENERAL。
- 主 AI 入口没有进程内限流降级。requireAiQuota 将 Redis 异常转换为服务不可用；分析提交的 Redis/MQ 异常会导致失败（部分 Redis 操作在 try 外或清理时可能直接抛出）。
- 本次检索发现的 RRateLimiter 调用集中于上述两个服务，未发现按 ASR、Embedding、LLM 实际调用尝试分别限流的实现。
- DeepSeekUtils、AliyunAsrUtils 的显式重试等待为 1000L << attempt，未加入随机抖动。

## 对当前项目的参考价值

可参考可信身份、付费入口覆盖、去重先于限流，以及非必要模型路由的降级方式。限流算法本身与 VedioMind 当前 RRateLimiter 的额度回收语义接近，不构成改用经典令牌桶的示例。

## 来源

- [请求限流和任务提交](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/AnalysisDispatchService.java#L60-L139)
- [付费入口覆盖](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/controller/AnalysisController.java#L93-L144)
- [服务端会话身份](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/AuthService.java#L152-L164)
- [模式路由独立额度与降级](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/mode/ModeRouter.java#L66-L94)
- [Redisson 依赖版本](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/pom.xml#L99-L103)
- [Redisson 3.52.0 底层实现](https://github.com/redisson/redisson/blob/redisson-3.52.0/redisson/src/main/java/org/redisson/RedissonRateLimiter.java#L189-L271)
- [模型重试等待](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/utils/DeepSeekUtils.java#L561-L567)
- [ASR 重试等待](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/utils/AliyunAsrUtils.java#L94-L100)

本次为静态源码核对，未运行对方服务或进行 Redis 故障注入。
