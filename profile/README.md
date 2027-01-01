<h1 align="center">Qedent Research</h1>

<p align="center">
  <em>Formally verified, silicon-limit systems and mathematics.<br />
  Every claim ships with a machine-checked proof, an upstream patch, or a reproducible benchmark.</em>
</p>

<p align="center">
  <a href="https://github.com/qedentresearch/witnesses/actions/workflows/verify.yml"><img src="https://github.com/qedentresearch/witnesses/actions/workflows/verify.yml/badge.svg" alt="Verify All Witnesses" /></a>
  &nbsp;
  <a href="https://github.com/qedentresearch/tensorzip/actions/workflows/ci.yml"><img src="https://github.com/qedentresearch/tensorzip/actions/workflows/ci.yml/badge.svg" alt="TensorZip CI" /></a>
  &nbsp;
  <a href="https://github.com/qedentresearch/bandalign/actions/workflows/ci.yml"><img src="https://github.com/qedentresearch/bandalign/actions/workflows/ci.yml/badge.svg" alt="BandAlign CI" /></a>
</p>

<p align="center">
  <a href="https://witnessresearch.vercel.app"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/qedentresearch/tensorzip"><b>TensorZip</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/qedentresearch/witnesses"><b>Verified Exhibits</b></a> &nbsp;·&nbsp;
  <a href="mailto:witnessresearchlive@gmail.com"><b>Contact</b></a>
</p>

---

### Frontier World Records & Certified Scientific Discovery

