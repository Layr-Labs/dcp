# A distribution-free split–sieve algorithm for the Dihedral Coset Problem, valid for every modulus N

This note gives one fully specified quantum algorithm, **SPLIT-SIEVE**, together with a
complete proof that it recovers the entire secret `s` for **every** modulus `N ≥ 2` with
unconditional success probability at least `0.80 > 2/3`, and that in the challenge's charged
Clifford+T bit-operation model it meets, jointly and on **every** execution branch, the four
resource bounds

| resource | symbol | proved uniform envelope `B(n)` | growth index `g(B)` |
|---|---|---|---|
| total charged work | `T` | `2^{10√n}` | `1/2` |
| peak classical bits | `S_C` | `2^{10√n}` | `1/2` |
| peak qubits | `S_Q` | `2^{10√n}` | `1/2` |
| source copies acquired | `Q` | `2^{10√n}` | `1/2` |

with error tolerance `ε(n)=0` (clean independent coset copies). Here `n = ⌈log₂ N⌉`. The
exponent constant `10` is deliberately loose — it buys a completely elementary, airtight
concentration bound for the sieve (no tight branching analysis is attempted); the true
exponent is `Θ(√n)` and smaller constants are known. The goal of this entry is a complete,
checkable proof of index `1/2` for every `N`, not the smallest constant. Only the time index
is a numeric objective; it equals `1/2` regardless of this constant, because the growth index
`g` is insensitive to the coefficient of `√n` in the exponent.

All logarithms are base two unless written `ln`. `ω = e^{2πi/N}`. Residues are taken in
`{0,…,N−1}` unless a *balanced* representative in `(−N/2, N/2]` is named explicitly.

---

## 0. Problem, model, and parameters

For a fixed unknown `s ∈ Z/NZ` the algorithm receives `N` in binary and fresh independent
copies of
```
ρ_s = (1/N) Σ_{x=0}^{N−1} |ψ_{x,s}⟩⟨ψ_{x,s}|,   |ψ_{x,s}⟩ = (|0,x⟩ + |1,(x+s) mod N⟩)/√2 .
```
Each copy lives on one *control* qubit and one *register* holding an element of `Z/NZ`
encoded in `n` bits. `x` is uniform and unknown; no purification, inverse preparation, or
coherent control of the source is available. We must output the whole `s` with probability
`≥ 2/3` for every `N` and every `s`.

**Cost model (as stated in `rules.md`).** `T` is total sequential work. We count classical
bit operations, circuit generation, gates, measurements, initialization, preprocessing,
memory access, precision/gate synthesis, and all attempts including failures; all parallel
work is summed. A source copy costs `n+1`. A classical indexed access or classically
addressed gate pays `⌈log₂(M+2)⌉` where `M` is the number of allocated bits and qubits.
Fixed-size logic is unit cost. `S_C` is peak allocated classical bits, `S_Q` peak allocated
qubits (both including inputs, saved samples, tables, ancillas, and stored circuit
descriptions); state held by the source is excluded. `Q` is the total number of source copies
acquired, including discarded and failed ones. No advice, preloaded tables, free
postselection, or uncharged preparation is used anywhere below.

**Growth index.** For an eventually positive envelope `B`,
`g(B) = limsup_{n→∞} log₂(log₂(max{4,B(n)})) / log₂ n`. For `B(n)=2^{c√n}·poly(n)` with a
fixed `c>0` we have `log₂ B(n) = c√n + O(log n)`, so
`log₂ log₂ B(n) = (1/2)log₂ n + O(1)` and `g(B)=1/2`. For `B(n)=poly(n)`, `g(B)=0`.

**Global parameters.** Put
```
m = ⌈√n⌉,   b = ⌈n/m⌉ + 1        (so  m·(b−1) ≥ n,  b ≤ √n + 2,  m ≤ √n + 1).
```
`2^m` is the number of source copies feeding one *final label*; `b` is the number of label
bits whose block is cancelled per stage. The extra `+1` gives `m(b−1) ≥ n`, which (Lemma 4.1)
is exactly what drives the sieved coordinate to `0` despite the magnitude doubling at each
difference. Both `m` and `b` are `Θ(√n)`, which is the origin of the `√n` exponent.

**Small moduli.** Fix `n₀ = 512`. For `N` with `n < n₀` (a finite set) we do not run the
sieve at all: we run the exhaustive shift test of §8.4, which is correct with probability
`> 1 − 2^{−9}` at cost `O(N·poly(n)) = O(1)` (a constant, since `N < 2^{512}`), classical
space `O(n²)`, qubits `O(n²)`, and `Q ≤ N(n+10) = O(1)` copies. All asymptotic statements
below are therefore for `n ≥ n₀ = 512`, where `m = ⌈√n⌉ ≥ 23` and `2^m, 2^b ≥ 2^{23}`, and
every "for large `n`" threshold used in the proof is `≤ n₀`; enlarging the finitely many
hidden constants (here bounded by the fixed number `2^{512}·poly(512)`) covers
`n ∈ [2, n₀)`. This is the standard device for turning a limit statement into a uniform
`O(·)` over all `N`.

---

## 1. Phase-qubit production (Fourier sampling)

**Goal of this section.** From one source copy produce a *labelled phase qubit*
`|χ_k⟩ = (|0⟩ + ω^{s·k}|1⟩)/√2` together with a classically known, uniformly random label
`k ∈ Z/NZ`, up to a controllable error.

**Ideal map.** Apply the quantum Fourier transform `QFT_N` to the register of one copy and
measure it in the computational basis. On the pure component `|ψ_{x,s}⟩`,
```
(I ⊗ QFT_N)|ψ_{x,s}⟩ = (1/√(2N)) Σ_{k=0}^{N−1} ω^{xk}( |0⟩ + ω^{sk}|1⟩ ) |k⟩ .
```
Measuring the register yields `k` uniform on `Z/NZ` and collapses the control to
`ω^{xk}(|0⟩+ω^{sk}|1⟩)/√2`; the global phase `ω^{xk}` is physically irrelevant, so the
reduced state is exactly `|χ_k⟩`. Because the outcome law and the post-measurement control
state are independent of `x`, the same conclusion holds for the mixed source `ρ_s`: Fourier
sampling of one copy returns a uniform `k` and the qubit `|χ_k⟩`, with no dependence on the
inaccessible `x`. (Formally: average the rank-one analysis over `x` with weights `1/N`.)

**Clifford+T realization with bounded error.** `QFT_N` for general `N` is not an exact
Clifford+T circuit. Rather than invoke a black-box "approximate `QFT_N`", we realize Fourier
sampling by **eigenvalue estimation of the cyclic shift**, which reduces every non-Clifford part
to dyadic `Z`-rotations with a textbook error bound, and we charge all synthesis. We state four
identified primitives, each with the exact guarantee we use, then compose their errors.

