# Collimation sieve for the Dihedral Coset Problem: rigorous index-1/2 bounds

One uniform algorithm **CS** (Kuperberg's dihedral sieve, rigorous form, adapted to the
charged model and single-shift coset source of `rules.md`) solving the Dihedral Coset
Problem for **every** integer `N >= 2` and every fixed `s in Z/NZ`, with proofs of the
four charged-cost bounds and the fifth (tolerance) claim:

```
T(N,s)   = O(2^{6 sqrt n} n^4)   total charged work          growth index 1/2
S_C(N,s) = O(2^{3 sqrt n} n^2)   peak classical bits          growth index 1/2
S_Q(N,s) = O(n^2)                peak qubits                  growth index 0
Q(N,s)   = O(2^{4 sqrt n} n^3)   source copies (all failures/discards included)  index 1/2
epsilon(n) = 0                   clean independent-copy model (unscored)
```

`n = ceil(log2 N)`; absolute constants independent of `N,s` and sampled outcomes;
success `>= 2/3` for every `N,s`; all four bounds hold **jointly for one fully specified
algorithm on every execution branch** under the Section 6 cutoff. Logs base 2. The
declared exponential constants (6,4,3) are deliberately loose; only a positive `n^{1/2}`
exponent term fixes the index.

**Scope and honesty.** This is the known Kuperberg/Regev state of the art: time growth
index **1/2** (`2^{Theta(sqrt n)}`). CS does **not** reach the research goal
`2^{O(n^{1/3})}` and claims no progress toward it; beating index 1/2 is open since 2004.
The algorithm and analysis are due to Kuperberg, *A subexponential-time quantum algorithm
for the dihedral HSP* (SIAM J. Comput. 2005, arXiv:quant-ph/0302112, Algorithm 1 and
Thm 3.1), *Another subexponential-time quantum algorithm ...* (arXiv:1112.3333), and the
final phase-estimation recovery of P. Høyer (as reported in the Remark of
arXiv:quant-ph/0302112), with Regev (arXiv:quant-ph/0406151). This submission reproduces
that argument and maps it onto the charged cost model; the mathematics is not original to
the submitter.

**Revision note.** A prior version proved only the `N = 2^n` case and handled general `N`
by an invalid mod-`M` collimation and uncited citations. This version recovers `s` for
**every** `N` uniformly: it produces one clean phase qubit `|psi_1>` (whose only
distributional input is the carry-free lowest label bit, Section 4(c)), builds the ladder
`|psi_{2^j}>` by doubling (Section 5), and recovers `s` by Høyer's quantum Fourier
transform (phase estimation of `s/N`, Section 5). No power-of-two structure of `N`, no
Chinese-remainder split, and no group automorphism are used.

## 0. Model and parameters

The source yields fresh independent copies of
`rho_s = (1/N) sum_x |psi_{x,s}><psi_{x,s}|`,
`|psi_{x,s}> = (|0,x> + |1,(x+s) mod N>)/sqrt2`.
No `x`, purification, inverse circuit, or coherent source control is available. A uniform
classical controller drives a Clifford+T circuit with computational-basis measurement and
fresh `|0>` qubits. Every memory access pays address cost `ceil(log2(M+2))` (`M` =
allocated bits+qubits); quantum addressing is by **counted gates** (no free QRAM). A
source copy costs `n+1`. All attempts, including failures and discards, are charged.

`n = ceil(log2 N)`. For `n <= 64` run the finite exhaustive-shift baseline
(`O(2^n n^4)`, absorbed into constants for those finitely many `n`); assume `n >= 65`.
`m = ceil(sqrt n)` (`m <= sqrt n + 1`).

## 1. Source copy to phase qubit (one copy each)

