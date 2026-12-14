# CoherentMIX-Shift: O(n) classical space, O(n) qubits, O(2^n n^4) work, O(2^n n^2) samples, and tolerance 1

## 0. Joint Theorem

For every integer $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$, set $n = \lceil \log_2 N \rceil$. The single self-contained algorithm `CoherentMIX-Shift` below recovers the entire secret $s \bmod N$ with unconditional probability at least $1 - 2^{-9} > 2/3$ under every provider of the `Adaptive spectral channel model` (Section 1) with unheralded fractional error tolerance $\epsilon(n) = 1$ (including the clean problem). Simultaneously, on **every** execution branch (including all failures and early halts), it satisfies:

$$
T(N, s) = O\!\left(2^n n^4\right), \quad
S_C(N, s) = O(n)\text{ bits}, \quad
S_Q(N, s) = O(n)\text{ qubits}, \quad
Q(N, s) = O\!\left(2^n n^2\right)\text{ copies},
$$

with exact growth indices $[1, 0, 0, 1]$ and absolute outside constants independent of $N$, $s$, and outcomes.

---

## 1. Adaptive Spectral Channel Model (Exact Error-Model Specification)

Adaptive spectral channel model, valid for every $N \ge 2$ and $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_y \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s$ be the span of the orthonormal vectors $v_k(s) = \phi_k(s) \otimes \chi_k$. Before each acquisition the provider may process or measure its private quantum memory and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory the output copy marginal $\sigma_\tau$ is supported on $V_s$. Its diagonal law $p_\tau(k) = \langle v_k | \sigma_\tau | v_k \rangle$ satisfies $|\sum_k p_\tau(k) \omega^{jk}| \le 1 - 2^{-10}$ simultaneously for every nonzero character $j$ modulo $N$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise. The guarantee applies to every such provider, including the clean problem.

---

## 2. Exact Reversible Primitives

All quantum operations use only $H$, $\mathrm{CNOT}$, $\mathrm{NOT}$, and Toffoli gates (where Toffoli has an exact constant Clifford+T decomposition), with zero approximate rotations.
- **`Shift_t`:** Given $t \in \{0, \dots, N-1\}$, map $|0, y\rangle \mapsto |0, y\rangle$ and $|1, y\rangle \mapsto |1, (y - t) \bmod N\rangle$ for $0 \le y < N$ (identity on $y \in [N, 2^n)$). This maps $v_k(s) = \phi_k(s) \otimes \chi_k$ to $v_k(s') = \phi_k(s') \otimes \chi_k$ where $s' = (s - t) \bmod N$, preserving $V_s \to V_{s'}$ unitarily and preserving the diagonal law $p_\tau(k)$ identically. Cost: $O(n)$ Boolean gates and $O(n)$ ancilla qubits.
- **Controlled `CombAdd`:** On $(q_i, d_{\mathrm{acc}}, d_i)$, map $|m, y_{\mathrm{acc}}, y_i\rangle \mapsto |m, y_{\mathrm{acc}}, (y_i - (-1)^m y_{\mathrm{acc}}) \bmod N\rangle$ for $m \in \{0, 1\}$ and $y_{\mathrm{acc}}, y_i \in \{0, \dots, N-1\}$ (identity if either $\ge N$). On $q_i = |m\rangle$, substituting $y_i' = (y_i - (-1)^m y_{\mathrm{acc}}) \bmod N$ gives:
  $$
  \chi_{k_{\mathrm{acc}}} \otimes \chi_{k_i}
  = \frac{1}{N} \sum_{y_{\mathrm{acc}}, y_i} \omega^{k_{\mathrm{acc}} y_{\mathrm{acc}} + k_i y_i} |y_{\mathrm{acc}}, y_i\rangle
  \mapsto \frac{1}{N} \sum_{y_{\mathrm{acc}}, y_i'} \omega^{(k_{\mathrm{acc}} + (-1)^m k_i) y_{\mathrm{acc}} + k_i y_i'} |y_{\mathrm{acc}}, y_i'\rangle
  = \chi_{k_{\mathrm{acc}} + (-1)^m k_i} \otimes \chi_{k_i}.
  $$
  Cost: $O(n)$ Boolean gates and $O(n)$ ancilla qubits.

