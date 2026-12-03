# bounded-study-v9 真实模型探索复测 · 冻结与授权方案

实验 ID `notes-exploration-005-v9`，2026-11-25。Phase A 零付费预检，Phase B 等待本轮明确授权。真实 Trial 为 0。

## 冻结对象与可比较性

- 采用方法论 `1.1.0` 和计划 `0.12.0-draft`。开发集 `0.1.0-draft`、候选参考事实 `UNVERIFIED`、`NONE_EXPLORATORY`。本轮只做工程核对和逐例语义复核，保留全部结果，不计算正式合格率、覆盖率或统计显著性。[方法论](../../evals/METHODOLOGY.md) · [计划](../../evals/PLAN.md)
- 工作区的 `HEAD` 为 `c3e41ff378d1f1c0ce0c46114c7c7060e3aaed27`，`main` 与本地 `origin/main` 同步。实际被测代码由这次提交的 `git archive` 编译，生产代码 diff 为空。工作区另有已存在的 RAG、Rerank、账本及测试改动，未进入被测快照。为本轮适配的 Runner 保存在私有目录，适配范围为隔离服务地址、冻结校验、Trace 记录和停批规则。
- 编译并加载得到 `bounded-study-v9`、`course-notes` Skill 4。按照 Prompt／工具 Schema／Skill 指纹顺序，分别为 `294b3cc2505ac2d445fe4c49d9567954b97ecaf1af8a3f1b87265c81e1815ce3`、`50ca5d7d06e2d7da337087b6177c006f6d236b792aa393bbefd30eb981916dd4`、`ac6a3a78edf325903dff5c436aed32b082c6924e427620dd5070c465d4024c76`。004 使用 v7、Skill 3，三个指纹均不同。README 与历史恢复报告中的 v8 是历史候选。实际追踪 Host 层已读快照、逐轮纠错、`fitsSave()` 和产物事务。单视频修订修复在本轮策略之外。[v8 工程回放](../../evals/runs/notes-recovery-20261115/REPORT.md) · [v9 修复报告](fix-report-agent-backend-2026-11-25.md)
- 沿用 004 的完整材料 SQL，SHA256 `eaa21de6b85e1ece78ccad63e41bd9c691390214489dbe0507412622b3bf9ab0`。三个视频均为 `t1-v1-p2`，视觉状态 `AVAILABLE`。固定知识块处理器 V1，细粒度索引关闭，Rerank 关闭。冻结 47 个 V1 向量点，逐个核对 ID、版本、媒体、处理器和 1024 维向量，与 SQL 向量归一化后最大分量差约 `1.62e-08`，通过重建独立集合后的回读检查。004 沿用当时共享集合，本次使用相同点的独立集合，内部索引布局与共享进程负载可能不同。历史查询向量可以辅助回放，无法预知新模型会发出哪些查询。
- 与 004 相同的请求别名 `deepseek-v4-flash`，关闭 thinking。Embedding 为北京 DashScope `text-embedding-v4`、1024 维。两家 endpoint 均通过配置检查，密钥不进入实验输出。官方目前标明 DeepSeek 旧别名映射到 `DeepSeek-V4.1-Flash-1017`，服务端快照、模型随机性和实时 Embedding 仍可能引入漂移。v7 到 v9 改变了多个宿主策略和 Skill／Schema，不作单因素因果归因。[DeepSeek 官方文档](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/) · [阿里云 Embedding 文档](https://help.aliyun.com/zh/model-studio/text-embedding-synchronous-api/)

## 案例与事前观察

按 N01 → N02 → N03 串行，各执行一次。使用 004 的原样用户文本、各自的私人课程、新会话与新 requestId／runId。预检已确认三例学习状态均为 `notes=[]`、无提交记录、掌握状态 `UNKNOWN`。评分材料、历史输出和预期工具顺序留在人工复核侧。三例预期为完整、有依据的笔记，诚实的部分交付单独记录。

| Case | 范围 | 原始用户任务 | 004 结果与本次核对 |
|---|---|---|---|
| N01 | 42、43 | 结合第14、15讲，整理一份复习笔记，对比数组、单链表和双向循环链表的存储与访问特点，说明为什么操作复杂度需要区分定位节点与修改指针。 | FAILED／INVALID_TOOL_ARGUMENTS，无成果。核对视频 43 的关键线索是否实际读取，定位及改指针的前提是否保留，部分覆盖是否诚实交付。 |
| N02 | 42、44 | 根据第14、16讲，整理Stack、Queue、Priority Queue的取出规则对照笔记，说明二叉堆与优先队列的关系。 | FAILED／INSUFFICIENT_EVIDENCE，无成果。核对首次读取失败后的恢复、三种规则及堆的关系、gaps 是否来自任务必要目标。 |
| N03 | 43、44 | 结合第15、16讲，整理BST与Binary Min Heap的区别：它们分别约束哪些节点的大小关系，主要支持什么操作？ | SUCCEEDED，交付一份成果，读到两侧，父子大小关系的表达仍待人工核实。核对两侧确实读取、性质与操作是否分别对照、概览及原文是否支持。 |

每例分别记录结构是否通过、引用是否在目标决策前已读、笔记是否正式交付、结论是否受原文语义支持、任务是否完整回答。按搜索线索 → 已读原文 → 保存请求可见证据 → 最终引用 → 原子结论核对。在历史未交付的案例里也保留工程失败，内容记 N/A。使用[历史 v7 报告](../../evals/runs/notes-exploration-004/REPORT.md)和[候选人工核实表](../../evals/datasets/notes-baseline-001/REVIEW_FIRST_BATCH.md)。

对 EXPLORE、READ、FINALIZE，逐轮记录剩余轮数、工具、时间及 Token。用实际请求大小、读取结果、延后锚点和预算拒绝区分单窗口上限与整批保存余量。只有 Trace 出现对应分支时才报告 `fitsSave()` 的实测表现。v8 的离线回放用于说明机制，v9 原子交付也只有在相应路径被触发时才能有本轮真实证据。单视频证据装包、Web 和 MQ 在本实验之外。

## 调用量与费用

维持原单任务硬预算。6 决策轮、10 工具调用、2 修正轮，最多 8 次生成、6 次检索实际尝试，96,000 治理 Token，单请求输入上限 55,296，输出配置上限 8,192。Agent 单决策输出最多 4,096，首次 READ 最多 1,024。活动时间 120 秒、总截止 600 秒，材料最多 12。通过已冻结任务直接启动 Workflow，额外路由、Rerank、评审和重新索引均为 0 调用。

| Case | 最大供应商尝试 | 保守预算内估算 |
|---|---|---:|
| N01 | DeepSeek 8、Embedding 6，合计 14 | ¥0.388608 |
| N02 | DeepSeek 8、Embedding 6，合计 14 | ¥0.388608 |
| N03 | DeepSeek 8、Embedding 6，合计 14 | ¥0.388608 |
| 合计 | 42 | ¥1.165824 |

按未缓存峰值 2 元输入、8 元输出／百万 Token，Embedding 按北京 0.5 元输入／百万 Token。用 `96,000 × 2 + 8 × 4,096 × (8−2)` 微元计算每例保守估算，给全部治理 Token 先按较贵输入计，再计最大输出补差。供应商 usage 可能与宿主估算不同，软件预留上限不等于账单保证。[DeepSeek 官方计价](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/) · [阿里云北京计价](https://help.aliyun.com/zh/model-studio/text-embedding-synchronous-api/)

001–004 已知用量累计折算 **¥0.585625**，完整累计预留 **¥4.520968**。本批提请授权的新增预留硬上限为 **¥2.00**，授权后累计预留最多 **¥6.520968**，低于历史 ¥10 记账边界。旧预留不退款，不与费用估算相加。所有尝试出网前按正文与输出上限保守预留。供应商异常、UNKNOWN、环境或版本校验失败、货币预留不足即停批，保留已发生的情况，不追加 Trial。

## 执行与归档

仅在收到明确授权后，从项目根目录运行：

```sh
bash tmp/evals/notes-exploration-005-v9/run_v9.sh run
```

入口先核对源码、编译产物、Runner、资源、参数、材料和向量快照的哈希，再在全新的本地 Docker MySQL、Redis、Qdrant 上重复无付费预检。隔离数据库名为 `vediomind_eval_notes_exploration_005_v9`。容器仅绑定回环地址，所有写入在独立容器，结束删除容器和卷。运行标记与历史货币记录阻止重启后再跑同一批。原始业务库、现有集合与历史报告不改动。

- 私有归档 `tmp/evals/notes-exploration-005-v9/`，Git 忽略。预检文件包括 `manifest.json`、`resources.json`、`tasks-preflight.json`、`freeze.sha256`、`preflight.log`。
- Phase C 新建 `run.log`、`budget.json`、模型请求文件和各 Case 子目录，导出 Run、Step、Artifact、事件与供应商账本。路径索引、费用汇总 `summary.json`、候选人工复核 `REVIEW.md` 和交付笔记 `NOTES.md` 放在同一私有目录。复核表按结论关联已读证据及视频时间，标明必要条件、缺口和待人确认处。
- 可共享结果报告另存 `docs/experiment/eval-report-bounded-study-v9-005.md`，保留历史对照、失败归因及证据确定性、实测覆盖与仍待验证的结论。当前仍无真实结果，保留三例探索性定位，评委调用为 0。

## Phase A 实际结果

- 干净提交源码离线编译成功。隔离预检通过，三例的原样任务文本、材料范围、策略与空学习状态和 004 逐项一致。预算数学与超限拒绝自检通过，隔离账本 `ai_call_attempts` 行数为 0，未生成实时运行标记或费用预留文件。正式供应商认证及当时服务状态只能在获授权执行时确认。
- 使用 v9 重新运行已有 `ReplayReadFailures.java`，读取 004 保存的工具参数及冻结原文。旧首批锚点分别返回 N01 30 条、N02 24 条、N03 30 条原文，各明确延后 2 个锚点。N02 回放维持 READ 和 1024 输出上限。这验证窗口与预算分支，尚未观察真实模型处理延后锚点、整批 `fitsSave()`、交付行为或语义质量。[私有回放结果](../../tmp/evals/notes-exploration-005-v9/replay-004-v9.json)
- 冻结时验证 486 项文件哈希。原始 Qdrant 只执行向量点读取，临时容器均由退出清理。Phase B 的唯一执行阻塞是本轮费用和材料使用的明确授权。若授权后的预检发现环境或冻结条件变化，会停止并保留日志。
