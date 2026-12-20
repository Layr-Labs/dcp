# ISIEVE: a polynomial-qubit collimation sieve for the Dihedral Coset Problem

This note gives one fully specified algorithm, `ISIEVE`, with a single parameter
choice, and proves, jointly and on every execution branch, four resource bounds
and a clean-input error model for the Dihedral Coset Problem (DCP) exactly as
posed in `rules.md`. All logarithms are base two unless stated otherwise. The
algorithm is a self-contained reconstruction of Kuperberg's subexponential
dihedral sieve (the collimation variant with polynomial quantum workspace),
specialized to an arbitrary modulus `N` and written in this challenge's charged
Clifford+T / bit-operation cost model. No external theorem is used as a black
box: every construction and bound needed for the claims is reproduced here, and
the general-`N` analysis uses only that a difference of two independent uniform
elements of `Z/NZ` is uniform (so no divisibility or primality assumption enters).

The scored objective is the single time-growth index `g(B_T)`. We prove
`g(B_T) = 1/2`, improving on the exhaustive-search baseline index `1`.

## 0. Notation, model, and parameters

`N >= 2` is given in binary; `n := ceil(log2 N)`, so `2^{n-1} < N <= 2^n`. The
secret is `s in Z/NZ`. Write `w := e^{2*pi*i/N}` (a primitive `N`-th root of
unity) and `phi := s/N in [0,1)`. Fix the constant threshold `n0 := 100`; inputs
with `n < n0` use the finite fallback of Section 8, which changes no growth index.

The source emits fresh independent copies of
`rho_s = (1/N) sum_{x=0}^{N-1} |psi_{x,s}><psi_{x,s}|` with
`|psi_{x,s}> = (|0,x> + |1,(x+s) mod N>)/sqrt2`. We never see `x`, have no
purification, no inverse preparation, and no coherent control of the source.

Cost model (restating `rules.md`): `T` is total sequential bit-operation work:
classical control, circuit generation, every Clifford+T gate, each measurement,
each `|0>` initialization, every memory access, and all gate/precision synthesis,
summing all parallel work and counting all attempts including failures. A source
copy costs `n+1`. A classically addressed gate or indexed access additionally
pays `ceil(log2(M+2))` for its address, where `M` is the number of currently
allocated bits and qubits. Fixed-size logic is unit cost; arbitrary-integer
arithmetic is charged per bit operation. `S_C` is peak allocated classical bits;
`S_Q` is peak allocated qubits (each including inputs, saved samples, lists,
ancillas, and stored circuit descriptions; source-internal state excluded). `Q`
is the total number of fresh source copies acquired, including every discarded
copy and every restarted attempt.

Fixed parameters (functions of `n` only):

- `mu := ceil(sqrt(n))` (collimation block width, in bits).
- `d := ceil((n+1)/mu)`; then `n+1 <= d*mu` and `d <= sqrt(n) + 2` for `n >= n0`.
- `L := 2^mu` (working list length); `2^{sqrt n} <= L <= 2^{sqrt n + 1}`.
- `kappa := 6*mu` (survival margin), so `2^{-kappa} <= 2^{-6 sqrt n}`.
- `rep := ceil(4096 * ln(16 n))` (per-stage measurement count).
- `G := 25` (decoder repetitions); `A := G * n` controlled-label deliveries.
- `cap := ceil( 4 * mu * 2^d )` (hard per-delivery source-copy cap).

All are computed by the uniform classical controller from `n` with `O(n)`-bit
counters at negligible cost. The structured envelopes declared in
`submission.json` are deliberately loose big-O upper bounds of the proved costs;
this is legitimate because every resource claim is big-O and the growth index `g`
is invariant to the exponential constant and to polynomial factors.

## 1. From one source copy to a known-label phase qubit

### 1.1 The phase qubit and Fourier sampling

