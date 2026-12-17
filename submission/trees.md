# CHUNKLOW-SUBEXP16-MIX-MIX Low-Bit-Zeroing Collimation Trees

## 3. Low-Bit-Zeroing Collimation Trees and Exact Moment Lemmas

Fix $n \ge n_0 = 2^{48}$, with exact integer $16$-th root $D = \lfloor n^{1/16} \rfloor \ge 8$ and $m = \lfloor n / (D+1) \rfloor \ge 7 \cdot 2^{42}$. Every collimation tree in CHUNKLOW-SUBEXP16-MIX is parameterized by a depth $D_{\mathrm{tree}} \in \{0, 1, \dots, D+1\}$, uniform leaf parameter $m_{\mathrm{leaf}} = m$, leaf drop count $d_{\mathrm{drop}} \in \{1, 4\}$ (leaf size $L_0 = 2^m - d_{\mathrm{drop}}$), bucket bit-widths $b_1, \dots, b_{D_{\mathrm{tree}}}$ (all equal to $m$), and one of two arithmetic modes:
- **Integer mode (Case 2):** Leaf labels $\ell_i$ are i.i.d. uniform on $\{0, 1, \dots, N-1\}$. At every internal node of level $t \in \{1, \dots, D_{\mathrm{tree}}\}$, sums are computed as **exact unreduced integers** (never reduced mod $N$): $\gamma_{\mathrm{sum}} = \gamma_L + \gamma_R$, and the node zeroes $b_t = m$ low bits.
- **Power-of-two mode (Case 1 and Phase B):** Leaf labels $\ell_i$ are i.i.d. uniform on $\mathbb{Z}/M_{\mathrm{mod}}\mathbb{Z}$ where $M_{\mathrm{mod}} = 2^h$ ($h \ge B_{D_{\mathrm{tree}}} := \sum_{t=1}^{D_{\mathrm{tree}}} b_t = D_{\mathrm{tree}} m$). At every internal node of level $t$, $\gamma_{\mathrm{sum}} = (\gamma_L + \gamma_R) \bmod 2^{h - B_{t-1}}$, and the node zeroes $b_t = m$ low bits, leaving $\gamma_{\mathrm{out}} \in \mathbb{Z}/2^{h - B_t}\mathbb{Z}$.

Let $B_0 = 0$ and $B_t = \sum_{j=1}^t b_j = t m$. We impose a uniform deterministic **hard cap**

$$
L_{\max} = 2^{D+7} \cdot 2^m
$$

on every intermediate and root list size, and allocate a fixed index register width $q_{\mathrm{reg}} = m + D + 9$ qubits (so $2^{q_{\mathrm{reg}}} = 4 L_{\max}$) for every tree level.

### 3.1 Tree Construction and Depth-First Execution

A tree of depth $D_{\mathrm{tree}}$ is evaluated **recursively depth-first** (left child completely evaluated and compressed to a single $q_{\mathrm{reg}}$-qubit register before the right child begins), so at most $D_{\mathrm{tree}} + 1 \le D + 2$ quantum registers of $q_{\mathrm{reg}}$ qubits and at most $D_{\mathrm{tree}} + 1$ pairs of classical label arrays are simultaneously live.

**Leaf procedure (level $0$).** Obtain $m$ logical shifted phase qubits $(|\phi_{\tilde{k}_i}((s-v)\bmod N)\rangle, \tilde{k}_i)$ by invoking `MIX(v)` $m$ times sequentially (`mixer.md` §M.4, consuming $B$ raw deliveries per logical qubit), and classically compute the transformed leaf labels $\ell_1, \dots, \ell_m$. Arrange the $m$ single-qubit phase states $|\phi_{\ell_1}\rangle \otimes \dots \otimes |\phi_{\ell_m}\rangle = 2^{-m/2} \sum_{x \in \{0,1\}^m} e^{2\pi i \Phi(x)} |x\rangle$ inside a $q_{\mathrm{reg}}$-qubit register (padded with $q_{\mathrm{reg}} - m$ leading $|0\rangle$ qubits). Compute a $1$-bit indicator on an ancilla that equals $1$ iff $x \in \{0, \dots, L_0 - 1\}$ (where $L_0 = 2^m - d_{\mathrm{drop}}$) and measure the ancilla:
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

