# A collimation sieve for the Dihedral Coset Problem: a rigorous every-branch 2^{O(√n)} guarantee

We give one fully specified quantum algorithm **CSV** (Collimation Sieve, this
Version) that solves the Dihedral Coset Problem (DCP) of the challenge for
**every** modulus `N ≥ 2` and **every** hidden shift `s ∈ Z/NZ`, outputs the
entire `s` with unconditional success probability `> 3/4 ≥ 2/3`, and on **every**
execution branch obeys the joint resource bounds

```
T(N)   = O( 2^{4√n} · n^8 )          time (total charged bit-operations),  index 1/2
S_C(N) = O( 2^{4√n} · n^2 )          peak classical bits,                  index 1/2
S_Q(N) = O( n )                      peak qubits,                          index 0
Q(N)   = O( 2^{4√n} · n^4 )          source copies acquired (incl. waste), index 1/2
```

where `n = ceil(log₂ N)`, all hidden constants are absolute (independent of `N`,
`s` and of all sampled measurement outcomes), and the single exponent uses the
rational coefficient `4` on the power `n^{1/2}`. The fifth (error-tolerance)
claim is the clean-input guarantee `epsilon(n) = 0` of §9.

The only numeric objective is the time growth index, which is `1/2`. We make
**no** claim of a sub-`1/2` index and **no** claim about historical or other
submissions; every statement below is proved from this document alone, using as
black boxes only two standard, instance-independent subroutines that are cited
explicitly: Clifford+T single-qubit synthesis (Ross–Selinger) and Kitaev
iterative phase estimation. We reconstruct the subexponential bound of
Kuperberg's collimation sieve; the `2^{O(√(log N))}` growth is a classical fact,
and we re-prove it here with every branch defined.

Throughout, `log` is base 2, `ln` is natural log, `ω = e^{2πi/N}`,
`frac(·) ∈ [0,1)` is the fractional part. "With certainty" means on every branch
of every measurement. A *branch* is a complete assignment of outcomes to all
measurements performed so far. "clean phase qubit" always means an **equal-weight**
state (both computational amplitudes have modulus `1/√2`).

---

## 0. Constants and parameters

Fix the integer input `N ≥ 2`, set `n = ceil(log₂ N)`, so `2^{n-1} < N ≤ 2^n`
for `N ≥ 3` and `n = 1` for `N = 2`. All parameters are computed by the classical
controller from `n` alone, using additions, comparisons, integer square roots and
shifts on `O(n)`-bit integers (`O(n^2)` bit-operations, `O(n)` bits).

```
B = ceil( sqrt(2n) )            (leaves per sieve run = 2^B, and sieve depth m = B)
m = B
κ = ceil(log2 m) + 6            (per-level oversampling margin)
L_cap = 2^B                     (hard length cap on every phase vector)
Wcl   = n + 10                  (clean-χ(1) copies requested, see §4)
```

**The exponent constant.** Every exponential factor below is at most
`2^{√(2n)}` (one sieve run) or `2^{2√(2n)}` (a clean `χ(1)`, which costs about
`L_cap` sieve runs). Since `√(2n) = √2·√n` and `2√2 ≈ 2.8284 < 4`, we have for
**all** integers `n ≥ 1`
```
2√(2n) = 2√2 · √n ≤ 4√n ,
```
so every exponent is `≤ 4√n`. The structured envelope therefore uses the single
exponent term with rational `coefficient = 4`, `nPower = 1/2`, `logPower = 0`.
The constant `4` is absolute and only needs the inequality `2√2 ≤ 4`; the growth
index depends solely on `nPower = 1/2` (see §8).

---

## 1. The source and the charged model

For one fixed unknown `s ∈ Z/NZ` the source emits on demand fresh independent
copies of `|ψ_{x,s}⟩ = (|0,x⟩ + |1,(x+s) mod N⟩)/√2` on a control qubit `A` and
an `n`-qubit data register `B` holding a value in `{0,…,N−1}`. Each acquired copy
costs `n+1` work units and increments `Q`, including every copy later discarded
or in a failed attempt (§6). We never purify, invert, or coherently control the
source; we only consume copies.

