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

## 1. Notation and four quantum facts

Write ω = e^{2πi/N}, and |ψ_k⟩ = (|0⟩ + ω^{ks}|1⟩)/√2 for k ∈ Z/NZ.
The QFT is F_N|x⟩ = N^{-1/2} Σ_k ω^{kx}|k⟩.

**Fact 1 (Fourier sampling, ideal).** Apply F_N to the second register of one copy of ρ_s, then measure that
register. (§1.1 implements this with exact Clifford+T gates, up to an explicit total error of at most 0.0041.)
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
It turns each |ψ_{x,s}⟩ into (|0,x⟩ + |1,x+s−c⟩)/√2. Measure the first qubit in the X basis (H, measure) and discard
the second register. No Fourier sampling is used, so this test involves no approximation.
- If c = s, the outcome is '+' with probability 1.
- If c ≠ s, the outcome is '+' with probability exactly 1/2.

*Proof.* If c = s, the state is |+⟩|x⟩, so the outcome is '+' surely. If c ≠ s, the second-register states |x⟩ and
|x+s−c⟩ are orthogonal, so the first qubit is I/2 and '+' has probability exactly 1/2. This holds for every x, hence
for ρ_s. ∎

### 1.1 Implementing Fact 1 with exact Clifford+T gates

No gate-synthesis theorem is used anywhere in this proof. Every gate below is one of H, S, S†, CNOT, X and Toffoli,
and Toffoli has an exact Clifford+T decomposition (7 T gates). Fact 1 (ideal Fourier sampling) is realised by
**phase estimation of the shift**, with exactly one error term, η_PE below. The dyadic phases that phase estimation
needs are applied exactly, by phase kickback into one **catalyst register**. Preparing the catalyst has its own
explicit failure probability, p_cat. Both terms are proved here and added to the failure budget in §4. They are used
only for n ≥ 64; the small-N branch and the shift test (Fact 4) use no Fourier sampling.

**Parameters.** Let Q_max = 20n(M + lg(20n) + 2)·λ·7^m + 90 be the integer copy bound of §2 and §5.
Let ℓ_Q = lg(Q_max) be its bit length, so Q_max < 2^{ℓ_Q}, and set t = n + 2ℓ_Q + 20 = O(n). Write A_d for 'add d mod 2^t' on a
t-qubit register, and U for the shift |x⟩ ↦ |x+1 mod N⟩ on the n-qubit data register: on values ≥ N it is the
identity, so it is a permutation. A controlled A_d, or a controlled U^{2^j} (that is, adding 2^j mod N), is an exact
reversible Toffoli/CNOT circuit. It uses O(t) gates and O(t) ancillas, which are returned exactly to |0⟩, as in the
board's baseline construction.

**(a) Catalyst.** For κ ∈ Z/2^tZ let |Φ_κ⟩ = 2^{−t/2} Σ_c e^{−2πiκc/2^t}|c⟩. Then A_d|Φ_κ⟩ = e^{2πiκd/2^t}|Φ_κ⟩.
1. Allocate a fresh t-qubit register C in |0⟩. Since |⟨Φ_κ|0⟩|² = 2^{−t}, C is a uniform superposition of the Φ_κ.
2. Every operation that ever touches C, here and in (b), has the form Σ_z |z⟩⟨z| ⊗ A_{g(z)}, for a computational
   basis state z of other registers. Each such operation commutes with the projectors |Φ_κ⟩⟨Φ_κ| on C.
3. Measuring C in the Φ basis right after step 1 therefore does not change the distribution of any classical
   outcome. So **we may assume C = Φ_κ for a uniformly random, unknown κ**, and C is never disturbed.
