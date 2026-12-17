# CHUNKLOW-SQRT-LOG16-MIX Low-Bit-Zeroing Collimation Trees and Chebyshev Windowing

## 3. Low-Bit-Zeroing Collimation Trees, Exact Moments, and Windowed Exponential Sums

Fix $n \ge n_0 = 2^{304}$, with $s_n = \lfloor \sqrt{n} \rfloor \ge 2^{152}$, $\ell_n = \lfloor \log_2 n \rfloor \ge 304$, $D = \lfloor s_n / (2(\ell_n+1)^{16}) \rfloor \ge 2^{18}$, $h_D = \lceil (D+1)/2 \rceil$, $r_{\mathrm{thr}} = \max(6, \lceil \log_2(D+4) \rceil)$, and $m = \lfloor n / (D+1) \rfloor \ge 2^{280}$. Every collimation tree in CHUNKLOW-SQRT-LOG16-MIX is a full binary tree of depth $D_{\mathrm{tree}} \in \{0, 1, \dots, D+1\}$ (having $N_{\mathrm{leaves}} = 2^{D_{\mathrm{tree}}}$ leaves) with:
- Leaf $i \in \{1, \dots, N_{\mathrm{leaves}}\}$ having qubit count $m_i \in \{m, r\}$ (where every leaf has $m_i = m$ except possibly the single rightmost leaf $i = N_{\mathrm{leaves}}$ in Case 2b, which has $m_{N_{\mathrm{leaves}}} = r > r_{\mathrm{thr}} \ge 6$) and drop count $d_i \in \{1, 4\}$ (so leaf $i$ keeps $L_i = 2^{m_i} - d_i$ basis indices $\{d_i, d_i + 1, \dots, 2^{m_i} - 1\}$; crucially $d_i \ge 1$ drops the all-zero string $0$ on **every** leaf!);
- Internal-node bucket bit-widths $b_1, \dots, b_{D_{\mathrm{tree}}}$ (all equal to $m$, except $b_{D+1} = r$ at the root in Case 2b);
- One of two arithmetic modes:
  - **Integer mode (Case 2):** Leaf labels $\ell_{i,j}$ are i.i.d. uniform on $\{0, 1, \dots, N-1\}$ ($M_{\mathrm{mod}} = N$). Each leaf reduces its subset sum modulo $N$ so $K_i(x_i) = (\sum_{j=1}^{m_i} (x_i)_j \ell_{i,j}) \bmod N \in \{0, \dots, N-1\}$. At every internal merge node of level $t \in \{1, \dots, D_{\mathrm{tree}}\}$, sums are computed as **exact unreduced integers** ($\gamma_{\mathrm{sum}} = \gamma_L + \gamma_R$, never reduced mod $N$), zeroing $b_t$ low bits.
  - **Power-of-two mode (Case 1 and Phase B):** Leaf labels $\ell_{i,j}$ are i.i.d. uniform on $\mathbb{Z}/M_{\mathrm{mod}}\mathbb{Z}$ where $M_{\mathrm{mod}} = 2^h$ ($h \ge B_{D_{\mathrm{tree}}} := \sum_{t=1}^{D_{\mathrm{tree}}} b_t$). At every internal node of level $t$, $\gamma_{\mathrm{sum}} = (\gamma_L + \gamma_R) \bmod 2^{h - B_{t-1}}$, zeroing $b_t$ low bits and leaving $\gamma_{\mathrm{out}} \in \mathbb{Z}/2^{h - B_t}\mathbb{Z}$.

Let $B_0 = 0$, $B_t = \sum_{j=1}^t b_j$, and $B_{\mathrm{root}} = B_{D_{\mathrm{tree}}}$. We impose the uniform deterministic **hard cap**

$$
L_{\max} = 2^{D+8} \cdot 2^m
$$

on every intermediate and root list size, and allocate a fixed index register width $q_{\mathrm{reg}} = m + D + 10$ qubits (so $2^{q_{\mathrm{reg}}} = 4 L_{\max}$) for every tree level.

### 3.1 Tree Construction, Depth-First Execution, and Exact Offset Tracking

