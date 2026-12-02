# Guess-and-sieve: a 2^{O(sqrt n)} DCP algorithm for every N

This document specifies one algorithm, called **GS** (guess-and-sieve) below, and
proves for it, jointly and for every N ≥ 2 and every s ∈ Z/NZ:

* unconditional full-secret success probability ≥ 0.75 > 2/3;
* total work T = O(n⁴ 2^{5√n});
* peak classical space S_C = O(n 2^{4√n}) bits;
* peak quantum space S_Q = O(2^{4√n}) qubits;
* number of acquired source copies Q = O(n 2^{5√n}) (an exact deterministic
  count, identical on every execution branch);

with n = ⌈log₂ N⌉ and absolute hidden constants. The method is Kuperberg's
"collimation by low bits" sieve over a power-of-two cyclic group, combined
with (i) an exact reduction from arbitrary N to the power-of-two label group
via a grid of shift guesses, (ii) a majority vote that tolerates the few
"wrapped" samples this reduction produces, and (iii) a phase-gradient catalyst
so that every quantum operation except the one-time catalyst preparation is an
exact Clifford+T operation. No claim of novelty for the growth index 1/2 is
made (Kuperberg, SIAM J. Comput. 35 (2005) obtained 2^{O(√n)}); the point of
this submission is a complete, self-contained proof in the challenge's cost
model with explicit exponents for all four resources. No result from those
papers is used; everything needed is proved below.

All logarithms are base 2. ω_L(z) denotes e^{2πi z/L}.

## 0. Conventions

The source copy is the mixed state ρ_s = (1/N) Σ_x |ψ_{x,s}⟩⟨ψ_{x,s}|, with
|ψ_{x,s}⟩ = (|0⟩|x⟩ + |1⟩|(x+s) mod N⟩)/√2, where the second register is held
in n qubits in binary (N ≤ 2ⁿ). By linearity, the behaviour of any procedure on
a list of copies is the average, over independent uniform x's, of its behaviour
on the pure states |ψ_{x,s}⟩. We use this "fix the x's, then average" device
repeatedly.

Gate set: H, T (and S = T², X, Z = S²), CNOT, computational-basis
measurement, fresh |0⟩ qubits. A Toffoli gate has an exact Clifford+T
decomposition with 7 T gates (Nielsen–Chuang, Fig. 4.9), so every reversible
Boolean circuit built from NOT/CNOT/Toffoli is an exact Clifford+T circuit of
proportional size.

## 1. Parameters (all computed from N by the classical controller)

* n = ⌈log N⌉ ≥ 1, M = 2ⁿ (so N ≤ M).
* b = ⌈√n⌉ (bits removed per sieve stage). Note b ≤ √n + 1.
* F = 32(⌈log n⌉ + 3) (number of final qubits used per round).
* Stage-count bound: for r ∈ {1,…,n}, ℓ_r = ⌈(r−1)/b⌉. Since (r−1)/b ≤
  (n−1)/√n < √n ≤ b and b is an integer, ℓ_r ≤ b.
* Sieve threshold sequence f(z) = 8z + 2^b, and D* = f^b(F) (b-fold iterate)
  = 8^b F + 2^b(8^b − 1)/7 ≤ 8^b (F + 2^b). Every sieve run starts with exactly
  D* labelled qubits.
* Guess grid: K = 2^{b+3}, W = ⌈N/K⌉, G = ⌈N/W⌉ ≤ K, and guesses a_g = gW for
  g = 0,…,G−1 (all < N).
* Test length k = b + 8.

All of these are integers of O(n) bits computed with O(n²) bit operations
(⌈√n⌉ by binary search on squares).

## 2. Exact subroutines

**2.1 Controlled modular shift (exactly as in the baseline).** U_a maps
|c⟩|y⟩ ↦ |c⟩|f_a^c(y)⟩ where f_a(y) = (y − a) mod N for y < N and f_a(y) = y for
N ≤ y < 2ⁿ. It is a permutation; with a classically given a < N it is realised
exactly by a reversible comparator/subtractor circuit of O(n) NOT/CNOT/Toffoli
gates and O(n) ancillas returned to |0⟩ (compute f_a into a fresh register,
swap, uncompute with f_a^{-1}; both controlled by c).