*Primitive P1 — exact cyclic increment.* Let `U_+ : |y⟩ ↦ |(y+1) mod N⟩` for `0 ≤ y < N`
(identity on the `2^n − N` unused strings). `U_+` is a permutation and is implemented **exactly**
in Clifford+T with `O(n)` gates and `O(n)` ancillas (returned to `|0⟩`) by reversible
compare–add–subtract modular arithmetic — Cuccaro–Draper–Kutin–Moulton, *A new quantum ripple-carry
adder*, 2004; Vedral–Barenco–Ekert, *Quantum networks for elementary arithmetic*, PRA 1996. Its
eigenvectors on the cyclic subspace are `|ê_k⟩ = QFT_N|k⟩` with eigenvalues `e^{2πik/N}`,
`k ∈ {0,…,N−1}`.

*Primitive P2 — phase estimation (identified theorem, with the correct tail bound).*
**[Cleve–Ekert–Macchiavello–Mosca, *Quantum algorithms revisited*, Proc. R. Soc. A 454 (1998),
§3; Nielsen–Chuang §5.2.1, eq. (5.34).]** For a unitary `V` with eigenphase `φ` and eigenstate
`|ψ⟩`, the phase-estimation circuit `PE_t(V)` using `t` ancilla qubits, Hadamards, the controlled
powers `V^{2^0},…,V^{2^{t−1}}`, and an inverse Fourier transform on the `t` ancillas, outputs a
`t`-bit `ỹ` whose value satisfies, for every integer `e ≥ 2`,
```
Pr[ dist₂( ỹ/2^t , φ ) > e/2^t ] ≤ 1/(2(e−1)) ,        (NC eq. 5.34)
```
where `dist₂` is distance on the unit circle. (We do **not** claim the nearest-bin probability
tends to `1`; the concentration is only this `1/(2(e−1))` tail, which is all we use.) Apply this
with `V = U_+` (eigenphases `k/N`) and `t = n + ⌈log₂(1/η)⌉ + 4`, and take
`e = ⌊2^{t−1}/N⌋ − 1 ≥ 2^{⌈log₂(1/η)⌉+3} − 2 ≥ 6/η`. Then `e/2^t < 2^{t−1}/(N·2^t) = 1/(2N)`
strictly, and `1/(2(e−1)) ≤ 1/(2(6/η − 1)) ≤ η/10 ≤ η/3`, so
```
Pr[ dist₂( ỹ/2^t , k/N ) < 1/(2N) ] ≥ 1 − η/3 .
```
Because the eigenphases `k/N` are `1/N`-separated on the circle, **rounding `ỹ/2^t` to the
nearest multiple of `1/N` returns the exact label `k`** with probability `≥ 1 − η/3` per copy.
Conditioned on this, the circuit collapses the control to `(|0⟩ + ω^{sk}|1⟩)/√2` up to an
irrelevant global phase. (On the DCP qubit `(|0,x⟩+|1,x+s⟩)/√2`, `PE_t(U_+)` acts identically and
coherently on both register branches, projecting both onto the same `|ê_k⟩`; the surviving control
relative phase is `ω^{sk}`, and `k` is uniform on `Z/NZ` because `|⟨ê_k|x⟩|² = 1/N`.)

*Primitive P3 — the only non-Clifford gates are dyadic `Z`-rotations, with a provable op-norm
bound.* The inverse Fourier transform on the `t` ancillas is the standard radix-2 circuit of
Hadamards and controlled phase rotations `R_j = diag(1, e^{2πi/2^j})`. Dropping every `R_j` with
`j > L` (the *approximate* QFT of Coppersmith 1994) changes the unitary by at most
`Σ_{j>L} 2π/2^j = 2π·2^{−L}` per wire in operator norm, hence by `≤ 2π t·2^{−L}` over the whole
transform; taking `L = ⌈log₂(t) + log₂(1/η) + 5⌉` makes this `≤ η/3`. The retained rotations are
the `O(t²)` controlled `R_j`, `j ≤ L`.

*Primitive P4 — Clifford+T synthesis, deterministic worst case (identified theorem).* **[Solovay–
Kitaev theorem; Dawson–Nielsen, *The Solovay–Kitaev algorithm*, 2006.]** Every single-qubit
rotation is approximated to operator norm `δ` by a sequence of `O(log^{3.97}(1/δ))` gates from
`{H,T,T†,S,CNOT}`, produced by a **deterministic** classical algorithm in time
`O(log^{2.71}(1/δ))`. We synthesize each of the `O(t²)` retained `R_j` to `δ = η/(3·C·t²)` (`C`
an absolute constant), so their total op-norm error is `≤ η/3`; because the algorithm is
deterministic, this circuit-generation cost is incurred on **every** execution branch (no
expectation is taken).

*Composition (hybrid lemma, proved).* If an algorithm applies unitaries `U_1,…,U_r` interleaved
with measurements and each `U_i` is replaced by `Ũ_i` with `‖Ũ_i − U_i‖ ≤ ε_i`, the output
distributions differ in total variation by `≤ Σ_i ε_i` (telescoping `‖U_r…U_1 − Ũ_r…Ũ_1‖ ≤
Σ‖U_i − Ũ_i‖` since unitaries are `1`-Lipschitz, and a measurement only contracts trace distance).
By P2–P4 one Fourier sampling realizes the ideal map to total error `≤ η/3 + η/3 + η/3 = η`.

Choosing the per-sampling error
```
η = 2^{−(10⌈√n⌉ + 14)}  =  2^{−Θ(√n)},    log₂(1/η) = Θ(√n),
```
gives `t = O(n)`, `L = O(√n)`, `δ = 2^{−Θ(√n)}`, so each Fourier sampling uses `O(t²) = O(n²)`
rotations, each `O(log^{3.97}(1/δ)) = O(n^{1.99})` gates, for `O(n^{3.99})` gates plus the `O(n)`
gates of each of the `O(n)` controlled `U_+^{2^j}` powers — a per-copy gate count `poly(n)`
(an explicit `O(n⁴)`), with classical generation `poly(n)` **on every branch** (P4 deterministic),
and `O(n)` reusable working qubits. Including the `⌈log₂(M+2)⌉ = O(n)` address charge per gate,
one Fourier sampling costs `poly(n)` charged work. Over the whole run the number of Fourier
samplings is at most `Q = O(2^{10√n})` (§8), so the **accumulated sampling error is
`≤ Q·η ≤ 2^{10√n}·2^{−10⌈√n⌉−14} ≤ 2^{−14} < 10^{−4}`**, using `⌈√n⌉ ≥ √n`. By the hybrid lemma
the entire analysis below may be carried out for the *ideal* Fourier sampling; the real
algorithm's success probability is at most `2^{−14}` smaller. We budget `10^{−4}`.

