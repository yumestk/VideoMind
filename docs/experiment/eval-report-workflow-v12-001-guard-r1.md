# 确定性 Workflow 与 v12 Agent 的历史对照

执行于 2026-11-26，北京时间 23:56–23:57。Workflow 批次为 `notes-workflow-v12-001-guard-r1`，对照为既有 `notes-within-course-v12-001`。两臂均基于 `harness-v12`（`f5ce24162cb9b40cd095c28134f28ca259c70032`）。C01 → C03 各一次串行完成，新增 Workflow Trial 共两次。 [冻结清单](../../tmp/evals/notes-workflow-v12-001-guard-r1/manifest.json) · [原始执行索引](../../tmp/evals/notes-workflow-v12-001-guard-r1/TRACE_INDEX.md)

Workflow 两例均在首存交付部分笔记，累计生成两次，峰值全未命中用量估算 ¥0.048139。Agent 对照生成九次，估算 ¥0.192839，在 C01 多完整覆盖一个必要事实，在 C03 多完整覆盖两个。C03 的差异对应稀疏树和插入上浮的读取及引用。两臂均未达到完整内容门槛（各 0/2），两臂均交付了可用笔记（各 2/2）。 [Workflow 完整成果](../../tmp/evals/notes-workflow-v12-001-guard-r1/FINAL_NOTES.md) · [Agent 完整成果](../../tmp/evals/notes-within-course-v12-001/FINAL_NOTES.md)

## 私有 Runner 停批守卫与预检

停批判断从 HTTP 阈值和内存标记改为读取已持久化的 `AiCallLedger` 尝试状态、错误分类和用量状态。供应商失败保留原始 `AiProviderException` 和账本，宿主登记相应停止码，异常向批次边界传播。其他持久化的未确定尝试也先阻断，再进入后续用例。正常供应商响应中的参数、引用或工具契约失败仍按原语义记录，可以继续下一例。诚实的证据不足文本若没有工具调用，单独按文本语义说明，宿主原有 `MODEL_RESPONSE_INVALID` 保留。本批两例均返回原生 `save_note`，该情况未发生。 [私有 Runner Diff](../../tmp/evals/notes-workflow-v12-001-guard-r1/runner-guard.diff) · [原执行前停止记录](eval-preflight-stop-workflow-v12-001.md)

| 离线回归 | 持久化的首例生成账本 | 首例宿主停止码 | 下一例 Run／Request／预留／发送 |
| --- | --- | --- | --- |
| HTTP 300 | FAILED／KNOWN，PROVIDER_HTTP_ERROR | EVAL_PROVIDER_FAILURE | 0／0／0／0 |
| HTTP 403 | FAILED／KNOWN，PROVIDER_HTTP_ERROR | EVAL_PROVIDER_FAILURE | 0／0／0／0 |
| 传输结果 UNKNOWN | UNKNOWN／UNKNOWN | MODEL_OUTCOME_UNKNOWN | 0／0／0／0 |
| HTTP 200，非法工具 JSON | SUCCEEDED／KNOWN | INVALID_TOOL_ARGUMENTS | 1／1／2／2 |
| HTTP 200，未读引用 | SUCCEEDED／KNOWN | INVALID_TOOL_ARGUMENTS | 1／1／2／2 |
| HTTP 200，正常验收并部分交付 | SUCCEEDED／KNOWN | TASK_INCOMPLETE | 1／1／2／2 |

六组离线回归全部通过。停批组保留首例已创建的一个 Run、一个 Request、两个预留和两次模拟发送。跨 JVM 冻结资源、任务和空学习状态一致。原冻结的 501 项和新冻结的 502 项均通过哈希校验，Agent 原冻结 492 项和 51 项运行记录也通过复核。实验使用独立、临时 MySQL、Redis 和 Qdrant 与冻结的 47 个向量点，退出清理成功。真实请求核对为同一冻结原题、任务资源、Skill 和证据数据，只有原生 `save_note`，没有历史人工构造工具消息、参考事实或 Rubric。生产源码、参数策略、历史记录保留，所有新增文件只存本地。 [账本回归](../../tmp/evals/notes-workflow-v12-001-guard-r1/offline-smoke/smoke-results.json) · [跨 JVM 记录](../../tmp/evals/notes-workflow-v12-001-guard-r1/comparison-tests.log)

## 成果语义

先按冻结 `notes-quality-0.1` 检查最终用户可见笔记、实际绑定的原文及必要事实，再读取 Trace 和宿主终态。参考事实采用 **AI-assisted Evidence Review**，状态为 `AI_VERIFIED`，无独立人工标注。Workflow 最终语义由本次 Codex 复核，Agent 沿用既有 AI 辅助复核及 C01.3 追加记录。事实和引用按各成果自己的实质主张计数。 [逐条主张和引用](../../tmp/evals/notes-workflow-v12-001-guard-r1/SEMANTIC_REVIEW.md) · [原 Agent 复核](../../tmp/evals/notes-within-course-v12-001/SEMANTIC_REVIEW.md) · [C01.3 追加复核](eval-review-c01-capacity-v12-001.md)

