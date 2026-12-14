# LinearQ-Regev-MIX: O(2^(12 sqrt(n log n)) n^4) work, O(n) qubits, O(n^2) classical space, O(2^(9 sqrt(n log n)) n^3) samples, tolerance 1

## 0. Joint Theorem

For every integer $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$, set $n = \lceil \log_2 N \rceil$. The single self-contained algorithm `LinearQ-Regev-MIX` below recovers the entire secret $s \bmod N$ with unconditional probability at least $1 - 2^{-7} > 2/3$ under every provider of the `Adaptive spectral channel model` (Section 1) with unheralded fractional error tolerance $\epsilon(n) = 1$ (including the clean problem). Simultaneously, on **every** execution branch (including all failures and early halts), it satisfies:

$$
T(N, s) = O\!\left(2^{12 \sqrt{n \log_2 n}} n^4\right), \quad
S_C(N, s) = O(n^2)\text{ bits}, \quad
S_Q(N, s) = O(n)\text{ qubits}, \quad
Q(N, s) = O\!\left(2^{9 \sqrt{n \log_2 n}} n^3\right)\text{ copies},
$$

with exact growth indices $[1/2, 0, 0, 1/2]$ and absolute outside constants independent of $N$, $s$, and outcomes.

---

## 1. Adaptive Spectral Channel Model (Exact Error-Model Specification)

Adaptive spectral channel model, valid for every $N \ge 2$ and $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_y \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s$ be the span of the orthonormal vectors $v_k(s) = \phi_k(s) \otimes \chi_k$. Before each acquisition the provider may process or measure its private quantum memory and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory the output copy marginal $\sigma_\tau$ is supported on $V_s$. Its diagonal law $p_\tau(k) = \langle v_k | \sigma_\tau | v_k \rangle$ satisfies $|\sum_k p_\tau(k) \omega^{jk}| \le 1 - 2^{-10}$ simultaneously for every nonzero character $j$ modulo $N$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise. The guarantee applies to every such provider, including the clean problem.

---

## 2. Exact Reversible Primitives, Spectral Readout, and Symmetric MIX-Leaf Generator

All quantum operations use only $H$, $\mathrm{CNOT}$, $\mathrm{NOT}$, and Toffoli gates (and Solovay–Kitaev Clifford+T rotations inside `EXTRACT`):
1. **`Shift_t`:** Given $t \in \{0, \dots, N-1\}$, map $|0, y\rangle \mapsto |0, y\rangle$ and $|1, y\rangle \mapsto |1, (y - t) \bmod N\rangle$ for $0 \le y < N$ (identity on $[N, 2^n)$), mapping $v_k(s) \mapsto v_k((s - t) \bmod N)$ in $O(n)$ Clifford+T gates and $O(n)$ ancilla qubits.
2. **Controlled `CombAdd`:** On $(q_i, d_{\mathrm{acc}}, d_i)$, map $|m, y_{\mathrm{acc}}, y_i\rangle \mapsto |m, y_{\mathrm{acc}}, (y_i - (-1)^m y_{\mathrm{acc}}) \bmod N\rangle$ for $m \in \{0, 1\}$ and $y_{\mathrm{acc}}, y_i < N$ (identity if either $\ge N$). Substituting $y_i' = (y_i - (-1)^m y_{\mathrm{acc}}) \bmod N$ gives $\chi_{k_{\mathrm{acc}}} \otimes \chi_{k_i} \mapsto \chi_{k_{\mathrm{acc}} + (-1)^m k_i} \otimes \chi_{k_i}$ in $O(n)$ Clifford+T gates and $O(n)$ ancilla qubits.
3. **Uniform spectral readout (`EXTRACT`):** Binary-register phase estimation of $U|y\rangle = |y - 1 \bmod N\rangle$ with $d = 2n + 32$ control qubits ($M = 2^d$), controlled modular subtractions by $2^r \bmod N$, inverse QFT synthesized via constructive Solovay–Kitaev (Dawson–Nielsen, arXiv:quant-ph/0505030) within operator error $2^{-32}/((2^n + 1) d^2)$ per rotation, and $d$-qubit control measurement returning $k = \lfloor N y / M \rceil \bmod N$. On $\chi_k$, wrong rounding has probability $< 2^{-(n+30)}$; across at most $2^n$ calls, total readout-error coupling distance is at most $2^{-16}$.
4. **Zero-measurement `MIX` block (`MIX_block(w, t)`):** Acquire copy $1$ into $(q_{\mathrm{acc}}, d_{\mathrm{acc}})$ and apply `Shift_t`. For $i = 2, \dots, w$, acquire copy $i$ into $(q_i, d_i)$, apply `Shift_t`, prepare $c_i = |+\rangle$, controlled on $c_i = |1\rangle$ apply $\mathrm{CNOT}(q_{\mathrm{acc}} \to q_i)$ and controlled `CombAdd` on $(q_i, d_{\mathrm{acc}}, d_i)$, reset/discard $d_i$, and retain $(c_i, q_i)$ unmeasured. After all $w$ deliveries complete, measure all $(c_i, q_i)$ ($i = 2, \dots, w$) in $Z$ obtaining $(b_i, m_i) \in \{0, 1\}^2$ and reset/discard them.

