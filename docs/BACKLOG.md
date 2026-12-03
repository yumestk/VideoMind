# VedioMind Backlog

当前研发周期已结束。基线为 `harness-v12` / `f5ce24162cb9b40cd095c28134f28ca259c70032`，见 [研发总结](RESEARCH_SUMMARY.md)。本页保存问题、候选方向和重新启动所需的证据。各项均处于暂缓状态，由下一阶段另行选择。

## 已确认的问题

| 事项 | 问题背景与候选方向 | 暂缓原因 | 重新启动条件 | 依据 |
| --- | --- | --- | --- | --- |
| 语义目标覆盖与补读 | C01/C03 Agent 两侧已有原文，B1-B 均跳过，仍缺布局对照、完整树形或操作限定。考虑用必要事实与证据状态复核缺口，先区分未发现、未选读、未入包和已见未用。模型仍负责判断语义覆盖并如实记录 gaps。 | 两道课内题能说明来源覆盖的边界，尚未说明哪种语义缺口识别能稳定改进质量。 | 在新保留集中复现同类缺口，能离线标定有明确依据的补读机会，并核算无关上下文与首存预算。 | [课内 Trace](experiment/eval-report-notes-within-course-v12-001.md) · [B1-B 准入决策](adr/0029-use-host-led-bounded-evidence-supplement.md) |
| 检索排序、读窗及装包 | C01 两臂均未返回关键布局课件。C03 Workflow 有锚点容量延后，也有已召回但未入前四的补根课件。候选包括改善混合召回的局部排序、消除重叠窗口、按问题所需证据分配窗口。继续逐层度量召回和可见原文。 | 现有 Trace 只能定位到外部结果层，缺少内部候选以区分未召回和后续截断。用已知新题调整会污染后续检验。 | 能在独立材料或 Development Set 重现缺失，冻结指标与相同容量后，分别测排序、读取和最终装包的增量。 | [历史 RAG 消融](experiment/eval-report-v3.md) · [同题逐层 Trace](experiment/eval-report-workflow-v12-001-guard-r1.md) |
| 跨课程保留集与完整 Eval | 现有真实语义对照只覆盖同课两题，参考事实和结果均为 AI 辅助审核。开发案例仅用于调试。未来冻结不同课程、材料质量和任务难度的保留集，补充部分支持、错误前提及证据不足场景。 | 当前只有课内证据，部分预留案例有题目接触或事实审核缺口，F01 及其他候选尚未进入批次。 | 确定独立材料的合法使用范围，冻结事实、限定条件及多维 Rubric，研究人员能复核关键争议，并单独确认预算和执行方案。 | [Dataset 盘点](experiment/generalization-prep-bounded-study-v12.md) · [预留事实审核材料](experiment/generalization-review-bounded-study-v12.md) · [Eval 方法论](../evals/METHODOLOGY.md) |

## 待验证的假设

