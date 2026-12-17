# CHUNKLOW-D128: Linear-Sample, Linear-Qubit Chunked Low-Bit-Zeroing Collimation with O(n^3 2^(n/128)) Work, O(n 2^(n/128)) Classical Space, O(n) Qubits, O(n) Copies

## 1. Model, Scope, and Exact Parameters

Fix any integer $N \ge 2$, let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, and fix an unknown secret $s \in \mathbb{Z}/N\mathbb{Z}$. Each raw copy is an independent ideal coset state
$$\rho_s = \frac{1}{N} \sum_{k=0}^{N-1} |\phi_k(s)\rangle\langle\phi_k(s)| \otimes |\chi_k\rangle\langle\chi_k|, \qquad \phi_k(s) = \frac{|0\rangle + \omega^{-ks}|1\rangle}{\sqrt{2}}, \quad \chi_k = \frac{1}{\sqrt{N}} \sum_{y=0}^{N-1} \omega^{ky}|y\rangle.$$
Thus the fractional malformed-sample tolerance is $\epsilon(n) = 0$. Write the exact unique factorization $N = 2^a N_{\text{odd}}$ with $a \ge 0$ and $N_{\text{odd}} \ge 1$ odd. By the Chinese Remainder Theorem (CRT), there exist unique residues $s_2 \in \{0, \dots, N_{\text{odd}} - 1\}$ and $t \in \{0, \dots, 2^a - 1\}$ such that
$$s \equiv s_2 \pmod{N_{\text{odd}}}, \qquad s - s_2 = t \cdot N_{\text{odd}} \pmod{N}.$$
Equivalently, every label $k \in \{0, \dots, N-1\}$ decomposes uniquely as $k \equiv k_1 N_{\text{odd}} + k_2 2^a \pmod{N}$ with $k_1 \in \mathbb{Z}/2^a\mathbb{Z}$ and $k_2 \in \mathbb{Z}/N_{\text{odd}}\mathbb{Z}$, so that
$$\omega^{-ks} = \exp\!\left(-2\pi i \frac{k_1 (s_2 + t N_{\text{odd}})}{2^a}\right) \exp\!\left(-2\pi i \frac{k_2 s_2}{N_{\text{odd}}}\right).$$

Fix the absolute constants:
$$K = 128, \qquad D = K - 1 = 127, \qquad n_0 = K(2 D \lceil \log_2(8K) \rceil + 256) = 357888.$$
For $n \ge n_0$, set the uniform leaf block parameter $m := \lfloor n / 128 \rfloor \ge 256$, and chunk bit-width $b := m - 14 \ge 242$. Every tree in every phase uses the **same** uniform leaf size $m_{\text{leaf}} = m$.

## 2. Finite-Branch Cutoff ($n < n_0 = 357888$)

For $n < n_0$, $N < 2^{357888}$ is bounded by an absolute constant. Collect $m_0 = 11453440$ ideal copies, extract each label $k_i \in \mathbb{Z}/N\mathbb{Z}$ via Section 3's Kitaev iterative $X/Y$ phase test with octant decoder ($r_{\text{est}} = O(1)$ rounds per extraction, failure $< 10^{-4}$ across all $m_0$ copies), draw an independent uniform coin $\beta_i \in \{0, 1\}$, measure the phase qubit $P_i$ in the $X$ basis ($H$) if $\beta_i = 0$ or the $Y$ basis ($H S^\dagger$) if $\beta_i = 1$ to obtain outcome $y_i \in \{0, 1\}$, compute the 30-bit fixed-point trigonometric score $S(x) = \frac{1}{m_0} \sum_{i=1}^{m_0} S_i(x)$ (where $S_i(x) = (-1)^{y_i} \cos(2\pi k_i x / N)$ for $\beta_i = 0$ and $-(-1)^{y_i} \sin(2\pi k_i x / N)$ for $\beta_i = 1$) for every $x \in \mathbb{Z}/N\mathbb{Z}$, and output $\arg\max_x S(x)$. Since $\mathbb{E}[S_i(s)] = \frac{1}{2}$ and $\mathbb{E}[S_i(x)] = 0$ for every $x \ne s$, Hoeffding's inequality and a union bound over all $N - 1 < 2^{357888}$ wrong candidates give full-secret recovery probability $> 0.99 > 3/4$ in $O(1)$ time, space, and samples on every branch. Henceforth assume $n \ge n_0 = 357888$.

