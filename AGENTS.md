# smgglrs-ai — org-level rules

This file auto-loads into every session under `~/Code/github.com/smgglrs-ai/`
(OpenCode walks AGENTS.md files from the workspace up to home). It holds what
is SHARED across projects: lab topology, resource protocol, operating
practices. Project AGENTS.md files stay authoritative for project specifics;
this file must complement, never contradict, them.

## The stack (one paragraph)

Five Rust projects, one house style — determinism and verification as the
product: **tempura** (inference engine/server, bit-replayable), **dashi**
(deterministic training rig, bit-reproducible), **zeolite** (Intel NPU stack,
byte-identical to the reference blobs), **noren** (secure MCP gateway/agent
framework — renamed from navra, one continuous repo), **synthos** (formally-verified microkernel OS — the floor of the
stack). **konro** is the harness — this org's own orchestration
layer (https://github.com/smgglrs-ai/konro). Plus the **cuda-oxide** fork (the GPU trusted seam today; the Nova
play shrinks the TCB over time — see `stack-roadmap.md` in this directory).
Strategic direction: `stack-roadmap.md` (canonical copy: the
smgglrs-ai/org repo). Work items: GitHub issues on the org board
(smgglrs-ai/projects/2). Division of truth: AGENTS.md = policy, docs/status =
session narrative, issues = the work index.

## Lab topology

