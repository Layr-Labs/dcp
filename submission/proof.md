# CHUNKLOW-LOG2: Chebyshev-Windowed $1.5D$ Chunked Low-Bit-Zeroing Collimation Achieving $O(n^{7/2} 2^{2n/\log_2 n})$ Time, $O(n)$ Qubits, and Sub-Quadratic $O(n^{7/4}(\log_2 n)^3)$ Samples

## 0. Overview and Main Theorem

We present a single uniform, self-contained quantum algorithm **CHUNKLOW-LOG2** solving the Dihedral Coset Problem (DCP) over every cyclic group $\mathbb{Z}/N\mathbb{Z}$ ($N \ge 2$, $n = \lceil \log_2 N \rceil$, $L = \log_2 n$) in the challenge model `dcp-uniform-clifford-t-bit-operations-v1`. Using exact-remainder single-small-leaf trees and Chebyshev root-label windowing (`trees.md` Lemmas 3.1–3.6) at logarithmic depth $D = \lfloor \lfloor \log_2 n \rfloor / 2 \rfloor$, CHUNKLOW-LOG2 achieves time $O(n^{7/2} 2^{2n/\log_2 n})$ and linear quantum space $S_Q = O(n)$ with strictly sub-quadratic sample complexity $Q = O(n^{7/4}(\log_2 n)^3) = o(n^2)$.

**Main Theorem.** *For every integer $N \ge 2$ and every secret $s \in \mathbb{Z}/N\mathbb{Z}$ (with $n = \lceil \log_2 N \rceil$ and $L = \log_2 n$), the single algorithm **CHUNKLOW-LOG2** (threshold $n_0 = 2^{20}$, bit-length $\ell_n = \lfloor \log_2 n \rfloor$, tree depth $D = \lfloor \ell_n / 2 \rfloor$, block parameter $m = \lfloor n / (D+1) \rfloor$, remainder $r = n - (D+1)m$) recovers the entire secret $s$ with unconditional probability $> 3/4$ (in particular $\ge 2/3$) from independent ideal coset copies $\rho_s$. On every execution branch (including all aborts, retries, resets, and discarded copies), the same algorithm and configuration jointly satisfy:*
- *Total charged sequential work:* $T(N, s) = O(n^{7/2} 2^{2n / \log_2 n})$ bit operations (exact growth index $g(B_T) = 1$);
- *Peak allocated classical workspace:* $S_C(N, s) = O(n^{3/2} (\log_2 n) 2^{2n / \log_2 n})$ bits (exact growth index $g(B_C) = 1$);
- *Peak allocated quantum workspace:* $S_Q(N, s) = O(n)$ qubits (exact growth index $g(B_Q) = 0$);
- *Total acquired source copies:* $Q(N, s) = O(n^{7/4} (\log_2 n)^3)$ copies (exact growth index $g(B_{\mathrm{samples}}) = 0$);
- *Fractional malformed-sample tolerance:* $\epsilon(n) = 0$ under the clean-input model (independent ideal copies).

*All hidden constants are absolute (independent of $N$ and $s$).*

**Key parameter inequalities for $n \ge n_0 = 2^{20}$.** Let $\ell_n = \lfloor \log_2 n \rfloor \ge 20$ ($2^{\ell_n} \le n < 2^{\ell_n+1}$), $D = \lfloor \ell_n / 2 \rfloor \ge 10$, $h_D = \lceil (D+1)/2 \rceil \le D/2 + 1$, $r_{\mathrm{thr}} = \max(6, \lceil \log_2(D+4) \rceil)$, $m = \lfloor n / (D+1) \rfloor$, and $r = n - (D+1)m \in \{0, \dots, D\}$. Since $2(D+1) \ge \ell_n + 1 > \log_2 n$:

$$
\frac{\log_2 n}{2} < D + 1 \le \frac{\log_2 n}{2} + 1 \le \frac{3}{5}\log_2 n, \qquad D \le \frac{\log_2 n}{2}, \qquad 2^D \le n^{1/2}, \qquad 2^{h_D} \le 2 n^{1/4}, \qquad \frac{5n}{3\log_2 n} \le m < \frac{2n}{\log_2 n}.
$$

In particular, $m \ge 87{,}000 > 8000\,D$, $2^{r_{\mathrm{thr}}} = O(\log_2 n)$, $(D+1)m \le n \le (D+1)m + D$, and $2^m < 2^{2n / \log_2 n}$.

Primitive subroutines (§2.1–§2.4) are proved in `primitives.md`; collimation trees, windowed exponential sums, and Lemmas 3.1–3.6 (§3) are proved in `trees.md`.

---

## 1. Finite Branch ($n < 2^{20}$)

For every $N \ge 2$ with $n = \lceil \log_2 N \rceil < n_0 = 2^{20}$ (a fixed finite set of moduli), CHUNKLOW-LOG2 runs exact brute-force shift testing: set $r_{\mathrm{fin}} = \lceil \log_2(4N) \rceil \le n + 2$; for each $v \in \{0, \dots, N-1\}$, acquire $r_{\mathrm{fin}}$ fresh independent copies of $\rho_s$, apply controlled-$f_v$ (§2.1), apply $H$ to the first qubit, measure it, and reset all qubits; output the first $v$ yielding $r_{\mathrm{fin}}$ zeros (or $0$ if none passes). The true $s$ passes with probability $1$, and each wrong $v \neq s$ passes with probability $2^{-r_{\mathrm{fin}}} \le 1/(4N)$, so union-bound failure probability is $< 1/4$ and unconditional success probability is $> 3/4$. All four worst-case resources are bounded by absolute constants on $n < 2^{20}$ and absorbed into the $O(\cdot)$ constants of the Main Theorem.

*(Section 2 is provided in `primitives.md` and Section 3 in `trees.md`.)*

---

## 4. Full Algorithm CHUNKLOW-LOG2 for $n \ge 2^{20}$

Given $N \ge 2$ with $n = \lceil \log_2 N \rceil \ge 2^{20}$, compute $\ell_n, D, h_D, r_{\mathrm{thr}}, m, r$ as in §0 and factor $N = 2^a N_{\mathrm{odd}}$ ($N_{\mathrm{odd}}$ odd, $a \ge 0$). Set the Case-2 zeroing bit count

$$
B_{\mathrm{zero}} = \begin{cases} D m & \text{if } r \le r_{\mathrm{thr}} \text{ (Case 2a)}, \\ D m + r = n - m & \text{if } r > r_{\mathrm{thr}} \text{ (Case 2b)}. \end{cases}
$$

