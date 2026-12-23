# The Smgglrs AI Stack Roadmap

Captured 2026-12-23. Companion to `rust-gpu-stack-nova-play.md` (the GPU TCB
strategy). Grounded in: the four project repos (tempura, dashi, zeolite,
navra), the cuda-oxide fork, the nova-play doc, and ~500 OpenCode session
histories mined across projects (2026-10-26 → 2026-12-23).

---

## 0. The economic model (owner reframe, 2026-12-23)

This is an R&D program running on free tokens: **production is cheap;
integration is the scarce resource.** Portfolio decisions optimize the
scarce resources — the owner's review attention, merge cadence,
verification windows (fishtank/GB10 compute), and narrative debt — not
engineer-hours. Consequences:
- Demand-validation applies at productization time, not exploration
  time. "No external demand" is untested, not disproven — the demand
  test IS a deliverable (publish, announce, demo), not a gate on R&D.
- The characteristic failure mode is un-integrated accumulation, not
  waste: cheap output must not outrun the merge/verify cadence. The
  structural fix is a standing merge cadence with an owned claim (the
  `lab` lease extended to main), archive-on-merge for status entries,
  and line budgets on policy files.
- Opportunity-cost arguments ("X instead of Y") are attention-budget
  arguments. State them that way.

---

## 1. The picture

```
┌──────────────────────────────────────────────────────────────────┐
│ AGENTS + ORCHESTRATION        navra   Rust 🔨  (secure gateway)   │
├──────────────────────────────────────────────────────────────────┤
│ SERVING / INSPECTION          tempura Rust ✅  (bit-replayable)   │
├──────────────────────────────────────────────────────────────────┤
│ TRAINING / SCIENCE            dashi   Rust ✅  (bit-reproducible) │
├──────────────────────────────────────────────────────────────────┤
│ GPU RUNTIME + TOOLCHAIN       cuda-oxide → the Nova play (§5)     │
├──────────────────────────────────────────────────────────────────┤
│ DEVICE DRIVERS                zeolite (Intel NPU) / nova (NVIDIA)│
├──────────────────────────────────────────────────────────────────┤
│ OPERATING SYSTEM              synthos Rust ✅  (verified floor)   │
├──────────────────────────────────────────────────────────────────┤
│ FIRMWARE + SILICON            trusted base (GSP, NPU fw, silicon)│
└──────────────────────────────────────────────────────────────────┘
```

**The thesis (the house style, shared by every project):** determinism and
verification as the product. Same input + seed = bit-identical result, at
every layer — a training run, a forward pass, a served token, a compiled
blob — so every observation is a fact about the artifact, not the run. Every
trust boundary is either open Rust with machine-checked proofs alongside, or
explicitly trusted and validated differentially (byte-diff vs the reference
implementation). Nothing in between.

**The loop:** dashi trains deterministically → tempura inspects and serves
bit-replayably → navra deploys agents over it securely. zeolite and the Nova
play shrink the trusted base underneath. Today the loop is real except for
two seams: the dashi→tempura artifact bridge (inspection is dashi-side only)
and navra↔tempura (navra serves Ollama/ONNX, never tempura).

## 2. Project-by-project: role, state, goal

### tempura — the engine (2,613 commits at origin/main, most active)
- **Role:** Rust-native LLM inference server; "a real competitor to llama.cpp
  or vllm" (the founding ambition, on record 2026-10-26).
- **State:** prefill parity with llama.cpp achieved on the 8B Q4_K_M
  (9860 vs 10077 tok/s pp128, exact-class quality); serving stack batched +
  CUDA-graphed; MLA/gemma-4/qwen4/hybrid-DeltaNet model families validated
  ppl-gated; GB10 tensor-parallel ring bit-exact cross-node; verification
  policy risk-tiered 2026-12-23; 21 seeded GitHub issues on the org board.
- **Goal G1 (falsifiable):** a credible llama.cpp alternative locally/edge
  (aarch64 merged + NEON kernels done) and a credible vllm alternative
  served (TP serving wired; the recorded perf walls closed or bounded).

### dashi — the trainer (2 days old, extremely productive)
- **Role:** proven-Rust deterministic training rig for interpretability
  research; born 2026-12-21 from "Is tempura the proper layer for model
  interpretability?"
- **State:** grokking transition captured with bit-identical replay (the
  headline gate); findings already banked (transition ≠ carry-switch; the
  plateau is a 6-bin Fourier approximation; k=40 ripple; critical batch in
  (256,512) with the √8-lr recipe); DSHK v2 branch/checkpoint instrument
  ("the instrument the whole program has been building toward"); TinyMLM
  (MatMul-free ternary, arXiv:2406.02528) at rung 2 — currently NO
  stable-generalizing basin found across the weight-decay bracket.