---

## 3. Algorithm `CoherentMIX-Shift` (Uniform for All $N \ge 2$)

Set $L = \lceil \log_2(N(n + 10) + 2) \rceil$ (so $N(n + 10) \le 2^L$ and $L = O(n)$), and set the block width:
$$
w = 65536 (n + L + 32) = O(n).
$$
For each candidate $t = 0, 1, \dots, N - 1$ (held in an $n$-bit classical register):
Run up to $n + 10$ independent tests (stopping early and advancing to $t + 1$ as soon as any test yields $|-\rangle$):
1. Acquire raw copy $1$ into $(q_{\mathrm{acc}}, d_{\mathrm{acc}})$ ($n + 1$ qubits) and apply `Shift_t`.
2. For $i = 2, \dots, w$:
   - Acquire raw copy $i$ into $(q_i, d_i)$ ($n + 1$ qubits) and apply `Shift_t`.
   - Prepare a fresh $1$-qubit coin ancilla $c_i$ in $H|0\rangle = |+\rangle$ (no measurement).
   - Controlled on $c_i = |1\rangle$, apply $\mathrm{CNOT}(q_{\mathrm{acc}} \to q_i)$ (i.e., a Toffoli gate on $(c_i, q_{\mathrm{acc}} \to q_i)$) followed by controlled `CombAdd` on $(q_i, d_{\mathrm{acc}}, d_i)$ (controlled on both $c_i = |1\rangle$ and $q_i$).
   - Reset/discard $d_i$ (reusing those $n$ data qubits for the next copy), and **retain** the $2$-qubit pair $(c_i, q_i)$ unmeasured until Step 3.
3. After all $w$ raw deliveries in the test complete, measure all retained $(c_i, q_i)$ ($i = 2, \dots, w$) in the $Z$-basis obtaining $(b_i, m_i) \in \{0, 1\}^2$ and reset/discard them; reset/discard $d_{\mathrm{acc}}$; and measure $q_{\mathrm{acc}}$ in the $X$-basis and reset/discard it. If the $X$-outcome is $|-\rangle$, reject $t$ and continue to $t + 1$.
If all $n + 10$ tests for $t$ yield $|+\rangle$, output $t$ and halt. If all $t \in \{0, \dots, N-1\}$ are rejected, output $0$.

---

## 4. Coherent Dephasing and Adaptive Mixing Proof

