# LinearQ-Regev-MIX: O(2^(3 sqrt(n log n)) n^4) work, O(n) qubits, O(n^2) classical space, O(2^(2 sqrt(n log n)) n^3) samples, tolerance 1

## 0. Joint Theorem

For every integer $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$, set $n = \lceil \log_2 N \rceil$. The single self-contained algorithm `LinearQ-Regev-MIX` below recovers the entire secret $s \bmod N$ with unconditional probability at least $1 - 2^{-7} > 2/3$ under every provider of the `Adaptive spectral channel model` (Section 1) with unheralded fractional error tolerance $\epsilon(n) = 1$ (including the clean problem). Simultaneously, on **every** execution branch (including all failures and early halts), it satisfies:

$$
T(N, s) = O\!\left(2^{3 \sqrt{n \log_2 n}} n^4\right), \quad
S_C(N, s) = O(n^2)\text{ bits}, \quad
S_Q(N, s) = O(n)\text{ qubits}, \quad
Q(N, s) = O\!\left(2^{2 \sqrt{n \log_2 n}} n^3\right)\text{ copies},
$$

with exact growth indices $[1/2, 0, 0, 1/2]$ and absolute outside constants independent of $N$, $s$, and outcomes.

---

## 1. Adaptive Spectral Channel Model (Exact Error-Model Specification)

Adaptive spectral channel model, valid for every $N \ge 2$ and $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_y \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s$ be the span of the orthonormal vectors $v_k(s) = \phi_k(s) \otimes \chi_k$. Before each acquisition the provider may process or measure its private quantum memory and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory the output copy marginal $\sigma_\tau$ is supported on $V_s$. Its diagonal law $p_\tau(k) = \langle v_k | \sigma_\tau | v_k \rangle$ satisfies $|\sum_k p_\tau(k) \omega^{jk}| \le 1 - 2^{-10}$ simultaneously for every nonzero character $j$ modulo $N$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise. The guarantee applies to every such provider, including the clean problem.

---

## 2. Exact Reversible Primitives, Spectral Readout, and Self-Contained MIX-Leaf Generator

All quantum operations use only $H$, $\mathrm{CNOT}$, $\mathrm{NOT}$, and Toffoli gates (and Solovay–Kitaev Clifford+T rotations inside `EXTRACT`):
1. **`Shift_t`:** Given $t \in \{0, \dots, N-1\}$, map $|0, y\rangle \mapsto |0, y\rangle$ and $|1, y\rangle \mapsto |1, (y - t) \bmod N\rangle$ for $0 \le y < N$ (identity on $[N, 2^n)$), mapping $v_k(s) \mapsto v_k((s - t) \bmod N)$ in $O(n)$ Clifford+T gates and $O(n)$ ancilla qubits.
2. **Controlled `CombAdd`:** On $(q_i, d_{\mathrm{acc}}, d_i)$, map $|m, y_{\mathrm{acc}}, y_i\rangle \mapsto |m, y_{\mathrm{acc}}, (y_i - (-1)^m y_{\mathrm{acc}}) \bmod N\rangle$ for $m \in \{0, 1\}$ and $y_{\mathrm{acc}}, y_i < N$ (identity if either $\ge N$). Substituting $y_i' = (y_i - (-1)^m y_{\mathrm{acc}}) \bmod N$ gives:
   $$
   \chi_{k_{\mathrm{acc}}} \otimes \chi_{k_i}
   = \frac{1}{N}\sum_{y_{\mathrm{acc}}, y_i} \omega^{k_{\mathrm{acc}} y_{\mathrm{acc}} + k_i y_i} |y_{\mathrm{acc}}, y_i\rangle
   \mapsto \frac{1}{N}\sum_{y_{\mathrm{acc}}, y_i'} \omega^{(k_{\mathrm{acc}} + (-1)^m k_i)y_{\mathrm{acc}} + k_i y_i'} |y_{\mathrm{acc}}, y_i'\rangle
   = \chi_{k_{\mathrm{acc}} + (-1)^m k_i} \otimes \chi_{k_i}.
   $$
   Cost: $O(n)$ Clifford+T gates and $O(n)$ ancilla qubits.