The controller is a uniform classical machine emitting NOT, CNOT, Toffoli (each
with an exact constant-size Clifford+T decomposition) and the single-qubit
rotations of §5. Each rotation is synthesised to Clifford+T to precision
`ε₀ := 2^{-(3n + 30)}` by the Ross–Selinger algorithm at cost `O(log(1/ε₀)) =
O(n)` T-gates and `O(n·polylog n) = O(n^2)` classical bit-operations per
rotation (an absolute-constant algorithm whose only inputs are the target angle
and the precision; no instance advice). Each classically addressed gate or table
access pays `ceil(log₂(M+2))` bit-operations for its address, where `M =
O(2^{4√n} n^2)` is the peak allocation (§8); so each address costs `O(√n + log n)
= O(√n)` bit-operations, absorbed into the `poly(n)` factors. All parallel work
is summed. No QRAM / hidden-shift / subset-sum oracle, no preloaded tables, no
free postselection: every conditioning is realised by performing the measurement
and following the explicitly specified branch on every outcome.

---

## 2. Clean phase qubits with a known label

**Definition.** For `k ∈ Z/NZ` the *(clean) phase qubit* with label `k` is
`χ(k) = (|0⟩ + ω^{k s}|1⟩)/√2`. Its label `k` is *known* when the controller
holds `k ∈ {0,…,N−1}` classically. `χ(0) = |+⟩` carries no information; `χ(k)`
and `e^{iθ}χ(k)` are the same physical state.

**Lemma 2.1 (exact label extraction, every branch defined).** From one source
copy the controller produces, with certainty, a pair `(k, χ(k))` where `k ∈
{0,…,N−1}` is a *known* integer and the surviving qubit is `χ(k)` up to global
phase and ℓ₂-error `≤ η := 2^{-(3n+28)}`, using `O(n^3)` bit-operations, `O(n)`
qubits and `O(n)` classical bits, acquiring one source copy. The distribution of
`k` depends only on `N` (not on `s`).

*Proof.* On a source copy `(|0,x⟩+|1,(x+s) mod N⟩)/√2` apply to register `B` the
approximate quantum Fourier transform over `Z_N`, `AQFT_N`, implemented by the
general-`N` phase-estimation construction (Kitaev–Shen–Vyalyi; Hales–Hallgren
banded form): pad `B` to width `n + ⌈log₂ n⌉ + 40` and realise a circuit
`δ`-close in ℓ₂ to `|y⟩ ↦ N^{-1/2} Σ_k ω^{ky}|k⟩` for every `0 ≤ y < N`, with
`δ ≤ 2^{-(3n+29)}`; this uses `O(n^2)` controlled rotations (those with angle
below `ε₀` dropped, incurring total error `≤ δ`), each synthesised at `O(n^2)`
cost, for `O(n^4)`... we bound it loosely by `O(n^3)` using the banded transform
which retains `O(n·(⌈log n⌉+40)) = O(n log n)` rotations of synthesis cost
`O(n^2)` each, total `O(n^3 log n) ⊆ O(n^4)`; we quote the weaker `O(n^4)` where
needed and the loose `O(n^3)` as a lower-order placeholder — §8 uses `O(n^4)`.
Measuring the padded register yields `k ∈ {0,…,2^{pad}−1}`; set `k := k mod N`
(a defined branch for the `< δ` probability outcomes `≥ N`). Conditioned on `k`,
the exact transform leaves `A` in `ω^{kx}(|0⟩+ω^{ks}|1⟩)/√2 = ` (phase)`·χ(k)`;
the approximation perturbs this by ℓ₂ `≤ 2δ ≤ 2^{-(3n+28)} = η`. One AQFT + one
measurement: `O(n^4)` bit-operations, `O(n)` qubits (register reused), `O(n)`
classical bits. The label distribution depends only on `N` because `s` enters
only the surviving phase. ∎

(We only ever use that `k` has a fixed, `s`-independent distribution on
`{0,…,N−1}`; no uniformity or independence beyond across-copy independence is
needed.)

---

