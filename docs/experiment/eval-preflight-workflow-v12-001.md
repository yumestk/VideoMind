# 确定性 RAG Workflow 实现与零付费预检

`notes-workflow-v12-001` · `harness-v12` / `f5ce24162cb9b40cd095c28134f28ca259c70032`。候选正式批次为历史探索性比较，只新增 C01 → C03 的 Workflow 臂，各一次串行。历史 Agent 使用 `notes-within-course-v12-001`，保留 C01.3 的原评分和追加复核。两臂共用冻结 `notes-quality-0.1`。 [C01.3 复核](eval-review-c01-capacity-v12-001.md) · [正式执行方案](../../tmp/evals/notes-workflow-v12-001/PLAN.md)

## 实现差异

- 私有 Runner 复用原题单查询、按授权材料检索、前 12 个线索、前 4 个不同锚点、14,000 原文窗口上限。生产组件负责去重、读取、Skill 校验、账本、参数和引用验收，以及事务交付。两例题目和历史结果均未成为取证规则的输入。
- Workflow 系统提示把探索、读证及纠错指令收束为宿主预读后一次保存。它明示本试验的固定编排与原 Skill 探索步骤的适用关系。`course-notes` 正文和 `save_note` Schema 做了严格等值比较。生成请求依次包含系统提示、冻结任务、宿主预读数据和 `FINALIZE` 状态，模型侧只暴露 `save_note`。 [完整 Workflow 系统提示](../../tmp/evals/notes-workflow-v12-001/workflow-system-prompt.txt) · [逐行 Prompt 差异](../../tmp/evals/notes-workflow-v12-001/workflow-prompt.diff)
- 终稿验收依据发出请求前实际装入的原文集合。私有 Trace 留存检索线索、选择、延后、装包、发送开始、已确认供应商响应对应的可见原文及最终引用。响应未知时保留发送线索并标 `UNCONFIRMED`。语义审核入口只含交付正文及附引，待正式执行后按 Rubric 判定引用支持。无效 JSON、引用或工具输出在本例停止；环境、来源、供应商、未知用量或金额异常按执行方案停批。 [Runner 实现 Diff](../../tmp/evals/notes-workflow-v12-001/runner-implementation.diff)

## 请求估算与保守预留

使用实际请求构造器，以当前题面和冻结资源构造空原文包。完整上界再计入 14,000 原文序列化预算的外层转义，以及四个窗口最多 60 个引用 ID 和状态字段。整批原文需要在日后真实检索得到，当前数值是容量上界。既有单请求输入上限为 55,296。 [逐例估算](../../tmp/evals/notes-workflow-v12-001/request-estimates.json)

| Case | 空包输入估算 | 完整请求保守输入上界 | 输出上限 | 完整保存治理预留 |
| --- | ---: | ---: | ---: | ---: |
| C01 | 9,614 | 41,450 | 4,096 | 46,058 |
| C03 | 9,654 | 41,490 | 4,096 | 46,098 |

拟采用 **¥0.15／例、¥0.30／批**。按冻结费率、单次生成最多 55,296 输入与 4,096 输出、单次 Embedding 以 8,192 输入估计，单例最坏保守预留 **¥0.147456**，两例 **¥0.294912**。守卫同时限制单例与批次余额，并限制单例一个检索及一个生成尝试。承接历史 ¥7.336107，批次授权额度用满时累计 ¥7.636107。实际发送按账本序列化估算逐次预留，正式执行前复核模型费率。 [冻结清单](../../tmp/evals/notes-workflow-v12-001/manifest.json)

## 零付费验证

- 独立 JVM 的任务、Prompt、Schema 和请求估算一致。C01、C03 使用独立课程及空学习状态，SQL 与 47 个 V1 向量点和历史批次一致。普通预检阶段的供应商尝试、请求账本、Run、成果均为 0。 [预检比较日志](../../tmp/evals/notes-workflow-v12-001/comparison-tests.log)
- 合成向量及本机模拟生成的四个完整 Runner 用例通过。每例经固定检索与读取流程，得到 12 条线索、4 个锚点、1 个延后窗口、29 条装包原文，生成请求估算 24,277–24,279。有效引用事务交付；`JSON_SYNTAX` 和 `UNREAD_REFERENCE` 均拒绝交付且无第二次生成；`UNKNOWN` 保留启动发送记录，可见性未确认且无成果。合成用例没有验证真实模型质量。 [合成结果](../../tmp/evals/notes-workflow-v12-001/offline-smoke/smoke-results.json)
- v12 冻结源码的检索、Skill、NOTE 合同及 T1 回归 **19 项通过，0 失败、0 跳过**。生产源码逐文件一致，501 项本轮冻结记录及历史校验全部通过。 [回归日志](../../tmp/evals/notes-workflow-v12-001/regression.log) · [冻结校验和](../../tmp/evals/notes-workflow-v12-001/freeze.sha256)

真实供应商调用及 C01、C03 Workflow Trial 均为 0。正式运行须另行授权。后续按同题并列报告事实、必要目标、引用语义、不确定性与资源差值，并披露历史模型、时间与缓存差异，以及 AI 辅助审核方式。两例结果用于历史探索性观察。
