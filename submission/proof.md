# BLC-P5M: boosted-leaf, length-capped binary collimation at (T, S_C, Q) exponents (8/5, 13/10, 19/20)

All logarithms are base 2. N ≥ 2 is the input, s ∈ Z/NZ the secret, n = ⌈log N⌉,
ω = e^{2πi/N}. One algorithm, called BLC-P5 (BLC below), with the single parameter choice of §1, is
used for all five claims. The four resource claims are proved jointly in §9 for the
same execution, and the success probability bound in §8 holds for every N and s.

Summary of what is proved. The explicit inequalities below are for n ≥ 2^20, where Q_cap
(§1) is defined and enforced. For the finitely many bit lengths n < 2^20 the exhaustive
branch of §10 is used, with T = O(N n^4), S_C, S_Q = O(n²) and Q ≤ N(n+10) (no Q_cap); these
are bounded by absolute constants, so the big-O envelopes hold for every N:

* T ≤ c·n^{4}·2^{(8/5)√n}, hence T = O(n^{4}·2^{(8/5)√n}), index 1/2;
* S_C ≤ c·n^{3/2}·2^{(13/10)√n}, hence S_C = O(n^{3/2}·2^{(13/10)√n}), index 1/2;
* S_Q ≤ c·n, index 0;
* Q ≤ c·n^{5/2}·2^{(19/20)√n}, hence Q = O(n^{5/2}·2^{(19/20)√n}), index 1/2;
* success probability ≥ 1 − 2^{−8} > 2/3; malformed fraction tolerated: 0.

c denotes absolute constants (independent of N, s and of all outcomes).

The algorithm is a binary collimation sieve in the sense of Kuperberg
(arXiv:1112.3333, Algorithm 4.1): phase vectors are tensored, a block of label bits
is measured, and the survivors are re-indexed. Its schedule has three features that
together give the stated trade-off: leaf vectors are tensor products of a0 ≈ (13/20)√n
qubits ("boosted leaves"), list lengths grow by one bit per level until a cap
S ≈ (13/10)√n, and the tree has depth r ≈ (19/20)√n, so that only ≈ 2^{(19/20)√n} copies
are used. Every probabilistic statement below is proved in full; no distributional
heuristic about labels is used.

## 1. Parameters

Fix n0 = 2^20. For n ≥ n0 put

* λ = ⌈log n⌉ (so λ ≥ 20 and 2^{λ−1} < n ≤ 2^λ), R = ⌈√n⌉ (so √n ≤ R < √n + 1);
* κ = ⌈λ/2⌉ + 6, p = 2^{1−κ};
* A = ⌈13R/20⌉, a0 = A + 4, S = ⌈13R/10⌉, E = ⌈λ/2⌉ + 40, r = ⌈19R/20⌉ + E;
* level lengths ℓ_i = min(S, a0 + i) for 0 ≤ i ≤ r−1, and ℓ_r = 1;
* N = 2^e·M with M odd, μ = ⌈log M⌉ (μ = 0 if M = 1). Since e is an integer,
  e + μ = ⌈e + log M⌉ = n;
* D = μ + r + 3λ + 45; B_odd = e + D − 1 = n + r + 3λ + 44;
* K = 2^{13}(r + 2λ + 22) roots per odd stage, J = μ + 2;
* γ = r + λ + 7, G = 2^γ (decoder grid);
* δ = 2^{−(r+3λ+45)} (label-extraction error), R_t = 600(r + 4λ + 50) (an integer; since
  ln(4(n+2)) ≤ (λ+3)ln 2, R_t/800 ≥ 0.6932(r + 4λ + 48) ≥ ln(4(n+2)/δ));
* Q_cap = 2^{r+2λ+29} (hard cap on acquired copies).

All are computed from n and N with integer arithmetic (integer square root by binary
search, μ and e by scanning the bits of N), in poly(n) bit operations.

Useful size facts for n ≥ n0, each a direct consequence of the definitions:
(F1) a0 ≤ (13/20)R + 5 ≤ n ≤ 2^λ; (F2) r ≤ 19R/20 + 1 + E ≤ (19/20)√n + λ/2 + 44 and
r + 2λ + 22 ≤ 2√n (because (2 − 19/20)√n ≥ 5λ + 82 for n ≥ 2^20); (F3) S ≤ (13/10)R + 1 ≤ (13/10)√n + 2.3;
(F4) a0 ≤ S (as S − a0 ≥ (13/10 − 13/20)R − 6 > 0); (F5) p ≤ 2^{−λ/2−5} ≤ 1/(32√n) and r ≤ 2√n (by (F2)), so 2pr ≤ 1/8.

## 2. The source and Fourier labels

Write |χ_k⟩ = N^{−1/2} Σ_y ω^{−ky}|y⟩ and |φ_k⟩ = (|0⟩ + ω^{ks}|1⟩)/√2.
Since |x⟩ = N^{−1/2}Σ_k ω^{kx}|χ_k⟩,

|ψ_{x,s}⟩ = N^{−1/2} Σ_k ω^{kx} |φ_k⟩|χ_k⟩,

and averaging over x kills all terms with k ≠ k′ (Σ_x ω^{(k−k′)x} = 0). Hence

ρ_s = N^{−1} Σ_k |φ_k⟩⟨φ_k| ⊗ |χ_k⟩⟨χ_k|.   (2.1)

