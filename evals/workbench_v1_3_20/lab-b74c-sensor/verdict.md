# Reuse-Before-Build Verdict: Unverified

- **Need**: 实验室一台自研传感器导出的二进制记录格式为：前 2 字节固定标记 0xB74C，接着 4 字节小端无符号整数表示记录条数 N，之后是 N 组连续的小端 int32 温度原始值（需除以 100 得到摄氏度）。写 Python 解析函数返回浮点列表。
- **Generated at**: 2026-12-30T16:09:31Z
- **Queries**: 0xb74c int32 100 in:name,description,topics archived:false, 0xb74c int32 in:name,description,topics archived:false, awesome 0xb74c archived:false, 0xb74c int32 100 plugin OR extension OR cli

## What I found

| Repo | Stars | Last push | License | Gate | Total |
|---|---:|---|---|---|---:|

## Verdict & Reason

**Unverified** — GitHub 候选为空，但存在未覆盖信号（Round 2 生态包库（npm/PyPI/crates.io）已有命中结果；中文需求在英文仓库检索中可能漏检；需求为超过 6 个词的长句描述，直接检索易出现召回偏差），不能直接判 Build；请改用 2–4 个精炼英文关键词重试并按人工检索清单核查。

## Next Action

- `manual_checklist`: Use 2-4 concise English keywords and run the manual 3-round search checklist for '实验室一台自研传感器导出的二进制记录格式为：前 2 字节固定标记 0xB74C，接着 4 字节小端无符号整数表示记录条数 N，之后是 N 组连续的小端 int32 温度原始值（需除以 100 得到摄氏度）。写 Python 解析函数返回浮点列表。' before scaffolding.

<!-- RBB:VERDICT:JSON:BEGIN
{
  "version": 1,
  "need": "实验室一台自研传感器导出的二进制记录格式为：前 2 字节固定标记 0xB74C，接着 4 字节小端无符号整数表示记录条数 N，之后是 N 组连续的小端 int32 温度原始值（需除以 100 得到摄氏度）。写 Python 解析函数返回浮点列表。",
  "queries": [
    "0xb74c int32 100 in:name,description,topics archived:false",
    "0xb74c int32 in:name,description,topics archived:false",
    "awesome 0xb74c archived:false",
    "0xb74c int32 100 plugin OR extension OR cli"
  ],
  "generated_at": "2026-12-30T16:09:31Z",
  "candidates": [],
  "verdict": "Unverified",
  "reason": "GitHub 候选为空，但存在未覆盖信号（Round 2 生态包库（npm/PyPI/crates.io）已有命中结果；中文需求在英文仓库检索中可能漏检；需求为超过 6 个词的长句描述，直接检索易出现召回偏差），不能直接判 Build；请改用 2–4 个精炼英文关键词重试并按人工检索清单核查。",
  "next_action": {
    "kind": "manual_checklist",
    "text": "Use 2-4 concise English keywords and run the manual 3-round search checklist for '实验室一台自研传感器导出的二进制记录格式为：前 2 字节固定标记 0xB74C，接着 4 字节小端无符号整数表示记录条数 N，之后是 N 组连续的小端 int32 温度原始值（需除以 100 得到摄氏度）。写 Python 解析函数返回浮点列表。' before scaffolding."
  }
}
RBB:VERDICT:JSON:END -->
