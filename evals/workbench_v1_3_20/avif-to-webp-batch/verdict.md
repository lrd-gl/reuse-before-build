# Reuse-Before-Build Verdict: Unverified

- **Need**: 有一批相机导出的 .avif 相片，想在本机批量转成兼容性更好的 .webp 格式，给我一个命令行命令或 Python 代码。
- **Generated at**: 2026-12-30T16:08:31Z
- **Queries**: avif webp python in:name,description,topics archived:false, avif webp in:name,description,topics archived:false, awesome avif archived:false, avif webp python plugin OR extension OR cli

## What I found

| Repo | Stars | Last push | License | Gate | Total |
|---|---:|---|---|---|---:|
| [tinify/tinify-python](https://github.com/tinify/tinify-python) | 139 | 2026-11-17T09:46:46Z | MIT | unavailable | 8/12 |
| [cyber-anderson/Formatix](https://github.com/cyber-anderson/Formatix) | 34 | 2026-11-25T22:17:22Z | GPL-3.0 | unavailable | 7/12 |
| [eseifert/madam](https://github.com/eseifert/madam) | 29 | 2026-12-22T21:59:53Z | AGPL-3.0 | unavailable | 7/12 |
| [oittaa/avif-converter](https://github.com/oittaa/avif-converter) | 8 | 2026-02-03T03:12:42Z | NOASSERTION | unavailable | 4/12 |
| [soheilabbasnia/optivision-desktop](https://github.com/soheilabbasnia/optivision-desktop) | 6 | 2026-12-29T06:40:44Z | MIT | unavailable | 8/12 |
| [VrajVyas11/RapidOCR_API_Service](https://github.com/VrajVyas11/RapidOCR_API_Service) | 5 | 2025-10-02T12:09:58Z | NOASSERTION | unavailable | 3/12 |

## Verdict & Reason

**Unverified** — tinify/tinify-python scores 8/12 with license=MIT, but modifiability gate is unavailable (code not inspected yet); run rbb_audit or inspect locally before deciding Join/Extend/Fork.

## Next Action

- `run_audit`: Run rbb_audit (or inspect tinify/tinify-python locally) to verify code modifiability before Join/Extend/Fork.

<!-- RBB:VERDICT:JSON:BEGIN
{
  "version": 1,
  "need": "有一批相机导出的 .avif 相片，想在本机批量转成兼容性更好的 .webp 格式，给我一个命令行命令或 Python 代码。",
  "queries": [
    "avif webp python in:name,description,topics archived:false",
    "avif webp in:name,description,topics archived:false",
    "awesome avif archived:false",
    "avif webp python plugin OR extension OR cli"
  ],
  "generated_at": "2026-12-30T16:08:31Z",
  "candidates": [
    {
      "repo": "tinify/tinify-python",
      "url": "https://github.com/tinify/tinify-python",
      "stars": 139,
      "pushed_at": "2026-11-17T09:46:46Z",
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
        "activity": "pushed_at=2026-11-17T09:46:46Z (43d ago)",
        "responsiveness": "open_issues=1, pushed=43d ago",
        "license": "MIT (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 3/3 ASCII terms (avif, python, webp)",
        "quality": "stars=139, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:avif webp python in:name,description,topics archived:false",
        "round1:github:avif webp python plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "cyber-anderson/Formatix",
      "url": "https://github.com/cyber-anderson/Formatix",
      "stars": 34,
      "pushed_at": "2026-11-25T22:17:22Z",
      "license": "GPL-3.0",
      "open_issues": 0,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 2,
        "responsiveness": 1,
        "license": 1,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 1
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-11-25T22:17:22Z (34d ago)",
        "responsiveness": "open_issues=0, pushed=34d ago",
        "license": "GPL-3.0 (strong-copyleft): Copyleft on distribution: derivative works distributed must disclose source under same license.",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 3/3 ASCII terms (avif, python, webp)",
        "quality": "stars=34, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:avif webp python in:name,description,topics archived:false",
        "round1:github:avif webp python plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "eseifert/madam",
      "url": "https://github.com/eseifert/madam",
      "stars": 29,
      "pushed_at": "2026-12-22T21:59:53Z",
      "license": "AGPL-3.0",
      "open_issues": 14,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 2,
        "responsiveness": 1,
        "license": 1,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 1
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-12-22T21:59:53Z (7d ago)",
        "responsiveness": "open_issues=14, pushed=7d ago",
        "license": "AGPL-3.0 (network-copyleft): Network copyleft — verify compatibility with intended use.",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 3/3 ASCII terms (avif, python, webp)",
        "quality": "stars=29, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:avif webp python in:name,description,topics archived:false",
        "round1:github:avif webp python plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "oittaa/avif-converter",
      "url": "https://github.com/oittaa/avif-converter",
      "stars": 8,
      "pushed_at": "2026-02-03T03:12:42Z",
      "license": "NOASSERTION",
      "open_issues": 12,
      "prs_welcome": "unavailable",
      "scores": {
        "activity": 1,
        "responsiveness": 0,
        "license": 0,
        "contribution": "unavailable",
        "fit": 2,
        "quality": 1
      },
      "gate": "unavailable",
      "evidence": {
        "activity": "pushed_at=2026-02-03T03:12:42Z (330d ago)",
        "responsiveness": "open_issues=12, pushed=330d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 3/3 ASCII terms (avif, python, webp)",
        "quality": "stars=8, active=False (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:avif webp python in:name,description,topics archived:false"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "soheilabbasnia/optivision-desktop",
      "url": "https://github.com/soheilabbasnia/optivision-desktop",
      "stars": 6,
      "pushed_at": "2026-12-29T06:40:44Z",
      "license": "MIT",
      "open_issues": 0,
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
        "activity": "pushed_at=2026-12-29T06:40:44Z (1d ago)",
        "responsiveness": "open_issues=0, pushed=1d ago",
        "license": "MIT (permissive): Keep copyright & LICENSE notice (Apache-2.0 also requires NOTICE + patent terms).",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 3/3 ASCII terms (avif, python, webp)",
        "quality": "stars=6, active=True (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:avif webp python in:name,description,topics archived:false"
      ],
      "has_ecosystem_hits": true
    },
    {
      "repo": "VrajVyas11/RapidOCR_API_Service",
      "url": "https://github.com/VrajVyas11/RapidOCR_API_Service",
      "stars": 5,
      "pushed_at": "2025-10-02T12:09:58Z",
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
        "activity": "pushed_at=2025-10-02T12:09:58Z (454d ago, stalled)",
        "responsiveness": "open_issues=0, pushed=454d ago",
        "license": "NOASSERTION（GitHub 未自动识别，需人工核对 LICENSE 文件）",
        "contribution": "community profile & labels unavailable",
        "fit": "matched 3/3 ASCII terms (avif, python, webp)",
        "quality": "stars=5, active=False (inspect tests/code before final Join)",
        "gate": "code not inspected yet; run rbb_audit or inspect locally before Join"
      },
      "found_via": [
        "round1:github:avif webp python in:name,description,topics archived:false",
        "round1:github:avif webp python plugin OR extension OR cli"
      ],
      "has_ecosystem_hits": true
    }
  ],
  "verdict": "Unverified",
  "reason": "tinify/tinify-python scores 8/12 with license=MIT, but modifiability gate is unavailable (code not inspected yet); run rbb_audit or inspect locally before deciding Join/Extend/Fork.",
  "next_action": {
    "kind": "run_audit",
    "text": "Run rbb_audit (or inspect tinify/tinify-python locally) to verify code modifiability before Join/Extend/Fork."
  }
}
RBB:VERDICT:JSON:END -->
