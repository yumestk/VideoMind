# Tianmu 与 VedioMind：上线与 Agent harness 对照

核查日期：2026-10-30。Tianmu 基准提交：[361b91b](https://github.com/blackirlsama/Tianmu/tree/361b91bf95f6445b9a7df7d5a2c69213a33e9b2c)。

方法：阅读该提交源码、部署配置、CI、测试及验收记录，并对照 VedioMind 当前本地源码。没有部署 Tianmu、连接其线上服务、运行测试或调用收费模型；作者提供的线上验收记录不视为本次独立复验。

## 判断

值得借鉴的是可复现交付、宿主执行约束、调用审计和分层验收。VedioMind 已有固定 Workflow、有界调用、证据校验、版本化上下文、MySQL 检查点和后台恢复，不需要重写为通用 Agent 框架。

## 优先学习的机制

| 机制 | Tianmu 的实际实现 | VedioMind 最小可行改进 |
| --- | --- | --- |
| 身份和资源边界 | 固定任务作用域；工具披露与执行共用白名单；工具及交付处校验证据归属 | 服务端获取可信当前用户，统一校验媒体、任务、会话、引用和对象访问权限 |
| 可复现发布 | 镜像身份、发布清单、配置校验、私有凭据、HTTPS 入口、探针和冒烟 | 前后端构建 CI、应用部署定义、私有配置、数据卷、版本化发布与回退步骤 |
| 调用级控制 | deadline 传至 HTTP，取消传播至 Future，模型请求前共享预算预留 | 将现有阶段期限落实到每次 HTTP 尝试，取消后拒绝迟到交付，记录重试的独立消耗 |
| 执行可观测 | run/stage/model/tool span、耗时、错误和 usage 状态；详细材料受权限和容量限制 | 先统一 runId、stage、attempt、provider requestId、耗时、用量、版本和错误日志 |
| 证据与终态门禁 | 证据属于本 run/owner，检查需要的证据类型，原子仲裁交付和取消 | 保留当前引用白名单；完善任务取消、成功、超时之间的终态规则 |
| 分层验收 | 无 Key 工程回归、独立存储集成、真实模型质量记录分开 | 复用现有单测，加无 Key HTTP→MQ→Worker 冒烟、恢复演练和小型金标视频集 |

### 证据入口

- [工具准入白名单](https://github.com/blackirlsama/Tianmu/blob/361b91bf95f6445b9a7df7d5a2c69213a33e9b2c/tianmu-agent/src/main/java/com/tianmu/agent/tool/ToolRegistry.java#L49-L60)
- [任务目标与业务证据校验](https://github.com/blackirlsama/Tianmu/blob/361b91bf95f6445b9a7df7d5a2c69213a33e9b2c/tianmu-agent/src/main/java/com/tianmu/agent/application/BusinessEvidencePolicy.java#L19-L38)
- [交付门禁](https://github.com/blackirlsama/Tianmu/blob/361b91bf95f6445b9a7df7d5a2c69213a33e9b2c/tianmu-agent/src/main/java/com/tianmu/agent/application/DeliveryService.java#L47-L79)
- [HTTP deadline 与取消](https://github.com/blackirlsama/Tianmu/blob/361b91bf95f6445b9a7df7d5a2c69213a33e9b2c/tianmu-agent/src/main/java/com/tianmu/agent/model/deepseek/DeepSeekClient.java#L55-L139)
- [统一阶段封装](https://github.com/blackirlsama/Tianmu/blob/361b91bf95f6445b9a7df7d5a2c69213a33e9b2c/tianmu-agent/src/main/java/com/tianmu/agent/harness/RuntimeHarness.java#L76-L122)
- [模型预算语义与恢复边界](https://github.com/blackirlsama/Tianmu/blob/361b91bf95f6445b9a7df7d5a2c69213a33e9b2c/tianmu-agent/docs/模型调用预算.md)
- [发布清单与激活](https://github.com/blackirlsama/Tianmu/blob/361b91bf95f6445b9a7df7d5a2c69213a33e9b2c/deploy/manage.py#L169-L224)
- [网站单机验收部署](https://github.com/blackirlsama/Tianmu/blob/361b91bf95f6445b9a7df7d5a2c69213a33e9b2c/deploy/site/README.md)
- [CI](https://github.com/blackirlsama/Tianmu/blob/361b91bf95f6445b9a7df7d5a2c69213a33e9b2c/.github/workflows/ci.yml)
- [工程评测的覆盖与未评测项](https://github.com/blackirlsama/Tianmu/blob/361b91bf95f6445b9a7df7d5a2c69213a33e9b2c/tianmu-agent/eval/README.md)
- [真实样例的功能与语义分开验收](https://github.com/blackirlsama/Tianmu/blob/361b91bf95f6445b9a7df7d5a2c69213a33e9b2c/tianmu-agent/eval/baselines/real-video-v2.md)

## 对照我们已经具备的能力

- `VideoAgentWorkflowService`：Planner→最多三个 Executor→Critic→最多一次 Revision；检索、草稿、审查分别保存检查点；引用来自实际提供的证据。
- `VideoAgentRunService`：生成和检索逻辑调用预算持久化；首次开始后的期限不会因恢复而重置；保存上下文版本。
- `BackgroundTaskRecoveryService`：额度等待与失败重试分开，恢复轮次/CAS 过滤旧消息，延迟消息与扫描补发配合。
- 现有测试包含模型/检索模拟、HTTP 协议、本地真实 Redis 双客户端等不同层次；不能概括成全是 mock。

当前缺口包括：登录仍按原始密码查询并返回可预测 token，业务 userId 由客户端传入，部分分析入口没有资源归属核验；仓库部署定义主要是开发中间件；调用尝试级审计和真实模型金标评测不足。

现有“生成最多九次”指逻辑生成预算，内部 HTTP 重试不逐次扣同一预算；现有十分钟期限在阶段推进时检查，HTTP read timeout 为三百秒，不能描述为到时立即强制终止。

## 不宜照搬及需保留的边界

1. **保留我们的持久化恢复。** Tianmu MySQL 实现要求单 writer；启动时将旧 RUNNING 标为 FAILED/RUNNER_LOST，只重交 QUEUED。Token 账本只在本次进程内，不能作为更强的断点恢复方案。
2. **不必复制完整框架。** 动态 Skill、全套 Hook/Transform、Kafka→ClickHouse Trace 对当前固定视频 Workflow 没有已证明的必要性。先用现有步骤表、结构化日志和少量指标。
3. **权限与事实支持分开。** 合法引用证明来源和归属，不保证回答的每个断言都受证据支持；Critic 也不能替代质量评测。其真实样例记录了从静态抽帧推断连续运动的问题。
4. **认证实现仍需独立判断。** Tianmu 业务密码校验仍为固定盐 MD5，不应复制该算法；身份桥接、权限范围和凭据隔离的思路可以借鉴。
5. **验收栈不等于成熟生产系统。** 独立 demo,persistent 栈和真实 site 栈的硬化配置不同；不能将前者全部安全选项归于后者。仓库仍将备份恢复、告警、完整容量验证等列为后续工作。
6. **取消与预算不能保证不再收费。** 已发送的供应商请求可能继续运行；估算 Token 准入也不是供应商账单硬上限，usage 缺失应标未知或部分统计。

相关限制源码：[重启处理](https://github.com/blackirlsama/Tianmu/blob/361b91bf95f6445b9a7df7d5a2c69213a33e9b2c/tianmu-agent/src/main/java/com/tianmu/agent/adapters/storage/MysqlRunRepository.java#L420-L431)、[密码校验](https://github.com/blackirlsama/Tianmu/blob/361b91bf95f6445b9a7df7d5a2c69213a33e9b2c/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L168-L180)、[部署范围](https://github.com/blackirlsama/Tianmu/blob/361b91bf95f6445b9a7df7d5a2c69213a33e9b2c/deploy/README.md)。

## 建议顺序

1. 上线前：真实身份和资源归属、私有对象、最小暴露面、应用部署与 CI、必要中间件持久卷、MySQL/MinIO 备份恢复演练。
2. 首版 harness 补强：统一尝试级事件、deadline 与取消传播、终态仲裁、模型/Prompt/检索配置版本、免 Key 端到端工程回归。
3. 效果与费用验证：先选五到十段授权视频、二十到三十道标注问题，比较引用支持、拒答、边界覆盖、学习目标覆盖、实际 Token 与耗时；比较单次生成与当前 Workflow。
4. 只有出现资源争用或观测规模需求后，再隔离更多执行池或引入专用 Trace 后端，不预先改微服务。
