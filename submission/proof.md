# CHUNKLOW-SQRT128: Subexponential-Time, Linear-Qubit, Ultra-Low-Sample Chunked Low-Bit-Zeroing Collimation for DCP

## 0. Overview and Main Theorem

We present a single uniform, self-contained quantum algorithm **CHUNKLOW-SQRT128** solving the Dihedral Coset Problem (DCP) over every cyclic group $\mathbb{Z}/N\mathbb{Z}$ ($N \ge 2$, $n = \lceil \log_2 N \rceil$) in the challenge model `dcp-uniform-clifford-t-bit-operations-v1` (uniform classical controller plus Clifford+T gates $\{H, S, T, \mathrm{CNOT}, X, Z\}$, single-qubit computational-basis measurement and reset, no QRAM, with $\lceil \log_2(M+2) \rceil$ bit-operation address fees where $M = S_C + S_Q$).

**Main Theorem.** *For every integer $N \ge 2$ and every secret $s \in \mathbb{Z}/N\mathbb{Z}$ (with $n = \lceil \log_2 N \rceil$), the single algorithm **CHUNKLOW-SQRT128** (threshold $n_0 = 2^{22} = 4{,}194{,}304$, exact integer square root $s_n = \lfloor \sqrt{n} \rfloor$, tree depth $D = \lfloor s_n / 385 \rfloor$, block parameter $m = \lfloor n / (D+1) \rfloor$) recovers the entire secret $s$ with unconditional probability $> 3/4$ (in particular $\ge 2/3$) from independent ideal coset copies $\rho_s = N^{-1}\sum_{x=0}^{N-1}|\psi_{x,s}\rangle\langle\psi_{x,s}|$, where $|\psi_{x,s}\rangle = (|0, x\rangle + |1, (x+s)\bmod N\rangle)/\sqrt{2}$. On every execution branch (including all aborts, retries, resets, and discarded copies), the same algorithm and configuration jointly satisfy:*
- *Total charged sequential work:* $T(N, s) = O(2^{386 \sqrt{n}})$ bit operations (exact growth index $g(B_T) = 1/2$);
- *Peak allocated classical workspace:* $S_C(N, s) = O(2^{386 \sqrt{n}})$ bits (exact growth index $g(B_C) = 1/2$);
- *Peak allocated quantum workspace:* $S_Q(N, s) = O(n)$ qubits (exact growth index $g(B_Q) = 0$);
- *Total acquired source copies:* $Q(N, s) = O(2^{(1/128) \sqrt{n}})$ copies (exact growth index $g(B_{\mathrm{samples}}) = 1/2$);
- *Fractional malformed-sample tolerance:* $\epsilon(n) = 0$ under the clean-input model (independent ideal copies).

*All hidden constants are absolute (independent of $N$ and $s$).*

**Key parameter inequalities for $n \ge n_0 = 2^{22}$.** Compute $s_n = \lfloor \sqrt{n} \rfloor \ge 2048$ by exact integer binary search (finding the unique integer with $s_n^2 \le n < (s_n+1)^2$ in $O(n)$ bit operations), $\ell_n = \lfloor \log_2 n \rfloor \ge 22$ (so $2^{\ell_n} \le n < 2^{\ell_n+1}$), $D = \lfloor s_n / 385 \rfloor \ge 5$, and $m = \lfloor n / (D+1) \rfloor$. Since $s_n = 385 D + r_s$ with $0 \le r_s \le 384$, we have $385(D+1) \ge s_n + 1 > \sqrt{n}$, hence:

$$
\frac{\sqrt{n}}{385} < D + 1 \le \frac{\sqrt{n}}{385} + 1 \le \frac{\sqrt{n}}{300}, \qquad D \le \frac{\sqrt{n}}{385}, \qquad 299\sqrt{n} \le m < 385\sqrt{n}.
$$

In particular, $m \ge 612{,}352$, $m > 100{,}000\, D$, $(D+1)m \le n \le (D+1)m + D$, $3D \le \frac{3}{385}\sqrt{n} = (\frac{1}{128} - \frac{1}{49280})\sqrt{n}$, and $m + 4D < 385.02\sqrt{n}$.

Primitive subroutines (§2.1–§2.4) are proved in `primitives.md`. Section 1 handles $n < 2^{22}$; §3 proves tree Lemmas 3.1–3.5; §4 specifies Phases A–C; §5 proves joint correctness, resources, growth indices, and clean-input tolerance.

---

## 1. Finite Branch ($n < 2^{22}$)

For every $N \ge 2$ with $n = \lceil \log_2 N \rceil < n_0 = 2^{22}$ (so $2 \le N \le 2^{2^{22}}$, a fixed finite set of moduli), CHUNKLOW-SQRT128 executes the following exact brute-force verification procedure:
1. Set $r_{\mathrm{fin}} = \lceil \log_2(4N) \rceil \le n + 2$.
2. For each candidate $v \in \{0, 1, \dots, N-1\}$ in increasing order:
   - Acquire $r_{\mathrm{fin}}$ fresh independent copies of $\rho_s$.
   - On each copy, apply the exact controlled modular subtraction $f_v : |y\rangle \mapsto |(y - v) \bmod N\rangle$ (for $0 \le y < N$, identity on $[N, 2^n)$) controlled on the first qubit (§2.1), apply $H$ to the first qubit, measure the first qubit in the computational basis, and reset all qubits.
   - If all $r_{\mathrm{fin}}$ measurements yield $0$, output $v$ and halt.
3. If no candidate passes, output $0$.

**Correctness and resources for $n < 2^{22}$.** On a copy $|\psi_{x,s}\rangle$, controlled-$f_v$ yields $(|0,x\rangle + |1,(x+s-v)\bmod N\rangle)/\sqrt{2}$. If $v = s$, the state is $|+\rangle|x\rangle$, so $H$ followed by measurement outputs $0$ with probability $1$. If $v \neq s$, then $x \neq (x+s-v)\bmod N$, so $|x\rangle$ and $|(x+s-v)\bmod N\rangle$ are orthogonal, the reduced state of the first qubit is $I/2$, and each measurement outputs $0$ with probability exactly $1/2$. By the union bound over the $N-1$ wrong candidates, the probability that any wrong candidate passes all $r_{\mathrm{fin}}$ tests is at most $(N-1) 2^{-r_{\mathrm{fin}}} \le (N-1)/(4N) < 1/4$, while $v = s$ passes with probability $1$. Hence CHUNKLOW-SQRT128 outputs $s$ with unconditional probability $> 3/4$. On every execution branch, $Q \le N(n+2)$, $S_Q = O(n)$, $S_C = O(n)$, and $T = O(N n^2 \log n)$; since $n < 2^{22}$ is bounded by an absolute constant, every resource is bounded by an absolute constant and is absorbed into the asymptotic $O(\cdot)$ constants of the Main Theorem.

*(Section 2 is provided in `primitives.md`.)*

---

## 3. Low-Bit-Zeroing Collimation Trees and Exact Moment Lemmas

Fix $n \ge n_0 = 2^{22}$, with $D = \lfloor \lfloor \sqrt{n} \rfloor / 385 \rfloor \ge 5$ and $m = \lfloor n / (D+1) \rfloor \ge 612{,}352$. Every collimation tree in CHUNKLOW-SQRT128 is parameterized by a depth $D_{\mathrm{tree}} \in \{0, 1, \dots, D+1\}$, uniform leaf parameter $m_{\mathrm{leaf}} = m$, leaf drop count $d_{\mathrm{drop}} \in \{1, 4\}$ (leaf size $L_0 = 2^m - d_{\mathrm{drop}}$), bucket bit-widths $b_1, \dots, b_{D_{\mathrm{tree}}}$ (all equal to $m$), and one of two arithmetic modes:
- **Integer mode (Case 2):** Leaf labels $\ell_i$ are i.i.d. uniform on $\{0, 1, \dots, N-1\}$. At every internal node of level $t \in \{1, \dots, D_{\mathrm{tree}}\}$, sums are computed as **exact unreduced integers** (never reduced mod $N$): $\gamma_{\mathrm{sum}} = \gamma_L + \gamma_R$, and the node zeroes $b_t = m$ low bits.
- **Power-of-two mode (Case 1 and Phase B):** Leaf labels $\ell_i$ are i.i.d. uniform on $\mathbb{Z}/M_{\mathrm{mod}}\mathbb{Z}$ where $M_{\mathrm{mod}} = 2^h$ ($h \ge B_{D_{\mathrm{tree}}} := \sum_{t=1}^{D_{\mathrm{tree}}} b_t = D_{\mathrm{tree}} m$). At every internal node of level $t$, $\gamma_{\mathrm{sum}} = (\gamma_L + \gamma_R) \bmod 2^{h - B_{t-1}}$, and the node zeroes $b_t = m$ low bits, leaving $\gamma_{\mathrm{out}} \in \mathbb{Z}/2^{h - B_t}\mathbb{Z}$.

Let $B_0 = 0$ and $B_t = \sum_{j=1}^t b_j = t m$. We impose a uniform deterministic **hard cap**

$$
L_{\max} = 2^{D+7} \cdot 2^m
$$

on every intermediate and root list size, and allocate a fixed index register width $q_{\mathrm{reg}} = m + D + 9$ qubits (so $2^{q_{\mathrm{reg}}} = 4 L_{\max}$) for every tree level.

### 3.1 Tree Construction and Depth-First Execution

A tree of depth $D_{\mathrm{tree}}$ is evaluated **recursively depth-first** (left child completely evaluated and compressed to a single $q_{\mathrm{reg}}$-qubit register before the right child begins), so at most $D_{\mathrm{tree}} + 1 \le D + 2$ quantum registers of $q_{\mathrm{reg}}$ qubits and at most $D_{\mathrm{tree}} + 1$ pairs of classical label arrays are simultaneously live.

**Leaf procedure (level $0$).** Acquire $m$ fresh DCP copies, apply the phase shift (§2.1) and Kitaev label extractor (§2.2) to each copy, and classically compute the transformed leaf labels $\ell_1, \dots, \ell_m$. Arrange the $m$ single-qubit phase states $|\phi_{\ell_1}\rangle \otimes \dots \otimes |\phi_{\ell_m}\rangle = 2^{-m/2} \sum_{x \in \{0,1\}^m} e^{2\pi i \Phi(x)} |x\rangle$ inside a $q_{\mathrm{reg}}$-qubit register (padded with $q_{\mathrm{reg}} - m$ leading $|0\rangle$ qubits). Compute a $1$-bit indicator on an ancilla that equals $1$ iff $x \in \{0, \dots, L_0 - 1\}$ (where $L_0 = 2^m - d_{\mathrm{drop}}$) and measure the ancilla:
- If the outcome is $0$ (probability $d_{\mathrm{drop}} / 2^m$), **abort** the tree, reset all live qubits, and return `ABORT`.
- If the outcome is $1$, the surviving state is $L_0^{-1/2}\sum_{u=0}^{L_0-1} e^{2\pi i \gamma_0[u]\theta} |u\rangle$, where each leaf label is **reduced modulo $M_{\mathrm{mod}}$**: $\gamma_0[u] = \big(\sum_{j=1}^m u_j \ell_j\big) \bmod M_{\mathrm{mod}} \in \{0, 1, \dots, M_{\mathrm{mod}} - 1\}$ ($M_{\mathrm{mod}} = N$ in integer mode, $M_{\mathrm{mod}} = 2^h$ in power-of-two mode). Because $e^{2\pi i (\sum u_j \ell_j) M_{\mathrm{mult}} s'/N} = e^{2\pi i \gamma_0[u] M_{\mathrm{mult}} s'/N}$ in integer mode (and similarly mod $2^h$ in power-of-two mode), reducing at the leaf preserves every phase identically while guaranteeing $0 \le \gamma_0[u] < M_{\mathrm{mod}}$. Store the classical array $\gamma_0[0..L_0-1]$ (each entry at most $n$ bits, computed in $O(n 2^m)$ bit operations by iterative subset addition mod $M_{\mathrm{mod}}$).

*(Remark on $d_{\mathrm{drop}}$: dropping $x \in \{L_0, \dots, 2^m - 1\}$ removes $d_{\mathrm{drop}}$ basis strings, ensuring $L_0 \le 2^m - d_{\mathrm{drop}}$ so the generating-function recurrence in Lemma 3.3 stays strictly below the fixed point $2^m - 1$.)*

