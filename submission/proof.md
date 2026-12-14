# Nested-RandomCode-LinearQ-MIX: 2-Level Nested Grover with O(n) Copies and O(2^(n/2) n (log2 n)^2) Work

## 1. Adaptive Spectral Channel Model

Valid for every integer $N \ge 2$ and every secret $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_{y=0}^{N-1} \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s = \operatorname{span}\{v_k(s) : k \in \mathbb{Z}/N\mathbb{Z}\}$ where $v_k(s) = \phi_k(s) \otimes \chi_k$.

Before each acquisition, the provider may process or measure its private quantum memory $M$ and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records, and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory, the output copy marginal $\sigma_\tau$ is supported on $V_s$, and its diagonal law $p_\tau(k) = \langle v_k(s) | \sigma_\tau | v_k(s) \rangle$ satisfies
$$\left| \sum_{k=0}^{N-1} p_\tau(k) \omega^{jk} \right| \le 1 - 2^{-10}$$
simultaneously for every nonzero character $j \in (\mathbb{Z}/N\mathbb{Z}) \setminus \{0\}$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise, with $\epsilon(n) = 1$.

## 2. Finite-Branch Cutoff

For $n \le n_0 = 2^{14}$ (a fixed absolute constant), the algorithm acquires $O(n_0) = O(1)$ MIX-combined samples and performs exhaustive classical search over $x \in \mathbb{Z}/N\mathbb{Z}$, succeeding with probability at least $1 - 2^{-7}$ in $O(1)$ resources. Henceforth assume $n > 2^{14}$.

## 3. Streaming Uniform Spectral Readout (O(n) Raw Copies)

Fix constant block width $w = 4096$. We generate $m = 200(n + 20) = O(n)$ classical labelled phase-measurement pairs $(K_i, b_i) \in (\mathbb{Z}/N\mathbb{Z}) \times \{0, 1\}$ for $i = 1, \dots, m$ sequentially:

1. For block $i$, acquire $w + 1$ raw copies $(P_{i,0}, D_{i,0}), \dots, (P_{i,w}, D_{i,w})$ sequentially.
2. For each slot $u \in \{0, \dots, w\}$, apply a $\delta_{\text{QFT}} = 2^{-(n+20)}$-approximate $\operatorname{QFT}_N^\dagger$ (implemented via Bluestein chirp-Z reduction to power-of-two QFTs with streamed Ross-Selinger synthesis of $O(n (\log_2 n)^2)$ Clifford+T gates in $O(\log n)$ classical compiler workspace and $O(n)$ qubits, never storing the circuit in memory) to $D_{i,u}$ and measure in the computational basis to obtain $k_{i,u} \in \mathbb{Z}/N\mathbb{Z}$ (per-call diamond-norm error $\le 2^{-(n+20)}$; by subadditivity of trace distance across all $Q = O(n)$ deliveries, the global trace distance to exact $\operatorname{QFT}_N^\dagger$ execution on every branch is $\le Q \cdot 2^{-(n+20)} \le 2^{-15}$ even under arbitrary entangled adaptive providers), then reset/discard $D_{i,u}$.
3. **After** all $w + 1$ deliveries of block $i$ are complete, draw independent uniform inclusion bits $c_{i,1}, \dots, c_{i,w} \in \{0, 1\}$. Apply $\operatorname{CNOT}(P_{i,0} \to P_{i,u})$ for each $u \ge 1$ with $c_{i,u} = 1$, and measure $P_{i,u}$ in $\{|0\rangle, |1\rangle\}$ to obtain $m_{i,u} \in \{0, 1\}$ (exact independent uniform sign $\sigma_{i,u} = (-1)^{m_{i,u}}$), then reset/discard $P_{i,u}$.
4. Set $K_i = k_{i,0} + \sum_{u=1}^w c_{i,u} \sigma_{i,u} k_{i,u} \bmod N$.
   - If $i$ is **even**, measure $P_{i,0}$ in the $X$-basis $\{|+\rangle, |-\rangle\}$ to obtain $b_i \in \{0, 1\}$ ($0$ for $|+\rangle$), so $\Pr[b_i = 0 \mid K_i, \text{history}_{<i}] = \frac{1 + \cos(2\pi s K_i / N)}{2} \pm 2^{-15}$.
   - If $i$ is **odd**, apply $S^\dagger$ (phase $-\pi/2$ on $|1\rangle$) to $P_{i,0}$ and measure in the $X$-basis to obtain $b_i \in \{0, 1\}$ ($Y$-basis measurement), so $\Pr[b_i = 0 \mid K_i, \text{history}_{<i}] = \frac{1 - \sin(2\pi s K_i / N)}{2} \pm 2^{-15}$ (equivalently $\mathbb{E}[(-1)^{b_i} \mid K_i, \text{history}_{<i}] = -\sin(2\pi s K_i / N) \pm 2^{-14}$).
   Reset/discard $P_{i,0}$.

**Total raw copies:** $Q = (w+1) m = O(n)$ on EVERY branch.