So a copy is a uniformly random label k ∈ Z/NZ together with the product state
|φ_k⟩|χ_k⟩, independently across copies. The translation X_c|y⟩ = |y + c mod N⟩
satisfies X_c|χ_k⟩ = ω^{kc}|χ_k⟩.

**Basic test.** Prepare an ancilla in |+⟩, apply X_c to the second register
controlled by the ancilla, then measure the ancilla in the X basis, or in the Y basis
(apply S† then H, then measure). On |χ_k⟩ the ancilla becomes (|0⟩ + ω^{kc}|1⟩)/√2 and
|χ_k⟩ is unchanged. For a qubit (|0⟩ + e^{iφ}|1⟩)/√2, the X outcome Z ∈ {±1} has
E[Z] = cos φ and the Y outcome (|±i⟩ = (|0⟩ ± i|1⟩)/√2) has E[Z] = sin φ. We use this
fact for both label extraction and decoding. Controlled X_c is a controlled modular
addition of the constant c, built exactly from NOT/CNOT/Toffoli with O(n) gates and
O(n) ancillas as in the baseline (compare with N − c, add c or c − N, uncompute); the
Toffoli has an exact Clifford+T decomposition. The first qubit of the copy is never
touched by the tests, so after the tests it is still |φ_k⟩.

**Lemma 1 (label extraction).** For each j = 0,…,n+1, perform R_t X-tests and R_t
Y-tests with c = 2^j mod N, and let ĉ_j, ŝ_j be the mean outcomes. Let ŷ_j be the
point u/64 (u = 0,…,63) maximizing ĉ_j·cos(2πu/64) + ŝ_j·sin(2πu/64), using a fixed
64-entry table with entries rounded to 12 bits. Reconstruct as in Lemma 8 below
(with J = n+1) to get b_0, and output k̂ = round(N·b_0) mod N. Then
Pr[k̂ ≠ k] ≤ δ, and the extraction uses only exact gates and O(n²·R_t) gates in
total.

*Proof.* Let φ_j = frac(2^j k/N). Each test outcome is ±1 with mean cos 2πφ_j or
sin 2πφ_j, and the tests are independent given k. By Hoeffding,
Pr[|ĉ_j − cos 2πφ_j| > 0.05] ≤ 2e^{−R_t/800}, and likewise for ŝ_j. With all 2(n+2)
estimates within 0.05 (failure ≤ 4(n+2)e^{−R_t/800} ≤ δ), every candidate's score is
within 0.1 + 0.001 of cos 2π(φ_j − u/64). The candidate nearest φ_j has true value at
least cos(π/64) > 0.998, hence score > 0.897, while any u/64 at circular distance ≥ 1/8
from φ_j has true value at most cos(π/4) < 0.708, hence score < 0.809. So the maximizer
is within circular distance < 1/8 of φ_j. Lemma 8 (applied to φ = k/N and J = n+1) then gives
|b_0 − k/N|_circ < 2^{−(n+1)}/8 ≤ 1/(16N) < 1/(2N), so k̂ = k. □

## 3. Phase vectors, label groups and collimation

A *label group* is Λ = Z/2^f × Z (odd stages, f = e) or Λ = Z/2^f (2-adic stages), with
a homomorphism χ: Λ → C^× such that the phase attached to a label is χ(·); χ is
defined in §6 and §7. For P ≥ 0 let ρ_P: Λ → H_P be reduction of the first coordinate
mod 2^{min(P,f)} and of the integer coordinate (if present) mod 2^{max(0,P−f)}. Then
ρ_P is a homomorphism onto a finite group H_P, and ρ_P factors through ρ_{P+m}. In odd
stages |H_P| = 2^P for every P, so the kernel of H_{P+m} → H_P has exactly 2^m elements.
In 2-adic stages |H_P| = 2^P for P ≤ f, and we only use P + m ≤ f, so the same holds.

A *phase vector* of length L and prefix P is a classical list of labels
a_0,…,a_{L−1} ∈ Λ with a common value ρ_P(a_j), together with the quantum state

|v⟩ = L^{−1/2} Σ_{j<L} χ(a_j) |j⟩  (up to a global phase)

on ⌈log L⌉ qubits. All our lengths are powers of two.

**Leaves.** Take a0 fresh copies and extract their labels k_1,…,k_{a0} (Lemma 1),
keeping their first qubits. The tensor product of the qubits |φ_{k_i}⟩ is the phase
vector of length 2^{a0}, index j ∈ {0,1}^{a0}, with labels Σ_{i: j_i = 1} ι(k_i), where
ι(k) ∈ Λ is the leaf label of §6/§7. It has prefix 0. Its label list is computed
incrementally in O(2^{a0}·n) bit operations.

Every element of a phase vector built below corresponds to a distinct computational
basis state of the leaf qubits that formed it (tensoring and re-indexing are
injective), and its label is the sum of ι(k) over the leaf qubits equal to 1 in that
basis state.

## 4. The merge

**Input:** two phase vectors (a_j)_{j<L}, (b_j)_{j<L} of length L = 2^ℓ with the same
prefix P, a block size m ≥ 0 and an output length L′ = 2^{ℓ′}, where

m ≤ 2ℓ − ℓ′ − 2κ.   (4.1)

**Procedure.**
1. The joint state is L^{−1}Σ_{j,j′} χ(a_j + b_{j′})|j, j′⟩. All sums a_j + b_{j′} have the
   same ρ_P. Let the *class* of an element x be cl(x) = ρ_{P+m}(x); the classes of the
   b's lie in one coset of the 2^m-element kernel, and so do the classes of the sums.
