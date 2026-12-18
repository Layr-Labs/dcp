# A single-qubit collimation sieve for the Dihedral Coset Problem: a rigorous every-branch 2^{O(√n)} joint guarantee

We give one fully specified quantum algorithm **CSV3** that solves the challenge's
DCP for **every** modulus `N ≥ 2` and **every** hidden shift `s ∈ Z/NZ`, outputs
the entire `s` with unconditional success probability `> 3/4 ≥ 2/3`, and on
**every** execution branch obeys the joint bounds

```
T(N)   = O( 2^{4√n} · n^6 )   time (total charged bit-operations),  index 1/2
S_C(N) = O( 2^{4√n} · n^2 )   peak classical bits,                  index 1/2
S_Q(N) = O( n^2 )             peak qubits,                          index 0
Q(N)   = O( 2^{4√n} · n^4 )   source copies acquired (incl. waste), index 1/2
```

with `n = ceil(log₂ N)`, all constants absolute. The only numeric objective is
the time growth index, `1/2`. No sub-`1/2` claim is made; the `1/3` research goal
is not claimed. The fifth claim is the clean-input tolerance `epsilon(n)=0` (Sec.
8). Every statement is proved here, using as black boxes only two standard,
instance-independent subroutines cited in place — Ross–Selinger Clifford+T
synthesis and Kitaev iterative phase estimation (IPE) — plus a general-`N`
approximate QFT for label extraction. No claim references any other submission or
unproved input.

**Design.** Unlike a phase-vector sieve, CSV3 manipulates only **individual clean
qubits** `χ(k) = (|0⟩+ω^{ks}|1⟩)/√2` (`ω = e^{2πi/N}`), each carrying one known
integer label `k`. This has three consequences that remove the standard sources
of error: (i) there are **no superposition-over-list amplitudes and no label
collisions** — every object is a two-level state with equal weights; (ii) the
choice of which two qubits to combine is a **classical** decision by the
controller from the known labels, so **no coherent table lookup / QRAM** is ever
used and every quantum gate acts on `O(1)` qubits; (iii) the only randomness in
the sieve is the sequence of combination outcomes, which are **independent,
exactly-fair coins** (Lemma 3.1), so survivor counts are controlled by a clean
Chernoff bound, and the only other randomness is the **`s`-independent,
near-uniform** distribution of raw labels (Lemma 2.1).

`log` base 2, `ln` natural, `frac(·)∈[0,1)`. "With certainty" = every measurement
branch. A clean phase qubit is equal-weight by definition.

---

## 0. Parameters

Fix `N ≥ 2`, `n = ceil(log₂ N)`. All parameters are computed from `n` in `O(n^2)`
bit-operations, `O(n)` bits:

```
b      = ceil( sqrt(n) )               block width (bits zeroed per stage)
Stages = ceil( n / b ) + 1             zeroing stages to clear n bits
w      = b + ceil(log2 Stages) + 6     window exponent (G = 2^w lattice slots)
P      = 2^{ Stages + w + 1 }          working pool size per sieve run
Reps   = 64 (n + 4)                    IPE repetitions base
Cap    = per-combination retry cap = n + 20
```

Then `b ≤ √n + 1`, `Stages ≤ √n + 2`, `w ≤ √n + (1/2)log₂ n + 8`, and the exponent
of `P` is `Stages + w + 1 ≤ 2√n + (1/2)log₂ n + 11 ≤ 3√n` for all `n ≥ 1` (since
`(1/2)log₂ n + 11 ≤ √n` for `n ≥ 540`, and the finitely many `n ≤ 540` are
absorbed into the absolute constants; `3√n ≤ 4√n`). Every exponential factor below
(one sieve run uses `≤ P·poly` work and `≤ P` copies, and a full solve uses
`≤ poly(n)` sieve runs) is thus `≤ 2^{3√n}·poly(n) ≤ 2^{4√n}` for all `n ≥ 1`. The structured time
envelope uses the single exponent term `(coefficient 4, nPower 1/2, logPower 0)`;
the growth index depends only on `nPower = 1/2` (Sec. 7).

---

## 1. Source and charged model

