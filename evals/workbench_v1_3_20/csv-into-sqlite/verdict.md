# Reuse-Before-Build Verdict: Unverified

- **Need**: 本地有一个约 50MB 的 CSV 明细表，想装进本机 SQLite 数据库方便后续用 SQL 查询，给我一个本机命令行或 Python 做法。
- **Generated at**: 2026-12-30T16:08:23Z
- **Queries**: 50mb csv sqlite in:name,description,topics archived:false, 50mb csv in:name,description,topics archived:false, awesome 50mb archived:false, 50mb csv sqlite plugin OR extension OR cli

## What I found

| Repo | Stars | Last push | License | Gate | Total |
|---|---:|---|---|---|---:|
| [Brah-Timo/csv-super](https://github.com/Brah-Timo/csv-super) | 0 | 2026-06-15T07:17:23Z | NOASSERTION | unavailable | 3/12 |
| [ruifernandes0013/NodeJS-Service-BFF-File-Handler](https://github.com/ruifernandes0013/NodeJS-Service-BFF-File-Handler) | 0 | 2024-01-17T14:07:36Z | NOASSERTION | unavailable | 2/12 |
| [ytasocak/sentinel-data-anonymizer](https://github.com/ytasocak/sentinel-data-anonymizer) | 0 | 2026-09-26T20:15:00Z | MIT | unavailable | 6/12 |
| [Goodzlife/BlackboxDiag](https://github.com/Goodzlife/BlackboxDiag) | 0 | 2026-11-29T02:30:12Z | MIT | unavailable | 7/12 |
| [AppleMartini5103/log-transfer-analyzer](https://github.com/AppleMartini5103/log-transfer-analyzer) | 0 | 2026-09-05T16:39:36Z | NOASSERTION | unavailable | 4/12 |

## Verdict & Reason

**Unverified** — Goodzlife/BlackboxDiag scores 7/12 with license=MIT, but modifiability gate is unavailable (code not inspected yet); run rbb_audit or inspect locally before deciding Join/Extend/Fork.

## Next Action

- `run_audit`: Run rbb_audit (or inspect Goodzlife/BlackboxDiag locally) to verify code modifiability before Join/Extend/Fork.

<!-- RBB:VERDICT:JSON:BEGIN
{
  "version": 1,
  "need": "本地有一个约 50MB 的 CSV 明细表，想装进本机 SQLite 数据库方便后续用 SQL 查询，给我一个本机命令行或 Python 做法。",
  "queries": [
    "50mb csv sqlite in:name,description,topics archived:false",
    "50mb csv in:name,description,topics archived:false",
    "awesome 50mb archived:false",
    "50mb csv sqlite plugin OR extension OR cli"
  ],
  "generated_at": "2026-12-30T16:08:23Z",
  "candidates": [
    {
      "repo": "Brah-Timo/csv-super",
      "url": "https://github.com/Brah-Timo/csv-super",
      "stars": 0,
      "pushed_at": "2026-06-15T07:17:23Z",
      "license": "NOASSERTION",
      "open_issues": 0,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 1,
        "responsiveness": 0,
        "license": 0,
        "contribution": "unavailable",
        "fit": 1,
        "quality": 1
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-06-15T07:17:23Z (198d ago)",
        "responsiveness": "open_issues=0, pushed=198d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/5 ASCII terms (50mb, csv)",
        "quality": "stars=0, active=False (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:50mb csv in:name,description,topics archived:false"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "ruifernandes0013/NodeJS-Service-BFF-File-Handler",
      "url": "https://github.com/ruifernandes0013/NodeJS-Service-BFF-File-Handler",
      "stars": 0,
      "pushed_at": "2024-01-17T14:07:36Z",
      "license": "NOASSERTION",
      "open_issues": 0,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 0,
        "responsiveness": 0,
        "license": 0,
        "contribution": "unavailable",
        "fit": 1,
        "quality": 1
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2024-01-17T14:07:36Z (1078d ago, stalled)",
        "responsiveness": "open_issues=0, pushed=1078d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/5 ASCII terms (50mb, csv)",
        "quality": "stars=0, active=False (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:50mb csv in:name,description,topics archived:false"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "ytasocak/sentinel-data-anonymizer",
      "url": "https://github.com/ytasocak/sentinel-data-anonymizer",
      "stars": 0,
      "pushed_at": "2026-09-26T20:15:00Z",
      "license": "MIT",
      "open_issues": 0,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 1,
        "responsiveness": 1,
        "license": 2,
        "contribution": "unavailable",
        "fit": 1,
        "quality": 1
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-09-26T20:15:00Z (94d ago)",
        "responsiveness": "open_issues=0, pushed=94d ago",
        "license": "MIT (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/5 ASCII terms (50mb, csv)",
        "quality": "stars=0, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:50mb csv in:name,description,topics archived:false"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "Goodzlife/BlackboxDiag",
      "url": "https://github.com/Goodzlife/BlackboxDiag",
      "stars": 0,
      "pushed_at": "2026-11-29T02:30:12Z",
      "license": "MIT",
      "open_issues": 0,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 2,
        "responsiveness": 1,
        "license": 2,
        "contribution": "unavailable",
        "fit": 1,
        "quality": 1
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-11-29T02:30:12Z (31d ago)",
        "responsiveness": "open_issues=0, pushed=31d ago",
        "license": "MIT (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/5 ASCII terms (50mb, csv)",
        "quality": "stars=0, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:50mb csv in:name,description,topics archived:false"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "AppleMartini5103/log-transfer-analyzer",
      "url": "https://github.com/AppleMartini5103/log-transfer-analyzer",
      "stars": 0,
      "pushed_at": "2026-09-05T16:39:36Z",
      "license": "NOASSERTION",
      "open_issues": 18,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 1,
        "responsiveness": 1,
        "license": 0,
        "contribution": "unavailable",
        "fit": 1,
        "quality": 1
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-09-05T16:39:36Z (115d ago)",
        "responsiveness": "open_issues=18, pushed=115d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/5 ASCII terms (50mb, csv)",
        "quality": "stars=0, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:50mb csv in:name,description,topics archived:false"
      ],
      "has_ecosystem_hits": true
    }
  ],
  "verdict": "Unverified",
  "reason": "Goodzlife/BlackboxDiag scores 7/12 with license=MIT, but modifiability gate is unavailable (code not inspected yet); run rbb_audit or inspect locally before deciding Join/Extend/Fork.",
  "next_action": {
    "kind": "run_audit",
    "text": "Run rbb_audit (or inspect Goodzlife/BlackboxDiag locally) to verify code modifiability before Join/Extend/Fork."
  }
}
RBB:VERDICT:JSON:END -->