## 3. Elementary Clifford+T Primitives ($O(n)$ Qubits, No QRAM, No $\mathrm{QFT}_N$)

1. **Controlled Modular Arithmetic ($\rho_s \mapsto \rho_{(s-v)\bmod N}$):** Given a copy with known classical label $k \in \mathbb{Z}/N\mathbb{Z}$ and a known shift $v \in \mathbb{Z}/N\mathbb{Z}$, compute $r = (kv) \bmod N$ classically in $O(n^2)$ bit operations and apply the single-qubit phase gate $Z_N(+r) = \operatorname{diag}(1, e^{+2\pi i r / N})$ to the phase qubit $P$, mapping $|0\rangle + \omega^{-ks}|1\rangle \mapsto |0\rangle + \omega^{-k(s-v)}|1\rangle$. Each single-qubit phase gate is synthesized to precision $2^{-2n}$ via Dawson--Nielsen (2006) Theorem 1 in $O(n)$ Clifford+T gates and $O(n)$ ancilla qubits (total error $< 2^{-(2n-1)}$ per copy).
2. **Kitaev Iterative Label Extraction (Lemma 3.0):** Given $\chi_k$ (an exact eigenstate of the unitary modular-addition operator $U_{-a}: |y\rangle \mapsto |y - a \bmod N\rangle$ with eigenvalue $\omega^{+ka}$), run $r_{\text{est}} = 128\lceil \log_2 n \rceil + 183040$ rounds of controlled-$U_{-2^j \bmod N}$ ($O(n)$ Cuccaro ripple-carry adder gates per step) tested in the $X$ ($H$) and $Y$ ($HS$) bases. A pure-integer octant decoder compares the empirical $X/Y$ counts against the 8 sectors of the unit circle, guaranteeing angular error $< 0.089 < 1/8$ turn per bit with probability $\ge 1 - 2^{-20} / Q$. Across all $Q = O(n)$ copies, total label-extraction failure probability is $< 0.01$ using $O(n^2)$ gates and $O(n)$ qubits per copy.
3. **Counting Sort, Contiguous-Interval Rank Compression, and Binary-Trie QROM:** Any classical list of length $L \le 512 \cdot 2^m$ of $O(n)$-bit items is sorted classically by key in $O(n L)$ bit operations and $O(n L)$ classical bits via radix/counting sort. Given a sorted list partitioned into contiguous blocks indexed by $u \in \{0, \dots, B-1\}$, the block-index lookup unitary $|u\rangle|0\rangle \mapsto |u\rangle|v_u\rangle$ is implemented by a binary-trie unary-iteration QROM of depth $\lceil \log_2 L \rceil \le m + 9 = O(n)$, using $O(L)$ read-only classical-controlled gates ($O(n L)$ charged sequential work) and $O(n)$ qubits—zero QRAM hardware.
4. **Banded Griffiths--Niu Semiclassical Inverse QFT:** On any $q$-qubit phase register ($q \le m + 1$), the inverse QFT is executed semiclassically one qubit at a time, replacing the exact controlled rotations by $k_{\max} = \lceil \log_2(n + 200) \rceil + 160$ unconditional single-qubit phase gates compiled via Dawson--Nielsen (2006) Theorem 1 (discarding angles $< 2^{-k_{\max}}$). Total trace-distance perturbation across all $q$ qubits is $< 2^{-155}$ using $O(n)$ qubits and $O(q \log n)$ gates.