4. *Learning κ, bit by bit, with no rotations.* For i = 0, 1, …, t−1, with r = κ mod 2^i already learned:
   - Run M_C = 7·lg(40000t) rounds in each of two bases. This is an integer, and M_C ≥ 9 ln(40000t). In a round, prepare an ancilla as H|0⟩, apply A_d
     controlled by it with d = 2^{t−1−i}, then measure it in the X basis (H, measure) or the Y basis (S†, H, measure),
     recording o = ±1.
   - Given C = Φ_κ, the ancilla is (|0⟩ + e^{2πiθ}|1⟩)/√2 with θ = κ/2^{i+1} mod 1 = κ_i/2 + r/2^{i+1}. So
     E[o_X] = cos 2πθ and E[o_Y] = sin 2πθ, and the rounds are independent.
   - Let X̄, Ȳ be the two means. Compute Z = X̄ cos(2πr/2^{i+1}) + Ȳ sin(2πr/2^{i+1}), with each cosine and sine
     computed to absolute error 2^{−6} in fixed point (poly(t) bit operations). Then E[Z_exact] = cos(πκ_i) = ±1.
     Set κ̂_i = 0 if Z ≥ 0, and κ̂_i = 1 otherwise.
   - The bit is wrong only if |X̄ − E o_X| ≥ 0.48 or |Ȳ − E o_Y| ≥ 0.48. Otherwise |Z − E Z_exact| < 0.96 + 2^{−5} < 1.
     By Hoeffding, each has probability ≤ 2e^{−M_C(0.48)²/2} = 2e^{−0.1152 M_C} ≤ 2(40000t)^{−1.03}. So a bit is
     wrong with probability ≤ 1/(10^4 t).
5. If κ̂ is even, abandon C and repeat steps 1–4 on a fresh register. Make **at most 20 attempts**; if all 20 give
   an even κ̂, output 0 (a failure branch). On success, compute κ' = κ̂^{−1} mod 2^t by the extended Euclidean
   algorithm (exact integers, O(t²) bit operations).
6. *Failure.* Let p_cat be the probability that the procedure does not end with κ̂ = κ odd. Then
   p_cat ≤ 20 · t · 1/(10^4 t) + 2^{−20} ≤ 0.0021. The attempts use fresh registers with independent κ, so the
   2^{−20} bounds the event that all 20 true κ are even.
7. *Cost (every branch).* At most 20 · t · 2M_C rounds of O(t) gates each: O(t² log t) gates and bit operations, and
   O(t) qubits at a time.