**Lemma 4.1 (Zero-measurement coherent dephasing).** Fix $t \in \{0, \dots, N-1\}$ and set $s' = (s - t) \bmod N$. During Steps 1–2 of a single test, **zero quantum measurements and zero random-bit draws are performed**, and zero solver outcomes are revealed to the provider. Across $i = 1, \dots, w$, there exists a sequence of classical latent labels $k_1, \dots, k_w \in \mathbb{Z}/N\mathbb{Z}$ such that:
1. Conditioned on $(k_1, \dots, k_{i-1})$ and the provider's pre-step memory, $k_i$ satisfies $|\mathbb{E}[\omega^{j k_i} \mid \text{earlier}]| \le 1 - \delta$ ($\delta = 2^{-10}$) simultaneously for all nonzero $j \in \{1, \dots, N-1\}$, and the provider's channel choices during Steps 1–2 depend **only** on its private memory (completely independent of the Step 3 measurement outcomes $(b_i, m_i)$).
2. Conditioned on $(k_1, \dots, k_w)$, measuring the retained pairs $(c_i, q_i)$ ($i = 2, \dots, w$) in the $Z$-basis in Step 3 yields outcomes $(b_i, m_i) \in \{0, 1\}^2$ that are i.i.d. uniform on $\{0, 1\}^2$, leaving $(q_{\mathrm{acc}}, d_{\mathrm{acc}})$ in exact product state $\phi_{K_w}(s') \otimes \chi_{K_w}$ where $K_w = k_1 + \sum_{i=2}^w b_i (-1)^{m_i} k_i \bmod N$.

*Proof.* At step $i$, conditioned on the provider's history, its channel outputs a joint state on $\mathcal{H}_{\mathrm{mem}} \otimes V_{s'}$ of the form $\sum_{k, \ell} E_{k, \ell} \otimes |v_k(s')\rangle\langle v_\ell(s')|$, where $p(k) = \mathrm{Tr}_{\mathrm{mem}}(E_{k, k})$ satisfies $|\sum_k p(k) \omega^{j k}| \le 1 - \delta$ for all $j \neq 0$.
In Step 2 ($i \ge 2$), the controlled $\mathrm{CNOT}$ and controlled `CombAdd` act unitarily on $(c_i, q_i, q_{\mathrm{acc}}, d_{\mathrm{acc}})$ while leaving $d_i$ in the **exact same orthonormal basis state $|\chi_k\rangle$** across all four computational-basis branches $(c_i, q_i) \in \{0, 1\}^2$ (and likewise in Step 1, $d_1$ is untouched). Tracing out $d_i$ therefore annihilates all $k \neq \ell$ terms since $\langle \chi_\ell | \chi_k \rangle = \delta_{k, \ell}$. Because zero measurements occur in Steps 1–2, the provider receives zero outcomes during the entire $w$-copy block, and its private memory evolves solely through the diagonal trace-preserving maps $E_{k, k}$. Finally, in Step 3, since $Z$-measurement of $(c_i, q_i)$ commutes with all earlier operations on $(c_r, q_r)_{r \neq i}$, each $b_i$ is uniform on $\{0, 1\}$ and (when $b_i = 1$) each $m_i$ is uniform on $\{0, 1\}$ independently across $i$, leaving $(q_{\mathrm{acc}}, d_{\mathrm{acc}})$ in $\phi_{K_w}(s') \otimes \chi_{K_w}$ (up to scalar phase $\omega^{-k_i s'}$ when $b_i = m_i = 1$, which cancels in the diagonal state). QED.