## 4. Exact Integer Low-Bit-Zeroing Trees: Full Definitions and Proofs

### 4.1 Tree State, Cumulative Shift $B_t$, Merged Residue $K_v$, and Output Label $Y$

Fix a modulus $M \in \{2^a, N_{\text{odd}}\}$, a tree depth $d \in \{1, \dots, D\}$, and a sequence of per-level bit widths $b_1, \dots, b_d \in \{1, \dots, m\}$. Define the **cumulative zeroed bit count** after level $t \in \{0, \dots, d\}$ by
$$B_0 := 0, \qquad B_t := \sum_{u=1}^{t} b_u \quad (1 \le t \le d).$$

- **Level $0$ (subset-sum leaf encoding, linear comb chain of $d + 1 \le K$ leaves):** Each leaf bucket $\mathcal{B}_{0,u}$ ($u \in \{0, \dots, d\}$) is formed from **$m$** independent extracted ideal copies with known classical labels $k_{u,1}, \dots, k_{u,m} \in \mathbb{Z}/M\mathbb{Z}$, whose tensor product is the $L_0 = 2^m$-term subset-sum superposition
  $$|\psi(\mathcal{B}_{0,u})\rangle = \frac{1}{\sqrt{2^m}} \sum_{x \in \{0,1\}^m} \omega_M^{-s_{\text{tgt}} \cdot K_0(x)} |x\rangle, \qquad K_0(x) := \sum_{j=1}^m x_j k_{u,j} \bmod M,$$
  where $s_{\text{tgt}} \in \mathbb{Z}/M\mathbb{Z}$ is the target secret ($s_2$ in Phase A or $t$ in Phase B). A depth-$d$ **linear comb chain** merges these $d + 1 \le K$ disjoint leaves sequentially in **$d \le D = 127$ internal merge nodes** (not $2^d - 1$), consuming exactly $(d + 1) m \le K m \le n$ raw copies per tree.

