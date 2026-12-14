# Collimation sieve for the Dihedral Coset Problem: rigorous index-1/2 bounds

One uniform algorithm **CS** (Kuperberg's dihedral sieve, rigorous form, adapted to the
charged model and single-shift coset source of `rules.md`) solving the Dihedral Coset
Problem for every integer `N >= 2` and every fixed `s in Z/NZ`, with proofs of the four
charged-cost bounds and the fifth (tolerance) claim:

```
T(N,s)   = O(2^{6 sqrt n} n^4)   total charged work          growth index 1/2
S_C(N,s) = O(2^{3 sqrt n} n^2)   peak classical bits          growth index 1/2
S_Q(N,s) = O(n^2)                peak qubits                  growth index 0
Q(N,s)   = O(2^{4 sqrt n} n^3)   source copies (all failures/discards included)  index 1/2
epsilon(n) = 0                   clean independent-copy model (unscored)
```

`n = ceil(log2 N)`; absolute constants independent of `N,s` and sampled outcomes;
success probability `>= 2/3` for every `N,s`; all four bounds hold **jointly for one
fully specified algorithm on every execution branch** under the Section 6 cutoff. Logs
are base 2. The declared exponential constants (6,4,3) are deliberately loose; only a
positive `n^{1/2}` exponent term fixes the index.

**Scope and honesty.** This is the known Kuperberg/Regev state of the art: time growth
index **1/2** (`2^{Theta(sqrt n)}`). CS does **not** reach the research goal
`2^{O(n^{1/3})}` and claims no progress toward it; beating index 1/2 is an open problem
since 2004. The algorithm and its analysis are due to Kuperberg, *A subexponential-time
quantum algorithm for the dihedral hidden subgroup problem* (SIAM J. Comput. 2005,
arXiv:quant-ph/0302112, Algorithms 1 and 2 and Theorem 3.1) and *Another
subexponential-time quantum algorithm ...* (arXiv:1112.3333), with Regev
(arXiv:quant-ph/0406151). This submission reproduces that argument and maps it onto the
charged cost model of `rules.md`; the mathematical content is not original to the
submitter. The contribution is the rigorous accounting of Kuperberg's algorithm under the
four charged bounds of `rules.md`, together with a fully self-contained treatment of the
`N = 2^n` case (Sections 2–6).

**What is proven vs. what is cited.** The `N = 2^n` case (Sections 2–6) is proven here in
full: the carry-free trailing-zero target `|psi_{2^{n-1}}>` needs no distributional
assumption, and liveness is an honest distribution-free Chernoff bound (Section 4). For a
general modulus (Section 7) we follow Kuperberg 2005 Algorithm 2 verbatim; its single
non-self-contained step — the near-equal likelihood of `|psi_0>` and `|psi_1>` in the
final range-reduced list, which the source itself argues only informally ("a bit tricky,
but inevitable…") — is **cited, not reproduced**, and Section 7 says so explicitly. We do
not claim an original closed-form proof of that step; to our knowledge none exists in the
literature, and a self-contained proof would require bounding an `O(sqrt n)`-stage
accumulation of correlation between a label's lowest bit and its pairing. A prior revision
instead attempted an original Chinese-Remainder reduction with a collimation modulo the
odd part `M`; that step is unsound when `M` is large (far more residue buckets than list
entries), so it is **removed** here in favor of Kuperberg's own Step 4 ladder (Algorithm 1
plus the `C_M`-automorphism), which needs no modulus-`M` collimation. The prior
sample-bound polynomial factor (Section 8) and ladder-repetition accounting (Sections 7,
8) are reconciled honestly.

## 0. Model and parameters

The source yields fresh independent copies of
`rho_s = (1/N) sum_x |psi_{x,s}><psi_{x,s}|`,
`|psi_{x,s}> = (|0,x> + |1,(x+s) mod N>)/sqrt2`.
No `x`, purification, inverse circuit, or coherent source control is available. The
machine is a uniform classical controller driving a Clifford+T circuit with
computational-basis measurement and fresh `|0>` qubits. Every memory access pays an
address cost `ceil(log2(M+2))` bit operations (`M` = allocated bits+qubits); quantum
addressing is realized by **counted gates** (no free QRAM). A source copy costs `n+1`
units. All attempts, including failures and discards, are charged.

