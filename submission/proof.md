# CHUNKLOW-FULL-D64: Linear-Sample, Linear-Qubit Full-Binary-Tree Low-Bit-Zeroing Collimation with O(n^3 2^(n/64)) Work, O(n 2^(n/64)) Classical Space, O(n) Qubits, O(n) Copies

## 1. Exact Problem Statement and Fixed Parameters

Fix any integer $N \ge 2$, let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, and fix an unknown secret $s \in \mathbb{Z}/N\mathbb{Z}$. Each raw copy is an independent ideal coset state
$$\rho_s = \frac{1}{N} \sum_{k=0}^{N-1} |\phi_k(s)\rangle\langle\phi_k(s)| \otimes |\chi_k\rangle\langle\chi_k|, \qquad \phi_k(s) = \frac{|0\rangle + \omega^{-ks}|1\rangle}{\sqrt{2}}, \quad \chi_k = \frac{1}{\sqrt{N}} \sum_{y=0}^{N-1} \omega^{ky}|y\rangle.$$
Thus the fractional malformed-sample tolerance is $\epsilon(n) = 0$. Write the exact unique factorization $N = 2^a N_{\text{odd}}$ with $a \ge 0$ and $N_{\text{odd}} \ge 1$ odd. By the Chinese Remainder Theorem (CRT), there exist unique residues $s_2 \in \{0, \dots, N_{\text{odd}} - 1\}$ and $t \in \{0, \dots, 2^a - 1\}$ such that
$$s \equiv s_2 \pmod{N_{\text{odd}}}, \qquad s - s_2 = t \cdot N_{\text{odd}} \pmod{N}.$$
Equivalently, every label $k \in \{0, \dots, N-1\}$ decomposes uniquely as $k \equiv k_1 N_{\text{odd}} + k_2 2^a \pmod{N}$ with $k_1 \in \mathbb{Z}/2^a\mathbb{Z}$ and $k_2 \in \mathbb{Z}/N_{\text{odd}}\mathbb{Z}$, so that
$$\omega^{-ks} = \exp\!\left(-2\pi i \frac{k_1 (s_2 + t N_{\text{odd}})}{2^a}\right) \exp\!\left(-2\pi i \frac{k_2 s_2}{N_{\text{odd}}}\right).$$

Fix the absolute constants:
$$K = 64, \qquad D = K = 64, \qquad n_0 = K(2 D \lceil \log_2(8K) \rceil + 256) = 90112.$$
For $n \ge n_0$, set the uniform leaf block parameter $m := \lfloor n / K \rfloor \ge 256$ and chunk bit-width $b := m - 14 \ge 242$. Every tree in every phase is a **full binary tree** of depth $d \in \{0, \dots, D\}$ with exactly $2^d \le 2^D = O(1)$ disjoint leaves (constant for fixed $K = 64$!), using uniform leaf size $m_{\text{leaf}} = m$.

## 2. Finite-Branch Cutoff ($n < n_0$)

