# Unit-frame interval sieve for DCP over every Z_N: T = O(n^4 2^{(7/2)√n})

**Algorithm/configuration name:** `UFIS-7/2` (unit-frame interval sieve, b = ⌈(7/4)√n⌉, per-level factor 25/3, constants in §1).
All logarithms are base 2. N ≥ 2, n = ⌈log N⌉, s ∈ Z_N arbitrary, ω = e^{2πi/N}.
For real x, frac(x) ∈ [0,1) and ‖x‖ = min_{z∈Z}|x − z| (circular distance, in "turns").

**Credit.** The 2^{O(√n)} collision-sieve idea is Kuperberg's (SIAM J. Comput. 35(1), 2005); phase
reconstruction is Kitaev's (quant-ph/9511026). This document adds a self-contained algorithm for *every* N,
exact uniformity in the sieve, no arbitrary-angle rotations (hence no gate-synthesis error), worst-case resource
bounds and an explicit rational exponent constant 7/2 under `dcp-uniform-clifford-t-bit-operations-v1`.
We claim no improvement over the best known DCP algorithms; the claim is a complete proof in this challenge's model.

**How to read this document.** Every inequality used later is derived where it is stated. The probability tools are
fixed once, in §0, with the exact constants that are used.

## 0. Probability tools (exact forms used)

**(H) Hoeffding.** X₁..X_t independent with values in [a, a+2], mean μ each. Then
P(|(1/t)ΣX_k − μ| > δ) ≤ 2 exp(−2t²δ²/(t·2²)) = 2 exp(−tδ²/2). With δ = 1/4: ≤ 2e^{−t/32}.

**(C) Chernoff, lower tail.** X a sum of independent {0,1} variables with E X = μ, 0 < δ < 1:
P(X < (1−δ)μ) ≤ exp(−δ²μ/2). With δ = 1/2: P(X < μ/2) ≤ e^{−μ/8}. Monotonicity: if μ ≥ μ₀ > 0 and 0 < δ < 1, put
δ' = 1 − (1−δ)μ₀/μ ∈ [δ, 1); then P(X < (1−δ)μ₀) = P(X < (1−δ')μ) ≤ e^{−δ'²μ/2} ≤ e^{−δ²μ₀/2} (as δ'²μ is increasing in μ). In particular P(X < μ₀/2) ≤ e^{−μ₀/8}.

**(E) Exponentials to powers of two.** For y ≥ 0, e^{−y} ≤ 2^{−y} (since e > 2). Hence for t = 32⌈log X⌉:
e^{−t/32} ≤ 2^{−⌈log X⌉} ≤ 1/X, and e^{−t/2} ≤ 2^{−16⌈log X⌉} ≤ X^{−16}.

**(U) Union bound.** P(∪A_k) ≤ Σ P(A_k).

## 1. Parameters (all computed classically in poly(n) time)

| symbol | definition |
|---|---|
| r | ⌊log N⌋, so 2^r ≤ N < 2^{r+1} |
| g | least integer ≥ 2 with gcd(g, N) = 1 (Lemma 1: g ≤ 4nL, L = ⌈log(n+1)⌉ + 1) |
| p | ⌈log(g+1)⌉, so g + 1 ≤ 2^p ≤ 2g + 2 |
| m | least integer ≥ 1 with g^{m−1} ≥ N |
| b | ⌈(7/4)√n⌉, i.e. the least integer b ≥ 1 with 16b² ≥ 49n |
| d | ⌈(r − p − 1)/b⌉ if r > p + 1, else 0 |
| t | 32⌈log(64 m (d + p + 2))⌉ |
| M_d | max(2^{p+13} t, 2^{b+7});  M_{ℓ−1} = ⌈(25/3) M_ℓ⌉ for ℓ = d, d−1, ..., 1 |
| Q | 4 m M_0 if d ≥ 1;  m (p+1) 2^{p+5} t if d = 0 |
| t_F | 32⌈log(64 (n+1) Q)⌉ |
| K | ⌈log(16 Q)⌉ + 1 |

Every quantity is a fixed function of N; nothing depends on s except measurement outcomes.

**Derived parameter facts.**
- (P1) m ≤ n + 1: g ≥ 2 gives g^n ≥ 2^n ≥ N (as n = ⌈log N⌉), so m − 1 ≤ n.
- (P2) b ≥ (7/4)√n and b < (7/4)√n + 1, so 2^b < 2·2^{(7/4)√n}.
- (P3) d ≤ (4/7)√n + 1: if d ≥ 1, d < (r − p − 1)/b + 1 ≤ r/b + 1 ≤ n/((7/4)√n) + 1 = (4/7)√n + 1 (as r ≤ n).
- (P4) If d = 0 then r ≤ p + 1, so N < 2^{r+1} ≤ 2^{p+2}.
- (P5) 2^p ≤ 2g + 2 ≤ 8nL + 2 = O(n log n); m(d+p+2) = O(n²), so t = O(log n) and 2^{p+13} t = O(n log² n).
- (P6) List sizes. M_{ℓ−1} ≥ (25/3)M_ℓ, so M_d ≤ M_ℓ ≤ (3/25)M_{ℓ−1} for 1 ≤ ℓ ≤ d. Also M_{ℓ−1} ≤ (25/3)M_ℓ + 1, so with
  A_ℓ = M_ℓ + 3/22: A_{ℓ−1} ≤ (25/3)M_ℓ + 25/22 = (25/3)A_ℓ. Hence M₀ ≤ A₀ ≤ (25/3)^d A_d ≤ (25/3)^d (M_d + 1).