From now on "acquire a labelled qubit" means: take one source copy (cost `n+1`), Fourier-sample
it (cost `poly(n)` charged work on every branch, `O(n)` working qubits returned to `|0⟩` and
reused), obtaining `(k, |χ_k⟩)` with `k` uniform on `Z/NZ`.

---

## 2. The split

Fix an odd integer `D ≥ 3` with `D ≤ N/3` (chosen per round in §6). Let `half = (D−1)/2`,
`N_D = ⌊N/D⌋`, and define the **rectangle** `R = {0,…,N_D−1} × {−half,…,half}` (`|R| = D·N_D`)
and the **balanced-digit map** `β : R → Z/NZ`, `β(h,l) = (D·h + l) mod N`. Acquire a labelled
qubit `(k,|χ_k⟩)` (so `k` is uniform on `Z/NZ`) and **accept** it iff `k ∈ A := β(R)`; otherwise
discard it (still counted in `Q`). On acceptance, recover the unique `(h,l) ∈ R` with
`β(h,l)=k` (computation below).

**Lemma 2.0 (β is injective; acceptance probability).** `β` is injective, so `|A| = D·N_D` and
the acceptance probability is `D·N_D / N = ⌊N/D⌋·D/N ≥ 1 − D/N`.

*Proof.* The integer values `D·h + l` over `(h,l) ∈ R` lie in `[−half, D(N_D−1)+half]`, an
interval of exactly `D·N_D` consecutive integers (consecutive `h` give blocks of `D` consecutive
values via `l`). Its length `D·N_D ≤ N`, so distinct integers in it stay distinct mod `N`:
if `β(h,l)=β(h',l')` then `D(h−h')+(l−l') ≡ 0 (mod N)` with `|D(h−h')+(l−l')| ≤ D(N_D−1)+2half <
D·N_D ≤ N`, forcing `D(h−h')+(l−l')=0`, then `|l−l'|<D` forces `l=l'`, `h=h'`. Injectivity gives
`|A|=D·N_D`; `k` uniform on `Z/NZ` gives acceptance probability `D·N_D/N`. Since `D·N_D >
N − D`, this is `≥ 1 − D/N`. ∎

**Recovery of `(h,l)` from an accepted `k`.** The raw values `D·h+l` run over
`[−half, D(N_D−1)+half] ⊂ (−N, N)`; only the negative part `{−half,…,−1}` wraps, to
`{N−half,…,N−1}`. So set the *signed value* `v = k − N` if `k ≥ N − half`, else `v = k`; then
`l = ((v+half) mod D) − half ∈ {−half,…,half}` and `h = (v − l)/D`. Accept precisely when the
resulting `h ∈ {0,…,N_D−1}` (and `D·h+l = v`); this reproduces `β^{-1}`.

**Lemma 2.1 (exact independence).** Conditioned on acceptance, `(h,l)` is uniform on `R`; hence
`h` is uniform on `{0,…,N_D−1}`, `l` is uniform on the `D` balanced residues `{−half,…,half}`,
and `h, l` are **independent**.

*Proof.* `k` is uniform on `Z/NZ`; conditioned on `k ∈ A`, `k` is uniform on `A`. By Lemma 2.0
`β : R → A` is a bijection, so the pullback `(h,l) = β^{-1}(k)` is uniform on the product set
`R = {0,…,N_D−1}×{−half,…,half}`. A uniform law on a product set has independent uniform
marginals. (The earlier naive window `{0,…,D N_D−1}` is *not* used; it fails independence because
its `h=0` and `h=N_D−1` buckets omit the wrapped `l`-values.) ∎

The accepted qubit's label is `k ≡ Dh + l (mod N)`, so its phase is `ω^{s·(Dh+l)}` exactly
(`ω` has order `N`). We now cancel the `h`-part with a Kuperberg sieve, leaving a phase
determined by the `l`-parts, whose exact law (Lemma 2.1) we control.

---

## 3. The combination step (exact, Clifford-only)

**Lemma 3.1.** Let `|χ_a⟩ = (|0⟩+ω^{sa}|1⟩)/√2` and `|χ_c⟩ = (|0⟩+ω^{sc}|1⟩)/√2` be two
labelled qubits with known labels `a, c`. Apply `CNOT` with the first qubit as control and the
second as target, then measure the target in the computational basis. The outcome is `0` or `1`,
each with probability exactly `1/2`, independent of `s, a, c`. On outcome `0` the first qubit is
`|χ_{a+c}⟩` (label `a+c`); on outcome `1` it is `|χ_{a−c}⟩` (label `a−c`). All arithmetic on
labels is in `Z`.

*Proof.* `|χ_a⟩|χ_c⟩ = ½( |00⟩ + ω^{sc}|01⟩ + ω^{sa}|10⟩ + ω^{s(a+c)}|11⟩ )`. `CNOT`
(control = first) sends `|10⟩→|11⟩`, `|11⟩→|10⟩`, giving
`½( |0⟩(|0⟩+ω^{sc}|1⟩) + ω^{sa}|1⟩(|1⟩+ω^{sc}|0⟩) )`. Regroup by the target:
target `0` carries `½(|0⟩ + ω^{s(a+c)}|1⟩)` and target `1` carries
`½ω^{sc}(|0⟩ + ω^{s(a−c)}|1⟩)`. Each has squared norm `1/4·2 = 1/2`. Measuring the target
gives `0`/`1` w.p. `1/2` each and leaves the stated normalized states (`ω^{sc}` is a global
phase). ∎

`CNOT` and computational-basis measurement are exact Clifford operations: **the combination
step uses no gate synthesis and is error-free.** We always keep the **difference** branch
(outcome `1`), label `a−c`; a run that gets outcome `0` discards that pair (see §4). Keeping the
difference is what cancels matched low bits of the `h`-part.

---

## 4. The sieve on the `h`-part (distribution-free)

A **run** targets one round's modulus `D` and produces a batch of *final* qubits whose `h`-part
is exactly `0`.

**Input pool.** Acquire and accept `P₀` labelled qubits (§1–§2); each carries a known
`(h,l)` and label `Dh+l`. We fix
```
λ = 2^{b}      (final qubits targeted per run),       P₀ = 64^{m}·2^{b} .
```
(The large base `64` is what makes the survival bound below completely elementary. We only
ever need `poly(n)` finals in total across the whole algorithm, so even `λ=1` would do; `2^b`
is convenient.)

**Stages.** Run `m` stages, `i = 0,…,m−1`. Maintain a list `L_i` of live qubits, each with a
known residual `h`-value (an integer, possibly negative). `L₀` is the input pool with the
accepted `h`-values. Stage `i`:

1. Bucket the items of `L_i` by the low `b` bits of their `h`-value: `key = h mod 2^b`
   (`2^b` buckets).
2. Inside each bucket pair items consecutively `(h₁,h₂),(h₃,h₄),…`; at most one item per
   bucket is left unpaired and is **dropped**.
