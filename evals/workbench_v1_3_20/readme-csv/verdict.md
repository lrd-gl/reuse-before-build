# Reuse-Before-Build Verdict: Unverified

- **Need**: CSV 导入 SQLite 并汇总
- **Generated at**: 2026-12-30T16:08:28Z
- **Queries**: csv sqlite import in:name,description,topics archived:false, csv sqlite in:name,description,topics archived:false, awesome csv archived:false, csv sqlite import plugin OR extension OR cli

## What I found

| Repo | Stars | Last push | License | Gate | Total |
|---|---:|---|---|---|---:|
| [simonro/Trading-Journal-AI](https://github.com/simonro/Trading-Journal-AI) | 159 | 2026-12-29T22:49:01Z | MIT | unavailable | 8/12 |
| [b8mi/RecallDeck](https://github.com/b8mi/RecallDeck) | 93 | 2026-12-11T14:53:41Z | NOASSERTION | unavailable | 6/12 |
| [gillespiejameson/personal-finance-tracker](https://github.com/gillespiejameson/personal-finance-tracker) | 63 | 2026-12-01T23:51:49Z | MIT | unavailable | 8/12 |
| [munchy-bytes/SchemaMapper](https://github.com/munchy-bytes/SchemaMapper) | 60 | 2023-05-30T19:15:56Z | MIT | unavailable | 5/12 |
| [wiremoons/csv2sql](https://github.com/wiremoons/csv2sql) | 55 | 2024-02-20T13:21:08Z | NOASSERTION | unavailable | 3/12 |
| [DaKheera47/strong-statistics](https://github.com/DaKheera47/strong-statistics) | 27 | 2026-08-23T10:48:53Z | MIT | unavailable | 7/12 |

## Verdict & Reason

**Unverified** — simonro/Trading-Journal-AI scores 8/12 with license=MIT, but modifiability gate is unavailable (code not inspected yet); run rbb_audit or inspect locally before deciding Join/Extend/Fork.

## Next Action

- `run_audit`: Run rbb_audit (or inspect simonro/Trading-Journal-AI locally) to verify code modifiability before Join/Extend/Fork.

<!-- RBB:VERDICT:JSON:BEGIN
{
  "version": 1,
  "need": "CSV 导入 SQLite 并汇总",
  "queries": [
    "csv sqlite import in:name,description,topics archived:false",
    "csv sqlite in:name,description,topics archived:false",
    "awesome csv archived:false",
    "csv sqlite import plugin OR extension OR cli"
  ],
  "generated_at": "2026-12-30T16:08:28Z",
  "candidates": [
    {
      "repo": "simonro/Trading-Journal-AI",
      "url": "https://github.com/simonro/Trading-Journal-AI",
      "stars": 159,
      "pushed_at": "2026-12-29T22:49:01Z",
      "license": "MIT",
      "open_issues": 1,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 2,
        "responsiveness": 1,
        "license": 2,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 1
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-12-29T22:49:01Z (0d ago)",
        "responsiveness": "open_issues=1, pushed=0d ago",
        "license": "MIT (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/2 ASCII terms (csv, sqlite)",
        "quality": "stars=159, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:csv sqlite import in:name,description,topics archived:false"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "b8mi/RecallDeck",
      "url": "https://github.com/b8mi/RecallDeck",
      "stars": 93,
      "pushed_at": "2026-12-11T14:53:41Z",
      "license": "NOASSERTION",
      "open_issues": 0,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 2,
        "responsiveness": 1,
        "license": 0,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 1
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-12-11T14:53:41Z (19d ago)",
        "responsiveness": "open_issues=0, pushed=19d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/2 ASCII terms (csv, sqlite)",
        "quality": "stars=93, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:csv sqlite import in:name,description,topics archived:false",
        "round1:github:csv sqlite import plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "gillespiejameson/personal-finance-tracker",
      "url": "https://github.com/gillespiejameson/personal-finance-tracker",
      "stars": 63,
      "pushed_at": "2026-12-01T23:51:49Z",
      "license": "MIT",
      "open_issues": 19,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 2,
        "responsiveness": 1,
        "license": 2,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 1
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-12-01T23:51:49Z (28d ago)",
        "responsiveness": "open_issues=19, pushed=28d ago",
        "license": "MIT (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/2 ASCII terms (csv, sqlite)",
        "quality": "stars=63, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:csv sqlite import in:name,description,topics archived:false",
        "round1:github:csv sqlite import plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "munchy-bytes/SchemaMapper",
      "url": "https://github.com/munchy-bytes/SchemaMapper",
      "stars": 60,
      "pushed_at": "2023-05-30T19:15:56Z",
      "license": "MIT",
      "open_issues": 3,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 0,
        "responsiveness": 0,
        "license": 2,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 1
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2023-05-30T19:15:56Z (1309d ago, stalled)",
        "responsiveness": "open_issues=3, pushed=1309d ago",
        "license": "MIT (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/2 ASCII terms (csv, sqlite)",
        "quality": "stars=60, active=False (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:csv sqlite import in:name,description,topics archived:false"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "wiremoons/csv2sql",
      "url": "https://github.com/wiremoons/csv2sql",
      "stars": 55,
      "pushed_at": "2024-02-20T13:21:08Z",
      "license": "NOASSERTION",
      "open_issues": 2,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 0,
        "responsiveness": 0,
        "license": 0,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 1
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2024-02-20T13:21:08Z (1044d ago, stalled)",
        "responsiveness": "open_issues=2, pushed=1044d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/2 ASCII terms (csv, sqlite)",
        "quality": "stars=55, active=False (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:csv sqlite import in:name,description,topics archived:false",
        "round1:github:csv sqlite import plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "DaKheera47/strong-statistics",
      "url": "https://github.com/DaKheera47/strong-statistics",
      "stars": 27,
      "pushed_at": "2026-08-23T10:48:53Z",
      "license": "MIT",
      "open_issues": 4,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 1,
        "responsiveness": 1,
        "license": 2,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 1
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-08-23T10:48:53Z (129d ago)",
        "responsiveness": "open_issues=4, pushed=129d ago",
        "license": "MIT (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/2 ASCII terms (csv, sqlite)",
        "quality": "stars=27, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:csv sqlite import in:name,description,topics archived:false",
        "round1:github:csv sqlite import plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    }
  ],
  "verdict": "Unverified",
  "reason": "simonro/Trading-Journal-AI scores 8/12 with license=MIT, but modifiability gate is unavailable (code not inspected yet); run rbb_audit or inspect locally before deciding Join/Extend/Fork.",
  "next_action": {
    "kind": "run_audit",
    "text": "Run rbb_audit (or inspect simonro/Trading-Journal-AI locally) to verify code modifiability before Join/Extend/Fork."
  }
}
RBB:VERDICT:JSON:END -->
