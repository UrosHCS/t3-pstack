---
name: review
description: "Review an integrated change with independent specialists chosen for the diff. Use for code review, a second opinion on a patch, or the review step of an implementation playbook. Use interrogate to try to break a contested assumption with a run."
disable-model-invocation: true
---

# Review

Run once on the integrated diff. A completed independent review satisfies the playbook's code review gate. The parent still verifies the result on the real surface.

- **Review only.** A standalone review reports findings and stops. Leave the tree alone, including comments.
- **Implementation.** When a playbook calls review or the user asks for fixes, resolve the findings and verify the result. “Show me the findings” adds detail to the reply.
- **Before fixes.** “Show me the findings before fixes” overrides either mode. Report the findings and wait for the user's decision before editing or continuing the playbook.

## Pin the change

Use the caller's scope. Otherwise inspect the branch from its merge base with the target through the working tree. On the target branch, default to local changes against `HEAD`. For a local implementation, use the task's starting state. Include the task's staged, unstaged and untracked work, even on the base branch. For an explicit unstaged review use `git diff` and read the relevant files from `git ls-files --others --exclude-standard`. Exclude unrelated edits.

Check the diff and untracked files yourself. Give everyone the same absolute checkout, base, diff command and file list. Separate mixed edits by hunk. Wait for writers to finish and hold edits until the reports arrive. If it's empty, stop and say so.

Take the contract from the user's requirements and subsequent decisions, the agreed plan, repro or behavior the refactor must preserve. Leave it absent when none is known. Never infer requirements from the patch.

## Choose reviewers

Read the diff for what can go wrong. Size alone earns no extra reviewer.

| Brief | Run when |
|---|---|
| [Correctness](references/correctness.md) | Every change. Include changed tests and callers. |
| [Spec](references/spec.md) | There's a meaningful contract to check. |
| [Simplicity](references/simplicity.md) | New logic, abstractions, dependencies or substantial restructuring. |
| [Standards](references/standards.md) | Written rules apply that tooling doesn't enforce. |
| [Efficiency](references/efficiency.md) | Hot paths, loops, I/O, retries, background jobs or resource use change. |
| [Design](references/design.md) | A new boundary, shared mechanism, API or persisted format sets a precedent. |
| [Data access](references/data-access.md) | Nontrivial query, schema, migration, index or transaction changes. |
| [React](references/react.md) | State, rendering, effects, identity, hooks or server/client boundaries change. |

For a mechanical or low-risk local edit, one fresh reviewer can cover the applicable checks together. For a trivial rename the parent can check the name against the request while the reviewer traces references. For substantial work give each applicable brief its own reviewer. A small change to permissions or transactional integrity still warrants specialists.

Dispatch fresh read-only children together via `delegate_task` with `role: "review"`, `mode: "async"` and the shared checkout. Follow [poteto-mode](../poteto-mode/SKILL.md) for the worker opening, model sheet, reasoning effort, retries and independent review gate. Use the calling playbook's model when it has one. Otherwise use the judgment and prose entry. Any model qualifies if the reviewer is fresh and didn't do the work.

Give each child absolute paths to the [common rules](references/common.md) and its assigned briefs, plus the pinned scope. Explicitly override the worker's test and full-suite duties with inspection only. Only Spec and Design receive the contract. Keep those briefs separate from reviewers who don't get it. Send no implementation rationale, earlier verdicts or sibling reports. The parent alone can start a probe, interrogation, fix or re-check.

## Decide

Merge duplicates by root cause. Check each claim against the actual code, callers, constraints and evidence. Drop unsupported guesses. A reviewer vote settles nothing. Accept a sound diagnosis even when the proposed fix costs too much. Reject speculative machinery, taste and unrelated cleanup.

For a consequential uncertainty, try the smallest decisive probe first. Skip probes and interrogation that would exceed a read-only request. If competing explanations still matter and independent attempts could disprove one, use **interrogate** on that question alone. Bring verified failures back into this decision. Keep unresolved risks visible.

**For review only or a requested pause, stop here.** Lead with the most serious supported findings, their locations, evidence and suggested fixes. Say when none remain. Name any gaps in coverage.

## Resolve and verify

Fix confirmed defects and worthwhile improvements in scope. Make small fixes yourself. Group related substantial fixes for a fresh implementation worker with the original constraints and evidence. Keep the reviewers read-only. Preserve safeguards and the behavior the tests proved. Surface consequential unrelated defects separately.

Compare the final change with what was reviewed, including late edits. Verify local corrections directly. For substantial fixes, changes to concurrency or contracts, or rewritten tests, give **one fresh reviewer** the original findings, intended behavior and fix diff. Use the same inspection-only dispatch as above. Check only for unresolved findings, regressions and lost coverage. Resolve what remains yourself. No automatic third round. A genuinely new implementation or redesign gets a review of its new scope.

Use the playbook's verification step for the final result. Rerun only checks the fixes could affect. Never claim readiness with an unresolved blocker or missing required review. Report material outcomes, remaining risks and decisions that need the user. Give the full findings and decisions only on request. Keep the playbook's normal reply and dispatch ledger.