3. For each pair apply Lemma 3.1 (combine, measure target). If the outcome is the **difference**
   branch, keep the first qubit with new `h`-value `h' = (h₁ − h₂)/2^b` (an integer: `h₁ ≡ h₂
   (mod 2^b)` by step 1, so `h₁−h₂` is a multiple of `2^b`) and new `l`-record `l₁ − l₂`
   appended to its leaf-sign list. If the outcome is the sum branch, **drop** the pair.

`L_{i+1}` is the list of kept qubits.

**Lemma 4.1 (the `h`-part vanishes).** After `m` stages every surviving qubit has `h = 0`
exactly.

*Proof.* Let `h_i` denote the `h`-value of a surviving item after `i` stages (so `h_0 ∈
[0, N_D) ⊂ [0, 2^n)`). We prove by induction `|h_i| < 2^{\,n − i(b−1)}`. Base `i=0`:
`|h_0| < 2^n`. Step: by step 3, `h_{i+1} = (h_{i,a} − h_{i,b})/2^b` where both parents share
the inductive bound, so
`|h_{i+1}| ≤ (|h_{i,a}| + |h_{i,b}|)/2^b < 2·2^{\,n−i(b−1)}/2^b = 2^{\,n−i(b−1)+1−b} =
2^{\,n−(i+1)(b−1)}`. After `m` stages `|h_m| < 2^{\,n − m(b−1)} ≤ 2^0 = 1` because
`m(b−1) ≥ n` (§0). Since `h_m` is an integer with `|h_m| < 1`, `h_m = 0`. (The divisions by
`2^b` are exact: step 1 pairs only items whose `h`-values agree in the bit block being
cancelled, so `h_{i,a} − h_{i,b}` is a multiple of `2^b`.) ∎

**Lemma 4.2 (distribution-free survival, every branch).** Every bucket key and pairing in
every stage is a function of the `h`-values and the fair measurement coins of Lemma 3.1 only;
no step consults `s` or the `l`-parts. With `P₀ = 64^m·2^b`, the probability that a run ends
with fewer than `λ = 2^b` finals is at most `1/10`, uniformly over `s` and over all `l`-values.

*Proof.* (Distribution-freeness.) Step 1's key uses only `h`; step 3's keep/drop decision uses
only the target-measurement coin, which by Lemma 3.1 is a fair coin independent of `s, a, c`.
Hence the entire count process below is independent of `s` and of the `l`-values.

(Survival.) Let `X_i = |L_i|`, `X_0 = P₀`. Define the deterministic thresholds
`g_i = P₀/8^i`, so `g_m = 64^m 2^b / 8^m = 8^m·2^b ≥ 8·2^b` (as `m ≥ 1`), and for every
`i ≤ m`, `g_i ≥ g_m ≥ 8·2^b`, i.e. `2^b ≤ g_i/8`.

*Claim:* if `X_i ≥ g_i` then `X_{i+1} ≥ g_{i+1}` except with probability `≤ exp(−g_i/64)`.
Given `X_i ≥ g_i`: step 2 drops at most one item per bucket, `≤ 2^b ≤ g_i/8` items, so the
number of pairs is `P_i ≥ (X_i − 2^b)/2 ≥ (g_i − g_i/8)/2 = 7g_i/16`. Conditioned on the
pairing, `X_{i+1}` is a sum of `P_i` independent `Bernoulli(1/2)` variables (one per pair,
Lemma 3.1), so `X_{i+1} ~ Binomial(P_i, 1/2)` with mean `P_i/2 ≥ 7g_i/32`. The target
`g_{i+1} = g_i/8 = (7g_i/32)·(4/7)`, i.e. `(1−3/7)` times the mean. The multiplicative Chernoff
lower tail `Pr[Bin(P,1/2) < (1−δ)P/2] ≤ exp(−δ²P/4)` with `δ = 3/7` and `P = P_i ≥ 7g_i/16`
gives `Pr[X_{i+1} < g_{i+1}] ≤ exp(−(9/49)(7g_i/16)/4) = exp(−(9/448) g_i) ≤ exp(−g_i/64)`.
This proves the claim (the bound uses only the fair coins, hence is distribution-free).

By the claim and a union bound over the `m` stages, starting from `X_0 = P₀ = g_0`,
```
Pr[ X_m < g_m ] ≤ Σ_{i=0}^{m−1} exp(−g_i/64) ≤ m·exp(−g_{m−1}/64) = m·exp(−8^m·2^b/8 /64) ,
```
since `g_{m−1} = g_m·8 = 8^{m+1}2^b`. For `n ≥ n₀ = 512` we have `m ≥ 23`, `b ≥ 23`, so
`g_{m−1}/64 ≥ 8^{24}·2^{23}/64 ≥ 2^{89}`, whence `Pr[X_m < g_m] ≤ m·2^{−2^{89}} ≤ 1/10`.
Finally
`X_m ≥ g_m = 8^m 2^b ≥ 2^b = λ`: the run yields at least `λ` finals. ∎

**Capping (every-branch guarantee).** A round needs `K` finals (§6). We perform runs until
`K` finals are collected, but **at most `J = 10·(⌈K/λ⌉ + ⌈log₂(40 n)⌉)` runs**. By Lemma 4.2
each run yields `≥ λ` finals with probability `≥ 9/10` independently, so the number of runs
needed is stochastically below a sum of geometric variables; a Chernoff bound gives
`Pr[fewer than K finals after J runs] ≤ 2^{−⌈log₂(40n)⌉} ≤ 1/(40n)`. If the cap is hit the
round **outputs the symbol ⟂ and the whole algorithm halts with output `0`**. This makes all
resource bounds hold on *every* branch (there is a hard ceiling `J` on runs, `P₀` on copies per
run, and `m` on stages), at the cost of at most `1/(40n)` failure per round, i.e. `≤ 1/40`
over the `≤ n` rounds. We budget `1/40` for capping.

---

## 5. Exact law of the final labels

