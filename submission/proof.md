# CHUNKLOW-LOG64-LEAFMIX: Full-Tolerance ($\epsilon = 1$) Chebyshev-Windowed $1.5D$ Leaf-Mixed Collimation Achieving $O(n^{387/128} (\log_2 n)^3 2^{64 n / \log_2 n})$ Time, $O(n)$ Qubits, and Near-Linear $O(n^{131/128} (\log_2 n)^4)$ Samples

## 0. Overview and Main Theorem

We present a single uniform, self-contained quantum algorithm **CHUNKLOW-LOG64-LEAFMIX** solving the Dihedral Coset Problem (DCP) over every cyclic group $\mathbb{Z}/N\mathbb{Z}$ ($N \ge 2$, $n = \lceil \log_2 N \rceil$) under **every provider in the Adaptive Spectral Channel Model** (`leafmix.md` §M.1, allowing full fractional malformed-sample tolerance $\epsilon(n) = 1$, arbitrary private quantum memory entanglement, and adaptivity to all earlier measurement outcomes) in the challenge model `dcp-uniform-clifford-t-bit-operations-v1`. Combining Chebyshev-windowed exact-remainder single-small-leaf $1.5D$ trees (`trees.md` Lemmas 3.1–3.6) at logarithmic depth $D = \lfloor (\lfloor \log_2 n \rfloor + 1) / 64 \rfloor$ with the affine-subspace signed-erasure leaf mixer **`LEAFMIX`** (`leafmix.md` §M.4), CHUNKLOW-LOG64-LEAFMIX achieves $T = O(n^{387/128} (\log_2 n)^3 2^{64 n / \log_2 n})$, linear qubits $S_Q = O(n)$, and near-linear raw samples $Q = O(n^{131/128}(\log_2 n)^4) = o(n^{103/100})$ at full $\epsilon(n) = 1$.

**Main Theorem.** *For every integer $N \ge 2$, every secret $s \in \mathbb{Z}/N\mathbb{Z}$ ($n = \lceil \log_2 N \rceil$), and every provider in the Adaptive Spectral Channel Model (`leafmix.md` §M.1, $\epsilon(n) = 1$), the single algorithm **CHUNKLOW-LOG64-LEAFMIX** (threshold $n_0 = 2^{512}$, $\ell_n = \lfloor \log_2 n \rfloor$, depth $D = \lfloor (\ell_n + 1)/64 \rfloor$, block parameter $m = \lfloor n / (D+1) \rfloor$, remainder $r = n - (D+1)m$, and leaf mixer `LEAFMIX` of block size $B = 2^{13}(3n + 100) < 2^{15} n$ raw copies per leaf) recovers the entire secret $s$ with unconditional probability $> 3/4$ (and $> 0.99$ for $n \ge 2^{512}$, hence strictly above $2/3$ for all $N \ge 2$). On every execution branch (including all leaf-mixer blocks, FWHT leaf tables, aborts, retries, resets, and discarded copies), the same algorithm and configuration jointly satisfy:*
- *Total charged sequential work:* $T(N, s) = O\!\left(n^{387/128} (\log_2 n)^3 2^{64 n / \log_2 n}\right)$ bit operations (exact growth index $g(B_T) = 1$);
- *Peak allocated classical workspace:* $S_C(N, s) = O\!\left(n^{65/64} (\log_2 n)^2 2^{64 n / \log_2 n}\right)$ bits (exact growth index $g(B_C) = 1$);
- *Peak allocated quantum workspace:* $S_Q(N, s) = O(n)$ qubits (exact growth index $g(B_Q) = 0$);
- *Total acquired raw source copies:* $Q(N, s) = O\!\left(n^{131/128} (\log_2 n)^4\right) = o(n^{103/100})$ copies (exact growth index $g(B_{\mathrm{samples}}) = 0$);
- *Fractional malformed-sample tolerance:* $\epsilon(n) = 1$ for every $n \ge 1$ under the Adaptive Spectral Channel Model.

*All hidden constants are absolute (independent of $N$, $s$, the provider, and measurement outcomes).*

**Key parameter inequalities for $n \ge n_0 = 2^{512}$.** Let $\ell_n = \lfloor \log_2 n \rfloor \ge 512$ ($2^{\ell_n} \le n < 2^{\ell_n+1}$), $D = \lfloor (\ell_n + 1) / 64 \rfloor \ge 8$, $h_D = \lceil (D+1)/2 \rceil \le D/2 + 1$, $r_{\mathrm{thr}} = \max(6, \lceil \log_2(D + 4) \rceil)$, $m = \lfloor n / (D+1) \rfloor$, and $r = n - (D+1)m \in \{0, \dots, D\}$. Since $D + 1 > \frac{1}{64}(\ell_n + 1) > \frac{1}{64}\log_2 n$ and $D \le \frac{1}{64}\log_2 n + \frac{1}{64}$:

$$
\frac{\log_2 n}{64} < D + 1 \le \frac{\log_2 n}{64} + \frac{65}{64} \le \frac{1}{48}\log_2 n, \qquad D \le \frac{\log_2 n}{64} + \frac{1}{64}, \qquad 2^D \le 2 n^{1/64}, \qquad 2^{h_D} \le 3 n^{1/128}, \qquad \frac{48 n}{\log_2 n} \le m < \frac{64 n}{\log_2 n}.
$$

In particular, $m \ge 2^{500} > 2^{490} D$, $D + 3 < 2^{r_{\mathrm{thr}}} \le 2(D + 4) = O(\log_2 n)$, $(D+1)m \le n \le (D+1)m + D$, and $2^m < 2^{64 n / \log_2 n}$.