A tree of depth $D_{\mathrm{tree}}$ is evaluated **recursively depth-first** (left child completely evaluated and compressed to a single $q_{\mathrm{reg}}$-qubit register before the right child begins), so at most $D_{\mathrm{tree}} + 1 \le D + 2$ quantum registers of $q_{\mathrm{reg}}$ qubits and at most $D_{\mathrm{tree}} + 1$ pairs of classical label arrays are simultaneously live.

**Leaf procedure (level $0$, leaf $i$ with parameters $m_i, d_i$).** Obtain $m_i$ logical shifted phase qubits $(|\phi_{\tilde{k}_j}((s-v)\bmod N)\rangle, \tilde{k}_j)$ by invoking `MIX(v)` $m_i$ times sequentially (`mixer.md` §M.4, consuming $B$ raw deliveries per logical qubit), and classically compute the transformed leaf labels $\ell_{i,1}, \dots, \ell_{i,m_i} \in \{0, \dots, M_{\mathrm{mod}} - 1\}$. Arrange the $m_i$ single-qubit phase states inside a $q_{\mathrm{reg}}$-qubit register (padded with $q_{\mathrm{reg}} - m_i$ leading $|0\rangle$ qubits). Compute a $1$-bit indicator on an ancilla that equals $1$ iff the basis integer $x_i \in \{0, \dots, 2^{m_i} - 1\}$ satisfies $x_i \ge d_i$, and measure the ancilla:
- If the outcome is $0$ (probability $d_i / 2^{m_i}$), **abort** the entire tree, reset all live qubits, and return `ABORT`.
- If the outcome is $1$, reversibly subtract $d_i$ from the register so basis states are $u \in \{0, \dots, L_i - 1\}$ corresponding to $x_i = u + d_i \in \{d_i, \dots, 2^{m_i} - 1\}$. Classically compute the leaf-reduced label array $\gamma_0[u] = \big(\sum_{j=1}^{m_i} (x_i)_j \ell_{i,j}\big) \bmod M_{\mathrm{mod}} \in \{0, \dots, M_{\mathrm{mod}} - 1\}$ in $O(n 2^{m_i})$ bit operations by iterative subset addition mod $M_{\mathrm{mod}}$, and initialize the classical offset scalar $C_i = 0$. Reducing at the leaf preserves every phase identically while guaranteeing $0 \le \gamma_0[u] < M_{\mathrm{mod}}$.

**Internal merge node (level $t \in \{1, \dots, D_{\mathrm{tree}}\}$, zeroing $b_t$ bits; also used for the Case 1 top merge with $b_{\mathrm{top}} = r_a$).** Given un-aborted child states $|\psi_L\rangle = L_L^{-1/2}\sum_{u=0}^{L_L-1} e^{2\pi i \gamma_L[u]\theta}|u\rangle$ and $|\psi_R\rangle = L_R^{-1/2}\sum_{v=0}^{L_R-1} e^{2\pi i \gamma_R[v]\theta}|v\rangle$ ($1 \le L_L, L_R \le L_{\max}$) on two $q_{\mathrm{reg}}$-qubit registers, classical arrays $\gamma_L, \gamma_R$, and classical offsets $C_L, C_R$:
1. **Residue measurement:** Let $R_t = 2^{b_t} \le 2^m$. Using contiguous binary-tree QROMs (§2.3) of sizes $L_L, L_R$ and a reversible $b_t$-bit modular adder, compute $y = (\gamma_L[u] + \gamma_R[v]) \bmod R_t$ into a $b_t$-qubit ancilla, uncompute scratch registers, measure $y \in \{0, \dots, R_t - 1\}$, and reset the ancilla.
2. **Exact bucket counting via counting sort:** Group $\{0, \dots, L_L - 1\}$ and $\{0, \dots, L_R - 1\}$ by residues mod $R_t$ into buckets $A_r, B_r$ in $O((L_L + L_R + R_t) n)$ bit operations, and compute $N_y = \sum_{r=0}^{R_t - 1} |A_r|\cdot |B_{(y-r)\bmod R_t}|$.
3. **Hard-cap check:** If $N_y = 0$ or $N_y > L_{\max}$, **abort** the entire tree, reset all live registers, and return `ABORT`.
4. **Contiguous rank compression and offset update:** Enumerate all $N_y$ matching pairs $(u_{\mathrm{out}}[w], v_{\mathrm{out}}[w])$ in contiguous rank order $w(u, v) = P_r + \mathrm{rk}_L[u]\cdot |B_{(y-r)\bmod R_t}| + \mathrm{rk}_R[v] \in \{0, \dots, N_y - 1\}$, compute $\gamma_{\mathrm{out}}[w] = (\gamma_L[u_{\mathrm{out}}[w]] + \gamma_R[v_{\mathrm{out}}[w]] - y) / R_t$ (exact integer division in integer mode; reduced mod $2^{h - B_t}$ in power-of-two mode), and update the classical offset scalar $C_{\mathrm{out}} = C_L + C_R + 2^{B_{t-1}} y$ (in integer mode). Reversibly map $|u\rangle|v\rangle|0^{q_{\mathrm{reg}}}\rangle \mapsto |0^{q_{\mathrm{reg}}}\rangle|0^{q_{\mathrm{reg}}}\rangle|w(u,v)\rangle$ using contiguous QROMs of sizes $L_L, L_R, N_y$ and reversible $q_{\mathrm{reg}}$-bit multiply-add (§2.3), release $|u\rangle, |v\rangle$, and return $|w\rangle$, $\gamma_{\mathrm{out}}[0..N_y-1]$, and $C_{\mathrm{out}}$.

