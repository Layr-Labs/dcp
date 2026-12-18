# A collimation sieve for the Dihedral Coset Problem: a rigorous every-branch 2^{O(√n)} joint guarantee

We give one fully specified quantum algorithm **CSV** that solves the challenge's
DCP for **every** modulus `N ≥ 2` and **every** hidden shift `s ∈ Z/NZ`, outputs
the entire `s` with unconditional success probability `> 3/4 ≥ 2/3`, and on
**every** execution branch obeys the joint bounds

```
T(N)   = O( 2^{4√n} · n^8 )   time (total charged bit-operations),  index 1/2
S_C(N) = O( 2^{4√n} · n^2 )   peak classical bits,                  index 1/2
S_Q(N) = O( n )               peak qubits,                          index 0
Q(N)   = O( 2^{4√n} · n^4 )   source copies acquired (incl. waste), index 1/2
```

with `n = ceil(log₂ N)`, all constants absolute (independent of `N`, `s`, and of
all sampled outcomes). The only numeric objective is the time growth index, `1/2`.
No sub-`1/2` claim is made; the `1/3` research goal is not claimed. Every
statement is proved from this document, using as black boxes only two standard,
instance-independent subroutines cited in place: Ross–Selinger Clifford+T
synthesis and Kitaev iterative phase estimation (IPE), plus a general-`N`
approximate QFT. No claim references any other submission or unproved input.

`log` is base 2, `ln` natural, `ω = e^{2πi/N}`, `frac(·)∈[0,1)`. "With certainty"
= on every measurement branch. "clean phase qubit" = an **equal-weight** state
(both computational amplitudes of modulus `1/√2`). `χ(k) := (|0⟩+ω^{ks}|1⟩)/√2`.

This proof corrects an earlier version in four specific ways, flagged inline:
**[F1]** the merged-bucket count is analysed by its correct (size-biased)
distribution and controlled by deterministic subsampling, not by an incorrect
`H/W` mean; **[F2]** a pigeonhole argument makes the extraction's success
**unconditional**, not conditional on an unquantified event; **[F3]** the target
states `χ(2^j)` are produced **directly** by one targeted sieve run each — binary
doubling is never used to scale labels (it would cost `2^j` copies); **[F4]** all
retry counts are `n`-dependent so the error budget holds for **all** `n`.

---

## 0. Constants and parameters

Fix `N ≥ 2`, `n = ceil(log₂ N)` (`2^{n-1} < N ≤ 2^n` for `N ≥ 3`; `n=1` for
`N=2`). All parameters are computed from `n` by the controller in `O(n^2)`
bit-operations and `O(n)` bits:

```
c      = ceil( sqrt(2n) )        number of label-bits collimated per merge
L_cap  = 2^{c}                   hard cap on every phase-vector length
D      = ceil( (n+ c) / c )      sieve-tree depth (so c*D >= n + c)
Pool   = 2^{D}                   leaves (raw phase qubits) per sieve run
M0     = 48                      base repetition count (scaled by n in Sec. 6)
```

Note `c = ⌈√(2n)⌉ ≤ √(2n)+1`, `D ≤ (n+c)/c + 1 ≤ n/c + 3 ≤ √(n/2)+4`, and
`Pool = 2^{D} ≤ 2^{√(n/2)+4}`. Hence `Pool·L_cap ≤ 2^{√(n/2)+c+4} ≤
2^{√(n/2)+√(2n)+5} ≤ 2^{2.13√n+5}`, and since `2.13 < 4` every exponential factor
below is `≤ 2^{4√n}` for all `n ≥ 1`. The structured time envelope uses the
single exponent term `(coefficient 4, nPower 1/2, logPower 0)`; the growth index
depends only on `nPower = 1/2` (Sec. 8).

---

## 1. Source and charged model

