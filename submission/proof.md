# QuantumTable-LinearQ-MIX: O(n) classical space, O(n) samples, O(n^2) qubits, O(2^(n/2) n^3) work, and tolerance 1

## 0. Joint Theorem

For every integer $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$, set $n = \lceil \log_2 N \rceil$. The single self-contained algorithm `QuantumTable-LinearQ-MIX` below recovers the entire secret $s \bmod N$ with unconditional probability at least $1 - 2^{-7} > 2/3$ under every provider of the `Adaptive spectral channel model` (Section 1) with unheralded fractional error tolerance $\epsilon(n) = 1$ (including the clean problem). Simultaneously, on **every** execution branch (including all failures and early halts), it satisfies:

$$
T(N, s) = O\!\left(2^{n/2} n^3\right), \quad
S_C(N, s) = O(n)\text{ bits}, \quad
S_Q(N, s) = O(n^2)\text{ qubits}, \quad
Q(N, s) = O(n)\text{ copies},
$$

with exact growth indices $[1, 0, 0, 0]$ and absolute outside constants independent of $N$, $s$, and outcomes.

---

## 1. Adaptive Spectral Channel Model (Exact Error-Model Specification)

Adaptive spectral channel model, valid for every $N \ge 2$ and $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_y \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s$ be the span of the orthonormal vectors $v_k(s) = \phi_k(s) \otimes \chi_k$. Before each acquisition the provider may process or measure its private quantum memory and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory the output copy marginal $\sigma_\tau$ is supported on $V_s$. Its diagonal law $p_\tau(k) = \langle v_k | \sigma_\tau | v_k \rangle$ satisfies $|\sum_k p_\tau(k) \omega^{jk}| \le 1 - 2^{-10}$ simultaneously for every nonzero character $j$ modulo $N$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise. The guarantee applies to every such provider, including the clean problem.

---

## 2. Coherent Spectral Readout, Shift Transform, and Zero-Measurement Dephasing

**Candidate shift (`Shift_t`).** Given $t \in \{0, \dots, N-1\}$, define `Shift_t` on the $(n+1)$-qubit copy register by $|0, y\rangle \mapsto |0, y\rangle$ and $|1, y\rangle \mapsto |1, (y - t) \bmod N\rangle$ for $0 \le y < N$ (identity on $[N, 2^n)$), mapping $V_s$ unitarily onto $V_{(s - t) \bmod N}$ in $O(n)$ Boolean gates and $O(n)$ ancilla qubits.

**Coherent spectral readout (`COH_EXTRACT`).** Use binary-register phase estimation of the padded modular decrement $U|y\rangle = |y - 1 \bmod N\rangle$ (identity on $[N, 2^n)$), which satisfies $U \chi_k = \omega^k \chi_k$. Given a cap $M_{\mathrm{pe}}$ on the total number of spectral readouts, set $d = n + 2 \lceil \log_2(M_{\mathrm{pe}} + 2) \rceil + 34 = O(n)$ and $M = 2^d$. Prepare a uniform control of $d$ qubits ($|+\rangle^{\otimes d}$), apply controlled modular subtractions by $2^r \bmod N$ on the $n$-qubit data register ($r = 0, \dots, d-1$), apply the inverse binary Fourier transform on the control (leaving $|y\rangle$ unmeasured), and reversibly compute $k = \lfloor N y / M \rceil \bmod N$ into an $n$-qubit label register $|\hat{k}\rangle$.
- **Coherent error bound:** On $\chi_k$, the probability of $y$ rounding to $\hat{k} \neq k$ is at most $1/(2(\lfloor M/(2N) \rfloor - 1)) < 2^{-32} / (M_{\mathrm{pe}} + 2)^2$. Synthesizing each controlled Fourier rotation up to global phase within operator error $2^{-34} / ((M_{\mathrm{pe}} + 1)^2 d^2)$ via constructive Solovay–Kitaev (Dawson–Nielsen, arXiv:quant-ph/0505030) in $\mathrm{poly}(\log(M_{\mathrm{pe}} + 2))$ classical work per rotation yields per-call Euclidean state error at most $\sqrt{2 \cdot 2^{-32}/(M_{\mathrm{pe}}+2)^2} + 2^{-34}/(M_{\mathrm{pe}}+1)^2 < 2^{-15}/(M_{\mathrm{pe}} + 2)$ relative to the ideal unitary mapping $\chi_k |0^d\rangle |0^n\rangle \mapsto \chi_k |\eta_k\rangle |k\rangle$ (where $|\eta_k\rangle$ is supported on outcomes rounding to $k$). Across at most $M_{\mathrm{pe}}$ calls, the cumulative Euclidean state error is at most $2^{-15}$, shifting any final measurement probability by at most $2^{-14}$.
- **Zero-measurement dephasing:** Because `COH_EXTRACT` acts on the $n$-qubit data register solely via operations diagonal in $\{\chi_k\}$, discarding/resetting the $n$-qubit data register after `COH_EXTRACT` annihilates all off-diagonal terms $|v_k\rangle\langle v_\ell|$ ($k \neq \ell$) since $\langle \chi_\ell | \chi_k \rangle = \delta_{k, \ell}$. When no measurement is performed during acquisition, the provider receives zero measurement outcomes during the entire acquisition phase, and the retained registers hold a classical mixture over $(k_1, \dots, k_m)$ satisfying $|\mathbb{E}[\omega^{j k_i} \mid \text{earlier}]| \le 1 - \delta$ ($\delta = 2^{-10}$) for all $j \neq 0$.