**2.2 Controlled subtraction of a constant modulo 2ⁿ.** For a classically
known integer r ∈ [0,2ⁿ), V_r maps |c⟩|y⟩ ↦ |c⟩|(y − c·r) mod 2ⁿ⟩ on an n-qubit
register: CNOT the control c into the positions of an n-qubit zero ancilla
register where r has a 1 (the ancilla now holds c·r), apply an exact reversible
in-place subtractor y ↦ y − z mod 2ⁿ (the inverse of the ripple-carry adder of
Cuccaro et al., quant-ph/0410184, built from O(n) CNOT/Toffoli and one
ancilla), then repeat the CNOTs to clear the ancilla. Exact, O(n) gates and
O(n) qubits.

**2.3 Phase-gradient catalyst.** Let |Γ⟩ = 2^{−n/2} Σ_{y∈Z_M} ω_M(y)|y⟩ on an
n-qubit register. Since V_r|1⟩|Γ⟩ = |1⟩ Σ_y ω_M(y)|y−r⟩ = ω_M(r)|1⟩|Γ⟩ and
V_r|0⟩|Γ⟩ = |0⟩|Γ⟩,

  V_r ( (α|0⟩ + β|1⟩) ⊗ |Γ⟩ ) = (α|0⟩ + β ω_M(r)|1⟩) ⊗ |Γ⟩,

for any state of the control and anything entangled with it (linearity). So,
**given the exact catalyst**, the phase gate P(r) = diag(1, ω_M(r)) is applied
exactly by V_r and the catalyst is returned unchanged. The catalyst is a
product state: writing y = Σ_t y_t 2^t,

  |Γ⟩ = ⊗_{t=0}^{n−1} |γ_{n−t}⟩,  |γ_v⟩ = (|0⟩ + ω_{2^v}(1)|1⟩)/√2 .

How the real algorithm prepares an approximation |Γ'⟩ is described in §6; the
analysis in §§3–5 is for the *ideal* algorithm GS*, which is GS with |Γ'⟩
replaced by |Γ⟩.

**2.4 Fourier measurement over Z_M (semiclassical).** For j ∈ Z_M let
|χ_j⟩ = 2^{−n/2} Σ_{x∈Z_M} ω_M(−jx)|x⟩. Then ⟨χ_j|x⟩ = 2^{−n/2} ω_M(jx) and

  |χ_j⟩ = ⊗_{i=0}^{n−1} (|0⟩ + ω_M(−j 2^i)|1⟩)/√2  (qubit i has weight 2^i).

Write j = Σ_k j_k 2^k. Modulo 1, j2^i/M = j_{n−1−i}/2 + φ_i with
φ_i = Σ_{k<n−1−i} j_k 2^{k+i−n}, which depends only on j_0,…,j_{n−2−i}; set
r_i = φ_i·2ⁿ ∈ Z ∩ [0,2ⁿ). The procedure processes i = n−1, n−2, …, 0: given the
already measured j_0,…,j_{n−2−i}, it applies V_{r_i} (control: qubit i,
target: catalyst), i.e. P(r_i), then H, then measures qubit i, recording the
outcome as j_{n−1−i}. Since H P(r_i) maps (|0⟩ + ω_M(−j2^i)|1⟩)/√2 =
(|0⟩ + e^{−iπ j_{n−1−i}} e^{−2πiφ_i}|1⟩)/√2 to |j_{n−1−i}⟩, the step measures
qubit i in exactly the basis formed by the i-th tensor factors of the |χ_j⟩
compatible with the earlier outcomes. Composing the adaptive one-qubit
projectors gives exactly the projector |χ_j⟩⟨χ_j| ⊗ I: the procedure
implements the projective measurement {|χ_j⟩⟨χ_j|} on the n-qubit register
(ideal catalyst). Cost: n uses of V_r, O(n²) gates, O(n²) classical bit
operations for the r_i.

**2.5 Labelled qubits.** For a real θ write |φ(θ)⟩ = (|0⟩ + e^{2πiθ}|1⟩)/√2.

*Lemma 1 (one generated qubit).* Let δ ∈ [0,N) be an integer with δ ≡ s − a′
(mod N) for a classically known a′. Generate as follows: acquire a copy, apply
U_{a′} controlled by the first qubit, apply the Fourier measurement of 2.4 to
the n-qubit register, obtaining j ∈ Z_M; keep the first qubit. Then, for each
fixed x, the outcome j is uniform on Z_M, and the kept qubit is |φ(jΔ_x/M)⟩,
where Δ_x = δ if x < N − δ ("clean") and Δ_x = δ − N if x ≥ N − δ ("wrapped").
Over the random x of the source, each copy is wrapped independently with
probability exactly δ/N, independently of j.