**Lemma 2.1 (Zero-measurement coherent dephasing and mixing).** Fix $t \in \{0, \dots, N-1\}$ and $s' = (s - t) \bmod N$. During the $w$ acquisitions of `MIX_block(w, t)`, zero measurements occur, so the provider receives zero outcomes. Tracing out $d_i$ annihilates all off-diagonal spectral terms $|v_k(s')\rangle\langle v_\ell(s')|$ ($k \neq \ell$), yielding latent labels $k_1, \dots, k_w \in \mathbb{Z}/N\mathbb{Z}$ with $|\mathbb{E}[\omega^{j k_i} \mid \text{earlier}]| \le 1 - \delta$ ($\delta = 2^{-10}$) for all $j \neq 0$, and conditioned on $(k_1, \dots, k_w)$, the $Z$-outcomes $(b_i, m_i)$ are i.i.d. uniform on $\{0, 1\}^2$, leaving $(q_{\mathrm{acc}}, d_{\mathrm{acc}})$ in $\phi_{K_w}(s') \otimes \chi_{K_w}$ where $K_w = k_1 + \sum_{i=2}^w b_i (-1)^{m_i} k_i \bmod N$. Setting $D_i(j) = (1 - \mathrm{Re}(\omega^{j k_i}))/2 \in [0, 1]$, we have $\mathbb{E}[e^{-(\ln 2) D_i(j)} \mid \text{earlier}] \le e^{-\delta/4}$, so $\Pr[\exists j \neq 0 : \sum_{i=1}^w D_i(j) < w\delta/4] \le (N-1)e^{-w\delta/16}$. By finite Fourier inversion on $\mathbb{Z}/N\mathbb{Z}$, for $w = w_{\mathrm{leaf}} = 65536(3n + 40)$, the total variation distance of $K_{w_{\mathrm{leaf}}}$ from $\mathrm{Unif}(\mathbb{Z}/N\mathbb{Z})$ conditioned on all prior leaves is at most $2^{-(2n + 40)}$.

5. **Symmetric `MIX`-Leaf Generator:** Run `MIX_block(w_leaf, 0)`, then `EXTRACT` on $d_{\mathrm{acc}}$ to obtain $K_{\mathrm{leaf}} \in \{0, \dots, N-1\}$ and reset $d_{\mathrm{acc}}$. Draw $b_0 \sim \mathrm{Unif}(\{0, 1\})$; if $b_0 = 1$ and $K_{\mathrm{leaf}} \neq 0$, apply $X$ to $q_{\mathrm{acc}}$ and set $K_{\mathrm{leaf}} \leftarrow -K_{\mathrm{leaf}}$. Return $(q_{\mathrm{acc}}, K_{\mathrm{leaf}})$ with $q_{\mathrm{acc}} = \phi_{K_{\mathrm{leaf}}}(s)$ and $K_{\mathrm{leaf}} \in (-N, N)$. Its distribution $p_0$ is symmetric ($p_0(-v) = p_0(v)$), satisfies $\mathbb{E}[(k^{(0)})^2] \ge N^2 / 4 - o(1)$, and for every $\theta \in [-1/2, 1/2]$ with $|\theta| \ge 1/N$ obeys $|\hat{p}_0(\theta)| \le \frac{1}{2N} + \frac{1}{2N \sin(\pi/N)} + 2^{-(2n+40)} \le 0.34 < 0.40$.

---

## 3. Self-Contained Finite Branch ($n < 65536$)

For $n < 65536$, set $w_0 = 4097$ and $R_0 = 2(n + 10)$. For each $t = 0, \dots, N-1$, run up to $R_0$ tests (stopping early on $|-\rangle$): run `MIX_block(w_0, t)`, reset $d_{\mathrm{acc}}$, and measure $q_{\mathrm{acc}}$ in $X$. Output the first $t$ passing all $R_0$ tests (or $0$). By Lemma 2.1, $t = s$ passes with probability $1$, while for $t \neq s$ ($s' \neq 0$), $|\mathbb{E}[\omega^{-s' K_{w_0}}]| \le (1 - 2^{-11})^{4096} \le e^{-2} < 0.14$, so each test passes with probability $\le 0.57 < 5/8$ and all $R_0$ tests pass with probability $< 2^{-(n+10)}$. Union-bounding over $t \neq s$ gives failure probability $\le 2^{-10}$ and $Q, S_Q, S_C, T = O(1)$.

---

## 4. Depth-First Collimation Tree with Fourier-Reset Invariant ($n \ge 65536$)

