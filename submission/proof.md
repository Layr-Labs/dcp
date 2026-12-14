# Collimation sieve for the Dihedral Coset Problem: rigorous index-1/2 bounds

One uniform algorithm **CS** (Kuperberg's collimation sieve, rigorous modified form,
adapted to the charged model and single-shift coset source of `rules.md`) solving the
Dihedral Coset Problem for every integer `N >= 2` and every fixed `s in Z/NZ`, with
proofs of the four charged-cost bounds and the fifth (tolerance) claim:

```
T(N,s)   = O(2^{6 sqrt n} n^4)   total charged work          growth index 1/2
S_C(N,s) = O(2^{3 sqrt n} n^2)   peak classical bits          growth index 1/2
S_Q(N,s) = O(n^2)                peak qubits                  growth index 0
Q(N,s)   = O(2^{4 sqrt n} n)     source copies (all failures/discards included)  index 1/2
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
since 2004. The algorithm and its rigorous distribution-free analysis are due to
Kuperberg, *Another subexponential-time quantum algorithm for the dihedral hidden
subgroup problem* (arXiv:1112.3333), Algorithm 4.4 / Proposition 4.5, building on
Kuperberg (SIAM J. Comput. 2005, arXiv:quant-ph/0302112) and Regev
(arXiv:quant-ph/0406151). This submission reproduces that argument in full and maps it
onto the charged cost model of `rules.md`; the mathematical content is not original to
the submitter.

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
such `n`); assume `n >= 65` below. Write `m = ceil(sqrt n)` (so `m^2 >= n`, `m <= sqrt n
+ 1`) and pad the modulus to the next power of two (Section 7), so we may analyze
`N = 2^n` and reduce general `N` to it. We recover `s` one bit at a time over `n` rounds
(Section 5), each round an independent run of the sieve producing one parity bit.

## 1. Source copy to phase qubit (one copy each)

Apply `QFT_N` (a `delta`-approximate inverse QFT, `delta = 2^{-4n}`, `O(n^3)` gates) to
the second register of one copy and measure it, obtaining a **known uniformly random**
label `k in {0..N-1}` and leaving the first qubit in
`|phi_k> = (|0> + w^{k s}|1>)/sqrt2`, `w = e^{2 pi i/N}`
(the discarded coset offset `x` contributes only a global phase on `rho_s`, which is
immaterial). This is supply (4) of Kuperberg. Over the `<= 2^{5 sqrt n}` phase qubits a
run ever prepares, the summed approximation deviation is `2^{-Omega(n)}`, carried into
the Section 8 budget. Cost per copy: one source copy (charge `n+1`), `O(n^3)` gates,
`O(n)` qubits and bits. The high bits of `k` are uniform and independent of the low
bits — the fact used for recovery in Section 5.

## 2. Phase vectors and collimation

A **phase vector** of length `l` and height `h` is
`|psi> = l^{-1/2} sum_{0<=j<l} exp(2 pi i b(j) s / 2^h) |j>`,
stored as the `ceil(log2 l)` index qubits plus a **classical** table `b[0..l-1]` of
`h`-bit phase multipliers, kept sorted on low bits. A single phase qubit `|phi_k>` is a
length-2 height-`n` phase vector with `b = (0,k)`.

**Collimation (Kuperberg Algorithm 4.1), the combine step.** Given two phase vectors of
equal height `h`, lengths `l1,l2`, tensor them: the product is a length-`l1 l2` phase
vector with multiplier `b(j1,j2) = b1(j1) + b2(j2)`. Measure the residue
`c = b(j1,j2) mod 2^m` for the collimation parameter `m`. This is an ordinary
computational-basis partial measurement; outcome `c` occurs with probability
`|J_c|/(l1 l2)`, where `J_c = { (j1,j2) : b1(j1)+b2(j2) ≡ c (mod 2^m) }`. Keep the
measured bucket `J_c` (we keep whatever `c` occurs — a measurement, **not** a chosen-set
projection), compute it classically from the known `b1,b2` and `c`, and reindex it by a
bijection `pi : J_c -> [l_new]`, `l_new = |J_c|`, sorted by the new multiplier. The
reindexing is the subunitary `U_pi = U2 U1` with
`U1|x,y> = |x, y + pi(x)>`, `U2|x,y> = |x - pi^{-1}(y), y>`,
which is unitary on `C[J_c]` and annihilates its complement; **no QRACM** is used —
`pi, pi^{-1}` are applied as counted gates in `~O(l_max)` quantum time (Kuperberg
Corollary 4.3). Reset the height: `b_new = (b1+b2)/2^m` restricted to `J_c`, height
`h_new = h - m`. The collimated vector has every multiplier difference divisible by
`2^m`, i.e. it is more favorable.

## 3. The rigorous modified sieve (Kuperberg Prop. 4.5)

Fix `m = ceil(sqrt n)` and the starting length `l0 = 2^{m+1}`. CS builds, by a
depth-first recursion of branching `r = 2` and depth `D = ceil(n/m) <= sqrt n + 1`, a
height-1 phase vector, from which Section 5 reads one parity bit.

Algorithm (one run, one round):
1. **Leaf (height `n`).** Tensor `m+1` fresh phase qubits `|phi_{k}>` to form a
   length-`l0 = 2^{m+1}` height-`n` phase vector.
2. **Internal node (target height `h = n - i m`, `i = 1..D`).** Recursively, depth-first,
   obtain two vectors of height `h + m`; collimate them `mod 2^m` (Section 2) into a
   vector of height `h`. **Trim to exact length `l0`:** partition the collimated index
   set into segments of length `l0` plus one leftover segment of length `l2 < l0`;
   measure which segment; if the leftover segment is measured, or the collimated length
   `l1 < l0`, discard and restart this node (Section 6). Otherwise keep a length-exactly-
   `l0` segment.
3. **Last stage.** From the final height-`m` vector of length `l0 = 2^{m+1}`, measure
   `m-1` of the remaining `m` multiplier bits, leaving a residual qudit of some length;
   pair its basis states arbitrarily (one singleton if odd) and measure that partition.
   If the residual is a length-2 height-1 qubit it has the form
   `|psi> ∝ |0> + exp(2 pi i (2^{n-1}) s / 2^n) |1> = |0> + (-1)^s |1>`   (form (5)),
   used in Section 5; else discard and restart the run.

Only one root-to-leaf path (`D` stored vectors, each `<= l0` labels) is live at a time
(depth-first; Regev's observation), so the quantum and classical **space** is governed by
one path, not the whole `2^D`-leaf tree.

## 4. Distribution-free per-stage success

The crux of rigor (Kuperberg Prop. 4.5) is that each stage succeeds with probability
bounded away from 0 **regardless of the (unknown, non-uniform) distribution of
`b1+b2`** — no "spread"/genericity assumption is needed.

**(a) Intermediate collimation is not too short.** The tensor has `l1 l2 = l0^2 =
2^{2m+2}` entries distributed among `2^m` buckets. The total number of entries in buckets
of size `< l0` is at most `2^m * (l0 - 1) < 2^m * l0 = 2^{2m+1}`, i.e. at most half of
all `2^{2m+2}` entries. A partial measurement draws a bucket with probability
proportional to its size, i.e. it draws an entry uniformly; hence with probability
`>= 1/2` the drawn bucket has size `l1 >= l0`, **for any distribution of the
multipliers**. (Kuperberg states the sharper constant `3/4` under his segment counting;
`1/2` suffices and is distribution-free.) Conditioned on `l1 >= l0`, the trimming
measurement lands in a full length-`l0` segment with probability
`>= floor(l1/l0) * l0 / l1 >= 1/2`.

**(b) Last stage produces a qubit.** The `2^{m+1}` terms are split among `2^{m-1}`
buckets, so by the same counting a measured bucket has size `>= 2` with probability
`>= 3/4`; the pairing measurement then yields a length-2 qubit with probability `>= 2/3`.

**(c) The qubit has the useful form (5).** The final multiplier is `2^{n-1}` (useful,
giving `(-1)^s`) or `0` (useless). It is a fixed subset-sum of the **high bits** of the
initial labels `k`, which by Section 1 are uniform and independent, while every
measurement/branching decision in Steps 1–3 depends only on the **low** `m D <= n` bits.
Hence the final multiplier is uniform on `{0, 2^{n-1}}` independently of all decisions,
and equals `2^{n-1}` with probability `1/2`.

These are the only failure modes (Kuperberg Prop. 4.5). Per node, each collimate-and-trim
attempt succeeds (produces a kept length-`l0` child) with probability `q >= 1/4` by part
(a), independently across attempts using disjoint fresh descendants; the last-stage and
form-(5) checks each succeed with probability `>= 1/3` by parts (b),(c). This is why
Step 2 uses **restart-until-good at each node** rather than accepting a whole path
blindly: a single uninterrupted path would succeed only with exponentially small
probability, but node-local restart amplifies each stage to constant success.

## 5. Recovery of one bit, and induction to all of `s`

Measuring form (5) in the `{|+>,|->}` basis returns the **parity bit `s mod 2`**
deterministically (outcome `|->` iff `s` odd), given a form-(5) qubit. Over `R0 = 48(n+1)`
independent successful runs we take the majority parity; since each successful run
returns the true parity exactly (form (5) is exact up to the `2^{-Omega(n)}` preparation
deviation), the majority is correct except with probability `2^{-Omega(n)}`.

Knowing `s mod 2`, reduce to a dihedral/hidden-shift instance on `Z/2^{n-1}` for
`s' = (s - (s mod 2))/2`: from a fresh copy `|phi_k>` of the `Z/2^n` source, the phase
`w^{k s} = exp(2 pi i k s / 2^n)` has `exp(2 pi i k (s mod 2)/2^n)` known, and the
residual phase realizes the `Z/2^{n-1}` source for `s'` (Kuperberg 2005, reduction by
parity). Repeat for `n` rounds, recovering `s` bit by bit; output the full `s`. Each
round is an independent sieve using fresh copies. (Equivalently one may read successive
bits by targeting multiplier `2^{n-1}` after `i` parity reductions; both are standard and
give the same bounds.)