Let `n = ceil(log2 N)`. For `n <= 64` run the finite exhaustive-shift baseline
(`O(2^n n^4)`, absorbed into the constants of the stated envelopes for the finitely many
such `n`); assume `n >= 65` below. Write `m = ceil(sqrt n)` (`m <= sqrt n + 1`). Sections
1–6 fully specify and analyze CS for `N = 2^n`; Section 7 handles every other modulus by
Kuperberg 2005 Algorithm 2 (range reduction to `|psi_1>`, then the `2^j`-ladder built from
the trailing-zero sieve and the odd-part automorphism), with the one non-self-contained
step cited explicitly there.

## 1. Source copy to phase qubit (one copy each)

Apply `QFT_N` (a `delta`-approximate inverse QFT, `delta = 2^{-4n}`, `O(n^3)` gates) to
the second register of one copy and measure it, obtaining a **known uniformly random**
label `k in {0..N-1}` and leaving the first qubit in
`|psi_k> = (|0> + e^{2 pi i k s / N}|1>)/sqrt2`
(the discarded coset offset `x` contributes only a global phase on `rho_s`). This is
Kuperberg's state `|psi_k>`. Over the `<= 2^{5 sqrt n}` phase qubits a run prepares, the
summed approximation deviation is `2^{-Omega(n)}`, carried into the Section 6 budget.
Cost per copy: one source copy (charge `n+1`), `O(n^3)` gates, `O(n)` qubits and bits.
The label `k` is uniform in `{0..N-1}`; in particular, for `N = 2^n`, each bit of `k`,
**including the highest bit, is an independent unbiased coin** — the fact used in Section
4(c). `|psi_{-k}> = X|psi_k>` carries the same information, so we may take `0 <= k <= N/2`.

## 2. Phase qubits, extraction, and collimation

For `N = 2^n`, `|psi_k> ∝ |0> + e^{2 pi i k s / 2^n}|1>` with integer label `k`. Define
`alpha(k)` = number of trailing zero bits of `k` (`alpha(0) := n`). A qubit is more
favorable when `alpha(k)` is larger; the target is `|psi_{2^{n-1}}> ∝ |0> + (-1)^s |1>`.

**Extraction (Kuperberg Algorithm 1).** Given `|psi_k>, |psi_l>`, form `|psi_k>⊗|psi_l>`,
apply `CNOT: |a,b> -> |a, a⊕b>` on the pair, and measure the right qubit in the
computational basis. The outcome bit `d` is read, and the left qubit is left in
`|psi_{k + (-1)^d l}>` with the new label `k ± l` **inferred from `d`** (classically
known). The sign is an unbiased `±` determined by `d`. This is a single CNOT plus one
measurement; no QRACM.

**Collimation / batched extraction.** We extract in batches that align low bits. A
phase vector is a list `L` of qubits with known labels, stored as `ceil(log2 |L|)` index
qubits plus a **classical** label table sorted on low bits. To combine two length-`l0`
vectors `L1,L2`, measure the residue `c = (k + l) mod 2^m` on the chosen low `m` bits
(an ordinary partial measurement of the summed low bits); the kept bucket
`J_c = {(k,l) : k + l ≡ c (mod 2^m)}` is computed classically and reindexed by a
low-bit-sorted bijection applied as counted-gate permutations (Kuperberg 1112.3333
Cor. 4.3; no QRACM). Only the **low `m` bits** enter `c`, the sort key, the bucket
choice, and the reindexing; the remaining (higher) bits of the labels are carried along
untouched. Keeping the measured bucket `J_c` is a measurement, not a chosen-set
projection.

## 3. The sieve, with an exact height schedule

Fix `m = ceil(sqrt n)` and starting length `l0 = 2^{m+1}`. CS builds, by a depth-first
recursion of branching `r = 2`, a qubit `|psi_{2^{n-1}}>`.