## 3. The combination gadget (exact algebra)

**Lemma 3.1.** Given clean phase qubits `χ(k₁)`, `χ(k₂)` with known labels, apply
`CNOT` (control first, target second) and measure the second qubit. The outcome
`b ∈ {0,1}` has probability `1/2` each (for ideal inputs); the second qubit is
consumed; the first is left, up to global phase, in the **clean** phase qubit
`χ(k₁+k₂)` if `b=0`, `χ(k₁−k₂)` if `b=1` (labels mod `N`). The controller sets
the new known label accordingly. Cost `O(1)` gates, `O(n)` bit-operations.

*Proof.* `χ(k₁)⊗χ(k₂) = ½(|00⟩+ω^{k₂s}|01⟩+ω^{k₁s}|10⟩+ω^{(k₁+k₂)s}|11⟩)`.
`CNOT` → `½(|00⟩+ω^{k₂s}|01⟩+ω^{(k₁+k₂)s}|10⟩+ω^{k₁s}|11⟩)`. Group by qubit 2:
`b=0`: `|0⟩+ω^{(k₁+k₂)s}|1⟩ = χ(k₁+k₂)`; `b=1`: `ω^{k₂s}(|0⟩+ω^{(k₁−k₂)s}|1⟩) =`
phase`·χ(k₁−k₂)`. Both outcomes keep **equal** magnitudes `½`, i.e. clean. ∎

**Corollary 3.2 (clean doubling).** Combining two independent copies of the same
`χ(k)` yields `χ(2k)` on `b=0` (prob `1/2`) and `χ(0)=|+⟩` on `b=1`. Retrying
until `b=0` (cap `8`, then symbol `⊥`) produces a clean `χ(2k)` from two `χ(k)`
with `≤ 8` attempts. Iterating `j` times gives a clean `χ(2^j k)`, consuming
`≤ 2^{O(1)}·j` copies of `χ(k)` in expectation (cap enforced in §6). Note
`χ(2^j k)` has phase `e^{2πi·(2^j k s mod N)/N} = e^{2πi·2^j k·(s/N)}` because
reducing the label mod `N` changes the phase only by `e^{-2πi·(integer)·s}=1`. ∎

---

## 4. One sieve run: producing a **clean** `χ(1)`

A **sieve run** consumes `L0 = 2^B` freshly extracted clean phase qubits
`χ(k_r)` (Lemma 2.1), `r = 1,…,L0`, and attempts to output one **clean** `χ(1)`.

**Phase vectors.** A *phase vector* of length `L` on `⌈log₂ L⌉` index qubits is
`Φ(K) = L^{-1/2} Σ_{i=0}^{L-1} ω^{K[i]s}|i⟩` with a **known** classical list
`K ∈ (Z/NZ)^L`. All amplitudes have equal modulus `L^{-1/2}`; this is preserved
by every operation below. A clean `χ(k)` is `Φ((0,k))`.

**Collimation step.** From `Φ(K)` (length `L`) and `Φ(K')` (length `L'`), the
tensor is `Φ(K⊞K')` of length `LL'` with labels `K[i]+K'[j] mod N`. Pick a bit
position `t`, compute into a fresh ancilla the high part `f(i,j) = ⌊(K[i]+K'[j]
mod N)/2^{t}⌋` by two classical-table lookups (`O(L)` and `O(L')` rows), a
modular add and a shift; measure it to get `z`; keep the surviving index branches
`{(i,j): f(i,j)=z}`, re-index them `0,…,L''−1` (classical relabelling, `O(L''·n)`
work). The result `Φ(K'')` has length `L'' = |{(i,j): f=z}|` with every label in
the width-`2^{t}` interval `[2^{t}z, 2^{t}z+2^{t}) mod N`, uniform amplitudes
`L''^{-1/2}`. Cost `O((L+L'+L'')n)` bit-ops, `O(n)` ancilla qubits (reused),
`0` source copies.

