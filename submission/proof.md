# QuantumTable-Nested-LinearQ-MIX: 2-Level Nested Grover with Quantum Table, O(n) Classical Space, O(n) Copies, and O(2^(n/2) n (log2 n)^3) Work

## 1. Adaptive Spectral Channel Model

Valid for every integer $N \ge 2$ and every secret $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_{y=0}^{N-1} \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s = \operatorname{span}\{v_k(s) : k \in \mathbb{Z}/N\mathbb{Z}\}$ where $v_k(s) = \phi_k(s) \otimes \chi_k$.

Before each acquisition, the provider may process or measure its private quantum memory $M$ and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records, and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory, the output copy marginal $\sigma_\tau$ is supported on $V_s$, and its diagonal law $p_\tau(k) = \langle v_k(s) | \sigma_\tau | v_k(s) \rangle$ satisfies
$$\left| \sum_{k=0}^{N-1} p_\tau(k) \omega^{jk} \right| \le 1 - 2^{-10}$$
simultaneously for every nonzero character $j \in (\mathbb{Z}/N\mathbb{Z}) \setminus \{0\}$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise, with $\epsilon(n) = 1$.

## 2. Finite-Branch Cutoff

For $n \le n_0 = 2^{14}$ (a fixed absolute constant), the algorithm acquires $O(n_0) = O(1)$ MIX-combined samples and performs exhaustive classical search over $x \in \mathbb{Z}/N\mathbb{Z}$, succeeding with probability at least $1 - 2^{-7}$ in $O(1)$ resources. Henceforth assume $n > 2^{14}$.

## 3. Streaming Uniform Spectral Readout & Global QFT Trace-Distance Budget

Fix constant block width $w = 4096$. We generate $m = 20000(n + 20) = O(n)$ classical labelled $X$-basis pairs $(K_i, b_i) \in (\mathbb{Z}/N\mathbb{Z}) \times \{0, 1\}$ for $i = 1, \dots, m$, followed by $m_{\text{sign}} = 2000(n + 20) = O(n)$ $Y$-basis pairs $(K'_i, b'_i)$ for breaking $s \leftrightarrow -s$:

1. For block $i$, acquire $w + 1$ raw copies $(P_{i,0}, D_{i,0}), \dots, (P_{i,w}, D_{i,w})$ sequentially.
2. For each slot $u \in \{0, \dots, w\}$, apply a $\delta_{\text{QFT}} = 2^{-(n+20)}$-approximate $\operatorname{QFT}_N^\dagger$ (implemented via Bluestein chirp-Z reduction to power-of-two QFTs with streamed Ross-Selinger synthesis of $O(n (\log_2 n)^2)$ Clifford+T gates in $O(\log n)$ classical compiler workspace and $O(n)$ qubits, never storing the circuit in memory) to $D_{i,u}$ and measure in the computational basis to obtain $k_{i,u} \in \mathbb{Z}/N\mathbb{Z}$, then reset/discard $D_{i,u}$.
3. **After** all $w + 1$ deliveries of block $i$ are complete, draw independent uniform inclusion bits $c_{i,1}, \dots, c_{i,w} \in \{0, 1\}$, apply $\operatorname{CNOT}(P_{i,0} \to P_{i,u})$ for each $u \ge 1$ with $c_{i,u} = 1$, measure $P_{i,u}$ in $\{|0\rangle, |1\rangle\}$ to obtain $m_{i,u} \in \{0, 1\}$ ($\sigma_{i,u} = (-1)^{m_{i,u}}$), and reset/discard $P_{i,u}$.
4. Set $K_i = k_{i,0} + \sum_{u=1}^w c_{i,u} \sigma_{i,u} k_{i,u} \bmod N$. Measure $P_{i,0}$ in the $X$-basis (for the first $m$ blocks) or apply $S^\dagger$ then $X$-basis (for the last $m_{\text{sign}}$ blocks) to obtain $b_i \in \{0, 1\}$, then reset/discard $P_{i,0}$.

**Total raw copies:** $Q = (w+1)(m + m_{\text{sign}}) = O(n)$ on EVERY branch.