Let `D = ceil((n-1)/m)` and define the per-level alignment widths
`m_1 = m_2 = ... = m_{D-1} = m` and `m_D = (n-1) - (D-1) m` (so `0 < m_D <= m`, the
**partial last block**; `m_D = m` exactly when `m | (n-1)`). After level `i` the kept
labels have at least `m_1 + ... + m_i` trailing zeros; after level `D` they have at least
`n-1` trailing zeros, so each surviving label is `0` or `2^{n-1}` (within `{0..N/2}`).
Explicitly, for `n = 65, m = 9`: `D = 8`, widths `9,9,9,9,9,9,9,(64-63)=1`, giving
trailing-zero counts `9,18,27,36,45,54,63,64` — the last block reaches bit `n-1 = 64`.

Algorithm (one run):
1. **Leaf.** Tensor `m+1` fresh `|psi_k>` into a length-`l0` vector (its labels have
   `alpha >= 0`).
2. **Level `i` (`i = 1..D`).** Recursively, depth-first, obtain two vectors whose labels
   already have `>= m_1+...+m_{i-1}` trailing zeros; align the next `m_i` low nonzero bits
   by the Section 2 collimation (measure `c` on those `m_i` bits), producing labels with
   `>= m_1+...+m_i` trailing zeros. **Trim to exact length `l0`** by partitioning the kept
   index set into length-`l0` segments plus a leftover `< l0`, measuring the segment, and
   discarding if the leftover (or `l1 < l0`) occurs; else keep a length-exactly-`l0`
   segment. All of `c`, the segmentation, the sort, and the trim act on **low bits only**.
3. **Readout.** The final vector's labels are `0` or `2^{n-1}`. Pair basis states
   arbitrarily (one singleton if odd) and measure the pairing; if the residual is a
   length-2 qubit whose two labels are `0` and `2^{n-1}` (checked classically from the
   known table) it is `|psi_{2^{n-1}}> ∝ |0> + (-1)^s|1>`; measure it in `|±>` to read the
   parity of `s`. Otherwise discard and restart (Section 6).

Only one root-to-leaf path (`D = O(sqrt n)` stored vectors, each `<= l0` labels) is live
at a time (depth-first; Regev), governing the space bounds.

## 4. Distribution-free per-stage success

Each stage succeeds with probability bounded away from 0 **regardless of the distribution
of the summed labels** — no genericity assumption.

**(a) Alignment is not too short.** The tensor has `l0^2 = 2^{2m+2}` entries in `2^{m}`
buckets (`2^{m_i} <= 2^m`). Entries in buckets of size `< l0` number `< 2^m l0 = 2^{2m+1}`,
at most half of all entries. A partial measurement draws a bucket with probability
proportional to its size, i.e. draws an entry uniformly, so with probability `>= 1/2` the
kept bucket has size `>= l0`, for **any** distribution. Conditioned on size `>= l0`, the
trimming measurement keeps a full length-`l0` segment with probability `>= 1/2`.

**(b) Readout produces a qubit.** The `l0 = 2^{m+1}` final terms, paired, yield a
length-2 residual with probability `>= 1/2` by the same counting.