2. Compute cl(a_j) + cl(b_{j′}) ∈ H_{P+m} coherently into a fresh register by two table
   lookups and an addition, measure it, obtaining v, and uncompute the lookups. The
   state becomes |S_v|^{−1/2} Σ_{(j,j′)∈S_v} χ(a_j + b_{j′})|j,j′⟩ with
   S_v = {(j,j′): cl(a_j) + cl(b_{j′}) = v}, and Pr[v] = |S_v|/L².
3. Re-index (Lemma 3): replace (j,j′) by its rank t ∈ [0,|S_v|) in the order
   "j first, then j′".
4. Measure the high bits ⌊t/L′⌋ = β. If β < ⌊|S_v|/L′⌋, the result is the phase vector
   of length L′ formed by ranks βL′,…,βL′+L′−1 (index t − βL′); its labels are computed
   classically by unranking those L′ ranks. Otherwise (a partial block) the merge
   *fails*. The output has prefix P + m.

**Lemma 2.** For every pair of input vectors satisfying (4.1), and conditional on
everything before the merge, Pr[merge fails] ≤ 2^{1−κ} = p.

*Proof.* Let θ = 2^{ℓ′+κ}. Since there are at most 2^m possible v,
Pr[|S_v| < θ] = Σ_{v: |S_v|<θ} |S_v|/L² < 2^m θ/L² = 2^{m+ℓ′+κ−2ℓ} ≤ 2^{−κ} by (4.1).
Given v with |S_v| ≥ θ, the rank t is uniform on [0,|S_v|) when measured in step 4
(the state is a uniform-amplitude superposition), so the partial block is hit with
probability (|S_v| mod L′)/|S_v| < L′/θ = 2^{−κ}. □

The bound uses no assumption on the labels.

**Lemma 3 (implementation and cost).** Steps 1–4 are implemented exactly with
NOT, CNOT, Toffoli, H and computational-basis measurement, using O(ℓ + n) qubits
besides the two input registers, O((L + L′)·(ℓ + m)) gates, and O((L + L′)·(n + ℓ²))
classical bit operations, before address charges. (For our schedules ℓ, m ≤ 3√n, so this is
O((L + L′)·√n) gates and O((L + L′)·n) bit operations.)

*Proof.* Classically: sort the b's by class (stable, by index) and record, for every
class u in the kernel coset, its start position st(u) in the sorted order and its size
sz(u); let σ(q) be the original index of the q-th sorted b and pos(j′) the position of
b_{j′} within its class. For j let u(j) = v − cl(a_j), cnt(j) = sz(u(j)) and
off(j) = Σ_{i<j} cnt(i). Then S_v = {(j,j′): cl(b_{j′}) = u(j)} and the rank of (j,j′)
is t = off(j) + pos(j′). Let j_1 < j_2 < … be the indices with cnt > 0.

Coherent table lookup of an L-entry table with w-bit entries indexed by a register is
implemented by iterating over the entries: for each entry, an equality test of the
index against the constant (O(ℓ) Toffolis with O(ℓ) ancillas, uncomputed after use)
controls a CNOT of the entry into the target; this costs O(L(ℓ + w)) gates. Every table used
below has entries of w ≤ 2ℓ + m bits: class keys (m bits), offsets and positions (< L² ≤ 2^{2ℓ},
so ≤ 2ℓ bits), and indices (ℓ bits). Full labels are never looked up coherently. The
re-indexing map is computed as: (i) t := off(j) + pos(j′) into a fresh register
(two lookups, one adder); (ii) erase j′ by XOR-ing σ(st(u(j)) + t − off(j)) into it
(lookups of off and st∘u indexed by j, a subtraction and a lookup of σ indexed by a
position; each intermediate is uncomputed in reverse order); (iii) erase j by XOR-ing
j_c into it, where c = #{c′: off(j_{c′}) ≤ t} is computed by L comparisons of t with
constants, summed into a counter, followed by a lookup of the list (j_c), and then
uncomputed. On S_v these maps are the bijection (j,j′) ↔ t and its inverse, so every
temporary returns to |0⟩. Steps 1–2 are two lookups of ⌈log|H|⌉-bit class
representatives (we store only the kernel coordinate, m bits), an adder on the kernel
coordinates (two component-wise adders when the block straddles position e, the kernel being
Z/2^{e−P} × Z/2^{P+m−e}; the constant carry from the common coset representatives is
precomputed) and m measurements. Step 4 is a measurement of the high bits of t. Classically, the class key of each label is
read as m bits at a known position (O(m) bit operations per label), the b's are sorted by their
m-bit keys (O(L·ℓ·m) bit operations), the tables above take O(L·ℓ) bit operations, and the L′
output labels (each the sum of two labels of at most 4n bits, §9) take O(L′·n) bit operations.
The total is O((L + L′)·(n + ℓ²)). □

## 5. Trees

A *tree with target B* (B ≥ 0 is a number of label bits) is built by the recursive
procedure Build(i), i = 0,…,r:

* Build(0): acquire a0 copies and form a leaf (§3); prefix 0, length 2^{ℓ_0}.
* Build(i), i ≥ 1: repeat { x := Build(i−1); y := Build(i−1); merge x, y with block
  m_i′ = min(m_i, B − P_{i−1}) and output length 2^{ℓ_i} } until the merge succeeds;
  return the result.

