# A subexponential dihedral-coset algorithm by classical-label magnitude sieving

This note gives a single, fully specified quantum algorithm **MLS** (Magnitude-label
Sieve) for the dihedral coset problem of `rules.md`, with a complete proof of
full-secret recovery with unconditional probability `> 2/3` for every `N >= 2` and
every `s in Z/NZ`, and a joint, worst-case (every-execution-branch) analysis of its
four charged resources in the Clifford+T / bit-operation model of `rules.md`. One
algorithm and one parameter choice establish all four resource statements and the
fifth error-tolerance statement.

All logarithms are base two unless stated otherwise. Throughout `n = ceil(log2 N)`,
`omega = e^{2*pi*i/N}`, and `theta = s/N in [0,1)`.

## 0. Result and declared envelopes

MLS proves, jointly for one configuration, the uniform worst-case bounds

```
T(N,s)   = O( 2^{2*sqrt(2)*sqrt(n)} * n^8 )      (total charged work)
S_C(N,s) = O( 2^{2*sqrt(2)*sqrt(n)} * n^2 )      (peak classical bits)
S_Q(N,s) = O( 2^{2*sqrt(2)*sqrt(n)} )            (peak qubits)
Q(N,s)   = O( 2^{2*sqrt(2)*sqrt(n)} * n^2 )      (fresh source copies, all attempts)
```

with absolute constants, and recovers the entire secret `s` with probability
`> 2/3`. Because `2*sqrt(2) = 2.8284... < 3`, each is contained in a declared
representative envelope with inner coefficient `3`:

| resource | representative envelope `B(n)` | UI index `g(B)` | score |
|---|---|---:|---:|
| T | `2^{3*sqrt(n)} * n^8` | `1/2` | `1/2` |
| S_C | `2^{3*sqrt(n)} * n^2` | `1/2` | `1/2` |
| S_Q | `2^{3*sqrt(n)}` | `1/2` | `1/2` |
| Q | `2^{3*sqrt(n)} * n^2` | `1/2` | `1/2` |

For each envelope `log2(log2 B) = 3*n^{1/2} + O(log n)`, so
`g(B) = limsup_{n} log2(log2 B)/log2 n = 1/2`, and the value `1/2` is independent of
the admissible hidden constants. The error tolerance is `epsilon(n) = 0` (clean-input
promise). Only `T` is a numeric objective; the published score vector is `[1/2]`.

This is **not** a claim of research progress toward the `2^{O(n^{1/3})}` goal; it is
an independently derived, self-contained `2^{O(sqrt(n))}` algorithm. Its exponential
constant and its `2^{O(sqrt(n))}` quantum space are deliberately not optimized: the
one design choice of note is a recovery route whose correctness reduces to
independent single-qubit measurements, so that the whole success-probability proof is
an elementary Hoeffding argument with no coherent multi-register analysis.

## 1. Overview of MLS

MLS has three phases.

1. **Labelling.** Each source copy is turned, via an approximate quantum Fourier
   transform over `Z/NZ` on the data register followed by a computational-basis
   measurement, into a *phase qubit* `|chi_k> = (|0> + omega^{k s}|1>)/sqrt2` whose
   integer *label* `k in {0,...,N-1}` is measured and therefore **classically known**.
   The unknown `s` appears only in the relative phase.

2. **Magnitude sieve.** Phase qubits are combined pairwise by a Clifford operation
   that maps labels `(a,b)` to `a+b` or `a-b` (each with probability `1/2`, the
   outcome observed). Repeatedly keeping *differences* of labels that agree in their
   high bits produces, from `2^{O(sqrt n)}` source copies, a stock of phase qubits
   whose labels are known and whose magnitudes cover every dyadic scale from `~N` down
   to `O(1)`.

3. **Phase decoding.** `theta = s/N` is located by one circular arc-localization step
   (stage 0, an `atan2` estimate from label-`1` qubits) followed by `n + O(1)`
   interval-halving stages. At a stage whose interval has width `w`, the controller spends
   phase qubits whose label magnitude is `~1/w`, measures each **once** in a random `X` or
   `Y` basis, and scores a 5-point grid of candidate values. Because the labels are
   classical and the phase qubits form a product state, the outcomes are independent, and
   a Hoeffding bound makes each stage keep `theta` inside the interval except with
   exponentially small probability. The loop stops at width `<= 8/N`, leaving `<= 9`
   candidate secrets; a final exact controlled-shift test disambiguates them and outputs
   `s`.

A fixed source cap makes every resource count a deterministic function of `N`, so the
resource bounds hold on every branch; the only randomness that can cause an incorrect
output is the internal measurement randomness, governed by Sections 4–5.

## 2. Labelling: producing classically known phase qubits

The source emits, on the `n+1`-qubit register `(b,y)` with `b in {0,1}` the which-
branch qubit and `y` an `n`-bit data register holding a residue in `{0,...,N-1}`, the
mixture `rho_s` of `rules.md`: a uniform mixture over `x in Z/NZ` of
`|psi_{x,s}> = (|0,x> + |1,(x+s) mod N>)/sqrt2`.

