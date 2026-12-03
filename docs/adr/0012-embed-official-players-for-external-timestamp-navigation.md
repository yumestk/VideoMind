# ADR-0012：URL 时间导航使用平台官方嵌入播放器

- 状态：Accepted
- 日期：2026-10-11
- 相关提交：`c89febd`

## 背景

ADR-0011 选择在新标签页打开平台时间深链，但 YouTube 的跨源窗口隔离会让同名窗口和 `WindowProxy` 复用失效。真实 Chrome DevTools 验证中，连续跳转后同时存在多个 YouTube 顶层页面。

## 决策

- 本地上传继续使用原生播放器及 `seekTo`。
- URL 来源在工作台内加载 Bilibili/YouTube 官方 iframe 播放器；章节、字幕和问答引用通过更新 iframe 时间参数跳转。
- YouTube 使用隐私增强域名和 `start` 秒数；Bilibili 使用官方外链播放器的 `bvid` 与 `t` 秒数。
- `playbackAvailable` 更名为 `localPlaybackAvailable`，只表达 MinIO 本地播放能力。
- 删除外部窗口复用代码，不接入平台 JavaScript SDK，也不尝试同步 iframe 播放进度。

## 后果

- 时间跳转不再创建顶层页面，工作台和问答上下文保持不变。
- 每次跳转会重新加载 iframe；自动播放仍受浏览器策略约束。
- 禁止嵌入、年龄、登录或地区受限的视频仍需使用“打开原视频”入口。
- 真实 Bilibili/YouTube 体验验收通过，ADR-0011 已标记为 `Superseded`。
