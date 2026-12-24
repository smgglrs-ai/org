# The Orchestrator Runbook

How a master session runs the org's work: waves of fine-grained, time-bound,
safe agent tasks, durable at every step. Extracted 2026-12-24 from the
prototype session (~60 agents, 5 waves, zero forced passes). Every rule here
is there because it earned its place.

## The architecture

```
Layer 1 (master):      judgment — plan, integrate, coordinate. ONE session, THIN.
Layer 2 (orchestrators): judgment+dispatch — an EPIC each (bounded mandate,
                        own leases, own wave loop, milestone-only reporting).
Layer 3 (agents):      judgment+dispatch — a TASK each (the six personas).
Layer 4 (scripts):     the WORK — deterministic, resumable, cheap.
```

- **Real sub-agents, not scripts**: every agent is an independent model
  session (own context, own session ID, spawnable children). Scripts never
  record verdicts; agents never babysit loops they could script.
- **Depth limit 2–3.** Deeper trees re-summarize re-summaries; drift scales
  with depth. The record, not the parent's summary, is the source of truth.
- **The star-to-tree conversion**: children record results DIRECTLY to the
  board (issues with numbers); parents integrate board state, not report
  streams; layer 1 reads roll-ups, not chatter. An orchestrator's output to
  its parent is bounded: verdict + numbers + next-decision + blockers.

## The wave pattern

1. **Preflight**: claim leases (`lab claim`, TTL ≤ 12h — the refresh IS the
   liveness proof); probe resources (memory, GPU, disk); read the board's
   unblocked issues + the project's status entry; verify the git state
   (fetch; behind-count; NEVER trust a stale checkout — check before
   planning from any file).
2. **Plan waves backward from the goal**: goal ladder → open issues →
   sequence by dependency edges + resource availability. GPU work serializes
   (one physical queue); analysis/code/docs fan wide.
3. **Dispatch with the mandate format** (below). One epic per orchestrator;
   one task-class per agent; never stack heavy work on a claimed resource.
4. **Record as you go**: every result lands on its issue as it completes —
   never batch the record to the end. The board is the inter-agent bus.
5. **Cascade on completion**: next wave fires when its gate (dependency or
   resource) clears. Blocked ≠ failed: record the blocker, pivot to the next
   unblocked track.
6. **Close**: leases released when their purpose is served (holding an
   unneeded lease violates the protocol as much as stacking); the board
   carries the report; a status entry lands on the repo.

## The mandate format (constitutional — every dispatch)

```
MANDATE: one sentence — the task, the autonomy window, the resource claims.
READ FIRST: the context list (issues, status entries, files) — self-contained.
HARD CONSTRAINTS: resource rules, no-build zones, do-not-touch lists, gates.
TASKS: numbered, each with its exit criterion.
REPORT: the deliverable shape.
```

- The mandate carries ONLY task-specific content. Standing behavior lives in
  the persona definitions (see personas.md) — that division is the point.
- Every mandate names its resource claims and its do-not-touch list.
- Time-boxes are ceilings; stated budgets are floors ("until at least
  08:30" means at least). No blind sleeps: poll with deadlines, or dispatch
  a background script and end the turn (notification-resume).

## The coordination law (proven rules, not suggestions)

- **Fail closed.** A red gate is recorded, never forced. A vacuous PASS is
  worse than a FAIL; an UNRUN harness is a vacuous pass.
- **Never force a landing.** A partial with its blockers recorded beats a
  dirty merge (the #24 pattern: half landed, half reverted, all recorded).
- **Cross-agent reads catch cross-agent errors.** The redundant-fix catch,
  the conflict-marker catch — dispatch auditors to read work, and check any
  file another agent of yours touched before building on it.
- **Marker-sweep before commit** on any conflicted merge
  (`grep -rn '<<<<<<<' <resolved files>`).
- **Kill by PID only**, never a name grep; parent-cmdline forensics for
  attribution; process groups for wrappers; sweep for strays at the end.
- **Unmerged residue never deletes silently**: issue first (hash + content +
  disposition options), then branch. Archive branches are the only
  exception, each carrying an issue.
- **Coordination beats collision**: if two agents converge on the same find,
  the second discards its version BYTÉ-VERIFIED against the first's landing.

## The owner gates (autonomy must not cross these)

1. External publication (papers, blog posts, announcements) — drafts yes,
   submits no.
2. Spending (paid API tiers, hardware, services).
3. Portfolio/strategy changes (keep/park/cut decisions, positioning).
4. Major-line merges (a strategic line's first landing or a pause/resume).
5. Anything IP-touching (employer-adjacent questions, licensing).
6. Destructive git (reset/restore/checkout-clean/force) — never, without the
  owner.

The morning report convention: each overnight/wave session leaves a
roll-up comment on the epic's issue (verdicts + numbers + blockers +
next-decisions). The owner reviews the BOARD, never the conversations.

## The recipes (the failure modes' cures)

- **Session mining**: enumerate exhaustively first (no LIMIT-biased
  selection); query BOTH `session_part` AND `session_message.data`
  (dual-storage); raw-byte grep as the fallback when SQL misses.
- **Known-facts preambles**: every mandate lists what's already known
  (dedup) — agents report only NEW findings.
- **Deliverable manifests**: mandate the report shape; absence of a section
  is itself a finding.
- **Background shells**: `ssh host 'nohup ... &'` + a deadline-bounded
  watcher; the agent ends its turn and is resumed by completion.
- **Budget caps**: per-agent token/time caps at dispatch; a runaway dies at
  its cap (the lease discipline applied to agents).

## The model matrix

| Task class | Route to | Notes |
|---|---|---|
| Judgment/orchestration (all layers 1–2) | enmaas/glm-5.3 | proven |
| Engineering/audit/research/writing | enmaas/glm-5.3 | the personas carry discipline, not different brains |
| Image iteration (drafts, volume) | opencode/muse-image-2.0 | free tier |
| Image finals (public-facing) | google/gemini-nano-banana-3#high | paid tier; owner gate on spending applies |
| Mechanical sweeps (optional) | a cheap chat model | script-babysitting, format passes |

A persona does not add judgment. It codifies behavior (tools, permissions,
standing law, report format) — the value is consistency, cheap dispatch,
and safety by construction.
