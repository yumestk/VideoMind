# free-video-downloader 调查与 VedioMind 参考建议

- 调查日期：2026-10-10
- 上游仓库：[liyupi/free-video-downloader](https://github.com/liyupi/free-video-downloader)
- 检查提交：`6783636e03e91b0beb82683d955beb475d7e66cc`

## 核心结论

它的“粘贴链接直接 AI 分析”与“下载视频”是两条独立链路。AI 分析优先获取平台已有字幕，并不先下载视频、提取音频和执行 ASR。因此，它可以绕开一部分发生在视频格式查询或媒体字节下载阶段的 412/403，但只能分析存在人工字幕或自动字幕的视频；没有字幕时直接失败。

但它的前端仍要求先通过 `/api/parse`，而 Bilibili 的元数据解析仍走通用 yt-dlp。也就是说，专用 Bilibili 字幕接口本身能绕过 412，完整页面流程却仍可能先被 yt-dlp 的 412 卡住。这是我们参考其思路时必须补上的缺口。

## 实际链路

1. 前端调用 `/api/parse`，获取标题、封面、时长、作者、平台、格式和字幕语言。
2. 抖音由专用解析器处理，其他平台使用 `yt_dlp.extract_info(download=False)`；这里只解析元数据，不下载视频。
3. 解析成功后前端自动调用 `/api/summarize`。
4. Bilibili 先提取 BV 号，调用 `x/web-interface/view` 获取 `aid/cid`，再调用 `x/v2/dm/view` 获取 CC/AI 字幕列表和字幕 JSON。
5. 其他平台通过 yt-dlp 查找字幕，优先级为人工字幕 > 自动字幕，语言优先级为中文 > 英文 > 日文 > 韩文，再只下载 VTT 字幕。
6. 字幕被解析成带起止时间的 Segment，完整文本交给 DeepSeek；总结 token 通过 SSE 流式返回，随后单独生成思维导图。
7. 视频问答同样只使用字幕，但每次只发送当前问题；前端虽然显示历史消息，后端没有收到历史，因此不是真正的多轮问答。

关键代码：

- [字幕提取与 DeepSeek](https://github.com/liyupi/free-video-downloader/blob/master/backend/summarizer.py)
- [SSE 总结和问答接口](https://github.com/liyupi/free-video-downloader/blob/master/backend/api_summarize.py)
- [yt-dlp 元数据与下载封装](https://github.com/liyupi/free-video-downloader/blob/master/backend/downloader.py)
- [抖音专用平台适配示例](https://github.com/liyupi/free-video-downloader/blob/master/backend/douyin.py)
- [总结、字幕、思维导图和问答 UI](https://github.com/liyupi/free-video-downloader/blob/master/frontend/src/components/VideoSummary.vue)

## 对之前失败链接的解释

### Bilibili 412

VedioMind 当前必须先用 yt-dlp 下载视频，失败发生在查询视频格式阶段。参考项目的 Bilibili 总结路径不查询播放格式，而是直接调用字幕 API。

实测之前的 `BV1jKat6REbW`：视频格式查询仍返回 412，但 Bilibili 字幕 API 成功返回一条 AI 中文字幕轨，字幕 JSON 含 1680 个时间片段。因此只要元数据解析也改走 Bilibili Provider，该视频就可以先完成内容分析，即使视频文件下载失败；参考项目当前完整前端流程并没有彻底做到这一点。

### YouTube 403

之前的失败发生在媒体文件下载阶段。实测 `kNareBFFWtQ` 不仅能列出原始英文自动字幕及多语言自动翻译字幕，还成功单独下载了约 159KB 的英文 VTT。因此只下载字幕可以避开此次视频数据 403；但平台风控变化、登录限制或无字幕视频仍可能失败。

## 值得 VedioMind 参考

### P0：平台字幕优先、ASR 兜底

建立统一字幕来源链：

```text
人工字幕
  → 平台自动字幕
  → 只下载音频并调用阿里云 ASR
  → 下载完整视频并 ASR（确有播放需求时）
  → 结构化失败
```

这样可以显著降低耗时、带宽和阿里云费用，也能绕过一部分只发生在视频下载阶段的风控。Transcript 应增加 `source` 和 `language`，例如 `BILIBILI_AI_SUBTITLE`、`YOUTUBE_AUTO_CAPTION`、`ALIYUN_ASR`。

第一版只支持已经验证的 Bilibili 和 YouTube，不宣传“1800+ 平台都能分析”。

### P0：把 URL 解析和视频下载解耦

新增 URL 导入任务，在下载前先返回标题、封面、作者、时长、平台和字幕可用性。字幕成功时即可创建分析内容；视频下载失败不应抹掉已经获得的字幕和 AI 结果。

媒体状态需要区分：

- `CONTENT_READY`：字幕、总结、章节和问答可用。
- `PLAYBACK_READY`：视频已进入 MinIO，可在站内播放和按引用跳转。
- `PLAYBACK_UNAVAILABLE`：只能分析并跳转外部来源，不能站内播放。

### P0：按平台适配，再保留通用回退

定义小型 Provider 接口，先实现：

- `BilibiliProvider`：BV 号/短链解析、元数据 API、字幕 API、字幕 JSON，不能只替换字幕步骤。
- `YtDlpSubtitleProvider`：YouTube 和其他站点的人工/自动字幕回退。

不要继续在一条 yt-dlp 命令里叠加对所有站点都相同的 Referer、Cookie 和参数；站点风控策略不同。

### P1：增强作品集演示效果

- URL 导入预览卡：封面、平台、作者、时长、字幕来源和预计分析方式。
- 字幕导出增加 SRT/VTT；现有 Segment 已足够，无需增加后端依赖。
- 增加思维导图页签和 PNG/SVG 导出；可从总结或章节生成树形 Markdown，再由前端 markmap 渲染。
- 总结或问答使用 SSE 流式显示可增强观感，但持久化消息需要 `GENERATING/COMPLETED/FAILED` 状态，复杂度高于前述三项。

### P2：指标证明后再做

- 字幕翻译。
- 播放列表/批量导入。
- 长视频全文检索或向量 RAG。
- 用量配额和商业支付。

## 不建议照搬

- 它没有无字幕 ASR 兜底，抖音解析器返回的字幕列表也是空的，因此“支持 1800+ 平台下载”不等于“支持 1800+ 平台分析”。
- 总结只取前 15000 字符、问答只取前 12000 字符，长视频后半段会永久不可见。
- 问答历史只存在浏览器数组，接口未发送历史，也没有消息持久化；VedioMind 当前实现更完整。
- 每次总结都会重新提取字幕，结果没有持久化，失败恢复和成本控制弱于 VedioMind 的 Job 状态机。
- `/api/parse` 和缩略图代理接受任意 URL，存在 SSRF 面；VedioMind 在扩展 URL 导入前必须先做站点白名单、DNS/IP 校验、重定向复检和资源上限。
- 前端直接将 marked 结果写入 `v-html`，未见 DOMPurify；VedioMind 现有清理链路应保留。
- 仓库未见自动化测试，也未见 LICENSE 文件。可以参考设计思路，但不应直接复制代码。

## 推荐落地顺序

1. URL 规范化、平台白名单、结构化解析错误。
2. Bilibili 字幕 Provider，并用之前返回 412 的链接验收。
3. yt-dlp 字幕 Provider，并用之前媒体下载 403、字幕可读取的 YouTube 链接验收。
4. URL 导入任务和“内容就绪/播放就绪”双状态，接入现有 Transcript、Summary、Chapter 和问答链路。
5. 音频下载 + 阿里云 ASR 兜底。
6. URL 预览卡、字幕来源标签、SRT/VTT 导出。
7. 思维导图；SSE 流式输出排在其后。

## 许可提醒

该仓库当前未发现 LICENSE。公开可见不等于允许复制、修改或再分发；实现时应根据公开接口和独立设计重写，不复制其源码。
