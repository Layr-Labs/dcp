# Tight-CoherentMIX-Shift: O(n) classical space, O(n) qubits, O(2^n n^2 log n) work, O(2^n n) samples, and tolerance 1

## 0. Joint Theorem

For every integer $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$, set $n = \lceil \log_2 N \rceil$. The single self-contained algorithm `Tight-CoherentMIX-Shift` below recovers the entire secret $s \bmod N$ with unconditional probability at least $1 - 2^{-10} > 2/3$ under every provider of the `Adaptive spectral channel model` (Section 1) with unheralded fractional error tolerance $\epsilon(n) = 1$ (including the clean problem). Simultaneously, on **every** execution branch (including all failures and early halts), it satisfies:

$$
T(N, s) = O\!\left(2^n n^2 \log n\right), \quad
S_C(N, s) = O(n)\text{ bits}, \quad
S_Q(N, s) = O(n)\text{ qubits}, \quad
Q(N, s) = O\!\left(2^n n\right)\text{ copies},
$$

with exact growth indices $[1, 0, 0, 1]$ and absolute outside constants independent of $N$, $s$, and outcomes.

---

## 1. Adaptive Spectral Channel Model (Exact Error-Model Specification)

Adaptive spectral channel model, valid for every $N \ge 2$ and $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_y \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s$ be the span of the orthonormal vectors $v_k(s) = \phi_k(s) \otimes \chi_k$. Before each acquisition the provider may process or measure its private quantum memory and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory the output copy marginal $\sigma_\tau$ is supported on $V_s$. Its diagonal law $p_\tau(k) = \langle v_k | \sigma_\tau | v_k \rangle$ satisfies $|\sum_k p_\tau(k) \omega^{jk}| \le 1 - 2^{-10}$ simultaneously for every nonzero character $j$ modulo $N$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise. The guarantee applies to every such provider, including the clean problem.

---

## 2. Exact Reversible Primitives

All quantum operations use only $H$, $\mathrm{CNOT}$, $\mathrm{NOT}$, and Toffoli gates (where Toffoli has an exact constant Clifford+T decomposition), with zero approximate rotations. Using standard ripple-carry modular addition/subtraction on $n$-bit registers with $O(n)$ ancilla qubits:
- **`Shift_t`:** Given $t \in \{0, \dots, N-1\}$, map $|0, y\rangle \mapsto |0, y\rangle$ and $|1, y\rangle \mapsto |1, (y - t) \bmod N\rangle$ for $0 \le y < N$ (identity on $y \in [N, 2^n)$). This maps $v_k(s) = \phi_k(s) \otimes \chi_k$ to $v_k(s') = \phi_k(s') \otimes \chi_k$ where $s' = (s - t) \bmod N$, preserving $V_s \to V_{s'}$ unitarily and preserving the diagonal law $p_\tau(k)$ identically. Cost: $O(n)$ Clifford+T gates and $O(n)$ ancilla qubits.
- **Controlled `CombAdd`:** On $(q_i, d_{\mathrm{acc}}, d_i)$, map $|m, y_{\mathrm{acc}}, y_i\rangle \mapsto |m, y_{\mathrm{acc}}, (y_i - (-1)^m y_{\mathrm{acc}}) \bmod N\rangle$ for $m \in \{0, 1\}$ and $y_{\mathrm{acc}}, y_i \in \{0, \dots, N-1\}$ (identity if either $\ge N$). On $q_i = |m\rangle$, substituting $y_i' = (y_i - (-1)^m y_{\mathrm{acc}}) \bmod N$ gives:
  $$
  \chi_{k_{\mathrm{acc}}} \otimes \chi_{k_i}
  = \frac{1}{N} \sum_{y_{\mathrm{acc}}, y_i} \omega^{k_{\mathrm{acc}} y_{\mathrm{acc}} + k_i y_i} |y_{\mathrm{acc}}, y_i\rangle
  \mapsto \frac{1}{N} \sum_{y_{\mathrm{acc}}, y_i'} \omega^{(k_{\mathrm{acc}} + (-1)^m k_i) y_{\mathrm{acc}} + k_i y_i'} |y_{\mathrm{acc}}, y_i'\rangle
  = \chi_{k_{\mathrm{acc}} + (-1)^m k_i} \otimes \chi_{k_i}.
  $$
  Cost: $O(n)$ Clifford+T gates and $O(n)$ ancilla qubits.

---

## 3. Algorithm `Tight-CoherentMIX-Shift` (Uniform for All $N \ge 2$)

