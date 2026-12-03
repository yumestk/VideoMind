# Xiaoc7r/DOVideo-AI 调研与 VedioMind 借鉴建议

- 调研日期：2026-10-11
- 仓库：https://github.com/Xiaoc7r/DOVideo-AI
- 检查提交：`df4fa83a78a51dfa1718606bf47cf49942e1112e`
- 方法：读取公开源码快照，对照当前 VedioMind。未运行上游应用、未调用收费 AI、未验证上游线上表现。以下“已实现”指代码中存在对应路径，不代表性能或生产可靠性已获验证。
- 本文是设计参考，不是实施计划；分层观测面板仍保持此前 Roadmap 中的“待定”。

## 结论

值得借鉴的重点是按目标生成结构化产物、时序多模态证据、查询感知检索，以及可测量的执行预算和质量评测。已有的事务消息、持久化会话和原文 Segment ID 校验应继续保留。不能因为上游使用 Agent、Qdrant 或 Checkpoint 就直接整体移植。

## 1. 按目标和模式生成产物：最适合近期的产品扩展

[ModeRegistry](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/mode/ModeRegistry.java) 注册通用、学习、审查和创作模式；模式定义 Planner/Executor/Critic 指令以及必需的产物段落。[AnalysisResult](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/dto/AnalysisResult.java) 用结构化字段表示结论、证据、建议和 sections。

- 学习：知识大纲、重点难点、自测题与答案、易错点。
- 审查：逻辑漏洞、夸大表述、遗漏点、存疑结论。
- 创作：高光片段、备选标题、简介与口播要点。

对我们：先增加一个“学习笔记”产物，复用已持久化字幕，支持本地视频和 URL 来源。用户可以明确选“提炼知识点”或“生成自测题”；V1 可直接结构化生成并校验，无需同步引入三角色循环或自动模式路由。

结构上应把产物与媒体基础数据分离，记录类型、目标、模型/Prompt 版本、生成时间及来源字幕版本，避免覆盖唯一 aiSummary。引用继续返回 Segment ID，由后端回填原文和时间。审查模式只能声明“视频内论证检查”，不能把它包装成外部事实核查。

## 2. ASR + OCR + 关键帧：补上视频画面信息

[VideoContextService](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/VideoContextService.java) 使用场景变化检测（阈值 0.35）和 30 秒保底抽帧，对相邻图片做 dHash 去重；ASR、OCR 分支使用独立有界线程池；合并为约一分钟的 VideoSegment，包含字幕、OCR 文本、证据帧和时间区间。[OcrUtils](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/utils/OcrUtils.java) 实际调用 Tesseract 的 chi_sim+eng 识别，不是通用视觉大模型。

借鉴价值：课程 PPT、录屏命令、板书中“画面有、语音没有”的内容可以成为可追溯证据。ASR/OCR 单路失败仍能保留另一路产物，但产品应显示缺失的模态，避免把不完整输入当完整理解。

对我们：先对本地上传视频做章节关键帧与 OCR，保留现有句子级字幕精度，帧通过时间关联，不必把字幕改成一分钟粒度。仅有关键帧图片不能自动称为多模态理解，需让识别内容参与检索/回答。

重要边界：[MediaIngestService](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/MediaIngestService.java) 的 URL 路径仍是 yt-dlp 下载完整视频再上传 MinIO；我们是平台字幕导入加官方 iframe。现有 URL 数据没有可供 FFmpeg 抽帧的文件，嵌入播放器也不提供任意读帧能力。不能假定两种来源都立即支持 OCR，也不应为此自动恢复完整视频下载。

## 3. 内容复用和按目标区分结果

[AnalysisTaskKeys](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/utils/AnalysisTaskKeys.java) 和 [AiService](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/AiService.java) 将内容预处理复用与目标/模式结果区分：同一视频的 ASR/OCR 尽量只做一次，不同目标复用基础上下文；目标和模式进入结果标识。

[AgentCheckpointRepository](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/repository/AgentCheckpointRepository.java) 以 MySQL 保存检查点，Redis 作为缓存；事务提交后才写入部分缓存路径。Agent 的 Executor 草稿也可保存，重试从 Critic 继续。

我们已具备字幕、总结、章节复用。后续新增学习笔记或 OCR 时，沿用“成功产物持久化并复用”的原则即可；当前没有必要新建通用 Checkpoint 框架。跨媒体内容去重还需要处理所有权、来源版本、删除后的资源引用关系，适合独立选型。

## 4. 长视频检索：摘要找范围，原始片段作证据

[VideoChunkingService](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/VideoChunkingService.java) 按五分钟切块，生成摘要、关键词和向量；[VideoEvidenceRetrievalService](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/VideoEvidenceRetrievalService.java) 综合语义、文本关键词、OCR 关键词选 Top 3 块，然后对原始片段排序；[LongVideoContextService](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/LongVideoContextService.java) 再限制上下文字符预算。Qdrant 不可用时还有本地向量/关键词路径。

借鉴价值：可以把检索做成用户功能——“视频里哪里讲到了连接池？”返回时间、原文、证据来源，而不只把 RAG 隐藏在问答后端。

不能照搬固定五分钟、Top 3 和评分权重。它们不一定适合我们的视频；全视频概括尤其可能漏掉未召回章节。我们可优先利用已有语义章节划定范围，保留原始 Segment ID，再用评测比较全文上下文与检索方案。需要分别设计局部问题检索和全局总结策略。

## 5. 有限 Agent 循环与预算约束

