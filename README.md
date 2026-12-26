# Explicit bounds and short-step asymptotics for the nearest-unvisited-vertex walk in the mean-field model of distance

Zenodo: [doi:10.5281/zenodo.24971626](https://doi.org/10.5281/zenodo.24971626) (all versions).

Yitzchak Shmalo

Give the edges of the complete graph on n vertices independent exponential lengths of mean n, and let L_n be the length of the walk that starts at a uniform vertex and always moves, along a shortest path, to the nearest vertex not yet visited. Aldous asked whether E L_n / n converges and whether its limit can be computed, as Frieze's zeta(3) for the minimum spanning tree and Wästlund's constant for the travelling salesman tour can. We prove 1.2917 <= liminf_n E L_n / n <= limsup_n E L_n / n <= 4.5605; the lower bound improves the value zeta(3) = 1.2020... that follows from Frieze's theorem. For the expected fraction F_n(r) of moves of length at most r we prove that both liminf_n E F_n(r) and limsup_n E F_n(r) equal r/2 - r^2/12 - r^3/48 + 19 r^4/1920 + O(r^5) as r decreases to 0, and that the expansion continues to every order with rational coefficients given by finite sums of polytope integrals over small trees; a computer evaluation of these integrals gives the next coefficient, 59/51840. Whether E L_n / n converges is not settled here; simulations up to n = 4096 give 2.18, still increasing slowly with n.

`main.tex` and [`main.pdf`](main.pdf) are the paper. The scripts in `code/` (`README.md`) produce the files in `data/`; each remark in the paper that quotes a number names the script behind it.