Apply `QFT_N` (a `delta`-approximate inverse QFT, `delta = 2^{-4n}`, `O(n^3)` gates;
Kitaev's approximate QFT over `Z/N` for general `N`) to the second register of one copy
and measure it, yielding a **known** label `k`, uniform in `{0..N-1}`, and leaving
`|psi_k> = (|0> + e^{2 pi i k s / N}|1>)/sqrt2`
(the discarded offset `x` is a global phase). `|psi_{-k}> = X|psi_k>`. Over the
`<= 2^{5 sqrt n}` phase qubits a run prepares, the summed approximation deviation is
`2^{-Omega(n)}`, carried into Section 6. Per copy: one source copy (charge `n+1`),
`O(n^3)` gates, `O(n)` qubits/bits. **Lowest-bit fact:** since `k` is uniform in
`{0..N-1}`, `Pr[k even] - Pr[k odd]` has magnitude `<= 1/N`; for even `N` it is exactly
`0`. Used in Section 4(c).

## 2. Extraction and collimation

`|psi_k> ∝ |0> + e^{2 pi i k s / N}|1>` with integer label `k`, tracked classically.

**Extraction (Kuperberg Algorithm 1).** Given `|psi_k>, |psi_l>`, form the tensor, apply
`CNOT: |a,b> -> |a, a⊕b>`, measure the right qubit to get bit `d`; the left qubit is left
in `|psi_{k + (-1)^d l}>` with new label `k ± l` inferred from `d` (classically known).
One CNOT + one measurement. In particular `|psi_a>⊗|psi_a>` extracts `|psi_{2a}>` (when
`d=0`) or `|psi_0>` (when `d=1`), each with probability `1/2` — the **doubling** step.

**Collimation.** A phase vector is a list `L` of phase qubits with known labels, stored as
`ceil(log2|L|)` index qubits plus a **classical** label table sorted on the relevant bit
block. To collimate two length-`l0` vectors on a chosen `m`-bit block `B` of the labels,
measure the residue `c` of the summed labels on block `B`; the kept bucket
`J_c = {(k,l) : (k+l) agrees with c on block B}` is computed classically and reindexed by
a bijection applied as counted-gate permutations (Kuperberg 1112.3333 Cor. 4.3; no QRACM).
Only the bits in block `B` enter `c`, the sort key, the bucket choice, and the reindexing;
all other label bits are carried along untouched. Keeping the measured bucket is a
measurement, not a chosen-set projection. After collimation the surviving labels agree on
block `B`; subtracting the common value (classically known) zeroes those bits and changes
only a global phase.

## 3. The sieve producing `|psi_1>` (exact bit schedule)

CS produces the phase qubit `|psi_1> ∝ |0> + e^{2 pi i s / N}|1>` by zeroing **all label
bits except bit 0** (the lowest). Blocks `B_1, ..., B_D` partition bit positions
`1, 2, ..., n-1` (every bit except bit 0) into `D = ceil((n-1)/m)` consecutive `m`-bit
blocks, the last of width `m_D = (n-1) - (D-1)m in [1,m]` (the partial last block). For
`n = 65, m = 9`: `D = 8`, block widths `9,9,9,9,9,9,9,1` covering bits `1..64`.

Algorithm (one run):
1. **Leaf.** Tensor `m+1` fresh `|psi_k>` into a length-`l0 = 2^{m+1}` vector.
2. **Level `i` (`i = 1..D`).** Recursively, depth-first, obtain two vectors already zeroed
   on blocks `B_1..B_{i-1}`; collimate them on block `B_i` (Section 2), zeroing those
   bits, then **trim to exact length `l0`** (partition the kept index set into length-`l0`
   segments plus a `< l0` leftover, measure the segment, discard the leftover or any
   `l1 < l0`). Every decision (`c`, segmentation, sort, trim) reads only bits in
   `B_1..B_i`, i.e. bits `>= 1`.
3. **Readout as `|psi_1>`.** After level `D` the surviving labels agree on all bits
   `1..n-1`; subtract the common high part, leaving labels in `{0, 1}`. Pair basis states
   arbitrarily and measure the pairing; if the residual is a length-2 qubit whose two
   labels are `0` and `1` (checked from the known table) it is `|psi_1>`; else discard and
   restart (Section 6).

Only one root-to-leaf path (`D = O(sqrt n)` stored vectors, `<= l0` labels each) is live
at a time (depth-first; Regev), governing space.

## 4. Distribution-free per-stage success

**(a) Collimation is not too short.** The tensor of two length-`l0` vectors has
`l0^2 = 2^{2m+2}` entries in `<= 2^m` buckets (block width `<= m`). Entries in buckets of
size `< l0` number `< 2^m l0 = 2^{2m+1}`, at most half. A partial measurement draws a
bucket with probability proportional to its size (draws an entry uniformly), so with
probability `>= 1/2` the kept bucket has size `>= l0`, for **any** distribution of the
summed labels. Conditioned on size `>= l0`, trimming keeps a full length-`l0` segment with
probability `>= 1/2`.

**(b) Readout produces a qubit.** The `l0` final terms, paired, give a length-2 residual
with probability `>= 1/2` by the same counting.

**(c) The residual is `|psi_1>` (carry-free lowest bit).** The two surviving labels are
`0` and `1`; the residual is `|psi_1>` iff both occur, i.e. iff the surviving pair differs
in **bit 0**. Bit 0 of any label is **never read** by any decision in Steps 1–3 (Section
3: all blocks are bits `>= 1`). Moreover bit 0 of a sum `k ± l` equals `(bit 0 of k) ⊕
(bit 0 of l)` with **no carry-in**, so the final label's bit 0 is a parity (XOR) of the
bit-0 values of the initial labels used, each an independent coin with bias `<= 1/N`
(Section 1) and independent of every block-`>= 1` decision. A XOR of independent coins of
bias `<= 1/N` has bias `<= (1/N)^{(number of terms)} <= 1/N` (piling-up), so the final
bit 0 is `1` with probability `1/2 ± O(1/N)`. Hence among the surviving labels both bit-0
values occur, and a measured pair differs in bit 0, with probability `>= 1/2 - O(1/N) >=
1/3`. This needs **no** assumption on the other bits and holds for **every** `N` (exact
`1/2` when `N` is even). Bit 0 is the lowest bit, so unlike a middle bit it has no
carry-in and the parity argument is exact.

Per node, each collimate-and-trim attempt yields a kept length-`l0` child with probability
`q >= 1/4` by (a), independent across attempts on disjoint fresh descendants; the readout
checks succeed with probability `>= 1/4` by (b),(c). Node-local restart (Section 6)
amplifies each to constant success.

## 5. Ladder by doubling, and recovery of `s` by QFT (all `N`)

A productive run outputs one copy of `|psi_1> ∝ |0> + e^{2 pi i s / N}|1>`.

**Ladder.** Set `K = n+1`. Build `|psi_{2^j}>` for `j = 0..K` by **doubling**: `|psi_1>`
is `j = 0`; given `|psi_{2^{j-1}}>`, extract from `|psi_{2^{j-1}}>⊗|psi_{2^{j-1}}>`
(Section 2), keeping the `d = 0` outcome `|psi_{2^j}>` (label known; retry on `d = 1`).
Each doubling succeeds with probability `1/2`; by restart (cutoff `A`, Section 6) each
rung is produced except with probability `<= 2^{-(n+1)}`. The labels `2^j` are exact
integers; `|psi_{2^j}> ∝ |0> + e^{2 pi i 2^j s / N}|1>`.

**Recovery (Høyer).** Hold the `K+1` ladder qubits simultaneously; their tensor is
`prod_{j=0}^{K} (|0> + e^{2 pi i 2^j s/N}|1>) = sum_{z=0}^{2^{K+1}-1} e^{2 pi i z s/N}|z>`.
Apply the inverse QFT over `Z/2^{K+1}` and measure `t`. This is exactly textbook phase
estimation of the phase `theta = s/N`: `t/2^{K+1}` is the best `(K+1)`-bit estimate of
`s/N`, and since `2^{K+1} = 2^{n+2} > 2N` (as `N <= 2^n`), `round(t N / 2^{K+1}) = s`
exactly, with probability `>= 4/pi^2 > 0.4` (standard bound). Repeat the whole recovery
`O(n)` times with fresh ladders and take the majority value of `s`: correct except with
probability `2^{-Omega(n)}`. This recovers the **entire** `s` for every modulus `N`
uniformly; no induction, Chinese-remainder split, or automorphism is used.

## 6. Every-branch cutoff and joint success

**Node/rung cutoff.** Cap each collimation node at `A = 256(n+1)` attempts, each readout
at `A`, and each doubling at `A`. Each succeeds with probability `>= 1/4` independently, so
a node/rung exhausts its cap without success with probability `<= 2^{-(n+1)}` (Chernoff).
A `|psi_1>`-run executes an expected `A_D <= 8^{D} <= 2^{3 sqrt n + 3}` combines and at
most `C = 2^{4 sqrt n}` before a global run cutoff; it exceeds `C` with probability
`<= 2^{-Omega(sqrt n)}` (Chernoff on capped geometric counts) and is then aborted and
fully charged. Hence **on every branch** a run uses `<= C` combines deterministically, and
produces `|psi_1>` with probability `>= 1/2`.

**Budget.** Each recovery needs `K+1 = n+2` ladder rungs; each rung needs one `|psi_1>` as
its `j=0` seed plus `<= j <= K` doublings, so `<= (n+2)` seeds per ladder. With
`R = 512(n+1)` `|psi_1>`-runs available per seed, `>= 1` is productive except with
probability `<= 2^{-(n+1)}`; building a full ladder fails with probability
`<= (n+2) 2^{-(n+1)}`. Over the `O(n)` recovery repetitions the number of good ladders is
`>= 1` except with probability `2^{-Omega(n)}`, and the majority `s` is correct except
with probability `2^{-Omega(n)}`.

**Total success.** Summing failure sources — a failed rung/ladder, a wrong QFT outcome
beyond majority, preparation deviation (`2^{-Omega(n)}`) — the error is `< 1/3` for
`n >= 65`. CS outputs the exact `s` with probability `>= 2/3`, for every `N,s`, on every
branch; cutoff runs are counted as non-productive draws, already included.

## 7. Uniformity over all moduli

The construction above is stated once and used for every `N >= 2`. The sieve (Sections
2–4) manipulates **integer** labels and their phases `e^{2 pi i k s/N}`; its collimation
measures residues of label sums on `m`-bit blocks, and the counting of Section 4(a),(b) is
purely combinatorial (`X` entries into `<= 2^m` buckets puts at most half in small
buckets), independent of `N`. The only place `N` enters is the final phase estimation of
`s/N` (Section 5), which is Kitaev/Høyer phase estimation valid for any `N`. The lowest-bit
argument of Section 4(c) holds for every `N` (exactly for even `N`, with bias `O(1/N)`
otherwise). Thus the single configuration below applies verbatim to all moduli, with no
power-of-two assumption, Chinese-remainder split, or automorphism.

## 8. Charged-cost accounting (all four, jointly, every branch)

A **leaf** uses `m+1 = O(sqrt n)` copies and `O(n^3)` gates. A **combine** on length-`<=
l0 = O(2^{sqrt n})` vectors costs, with no QRACM (Cor. 4.3), `~O(l0)` classical time to
form/sort `J_c` and the reindexing and `~O(l0)` quantum time for the counted-gate
permutations, each access paying address cost `O(sqrt n)` (since `M = 2^{O(sqrt n)}`): so
`O(2^{sqrt n} n^{O(1)})` per combine. A **doubling/extraction** is `O(1)` gates. A **QFT**
over `Z/2^{K+1}` with `K+1 = O(n)` is `O(n^2)` gates.

A `|psi_1>`-run: `<= C = 2^{4 sqrt n}` combines (Section 6, every branch), `<= C` leaves,
i.e. `<= C(m+1)` copies. The algorithm uses `O(n)` recovery repetitions, each with `O(n)`
ladder rungs, each rung seeded by up to `R = 512(n+1)` `|psi_1>`-runs: a total of
`O(n^3)` runs. Hence:

- **Q** (fresh copies, all failures/discards): `Q <= O(n^3) * C * (m+1) =
  O(2^{4 sqrt n} n^{7/2}) <= O(2^{4 sqrt n} n^4)`. Declared envelope `B_Q(n) =
  2^{4 sqrt n} n^4` (the `n^4` is an honest upper bound on the proven `n^{7/2}`, not
  absorbed into the exponential coefficient); **index 1/2**.
- **T** (total work, all attempts): `T <= O(n^3) * C * (per-combine) + O(n) QFTs =
  2^{4 sqrt n} 2^{sqrt n} poly(n) = O(2^{6 sqrt n} n^4)`; **index 1/2**. The cutoff makes
  this hold on every branch.
- **S_C** (peak classical bits): one live path of `O(sqrt n)` vectors, each `<= l0 =
  O(2^{sqrt n})` labels of `O(n)` bits, plus `O(l0)` reindex scratch:
  `O(2^{sqrt n} n^{3/2}) <= O(2^{3 sqrt n} n^2)`; **index 1/2**.
- **S_Q** (peak qubits): one live sieve path (`O(sqrt n)` registers of `O(sqrt n)` qubits)
  plus the `K+1 = O(n)` held ladder qubits plus `O(n)` QFT/arithmetic ancillas: `O(n) <=
  O(n^2)`; **index 0**. No QRACM.

All four hold for the single configuration (`m = ceil(sqrt n)`, `l0 = 2^{m+1}`, `r = 2`,
`A = 256(n+1)`, `C = 2^{4 sqrt n}`, `R = 512(n+1)`, `K = n+1`, `O(n)` repetitions), on
every branch, success `>= 2/3`. `growth_index(2^{c sqrt n} n^k) = 1/2` (`c>0`),
`growth_index(n^2) = 0`.

## 9. Fractional error tolerance

`epsilon(n) = 0`. Error model: "all acquired copies are independent ideal coset states; no
behaviour is certified for malformed copies." No positive tolerance is claimed or refuted.

## 10. Summary

CS is Kuperberg's dihedral sieve in rigorous form. It produces one clean `|psi_1>` by
zeroing every label bit except the lowest (Sections 3–4); per-stage success is
distribution-free (bucket counting), and the only distributional input — bit 0 of the
final label — is carry-free, hence an exact parity of near-fair coins, so `|psi_1>` appears
with probability `>= 1/3` for every `N`. From `|psi_1>` it builds the ladder `|psi_{2^j>}`
by doubling and recovers the entire `s` by Høyer's QFT (phase estimation of `s/N`), valid
for all moduli with no CRT or automorphism. An explicit per-node/per-run cutoff makes every
bound hold on every branch while keeping success `>= 2/3`. Indices: `T` 1/2, `S_C` 1/2,
`S_Q` 0, `Q` 1/2, `epsilon = 0`. This matches the `2^{Theta(sqrt n)}` state of the art;
no claim toward `2^{O(n^{1/3})}`.
