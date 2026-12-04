# A split-label Kuperberg sieve for the Dihedral Coset Problem: every N, time 2^{O(√n)}

This proof concerns one algorithm, **SplitSieve**, with one fixed configuration (Section 2). For every N ≥ 2
and every s ∈ Z/NZ it outputs s with probability at least 0.87. Its worst-case resources, on every execution
branch, are

- total work T(N,s) = O(2^{4√n}),
- peak classical space S_C(N,s) = O(2^{4√n}) bits,
- peak quantum space S_Q(N,s) = O(2^{4√n}) qubits,
- source copies Q(N,s) = O(2^{4√n}).

Here n = ⌈log₂ N⌉ and all hidden constants are absolute. Each envelope B(n) = 2^{4 n^{1/2}} has growth index exactly
1/2, because log₂ log₂ B(n) / log₂ n = (2 + ½ log₂ n)/log₂ n → 1/2. The proof needs clean samples (error tolerance 0).

**Provenance.**
- The pairwise combination step and the idea of sieving labels are Kuperberg's (SIAM J. Comput. 35 (2005) 170–188,
  arXiv quant-ph/0302112, Algorithm 1).
- The distribution-free success counting follows Kuperberg's later rigorous variant (arXiv 1112.3333, §4.6).
- What is new here is a way to make every N work without any intermediate uniformity claim:
  - each label is split into two exactly independent parts, a high part and a symmetric low part;
  - the sieve runs on the high part only;
  - the secret is recovered by interval refinement that uses only the exactly known law of the leftover low parts.

## 1. Notation and three quantum facts

Write ω = e^{2πi/N}, and |ψ_k⟩ = (|0⟩ + ω^{ks}|1⟩)/√2 for k ∈ Z/NZ.
The QFT is F_N|x⟩ = N^{-1/2} Σ_k ω^{kx}|k⟩.

**Fact 1 (Fourier sampling).** Apply F_N to the second register of one copy of ρ_s, then measure that register.
- The outcome k is uniform on Z/NZ.
- The remaining qubit is exactly |ψ_k⟩.
- Different copies give independent (k, |ψ_k⟩).

*Proof.* Fix x. Then (I⊗F_N)(|0,x⟩+|1,x+s⟩)/√2 = N^{-1/2} Σ_k ω^{kx} |ψ_k⟩|k⟩. So k has probability 1/N, and the
post-measurement qubit is |ψ_k⟩ up to the global phase ω^{kx}. This does not depend on x, so averaging over x
(the mixed state ρ_s) changes nothing. Copies are independent by the problem statement. ∎

**Fact 2 (combination).** Start from |ψ_a⟩⊗|ψ_b⟩, apply CNOT (control the first qubit), and measure the second qubit.
- Outcome 0 leaves |ψ_{a+b}⟩; outcome 1 leaves |ψ_{a−b}⟩ (up to global phase).
- Each outcome has probability exactly 1/2, whatever a, b and s are.
- X|ψ_k⟩ = |ψ_{−k}⟩ up to global phase.

*Proof.* The joint state is ½(|00⟩+ω^{bs}|01⟩+ω^{as}|10⟩+ω^{(a+b)s}|11⟩). After the CNOT it becomes
½(|00⟩+ω^{bs}|01⟩+ω^{as}|11⟩+ω^{(a+b)s}|10⟩). Conditioned on the second qubit:
- outcome 0: |0⟩+ω^{(a+b)s}|1⟩;
- outcome 1: ω^{bs}(|0⟩+ω^{(a−b)s}|1⟩).

Both branches have norm² 1/2. The last claim is direct. ∎

**Fact 3 (phase measurement).** Let α ∈ {0, π/2}. Measure |ψ_L⟩ in the basis (|0⟩ ± e^{iα}|1⟩)/√2:
- for α = 0, apply H and then measure;
- for α = π/2, apply S† and H and then measure.

Both are exact Clifford circuits. Record o = +1 or −1. Then E[o] = cos(2πLs/N − α). ∎

**Fact 4 (shift test).** For a known c ∈ Z/NZ, apply a controlled modular adder to one fresh copy, adding −c mod N to
the second register when the first qubit is 1. This is an exact reversible Toffoli/CNOT circuit with O(n²) gates.
It turns ρ_s into ρ_{s−c}. Fourier-sample (Fact 1) and measure in the X basis.
- If c = s, the outcome is '+' with probability 1.
- If c ≠ s, the outcome is '+' with probability exactly 1/2.

