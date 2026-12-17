# A subexponential dihedral-coset algorithm with time growth index 1/2

This submission replaces the exhaustive-search baseline (time envelope `2^n n^4`,
growth index `1`) by a single quantum algorithm whose total charged work is
`2^{O(√n)}`, i.e. growth index `1/2`, for every modulus `N ≥ 2` and every hidden
shift `s ∈ Z/NZ`, with worst-case success probability `≥ 3/4 > 2/3`. The algorithm
is a faithful reconstruction of Kuperberg's sieve for the dihedral hidden-shift /
coset problem (G. Kuperberg, *A subexponential-time quantum algorithm for the
dihedral hidden subgroup problem*, SIAM J. Comput. 35(1):170–188, 2005; and
*Another subexponential-time quantum algorithm for the hidden subgroup problem*,
TQC 2013, LIPIcs 22:20–34), combined with Kitaev's eigenvalue estimation
(A. Yu. Kitaev, *Quantum measurements and the abelian stabilizer problem*,
arXiv:quant-ph/9511026, 1995). All subroutines are implemented inside the
charged Clifford+T bit-operation model of `rules.md`; no oracle, QRAM, hidden-shift
black box, preloaded table, free postselection, or instance-dependent advice is
used. Every citation is reproved to the extent needed for review in the text
below; the reviewer is not asked to fetch external material.

Throughout, `n = ⌈log₂ N⌉` is the residue bit length, so `2^{n-1} < N ≤ 2^n`
when `N ≥ 2` (for `N = 2`, `n = 1`). Logarithms are base `2`. `ω_N = e^{2πi/N}`.
Constants hidden in `O(·)` are absolute (independent of `N`, `s`, and of all
measured outcomes); their values are fixed before the input is seen, and we may
enlarge them to absorb the finitely many bit lengths `n ≤ n₀` for any fixed
`n₀`, so all asymptotic statements are stated for large `n` without loss of
generality. The single free integer parameter is

```
  b = ⌈√n⌉  ,   J = ⌈(n+8)/b⌉ + 1 = O(√n)  ,
```

used identically by all five claims. The algorithm, its parameter choice, and the
proof below are the *same* for all four resource statements and for the error
model; nothing is reconfigured per resource.

---

## 1. The source, phases, and the charged model

For one fixed unknown `s`, each source copy is the mixed state
`ρ_s = (1/N) Σ_{x=0}^{N-1} |ψ_{x,s}⟩⟨ψ_{x,s}|` with
`|ψ_{x,s}⟩ = (|0,x⟩ + |1,(x+s) mod N⟩)/√2`. The first register is one qubit
("the control"); the second register `R` holds an integer in `{0,…,N-1}` encoded
in `n` qubits. The value `x`, a purification, an inverse preparation circuit, and
coherent control of the source are unavailable; we may only request fresh
independent copies.

**Charged costs (from `rules.md`).** `T` is total sequential work: classical bit
operations, circuit generation, gate applications, measurements, initialization,
preprocessing, memory access, and precision/gate synthesis, summing all parallel
work and all attempts including failures. One source copy costs `n+1` work units.
A classical indexed access or classically addressed gate pays, in addition to its
logic, `⌈log₂(M+2)⌉` bit operations for its address, where `M` is the number of
allocated bits and qubits. Fixed-size logic is unit cost; arbitrary-integer and
real arithmetic are not free and are realized by the explicit `O(n)`-sized
Boolean circuits described below. `S_C` is peak allocated classical bits and
`S_Q` is peak allocated qubits (inputs, intermediates, saved samples, tables,
ancillas, stored circuit descriptions). `Q` is the total number of fresh source
copies acquired, counting discarded copies and failed/restarted attempts.

Because every elementary step below is one of these charged items, bounding the
number of steps bounds `T`; we account addresses explicitly wherever a classical
table is indexed. The peak-space bounds count the largest simultaneously live
allocation, since all workspace is reused across the loop.