| Host | Role | Use for |
|---|---|---|
| **laptop** (this machine) | CONTROL PLANE + dev | session control, normal dev builds, git, the board, Intel NPU (Lunar Lake — zeolite target) |
| **fishtank.home.local** | x86_64 compute | RTX 5090 benches, ppl gates, model serving — and ALL Kani/Verus-heavy verification, ALWAYS under a memory cap + timeout (`systemd-run --user -p MemoryMax=32G -p MemorySwapMax=0 ...`, ulimit -v fallback) |
| **GB10 cluster** (gx10-9b99, gx10-a772, gx10-d33b) | aarch64 + NVIDIA compute | aarch64 builds, tensor-parallel/fabric work, cross-node experiments. All three nodes confirmed alive + idle (2026-12-23 probe; d33b cleared for use since 2026-12-09, TP round 27 — the old "off-limits" constraint is obsolete). Core map: X925 = cores 5-9,15-19 @3.9GHz; A725 = 0-4,10-14. d33b disk is tight (~97% full — stream, don't store). Passwordless sudo is owner-granted for forensics. Known platform caveat (CORRECTED 2027-01-02 — org#12's re-bisect + the D2H hunt; the law's old "≥1 MiB / H2D-only / D2H-clean" claims were 264.24.1-era mismeasurements): the pageable-copy livelock is BIDIRECTIONAL and probe-sensitive — H2D wedges from partially-mapped file-backed sources (engagement ≤256-KiB tails; terminal ≥768 KiB; the stall never self-recovers; a `cuStreamQuery`/`nvidia-smi`-class probe releases it ~0.1–0.2s after the required probe — monitoring pollers MASK it as latency cliffs); D2H wedges the #42 fresh-`Vec` shapes and partially-mapped dst classes (deterministic 30/30 at the mirror shapes; the anon/file asymmetries INVERTED vs H2D). Kernel 264.24.1-era "clean" verdicts are SUSPECT (the D2H hunt retired one; org#14 carries the census). Mitigation: pre-fault or pin weight mappings; `TEMPURA_PAGEABLE_D2H` sites convert to pinned-d2h (tempura#70, the 84-site census). Second caveat (R7d, 2026-12-31): the GB10s ship `vm.swappiness=0`, so tmpfs pages NEVER swap — a >RAM-sized /dev/shm staging hard-OOMs with the 32-GB swap idle; `vm.swappiness=60` + `vm.watermark_scale_factor=500` are PERSISTED in /etc/sysctl.d/99-smgglrs-lab.conf (2027-01-01) — verify on fresh clones. Third caveat (org#13, 2027-01-02): the GB10s' NFS client is FINE on 264.29.1 (the r8f "broken client" claim refuted — 18/18 v4.x mounts clean on BOTH 264.24.1 and 264.29.1, incl. 1–2 s-after-server-restart; 488 MB/s wire-rate, bit-verified) — NFSv4 is the wire-staging path, mounted with explicit `-o vers=4.2`; fishtank's nfsd serves v4.1/4.2 only (`-4.0` disabled: instant PROTONOTSUPPORT, never a wedge) and its firewalld zone lacks rpcbind:111, so any v3/rpcbind-dependent mount wedges ~6 min then "Connection timed out" on ANY kernel — never mount v3 against fishtank; the sshfs + `read_ahead_kb=16384` fallback (r8f) stands. VALIDATE ON THE GB10s (the target hardware) OVER FISHTANK where applicable, and PARALLELIZE ACROSS THE CLUSTER — serializing on one node is "a one-node cluster at 3x the cost" |

The laptop NEVER runs Kani/cbmc (absolute ban — it has OOM-killed user
sessions twice). Heavy evals, real-model benches, and multi-hour experiments
belong on fishtank (niced, capped, deadline-set) or the GB10s — never pile
onto the machine the user is typing on.

## Resource protocol (the lease)

Before starting a heavy job on a compute host, claim it:

```sh
~/Code/github.com/smgglrs-ai/lab/lab status                 # who holds what
~/Code/github.com/smgglrs-ai/lab/lab claim fishtank-gpu --ttl 8h --note "ppl gate 32-chunk"
~/Code/github.com/smgglrs-ai/lab/lab release fishtank-gpu
```

Rules:
- **Claim before compute.** A live, unexpired claim means coordinate with the
  holder (the lock records holder + contact + note) — never stack a second
  heavy job on the same resource. Expired locks are reclaimable with
  `--force`.
- **Claim your repo when a session is actively working in it**: `lab claim
  repo-<name> --ttl <N>h --note "what's running"` — this is the collision
  guard that prevents autonomous sessions from touching your work. Release
  with `lab release repo-<name>` when done.
- **Never kill, pause, or modify a process that isn't yours.** Ownership is
  established ONLY by parent-process cmdline forensics — a name grep proves
  nothing (bracket pgrep patterns to avoid self-matches). If attribution is
  ambiguous, defer; optional work waits.
- **Sanitizer/wrapper cleanup kills the process GROUP.** Killing a sanitizer
  (compute-sanitizer, valgrind-class wrappers) leaves the wrapped binary
  running as an orphan — clean up by killing the process group or the child
  by PID, and sweep for orphans after any instrumented run ends. The same
  discipline covers idle subagents: clean them up promptly, kill by PID
  (never a name grep), and record the PID when spawning anything
  long-lived.
- Resources: `fishtank-gpu`, `fishtank-cpu` (Kani/verif), `gb10-9b99`,
  `gb10-a772`, `gb10-d33b`.
- Light probes (ssh status, a git push, reading a file) need no claim.
- **Short TTLs, actively extended (owner ruling 2026-12-29):** claims carry
  1-2h TTLs, never 8-24h. The holder refreshes with `lab touch` as a
  periodic liveness heartbeat — on every poll iteration while a job runs,
  and at every wake/milestone. An unrefreshed claim is a dead session's
  residue: reclaim it with `--force` after checking the process tree
  (an expired lease does not mean its work stopped). A claim you are not
  actively exercising is RELEASED, not held; long unattended runs get a
  watcher that touches, not a long TTL — a stale 12h claim on a stalled
  session is half a day of blocked resource (fragmentation and waste).
- Laptop needs no claim — it is the control plane; keep it responsive.

## Operating practices

1. **Verification is risk-tiered** (policy 2026-12-23, full text in
   tempura's AGENTS.md "Formal Verification" — applies org-wide): Tier 0
   full battery (protocols/wire formats, allocators/schedulers, packing
   roundtrips, novel integer machinery); Tier 1 reference-gated (forwards/
   kernel numerics bit-exact vs a standing reference); Tier 2 bisect+probe
   (perf/wiring/plumbing). Deferred proofs go to a tracked debt backlog
   (tempura: docs/status/verification-debt.md) — never silent skips.
   Empirical gates for numerics-touching work stay mandatory and FAIL
   CLOSED: a vacuous PASS is worse than a FAIL — and an UNRUN harness is
   a vacuous pass (wire the gates in CI or do not claim them).
2. **Diff-scoped verification batteries**: rounds pay for what they
   changed; merges pay for everything once (the measured tiering: touched
   files per commit, touched crates per merge, full sweep per arc —
   synthos -j3/64G completes 487 harnesses in 4h with zero verdict flips).
3. **Gates anchor to EXTERNAL ground truth — never a self-written
   reference.** "How can a program you wrote yourself be a reference?"
   (the founding correction, 2026-10-30): the oracle must come from
   outside the code under test. A reference implemented by the same
   hand as the code validates nothing except its author's beliefs.
   WHICH external source is authoritative for what (2026-11-09): the
   model's HF config + reference code are ground truth for
   ARCHITECTURE — llama.cpp is a cross-check, not an authority; "we
   can diverge from llama.cpp if they do things wrong."
4. **ppl/MMLU-class gates over token-agreement, and WHY.** Free-running
   greedy generation is implementation-sensitive — one argmax flip at
   token 3 changes the entire trajectory (the "edge of chaos" verdict,
   2026-10-29) — so near-tie free-generation comparison is the WRONG
   bar; teacher-forced perplexity + agreement metrics are the right
   one. The gates descend from this reasoning; keep both.
5. **Fix even pre-existing issues you encounter, or root-cause-and-file
   with evidence** — "not my regression" is not a category that exists.
6. **Use local review tooling (e.g. the coderabbit-review skill) before
   burning cloud review budget**; local-first is the standing preference.
7. **Design-review-first on new subsystems** (the founding working
   mode): "Review the design first" / "Analyze what the change would
   look like. Don't implement." — propose and analyze before building
   anything structurally new; green-light comes from the owner.
8. **Spikes are timeboxed feasibility proofs, NOT commitments** (the uverbs
   template): a named question, a timebox, an exit criterion, and no scope
   creep. Record the negative result honestly — negatives are findings.
9. **Never fix an editing mistake with a rewrite.** The repo's history IS
   the state machine — revert surgically via git.
10. **Reference arms run clean** (controlled env, `env -i` where it
    matters): debug bisects never contaminate gate arms. No ad-hoc
    scripts to parse model files the repo already handles (no ad-hoc
    script may exceed ~4 GB RAM).
11. **Compute hygiene**: never run multiple heavy instances on one host;
    never stage multi-GB files in /tmp (tmpfs = RAM); check memory
    before claiming; never hardcode ports — bind a preferred port with
    fallback discovery and record the chosen one. The laptop is always
    the control plane (git, edits, ssh, the board); during heavy compute
    campaigns it goes edit-only — one `cargo check` at most, builds and
    gauntlets on compute hosts.
12. **Overnight autonomy**: deadline-capped, niced, partials recorded
    ("recorded partials beat unfinished runs"), subagent fan-out to
    avoid context exhaustion. Deadlines are CEILINGS and stated budgets
    are FLOORS — "until at least 8:30 AM" means at least. No blind
    sleeps (the most-corrected directive in this org's history):
    watchers poll actively, carry a no-progress deadline that forces a
    decision, and run attached to their session — never detached.
13. **Every landed round** updates its issues on the board and writes its
    status entry in the project's docs/status/current.md, citing the
    other; commits are signed off (`git commit -s`). **Codify directives
    in the session that receives them** — a directive that exists only
    in a session is lost (the 2026-12-23 audit recovered 10+). Commit
    early and often; push per step; end every session with a written
    report. The report IS the deliverable.
14. **Cold-session documentation**: any session must be able to resume
    from AGENTS.md + docs/status alone (the founding audit rule,
    2026-10-27) — which is also why directives codify in-session
    (practice 13).
15. **Trackers stay THIN (the 2026-11-10 decision, eroded and
    restored):** fixes land as one-line rules + numbers in the
    invariants list; the hunt narrative goes in the commit message
    only. Every tracker line must pass the test: "would an agent in a
    future session make a different decision because of this line?"
    Per-round narrative accumulation in AGENTS.md is a permanent tax on
    every future session — if it does not change a decision, it goes
    to docs/status (the narrative log) or the commit history instead.
    MECHANIZE IT: line budgets on policy files, archive status entries
    to docs/history on merge (that rule currently has near-zero
    compliance — 147 entries, one archive), and no per-round dates or
    tok/s tables in policy files.
16. **STATUS vs GOALS — separate registers, separate grammar.** Status
    claims assert present fact and must be presently verifiable, citing
    their verification (a gate, a count, a run). Goals assert intent
    and carry their falsifiable criteria + current distance. Never let
    a goal borrow a status claim's grammar ("is" vs "aims to be") —
    and reviewers never grade a goal against today's reality; they
    grade it against its cost and feasibility. Aspiration is not a
    defect; unmarked aspiration is.
17. **Storage hygiene**: opencode worktrees accumulate per session — prune
    them (check for unmerged tips first); `target/debug` + Kani dirs are
    regenerable; keep `target/release` and the cuda-oxide backend .so.
18. **Change acceptance (the owner's 2026-12-26 ruling):** every change
    improves design OR performance — better code at ≥ the same measured
    perf, or better perf at ≤ the same code quality/design. A perf win
    that degrades design fails the bar; a cleanup that costs perf fails
    the bar. Measured numbers decide, and the measurement lands with the
    change.
19. **Claim hygiene on completion (the owner's 2026-12-29 directive):**
    the moment an agent completes — or its stall-watch fires — the
    master session updates the claims: release what's done, reclaim
    expired claims blocking queued work, and confirm every live claim
    maps to running processes. A stale claim delaying queued work is
    the master's stall, not the holder's. Never stack on RUNNING work
    (a claim's expiry does not mean its work stopped — check the
    process tree before granting a slot).
20. **GitHub @-hygiene (the owner's 2026-12-29 directive):** never write
    a bare `@` followed by a hash, version, or token in any GitHub text
    — the mention parser resolves @word-char-runs against real
    usernames (e.g. @20k exists) and notifies strangers. Reference
    commits/tags as code spans (`@279ba5e94`, `@v0.2.0`) or prose
    ("at 279ba5e94"); audit any comment that slipped before it sits.
21. **Debt-paying is a standing round class beyond versions (the
    owner's 2026-12-29 directive):** code quality (fmt/clippy/style,
    dead code, unused deps), architecture review, and refactor
    opportunities get their own rounds on the board (org #10 is the
    index) — each fix-class its own commit, batteries green,
    byte-gates untouched (a style fix never changes numerics);
    architecture findings are recorded, refactors from them get
    their own rounds; gate-neutral design improvements land under
    the change-acceptance ruling.
22. **Commit-time tool gates (the owner's 2027-01-01 ruling):** every
    repo's fmt/clippy/actionlint-class set gates COMMITS via its
    tracked `.githooks/` directory — `git config core.hooksPath
    .githooks` is repo setup and each repo's AGENTS.md carries the
    line. The gate set mirrors the repo's CI set, never invented,
    never weakened; `--no-verify` is forbidden for agent commits. A
    repo whose own law forbids local builds (noren rule 0) delegates
    the build-bound gate to its build machine at the repo's recorded
    cadence.
23. **Session handoffs live on the hub issue (org#10), read before
    dispatch (2027-01-02):** every window's master session posts its
    morning report AND a next-session brief as comments on
    smgglrs-ai/org issue #10 — the board-scan alone does not surface
    comment content, so a fresh session reads org#10's latest
    comments FIRST (the brief carries the owner's standing rulings,
    the funded queue order, and the handoff state). Your own window
    closes the same way: report + brief on org#10, citing each other.