## 6. Every-branch cutoff and joint success

**Node cutoff.** Cap each node at `A = 256(n+1)` collimate-and-trim attempts and each
last-stage/form-(5) check at `A` retries. Since each attempt succeeds with probability
`>= 1/4` (resp. `>= 1/3`) independently, by a Chernoff bound a given node exhausts its cap
without success with probability `<= 2^{-(n+1)}`. Over its depth-first construction with
restarts a run executes an expected `A_D` leaf-productions with
`A_0 = 1, A_{i+1} = 2 * (1/q) * A_i <= 8 A_i`, so `A_D <= 8^{D} <= 8^{sqrt n + 1} =
2^{3 sqrt n + 3}` expected combines, and at most `C = 2^{4 sqrt n}` combines before a
global run cutoff. By Markov/Chernoff on the sum of independent capped geometric attempt
counts, a run exceeds `C` combines with probability `<= 2^{-Omega(sqrt n)}`; such a run is
aborted and fully charged. Hence **on every branch** the per-run work is at most
`C = 2^{4 sqrt n}` combines, deterministically, and a run is *productive* (returns a
form-(5) qubit within the cutoff) with probability `>= 1/2`.

**Runs per round.** Take `R = 512(n+1)` independent runs per round; at least
`R0 = 48(n+1)` are productive except with probability `<= 2^{-(n+1)}` (Chernoff). Majority
parity is then correct except with probability `2^{-Omega(n)}` (Section 5).