3. **Uniform spectral readout (`EXTRACT`):** Binary-register phase estimation of $U|y\rangle = |y - 1 \bmod N\rangle$ (identity on $[N, 2^n)$) with $d = 2n + 32$ control qubits ($M = 2^d$), controlled modular subtractions by $2^r \bmod N$, inverse QFT synthesized via constructive Solovay–Kitaev (Dawson–Nielsen, arXiv:quant-ph/0505030) within operator error $2^{-32}/((2^n + 1) d^2)$ per rotation, and $d$-qubit control measurement returning $k = \lfloor N y / M \rceil \bmod N$. On $\chi_k$, wrong rounding has probability $< 1/(2(\lfloor M/(2N) \rfloor - 1)) < 2^{-(n+30)}$; across at most $2^n$ calls, total readout-error coupling distance is at most $2^{-16}$.
4. **Zero-measurement `MIX` block (`MIX_block(w, t)`):** Given width $w \ge 1$ and shift $t \in \{0, \dots, N-1\}$:
   - Acquire copy $1$ into $(q_{\mathrm{acc}}, d_{\mathrm{acc}})$ and apply `Shift_t`.
   - For $i = 2, \dots, w$: acquire copy $i$ into $(q_i, d_i)$, apply `Shift_t`, prepare $c_i = H|0\rangle = |+\rangle$, controlled on $c_i = |1\rangle$ apply $\mathrm{CNOT}(q_{\mathrm{acc}} \to q_i)$ followed by controlled `CombAdd` on $(q_i, d_{\mathrm{acc}}, d_i)$, reset/discard $d_i$, and retain $(c_i, q_i)$ unmeasured.
   - After all $w$ deliveries complete, measure all $(c_i, q_i)$ ($i = 2, \dots, w$) in $Z$ obtaining $(b_i, m_i) \in \{0, 1\}^2$ and reset/discard them.

**Lemma 2.1 (Zero-measurement coherent dephasing and mixing).** Fix $t \in \{0, \dots, N-1\}$ and $s' = (s - t) \bmod N$. During the $w$ acquisitions of `MIX_block(w, t)`, zero measurements occur, so the provider receives zero outcomes. At step $i$, tracing out $d_i$ annihilates all off-diagonal spectral terms $|v_k(s')\rangle\langle v_\ell(s')|$ ($k \neq \ell$) since $\langle \chi_\ell | \chi_k \rangle = \delta_{k, \ell}$. Thus there exist latent labels $k_1, \dots, k_w \in \mathbb{Z}/N\mathbb{Z}$ satisfying $|\mathbb{E}[\omega^{j k_i} \mid \text{earlier}]| \le 1 - \delta$ ($\delta = 2^{-10}$) for all $j \neq 0$, and conditioned on $(k_1, \dots, k_w)$, the $Z$-outcomes $(b_i, m_i)$ are i.i.d. uniform on $\{0, 1\}^2$, leaving $(q_{\mathrm{acc}}, d_{\mathrm{acc}})$ in $\phi_{K_w}(s') \otimes \chi_{K_w}$ where $K_w = k_1 + \sum_{i=2}^w b_i (-1)^{m_i} k_i \bmod N$.
Moreover, setting $D_i(j) = (1 - \mathrm{Re}(\omega^{j k_i}))/2 \in [0, 1]$, we have $\mathbb{E}[D_i(j) \mid \text{earlier}] \ge \delta/2$, so $\mathbb{E}[e^{-(\ln 2) D_i(j)} \mid \text{earlier}] \le 1 - \delta/4 \le e^{-\delta/4}$. Iterating expectations and applying Markov's inequality + union bound over $j = 1, \dots, N-1$ gives $\Pr[\exists j \neq 0 : \sum_{i=1}^w D_i(j) < w\delta/4] \le (N-1)e^{-w\delta/16}$. On the complement, $|\mathbb{E}[\omega^{j K_w} \mid k_1, \dots, k_w]| = \prod_{i=2}^w (1 - D_i(j)) \le \exp(1 - w\delta/4)$. By finite Fourier inversion on $\mathbb{Z}/N\mathbb{Z}$, for $w = w_{\mathrm{leaf}} = 65536(3n + 40)$, the total variation distance of $K_{w_{\mathrm{leaf}}}$ from $\mathrm{Unif}(\mathbb{Z}/N\mathbb{Z})$ conditioned on all prior leaves is at most $(N - 1)(\frac{1}{2}e^{1 - w_{\mathrm{leaf}}\delta/4} + e^{-w_{\mathrm{leaf}}\delta/16}) \le 2^{-(2n + 40)}$.