**Latent-Label and Conditional Fourier Bound:** Because every $D_{i,u}$ is measured in the $\chi_k$ basis and every $P_{i,u}$ is measured and reset by the end of block $i$, the provider's conditional state separates cleanly, and for every $j \in (\mathbb{Z}/N\mathbb{Z}) \setminus \{0\}$ and every block $i$,
$$\left| \mathbb{E}[\omega^{j K_i} \mid \text{history}_{<i}] \right| \le (1 - 2^{-11})^w \le e^{-2} < \frac{1}{7}.$$

## 4. Exact Integer Triangle-Wave Test Functions $g(x)$ and $f(x)$ (Breaks $s \leftrightarrow -s$, Finite $L_1$ Fourier Norm)

For any integer $r \in \{0, \dots, N-1\}$, define the exact integer triangle-wave value $T_0(r) = N - 4 \min(r, N - r) \in [-N, N]$, and let $t(\theta) = 1 - \frac{2}{\pi}|\theta|$ on $[-\pi, \pi]$ (extended $2\pi$-periodically). Note that $\frac{T_0(r)}{N} = t(2\pi r / N)$ exactly, and $t(\theta)$ has the absolutely convergent Fourier series
$$t(\theta) = \frac{8}{\pi^2} \sum_{m=0}^\infty \frac{\cos((2m+1)\theta)}{(2m+1)^2}, \qquad \frac{8}{\pi^2} \sum_{m=0}^\infty \frac{1}{(2m+1)^2} = 1.$$
For any candidate $x \in \mathbb{Z}/N\mathbb{Z}$ and pair $(K_i, b_i)$, let $r_i(x) = (x K_i \bmod N) \in \{0, \dots, N-1\}$ and define the normalized integer score $W_i(x) \in [-N, N]$ by:
- If $i$ is **even** ($X$-basis): $W_i(x) = (-1)^{b_i} T_0(r_i(x))$.
- If $i$ is **odd** ($Y$-basis): $W_i(x) = -(-1)^{b_i} T_0((r_i(x) - \lfloor N/4 \rfloor) \bmod N)$, where $T_0((r - \lfloor N/4 \rfloor)\bmod N) / N = t(2\pi r / N - \pi/2) + O(1/N)$ (with $|O(1/N)| \le 4/N < 2^{-10}$ for $n > 2^{14}$).

Let us compute $\mathbb{E}[W_i(x) / N \mid \text{history}_{<i}]$ for any $x \in \mathbb{Z}/N\mathbb{Z}$:
- **Even $i$ ($X$-basis):** $\mathbb{E}[W_i(x) / N \mid K_i, \text{history}_{<i}] = \cos(2\pi s K_i / N) \, t(2\pi x K_i / N) \pm 2^{-14}$. Expanding $t(2\pi x K_i / N)$ in its absolutely convergent Fourier series and using $\cos\alpha \cos\beta = \frac{1}{2}(\cos(\alpha+\beta) + \cos(\alpha-\beta))$:
  - If $x = s$: $\mathbb{E}[W_i(s) / N \mid \text{history}_{<i}] \ge \frac{4}{\pi^2} - \frac{1}{7}(1 - \frac{4}{\pi^2}) - 2^{-19} > 0.31$.
  - If $x \notin \{s, -s\}$: EVERY frequency $s \pm (2m+1)x$ is nonzero for $m = 0$, and at most ONE $(m, \pm)$ term with $2m+1 \ge 3$ can vanish ($s \equiv \pm(2m+1)x \pmod N$), which has coefficient at most $\frac{4}{\pi^2 \cdot 9} < 0.046$. All other terms are bounded by $\frac{1}{7}$ times their coefficients, so $\mathbb{E}[W_i(x)/N \mid \text{history}_{<i}] \le 0.046 + \frac{1}{7}(1) + 2^{-19} < 0.19$.
  - If $x = -s$ (with $s \ne -s$): on even $i$, $\mathbb{E}[W_i(-s)/N] > 0.31$, **but** on odd $i$ ($Y$-basis), $\sin(2\pi (-s) K_i / N) = -\sin(2\pi s K_i / N)$, so $\mathbb{E}[W_i(-s) / N \mid \text{history}_{<i}] \le -\frac{4}{\pi^2} + \frac{1}{7}(1 - \frac{4}{\pi^2}) + 2^{-10} < -0.30$!
- **Odd $i$ ($Y$-basis):** By the exact same calculation:
  - For $x = s$: $\mathbb{E}[W_i(s)/N \mid \text{history}_{<i}] > 0.30$.
  - For $x = -s$ (when $s \ne -s$): $\mathbb{E}[W_i(-s)/N \mid \text{history}_{<i}] < -0.30$.
  - For $x \notin \{s, -s\}$: $\mathbb{E}[W_i(x)/N \mid \text{history}_{<i}] < 0.19$.

Hence, averaging over **consecutive even-odd pairs** $Z_j(x) = \frac{W_{2j}(x) + W_{2j+1}(x)}{2N} \in [-1, 1]$:
- **True secret $x = s$:** $\mathbb{E}[Z_j(s) \mid \text{history}_{<2j}] > 0.305$.
- **EVERY wrong candidate $x \ne s$ (including $x = -s$!):** $\mathbb{E}[Z_j(x) \mid \text{history}_{<2j}] < 0.19$.