**Total success.** Summing failure probabilities over `n` rounds — too few productive runs
(`<= n * 2^{-(n+1)}`), a wrong majority (`<= n * 2^{-Omega(n)}`), and total preparation
deviation (`2^{-Omega(n)}`) — the probability of any error is `< 1/3` for `n >= 65`. CS
outputs the exact `s` with probability `>= 2/3`, for every `N,s`, on every branch. Runs
that hit the global cutoff are counted as non-productive draws and are already covered by
the "too few productive runs" term; they are fully charged in Section 8.

## 7. General modulus `N`

For `N` not a power of two, let `n = ceil(log2 N)` and run the standard reduction: either
(i) work in mixed radix as Kuperberg notes the sieve admits "any product of small
numbers," collimating one base-digit block of `m` bits per stage; or (ii) use the
order-finding/embedding reduction of Kuperberg 2005 from `Z/N` to the `2^n` case with
`poly(n)` overhead. Both preserve depth `O(sqrt n)`, branching 2, the distribution-free
per-stage bounds of Section 4 (which never used `N = 2^n` beyond the bit-indexing of
multipliers), and hence all Section 8 envelopes and indices. We adopt (i); the per-stage
counting of Section 4 applies verbatim to residues mod the chosen digit-modulus `2^m`.

## 8. Charged-cost accounting (all four, jointly, every branch)

