# RCS: a recursive collimation sieve with density-QFT decoding for the DCP

This note specifies one uniform quantum algorithm **RCS** that solves the Dihedral
Coset Problem of `rules.md` for every integer `N >= 2` and every `s in Z/NZ`, and
proves, for that single algorithm, the four charged-cost bounds together with the
fifth (tolerance) claim:

```
T(N,s)   = O(2^(5 sqrt n) n^4)   total charged work        growth index 1/2
S_C(N,s) = O(2^(3 sqrt n) n^2)   peak classical bits        growth index 1/2
S_Q(N,s) = O(n^2)                peak qubits                growth index 0
Q(N,s)   = O(2^(3 sqrt n) n^3)   source copies (all failed/discarded included)  index 1/2
epsilon(n) = 0                   clean independent-copy model (unscored)
```

`n = ceil(log2 N)`, all constants absolute, success probability `>= 2/3` for every
`N` and `s`, every bound holding jointly on every execution branch (with the
explicit restart cutoff of §4). **The time growth index is 1/2 — the known
Kuperberg/Regev state of the art; RCS does not reach the `2^{O(n^{1/3})}` goal and
claims no progress toward it.** Logs are base two; `w = e^{2*pi*i/N}`. The declared
exponential constants (5, 3) are deliberately loose; only that each exponent's
dominant term is `c * n^{1/2}` with `c>0` matters for the index.

## 0. Parameters

Fix `N >= 2`, `n = ceil(log2 N)` so `2^{n-1} < N <= 2^n`. For `n <= 64` run the finite
exhaustive-shift baseline (try every candidate shift, `n+2` phase tests each;
`O(2^n n^4)` work, absorbed into the constants at these finitely many `n`); assume
`n >= 65`. Set
```
m = ceil(sqrt n),     L = 2^m          (vector width unit),
W = ceil(n/m) <= sqrt n + 1            (number of secret windows),
```
RCS recovers `theta = s/N in [0,1)` as `W` consecutive `m`-bit windows and sets
`s = round(theta * N)`. Window `t in {0..W-1}` is obtained from `R = 256*(n+1)`
independent *productive* sieve runs (definition in §4), each of charged size
`2^{O(sqrt n)}`.

## 1. Phase qubits from source copies (one copy each)

Apply a `delta`-approximate inverse `QFT_N` (`delta = 2^{-4n}`, `O(n^2)` controlled
rotations, each Ross–Selinger-synthesised with `O(n)` T-gates, `O(n^3)` gates total)
to the coset register of one source copy and measure it. This returns a **known,
uniform** integer label `k in {0..N-1}` and leaves the shift register in
`|phi_k> = (|0> + w^{k s}|1>)/sqrt 2` (the `x`-translation is a global phase, so the
identity holds for the mixed source `rho_s`). The prepared qubit is within trace
distance `delta` of the ideal `|phi_k>`; RCS touches at most `2^{4 sqrt n}` prepared
qubits (§5), so the total deviation from the ideal analysis is
`<= 2^{4 sqrt n} * 2^{-4n} = 2^{-Omega(n)}`, carried into the §5 union bound.
Cost: one copy (charge `n+1`), `O(n^3)` gates, `O(n)` qubits, `O(n)` classical bits.

## 2. Phase vectors, the combine operation, and the width invariant

A **phase vector** is a register holding `|V> = |S|^{-1/2} sum_{k in S} w^{k s} |k>`
for a known finite multiset of integer labels `S subset Z_{>=0}` (labels are kept as
plain integers, never reduced mod `N`; `w^{k s}=e^{2*pi*i*k*s/N}` is still defined).
`|S|` is the **width**. A single extracted qubit is the width-2 vector `{0,k}`.

**Leaf.** Tensor `m` fresh qubits `|phi_{a_1}>..|phi_{a_m}>`: a width-`L` vector whose
basis state `e in {0,1}^m` carries label `sum_i e_i a_i`. Cost: `m` copies,
`O(n)` gates, stored as an `m`-qubit register with the classical list of its `L`
labels (materialised lazily; see §6).