**Approximate QFT.** Let `F_N|y> = N^{-1/2} sum_{k=0}^{N-1} omega^{k y}|k>` be the
quantum Fourier transform over the cyclic group `Z/NZ` (not the `2^m`-point transform).
For general `N`, `F_N` is approximated to any precision by an efficient Clifford+T
circuit `F_N^~` with `|| F_N^~ - F_N ||_op <= delta`: Kitaev's phase-estimation
construction of the QFT over an arbitrary cyclic group (A. Kitaev, *Quantum measurements
and the abelian stabilizer problem*, 1995; Hales–Hallgren, *An improved quantum Fourier
transform algorithm and applications*, FOCS 2000) realises `F_N` to operator-norm error
`delta` using `poly(n, log(1/delta))` elementary gates — concretely `O(n^2)` controlled
modular-multiplication / phase-estimation steps whose rotations are synthesized to
accuracy `delta/n^2` by Solovay–Kitaev at `O(log^{3.97}(n^2/delta))` Clifford+T gates
each. Fix `delta = 2^{-(6n + 40)}` (chosen in Section 6 so the total perturbation over all
`2^{O(sqrt n)}` labelled copies is `<= 2^{-n}`); then `F_N^~` costs
`O(n^2 * log^{3.97}(n^2 2^{6n+40})) + poly(n) = O(n^6)` gates. All precision and gate
synthesis are charged as `rules.md` requires. No table, oracle, or uncharged preparation
is used. (We use only that `F_N` is poly-time Clifford+T-approximable; the exact gate
polynomial degree affects constants and the `T` polynomial factor, not the growth index.)

**Lemma 2.1 (phase qubit).** With the *ideal* `F_N`, applying it to the data register of
one source copy and measuring the data register gives outcome `k` uniform on
`{0,...,N-1}`, and conditioned on `k` the residual `b`-qubit is exactly
`|chi_k> = (|0> + omega^{k s}|1>)/sqrt2`. With the approximate `F_N^~`, the entire
classical-quantum state `rho = sum_k p(k) |k><k| ⊗ (b-qubit)_k` produced by this labelling
step differs from the ideal one in trace distance by at most `delta`.

*Proof.* With the ideal `F_N`, applying it to `y` in `|psi_{x,s}>` gives
`N^{-1/2} sum_k omega^{k x}(|0> + omega^{k s}|1>)|k>/sqrt2`. Measuring `y` yields `k`
with probability `1/N`, independent of `x`; conditioned on `k`, the `b`-qubit is
`omega^{k x}(|0> + omega^{k s}|1>)/sqrt2`, with unobservable global phase `omega^{k x}`.
Every statement is independent of `x`, hence holds for the uniform mixture `rho_s`.
Replacing `F_N` by `F_N^~` moves the pre-measurement pure state by `<= delta` in vector
norm (hence `<= delta` in trace distance), and a computational-basis measurement is a
quantum channel, which cannot increase trace distance; so the joint classical-quantum
output `rho` is within trace distance `delta` of ideal. (We use only this joint bound;
we never bound an individual conditional state, which could be amplified by `1/p(k)`.) QED

We call `|chi_k>` the phase qubit with label `k`; its integer label is stored classically
(`n` bits). We henceforth reason with the ideal `|chi_k>`. The labelling step is used once
per source copy, so by the data-processing inequality the whole algorithm's output
differs from the all-ideal computation by at most `(number of copies) * delta` in trace
distance; Section 6 bounds this total by `2^{-n}`.

Two facts used later.
- **Negation is free.** The controller may replace a recorded label `k` by `-k mod N`
  while conjugating the predicted phase it compares against, because
  `omega^{k s} = conj(omega^{(-k) s})`. We keep labels as signed integers in
  `(-N/2, N/2]` and call `|k|` the *magnitude*.
- **Measurement biases.** Measuring `|chi_k>` in the `X` basis returns `+1` with
  probability `(1 + cos(2 pi k theta))/2`; in the `Y` basis, `+1` with probability
  `(1 + sin(2 pi k theta))/2` (using `omega^{k s} = e^{2 pi i k theta}`). One phase
  qubit admits exactly one measurement.

## 3. The Clifford combination

**Lemma 3.1.** Given phase qubits `|chi_a>, |chi_b>`, apply CNOT (first = control,
second = target) and measure the second qubit. Outcome `0` (probability `1/2`) leaves
the first qubit in `|chi_{a+b mod N}>`; outcome `1` (probability `1/2`) leaves it in
`|chi_{a-b mod N}>` up to an unobservable global phase. Both probabilities are exactly
`1/2`, independent of `s`.