**Lemma 2.1 (Adaptive spectral concentration).** Let $k_1, \dots, k_w$ be any sequence of $w$ consecutive latent labels under the adaptive spectral channel model, and set $D_i(j) = (1 - \mathrm{Re}(\omega^{j k_i})) / 2 \in [0, 1]$. Then:
$$
\Pr\!\left[\exists j \in \{1, \dots, N-1\} : \sum_{i=1}^w D_i(j) < \frac{w \delta}{4}\right] \le (N - 1) \exp\!\left(-\frac{w \delta}{16}\right).
$$
*Proof.* For each $j \neq 0$, $\mathbb{E}[D_i(j) \mid \text{earlier}] \ge \delta/2$. With $t = \ln 2$, convexity of $e^{-tx}$ on $[0, 1]$ gives $\mathbb{E}[e^{-t D_i(j)} \mid \text{earlier}] \le 1 - \delta/4 \le e^{-\delta/4}$. Iterating expectations and applying Markov's inequality yields $\Pr[\sum_{i=1}^w D_i(j) < w\delta/4] \le e^{-(1 - \ln 2) w\delta / 4} \le e^{-w\delta/16}$. Union-bounding over $j = 1, \dots, N-1$ completes the proof. QED.

---

## 3. Finite Branch ($n < 64$)

For $n < 64$ ($N < 2^{64}$), set $L = \lceil \log_2(N(n+10) + 2) \rceil$ and $w = 65536 (n + L + 32) = O(1)$. For each $t \in \{0, \dots, N-1\}$ and each of $n + 10$ tests:
1. Acquire copy $1$ into $(q_{\mathrm{acc}}, d_{\mathrm{acc}})$ and apply `Shift_t`.
2. For $i = 2, \dots, w$: acquire copy $i$ into $(q_i, d_i)$, apply `Shift_t`, prepare a coin ancilla $c_i = H|0\rangle = |+\rangle$, apply controlled $\mathrm{CNOT}(q_{\mathrm{acc}} \to q_i)$ and controlled modular subtraction/addition $|m, y_{\mathrm{acc}}, y_i\rangle \mapsto |m, y_{\mathrm{acc}}, (y_i - (-1)^m y_{\mathrm{acc}}) \bmod N\rangle$ (controlled on $c_i = |1\rangle$ and $q_i = |m\rangle$), reset/discard $d_i$, and retain $(c_i, q_i)$ unmeasured.
3. After all $w$ deliveries, measure all $(c_i, q_i)$ in $Z$, reset/discard $d_{\mathrm{acc}}$, and measure $q_{\mathrm{acc}}$ in $X$; reject $t$ on $|-\rangle$.

Because zero measurements occur during Steps 1–2 and tracing out $d_i$ dephases $k_i$ across all $(c_i, q_i)$ branches, $t = s$ passes with probability $1$, and by Lemma 2.1 + Fourier inversion each $t \neq s$ passes each test with probability $\le 1/2 + 2^{-(L+32)}$, giving total failure $\le N(1/2 + 2^{-(L+32)})^{n+10} < 2^{-9}$ and $Q, S_Q, S_C, T = O(1)$.

