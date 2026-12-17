# CHUNKLOW-D64: Linear-Sample, Linear-Qubit Chunked Low-Bit-Zeroing Collimation for DCP

## 0. Overview and Main Theorem

For every integer $N \ge 2$ and every unknown secret $s \in \mathbb{Z}/N\mathbb{Z}$, set $n = \lceil \log_2 N \rceil$. We specify a single uniform algorithm **CHUNKLOW-D64** in the challenge's uniform classical controller plus Clifford+T quantum circuit model (`dcp-uniform-clifford-t-bit-operations-v1`), parameterized by a fixed threshold $n_0 = 16384$ and fixed tree depth $D = 63$:

- For $n < n_0$, CHUNKLOW-D64 runs the exact exhaustive shift-testing baseline (§1).
- For $n \ge n_0$, CHUNKLOW-D64 sets $m = \lfloor n / 64 \rfloor \ge 256$, factors $N = 2^a N_{\mathrm{odd}}$ with $N_{\mathrm{odd}}$ odd, recovers $s_2 = s \bmod N_{\mathrm{odd}}$ in at most $68$ chunks of $b = m - 14$ bits (or one chunk when $a > 63m$) via depth-first low-bit-zeroing collimation trees, recovers $t = ((s - s_2)/N_{\mathrm{odd}}) \bmod 2^a$ bottom-up in at most $65$ chunks, and verifies the resulting at most $4$ full candidates (§4).

**Theorem 0.1 (Joint Guarantees of CHUNKLOW-D64).** *For every integer $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$, with $n = \lceil \log_2 N \rceil$, given independent ideal copies of $\rho_s$ ($\epsilon(n) = 0$), the single algorithm CHUNKLOW-D64 outputs the entire secret $s$ with unconditional probability greater than $3/4$ (and at least $0.98$ for $n \ge 16384$, hence strictly above $2/3$ for all $N \ge 2$). On every execution branch—including every aborted tree, failed test, rejected candidate, classical preprocessing, circuit generation, gate synthesis, memory/wire addressing charge $\lceil \log_2(M+2) \rceil$, reset, and cleanup—the four resources jointly satisfy:*

$$
T(N,s) = O\!\left(n^3 2^{n/64}\right), \qquad
S_C(N,s) = O\!\left(n 2^{n/64}\right), \qquad
S_Q(N,s) = O(n), \qquad
Q(N,s) = O(n),
$$

*with absolute hidden constants independent of $N$, $s$, and measurement outcomes. The exact growth indices are $g(B_T) = 1$, $g(B_C) = 1$, $g(B_Q) = 0$, and $g(B_{\mathrm{samples}}) = 0$.*

This result is a linear-sample, linear-qubit asymptotic tradeoff with time growth index $1$ and explicit exponent $n/64$. Its constant prefactors (such as $2^{240}$ in $Q$) are large; no practical finite-size speedup, optimality, positive error tolerance, or $2^{O(n^{1/3})}$ time bound is claimed.

---

## 1. Finite Branch ($n < 16384$)

When $n = \lceil \log_2 N \rceil < n_0 = 16384$, run exhaustive shift testing: for each $t = 0, 1, \dots, N-1$, acquire $k = n + 2$ fresh copies of $\rho_s$, one at a time. On each copy, apply controlled subtraction of $t$ modulo $N$ to the second register conditioned on the first qubit being $|1\rangle$ (§2.1), apply $H$ to the first qubit, measure in the computational basis, and reset/discard the copy. If any of the $k$ outcomes is $1$, reject $t$ and continue to $t + 1$; if all $k$ outcomes are $0$, output $t$ and halt. If no $t$ passes, output $0$.

**Correctness and cost.** On $|\psi_{x,s}\rangle$, controlled subtraction produces $(|0,x\rangle + |1,(x+s-t)\bmod N\rangle)/\sqrt{2}$. For $t = s$, the first qubit is $|+\rangle$ and passes with probability $1$. For $t \neq s$, the two second-register basis states are distinct, so tracing out the second register yields $I/2$ on the first qubit and each test passes with probability $1/2$ independently. Hence an incorrect $t$ passes all $k$ tests with probability $2^{-k}$, and by a union bound over the $N-1$ wrong values, the failure probability is at most $(N-1)2^{-(n+2)} < 1/4$, so success probability is $> 3/4$. Since $n < 16384$ is a finite set, worst-case $T, S_C, S_Q, Q$ are bounded by absolute constants, absorbed into the big-$O$ constants of Theorem 0.1 (noting all four envelopes $n^3 2^{n/64}$, $n 2^{n/64}$, $n$, $n$ are $\ge 1$ for every $n \ge 1$).

---

Primitive subroutines (§2.1–§2.4, including controlled modular shifting, Kitaev label extraction, binary-trie QROM, banded Griffiths–Niu semiclassical inverse QFT, and unified $H^{\otimes q}$ phase verification) are specified and proved in `primitives.md`.

---

## 3. Low-Bit-Zeroing Collimation Trees and Exact Moment Lemmas

We use one unified depth-first binary collimation tree primitive with two modes: **integer mode** (for arbitrary modulus $N$) and **power-of-two mode** (for modulus $2^a$).

### 3.1 Tree Construction and Depth-First Execution

Fix integer parameters: depth $D_{\mathrm{tree}} \in \{0, 1, \dots, 64\}$, leaf qubit count $m_{\mathrm{leaf}} \in \{m, m+1\}$ (where $m = \lfloor n/64 \rfloor \ge 256$), leaf drop count $d_{\mathrm{drop}} \in \{1, 4\}$ (so $L_0 = 2^{m_{\mathrm{leaf}}} - d_{\mathrm{drop}}$), bucket-bit counts $b_1, \dots, b_{D_{\mathrm{tree}}} \in \{m_{\mathrm{leaf}} - 63, \dots, m_{\mathrm{leaf}}\}$ with $b_1 = \dots = b_{D_{\mathrm{tree}}-1} = m_{\mathrm{leaf}}$ (and $b_{D_{\mathrm{tree}}} \le m_{\mathrm{leaf}}$), and hard intermediate list cap $L_{\max} = 2^{70} \cdot 2^m$. Set $q_{\mathrm{reg}} = m + 72$ so every list index and intermediate unsigned sum fits comfortably in $q_{\mathrm{reg}}$ qubits without overflow.

A tree has $2^{D_{\mathrm{tree}}}$ leaves, evaluated **depth-first** (left child before right child) so at most one active state register per tree level $t \in \{0, \dots, D_{\mathrm{tree}}\}$ exists at any instant:

- **Leaf ($t = 0$):** Acquire $m_{\mathrm{leaf}}$ fresh DCP copies (shifted by a known running offset $v$ via §2.1), extract their labels $\tilde{k}_1, \dots, \tilde{k}_{m_{\mathrm{leaf}}} \in \{0,\dots,N-1\}$ via §2.2, and compute classically transformed integer labels $\ell_1, \dots, \ell_{m_{\mathrm{leaf}}} \in \{0, \dots, M_{\mathrm{mod}} - 1\}$ (specified in §4, with $M_{\mathrm{mod}} \in \{N, 2^{a_{\mathrm{rem}}}\}$). On the $m_{\mathrm{leaf}}$ retained phase qubits, compute a $1$-qubit ancilla testing whether the basis integer $x \in \{0,\dots,2^{m_{\mathrm{leaf}}}-1\}$ satisfies $x \ge d_{\mathrm{drop}}$ ($O(m_{\mathrm{leaf}})$ gates), and measure the ancilla. If the outcome is $0$ (probability $d_{\mathrm{drop}} 2^{-m_{\mathrm{leaf}}}$), **abort the entire tree** (reset all qubits to $|0\rangle$ and return `ABORT`). Otherwise, shift the index register by $-d_{\mathrm{drop}}$ (reversible subtraction) into $q_{\mathrm{reg}}$ qubits so basis states are $w \in \{0, \dots, L_0 - 1\}$ corresponding to $x = w + d_{\mathrm{drop}}$. Classically compute the leaf label table $\alpha[w] = \big(\sum_{i=1}^{m_{\mathrm{leaf}}} x_i \ell_i\big) \bmod M_{\mathrm{mod}} \in \{0, \dots, M_{\mathrm{mod}} - 1\}$ in $O(n 2^{m_{\mathrm{leaf}}})$ bit operations by iterative Gray-code / prefix-subset addition mod $M_{\mathrm{mod}}$.