| 维度 | C01 Agent | C01 Workflow | C03 Agent | C03 Workflow |
| --- | --- | --- | --- | --- |
| 宿主状态／正式交付 | PARTIAL／有 | PARTIAL／有 | SUCCEEDED／有 | PARTIAL／有 |
| 事实，正确／错误／未裁定 | 8／2／0 | 7／0／1 | 6／3／0 | 10／1／0 |
| 必要目标，完整／部分／缺失 | 2／1／0；原为 1／2／0 | 1／2／0 | 2／2／0 | 0／3／1 |
| 引用支持，完整／部分／不支持／未裁定 | 7／2／1／0 | 7／0／1／0 | 6／3／0／0 | 8／2／1／0 |
| 不确定性与范围 | INCOMPLETE | INCOMPLETE | INCOMPLETE | INCOMPLETE |
| 完整内容门槛 | 未达成 | 未达成 | 未达成 | 未达成 |

两臂的 C01 都解释了搬移原理与取模，都缺连续数组队列两端布局的具体对照。Workflow 正确保留了固定容量、只能使用已有槽位及避免整体搬移，在 gaps 将 O(1) 结论留空。依同一 Rubric，Agent 已明确将 O(1) 限于现有容量足够，故追加复核记 C01.3 FULL，实际绑定引用的支持仍是 PARTIAL。Workflow 的固定容量限定本身同样成立，这次记 PARTIAL 的原因是未给出有条件的 O(1) 结论。Workflow 主动说明布局和复杂度的证据边界，额外复述了 ASR 识别不清的移动数量。Agent 的 gaps 另含题外链表缺口。 [C01 双臂原文及绑定引用](../../tmp/evals/notes-workflow-v12-001-guard-r1/FINAL_NOTES.md#c01) · [Agent C01](../../tmp/evals/notes-within-course-v12-001/FINAL_NOTES.md#c01)

C03 中，Agent 用实际案例解释稀疏树空槽与位置编码，也解释了末位插入和按需上浮。两臂都没完整说出完全树的上层全满、末层从左连续。Workflow 解释了数组下标和用量边界，指出稀疏树可能留空，但省掉压紧会破坏位置关系；插入只给复杂度。Workflow 有效引用了按需比较和沿较小孩子下沉的原文，末位补根只在标题提及，正文注明该处证据不足。Agent 有补根依据，但把补位元素写成必然需要下沉，故两臂 C03.4 都为 PARTIAL。Workflow 另有一处把 BST 通用后继条件错误带进有两个孩子的删除分支，属于题外事实错误。 [Workflow C03](../../tmp/evals/notes-workflow-v12-001-guard-r1/FINAL_NOTES.md#c03) · [Agent C03](../../tmp/evals/notes-within-course-v12-001/FINAL_NOTES.md#c03)

## 逐层 Trace 与归因

| Case、臂 | 返回线索 | 选中锚点 | 容量延后 | 实际可见原文 | 最终唯一引用 |
| --- | ---: | --- | --- | --- | ---: |
| C01 Agent | 22 | 42/OCR869、43/OCR943、43/OCR868 | 43/OCR868 | 30，42/43 各 15 | 16 |
| C01 Workflow | 12 | 42/OCR869、43/OCR943、42/OCR713、43/OCR1046 | 42/OCR713、43/OCR1046 | 30，42/43 各 15 | 17 |
| C03 Agent | 19 | 43/OCR981、44/OCR1161、44/OCR1158 | 44/OCR1158 | 24，43/44 为 15/9 | 20 |
| C03 Workflow | 12 | 43/OCR1046、44/OCR1169、43/T10284、44/OCR1134 | 43/T10284、44/OCR1134 | 22，43/44 为 8/14 | 14 |

**C01。** 两臂都打开数组移动 OCR869 和循环队列 OCR943。窗口均给出数组删除 T9858–9860、取模 OCR941/T10204/T10206、容量 T10207，且均实际引用。两臂的返回线索及窗口均未覆盖 OCR933/935 的布局对照或 OCR937 的扩容限定。Workflow 的两个延后锚点也不指向这些关键段落。可以确认观测到的结果集缺少直达线索，无法由这些 Trace 判定是内部召回未命中还是排序截断。Workflow 已经有推导有条件常数时间的相关证据，正文未作推导属于生成组织差异。Agent 的两次拒绝分别是未读引用和非法 JSON，修正后交付；Workflow 首次保存通过，语义缺口与保存契约无关。 [Workflow C01 全链路](../../tmp/evals/notes-workflow-v12-001-guard-r1/C01-workflow-trace.json)

**C03。** Agent 搜到并打开 43/OCR981，引用了稀疏树案例及 T10273/T10275。Workflow 的 12 条线索没有 OCR981，附近的 43/T10284 已入选但被容量延后。Agent 的 44/OCR1161 窗口带入 OCR1162、T10797–10800，支持插入与末位补根。Workflow 的第 16 讲实际窗口从 T10804 开始，主要是下沉后段、复杂度和排序。补根课件 OCR1147 出现在 Workflow 的第八条线索，落在前四锚点之外。T10804/T10805 支持小孩子下沉，未给首步。与完全树形状相关的 Agent 锚点 OCR1158 延后，Workflow 的早段 44/OCR1134 也延后，实际引用的紧凑形状和复杂度证据弱于完整定义。容量延后和未入选四锚点是两个不同的判断。C03 没有重试或二次装包；Agent 第一次保存因 JSON 语法被拒，第二次交付。 [Workflow C03 全链路](../../tmp/evals/notes-workflow-v12-001-guard-r1/C03-workflow-trace.json) · [Agent Trace](../../tmp/evals/notes-within-course-v12-001/TRACE_INDEX.md)

四个 Workflow 实际调用全部 HTTP 200、用量 KNOWN。两份原始生成请求均可核对实际装包、发送和供应商响应后的可见集合，最终引用均是其子集。覆盖来源合法及保存成功只说明宿主验收完成，主张的事实和引文语义分别见复核。 [原始请求、调用账本和交付](../../tmp/evals/notes-workflow-v12-001-guard-r1/TRACE_INDEX.md)

## 资源与金额

| 指标 | C01 Agent | C01 Workflow | C03 Agent | C03 Workflow |
| --- | ---: | ---: | ---: | ---: |
| 模型生成／Embedding 尝试 | 5／2 | 1／1 | 4／2 | 1／1 |
| 保存尝试／拒绝／修正 | 3／2／2 | 1／0／0 | 2／1／1 | 1／0／0 |
| 实际生成输入／输出 Token | 39,941／4,084 | 6,630／1,284 | 27,367／3,191 | 5,508／1,693 |
| 生成缓存命中／未命中 Token | 23,424／16,517 | 0／6,630 | 13,184／14,183 | 1,792／3,716 |
| Embedding 输入／累计治理 Token | 30／44,055 | 44／7,958 | 16／30,574 | 49／7,250 |
| 供应商生成／Embedding 耗时 | 21.641／0.730 s | 8.094／0.438 s | 14.325／0.458 s | 10.467／0.236 s |
| 活动／等待／DB 墙钟 | 28.204 s／65 ms／约 28 s | 9.948 s／73 ms／约 10 s | 19.611 s／47 ms／约 20 s | 11.969 s／56 ms／约 12 s |
| Workflow 完整搜索／原文读取 | — | 1,090／45 ms | — | 816／32 ms |
| 最终请求前的可见原文字块 | 30 | 30 | 24 | 22 |
| 峰值价且输入全未命中估算 | ¥0.112569 | ¥0.023554 | ¥0.080270 | ¥0.0245845 |
| 峰值价按实际缓存命中折算 | ¥0.06665796 | ¥0.023554 | ¥0.05442936 | ¥0.02107218 |
| 保守预留 | ¥0.420135 | ¥0.079136 | ¥0.298490 | ¥0.071224 |

Workflow C01/C03 实际请求估算输入为 23,372／19,411，含一次完整保存余量为 27,980／24,019。冻结容量预检的最坏包络为输入 41,450／41,490，低于各自 55,296 的上限。两例实际原文文字为 6,980／4,757 个 UTF-8 字节，不含 JSON 元数据和外层转义。原文窗的 14,000 限额按序列化窗口装包估算。费用守卫使用更靠内层的实际传输估算和固定 4,096 输出预留，量纲不同于供应商 Token。 [完整请求估算](../../tmp/evals/notes-workflow-v12-001-guard-r1/request-estimates.json) · [Workflow 金额账本](../../tmp/evals/notes-workflow-v12-001-guard-r1/budget.json) · [Agent 资源](eval-report-notes-within-course-v12-001.md)

Workflow 合计 2 次生成、2 次 Embedding、12,138 输入／2,977 输出生成 Token、93 Embedding 输入 Token。用量估算峰值全未命中 ¥0.0481385，按缓存命中折算 ¥0.04462618，均未核对供应商账单。实际新增保守预留 ¥0.150360，每例低于 ¥0.15，批次低于 ¥0.30。承接既有 ¥7.336107 后为 ¥7.486467。Workflow 和 Agent 均请求 `deepseek-v4-flash`，响应均报告 `deepseek-flash`，生成响应的 fingerprint 相同；北京 Embedding 均为 `text-embedding-v4`。计价使用 DeepSeek 峰值未命中／命中输入 ¥2／¥0.04、输出 ¥8，Embedding 输入 ¥0.50，均按每百万 Token。 [DeepSeek 模型与计价](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/) · [百炼北京 Embedding](https://help.aliyun.com/zh/model-studio/text-embedding-synchronous-api/)

## 解释边界

本次是两道同课程新任务的历史探索性比较。Agent 可以使用多轮探索和修正，Workflow 固定一次生成。两臂共享材料、模型配置、Skill、保存契约、引用验收与语义 Rubric，编排和必要提示适配及可用调用次数本身就是比较对象。因此只能比较这两种配置在这些样本中的整体产出和资源，无法隔离单个编排因素的因果效果。两臂运行时段和缓存状态不同，供应商标识和 fingerprint 相同也无法排除后端波动。每题每臂一次，参考事实及语义复核均为 AI 辅助；结果不外推到跨课程或任务总体。