**(b) Exact dyadic phases.** On the event κ̂ = κ odd, the gate 'apply phase e^{2πi a/2^t} when a control qubit w
is 1' (a ∈ Z) is realised exactly: apply A_d controlled on w, with d = κ'a mod 2^t. Indeed the phase is
e^{2πiκκ'a/2^t} = e^{2πia/2^t}, and C is unchanged. A doubly controlled phase first computes w = y_a ∧ y_b with a
Toffoli into a fresh ancilla, then uncomputes it. So the inverse QFT F_{2^t}^{−1} (t Hadamards and t(t−1)/2
controlled phases e^{−2πi/2^j}, with 2 ≤ j ≤ t) is an **exact** circuit of O(t³) gates and O(t) ancillas.

**(c) Fourier sampling by phase estimation.** For one copy of ρ_s with data register D:
1. Prepare E = H^{⊗t}|0^t⟩.
2. For j = 0, …, t−1, apply U^{2^j} to D controlled by qubit j of E.
3. Apply F_{2^t}^{−1} to E as in (b), and measure E, obtaining m.
4. Output k̂ = ⌊(2Nm + 2^t)/2^{t+1}⌋ mod N, that is, round(Nm/2^t) mod N.
5. Measure and discard D.

Steps 1–3 are a unitary W on D⊗E (exact on the event of (a)), with O(t³ + tn) = O(n³) gates and O(n) ancillas.
Generating them classically costs O(n⁴) bit operations, including addresses and t-bit constants. The generation is
deterministic and the same on every branch.

*Ideal version.* Let |e_k⟩ = N^{−1/2} Σ_{x<N} ω^{−kx}|x⟩. Then U|e_k⟩ = ω^k|e_k⟩, so U has phase φ_k = k/N. The
textbook analysis gives W|e_k⟩|0^t⟩ = |e_k⟩|α_k⟩ with α_k(m) = 2^{−t} Σ_{y<2^t} e^{2πiy(φ_k − m/2^t)}. Let G_k be the
set of m with round(Nm/2^t) ≡ k (mod N). Let β_k be α_k restricted to G_k and renormalised, and define the
isometry V|e_k⟩|0^t⟩ = |e_k⟩|β_k⟩.

Under V the outcome is k̂ = k exactly. Applied to |ψ_{x,s}⟩ = (|0,x⟩ + |1,x+s⟩)/√2 we have
⟨e_k|x⟩ = ω^{kx}/√N and ⟨e_k|x+s⟩ = ω^{k(x+s)}/√N. So k̂ is uniform and the first qubit is left exactly in
|ψ_k⟩ = (|0⟩ + ω^{ks}|1⟩)/√2, in a product with D. **Under V this is exactly Fact 1.**

*Tail bound* (Cleve–Ekert–Macchiavello–Mosca 1998; Nielsen–Chuang §5.2.1, eq. 5.34; proof included).
- Let b = ⌊2^tφ⌋ and δ = φ − b/2^t ∈ [0, 2^{−t}). For m = b + l mod 2^t, with −2^{t−1} < l ≤ 2^{t−1}, summing the
  geometric series and using |1 − e^{iθ}| ≥ 2|θ|/π for |θ| ≤ π gives |α(m)| ≤ 1/(2^{t+1}|δ − l/2^t|).
- Hence Σ_{|l|>e} |α(b+l)|² ≤ ¼(Σ_{l>e} l^{−2} + Σ_{l>e}(l−1)^{−2}) ≤ ½ Σ_{l≥e} l^{−2} ≤ 1/(2(e−1)).
- Take e = ⌊2^t/(2N)⌋ − 2. If |l| ≤ e, then |m/2^t − φ_k| < (e+1)/2^t < 1/(2N) on the circle, so m ∈ G_k.
- Since 2^t/(2N) ≥ 2^{t−n−1} = 2^{2ℓ_Q+19} ≥ 2^{19}Q_max², we get e − 1 ≥ 2^{18}Q_max². So
  **P(m ∉ G_k) ≤ ε_PE := 2^{−19} Q_max^{−2}**, for every k.

*Lemma Q (one use).* If a unit vector α has ‖(1−Π)α‖² = p, and β = Πα/‖Πα‖, then
‖α − β‖² = p + (1 − √(1−p))² ≤ 2p. Hence, for every state Ψ of all registers with E = |0^t⟩, writing
Ψ = Σ_k |e_k⟩|0^t⟩|R_k⟩ (the terms are orthogonal in k):

‖(W − V)Ψ‖² = Σ_k ‖α_k − β_k‖² ‖R_k‖² ≤ 2ε_PE, so ‖(W − V)Ψ‖ ≤ η_PE := √(2ε_PE) = 2^{−9}/Q_max.

*All uses (hybrid argument).* Defer every intermediate measurement and classical choice, so that the whole algorithm
is one sequence of isometries on a global pure state. This is the standard principle of deferred measurement: each measurement becomes a CNOT
copy of its outcome into a fresh record register, and each classically controlled gate or choice, including those
that use the catalyst's estimate κ̂, becomes a gate controlled by that record. The outcome distribution is unchanged. At most Q_max Fourier samples occur on every branch (§5). Replace
W by V one use at a time. Each replacement moves the final global state by at most η_PE in norm, since isometries
preserve norm. So the final states differ by ≤ Q_max η_PE = 2^{−9}. The final outcome distributions then differ in
total variation by at most that norm distance, because for unit vectors ψ, φ:
Σ_m ||ψ_m|² − |φ_m|²| ≤ 2‖ψ − φ‖.

**Summary for §4.** On the event of (a), the implemented algorithm and the ideal one (exact Fact 1 everywhere)
differ in output distribution by ≤ 2^{−9} < 0.002. Adding p_cat ≤ 0.0021 gives **at most 0.0041 in total for the
Fourier-sampling implementation**, on every branch. From here on we analyse the ideal algorithm and add this term
at the end.

## 2. The algorithm SplitSieve (one fixed configuration)

**Small N (n < 64): exhaustive shift testing, fully specified here.** For each c = 0, 1, …, N−1 in turn, run the shift
test of Fact 4 t_0 = n + 10 times on fresh copies, and stop at the first test with outcome '−'. Output the first c whose
t_0 tests all give '+'; if none does, output 0. Every loop has a fixed length, so on every branch:
- Q ≤ N t_0 ≤ 2^{64}·74 copies;
- the work is at most Q · O(n³) bit operations and exact gates (Fact 4 uses no Fourier sampling and no approximation);
- the space is poly(n) bits and qubits.

All of these are absolute constants, because n < 64.

*Correctness.* By Fact 4 the true c = s passes all its tests with probability 1. Each of the at most N − 1 ≤ 2^n
wrong candidates passes all t_0 tests with probability 2^{−t_0} = 2^{−n−10}. By the union bound, some wrong candidate
passes with probability at most 2^{−10}. Every gate is exact, so the output equals s with probability at least
1 − 2^{−10} > 0.87.

From now on n ≥ 64.

**Parameters.**
- m = ⌈√n⌉ and b = ⌈n/m⌉, so mb ≥ n and b ≤ √n + 1.
- r = 2^m, λ = 2^{b+3}, and A_j = λ·7^{m−j} for 0 ≤ j ≤ m.
- For a positive integer X, lg(X) denotes its bit length, so X < 2^{lg X}. Hence ln X < (ln 2)·lg X < 0.6932·lg X.
- **Every quantity the algorithm computes is an integer, or a rational stored exactly as (numerator, denominator),
  or a fixed-point value with a stated absolute error.** The integer parameters are:
  - K* := 19 + 5·2^{⌈m/2⌉};
  - M := 90·lg(40nK*);
  - J_cap := 10(⌈M/λ⌉ + lg(20n));
  - Q_max := 20n(M + lg(20n) + 2)·λ·7^m + 90;
  - t := n + 2·lg(Q_max) + 20 (§1.1);
  - M_C := 7·lg(40000t) (§1.1).

  Each is computed by integer multiplication, integer division and bit length, in poly(n) bit operations. The
  analysis uses only the inequalities M ≥ 129 ln(40nK*), lg(20n) ≥ ln(20n) and M_C ≥ 9 ln(40000t). They hold
  because 90/ln 2 > 129.8 and 7/ln 2 > 10.09.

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
2. **Rounds t = 0, 1, …, n−1 (a hard cap of n rounds), while W_t > 8.** If W_t > 8 still holds after round n−1,
   output 0 and stop. This is a failure branch, bounded in §4.
   - **Choose D_t:** the least odd D ≥ 3 with σ(D) := √(r(D²−1)/12) ≥ 4N/W_t. Write W_t = p_t/q_t exactly. The
     condition is the integer inequality r(D²−1)p_t² ≥ 192N²q_t², that is, D² − 1 ≥ Y_t := ⌈192N²q_t²/(r p_t²)⌉. So
     D_t is the least odd integer ≥ max(3, ⌈√(Y_t+1)⌉). This takes one exact integer division and one integer
     square root, in poly(n) bit operations; there is no search. Put σ_t = σ(D_t). σ_t is used only in the analysis,
     never computed.
   - **Cells:** K_t = ⌈σ_t W_t / (0.225 N)⌉. Equivalently K_t = ⌈√Z_t⌉, where Z_t = ⌈400 r (D_t²−1) p_t² / (243 N² q_t²)⌉,
     since (σ_tW_t/(0.225N))² = 400r(D_t²−1)W_t²/(243N²). One integer division and one integer square root. Split
     I_t into K_t equal consecutive cells. Their endpoints and centres c_1, …, c_{K_t} are exact rationals.
   - **Collect** M = 90·lg(40nK*) final pairs, with K* = 19 + 5·2^{⌈m/2⌉} (integers; see Parameters). To do this,
     call Run(D_t) up to J_cap = 10(⌈M/λ⌉ + lg(20n)) times, taking the outputs of successful runs. If fewer than M pairs are collected,
     output 0 and stop. This is a failure branch, bounded in §4.
   - **Measure** each pair with Fact 3, using a fresh uniform classical bit to choose α ∈ {0, π/2}. Record (L, α, o).
   - **Score** each cell: Z̄(c) = (1/M) Σ 2 o cos(2πLc/N − α). Compute each cosine to absolute error 2^{−12} in
     fixed point, from the exact rationals L, c and N; this costs poly(n) bit operations.
   - **Keep** the cells with Z̄(c) ≥ 1/2. Let I_{t+1} be the shortest arc of I_t containing all kept cells, and
     W_{t+1} its length. Both are exact rationals. Denominators multiply by at most K* per round, so every endpoint
     has O(n·m) = O(n^{3/2}) bits on every branch. If nothing is kept, output 0 and stop.
3. **Endgame (reached only when W_t ≤ 8).** For each of the at most 9 integers c in the final arc, run the shift test (Fact 4) 10 times. Output the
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
- *Rounds.* The loop has a hard cap of n rounds on every branch. On the good event G (defined below), every round
  satisfies Lemma 6, so W_{t+1} ≤ 0.3125W_t and W_t ≤ 8 after at most ⌈log_{3.2}(N/8)⌉ ≤ ⌈(n−3)/1.67⌉ ≤ n rounds.
  So on G the cap is never the reason the loop stops; reaching the cap implies that G failed.
- *Size of D_t.* While W_t > 8 we have 4N/W_t ≤ N/2. Hence D_t ≤ √12·(N/2)/√r + 3 ≤ N/4, since √r ≥ 2^{4} for n ≥ 64.
- *Number of cells.* Going from D to D+2 increases σ by at most 2.1√(r/12) ≤ √r. So σ_t ≤ max(σ(3), 4N/W_t + √r).
  With σ(3) = √(2r/3) and W_t ≤ N, this gives K_t ≤ max(3.63√r, 17.78 + 4.45√r) + 1 ≤ 19 + 5√r ≤ 19 + 5·2^{⌈m/2⌉} = K*.
- *Cosine rounding.* Computing each cosine to 2^{−12} moves each score by at most 2^{−11}. We absorb this by
  requiring a deviation of at most ¼ − 2^{−11} in Hoeffding; the constants below already cover it.

**Failure budget.** Let G be the event that items 1 and 2 below hold in every round that is run. Then G implies,
by induction with Lemma 6, that s ∈ I_t in every round, that the loop ends with W_t ≤ 8 within the cap, and that
the endgame is reached with s among its candidates.
1. *Cell scores.* The M samples of a round are independent of each other and of the cell grid, and each summand has
   |2o cos(…)| ≤ 2. By Hoeffding, a fixed cell's mean deviates by ≥ 0.2495 with probability at most 2e^{−M(0.2495)²/8} ≤ 2e^{−M/128.6}.
   A union bound over ≤ K* cells and ≤ n rounds gives at most 2nK* e^{−M/128.6} ≤ 1/20, since M ≥ 129 ln(40nK*). The deviation 0.2495 is below ¼ − 2^{−11}, so the cosine rounding is covered.
2. *Not enough runs.* A round fails to collect M pairs only if fewer than ⌈M/λ⌉ of its J_cap runs succeed. Each run
   succeeds with probability ≥ 0.9 independently (Lemma 2). The number of successes X has mean μ ≥ 0.9·J_cap ≥ 9(⌈M/λ⌉ + lg(20n)),
   so ⌈M/λ⌉ ≤ μ/9. By Chernoff, P(X < μ/9) ≤ e^{−(8/9)²μ/2} ≤ e^{−3.55·lg(20n)} ≤ (20n)^{−3}, using lg(20n) ≥ ln(20n). This holds per round,
   and ≤ 1/20 over all rounds.
3. *Endgame.* By Fact 4, s passes all 10 tests surely. Each of at most 8 wrong candidates passes with probability
   2^{−10}. Total: ≤ 0.008.
4. *Fourier-sampling implementation.* ≤ 0.0041 (§1.1: η_PE terms ≤ 2^{−9}, plus catalyst p_cat ≤ 0.0021).

**Total.** The failure probability is at most 0.05 + 0.05 + 0.008 + 0.0041 < 0.113 < 0.13 for every N and s. The success
probability is therefore ≥ 0.87 > 2/3, unconditionally. No expected-time argument is used: every loop has an explicit cap, namely ≤ 2A_0 copies per
acquisition, m stages, J_cap runs per round, n rounds, ≤ 9 × 10 endgame tests, and N·t_0 tests for n < 64. The caps
only add failure branches that output 0, and those branches lie outside G, which is already counted.

## 5. Resources (worst case, every branch)

**Every loop and its hard cap.** Each cap holds deterministically on every execution branch. Reaching a cap leads only
to the explicit 'output 0' branch, and every such branch lies outside the good event G of §4.

| Loop | Where | Hard cap |
|---|---|---|
| Small-N candidates (n < 64) | §2 | N candidates × t_0 = n+10 tests |
| Acquisition in one run | §2 Run, step 1 | 2A_0 copies |
| Sieve stages | §2 Run, step 2 | m stages; each stage handles at most A_{j−1} items |
| Runs per round | §2 Recovery | J_cap = 10(⌈M/λ⌉ + lg(20n)) runs |
| Refinement rounds | §2 Recovery | n rounds (then output 0) |
| Cells per round | §2 Recovery | K_t ≤ K* = 19 + 5·2^{⌈m/2⌉} (deterministic, §4 Bookkeeping) |
| Samples per round | §2 Recovery | M |
| Choice of D_t | §2 Recovery | closed form, one integer square root |
| Endgame | §2 Recovery | ≤ 9 candidates × 10 tests |


**Copies.** A run acquires at most 2A_0 = 2λ7^m copies. A round makes at most J_cap ≤ 10(M/λ + lg(20n) + 1) = O(√n) runs,
and there are at most n rounds by the hard cap, on every branch. The endgame uses at most 90 copies. So, for n ≥ 64,
Q ≤ n · J_cap · 2A_0 + 90 ≤ 20n(M + (lg(20n)+1)λ)7^m + 90 ≤ Q_max := 20n(M + lg(20n) + 2)·λ·7^m + 90,
an integer (the last step uses M ≤ Mλ). So Q_max = O(n^{3/2} 2^{b} 7^{m}).
This Q_max is a deterministic bound on every branch, and it is the Q_max that sets t and ε_PE in §1.1. So the
Fourier-sampling term in the failure budget is valid on every branch. For n < 64 the small-N branch has its own
deterministic bound, Q ≤ 74·2^{64}, and uses no Fourier sampling (§2).
Here m ≤ √n + 1 and b ≤ √n + 1, so 2^b 7^m ≤ 14 · 2^{(1+log₂7)√n} = 14 · 2^{3.808√n}. Since
n^{3/2} ≤ C·2^{0.19√n} for an absolute C, **Q = O(2^{4√n})**.

**Work.** Every copy costs n+1 for the source, plus O(n³) exact gates and O(n⁴) bit operations of circuit generation
for its phase-estimation Fourier sampling (§1.1(c)), plus poly(n) for the split arithmetic and its measurements. The
catalyst (§1.1(a)) is prepared once per execution, at O(t² log t) = O(n² log n) cost, which is absorbed.
- *Sieve run.* A sieve run on S ≤ 2A_0 items costs O(S log S · n) bit operations for sorting n-bit keys, plus O(S)
  Fact 2 operations. Each classical access and each classically addressed gate pays ⌈log₂(M_alloc+2)⌉ = O(√n), since
  at most O(2^{4√n}) bits and qubits are ever allocated.
- *Scoring.* Scoring costs O(K* M · poly(n)) = O(2^{m/2} poly(n)) per round.
- *Endgame.* The endgame costs O(n²) per copy.

All counts are polynomial factors times the copy count. So **T = O(n^{c} 2^{3.808√n}) = O(2^{4√n})**, where c is the
fixed degree from the explicit gate and generation counts of §1.1 (c ≤ 5 suffices). Indeed n^c ≤ C_c 2^{0.19√n}, and c does not depend on N or s.

**Quantum space.** During a run at most 2A_0 single qubits are held at once, each sample being reduced to one qubit
immediately by Fact 1. The Fourier-sampling workspace (§1.1: registers D and E, ancillas, and the t-qubit catalyst) adds O(n) qubits, and
nothing else is stored quantumly. So
**S_Q = O(2^{4√n})**.

**Classical space.** A run stores at most 2A_0 records of O(n) bits. A round stores M = O(√n) records and K* scores of
O(n) bits. Circuit descriptions are generated on the fly per copy, with poly(n) bits. So **S_C = O(2^{4√n})**.

All four bounds hold jointly for the single configuration of §2, for every N ≥ 2 and every s, on every branch. The
round cap n is the bound on rounds used in the copy and work counts above. For n < 64 the bounds are the absolute
constants of the small-N branch of §2, whose success probability is > 0.87. Each envelope 2^{4 n^{1/2}} has growth index exactly 1/2.

## 6. Error tolerance

The guarantee is proved only for clean samples (ε(n) = 0): every acquired copy must be an independent ideal coset
state. This does not prove that positive tolerance is impossible.

## 7. Limitations

- The constant 4 in the exponent is loose. The sieve itself is Kuperberg's, and it is not the fastest known
  heuristic algorithm.
- The contribution is a complete proof, for every N, of a 2^{O(√n)} bound in the charged Clifford+T bit-operation
  model, with no distributional heuristics.
- Polynomial factors are absorbed into the exponent constant.
