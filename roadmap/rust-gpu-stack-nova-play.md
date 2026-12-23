# The Nova Play: toward a 100% Rust GPU inference stack

Analysis captured 2026-12-23 (session over the nova/cuda-oxide/zeolite question).
Grounded in local checkouts: `~/Code/github.com/NVIDIA/nova` (nova-test branch),
`~/Code/github.com/NVLabs/cuda-oxide`, `~/Code/github.com/smgglrs-ai/zeolite`,
and tempura's AGENTS.md.

---

## 1. The question

Could we do "the zeolite play" — a verified, Rust-native, clean-room driver stack
where only firmware + kernel driver are trusted — against NVIDIA? Is the CUDA
documentation complete enough?

**Short answer:** the strict zeolite play (translate an open-source UMD with line
citations, byte-diff against the original) has no NVIDIA counterpart, because
NVIDIA's userspace (`libcuda.so`, `libnvidia-*.so`) is exactly the part that's
closed. But the situation is better than that sounds: the missing pieces are
(a) a compute uapi in nova and (b) an open SASS compiler — and both have live
Rust lineages. The blocker is **engineering scale**, not information.

## 2. What nova actually is (verified in the checkout)

`~/Code/github.com/NVIDIA/nova` is **not** open-gpu-kernel-modules. It is the
upstream **rust-for-linux Nova driver** on the `nova-test` hardware-validation
branch (nightly rebase onto `drm-rust-next` + a test-infra overlay).

Present today (`drivers/gpu/nova-core/`, all Rust): GSP/FSP/Falcon boot, MMU,
vbios, irq, timer, debugfs, live-hardware selftests at probe, and an auxbus API
(`api.rs` exposes `gsp_static_info`, `spec`, `bar1_size` — that's the whole
surface). The FSP/MCTP code is **GB10/DGX-Spark-specific**; nova-core's bootstrap
hardware is GB10-class.

**nova-drm uapi (`drivers/gpu/drm/nova/`): exactly three ioctls** —
`NOVA_INFO`, `NOVA_GEM_CREATE`, `NOVA_GEM_INFO`. Version `0.0.0`, header
literally named `nova_drm_unstable.h`. Missing: VM bind, channels/GPFIFO,
pushbuffer submission, syncobjs, fences — the entire compute path. The driver
self-describes as "NVIDIA Graphics and Compute"; the compute half is 0% present.

**CI reality:** the in-repo workflow is `blossom-ci.yml` — NVIDIA's internal
Jenkins bridge on self-hosted runners. `/build` restricted to three named actors;
the README states no PRs from external collaborators (runner security policy).
Test cluster covers Turing, Ampere, Blackwell. The realistic contribution loop
is the standard kernel mailing list (drm-rust-next), with the Nova developers
validating internally. `nova-test` is force-pushed nightly — the durable
substrate is `drm-rust-next`.

## 3. The shape mismatch with zeolite

| Zeolite (Intel NPU) | NVIDIA analog | Status |
|---|---|---|
| UMD open source (MIT) → 1:1 translation with line citations | `libcuda.so` + `libnvidia-*.so` | **Closed** — the thing zeolite translated doesn't exist in open form |
| Kernel driver + firmware trusted | GSP firmware + KMD trusted | Fine — same trust shape |
| Fixed, small ABI, `l0diff` byte-gate | CUDA Driver API | Documented, but it's the easy 10% |

## 4. Is CUDA documentation complete enough?

| Layer | Missing knowledge? | Does RE-to-docs help? |
|---|---|---|
| CUDA Driver API | No — fully documented | Pointless |
| KMD contract (ioctls, RM controls, channels) | No — **MIT in open-gpu-kernel-modules** | Pointless — the "docs" already exist as source |
| PTX ISA | No — public spec | Pointless |
| ptxas codegen quality | Yes, but… | **Wrong tool** — spec is public; missing piece is engineering, not knowledge. RE can't extract register-allocation heuristics into an implementable doc |
| libcuda orchestration (contexts, module load, JIT dispatch) | Yes | Partially — behavioral, not interface; the "spec" is millions of RM-call sequences |
| GSP RPC semantics | Partially | The genuine RE target — and nouveau already did/is doing this work in the open |

Key insight: the two-room clean-room method (Compaq/Phoenix BIOS) solves
**information asymmetry** and shields against copyright claims — but NVIDIA's
situation isn't an information problem. The genuinely undocumented surface is
small because the KMD is open. Clean-room procedure doesn't fix scale.

