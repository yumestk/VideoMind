# bounded-study-v9 真实模型探索复测 · 批次停止报告

日期 2026-11-25，实验 ID `notes-exploration-005-v9`。已获授权执行 N01、N02、N03 各一次，新增预留上限 ¥2.00。冻结源码为 `c3e41ff378d1f1c0ce0c46114c7c7060e3aaed27`。方法论 `1.1.0`，Dataset `0.1.0-draft`，Rubric `NONE_EXPLORATORY`，候选参考事实 `UNVERIFIED`。[冻结方案](eval-plan-bounded-study-v9-005.md)

## 执行与停止原因

按冻结命令启动。入口核对了 486 项冻结文件及本机配置文件哈希，隔离 MySQL、Redis、Qdrant 成功启动，47 个向量点通过复验，Java 零付费预检完成。随后冻结的 Shell 入口在第 76 行执行 `cmp resources.json run-check/resources.json`，报告第 21 字节（第 3 行）不同并以退出码 1 停止。LIVE 入口在第 94 行，未到达。

**已证实的主因为实验预检误拦截。** 两份 JSON 解析后的内容完全相同。Prompt、Skill、工具 Schema、模型及全部指纹均一致，工具数组的顺序也相同。唯一差异是 `resources` 对象成员的序列化顺序。原顺序为 `prompt, tools, skills, runtime`，复验为 `runtime, skills, tools, prompt`。源码使用 Java `Map.of` 构建指纹对象，Runner 的字节比较对 JVM 间的对象成员顺序敏感。事后剔除按设计新生成的 requestId 和 slotId 后，两份任务预检 JSON 也完全一致。

失败归因为 **Environment Failure（Eval 入口的冻结检查）**。没有观察到实际资源变化、供应商失败、Agent 工具失败或交付失败。保留启动标记、日志与对比文件，隔离容器经退出清理，无自动重跑，也未修改 Runner 或业务代码。

## 逐例结果与 v7 对照

| Case | v7 真实结果 | v9 真实结果 | 本批归因 |
|---|---|---|---|
| N01 | FAILED / INVALID_TOOL_ARGUMENTS，0 份成果。有已读证据，保存校验未通过。 | **未运行**，无 Run ID 或宿主终态 | 批次在 LIVE 入口前停止，无法评价本题。 |
| N02 | FAILED / INSUFFICIENT_EVIDENCE，0 份成果。首读超限后在无原文时收尾。 | **未运行**，无 Run ID 或宿主终态 | 同上。 |
| N03 | SUCCEEDED，1 份成果，读到两侧。堆的父子约束表述仍待人工核对。 | **未运行**，无 Run ID 或宿主终态 | 同上。 |

计划 3、开始 0、完成 0、未运行 3。无有效真实 Trial 分母，成果质量、事实正确性、引用语义支持、必要目标覆盖及 gaps 均为 N/A。历史 v7 的交付及内容疑点保持原归属。[v7 原始报告](../../evals/runs/notes-exploration-004/REPORT.md)

## 重点问题的观察边界

- v8、v9 的离线回放中，旧首批锚点分别返回 30、24、30 条原文，且各延后 2 个锚点，N02 的旧预算继续给首次读取机会。真实模型如何选择延后锚点，本批未观察。
- 本批没有决策请求、Skill 加载工具结果、无效工具调用和上下文输入，没有可归属到 Trial 的活动或等待时间。无法分解使用量和耗时，也无法观察 `fitsSave()` 的介入、因果引用验收、原子交付，或已有充分证据时的收尾表现。
- 因此没有足以判断 v9 交付改善、旧问题是否延续或该优先改 Harness、检索、视频感知的真实数据。本批也没有扩大至预留案例的依据。

## 用量与归档

| 项目 | 本批值 |
|---|---:|
| DeepSeek / Embedding / Rerank / Judge 实际尝试 | 0 / 0 / 0 / 0 |
| 新增已知输入 / 输出 Token | 0 / 0 |
| 新增 UNKNOWN | 0 |
| 新增费用估算及新增预留 | ¥0.00 / ¥0.00 |
| 历史累计费用估算及累计预留 | ¥0.585625 / ¥4.520968 |

私有目录为 `tmp/evals/notes-exploration-005-v9/`。其中 `run.started` 是入口标记，`run-verification.log` 保存哈希核对，`run-preflight.log` 保存重新预检，`resources.json` 与 `run-check/resources.json` 是两份原始资源快照。批次状态及逐例 N/A 记录见 `summary.json`，候选人工核对入口见 `REVIEW.md`。没有 LIVE 日志、Case Trace、成果文件或预算文件。

## 候选改进

在下一轮冻结前，将资源 JSON 比对改为结构相等或规范化序列化，同时维持工具数组顺序核对及源码、材料、索引、Runner 的冻结哈希。增加一次跨独立 JVM 的零付费启动验收，验证对象键重排可通过，实际资源字段变化仍会拒绝。本批保留原启动标记和失败记录。任何新启动需要单独授权。