*Proof.* With d = s−c, P(+) = E_k (1+cos(2πkd/N))/2 = ½ + (1/2N)Σ_k cos(2πkd/N). The sum is N if d ≡ 0 and 0
otherwise. ∎

**Approximate QFT.** F_N for general N is not exactly a Clifford+T circuit.
- For every ε > 0 there is a uniformly generated Clifford+T circuit, using ancillas returned to |0⟩, that is ε-close to
  F_N in operator norm on the span of |0⟩,…,|N−1⟩.
- Its gate count and its classical generation cost are poly(n, log(1/ε)).
- Sources:
  - L. Hales and S. Hallgren, *An improved quantum Fourier transform algorithm and applications*, FOCS 2000, for the
    approximate QFT over Z_N;
  - A. Kitaev, arXiv quant-ph/9511026, likewise for the approximate QFT over Z_N;
  - N. J. Ross and P. Selinger, *Optimal ancilla-free Clifford+T approximation of z-rotations*, QIC 16 (2016), for
    compiling each rotation into Clifford+T with O(log(1/ε)) T gates and polylog(1/ε) classical work.

We use ε_F = 1/(100 Q_max), where Q_max is the explicit worst-case copy count bounded in §5. Then
log(1/ε_F) = O(√n), and each use costs poly(n).

Replacing every ideal F_N by its approximation changes the final output distribution by at most 2 ε_F Q_max ≤ 0.02 in
total variation. This follows from the triangle inequality for trace distance over at most Q_max uses. From here on we
analyse the ideal circuit and add 0.02 to the failure probability at the end.

## 2. The algorithm SplitSieve (one fixed configuration)

**Small N.** If n < 64, run the included exhaustive baseline. Its cost O(N n⁴) is bounded by an absolute constant
here, and its success probability exceeds 3/4. From now on n ≥ 64.

**Parameters.**
- m = ⌈√n⌉ and b = ⌈n/m⌉, so mb ≥ n and b ≤ √n + 1.
- r = 2^m, λ = 2^{b+3}, and A_j = λ·7^{m−j} for 0 ≤ j ≤ m.

Note that λ ≥ 2^{11} ≥ 11 ln(20m) for n ≥ 64; this is used in Lemma 2.

**Split.** Fix an odd D with 3 ≤ D ≤ N/4. Put o = (D−1)/2, H = ⌊N/D⌋ and the window
Ω = {−o, …, DH−o−1} ⊂ Z.

Take a Fourier sample (k, |ψ_k⟩), and let x be the representative of k with x+o ∈ [0,N).
- If x ∉ Ω (probability ≤ D/N ≤ 1/4), discard the sample.
- Otherwise write x + o = D h + (l + o), with h ∈ [0,H) and l ∈ {−o,…,o}.

Conditioned on acceptance, x is uniform on Ω. Hence **h is uniform on [0,H), l is uniform on {−o,…,o}, and h and l
are independent.** Moreover x = D h + l.

**One sieve run Run(D).**
1. **Acquire.** Acquire copies one at a time and Fourier-sample each. Stop when A_0 samples have been accepted, or
   after 2A_0 copies, whichever comes first. If fewer than A_0 were accepted, the run fails.
   Each kept item stores its qubit |ψ_x⟩, and classically x, h, its l-sum L := l, and its h-value. The invariant is
   x ≡ D h + L (mod N).
2. **Stages j = 1, …, m.** Set w_j = ⌈H / 2^{bj}⌉, with w_0 = H. All current h-values lie in [0, w_{j−1}).
   - Group the items by the bucket ⌊h / w_j⌋. Sort each bucket by (h, item index).
   - Pair consecutive items within each bucket. Each bucket leaves at most one item unpaired; discard it.
   - For a pair (u, v), apply Fact 2 to their qubits. On outcome 0, discard both.
   - On outcome 1 the new qubit is |ψ_{x_u − x_v}⟩. If h_u < h_v, also apply X. The new item has
     h = |h_u − h_v| ∈ [0, w_j), L = ±(L_u − L_v) and x = ±(x_u − x_v) mod N, with the same sign ±. The invariant
     x ≡ D h + L is preserved.
   - Keep the first A_j new items in the order (h, index) and discard the rest. If fewer than A_j exist, the run fails.
