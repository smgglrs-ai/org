# smgglrs-ai

**Verified Rust systems software — from silicon to agents.**

We build the layers of an AI stack where every trust boundary is either
open Rust with machine-checked proofs alongside it, or explicitly trusted
and validated differentially against a reference. Determinism and
verification are the product: same input + seed = bit-identical result, at
every layer — a training run, a forward pass, a served token, a compiled
blob, a booted OS.

## The stack

```
┌──────────────────────────────────────────────────────────────┐
│ AGENTS + ORCHESTRATION     noren    — secure MCP gateway     │
│ SERVING / INSPECTION       tempura  — bit-replayable engine  │
│ TRAINING / SCIENCE         dashi    — bit-reproducible rig   │
│ GPU RUNTIME + TOOLCHAIN    cuda-oxide → the Nova play        │
│ DEVICE DRIVERS             zeolite (Intel NPU) / nova (NVIDIA)
│ OPERATING SYSTEM           synthos — verified microkernel    │
│ FIRMWARE + SILICON         trusted base                      │
└──────────────────────────────────────────────────────────────┘
```

## Projects

| Project | What it is | Proof surface |
|---|---|---|
| [tempura](https://github.com/smgglrs-ai/tempura) | LLM inference engine + server — aims to be the verified-native alternative to llama.cpp / vllm; today: llama.cpp-class single-tenant performance with reference-anchored parity on Llama-3.1-8B | Kani, Verus, TLA+, DualPipeline, Lean `#[verify]` on GPU kernels |
| [dashi](https://github.com/smgglrs-ai/dashi) | Deterministic training rig for interpretability research — dashi trains, tempura inspects | Kani, Verus, TLA+, finite-difference gradient gates |
| [zeolite](https://github.com/smgglrs-ai/zeolite) | Intel NPU stack: a Rust NPU compiler + drop-in Level Zero driver, byte-identical to Intel's blobs | `l0diff` differential harness, Kani, Verus |
| [noren](https://github.com/smgglrs-ai/noren) | Secure agentic AI framework: MCP gateway, agent SDK, flow engine with infrastructure-enforced security | Verus-verified IFC lattice, Kani, TLA+, adversarial audits |
| [synthos](https://github.com/smgglrs-ai/synthos) | Formally-verified microkernel OS: capability security, IFC labels, user-space drivers | Verus 194, Kani 951, TLA+ 39 |
| [cuda-oxide](https://github.com/smgglrs-ai/cuda-oxide) | Our fork of NVLabs' Rust CUDA toolchain (the trusted seam today; see the Nova play) | Lean `#[verify]` inside the kernel build |

## This repository

The org's institutional channel:

- [`roadmap/`](./roadmap) — strategic direction:
  [`stack-roadmap.md`](./roadmap/stack-roadmap.md) (the goal ladder,
  backward analysis, epics, research spikes) and
  [`rust-gpu-stack-nova-play.md`](./roadmap/rust-gpu-stack-nova-play.md)
  (the path to a 100% Rust GPU stack — TCB = GSP + silicon).
- [`lab/`](./lab) — the lab topology and resource protocol.
- [`publications/`](./publications) — papers and blog posts. A publication
  here is a reproducible claim: artifacts, seeds, and gates included.
- [`docs/`](./docs) — the org learning site, deployed at
  [smgglrs-ai.github.io/org](https://smgglrs-ai.github.io/org): the
  [method curriculum](https://smgglrs-ai.github.io/org/docs/method/) (the
  house verification discipline, taught) and the stack pages.

Work tracking: GitHub issues with a [ Projects board](https://github.com/orgs/smgglrs-ai/projects/2)
across the org's repos. Each project keeps its own `AGENTS.md` (policy) and
`docs/status/` (session narrative with measurements).
