### Christopher Hamilton, O.D.

Independent researcher publishing machine-checked proofs in pure-kernel **Lean 4** (`v4.33.1`), **SAT/LRAT** (`cake_lpr`) refutations, and dual-verified **quantum circuits** — built on one local CPU server (`$0` cloud spend) under one rule: **no model grades its own work**. Every claimed result passes an independent deterministic checker anyone can rerun offline.

- **Research Overview & Write-Ups:** [hamiltoneyeinc.github.io](https://hamiltoneyeinc.github.io/)
- **Full Archive & Evergreen Zenodo Concept DOI Index:** [`verified-research`](https://github.com/hamiltoneyeinc/verified-research)
- **ORCID:** [`0009-0007-5367-8615`](https://orcid.org/0009-0007-5367-8615)
- **Public Research Contact:** `christopherhamiltonresearch@gmail.com`

---

#### Featured Verified Repositories (`14` Research Repos · `14` Evergreen Zenodo DOIs)

| Repository | Scope & Status | Key Machine-Checked Result | Evergreen Zenodo DOI |
|---|---|---|---|
| [`erdos883-lean`](https://github.com/hamiltoneyeinc/erdos883-lean) | **Erdős Problem #883** (`JSP-000734` [PR #5661](https://github.com/TheJustinSunPrize/awards/pull/5661), **review pending**) | Complete 7,048-line pure-kernel Lean 4 formalization (Parts i & ii verbatim vs. `FormalConjectures`, `23/23` `leanchecker`, standard axioms only, replacing 99 external SAT/LRAT files; Lean formalizer credit only) | [`10.5281/zenodo.24760128`](https://doi.org/10.5281/zenodo.24760128) |
| [`erdos504-lean`](https://github.com/hamiltoneyeinc/erdos504-lean) | **Partial** formalization toward Erdős #504 (*no `JSP-000404` claim*) | 6,141-line pure-kernel Lean 4 (`10/10` `leanchecker`): all 5 classical `504.lean` theorems, Sendov Band 1 & Band 2 upper half (`n >= 3`), `N <= 16`, and open-frontier reductions ([JSP #5656](https://github.com/TheJustinSunPrize/awards/issues/5656)) | [`10.5281/zenodo.24760130`](https://doi.org/10.5281/zenodo.24760130) |
| [`min-modulus-lean-certs`](https://github.com/hamiltoneyeinc/min-modulus-lean-certs) | Fonollosa Conjecture 1 (`v1.1.0`) | 9,255-line Lean 4 (`133` audited declarations, unconditional `n <= 6`, middle-layer reduction, `Z_14/62/254`) + exhaustive `n <= 8` C++17 certification | [`10.5281/zenodo.24685637`](https://doi.org/10.5281/zenodo.24685637) |
| [`gowers-long-2inc-certs`](https://github.com/hamiltoneyeinc/gowers-long-2inc-certs) | Gowers–Long 2-increasing triples (`v1.1.0`) | 1,612-line Lean 4 (`18` audited theorems incl. all 5 barriers B1–B5) + `300/300` `cake_lpr` UNSAT box certificates (`F(8) <= 21`) | [`10.5281/zenodo.24685664`](https://doi.org/10.5281/zenodo.24685664) |
| [`sat-synth-bench`](https://github.com/hamiltoneyeinc/sat-synth-bench) | Controlled SAT-encoding benchmark (`Wave 3`) | `216/216` frozen calls, offline KVM `cake_lpr` oracle on 60 held-out instances, `2/66` unsound LLM encoders caught, honest null conjunctive verdict disclosed | [`10.5281/zenodo.24685681`](https://doi.org/10.5281/zenodo.24685681) |
| [`ecdlp-secp256k1-certs`](https://github.com/hamiltoneyeinc/ecdlp-secp256k1-certs) | Reversible `secp256k1` point addition | Accepted at `#1` on [ECDLP.ai](https://github.com/ecdlp-contest/ecdlp-point-add/commit/f2b22a43e97aaf9866217da127a5aa50b884d599) (`sub_mx0xvhq1_j3kq2n`, `-7.770%`, latest accepted contest commit verified Dec 2, 2026); `0/7.69M` local shots | [`10.5281/zenodo.24637255`](https://doi.org/10.5281/zenodo.24637255) |
| [`qarena-circuit-certs`](https://github.com/hamiltoneyeinc/qarena-circuit-certs) + [`verified-research`](https://github.com/hamiltoneyeinc/verified-research/tree/main/experiments/qarena-world-records-2026-12-09) | Fault-tolerant quantum circuits, QEC & chemistry | Dual-verified AES/arithmetic archive + [QArena](https://qarena.ai/u/christopherhamilton_r) sprints: **179 combined live Rank `#1` records across 55 boards** (`2026-12-09 05:36 EST`; **+90 new live `#1` across 38 boards** in the Dec 9 2h sprint, summaries & QArena links only) | [`10.5281/zenodo.24595562`](https://doi.org/10.5281/zenodo.24595562) |

*Disclosure: None of this work has undergone formal academic peer review. Frontier AI models assisted code generation, proof exploration, and drafting; independent deterministic verifiers decided acceptance.*
