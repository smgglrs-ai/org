+++
title = "DualPipeline"
description = "Empirical equivalence testing — what formal proofs miss, how runtime comparison catches it, and why the reference must come from outside."
weight = 40
template = "docs/page.html"

[extra]
toc = true
math = true
+++

## The gap formal proofs leave

[Kani](../bounded-model-checking/) proves *safety*: no panics, no
out-of-bounds access, no integer overflow. It does not prove *numerical
accuracy*: that the GPU attention kernel produces the same output as the CPU
reference, that a quantized matmul stays within its error bounds, that a
byte-identical reimplementation really is byte-identical.

Two implementations can both be safe yet produce different numbers. This
happens routinely:

- **Different reduction order.** CPU adds left-to-right; GPU adds in a tree
  pattern. With f32, $(a + b) + c \neq a + (b + c)$ at the limits of
  precision.
- **Different precision.** f16 matmul accumulating in f32 vs f32 throughout.
- **Implementation bugs.** A kernel that applies RoPE to the wrong dimension
  pair — no crash, wrong output.

DualPipeline fills this gap by running two implementations on identical
inputs and comparing outputs.

## How it works

```
Token IDs + seed
       │
       ├──→ Pipeline A (e.g., CPU reference)  ──→ InferenceTrace A
       │
       └──→ Pipeline B (e.g., CUDA kernels)   ──→ InferenceTrace B

Compare traces layer-by-layer, token-by-token
```

