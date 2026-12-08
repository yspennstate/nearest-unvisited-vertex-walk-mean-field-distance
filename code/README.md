# Programs for the paper

Python 3 with numpy, scipy, sympy and mpmath. Each script writes its output into `../data/`.

| Script | Produces | Used in |
|---|---|---|
| `polytope.py` | exact rational volumes and moments of polytopes (library; `python3 polytope.py` runs self-tests) | Remarks 3.3, 3.6 |
| `tree_volumes.py` | `data/tree_volumes.tsv`: Table 1, exact values by entrance, plus a Monte Carlo check | Lemma 3.2, Remark 3.3 |
| `test_dim5.py` | `data/test_dim5.txt`: the exact code on two six-vertex trees against Monte Carlo | Remark 3.3 |
| `check_bounds.py` | `data/bounds_summary.txt`, `data/bounds_certificate.tsv`: coefficients of A, B and Lambda, the series, the constants 2805/32 and 1585/96, the integrals of Theorem 1.1 piece by piece | Theorem 1.2, Remarks 3.5, 5.3 |
| `local_coeffs.py [order]` | `data/local_coeffs.txt`: the moments M_{k,j} and the coefficients c_1..c_order (order 5 takes a few minutes) | Theorem 1.3, Remark 3.6 |
| `local_mc.py k j samples seed` | Monte Carlo estimate of M_{k,j}, independent of the polytope code; outputs collected in `data/local_mc.txt`, `data/local_mc_large.txt` | Remark 3.6 |
| `walk_sim.py n graphs seed` | `data/sim_<n>.tsv`: simulation of the walk | Remark 5.5 |
| `growth_sim.py [seed]` | `data/growth_sim.txt`: simulation of the growth rule from the tag on K_n, fraction of runs absorbing all n vertices | Open problem 2 |

Seeds used: `growth_sim.py 20261208`, `walk_sim.py 1024 256 20261208`, `walk_sim.py 2048 128 20261210`, `walk_sim.py 4096 64 20261209`; `local_mc.py` with 400000 samples and seed `2026` followed by the digits of k and j, and with 2000000 samples and seeds 77 (k=6, j=0) and 78 (k=5, j=1).
