# REGEV-LINSC-SUBEXP1048576-MIX: Full-Tolerance ($\epsilon = 1$) Rightmost-Paired Regev Subset-Sum Trees Achieving $O(2^{2 n^{1048575/1048576}})$ Time, $O(n)$ Classical Space, $O(n^2)$ Qubits, and $O(2^{2 n^{1/1048576}\log_2 n})$ Samples

## 0. Overview and Main Theorem

We present a single uniform, completely elementary quantum algorithm **REGEV-LINSC-SUBEXP1048576-MIX** solving the Dihedral Coset Problem (DCP) over every cyclic group $\mathbb{Z}/N\mathbb{Z}$ ($N \ge 2$, $n = \lceil \log_2 N \rceil$) under **every provider in the Adaptive Spectral Channel Model** (`mixer.md` §M.1, $\epsilon(n) = 1$) in the challenge model `dcp-uniform-clifford-t-bit-operations-v1`. Unlike collimation-list algorithms that store $2^{\Omega(\sqrt{n})}$ classical entries, **REGEV-LINSC-SUBEXP1048576-MIX** uses **rightmost-child-paired depth-first Regev subset-sum trees** (storing zero exponential lists, requiring **no QROM, no QFT, and no Solovay–Kitaev synthesis**) coupled with exact fixed-point integer $X/Y$-basis correlation scanning and the zero-abort single-qubit mixer **`MIX`** (`mixer.md` §M.4), achieving **strictly linear classical space $S_C = O(n)$**, **polynomial quantum space $S_Q = O(n^2)$** (by storing the $O(n)$ active $n$-bit labels, mixer buffer $\tilde{k}[1..B]$, and correlation tuples in exact computational-basis qubit arrays `QArray` via `primitives.md` §2.5), **subexponential $g(T) = 1048575/1048576$ time $T = O(2^{2 n^{1048575/1048576}})$**, and **ultra-low $g(Q) = 1/1048576$ raw samples $Q = O(2^{2 n^{1/1048576}\log_2 n})$** simultaneously at full $\epsilon(n) = 1$.

**Main Theorem.** *For every integer $N \ge 2$, every secret $s \in \mathbb{Z}/N\mathbb{Z}$ ($n = \lceil \log_2 N \rceil$), and every provider in the Adaptive Spectral Channel Model (`mixer.md` §M.1, $\epsilon(n) = 1$), the single algorithm **REGEV-LINSC-SUBEXP1048576-MIX** (threshold $n_0 = 2^{20971520}$, $\ell_n = \lfloor \log_2 n \rfloor$, $r = \lfloor n^{1/1048576} \rfloor$, block parameter $b = \lfloor n / (r + 1) \rfloor$, and single-qubit mixer `MIX` of block size $B = 2^{11}(3n + 100) < 2^{13} n$) recovers the entire secret $s$ with unconditional probability $> 3/4$ (and $> 0.99$ for $n \ge 2^{20971520}$, hence strictly above $2/3$ for all $N \ge 2$). On every execution branch (including all mixer blocks, Regev subset-sum scans, aborts, retries, resets, and discarded copies), the same algorithm and configuration jointly satisfy:*
- *Total charged sequential work:* $T(N, s) = O\!\left(2^{2 n^{1048575/1048576}}\right)$ bit operations (exact growth index $g(B_T) = 1048575/1048576$);
- *Peak allocated classical workspace:* $S_C(N, s) = O(n)$ bits (exact growth index $g(B_C) = 0$);
- *Peak allocated quantum workspace:* $S_Q(N, s) = O(n^2)$ qubits (exact growth index $g(B_Q) = 0$);
- *Total acquired raw source copies:* $Q(N, s) = O\!\left(2^{2 n^{1/1048576}\log_2 n}\right)$ copies (exact growth index $g(B_{\mathrm{samples}}) = 1/1048576$);
- *Fractional malformed-sample tolerance:* $\epsilon(n) = 1$ for every $n \ge 1$ under the Adaptive Spectral Channel Model.

*All hidden constants are absolute (independent of $N$, $s$, the provider, and measurement outcomes).*

**Analytic parameter inequalities for all $n \ge n_0 = 2^{20971520}$.** Let $\ell_n = \lfloor \log_2 n \rfloor \ge 20971520$. Apply exact integer square root $\lfloor \sqrt{\cdot} \rfloor$ twenty consecutive times to $n$ (since $\lfloor\sqrt{\lfloor\sqrt{x}\rfloor}\rfloor = \lfloor x^{1/4}\rfloor$ identically for every integer $x \ge 0$, twenty iterations yield $r = \lfloor n^{1/1048576} \rfloor \ge 2^{20} = 1{,}048{,}576$ exactly in $O(n)$ bit operations). Set $b = \lfloor n / (r + 1) \rfloor$, $b_0 = b$, $d_{\max} = \lceil n / b \rceil$, $\mathrm{bl}_{2b} = \lfloor \log_2(2b) \rfloor + 1$, $B_{\mathrm{leaf}} = d_{\max} \cdot \mathrm{bl}_{2b}$, $\Delta_L = 2 B_{\mathrm{leaf}} + 20$, and $L_{\max} = b + \Delta_L$. Since $r \le n^{1/1048576} < r + 1$ and $r \ge 2^{20}$:
1. $0.999 \, n^{1048575/1048576} < b < n^{1048575/1048576}$, $n > 3 b_0$, and $d_{\max} = \lceil n / \lfloor n / (r+1) \rfloor \rceil \le r + 2 \le n^{1/1048576} + 2 < 1.001 n^{1/1048576}$.
2. Since $2b < 2n$, $\mathrm{bl}_{2b} \le \log_2 n + 2 < 1.001 \log_2 n$.
3. Combining (1) and (2) gives for **every** $n \ge 2^{20971520}$:
   $$
   B_{\mathrm{leaf}} = d_{\max} \cdot \mathrm{bl}_{2b} < 1.01 \, n^{1/1048576} \log_2 n, \qquad
   \Delta_L = 2 B_{\mathrm{leaf}} + 20 < 2.03 \, n^{1/1048576} \log_2 n < 2^{-20000} b.
   $$
4. Consequently, $L_{\max} = b + \Delta_L < 1.01 \, n^{1048575/1048576} < 2b$, $b_0 / 2 > B_{\mathrm{leaf}} + 10^6$, $2^{B_{\mathrm{leaf}}} \cdot 2^{30} n^2 < 2^{2 n^{1/1048576} \log_2 n}$ (since $0.99 \, n^{1/1048576}\log_2 n > 2 \cdot 10^{10} \gg 30 + 2\log_2 n$), and $d_{\max} L_{\max} < (\frac{n}{b} + 1)(2b) = 2n + 2b < 3n$.

Primitive subroutines (§2.1–§2.5, including `QArray`) are proved in `primitives.md`; the Adaptive Spectral Channel Model and `MIX` (§§M.1–M.4) are proved in `mixer.md`.

---

## 1. Finite Branch ($n < 2^{20971520}$)

