<p align="center">
  <img src="https://raw.githubusercontent.com/witnessresearch/.github/main/assets/logo.jpg" alt="Witness Research" width="520" />
</p>

<p align="center">
  <em>Independent research across mathematics, formal verification, and high-performance systems.<br />
  Every finding ships with an explicit, zero-dependency witness.</em>
</p>

<p align="center">
  <a href="https://github.com/witnessresearch/witnesses/actions/workflows/verify.yml"><img src="https://github.com/witnessresearch/witnesses/actions/workflows/verify.yml/badge.svg" alt="Verify All Witnesses" /></a>
</p>

<p align="center">
  <a href="https://witnessresearch.vercel.app"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/witnessresearch/witnesses"><b>Verified Exhibits</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/witnessresearch/network-flow-lean4"><b>Lean 4 Network Flow</b></a> &nbsp;·&nbsp;
  <a href="mailto:witnessresearchlive@gmail.com"><b>Contact</b></a>
</p>

---

### Verify Everything Locally (Zero Dependencies)

```bash
git clone https://github.com/witnessresearch/witnesses.git
cd witnesses && bash verify_all.sh
```

---

### Findings *(Verified Mathematical Objects & Bounds)*

| Exhibit | Domain | Certified Result | Verification |
| :--- | :--- | :--- | :--- |
| **[`[92, 9, 66]_8` Linear Code](https://github.com/witnessresearch/witnesses/tree/main/01_codetables_F8_92_9_66)** | Coding Theory | Bordered 13-QC code over $\mathbb{F}_8$ improving `codetables.de` lower bound (`65 → 66`); `A_66 = 4732` | Exhaustive $8^9 - 1$ C++ check + Magma script |
| **[12 Equal-Circle Packings](https://github.com/witnessresearch/witnesses/tree/main/02_packomania_12_records)** | Discrete Geometry | 8 unit-square (`csq746..947`) & 4 unit-circle (`cci936..1087`) Packomania candidates | 60-digit exact `Decimal`, `11,075` circles, `5,169,978` pairs, `0` overlaps |
| **[24 Optimal $(n, w, 1)$-OOCs](https://github.com/witnessresearch/witnesses/tree/main/03_ooc_24_records)** | Combinatorial Designs | Johnson-bound packings for $w \in \{5, 6, 7\}$ incl. $n \in \{143, 144, 146, 163, 167\}$ | `0` cyclic difference collisions, `24/24` SHA-256 match |
| **[11 Low-PSL Sequences](https://github.com/witnessresearch/witnesses/tree/main/04_low_psl_11_records)** | Sequence Design | `PSL = 11` to `N = 311`, `PSL = 12` to `N = 352`, `PSL = 13` at `N ∈ {390, 400, 405}` | Exact integer autocorrelation across `3,855` lags |
| **[28 Finite $B_3$ & $B_2[g]$ Sets](https://github.com/witnessresearch/witnesses/tree/main/05_sidon_28_records)** | Additive Combinatorics | 10 $B_3$ (`k = 29..38`, `D(29) ≤ 15504`, `D(30) ≤ 17023`), 12 $B_2[2]$, 6 $B_2[3]$ | Exhaustive unordered $h$-sum multiplicity check |
| **[15 3-AP-Free Sets ($r_3$)](https://github.com/witnessresearch/witnesses/tree/main/06_r3_15_records)** | Additive Combinatorics | 10 modular sets (incl. `m(81) ≤ 825`) & 5 integer milestones (`a(78) ≤ 470` to `a(1024) ≤ 25948`) | Exhaustive check over `744,133` pairs (`0` violations) |
| **[Signed Ramsey Two-Graphs](https://github.com/witnessresearch/witnesses/tree/main/07_signed_ramsey_twographs)** | Algebraic Combinatorics | $r_\pm(5, 8) \ge 29$ ($\mathrm{Sp}(6,2)$ verified in CI) + archived C++ constructors for $\mathrm{PGU}_3(3)$ and Conway $\mathrm{Co}_3$ ($r_\pm(7, 24) \ge 277$) | All-28-root Python CI check (`verify_r58_sp6_t8.py`) + C++ source |
| **[Erdős #301 / OEIS `A390394`](https://github.com/witnessresearch/witnesses/tree/main/08_erdos_301_a390394)** | Egyptian Fractions | Verified feasible lower bounds $a(72..77) \ge 53, 54, 55, 55, 56, 56$ (matches live OEIS through $n = 74$; witnesses alone do not prove upper bounds/optimality for $n \ge 75$) | Exact Python `Fraction` + $p$-adic / MITM feasibility check only |
| **[Erdős #1052 (Unitary Perfect)](https://github.com/witnessresearch/witnesses/tree/main/09_erdos_1052_unitary_perfect)** | Number Theory | Archived C++20 B&B solver (`solve_1052.cpp`, run externally to $B = 10^9$); CI checks the 5 known solutions and a pure-Python spot-check to $B = 10^5$ | 67-line Python CI check ($10^5$ spot-check) + C++20 solver source |

---

### Projects *(Open-Source Systems & Formal Verification)*

* **[`witnessresearch/witnesses`](https://github.com/witnessresearch/witnesses)** — Canonical zero-dependency witness archive and GitHub-Actions-verified suite *(Live)*.
* **[`witnessresearch/network-flow-lean4`](https://github.com/witnessresearch/network-flow-lean4)** — 2,399 LOC (`0` `sorry`s) Lean 4 formalization of `FlowNetwork`, residual graphs, Ford–Fulkerson + integrality, Max-Flow Min-Cut, Edmonds–Karp, and Menger's theorem *(Live; upstream `mathlib4` PR series in preparation)*.
* **AVX-512 IFMA-52 & Opmask Fusion (`libdivide`)** — Surgical 149-line radix-$2^{52}$ `vpmadd52` multiplication and opmask-predicated division optimization *(Upstream PR in preparation)*.
* **Port-0 GFNI Exact Classification (`simdjson`)** — Surgical 20-line GF($2)^8$ affine subspace patch offloading structural operator lookup off Port 5 *(Upstream PR in preparation)*.
* **Correctly-Rounded Vector Math (`cr-simd-math`)** — Zero-gather AVX-512 & AVX2 binary32 elementary kernels (`cbrtf`, `rsqrtf`, `exp10f`, `log2f`, `log10f`, `asinf`, `acosf`) *(Standalone release in preparation)*.

---

<sub>**Witness Research** · [witnessresearch.vercel.app](https://witnessresearch.vercel.app) · Founded by Aarav Shah · `witnessresearchlive@gmail.com`</sub>