3. **Output.** Since 2^{bm} ≥ 2^n > H, we have w_m = 1, so every final h is 0 and every final label is x ≡ L (mod N).
   The run outputs the A_m = λ final pairs (L_f, |ψ_{L_f}⟩).

**Recovery.**
1. **Start.** Let the arc I_0 be all of Z/NZ, of length W_0 = N.
2. **Rounds t = 0, 1, …, while W_t > 8.**
   - **Choose D_t:** the least odd D ≥ 3 with σ(D) := √(r(D²−1)/12) ≥ 4N/W_t. Put σ_t = σ(D_t).
   - **Cells:** K_t = ⌈σ_t W_t / (0.225 N)⌉. Split I_t into K_t equal consecutive cells with centres c_1, …, c_{K_t}.
   - **Collect** M = ⌈129 ln(40 n K*)⌉ final pairs, where K* = 19 + 5·2^{m/2}. To do this, call Run(D_t) up to
     J_cap = 10(⌈M/λ⌉ + ⌈ln(20n)⌉) times, taking the outputs of successful runs. If fewer than M pairs are collected,
     output 0 and stop. This is a failure branch, bounded in §4.
   - **Measure** each pair with Fact 3, using a fresh uniform classical bit to choose α ∈ {0, π/2}. Record (L, α, o).
   - **Score** each cell: Z̄(c) = (1/M) Σ 2 o cos(2πLc/N − α). Compute each cosine to absolute error 2^{−12} in
     fixed point; this costs poly(n) bit operations.
   - **Keep** the cells with Z̄(c) ≥ 1/2. Let I_{t+1} be the shortest arc of I_t containing all kept cells, and
     W_{t+1} its length. If nothing is kept, output 0 and stop.
3. **Endgame.** For each of the at most 9 integers c in the final arc, run the shift test (Fact 4) 10 times. Output the
   unique c that passes all 10. If there is none, or more than one, output 0.

## 3. Correctness of a sieve run

**Lemma 1 (distribution-free counting).** In stage j, each bucket has width w_j. The h-values range over [0, w_{j−1}),
and w_{j−1} ≤ 2^b w_j, so there are at most 2^b buckets. Hence at most 2^b items are unpaired. Pairing, the coins and
the truncation all depend only on the h-values and on the Fact 2 outcomes.

**Lemma 2 (run success ≥ 0.9).**
- *Acquisition.* Each copy is accepted with probability at least 3/4, independently of the others. By Hoeffding,
  fewer than A_0 acceptances among 2A_0 copies has probability at most e^{−A_0/4} ≤ 1/20.
- *A single stage.* Suppose stage j starts with S = A_{j−1} ≥ 7λ ≥ 2^{b+3} items.
  - There are P ≥ (S − 2^b)/2 ≥ 7S/16 pairs.
  - The kept count is X ~ Bin(P, ½), with μ = P/2 ≥ 7S/32. This holds because the Fact 2 outcomes are fair and
    independent of everything else.
  - The stage fails if X < A_j = S/7. By the Chernoff bound,
    Precisely, S/7 = (32/49)·(7S/32) ≤ (1−β)μ with β = 17/49, so
    P(X < S/7) ≤ exp(−β²μ/2) ≤ exp(−0.0131 S) ≤ exp(−0.092 λ) ≤ 1/(20m), using λ ≥ 11 ln(20m).
- *Union bound.* Over the m stages and the acquisition, a run fails with probability at most 1/10. ∎

**Lemma 3 (exact law of the output labels).** Let τ be the run's classical transcript other than the l-values. That
is: every h, every Fact 2 outcome, the pairing, and the truncation.
- The l-values of the accepted samples are i.i.d. uniform on {−o,…,o} and independent of τ.
  - The split makes l independent of h for each sample.
  - The Fact 2 outcomes are fair coins independent of all labels.
  - τ is a function of the h-values and those outcomes.
- Each final item f is built from a set Λ_f of exactly r = 2^m leaves. These sets are disjoint for different f.
- By induction over the stages, L_f = Σ_{i∈Λ_f} c_i l_i with signs c_i ∈ {±1} determined by τ.
- The law of l is symmetric, so c_i l_i has the same law as l_i.

Hence, **conditioned on τ, the final labels (L_f)_f are i.i.d. Each is distributed as the sum of r i.i.d. uniform
variables on {−o,…,o}, and the qubit of f is exactly |ψ_{L_f}⟩** (by Fact 2 and x_f ≡ L_f). In particular,
σ² := E L_f² = r(D²−1)/12. ∎