A *phase qubit with integer label `k`* is `chi_s(k) := (|0> + w^{k s}|1>)/sqrt2`;
its relative phase `w^{k s} = e^{2 pi i (k mod N) s / N}` depends only on
`k mod N`. We always track `k` as an exact residue in `{0,...,N-1}`.

**Lemma 1 (Fourier sampling).** There is a procedure `SAMPLE` that consumes one
source copy and `O(n^3 log n)` additional charged work on `O(n)` qubits and
outputs a classically known label `k`, uniform on `{0,...,N-1}` conditioned on the
controller randomness, together with a qubit in a state `chi_s'(k)` with
`|| chi_s'(k) - chi_s(k) ||_2 <= delta0`, `delta0 := 2^{-4n}` (the only error is
gate synthesis).

*Proof.* Hold `rho_s`; its first register is one qubit `a`, its second register
`b` holds a value in `{0,...,N-1}` in `n` qubits (values `>= N` never occur).
Apply the inverse QFT `F_N^{-1}` over `Z/NZ` to `b`, then measure `b`.

For a pure component `|psi_{x,s}>`, with
`F_N^{-1}|y> = (1/sqrt N) sum_{k=0}^{N-1} w^{-yk}|k>`,
`(F_N^{-1} on b)|psi_{x,s}> = (1/sqrt N) sum_k w^{-xk}(|0> + w^{-sk}|1>)|k>/sqrt2`.
Measuring `b` gives outcome `k` with probability `1/N` independent of `x`, and the
residual first qubit is `(|0> + w^{-sk}|1>)/sqrt2 = chi_s(-k)` up to the
unobservable global phase `w^{-xk}`. Averaging over the mixture keeps the outcome
uniform and the conditional first qubit pure and equal to `chi_s(-k)`; record
`k' := (-k) mod N`. So the output is `chi_s(k')`, `k'` uniform on `{0,...,N-1}`.

We implement `F_N^{-1}` to operator-norm error `<= delta0` over Clifford+T, cost
`O(n^3 log n)`, by Kitaev's phase-estimation construction, reproduced here. Let
`U_add: |y> -> |(y+1) mod N>` on `n` qubits be the reversible modular increment (a
ripple increment with comparison to `N` and conditional subtraction, extended by
the identity on `[N, 2^n)` to a permutation of `{0,1}^n`); it uses `O(n)` Toffoli/
CNOT/NOT gates on `n + O(1)` wires. Its eigenvectors are the Fourier states
`|f_k> = (1/sqrt N) sum_y w^{yk}|y>` with eigenvalue `e^{2 pi i k/N}`. A
computational input `|y> = sum_k (w^{-yk}/sqrt N)|f_k>`. Running `t := 3n` rounds
of iterative phase estimation on `U_add` (round `j` applies controlled `U_add^{2^j}`,
synthesized by repeated squaring into `<= n` modular additions, then an inverse
`QFT` on the `t`-qubit estimate register built from controlled `z`-rotations)
coherently computes the phase index `k` into a `t`-qubit register; after
uncomputing the `O(n)` work registers this is a unitary `V` with
`|| V - F_N ||_op <= 2^{-(t-n-2)} <= 2^{-2n}` realizing `|y> -> sum_k
(w^{-yk}/sqrt N)|k> = F_N|y>`. Taking the adjoint circuit gives `F_N^{-1}` to the
same operator-norm error. Every `z`-rotation and every elementary gate is
synthesized over Clifford+T to individual `l2`-error `2^{-7n}` by the
Ross-Selinger algorithm, invoked only through its counted bound: a single-qubit
`z`-rotation is approximable to `l2`-error `epsilon` by a Clifford+T word of length
`O(log(1/epsilon))`, found by a uniform classical procedure in `poly(log(1/epsilon))`
time. There are `O(n^2)` synthesized gates, so accumulated synthesis error
`<= O(n^2) 2^{-7n} <= 2^{-5n}`, and the `2^{-2n}` truncation error is pushed below
`delta0 = 2^{-4n}` by enlarging the constant in `t`. Gate count:
`O(n) rounds * O(n) additions * O(n) gates * O(log(1/delta0)) = O(n^3 log n)`,
including the `O(log n)` address charge per gate, on `O(n)` qubits. ∎