**Internal merge node (level $t \in \{1, \dots, D_{\mathrm{tree}}\}$, zeroing $b_t$ bits; also used for the Case 1 top merge with $b_{\mathrm{top}} = r_a$).** The node receives two un-aborted child states $|\psi_L\rangle = L_L^{-1/2}\sum_{u=0}^{L_L-1} e^{2\pi i \gamma_L[u]\theta}|u\rangle$ and $|\psi_R\rangle = L_R^{-1/2}\sum_{v=0}^{L_R-1} e^{2\pi i \gamma_R[v]\theta}|v\rangle$ (with $1 \le L_L, L_R \le L_{\max}$) on two $q_{\mathrm{reg}}$-qubit registers, together with classical arrays $\gamma_L[0..L_L-1]$ and $\gamma_R[0..L_R-1]$. Let $R_t = 2^{b_t} \le 2^m$:
1. **Residue measurement:** Allocate a $b_t$-qubit ancilla $|0^{b_t}\rangle$. Using a contiguous binary-tree QROM (§2.3) of size $L_L$ on $|u\rangle$, XOR $\gamma_L[u] \bmod R_t$ into the ancilla; using a contiguous QROM of size $L_R$ on $|v\rangle$, add $(\gamma_R[v] \bmod R_t)$ modulo $R_t$ into the ancilla (via a reversible $b_t$-bit ripple-carry adder after loading into a $b_t$-qubit scratch register, then uncomputing the scratch register via the same QROM). Measure the $b_t$-qubit ancilla to obtain outcome $y \in \{0, \dots, R_t - 1\}$, and reset the ancilla.
2. **Exact bucket counting via counting sort (classical):** Group $\{0, \dots, L_L-1\}$ by residue $r_L = \gamma_L[u] \bmod R_t$ into buckets $A_0, \dots, A_{R_t - 1}$, and $\{0, \dots, L_R-1\}$ by $r_R = \gamma_R[v] \bmod R_t$ into buckets $B_0, \dots, B_{R_t - 1}$ (exact counting sort in $O((L_L + L_R + R_t) n)$ bit operations and $O((L_L + L_R + R_t) m)$ classical bits). Compute the exact surviving bucket size $N_y = \sum_{r=0}^{R_t - 1} |A_r| \cdot |B_{(y-r)\bmod R_t}|$.
3. **Hard-cap check:** If $N_y = 0$ or $N_y > L_{\max}$, **abort** the entire tree, reset all live registers, and return `ABORT`.
4. **Contiguous rank compression:** Otherwise ($1 \le N_y \le L_{\max}$), let $P_r = \sum_{r'=0}^{r-1} |A_{r'}|\cdot |B_{(y-r')\bmod R_t}|$ be the prefix offsets. Every pair $(u, v)$ with $u \in A_r$ (at bucket rank $\mathrm{rk}_L[u] \in \{0, \dots, |A_r|-1\}$) and $v \in B_{(y-r)\bmod R_t}$ (at rank $\mathrm{rk}_R[v] \in \{0, \dots, |B_{(y-r)\bmod R_t}|-1\}$) has a unique contiguous rank

$$
w(u, v) = P_r + \mathrm{rk}_L[u] \cdot |B_{(y-r)\bmod R_t}| + \mathrm{rk}_R[v] \in \{0, \dots, N_y - 1\}.
$$

Enumerate all $N_y$ pairs $(u, v)$ in rank order $w = 0, \dots, N_y - 1$, storing classical arrays $u_{\mathrm{out}}[w], v_{\mathrm{out}}[w]$ and updated shifted labels:
- In integer mode: $\gamma_{\mathrm{out}}[w] = (\gamma_L[u_{\mathrm{out}}[w]] + \gamma_R[v_{\mathrm{out}}[w]] - y) / R_t$ (exact integer division).
- In power-of-two mode: $\gamma_{\mathrm{out}}[w] = \big((\gamma_L[u_{\mathrm{out}}[w]] + \gamma_R[v_{\mathrm{out}}[w]] - y) \bmod 2^{h - B_{t-1}}\big) / R_t \in \mathbb{Z}/2^{h - B_t}\mathbb{Z}$.

Implement the reversible quantum compression $|u\rangle|v\rangle|0^{q_{\mathrm{reg}}}\rangle \mapsto |0^{q_{\mathrm{reg}}}\rangle|0^{q_{\mathrm{reg}}}\rangle|w(u,v)\rangle$ as follows:
- Allocate a $q_{\mathrm{reg}}$-qubit register $|w\rangle$ initialized to $|0^{q_{\mathrm{reg}}}\rangle$ and three $q_{\mathrm{reg}}$-qubit scratch registers $|s_1\rangle, |s_2\rangle, |s_3\rangle$.
- Using contiguous QROMs of size $L_L$ on $|u\rangle$, load $P_{r_L(u)}$ into $|s_1\rangle$, $|B_{(y-r_L(u))\bmod R_t}|$ into $|s_2\rangle$, and $\mathrm{rk}_L[u]$ into $|s_3\rangle$. Using a contiguous QROM of size $L_R$ on $|v\rangle$, load $\mathrm{rk}_R[v]$ into $|w\rangle$.
- Reversibly compute $w \leftarrow w + s_1 + s_2 \cdot s_3$ (using schoolbook reversible $q_{\mathrm{reg}}$-bit multiplication and addition in $O(q_{\mathrm{reg}}^2)$ Clifford+T gates and $O(q_{\mathrm{reg}})$ ancillas, then uncompute $|s_1\rangle, |s_2\rangle, |s_3\rangle$ by reversing the QROMs on $|u\rangle$). Now the state is $|u\rangle|v\rangle|w(u,v)\rangle$.
- Using two contiguous QROMs of size $N_y$ addressed by $|w\rangle$, XOR $u_{\mathrm{out}}[w]$ into $|u\rangle$ and $v_{\mathrm{out}}[w]$ into $|v\rangle$, uncomputing both $|u\rangle$ and $|v\rangle$ identically to $|0^{q_{\mathrm{reg}}}\rangle$. Release $|u\rangle, |v\rangle$ and return $|w\rangle$ with classical array $\gamma_{\mathrm{out}}[0..N_y-1]$.

**Exactness of the node state.** Because $\gamma_L[u] + \gamma_R[v] = R_t \gamma_{\mathrm{out}}[w] + y$ for every surviving pair $(u, v)$ in the outcome-$y$ post-measurement subspace, the constant phase $e^{2\pi i y \theta}$ factors out as a global phase. Inductively, every un-aborted node at level $t$ holds the exact uniform superposition over the surviving tuple set $\mathcal{B}_v \subseteq \{0, \dots, L_0 - 1\}^{2^t}$, with each tuple $x \in \mathcal{B}_v$ having phase $\gamma_v(x) \cdot 2^{B_t} \theta$ (up to a single global phase depending only on the classical measurement transcript $Y_v$).

### 3.2 Exact Congruence Equivalence and Moment Bounds

For a tree of depth $D_{\mathrm{tree}}$, index its $2^{D_{\mathrm{tree}}}$ leaves by $i \in \{1, \dots, 2^{D_{\mathrm{tree}}}\}$, each carrying $m$ raw labels $\ell_{i,1}, \dots, \ell_{i,m}$ and an index $x_i \in \{0, \dots, L_0 - 1\}$ with leaf-reduced label $K_i(x_i) = \big(\sum_{j=1}^m (x_i)_j \ell_{i,j}\big) \bmod M_{\mathrm{mod}} \in \{0, \dots, M_{\mathrm{mod}} - 1\}$. For any subtree rooted at node $v$ at level $t \in \{0, \dots, D_{\mathrm{tree}}\}$, let $K_v(x) = \sum_{i \in \mathrm{leaves}(v)} K_i(x_i)$ be the unshifted sum of leaf-reduced labels (exact unreduced integer sum in integer mode, satisfying $0 \le K_v(x) < 2^t N$; reduced modulo $M_{\mathrm{mod}} = 2^h$ in power-of-two mode), and let $Y_v(x)$ be the tuple of residue outcomes $y_u \in \{0, \dots, 2^{b_{\mathrm{lvl}(u)}} - 1\}$ along all internal nodes $u$ in the subtree of $v$ that $x$ produces deterministically when traced upward from the leaves.

**Lemma 3.1 (Exact Congruence Equivalence).** *For every node $v$ at level $t \in \{0, \dots, D_{\mathrm{tree}}\}$ and every pair of leaf-index tuples $x, x' \in \{0, \dots, L_0 - 1\}^{2^t}$:*

$$
Y_v(x) = Y_v(x') \iff \big(Y_{v_L}(x_L) = Y_{v_L}(x'_L),\; Y_{v_R}(x_R) = Y_{v_R}(x'_R),\; \text{and } K_v(x) \equiv K_v(x') \pmod{2^{B_t}}\big),
$$

*where for $t = 0$ the condition is vacuous (always true). Moreover, if $Y_v(x) = Y_v(x')$, then the shifted root labels satisfy $\gamma_v(x) - \gamma_v(x') = (K_v(x) - K_v(x')) / 2^{B_t}$ (in integer mode, or modulo $2^{h - B_t}$ in power-of-two mode).*

*Proof.* By induction on $t$. For $t = 0$, $B_0 = 0$, $2^{B_0} = 1$, and $\gamma_v(x) = K_v(x)$, so both claims hold. For $t \ge 1$, suppose the claim holds at children $v_L, v_R$ (level $t-1$, $B_{t-1}$ bits zeroed). Assume $Y_{v_L}(x_L) = Y_{v_L}(x'_L)$ and $Y_{v_R}(x_R) = Y_{v_R}(x'_R)$ (which is necessary for $Y_v(x) = Y_v(x')$ since $Y_v = (Y_{v_L}, Y_{v_R}, y_v)$). By the induction hypothesis, there exist integers $C_L, C_R$ (depending only on $Y_{v_L}, Y_{v_R}$) such that $K_{v_L}(x_L) = 2^{B_{t-1}}\gamma_{v_L}(x_L) + C_L$, $K_{v_L}(x'_L) = 2^{B_{t-1}}\gamma_{v_L}(x'_L) + C_L$, and similarly for $v_R$ with $C_R$ (modulo $2^h$ in power-of-two mode). Adding gives

$$
K_v(x) - K_v(x') = 2^{B_{t-1}}\big((\gamma_{v_L}(x_L) + \gamma_{v_R}(x_R)) - (\gamma_{v_L}(x'_L) + \gamma_{v_R}(x'_R))\big)
$$

(exact in $\mathbb{Z}$ in integer mode; modulo $2^h$ in power-of-two mode, where $B_t \le h$). Therefore $K_v(x) \equiv K_v(x') \pmod{2^{B_t}}$ holds if and only if $\gamma_{v_L}(x_L) + \gamma_{v_R}(x_R) \equiv \gamma_{v_L}(x'_L) + \gamma_{v_R}(x'_R) \pmod{2^{b_t}}$, which is by definition $y_v(x) = y_v(x')$. When this holds, subtracting $y_v(x) = y_v(x')$ and dividing by $2^{b_t}$ yields $\gamma_v(x) - \gamma_v(x') = (K_v(x) - K_v(x')) / 2^{B_t}$ (exact in $\mathbb{Z}$, or modulo $2^{h - B_t}$ in power-of-two mode). $\square$

**Lemma 3.2 (Pivot Congruence Count and Quotient Linearity).** *Assume all leaf input labels $\ell_{i,j}$ are independent and uniform on $\{0, \dots, M_{\mathrm{mod}} - 1\}$, where either $M_{\mathrm{mod}} = N$ (integer mode, with $B_{\mathrm{root}} = B_{D_{\mathrm{tree}}} < n$ and $\eta = 2^{B_{\mathrm{root}}}/N$) or $M_{\mathrm{mod}} = 2^h$ (power-of-two mode, with $B_{\mathrm{root}} \le h$ and $\eta = 0$). Fix distinct $x \neq x'$ with nonempty leaf-difference support $S = \{i : x_i \neq x'_i\}$ of size $k = |S| \ge 1$. Let $A_t(S)$ be the number of internal nodes at level $t$ whose subtree intersects $S$, and set $\Pi(S) = \prod_{t=1}^{D_{\mathrm{tree}}} 2^{-b_t A_t(S)}$. Then:*
1. *$\Pr_\ell[Y(x) = Y(x')] \le (1 + \eta)^k \Pi(S)$ (with equality $\Pi(S)$ in power-of-two mode where $\eta = 0$).*
2. *In integer mode, for every integer $\Delta_0$ and every $\delta \in \mathbb{R}$:*
   - *$\Pr_\ell[Y(x) = Y(x') \text{ and } \gamma_{\mathrm{root}}(x) - \gamma_{\mathrm{root}}(x') = \Delta_0] \le \eta (1+\eta)^{k-1} \Pi(S)$.*
   - *$\big|\mathbb{E}_\ell[\mathbf{1}[Y(x)=Y(x')] \cdot e^{2\pi i (\gamma_{\mathrm{root}}(x) - \gamma_{\mathrm{root}}(x')) \delta}]\big| \le \frac{1}{2 \lfloor 1/\eta \rfloor \|\delta\|_{\mathbb{R}/\mathbb{Z}}} (1+\eta)^k \Pi(S)$ for $\delta \notin \mathbb{Z}$.*
3. *In power-of-two mode with $B_{\mathrm{root}} < h$, conditioned on $Y(x) = Y(x')$, the root difference $\gamma_{\mathrm{root}}(x) - \gamma_{\mathrm{root}}(x')$ is exact uniform on $\mathbb{Z}/2^{h - B_{\mathrm{root}}}\mathbb{Z}$.*

*Proof.* For each $i \in S$, since $x_i \neq x'_i$, select one bit coordinate $j_i \in \{1,\dots,m\}$ where $(x_i)_{j_i} \neq (x'_i)_{j_i}$, and condition on all other $\ell$-labels. Write $z_i = \ell_{i, j_i}$, which are $k$ independent uniform variables on $\{0, \dots, M_{\mathrm{mod}} - 1\}$. Because $(x_i)_{j_i} \neq (x'_i)_{j_i}$, exactly one of $K_i(x_i), K_i(x'_i)$ depends on $z_i$ (as $(c + z_i) \bmod M_{\mathrm{mod}}$), while the other is fixed. Replacing $z_i$ by the bijectively shifted uniform variable $\tilde{z}_i = (c + z_i) \bmod M_{\mathrm{mod}} \in \{0, \dots, M_{\mathrm{mod}} - 1\}$, we have $K_i(x_i) - K_i(x'_i) = \sigma_i \tilde{z}_i + c_i$ where $\sigma_i \in \{+1, -1\}$ and $c_i$ is fixed.

First count tuples $(r_i)_{i \in S} \in (\mathbb{Z}/2^{B_{\mathrm{root}}}\mathbb{Z})^k$ solving the system $K_v(x) - K_v(x') \equiv 0 \pmod{2^{B_t}}$ across all active internal nodes $v$ (Lemma 3.1). For each active internal node $v$ at level $t$, choose one leaf $i(v) \in S \cap \mathrm{leaves}(v)$. Nodes at the same level $t$ have disjoint leaf sets, so the pairs $(i(v), t)$ are all distinct. Decomposing each $r_i \in \{0,\dots,2^{B_{\mathrm{root}}}-1\}$ into mixed-radix digits $r_i = \sum_{t=1}^{D_{\mathrm{tree}}} d_{i,t} 2^{B_{t-1}}$ with $d_{i,t} \in \{0,\dots,2^{b_t}-1\}$, ordering the congruences bottom-up ($t = 1, \dots, D_{\mathrm{tree}}$), each node $v$ at level $t$ expresses $d_{i(v), t} \bmod 2^{b_t}$ uniquely in terms of lower-level digits and the non-pivot digits at level $t$. Hence the exact number of residue solutions $(r_i)_{i \in S} \in (\mathbb{Z}/2^{B_{\mathrm{root}}}\mathbb{Z})^k$ is $(2^{B_{\mathrm{root}}})^k \Pi(S)$.

For each residue solution $(r_i)_{i \in S}$, write $\tilde{z}_i = r_i + 2^{B_{\mathrm{root}}} q_i$. In integer mode ($M_{\mathrm{mod}} = N$), $q_i$ ranges independently and uniformly over $\{0, 1, \dots, Q_i - 1\}$ where $Q_i \in \{\lfloor N/2^{B_{\mathrm{root}}}\rfloor, \lceil N/2^{B_{\mathrm{root}}}\rceil\} = \{\lfloor 1/\eta \rfloor, \lceil 1/\eta \rceil\}$. Since $2^{B_{\mathrm{root}}} Q_i / N \le 2^{B_{\mathrm{root}}} (N/2^{B_{\mathrm{root}}} + 1)/N = 1 + \eta$, summing over all $(r_i)$ gives $\Pr[Y(x)=Y(x')] \le (1+\eta)^k \Pi(S)$, proving (1).

By Lemma 3.1, conditioned on $(r_i)_{i \in S}$, the root difference is $\gamma_{\mathrm{root}}(x) - \gamma_{\mathrm{root}}(x') = \sum_{i \in S} \sigma_i q_i + C(r_S)$. Fix one leaf $i^* \in S$ and all $q_i$ ($i \neq i^*$). At most one value of $q_{i^*}$ achieves any given integer $\Delta_0$, giving factor $1/Q_{i^*}$ in place of $1$, hence $\frac{2^{B_{\mathrm{root}}}}{N} (1+\eta)^{k-1} \Pi(S) = \eta (1+\eta)^{k-1} \Pi(S)$, proving the first bullet of (2). For the exponential sum, averaging over $q_{i^*} \in \{0, \dots, Q_{i^*} - 1\}$ gives

$$
\left| \frac{1}{Q_{i^*}} \sum_{q=0}^{Q_{i^*}-1} e^{2\pi i \sigma_{i^*} q \delta} \right| = \frac{|\sin(\pi Q_{i^*} \delta)|}{Q_{i^*} |\sin(\pi \delta)|} \le \frac{1}{2 Q_{i^*} \|\delta\|_{\mathbb{R}/\mathbb{Z}}} \le \frac{1}{2 \lfloor 1/\eta \rfloor \|\delta\|_{\mathbb{R}/\mathbb{Z}}},
$$

using $|\sin(\pi t)| \ge 2t$ for $t \in [0, 1/2]$, proving the second bullet of (2). Finally, in power-of-two mode ($M_{\mathrm{mod}} = 2^h$), $Q_i = 2^{h - B_{\mathrm{root}}}$ is exact for every $r_i$, so $q_{i^*}$ is exact uniform on $\mathbb{Z}/2^{h - B_{\mathrm{root}}}\mathbb{Z}$, proving (3). $\square$

**Lemma 3.3 (Exact Fixed-Point Generating Function and Moment Bounds).** *Define the recurrence $U_0 = 1 + (L_0 - 1)(1 + \eta)$ (where $\eta = 2^{B_{\mathrm{root}}}/N$ in integer mode and $\eta = 0$ in power-of-two mode) and, for $t = 1, \dots, D_{\mathrm{tree}}$,*

$$
U_t = 1 + 2^{-b_t}(U_{t-1}^2 - 1).
$$

*Let $\mathcal{B}_Y = \{x \in \{0, \dots, L_0 - 1\}^{2^{D_{\mathrm{tree}}}} : Y(x) = Y\}$ be the root bucket, $C_0(Y, \ell) = |\{(x, x') \in \mathcal{B}_Y^2 : x \neq x',\, \gamma_{\mathrm{root}}(x) = \gamma_{\mathrm{root}}(x')\}|$ be the root label collision count, and $Z(\ell, Y) = |\mathcal{B}_Y|^{-1} |\sum_{x \in \mathcal{B}_Y} e^{2\pi i \gamma_{\mathrm{root}}(x) \delta}|^2$ for any $\delta \in \mathbb{R}$. Under the ideal un-aborted measurement distribution $\Pr[Y \mid \ell] = |\mathcal{B}_Y| / L_0^{2^{D_{\mathrm{tree}}}}$:*
1. *For every node $v$ at level $t \in \{0, \dots, D_{\mathrm{tree}}\}$:* $\mathbb{E}_{\ell, Y}[|\mathcal{B}_v|] \le U_t$.
2. *Fixed-point invariant:* If $b_1 = \dots = b_{D_{\mathrm{tree}}} = m$ and $U_0 \le 2^m - 1$, then $U_t \le 2^m - 1$ for every $t \ge 0$.
3. *In integer mode:* $\mathbb{E}_{\ell, Y}[C_0(Y, \ell) / |\mathcal{B}_Y|] \le \eta (U_{D_{\mathrm{tree}}} - 1)$, and for any $\delta \notin \mathbb{Z}$, $\mathbb{E}_{\ell, Y}[Z(\ell, Y)] \le 1 + \frac{U_{D_{\mathrm{tree}}} - 1}{2 \lfloor 1/\eta \rfloor \|\delta\|_{\mathbb{R}/\mathbb{Z}}}$.
4. *In power-of-two mode ($M_{\mathrm{rem}} = 2^{h - B_{\mathrm{root}}}$):* $\mathbb{E}_{\ell, Y}[C_0(Y, \ell) / |\mathcal{B}_Y|] = (U_{D_{\mathrm{tree}}} - 1) / M_{\mathrm{rem}}$, and for any nonzero integer $\Delta \in \{1, \dots, M_{\mathrm{rem}} - 1\}$ with $\delta = \Delta / M_{\mathrm{rem}}$, $\mathbb{E}_{\ell, Y}[Z(\ell, Y)] = 1$.

*Proof.* Under $\Pr[Y \mid \ell] = |\mathcal{B}_Y| / L_0^{2^{D_{\mathrm{tree}}}}$, the factor $|\mathcal{B}_Y|$ cancels in every sum weighted by $1/|\mathcal{B}_Y|$:

$$
\mathbb{E}_{\ell, Y}[|\mathcal{B}_{\mathrm{root}}|] = \frac{1}{L_0^{2^{D_{\mathrm{tree}}}}} \sum_{x, x'} \Pr_\ell[Y(x) = Y(x')] \le 1 + \sum_{\emptyset \neq S \subseteq [2^{D_{\mathrm{tree}}}]} (L_0 - 1)^{|S|} (1+\eta)^{|S|} \Pi(S),
$$

since for fixed $x$ and support $S$, there are $(L_0 - 1)^{|S|}$ choices of $x'$. By induction on $t$, $U_t = 1 + \sum_{\emptyset \neq S \subseteq [2^t]} ((L_0-1)(1+\eta))^{|S|} \Pi_t(S)$, because a nonempty $S$ in a depth-$t$ tree is any pair $(S_L, S_R) \neq (\emptyset, \emptyset)$ in the two depth-$(t-1)$ subtrees together with the active root at level $t$ (contributing factor $2^{-b_t}$). This proves (1) at any node $v$ at level $t$ by restricting to its depth-$t$ subtree. For (2), if $u \le B - 1$ with $B = 2^m$, then $1 + B^{-1}(u^2 - 1) \le 1 + B^{-1}(B^2 - 2B) = B - 1$. For (3), the same cancellation gives

$$
\mathbb{E}_{\ell, Y}\!\left[\frac{C_0(Y,\ell)}{|\mathcal{B}_Y|}\right] = \frac{1}{L_0^{2^{D_{\mathrm{tree}}}}} \sum_{x \neq x'} \Pr_\ell[Y(x)=Y(x'), \gamma_{\mathrm{root}}(x)=\gamma_{\mathrm{root}}(x')] \le \eta(U_{D_{\mathrm{tree}}}-1),
$$

using Lemma 3.2(2) (and $(1+\eta)^{k-1} \le (1+\eta)^k$), and similarly expanding $Z(\ell, Y) = 1 + |\mathcal{B}_Y|^{-1}\sum_{x \neq x'} e^{2\pi i(\gamma_{\mathrm{root}}(x)-\gamma_{\mathrm{root}}(x'))\delta}$ and applying the triangle inequality with Lemma 3.2(2) yields the $Z$ bound. Part (4) follows identically from Lemma 3.2(1),(3), since $\mathbb{E}[e^{2\pi i (\gamma(x)-\gamma(x'))\Delta/M_{\mathrm{rem}}} \mid Y(x)=Y(x')] = 0$. $\square$

**Lemma 3.4 (Deterministic Lower Tail of Root Bucket Size).** *Let $K_{\mathrm{total}} = \prod_{t=1}^{D_{\mathrm{tree}}} (2^{b_t})^{2^{D_{\mathrm{tree}}-t}}$ be the total number of possible residue tuples $Y$, and set $L_{\mathrm{target}} = (2^m)^{2^{D_{\mathrm{tree}}}} / K_{\mathrm{total}} = 2^m$ (for $b_1 = \dots = b_{D_{\mathrm{tree}}} = m$). For every fixed choice of labels $\ell$, under the ideal un-aborted measurement distribution,*

$$
\Pr_{Y \mid \ell}\!\left[|\mathcal{B}_Y| \le \frac{1}{8} 2^m\right] \le \frac{1}{8} \left(1 - d_{\mathrm{drop}} 2^{-m}\right)^{-2^{D_{\mathrm{tree}}}}.
$$

*Proof.* $\Pr_{Y \mid \ell}[|\mathcal{B}_Y| \le \frac{1}{8} 2^m] = \sum_{Y : |\mathcal{B}_Y| \le \frac{1}{8} 2^m} \frac{|\mathcal{B}_Y|}{L_0^{2^{D_{\mathrm{tree}}}}} \le \frac{K_{\mathrm{total}} \cdot \frac{1}{8} 2^m}{(2^m - d_{\mathrm{drop}})^{2^{D_{\mathrm{tree}}}}} = \frac{1}{8}(1 - d_{\mathrm{drop}} 2^{-m})^{-2^{D_{\mathrm{tree}}}}$. $\square$

*(Numeric evaluation for CHUNKLOW-SQRT128: for every $D_{\mathrm{tree}} \le D + 1$ and $d_{\mathrm{drop}} \le 4$, since $m \ge 299\sqrt{n}$ and $D \le \sqrt{n}/385$, we have $2^{D_{\mathrm{tree}}} \cdot d_{\mathrm{drop}} \cdot 2^{-m} \le 2^{D + 3 - m} < 2^{-500000}$. Using $(1 - \epsilon)^{-R} \le e^{2\epsilon R}$ for $\epsilon \le 1/2$, we get $(1 - d_{\mathrm{drop}} 2^{-m})^{-2^{D_{\mathrm{tree}}}} < 8/7$, hence $\Pr[|\mathcal{B}_Y| \le \frac{1}{8} 2^m] < 1/7$ uniformly for all $n \ge 2^{22}$.)*

**Lemma 3.5 (Rank-Sum QFT Lower Bound).** *Let $|\psi\rangle = L^{-1/2}\sum_{w=0}^{L-1} e^{2\pi i a_w \theta} |w\rangle$ with integer labels $a_w \in \{0, \dots, M_{\mathrm{qft}} - 1\}$, multiplicity counts $n_a = |\{w : a_w = a\}|$, collision count $C_0 = \sum_a n_a(n_a - 1)$, and $S_r = \{a : n_a > r\}$. Suppose $j^* \in \{0, \dots, M_{\mathrm{qft}} - 1\}$ satisfies $|2\pi a_w (\theta - j^*/M_{\mathrm{qft}})| \le \phi_{\max} < \pi/2$ for all $w$. Reversibly map $|w\rangle \mapsto |a_w\rangle|r_w\rangle$ (where $r_w \in \{0, \dots, n_{a_w}-1\}$ is the rank of $w$ within bin $a_w$), apply exact $\mathrm{QFT}_{M_{\mathrm{qft}}}^\dagger$ to $|a_w\rangle$, and measure it (tracing out $|r_w\rangle$). Then:*

$$
P_{\mathrm{exact}}(\text{measure } j^*) \ge \frac{\cos^2(\phi_{\max})}{M_{\mathrm{qft}} L} \sum_{r=0}^{\infty} |S_r|^2 \ge \frac{\cos^2(\phi_{\max}) \, L}{4 M_{\mathrm{qft}} \lceil 1 + C_0 / L \rceil}.
$$

*Proof.* Conditioned on $|r_w\rangle = |r\rangle$, the amplitude on $|j^*\rangle|r\rangle$ is $(M_{\mathrm{qft}} L)^{-1/2} \sum_{a \in S_r} e^{i\delta_{a,r}}$ with $|\delta_{a,r}| \le \phi_{\max}$, whose real part is at least $\cos(\phi_{\max}) |S_r| / \sqrt{M_{\mathrm{qft}} L}$. Summing squared moduli over $r \ge 0$ gives the first inequality. For the second, note $\sum_{r=0}^\infty |S_r| = \sum_a n_a = L$ and $\sum_{r=0}^\infty (2r+1)|S_r| = \sum_a n_a^2 = L + C_0$. Set $K = \lceil 1 + C_0 / L \rceil \ge (L + C_0)/L$. Then $\sum_{r=K}^\infty |S_r| \le \frac{1}{2K+1}\sum_{r=K}^\infty (2r+1)|S_r| \le \frac{L+C_0}{2K+1} < \frac{L}{2}$, so $\sum_{r=0}^{K-1} |S_r| > L/2$. By Cauchy–Schwarz, $\sum_{r=0}^\infty |S_r|^2 \ge \sum_{r=0}^{K-1} |S_r|^2 \ge \frac{1}{K}\big(\sum_{r=0}^{K-1}|S_r|\big)^2 > \frac{L^2}{4K}$. $\square$

---

## 4. Full Algorithm CHUNKLOW-SQRT128 for $n \ge 2^{22}$

Given $N \ge 2$ with $n = \lceil \log_2 N \rceil \ge 2^{22}$, compute $s_n = \lfloor \sqrt{n} \rfloor \ge 2048$, $\ell_n = \lfloor \log_2 n \rfloor \ge 22$, $D = \lfloor s_n / 385 \rfloor \ge 5$, $m = \lfloor n / (D+1) \rfloor \ge 612{,}352$, and factor $N = 2^a N_{\mathrm{odd}}$ ($N_{\mathrm{odd}}$ odd, $a \ge 0$) by counting trailing zero bits of $N$. Precompile once the $k_{\max} = \lceil \log_2(n + 200) \rceil + 2D + 40$ single-qubit Clifford+T phase words $W_r$ (§2.4). Execute Phases A, B, and C below.

### Phase A: Recovering $s_2 = s \bmod N_{\mathrm{odd}}$

Phase A splits on whether $a \le D m$ (Case 2) or $a > D m$ (Case 1).

#### Case 2: $a \le D m$

Since $2^a N_{\mathrm{odd}} = N > 2^{n-1} \ge 2^{(D+1)m - 1}$, we have $N_{\mathrm{odd}} > 2^{m - 1} \ge 2^{612351}$. Set $b = m - 14$ and chunk count $R_{\mathrm{chunks}} = \lceil n / b \rceil$. Because $n \le (D+1)m + D$ and $m > 100{,}000\,D$ ($D \ge 5$), we have $n/b \le ((D+1)m + D)/(m - 14) = (D+1) + (15D + 14)/(m - 14) < D + 2$, so $R_{\mathrm{chunks}} \le D + 2$.

Initialize $\hat{s}_2 = 0$. For $r = 1, 2, \dots, R_{\mathrm{chunks}}$:
- **Stopping check:** If $r \ge 2$ and $N_{\mathrm{odd}} < 4 \cdot 2^{(r-1)b}$, stop the loop.
- **CRT multiplier:** Set $B_{\mathrm{zero}} = D m \ge a$ and $e = D m - a \ge 0$. Since $\gcd(2, N_{\mathrm{odd}}) = 1$, compute $c \equiv 2^{(r-1)b} \cdot (2^e)^{-1} \pmod{N_{\mathrm{odd}}}$ via the extended Euclidean algorithm. By CRT, compute the unique $M_{\mathrm{mult}} \in \{0, \dots, N-1\}$ satisfying $M_{\mathrm{mult}} \equiv 1 \pmod{2^a}$ and $M_{\mathrm{mult}} \equiv c \pmod{N_{\mathrm{odd}}}$ (when $a = 0$, $M_{\mathrm{mult}} = c$). Because $\gcd(M_{\mathrm{mult}}, 2^a) = \gcd(M_{\mathrm{mult}}, N_{\mathrm{odd}}) = 1$, we have $\gcd(M_{\mathrm{mult}}, N) = 1$, so $M_{\mathrm{mult}}^{-1} \bmod N$ exists.
- **Tree interface:** Every tree in chunk $r$ uses **integer mode** with $D_{\mathrm{tree}} = D$, $m_{\mathrm{leaf}} = m$, $d_{\mathrm{drop}} = 4$ ($L_0 = 2^m - 4$), $b_1 = \dots = b_D = m$. Each raw DCP copy is shifted by $-\hat{s}_2 \bmod N$ (§2.1), its label $\tilde{k}$ is extracted (§2.2), and its transformed leaf label is $\ell = (M_{\mathrm{mult}}^{-1} \cdot \tilde{k}) \bmod N$ (exact uniform on $\{0, \dots, N-1\}$). At the root, every surviving $x \in \mathcal{B}_Y$ has unreduced sum of leaf-reduced labels $K_{\mathrm{root}}(x) = \sum_{i=1}^{2^D} K_i(x_i) = 2^{Dm}\gamma[w] + Y_{\mathrm{offset}}$ (where $0 \le K_i(x_i) < N$ for every leaf $i$, so $0 \le K_{\mathrm{root}}(x) < 2^D N$), and $K_{\mathrm{root}}(x) \equiv \sum_{i,j} (x_i)_j \ell_{i,j} \pmod N$, hence original label sum $\sum_{i,j} (x_i)_j \tilde{k}_{i,j} \equiv M_{\mathrm{mult}}(2^{Dm}\gamma[w] + Y_{\mathrm{offset}}) \pmod N$. Multiplying by the shifted secret $s' = (s - \hat{s}_2) \bmod N$ (which satisfies $s' \equiv s_2^{(r)} := (s_2 - \hat{s}_2) \bmod N_{\mathrm{odd}} \pmod{N_{\mathrm{odd}}}$) gives non-constant phase:

$$
\frac{M_{\mathrm{mult}} \cdot 2^a \cdot 2^e \cdot \gamma[w] \cdot s'}{2^a N_{\mathrm{odd}}} \equiv \frac{(M_{\mathrm{mult}} 2^e \bmod N_{\mathrm{odd}}) \gamma[w] s_2^{(r)}}{N_{\mathrm{odd}}} \equiv \frac{\gamma[w] \cdot u_r}{N_{\mathrm{odd}}} \pmod 1,
$$

where $u_r = (2^{(r-1)b} s_2^{(r)}) \bmod N_{\mathrm{odd}}$. Since $2^{(D+1)m - 1} < N \le 2^n \le 2^{(D+1)m + D}$, $\eta = 2^{Dm}/N$ satisfies $2^{-m - D} \le \eta < 2^{-m + 1}$, so:
  - $U_0 = 1 + (2^m - 5)(1 + \eta) < 1 + (2^m - 5)(1 + 2\cdot 2^{-m}) = 2^m - 2 - 10\cdot 2^{-m} < 2^m - 1$, hence $U_t \le 2^m - 1$ for all $t \le D$ (Lemma 3.3(2)).
  - Because $0 \le K_i(x_i) < N$ at each of the $2^D$ leaves and $Y_{\mathrm{offset}} \ge 0$, every root integer label satisfies $0 \le \gamma[w] = (K_{\mathrm{root}}(x) - Y_{\mathrm{offset}})/2^{Dm} < 2^D N / 2^{Dm} = 2^D / \eta \le 2^{m + 2D} =: M_2$. Set $M_{\mathrm{qft}} = 4 M_2 = 2^{m + 2D + 2} = 2^p$, where $p = m + 2D + 2 < 386\sqrt{n} < n$.
- **Streaming candidate search and verification:** Set $R_{\mathrm{rep}} = 2^{2D + 15} (\ell_n + 1)$ and $K_{\mathrm{test}} = 200 \big(2D + 2(\ell_n + 1) + 30\big)$. Repeat for $i = 1, \dots, R_{\mathrm{rep}}$:
  1. Run one tree. If it aborts or $|\mathcal{B}_Y| \notin [\frac{1}{8} 2^m, 16 \cdot 2^m]$, skip to $i + 1$. Otherwise, reversibly map $|w\rangle|0^p\rangle|0^{q_{\mathrm{reg}}}\rangle \mapsto |0^{q_{\mathrm{reg}}}\rangle|\gamma[w]\rangle|r_w\rangle$ (padding $\gamma[w] < M_2$ with two leading zero qubits to $p$ qubits, using a contiguous QROM on $w$ followed by a sparse-key trie QROM on the distinct $(p+q_{\mathrm{reg}})$-bit keys $(\gamma[w], r_w)$ per §2.3), run $\widetilde{\mathrm{QFT}}_{4M_2}^\dagger$ (§2.4) on the $p$-qubit register, and record outcome $j_i \in \{0, \dots, 4M_2 - 1\}$.
  2. Immediately test $\hat{\theta}_i = j_i / (4M_2)$ using $K_{\mathrm{test}}$ fresh independent trees: on each tree, if it aborts or $|\mathcal{B}_Y| \notin [\frac{1}{8}2^m, 16\cdot 2^m]$, output `REJECT`; otherwise run the compiled $H^{\otimes q}$ verification circuit (§2.4) for $\hat{\theta}_i$.
  3. If at least $\frac{3}{40} K_{\mathrm{test}} = 15\big(2D + 2(\ell_n + 1) + 30\big)$ verification trees output `ACCEPT`, record $\hat{\theta} = \hat{\theta}_i$ and break out of the $i$-loop. (If none accepts after $R_{\mathrm{rep}}$ trials, set $\hat{\theta} = 0$.)
- **Update $\hat{s}_2$:**
  - If $r = 1$: set $\hat{s}_2 \leftarrow \lfloor (\hat{\theta} - 2^{-(m-10)}) N_{\mathrm{odd}} \rfloor \bmod N_{\mathrm{odd}}$.
  - If $r \ge 2$: if $\hat{\theta} \ge 3/4$, set $\hat{u}_{\mathrm{lo}} = 0$; else set $\hat{u}_{\mathrm{lo}} = \max(0, \lfloor (\hat{\theta} - 2^{-(m-10)}) N_{\mathrm{odd}} \rfloor)$. Set $\Delta_s = \lfloor \hat{u}_{\mathrm{lo}} / 2^{(r-1)b} \rfloor$ and update $\hat{s}_2 \leftarrow (\hat{s}_2 + \Delta_s) \bmod N_{\mathrm{odd}}$.

After the $r$-loop ends, Case 2 outputs the $4$-element candidate list $\mathcal{C}_2 = \{(\hat{s}_2 + \nu) \bmod N_{\mathrm{odd}} : \nu \in \{0, 1, 2, 3\}\}$.

**Proof of Case 2 correctness (assuming all Kitaev extractions succeed).**
- *Good-tree probability:* By Lemma 3.4, $\Pr[|\mathcal{B}_Y| \le \frac{1}{8} 2^m] < 1/7$. By Lemma 3.3(1) and Markov's inequality, $\Pr[|\mathcal{B}_Y| > 16\cdot 2^m] \le 1/16$, and $\Pr[\exists \text{ internal node } v \text{ with } |\mathcal{B}_v| > L_{\max} = 2^{D+7}2^m] \le (2^D - 1)2^{-D-7} < 1/128 < 1/32$. By Lemma 3.3(3) and Markov's inequality, $\Pr[C_0/|\mathcal{B}_Y| > 16] \le \frac{\eta \cdot 2^m}{16} < \frac{2}{16} = 1/8$. The leaf-drop abort probability across $2^D$ leaves is at most $2^D \cdot 4 \cdot 2^{-m} < 2^{-500000}$. Summing these five bounds gives $\frac{1}{7} + \frac{1}{16} + \frac{1}{32} + \frac{1}{8} + 2^{-500000} < 0.362$, so a tree is *good* (no abort, $|\mathcal{B}_Y| \in [\frac{1}{8}2^m, 16\cdot 2^m]$, $C_0/|\mathcal{B}_Y| \le 16$) with probability $> 0.63$.
- *QFT discovery:* Set $j^* = \lfloor 4M_2 u_r / N_{\mathrm{odd}} \rceil \bmod (4M_2)$, so $\|u_r/N_{\mathrm{odd}} - j^*/(4M_2)\|_{\mathbb{R}/\mathbb{Z}} \le \frac{1}{8M_2}$. For every $w$, $\gamma[w] < M_2$, so $|2\pi \gamma[w] (u_r/N_{\mathrm{odd}} - j^*/(4M_2))| \le \pi/4$ and $\cos^2(\pi/4) = 1/2$. On a good tree, $L = |\mathcal{B}_Y| \ge 2^m/8$ and $K = \lceil 1 + C_0/L \rceil \le 17$; Lemma 3.5 directly gives $P_{\mathrm{exact}}(j^* \mid \mathrm{good}) \ge \frac{\cos^2(\pi/4)\, L}{4 M_{\mathrm{qft}} K} \ge \frac{(1/2)(2^m/8)}{4 \cdot (4\cdot 2^{m+2D}) \cdot 17} = \frac{1}{4352 \cdot 2^{2D}} > 2^{-2D - 13}$. Subtracting compilation error $2^{-2D-35}$ (Lemma 2.2) and multiplying by $0.63$, each tree outputs $j^*$ with unconditional probability $> 0.63(2^{-2D-13} - 2^{-2D-35}) > 2^{-2D-14}$. Over $R_{\mathrm{rep}} = 2^{2D + 15}(\ell_n + 1)$ independent trees, the probability that $j^*$ never appears is at most $(1 - 2^{-2D-14})^{R_{\mathrm{rep}}} \le e^{-2(\ell_n+1)} < 1/n^2$ (since $e^2 > 4$ and $2^{\ell_n+1} > n$).
- *Verification discrimination:* For $\hat{\theta} = j^*/(4M_2)$, on every good tree $|\text{phase error}| \le \pi/4$, so $P_{\mathrm{exact}}(\text{accept}) = \frac{L}{2^q} |\frac{1}{L}\sum e^{i\delta_w}|^2 \ge \frac{1}{2}\cos^2(\pi/4) = \frac{1}{4}$. Subtracting $2^{-2D-35}$ and multiplying by $0.63$ gives unconditional acceptance probability $\ge 0.63(\frac{1}{4} - 2^{-2D-35}) > 0.15 > 1/8$. Conversely, for any wrong candidate with $\|\delta\|_{\mathbb{R}/\mathbb{Z}} = \|u_r/N_{\mathrm{odd}} - \hat{\theta}\|_{\mathbb{R}/\mathbb{Z}} \ge 2^{-(m-10)}$, let $\mathcal{G}_{\mathrm{ok}}(\ell)$ be the set of residue tuples $Y$ triggering no leaf drop, no intermediate cap abort, and satisfying $|\mathcal{B}_Y| \in [\frac{1}{8}2^m, 16\cdot 2^m]$. Because intermediate aborts depend deterministically on $(\ell, Y)$, every $Y \in \mathcal{G}_{\mathrm{ok}}(\ell)$ occurs with actual probability $\Pr[\text{no leaf drop}] \cdot |\mathcal{B}_Y|/L_0^{2^D} \le |\mathcal{B}_Y|/L_0^{2^D}$, and for $Y \in \mathcal{G}_{\mathrm{ok}}(\ell)$, $P_{\mathrm{exact}}(\mathrm{accept}) \le Z(\ell, Y)/|\mathcal{B}_Y| \le 8 Z(\ell, Y)/2^m$, while $Z(\ell, Y) \ge 0$ everywhere. Since $M_0 = \lfloor 1/\eta \rfloor \ge 2^{m-1} - 1 \ge 2^{m-2}$, Lemma 3.3(3) gives unconditional expected exact acceptance probability at most $\mathbb{E}^{\mathrm{ideal}}_{\ell, Y}[8 Z(\ell, Y)/2^m] \le \frac{8}{2^m}\big(1 + \frac{2^m}{2^{m-1} \cdot 2^{-(m-10)}}\big) = 8\cdot 2^{-m} + \frac{16}{1024} < 0.016$; adding compilation error $2^{-2D-35}$ yields unconditional false-accept probability $< 0.025 = 1/40$. Since the threshold $3/40 = 0.075$ is at distance $\ge 1/20$ from both $1/8$ and $1/40$, Hoeffding's inequality bounds the error probability on any fixed candidate by $\exp(-2 K_{\mathrm{test}} (1/20)^2) = \exp(-2D - 2(\ell_n+1) - 30)$. Union-bounding over all $\le R_{\mathrm{rep}} = 2^{2D+15}(\ell_n+1)$ candidates (using $(2/e)^{2D} < 1$, $(\ell_n+1) e^{-(\ell_n+1)} < 1$, $e^{-(\ell_n+1)} < 2^{-(\ell_n+1)} < 1/n$, and $2^{15} e^{-30} < 2^{-28}$) gives failure probability $\le 2^{15} e^{-30} \cdot (\ell_n+1) e^{-2(\ell_n+1)} < 2^{-28} / n$ per chunk.
- *Chunk invariant:* Assuming every chunk's accepted $\hat{\theta}$ satisfies $\|u_r/N_{\mathrm{odd}} - \hat{\theta}\|_{\mathbb{R}/\mathbb{Z}} < 2^{-(m-10)}$:
  - After $r = 1$: $s_2^{(2)} = (s_2 - \hat{s}_2) \bmod N_{\mathrm{odd}} \in [0, 2^{-(m-11)} N_{\mathrm{odd}} + 1)$. Since $N_{\mathrm{odd}} > 2^{m-1}$, $1 < 2^{-(m-11)} N_{\mathrm{odd}}$ and $2^{-(m-11)} N_{\mathrm{odd}} + 1 < 2^{-(m-12)} N_{\mathrm{odd}} = \frac{1}{4} N_{\mathrm{odd}}/2^b < \frac{1}{2} N_{\mathrm{odd}}/2^b$.
  - For $r \ge 2$, suppose $0 \le s_2^{(r)} < \frac{1}{2} N_{\mathrm{odd}} / 2^{(r-1)b}$ (so $u_r = 2^{(r-1)b} s_2^{(r)} \in [0, \frac{1}{2} N_{\mathrm{odd}})$ without wraparound). Since $2^{-(m-10)} < 1/4$, the clamping rule ensures $\hat{u}_{\mathrm{lo}} \le u_r < \hat{u}_{\mathrm{lo}} + 2^{-(m-11)} N_{\mathrm{odd}} + 1$ in $\mathbb{Z}$. Subtracting $2^{(r-1)b} \Delta_s \in (\hat{u}_{\mathrm{lo}} - 2^{(r-1)b}, \hat{u}_{\mathrm{lo}}]$ yields $0 \le s_2^{(r+1)} = s_2^{(r)} - \Delta_s < 1 + \frac{2^{-(m-11)} N_{\mathrm{odd}}}{2^{(r-1)b}} = 1 + \frac{1}{8}\frac{N_{\mathrm{odd}}}{2^{rb}}$. If $\frac{N_{\mathrm{odd}}}{2^{rb}} \ge 4$, then $1 \le \frac{1}{4}\frac{N_{\mathrm{odd}}}{2^{rb}}$, so $s_2^{(r+1)} < \frac{3}{8}\frac{N_{\mathrm{odd}}}{2^{rb}} < \frac{1}{2}\frac{N_{\mathrm{odd}}}{2^{rb}}$, preserving the invariant. If $\frac{N_{\mathrm{odd}}}{2^{rb}} < 4$, then $s_2^{(r+1)} < 1.5$ (so $s_2^{(r+1)} \in \{0, 1\} \subset \{0,1,2,3\}$) and the loop halts.
  - Since $2^{R_{\mathrm{chunks}} b} \ge 2^n \ge N_{\mathrm{odd}}$, the loop terminates within $\le D + 2$ chunks with $s_2 \in \mathcal{C}_2$ except with probability $\le (D + 2)(1/n^2 + 2^{-28}/n) < 2/n < 2^{-21}$.

#### Case 1: $a > D m$

Here $N_{\mathrm{odd}} = N/2^a \le 2^n / 2^{Dm + 1} \le 2^{(D+1)m + D - Dm - 1} = 2^{m + D - 1}$.
- If $N_{\mathrm{odd}} = 1$, output $\mathcal{C}_2 = \{0\}$ immediately.
- If $3 \le N_{\mathrm{odd}} \le 2^{m + D - 1}$: write $a = q_a m + r_a$ where $q_a = \lfloor a / m \rfloor \in \{D, D + 1\}$ (since $Dm < a \le n \le (D+1)m + D < (D+2)m$) and $r_a = a - q_a m \in \{0, 1, \dots, m - 1\}$. Compute Bezout integers $u_B, v_B$ with $u_B N_{\mathrm{odd}} + v_B 2^a = 1$. Then $\frac{\tilde{k} s}{2^a N_{\mathrm{odd}}} \equiv \frac{k_1 s_1}{2^a} + \frac{k_2 s_2}{N_{\mathrm{odd}}} \pmod 1$, where $k_1 = (\tilde{k} u_B) \bmod 2^a$ and $k_2 = (\tilde{k} v_B) \bmod N_{\mathrm{odd}}$ are independent and uniform on $\mathbb{Z}/2^a\mathbb{Z}$ and $\mathbb{Z}/N_{\mathrm{odd}}\mathbb{Z}$ by CRT.

  Define a **Case-1 root-state trial** as follows (carrying the independent $k_2$ sums modulo $N_{\mathrm{odd}}$ classically alongside every $k_1$ label, summing $\gamma_{2,\mathrm{out}}[w] = (\gamma_{2,L}[u_{\mathrm{out}}[w]] + \gamma_{2,R}[v_{\mathrm{out}}[w]]) \bmod N_{\mathrm{odd}}$ at each merge without touching $k_2$ in any residue measurement):
  - *Subcase $r_a = 0$ ($a = q_a m$):* Run a single depth-$q_a$ tree $T_A$ in **power-of-two mode** on $k_1 \in \mathbb{Z}/2^a\mathbb{Z}$ ($M_{\mathrm{mod}} = 2^a$, $D_{\mathrm{tree}} = q_a$, $m_{\mathrm{leaf}} = m$, $d_{\mathrm{drop}} = 1$, $b_1 = \dots = b_{q_a} = m$). All $a = q_a m$ bits of $k_1$ are zeroed; if $T_A$ aborts or $|\mathcal{B}_A| \notin [\frac{1}{8}2^m, 16\cdot 2^m]$, return `ABORT`, else return $|\psi_{\mathrm{root}}\rangle$ with $\mathcal{B}_{\mathrm{root}} = \mathcal{B}_A$.
  - *Subcase $1 \le r_a \le m - 1$:* Run two independent depth-$q_a$ trees $T_A$ and $T_B$ in **power-of-two mode** on $k_1 \in \mathbb{Z}/2^a\mathbb{Z}$ ($m_{\mathrm{leaf}} = m$, $d_{\mathrm{drop}} = 1$, $b_1 = \dots = b_{q_a} = m$). Both $T_A$ and $T_B$ zero $q_a m$ low bits of $k_1$, leaving $k_1$-residues $\gamma_{1,A}[u], \gamma_{1,B}[v] \in \mathbb{Z}/2^{r_a}\mathbb{Z}$ with the same weight $2^{q_a m}$. If either tree aborts or $|\mathcal{B}_A| \notin [\frac{1}{8}2^m, 16\cdot 2^m]$ or $|\mathcal{B}_B| \notin [\frac{1}{8}2^m, 16\cdot 2^m]$, abort and reset. Otherwise, **slice $T_B$** to size $\Theta(2^{r_a})$: let $L_B = |\mathcal{B}_B|$ and $R = 2^{r_a} \ge 2$.
    - If $L_B < R$, keep $T'_B = T_B$ ($L'_B = L_B$; note $r_a \le m - 1 \implies R \le 2^{m-1}$, so $L'_B \ge \frac{1}{8}2^m \ge \frac{1}{4}R$ and $L'_B < R$).
    - If $L_B \ge R$, set $B_{\mathrm{slice}} = \lfloor L_B / R \rfloor \ge 1$ and partition $\{0, \dots, L_B - 1\}$ into $B_{\mathrm{slice}}$ contiguous intervals $I_0, \dots, I_{B_{\mathrm{slice}}-1}$ of sizes $\lfloor L_B/B_{\mathrm{slice}} \rfloor$ or $\lceil L_B/B_{\mathrm{slice}} \rceil$. Since $B_{\mathrm{slice}} \le L_B/R < B_{\mathrm{slice}} + 1$, every block size satisfies $R \le \lfloor L_B/B_{\mathrm{slice}} \rfloor \le \lceil L_B/B_{\mathrm{slice}} \rceil \le 2R$ (as $L_B/B_{\mathrm{slice}} < \frac{B_{\mathrm{slice}}+1}{B_{\mathrm{slice}}} R \le 2R$ and $2R \in \mathbb{Z}$). Load the block index $\mathrm{blk}[v] \in \{0,\dots,B_{\mathrm{slice}}-1\}$ via a size-$L_B$ contiguous QROM (§2.3), measure $\mathrm{blk}[v]$ to obtain $z$ (resetting the measured ancilla), reversibly subtract $\min(I_z)$ from $|v\rangle$, and restrict the classical arrays $\gamma_{1,B}, \gamma_{2,B}$ to $I_z$ re-indexed by $v - \min(I_z)$, yielding sliced state $T'_B$ of size $L'_B = |I_z| \in [R, 2R]$.

    In both slicing cases, $L'_B \in [\frac{1}{4} 2^{r_a}, 2\cdot 2^{r_a}]$ deterministically. Now perform one final merge node (§3.1, zeroing $r_a$ bits) on $(T_A, T'_B)$ by measuring $y_{\mathrm{top}} = (\gamma_{1,A}[u] + \gamma_{1,B}[v]) \bmod 2^{r_a}$ (applying the same hard cap $L_{\max} = 2^{D+7} 2^m$). This zeroes all $q_a m + r_a = a$ bits of $k_1$. If the top merge aborts or $|\mathcal{B}_{\mathrm{root}}| \notin [\frac{1}{256} 2^m, 512 \cdot 2^m]$, return `ABORT`; else return $|\psi_{\mathrm{root}}\rangle$.

  In both subcases, whenever a Case-1 trial succeeds without abort, $s_1$ cancels identically from the phase, $|\mathcal{B}_{\mathrm{root}}| \in [\frac{1}{256} 2^m, 512 \cdot 2^m]$, and the root state is $|\mathcal{B}_{\mathrm{root}}|^{-1/2}\sum_w e^{2\pi i \gamma_2[w] s_2 / N_{\mathrm{odd}}} |w\rangle$. Set $M_1 = 2^{\lceil \log_2 N_{\mathrm{odd}} \rceil} \in [N_{\mathrm{odd}}, 2N_{\mathrm{odd}})$ and $M_{\mathrm{qft}} = 4M_1 = 2^{p_1}$ ($p_1 = \lceil \log_2 N_{\mathrm{odd}} \rceil + 2 \le m + D + 1 < n$).

  Set $R_{c1} = 2^{D + 20}(\ell_n + 1)$ and $K_{c1} = 1300 \big(D + 2(\ell_n + 1) + 30\big)$. Run streaming search for $i = 1, \dots, R_{c1}$:
  1. Run one Case-1 trial; if it returns `ABORT`, skip. Otherwise map $|w\rangle|0^{p_1}\rangle|0^{q_{\mathrm{reg}}}\rangle \mapsto |0^{q_{\mathrm{reg}}}\rangle|\gamma_2[w]\rangle|r_w\rangle$ (padding $\gamma_2[w] < M_1$ with two leading zero qubits to $p_1$ qubits, via contiguous QROM + sparse-key trie QROM per §2.3), apply $\widetilde{\mathrm{QFT}}_{4M_1}^\dagger$, obtain $j_i$, and round $\hat{s}_{2,i} = \lfloor N_{\mathrm{odd}} j_i / (4M_1) + 1/2 \rfloor \bmod N_{\mathrm{odd}}$.
  2. Test $\hat{s}_{2,i}$ with $K_{c1}$ fresh independent Case-1 trials using the $H^{\otimes q}$ verification circuit for $\hat{\theta} = \hat{s}_{2,i}/N_{\mathrm{odd}}$ (outputting `REJECT` on any `ABORT`). If at least $\frac{3}{100} K_{c1} = 39\big(D + 2(\ell_n + 1) + 30\big)$ accept, set $\mathcal{C}_2 = \{\hat{s}_{2,i}\}$ and break. (If none accepts after $R_{c1}$ trials, default $\mathcal{C}_2 = \{0\}$.)

  *Correctness of Case 1:* For $r_a = 0$, $T_A$ alone succeeds with $|\mathcal{B}_A| \in [\frac{1}{8}2^m, 16\cdot 2^m]$ with probability $> 1 - (\frac{1}{7} + \frac{1}{16} + \frac{1}{32} + 2^{-500000}) > 0.76$ (since $T_A$ has $\le 2^{D+1}-1$ internal nodes, cap-abort prob $\le (2^{D+1}-1)2^{-D-7} < 1/64 < 1/32$), and $C_{0,k_2}/L \le 8L/N_{\mathrm{odd}}$ holds with conditional probability $\ge 7/8$, so good-trial probability is $> 0.63 > 1/8$. For $1 \le r_a \le m - 1$, bound the six bad events:
  1. $T_A$ aborts or $|\mathcal{B}_A| \notin [\frac{1}{8}2^m, 16\cdot 2^m]$: by Lemma 3.3(1)–(2), Lemma 3.4, and Markov's inequality, probability $\le \frac{1}{7} + \frac{1}{16} + \frac{1}{32} + 2^{-500000} < 0.237$.
  2. $T_B$ aborts or $|\mathcal{B}_B| \notin [\frac{1}{8}2^m, 16\cdot 2^m]$: identical bound $< 0.237$.
  3. Let $C_{0,B'}$ be the $k_1$-collision count inside the sliced block $T'_B$. Under the slice measurement $P(z \mid T_B) = L'_B(z)/L_B$, $\mathbb{E}_{z \mid T_B}[C_{0,B'(z)}/L'_B(z)] = L_B^{-1}\sum_z C_{0,B'(z)} \le C_{0,B}/L_B$ since blocks are disjoint. By abort-monotonicity on $T_B$ and Lemma 3.3(4), $\mathbb{E}[(C_{0,B'}/L'_B)\mathbf{1}[T_B \text{ un-aborted}]] \le (U_{q_a}-1)/2^{r_a} < 2^m/2^{r_a} < 2^m$, so Markov gives $\Pr[T_B \text{ un-aborted and } C_{0,B'}/L'_B > 16\cdot 2^m] < 1/16 = 0.0625$.
  4. Conditioned on good un-aborted $(T_A, T'_B)$, we have $L_A \ge \frac{1}{8}2^m$ and $L'_B \ge \frac{1}{4}2^{r_a}$, so $L_A L'_B / 2^{r_a} \ge \frac{1}{32}2^m$, and $\Pr_{y_{\mathrm{top}} \mid T_A, T'_B}[N_{y_{\mathrm{top}}} \le \frac{1}{256}2^m] \le \frac{2^{r_a} \cdot \frac{1}{256}2^m}{L_A L'_B} \le 1/8 = 0.125$.
  5. Fix any un-aborted $T'_B$ with $L'_B \le 2\cdot 2^{r_a}$ and $C_{0,B'}/L'_B \le 16\cdot 2^m$. Over the independent randomness $(k_{1,A}, Y_A, y_{\mathrm{top}})$ of $T_A$ and the top merge, each un-aborted outcome $(Y_A, y_{\mathrm{top}})$ has probability at most its ideal un-aborted probability $N_{y_{\mathrm{top}}} / (L_0^{2^{q_a}} L'_B)$ (the $|\mathcal{B}_A|$ factor cancels). Expanding $\mathbb{E}^{\mathrm{ideal}}[N_{y_{\mathrm{top}}} \mid T'_B] = (L_0^{2^{q_a}} L'_B)^{-1} \sum_{x_A, x'_A} \sum_{v, v' \in \mathcal{B}'_B} \Pr_{k_{1,A}}[Y_A(x_A)=Y_A(x'_A), \gamma_{1,A}(x_A)-\gamma_{1,A}(x'_A) \equiv \gamma_{1,B}(v')-\gamma_{1,B}(v) \pmod{2^{r_a}}]$, the diagonal $x_A = x'_A$ contributes $(L'_B + C_{0,B'})/L'_B = 1 + C_{0,B'}/L'_B$, and by Lemma 3.2(3) every off-diagonal $x_A \neq x'_A$ gives exact factor $2^{-r_a} \Pr[Y_A(x_A)=Y_A(x'_A)]$, summing to $(L'_B/2^{r_a})(U_{q_a}-1) < (L'_B/2^{r_a}) 2^m$. Hence $\mathbb{E}[N_{y_{\mathrm{top}}}\mathbf{1}[T_A \text{ un-aborted}] \mid T'_B] < 1 + 16\cdot 2^m + 2\cdot 2^m < 19\cdot 2^m$, so Markov gives $\Pr[T_A \text{ un-aborted and } N_{y_{\mathrm{top}}} > 512\cdot 2^m \mid T'_B] < 19/512 < 0.038$.
  6. Because all $k_2$ labels across $T_A$ and $T_B$ are completely independent of all $k_1$ labels, all tree/slice residues, and all aborts, conditioned on any un-aborted $\mathcal{B}_{\mathrm{root}}$ of size $L$, any two distinct surviving tuples $(x_A, x_B) \neq (x'_A, x'_B)$ in $\mathcal{B}_{\mathrm{root}}$ differ in at least one leaf coordinate of $T_A$ or $T_B$, so $\gamma_2(x_A, x_B) - \gamma_2(x'_A, x'_B)$ is exactly uniform on $\mathbb{Z}/N_{\mathrm{odd}}\mathbb{Z}$. Hence $\mathbb{E}_{k_2}[C_{0,k_2}/L \mid \mathcal{B}_{\mathrm{root}}] = (L-1)/N_{\mathrm{odd}} < L/N_{\mathrm{odd}}$, so Markov gives $\Pr[C_{0,k_2}/L > 8 L / N_{\mathrm{odd}} \mid \mathcal{B}_{\mathrm{root}}] < 1/8 = 0.125$.

  Summing all six bounds gives $0.237 + 0.237 + 0.0625 + 0.125 + 0.038 + 0.125 < 0.825$, so a Case-1 trial is *good* (no abort, $L = |\mathcal{B}_{\mathrm{root}}| \in [\frac{1}{256}2^m, 512\cdot 2^m]$, and $C_{0,k_2}/L \le 8L/N_{\mathrm{odd}}$) with probability $> 0.17 > 1/8$. On every good trial, $N_{\mathrm{odd}} \le 2^{m + D - 1}$ and $L \ge 2^{m - 8}$ give $N_{\mathrm{odd}}/L \le 2^{D + 7}$ uniformly for every $N$ in Case 1, and $K = \lceil 1 + C_{0,k_2}/L \rceil \le 2 + 8L/N_{\mathrm{odd}}$. Lemma 3.5 with $j^* = \lfloor 4M_1 s_2 / N_{\mathrm{odd}} \rceil$ ($\cos^2(\pi/4) = 1/2$) yields $P_{\mathrm{exact}}(j^* \mid \mathrm{good}) \ge \frac{L}{32 M_1 K} \ge \frac{1}{64(2 N_{\mathrm{odd}}/L + 8)} \ge \frac{1}{64(2^{D+8} + 8)} > 2^{-D - 15}$ (since $8 < 2^D$ for $D \ge 5$, giving $64(256+1)2^D = 16448\cdot 2^D < 2^{D+15}$). Because $|N_{\mathrm{odd}} j^*/(4M_1) - s_2| \le N_{\mathrm{odd}}/(8M_1) \le 1/8 < 1/2$, $j^*$ rounds uniquely to $s_2$. Unconditionally each trial outputs $s_2$ with probability $> \frac{1}{8}(2^{-D-15} - 2^{-2D-35}) > 2^{-D-19}$, so $R_{c1} = 2^{D+20}(\ell_n+1)$ trials miss $s_2$ with probability $\le e^{-2(\ell_n+1)} < 1/n^2$. In verification, $\hat{s}_2 = s_2$ has zero phase error on every good trial ($P_{\mathrm{exact}}(\mathrm{accept}) > 1/2$), giving unconditional accept probability $\ge \frac{1}{8}(\frac{1}{2} - 2^{-2D-35}) > 0.06 > 1/20 = 0.05$; any $\hat{s}_2 \neq s_2$ has $\mathbb{E}_{k_2}[e^{2\pi i(\gamma_2(x)-\gamma_2(x'))(s_2-\hat{s}_2)/N_{\mathrm{odd}}} \mid \mathcal{B}_{\mathrm{root}}] = 0$ identically, so on every accepted trial ($L \ge 2^{m-8}$) $\mathbb{E}_{k_2}[P_{\mathrm{exact}}(\mathrm{accept}) \mid \mathcal{B}_{\mathrm{root}}] \le 1/L \le 256\cdot 2^{-m}$, giving unconditional false-accept probability $\le 256\cdot 2^{-m} + 2^{-2D-35} < 1/100 = 0.01$. Threshold $3/100 = 0.03$ has gap $\ge 1/50 = 0.02$ from both $0.05$ and $0.01$, so Hoeffding gives error $\le R_{c1} \exp(-2 K_{c1} (1/50)^2) \le 2^{D+20}(\ell_n+1) e^{-D - 2(\ell_n+1) - 30} < 2^{-20}/n$ (using $(2/e)^D < 1$, $(\ell_n+1)e^{-(\ell_n+1)} < 1$, $e^{-(\ell_n+1)} < 1/n$, and $2^{20} e^{-30} < 2^{-23}$). Thus total Case 1 failure probability is $< 1/n^2 + 2^{-20}/n < 2^{-21}$.

### Phase B: Recovering $t \in \mathbb{Z}/2^a\mathbb{Z}$ for Each Candidate in $\mathcal{C}_2$

If $a = 0$, set $\mathcal{C}_{\mathrm{full}} = \mathcal{C}_2$ and proceed to Phase C. Otherwise ($a \ge 1$), for each $c \in \mathcal{C}_2$ (at most $4$ candidates), run the following bottom-up loop to produce a full candidate $\tilde{s}_c$:

Initialize $a_{\mathrm{rem}} = a$, $\hat{s}_{\mathrm{run}} = c$. Set $R_{s1} = 1200(\ell_n + 1)$ and $K_{s1} = 104(\ell_n + 1) + 1520$ (exact multiple of $8$). While $a_{\mathrm{rem}} > 0$:
- Set $q_2 = \lfloor (a_{\mathrm{rem}} - 1)/m \rfloor \in \{0, 1, \dots, D + 1\}$ and $c_1 = a_{\mathrm{rem}} - q_2 m \in \{1, \dots, m\}$, so $B_{\mathrm{root}} = q_2 m = a_{\mathrm{rem}} - c_1$ and $M_{\mathrm{rem}} = 2^{c_1}$.
- Every tree uses **power-of-two mode** with $M_{\mathrm{mod}} = 2^{a_{\mathrm{rem}}}$, $D_{\mathrm{tree}} = q_2 \le D + 1$, $m_{\mathrm{leaf}} = m$, $d_{\mathrm{drop}} = 1$ ($L_0 = 2^m - 1$), $b_1 = \dots = b_{q_2} = m$. Each raw DCP copy is shifted by $-\hat{s}_{\mathrm{run}} \bmod N$ (§2.1), its label $\tilde{k}$ is extracted (§2.2), and its leaf label is $\ell = \tilde{k} \bmod 2^{a_{\mathrm{rem}}}$ (exact uniform on $\mathbb{Z}/2^{a_{\mathrm{rem}}}\mathbb{Z}$ since $2^{a_{\mathrm{rem}}} \mid N$). Whenever $c = s_2$ and all previous chunks of $t$ were exact, the shifted secret is $N_{\mathrm{odd}} \cdot 2^{a - a_{\mathrm{rem}}} \cdot t_{\mathrm{rem}}$, so the phase is $\tilde{k} N_{\mathrm{odd}} 2^{a - a_{\mathrm{rem}}} t_{\mathrm{rem}} / (2^a N_{\mathrm{odd}}) \equiv \ell t_{\mathrm{rem}} / 2^{a_{\mathrm{rem}}} \pmod 1$. At the root (depth $q_2$), $q_2 m = a_{\mathrm{rem}} - c_1$ low bits are zeroed, so the phase is exactly $\gamma[w] \cdot t_{\mathrm{lo}} / 2^{c_1}$ where $t_{\mathrm{lo}} = t_{\mathrm{rem}} \bmod 2^{c_1} \in \{0, \dots, 2^{c_1}-1\}$.
- Run streaming search for $i = 1, \dots, R_{s1}$:
  1. Run one tree; if aborted or $|\mathcal{B}_Y| \notin [\frac{1}{8}2^m, 16\cdot 2^m]$, skip. Otherwise map $|w\rangle|0^{c_1}\rangle|0^{q_{\mathrm{reg}}}\rangle \mapsto |0^{q_{\mathrm{reg}}}\rangle|\gamma[w]\rangle|r_w\rangle$ (via contiguous QROM + sparse-key trie QROM per §2.3), apply $\widetilde{\mathrm{QFT}}_{2^{c_1}}^\dagger$, and record outcome $\hat{t}_i \in \{0, \dots, 2^{c_1}-1\}$.
  2. Test $\hat{t}_i$ with $K_{s1}$ fresh trees using the $H^{\otimes q}$ verification circuit for $\hat{\theta} = \hat{t}_i / 2^{c_1}$. If at least $K_{s1}/8 = 13(\ell_n + 1) + 190$ accept, record $\hat{t}_{\mathrm{lo}} = \hat{t}_i$ and break. (Default $0$ if none accepts.)
- Update $\hat{s}_{\mathrm{run}} \leftarrow (\hat{s}_{\mathrm{run}} + N_{\mathrm{odd}} \cdot 2^{a - a_{\mathrm{rem}}} \cdot \hat{t}_{\mathrm{lo}}) \bmod N$ and $a_{\mathrm{rem}} \leftarrow a_{\mathrm{rem}} - c_1 = q_2 m$.

When $a_{\mathrm{rem}} = 0$, record $\tilde{s}_c = \hat{s}_{\mathrm{run}}$ in $\mathcal{C}_{\mathrm{full}}$.

*Correctness of Phase B (when $c = s_2$ and Kitaev succeeds):* By Lemma 3.3(2),(4), $U_t \le 2^m - 1$ for all $t \le q_2$, and $\mathbb{E}[C_0 / |\mathcal{B}_Y|] \le (2^m - 2)/2^{c_1}$. A tree is good ($|\mathcal{B}_Y| \in [\frac{1}{8}2^m, 16\cdot 2^m]$, no internal node exceeds $L_{\max} = 2^{D+7}2^m$, no leaf drop, and $C_0/|\mathcal{B}_Y| \le 8\cdot 2^m/2^{c_1}$) with probability $> 1 - (\frac{1}{7} + \frac{1}{16} + \frac{1}{32} + \frac{1}{8} + 2^{-500000}) > 0.63$ (including $q_2 = 0$, where $|\mathcal{B}_Y| = 2^m - 1$ always and only $C_0$ and leaf drop apply). On a good tree, $K = \lceil 1 + C_0/L \rceil \le 2 + 8\cdot 2^m/2^{c_1} \le 10\cdot 2^m/2^{c_1}$. Because $t_{\mathrm{lo}}/2^{c_1}$ is an exact grid point of $\mathrm{QFT}_{2^{c_1}}^\dagger$ ($\phi_{\max} = 0$, $\cos(0) = 1$), Lemma 3.5 gives $P_{\mathrm{exact}}(t_{\mathrm{lo}}) \ge \frac{L}{4 \cdot 2^{c_1} K} \ge \frac{2^m / 8}{4 \cdot 2^{c_1} \cdot (10\cdot 2^m / 2^{c_1})} = \frac{1}{320}$. Unconditionally each tree outputs $t_{\mathrm{lo}}$ with probability $> 0.63(\frac{1}{320} - 2^{-2D-35}) > \frac{1}{600}$, so $R_{s1} = 1200(\ell_n + 1)$ misses $t_{\mathrm{lo}}$ with probability $\le e^{-2(\ell_n+1)} < 1/n^2$. In verification, $\hat{t} = t_{\mathrm{lo}}$ accepts with probability $\ge 0.63(\frac{1}{2} - 2^{-2D-35}) > 1/4$; any $\hat{t} \neq t_{\mathrm{lo}}$ has $\mathbb{E}[Z] = 1$ by Lemma 3.3(4), hence by abort-monotonicity unconditional false-accept probability $\le 8\cdot 2^{-m} + 2^{-2D-35} < 1/100$. Threshold $1/8 = 0.125$ has gap $> 1/10$ from both $1/4$ and $1/100$, so Hoeffding gives error $\le R_{s1} e^{-2 K_{s1} (1/10)^2} < 1200(\ell_n+1) e^{-2(\ell_n+1) - 30} < 2^{-30}/n$ per chunk. Since $a \le n \le (D+1)m + D$, there are at most $D + 2$ chunks; the total Phase B failure probability for the true $c = s_2$ is at most $(D + 2)(1/n^2 + 2^{-30}/n) < 2/n < 2^{-21}$.

### Phase C: Final Exact Verification of $\mathcal{C}_{\mathrm{full}}$

For each candidate $\tilde{s} \in \mathcal{C}_{\mathrm{full}}$ (at most $4$ candidates), run $10$ independent shift tests using $10$ fresh copies of $\rho_s$ (controlled subtraction of $\tilde{s} \bmod N$ and $X$-basis measurement, as in §1). Output the first $\tilde{s}$ passing all $10$ tests (or $0$ if none passes). The true $s$ passes with probability $1$; each wrong candidate passes with probability $2^{-10}$, giving union-bound error $\le 3 \cdot 2^{-10} < 0.003$.

---

## 5. Joint Correctness, Resource Accounting, Growth Indices, and Error Tolerance

### 5.1 Unconditional Full-Secret Success Probability

For $n < 2^{22}$, §1 guarantees success probability $> 3/4$. For $n \ge 2^{22}$, first bound total acquired copies $Q_{\max}(n)$ deterministically across all execution branches (using $D + 2 \le \sqrt{n}$, $m < 385\sqrt{n}$, $\ell_n + 1 \le 2\log_2 n$, and $2D + 2(\ell_n+1) + 30 \le 2\sqrt{n}$):
- **Phase A (Case 2):** at most $(D+2) \cdot R_{\mathrm{rep}} \cdot (1 + K_{\mathrm{test}}) \cdot 2^D m$ copies:
  $$(D+2) \cdot 2^{2D+15}(\ell_n+1) \cdot \big(1 + 200(2D + 2(\ell_n+1) + 30)\big) \cdot 2^D m \le 2^{3D + 35} n^{3/2} (\ell_n + 1) < 2^{3D + 35} n^2.$$
- **Phase A (Case 1):** at most $R_{c1} \cdot (1 + K_{c1}) \cdot 2 \cdot 2^{D+1} m = O(2^{2D} n \log n) < 2^{3D + 30} n^2$ copies.
- **Phase B:** at most $4(D+2) \cdot R_{s1} \cdot (1 + K_{s1}) \cdot 2^{D+1} m = O(2^D n \log^2 n) < 2^{3D + 30} n^2$ copies.
- **Phase C:** at most $40$ copies.

Summing all phases (Case 1 and Case 2 are mutually exclusive), on every execution branch:

$$
Q(N, s) \le 2^{3D + 36} n^2.
$$

By §2.2, each acquired copy fails Kitaev extraction with probability $< 4(n+2) \cdot 2^{-3D} n^{-3} \cdot 2^{-86}$. By the union bound over all $\le 2^{3D+36} n^2$ acquired copies, the probability that *any* Kitaev extraction fails across the entire run is at most

$$
2^{3D + 36} n^2 \cdot 4(n+2) \cdot 2^{-3D} n^{-3} \cdot 2^{-86} = \frac{4(n+2)}{n} \cdot 2^{-50} < 2^{-47} < 0.001.
$$

Adding the conditional failure probabilities of Phase A ($< 2^{-21}$ in Case 2, $< 2^{-21}$ in Case 1), Phase B ($< 2^{-21}$), and Phase C ($< 0.003$) gives total failure probability $< 0.001 + 2^{-20} + 0.003 < 0.01$. Hence for every $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$, CHUNKLOW-SQRT128 recovers the entire $s$ with unconditional probability $> 3/4 > 2/3$.

### 5.2 Joint Branchwise Resource Bounds

Every bound below holds deterministically on every execution branch (including all aborts, retries, resets, and discarded copies) for $n \ge 2^{22}$, and with enlarged absolute constants for $n < 2^{22}$:

1. **Acquired source copies $Q(N, s) = O(2^{(1/128)\sqrt{n}})$:** From §5.1, $Q(N, s) \le 2^{3D + 36} n^2$. Since $D \le \sqrt{n}/385$, we have $3D \le \frac{3}{385}\sqrt{n} = (\frac{1}{128} - \frac{1}{49280})\sqrt{n}$. Using the elementary Taylor inequality $e^y > y^4 / 24$ for $y = (\ln 2)\sqrt{n}/49280 > 0$, we obtain $2^{\sqrt{n}/49280} > \frac{(\ln 2)^4}{24 \cdot 49280^4} n^2$, so $n^2 \cdot 2^{-\sqrt{n}/49280} < 24(49280/\ln 2)^4 < 2^{70}$ for every $n \ge 1$. Therefore
   $$Q(N, s) \le 2^{36} \cdot 2^{(1/128)\sqrt{n}} \cdot \big(n^2 \cdot 2^{-\sqrt{n}/49280}\big) < 2^{106} \cdot 2^{(1/128)\sqrt{n}} = O\!\left(2^{(1/128)\sqrt{n}}\right).$$
2. **Peak quantum workspace $S_Q(N, s) = O(n)$:** Depth-first tree evaluation holds at most one active $q_{\mathrm{reg}}$-qubit register per level ($q_{\mathrm{reg}} = m + D + 9$) across at most $D + 2$ levels, plus at most one completed $q_{\mathrm{reg}}$-qubit root register for $T_A$ while evaluating $T_B$ in Case 1. Since $(D+1)m \le n$, $D \ge 5$, and $D \le \sqrt{n}/385$, the tree stack uses at most
   $$(D + 3)(m + D + 9) = (D + 1)m + 2m + (D + 3)(D + 9) \le n + \frac{2}{6} n + \frac{n}{10000} < 1.4 n$$
   qubits. The active merge/slice/QROM/arithmetic/Kitaev/QFT/verification workspace adds at most $4 q_{\mathrm{reg}} + O(n) + k_{\max} = O(n)$ qubits (since $q_{\mathrm{reg}} < 386\sqrt{n}$ and $k_{\max} = O(\sqrt{n})$), reused and reset between operations. Thus $S_Q(N, s) = O(n)$ qubits.
3. **Peak classical workspace $S_C(N, s) = O(2^{386\sqrt{n}})$:** On the depth-first recursion stack of depth $\le D + 2$ (plus at most one completed root list for $T_A$ in Case 1), each level stores at most two active lists of size $\le L_{\max} = 2^{D+7} 2^m$, with each entry holding an $O(n)$-bit label and $O(m)$-bit indices; plus counting-sort arrays of size $\le 2^m$ and merge/slice scratch arrays of size $\le L_{\max}$; plus $O(n)$ bits for the current streamed candidate, CRT parameters, and Kitaev accumulators; plus $\mathrm{poly}(n)$ bits for the $k_{\max} = O(\sqrt{n})$ compiled Solovay–Kitaev words (§2.4). Thus
   $$S_C(N, s) = O\big((D + 3) \cdot n \cdot 2^{m + D} + \mathrm{poly}(n)\big).$$
   Since $m < 385\sqrt{n}$ and $D \le \sqrt{n}/385$, we have $m + D < 385.01\sqrt{n} = (386 - 0.99)\sqrt{n}$. Because $\mathrm{poly}(n) \cdot 2^{-0.99\sqrt{n}} = O(1)$ (by $e^y > y^{2k}/(2k)!$), $S_C(N, s) = O(2^{386\sqrt{n}})$ bits.
4. **Total charged sequential work $T(N, s) = O(2^{386\sqrt{n}})$:** Since $M = S_C + S_Q = O(2^{386\sqrt{n}})$, every classical memory access and classically addressed gate incurs an address fee $\lceil \log_2(M+2) \rceil = O(\sqrt{n}) \le O(n)$ bit operations.
   - Precomputing $s_n$, $D$, $m$, factoring $N = 2^a N_{\mathrm{odd}}$, and precompiling the $k_{\max} = O(\sqrt{n})$ Solovay–Kitaev words once (§2.4) takes $\mathrm{poly}(n)$ charged work.
   - Each leaf acquires $m$ copies (source fee $(n+1)$ each), shifts and extracts labels in $O(m \cdot n^{7/2}) = O(n^4)$ work (§2.2), and builds the leaf label table in $O(n^2 2^m)$ charged work.
   - Each internal merge node (and the Case 1 slice step) executes counting sort, pair counting, prefix sums, and output-list construction in $O(L_{\max} n^2)$ charged work, plus at most $8$ contiguous QROMs of size $\le L_{\max} = 2^{m+D+7}$ and word width $O(n)$, each costing $O(L_{\max} n^2)$ charged work (§2.3).
   - Each root QFT or verification test computes at most $512 \cdot 2^m$ classical products/divisions of $O(n)$-bit integers ($O(n^3 2^m)$ charged work), runs one contiguous QROM and one sparse-key binary-trie QROM of size $O(2^m)$ ($O(n^3 2^m)$ charged work per §2.3), and runs $\widetilde{\mathrm{QFT}}$ or $H^{\otimes q}$ verification ($O(n^3 \cdot n) = O(n^4)$ charged work per §2.4).
   - Across the entire algorithm, the total number of trees is bounded by $(D+2) R_{\mathrm{rep}}(1 + K_{\mathrm{test}}) + 2 R_{c1}(1 + K_{c1}) + 4(D+2) R_{s1}(1 + K_{s1}) = O(2^{2D} \cdot n \log n)$, and each tree has at most $2^{D+2}$ nodes (leaves plus internal nodes). Phase C adds $40$ shift tests ($O(n^2)$ work).
   - Multiplying total nodes across all trees ($O(2^{3D} n \log n)$) by worst-case work per node/root ($O(L_{\max} n^3) = O(2^{m+D} n^3)$) and adding preprocessing gives
     $$T(N, s) = O\big(2^{m + 4D} \cdot n^4 \log n + \mathrm{poly}(n)\big).$$
   - Since $m < 385\sqrt{n}$ and $4D \le \frac{4}{385}\sqrt{n} < 0.02\sqrt{n}$, we have $m + 4D < 385.02\sqrt{n} = (386 - 0.98)\sqrt{n}$. Because $n^5 \cdot 2^{-0.98\sqrt{n}} = O(1)$ (by $e^y > y^{10}/10!$ for $y = 0.98(\ln 2)\sqrt{n}$), we conclude $T(N, s) = O(2^{386\sqrt{n}})$ on every execution branch.

### 5.3 Growth Indices and Fractional Error Tolerance

Using the challenge definition $g(B) = \limsup_{n \to \infty} \frac{\log_2 \log_2 \max\{4, B(n)\}}{\log_2 n}$:
- For $B_T(n) = 2^{386\sqrt{n}}$ and $B_C(n) = 2^{386\sqrt{n}}$: $\log_2 B(n) = 386 n^{1/2}$, so $\log_2 \log_2 B(n) = \frac{1}{2}\log_2 n + \log_2 386$, giving $g(B_T) = g(B_C) = 1/2$.
- For $B_Q(n) = n$: $\log_2 B_Q(n) = \log_2 n$, so $\log_2 \log_2 B_Q(n) = \log_2 \log_2 n$, giving $g(B_Q) = 0$.
- For $B_{\mathrm{samples}}(n) = 2^{(1/128)\sqrt{n}}$: $\log_2 B_{\mathrm{samples}}(n) = \frac{1}{128} n^{1/2}$, so $\log_2 \log_2 B_{\mathrm{samples}}(n) = \frac{1}{2}\log_2 n - 7$, giving $g(B_{\mathrm{samples}}) = 1/2$.

All four bounds and the unconditional success guarantee $> 3/4$ are proved under the clean-input promise that every acquired copy is an independent ideal coset state $\rho_s$. Thus the proved fractional error tolerance is $\epsilon(n) = 0$ under that model. No positive corruption tolerance is claimed, and no impossibility of positive tolerance is asserted.