---

## 4. Quantum-Table Acquisition and Measurement-Based Coset Projection ($n \ge 64$)

Assume $n \ge 64$, and set $k = n + 10 \ge 74$, $m = 32768\, k = 2^{15}(n + 10) = O(n)$, and $M_{\mathrm{pe}} = m + 1$.
1. **Zero-measurement coherent acquisition.** Acquire $m$ raw copies sequentially. On each copy $i = 1, \dots, m$, run `COH_EXTRACT` on its $n$-qubit data register $d_i$ into a dedicated $(d + n)$-qubit register $|y_i, \hat{k}_i\rangle$, reset/discard $d_i$, and retain the single row qubit $q_i$ ($m$ qubits total) and $|y_i, \hat{k}_i\rangle$ ($O(mn) = O(n^2)$ qubits total).
2. **Quantum random code and coset projection.** Prepare a fresh quantum register $|G\rangle = H^{\otimes m k} |0^{mk}\rangle$ ($m k = O(n^2)$ qubits) and $|u\rangle = H^{\otimes k} |0^k\rangle$ ($k$ qubits). For $i = 1, \dots, m$, reversibly compute $x_i = (G u)_i \bmod 2$ into a $1$-qubit ancilla, apply $\mathrm{CNOT}(x_i \to q_i)$, and uncompute $x_i$.
3. **Syndrome measurement.** After all $m$ acquisitions and CNOTs complete, measure $q_1, \dots, q_m$ in the $Z$-basis, obtaining $c = (c_1, \dots, c_m) \in \{0, 1\}^m$ ($m = O(n)$ classical bits), and reset/discard $q_1, \dots, q_m$.

In the ideal-readout coupling (cumulative Euclidean error $\le 2^{-15}$), conditioned on any basis state $|G, k_1, \dots, k_m\rangle$ and any outcome $c \in \{0, 1\}^m$, the $|u\rangle$ register holds the exact state
$$
|\Psi_{G, c, k}\rangle = 2^{-k/2} \sum_{u \in \{0, 1\}^k} \omega^{-s F_{G, c}(u)} |u\rangle, \qquad F_{G, c}(u) = \sum_{i=1}^m k_i (c_i \oplus (G u)_i) \bmod N.
$$
Notice that $q_i = \frac{1}{\sqrt{2}}(|0\rangle + \omega^{-s k_i}|1\rangle)$ collapses to $|c_i\rangle$ iff its pre-CNOT basis bit was $c_i \oplus (Gu)_i$, with exact probability $1/2$ per qubit independent of $(G, k, s)$. Thus $c \sim \mathrm{Unif}(\{0, 1\}^m)$ is independent of $(G, k, s)$. Let $m_z(G, c, k) = |\{u \in \{0, 1\}^k : F_{G, c}(u) = z\}|$ and $\mu = 2^k / N \in [2^{10}, 2^{11})$.

**Lemma 4.1 (Adaptive second-moment bound).** Let $\mathcal{G}_{\mathrm{spec}}$ be the event that $\sum_{i=1}^m D_i(j) \ge m \delta / 4$ for every nonzero $j \in \{1, \dots, N-1\}$. By Lemma 2.1 with $w = m = 2^{15}(n+10)$ and $\delta = 2^{-10}$, $\Pr[\neg \mathcal{G}_{\mathrm{spec}}] \le 2^n e^{-2(n+10)} < 2^{-84}$. Moreover, for every fixed $(k_1, \dots, k_m) \in \mathcal{G}_{\mathrm{spec}}$,
$$
\mathbb{E}_{G \sim \mathrm{Unif}(\mathbb{F}_2^{m \times k}),\, c \sim \mathrm{Unif}(\{0, 1\}^m)}\!\left[\frac{1}{N}\sum_{z=0}^{N-1} m_z(G, c, k)^2 \;\middle|\; k\right] \le \mu^2 \left(1 + 2^{-2k}\right) + \mu.
$$
*Proof.* Expanding the second moment, the diagonal $u = u'$ contributes $2^k / N = \mu$. For any distinct $u \neq u' \in \{0, 1\}^k$, set $x = c \oplus G u$, $x' = c \oplus G u' = x \oplus G(u \oplus u')$, and $d_i = x_i - x'_i \in \{-1, 0, +1\}$. Since $c \sim \mathrm{Unif}(\{0, 1\}^m)$ is independent of $G$ and $u \oplus u' \neq 0$, $x$ and $G(u \oplus u')$ are independent uniform vectors in $\{0, 1\}^m$, so $d_1, \dots, d_m$ are i.i.d. with $\Pr[d_i = 0] = 1/2$ and $\Pr[d_i = \pm 1] = 1/4$. By finite Fourier inversion on $\mathbb{Z}/N\mathbb{Z}$,
$$
\Pr_{G, c}\!\left[\sum_{i=1}^m k_i d_i \equiv 0 \pmod N\right]
= \frac{1}{N} + \frac{1}{N}\sum_{j=1}^{N-1} \prod_{i=1}^m (1 - D_i(j))
\le \frac{1}{N} + \frac{N - 1}{N} e^{-m\delta/4}
= \frac{1}{N} + e^{-8k}.
$$
Summing over all $2^k(2^k - 1)$ pairs $u \neq u'$ gives at most $\mu^2(1 + N e^{-8k}) \le \mu^2(1 + 2^{-2k})$. QED.