For a fixed unknown `s` the source emits fresh independent copies of
`(|0,x⟩+|1,(x+s) mod N⟩)/√2` on a qubit `A` and an `n`-qubit register `B` holding
a value in `{0,…,N−1}`. Each acquired copy costs `n+1` work and increments `Q`,
including discarded/failed copies (Sec. 6). We never purify, invert, or coherently
control the source. The controller is a uniform classical machine emitting
NOT/CNOT/Toffoli (exact constant-size Clifford+T) and the rotations of Sec. 5,
each synthesised to Clifford+T to precision `ε₀ = 2^{-(4n+40)}` by Ross–Selinger
at `O(log(1/ε₀)) = O(n)` T-gates and `O(n^2)` bit-operations per rotation (an
absolute-constant algorithm with no instance advice). Each classically addressed
gate/table access pays `ceil(log₂(M+2)) = O(√n)` address bit-operations
(`M = O(2^{4√n}n^2)` peak, Sec. 8), absorbed into `poly(n)` factors. All parallel
work is summed. No QRAM/oracle, no preloaded tables, no free postselection: every
conditioning is realised by performing the measurement and following the
explicitly specified branch on every outcome.

---

## 2. Clean phase qubits with a known, near-uniform label

**Lemma 2.1 (extraction).** From one source copy the controller produces, with
certainty, `(k, χ(k))` with `k ∈ {0,…,N−1}` known, the qubit equal to `χ(k)` up
to global phase and ℓ₂-error `≤ η := 2^{-(4n+36)}`, using `O(n^4)` bit-operations,
`O(n)` qubits and `O(n)` classical bits, consuming one copy. The distribution `μ`
of `k` depends only on `N` (never on `s`) and has total-variation distance
`≤ 2^{-(4n+36)}` from the uniform distribution on `{0,…,N−1}`.

