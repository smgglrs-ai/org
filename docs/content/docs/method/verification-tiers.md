+++
title = "Verification Tiers"
description = "How much verification a change buys (the risk-tiered battery), and what a kernel's declared tier guarantees (Proven / Tested / Compiled)."
weight = 50
template = "docs/page.html"

[extra]
toc = true
math = true
+++

"Verification-first" fails as a policy when it means "everything gets the
strongest proof" — the strongest proof is unaffordable at everywhere-scale —
and it fails when it means "we care about verification" as a vibe. The org
runs two tier systems that make the economics explicit:

1. **The risk-tiered verification battery** — how much verification a
   *change* must buy, set by what the change touches.
2. **Kernel verification tiers** — what an *implementation* declares about
   itself, recorded and visible to users.

## Part I: the risk-tiered battery

Not every change warrants the full proof battery, and pretending otherwise
either blocks all velocity or breeds silent skips. The org tiers the
*verification effort* by what the change touches:

| Tier | Applies to | What it costs |
|------|-----------|---------------|
| **Tier 0 — full battery** | Protocols and wire formats, allocators and schedulers, packing roundtrips, novel integer machinery | Kani + Verus + TLA+ + property tests + differential gates, all green before merge |
| **Tier 1 — reference-gated** | Forwards and kernel numerics | Bit-exact equivalence against a standing external reference (the recorded fingerprint / nll must match) |
| **Tier 2 — bisect + probe** | Performance work, wiring, plumbing | An env switch that restores the old path, plus a probe gate on the new one |

Two rules keep the tiers honest:

- **Deferred proofs go to a tracked debt backlog** — never silent skips. If
  a Tier-0 change ships with a piece of the battery deferred, the debt is
  written down where a future session will find it (tempura keeps
  `docs/status/verification-debt.md`).
- **Empirical gates for numerics-touching work stay mandatory and FAIL
  CLOSED.** A vacuous PASS is worse than a FAIL, and an unrun harness is a
  vacuous pass — wire the gates into CI or do not claim them.

And the battery is **diff-scoped**: rounds pay for what they changed, merges
pay for everything once. A round touching two files runs the batteries those
two files participate in; a merge runs the full sweep. Measured on synthos:
487 harnesses, 4 hours, zero verdict flips between scoped and full runs.

## Part II: kernel verification tiers

Complementarily, every *kernel implementation* declares what it has actually
earned. This is tempura's mechanism, and the pattern any org project can
adopt for its equivalent of "kernels" (zeolite's pipeline stages, navra's
gates):

| Tier | Meaning | Requirements |
|------|---------|-------------|
| **Proven** | Kani proofs pass + DualPipeline equivalence | Safety proofs + numerical match to reference |
| **Tested** | DualPipeline equivalence only | Numerical match to reference, no formal proofs |
| **Compiled** | Type-checks against trait | Compiles, no equivalence data |

The pipeline computes `min(component tiers)` — a pipeline with one
`Compiled` kernel is tier `Compiled` regardless of how many `Proven` kernels
it contains. The weakest link determines the overall guarantee:

$$
\text{tier}_\text{pipeline} = \min(\text{tier}_A, \text{tier}_N,
\text{tier}_R, \text{tier}_M, \text{tier}_S)
$$

### What each tier guarantees

**Compiled** — the implementation satisfies the Rust type system: correct
signatures, correct data types. This guarantees nothing about correctness —
a function that returns all zeros is `Compiled`. Enough for: stubs,
work-in-progress kernels, backends waiting for hardware.

**Tested** — the implementation produces output numerically equivalent to
the CPU reference (within epsilon) across randomized test configurations.
This catches algorithmic bugs, precision issues, and format errors. Enough
for: GPU kernels validated against the proven CPU reference — the CPU
reference acts as the oracle.

**Proven** — Kani proves safety properties (no panics, no OOB) +
DualPipeline confirms numerical equivalence. The implementation cannot crash
AND produces correct output. Reserved for: production kernels and the
reference implementations themselves.

### The progression

$$
\text{Compiled} \xrightarrow{\text{add DualPipeline tests}} \text{Tested}
\xrightarrow{\text{add Kani proofs}} \text{Proven}
$$

| DualPipeline result | Kani result | Assigned tier |
|--------------------|-------------|--------------|
| Not run | Not run | Compiled |
| Passes within epsilon | Not run | Tested |
| Passes within epsilon | All harnesses pass | Proven |
| Fails (divergence > epsilon) | — | Cannot advance past Compiled |
| — | Harness failure (counterexample) | Cannot advance past Tested |

For a new backend (e.g., an NPU), the practical path is exactly this ladder:
implement the traits (Compiled, can test wiring) → run DualPipeline against
the CPU reference (Tested, production-ready) → write Kani harnesses (Proven).

### Rigor as measurement, not gate

A deliberate design choice: tiers don't block usage. You can run a Compiled
kernel in production — but the tier is recorded in the
[InferenceTrace](https://smgglrs-ai.github.io/tempura/docs/trace-tooling/)
and exposed in the API response metadata:

```json
{
  "choices": [...],
  "tempura": {
    "verification_tier": "proven",
    "trace_id": "abc123"
  }
}
```

Users can query `GET /tempura/v1/verified` for a per-kernel breakdown.
Operators see "this response was produced by a Tested pipeline" and can
route high-stakes requests to Proven instances; developers see "this kernel
is Compiled" and know what work remains; auditors see the verification
history across deployments. Making rigor visible instead of enforced gets
adoption without compromising transparency.

## Why both tier systems

The battery tiers answer *"is this change allowed to land?"* — a process
question, set by risk. The kernel tiers answer *"what does this artifact
claim about itself?"* — a product question, visible to users. Confusing the
two is how "verification-first" degrades into either theater (every change
runs everything, nothing ships) or marketing (the word "verified" on the
README, unbacked). The org keeps both explicit, both cheap to check, and
both anchored to records rather than assertions.

## Source code

- [`kernel-api/src/lib.rs`](https://github.com/smgglrs-ai/tempura/blob/main/kernel-api/src/lib.rs)
  — `VerificationTier` enum
- [`engine/src/pipeline.rs`](https://github.com/smgglrs-ai/tempura/blob/main/engine/src/pipeline.rs)
  — `KernelPipeline` tier aggregation
- [`server/src/api.rs`](https://github.com/smgglrs-ai/tempura/blob/main/server/src/api.rs)
  — `GET /tempura/v1/verified` endpoint

## See also

- [Bounded model checking](../bounded-model-checking/) — what Proven tier's
  Kani proofs cover
- [DualPipeline](../dual-pipeline/) — how Tested tier is achieved
- [Compositionality](../compositionality/) — proving graphs from proven
  components