Both pipelines receive the same token IDs, the same model weights, and the
same random seed. In tempura — the worked instance — they produce structured
[InferenceTraces](https://smgglrs-ai.github.io/tempura/docs/trace-tooling/),
and the comparison examines three levels:

### Per-layer comparison

For each transformer layer, compare the pre-normalization and
post-normalization statistics:

$$
\Delta_{\text{layer}} = \max_i |a_i - b_i|
$$

where $a_i$ and $b_i$ are the statistics (mean, variance, max absolute value)
of layer $i$'s activations in pipelines A and B.

### Logits comparison

After the final layer, compare the output logit distributions:

$$
\Delta_{\text{logits}} = \sqrt{\sum_j (z^A_j - z^B_j)^2}
$$

This L2 distance measures how far the two implementations diverge in their
token predictions.

### Token comparison

With deterministic sampling (same seed, same RNG), the same logits produce
the same token. A token mismatch means the logit distributions diverged
enough to cross a sampling boundary — a significant discrepancy.

## Epsilon thresholds

Exact equality is the wrong standard for floating-point comparison. Two
correct implementations of the same math will differ at the precision limit.
The question is: how much difference is acceptable?

| Comparison | Typical epsilon | Why |
|-----------|----------------|-----|
| CPU vs CPU (same code) | 0.0 | Identical algorithms → identical output |
| Elementwise ops (RoPE, norm step) | $\sim 10^{-7}$ | One or two fp operations per element (f32 machine epsilon) |
| Reductions (softmax, sum-of-squares) | $\sim 10^{-6}$ | Summing $d$ values accumulates roundoff $\propto \sqrt{d} \cdot \epsilon_{\text{machine}}$ |
| Matrix multiplication | $\sim 10^{-5}$ | Inner dimension $k$ accumulates $k$ multiply-adds |
| Full forward pass (32 layers) | $\sim 10^{-4}$ | Errors compound across layers; normalization prevents unbounded growth |
| CPU vs GPU (f32) | 1e-4 | Different reduction order → different rounding |
| f32 vs f16 KV cache | 1e-3 | Half-precision loses mantissa bits |
| Float vs quantized (Q4K) | 1e-2 | 4-bit quantization introduces systematic error |

The epsilon reflects the *expected* numerical divergence, not a quality
threshold. A pass means "the implementations agree within the precision of
the lower-precision one."

## The reference must come from outside

DualPipeline's central limitation: **if both implementations are wrong the
same way, it sees no divergence.** A reference implemented by the same hand
as the code validates nothing except its author's beliefs.

This is the org's founding correction (2026-10-30): *gates anchor to external
ground truth — never a self-written reference.* Concretely:

- tempura's quantization kernels are cross-validated against **llama.cpp
  itself** — C-generated reference vectors produced by running the real
  upstream code (`tests-ggml/`), not a Rust re-implementation of what the
  translation was *supposed* to do.
- zeolite validates its driver against **Intel's actual UMD** — every return
  code, struct byte, and DMA payload — and its compiler against Intel's
  release-wheel blobs, 382 million machine words, zero differing.
- Architecture questions anchor to the **model's HuggingFace config and
  reference code**; llama.cpp is a cross-check, not an authority — "we can
  diverge from llama.cpp if they do things wrong."

Inside one repo, DualPipeline proves *equivalence between two arms*. Which
arm deserves trust is decided by what each arm is anchored to.

## What DualPipeline catches

**Precision loss from GPU parallelism.** GPU kernels often reduce in a tree
pattern; the tree order differs from sequential order, producing different
f32 results. DualPipeline detects when divergence exceeds the expected
precision loss.

**Quantization accuracy.** Is int4 matmul "close enough" to f32? DualPipeline
gives a precise answer: the max absolute difference and L2 distance between
the quantized and full-precision outputs.

**Implementation bugs that are safe but wrong.** A kernel that swaps the Q
and K inputs to attention will not crash (both are the same shape) but will
produce wrong outputs. DualPipeline catches this immediately.

**Regression detection.** After a kernel optimization, run DualPipeline to
verify the output hasn't changed beyond the expected precision. This is the
floating-point equivalent of a regression test.

## What DualPipeline does not catch

**Bugs present in both implementations.** If the CPU reference has a bug and
the GPU implementation faithfully reproduces it, DualPipeline sees no
divergence. This is why Kani proofs and property tests exist — they check
properties of individual implementations, not just agreement between two.

**Input-dependent failures.** DualPipeline uses random inputs. A bug
triggered only by specific value patterns may be missed. Kani covers the
input-independent safety properties.

**Performance regressions.** DualPipeline compares outputs, not execution
time.

## Fail closed

An empirical gate that can silently pass vacuously is worse than no gate.
Two rules follow:

- **A missing member of a comparison is a FAIL.** tempura's ppl-gate harness
  once computed a PASS while one arm had never run — the joiner refused
  nothing because nothing was there to refuse. Since then, every pairing
  fails closed: a missing record, a mismatched git SHA, a different model
  hash — all refuse the verdict.
- **An unrun harness is a vacuous pass.** If the gate isn't wired into CI,
  it isn't a gate. The ppl records carry the active bisect environment, so a
  PASS computed on a bisected arm is printed as such.

{% gate(verdict="PASS", title="ppl gate — Llama-3.1-8B Q4_K_M, 32 chunks") %}
tempura/CUDA vs llama.cpp/CUDA ratio **0.9974x** (gate 1.10), tempura/CPU vs
llama/CPU ratio 0.9989x, 0 NaN, all four arm records agree on git SHA +
model + corpus hash. Runs on every merge class of change.
{% end %}

## Using it

In tempura, DualPipeline is runnable from user code, the API, and CI:

```rust
let runner = DualPipelineRunner::new(1e-4);
let report = runner.compare_attention(
    "CPU vs GPU",
    &CpuAttention,
    &CudaAttention::new()?,
    &configs,
);
assert!(report.pass);
```

Via the API: `POST /tempura/v1/compare` with token IDs + seed returns the
per-layer max-abs-diff, logits L2 distance, token match, and a verdict —
a `"divergent"` result names the first layer that exceeded threshold, the
starting point for debugging.

A specialized variant (`BatchInvariantVerifier`) runs the same prompt solo
and inside different batch compositions, asserting bit-identical output —
proving that batching doesn't leak state between sequences.

## Source code

- [`kernel-verify/src/lib.rs`](https://github.com/smgglrs-ai/tempura/blob/main/kernel-verify/src/lib.rs)
  — `DualPipelineRunner` with compare methods per kernel trait
- [`engine/src/dual_pipeline.rs`](https://github.com/smgglrs-ai/tempura/blob/main/engine/src/dual_pipeline.rs)
  — server-level pipeline comparison
- [`engine/src/batch_invariant.rs`](https://github.com/smgglrs-ai/tempura/blob/main/engine/src/batch_invariant.rs)
  — batch isolation verification
- [`tests-ggml/`](https://github.com/smgglrs-ai/tempura/tree/main/tests-ggml)
  — the C-generated llama.cpp reference vectors (the external anchor)

## See also

- [Bounded model checking](../bounded-model-checking/) — proves safety
  properties Kani handles
- [Verification tiers](../verification-tiers/) — how DualPipeline results
  determine tier assignment
