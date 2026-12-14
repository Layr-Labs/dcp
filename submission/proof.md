# RandomCode-LinearQ-MIX: O(n) samples, O(n) qubits, O(n^2) classical space, O(2^((1/2) n) n^3) work, and tolerance 1

## 0. Joint Theorem

For every integer $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$, set $n = \lceil \log_2 N \rceil$. The single self-contained algorithm `RandomCode-LinearQ-MIX` below recovers the entire secret $s \bmod N$ with unconditional probability at least $1 - 2^{-7} > 2/3$ under every provider of the `Adaptive spectral channel model` (Section 1) with unheralded fractional error tolerance $\epsilon(n) = 1$ (including the clean problem). Simultaneously, on **every** execution branch (including all failures, restarts, and aborts), it satisfies:

$$
T(N, s) = O\!\left(2^{(1/2) n} n^3\right), \quad
S_C(N, s) = O(n^2)\text{ bits}, \quad
S_Q(N, s) = O(n)\text{ qubits}, \quad
Q(N, s) = O(n)\text{ copies},
$$

with exact growth indices $[1, 0, 0, 0]$ and absolute outside constants independent of $N$, $s$, and outcomes.

---

## 1. Adaptive Spectral Channel Model (Exact Error-Model Specification)

Adaptive spectral channel model, valid for every $N \ge 2$ and $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_y \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s$ be the span of the orthonormal vectors $v_k(s) = \phi_k(s) \otimes \chi_k$. Before each acquisition the provider may process or measure its private quantum memory and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory the output copy marginal $\sigma_\tau$ is supported on $V_s$. Its diagonal law $p_\tau(k) = \langle v_k | \sigma_\tau | v_k \rangle$ satisfies $|\sum_k p_\tau(k) \omega^{jk}| \le 1 - 2^{-10}$ simultaneously for every nonzero character $j$ modulo $N$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise. The guarantee applies to every such provider, including the clean problem.

---

## 2. Uniform Spectral Readout, Shift Transform, and Latent-Label Dephasing

**Candidate shift (`Shift_t`).** Given $t \in \{0, \dots, N-1\}$, define the unitary `Shift_t` on the $(n+1)$-qubit copy register by mapping $|0, y\rangle \mapsto |0, y\rangle$ and $|1, y\rangle \mapsto |1, (y - t) \bmod N\rangle$ for $0 \le y < N$ (extended by the identity on $y \in [N, 2^n)$). Since $\frac{1}{\sqrt{2}}(|0, y\rangle + |1, (y + s) \bmod N\rangle) \mapsto \frac{1}{\sqrt{2}}(|0, y\rangle + |1, (y + s - t) \bmod N\rangle)$, `Shift_t` maps $V_s$ unitarily onto $V_{(s - t) \bmod N}$, preserving each $\chi_k$ and mapping $\phi_k(s) \mapsto \phi_k((s - t) \bmod N)$. Thus it preserves the diagonal law $p_\tau(k)$ and spectral gap $|\sum_k p_\tau(k) \omega^{jk}| \le 1 - 2^{-10}$ identically. It takes $O(n)$ reversible Boolean gates and $O(n)$ ancilla qubits.

**Uniform spectral readout (`EXTRACT`).** Use binary-register phase estimation of the padded modular decrement $U|y\rangle = |y-1 \bmod N\rangle$ (extended by the identity on $[N, 2^n)$). Given a cap $M_{\mathrm{pe}}$ on the total number of spectral readouts, set $d = n + \lceil \log_2(M_{\mathrm{pe}} + 2) \rceil + 16$ and $M = 2^d$. Prepare a uniform control of $d$ qubits, apply controlled modular subtractions by $2^r \bmod N$ on the $n$-qubit data register ($r = 0, \dots, d-1$), apply the inverse binary Fourier transform on the control, and measure its integer $y \in \{0, \dots, M-1\}$. Output $k = \lfloor N y / M \rceil \bmod N$ (fixed deterministic tie-breaking).