| Repository | Domain | Verified Result | Verification |
| :--- | :--- | :--- | :--- |
| **[`covering-code-k2-18-2`](https://github.com/qedentresearch/covering-code-k2-18-2)** | Coding Theory (**World Record**) | **New verified world record $K_2(18, 2) \le 2902$** — beats live 2026 `leapsinbounds.org` record (`2912`) by **10 codewords** & Kéri table (`2944`) by **42 codewords** | Exhaustive 32-line Python check across all $2^{18} = 262{,}144$ vectors (`0` uncovered) |
| **[`quantum-tcount-avx512`](https://github.com/qedentresearch/quantum-tcount-avx512)** | Quantum Synthesis | AVX-512 bilinear-seeded $\mathbb{F}_2$ 3-tensor Clifford+$T$ optimizer: cuts 15 `meamy/feynman` benchmarks from **5,352 → 1,865** (**−65.2%**, **−30.4%** vs PyZX, **−25.2%** vs TODD) | **15/15 bit-exact** (full $2^n$ unitary, $\mathbb{Z}_8$ ANF, path-sum signature, `0` errors) |
| **[`threebody-cap-kantorovich`](https://github.com/qedentresearch/threebody-cap-kantorovich)** | Celestial Mechanics | **75** unequal-mass planar & 3D 3-body periodic orbits (incl. fully asymmetric `(1, 0.8, 0.6)` to $10^{-52}$) + **8 rigorous 55-digit `mpmath.iv` Kantorovich existence proofs** | Verified Picard–Lindelöf enclosures, safety margins up to **$1.24 \times 10^{19}$** |
| **[`gaia-hvs-avx512`](https://github.com/qedentresearch/gaia-hvs-avx512)** | Astrophysics / HPC | Pure AVX-512 symplectic 10,000-MC Milky Way orbit engine (`83.7k orbits/s`) on live ESA Gaia DR3 + **Bailer-Jones (2021)** audit isolating **2 Gold uncatalogued unbound stars** (`3045199368411201280`, `2106311133727343872`) | Blind recovery of 10 literature HVSs + live GAVO `gedr3dist.main` audit + 3D HTML viewer |
| **[`nbody-4-5-certified-orbits`](https://github.com/qedentresearch/nbody-4-5-certified-orbits)** | $N$-Body Dynamics | **9** 60-digit certified 4-/5-body periodic orbits (incl. **2 strictly linearly stable** unequal-mass 4-body `7:9` double-binaries & 3D 5-body hip-hops) | Quad-Double defects $\le 1.02 \times 10^{-55}$ + Interval Krawczyk $Z_1 \ll 1$ + 3D viewer |
| **[`matmul-333-55adds`](https://github.com/qedentresearch/matmul-333-55adds)** | Algebraic Complexity | Unseeded AVX-512 $\mathbb{F}_2$ flip-graph + Z3 lifting independently matching the July 2026 **55-addition `<3,3,3>` rank-23** SOTA with a distinct `(14, 14, 27)` split | **729/729** exact integer Brent identities + SymPy symbolic SLP verification |
| **[`busy-beaver-cert`](https://github.com/qedentresearch/busy-beaver-cert)** | Formal Verification | AVX-512 CTL prover + **$1.33 \times 10^{13}\times$** quadratic-series Collatz accelerator (`BB(3,3)` $1.19 \times 10^{14}$ steps in `0.9 ms`) + **149-line zero-trust Python checker** | **590/590** independently verified certificates (`0` failures) |

---

### Flagship Open-Source Systems & Formal Verification

| Repository | Domain | Verified Result | Verification |
| :--- | :--- | :--- | :--- |
| **[`tensorzip`](https://github.com/qedentresearch/tensorzip)** | AI Storage / Compression | Lossless BF16/FP16 `.safetensors` codec (`ROL1` + 32-way AVX-512 rANS, 4-tier AVX-512/AVX2/NEON/Scalar): **+17.7% ratio vs `zstd -19`**, **3.2× faster decode & 2.1× faster compress vs `zstd -3`** | 100% SHA-256 on 833 MB real HF models, 23/23 CI torture tests (Release + ASan/UBSan + ARM64 NEON) |
| **[`varint-avx512-zerolut`](https://github.com/qedentresearch/varint-avx512-zerolut)** | Serialization / Systems | `0 B`-LUT branchless AVX-512 VBMI2 packed varint codec: **13.51× faster** than live `google/protobuf` (`3.49 GB/s`), **41× fewer L1d misses** than MaskedVByte 12b LUT | All `2^16` masks (524k evals) + 10M `PROT_NONE` guard-page fuzz + `perf_event_open` PMU |
| **[`mlkem-avx512-verified`](https://github.com/qedentresearch/mlkem-avx512-verified)** | Post-Quantum Crypto | Zero-spill 8-ZMM AVX-512 NIST FIPS 203 ML-KEM-768 beating live `pq-code-package/mlkem-native` end-to-end (**1.12× Encaps**, **1.36× InvNTT**, **2.05× `rej_uniform`**) | **26/26 Z3 `UNSAT`** proofs + NIST FIPS 203 KAT + `objdump` CT + **60M-trace `dudect`** |
| **[`zk-ifma52`](https://github.com/qedentresearch/zk-ifma52)** | Zero-Knowledge / Curves | Header-only C++20 AVX-512IFMA-52 BLS12-381 & BN254 MSM beating live `supranational/blst` ADX assembly by **1.77×–2.71×** (**64.4%** IFMA Port-0/5 roof, `0` spills) | 21,440 boundary + 3M random field checks + all adversarial EC traps + ASan/UBSan |
| **[`acopf-fast-solver`](https://github.com/qedentresearch/acopf-fast-solver)** | Energy / Optimization | C++20/AVX-512 condensed 4×4 block-sparse $LDL^T$ non-convex AC-OPF beating live C++ IPOPT (MUMPS) by **2.5×–244.5×** across 7 PGLib grids (118–9,241 buses) | Independent 75-line physics verifier (`<= 1.67e-7 p.u.`, `< 0.000004%` cost gap) |
| **[`optcert`](https://github.com/qedentresearch/optcert)** | Compilers / Verification | Z3-`UNSAT` + `perf_event_open` PMU cross-compiler (GCC + Clang + `llvm-mca`) superoptimizer with honest Class A/B separation & negative controls | 6 standalone Z3 `UNSAT` verifiers + 1.2M C checks + upstream `zlib-ng` PR |
| **[`bandalign`](https://github.com/qedentresearch/bandalign)** | Genomics / Algorithms | Exact single-header C++20 `SeedCert-AStarWFA` + AVX-512BW banded Gotoh aligner: **301.9 GCUPS** (`1.6 kb`), **381.2 GCUPS** (`512 kb`, **1.80×** over v2, exact CIGAR traceback) | 223,190 bit-exact cases + 500 adversarial traps + ASan/UBSan + green CI |
| **[`mx-optrot-32`](https://github.com/qedentresearch/mx-optrot-32)** | AI Quantization | Exact Binary Grid-Difference Theorem + `FWHT32` for OCP MXFP4: **-89.1% PPL loss** vs OCP RTN (`SmolLM2-135M`), **-41% to -68% NMSE** on real `Qwen2.5-7B` weights | 1M-block (128M encodings) bit-exact AVX-512 verification (`0` NaN/Inf) |
| **[`leo-conjunction-avx512`](https://github.com/qedentresearch/leo-conjunction-avx512)** | Aerospace / SIMD | Branchless AVX-512F Vallado SGP4 all-pairs screener on **17,605 live CelesTrak satellites** (**1.56T pair-epochs** in 7.8 min on 2 cores, **25.45 µm** SGP4 parity) | 15,000-state parity vs `python-sgp4` + SHA-256 live catalog |
| **[`certcbf-512`](https://github.com/qedentresearch/certcbf-512)** | Robotics / Safety | Zero-allocation **3.36 µs** AVX-512F robust HO-CBF + 16-gen zonotope quadrotor safety filter (**0.01%** vs 17.46% standard CBF across 10,000 6-DOF flights) | **7/7 Z3 `UNSAT`** lemmas + ASan/UBSan + `perf_event_open` PMU |
| **[`network-flow-lean4`](https://github.com/qedentresearch/network-flow-lean4)** | Formal Verification | 2,399 LOC (`0` `sorry`) Lean 4 formalization of `FlowNetwork`, residual graphs, Ford–Fulkerson + integrality, Max-Flow Min-Cut, Edmonds–Karp, and Menger's theorem | Zero-`sorry` Lean 4 build |

---

### Empirical Public-Data & Econometric Audits

| Repository | Domain | Verified Finding | Primary Federal / Public Data |
| :--- | :--- | :--- | :--- |
| **[`scotus-link-rot-2026`](https://github.com/qedentresearch/scotus-link-rot-2026)** | Law / Web Archival | **55.5%** federal judicial link rot (`70.8%` in 1996–2013 Harvard SCOTUS cohort, `53.9%` `.gov` broken, **8 hijacked domains** in binding precedent, 9.62-yr half-life) | 1,740 URLs across SCOTUS Vol. 513–609+ & 7,129 Federal Circuit opinions |
| **[`airline-schedule-padding`](https://github.com/qedentresearch/airline-schedule-padding)** | Aviation / Econ | **+15.65 min** same-route block-time inflation (1995→2026; `+8.56m` taxi, `+5.12m` pure padding); grading 2026 flights on 1995 schedules drops OTP **−17.42 pp** | **10,704,290** completed US DOT BTS flights (20 seasonally matched releases) |
| **[`uspto-examiner-lottery`](https://github.com/qedentresearch/uspto-examiner-lottery)** | IP Law / Econ | **30.94 pp** Empirical Bayes examiner allowance spread (`94.6%` signal; **33.2 pp** in AI `CPC G06N`), **−19.79 pp** Micro Entity penalty before the *identical examiner* | **4,953,612** official USPTO PatEx + 2021–2026 Patent File Wrapper filings |
| **[`faa-private-jet-audit`](https://github.com/qedentresearch/faa-private-jet-audit)** | Aviation / Policy | **968 US business jets** at one Utah suite, **1,216** Section 803 privacy redactions, **14.4%** of flights `<150 mi` (`29.5×–53.7×` commercial CO₂/pkm) | 320,248 live Dec 2026 FAA records + 2.67M OpenSky ADS-B flights |
| **[`usda-dollar-store-audit`](https://github.com/qedentresearch/usda-dollar-store-audit)** | Food Access / Econ | Dollar-store-dominated US counties rose **78×** (`20 → 1,564`; **80%** of Appalachia); Callaway–Sant'Anna DiD proves **+12.2 pp** 5-yr local grocery exit jump (`p = 3.7e-6`) | All 703,441 USDA SNAP retailer records (2005–2026) |
| **[`congress-stock-alpha-audit`](https://github.com/qedentresearch/congress-stock-alpha-audit)** | Finance / Governance | **0%** aggregate alpha (`+0.18%`, `p = 0.55`), but **+1.54%** 60-day own-committee jurisdiction alpha (`p = 0.011`; survives FF3, within-member FE, 10k permutations `p = 0.0002`) | 61,405 House/Senate PTR trades (2020–2026) + 116th–119th rosters |
| **[`us-hospital-price-audit`](https://github.com/qedentresearch/us-hospital-price-audit)** | Healthcare / Econ | **4×–28.7×** within-metro charge spreads, Pittsburgh system HHI **4,520** (UPMC `8.63×` vs AHN `4.64×`), live MRF commercial gaps 3 miles apart | 3,199 US hospitals (`$644.5B` billed) + 14 live 2026 CMS MRFs (`11M+` rows) |

---

### Live Upstream Contributions (`@aarav-shah2010`)

- **PyTorch (`pytorch/pytorch`):** [PR #211856](https://github.com/pytorch/pytorch/pull/211856) ([Issue #211859](https://github.com/pytorch/pytorch/issues/211859), `F.gelu(approximate='tanh')` backward `0 * inf = NaN` fix on CPU/CUDA, EasyCLA green) · [PR #211857](https://github.com/pytorch/pytorch/pull/211857) ([Issue #211860](https://github.com/pytorch/pytorch/issues/211860), `torch.special.sinc` backward `float16` overflow fix, EasyCLA green)
- **Minimap2 (`lh3/minimap2`):** [PR #1383](https://github.com/lh3/minimap2/pull/1383) (runtime-dispatched bit-exact AVX-512BW `ksw_extd2` & AVX-512F `mg_lchain_dp`: **1.86× ONT / 1.39× HiFi** default `make`, 100% byte-identical SAM)
- **zlib-ng (`zlib-ng/zlib-ng`):** [PR #2650](https://github.com/zlib-ng/zlib-ng/pull/2650) (GFNI `vgf2p8affineqb` `zng_bitreverse16`, Z3 `UNSAT` verified)
- **BLAKE3 (`BLAKE3-team/BLAKE3`):** [PR #616](https://github.com/BLAKE3-team/BLAKE3/pull/616) (branchless `(1ULL << 63) >> __builtin_clzll(x | 1ULL)` for `round_down_to_power_of_2`, Z3 `UNSAT` + dual-compiler PMU verified)
- **libdivide (`ridiculousfish/libdivide`):** [PR #186](https://github.com/ridiculousfish/libdivide/pull/186) (AVX-512IFMA 6-instruction `vpmadd52` radix-$2^{52}$ fast path for `libdivide_mullhi_u64_vec512`, Z3 `UNSAT` verified)
- **Google DeepMind (`google-deepmind/formal-conjectures`):** [PR #12744](https://github.com/google-deepmind/formal-conjectures/pull/12744) (Kourovka 1.5, Lean 4 `v4.36.0`) · [PR #12745](https://github.com/google-deepmind/formal-conjectures/pull/12745) (Kourovka 1.31, Lean 4 `v4.36.0`)
- **LLVM (`llvm/llvm-project`):** [Issue #257277](https://github.com/llvm/llvm-project/issues/257277) (`[X86][SelectionDAG]` `LegalizeTypes` SIGSEGV + silent wrong-code miscompilation on `select <N x i1>` for non-byte-aligned `N > 16`)
- **Microsoft Research Z3 (`Z3Prover/z3`):** [Issue #12379](https://github.com/Z3Prover/z3/issues/12379) (**Fixed upstream** in [#12393](https://github.com/Z3Prover/z3/pull/12393), `18ad454`, `bv1-blast` OOB extract) · [Issue #12380](https://github.com/Z3Prover/z3/issues/12380) (**Fixed upstream** in [#12395](https://github.com/Z3Prover/z3/pull/12395), `887d515`, `sls-smt` / `qfbv-sls` crashes)

---

### Mathematical Witness Archive ([`qedentresearch/witnesses`](https://github.com/qedentresearch/witnesses))

```bash
git clone https://github.com/qedentresearch/witnesses.git && bash witnesses/verify_all.sh
```

| Exhibit | Domain | Certified Result | Verification |
| :--- | :--- | :--- | :--- |
| **[`[92, 9, 66]_8` Linear Code](https://github.com/qedentresearch/witnesses/tree/main/01_codetables_F8_92_9_66)** | Coding Theory | Bordered 13-QC code over $\mathbb{F}_8$ improving `codetables.de` lower bound (`65 → 66`); `A_66 = 4732` | Exhaustive $8^9 - 1$ C++ check + Magma script |
| **[12 Equal-Circle Packings](https://github.com/qedentresearch/witnesses/tree/main/02_packomania_12_records)** | Discrete Geometry | 8 unit-square (`csq746..947`) & 4 unit-circle (`cci936..1087`) Packomania candidates | 60-digit exact `Decimal`, `11,075` circles, `5,169,978` pairs, `0` overlaps |
| **[24 Optimal $(n, w, 1)$-OOCs](https://github.com/qedentresearch/witnesses/tree/main/03_ooc_24_records)** | Combinatorial Designs | Johnson-bound packings for $w \in \{5, 6, 7\}$ incl. $n \in \{143, 144, 146, 163, 167\}$ | `0` cyclic difference collisions, `24/24` SHA-256 match |
| **[11 Low-PSL Sequences](https://github.com/qedentresearch/witnesses/tree/main/04_low_psl_11_records)** | Sequence Design | `PSL = 11` to `N = 311`, `PSL = 12` to `N = 352`, `PSL = 13` at `N ∈ {390, 400, 405}` | Exact integer autocorrelation across `3,855` lags |
| **[28 Finite $B_3$ & $B_2[g]$ Sets](https://github.com/qedentresearch/witnesses/tree/main/05_sidon_28_records)** | Additive Combinatorics | 10 $B_3$ (`k = 29..38`, `D(29) ≤ 15504`, `D(30) ≤ 17023`), 12 $B_2[2]$, 6 $B_2[3]$ | Exhaustive unordered $h$-sum multiplicity check |
| **[15 3-AP-Free Sets ($r_3$)](https://github.com/qedentresearch/witnesses/tree/main/06_r3_15_records)** | Additive Combinatorics | 10 modular sets (incl. `m(81) ≤ 825`) & 5 integer milestones (`a(78) ≤ 470` to `a(1024) ≤ 25948`) | Exhaustive check over `744,133` pairs (`0` violations) |
| **[Signed Ramsey Two-Graphs](https://github.com/qedentresearch/witnesses/tree/main/07_signed_ramsey_twographs)** | Algebraic Combinatorics | $r_\pm(5, 8) \ge 29$ ($\mathrm{Sp}(6,2)$ verified in CI) + archived C++ constructors for $\mathrm{PGU}_3(3)$ and Conway $\mathrm{Co}_3$ ($r_\pm(7, 24) \ge 277$) | All-28-root Python CI check (`verify_r58_sp6_t8.py`) + C++ source |
| **[Erdős #301 / OEIS `A390394`](https://github.com/qedentresearch/witnesses/tree/main/08_erdos_301_a390394)** | Egyptian Fractions | Verified feasible lower bounds $a(72..77) \ge 53, 54, 55, 55, 56, 56$ (matches live OEIS through $n = 74$; witnesses alone do not prove upper bounds/optimality for $n \ge 75$) | Exact Python `Fraction` + $p$-adic / MITM feasibility check only |
| **[Erdős #1052 (Unitary Perfect)](https://github.com/qedentresearch/witnesses/tree/main/09_erdos_1052_unitary_perfect)** | Number Theory | Archived C++20 B&B solver (`solve_1052.cpp`, run externally to $B = 10^9$); CI checks the 5 known solutions and a pure-Python spot-check to $B = 10^5$ | 67-line Python CI check ($10^5$ spot-check) + C++20 solver source |

---

<sub>**Qedent Research** (formerly Witness Research) · [witnessresearch.vercel.app](https://witnessresearch.vercel.app) · Founded by Aarav Shah · `witnessresearchlive@gmail.com`</sub>
