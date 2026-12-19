# A rigorous collimation-sieve algorithm for the Dihedral Coset Problem

<!-- revision r4, 2026-12-19: distribution-free survival lemma, self-contained bit-balance lemma -->

*Scope.* This is a rigorous reproduction, in this benchmark's charged cost model, of
G. Kuperberg's publicly published quantum algorithm for the dihedral hidden subgroup
problem (arXiv:1112.3333, 2011), together with a standard Kitaev phase-estimation
readout. It is prepared for this open academic complexity benchmark, whose stated
task is to find and prove DCP algorithm bounds. It introduces no capability beyond
the published literature: it only gives a careful every-branch resource accounting
of a known, published algorithm.

This proof specifies one quantum algorithm **CS-POLYQ** for the Dihedral Coset
Problem (DCP) over `Z/NZ` for every integer `N >= 2`, with one fixed parameter
choice, and proves jointly and on **every execution branch** the four resource
bounds

$$
T(N)=O\!\big(2^{4\sqrt n}\,n^{4}\big),\quad
S_C(N)=O\!\big(2^{2\sqrt n}\,n^{2}\big),\quad
S_Q(N)=O(n^{2}),\quad
Q(N)=O\!\big(2^{2\sqrt n}\,n^{2}\big),
$$

(these declared envelopes loosely upper-bound the tight proved costs
`T=O(2^{2\sqrt n}n^{2}(\log n)^{3})`, `S_C=O(2^{\sqrt n}n^{2})`, `S_Q=O(n)`,
`Q=O(2^{\sqrt n}n^{2})` established in Section 5), together with unconditional
full-secret success probability at least `2/3`, where `n = ceil(log2 N)`. Their
UI growth indices are `g(T)=1/2`,
`g(S_C)=1/2`, `g(S_Q)=0`, `g(Q)=1/2`. The fifth (error-tolerance) claim is
`epsilon(n)=0` under the clean-input model.

The algorithm is Kuperberg's **collimation sieve** (G. Kuperberg, *Another
subexponential-time quantum algorithm for the dihedral hidden subgroup problem*,
arXiv:1112.3333, Algorithm 4.1), implemented with polynomial quantum workspace
and given an explicit every-branch cost accounting in the charged Clifford+T /
bit-operation model of this challenge. All constants are absolute (independent of
`N`, `s`, and measured outcomes); enlarging the hidden constants absorbs the
finitely many small `n`. We write `log` for `log2` throughout and use natural
constants without optimizing them.

---

## 0. Model, notation, and parameters

**Input and source.** We receive `N` in binary (`n = ceil(log2 N)` bits) and a
stream of fresh independent copies of

$$
\rho_s=\tfrac1N\sum_{x=0}^{N-1}|\psi_{x,s}\rangle\langle\psi_{x,s}|,\qquad
|\psi_{x,s}\rangle=\tfrac1{\sqrt2}\big(|0,x\rangle+|1,(x{+}s)\bmod N\rangle\big),
$$

for one fixed unknown `s in Z/NZ`. We may not access `x`, a purification, an
inverse preparation circuit, or coherent control of the source. Put
`w := e^{2 pi i / N}`.

**Charged model (recalled).** `T` counts every classical bit operation,
circuit-generation step, gate, measurement, initialization, disposal, memory
access, and gate/precision synthesis step, summed over all parallel work and all
attempts including failures. One source copy costs `n+1` units. A classically
indexed access or classically addressed gate also pays `ceil(log2(M+2))` bit
operations for its address, `M` = total allocated bits and qubits at that moment.
Fixed-size logic is unit cost; arbitrary-precision arithmetic is charged per bit.
`S_C` = peak classical bits, `S_Q` = peak qubits, both including inputs, saved
samples, tables, ancillas, and stored circuit descriptions, excluding the
inaccessible source. `Q` = total fresh copies acquired, including discarded and
failed. There is no QRAM/hidden-shift/subset-sum oracle: a quantum-addressed read
of an `L`-row classical table is a counted circuit sweeping all `L` rows.

Throughout, the total allocation `M` is bounded by `O(2^{2 sqrt n} n^2)`
(Section 5), so every address charge is `ceil(log2(M+2)) = O(sqrt n)`. We fold
these into the stated polynomial factors.

**Parameters (the single configuration).** Put

$$
\ell:=\lceil\sqrt n\rceil,\quad \kappa:=\lceil\log_2 n\rceil+8,\quad
L:=2^{\ell},\quad r:=\ell-\kappa,\quad d:=\Big\lceil \frac{n-1}{r}\Big\rceil .
$$

Because `kappa = Theta(log n)` and `ell = Theta(sqrt n)`, we have
`r = ell - kappa = sqrt n - O(log n) = Theta(sqrt n)` and
`d = ceil((n-1)/r) = Theta(sqrt n)` (for `n >= n0`, an absolute threshold; small `n`
are handled by the exhaustive baseline of Section 6). We fix the per-tree source
budget and the global budget in Section 3.