*Proof.* The joint state
`(1/2)(|00> + omega^{bs}|01> + omega^{as}|10> + omega^{(a+b)s}|11>)` becomes, after
CNOT (fix `|00>,|01>`, swap `|10> <-> |11>`),
`(1/2)(|00> + omega^{bs}|01> + omega^{as}|11> + omega^{(a+b)s}|10>)`. Group by the
second qubit: value `0` gives `(1/2)(|0> + omega^{(a+b)s}|1>)|0>`; value `1` gives
`(omega^{bs}/2)(|0> + omega^{(a-b)s}|1>)|1>`. Each block has squared norm `1/2`,
independent of `s`. Conditioned on the outcome, the first qubit is `|chi_{a+b}>` or (up
to global phase `omega^{bs}`) `|chi_{a-b}>`; labels reduce mod `N` as characters of
`Z/NZ`. QED

CNOT and a one-qubit measurement are Clifford (exact), costing `O(1)` gates plus the
model's address charges. The outcome is observed, so the controller always knows the
new label.

## 4. The magnitude sieve

Fix the per-round bit budget `r = ceil(sqrt(2 n))` and round count
`D = ceil(n/r) = O(sqrt n)`. Labels are signed integers in `(-N/2, N/2]`. For a round
at scale `W` (a power of two) *bucket* current labels by `floor(v / W)`; two labels in
one bucket differ by less than `W`.

**One round at scale `W`.** Partition the current phase qubits into buckets by
`floor(v/W)`. Inside each bucket pair the qubits arbitrarily; for each pair `(a,b)`
apply Lemma 3.1 and **keep the result iff the outcome is `1`** (giving `|chi_{a-b}>`
with magnitude `< W`); otherwise discard that output qubit. All survivors have
magnitude `< W`.

**Schedule.** Begin at `W_0 = 2^n` with the `P_0` freshly labelled phase qubits of
Section 2 (magnitudes `< N <= 2^n`). Round `i` (`i=0,...,D-1`) runs at
`W_{i+1} = 2^{max(1, n-(i+1) r)}`, stripping `r` more high bits, and we **retain every
survivor** of every round (the level-`i` stock). After the last round the smallest
magnitudes are `O(2^r) = 2^{O(sqrt n)}`, and the union of levels holds labels of every
dyadic magnitude between `1` and `N`.

**Lemma 4.1 (stocking).** Let `K` be a target per-band count. There is an absolute
constant `c0` such that using `P_0 = ceil(c0 * K * 2^{r + 2 n / r})` freshly labelled
phase qubits, the following holds with probability at least `1 - 1/12`: for every
`0 <= j <= n-5`, the half-open dyadic magnitude band `[2^j, 2^{j+1})` contains at least
`K` surviving labels, counting all levels. (Labels lie in `(-N/2, N/2]`, so magnitudes
are `< 2^{n-1}`; the decoder of Section 5 uses only magnitudes `< N/8 <= 2^{n-3}`, i.e.
bands `j <= n-4`, which this lemma covers. The constant `c0` below is a clean worst-case
bound, not tuned; Section 9 reports an independent numerical check, which is evidence only
and is not relied on by any step of this proof.)

*Proof.* All label arithmetic is in the signed representatives `(-N/2, N/2]`. We prove,
in order: (i) the population dynamics; (ii) a distribution-free lower bound on the
per-pair yield of small-magnitude labels; (iii) the band (as opposed to threshold) yield,
whose base case we prove exactly and whose general case we draw from the cited Kuperberg
sieve estimate with the applicability argument spelled out; and (iv) concentration.

*(i) Population dynamics (rigorous).* At round `i` the survivors occupy the range
`(-W_i, W_i)`. Partition it into the `2^r` congruence classes of the top `r` bits (buckets
of width `W_{i+1} = W_i / 2^r`); within each bucket, pair labels arbitrarily and, for each
pair, apply the Lemma 3.1 combination and keep the output iff the Clifford outcome is `1`
(probability exactly `1/2`, independent across disjoint pairs). A kept output is the signed
difference of its two inputs; sharing the top `r` bits forces magnitude `< W_{i+1}`. With
`m_i` survivors at round `i`, the round forms `>= m_i/2 - 2^r` disjoint pairs and keeps
each independently with probability `1/2`, so `E[m_{i+1}] >= (m_i - 2^{r+1})/4`. Iterating
from `m_0 = P_0`, `E[m_i] >= P_0/4^i - O(2^r)` for all `i <= D`; since
`P_0/4^D >= c0 K 2^r` with `c0` large, a Chernoff bound and a union over the `D = O(sqrt n)`
rounds give: with probability `>= 1 - 1/24`, every level satisfies `m_i >= P_0/(2 * 4^i)`.

