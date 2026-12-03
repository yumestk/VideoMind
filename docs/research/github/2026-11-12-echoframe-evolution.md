# EchoFrame 演进调研与 VedioMind 借鉴建议

调研日期：2026-11-12（Asia/Shanghai）。只读研究；未运行对方服务、测试或真实模型，未安装依赖。

远端快照：`blackirlsama/EchoFrame`，默认分支 `master`，提交 `642a8e0a58cd5f9898b7b044a03f0d59e2690bf8`，提交时间 2026-11-12 00:31（北京时间）。本次 GitHub API 历史返回 238 条提交记录；数量只作检索范围说明，不作为成熟度指标。VedioMind 对照版本为 `2436af0eb8a88ab9549f3c76273f3f846e441843`，另有本地未提交的 Eval 文档。

## 阅读方式与证据边界

- 结合提交历史、当前源码、工程评测说明、真实验收记录，而不是仅依据 README。
- 下文“代码实现”表示在固定提交中存在相应路径；“验收记录”表示作者在仓库中报告的结果，本次没有独立复现。
- 历史文档有逐次补录、旧结论和待部署项；不能把所有历史方案拼成当前已通过的系统。提交日期也不等于上线日期。
- 与 [2026-11-03 的 Harness 调研](2026-11-03-echoframe-agent-harness.md) 相比，本次重点是后续真实失败、策略快照、证据选择、渐进披露和交付的一致性。

## 1. 演进路线

日期均为北京时间，按提交与记录归纳，不表示作者预先制定了完全相同的阶段。