- **Goal G2 (falsifiable):** trustworthy interpretability science at
  meaningful scale — the branch-counterfactual program runs at science
  scale, TinyMLM either finds a generalizing basin or the negative is
  characterized, and dashi artifacts inspect through tempura.

### zeolite — the edge path (highest maturity per line)
- **Role:** Rust Intel NPU stack; "Drop-in replacement is the goal" (the
  user, 2026-12-21, still active).
- **State:** 1:1 UMD translation + NPU compiler; the 1.5 GB
  Qwen2.5-1.5B-Instruct blob compiles BYTE-IDENTICAL ("MISSION COMPLETE");
  one DeepSeek fidelity surface remains (the FeasibleMemoryScheduler's 131
  spill DMAs); README/SEO polish wave done; verification pass
  (Kani/Verus) frozen mid-recovery.
- **Goal G3 (falsifiable):** byte-identical real-LLM coverage (close the
  DeepSeek scheduler surface), then tempura's stub `npu-intel` backend made
  real — one decode step on Lunar Lake silicon through the stack.

### navra — the secure deployment layer (stale since 2026-11-20)
- **Role:** secure agentic framework — MCP gateway, agent SDK, flow engine;
  security enforced in infrastructure (IFC lattice, signed manifests,
  audit blackbox). Origin: the OpenShell #2378 MCP reference audit.
- **State:** v0.5.0 on K8s SNO; a 6-wave security campaign (2026-11-18)
  fixed a CRITICAL auth bypass + fail-open gates and ended with a
  fresh-eyes pentest; top backlog NAVRA-194 (multi-replica gateway) and
  NAVRA-195 (sandbox warm pool). Local models = Ollama/ONNX only — the
  tempura seam is unexplored.
- **Goal G4 (falsifiable):** the stack's serving consumed through navra
  (tempura as a model backend), agents driving research loops with
  IFC-gated trace access; production maturity (194/195) landed.

### cuda-oxide — the trusted seam (fork of NVLabs)
- **Role:** today's GPU path (safe wrappers over libcuda; rustc-codegen-cuda;
  cutile-rs Tile-IR→cubin; Lean `#[verify]` erasing proven bounds checks).
- **Owed:** the local graph-capture patches (capture-race v2/v3) are
  load-bearing and un-upstreamed. Every verified kernel ports for free into
  the future open stack — the bridge asset between G1 and G5.

### synthos — the OS floor (adopted into the org 2026-12-23)
- **Role:** formally-verified microkernel OS — 24k-line Rust kernel
  (Catalyst) + 14 user-space servers; capability security, IFC labels,
  post-quantum signatures; Verus 194 / Kani 951 / TLA+ 39. The purest
  expression of the house style, now the foundation layer of the stack.
- **State:** boots to a desktop; active verification-tiering work
  (`synthos-verif-speed`); public in the org.
- **Direction (deliberately not yet decomposed — owned work):** the
  substrate under the stack — the same IFC/capability thesis as navra at
  the OS layer; verified user-space GPU driver monomers relevant to the
  Nova play's driver story; long-term, tempura edge inference on synthos.
  The org-level goal G6 if it earns one: one tempura decode step served on
  synthos with the full trust chain.

## 3. The goal ladder and the backward analysis

Backward = from each goal's end state, derive what must be true, and the
work falls out with its dependency order.

**G5 (the Nova play) — TCB = GSP + silicon.** The doc's build order is
already backward-derived and user-endorsed (2026-12-03): stay on the seam →
build the 5090 differential oracle → contribute the nova-drm compute uapi →
the UMD (differential-gated) → ptxas retired last. Weakest link: upstream
nova momentum (external) — mitigated by the nouveau fallback, which shares
the oracle and API envelope. The GB10 lab accidentally produced the uapi's
memory design brief: zero-FB UMA needs kernel-side GPU-pinned-page
accounting + a "shares pool with host" API flag (`NV_COHERENT_GPU_MEM_MODE_*`
plumbing already exists in open-gpu-kernel-modules).

**G2 (dashi) — facts about artifacts.** Backward: science at scale ⇒ the
branch instrument holds at longer horizons (b512 arms in flight); ⇒ a
ternary model worth inspecting (TinyMLM's basin problem is the blocker —
science, not engineering); ⇒ inspection through tempura ⇒ an artifact
format bridge (none exists today). The flagship this enables: **the verified
ternary showcase** — dashi trains a ternary model deterministically, tempura
serves it with the Kani-decidable {-1,0,1} weight path, every step traced
and replayable. Both halves exist independently; the bridge is the missing
middle.

