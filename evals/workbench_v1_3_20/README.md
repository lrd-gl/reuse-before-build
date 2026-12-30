# v1.3.20 证据台实测

**CSV 导入 SQLite 的需求里加上文件大小，结果就偏向了“50MB CSV”。** 原题的 5 个候选都只匹配到 `50mb` 和 `csv`。删去“约 50MB 的”后，6 个候选的评分证据里都出现了 `sqlite`。这组对照反映了检索词的变化，能否完成导入还需要实际试用。

## CSV 同题对照

| 观察项 | [原题](csv-into-sqlite/verdict.md) | [去掉容量描述](csv-without-size/verdict.md) |
|---|---|---|
| 首次检索的核心词 | `50mb csv sqlite` | `csv sqlite sql` |
| 缩短查询后的核心词 | `50mb csv` | `csv sqlite` |
| 评分证据含 `sqlite` | 0/5 | 6/6 |
| 裁决理由引用的仓库 | [Goodzlife/BlackboxDiag](https://github.com/Goodzlife/BlackboxDiag) | [simonw/datasette](https://github.com/simonw/datasette) |

原题第一次检索没有返回仓库。[缩短查询](../../server/research.py#L297-L324)时去掉了目标格式 SQLite，留下了容量和源格式。此时找到 5 个仓库，其中 BlackboxDiag 的 50MB 指硬件诊断日志容量。建议将文件大小作为约束单独保存，缩短查询时优先保留输入和输出格式。

## 全部结果

8 组均完成了三轮检索，共有 41 条候选评分，涉及 41 个不同仓库。**8 份裁决均为 `Unverified`**。7 组有候选，但没有审计候选源码，余下的传感器解析题没有 GitHub 候选。表中最后一列记录裁决理由里提到的仓库，不代表推荐采用。

| 输入与原始报告 | 检索仓库 | 参与评分 | 软件包 | GitHub 议题 | HN 讨论 | 裁决理由引用的仓库 |
|---|---:|---:|---:|---:|---:|---|
| [CSV 导入 SQLite（原题）](csv-into-sqlite/verdict.md) | 5 | 5 | 8 | 5 | 1 | `Goodzlife/BlackboxDiag` |
| [CSV 导入 SQLite（去掉容量）](csv-without-size/verdict.md) | 8 | 6 | 8 | 5 | 5 | `simonw/datasette` |
| [CSV 导入 SQLite 并汇总（README）](readme-csv/verdict.md) | 14 | 6 | 8 | 5 | 0 | `simonro/Trading-Journal-AI` |
| [AVIF 批量转 WebP](avif-to-webp-batch/verdict.md) | 14 | 6 | 8 | 5 | 5 | `tinify/tinify-python` |
| [Markdown 文档生成目录](markdown-toc-gen/verdict.md) | 13 | 6 | 8 | 5 | 5 | `microsoft/markitdown` |
| [JSON Lines 按级别计数](jsonl-level-summary/verdict.md) | 11 | 6 | 9 | 5 | 5 | `rramatchandran/big-o-performance-java` |
| [自定义商品编码校验](internal-sku-code/verdict.md) | 11 | 6 | 8 | 5 | 5 | `morluto/rea` |
| [自定义传感器格式解析](lab-b74c-sensor/verdict.md) | 0 | 0 | 4 | 5 | 0 | 无 |

仓库数在每道题内去重，评分上限为 6。其他各列为接口实际返回的条目数，不表示相关结果总量。每份报告保留了工具导出的完整 JSON，可用证据台复核。[summary.json](summary.json) 含实际查询、各轮计数、报告校验值和 UTC 时间。

## 运行与复核

- 基于 [v1.3.20](https://github.com/1-dcjiang/reuse-before-build/releases/tag/v1.3.20) 的 `5299a62`，运行于 Windows、Python 3.12.10，采集日期为 2026-12-30 UTC。
- 输入取自 [6 道公开样题](../quick_holdout_cases.json) 和 [README](../../README.md) 的 CSV 示例。另加一组对照，只从 `csv-into-sqlite` 原文中删除“约 50MB 的”。这三条 CSV 输入彼此相关，不宜用总数估算检索准确率。
- 调用本机 [EvidenceService](../../server/app.py) 的 `discover` 和 `verdict`，按[工作台参数](../../web/assets/evidence-ui.js#L528-L557)传入 `limit=6`，不限制编程语言。GitHub 查询加 `is:public`，网络出错时重试，复用本次采集缓存。未调用模型或运行候选项目。
- 工具导出的 `queries` 列出全部扩展词。遇到 4 条时，[检索逻辑](../../server/research.py#L422-L431)实际使用第 1、2、4 条。汇总按实际使用的查询记录，每条的返回数包含未去重的结果。
- 使用缓存重放三轮结果，按原始时间重建裁决，8 份报告均与导出文本逐字一致。检索结果会随上游数据变化。Codex 辅助执行与整理。
