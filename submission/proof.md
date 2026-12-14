# Range-reduction collimation sieve for the Dihedral Coset Problem

This note gives one uniform quantum algorithm, **CSRR** (collimation sieve by
range reduction), solving the Dihedral Coset Problem of `rules.md` for every
integer `N >= 2` and every `s` in `Z/NZ`, with unconditional full-secret
recovery probability at least `2/3`, and proves for the single algorithm the
charged-cost bounds

```
T(N,s)    = O(2^(6 sqrt n) n^3)     time growth index 1/2
S_C(N,s)  = O(2^(6 sqrt n) n^2)     classical-space growth index 1/2
S_Q(N,s)  = O(n^2)                  quantum-space growth index 0
Q(N,s)    = O(2^(6 sqrt n) n^2)     sample growth index 1/2
```

with `n = ceil(log2 N)`, all constants absolute, holding jointly on every
execution branch. The fifth claim is the clean guarantee `epsilon(n) = 0`.

**These are deliberately loose upper bounds.** Only the growth index is a
numeric objective; the leading constant in the exponent is not optimized. CSRR's
time index `1/2` matches the best known algorithms for this problem (Kuperberg
2004/2011; Regev 2004 for polynomial quantum space). CSRR does **not** reach the
`2^{O(n^{1/3})}` research goal and claims no progress toward it; it is a
complete, self-contained, independently-verifiable solution at the known
subexponential index `1/2`.

Logarithms are base two; `w = e^{2 pi i / N}`.

## 0. Parameters

Fix `N >= 2`, `n = ceil(log2 N)` (so `2^{n-1} < N <= 2^n`). If `n <= 15` the
secret is recovered by the exhaustive baseline of the challenge example in `O(1)`
charged work (a finite set of inputs), absorbed into the absolute constants;
assume `n >= 16` below. Define
```
m = ceil(sqrt n),                        L = 2^m          (vector width),
D = ceil( (n + ceil(log2 m)) / (m-1) ) + 2                (sieve-tree depth),
R = 16 (n+1) * 2^{2m+1}                                   (independent runs).
```
For `n >= 16`, `m - 1 >= sqrt n - 1 >= (3/4) sqrt n`, so
`D <= (n + log2 n)/((3/4) sqrt n) + 3 <= 2 sqrt n` and the tree has
`2^D <= 2^{2 sqrt n}` leaves. A **run** builds one depth-`D` sieve tree and, with
probability `>= 2^{-2m}`, outputs a *unit-gap phase qubit* (Section 4). The
controller performs `R` runs, keeps the first `mcnt = 8(n+1)` unit-gap qubits,
and reconstructs `s` by phase estimation (Section 5).

## 1. Phase-qubit extraction (one source copy)

A source copy is `rho_s` on registers `A` (1 qubit) and `X` (`n` qubits holding a
residue in `{0,...,N-1}`). Apply a `delta`-approximate `QFT_N` to `X`
(`delta = 2^{-3n}`) and measure `X`, obtaining `k in {0,...,N-1}`.

*Ideal analysis.* For exact `QFT_N: |y> -> N^{-1/2} sum_k w^{ky}|k>`, a fixed
component `|0,x> + |1,(x+s) mod N>` becomes
`sum_k w^{kx}(|0> + w^{ks}|1>)|k> / sqrt N`. Measuring `X` gives each `k` with
probability `1/N` and leaves `A` in `w^{kx}(|0>+w^{ks}|1>)/sqrt 2`; `w^{kx}` is a
global phase, so the reduced state of `A` is exactly
`|phi_k> = (|0> + w^{ks}|1>)/sqrt 2`, independent of `x`, hence also for the
mixture `rho_s`. Each copy yields a qubit `|phi_k>` with a **known, uniform**
label `k in Z/NZ`.

*Approximation.* Exact `QFT_N` has irrational entries; the `delta`-approximate
transform uses `O(n^2)` controlled rotations, each Clifford+T-synthesized to
operator error `delta/n^2` with `O(log(n^2/delta)) = O(n)` T-gates
(Ross–Selinger), `O(n^3)` gates total. The prepared qubit is within trace
distance `delta` of ideal `|phi_k>`. The whole algorithm touches at most
`R * 2^D * m <= 2^{6 sqrt n}` prepared qubits (Section 6); by the triangle
inequality for trace distance under any quantum channel, the total deviation from
the ideal analysis is `<= 2^{6 sqrt n} * 2^{-3n} = 2^{-Omega(n)}`, carried into
the Section 5 union bound. Charged cost per extraction: `O(n^3)` operations plus
address charges; one source copy at cost `n+1`; peak `O(n)` qubits, `O(n)`
classical bits.