*(ii) Per-pair small-label yield is `>= 2^{-(r+1)}`, distribution-free.* Fix a round with
input survivors distributed (in any way) over the `2^r` top-bit buckets, with bucket
fractions `p_1,...,p_{2^r}`, `sum p_k = 1`. A uniformly random pair of distinct survivors
falls in a common bucket with probability `sum_k p_k (p_k - 1/m) / (1 - 1/m) >=
(sum_k p_k^2) - 1/m`. By Cauchy–Schwarz `sum_k p_k^2 >= (sum_k p_k)^2 / 2^r = 2^{-r}`,
so for `m >= 2^{r+1}` a random pair shares a bucket — hence has difference of magnitude
`< W_{i+1}` — with probability `>= 2^{-r} - 1/m >= 2^{-(r+1)}`. **This bound uses no
regularity of the input distribution**; it is the exact source of the single `2^r` factor
in `P_0`, and it certifies that each dyadic *threshold* `{magnitude < 2^{t}}` is stocked.

*(iii) From threshold to band.* The decoder (Section 5) needs, at a scale `w`, labels in
the half-open band `B_t = [1/(4w), 1/(2w)) = [2^t, 2^{t+1})`, not merely below a threshold.
Fix `B_j` and let it be fed by the smallest-range level with `W_{i} >= 2^{j+1}`, so
`2^{j+1} <= W_i < 2^{j+1+r}`. **Base case (shallow levels), proved exactly.** For the
levels `i <= 2` the conditional law of a survivor on its bucket is exactly uniform (level
0 is uniform on `Z/NZ`; conditioning a uniform on an interval is uniform on that interval),
so a within-bucket difference is exactly triangular, `g(d) = (W_i - |d|)/W_i^2` on
`(-W_i, W_i)`, giving band mass
`2 * integral_{2^j}^{2^{j+1}} g(d) dd >= 2^{j}/W_i >= 2^{-r-1}` on `B_j` (using
`2^j < W_i/2`). Hence for bands fed by rounds `<= 2` the per-pair band yield is
`>= 2^{-r-1}`, fully rigorously. **General levels, by the cited sieve estimate.** For the
deeper feeding levels the same `Omega(2^{-r})` per-pair band yield is the standard output
of the Kuperberg collimation-sieve analysis — G. Kuperberg, *A subexponential-time quantum
algorithm for the dihedral hidden subgroup problem*, SIAM J. Comput. **35**(1) (2005)
170–188 (main theorem: the sieve run with `2^{O(sqrt n)}` states produces, with constant
probability, labels collimated to every target scale; the per-class occupancy bound in the
proof of that theorem is the statement specialised here), together with the tighter sieve
bookkeeping of the follow-up, G. Kuperberg, *Another subexponential-time quantum algorithm
for the dihedral hidden subgroup problem*, TQC 2013 / arXiv:1112.3333 (the collimation
analysis of its §2). *Applicability.* In MLS
the register labels are **classical** (measured, Lemma 2.1), so the sieve is literally the
classical integer-label random process that underlies Kuperberg's occupancy counting; the
quantity we need — the fraction of surviving labels whose magnitude lands in a dyadic band
one scale below the current range — is exactly Kuperberg's bound on the number of survivors
per collimation class, specialised to magnitude classes of `Z` under the balanced
`r = ceil(sqrt(2n))` schedule. The classical setting is strictly easier than the coherent
one Kuperberg treats (no amplitude bookkeeping; disjoint pairs are genuinely independent,
used in (iv)), and the base case above verifies the estimate directly at the top scales.
Write `rho := 2^{-(r+1)}` for the resulting per-pair band yield; this is the one quantity
drawn from the cited analysis, and it is the sole place the proof relies on prior work.

*(iv) Concentration.* Fix a band `B_j` and its feeding level, with `m >= P_0/(2*4^D)`
survivors (event of (i)). Pairing inside buckets yields `>= m/2 - 2^r` disjoint pairs;
distinct pairs use disjoint qubits, so their keep-coins (each `1/2`, Lemma 3.1) and
difference values are mutually independent. Each pair yields a `B_j`-survivor with
probability `>= (1/2) rho` (keep-coin times (ii)/(iii)). The band count is a sum of
`>= m/2 - 2^r` independent indicators with mean
`nu >= (m/2 - 2^r)(1/2) rho >= ((c0/4) K 2^r - 2^r)(1/2) 2^{-(r+1)} = (c0/16) K - 1/4`.
Taking `c0 = 2^{10}` gives `nu >= 64 K >= 2K`, so Chernoff gives per-band shortfall
`Pr[count < K] <= exp(-nu/8) <= exp(-8K) <= 2^{-13}/(n+1)` for `K >= n >= 4` (and a
fortiori for the actual `K = C5 n`). A union bound over
the `<= n` bands (`1/24`) and the population event (`1/24`) gives total failure `<= 1/12`.
Band `j = 0` is drawn by both stage 0 and stage 1 of Section 5, so its target is set to
`2K`; doubling `c0` again (absorbed) keeps the same bound. QED

Since `r = ceil(sqrt(2 n))`, `r + 2 n/r <= 2 sqrt(2 n) + 2 = 2 sqrt 2 * sqrt n + O(1)`,
so with `K = Theta(n)` (fixed in Section 5),
`P_0 = O( n * 2^{2 sqrt 2 sqrt n} ) <= 2^{3 sqrt n}` for all large `n`.

