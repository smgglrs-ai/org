# The lab

Three hosts, one control plane. The topology and protocol below are
published; live lease state stays on the control-plane machine.

| Host | Role | Use for |
|---|---|---|
| **control-plane laptop** | control + dev + Intel NPU | session control, dev builds, git, boards — and Lunar Lake NPU (zeolite's target) |
| **fishtank** | x86_64 compute | RTX 5090 benches, ppl gates, model serving, and all Kani/Verus-heavy verification — always under a memory cap + timeout |
| **GB10 cluster** (3× DGX Spark) | aarch64 + NVIDIA compute | aarch64 builds, tensor-parallel/fabric work, cross-node experiments |

## Resource protocol

Before starting a heavy job on a compute host, **claim it**. A live claim
means coordinate with the holder — never stack a second heavy job on the
same resource. Claims are TTL'd lock directories with holder, contact, and
note; expired claims are reclaimable. The `lab` script that implements this
lives on the control-plane machine (local-only); the rules:

1. Claim before compute. Light probes need no claim.
2. Verification-heavy jobs run on compute hosts only, always capped
   (`systemd-run --user -p MemoryMax=32G -p MemorySwapMax=0`, `ulimit -v`
   fallback) — an uncapped solver has taken down shared hosts before.
3. Never run multiple heavy instances on one host; never stage multi-GB
   files in `/tmp` (tmpfs is RAM).
4. Long runs are deadline-capped with recorded partials — a recorded
   partial beats an unfinished run.

## Operating practices

- **Verification is risk-tiered** (org policy, full text in the
  [tempura repo](https://github.com/smgglrs-ai/tempura/blob/main/AGENTS.md)):
  full proof batteries where proofs pay (protocols, allocators, packing,
  state machines), reference gates for numerics, bisects for plumbing —
  and deferred proofs are tracked debt, never silent skips.
- **Spikes are timeboxed feasibility proofs**, never commitments; negative
  results are recorded as findings.
- **Gates fail closed** — a vacuous PASS is worse than a FAIL.