**Exactness of node state and unshifted sum.** By induction on $t$, in integer mode every surviving tuple $x \in \mathcal{B}_v$ at node $v$ of level $t$ satisfies the exact integer identity

$$
K_v(x) := \sum_{i \in \mathrm{leaves}(v)} K_i(x_i) = 2^{B_t} \gamma_v[w] + C_v,
$$

where $C_v$ depends only on the classical measurement transcript $Y_v$ (so $e^{2\pi i C_v \theta}$ is a global phase). In particular, at the root in integer mode, the exact unshifted sum $K_{\mathrm{root}}(w) = 2^{B_{\mathrm{root}}} \gamma[w] + C_{\mathrm{root}}$ is known classically for every $w \in \{0, \dots, |\mathcal{B}_Y| - 1\}$.

### 3.2 Exact Congruence Equivalence, Windowed Exponential Sums, and Moment Bounds

For any internal node $v$ at level $t$, let $K_v(x) = \sum_{i \in \mathrm{leaves}(v)} K_i(x_i)$ (exact unreduced integer sum in integer mode, satisfying $0 \le K_v(x) < 2^t N$; reduced mod $2^h$ in power-of-two mode), where $K_i(x_i) = (\sum_{j=1}^{m_i} (x_i)_j \ell_{i,j}) \bmod M_{\mathrm{mod}}$ for $x_i \in \{d_i, \dots, 2^{m_i} - 1\}$. Let $Y(x)$ be the full tuple of deterministic internal-node residues produced by $x$.

**Lemma 3.1 (Exact Congruence Equivalence).** *For any two surviving leaf tuples $x, x'$, $Y(x) = Y(x')$ if and only if $K_v(x) \equiv K_v(x') \pmod{2^{B_t}}$ for every internal node $v$ at every level $t \in \{1, \dots, D_{\mathrm{tree}}\}$. Moreover, when $Y(x) = Y(x')$, for every node $v$ at level $t$, $\gamma_v(x) - \gamma_v(x') = (K_v(x) - K_v(x')) / 2^{B_t}$ (in integer mode, and modulo $2^{h - B_t}$ in power-of-two mode).*

