# CFP calendar — the demand-test plan (mapped 2026-12-23)

The org's external-facing phase runs on conference CFPs: peer review as
the demand test, "reproducible claim" as the submission discipline.

## The 90-day window (writing-only submissions)

| Deadline | Venue | Deliverable | Note |
|---|---|---|---|
| **Jan 20, 2027** | CAV'27 (application/case-study) | Verification-economics ledger | Aggressive; pick ONE of CAV/HotOS (dual-submission ban) |
| **Feb 1, 2027** | **HotOS'27 (position paper)** | **Risk-tiered verification economics — RECOMMENDED FIRST** | 6-week runway; format fits a first-time org's honest state; seeds SIGOPS relationships |
| **Feb 16, 2027** | RustConf'27 | The Rust-native verified-stack practitioner talk | Non-archival; runs in parallel, no conflicts |
| **Mar 10, 2027** | ASE'27 (empirical SE) | Verification economics, the full quantified study | Fallback if HotOS misses; needs the ledger tabled |
| (Jan 10) | RustWeek 2027 | Talk abstract | Only if polished this week — else skip |

## Engineering-first targets (summer 2027+; do not rush)

- **MLSys 2028 (~Oct 2027)** — tempura serving + the RL-rollout/eval-integrity case study (needs the engineering)
- **EuroSys 2028 (~May 2027)** — tempura/zeolite
- **CGO'28 R1 (~Jun 2027)** / **ASPLOS'28 (~Apr 2027)** — zeolite (frame the differential-harness methodology as the contribution; state the 31% pass coverage honestly)
- **SOSP'27 (~Apr 2027)** — synthos, only after SYNTHOS-071 (real HW) — seL4-lineage reviewers will not accept QEMU-only
- **NeurIPS'27 (~May 2027)** — dashi reproducibility (workshop-track first); TMLR is rolling/open anytime

## Policy constraints

- Dual-submission bans across paper venues; arXiv preprints + prior
  WORKSHOP talks are generally allowed — workshop-first keeps doors open.
- Double-blind (ATC/ASE/CAV/OOPSLA): tempura/zeolite are public repos —
  submissions need pseudonyms AND fingerprint scrubbing (the bit-exact
  nll values, "168/533 passes" class strings are de-anonymizing).
- APC/OpenReview fees apply (ATC now ACM Open); budget before choosing.
- Resubmission traps: NSDI reject → skip next cycle; OOPSLA R1 → not R2.
- **The IP position must be settled before the first submission** —
  authorship on a public paper is the act that makes the question real.

## The prerequisite writing task (shared by CAV/HotOS/ASE)

Quantify the verification ledger: per tier, per tool — hours invested,
bugs caught (with the bug class), vacuity findings, gates that would
have caught what escaped. Sources: tempura/dashi/synthos/zeolite docs/
status + the 2026-12-23 audit corpus. The narrative exists; the table
does not.