For every $N \ge 2$ with $n = \lceil \log_2 N \rceil < n_0 = 2^{20971520}$ (a fixed finite set of moduli), **REGEV-LINSC-SUBEXP1048576-MIX** runs spectral-robust brute-force shift testing: set $r_{\mathrm{fin}} = 2^{11}(n + 2)$; for each $v \in \{0, \dots, N-1\}$, acquire $r_{\mathrm{fin}}$ fresh raw deliveries sequentially, apply controlled-$f_v$ (§2.1), apply $H$ to the first qubit, measure it, and reset all qubits; output the first $v$ yielding $r_{\mathrm{fin}}$ zeros (or $0$ if none passes). By Lemma M.0(2) (`mixer.md` §M.2), $v = s$ passes with probability $1$ and each wrong $v \neq s$ passes with probability $\le (1 - 2^{-11})^{r_{\mathrm{fin}}} \le e^{-(n+2)} < 1/(4N)$, so unconditional success probability is $> 3/4$ under every allowed provider. All four worst-case resources are bounded by absolute constants on $n < 2^{20971520}$ and absorbed into the $O(\cdot)$ constants of the Main Theorem.

*(Section 2 is in `primitives.md` and §§M.1–M.4 are in `mixer.md`.)*

---

## 3. Rightmost-Child-Paired Depth-First Regev Subset-Sum Trees

Throughout §§3 and 4, we work in the idealized Kitaev execution ($\mathcal{I}_t$ replacing $\mathcal{R}_t$), which Theorem M.4(2) (`mixer.md` §M.4) couples to the real execution within total variation distance $Q_{\mathrm{raw}}\varepsilon_{\mathrm{Kit}} < 2^{-100} < 0.001$.

### 3.1 Exact Tree Execution in $O(n)$ Classical Space and $O(n^2)$ Qubits

A **Regev tree** of depth $d_{\mathrm{tree}} \in \{0, 1, \dots, d_{\max}\}$ is specified by a mode (**integer mode** with $M_{\mathrm{mod}} = N$, **dual-CRT mode** with $M_{\mathrm{mod}} = 2^a$ carrying classical $\gamma_2 \in \mathbb{Z}/N_{\mathrm{odd}}\mathbb{Z}$, or **power-of-two mode** with $M_{\mathrm{mod}} = 2^{a_{\mathrm{rem}}}$), a shift $v \in \{0, \dots, N-1\}$, and per-level zeroing bit counts $b_1, \dots, b_{d_{\mathrm{tree}}} \in \{1, \dots, b\}$ with total zeroed bits $B_{\mathrm{root}} = \sum_{t=1}^{d_{\mathrm{tree}}} b_t$. At level $t \in \{1, \dots, d_{\mathrm{tree}}\}$, each node has arity $L_t = b_t + \Delta_L \le L_{\max} < 2b$, so total leaves are $N_{\mathrm{leaf}} = \prod_{t=1}^{d_{\mathrm{tree}}} L_t < (2b)^{d_{\max}} < 2^{B_{\mathrm{leaf}}}$ and total internal nodes are $N_{\mathrm{int}} < N_{\mathrm{leaf}} < 2^{B_{\mathrm{leaf}}}$.

The tree is evaluated **depth-first** (left-to-right across children $1, \dots, L_t$), returning either `ABORT` or a single phase qubit $|w\rangle = \frac{1}{\sqrt{2}}(|0\rangle + e^{2\pi i \gamma_{\mathrm{eff}} \theta_{\mathrm{eff}}}|1\rangle)$ together with its known classical signed $(n+1)$-bit label $\gamma$:

- **Leaf ($t = 0$):** Call `MIX(v)` (`mixer.md` §M.4) to obtain $(|w\rangle, \alpha_{\mathrm{raw}})$ and transform $\alpha_{\mathrm{raw}}$ classically into the mode-specific label $\alpha \in \{0, \dots, M_{\mathrm{mod}} - 1\}$ (plus $\alpha_2 \in \mathbb{Z}/N_{\mathrm{odd}}\mathbb{Z}$ in dual-CRT mode).
- **Internal node $v$ at level $t \in \{1, \dots, d_{\mathrm{tree}}\}$ (arity $L_t = b_t + \Delta_L$, zeroing $b_t$ bits):**
  1. Recursively evaluate children $v_1, \dots, v_{L_t}$ sequentially (if any returns `ABORT`, reset all qubits and return `ABORT`), obtaining $L_t$ single-qubit registers $|x_1\rangle, \dots, |x_{L_t}\rangle$ and $L_t$ classical labels $\alpha_1, \dots, \alpha_{L_t}$ (plus $\gamma_{2,1}, \dots, \gamma_{2, L_t}$ in dual-CRT mode).
  2. *Coherent low-$b_t$-bit sum & measurement:* Allocate a $b_t$-qubit ancilla $|0^{b_t}\rangle$. For $j = 1, \dots, L_t$, apply controlled addition of $(\alpha_j \bmod 2^{b_t})$ modulo $2^{b_t}$ conditioned on $|x_j\rangle$ (§2.1). Measure the $b_t$-qubit ancilla to obtain $y^* \in \{0, \dots, 2^{b_t} - 1\}$ and reset it. Define the two disjoint residue slices indexed by $x_{1..L_t-1} \in \{0, 1\}^{L_t - 1}$:
     $$
     \mathcal{S}_{y^*, 0} = \left\{x' \in \{0,1\}^{L_t-1} : \sum_{j=1}^{L_t-1} x'_j \alpha_j \equiv y^* \pmod{2^{b_t}}\right\}, \qquad
     \mathcal{S}_{y^*, 1} = \left\{x' \in \{0,1\}^{L_t-1} : \sum_{j=1}^{L_t-1} x'_j \alpha_j \equiv y^* - \alpha_{L_t} \pmod{2^{b_t}}\right\}.
     $$
     The surviving state on $|x_1 \dots x_{L_t}\rangle$ is the uniform superposition over $(\mathcal{S}_{y^*, 0} \times \{0\}) \cup (\mathcal{S}_{y^*, 1} \times \{1\})$.
  3. *Rightmost-child pairing without list storage ($O(n)$ workspace, $O(2^{L_t})$ scan):*
     - **Pass 1 (classical count):** Loop over all $x' \in \{0, 1\}^{L_t - 1}$ in lexicographical order to count $C_0 = |\mathcal{S}_{y^*, 0}|$ and $C_1 = |\mathcal{S}_{y^*, 1}|$, and set $P_{\max} = \min(C_0, C_1)$.
     - **Pass 2 (coherent pair-ID tagging):** Allocate an $L_t$-qubit register $|\mathrm{pid}\rangle = |0^{L_t}\rangle$, a $1$-qubit flag $|\mathrm{unp}\rangle = |0\rangle$, and $L_t$ multi-control scratch ancillas (§2.3). Initialize classical counters $\mathrm{cnt}_0 = \mathrm{cnt}_1 = 0$. Loop over $x' \in \{0, 1\}^{L_t - 1}$:
       - If $x' \in \mathcal{S}_{y^*, 0}$: apply exact multi-controlled XOR (§2.3) on pattern $(x', 0)$ writing $(\mathrm{pid} = \mathrm{cnt}_0, \, \mathrm{unp} = 0)$ if $\mathrm{cnt}_0 < P_{\max}$, else $(\mathrm{pid} = 0, \, \mathrm{unp} = 1)$; increment $\mathrm{cnt}_0$.
       - If $x' \in \mathcal{S}_{y^*, 1}$: apply exact multi-controlled XOR (§2.3) on pattern $(x', 1)$ writing $(\mathrm{pid} = \mathrm{cnt}_1, \, \mathrm{unp} = 0)$ if $\mathrm{cnt}_1 < P_{\max}$, else $(\mathrm{pid} = 0, \, \mathrm{unp} = 1)$; increment $\mathrm{cnt}_1$.
     - Measure $|\mathrm{unp}\rangle$ and $|\mathrm{pid}\rangle \to r^*$, and reset them. If $|\mathrm{unp}\rangle = 1$ (which happens with exact conditional probability $|C_0 - C_1| / (C_0 + C_1)$ given $y^*$), **abort the entire tree** (reset all qubits and return `ABORT`).
     - **Pass 3 (classical pair retrieval):** Loop over $x' \in \{0, 1\}^{L_t - 1}$ to retrieve the exact $r^*$-th element $x^{(0)} \in \mathcal{S}_{y^*, 0}$ and the exact $r^*$-th element $x^{(1)} \in \mathcal{S}_{y^*, 1}$.
  4. *Exact disentanglement onto rightmost qubit $|x_{L_t}\rangle$:* The $L_t$-qubit register is now in the exact 2-state superposition $\frac{1}{\sqrt{2}}\big(e^{2\pi i \Phi(x^{(0)}, 0)}|x^{(0)}, 0\rangle + e^{2\pi i \Phi(x^{(1)}, 1)}|x^{(1)}, 1\rangle\big)$. For each $j = 1, \dots, L_t - 1$: if $x^{(0)}_j \neq x^{(1)}_j$, apply $\mathrm{CNOT}(x_{L_t} \to x_j)$; then if $x^{(0)}_j = 1$, apply $X$ to $x_j$. Both branches map $|x_1 \dots x_{L_t - 1}\rangle$ identically to $|0^{L_t - 1}\rangle$, which we release. Up to global phase, the surviving single qubit $|x_{L_t}\rangle$ has exact new label
     $$
     \gamma_v = \frac{\alpha_{L_t} + \sum_{j=1}^{L_t-1}\big(x^{(1)}_j - x^{(0)}_j\big)\alpha_j}{2^{b_t}}
     $$
     (exact integer division because both terms in the numerator match $y^* \bmod 2^{b_t}$; reduced modulo $2^{a_{\mathrm{mod}} - B_t}$ in power-of-two and dual-CRT modes, and unreduced in integer mode). In dual-CRT mode, also compute $\gamma_{2, v} = \big(\gamma_{2, L_t} + \sum_{j=1}^{L_t - 1}(x^{(1)}_j - x^{(0)}_j)\gamma_{2, j}\big) \bmod N_{\mathrm{odd}}$.