*Proof.* On |ψ_{x,s}⟩, U_{a′} gives (|0⟩|x⟩ + |1⟩|y⟩)/√2 with y = (x + δ) mod N,
i.e. y = x + Δ_x as integers. Applying ⟨χ_j| to the register gives
2^{−n/2}(ω_M(jx)|0⟩ + ω_M(jy)|1⟩)/√2, which has norm² 2^{−n} for every j and is
proportional to |φ(j(y−x)/M)⟩. Exactly δ values of x ∈ [0,N) are wrapped. ∎

A clean qubit with outcome j satisfies jΔ/M = jδ/M.

**2.6 Combination.** For two qubits |φ(θ_1)⟩|φ(θ_2)⟩: apply CNOT (control 1,
target 2) and measure qubit 2. Expanding, ½ Σ_{p,q} e^{2πi(pθ_1+qθ_2)}|p, p⊕q⟩:
outcome 0 (prob. exactly ½) leaves |φ(θ_1+θ_2)⟩, outcome 1 (prob. exactly ½)
leaves e^{2πiθ_2}|φ(θ_1−θ_2)⟩. The outcome probabilities are ½ for **all**
θ_1, θ_2, so the outcome is a fair coin independent of everything else.

## 3. The algorithm GS

1. Compute the parameters. Prepare the catalyst approximation |Γ'⟩ (§6).
2. For g = 0, 1, …, G−1 (guess a = a_g):
   * e ← 0. For t = 0, …, n−1 (round t; set r = n − t, ℓ = ℓ_r):
     - **Generate** D* qubits by Lemma 1 with a′ = (a + e) mod N. Qubit q
       receives the label u_q = j_q mod 2^r and is stored with it.
     - **Sieve** for stages σ = 0, …, ℓ−1: let c_σ = min(σb, r−1). All current
       labels lie in the subgroup 2^{c_σ}Z_{2^r}. The *bucket* of label u is
       ⌊u/2^{c_σ}⌋ mod 2^{c_{σ+1}−c_σ} (bits c_σ … c_{σ+1}−1). Scan the current
       qubits in storage order with a table of 2^{c_{σ+1}−c_σ} ≤ 2^b slots
       holding at most one waiting qubit per bucket: if the slot of the bucket
       is empty, park the qubit there; otherwise remove the waiting qubit A
       (label u_A) and combine it with the current qubit B (label u_B) by 2.6.
       On outcome 1 keep the resulting qubit with label (u_A − u_B) mod 2^r;
       on outcome 0 discard it. Qubits left in the table at the end of the
       stage are discarded. (Discarded qubits are measured and freed.)
     - **Read out**: if fewer than F qubits remain, set bit e_t = 0. Otherwise
       take the first F remaining qubits; among them, for those whose label is
       2^{r−1} ("useful"), apply H and measure; set e_t to the majority of these
       outcomes (e_t = 0 if there are none or on a tie). Discard the rest.
     - e ← e + e_t 2^t.
   * Candidate c = (a + e) mod N. **Test** it k times with fresh copies exactly
     as in the baseline: apply U_c controlled by the first qubit, measure the
     first qubit in the X basis (H then measure). If all k outcomes are +,
     output c and halt.
3. If no candidate passed, output 0.

There are no other branches, restarts or loops: the control flow depends on
outcomes only through the halting test, label values and coins, and every
loop has a fixed trip count.

## 4. Correctness of the ideal algorithm GS*

Fix N, s. Let g* = ⌊s/W⌋ (< G since s < N ≤ GW), a* = g*W ≤ s and
d = s − a* ∈ [0, W). Since W − 1 < N/K, d < N/K. Write d = Σ_t d_t 2^t (d < 2ⁿ).

**Lemma 2 (round t of guess g*, given e = d mod 2^t).** Assume entering round t
of guess g* with e = d mod 2^t. Then the generated qubits have δ = d − e (a
multiple of 2^t with 0 ≤ δ ≤ d < N/K) and, for clean qubits, phase
jδ/M = j·((d−e)/2^t)/2^r, which modulo 1 depends only on u = j mod 2^r. Put
δ_t = (d − e)/2^t; note δ_t ≡ d_t (mod 2). Round t sets e_t = d_t except with
probability at most (b + 2)e^{−F/16}.