Set the constant block width $w = 4097$ (so $w - 1 = 4096 = 2^{12}$) and repetition count $R = 2(n + 10)$.
For each candidate $t = 0, 1, \dots, N - 1$ (held in an $n$-bit classical register):
Run up to $R$ independent tests (stopping early and advancing to $t + 1$ as soon as any test yields $|-\rangle$):
1. Acquire raw copy $1$ into $(q_{\mathrm{acc}}, d_{\mathrm{acc}})$ ($n + 1$ qubits) and apply `Shift_t`.
2. For $i = 2, \dots, w$:
   - Acquire raw copy $i$ into $(q_i, d_i)$ ($n + 1$ qubits) and apply `Shift_t`.
   - Prepare a fresh $1$-qubit coin ancilla $c_i$ in $H|0\rangle = |+\rangle$ (no measurement).
   - Controlled on $c_i = |1\rangle$, apply $\mathrm{CNOT}(q_{\mathrm{acc}} \to q_i)$ (a Toffoli gate on $(c_i, q_{\mathrm{acc}} \to q_i)$) followed by controlled `CombAdd` on $(q_i, d_{\mathrm{acc}}, d_i)$ (controlled on both $c_i = |1\rangle$ and $q_i$).
   - Reset/discard $d_i$ (reusing those $n$ data qubits for the next copy), and **retain** the $2$-qubit pair $(c_i, q_i)$ unmeasured until Step 3.
3. After all $w$ raw deliveries in the test complete, measure all retained $(c_i, q_i)$ ($i = 2, \dots, w$) in the $Z$-basis obtaining $(b_i, m_i) \in \{0, 1\}^2$ and reset/discard them; reset/discard $d_{\mathrm{acc}}$; and measure $q_{\mathrm{acc}}$ in the $X$-basis and reset/discard it. If the $X$-outcome is $|-\rangle$, reject $t$ and continue to $t + 1$.
If all $R$ tests for $t$ yield $|+\rangle$, output $t$ and halt. If all $t \in \{0, \dots, N-1\}$ are rejected, output $0$.

---

## 4. Coherent Dephasing and Direct Character-Expectation Proof