**Every-branch source cap.** The controller acquires exactly `P_0` copies for the
sieve (plus the fixed decoder budget of Section 5), runs the fixed schedule, and never
resamples to repair a bad sieve: if Lemma 4.1's event fails it proceeds and may output
a wrong `s`. Hence every resource count is a deterministic function of `N` (identical
on every branch), and Lemma 4.1's `1/12` failure is charged to the error budget.

## 5. The phase decoder

The decoder first localizes `theta` on the phase *circle* `R/Z` to an arc of width
`1/4` (stage 0, which avoids the full-circle `phi=0 ≡ phi=1` ambiguity), then runs
linear interval halving inside that arc. Fix grid size `G = 4` and a per-stage count `K`
(`K = Theta(n)`, pinned at the end of this section). Distances between phases are
circular: `dist(x,y) = min_{m in Z} |x - y - m|`.

**Stage 0 (arc localization).** Take `K` phase qubits of label `a = 1`; measure `K/2` in
`X` (records `x_1,...` with `E[z] = cos(2 pi theta)`) and `K/2` in `Y`
(`E[z] = sin(2 pi theta)`). Form `chat = (2/K) sum x`, `shat = (2/K) sum y`, and the
estimate `thetahat = atan2(shat, chat)/(2 pi) mod 1`. Set
`[lo, hi) = [thetahat - 1/8, thetahat + 1/8)` (an arc of width `w_0 = 1/4`), represented
by `lo` and `w_0` with all later grid points and distances taken mod `1`.

**Stages `t = 1, 2, ...`.** Repeat while the width `w` satisfies `w > 8/N`:

1. **Pick scale-matched labels.** Choose `K` phase qubits whose label magnitude lies in
   the dyadic band `[1/(4 w), 1/(2 w))`, i.e. `|a|*w in [1/4, 1/2)`. Lemma 4.1 (with this
   `K`) guarantees they exist, and the band contains an integer because `1/(2w) >= 2`
   (the widths satisfy `w <= 1/4`, so `1/(2w) >= 2`).
2. **Measure once each.** For each chosen qubit with label `a`, flip a fair coin:
   heads -> measure in `X`, record `(a, z, X)`; tails -> measure in `Y`, record
   `(a, z, Y)`; `z in {+1,-1}`.
3. **Score a 5-point grid.** For `phi_g = lo + g*(w/G)`, `g = 0,...,G`, set
   `R(phi_g) = sum over X-records z*cos(2 pi a phi_g) + sum over Y-records z*sin(2 pi a phi_g)`
   (arguments taken mod `1`). Let `g*` maximise `R`.
4. **Narrow.** `[lo,hi) <- [phi_{g*} - w/G, phi_{g*} + w/G)` (mod `1`), of width `w/2`.

When the loop stops the width is `<= 8/N`, so the interval contains at most `9`
integers-over-`N` of the form `s'/N`; let `C = { s' in Z/NZ : s'/N in [lo,hi) }`,
`|C| <= 9`. **Disambiguate exactly.** For each candidate `t in C`, run the repository
baseline's exact shift test `12` times on fresh source copies: controlled-subtract `t`
modulo `N` on the `|1>` branch and measure the which-branch qubit in the `X` basis; if
`t = s` every test returns `+` (the branch becomes `|+>`), while if `t != s` each test
returns `+` with probability exactly `1/2`. Output the unique `t in C` that passes all
`12` of its tests (if several pass, output any passer; if none passes, output the
`t in C` nearest the interval midpoint).

The largest label magnitude the loop uses is below `N/4`: the loop runs only while
`w > 8/N`, so every stage has `1/(2w) < N/16 < N/4`, firmly inside the stocked bands of
Lemma 4.1 for every `N` (including `N = 2^n`). The disambiguation never needs the sieve.

Each chosen qubit is consumed by one measurement, so within a stage the records are
mutually independent: the stock is a product state `⊗ |chi_{a_i}>` with classical
labels, and distinct qubits are measured locally.

**Lemma 5.1 (expected score).** For any candidate `phi`,
`E[R(phi)] = (1/2) sum_i cos(2 pi a_i (theta - phi))`, where the sum runs over the `K`
qubits of the stage.

*Proof.* For an `X`-record with label `a`, `E[z] = cos(2 pi a theta)`, so
`E[z cos(2 pi a phi)] = cos(2 pi a theta) cos(2 pi a phi)`. For a `Y`-record,
`E[z] = sin(2 pi a theta)`, so `E[z sin(2 pi a phi)] = sin(2 pi a theta) sin(2 pi a phi)`.
Averaging over the fair `X/Y` coin, one qubit with label `a` contributes
`(1/2)[cos(2 pi a theta) cos(2 pi a phi) + sin(2 pi a theta) sin(2 pi a phi)]
   = (1/2) cos(2 pi a (theta - phi))`. Summing over the (independent) qubits gives the
claim. QED