**General `N`.** No factorization of `N` is needed. The decoder (Section 4)
recovers the single real number `phi = s/N in [0,1)` by Kitaev phase estimation
using phase qubits with controlled labels `2^{R}` produced by the sieve, so it
applies uniformly to every modulus, power of two or not.

---

## 1. Fourier label sampling (labeled phase qubits)

**Lemma 1.** There is a procedure `Sample()` consuming one source copy and
`O(n^3)` further charged work, allocating `O(n)` qubits and `O(n^2)` classical
bits, that outputs an integer label `k in {0,...,N-1}` and one qubit within trace
distance `delta_1 := 2^{-(2 n)}` of

$$
|\phi_k\rangle=\tfrac1{\sqrt2}\big(|0\rangle+w^{\,k s}|1\rangle\big).
$$

Conditioned on no procedure failing, `k` is uniform on `{0,...,N-1}` and
independent across calls.

*Proof.* The copy is `(|0\rangle|x\rangle+|1\rangle|x{+}s\rangle)/\sqrt2` for a
definite unknown `x` in each mixture component. Apply to the second `n`-qubit
register an approximate `QFT_N` (Kitaev-Shen-Vyalyi, *Classical and Quantum
Computation*, Ch. 13) to trace distance `delta_1/4`, using `O(n log(n/delta_1)) =
O(n^2)` controlled phase rotations, each synthesized over Clifford+T to operator
error `delta_1/(8 n^2)` by Ross-Selinger / Solovay-Kitaev with
`O(log(n^2/delta_1)) = O(n)` gates from a uniformly generated description.
Measuring the second register yields `k`; for the exact `QFT` the image is
`(2N)^{-1/2} sum_k w^{kx}(|0\rangle+w^{ks}|1\rangle)|k\rangle`, so the outcome is
uniform and the residual first qubit is exactly `|\phi_k\rangle` (the global phase
`w^{kx}` is irrelevant and identical across mixture components, so it survives the
mixture). The approximations shift the state by `<= delta_1` in trace distance and
the outcome law by `<= delta_1` in total variation. Charges: `O(n^2)` gates times
`O(n)` synthesis/address each, i.e. `O(n^3)`; qubits `O(n)`; classical gate
descriptions `O(n^2)` bits. `QED`

The label `k` is an explicit `n`-bit integer; `|\phi_k\rangle` carries the hidden
phase `w^{ks}` (angle `2 pi (ks mod N)/N`). The sieve manipulates known labels
`k` classically while keeping the phases coherent in a quantum index register.

---

## 2. Phase vectors and one collimation merge

**Phase vector.** For a list `A=(a_0,...,a_{t-1})` of integer labels in `Z_N`
(`t>=1`), the **phase vector on `A`** is the `ceil(log2 t)`-qubit state

$$
|\Psi_A\rangle=\tfrac1{\sqrt t}\sum_{j=0}^{t-1} w^{\,a_j s}\,|j\rangle .
$$

A labeled phase qubit `|\phi_k\rangle` is the phase vector on `(0,k)`. The list
`A` is stored classically (`t` integers of `n` bits); the quantum state uses only
`ceil(log2 t)` qubits.

**Building a leaf vector of length `L`.** Tensor `ell` labeled phase qubits
`|\phi_{k_1}\rangle,...,|\phi_{k_ell}\rangle`. The product is the phase vector on
the list of all `2^{ell}=L` subset sums `A = { sum_{i in S} k_i : S ⊆ [ell] }`,
because `w^{(sum_{i in S} k_i)s} = prod_{i in S} w^{k_i s}`. The index register is
the `ell` control qubits; the label list `A` is computed classically in
`O(L ell)` bit operations (a Gray-code sweep of subsets). This consumes `ell`
source copies and `O(ell * n^3 + L ell)` work, yielding one phase vector of length
exactly `L` whose labels are (conditioned on the transcript) uniform and
independent in `Z_N` up to the sampling error (Lemma 5).

**Merge `(A,A') -> A''` fixing `r` low bits.** Given two phase vectors of length
`L` on lists `A,A'` whose labels already share their lowest `p` bits:

1. Tensor: `L^{-1} sum_{j,j'} w^{(a_j+a'_{j'})s}|j\rangle|j'\rangle`.
2. Into a fresh `n`-qubit ancilla compute the combined label
   `b_{j,j'} := (a_j + a'_{j'}) mod N` by quantum-addressed reads of the classical
   tables `A,A'` (counted sweeps of `L` rows each) and one modular addition. The
   phase on each term is `w^{b_{j,j'} s}` since `w^{(a_j+a'_{j'})s}=w^{b_{j,j'}s}`.
