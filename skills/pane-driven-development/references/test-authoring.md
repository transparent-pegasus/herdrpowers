# Independent Test Authoring

This reference belongs to `pane-driven-development`. Script paths are relative to the
skill directory (the parent of `references/`), not this directory or the
target repository. Resolve them before invoking a script.

#### Parallel test authoring

When `test-authoring` resolves to `mode: delegate`, the task's tests come from
a fresh worker that never sees the implementation: a reset-backed pane for
a separate target or a fresh subagent per the resolved route. A selected-profile
self-target always requires a fresh subagent. Missing subagent capability cannot become inline test authoring.
Delegate it per
`task-N-tests.md`, from the same requirements file, at the same time as the
implementer.

- **Its own worktree, detached at BASE.** One writer per working tree still
  binds, so the test author does not share the task worktree:
  resolve and verify `LOCATION` using `using-git-worktrees`' Shared Directory
  Selection and Safety Verification, then ensure that parent exists. Choose a
  unique child path, for example `mktemp -d "$LOCATION/tests-task-N-XXXXXX"`,
  and run `git worktree add --detach <test-worktree-path> BASE`. A unique path
  avoids collisions across plans and parallel tracks. Detached, not
  `-b`: a named branch outlives `git worktree remove`, and a fixed name would
  then collide with the next fix round, a parallel track at the same task
  number, and the next plan. Starting at BASE is also where its RED comes
  from — the implementation does not exist there, so the new tests fail for
  the stated reason with no stashing or checkout games.
- **Its scope is `<TEST_FILE_LOCATIONS>` only.** It writes tests, runs
  `<TARGETED_TEST_COMMAND>`, quotes the failing output as RED evidence, and
  commits in its own worktree. It never writes production code, and it is
  never shown the implementation. Its report goes to
  `task-N-tests-report.md` — a separate file from the implementer's, because
  the workers may write concurrently. Every worker executes directly and
  never re-delegates, including subagents.
- **The brief must pin the interface.** Both workers use the same brief, so
  exact names, signatures, and values have to be in it; if they are not, the
  tests fail on cosmetics rather than behavior. Pin them before delegating —
  and if the task genuinely cannot pin its interface up front, delegate the
  test author *after* the implementer reports, handing it the resulting
  interface, never the diff. Same requirements, same detached worktree at
  BASE, same RED; only the timing changes.
- **Merge, then run — this step produces the task's GREEN evidence.** When both
  workers report DONE, cherry-pick the test commit (the SHA the test author
  reported) into the task worktree and run `<TARGETED_TEST_COMMAND>` yourself.
  Append the result to the implementer's report file under a `Merged test run`
  heading — the command, its output, and the test author's transport and commit —
  so the report the reviewers read carries RED (from the test author) and GREEN
  (from this run) even though no single worker produced both. A task whose merged
  run fails has findings, not GREEN: they enter §4's fix loop like any other.
  Remove the test worktree once the commit is in
  (`git worktree remove <path>`).
- A cherry-pick conflict means both workers edited the same test file. Resolve it
  in favor of the test author's assertions, or re-delegate serialized as above.

When `test-authoring` resolves to `mode: implementer`, skip all of this: the
implementer's contract carries RED-GREEN-REFACTOR and its report carries both
RED and GREEN. A selected-profile owner-session route also follows TDD here;
an optional subagent does not remove test ownership. Either way, your final
report names the test writer and transport.
