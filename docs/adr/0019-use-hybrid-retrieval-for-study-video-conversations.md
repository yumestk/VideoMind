# ADR-0019：Study 视频多轮问答使用混合检索

- 状态：Accepted
- 日期：2026-10-13
- 相关提交：`fa562f8`

## 背景

持久化多轮问答原本每轮发送完整 Transcript。该方式适合 Quick Insight，但一到两小时 Study 视频会带来更高的上下文成本和无关信息干扰。版本化知识索引已经具备五分钟 Chunk 摘要、关键词、Embedding 和回源句级字幕的能力。

## 决策

- Study Mode 使用当前问题与上一轮问答构造检索文本，通过 `text-embedding-v4`、Chunk 向量和关键词召回 Top 4 Chunk；Quick Insight 继续使用完整平台字幕。
- 上一轮助手回答只能帮助消解“第二个”“这个”等指代，不能作为事实证据。
- 检索命中后回到原始 Transcript Segment；DeepSeek 只接收这些句级证据，模型返回的 Segment ID 必须属于本轮证据集。
- Chunk 摘要和 OCR 可以影响召回，但 V1 不允许只含 OCR 的 Chunk 直接作为回答证据，因为当前引用模型只能校验 Transcript Segment。
- 当前索引未就绪时明确拒绝问答并要求重新分析，不回退到完整字幕。
- 每个问题只增加一次 Query Embedding，不引入向量数据库、Reranker 或额外的 LLM Query Rewrite。

## 后果

- Study 视频单轮最多使用四个五分钟窗口的字幕证据，不再把一到两小时完整字幕发送给回答模型。
- 现有会话持久化、Redisson 串行锁、引用快照、播放器跳转和失败不落半轮消息的行为保持不变。
- 应用内精确向量扫描仍适合单视频十几个到几十个 Chunk；跨视频知识库出现后再评估向量数据库。
- 真实召回质量需要通过中英文问题集评测；视觉事实问答需要先设计可校验的视觉引用模型。