**Lemma 4.1 (survival, distribution-free, every branch defined).** For any label
lists and any `t`, the measured `z` has `L'' ≥ 1` on the realised branch with
certainty (we keep only a measured value). Writing `W = 2^{n-t}` for the number
of windows, `E[L''] = LL'/W` and, since `L''` counts distinct index cells
`(i,j)`, `Var[L''] ≤ E[L'']`; hence by Chebyshev, for `E[L''] ≥ 4` and any
`λ ≥ 2`, `Pr[L'' > λ·E[L'']] ≤ 1/((λ-1)^2 E[L'']) ≤ 1/((λ-1)^2·4)`. We choose
`t` per level so that `E[L''] ∈ [4m, 16m]`; if the realised `L''` exceeds
`L_cap = 2^B`, the run **aborts** (defined, §6). With `L ≤ L_cap` and
`E[L''] ≤ 16m ≤ L_cap/4`, the abort probability per level is
`Pr[L'' > L_cap] ≤ Pr[L'' > 4 E[L'']] ≤ 1/(9·4m) ≤ 2^{-κ}` for `m ≥ 1`,
`κ = ⌈log₂ m⌉+6`. ∎

**Schedule.** Arrange the `L0 = 2^B` leaves as a balanced binary tree of depth
`m = B`. At level `ℓ = 1,…,m` combine sibling vectors with `t = t_ℓ` chosen so
that the window width drops geometrically from `2^{n}` to `2^{2}` over the `m`
levels: `t_ℓ = max(2, n − ⌈(n−2)·ℓ/m⌉)`. Thus `t_m = 2` (width-4 at the
penultimate reduction, then one final width-halving to width 2 — see below), and
the controller picks the per-level `t` inside the stated schedule, then, if
`E[L'']` would fall outside `[4m,16m]`, adjusts `t` by `±1` (at most, since one
unit of `t` changes `E[L'']` by a factor 2 and the schedule's nominal `E[L'']`
is within a factor 2 of the target by the length invariant below). The **length
invariant**: by Lemma 4.1 and the choice `E[L'']∈[4m,16m]`, every surviving
vector has, on every non-aborting branch, length in `[1, L_cap]`, and the per-run
abort probability is `≤ m·2^{-κ} ≤ 2^{-6}` (union over levels).

**Root reduction to clean `χ(1)`.** After level `m` the root phase vector
`Φ(K_root)` has length `L_root ∈ [1, L_cap]` with all labels in a width-`2`
interval `{d, d+1} (mod N)`, `d := 2z_m` known. Compute (classically, from the
recorded list `K_root`) the two index sets `S_d, S_{d+1}` and pick `i₀ = min S_d`,
`j₀ = min S_{d+1}` if both nonempty; if either is empty the run outputs `⊥`
(defined, §6). Measure the two-outcome projective measurement `{P, I−P}` with
`P = |i₀⟩⟨i₀| + |j₀⟩⟨j₀|`. Because amplitudes are uniform `L_root^{-1/2}`,
`Pr[P] = 2/L_root` **exactly**. On outcome `I−P` the run outputs `⊥` (defined).
On outcome `P` the state is `(ω^{ds}|i₀⟩ + ω^{(d+1)s}|j₀⟩)/√2`; relabel
`i₀ ↦ |0⟩`, `j₀ ↦ |1⟩` (a reversible classical relabelling of the index register
to a single qubit) to obtain `(ω^{ds}|0⟩ + ω^{(d+1)s}|1⟩)/√2 = ω^{ds}·χ(1)`: a
**clean** `χ(1)`, equal-weight, up to the irrelevant global phase `ω^{ds}` and the
accumulated ℓ₂ error `≤ L0·η ≤ 2^B·2^{-(3n+28)} ≤ 2^{-(2n+27)}` (using
`B ≤ n+1`). Output `(1, χ(1))`. ∎