Precompile once the $k_{\max} = \lceil \log_2(n + 200) \rceil + h_D + r_{\mathrm{thr}} + 45$ single-qubit Clifford+T phase words $W_r$ (§2.4, compilation error $< 2^{-(h_D + r_{\mathrm{thr}} + 40)}$ per Lemma 2.2). Execute Phases A, B, and C below.

### Phase A: Recovering $s_2 = s \bmod N_{\mathrm{odd}}$

Phase A splits on whether $a \le B_{\mathrm{zero}}$ (Case 2) or $a > B_{\mathrm{zero}}$ (Case 1).

#### Case 2: $a \le B_{\mathrm{zero}}$

Since $B_{\mathrm{zero}} \le n - m$ and $2^a N_{\mathrm{odd}} = N > 2^{n-1}$, we have $N_{\mathrm{odd}} > 2^{n - 1 - B_{\mathrm{zero}}} \ge 2^{m - 1} \ge 2^{86999}$. Set $b = m - 18$ and chunk count $R_{\mathrm{chunks}} = \lceil n / b \rceil$. Because $n \le (D+1)m + D$ and $m > 8000\, D$, $n/b \le (D+1) + (19D + 18)/(m - 18) < D + 2$, so $R_{\mathrm{chunks}} \le D + 2$.

Define a **Case-2 windowed root-state trial** for chunk $r_{\mathrm{ch}}$ (with running shift $\hat{s}_2$ and CRT multiplier $M_{\mathrm{mult}}$ below):
- **Tree specification (integer mode, $M_{\mathrm{mod}} = N$):**
  - *Subcase 2a ($r \le r_{\mathrm{thr}}$, $B_{\mathrm{zero}} = Dm$):* Depth $D_{\mathrm{tree}} = D$ ($N_{\mathrm{leaves}} = 2^D$), all leaves with $m_i = m, d_i = 4$ ($L_i = 2^m - 4$), bucket widths $b_1 = \dots = b_D = m$. Here $\eta = 2^{Dm}/N$ satisfies $2^{-m - r_{\mathrm{thr}}} \le \eta < 2^{-m + 1}$ (since $N > 2^{n-1} \ge 2^{(D+1)m - 1}$ and $N \le 2^n = 2^{(D+1)m + r}$), so $U_{\mathrm{root}} \le 2^m - 1$ (Lemma 3.3(2)), $L_{\mathrm{target}} = 2^m$, and $K_{\mathrm{root}}(w) = 2^{Dm}\gamma[w] + C_{\mathrm{root}}$.
  - *Subcase 2b ($r > r_{\mathrm{thr}}$, $B_{\mathrm{zero}} = n - m$):* Depth $D_{\mathrm{tree}} = D + 1$ ($N_{\mathrm{leaves}} = 2^{D+1}$), with leaves $1, \dots, 2^{D+1}-1$ having $m_i = m, d_i = 4$ ($L_i = 2^m - 4$), the single rightmost leaf $2^{D+1}$ having $m_{\mathrm{last}} = r, d_{\mathrm{last}} = 1$ ($L_{\mathrm{last}} = 2^r - 1$), and bucket widths $b_1 = \dots = b_D = m$, $b_{D+1} = r$. Here $\eta = 2^{n-m}/N \in [2^{-m}, 2^{-m + 1})$, $L_{\mathrm{target}} = (2^m)^{2^{D+1}-1} 2^r / ((2^m)^{2^{D+1}-2} 2^r) = 2^m$ exactly, and $K_{\mathrm{root}}(w) = 2^{n-m}\gamma[w] + C_{\mathrm{root}}$. Evaluating Lemma 3.3 bottom-up: every standard leaf has $U_i = 1 + (2^m - 5)(1+\eta) < 2^m - 1$, so every standard subtree at level $t \le D$ has $U_{\mathrm{std},t} \le 2^m - 1$. The rightmost leaf has $U^*_0 = 1 + (2^r - 2)(1+\eta) < 2^r$ (since $r \le D \ll m$), and along the rightmost path ($t = 1, \dots, D$), $U^*_t = 1 + 2^{-m}(U_{\mathrm{std},t-1} U^*_{t-1} - 1) < U^*_{t-1} + 1$, giving $U^*_D < 2^r + D < 2 \cdot 2^r$ (since $2^r > 2^{r_{\mathrm{thr}}} \ge D + 4$). At the root ($t = D+1$, $b_{D+1} = r$), $U_{\mathrm{root}} = 1 + 2^{-r}(U_{\mathrm{std},D} U^*_D - 1) < 1 + 2^{-r}(2^m - 1)(2\cdot 2^r) < 2 \cdot 2^m$.