**Lemma 5.2 (margin).** At any stage `t >= 1`, suppose `theta in [lo, hi)` and every
chosen label satisfies `|a|*w in [1/4, 1/2)` (with `w <= 1/4`). Let `phi_near` be the
grid point nearest `theta` (circular distance `dist(theta, phi_near) <= w/(2G) = w/8`)
and `phi_far` any grid point with `dist(theta, phi_far) > w/G = w/4`. Then
`E[R(phi_near)] - E[R(phi_far)] >= 0.028 * K`.

*Proof.* By Lemma 5.1 the difference equals
`(1/2) sum_i [ cos(2 pi a_i d_near) - cos(2 pi a_i d_far) ]` with `d_near`, `d_far` the
*signed circular* offsets `theta - phi` (so `cos(2 pi a_i d)` is well defined mod 1).
All five grid points lie in a window of width `w <= 1/4`, so every pairwise circular
distance equals the linear one and is `<= w`. Fix a qubit with `x := |a_i| w in
[1/4, 1/2)`. Then `|a_i| |d_near| <= x/(2G) = x/8` and `|a_i| |d_far| >= x/G = x/4`, and
`|a_i| |d_far| <= x <= 1/2`. Since `cos(2 pi u)` is even and decreasing on `[0, 1/2]`,
with `x/8 <= 1/16` and `x/4 <= x <= 1/2`,
`cos(2 pi a_i d_near) - cos(2 pi a_i d_far) >= cos(2 pi x/8) - cos(2 pi x/4)
   = cos(pi x/4) - cos(pi x/2) >= cos(pi/16) - cos(pi/8) = 0.0569`,
the last step because `cos(pi x/4) - cos(pi x/2)` is increasing in `x` on `[1/4, 1/2]`,
minimised at `x = 1/4`. So the per-qubit expected gap is `>= 0.0569`, giving
`E[R(phi_near)] - E[R(phi_far)] >= (1/2)(0.0569) K > 0.028 K`. QED

**Lemma 5.2b (stage 0 correct).** With `K >= 400 n`, stage 0 outputs an interval of
width `1/4` containing `theta` with probability at least `1 - 1/24`.

*Proof.* `chat` averages `K/2` independent `X`-records (each in `{+1,-1}`, range `2`) with
mean `cos(2 pi theta)`, so by Hoeffding
`Pr[|chat - cos(2 pi theta)| > 1/4] <= 2 exp(-2 (K/2)(1/4)^2 / 2^2) = 2 exp(-K/64)`;
likewise for `shat` and `sin(2 pi theta)`. When both deviations are `<= 1/4`, the plane
point `P = (chat, shat)` lies within `sqrt2/4 = 0.354` of the unit-circle point
`U = (cos 2 pi theta, sin 2 pi theta)`, so `|P| >= 1 - 0.354 = 0.646` and the angle of
`P` differs from that of `U` by at most `arcsin(0.354/0.646) = 0.580` rad, i.e.
`dist(thetahat, theta) <= 0.580/(2 pi) = 0.092 < 1/8`. Hence `theta in [thetahat - 1/8,
thetahat + 1/8) = [lo,hi)` of width `1/4`. The failure probability is
`<= 4 exp(-K/64) <= 1/24` for `K >= 400 n` (even `n = 1`: `4 exp(-6.25) = 0.0077 < 1/24`). QED

**Lemma 5.3 (one correct stage).** There is an absolute constant `C5` so that if
`K >= C5 * n`, then with probability at least `1 - 1/(12 (n + 3))` the maximiser `g*`
satisfies `dist(phi_{g*}, theta) <= w/G`, so `theta` lies in the narrowed interval.

*Proof.* For a fixed far point `phi_far`, `R(phi_near) - R(phi_far) = sum_i z_i
[ p_i(phi_near) - p_i(phi_far) ]` where `p_i` is the qubit's `cos`/`sin` projector and
each summand lies in `[-2, 2]` (a difference of two values in `[-1, 1]`). The summands
are independent across qubits, with mean sum `>= 0.028 K` (Lemma 5.2). Hoeffding gives
`Pr[ R(phi_near) <= R(phi_far) ] <= exp( -2 (0.028 K)^2 / (K * 4^2) )
   = exp( -9.8e-5 * K )`. Union over the `<= G = 4` far grid points,
`Pr[ some far point beats phi_near ] <= 4 exp(-9.8e-5 K)`. Choosing
`C5 = 1.2e5` makes `4 exp(-9.8e-5 C5 n) <= 1/(12(n+3))` for all `n >= 1` (at `n = 1`,
`4 exp(-11.76) = 3.1e-5 <= 1/48`; the exponent grows linearly in `n`). When no far point beats
`phi_near`, the maximiser is within `w/G` of `theta` (the nearest point is within `w/8`
and is not beaten, and every point beyond `w/G` is beaten). QED

**Lemma 5.4 (recovery).** With `K = C5 n` (so also `K >= 400 n`), conditioned on the
sieve stocking event of Lemma 4.1, MLS outputs `s` with probability at least
`1 - 1/24 - 1/12 - 1/512`.