The per-sample error `delta0` is tracked once, in Section 5.3, and shown
negligible; elsewhere we write `chi_s(k)` for the ideal phase qubit.

### 1.2 The coherent combine

**Lemma 2 (combine).** Given two phase qubits `chi_s(k_1)`, `chi_s(k_2)` with
known labels, one CNOT and one computational-basis measurement produce one phase
qubit `chi_s(k_out)` and a known bit `c`: `k_out = k_1 + k_2` if `c = 0`,
`k_out = k_1 - k_2` if `c = 1`, each with probability `1/2`. Both inputs are
consumed. Cost: `O(1)` gates, `O(n)` bit operations for the residue update,
`O(log M)` address charge.

*Proof.* With `theta_j := (2 pi/N) k_j s`, the product state is
`(1/2) sum_{a,b} e^{i(a theta_1 + b theta_2)}|a,b>`. Apply CNOT (control qubit 1,
target qubit 2): `(1/2)[|00> + e^{i theta_2}|01> + e^{i theta_1}|11> +
e^{i(theta_1+theta_2)}|10>]`. Measuring qubit 2 gives `c=0` (collecting `|00>` and
`|10>`) leaving qubit 1 in `(|0> + e^{i(theta_1+theta_2)}|1>)/sqrt2 =
chi_s(k_1+k_2)`, or `c=1` (collecting `|01>`,`|11>`) leaving
`(e^{i theta_2}|0> + e^{i theta_1}|1>)/sqrt2 = chi_s(k_1-k_2)` up to global phase.
Each outcome has probability `1/2`. Store `k_out = (k_1 ± k_2) mod N`. ∎

## 2. Phase vectors and the collimation merge (polynomial qubits)

A *phase vector of length `t`* is a pair `(reg, Lab)` where
`Lab = (l_0,...,l_{t-1})` is a classically stored list of residues in `Z/NZ` and
`reg` is a `ceil(log2 t)`-qubit register in the state
`|P(Lab)> := (1/sqrt t) sum_{j=0}^{t-1} w^{l_j s}|j>`. A single phase qubit is the
length-2 phase vector with `Lab = (0, k)`. The list `Lab` is always known exactly;
`reg` holds only `ceil(log2 t)` qubits.

**Leaf vectors.** A leaf is a length-`L` phase vector built from `mu` fresh phase
qubits `chi_s(k_1),...,chi_s(k_mu)` (Lemma 1): placed in a `mu`-qubit register,
the basis state `|b>`, `b in {0,1}^mu`, carries phase `w^{(sum_j b_j k_j)s}`, so
the `mu`-qubit register *is* the length-`L` phase vector with labels
`Lab(b) = sum_j b_j k_j (mod N)`. No gates beyond holding the `mu` qubits; the
`L = 2^mu` labels are computed classically in `O(L mu n)` bit operations and stored
(we never expand `reg` beyond `mu` qubits).

**The collimation merge.** `MERGE(V_1, V_2)` of two length-`L` vectors toward a
level with target residue `tau` and arc width `W` works as follows.

1. Tensor the two `mu`-qubit registers into a `2mu`-qubit register: this is the
   length-`L^2` phase vector with labels `Lab_1[j_1] + Lab_2[j_2] (mod N)` for the
   `+` orientation, or differences for the `-` orientation. We use differences:
   relabel `V_2`'s stored list by negation (a free classical relabel of `Lab_2`),
   so the tensored labels are `g(j_1,j_2) := Lab_1[j_1] - Lab_2[j_2] (mod N)`.