- **Leaf interface:** Every raw DCP copy is shifted by $-\hat{s}_2 \bmod N$ (§2.1), its label $\tilde{k}$ is extracted (§2.2), and it is transformed to $\ell = (M_{\mathrm{mult}}^{-1} \cdot \tilde{k}) \bmod N$.
- **Chebyshev root windowing:** If the tree aborts or $|\mathcal{B}_Y| \notin [\frac{1}{8} 2^m, 32 \cdot 2^m]$, return `ABORT`. Otherwise let $L = |\mathcal{B}_Y|$, $\mu_{\mathrm{root}} = N_{\mathrm{leaves}}(N-1)/2$, $W_{\mathrm{root}} = 8 \cdot 2^{h_D} N$, and classically compute $\mathcal{B}_{\mathrm{win}} = \{w \in \{0, \dots, L-1\} : 2|K_{\mathrm{root}}(w) - \mu_{\mathrm{root}}| \le 2 W_{\mathrm{root}}\}$ (exact integer test). Let $L_{\mathrm{win}} = |\mathcal{B}_{\mathrm{win}}|$. If $L_{\mathrm{win}} < \frac{1}{16} 2^m$, return `ABORT` (resetting all qubits). Otherwise load the $1$-bit indicator $\mathrm{inw}[w] = \mathbf{1}[w \in \mathcal{B}_{\mathrm{win}}]$ into a $1$-qubit ancilla via a size-$L$ contiguous QROM (§2.3) and measure it (resetting the ancilla). If the outcome is $0$, return `ABORT` (resetting all qubits). If the outcome is $1$, compress $|w\rangle$ contiguously to $\{0, \dots, L_{\mathrm{win}} - 1\}$ using two size-$L$ contiguous QROMs, compute $\gamma_{\min} = \min_{w \in \mathcal{B}_{\mathrm{win}}} \gamma[w]$, and output the compressed state $|\psi_{\mathrm{win}}\rangle$ with shifted integer labels $\tilde{\gamma}[w'] = \gamma[\mathrm{oldidx}[w']] - \gamma_{\min}$ ($0 \le w' < L_{\mathrm{win}}$).
- **Uniform shifted label range:** In both Subcases 2a and 2b, subtracting $\gamma_{\min}$ factors out a global phase $e^{2\pi i \gamma_{\min} u / N_{\mathrm{odd}}}$, and every surviving $w' \in \{0, \dots, L_{\mathrm{win}}-1\}$ satisfies

$$
0 \le \tilde{\gamma}[w'] \le \frac{2 W_{\mathrm{root}}}{2^{B_{\mathrm{zero}}}} = \frac{16 \cdot 2^{h_D} N}{2^{B_{\mathrm{zero}}}} \le \begin{cases} 16 \cdot 2^{h_D} \cdot 2^{m + r_{\mathrm{thr}}} & \text{(Subcase 2a)} \\ 16 \cdot 2^{h_D} \cdot 2^m & \text{(Subcase 2b)} \end{cases} < 2^{m + h_D + r_{\mathrm{thr}} + 5} =: M_2.
$$

Set $M_{\mathrm{qft}} = 4 M_2 = 2^p$ where $p = m + h_D + r_{\mathrm{thr}} + 7 < n$.

Initialize $\hat{s}_2 = 0$. For chunk $r_{\mathrm{ch}} = 1, 2, \dots, R_{\mathrm{chunks}}$:
- **Stopping check:** If $r_{\mathrm{ch}} \ge 2$ and $N_{\mathrm{odd}} < 4 \cdot 2^{(r_{\mathrm{ch}}-1)b}$, stop the loop.
- **CRT multiplier:** Set $e = B_{\mathrm{zero}} - a \ge 0$. Compute $c \equiv 2^{(r_{\mathrm{ch}}-1)b} \cdot (2^e)^{-1} \pmod{N_{\mathrm{odd}}}$ and by CRT compute the unique $M_{\mathrm{mult}} \in (\mathbb{Z}/N\mathbb{Z})^\times$ with $M_{\mathrm{mult}} \equiv 1 \pmod{2^a}$ and $M_{\mathrm{mult}} \equiv c \pmod{N_{\mathrm{odd}}}$. For every surviving $w'$ at the root, the non-constant phase is $\tilde{\gamma}[w'] \cdot u_{r_{\mathrm{ch}}} / N_{\mathrm{odd}} \pmod 1$ where $u_{r_{\mathrm{ch}}} = (2^{(r_{\mathrm{ch}}-1)b} s_2^{(r_{\mathrm{ch}})}) \bmod N_{\mathrm{odd}}$ and $s_2^{(r_{\mathrm{ch}})} = (s_2 - \hat{s}_2) \bmod N_{\mathrm{odd}}$.
- **Streaming candidate search and verification:** Set $R_{\mathrm{rep}} = 2^{h_D + r_{\mathrm{thr}} + 23}(\ell_n + 1)$ and $K_{\mathrm{test}} = 1300 \big(h_D + r_{\mathrm{thr}} + 2(\ell_n + 1) + 35\big)$. Repeat for $i = 1, \dots, R_{\mathrm{rep}}$:
  1. Run one Case-2 windowed trial; if `ABORT`, skip to $i + 1$. Otherwise map $|w'\rangle|0^p\rangle|0^{q_{\mathrm{reg}}}\rangle \mapsto |0^{q_{\mathrm{reg}}}\rangle|\tilde{\gamma}[w']\rangle|r_{w'}\rangle$ (padding $\tilde{\gamma}[w'] < M_2$ with two leading zero qubits to $p$ qubits, via contiguous QROM + sparse-key trie QROM per §2.3), run $\widetilde{\mathrm{QFT}}_{4M_2}^\dagger$ (§2.4), and record outcome $j_i \in \{0, \dots, 4M_2 - 1\}$.
  2. Immediately test $\hat{\theta}_i = j_i / (4M_2)$ using $K_{\mathrm{test}}$ fresh independent Case-2 windowed trials: output `REJECT` on `ABORT`, else run the compiled $H^{\otimes q}$ verification circuit (§2.4) on $|\psi_{\mathrm{win}}\rangle$ with labels $\tilde{\gamma}[w']$ for $\hat{\theta}_i$.
  3. If at least $\frac{3}{100} K_{\mathrm{test}} = 39\big(h_D + r_{\mathrm{thr}} + 2(\ell_n + 1) + 35\big)$ accept, record $\hat{\theta} = \hat{\theta}_i$ and break. (Default $\hat{\theta} = 0$ if none accepts.)
- **Update $\hat{s}_2$:**
  - If $r_{\mathrm{ch}} = 1$: set $\hat{s}_2 \leftarrow \lfloor (\hat{\theta} - 2^{-(m-14)}) N_{\mathrm{odd}} \rfloor \bmod N_{\mathrm{odd}}$.
  - If $r_{\mathrm{ch}} \ge 2$: if $\hat{\theta} \ge 3/4$, set $\hat{u}_{\mathrm{lo}} = 0$; else set $\hat{u}_{\mathrm{lo}} = \max(0, \lfloor (\hat{\theta} - 2^{-(m-14)}) N_{\mathrm{odd}} \rfloor)$. Set $\Delta_s = \lfloor \hat{u}_{\mathrm{lo}} / 2^{(r_{\mathrm{ch}}-1)b} \rfloor$ and update $\hat{s}_2 \leftarrow (\hat{s}_2 + \Delta_s) \bmod N_{\mathrm{odd}}$.

After the loop ends, output $\mathcal{C}_2 = \{(\hat{s}_2 + \nu) \bmod N_{\mathrm{odd}} : \nu \in \{0, 1, 2, 3\}\}$.

**Proof of Case 2 correctness (assuming all Kitaev extractions succeed).**
- *Good-trial probability:* Bound the six bad events on the un-windowed root:
  1. $|\mathcal{B}_Y| \le \frac{1}{8} 2^m$: by Lemma 3.4, $\le \frac{1}{8}(1 - 4\cdot 2^{-m})^{-2^{D+1}} (1 - 2^{-r_{\mathrm{thr}}})^{-1} < \frac{1}{8} \cdot 1.001 \cdot \frac{64}{63} < 1/7 < 0.143$.
  2. $|\mathcal{B}_Y| > 32 \cdot 2^m$: since $U_{\mathrm{root}} < 2 \cdot 2^m$, Lemma 3.3(1) and Markov give $< 2/32 = 0.0625$.
  3. Any internal node exceeds $L_{\max} = 2^{D+8} 2^m$: at most $2^{D+1} - 1$ internal nodes, each with $\mathbb{E}[|\mathcal{B}_v|] < 2\cdot 2^m$, giving union bound $< 2^{D+1} \cdot 2 / 2^{D+8} = 1/64 < 0.016$.
  4. $C_0 / |\mathcal{B}_Y| > 32$: by Lemma 3.3(3), $\mathbb{E}[C_0/|\mathcal{B}_Y|] \le \eta(U_{\mathrm{root}} - 1) < 2\cdot 2^{-m} \cdot 2\cdot 2^m = 4$, so Markov gives $< 4/32 = 0.125$.
  5. Leaf-drop abort: at most $2^{D+1} \cdot 4\cdot 2^{-m} + 2^{-r_{\mathrm{thr}}} < 2^{-80000} + 1/64 < 0.016$ (since $2^r > 2^{r_{\mathrm{thr}}} \ge 64$ in Subcase 2b, and no small leaf exists in Subcase 2a).
  6. Chebyshev outlier fraction $|\mathcal{B}_Y \setminus \mathcal{B}_{\mathrm{win}}| / |\mathcal{B}_Y| > 1/2$: by Lemma 3.5 and Markov, $\le 2/768 < 0.003$.

  Summing all six bounds gives $< 0.366 < 0.37$, so the root is *good* with probability $> 0.63$. Conditioned on a good root, $L_{\mathrm{win}} \ge \frac{1}{2}|\mathcal{B}_Y| \ge \frac{1}{16} 2^m$, so the window-indicator measurement outputs $1$ with probability $L_{\mathrm{win}}/|\mathcal{B}_Y| \ge 1/2$. Thus a Case-2 trial is *good & in-window* (no abort, $L_{\mathrm{win}} \in [\frac{1}{16}2^m, 32\cdot 2^m]$, and $C_{0,\mathrm{win}}/L_{\mathrm{win}} \le C_0 / (\frac{1}{2}|\mathcal{B}_Y|) \le 64$) with unconditional probability $> 0.63/2 > 0.31 > 1/4$.
- *QFT discovery:* Set $j^* = \lfloor 4M_2 u_{r_{\mathrm{ch}}} / N_{\mathrm{odd}} \rceil \bmod (4M_2)$, so $|2\pi \tilde{\gamma}[w'] (u_{r_{\mathrm{ch}}}/N_{\mathrm{odd}} - j^*/(4M_2))| \le \pi/4$ for all $w'$. On a good & in-window trial, $L_{\mathrm{win}} \ge 2^m/16$ and $K = \lceil 1 + C_{0,\mathrm{win}}/L_{\mathrm{win}} \rceil \le 65$, so Lemma 3.6 gives
  $$P_{\mathrm{exact}}(j^* \mid \text{good \& win}) \ge \frac{(1/2)(2^m/16)}{4 \cdot (4 \cdot 2^{m + h_D + r_{\mathrm{thr}} + 5}) \cdot 65} = \frac{1}{8320 \cdot 2^{h_D + r_{\mathrm{thr}} + 5}} > 2^{-(h_D + r_{\mathrm{thr}} + 19)}.$$
  Subtracting compilation error $2^{-(h_D + r_{\mathrm{thr}} + 40)}$ (Lemma 2.2) and multiplying by $1/4$ gives unconditional discovery probability $> 2^{-(h_D + r_{\mathrm{thr}} + 22)}$. Over $R_{\mathrm{rep}} = 2^{h_D + r_{\mathrm{thr}} + 23}(\ell_n + 1)$ trials, miss probability is $\le e^{-2(\ell_n+1)} < 1/n^2$.
- *Verification discrimination:* For $\hat{\theta} = j^*/(4M_2)$, on every good & in-window trial $P_{\mathrm{exact}}(\mathrm{accept}) \ge \frac{1}{2}\cos^2(\pi/4) = 1/4$, giving unconditional accept probability $\ge \frac{1}{4}(\frac{1}{4} - 2^{-(h_D + r_{\mathrm{thr}} + 40)}) > 0.06 > 1/20 = 0.05$. Conversely, for any wrong candidate with $\|\delta\|_{\mathbb{R}/\mathbb{Z}} \ge 2^{-(m-14)}$, by abort-monotonicity every accepted outcome ($L_{\mathrm{win}} \ge 2^m/16$) satisfies $P_{\mathrm{exact}}(\mathrm{accept}) \le \frac{16}{2^m} Z_{\mathrm{win}}(\ell, Y)$ and occurs with actual probability at most its ideal un-aborted probability $\frac{|\mathcal{B}_Y|}{L_{\mathrm{prod}}} \cdot \frac{|\mathcal{B}_{\mathrm{win}}|}{|\mathcal{B}_Y|}$. Since $\lfloor 1/\eta \rfloor = \lfloor N / 2^{B_{\mathrm{zero}}} \rfloor \ge 2^{m-1} - 1 \ge 2^{m-2}$ (in both Subcases 2a and 2b, because $B_{\mathrm{zero}} \le n - m$ and $N > 2^{n-1}$), Lemma 3.3(3) gives unconditional expected exact false-accept probability
  $$\le \frac{16}{2^m}\left(1 + \frac{2 \cdot 2^m}{2^{m-1} \cdot 2^{-(m-14)}}\right) = 16\cdot 2^{-m} + \frac{16}{4096} < 0.005.$$
  Adding compilation error $2^{-(h_D + r_{\mathrm{thr}} + 40)}$ yields unconditional false-accept probability $< 0.01 = 1/100$. Threshold $3/100 = 0.03$ has gap $\ge 1/50 = 0.02$ from both $0.05$ and $0.01$, so Hoeffding's inequality bounds the error probability over all $\le R_{\mathrm{rep}}$ candidates by $R_{\mathrm{rep}} \exp(-2 K_{\mathrm{test}}(1/50)^2) \le 2^{h_D + r_{\mathrm{thr}} + 23}(\ell_n+1) e^{-(h_D + r_{\mathrm{thr}}) - 2(\ell_n+1) - 35} < 2^{-25}/n$ per chunk.
- *Chunk invariant:* With $b = m - 18$ and $\|\delta\| < 2^{-(m-14)}$: after $r_{\mathrm{ch}} = 1$, $s_2^{(2)} \in [0, 2^{-(m-15)} N_{\mathrm{odd}} + 1) \subset [0, 2^{-(m-16)} N_{\mathrm{odd}}) = [0, \frac{1}{4} N_{\mathrm{odd}}/2^b) \subset [0, \frac{1}{2} N_{\mathrm{odd}}/2^b)$ (since $N_{\mathrm{odd}} > 2^{m-1}$). For $r_{\mathrm{ch}} \ge 2$, $0 \le s_2^{(r_{\mathrm{ch}}+1)} < 1 + \frac{2^{-(m-15)} N_{\mathrm{odd}}}{2^{(r_{\mathrm{ch}}-1)b}} = 1 + \frac{1}{8} \frac{N_{\mathrm{odd}}}{2^{r_{\mathrm{ch}} b}}$, preserving $s_2^{(r_{\mathrm{ch}}+1)} < \frac{1}{2} \frac{N_{\mathrm{odd}}}{2^{r_{\mathrm{ch}} b}}$ whenever $N_{\mathrm{odd}}/2^{r_{\mathrm{ch}} b} \ge 4$, and halting with $s_2^{(r_{\mathrm{ch}}+1)} \in \{0, 1\} \subset \{0,1,2,3\}$ as soon as $N_{\mathrm{odd}}/2^{r_{\mathrm{ch}} b} < 4$. Total Case 2 failure over $\le D + 2$ chunks is $< (D+2)(1/n^2 + 2^{-25}/n) < 2/n < 2^{-19}$.

#### Case 1: $a > B_{\mathrm{zero}}$

In Subcase 2a ($r \le r_{\mathrm{thr}}$, $B_{\mathrm{zero}} = Dm$), $N_{\mathrm{odd}} = N/2^a \le 2^n / 2^{Dm + 1} = 2^{m + r - 1} < 2^{m + r_{\mathrm{thr}}}$. In Subcase 2b ($r > r_{\mathrm{thr}}$, $B_{\mathrm{zero}} = n - m$), $N_{\mathrm{odd}} \le 2^n / 2^{n - m + 1} = 2^{m - 1} < 2^{m + r_{\mathrm{thr}}}$. Thus in both subcases, $N_{\mathrm{odd}} < 2^{m + r_{\mathrm{thr}}}$!
- If $N_{\mathrm{odd}} = 1$, output $\mathcal{C}_2 = \{0\}$ immediately.
- If $3 \le N_{\mathrm{odd}} < 2^{m + r_{\mathrm{thr}}}$: since $a > B_{\mathrm{zero}} \ge Dm$ and $a \le n \le (D+1)m + D < (D+2)m$, write $a = q_a m + r_a$ with $q_a = \lfloor a/m \rfloor \in \{D, D + 1\}$ and $r_a \in \{0, \dots, m - 1\}$. By CRT ($u_B N_{\mathrm{odd}} + v_B 2^a = 1$), each extracted label $\tilde{k}$ (§2.2) decomposes into independent uniform $(k_1, k_2) \in \mathbb{Z}/2^a\mathbb{Z} \times \mathbb{Z}/N_{\mathrm{odd}}\mathbb{Z}$.

  Execute the uniform-leaf **Case-1 root-state trial** (carrying $k_2$ sums mod $N_{\mathrm{odd}}$ classically alongside $k_1$):
  - *Subcase $r_a = 0$:* Run one depth-$q_a$ power-of-two tree $T_A$ on $k_1 \in \mathbb{Z}/2^a\mathbb{Z}$ ($m_i = m, d_i = 1, b_t = m$). Return `ABORT` if $T_A$ aborts or $|\mathcal{B}_A| \notin [\frac{1}{8}2^m, 16\cdot 2^m]$, else return $|\psi_{\mathrm{root}}\rangle$.
  - *Subcase $1 \le r_a \le m - 1$:* Run two independent depth-$q_a$ power-of-two trees $T_A, T_B$ ($m_i = m, d_i = 1, b_t = m$). Abort if either aborts or $|\mathcal{B}_A|, |\mathcal{B}_B| \notin [\frac{1}{8}2^m, 16\cdot 2^m]$. Slice $T_B$ into $B_{\mathrm{slice}} = \lfloor L_B / 2^{r_a} \rfloor$ equal-size contiguous blocks (if $L_B \ge 2^{r_a}$; else keep $T'_B = T_B$), yielding $L'_B \in [\frac{1}{4} 2^{r_a}, 2\cdot 2^{r_a}]$ deterministically via one size-$L_B$ contiguous QROM and block-index measurement. Merge $(T_A, T'_B)$ on $y_{\mathrm{top}} = (\gamma_{1,A}[u] + \gamma_{1,B}[v]) \bmod 2^{r_a}$ (hard cap $L_{\max} = 2^{D+8} 2^m$), zeroing all $a$ bits of $k_1$; return `ABORT` if aborted or $|\mathcal{B}_{\mathrm{root}}| \notin [\frac{1}{256}2^m, 512\cdot 2^m]$.

  Set $M_1 = 2^{\lceil \log_2 N_{\mathrm{odd}} \rceil} \le 2^{m + r_{\mathrm{thr}}}$, $M_{\mathrm{qft}} = 4 M_1 = 2^{p_1}$ ($p_1 \le m + r_{\mathrm{thr}} + 2 < n$), $R_{c1} = 2^{r_{\mathrm{thr}} + 21}(\ell_n + 1)$, and $K_{c1} = 1300\big(r_{\mathrm{thr}} + 2(\ell_n + 1) + 35\big)$. For $i = 1, \dots, R_{c1}$: run one Case-1 trial; if un-aborted, run $\widetilde{\mathrm{QFT}}_{4M_1}^\dagger$ on $|\gamma_2[w]\rangle|r_w\rangle$, round $\hat{s}_{2,i} = \lfloor N_{\mathrm{odd}} j_i / (4M_1) + 1/2 \rfloor \bmod N_{\mathrm{odd}}$, and test $\hat{s}_{2,i}$ with $K_{c1}$ fresh Case-1 trials using $H^{\otimes q}$ verification for $\hat{\theta} = \hat{s}_{2,i}/N_{\mathrm{odd}}$. If at least $\frac{3}{100} K_{c1} = 39(r_{\mathrm{thr}} + 2(\ell_n+1) + 35)$ accept, set $\mathcal{C}_2 = \{\hat{s}_{2,i}\}$ and break. (Default $\mathcal{C}_2 = \{0\}$ if none accepts.)

  *Correctness of Case 1 (assuming all Kitaev extractions succeed):* For $r_a = 0$, $T_A$ alone succeeds with $|\mathcal{B}_A| \in [\frac{1}{8}2^m, 16\cdot 2^m]$ with probability $> 1 - (\frac{1}{7} + \frac{1}{16} + \frac{1}{32} + 2^{-80000}) > 0.76$ (internal cap-abort prob $< (2^{D+1}-1)2^{-D-8} < 1/128 < 1/32$), and $C_{0,k_2}/L \le 8L/N_{\mathrm{odd}}$ holds with conditional probability $\ge 7/8$, so good-trial probability is $> 0.63 > 1/8$. For $1 \le r_a \le m - 1$, bound the six bad events:
  1. $T_A$ aborts or $|\mathcal{B}_A| \notin [\frac{1}{8}2^m, 16\cdot 2^m]$: by Lemmas 3.3(1)–(2), 3.4, and Markov, probability $\le \frac{1}{7} + \frac{1}{16} + \frac{1}{32} + 2^{-80000} < 0.237$.
  2. $T_B$ aborts or $|\mathcal{B}_B| \notin [\frac{1}{8}2^m, 16\cdot 2^m]$: identical bound $< 0.237$.
  3. Let $C_{0,B'}$ be the $k_1$-collision count inside the sliced block $T'_B$. Under the slice measurement $P(z \mid T_B) = L'_B(z)/L_B$, $\mathbb{E}_{z \mid T_B}[C_{0,B'(z)}/L'_B(z)] = L_B^{-1}\sum_z C_{0,B'(z)} \le C_{0,B}/L_B$ since blocks are disjoint. By abort-monotonicity on $T_B$ and Lemma 3.3(4), $\mathbb{E}[(C_{0,B'}/L'_B)\mathbf{1}[T_B\text{ un-aborted}]] \le (U_{q_a}-1)/2^{r_a} < 2^m/2^{r_a} < 2^m$, so Markov gives $\Pr[T_B\text{ un-aborted and } C_{0,B'}/L'_B > 16\cdot 2^m] < 1/16 = 0.0625$.
  4. Conditioned on good un-aborted $(T_A, T'_B)$, $L_A \ge \frac{1}{8}2^m$ and $L'_B \ge \frac{1}{4}2^{r_a}$ give $L_A L'_B / 2^{r_a} \ge \frac{1}{32}2^m$, so $\Pr_{y_{\mathrm{top}} \mid T_A, T'_B}[N_{y_{\mathrm{top}}} \le \frac{1}{256}2^m] \le \frac{2^{r_a}\cdot \frac{1}{256}2^m}{L_A L'_B} \le 1/8 = 0.125$.
  5. Fix any un-aborted $T'_B$ with $L'_B \le 2\cdot 2^{r_a}$ and $C_{0,B'}/L'_B \le 16\cdot 2^m$. Over independent $(k_{1,A}, Y_A, y_{\mathrm{top}})$, each un-aborted $(Y_A, y_{\mathrm{top}})$ has probability at most its ideal probability $N_{y_{\mathrm{top}}} / (L_0^{2^{q_a}} L'_B)$. Expanding $\mathbb{E}^{\mathrm{ideal}}[N_{y_{\mathrm{top}}} \mid T'_B]$ over $(x_A, x'_A)$ and $(v, v') \in (\mathcal{B}'_B)^2$, the diagonal $x_A = x'_A$ contributes $1 + C_{0,B'}/L'_B \le 1 + 16\cdot 2^m$, and by Lemma 3.2(3) every off-diagonal $x_A \neq x'_A$ gives exact factor $2^{-r_a}\Pr[Y_A(x_A)=Y_A(x'_A)]$, summing to $(L'_B/2^{r_a})(U_{q_a}-1) < 2\cdot 2^m$. Thus $\mathbb{E}[N_{y_{\mathrm{top}}}\mathbf{1}[T_A\text{ un-aborted}] \mid T'_B] < 19\cdot 2^m$, so Markov gives $\Pr[T_A\text{ un-aborted and } N_{y_{\mathrm{top}}} > 512\cdot 2^m \mid T'_B] < 19/512 < 0.038$.
  6. Because all $k_2$ labels across $T_A, T_B$ are independent of all $k_1$ labels, residues, and aborts, conditioned on any un-aborted $\mathcal{B}_{\mathrm{root}}$ of size $L$, any two distinct tuples in $\mathcal{B}_{\mathrm{root}}$ have $\gamma_2(x_A, x_B) - \gamma_2(x'_A, x'_B)$ exact uniform on $\mathbb{Z}/N_{\mathrm{odd}}\mathbb{Z}$, so $\mathbb{E}_{k_2}[C_{0,k_2}/L \mid \mathcal{B}_{\mathrm{root}}] = (L-1)/N_{\mathrm{odd}} < L/N_{\mathrm{odd}}$, giving $\Pr[C_{0,k_2}/L > 8L/N_{\mathrm{odd}} \mid \mathcal{B}_{\mathrm{root}}] < 1/8 = 0.125$.

  Summing all six bounds gives $0.237 + 0.237 + 0.0625 + 0.125 + 0.038 + 0.125 < 0.825$, so a Case-1 trial is *good* (no abort, $L \in [\frac{1}{256}2^m, 512\cdot 2^m]$, $C_{0,k_2}/L \le 8 L / N_{\mathrm{odd}}$) with probability $> 0.17 > 1/8$. Because $N_{\mathrm{odd}} < 2^{m + r_{\mathrm{thr}}}$ and $L \ge 2^{m-8}$, we have $N_{\mathrm{odd}}/L < 2^{r_{\mathrm{thr}} + 8}$ uniformly! Lemma 3.6 with $j^* = \lfloor 4M_1 s_2 / N_{\mathrm{odd}} \rceil$ gives $P_{\mathrm{exact}}(j^* \mid \mathrm{good}) \ge \frac{1}{64(2 N_{\mathrm{odd}}/L + 8)} > \frac{1}{64(2^{r_{\mathrm{thr}}+9} + 8)} > 2^{-(r_{\mathrm{thr}} + 16)}$ (since $r_{\mathrm{thr}} \ge 6 \implies 8 < 2^{r_{\mathrm{thr}}}$). Unconditionally each trial outputs $s_2$ with probability $> \frac{1}{8}(2^{-(r_{\mathrm{thr}}+16)} - 2^{-(h_D + r_{\mathrm{thr}} + 40)}) > 2^{-(r_{\mathrm{thr}} + 20)}$, so $R_{c1}$ trials miss $s_2$ with probability $\le e^{-2(\ell_n+1)} < 1/n^2$. In verification, $\hat{s}_2 = s_2$ accepts with prob $> 0.05$ and $\hat{s}_2 \neq s_2$ accepts with prob $\le 256\cdot 2^{-m} + 2^{-(h_D + r_{\mathrm{thr}} + 40)} < 0.01$; threshold $0.03$ (gap $\ge 1/50$) gives Hoeffding error $\le R_{c1} e^{-r_{\mathrm{thr}} - 2(\ell_n+1) - 35} < 2^{-25}/n$. Total Case 1 failure is $< 2^{-19}$.

### Phase B: Recovering $t \in \mathbb{Z}/2^a\mathbb{Z}$ for Each Candidate in $\mathcal{C}_2$

If $a = 0$, set $\mathcal{C}_{\mathrm{full}} = \mathcal{C}_2$. Otherwise ($a \ge 1$), for each $c \in \mathcal{C}_2$ ($\le 4$ candidates), initialize $a_{\mathrm{rem}} = a$, $\hat{s}_{\mathrm{run}} = c$, $R_{s1} = 1200(\ell_n + 1)$, $K_{s1} = 104(\ell_n + 1) + 1520$. While $a_{\mathrm{rem}} > 0$: set $q_2 = \lfloor (a_{\mathrm{rem}} - 1)/m \rfloor \in \{0, \dots, D+1\}$, $c_1 = a_{\mathrm{rem}} - q_2 m \in \{1, \dots, m\}$, run depth-$q_2$ power-of-two trees ($M_{\mathrm{mod}} = 2^{a_{\mathrm{rem}}}$, $m_i = m, d_i = 1, b_t = m$, each copy shifted by $-\hat{s}_{\mathrm{run}} \bmod N$ (§2.1), extracted (§2.2), with $\ell = \tilde{k} \bmod 2^{a_{\mathrm{rem}}}$), search $R_{s1}$ trials via $\widetilde{\mathrm{QFT}}_{2^{c_1}}^\dagger$ on $|\gamma[w]\rangle|r_w\rangle$, verify each candidate $\hat{t}_i$ with $K_{s1}$ fresh trees using $H^{\otimes q}$ verification for $\hat{\theta} = \hat{t}_i / 2^{c_1}$ (accepting if at least $K_{s1}/8 = 13(\ell_n+1) + 190$ accept; default $0$), and update $\hat{s}_{\mathrm{run}} \leftarrow (\hat{s}_{\mathrm{run}} + N_{\mathrm{odd}} 2^{a - a_{\mathrm{rem}}} \hat{t}_{\mathrm{lo}}) \bmod N$, $a_{\mathrm{rem}} \leftarrow q_2 m$. Record $\tilde{s}_c = \hat{s}_{\mathrm{run}}$ in $\mathcal{C}_{\mathrm{full}}$.

*Correctness of Phase B (for $c = s_2$, assuming all Kitaev extractions succeed):* By Lemma 3.3(2),(4), $U_{\mathrm{root}} \le 2^m - 1$ and $\mathbb{E}[C_0/|\mathcal{B}_Y|] \le (2^m - 2)/2^{c_1}$. A tree is good ($|\mathcal{B}_Y| \in [\frac{1}{8}2^m, 16\cdot 2^m]$, no internal node exceeds $L_{\max} = 2^{D+8}2^m$, no leaf drop, and $C_0/|\mathcal{B}_Y| \le 8\cdot 2^m/2^{c_1}$) with probability $> 1 - (\frac{1}{7} + \frac{1}{16} + \frac{1}{32} + \frac{1}{8} + 2^{-80000}) > 0.63$. On a good tree, $K = \lceil 1 + C_0/L \rceil \le 10\cdot 2^m/2^{c_1}$, and $t_{\mathrm{lo}}/2^{c_1}$ is an exact grid point ($\phi_{\max} = 0$), so Lemma 3.6 gives $P_{\mathrm{exact}}(t_{\mathrm{lo}}) \ge \frac{2^m/8}{4\cdot 2^{c_1}\cdot (10\cdot 2^m/2^{c_1})} = \frac{1}{320}$, hence unconditional discovery prob $> 0.63(\frac{1}{320} - 2^{-(h_D+r_{\mathrm{thr}}+40)}) > \frac{1}{600}$, so $R_{s1}$ trials miss $t_{\mathrm{lo}}$ with prob $\le e^{-2(\ell_n+1)} < 1/n^2$. In verification, $\hat{t} = t_{\mathrm{lo}}$ accepts with prob $> 1/4$; any $\hat{t} \neq t_{\mathrm{lo}}$ has $\mathbb{E}[Z] = 1$ (Lemma 3.3(4)), giving unconditional false-accept prob $\le 8\cdot 2^{-m} + 2^{-(h_D+r_{\mathrm{thr}}+40)} < 1/100$. Threshold $1/8$ has gap $> 1/10$ from both, so Hoeffding gives error $\le R_{s1} e^{-2 K_{s1} (1/10)^2} < 2^{-30}/n$ per chunk. Over $\le D + 2$ chunks, Phase B failure for $c = s_2$ is $< 2/n < 2^{-19}$.

### Phase C: Final Exact Verification of $\mathcal{C}_{\mathrm{full}}$

For each candidate $\tilde{s} \in \mathcal{C}_{\mathrm{full}}$ ($\le 4$ candidates), run $10$ independent shift tests using $10$ fresh copies of $\rho_s$ (controlled subtraction of $\tilde{s} \bmod N$ and $X$-basis measurement, as in §1). Output the first $\tilde{s}$ passing all $10$ tests (or $0$ if none passes). The true $s$ passes with probability $1$, and each wrong candidate passes with probability $2^{-10}$, giving union-bound error $\le 3\cdot 2^{-10} < 0.003$.

---

## 5. Joint Correctness, Resource Accounting, Growth Indices, and Error Tolerance

### 5.1 Unconditional Full-Secret Success Probability

For $n < 2^{20}$, §1 guarantees success probability $> 3/4$. For $n \ge 2^{20}$, bound total acquired copies $Q_{\max}(n)$ deterministically on every execution branch (using $D + 2 = O(\log_2 n)$, $2^D \le n^{1/2}$, $2^{h_D} \le 2 n^{1/4}$, $2^{r_{\mathrm{thr}}} = O(\log_2 n)$, $m < 2n/\log_2 n$, and $K_{\mathrm{test}}, K_{c1} = O(\log_2 n)$):
- **Phase A (Case 2):** at most $(D+2) \cdot R_{\mathrm{rep}} \cdot (1 + K_{\mathrm{test}}) \cdot 2^{D+1} m = O\big((\log_2 n) \cdot (n^{1/4}(\log_2 n)^2) \cdot (\log_2 n) \cdot (n^{1/2} \cdot n/\log_2 n)\big) = O(n^{7/4}(\log_2 n)^3)$, and explicitly $< 2^{D + h_D + 44} n^2$.
- **Phase A (Case 1):** at most $R_{c1} \cdot (1 + K_{c1}) \cdot 2 \cdot 2^{D+1} m = O(n^{3/2} (\log_2 n)^2) = o(n^{7/4}(\log_2 n)^3)$ copies.
- **Phase B:** at most $4(D+2) \cdot R_{s1} \cdot (1 + K_{s1}) \cdot 2^{D+1} m = O(n^{3/2} (\log_2 n)^2) = o(n^{7/4}(\log_2 n)^3)$ copies.
- **Phase C:** at most $40$ copies.

Thus on every execution branch, $Q(N, s) = O(n^{7/4}(\log_2 n)^3)$ and $Q(N, s) < 2^{D + h_D + 45} n^2$. By §2.2, each copy fails Kitaev extraction with probability $< 4(n+2) \cdot 2^{-(D+h_D)} n^{-4} \cdot 2^{-115}$, so the union bound across all copies is at most $2^{D+h_D+45} n^2 \cdot 4(n+2) 2^{-(D+h_D)} n^{-4} 2^{-115} < 2^{-67} < 0.001$. Adding Phase A ($< 2^{-19}$), Phase B ($< 2^{-19}$), and Phase C ($< 0.003$) gives total failure probability $< 0.005$, so CHUNKLOW-LOG2 recovers the entire $s$ with unconditional probability $> 3/4 > 2/3$.

### 5.2 Joint Branchwise Resource Bounds

Every bound holds deterministically on every execution branch for $n \ge 2^{20}$, and with enlarged absolute constants for $n < 2^{20}$:

1. **Acquired source copies $Q(N, s) = O(n^{7/4}(\log_2 n)^3)$:** Established in §5.1.
2. **Peak quantum workspace $S_Q(N, s) = O(n)$:** Depth-first tree stack holds at most $(D+3)(m+D+10) = (D+1)m + 2m + (D+3)(D+10) \le n + \frac{2}{11} n + O(\log^2 n) < 1.2 n$ qubits. Adding reused merge/slice/window/QROM/arithmetic/Kitaev/QFT/verification workspace ($O(n)$ qubits) gives $S_Q(N, s) = O(n)$ qubits.
3. **Peak classical workspace $S_C(N, s) = O(n^{3/2}(\log_2 n) 2^{2n/\log_2 n})$:** Depth-first stack of depth $\le D + 2$ (plus one root list for $T_A$ in Case 1), each level holding at most two lists of size $\le L_{\max} = 2^{D+8} 2^m = O(n^{1/2} 2^{2n/\log_2 n})$ with $O(n)$-bit labels, plus counting-sort/merge scratch arrays and $\mathrm{poly}(\log n)$ bits for Solovay–Kitaev words:
   $$S_C(N, s) = O\big((D+3) \cdot n \cdot L_{\max}\big) = O\big(n^{3/2} (\log_2 n) 2^{2n / \log_2 n}\big).$$
4. **Total charged sequential work $T(N, s) = O(n^{7/2} 2^{2n/\log_2 n})$:** Address fee is $\lceil \log_2(M+2) \rceil = O(n/\log_2 n) \le O(n)$. Precompiling $k_{\max} = O(\log n)$ Solovay–Kitaev words once takes $O(n^2)$ work.
   - Total trees across Phases A and B: $O((D+2) R_{\mathrm{rep}}(1 + K_{\mathrm{test}})) = O(n^{1/4} (\log_2 n)^4)$.
   - Within a single tree (depth $\le D+1$, at most $2^{D+1} = O(n^{1/2})$ leaves and internal nodes):
     - Leaves: $O(n^{1/2} \cdot (m n^3 \log n + n^2 2^m)) = O(n^{5/2} 2^m)$ work.
     - Internal merge/slice nodes: $O(n^{1/2} \cdot L_{\max} n^2) = O(n^{1/2} \cdot n^{1/2} 2^m n^2) = O(n^3 2^m)$ work.
     - Single root windowing + QFT/verification: $O(n^3 2^m + n^2 \log^5 n) = O(n^3 2^m)$ work.
   - Multiplying $O(n^{1/4}(\log_2 n)^4)$ trees by $O(n^3 2^m)$ work per tree and adding Phase C ($O(n^2)$) gives
     $$T(N, s) = O\big(n^{13/4} (\log_2 n)^4 2^{2n/\log_2 n}\big) = O\big(n^{7/2} 2^{2n / \log_2 n}\big).$$

### 5.3 Growth Indices and Fractional Error Tolerance

Using $g(B) = \limsup_{n \to \infty} \frac{\log_2 \log_2 \max\{4, B(n)\}}{\log_2 n}$:
- For $B_T(n) = n^{7/2} 2^{2n/\log_2 n}$ and $B_C(n) = n^{3/2}(\log_2 n) 2^{2n/\log_2 n}$: $\log_2 B(n) = \frac{2n}{\log_2 n} + O(\log_2 n)$, so $\log_2 \log_2 B(n) = \log_2 n - \log_2 \log_2 n + 1 + o(1)$, giving $g(B_T) = g(B_C) = 1$.
- For $B_Q(n) = n$ and $B_{\mathrm{samples}}(n) = n^{7/4}(\log_2 n)^3$: $\log_2 B(n) = \Theta(\log_2 n)$, giving $g(B_Q) = g(B_{\mathrm{samples}}) = 0$.

All four bounds and the unconditional success guarantee $> 3/4$ are proved under the clean-input promise ($\epsilon(n) = 0$). No positive corruption tolerance is claimed, and no impossibility of positive tolerance is asserted.