*Proof.* Stage 0 produces, with probability `>= 1 - 1/24` (Lemma 5.2b), an interval of
width `1/4` containing `theta`. Thereafter each correct stage keeps `theta` in the
interval and halves the width, so after `t` further stages the width is `<= 2^{-t-2}`;
since `N <= 2^n`, `t = n` gives width `<= 2^{-n-2} <= 8/N`, so the loop stops within `n`
stages. Union-bounding Lemma 5.3 over the `<= n` stages: the probability some stage is
incorrect is `<= n/(12(n+3)) <= 1/12`. On the event that stage 0 and all stages are
correct, `theta = s/N in [lo,hi)` at loop exit, hence `s in C`. In disambiguation the true
`t = s` passes all `12` tests with probability `1` (controlled-subtract `s` sends the `|1>`
branch offset `(x+s)` to `x`, so the which-branch qubit becomes `|+>`, which measures `+`
in the `X` basis with certainty), while any fixed `t != s` passes all `12` tests with
probability `2^{-12}`; union over the `<= 8` wrong candidates in `C`, the probability any
wrong candidate passes all its tests is `<= 8 * 2^{-12} = 2^{-9} < 1/512`. Thus with
probability `>= 1 - 1/24 - 1/12 - 1/512` the only all-pass candidate is `s`, which is
output. QED

The decoder consumes `(n+1) K = O(n^2)` source copies for stage 0 and the `<= n` later
stages, plus `12 |C| <= 108 = O(1)` for disambiguation, `O(n^2)` in total.

## 6. Full-secret success probability on every branch

Error budget:
- Lemma 4.1 (stocking) fails with probability `<= 1/12`.
- Lemma 5.4 (recovery given stocking: stage 0, all later decoder stages, and
  disambiguation correct) fails with probability `<= 1/24 + 1/12 + 1/512`.
- Lemma 2.1 approximation: the total number of labelled copies is
  `P_0 + (n+1) K + O(1) <= 2^{2 sqrt 2 sqrt n + 30}` for all `n >= 1` (using
  `P_0 = c0 K 2^{r + 2n/r}` with the explicit `c0 = 2^{11}`, `K = C5 n <= 2^{17} n`, and
  `r + 2n/r <= 2 sqrt 2 sqrt n + 2`; `2^{30}` absorbs `c0 K` and the polynomial factors
  for every `n`). With `delta = 2^{-(6n+40)}` the total trace-distance perturbation of the
  whole computation (per-copy `<= delta`, additive by data processing, Lemma 2.1) is
  `<= delta * 2^{2 sqrt 2 sqrt n + 30} = 2^{-6n - 10 + 2 sqrt 2 sqrt n} <= 2^{-n}` for all
  `n >= 1` (since `5n + 10 >= 2 sqrt 2 sqrt n` there), changing every event probability by
  `<= 2^{-n} <= 1/16` for `n >= 4`.

Hence MLS outputs the correct `s` with probability at least
`1 - 1/12 - (1/24 + 1/12 + 1/512) - 1/16 = 1 - 0.0833 - 0.0417 - 0.0833 - 0.00195 - 0.0625
= 0.7272 > 2/3` for every `n >= 4`. The finitely many lengths `n < 4` (`N <= 15`) are handled by the
repository's exhaustive baseline (`O(N n^4)` work, absolute-size finite table), which
recovers `s` with probability `> 3/4`; folding this finite prefix into the absolute
constants leaves every asymptotic envelope of Section 0 unchanged. The guarantee is
unconditional in `s`: the only randomness is the internal QFT-measurement, keep-coin,
and decoder-measurement outcomes.

Every resource count below is a deterministic function of `N` (fixed schedule and
caps), so each bound holds identically on every execution branch; the probabilistic
statements concern only output correctness. An explicit restart/cutoff argument is
unnecessary because the algorithm already runs a fixed number of fixed-size steps.

## 7. Joint resource analysis and growth indices

Let `P_0 = O(n 2^{2 sqrt 2 sqrt n})` (Lemma 4.1 with `K = C5 n`), `D = O(sqrt n)`,
`G = 4`.

**Samples `Q`.** The sieve consumes `P_0` copies; the decoder consumes
`(n+2)K = O(n^2)`. Every discarded or failed combination output is built from copies
already counted in `P_0` (each source copy is labelled once, then only combined, never
re-acquired). So `Q = P_0 + O(n^2) = O(n 2^{2 sqrt 2 sqrt n}) = O(2^{3 sqrt n} n^2)`.
`log2 Q = 2 sqrt 2 sqrt n + O(log n)`, so `g = 1/2`. Envelope `2^{3 sqrt n} n^2`.