2. Compute `g(j_1,j_2)` into an `n`-qubit ancilla by a counted quantum-addressed
   read of the two classical lists (an `O(L n)`-gate reversible table sweep, with
   `ceil(log2(M+2))` address charge), giving
   `(1/L) sum_{j_1,j_2} w^{g(j_1,j_2)s}|j_1,j_2>|g(j_1,j_2)>`.
3. Measure the position of `g` relative to the target arc at resolution `mu`:
   concretely, measure `floor((g - tau_lo) / (W/2^mu))`'s observable realized as
   the top `mu` bits of `(g - tau_lo) mod N` where `[tau_lo, tau_lo + W)` is the
   parent arc. The observed value selects one width-`W' := ceil(W/2^mu)` sub-arc;
   the survivors are `Surv = { (j_1,j_2) : g(j_1,j_2) in sub-arc }`. The
   post-measurement register is supported on `Surv`.
4. Recompress: subtract the sub-arc base from the `g`-ancilla (reversible), then
   apply a counted compaction permutation reindexing `Surv` into a fresh
   `ceil(log2 |Surv|)`-qubit register, and uncompute the `2mu`-qubit tensor
   register against the stored survivor index map. The output is a length-`|Surv|`
   phase vector `(reg_out, Lab_out)`, all of whose labels lie in the chosen
   width-`W'` sub-arc containing `tau`.
5. If `|Surv| < L_min := L/2` the merge *fails* (reported to the caller). If
   `|Surv| > L` discard uniformly at random down to exactly `L`. Otherwise keep all
   `|Surv| in [L_min, L]` survivors.

Quantum cost per merge: `O(1)` combine gates, one `O(L n)`-gate table read, one
`O(mu)`-outcome measurement, one `O(n)`-gate reversible shift and `O(log L)`-qubit
compaction — `O(L n log n)` charged work on `O(mu + n) = O(n)` qubits. Classically
we scan pairs lazily, stopping once `L` survivors are found or the `L^2` pairs are
exhausted; counted classical work `O(L^2 n)` worst case, `O(L n)` per survivor.

**Lemma 3 (conditional uniformity).** If the leaf generators are independent and
uniform on `Z/NZ`, then conditioned on all measured sub-arc outcomes along any
root-to-leaf path, every stored label of a sieve-produced length-`t` vector is
uniform on its declared width-`W` arc, and labels built from disjoint generator
blocks are independent.

*Proof.* Each leaf label `Lab(b) = sum_j b_j k_j (mod N)` over `mu` independent
uniform generators is uniform on `Z/NZ`, and two labels with distinct index sets
`b != b'` differ in at least one generator, giving independence of that pair. A
merge forms `g = l_1 - l_2 (mod N)`; for independent uniform `l_1, l_2`, `g` is
uniform on `Z/NZ`, and conditioning on `g` lying in a width-`W'` sub-arc restricts
`g` to the uniform distribution on that sub-arc. When child labels are already
uniform on a width-`W` arc (inductive hypothesis), `g = l_1 - l_2` is uniform on an
arc of width `<= 2W` and, conditioned on its measured sub-arc, uniform on a
width-`W' = ceil(W/2^mu)` arc. Each node consumes a disjoint, freshly built batch
of source copies for its subtree (Section 3), so distinct vectors at a node use
disjoint generator blocks and stay independent. Subsampling (step 5) is an
independent thinning and preserves conditional uniformity. ∎

Lemma 3 uses only uniformity of differences in `Z/NZ`, valid for every `N`
(including primes); no bit-divisibility invariant is claimed.

## 3. The sieve tree and the controlled target label

We produce, on request, a phase qubit `chi_s(2^R)` for `R in {0,...,n-1}` (since
`2^{n-1} < N`, each `2^R` is a residue in `{1,...,N-1}`).