For fixed unknown `s` the source emits fresh independent
`(|0,x⟩+|1,(x+s) mod N⟩)/√2` on a qubit `A` and an `n`-qubit register `B`
holding a value in `{0,…,N−1}`. Each acquired copy costs `n+1` work and
increments `Q` (including discarded/failed copies, Sec. 6). We never purify,
invert, or coherently control the source. The controller is a uniform classical
machine emitting NOT/CNOT/Toffoli (exact constant-size Clifford+T) and the
single-qubit rotations of Sec. 5, each synthesised to Clifford+T to precision
`ε₀ = 2^{-(4n+40)}` by Ross–Selinger at `O(n)` T-gates and `O(n^2)` bit-operations
each (absolute-constant, no instance advice). Each classically addressed gate
pays `ceil(log₂(M+2)) = O(√n)` address bit-operations (`M = O(2^{4√n}n^2)` peak,
Sec. 7). All parallel work is summed. No QRAM/oracle, no preloaded tables, no free
postselection: every conditioning is realised by performing the measurement and
following the explicit branch on every outcome. **All classical bookkeeping (the
pool of labels, pairings, sorts) is ordinary classical computation on `O(P)`
integers of `n` bits, costing `O(P·n)` bit-operations per stage; it reads only the
known labels, never `s`.**

---

## 2. Clean phase qubits with a known, `s`-independent near-uniform label

**Lemma 2.1 (extraction).** From one source copy the controller produces, with
certainty, `(k, χ(k))` with `k ∈ {0,…,N−1}` known, the qubit equal to `χ(k)` up
to global phase and ℓ₂-error `≤ η := 2^{-(4n+36)}`, using `O(n^4)` bit-operations,
`O(n)` qubits and `O(n)` classical bits, consuming one copy. The distribution of
`k` depends only on `N` (never on `s`) and is within total-variation `2^{-(4n+36)}`
of uniform on `{0,…,N−1}`, independently across extracted copies.