*(Numeric evaluation for CHUNKLOW-SUBEXP16-MIX: for every $D_{\mathrm{tree}} \le D + 1$ and $d_{\mathrm{drop}} \le 4$, since $m \ge \frac{7}{8} n^{15/16} \ge 7 \cdot 2^{42}$ and $D \le n^{1/16}$, we have $2^{D_{\mathrm{tree}}} \cdot d_{\mathrm{drop}} \cdot 2^{-m} \le 2^{D + 3 - m} < 2^{-10^{12}}$. Using $(1 - \epsilon)^{-R} \le e^{2\epsilon R}$ for $\epsilon \le 1/2$, we get $(1 - d_{\mathrm{drop}} 2^{-m})^{-2^{D_{\mathrm{tree}}}} < 8/7$, hence $\Pr[|\mathcal{B}_Y| \le \frac{1}{8} 2^m] < 1/7$ uniformly for all $n \ge 2^{48}$.)*

**Lemma 3.5 (Rank-Sum QFT Lower Bound).** *Let $|\psi\rangle = L^{-1/2}\sum_{w=0}^{L-1} e^{2\pi i a_w \theta} |w\rangle$ with integer labels $a_w \in \{0, \dots, M_{\mathrm{qft}} - 1\}$, multiplicity counts $n_a = |\{w : a_w = a\}|$, collision count $C_0 = \sum_a n_a(n_a - 1)$, and $S_r = \{a : n_a > r\}$. Suppose $j^* \in \{0, \dots, M_{\mathrm{qft}} - 1\}$ satisfies $|2\pi a_w (\theta - j^*/M_{\mathrm{qft}})| \le \phi_{\max} < \pi/2$ for all $w$. Reversibly map $|w\rangle \mapsto |a_w\rangle|r_w\rangle$ (where $r_w \in \{0, \dots, n_{a_w}-1\}$ is the rank of $w$ within bin $a_w$), apply exact $\mathrm{QFT}_{M_{\mathrm{qft}}}^\dagger$ to $|a_w\rangle$, and measure it (tracing out $|r_w\rangle$). Then:*

$$
P_{\mathrm{exact}}(\text{measure } j^*) \ge \frac{\cos^2(\phi_{\max})}{M_{\mathrm{qft}} L} \sum_{r=0}^{\infty} |S_r|^2 \ge \frac{\cos^2(\phi_{\max}) \, L}{4 M_{\mathrm{qft}} \lceil 1 + C_0 / L \rceil}.
$$

*Proof.* Conditioned on $|r_w\rangle = |r\rangle$, the amplitude on $|j^*\rangle|r\rangle$ is $(M_{\mathrm{qft}} L)^{-1/2} \sum_{a \in S_r} e^{i\delta_{a,r}}$ with $|\delta_{a,r}| \le \phi_{\max}$, whose real part is at least $\cos(\phi_{\max}) |S_r| / \sqrt{M_{\mathrm{qft}} L}$. Summing squared moduli over $r \ge 0$ gives the first inequality. For the second, note $\sum_{r=0}^\infty |S_r| = \sum_a n_a = L$ and $\sum_{r=0}^\infty (2r+1)|S_r| = \sum_a n_a^2 = L + C_0$. Set $K = \lceil 1 + C_0 / L \rceil \ge (L + C_0)/L$. Then $\sum_{r=K}^\infty |S_r| \le \frac{1}{2K+1}\sum_{r=K}^\infty (2r+1)|S_r| \le \frac{L+C_0}{2K+1} < \frac{L}{2}$, so $\sum_{r=0}^{K-1} |S_r| > L/2$. By Cauchy–Schwarz, $\sum_{r=0}^\infty |S_r|^2 \ge \sum_{r=0}^{K-1} |S_r|^2 \ge \frac{1}{K}\big(\sum_{r=0}^{K-1}|S_r|\big)^2 > \frac{L^2}{4K}$. $\square$

---

