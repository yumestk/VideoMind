# ADR-0015：为 Study 视频持久化多模态证据

- 状态：Accepted
- 日期：2026-10-12
- 相关提交：`3e2d876`

## 背景

句级字幕只能表达视频中的语音信息，无法覆盖 PPT、代码、图表和无旁白画面。URL 视频没有原始视频文件，本地 Study 视频则已经通过 MinIO 保存完整媒体，适合先建立可追溯的视觉证据层。

## 决策

- 仅为 `LOCAL_UPLOAD + STUDY` 视频生成视觉证据；URL 视频继续使用平台字幕。
- FFmpeg 使用场景阈值 `0.35` 提取候选帧，并至少每 30 秒补一帧。
- 使用 64 位 dHash 对相邻画面去重；Tesseract `chi_sim+eng` 提取屏幕文字。
- 关键帧图片保存到私有 MinIO，MySQL 保存时间戳、对象 Key、OCR 状态与文本。
- `media_visual_evidence` 记录整套产物的 `PROCESSING / READY / FAILED` 状态，避免把部分关键帧误认为完整结果。
- 视觉处理与 ASR 并行执行，外层继续复用 `AnalysisJob`、RocketMQ 重试和 Redisson Job 锁。
- 关键帧使用确定性对象 Key 和 `(media_id, timestamp_ms)` 唯一键，任务重试时复用或覆盖已有产物。
- 内容时间轴按时间将视觉证据归入章节；句级 Transcript 继续作为语音事实源。

```mermaid
flowchart LR
    A[本地 Study 视频] --> B[FFmpeg 候选帧]
    B --> C[dHash 相邻去重]
    C --> D[Tesseract OCR]
    D --> E[MinIO 关键帧]
    D --> F[MySQL 时间戳与 OCR]
    E --> G[章节内容时间轴]
    F --> G
    H[句级 Transcript] --> G
```

## 后果

- Study Mode 获得可定位、可重试和可删除的图片/OCR 证据，单帧 OCR 失败不会丢失图片。
- 新增 Tesseract 与语言包运行依赖；整体工具不可用时任务进入现有 RocketMQ 重试链路。
- 当前问答、总结和章节仍只消费 Transcript，不会把全部 OCR 和图片直接塞入提示词。
- 后续 VideoContext、RAG 或 Agent 应按时间窗口动态组合 Transcript、关键帧和 OCR，而不是新增一份不可追溯的大 JSON。