| 事项 | 问题背景与候选方向 | 暂缓原因 | 重新启动条件 | 依据 |
| --- | --- | --- | --- | --- |
| B2 Context Projection | 多轮原文、历史生成和工具观察共同推高累计输入，软收尾可能早于硬上限。候选是把可恢复的完整历史与模型当轮上下文分开，按阶段投影必要任务、原文、工具状态及错误反馈。 | 尚无证据表明可安全裁除哪一部分历史，投影可能改变原生消息配对、缓存前缀、可见引用集合及回放指纹。 | 在冻结 Trace 上证明原生协议、已读引用语义、Checkpoint 与跨进程请求指纹一致，量化可用余量，再决定是否独立消融。 | [006 上下文分解及软收尾](experiment/eval-report-bounded-study-v9-006.md) · [课内请求复算](experiment/eval-report-notes-within-course-v12-001.md) · [Runtime](../server/src/main/java/com/example/server/service/StudyAgentRuntime.java) |
| T2 保存契约简化 | 006 的字段错层表明 Schema 会消耗修正机会。候选是直接使用宿主已分配的输出槽，省去模型回填，并评估能否从验收后的引用派生材料覆盖。模型保留主张、引用选择及语义缺口。 | T1 已改善定位。自动推导是否能减少真实拒绝尚待验证，契约变化涉及 Schema、回放和权限，材料覆盖只是一项结构事实。 | 现行 T1 下仍可复现重复错层、冲突或高频拒绝，并能用历史参数验证候选契约中权限、来源版本与幂等交付的边界。 | [006 契约失败](experiment/eval-report-bounded-study-v9-006.md#n02) · [007 T1](experiment/eval-report-bounded-study-v10-t1-007.md) · [工具 Schema](../server/src/main/java/com/example/server/service/StudyAgentSpec.java) |
| S3 Skill 压缩或按阶段提供 | S2 把完整原版 Skill 放入系统消息。候选是保留总约束、按阶段给出当前所需指导，或压缩重复内容，观察首轮容量、缓存及质量。 | 009 只验证了预加载的单次路径。缩短原文可能遗漏保存、引用或缺口约束，也可能改变跨轮缓存，资源收益尚待测量。 | 定位 Skill 在请求容量或费用上的实际瓶颈，能检查规则保持、缓存、恢复和指纹变化，冻结单因素对照。 | [S2 设计](experiment/eval-design-s2-host-load-course-notes-2026-11-26.md) · [009 资源记录](experiment/eval-report-bounded-study-v12-s2-009.md) |
| 更强的确定性 Workflow 与自适应路由 | 单查询单轮 Workflow 成本低，但 C03 覆盖较弱。候选是在固定预算内按任务结构组织检索，或在证据分散、置信不足或需修正时选择有界 Agent。 | 目前对照只有同课程两题且 Agent 为历史结果，证据不足以确定路由阈值。评测臂只存在于私有 Runner。 | 在不按 C01/C03 定制规则的前提下，用 Development Set 校准、在新保留集配对比较质量、费用和延迟，并记录路由误判的代价。 | [Workflow 设计与公平性](experiment/eval-design-workflow-vs-agent-v12.md) · [历史对照](experiment/eval-report-workflow-v12-001-guard-r1.md) |
| 后端定点修复的范围外项 | 11-25 单独登记了范围外索引阻塞与 Rerank 超时的用量汇总展示。候选是分别复核提交时索引准入范围，以及超时账本到展示的映射。 | 当时明确排除，现有 Agent 对照未测这些场景。 | 在冻结基线上分别重现，并明确行为契约与隔离验证范围。 | [定点修复的范围说明](experiment/fix-report-agent-backend-2026-11-25.md#范围与部署影响) |

## 未来探索

| 事项 | 问题背景与候选方向 | 暂缓原因 | 重新启动条件 | 依据 |
| --- | --- | --- | --- | --- |
| VideoAgent 启发的主动视觉感知 | 教学图示、公式或动态操作可能只在画面中完整出现。可以从有限时间范围内按需取原始关键帧或短片段，只把可定位、版本化的观察纳入证据。 | 当前冻结流程使用字幕和已索引 OCR。尚未量化视觉新增信息的质量收益、费用、访问权限及引用验收成本。 | 有人工可核查、依赖画面且现有字幕/OCR 证据不足的一组新题，并定义最小取帧预算、来源身份和访问控制。 | [识别与过滤实测](experiment/eval-report-multimodal-v2.md) · [多模态证据 ADR](adr/0015-persist-multimodal-evidence-for-study-videos.md) · [006 候选项](experiment/eval-report-bounded-study-v9-006.md) |
| VideoTree 启发的层次化检索 | 长视频细粒度窗口能节省输入，但跨章节覆盖和局部精排可能冲突。考虑课程、章节、时间段到原文的逐层定位，最终回到可引用的字幕或 OCR。 | 现有对照没有证明层次索引在同等预算下优于章节感知平面索引，新增构建和版本维护也有成本。 | 建立多章节及跨课程案例，冻结同证据、同容量的平面对照，能分别比较定位、原文覆盖和最终语义质量。 | [版本化知识索引 ADR](adr/0018-build-a-versioned-long-video-knowledge-index.md) · [跨章节检索消融](experiment/eval-report-v3.md) |