## 2. Phase vectors and the collimation combine

A **phase vector** with known label list `K = (k_0,...,k_{L'-1})`, `k_j in Z`, is
the `ceil(log2 L')`-qubit state `|V_K> = L'^{-1/2} sum_j w^{k_j s} |j>`. We track
`K` classically throughout (labels known; `s` unknown). A single `|phi_k>` is
`|V_{(0,k)}>`.

**Width-`L` leaf.** Tensor `m` fresh qubits `|phi_{a_1}>,...,|phi_{a_m}>`:
`|V_leaf> = 2^{-m/2} sum_{e in {0,1}^m} w^{(sum_i e_i a_i) s} |e>`, a width-`L`
phase vector whose label of basis state `e` is the subset sum
`sum_i e_i a_i in [0, m(N-1)]`. Its label list (all `2^m` subset sums, indexed by
`e`) is stored classically in `O(2^m m n)` operations. The leaf's labels lie in
the interval `[0, m(N-1)]` of length `Lam_0 = m(N-1) < m 2^n`.

**Combine.** Given two width-`L` vectors `|V_K>, |V_{K'}>` with labels in known
aligned integer intervals `I, I'` of equal length `Lam`:
1. Tensor to `(L^2)^{-1/2} sum_{j,j'} w^{(k_j+k'_{j'})s}|j,j'>`; combined label
   `c = k_j + k'_{j'} in I+I'`, an interval of length `2 Lam`, known classically.
2. Set bin width `W = ceil(2 Lam / L)` (so `<= L` bins tile `I+I'`). Compute
   `tag = floor((c - base)/W)` (`base = min(I+I')`) into an ancilla by reversible
   integer arithmetic (`O(n)` gates) and measure it, obtaining `b`.
3. Keep the post-measurement state: the phase vector of the sublist
   `{ c : tag = b }`, all labels in the length-`W` interval
   `[base + bW, base + (b+1)W)`. Reindex; if the sublist exceeds `L` entries,
   **truncate** to any `L` of its indices (projection onto `L` coordinates and
   renormalization). The result is a valid width-`<=L` phase vector whose labels
   lie in an interval of length `W <= 2 Lam / L + 1`.

Step 3 is exact (projection onto a tag eigenspace preserves the amplitudes
`w^{c s}`); no approximation beyond Section 1. The measured bin is nonempty by
definition (a basis state carries the observed tag), so a combine never produces
an empty vector. Charged cost: forming/binning the `L^2` combined labels is
`O(L^2 n)` classical operations plus `O(L^2 n)` address charges; the quantum tag
circuit is `O(n)` gates on `O(m + n)` qubits.

## 3. Range-reduction sieve tree

Use a **balanced binary tree of depth `D`** (Section 0). Its `2^D` leaves are
width-`L` leaves (Section 2), labels in intervals of length `Lam_0 < m 2^n`. Each
internal node combines its two children (same interval length `Lam_i` by
induction) producing a vector of interval length
`Lam_{i+1} <= 2 Lam_i / L + 1 = 2 Lam_i / 2^m + 1`.

**Interval recursion.** For `m >= 2`, `2/2^m <= 1/2`, so while `Lam_i >= 4` we
have `Lam_{i+1} <= Lam_i / 2 + 1 <= (3/4) Lam_i`. Hence after
`t` levels `Lam_t <= (3/4)^t Lam_0 + 4`, and `Lam_t <= 3` once
`(3/4)^t Lam_0 <= 1`, i.e. `t >= log_{4/3}(Lam_0) = O(n / 1) `... more tightly we
use the raw halving bound `Lam_{i+1} <= 2 Lam_i / 2^m + 1`: after `D-1` levels,
`Lam_{D-1} <= Lam_0 / 2^{(m-1)(D-1)} + 2 <= m 2^n / 2^{(m-1)(D-1)} + 2`. By the
choice of `D` in Section 0, `(m-1)(D-1) >= n + log2 m`, so
`Lam_{D-1} <= 1 + 2 = 3`. The last (`D`-th) level then uses `W = 2`, giving a
root interval of length `<= 2`, i.e. the root labels lie in some known
`{a, a+1}`.

(Each level reduces the interval length by a factor `~L/2 = 2^{m-1} = 2^{sqrt
n-1}`; `D = O(sqrt n)` levels suffice to collapse an `n`-bit range to width `2`.
This is why the tree depth is `O(sqrt n)`, hence `2^D = 2^{O(sqrt n)}` leaves —
the subexponential sample count. We never rely on bin fullness; only that the
measured bin is nonempty.)

