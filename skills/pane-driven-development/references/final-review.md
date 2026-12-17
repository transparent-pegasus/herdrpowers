# Final Review and Finish

This reference belongs to `pane-driven-development`. Script paths are relative to the
skill directory (the parent of `references/`), not this directory or the
target repository. Resolve them before invoking a script.

## Final Review

Before packaging the branch or skipping a disabled review gate, read the plan
sections after its last task and execute every closing check the plan specifies.
Compare actual output with each `Expected:` line and fix any failure before
proceeding. Plan-authoring notes are not execution steps. If the task removed
the plan file, use the approved plan from its recorded location in Git history
or the saved handoff. If a required closing check cannot be recovered,
report verification as incomplete and hold integration.

Skipped when the calling workflow's `assignments.final-branch-review` gate is
disabled; go straight to Finish and say the branch is unreviewed.

The final whole-branch review gets a package too: run
`bash scripts/review-package PLAN_FILE MERGE_BASE HEAD` by its absolute path, from the working tree you're executing in (MERGE_BASE = the commit the
branch started from, e.g. `git merge-base <BASE_BRANCH> HEAD`) and include the
printed path in the final review brief, so the final reviewer reads
one file instead of re-deriving the branch diff with git commands. Route the
enabled gate through `requesting-code-review` and the canonical profiles
contract: separate delegated targets use reset-backed panes; selected-profile
self-target `delegate` requires fresh subagents, while other owner-session
modes permit reported self-review and optional subagents. Use
`requesting-code-review`'s
[review-brief.md](../../requesting-code-review/review-brief.md). Point it at
the ledger's deferred-minor and parked lines so it can triage which must be
fixed before merge.

Route finding triage, disagreements, and every line of the review's "Declined to judge" list through `decision-making` (`decision-maker`) as you would a plan conflict — `Final: Ruling: <behavior the reviewer set aside> — <why it stands, or why it is now a finding> — <cost if wrong>` — so nothing the reviewer set aside is dropped silently. One that becomes a finding joins the fix wave below.

If the final whole-branch review returns accepted findings, route ONE fix wave through
`review-fixes` with the complete findings list — not one worker per finding.
Profile self-targets retain their mode; separate targets use their worker route.
Per-finding fixers each rebuild context and re-run suites; a real
session's final-review fix wave cost more than all its tasks combined.
Then run exactly one scoped re-review of the fix wave
(`bash scripts/review-package PLAN_FILE FIX_BASE HEAD` by its absolute path, from the working tree you're executing in,
[re-review-brief.md](../re-review-brief.md)).
Adjudicate any residual findings through `decision-making` (`decision-maker`) as in the task loop's breaker: park with
rulings, or rule on the load-bearing ones and ledger what was decided. Only
the four stop-classes named at the top of this skill stop you here. There is
no second fix wave — residual load-bearing findings surface to your human
partner when finishing-a-development-branch presents the options.

## Finish

Before you delete anything, collect every ledger line containing `Ruling:` —
preflight rulings, parked findings, breaker adjudications, all of them — into
your final report under "Rulings made" (naming the `decision-maker` target and
transport), in the order they were made, each
with what it costs if wrong. The list is exhaustive: if the ledger holds a
ruling, the list holds it. That list is the only place the decisions taken
on your human partner's behalf reach them — they read it and rework whatever
was got wrong. A ruling that dies with the workspace was a decision made in
secret. It goes in the same report that names every assignment the repository
changed and every disabled gate.

List every deferred minor or parked finding in the final report before cleaning
up the workspace. Include the findings in any resulting pull request's
Deferred items section.

When the final whole-branch review is clean and its fixes are merged,
delete this plan's workspace (`rm -rf <workspace>`) — the git history is
the record now. Sibling directories belong to other plans; leave them
alone.

Use `finishing-a-development-branch`.