*Proof.* By induction on $t$, using $K_v(x) = 2^{B_t} \gamma_v(x) + C_v$ where $C_v$ depends only on the descendant residues (identical for $x$ and $x'$ when descendant residues coincide): at level $t$, $(\gamma_L(x) + \gamma_R(x)) - (\gamma_L(x') + \gamma_R(x')) = (K_v(x) - K_v(x'))/2^{B_{t-1}}$, so $y_v(x) = y_v(x') \iff K_v(x) \equiv K_v(x') \pmod{2^{B_t}}$, and when equal, dividing by $2^{b_t}$ gives $\gamma_v(x) - \gamma_v(x') = (K_v(x) - K_v(x'))/2^{B_t}$. $\square$

**Lemma 3.2 (Pivot Congruence Count, Quotient Linearity, and Windowed Exponential Sums).** *Assume all leaf input labels $\ell_{i,j}$ are independent and uniform on $\{0, \dots, M_{\mathrm{mod}} - 1\}$, where either $M_{\mathrm{mod}} = N$ (integer mode, with $B_{\mathrm{root}} < n$ and $\eta = 2^{B_{\mathrm{root}}}/N$) or $M_{\mathrm{mod}} = 2^h$ (power-of-two mode, with $B_{\mathrm{root}} \le h$ and $\eta = 0$). Fix distinct $x \neq x'$ with nonempty leaf-difference support $S = \{i : x_i \neq x'_i\}$ of size $k = |S| \ge 1$. Let $A_t(S)$ be the number of internal nodes at level $t$ whose subtree intersects $S$, and set $\Pi(S) = \prod_{t=1}^{D_{\mathrm{tree}}} 2^{-b_t A_t(S)}$. Then:*
1. *$\Pr_\ell[Y(x) = Y(x')] \le (1 + \eta)^k \Pi(S)$ (with equality $\Pi(S)$ in power-of-two mode where $\eta = 0$).*
2. *In integer mode, for every integer $\Delta_0$, every $\delta \notin \mathbb{Z}$, and every real interval $I = [\mu - W, \mu + W]$:*
   - *$\Pr_\ell[Y(x) = Y(x') \text{ and } \gamma_{\mathrm{root}}(x) - \gamma_{\mathrm{root}}(x') = \Delta_0] \le \eta (1+\eta)^{k-1} \Pi(S)$.*
   - *Windowed exponential sum:*
     $$\left|\mathbb{E}_\ell\!\left[\mathbf{1}[Y(x) = Y(x')] \, \mathbf{1}[K_{\mathrm{root}}(x) \in I] \, \mathbf{1}[K_{\mathrm{root}}(x') \in I] \, e^{2\pi i (\gamma_{\mathrm{root}}(x) - \gamma_{\mathrm{root}}(x')) \delta}\right]\right| \le \frac{1}{2 \lfloor 1/\eta \rfloor \|\delta\|_{\mathbb{R}/\mathbb{Z}}} (1+\eta)^k \Pi(S).$$
     *(Taking $I = \mathbb{R}$ recovers the unwindowed exponential-sum bound.)*
3. *In power-of-two mode with $B_{\mathrm{root}} < h$, conditioned on $Y(x) = Y(x')$, the root difference $\gamma_{\mathrm{root}}(x) - \gamma_{\mathrm{root}}(x')$ is exact uniform on $\mathbb{Z}/2^{h - B_{\mathrm{root}}}\mathbb{Z}$.*

*Proof.* For each $i \in S$, since $x_i \neq x'_i$, select one bit coordinate $j_i \in \{1, \dots, m_i\}$ where $(x_i)_{j_i} \neq (x'_i)_{j_i}$, and condition on all other $\ell$-labels. Write $z_i = \ell_{i, j_i}$, which are $k$ independent uniform variables on $\{0, \dots, M_{\mathrm{mod}} - 1\}$ (regardless of $m_i$). Because $(x_i)_{j_i} \neq (x'_i)_{j_i}$, **exactly one** of $K_i(x_i), K_i(x'_i)$ equals $\tilde{z}_i := (c_i' + z_i) \bmod M_{\mathrm{mod}}$ (still exact uniform on $\{0, \dots, M_{\mathrm{mod}} - 1\}$), while the other is fixed! Thus $K_i(x_i) - K_i(x'_i) = \sigma_i \tilde{z}_i + c_i$ where $\sigma_i \in \{+1, -1\}$ and $c_i$ is fixed.

First count residue tuples $(r_i)_{i \in S} \in (\mathbb{Z}/2^{B_{\mathrm{root}}}\mathbb{Z})^k$ solving $K_v(x) - K_v(x') \equiv 0 \pmod{2^{B_t}}$ across all active internal nodes $v$ (Lemma 3.1). For each active node $v$ at level $t$, choose one leaf $i(v) \in S \cap \mathrm{leaves}(v)$; nodes at the same level $t$ have disjoint leaf sets, so the pairs $(i(v), t)$ are all distinct. Decomposing $r_i = \sum_{t=1}^{D_{\mathrm{tree}}} d_{i,t} 2^{B_{t-1}}$ ($d_{i,t} \in \{0, \dots, 2^{b_t} - 1\}$) bottom-up ($t = 1, \dots, D_{\mathrm{tree}}$), each active node $v$ at level $t$ uniquely determines $d_{i(v), t} \bmod 2^{b_t}$ from lower digits and non-pivot digits at level $t$. Hence there are exactly $(2^{B_{\mathrm{root}}})^k \Pi(S)$ residue solutions $(r_i)_{i \in S}$.

Write $\tilde{z}_i = r_i + 2^{B_{\mathrm{root}}} q_i$. In integer mode ($M_{\mathrm{mod}} = N$), $q_i$ is independent and uniform on $\{0, \dots, Q_i - 1\}$ where $Q_i \in \{\lfloor 1/\eta \rfloor, \lceil 1/\eta \rceil\}$ and $2^{B_{\mathrm{root}}} Q_i / N \le 1 + \eta$, proving (1). Fix one leaf $i^* \in S$ and condition on all $q_j$ ($j \neq i^*$). By Lemma 3.1, $\gamma_{\mathrm{root}}(x) - \gamma_{\mathrm{root}}(x') = \sigma_{i^*} q_{i^*} + C'$, so at most one value of $q_{i^*}$ achieves $\Delta_0$, proving the first bullet of (2). For the windowed exponential sum, because **exactly one** of $K_{i^*}(x_{i^*}), K_{i^*}(x'_{i^*})$ depends on $q_{i^*}$ (as $r_{i^*} + 2^{B_{\mathrm{root}}} q_{i^*}$), **exactly one** of $K_{\mathrm{root}}(x), K_{\mathrm{root}}(x')$ is an affine function of $q_{i^*}$ with slope $+2^{B_{\mathrm{root}}}$, while the other is constant! Therefore, as $q_{i^*}$ ranges over $\{0, \dots, Q_{i^*} - 1\}$, the product indicator $\mathbf{1}[K_{\mathrm{root}}(x) \in I] \cdot \mathbf{1}[K_{\mathrm{root}}(x') \in I]$ is either identically $0$ or equals $\mathbf{1}[q_{i^*} \in [a, b]]$ for a **single contiguous integer interval** $[a, b] \subseteq \{0, \dots, Q_{i^*} - 1\}$. Summing the geometric series over $[a, b]$ yields

$$
\left|\frac{1}{Q_{i^*}} \sum_{q=a}^{b} e^{2\pi i \sigma_{i^*} q \delta}\right| = \frac{|\sin(\pi (b - a + 1)\delta)|}{Q_{i^*} |\sin(\pi \delta)|} \le \frac{1}{2 Q_{i^*} \|\delta\|_{\mathbb{R}/\mathbb{Z}}} \le \frac{1}{2 \lfloor 1/\eta \rfloor \|\delta\|_{\mathbb{R}/\mathbb{Z}}},
$$

proving the second bullet of (2). In power-of-two mode ($M_{\mathrm{mod}} = 2^h$), $Q_i = 2^{h - B_{\mathrm{root}}}$ is exact, proving (3). $\square$

**Lemma 3.3 (Generalized Node-by-Node Fixed-Point Generating Function and Moment Bounds).** *For any binary tree with leaf sizes $(L_i)_{i=1}^{N_{\mathrm{leaves}}}$ and internal bucket bit-widths $(b_v)$, define $U_v$ bottom-up: at leaf $i$, $U_i = 1 + (L_i - 1)(1 + \eta)$ (where $\eta = 2^{B_{\mathrm{root}}}/N$ in integer mode, $\eta = 0$ in power-of-two mode); at internal node $v$ with children $v_L, v_R$ zeroing $b_v$ bits,*

$$
U_v = 1 + 2^{-b_v} (U_{v_L} U_{v_R} - 1).
$$

*Let $L_{\mathrm{prod}} = \prod_{i=1}^{N_{\mathrm{leaves}}} L_i$, $\mathcal{B}_Y = \{x : Y(x) = Y\}$, $C_0(Y, \ell) = |\{(x, x') \in \mathcal{B}_Y^2 : x \neq x',\, \gamma_{\mathrm{root}}(x) = \gamma_{\mathrm{root}}(x')\}|$, and for any window interval $I = [\mu - W, \mu + W]$ let $\mathcal{B}_{\mathrm{win}} = \{x \in \mathcal{B}_Y : K_{\mathrm{root}}(x) \in I\}$ and $Z_{\mathrm{win}}(\ell, Y) = |\mathcal{B}_{\mathrm{win}}|^{-1} |\sum_{x \in \mathcal{B}_{\mathrm{win}}} e^{2\pi i \gamma_{\mathrm{root}}(x)\delta}|^2$ (set to $0$ when $\mathcal{B}_{\mathrm{win}} = \emptyset$). Under the ideal un-aborted measurement distribution $\Pr[Y \mid \ell] = |\mathcal{B}_Y| / L_{\mathrm{prod}}$ (followed by the window indicator measurement $\Pr[\mathrm{win}=1 \mid \ell, Y] = |\mathcal{B}_{\mathrm{win}}| / |\mathcal{B}_Y|$):*
1. *For every node $v$:* $\mathbb{E}_{\ell, Y}[|\mathcal{B}_v|] \le U_v$.
2. *Fixed-point invariant:* If a subtree has all leaves $U_i \le 2^m - 1$ and all internal widths $b_v = m$, then $U_v \le 2^m - 1$ throughout that subtree.
3. *In integer mode:* $\mathbb{E}_{\ell, Y}[C_0(Y, \ell) / |\mathcal{B}_Y|] \le \eta (U_{\mathrm{root}} - 1)$, and for any $\delta \notin \mathbb{Z}$,
   $$\mathbb{E}_{\ell, Y}\!\left[\frac{|\mathcal{B}_{\mathrm{win}}|}{|\mathcal{B}_Y|} Z_{\mathrm{win}}(\ell, Y)\right] \le 1 + \frac{U_{\mathrm{root}} - 1}{2 \lfloor 1/\eta \rfloor \|\delta\|_{\mathbb{R}/\mathbb{Z}}}.$$
4. *In power-of-two mode ($M_{\mathrm{rem}} = 2^{h - B_{\mathrm{root}}}$):* $\mathbb{E}_{\ell, Y}[C_0(Y, \ell) / |\mathcal{B}_Y|] = (U_{\mathrm{root}} - 1)/M_{\mathrm{rem}}$, and for any nonzero $\Delta \in \mathbb{Z}/M_{\mathrm{rem}}\mathbb{Z}$ with $\delta = \Delta / M_{\mathrm{rem}}$, $\mathbb{E}_{\ell, Y}[Z(\ell, Y)] = 1$.

*Proof.* By induction on the tree structure, $U_v = 1 + \sum_{\emptyset \neq S \subseteq \mathrm{leaves}(v)} (1+\eta)^{|S|} (\prod_{i \in S}(L_i - 1)) \Pi_v(S)$, because a nonempty support $S \subseteq \mathrm{leaves}(v)$ is any pair $(S_L, S_R) \neq (\emptyset, \emptyset)$ together with the active node $v$ (factor $2^{-b_v}$). For (1), $\mathbb{E}_{\ell, Y}[|\mathcal{B}_v|] = L_{\mathrm{prod},v}^{-1} \sum_{x, x'} \Pr_\ell[Y_v(x) = Y_v(x')] \le U_v$ by Lemma 3.2(1). For (2), $1 + 2^{-m}((2^m - 1)^2 - 1) = 2^m - 1$. For (3), the collision bound follows from cancellation of $|\mathcal{B}_Y|$ and Lemma 3.2(2). For the windowed verification bound, **both** $|\mathcal{B}_Y|$ and $|\mathcal{B}_{\mathrm{win}}|$ cancel identically:

$$
\mathbb{E}_{\ell, Y}\!\left[\frac{|\mathcal{B}_{\mathrm{win}}|}{|\mathcal{B}_Y|} Z_{\mathrm{win}}(\ell, Y)\right] = \frac{1}{L_{\mathrm{prod}}} \mathbb{E}_\ell\!\left[\sum_Y \left|\sum_{x \in \mathcal{B}_{\mathrm{win}}} e^{2\pi i \gamma_{\mathrm{root}}(x)\delta}\right|^2\right]
$$

$$
= \frac{1}{L_{\mathrm{prod}}} \sum_{x, x'} \mathbb{E}_\ell\!\left[\mathbf{1}[Y(x) = Y(x')] \mathbf{1}[K_{\mathrm{root}}(x) \in I] \mathbf{1}[K_{\mathrm{root}}(x') \in I] e^{2\pi i (\gamma_{\mathrm{root}}(x) - \gamma_{\mathrm{root}}(x'))\delta}\right] \le 1 + \frac{U_{\mathrm{root}} - 1}{2\lfloor 1/\eta \rfloor \|\delta\|_{\mathbb{R}/\mathbb{Z}}},
$$

where the diagonal $x = x'$ contributes $\le 1$ and the off-diagonal $x \neq x'$ is bounded by the triangle inequality and Lemma 3.2(2). Part (4) follows identically from Lemma 3.2(1),(3). $\square$

**Lemma 3.4 (Deterministic Lower Tail of Root Bucket Size).** *Let $K_{\mathrm{total}} = \prod_{v \text{ internal}} 2^{b_v}$ and $L_{\mathrm{target}} = (\prod_{i=1}^{N_{\mathrm{leaves}}} 2^{m_i}) / K_{\mathrm{total}}$. For every fixed choice of labels $\ell$, under the ideal un-aborted measurement distribution,*

$$
\Pr_{Y \mid \ell}\!\left[|\mathcal{B}_Y| \le \frac{1}{8} L_{\mathrm{target}}\right] \le \frac{1}{8} \prod_{i=1}^{N_{\mathrm{leaves}}} \left(1 - d_i 2^{-m_i}\right)^{-1}.
$$

*Proof.* $\Pr_{Y \mid \ell}[|\mathcal{B}_Y| \le \frac{1}{8} L_{\mathrm{target}}] = \sum_{Y : |\mathcal{B}_Y| \le \frac{1}{8} L_{\mathrm{target}}} \frac{|\mathcal{B}_Y|}{L_{\mathrm{prod}}} \le \frac{K_{\mathrm{total}} \cdot \frac{1}{8} L_{\mathrm{target}}}{\prod_i (2^{m_i} - d_i)} = \frac{1}{8} \prod_i (1 - d_i 2^{-m_i})^{-1}$. $\square$

**Lemma 3.5 (Chebyshev Root-Window Outlier Bound).** *In integer mode, because $d_i \ge 1$ drops the zero string $0$ on every leaf $i \in \{1, \dots, N_{\mathrm{leaves}}\}$, set $\mu_{\mathrm{root}} = N_{\mathrm{leaves}} (N - 1) / 2$ and $W_{\mathrm{root}} = 8 \cdot 2^{h_D} N$ (where $N_{\mathrm{leaves}} \le 2^{D+1} \le 2^{2 h_D}$). Under the ideal un-aborted distribution $\Pr[Y \mid \ell] = |\mathcal{B}_Y| / L_{\mathrm{prod}}$,*

$$
\mathbb{E}_{\ell, Y}\!\left[\frac{|\mathcal{B}_Y \setminus \mathcal{B}_{\mathrm{win}}|}{|\mathcal{B}_Y|}\right] \le \frac{1}{768}.
$$

*Proof.* Canceling $|\mathcal{B}_Y|$ yields $\mathbb{E}_{\ell, Y}[|\mathcal{B}_Y \setminus \mathcal{B}_{\mathrm{win}}| / |\mathcal{B}_Y|] = L_{\mathrm{prod}}^{-1} \sum_x \Pr_\ell[|K_{\mathrm{root}}(x) - \mu_{\mathrm{root}}| > W_{\mathrm{root}}]$. For every fixed surviving tuple $x$ (each $x_i \neq 0$), the $N_{\mathrm{leaves}}$ leaf-reduced labels $K_i(x_i) = (\sum_{j=1}^{m_i} (x_i)_j \ell_{i,j}) \bmod N$ are exact i.i.d. uniform on $\{0, \dots, N-1\}$, so $\mathbb{E}[K_{\mathrm{root}}(x)] = \mu_{\mathrm{root}}$ and $\operatorname{Var}(K_{\mathrm{root}}(x)) = N_{\mathrm{leaves}}(N^2 - 1)/12 < 2^{2 h_D} N^2 / 12$. Chebyshev's inequality gives $\Pr_\ell[|K_{\mathrm{root}}(x) - \mu_{\mathrm{root}}| > 8 \cdot 2^{h_D} N] \le \frac{2^{2 h_D} N^2 / 12}{64 \cdot 2^{2 h_D} N^2} = \frac{1}{768}$. $\square$

**Lemma 3.6 (Rank-Sum QFT Lower Bound).** *Let $|\psi\rangle = L^{-1/2}\sum_{w=0}^{L-1} e^{2\pi i a_w \theta} |w\rangle$ with integer labels $a_w \in \{0, \dots, M_{\mathrm{qft}} - 1\}$, multiplicity counts $n_a = |\{w : a_w = a\}|$, collision count $C_0 = \sum_a n_a(n_a - 1)$, and $S_r = \{a : n_a > r\}$. Suppose $j^* \in \{0, \dots, M_{\mathrm{qft}} - 1\}$ satisfies $|2\pi a_w (\theta - j^*/M_{\mathrm{qft}})| \le \phi_{\max} < \pi/2$ for all $w$. Reversibly map $|w\rangle \mapsto |a_w\rangle|r_w\rangle$ (where $r_w \in \{0, \dots, n_{a_w}-1\}$), apply exact $\mathrm{QFT}_{M_{\mathrm{qft}}}^\dagger$ to $|a_w\rangle$, and measure it. Then:*

$$
P_{\mathrm{exact}}(\text{measure } j^*) \ge \frac{\cos^2(\phi_{\max})}{M_{\mathrm{qft}} L} \sum_{r=0}^{\infty} |S_r|^2 \ge \frac{\cos^2(\phi_{\max}) \, L}{4 M_{\mathrm{qft}} \lceil 1 + C_0 / L \rceil}.
$$

*Proof.* Conditioned on $|r_w\rangle = |r\rangle$, the amplitude on $|j^*\rangle|r\rangle$ is $(M_{\mathrm{qft}} L)^{-1/2} \sum_{a \in S_r} e^{i\delta_{a,r}}$ with $|\delta_{a,r}| \le \phi_{\max}$, whose real part is at least $\cos(\phi_{\max}) |S_r| / \sqrt{M_{\mathrm{qft}} L}$. Summing squared moduli over $r \ge 0$ gives the first inequality. Letting $K = \lceil 1 + C_0/L \rceil$, since $\sum_{r=0}^\infty |S_r| = L$ and $\sum_{r=0}^\infty (2r+1)|S_r| = L + C_0$, we have $\sum_{r=K}^\infty |S_r| \le (L+C_0)/(2K+1) < L/2$, so $\sum_{r=0}^{K-1} |S_r| > L/2$, and Cauchy–Schwarz yields $\sum_{r=0}^\infty |S_r|^2 \ge \frac{1}{K}(\sum_{r=0}^{K-1}|S_r|)^2 > \frac{L^2}{4K}$. $\square$
