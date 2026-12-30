# Reuse-Before-Build Verdict: Unverified

- **Need**: 有一个 JSON Lines 格式的应用记录文件，每行包含 level 和 message 字段，写 Python 脚本统计每个 level 各出现多少次并输出为 JSON。
- **Generated at**: 2026-12-30T16:09:13Z
- **Queries**: json lines level in:name,description,topics archived:false, json lines in:name,description,topics archived:false, awesome json archived:false, json lines level plugin OR extension OR cli

## What I found

| Repo | Stars | Last push | License | Gate | Total |
|---|---:|---|---|---|---:|
| [Sfedfcv/redesigned-pancake](https://github.com/Sfedfcv/redesigned-pancake) | 292 | 2021-05-16T05:22:26Z | NOASSERTION | unavailable | 3/12 |
| [sanusanth/Python-Basic-programs](https://github.com/sanusanth/Python-Basic-programs) | 101 | 2023-02-15T17:37:02Z | NOASSERTION | unavailable | 3/12 |
| [rramatchandran/big-o-performance-java](https://github.com/rramatchandran/big-o-performance-java) | 87 | 2023-01-10T12:20:23Z | MIT | unavailable | 5/12 |
| [Champ1604/Bot](https://github.com/Champ1604/Bot) | 15 | 2015-09-29T13:47:02Z | NOASSERTION | unavailable | 3/12 |
| [CaptainEFFF/liri-node-app](https://github.com/CaptainEFFF/liri-node-app) | 11 | 2022-12-09T05:13:19Z | NOASSERTION | unavailable | 3/12 |
| [ameyrocks01/FOR-MVC-DEVLEOPERS-THE-FEAUTURES-OF-ASP.NET-CORE-](https://github.com/ameyrocks01/FOR-MVC-DEVLEOPERS-THE-FEAUTURES-OF-ASP.NET-CORE-) | 5 | 2016-06-15T14:35:53Z | NOASSERTION | unavailable | 3/12 |

## Verdict & Reason

**Unverified** — rramatchandran/big-o-performance-java scores 5/12 with license=MIT, but modifiability gate is unavailable (code not inspected yet); run rbb_audit or inspect locally before deciding Join/Extend/Fork.

## Next Action

- `run_audit`: Run rbb_audit (or inspect rramatchandran/big-o-performance-java locally) to verify code modifiability before Join/Extend/Fork.

<!-- RBB:VERDICT:JSON:BEGIN
{
  "version": 1,
  "need": "有一个 JSON Lines 格式的应用记录文件，每行包含 level 和 message 字段，写 Python 脚本统计每个 level 各出现多少次并输出为 JSON。",
  "queries": [
    "json lines level in:name,description,topics archived:false",
    "json lines in:name,description,topics archived:false",
    "awesome json archived:false",
    "json lines level plugin OR extension OR cli"
  ],
  "generated_at": "2026-12-30T16:09:13Z",
  "candidates": [
    {
      "repo": "Sfedfcv/redesigned-pancake",
      "url": "https://github.com/Sfedfcv/redesigned-pancake",
      "stars": 292,
      "pushed_at": "2021-05-16T05:22:26Z",
      "license": "NOASSERTION",
      "open_issues": 35,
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
        "activity": "pushed_at=2021-05-16T05:22:26Z (2054d ago, stalled)",
        "responsiveness": "open_issues=35, pushed=2054d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 4/5 ASCII terms (json, level, lines, message)",
        "extension_seam": "plugin/extension seam detected",
        "quality": "stars=292, active=False (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:json lines level in:name,description,topics archived:false",
        "round1:github:json lines in:name,description,topics archived:false",
        "round1:github:json lines level plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "sanusanth/Python-Basic-programs",
      "url": "https://github.com/sanusanth/Python-Basic-programs",
      "stars": 101,
      "pushed_at": "2023-02-15T17:37:02Z",
      "license": "NOASSERTION",
      "open_issues": 4,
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
        "activity": "pushed_at=2023-02-15T17:37:02Z (1413d ago, stalled)",
        "responsiveness": "open_issues=4, pushed=1413d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 4/5 ASCII terms (json, level, lines, python)",
        "extension_seam": "plugin/extension seam detected",
        "quality": "stars=101, active=False (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:json lines level in:name,description,topics archived:false",
        "round1:github:json lines level plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "rramatchandran/big-o-performance-java",
      "url": "https://github.com/rramatchandran/big-o-performance-java",
      "stars": 87,
      "pushed_at": "2023-01-10T12:20:23Z",
      "license": "MIT",
      "open_issues": 10,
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
        "activity": "pushed_at=2023-01-10T12:20:23Z (1450d ago, stalled)",
        "responsiveness": "open_issues=10, pushed=1450d ago",
        "license": "MIT (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 3/5 ASCII terms (json, level, lines)",
        "extension_seam": "plugin/extension seam detected",
        "quality": "stars=87, active=False (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:json lines level in:name,description,topics archived:false",
        "round1:github:json lines level plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "Champ1604/Bot",
      "url": "https://github.com/Champ1604/Bot",
      "stars": 15,
      "pushed_at": "2015-09-29T13:47:02Z",
      "license": "NOASSERTION",
      "open_issues": 1,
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
        "activity": "pushed_at=2015-09-29T13:47:02Z (4110d ago, stalled)",
        "responsiveness": "open_issues=1, pushed=4110d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 4/5 ASCII terms (json, level, lines, message)",
        "quality": "stars=15, active=False (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:json lines level in:name,description,topics archived:false",
        "round1:github:json lines level plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "CaptainEFFF/liri-node-app",
      "url": "https://github.com/CaptainEFFF/liri-node-app",
      "stars": 11,
      "pushed_at": "2022-12-09T05:13:19Z",
      "license": "NOASSERTION",
      "open_issues": 5,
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
        "activity": "pushed_at=2022-12-09T05:13:19Z (1482d ago, stalled)",
        "responsiveness": "open_issues=5, pushed=1482d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 4/5 ASCII terms (json, level, lines, message)",
        "quality": "stars=11, active=False (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:json lines level in:name,description,topics archived:false",
        "round1:github:json lines level plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "ameyrocks01/FOR-MVC-DEVLEOPERS-THE-FEAUTURES-OF-ASP.NET-CORE-",
      "url": "https://github.com/ameyrocks01/FOR-MVC-DEVLEOPERS-THE-FEAUTURES-OF-ASP.NET-CORE-",
      "stars": 5,
      "pushed_at": "2016-06-15T14:35:53Z",
      "license": "NOASSERTION",
      "open_issues": 0,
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
        "activity": "pushed_at=2016-06-15T14:35:53Z (3850d ago, stalled)",
        "responsiveness": "open_issues=0, pushed=3850d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 3/5 ASCII terms (json, level, lines)",
        "extension_seam": "plugin/extension seam detected",
        "quality": "stars=5, active=False (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:json lines level in:name,description,topics archived:false",
        "round1:github:json lines level plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    }
  ],
  "verdict": "Unverified",
  "reason": "rramatchandran/big-o-performance-java scores 5/12 with license=MIT, but modifiability gate is unavailable (code not inspected yet); run rbb_audit or inspect locally before deciding Join/Extend/Fork.",
  "next_action": {
    "kind": "run_audit",
    "text": "Run rbb_audit (or inspect rramatchandran/big-o-performance-java locally) to verify code modifiability before Join/Extend/Fork."
  }
}
RBB:VERDICT:JSON:END -->