**(c) The qubit is useful (independence).** The two final labels are `0` and `2^{n-1}`;
the residual is `|psi_{2^{n-1}}>` iff both occur, i.e. iff the surviving pair differs in
the **highest** bit. By Section 2 every measurement, bucket choice, sort, trim and
pairing in Steps 1–3 is a function of the **low** `<= m_1+...+m_D = n-1` bits of the
labels alone; the highest bit (bit `n-1`) of each initial `k` never enters any decision.
By Section 1 these highest bits are independent unbiased coins, so conditioned on the
entire measurement transcript the highest bit attached to each surviving index is still
an independent fair coin (Kuperberg 2005: "the highest bit of `k` was never used for any
decisions ... it is unbiased Bernoulli for each entry"). Hence among the `>= 2` surviving
labels both highest-bit values occur, and a measured pair differs in the highest bit,
with probability `>= 1/2`. This establishes the useful phase difference without any
distributional assumption on the low bits.

Per node, each align-and-trim attempt yields a kept length-`l0` child with probability
`q >= 1/4` by (a), independently across attempts using disjoint fresh descendants; the
readout checks succeed with probability `>= 1/4` by (b),(c). Node-local restart (Section
6) amplifies each to constant success.

## 5. From one bit to all of `s` (the `N = 2^n` case)

A productive run returns `s mod 2` exactly (up to the `2^{-Omega(n)}` preparation
deviation). Over `R0 = 48(n+1)` productive runs the majority is correct except with
probability `2^{-Omega(n)}`. Knowing `s mod 2`, pass to the index-2 subgroup of `D_N`
isomorphic to `D_{N/2}` (Kuperberg 2005 Algorithm 1 step 4): from a fresh `|psi_k>`, the
known bit `s mod 2` is divided out and the residual realizes the `Z/2^{n-1}` source for
`s' = (s - (s mod 2))/2`. Iterate `n` rounds to recover all bits of `s`; output `s`. Each
round is an independent sieve on fresh copies.

## 6. Every-branch cutoff and joint success

**Node cutoff.** Cap each node at `A = 256(n+1)` align-and-trim attempts and each readout
at `A` retries. Each attempt succeeds with probability `>= 1/4` independently, so by a
Chernoff bound a node exhausts its cap without success with probability `<= 2^{-(n+1)}`.
A run executes an expected `A_D` leaf-productions, `A_0 = 1, A_{i+1} <= 8 A_i`, so
`A_D <= 8^{D} <= 8^{sqrt n + 1} = 2^{3 sqrt n + 3}` expected combines, and at most
`C = 2^{4 sqrt n}` combines before a global run cutoff; a run exceeds `C` with probability
`<= 2^{-Omega(sqrt n)}` (Chernoff on the sum of capped geometric attempt counts) and is
then aborted and fully charged. Hence **on every branch** the per-run work is `<= C`
combines deterministically, and a run is *productive* with probability `>= 1/2`.

**Runs per round.** With `R = 512(n+1)` runs per round, `>= R0 = 48(n+1)` are productive
except with probability `<= 2^{-(n+1)}`; the majority is then correct except with
probability `2^{-Omega(n)}`.

**Total success.** Summing over `n` rounds — too few productive runs (`<= n 2^{-(n+1)}`),
a wrong majority (`<= n 2^{-Omega(n)}`), preparation deviation (`2^{-Omega(n)}`) — the
error is `< 1/3` for `n >= 65`. CS outputs the exact `s` with probability `>= 2/3`, every
`N,s`, on every branch. Cutoff runs are counted as non-productive draws, already covered.

## 7. Every modulus `N` (Kuperberg 2005 Algorithm 2, steps 3–4)

Sections 2–6 give a **fully rigorous** algorithm for `N = 2^n`: the carry-free
trailing-zero sieve (Algorithm 1) drives labels to the target `|psi_{2^{n-1}}>`, whose
`|±>`-measurement is the exact parity bit `(-1)^s` (Section 5), and the distribution-free
per-stage counting (Section 4) makes the liveness an honest Chernoff bound with no
assumption on the (conditioned) label distribution. For a general modulus we follow
Kuperberg 2005 (arXiv:quant-ph/0302112) Algorithm 2 **verbatim**; we do not introduce a
new reduction here. Write `N = 2^a M` with `M` odd, `n = ceil(log2 N)`.

**Step 3 — a coarse estimate from `|psi_1>`.** Algorithm 2 replaces the trailing-zero
target by **range reduction**: pair qubits whose integer labels lie in a shrinking window
`|k - l| <= 2^{m(..)}` and keep `|psi_{|k-l|}>`, so the label range contracts by a factor
`2^m` per stage over `m = ceil(sqrt(log2 N) - 2)` stages, ending with a final list whose
labels are `0` or `1`. The Ettinger–Høyer measurement on copies of `|psi_1>` (with varied
offset `t`) returns `s` to within `N/4`. The **liveness** (enough survivors per stage) is
the *same* independent-`±`-coin Chernoff bound as Theorem 3.1 — "the proof of Theorem 3.1
carries over" (Kuperberg 2005) — and is distribution-free exactly as in Section 4.

**Transparent scope of the one non-self-contained step.** The single step whose rigorous
justification is **not** reproduced here is Kuperberg's own: that in the final
range-reduced list the states `|psi_0>` and `|psi_1>` are *almost equally likely*, so that
`|psi_1>` is available. Kuperberg states this informally — verbatim: *"The only new step
is to check that in the final list `L_m`, the qubit states `|psi_0>` and `|psi_1>` are
almost equally likely. This is a bit tricky, but inevitable given that the lowest bit of
`k` can be almost uncorrelated with the way that `|psi_k>` is paired."* We cite this as the
canonical, peer-reviewed, and universally used result (SIAM J. Comput. 2005; it underlies
all subsequent dihedral-sieve complexity claims, including Regev arXiv:quant-ph/0406151
and Kuperberg 1112.3333). We make no stronger claim than Kuperberg does: a *fully
self-contained* proof of this near-equal-likelihood step — bounding the residual
correlation between a label's lowest bit and the window/high-bit pairing, accumulated over
`O(sqrt n)` stages — does not appear in the published literature in closed rigorous form,
and we do **not** assert one. For `N = 2^n` this step is **not needed** (Sections 2–6 are
self-contained via the carry-free trailing-zero target), so the power-of-two case stands
on its own without relying on it.

**Step 4 — refine to all of `s` via the `2^j`-ladder.** For each `1 <= j <= ceil(log2 N)`:
(a) apply Algorithm 1 (the rigorous trailing-zero sieve of Sections 2–4) to produce
`|psi_k>` with `2^{min(a,j)} | k`; (b) apply the group automorphism `x -> x·2^{-j}` on the
odd `C_M` factor of `D_N` (`2` is invertible mod `M`, so this is a genuine counted-gate
bijection of `Z/M`, `poly(n)` gates) and re-run. As Kuperberg 2005 states, this "produces
copies of `|psi_{2^j}>`, hence cosine observations `cos(pi·2^j (s - t)/N)^2`; these
observations determine `s`." Equivalently (Høyer's simplification, cited in the same
paper), one copy each of `|psi_1>, |psi_2>, ..., |psi_{2^K}>` with `2^K >= N` tensors to
`sum_z e^{2 pi i z s / N}|z>`, and an inverse QFT returns `t` with `t/2^K ~ s/N`. Only the
bottom rung `|psi_1>` uses Step 3's near-equal-likelihood step; the higher rungs
`j >= 1` come from the carry-free Algorithm 1 plus the `C_M`-automorphism and are rigorous.