- **Phase-estimation error.** On an eigenvector $\chi_k$ of eigenvalue $\omega^k$, the probability of outcome $y$ at circular distance $v > 0$ from $Mk/N$ is at most $1/(4v^2)$. Wrong rounding requires $v \ge M/(2N)$, giving failure probability at most $1/(2(\lfloor M/(2N) \rfloor - 1)) < 1/(2^{14}(M_{\mathrm{pe}} + 2))$.
- **Clifford+T synthesis.** Approximate each controlled Fourier rotation up to global phase within operator error $2^{-16}/((M_{\mathrm{pe}} + 1)d^2)$ via constructive Solovay–Kitaev synthesis (Dawson–Nielsen, arXiv:quant-ph/0505030) in $\mathrm{poly}(\log(M_{\mathrm{pe}} + 2))$ classical work per rotation. Across at most $M_{\mathrm{pe}}$ readouts, total probability shift from synthesis is at most $2^{-14}$, and total wrong-report probability is at most $2^{-14}$.
- **Latent-label dephasing.** For every fixed transcript of the $d$-qubit control measurement, the Kraus operators on the $n$-qubit data register are diagonal in the orthonormal basis $\{\chi_k\}$. When the $n$-qubit data register is reset/discarded after the readout, all off-diagonal terms $|v_k\rangle\langle v_\ell|$ ($k \neq \ell$) vanish. By induction across sequential raw acquisitions $i = 1, \dots, m$, conditioned on the complete latent-label and readout history, the retained row qubits $q_1, \dots, q_i$ are in exact product state $\bigotimes_{r=1}^i \phi_{k_r}(s')$ (with $s' = s$ when no shift is applied, or $s' = (s - t) \bmod N$ under `Shift_t`), and the next latent label $k_i$ satisfies
  $$
  \left|\mathbb{E}\!\left[\omega^{j k_i} \mid \text{earlier}\right]\right| \le 1 - \delta, \qquad \delta = 2^{-10},
  $$
  simultaneously for every nonzero $j \in \{1, \dots, N-1\}$.

**Lemma 2.1 (Adaptive spectral concentration).** Let $k_1, \dots, k_w$ be any sequence of $w$ consecutive latent labels produced under the adaptive spectral channel model. For each nonzero $j \in \{1, \dots, N-1\}$ and $i \in \{1, \dots, w\}$, define $D_i(j) = (1 - \mathrm{Re}(\omega^{j k_i})) / 2 \in [0, 1]$. Then:
$$
\Pr\!\left[\exists j \in \{1, \dots, N-1\} : \sum_{i=1}^w D_i(j) < \frac{w \delta}{4}\right] \le (N - 1) \exp\!\left(-\frac{w \delta}{16}\right).
$$
*Proof.* Fix $j \in \{1, \dots, N-1\}$. Conditioned on all earlier latent labels and readout outcomes, $\mathbb{E}[D_i(j) \mid \text{earlier}] = (1 - \mathrm{Re}(\mathbb{E}[\omega^{j k_i} \mid \text{earlier}]))/2 \ge \delta/2$. By convexity of $x \mapsto e^{-t x}$ on $[0, 1]$ with $t = \ln 2$,
$$
\mathbb{E}\!\left[e^{-t D_i(j)} \mid \text{earlier}\right] \le 1 - (1 - e^{-t})\frac{\delta}{2} = 1 - \frac{\delta}{4} \le \exp\!\left(-\frac{\delta}{4}\right).
$$
Iterating conditional expectations from $i = w$ down to $1$ gives $\mathbb{E}[\exp(-t \sum_{i=1}^w D_i(j))] \le \exp(-w \delta / 4)$. By Markov's inequality,
$$
\Pr\!\left[\sum_{i=1}^w D_i(j) < \frac{w \delta}{4}\right] \le \exp\!\left(\frac{t w \delta}{4} - \frac{w \delta}{4}\right) = \exp\!\left(-\frac{(1 - \ln 2) w \delta}{4}\right) \le \exp\!\left(-\frac{w \delta}{16}\right),
$$
since $(1 - \ln 2)/4 > 1/16$. Union-bounding over all $N - 1$ nonzero characters $j$ completes the proof. QED.

---

## 3. Finite Branch ($n < 64$)

For $n < 64$ ($N < 2^{64}$), set $L = \lceil \log_2(N(n+10) + 2) \rceil$, $w = 65536 (n + L + 32) = O(1)$, and $M_{\mathrm{pe}} = w N (n + 10) = O(1)$. For each candidate $t \in \{0, \dots, N-1\}$ and each of $n + 10$ independent tests:
1. Acquire $w$ raw copies sequentially. On each copy $i = 1, \dots, w$, immediately apply `Shift_t` to the $(n+1)$-qubit raw register, run `EXTRACT` on its $n$-qubit data register (discarding/resetting the $n$ data qubits and discarding the label $k_i$), and retain only the single control/row qubit $q_i$.
2. After all $w$ copies are acquired, draw $w - 1$ fresh private fair classical bits $b_2, \dots, b_w \in \{0, 1\}$. For $i = 2, \dots, w$: if $b_i = 1$, apply $\mathrm{CNOT}(q_1 \to q_i)$ and measure $q_i$ in the $Z$-basis (discarding $q_i$); if $b_i = 0$, discard $q_i$ untouched.
3. Measure $q_1$ in the $X$-basis; reject $t$ if any of the $n + 10$ tests yields $|-\rangle$. Output the least unrejected $t$ (or $0$ if all are rejected).

**Correctness ($n < 64$).** Couple to the ideal readout transcript where `EXTRACT` causes zero error (total coupling distance $\le 2^{-13}$ by Section 2). Under `Shift_t`, each retained qubit is $q_i = \phi_{k_i}((s - t) \bmod N)$.
- If $t = s$, then $(s - t) \bmod N = 0$, so every $\phi_{k_i}(0) = |+\rangle$. Since $\mathrm{CNOT}(|+\rangle \otimes |+\rangle) = |+\rangle \otimes |+\rangle$, every test leaves $q_1 = |+\rangle$ and yields $|+\rangle$ with probability $1$. Thus $t = s$ is never rejected in the ideal-readout coupling.
- If $t \neq s$, then $s' = (s - t) \bmod N \neq 0$. Conditioned on $(k_1, \dots, k_w)$, each included CNOT+$Z$ step yields outcomes $0$ (sum) and $1$ (difference) with exact probability $1/2$ each, leaving $q_1 = \phi_K(s')$ where $K = k_1 + \sum_{i=2}^w E_i k_i \bmod N$ and $E_2, \dots, E_w$ are independent with $\Pr[E_i = 0] = 1/2$, $\Pr[E_i = \pm 1] = 1/4$. For any nonzero $j \bmod N$, $\mathbb{E}[\omega^{j E_i k_i} \mid k_1, \dots, k_w] = \frac{1}{2} + \frac{1}{2}\mathrm{Re}(\omega^{j k_i}) = 1 - D_i(j)$. On the good event $\sum_{i=1}^w D_i(j) \ge w \delta / 4$, we have $\sum_{i=2}^w D_i(j) \ge w \delta / 4 - 1$, so $|\mathbb{E}[\omega^{j K} \mid k_1, \dots, k_w]| = \prod_{i=2}^w (1 - D_i(j)) \le \exp(1 - w \delta / 4)$. By finite Fourier inversion on $\mathbb{Z}/N\mathbb{Z}$ and Lemma 2.1, the TV distance between $K$ and uniform $U \sim \mathrm{Unif}(\mathbb{Z}/N\mathbb{Z})$ is at most $(N - 1)(\frac{1}{2}\exp(1 - w\delta/4) + \exp(-w\delta/16)) \le 2^{-(L + 32)}$. Since $\Pr[X\text{-meas of }\phi_U(s') = |+\rangle] = 1/2$ for $s' \neq 0$, each test passes with probability at most $1/2 + 2^{-(L+32)} < 1/2 + 2^{-32}$, and all $n + 10$ tests pass with probability at most $2^{-(n + 9)}$.

Union-bounding over $t \neq s$ and adding the readout coupling error gives failure probability at most $N \cdot 2^{-(n+9)} + 2^{-13} < 2^{-7}$. Resources on $n < 64$ are $Q = O(1)$, $S_Q = O(1)$, $S_C = O(1)$, $T = O(1)$.

---

## 4. Acquisition, Random Linear Coset Projection, and Second-Moment Bound ($n \ge 64$)

Assume $n \ge 64$, and set:
$$
k = n + 10 \ge 74, \qquad m = 32768\, k = 2^{15} (n + 10) = O(n), \qquad M_{\mathrm{pe}} = m + 1.
$$
Execute the following steps:
1. **Sequential acquisition and streaming readout.** Acquire $m$ raw copies sequentially. On each copy $i = 1, \dots, m$, immediately run `EXTRACT` on its $n$-qubit data register (obtaining classical label $k_i \in \{0, \dots, N-1\}$), reset/release the $n$ data qubits (reusing them for the next copy), and store the single row qubit $q_i$ in an $m$-qubit register.
2. **Random linear code generation.** After all $m$ copies are acquired, draw a uniformly random binary matrix $G \sim \mathrm{Unif}(\mathbb{F}_2^{m \times k})$ using private solver randomness ($m k = O(n^2)$ bits). Using Gaussian elimination over $\mathbb{F}_2$ ($O(m^2) = O(n^2)$ classical bits, $O(m^3) = O(n^3)$ bit operations), verify $\mathrm{rank}_{\mathbb{F}_2}(G) = k$. If $\mathrm{rank}_{\mathbb{F}_2}(G) < k$, output $0$ and abort. Otherwise, extend $G$ to an invertible matrix $M = [G \mid B] \in \mathrm{GL}_m(\mathbb{F}_2)$ and record the elementary row-operation circuit (at most $m^2$ CNOTs and SWAPs) implementing $M^{-1}$.
3. **In-place coset projection.** Apply the $O(m^2)$-gate CNOT/SWAP circuit for $M^{-1}$ in place on $|q_1 \dots q_m\rangle$, and measure the last $m - k$ qubits in the $Z$-basis to obtain $c' \in \{0, 1\}^{m-k}$. Compute $c = M(0^k, c')^T \in \{0, 1\}^m$.

In the coupled latent-label transcript (error $\le 2^{-14}$ from `EXTRACT` on $m + 1$ calls), the first $k$ qubits hold the exact state
$$
|\Psi_c\rangle = 2^{-k/2} \sum_{u \in \{0, 1\}^k} \omega^{-s F_c(u)} |u\rangle, \qquad F_c(u) = \sum_{i=1}^m k_i (c \oplus G u)_i \bmod N.
$$
For $z \in \mathbb{Z}/N\mathbb{Z}$, let $m_z(G, c) = |\{u \in \{0, 1\}^k : F_c(u) = z\}|$ and $\mu = 2^k / N \in [2^{10}, 2^{11})$.

**Lemma 4.1 (Rank probability and adaptive second-moment bound).** Under any provider of Section 1:
1. $\Pr[\mathrm{rank}_{\mathbb{F}_2}(G) < k] < 2^{-(m - k)}$ (with $m - k = (2^{15} - 1)k > 2^{14} k$).
2. Let $\mathcal{G}_{\mathrm{spec}}$ be the event that $\sum_{i=1}^m D_i(j) \ge m \delta / 4$ for every nonzero $j \in \{1, \dots, N-1\}$. By Lemma 2.1 with $w = m = 2^{15}(n+10)$ and $\delta = 2^{-10}$, we have $m \delta / 16 = 2(n+10)$, so $\Pr[\neg \mathcal{G}_{\mathrm{spec}}] \le 2^n e^{-2(n+10)} < 2^{-84}$.
3. Conditioned on any fixed $(k_1, \dots, k_m) \in \mathcal{G}_{\mathrm{spec}}$, taking expectation over the uniform matrix $G \sim \mathrm{Unif}(\mathbb{F}_2^{m \times k})$ (conditioned on $\mathrm{rank}(G) = k$) and the quantum syndrome outcome $c'$:
$$
\mathbb{E}_{G, c'}\!\left[\frac{1}{N} \sum_{z=0}^{N-1} m_z(G, c)^2 \;\middle|\; \mathrm{rank}(G) = k,\, k_1, \dots, k_m\right] \le \mu^2 \left(1 + 2^{-2k}\right) + \mu.
$$

*Proof.* Before $M^{-1}$, the $m$-qubit register $\bigotimes_{i=1}^m \phi_{k_i}(s)$ has uniform amplitude modulus $2^{-m/2}$ on every $|x\rangle \in \{0, 1\}^m$. Since $M^{-1}$ is a bijection on $\{0, 1\}^m$, every coset $C = c \oplus \mathrm{Im}(G) \in \mathbb{F}_2^m / \mathrm{Im}(G)$ is measured with exact probability $2^k / 2^m = 2^{-(m-k)}$. Because every coset has size $2^k$ and $\sum_z m_z(G, c)^2$ depends only on the coset $c \oplus \mathrm{Im}(G)$, the distribution of the random coset induced by measuring $c'$ is **identical** to drawing $c \sim \mathrm{Unif}(\{0, 1\}^m)$ independently of $G$ and taking $c \oplus \mathrm{Im}(G)$. Since $m_z^2 \ge 0$ and $\Pr[\mathrm{rank}(G) = k] > 1 - 2^{-(m - k)}$,
$$
\mathbb{E}_{G, c'}\!\left[\frac{1}{N}\sum_{z=0}^{N-1} m_z^2 \;\middle|\; \mathrm{rank}(G) = k,\, k\right]
\le \frac{1}{1 - 2^{-(m - k)}} \mathbb{E}_{G \sim \mathrm{Unif}(\mathbb{F}_2^{m \times k}),\, c \sim \mathrm{Unif}(\{0, 1\}^m)}\!\left[\frac{1}{N}\sum_{z=0}^{N-1} m_z(G, c)^2 \;\middle|\; k\right].
$$
Expanding the second moment,
$$
\frac{1}{N}\sum_{z=0}^{N-1} m_z(G, c)^2 = \frac{1}{N} \sum_{u, u' \in \{0, 1\}^k} \mathbf{1}\!\left[\sum_{i=1}^m k_i ((c \oplus G u)_i - (c \oplus G u')_i) \equiv 0 \pmod N\right].
$$
The diagonal $u = u'$ contributes $2^k / N = \mu$. Fix any distinct $u \neq u' \in \{0, 1\}^k$, and set $x = c \oplus G u$, $x' = c \oplus G u' = x \oplus G(u \oplus u')$, and $d_i = x_i - x'_i \in \{-1, 0, +1\}$. Because $c \sim \mathrm{Unif}(\{0, 1\}^m)$ is independent of $G$ and $u \oplus u' \neq 0$, $x$ and $G(u \oplus u')$ are independent uniform vectors in $\{0, 1\}^m$. Hence $(x, x')$ is uniform on $\{0, 1\}^m \times \{0, 1\}^m$, so $d_1, \dots, d_m$ are i.i.d. with $\Pr[d_i = 0] = 1/2$ and $\Pr[d_i = +1] = \Pr[d_i = -1] = 1/4$. By finite Fourier inversion on $\mathbb{Z}/N\mathbb{Z}$ and independence across $i = 1, \dots, m$,
$$
\Pr_{G, c}\!\left[\sum_{i=1}^m k_i d_i \equiv 0 \pmod N\right]
= \frac{1}{N} + \frac{1}{N}\sum_{j=1}^{N-1} \prod_{i=1}^m \left(\frac{1}{2} + \frac{1}{2}\mathrm{Re}(\omega^{j k_i})\right)
= \frac{1}{N} + \frac{1}{N}\sum_{j=1}^{N-1} \prod_{i=1}^m (1 - D_i(j)).
$$
On $(k_1, \dots, k_m) \in \mathcal{G}_{\mathrm{spec}}$, $\prod_{i=1}^m (1 - D_i(j)) \le \exp(-\sum_{i=1}^m D_i(j)) \le \exp(-m \delta / 4) = \exp(-8 k)$. Summing over all $2^k(2^k - 1)$ pairs $u \neq u'$ gives at most $\mu^2(1 + N e^{-8k}) \le \mu^2(1 + 2^{-3k})$. Multiplying by $(1 - 2^{-(m - k)})^{-1} < 1 + 2^{-(m - k) + 1}$ preserves $\le \mu^2(1 + 2^{-2k}) + \mu$ for all $k \ge 74$. QED.

---

## 5. Self-Contained Coherent Grover Rank-Erasure Decoder ($n \ge 64$)

Set the listing cap $H = 2^{20}$ (an absolute constant) and $J = 2^{\lceil k/2 \rceil + 2}$. Starting from $|\Psi_c\rangle = 2^{-k/2} \sum_{u \in \{0, 1\}^k} \omega^{-s F_c(u)} |u\rangle$:
1. **Compute $z = F_c(u)$.** Reversibly compute $z = F_c(u) \in \{0, \dots, N-1\}$ into an $n$-qubit register $|z\rangle$ using $O(m n) = O(n^2)$ gates and $O(n)$ ancilla qubits, yielding $2^{-k/2}\sum_{z: m_z > 0} \omega^{-s z} |z\rangle \sum_{u \in S_z} |u\rangle$, where $S_z = \{u \in \{0, 1\}^k : F_c(u) = z\}$.
2. **Coherent Grover listing ($U_{\mathrm{list}}$).** Draw classical random iteration counts $j_{t, \ell} \sim \mathrm{Unif}(\{0, \dots, J-1\})$ independently for $t = 1, \dots, H + 1$ and $\ell = 1, \dots, 512$ (a total of $512(H+1) = O(1)$ integers of $O(n)$ bits). Allocate $H + 1$ slot registers $|w_1, \dots, w_{H+1}\rangle$ (each $k$ qubits plus a $1$-bit occupied flag, initialized to $0$) and $512(H+1)$ trial registers $|v_{t, \ell}\rangle$ ($k$ qubits each), totaling $O(H k) = O(n)$ qubits. Controlled only on $|z\rangle$ (without touching $|u\rangle$), for $t = 1, \dots, H + 1$:
   - For each $\ell = 1, \dots, 512$, run $j_{t, \ell}$ standard Grover iterations on $|v_{t, \ell}\rangle$ starting from $|+\rangle^{\otimes k}$, with the phase oracle marking $v \in \{0, 1\}^k$ iff $F_c(v) = z$ and $v \notin \{w_1, \dots, w_{t-1}\}$ (for occupied prior slots).
   - Coherently find the least $\ell$ such that $F_c(v_{t, \ell}) = z$ and $v_{t, \ell} \notin \{w_1, \dots, w_{t-1}\}$; if found, XOR $v_{t, \ell}$ into $w_t$ and set slot $t$'s occupied flag to $1$.
3. **Heavy-fiber detection, sorting, and rank erasure.**
   - Set a $1$-bit heavy flag $f = 1$ iff slot $H + 1$ is occupied (indicating $m_z > H$); otherwise $f = 0$ and the number of occupied slots is $\tilde{m}_z \in \{0, \dots, H\}$.
   - Conditioned on $f = 0$, apply a reversible sorting network ($O(H^2 k) = O(n)$ gates) to sort $(w_1, \dots, w_{\tilde{m}_z})$ in ascending order. Coherently find the unique index $r \in \{0, \dots, \tilde{m}_z - 1\}$ with $w_{r+1} = u$ (if present), write $r$ into a $20$-qubit rank register $|r\rangle$, copy $\tilde{m}_z$ into a $21$-qubit register $|\tilde{m}_z\rangle$, and XOR $w_{r+1}$ into $|u\rangle$ (erasing $|u\rangle \mapsto |0^k\rangle$ when $u \in \{w_1, \dots, w_{\tilde{m}_z}\}$).
   - Apply $U_{\mathrm{list}}^\dagger$ (together with the inverse of the sorting network) on the listing/trial scratch registers, leaving $|z\rangle |u\rangle |r\rangle |\tilde{m}_z\rangle |f\rangle$ untouched.
   - For each $m \in \{2, \dots, H\}$, define the exact $20$-qubit Householder reflection $V_m^{\mathrm{exact}} = I - 2|w_m\rangle\langle w_m|$ where $|\psi_m\rangle = m^{-1/2}\sum_{r=0}^{m-1}|r\rangle$ and $|w_m\rangle = (|0^{20}\rangle - |\psi_m\rangle)/\sqrt{2 - 2m^{-1/2}}$ (so $V_m^{\mathrm{exact}}|\psi_m\rangle = |0^{20}\rangle$), and set $V_1^{\mathrm{exact}} = I$. Decompose each $V_m^{\mathrm{exact}}$ into single-qubit gates and CNOTs and synthesize a finite Clifford+T circuit $\widetilde{V}_m$ via constructive Solovay–Kitaev (Dawson–Nielsen, arXiv:quant-ph/0505030) within operator-norm error $\|\widetilde{V}_m - V_m^{\mathrm{exact}}\|_{\mathrm{op}} \le 2^{-30}$ (a fixed finite classical computation of $O(1)$ time and $O(1)$ Clifford+T gates since $H = 2^{20}$ is an absolute constant). Controlled on $f = 0$ and $|\tilde{m}_z\rangle$ ($1 \le \tilde{m}_z \le H$), apply $\widetilde{V}_{\tilde{m}_z}$ on $|r\rangle$.
4. **Uncompute $|\tilde{m}_z\rangle$ and $|f\rangle$.** Run $U_{\mathrm{list}}$ on $|z\rangle |0^{\mathrm{list}}\rangle$ a second time (reusing the same $O(Hk)$ scratch registers), XOR the heavy flag (slot $H+1$ occupied) into $|f\rangle$ and (when slot $H+1$ is empty) XOR the occupied-slot count into $|\tilde{m}_z\rangle$, and then apply $U_{\mathrm{list}}^\dagger$. For every $z \in B^c$, this uncomputes both $|\tilde{m}_z\rangle$ and $|f\rangle$ back to $|0^{21}\rangle |0\rangle$, disentangling all ancilla registers from $|z\rangle$.
5. **Final readout.** Apply `EXTRACT` (Section 2, cap $M_{\mathrm{pe}} = m + 1$) to the $n$-qubit register $|z\rangle$, obtaining $\hat{z} \in \{0, \dots, N-1\}$, and output $\hat{s} = (-\hat{z}) \bmod N$.

**Lemma 5.1 (Coherent listing and uncomputation error).** For every fixed $z$ with $1 \le m_z \le H$, write $U_{\mathrm{list}} |z\rangle |0^{\mathrm{list}}\rangle = |z\rangle (|\mathrm{good}_z\rangle + |\mathrm{bad}_z\rangle)$, where $|\mathrm{good}_z\rangle$ is the projection onto branches where slots $1, \dots, m_z$ contain all $m_z$ elements of $S_z$, slot $H+1$ is empty ($f = 0$), and $\tilde{m}_z = m_z$. Then $\mathbb{E}_{j}[\|\,|\mathrm{bad}_z\rangle\,\|^2] \le H (7/8)^{512} < 2^{-78}$. Consequently, the state $|\Phi_{\mathrm{actual}}\rangle$ after Step 4 satisfies
$$
\mathbb{E}_{j}\!\left[\left\|\, |\Phi_{\mathrm{actual}}\rangle - |\Phi_{\mathrm{ideal}}\rangle \,\right\|\right] \le 2^{-37} + 2^{-30} < 2^{-29},
$$
where $|\Phi_{\mathrm{ideal}}\rangle$ maps every $z \in B^c = \{z : 1 \le m_z \le H\}$ to $\sqrt{m_z / 2^k}\, \omega^{-s z} |z\rangle |0^{\mathrm{all}} \rangle$ (with $|0^{\mathrm{all}}\rangle = |0^k\rangle |0^{20}\rangle |0^{21}\rangle |0\rangle |0^{\mathrm{list}}\rangle$ identical for all $z \in B^c$), and maps every $z \in B = \{z : m_z > H\}$ to a state with norm at most $\sqrt{m_z / 2^k}$ on $|z\rangle$.

*Proof.* At slot $t \le m_z$, conditioned on any valid prefix $(w_1, \dots, w_{t-1})$ of $t-1$ distinct elements of $S_z$, the remaining unmarked set $R_t(z) = S_z \setminus \{w_1, \dots, w_{t-1}\}$ has size $r_t = m_z - t + 1 \in [1, H]$. Thus $\sin\theta_t = \sqrt{r_t / 2^k} \in [2^{-k/2}, 2^{10 - k/2}]$ and $\sin(2\theta_t) \ge \theta_t \ge 2^{-k/2}$ (since $k \ge 74$). For $j_{t,\ell} \sim \mathrm{Unif}(\{0, \dots, J-1\})$ with $J = 2^{\lceil k/2 \rceil + 2} \ge 4 \cdot 2^{k/2}$,
$$
\mathbb{E}_{j_{t,\ell}}\!\left[\sin^2((2 j_{t,\ell} + 1)\theta_t)\right]
= \frac{1}{2} - \frac{\sin(4 J \theta_t)}{4 J \sin(2\theta_t)} \ge \frac{1}{2} - \frac{1}{16} > \frac{1}{8}.
$$
The squared norm of the branch where all $512$ trials at slot $t$ fail to hit $R_t(z)$ has expectation $\prod_{\ell=1}^{512} (1 - \mathbb{E}[\sin^2((2j_{t,\ell}+1)\theta_t)]) \le (7/8)^{512} < 2^{-98}$. Union-bounding over $t = 1, \dots, m_z \le H$ gives $\mathbb{E}_j[\||\mathrm{bad}_z\rangle\|^2] \le H \cdot 2^{-98} = 2^{-78}$.

Because $|\mathrm{good}_z\rangle$ has the exact sorted list of $S_z$, Step 3 maps $2^{-k/2} \sum_{u \in S_z} |z, u\rangle |\mathrm{good}_z\rangle$ to $\sqrt{m_z/2^k} |z, 0^k, 0^{20}, m_z, 0\rangle |\mathrm{good}_z\rangle$ (up to $|\mathrm{bad}_z\rangle$ norm), and applying $U_{\mathrm{list}}^\dagger$ maps $|\mathrm{good}_z\rangle = U_{\mathrm{list}}|z, 0^{\mathrm{list}}\rangle - |\mathrm{bad}_z\rangle$ to $|z, 0^{\mathrm{list}}\rangle - U_{\mathrm{list}}^\dagger |\mathrm{bad}_z\rangle$. By triangle inequality, Step 3 contributes Euclidean distance at most $2 \sqrt{\sum_{z \in B^c} (m_z/2^k)\||\mathrm{bad}_z\rangle\|^2}$, and Step 4's second $U_{\mathrm{list}}$ + uncomputation contributes at most another $2 \sqrt{\sum_{z \in B^c} (m_z/2^k)\||\mathrm{bad}_z\rangle\|^2}$, whose sum has expectation over $j$ at most $4 \cdot 2^{-39} = 2^{-37}$ by Jensen's inequality. Replacing the ideal block-diagonal unitary $V_{\mathrm{ctrl}}^{\mathrm{exact}} = \sum_{m=1}^H |m\rangle\langle m| \otimes V_m^{\mathrm{exact}}$ by its Solovay–Kitaev Clifford+T approximation $\widetilde{V}_{\mathrm{ctrl}} = \sum_{m=1}^H |m\rangle\langle m| \otimes \widetilde{V}_m$ adds at most $\max_{1 \le m \le H} \|\widetilde{V}_m - V_m^{\mathrm{exact}}\|_{\mathrm{op}} \le 2^{-30}$ to the Euclidean state error, giving total error at most $2^{-37} + 2^{-30} < 2^{-29}$. QED.

**Theorem 5.2 (Unconditional success probability on $n \ge 64$).**
Let $|\chi_{-s}\rangle = N^{-1/2}\sum_{z=0}^{N-1} \omega^{-s z} |z\rangle$. Since all ancilla registers of $|\Phi_{\mathrm{ideal}}\rangle$ are in the identical state $|0^{\mathrm{all}}\rangle$ for every $z \in B^c$, projecting $|\Phi_{\mathrm{ideal}}\rangle$ onto $|\chi_{-s}\rangle \otimes |0^{\mathrm{all}}\rangle$ (whose squared modulus is a lower bound on the probability that `EXTRACT` on $|z\rangle$ outputs $-s$) yields
$$
\left|\langle \chi_{-s}, 0^{\mathrm{all}} | \Phi_{\mathrm{ideal}} \rangle\right|
\ge \frac{1}{\sqrt{N \cdot 2^k}} \sum_{z \in B^c} \sqrt{m_z} - \frac{1}{\sqrt{N \cdot 2^k}} \sum_{z \in B} \sqrt{m_z}
= \frac{1}{\sqrt{\mu}} E_z[\sqrt{m_z}] - \frac{2}{\sqrt{\mu}} \frac{1}{N} \sum_{z \in B} \sqrt{m_z}.
$$
By Cauchy–Schwarz and Markov's inequality ($|B|/N \le \mu p_B / H$, where $p_B = 2^{-k} \sum_{z \in B} m_z$),
$$
\frac{1}{\sqrt{\mu}} \frac{1}{N} \sum_{z \in B} \sqrt{m_z}
\le \frac{1}{\sqrt{\mu}} \sqrt{\frac{|B|}{N} \cdot \mu p_B}
\le \frac{1}{\sqrt{\mu}} \sqrt{\frac{\mu p_B}{H} \cdot \mu p_B}
= \sqrt{\frac{\mu}{H}}\, p_B.
$$
Setting $P_b = (E_z \sqrt{m_z})^2 / \mu \in [0, 1]$, we obtain success probability at least $(\sqrt{P_b} - 2\sqrt{\mu/H}\, p_B)^2 \ge P_b - 4\sqrt{\mu/H}\, p_B$ on $|\Phi_{\mathrm{ideal}}\rangle$.
- By Hölder's inequality $\mu \le (E_z \sqrt{m_z})^{2/3} (E_z m_z^2)^{1/3}$, $P_b \ge \mu^2 / E_z[m_z^2]$. By Jensen's inequality on $x \mapsto \mu^2 / x$ and Lemma 4.1 (with $\mu \in [2^{10}, 2^{11})$),
  $$
  \mathbb{E}[P_b \mid \mathrm{rank}(G)=k, \mathcal{G}_{\mathrm{spec}}] \ge \frac{\mu^2}{\mu^2(1 + 2^{-2k}) + \mu} = \frac{\mu}{\mu + 1 + \mu 2^{-2k}} > 1 - 2^{-9}.
  $$
- Also $\mathbb{E}[p_B \mid \mathrm{rank}(G)=k, \mathcal{G}_{\mathrm{spec}}] \le \mathbb{E}[E_z m_z^2]/(\mu H) \le (\mu + 2)/H < 2^{-8}$, so $\mathbb{E}[4\sqrt{\mu/H}\, p_B] \le 4\sqrt{2^{-9}} \cdot 2^{-8} < 2^{-10}$.
- Adding the uncomputation and Solovay–Kitaev synthesis shift $2\mathbb{E}[\|\,|\Phi_{\mathrm{actual}}\rangle - |\Phi_{\mathrm{ideal}}\rangle\,\|] < 2^{-28}$ (Lemma 5.1), the readout coupling error $2^{-13}$ (Section 2), $\Pr[\mathrm{rank}(G) < k] < 2^{-(m - k)}$, and $\Pr[\neg \mathcal{G}_{\mathrm{spec}}] < 2^{-84}$, total failure probability is at most $2^{-9} + 2^{-10} + 2^{-13} + 2^{-28} + 2^{-84} < 2^{-8} < 2^{-7}$. Thus unconditional recovery probability exceeds $1 - 2^{-7} > 2/3$.

---

## 6. Every-Branch Resource Accounting

All bounds hold deterministically on every execution branch:
- **Samples ($Q$):** $Q = m = 32768(n + 10) = O(n)$ on $n \ge 64$, and $O(1)$ on $n < 64$. Growth index **$0$**.
- **Quantum space ($S_Q$):** $m = O(n)$ row qubits, $O(n)$ reused `EXTRACT` qubits, and $O(H k) = O(n)$ reversible listing/sorting/arithmetic scratch qubits: $S_Q = O(n)$ qubits. Growth index **$0$**.
- **Classical space ($S_C$):** $m$ labels of $n$ bits ($O(n^2)$ bits), the $m \times m$ binary matrices $G, M^{-1}$ ($O(n^2)$ bits), and $O(n)$ scratch: $S_C = O(n^2)$ bits. Growth index **$0$**.
- **Total work ($T$):** Gaussian elimination takes $O(n^3)$ bit operations; $m$ spectral readouts and $M^{-1}$ take $O(n^4)$ core operations; and the $512(H+1) = O(1)$ Grover trials of $J = O(2^{n/2})$ iterations each—where each iteration evaluates $F_c(v) = \sum_{i=1}^m k_i (c \oplus G v)_i \bmod N$ in $O(m n) = O(n^2)$ gates plus $O(H k) = O(n)$ comparison gates, times addressing factor $O(\log_2 n)$—take $O(2^{(1/2) n} n^2 \log_2 n) \le O(2^{(1/2) n} n^3)$ core operations. Growth index **$1$**.
- **Error tolerance ($\epsilon$):** $\epsilon(n) = 1$ under the exact `Adaptive spectral channel model` of Section 1.