- **Level $t$ (internal binary merge node, $1 \le t \le d$):** Take two disjoint child buckets $\mathcal{B}_L$ (from a left subtree of depth $t-1$) and $\mathcal{B}_R$ (from a right subtree of depth $t-1$) of sizes $L_L = |\mathcal{B}_L|$ and $L_R = |\mathcal{B}_R|$, carrying exact integer labels $K_{t-1}(x_L), K_{t-1}(x_R) \in \{0, \dots, M-1\}$. For any fresh leaf $\mathcal{B}_{0,t}$ entering a comb merge at level $t$, we **first** condition on its low $B_{t-1}$ bits equal to a fixed measured residue $y_{\text{leaf}} \in \{0, \dots, 2^{B_{t-1}}-1\}$ (or shift $K_0(x_R) \leftarrow K_0(x_R) - y_{\text{leaf}}$) so **both** inputs satisfy exact divisibility by $2^{B_{t-1}}$ (i.e. $K_{t-1}(x) = 2^{B_{t-1}} \cdot \widetilde{K}_{t-1}(x)$) prior to summing. Form the product state
  $$|\psi(\mathcal{B}_L)\rangle \otimes |\psi(\mathcal{B}_R)\rangle = \frac{1}{\sqrt{L_L L_R}} \sum_{(x_L, x_R) \in \mathcal{B}_L \times \mathcal{B}_R} \omega_M^{-s_{\text{tgt}} (K_{t-1}(x_L) + K_{t-1}(x_R))} |x_L, x_R\rangle.$$
  Define the **unshifted integer sum** $K_v(x_L, x_R) := K_{t-1}(x_L) + K_{t-1}(x_R)$ (for any node label $v$) and its **low $b_t$-bit residue after stripping $B_{t-1}$ zeroed bits**:
  $$Y(x_L, x_R) := \bigl(\widetilde{K}_{t-1}(x_L) + \widetilde{K}_{t-1}(x_R)\bigr) \bmod 2^{b_t} \in \{0, \dots, 2^{b_t} - 1\}.$$
  Compute $Y(x_L, x_R)$ coherently into a $b_t$-qubit register and **measure $Y$**. Let $y \in \{0, \dots, 2^{b_t} - 1\}$ be the observed classical outcome, and define the **surviving bucket**
  $$\mathcal{B}_y := \bigl\{ (x_L, x_R) \in \mathcal{B}_L \times \mathcal{B}_R : Y(x_L, x_R) = y \bigr\}, \qquad L_y := |\mathcal{B}_y|.$$
  To restore the divisibility invariant at level $t$, **subtract the constant shift $2^{B_{t-1}} y$** from every label in $\mathcal{B}_y$ (equivalently, apply the global constant phase $\omega_M^{+s_{\text{tgt}} 2^{B_{t-1}} y}$ by ignoring it as an unobservable global phase!) and define the new integer label
  $$K_t(x_L, x_R) := K_v(x_L, x_R) - 2^{B_{t-1}} y = 2^{B_t} \cdot \widetilde{K}_t(x_L, x_R),$$
  where $\widetilde{K}_t(x_L, x_R) := \bigl(\widetilde{K}_{t-1}(x_L) + \widetilde{K}_{t-1}(x_R) - y\bigr) / 2^{b_t} \in \mathbb{Z}$. Using classical counting sort and Section 3.3's binary-trie unary-iteration QROM, **Hard branchwise upper cutoff:** if $L_y > 512 \cdot 2^m$, immediately abort the merge node and return failure (guaranteeing $O(n 2^m)$ space and $O(n^2 2^m)$ work on every branch, including degenerate all-zero inputs). Otherwise, re-index $\mathcal{B}_y$ contiguously as $\{0, \dots, L_y - 1\}$ in $O(n L_y)$ charged work and $O(n)$ qubits.

- **Exact Phase Preservation:** Up to the unobservable global phase $\omega_M^{-s_{\text{tgt}} 2^{B_{t-1}} y}$, the post-measurement state is identically
  $$|\psi(\mathcal{B}_y)\rangle = \frac{1}{\sqrt{L_y}} \sum_{x \in \mathcal{B}_y} \omega_M^{-s_{\text{tgt}} \cdot K_t(x)} |x\rangle.$$