### Cheap Inner Filter $g(x)$ and Full Outer Oracle $f(x)$
Partition the $m/2 = 100(n+20)$ consecutive even-odd pairs into:
- **Inner filter set $I_{\text{in}}$** of size $B = 2000 \lceil \log_2 n \rceil + 10000$: define $g(x) = 1$ iff $\sum_{j \in I_{\text{in}}} (W_{2j}(x) + W_{2j+1}(x)) \ge \lceil 0.495 N B \rceil$ (an exact integer comparison).
  - By Azuma-Hoeffding: $\Pr[g(s) = 0] \le e^{-16.5} < 2^{-23}$, and for every $x \ne s$, $\Pr[g(x) = 1] \le n^{-4}$.
- **Outer verification set $I_{\text{out}}$** of size $m_{\text{out}} = m/2 - B \ge 80(n + 20)$: define $f(x) = 1$ iff $g(x) = 1$ and $\sum_{j \in I_{\text{out}}} (W_{2j}(x) + W_{2j+1}(x)) \ge \lceil 0.495 N m_{\text{out}} \rceil$.
  - By Azuma-Hoeffding, $\Pr[f(s) = 0] \le 2^{-10}$ and for every $x \ne s$, $\Pr[f(x) = 1] \le 2^{-(n+10)}$, so by a union bound over all $N-1 < 2^n$ wrong candidates, $f(x) = 0$ for all $x \ne s$ simultaneously with probability at least $1 - 2^{-10}$.

## 5. Reversible $O(n \log_2 n)$-Work Modular Multiplication with Sequential Tape Streaming

To evaluate $W_i(x)$ reversibly for a single classical $K_i$ on $O(n)$ qubits, we compute $r_i(x) = (x K_i \bmod N)$ using **reversible Harvey–van der Hoeven integer multiplication with sequential uncomputation** ($O(n \log_2 n)$ Clifford+T gates in $O(n)$ qubits) plus Barrett modular reduction. Reading the inner-filter pairs $(K_i, b_i)$ in fixed sequential order via a **sequential program tape / cyclic shift-register** incurs $O(1)$ addressing cost per bit (eliminating $\Theta(\log n)$ random-access charges), giving $O(n \log_2 n)$ charged sequential work per multiplication.

- **Cost of $g(x)$:** $T_g = O(B \cdot n \log_2 n) = O(n (\log_2 n)^2)$ charged work.
- **Cost of $f(x)$:** $T_f = O(m \cdot n \log_2 n) = O(n^2 \log_2 n)$ charged work.

## 6. Two-Level Nested Grover Search

Let $r = \lceil 2 \log_2 n \rceil$ and $D = \{x \in \mathbb{Z}/N\mathbb{Z} : x \bmod 2^r = 0\}$, so $|D| = \lceil N / 2^r \rceil \in [\frac{N}{4n^2}, \frac{N}{n^2}]$. Define $G(x) = 1$ iff $g(x) = 1$ OR $x \in D$.
- By Markov's inequality on $|S_1| = |\{x : g(x)=1\}|$, $\Pr[|S_1| > N n^{-3}] \le 2 n^{-1} < 2^{-13}$ (for $n > 2^{14}$).
- Inner Grover preparation $A_{\text{in}}$ runs $R_{\text{in}} = \lfloor \frac{\pi}{4} \sqrt{N / |D|} \rfloor = O(n)$ iterations; outer Grover runs $R_{\text{out}} = \lceil \frac{\pi}{4} \sqrt{|D|} \rceil = O(2^{n/2}/n)$ iterations using $f(x)$ as the marking oracle. Total failure probability is $\le 2^{-23} + 2^{-10} + 2^{-10} + 2^{-13} < 2^{-7}$.
- Total charged sequential work on EVERY branch:
  $$R_{\text{out}} \cdot (2 R_{\text{in}} T_g + T_f) + O(n^3 \log n) = O\left(\frac{2^{n/2}}{n}\right) \cdot \left(O(n^2 (\log_2 n)^2) + O(n^2 \log_2 n)\right) = O(2^{n/2} n (\log_2 n)^2).$$

## 7. Joint Worst-Case Resource Accounting

- **Total sequential work:** $T(N, s) = O(2^{n/2} n (\log_2 n)^2)$ on EVERY branch (via sequential tape streaming + Harvey–van der Hoeven multiplication).
- **Classical workspace:** $S_C(N, s) = O(n^2)$ bits on EVERY branch; streamed circuit generation uses $O(\log n)$ bits.
- **Quantum workspace:** $S_Q(N, s) = O(n)$ qubits on EVERY branch.
- **Raw samples:** $Q = (w+1) m = O(n)$ on EVERY branch.
- **Error tolerance:** $\epsilon(n) = 1$ under the Adaptive Spectral Channel model of Section 1, with unconditional success probability $\ge 1 - 2^{-7} > 2/3$.