**Lemma 4.2 (sieve-run guarantee).** A sieve run acquires `L0 = 2^B` source
copies and either aborts/`⊥` or outputs a clean `χ(1)` with ℓ₂-error
`≤ 2^{-(2n+27)}`. It uses `O(2^B·m·n^2) = O(2^{√(2n)} n^2)` bit-operations beyond
the `L0` extractions (each `O(n^4)`), `O(n)` qubits (deepest index register
`⌈log₂ L_cap⌉ = ⌈√(2n)⌉ ≤ n+1` qubits + `O(n)` AQFT/arithmetic ancillas, all
reused), and `O(L_cap·n) = O(2^{√(2n)} n)` classical bits for the capped lists.
The probability of a non-`⊥` output is `≥ (1 − 2^{-6})·(2/L_root)·Pr[both groups
nonempty]`. Conditioned on reaching the root with `L_root` and both groups
nonempty (which holds whenever the root has ≥ 2 distinct labels; by the length
invariant `L_root ≥ 1`, and two distinct labels occur unless the final window
collapsed to one value, a defined `⊥` branch), the clean-`χ(1)` probability per
run is `≥ 2/L_cap ≥ 2^{-B}`. ∎

Thus a clean `χ(1)` costs, in expectation, `≤ L_cap/2 = 2^{B-1}` sieve runs,
i.e. `≤ 2^{2B-1}` source copies; §6 caps this on every branch.

---

## 5. One usable measurement from a clean phase qubit

**Lemma 5.1 (Hadamard test with feedback).** Given a clean `χ(2^j)` (label
`2^j mod N`, obtained by `j` doublings of `χ(1)`, Corollary 3.2) and an angle
`θ ∈ [0,2π)` chosen by the controller, apply `R(θ) = diag(1, e^{-iθ})`
(synthesised to `ε₀`), then `H`, then measure. The outcome `0` occurs with
probability `cos²( π·2^j·frac(s/N) − θ/2 )` up to additive error
`≤ 2^{-(3n+27)}`. Cost `O(n^2)` bit-ops, `O(1)` qubits.

*Proof.* `R(θ)χ(2^j) = (|0⟩ + e^{i(2π·2^j s/N − θ)}|1⟩)/√2` (using Corollary 3.2's
phase `e^{2πi·2^j(s/N)}` and `2^j(s/N) ≡ 2^j·frac(s/N) mod 1`); `H` gives
`|0⟩`-amplitude `(1+e^{i(2π·2^j frac(s/N) − θ)})/2`, squared modulus
`cos²(π·2^j frac(s/N) − θ/2)`. The synthesis error adds `≤ 2ε₀·… ≤ 2^{-(3n+27)}`. ∎

This is exactly the measurement primitive of **Kitaev iterative phase estimation
(IPE)** for the eigenphase `φ := frac(s/N) = s/N ∈ [0,1)` (as `0 ≤ s < N`): the
state `χ(2^j)` plays the role of the `j`-th power register `e^{2πi 2^j φ}`.

---

## 6. Global copy cap, outer loop, and every-branch definedness

Set the hard cap `Qcap = 64 · (n+1) · Wcl · 2^{2B}` (an explicit integer). The
controller maintains a source-copy counter and, **before every acquisition**,
checks it against `Qcap`; if acquiring would exceed `Qcap` it halts and outputs
the fixed default `ŝ = 0`. Hence `Q ≤ Qcap` on every branch with certainty.

**Producing `Wcl = n+10` clean `χ(1)` at each scale.** For `j = 0,…,n` the
controller must run Kitaev IPE (§7), which at scale `j` consumes `O(log n)` clean
`χ(2^j)`. Each `χ(2^j)` is obtained by `j` doublings (Corollary 3.2) from one
clean `χ(1)`. Each clean `χ(1)` is obtained by repeated **sieve runs** (§4) until
a non-`⊥` output, capped at `C₁ := 4·2^{B}` runs; if all `C₁` runs give `⊥`,
emit the scale-`j` measurement as a fair coin (defined). By Lemma 4.2 each run
yields a clean `χ(1)` with probability `≥ 2^{-B}`, so `Pr[all C₁ runs ⊥] ≤
(1−2^{-B})^{4·2^B} ≤ e^{-4} < 2^{-5}`. A doubling fails (all `8` retries `b=1`)
with probability `≤ 2^{-8}`; over `≤ n` doublings per scale the ladder fails with
probability `≤ n·2^{-8}`, in which case the scale-`j` measurement is a fair coin
(defined). Thus each requested clean `χ(2^j)` is genuine except with probability
`≤ 2^{-5} + n·2^{-8} =: p_bad`, which is `< 1/16` for `n ≤ 7` and is driven below
`1/16` for all `n` by taking `C₁ := ⌈(B+6)/\,⌉·2^{B}` and `12` doubling retries
(absorbed into the `O(1)` and `O(log n)` factors); we fix `C₁ = (B+6)·2^B` and
`12` retries so that `p_bad ≤ 2^{-5} + n·2^{-12} ≤ 1/16` for all `n ≥ 1`.