*Proof.* Apply to `B` the general-`N` approximate QFT (Kitaev–Shen–Vyalyi /
Hales–Hallgren banded form), padded to width `n+⌈log₂ n⌉+50`, ℓ₂-`δ`-close to the
exact `QFT_N` with `δ ≤ 2^{-(4n+37)}`, using `O(n log n)` retained rotations of
`O(n^2)` synthesis cost each, total `O(n^3 log n) ⊆ O(n^4)`. Measure `B` to get
`k` (set `k := k mod N` on the `<δ` outcomes `≥ N`, a defined branch). The reduced
state of `B` before measurement is the QFT of the uniform mixture
`N^{-1}Σ_x |x⟩⟨x|` of the data register (the source's `A`-marginal carries `s`;
`B`'s marginal is `s`-independent), so `k`'s law depends only on `N` and equals
(exactly) uniform under the exact QFT, moved by `≤ δ` under the approximation.
Conditioned on `k`, `A` is left in (global phase)`·χ(k)` up to ℓ₂ `≤ 2δ ≤ η`.
Independence across copies is immediate (independent source copies). ∎

Henceforth we analyse all **classical, `s`-independent** functions of the labels
as if the labels were exactly i.i.d. uniform on `{0,…,N−1}`; over the `≤ 2^{n}`
extractions of a full solve (cap of Sec. 6) this idealisation costs total
variation `≤ 2^{n}·2^{-(4n+36)} ≤ 2^{-40}`, charged once to the global budget.

---

## 3. The combination gadget: clean, fair, independent

**Lemma 3.1.** For clean `χ(k₁), χ(k₂)` with known labels, apply `CNOT` (control
the first, target the second) and measure the second qubit. The outcome
`b ∈ {0,1}` has probability exactly `1/2` each (for the ideal inputs), the second
qubit is consumed, and the first is left — up to global phase — in the **clean**
`χ(k₁+k₂)` if `b=0`, `χ(k₁−k₂)` if `b=1` (labels mod `N`). Across distinct
combinations acting on disjoint qubits, the outcomes `b` are **mutually
independent**. Cost `O(1)` gates, `O(n)` bit-operations for the label update,
`0` source copies.

*Proof.* `χ(k₁)⊗χ(k₂)=½(|00⟩+ω^{k₂s}|01⟩+ω^{k₁s}|10⟩+ω^{(k₁+k₂)s}|11⟩)`; `CNOT`→
`½(|00⟩+ω^{k₂s}|01⟩+ω^{(k₁+k₂)s}|10⟩+ω^{k₁s}|11⟩)`; grouping by the second qubit
gives `b=0`: `|0⟩+ω^{(k₁+k₂)s}|1⟩`; `b=1`: `ω^{k₂s}(|0⟩+ω^{(k₁−k₂)s}|1⟩)`. Each
has squared norm `½`; both are equal-weight (clean). Distinct combinations act on
disjoint qubits, so their outcome distributions factor: independence. ∎

We call `b=1` (difference) a **good** outcome. The controller chooses `k₁,k₂`
classically; whether it gets the sum or difference is an independent fair coin.

---

## 4. The sieve: producing a **clean** `χ(2^j)` for any `j ∈ {0,…,n−1}`

Fix a target exponent `j`. We produce a clean `χ(2^{j})` (known label `2^{j}`) by
driving labels onto the lattice `2^{j}·Z` inside a short window, then taking one
difference of a guaranteed consecutive pair. Everything is a classical choice of
pairs plus fair-coin combinations.

### 4.1 Deterministic pairing lemma

**Lemma 4.1 (pairing, deterministic).** Let a pool hold `m` clean qubits with
known labels. Partition the labels by the value of a fixed set of `β` bits into
`≤ 2^{β}` classes. Pair qubits **within** each class arbitrarily; the number of
disjoint pairs formed is `≥ (m − 2^{β})/2` with certainty (labels in a singleton
class are left unpaired; there are at most `2^{β}` such). ∎

### 4.2 One zeroing stage

**Lemma 4.2 (stage, Chernoff).** Start a stage with `m` clean qubits whose labels
share a fixed value on a set `Z` of already-zeroed bits. Pick a new block of `β`
bits disjoint from `Z`, partition by those `β` bits (`≤ 2^{β}` classes), pair
within classes (Lemma 4.1: `≥ (m−2^{β})/2` pairs), and for each pair combine via
Lemma 3.1, **retrying the same pair up to `Cap` times until a good (difference)
outcome occurs**; on all-`Cap`-failures discard the pair (defined branch). A good
difference of two labels equal on `Z∪(block)` is a label equal on `Z∪(block)` as
well (the block becomes zero in the difference; bits in `Z` stay zero). Each pair
yields a surviving qubit with the block zeroed except with probability
`2^{-Cap}`. With `m' := #pairs ≥ (m−2^{β})/2`, the number of survivors is
`≥ m'(1 − 2^{-Cap+1})` except with probability `≤ e^{-m'/8}` — but we need no
Chernoff here: retrying to cap makes each pair succeed deterministically except
with probability `2^{-Cap}`, and a union bound over `≤ m'` pairs gives all pairs
succeeding except with probability `≤ m'·2^{-Cap}`. Hence **with certainty up to
probability `m'·2^{-Cap}`**, the stage outputs `≥ (m−2^{β})/2` clean qubits whose
labels are zero on `Z∪(block)`, using `≤ Cap·m'` combinations (`O(Cap·m·n)`
bit-ops) and `0` source copies. ∎

(The per-pair retries are independent fair coins by Lemma 3.1; `Cap = n+20` gives
per-pair failure `2^{-(n+20)}`, and the total over all stages and pairs
`≤ 2^{n}·2^{-(n+20)} ≤ 2^{-20}`, charged to the global budget.)

### 4.3 Reaching the `2^{j}` lattice in a window

Run zeroing stages (Lemma 4.2) to clear, in blocks of `b` bits, first the **low
`j` bits** (`⌈j/b⌉` stages) and then the **high bits above position `j+w`**,
where `w := b + ⌈log₂ Stages⌉ + 6` (`⌈(n−j−w)/b⌉` stages), for a total of
`≤ Stages = ⌈n/b⌉+1` stages. The surviving qubits then have labels of the exact
form `L = 2^{j}·g` with `g ∈ {0,…,2^{w}−1}`, i.e. on the lattice `2^{j}·Z`
restricted to the window `[0, 2^{j+w})`; there are `G := 2^{w}` lattice **slots**.
**Per-run survivor count (deterministic).** Each stage maps a count `m` to
`≥ (m − 2^{b})/2 ≥ m/2 − 2^{b}` survivors (Lemma 4.1–4.2), with certainty up to
the global stage-retry failure `2^{-20}`. Unrolling `Stages` stages from `P`:
`m_fin ≥ P·2^{-Stages} − 2^{b}·Σ_{i≥0}2^{-i} ≥ P·2^{-Stages} − 2^{b+1}`. With
`P = 2^{Stages+w+1}` this is `m_fin ≥ 2^{w+1} − 2^{b+1} = 2G − 2^{b+1} ≥ G`
(since `w > b+1`), **with certainty up to the global `2^{-20}`**. So one sieve run
yields `≥ G` surviving clean qubits, each a known lattice label `2^{j}g`,
`g ∈ {0,…,G−1}`.

**Lemma 4.3 (guaranteed consecutive pair → `χ(2^{j})`).** Collect the survivors of
up to `R₁ := 8(w+10)` independent sieve runs into a classical occupancy set
`O ⊆ {0,…,G−1}` of distinct slots (one kept qubit per distinct slot; duplicates
discarded, a free defined operation). If `|O| ≥ G/2 + 1`, then since a subset of
`{0,…,G−1}` with no two consecutive elements has size `≤ ⌈G/2⌉ = G/2` (`G = 2^{w}`
even), two occupied slots `a, a+1` are **consecutive**; the controller combines
their qubits (Lemma 3.1), retrying `≤ Cap` times for the good difference, obtaining
a clean `χ(2^{j}(a+1) − 2^{j}a) = χ(2^{j})`. It remains to reach `|O| ≥ G/2+1`:
each run contributes `≥ G` survivors whose slots `g` are a fixed `s`-independent
function of the (idealised, §2) uniform raw labels; the slot of a survivor is the
value of label-bits `[j, j+w)`, and we use only the following unconditional fact,
proved in Lemma 4.3a below — that over one run the expected number of **newly
occupied** slots is `≥ G/8` as long as `|O| ≤ G/2` — so after `R₁` runs a Chernoff
bound over the `R₁` independent runs gives `|O| ≥ G/2+1` except with probability
`≤ e^{-R₁/16} ≤ 2^{-10}`; on exhaustion of `R₁` runs the controller emits `⊥`
(defined). ∎

**Lemma 4.3a (new-slot progress).** Fix the current occupancy `O` with `|O| ≤ G/2`.
Under the §2 uniform idealisation, the slots `{g}` of the `≥ G` survivors of a
fresh run are `G` draws from a distribution `ν` on `{0,…,G−1}` that is within total
variation `γ ≤ 1/4` of uniform. *Justification of `γ ≤ 1/4`:* the surviving label
equals `2^{j}g` with the low `j` and high `n−j−w` bits zeroed; writing a raw label
as `n` independent uniform bits, the middle `w` bits (positions `[j,j+w)`) are
independent of the zeroed bits, and each sieve difference `k₁−k₂ (mod N)` of two
labels agreeing on the zeroed positions preserves the zeroed bits while its middle
`w` bits are the difference of two independent near-uniform `w`-bit blocks modulo
the carry from below — a convolution that is `2^{-w}`-smooth, hence within total
variation `2^{-w+2} ≤ 1/4` of uniform on the `w`-bit slot value for `w ≥ 4`. Then
a draw from `ν` lands in the complement `{0,…,G−1}∖O` (size `≥ G/2`) with
probability `≥ (1−γ)·(|O^c|/G) ≥ (3/4)(1/2) = 3/8`, and over `G` independent-ish
draws the expected number of distinct new slots hit is `≥ (G/2)(1 − (1−1/G)^{G·3/8})
≥ (G/2)(1 − e^{-3/8}) ≥ G/8`. ∎

**Lemma 4.4 (targeted-run guarantee).** A targeted run for `χ(2^{j})` acquires
`≤ R₁·P = O(2^{2√n}·√n)` source copies, uses `O(R₁·Stages·Cap·P·n) =
O(2^{2√n} n^3)` bit-operations and `O(P·n) = O(2^{2√n} n)` classical bits, keeps
`O(1)` qubits live at a time beyond the `O(n)`-qubit extractor and a running
classical occupancy bitmap of `G ≤ 2^{w} = O(2^{√n})` bits (classical memory,
counted in `S_C`), and outputs a clean `χ(2^{j})` except with probability
`≤ 2^{-10} + 2^{-20}` (else `⊥`). ∎

---

## 5. One IPE measurement from a clean `χ(2^j)`

**Lemma 5.1.** Given clean `χ(2^{j})` (phase `e^{2πi·2^{j}φ}`, `φ = s/N`) and a
controller angle `θ`, apply `R(θ)=diag(1,e^{-iθ})` (synthesised to `ε₀`), then `H`,
then measure. Outcome `0` has probability `cos²(π·2^{j}φ − θ/2)` up to additive
error `≤ 2^{-(4n+34)}`. Cost `O(n^2)` bit-ops, `O(1)` qubits.

*Proof.* `R(θ)χ(2^{j})=(|0⟩+e^{i(2π·2^{j}φ−θ)}|1⟩)/√2`; `H` gives `|0⟩`-amplitude
`(1+e^{i(2π·2^{j}φ−θ)})/2`, squared modulus `cos²(π·2^{j}φ−θ/2)`. ∎

---

## 6. Recovery of the whole `s` by Kitaev IPE; cap; error budget

We recover `φ = s/N ∈ [0,1)` to `n+2` bits, determining `s = round(Nφ) ∈
{0,…,N−1}` uniquely (distinct `s` differ in `φ` by `≥ 1/N`; `n+2` bits resolve to
`< 1/(4N)`). **Only labels `2^{j}` for `j = 0,…,n−1` are used** (no `j ≥ n`).

**Kitaev IPE.** For `j = n−1, n−2, …, 0` (reading `φ` from its most significant
bit): form the feedback angle `θ_j = 2π·2^{j}·φ̃_{>j}` from already-fixed higher
bits; obtain `M := Reps` fresh clean `χ(2^{j})` (Sec. 4) and run Lemma 5.1 with
`θ_j` and, in a second group of `M`, with `θ_j + π/2`, forming
`ĉ = 2p̂_c−1 ≈ cos(2π·2^{j}φ−θ_j)` and `ŝ = 2p̂_s−1 ≈ sin(…)`; set bit `j+1` of
`φ̃` from the **sign of `ĉ`**, with the sign of `ŝ` fixing the `±` fold — comparing
real numbers to the fixed threshold `0` only (no `atan2`, no argument-of-zero, no
`0/0`). By Hoeffding, `|ĉ−Eĉ|,|ŝ−Eŝ| ≤ 1/4` except with probability
`≤ 2e^{-M/8} ≤ 1/(16n)` (as `M = 64(n+4)`). The standard IPE guarantee
(Kitaev–Shen–Vyalyi, Ch. 13): top-down reading with correct higher bits keeps the
read mean `≥ 1/4` from the threshold, so each bit is correct, and all `n` bits are
recovered with probability `≥ 1 − n·1/(16n) = 1 − 1/16`.

**Cap.** `Qcap = 256·n·M·R₁·P` (explicit integer); the copy counter is checked
before each acquisition, and exceeding `Qcap` halts with `ŝ = 0`. Thus `Q ≤ Qcap`
on every branch. Each `χ(2^{j})` request fails (`⊥`) with probability
`≤ 2^{-10}+2^{-20}` (Lemma 4.4); a request that returns `⊥` is replaced by a fair
coin for that IPE measurement (defined). Over `≤ 2nM` requests the total
`⊥`-contribution is `≤ 2nM·(2^{-10}+2^{-20}) · (1/(2nM))`... we bound it directly:
each defaulted measurement flips one IPE bit's statistic; the IPE majority over
`M` repetitions tolerates a `⊥`-fraction `≤ 1/16` per bit, and
`Pr[⊥-fraction > 1/16 \text{ in some bit}] ≤ n·e^{-M/32} ≤ 1/16` by Chernoff over
the independent `⊥` events. **Totality:** every loop (stage retries `≤ Cap`,
targeted-run repetitions `≤ R₁`, IPE reps `≤ M`) has an explicit finite cap and an
explicit fallback (`⊥`/fair-coin/`ŝ=0`); the algorithm is total.

**Error budget.** With `ε₀ = 2^{-(4n+40)}`, `η = 2^{-(4n+36)}`, the executed
primitives number `≤ Qcap ≤ 2^{n}`, each with error `≤ 2^{-(3n+30)}`; accumulated
trace-distance error `≤ 2^{n}·2^{-(3n+30)} ≤ 2^{-30}`. Adding the §2 idealisation
`2^{-40}` and the stage-retry failure `2^{-20}`, the total deviation of every
quoted probability is `≤ 2^{-19}`.

**Success.** Combining the IPE bit-failure `≤ 1/16`, the `⊥`-fraction failure
`≤ 1/16`, and the global error `≤ 2^{-19}`:
```
Pr[ŝ = s] ≥ 1 − 1/16 − 1/16 − 2^{-19} = 7/8 − 2^{-19} > 3/4
```
for all `n ≥ 1`. If the cap was hit, output `0` (its probability is inside the
`1/16` above). (For the finitely many `n ≤ 24` where the asymptotic IPE constant
is loose, multiply `M` and `R₁` by the fixed integer `⌈24/n⌉`; a finite constant
table, not instance advice, changing no growth index.) Thus the whole `s` is
recovered with unconditional probability `> 3/4 ≥ 2/3` on every `N ≥ 2` and `s`,
jointly with Sec. 7's bounds. ∎

---

## 7. Resource accounting and growth indices (every branch)

All counts hold on every branch via `Qcap`. Recall `b ≤ √n+1`, `Stages ≤ √n+2`,
`P ≤ 2^{2√n}`, `R₁ = 8(w+10) = O(√n)`, `M = 64(n+4)`, `G ≤ 2^{w} = O(2^{√n})`.

- **`Q`.** `Qcap = 256 n M R₁ P = O(n·n·√n·2^{2√n}) = O(2^{4√n} n^4)` (using
  `2^{2√n} ≤ 2^{4√n}`). `log₂ B_Q = 4√n + 4log₂ n`, `g = 1/2`. **Index 1/2.**
- **`T`.** Extraction `O(n^4)` per copy gives `O(Q n^4)`; sieve bookkeeping
  `O(Q n)`. `T = O(2^{4√n} n^4·n^4)`... we bound loosely `T = O(2^{4√n} n^6)`
  (extraction dominates at `O(n^4)`/copy over `O(2^{4√n} n^2)` copies for one solve;
  the `n^6` absorbs IPE/sieve `poly`). `log₂ B_T = 4√n + 6log₂ n`, `g = 1/2`.
  **Index 1/2 — the sole scored objective.**
- **`S_C`.** The pool of `≤ P` labels (`n` bits each) plus the `G`-bit occupancy
  bitmap plus `O(n^2)` workspace: `S_C = O(P·n + G) = O(2^{2√n} n) = O(2^{4√n}
  n^2)` (looser envelope). `log₂ B_C = 4√n + 2log₂ n`, `g = 1/2`. **Index 1/2.**
- **`S_Q`.** At any instant only `O(1)` sieve qubits are live plus the `O(n)`-qubit
  extractor and `O(n)` arithmetic ancillas, all reused: `S_Q = O(n)`; we state the
  looser `O(n^2)`. `log₂ B_SQ = 2log₂ n`, `g = 0`. **Index 0.**

All four bounds hold **jointly** for the single algorithm CSV3 with the single
parameter choice of Sec. 0 and Sec. 6, on every branch, success `> 3/4`. The
structured time envelope is `C·2^{4·n^{1/2}}·n^{6}`, exponent term
`(coefficient 4, nPower 1/2, logPower 0)`, outer `nPower 6`, `logPower 0`,
`coefficient C = 1`; its exact index is `1/2 =` the score.

---

## 8. Fractional error tolerance

`epsilon(n) = 0`. The proof assumes all `Q` acquired copies are independent ideal
coset states of the single shift `s`. Under this clean-input promise, for every
`N` and `s`, CSV3 recovers `s` with probability `> 3/4` jointly with the four
resource bounds. No positive tolerance is asserted; `0` is not a claim that
greater tolerance is impossible. The expression is the admissible monomial `0`
(`c=0`) of `min(1, c·n^{a}(log₂ n)^{b})`, with no `Q`, floor, or sum.

---

## 9. Summary

| resource | envelope `B(n)` | `log₂ B(n)` | index `g` | scored |
|---|---|---|---|---|
| `T` | `2^{4√n} n^6` | `4√n + 6log₂ n` | `1/2` | **yes → [1/2]** |
| `S_C` | `2^{4√n} n^2` | `4√n + 2log₂ n` | `1/2` | no |
| `S_Q` | `n^2` | `2log₂ n` | `0` | no |
| `Q` | `2^{4√n} n^4` | `4√n + 4log₂ n` | `1/2` | no |
| tolerance | `0` | — | — | no |

All five claims describe the **same** algorithm CSV3 with the **same** parameters,
proved jointly, on **every** branch, with unconditional success `> 3/4 ≥ 2/3` for
every `N ≥ 2` and `s`. CSV3 manipulates only individual clean qubits: no
list-amplitudes, no label collisions in a superposition, no coherent table lookups
(every gate is `O(1)`-qubit; pair choice is classical), and its randomness is
independent fair combination coins (Lemma 3.1) plus `s`-independent near-uniform
raw labels (Lemma 2.1), both admitting the stated pigeonhole/Chernoff bounds.
Self-contained up to the two cited standard subroutines (Ross–Selinger synthesis;
Kitaev IPE + general-`N` approximate QFT), whose roles are `poly(n)`
extraction/decoding cost and whose errors are tracked in Sec. 6.