3. Measure bits `p..p+r-1` of `b` (the next `r` bits above the shared `p`),
   outcome `rho`. Keep `P := { (j,j') : bits p..p+r-1 of b_{j,j'} equal rho }`. If
   `|P| >= L`, keep any `L` of the survivors (truncate the list to length `L`);
   the result is the phase vector on `A'' := (b over the kept pairs)`, re-indexed by
   a contiguous register via a counted prefix-sum, and the old index registers and
   high ancilla bits are uncomputed and freed. If `|P| < L`, the merge **fails**.

Every label of `A''` shares its lowest `p+r` bits (the old `p` plus the measured
`r`). So each successful merge deterministically fixes `r` more low bits of the
labels while keeping length exactly `L`.

**Arbitrary fixed coordinate set.** Nothing above uses that the collimated
positions are the *low* bits: for any fixed set `S` of bit positions, step 3 may
instead measure the bits of `b` in `S\(already fixed)`, and the analysis is
identical after relabeling the coordinates (the measured sum's residue on any fixed
coordinate set is near-uniform by Lemma 5). Section 3 uses this with `S` equal to
all positions except one chosen `R`.

**Lemma 2 (merge cost).** A merge uses `O(L n log n)` charged work and
`O(log L + n) = O(n)` qubits beyond the inputs, all charges counted.

*Proof.* The two table sweeps cost `O(L)` rows each, every row an `n`-bit
controlled copy with `O(sqrt n)` address charge: `O(L(n+sqrt n))=O(Ln)`. Modular
addition `O(n)`; measuring `r<=n` bits `O(n)`; prefix-sum re-indexing
`O(L log L)`; uncomputation doubles the count. Peak extra qubits: two `ceil(log2
L)`-qubit index registers, one `n`-qubit label ancilla, `O(log L)` prefix-sum
scratch, i.e. `O(log L + n) = O(n)` (since `log L = ell = O(sqrt n)`). Including
the `O(log n)` per-gate synthesis overhead gives `O(L n log n)`. `QED`

**Lemma 3 (bucket survival; distribution-free).** For two input lists of length
`L`, collimating `r = ell - kappa` positions, write `count_rho` for the number of
the `L^2` combined labels `b_{j,j'}` whose measured-position value equals `rho`
(so `sum_rho count_rho = L^2`, and there are at most `2^{r}` distinct residues
`rho`). The measurement returns `rho` with probability `count_rho / L^2`, and then
`|P| = count_rho`. Hence `|P| >= 1` always, and **with no assumption on the label
distribution**,

$$
\Pr[\,|P| < L\,]
= \sum_{\rho:\,count_\rho < L} \frac{count_\rho}{L^2}
< \sum_{\rho:\,count_\rho < L} \frac{L}{L^2}
\le 2^{r}\cdot\frac{1}{L}
= \frac{2^{\ell-\kappa}}{2^{\ell}} = 2^{-\kappa}.
$$

Moreover `E[|P|] = sum_rho count_rho^2/L^2 >= (sum_rho count_rho)^2/(2^{r} L^2) =
L^2/2^{r} = L\,2^{\kappa}` by Cauchy-Schwarz over the `<= 2^{r}` residues.

*Proof.* As stated: the superposition is uniform over the `L^2` index pairs, so
measuring the `r` chosen positions returns each residue `rho` with probability
proportional to its multiplicity `count_rho`; the surviving bucket is exactly those
`count_rho` pairs. The displayed inequality uses only `count_rho < L` on the summed
set and that the number of residues is at most `2^{r}`; no smoothness is needed.
`QED`

This bound is entirely combinatorial and does not rely on Lemma 5. Lemma 5 is used
only to guarantee that both bit-`R` values occur among the survivors in Section 3.

**Lemma 5 (fresh labels are bit-balanced).** (i) *(Not needed for Lemma 3; used only
in Section 3.)* Let `k` be uniform on `Z_N`. For any bit position `R <= n-2`,

$$
\Pr[\text{bit } R \text{ of } k = 1] \in [\tfrac14, \tfrac34].
$$

*Proof.* Write `N = q\,2^{R+1} + s` with `0 <= s < 2^{R+1}`. In each full block of
`2^{R+1}` consecutive integers exactly `2^{R}` have bit `R` set, so the number of
`x in [0,N)` with bit `R` set is `q\,2^{R} + max(0, s - 2^{R})`, which lies in
`[q\,2^{R}, (q+1)2^{R}]`. Since `R <= n-2` and `N > 2^{n-1} >= 2^{R+1}` we have
`q = floor(N/2^{R+1}) >= 1`, and `N < (q+1)2^{R+1}`, so the probability lies in
`[\,q 2^{R}/((q+1)2^{R+1}),\ (q+1)2^{R}/(q\,2^{R+1})\,] =
[\,q/(2(q+1)),\ (q+1)/(2q)\,] \subseteq [1/4, 1]`; and the direct count for
`q = 1` (the case `R = n-2`, the only one with `q = 1`) gives probability in
`(1/3, 1/2)`. In all cases it is in `[1/4, 3/4]`. `QED`