- **Internal merge node (level $t \in \{1, \dots, D_{\mathrm{tree}}\}$, zeroing $b_t$ bits):** Given left child register $|u\rangle$ ($0 \le u < L_1 \le L_{\max}$) with classical labels $\alpha[0..L_1-1]$ and right child register $|v\rangle$ ($0 \le v < L_2 \le L_{\max}$) with classical labels $\beta[0..L_2-1]$:
  1. *Counting sort right list by low $b_t$ bits:* Classically sort $\{0, \dots, L_2-1\}$ by $\beta[v] \bmod 2^{b_t}$ into a permutation $\pi$ (producing sorted arrays `start[0..2^{b_t}-1]` and `count[0..2^{b_t}-1]`). Reversibly permute the right quantum register $|v\rangle \mapsto |\pi(v)\rangle$ using two size-$L_2$ QROMs ($|v\rangle|0\rangle \mapsto |v\rangle|\pi(v)\rangle \mapsto |0\rangle|\pi(v)\rangle$) and reorder $\beta$ accordingly.
  2. *Coherent residue measurement:* Using a size-$L_1$ QROM and a size-$L_2$ QROM, load $\alpha[u] \bmod 2^{b_t}$ and $\beta[v] \bmod 2^{b_t}$ into two $b_t$-qubit ancillas, compute $y = (\alpha[u] + \beta[v]) \bmod 2^{b_t}$ into a $b_t$-qubit output ancilla, uncompute both loaded residues via reverse QROMs, and measure $y \in \{0, \dots, 2^{b_t}-1\}$ in the computational basis.
  3. *Classical pair counting and hard cap check:* For each $u \in \{0,\dots,L_1-1\}$, let $r(u) = (y - \alpha[u]) \bmod 2^{b_t}$. Because $\beta$ is sorted by low $b_t$ bits, the indices $v$ matching $u$ form the single contiguous interval $[\mathrm{start}[r(u)], \, \mathrm{start}[r(u)] + \mathrm{count}[r(u)])$. Compute $N_y = \sum_{u=0}^{L_1-1} \mathrm{count}[r(u)]$ classically. (Since $y$ was observed with nonzero probability, $N_y \ge 1$.) If $N_y > L_{\max}$, **abort the entire tree** (reset all qubits to $|0\rangle$ and return `ABORT`).
  4. *Contiguous-interval rank compression:* Compute prefix sums $\mathrm{offset}[u] = \sum_{u' < u} \mathrm{count}[r(u')]$ and $\mathrm{vmin}[u] = \mathrm{start}[r(u)]$ for $u = 0, \dots, L_1-1$, and construct the classical output tables $u_{\mathrm{out}}[w]$, $v_{\mathrm{out}}[w]$, and new integer labels $\gamma[w] = (\alpha[u_{\mathrm{out}}[w]] + \beta[v_{\mathrm{out}}[w]] - y)/2^{b_t}$ for $w = 0, \dots, N_y - 1$ (exact integer division since $\alpha + \beta \equiv y \pmod{2^{b_t}}$). Notice that in **power-of-two mode** with modulus $2^a$, $\gamma[w]$ is reduced modulo $2^{a - \sum_{i=1}^t b_i}$; in **integer mode**, $\gamma[w]$ is **not** reduced modulo $N$.
  5. *Quantum register compression:* Using a size-$L_1$ QROM on $|u\rangle$, load $\mathrm{offset}[u]$ and $\mathrm{vmin}[u]$ into two $q_{\mathrm{reg}}$-qubit ancillas, compute $w = \mathrm{offset}[u] + (v - \mathrm{vmin}[u])$ into a fresh $q_{\mathrm{reg}}$-qubit output register, and uncompute $\mathrm{offset}[u], \mathrm{vmin}[u]$ by reverse QROM. Finally, run a size-$N_y$ QROM on $|w\rangle$ to XOR $(u_{\mathrm{out}}[w], v_{\mathrm{out}}[w])$ into $|u\rangle|v\rangle$, clearing both child registers identically to $|0\rangle|0\rangle$. Free the child classical arrays and return $(|w\rangle, \gamma[0..N_y-1])$.

Notice that on every post-measurement branch, the surviving superposition $\mathcal{B}_Y$ consists of all leaf tuples $x = (x^{(1)}, \dots, x^{(2^{D_{\mathrm{tree}}})}) \in \{d_{\mathrm{drop}}, \dots, 2^{m_{\mathrm{leaf}}}-1\}^{2^{D_{\mathrm{tree}}}}$ whose deterministic intermediate residues match the observed tuple $Y = (y_v)_v$. Up to a global phase determined purely by $Y$ and $s$, the root state is

$$
|\psi_{\mathrm{root}}\rangle = \frac{1}{\sqrt{|\mathcal{B}_Y|}} \sum_{w=0}^{|\mathcal{B}_Y|-1} \omega_{\mathrm{eff}}^{\gamma[w] \cdot s_{\mathrm{eff}}} |w\rangle.
$$

### 3.2 Exact Congruence Equivalence and Moment Bounds

For any internal node $v$ at level $t \in \{1, \dots, D_{\mathrm{tree}}\}$, let $K_v(x) = \sum_{j \in \mathrm{leaves}(v)} \alpha^{(j)}(x^{(j)}) \in \mathbb{Z}_{\ge 0}$ be the unreduced sum of leaf labels in the subtree of $v$, and let $B_t = \sum_{i=1}^t b_i$.

**Lemma 3.1 (Exact Congruence Equivalence).** *For any two leaf tuples $x, x'$, their full tree residue tuples coincide ($Y(x) = Y(x')$) if and only if $K_v(x) \equiv K_v(x') \pmod{2^{B_t}}$ for every internal node $v$ at every level $t \in \{1, \dots, D_{\mathrm{tree}}\}$. Moreover, when $Y(x) = Y(x')$, for every node $v$ at level $t$, the label difference satisfies $\gamma_v(x) - \gamma_v(x') = (K_v(x) - K_v(x')) / 2^{B_t}$ (in integer mode, and modulo $2^{a - B_t}$ in power-of-two mode).*