Legal caveats that survive the clean-room procedure: **patents** (GPU compute is
a minefield), **trade secrets / EULA** (driver EULA restricts RE; *Sega v.
Accolade* / *Sony v. Connectix* preemption helps but isn't total), and
**DMCA §1201** — `libcuda.so` is observable without circumvention, but the
signed/encrypted **GSP firmware is exactly a §1201-protected boundary**.

**The precedent:** nouveau/NVK never reverse-engineered `libcuda`. They went
*around* the blob — RE'ing the hardware interface (registers, classes), the
small stable spec-able surface — and let the closed software become irrelevant.
Successful plays re-spec the **hardware contract**, not the **software behavior**.

## 5. What cuda-oxide contributes

`cuda-bindings/src/dyn_load.rs` hardcodes `libcuda.so.1` — the entire runtime
is safe Rust wrappers around dlopened closed blobs. So: **zero help on the
driver side**, exactly as tempura's TCB policy states. But:

1. **It draws the closed-surface boundary crisply, in Rust** — NVIDIA's own
   Apache-2.0 enumeration of the minimal driver-API envelope a real compute
   stack needs. This is the requirements list for any future UMD.
2. **It's dismantling the ptxas wall from the inside:**
   - SIMT path (Rust → LLVM → PTX): open Rust (`llvm-export`, `nvvm-transforms`),
     but PTX→SASS still runs through ptxas/libNVVM/nvjitlink (closed).
   - Tile path (cutile-rs): Tile IR → **cubin directly**, SASS-only lowerings
     with no PTX stage (tempura hit this: cutile's silu lowering is cubin-only,
     MUFU.RCP+FFMA.RM, unexpressible in PTX). The existence proof that ptxas
     is replaceable, from NVLabs themselves.
3. **Lean 4 `#[verify]`** proving `no_oob_idx` / `disjoint_writes` /
   `no_data_race` / `uniform_barriers` inside the cuda-oxide build, with proven
   bounds checks erased before PTX lowering. First verified kernel:
   `quantize_q8_1` (2026-11-28). Recipe in `kernels/AGENTS.md`.

**TCB accounting with cuda-oxide:**

| Component | Status |
|---|---|
| Runtime wrappers (cuda-core/async) | Open Rust, memory-safe |
| SIMT compiler front half (Rust→PTX) | Open Rust/LLVM, Lean-verifiable |
| SIMT back half (PTX→SASS via ptxas) | **Closed, trusted** |
| Tile backend (IR→cubin) | Open Rust, partial direct-SASS |
| Driver (`libcuda.so`) | **Closed, trusted** — untouched by cuda-oxide |
| Hardware | Trusted, always |

## 6. What hardware buys (RTX 5090 + GB10)

Generic: an **oracle** (side-by-side byte-diff vs `libcuda` on the same silicon —
the `l0diff` pattern), **observability** (strace the ioctl stream, instrument the
open KMD's RM RPC traffic — instrumentation, not RE), and **SASS validation**
(emit SASS from your own backend, diff vs ptxas — how NVK's nak was built).

**RTX 5090 (fishtank):** GSP-driven — RM lives in firmware, the open kernel
module is a thin RPC relay. That's the *favorable* configuration for a clean-room
play: the surface to reimplement is a thin, header-documented contract. tempura
already has deep sm_120a knowledge in-house (hand-written PTX, mmq kernels).

**GB10 (DGX Spark):** nova-core's uapi defines `NOVA_DRM_ARCHITECTURE_BLACKWELL_
GB10X`/`GB20X`; FSP/MCTP code is GB10-specific. **GB10 is the first-class citizen
of the exact play we're discussing** — the reference platform NVIDIA's nova-test
CI runs on. An open Arm64 platform, fitting tempura's aarch64 work and the
zeolite-adjacent edge story. With the hardware you can develop against nova-core
without the internal CI.

What hardware does **not** fix: the missing compute uapi, ptxas (construction,
not validation), patent/EULA exposure.

## 7. NVK / NAK facts (the proof of concept)

- **NVK** = open-source Vulkan driver for NVIDIA GPUs in Mesa (userspace, talks
  to nouveau KMD). Vulkan 1.4 conformant, Turing→Blackwell, mainline in distros.
  Written in **C**.
- **NAK** = its shader compiler, written in **Rust**, SPIR-V → native SASS
  directly (no ptxas, no PTX). In production for graphics.
- Long-term plan in Mesa-land: drivers like NVK run on nova-core's interface
  once it matures.
- It's graphics-shaped, not CUDA-shaped — a compute successor is "NVK's
  architecture + a CUDA-shaped API + compute scheduling," the unclaimed territory.

## 8. The 100% Rust stack

```
┌─────────────────────────────────────────────────────────────┐
│  tempura (engine + server + CLI)                     Rust ✅ │  exists
├─────────────────────────────────────────────────────────────┤
│  kernel-api / kernels layer                          Rust ✅ │  exists
│    (traits, CPU SIMD, verification contracts)                │
├─────────────────────────────────────────────────────────────┤
│  GPU runtime / UMD                                   Rust 🔨 │  ← the zeolite play
│    (the "libcuda" role: contexts, memory, channels,          │
│     module load, launch, sync)                               │
├─────────────────────────────────────────────────────────────┤
│  GPU compiler: Rust/Tile-IR → SASS                   Rust 🔨 │  ← the NAK/cutile play
│    (the "ptxas" role)                                        │
├─────────────────────────────────────────────────────────────┤
│  Kernel driver (nova-core + nova-drm)                Rust ✅ │  exists, compute uapi missing
│    (channels, VM, GEM, exec, fences)                         │
├─────────────────────────────────────────────────────────────┤
│  GSP firmware                                        ⬛ blob │  trusted, always
├─────────────────────────────────────────────────────────────┤
│  Silicon                                             ⬛ hw   │  trusted, always
└─────────────────────────────────────────────────────────────┘
```

- **UMD (the gap):** a Rust crate owning the driver-API envelope (cuda-oxide
  already enumerates it) implemented over nova-drm ioctls instead of
  `dlopen("libcuda.so.1")`. Acceptance gate already invented: tempura's
  bit-identity discipline — same kernels, same seeds, byte-identical logits vs
  the libcuda path on the same 5090. Spec sources all open (Driver API docs,
  RM headers in open-gpu-kernel-modules, cuda-oxide's envelope). "Only" a few
  tens of thousands of lines *because GSP does the heavy lifting below it*.
- **Compiler:** extend NAK-lineage or cutile-rs to full compute coverage;
  tempura's kernels become the test corpus; Lean `#[verify]` slots in here —
  provably safe GPU kernels, not conventionally-tested ones.
- **What remains non-Rust:** GSP firmware (same status as zeolite's NPU
  firmware — trusted, validated behaviorally, never proven), silicon, and the
  trusted toolchain (rustc/LLVM, Lean kernel) — the trusted base of every Rust
  program everywhere.

**TCB delta:** today tempura's GPU TCB = `libcuda` + `ptxas` + GSP + silicon.
In the full Rust stack: **GSP + silicon, full stop.**

## 9. Realistic build order (honest: years, each step ships independently)

1. **Now:** stay on cuda-oxide + libcuda (trusted-seam policy); keep
   Lean-verifying kernels through the cuda-oxide build — every verified kernel
   ports for free later.
2. **Near:** stand up the 5090 differential harness (bit-identity vs libcuda)
   so every future component has an oracle from day one.
3. **Middle:** contribute the missing nova-drm uapi upstream
   (VM bind → channels → exec → sync) — the gating layer and the
   highest-leverage Rust anyone could write. Finite, known work; nouveau did it
   once in C; the hard part (GSP bring-up) is already done. Goes through the
   drm-rust-next mailing list, not the internal CI.
4. **Then:** the UMD, differential-gated against the harness; cutile-rs as the
   SASS path; ptxas retired last.
5. **Fallback that doesn't wait:** nouveau's compute uapi exists today on
   GSP-driven Blackwell (what NVK runs on) — build the UMD against nouveau now,
   port to nova-drm when its uapi catches up. API envelope and 5090 oracle stay
   identical across both.

Weakest link: step 3, dependent on upstream nova momentum we don't control —
which is exactly why contributing to it is the play.

## 10. Sources examined

- `~/Code/github.com/NVIDIA/nova` — README.md (nova-test branch mechanics),
  `drivers/gpu/nova-core/` (api.rs, driver.rs, selftest.rs, uapi GB10X/GB20X),
  `drivers/gpu/drm/nova/driver.rs` (the three ioctls),
  `.github/workflows/blossom-ci.yml`, `target-gpu-arch.txt`.
- `~/Code/github.com/NVLabs/cuda-oxide` — README.md (component table),
  `cuda-bindings/src/dyn_load.rs` (libcuda.so.1), ptxas/libNVVM references
  throughout `llvm-export`/`nvvm-transforms`, `nvjitlink-sys`.
- `~/Code/github.com/smgglrs-ai/zeolite/TRANSLATION_PLAN.md` — the hard rules
  (no stand-ins, line citations, pinned layouts, byte-diff gates) the above
  maps onto.
- tempura `AGENTS.md` — TCB policy (cuda-oxide PTX codegen + hardware as
  trusted infrastructure), Lean `#[verify]` recipe, sm_120a kernel inventory.
