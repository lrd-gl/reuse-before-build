# Reuse-Before-Build Verdict: Unverified

- **Need**: 本地有一个 CSV 明细表，想装进本机 SQLite 数据库方便后续用 SQL 查询，给我一个本机命令行或 Python 做法。
- **Generated at**: 2026-12-30T16:09:31Z
- **Queries**: csv sqlite sql in:name,description,topics archived:false, csv sqlite in:name,description,topics archived:false, awesome csv archived:false, csv sqlite sql plugin OR extension OR cli

## What I found

| Repo | Stars | Last push | License | Gate | Total |
|---|---:|---|---|---|---:|
| [simonw/datasette](https://github.com/simonw/datasette) | 11871 | 2026-12-24T01:11:57Z | Apache-2.0 | unavailable | 9/12 |
| [harelba/q](https://github.com/harelba/q) | 10365 | 2026-02-06T23:25:37Z | GPL-3.0 | unavailable | 5/12 |
| [dr5hn/countries-states-cities-database](https://github.com/dr5hn/countries-states-cities-database) | 10114 | 2026-12-30T15:01:14Z | ODbL-1.0 | unavailable | 7/12 |
| [dinedal/textql](https://github.com/dinedal/textql) | 9108 | 2026-12-21T03:22:54Z | MIT | unavailable | 9/12 |
| [lana-k/sqliteviz](https://github.com/lana-k/sqliteviz) | 2385 | 2026-10-17T17:55:21Z | Apache-2.0 | unavailable | 9/12 |
| [julien040/anyquery](https://github.com/julien040/anyquery) | 1798 | 2026-10-08T18:53:36Z | NOASSERTION | unavailable | 7/12 |

## Verdict & Reason

**Unverified** — simonw/datasette scores 9/12 with license=Apache-2.0, but modifiability gate is unavailable (code not inspected yet); run rbb_audit or inspect locally before deciding Join/Extend/Fork.

## Next Action

- `run_audit`: Run rbb_audit (or inspect simonw/datasette locally) to verify code modifiability before Join/Extend/Fork.

<!-- RBB:VERDICT:JSON:BEGIN
{
  "version": 1,
  "need": "本地有一个 CSV 明细表，想装进本机 SQLite 数据库方便后续用 SQL 查询，给我一个本机命令行或 Python 做法。",
  "queries": [
    "csv sqlite sql in:name,description,topics archived:false",
    "csv sqlite in:name,description,topics archived:false",
    "awesome csv archived:false",
    "csv sqlite sql plugin OR extension OR cli"
  ],
  "generated_at": "2026-12-30T16:09:31Z",
  "candidates": [
    {
      "repo": "simonw/datasette",
      "url": "https://github.com/simonw/datasette",
      "stars": 11871,
      "pushed_at": "2026-12-24T01:11:57Z",
      "license": "Apache-2.0",
      "open_issues": 740,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 2,
        "responsiveness": 1,
        "license": 2,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 2
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-12-24T01:11:57Z (6d ago)",
        "responsiveness": "open_issues=740, pushed=6d ago",
        "license": "Apache-2.0 (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 4/4 ASCII terms (csv, python, sql, sqlite)",
        "quality": "stars=11871, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:csv sqlite sql in:name,description,topics archived:false",
        "round1:github:csv sqlite in:name,description,topics archived:false",
        "round1:github:csv sqlite sql plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "harelba/q",
      "url": "https://github.com/harelba/q",
      "stars": 10365,
      "pushed_at": "2026-02-06T23:25:37Z",
      "license": "GPL-3.0",
      "open_issues": 133,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 1,
        "responsiveness": 0,
        "license": 1,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 1
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-02-06T23:25:37Z (326d ago)",
        "responsiveness": "open_issues=133, pushed=326d ago",
        "license": "GPL-3.0 (strong-copyleft): Copyleft on distribution: derivative works distributed must disclose source under same license.",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 4/4 ASCII terms (csv, python, sql, sqlite)",
        "quality": "stars=10365, active=False (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:csv sqlite sql in:name,description,topics archived:false",
        "round1:github:csv sqlite in:name,description,topics archived:false",
        "round1:github:csv sqlite sql plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "dr5hn/countries-states-cities-database",
      "url": "https://github.com/dr5hn/countries-states-cities-database",
      "stars": 10114,
      "pushed_at": "2026-12-30T15:01:14Z",
      "license": "ODbL-1.0",
      "open_issues": 8,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 2,
        "responsiveness": 1,
        "license": 0,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 2
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-12-30T15:01:14Z (0d ago)",
        "responsiveness": "open_issues=8, pushed=0d ago",
        "license": "ODbL-1.0 (unknown): Unrecognized or custom license — read LICENSE file manually before reusing.",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 3/4 ASCII terms (csv, sql, sqlite)",
        "quality": "stars=10114, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:csv sqlite sql in:name,description,topics archived:false",
        "round1:github:csv sqlite in:name,description,topics archived:false",
        "round1:github:csv sqlite sql plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "dinedal/textql",
      "url": "https://github.com/dinedal/textql",
      "stars": 9108,
      "pushed_at": "2026-12-21T03:22:54Z",
      "license": "MIT",
      "open_issues": 8,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 2,
        "responsiveness": 1,
        "license": 2,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 2
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-12-21T03:22:54Z (9d ago)",
        "responsiveness": "open_issues=8, pushed=9d ago",
        "license": "MIT (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 3/4 ASCII terms (csv, sql, sqlite)",
        "quality": "stars=9108, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:csv sqlite sql in:name,description,topics archived:false",
        "round1:github:csv sqlite in:name,description,topics archived:false",
        "round1:github:csv sqlite sql plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "lana-k/sqliteviz",
      "url": "https://github.com/lana-k/sqliteviz",
      "stars": 2385,
      "pushed_at": "2026-10-17T17:55:21Z",
      "license": "Apache-2.0",
      "open_issues": 21,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 2,
        "responsiveness": 1,
        "license": 2,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 2
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-10-17T17:55:21Z (73d ago)",
        "responsiveness": "open_issues=21, pushed=73d ago",
        "license": "Apache-2.0 (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 3/4 ASCII terms (csv, sql, sqlite)",
        "quality": "stars=2385, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:csv sqlite sql in:name,description,topics archived:false",
        "round1:github:csv sqlite sql plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "julien040/anyquery",
      "url": "https://github.com/julien040/anyquery",
      "stars": 1798,
      "pushed_at": "2026-10-08T18:53:36Z",
      "license": "NOASSERTION",
      "open_issues": 5,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 2,
        "responsiveness": 1,
        "license": 0,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 2
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-10-08T18:53:36Z (82d ago)",
        "responsiveness": "open_issues=5, pushed=82d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 3/4 ASCII terms (csv, sql, sqlite)",
        "quality": "stars=1798, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:csv sqlite sql in:name,description,topics archived:false",
        "round1:github:csv sqlite sql plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    }
  ],
  "verdict": "Unverified",
  "reason": "simonw/datasette scores 9/12 with license=Apache-2.0, but modifiability gate is unavailable (code not inspected yet); run rbb_audit or inspect locally before deciding Join/Extend/Fork.",
  "next_action": {
    "kind": "run_audit",
    "text": "Run rbb_audit (or inspect simonw/datasette locally) to verify code modifiability before Join/Extend/Fork."
  }
}
RBB:VERDICT:JSON:END -->
