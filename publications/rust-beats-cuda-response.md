# Response article (staged): "What 'Rust beats CUDA' actually means, measured"

Status: OUTLINE STAGED — timed to VectorWare's inference-benchmark post (they named
training/inference as their next target; when it lands, they enter tempura's
lane). Analysis verified 2026-12-24; the primary sources and grades live in the
session record.

## The trigger context (verified 2026-12-24)

- The claim: VectorWare's modified hyalite beat CUDASW++ 4.0 by 3-18% kernel-time
  GCUPS on 5 GPUs — REAL but in the friendliest workload class (integer DP,
  branch-light, no tensor cores); source unpublished; the edge is 3% on mature
  silicon (A100 untuned) and CUDASW++ wins at 1 query.
- "No unsafe" is a memory-safety claim wearing a correctness costume. tempura's
  mxf4 store-mapping bug produced all-NaN logits AT FULL SPEED in safe code and
  passed every uniform-data test; only a random-data CPU reference caught it.
- VectorWare = the rust-gpu/rust-cuda ecosystem (adjacent to cuda-oxide),
  watching Lean 4. Track their inference post.

## The outline

1. The claim, precisely (kernel-time GCUPS, 20-query batching, unpublished
   source, 3% untuned on A100).
2. Why Smith-Waterman is the friendliest possible workload (SWIPE inter-sequence
   parallelism maps perfectly onto warps; zero tensor-core content).
3. What we measure running Rust-generated kernels in a real LLM engine — prefill
   9860 vs llama.cpp 10077 tok/s pp128 (~0.98x, fingerprint-pinned deterministic);
   the q4k/q6k mmq + kpar8 classes bit-identical per-row; where Rust-native wins
   (JIT specialization, per-k_pad sited GEMVs) and where the wall is (ptxas,
   SASS-only lowerings, the capture race that needed a v2/v3 patch).
4. Safe != correct — the NaN-at-full-speed bug that passed every gate; the
   Lean-verified quantize_q8_1/greedy-argmax machinery as the actual answer.
5. The honest trade table (portability, one codebase, agent-writability,
   race-freedom VS tensor-core GEMM, ptxas-class scheduling, toolchain maturity).
6. Close: "Rust doesn't beat CUDA. Verified Rust-native kernels at CUDA parity,
   with proofs, is the actual prize."

Publishing: the org channel + HN-shaped post; RustConf 2027 talk (VectorWare
presented at RustConf 2026 — same stage).