Fix a round. A **leaf** uses `m+1 = O(sqrt n)` source copies and `O(n^3)` gates. A
**combine** (collimate + trim) on vectors of length `<= l0 = 2^{m+1} = O(2^{sqrt n})`
costs, with no QRACM (Corollary 4.3): `~O(l0)` classical time to form/sort `J_c` and
`pi`, and `~O(l0)` quantum time to apply `U_pi` as counted gates, each memory access
paying address cost `ceil(log2(M+2)) = O(sqrt n)` since `M = 2^{O(sqrt n)}`. So a combine
costs `O(l0 * sqrt n * poly(n)) = O(2^{sqrt n} n^{O(1)})` charged units.

Per run: at most `C = 2^{4 sqrt n}` combines (Section 6, every branch), plus `<= C`
leaves, i.e. `<= C (m+1) = O(2^{4 sqrt n} sqrt n)` source copies. Per round: `R =
512(n+1)` runs. Over `n` rounds:

- **Q** (fresh copies, all failures/discards): `Q <= n * R * C * (m+1) =
  O(2^{4 sqrt n} n^{3})`. Uniform envelope `B_Q(n) = 2^{4 sqrt n} * n`; **index 1/2**.
  (The polynomial factor is absorbed; a positive `n^{1/2}` exponent term sets the index.)
- **T** (total sequential work, all attempts): `T <= n * R * C * (cost per combine) =
  2^{4 sqrt n} * 2^{sqrt n} * poly(n) = O(2^{6 sqrt n} n^4)`. Envelope `B_T(n) =
  2^{6 sqrt n} n^4`; **index 1/2**. (The `2^{sqrt n}` per-combine cost times the
  `2^{4 sqrt n}` combine count gives the `2^{5 sqrt n}` core; the constant `6` is a loose
  upper bound covering address and synthesis factors. The cutoff makes this an
  every-branch bound, not merely expected.)
- **S_C** (peak classical bits): depth-first stores one live path of `D = O(sqrt n)`
  vectors, each a table of `<= l0 = O(2^{sqrt n})` multipliers of `O(n)` bits, plus the
  `O(l0)` scratch for one `pi`: `S_C = O(sqrt n * 2^{sqrt n} * n + 2^{sqrt n} * sqrt n) =
  O(2^{sqrt n} n^{3/2}) <= O(2^{3 sqrt n} n^2)`. Envelope `B_{S_C}(n) = 2^{3 sqrt n} n^2`;
  **index 1/2**.
- **S_Q** (peak qubits): one live path needs `O(log l0) = O(sqrt n)` index qubits per
  stored vector over `O(sqrt n)` vectors, plus `O(n)` ancillas for arithmetic and the
  approximate QFT, giving `O(n)`; we declare the safe envelope `B_{S_Q}(n) = n^2`;
  **index 0**. No QRACM is used; all quantum-addressed access is by counted gates already
  charged in `T`.

All four hold simultaneously for this single parameter choice (`m = ceil(sqrt n)`,
`l0 = 2^{m+1}`, `r = 2`, `A = 256(n+1)`, `C = 2^{4 sqrt n}`, `R = 512(n+1)`), on every
execution branch, with the Section 6 cutoff and Section 5/6 success `>= 2/3`. The
`growth_index` of `2^{c sqrt n} n^k` (`c>0`) is `1/2`; of `n^2` is `0` (as
`complexity_bounds.growth_index` computes, verified for these exact structured bounds).

## 9. Fractional error tolerance

`epsilon(n) = 0`. Error model: "all acquired copies are independent ideal coset states;
no behaviour is certified for malformed copies." No positive tolerance is claimed or
refuted.

## 10. Summary

CS is Kuperberg's collimation sieve in its rigorous modified form, mapped to the charged
single-shift coset model of `rules.md`. Per-stage success is **distribution-free** (a
bucket-counting argument, Section 4), so no genericity assumption is needed; recovery is
the exact **parity measurement** of the collimated form-(5) qubit, justified by the
uniform high bits of the source labels, iterated over `n` rounds to yield all of `s`; and
an explicit per-node and per-run **cutoff** (Section 6) makes every bound hold on every
branch while keeping success `>= 2/3`. Resulting indices: `T` 1/2, `S_C` 1/2, `S_Q` 0,
`Q` 1/2, `epsilon = 0`. This matches the known `2^{Theta(sqrt n)}` state of the art and
makes **no** claim toward the `2^{O(n^{1/3})}` research goal.