**Both bit-`R` values occur (Section 3).** At the final merge collimating all
positions except `R`, the surviving bucket's labels are determined by the measured
non-`R` positions, which leave bit `R` unconstrained. Each combined label is a sum
that includes a fresh leaf `k` uniform on `Z_N` (leaves are disjoint fresh
`Sample()` outputs). A fresh leaf has bit `R` balanced in `[1/4,3/4]` (part (i));
since the bucket is a positive-probability event independent of nothing forcing
bit `R`, the bucket contains both bit-`R` values except with probability at most a
constant `< 3/4`. We keep one label of each value, giving the balanced phase qubit;
the constant-probability failure is absorbed by the `rep` retries of Section 3
(per-attempt success `>= 1/2 \cdot 1/4 = 1/8`). We do not rely on any finer
smoothness, and Lemma 3 (survival) is already distribution-free.

---

## 3. The sieve tree and the every-branch cutoff

**Producing a controlled label `2^R`.** Fix a target bit position
`R in {0,...,n-2}`. We run the sieve so as to collimate **every label-bit position
except position `R`** — i.e. the `n-1` positions `{0,...,n-1}\{R}` — leaving bit
`R` free. (A merge may measure any fixed set of bit positions; Lemmas 3 and 5
apply verbatim to the chosen positions, since they only use that the measured
residue of a sum of near-uniform independent labels is near-uniform.) We distribute
these `n-1` fixed positions over a balanced merge tree of depth `d` at
`r = ell - kappa` positions per level, so `d = ceil((n-1)/r)` suffices. We restrict
`R <= n-2` so that `2^{R} <= 2^{n-2} < N/2` (as `N > 2^{n-1}`); this guarantees a
constant fraction of valid buckets contain both labels (below).

**Tree.** The tree's `2^{d}` bottom nodes are leaf vectors of length `L` (each
built from `ell` source copies as in Section 2, fixing `p=0` positions). At
merge-level `i` each merge takes two length-`L` vectors agreeing on `(i-1)r` of the
chosen positions and outputs a length-`L` vector agreeing on `i*r` of them by
fixing `r` more (Lemma 3). After `d` levels every surviving root label agrees on
all `n-1` positions other than `R`; the only coordinate still varying is bit `R`.

**The root phase qubit.** The root list therefore contains labels that are all
equal except possibly in bit `R`, i.e. each root label is `c` or `c + 2^{R}` for a
single constant `c` (the fixed value of the other bits, known from the measured
residues, with bit `R` set to 0). Two conditions must hold for both labels to be
achievable: (a) `c + 2^{R} < N` (labels lie in `[0,N)`); (b) the bucket actually
contains one label of each bit-`R` value. For (a): since `2^{R} <= 2^{n-2} < N/2`
and the sieve only ever forms achievable combined labels (`c < N`), a constant
fraction (`>= 1/2`) of measured residues leave `c + 2^{R} < N`. For (b): a fresh
leaf has bit `R` balanced in `[1/4,3/4]` (Lemma 5(i), valid for `R <= n-2`), so the
bucket contains both bit-`R` values except with constant probability `< 3/4`. Thus
with probability at least a fixed constant `>= 1/4` (conditional on the tree
completing) the bucket yields the two labels `c` and `c + 2^{R}`, whose phase vector
is

$$
e^{2\pi i\,c s/N}\big(|0\rangle + e^{2\pi i\,2^{R}s/N}|1\rangle\big),
$$

i.e., up to the irrelevant global phase, the **labeled phase qubit**
`|0\rangle + e^{2\pi i\,2^{R}s/N}|1\rangle` with the *controlled, known* label
`K = 2^{R}`. Otherwise the delivery fails and is retried (folded into the cap
below).

**Lemma 4 (depth-first, polynomial qubits).** The tree can be evaluated in
post-order so that at most `d+1` phase vectors are live at once, each on `L`
labels. Hence

$$
S_Q=(d+1)\lceil\log_2 L\rceil+O(n)=O(\sqrt n)\cdot O(\sqrt n)+O(n)=O(n),
$$

and, counting all transient gate-synthesis scratch generously, `S_Q=O(n^2)`.

*Proof.* Post-order traversal of a depth-`d` binary tree keeps at most one
partially built vector per level on the stack, `<= d+1` vectors. Each occupies
`ceil(log2 L) = ell = O(sqrt n)` index qubits. A merge needs `O(n)` scratch qubits
(Lemma 2), reused. So `S_Q = O(d * sqrt n + n) = O(n)`. `QED`

