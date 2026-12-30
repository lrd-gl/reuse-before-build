# Reuse-Before-Build Verdict: Unverified

- **Need**: 有一个很长的本地 Markdown 文档，写一个 Python 脚本扫描其中的各级标题，生成带页内锚点链接的目录插入到文档开头。
- **Generated at**: 2026-12-30T16:09:04Z
- **Queries**: markdown python in:name,description,topics archived:false, awesome markdown archived:false, markdown python plugin OR extension OR cli

## What I found

| Repo | Stars | Last push | License | Gate | Total |
|---|---:|---|---|---|---:|
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 205550 | 2026-12-14T08:12:46Z | MIT | unavailable | 9/12 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | 89601 | 2026-12-25T15:59:14Z | Apache-2.0 | unavailable | 9/12 |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | 89432 | 2026-12-30T15:20:04Z | NOASSERTION | unavailable | 7/12 |
| [Textualize/rich](https://github.com/Textualize/rich) | 58270 | 2026-12-14T10:37:02Z | MIT | unavailable | 9/12 |
| [GitHubDaily/GitHubDaily](https://github.com/GitHubDaily/GitHubDaily) | 48828 | 2025-12-31T18:59:20Z | NOASSERTION | unavailable | 3/12 |
| [datalab-to/marker](https://github.com/datalab-to/marker) | 41378 | 2026-12-28T19:49:58Z | Apache-2.0 | unavailable | 9/12 |

## Verdict & Reason

**Unverified** — microsoft/markitdown scores 9/12 with license=MIT, but modifiability gate is unavailable (code not inspected yet); run rbb_audit or inspect locally before deciding Join/Extend/Fork.

## Next Action

- `run_audit`: Run rbb_audit (or inspect microsoft/markitdown locally) to verify code modifiability before Join/Extend/Fork.

<!-- RBB:VERDICT:JSON:BEGIN
{
  "version": 1,
  "need": "有一个很长的本地 Markdown 文档，写一个 Python 脚本扫描其中的各级标题，生成带页内锚点链接的目录插入到文档开头。",
  "queries": [
    "markdown python in:name,description,topics archived:false",
    "awesome markdown archived:false",
    "markdown python plugin OR extension OR cli"
  ],
  "generated_at": "2026-12-30T16:09:04Z",
  "candidates": [
    {
      "repo": "microsoft/markitdown",
      "url": "https://github.com/microsoft/markitdown",
      "stars": 205550,
      "pushed_at": "2026-12-14T08:12:46Z",
      "license": "MIT",
      "open_issues": 1025,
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
        "activity": "pushed_at=2026-12-14T08:12:46Z (16d ago)",
        "responsiveness": "open_issues=1025, pushed=16d ago",
        "license": "MIT (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/2 ASCII terms (markdown, python)",
        "extension_seam": "plugin/extension seam detected",
        "quality": "stars=205550, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:markdown python in:name,description,topics archived:false",
        "round1:github:markdown python plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "unclecode/crawl4ai",
      "url": "https://github.com/unclecode/crawl4ai",
      "stars": 89601,
      "pushed_at": "2026-12-25T15:59:14Z",
      "license": "Apache-2.0",
      "open_issues": 517,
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
        "activity": "pushed_at=2026-12-25T15:59:14Z (5d ago)",
        "responsiveness": "open_issues=517, pushed=5d ago",
        "license": "Apache-2.0 (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/2 ASCII terms (markdown, python)",
        "quality": "stars=89601, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:markdown python in:name,description,topics archived:false",
        "round1:github:markdown python plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "opendatalab/MinerU",
      "url": "https://github.com/opendatalab/MinerU",
      "stars": 89432,
      "pushed_at": "2026-12-30T15:20:04Z",
      "license": "NOASSERTION",
      "open_issues": 12,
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
        "activity": "pushed_at=2026-12-30T15:20:04Z (0d ago)",
        "responsiveness": "open_issues=12, pushed=0d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/2 ASCII terms (markdown, python)",
        "quality": "stars=89432, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:markdown python in:name,description,topics archived:false"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "Textualize/rich",
      "url": "https://github.com/Textualize/rich",
      "stars": 58270,
      "pushed_at": "2026-12-14T10:37:02Z",
      "license": "MIT",
      "open_issues": 423,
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
        "activity": "pushed_at=2026-12-14T10:37:02Z (16d ago)",
        "responsiveness": "open_issues=423, pushed=16d ago",
        "license": "MIT (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/2 ASCII terms (markdown, python)",
        "quality": "stars=58270, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:markdown python in:name,description,topics archived:false",
        "round1:github:markdown python plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "GitHubDaily/GitHubDaily",
      "url": "https://github.com/GitHubDaily/GitHubDaily",
      "stars": 48828,
      "pushed_at": "2025-12-31T18:59:20Z",
      "license": "NOASSERTION",
      "open_issues": 1559,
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
        "activity": "pushed_at=2025-12-31T18:59:20Z (363d ago)",
        "responsiveness": "open_issues=1559, pushed=363d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/38 terms (markdown, python)",
        "quality": "stars=48828, active=False (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:markdown python in:name,description,topics archived:false",
        "round1:github:markdown python plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "datalab-to/marker",
      "url": "https://github.com/datalab-to/marker",
      "stars": 41378,
      "pushed_at": "2026-12-28T19:49:58Z",
      "license": "Apache-2.0",
      "open_issues": 120,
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
        "activity": "pushed_at=2026-12-28T19:49:58Z (1d ago)",
        "responsiveness": "open_issues=120, pushed=1d ago",
        "license": "Apache-2.0 (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 2/2 ASCII terms (markdown, python)",
        "quality": "stars=41378, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:markdown python in:name,description,topics archived:false",
        "round1:github:markdown python plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    }
  ],
  "verdict": "Unverified",
  "reason": "microsoft/markitdown scores 9/12 with license=MIT, but modifiability gate is unavailable (code not inspected yet); run rbb_audit or inspect locally before deciding Join/Extend/Fork.",
  "next_action": {
    "kind": "run_audit",
    "text": "Run rbb_audit (or inspect microsoft/markitdown locally) to verify code modifiability before Join/Extend/Fork."
  }
}
RBB:VERDICT:JSON:END -->