**Lemma 4.2 (Adaptive block mixing).** For $t \neq s$ ($s' \neq 0$), the final label $K_w$ in Step 3 is within total variation distance at most $2^{-(L + 32)}$ of $U \sim \mathrm{Unif}(\mathbb{Z}/N\mathbb{Z})$.

*Proof.* Fix any nonzero $j \in \{1, \dots, N-1\}$ and set $D_i(j) = (1 - \mathrm{Re}(\omega^{j k_i})) / 2 \in [0, 1]$. By Lemma 4.1, $\mathbb{E}[D_i(j) \mid \text{earlier}] \ge \delta / 2$. With $t = \ln 2$, convexity of $e^{-t x}$ on $[0, 1]$ gives $\mathbb{E}[e^{-t D_i(j)} \mid \text{earlier}] \le 1 - \delta/4 \le e^{-\delta/4}$. Iterating conditional expectations and applying Markov's inequality yields
$$
\Pr\!\left[\sum_{i=1}^w D_i(j) < \frac{w \delta}{4}\right] \le \exp\!\left(t \frac{w \delta}{4} - \frac{w \delta}{4}\right) = \exp\!\left(-\frac{(1 - \ln 2) w \delta}{4}\right) \le \exp\!\left(-\frac{w \delta}{16}\right).
$$
Union-bounding over $j = 1, \dots, N-1$ gives bad-vector probability at most $(N - 1) \exp(-w \delta / 16)$.

Conditioned on $(k_1, \dots, k_w)$, the increments $E_i = b_i (-1)^{m_i}$ ($i = 2, \dots, w$) are i.i.d. with $\Pr[E_i = 0] = 1/2$ and $\Pr[E_i = \pm 1] = 1/4$, so $\mathbb{E}[\omega^{j E_i k_i}] = \frac{1}{2} + \frac{1}{2}\mathrm{Re}(\omega^{j k_i}) = 1 - D_i(j) \in [0, 1]$. On the good event $\sum_{i=1}^w D_i(j) \ge w \delta / 4$, we have $\sum_{i=2}^w D_i(j) \ge w \delta / 4 - 1$, so
$$
\left|\mathbb{E}[\omega^{j K_w} \mid k_1, \dots, k_w]\right| = \prod_{i=2}^w (1 - D_i(j)) \le \exp\!\left(1 - \frac{w \delta}{4}\right).
$$
By finite Fourier inversion on $\mathbb{Z}/N\mathbb{Z}$, the TV distance of $K_w$ from uniform is at most $(N - 1)(\frac{1}{2}\exp(1 - w \delta / 4) + \exp(-w \delta / 16))$. Since $N \le 2^n$ and $w \delta = 64(n + L + 32)$, we have $w \delta / 16 = 4(n + L + 32)$, so this TV distance is at most $2^n \cdot 2 \cdot 2^{-4(n + L + 32)} \le 2^{-(L + 32)}$. QED.

**Theorem 4.3 (Unconditional recovery).**
- For $t = s$: $s' = 0$, so $\phi_{K_w}(0) = |+\rangle$ on every test, and $t = s$ passes all $n + 10$ tests with probability $1$.
- For $t \neq s$: $s' \neq 0$, and for $U \sim \mathrm{Unif}(\mathbb{Z}/N\mathbb{Z})$, $\Pr[X\text{-meas of }\phi_U(s') = |+\rangle] = \frac{1}{2} + \frac{1}{2N}\mathrm{Re}\sum_{k=0}^{N-1} \omega^{-k s'} = \frac{1}{2}$. By Lemma 4.2, each test passes with probability at most $1/2 + 2^{-(L + 32)}$, so all $n + 10$ tests pass with probability at most $(1/2 + 2^{-32})^{n+10} \le 2^{-(n + 9)}$.
By union bound over all $t \neq s$, the failure probability is at most $N \cdot 2^{-(n+9)} \le 2^{-9}$, so unconditional recovery probability is at least $1 - 2^{-9} > 2/3$.

---

## 5. Every-Branch Resource Accounting

All bounds hold deterministically on every execution branch:
- **Classical space ($S_C$):** Candidate $t$ ($n$ bits), test counter ($\lceil \log_2(n+10) \rceil$ bits), inner loop counter $i$ ($\lceil \log_2 w \rceil$ bits), bits $b_i, m_i$ ($2$ bits), and $O(n)$ classical control/arithmetic scratch: $S_C = O(n)$ bits. Growth index **$0$**.
- **Quantum space ($S_Q$):** $(q_{\mathrm{acc}}, d_{\mathrm{acc}})$ ($n+1$ qubits), one reused $n$-qubit data register $d_i$, $2(w - 1) = O(n)$ retained qubits $(c_i, q_i)$, and $O(n)$ ancilla qubits for `Shift_t` and `CombAdd`: $S_Q = O(n)$ qubits. Growth index **$0$**.
- **Samples ($Q$):** At most $N(n + 10) w = O(2^n n^2)$ raw acquisitions. Growth index **$1$**.
- **Total work ($T$):** Each of the $O(2^n n^2)$ copies executes `Shift_t` ($O(n)$ gates) and `CombAdd` ($O(n)$ gates), with addressing factor $\lceil \log_2(S_C + S_Q + 2) \rceil = O(\log n)$, giving $T = O(2^n n^3 \log n) \le O(2^n n^4)$ core operations. Growth index **$1$**.
- **Error tolerance ($\epsilon$):** $\epsilon(n) = 1$ under the exact `Adaptive spectral channel model` of Section 1.