**Time `T`.** (a) Labelling: `P_0` copies times `O(n^6)` AQFT gates, each paying the
address charge `ceil(log2(M+2))` with `M = O(P_0 n)` allocated bits+qubits, i.e.
`O(sqrt n)` per gate: `P_0 O(n^{6.5})`. (b) Sieve: `O(P_0)` combinations each `O(n)`
Clifford plus `O(sqrt n)` address charge, and per-level bucketing by a radix sort on
`r`-bit keys, `O(P_0 n^{1.5})` total. (c) Decoding: `(n+2)K = O(n^2)` single-qubit
measurements and `O(G)` scores, each summing `K = O(n)` cosines to `O(n)` bits,
`O(n^2 * n * n^2) = O(n^5)`. Total `T = O(P_0 n^{6.5}) = O(2^{3 sqrt n} n^8)`,
`g = 1/2`. Envelope `2^{3 sqrt n} n^8`.

**Classical space `S_C`.** The controller stores the current stock of labels (`<= P_0`
signed `n`-bit integers), their bucket indices, decoder scalars, and a uniform
`O(n^2)`-bit circuit generator: `O(P_0 n) = O(2^{3 sqrt n} n^2)` bits, `g = 1/2`.
Envelope `2^{3 sqrt n} n^2`.

**Quantum space `S_Q`.** Peak simultaneously live qubits occur at the sieve's start,
up to `P_0` phase qubits plus `O(n)` ancillas: `S_Q = O(P_0) = O(2^{3 sqrt n})` qubits,
`g = 1/2`. Envelope `2^{3 sqrt n}`.

All four indices equal `1/2`; only `T` scores, giving `[1/2]`. The structured envelopes
in `submission.json` are, per resource, `2^{3 n^{1/2}} n^{r}` with `r in {8,2,0,2}`, no
inner log factors; each has exact growth index `1/2`. The inner coefficient `3` is a
proved valid constant (`2 sqrt 2 < 3`), not a guess for an unknown constant: Lemma 4.1
proves `P_0 = O(2^{2 sqrt 2 sqrt n} n)`, and `2^{2 sqrt 2 sqrt n} n <= 2^{3 sqrt n}` for
all `n >= n_0`, the finitely many smaller `n` absorbed into the (positive) outer
constant `C` that big-O canonicalises to `1`.

## 8. Fractional error tolerance

MLS is proved under the clean-input promise: every acquired copy is an independent
ideal coset state `|psi_{x,s}>`. Under it, Sections 2–6 give full-secret recovery with
probability `>= 0.727 > 2/3` jointly with the four envelopes of Section 7. Hence the
proved guaranteed malformed-sample fraction is `epsilon(n) = 0`: the fifth claim is the
clean-input guarantee and promises nothing for malformed copies. Error model: the only
admissible input is the clean promise above (no corrupted, entangled, adversarial or
dependent copies are within scope). With `epsilon(n) = 0`, the implied count
`floor(epsilon(n) Q) = 0`. This states exactly what is proved; it does not assert that
positive tolerance is impossible.

## 9. Reproducible simulation evidence (not part of the proof)

The label dynamics are classically simulable: by Lemma 3.1 every combination outcome is
`s`-independent (each sign has probability exactly `1/2`), so the sieve is a classical
random process on integer labels, and only the final single-qubit measurements depend
on `s` (through the Section-2 Bernoulli biases). An exact classical simulation of MLS —
uniform-integer labelling, the Section-4 schedule, and the Section-5 single-shot `X/Y`
decoder with the `+sin` scoring of Lemma 5.1 — recovered the entire secret `s` on every
trial for randomly chosen `s` and for `N` in `{1023, 1025, 4097, 16381, 65533, ...}`
(odd, even, prime-adjacent and near-`2^n` moduli), using `Theta(n)` single-shot
measurements per stage. Reducing the sieve population below the Lemma 4.1 threshold
reproduced the predicted stocking failures. This exercises the design and its constants;
it is evidence, not a substitute for the proof.

## 10. Provenance and relation to prior work

The subexponential idea — turn coset states into phase states and combine them to steer
labels — is Kuperberg's (G. Kuperberg, *A subexponential-time quantum algorithm for the
dihedral hidden subgroup problem*, SIAM J. Comput. 35 (2005) 170–188; and *Another
subexponential-time quantum algorithm for the dihedral hidden subgroup problem*, TQC
2013, arXiv:1112.3333). The step of Lemma 3.1 is the standard dihedral sieve combination.
**MLS differs** by keeping labels *classical and measured* rather than in coherent phase
vectors: this costs `2^{O(sqrt n)}` qubits instead of `O(n)`, but makes recovery a
product-state measurement whose success proof is a single Hoeffding bound (Section 5)
with no coherent independence argument, and it recovers `s` for every `N` by direct
interval halving on `theta = s/N`, with no CRT split. The only external fact used is the
standard Kuperberg-sieve band-yield estimate `Omega(2^{-r})` per pair (Section 4, part
(ii)), proved here explicitly for the first collimation and confirmed numerically in
Section 9; all other arguments — the Clifford combination, the product-state decoder and
its Hoeffding analysis, the general-`N` recovery, and the resource accounting — are
self-contained. This submission is an independently written `2^{O(sqrt n)}` result and
reuses no other participant's submission.