## 4. Correctness of recovery

Let δ be a real number reduced mod 1 into [−½, ½]. Define g(δ) = (1/D) Σ_{j=−o}^{o} cos(2πjδ) and φ(δ) = E cos(2πLδ).
By Lemma 3, φ(δ) = g(δ)^r.

**Lemma 4 (score expectation).** For a fixed cell centre c, E[2o cos(2πLc/N − α)] = φ((s−c)/N).

*Proof.* By Fact 3, E[o | L, α] = cos(θ − α), where θ = 2πLs/N; write θ_c = 2πLc/N. Then
2cos(θ−α)cos(θ_c−α) = cos(θ−θ_c) + cos(θ+θ_c−2α). The second term averages to 0 over α ∈ {0, π/2}. ∎

**Lemma 5 (separation).**
- (a) If σ|δ| ≤ 0.1125, then φ(δ) ≥ 3/4.
- (b) If σ|δ| ≥ 0.4, then φ(δ) ≤ 1/4.

*Proof of (a).* cos y ≥ 1 − y²/2 gives φ ≥ 1 − 2π²δ²σ² ≥ 1 − 2π²(0.1125)² > 0.75.

*Proof of (b).* There are two cases.
- **D|δ| ≥ 1.** Here |g(δ)| = |sin(πDδ)|/(D sin π|δ|) ≤ 1/(2D|δ|) ≤ ½, using sin πy ≥ 2y on [0,½]. Since r is even,
  φ = g^r ≤ 2^{−r} ≤ ¼.
- **D|δ| < 1.**
  - Then g(δ) = sin(πDδ)/(D sin πδ) > 0.
  - Write v = E l² = (D²−1)/12. For the discrete uniform law, E l⁴ = (D²−1)(3D²−7)/240 ≤ (9/5)v².
  - Using cos y ≤ 1 − y²/2 + y⁴/24 with a := 2π²δ²v gives g ≤ 1 − a + 0.3a².
  - Since a < π²/6 < 5/3, we have 0.3a² ≤ a/2, so g ≤ 1 − a/2.
  - Therefore φ = g^r ≤ e^{−ra/2} = e^{−π²δ²σ²} ≤ e^{−π²·0.16} < 0.21 < ¼. ∎

**Lemma 6 (one round).** Assume s ∈ I_t, and that every cell score is within ¼ of its expectation. Then:
- the cell containing s is kept;
- every kept centre is within 0.1 W_t of s;
- s ∈ I_{t+1} and W_{t+1} ≤ 0.3125 W_t.

*Proof.* The cell width is W_t/K_t ≤ 0.225N/σ_t.
- *True cell.* Its centre satisfies σ_t|δ| ≤ 0.1125, so its expected score is ≥ ¾ by Lemmas 4 and 5(a). Its observed
  score is therefore ≥ ½, and the cell is kept.
- *Far cells.* A centre c with |s−c| ≥ 0.4N/σ_t (circular distance) has expected score ≤ ¼ by Lemma 5(b), so it is
  not kept. Since σ_t ≥ 4N/W_t, every kept centre is within 0.1W_t of s.
- *New arc.* The kept cells therefore lie inside an arc around s of length at most
  0.2W_t + 2·0.05625W_t = 0.3125 W_t. That length is less than N/2, so the shortest arc containing them is well defined
  (for t = 0, where I_0 is the whole circle, as well). It contains s and has length ≤ 0.3125 W_t. ∎

**Bookkeeping.**
- *Rounds.* W_{t+1} ≤ 0.3125W_t, so there are R ≤ ⌈log_{3.2}(N/8)⌉ ≤ n rounds.
- *Size of D_t.* While W_t > 8 we have 4N/W_t ≤ N/2. Hence D_t ≤ √12·(N/2)/√r + 3 ≤ N/4, since √r ≥ 2^{4} for n ≥ 64.
- *Number of cells.* Going from D to D+2 increases σ by at most 2.1√(r/12) ≤ √r. So σ_t ≤ max(σ(3), 4N/W_t + √r).
  With σ(3) = √(2r/3) and W_t ≤ N, this gives K_t ≤ max(3.63√r, 17.78 + 4.45√r) + 1 ≤ 19 + 5√r = K*.
- *Cosine rounding.* Computing each cosine to 2^{−12} moves each score by at most 2^{−11}. We absorb this by
  requiring a deviation of at most ¼ − 2^{−11} in Hoeffding; the constants below already cover it.