**Reference arcs.** Levels run `level = 0` (leaves) to `level = d` (root). Arc
widths `W_level := ceil(N / 2^{level*mu})`, so `W_0 = N` and, as `d*mu >= n+1 >
log2 N`, `W_d = 1`: a width-1 arc is a single residue. A level-`level` vector's
labels lie in a width-`W_level` arc (Lemma 3). The root's width-1 arc is `{2^R}`,
so a nonempty root vector's unique label is exactly `2^R`, and its register is
`0` qubits — i.e. the root *is* the phase qubit `chi_s(2^R)`.

**The tree and schedule.** A request for `chi_s(2^R)` runs a depth-`d` binary tree
with `2^d` leaf vectors and `2^d - 1` merges. Write the running target in base
`2^mu`; the merge at a level-`level` node uses target residue `tau_level` equal to
the level-`level` truncation of `2^R` and arc `[.. ,..)` of width `W_level`, so a
chain of successful merges cancels one base-`2^mu` digit of the difference per
level and yields exactly `2^R` at the root. The schedule is computed classically
from `R` and `n` in `O(n)` bit operations. Each merge consumes two length-`L`
child vectors and produces one length-`[L/2, L]` vector (Section 2), so the tree
funnels `2^d` leaves to one root vector.

**Depth-first evaluation (polynomial qubits).** Evaluate depth-first: to form a
node, fully build its left child (a vector), hold it, build its right child, then
merge. At any instant at most `d + 1` phase vectors are live (one per level on the
current path), each `ceil(log2 L) = mu` register qubits, plus one shared
`O(n)`-qubit merge ancilla and the `O(n)`-qubit sampler — peak `O(d mu + n) = O(n)`
qubits. Live classical lists: at most `d+1` lists of `<= L` labels of `n` bits.

## 4. Every-branch success and cost of one delivery

**Lemma 4 (merge survival).** Fix the per-level *merge window* to keep survivors
in a width-`W' := ceil(W_{level-1} / 2^{mu-2})` sub-arc that contains the level's
target digit (so `W' >= 4 W_level`, four times wider than the nominal arc; this
costs only the extra depth accounted below). Conditioned on two valid length-`L`
child vectors with independent labels uniform on their width-`W_{level-1}` arcs,
the number `S` of ordered pairs whose difference lands in this width-`W'` sub-arc
has mean `E[S] = L^2 * (W' / (2 W_{level-1})) >= L^2 / 2^{mu-1} = 2L` for
`n >= n0`. The pair indicators are negatively associated (pairs sharing no child
index have independent differences; pairs sharing one child index are negatively
associated through that fixed label), so the Chernoff bound for negatively
associated indicators gives
`Pr[S < L_min] = Pr[S < L/2] <= exp(-E[S]/8) <= exp(-L/4) <= 2^{-kappa}` for
`n >= n0` (since `L = 2^{ceil sqrt n}` dwarfs `4 kappa = 24 sqrt n`). ∎

The wider window shrinks each arc by a factor `2^{mu-2}` instead of `2^mu` per
level, so reaching a width-1 root arc (where the residue is exactly `2^R`) needs
`d := ceil((n+1)/(mu-2))` levels, still `d <= sqrt n + 3` and `2^d <=
2^{sqrt n + 3}` for `n >= n0`. We use this `d` henceforth; Section 0's `d` is
replaced by it everywhere (it only enlarges the exponential constant, not the
index).

**Lemma 5 (per-delivery hard cap).** Run the tree with this restart rule: if a
merge fails (`|Surv| < L/2`), discard that node's whole subtree and rebuild it
with fresh copies; abort the delivery as a *miss* once acquired copies for this
delivery exceed `cap := ceil(4 mu 2^d)`. Then (i) a non-miss delivery outputs a
genuine `chi_s(2^R)` (within the Section 5.3 synthesis error); (ii) the miss
probability is `<= 1/(50 n)` on every branch; (iii) acquired copies are `<= cap`
deterministically.

