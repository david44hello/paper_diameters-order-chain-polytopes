# Diameters of the order and chain polytopes of a connected poset

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v3` (2026-12-26)  
**Permanent record:** https://mathpreprints.org/RZACO.VZPUW  
**Preprint (Zenodo, v3):** https://doi.org/10.5281/zenodo.25643139  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.23716602  
**Hexagon Math:** https://hexagonmath.org/2611.00523

## Abstract

For a finite poset P, Stanley's order polytope O(P) and chain polytope C(P) have the same number of vertices and, by a theorem of Hibi, Li, Sahara and Shikama, the same number of edges. On disconnected posets the diameters of their graphs can differ by any amount, since both diameters add over disjoint unions and already differ on small examples, but on connected posets a computer search of Lee found no difference larger than 1. We show that on connected posets, too, the two diameters can be far apart. For every k ≥ 1 we describe a connected poset B_k with 3k elements whose order polytope has graph diameter k and whose chain polytope has graph diameter at most ⌊3(k+1)/4⌋; hence the first diameter can exceed the second by any amount. For every n ≥ 4 we construct a connected poset P_n with 2n² + 5n + 1 elements whose order polytope has graph diameter 2 and whose chain polytope has graph diameter 4. Finally, for every finite poset P, if the graph of O(P) has diameter at most 2, then the graph of C(P) has diameter at most 4; so 2 is the largest possible difference when the order polytope has graph diameter 2.

## Lean 4 Verification

This minimal package contains **20 compared statements** in `RegistryChallenge.lean` (checked with `lake comparator` using `nanoda` 0.4.32). Of these 20 statements — covering the disproof of Lee's conjecture in both directions (`Conjecture 1.1`), Theorems 1.3, 1.4, and 1.5, Proposition 2.3, Lemmas 2.2, 2.4, 3.1, 3.2, 4.14, 5.1, and 6.2(v), Theorems 3.3, 4.1, 6.7, and 6.13, and Stanley's vertex characterizations — **8 are proved without cited external inputs** from Lean's standard axioms, and **12 take explicit typed inputs** encoding the two halves of the paper's cited edge-adjacency criterion (Theorem 2.1: `OrderEdgeCriterion` and `ChainEdgeCriterion`, taken from the cited literature rather than proved here), with **no custom axioms** and **no new mathematical result of this paper assumed**.

Theorem numbers as in version 3 of the paper.

Palomar entry: https://palomar-registry.org/entry?id=PALOMAR-2026-12-25-000156&version=1

Blog and proof news: https://mathpreprints.org/u/davegoel/lean/repo/paper_diameters-order-chain-polytopes/

## Contents

- `paper/Goel_order_chain_polytope_diameters_connected_poset.pdf`: the paper (v3, 19 pages).
- `paper/Goel_order_chain_polytope_diameters_connected_poset.tex`: its LaTeX source.
- `paper/sec_chain.tex, paper/sec_reverse.tex`: the figures.
- `lean/`: the Lean 4 formalization.
- `SHA256SUMS`: checksums of the files.

Earlier versions remain available at their tags.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.
- The Lean 4 files and the documentation of this repository: Copyright (C) Dave Goel 2026–now. Apache License, Version 2.0.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](timestamps/v3/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-26 00:15:22 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981616** (`2026-12-26 00:24:29 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