**Combine (collimation).** Given two vectors `|V_1>,|V_2>` (widths `w_1,w_2`, labels
in known aligned windows) and a bucket count `r`:
1. tensor to `|V_1>|V_2> = (w_1 w_2)^{-1/2} sum_{k_1,k_2} w^{(k_1+k_2)s}|k_1,k_2>`;
   the combined label `k_1+k_2` lies in a known window of length `<= 2*Lambda`;
2. compute, into an ancilla, an `r`-valued **tag** `tau(k_1+k_2)` and measure it,
   obtaining a value `b` (a bucket). The tag is either the low `log2 r` bits of the
   combined label (**low-collimation**, used to zero low bits) or the index of the
   length-`ceil(2 Lambda / r)` sub-window containing it (**window-collimation**);
3. keep the surviving sublist (labels with `tau=b`), coherently re-index it, and (for
   low-collimation) subtract the known constant so kept labels are `≡ 0` modulo the
   zeroed power of two.

Step 3 is exact and unitary on the kept subspace. Combine cost on widths `w_1,w_2`:
`O(w_1 w_2 * n)` classical operations and address charges, `O(log(w_1 w_2)+n)` gates,
`O(log(w_1 w_2)+n)` qubits. We **cap** every kept width at `L` by retaining, if more
than `L` labels survive, the `L` labels in the shortest window that holds `>= L` of
them (a classical choice on the known labels, applied coherently), so `w_1,w_2 <= L`
always and a combine costs `O(L^2 n)`.

