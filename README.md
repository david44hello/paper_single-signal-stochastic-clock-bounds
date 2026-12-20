# One Real Signal Reveals the Sharp Thermodynamic Cost of Stochastic Clocks

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v3` (First version: December 13, 2026; This version: December 20, 2026; registry link added; mathematics unchanged)  
**Preprint (Zenodo):** [v3: 10.5281/zenodo.25451939](https://doi.org/10.5281/zenodo.25451939) ([latest version: 10.5281/zenodo.25165965](https://doi.org/10.5281/zenodo.25165965))

## Abstract

We establish sharp asymptotic dissipation coefficients and finite-cost bounds for stationary continuous-time Markov processes on standard Borel spaces with strongly continuous L^2(mu) semigroups, all-even state variables, and endpoint reversal divergence rate bounded by sigma, inferred solely from a single bounded real readout f(X_t) in [-1, 1]. First, without subtracting short-time diffusivity -2C'(0+), we prove omega S(omega)/2 <= (4/pi^2)(sigma/omega) + C_0 with C_0 = max_{0 <= u <= pi/2} 2(1 + 2u/pi) cos u ~ 2.316921, yielding the optimal law sigma >= (pi^2/8 - o(1)) omega^2 S(omega) across all fixed variances V in (0, 1] even on continuous-diffusion binary switches where -2C'(0+) = +infinity. Second, from one period T = 2pi/omega of C(t) alone, four witnesses recover up to (2 - o(1)) V omega^2/gamma for clean damped cosines uniformly as V -> 0 and remain positive down to low quality factors. Third, we prove concavity and an equilibrium slope contrast (1/4 local vs. 4/pi^2 global) for the frontier, bracketing the optimal intercept in [1/2, 2.316922]. Finally, three equilibrium examples delimit the scope under inertia or quantum coherence. For finite irreducible Markov jump chains, the first result is verified in Lean.

## Lean 4 Formalization

For finite irreducible Markov jump chains, the first result is formalized in Lean 4 (zero custom axioms; checked locally with `lake comparator` using `nanoda 0.4.32` and registered on Palomar at [`PALOMAR-2026-12-18-000044`](https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000044&version=1)) at tag `v2.01`:  
[https://github.com/david44hello/paper_single-signal-stochastic-clock-bounds/tree/v2.01/lean](https://github.com/david44hello/paper_single-signal-stochastic-clock-bounds/tree/v2.01/lean)

## Files

- `single_signal_stochastic_clock_bounds_v3.pdf` — Preprint PDF (`18` pages, `v3`; MD5 `f9b8633beac4ccc887e641c9959f9232`)
- `single_signal_stochastic_clock_bounds_v3.tex` — Self-contained public LaTeX source (`v3`; MD5 `e5fd9e4ccb093cd731695ad33758c1c2`)
- `clock_bounds_S014_v1.04_09fe0f89.pdf` — First-version preprint PDF (`18` pages, `v1.04`, also preserved at tag `v1.04`)
- `clock_bounds_S014_v1.04.tex` — First-version LaTeX source (`v1.04`)
- `clock-bounds-replay-v1.tar.gz` (`clock-bounds-replay-v1.tar.gz.sha256`) — Self-contained 384-bit interval-arithmetic and numerical replay archive (`18` checksummed files, SHA-256 `8c4b389fc855be84bd8ae0b46cab1a8d375387705352d0af65ec21b388518a69`)
- `replay/` — Unpacked copy of `clock-bounds-replay-v1` (`verify.py`, `certify.py`, `clock_search.py`, `controls.py`, `evaluator.py`, `export_tables.py`, `SHA256SUMS`, `reference/`, and all 8 CSV tables in `tables/`)
- `SHA256SUMS` — SHA-256 checksums for all tracked repository files

## Reproducing the 384-Bit Interval Checks and Tables

```bash
cd replay
sha256sum -c SHA256SUMS
export OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1 OMP_NUM_THREADS=1
python3 verify.py
python3 verify.py --arb --workers 2   # optional: requires python-flint 0.9.0
python3 export_tables.py --out /tmp/rebuilt
```

Both verification commands require Python 3.11+, NumPy, and SciPy (plus `python-flint 0.9.0` for `--arb`), run offline on CPU with zero network or GPU access, and end with `ALL PASS`.

## Rights

© 2026 Dave Goel. All rights reserved for the paper, its LaTeX source, and the replay archive on `main`. The Lean 4 code at tag `v2.01` is licensed under the Apache License 2.0 (see `LICENSE` at that tag).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](timestamps/v3/SHA256SUMS.txt) (30 files: PDF, source archive, lean/) | RFC 3161 (DigiCert): `2026-12-20 14:07:06 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980939** (`2026-12-20 14:43:05 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