| 阶段 | 观察到的变化 | 提交证据 |
| --- | --- | --- |
| 2 月 1～12 日：视频业务基础 | 从初始架构逐步加入注册登录、分片上传、视频、互动、弹幕、搜索、消息与部署；Agent 是之后增加的能力 | [初始架构](https://github.com/blackirlsama/EchoFrame/commit/7c51aee)、[网站上线提交](https://github.com/blackirlsama/EchoFrame/commit/f0602e8) |
| 10 月 20～26 日：接入 Harness 并约束业务 | 引入 Agent starter、Runtime/Trace/Hook，随后持久化、真实模型、业务身份桥接，以及任务契约、边界和首批工程评测绑定 | [starter](https://github.com/blackirlsama/EchoFrame/commit/bf92059)、[持久化与模型](https://github.com/blackirlsama/EchoFrame/commit/acf670a)、[任务契约与基线](https://github.com/blackirlsama/EchoFrame/commit/b916598) |
| 10 月末～11 月 3 日：长任务与反馈报告 | 增加上下文边界、技能工具范围、报告读取与复用；反馈分析移向持久化、有预算的后台工作流，随后移除旧执行管线 | [后台分析](https://github.com/blackirlsama/EchoFrame/commit/f5ca6b3)、[移除旧管线](https://github.com/blackirlsama/EchoFrame/commit/79465af) |
| 11 月 5～7 日：真实失败与运行治理 | 撤回未通过质量验收的 Prompt 实验；增加分层记忆、上下文压缩、执行策略快照及发布/恢复验收记录 | [撤回实验](https://github.com/blackirlsama/EchoFrame/commit/8341429db4ca543acee605bc54969b558dd546a7)、[记忆与压缩](https://github.com/blackirlsama/EchoFrame/commit/c6a276a)、[策略快照](https://github.com/blackirlsama/EchoFrame/commit/bf0b5c8) |
| 11 月 8～12 日：证据质量与用户交付 | 从代表材料、相似度桶继续迭代到重排与单次全局确认；收敛 Skill/参考资料/工具披露，最新代码增加小材料直读；报告预览、阅读和下载统一为保存的正式文档 | [渐进披露收敛](https://github.com/blackirlsama/EchoFrame/commit/c9691d6e4e94046f4eab9b0eaae07649c7ef25a8)、[反馈重排](https://github.com/blackirlsama/EchoFrame/commit/4bd2f3ad92d1f738ea06016bb8e163e9a95058e2)、[统一报告文档](https://github.com/blackirlsama/EchoFrame/commit/5a3c103892a1576d74b874c47346b22efb76c646) |

核心观察：演进逐渐从“增加 Agent 能力”转向“解释真实失败、约束证据和成本、保证交付可核实”。这是一种从历史归纳的方向，不证明所有能力已经成熟或所有质量问题已经解决。

## 2. 最值得借鉴的做法

### 2.1 分开报告工程通过与真实任务质量

[当前 Eval 说明](https://github.com/blackirlsama/EchoFrame/blob/642a8e0a58cd5f9898b7b044a03f0d59e2690bf8/agent/eval/README.md) 明确：24 条场景仍为 draft，其中 7 条绑定工程 fixture；沿用 JUnit，不新增评测服务。脚本模型结果标为 `semantic_quality=NOT_ASSESSED`，没有真实素材与人工/SQL 核实的任务不升级为已验收。

[真实视频 v2](https://github.com/blackirlsama/EchoFrame/blob/642a8e0a58cd5f9898b7b044a03f0d59e2690bf8/agent/eval/baselines/real-video-v2.md) 记录：部署和功能检查通过，但相似采样帧被解释为连续日出运动，语义状态仍有问题、待人工复核。减少调用次数也没有直接记成延迟或全链路成本改善。

VedioMind 适配：`SUCCEEDED`、有笔记、引用 ID 合法分别只能证明对应工程事实；正确性、引用支持与知识覆盖需独立评分。当前 [METHODOLOGY](../../../evals/METHODOLOGY.md) 和 [PLAN](../../../evals/PLAN.md) 已采用该区分，继续执行约 10 例人工评测即可，不因对方工具更多而扩张本轮范围。

### 2.2 用原失败复测，允许撤回看似合理的 Prompt

[真实 Harness v4](https://github.com/blackirlsama/EchoFrame/blob/642a8e0a58cd5f9898b7b044a03f0d59e2690bf8/agent/eval/baselines/real-harness-v4.md) 保留 v3 失败：中文日期约束丢失、零反馈时模型跳过报告保存。修复后在同服务器、素材和模型上重跑原问题，并补标准日期、非法日期、非空报告对照；同时区分原候选与之后尚未复测的补丁。

[11 月 5 日撤回提交](https://github.com/blackirlsama/EchoFrame/commit/8341429db4ca543acee605bc54969b558dd546a7) 记录两次真实报告仍出现话题交叉和重要观点遗漏，撤回新增综合指令，独立保留可靠性修复。成员分配覆盖通过，没有被当成内容质量通过。

VedioMind 适配：每次优化先写明针对哪类失败、预期改善和保护指标；保留旧输出、错误与 Trace。复测原例并检查其他案例，允许无收益/退化结论，不能反复重跑后只展示最好一次。

### 2.3 定位知识在流水线的哪一段丢失

[代表材料验收](https://github.com/blackirlsama/EchoFrame/blob/642a8e0a58cd5f9898b7b044a03f0d59e2690bf8/agent/docs/代表材料三工具实施与验收.md) 保留材料预算失败和相似度实验：高门槛造成过多小簇，降低门槛又出现混合话题。文档没有把聚类成员数当成经过逐条语义确认的主题人数。

[重排设计与补录](https://github.com/blackirlsama/EchoFrame/blob/642a8e0a58cd5f9898b7b044a03f0d59e2690bf8/agent/docs/反馈报告粗排与精排技术方案.md) 将标注观点按“来源存在 → 粗排候选 → 证据包 → 正式主题”逐段对账，区分 Top 20、Top 3、全局确认阶段的损失；跨题材留出集和生产故障注入仍待验证，单个样例成功不能外推。

VedioMind 应改用课程业务阶段：**原始课程材料 → 索引/召回 → read_evidence 实际结果 → 最终模型上下文 → 笔记事实与引用**。对缺失知识分别判为材料/转录问题、召回问题、工具未读取、预算截断或生成遗漏。首轮先人工对照，不急于自动建设所有阶段指标。

不能照搬“最多五桶”等反馈业务参数。课程笔记的定义、公式前提、反例可能低频而必要；向量相近也不保证适用条件相同。

### 2.4 小材料直接读，复杂处理以实际预算为条件

当前 [FeedbackCompression](https://github.com/blackirlsama/EchoFrame/blob/642a8e0a58cd5f9898b7b044a03f0d59e2690bf8/agent/src/main/java/com/tianmu/agent/feedback/FeedbackCompression.java) 的 `directMaterial` 对清洗、精确去重后证据计算字节预算；[准备服务](https://github.com/blackirlsama/EchoFrame/blob/642a8e0a58cd5f9898b7b044a03f0d59e2690bf8/agent/src/main/java/com/tianmu/agent/feedback/FeedbackPreparationService.java) 优先尝试它，超限再进入原向量/重排路径。[配置](https://github.com/blackirlsama/EchoFrame/blob/642a8e0a58cd5f9898b7b044a03f0d59e2690bf8/agent/src/main/java/com/tianmu/agent/feedback/FeedbackTieredProperties.java) 默认 32768 字节；这不是精确 Token 数，也不是 VedioMind 应照用的阈值。

相关文档将 11 月 11 日分层入口标为本地实现、部署待另行验证。本次不能声称它已经证明了质量或成本收益。

VedioMind 借鉴的是按材料规模选择处理路径，与此前“能放下就完整提供、放不下再检索”的方向相符。跨视频 Agent 的自主取证和单视频快速问答是不同路径，不能据此跳过现有范围、权限或总预算限制，也不应在第一轮 Baseline 前顺手改造。

### 2.5 让 Trace 和版本快照服务于解释结果

[执行策略快照源码](https://github.com/blackirlsama/EchoFrame/blob/642a8e0a58cd5f9898b7b044a03f0d59e2690bf8/agent/src/main/java/com/tianmu/agent/core/ExecutionPolicySnapshot.java) 保存模型、上下文投影、预算、超时、业务资源版本及完整性哈希；[验收补录](https://github.com/blackirlsama/EchoFrame/blob/642a8e0a58cd5f9898b7b044a03f0d59e2690bf8/agent/docs/策略快照续项发布与验收.md) 区分历史节点使用的初始策略和后续有效策略、取消后的不完整用量、已持久阶段恢复和普通 RUNNING 丢失。快照不包含凭据，也不代替实时授权。

VedioMind 已有预算、账本、执行记录和 Skill 指纹，现阶段应把它们串成可导出的 case/trial/run 证据包：版本及有效配置、实际模型输入/工具结果的受控快照或可还原引用、停止原因、产物、用量完整性和评分。仅存哈希不能还原内容；完整 Token usage 也不天然等于费用账单。

先做最小受控 JSON/JSONL 导出和人工阅读；是否需要独立 Trace UI、Kafka/ClickHouse，应由后续查询需求和数据量决定。

### 2.6 收敛上下文与正式交付，而不是持续增加提示

[渐进披露提交](https://github.com/blackirlsama/EchoFrame/commit/c9691d6e4e94046f4eab9b0eaae07649c7ef25a8) 和 [上下文装配源码](https://github.com/blackirlsama/EchoFrame/blob/642a8e0a58cd5f9898b7b044a03f0d59e2690bf8/agent/src/main/java/com/tianmu/agent/model/HarnessContextBuilder.java) 减少 Skill 正文、工具 Schema 和资源的重复注入；新工具仍受任务和宿主权限限制。[正式报告统一提交](https://github.com/blackirlsama/EchoFrame/commit/5a3c103892a1576d74b874c47346b22efb76c646) 让聊天预览、独立阅读与下载使用同一保存的 HTML，避免旧展示组件遮蔽新产物。

VedioMind 已有独立 `skills/*/SKILL.md`、目录元数据和 `read_skill`，不需重新实现。后续根据 Trace 检查是否重复发送、是否带入无关学习状态；Eval 应评分真正保存并展示给学生的笔记版本，记录初始交付与人工编辑，不能只评模型草稿。

## 3. 当前建议与优先级

| 优先级 | VedioMind 行动 | 理由及边界 |
| --- | --- | --- |
| 现在 | 沉淀方法论与第一轮计划，确认课程材料、目标、人工核实者和费用上限 | 已有本地文档草稿；缺材料和预算不能启动付费评测 |
| 第一轮运行前 | 最小 case/trial/run 关联、配置快照、证据导出、学习状态隔离及无付费演练 | 使 10 个案例可解释、可复查，不建设完整平台 |
| 第一轮 | 人工核实 Ground Truth、冻结 Dataset/Rubric，运行后分开记录工程状态与语义质量 | 先取得真实 Baseline，再决定优化位置 |
| 第一轮后 | 按材料、召回、读取、上下文、生成、交付归因；小批改动、同条件复测并保留失败 | 防止凭一次成功增加 Prompt 或扩大预算 |
| 暂缓 | 新增复杂长期记忆、情绪识别、多路前处理、多 Agent、反馈五桶聚类或独立 Trace 平台 | 本次研究不能证明它们能提高当前跨视频笔记质量；需有具体失败和对照收益后再决定 |

本调研不修改既有方法论版本、评分门槛或实施计划，不代表第一轮 Dataset 已完成。后续 Eval 继续先读项目方法论，再依据本轮目标冻结标准。第一轮仍保持约 10 个真实案例、小样本人工评测、最小必要工具。