**Measured-bucket lemma (Cauchy–Schwarz).** In a combine the bucket `b` is observed
with probability `|B_b| / (w_1 w_2)` (`|B_b|` = number of kept labels, equal to the
measured subvector's width before capping), because amplitudes have equal modulus
`(w_1 w_2)^{-1/2}`. Hence `E[|B_b|] = sum_b |B_b|^2/(w_1 w_2) >= (w_1 w_2)/r`, and the
probability mass on buckets with `|B_b| < (w_1 w_2)/(2 r)` is at most
`r * ((w_1 w_2)/(2r)) / (w_1 w_2) = 1/2`. Therefore
```
Pr[ |B_b| >= (w_1 w_2) / (2 r) ] >= 1/2.                     (*)
```

**Width invariant.** Call a vector *good* if its width is `>= L/2`. Take `r = L/4`.
Two good vectors (`w_1,w_2 >= L/2`) combine, by `(*)`, to a bucket of size
`>= (L/2)^2 / (2 * L/4) = L/2` with probability `>= 1/2`; capping keeps it in
`[L/2, L]`. So **a combine of two good vectors is good with probability `>= 1/2`,
independently across combines that use disjoint fresh leaves** (independent fresh
labels, independent measurement). With `r = L/4`, window/low-collimation shrinks the
relevant window length by a factor `r/2 = L/8 = 2^{m-3}` per good combine, i.e. it
fixes `m-3` more bits.

## 3. One sieve run for window `t`

Goal of a window-`t` run: output a good vector all of whose labels satisfy
`k ≡ 0 (mod 2^{t m})` and lie in a window of length `L * 2^{t m}` (equivalently, the
high parts `j = k / 2^{t m}` lie in a length-`L` window). Then (§5) a QFT over the
`j`-index decodes window `t` of `theta`.

Use a **balanced binary tree** of depth
`D = ceil( n / (m-3) ) + 2 = O(sqrt n)`. Its leaves are §2 leaves. Internal nodes are
combines with `r = L/4`: the lowest `ceil(t m /(m-3))` levels use low-collimation
(zeroing the low `t m` bits), the remaining levels use window-collimation (shrinking
the `j`-window from `< 2^{n}` down to `L`). Because each good combine fixes `m-3`
bits and `D (m-3) >= n`, the root's labels have the low `t m` bits zeroed and `j` in a
length-`L` window. The tree is evaluated **depth-first**, so only `O(D)=O(sqrt n)`
vectors (each width `<= L`) are ever stored at once.

**Restart-until-good.** Produce each node by the recursive rule: to obtain one good
node at level `i+1`, repeatedly (a) obtain two good level-`i` nodes, (b) combine them;
accept on a good result, else discard both inputs and the result and retry. By the
width invariant each attempt succeeds with probability `>= 1/2`, independently, so the
number of attempts is stochastically `<= Geometric(1/2)`. Let `A_i` be the expected
number of leaves consumed per good level-`i` node: `A_0 = 1` (a leaf is good),
`A_{i+1} = 2 * (2 A_i) = 4 A_i`, so `A_D = 4^D = 2^{O(sqrt n)}`. A good leaf is free of
failure, so good roots are produced with only this expected overhead.

## 4. Productivity and the every-branch cutoff

A run is **productive** if it returns a good root within a cap of
`C = 2^{3 sqrt n}` leaf-acquisitions/combines. Since the per-good-root leaf count is a
sum of independent geometric variables with mean `A_D = 4^D <= 2^{2 sqrt n + 2}`, a
Chernoff/Markov bound gives `Pr[run exceeds C] <= 2^{-Omega(n)}`, so productivity
holds with probability `>= 1/2`. A run that hits the cap is aborted and charged in
full (§6). Over `R = 256(n+1)` independent runs per window, the number of productive
runs is `>= 64(n+1)` except with probability `<= 2^{-(n+1)}` (Chernoff). All runs,
productive or not, are charged.

## 5. Decoding a window, and stitching the secret

**Density-QFT lemma.** Let `|psi> = |S|^{-1/2} sum_{i in S} e^{2 pi i beta i} |i>` with
`S subset {0..L-1}`, `|S| >= L/2`, and let `y` be the result of the inverse QFT over
`Z_L` measured in the computational basis. Then
`Pr[ |y - beta L| mod L <= 1 ] >= 1/4`. *Proof.* The overlap of `|psi>`
with the exact tone `|beta> = L^{-1/2} sum_{i} e^{2 pi i beta i}|i>` is
`<beta|psi> = (|S| L)^{-1/2} sum_{i in S} 1 = sqrt(|S|/L) >= 1/sqrt 2`, so `|psi>` has
`>= 1/2` of its probability mass on the tone `|beta>`. Expanding `|beta>` in the QFT
basis, its weight on the three computational `y` with `y/L` nearest `beta` is the
Dirichlet-kernel mass `>= (2/pi)^2` of `|| |beta> ||^2`. Measuring `|psi>` therefore
returns a `y` within one bin of `beta L` with probability
`>= (1/2) * (2/pi)^2 >= 1/4`. QED.

A productive window-`t` run outputs a good vector; re-indexing its labels by
`i = (k/2^{t m}) - a in {0..L-1}` (labels `≡0 mod 2^{t m}`, high part in a length-`L`
window at offset `a`, `|S| >= L/2`) gives exactly the state of the lemma with
`beta = frac(2^{t m} * s / N)` (since `w^{k s} = e^{2 pi i (2^{t m} j) s/N}`). Applying
the inverse QFT over `Z_L` and measuring yields, with probability `>= 1/4`, an estimate
of `beta_t = frac(2^{t m} s / N)` to additive error `<= 1/L = 2^{-m}`. Over the
`>= 64(n+1)` productive runs the rounded-to-`1/L` majority equals the true
`round(beta_t L)` except with probability `<= 2^{-(n+1)}` (Chernoff on the `>=1/4`
per-run success). This reads the `m` bits of `theta = s/N` at binary positions
`[t m, (t+1) m)`, because multiplying `theta` by `2^{t m}` shifts those bits into the
leading fraction that the `1/L`-resolution QFT resolves.

**Stitching (general `N`).** The windows `beta_0,..,beta_{W-1}` are the successive
`m`-bit blocks of `theta`'s binary expansion, each known to additive `2^{-m}`, i.e. up
to a one-unit carry at the block's low end. Reconstruct `theta` most-significant block
first, using one overlap bit between consecutive blocks to absorb the carry; this
yields `theta` to additive error `< 1/(2N)`. Admissible values `s/N` are `1/N`-separated,
so `round(theta * N) = s` exactly. Only index-register QFTs over `Z_L` are used; no
arithmetic structure of `N` is assumed, so the decoder is uniform in `N`
("free-frequency": `beta_t` is an arbitrary real resolved by the QFT).

**Total success.** Failure sources, each `<= 2^{-(n+1)}` or `2^{-Omega(n)}`: too few
productive runs in some window (`<= W 2^{-(n+1)}`); a window majority wrong
(`<= W 2^{-(n+1)}`); a stitch carry (`<= W 2^{-(n+1)}`, absorbed by the overlap bit);
preparation deviation (`2^{-Omega(n)}`). For `n >= 65`, `W <= sqrt n + 1`, the sum is
`< 1/3`. Hence RCS outputs the exact `s` with probability `>= 2/3`, for every `N>=2`
and `s`, on every branch.

## 6. Charged-cost accounting

Per productive window run: at most `C = 2^{3 sqrt n}` combines/leaf-acquisitions
(cutoff). Each leaf = `m` source copies and `O(n^3)` extraction gates; each combine
costs `O(L^2 n)` classical ops (widths capped at `L=2^{m}=2^{O(sqrt n)}`), `O(n)` gates.
Each source copy pays its `n+1` acquisition charge and `O(n^2)` move cost. Thus:
```
copies/run <= C * m                 = O(2^{3 sqrt n} * sqrt n),
work/run   <= C * O(L^2 n)          = O(2^{3 sqrt n} * 2^{2 sqrt n} * n) = O(2^{5 sqrt n} n).
```
(The cutoff `C=2^{3 sqrt n}` already exceeds the expected `A_D=2^{2 sqrt n+2}`; using it
as a hard per-branch bound keeps every bound worst-case.) Over `R=256(n+1)` runs per
window and `W <= sqrt n + 1` windows:
```
Q = R W * O(2^{3 sqrt n} sqrt n) = O(2^{3 sqrt n} n^3)          index 1/2,
T = R W * O(2^{5 sqrt n} n)      = O(2^{5 sqrt n} n^3)  <= O(2^{5 sqrt n} n^4)  index 1/2.
```
Each copy's `n+1` charge and `O(n^2)` moves are inside `T`. The `O(n)`-qubit QFTs and
`O(n^3)` syntheses are lower order.

**Space.** Depth-first evaluation stores `O(D)=O(sqrt n)` live vectors, each an
`O(sqrt n)`-qubit register plus its classical label list of `<= L` entries of `O(n)`
bits, plus `O(n)` ancillas and the `O(n)`-bit running window estimates.
```
S_Q = O(sqrt n) registers * O(sqrt n) qubits + O(n) = O(n) qubits <= O(n^2)   index 0,
S_C = O(sqrt n) * L * O(n) bits = O(2^{sqrt n} n^{3/2}) <= O(2^{3 sqrt n} n^2) index 1/2.
```

**Growth indices.** For fixed `c>0,d>=0`, `g(2^{c sqrt n} n^d) = limsup_{n}
(log2 log2 (2^{c sqrt n} n^d))/log2 n = limsup ((1/2) log2 n + O(1))/log2 n = 1/2`, and
`g(n^2)=0`. So the indices are `[T 1/2, S_C 1/2, S_Q 0, Q 1/2]`, published score `1/2`.

## 7. Fractional error tolerance (fifth claim)
The analysis assumes every acquired copy is an independent ideal coset state; RCS
declares `epsilon(n) = 0`, error model "all acquired copies are independent ideal
coset states; no behaviour is certified for malformed copies." No positive tolerance
is claimed and none is claimed impossible.

## 8. Summary
One algorithm RCS, every `N>=2` and `s`, success `>= 2/3`, every bound jointly on every
branch with the §4 cutoff, absolute constants:
`T=O(2^{5 sqrt n} n^4)` (index 1/2), `S_C=O(2^{3 sqrt n} n^2)` (1/2),
`S_Q=O(n^2)` (0), `Q=O(2^{3 sqrt n} n^3)` (1/2), `epsilon=0`. Time index 1/2 matches the
known subexponential class and does not reach `2^{O(n^{1/3})}`.