*Proof.* Fix the source x's of all copies generated in the round (we average at
the end). By Lemma 1 and 2.6 the labels j_q are i.i.d. uniform on Z_M and the
coins are i.i.d. fair, jointly independent, and independent of the x's.
Every operation keeps each stored qubit in a pure state |φ(θ)⟩; by 2.6 a kept
combination has phase θ_A − θ_B and label u_A − u_B. By induction, a stored
qubit with label u descends from a set A of generated qubits with
|A| = 2^{σ} after σ stages, and u = Σ_{q∈A} ε_q u_q, θ = Σ_{q∈A} ε_q θ_q for
the same signs ε_q = ±1. If every q ∈ A is clean then θ ≡ u δ_t/2^r (mod 1)
("clean descendant"). Disjoint stored qubits have disjoint ancestor sets.

*(a) Label distribution.* Let 𝓗_σ be the history up to the start of stage σ
(all bucket values revealed so far, all coins, the storage order and the
number X_σ of stored qubits). Claim: given 𝓗_σ, the current labels are i.i.d.
uniform on L_σ = 2^{c_σ}Z_{2^r}. True for σ = 0 (u_q = j_q mod 2^r with j_q
uniform). Inductive step: the stage reveals the buckets, i.e. the cosets of
L_{σ+1} in L_σ; given them the labels are independent and uniform on their
cosets. The pairing, the parked qubits and the storage order are functions of
the buckets only. For a combined pair in the same coset, u_A − u_B = v_A − v_B
where v_A, v_B are independent uniform on L_{σ+1}; the difference is uniform on
L_{σ+1} and independent over disjoint pairs, of the buckets, and of the coins
(which are independent of everything). Keeping exactly the outcome-1 pairs
gives the claim for σ+1. After ℓ stages c_ℓ = r − 1, so the final labels are
i.i.d. uniform on {0, 2^{r−1}} given the history.

*(b) Counting.* In a stage, a bucket receiving m qubits produces ⌊m/2⌋ pairs,
so the number of pairs is P_σ ≥ (X_σ − 2^b)/2. Given 𝓗_σ and the buckets,
X_{σ+1} ~ Bin(P_σ, ½). Let D_σ = f^{ℓ−σ}(F). Since ℓ ≤ b and f is increasing
with f(z) ≥ z, X_0 = D* = f^b(F) ≥ f^ℓ(F) = D_0. If X_σ ≥ D_σ = 8D_{σ+1} + 2^b
then P_σ ≥ 4D_{σ+1}, and by the multiplicative Chernoff bound
P[Bin(P, ½) < D] ≤ exp(−(½)²(P/2)/2) ≤ e^{−D/4} for P ≥ 4D (lower tail at half
the mean; a binomial with more trials is stochastically larger). Since
D_{σ+1} ≥ F, P[X_ℓ < F] ≤ ℓ e^{−F/4} ≤ b e^{−F/16}.

*(c) Clean final qubits.* Every final qubit has an ancestor set of exactly 2^ℓ
generated qubits. The ancestor sets, the labels and the coins are determined
by the j's and coins, which are independent of the x's; given them, each
generated qubit is wrapped independently with probability δ/N (Lemma 1). Hence,
conditionally on the whole label/coin history, the final qubits are clean
independently, each with probability ≥ (1 − δ/N)^{2^ℓ} ≥ 1 − 2^ℓ δ/N >
1 − 2^b/K = 7/8.