## 4. A run outputs a unit-gap phase qubit

Evaluate the tree **depth-first (post-order)**: at any instant only the vectors
on the current root-to-leaf path and at most one completed sibling per level are
stored — at most `2D = O(sqrt n)` width-`<=L` vectors. When the walk first needs
a leaf, consume `m` fresh source copies to build it (Section 2).

At the root, `K* subseteq {a, a+1}` with `a` known. Inspect `K*` classically:
- If both `a` and `a+1` occur in `K*`, truncate to `(a, a+1)`. The state is
  `2^{-1/2}(w^{a s}|0> + w^{(a+1)s}|1>) = w^{a s}(|0> + w^{s}|1>)/sqrt 2`. Output
  this **unit-gap phase qubit** `|u> = (|0> + w^{s}|1>)/sqrt 2` (the global phase
  `w^{a s}` is irrelevant to Section 5) — i.e. `|phi_1>`.
- Else (`K* subseteq {a}`): the run is **unproductive**; output "fail".

**Productivity lower bound `p >= 2^{-2m}`.** The two children of the root (level
`D-1`) have labels in known intervals of length `Lam_{D-1} <= 3` each; their
combined interval has length `<= 6`, tiled by `W = 2` into `<= 3` bins, from
`L^2` combined basis states. The root bin `{a, a+1}` contains both residues iff
the childrens' integer sumset contains two consecutive values; a sufficient
condition is that not all labels of a child share one parity. Each child descends
from width-`L` leaves whose labels are subset sums of `m` independent uniform
labels in `[0,N)`; a leaf has both an odd and an even input label with
probability `>= 1 - 2^{-(m-1)}`, so its subset-sum set contains both parities,
and integer addition and binning preserve the presence of both parities up the
tree. Hence with probability `>= 1/2` the root sumset contains two consecutive
integers, so some `W=2` bin holds both residues; that bin has `>= 2` of the
`L^2` basis states, so it is the measured outcome with probability `>= 2/L^2 =
2^{-(2m-1)}`. Thus `p >= (1/2) 2^{-(2m-1)} = 2^{-2m}`. (The bound is loose; any
inverse-subexponential `p` gives index `1/2`.)

Runs use disjoint fresh copies and independent measurements, so productivities
are independent. With `R = 16(n+1) 2^{2m+1} >= 32(n+1)/p` runs, the expected
number of productive runs is `>= 32(n+1)`; by a Chernoff bound the probability of
fewer than `mcnt = 8(n+1)` productive runs is `<= exp(-32(n+1)/8) <= 2^{-(n+1)}`.
So with probability `>= 1 - 2^{-(n+1)}` we obtain `>= 8(n+1)` unit-gap qubits.

## 5. Recovering s (robust phase estimation)

Each unit-gap qubit is `|u> = (|0> + w^{s}|1>)/sqrt 2` up to a global phase,
`w = e^{2 pi i/N}`; write `theta = s/N in [0,1)`. Single-qubit measurements are
global-phase insensitive. For a control angle `alpha`, apply
`diag(1, e^{-2 pi i alpha})` (Clifford+T-synthesized to `2^{-3n}`, `O(n)` T-gates)
and measure in `{|+>,|->}`: `Pr[+] = cos^2(pi(theta - alpha))`.

Distribute the `mcnt = 8(n+1)` qubits over the Kitaev phase-estimation angle
schedule `alpha in {0, 2^{-1}, ..., 2^{-(n+1)}}` with `O(1)` repetitions per scale
and majority rounding; standard robust phase estimation returns `theta_hat` with
`|theta_hat - theta| < 1/(2N)` with probability `>= 1 - 2^{-(n+1)}`. Admissible
`s/N` are `1/N`-separated, so `round(theta_hat * N) = s` exactly.

**Total success.** Failures: (i) `< mcnt` productive runs, `<= 2^{-(n+1)}`;
(ii) phase-estimation error, `<= 2^{-(n+1)}`; (iii) cumulative preparation
deviation (Section 1), `<= 2^{-Omega(n)}`. For `n >= 16` the sum is `<= 1/3`, so
CSRR outputs the exact `s` with probability `>= 2/3`, unconditionally, for every
`N` and `s`, on every branch (unproductive runs charged in Section 6). No
distributional assumption and no uncharged postselection.

## 6. Charged-cost accounting

Per run (one depth-`D` tree, `D <= 2 sqrt n`, `2^D <= 2^{2 sqrt n}` leaves,
`2^D - 1` internal combines):
- **Source copies**: `2^D` leaves times `m` copies `= m 2^D <= sqrt n * 2^{2 sqrt
  n}`.
