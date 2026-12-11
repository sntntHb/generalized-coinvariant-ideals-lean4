# Homogeneous and Power-Sum Generalized Coinvariant Ideals (`arXiv:1609.07575`, Section 7) in Lean 4

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR_%234829-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4829)
[![Verify Lean 4](https://github.com/sntntHb/generalized-coinvariant-ideals-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/generalized-coinvariant-ideals-lean4/actions/workflows/verify.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25076055.svg)](https://doi.org/10.5281/zenodo.25076055)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) first-principles resolution of the Section 7 open problem on homogeneous ($I^h_{n,k}$) and power-sum ($I^p_{n,k}$) generalized coinvariant ideals from James Haglund, Brendon Rhoades, and Mark Shimozono, *Ordered set partitions, generalized coinvariant algebras, and the Delta Conjecture* (`arXiv:1609.07575`, *Adv. Math.* 329, 2018, pp. 851–915; `FORM-22100`).

## Main Results

1. **Exact Coincidence & Separation Classification (Sharpening Section 7):**
   - `ideals_eq_k1`: $I_{n,1} = I^h_{n,1} = I^p_{n,1} = M_{n,1} := \langle x_0, \dots, x_{n-1}\rangle$.
   - `Ih_eq_Ie_k2` (refutes the blanket remark in HRS18 Section 7 that none coincide for $k < n$): For **all** $n \ge 2$, $I^h_{n,2} = I_{n,2}$, yielding $\mathrm{Hilb}(R^h_{n,2}; q) = (1+q)^n - q^{n-1} - q^n$ and $\dim R^h_{n,2} = 2^n - 2$.
   - `Ip_ne_Ie_k2`: For all $n \ge 3$, $I^p_{n,2} = M_{n,2} \ne I_{n,2} = I^h_{n,2}$.
   - `ideals_pairwise_distinct`: For **all** $3 \le k \le n - 1$, $I_{n,k}, I^h_{n,k}, I^p_{n,k}$ are pairwise distinct.
2. **Generator Reduction & Half-Triangle Collapse of $I^p_{n,k}$:**
   - `Ip_eq_IpRed`: $I^p_{n,k} = \langle x_0^k, \dots, x_{n-1}^k, p_{n-k+1}, \dots, p_{k-1} \rangle$ for all $1 \le k \le n$.
   - `Ip_eq_M_half_triangle`: For all $2k \le n + 1$, $I^p_{n,k} = M_{n,k}$, yielding $\mathrm{Hilb}(R^p_{n,k}; q) = (1 + q + \dots + q^{k-1})^n$, $\dim R^p_{n,k} = k^n$, and $\mathrm{grFrob}(R^p_{n,k}; q) = h_n[\mathbf{x}(1+q+\dots+q^{k-1})]$.
3. **Boolean-Lattice $\mathfrak sl_2$ Hard Lefschetz & Exact Resolution of $R^p_{2k-2, k}$:**
   - `mul_p_pred_coeff`, `ip_U_eq_ip_D`, `sl2_commutator`, `U_injective_of_two_mul_lt`, `D_injective_of_lt_two_mul`, `U_surjective_of_lt_two_mul`: First-principles proof via $[D, U] = (m - 2j)\,\mathrm{Id}$ and Gram–Schmidt orthogonal projection over $\mathbb Q$ that multiplication by $p_{k-1}$ modulo $M_{n,k}$ acts as the Boolean-lattice up-operator $U$ with full rank.
   - `count_masks_popcount`, `sum_cokerDimB`, `check_dim_Rp_4_3`, `check_dim_Rp_6_4`: Exact dimension $\sum_{m=0}^n \binom{n}{m}(k-2)^{n-m}\binom{m}{\lfloor m/2 \rfloor}$ (e.g., $\dim R^p_{4,3} = 35$, $\dim R^p_{6,4} = 1716$), exact Hilbert series, and exact graded Frobenius character.

## Files

- [`Form22100.lean`](Form22100.lean) — 2,708-line standalone pure Lean 4 (`Init`-only) formalization (all 17 main theorems audited to `[propext, Classical.choice, Quot.sound]` / `[propext, Quot.sound]` / `[]`).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier checking all 4 independent algebraic and combinatorial suites.
- [`REPORT.md`](REPORT.md) — full literature audit through Dec 2026, theorem statements, and axiom audit.

## Verification

```bash
lean Form22100.lean
python3 verify_all.py
```
