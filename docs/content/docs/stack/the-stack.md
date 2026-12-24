+++
title = "The Stack"
description = "Six layers from silicon to agents — what each project is, and why its trust boundary is where it is."
weight = 10
template = "docs/page.html"

[extra]
toc = true
+++

The org builds the layers of an AI stack where every trust boundary is either
open Rust with machine-checked proofs alongside it, or explicitly trusted and
validated differentially against a reference. The trust boundary placement is
the design decision — each layer below this one is either provable or
pinned to something external.

{% mermaid() %}
flowchart TD
    subgraph L7["AGENTS + ORCHESTRATION"]
        navra["navra — secure MCP gateway"]
    end
    subgraph L6["SERVING / INSPECTION"]
        tempura["tempura — bit-replayable inference engine"]
    end
    subgraph L5["TRAINING / SCIENCE"]
        dashi["dashi — bit-reproducible training rig"]
    end
    subgraph L4["GPU RUNTIME + TOOLCHAIN"]
        cuda["cuda-oxide — Rust CUDA toolchain (Nova play)"]
    end
    subgraph L3["DEVICE DRIVERS"]
        zeolite["zeolite — Intel NPU stack"]
    end
    subgraph L2["OPERATING SYSTEM"]
        synthos["synthos — verified microkernel"]
    end
    subgraph L1["FIRMWARE + SILICON"]
        base["trusted base"]
    end
    navra ~~~ tempura
    tempura ~~~ dashi
    dashi ~~~ cuda
    cuda ~~~ zeolite
    zeolite ~~~ synthos
    synthos ~~~ base
{% end %}

Read bottom-up, each layer shrinks the trusted base and raises the provable
surface above it:

## Firmware + silicon — the trusted base

Everything rests on hardware and firmware we cannot prove and do not own.
The method's answer is not to trust blindly but to *bound* the trust: this
layer is small, fixed, and validated differentially (everything above it is
checked against observable behavior through it). The Nova play's endpoint
is shrinking even this — TCB = GSP + silicon.

## synthos — the verified floor

A formally-verified microkernel OS: capability security, information-flow
control labels, user-space drivers. This is the floor of the stack because
every guarantee above it needs a floor that doesn't lie — Verus proofs on
the kernel objects (194 Verus modules, 951 Kani harnesses, 39 TLA+ specs).
[tempura](https://github.com/smgglrs-ai/tempura)'s determinism claims are
only as good as the OS that schedules its threads.

*Code: [smgglrs-ai/synthos](https://github.com/smgglrs-ai/synthos)*

## zeolite — device drivers as provable translations

An Intel NPU stack in Rust: a compiler emitting **byte-identical** blobs to
Intel's own NPU compiler (proven on a real 1.5B-parameter LLM — 382,447,808
machine words, zero differing) plus a drop-in `libze_intel_npu.so.1` Level
Zero driver validated bit-for-bit against Intel's UMD by the `l0diff`
differential harness. Drivers are where "trusted and validated against a
reference" lives: the reference is Intel's own binaries, never a
self-written stand-in.

*Docs: [smgglrs-ai.github.io/zeolite](https://smgglrs-ai.github.io/zeolite) ·
[code](https://github.com/smgglrs-ai/zeolite)*

## cuda-oxide — the GPU trusted seam

The org's fork of NVLabs' Rust CUDA toolchain: GPU kernels written in Rust,
with Lean 4 `#[verify]` proving kernel-level obligations (no OOB, disjoint
writes, no data race, uniform barriers) *inside the build* — proven bounds
checks are erased before PTX lowering. Today this is the trusted seam for
every GPU kernel tempura ships; the Nova play is the path to a 100% Rust
GPU stack.

*Code: [smgglrs-ai/cuda-oxide](https://github.com/smgglrs-ai/cuda-oxide) ·
[the Nova play](https://github.com/smgglrs-ai/org/blob/main/roadmap/rust-gpu-stack-nova-play.md)*

## dashi — training as a reproducible experiment

A deterministic training rig: same seed + world size + data sharding =
bit-identical runs. No autograd in the trust base — backward passes are
hand-written with fixed reduction orders, the same order-faithful discipline
as tempura's kernels. A run is *replayable*, so every observation about a
trained artifact is a fact about the artifact, not about the run. dashi
trains; tempura inspects.

*Docs: [smgglrs-ai.github.io/dashi](https://smgglrs-ai.github.io/dashi) ·
[code](https://github.com/smgglrs-ai/dashi)*

## tempura — serving with a record

An LLM inference engine + server: bit-replayable forward passes, Kani-proven
kernels, DualPipeline equivalence against llama.cpp-anchored references,
first-class InferenceTraces. The worked instance for the whole
[method curriculum](../method/) — and the project where the house style was
forged, incident by incident.

*Docs: [smgglrs-ai.github.io/tempura](https://smgglrs-ai.github.io/tempura) ·
[code](https://github.com/smgglrs-ai/tempura)*

## navra — agents that don't trust themselves

A secure agentic AI framework: MCP gateway, agent SDK, multi-agent flow
engine, unified behind capability-based security, information flow control,
and a 22-hook safety pipeline. The layer where the stack meets the least
trustworthy input it will ever process — other people's prompts. Verus
proves the IFC lattice; Kani proves the enforcement pipeline invariants
(168 proofs); every tool call passes the gates.

*Docs: [smgglrs-ai.github.io/navra](https://smgglrs-ai.github.io/navra) ·
[code](https://github.com/smgglrs-ai/navra)*

## The connective tissue

Three properties hold across every layer, and each project's record is where
you verify them:

- **Determinism** — bit-identical replay at every scale (a training run, a
  forward pass, a served token, a compiled blob, a booted OS).
- **External anchoring** — every equivalence claim is checked against
  something the project didn't write.
- **The record** — claims cite their gates; goals carry their falsifiable
  criteria. See [reading the record](reading-the-record/).

Read [the house style](house-style/) next for where these rules came from.
