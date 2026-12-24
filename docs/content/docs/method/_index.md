+++
title = "The Method"
description = "The house verification discipline: bounded model checking, Kani harnesses, compositionality, DualPipeline, verification tiers."
sort_by = "weight"
weight = 10
template = "docs/section.html"

[extra]
toc = true
+++

Every project in the org ships machine-checked proofs alongside production
code — [Kani](https://model-checking.github.io/kani/) for bounded safety,
[Verus](https://github.com/verus-lang/verus) for unbounded deductive
properties, TLA+ for state machines, differential harnesses for equivalence
against external references. This section teaches the method those tools
serve, not just the tools themselves.

The worked instance throughout is
[tempura](https://github.com/smgglrs-ai/tempura) — the inference engine where
the method was developed — but the discipline is org-wide: dashi proves its
gradient gates, zeolite proves its layout pins, navra proves its IFC lattice,
synthos is proof-first by construction.

Read in order the first time:

1. [Bounded model checking](bounded-model-checking/) — what Kani proves, and
   what "all inputs" means within bounds
2. [Reading Kani harnesses](reading-kani-harnesses/) — an annotated walkthrough
   of a real proof
3. [Compositionality](compositionality/) — why proving individual operations
   proves the graph
4. [DualPipeline](dual-pipeline/) — empirical equivalence testing, and why the
   reference must come from outside
5. [Verification tiers](verification-tiers/) — how much verification a change
   buys, and what a kernel's declared tier guarantees

For tempura's domain curriculum (math → hardware → kernel math → serving), see
the [tempura Learn track](https://smgglrs-ai.github.io/tempura/docs/learn/).
