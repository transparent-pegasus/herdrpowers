# Batching Same-Shape Work

This reference belongs to `pane-driven-development`. Script paths are relative to the
skill directory (the parent of `references/`), not this directory or the
target repository. Resolve them before invoking a script.

**Batch small same-shape work.** When the plan lists several tasks that are
each a small, independent edit of the same kind — the same one-line fix,
constant change, or field addition repeated across files — do not delegate one
worker per task. Compose ONE brief listing every file and its change, delegate
the whole batch to a single worker, and treat it as one unit the rest of the way:
one review package, one review, one ledger completion line naming every task in
the batch. When a delegated worker writes the tests, it works from that same
batched brief. Reserve one-delegation-per-task for work that needs its own
judgment, its own tests, or its own review surface.