- (P7) 25/3 ≤ 2^{49/16}: equivalently 25^{16} ≤ 3^{16}·2^{49}, i.e. 23283064365386962890625 ≤ 24233149581890213117952.

**Lemma 1 (small coprime base).** g ≤ 4nL with L = ⌈log(n+1)⌉ + 1.
*Proof.*
(i) lcm(1..x) ≥ 2^{x−2} for every integer x ≥ 1. For x ≤ 2 this is trivial. Let k ≥ 1 and
I = ∫₀¹ x^k(1−x)^k dx. Expanding (1−x)^k by the binomial theorem,
I = Σ_{j=0}^{k} (−1)^j C(k,j) ∫₀¹ x^{k+j} dx = Σ_{j=0}^{k} (−1)^j C(k,j)/(k+j+1).
Each denominator k+j+1 lies in [1, 2k+1], so D·I is an integer, where D = lcm(1..2k+1). I > 0 because the integrand is
positive on (0,1), so D·I ≥ 1. Also x(1−x) ≤ 1/4 on [0,1], so I ≤ 4^{−k}. Hence D ≥ 1/I ≥ 4^k = 2^{(2k+1)−1}.
So lcm(1..x) ≥ 2^{x−1} for odd x ≥ 3. For even x ≥ 4, lcm(1..x) ≥ lcm(1..x−1) ≥ 2^{x−2}.
(ii) Suppose every prime q ≤ x divides N, where x = 4nL. Distinct primes dividing N number at most log N ≤ n (each is ≥ 2).
Write lcm(1..x) = Π_{q ≤ x} q^{e_q} with e_q maximal subject to q^{e_q} ≤ x. Then each factor is ≤ x and there are ≤ n
factors, so lcm(1..x) ≤ x^n.
(iii) log x = 2 + log n + log L. Since L − 1 = ⌈log(n+1)⌉ ≥ log(n+1) > log n, and log L ≤ L − 1 (as 2^{L−1} ≥ L for L ≥ 1),
log x ≤ 2 + 2(L − 1) = 2L. Then x^n ≤ 2^{2nL}. But by (i), lcm(1..x) ≥ 2^{4nL−2}, and 4nL − 2 > 2nL because nL ≥ 2
(n ≥ 1, L ≥ 2). So 2^{2nL} < lcm(1..x) ≤ x^n ≤ 2^{2nL}, a contradiction.
Therefore some prime ≤ 4nL does not divide N, and g ≤ 4nL. ∎

## 2. Primitives

**2.1 Fourier decomposition of a copy.** Let U|y⟩ = |y+1 mod N⟩ on Z_N and |l̂⟩ = N^{−1/2} Σ_y ω^{−ly}|y⟩.
*Derivation.*
- Eigenvector: U|l̂⟩ = N^{−1/2} Σ_y ω^{−ly}|y+1⟩ = N^{−1/2} Σ_{y'} ω^{−l(y'−1)}|y'⟩ = ω^{l}|l̂⟩.
- Inversion: N^{−1/2} Σ_l ω^{lx}|l̂⟩ = (1/N) Σ_y (Σ_l ω^{l(x−y)})|y⟩ = |x⟩, since Σ_l ω^{lz} = N·[z ≡ 0].
- Source term: put |ψ_l⟩ = (|0⟩ + ω^{ls}|1⟩)/√2. Then
  (|0,x⟩ + |1,x+s⟩)/√2 = N^{−1/2} Σ_l (ω^{lx}|0⟩ + ω^{l(x+s)}|1⟩)/√2 ⊗ |l̂⟩ = N^{−1/2} Σ_l ω^{lx}|ψ_l⟩|l̂⟩.