*(d) Read-out.* Suppose X_ℓ ≥ F. Among the first F final qubits the number U of
useful ones (label 2^{r−1}) is Bin(F, ½) by (a), so P[U < F/4] ≤ e^{−F/16}
(Chernoff, half the mean). A clean useful qubit is |φ(2^{r−1}δ_t/2^r)⟩ =
|φ(δ_t/2)⟩ = (|0⟩ + (−1)^{δ_t}|1⟩)/√2, so H and measurement return δ_t mod 2 =
d_t with certainty. If more than U/2 useful qubits are clean, the majority is
d_t. By (c) and Hoeffding, given U = u ≥ F/4, P[#clean ≤ u/2] ≤
exp(−2u(7/8 − 1/2)²) = e^{−9u/32} ≤ e^{−9F/128} ≤ e^{−F/16}.

Summing (b) and (d): failure probability ≤ (b + 2)e^{−F/16}. Averaging over the
x's preserves the bound. ∎

**Lemma 3 (guess g*).** With probability ≥ 1 − n(b + 2)e^{−F/16} ≥ 0.99, guess
g* produces e = d and so c = (a* + d) mod N = s.

*Proof.* Entering round 0, e = 0 = d mod 1. If rounds 0..t−1 are correct,
e = d mod 2^t, and Lemma 2 applies. Union bound over n rounds (bits t ≥ the
bit length of d are 0 and are learned the same way). Numerically,
e^{−F/16} = e^{−2⌈log n⌉−6} ≤ e^{−6} n^{−2/ln 2} ≤ e^{−6} n^{−2.88}, and
n(b + 2) ≤ n(√n + 3) ≤ 4n^{1.5}, so the bound is ≤ 4e^{−6} < 0.01. ∎

**Lemma 4 (tests).** The test of a candidate c = s passes with certainty; a
candidate c ≠ s passes with probability exactly 2^{−k} given everything before
it (baseline argument: controlled U_c turns |ψ_{x,s}⟩ into |+⟩|x⟩ if c = s,
and otherwise leaves the two second-register basis states distinct, so the
first qubit is I/2). The probability that any of the ≤ G candidates differs
from s yet passes is ≤ G 2^{−k} ≤ 2^{b+3−(b+8)} = 1/32.

**Theorem 1 (ideal success).** GS* outputs s with probability ≥ 1 − 0.01 −
1/32 > 0.958. *Proof.* If no wrong candidate passes and guess g* yields s,
then either an earlier candidate equal to s passes, or g* is reached and its
candidate s passes; either way the output is s. ∎

## 5. Resources (identical for GS and GS*, on every branch)

Let A = ⌈log(S + 2)⌉, where S ≤ O(n 2^{4√n}) is the total allocated bits plus
qubits (below); A = O(√n). We charge A extra bit operations for every indexed
classical access and for every classically addressed gate.

**Samples.** Each guess acquires exactly n·D* (generation) plus at most k
(tests) copies, so on every branch

  Q ≤ G(nD* + k) ≤ 2^{b+3}(n 8^b(F + 2^b) + b + 8).

With b ≤ √n + 1: 2^{b+3}8^b 2^b = 8·32^b ≤ 256·2^{5√n}, and F ≤ 2^{√n} ≤ 2^b for
all n ≥ n₀ (absolute n₀), so Q ≤ 512 n 2^{5√n} + O(2^{2√n}) = O(n 2^{5√n}).
This counts every copy, including copies whose qubits are discarded, unused
final qubits, and failed tests and guesses.

**Quantum space.** At any time GS holds: the n-qubit catalyst; at most D*
stored qubits (the number never increases during a round, and rounds do not
overlap); one copy being processed (n + 1 qubits) and O(n) ancillas of 2.1/2.2.
Every measured or discarded qubit is reset/freed before the next allocation.
So S_Q ≤ D* + O(n) ≤ 8^b(F + 2^b) + O(n) ≤ 32·2^{4√n} + O(n) = O(2^{4√n}).

**Classical space.** Per stored qubit: its r ≤ n-bit label and an
O(log D*) = O(√n)-bit wire index; the bucket table: ≤ 2^b slots of O(√n) bits;
parameters, a, e, c, counters and the r_i: O(n) bits each, O(1) of them; the
fixed catalyst words (§6) O(1). Hence S_C = O(D*(n + √n) + 2^b√n + n) =
O(n 2^{4√n}).

**Work.** Per generated qubit: one source copy (n+1 units), U_{a′} (O(n)
gates), the Fourier measurement (n circuits V_{r_i}, O(n²) gates, O(n²) bit
operations for r_i), resets: O(n²) gates and bit operations, each charged A for
addressing, i.e. O(n²√n) ≤ O(n³). Per stored qubit per sieve stage: bucket
extraction (O(n) bit operations), one table access, at most one CNOT and one
measurement, one label subtraction (O(n)), each charged A: O(n√n); with ≤ b
stages, O(n²) per generated qubit. Read-out: O(F) = O(log n) per round. Per test:
O(n) gates for U_c plus O(n) classical work, charged A: O(n√n). Parameter
computation and catalyst preparation: O(n²). Gate synthesis of Toffoli and of
the fixed catalyst words is constant per gate. Therefore

  T = O(Q · n³) + O(n²) = O(n⁴ 2^{5√n}).

**Indices.** For B_T = 2^{5√n}n⁴: log B_T = 5√n + 4 log n, so log log B_T / log n
→ 1/2 and g(B_T) = 1/2. Likewise g(2^{5√n}n) = 1/2, g(n2^{4√n}) = 1/2,
g(2^{4√n}) = 1/2 (log of each is c√n + O(log n) with c ∈ {4,5}). The structured
bounds are exactly these envelopes with outer coefficient 1 (big-O).

## 6. The real catalyst and the success of GS

GS prepares |Γ'⟩ = ⊗_{t} |γ'_{n−t}⟩ (only the factors with v = n − t ∈ [1,n]
occur), where

* v = 1: |γ_1⟩ = (|0⟩ − |1⟩)/√2 = H X|0⟩ exactly;
* v = 2: |γ_2⟩ = (|0⟩ + i|1⟩)/√2 = S H|0⟩ exactly;
* v = 3: |γ_3⟩ = (|0⟩ + e^{iπ/4}|1⟩)/√2 = T H|0⟩ exactly;
* 4 ≤ v ≤ 8: |γ'_v⟩ = Y_v|0⟩ for a fixed single-qubit word Y_v over {H, T}
  (independent of N and s, listed in the appendix) with trace distance
  D(γ'_v, γ_v) ≤ 0.004 (the five distances sum to < 0.0091);
* v ≥ 9: |γ'_v⟩ = H|0⟩ = |+⟩, with D(|+⟩, |γ_v⟩) = sin(π/2^v) ≤ π/2^v.

Existence of words Y_v of bounded length with the stated accuracy also follows
from the density of the group generated by H and T in SU(2) modulo phase
(Nielsen–Chuang §4.5.3); they are fixed constants of the algorithm, like the
gate set. Using D(⊗a_i, ⊗b_i) ≤ Σ D(a_i,b_i),

  D(Γ', Γ) ≤ 0.0091 + Σ_{v≥9} π/2^v = 0.0091 + π/256 < 0.022.

GS and GS* are the same instrument (fixed gates, measurements, classical control,
fixed cutoffs) applied to the same source copies and to the initial catalyst
|Γ'⟩ respectively |Γ⟩. By monotonicity of trace distance under quantum
channels, their output distributions differ in total variation by at most
D(Γ', Γ) < 0.022. Hence

  P[GS outputs s] ≥ 0.958 − 0.022 > 0.93 ≥ 3/4 > 2/3,

for every N ≥ 2 and every s, unconditionally. The resource bounds of §5 hold on
every branch of GS because they depend only on the fixed control structure.

## 7. Fractional error tolerance

The analysis assumes that all acquired copies are independent ideal coset
states (the "wrapped" qubits of Lemma 1 are an internal effect of the reduction
on ideal copies, not malformed inputs). The proved malformed-sample fractional
guarantee is therefore epsilon(n) = 0, jointly with the four bounds above. No
positive tolerance is claimed; this is not a claim that none exists.

## Appendix: catalyst words

Words act on |0⟩ right-to-left as written (rightmost gate first); H is the
Hadamard, T = diag(1, e^{iπ/4}).

For |0⟩ and a word w, the trace distance between the pure states w|0⟩ and
|γ_v⟩ is sqrt(1 − |⟨γ_v|w|0⟩|²) (global phase irrelevant). Each string is read
as a matrix product, so its rightmost letter is applied first.

| v | Y_v | T letters | D(Y_v|0⟩, γ_v) |
|---|---|---|---|
| 4 | TTTTHTTTHTTTHTHTTTHTTTHTHTHTTTHTHTHTH | 25 | 0.002718 |
| 5 | HTTTTTTTHTTTTTTTHTTTHTHTTTHTTTHTHTTTHTHTHTHTTTHTH | 35 | 0.001396 |
| 6 | TTTTTTTHTTTHTTTTTTTHTTTHTHTHTHTHTHTHTHTHTH | 29 | 0.000278 |
| 7 | TTTTHTTTTTHTTTTTHTTTHTHTTTHTTTHTTTHTTTHTHTTTHTH | 35 | 0.003994 |
| 8 | HTHTTTHTTTHTHTHTTTHTHTHTTTHTHTHTH | 20 | 0.000706 |

These were found by exhaustive search over words with at most 14 Hadamards
and checked by direct 2×2 matrix multiplication in double precision (errors
far below the stated 6-digit values). Only the bound D ≤ 0.004 for each, and
the sum < 0.0091, is used; if a reader prefers not to rely on the table, any
fixed words with these accuracies (they exist by density of ⟨H,T⟩, as noted
above) give the same theorem.