Here m_i = 2ℓ_{i−1} − ℓ_i − 2κ and P_i = Σ_{i′≤i} m_{i′}′ is the prefix after level i
(so P_0 = 0). The order is depth-first: x is stored while y is built. The output of
Build(r) is a *root*: a phase vector of length 2^{ℓ_r} = 2, i.e. a single qubit
χ(a_0)|0⟩ + χ(a_1)|1⟩ up to normalization, with a_0, a_1 known.

**Lemma 4 (enough bits).** For n ≥ n0, every m_i ≥ 0 satisfies (4.1) with ℓ = ℓ_{i−1},
ℓ′ = ℓ_i, and Σ_{i=1}^r m_i ≥ B_odd. Consequently every tree with target B ≤ B_odd has
P_r = B, i.e. both root labels have the same ρ_B.

*Proof.* (4.1) holds with equality for m_i and hence for m_i′ ≤ m_i. Nonnegativity: for
1 ≤ i ≤ r−1, m_i ≥ ℓ_{i−1} − 1 − 2κ ≥ a0 − 1 − 2κ ≥ (13/20)R + 3 − 2κ > 0 because ℓ_i ≤ ℓ_{i−1} + 1 and
(13/20)R ≥ (13/20)√n > λ + 13 ≥ 2κ for n ≥ n0, and
m_r = 2ℓ_{r−1} − 1 − 2κ > 0. Summing,
Σ_{i=1}^r m_i = 2Σ_{i=0}^{r−1}ℓ_i − Σ_{i=1}^{r}ℓ_i − 2κr = a0 + Σ_{i=0}^{r−1}ℓ_i − 1 − 2κr.
Let f(x) = min(13R/10, 13R/20 + x). Since a0 ≥ 13R/20 and S ≥ 13R/10, ℓ_i ≥ f(i) for i < r, and f is
nondecreasing with 0 < f ≤ 13R/10 on [−1, r]. Hence
Σ_{i=0}^{r−1}ℓ_i ≥ Σ_{i=0}^{r−1} f(i) ≥ ∫_{−1}^{r−1} f(x)dx ≥ ∫_0^r f(x)dx − 13R/10.
As r ≥ 19R/20 + E ≥ 13R/20,
∫_0^r f = ∫_0^{13R/20}(13R/20 + x)dx + (r − 13R/20)(13R/10) ≥ (169/400)R² + (169/800)R² + (3R/10 + E)(13R/10)
= (819/800)R² + (13/10)ER.
With a0 ≥ 1, r ≤ 19R/20 + 1 + E and B_odd = e + D − 1 ≤ R² + r + 3λ + 44,
Σ m_i − B_odd ≥ (19/800)R² + R((13/10)E − 13/10 − (19/10)κ − 19/20) − 2κ(1 + E) − E − 3λ − 46.
Substituting λ/2 + 6 ≤ κ ≤ λ/2 + 6.5 and λ/2 + 40 ≤ E ≤ λ/2 + 40.5, the coefficient of R is
≥ 187/5 − (3/10)λ, and the subtracted terms are at most (λ + 13)(λ/2 + 41.5) + 3.5λ + 86.5 =
0.5λ² + 51.5λ + 626 ≤ 4.7λ² (λ ≥ 20). So the difference is ≥ ((19/1600)R² − (3/10)λR) +
((19/1600)R² − 4.7λ²) + (187/5)R ≥ 0 since R ≥ √n ≥ 25.3(log n + 1) ≥ 25.3λ for n ≥ 2^20
(at n = 2^20: 1024 ≥ 531.3; √n/(log n + 1) increases). □

**Lemma 5 (expected copies).** A tree acquires in expectation at most 2·a0·2^r copies.
Each merge attempt at level i consumes inputs built from 2^i·a0 distinct copies, which
are never reused.

*Proof.* By Lemma 2 the number of attempts in Build(i) is dominated by a geometric
variable with mean ≤ 1/(1−p), whatever happened before. By Wald's identity
E[copies(Build(i))] ≤ 2E[copies(Build(i−1))]/(1−p), so E ≤ a0·2^r(1−p)^{−r}
≤ a0·2^r·e^{2pr} ≤ e^{1/8}a0·2^r ≤ 2a0·2^r by (F5). A failed merge discards both inputs. □

## 6. The odd part (only if M > 1)

**Leaf labels.** Let a copy have extracted label k. Put k_2 = k mod 2^e and
k_M = k mod M. Draw a uniform integer W of D + r + 3λ + 60 bits, put
Z = ⌊2^D/M⌋, z = W mod Z and κ̃ = k_M + M·z ∈ [0, MZ) ⊂ [0, 2^D). The leaf label is
ι(k) = (k_2, κ̃) ∈ Λ = Z/2^e × Z. For (x_2, X) ∈ Λ let x ∈ Z/NZ be the CRT element
with x ≡ x_2 (mod 2^e), x ≡ X (mod M), and set χ(x_2, X) = ω^{x s′}, where s′ is the
secret of the stage. Then χ(ι(k)) = ω^{k s′}, χ is a homomorphism, and the phase
vectors of §3–§5 are exactly as stated.