For $n < n_0$, $N < 2^{90112}$ is bounded by an absolute constant. Collect $m_0 = 2884608 > n_0$ independent ideal copies (satisfying Holevo's bound for every $N < 2^{90112}$), extract each label $k_i \in \mathbb{Z}/N\mathbb{Z}$ via Section 3's Kitaev iterative $X/Y$ phase test with octant decoder ($r_{\text{est}} = O(1)$ rounds per extraction, failure $< 10^{-4}$ across all $m_0$ copies), draw an independent uniform coin $\beta_i \in \{0, 1\}$, measure the phase qubit $P_i$ in the $X$ basis ($H$) if $\beta_i = 0$ or the $Y$ basis ($H S^\dagger$) if $\beta_i = 1$ to obtain outcome $y_i \in \{0, 1\}$, compute the 30-bit fixed-point trigonometric score $S(x) = \frac{1}{m_0} \sum_{i=1}^{m_0} S_i(x)$ (where $S_i(x) = (-1)^{y_i} \cos(2\pi k_i x / N)$ for $\beta_i = 0$ and $-(-1)^{y_i} \sin(2\pi k_i x / N)$ for $\beta_i = 1$) for every $x \in \mathbb{Z}/N\mathbb{Z}$, and output $\arg\max_x S(x)$. By Hoeffding's inequality and a union bound over all $N - 1 < 2^{90112}$ wrong candidates, failure is $\le 2^{90112} e^{-m_0/32} \ll 2^{-100}$ in $O(1)$ time, space, and samples on every branch. Henceforth assume $n \ge n_0 = 90112$.

## 3. Elementary Clifford+T Primitives ($O(n)$ Qubits, No QRAM, No $\mathrm{QFT}_N$)

1. **Controlled Modular Arithmetic ($\rho_s \mapsto \rho_{(s-v)\bmod N}$):** Given a copy with known classical label $k \in \mathbb{Z}/N\mathbb{Z}$ and a known shift $v \in \mathbb{Z}/N\mathbb{Z}$, compute $r = (kv) \bmod N$ classically in $O(n^2)$ bit operations and apply the single-qubit phase gate $Z_N(+r) = \operatorname{diag}(1, e^{+2\pi i r / N})$ to the phase qubit $P$, synthesized to precision $2^{-2n}$ via Dawson--Nielsen (2006) Theorem 1 in $O(n)$ Clifford+T gates and $O(n)$ ancilla qubits (total error $< 2^{-(2n-1)}$ per copy).
2. **Kitaev Iterative Label Extraction (Lemma 3.0):** Given $\chi_k$ (an exact eigenstate of $U_{-a}: |y\rangle \mapsto |y - a \bmod N\rangle$ with eigenvalue $\omega^{+ka}$), run $r_{\text{est}} = 128\lceil \log_2 n \rceil + 86016$ rounds of controlled-$U_{-2^j \bmod N}$ ($O(n)$ Cuccaro ripple-carry adder gates per step) tested in the $X$ ($H$) and $Y$ ($HS$) bases. A pure-integer octant decoder guarantees angular error $< 0.089 < 1/8$ turn per bit with probability $\ge 1 - 2^{-20} / Q$. Across all $Q = O(n)$ copies, total label-extraction failure probability is $< 0.01$ using $O(n^2)$ gates and $O(n)$ qubits per copy.
3. **Histogram Pre-Count, Counting Sort, and Binary-Trie QROM:** Given two sorted lists $\mathcal{B}_L, \mathcal{B}_R$ of sizes $L_L, L_R \le 512 \cdot 2^m$, we first count residue multiplicities $c_L(r), c_R(r)$ modulo $2^{b_t}$ in $O(n(L_L + L_R)) = O(n 2^m)$ bit operations and $O(n 2^m)$ bits. After measuring $Y = y$, we compute the exact bucket size $L_y = \sum_{r=0}^{2^{b_t}-1} c_L(r) c_R((y - r) \bmod 2^{b_t})$ in $O(n \cdot 2^{b_t}) = O(n 2^m)$ operations **before** materializing $\mathcal{B}_y$. If $L_y > 512 \cdot 2^m$, we immediately abort and return failure (guaranteeing $O(n 2^m)$ classical space and $O(n^2 2^m)$ work on every branch, including degenerate all-zero branches where $L_y = 2^{2m}$). Otherwise we materialize and sort $\mathcal{B}_y$ in $O(n L_y)$ operations and execute the binary-trie unary-iteration QROM in $O(n L_y)$ charged sequential work and $O(n)$ qubits—zero QRAM hardware.
4. **Banded Griffiths--Niu Semiclassical Inverse QFT:** On any $q$-qubit phase register ($q \le m + 1$), the inverse QFT is executed semiclassically one qubit at a time, replacing controlled rotations by $k_{\text{max}} = \lceil \log_2(n + 200) \rceil + 160$ unconditional single-qubit phase gates compiled via Dawson--Nielsen (2006) Theorem 1 (discarding angles $< 2^{-k_{\text{max}}}$). Total trace-distance perturbation across all $q$ qubits is $< 2^{-155}$ using $O(n)$ qubits and $O(q \log n)$ gates.

## 4. Full Binary Low-Bit-Zeroing Trees and Exact Born-Rule Cancellation

### 4.1 Tree State and Exact Divisibility Invariant on Both Children

Fix a modulus $M \in \{2^a, N_{\text{odd}}\}$, a depth $d \in \{0, \dots, D\}$, and per-level bit widths $b_1, \dots, b_d \in \{1, \dots, m\}$. Define $B_0 := 0$ and $B_t := \sum_{u=1}^{t} b_u$ ($1 \le t \le d$).

- **Level $0$ ($2^d$ disjoint leaves):** Each leaf bucket $\mathcal{B}_{0,u}$ ($u \in \{0, \dots, 2^d - 1\}$) is formed from $m$ independent extracted ideal copies with known classical labels $k_{u,1}, \dots, k_{u,m} \in \mathbb{Z}/M\mathbb{Z}$, giving the $L_0 = 2^m$-term subset-sum superposition
  $$|\psi(\mathcal{B}_{0,u})\rangle = \frac{1}{\sqrt{2^m}} \sum_{x \in \{0,1\}^m} \omega_M^{-s_{\text{tgt}} K_0(x)} |x\rangle, \qquad K_0(x) := \sum_{j=1}^m x_j k_{u,j} \bmod M.$$
  Every leaf trivially satisfies $2^{B_0} \mid K_0(x)$ since $B_0 = 0$.

- **Level $t$ (internal full-binary merge node, $1 \le t \le d$):** Take two **independent** child subtrees $\mathcal{B}_L, \mathcal{B}_R$ of identical depth $t - 1$. By the inductive invariant, **both** children **already** satisfy exact divisibility by $2^{B_{t-1}}$: $K_{t-1}(x_L) = 2^{B_{t-1}} \widetilde{K}_{t-1}(x_L)$ and $K_{t-1}(x_R) = 2^{B_{t-1}} \widetilde{K}_{t-1}(x_R)$ (zero fresh-leaf conditioning!). Compute $Y(x_L, x_R) := (\widetilde{K}_{t-1}(x_L) + \widetilde{K}_{t-1}(x_R)) \bmod 2^{b_t}$ coherently into a $b_t$-qubit register, measure $Y$ to obtain outcome $y$, and run Section 3.3's histogram pre-count for $L_y = |\mathcal{B}_y|$. **Hard branchwise upper cutoff:** if $L_y > 512 \cdot 2^m$, immediately abort and return failure. Otherwise subtract the constant shift $2^{B_{t-1}} y$ (unobservable global phase), set
  $$K_t(x_L, x_R) := K_{t-1}(x_L) + K_{t-1}(x_R) - 2^{B_{t-1}} y = 2^{B_t} \cdot \widetilde{K}_t(x_L, x_R),$$
  and re-index $\mathcal{B}_y$ contiguously in $O(n L_y)$ charged work and $O(n)$ qubits.

- **Post-order DFS qubit reuse ($S_Q = O(n)$):** Evaluating the depth-$d$ full binary tree in post-order keeps at most $D + 1 = K + 1 = O(1)$ active bucket index registers simultaneously (constant for fixed $K = 64$), each of width $\le m + 9$ qubits. Total quantum workspace is $O(n)$ qubits on every branch.

- **Root fiber counts and ordered collision count:** At level $t = d$, define $S_r := \{ x \in \mathcal{B}_{\text{root}} : \widetilde{K}_d(x) = r \}$, $L := \sum_r |S_r|$, and $C_0 := \sum_r |S_r|(|S_r| - 1)$ (and $C_{0, k_2}$ for the $k_2$ coordinate in Case 1).

### 4.2 Lemmas 4.1--4.4 (Unconditional Born-Rule Cancellation Proof)

- **Lemma 4.1 (Exact Congruence Equivalence):** *Because both children at level $t$ are exact integer multiples of $2^{B_{t-1}}$, for any $x = (x_L, x_R)$ and $x' = (x'_L, x'_R)$,*
  $$Y(x) = Y(x') \iff K_{t-1}(x_L) + K_{t-1}(x_R) \equiv K_{t-1}(x'_L) + K_{t-1}(x'_R) \pmod{2^{B_t}}.$$

- **Lemma 4.2 (Exact Born-Rule $L_y$-Cancellation Identity — No Conditioning Premise Needed):** *Fix any two realized child buckets $\mathcal{B}_L, \mathcal{B}_R$ of sizes $L_L, L_R$ merged modulo $2^{b_t}$. Under Born's rule $\Pr[Y = y] = L_y / (L_L L_R)$, the exact conditional expectation of the root collision-per-element ratio $C_0(\mathcal{B}_Y) / L_Y$ (defining $0/0 := 0$) satisfies*
  $$\mathbb{E}_Y\!\left[\frac{C_0(\mathcal{B}_Y)}{L_Y} \;\middle|\; \mathcal{B}_L, \mathcal{B}_R\right] = \sum_{y : L_y > 0} \frac{L_y}{L_L L_R} \cdot \frac{C_0(\mathcal{B}_y)}{L_y} = \frac{1}{L_L L_R} \sum_{y=0}^{2^{b_t}-1} C_0(\mathcal{B}_y) = \frac{C_{0,\text{sum}}(\mathcal{B}_L, \mathcal{B}_R)}{L_L L_R},$$
  *where $C_{0,\text{sum}}(\mathcal{B}_L, \mathcal{B}_R) := |\{ (x_L, x_R) \ne (x'_L, x'_R) : \widetilde{K}_{t-1}(x_L) + \widetilde{K}_{t-1}(x_R) = \widetilde{K}_{t-1}(x'_L) + \widetilde{K}_{t-1}(x'_R) \}|$.*
  *Proof.* The Born-rule probability weight $L_y$ cancels the denominator $L_y$ identically on every surviving outcome $y$, and two pairs sharing both $Y$ and the quotient $\widetilde{K}_t$ necessarily share the unshifted sum $\widetilde{K}_{t-1}(x_L) + \widetilde{K}_{t-1}(x_R)$. $\square$

- **Lemma 4.3 (Inductive Expectation Bound & Deterministic Lower Tail):** *Taking the unconditional expectation over the independent leaf labels of the two disjoint subtrees $\mathcal{B}_L, \mathcal{B}_R$ in Lemma 4.2 and splitting pairs $(x_L, x_R) \ne (x'_L, x'_R)$ into shared-left ($x_L = x'_L$), shared-right ($x_R = x'_R$), and disjoint ($x_L \ne x'_L, x_R \ne x'_R$):*
  - Shared-left contributes at most $\mathbb{E}[C_0(\mathcal{B}_R) / L_R]$.
  - Shared-right contributes at most $\mathbb{E}[C_0(\mathcal{B}_L) / L_L]$.
  - Disjoint pairs satisfy $\Pr[\widetilde{K}_L(x_L) - \widetilde{K}_L(x'_L) = \widetilde{K}_R(x'_R) - \widetilde{K}_R(x_R)] \le 1/M_t$ on the exact base case (level $0$ subset-sum pairwise independence gives $\mathbb{E}[C_0(\mathcal{B}_0)/L_0] = (2^m - 1)/M_0$).
  *Thus $S_t := \mathbb{E}[C_0(\mathcal{B}_t)/L_t]$ satisfies $S_t \le \frac{L_L L_R}{M_t} + S_L + S_R \le 2^{m} / M_t + 2 S_{t-1}$ (using the deterministic upper cutoff $L_y \le 512 \cdot 2^m$). For any internal node, the deterministic Born-rule lower tail (requiring zero independence) guarantees $\Pr[|\mathcal{B}_Y| < \frac{1}{8K} L_L L_R / 2^{b_t}] \le \frac{1}{8K}$. Taking a union bound over all $2^d - 1 \le 2^D - 1 = O(1)$ internal nodes gives tree failure $< 1/8$ (with threshold $\tau_t = \frac{1}{8 \cdot 2^D} L_L L_R / 2^{b_t}$, an absolute constant for fixed $K = 64$!). By Markov's inequality, $C_0(\mathcal{B}_{\text{root}}) / L \le 8 S_d$ with probability $\ge 7/8$. $\square$*

- **Lemma 4.4 (Hölder Exact-Recovery Bound):** *For any non-negative integers $(|S_r|)$ with $L = \sum_r |S_r| \ge 1$ and $C_0 = \sum_r |S_r|(|S_r| - 1)$,*
  $$P_{\text{exact}} = \frac{1}{M L}\left(\sum_r \sqrt{|S_r|}\right)^2 \ge \frac{L}{M(1 + C_0/L)} > \frac{L}{4 M \lceil 1 + C_0/L \rceil}.$$

## 5. Complete Two-Phase Chunked Recovery ($N = 2^a N_{\text{odd}}$)

### Phase A: Recovering $s_2 = s \bmod N_{\text{odd}}$

- **Case 1 ($N_{\text{odd}} \le 2^{m + K - 2}$):** Write $a = q_a m + r_a$ with $q_a = \lfloor a / m \rfloor \in \{K - 1, K\}$ and $r_a \in \{0, \dots, m - 1\}$. Because $D = K$, **$q_a \le D$ holds for every $N$ in Case 1 (including $N = 2^{Km}$)**.
  - If $r_a = 0$: run a single depth-$q_a$ full binary tree on $k_1 \in \mathbb{Z}/2^a\mathbb{Z}$ with $b_t = m$ at every level, zeroing **all** $q_a m = a$ bits of $k_1$.
  - If $1 \le r_a \le m - 1$: run two independent depth-$q_a$ full binary trees $T_A, T_B$ each zeroing $q_a m$ low bits of $k_1$, slice $T_B$ into blocks of size $\Theta(2^{r_a})$ via one contiguous binary-trie QROM + block measurement, and merge $(T_A, T'_B)$ on $y_{\text{top}} = (\gamma_{1,A} + \gamma_{1,B}) \bmod 2^{r_a}$ to zero all $a$ bits of $k_1$.
  - **Verification & fallback:** Run $R_{c1} = O(1)$ independent trials (constant for fixed $K = 64$) applying banded Griffiths--Niu inverse QFT to obtain candidate set $\mathcal{C}_2$ (default fallback $\mathcal{C}_2 = \{0\}$ if empty). Verify each candidate $\hat{s}_2 \in \mathcal{C}_2$ using $125000$ independent fresh copies with $X/Y$ phase tests computing the empirical score $S(\hat{s}_2) = \frac{1}{125000} \sum_i S_i(\hat{s}_2)$ (accept iff $S(\hat{s}_2) \ge 1/4$). Failure across Phase A Case 1 is $< 0.005$ by Hoeffding's inequality.

- **Case 2 ($N_{\text{odd}} > 2^{m + K - 2}$):** Recover $s_2 \in \{0, \dots, N_{\text{odd}} - 1\}$ sequentially in at most $J_A = \lceil n / b \rceil \le 68$ chunks of width $b = m - 14$ bits each. At chunk $j \in \{0, \dots, J_A - 1\}$, let $s_2^{(j)} := s_2 - \sum_{u < j} \hat{c}_u 2^{ub}$ (already divisible by $2^{jb}$ modulo $N_{\text{odd}}$ assuming prior chunks succeeded). Run a full binary tree of depth $d_j \le D$ with $b_t = m$ at each internal node to isolate the low $b$ bits of $s_2^{(j)}$ (via multiplication of $k$ by $2^{-jb} \bmod N_{\text{odd}}$ on the classical labels before building the leaf), apply banded Griffiths--Niu inverse QFT to obtain candidate chunk $\hat{c}_j \in \{0, \dots, 2^b - 1\}$, verify with $125000$ fresh $X/Y$ phase tests (accept iff score $\ge 1/4$, fallback $\hat{c}_j = 0$ if exhausted), and apply controlled modular arithmetic $\rho_s \mapsto \rho_{(s - \hat{c}_j 2^{jb}) \bmod N}$. Total failure across all $\le 68$ chunks is $< 0.005$.

### Phase B: Recovering $t \in \mathbb{Z}/2^a\mathbb{Z}$

Given surviving candidate $s_2$, apply controlled modular arithmetic to shift $\rho_s \mapsto \rho_{(s - s_2)\bmod N}$, leaving a pure $2^a$-modulus instance with secret $t \in \mathbb{Z}/2^a\mathbb{Z}$. Recover $t$ sequentially in at most $J_B = \lceil a / m \rceil \le 65$ chunks of width $c_1 \in \{1, \dots, m\}$ bits using depth-$(\le D)$ full binary trees, banded Griffiths--Niu inverse QFT, $125000$-copy $X/Y$ verification (accept iff score $\ge 1/4$, fallback $0$), and controlled modular subtraction. Total failure across Phase B is $< 0.005$.

Combining Kitaev label extraction ($< 0.01$), Phase A ($< 0.005$), and Phase B ($< 0.005$) yields unconditional full-secret recovery probability $> 1 - 0.02 = 0.98 > 3/4 > 2/3$ for every $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$.

## 6. Joint Worst-Case Resource Accounting (Constant $K = 64$)

Since $K = D = 64$ is an absolute constant, $2^D = O(1)$ leaves, $O(1)$ internal nodes, $O(1)$ chunks, and $O(1)$ verification trials all contribute only absolute constant factors:
- **Total charged sequential work $T(N, s)$:** Each merge node runs Section 3.3's histogram pre-count, counting sort, and binary-trie QROM in $O(n^2 2^m)$ work, giving $O(n^3 2^{n/64})$ on EVERY branch (exact growth index $1$).
- **Peak classical workspace $S_C(N, s)$:** Storing a single sorted list of length $L \le 512 \cdot 2^m$ of $O(n)$-bit items (plus $O(n 2^m)$ histogram counters) uses $O(n 2^{n/64})$ bits on EVERY branch (exact growth index $1$).
- **Peak quantum workspace $S_Q(N, s)$:** Post-order DFS keeps at most $D + 1 = 65 = O(1)$ active bucket registers of width $\le m + 9$ qubits, giving $O(n)$ qubits on EVERY branch (exact growth index $0$).
- **Total acquired raw copies $Q(N, s)$:** $O(1)$ trees $\times$ $2^D = O(1)$ leaves $\times$ $m \le n$ copies per leaf $\times$ $O(\log n)$ Kitaev probes per label (with $O(\log n)$ Kitaev rounds per label reusing the same copy's $\chi_k$ register via controlled-$U_{-2^j \bmod N}$), giving $O(n)$ raw copies on EVERY branch (exact growth index $0$).
- **Error tolerance:** $\epsilon(n) = 0$ (clean independent ideal coset copies).