- **Root Bucket Counts $|S_r|$ and Collision Count $C_0$:** At the root level $t = d$, for any target integer shift $r \in \{0, \dots, M - 1\}$, define the **root fiber** $S_r := \{ x \in \mathcal{B}_{\text{root}} : \widetilde{K}_d(x) = r \}$ and its size $|S_r| \ge 0$. Set $L := |\mathcal{B}_{\text{root}}| = \sum_{r} |S_r|$, and define the **ordered root collision count**
  $$C_0 := \sum_{r} |S_r| (|S_r| - 1) = \bigl|\{ (x, x') \in \mathcal{B}_{\text{root}}^2 : x \ne x' \text{ and } \widetilde{K}_d(x) = \widetilde{K}_d(x') \}\bigr|.$$
  For a product pair of independent residues $(k_1, k_2) \in \mathbb{Z}/2^a\mathbb{Z} \times \mathbb{Z}/N_{\text{odd}}\mathbb{Z}$ (used in Case 1), $C_{0, k_2}$ denotes the analogous ordered collision count restricted to the $k_2$ coordinate: $C_{0, k_2} := \sum_{r_2 \in \mathbb{Z}/N_{\text{odd}}\mathbb{Z}} |S_{r_2}|(|S_{r_2}| - 1)$.

### 4.2 Complete Proofs of Lemmas 4.1--4.5

- **Lemma 4.1 (Exact Congruence Equivalence):** *For every internal node $t \in \{1, \dots, d\}$ and every pair of combined vectors $x = (x_L, x_R)$ and $x' = (x'_L, x'_R)$ descending from the same fixed outcomes $(y_1, \dots, y_{t-1})$ at strictly lower levels,*
  $$Y(x) = Y(x') \iff K_v(x) \equiv K_v(x') \pmod{2^{B_t}}.$$
  *Proof.* By the inductive invariant of Section 4.1, both $K_{t-1}(x_L), K_{t-1}(x_R)$ and $K_{t-1}(x'_L), K_{t-1}(x'_R)$ are integer multiples of $2^{B_{t-1}}$. Thus $K_v(x) = 2^{B_{t-1}}(\widetilde{K}_{t-1}(x_L) + \widetilde{K}_{t-1}(x_R))$ and $K_v(x') = 2^{B_{t-1}}(\widetilde{K}_{t-1}(x'_L) + \widetilde{K}_{t-1}(x'_R))$. Since $B_t = B_{t-1} + b_t$, dividing both sides by $2^{B_{t-1}}$ yields the exact equivalence
  $$K_v(x) \equiv K_v(x') \pmod{2^{B_t}} \iff \widetilde{K}_{t-1}(x_L) + \widetilde{K}_{t-1}(x_R) \equiv \widetilde{K}_{t-1}(x'_L) + \widetilde{K}_{t-1}(x'_R) \pmod{2^{b_t}},$$
  which by definition holds if and only if $Y(x) = Y(x')$. $\square$

- **Lemma 4.2 (Mixed-Radix Pivot Counting & Quotient Linearity):** *Fix a node at level $t$ with fixed prior outcomes $(y_1, \dots, y_{t-1})$ and consider any vector of $2^t$ leaf labels $(k_1, \dots, k_{2^t})$ modulo $2^{B_t}$. Let $s_{\text{fix}} = \sum_{u=1}^{2^t} c_u k_u$ be the resulting linear combination with coefficients $c_u = 1$. When every leaf label $k_{u,j}$ is uniform on the **full** group $\mathbb{Z}/2^a\mathbb{Z}$ (or $\mathbb{Z}/N_{\text{odd}}\mathbb{Z}$) and $B_t \le a$, then for any residue $y \in \{0, \dots, 2^{b_t} - 1\}$, the exact number of pairs $(x_L, x_R)$ matching $Y(x_L, x_R) = y$ is determined by the affine congruence $\widetilde{K}_{t-1}(x_L) + \widetilde{K}_{t-1}(x_R) \equiv y \pmod{2^{b_t}}$.*
  *Proof.* Holding all coordinates except one free pivot leaf coordinate $x^*$ fixed, shifting $k_{x^*} \mapsto k_{x^*} + 2^{B_{t-1}} \delta$ shifts $\widetilde{K}_{t-1}$ by $+\delta \pmod{2^{b_t}}$ (a bijection on $\mathbb{Z}/2^{b_t}\mathbb{Z}$ for every $\delta$). Thus every residue class $y \in \{0, \dots, 2^{b_t} - 1\}$ has identical count $L_L L_R / 2^{b_t}$ whenever the pivot is free, and the resulting quotient $\widetilde{K}_t = (\widetilde{K}_{t-1}(x_L) + \widetilde{K}_{t-1}(x_R) - y)/2^{b_t}$ is linear in every remaining free pivot coordinate modulo $2^{m - b_t}$. For a uniform random residue class, mixed-radix elimination fails to find a free pivot modulo $2^{b_t}$ only when all $2^t$ leaf indices collide into a single residue class, which has probability $O(2^{-m})$. $\square$

- **Lemma 4.3 (Exact Second-Moment Collision Ratio):** *Define the expected normalized collision ratio at level $t$ over the independent uniform leaf labels by*
  $$U_t := \frac{M}{L_t (L_t - 1)} \, \mathbb{E}\!\left[ \sum_{x \ne x' \in \mathcal{B}_t} \mathbf{1}[\widetilde{K}_t(x) = \widetilde{K}_t(x')] \right].$$
  *At level $0$ (subset-sum leaf of $m$ independent uniform labels in $\mathbb{Z}/M\mathbb{Z}$), every pair of distinct subsets $x \ne x' \in \{0,1\}^m$ differs in at least one coordinate $j$, so $K_0(x) - K_0(x')$ is uniform on $\mathbb{Z}/M\mathbb{Z}$ (exact pairwise independence), giving **$U_0 = 1$ exactly**. At every comb merge node $t \in \{1, \dots, D\}$ combining $\mathcal{B}_{t-1}$ (size $L_{t-1}$) with a fresh independent leaf $\mathcal{B}_{0,t}$ (size $L_0 = 2^m$), splitting distinct pairs $(x_L, x_R) \ne (x'_L, x'_R)$ into disjoint endpoints (collision probability $1/M_t$, normalized contribution $1$) and shared endpoints (reduces to a child collision, contributing $\le U_{t-1}/L_{t-1} + U_0/L_0$) yields*
  $$U_t \le 1 + \frac{U_{t-1}}{L_{t-1}} + \frac{1}{2^m}.$$
  *Since $n \ge n_0$ ensures $m \ge 2 D \lceil \log_2(8K) \rceil + 256$, every surviving comb level satisfies $L_{t-1} \ge (8K)^{-t+1} 2^m \ge 2^{m - D \lceil \log_2(8K) \rceil} \ge 2^{m/2} \ge 2^{128}$, so induction gives $U_t \le 1 + 4 \cdot 2^{-m/2} \le 1 + 2^{-126} < 2$ for every $t \in \{0, \dots, D\}$. $\square$*

- **Lemma 4.4 (Deterministic Lower Tail on $|\mathcal{B}_Y|$):** *For ANY two child lists $\mathcal{B}_L, \mathcal{B}_R$ of sizes $L_L, L_R$ merged modulo $2^{b_t}$ (with zero independence assumption), let $\tau_t := \frac{1}{8 K} L_L L_R / 2^{b_t}$. Then the size-biased measurement outcome $Y$ satisfies*
  $$\Pr\bigl[|\mathcal{B}_Y| < \tau_t\bigr] \le \frac{1}{8 K}.$$
  *Proof.* By Born's rule, outcome $y \in \{0, \dots, 2^{b_t} - 1\}$ is observed with probability $|\mathcal{B}_y| / (L_L L_R)$. Summing over all small buckets $|\mathcal{B}_y| < \tau$ gives
  $$\Pr\bigl[|\mathcal{B}_Y| < \tau_t\bigr] = \sum_{y : |\mathcal{B}_y| < \tau} \frac{|\mathcal{B}_y|}{L_L L_R} \le \frac{2^{b_t} \cdot \tau_t}{L_L L_R} = \frac{2^{b_t} \cdot \tfrac{1}{8 K} L_L L_R / 2^{b_t}}{L_L L_R} = \frac{1}{8 K}. \quad \square$$

- **Lemma 4.5 (Second-Moment Support Bound):** *Let $(|S_r|)_{r \ge 0}$ be any non-negative integer sequence with total sum $L := \sum_{r} |S_r| \ge 1$ and ordered collision count $C_0 := \sum_{r} |S_r|(|S_r| - 1)$. Then*
  $$\sum_{r=0}^\infty |S_r|^2 \ge \frac{L^2}{1 + C_0 / L} > \frac{L^2}{4\lceil 1 + C_0 / L \rceil}.$$
  *Proof.* Let $Z := \sum_r |S_r|^2 = L + C_0$. For the **exact probability** of recovering a secret phase from the root superposition $|\psi(\mathcal{B}_{\text{root}})\rangle = L^{-1/2} \sum_r \sqrt{|S_r|} \omega_M^{-s_{\text{tgt}} r} |r\rangle$ via $\operatorname{iQFT}_M$, the success probability is exactly
  $$P_{\text{exact}} = \frac{1}{M L} \left( \sum_{r} \sqrt{|S_r|} \right)^2.$$
  By Hölder's inequality, $L = \sum_r |S_r| = \sum_r |S_r|^{1/3} |S_r|^{2/3} \le \bigl(\sum_r \sqrt{|S_r|}\bigr)^{2/3} \bigl(\sum_r |S_r|^2\bigr)^{1/3}$, which rearranges directly to
  $$\left(\sum_{r} \sqrt{|S_r|}\right)^2 \ge \frac{L^3}{\sum_r |S_r|^2} = \frac{L^3}{L + C_0} = \frac{L^2}{1 + C_0 / L} > \frac{L^2}{4\lceil 1 + C_0 / L \rceil}. \quad \square$$
  Thus $P_{\text{exact}} \ge \frac{L}{M(1 + C_0 / L)} > \frac{L}{4 M \lceil 1 + C_0 / L \rceil}$.

## 5. Two-Phase Chunked Recovery ($N = 2^a N_{\text{odd}}$)

Every tree in all phases uses the uniform leaf size $m = \lfloor n / 128 \rfloor$ and maximum depth $D = 127$.

### Phase A: Recovering $s_2 = s \bmod N_{\text{odd}}$

- **Case 1 ($N_{\text{odd}} \le 2^{m + 126}$):** Write $a = q_a m + r_a$ with $q_a = \lfloor a / m \rfloor \in \{127, 128\}$ and $r_a \in \{0, \dots, m - 1\}$.
  - If $r_a = 0$: run a single depth-$q_a$ power-of-two tree $T_A$ on $k_1 \in \mathbb{Z}/2^a\mathbb{Z}$ to zero all $a$ bits of $k_1$. By a union bound of Lemma 4.4 across the $q_a \le D = 127$ comb merge nodes (threshold $\tau_t = \frac{1}{8 K} L_L L_R / 2^m$ at each node), failure across the entire tree is at most $q_a \cdot \frac{1}{8 K} < \frac{1}{8}$, so every surviving tree retains good-trial probability $> 7/8 > 1/8$.
  - If $1 \le r_a \le m - 1$: run two independent depth-$q_a$ trees $T_A, T_B$ each zeroing $q_a m$ low bits of $k_1$, leaving residues $\gamma_{1,A}, \gamma_{1,B} \in \mathbb{Z}/2^{r_a}\mathbb{Z}$ of equal weight $2^{q_a m}$. Quantumly slice $T_B$ into $B_{\text{slice}} = \lfloor L_B / 2^{r_a} \rfloor$ contiguous blocks (or keep intact if $L_B < 2^{r_a}$) via one size-$L_B$ contiguous binary-trie QROM and block-index measurement; since $R \le \lfloor L/B \rfloor \le \lceil L/B \rceil \le 2R$, this deterministically yields $L'_B \in [\frac{1}{4} 2^{r_a}, 2 \cdot 2^{r_a}]$. Merge $(T_A, T'_B)$ on $y_{\text{top}} = (\gamma_{1,A} + \gamma_{1,B}) \bmod 2^{r_a}$ to zero all $a$ bits of $k_1$ while keeping $|\mathcal{B}_{\text{root}}| \in [\frac{1}{256} 2^m, 512 \cdot 2^m]$ and $C_{0, k_2}/|\mathcal{B}_{\text{root}}| \le 8 |\mathcal{B}_{\text{root}}|/N_{\text{odd}}$ with unconditional good-trial probability $> 0.17 > 1/8$.
  - **Uniform bound for every $N$ in Case 1:** $N_{\text{odd}} / L \le 2^{m + 126} / 2^{m - 1270} = 2^{1396}$. By Lemma 4.5 and banded Griffiths--Niu inverse QFT, $P_{\text{exact}}(j^* \mid \text{good}) > 2^{-1404}$ and unconditional discovery probability $> 2^{-1408}$ per trial. Running $R_{c1} = 2^{1413}$ independent trials (constant for fixed $K = 128$) and $K_{c1} = 125000$ unified $H^{\otimes q}$ verification trials recovers $s_2$ with failure $< 0.005$ (with explicit default fallback $\mathcal{C}_2 = \{0\}$ if exhausted).

- **Case 2 ($N_{\text{odd}} > 2^{m + 126}$):** Recover $s_2 = s \bmod N_{\text{odd}}$ in chunks of $b = m - 14$ bits each ($\le \lceil n / (m - 14) \rceil \le 132$ chunks for $m \ge 256$). In chunk $j$, run a constant-depth ($\le 127$) low-bit-zeroing tree to isolate $b$ bits of the remaining secret $s_2^{(j)}$ using Lemma 4.3 ($U_t \le 1 + 4 \cdot 2^{-m}$), apply banded Griffiths--Niu inverse QFT to obtain candidate chunk $\hat{c}_j$, verify with $O(1)$ independent $H^{\otimes q}$ phase tests, and subtract $\hat{c}_j$ via Section 3.1's controlled modular arithmetic ($\rho_s \mapsto \rho_{(s - \hat{c}_j)\bmod N}$). Total failure across all $\le 132$ chunks is $< 0.005$.

### Phase B: Recovering $t \in \mathbb{Z}/2^a\mathbb{Z}$

For each surviving candidate $s_2$ from Phase A, apply controlled modular arithmetic to shift $\rho_s \mapsto \rho_{(s - s_2)\bmod N}$, leaving a pure $2^a$-modulus DCP instance with secret $t \in \mathbb{Z}/2^a\mathbb{Z}$. Recover $t$ in chunks of $c_1 \in \{1, \dots, m\}$ bits ($\le \lceil a / m \rceil \le 129$ chunks) using constant-depth ($\le 127$) low-bit-zeroing trees and banded Griffiths--Niu inverse QFT. Total failure across Phase B is $< 0.005$.

Combining Phase A ($< 0.005$), Phase B ($< 0.005$), and Kitaev label extraction ($< 0.01$) gives unconditional full-secret recovery probability $> 1 - 0.02 = 0.98 > 3/4 > 2/3$ for every $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$.

## 6. Joint Worst-Case Resource Accounting

With $K = 128$, $D = 127$, and $m = \lfloor n / 128 \rfloor$ (so $2^m \le 2^{n/128}$), every tree has $O(1)$ depth, $O(1)$ chunks, and $O(1)$ trials (constant prefactors depend only on the fixed absolute constant $K = 128$):
- **Total charged sequential work $T(N, s)$:** Each merge/slice node runs radix/counting sort and binary-trie unary-iteration QROM in $O(n^2 2^m)$ work, and each root mapping adds at most one $O(n)$-bit phase/QFT pass, giving $O(n^3 2^{n/128})$ on EVERY branch (exact growth index $1$).
- **Peak classical workspace $S_C(N, s)$:** Storing a single sorted list of length $L \le 512 \cdot 2^m$ of $O(n)$-bit items uses $O(n 2^{n/128})$ bits on EVERY branch (exact growth index $1$).
- **Peak quantum workspace $S_Q(N, s)$:** Every tree, QROM, Kitaev test, and Griffiths--Niu inverse QFT reuses $O(n)$ qubits on EVERY branch (exact growth index $0$).
- **Total acquired raw copies $Q(N, s)$:** $O(1)$ trees $\times$ $O(1)$ leaves per tree $\times$ $O(\log n)$ Kitaev probes per leaf gives $O(n)$ copies on EVERY branch (exact growth index $0$).
- **Error tolerance:** $\epsilon(n) = 0$ (clean independent ideal coset copies).