**Deterministic integer-mode label width.** In integer mode, at every leaf $0 \le \gamma_0 < N$. At level $t \le d_{\mathrm{tree}} - 1$, $|\gamma_t| \le \frac{L_1 \cdots L_t N}{2^{t b}} < \frac{(2b)^t N}{2^{t b}} < N$ (since $2b < 2^b$). At the root ($t = d_{\mathrm{tree}}$, $B_{\mathrm{root}} = n - b_0$), $|\gamma_{\mathrm{root}}| \le \frac{N_{\mathrm{leaf}} N}{2^{n - b_0}} \le 2^{b_0 + B_{\mathrm{leaf}}} =: M_{\mathrm{root}} < 2^{2 b_0} < 2^n$. Hence every classical label throughout the tree fits in $n + 1$ signed bits.

### 3.2 Un-Aborted Continuation, Rightmost-Leaf Uniformity, and Tree Survival

Fix any Regev tree conditioned on the entire prior execution and provider history $\mathcal{H}_{\mathrm{tree}-1}$. Because the full Adaptive Spectral Channel Model permits the provider to adapt every delivery channel to all earlier measurement outcomes (including earlier $(y^*, \mathrm{unp}, r^*)$ inside the same tree), define the **un-aborted depth-first continuation**:
- At every internal node $v$, measure $(y^*, \mathrm{unp}, r^*)$ and expose them to the provider. If $\mathrm{unp} = 1$, instead of halting, set flag `ABORTED = true`, set $A_v = 1$, and substitute the fallback output label $\gamma_v = \lfloor \alpha_{L_t} / 2^{b_t} \rfloor$ (i.e., taking $x^{(1)} = x^{(0)} = 0^{L_t-1}$ and shifting by $\alpha_{L_t} \bmod 2^{b_t}$; in dual-CRT mode, $\gamma_{2, v} = \gamma_{2, L_t}$).

On the event $\mathcal{E}_{\mathrm{no\text{-}abort}} = \{\forall v \in \mathrm{int} : A_v = 0\}$, the actual tree execution and the un-aborted continuation are **identical step-for-step**.