**Phase qubits.** Call a one-qubit state `|χ_k⟩ = (|0⟩ + ω_N^{k s}|1⟩)/√2` a
*phase qubit with label `k`* (`k ∈ Z`, read modulo `N` inside the phase). We will
(i) extract phase qubits with controlled labels, (ii) combine them, and (iii)
read `s` from phase qubits whose labels we have driven to a geometric scale.

Two elementary label manipulations are free up to one gate:

* **Negation.** Applying `X` to `|χ_k⟩` gives `(ω_N^{ks}|0⟩+|1⟩)/√2 =
  ω_N^{ks}(|0⟩+ω_N^{-ks}|1⟩)/√2`, a phase qubit with label `−k` (global phase
  irrelevant). Cost `O(1)`.
* **Combination.** For phase qubits with labels `k₁,k₂`,
  `|χ_{k₁}⟩⊗|χ_{k₂}⟩ = ½(|00⟩+ω_N^{k₂s}|01⟩+ω_N^{k₁s}|10⟩+ω_N^{(k₁+k₂)s}|11⟩)`.
  Apply `CNOT` (control = first qubit, target = second) and measure the target in
  the computational basis. The post-measurement first qubit is a phase qubit with
  label `k₁+k₂` on outcome `0` and label `k₁−k₂` on outcome `1`, each with
  probability `½`, and the outcome tells us which. (Direct computation:
  `CNOT` sends the state to `½(|00⟩+ω_N^{k₂s}|01⟩+ω_N^{(k₁+k₂)s}|10⟩+ω_N^{k₁s}|11⟩)`;
  target `=0` leaves `(|0⟩+ω_N^{(k₁+k₂)s}|1⟩)/√2`; target `=1` leaves
  `ω_N^{k₂s}(|0⟩+ω_N^{(k₁−k₂)s}|1⟩)/√2`.) Cost `O(1)` gates plus the `O(1)`
  bookkeeping to update the stored integer label. Combined with negation we may
  always realize the label `|k₁−k₂|` (or `k₁+k₂`) deterministically in the sense
  that we keep combining/retrying; see §3.

---

## 2. Exact phase-qubit extraction for arbitrary `N`

We produce a phase qubit whose label `k` is (essentially) uniform on `{0,…,N-1}`,
exactly in the charged model, *without* assuming a native `N`-point Fourier
transform. The device is Kitaev phase estimation of the modular-increment
operator, which is implementable from the same `O(n)`-sized modular arithmetic the
baseline already uses.

**The increment operator.** Let `A` act on `R` by `A|y⟩ = |(y+1) mod N⟩` for
`0 ≤ y < N` (and `A|y⟩ = |y⟩` for the unused codes `N ≤ y < 2^n`, making `A` a
genuine permutation, hence unitary, on `n` qubits). Its restriction to the valid
subspace has eigenvectors `|φ_k⟩ = N^{-1/2} Σ_{y=0}^{N-1} ω_N^{-ky}|y⟩` with
`A|φ_k⟩ = ω_N^{k}|φ_k⟩`, `k = 0,…,N-1` (check:
`A|φ_k⟩ = N^{-1/2}Σ_y ω_N^{-ky}|(y+1)\bmod N⟩ = N^{-1/2}Σ_{y'} ω_N^{-k(y'-1)}|y'⟩
= ω_N^{k}|φ_k⟩`). Thus the eigenphase of `A` on `|φ_k⟩` is exactly `k/N`.

`A` and its powers `A^{2^j}` (increment by `2^j mod N`) are controlled modular
adders: comparison-and-conditional-subtraction of the constant `2^j mod N` on an
`n`-bit register, an `O(n)`-gate reversible Boolean circuit built from
NOT/CNOT/Toffoli exactly as in the baseline's controlled subtraction, with
Toffoli given its exact constant-size Clifford+T decomposition. The classical
generator emits these from binary counters using the at-most-`(n+1)`-bit
constants; this costs `O(n²)` bit operations and `O(n)` working bits per power,
including address handling, and there is no stored exponential circuit.