**Failure budget.**
1. *Cell scores.* The M samples of a round are independent of each other and of the cell grid, and each summand has
   |2o cos(…)| ≤ 2. By Hoeffding, a fixed cell's mean deviates by ≥ 0.2495 with probability at most 2e^{−M(0.2495)²/8} ≤ 2e^{−M/128.6}.
   A union bound over ≤ K* cells and ≤ n rounds gives at most 2nK* e^{−M/128.6} ≤ 1/20, since M ≥ 129 ln(40nK*). The deviation 0.2495 is below ¼ − 2^{−11}, so the cosine rounding is covered.
2. *Not enough runs.* A round fails to collect M pairs only if fewer than ⌈M/λ⌉ of its J_cap runs succeed. Each run
   succeeds with probability ≥ 0.9 independently (Lemma 2), so by Chernoff this has probability ≤ (20n)^{−3} per round,
   and ≤ 1/20 over all rounds.
3. *Endgame.* By Fact 4, s passes all 10 tests surely. Each of at most 8 wrong candidates passes with probability
   2^{−10}. Total: ≤ 0.008.
4. *Approximate QFT.* ≤ 0.02 (§1).

**Total.** The failure probability is at most 0.05 + 0.05 + 0.008 + 0.02 < 0.13 for every N and s. The success
probability is therefore ≥ 0.87 > 2/3, unconditionally; no expected-time argument is used, because every loop has an
explicit cap.

## 5. Resources (worst case, every branch)

**Copies.** A run acquires at most 2A_0 = 2λ7^m copies. A round makes at most J_cap ≤ 10(M + ln 20n + 2) = O(√n) runs,
and there are at most n rounds. The endgame uses 90 copies. So
Q ≤ Q_max := 20 n (M + ln 20n + 2) λ 7^m + 90 = O(n^{3/2} 2^{b} 7^{m}).
Here m ≤ √n + 1 and b ≤ √n + 1, so 2^b 7^m ≤ 14 · 2^{(1+log₂7)√n} = 14 · 2^{3.808√n}. Since
n^{3/2} ≤ C·2^{0.19√n} for an absolute C, **Q = O(2^{4√n})**.

**Work.** Every copy costs n+1 for the source plus poly(n) for its approximate QFT, the split arithmetic and its
measurements.
- *Sieve run.* A sieve run on S ≤ 2A_0 items costs O(S log S · n) bit operations for sorting n-bit keys, plus O(S)
  Fact 2 operations. Each classical access and each classically addressed gate pays ⌈log₂(M_alloc+2)⌉ = O(√n), since
  at most O(2^{4√n}) bits and qubits are ever allocated.
- *Scoring.* Scoring costs O(K* M · poly(n)) = O(2^{m/2} poly(n)) per round.
- *Endgame.* The endgame costs O(n²) per copy.

All counts are polynomial factors times the copy count. So **T = O(n^{c} 2^{3.808√n}) = O(2^{4√n})**, where c is the
fixed degree from the QFT and synthesis bounds of §1. Indeed n^c ≤ C_c 2^{0.19√n}, and c does not depend on N or s.

**Quantum space.** During a run at most 2A_0 single qubits are held at once, each sample being reduced to one qubit
immediately by Fact 1. The QFT workspace adds poly(n) qubits, and nothing else is stored quantumly. So
**S_Q = O(2^{4√n})**.

**Classical space.** A run stores at most 2A_0 records of O(n) bits. A round stores M = O(√n) records and K* scores of
O(n) bits. Circuit descriptions are generated on the fly per copy, with poly(n) bits. So **S_C = O(2^{4√n})**.

All four bounds hold jointly for the single configuration of §2, for every N ≥ 2 and every s. For n < 64 they follow
from the constant cost of the baseline. Each envelope 2^{4 n^{1/2}} has growth index exactly 1/2.

## 6. Error tolerance

The guarantee is proved only for clean samples (ε(n) = 0): every acquired copy must be an independent ideal coset
state. This does not prove that positive tolerance is impossible.

## 7. Limitations

- The constant 4 in the exponent is loose. The sieve itself is Kuperberg's, and it is not the fastest known
  heuristic algorithm.
- The contribution is a complete proof, for every N, of a 2^{O(√n)} bound in the charged Clifford+T bit-operation
  model, with no distributional heuristics.
- Polynomial factors are absorbed into the exponent constant.