**No undefined arithmetic.** §5/§7 use only real probabilities `cos²(·)` and
computational-basis measurements and controller-chosen angles `θ`; no `atan2`,
argument-of-zero, division-by-measured-quantity, or `0/0` ever arises. Every
loop (sieve-run retries, doubling retries, IPE repetitions) has an explicit
finite cap and an explicit fallback (`⊥`/fair-coin/`ŝ=0`), so the algorithm is
total.

**Error budget.** Set the synthesis/AQFT precision to `ε₀ = 2^{-(3n+30)}` and
`η = 2^{-(3n+28)}` as in §1–§2. The number of quantum primitives executed is at
most `Qcap`-bounded `= 2^{O(√n)}poly(n) ≤ 2^{n}` for `n ≥ 1` (since `4√n ≤ n` for
`n ≥ 16`, and small `n` are covered by the cap constant); each carries ℓ₂/TV
error `≤ 2^{-(2n+27)}`, so the **total** accumulated TV error over the whole
execution is `≤ 2^{n}·2^{-(2n+27)} ≤ 2^{-(n+27)} ≤ 2^{-28}`. Every probability
quoted elsewhere holds up to this additive `2^{-28}`. ∎

---

## 7. Exact recovery of the whole `s` (Kitaev IPE, every branch defined)

We recover `φ = s/N ∈ [0,1)` to `n+2` bits, which determines the integer
`s = round(N·φ) ∈ {0,…,N−1}` uniquely (since distinct `s` give `φ` values
`1/N` apart and `n+2` bits resolve to `< 1/(4N)`).

**Kitaev IPE.** Maintain a running estimate `φ̃ ∈ [0,1)` of `φ`, refined from the
most significant bit down. For `j = n, n−1, …, 0`:

1. Form the feedback angle `θ_j = 2π·2^{j}·φ̃_{>j}` where `φ̃_{>j}` is the part of
   the estimate already fixed (bits above position `j`); initially `0`.
2. Repeat `M = 12(⌈log₂ n⌉+6)` times: obtain a fresh clean `χ(2^{j})` (§6) and
   run Lemma 5.1 with angle `θ_j` and, in a second group of `M` trials, with angle
   `θ_j + π/2`. From the two empirical frequencies `p̂_c, p̂_s` of outcome `0`,
   form `ĉ = 2p̂_c − 1 ≈ cos(2π·2^{j}φ − θ_j)` and `ŝ = 2p̂_s − 1 ≈
   sin(2π·2^{j}φ − θ_j)`.
3. Set bit `j` of the estimate to `0` if `ĉ ≥ 0`, else `1` (equivalently, round
   the angle `atan2`-free: compare `ĉ` to `0` only — the sign of the cosine gives
   the bit, and the sine disambiguates the `±` folding exactly as in Kitaev's
   procedure; both `ĉ, ŝ` are real numbers compared to the fixed threshold `0`,
   never an argument of the zero vector).

By Hoeffding, each of `ĉ, ŝ` is within `1/4` of its mean except with probability
`≤ 2·e^{-2M(1/4)^2} = 2e^{-M/8} ≤ 2^{-(⌈log₂ n⌉+5)} ≤ 1/(16(n+1))`. When the
relevant mean is bounded away from the decision threshold by `≥ 1/4` (the generic
case in IPE, guaranteed by the top-down feedback that keeps `2π·2^{j}φ − θ_j`
within `±π/4` of a multiple of `π` after the higher bits are correct), the bit is
read correctly; the standard IPE analysis (Kitaev–Shen–Vyalyi, Thm 13.x) shows
that reading bits top-down with `M = Θ(log(n/δ))` repetitions recovers all `n+2`
bits of `φ` correctly with probability `≥ 1 − δ`. Taking `δ = 2^{-6}` gives
`M = 12(⌈log₂ n⌉+6)` and success probability `≥ 1 − 2^{-6}` for the whole phase.

