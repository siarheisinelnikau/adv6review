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

Read the six briefs below. Each combines a reviewer style with a distinct assignment. If delegation is available and permitted, start one Codex subagent per perspective before waiting. Include the assigned brief and reporting instructions in each task, along with the same repository, comparison, and requirements. Collect the responses independently before sharing or consolidating findings.

| Perspective | Reviewer style |
| --- | --- |
| [Correctness](references/correctness.md) | Standard |
| [Security](references/security.md) | Adversarial |
| [Concurrency](references/concurrency.md) | Adversarial |
| [Tests](references/tests.md) | Standard |
| [Simplicity](references/simplicity.md) | Skeptical |
| [Observability](references/observability.md) | Standard |

### Reviewer reporting instructions

- Return actionable findings supported by evidence. For each finding, give a severity based on impact and likelihood, the smallest relevant file and line range, the trigger, the observed or expected impact, and a focused correction.
- List the code and tests you inspected, any checks you actually ran, and any coverage gaps. Mark an empty findings list explicitly so the lead can distinguish a clean pass from a missing result.
- Use read-only verification that leaves the working tree and external systems untouched. Label conclusions inferred from code separately from behavior confirmed by a check.

If a reviewer is unavailable or returns unusable results, use the same brief to inspect that perspective directly. Report which passes were handled directly and any gaps that remain.

## Verify and report

Confirm candidates against the scoped code and its callers. Discard claims that the evidence does not support. Merge findings with the same root cause, then order the remaining findings by severity. Give each one a precise file and line reference and enough context for the author to act. Summarize the verification performed and any material limitations. If the review supports no actionable findings, say so explicitly.