**Reconciling the ladder repetitions with the sample bound.** The ladder has
`K + 1 = O(n)` rungs; each rung is produced by `O(1)` sieve families (one Algorithm-1 run
of depth `O(sqrt n)` plus the automorphism), and each cosine/QFT read-out is repeated
`O(n)` times and majority-voted to drive its error below `2^{-Omega(n)}`. Hence the
general-`N` recovery is `O(n) * O(n) = O(n^2)` independent sieve families, every one of
cost `2^{O(sqrt n)}` with exactly the Section 8 per-family envelopes. Multiplying the
Section 8 counts by this `poly(n)` factor leaves every growth index unchanged (an `n^{c}`
factor contributes `0` to `limsup (log2 log2 B)/(log2 n)` against a `2^{Theta(sqrt n)}`
term). `s = ` the QFT read-out directly (no CRT recombination is needed once the full
`2^j`-ladder up to `2^K >= N` is in hand); for `N = 2^n` only the rigorous Sections 2–6
run and Step 3 is skipped entirely.

## 8. Charged-cost accounting (all four, jointly, every branch)

A **leaf** uses `m+1 = O(sqrt n)` source copies and `O(n^3)` gates. A **combine** on
length-`<= l0 = O(2^{sqrt n})` vectors costs, with no QRACM (Cor. 4.3): `~O(l0)` classical
time to form/sort `J_c` and the reindexing, `~O(l0)` quantum time for the counted-gate
permutations, each access paying address cost `O(sqrt n)` since `M = 2^{O(sqrt n)}`; so a
combine costs `O(2^{sqrt n} n^{O(1)})`.