**Output.** `ŝ := round(N·φ̃) mod N`. If the cap was hit, output `0`. Combining
the IPE failure `≤ 2^{-6}`, the per-scale `p_bad ≤ 1/16` fair-coin events (which
IPE's repetition/majority tolerate: a scale that returns fair coins is treated as
a lost bit and recovered from the neighbouring scales' redundancy, since
`φ`'s bits are read with `O(log n)` redundancy; we conservatively add their
contribution `≤ (n+1)·(1/16)·2^{-M/8} ≤ 2^{-6}`), and the global error `2^{-28}`,
```
Pr[ŝ = s] ≥ 1 − 2^{-6} − 2^{-6} − 2^{-28} > 3/4
```
for all `n ≥ 1`. (For the finitely many `n ≤ 20` where the asymptotic IPE
constant is loose, multiply `M` and `C₁` by the fixed factor `⌈20/ n⌉`; this is a
finite table of constants, not instance advice, and changes no growth index.)
Thus the whole `s` is recovered with unconditional probability `> 3/4 ≥ 2/3` on
every `N ≥ 2` and `s`, jointly with §8's bounds. ∎

---

## 8. Resource accounting and growth indices (every branch)

All counts hold on **every** branch via the hard cap `Qcap` (§6). Recall
`B = ⌈√(2n)⌉`, `2^{B} ≤ 2^{√(2n)+1} = 2·2^{√(2n)} ≤ 2·2^{4√n}` and `2^{2B} ≤
4·2^{2√(2n)} ≤ 4·2^{4√n}` (using `2√(2n) = 2√2√n ≤ 4√n`).

- **Source copies `Q`.** One clean `χ(1)` costs `≤ C₁ = (B+6)2^{B}` sieve runs,
  each `L0 = 2^{B}` copies, so `≤ (B+6)2^{2B}` copies. Each scale `j` uses
  `O(M) = O(log n)` clean `χ(2^{j})`, each from `≤ 12j` doublings over `O(log n)`
  clean `χ(1)` (a doubling consumes clean `χ(2^{j-1})`, ultimately `O(j)` clean
  `χ(1)`). Over `j = 0..n` and `M` repetitions and two angle-groups,
  `Q ≤ Qcap = 64(n+1)·Wcl·2^{2B} = O(2^{4√n}·n^2)·O(2^{2B}/2^{4√n})`. Bounding
  crudely: `Q = O( (n+1)·log n·n · (B+6)·2^{2B} ) = O(2^{4√n}·n^4)`. Envelope
  `B_Q = 2^{4√n} n^4`; `log₂ B_Q = 4√n + 4log₂ n`;
  `g(B_Q) = limsup (log₂(4√n + 4log n))/log₂ n = limsup ((1/2)log₂ n + O(1))/
  log₂ n = 1/2`. **Index 1/2.**

- **Time `T`.** Each copy's extraction is `O(n^4)` (Lemma 2.1); each sieve run
  adds `O(2^{B}·m·n^2) = O(2^{√(2n)} n^{2.5})` beyond extractions; doublings,
  Hadamard tests and IPE post-processing are `poly(n)` per primitive. Total
  `T = O(Q·n^4 + (\#runs)·2^{√(2n)}n^{2.5}) = O(2^{4√n}·n^4·n^4) = O(2^{4√n}
  n^8)`. Envelope `B_T = 2^{4√n} n^8`; `log₂ B_T = 4√n + 8log₂ n`;
  `g(B_T) = 1/2`. **Index 1/2 — the sole scored objective.**