**Global QFT Trace-Distance Budget:** By subadditivity of trace distance across all $Q = O(n)$ deliveries, the global trace distance to exact $\operatorname{QFT}_N^\dagger$ execution is at most $Q \cdot 2^{-(n+20)} \le 2^{-15}$ even against arbitrary entangled adaptive providers. Under exact $\operatorname{QFT}_N^\dagger$, the provider's conditional state separates cleanly, and for every $j \in (\mathbb{Z}/N\mathbb{Z}) \setminus \{0\}$ and every block $i$:
$$\left| \mathbb{E}[\omega^{j K_i} \mid \text{history}_{<i}] \right| \le (1 - 2^{-11})^w \le e^{-2} < \frac{1}{7}.$$

## 4. Single-Harmonic Cosine Filter $g(x)$ and Full Oracle $f(x)$ (All $N, s$ Including $s = 0$ and $3 \mid N$)

For any $x \in \mathbb{Z}/N\mathbb{Z}$ and $X$-basis pair $(K_i, b_i)$, compute $r_i(x) = (x K_i \bmod N)$ and let $\widetilde{\cos}(2\pi r_i(x) / N) \in [-1, 1]$ be a $2^{-20}$-accurate fixed-point approximation (computed from the top $24$ bits of $r_i(x)/N$ via $O(1)$ degree-10 minimax polynomial evaluation in $O((\log_2 n)^2)$ gates). Define $W_i(x) = (-1)^{b_i} \widetilde{\cos}(2\pi r_i(x) / N) \in [-1, 1]$.

Because $\cos(2\pi x K_i / N) = \frac{1}{2}(\omega^{x K_i} + \omega^{-x K_i})$ has **only** frequencies $\pm x$ (no higher harmonics), expanding $\mathbb{E}[(-1)^{b_i} \mid K_i, \text{history}_{<i}] = \cos(2\pi s K_i / N)$ gives:
- **If $x \in \{s, -s\}$:** $\mathbb{E}[W_i(x) \mid \text{history}_{<i}] = \frac{1}{2} + \frac{1}{2} \mathbb{E}[\cos(4\pi s K_i / N) \mid \text{history}_{<i}] \pm 2^{-19}$.
  - If $2s \equiv 0 \pmod N$ (i.e., $s = 0$ or $s = N/2$): $\mathbb{E}[W_i(x) \mid \text{history}_{<i}] \ge 1 - 2^{-19}$.
  - If $2s \not\equiv 0 \pmod N$: $|\mathbb{E}[\cos(4\pi s K_i / N)]| \le 1/7$, so $\mathbb{E}[W_i(x) \mid \text{history}_{<i}] \ge \frac{1}{2} - \frac{1}{14} - 2^{-19} > 0.42$.
- **For EVERY $x \notin \{s, -s\}$ (valid for ALL $N$, including $3 \mid N$ and $s = 0$):** Both $s + x \not\equiv 0 \pmod N$ and $s - x \not\equiv 0 \pmod N$, so $|\mathbb{E}[\cos(2\pi (s \pm x) K_i / N) \mid \text{history}_{<i}]| \le 1/7$, giving
  $$\mathbb{E}[W_i(x) \mid \text{history}_{<i}] \le \frac{1}{2}\left(\frac{1}{7} + \frac{1}{7}\right) + 2^{-19} < 0.15.$$

Partition the $m = 20000(n + 20)$ $X$-basis pairs into:
- **Inner filter set $I_{\text{in}}$** of size $B = 2000 \lceil \log_2 n \rceil + 10000$: define $g(x) = 1$ iff $\sum_{i \in I_{\text{in}}} W_i(x) \ge 0.285 B$.
  - With margin $\delta = 0.135$ and range $[-1, 1]$, Azuma-Hoeffding gives $\Pr[g(s) = 0] \le \exp(-2 B \delta^2 / 4) \le 2^{-23}$, and for every $x \notin \{s, -s\}$, $\Pr[g(x) = 1] \le n^{-4}$.
- **Outer verification set $I_{\text{out}}$** of size $m_{\text{out}} = m - B \ge 18000(n + 20)$: define $f(x) = 1$ iff $g(x) = 1$ and $\sum_{i \in I_{\text{out}}} W_i(x) \ge 0.285 m_{\text{out}}$.
  - By Azuma-Hoeffding with $m_{\text{out}} \ge 18000(n+20)$ and margin $\delta = 0.135$, $\Pr[f(x) = 1] \le \exp(-m_{\text{out}} \delta^2 / 2) \le \exp(-164(n+20)) \ll 2^{-(n+20)}$ for every $x \notin \{s, -s\}$, and $\Pr[f(s) = 0] \le 2^{-20}$. By a union bound over all $N < 2^n$ candidates, $f(x) = 0$ for all $x \notin \{s, -s\}$ simultaneously with probability $\ge 1 - 2^{-19}$.