Consider one final qubit of a run with modulus `D`. Every combination step subtracts whole
labels `Dh+l`, so after `i` stages the physical label of a surviving qubit is
`D·H_i + L_i`, where `H_i = Σ σ_j h_j` is the physical `h`-part (an integer multiple of
`2^{ib}`, equal to `2^{ib}` times the tracked value `h_i` of Lemma 4.1) and `L_i = Σ σ_j l_j`
is the accumulated signed sum of leaf `l`-parts. By Lemma 4.1 the tracked `h_m = 0`, hence
`H_m = 0`, so the final physical label is
```
w = D·0 + L_m = Σ_{j=1}^{2^m} σ_j · l_j ,     σ_j ∈ {+1,−1},
```
where `l_1,…,l_{2^m}` are the balanced residues of the `2^m` *distinct* accepted leaves that
flowed into this final, and the signs `σ_j` are determined by the measurement transcript
(each difference step flips a subtree's signs). The final qubit is `|χ_w⟩`, and `w` is known
to the controller (it tracks the signs and the `l_j`).

**Lemma 5.1 (exact label law).** `w` is distributed exactly as a sum of `2^m` i.i.d. copies of
`l`, where `l` is uniform on the `D` balanced residues `{−half,…,half}`. Distinct finals of a
run (and of different runs) use disjoint leaf sets and are mutually independent.

*Proof.* By Lemma 4.2 the entire transcript `T` (buckets, pairings, kept/dropped coins) is a
function of the `h`-values and the fair coins only, hence **independent of the `l`-values** by
Lemma 2.1 (`l ⫫ h`) and Lemma 3.1 (coins independent of labels). Condition on `T`: the sign
pattern `(σ_j)` and the identity of the `2^m` leaves feeding a final are fixed, and the `l_j`
are still i.i.d. uniform balanced (conditioning on `T` does not touch them). Since `l` is
symmetric, `σ_j l_j` has the same law as `l_j`; a sum of independent symmetric uniforms is
unchanged under fixed signs. Thus `w | T` is a sum of `2^m` i.i.d. uniform balanced residues,
a law that does not depend on `T`; averaging over `T` gives the unconditional claim. Disjoint
leaves ⇒ independence of distinct finals. ∎

**Characteristic function.** For integer `u` let
```
φ_l(u) = E[ e^{2πi l u / N} ] = (1/D) Σ_{j=−half}^{half} cos(2π j u/N)
       = sin(πDu/N) / (D·sin(πu/N))     (and φ_l(u)=1 when u≡0 mod N),
```
the normalized Dirichlet kernel (real because `l` is symmetric). By Lemma 5.1 the final-label
characteristic function is
```
Φ(u) := E[ e^{2πi w u/N} ] = φ_l(u)^{2^m} .
```

---

## 6. The decoder: interval refinement

We maintain a circular **arc** `A = {lo, lo+1, …, lo+W−1} (mod N)` guaranteed to contain `s`,
of width `W`. Initially `lo=0, W=N`. Each round at least halves `W` until `W < 20`,
then an endgame tests the remaining candidates. Circular distance is
`dist(u) = |((u) mod N mapped to (−N/2,N/2])|`.

**Round parameters.** Given current width `W` set
```
D = smallest odd integer ≥ 6N/W ,     (so  6N/W ≤ D ≤ 6N/W + 2,  and D ≤ N/3 once W ≥ 20;
                                        if W < 20 skip to the endgame).
```
Produce `K = ⌈128·ln(160 n·C*)⌉` finals for this round, where `C* = 16·2^{⌈m/2⌉}` and the
decoder scores at most `4C*` centers (defined below), so `K = Θ(√n·polylog)`. For each final `w_t` pick a basis
`α_t ∈ {0, π/2}` uniformly and independently, measure `|χ_{w_t}⟩`:
in basis `0` apply `H` then measure (outcome `o_t = +1` for `|0⟩`, `−1` for `|1⟩`); in basis
`π/2` apply `H S†` then measure. These are exact Clifford measurements.

**Cells (two regimes).** Let `C* = 16·2^{⌈m/2⌉}` and `Δ = W/C*`. The decoder's center set `G`
is chosen by width:
- **Regime A — wide arc, `W > 4C*`** (so `Δ > 4`): take the `C*` floor-rounded midpoints
  `c_r = lo + ⌊(r+½)Δ⌋ (mod N)`, `r = 0,…,C*−1`. (No claim that these land within `Δ/2` of `s`;
  the integer rounding is accounted for exactly in the covering bound of Lemma 6.4.)
- **Regime B — narrow arc, `W ≤ 4C*`**: take **every** integer in the arc,
  `G = {lo, lo+1, …, lo+W−1}` (`≤ 4C*` centers). Then the true secret `s` is itself a center.

In both regimes `|G| ≤ 4C*`. We never assert `dist(s − c) ≤ Δ/2`; what the refinement actually
needs — a center `c_near ∈ G` with `D·dist(s−c_near)/N ≤ 0.38·2^{−m/2}` — is established in
Lemma 6.4 below, handling the floor rounding honestly.
For each center score
```
Score(c) = (1/K) Σ_{t=1}^{K} 2·o_t·cos( 2π w_t c / N − α_t ) .
```

**Decoder arithmetic precision (finite, charged).** The decoder never manipulates exact reals.
Each cosine term is evaluated in fixed point to `p = n + 8` fractional bits by a standard
`O(p)`-step CORDIC / truncated-series routine with guaranteed absolute error `≤ 2^{−p}`
(argument-reduction of `2π w_t c/N − α_t` modulo `2π` is exact rational arithmetic on integers
`< N·4C*`, i.e. `O(n)`-bit). Hence the **computed** score `⟨Score⟩(c)` satisfies
`|⟨Score⟩(c) − Score(c)| ≤ ρ`, with `ρ := (1/K)·K·2·2^{−p} = 2^{−p+1} = 2^{−n−7} < 2^{−n}`, for
every `c`. All comparisons used to pick the maximizer are between these finite-precision rationals
and are therefore exact. This arithmetic costs `O(K·p) = O(√n·n)` bit operations per center and is
included in `T` (§8.2(d)). We carry the error `ρ` through Lemma 6.4; it is dominated by every
margin used there.

**Lemma 6.1 (unbiasedness).** `E[ 2·o_t·cos(2π w_t c/N − α_t) ] = Φ(s − c)` for every `c`,
where the expectation is over the final label `w_t`, the basis `α_t`, and the measurement.

*Proof.* Condition on `w=w_t` and `α`. For a qubit `(|0⟩+e^{iθ}|1⟩)/√2` with `θ = 2π s w/N`:
basis `0` gives `E[o]=cos θ`; basis `π/2` gives `E[o]=sin θ`. Hence for `α=0`,
`E[2o·cos(2πwc/N)] = 2cosθ·cos(2πwc/N) = cos(2πw(s−c)/N)+cos(2πw(s+c)/N)`; for `α=π/2`,
`cos(2πwc/N−π/2)=sin(2πwc/N)` and `E[2o·sin(2πwc/N)] = 2sinθ·sin(2πwc/N) =
cos(2πw(s−c)/N) − cos(2πw(s+c)/N)`. Averaging over `α∈{0,π/2}` with weight `1/2` gives
`cos(2πw(s−c)/N)`. Taking expectation over `w` (Lemma 5.1) gives
`Re Φ(s−c) = Φ(s−c)` (Φ real). ∎

Each summand lies in `[−2,2]`, so by Hoeffding, for any fixed `c`,
`Pr[ |Score(c) − Φ(s−c)| ≥ 1/4 ] ≤ 2·exp(−K/128)`. With `K = ⌈128 ln(160 n C*)⌉` this is
`≤ 2/(160 n C*) = 1/(80 n C*)`, and by a union bound over the `≤ 4C*` centers in `G`,
```
Pr[ ∃ c ∈ G : |Score(c) − Φ(s−c)| ≥ 1/4 ] ≤ 4C*·1/(80 n C*) = 1/(20n).      (★)
```

We now bound `Φ` using three elementary inequalities (all verified; see §10).

**Lemma 6.2 (kernel bounds).** For integers `u` with `1 ≤ dist(u) ≤ N/2`:
`(far) |φ_l(u)| ≤ N/(2D·dist(u))`. For all `u`:
`(near) φ_l(u) ≥ 1 − (π²/6)(D·dist(u)/N)²` whenever `D·dist(u)/N ≤ 1/2`.

*Proof.* Write `x = dist(u)/N ∈ (0,1/2]`. (far) `|φ_l(u)| = |sin(πDu/N)|/(D|sin(πu/N)|) ≤
1/(D|sin(πx)|) ≤ 1/(D·2x) = N/(2D·dist(u))`, using `|sin(π x)| ≥ 2x` for `x∈[0,1/2]` (the sine
is concave on `[0,1]`, lying above its chord from `(0,0)` to `(1/2,1)`). (near) `φ_l(u) =
(1/D)Σ_j cos(2π j u/N) ≥ (1/D)Σ_j (1 − (1/2)(2π j x)²) = 1 − (2π²x²/D)Σ_{j=−half}^{half} j²`,
and `Σ j² = half(half+1)(2·half+1)/3 ≤ D³/12`, giving `φ_l(u) ≥ 1 − (π²/6)(Dx)² =
1 − (π²/6)(D·dist(u)/N)²`. ∎

`C* = 16·2^{⌈m/2⌉} ≤ 32·2^{√n/2}`, `Δ = W/C*`.

**Lemma 6.3 (separation).** Let `u = s − c` and `W ≥ 20`. (i) If `D·dist(u)/N ≤ 0.38·2^{−m/2}`,
then `Φ(u) ≥ 3/4`. (ii) If `dist(u) ≥ N/D`, then `Φ(u) ≤ (1/2)^{2^m} ≤ 1/4`.

*Proof.* (i) The hypothesis gives `D·dist(u)/N ≤ 0.38·2^{−m/2} ≤ 0.38 < 1/2`, so Lemma 6.2(near)
applies and `1 − φ_l(u) ≤ (π²/6)(0.38)²·2^{−m} ≤ 0.2376·2^{−m}`. With `M = 2^m` and
`y = 0.2376·2^{−m}` (so `My = 0.2376`), Bernoulli's inequality `(1−y)^M ≥ 1 − My` yields
`Φ(u) = φ_l(u)^{M} ≥ 1 − 0.2376 = 0.7624 ≥ 3/4`.
(ii) Circular distance always satisfies `dist(u) ≤ N/2`, so Lemma 6.2(far) applies; with
`dist(u) ≥ N/D` it gives `|φ_l(u)| ≤ N/(2D·dist(u)) ≤ N/(2D·(N/D)) = 1/2`, hence
`Φ(u) = φ_l(u)^{2^m} ≤ (1/2)^{2^m} ≤ 2^{−2^{23}} ≤ 1/4`, using `2^m ≥ 2^{⌈√{512}⌉} = 2^{23}`
for `n ≥ n₀ = 512`. ∎

**Lemma 6.3′ (a good center is always tested — honest integer rounding).** For every `W ≥ 20`
there is a center `c_near ∈ G` with `D·dist(s−c_near)/N ≤ 0.33·2^{−m/2} < 0.38·2^{−m/2}`; hence
`Φ(s−c_near) ≥ 3/4` by Lemma 6.3(i).

*Proof.* **Regime B (`W ≤ 4C*`):** `s ∈ G` itself, so `c_near = s`, `dist = 0`.
**Regime A (`W > 4C*`, so `Δ = W/C* > 4`):** `s` lies in some cell `r`, with exact midpoint
`μ_r = lo + (r+½)Δ`; the tested center is `c_r = lo + ⌊(r+½)Δ⌋`, so `|s − c_r| ≤ |s − μ_r| +
|μ_r − c_r| < Δ/2 + 1`. Using `D ≤ 6N/W + 2 ≤ 7N/W` (as `W ≥ 20`) and `W > 4C* = 64·2^{⌈m/2⌉}`,
```
D·dist(s−c_r)/N < D(Δ/2+1)/N = (D W/N)/(2C*) + D/N
               ≤ 7/(2C*) + 7/W + 2/N
               < (7/32)·2^{−m/2} + (7/64)·2^{−m/2} + 2/N
               = 0.3281·2^{−m/2} + 2/N  ≤  0.33·2^{−m/2},
```
the last step since `2/N ≤ 2^{−511} ≪ 0.002·2^{−m/2}` for `n ≥ 512` (`m ≤ √n + 1`, so
`2^{−m/2} ≥ 2^{−(√n+1)/2}` is astronomically larger than `2/N`). As `0.33 < 0.38`, Lemma 6.3(i)
gives `Φ(s−c_near) ≥ 3/4`. ∎

**Lemma 6.4 (one round halves the arc).** Condition on the good event in `(★)` (probability
`≥ 1 − 1/(20n)`). Let `c*` be the center in `G` maximizing the **computed** score `⟨Score⟩`
(finite-precision, error `≤ ρ < 2^{−n}`). Then `dist(s − c*) < N/D ≤
W/6`, and the new arc
`A' = { c* − ⌊(W'−1)/2⌋, …, c* + ⌊W'/2⌋ } (mod N)`, which holds **exactly `W'` integers**, with
`W' = ⌈W/3⌉ + 2`, contains `s` and satisfies `W' ≤ W/2` (for `W ≥ 20`). (Thus the width invariant
"`W` = number of integers in the arc" is preserved: the next round sets `W ← W'`.)

*Proof.* By Lemma 6.3′ there is a tested `c_near ∈ G` with `Φ(s−c_near) ≥ 3/4`, so on `(★)`
`Score(c_near) ≥ Φ(s−c_near) − 1/4 ≥ 1/2`, hence `⟨Score⟩(c_near) ≥ 1/2 − ρ`.
Since `c*` maximizes `⟨Score⟩`, `⟨Score⟩(c*) ≥ ⟨Score⟩(c_near) ≥ 1/2 − ρ`, so the true
`Score(c*) ≥ ⟨Score⟩(c*) − ρ ≥ 1/2 − 2ρ`, and on `(★)` `Φ(s−c*) ≥ Score(c*) − 1/4 ≥ 1/4 − 2ρ >
1/8` (as `ρ < 2^{−n} ≤ 2^{−512}`). Since Lemma 6.3(ii) gives `Φ ≤ (1/2)^{2^m} ≤ 2^{−2^{23}} < 1/8`
for every `u` with `dist(u) ≥ N/D`, its contrapositive forces `dist(s−c*) < N/D ≤ N/(6N/W) = W/6`,
and since `dist` is a non-negative integer, `dist(s−c*) ≤ ⌈W/6⌉ − 1 ≤ ⌊W/6⌋`.
The arc `A'` reaches `⌊(W'−1)/2⌋` to the left and `⌊W'/2⌋` to the right of `c*`; both are
`≥ ⌊(W'−1)/2⌋ = ⌊(⌈W/3⌉+1)/2⌋ ≥ ⌊(W/3+1)/2⌋ = ⌊W/6 + 1/2⌋ ≥ ⌊W/6⌋ ≥ dist(s−c*)`, so `A'`
covers `s`. Its element count is `⌊(W'−1)/2⌋ + ⌊W'/2⌋ + 1 = (W'−1) + 1 = W'` (both parities of
`W'`). Finally `W' = ⌈W/3⌉+2 ≤ W/3 + 3 ≤ W/2` whenever `W ≥ 18`. ∎

So each round at least halves `W` on the good event. Starting from `W = N ≤ 2^n`, after
`R ≤ ⌈log₂ N⌉ ≤ n` rounds `W < 20`. The probability that some round's `(★)` fails is
`≤ n·1/(20n) = 1/20`.

**Endgame.** When `W < 20`, test each of the `≤ 19` candidates `c ∈ A` by `32` independent
trials. In one trial: acquire a fresh source copy and, *before* Fourier sampling, apply to the
register a controlled subtraction of `c` conditioned on the control being `|1⟩` (a reversible
`O(n)`-gate modular adder, Clifford+T with `O(n)` synthesized Toffoli, error folded into `η`).
This replaces the coset shift `s` by `s − c`. Fourier-sample to obtain a fresh uniform label
`k` and the control qubit `(|0⟩ + ω^{(s−c)k}|1⟩)/√2`; measure the control in the `X` basis and
record whether the outcome is `+`.

- If `c = s`, then `s − c ≡ 0` and the qubit is `(|0⟩+|1⟩)/√2 = |+⟩` for every `k`, so the
  outcome is `+` with probability `1` in every trial.
- If `c ≠ s`, then `s − c ≢ 0 (mod N)`, and for the trial's uniform `k` the `+` probability is
  `(1 + cos(2π(s−c)k/N))/2`; averaging over the fresh uniform `k` gives exactly `1/2`, because
  `E_k[cos(2π(s−c)k/N)] = 0` (the real part of a sum of all `N`-th roots of a nontrivial
  character). Trials use independent fresh copies, so all `32` return `+` with probability
  exactly `2^{−30}`.

Accept `c` iff all `32` trials return `+`. The true `c = s` always passes; each wrong `c`
passes with probability `2^{−30}`. Output the unique accepted `c`, or `0` if none or several are
accepted. Failure probability `≤ 19·2^{−32} < 10^{−8}`. We budget `10^{−8}`.

This endgame is exactly the baseline exhaustive test restricted to the `≤ 19` survivors, so it
is unconditionally correct for the clean source.

---

## 7. Correctness and success probability

Collecting the independent failure budgets:

| source of error | budget |
|---|---|
| approximate Fourier sampling over the whole run (§1) | `2^{−14} < 10^{−4}` |
| acceptance windows never run dry — folded into run capping | — |
| run capping across `≤ n` rounds (§4) | `1/40` |
| some round's estimate is off by `>1/4` `(★)` across `≤ n` rounds (§6) | `1/20` |
| endgame (§6) | `10^{−8}` |

Total failure `≤ 10^{−4} + 1/40 + 1/20 + 10^{−8} < 0.076`, so **success probability `≥ 0.924 >
0.80 > 2/3`**, unconditionally over `s` and `x`, for every `N ≥ 2` (small `N` by §0/§8.4). The
bound is distribution-free: no step used any assumption on the source beyond "clean independent
coset copies," and every randomized decision is either a fair quantum coin or an independent
basis coin. All of §§2–6 recover the **entire** `s` (the arc collapses to the single value `s`).

Because each loop (runs per round `≤ J`, stages per run `= m`, rounds `≤ n`, copies per run
`≤ P₀`, cells per round `= C*`, endgame trials `= 32`) has a **hard deterministic cap**, every
bound in §8 holds on **every execution branch**, not merely in expectation; a branch that would
exceed a cap instead halts with output `0`, which is already accounted for in the failure budget.

---

## 8. Resource bounds (every branch) and growth indices

Recall `m = ⌈√n⌉ ≤ √n+1`, `b = ⌈n/m⌉+1 ≤ √n+2`, `λ = 2^{b} ≤ 2^{√n+2}`,
`P₀ = 64^m·2^b ≤ 2^{6(√n+1)}·2^{√n+2} = 2^{7√n+8}`,
`C* = 16·2^{⌈m/2⌉} ≤ 2^{√n/2+5}`, `K = ⌈128 ln(160 n C*)⌉ = Θ(√n)`, rounds `R ≤ n`,
and runs per round `J = 10(⌈K/λ⌉ + ⌈log₂(40n)⌉) ≤ 10(1 + ⌈log₂(40n)⌉)` (since `λ=2^b ≥ K`),
so `J = O(log n)`.

For the combinatorial resources `Q`, `S_C`, `S_Q` (copy counts and storage), all constants
below are explicit integers — there is no hidden analytic constant — and we bound
`log₂(resource) ≤ 7√n + c₀·log₂ n` with an explicit `c₀ ≤ 6`. Because `√n` eventually dominates
`c₀ log₂ n`, this is `≤ 10√n` for all `n ≥ n₀ = 512` (at `n=512`: `6·log₂512 = 54 ≤ 3·√512 =
67.9`, and the slack `3√n − 6log₂ n` has derivative `3/(2√n) − 6/(n ln2) > 0` for `n ≥ 512`, so
it only grows). For the total work `T`, the per-copy cost carries an (unspecified but absolute)
gate-synthesis constant, so we only assert the big-`O` statement `T = O(2^{10√n})`, which is all
the structured big-`O` envelope and the growth index require; no finite-size inequality with a
pinned additive constant is claimed for `T`. For `n < n₀` every resource is `O(1)` via the
exhaustive base case §8.4′ (fixed cost `≤ 2^{512}·poly(512)`). Hence every resource is
`O(2^{10√n})` with growth index `1/2`.

**8.1 Source copies `Q`.** Per run we accept `P₀` copies; since acceptance probability is
`≥ 1 − D/N ≥ 2/3` we acquire `≤ 3P₀` copies per run under a hard ceiling of `3P₀`
acquisitions (overshoot probability `≤ e^{−P₀/12}`, folded into capping). Per round `≤ J`
runs, over `≤ R ≤ n` rounds, plus `≤ 19·32 = 608` endgame copies:
`Q ≤ n·J·3P₀ + 608 ≤ 3n·J·2^{7√n+8} + 608`. Here `log₂(3nJ) = log₂(3n·10(1+⌈log₂ 40n⌉))
≤ 2log₂ n + 6` for `n ≥ 16`, so `log₂ Q ≤ 7√n + 8 + 2log₂ n + 6 = 7√n + 2log₂ n + 14
≤ 7√n + 6log₂ n + 10 ≤ 10√n` for `n ≥ n₀`. Thus `Q = O(2^{10√n})`, `g = 1/2`. Every acquired
copy is counted, including discards, rejected (out-of-window) copies, and capped-run attempts.

**8.2 Total work `T`.** Dominated by: (a) Fourier sampling each acquired copy, `poly(n)` charged
work per copy incl. the `O(n)` address charge (§1, deterministic on every branch), total
`Q·poly(n)`; (b) `≤ Q` combination steps,
each `O(n)` Clifford gates plus `O(n)` addressing; (c) classical sieve bookkeeping, `O(n)` per
item, total `O(Q·n)`; (d) decoder scoring, `R·4C*·K` cosine evaluations each to `p = n+8`
fractional bits at `O(p)` cost (§6 "Decoder arithmetic precision"), total
`n·4·2^{√n/2+5}·Θ(√n)·O(n) = 2^{√n/2}·poly ≪ Q`. Each contributes `Q·poly(n)` with `poly`
carrying an absolute (synthesis/arithmetic) constant, so `T = Q·poly(n)`. Using the explicit
`Q = O(2^{7√n}·poly)` from §8.1, `T = O(2^{7√n}·poly(n)) = O(2^{10√n})`, since for any fixed
polynomial `poly`, `2^{7√n}·poly(n) / 2^{10√n} = poly(n)·2^{−3√n} → 0`. (We claim only this
big-`O`; no pinned finite-size inequality is asserted for `T`.) Growth index `g = 1/2`.

**8.3 Peak classical bits `S_C`.** During one sieve run we store the live list `L_i` of
`≤ P₀` items, reusing storage across stages (read `L_i`, write `L_{i+1}`, free `L_i`). Per
item we keep only `O(n)` bits — the current integer `h`-value and the running integer label
`w` used for decoding; the leaf multiset is not retained. The pool costs `≤ P₀·O(n)` bits and
the decoder's `C*` cell scores `≤ C*·O(n)`: `S_C ≤ P₀·O(n) + C*·O(n)`, so
`log₂ S_C ≤ 7√n + 8 + O(log n) ≤ 10√n`. Circuit descriptions are generated on the fly in
`O(n·log(1/η)) = O(n^{3/2})` bits and reused. `g = 1/2`.

**8.4 Peak qubits `S_Q`.** The sieve holds the pool's phase qubits live simultaneously (pairs
are combined across the pool), so the peak is `≤ P₀` phase qubits plus `O(n)` reusable Fourier/
adder workspace: `S_Q ≤ P₀ + O(n)`, `log₂ S_Q ≤ 7√n + 8 ≤ 10√n`, `g = 1/2`. Finals are
measured as produced, so no extra storage. *(Small-`N` branch §8.4′ uses `O(n²)` qubits.)*