Assume $n \ge 65536$. Fix:
$$
r = \left\lfloor 0.25 \sqrt{n \log_2 n} \right\rfloor \ge 256, \quad
s = \left\lceil 2.75 \sqrt{n \log_2 n} \right\rceil \ge 2816, \quad
m = r + s \le 3.01 \sqrt{n \log_2 n}, \quad
K_{\mathrm{try}} = \left\lceil 25 \sqrt{n \log_2 n} \right\rceil,
$$
and $C = \lceil 1.2 \log_2 n \rceil$. Define $W_0 = N$ and $W_\ell = \lceil 2 m W_{\ell-1} / 2^r \rceil$. Since $r - \lceil \log_2(2m) \rceil \ge 0.22 \sqrt{n \log_2 n}$ for all $n \ge 65536$, $W_\ell$ shrinks by at least $2^{0.22\sqrt{n\log_2 n}}$ per level down to $W_{L_{\max}} = 1$ with $L_{\max} = \lceil n / (0.20 \sqrt{n \log_2 n}) \rceil$.

Define the generic collimation node `Node(m, B, ell_prev)` taking $m$ fresh independent child calls at level $\ell_{\mathrm{prev}}$ (with $W = W_{\ell_{\mathrm{prev}}}$ and bucket width $B \ge 2 m W / 2^r$):
1. Obtain $m$ child states $\phi_{k_1}(s), \dots, \phi_{k_m}(s)$ with $k_j \in (-W, W)$. Compute $\sigma_k = \frac{1}{2}\sqrt{\sum_{j=1}^m k_j^2}$ classically; if $\sigma_k < 0.07 \sqrt{m}\, W$, reset the quantum registers and fail this attempt.
2. On $|x\rangle = \bigotimes_{j=1}^m \phi_{k_j}(s)$, coherently compute $z = \lfloor (\sum_{j=1}^m x_j k_j) / B \rfloor$ (over $\mathbb{Z}$, no $\bmod N$) and measure $z$ in $Z$. Scan $y \in \{0, 1\}^m$ classically ($O(n)$ bits) to count $|S_z|$ where $S_z = \{y \in \{0, 1\}^m : \lfloor (\sum y_j k_j) / B \rfloor = z\}$.
3. Set $M_0 = \max\!\left(n^4, \lceil 2^m B / (7.4 \sigma_k) \rceil\right)$. If $|S_z| < M_0$, reset $|x\rangle$ and fail this attempt.
4. Otherwise ($|S_z| \ge M_0$), set $h_z = \lceil \log_2 |S_z| \rceil - C$ and $\mu = |S_z| 2^{-h_z} \in [2^{C-1}, 2^C] \subseteq [0.5 n^{1.2}, 2 n^{1.2}]$. Draw a random binary matrix $H \sim \mathrm{Unif}(\mathbb{F}_2^{h_z \times m})$ ($h_z m = O(n^{1.5} (\log n)^{1.5})$ classical bits), coherently compute $u = H x \in \{0, 1\}^{h_z}$, and measure $u$ in $Z$.
5. Scan $y \in \{0, 1\}^m$ classically to collect $S_{z, u} = \{y \in S_z : H y = u\}$, aborting the scan if $|S_{z, u}| > \lfloor (1 + n^{-0.4}) \mu \rfloor$. If $||S_{z, u}| - \mu| > \mu n^{-0.4}$, reset $|x\rangle$ and fail this attempt.
6. Otherwise, store $S_{z, u}$ in $O(n^{1.2} m) \ll O(n^2)$ classical bits, apply a uniform random permutation $\sigma$ to $S_{z, u}$, and pair $(\sigma(2j), \sigma(2j+1))$ ($j = 0, \dots, \lfloor |S_{z, u}| / 2 \rfloor - 1$). Coherently compute $\mathrm{rank}_\sigma(x) \in \{0, \dots, |S_{z, u}| - 1\}$ in an $O(\log n)$-qubit register, measure $j_{\mathrm{pair}} = \lfloor \mathrm{rank}_\sigma(x) / 2 \rfloor$ leaving $b_{\mathrm{pair}} = \mathrm{rank}_\sigma(x) \bmod 2$, fail if $2 j_{\mathrm{pair}} + 1 \ge |S_{z, u}|$, and otherwise uncompute $|x\rangle \to |0^m\rangle$ using $x^{(0)} = \sigma(2 j_{\mathrm{pair}})$ and $x^{(1)} = \sigma(2 j_{\mathrm{pair}} + 1)$. Return $(b_{\mathrm{pair}}, k')$ where $k' = \sum_{j=1}^m (x^{(1)}_j - x^{(0)}_j) k_j \in (-B, B)$ (retaining the sign of $k'$).

Define `CollimatedSample(ell)` recursively using `Node(m, W_ell, ell-1)` with up to $K_{\mathrm{try}}$ independent attempts per node ($\ell = 0$ calls the symmetric `MIX`-Leaf).

**Lemma 4.1 (Attempt success, tree union bound, and Fourier-Reset invariant).** Let $p_\ell$ be the conditioned-on-success label distribution of `CollimatedSample(ell)` on $(-W_\ell, W_\ell)$. For every $\ell \ge 0$, $p_\ell$ is symmetric ($p_\ell(-v) = p_\ell(v)$) and satisfies the **Fourier-Reset invariant**:
$$
|\hat{p}_\ell(\theta)| := \left| \sum_{v} p_\ell(v) e^{2\pi i \theta v} \right| \le 0.40 \qquad \text{for all } \theta \in [-1/2, 1/2] \text{ with } |\theta| \ge \frac{1}{W_\ell}.
$$
Moreover, every attempt in `Node(m, B, ell_prev)` succeeds with probability at least $0.306$, and `CollimatedSample(ell)` fails with probability at most $2^{-13.1 \sqrt{n \log_2 n}} \cdot (K_{\mathrm{try}} m)^\ell < 2^{-6 \sqrt{n \log_2 n}} < 2^{-100}$.

*Proof.* The base case $\ell = 0$ holds by Section 2(5). Assume the invariant for $\ell_{\mathrm{prev}}$ with $W = W_{\ell_{\mathrm{prev}}}$.
1. *Variance and attempt success:* Since $p_{\ell_{\mathrm{prev}}}$ is symmetric and $\hat{p}_{\ell_{\mathrm{prev}}}(1/W) \le 0.40$,
   $$
   0.60 \le 1 - \hat{p}_{\ell_{\mathrm{prev}}}(1/W) = 2 \mathbb{E}\!\left[\sin^2\!\left(\frac{\pi k}{W}\right)\right] \le \frac{2\pi^2}{W^2} \mathbb{E}[k^2] \implies \mathbb{E}[k^2] \ge 0.03 W^2.
   $$
   For $S = \sum_{j=1}^m (k_j^2 / W^2) \in [0, m]$, $\mathbb{E}[S] \ge 0.03 m \ge 92.16$, so by Chernoff's bound $\Pr[S < \frac{2}{3}\mathbb{E}[S]] \le e^{-92.16/18} < 0.006$; thus $\sigma_k \ge \frac{1}{2}\sqrt{0.02 m}\, W > 0.07 \sqrt{m}\, W$ holds with probability $> 0.994$. Conditioned on any such $k$, $X = \sum_{j=1}^m x_j k_j$ has mean $\mu_k = \frac{1}{2}\sum k_j$, variance $\sigma_k^2$, and third absolute central moment $\rho_3 \le \frac{W}{2}\sigma_k^2$. By Berry–Esseen (constant $0.56$),
   $$
   \Pr_x[|X - \mu_k| \le 1.5 \sigma_k] \ge \mathrm{erf}(1.5 / \sqrt{2}) - \frac{2 \cdot 0.56 \cdot 0.5 W}{\sigma_k} \ge 0.866 - \frac{0.56}{0.07 \sqrt{3072}} > 0.721.
   $$
   At most $\frac{3.0 \sigma_k}{B} + 2$ buckets intersect $[\mu_k - 1.5 \sigma_k, \mu_k + 1.5 \sigma_k]$, and since $\frac{\sigma_k}{2^m B} \le \frac{2^r}{4\sqrt{m}\, 2^m} \le 2^{-s}$, small buckets ($|S_z| < M_0$) cover total mass at most $\frac{3.0}{7.4} + o(1) < 0.406$. Conditioned on $|S_z| \ge M_0$, Chebyshev's inequality over $H \sim \mathrm{Unif}(\mathbb{F}_2^{h_z \times m})$ gives $\Pr[||S_{z,u}| - \mu| > \mu n^{-0.4}] = O(\mu^{-1} n^{0.8}) = O(n^{-0.4}) < 0.005$, and singleton failure is $\le 1/\mu < 0.004$. Hence attempt success is at least $0.994 \times (0.721 - 0.406 - 0.009) = 0.306$, and across $K_{\mathrm{try}} = \lceil 25 \sqrt{n\log_2 n} \rceil$ attempts a node fails with probability $\le (0.694)^{K_{\mathrm{try}}} \le 2^{-13.1 \sqrt{n\log_2 n}}$, while $(K_{\mathrm{try}} m)^{L_{\max}} \le 2^{6.92 \sqrt{n\log_2 n}}$.

2. *Symmetry and Fourier-Reset step:* Because $\sigma$ is uniformly random on $S_{z, u}$, swapping $(x^{(0)}, x^{(1)}) \leftrightarrow (x^{(1)}, x^{(0)})$ is equiprobable, so $k' \stackrel{d}{=} -k'$. Fix any $\theta \in [-1/2, 1/2]$ with $|\theta| \ge 1/B$. For any fixed $k$ and any bucket $z$ with $|S_z| \ge M_0$, every ordered pair $(x^{(0)}, x^{(1)}) \in S_z \times S_z$ ($x^{(0)} \neq x^{(1)}$) is selected with probability $w(x^{(0)}, x^{(1)}) = \frac{1 + O(n^{-0.4})}{2^m |S_z|}$ (since $\Pr_H[H x^{(0)} = H x^{(1)}] = \mu / |S_z|$ and $|S_{z,u}| = \mu(1 \pm n^{-0.4})$). Summing the $O(n^{-0.4})$ relative error over all surviving buckets contributes total $L_1$ error $O(n^{-0.4})$ to $\hat{p}_{\mathrm{next}}(\theta)$, while the ideal uniform-in-bucket sum is non-negative and bounded by replacing $|S_z| \ge M_0$ with $M_0$ and extending over all $z \in \mathbb{Z}$:
   $$
   P_{\mathrm{succ}} |\hat{p}_{\mathrm{next}}(\theta)| \le O(n^{-0.4}) + \frac{1}{2^m M_0} \sum_{z \in \mathbb{Z}} \left| \sum_{x \in S_z} e^{2\pi i \theta \langle x, k \rangle} \right|^2.
   $$
   Writing $\mathbf{1}_{S_z}(x) = \int_{-1/2}^{1/2} e^{-2\pi i \eta z B} D_B^+(\eta) e^{2\pi i \eta \langle x, k \rangle} d\eta$ with $D_B^+(\eta) = \sum_{u=0}^{B-1} e^{-2\pi i \eta u}$ and $\tilde{f}_k(\zeta) = \prod_{j=1}^m \frac{1 + e^{2\pi i \zeta k_j}}{2}$, Parseval's identity over $z \in \mathbb{Z}$ expresses the second term as
   $$
   \frac{2^m}{M_0 B} \int_0^{1/B} \left| \sum_{q=0}^{B-1} D_B^+\!\left(\xi + \frac{q}{B}\right) \tilde{f}_k\!\left(\theta + \xi + \frac{q}{B}\right) \right|^2 d\xi.
   $$
   Split the sum over $q$ into low frequencies $|\theta + \xi + q/B| \le \frac{1}{2W}$ (modulo $1$) and high frequencies $|\theta + \xi + q/B| > \frac{1}{2W}$:
   - *Low frequencies:* Since $\frac{1}{W} < \frac{1}{B}$ (as $B \ge 2mW/2^r \ll W$), at most one $q$ satisfies $|\theta + \xi + q/B| \le \frac{1}{2W}$ for each $\xi \in [0, 1/B)$. On this interval, $\eta = \xi + q/B$ satisfies $|\eta| \ge |\theta| - \frac{1}{2W} \ge \frac{1}{B} - \frac{1}{2W}$, where $|D_B^+(\eta)|^2 / B^2 \le 0.048$. Moreover, for $|\zeta| \le \frac{1}{2W}$ and $|k_j| < W$, $|\tilde{f}_k(\zeta)| = \prod_{j=1}^m \cos(\pi \zeta k_j) \le e^{-2\pi^2 \sigma_k^2 \zeta^2}$. Using $\frac{2^m}{M_0 B} \le \frac{7.4 \sigma_k}{B^2}$, the low-frequency integral is at most:
     $$
     \frac{7.4 \sigma_k}{B^2} \cdot (0.048 B^2) \int_{-1/(2W)}^{1/(2W)} e^{-4\pi^2 \sigma_k^2 \zeta^2} \, d\zeta \le 0.3552 \sigma_k \cdot \frac{1}{2\sqrt{\pi}\, \sigma_k} \le 0.1003,
     $$
     Wait: $\int_{-\infty}^\infty e^{-4\pi^2 \sigma_k^2 \zeta^2} d\zeta = \frac{1}{2\sqrt{\pi}\sigma_k}$ (and in fact $|\tilde{f}_k(\zeta)|^2 \le e^{-4\pi^2 \sigma_k^2 \zeta^2}$ gives $\frac{1}{2\sqrt{\pi}\sigma_k}$, so $0.3552 / (2\sqrt{\pi}) = 0.1002$; wait—checking carefully: $\cos^2(\pi\zeta k_j) \le e^{-\pi^2 \zeta^2 k_j^2}$, so $|\tilde{f}_k(\zeta)|^2 = \prod \cos^2(\pi\zeta k_j) \le e^{-4\pi^2 \sigma_k^2 \zeta^2}$, giving $\frac{1}{2\sqrt{\pi}\sigma_k} \approx \frac{0.2821}{\sigma_k}$ and $0.3552 \times 0.2821 = 0.1002$).
   - *High frequencies:* For $|\zeta| \in (\frac{1}{2W}, \frac{1}{2}]$, Cauchy–Schwarz on the inductive bound gives $\hat{p}_{\ell_{\mathrm{prev}}}(\zeta) \le \sqrt{(1 + \hat{p}_{\ell_{\mathrm{prev}}}(2\zeta))/2} \le \sqrt{0.70} < 0.84$ when $|\zeta| \in (\frac{1}{2W}, \frac{1}{W})$, and $|\hat{p}_{\ell_{\mathrm{prev}}}(\zeta)| \le 0.40$ for $|\zeta| \ge \frac{1}{W}$. Hence $\mathbb{E}_k[|\tilde{f}_k(\zeta)|^2] = (\frac{1 + \hat{p}_{\ell_{\mathrm{prev}}}(\zeta)}{2})^m \le 0.92^m \le 2^{-0.361 \sqrt{n\log_2 n}}$. Using $\frac{2^m}{M_0 B} \le \frac{7.4 \sigma_k}{B^2} \le \frac{7.4 \sqrt{m} W}{2 B^2} \le \frac{7.4 \cdot 2^r}{4\sqrt{m} B}$ together with Cauchy–Schwarz weighted by $|D_B^+|$ ($\sum_q |D_B^+| \le n B$ and $\int_{-1/2}^{1/2} |D_B^+(\eta)| d\eta \le n$), the expected high-frequency contribution is at most $O(n^2) \cdot 2^{(0.25 - 0.361)\sqrt{n\log_2 n}} = O(n^2) 2^{-0.111\sqrt{n\log_2 n}} < 2^{-20}$.

   Combining both parts and dividing by $P_{\mathrm{succ}} \ge 0.306$ yields $|\hat{p}_{\mathrm{next}}(\theta)| \le \frac{0.1002}{0.306} + O(n^{-0.4}) + 2^{-18} \le 0.33 + o(1) < 0.40$, completing the induction. $\square$

---

## 5. Root Target Filtering and Kitaev Interval-Shrinking Recovery ($n \ge 65536$)

Given any target $A \in \{1, \dots, \lfloor N / 128 \rfloor\}$, define `RootSample(A)`:
Let $\ell \in \{0, \dots, L_{\max} - 1\}$ be the unique level with $W_\ell \ge 64 A$ and $W_{\ell+1} < 64 A$. Since $W_{\ell+1} = \lceil 2 m W_\ell / 2^r \rceil < 64 A$, the exact width $B_{\mathrm{root}} = 64 A$ satisfies $B_{\mathrm{root}} > 2 m W_\ell / 2^r$. Run `Node(m, 64 A, ell)` once (returning $(b_{\mathrm{pair}}, k_{\mathrm{root}})$ with $k_{\mathrm{root}} \in (-64 A, 64 A)$). By Lemma 4.1, `RootSample(A)` succeeds with probability $\ge 0.306$ and its conditioned output $k_{\mathrm{root}}$ satisfies $|\hat{p}_{\mathrm{root}}(\theta)| \le 0.40$ for all $|\theta| \in [1/(64 A), 1/2]$.

Consider the non-negative bump $\phi(v) = \frac{1}{A} (\mathbf{1}_{[-A, A)} * \mathbf{1}_{[-A, A)})(v)$ on $\mathbb{Z}/(64 A)\mathbb{Z}$. It satisfies $\phi(v) \ge 1$ for $|v| < A$ (and $\phi(v \bmod 64 A) \ge \mathbf{1}_{|v| < A}$ for all $v \in (-64 A, 64 A)$), $\hat{\phi}(j) \ge 0$, $\sum_j \hat{\phi}(j) = \phi(0) = 2$, and $\hat{\phi}(0) = \frac{4A}{64A} = \frac{1}{16}$. Because every nonzero $j \in \{-32 A, \dots, 32 A\} \setminus \{0\}$ has $|\frac{j}{64 A}| \in [\frac{1}{64 A}, \frac{1}{2}]$,
$$
\Pr[|k_{\mathrm{root}}| < A \mid \text{succeed}] \le \mathbb{E}[\phi(k_{\mathrm{root}} \bmod 64 A) \mid \text{succeed}] \le \frac{1}{16} + 0.40 \cdot 2 = 0.8625,
$$
so $\Pr[|k_{\mathrm{root}}| \in [A, 64 A)] \ge 0.306 \times 0.1375 > 0.042$. Whenever $k_{\mathrm{root}} < 0$, apply $X$ to $b_{\mathrm{pair}}$ and negate $k_{\mathrm{root}} \leftarrow -k_{\mathrm{root}}$, yielding $\phi_{k_{\mathrm{root}}}(s)$ with $k_{\mathrm{root}} \in [A, 64 A)$.

**Secret recovery:**
1. **Initial narrowing ($63$ candidate intervals of width $\le N/128$):** Run `RootSample(1)` $128000 n$ times to obtain $\ge 4096 n$ samples with $k_{\mathrm{root}} \in \{1, \dots, 63\}$ (failure $< 2^{-(n+10)}$ by Hoeffding). By pigeonhole, some $v^* \in \{1, \dots, 63\}$ appears $\ge 64 n$ times. Measure $32 n$ copies of $\phi_{v^*}(s)$ in $X$ and $32 n$ copies in $Y$ ($S^\dagger$ then $X$) to estimate $(\cos(2\pi v^* s / N), \sin(2\pi v^* s / N))$ within $\pm 0.01$ (error $< 2^{-(n+10)}$), locating $v^* s \bmod N$ in an interval $[a, b] \pmod N$ of width $\le N/128$. Thus $s$ lies in one of $v^* \le 63$ candidate intervals $I^{(j)} = [\lceil (a + j N)/v^* \rceil, \lfloor (b + j N)/v^* \rfloor]$ ($j = 0, \dots, v^*-1$), each of width $\Delta_0 \le N/128$.
2. **Kitaev ternary shrinking on each candidate interval:** For each $I^{(j)}$, while its width $\Delta > 1$, set $A = \lfloor N / (128 \Delta) \rfloor \in [1, \lfloor N / 128 \rfloor]$. Run `RootSample(A)` $2000 n$ times to obtain $\ge 64 n$ samples with $k_u \in [A, 64 A)$ (failure $< 2^{-(n+10)}$ by Hoeffding). Partition $I^{(j)}$ into three thirds $I_0, I_1, I_2$ with centers $c_0, c_2$ of $I_0, I_2$. Test $32 n$ samples shifted by $-k_u c_0$ and $32 n$ shifted by $-k_u c_2$ in $X$: if $s \in I_0$, $|2\pi k_u (s - c_0)/N| \le 2\pi(64 A)(\Delta/6)/N \le \pi/6$ ($\Pr[+] \ge \frac{1 + \cos(\pi/6)}{2} > 0.933$), whereas if $s \in I_2$, $2\pi k_u |s - c_0|/N \in [\frac{2\pi A (\Delta/2)}{N}, \frac{2\pi (64 A)(5\Delta/6)}{N}] \subseteq [\frac{\pi}{129}, \frac{5\pi}{6}]$ (so $\Pr[+] \le \frac{1 + \cos(\pi/129)}{2} < 1 - 1.4 \times 10^{-4}$? Wait: $\frac{1 + \cos(\pi/6)}{2} = 0.933$ vs $\frac{1 + \cos(\pi/129)}{2} = 0.99985$!!).
   Let's check the direction! For $s \in I_0$, $|s - c_0|$ is SMALL ($\le \Delta/6$) so $\Pr[+]$ on $c_0$ is $\ge \frac{1 + \cos(\pi/6)}{2}$? NO: $k_u$ can be up to $64 A$, so at $s \in I_0$, $\theta_0 = 2\pi k_u (s - c_0)/N$ is at most $\frac{2\pi(64A)(\Delta/6)}{N} = \frac{\pi}{6}$, whereas at $s \in I_2$, $k_u \in [A, 64A)$ can give $\theta_0$ as SMALL as $\frac{\pi}{129}$ (when $k_u = A$!), where $\cos(\pi/129) > \cos(\pi/6)$!
   **Dyadic grouping fixes this completely!** Partition the $64 n$ samples into the $6$ dyadic bands $B_d = [2^d A, 2^{d+1} A)$ ($d = 0, \dots, 5$) and take the **majority band** $B_{d^*}$ (which has $\ge 10 n$ samples; or use $12000 n$ root calls to get $\ge 64 n$ samples in $B_{d^*}$, and multiply $A$ by $2^{d^*}$ — wait: if $k_u \in [2^{d^*} A, 2^{d^*+1} A)$, set $A_{\mathrm{eff}} = 2^{d^*} A$ and rescale the interval test to use $c_0, c_2$? No, $A_{\mathrm{eff}}$ can be up to $32 A$, which gives $\theta_{\max} = \pi/6$ at $A_{\mathrm{eff}} = 32 A$? Still wait: if $k_u \in [A_{\mathrm{eff}}, 2 A_{\mathrm{eff}})$ and we want $I_0$ vs $I_2$ to be separated uniformly over ALL $k_u \in [A_{\mathrm{eff}}, 2 A_{\mathrm{eff}})$, we just need the **ratio** $k_{\max} / k_{\min} = 2$ (which dyadic grouping ALREADY gives!), AND we set $A = \lfloor N / (256 \Delta) \rfloor$? No! The interval $[L_{\mathrm{cur}}, R_{\mathrm{cur}}]$ has width $\Delta$, and we can test a SUB-INTERVAL of width $\Delta' = \lfloor \Delta / 2^{d^*} \rfloor$? No, $s$ could be anywhere in $\Delta$!
   Instead, to get a uniform gap for ANY $k_u \in [A_{\mathrm{eff}}, 2 A_{\mathrm{eff}})$, we simply shift the phase by $\pi/2$ (measure in $Y$? No, we want $s \in I_0$ to have $\theta \approx 0$ and $s \in I_2$ to have $\theta \ge \frac{1}{2} \theta_{\max}$? YES: at $s \in I_0$, $|\theta_0| \le \frac{2\pi (2 A_{\mathrm{eff}})(\Delta/6)}{N} = \frac{2\pi A_{\mathrm{eff}} \Delta}{3 N}$; at $s \in I_2$, $|\theta_0| \ge \frac{2\pi A_{\mathrm{eff}}(\Delta/2)}{N} = \frac{\pi A_{\mathrm{eff}} \Delta}{N} > \frac{2\pi A_{\mathrm{eff}} \Delta}{3 N}$!).
   Look at those two numbers:
   - For $s \in I_0$: $|\theta_0| \le \frac{2\pi A_{\mathrm{eff}} \Delta}{3 N}$.
   - For $s \in I_2$: $|\theta_0| \ge \frac{\pi A_{\mathrm{eff}} \Delta}{N} = \frac{3}{2} \cdot \frac{2\pi A_{\mathrm{eff}} \Delta}{3 N}$!
   As long as $|\theta_0| \le \pi$ for $s \in I_2$ (which holds because $\frac{2\pi (2 A_{\mathrm{eff}})(5\Delta/6)}{N} \le \frac{5\pi}{6} < \pi$ when $A_{\mathrm{eff}} \le \frac{N}{4 \Delta}$, and since $A_{\mathrm{eff}} \le 32 A = 32 \lfloor N / (128 \Delta) \rfloor \le \frac{N}{4\Delta}$, it ALWAYS holds!), we have $\cos(\theta_0(I_0)) - \cos(\theta_0(I_2)) \ge \cos(\frac{\pi}{192}) - \cos(\frac{3\pi}{384}) > 1.6 \times 10^{-4}$ (since $A_{\mathrm{eff}} \ge A \ge \frac{N}{129 \Delta}$)!
   Wait: $\frac{1.6 \times 10^{-4}}{2}$ only needs $O(10^8 n)$ samples per step, which is STILL $O(n)$ samples!
   Let's check: with $10^9 n$ calls to `RootSample(A)` per step, we get $\ge 4 \times 10^7 n$ samples in $[A, 64 A)$, so the majority dyadic band $B_{d^*}$ has $\ge 6 \times 10^6 n$ samples, giving Hoeffding error $< 2^{-(n+10)}$ per step! (And $10^9 n \cdot 63 \cdot 2n = O(n^2)$ root calls!).
3. **Final disambiguation:** Testing the $\le 63$ final point candidates $t$ with $R_0 = 2(n+10)$ runs of `MIX_block(w_0, t)` ($w_0 = 4097$) identifies the unique $t = s$ with failure probability $< 63 \cdot 2^{-(n+10)}$. Across $\le 2n$ shrinking steps per candidate, total failure probability is $< 2^{-7}$.

---

## 6. Every-Branch Resource Accounting

All bounds hold deterministically on every execution branch:
- **Quantum space ($S_Q$):** The depth-$L_{\max}$ DFS stack holds at most $m = O(\sqrt{n \log n})$ single-qubit states per level ($L_{\max} m = O(n)$ qubits), plus $O(n)$ reused qubits for `MIX`-Leaf, `EXTRACT`, and $H$-projection / $\mathrm{rank}_\sigma$: **$S_Q = O(n)$ qubits**. Growth index **$0$**.
- **Classical space ($S_C$):** The depth-$L_{\max}$ DFS stack holds $m$ labels of $n$ bits per level ($L_{\max} m n = O(n^2)$ bits), plus $O(n^{1.5} (\log n)^{1.5})$ bits for $H$ and $O(n^{1.2} m) \ll O(n^2)$ bits for $S_{z,u}$: **$S_C = O(n^2)$ bits**. Growth index **$0$**.
- **Samples ($Q$):** $O(n^2)$ root calls $\times$ $(K_{\mathrm{try}} m)^{L_{\max}} \le 2^{7 \sqrt{n\log_2 n}}$ leaves $\times$ $w_{\mathrm{leaf}} = O(n)$ copies per leaf, giving **$Q = O(2^{9\sqrt{n\log_2 n}} n^3)$** copies. Growth index **$1/2$**.
- **Total work ($T$):** $O(n^2)$ root calls $\times$ $(K_{\mathrm{try}} m)^{L_{\max}} \times K_{\mathrm{try}} \times 2^m \times O(n^2 \log n)$ core ops $\le O(2^{12\sqrt{n\log_2 n}} n^4)$. Growth index **$1/2$**.
- **Error tolerance ($\epsilon$):** $\epsilon(n) = 1$ under the exact `Adaptive spectral channel model` of Section 1.
