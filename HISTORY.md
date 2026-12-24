# The smgglrs-ai history

Recovered 2026-12-23 from the recovered record (git, session DBs, Claude
Code memory + prompts, Gemini CLI, Antigravity); `~/.codex` and
`~/.cursor` spot-checked (mostly day-job content; one tempura-matching
cursor transcript noted). Quantitative claims re-verified after the
self-audit; earlier drafts of this file carried an unverified commit
count — the corrected numbers below are git-derived. Quotes are the
founder's own.

## Timeline

**Sept 2025 — the root.** `myelix` on an internal GitLab: a Python loop
daemon (the `.lean` project-management tooling). **Oct 2025** — synthos
founded: an OS *"built from scratch by a synthesized, non-human
intelligence"*, purpose-built as an AI-workload platform, with a
polymer-science lexicon (Catalyst, Monomers) and formal proofs from month
one.

**Mar 2026 — mcpd.** A personal docs gateway (`mcpd`, two crates). The
security layer is born in one day (Apr 7): DID:key identity, capability
tokens, Bell-LaPadula IFC. The vision crystallizes: *"it sounds almost
like we're building an AI OS."* Renames follow the brand: mcpd → myelix →
smgglrs (Apr 24: *"I own the smgglrs.io domain and the logo is the pirate
captain from Asterix... I'm okay with names that are not really related
to the project goal"*) → **navra** (Jun 1). The repo kept its GitHub
redirect: smgglrs-ai/smgglrs → navra, one continuous project.

**May 2026 — the stack document.** `rust-ai-stack/ARCHITECTURE.md`: a
layered, open-source Rust stack for *sovereign AI-powered desktop
applications — everything local, no cloud*: Syllogis (app) → Rendra
(Servo-based runtime, no Electron) → smgglrs (MCP gateway — now noren) → turbovec
(vector search). The earliest org-level architecture; two siblings and
one component would later transform (rendra → React pivot; smgglrs →
navra; turbovec → retired from the record).

**THE TOMBSTONES (verified 2026-12-24 inventory):** the tempura pivot
(June 2026) killed the whole application layer in ~two weeks — rendra
(v1 complete 2026-05-28, Servo-runtime with hard-won embedding
knowledge preserved in Claude memory), rendra-ui, rendra-ag-ui, and
syllogis survive only as GitHub remotes — now re-cloned into
`~/Code/github.com/smgglrs-ai/archive/` as the protective copy.
**turbovec never had a repo** — it died as a plan line in navra's
tech-watch stage items ("16x memory reduction replacing sqlite-vec").
**CORRECTION (the deep sweep): `smgglrs` was never a dead sibling — it
IS noren**, the same repo renamed in place (the GitHub redirect
proves it; archive/smgglrs and navra sit at the identical commit).
The founding stack's gateway layer became the org's whole framework.
**Fifth rename (2026-12-24): navra → noren; konro created as the harness.**
**The ancestry runs deeper than the org:** myelix (Red Hat GitLab,
268 commits, 2025-08 → 2026-04 — the AI dev-partner CLI whose loop
model the lean-archive preserves) is the org's agent-process
ancestor; groutx/xdp-graph-lib (2026-03, prompt-driven builds) are the
earliest AI-built work in the namespace. **The arc closes
(2026-12-24):** navra-as-agentic-system IS myelix revived — one
continuous repo (mcpd → myelix → smgglrs → navra) whose first harness
attempt (the Python CLI) now returns with the verified security core,
the proofs, and the MCP standard it lacked. A third tooling lineage
joined the record: **Antigravity CLI** produced tempura's
cuTile/oxide dual-path decision (2026-09-17) — the plan rescued to
`recovered-artifacts/` and moved to tempura's docs/history.

**Jun 2026 — tempura.** `oxide-serve` scaffolded Jun 14–15 inside a lean
loop, Kani proofs and traces committed *before* the first kernel. The
founding market argument (Jun 15): *"We're building something new that
needs a differentiation. We have formal proof as one, but we should move
the needle in the model servers space (crowded)."* The four pillars
recorded day-one: verified, observable, composable, deterministic —
"model-internal observability" named as an unclaimed gap. Renamed
**tempura** (Jun 17–20, a founder's pun; "IT IS ONLY tempura"). The
educational mandate (Jun 19): tempura doubles as a curriculum — the Zola
docs site's origin. Verification-first mandate + Verus + the llama.cpp
translation all land Jun 30.

**Jul 2026 — the translation campaign.** BitNet/TL2, Bonsai/PrismML, the
DualPipeline directive. The strict-translation discipline is forged:
*"Read the code. Replicate it. Don't invent."*

**Jul 28 – Aug 23 — the gap.** A four-week laptop blackout (day-job
aligned), closed by a navra production-readiness burst (0.4/0.5, the
security campaign that would later harden synthos's kernel).

**Sep–Oct 2026 — the GPU era begins.** tempura's cuTile migration and
GPU sprint (git-recorded); the Oct-27 decode-correctness hunt teaches the
founding corrections (external references, no blind sleeps, laptop
discipline); Oct 22 the OpenCode era begins and the record thickens.

**Nov 2026 — the org forms.** zeolite founded (Nov 25, from the NPU
investigation: *"pure Rust without the OpenVINO stable C API"*); the
Qwen2.5 1.5 GB blob compiles byte-identical. **Dec 2026** — dashi
founded (Dec 21: *"dashi trains, tempura inspects"*), synthos adopted
into the org, the institutional channel and this history (Dec 23).

## The house style's origins

Every operating rule in the org's AGENTS.md is codified scar tissue —
each was corrected multiple times before being written down. The four
pillars predate the kernels. The two-oracle doctrine (HF config as
architectural ground truth; llama.cpp as cross-check), the fail-closed
gates, the lease protocol, and the thin-tracker rule all descend from
the founding era's corrections. The Myelix loop model's source of record
(the lean-* commands that produced the day-one plan) is archived at the
org's local directory pending a move into the myelix repo.

## Sources

- Git: tempura (2,613 commits at origin/main from Jun 15), navra (1,330 from Mar 29),
  synthos (579 from Sep 2025), zeolite (Nov 25), dashi (Dec 21)
- Session DBs: ~500 OpenCode sessions (Oct 22 → Dec 23, census-mined)
- Claude Code: 85 memory files, 22,571 typed prompts (Sep 2025 → Oct 23)
- `rust-ai-stack/ARCHITECTURE.md` (the founding stack document)
- Mined 2026-12-23 by a fleet of 30+ agents; every claim cited to its
  source in the audit record.