## 5. Reversible $O(n (\log_2 n)^2)$-Work Multiplication & Sequential Streaming

To evaluate $W_i(x)$ reversibly on $O(n)$ qubits, we compute $r_i(x) = (x K_i \bmod N)$ using **reversible Schönhage-Strassen / Fermat-ring FFT multiplication with sequential uncomputation**, which uses $O(n (\log_2 n)^2)$ Clifford+T gates in $O(n)$ qubits. Reading the pairs $(K_i, b_i)$ in fixed sequential order via a **sequential program tape / cyclic shift-register** incurs $O(1)$ addressing cost per bit (eliminating $\Theta(\log n)$ RAM addressing charges), giving $O(n (\log_2 n)^2)$ charged sequential work per multiplication.
- **Cost of $g(x)$:** $T_g = O(B \cdot n (\log_2 n)^2) = O(n (\log_2 n)^3)$.
- **Cost of $f(x)$:** $T_f = O(m \cdot n (\log_2 n)^2) = O(n^2 (\log_2 n)^2)$.

## 6. Two-Level Nested Grover & $s \leftrightarrow -s$ Resolution

Let $r = \lceil 2 \log_2 n \rceil$ and $D = \{x \in \mathbb{Z}/N\mathbb{Z} : x \bmod 2^r = 0\}$, so $|D| = \lceil N / 2^r \rceil \in [\frac{N}{4n^2}, \frac{N}{n^2}]$. Define $G(x) = 1$ iff $g(x) = 1$ OR $x \in D$.
- By Markov's inequality on $|S_1| = |\{x \notin \{s,-s\} : g(x) = 1\}|$, $\Pr[|S_1| > N n^{-3}] \le n^{-1} < 2^{-13}$.
- Inner Grover preparation $A_{\text{in}}$ runs $R_{\text{in}} = O(n)$ iterations; outer Grover runs $R_{\text{out}} = O(2^{n/2}/n)$ iterations using $f(x)$ as the marking oracle, returning $\{x_0, -x_0 \bmod N\} = \{s, -s\}$.
- If $x_0 \equiv -x_0 \pmod N$, output $x_0$. Otherwise $2s \not\equiv 0 \pmod N$, and we evaluate $\sum_{i=1}^{m_{\text{sign}}} (-1)^{b'_i} \widetilde{\sin}(2\pi x_0 K'_i / N)$ on the $m_{\text{sign}} = 2000(n+20)$ $Y$-basis pairs (whose expectation is $\le -0.42$ for $s$ and $\ge +0.42$ for $-s$), outputting $x_0$ if negative and $-x_0 \bmod N$ if positive (failure probability $\le 2^{-20}$ by Azuma-Hoeffding).
- Total failure probability: $\le 2^{-15} + 2^{-23} + 2^{-19} + 2^{-13} + 2^{-20} < 2^{-7}$.
- Total charged sequential work on EVERY branch:
  $$R_{\text{out}} \cdot (2 R_{\text{in}} T_g + T_f) + O(n^3 (\log_2 n)^2) = O\left(\frac{2^{n/2}}{n}\right) \cdot \left(O(n^2 (\log_2 n)^3) + O(n^2 (\log_2 n)^2)\right) = O(2^{n/2} n (\log_2 n)^3).$$

## 7. Joint Worst-Case Resource Accounting

- **Total sequential work:** $T(N, s) = O(2^{n/2} n (\log_2 n)^3)$ on EVERY branch.
- **Raw samples:** $Q(N, s) = O(n)$ on EVERY branch.
- **Classical workspace:** The $B = O(\log_2 n)$ inner-filter pairs sit in an $O(n \log_2 n)$-qubit quantum cyclic shift-register and all $m + m_{\text{sign}} = O(n)$ pairs sit in an $O(n^2)$-qubit quantum cyclic shift-register (no QRAM assumed). Classical RAM holds only $O(1)$ operands of $O(n)$ bits: $S_C(N, s) = O(n)$ bits on EVERY branch.
- **Quantum workspace:** $S_Q(N, s) = O(n^2)$ qubits on EVERY branch.
- **Error tolerance:** $\epsilon(n) = 1$ under Section 1, with unconditional success probability $\ge 1 - 2^{-7} > 2/3$.