- **Combines**: `2^D - 1 <= 2^{2 sqrt n}`, each on two width-`<=L` vectors:
  `L^2 = 2^{2m} <= 2^{2 sqrt n + 2}` combined labels, cost `O(L^2 n)` classical
  operations and address charges, `O(n)` quantum gates on `O(m+n)` qubits.
- **Leaf extraction**: `m 2^D` QFT extractions at `O(n^3)` each.
- **Time per run**:
  `O(2^{2 sqrt n}) * O(2^{2 sqrt n} n) + O(sqrt n * 2^{2 sqrt n}) * O(n^3)
   = O(2^{4 sqrt n} n)` (the combine term dominates).

Over `R = 16(n+1) 2^{2m+1} <= 32(n+1) 2^{2 sqrt n + 2}` runs:
```
Q = R * m 2^D  <= 32(n+1)2^{2 sqrt n+2} * sqrt n * 2^{2 sqrt n}
              = O(2^{4 sqrt n} n^{2.5})         <= O(2^{6 sqrt n} n^2),
T = R * O(2^{4 sqrt n} n)
              = O(2^{2 sqrt n} n) * O(2^{4 sqrt n} n)
              = O(2^{6 sqrt n} n^2)             <= O(2^{6 sqrt n} n^3),
```
and each source copy's `n+1` charge is `Q(n+1) = O(2^{4 sqrt n} n^{3.5}) <=
O(2^{6 sqrt n} n^3)`, already inside `T`. Recovery (Section 5) adds `O(n)` qubits
and `O(n^2)` gates, negligible. All failed/unproductive runs perform the full
`2^D - 1` combines and `2^D` leaf acquisitions and are included above.

### 6.1 Space

Depth-first evaluation stores at most `2D = O(sqrt n)` width-`<=L` vectors (the
current path plus one completed sibling per level), plus `O(n)` reused ancilla and
tag qubits, plus the `mcnt = O(n)` collected unit-gap qubits.

- **Quantum**: `O(sqrt n)` vectors times `ceil(log2 L) = O(sqrt n)` qubits, plus
  `O(n)` ancillas `= O(n)` qubits. Declared `S_Q = O(n^2)`; growth index `0`.
- **Classical**: label lists of `O(sqrt n)` width-`L` vectors, each `L = 2^m`
  labels of `O(n)` bits `= O(sqrt n * 2^{sqrt n} * n) = O(2^{sqrt n} n^{1.5})`.
  Declared `S_C = O(2^{6 sqrt n} n^2)`; growth index `1/2`.

### 6.2 Growth indices g(B)

For `B(n) = 2^{6 sqrt n} n^c` (any fixed `c >= 0`): `log2 B = 6 sqrt n + c log2 n`,
`log2 log2 B = (1/2) log2 n + O(1)`, so `g(B) = limsup (log2 log2 B)/log2 n =
1/2`. Hence `T, S_C, Q` have index `1/2`. For `B(n) = n^2`:
`log2 log2 B = log2(2 log2 n) = O(log log n)`, so `g = 0`. Thus the four indices
are `[ time 1/2 , classical_space 1/2 , quantum_space 0 , samples 1/2 ]`, and —
only time being a numeric objective — the published score vector is `[1/2]`.

## 7. Fractional error tolerance

The analysis assumes every acquired copy is an independent ideal coset state. We
declare the clean guarantee `epsilon(n) = 0` with error model: "All acquired
copies are independent ideal coset states rho_s; the proof certifies no behaviour
for malformed copies." No positive tolerance is claimed; this is not a claim that
positive tolerance is impossible. The clean-input problem of `rules.md` is solved.

## 8. Summary (single algorithm CSRR, one configuration)

```
T(N,s)    = O(2^{6 sqrt n} n^3)   envelope 2^{6 sqrt n} n^3   index 1/2
S_C(N,s)  = O(2^{6 sqrt n} n^2)   envelope 2^{6 sqrt n} n^2   index 1/2
S_Q(N,s)  = O(n^2)                envelope n^2                index 0
Q(N,s)    = O(2^{6 sqrt n} n^2)   envelope 2^{6 sqrt n} n^2   index 1/2
epsilon(n)= 0
```

All hold jointly, on every branch (unproductive runs, all measurements, source
acquisition at cost `n+1`, address charges, gate synthesis), with unconditional
full-secret success `>= 2/3` for every `N >= 2`, `s in Z/NZ`, absolute constants.
The time growth index is `1/2`; CSRR matches the known subexponential class and
does not reach the `2^{O(n^{1/3})}` goal.
