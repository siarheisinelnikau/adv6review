---
name: adv6review
description: Run a read-only code review with six independent Codex reviewers. Use for requests for adv6review, pi-adv-review-six, or a six-perspective review of local changes, a branch, a pull request, or a code scope.
---

# Adv6 Review

Produce one verified review report for a shared scope. Keep the work read-only and return the report in the user's language.

## Establish the scope

Identify the repository, target, and behavior the change should preserve or add. Use the user's stated comparison. For a pull request, use its actual diff. For other revision comparisons, resolve the selected base and head to commit IDs before sharing them with reviewers. For local changes, capture staged and unstaged diffs separately, along with the versions of relevant untracked files, while keeping the working tree intact. Check for changes to that scope before finalizing the review. Recheck affected findings and their line references if the scope moved.

For a diff review, report defects the change introduces, exacerbates, or makes reachable. For a code audit, report defects within the requested scope. Use adjoining code, callers, and tests to establish impact in either case.

## Assign independent reviewers

If delegation is available and permitted, start one Codex subagent per perspective before waiting. Give each reviewer the same scope, comparison and requirements, plus their assigned perspective and the reporting contract below. Keep findings from one reviewer out of the other reviewers' briefs.

| Perspective | Assignment |
| --- | --- |
| Correctness | Follow changed execution paths through their callers. Look for contract violations, missed edge cases, incorrect error handling, and regressions. |
| Security | Examine input validation, permissions, trust boundaries, and sensitive data handling. Ground findings in the code and propose defensive corrections. |
| Concurrency | Inspect interleavings, cancellation, retry behavior, and cleanup. Identify the specific ordering that exposes a defect. |
| Tests | Map assertions to changed behavior. Identify a specific regression that the existing tests would let through. |
| Simplicity | Look for new dependencies, abstractions, or configuration that create a concrete maintenance or compatibility problem. Offer a smaller viable change. |
| Observability | Follow errors and degraded states to the people who need to act on them. Flag missing or misleading signals when they change how an incident can be diagnosed or resolved. |

Ask each reviewer to report only findings supported by evidence. Each finding needs a severity based on impact and likelihood, the smallest relevant file and line range, the condition that triggers the issue, the resulting impact, and a focused correction. Record the areas inspected and any evidence gaps, including when there are zero findings. Use read-only verification that leaves the working tree and external systems untouched. Distinguish behavior inferred from inspection from behavior verified by an executed check.

If a reviewer is unavailable or returns unusable results, inspect that perspective yourself and disclose any remaining coverage gaps. State when some or all perspectives were reviewed directly.

## Verify and report

Confirm candidates against the scoped code and its callers. Discard claims that the evidence does not support. Merge findings with the same root cause, then order the remaining findings by severity. Give each one a precise file and line reference and enough context for the author to act. Summarize the verification performed and any material limitations. If the review supports no actionable findings, say so explicitly.