**G1 (tempura)** — decomposed into the board issues; governed by the
risk-tier policy. CORRECTED 2026-12-23b: aarch64 merged (33875ca) and TP
server wiring landed (r26/r30) — the original dependency chain here cited
closed issues. The GB10 cluster is CONFIRMED available (2026-12-23 probe,
all three nodes idle; d33b cleared since 2026-12-09). The production-path
repairs (#23 ignition, #24 retention) precede any tok/s lever per the
red-team refocus.

**G3 (zeolite)** — backward: npu-intel backend ⇒ real-LLM byte-identity
across the supported corpus ⇒ the DeepSeek scheduler surface closed. The
bridge probe can start in parallel (it uses the Qwen path that already
works).

**G4 (navra)** — independent; needs a reactivation decision (a month idle).
The cheap unblock: tempura speaks OpenAI-compat, navra has a typed
OpenAI-compat ModelBackend — the seam is one adapter away.

## 4. Cross-project epics (the board's Cross-project view)

- **E0 — Housekeeping (now):** upstream the cuda-oxide capture patches;
  confirm GB10 cluster availability; the verification-debt bulk audit
  (tempura #21).
- **E1 — Close the loop:** the dashi↔tempura artifact bridge (dashi
  checkpoint → tempura-loadable; inspection surface interop).
- **E2 — The verified ternary showcase:** TinyMLM/BitNet trained by dashi,
  served by tempura, Kani-proven weight path, full trace replay — the
  flagship demo of the house style.
- **E3 — Edge inference:** zeolite → tempura `npu-intel`.
- **E4 — Agents over the stack:** navra reactivation + tempura backend.
- **E5 — The Nova play:** oracle → uapi → UMD → compiler (years, each step
  ships independently; the seam policy holds until the UMD exists).

## 5. Research spikes

Spike discipline per the uverbs precedent: **a timeboxed feasibility proof,
NOT a commitment; no scope creep.** Each names its question, its timebox,
and its exit criterion.

| # | Spike | Q | Timebox | Exit criterion | Epic |
|---|---|---|---|---|---|
| S1 | 5090 differential oracle | Can tempura's bit-identity discipline run as a standing harness vs libcuda on the same silicon? | ~1 wk | one end-to-end byte-identical gate in CI on fishtank | E5 |
| S2 | NAK/cutile coverage audit | What fraction of tempura's PTX corpus does NAK compile today; what semantics are missing (dp4a/mma/smem/barriers)? | 1-2 wk | coverage % + ranked gap list | E5 |
| S3 | nouveau compute probe | Can a minimal Rust UMD (context+module+launch+sync) run against nouveau on the 5090 today? | 1-2 wk | hello-launch, or ranked blockers | E5 |
| S4 | nova-drm uapi RFC | What should VM-bind→channels→exec→sync look like, consistent with nouveau's uapi and the GB10 UMA memory-accounting brief? | 2-3 wk | mailing-list-ready RFC + Nova maintainer feedback | E5 |
| S5 | GB10 nova-core boot | Does nova-test boot + selftest on a gx10 node? | 1 wk | selftest log or blocker list — **gated on confirming the cluster still exists** | E5 |
| S6 | dashi↔tempura bridge | What does a dashi checkpoint need (GGUF writer? direct f32?) to load in tempura bit-identically? | 2-3 wk | dashi-trained model served by tempura, matched logits on a fixed prompt | E1 |
| S7 | Deterministic GPU DP step | Can one dp_step run on GPU bit-exact vs the CPU reference under fixed reduction orders? | 3-4 wk | bit-exact step, or the impossibility class documented + fallback defined | E1 |
| S8 | npu-intel bring-up probe | What does it take to compile one tempura kernel (RMSNorm) through zeolite and run one decode step on Lunar Lake? | 1-2 wk | e2e decode step on NPU, or ranked blockers | E3 |
| S9 | navra↔tempura backend | Does tempura pass navra's OpenAI-compat ModelBackend + what does the security layer add for inference (IFC over traces, tool gating)? | ~1 wk | agent chatting through tempura with audit-blackbox entries | E4 |
| S10 | ~~Ternary scale decision~~ **DECIDED 2026-12-22** — ladder: 100M×20B → 370M×30B flagship → 1B×50B on a Granite slice; placement codified (laptop dev, fishtank default host, GB10s the ablation farm). Red-team note: the 370M×30B "1–3 weeks" hides 2–4 months of greenfield deterministic GPU training kernels; the honest near-term loop is the ternary-BitNet-transformer fallback (~3–4 wks), NOT the TinyMLM bridge (~6+ months: tempura has no MLGRU inference path) | E2 |

**Explicit open research questions carried from the session trail** (not
spikes — questions the science program should answer as it runs):
- R1 (user-recorded, backlogged): does deterministic+provable training
  improve large-scale training capacity planning and operations?
- R2 (user-recorded): TinyMLM's basin — does ANY schedule reach a
  stable-generalizing basin at rung-2 scale, or is the negative
  characterization the finding?
- R3: are the k=40 ripple and the ±40/±41 lobes coupled or independent?
  (the bin-40 ablation's falsifiable question, in flight)
- R4: is the critical-batch bracket (384, 512) epoch-driven or step-driven
  at the crossing?

## 6. Sequencing (parallel tracks)

- **A — product (tempura):** the board issues, production-path-first per
  the red-team refocus (#23 ignition → #24 retention → #25 block-granular
  prefix, then the tok/s levers); the TP/EP GB10 line PAUSES after r34
  (the phase bought memory nobody needs on hardware that already has it).
- **B — science (dashi):** the 90k wd-0.01 probe (the basin bracket's last
  live question) → S6 re-scoped to the ternary-BitNet-transformer
  fallback loop (~3–4 wks) → the showcase ladder. TinyMLM's 6+ month
  bridge waits on both a tempura MLGRU family and dashi's GPU kernels.
- **C — edge (zeolite — KEPT, owner decision 2026-12-23: "scope is
  reasonable"):** active project. The keep obligations (from the
  red-team): ci.yml [master]→[main] fix (it has never run); gates FAIL
  CLOSED off-cache (committed goldens or explicit skip-fail — today they
  silently skip); l0diff harness source recovered into the repo; the
  export-surface test (145-symbol claim pinned); README coverage number
  corrected to the census basis + the register pass. The DeepSeek
  scheduler surface + round-9 continue as the active thread; S8 is
  re-scoped to the 2-day NPU-physics experiment (llama.cpp OpenVINO
  backend NPU-vs-CPU, decode + prefill + an embedder). The byte-identity
  PAPER stays the highest-leverage publication — now a milestone, not
  a condition.
- **D — agents (navra):** the red-team verdict is cut-or-shrink (gateway +
  verified security core, harnesses in CI) — an owner decision, then S9
  only if it survives.
- **E — TCB (Nova play):** PARK beyond S1. The red-team graded the
  endpoint's value unproven, the uapi occupied by NVIDIA/Red Hat
  insiders with Vulkan Compute already announced, and the bit-identity
  oracle bar likely unachievable for a fresh SASS backend. S1 survives
  as cuda-oxide debugging value only.
- **E0 throughout:** cuda-oxide patch upstreaming (S1's graph paths depend
  on those patches being load-bearing anyway).

## 7. Guardrails (non-negotiable, from the recorded directives)

- Trusted-seam policy: stay on cuda-oxide+libcuda until the UMD exists;
  hardware-contract-first (the nouveau precedent — never RE `libcuda`).
- Spikes are timeboxed feasibility proofs, never commitments; no scope creep.
- Verification risk-tiered (2026-12-23); gates fail closed (a vacuous PASS
  is worse than a FAIL); NO Kani/cbmc on the laptop, fishtank always capped.
- d33b cleared for use since 2026-12-09 (the old "off-limits" constraint
  is obsolete — the authoritative statement lives in the org AGENTS.md);
  nothing multi-GB in /tmp; never multiple server instances.
- The Nova play is a gradient, not a blocker: every track ships value on
  today's seams; TCB reduction proceeds only where a step is independently
  shippable.

## 8. Sources

- `rust-gpu-stack-nova-play.md` (the GPU TCB strategy, 2026-12-23 capture).
- Project AGENTS.md/READMEs: tempura, dashi, navra, zeolite.
- ~500 OpenCode session histories (opencode-enmaas DB), mined 2026-12-23 by
  four agents: tempura strategic trail, dashi research program, navra+
  zeolite, GB10 labs. Key sessions cited inline where load-bearing: the
  nova-play interrogation (2026-12-03), the dashi founding (2026-12-21→23),
  the navra security campaign (2026-11-18), zeolite's Qwen MISSION COMPLETE
  (2026-12-11), the GB10 lab closeout (2026-12-11).