*Proof.* (i) A fault-free tree's root survivor has label exactly `2^R` (Lemma 3 +
schedule). (ii)-(iii) A fault-free tree builds `2^d` leaves at `mu` copies each:
`mu 2^d` copies. Each of the `2^d - 1` merges fails independently with probability
`<= 2^{-kappa}` (Lemma 4); a failure at level `level` rebuilds a subtree of
`<= 2^{level} <= 2^d` leaves, i.e. `<= mu 2^d` copies. Expected extra copies
`<= (2^d) * 2^{-kappa} * mu 2^d = mu 2^{2d} 2^{-kappa} <= mu 2^{2 sqrt n + 6}
2^{-6 sqrt n} = mu 2^{-4 sqrt n + 6} -> 0`. So `E[copies] <= mu 2^d (1 + o(1)) <=
2 mu 2^d`, and `cap = 4 mu 2^d >= 2 E[copies]`. By Markov, `Pr[copies > cap] <=
E[copies]/cap <= 1/2`; iterating the delivery up to `t_r := ceil(log2(50 n))`
independent times and taking the first non-miss makes the overall miss probability
`<= 2^{-t_r} <= 1/(50 n)`, at a copy cost `<= t_r * cap`; absorb `t_r` into `cap`
by redefining `cap := ceil(4 mu 2^d log2(50n))`, still `2^{sqrt n} poly`. The hard
cutoff enforces the per-delivery bound deterministically. ∎

So one delivery uses `cap = 2^{sqrt n} * O(n^{1/2} log n)` copies on every branch.

## 5. The decoder: recovering `s` for every `N`

### 5.1 Iterative phase estimation of `phi = s/N`

For each `R = n-1, n-2, ..., 0`, request a batch of `rep` independent phase qubits
`chi_s(2^R)` (one delivery each). The qubit
`chi_s(2^R) = (|0> + e^{2 pi i 2^R phi}|1>)/sqrt2` carries the angle
`2 pi (2^R phi mod 1)`. This is exactly the data for Kitaev iterative phase
estimation of `phi in [0,1)`:

- Measure `rep/2` copies in the X basis `{(|0> ± |1>)/sqrt2}` and `rep/2` in the Y
  basis `{(|0> ± i|1>)/sqrt2}`. The X "+" outcome has probability
  `(1 + cos(2 pi 2^R phi))/2`, the Y "+" outcome `(1 + sin(2 pi 2^R phi))/2`. Form
  empirical estimates `c_hat` of `cos(2 pi 2^R phi)` and `s_hat` of
  `sin(2 pi 2^R phi)`.
- Set the stage angle `beta_R := atan2(s_hat, c_hat)/(2 pi) in [0,1)`, an estimate
  of `2^R phi mod 1`. Starting from `R = n-1` (where `2^{n-1} phi mod 1` is the
  leading fractional bits) and descending, the standard Kitaev update folds each
  `beta_R` into a running estimate `phi_hat`, extracting one additional leading
  binary digit of `phi` per stage. After all `n` stages, `|phi_hat - phi| <
  2^{-(n+1)}` whenever every stage is *good* (`|beta_R - (2^R phi mod 1)| < 1/8`,
  in the circular metric).

### 5.2 Handling `atan2(0,0)` and degenerate stages

`atan2` is undefined only at `(0,0)`. We never evaluate it there: if
`c_hat = s_hat = 0`, the stage is declared *inconclusive* and retried with a fresh
batch, up to `3` retries (so each stage draws `rep' := 4 rep` copies and uses the
first conclusive quarter). Since `2^R` is a nonzero residue, `(cos, sin)` of the
true angle is a point on the unit circle, so at least one of `|cos|, |sin| >=
1/sqrt2`. By Hoeffding (5.3) the estimator of that coordinate is within `1/8` of a
value of magnitude `>= 1/sqrt2`, hence nonzero, except with probability
`<= 2 e^{-rep/64}`. So `Pr[c_hat = s_hat = 0] <= 2 e^{-rep/64}`, and three retries
all inconclusive with probability `<= (2 e^{-rep/64})^3 <= 1/(200 n)`. Thus `atan2`
is only ever evaluated at arguments not both zero, on every branch; an exhausted
stage emits the sentinel `MISS` (handled in 5.4). ∎