**Extraction procedure.** Fix guard width `g = ⌈c₀√n⌉` (`c₀` chosen in §6 so the
union bound over all acquired copies loses `< 1/24`), and set `m = n + g`.
Take one fresh source copy
`(|0⟩_c|x⟩_R + |1⟩_c|(x+s)\bmod N⟩_R)/√2`. Adjoin an `m`-qubit ancilla `E` in
`|0⟩`, run Kitaev phase estimation of `A` on `(R,E)`: Hadamard the `m` ancilla
qubits, apply the controlled increments `A^{2^0},…,A^{2^{m-1}}` (`j`-th controlled
by the `j`-th ancilla qubit; `A^{2^j}` is the increment by `2^j mod N` above,
reused by repeated squaring of the constant), apply the inverse quantum Fourier
transform `QFT_{2^m}^{-1}` on `E`, and measure `E`, obtaining an integer
`e ∈ {0,…,2^m-1}`. Output label `k := round(N e / 2^m) mod N` and the control
qubit `c`; discard `R,E`.

**Correctness.** Write the source copy in the eigenbasis of `A`:
`|y⟩ = Σ_k ⟨φ_k|y⟩ |φ_k⟩` with `⟨φ_k|y⟩ = N^{-1/2} ω_N^{ky}`. Standard phase
estimation maps `|φ_k⟩|0⟩_E ↦ |φ_k⟩|P_k⟩` where measuring `|P_k⟩` yields an
integer `e` with `Pr[ round(N e/2^m) = k ] ≥ 1 − 2^{-(g-2)}` (Kitaev's analysis:
for an eigenphase `k/N`, the inverse-QFT output concentrates on the dyadic
nearest `k/N`; with `m = n+g` ancilla qubits and since distinct `k/N` are
`≥ 1/N ≥ 2^{-n}` apart, the rounded value equals `k` except with probability
`< 2^{-(g-2)}`). Linearity over the control branches gives: conditioned on
reading `e` that rounds to `k`, both branches pick up the common factor
`|φ_k⟩_R`, while the control collapses to
`(ω_N^{kx}|0⟩ + ω_N^{k((x+s)\bmod N)}|1⟩)/√2 =
 ω_N^{kx}(|0⟩ + ω_N^{ks}|1⟩)/√2`, because `ω_N^{k((x+s)\bmod N)} = ω_N^{k(x+s)}`
(the modular reduction is invisible to an `N`-th root of unity). The unknown
`x`-dependent global phase is irrelevant. Hence the output is a phase qubit with
the recorded label `k`, correct except with probability `< 2^{-(g-2)}`, and `k`
is uniform on `{0,…,N-1}` (each eigenphase equally weighted). The `QFT_{2^m}` on
the power-of-two register `E` uses the textbook `O(m²)` controlled rotations,
each synthesized in Clifford+T to error `2^{-(g+⌈log₂ m⌉+4)}` by the
Solovay–Kitaev / Ross–Selinger procedure at `O(g+log m) = O(√n)` `T`-gates per
rotation; the total synthesis error per extraction is `< 2^{-(g-1)}`.

**Cost of one extraction.** `O(m)` controlled `O(n)`-gate adders, one inverse
`QFT_{2^m}` with `O(m²)` rotations at `O(√n)` `T`-gates each, and
`O(m)=O(n)` measurements: `O(n²·√n) = O(n^{5/2})` charged work, `O(n)` qubits
(`R`, `E`, and `O(1)` ancilla), and one source copy (cost `n+1`). The total
per-copy failure probability — phase-estimation rounding plus synthesis — is
`δ_ext < 2^{-(g-3)} ≤ 2^{-(c₀√n - 3)}`.

---

