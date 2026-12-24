+++
title = "Compositionality"
description = "Why proving individual operations proves the graph — and the assumptions that make this work."
weight = 30
template = "docs/page.html"

[extra]
toc = true
math = true
+++

## The composition question

The org's projects prove each kernel operation safe individually: attention,
RMSNorm, RoPE, MatMul in [tempura](https://github.com/smgglrs-ai/tempura);
struct-layout operations in
[zeolite](https://github.com/smgglrs-ai/zeolite); capability operations in
[synthos](https://github.com/smgglrs-ai/synthos). But a transformer layer
chains them together:

$$
\text{RMSNorm} \to W_Q, W_K, W_V \to \text{RoPE} \to \text{Attention} \to W_O
\to \text{Residual} \to \text{RMSNorm} \to \text{FFN} \to \text{Residual}
$$

Does proving each box individually prove the chain?

**Yes** — under a specific assumption that the architecture enforces. This
page explains the argument and its boundaries.

## The dimensional compatibility argument

The key property: if the output of operation $f$ has the right shape and
bounds for the input of operation $g$, and both $f$ and $g$ are individually
proven safe for their respective inputs, then $g \circ f$ is safe.

More precisely, define:

- $\text{Safe}(f)$: for all valid inputs $x$, $f(x)$ terminates without
  panics or out-of-bounds access
- $\text{Valid}(f)$: the set of inputs for which $f$ is safe
- $\text{Range}(f)$: the set of possible outputs of $f$

The composition is safe when:

$$
\text{Safe}(f) \land \text{Safe}(g) \land \text{Range}(f) \subseteq
\text{Valid}(g) \implies \text{Safe}(g \circ f)
$$

The first two conditions are proven by Kani per-operation. The third — that
the output of one operation is valid input for the next — is enforced by the
type system and the pipeline wiring.

## How the wiring enforces compatibility

tempura's `KernelPipeline` and the forward pass in `TransformerModel`
hardcode the wiring between operations. For a LLaMA-7B layer, every boundary
is dimensionally compatible:

| Operation | Input elements | Output elements |
|-----------|---------------|-----------------|
| RMSNorm(input) | $s \times 4096$ | $s \times 4096$ |
| MatMul(Q proj) | $s \times 4096$ | $s \times 4096$ |
| RoPE(Q) | $s \times 4096$ | $s \times 4096$ |
| Attention | $s \times 4096$ | $s \times 4096$ |
| MatMul(O proj) | $s \times 4096$ | $s \times 4096$ |
| Residual | $s \times 4096$ | $s \times 4096$ |
| RMSNorm(post) | $s \times 4096$ | $s \times 4096$ |
| MatMul(gate) | $s \times 4096$ | $s \times 11008$ |
| SiLU×gate | $s \times 11008$ | $s \times 11008$ |
| MatMul(down) | $s \times 11008$ | $s \times 4096$ |
| Residual(FFN) | $s \times 4096$ | $s \times 4096$ |

The dimensional invariants that make this work:

**RMSNorm output shape = input shape.** RMSNorm normalizes each token's
hidden vector in-place (conceptually — the implementation uses separate
input/output buffers of the same size).

**MatMul output = determined by weight shape.** $Q = X W_Q$ where $X \in
\mathbb{R}^{n \times d_{\text{model}}}$ and $W_Q \in \mathbb{R}^{d_\text{model}
\times d_\text{out}}$. The output shape is determined by the weight matrix,
loaded from the model file with known dimensions.

**RoPE preserves shape.** RoPE rotates pairs of elements in-place.

**Attention output shape = determined by parameters.** Given Q, K, V with
compatible dimensions (checked at the trait boundary), the output shape is $n
\times d_v$.

## What the type system gives us

Rust's type system enforces some of these invariants at compile time:

```rust
pub struct KernelPipeline<A, N, R, M, S> {
    pub attention: A,    // A: Attention
    pub rmsnorm: N,      // N: RMSNorm
    pub rope: R,         // R: RoPE
    pub matmul: M,       // M: MatMul
    pub sampler: S,      // S: Sampler
}
```

The generic parameters ensure that only types implementing the correct trait
can be used. The trait signatures define the input/output buffer
relationships:

```rust
pub trait Attention: Send + Sync {
    fn forward(
        &self,
        q: &[f32], k: &[f32], v: &[f32],
        output: &mut [f32],
        batch_size: usize, seq_len: usize, kv_len: usize,
        num_heads: usize, num_kv_heads: usize,
        head_dim: usize, scale: f32,
    ) -> Result<()>;
}
```

The buffer sizes must match the dimensional parameters — this is what the
Kani proofs verify.

## The argument, stated precisely

1. **Kani proves** each kernel operation is safe for all valid inputs within
   bounds.
2. **The forward pass** connects operations with buffers whose sizes are
   computed from the model configuration — a fixed set of dimensions loaded
   from the model.
3. **The output buffer of operation $i$** is allocated with the same
   dimension arithmetic used as the input buffer of operation $i+1$.
4. **Therefore**, the input to operation $i+1$ is always in the valid set
   that Kani proved safe.
5. **Therefore**, the composed forward pass is safe.

Step 3 is the critical assumption: the buffer allocation in the forward pass
must use exactly the dimensional arithmetic that the Kani proofs bound. This
is verified by code inspection and by running
[DualPipeline](../dual-pipeline/) on complete forward passes (which exercises
every connection). The same argument underlies Verus's end-to-end
composition proofs — tempura's `verus-verified/` crate re-declares the
critical structures and proves the composed pipeline properties deductively,
with drift detection keeping the proof declarations in sync with the source.

## What this does NOT prove

**Numerical correctness.** The composition argument proves safety (no
crashes), not correctness (right answer). Composing a safe-but-wrong attention
with a safe-but-wrong RMSNorm produces a safe-but-wrong forward pass.
DualPipeline catches this by comparing the composed output against a
reference.

**Cross-operation invariants.** Composition verifies buffer sizes, not value
ranges. A kernel that outputs values outside the expected range won't trigger
a dimension error but may cause downstream issues (e.g., softmax overflow).

**Beyond the bounds.** If individual proofs cover `seq_len <= 8` and the
composed forward pass runs with `seq_len = 2048`, the composition argument
holds only if the index arithmetic is the same form at both sizes. In
practice it is (linear indexing), but this is an assumption, not a proof.

## The fused-kernel extension

Graph-level traits (`FusedTransformerLayer`, NPU-shaped) let backends
implement entire layers as compiled blobs. The composition argument adapts:

- The backend implements the graph trait, which takes full layer inputs and
  produces full layer outputs.
- DualPipeline compares the fused output against the composition of
  individually-proven CPU operations.
- You lose per-operation trace granularity inside the fused block, but the
  I/O contract is verified: the composed output of individually-proven
  operations matches the fused output within epsilon.

This is the "compilation preserves semantics" argument from programming
language theory — applied to kernel fusion rather than code optimization.

## Source code

The worked instance lives in tempura:

- [`kernel-verify/src/composition.rs`](https://github.com/smgglrs-ai/tempura/blob/main/kernel-verify/src/composition.rs)
  — `CompositionVerifier` with `verify_transformer_layer`
- [`kernels/src/verification_manifest.rs`](https://github.com/smgglrs-ai/tempura/blob/main/kernels/src/verification_manifest.rs)
  — composition proof entry

## See also

- [Bounded model checking](../bounded-model-checking/) — how individual
  operations are proven
- [DualPipeline](../dual-pipeline/) — how numerical equivalence is verified
