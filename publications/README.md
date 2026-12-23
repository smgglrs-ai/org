# Publications

A publication in this org is a **reproducible claim**: a write-up plus the
artifacts (code, seeds, recorded runs) that back it, tied to the commit that
produced them. Findings that gate on determinism or bit-identity cite the
gate that proved them.

## Planned first writes

- *Byte-identical NPU compilation* — zeolite reproducing Intel's 1.5 GB
  Qwen2.5-1.5B workload blob bit-for-bit (`vpux-diff`), and why the
  two-room translation method got there.
- *Bit-reproducible training* — dashi's replay gate: a grokking transition
  captured, then replayed bit-identically across processes and hosts.
- *Prefill parity with llama.cpp, verified* — tempura's exact-class prefill
  route: how bit-identity gates made parity measurable, not aspirational.
- *The verified ternary showcase* — dashi trains ternary, tempura serves
  it, Kani proves the weight path (planned; see the roadmap's E2).

External channels: the GB10/RHEL story is published via Red Hat's
developers portal (separate channel, linked here once live).
