# VedioMind 分片上传、断点续传与存储去重评测

2026-11-22（Asia/Shanghai）。在本机通过 Spring Boot 真实 HTTP 上传接口、MySQL、Redis 和 MinIO 完成三组测试。测试使用现有前端 `MultipartUploader` 和 Axios，通过 Node.js 24 运行。Spring Boot 仅加载上传所需组件并监听回环地址，鉴权由测试夹具绑定两个临时用户。本次覆盖上传业务链路，浏览器 CORS、生产鉴权和 GB 级文件的弱网成功率不在实测范围内。

## 前端超时与重试

| 文件 | 修改 |
|---|---|
| `client/src/api/media.js` | 预签名分片 PUT 增加 Axios 超时，默认 300,000 ms。可用 `VITE_UPLOAD_PART_TIMEOUT_MS` 覆盖，非法值回退到默认值。超时以 `ETIMEDOUT` 报告，用户取消继续使用 `AbortSignal`。 |
| `client/src/utils/uploadRetry.js` | 将 `ETIMEDOUT`、`ECONNABORTED`、`TimeoutError` 及带超时原因的 `AbortError` 归入可重试错误。普通 `AbortError` 和 `ERR_CANCELED` 直接停止。 |
| `client/src/utils/multipartUpload.js` | 超时继续走既有带抖动的指数退避，每片最多 4 次含首次。用户取消同时中止签名请求、活动 PUT 和退避等待。 |

| 新增前端测试 | 结果 |
|---|---|
| 首次 PUT 无响应 | 超时后退避，第二次 PUT 成功 |
| 每次 PUT 均无响应 | 4 次调用，3 次退避，最后抛出 `ETIMEDOUT` |
| 用户主动取消挂起的 PUT | 1 次 PUT，0 次重试 |

## 三场景实测

确定性样本由 Java 随机数生成器使用固定种子 43 写出，共 **130 MiB（136,314,880 字节）**。真实分片为 **4 × 32 MiB + 1 × 2 MiB**。源文件 SHA-256 为 `856178ce324b3c08138f9f9c7d6a646347f4ceebba7fd4dcb04b3ccdfce5ced4`。场景 A 使用独立用户，读回校验后在 `finally` 中删除该对象。B 和 C 共用另一临时用户。

| 场景 | 分片及 PUT | 故障或续传 | 合并结果 | 客户端墙钟 |
|---|---|---|---|---:|
| A 弱网抖动 | 5 片，7 次 PUT 尝试，其中 2 次到本地故障端点，5 次到 MinIO | 每条 PUT 限速 12 MiB/s。第 2 片首次请求无响应，客户端主动断开并重试 1 次。第 4 片首次请求收到 TCP 重置，Axios 报 `EPIPE`，重试 1 次 | 130 MiB，从 MinIO 回读的 SHA-256 与源文件一致 | 9.221 s |
| B 断点续传 | 5 片，中断前 3 次 PUT，恢复后 2 次 PUT | 在第 3 片后暂停，已传 96 MiB，占 73.85% 字节、60% 分片。恢复后只 PUT 第 4、5 片，已上传分片重复 PUT **0** 次 | 130 MiB，从 MinIO 回读的 SHA-256 与源文件一致。临时 `mediaId=50` | 1.201 s |
| C 合并后去重 | 新会话完整 PUT 5 片，共 5 次 PUT | 合并后服务端以 SHA-256 命中 B 的记录 | 复用 `mediaId=50`，新对象不存在，测试桶内有效对象数 **1 → 1** | 1.027 s |

| 分阶段计时 | A | B | C |
|---|---:|---:|---:|
| 发起上传操作至开始调用合并 | 8.587 s | 0.732 s | 0.570 s |
| 调用合并至返回媒体记录 | 0.634 s | 0.469 s | 0.457 s |
| 另行回读 MinIO 并核验对象及 SQL 哈希 | 0.417 s | 0.425 s | 复用 B 已核验对象 |

A 的故障注入超时设为 5,000 ms。挂起端点从收到请求到连接关闭实测 4.988 s，第 2 片两次 PUT 发起间隔 5.911 s，第 4 片间隔 0.769 s。B 在 0.547 s 时暂停，显式进度查询耗时 0.009 s。恢复客户端按生产逻辑重新查询进度。整轮墙钟 **15.015 s**，计入样本生成、Spring Boot 启停、三组执行、清理及后置核验，从存量数据前置快照完成后开始计时。

### B 的 ListParts 返回明细

`GET /media/uploads/{sessionId}` 返回的三个 ETag 和实际 PUT 响应逐项一致。表中省略 ETag 值外层的 HTTP 引号。

| 分片号 | 大小（字节） | ETag |
|---:|---:|---|
| 1 | 33,554,432 | `bb864a921430d199d6034c60082c14cc` |
| 2 | 33,554,432 | `1a0a68ac86256cfe33881042ddabd8ab` |
| 3 | 33,554,432 | `9b9e5a6df4e11dccb3a86928b323df53` |

## 数据隔离与清理

| 核验对象 | 测试前 → 测试后 | SHA-256 或核验方式 |
|---|---|---|
| MySQL `mediaId=43` | 媒体 1、上传会话 1、分析任务 1、字幕 524、章节 20、视觉证据 1、关键帧 188、知识块 73，各表行数相同 | 排序后的完整行快照前后相同，`9b04ae3a71f453e11aef9dd896767add17484a65521e6d5766f2c62a68ed0c31` |
| Qdrant `mediaId=43` | 73 → 73 点 | 含点 ID、payload 和向量的排序快照前后相同，`e5c82010d14c8c982ed2dc5519761f12546331fa1305d5fb23d62c3c88d2ea98` |
| MinIO `mediaId=43` | 1 → 1 对象，均为 868,502,245 字节 | 对象键、大小、ETag、修改时间和自定义元数据的 HEAD 快照前后相同，`6e038d6e47d836886262fabb12b109aacd91126ae4c2abf53a2429d4b8878a76`。这里核验的是元数据快照，未回读该存量对象的文件内容。 |
| MySQL 临时数据 | 用户 0 → 2 → 0，媒体 0 → 2 → 0，上传会话 0 → 3 → 0 | `finally` 按测试命名空间删除，随后以临时用户 ID 复查媒体及会话数为 0 |
| MinIO 临时桶 | 不存在 → B/C 核验时 1 个有效对象 → 不存在 | 删除桶前列举确认对象和未完成 multipart 会话均为 0，删除后 HEAD 返回 404 |
| Redis 和本地临时文件 | 临时缓存和内容锁残留 0，临时目录已删除 | 校验测试用户的缓存和内容锁，检查样本及客户端日志所在目录已不存在 |

`eval-questions.json` 和已有三份报告的文件 SHA-256 均与测试前一致。

## 回归与复现

- 前端使用 Node.js 24.22.1 执行 `npm test`，27 项通过。
- 后端使用 Java 21。在 `server/` 下运行 `./mvnw -Dtest=UploadWeakNetworkEvalTest -Deval.enabled=true -Deval.mediaId=43 test`，1 项通过，包含上述三个场景。运行需要本机的 MySQL、Redis、MinIO、Qdrant 和已安装的前端依赖。
- 常规 `./mvnw test` 通过，229 项通过、74 项跳过，0 失败。新增评测带有 `@Tag("eval")`，未显式传入 `-Deval.enabled=true` 时已确认跳过。实测原始数据保存在 `server/target/eval/upload-result.json`。
