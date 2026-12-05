# Engineering guidance

Follow the user's scope and the project's existing contracts and conventions. Read each applicable `SKILL.md` before using it, and load only references needed for the task.

Recommended companion: install [Ponytail](https://github.com/DietrichGebert/ponytail) for its guidance on small, complete changes and code review. Follow its installation instructions; it is maintained separately and is not bundled here.

| Task | Skill |
| --- | --- |
| Software design, implementation, refactoring, or review | [general-software-engineering](.agents/skills/general-software-engineering/SKILL.md) |
| Product UI design or changes | [gmh-ui](.agents/skills/gmh-ui/SKILL.md) |
| Web UI changes or UI policy review | [lintapple](.agents/skills/lintapple/SKILL.md), alongside UI guidance |
| Test planning or test-suite pruning | [e2e-first-testing](.agents/skills/e2e-first-testing/SKILL.md) |
| CI pipelines, test execution speed, caching, or runner costs | [optimize-ci](.agents/skills/optimize-ci/SKILL.md) |
| Workflow, lifecycle, retries, or cancellation | [design-explicit-state-machines](.agents/skills/design-explicit-state-machines/SKILL.md) |
| Application-wide workflow discovery and conversion | [make-state-machines-explicit](.agents/skills/make-state-machines-explicit/SKILL.md) |
| Explanations, reports, or updates | [write-clearly](.agents/skills/write-clearly/SKILL.md) |
| Interface wording | [clean-copy](.agents/skills/clean-copy/SKILL.md), alongside writing guidance |
| Pull request titles and descriptions | [pr-description](.agents/skills/pr-description/SKILL.md) |
| PR screenshots, videos, or captions | [pr-visual-evidence](.agents/skills/pr-visual-evidence/SKILL.md) |

Reuse existing code and tools. Verify the changed behavior and run project-required checks. Report completed checks and material gaps accurately; local checks, CI, merge, deployment, and live verification are separate results.

## CI on GitHub or the Mac mini

- The full CI system for this repository must run on GitHub and on Gavin's Mac mini. There must be no gaps: every workflow, job, check, and platform target must run on either host with the same result.
- Do not add a CI job, step, check, secret, or dependency that only one host can run. When you change CI, prove it runs on both hosts, or report which host you could not test.
- Switch a repository's CI host with `~/mini-ci/ci-host github --repo <owner>/<repo>` or `~/mini-ci/ci-host mini --repo <owner>/<repo>`.
- If a GitHub billing problem or spending limit stops CI, switch this repository's CI to the Mac mini. If GitHub Actions cannot run at all, push to the git server hosted on the Mac mini and run the full CI there. Never skip or bypass CI because of a billing problem.