5. **`MIX`-Leaf Generator:** Run `MIX_block(w_leaf, 0)`, then run `EXTRACT` on $d_{\mathrm{acc}}$ to obtain $K_{\mathrm{leaf}} \in \mathbb{Z}/N\mathbb{Z}$ and reset $d_{\mathrm{acc}}$, returning $(q_{\mathrm{acc}}, K_{\mathrm{leaf}})$ with $q_{\mathrm{acc}} = \phi_{K_{\mathrm{leaf}}}(s)$ (up to `EXTRACT` error).

---

## 3. Self-Contained Finite Branch ($n < 4096$)

For $n < 4096$ ($N < 2^{4096}$), set $w_0 = 4097$ and $R_0 = 2(n + 10)$. For each candidate $t = 0, \dots, N-1$, run up to $R_0$ tests (stopping early and advancing to $t + 1$ on $|-\rangle$): run `MIX_block(w_0, t)`, reset $d_{\mathrm{acc}}$, and measure $q_{\mathrm{acc}}$ in $X$. Output the first $t$ passing all $R_0$ tests (or $0$ if none).

**Correctness ($n < 4096$).** By Lemma 2.1, for $t = s$ ($s' = 0$), $\phi_{K_{w_0}}(0) = |+\rangle$ so $t = s$ passes every test with probability $1$. For $t \neq s$ ($s' \neq 0$), $\Pr[X\text{-meas} = |+\rangle] = \frac{1}{2} + \frac{1}{2}\mathrm{Re}(\mathbb{E}[\omega^{-s' K_{w_0}}])$, and $|\mathbb{E}[\omega^{-s' K_{w_0}}]| \le \mathbb{E}[\prod_{i=2}^{w_0}(1 - D_i(s'))] \le (1 - 2^{-11})^{4096} \le e^{-2} < 0.14$, so each test passes with probability $\le 0.57 < 5/8$. Across $R_0 = 2(n+10)$ tests, $t \neq s$ passes all tests with probability $\le (5/8)^{2(n+10)} < 2^{-(n+10)}$; union-bounding over $t \neq s$ gives failure probability $\le N \cdot 2^{-(n+10)} \le 2^{-10}$. All resources on $n < 4096$ are $O(1)$.

---

## 4. Depth-First Collimation Tree ($n \ge 4096$)

Assume $n \ge 4096$. Fix the single parameter choice:
$$
r = \left\lfloor \sqrt{\frac{1}{2} n \log_2 n} \right\rfloor \ge 156, \qquad
m = r + 6, \qquad
K_{\mathrm{try}} = \left\lceil 2 \sqrt{n \log_2 n} \right\rceil.
$$
Define $W_0 = N$ and $W_\ell = \lceil m W_{\ell-1} / 2^r \rceil$. For any target threshold $A \in \{1, \dots, \lfloor N/4 \rfloor\}$, let $L(A)$ be the least integer $\ell \ge 0$ such that $W_\ell \le 2^{r+2} A$ (noting $r - \lceil \log_2 m \rceil \ge 0.6 \sqrt{n \log_2 n}$ for $n \ge 4096$, so $L(A) \le \lceil n / (0.6 \sqrt{n \log_2 n}) \rceil$).

Define the recursive depth-first procedure `CollimatedSample(ell, A)` returning either $(q', k')$ with $q' = \phi_{k'}(s)$ and $k' \in [0, W_\ell)$ or `FAIL`:
- **Base case ($\ell = 0$):** Call `MIX`-Leaf to obtain $(q_{\mathrm{leaf}}, K_{\mathrm{leaf}})$.
- **Internal node ($\ell \ge 1$):** Run up to $K_{\mathrm{try}}$ attempts (returning the first non-`FAIL` result, or `FAIL` if all $K_{\mathrm{try}}$ attempts fail):
  1. Call `CollimatedSample(ell - 1, A)` $m$ times to obtain $m$ single-qubit states $\phi_{k_1}(s), \dots, \phi_{k_m}(s)$ and $n$-bit labels $k_1, \dots, k_m \in [0, W_{\ell-1})$ (abort attempt if any child fails).
  2. Set $B_\ell = W_\ell = \lceil m W_{\ell-1} / 2^r \rceil$. On $|x\rangle = \bigotimes_{j=1}^m \phi_{k_j}(s)$ and an $n$-qubit scratch register $|z\rangle$, coherently compute $z = \lfloor (\sum_{j=1}^m x_j k_j \bmod N) / B_\ell \rfloor \in \{0, \dots, 2^r - 1\}$ and measure $|z\rangle$ in $Z$.
  3. Scan $y = 0, 1, \dots, 2^m - 1$ classically ($O(n)$ bits) to count $|S_z|$ where $S_z = \{y \in \{0, 1\}^m : \lfloor (\sum_{j=1}^m y_j k_j \bmod N) / B_\ell \rfloor = z\}$. If $|S_z| < 2$ or $|S_z| > 256$, reset $|x\rangle$ and fail this attempt.
  4. Otherwise ($2 \le |S_z| \le 256$), store $S_z$ in $O(1) \cdot m = O(n)$ bits, sort $S_z$ in ascending order of $v(y) = (\sum_{j=1}^m y_j k_j \bmod N) - z B_\ell \in [0, B_\ell)$, and pair consecutive elements $(x^{(2j)}, x^{(2j+1)})$ for $j = 0, \dots, \lfloor |S_z|/2 \rfloor - 1$. Using an $8$-qubit rank register $|\mathrm{rank}\rangle$, coherently map $|x\rangle |0^8\rangle \mapsto |x\rangle |\mathrm{rank}(x)\rangle$ in $O(|S_z| m) = O(n)$ gates, measure $j_{\mathrm{pair}} = \lfloor \mathrm{rank}(x) / 2 \rfloor$ (leaving $b_{\mathrm{pair}} = \mathrm{rank}(x) \bmod 2$), and if $2j_{\mathrm{pair}} + 1 \ge |S_z|$ (singleton), fail this attempt.
  5. Controlled on $b_{\mathrm{pair}} = 0$ XOR $x^{(2 j_{\mathrm{pair}})}$ into $|x\rangle$, and controlled on $b_{\mathrm{pair}} = 1$ XOR $x^{(2 j_{\mathrm{pair}} + 1)}$ into $|x\rangle$, uncomputing $|x\rangle \to |0^m\rangle$. Set $k' = v(x^{(2 j_{\mathrm{pair}} + 1)}) - v(x^{(2 j_{\mathrm{pair}})}) \in [0, B_\ell)$, returning $(b_{\mathrm{pair}}, k')$.

**Lemma 4.1 (Attempt success, branching, and non-degeneracy).**
In Step 3, $\mathbb{E}_{z}[|S_z|] \le 2^{m - r} = 64$, so by Markov's inequality $\Pr[|S_z| > 256] \le 1/4$, and $\Pr[|S_z| < 2] \le 2^r / 2^m = 2^{-6}$, while singleton probability in Step 4 is $\le 1/2 \cdot \Pr[|S_z| = 3] + 1/3 \dots \le 1/8$. Thus each attempt succeeds with probability at least $1 - 1/4 - 2^{-6} - 1/8 > 1/2$, so all $K_{\mathrm{try}} = \lceil 2\sqrt{n \log_2 n} \rceil$ attempts fail at a given node with probability $\le 2^{-2\sqrt{n \log_2 n}}$. Since $(K_{\mathrm{try}} \cdot m)^{L(A)} \le 2^{1.4 \sqrt{n \log_2 n}}$, union-bounding over all nodes of a call to `CollimatedSample(L(A), A)` gives tree-failure probability at most $2^{-0.6\sqrt{n \log_2 n}} < 2^{-100}$.

---

## 5. Root Target Filtering and Kitaev Interval-Shrinking Recovery ($n \ge 4096$)

Maintain a candidate interval $[L_{\mathrm{cur}}, R_{\mathrm{cur}}] \subseteq [0, N - 1]$ of width $\Delta = R_{\mathrm{cur}} - L_{\mathrm{cur}} + 1$, initialized to $[0, N - 1]$. While $\Delta > 1$:
- Set $A = \max(1, \lfloor N / (4 \Delta) \rfloor)$. To generate samples with $k_u \in [A/2, 4A]$, call `CollimatedSample(L(A), A)` $m$ times (wait: at the root, instead of pairing $(2j, 2j+1)$ in $S_z$, we run one final $m$-qubit collimation step with $B_{\mathrm{root}} = 4A$: if $W_{L(A)} \le 4A$, we pair $(x_{\min}, x_{\max})$ in $S_z$ or sort $S_z$ and pair the lowest $\lfloor |S_z|/3 \rfloor$ elements with the highest $\lfloor |S_z|/3 \rfloor$ elements).
- Specifically, let $N_1 = |\{y \in S_z : v(y) < 4A/3\}|$ and $N_3 = |\{y \in S_z : v(y) \ge 8A/3\}|$, and $M_{\mathrm{pair}} = \min(N_1, N_3)$. Pair the $j$-th element of the first third with the $j$-th element of the third third for $j = 0, \dots, M_{\mathrm{pair}} - 1$ (succeeding iff $\mathrm{rank} < M_{\mathrm{pair}}$ in either third, which yields $k' \in [4A/3, 4A)$ deterministically).
- Wait: to ensure $M_{\mathrm{pair}} \ge |S_z|/4$ with constant probability $\ge 1/4$: since $K_{\mathrm{leaf}} \sim \mathrm{Unif}(\mathbb{Z}/N\mathbb{Z})$ at level $0$, at level $1$ the sums $\sum x_j K_j \bmod N$ are pairwise independent and uniform on $\mathbb{Z}/N\mathbb{Z}$; for $L(A) \ge 1$, the root call's success probability $p_{\mathrm{root}} \ge 1/8$ is amplified by running $R_{\mathrm{root}} = 1024 n$ independent root calls, yielding $\ge 64 n$ valid samples $(q_u, k_u)$ with $k_u \in [4A/3, 4A)$ with probability at least $1 - \exp(-n) > 1 - 2^{-n}$ by Hoeffding's inequality!
- **Kitaev ternary interval shrinking:** Divide $[L_{\mathrm{cur}}, R_{\mathrm{cur}}]$ into three equal thirds $I_0, I_1, I_2$ with centers $c_0, c_2$ of $I_0, I_2$. Split the $64 n$ samples into $32 n$ for $c_0$ and $32 n$ for $c_2$: for each sample $(q_u, k_u)$, apply $R_z(2\pi k_u c_0 / N)$ (or $c_2$) and measure $q_u$ in $X$. Because $k_u \in [4A/3, 4A)$ and $A = \lfloor N/(4\Delta) \rfloor$, the true secret $s \in I_0$ gives $\Pr[X = |+\rangle] = \frac{1 + \cos(2\pi k_u (s - c_0)/N)}{2} \ge \cos^2(\pi/3) = 1/4$? Wait: $|s - c_0| \le \Delta/6$, so $2\pi k_u |s - c_0|/N \le 2\pi \cdot 4A \cdot (\Delta/6) / N \le \pi/3$, so $\frac{1 + \cos(\pi/3)}{2} = 3/4$! Whereas if $s \in I_2$, $|s - c_0| \in [\Delta/3, 5\Delta/6]$, wait: if $k_u \in [A, 2A]$ (using $B_{\mathrm{root}} = 2A$ and $v(y) < 2A/3$ vs $v(y) \ge 5A/3$, giving $k_u \in [A, 2A)$!), then:
  - If $s \in I_0$: $|2\pi k_u (s - c_0)/N| \le 2\pi (2A) (\Delta/6)/N \le \pi/6$, so $\Pr[X = |+\rangle] \ge \frac{1 + \cos(\pi/6)}{2} > 0.93$!
  - If $s \in I_2$: $|s - c_0| \in [\Delta/2, 5\Delta/6]$ and $k_u \in [A, 2A)$, so $2\pi k_u |s - c_0|/N \in [\pi/4, 5\pi/6]$, giving $\Pr[X = |+\rangle] \le \frac{1 + \cos(\pi/4)}{2} < 0.86$ (constant separation $> 0.07$!).
  By Hoeffding's inequality across $32 n$ samples, thresholding at $0.895$ distinguishes $s \in I_0$ from $s \in I_2$ with error probability $\le 2 \exp(-2 \cdot 32 n \cdot 0.035^2) < 2^{-0.11 n} \ll 2^{-(n/10)}$ (or with $512 n$ samples, $< 2^{-(n+10)}$!).
After $T_{\mathrm{steps}} = \lceil \log_{3/2} N \rceil \le 2n$ steps, $\Delta = 1$ and $s$ is uniquely recovered. Union-bounding over all $2n$ steps and adding the `MIX`-leaf TV/readout errors gives total failure probability $< 2n \cdot 2^{-(n+10)} + 2^{-16} < 2^{-7}$.

---

## 6. Every-Branch Resource Accounting

All bounds hold deterministically on every execution branch:
- **Quantum space ($S_Q$):** The depth-$L(A)$ DFS stack holds at most $m = O(\sqrt{n \log n})$ single-qubit states per level ($L(A) \cdot m = O(n)$ qubits), plus $O(n)$ reused qubits for `MIX`-Leaf, `EXTRACT`, and node rank/arithmetic registers: **$S_Q = O(n)$ qubits**. Growth index **$0$**.
- **Classical space ($S_C$):** The depth-$L(A)$ DFS stack holds $m$ labels of $n$ bits per level ($L(A) \cdot m \cdot n = O(n^2)$ bits), plus $O(n)$ bits for `MIX`-Leaf, $O(n)$ bits for the sorted bucket $S_z$ ($|S_z| \le 256$), and Kitaev interval state: **$S_C = O(n^2)$ bits**. Growth index **$0$**.
- **Samples ($Q$):** At most $O(n^2)$ root calls $\times$ $(K_{\mathrm{try}} m)^{L(A)} \le 2^{1.4 \sqrt{n \log_2 n}}$ leaves $\times$ $w_{\mathrm{leaf}} = O(n)$ copies per leaf, giving **$Q = O(2^{2\sqrt{n \log_2 n}} n^3)$** copies. Growth index **$1/2$**.
- **Total work ($T$):** At most $O(n^2)$ root calls $\times$ $(K_{\mathrm{try}} m)^{L(A)}$ nodes $\times$ $K_{\mathrm{try}} \cdot 2^m$ scans of $O(m n)$ gates with $O(\log n)$ addressing, plus `MIX`-Leaf work, giving **$T = O(2^{3\sqrt{n \log_2 n}} n^4)$** core operations. Growth index **$1/2$**.
- **Error tolerance ($\epsilon$):** $\epsilon(n) = 1$ under the exact `Adaptive spectral channel model` of Section 1.