---

## 5. Quantum-Table Coherent Grover Rank-Erasure Decoder ($n \ge 64$)

Set $H = 2^{20}$ and $J = 2^{\lceil k/2 \rceil + 2}$. Operating coherently on each basis state $|G, k_1, \dots, k_m\rangle$ (using the stored quantum registers $|G\rangle$ and $|\hat{k}_1, \dots, \hat{k}_m\rangle$ as read-only controls without storing them classically):
1. Reversibly compute $z = F_{G, c}(u) \in \{0, \dots, N-1\}$ into an $n$-qubit register $|z\rangle$ in $O(mn) = O(n^2)$ gates and $O(n)$ ancillas.
2. Run the coherent Grover listing circuit $U_{\mathrm{list}}$ controlled on $|z, G, \hat{k}_1, \dots, \hat{k}_m\rangle$: draw $512(H+1)$ classical random iteration counts $j_{t, \ell} \sim \mathrm{Unif}(\{0, \dots, J-1\})$ (one integer at a time or $O(n)$ bits total since $512(H+1) = O(1)$), allocate $H+1$ slot registers ($k+1$ qubits each) and $512(H+1)$ trial registers ($k$ qubits each), totaling $O(H k) = O(n)$ qubits. For each $t = 1, \dots, H+1$, run $j_{t, \ell}$ Grover iterations marking $F_{G, c}(v) = z \land v \notin \{w_1, \dots, w_{t-1}\}$, and copy the first match into $w_t$.
3. Set heavy flag $f = 1$ iff slot $H+1$ is occupied; on $f = 0$, sort $(w_1, \dots, w_{\tilde{m}_z})$, find $r \in \{0, \dots, \tilde{m}_z - 1\}$ with $w_{r+1} = u$, write $r$ into $|r\rangle$ ($20$ qubits), copy $\tilde{m}_z$ into $|\tilde{m}_z\rangle$ ($21$ qubits), XOR $w_{r+1}$ into $|u\rangle$, and apply $U_{\mathrm{list}}^\dagger$.
4. Controlled on $f = 0$ and $|\tilde{m}_z\rangle$, apply the Solovay–Kitaev Clifford+T approximation $\widetilde{V}_{\tilde{m}_z}$ (within operator norm $2^{-30}$ of the exact $20$-qubit Householder reflection $V_{\tilde{m}_z}^{\mathrm{exact}}$ mapping $\tilde{m}_z^{-1/2}\sum_{r=0}^{\tilde{m}_z-1}|r\rangle \mapsto |0^{20}\rangle$) on $|r\rangle$.
5. Run $U_{\mathrm{list}}$ a second time, XOR the heavy flag and occupied-slot count out of $|f\rangle$ and $|\tilde{m}_z\rangle$, and apply $U_{\mathrm{list}}^\dagger$ to uncompute $|f\rangle$ and $|\tilde{m}_z\rangle$ to $|0\rangle |0^{21}\rangle$ on all light fibers $z \in B^c = \{z : 1 \le m_z \le H\}$.
6. Apply `EXTRACT` (Section 2, measuring the $d$-qubit control register) to $|z\rangle$ to obtain $\hat{z} \in \{0, \dots, N-1\}$, and output $\hat{s} = (-\hat{z}) \bmod N$.