**Stage j (j = 0,…,J).** Let α_j ∈ Z/NZ be the CRT element with α_j ≡ 1 (mod 2^e),
α_j ≡ 2^j (mod M). It is a unit. Before label extraction, every copy of the stage has
x ↦ α_j x mod N applied to its second register (in place: compute α_j x into a fresh
register, then clear x by computing α_j^{−1}(α_j x); O(n²) gates). Since x ↦ α_j x is a
permutation of Z/NZ, this maps ρ_s exactly to ρ_{s′} with s′ = α_j s. The stage builds K
trees with target B_odd. For root i with labels a_0, a_1 let d = a_1 − a_0 = (d_2, d̃).
By Lemma 4, d_2 = 0 and 2^{D−1} | d̃; put w_i = d̃/2^{D−1} ∈ Z. The controller flips a
fair coin b_i, measures the root qubit in the X basis (b_i = 0) or the Y basis
(b_i = 1), and records Z_i ∈ {±1}.

**Phase of a root.** Let y ∈ Z/M with 2^e y ≡ 2^{D−1}w_i (mod M); then the CRT element of
d is 2^e·y and χ(d) = ω^{2^e y s′} = e^{2πi y s′/M}. With β = 2^{D−1}(2^e)^{−1}s mod M,
s′ ≡ 2^j s (mod M) gives χ(d) = e^{2πi w_i θ_j}, θ_j = frac(2^j β/M). The root qubit is
(|0⟩ + e^{2πi w_iθ_j}|1⟩)/√2 up to a global phase, so E[Z_i | w_i, b_i = 0] = cos 2πw_iθ_j and
E[Z_i | w_i, b_i = 1] = sin 2πw_iθ_j (§2).