Primitive subroutines (§2.1–§2.4) are proved in `primitives.md`; the Adaptive Spectral Channel Model and `LEAFMIX` (§§M.1–M.4) are proved in `leafmix.md`; fully-adaptive collimation trees, Chebyshev windowing, and height-induction Lemmas 3.1–3.6 (§3) are proved in `trees.md`.

---

## 1. Finite Branch ($n < 2^{512}$)

For every $N \ge 2$ with $n = \lceil \log_2 N \rceil < n_0 = 2^{512}$ (a fixed finite set of moduli), CHUNKLOW-LOG64-LEAFMIX runs spectral-robust brute-force shift testing: set $r_{\mathrm{fin}} = 2^{11}(n + 2)$; for each $v \in \{0, \dots, N-1\}$, acquire $r_{\mathrm{fin}}$ fresh raw deliveries sequentially, apply controlled-$f_v$ (§2.1), apply $H$ to the first qubit, measure it, and reset all qubits; output the first $v$ yielding $r_{\mathrm{fin}}$ zeros (or $0$ if none passes). By Lemma M.0(2) (`leafmix.md` §M.2), $v = s$ passes with probability $1$ and each wrong $v \neq s$ passes with probability $\le (1 - 2^{-11})^{2^{11}(n+2)} \le e^{-(n+2)} < 2^{-(n+2)} \le 1/(4N)$, so union-bound failure probability is $< 1/4$ and unconditional success probability is $> 3/4$ under every allowed provider. All four worst-case resources are bounded by absolute constants on $n < 2^{512}$ and absorbed into the $O(\cdot)$ constants of the Main Theorem.

*(Section 2 is in `primitives.md`, Section 3 is in `trees.md`, and §§M.1–M.4 are in `leafmix.md`.)*

---

## 4. Full Algorithm CHUNKLOW-LOG64-LEAFMIX for $n \ge 2^{512}$

Given $N \ge 2$ with $n = \lceil \log_2 N \rceil \ge 2^{512}$, compute $\ell_n, D, h_D, r_{\mathrm{thr}}, m, r$ and factor $N = 2^a N_{\mathrm{odd}}$ ($N_{\mathrm{odd}}$ odd, $a \ge 0$). Precompile once the $k_{\max} = \lceil \log_2(n + 200) \rceil + h_D + r_{\mathrm{thr}} + 45 = O(\log n)$ Solovay–Kitaev Clifford+T phase words $W_r$ (`primitives.md` §2.4). Set the target zeroed-bit count:
$$
B_{\mathrm{zero}} = \begin{cases} D m & \text{if } r \le r_{\mathrm{thr}} \text{ (Subcase 2a)}, \\ D m + r = n - m & \text{if } r > r_{\mathrm{thr}} \text{ (Subcase 2b)}. \end{cases}
$$
Note $n - m - r_{\mathrm{thr}} \le B_{\mathrm{zero}} \le n - m$ in both subcases, so $\eta = 2^{B_{\mathrm{zero}}} / N \in [2^{-m - r_{\mathrm{thr}}}, 2^{-m + 1})$. Throughout §4, we analyze Phases A and B in the idealized Kitaev execution ($\mathcal{I}_t$ replacing $\mathcal{R}_t$), which Theorem M.4 (`leafmix.md`) couples to the real execution within TV distance $< 2^{-80} < 0.001$.

### Phase A: Recovering $s_2 = s \bmod N_{\mathrm{odd}}$

Phase A splits on whether $a \le B_{\mathrm{zero}}$ (Case 2) or $a > B_{\mathrm{zero}}$ (Case 1).

#### Case 2: $a \le B_{\mathrm{zero}}$

Since $2^a N_{\mathrm{odd}} = N > 2^{n-1} \ge 2^{B_{\mathrm{zero}} + m - 1}$, we have $N_{\mathrm{odd}} > 2^{m - 1} \ge 2^{2^{499}}$. Set $b = m - 18 \ge 2^{500} - 18$ and chunk count $R_{\mathrm{chunks}} = \lceil n / b \rceil \le D + 2$ (since $n \le (D+1)m + D$ and $(D+1)(m-18) + (m-18) = (D+2)m - 18(D+2) > n$).