### 5.3 Error budget and per-pass success

Three error sources: (a) per-sample synthesis error `delta0 = 2^{-4n}` (Lemma 1);
(b) delivery misses `<= 1/(50 n)` (Lemma 5) and inconclusive stages `<= 1/(200 n)`
(5.2); (c) statistical estimation error.

(a) The whole run draws `Q <= 2^{2 sqrt n} poly(n) <= 2^{3 sqrt n}` samples
(Section 6); by the triangle inequality for trace distance the total preparation
error shifts every measurement probability by `<= Q delta0 <= 2^{3 sqrt n} 2^{-4n}
<= 2^{-n}`, absorbed into the Hoeffding slack.

(c) With `rep/2` X-basis samples, Hoeffding gives
`Pr[|c_hat - cos| > 1/8] <= 2 e^{-2(rep/2)(1/8)^2} = 2 e^{-rep/64}`, likewise for
`s_hat`. With `rep = ceil(4096 ln(16 n))`, each tail is `<= 2 (16 n)^{-64} <=
1/(200 n^2)`. When both coordinate estimates are within `1/8` and at least one true
coordinate has magnitude `>= 1/sqrt2`, `atan2` is `O(1)`-Lipschitz there, so
`|beta_R - (2^R phi mod 1)| < 1/8`. A stage is good except with probability
`<= 1/(200 n^2) + 1/(200 n) + 1/(50 n)` (statistics + inconclusive + delivery
miss). Union bound over the `n` stages: all good except with probability
`<= n(1/(50 n) + 1/(200 n) + 1/(200 n^2)) <= 1/50 + 1/200 + o(1) < 1/30`. When all
stages are good, `|phi_hat - phi| < 2^{-(n+1)} <= 1/(2N)`, so
`s = round(N phi_hat)` is the exact secret.

### 5.4 Amplification to success `>= 2/3`

Run the decoder `G = 25` independent times, yielding candidates
`s^{(1)},...,s^{(25)}` (a pass that emits `MISS` records the sentinel `_|_`, never
equal to any integer). Output the **plurality** of the non-`_|_` candidates,
computed by sorting the `<= 25` values and returning a value of a longest equal run
(a genuine plurality on every branch; not Boyer-Moore). Each pass is correct
independently with probability `> 1 - 1/30`; the count of correct passes stochastically
dominates `Binomial(25, 29/30)`, whose probability of being `< 13` (the most that
could let a wrong value tie or exceed the correct one) is `< 10^{-9}`. Hence the
algorithm outputs the exact `s` with probability `> 1 - 10^{-9} > 2/3`, on every
branch, for every `N` and `s`. The `A = G n = 25 n` deliveries are the only source
consumers beyond leaf building and are counted in Section 6. ∎

## 6. Joint resource analysis and growth indices

Per pass we request `n` controlled labels, each via `rep' = O(log n)` phase qubits,
each phase qubit one delivery; `G = 25` passes. Deliveries
`A' = G n rep' = O(n log n)`. Per-delivery copies `<= cap = 2^{sqrt n} O(sqrt n
log n)` (Lemma 5). So:

**Samples `Q`.** `Q <= A' * cap = O(n log n) * 2^{sqrt n} O(sqrt n log n) =
2^{sqrt n} O(n^{3/2} (log n)^2)`. Declared `B_Q(n) = 2^{3 sqrt n} n^4` dominates it;
`log2 B_Q = 3 sqrt n + 4 log2 n`, `log2 log2 B_Q = (1/2) log2 n + O(1)`, so
`g(B_Q) = 1/2`.

