# Reuse-Before-Build Verdict: Unverified

- **Need**: 公司内部的商品编码规则是：固定字母 S 开头，紧跟 3 位大写字母仓库代码和 5 位数字序号，其他形式一律非法。写一个 Python 校验函数并给几个调用样例。
- **Generated at**: 2026-12-30T16:09:16Z
- **Queries**: python in:name,description,topics archived:false, awesome python archived:false, python plugin OR extension OR cli

## What I found

| Repo | Stars | Last push | License | Gate | Total |
|---|---:|---|---|---|---:|
| [morluto/rea](https://github.com/morluto/rea) | 516813 | 2026-12-30T16:08:08Z | MIT | unavailable | 9/12 |
| [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) | 382243 | 2026-09-15T01:10:09Z | NOASSERTION | unavailable | 6/12 |
| [vinta/awesome-python](https://github.com/vinta/awesome-python) | 343584 | 2026-12-29T07:41:06Z | NOASSERTION | unavailable | 7/12 |
| [practical-tutorials/project-based-learning](https://github.com/practical-tutorials/project-based-learning) | 292671 | 2026-12-28T06:39:08Z | MIT | unavailable | 9/12 |
| [TheAlgorithms/Python](https://github.com/TheAlgorithms/Python) | 227055 | 2026-12-22T04:56:11Z | MIT | unavailable | 9/12 |
| [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 219582 | 2026-12-26T23:39:35Z | Unlicense | unavailable | 9/12 |

## Verdict & Reason

**Unverified** — morluto/rea scores 9/12 with license=MIT, but modifiability gate is unavailable (code not inspected yet); run rbb_audit or inspect locally before deciding Join/Extend/Fork.

## Next Action

- `run_audit`: Run rbb_audit (or inspect morluto/rea locally) to verify code modifiability before Join/Extend/Fork.

<!-- RBB:VERDICT:JSON:BEGIN
{
  "version": 1,
  "need": "公司内部的商品编码规则是：固定字母 S 开头，紧跟 3 位大写字母仓库代码和 5 位数字序号，其他形式一律非法。写一个 Python 校验函数并给几个调用样例。",
  "queries": [
    "python in:name,description,topics archived:false",
    "awesome python archived:false",
    "python plugin OR extension OR cli"
  ],
  "generated_at": "2026-12-30T16:09:16Z",
  "candidates": [
    {
      "repo": "morluto/rea",
      "url": "https://github.com/morluto/rea",
      "stars": 516813,
      "pushed_at": "2026-12-30T16:08:08Z",
      "license": "MIT",
      "open_issues": 1079,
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
        "activity": "pushed_at=2026-12-30T16:08:08Z (0d ago)",
        "responsiveness": "open_issues=1079, pushed=0d ago",
        "license": "MIT (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 1/1 ASCII terms (python)",
        "extension_seam": "plugin/extension seam detected",
        "quality": "stars=516813, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:python in:name,description,topics archived:false",
        "round1:github:python plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "donnemartin/system-design-primer",
      "url": "https://github.com/donnemartin/system-design-primer",
      "stars": 382243,
      "pushed_at": "2026-09-15T01:10:09Z",
      "license": "NOASSERTION",
      "open_issues": 670,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 1,
        "responsiveness": 1,
        "license": 0,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 2
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-09-15T01:10:09Z (106d ago)",
        "responsiveness": "open_issues=670, pushed=106d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 1/1 ASCII terms (python)",
        "quality": "stars=382243, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:python in:name,description,topics archived:false",
        "round1:github:python plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "vinta/awesome-python",
      "url": "https://github.com/vinta/awesome-python",
      "stars": 343584,
      "pushed_at": "2026-12-29T07:41:06Z",
      "license": "NOASSERTION",
      "open_issues": 28,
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
        "activity": "pushed_at=2026-12-29T07:41:06Z (1d ago)",
        "responsiveness": "open_issues=28, pushed=1d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 1/1 ASCII terms (python)",
        "quality": "stars=343584, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:python in:name,description,topics archived:false",
        "round1:github:awesome python archived:false",
        "round1:github:python plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "practical-tutorials/project-based-learning",
      "url": "https://github.com/practical-tutorials/project-based-learning",
      "stars": 292671,
      "pushed_at": "2026-12-28T06:39:08Z",
      "license": "MIT",
      "open_issues": 233,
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
        "activity": "pushed_at=2026-12-28T06:39:08Z (2d ago)",
        "responsiveness": "open_issues=233, pushed=2d ago",
        "license": "MIT (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 1/1 ASCII terms (python)",
        "quality": "stars=292671, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:python in:name,description,topics archived:false",
        "round1:github:python plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "TheAlgorithms/Python",
      "url": "https://github.com/TheAlgorithms/Python",
      "stars": 227055,
      "pushed_at": "2026-12-22T04:56:11Z",
      "license": "MIT",
      "open_issues": 284,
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
        "activity": "pushed_at=2026-12-22T04:56:11Z (8d ago)",
        "responsiveness": "open_issues=284, pushed=8d ago",
        "license": "MIT (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 1/1 ASCII terms (python)",
        "quality": "stars=227055, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:python in:name,description,topics archived:false",
        "round1:github:python plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "yt-dlp/yt-dlp",
      "url": "https://github.com/yt-dlp/yt-dlp",
      "stars": 219582,
      "pushed_at": "2026-12-26T23:39:35Z",
      "license": "Unlicense",
      "open_issues": 2764,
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
        "activity": "pushed_at=2026-12-26T23:39:35Z (3d ago)",
        "responsiveness": "open_issues=2764, pushed=3d ago",
        "license": "Unlicense (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 1/1 ASCII terms (python)",
        "quality": "stars=219582, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:python in:name,description,topics archived:false",
        "round1:github:python plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    }
  ],
  "verdict": "Unverified",
  "reason": "morluto/rea scores 9/12 with license=MIT, but modifiability gate is unavailable (code not inspected yet); run rbb_audit or inspect locally before deciding Join/Extend/Fork.",
  "next_action": {
    "kind": "run_audit",
    "text": "Run rbb_audit (or inspect morluto/rea locally) to verify code modifiability before Join/Extend/Fork."
  }
}
RBB:VERDICT:JSON:END -->