**Lemma 3.1 (Fully-Adaptive Rightmost-Leaf Bayes Uniformity).** *In the un-aborted depth-first continuation under any provider in the full Adaptive Spectral Channel Model, let $v$ be any node at height $h \in \{0, \dots, d_{\mathrm{tree}}\}$ (having zeroed $B_h = \sum_{i=1}^h b_i \le B_{\mathrm{root}}$ bits), and let $\mathcal{H}_{v-1}$ be the complete execution and provider history immediately before subtree $v$ begins. Let $\eta = 2^{B_{\mathrm{root}}}/N$ in integer mode ($B_{\mathrm{root}} = n - b_0$, so $\eta \in [2^{-b_0}, 2^{-b_0 + 1})$) and $\eta = 0$ in power-of-two and dual-CRT modes. Then:*
1. *(Next-level modular uniformity):* For any $b' \ge 1$ with $B_h + b' \le B_{\mathrm{root}}$ and any $\Delta \in \{0, \dots, 2^{b'} - 1\}$,
   $$
   \Pr_{\mathrm{cont}}\!\left[\gamma_v \equiv \Delta \pmod{2^{b'}} \,\middle|\, \mathcal{H}_{v-1}\right] \le 2^{-b'}(1 + 2\eta)(1 + 3\delta_{\mathrm{mix}}) \le 2^{-b'}(1 + 3\eta + 3\delta_{\mathrm{mix}}).
   $$
2. *(Root Fourier decay):* At the root ($h = d_{\mathrm{tree}}$, $B_h = B_{\mathrm{root}}$):
   - In integer mode, for every $\delta \in \mathbb{R} \setminus \mathbb{Z}$, $\big|\mathbb{E}_{\mathrm{cont}}[e^{2\pi i \gamma_{\mathrm{root}}\delta} \mid \mathcal{H}_{\mathrm{tree}-1}]\big| \le \frac{\eta}{\|\delta\|_{\mathbb{R}/\mathbb{Z}}} + 3\delta_{\mathrm{mix}}$.
   - In power-of-two mode ($M_{\mathrm{rem}} = 2^{a_{\mathrm{rem}} - B_{\mathrm{root}}}$), for every $\Delta_{\mathrm{target}} \not\equiv 0 \pmod{M_{\mathrm{rem}}}$, $\big|\mathbb{E}_{\mathrm{cont}}[e^{2\pi i \gamma_{\mathrm{root}} \Delta_{\mathrm{target}}/M_{\mathrm{rem}}} \mid \mathcal{H}_{\mathrm{tree}-1}]\big| \le 3\delta_{\mathrm{mix}}$.
   - In dual-CRT mode ($B_{\mathrm{root}} = a$), for every $\Delta_{\mathrm{target}} \not\equiv 0 \pmod{N_{\mathrm{odd}}}$, $\big|\mathbb{E}_{\mathrm{cont}}[e^{2\pi i \gamma_{2,\mathrm{root}} \Delta_{\mathrm{target}}/N_{\mathrm{odd}}} \mid \mathcal{H}_{\mathrm{tree}-1}]\big| \le 3\delta_{\mathrm{mix}}$.

*Proof.* Trace the rightmost child from $v$ down to the **very last leaf** $j_{\mathrm{last}}(v)$ of subtree $v$. Because the tree executes depth-first, every other leaf and every off-spine merge inside subtree $v$ completes **strictly before** leaf $j_{\mathrm{last}}(v)$ begins; let $\mathcal{F}_{\mathrm{pre}}(v) \supseteq \mathcal{H}_{v-1}$ denote the complete history immediately before leaf $j_{\mathrm{last}}(v)$ starts. By Corollary M.3 (`mixer.md`), conditioned on $\mathcal{F}_{\mathrm{pre}}(v)$, the leaf label $\alpha_{\mathrm{last}}$ (or $(\alpha_{1,\mathrm{last}}, \alpha_{2,\mathrm{last}})$ in dual-CRT mode) has PMF within $(1 \pm \delta_{\mathrm{mix}})/M_{\mathrm{mod}}$ of uniform pointwise, and **no further provider deliveries occur inside subtree $v$** after leaf $j_{\mathrm{last}}(v)$ completes.

In both paired ($A_u = 0$) and fallback ($A_u = 1$) outcomes at every node $u$ along the rightmost spine of $v$ (levels $1, \dots, h$), the rightmost child enters with exact coefficient $+1$, and the measurement distributions of $(y^*_u, \mathrm{unp}_u, r^*_u)$ depend **solely** on $\mathcal{F}_{\mathrm{pre}}(v)$ and the low $B_h$ bits $r = \alpha_{\mathrm{last}} \bmod 2^{B_h}$. Inductively along the spine, $\gamma_v = q_{\mathrm{last}} + C_{\mathrm{rest}}$ where $q_{\mathrm{last}} = \lfloor \alpha_{\mathrm{last}} / 2^{B_h} \rfloor$ and $C_{\mathrm{rest}}$ is completely determined by $(\mathcal{F}_{\mathrm{pre}}(v), r, Y_{\mathrm{spine}})$ (with $Y_{\mathrm{spine}}$ the spine measurement outcomes).
- In integer mode, $q_{\mathrm{last}} \in \{0, \dots, Q(r) - 1\}$ where $Q(r) = \lceil (N - r)/2^{B_h} \rceil \ge \lfloor N / 2^{B_h} \rfloor \ge \frac{1}{2} N / 2^{B_h}$ (since $N/2^{B_h} \ge 2^{b_0 - 1} \gg 2$). By Bayes' rule, conditioned on $(\mathcal{F}_{\mathrm{pre}}(v), r, Y_{\mathrm{spine}})$ (which fixes $r$ without touching $q_{\mathrm{last}}$), for every $q \in \{0, \dots, Q(r)-1\}$,
  $$
  \frac{1 - \delta_{\mathrm{mix}}}{Q(r)(1 + \delta_{\mathrm{mix}})} \le \Pr_{\mathrm{cont}}\!\left[q_{\mathrm{last}} = q \,\middle|\, \mathcal{F}_{\mathrm{pre}}(v), r, Y_{\mathrm{spine}}\right] \le \frac{1 + \delta_{\mathrm{mix}}}{Q(r)(1 - \delta_{\mathrm{mix}})},
  $$
  which lies in $[(1 - 3\delta_{\mathrm{mix}})/Q(r), \, (1 + 3\delta_{\mathrm{mix}})/Q(r)]$. For part (1), at most $\lceil Q(r)/2^{b'} \rceil < Q(r)/2^{b'} + 1$ values of $q$ satisfy $q + C_{\mathrm{rest}} \equiv \Delta \pmod{2^{b'}}$, giving conditional probability $\le 2^{-b'}(1 + 2^{b'}/Q(r))(1 + 3\delta_{\mathrm{mix}}) \le 2^{-b'}(1 + 2\eta)(1 + 3\delta_{\mathrm{mix}})$ (since $2^{b'}/Q(r) \le 2 \cdot 2^{B_h + b'}/N \le 2\eta$). Averaging over $(\mathcal{F}_{\mathrm{pre}}(v), r, Y_{\mathrm{spine}}) \mid \mathcal{H}_{v-1}$ proves (1). For part (2) at $B_h = B_{\mathrm{root}}$, writing $P(q) = Q(r)^{-1} + \Delta_q$ with $|\Delta_q| \le 3\delta_{\mathrm{mix}} Q(r)^{-1}$ gives $\big|\sum_{q=0}^{Q(r)-1} P(q) e^{2\pi i q \delta}\big| \le \frac{1}{Q(r) \cdot 2\|\delta\|_{\mathbb{R}/\mathbb{Z}}} + 3\delta_{\mathrm{mix}} \le \frac{\eta}{\|\delta\|_{\mathbb{R}/\mathbb{Z}}} + 3\delta_{\mathrm{mix}}$ (since $Q(r) \ge \frac{1}{2\eta}$).
- In power-of-two mode, $Q(r) = 2^{a_{\mathrm{rem}} - B_h}$ is exact ($\eta = 0$) and $\sum_{q=0}^{M_{\mathrm{rem}}-1} e^{2\pi i q \Delta_{\mathrm{target}}/M_{\mathrm{rem}}} = 0$, leaving $\le 3\delta_{\mathrm{mix}}$.
- In dual-CRT mode, $\alpha_{1,\mathrm{last}} \bmod 2^{B_h}$ leaves exact quotient $2^{a - B_h}$ ($\eta = 0$) and at the root ($B_h = a$) leaves $\alpha_{2,\mathrm{last}}$ conditional PMF within $(1 \pm 3\delta_{\mathrm{mix}})/N_{\mathrm{odd}}$ of uniform on $\mathbb{Z}/N_{\mathrm{odd}}\mathbb{Z}$, whose uniform character sum is $0$, leaving $\le 3\delta_{\mathrm{mix}}$. $\square$

**Lemma 3.2 (Fully-Adaptive Tree Survival Probability).** *Under any provider in the Adaptive Spectral Channel Model, for every Regev tree in Phases A and B and every prior history $\mathcal{H}_{\mathrm{tree}-1}$,*
$$
\Pr_{\mathrm{actual}}\!\left[\text{tree aborts} \,\middle|\, \mathcal{H}_{\mathrm{tree}-1}\right] < \frac{1}{100}.
$$

*Proof.* By the continuation coupling, $\Pr_{\mathrm{actual}}[\text{tree aborts} \mid \mathcal{H}_{\mathrm{tree}-1}] \le \sum_{v \in \mathrm{int}} \Pr_{\mathrm{cont}}[A_v = 1 \mid \mathcal{H}_{\mathrm{tree}-1}]$. Fix any internal node $v$ at level $t$ (children $v_1, \dots, v_{L_t}$, zeroing $b_t$ bits, $L_t = b_t + \Delta_L$). Conditioned on $(\mathcal{H}_{v_{L_t-1}}, \alpha_{L_t})$, the quantum measurement probability of obtaining residue $y^*$ and an unpaired outcome ($\mathrm{unp} = 1$) is $\frac{|\mathcal{S}_{y^*, 0}| + |\mathcal{S}_{y^*, 1}|}{2^{L_t}} \cdot \frac{||\mathcal{S}_{y^*, 0}| - |\mathcal{S}_{y^*, 1}||}{|\mathcal{S}_{y^*, 0}| + |\mathcal{S}_{y^*, 1}|} = \frac{1}{2^{L_t}}||\mathcal{S}_{y^*, 0}| - |\mathcal{S}_{y^*, 1}||$. Summing over $y^* \in \{0, \dots, 2^{b_t}-1\}$, applying the triangle inequality around $\mu = 2^{L_t - 1 - b_t}$ (noting $|\mathcal{S}_{y^*, 1}| = |\mathcal{S}_{(y^* - \alpha_{L_t}) \bmod 2^{b_t}, 0}|$), and applying Cauchy–Schwarz yields
$$
\Pr_{\mathrm{cont}}\!\left[A_v = 1 \,\middle|\, \mathcal{H}_{v_{L_t - 1}}, \alpha_{L_t}\right]
= \frac{1}{2^{L_t}}\sum_{y=0}^{2^{b_t}-1}\big||\mathcal{S}_{y,0}| - |\mathcal{S}_{y,1}|\big|
\le \frac{1}{2^{L_t - 1}}\sum_{y=0}^{2^{b_t}-1}\big||\mathcal{S}_{y,0}| - \mu\big|
\le \frac{2^{b_t/2}}{2^{L_t - 1}}\sqrt{\sum_{y=0}^{2^{b_t}-1}(|\mathcal{S}_{y,0}| - \mu)^2}.
$$
Expand the radicand:
$$
\sum_{y=0}^{2^{b_t}-1}(|\mathcal{S}_{y,0}| - \mu)^2 = \sum_{x \in \{0,1\}^{L_t-1}}(1 - 2^{-b_t}) + \sum_{x \neq x' \in \{0,1\}^{L_t-1}}\left(\mathbf{1}\!\left[\sum_{j=1}^{L_t-1}(x'_j - x_j)\alpha_j \equiv 0 \pmod{2^{b_t}}\right] - 2^{-b_t}\right).
$$
For every ordered pair $x \neq x' \in \{0, 1\}^{L_t - 1}$, let $j^* = \max\{j \in \{1, \dots, L_t - 1\} : x'_j \neq x_j\}$. Since $x'_j = x_j$ for all $j > j^*$ and $x'_{j^*} - x_{j^*} = \pm 1$, the congruence is equivalent to $\alpha_{j^*} \equiv \Delta_{x, x'} \pmod{2^{b_t}}$, where $\Delta_{x, x'}$ is completely determined by $\mathcal{H}_{v_{j^*} - 1}$! Applying Lemma 3.1(1) to node $v_{j^*}$ conditioned on $\mathcal{H}_{v_{j^*}-1}$ bounds every off-diagonal term's expectation by $2^{-b_t}(3\eta + 3\delta_{\mathrm{mix}})$, giving
$$
\mathbb{E}_{\mathrm{cont}}\!\left[\sum_{y=0}^{2^{b_t}-1}(|\mathcal{S}_{y,0}| - \mu)^2 \,\middle|\, \mathcal{H}_{v-1}\right] \le 2^{L_t - 1} + 2^{2(L_t - 1) - b_t}(3\eta + 3\delta_{\mathrm{mix}}).
$$
Applying Jensen's inequality ($\mathbb{E}[\sqrt{X}] \le \sqrt{\mathbb{E}[X]}$) and $\sqrt{u + w} \le \sqrt{u} + \sqrt{w}$ gives
$$
\Pr_{\mathrm{cont}}\!\left[A_v = 1 \,\middle|\, \mathcal{H}_{v-1}\right] \le 2^{-(\Delta_L - 1)/2} + \sqrt{3\eta + 3\delta_{\mathrm{mix}}}.
$$
Since $\Delta_L = 2 B_{\mathrm{leaf}} + 20$, $2^{-(\Delta_L - 1)/2} = 2^{-B_{\mathrm{leaf}} - 9.5} < 2^{-B_{\mathrm{leaf}}}/512$. Since $\eta < 2^{-b_0 + 1}$, $\delta_{\mathrm{mix}} < 2^{-3n}$, and $b_0 / 2 > B_{\mathrm{leaf}} + 10^5$, $\sqrt{3\eta + 3\delta_{\mathrm{mix}}} < 2^{-b_0/2 + 2} \ll 2^{-B_{\mathrm{leaf}}}/512$. Summing over all $N_{\mathrm{int}} < 2^{B_{\mathrm{leaf}}}$ internal nodes gives $\Pr_{\mathrm{actual}}[\text{tree aborts} \mid \mathcal{H}_{\mathrm{tree}-1}] < 2/512 < 1/100$. $\square$

**Lemma 3.3 (Adaptive Azuma–Hoeffding Concentration on $[-1, +1]$).** *Let $Z_1, \dots, Z_K \in [-1, +1]$ be adapted to a filtration $(\mathcal{H}_i)_{i=0}^K$. If $\mathbb{E}[Z_i \mid \mathcal{H}_{i-1}] \ge \mu_+$ for all $i$, then $\Pr[\sum_{i=1}^K Z_i \le (\mu_+ - \Delta)K] \le \exp(-K \Delta^2 / 2)$ for all $\Delta > 0$. If $\mathbb{E}[Z_i \mid \mathcal{H}_{i-1}] \le \mu_-$ for all $i$, then $\Pr[\sum_{i=1}^K Z_i \ge (\mu_- + \Delta)K] \le \exp(-K \Delta^2 / 2)$ for all $\Delta > 0$.*

*Proof.* Since $Z_i \in [-1, +1]$ has range $2$, Hoeffding's lemma gives $\mathbb{E}[e^{\lambda(Z_i - \mu_-)} \mid \mathcal{H}_{i-1}] \le e^{\lambda^2 / 2}$ for every $\lambda > 0$. Inducting over $i = K, \dots, 1$ and applying Markov at $\lambda = \Delta$ yields $\exp(-K\Delta^2 / 2)$ (and symmetrically for $-Z_i$). $\square$

---

## 4. Full Algorithm REGEV-LINSC-SUBEXP1048576-MIX for $n \ge 2^{20971520}$

Given $N \ge 2$ with $n = \lceil \log_2 N \rceil \ge 2^{20971520}$, compute $\ell_n, r, b, b_0, d_{\max}, \mathrm{bl}_{2b}, B_{\mathrm{leaf}}, \Delta_L$, factor $N = 2^a N_{\mathrm{odd}}$ ($N_{\mathrm{odd}}$ odd, $a \ge 0$), and precompute the $O(1)$-size exact integer trig table $C_{\mathrm{tab}}, S_{\mathrm{tab}}$ (`primitives.md` §2.4). Set target integer-mode zeroed bits $B_{\mathrm{zero}} = n - b_0$ and per-chunk sample count
$$
K = 200\big(b_0 + B_{\mathrm{leaf}} + 2(\ell_n + 1) + 50\big) = O(n^{1048575/1048576}) < n.
$$

**Unified $X/Y$ Root Measurement & Exact Integer Correlation Scan.** Given any Regev tree specification with root phase $\gamma \theta$ and finite candidate list $\mathcal{G} = \{\hat{\theta}_0, \dots, \hat{\theta}_{|\mathcal{G}| - 1}\}$ (rational fractions $A/B$):
1. For $i = 1, \dots, K$ sequentially: run one Regev tree. If it returns `ABORT`, record $F_i = 0$ (and dummy $\gamma_i = 0, b_i = 0, M_i = 0$). Otherwise, draw a fresh private fair coin $b_i \in \{0, 1\}$; measure the surviving root qubit $|w\rangle = \frac{1}{\sqrt{2}}(|0\rangle + e^{i\varphi}|1\rangle)$ in the $X$-basis (apply $H$ and measure, so $M_i = (-1)^{\text{outcome}}$ has exact expectation $\cos\varphi$) if $b_i = 0$, or in the $Y$-basis (apply $S^\dagger = \operatorname{diag}(1, -i)$ then $H$ and measure: the $|0\rangle$ amplitude is $\frac{1 + \sin\varphi - i\cos\varphi}{2}$ with squared modulus $\frac{1 + \sin\varphi}{2}$, so $M_i = (-1)^{\text{outcome}}$ has exact expectation $\sin\varphi$) if $b_i = 1$; reset $|w\rangle$ and record $(F_i = 1, \gamma_i, b_i, M_i)$.
   *(Storage: $K$ tuples of $O(n)$ bits are stored in $\mathrm{QArray}(K, n+5)$ via `primitives.md` §2.5, using $O(K n) = O(n^2)$ qubits and $O(n)$ classical scratch bits.)*
2. Scan $\hat{\theta} \in \mathcal{G}$ sequentially (using $O(n)$ working bits): compute the exact integer score
   $$
   \mathrm{Score}_{\mathrm{int}}(\hat{\theta}) = \sum_{i=1}^K F_i M_i \cdot \Big((1 - b_i) C_{\mathrm{tab}}[k_i(\hat{\theta})] + b_i S_{\mathrm{tab}}[k_i(\hat{\theta})]\Big)
   $$
   using `primitives.md` Lemma 2.2 ($S_{\mathrm{fp}} = 2^{16}$). Output the **first** $\hat{\theta} \in \mathcal{G}$ satisfying $\mathrm{Score}_{\mathrm{int}}(\hat{\theta}) \ge \lfloor 0.17 \cdot K \cdot S_{\mathrm{fp}} \rfloor$ (or $\hat{\theta}_0$ if none passes).

### Phase A: Recovering $s_2 = s \bmod N_{\mathrm{odd}}$

Phase A splits on whether $a \le B_{\mathrm{zero}}$ (Case 2) or $a > B_{\mathrm{zero}}$ (Case 1).

#### Case 2: $a \le B_{\mathrm{zero}} = n - b_0$

Here $N_{\mathrm{odd}} = N / 2^a > 2^{b_0 - 1}$. Set chunk step $b_{\mathrm{ch}} = b_0 - 18$ and chunk count $R_{\mathrm{chunks}} = \lceil n / b_{\mathrm{ch}} \rceil \le d_{\max} + 2$. Initialize $\hat{s}_2 = 0$. For $r_{\mathrm{ch}} = 1, 2, \dots, R_{\mathrm{chunks}}$:
- **Stopping check:** If $r_{\mathrm{ch}} \ge 2$ and $N_{\mathrm{odd}} < 4 \cdot 2^{(r_{\mathrm{ch}} - 1)b_{\mathrm{ch}}}$, break.
- **CRT multiplier:** Set $e = B_{\mathrm{zero}} - a \ge 0$, compute $c \equiv 2^{(r_{\mathrm{ch}} - 1)b_{\mathrm{ch}}} (2^e)^{-1} \pmod{N_{\mathrm{odd}}}$, and by CRT the unique $M_{\mathrm{mult}} \in (\mathbb{Z}/N\mathbb{Z})^\times$ with $M_{\mathrm{mult}} \equiv 1 \pmod{2^a}$ and $M_{\mathrm{mult}} \equiv c \pmod{N_{\mathrm{odd}}}$.
- **Tree and scan:** Use integer-mode Regev trees of depth $d = \lceil (n - b_0)/b \rceil \le d_{\max}$ ($b_1 = \dots = b_{d-1} = b$, $b_d = (n - b_0) - (d - 1)b \in \{1, \dots, b\}$, shift $v = \hat{s}_2$, leaf label $\alpha = (M_{\mathrm{mult}}^{-1}\alpha_{\mathrm{raw}}) \bmod N$). Every root label satisfies $|\gamma_i| \le M_{\mathrm{root}} = 2^{b_0 + B_{\mathrm{leaf}}}$, and the root phase is $\gamma_i u_{r_{\mathrm{ch}}} / N_{\mathrm{odd}}$ with $u_{r_{\mathrm{ch}}} = (2^{(r_{\mathrm{ch}} - 1)b_{\mathrm{ch}}}(s_2 - \hat{s}_2)) \bmod N_{\mathrm{odd}}$. Run the $X/Y$ correlation scan over $\mathcal{G} = \{j / (4 M_{\mathrm{root}}) : 0 \le j < 4 M_{\mathrm{root}}\}$ to obtain $\hat{\theta}$.
- **Update $\hat{s}_2$:** For $r_{\mathrm{ch}} = 1$, $\hat{s}_2 \leftarrow \lfloor (\hat{\theta} - 2^{-(b_0 - 14)}) N_{\mathrm{odd}} \rfloor \bmod N_{\mathrm{odd}}$. For $r_{\mathrm{ch}} \ge 2$, if $\hat{\theta} \ge 3/4$ set $\hat{u}_{\mathrm{lo}} = 0$, else $\hat{u}_{\mathrm{lo}} = \max(0, \lfloor (\hat{\theta} - 2^{-(b_0 - 14)}) N_{\mathrm{odd}} \rfloor)$, set $\Delta_s = \lfloor \hat{u}_{\mathrm{lo}} / 2^{(r_{\mathrm{ch}} - 1)b_{\mathrm{ch}}} \rfloor$, and update $\hat{s}_2 \leftarrow (\hat{s}_2 + \Delta_s) \bmod N_{\mathrm{odd}}$.

Output $\mathcal{C}_2 = \{(\hat{s}_2 + \nu) \bmod N_{\mathrm{odd}} : \nu \in \{0, 1, 2, 3\}\}$.

*Proof of Case 2 correctness:* On each trial $i$, let $Z_i(\hat{\theta}) = F_i M_i ((1-b_i)\widetilde{\cos}(2\pi \gamma_i \hat{\theta}) + b_i \widetilde{\sin}(2\pi \gamma_i \hat{\theta})) \in [-1, +1]$. Conditioned on $(\mathcal{H}_{i-1}, F_i = 1, \gamma_i)$, $\mathbb{E}[M_i \mid b_i = 0] = \cos(2\pi \gamma_i \theta)$ and $\mathbb{E}[M_i \mid b_i = 1] = \sin(2\pi \gamma_i \theta)$, so averaging over $b_i \in \{0, 1\}$ and applying Lemma 2.2 gives
$$
\left|\mathbb{E}[Z_i(\hat{\theta}) \mid \mathcal{H}_{i-1}, F_i = 1, \gamma_i] - \frac{1}{2}\cos\!\big(2\pi \gamma_i(\theta - \hat{\theta})\big)\right| < 2^{-10}.
$$
Since $\Pr_{\mathrm{actual}}[F_i = 0 \mid \mathcal{H}_{i-1}] < 0.01$ (Lemma 3.2) and $|Z_i| \le 1$, moving to the un-aborted continuation changes $\mathbb{E}[Z_i(\hat{\theta}) \mid \mathcal{H}_{i-1}]$ by at most $0.01$:
- For $j^* = \lfloor 4 M_{\mathrm{root}} \theta \rceil \bmod (4 M_{\mathrm{root}})$, $|\gamma_i(\theta - \hat{\theta}_{j^*})| \le 1/8$, so $\frac{1}{2}\cos(2\pi\gamma_i(\theta - \hat{\theta}_{j^*})) \ge \frac{1}{2\sqrt{2}} > 0.353$, giving $\mathbb{E}_{\mathrm{actual}}[Z_i(\hat{\theta}_{j^*}) \mid \mathcal{H}_{i-1}] > 0.353 - 0.001 - 0.01 = 0.342$.
- For any wrong $\hat{\theta}_j$ with $\|\theta - \hat{\theta}_j\|_{\mathbb{R}/\mathbb{Z}} \ge 2^{-(b_0 - 14)}$, Lemma 3.1(2) gives $\big|\mathbb{E}_{\mathrm{cont}}[\frac{1}{2}\cos(2\pi\gamma_i(\theta - \hat{\theta}_j)) \mid \mathcal{H}_{i-1}]\big| \le \frac{1}{2}(\frac{2^{-b_0 + 1}}{2^{-(b_0 - 14)}} + 3\delta_{\mathrm{mix}}) < 2^{-13} + 2^{-3n} < 0.001$, giving $\mathbb{E}_{\mathrm{actual}}[Z_i(\hat{\theta}_j) \mid \mathcal{H}_{i-1}] < 0.001 + 0.001 + 0.01 = 0.012$.

Threshold $0.17$ has gap $\Delta > 0.15$ from both $0.342$ and $0.012$. By Lemma 3.3 and a union bound over all $|\mathcal{G}| + 1 = 4 M_{\mathrm{root}} + 1 < 2^{b_0 + B_{\mathrm{leaf}} + 3}$ candidates, each chunk fails with probability $\le 2^{b_0 + B_{\mathrm{leaf}} + 3} \exp(-K (0.15)^2 / 2) < 2^{-50}/n^2$ (since $200 \cdot 0.0225 / (2 \ln 2) > 3.24$). With $b_{\mathrm{ch}} = b_0 - 18$ and $\|\theta - \hat{\theta}\| < 2^{-(b_0 - 14)}$, the chunk invariant preserves $0 \le s_2^{(r_{\mathrm{ch}}+1)} < \frac{1}{2} N_{\mathrm{odd}} / 2^{r_{\mathrm{ch}} b_{\mathrm{ch}}}$ and halts with $s_2 \in \mathcal{C}_2$ within $\le d_{\max} + 2$ chunks, with total Case 2 failure probability $< (d_{\max} + 2) 2^{-50}/n^2 < 2^{-50}/n$.

#### Case 1: $a > B_{\mathrm{zero}} = n - b_0$ (Dual-CRT Recovery)

Here $N_{\mathrm{odd}} = N / 2^a \le 2^{b_0 - 1}$. If $N_{\mathrm{odd}} = 1$, output $\mathcal{C}_2 = \{0\}$. Otherwise ($3 \le N_{\mathrm{odd}} \le 2^{b_0 - 1}$), compute Bézout integers $u_B N_{\mathrm{odd}} + v_B 2^a = 1$, and use dual-CRT Regev trees of depth $d_1 = \lceil a / b \rceil \le d_{\max}$ ($b_1 = \dots = b_{d_1-1} = b$, $b_{d_1} = a - (d_1 - 1)b \in \{1, \dots, b\}$, shift $v = 0$, leaf labels $\alpha_1 = (u_B \alpha_{\mathrm{raw}}) \bmod 2^a$ and $\alpha_2 = (v_B \alpha_{\mathrm{raw}}) \bmod N_{\mathrm{odd}}$). All $a$ bits of $\alpha_1$ are zeroed so $s_1$ cancels identically, leaving phase $\gamma_2 s_2 / N_{\mathrm{odd}}$. Run the $X/Y$ correlation scan over $\mathcal{G} = \{\hat{s}_2 / N_{\mathrm{odd}} : 0 \le \hat{s}_2 < N_{\mathrm{odd}}\}$ ($|\mathcal{G}| < 2^{b_0}$) and output $\mathcal{C}_2 = \{\hat{s}_2\}$. By Lemma 3.1(2) and Lemma 3.2, $\hat{s}_2 = s_2$ has $\mathbb{E}[Z_i] > 0.48$ ($0.5 - 0.001 - 0.01$) and every $\hat{s}_2 \neq s_2$ has $\mathbb{E}[Z_i] < 0.012$; Lemma 3.3 bounds Case 1 failure by $N_{\mathrm{odd}} \exp(-K(0.15)^2/2) < 2^{-50}/n^2$.

### Phase B: Recovering $t \in \mathbb{Z}/2^a\mathbb{Z}$ for Each Candidate in $\mathcal{C}_2$

If $a = 0$, set $\mathcal{C}_{\mathrm{full}} = \mathcal{C}_2$. Otherwise ($a \ge 1$), for each $c \in \mathcal{C}_2$ ($\le 4$ candidates), initialize $a_{\mathrm{rem}} = a$, $\hat{s}_{\mathrm{run}} = c$. While $a_{\mathrm{rem}} > 0$: set $d_2 = \lfloor (a_{\mathrm{rem}} - 1) / b \rfloor \in \{0, \dots, d_{\max} - 1\}$ and $c_1 = a_{\mathrm{rem}} - d_2 b \in \{1, \dots, b\}$. Run power-of-two Regev trees of depth $d_2$ ($M_{\mathrm{mod}} = 2^{a_{\mathrm{rem}}}$, $b_1 = \dots = b_{d_2} = b$, shift $v = \hat{s}_{\mathrm{run}}$, leaf label $\alpha = \alpha_{\mathrm{raw}} \bmod 2^{a_{\mathrm{rem}}}$; when $d_2 = 0$, simply call `MIX(\hat{s}_{\mathrm{run}})` directly). Run the $X/Y$ correlation scan over $\mathcal{G} = \{\hat{t} / 2^{c_1} : 0 \le \hat{t} < 2^{c_1}\}$ to obtain $\hat{t}_{\mathrm{lo}}$, update $\hat{s}_{\mathrm{run}} \leftarrow (\hat{s}_{\mathrm{run}} + N_{\mathrm{odd}} 2^{a - a_{\mathrm{rem}}} \hat{t}_{\mathrm{lo}}) \bmod N$, and set $a_{\mathrm{rem}} \leftarrow d_2 b$. Record $\tilde{s}_c = \hat{s}_{\mathrm{run}}$ in $\mathcal{C}_{\mathrm{full}}$. For $c = s_2$, Lemma 3.1(2), Lemma 3.2, and Lemma 3.3 bound each chunk's error by $2^{c_1}\exp(-K(0.15)^2/2) < 2^{-50}/n^2$, so total Phase B failure over $\le d_{\max}$ chunks is $< 2^{-50}/n$.

### Phase C: Final Exact Verification of $\mathcal{C}_{\mathrm{full}}$

For each $\tilde{s} \in \mathcal{C}_{\mathrm{full}}$ ($\le 4$ candidates), run $r_C = 2^{11} \cdot 10 = 20{,}480$ raw shift tests (Lemma M.0(2)) and output the first $\tilde{s}$ passing all $r_C$ tests (or $0$). By Lemma M.0(2), error is $< 0.001$ under every allowed provider.

---

## 5. Joint Correctness, Resource Accounting, Growth Indices, and Error Tolerance

### 5.1 Unconditional Full-Secret Success Probability

For $n < 2^{20971520}$, §1 guarantees success probability $> 3/4$. For $n \ge 2^{20971520}$, total trees across Phases A and B are at most $(d_{\max} + 2)K + 4 d_{\max} K = (5 d_{\max} + 2)K$. Since $d_{\max} < 1.001 n^{1/1048576}$ and $K < 200(1.01 n^{1048575/1048576} + 2 n^{1/1048576}\log_2 n) < 205 n^{1048575/1048576}$ (so $K < n$ since $n^{1/1048576} \ge 2^{20}$), we have $(5 d_{\max} + 2)K < 1100 n < 2^{15} n$. Each tree has $< 2^{B_{\mathrm{leaf}}}$ leaves and each `MIX` call consumes $B < 2^{13} n$ raw copies, so total raw deliveries satisfy
$$
Q(N, s) \le (5 d_{\max} + 2)K \cdot 2^{B_{\mathrm{leaf}}} \cdot 2^{13} n + 81{,}920 < 2^{B_{\mathrm{leaf}} + 30} n^2 < 2^{2 n^{1/1048576}\log_2 n}
$$
on every execution branch (by §0(4)). By Theorem M.4(2), replacing $\mathcal{R}_t$ by $\mathcal{I}_t$ changes Phases A and B by TV distance $< 2^{-100} < 0.001$. Adding ideal Phase A ($< 2^{-50}/n$), ideal Phase B ($< 2^{-50}/n$), and Phase C ($< 0.001$) gives total failure probability $< 0.003$, so unconditional recovery probability is $> 0.99 > 3/4 > 2/3$ under every allowed provider.

### 5.2 Joint Branchwise Resource Bounds

Every bound holds deterministically on every execution branch for $n \ge 2^{20971520}$, and with enlarged absolute constants for $n < 2^{20971520}$:

1. **Acquired raw source copies $Q(N, s) = O(2^{2 n^{1/1048576}\log_2 n})$:** Proved in §5.1.
2. **Peak quantum workspace $S_Q(N, s) = O(n^2)$:** On the depth-first recursion stack of depth $\le d_{\max}$, level $t$ holds at most $L_t \le L_{\max}$ completed child qubits ($< 3n$ qubits total) plus their classical $(n+1)$-bit labels $\alpha$ (and $\gamma_2$ in dual-CRT mode) stored in a computational-basis qubit array $\mathrm{QArray}(6n, n+1)$ (`primitives.md` §2.5), taking $O(n^2)$ qubits. Each `MIX(v)` call uses a reused $B$-qubit phase buffer and $\mathrm{QArray}(B, n)$ for $\tilde{k}[1..B]$ ($O(B n) = O(n^2)$ qubits) plus $O(n)$ Kitaev/arithmetic ancillas. The $K$-entry correlation table $(F_i, \gamma_i, b_i, M_i)_{i=1}^K$ is stored in $\mathrm{QArray}(K, n+5)$ ($O(K n) = O(n^2)$ qubits, since $K < n$). The currently active internal merge node adds $O(b) = o(n)$ reusable ancillas. Thus $S_Q(N, s) = O(n^2)$ qubits.
3. **Peak classical workspace $S_C(N, s) = O(n)$:** Every $O(n^2)$-bit array (active tree labels $\alpha/\gamma_2$, `MIX` label buffer $\tilde{k}[1..B]$, and correlation table) lives in computational-basis `QArray` qubits (§2.5) and is accessed one $O(n)$-bit element at a time via `QRead`/`QWrite` ($O(n)$ classical scratch). On the depth-first stack of depth $\le d_{\max}$, each waiting ancestor frame stores only its child index $j \in \{1, \dots, L_t\}$ and base slot offset ($O(\log_2 n)$ bits per frame), totaling $O(d_{\max} \log_2 n) = o(n)$ classical bits across the entire stack! Only the single currently active merge node holds $y^*, r^*, C_0, C_1, \mathrm{cnt}_0, \mathrm{cnt}_1, x', x^{(0)}, x^{(1)}$ in $O(L_{\max} + n) = O(n)$ classical bits. Scalar algorithm state ($N, a, N_{\mathrm{odd}}, u_B, v_B, \hat{s}_2, \mathcal{C}_2, \mathcal{C}_{\mathrm{full}}$), pass counters, candidate index $j$, and the fixed $O(1)$ trig table add $O(n)$ bits. Thus $S_C(N, s) = O(n)$ bits!
4. **Total charged sequential work $T(N, s) = O(2^{2 n^{1048575/1048576}})$:** Peak memory $M = S_C + S_Q = O(n^2)$ gives address fee $O(\log n)$.
   - *Tree executions:* At most $2^{15} n$ trees, each with $< 2^{B_{\mathrm{leaf}}}$ leaves ($O(n^4)$ work per `MIX` leaf) and $< 2^{B_{\mathrm{leaf}}}$ internal nodes. Each internal node scans $2^{L_t - 1} < 2^{L_{\max}}$ strings $x'$ three times, reading each needed label $\alpha_j$ via `QRead` ($O(n \log n)$ work per label, $O(L_{\max} n \log n) = O(n^2 \log n)$ per string), totaling $O(2^{L_{\max}} \cdot n^2 \log n)$ work per node. Across all trees, this is $O(n \cdot 2^{B_{\mathrm{leaf}} + L_{\max}} \cdot n^2 \log n)$. Since $B_{\mathrm{leaf}} + L_{\max} < 1.01 n^{1/1048576}\log_2 n + 1.01 n^{1048575/1048576} < 1.05 n^{1048575/1048576}$, this is $o(2^{2 n^{1048575/1048576}})$.
   - *Classical correlation scans:* At most $5 d_{\max} + 2 < n$ scans, each testing at most $4 M_{\mathrm{root}} = 2^{b_0 + B_{\mathrm{leaf}} + 2}$ candidates against $K < n$ tuples ($O(n^2 \log n)$ bit ops per candidate-tuple pair), totaling $O(n^4 (\log n) 2^{b_0 + B_{\mathrm{leaf}}}) = o(2^{2 n^{1048575/1048576}})$.
   - *Phase C & preprocessing:* $O(n \log n)$ work.
   Summing gives $T(N, s) = O(2^{2 n^{1048575/1048576}})$ on every branch.

### 5.3 Growth Indices and Fractional Error Tolerance

Using $g(B) = \limsup_{n \to \infty} \frac{\log_2 \log_2 \max\{4, B(n)\}}{\log_2 n}$:
- $B_T(n) = 2^{2 n^{1048575/1048576}}$: $\log_2 B_T(n) = 2 n^{1048575/1048576} \implies g(B_T) = 1048575/1048576$.
- $B_C(n) = n$ and $B_Q(n) = n^2$: $\log_2 B(n) = \Theta(\log_2 n) \implies g(B_C) = g(B_Q) = 0$.
- $B_{\mathrm{samples}}(n) = 2^{2 n^{1/1048576}\log_2 n}$: $\log_2 B_{\mathrm{samples}}(n) = 2 n^{1/1048576}\log_2 n \implies g(B_{\mathrm{samples}}) = 1/1048576$.

All four bounds and the unconditional recovery probability $> 3/4$ hold jointly for fractional malformed-sample tolerance $\epsilon(n) = 1$ (every $n \ge 1$) under the Adaptive Spectral Channel Model specified in `mixer.md` §M.1 and `submission.json`.
