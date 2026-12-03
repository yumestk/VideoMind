# C01.3 语义等价复核

2026-11-26 · `notes-within-course-v12-001` · `notes-quality-0.1`。

复核对象为正式笔记 K4 的标题和正文。笔记明确将 O(1) 限在「底层仍是定长数组，容量必须预先足够」的情形，并用固定 100 个槽无法直接容纳 200 项说明边界。对这里讨论的常规操作，定长且现有容量足以完成操作，已经排除了单次扩容的工作。冻结 Rubric 接受意思等价的表达，参考事实也没有要求复述投影片、使用特定术语或给出扩容操作自身的复杂度。原审核把「未明确写出排除扩容」当作覆盖缺失，标准过严。 [交付原文](../../tmp/evals/notes-within-course-v12-001/FINAL_NOTES.md#c01) · [冻结 Rubric](../../tmp/evals/notes-within-course-v12-001/RUBRIC.md) · [参考事实](../../tmp/evals/notes-within-course-v12-001/reference-facts.json)

| 项目 | 原评分 | 本次复核 |
| --- | --- | --- |
| C01.3 必要目标覆盖 | `PARTIAL` | `FULL`。已实际表达无扩容时的 O(1) 前提。 |
| K4 事实正确性 | `CORRECT` | `CORRECT`。限于已有容量足够的固定环形数组。 |
| K4 实际附引支持 | `PARTIAL` | `PARTIAL`。本段绑定的 T10207 支持固定容量边界，OCR941 支持 pop 的固定步骤；K4 同时涵盖 push 与 pop，其附引对 push 步骤的支持仍不全。未引用 OCR937 或缺少「扩容」字样不再作为此判断的理由。 |

C01 的覆盖复核为 **2 FULL、1 PARTIAL、0 MISSING**。C01.1 仍缺 front/rear 对调时两种布局的对照；题外链表 gap 仍使不确定性与范围判 `INCOMPLETE`。事实和引用计数、宿主结果、两例完整内容合格 0/2 均维持。C03 未重审。C01 仍无 OCR937 进入检索返回的工程观察有效，不能据此断言模型没表达扩容前提。

本文件为追加复核记录。原评分、冻结文件与运行日志保留。后续对照两臂均依冻结 Rubric 接受等价条件，同样记录实际引用对整条主张的支持。复核由本次 Codex 完成，无新增人工标注。 [原始语义评分](../../tmp/evals/notes-within-course-v12-001/SEMANTIC_REVIEW.md) · [当时的报告](eval-report-notes-within-course-v12-001.md)