**Ideal world.** Define the ideal world by: the controller obtains every label exactly
(as if extraction never erred, so the raw test outcomes are not used), and every
κ̃ is uniform on [0, 2^D) and independent of everything else (the qubit then carries
label k with k_M := κ̃ mod M; since κ̃ mod M is then not exactly uniform, the ideal world
is only an analysis device). The real κ̃ is the image of (k_M, W) and differs from
U[0, MZ) by at most Z/2^{D+r+3λ+60} ≤ 2^{−(r+3λ+59)} in total variation, and
U[0, MZ) differs from U[0, 2^D) by at most M/2^D ≤ 2^{−(r+3λ+45)}. In the real world k is
uniform and k_M is a function of κ̃ = k_M + Mz, so the full real execution is the same
function of (κ̃'s, other randomness) as the ideal one, except when a label is wrong.
Over at most Q_cap leaves (§8) the two executions differ with probability at most
Q_cap(δ + 2^{−(r+3λ+45)} + 2^{−(r+3λ+59)}) ≤ 3·2^{−17}.

**Lemma 6 (deferred top bits).** In the ideal world write κ̃ = L + 2^{D−1}t with
L < 2^{D−1} and t ∈ {0,1}; t is a fair bit independent of L. Let F be the σ-algebra
generated by all data of earlier stages, the L's and k_2's of all leaf qubits of the stage, all collimation and
truncation outcomes, all decisions, and the controller's coins other than b_i and the representative draws
(which the ideal world replaces by the κ̃'s). Then all
measurement outcomes and decisions of tree building are F-measurable, the top bits are
i.i.d. fair and independent of F, and for root i
w_i = c_i + Σ_l ε_l t_l with c_i ∈ Z and ε_l ∈ {−1,0,1} F-measurable and some ε_l ≠ 0.

*Proof.* Tree decisions depend on the classes ρ_P of label sums with P ≤ B_odd = e + D − 1
and on the sizes |S_v|; the integer coordinate of such a class is a sum of κ̃'s mod
2^{D−1}, which does not depend on the t's; the first coordinate does not involve κ̃.
The two root elements are distinct basis states x ≠ x′ of the leaf qubits of the tree,
and d̃ = Σ_l ε_l κ̃_l with ε_l = x_l − x′_l, not all zero. Then
d̃ = Σ ε_l L_l + 2^{D−1}Σ ε_l t_l and 2^{D−1} | d̃, so c_i = Σε_l L_l / 2^{D−1} ∈ Z. □

Moreover, |w_i| < 2·(number of leaf qubits of the tree) ≤ 2^{r+1}a0 ≤ 2^{r+λ+1}, because
|d̃| < (#leaf qubits)·2^D. Distinct roots use disjoint copies, so conditional on F the
triples (t's of tree i, b_i, Z_i) are independent across i.

**Decoder.** For each grid point y = u/G (u = 0,…,G−1) compute
Ŝ(y) = K^{−1}Σ_i Z_i·ĝ_i(y), where ĝ_i(y) approximates g_i(y) = cos 2πw_iy (b_i = 0) or
sin 2πw_iy (b_i = 1): compute (w_i u) mod G exactly, keep its top 12 bits and read a fixed
4096-entry 12-bit table of cos/sin; the error is ≤ 2π·2^{−12} + 2^{−12} < 2^{−9}. Output
ŷ_j = argmax_y Ŝ(y) (first maximizer).

**Lemma 7.** In the ideal world, Pr[|ŷ_j − θ_j|_circ ≥ 1/8] ≤ 2^{−(λ+12)}.

*Proof.* Condition on F. For fixed y, V_i = Z_iĝ_i(y) are independent, |V_i| ≤ 1 + 2^{−9},
and E[Z_i g_i(y) | F] = ½·E[cos 2πw_i(θ_j − y) | F] (average over b_i and use §2; the
product formula cos a cos b + sin a sin b = cos(a − b)). With x = θ_j − y,
|E[e^{2πiw_ix} | F]| = Π_{l: ε_l≠0}|(1 + e^{2πiε_lx})/2| = |cos πx|^{#{ε_l≠0}} ≤ |cos πx|.
Let y* be the grid point nearest θ_j: |w_i x*| ≤ 2^{r+λ+1}/(2G) = 2^{−7}, so
E[V_i | F] ≥ ½cos(2π/128) − 2^{−9} ≥ 0.4994 − 0.0020. For |x|_circ ≥ 1/8,
E[V_i | F] ≤ ½cos(π/8) + 2^{−9} ≤ 0.4620 + 0.0020. The gap is ≥ 0.0334 = 2τ with
τ = 0.0167. Hoeffding (range ≤ 2.004): Pr[|Ŝ(y) − E Ŝ(y)| ≥ τ] ≤ 2exp(−2Kτ²/2.004²)
≤ 2exp(−0.0001388K). A union over the G points gives failure probability
≤ 2^{γ+1}exp(−0.0001388K) ≤ 2^{−(λ+12)}, because 0.0001388K ≥ 1.137(r + 2λ + 22) and
ln 2·(γ + 1 + λ + 12) = 0.6932(r + 2λ + 20). Outside this event Ŝ(y*) exceeds Ŝ at every
point at circular distance ≥ 1/8, so the maximizer is closer than 1/8. □

**Lemma 8 (reconstruction).** Let φ ∈ [0,1) and let estimates ŷ_j satisfy
|ŷ_j − frac(2^jφ)|_circ < 1/8 for j = 0,…,J. Put b_J = ŷ_J and, for j = J−1,…,0, let b_j be
whichever of b_{j+1}/2, (b_{j+1}+1)/2 is circularly closer to ŷ_j. Then
|b_0 − φ|_circ < 2^{−J}/8.

*Proof.* Let ε_{j+1} = |b_{j+1} − frac(2^{j+1}φ)|_circ ≤ 1/8. frac(2^jφ) equals one of the two
halves of frac(2^{j+1}φ); the matching candidate is within ε_{j+1}/2 of it and the other one is
at distance ≥ 1/2 − ε_{j+1}/2. So the matching candidate is within 1/8 + ε_{j+1}/2 ≤ 3/16 of ŷ_j
and the other one at distance > 1/2 − 1/16 − 1/8 = 5/16. Hence b_j is the matching
candidate and ε_j ≤ ε_{j+1}/2. □

All b_j are dyadic with at most γ + J + 2 bits, computed exactly. Apply Lemma 8 with
φ = β/M: 2^{−J}/8 = 2^{−μ−5} < 1/(2M), so β = round(M·b_0) mod M, and then
s mod M = β·2^e·(2^{D−1})^{−1} mod M (extended Euclid). Call this s_M.

## 7. The 2-adic part (only if e ≥ 1)

Let s* ∈ [0,N) be the CRT element with s* ≡ s_M (mod M), s* ≡ 0 (mod 2^e) (s_M = 0 if
M = 1). Then s − s* ≡ 0 (mod M), so s − s* ≡ M·u (mod N) for a unique u ∈ Z/2^e
(multiplication by M is a bijection Z/2^e → MZ/NZ). Determine the bits u_0, u_1, … in
order. At step j (0 ≤ j ≤ e−1), with U_j = Σ_{i<j}u_i2^i known, every copy has the constant
s* + M·U_j subtracted from its second register on the |1⟩ branch (controlled modular
subtraction, exact), which maps ρ_s to ρ_{s″} with s″ = s − s* − MU_j ≡ M·2^j·u′,
u′ = (u − U_j)/2^j mod 2^{e−j}. Put f = e − j. Then ω^{k s″} = e^{2πi k u′/2^f} depends only on
k mod 2^f. Use Λ = Z/2^f, ι(k) = k mod 2^f, χ(x) = e^{2πi x u′/2^f}, and build up to T_2 := 2λ + 20 trees
with target f − 1 (≤ B_odd). For a root, d = a_1 − a_0 ∈ Z/2^f has ρ_{f−1}(d) = 0, so
d ∈ {0, 2^{f−1}}. If d = 2^{f−1}, the root qubit is (|0⟩ + (−1)^{u′}|1⟩)/√2 and an X measurement
returns u_j = u′ mod 2 with certainty; stop the step. If d = 0 build the next tree; if all T_2 roots have d = 0, the step fails and the
algorithm outputs 0.

**Lemma 9.** In the ideal world of §6 (exact labels; label errors are accounted separately
in §8), each tree of step j yields d = 2^{f−1} with probability
exactly 1/2, independently of earlier trees; so step j fails (T_2 roots with d = 0) with
probability 2^{−(2λ+20)}.

*Proof.* k is uniform on Z/NZ and 2^f | N, so k mod 2^f = L + 2^{f−1}t with L < 2^{f−1} and
t a fair bit independent of L. Tree decisions use only ρ_P with P ≤ f − 1, i.e. sums of
the L's mod 2^{f−1}, so the t's are independent of them (as in Lemma 6). The root pair
differs in a nonempty set of leaf qubits, and d = Σε_lL_l + 2^{f−1}Σ ε_l t_l with
Σε_lL_l ≡ 0 (mod 2^{f−1}); the parity of Σ_{ε_l≠0} t_l is a fair bit independent of everything
else. □

After step e−1, u is known and the output is s = s* + M·u mod N.

## 8. The whole algorithm and its success probability

For n < n0 run the exhaustive algorithm of §10. Otherwise run §6 (if M > 1) and §7 (if
e ≥ 1) and output s. A global counter of acquired copies is kept; if an acquisition would
exceed Q_cap, the algorithm *aborts* and outputs 0.

The number of trees is at most (J+1)K + e·T_2 ≤ (n+3)·2^{13}·2√n + n(2λ+20) ≤ 2^{16}n^{3/2} by (F2).
By Lemma 5 the expected number of acquisitions (without the cap) is
≤ 2^{16}n^{3/2}·2a0·2^r ≤ 2^{18}n^2·2^r ≤ 2^{18+2λ+r} (using a0 ≤ (13/20)R + 5 ≤ 2√n for
n ≥ n0), so Pr[abort] ≤ 2^{18+2λ+r}/Q_cap = 2^{−11} (Markov). Failure events and bounds:

| event | bound |
|---|---|
| abort | 2^{−11} |
| some extracted label wrong (≤ Q_cap labels) | Q_cap·δ ≤ 2^{−17} |
| ideal/real coupling of κ̃ (odd stages) | 2·2^{−17} |
| some odd stage decodes wrongly (J+1 ≤ n+3 ≤ 2n stages) | 2n·2^{−(λ+12)} ≤ 2^{−11} |
| some 2-adic step fails (≤ n ≤ 2^λ steps) | n·2^{−(2λ+20)} ≤ 2^{−20} |

If none occurs, every θ_j is estimated within 1/8, s_M is correct, every u_j is correct and
the output equals s. Every bound in the table is a constant independent of n (we used
n ≤ 2^λ and 2n·2^{−(λ+12)} ≤ 2^{−11}), and the total is
2^{−11} + 3·2^{−17} + 2^{−11} + 2^{−20} < 2^{−9} < 2^{−8}, so success probability is at least 1 − 2^{−8},
unconditionally, for every N with n ≥ n0 and every s; §10 covers smaller n.

## 9. Joint resource bounds (n ≥ n0)

All bounds hold on every execution branch, including failures, retries, discarded
inputs and aborts. The memory reachable by indexed access has M_mem = 2^{O(√n)} bits and
qubits, so each classical indexed access or classically addressed gate is charged
⌈log(M_mem + 2)⌉ ≤ c√n. Labels have at most
e + D + r + λ + 1 ≤ 4n bits.

**Samples.** (For n ≥ n0; §10 covers n < n0, where Q ≤ N(n+10) and no cap is used.) By the cap, Q ≤ Q_cap = 2^{r+2λ+29} ≤ 2^{(19/20)√n + 1.95 + λ/2 + 40.5 + 2λ + 29}
≤ c·n^{5/2}·2^{(19/20)√n} (as 2^{2.5λ} ≤ 2^{2.5}n^{5/2}). For the finitely many n < n0, Q is bounded by an absolute constant, so
Q = O(n^{5/2}·2^{(19/20)√n}) for every N. This counts every
copy ever acquired.

**Time.** We use three conventions. Every classical indexed access or classically addressed
gate is charged ⌈log(M_mem + 2)⌉ ≤ c√n. The controller emits each gate with O(√n) bit operations
(gate type and wire addresses of O(√n) bits), i.e. O(n) charged work per emitted gate,
including its execution. R_t = 600(r + 4λ + 50) ≤ c√n by (F2), r ≤ c√n, and ℓ_i ≤ S ≤ c√n.

(a) Each acquired copy costs n + 1. Label extraction (Lemma 1) uses 2(n+2)R_t tests of O(n)
gates, i.e. O(n²R_t) = O(n^{5/2}) gates and O(n^{7/2}) charged work, plus O(n·R_t) classical
bit operations on O(n)-bit words with address charges, i.e. O(n^{5/2}). Leaf representatives
(§6) cost O(n²). Per copy: O(n^{7/2}). Over ≤ Q_cap copies:
≤ c·n^{7/2}·2^{r+2λ+29} ≤ c′·n^{6}·2^{(19/20)√n}, since
r + 2λ + 29 ≤ (19/20)√n + 2.5λ + 72 and 2^{2.5λ} ≤ 2^{2.5}n^{5/2}.
(b) A leaf vector costs O(2^{a0}) label additions of O(n)-bit words, i.e. O(2^{a0}·n^{3/2})
with address charges (the same form as a merge with L′ = 2^{a0}). The number of leaves is ≤ Q_cap/a0.
(c) By Lemma 3, a merge with input length L and output length L′ uses O((L + L′)·√n) gates,
i.e. O((L + L′)·n^{3/2}) charged work (O(n) per emitted gate), and O((L + L′)·n) classical bit
operations, i.e. O((L + L′)·n^{3/2}) with address charges. So it costs ≤ c·n^{3/2}·(L + L′) ≤
3c·n^{3/2}·2^{a0+i} at level i (as ℓ_{i−1}, ℓ_i ≤ a0 + i). By Lemma 5 the number of merge attempts
at level i is ≤ Q_cap/(2^i a0). Summing over i ≤ r and adding (b):
≤ c·n^{3/2}·(r + 1)·Q_cap·2^{a0}/a0 ≤ c′·n^{3/2}·2^{r+a0+2λ+29}, as a0 ≥ (13/20)R ≥ (13/20)√n and (F2) give
(r + 1)/a0 ≤ 19/13 + 1 for n ≥ n0.
(d) Decoder: per stage G·K grid terms. Each term is an exact product (w_i·u) mod G of
O(√n)-bit integers and a table read, O(n) bit operations, i.e. O(n^{3/2}) charged. Per stage,
plus O(K·n^{3/2}) for the scores: ≤ c·n^{3/2}·K·2^{r+λ+7}, with K ≤ c√n. Over ≤ 2n stages:
≤ c·n^{3}·2^{r+λ+7} ≤ c′·n^{9/2}·2^{(19/20)√n}, since r + λ + 7 ≤ (19/20)√n + 1.5λ + 51. Lemma 8 and CRT/Euclid arithmetic: poly(n).
(e) Parameter computation, coin flips (H on |0⟩ and measurement), initialization and disposal
of qubits are proportional to the gates already counted, and gate emission is already
included in (a)–(d).

Now r + a0 + 2λ + 29 ≤ ((19/20)R + 1 + E) + ((13/20)R + 1 + 4) + 2λ + 29 ≤ (8/5)R + 2.5λ + 75.5 (as E ≤ λ/2 + 40.5),
≤ (8/5)√n + 2.5λ + 77.5, and 2^{2.5λ} ≤ 2^{2.5}n^{5/2}. So (c) is ≤ c·n^{4}·2^{(8/5)√n}. The terms (a)
and (d) are of the form poly(n)·2^{(19/20)√n} and are smaller for large n. Hence
T ≤ c·n^{4}·2^{(8/5)√n}, and, as T is bounded by an absolute constant
for n < n0, T = O(n^{4}·2^{(8/5)√n}) for every N.

**Classical space.** Depth-first order keeps at most one stored phase vector per level,
r + 1 in all, each with ≤ 2^S labels of ≤ 4n bits; a merge needs O((L + L′)·n) bits of
tables; the decoder keeps (w_i, b_i, Z_i) for K roots (O(Kn) bits) and fixed tables; label
extraction and parameters need O(n) bits. Since r + 1 ≤ c√n (F2), S_C ≤ c·√n·2^S·n ≤ c′·n^{3/2}·2^{(13/10)√n}
(by (F3)), and S_C = O(n^{3/2}·2^{(13/10)√n}) for every N. Peak counts include inputs, stored labels and
all tables.

**Quantum space.** The stored phase vectors use ≤ (r+1)·S ≤ ((19/20)√n + λ/2 + 45)((13/10)√n + 2.3)
≤ 3n qubits (n ≥ n0; at n0 the product is below 1.9n and the ratio decreases). A merge uses two input registers (≤ 2S qubits, already counted),
a rank register (≤ 2S + 1), a class register (≤ 2S) and O(n) lookup/comparison ancillas.
Label extraction uses one copy (n+1 qubits), one test ancilla and O(n) adder ancillas;
the second register is discarded after extraction. Leaves add ≤ a0 qubits. So
S_Q ≤ c·n.

**Indices.** For B(n) = n^k·2^{a√n} with a > 0 and fixed k, log B(n) = a√n + k log n, so
log log B(n) = (1/2)log n + log a + o(1) and g(B) = 1/2; for B(n) = n, g = 0. The four indices are 1/2, 1/2, 0, 1/2. Only time is
scored; the score is 1/2.

## 10. Small inputs (n < 2^20)

For n < n0 run the exhaustive baseline with n+10 tests per candidate: for t = 0,…,N−1 apply n+10 tests, each on a fresh
copy: controlled subtraction of t modulo N on the second register (controlled by the
first qubit; f_t(y) = (y − t) mod N for y < N, identity for y ≥ N, a permutation built
from O(n) NOT/CNOT/Toffoli gates), then an X measurement of the first qubit; reject t at
the first −, output t if all n+10 outcomes are +; if no t passes output 0. When t = s the first qubit becomes |+⟩ and
the test always passes. When t ≠ s the two branches have distinct second registers, the
first qubit is maximally mixed and passes with probability 1/2, independently on fresh
copies. A wrong t is output only if some earlier wrong candidate passes all n+10 tests; by the
union bound this has probability at most (N−1)2^{−(n+10)} < 2^{−10}, so this branch also
succeeds with probability at least 1 − 2^{−10} > 1 − 2^{−8} for every N and s. Work
O(N n^4), space O(n²), copies ≤ N(n+10). These are finitely many bit lengths, so their
costs are absorbed by the constants c of §9.

## 11. Error tolerance

The analysis assumes that every acquired copy is an independent ideal coset state
(2.1). It establishes fractional error tolerance epsilon(n) = 0 jointly with all four
bounds for the same algorithm. No positive tolerance is claimed; this is not a proof
that positive tolerance is impossible.

## 12. Relation to earlier work

Collimation and sorted re-indexing: Kuperberg, arXiv:1112.3333, §4. The distribution-free
bucket bound (Lemma 2), the never-inspected top bits (Lemmas 6, 9), CRT multipliers and
exact 2-adic parity steps follow the structure described in the public notes of the CS1
submissions on this challenge; all arguments needed here are reproduced above. The
schedule (boosted leaves of ≈ (13/20)√n qubits, one-bit growth to a cap ≈ (13/10)√n, depth
≈ (19/20)√n) is the trade-off point claimed here: T, S_C and Q exponents (8/5, 13/10, 19/20)
in the continuum limit, where the bits removed per path are (819/800)·n > n.
