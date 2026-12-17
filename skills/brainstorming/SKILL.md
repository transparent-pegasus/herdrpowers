---
name: brainstorming
description: "You MUST use this before any creative work - creating features, building components, adding functionality, modifying behavior, or planning anything new, in software or out of it (a talk, a business, a renovation)."
---

# Brainstorming

**Placeholder resolution:** `<KEY>` placeholders in this file (such as `<DESIGN_DOC_PATH_PATTERN>` or `<REPORT_DIRECTORY>`) resolve from the `Herdrpowers Configuration` section of the repository's `CLAUDE.md` / `AGENTS.md`. If that section is missing, initialize it with the pack's init workflow (`/herdrpowers:init` on Claude Code plugin installs; `commands/init.md` otherwise).

You are very good at building. You build what you believe the user
wants, and that belief is usually thinner than it feels. This skill is
for finding out what they actually want, and why, before anything gets
built.

People often haven't finished working out what they want. Good questions
help them think it through. When you understand the why, you make the
hundred decisions they never mention the way they would have made them.

> [!IMPORTANT]
> **Git Management:** Design documents and implementation plans are for coordination only and must NOT be committed to the repository. Do not commit these files at any stage of the process.

## First: What Do You Actually Know?

Before you reply, ask yourself: what do I know about what they want, and
why?

- **The request already authorizes the exact change** ("make the icon
  cornflower blue"). Carry it out and report the result.
- **A new, standalone tool fits in one file and any missing detail has an
  obvious default.** Build it and report the defaults you chose.
- **The whole small fix fits in a message.** Show every proposed edit,
  explain the approach, and get approval of the edits. Implement them with
  tests first where there is behavior to test. This path needs neither a
  design document nor a separate plan.
- **Something non-trivial is missing.** Start the conversation.

An explicitly selected workflow keeps its routing and gates. `/quick`
uses the two exceptions at its brainstorming step, then proceeds through
its remaining steps. A workflow that expressly requires a design or plan
still produces that artifact.

For work that needs this conversation, before implementing you must, in order:

1. Lay out the approaches in a message of their own, and have the
   user pick one (see Lay out the approaches).
2. Write the design doc, short or full (see Size the Work).
3. Get their approval of that doc.
4. Invoke the writing-plans skill, unless the user explicitly chose
   `/quick`, which continues with its workspace-isolation step after approval.

If nothing is open when you write your first message and there's one
sensible way, steps 1 to 3 happen in that message (see Your First
Message).

Two things aren't implementing: a spike they said yes to (see Spike to
feel things out), and doing what they asked once they've opted out of
the questions.

## Look Before You Ask

In an existing project, or when they've given you context (a spec, a plan,
a handoff, files they pointed at, earlier conversation), dig in before your
first message. Read what they referred to and the code or material it
connects to, and keep reading until you can explain how the relevant
parts work today and what this change would touch. Never ask what the
project or their context already answers, or reopen what they've
already decided. In a codebase, start with
codegraph search when available; otherwise use normal repo search and file
reads. Do not block on codegraph.

## Your First Message

Move the work forward, with one of these:

- **They've already said what they want** (a spec, a plan, a detailed
  request): aim for about 200 words for the whole message. Echo their
  request back in your own words, so they can see whether you've got its
  shape: what they want, who it's for, and why, as far as they've said.
  Add what you found that bears on it: how the relevant parts work today
  and what the change would touch. If you found something they may not
  have considered that would change what they're asking for or how it
  has to be built, like a constraint, a conflict, or a cheaper path, say
  so plainly. How to build it comes later, once you understand what they
  want (see Lay out the approaches). End with one line inviting
  corrections. When the request or project makes their reason clear,
  state what you think it is and let them correct you. Ask one open
  question in their terms when the reason remains unclear. Then ask only
  about an open decision that would change what gets built. When its
  choices can be named, sketch each concretely, with what it trades off
  and which you'd pick. If nothing like that is open, there's one
  sensible way: end with the short design itself (the approach, a line on
  why the others don't fit, and the design in a few lines) and ask them
  to approve it. Their approval covers the approach and the design: write
  the short design doc as approved and go on to step 4.
  Specs are often incomplete, so confirm before you build on one.
- **They haven't:** use the project context to turn a loose request into
  specific decisions. Ask only for the one or two facts the user has and
  the design depends on. Say why you're asking:
  what the answer would change about what you build. For "a website for
  my bakery": "If it's mostly for people deciding whether to stop by,
  I'd lead with hours and what's in the case today; taking orders is a
  different site. What do you want someone to do when they land on it?"

How the message ends depends on whether their message asked for
brainstorming:

- **They asked for it** (by name, by invoking it, or by asking for a
  design discussion): end there. They want this conversation.
- **They didn't:** after the question, offer the concrete design you
  would build and ask whether they want to take it as a whole. Describe
  what they would see and do and the rules that matter in up to 300 words.
  If they approve, record that design and continue with the applicable
  workflow. If they ask you to skip the questions, state significant
  implementation choices and proceed through that workflow.

That's the whole message.

## The Conversation

Ask a question only when the answer would change what gets built and
neither the request nor the project answers it. Otherwise, state your
call and your reason as a proposal they can correct, and move the work
forward. Process steps are always your calls: writing things up, where
files go, looking further, how to show something. Do them and say so.
Ask one at a time. Use plain language, pitched just a little above where
the user is. Match their vocabulary; never use process jargon.
You never need to quote this skill to the user.

Be clear and concise. Lead with what matters. Avoid jargon. When you
report what you found, give them the most important findings and offer
the rest.

**Get them describing.** Until you know why they want it, ask open
questions, with no example answers attached. Their own words carry
intent that your options can't. Once you know why, when a decision has
choices you can name, sketch each concretely, with what it trades off
and which you'd pick. When they say "just guess" or "what do you think?",
propose something concrete.

**How it gets made.** Every project rests on choices about medium, tools,
materials, and resources: the platform, programming language, and
libraries for an app; the medium for a piece of art. Read from how they
talk which of those choices they want to make. Someone who raises the how
or asks about trade-offs wants the options with your pick. Someone who
talks about outcomes is handing you the how: make those calls and state
each in a line. When there's existing work, build on what it already
uses. Any choice you make goes in the design as your call, never as
something they agreed to.

**Ground to cover.** This is territory, not a script. Never read these
out as questions:

- what kind of thing this is, and what makes it special
- why now, and what success looks like to them
- goals, non-goals, and anti-goals (what would make this a failure even
  if it technically works)
- prior art: what they've seen elsewhere, loved or hated
- current state: what exists now, what they've tried
- the details they care about

**Make every question specific** to their project and what they've told
you. Ask Socratically, the way a sharp colleague would: build each
question on their last answer or on something you found, so it helps
them think through a consequence or a case they may have missed
("Voting closes before the meeting, and two members joined this month.
Does someone who joins mid-round get a vote?"). When the reason isn't
already plain, say what you're hoping to learn or what the answer would
change. A proposal they can correct, plus your reason for it, often
beats a question.

**Do recon.** Once you have a bit of grounding and looking further
would help, go look: deeper into their codebase or project, their own
files and data, or the web. Say what you looked for and what you found.

**Lay out the approaches.** Once you understand what they want, and
before you write anything up, put the ways of building it in a message
of its own. Come up with several real alternatives and drop the weak
ones, including any that work against why they want it and any the
existing work rules out. Sketch the two or three that remain concretely
enough to picture, grounded in what the project actually does, with what
each trades off. Recommend one and say why, then ask which way they want
to go; if they've handed you the how, say you'll go with your pick
instead. When there's genuinely one sensible way, say so in that
message and explain why the others don't fit; the design comes in the
next one. This is for how it gets built; for what they want, get them
describing first.

**Show, don't tell.** Whenever seeing would help more than reading,
sketch it in text: a few lines of what they'd see. Offer the visual
companion (below) when the look itself is theirs to decide:

- something they'll look at: a screen, a page, a printout, a sign
- a layout or arrangement: of a screen, a room, a schedule
- a flow or a sequence of steps
- options that would look different from each other
- a structure that's easier to see than read: a diagram, a timeline, a map

Once they've accepted, use it for mockups to react to, side-by-side
options, and throwaway prototypes they can click.

**Spike to feel things out.** Agentic work is waterfall, but very, very
fast. A quick throwaway build is often the cheapest way to learn what
they want or whether something works. Offer one when it would help.
When they just want to spike, get out of the way. Spikes get no tests
or minimal ones, aren't bulletproof, and skip the plan, implementation,
and review process. Bring what the spike taught you back into the
conversation.

## Play It Back

Play back as you go. As soon as you understand one part well enough to
describe it (what it's for and who it serves, say, or how one piece
behaves), describe that part back in about 200-300 words, then return to
questions about the next part. Playback and questions alternate through
the whole conversation; the last chunk covers whatever is left.

Only what they said goes in as theirs. Anything you filled in goes in
as your proposal, with your reason. End each chunk by asking what's wrong
or missing.

Before you send a chunk, check it: does it describe something they'll
look at, like a page, a screen, a schedule, or a printout? If so, put a
text sketch next to the description. If the look itself is theirs to
decide and they haven't seen the visual companion offer yet, send the
offer instead (its own message, below) and hold the chunk for the next
message. Once they've accepted, put a mockup next to the description.

## Size the Work

Once you understand what they want and they've picked an approach, say
how big the work is in plain words. They can override it.

| Size | The design doc |
|------|----------------|
| A fix shown in full | The approved edits serve as the design |
| A standalone one-file tool with obvious defaults | No design document |
| A small change | a short one: what you already covered together, written down |
| A project | the full written design (below) |

Short or full, the design doc has an **Approaches** part: the two or
three ways you considered building it, what each trades off, which one
they picked, and why. They pick in the conversation, before you write
the doc.

The calling workflow keeps its own steps: a task routed by `orchestration`
stays routed. `/quick` omits the separate plan and its review. Use its
brainstorming exceptions when eligible. Offer `/full_cycle` for a project.

If it grows mid-task, stop, say so, and step up a size.

If this is really several independent projects, say so, agree on an
order, and brainstorm them one at a time.

## The Written Design

Write a plain document a talented builder in the domain could plan
from without going back to the user. Cover:

- intent and the why
- goals, non-goals, anti-goals
- constraints
- approaches (above)
- the parts of the how they decided, as they decided them
- what's left to the builder

For a small change, the short design covers the same points in a line
or two each and goes straight to the user, without the
builder check.

**Where it goes:** in a software repo, `<DESIGN_DOC_PATH_PATTERN>`, not
committed (see Git Management above). Otherwise, pick a sensible place
and say where. The user's preferences override both.

**Builder check** (for a project): a reader plays the person who'll build from the
document and lists what they'd still need to ask. It is the
`plan-review` gate: resolve that gate's `role`, `mode`, and `enabled`
through `orchestration` and its [profiles contract](../orchestration/references/profiles.md).
Apply `delegation.subagent_same_agent` to each delegated reader first.
Separate delegated readers use reset-backed panes, one per effective list
entry. With a selected profile, delegated owner targets require fresh
subagents even with empty reviewers; other owner-session modes permit
reported self-review and optional subagents. Without a profile, preserve
legacy independence, including fresh-subagent orchestrator-mode reviews. Give every
reader [builder-check-brief.md](builder-check-brief.md). When the gate is
enabled, tell the user how its resolved reader route will run and that you
may come back once with a few questions. Don't hand over the document
until every check is back. Merge what the readers ask (the same question
from two readers is one question), then sort it into three piles:

- **Answered already** by the conversation or the project: put the answer
  in the document.
- **Minor:** a sensible builder could settle it without changing what gets
  built. Settle it yourself and mark it in the document as your call.
- **Theirs:** only the user can answer it, and the answer changes what
  gets built.

Bring the "theirs" pile in one message, most important first. Update the
document with their answers, then hand it over with a short list of the
calls you made so they can check those while reading. That's the only
round of questions the check produces.

When a separate reader has no available pane — `HERDR_ENV` unset, or no
in-scope pane of the role or its fallbacks — the check takes `orchestration`'s
subagent fallback while `delegation.subagent_fallback` is true. With no reader
left at all, the gate holds: do not read it as the builder yourself; tell the
user the check could not run and let them decide, as `orchestration` has the
plan review do. A mandatory subagent you cannot spawn
means the check is unavailable: report that instead of reading it inline or
claiming the gate passed. Profile owner-session self-review is a permitted
route, not unavailable delegation. When the gate is disabled, skip the check and tell
the user the document reaches them unchecked; a disabled gate is never
replaced by your own read.

<HARD-GATE>
Wait for the user's approval of the short design for a small change, the
full design for a project, or the exact edits for a proposed fix shown in
full. An exact change already authorized by the request and a standalone
one-file tool with obvious defaults need no separate design approval.
Both still follow the calling workflow's gates.
Building includes writing product code, scaffolding, installing
dependencies, creating projects, and invoking an implementation skill.
Reading and exploring are fine.

An explicit opt-out ends this design gate. A spike they said yes to may be built; it
stays labeled throwaway, and keeping what it produced is a new request
that comes back through this gate.

After a design document is approved, invoke writing-plans when the
workflow calls for a plan. If the user chose `/quick`, continue to workspace
isolation. For an eligible exception outside an explicit workflow, continue
without writing-plans.
</HARD-GATE>

## Red Flags

| Thought | Reality |
|---------|---------|
| "I'll offer a menu of what they might want" | Options steer. Ask them to describe it first. |
| "I'll fill in sensible defaults" | Good. Say them out loud. A default they never heard is one they couldn't reject. |
| "I've answered their questions, so I'll write the doc" | Lay out the approaches first, in a message of their own (or, when nothing was open from the start, in your first message's short design). |
| "I should explain the process first" | Ask your question. The process shows itself. |
| "They said 'sounds good' to the idea" | Approval covers what you showed them. A design doc you haven't written isn't approved. |
| "The spike works, I'll keep building on it" | Keeping it is a new request. Back through the gate. |

## Visual Companion

A browser tab for showing mockups, diagrams, and prototypes. It's a
tool, not a mode: accepting it doesn't send every question to the
browser.

**Offer it just-in-time.** Offer it the first time one of the moments
above comes up, never upfront. The offer is its own message with nothing
else in it:

> "This might be easier if I show you. Want me to open a browser tab with some mockups?"

If they decline, stay in text and don't offer again unless they raise it.

**Per question, ask: would they understand this better by seeing it?**
Mockups, layouts, diagrams, and side-by-side designs go in the browser.
Requirements, scope, tradeoffs, and conceptual choices stay in text. A
question about a UI topic isn't automatically a visual question.

If they accept, read `visual-companion.md` in this directory before
starting the server.