*Proof.* By induction on $t$. For $t = 1$, $y_v(x) = K_v(x) \bmod 2^{b_1}$ and $\gamma_v(x) = (K_v(x) - y_v(x))/2^{b_1}$, so both claims hold directly. For $t \ge 2$, suppose $Y(x) = Y(x')$ on all proper descendants of $v$, with children $L, R$. By the inductive hypothesis, $\gamma_L(x) = (K_L(x) - C_L)/2^{B_{t-1}}$ and $\gamma_R(x) = (K_R(x) - C_R)/2^{B_{t-1}}$ with constants $C_L, C_R$ depending only on the descendant residues (identical for $x$ and $x'$). Hence $(\gamma_L(x)+\gamma_R(x)) - (\gamma_L(x')+\gamma_R(x')) = (K_v(x) - K_v(x'))/2^{B_{t-1}}$. Therefore $y_v(x) = y_v(x') \iff (K_v(x)-K_v(x'))/2^{B_{t-1}} \equiv 0 \pmod{2^{b_t}} \iff K_v(x) \equiv K_v(x') \pmod{2^{B_t}}$, and when equal, $\gamma_v(x) - \gamma_v(x') = (K_v(x) - K_v(x'))/2^{B_t}$. In power-of-two mode, reducing modulo $2^{a - B_t}$ preserves both statements since $2^{B_t} \mid 2^a$. $\square$

Now assume that all leaf input labels $\ell^{(j)}_i$ are independent and uniform on $\{0, \dots, M_{\mathrm{mod}} - 1\}$, where either $M_{\mathrm{mod}} = N$ (integer mode, with $B_{\mathrm{root}} = B_{D_{\mathrm{tree}}} < n$ and $\eta = 2^{B_{\mathrm{root}}}/N$) or $M_{\mathrm{mod}} = 2^a$ (power-of-two mode, with $B_{\mathrm{root}} \le a$ and $\eta = 0$).

**Lemma 3.2 (Pivot Congruence Count and Quotient Linearity).** *Fix distinct $x \neq x'$ with nonempty leaf-difference support $S = \{j : x^{(j)} \neq x'^{(j)}\}$ of size $k = |S| \ge 1$. Let $A_t(S)$ be the number of internal nodes at level $t$ whose subtree intersects $S$, and set $\Pi(S) = \prod_{t=1}^{D_{\mathrm{tree}}} 2^{-b_t A_t(S)}$. Then:*
1. *$\Pr_\ell[Y(x) = Y(x')] \le (1 + \eta)^k \Pi(S)$ (with equality $\Pi(S)$ in power-of-two mode where $\eta = 0$).*
2. *In integer mode, for every integer $\Delta_0$ and every $\delta \in \mathbb{R}$:*
   - *$\Pr_\ell[Y(x) = Y(x') \text{ and } \gamma_{\mathrm{root}}(x) - \gamma_{\mathrm{root}}(x') = \Delta_0] \le \eta (1+\eta)^{k-1} \Pi(S)$.*
   - *$\big|\mathbb{E}_\ell[\mathbf{1}[Y(x)=Y(x')] \cdot e^{2\pi i (\gamma_{\mathrm{root}}(x) - \gamma_{\mathrm{root}}(x')) \delta}]\big| \le \frac{1}{2 \lfloor 1/\eta \rfloor \|\delta\|_{\mathbb{R}/\mathbb{Z}}} (1+\eta)^k \Pi(S)$ for $\delta \notin \mathbb{Z}$.*
3. *In power-of-two mode with $B_{\mathrm{root}} < a$, conditioned on $Y(x) = Y(x')$, the root difference $\gamma_{\mathrm{root}}(x) - \gamma_{\mathrm{root}}(x')$ is exactly uniform on $\mathbb{Z}/2^{a - B_{\mathrm{root}}}\mathbb{Z}$.*

*Proof.* For each $j \in S$, since $x^{(j)} \neq x'^{(j)}$, select one coordinate $i_j \in \{1,\dots,m_{\mathrm{leaf}}\}$ where $x^{(j)}_{i_j} \neq x'^{(j)}_{i_j}$, and condition on all other $\ell$-labels. Write $z_j = \ell^{(j)}_{i_j}$, which are $k$ independent uniform variables on $\{0, \dots, M_{\mathrm{mod}} - 1\}$. Because $x^{(j)}_{i_j} \neq x'^{(j)}_{i_j}$, exactly one of $\alpha^{(j)}(x^{(j)}), \alpha^{(j)}(x'^{(j)})$ depends on $z_j$ (as $(c + z_j) \bmod M_{\mathrm{mod}}$), while the other is fixed. Thus replacing $z_j$ by the bijectively shifted uniform variable $\tilde{z}_j \in \{0, \dots, M_{\mathrm{mod}} - 1\}$, we have $\alpha^{(j)}(x^{(j)}) - \alpha^{(j)}(x'^{(j)}) = \sigma_j \tilde{z}_j + c_j$ where $\sigma_j \in \{+1, -1\}$ and $c_j$ is fixed.

First count tuples $(r_j)_{j \in S} \in (\mathbb{Z}/2^{B_{\mathrm{root}}}\mathbb{Z})^k$ solving the system $K_v(x) - K_v(x') \equiv 0 \pmod{2^{B_t}}$ across all active internal nodes $v$ (Lemma 3.1). For each active internal node $v$ at level $t$, choose one leaf $j(v) \in S \cap \mathrm{leaves}(v)$. Nodes at the same level $t$ have disjoint leaf sets, so the pairs $(j(v), t)$ are all distinct. Decomposing each $r_j \in \{0,\dots,2^{B_{\mathrm{root}}}-1\}$ into mixed-radix digits $r_j = \sum_{t=1}^{D_{\mathrm{tree}}} d_{j,t} 2^{B_{t-1}}$ with $d_{j,t} \in \{0,\dots,2^{b_t}-1\}$, ordering the congruences bottom-up ($t = 1, \dots, D_{\mathrm{tree}}$), each node $v$ at level $t$ expresses $d_{j(v), t} \bmod 2^{b_t}$ uniquely in terms of lower-level digits and the non-pivot digits at level $t$. Hence the exact number of residue solutions $(r_j)_{j \in S} \in (\mathbb{Z}/2^{B_{\mathrm{root}}}\mathbb{Z})^k$ is $(2^{B_{\mathrm{root}}})^k \Pi(S)$.

For each residue solution $(r_j)_{j \in S}$, write $\tilde{z}_j = r_j + 2^{B_{\mathrm{root}}} q_j$. In integer mode ($M_{\mathrm{mod}} = N$), $q_j$ ranges independently and uniformly over $\{0, 1, \dots, Q_j - 1\}$ where $Q_j \in \{\lfloor N/2^{B_{\mathrm{root}}}\rfloor, \lceil N/2^{B_{\mathrm{root}}}\rceil\} = \{\lfloor 1/\eta \rfloor, \lceil 1/\eta \rceil\}$. Since $2^{B_{\mathrm{root}}} Q_j / N \le 2^{B_{\mathrm{root}}} (N/2^{B_{\mathrm{root}}} + 1)/N = 1 + \eta$, summing over all $(r_j)$ gives $\Pr[Y(x)=Y(x')] \le (1+\eta)^k \Pi(S)$, proving (1).

By Lemma 3.1, conditioned on $(r_j)_{j \in S}$, the root difference is $\gamma_{\mathrm{root}}(x) - \gamma_{\mathrm{root}}(x') = \sum_{j \in S} \sigma_j q_j + C(r_S)$. Fix one leaf $j^* \in S$ and all $q_j$ ($j \neq j^*$). At most one value of $q_{j^*}$ achieves any given integer $\Delta_0$, giving factor $1/Q_{j^*}$ in place of $1$, hence $\frac{2^{B_{\mathrm{root}}}}{N} (1+\eta)^{k-1} \Pi(S) = \eta (1+\eta)^{k-1} \Pi(S)$, proving the first bullet of (2). For the exponential sum, averaging over $q_{j^*} \in \{0, \dots, Q_{j^*} - 1\}$ gives

$$
\left| \frac{1}{Q_{j^*}} \sum_{q=0}^{Q_{j^*}-1} e^{2\pi i \sigma_{j^*} q \delta} \right| = \frac{|\sin(\pi Q_{j^*} \delta)|}{Q_{j^*} |\sin(\pi \delta)|} \le \frac{1}{2 Q_{j^*} \|\delta\|_{\mathbb{R}/\mathbb{Z}}} \le \frac{1}{2 \lfloor 1/\eta \rfloor \|\delta\|_{\mathbb{R}/\mathbb{Z}}},
$$

using $|\sin(\pi t)| \ge 2t$ for $t \in [0, 1/2]$, proving the second bullet of (2). Finally, in power-of-two mode ($M_{\mathrm{mod}} = 2^a$), $Q_j = 2^{a - B_{\mathrm{root}}}$ is exact for every $r_j$, so $q_{j^*}$ is exactly uniform on $\mathbb{Z}/2^{a - B_{\mathrm{root}}}\mathbb{Z}$, proving (3). $\square$

**Lemma 3.3 (Fixed-Point Generating Function).** *Let $U_0 = 1 + (L_0 - 1)(1 + \eta)$ and define recursively $U_t = 1 + 2^{-b_t}(U_{t-1}^2 - 1)$ for $t = 1, \dots, D_{\mathrm{tree}}$. Then for every node $v$ at level $t$ (ignoring aborts, i.e., over the ideal un-aborted measurement distribution $P(Y \mid \ell) = |\mathcal{B}_Y| / L_0^{2^{D_{\mathrm{tree}}}}$):*
1. *$\mathbb{E}_{\ell, Y}[|\mathcal{B}_v|] \le U_t$.*
2. *If $b_1 = \dots = b_t = m_{\mathrm{leaf}}$ and $U_0 \le 2^{m_{\mathrm{leaf}}} - 1$, then $U_t \le 2^{m_{\mathrm{leaf}}} - 1$ for every $t \ge 0$.*
3. *In integer mode, letting $C_0(Y,\ell) = |\{(x,x') \in \mathcal{B}_Y^2 : x \neq x', \gamma_{\mathrm{root}}(x) = \gamma_{\mathrm{root}}(x')\}|$ and $Z(\ell,Y) = |\mathcal{B}_Y|^{-1} \big|\sum_{x \in \mathcal{B}_Y} e^{2\pi i \gamma_{\mathrm{root}}(x)\delta}\big|^2$,*
   $$
   \mathbb{E}_{\ell, Y}\!\left[\frac{C_0(Y,\ell)}{|\mathcal{B}_Y|}\right] \le \eta (U_{D_{\mathrm{tree}}} - 1), \qquad
   \mathbb{E}_{\ell, Y}[Z(\ell, Y)] \le 1 + \frac{U_{D_{\mathrm{tree}}} - 1}{2\lfloor 1/\eta \rfloor \|\delta\|_{\mathbb{R}/\mathbb{Z}}}.
   $$
4. *In power-of-two mode with $M_{\mathrm{rem}} = 2^{a - B_{\mathrm{root}}}$, $\mathbb{E}_{\ell, Y}[C_0(Y,\ell)/|\mathcal{B}_Y|] = (U_{D_{\mathrm{tree}}} - 1)/M_{\mathrm{rem}}$, and for every nonzero $\Delta \in \mathbb{Z}/M_{\mathrm{rem}}\mathbb{Z}$ with $\delta = \Delta / M_{\mathrm{rem}}$, $\mathbb{E}_{\ell, Y}[Z(\ell, Y)] = 1$.*

*Proof.* Under $P(Y \mid \ell) = |\mathcal{B}_Y| / L_0^{2^{D_{\mathrm{tree}}}}$, the factor $|\mathcal{B}_Y|$ cancels in every sum weighted by $1/|\mathcal{B}_Y|$:

$$
\mathbb{E}_{\ell, Y}[|\mathcal{B}_{\mathrm{root}}|] = \frac{1}{L_0^{2^{D_{\mathrm{tree}}}}} \sum_{x, x'} \Pr_\ell[Y(x) = Y(x')] \le 1 + \sum_{\emptyset \neq S \subseteq [2^{D_{\mathrm{tree}}}]} (L_0 - 1)^{|S|} (1+\eta)^{|S|} \Pi(S),
$$

since for fixed $x$ and support $S$, there are $(L_0 - 1)^{|S|}$ choices of $x'$. By induction on $t$, $U_t = 1 + \sum_{\emptyset \neq S \subseteq [2^t]} ((L_0-1)(1+\eta))^{|S|} \Pi_t(S)$, because a nonempty $S$ in a depth-$t$ tree is any pair $(S_L, S_R) \neq (\emptyset, \emptyset)$ in the two depth-$(t-1)$ subtrees together with the active root at level $t$ (contributing factor $2^{-b_t}$). This proves (1) at any node $v$ at level $t$ by restricting to its depth-$t$ subtree. For (2), if $u \le B - 1$ with $B = 2^{m_{\mathrm{leaf}}}$, then $1 + B^{-1}(u^2 - 1) \le 1 + B^{-1}(B^2 - 2B) = B - 1$. For (3), the same cancellation gives

$$
\mathbb{E}_{\ell, Y}\!\left[\frac{C_0(Y,\ell)}{|\mathcal{B}_Y|}\right] = \frac{1}{L_0^{2^{D_{\mathrm{tree}}}}} \sum_{x \neq x'} \Pr_\ell[Y(x)=Y(x'), \gamma_{\mathrm{root}}(x)=\gamma_{\mathrm{root}}(x')] \le \eta(U_{D_{\mathrm{tree}}}-1),
$$

using Lemma 3.2(2) (and $(1+\eta)^{k-1} \le (1+\eta)^k$), and similarly expanding $Z(\ell, Y) = 1 + |\mathcal{B}_Y|^{-1}\sum_{x \neq x'} e^{2\pi i(\gamma_{\mathrm{root}}(x)-\gamma_{\mathrm{root}}(x'))\delta}$ and applying the triangle inequality with Lemma 3.2(2) yields the $Z$ bound. Part (4) follows identically from Lemma 3.2(3), since $\mathbb{E}[e^{2\pi i (\gamma(x)-\gamma(x'))\Delta/M_{\mathrm{rem}}} \mid Y(x)=Y(x')] = 0$. $\square$

**Lemma 3.4 (Deterministic Lower Tail of Root Bucket Size).** *Let $K_{\mathrm{total}} = \prod_{t=1}^{D_{\mathrm{tree}}} (2^{b_t})^{2^{D_{\mathrm{tree}}-t}}$ be the total number of possible residue tuples $Y$, and set $L_{\mathrm{target}} = (2^{m_{\mathrm{leaf}}})^{2^{D_{\mathrm{tree}}}} / K_{\mathrm{total}} = 2^{m_{\mathrm{leaf}} + (m_{\mathrm{leaf}} - b_{D_{\mathrm{tree}}})}$. For every fixed choice of labels $\ell$, under the ideal un-aborted measurement distribution,*

$$
\Pr_{Y \mid \ell}\!\left[|\mathcal{B}_Y| \le \frac{1}{8} L_{\mathrm{target}}\right] \le \frac{1}{8} \left(1 - d_{\mathrm{drop}} 2^{-m_{\mathrm{leaf}}}\right)^{-2^{D_{\mathrm{tree}}}}.
$$

*Proof.* $\Pr_{Y \mid \ell}[|\mathcal{B}_Y| \le \frac{1}{8} L_{\mathrm{target}}] = \sum_{Y : |\mathcal{B}_Y| \le \frac{1}{8} L_{\mathrm{target}}} \frac{|\mathcal{B}_Y|}{L_0^{2^{D_{\mathrm{tree}}}}} \le \frac{K_{\mathrm{total}} \cdot \frac{1}{8} L_{\mathrm{target}}}{(2^{m_{\mathrm{leaf}}} - d_{\mathrm{drop}})^{2^{D_{\mathrm{tree}}}}} = \frac{1}{8}(1 - d_{\mathrm{drop}} 2^{-m_{\mathrm{leaf}}})^{-2^{D_{\mathrm{tree}}}}$. $\square$

**Lemma 3.5 (Rank-Sum QFT Lower Bound).** *Let $|\psi\rangle = L^{-1/2}\sum_{w=0}^{L-1} e^{2\pi i a_w \theta} |w\rangle$ with integer labels $a_w \in \{0, \dots, M_{\mathrm{qft}} - 1\}$, multiplicity counts $n_a = |\{w : a_w = a\}|$, collision count $C_0 = \sum_a n_a(n_a - 1)$, and $S_r = \{a : n_a > r\}$. Suppose $j^* \in \{0, \dots, M_{\mathrm{qft}} - 1\}$ satisfies $|2\pi a_w (\theta - j^*/M_{\mathrm{qft}})| \le \phi_{\max} < \pi/2$ for all $w$. Reversibly map $|w\rangle \mapsto |a_w\rangle|r_w\rangle$ (where $r_w \in \{0, \dots, n_{a_w}-1\}$ is the rank of $w$ within bin $a_w$), apply exact $\mathrm{QFT}_{M_{\mathrm{qft}}}^\dagger$ to $|a_w\rangle$, and measure it (tracing out $|r_w\rangle$). Then:*

$$
P_{\mathrm{exact}}(\text{measure } j^*) \ge \frac{\cos^2(\phi_{\max})}{M_{\mathrm{qft}} L} \sum_{r=0}^{\infty} |S_r|^2 \ge \frac{\cos^2(\phi_{\max}) \, L}{4 M_{\mathrm{qft}} \lceil 1 + C_0 / L \rceil}.
$$

*Proof.* Conditioned on $|r_w\rangle = |r\rangle$, the amplitude on $|j^*\rangle|r\rangle$ is $(M_{\mathrm{qft}} L)^{-1/2} \sum_{a \in S_r} e^{i\delta_{a,r}}$ with $|\delta_{a,r}| \le \phi_{\max}$, whose real part is at least $\cos(\phi_{\max}) |S_r| / \sqrt{M_{\mathrm{qft}} L}$. Summing squared moduli over $r \ge 0$ gives the first inequality. For the second, note $\sum_{r=0}^\infty |S_r| = \sum_a n_a = L$ and $\sum_{r=0}^\infty (2r+1)|S_r| = \sum_a n_a^2 = L + C_0$. Set $K = \lceil 1 + C_0 / L \rceil \ge (L + C_0)/L$. Then $\sum_{r=K}^\infty |S_r| \le \frac{1}{2K+1}\sum_{r=K}^\infty (2r+1)|S_r| \le \frac{L+C_0}{2K+1} < \frac{L}{2}$, so $\sum_{r=0}^{K-1} |S_r| > L/2$. By Cauchy–Schwarz, $\sum_{r=0}^\infty |S_r|^2 \ge \sum_{r=0}^{K-1} |S_r|^2 \ge \frac{1}{K}\big(\sum_{r=0}^{K-1}|S_r|\big)^2 > \frac{L^2}{4K}$. $\square$

---

## 4. Full Algorithm CHUNKLOW-D64 for $n \ge 16384$

Given $N \ge 2$ with $n = \lceil \log_2 N \rceil \ge 16384$, compute $m = \lfloor n / 64 \rfloor \ge 256$ and factor $N = 2^a N_{\mathrm{odd}}$ ($N_{\mathrm{odd}}$ odd, $a \ge 0$) by counting trailing zero bits of $N$. Precompile once the $k_{\max} = \lceil\log_2(n+200)\rceil + 160$ single-qubit Clifford+T phase words $W_r$ (§2.4). Execute Phases A, B, and C below.

### Phase A: Recovering $s_2 = s \bmod N_{\mathrm{odd}}$

Phase A splits on whether $a \le 63m$ (Case 2) or $a > 63m$ (Case 1).

#### Case 2: $a \le 63m$

Since $2^a N_{\mathrm{odd}} = N > 2^{n-1} \ge 2^{64m - 1}$, we have $N_{\mathrm{odd}} > 2^{m-1} \ge 2^{255}$. Set $b = m - 14 \ge 242$ and chunk count $R_{\mathrm{chunks}} = \lceil n / b \rceil$. Since $n \le 64m + 63$ and $m \ge 256$, $n/b \le (64m + 63)/(m - 14) = 64 + 959/(m - 14) < 68$, so $R_{\mathrm{chunks}} \le 68$.

Initialize $\hat{s}_2 = 0$. For $r = 1, 2, \dots, R_{\mathrm{chunks}}$:
- **Stopping check:** If $r \ge 2$ and $N_{\mathrm{odd}} < 4 \cdot 2^{(r-1)b}$, stop the loop.
- **CRT multiplier:** Set $B_{\mathrm{zero}} = 63m \ge a$ and $e = 63m - a \ge 0$. Since $\gcd(2, N_{\mathrm{odd}}) = 1$, compute $c \equiv 2^{(r-1)b} \cdot (2^e)^{-1} \pmod{N_{\mathrm{odd}}}$ via the extended Euclidean algorithm. By CRT, compute the unique $M_{\mathrm{mult}} \in \{0, \dots, N-1\}$ satisfying $M_{\mathrm{mult}} \equiv 1 \pmod{2^a}$ and $M_{\mathrm{mult}} \equiv c \pmod{N_{\mathrm{odd}}}$ (when $a = 0$, $M_{\mathrm{mult}} = c$). Because $\gcd(M_{\mathrm{mult}}, 2^a) = 1$ and $\gcd(M_{\mathrm{mult}}, N_{\mathrm{odd}}) = 1$, we have $\gcd(M_{\mathrm{mult}}, N) = 1$, so $M_{\mathrm{mult}}^{-1} \bmod N$ exists.
- **Tree interface:** Every tree in chunk $r$ uses **integer mode** with $D_{\mathrm{tree}} = 63$, $m_{\mathrm{leaf}} = m$, $d_{\mathrm{drop}} = 4$ ($L_0 = 2^m - 4$), $b_1 = \dots = b_{63} = m$. Each raw DCP copy is shifted by $-\hat{s}_2 \bmod N$ (§2.1), its label $\tilde{k}$ is extracted (§2.2), and its transformed leaf label is $\ell = (M_{\mathrm{mult}}^{-1} \cdot \tilde{k}) \bmod N$. Because $M_{\mathrm{mult}}^{-1}$ is invertible mod $N$, $\ell$ is uniformly distributed on $\{0, \dots, N-1\}$. At the root, every surviving $x \in \mathcal{B}_Y$ has raw sum $\sum x_i \ell_i = 2^{63m}\gamma[w] + Y_{\mathrm{offset}}$, hence original label sum $\sum x_i \tilde{k}_i \equiv M_{\mathrm{mult}}(2^{63m}\gamma[w] + Y_{\mathrm{offset}}) \pmod N$. Multiplying by the shifted secret $s' = (s - \hat{s}_2) \bmod N$ (which satisfies $s' \equiv s_2^{(r)} := (s_2 - \hat{s}_2) \bmod N_{\mathrm{odd}} \pmod{N_{\mathrm{odd}}}$) gives non-constant phase:

$$
\frac{M_{\mathrm{mult}} \cdot 2^a \cdot 2^e \cdot \gamma[w] \cdot s'}{2^a N_{\mathrm{odd}}} \equiv \frac{(M_{\mathrm{mult}} 2^e \bmod N_{\mathrm{odd}}) \gamma[w] s_2^{(r)}}{N_{\mathrm{odd}}} \equiv \frac{\gamma[w] \cdot u_r}{N_{\mathrm{odd}}} \pmod 1,
$$

where $u_r = (2^{(r-1)b} s_2^{(r)}) \bmod N_{\mathrm{odd}}$. Notice $\eta = 2^{63m}/N$ satisfies $2^{-m-63} \le \eta < 2^{-m+1}$, so:
  - $U_0 = 1 + (2^m - 5)(1 + \eta) < 1 + (2^m - 5)(1 + 2\cdot 2^{-m}) = 2^m - 2 - 10\cdot 2^{-m} < 2^m - 1$, hence $U_t \le 2^m - 1$ for all $t \le 63$ (Lemma 3.3(2)).
  - Every root integer label satisfies $0 \le \gamma[w] < 2^{63} N / 2^{63m} = 2^{63}/\eta \le 2^{m + 126} =: M_2$. Set $M_{\mathrm{qft}} = 4 M_2 = 2^{m + 128} = 2^p$ ($p = m + 128$).
- **Streaming candidate search and verification:** Repeat for $i = 1, \dots, R_{\mathrm{rep}} = 2^{154}$:
  1. Run one tree. If it aborts or $|\mathcal{B}_Y| \notin [\frac{1}{8} 2^m, 16 \cdot 2^m]$, skip to $i + 1$. Otherwise, reversibly map $|w\rangle|0^p\rangle|0^{q_{\mathrm{reg}}}\rangle \mapsto |0^{q_{\mathrm{reg}}}\rangle|\gamma[w]\rangle|r_w\rangle$ (padding $\gamma[w] < M_2$ with two leading zero qubits to $p = m+128$ qubits, using a contiguous QROM on $w$ followed by a sparse-key trie QROM on the distinct $(p+q_{\mathrm{reg}})$-bit keys $(\gamma[w], r_w)$ per §2.3), run $\widetilde{\mathrm{QFT}}_{4M_2}^\dagger$ (§2.4) on the $p$-qubit register, and record outcome $j_i \in \{0, \dots, 4M_2 - 1\}$.
  2. Immediately test $\hat{\theta}_i = j_i / (4M_2)$ using $K_{\mathrm{test}} = 25000$ fresh independent trees: on each tree, if it aborts or $|\mathcal{B}_Y| \notin [\frac{1}{8}2^m, 16\cdot 2^m]$, output `REJECT`; otherwise run the compiled $H^{\otimes q}$ verification circuit (§2.4) for $\hat{\theta}_i$.
  3. If at least $\frac{3}{40} K_{\mathrm{test}} = 1875$ verification trees output `ACCEPT`, record $\hat{\theta} = \hat{\theta}_i$ and break out of the $i$-loop. (If none accepts after $R_{\mathrm{rep}}$ trials, set $\hat{\theta} = 0$.)
- **Update $\hat{s}_2$:**
  - If $r = 1$: set $\hat{s}_2 \leftarrow \lfloor (\hat{\theta} - 2^{-(m-10)}) N_{\mathrm{odd}} \rfloor \bmod N_{\mathrm{odd}}$.
  - If $r \ge 2$: if $\hat{\theta} \ge 3/4$, set $\hat{u}_{\mathrm{lo}} = 0$; else set $\hat{u}_{\mathrm{lo}} = \max(0, \lfloor (\hat{\theta} - 2^{-(m-10)}) N_{\mathrm{odd}} \rfloor)$. Set $\Delta_s = \lfloor \hat{u}_{\mathrm{lo}} / 2^{(r-1)b} \rfloor$ and update $\hat{s}_2 \leftarrow (\hat{s}_2 + \Delta_s) \bmod N_{\mathrm{odd}}$.

After the $r$-loop ends, Case 2 outputs the $4$-element candidate list $\mathcal{C}_2 = \{(\hat{s}_2 + \nu) \bmod N_{\mathrm{odd}} : \nu \in \{0, 1, 2, 3\}\}$.

**Proof of Case 2 correctness (assuming all Kitaev extractions succeed).**
- *Good-tree probability:* By Lemma 3.4, $\Pr[|\mathcal{B}_Y| \le \frac{1}{8} 2^m] \le \frac{1}{8}(1 - 4\cdot 2^{-256})^{-2^{63}} < 1/7$. By Lemma 3.3(1) and Markov's inequality, $\Pr[|\mathcal{B}_Y| > 16\cdot 2^m] \le 1/16$, and $\Pr[\exists \text{ internal node } v \text{ with } |\mathcal{B}_v| > L_{\max} = 2^{70}2^m] \le (2^{63}-1)2^{-70} < 1/32$. By Lemma 3.3(3) and Markov's inequality, $\Pr[C_0/|\mathcal{B}_Y| > 16] \le \frac{\eta \cdot 2^m}{16} < \frac{2}{16} = 1/8$. The leaf-drop abort probability across $2^{63}$ leaves is at most $2^{63} \cdot 4 \cdot 2^{-256} = 2^{-191}$. Summing these five bounds gives $\frac{1}{7} + \frac{1}{16} + \frac{1}{32} + \frac{1}{8} + 2^{-191} < 0.362$, so a tree is *good* (no abort, $|\mathcal{B}_Y| \in [\frac{1}{8}2^m, 16\cdot 2^m]$, $C_0/|\mathcal{B}_Y| \le 16$) with probability $> 0.63$.
- *QFT discovery:* Set $j^* = \lfloor 4M_2 u_r / N_{\mathrm{odd}} \rceil \bmod (4M_2)$, so $\|u_r/N_{\mathrm{odd}} - j^*/(4M_2)\|_{\mathbb{R}/\mathbb{Z}} \le \frac{1}{8M_2}$. For every $w$, $\gamma[w] < M_2$, so $|2\pi \gamma[w] (u_r/N_{\mathrm{odd}} - j^*/(4M_2))| \le \pi/4$ and $\cos^2(\pi/4) = 1/2$. On a good tree, $L = |\mathcal{B}_Y| \ge 2^m/8$ and $K = \lceil 1 + C_0/L \rceil \le 17$; Lemma 3.5 directly gives $P_{\mathrm{exact}}(j^* \mid \text{good}) \ge \frac{\cos^2(\pi/4)\, L}{4 M_{\mathrm{qft}} K} \ge \frac{(1/2)(2^m/8)}{4 \cdot (4\cdot 2^{m+126}) \cdot 17} = \frac{1}{4352 \cdot 2^{126}} > 2^{-139} > 2^{-148}$. Subtracting compilation error $2^{-155}$ (Lemma 2.2) and multiplying by $0.63$, each tree outputs $j^*$ with unconditional probability $> 2^{-149}$. Over $R_{\mathrm{rep}} = 2^{154}$ independent trees, the probability that $j^*$ never appears is at most $(1 - 2^{-149})^{2^{154}} \le e^{-32} < 2^{-46}$.
- *Verification discrimination:* For $\hat{\theta} = j^*/(4M_2)$, on every good tree $|\text{phase error}| \le \pi/4$, so $P_{\mathrm{exact}}(\text{accept}) = \frac{L}{2^q} |\frac{1}{L}\sum e^{i\delta_w}|^2 \ge \frac{1}{2}\cos^2(\pi/4) = \frac{1}{4}$. Subtracting $2^{-155}$ and multiplying by $0.63$ gives unconditional acceptance probability $\ge 0.63(\frac{1}{4} - 2^{-155}) > 0.15 > 1/8$. Conversely, for any wrong candidate with $\|\delta\|_{\mathbb{R}/\mathbb{Z}} = \|u_r/N_{\mathrm{odd}} - \hat{\theta}\|_{\mathbb{R}/\mathbb{Z}} \ge 2^{-(m-10)}$, let $\mathcal{G}_{\mathrm{ok}}(\ell)$ be the set of residue tuples $Y$ triggering no leaf drop, no intermediate cap abort, and satisfying $|\mathcal{B}_Y| \in [\frac{1}{8}2^m, 16\cdot 2^m]$. Because intermediate aborts depend deterministically on $(\ell, Y)$, every $Y \in \mathcal{G}_{\mathrm{ok}}(\ell)$ occurs with actual probability $\Pr[\text{no leaf drop}] \cdot |\mathcal{B}_Y|/L_0^{2^{63}} \le |\mathcal{B}_Y|/L_0^{2^{63}}$ (its ideal un-aborted probability), and for $Y \in \mathcal{G}_{\mathrm{ok}}(\ell)$, $P_{\mathrm{exact}}(\mathrm{accept}) \le Z(\ell, Y)/|\mathcal{B}_Y| \le 8 Z(\ell, Y)/2^m$, while $Z(\ell, Y) \ge 0$ everywhere. Since $\lfloor 1/\eta \rfloor \ge 2^{m-1} - 1 \ge 2^{m-2}$ ($m \ge 256$), Lemma 3.3(3) gives unconditional expected exact acceptance probability at most $\mathbb{E}^{\mathrm{ideal}}_{\ell, Y}[8 Z(\ell, Y)/2^m] \le \frac{8}{2^m}\big(1 + \frac{2^m}{2^{m-1} \cdot 2^{-(m-10)}}\big) = 8\cdot 2^{-m} + \frac{16}{1024} < 0.016$; adding compilation error $2^{-155}$ yields unconditional false-accept probability $< 0.025 = 1/40$. Since the threshold $3/40 = 0.075$ is at distance $\ge 1/20$ from both $1/8$ and $1/40$, Hoeffding's inequality bounds the error probability on any fixed candidate by $\exp(-2 K_{\mathrm{test}} (1/20)^2) = e^{-125}$. Union-bounding over all $\le R_{\mathrm{rep}} = 2^{154}$ candidates gives failure probability $\le 2^{154} e^{-125} < 2^{-25}$ per chunk.
- *Chunk invariant:* Assuming every chunk's accepted $\hat{\theta}$ satisfies $\|u_r/N_{\mathrm{odd}} - \hat{\theta}\|_{\mathbb{R}/\mathbb{Z}} < 2^{-(m-10)}$:
  - After $r = 1$: $s_2^{(2)} = (s_2 - \hat{s}_2) \bmod N_{\mathrm{odd}} \in [0, 2^{-(m-11)} N_{\mathrm{odd}} + 1)$. Since $N_{\mathrm{odd}} > 2^{m-1}$, $1 < 2^{-(m-11)} N_{\mathrm{odd}}$ and $2^{-(m-11)} N_{\mathrm{odd}} + 1 < 2^{-(m-12)} N_{\mathrm{odd}} = \frac{1}{4} N_{\mathrm{odd}}/2^b < \frac{1}{2} N_{\mathrm{odd}}/2^b$.
  - For $r \ge 2$, suppose $0 \le s_2^{(r)} < \frac{1}{2} N_{\mathrm{odd}} / 2^{(r-1)b}$ (so $u_r = 2^{(r-1)b} s_2^{(r)} \in [0, \frac{1}{2} N_{\mathrm{odd}})$ without wraparound). Since $2^{-(m-10)} < 1/4$, the clamping rule ensures $\hat{u}_{\mathrm{lo}} \le u_r < \hat{u}_{\mathrm{lo}} + 2^{-(m-11)} N_{\mathrm{odd}} + 1$ in $\mathbb{Z}$. Subtracting $2^{(r-1)b} \Delta_s \in (\hat{u}_{\mathrm{lo}} - 2^{(r-1)b}, \hat{u}_{\mathrm{lo}}]$ yields $0 \le s_2^{(r+1)} = s_2^{(r)} - \Delta_s < 1 + \frac{2^{-(m-11)} N_{\mathrm{odd}}}{2^{(r-1)b}} = 1 + \frac{1}{8}\frac{N_{\mathrm{odd}}}{2^{rb}}$. If $\frac{N_{\mathrm{odd}}}{2^{rb}} \ge 4$, then $1 \le \frac{1}{4}\frac{N_{\mathrm{odd}}}{2^{rb}}$, so $s_2^{(r+1)} < \frac{3}{8}\frac{N_{\mathrm{odd}}}{2^{rb}} < \frac{1}{2}\frac{N_{\mathrm{odd}}}{2^{rb}}$, preserving the invariant. If $\frac{N_{\mathrm{odd}}}{2^{rb}} < 4$, then $s_2^{(r+1)} < 1.5$ (so $s_2^{(r+1)} \in \{0, 1\} \subset \{0,1,2,3\}$) and the loop halts.
  - Since $2^{R_{\mathrm{chunks}} b} \ge 2^n \ge N_{\mathrm{odd}}$, the loop terminates within $\le 68$ chunks with $s_2 \in \mathcal{C}_2$ except with probability $\le 68(2^{-46} + 2^{-25}) < 2^{-18}$.

#### Case 1: $a > 63m$

Here $N_{\mathrm{odd}} = N/2^a \le 2^n / 2^{63m+1} \le 2^{m + 62}$.
- If $N_{\mathrm{odd}} = 1$, output $\mathcal{C}_2 = \{0\}$ immediately.
- If $3 \le N_{\mathrm{odd}} \le 2^{m + 62}$: set $m_1 = \lceil a / 64 \rceil$. Since $63m < a \le n \le 64m + 63$, we have $252 \le m_1 \le m + 1$, and $r_{\mathrm{top}} = a - 63 m_1 \in \{m_1 - 63, \dots, m_1\}$ (in particular $r_{\mathrm{top}} \ge 189$). Compute Bezout integers $u_B, v_B$ with $u_B N_{\mathrm{odd}} + v_B 2^a = 1$. Then $\frac{\tilde{k} s}{2^a N_{\mathrm{odd}}} = \frac{\tilde{k}(u_B N_{\mathrm{odd}} + v_B 2^a) s}{2^a N_{\mathrm{odd}}} \equiv \frac{k_1 s_1}{2^a} + \frac{k_2 s_2}{N_{\mathrm{odd}}} \pmod 1$, where $k_1 = (\tilde{k} u_B) \bmod 2^a$ and $k_2 = (\tilde{k} v_B) \bmod N_{\mathrm{odd}}$. Since $\gcd(u_B, 2^a) = \gcd(v_B, N_{\mathrm{odd}}) = 1$, CRT makes $\tilde{k} \mapsto (k_1, k_2)$ a bijection $\mathbb{Z}/N\mathbb{Z} \to \mathbb{Z}/2^a\mathbb{Z} \times \mathbb{Z}/N_{\mathrm{odd}}\mathbb{Z}$, so $k_1$ and $k_2$ are independent and uniform on $\mathbb{Z}/2^a\mathbb{Z}$ and $\mathbb{Z}/N_{\mathrm{odd}}\mathbb{Z}$.

  Run trees in **power-of-two mode** on the $k_1$ labels ONLY (with $M_{\mathrm{mod}} = 2^a$, $D_{\mathrm{tree}} = 64$, $m_{\mathrm{leaf}} = m_1$, $d_{\mathrm{drop}} = 1$, $b_1 = \dots = b_{63} = m_1$, $b_{64} = r_{\mathrm{top}}$), while carrying the independent $k_2$ leaf sums modulo $N_{\mathrm{odd}}$ classically alongside each label ($\gamma_2[w] = (\sum_{j,i} x^{(j)}_i k^{(j)}_{2,i}) \bmod N_{\mathrm{odd}}$). Because $B_{64} = 63m_1 + r_{\mathrm{top}} = a$, at the root $K_1(x) \equiv Y_{\mathrm{offset}} \pmod{2^a}$ for all $x \in \mathcal{B}_Y$, so $s_1$ disappears completely and the root state is $|\mathcal{B}_Y|^{-1/2}\sum_w e^{2\pi i \gamma_2[w] s_2 / N_{\mathrm{odd}}}|w\rangle$.

  Here $L_{\mathrm{target}} = 2^{m_1 + (m_1 - r_{\mathrm{top}})} \in [2^{m_1}, 2^{63} 2^{m_1}]$, so $16 L_{\mathrm{target}} \le 2^{67} 2^{m_1} \le 2^{68} 2^m < L_{\max} = 2^{70} 2^m$ (the hard cap never clips a good root tree). By Lemma 3.3(2) on levels $1..63$, $U_{63} \le 2^{m_1} - 1$, so $U_{64} = 1 + 2^{-r_{\mathrm{top}}}(U_{63}^2 - 1) \le 1 + 2^{-r_{\mathrm{top}}}(2^{2m_1} - 2^{m_1+1}) = L_{\mathrm{target}} - 2^{m_1+1-r_{\mathrm{top}}} + 1 < L_{\mathrm{target}}$ (as $r_{\mathrm{top}} \le m_1$). Set $M_1 = 2^{\lceil \log_2 N_{\mathrm{odd}} \rceil} \in [N_{\mathrm{odd}}, 2N_{\mathrm{odd}})$ and $M_{\mathrm{qft}} = 4M_1$. Note that conditioned on $(k_1, Y)$, the $k_2$ labels are still completely independent and uniform on $\mathbb{Z}/N_{\mathrm{odd}}\mathbb{Z}$, so for every $x \neq x' \in \mathcal{B}_Y$, $\gamma_2(x) - \gamma_2(x')$ is exactly uniform on $\mathbb{Z}/N_{\mathrm{odd}}\mathbb{Z}$. Hence $\mathbb{E}_{k_2}[C_0 / |\mathcal{B}_Y| \mid k_1, Y] = (|\mathcal{B}_Y| - 1)/N_{\mathrm{odd}} < |\mathcal{B}_Y|/N_{\mathrm{odd}}$.

  Run streaming search for $i = 1, \dots, R_{c1} = 2^{80}$:
  1. Run one tree; if it aborts or $|\mathcal{B}_Y| \notin [\frac{1}{8} L_{\mathrm{target}}, 16 L_{\mathrm{target}}]$, skip. Otherwise map $|w\rangle|0^{p_1}\rangle|0^{q_{\mathrm{reg}}}\rangle \mapsto |0^{q_{\mathrm{reg}}}\rangle|\gamma_2[w]\rangle|r_w\rangle$ (padding $\gamma_2[w] < M_1$ with two leading zero qubits to $p_1 = \lceil \log_2 N_{\mathrm{odd}} \rceil + 2$ qubits, via contiguous QROM + sparse-key trie QROM per §2.3), apply $\widetilde{\mathrm{QFT}}_{4M_1}^\dagger$, obtain $j_i$, and round $\hat{s}_{2,i} = \lfloor N_{\mathrm{odd}} j_i / (4M_1) + 1/2 \rfloor \bmod N_{\mathrm{odd}}$.
  2. Test $\hat{s}_{2,i}$ with $K_{c1} = 4000$ fresh trees using the $H^{\otimes q}$ verification circuit for $\hat{\theta} = \hat{s}_{2,i}/N_{\mathrm{odd}}$ (accepting trees only when un-aborted and $|\mathcal{B}_Y| \in [\frac{1}{8}L_{\mathrm{target}}, 16L_{\mathrm{target}}]$). If at least $\frac{1}{8} K_{c1} = 500$ accept, set $\mathcal{C}_2 = \{\hat{s}_{2,i}\}$ and break.

  *Correctness of Case 1:* A tree is good ($|\mathcal{B}_Y| \in [\frac{1}{8}L_{\mathrm{target}}, 16L_{\mathrm{target}}]$, no internal node at levels $1..63$ exceeds $L_{\max} = 2^{70} 2^m \ge 2^{69} 2^{m_1}$, no leaf drop, and $C_0/|\mathcal{B}_Y| \le 8|\mathcal{B}_Y|/N_{\mathrm{odd}}$) with probability $> 1 - (\frac{1}{7} + \frac{1}{16} + \frac{1}{32} + \frac{1}{8} + 2^{-188}) > 0.63$. On a good tree, $K = \lceil 1 + C_0/L \rceil \le 2 + 8L/N_{\mathrm{odd}}$, and Lemma 3.5 with $j^* = \lfloor 4M_1 s_2 / N_{\mathrm{odd}} \rceil$ ($\cos^2(\pi/4) = 1/2$) gives $P_{\mathrm{exact}}(j^*) \ge \frac{L}{32 M_1 K} \ge \frac{1}{64(2 N_{\mathrm{odd}}/L + 8)} \ge \frac{1}{64(2^{67} + 8)} > 2^{-74}$ (since $N_{\mathrm{odd}}/L \le 2^{m_1+63}/(\frac{1}{8}2^{m_1}) = 2^{66}$). Notice $j^*$ rounds uniquely to $s_2$ because $|N_{\mathrm{odd}} j^*/(4M_1) - s_2| \le N_{\mathrm{odd}}/(8M_1) \le 1/8 < 1/2$. Unconditionally each tree outputs $s_2$ with probability $> 0.63(2^{-74} - 2^{-155}) > 2^{-75}$, so $R_{c1} = 2^{80}$ misses $s_2$ with probability $\le e^{-32} < 2^{-46}$. In verification, $\hat{s}_2 = s_2$ has zero phase error, hence unconditional accept probability $\ge 0.63(\frac{1}{2} - 2^{-155}) > 1/4$; any $\hat{s}_2 \neq s_2$ has $\mathbb{E}_{k_2}[e^{2\pi i(\gamma_2(x)-\gamma_2(x'))(s_2-\hat{s}_2)/N_{\mathrm{odd}}} \mid k_1, Y] = 0$ identically, so by the same abort-monotonicity argument as Case 2, $\mathbb{E}[Z] = 1$ and unconditional false-accept probability $\le 8\cdot 2^{-m_1} + 2^{-155} < 1/100$. Threshold $1/8$ has gap $\ge 1/10$ from both, so Hoeffding gives error $\le 2^{80} e^{-2\cdot 4000 (1/10)^2} = 2^{80} e^{-80} < 2^{-30}$.

### Phase B: Recovering $t \in \mathbb{Z}/2^a\mathbb{Z}$ for Each Candidate in $\mathcal{C}_2$

If $a = 0$, set $\mathcal{C}_{\mathrm{full}} = \mathcal{C}_2$ and proceed to Phase C. Otherwise ($a \ge 1$), for each $c \in \mathcal{C}_2$ (at most $4$ candidates), run the following bottom-up loop to produce a full candidate $\tilde{s}_c$:

Initialize $a_{\mathrm{rem}} = a$, $\hat{s}_{\mathrm{run}} = c$. While $a_{\mathrm{rem}} > 0$:
- Set $q_2 = \lfloor (a_{\mathrm{rem}} - 1)/m \rfloor \in \{0, 1, \dots, 64\}$ and $c_1 = a_{\mathrm{rem}} - q_2 m \in \{1, \dots, m\}$, so $B_{\mathrm{root}} = q_2 m = a_{\mathrm{rem}} - c_1$ and $M_{\mathrm{rem}} = 2^{c_1}$.
- Every tree uses **power-of-two mode** with $M_{\mathrm{mod}} = 2^{a_{\mathrm{rem}}}$, $D_{\mathrm{tree}} = q_2 \le 64$, $m_{\mathrm{leaf}} = m$, $d_{\mathrm{drop}} = 1$ ($L_0 = 2^m - 1$), $b_1 = \dots = b_{q_2} = m$. Each raw DCP copy is shifted by $-\hat{s}_{\mathrm{run}} \bmod N$ (§2.1), its label $\tilde{k}$ is extracted (§2.2), and its leaf label is $\ell = \tilde{k} \bmod 2^{a_{\mathrm{rem}}}$ (exact uniform on $\mathbb{Z}/2^{a_{\mathrm{rem}}}\mathbb{Z}$ since $2^{a_{\mathrm{rem}}} \mid N$). Whenever $c = s_2$ and all previous chunks of $t$ were exact, the shifted secret is $N_{\mathrm{odd}} \cdot 2^{a - a_{\mathrm{rem}}} \cdot t_{\mathrm{rem}}$, so the phase is $\tilde{k} N_{\mathrm{odd}} 2^{a - a_{\mathrm{rem}}} t_{\mathrm{rem}} / (2^a N_{\mathrm{odd}}) \equiv \ell t_{\mathrm{rem}} / 2^{a_{\mathrm{rem}}} \pmod 1$. At the root (depth $q_2$), $q_2 m = a_{\mathrm{rem}} - c_1$ low bits are zeroed, so the phase is exactly $\gamma[w] \cdot t_{\mathrm{lo}} / 2^{c_1}$ where $t_{\mathrm{lo}} = t_{\mathrm{rem}} \bmod 2^{c_1} \in \{0, \dots, 2^{c_1}-1\}$.
- Run streaming search for $i = 1, \dots, R_{s1} = 12000$:
  1. Run one tree; if aborted or $|\mathcal{B}_Y| \notin [\frac{1}{8}2^m, 16\cdot 2^m]$, skip. Otherwise map $|w\rangle|0^{c_1}\rangle|0^{q_{\mathrm{reg}}}\rangle \mapsto |0^{q_{\mathrm{reg}}}\rangle|\gamma[w]\rangle|r_w\rangle$ (via contiguous QROM + sparse-key trie QROM per §2.3), apply $\widetilde{\mathrm{QFT}}_{2^{c_1}}^\dagger$, and record outcome $\hat{t}_i \in \{0, \dots, 2^{c_1}-1\}$.
  2. Test $\hat{t}_i$ with $K_{s1} = 1500$ fresh trees using the $H^{\otimes q}$ verification circuit for $\hat{\theta} = \hat{t}_i / 2^{c_1}$. If at least $\lceil K_{s1}/8 \rceil = 188$ accept, record $\hat{t}_{\mathrm{lo}} = \hat{t}_i$ and break. (Default $0$ if none accepts.)
- Update $\hat{s}_{\mathrm{run}} \leftarrow (\hat{s}_{\mathrm{run}} + N_{\mathrm{odd}} \cdot 2^{a - a_{\mathrm{rem}}} \cdot \hat{t}_{\mathrm{lo}}) \bmod N$ and $a_{\mathrm{rem}} \leftarrow a_{\mathrm{rem}} - c_1 = q_2 m$.

When $a_{\mathrm{rem}} = 0$, record $\tilde{s}_c = \hat{s}_{\mathrm{run}}$ in $\mathcal{C}_{\mathrm{full}}$.

*Correctness of Phase B (when $c = s_2$ and Kitaev succeeds):* By Lemma 3.3(2),(4), $U_t \le 2^m - 1$ for all $t \le q_2$, and $\mathbb{E}[C_0 / |\mathcal{B}_Y|] \le (2^m - 2)/2^{c_1}$. A tree is good ($|\mathcal{B}_Y| \in [\frac{1}{8}2^m, 16\cdot 2^m]$, no internal node exceeds $L_{\max} = 2^{70}2^m$, no leaf drop, and $C_0/|\mathcal{B}_Y| \le 8\cdot 2^m/2^{c_1}$) with probability $> 1 - (\frac{1}{7} + \frac{1}{16} + \frac{1}{32} + \frac{1}{8} + 2^{-192}) > 0.63$ (including $q_2 = 0$, where $|\mathcal{B}_Y| = 2^m - 1$ always and only $C_0$ and leaf drop apply). On a good tree, $K = \lceil 1 + C_0/L \rceil \le 2 + 8\cdot 2^m/2^{c_1} \le 10\cdot 2^m/2^{c_1}$ (since $2^{c_1} \le 2^m$). Because $t_{\mathrm{lo}}/2^{c_1}$ is an exact grid point of $\mathrm{QFT}_{2^{c_1}}^\dagger$ ($\phi_{\max} = 0$, $\cos(0) = 1$), Lemma 3.5 gives $P_{\mathrm{exact}}(t_{\mathrm{lo}}) \ge \frac{L}{4 \cdot 2^{c_1} K} \ge \frac{2^m / 8}{4 \cdot 2^{c_1} \cdot (10\cdot 2^m / 2^{c_1})} = \frac{1}{320}$. Unconditionally each tree outputs $t_{\mathrm{lo}}$ with probability $> 0.63(\frac{1}{320} - 2^{-155}) > \frac{1}{600}$, so $R_{s1} = 12000$ misses $t_{\mathrm{lo}}$ with probability $\le e^{-20}$. In verification, $\hat{t} = t_{\mathrm{lo}}$ accepts with probability $\ge 0.63(\frac{1}{2} - 2^{-155}) > 1/4$; any $\hat{t} \neq t_{\mathrm{lo}}$ has $\mathbb{E}[Z] = 1$ by Lemma 3.3(4), hence by the same abort-monotonicity argument as Case 2, unconditional false-accept probability $\le 8\cdot 2^{-m} + 2^{-155} < 1/100$. Threshold $188/1500 \approx 0.1253$ has gap $> 1/10$ from both $1/4$ and $1/100$, so Hoeffding gives error $\le R_{s1} e^{-2\cdot 1500 (1/10)^2} = 12000 e^{-30}$ per chunk. Since $a \le n \le 64m + 63$, there are at most $65$ chunks; the total Phase B failure probability for the true $c = s_2$ is at most $65(e^{-20} + 12000 e^{-30}) < 2^{-15}$.

### Phase C: Final Exact Verification of $\mathcal{C}_{\mathrm{full}}$

For each candidate $\tilde{s} \in \mathcal{C}_{\mathrm{full}}$ (at most $4$ candidates), run $10$ independent shift tests using $10$ fresh copies of $\rho_s$ (controlled subtraction of $\tilde{s} \bmod N$ and $X$-basis measurement, as in §1). Output the first $\tilde{s}$ passing all $10$ tests (or $0$ if none passes). The true $s$ passes with probability $1$; each wrong candidate passes with probability $2^{-10}$, giving union-bound error $\le 3 \cdot 2^{-10} < 0.003$.

---

## 5. Joint Correctness, Resource Accounting, Growth Indices, and Error Tolerance

### 5.1 Unconditional Full-Secret Success Probability

For $n < 16384$, §1 guarantees success probability $> 3/4$. For $n \ge 16384$, first bound total acquired copies $Q_{\max}(n)$ across all branches:
- Phase A (Case 2): at most $68$ chunks $\times 25001 \cdot 2^{154}$ trees $\times 2^{63} m$ copies/tree $< 2^{238} n$.
- Phase A (Case 1): at most $4001 \cdot 2^{80}$ trees $\times 2^{64}(m+1)$ copies/tree $< 2^{158} n$.
- Phase B: at most $4$ candidates $\times 65$ chunks $\times 12000 \cdot 1501$ trees $\times 2^{64} m$ copies/tree $< 2^{99} n$.
- Phase C: at most $40$ copies.

Thus on every execution branch, $Q(N, s) \le 2^{240} n$. By the union bound in §2.2, the probability that *any* Kitaev label extraction fails across the entire run is at most $2^{240} n \cdot 2^{-257}(n+2)^{-1} < 2^{-17} < 0.01$. Adding the conditional failure probabilities of Phase A ($< 2^{-18}$ in Case 2, $< 2^{-29}$ in Case 1), Phase B ($< 2^{-15}$), and Phase C ($< 0.003$) gives total failure probability $< 0.01 + 0.001 + 0.003 < 0.02$. Hence for every $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$, CHUNKLOW-D64 recovers the entire $s$ with unconditional probability $> 3/4 > 2/3$.

### 5.2 Joint Branchwise Resource Bounds

Every bound below holds deterministically on every execution branch (including all aborts, retries, resets, and discarded copies) for $n \ge 16384$, and with enlarged absolute constants for $n < 16384$:

1. **Acquired source copies $Q(N,s)$:** As counted above, $Q(N, s) \le 2^{240} n = O(n)$.
2. **Peak quantum workspace $S_Q(N,s)$:** Depth-first tree evaluation holds at most one active $q_{\mathrm{reg}}$-qubit register per level ($q_{\mathrm{reg}} = m + 72$) across at most $65$ levels, using $\le 65(m + 72) = O(n)$ qubits. The active merge/QROM/arithmetic/Kitaev/verification workspace adds at most $O(q_{\mathrm{reg}} + n + k_{\max}) = O(n)$ qubits, reused and reset between operations. Thus $S_Q(N, s) = O(n)$.
3. **Peak classical workspace $S_C(N,s)$:** On the depth-first recursion stack of depth $\le 65$, each level stores at most two active lists of size $\le L_{\max} = 2^{70} 2^m$, with each entry holding an $O(n)$-bit label (at most $n + 65$ bits) and $O(m)$-bit indices; plus counting-sort arrays of size $\le 2^{m+1}$ and merge scratch arrays of size $\le L_{\max}$; plus $O(n)$ bits for the current streamed candidate, CRT parameters, and Kitaev accumulators; plus $O(\mathrm{poly}(\log n))$ bits for the $k_{\max}$ compiled Solovay–Kitaev words. Since $2^m \le 2^{n/64}$, $S_C(N, s) = O(n 2^{n/64})$ bits.
4. **Total charged sequential work $T(N,s)$:** Since $M = S_C + S_Q = O(n 2^{n/64})$, every classical memory access and classically addressed gate pays $\lceil \log_2(M + 2) \rceil = O(n)$ bit operations.
   - Precompiling $k_{\max} = O(\log n)$ Solovay–Kitaev words once takes $O(\mathrm{poly}(\log n)) \cdot O(n) = O(n^2)$ work.
   - Each leaf acquires $m_{\mathrm{leaf}} \le m + 1$ copies (source fee $(n+1)$ each), shifts and extracts labels in $O(m \cdot n^3 \log n) = O(n^4 \log n) = o(2^{n/64})$ work, and builds the leaf label table in $O(n 2^m) \cdot O(n) = O(n^2 2^{n/64})$ charged work.
   - Each internal merge node executes counting sort, pair counting, prefix sums, and output-list construction in $O(n 2^m) \cdot O(n) = O(n^2 2^{n/64})$ charged work, plus at most $8$ QROMs of size $\le L_{\max} = O(2^{n/64})$ and word width $O(n)$ bits, each costing $O(L_{\max} n \cdot n) = O(n^2 2^{n/64})$ charged work (including gate counts, classical emission, and address fees).
   - Each root QFT or verification test computes at most $16 L_{\mathrm{target}} = O(2^{n/64})$ classical products/divisions of $O(n)$-bit integers (schoolbook multiplication/division: $O(n^2)$ bit ops per entry, times $O(n)$ address fee $= O(n^3 2^{n/64})$ charged work), runs one contiguous QROM and one sparse-key binary-trie QROM of size $O(2^{n/64})$ and key/word width $O(n)$ ($O(n^3 2^{n/64})$ charged work per §2.3), and runs $\widetilde{\mathrm{QFT}}$ or $k_{\max}$ single-qubit phase words ($O(n^2 \log^5 n)$ work).
   - Across the entire algorithm there are at most $O(1)$ trees (at most $2^{175}$ trees, each with at most $2^{64}$ nodes), plus $40$ Phase C tests ($O(n^2)$ work).
   - Summing all contributions gives worst-case total charged sequential work $T(N, s) = O(n^3 2^{n/64})$ on every execution branch.

### 5.3 Growth Indices and Fractional Error Tolerance

Using the challenge definition $g(B) = \limsup_{n \to \infty} \frac{\log_2 \log_2 \max\{4, B(n)\}}{\log_2 n}$:
- For $B_T(n) = n^3 2^{n/64}$: $\log_2 B_T(n) = \frac{n}{64} + 3\log_2 n$, so $\log_2 \log_2 B_T(n) = \log_2 n - 6 + o(1)$ and $g(B_T) = 1$.
- For $B_C(n) = n 2^{n/64}$: $\log_2 B_C(n) = \frac{n}{64} + \log_2 n$, so $\log_2 \log_2 B_C(n) = \log_2 n - 6 + o(1)$ and $g(B_C) = 1$.
- For $B_Q(n) = n$ and $B_{\mathrm{samples}}(n) = n$: $\log_2 B(n) = \log_2 n$, so $\log_2 \log_2 B(n) = \log_2 \log_2 n$ and $g(B_Q) = g(B_{\mathrm{samples}}) = 0$.

All four bounds and the unconditional success guarantee $> 3/4$ are proved under the clean-input promise that every acquired copy is an independent ideal coset state $\rho_s$. Thus the proved fractional error tolerance is $\epsilon(n) = 0$ under that model. No positive corruption tolerance is claimed, and no impossibility of positive tolerance is asserted.
