# Xiaoc7r/DOVideo-AI 上传后交互与 OCR 展示专项调研

- 调研日期：2026-10-12
- 上游仓库：<https://github.com/Xiaoc7r/DOVideo-AI>
- 上游版本：`df4fa83a78a51dfa1718606bf47cf49942e1112e`
- 目标：确认该项目如何处理上传后的交互，以及它是否解决或直接展示 Tesseract 乱码。

## 结论

DOVideo-AI **没有解决 Tesseract 乱码，也没有把逐帧 OCR 原文做成用户浏览的卡片墙**。它把 OCR 与关键帧作为后台 `VideoContext` 证据，主要供检索、Agent 生成和时间戳核验使用；用户前台看到的是播放器、分析目标、任务阶段、结构化结果、证据检索命中和时间戳跳转。

因此，对当前项目最值得借鉴的不是继续展示原始 OCR，而是改变它的产品角色：

1. 用户界面保留关键帧图片与时间戳，但不直接展示原始 OCR 文本。
2. 每个章节只展示少量代表帧，作为视觉导航，而不是把所有抽帧结果横向铺开。
3. OCR 暂时作为内部检索辅助信号；只有经过字幕、相邻帧或后续视觉模型验证后，才可以作为面向用户的文本证据。
4. 分析结果展示结构化结论和可点击时间戳，用户需要核验时回到原视频画面。

## 上游上传后的真实交互

1. 首页支持本地文件和 URL 两种导入，上传时显示进度、文件名、统计信息，并允许取消；存在可续传文件时显示“继续上传 / 重新开始”。
2. 上传完成后进入视频资料库，用户从视频卡片打开 Video Agent。
3. Agent 面板顶部是原视频播放器；用户先选择分析模式并填写目标，然后提交后台任务。
4. 运行中只展示任务计划与已完成阶段，不展示每帧 OCR。
5. 完成后展示 Markdown 结构化产物、时间戳证据、执行轨迹和质量信息，并提供“定位证据”搜索。搜索结果只显示时间、来源与摘要，点击后跳转播放器。
6. OCR 可能参与证据搜索排序，但没有独立的“视觉证据卡片 + OCR 原文”浏览区。

## OCR 与多模态处理方式

- `OcrUtils` 直接执行 `tesseract image stdout -l chi_sim+eng`，没有 TSV 置信度、图像预处理、语言路由或语义校验。
- `VideoContextService` 用场景变化加 30 秒保底抽帧，以 dHash 去重；ASR 和 OCR 分支并行。
- OCR 文本、关键帧引用和 ASR 按一分钟窗口合并进 `VideoSegment`。
- `VideoEvidenceRetrievalService` 将 OCR 当作视觉关键词信号，与字幕和向量结果混合排序；搜索命中才生成简短 snippet。
- 上游 README 也明确把能力限定为“画面文字”，并没有实现图表、动作或完整视觉语义理解。

## 本项目本轮截图的诊断

当前运行中的后端进程启动于 2026-10-12 16:44，而 TSV 置信度版本提交于 17:36。数据库中媒体 30、31 共 253 条关键帧仍全部满足：

- `ocr_status` 为旧版 `SUCCEEDED` / `EMPTY`；
- `ocr_confidence` 全部为 `NULL`；
- `media_visual_evidence` 在 22:24～22:25 被旧进程标记为 `READY`。

所以截图不是新版 TSV 门控后的结果。重启后重新分析才是新版验收，但即使新版能过滤一部分明显噪声，也不能保证剩余文本语义正确：Tesseract 对错误字形同样可能给出高置信度，尤其是远距离 PPT、小字号、混合中英文和复杂版式。

## 对当前产品的建议

推荐砍掉的是“原始 OCR 文本直接展示”，不是整套视觉证据能力。

最小且稳妥的下一版：

- 时间轴每章最多展示 1～3 张代表帧，只显示图片和时间戳；
- 点击代表帧跳转播放器；
- 原始 OCR 不下发或不渲染给普通用户；
- OCR 保留在后端作为实验性检索信号，并明确低于 ASR/字幕证据；
- 等视觉检索实际进入问答/RAG 后，再用评测决定是否增加画面裁剪、语言路由或视觉模型。

如果关键帧导航经过验收也没有明显用户价值，再整体隐藏视觉区；现在没有必要为了救一段用户看不懂的 OCR 文本继续堆阈值规则。

## 参考代码

- [上传入口与续传交互](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/client/src/App.vue#L42-L131)
- [上传后的 Agent 播放器和目标输入](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/client/src/App.vue#L270-L324)
- [结果页的证据搜索与时间戳跳转](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/client/src/App.vue#L346-L382)
- [Tesseract 仅使用 `chi_sim+eng`](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/utils/OcrUtils.java#L25-L43)
- [抽帧、OCR 与一分钟窗口融合](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/VideoContextService.java#L205-L285)
- [OCR 作为检索排序信号](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/server/src/main/java/com/example/server/service/VideoEvidenceRetrievalService.java#L92-L148)
- [上游对上传、VideoContext 和 Agent 结果交互的说明](https://github.com/Xiaoc7r/DOVideo-AI/blob/df4fa83a78a51dfa1718606bf47cf49942e1112e/README.md#L54-L100)