Initialize $\hat{s}_2 = 0$. For $r_{\mathrm{ch}} = 1, 2, \dots, R_{\mathrm{chunks}}$:
- **Stopping check:** If $r_{\mathrm{ch}} \ge 2$ and $N_{\mathrm{odd}} < 4 \cdot 2^{(r_{\mathrm{ch}} - 1)b}$, stop the loop.
- **CRT multiplier:** Set $e = B_{\mathrm{zero}} - a \ge 0$. Compute $c \equiv 2^{(r_{\mathrm{ch}} - 1)b} \cdot (2^e)^{-1} \pmod{N_{\mathrm{odd}}}$ and by CRT the unique $M_{\mathrm{mult}} \in (\mathbb{Z}/N\mathbb{Z})^\times$ with $M_{\mathrm{mult}} \equiv 1 \pmod{2^a}$ and $M_{\mathrm{mult}} \equiv c \pmod{N_{\mathrm{odd}}}$ (or $M_{\mathrm{mult}} = c$ when $a = 0$).
- **Chebyshev-windowed integer-mode tree trial:**
  - In **Subcase 2a ($r \le r_{\mathrm{thr}}$)**, run a depth-$D$ **uniform** integer-mode tree ($2^D$ leaves, $m_j = m, d_j = 6, b_1 = \dots = b_D = m$).
  - In **Subcase 2b ($r > r_{\mathrm{thr}}$)**, run a depth-$(D+1)$ **Case-2b single-small-leaf** integer-mode tree ($2^{D+1}-1$ leaves with $m_j = m, d_j = 6$, plus $1$ rightmost leaf with $m_{N_{\mathrm{leaf}}} = r, d_{N_{\mathrm{leaf}}} = 0$; $b_1 = \dots = b_D = m, b_{D+1} = r$).
  - Each leaf calls `LEAFMIX(\hat{s}_2, m_j)` (`leafmix.md` §M.4) and sets $\alpha^{(j)}[w] = (M_{\mathrm{mult}}^{-1} \cdot \alpha_{\mathrm{raw}}[w]) \bmod N \in \{0, \dots, N-1\}$. At the root, every surviving $w \in \mathcal{B}_Y$ has phase $\gamma[w] u_{r_{\mathrm{ch}}} / N_{\mathrm{odd}} \pmod 1$ where $u_{r_{\mathrm{ch}}} = (2^{(r_{\mathrm{ch}} - 1)b}(s_2 - \hat{s}_2)) \bmod N_{\mathrm{odd}}$.
  - If the tree aborts or $|\mathcal{B}_Y| \notin [\frac{1}{8} 2^m, 32 \cdot 2^m]$, reset all qubits and return `ABORT`.
  - **Coherent Chebyshev root-label windowing:** Let $\mu_{\mathrm{root}} = N_{\mathrm{leaf}}(N - 1)/2$ and $W = 8 \cdot 2^{h_D} N$. Every root entry $w \in \mathcal{B}_Y$ has exact unreduced sum $K_{\mathrm{root}}(w) = 2^{B_{\mathrm{zero}}}\gamma[w] + C_{\mathrm{root}}(Y)$ (`trees.md` §3.1). Classically identify the in-window subset $\mathcal{B}_{\mathrm{win}} = \{w \in \mathcal{B}_Y : |K_{\mathrm{root}}(w) - \mu_{\mathrm{root}}| \le W\}$ of size $L_{\mathrm{win}} = |\mathcal{B}_{\mathrm{win}}|$ and compute the bit indicator $\mathrm{inw}[w] = \mathbf{1}[w \in \mathcal{B}_{\mathrm{win}}]$. Load $\mathrm{inw}[w]$ into a $1$-qubit ancilla via one size-$|\mathcal{B}_Y|$ contiguous QROM (`primitives.md` §2.3) and measure it: if outcome is $0$, or if $L_{\mathrm{win}} \notin [\frac{1}{16} 2^m, 32 \cdot 2^m]$, reset and return `ABORT`. Otherwise, reversibly compress $|w\rangle \mapsto |w'\rangle \in \{0, \dots, L_{\mathrm{win}}-1\}$ via two contiguous QROMs, and shift all window labels by the constant integer $\gamma_{\min} = \min_{w \in \mathcal{B}_{\mathrm{win}}} \gamma[w]$ (global phase!):
    $$
    \tilde{\gamma}[w'] = \gamma[w(w')] - \gamma_{\min} \in \left\{0, 1, \dots, \left\lfloor \frac{2W}{2^{B_{\mathrm{zero}}}} \right\rfloor\right\}.
    $$
    Since $2W / 2^{B_{\mathrm{zero}}} = 16 \cdot 2^{h_D} / \eta \le 16 \cdot 2^{h_D + m + r_{\mathrm{thr}}} = 2^{m + h_D + r_{\mathrm{thr}} + 4} < 2^{m + h_D + r_{\mathrm{thr}} + 5} =: M_2$, set $M_{\mathrm{qft}} = 4 M_2 = 2^p$ ($p = m + h_D + r_{\mathrm{thr}} + 7 < n$).
