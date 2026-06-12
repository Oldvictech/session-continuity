# Session Continuity Skills

Three Claude skills for running a long project across many chat sessions without
losing state — built on one principle most handoff tools skip:

> **A report is a claim; the artifact is evidence.**

Most handover approaches compress a conversation into a summary and trust it.
These skills don't trust the handover — they verify it.

## The problem

Long projects outlive single chats. Context windows fill, chats get laggy, and you
start a new session. The usual fix — paste a summary of the old chat — fails in
practice, for reasons that only show up later:

- **Summaries carry unverified claims.** "Phase 3 is complete" may be something the
  old chat *said*, not something that *happened*. We watched a handover carry a
  defect as "open" for a week after it had been fixed — and, worse, carry work as
  "done" that had silently never landed on disk.
- **State scatters and drifts.** The plan lives partly in the summary, partly in old
  messages, partly in files — and the copies disagree.
- **The new chat starts working off stale beliefs**, and you spend a day discovering
  what it got wrong.

These skills came out of a real solo project (a trading system — an environment
where acting on a fabricated "it works" costs money) after repeatedly being burned
by exactly those failures.

## The model

**1. One home per content type.** The plan lives in `ROADMAP.md`. Actions live in
`TASKS.md`. Durable decisions live in one decision home. The handover holds *only*
the session delta plus pointers. If two files hold the same fact, they will
eventually disagree.

**2. A trust ladder.** When sources conflict, authority is:

```
ground truth (disk / real runs)  >  canonical files  >  handover  >  chat memory
```

The new session never acts on a lower tier as if it were a higher one.

**3. VERIFIED vs CLAIM.** Everything load-bearing gets tagged. A claim from
conversation can be carried — but only labeled as unverified, never laundered into
a file as fact.

**4. Decisions are routed, not buried.** Decisions happen in chat; chat is where
state goes to die. On close, each decision is routed by its state: *pending* →
a gate in the roadmap (the next session's "waiting on you" list); *made* → the
decision home, with its rationale, so it isn't re-litigated; *parked* → kept with
an explicit revisit-trigger.

**5. Paired rituals.** `session-close` ends a chat by syncing the canonical files
from verified state and emitting a one-page delta. `session-open` starts the next
chat by reading those files, verifying what it's about to act on, and orienting
the user with a reasoned recommendation. The visualizer keeps the shared roadmap
readable instead of a wall of text.

## The skills

| Skill | Role | Trigger examples |
|---|---|---|
| **session-close** | Outgoing: verify → sync canonical files → route decisions → slim handover | "wrap up", "close this chat", "/close" |
| **session-open** | Incoming: read → verify → orient + recommend → wait | "catch up", "here's the handover", "/open" |
| **roadmap-visualizer** | Always-available: keep ROADMAP.md current and render it as a diagram + status table | "show roadmap", "where are we", "/status" |

They interlock — close regenerates the roadmap, the visualizer renders it, open
reads it — but each works standalone. The visualizer is the easiest entry point;
adopt the discipline incrementally.

## Installation

**Claude.ai (web/desktop):** Settings → Capabilities → enable *Code Execution and
File Creation*. Then Settings → Capabilities → Skills → upload each skill folder
as a ZIP (the ZIP must contain `skill-name/SKILL.md`). Paid plans only.

**Claude Code (CLI):** copy each folder into `.claude/skills/` in your project
(or `~/.claude/skills/` for global use). Same files work in both — the SKILL.md
format is shared.

## Setup for your project

1. Open each SKILL.md and edit the **CONFIGURATION** block: name your canonical
   files and (if you have one) your implementation channel.
2. Create `ROADMAP.md` — or just trigger the visualizer; it builds one from your
   conversation on first run.
3. End your next working session with "wrap up" and start the following one with
   "catch up".

### Two-environment setups (optional but where this shines)

If your project pairs a chat assistant with a separate execution environment
(e.g. Claude web for strategy + Claude Code for implementation), the skills treat
that second environment's disk as ground truth:

- `session-open` drafts a **read-only probe** — a paste-ready block asking the
  other environment to report what is actually on disk — before the session acts
  on anything.
- `session-close` handles **externally-owned files** (files the other environment
  must edit) via precise edit requests: exact FIND/REPLACE text, full-file return,
  verified before the session counts as closed.
- **You are the courier.** Nothing crosses between environments automatically;
  the skills are explicit about what to paste where, in both directions.

With a single environment, skip the probes — the discipline still applies, with
canonical files as your top tier.

## Honest caveats

- **These are opinionated.** They assume canonical files exist and impose a small
  per-session cost (a close ritual, an open ritual). On a high-stakes or
  long-running project that cost buys you state you can trust; for a casual
  project it's overkill. Know which you have.
- **Verification is only as good as your ground truth.** With no second
  environment, "verified" means "consistent with the canonical files" — better
  than trusting chat memory, weaker than a disk check.
- **The model lives in the skills, lightly.** For heavyweight projects, consider
  an operating-model doc the skills can point to; the CONFIGURATION blocks are
  the lightweight version of that.

## License

MIT — see LICENSE.