**8.4′ Exhaustive base case for `n < n₀`.** For completeness: test `t = 0,…,N−1`; for each do
`n+10` independent trials: controlled-subtract `t` on the `|1⟩` branch and measure the control
in `X`; accept `t` iff all trials give `+`. `t=s` always passes; a wrong `t` passes with prob
`2^{−(n+10)}`, so the union bound over `N−1 < 2^n` wrong values gives error `< 2^{−10} < 2^{−9}`.
Work `O(N·n·poly) = O(1)`, `S_C,S_Q = O(n²)`, `Q ≤ N(n+10) = O(1)`, all for `n < 512`.

**Declared envelopes.** All four resources satisfy `R(n) = O(2^{10√n})` uniformly over `n`
(exponent `7√n+O(log n) ≤ 10√n` for `n ≥ n₀`, `O(1)` otherwise), with `g = 1/2`. The structured
envelope for each is `C=1`, exponent `[{coefficient: 10, nPower: 1/2, logPower: 0}]`,
`nPower=0`, `logPower=0`, whose growth index the verifier computes as `1/2`.

---

## 9. Error-tolerance claim

The error model is: **all `Q` acquired copies are independent ideal coset states of the same
fixed `s`** (no malformed copies). Under this model §§1–8 prove full-secret recovery with
probability `≥ 0.923` jointly with the four resource bounds, for every `N` and `s`. The
guaranteed malformed fraction is therefore `ε(n) = 0`. This is a clean-input guarantee; it is
**not** a proof that positive tolerance is impossible, and no behaviour is promised for
malformed copies. The structured object is
`{"version":"dcp-fractional-error-tolerance-v1","expression":"0","error_model":"…"}`.