**Lemma 4.1 (Zero-measurement coherent dephasing).** Fix $t \in \{0, \dots, N-1\}$ and set $s' = (s - t) \bmod N$. During Steps 1–2 of a single test, **zero quantum measurements and zero random-bit draws are performed**, and zero solver outcomes are revealed to the provider. Conditioned on any pre-test provider memory state, across $i = 1, \dots, w$, there exists a sequence of classical latent labels $k_1, \dots, k_w \in \mathbb{Z}/N\mathbb{Z}$ such that:
1. Conditioned on $(k_1, \dots, k_{i-1})$ and the provider's pre-step memory, $k_i$ satisfies $|\mathbb{E}[\omega^{j k_i} \mid \text{earlier}]| \le 1 - \delta$ ($\delta = 2^{-10}$) simultaneously for all nonzero $j \in \{1, \dots, N-1\}$, and the provider's channel choices during Steps 1–2 depend **only** on its private memory (independent of the Step 3 measurement outcomes $(b_i, m_i)$).
2. Conditioned on $(k_1, \dots, k_w)$, measuring $(c_i, q_i)$ ($i = 2, \dots, w$) in the $Z$-basis in Step 3 yields i.i.d. uniform outcomes $(b_i, m_i) \in \{0, 1\}^2$, leaving $(q_{\mathrm{acc}}, d_{\mathrm{acc}})$ in exact product state $\phi_{K_w}(s') \otimes \chi_{K_w}$ where $K_w = k_1 + \sum_{i=2}^w b_i (-1)^{m_i} k_i \bmod N$.

*Proof.* At step $i$, conditioned on the provider's history, its channel outputs a joint state on $\mathcal{H}_{\mathrm{mem}} \otimes V_{s'}$ of the form $\sum_{k, \ell} E_{k, \ell} \otimes |v_k(s')\rangle\langle v_\ell(s')|$, where $p(k) = \mathrm{Tr}_{\mathrm{mem}}(E_{k, k})$ satisfies $|\sum_k p(k) \omega^{j k}| \le 1 - \delta$ for all $j \neq 0$.
In Step 2 ($i \ge 2$), the controlled $\mathrm{CNOT}$ and controlled `CombAdd` act unitarily on $(c_i, q_i, q_{\mathrm{acc}}, d_{\mathrm{acc}})$ while leaving $d_i$ in the **exact same orthonormal basis state $|\chi_k\rangle$** across all four computational-basis branches $(c_i, q_i) \in \{0, 1\}^2$ (and in Step 1, $d_1$ is untouched). Tracing out $d_i$ therefore annihilates all $k \neq \ell$ terms since $\langle \chi_\ell | \chi_k \rangle = \delta_{k, \ell}$. Because zero measurements occur in Steps 1–2, the provider receives zero outcomes during the entire $w$-copy block, and its private memory evolves solely through the diagonal trace-preserving maps $E_{k, k}$. In Step 3, since $Z$-measurement of $(c_i, q_i)$ commutes with all earlier operations on $(c_r, q_r)_{r \neq i}$, each $(b_i, m_i)$ is uniform on $\{0, 1\}^2$ independently across $i$, leaving $(q_{\mathrm{acc}}, d_{\mathrm{acc}})$ in $\phi_{K_w}(s') \otimes \chi_{K_w}$. QED.

**Lemma 4.2 (Single-test acceptance probability).** Conditioned on any pre-test provider memory state:
- If $t = s$ ($s' = 0$), the test outputs $|+\rangle$ with probability $1$.
- If $t \neq s$ ($s' \neq 0$), the test outputs $|+\rangle$ with probability at most $5/8$.

*Proof.* For $t = s$, $\phi_{K_w}(0) = |+\rangle$ deterministically. For $t \neq s$, $s' = (s - t) \bmod N \neq 0$, and by Lemma 4.1(2):
$$
\Pr[X\text{-meas of }\phi_{K_w}(s') = |+\rangle]
= \mathbb{E}\!\left[\frac{1 + \mathrm{Re}(\omega^{-s' K_w})}{2}\right]
= \frac{1}{2} + \frac{1}{2}\mathrm{Re}\!\left(\mathbb{E}[\omega^{-s' K_w}]\right).
$$
Set $D_i(s') = (1 - \mathrm{Re}(\omega^{s' k_i}))/2 \in [0, 1]$. Conditioned on $(k_1, \dots, k_w)$, the increments $E_i = b_i (-1)^{m_i}$ ($i = 2, \dots, w$) are i.i.d. with $\Pr[E_i = 0] = 1/2$ and $\Pr[E_i = \pm 1] = 1/4$, so
$$
\mathbb{E}[\omega^{-s' E_i k_i} \mid k_1, \dots, k_w] = \frac{1}{2} + \frac{1}{2}\mathrm{Re}(\omega^{s' k_i}) = 1 - D_i(s') \in [0, 1].
$$
Taking expectation over $(k_1, \dots, k_w)$ and noting $0 \le 1 - D_i(s') \le 1$, Lemma 4.1(1) gives $\mathbb{E}[1 - D_i(s') \mid k_1, \dots, k_{i-1}] = 1 - \mathbb{E}[D_i(s') \mid k_1, \dots, k_{i-1}] \le 1 - \delta/2 = 1 - 2^{-11}$ for every $i = 2, \dots, w$. Iterating conditional expectations from $i = w$ down to $i = 2$ yields
$$
\left|\mathbb{E}[\omega^{-s' K_w}]\right|
\le \mathbb{E}\!\left[\prod_{i=2}^w (1 - D_i(s'))\right]
\le (1 - 2^{-11})^{w - 1}
= (1 - 2^{-11})^{4096}
\le e^{-2} < 0.14.
$$
Hence $\Pr[\text{test outputs } |+\rangle \mid t \neq s] \le \frac{1}{2} + \frac{1}{2}(0.14) = 0.57 < \frac{5}{8}$. QED.

**Theorem 4.3 (Unconditional recovery).** For $t = s$, all $R = 2(n+10)$ tests pass with probability $1$. For each $t \neq s$, by the chain rule of conditional probability and Lemma 4.2 (applied to the provider's memory state entering each test), all $R$ tests pass with probability at most $(5/8)^{2(n+10)} = (25/64)^{n+10} < 2^{-(n+10)}$. Union-bounding over all $N - 1 < 2^n$ wrong candidates $t \neq s$, the total failure probability is at most $N \cdot 2^{-(n+10)} \le 2^{-10}$, so unconditional recovery probability is at least $1 - 2^{-10} > 2/3$.

---

## 5. Every-Branch Resource Accounting

All bounds hold deterministically on every execution branch:
- **Classical space ($S_C$):** Candidate $t$ ($n$ bits), test counter ($\lceil \log_2(2(n+10)) \rceil$ bits), inner loop counter $i \le 4097$ ($13$ bits), measurement bits $(b_i, m_i)$ ($2$ bits), and $O(n)$ classical control/arithmetic scratch: $S_C = O(n)$ bits. Growth index **$0$**.
- **Quantum space ($S_Q$):** $(q_{\mathrm{acc}}, d_{\mathrm{acc}})$ ($n+1$ qubits), one reused $n$-qubit data register $d_i$, $2(w - 1) = 8192 = O(1)$ retained qubits $(c_i, q_i)$, and $O(n)$ ancilla qubits for `Shift_t` and `CombAdd`: $S_Q = O(n)$ qubits. Growth index **$0$**.
- **Samples ($Q$):** At most $N \cdot 2(n + 10) \cdot 4097 = O(2^n n)$ raw acquisitions. Growth index **$1$**.
- **Total work ($T$):** Each of the $O(2^n n)$ copies executes `Shift_t` ($O(n)$ gates) and `CombAdd` ($O(n)$ gates), with addressing factor $\lceil \log_2(S_C + S_Q + 2) \rceil = O(\log n)$, giving $O(2^n n^2 \log n)$ quantum operations; classical loop control adds $O(2^n n \log n)$ bit operations, so $T = O(2^n n^2 \log n)$ core operations. Growth index **$1$**.
- **Error tolerance ($\epsilon$):** $\epsilon(n) = 1$ under the exact `Adaptive spectral channel model` of Section 1.