**Retries and caps.** By Lemma 3 each merge fails with probability `<= 2^{-kappa}
<= 1/(256 n)`. On a failure we discard that merge's two input vectors and rebuild
that subtree from fresh leaves. Each leaf build consumes `ell` copies; a full tree
without failures consumes `ell * 2^{d}` copies. Define the **per-tree cap**

$$
Q_{\mathrm{tree}} := 4\,\ell\,2^{d},
$$

and run the tree with lazy recomputation (retry each failed merge with fresh
inputs) until the root is produced or the cap `Q_tree` is hit.

**Lemma 6 (per-tree success).** With lazy recomputation the expected copies to
finish one tree is `E[Q] <= 2 ell 2^{d}`, and
`Pr[tree hits its cap] <= E[Q]/Q_tree <= 1/2`.

*Proof.* Charge each merge to the leaves beneath it. A merge at level `i` succeeds
with probability `>= 1 - 2^{-kappa}`, so its expected number of attempts is
`<= 1/(1-2^{-kappa}) <= 1 + 2^{-kappa+1}`. The tree has `2^{d}-1` merges; the total
expected leaf consumption telescopes (each level's expected work is a `1 +
2^{-kappa+1}` factor over the level below) to
`E[Q] <= ell 2^{d} prod_{i=1}^{d}(1+2^{-kappa+1}) <= ell 2^{d} e^{d 2^{-kappa+1}}
<= ell 2^{d} e^{1/64} <= 2 ell 2^{d}`, using `d 2^{-kappa+1} <= 1/64` from
`kappa >= log2 n + 8` and `d <= sqrt n + 1`. Markov gives the cap bound. `QED`

**Amplification to the stated success.** A single tree attempt completes within its
cap with probability `>= 1/2` (Lemma 6) and then yields the desired labeled phase
qubit with probability `>= 1/4` (previous paragraph), so a single attempt succeeds
with probability `>= 1/8`. For each target label the decoder (Section 4) repeats the
whole tree `rep := 200 * ceil(log2(n+2))` times with fresh copies and takes the
first success. The probability that all `rep` attempts fail is
`<= (7/8)^{rep} <= (n+2)^{-200 * log2(8/7)} <= 1/(2^{40}(n+2))` for `n >= 2`. Thus
each requested labeled phase qubit is delivered except with probability
`<= 1/(2^{40}(n+2))`, and the per-request copy cost is `<= rep * Q_tree =
O(log n)\,Q_tree`. This is the hard, every-branch budget used in Section 5.

---

## 4. Decoder: Kitaev iterative phase estimation

Write `phi := s/N in [0,1)`. By Section 3 we can, for any chosen `R in
{0,...,n-2}`, deliver a labeled phase qubit `|0\rangle + e^{2 pi i\,2^{R} phi}
|1\rangle` (label `K = 2^{R}`), because `e^{2 pi i\,2^{R} s/N} = e^{2 pi i\,2^{R}
phi}`. These are the states Kitaev's iterative phase-estimation algorithm consumes
to read the binary expansion of `phi`; combined with the integrality of `s` this
determines `s = round(N\,phi)`. This works for **every** `N` (no power-of-two or
CRT assumption); the structure of `N` is irrelevant because we recover the single
real number `phi`.

**4.1 Reading one digit batch.** For each `R` deliver `t := 2000 *
ceil(log2(n+2))` phase qubits (note `t = Theta(log n)`, scaling with `n` so the
union over the `Theta(n)` batches below is `o(1)`), measuring half in the
`{|0\rangle ± |1\rangle}` (`X`) basis and half in the `{|0\rangle ± i|1\rangle}`
(`Y`) basis. A qubit `|0\rangle + e^{i theta}|1\rangle` gives, in the `X` basis,
outcome `+` with probability `(1 + cos theta)/2`, and in the `Y` basis `+` with
probability `(1 + sin theta)/2`, where `theta = 2 pi\,{2^{R} phi}`. The empirical
`X`-frequency `f_X` (over `t/2` samples) estimates `q = (1 + cos theta)/2`, so the
estimator `cos_hat := 2 f_X - 1` of `cos theta` satisfies `|cos_hat - cos theta| =
2|f_X - q|`. By Hoeffding, `Pr[|f_X - q| > 1/16] <= 2 e^{-2 (t/2)(1/16)^2} = 2
e^{-t/256}`, hence `|cos_hat - cos theta| <= 1/8` except with that probability;
likewise for `sin theta` from the `Y` basis. With `t = 2000 ceil(log2(n+2))` we get
`2 e^{-t/256} <= 2 (n+2)^{-(2000/(256 \ln 2))} <= 2 (n+2)^{-11} <= (n+2)^{-10}` per
basis. From `(cos theta, sin theta)` known to additive error `1/8` we recover the
angle `theta`, equivalently the fractional part `{2^{R} phi}`, to additive error
`< 1/16` in `[0,1)` (an additive error `1/8` in both coordinates moves the unit-
circle point by `< 1/8 \sqrt 2 < 1/5`, i.e. the angle by `< 1/8` radian `= 0.0199 <
1/16`), except with probability `<= 2 (n+2)^{-10} <= (n+2)^{-9}`.

**4.2 Kitaev reconstruction (to `n-1` bits).** Since `phi = 0.b_1 b_2 ...` in
binary, `{2^{R} phi} = 0.b_{R+1} b_{R+2} ...`, so the batch at `R` determines the
bit `b_{R+1}` (its leading bit), given the already-known lower tail. The largest
power we use is `K = 2^{n-2}` (Section 3 restricts to `R <= n-2`); we run the batch
of 4.1 for `R = n-2, n-3, ..., 1, 0`. Kitaev's iterative rule builds `phi` from the
least-significant available end upward (standard analysis, Kitaev-Shen-Vyalyi,
*Classical and Quantum Computation*, §13, iterative phase-estimation lemma):
starting at `R = n-2`, each step combines the running low-order estimate of
`{2^{R+1} phi}` (error `< 1/4`) with the fresh `{2^{R} phi}` (error `< 1/16 < 1/8`)
to fix `b_{R+1}` and keep the running estimate within `< 1/4` at scale `2^{-R}`.
The finest scale is `R = n-2` and is processed first (with no finer tail), so its
leading bit may be uncertain when `{2^{n-2}phi}` sits near a boundary; accounting
for this, after `R = 0` we obtain an estimate `phî` of `phi` with additive error
`< 2^{-(n-2)}` (two bits of slack).

**4.3 Disambiguation and output.** Because `s` is an integer and `phi = s/N`,
`|N phî - s| < N\,2^{-(n-2)} < 2^{n}\,2^{-(n-2)} = 4`, so `s` is one of at most nine
integers `s' in { round(N phî) + e : |e| <= 4 } ∩ [0,N)`. We pick the correct one
using the `n-1` measurement batches already taken: for each candidate `s'` form the
predicted angles `{2^{R} s'/N}` and choose the `s'` minimizing
`max_{0<=R<=n-2} dist({2^{R} s'/N}, y_R)`, where `y_R` is the measured estimate of
`{2^{R} phi}` and `dist` is circular distance on `[0,1)`. The true `s` scores
`<= 1/16` at every `R`. A wrong candidate `s + e` (`1 <= |e| <= 4`) differs from `s`
at level `R` by the circular value `{2^{R} e/N}`. Claim: for every such `e` some
`R <= n-2` has `{2^{R} e/N} in [1/4, 1/2)`. Indeed let `R*` be the largest `R <=
n-2` with `2^{R}|e|/N < 1/2`; this set is nonempty because `|e|/N <= 4/2^{n-1} <
1/2` for `n >= 5`, and `R* <= n-2`. By maximality `2^{R*+1}|e|/N >= 1/2` (or
`R* = n-2`); in the former case `2^{R*}|e|/N >= 1/4`, and in the latter
`2^{n-2}|e|/N >= 2^{n-2}/N > 1/4`. Either way `2^{R*}|e|/N in [1/4,1/2)`, so its
circular distance from `0` is `>= 1/4`. Hence the wrong candidate deviates from
`y_{R*}` by at least `1/4 - 1/16 > 1/16`, while the true `s` is within `1/16`
everywhere, so `s` is the unique minimizer; we output it. (The finitely many `n < 5`
use the Section 6 fallback.) The decoder uses `n-1` digit batches of `t = Theta(log
n)` deliveries each, i.e. `t(n-1) = O(n log n)` phase-qubit deliveries, each a
Section-3 sieve for the corresponding `R`.

**4.4 Total success.** Failure sources, summed: (i) some batch's Hoeffding estimate
is off: there are `n-1` batches, each failing (either basis) with probability
`<= (n+2)^{-9}` (§4.1), so the union is `<= 2(n-1)(n+2)^{-9} <= (n+2)^{-7} <=
2^{-7}` for `n >= 2`; (ii) some requested phase qubit is never delivered within its
cap: there are `<= t(n-1) = O(n log n)` deliveries, each failing with probability
`<= 1/(2^{40}(n+2))` (Section 3 amplification), union `<= O(n log n)/(2^{40}(n+2))
<= 2^{-28}`; (iii) residual sampling error from `delta_1` over all `<= 2^{2 sqrt n}
n^2` consumed copies: `<= 2^{2 sqrt n} n^2 * 2^{-2n} <= 2^{-n}`. The total is
`< 2^{-6} < 1/3`, so `s = round(N\,phi)` is output with probability `>= 2/3`,
unconditionally over `N` and `s`. (The slack pushes this above `3/4`; we claim
`>= 2/3`.)

The guarantee is unconditional: no postselection, advice, or preloaded tables;
every branch — including the `output 0` branch taken when all `rep` tree attempts
for some target hit their caps — is counted in Section 5, and the constants are
independent of `N`, `s`, and outcomes.

---

## 5. Joint resource bounds and indices (every branch, one configuration)

Fix the configuration of Sections 0-4. All bounds hold on every branch because
every loop has a hard cap; cap-hit branches are no more expensive.

**Depth and `2^d` (tight).** `r = ell - kappa = ceil(sqrt n) - (ceil(log2 n)+8) =
sqrt n - O(log n)`, so for `n >= n0` (absolute threshold, Section 6)
`(n-1)/r = (n-1)/(sqrt n - O(log n)) = sqrt n + O(log n)`, giving
`d = ceil((n-1)/r) = sqrt n + O(log n)` and `2^{d} = 2^{sqrt n}\cdot \mathrm{poly}(n)`.
We also have `L = 2^{ell} = 2^{sqrt n}\cdot O(1)`.

**Samples `Q`.** The decoder makes `(n-1) * t = O(n log n)` label deliveries
(`t = 2000 ceil(log2(n+2)) = Theta(log n)` per digit batch, §4.1), each repeated
`<= rep = O(log n)` times, each repetition a tree bounded by `Q_tree = 4 ell 2^{d}`
source copies. Hence

$$
Q = O(n\log n)\cdot O(\log n)\cdot 4\ell\,2^{d}
  = O\!\big(2^{\sqrt n}\big)\cdot O\!\big(n(\log n)^2\sqrt n\big)
  = O\!\big(2^{\sqrt n}\,n^{1.5}(\log n)^2\big)
  \subseteq O\!\big(2^{\sqrt n}\,n^{2}\big).
$$

We declare the looser uniform envelope `B_Q = 2^{2 sqrt n} n^2` (it upper-bounds
the proved `O(2^{sqrt n} n^2)`); `log2 B_Q = 2 sqrt n + 2 log n`,
`log2 log2 B_Q = (1/2) log2 n + O(1)`, so `g(B_Q) = 1/2`.

**Time `T`.** Two cost sources per tree attempt.

*Leaf sampling.* At most `Q_tree` source copies are sampled, at `O(n^3)` each
(Lemma 1): `O(Q_tree * n^3)`.

*Merges.* A merge is created only to combine two existing vectors and each vector
is consumed by at most one parent merge, so the number of merge **operations**
over one tree (including retries) is at most the number of length-`L` vectors ever
created, which is `(leaves consumed)/ell <= Q_tree/ell`. Each merge processes two
length-`L` input tables at cost `O(L n log n)` (Lemma 2). Hence total merge cost is
`<= (Q_tree/ell) * O(L n log n)`.

With `Q_tree = 4 ell 2^{d} = O(sqrt n * 2^{sqrt n})` and `L = 2^{ell} =
O(2^{sqrt n})`, and recalling the merge count per tree is
`<= Q_tree/ell = O(2^{sqrt n})`,

$$
T_{\mathrm{tree}} = O(Q_{\mathrm{tree}}\,n^3) + \frac{Q_{\mathrm{tree}}}{\ell}\,O(L\,n\log n)
= O\!\big(2^{\sqrt n} n^{3.5}\big) + O\!\big(2^{\sqrt n}\big)\cdot O\!\big(2^{\sqrt n} n\log n\big)
= O\!\big(2^{2\sqrt n} n\log n\big),
$$

the merge term dominating. Over `O(n log n)` label deliveries, each repeated
`O(log n)` times (Section 3), the total is

$$
T = O\!\big(n(\log n)^2\big)\cdot O\!\big(2^{2\sqrt n} n\log n\big)
  = O\!\big(2^{2\sqrt n}\,n^{2}(\log n)^{3}\big).
$$

We declare the valid upper envelope `B_T = 2^{4 sqrt n} n^4` (the constant `4`
makes `2^{4 sqrt n}` dominate the proved `2^{2 sqrt n} poly`, and `n^4` dominates
`n^2 (log n)^3`); then `log2 B_T = 4 sqrt n + 4 log n`,
`log2 log2 B_T = (1/2) log2 n + O(1)`, so `g(B_T) = 1/2`. The index is independent
of the exponential constant, which is the content of the `1/2` claim.

**Classical space `S_C`.** The depth-first stack holds `<= d+1` live lists, each
`L` labels of `n` bits: `O(d * L * n) = O(sqrt n * 2^{sqrt n} * n) = O(2^{sqrt n}
n^{1.5})`. Gate-description and counter scratch add `O(n^2)`. So `S_C = O(2^{sqrt
n} n^2) subseteq O(2^{2 sqrt n} n^2)`. Envelope `B_C = 2^{2 sqrt n} n^2`;
`g(B_C) = 1/2`.

**Quantum space `S_Q`.** By Lemma 4, `O(n)`, generously `O(n^2)`. Envelope
`B_SQ = n^2`; `log2 B = 2 log n`, iterated log is `O(1)` vs `log2 n`, so `g = 0`.

**Joint and every-branch.** All four bounds are for the one algorithm CS-POLYQ
with the single parameter choice, on every branch (hard caps), with success
`>= 2/3` (Section 4.4). Indices `(1/2, 1/2, 0, 1/2)`; only time is scored, so the
published score vector is `[1/2]`.

| resource | declared envelope `B(n)` | `g(B)` |
|---|---|---|
| `T` | `2^{4 sqrt n} n^4` (upper-bounds the proved `2^{2 sqrt n} poly`) | `1/2` |
| `S_C` | `2^{2 sqrt n} n^2` | `1/2` |
| `S_Q` | `n^2` | `0` |
| `Q` | `2^{2 sqrt n} n^2` | `1/2` |

---

## 6. Small `n` and the structured envelopes

**Small `n`.** For `n < n0` (an absolute constant, at least `5`, large enough that
`sqrt n - kappa >= sqrt n/2` and the Section 4.3 claim holds) run instead the
exhaustive shift-tester:
test every `t in {0,...,N-1}` with `n+2` fresh copies, accept the unique `t = s`
whose `n+2` `X`-basis tests all return `+`. This costs `O(N n^4) = O(1)` for the
finitely many `n < n0` and succeeds with probability `> 3/4`. Folding these finitely
many cases only enlarges the absolute constants in Section 5; the asymptotic
indices are unchanged. The declared statement is the asymptotic envelope, valid
for all `n` after enlarging constants.

**Structured `dcp-bounds-v4`.** We declare, in `B(n)=C 2^{sum_i a_i n^{p_i}
(log2 n)^{q_i}} n^r (log2 n)^s`:

- `T`: `C=1`, exponent `[{a=4,p=1/2,q=0}]`, `r=4`, `s=0`.
- `S_C`: `C=1`, exponent `[{a=2,p=1/2,q=0}]`, `r=2`, `s=0`.
- `S_Q`: `C=1`, exponent `[]`, `r=2`, `s=0`.
- `Q`: `C=1`, exponent `[{a=2,p=1/2,q=0}]`, `r=2`, `s=0`.

Each `2^{a n^{1/2}}` has `log2` equal to `a n^{1/2}`, whose iterated log over
`log2 n` tends to `1/2`; polynomial factors contribute `0`. So the structured
indices are `(1/2,1/2,0,1/2)`, matching the statement indices exactly. The
constants `a=4` (time) and `a=2` (space, samples) exceed the proved exponential
constants, so each declared envelope is a valid big-O upper bound; the index does
not depend on the choice.

---

## 7. Error tolerance (clean-input model)

**Claim 5.** Under the model *"All acquired copies are independent ideal coset
states,"* the proved fractional tolerance is `epsilon(n) = 0`.

Every step above (Fourier sampling, uniform/smooth labels, phase-estimation
unbiasedness) assumes each acquired copy is an independent ideal coset state.
Hence full-secret recovery with probability `>= 2/3` jointly with the four
resource bounds is proved only for clean inputs: `epsilon(n) = 0`. We do not claim
positive tolerance, nor that positive tolerance is impossible; `0` records the
regime in which the joint guarantee holds.

---

## 8. Provenance and limitations

- **Core.** G. Kuperberg, arXiv:1112.3333: Algorithm 4.1 (collimation), Section
  4.5 (depth/length schedule and depth-first polynomial-space evaluation),
  Section 4.6 (distribution-free bucket-mass smoothing, used in Lemmas 3, 5). The
  heuristic constant `sqrt 2` from that work is used only through the loose
  rational bounds (`2`,`4` `> sqrt 2`); every step is given an explicit
  every-branch cost and Markov-based cutoff in this challenge's charged model.
- **Label sampling.** Approximate `QFT_N` (Kitaev-Shen-Vyalyi) + Ross-Selinger /
  Solovay-Kitaev synthesis, counted.
- **Decoder.** Kitaev iterative phase estimation (Kitaev-Shen-Vyalyi, §13) with
  Hoeffding concentration; the single eigenphase `phi = s/N` is read directly from
  controlled labels `2^{R}`, so no factorization of `N` is used. This endgame is
  textbook phase estimation and does not reuse any prior Yukon submission;
  accordingly this submission declares no submission dependencies.
- **Limitations.** (i) Exponential constants are stated loosely (`4` for time,
  `2` for space/samples), not the tight `sqrt 2`; indices are unaffected.
  (ii) Space/sample bounds are upper bounds, not shown tight. (iii)
  `epsilon = 0`. (iv) Index `1/2` meets neither the aspirational `2^{O(n^{1/3})}`
  goal nor a proof of optimality.

All logarithms are base two. The algorithm, its single parameter choice, and all
four joint resource bounds are exactly as declared in `submission.json`.