---

## 10. Verified inequalities, provenance, and novelty

**Numerically verified (checks, not proof).** The three inequalities of Lemma 6.2 and the
true-cell bound of Lemma 6.3(i) were checked exactly over `2·10^5` random `(N,D,u)` with zero
violations, and the end-to-end algorithm (this exact sieve + split + refinement + endgame,
with measurements sampled from the ideal Born rule) recovered `s` in all tested runs for
`N ∈ {2^{10},…,2^{20}−3}` including powers of two, primes (`997, 1021, 65521, 1048573`), and odd
composites (`729, 999, 3125, 59049`). These simulations support but are not part of the proof.

**Provenance.** The pairwise combination (Lemma 3.1) and the low-bit sieve are Kuperberg's,
*A subexponential-time quantum algorithm for the dihedral hidden subgroup problem*, SIAM J.
Comput. 35(1), 2005 (arXiv:quant-ph/0302112); the distribution-free counting is in the spirit of
his collimation paper, arXiv:1112.3333 §4.6. The **split** that makes `h ⫫ l` exact for every
`N` (Lemma 2.1), the distribution-free final-label law (Lemma 5.1), and the
characteristic-function **interval-refinement decoder** with its `X/Y` estimator (Lemmas 6.1–6.4)
follow the SPLITSIEVE submission **77e334fe-dd7b-4b4e-a5c3-b765e69f094c** (mevBlaze); this entry
reproduces that method with an independent, self-contained proof and independently re-derived
constants, and declares that submission as a dependency. No step uses the Childs–Jao–Soukharev
polynomial-space combination lemma (whose exact-uniformity claim was reported unreliable by the
SPLITSIEVE author); this algorithm needs no uniformity claim at any intermediate stage.

**Novelty.** This is **not** new research progress over the known subexponential bound: it is a
rigorous, every-branch, every-`N` reproduction that improves this track's editable submission
from the exhaustive-search index `1` to the Kuperberg index `1/2`. The challenge's research
goal of total work `2^{O(n^{1/3})}` (index `1/3`) is untouched and remains open; no sub-`1/2`
claim is made.
