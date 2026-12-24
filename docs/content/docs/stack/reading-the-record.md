+++
title = "Reading the Record"
description = "How to find out what is actually true: the division of truth across AGENTS.md, roadmap, issues, docs/status, and history."
weight = 30
template = "docs/page.html"

[extra]
toc = true
+++

The org keeps a *record*, not a wiki. Every repo divides its truth the same
way, and knowing which register answers which question is the difference
between a productive first hour and a misleading one.

## The division of truth

| Register | What it holds | Grammar |
|---|---|---|
| `AGENTS.md` (org + each repo) | **Policy** — the rules a session must follow: lab topology, resource protocol, conventions, the verification tiering | Prescriptive. "Always", "never" |
| `roadmap/` (org repo) | **Direction** — the goal ladder, the epics, the research spikes | Goals, each with falsifiable criteria |
| GitHub issues (org [board](https://github.com/orgs/smgglrs-ai/projects/2)) | **The work index** — what's queued, in flight, blocked, done | Atomic, linkable, assignable |
| `docs/status/current.md` (each repo) | **The session narrative** — what actually happened, with measurements, gates, and honest negatives | Past tense, cites evidence |
| `docs/history/` | **The archive** — completed work, moved out of the way of the current page | Fossil record |
| `publications/` (org repo) | **Claims with artifacts** — every publication is reproducible: artifacts, seeds, gates included | External-facing |

## The two grammars: status vs goals

The record's most load-bearing rule: **status claims and goals never borrow
each other's grammar.**

A *status claim* asserts present fact and cites its verification: "ppl gate
PASS at 0.9974x, 32 chunks, 0 NaN" — checkable, dated, anchored. If the
citation is missing, the claim is unfinished, not false; ask for the gate.

A *goal* asserts intent and carries its falsifiable criteria plus the
current distance: "aims to be a verified-native alternative to llama.cpp /
vllm; today: llama.cpp-class single-tenant performance on Llama-3.1-8B."
Aspiration is not a defect — *unmarked* aspiration is. When you read "is",
verify. When you read "aims to be", don't grade it against today — grade it
against its cost and feasibility.

## How to actually use it

**"What is true right now about X?"** → the project's `docs/status/current.md`,
newest entries first. If a claim there lacks a gate citation, that's a bug in
the record — worth filing.

**"What should I work on?"** → the org board (issues), cross-read against
`roadmap/stack-roadmap.md` for why the work matters. The roadmap is
canonical in the org repo; per-repo `AGENTS.md` files stay authoritative for
project specifics.

**"What are the rules?"** → org `AGENTS.md` for the shared protocol (lab
topology, the resource lease, operating practices), then the project's own
`AGENTS.md` — which auto-loads into every session under `~/Code/github.com/smgglrs-ai/`.
It is the source of truth for agents; README and docs may lag.

**"Why is it this way?"** → `docs/history/` and git log. The repo history
*is* the state machine — decisions cite the sessions that made them, and
fixes land as surgical edits, never rewrites.

**"Where's the deep teaching?"** → you are here: the
[method](../method/) pages for the verification discipline, each project's
own docs site for its domain.

## How claims are written

When you add to the record, the house citation forms are:

- **A gate** — name the gate script, the numbers, and the thresholds:
  "pd-quality gemma 14548.260667, all four arms bit-exact vs the
  monolithic nll". A PASS without its numbers is a rumor.
- **A commit** — the hash, e.g.
  {{ commit(hash="a0a1436bf457f2910929ff474cecca582340960c", repo="tempura", label="tempura a0a1436") }}
  for the GLU buffer-sizing fix the MMLU gate caught. On this site, the
  `commit` and `issue` shortcodes render these as links — teaching pages
  cite their evidence, per the register rule.
- **A negative result** — recorded as honestly as a positive one: "the
  TC attention kernel at D=1024 is SLOWER, JIT pathological at other BR
  (reverted, do not revisit)". Negatives are findings; the org's status
  pages are full of them because they prevent re-litigating dead ends.

## The decay rules

- Status entries archive to `docs/history/` on merge — `current.md` is a
  working surface, not a scroll of glory.
- Policy files stay thin: every line must pass "would an agent in a future
  session make a different decision because of this line?" Narrative
  belongs in the status log or commit history, not policy.
- A directive that exists only in a session is lost — rules get codified
  in `AGENTS.md` in the session that receives them.

The point of all this machinery: a stranger — or a cold session, or you in
six months — must be able to resume from `AGENTS.md` + `docs/status/current.md`
alone, and arrive at the same picture of reality the last session had.
