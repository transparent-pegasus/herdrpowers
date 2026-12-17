# Roles

herdrpowers routes work by roles, effective targets, and assignment modes. Check `delegation.subagent_same_agent` before selecting panes. Separate targets use reset-backed Herdr panes. With a selected profile, `delegate` to the active owner requires a fresh in-process subagent for work and reviews; other owner-session modes permit inline work/self-review and optional subagents at the owner's judgment. Without a profile, retain legacy independence and fresh-subagent orchestrator-mode reviews. Roles do not reserve panes: any idle matching pane can serve a role after its previous task finishes.

Read the canonical [profiles contract](../skills/orchestration/references/profiles.md) before resolving ownership or routing. The base configuration comes from:

1. **`<repo-root>/.herdrpowers/config.yaml`** — the target repository's own configuration, written by `/init`. Wins key by key. This is where you change who does what and which reviews run.
2. **[`skills/orchestration/roles.yaml`](../skills/orchestration/roles.yaml)** — the pack's shipped defaults, supplying every key the repo file omits.

Both share one schema — a **role list**, a fallback map, and a **role assigned to every delegation task**:

- `roles:` — each role key's value is its binding: one target, `orchestrator`, or a list. New targets use nested settings, e.g. `{codex: {model: GPT-6.2-Sol, effort: max}}`; effort requires model, and `effort: any` lets the active owner pick the effort per task and report it. Bare `orchestrator` dynamically aliases the active owner. Legacy bare kinds remain readable; `agent:`/`agents:` sub-keys, the old `reviewer` key, and non-fallback `kind@model` are migration input normalized with a deprecation notice, and init writes nested targets.
- `fallbacks:` — exact string keys and ordered string substitutes (`kind` or `kind@model`), without effort constraints.
- `delegation:` — defaults applying to every task: `pane_scope`, `execution`, `subagent_same_agent`, and `subagent_fallback` (see [Delegation Scope and Execution Strategy](#delegation-scope-and-execution-strategy)).
- `assignments:` — every delegation task, each with the role that performs it and where it runs.
- `profile` — optional composition name; missing/null/literal `none` selects none.
- `allow_agent_lifecycle` — separate top-level strict boolean, false by default.
- `reviewer_usage_limit` — top-level `wait` or `skip`, config-only: what a review gate does when a reviewer hits a usage limit and no substitute can review (see [Exhaustion and Fallback](#exhaustion-and-fallback)).

Customize the repo file, not `roles.yaml` — plugin installs are read-only, and editing a checked-in copy makes the pack diff-dirty against upstream. The skills speak in role and task names, never in tool names.

## Profile Overrides and Ownership

After merging repo config over shipped roles, overlay only keys present in the
selected `.herdrpowers/profiles/<name>.yaml`, repo-local first and shipped only
if absent locally. Invalid names, files, or targets are explicit errors. Profiles
allow top-level `orchestrator`, `roles`, `fallbacks`, `delegation`, and
`assignments`: `orchestrator` first, then `roles`, then the maps. `roles` uses the config form; its custom keys add
roles, while unknown top-level keys are errors. Omitted roles keep resolved bindings. Planning-design/decision-maker/coder/generalist `orchestrator`, `null`, `[]`, or `none` binds to the
owner (solo coder); owner reviewers
(`[orchestrator]`, `[]`, null, `none`) select the owner without disabling a gate. Lists replace.
Merge profile `fallbacks`, `delegation`, and `assignments` per key, including
each task's fields; omitted keys retain config/default values. Empty maps
change nothing; fallback lists replace, including `[]`. Role bindings alone
leave modes and gates intact; explicit assignment fields can override them.
Preserve custom roles and omitted bindings. A profile may write `any` for `orchestrator` or a
one-target role; the task fills it, as in `solo Opus 5.5 max` or
`neon-fable coder: codex`, and parts left out stay open.

A mismatched reception pane always asks **unused or relay** before owner handoff
or startup, even if a matching owner exists. The explicit handoff transfers
orchestration authority (and owner-bound decision authority when
`decision-maker` resolves to `orchestrator`; otherwise judgment calls follow
`decision-making`), user instruction, paths, and frozen settings; workers never
re-delegate, while the newly selected owner may orchestrate. A relay only relays.

`allow_agent_lifecycle` works at runtime through
`using-herdr-sibling-panes/scripts/agent-lifecycle.sh`, which refuses every
start and stop unless the resolved value is the literal `true`. False forbids
start/exit/restart, including recovery and fallback. With true, the active
owner starts each resolved pane target that has no live in-scope match — the
selected one before any fallback substitute — in an available shell pane,
verifies its live model/effort, and ends the idle agents this task started
before the final report. It grants process management, not topology changes,
interruption of working agents, or answers to startup dialogs. The permission
is configuration only; a profile, by contrast, may also be named in the task
to select that run's composition. A `claude` target needs a statusLine that
prints its model and effort: see the
[lifecycle reference](../skills/using-herdr-sibling-panes/references/agent-lifecycle.md).

## Delegation Tasks

`assignments:` supplies `role`, `mode`, and (for reviews) `enabled`. `delegate`
uses a fresh reset-backed worker for separate targets; profile self-targets
require fresh subagents. `orchestrator` uses the active owner; selected-profile
reviews permit same-session self-review or an optional subagent, while
no-profile reviews require a fresh subagent. `implementer` continues in the
session owning the task. Apply gate enablement first, then target and mode.

**The YAML is the source of truth for who does what.** These tables say what each task covers; for the shipped role and mode, read [`roles.yaml`](../skills/orchestration/roles.yaml) — it changes across releases, and no prose copy of it is authoritative.

Work tasks — these always happen; the assignment decides who and where:

| Task | Covers |
|---|---|
| `plan-and-design` | Brainstorming, design docs, implementation plans |
| `decision-making` | Plan resolution, review-finding acceptance and disagreements, mid-execution rulings and breaker adjudication, final synthesis decisions |
| `complex-coding` | Implementation over the complex-coding boundary |
| `simple-coding` | Localized, pattern-following edits under that boundary |
| `chores` | Lookups, file moves, log gathering, mechanical edits, lint/format runs |
| `test-authoring` | A task's tests for the implementation round |
| `fix-round-test-authoring` | The covering tests for one fix round |
| `review-fixes` | Fixing review findings |
| `verification` | Running the repo's baseline and supplemental verification commands |

Review tasks — same knobs plus `enabled`, which removes the gate:

| Task | Runs in | Off means |
|---|---|---|
| `plan-review` | `/plan`, `/full_cycle`, and `brainstorming`'s builder check on a project's full design | Plans reach the user for approval unreviewed, and a project's full design reaches them without a builder check |
| `documentation-impact-review` | `/execute`, `/execute_parallel`, `/full_cycle`, `/quick` | No pre-implementation sweep for non-code files |
| `task-review` | `pane-driven-development` | A task completes on the implementing pane's own report |
| `fix-round-re-review` | the fix loop | Fix rounds close on the fixing pane's word; the five-round cap still applies |
| `final-branch-review` | `/execute`, `/execute_parallel`, `/full_cycle`, `/quick` | The branch reaches the integration decision unreviewed |

Work tasks are never disabled — `mode: orchestrator` is how one stops being delegated. A repo may also define a role beyond the shipped five and assign tasks to it.

One workflow overrides this column: `/strict_full_cycle` ignores `enabled` and runs every gate above, naming each one it forced on in its report. It changes nothing else — no `role`, no `mode`, no invariant — and never writes the configuration file.

### One delegation per listed agent type

A role bound to a list runs **one delegation per entry**; a single target runs one. A one-entry list is deliberate; a config empty role list disables its tasks unless a present profile role key overrides it. Explicit empty profile reviewers instead select the owner, and an enabled delegated review still requires a fresh subagent.

Concrete list targets need different kinds or distinct pinned models of one kind (case-insensitive, neither containing the other); effort alone is not another independent slot. Run available slots, wait for busy matching agents, and name reduced sets; unavailable slots take the subagent fallback. With no reviewer left at all, the gate holds — nothing that depends on it is integrated — and resumes when a reviewer returns; the owner's own review never stands in. Missing mandatory self-target subagent capability is inability, never inline substitution or a passed review.

### What no assignment changes

- **Separate delegated review independence comes from reset, not pane ID.** The implementing pane may review after reset. Profile owner-session self-review is the scoped alternative and is reported as self-review; no-profile independence remains unchanged.
- **Concrete list slots require distinct kinds or pinned models.**
- **Concrete workers and no-profile `review-fixes` keep rounds 4-5 escalation.** Profile self-targets retain their resolved mode, including mandatory fresh subagents for `delegate`; the five-round cap stays fixed.
- **The report names the test writer and transport**, whatever test-authoring assignments resolve to. Disabled gates remain off (except strict mode's enabled-only override).

**Every assignment the repo config or profile changed away from the shipped default, and every disabled review, is named in the final report**, alongside any role that fell back, any subagent fallback, and any review that degraded for lack of panes — so nobody later mistakes an unreviewed branch for a reviewed one. Configuration is input: it is read once before the first delegation and never written from inside a run.

## Delegation Scope and Execution Strategy

Start with shipped `delegation:` defaults, apply repository settings, then override only the keys present in the selected profile.

**`pane_scope`** — which panes may receive a delegation at all, relative to the orchestrator pane:

| value | eligible panes |
|---|---|
| `tab` | only panes in the orchestrator's own tab — the shipped default |
| `workspace` | any pane in the orchestrator's workspace, in any tab |
| `session` | every agent pane herdr reports |

Cross-tab delegation is off by default because a tab is how a herdr user separates projects. Every pane reports its own `cwd`, and a pane one tab over is usually in a different repository with its own user mid-task — and every delegation resets the target session, so that work would be gone. An out-of-scope pane is not a candidate, not a fallback target, and not counted when deciding whether an agent type is available; a type with no in-scope pane is *unavailable*, which degrades the run and is named in the report.

**`execution`** — what `/full_cycle` and `/strict_full_cycle` attempt for implementation: `parallel` (the shipped default) extracts the plan's independent tracks and runs them concurrently in per-track worktrees off a coordination branch, per `/execute_parallel`; `serial` runs tasks one at a time, per `/execute`. It sets what is attempted, not what is forced — a plan with one track, or a session with capacity for only one writer, still runs serially, and the report says how much parallelism was actually achieved. `/execute` and `/execute_parallel` are explicit user choices and ignore the key.

Under `parallel`, plans are written for it: `writing-plans` emits a `## Tracks` table with each track's goal, tasks, owned files, and dependencies, and tags every task with its track. Execution validates and runs that partition instead of re-deriving one from a document that never had ownership boundaries in mind. A single-track plan is a valid answer, stated as one `main` track with the reason the work does not partition.

**`subagent_same_agent`** (strict boolean, shipped as `false`) selects the transport for enabled `delegate` assignments. Set it in repository config or override it in a profile. A profile can explicitly turn it off again. For example, this profile uses an Astra subagent for coding under a Sol owner when the coding assignment delegates.

```yaml
orchestrator: {codex: {model: GPT-6.2-Sol}}
roles:
  coder: {codex: {model: GPT-6.2-Astra, effort: high}}
delegation:
  subagent_same_agent: true
```

Compare each valid role entry's explicit agent kind with the active owner's kind after handoff and task fills. For a match, use a fresh native subagent before looking for a pane. Preserve each entry's model and effort. If the runtime cannot honor them, report why and use the normal pane route. Other kinds and entries without a kind also use normal routing. This setting leaves owner aliases, assignment modes, gates and list independence intact. See [same-agent subagents](../skills/orchestration/references/routing.md#same-agent-subagents).

**`subagent_fallback`** — what happens when a separate target is *unavailable*: no live in-scope agent matches it, lifecycle permission started none, and its fallback lookup left no usable substitute. `true` (the shipped default) runs the delegation in a fresh in-process subagent of the active owner's own agent kind, with the same self-contained brief and no re-delegation; it carries none of the target's kind, model, or effort, and the report names it with those lost constraints. One subagent covers all unavailable slots of one review. An explicit empty fallback list rules out pane substitutes only. `false` degrades without a subagent: safe work runs in the owner, and a review gate with no reviewer left holds. Exhausted targets — usage limits, two markerless delegations — keep their fallback and `reviewer_usage_limit` rules, and owner selection never uses this step.

## The Roles

### Orchestrator

Top-level `orchestrator` identifies the active owner (the conductor). Without a profile, the reception pane owns the task. A selected profile may name a verified different owner through the explicit handoff above. The active owner coordinates delegation, worktrees, ledger bookkeeping, and mechanical branch integration, and acts as `decision-maker` only when `decision-maker` resolves to `orchestrator`; a relay retains no routing or decision authority. Ordinary workers execute delegated instructions directly and never re-delegate.

### Planning-Design

Handles brainstorming, design documents, and implementation plans through the resolved `plan-and-design` assignment.

### Decision-Maker

Handles judgment calls across the cycle through the resolved `decision-making` assignment: plan resolution and finding disposition, reviewer disagreement adjudication, mid-execution plan/conflict rulings and five-round breaker adjudication, and final integration synthesis decisions. Its judgment is final: reviewers advise, the `decision-maker` decides. By default (`decision-maker: orchestrator`, `mode: orchestrator`), the active owner decides directly; compositions such as `neon-fable` bind `decision-maker` to another model (`assignments.decision-making.mode: delegate`) so an executing orchestrator routes judgment calls there instead of deciding itself.

### Reviewers

Reviews plans, designs, and code where assigned. A list binding supplies one review per entry with the same self-contained request. Separate delegated reviewers share no draft opinion. A profile may instead select the owner, whose mode decides fresh-subagent review versus permitted self-review. The active owner collects and compares findings, and routes disagreements and finding acceptance through `decision-making` (`decision-maker`).

If fallback duplicates a concrete slot's kind/model, leave that slot unavailable and report fewer reviews. Different effort on the same model does not create another independent review.

### Coder

The role for heavier implementation judgment. Actual tasks and modes come from the resolved assignments, not this description. The orchestration skill defines the complex/simple coding boundary. Explicit empty profile coder selects the active owner. A concrete coder follows `delegation.subagent_same_agent` before pane selection.

Test authoring is its own task (`test-authoring`, and `fix-round-test-authoring` for a fix round), so whether a Coder pane writes tests for code it also wrote, or a second Coder pane writes them blind, is a `mode` — see "Where Independence Comes From" below.

### Generalist

Everything else: simple coding that follows an existing pattern, search, file inspection, running tests and lint, formatting, and other mechanical or routine operations.

## Where Independence Comes From

Separate delegated work gets independence from **fresh sessions**:

- Every reset-backed delegation clears the target session, so a reviewing agent never sees the implementing session's reasoning.
- The same physical pane may take that review after a reset. Routing follows the resolved assignment and role binding only; there is no prefer-different-type heuristic.
- RED evidence is a report artifact: the failing run before the code exists, quoted, with the reason the failure was expected. Missing or reconstructed RED evidence is a finding.

Test independence is a `mode`, and each setting pays for it differently:

- **`test-authoring: {mode: delegate}`** — a fresh worker (reset-backed pane or fresh subagent per the resolved route) gets requirements alone in its own BASE worktree, without implementation. It reports expected RED; merged tests produce GREEN.
- **`test-authoring: {mode: implementer}`** — the implementing session owns RED-GREEN-REFACTOR. Enabled reviewers audit that test code; report whether that was independent or permitted profile self-review. This mode does not revive a disabled gate.
- **`fix-round-test-authoring`** answers the same question for a fix round. Delegated tests use a fresh author with findings rather than the fix diff, at FIX_BASE. Keep the separate-pane ownership restrictions on the legacy path.

Whichever runs, the report names the writer and transport. Profile self-review allowances do not relax fresh-sample requirements for skill-authorship testing.

## Exhaustion and Fallback

An agent target is exhausted when its output reports a usage limit, or two delegations to different idle panes of that target return no marker and no work. Exhaustion of one constrained model does not exhaust other models of its kind.

For a nested target, look up the exact `kind@model` fallback key using its preserved spelling; only an absent key permits bare-kind lookup. A matched `[]` is authoritative. Substitutes keep string syntax and have no effort constraint: discard primary effort and report that loss. No fuzzy aliases or list concatenation. Re-submit the same self-contained task to the first usable substitute.

The subagent fallback covers unavailable targets, not exhausted ones. Without a profile, safe inline degradation remains available for work. With a profile, a fallback to the owner obeys its mode: `delegate` requires a fresh subagent. Report unavailable mandatory capability instead of claiming inline delegation. Lifecycle permission still applies during fallback: with it, a target that is unavailable but not exhausted is started before its substitutes.

A reviewer exhausted by a usage limit, with no substitute that can review, follows `reviewer_usage_limit`. `wait` holds the gate until the limit resets, then finishes that review. `skip` passes the gate on the remaining reviewers and reports the skipped one; with none left, it holds the gate like `wait`. The owner's own review never stands in. Claude Code keeps a limited request and resumes it by itself; Codex drops it, so the same brief is resubmitted after the reset time the pane shows.

**Separate-target escalation selects a different eligible live target**, rather than changing an existing agent's model/effort. Apply it for lack-of-reasoning BLOCKED reports and rounds 4-5; profile self-target fixes retain their mode. Record the swap and lost constraints. All requested model/effort constraints need live footer evidence before keys and after reset; unknown effort fails closed. Cursor's effort is the label its footer appends to the model name (`Grok 4.7 256K Extra High`), and `effort: any` verifies only the model.

## Delegating

| Platform | How |
|---|---|
| Matching kind with `subagent_same_agent: true` | Fresh subagent per delegated entry with the role's model and effort, before pane lookup. |
| Pane target inside herdr (`HERDR_ENV=1`) | `using-herdr-sibling-panes` → `scripts/composer-submit.sh`, then wait for the completion marker with `herdr pane wait-output`. |
| Profile self-target `delegate` | Fresh in-process subagent with the same self-contained brief and no re-delegation; missing capability is inability. |
| Profile owner-session modes | Inline/self-review permitted, optional subagent at active-owner judgment; report actual transport and independence. |
| Unavailable separate target, `subagent_fallback: true` | Fresh in-process subagent of the active owner's own kind with the same brief and no re-delegation; report the lost kind/model/effort. |
| Outside herdr | Herdr transport unavailable: unavailable targets take the subagent fallback while it is enabled; otherwise legacy no-profile work may degrade inline. Selected-profile modes remain binding. |

Before an agent CLI is used as a delegation target for the first time — and again after that CLI is upgraded — run `bash skills/using-herdr-sibling-panes/scripts/probe-composer.sh "$PANE"` against one idle pane of that type. Composer key bindings differ per CLI and change across releases; any `FAIL` means that agent type is not delegatable yet.

Skills that wrap delegation:

- `orchestration` — routing, the complex-coding boundary, the plan review gate, fallbacks
- `using-herdr-sibling-panes` — the transport: composer-safe submission, markers, failure handling
- `pane-driven-development` — the per-task loop over panes
- `requesting-code-review` + `receiving-code-review` — the review request and how to process its findings
