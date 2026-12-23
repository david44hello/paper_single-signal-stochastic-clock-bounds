# One Real Signal Reveals the Sharp Thermodynamic Cost of Stochastic Clocks

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v4` (2026-12-23)  
**Permanent record:** https://mathpreprints.org/ILEZP.DKFNZ  
**Preprint (Zenodo, v4):** https://doi.org/10.5281/zenodo.25553533  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25165965  
**Hexagon Math:** https://hexagonmath.org/2612.01799

## Abstract

We establish sharp asymptotic dissipation coefficients and finite-cost bounds for stationary continuous-time Markov processes on standard Borel spaces with strongly continuous L^2(mu) semigroups, all-even state variables, and endpoint reversal divergence rate bounded by sigma, inferred solely from a single bounded real readout f(X_t) in [-1, 1]. First, without subtracting short-time diffusivity -2C'(0+), we prove omega S(omega)/2 <= (4/pi^2)(sigma/omega) + C_0 with C_0 = max_{0 <= u <= pi/2} 2(1 + 2u/pi) cos u ~ 2.316921, yielding the optimal law sigma >= (pi^2/8 - o(1)) omega^2 S(omega) across all fixed variances V in (0, 1] even on continuous-diffusion binary switches where -2C'(0+) = +infinity. Second, from one period T = 2pi/omega of C(t) alone, four witnesses recover up to (2 - o(1)) V omega^2/gamma for clean damped cosines uniformly as V -> 0 and remain positive down to low quality factors. Third, we prove concavity and an equilibrium slope contrast (1/4 local vs. 4/pi^2 global) for the frontier, bracketing the optimal intercept in [1/2, 2.316922]. Finally, three equilibrium examples delimit the scope under inertia or quantum coherence.

## Lean 4 Verification

Lean 4 source: https://github.com/david44hello/paper_single-signal-stochastic-clock-bounds/tree/v2.01/lean (checked with lake comparator using nanoda 0.4.32; registered on Palomar at https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000044&version=1 ). The one checked statement (Theorem 1 and Corollary 4.1, without the decimal expansion, the closed-form upper estimate, and the unique maximizer of C_0) is proved unconditionally using only Lean's three standard axioms. Apart from Theorem 2 and Propositions 3.1, 4.2, and 4.3, which the same Lean files also prove, the other numbered results (Theorems 3 and 4 and Proposition 4.1) are not formalized as stated.

## Contents

- `paper/single_signal_stochastic_clock_bounds_v4.pdf`: the paper (v4, 18 pages).
- `paper/single_signal_stochastic_clock_bounds_v4.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

Earlier versions remain available at their tags.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_single-signal-stochastic-clock-bounds/blob/main/timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](https://github.com/david44hello/paper_single-signal-stochastic-clock-bounds/blob/main/timestamps/v3/SHA256SUMS.txt) (30 files: PDF, source archive, lean/) | RFC 3161 (DigiCert): `2026-12-20 14:07:06 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980939** (`2026-12-20 14:43:05 UTC`)
- **`v4`** — [`timestamps/v4/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_single-signal-stochastic-clock-bounds/blob/main/timestamps/v4/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v4/SHA256SUMS.txt`](https://github.com/david44hello/paper_single-signal-stochastic-clock-bounds/blob/main/timestamps/v4/SHA256SUMS.txt) (2 files: PDF, source archive) | RFC 3161 (DigiCert): `2026-12-23 05:50:47 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981282** (`2026-12-23 07:00:14 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