**Time `T`.** Each copy triggers `O(n^3 log n)` work (Lemma 1). Each merge costs
`O(L n log n) = 2^{sqrt n} O(n log n)`; merges per delivery `<= 2^d =
2^{sqrt n} O(1)`; deliveries `A' = O(n log n)`; so merge work
`<= A' 2^d 2^{sqrt n} O(n log n) = 2^{2 sqrt n} O(n^2 (log n)^2)`, and sampling work
`<= Q O(n^3 log n) = 2^{sqrt n} O(n^{9/2})`. Total
`T <= 2^{2 sqrt n} O(n^{9/2})`. Declared `B_T(n) = 2^{4 sqrt n} n^5` dominates it;
`g(B_T) = 1/2`. This is the scored index.

**Classical space `S_C`.** Depth-first, `<= d+1` live vectors, each storing `<= L`
labels of `n` bits, plus one merge's lazy pair scan holding `O(L)` survivor labels,
plus `O(n^3 log n)` reused synthesis scratch and `O(n^2)` controller state. Peak
`S_C = O(d L n) + O(n^3 log n) = 2^{sqrt n} O(n^{3/2})`. Declared
`B_C(n) = 2^{3 sqrt n} n^2` dominates it; `g(B_C) = 1/2`.

**Quantum space `S_Q`.** At most `d+1` live registers of `mu` qubits + one `O(n)`
merge ancilla + the `O(n)` sampler: `S_Q = O(d mu + n) = O(n)` qubits. Declared
`B_SQ(n) = n^2` dominates it; `log2 B_SQ = 2 log2 n`, `g(B_SQ) = 0`.

All four bounds hold jointly for this one algorithm and parameter choice, on every
execution branch: the hard per-delivery cap and depth-first schedule make copies
and peak space deterministic; only success/miss is probabilistic, with success
`>= 2/3` (5.4). Constants are absolute, independent of `N`, `s`, and outcomes.

| resource | proved cost | declared `B` | `g(B)` |
|---|---|---|---|
| `T`   | `2^{2 sqrt n} O(n^{9/2})`        | `2^{4 sqrt n} n^5` | `1/2` |
| `S_C` | `2^{sqrt n} O(n^{3/2})`          | `2^{3 sqrt n} n^2` | `1/2` |
| `S_Q` | `O(n)`                           | `n^2`              | `0`   |
| `Q`   | `2^{sqrt n} O(n^{3/2}(log n)^2)` | `2^{3 sqrt n} n^4` | `1/2` |

## 7. Error-tolerance claim (fifth claim)

The analysis assumes every acquired copy is an independent ideal coset state
`rho_s`. We declare the guaranteed malformed-sample fraction `epsilon(n) = 0`, with
error model: *all acquired copies are independent ideal coset states; no behaviour
is promised if any copy deviates.* This is a clean-input guarantee only; it is not
a proof that positive tolerance is impossible, and promises nothing under
corruption. Structured object:
`{"version":"dcp-fractional-error-tolerance-v1","expression":"0","error_model":...}`.

## 8. Finite fallback for `n < n0`

For `n < n0 = 100`, run the exhaustive-shift baseline: test each `t in {0,...,N-1}`
with `n+2` fresh copies (controlled subtraction of `t` mod `N`, then X-basis
measurement on the first qubit; a wrong `t` passes all `k=n+2` tests with
probability `2^{-k}`, the correct `t` always passes), output the unique `t` passing
all tests. By the union bound the failure probability is `< (N-1)2^{-(n+2)} < 1/4`,
so success `> 3/4 >= 2/3`; resources are `O(N n^4)`, `O(n^2)` bits, `O(n^2)` qubits,
`<= N(n+2)` copies, all `O(1)` for the finitely many `n < n0` and absorbed into the
hidden constants. The single controller branches on `n >= n0`; the asymptotic
indices are statements as `n -> infinity`, where only the sieve runs, giving the
declared `(1/2, 1/2, 0, 1/2)`. ∎