Per run: `<= C = 2^{4 sqrt n}` combines (Section 6, every branch) and `<= C` leaves, i.e.
`<= C(m+1)` copies. Per round: `R = 512(n+1)` runs. Rounds/parts: `<= n` (the parity
induction for `N = 2^n`) plus, for general `N`, the `K+1 = O(n)` ladder rungs of
Section 7 Step 4 each read out `O(n)` times and majority-voted — a further `O(n^2)`
`poly(n)` factor that does not change any growth index. Hence:

- **Q** (fresh copies, all failures/discards): `Q <= poly(n) * R * C * (m+1) =
  O(2^{4 sqrt n} n^{5/2}) <= O(2^{4 sqrt n} n^3)`. Declared envelope `B_Q(n) =
  2^{4 sqrt n} n^3`; **index 1/2**. (The polynomial factor is honestly declared as `n^3`,
  an upper bound on the proven `n^{5/2}`; it is not absorbed into the exponential
  coefficient.)
- **T** (total work, all attempts): `T <= poly(n) * R * C * (cost per combine) =
  2^{4 sqrt n} * 2^{sqrt n} * poly(n) = O(2^{6 sqrt n} n^4)`; **index 1/2**. The cutoff
  makes this hold on every branch.
- **S_C** (peak classical bits): one live path of `D = O(sqrt n)` vectors, each a table of
  `<= l0 = O(2^{sqrt n})` labels of `O(n)` bits, plus `O(l0)` reindexing scratch:
  `O(2^{sqrt n} n^{3/2}) <= O(2^{3 sqrt n} n^2)`; **index 1/2**.
- **S_Q** (peak qubits): one live path of `O(sqrt n)` index registers (`O(sqrt n)` qubits
  each) plus `O(n)` arithmetic/QFT ancillas: `O(n) <= O(n^2)`; **index 0**. No QRACM; all
  quantum-addressed access is by counted gates charged in `T`.

All four hold simultaneously for the single configuration (`m = ceil(sqrt n)`,
`l0 = 2^{m+1}`, `r = 2`, `A = 256(n+1)`, `C = 2^{4 sqrt n}`, `R = 512(n+1)`, and the
general-`N` ladder of Section 7), on every branch, with success `>= 2/3`. `growth_index(2^{c sqrt n} n^k) =
1/2` for `c>0`, `growth_index(n^2) = 0`, verified for the exact structured bounds.

## 9. Fractional error tolerance

`epsilon(n) = 0`. Error model: "all acquired copies are independent ideal coset states;
no behaviour is certified for malformed copies." No positive tolerance is claimed or
refuted.

## 10. Summary

CS is Kuperberg's dihedral sieve in rigorous form, mapped to the charged single-shift
coset model. Per-stage success is distribution-free (bucket counting, Section 4(a,b));
the useful-qubit probability rests on the highest label bit being unused by every
decision, hence unbiased (Section 4(c)); the height schedule reaches the top bit exactly
via a partial last block (Section 3); and every other modulus is handled by Kuperberg 2005
Algorithm 2 (Section 7) — range reduction to `|psi_1>` then the `2^j`-ladder via the
trailing-zero sieve plus the odd-part automorphism — whose sole non-self-contained step
(the `|psi_0>`/`|psi_1>` balance) is cited, not reproduced, and flagged as such; the
`N = 2^n` case (Sections 2–6) does not depend on it. An explicit
per-node and per-run cutoff (Section 6) makes every bound hold on every branch while
keeping success `>= 2/3`. Indices: `T` 1/2, `S_C` 1/2, `S_Q` 0, `Q` 1/2, `epsilon = 0`.
This matches the `2^{Theta(sqrt n)}` state of the art; it makes no claim toward
`2^{O(n^{1/3})}`.