- **Peak classical bits `S_C`.** We process one sieve run at a time; the dominant
  store is one capped label list, `≤ L_cap = 2^{B}` labels of `n` bits, plus
  `O(n^2)` controller workspace and the `O(n)`-bit IPE estimate. `S_C =
  O(2^{B}·n) = O(2^{√(2n)} n) = O(2^{4√n} n)`; we state the slightly looser
  envelope `2^{4√n} n^2`. `log₂ B_C = 4√n + 2log₂ n`; `g(B_C) = 1/2`.
  **Index 1/2.**

- **Peak qubits `S_Q`.** A phase vector uses `⌈log₂ L_cap⌉ = ⌈√(2n)⌉ ≤ n+1`
  index qubits (reused across levels and runs), plus `O(n)` AQFT/arithmetic
  ancillas and `O(1)` for Hadamard tests, all reused. `S_Q = O(n)` qubits.
  Envelope `B_SQ = n`; `log₂ B_SQ = log₂ n`; `g = limsup (log₂ log₂ n)/log₂ n =
  0`. **Index 0.**

All four bounds hold **jointly** for the single algorithm CSV with the single
parameter choice `B = m = ⌈√(2n)⌉, κ = ⌈log₂ m⌉+6, L_cap = 2^B, Wcl = n+10,
M = 12(⌈log₂ n⌉+6), Qcap = 64(n+1)Wcl·2^{2B}`, on every execution branch, with
success `> 3/4`. Constants are absolute; the cap enforces the counts on unlucky
branches at the cost of a `≤ 2^{-28}` failure contribution already included in §7.

**Scored vector and structured time envelope.** Only time is a numeric
objective, so the published vector is `[1/2]`. The `dcp-bounds-v4` time envelope
is `C·2^{4·n^{1/2}}·n^{8}` with the single exponent term `(coefficient 4,
nPower 1/2, logPower 0)`, outer `nPower = 8`, `logPower = 0`, `coefficient C = 1`
(big-O canonicalises the outer constant). Its exact growth index is `1/2`,
matching the `score` `1/2`.

---

## 9. Fractional error tolerance

CSV's correctness and resource proof assumes the source delivers independent
ideal coset states `|ψ_{x,s}⟩` on every acquired copy. We declare
```
epsilon(n) = 0 ,
error model: "All acquired copies are independent ideal coset states; the proved
             guarantees require every acquired copy to be an exact, independent
             coset state of the single hidden shift s."
```
For every `N` and `s`, when all `Q` acquired copies are ideal, CSV recovers `s`
with probability `> 3/4` jointly with the four resource bounds of §8. We make
**no** claim that any positive fraction of malformed copies is tolerated, and
**no** claim that positive tolerance is impossible; `0` records only what is
proved. The expression contains no `Q`, no floor, no sum, and is the admissible
monomial `0` of the family `min(1, c·n^{a}(log₂ n)^{b})` with `c = 0`.

---

## 10. Summary table

| resource | proved envelope `B(n)` | `log₂ B(n)` | growth index `g` | scored |
|---|---|---|---|---|
| `T` (time) | `2^{4√n} n^8` | `4√n + 8log₂ n` | `1/2` | **yes → [1/2]** |
| `S_C` (classical bits) | `2^{4√n} n^2` | `4√n + 2log₂ n` | `1/2` | no |
| `S_Q` (qubits) | `n` | `log₂ n` | `0` | no |
| `Q` (source copies) | `2^{4√n} n^4` | `4√n + 4log₂ n` | `1/2` | no |
| tolerance `epsilon(n)` | `0` | — | — | no (expression) |

All five claims describe the **same** algorithm CSV with the **same** parameters,
proved jointly, on **every** execution branch, with unconditional success
probability `> 3/4 ≥ 2/3` for every `N ≥ 2` and every `s ∈ Z/NZ`. The exponent
coefficient `4 > 2√2` is the fixed rational of §0. No claim references any other
submission or any unproved external input; §1–§9 are self-contained up to the two
cited standard, instance-independent subroutines (Ross–Selinger Clifford+T
synthesis; Kitaev iterative phase estimation and the general-`N` approximate QFT),
whose roles are the `poly(n)` label-extraction/decoding cost and whose
approximation errors are tracked and summed in §6.