- Mixing over uniform x: the copy is ρ_s = (1/N) Σ_x |φ_x⟩⟨φ_x| with |φ_x⟩ the line above, so
  ρ_s = (1/N²) Σ_{l,l'} (Σ_x ω^{(l−l')x}) |ψ_l⟩⟨ψ_{l'}| ⊗ |l̂⟩⟨l̂'| = (1/N) Σ_{l∈Z_N} |ψ_l⟩⟨ψ_l| ⊗ |l̂⟩⟨l̂|.   (1)

So a copy is exactly a uniformly random **true label** l ∈ Z_N carried by |ψ_l⟩|l̂⟩, and distinct copies have independent labels.

**2.2 Hadamard tests (exact Clifford+T).** Let |e⟩ satisfy V|e⟩ = e^{2πiφ}|e⟩.
*X-test:* |0⟩|e⟩ →H→ (|0⟩+|1⟩)|e⟩/√2 →c-V→ (|0⟩ + e^{2πiφ}|1⟩)|e⟩/√2 →H→
((1+e^{2πiφ})|0⟩ + (1−e^{2πiφ})|1⟩)|e⟩/2. Outcome 0 has probability |1+e^{2πiφ}|²/4 = (2 + 2cos 2πφ)/4 = (1 + cos 2πφ)/2.
*Y-test:* insert S† before the last H. The ancilla becomes (|0⟩ + e^{2πi(φ−1/4)}|1⟩)/√2, so outcome 0 has probability
(1 + cos(2πφ − π/2))/2 = (1 + sin 2πφ)/2. In both tests |e⟩ is returned unchanged.
*Circuit for V = U^c* (c = 2^j mod N, a classical constant): controlled addition of c modulo N on the n-bit register.
Reversible implementation with O(n) ancillas (control qubit q, data register x ∈ [0,N), one (n+1)-bit work register, flag f = 0):
(a) load C = q·c into an n-bit ancilla register (one CNOT from q per 1-bit of c), so C ∈ {0, c};
(b) add C into x extended to n+1 bits (ripple-carry, O(n) Toffoli/CNOT): x + C ∈ [0, 2N);
(c) subtract the constant N (O(n) gates) and copy the sign bit into f (1 CNOT), so f = [x + C < N];
(d) controlled on f, add N back (O(n) gates); the register now holds y = (x + C) mod N, with top bit 0;
(e) clear f by f ⊕= [y ≥ C], computed by an O(n)-gate comparator and uncomputed afterwards;
(f) unload C (the same CNOTs as in (a)).
*Why (e) clears f exactly.* If x + C < N then f = 1 and y = x + C ≥ C. If x + C ≥ N then f = 0 and y = x + C − N < C (as x < N).
So f = [y ≥ C] in every case, including q = 0 (C = 0, f = 1, y = x ≥ 0), and (e) returns f to 0 on every branch. All ancillas end in |0⟩,
so the circuit acts as |q⟩|x⟩ ↦ |q⟩|x + q·c mod N⟩, i.e. exactly controlled-U^c, and the test probabilities above are exact.
Every gate is X, CNOT or Toffoli, and Toffoli = 7 T/T† gates plus Cliffords, so one test is O(n) Clifford+T gates, exactly.
*Phase qubit tests.* On |ψ_λ⟩ itself (no register) the X-test and Y-test are the single-qubit measurements of X and Y
(apply H, or S†H, then measure). By the same calculation outcome 0 has probabilities (1+cos 2πθ)/2 and (1+sin 2πθ)/2, with θ = frac(λs/N).

**2.3 Octant estimator.** Run t X-tests and t Y-tests, with outcome-0 counts c₊ and s₊. Put C = 2c₊ − t and S = 2s₊ − t.
Each test contributes ±1 with mean cos 2πθ (resp. sin 2πθ), so C/t and S/t are means of t independent ±1 variables.
The octant o ∈ {0..7} of the point (C,S) (the sector [o·π/4, (o+1)·π/4)) is decided from sign(C), sign(S) and whether |C| ≤ |S|,
because the octant boundaries are the axes and the diagonals; ties go to a fixed side. Output α = (2o+1)/16, the octant midpoint in turns.
*Accuracy.* Assume |C/t − cos 2πθ| ≤ 1/4 and |S/t − sin 2πθ| ≤ 1/4. Then the point z = (C,S)/t satisfies |z − e^{2πiθ}| ≤ √(1/16+1/16) = √2/4.
A point within distance δ < 1 of a unit vector makes an angle of at most arcsin δ with it, so
arg z differs from 2πθ by at most arcsin(√2/4) = 0.36137... rad = 0.05751... turns. α is within 1/16 turns of arg z (same octant).
Hence ‖α − θ‖ ≤ 1/16 + 0.0576 < 0.121 =: ε₀. Note ε₀ < 1/6.
*Failure probability.* By (H) with δ = 1/4, each of the two assumptions fails with probability ≤ 2e^{−t/32}; by (U), the estimate fails with probability ≤ 4e^{−t/32}.

**Lemma 2 (base-c reconstruction).** Let c ≥ 2, φ ∈ [0,1), θ_j = frac(c^j φ) for 0 ≤ j < J, and α_j with ‖α_j − θ_j‖ ≤ ε,
where ε < 1/(2(c+1)). Set θ̃_{J−1} = α_{J−1}. For j = J−2 down to 0, let θ̃_j be whichever candidate frac((θ̃_{j+1} + ρ)/c),
ρ ∈ {0..c−1}, is closest to α_j. Then ‖θ̃_j − θ_j‖ ≤ ε c^{−(J−1−j)} for every j.
*Proof.* Downward induction; the case j = J−1 is the hypothesis. Assume e := ‖θ̃_{j+1} − θ_{j+1}‖ ≤ ε c^{−(J−2−j)} ≤ ε.
Since θ_{j+1} = frac(cθ_j), θ_j = frac((θ_{j+1} + ρ*)/c) for one ρ* ∈ {0..c−1}. The c candidates are the points
frac((θ̃_{j+1}+ρ)/c), equally spaced at distance 1/c on the circle. The candidate with ρ* lies within e/c of θ_j, so every other
candidate is at distance ≥ 1/c − e/c from θ_j. Their distances to α_j are therefore
  correct candidate: ≤ ε + e/c;   any other: ≥ (1 − e)/c − ε.
The correct one is strictly closer because (ε + e/c) < (1−e)/c − ε ⇔ 2ε + 2e/c < 1/c, and
2ε + 2e/c ≤ 2ε(1 + 1/c) = 2ε(c+1)/c < 1/c by ε < 1/(2(c+1)). So θ̃_j is the candidate with ρ*, and
‖θ̃_j − θ_j‖ = e/c ≤ ε c^{−(J−1−j)}. ∎
*Exact arithmetic.* All α are multiples of 1/16, and each step divides by c and adds ρ/c, so every candidate is a rational with
denominator 16·c^{J−1}. For c = 2, J ≤ n + 1 this is 16·2^n; for the composite schedule it is 16·2^p·g^{m−1}. Both have
O(n) bits, since g^{m−2} < N gives (m−1) log g < log N + log g = O(n).

**2.4 Fourier sampling of a copy (reading the true label).**
For j = 0..n, run t_F X-tests and t_F Y-tests with V = U^{2^j mod N} on the copy's Z_N register. By (1) the register is |l̂⟩, an eigenvector
of U^{2^j} with eigenvalue ω^{2^j l} = e^{2πi frac(2^j l/N)}. Form octant estimates α_j of θ_j = frac(2^j l/N) = frac(2^j φ) with φ = l/N.
Apply Lemma 2 with c = 2, J = n+1, ε = ε₀ < 1/6 = 1/(2(2+1)). Record l* = round(N θ̃₀) mod N.
*Correctness given good estimates.* If all n+1 estimates are within ε₀, Lemma 2 gives ‖θ̃₀ − l/N‖ ≤ ε₀ 2^{−n} ≤ ε₀/N < 1/(2N)
(using 2^n ≥ N). The nearest multiple of 1/N to θ̃₀ is then l/N, so l* = l.
*Failure probability.* (U) over n+1 estimates, each failing w.p. ≤ 4e^{−t_F/32}: P(l* ≠ l) ≤ 4(n+1) e^{−t_F/32}.
By (E) with X = 64(n+1)Q: e^{−t_F/32} ≤ 1/(64(n+1)Q), so P(l* ≠ l) ≤ 4(n+1)/(64(n+1)Q) = 1/(16Q).
Afterwards the register is discarded; by (1), given l the register is |l̂⟩ in tensor product with the qubit |ψ_l⟩, so discarding it leaves |ψ_l⟩.

**2.5 Combination.** For phase qubits |ψ_{k₁}⟩|ψ_{k₂}⟩ apply CNOT (control first, target second) and measure the second qubit.
*Derivation.* Writing a = ω^{k₁s}, c = ω^{k₂s}:
(|0⟩+a|1⟩)(|0⟩+c|1⟩)/2 = (|00⟩ + c|01⟩ + a|10⟩ + ac|11⟩)/2 →CNOT→ (|00⟩ + c|01⟩ + a|11⟩ + ac|10⟩)/2
= [(|0⟩ + ac|1⟩)|0⟩ + (c|0⟩ + a|1⟩)|1⟩]/2.
Outcome 0 (probability ‖(|0⟩+ac|1⟩)/2‖² = 1/2) leaves (|0⟩ + ω^{(k₁+k₂)s}|1⟩)/√2 = |ψ_{k₁+k₂}⟩.
Outcome 1 (probability 1/2) leaves (c|0⟩ + a|1⟩)/√2 = c·(|0⟩ + ω^{(k₁−k₂)s}|1⟩)/√2, i.e. |ψ_{k₁−k₂}⟩ up to the global phase c.
The outcome probabilities are exactly 1/2 and do not depend on k₁, k₂ or s.
*Negation.* X|ψ_k⟩ = (|1⟩ + ω^{ks}|0⟩)/√2 = ω^{ks}(|0⟩ + ω^{−ks}|1⟩)/√2, i.e. |ψ_{−k}⟩ up to global phase.

**2.6 Exact Bernoulli coins.** Target: Bernoulli(a/q) with integers 0 ≤ a ≤ q, q ≥ 1. Let w = ⌈log q⌉, so 2^{w−1} < q ≤ 2^w
(w = 0 when q = 1). A round draws w fair bits (H on |0⟩, measure), forming U uniform on [0, 2^w); it *stops* if U < q and returns [U < a].
Up to K rounds are run; if none stops, the whole run **aborts** (outputs 0).
*Exactness.* Conditioned on the round that stops, U is uniform on [0, q), so P(return 1 | stop) = a/q exactly.
*Abort probability.* A round fails to stop with probability (2^w − q)/2^w < 1/2 (since q > 2^{w−1}); rounds are independent, so
P(abort) < 2^{−K} ≤ 2^{−log(16Q) − 1} = 1/(32Q) per coin.
In the sieve q = W − |v| ≤ W ≤ 2^r ≤ 2^n, so w ≤ n.

## 3. Algorithm UFIS-7/2

For each frame j = 0..m−1 (fresh copies per frame), with unit a_j = g^{−j} mod N (it exists because gcd(g,N) = 1):

*Case d = 0 (only finitely many N; see (P4)).* For each i = 0..p, acquire 2^{p+5} t copies and Fourier-sample them (2.4).
Keep the copies with a_j l* ≡ −2^i (mod N), and abort if fewer than 2t remain. Apply X to the kept qubits (2.5, negation),
so that, as in the case d ≥ 1, each holds |ψ_λ⟩ with λ = 2^i g^j.

*Case d ≥ 1.* Acquire 4M₀ copies and Fourier-sample each; the frame label is u = a_j l* mod N ∈ [0,N). Keep copies with u < 2^r and
discard the others immediately. Abort if fewer than M₀ remain; otherwise keep the first M₀ in acquisition order.
The list now holds M₀ phase qubits with frame labels in I₀ = [0, 2^r). Set ρ = r.
Level ℓ = 1..d: let β = min(b, ρ − p − 1) and W = 2^{ρ−β}. Stably sort the records (frame label, qubit address) by
bucket index ⌊(u − lo(I))/W⌋, which gives 2^β buckets of width W. Within each bucket, pair records 1–2, 3–4, ... in list order.
For each pair (u₁,u₂): combine (2.5). On outcome 0, discard. On outcome 1 the new record is v = u₁ − u₂ ∈ (−W, W), an integer
*not* reduced mod N. Discard unless v ∈ [−W/2, W/2); then keep it with a coin of probability (W/2)/(W − |v|) ≤ 1 (2.6, a = W/2, q = W − |v|).
Abort if fewer than M_ℓ records survive; otherwise keep the first M_ℓ. Set ρ ← ρ − β and I = [−W/2, W/2), an interval of length 2^ρ.
*Level count.* While ρ − p − 1 > b, each level lowers ρ by b; the final level lowers it by ρ − p − 1. Hence after d = ⌈(r−p−1)/b⌉ levels,
ρ = p + 1 and I_d = [−2^p, 2^p).
*Selection.* For each i = 0..p take the records with v = −2^i ∈ I_d; abort if fewer than 2t. Apply X to the selected qubits (2.5, negation).

*Estimation.* For each (j,i) use t selected qubits for X-tests and t for Y-tests (2.2) to get an octant estimate α_{j,i} (2.3).
Lemma 2 (c = 2, J = p+1) on (α_{j,i})_i gives β_j ≈ frac(g^j s/N); Lemma 2 (c = g, J = m) on (β_j)_j gives θ̃₀; output round(N θ̃₀) mod N.

**Label bookkeeping (invariant).** Each record's true label k and frame label u satisfy a_j k ≡ u (mod N).
Initially u = a_j l* mod N, which equals a_j k when l* = l. A combination with outcome 1 maps true labels (k₁,k₂) to k₁ − k₂ (2.5)
and frame labels to u₁ − u₂ ≡ a_j k₁ − a_j k₂ = a_j(k₁ − k₂). So a final record with v = −2^i has a_j k ≡ −2^i, i.e. k ≡ −2^i g^j.
After X the qubit is |ψ_λ⟩ with λ = 2^i g^j, whose X/Y tests have phase θ_{j,i} = frac(2^i g^j s/N) = frac(2^i φ_j), φ_j = frac(g^j s/N).

## 4. Correctness

**Ideal process.** The same algorithm, except that recorded labels equal true labels (l* := l) and coins never abort (run until a round stops).
*Coupling.* Run real and ideal on the same measurement randomness. They differ only if some copy has l* ≠ l or some coin aborts.
- Misreads: at most Q copies, each ≤ 1/(16Q) by 2.4; by (U), ≤ 1/16.
- Coin aborts: coins are used only at sieve levels, at most one per pair. In a frame the level-ℓ pairs number ≤ M_{ℓ−1}/2, so a frame uses
  ≤ Σ_{ℓ=1}^{d} M_{ℓ−1}/2 ≤ (M₀/2)(1 + 3/25 + (3/25)² + ...) = (M₀/2)(25/22) < M₀ coins (P6), and all frames together < m M₀ ≤ Q. Each aborts w.p. ≤ 1/(32Q); by (U), ≤ 1/32.
So P(real ≠ ideal) ≤ 1/16 + 1/32. It remains to show that the ideal process outputs s with probability ≥ 1 − 1/64 − 1/16.

**Lemma 3 (exact uniformity).** In the ideal process, conditioned on all bucket indices, pairings, combination outcomes, keep decisions
and list truncations observed so far, the frame labels of the list entering level ℓ are i.i.d. uniform on an interval I of length 2^ρ.
*Proof.* Level 0. By (1) the true labels are i.i.d. uniform on Z_N. The map l ↦ a_j l mod N is a bijection of Z_N, so u is i.i.d. uniform on [0,N).
Conditioning a uniform variable on u < 2^r makes it uniform on [0, 2^r). Which copies are kept depends only on the events {u < 2^r}
and acquisition order, not on the values of the kept labels, so the kept list is i.i.d. uniform on I₀ = [0,2^r).
Step ℓ. Let the input labels be i.i.d. uniform on I = [lo, lo + 2^ρ). Write u = lo + W·B + O with bucket B ∈ [0,2^β) and offset O ∈ [0,W).
Since 2^ρ = 2^β·W, (B, O) is uniform on [0,2^β) × [0,W), so B and O are independent and uniform; conditioning on all B's leaves the O's i.i.d.
uniform on [0,W). The pairing is a function of the B's and list order only. For a pair in one bucket, v = u₁ − u₂ = O₁ − O₂, and for |v| < W
  P(O₁ − O₂ = v) = #{(o₁,o₂) ∈ [0,W)² : o₁ − o₂ = v}/W² = (W − |v|)/W².
The combination outcome is independent of everything (2.5) and has probability 1/2. Given outcome 1, for v ∈ [−W/2, W/2)
  P(v and kept) = (W − |v|)/W² · (W/2)/(W − |v|) = 1/(2W),
which is the same for all W values of v. Hence P(kept) = W · 1/(2W) = 1/2, and conditioned on kept, v is uniform on [−W/2, W/2).
Distinct pairs use disjoint offsets and independent coins and measurements, so the kept values are independent. Their order in the output list depends only
on bucket indices and pair order, and truncation to the first M_ℓ depends only on the count of kept records. So the output labels are i.i.d. uniform
on [−W/2, W/2), of length W = 2^{ρ−β}. ∎

**Lemma 4 (no abort in the ideal process).** Each of the following abort events has probability ≤ e^{−t/2}.
(a) *Initial filter.* X = #{kept} ~ Bin(4M₀, π) with π = 2^r/N > 2^r/2^{r+1} = 1/2, so μ = 4M₀π > 2M₀. By (C) (monotone form, μ₀ = 2M₀):
P(X < M₀) ≤ e^{−2M₀/8} = e^{−M₀/4}.
(b) *Level ℓ.* Input size M := M_{ℓ−1} ≥ M_d ≥ 2^{b+7} ≥ 128·2^β (P6). A bucket with an odd count leaves one record unpaired, so at most 2^β ≤ M/128
records are unpaired and the number of pairs is P ≥ (M − M/128)/2 = 127M/256. By Lemma 3 and 2.5 each pair survives independently with probability
(1/2)·(1/2) = 1/4, so the survivor count has mean μ = P/4 ≥ 127M/1024 =: μ₀. No abort needs M_ℓ ≤ (3/25)M survivors (P6), and
(3/25)M = (3072/3175)μ₀ = (1 − δ)μ₀ with δ = 103/3175. By (C), monotone form:
P(survivors < M_ℓ) ≤ P(survivors < (1−δ)μ₀) ≤ e^{−δ²μ₀/2} = e^{−cM} with c = (103/3175)²·(127/1024)/2 = 1347343/20645120000 > 1/15360
(as 15360·1347343 = 20695188480 > 20645120000).
(c) *Selection, d ≥ 1.* By Lemma 3 each of the M_d final labels is uniform on I_d, of size 2^{p+1}, so equals −2^i with probability 2^{−(p+1)}; the
count has mean M_d 2^{−(p+1)} ≥ 2^{p+13}t/2^{p+1} = 4096t ≥ 4t. By (C) with δ = 1/2: P(count < 2t) ≤ e^{−4t/8} = e^{−t/2}.
*Selection, d = 0.* Each of 2^{p+5}t copies has a_j l ≡ −2^i with probability exactly 1/N > 2^{−(p+2)} (P4), mean > 8t; P(< 2t) ≤ P(< 4t) ≤ e^{−8t/8} ≤ e^{−t/2}.
*Common bound.* M₀ ≥ M_d ≥ 2^{p+13}t, so M₀/4 ≥ t/2. And cM ≥ M_d/15360 ≥ 2^{p+13}t/15360 ≥ 2^{15}t/15360 > 2t ≥ t/2 (p ≥ 2, as g + 1 ≥ 3). So (a), (b), (c) are each ≤ e^{−t/2}.
*Total.* Per frame there are at most 1 + d + (p+1) = d + p + 2 abort points. By (U) and (E) with X = 64m(d+p+2):
P(any abort) ≤ m(d+p+2) e^{−t/2} ≤ m(d+p+2)·X^{−16} = X^{−15}/64 < 1/64.

**Lemma 5 (estimation).** In the ideal process with no abort, each selected qubit for (j,i) is exactly |ψ_λ⟩ with λ = 2^i g^j (bookkeeping invariant),
and fresh qubits are used for every test, so the 2t test outcomes are independent with the probabilities of 2.2.
*Estimates.* By 2.3 and (E) with X = 64m(d+p+2), each α_{j,i} fails to be within ε₀ of θ_{j,i} with probability ≤ 4e^{−t/32} ≤ 4/(64m(d+p+2)).
There are m(p+1) estimates, so by (U) some estimate fails with probability ≤ 4m(p+1)/(64m(d+p+2)) < 4/64 = 1/16.
*Reconstruction.* Suppose all estimates are good. In frame j, θ_{j,i} = frac(2^i φ_j); Lemma 2 with c = 2, J = p + 1, ε = ε₀ < 1/6 gives
‖β_j − φ_j‖ ≤ ε₀ 2^{−p}. Since 2^p ≥ g + 1 and ε₀ < 1/2, this is < 1/(2(g+1)). Now φ_j = frac(g^j φ₀) with φ₀ = s/N, so Lemma 2 applies with c = g,
J = m, ε = ε₀2^{−p} < 1/(2(g+1)), giving ‖θ̃₀ − s/N‖ ≤ ε₀2^{−p} g^{−(m−1)} < 1/(2(g+1)) · (1/N) < 1/(2N), using g^{m−1} ≥ N.
The nearest multiple of 1/N to θ̃₀ is s/N, so the output is s.

**Theorem (correctness).** For every N ≥ 2 and every s ∈ Z_N, UFIS-7/2 outputs s with probability at least
1 − (1/16 + 1/32) − 1/64 − 1/16 = 1 − (4 + 2 + 1 + 4)/64 = 53/64 > 3/4 > 2/3.
(The terms are misreads, coin aborts, sieve aborts and estimation failures, combined by (U) through the coupling.)

## 5. Resources (worst case, every branch; no restarts)

All copy counts and loop bounds are fixed functions of N; an abort only stops the run early, so every branch is bounded by the full run.
Let Λ = ⌈log(M + 2)⌉ be the address cost, where M is the peak number of allocated bits and qubits.

**5.1 The exponent 7/2.** Only finitely many N have d = 0 (P4, P5: N < 2^{p+2} = O(n log n) forces n = O(1)), and their cost is a constant.
So assume d ≥ 1.
- M_d = max(2^{p+13}t, 2^{b+7}). By (P2), 2^{b+7} < 256·2^{(7/4)√n}. By (P5), 2^{p+13}t = O(n log² n) ≤ 2^{(7/4)√n} for all n ≥ n₀
  (n₀ an absolute constant), and for n < n₀ it is a constant. Hence M_d = O(2^{(7/4)√n}).
- (25/3)^d. By (P3) and (P7), (25/3)^d ≤ (25/3)·(25/3)^{(4/7)√n} ≤ (25/3)·2^{(49/16)(4/7)√n} = (25/3)·2^{(7/4)√n}.
- M₀ ≤ (25/3)^d (M_d + 1) (P6) = O(2^{(7/4)√n} · 2^{(7/4)√n}) = O(2^{(7/2)√n}).  (7/4 + 7/4 = 7/2: the sieve depth gives (4/7)·log(25/3) ≤ 7/4,
  the bucket count gives 7/4. The per-level factor 25/3 is close to the true per-level yield 1/8; any factor > 8 works with a larger M_d.)
- Q = 4mM₀ ≤ 4(n+1)M₀ by (P1), so **Q = O(n 2^{(7/2)√n})**.
- log Q = (7/2)√n + O(log n) = O(√n). Hence t_F = 32⌈log(64(n+1)Q)⌉ = O(√n) and K = ⌈log 16Q⌉ + 1 = O(√n); t = O(log n) by (P5).
- M (peak storage, below) = O(n 2^{(7/2)√n}), so Λ = O(√n).

**5.2 S_Q.** In a frame the stored phase qubits never exceed 4M₀: copies are processed one at a time, rejected ones are discarded at once, and the list only
shrinks across levels. While a copy is Fourier-sampled, its n-qubit register, one test ancilla and the O(n) adder ancillas are also live.
Frames run sequentially and release all qubits. So **S_Q ≤ 4M₀ + O(n) = O(2^{(7/2)√n})**.

**5.3 S_C.** Each record holds a frame label (≤ n+1 bits, since |v| ≤ 2^r), a qubit address (O(log M₀) = O(√n) bits) and a bucket key (≤ b bits),
O(n) bits in all. There are ≤ 4M₀ records, and the merge sort uses a buffer of the same size: O(n M₀) bits. Additional storage: m(p+1) estimates and
m reconstructed β_j of O(n) bits each, the constants 2^j mod N and g^{−j} mod N (O(n²) bits), counters and parameters (O(n) bits each).
So **S_C = O(n 2^{(7/2)√n})**.

**5.4 T.** Every gate, measurement, bit operation and memory access is charged, and each is multiplied by the O(Λ) = O(√n) addressing cost.
(i) *Source acquisition:* Q copies of n+1 qubits: O(nQ).
(ii) *Fourier sampling,* per copy: 2(n+1)t_F tests = O(n·√n); each test has O(n) gates, each charged O(√n): O(n·√n·n·√n) = O(n³).
Classical post-processing per copy: counts (O(t_F log t_F)), octants, n+1 steps of Lemma 2 on O(n)-bit numbers (O(n) each), rounding and one
multiplication by N (O(n²)): O(n²) bit operations, charged O(√n) each: O(n^{5/2}). Per copy O(n³), total **O(n³Q)**.
(iii) *Sieve,* per frame and level: a merge sort of ≤ 4M₀ records does O(M₀ log M₀) = O(M₀√n) record comparisons/moves; each touches O(n) bits at
O(√n) addressing: O(M₀ · √n · n · √n) = O(n² M₀). Over d = O(√n) levels and m frames: O(m n^{5/2} M₀) = O(n^{5/2} Q).
Combinations (one CNOT, one measurement per pair) and coins (≤ K = O(√n) rounds of w ≤ n fair bits and an n-bit comparison), < Q coins in total
(§4): O(Q·√n·n·√n) = O(n² Q).
(iv) *Initial filter and frame labels:* one O(n²) modular multiplication per copy, charged O(√n): O(n^{5/2} Q).
(v) *Selection and estimation:* 2t·m(p+1) single-qubit tests and O(m(p+1)·n) + O(m·g·n) reconstruction work: poly(n).
(vi) *Parameter computation:* gcd trials up to 4nL, modular inverses and powers, logarithms: poly(n).
The largest term is (ii), so **T = O(n³ Q) = O(n³ · n 2^{(7/2)√n}) = O(n⁴ 2^{(7/2)√n})**.

| resource | bound | structured envelope | index |
|---|---|---|---|
| T | O(n⁴ 2^{(7/2)√n}) | 2^{(7/2) n^{1/2}} n⁴ | 1/2 |
| S_C | O(n 2^{(7/2)√n}) | 2^{(7/2) n^{1/2}} n | 1/2 |
| S_Q | O(2^{(7/2)√n}) | 2^{(7/2) n^{1/2}} | 1/2 |
| Q | O(n 2^{(7/2)√n}) | 2^{(7/2) n^{1/2}} n | 1/2 |

**5.5 Growth index.** For B(n) = 2^{c√n} n^k with c = 7/2 and fixed k ≥ 0, log B = c√n + k log n, and for n ≥ 2
log log B = log(c√n + k log n) = (1/2) log n + log(c + k log n/√n) = (1/2) log n + O(1), since k log n/√n is bounded.
So (log log B)/(log n) → 1/2 and g(B) = 1/2 for all four envelopes.

## 6. Error tolerance

ε(n) = 0, with error model "All acquired copies are independent ideal coset states." The guarantee assumes every acquired copy is an independent ideal coset state ρ_s. No malformed-sample robustness is claimed for this configuration.

## 7. Sanity check (not part of the proof)

`sim/dcp_m2.py` samples every measurement from its exact distribution. With the proof's exact parameters it recovers s in every trial for
N ∈ {2, 3, 5, 6, 12, 30} (d = 0), and in 8/8 trials with d = 1 (N ∈ {16, 20, 26, 32}; t = 352, M₁ = 11534336, M₀ = 96119467,
4–6·10⁸ copies Fourier-sampled per trial, 0 misreads). The d = 1 runs stop acquiring once M₀ copies pass the initial filter. The algorithm (§3) still measures
later copies, but their outcomes are never used: the no-abort decision and the kept list are fixed by then. So the output distribution is unchanged. d ≥ 2 first occurs at N = 1024 (t = 384, M₀ = 873813334, M₁ = 104857600, M₂ = 12582912). A flat-memory variant of the same
simulator (int16 labels, chunked sampling, bucket-by-bucket pairing in list order with bucket-major output, identical to the stable sort) recovers s
there in 2/2 trials with the exact constants (7.0·10⁹ copies Fourier-sampled per trial, 0 misreads, about 10 GB peak resident memory in the main process, excluding the 8 sampling workers). Larger N with d ≥ 2 are
checked through the §4 ideal process (recorded label = true label) with reduced t and M_d = max(2^17, 2^{b+7}), testing the sieve and
reconstruction logic: s is recovered with no abort in every trial for N ∈ {1001, 4096, 30030, 65521}. `sim/audit_constants.py` checks (P2),
(P3), (P6), Lemma 4(b) at every level and 4(c) in exact rational arithmetic for all N ≤ 70000 and 1149 random N up to 2^400.