[AgentLoopService](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/AgentLoopService.java) 在 Planner、Executor、Critic 之间编排，Critic 不通过时按缺失要求和时间范围补充证据，默认最多两轮；[AgentExecutionBudget](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/AgentExecutionBudget.java) 传播执行截止时间，避免每次下游调用独立超时导致总时间失控。

可以借鉴：最大时长、最大轮次、调用预算、失败恢复、达到上限后保留质量警告。这些控制比三个角色名称本身更有价值。

暂不建议所有简单总结/问答都走三角色循环。应先证明它对复杂分析的质量收益，衡量额外延迟、调用次数和成本。上限内结束也不等于结果正确。

## 6. 观测、成本与评测：有基础，但不等于完整运营平台

[AgentTelemetry](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/AgentTelemetry.java) 记录 trace、阶段耗时、模型调用、估算 Token/成本、失败和复用计数；采用最多 500 条内存 trace 加 Redis 七天快照。

实际局限：

- Token 根据非 ASCII 字符数与 ASCII 字符数估算，并非供应商返回 usage；成本不能当作真实账单。
- 七天 trace 不是长期成本账本，也没有据此证明全局 P95、完整 ASR 成本或完整管理员 Dashboard。
- [AnalysisController](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/controller/AnalysisController.java) 的 agent-trace 和 agent-evaluation 校验媒体所有权，普通资源拥有者可访问；[AdminController](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/controller/AdminController.java) 的管理员权限用于失败任务列表和重投。与我们规划的“技术观测面板仅管理员可见”不同。

对我们：保留此前待定 Roadmap。未来优先记录供应商实际 usage、ASR 时长、阶段/重试明细与模型价格版本，估算值明确标注；后端做管理员权限校验，用户接口返回简化进度。监控数据与业务执行解耦，观测记录失败不应造成昂贵阶段重复执行。

[OfflineAgentEvaluationRunner](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/OfflineAgentEvaluationRunner.java) 有评测入口，[golden-video-tasks.json](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/resources/evaluation/golden-video-tasks.json) 包含四个人工小样本：音画互补、纯语音、纯画面、音画冲突。它会调用真实 Agent/模型，不是完全无外部调用的离线单元测试。

[EvidenceVerificationService](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/EvidenceVerificationService.java) 的支持校验主要是时间区间、引用文本包含关系和 claim 字符串对应；“找到原文”不等于“原文在语义上支持结论”。评测脚本按结构、支持比例和关键词覆盖记录结果，未见失败阈值触发非零退出的 CI 门禁。

我们可建立更真实的短/长视频、无答案、跨章节、指代追问评测，区分引用有效性、语义支持、事实正确性与检索召回率。

## 7. SSE、上传体验与 CI

- [TaskEventService](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/TaskEventService.java) 支持 SSE 和 Redis Pub/Sub 跨实例分发；先注册订阅再读取当前状态，处理初始快照与实时事件竞争。[taskEvents.js](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/client/src/taskEvents.js) 提供退避重连、取消、终态释放和会话失效检查。可借鉴这些边界；阶段 SSE 不等于答案 Token 流式输出。Redis Pub/Sub 没有持久事件回放，状态恢复仍需可靠存储。
- [chunkUpload.js](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/client/src/chunkUpload.js) 提供分片并发、重试、续传、取消、速度与 ETA，值得参考交互。
- [ChunkUploadService](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/ChunkUploadService.java) 分片仍经过后端，合并时从 MinIO 读回临时文件再上传，不是浏览器预签名 Multipart 直传。我们若做大文件上传，应按已规划的原生 Multipart 方案选型。
- [CI](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/.github/workflows/ci.yml) 分别执行后端测试、前端测试/构建和扩展测试，并检查 Compose/启动脚本。这是较容易落地的工程改进；工作流存在不代表故障注入或真实中间件端到端验证已完成。

## 8. 浏览器侧边栏扩展：适合作为后期产品入口

[extension README](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/extension/README.md) 明确是骨架版；[sidepanel.js](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/extension/sidepanel.js) 复用后端接口导入 URL、接收阶段事件并展示结果。时间引用通过 chrome.tabs.update 导航当前原视频标签页，有相同视频校验。

这是浏览器扩展权限下的导航，不能直接搬到普通网页。它可以提供“边看原站视频边查笔记”的入口，对不允许嵌入的视频也有产品价值；当前骨架未支持追问。我们的 Web 工作台应先完整，再评估扩展维护成本。

## 应保留的 VedioMind 设计

- RocketMQ 事务消息与 AnalysisJob 持久化。上游 [AnalysisDispatchService](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/AnalysisDispatchService.java) 是 Redis 活跃标记后 convertAndSend，不能当作同等的数据库与消息事务保障来替换。
- MySQL 会话、消息、引用快照。上游追问历史主要存 Redis，设置七天 TTL，不能替代我们的持久会话。
- 模型输出 Segment ID、后端回填原文与时间。结构有效与语义正确分别验证。
- 平台字幕优先与官方嵌入播放器。上游完整视频下载并不能证明解决了我们此前遇到的 412/403。
- 已分离的前端组件。上游 App.vue 为 1785 行，不宜整页照搬。

## 建议优先级（供讨论，未加入实施排期）

1. 产品扩展：学习笔记/自测题 V1，兼顾本地和 URL 两种输入。
2. 差异化能力：本地视频章节关键帧 + OCR 证据。
3. 长视频能力：建立质量评测基线，再选证据搜索/RAG 路径。
4. 工程化：CI 可先作为小任务；数据采集、预算约束和权限隔离随工程化阶段推进，管理员面板仍待定。
5. 后期入口：浏览器侧边栏扩展。

