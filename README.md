# adv6review

![Six perspectives. One review. Six colored reviewer nodes converge on a single report.](assets/adv6review-banner.svg)

[![Codex agent skill](https://img.shields.io/badge/Codex-agent%20skill-5eead4?style=flat-square&labelColor=172337)](skills/adv6review/SKILL.md)
[![Read-only review](https://img.shields.io/badge/review-read--only-93c5fd?style=flat-square&labelColor=172337)](#how-it-works)
[![GNU GPLv3](https://img.shields.io/badge/license-GPLv3-c4b5fd?style=flat-square&labelColor=172337)](LICENSE)

**adv6review** is a Codex skill for reviewing diffs, branches, and pull requests. Six reviewers examine the same change independently, and Codex checks their findings against the code before returning a single report.

## Quick start

In Codex, ask the skill installer for the package.

```text
Use $skill-installer to install the skill at
https://github.com/siarheisinelnikau/adv6review/tree/main/skills/adv6review
```

For manual installation, copy the entire [`skills/adv6review`](skills/adv6review) folder into `~/.agents/skills/` for your user or `.agents/skills/` in the project you want to review. Restart Codex if the new skill does not appear. [Codex skill documentation](https://learn.chatgpt.com/docs/build-skills)

Open the repository you want to review and try one of these prompts.

```text
Use $adv6review to review my staged and unstaged changes.
Use $adv6review to review this branch against main.
Use $adv6review to review PR #42, focusing on the retry behavior.
```

For a pull request, Codex needs access to the diff. The six independent passes use Codex subagents when available. When delegation is unavailable, Codex reviews the perspectives directly and reports the coverage.

## How it works

| Perspective | What it checks |
| --- | --- |
| Correctness | Caller contracts, edge cases, and regressions |
| Security | Input validation, access controls, and sensitive data |
| Concurrency | Races, cancellation, retries, and cleanup |
| Tests | Missing scenarios and assertions that miss regressions |
| Simplicity | Unnecessary dependencies, abstractions, and maintenance cost |
| Observability | Error messages, diagnostic signals, and degraded behavior |

Each reviewer gets the same diff or code scope. In a diff review, Codex checks whether the change introduces or exposes each reported defect. It merges duplicates by root cause and orders the findings by severity. Each finding points to the relevant code and explains the trigger, impact, and a focused fix. The review leaves the files and Git history untouched.

## License

Distributed under the GNU General Public License, version 3. [Full license text](LICENSE)

The six-reviewer format was inspired by the `pi-adv-review-six` workflow.