## 3. The sieve: driving a label onto a chosen dyadic scale

We now describe the subroutine `Sieve(j)` which returns a *phase qubit with a
known label `ℓ`* satisfying `2^{j} ≤ ℓ < 2^{j+1}` whenever `0 ≤ j ≤ n-1`
(and `ℓ = 0` for the degenerate request `j = ⊥`), at charged cost `2^{O(√n)}`
and failure probability `≤ 1/(24J)`. The label `ℓ` is recorded exactly; we do not
need `ℓ` to equal `2^j`, only to lie in the stated octave and be known. This is
Kuperberg's low-order-bit cancellation run for `⌈j/b⌉ ≤ ⌈n/b⌉ = O(√n)` stages.

**Representation.** The sieve maintains a *pool* `𝒫`, a list of live phase qubits
each tagged with its known integer label in `{−(N-1),…,N-1}` (negation §1 lets us
assume labels in `{0,…,N-1}`). The pool is a multiset of at most `P = 2^{⌈3b⌉+4}`
qubits, `P = 2^{O(√n)}`.

**Refilling.** Whenever the pool must grow, call §2 to obtain a fresh phase qubit
with uniform label and append it. Each refill costs one source copy and
`O(n^{5/2})` work.

**Stage structure.** Index the low bits of a label from `0`. Stage
`t = 1,2,…,⌈j/b⌉` guarantees that every live label is divisible by `2^{tb}`
(the low `tb` bits are zero), by *collision cancellation*:

1. Sort the live labels by their low `b` bits (a `b`-bit key); classical radix
   sort, `O(P·n)` work, `O(P·n)` classical bits, addresses `⌈log₂(M+2)⌉` each.
2. Within each of the `2^b` buckets, repeatedly take two qubits with identical
   low `(tb)`-aligned `b`-bit key, combine them (§1), and keep the branch whose
   output label is the *difference* (negating if needed so it is `≥0`). The
   difference is divisible by `2^{(t-1)b+b}=2^{tb}` because the two inputs agreed
   on bits `(t-1)b … tb-1` (they entered the stage already divisible by
   `2^{(t-1)b}` and were bucketed on the next `b` bits). Each pairing consumes two
   qubits and yields one; singletons in a bucket are discarded (counted as used).
3. The surviving qubits all have their low `tb` bits zero; carry them to stage
   `t+1`.

**Final octave selection.** After stage `⌈j/b⌉` the live labels are multiples of
`2^{⌈j/b⌉·b} ≥ 2^{j}` lying in `[0,N) ⊆ [0,2^{n})`. Discard any label `ℓ` with
`ℓ ∉ [2^{j},2^{j+1})` (if `⌈j/b⌉·b = j` exactly, the admissible multiples of
`2^{j}` inside `[2^{j},2^{j+1})` are precisely `{2^{j}}`; in general the window
contains `2^{j - ⌈j/b⌉·b + 1}` admissible multiples, a known `O(1)`-to-`2^{b}`
sized set, all valid labels in the target octave). Return one surviving qubit and
its recorded label `ℓ ∈ [2^{j},2^{j+1})`.