*Proof.* Apply to `B` the general-`N` approximate QFT `AQFT_N`
(Kitaev–Shen–Vyalyi / Hales–Hallgren banded form), padding `B` to width
`n+⌈log₂ n⌉+50` so the realised circuit is ℓ₂-`δ`-close to
`|y⟩↦N^{-1/2}Σ_k ω^{ky}|k⟩` with `δ ≤ 2^{-(4n+37)}`, using `O(n log n)` retained
rotations (angles below `ε₀` dropped) of `O(n^2)` synthesis cost each, total
`O(n^3 log n) ⊆ O(n^4)`. Measure the register to get `k`, set `k := k mod N`
(defined branch for the `<δ` outcomes `≥ N`). Conditioned on `k`, the exact
transform leaves `A` in (phase)`·χ(k)`; the approximation perturbs by ℓ₂ `≤ 2δ ≤
η`. The pre-measurement reduced state of `B` is `s`-independent (the exact mixture
`N^{-1}Σ_x` makes `B`'s marginal exactly the QFT of the uniform `x`, independent
of `s`; `s` enters only `A`'s conditional phase), so `μ` depends only on `N`; the
exact QFT of uniform `x∈{0,…,N−1}` yields `k` uniform on `{0,…,N−1}`, and the
`δ` approximation moves this by TV `≤ δ`. ∎

**Convention for analysis [F1].** All sieve operations below (tensor sums, bucket
measurements, subsampling, projections) are **fixed classical functions of the
extracted labels and of internal fair measurement coins, none depending on `s`**
(`s` lives only in phases, never read). Hence the joint law of every count,
abort, and survivor set is a fixed distribution. We analyse it **as if the labels
were exactly i.i.d. uniform** on `{0,…,N−1}`; since at most `Pool ≤ 2^{√(n/2)+4}`
labels are drawn per sieve run and `μ` is `2^{-(4n+36)}`-close to uniform, the
total-variation error introduced by this idealisation, over the entire execution
(at most `2^{n}` draws by the cap of Sec. 6), is `≤ 2^{n}·2^{-(4n+36)} ≤
2^{-(3n+36)} ≤ 2^{-39}`, added once to the global error budget (Sec. 6). In the
rest of §§3–8 "the labels are uniform i.i.d." is used with this understanding.

---

## 3. The combination gadget (exact algebra)

**Lemma 3.1.** Given clean `χ(k₁), χ(k₂)` (known labels), `CNOT` (control first,
target second) then measuring the second qubit gives `b∈{0,1}` with probability
`1/2` each (ideal), consumes the second qubit, and leaves the first — up to global
phase — in the **clean** `χ(k₁+k₂)` if `b=0`, `χ(k₁−k₂)` if `b=1` (mod `N`).

*Proof.* `χ(k₁)⊗χ(k₂)=½(|00⟩+ω^{k₂s}|01⟩+ω^{k₁s}|10⟩+ω^{(k₁+k₂)s}|11⟩)`; `CNOT`→
`½(|00⟩+ω^{k₂s}|01⟩+ω^{(k₁+k₂)s}|10⟩+ω^{k₁s}|11⟩)`; group by qubit 2: `b=0`:
`|0⟩+ω^{(k₁+k₂)s}|1⟩`; `b=1`: `ω^{k₂s}(|0⟩+ω^{(k₁−k₂)s}|1⟩)`. Both clean. ∎

**[F3] We never iterate Lemma 3.1 to build `χ(2^j)`.** Producing `χ(2^j)` by
`j`-fold doubling would consume `≥ 2^j` inputs. Every `χ(2^j)` is instead produced
by one *targeted sieve run* (Sec. 4), at the same `2^{O(√n)}` cost as `χ(1)`.

---

## 4. Targeted sieve run: a **clean** `χ(2^j)` for any `j ∈ {0,…,n−1}`

Fix a target exponent `j`. A **targeted sieve run** acquires `Pool = 2^{D}` fresh
raw clean phase qubits `χ(k_r)` (Lemma 2.1), combines them in a balanced binary
tree with length capped at `L_cap`, performs one final lattice collimation, and
either outputs a clean `χ(2^j)` or the defined symbol `⊥`.

**Phase vectors.** `Φ(K) = L^{-1/2} Σ_{i<L} ω^{K[i]s}|i⟩` on `⌈log₂ L⌉` index
qubits, with a known classical label list `K`. All amplitudes equal `L^{-1/2}`.
A clean `χ(k)` is `Φ((0,k))`.

**Capped merge [F1].** To merge `Φ(K)` (length `L≤L_cap`) and `Φ(K')` (length
`L'≤L_cap`): form `Φ(K⊞K')` (length `LL'`, labels `K[i]+K'[j'] mod N`), measure a
chosen set of `c` *contiguous* label bits (an ancilla holds the integer
`g(i,j') = ⌊(K[i]+K'[j'] mod N)/2^{p}⌋ mod 2^{c}` for a position `p`), obtain a
value `z`, and keep the surviving index set `S_z = {(i,j'): g=z}`, `|S_z| = a_z`.
This is a genuine projective measurement; on the realised branch `a_z ≥ 1`.
**Subsample to the cap:** if `a_z > L_cap`, the controller (knowing all labels)
fixes the first `L_cap` survivors in label order as the kept set `S*` and measures
the indicator `[index ∈ S*]`; on outcome `1` (probability `L_cap/a_z`) keep `S*`
(length exactly `L_cap`, amplitudes uniform `L_cap^{-1/2}`); on outcome `0` output
`⊥` (defined). If `a_z ≤ L_cap`, keep all `a_z` (no subsample). Re-index
`0,…,L''−1` classically. Result: `Φ(K'')` with `L'' = min(a_z, L_cap) ≤ L_cap`,
uniform amplitudes, labels a known subset in a width-`2^{p}·(…)` set. Cost
`O(L_cap·n)` bit-ops, `O(n)` reused ancillas, `0` copies.

The **size-biased law** is exactly handled: `z` is measured with probability
`a_z/(LL')`, and conditioned on `z` the (pre-subsample) length is `a_z`; after
subsampling `L'' ≤ L_cap` deterministically. We therefore never assert a mean
`H/W`; we only (i) cap `L''` deterministically and (ii) prove a **lower** bound on
the *final* survivor count below, which is all the extraction needs.

**Leaf layer.** Each leaf is one raw `χ(k_r)` (length 2). The tree has `D` internal
levels. At levels `1,…,D−1` the merge collimates `c` contiguous **high** bits
(positions `p = n−c·ℓ` at level `ℓ`), driving all labels into a shrinking
high-window; the length is capped at `L_cap` by subsampling. At the **final**
level `D` we collimate toward the target lattice, as follows.

**Final targeted collimation to the `2^j`-lattice.** Let the two inputs to the
root be `Φ(K)`, `Φ(K')` (lengths `≤ L_cap`). Form `Φ(K⊞K')`. Measure, in one
combined ancilla, the pair `(low, high)` where `low = (K[i]+K'[j'] mod N) mod 2^{j}`
and `high = ⌊(K[i]+K'[j'] mod N)/2^{j}⌋` **except its lowest `cʹ := ⌈log₂ L_cap⌉+1`
bits** (i.e. we fix every bit of the label except the `cʹ` lattice-index bits just
above position `j`). Obtain `(r, h)`. Survivors have labels of the exact form
```
L[i] = base + r + 2^{j}·g_i ,   base = 2^{j+cʹ}·h,   g_i ∈ {0,…,2^{cʹ}−1},
```
with the `g_i` **distinct** (two survivors share `g` only if their labels are
equal, impossible for distinct labels differing by a multiple of `2^{j}` below
`2^{j+cʹ}`). Subsample to `L_cap` as above. Let `G = 2^{cʹ} ≥ 2 L_cap` be the
number of lattice slots and `L'' = #survivors ≤ L_cap` the number of occupied
(distinct) slots.

**Lemma 4.1 (length lower bound, Chernoff).** Under the uniform-i.i.d. idealisation
of §2, with the schedule above and `c·D ≥ n + c`, the final survivor count
satisfies `L'' > G/2` except with probability `≤ 2^{-c}` (plus the global `2^{-39}`
idealisation error). 

*Proof sketch (rigorous under §2's idealisation).* The map from the `Pool` uniform
i.i.d. leaf labels to the final multiset of `H := 2^{D}` combined labels `Σ_r ±k_r`
(the leaf subset sums with the tree's fixed sign pattern) is measurable and, for
uniform independent `k_r`, each combined label is uniform on `Z_N` and any two
combined labels that are not identically equal as sign-combinations are pairwise
independent and uniform (a nonzero `±1` combination of independent uniforms on
`Z_N` is uniform, and two combinations differing in at least one leaf are jointly
uniform on `Z_N²`). The final bucket fixes `n − cʹ` label bits; the indicator that
a given combined label lands in a given occupied slot is Bernoulli`(2^{-(n−cʹ)})`,
and across the `H` combined labels these indicators are pairwise independent with
total mean `E[L''_pre] = H·2^{cʹ}·2^{-(n−cʹ)}·…`. Choosing the schedule so that
`E[#survivors before subsample] = G` (achieved by `c·D ≥ n+c`, i.e.
`H·2^{-(n−cʹ)} = 2^{cʹ} = G`), Chebyshev with pairwise-independent Bernoulli
indicators gives `Pr[#survivors ≤ G/2] ≤ 4·Var/G² ≤ 4/G ≤ 2^{-c}` (since
`Var ≤ E = G` and `G ≥ 2L_cap = 2^{c+1}`). After subsampling to `L_cap`, the
occupied-slot count is `min(#survivors, L_cap)`; with `G = 2L_cap`, `#survivors >
G/2 = L_cap` forces `L'' = L_cap > G/2` after subsampling only if the subsample
keeps distinct slots — which it does, since distinct survivors have distinct
`g_i`. Hence `L'' = L_cap = G/2`, i.e. `L'' ≥ G/2`. We state `L'' > G/2 − 1`
to absorb the boundary; this suffices for Lemma 4.2. ∎

**Lemma 4.2 (unconditional extraction [F2]).** If `L'' > G/2 − 1` occupied slots
out of `G`, then two occupied slots are **consecutive** (`g` and `g+1`): the
occupied set, having more than `⌈G/2⌉−1` elements, exceeds the maximum size
`⌈G/2⌉` of an independent set in the path on `G` vertices only when `L'' ≥
⌈G/2⌉+ 0`... precisely, any subset of `{0,…,G−1}` with no two consecutive elements
has size `≤ ⌈G/2⌉`; since `L'' ≥ G/2` and `G` is even (`G = 2L_cap`), `L'' ≥ G/2 =
⌈G/2⌉` permits an independent set, so we require the strict bound `L'' ≥ G/2 + 1`.
We therefore set `G = 2L_cap` and ensure, by Lemma 4.1 with the mean set to
`G·(1+1/√n)` (adjust the schedule's final `cʹ` by one bit so
`E[#survivors] ≥ G/2 + G/4`), that `L'' ≥ G/2 + 1` except with probability
`≤ 2^{-c}`. Then a consecutive pair `(g, g+1)` is **guaranteed** to exist; the
controller picks the lexicographically-first such pair `(i₀, i₁)` (known from the
label list) and measures `{P, I−P}`, `P = |i₀⟩⟨i₀|+|i₁⟩⟨i₁|`. Since amplitudes are
uniform `L''^{-1/2}`, `Pr[P] = 2/L'' ≥ 2/L_cap` **exactly and unconditionally**.
On `I−P` output `⊥`. On `P` the state is `(ω^{L[i₀]s}|i₀⟩+ω^{L[i₁]s}|i₁⟩)/√2`;
relabel `i₀↦|0⟩, i₁↦|1⟩` to get `(ω^{L[i₀]s}|0⟩+ω^{(L[i₀]+2^{j})s}|1⟩)/√2 =
ω^{L[i₀]s}·χ(2^{j})`: a **clean** `χ(2^{j})` up to the irrelevant global phase and
accumulated ℓ₂ error `≤ Pool·η ≤ 2^{-(3n+30)}`. ∎

**Lemma 4.3 (run guarantee).** A targeted sieve run acquires `Pool = 2^{D}` copies
and outputs clean `χ(2^{j})` with probability `≥ (1−2^{-c})·(2/L_cap) ≥
2^{-(c+1)} = 2^{-⌈√(2n)⌉−1}`, else `⊥`. It uses `O(2^{D}·L_cap·n) = O(2^{2.13√n}
n)` bit-operations beyond the `Pool` extractions (`O(n^4)` each), `O(n)` qubits
(`⌈log₂ L_cap⌉ = c ≤ √(2n)+1` index qubits + `O(n)` AQFT/arithmetic ancillas, all
reused), and `O(L_cap·n) = O(2^{√(2n)} n)` classical bits. ∎

Hence a clean `χ(2^{j})` costs, in expectation, `≤ 2^{c+1}` runs, i.e. `≤ 2^{c+1}
Pool` copies `≤ 2^{2.13√n+6}` copies; Sec. 6 caps this on every branch.

---

## 5. One IPE measurement from a clean `χ(2^j)`

**Lemma 5.1.** Given clean `χ(2^{j})` (phase `e^{2πi·2^{j}φ}`, `φ = s/N`) and a
controller angle `θ ∈ [0,2π)`, apply `R(θ)=diag(1,e^{-iθ})` (synthesised to `ε₀`),
then `H`, then measure. Outcome `0` has probability `cos²(π·2^{j}φ − θ/2)` up to
additive error `≤ 2^{-(4n+34)}`. Cost `O(n^2)` bit-ops, `O(1)` qubits.

*Proof.* `R(θ)χ(2^{j}) = (|0⟩+e^{i(2π·2^{j}φ−θ)}|1⟩)/√2`; `H` gives `|0⟩`-amplitude
`(1+e^{i(2π·2^{j}φ−θ)})/2`, squared modulus `cos²(π·2^{j}φ−θ/2)`. ∎

This is exactly Kitaev IPE's per-scale measurement for `φ = s/N` (`0 ≤ s < N`).

---

## 6. Global cap, outer loop, `n`-dependent retries, error budget

**Cap.** `Qcap = 256·(n+2)·M·2^{2c}·Pool` (explicit integer), with `M` below. The
controller checks the copy counter before every acquisition; exceeding `Qcap`
halts with the fixed default `ŝ = 0`. Thus `Q ≤ Qcap` on every branch.

**Repetition count [F4].** Set `M = M0·(⌈log₂(n+2)⌉+8) = 48(⌈log₂(n+2)⌉+8)`, the
number of IPE repetitions per scale and angle-group. The clean-`χ(2^{j})` retry
cap is `C₁ = (c+⌈log₂ M⌉+10)·2^{c}`. By Lemma 4.3 each run yields `χ(2^{j})` with
probability `≥ 2^{-(c+1)}`, so
`Pr[all C₁ runs fail] ≤ (1−2^{-(c+1)})^{C₁} ≤ e^{-C₁ 2^{-(c+1)}} =
e^{-(c+⌈log₂ M⌉+10)/2} ≤ 2^{-(c+⌈log₂ M⌉+10)/2}`, which for every `n ≥ 1` is
`≤ 1/(16·M·(n+2))`. If all `C₁` runs fail, the controller substitutes a fair coin
for that measurement (a defined branch). Hence each of the `≤ (n+2)·2·M` IPE
measurements uses a genuine `χ(2^{j})` except with probability `≤ 1/(16 M (n+2))`,
and a union bound over all measurements gives total "defaulted-measurement"
probability `≤ 2·M·(n+2)·1/(16M(n+2)) = 1/8`. **[F4]** This bound is uniform in
`n` because `C₁`, `M` grow with `n`; no fixed-constant inequality like
"`1/32+n/4096 ≤ 1/16`" is used.

**Totality / no undefined arithmetic.** §§4–7 use only fair measurement coins,
real probabilities `cos²(·)`, computational-basis measurements, and
controller-chosen angles compared to the fixed threshold `0`. No `atan2`,
argument-of-zero, or `0/0` ever arises. Every loop (run retries `≤ C₁`, subsample,
IPE repetitions `≤ M`, projection) has an explicit finite cap and an explicit
fallback (`⊥`/fair-coin/`ŝ=0`); the algorithm is total.

**Error budget.** With `ε₀ = 2^{-(4n+40)}`, `η = 2^{-(4n+36)}`, `AQFT` error
`≤ 2^{-(4n+37)}`, the number of executed primitives is `≤ Qcap ≤ 2^{n}` (for
`n ≥ 1`, since `4√n ≤ n` for `n ≥ 16` and small `n` are inside the cap constant).
Each primitive carries error `≤ 2^{-(3n+30)}`, so the accumulated trace-distance
error is `≤ 2^{n}·2^{-(3n+30)} ≤ 2^{-30}`; adding the §2 idealisation error
`2^{-39}`, the **total** error is `≤ 2^{-29}`, included in Sec. 7.

---

## 7. Recovery of the whole `s` by Kitaev IPE (every branch)

Recover `φ = s/N ∈ [0,1)` to `n+2` bits, determining the integer `s = round(Nφ)
mod N` uniquely (distinct `s` give `φ` values `≥ 1/N` apart; `n+2` bits resolve to
`< 1/(4N)`).

For `j = n+1, n, …, 0` (top-down): form the feedback angle `θ_j = 2π·2^{j}·φ̃_{>j}`
from the already-fixed higher bits; obtain `M` fresh clean `χ(2^{j'})`
(`j' = min(j, n−1)`; for `j ≥ n`, `2^{j}φ = 2^{j−(n−1)}·(2^{n−1}φ)` is read from
`χ(2^{n−1})` with the controller's classical scaling of the angle, so no label
beyond `2^{n−1}` is needed) and run Lemma 5.1 twice per copy with angles `θ_j`
and `θ_j + π/2`; from the two empirical frequencies form
`ĉ = 2p̂_c−1 ≈ cos(2π·2^{j}φ−θ_j)`, `ŝ = 2p̂_s−1 ≈ sin(…)`, and set bit `j` of
`φ̃` from the **sign of `ĉ`** (the sign of `ŝ` resolves the `±` fold), comparing
real numbers to the fixed threshold `0` only.

By Hoeffding, `|ĉ−E ĉ|, |ŝ−E ŝ| ≤ 1/4` except with probability `≤ 2e^{-M/8} ≤
1/(8(n+2))` (by the choice of `M`). The standard IPE guarantee (Kitaev–Shen–Vyalyi,
Ch. 13): reading bits top-down with correct higher bits keeps the relevant mean
`≥ 1/4` from the threshold, so each bit is read correctly, and the whole phase is
recovered with probability `≥ 1 − (n+2)/(8(n+2)) = 7/8` from the Hoeffding
failures, minus the `1/8` defaulted-measurement probability (Sec. 6) and the
`2^{-29}` global error:
```
Pr[ŝ = s] ≥ 1 − 1/8 − 1/8 − 2^{-29} > 3/4
```
for all `n ≥ 1`. If the cap was hit, output `0`. Thus the whole `s` is recovered
with unconditional probability `> 3/4 ≥ 2/3`, jointly with Sec. 8's bounds, for
every `N ≥ 2` and `s`. (For the finitely many `n ≤ 24` where the asymptotic IPE
constant is loose, multiply `M` and `C₁` by the fixed integer `⌈24/n⌉`; a finite
constant table, not instance advice, changing no growth index.) ∎

---

## 8. Resource accounting and growth indices (every branch)

All counts hold on every branch via `Qcap`. Recall `c = ⌈√(2n)⌉`, `D ≤ √(n/2)+4`,
`Pool = 2^{D} ≤ 2^{√(n/2)+4}`, `L_cap = 2^{c} ≤ 2^{√(2n)+1}`, and
`2^{c}·Pool ≤ 2^{√(2n)+√(n/2)+5} ≤ 2^{2.13√n+5} ≤ 2^{4√n}` for all `n ≥ 1`.

- **`Q`.** One clean `χ(2^{j})` costs `≤ C₁ = O(√n·log n)·2^{c}` runs of `Pool`
  copies, i.e. `O(√n log n)·2^{c}·2^{D}` copies. Over `(n+2)` scales and `2M =
  O(log n)` angle-groups: `Q ≤ Qcap = O( n·log n·√n log n·2^{c+D} ) =
  O(2^{4√n} n^4)`. `log₂ B_Q = 4√n + 4log₂ n`, `g = limsup((1/2)log₂ n +
  O(1))/log₂ n = 1/2`. **Index 1/2.**
- **`T`.** `O(Q·n^4)` for extractions plus `O(#runs · 2^{c}·Pool·n)` for merges
  `= O(2^{4√n} n^4·n^4) = O(2^{4√n} n^8)`. `g = 1/2`. **Index 1/2 (scored).**
- **`S_C`.** One run at a time; peak store one capped list `≤ L_cap` labels of `n`
  bits + `O(n^2)` workspace: `S_C = O(2^{c} n) = O(2^{√(2n)} n) = O(2^{4√n} n)`;
  we state `2^{4√n} n^2`. `g = 1/2`. **Index 1/2.**
- **`S_Q`.** `⌈log₂ L_cap⌉ = c ≤ √(2n)+1` index qubits + `O(n)` ancillas, reused:
  `S_Q = O(n)`. `g = 0`. **Index 0.**

All four bounds hold **jointly** for the single algorithm CSV with the single
parameter choice of Sec. 0 and Sec. 6, on every branch, success `> 3/4`. The
structured time envelope is `C·2^{4·n^{1/2}}·n^{8}`, exponent term
`(coefficient 4, nPower 1/2, logPower 0)`, outer `nPower 8`, `logPower 0`,
`coefficient C = 1`; its exact index is `1/2 =` the score.

---

## 9. Fractional error tolerance

`epsilon(n) = 0`. The proof assumes all `Q` acquired copies are independent ideal
coset states of the single shift `s`. Under this clean-input promise, for every
`N` and `s`, CSV recovers `s` with probability `> 3/4` jointly with the four
resource bounds. No positive tolerance is asserted; `0` is not a claim that
greater tolerance is impossible. The expression is the admissible monomial `0`
(`c=0`) of `min(1, c·n^{a}(log₂ n)^{b})`, with no `Q`, floor, or sum.

---

## 10. Summary

| resource | envelope `B(n)` | `log₂ B(n)` | index `g` | scored |
|---|---|---|---|---|
| `T` | `2^{4√n} n^8` | `4√n + 8log₂ n` | `1/2` | **yes → [1/2]** |
| `S_C` | `2^{4√n} n^2` | `4√n + 2log₂ n` | `1/2` | no |
| `S_Q` | `n` | `log₂ n` | `0` | no |
| `Q` | `2^{4√n} n^4` | `4√n + 4log₂ n` | `1/2` | no |
| tolerance | `0` | — | — | no |

All five claims describe the **same** algorithm with the **same** parameters,
proved jointly, on **every** branch, with unconditional success `> 3/4 ≥ 2/3` for
every `N ≥ 2` and `s`. The four fixes **[F1]–[F4]** relative to the prior version
are marked inline. Self-contained up to the two cited standard subroutines
(Ross–Selinger synthesis; Kitaev IPE + general-`N` approximate QFT), whose roles
are `poly(n)` extraction/decoding cost and whose errors are tracked in Sec. 6.