- **Streaming candidate search and verification:** Set $R_{\mathrm{rep}} = 2^{h_D + r_{\mathrm{thr}} + 23}(\ell_n + 1)$ and $K_{\mathrm{test}} = 1300\big(h_D + r_{\mathrm{thr}} + 2(\ell_n + 1) + 35\big)$. Repeat for $i = 1, \dots, R_{\mathrm{rep}}$:
  1. Run one Case-2 windowed trial; if it returns `ABORT`, skip to $i + 1$. Otherwise map $|w'\rangle|0^p\rangle|0^{q_{\mathrm{reg}}}\rangle \mapsto |0^{q_{\mathrm{reg}}}\rangle|\tilde{\gamma}[w']\rangle|r_{w'}\rangle$ (§2.3), run $\widetilde{\mathrm{QFT}}_{4M_2}^\dagger$ (§2.4), and record $j_i \in \{0, \dots, 4M_2 - 1\}$.
  2. Immediately test $\hat{\theta}_i = j_i / (4M_2)$ using $K_{\mathrm{test}}$ fresh sequential Case-2 windowed trials: on each verification trial, output `REJECT` on `ABORT`, else run the compiled $H^{\otimes q}$ verification circuit (§2.4) on $(|w'\rangle, \tilde{\gamma})$ for $\hat{\theta}_i$.
  3. If at least $\frac{3}{100} K_{\mathrm{test}} = 39(h_D + r_{\mathrm{thr}} + 2(\ell_n+1) + 35)$ accept, set $\hat{\theta} = \hat{\theta}_i$ and break. (Default $\hat{\theta} = 0$ if none accepts.)
- **Update $\hat{s}_2$:** For $r_{\mathrm{ch}} = 1$, $\hat{s}_2 \leftarrow \lfloor (\hat{\theta} - 2^{-(m-14)}) N_{\mathrm{odd}} \rfloor \bmod N_{\mathrm{odd}}$. For $r_{\mathrm{ch}} \ge 2$, if $\hat{\theta} \ge 3/4$ set $\hat{u}_{\mathrm{lo}} = 0$, else $\hat{u}_{\mathrm{lo}} = \max(0, \lfloor (\hat{\theta} - 2^{-(m-14)}) N_{\mathrm{odd}} \rfloor)$, set $\Delta_s = \lfloor \hat{u}_{\mathrm{lo}} / 2^{(r_{\mathrm{ch}}-1)b} \rfloor$, and update $\hat{s}_2 \leftarrow (\hat{s}_2 + \Delta_s) \bmod N_{\mathrm{odd}}$.

Output $\mathcal{C}_2 = \{(\hat{s}_2 + \nu) \bmod N_{\mathrm{odd}} : \nu \in \{0, 1, 2, 3\}\}$.

**Proof of Case 2 correctness (in the idealized Kitaev execution of Theorem M.4).** Conditioned on any prior history $\mathcal{H}_{\mathrm{tree}-1}$, in both Subcase 2a and Subcase 2b, Lemma 3.1(1)–(2) gives $U_{\mathrm{root}} < 2 \cdot 2^m + 1$ and $U_v < 2 \cdot 2^m + 1$ at every node $v$. In the un-aborted continuation (`trees.md` §3.2), bound the six bad events:
1. Lower tail $|\mathcal{B}_{\mathrm{root}}| \le \frac{1}{8} 2^m$: $< 1/7 < 0.143$ (Lemma 3.4).
2. Upper tail $|\mathcal{B}_{\mathrm{root}}| > 32 \cdot 2^m$: $< (2\cdot 2^m + 1)/(32\cdot 2^m) < 0.063$ (Lemma 3.3(1) and Markov).
3. Any internal node exceeds $L_{\max} = 2^{D + r_{\mathrm{thr}} + 8} 2^m$: $< 2^{D+1} \cdot 2.01 / 2^{D + r_{\mathrm{thr}} + 8} < 1/64 < 0.016$.
4. Collision ratio $C_0 / |\mathcal{B}_{\mathrm{root}}| > 32$: by Lemma 3.3(2), $\mathbb{E}_{\mathrm{cont}}[C_0 / |\mathcal{B}_{\mathrm{root}}|] \le \eta \cdot 2 \cdot 2^m < 4$, so Markov gives $< 4/32 = 0.125$.
5. Leaf-drop abort across $\le 2^{D+1}$ leaves: $\le 2^{D+1} \cdot 6 \cdot 2^{-m} < 2^{-30000}$.
6. Window loss $|\mathcal{B}_{\mathrm{win}}| < \frac{1}{2}|\mathcal{B}_{\mathrm{root}}|$: $< 0.003$ (Lemma 3.2).

Summing gives $< 0.351$, so the root is *good* with conditional probability $> 0.64$. Conditioned on a good root, $L_{\mathrm{win}} \ge \frac{1}{2}|\mathcal{B}_Y| \ge \frac{1}{16}2^m$, so the window measurement outputs $1$ with probability $L_{\mathrm{win}}/|\mathcal{B}_Y| \ge 1/2$. Thus each Case-2 trial is *good & in-window* ($L_{\mathrm{win}} \in [\frac{1}{16}2^m, 32\cdot 2^m]$, $C_{0,\mathrm{win}}/L_{\mathrm{win}} \le 64$) with conditional probability $> 0.32 > 1/4$.
- *QFT discovery:* With $j^* = \lfloor 4M_2 u_{r_{\mathrm{ch}}}/N_{\mathrm{odd}} \rceil \bmod (4M_2)$, $|\text{phase error}| \le \pi/4$, $K \le 65$, Lemma 3.5 gives $P_{\mathrm{exact}}(j^* \mid \mathrm{good\ \&\ in\text{-}win}) \ge \frac{(1/2)(2^m/16)}{4 \cdot (4 \cdot 2^{m + h_D + r_{\mathrm{thr}} + 5}) \cdot 65} > 2^{-(h_D + r_{\mathrm{thr}} + 19)}$. Subtracting compilation error $2^{-(h_D + r_{\mathrm{thr}} + 40)}$ (Lemma 2.2) and multiplying by $1/4$ gives conditional discovery prob $> 2^{-(h_D + r_{\mathrm{thr}} + 22)}$. By Lemma 3.6, $R_{\mathrm{rep}} = 2^{h_D + r_{\mathrm{thr}} + 23}(\ell_n+1)$ trials miss $j^*$ with prob $\le e^{-2(\ell_n+1)} < 1/n^2$.
- *Verification discrimination:* For $\hat{\theta} = j^*/(4M_2)$, conditional accept prob $\ge \frac{1}{4}(\frac{1}{4} - 2^{-(h_D+r_{\mathrm{thr}}+40)}) > 0.05$. For any wrong candidate with $\|\delta\|_{\mathbb{R}/\mathbb{Z}} \ge 2^{-(m-14)}$, on any un-aborted tree passing the $L_{\mathrm{win}} \ge 2^m/16$ cutoff, the window measurement enters $\mathcal{B}_{\mathrm{win}}$ with probability $L_{\mathrm{win}}/|\mathcal{B}_Y|$ and accepts with exact probability $\le |\mathcal{B}_Y| Z_{\mathrm{win}}(\delta) / L_{\mathrm{win}}^2$, so their product is $\le Z_{\mathrm{win}}(\delta)/L_{\mathrm{win}} \le \frac{16}{2^m} Z_{\mathrm{win}}(\delta)$. By the continuation coupling (§3.2) and Lemma 3.3(2), conditional expected exact false-accept prob is $\le \frac{16}{2^m}\big(1 + (\frac{2\cdot 2^{-m}}{2\cdot 2^{-(m-14)}} + 2^{-m-100})(2\cdot 2^m)\big) < 16\cdot 2^{-m} + \frac{32}{16384} + 2^{-95} < 0.003$; adding compilation error gives $< 0.01$. Threshold $0.03$ (gap $\ge 1/50$) and Lemma 3.6 bound error over all $\le R_{\mathrm{rep}}$ candidates by $R_{\mathrm{rep}} e^{-2 K_{\mathrm{test}}(1/50)^2} < 2^{-25}/n$ per chunk.
- *Chunk invariant:* With $b = m - 18$ and $\|\delta\| < 2^{-(m-14)}$, the chunk invariant preserves $0 \le s_2^{(r_{\mathrm{ch}}+1)} < \frac{1}{2} N_{\mathrm{odd}}/2^{r_{\mathrm{ch}} b}$ and halts with $s_2 \in \mathcal{C}_2$ within $\le D + 2$ chunks, failing with probability $< (D+2)(1/n^2 + 2^{-25}/n) < 2^{-19}$.

#### Case 1: $a > B_{\mathrm{zero}}$ (No-Slice Single-Tree Dual-CRT Recovery)

In both Subcases 2a and 2b, $N_{\mathrm{odd}} = N/2^a \le 2^n / 2^{B_{\mathrm{zero}} + 1} < 2^{m + r_{\mathrm{thr}}}$.
- If $N_{\mathrm{odd}} = 1$, output $\mathcal{C}_2 = \{0\}$ immediately.
- If $3 \le N_{\mathrm{odd}} < 2^{m + r_{\mathrm{thr}}}$: since $Dm \le B_{\mathrm{zero}} < a \le n < (D+2)m$, write $a = q_a m + r_a$ with $q_a = \lfloor a / m \rfloor \in \{D, D + 1\}$ and $r_a \in \{0, \dots, m - 1\}$. Compute Bézout integers $u_B, v_B$ with $u_B N_{\mathrm{odd}} + v_B 2^a = 1$. For every leaf $j$ calling `LEAFMIX(0, m_j)`, define the dual-CRT labels $\alpha_1^{(j)}[w] = (u_B \alpha_{\mathrm{raw}}[w]) \bmod 2^a \in \mathbb{Z}/2^a\mathbb{Z}$ and $\alpha_2^{(j)}[w] = (v_B \alpha_{\mathrm{raw}}[w]) \bmod N_{\mathrm{odd}} \in \mathbb{Z}/N_{\mathrm{odd}}\mathbb{Z}$, so the leaf phase decomposes identically as $\frac{\alpha_{\mathrm{raw}}[w] s}{2^a N_{\mathrm{odd}}} \equiv \frac{\alpha_1[w] s_1}{2^a} + \frac{\alpha_2[w] s_2}{N_{\mathrm{odd}}} \pmod 1$.

  Run a **Case-1 single-tree trial** in **dual-CRT mode** (zeroing all $a$ bits of $\alpha_1$ while carrying $\gamma_2 \bmod N_{\mathrm{odd}}$ classically):
  - If $r_a = 0$: uniform depth-$q_a$ tree ($m_j = m, d_j = 6, b_1 = \dots = b_{q_a} = m$).
  - If $1 \le r_a \le m - 1$: Case-1 single-small-leaf depth-$(q_a+1)$ tree ($2^{q_a+1}-1$ leaves with $m_j = m, d_j = 6$, plus $1$ rightmost leaf with $m_{N_{\mathrm{leaf}}} = r_a, d_{N_{\mathrm{leaf}}} = 0$; $b_1 = \dots = b_{q_a} = m, b_{q_a+1} = r_a$).
  - Return `ABORT` if the tree aborts or $|\mathcal{B}_Y| \notin [\frac{1}{8} 2^m, 16 \cdot 2^{r_{\mathrm{thr}}} \cdot 2^m]$; otherwise $s_1$ cancels identically, leaving $|\psi_{\mathrm{root}}\rangle = |\mathcal{B}_Y|^{-1/2}\sum_w e^{2\pi i \gamma_2[w] s_2 / N_{\mathrm{odd}}} |w\rangle$.

  Set $M_1 = 2^{\lceil \log_2 N_{\mathrm{odd}} \rceil} \le 2^{m + r_{\mathrm{thr}}}$, $M_{\mathrm{qft}} = 4 M_1 = 2^{p_1}$ ($p_1 \le m + r_{\mathrm{thr}} + 2 < n$), $R_{c1} = 2^{r_{\mathrm{thr}} + 16}(\ell_n + 1)$, and $K_{c1} = 104(r_{\mathrm{thr}} + 2(\ell_n + 1) + 35)$. For $i = 1, \dots, R_{c1}$: run one Case-1 tree; if un-aborted, run $\widetilde{\mathrm{QFT}}_{4M_1}^\dagger$ on $|\gamma_2[w]\rangle|r_w\rangle$, round $\hat{s}_{2,i} = \lfloor N_{\mathrm{odd}} j_i / (4M_1) + 1/2 \rfloor \bmod N_{\mathrm{odd}}$, and test $\hat{s}_{2,i}$ with $K_{c1}$ fresh sequential Case-1 trees (`REJECT` on `ABORT`, else compiled $H^{\otimes q}$ verification for $\hat{\theta} = \hat{s}_{2,i}/N_{\mathrm{odd}}$). If at least $K_{c1}/8 = 13(r_{\mathrm{thr}} + 2(\ell_n+1) + 35)$ accept, set $\mathcal{C}_2 = \{\hat{s}_{2,i}\}$ and break. (Default $\mathcal{C}_2 = \{0\}$.)

  *Correctness of Case 1:* Conditioned on $\mathcal{H}_{\mathrm{tree}-1}$, Lemma 3.1(1),(3) gives $U_v < 2^{r_{\mathrm{thr}}} 2^m$ at every node $v$. Bad-event bounds: lower tail $|\mathcal{B}_{\mathrm{root}}| \le \frac{1}{8}2^m$: $< 1/7$ (Lemma 3.4); upper tail $|\mathcal{B}_{\mathrm{root}}| > 16\cdot 2^{r_{\mathrm{thr}}} 2^m$: $< 1/16$ (Lemma 3.3(1)); internal cap $L_{\max} = 2^{D + r_{\mathrm{thr}} + 8} 2^m$: $< 2^{D+2} \cdot 2^{r_{\mathrm{thr}}}/2^{D + r_{\mathrm{thr}} + 8} = 1/64 < 1/32$; $k_2$-collision ratio $C_{0,k_2}/|\mathcal{B}_{\mathrm{root}}| > 8\cdot 2^{r_{\mathrm{thr}}} 2^m / N_{\mathrm{odd}}$: $< 1/8$ (Lemma 3.3(4)); leaf drop: $< 2^{-30000}$. Summing gives $< 0.362$, so good-tree probability is $> 0.63$. On a good tree, $L \ge 2^{m-3}$, $N_{\mathrm{odd}}/L < 2^{r_{\mathrm{thr}} + 3}$, and $K \le 2 + 64\cdot 2^{r_{\mathrm{thr}}} L / N_{\mathrm{odd}}$. Lemma 3.5 gives $P_{\mathrm{exact}}(j^* \mid \mathrm{good}) \ge \frac{1}{64(2 N_{\mathrm{odd}}/L + 64\cdot 2^{r_{\mathrm{thr}}})} > \frac{1}{5120 \cdot 2^{r_{\mathrm{thr}}}} > 2^{-(r_{\mathrm{thr}} + 13)}$, giving conditional discovery prob $> 0.63(2^{-(r_{\mathrm{thr}}+13)} - 2^{-(h_D+r_{\mathrm{thr}}+40)}) > 2^{-(r_{\mathrm{thr}} + 14)}$ and miss prob $\le e^{-4(\ell_n+1)} < 1/n^2$ (Lemma 3.6). In verification, $\hat{s}_2 = s_2$ accepts with conditional prob $> 1/4$; any $\hat{s}_2 \neq s_2$ has $\mathbb{E}_{\mathrm{cont}}[Z_{k_2}] \le 1 + \delta_{\mathrm{pair}} 2^{r_{\mathrm{thr}}} 2^m < 1 + 2^{-90}$ (Lemma 3.3(4)), giving conditional false-accept prob $\le 8(1+2^{-90})2^{-m} + 2^{-(h_D+r_{\mathrm{thr}}+40)} < 1/100$. Threshold $1/8$ (gap $> 1/10$) and Lemma 3.6 give error $\le R_{c1} e^{-2.08(r_{\mathrm{thr}} + 2(\ell_n+1) + 35)} < 2^{-30}/n$, so total Case 1 failure is $< 2^{-19}$.

### Phase B: Recovering $t \in \mathbb{Z}/2^a\mathbb{Z}$ for Each Candidate in $\mathcal{C}_2$

If $a = 0$, set $\mathcal{C}_{\mathrm{full}} = \mathcal{C}_2$. Otherwise ($a \ge 1$), for each $c \in \mathcal{C}_2$ ($\le 4$ candidates), initialize $a_{\mathrm{rem}} = a$, $\hat{s}_{\mathrm{run}} = c$, $R_{s1} = 1200(\ell_n + 1)$, $K_{s1} = 104(\ell_n + 1) + 1520$. While $a_{\mathrm{rem}} > 0$: set $q_2 = \lfloor (a_{\mathrm{rem}} - 1)/m \rfloor \in \{0, \dots, D+1\}$ and $c_1 = a_{\mathrm{rem}} - q_2 m \in \{1, \dots, m\}$. Every Phase B tree uses uniform power-of-two mode ($M_{\mathrm{mod}} = 2^{a_{\mathrm{rem}}}$, depth $q_2$, $m_j = m, d_j = 6, b_t = m$; each leaf calls `LEAFMIX(\hat{s}_{\mathrm{run}}, m)` and sets $\alpha^{(j)}[w] = \alpha_{\mathrm{raw}}[w] \bmod 2^{a_{\mathrm{rem}}}$). Run streaming search for $i = 1, \dots, R_{s1}$: (1) run one tree; if aborted or $|\mathcal{B}_Y| \notin [\frac{1}{8}2^m, 16\cdot 2^m]$, reset and skip; else map $|w\rangle \mapsto |\gamma[w]\rangle|r_w\rangle$, apply $\widetilde{\mathrm{QFT}}_{2^{c_1}}^\dagger$, record $\hat{t}_i$; (2) test $\hat{t}_i$ with $K_{s1}$ fresh sequential trees (`REJECT` if aborted or $|\mathcal{B}_Y| \notin [\frac{1}{8}2^m, 16\cdot 2^m]$, else compiled $H^{\otimes q}$ verification for $\hat{\theta} = \hat{t}_i / 2^{c_1}$); (3) if at least $K_{s1}/8 = 13(\ell_n+1) + 190$ accept, set $\hat{t}_{\mathrm{lo}} = \hat{t}_i$ and break (default $0$). Update $\hat{s}_{\mathrm{run}} \leftarrow (\hat{s}_{\mathrm{run}} + N_{\mathrm{odd}} 2^{a - a_{\mathrm{rem}}} \hat{t}_{\mathrm{lo}}) \bmod N$ and $a_{\mathrm{rem}} \leftarrow q_2 m$. Record $\tilde{s}_c = \hat{s}_{\mathrm{run}}$ in $\mathcal{C}_{\mathrm{full}}$.

*Correctness of Phase B (for $c = s_2$):* By Lemmas 3.1(1), 3.3(3), and 3.4, each tree is good ($|\mathcal{B}_Y| \in [\frac{1}{8}2^m, 16\cdot 2^m]$, no cap abort, no leaf drop, $C_0/|\mathcal{B}_Y| \le 8\cdot 2^m/2^{c_1}$) with conditional probability $> 0.63$, giving $P_{\mathrm{exact}}(t_{\mathrm{lo}}) \ge 1/320$ (Lemma 3.5), conditional discovery prob $> 1/600$, and miss prob $\le 1/n^2$ (Lemma 3.6). True $\hat{t} = t_{\mathrm{lo}}$ accepts with conditional prob $> 1/4$; any $\hat{t} \neq t_{\mathrm{lo}}$ has $\mathbb{E}_{\mathrm{cont}}[Z] \le 1 + \delta_{\mathrm{pair}} 2^m < 1 + 2^{-100}$ (Lemma 3.3(3)), so the $|\mathcal{B}_Y| \ge 2^m/8$ cutoff on verification trees gives conditional false-accept prob $< 1/100$. Threshold $1/8$ (gap $> 1/10$) and Lemma 3.6 give error $< 2^{-30}/n$ per chunk; over $\le D + 2$ chunks, total Phase B failure is $< 2^{-19}$.

### Phase C: Final Exact Verification of $\mathcal{C}_{\mathrm{full}}$

For each candidate $\tilde{s} \in \mathcal{C}_{\mathrm{full}}$ ($\le 4$ candidates), run $r_C = 2^{11} \cdot 10 = 20{,}480$ consecutive raw shift tests (controlled-$f_{\tilde{s}}$ and $X$-basis measurement, Lemma M.0(2)). Output the first $\tilde{s}$ passing all $r_C$ tests (or $0$ if none passes). The true $s$ passes with probability $1$ and each wrong candidate passes with probability $\le (1 - 2^{-11})^{20480} \le e^{-10} < 10^{-4}$, giving union-bound error $< 0.001$ under every allowed provider.

---

## 5. Joint Correctness, Resource Accounting, Growth Indices, and Error Tolerance

### 5.1 Unconditional Full-Secret Success Probability

For $n < 2^{512}$, §1 and Lemma M.0(2) guarantee success probability $> 3/4$. For $n \ge 2^{512}$, count total calls to `LEAFMIX` ($N_{\mathrm{leaves,total}}$) deterministically on every branch (using $D + 2 = O(\log_2 n)$, $2^D \le 2 n^{1/64}$, $2^{h_D} \le 3 n^{1/128}$, $2^{r_{\mathrm{thr}}} = O(\log_2 n)$, and $K_{\mathrm{test}}, K_{c1} = O(\log_2 n)$):
- **Phase A (Case 2):** at most $(D+2) \cdot R_{\mathrm{rep}} \cdot (1 + K_{\mathrm{test}}) \cdot 2^{D+1} = O\big((\log_2 n) \cdot (n^{1/128}(\log_2 n)^2) \cdot (\log_2 n) \cdot n^{1/64}\big) = O(n^{3/128}(\log_2 n)^4)$ leaves, and explicitly $< 2^{D + h_D + 44} n$.
- **Phase A (Case 1):** at most $R_{c1} \cdot (1 + K_{c1}) \cdot 2^{D+2} = O(n^{1/64}(\log_2 n)^3) = o(n^{3/128}(\log_2 n)^4)$ leaves.
- **Phase B:** at most $4(D+2) \cdot R_{s1} \cdot (1 + K_{s1}) \cdot 2^{D+1} = O(n^{1/64}(\log_2 n)^3) = o(n^{3/128}(\log_2 n)^4)$ leaves.

Thus $N_{\mathrm{leaves,total}} = O(n^{3/128}(\log_2 n)^4)$ and $N_{\mathrm{leaves,total}} < 2^{D + h_D + 45} n$ on every branch. Each `LEAFMIX` call consumes $B = 2^{13}(3n + 100) < 2^{15} n$ raw deliveries, and Phase C consumes at most $81{,}920$ raw deliveries, so total raw deliveries satisfy
$$
Q(N, s) \le N_{\mathrm{leaves,total}} B + 81{,}920 = O\!\left(n^{131/128}(\log_2 n)^4\right) = o(n^{103/100})
$$
and $Q(N, s) < 2^{D + h_D + 61} n^2$ on every branch. By Theorem M.4(2) (`leafmix.md`), replacing every real Kitaev extraction $\mathcal{R}_t$ by $\mathcal{I}_t$ changes the final output distribution of Phases A and B by TV distance at most $Q_{\mathrm{raw}}\varepsilon_{\mathrm{Kit}} < 2^{-80} < 0.001$. Adding ideal Phase A ($< 2^{-19}$), ideal Phase B ($< 2^{-19}$), and Phase C ($< 0.001$) gives total failure probability $< 0.003$, so CHUNKLOW-LOG64-LEAFMIX recovers the entire $s$ with unconditional probability $> 0.99 > 3/4 > 2/3$ under every allowed provider.

### 5.2 Joint Branchwise Resource Bounds

Every bound holds deterministically on every execution branch for $n \ge 2^{512}$, and with enlarged absolute constants for $n < 2^{512}$:

1. **Acquired raw source copies $Q(N, s) = O(n^{131/128}(\log_2 n)^4)$:** Proved in §5.1.
2. **Peak quantum workspace $S_Q(N, s) = O(n)$:** Depth-first tree stack holds at most $(D+3)(m + D + r_{\mathrm{thr}} + 10) \le n + 2m + O(\log^2 n) < 1.3 n$ qubits. Each call to `LEAFMIX` allocates a reused $B$-qubit buffer ($B < 2^{15} n = O(n)$) plus $O(n)$ arithmetic/Kitaev qubits and releases it before returning $|w\rangle$. Active merge/window/QROM/QFT/verification workspace adds $O(n)$ qubits. Thus $S_Q(N, s) = O(n)$ qubits.
3. **Peak classical workspace $S_C(N, s) = O(n^{65/64}(\log_2 n)^2 2^{64 n / \log_2 n})$:** Depth-first stack of depth $\le D + 3$, each level holding at most two lists of size $\le L_{\max} = 2^{D + r_{\mathrm{thr}} + 8} 2^m = O(n^{1/64}(\log_2 n) 2^{64 n / \log_2 n})$ with $O(n)$-bit labels, plus reused `LEAFMIX` FWHT array $f[0..2^m-1]$ of signed $2n$-bit integers ($O(n 2^m)$ bits), raw buffer $\tilde{k}[1..B]$ ($O(n^2)$ bits), and $\mathrm{poly}(\log n)$ bits for Solovay–Kitaev words:
   $$
   S_C(N, s) = O\big((D+3) \cdot n \cdot L_{\max}\big) = O\!\left(n^{65/64}(\log_2 n)^2 2^{64 n / \log_2 n}\right).
   $$
4. **Total charged sequential work $T(N, s) = O(n^{387/128} (\log_2 n)^3 2^{64 n / \log_2 n})$:** Address fee is $\lceil \log_2(M + 2) \rceil = O(n/\log_2 n) \le O(n)$. Precompiling $k_{\max} = O(\log n)$ Solovay–Kitaev words takes $O(n^2)$ work.
   - Total trees across Phases A and B: $O((D+2) R_{\mathrm{rep}}(1 + K_{\mathrm{test}})) = O(n^{1/128}(\log_2 n)^4)$.
   - Within a single tree (depth $\le D + 2$, at most $2^{D+2} = O(n^{1/64})$ leaves and internal nodes):
     - Leaves (`LEAFMIX`, Theorem M.4(3)): $O(n^{1/64} \cdot (n^3 / \log_2 n) 2^m) = O((n^{193/64}/\log_2 n) 2^m)$ work.
     - Internal merge nodes: $O(n^{1/64} \cdot L_{\max} \cdot n^2) = O(n^{1/64} \cdot n^{1/64}(\log_2 n) 2^m \cdot n^2) = O(n^{65/32}(\log_2 n) 2^m) = o((n^{193/64}/\log_2 n) 2^m)$ work.
     - Root windowing + QFT/verification: $O(n^3 (\log_2 n) 2^m) = o((n^{193/64}/\log_2 n) 2^m)$ work (since $|\mathcal{B}_Y| \le 16 \cdot 2^{r_{\mathrm{thr}}} 2^m = O((\log_2 n) 2^m)$).
   - Multiplying $O(n^{1/128}(\log_2 n)^4)$ trees by $O((n^{193/64}/\log_2 n) 2^m)$ work per tree and adding Phase C ($O(n^2)$) gives
     $$
     T(N, s) = O\!\left(n^{387/128}(\log_2 n)^3 2^{64 n / \log_2 n}\right).
     $$

### 5.3 Growth Indices and Fractional Error Tolerance

Using $g(B) = \limsup_{n \to \infty} \frac{\log_2 \log_2 \max\{4, B(n)\}}{\log_2 n}$:
- For $B_T(n) = n^{387/128}(\log_2 n)^3 2^{64 n / \log_2 n}$ and $B_C(n) = n^{65/64}(\log_2 n)^2 2^{64 n / \log_2 n}$: $\log_2 B(n) = \frac{64 n}{\log_2 n} + O(\log_2 n)$, so $\log_2\log_2 B(n) = \log_2 n - \log_2\log_2 n + 6 + o(1)$, giving $g(B_T) = g(B_C) = 1$.
- For $B_Q(n) = n$ and $B_{\mathrm{samples}}(n) = n^{131/128}(\log_2 n)^4$: $\log_2 B(n) = \Theta(\log_2 n)$, giving $g(B_Q) = g(B_{\mathrm{samples}}) = 0$.

All four bounds and the unconditional full-secret recovery probability $> 3/4$ hold jointly for fractional malformed-sample tolerance $\epsilon(n) = 1$ (every $n \ge 1$) under the Adaptive Spectral Channel Model specified in `leafmix.md` §M.1 and `submission.json`.