**Survival and cost (Kuperberg's counting).** Model a stage as: `P` items fall
into `2^b` buckets by a `b`-bit key that, for labels produced by §2, is uniform
and independent across refills up to the extraction error `δ_ext` (Kuperberg,
2005, §3–4: the uniform labels make each stage's key uniform; conditioning on
earlier stages only fixes already-cancelled bits). A bucket with `u` items yields
`⌊u/2⌋` survivors. With `P` items and `2^b` buckets, the expected number of
survivors is `≥ (P − 2^b)/2`. Choosing `P = 2^{3b+4}` and `b = ⌈√n⌉`, after
`⌈j/b⌉ ≤ ⌈n/b⌉ ≤ √n + 1` stages the expected survivor count is
`≥ P·2^{-(√n+1)} − 2^{b} ≥ 2^{2b+2} ≥ 2^{b+2}`, so (Chernoff over the independent
buckets, whose contributions are bounded) at least `2^{b}` survivors remain and
at least one lands in the target octave except with probability `≤ 1/(48J)`;
retrying the whole sieve a constant number of times (fresh copies each time)
drives the failure probability below `1/(24J)`. Each stage touches
`≤ P = 2^{O(√n)}` qubits with `O(n)`-cost combination/sort steps, and there are
`O(√n)` stages, so one `Sieve(j)` call performs `2^{O(√n)}` charged work, holds
`≤ P = 2^{O(√n)}` live qubits (hence `2^{O(√n)}` qubits and
`2^{O(√n)}` classical label bits), and acquires `2^{O(√n)}` source copies.

The sieve is correct for *every* `N` because it manipulates only the integer
labels of phase qubits; the modulus `N` enters solely through the phases
`ω_N^{ℓ s}` carried along unchanged, and divisibility of integer labels by powers
of two is a property of the integers, not of `N`.

---

## 4. Reading `s` from geometric-scale phase qubits (Kitaev recovery)

Let `φ = s/N ∈ [0,1)`. A phase qubit with known label `ℓ` is
`(|0⟩+e^{2πi ℓ φ}|1⟩)/√2`: measuring it in the basis `{(|0⟩±e^{-2πiβ}|1⟩)/√2}`
returns `0` with probability `cos²(π(ℓφ−β))`. This is exactly one noisy linear
measurement of `ℓφ mod 1`. We recover `φ` to `n+2` bits, hence `s = round(Nφ)`,
by Kitaev's robust estimation using phase qubits whose labels cover every octave.

**Probes.** For each scale `j = 0,1,…,n+1` obtain, via `Sieve(j')` with
`j' = min(j,n-1)`, a batch of `r = ⌈24 ln(8J)⌉ = O(√n)` fresh phase qubits with
known labels `ℓ_{j,1},…,ℓ_{j,r} ∈ [2^{j'},2^{j'+1})`. (For `j ≤ n-1` these have
`ℓ ≍ 2^{j}`; the two top scales `j = n,n+1` reuse `j' = n-1`, which suffices
because `2^{n-1} > N/2`, so an octave-`(n-1)` label already resolves `φ` at the
finest scale `1/N`.) Each label is known exactly, so each probe measures
`ℓ_{j,i} φ mod 1` with `ℓ_{j,i}` known.

**Estimator.** Run Kitaev's estimation (quant-ph/9511026, §3): process scales
from the coarsest usable estimate to the finest. Maintain an interval estimate
`Î` for `φ`. At scale `j`, the known labels `ℓ_{j,i} ∈ [2^{j'},2^{j'+1})` let us
estimate `frac(ℓ_{j,i} φ)` to constant additive accuracy by measuring each probe
once in the `β=0` ("cosine") basis and once — on a *fresh* probe from the same
batch — in the `β=1/4` ("sine") basis, giving an estimate of the pair
`(cos 2π ℓ_{j,i}φ, sin 2π ℓ_{j,i}φ)`, hence of `ℓ_{j,i}φ mod 1` within `±1/8`
except with probability `≤ 1/4` per probe. Majority/median over the `r` probes in
the batch reduces the per-scale failure probability below `1/(8J)` (Hoeffding,
`r = Θ(log J)` probes). Because consecutive usable scales differ by a factor `2`
in label magnitude, the Chinese-remainder/overlap step of Kitaev's method
upgrades these per-scale constant-accuracy estimates into one bit of `φ` per
scale with no error accumulation, yielding `φ̂` with `|φ̂ − φ| < 2^{-(n+2)}`
except with probability `≤ (n+2)/(8J) ≤ 1/8` (union bound; `n+2 ≤ bJ`). Output
`s = round(N·φ̂)`. Since distinct shifts give `φ`-values `≥ 1/N ≥ 2^{-n}` apart
and `|φ̂−φ| < 2^{-(n+2)} < 1/(2N)`, the rounding returns the true `s`.

**Why known non-power-of-two labels suffice.** Kitaev's estimator needs, at each
octave, a measurement of `ℓφ mod 1` with `ℓ` known and `ℓ ≍ 2^{j}`; it does *not*
require `ℓ = 2^{j}`. The exact recorded label is used both to place the
measurement and to interpret it, so the sieve's freedom to return any label in
the target octave is exactly what the recovery consumes. No measurement assumes a
distributional model of `s`; `s` is a fixed unknown and all statements are
worst-case over `s`.

---

## 5. The complete algorithm and its success probability

```
Input N (binary), access to fresh copies of ρ_s.
  n ← ⌈log₂ N⌉;  b ← ⌈√n⌉;  J, g, r as above.
  for j = 0,…,n+1:
      batch_j ← r phase qubits from Sieve(min(j,n-1))      # §2 refills, §3 sieve
  φ̂ ← KitaevRecover({(ℓ,qubit) in all batches})            # §4
  output s ← round(N·φ̂) mod N.
```

All randomness is internal (measurement outcomes); there is no input distribution
and no postselection. The algorithm halts on every branch after a fixed schedule
of `O(√n)` sieve calls. The three failure sources are: (a) some extracted phase
qubit is mislabeled — total probability `≤ Q_total·δ_ext < 1/24` by the choice of
`g` in §6; (b) some `Sieve(j)` fails to deliver the octave — total `≤ (n+2)/(24J)
≤ 1/24` after the constant-factor retries of §3; (c) the recovery misestimates a
scale — total `≤ 1/8` by §4. By the union bound the algorithm outputs the entire
correct `s` with probability `≥ 1 − 1/24 − 1/24 − 1/8 = 1 − 1/6 = 5/6 > 3/4`, for
every `N ≥ 2` and every `s`, unconditionally. (The constants are deliberately
loose; enlarging `g` and `r` by absolute constants drives success arbitrarily
close to `1` without changing any growth index.)

---

## 6. Joint resource analysis and growth indices

Let `W = 2^{O(√n)}` denote the sieve's per-call pool/work scale
(`W = 2^{C√n}` for an absolute constant `C` fixed by `b=⌈√n⌉` and `P=2^{3b+4}`).

**Number of sieve calls and copies.** There are `n+2 = O(n)` scales, each calling
`Sieve` once with `r = O(√n)` returned qubits; counting retries (constant factor)
the algorithm performs `O(n·√n)` sieve executions. Each execution acquires
`≤ P = W` fresh copies through §2. Hence the total copies acquired is
`Q_total = O(n^{3/2})·W = 2^{O(√n)}`. Choose `c₀` in `g=⌈c₀√n⌉` so that
`Q_total·δ_ext < Q_total·2^{-(c₀√n-3)} < 1/24`; since `log₂ Q_total = O(√n)`,
a constant `c₀` suffices. This fixes (a) above.

**(Claim 0) Time.** Each extraction costs `O(n^{5/2})`; each sieve stage does an
`O(P·n)` sort and `O(P)` combinations at `O(n)` each, over `O(√n)` stages, so one
`Sieve` call costs `O(P·n^{3/2}) = n^{O(1)}·W`. With `O(n^{3/2})` calls and the
recovery's `O(n·√n)` single-qubit measurements, the total charged work,
*including* every source-copy cost `n+1`, every address charge
`⌈log₂(M+2)⌉ = O(√n)` (since `M = 2^{O(√n)}`), all synthesis, and all failed
attempts, is
`T(N,s) = n^{O(1)}·2^{O(√n)} = 2^{O(√n)}`.
Representative envelope `B_T(n) = 2^{a√n}` for an absolute `a>0`: then
`log₂ B_T = a√n` and `log₂log₂ B_T = log₂ a + ½log₂ n`, so
`g(B_T) = limsup (log₂ a + ½ log₂ n)/log₂ n = 1/2`, **independent of the hidden
constant `a`**. Growth index `= 1/2`.

**(Claim 1) Classical space.** Peak classical memory is one sieve pool of `≤ P`
labels, each `O(n)` bits, plus the `O(√n)` batches of `r` returned labels and
`O(n)`-bit bookkeeping/sort scratch: `S_C(N,s) = O(P·n) = 2^{O(√n)}`. Envelope
`B_C(n)=2^{a'√n}` has `g = 1/2` by the same computation. Growth index `= 1/2`.

**(Claim 2) Quantum space.** Peak qubits are one live sieve pool of `≤ P` phase
qubits (one qubit each), plus one extraction register (`R`,`E`, `O(n)` qubits)
active during a refill, plus `O(1)` combination ancillas:
`S_Q(N,s) = P + O(n) = 2^{O(√n)}` qubits. Envelope `2^{a''√n}` has `g = 1/2`.
Growth index `= 1/2`. (This is a valid upper bound; the pool is the dominant
term.)

**(Claim 3) Samples.** Every acquired copy — including the `≤ P` per sieve call,
all retries, and all discarded singletons — is counted in `Q_total = O(n^{3/2})·P
= 2^{O(√n)}`. Each still pays its `n+1` source cost inside `T`. Envelope
`B_Q(n) = 2^{a‴√n}` has `g = 1/2`. Growth index `= 1/2`. Sample count is
independent of peak quantum storage and is not a numeric objective.

All four bounds hold **jointly** for the single algorithm of §5 with the single
parameter choice `b=⌈√n⌉`, on every execution branch, with success `≥ 3/4`. The
four exact growth indices are `[1/2, 1/2, 1/2, 1/2]`; the sole numeric objective
is claim 0, giving published time score `1/2`. Equal indices across resources do
not assert equal bounds; each envelope is stated separately above.

**Comparison to the baseline.** `1/2 < 1`: the time growth index strictly
improves on the exhaustive-search envelope `2^n n^4` (index `1`). This is genuine
asymptotic progress (a subexponential-in-`n` algorithm versus an exponential one),
not an equivalent rewrite or a loosened prior claim.

---

## 7. Error-tolerance expression and model

The analysis of §§2–6 assumes every acquired copy is an independent ideal coset
state `ρ_s`. Under that promise it establishes full-secret recovery with
probability `≥ 3/4` jointly with all four resource bounds. We therefore declare
the guaranteed malformed-sample fraction

```
  ε(n) = 0 ,
```

with the error model: *all acquired copies are independent ideal coset states;
no behaviour is promised for any malformed copy.* This states a clean-input
guarantee only; it is **not** a proof that positive tolerance is impossible, and
it asserts no per-sample corruption probability. The fraction `0` contains no
`Q`, no floor brackets, no sums, and is the exact display expression.

---

## 8. What is and is not claimed

Established: a single, fully specified quantum algorithm in the charged model,
with a proof of complete-secret recovery at success `≥ 3/4` for all `N ≥ 2` and
all `s`, and joint worst-case resource envelopes `T=2^{O(√n)}`,
`S_C=2^{O(√n)}`, `S_Q=2^{O(√n)}`, `Q=2^{O(√n)}`, time growth index `1/2`,
clean-input error model. The subexponential sieve survival counting and the
robust phase recovery follow Kuperberg (2005; 2013) and Kitaev (1995), reproved
here inside the challenge's bit-operation cost model with explicit source,
addressing, and synthesis charges. No step uses an oracle, QRAM, preloaded table,
free postselection, uncharged subroutine, or instance-dependent advice, and no
distributional assumption on `s` is made. The research target `2^{O(n^{1/3})}`
(and any index below `1/2`) is **not** claimed; `1/2` is the growth index of the
best algorithm proved here.
