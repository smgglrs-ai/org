+++
title = "Smgglrs AI"

[extra]
lead = 'Verified Rust systems software — from silicon to agents. Every trust boundary is either open Rust with machine-checked proofs alongside it, or explicitly trusted and validated differentially against a reference. Same input + seed = bit-identical result: a training run, a forward pass, a served token, a compiled blob, a booted OS.'
url = "/docs/method/"
url_button = "Learn the method"
repo_version = "GitHub"
repo_license = "Open-source"
repo_url = "https://github.com/smgglrs-ai"

[[extra.menu.main]]
name = "Method"
section = "docs"
url = "/docs/method/"
weight = 5

[[extra.menu.main]]
name = "Stack"
section = "docs"
url = "/docs/stack/"
weight = 10

[[extra.menu.main]]
name = "Record"
section = "docs"
url = "/docs/stack/reading-the-record/"
weight = 15

# ── The pillars ──

[[extra.list]]
title = "The method"
content = "The house verification discipline, taught: bounded model checking, reading Kani harnesses, compositionality, DualPipeline, verification tiers — with <a href='https://github.com/smgglrs-ai/tempura'>tempura</a> as the worked instance."

[[extra.list]]
title = "The stack"
content = "Six layers, one house style — <a href='https://github.com/smgglrs-ai/synthos'>synthos</a> (verified OS) up to <a href='https://github.com/smgglrs-ai/noren'>noren</a> (secure agents) — and why each layer's trust boundary is where it is."

[[extra.list]]
title = "The record"
content = "How to read the org: roadmap → issues → docs/status → history. Status claims cite their verification; goals carry their falsifiable criteria."

# ── The projects ──

[[extra.showcase]]
title = "The projects"
subtitle = "Five Rust systems, one discipline"
description = "Each project applies the method to a different layer of the AI stack. The proof surface is part of the product."
items = [
  { title = "tempura", text = "LLM inference engine + server — the verified-native alternative to llama.cpp / vllm. Kani, Verus, TLA+, DualPipeline, Lean #[verify] on GPU kernels. <a href='https://smgglrs-ai.github.io/tempura'>docs</a>" },
  { title = "dashi", text = "Deterministic training rig: same seed + world size + sharding = bit-identical runs. dashi trains, tempura inspects. <a href='https://smgglrs-ai.github.io/dashi'>docs</a>" },
  { title = "zeolite", text = "Intel NPU stack: a Rust NPU compiler emitting byte-identical blobs to Intel's own, plus a drop-in Level Zero driver validated bit-for-bit against the UMD. <a href='https://smgglrs-ai.github.io/zeolite'>docs</a>" },
  { title = "noren", text = "Secure agentic AI framework: MCP gateway, agent SDK, flow engine with infrastructure-enforced security. Verus-verified IFC lattice. <a href='https://smgglrs-ai.github.io/noren'>docs</a>" },
  { title = "synthos", text = "Formally-verified microkernel OS: capability security, IFC labels, user-space drivers. The floor of the stack. <a href='https://github.com/smgglrs-ai/synthos'>repo</a>" },
  { title = "cuda-oxide", text = "The Rust CUDA toolchain (fork of NVLabs') — the trusted seam today; the Nova play shrinks the TCB over time. Lean #[verify] inside the kernel build. <a href='https://github.com/smgglrs-ai/cuda-oxide'>repo</a>" },
]

+++
+++
title = "x"
BAD-TOML-[[[
+++
broken front matter