**Theorem 5.1 (Unconditional success probability on $n \ge 64$).** Conditioned on any fixed $(G, k, c)$, the Grover listing analysis holds identically: at each slot $t \le m_z \le H$, $\mathbb{E}_{j_{t, \ell}}[\sin^2((2 j_{t, \ell} + 1)\theta_t)] \ge 1/2 - 1/(4 J \sin(2\theta_t)) > 1/8$, so per-slot failure norm squared is $\le (7/8)^{512} < 2^{-98}$ and total bad-branch norm squared over $H$ slots is $\le 2^{-78}$. Two applications of $U_{\mathrm{list}}$ + uncomputation and $\widetilde{V}_{\mathrm{ctrl}}$ give Euclidean state error $\le 2^{-37} + 2^{-30} < 2^{-29}$, shifting target probability by $< 2^{-28}$. On the ideal state, projecting onto $|\chi_{-s}\rangle \otimes |0^{\mathrm{all}}\rangle$ gives success probability at least $(\max(0, \sqrt{P_b} - 2\sqrt{\mu/H}\, p_B))^2 \ge P_b - 4\sqrt{\mu/H}\, p_B$, where $P_b = (E_z\sqrt{m_z})^2/\mu \ge \mu^2 / E_z[m_z^2]$ and $p_B = 2^{-k}\sum_{z \in B} m_z \le E_z[m_z^2]/(\mu H)$. Taking expectation over $(G, c)$ and $k \in \mathcal{G}_{\mathrm{spec}}$ via Lemma 4.1 and Jensen's inequality gives $\mathbb{E}[P_b] > 1 - 2^{-9}$ and $\mathbb{E}[4\sqrt{\mu/H}\, p_B] < 2^{-10}$. Adding coherent `COH_EXTRACT` and final `EXTRACT` errors ($\le 2^{-14} + 2^{-14} = 2^{-13}$) and $\Pr[\neg \mathcal{G}_{\mathrm{spec}}] < 2^{-84}$, total failure probability is at most $2^{-9} + 2^{-10} + 2^{-13} + 2^{-28} + 2^{-84} < 2^{-8} < 2^{-7}$, so unconditional recovery probability exceeds $1 - 2^{-7} > 2/3$.

---

## 6. Every-Branch Resource Accounting

All bounds hold deterministically on every execution branch:
- **Classical space ($S_C$):** Syndrome $c \in \{0, 1\}^m$ ($m = O(n)$ bits), loop counters ($O(\log n)$ bits), the $512(H+1) = O(1)$ Grover iteration integers $j_{t, \ell}$ ($O(n)$ bits), and $O(n)$ classical arithmetic/control scratch: $S_C = O(n)$ bits. Growth index **$0$**.
- **Quantum space ($S_Q$):** $m$ coherent `COH_EXTRACT` registers $|y_i, \hat{k}_i\rangle$ ($O(mn) = O(n^2)$ qubits), $|G\rangle$ ($mk = O(n^2)$ qubits), $m = O(n)$ row qubits, $|u\rangle, |z\rangle$, and $O(Hk) = O(n)$ listing/arithmetic scratch: $S_Q = O(n^2)$ qubits. Growth index **$0$**.
- **Samples ($Q$):** $Q = m = 32768(n + 10) = O(n)$ on $n \ge 64$, and $O(1)$ on $n < 64$. Growth index **$0$**.
- **Total work ($T$):** $m$ `COH_EXTRACT` calls take $O(n^3 \mathrm{poly}(\log n))$ gates; $m$ CNOTs take $O(n^2)$ gates; and $O(1)$ Grover trials of $J = O(2^{n/2})$ iterations—each evaluating $F_{G, c}(v)$ in $O(m k + m n) = O(n^2)$ gates plus $O(n)$ comparison gates, times addressing factor $O(\log_2 n)$—take $O(2^{n/2} n^2 \log_2 n) \le O(2^{n/2} n^3)$ core operations. Growth index **$1$**.
- **Error tolerance ($\epsilon$):** $\epsilon(n) = 1$ under the exact `Adaptive spectral channel model` of Section 1.
