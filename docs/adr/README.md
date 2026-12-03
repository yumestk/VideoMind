# Architecture Decision Records

本目录记录 VedioMind 已经作出的重要架构决策，解释当时的背景、选择及其后果。

## 状态说明

- `Proposed`：正在讨论，尚未执行。
- `Accepted`：已经采用并作为当前实现依据。
- `Superseded`：已被新的 ADR 替代，保留原文用于追溯。

## 决策索引

| 编号 | 决策 | 状态 | 日期 | 相关提交 |
| --- | --- | --- | --- | --- |
| [0001](0001-use-rocketmq-transactional-messages.md) | 使用 RocketMQ 事务消息协调任务创建 | Accepted | 2026-09-28 | `70e3e56` |
| [0002](0002-persist-analysis-job-state-machine.md) | 持久化异步分析任务状态机 | Accepted | 2026-09-28 | `70e3e56` |
| [0003](0003-store-private-media-with-presigned-access.md) | 私有保存媒体并使用预签名地址访问 | Accepted | 2026-09-28 | `2caef04` |
| [0004](0004-model-transcript-as-timestamped-segments.md) | 将字幕建模为时间戳 Segment | Accepted | 2026-10-03 | `376b3f8` |
| [0005](0005-use-aliyun-paraformer-for-asr.md) | 使用阿里云 Paraformer 生成时间戳字幕 | Accepted | 2026-10-03 | `376b3f8` |
| [0006](0006-start-video-qa-with-full-transcript-context.md) | 视频问答 V1 使用完整字幕上下文 | Superseded | 2026-10-08 | `12d4a9f` |
| [0007](0007-use-flyway-for-schema-management.md) | 使用 Flyway 管理数据库结构 | Accepted | 2026-09-28 | `70e3e56` |
| [0008](0008-generate-semantic-chapters-from-transcript-segments.md) | 从 Transcript Segment 生成可校验语义章节 | Accepted | 2026-10-09 | `49d7c62` |
| [0009](0009-persist-video-conversations-and-separate-history-from-evidence.md) | 持久化视频会话并区分对话历史与事实证据 | Accepted | 2026-10-10 | `cf22504` |
| [0010](0010-analyze-external-videos-from-platform-subtitles.md) | URL 分析使用平台字幕并解耦内容与播放 | Accepted | 2026-10-10 | `c1d07c5` |
| [0011](0011-open-external-time-references-with-platform-deep-links.md) | 外部视频时间引用使用平台深链 | Superseded | 2026-10-10 | `c031625`、`83b03f3`、`444212f` |
| [0012](0012-embed-official-players-for-external-timestamp-navigation.md) | URL 时间导航使用平台官方嵌入播放器 | Accepted | 2026-10-11 | `c89febd` |
| [0013](0013-use-direct-s3-multipart-upload-for-study-videos.md) | Study Mode 使用 S3 Multipart 直传大文件 | Accepted | 2026-10-11 | `2a36549` |
| [0014](0014-present-sentence-evidence-as-a-chapter-timeline.md) | 保留句级字幕证据并以章节时间轴呈现 | Accepted | 2026-10-12 | `fbd674d` |
| [0015](0015-persist-multimodal-evidence-for-study-videos.md) | 为 Study 视频持久化多模态证据 | Accepted | 2026-10-12 | `3e2d876` |
| [0016](0016-gate-ocr-evidence-by-confidence.md) | 使用置信度门控 OCR 并限制场景提帧频率 | Accepted | 2026-10-12 | `f36f36e` |
| [0017](0017-build-an-internal-versioned-video-context.md) | 建立内部版本化 VideoContext | Accepted | 2026-10-13 | `8bbb13d` |
| [0018](0018-build-a-versioned-long-video-knowledge-index.md) | 建立版本化长视频知识索引 | Accepted | 2026-10-13 | `0bf86db` |
| [0019](0019-use-hybrid-retrieval-for-study-video-conversations.md) | Study 视频多轮问答使用混合检索 | Accepted | 2026-10-13 | `fa562f8` |
| [0020](0020-use-a-checkpointed-planner-executor-critic-workflow.md) | 学习助手使用带检查点的 Planner–Executor–Critic 工作流 | Accepted | 2026-10-13 | `304f30a` |
| [0021](0021-deduplicate-local-media-with-server-side-sha256.md) | 使用服务端 SHA-256 对本地媒体去重 | Accepted | 2026-10-13 | `211fa4f` |
| [0022](0022-use-qdrant-as-a-rebuildable-chunk-index.md) | 使用 Qdrant 作为可重建的知识块检索索引 | Accepted | 2026-10-13 | `920c956` |
| [0023](0023-rate-limit-and-retry-ai-provider-calls.md) | 使用 Redisson 限流并统一 AI 调用重试 | Accepted | 2026-10-13 | `965e8a0` |
| [0024](0024-unify-ai-assistant-entry-and-keep-execution-paths-separate.md) | 统一 AI 助手入口并保留独立执行链路 | Superseded | 2026-10-16 | `86f4dd5` |
| [0025](0025-link-agent-results-to-persistent-rag-conversations.md) | 将 Agent 结果关联到持久化 RAG 会话 | Accepted | 2026-10-16 | `ecf87b2` |
| [0026](0026-route-one-assistant-composer-to-quick-or-deep-execution.md) | 将统一助手输入路由到快速或深度执行 | Accepted | 2026-10-16 | `dd53a85` |
| [0028](0028-defer-background-tasks-when-provider-quota-is-exhausted.md) | 后台额度等待与执行失败重试分离 | Accepted | 2026-10-26 | — |
| [0029](0029-use-host-led-bounded-evidence-supplement.md) | 由宿主执行有界原文补读 | Accepted | 2026-11-26 | — |

ADR 只记录影响较大、难以随意撤销的决策。实现进度和待办仍记录在项目 Review 与改动简报中；决策发生变化时新增 ADR，并将旧 ADR 标记为 `Superseded`。
