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
submitter. This revision repairs four specific gaps identified in review of a prior
version: the sample-bound polynomial factor (now declared honestly, Section 8), the
height schedule's partial last block (Section 3), the extension to all moduli (Section
7), and the independence used for the useful-qubit probability (Section 4(c)).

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
1–6 fully specify and analyze CS for `N = 2^n`; Section 7 reduces every other modulus to
this case by the Chinese Remainder Theorem, using only distribution-free collimation and
a register automorphism realizable in the charged model.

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

## 7. Every modulus `N` (Chinese Remainder reduction)

Let `N = 2^a M` with `M` odd, `n = ceil(log2 N)`. The sieve of Sections 2–4 is
`N`-agnostic in its mechanism: it manipulates the **integer** labels `k` and their phases
`e^{2 pi i k s / N}`; its collimation measures residues of label sums modulo a chosen
integer, and the distribution-free counting of Section 4(a),(b) holds for **any** modulus
(the only property used is "`X` entries into `Y` buckets puts at most half in small
buckets"). We recover `s mod 2^a` and `s mod M` separately and combine by CRT
(`Z/N ≅ Z/2^a × Z/M`), as in Kuperberg 2005 Algorithm 2 step 4.

**(i) `s mod 2^a`.** Collimate labels modulo `M` (odd) to align them to a common residue,
then subtract it, leaving labels divisible by `M`: `k = M k''`, whose phase is
`e^{2 pi i M k'' s / (2^a M)} = e^{2 pi i k'' s / 2^a}`. This is exactly the `N' = 2^a`
problem of Sections 2–5, which returns `s mod 2^a` in `a <= n` rounds. The collimation
modulo `M` is distribution-free (Section 4(a)); producing one aligned batch costs the
same `2^{O(sqrt n)}`.

**(ii) `s mod M`.** Collimate labels modulo `2^a` and subtract, leaving labels divisible
by `2^a`: `k = 2^a k'`, phase `e^{2 pi i 2^a k' s / (2^a M)} = e^{2 pi i k' s / M}`. This
is a DCP on the odd cyclic group `Z/M`. Since `2` is invertible mod `M`, the register
automorphism `y -> 2 y (mod M)` on the second register maps a copy of this source for `s`
to a copy for `2 s mod M` (a counted modular-multiplication permutation, `poly(n)` gates;
it is a genuine bijection of `Z/M`). Applying it `j` times yields sources for `2^j s`.
For each `j = 0..K`, `K = ceil(log2 M)`, run the range-reduction sieve (Kuperberg 2005
Algorithm 2 steps 1–3: pair qubits whose labels are within a shrinking window `|k-l| <=
2^{m(..)}`, extract `|psi_{|k-l|}>`, which needs no power-of-two structure) to produce one
copy of `|psi_1>` for the `2^j s` source, i.e. a qubit `|0> + e^{2 pi i 2^j s / M}|1>`.
The `K+1` qubits `{ |0> + e^{2 pi i 2^j s / M}|1> }_{j=0..K}` tensor to
`sum_{z=0}^{2^{K+1}-1} e^{2 pi i z s / M} |z>`; an inverse QFT over `Z/2^{K+1}` and a
measurement return `t` with `t / 2^{K+1}` the best `(K+1)`-bit approximation to `s/M`
(standard phase estimation; `2^{K+1} >= 2M` gives enough precision), so
`s mod M = round(t M / 2^{K+1})` with probability `>= 4/pi^2`, boosted to
`1 - 2^{-Omega(n)}` by `O(n)` repetitions and majority. The range-reduction sieve's
per-stage success is the same distribution-free counting (Kuperberg 2005 Thm 3.1 /
1112.3333), and its depth is `O(sqrt n)`.

**(iii) Combine.** `s = CRT(s mod 2^a, s mod M)`, an `O(n^2)` classical step. The total
cost is a constant number of sieve families, each `2^{O(sqrt n)}`, so all Section 8
envelopes and indices are preserved; success `>= 2/3` by a union bound over the two parts
(each `>= 1 - 2^{-Omega(n)}` after majority) for `n >= 65`. For `N = 2^n` (`M = 1`) only
part (i) runs and reduces to Section 5; for odd `N` (`a = 0`) only part (ii) runs.

## 8. Charged-cost accounting (all four, jointly, every branch)

A **leaf** uses `m+1 = O(sqrt n)` source copies and `O(n^3)` gates. A **combine** on
length-`<= l0 = O(2^{sqrt n})` vectors costs, with no QRACM (Cor. 4.3): `~O(l0)` classical
time to form/sort `J_c` and the reindexing, `~O(l0)` quantum time for the counted-gate
permutations, each access paying address cost `O(sqrt n)` since `M = 2^{O(sqrt n)}`; so a
combine costs `O(2^{sqrt n} n^{O(1)})`.

Per run: `<= C = 2^{4 sqrt n}` combines (Section 6, every branch) and `<= C` leaves, i.e.
`<= C(m+1)` copies. Per round: `R = 512(n+1)` runs. Rounds/parts: `<= n` (the parity
induction) plus `O(n)` repetitions of the `K+1 = O(n)` ladder sieves in Section 7(ii), a
further `poly(n)` factor. Hence:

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
`l0 = 2^{m+1}`, `r = 2`, `A = 256(n+1)`, `C = 2^{4 sqrt n}`, `R = 512(n+1)`, the CRT split
of Section 7), on every branch, with success `>= 2/3`. `growth_index(2^{c sqrt n} n^k) =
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
via a partial last block (Section 3); and every modulus is handled by a CRT split into an
odd part (phase estimation via an invertible-automorphism ladder) and a power-of-two part
(parity induction), each using only distribution-free collimation (Section 7). An explicit
per-node and per-run cutoff (Section 6) makes every bound hold on every branch while
keeping success `>= 2/3`. Indices: `T` 1/2, `S_C` 1/2, `S_Q` 0, `Q` 1/2, `epsilon = 0`.
This matches the `2^{Theta(sqrt n)}` state of the art; it makes no claim toward
`2^{O(n^{1/3})}`.
