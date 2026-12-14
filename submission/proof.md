# QuantumTable-Nested-LinearQ-MIX: 2-Level Nested Grover with Quantum Table, O(n) Classical Space, O(n) Copies, and O(2^(n/2) n^(8/5) (log2 n)^2) Work

## 1. Adaptive Spectral Channel Model

Valid for every integer $N \ge 2$ and every secret $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_{y=0}^{N-1} \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s = \operatorname{span}\{v_k(s) : k \in \mathbb{Z}/N\mathbb{Z}\}$, where $v_k(s) = \phi_k(s) \otimes \chi_k$.

Before each acquisition, the provider may process or measure its private quantum memory $M$ and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records, and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory, the output copy marginal $\sigma_\tau$ is supported on $V_s$, and its diagonal law $p_\tau(k) = \langle v_k(s) | \sigma_\tau | v_k(s) \rangle$ satisfies
$$\left| \sum_{k=0}^{N-1} p_\tau(k) \omega^{jk} \right| \le 1 - 2^{-10}$$
simultaneously for every nonzero character $j \in (\mathbb{Z}/N\mathbb{Z}) \setminus \{0\}$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise, with $\epsilon(n) = 1$.

## 2. Finite-Branch Cutoff

For $n \le n_0 = 2^{14}$ (a fixed absolute constant), the algorithm acquires $O(n_0) = O(1)$ MIX-combined samples and performs exhaustive classical search over $x \in \mathbb{Z}/N\mathbb{Z}$, succeeding with probability at least $1 - 2^{-7}$ in $O(1)$ resources. Henceforth assume $n > 2^{14}$.

## 3. Streaming Uniform Spectral Readout & Elementary QPE-Based $\operatorname{QFT}_N^\dagger$

Fix constant block width $w = 4096$. We generate $m = 20000(n + 20) = O(n)$ labelled $X$-basis pairs $(K_i, b_i) \in (\mathbb{Z}/N\mathbb{Z}) \times \{0, 1\}$ for $i = 1, \dots, m$, followed by $m_{\text{sign}} = 2000(n + 20) = O(n)$ $Y$-basis pairs $(K'_i, b'_i)$ for breaking $s \leftrightarrow -s$:

1. For block $i$, acquire $w + 1$ raw copies $(P_{i,0}, D_{i,0}), \dots, (P_{i,w}, D_{i,w})$ sequentially.
2. **Elementary QPE-Based $\operatorname{QFT}_N^\dagger$:** On each slot $u \in \{0, \dots, w\}$, notice that $\chi_k$ is an exact eigenstate of the unitary modular-addition operator $U_{-a}: |y\rangle \mapsto |y - a \bmod N\rangle$ with eigenvalue $\omega^{+ka}$. Using a $b_{\text{pe}} = 2n + 30$-qubit phase register initialized to $|+\rangle^{\otimes b_{\text{pe}}}$, apply $b_{\text{pe}}$ controlled modular additions $U_{-2^j \bmod N}$ ($j = 0, \dots, b_{\text{pe}}-1$, each implemented via $O(n)$ elementary Cuccaro ripple-carry adder gates and conditional subtraction mod $N$, totaling $O(n^2)$ gates and $O(n)$ ancilla qubits), followed by the inverse power-of-two $\operatorname{QFT}_{2^{b_{\text{pe}}}}^\dagger$ ($b_{\text{pe}}$ Hadamards and $O(b_{\text{pe}}^2)$ controlled-$R_m$ rotations; for $m > n + 35$ the rotation is within $2^{-(n+34)}$ of identity and omitted, while for $m \le n + 35$ each rotation is synthesized to precision $2^{-(n+35)}$ via constructive Solovay-Kitaev in $O(n^4)$ Clifford+T gates and $O(n)$ classical compiler space because bit-precisions across the $O(\log n)$ recursion levels form a geometric series $\sum_j O(n (2/3)^j) = O(n)$ bits, totaling $O(n^6)$ elementary gates and $O(n)$ qubits). Measure the phase register to obtain $\hat{\theta} \in \{0, \dots, 2^{b_{\text{pe}}}-1\}$, compute $\hat{k}_{i,u} = \lfloor N \hat{\theta} / 2^{b_{\text{pe}}} + 1/2 \rfloor \bmod N$, and reset/discard $D_{i,u}$. By the standard QPE tail bound, $|\hat{\theta} - 2^{b_{\text{pe}}}(k/N)| < 2^{n+5}$ with probability $\ge 1 - 2^{-(n+22)}$, so rounding recovers $k$ with trace distance $\delta_{\text{QFT}} \le 2^{-(n+20)}$ to exact $\operatorname{QFT}_N^\dagger$ measurement, using $O(n^6 \log_2 n)$ charged work per copy.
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

## 5. Elementary Reversible Karatsuba Modular Multiplication & Addressing Charge

To evaluate $W_i(x)$ reversibly on $O(n)$ ancilla qubits, we compute $r_i(x) = (x K_i \bmod N)$ using **elementary reversible Karatsuba multiplication and Barrett modular reduction**:
1. **Classical precomputation:** Before Grover begins, precompute $\mu = \lfloor 2^{2n} / N \rfloor$ classically once in $O(n^2)$ time ($O(n)$ bits).
2. **Reversible $n$-bit Karatsuba multiplication ($k=70$ macro-level uncomputation):** Define `CleanKaratsuba`$(A, B, \text{Out})$ via a fixed-depth $k = 70$ macro-block `DirtyKaratsuba`$_{70}$. Inside `DirtyKaratsuba`$_{70}$, expand $70$ Karatsuba levels without erasing intermediate subproduct registers $P_0, P_2, P_1$, allocating at most $\sum_{d=0}^{69} 3^d \cdot O(n/2^d) \le C_{70} n = O(n)$ ancilla qubits (since $70$ is an absolute constant, $C_{70} = O(1)$). At the $3^{70}$ leaves of size $\le \lceil n/2^{70} \rceil$, invoke `CleanKaratsuba` **sequentially** (each leaf uncomputes its own workspace before the next leaf starts). Combine the $3^{70}$ leaf results into $\text{Out}$ via $O(3^{70} n) = O(n)$ Cuccaro additions, then run `DirtyKaratsuba`$_{70}^\dagger$ (one more sequential pass of $3^{70}$ calls to `CleanKaratsuba`) to uncompute all $C_{70} n$ macro-block ancillae. Thus $G(n) \le 2 \cdot 3^{70} G(\lceil n/2^{70} \rceil) + c n = O(n^{\log_2(2 \cdot 3^{70})/70}) = O(n^{\log_2 3 + 1/70}) = O(n^{8/5})$ elementary gates (since $\log_2 3 + 1/70 < 1.5993 < 8/5$) and $S(n) \le S(\lceil n/2^{70} \rceil) + C_{70} n = O(n)$ qubits.
3. **Reversible Barrett modular reduction:** Given $Z = x K_i < 2^{2n}}$, compute $q = \lfloor \lfloor Z / 2^{n-1} \rfloor \cdot \mu / 2^{n+1} \rfloor$ and $r = Z - qN$ via two $n$-bit reversible Karatsuba multiplications and $O(n)$ ripple-carry subtraction, followed by at most two conditional subtractions of $N$ ($O(n)$ gates) to obtain $(Z \bmod N) \in \{0, \dots, N-1\}$. Reverse-compute intermediate registers (Bennett's uncomputation) to leave only $(x, K_i, r_i(x))$ in $O(n^{8/5})$ elementary gates and $O(n)$ ancilla qubits.

**Addressing Charge:** Classical memory has size $M = O(n)$ bits and quantum memory has size $O(n^2)$ qubits. Every classically indexed access and classically addressed gate pays $\lceil \log_2(M+2) \rceil = \Theta(\log_2 n)$, giving $O(n^{8/5} \log_2 n)$ charged sequential work per modular multiplication.
- **Cost of $g(x)$:** $T_g = O(B \cdot n^{8/5} \log_2 n) = O(n^{8/5} (\log_2 n)^2)$.
- **Cost of $f(x)$:** $T_f = O(m \cdot n^{8/5} \log_2 n) = O(n^{13/5} \log_2 n)$.

## 6. Two-Level Nested Grover with Bounded BBHT Schedule & $s \leftrightarrow -s$ Resolution

Let $r = \lceil 2 \log_2 n \rceil$ and $D = \{x \in \mathbb{Z}/N\mathbb{Z} : x \bmod 2^r = 0\}$, so $|D| = \lceil N / 2^r \rceil \in [\frac{N}{4n^2}, \frac{N}{n^2}]$. Define $G(x) = 1$ iff $g(x) = 1$ OR $x \in D$.
- By Markov's inequality on $|S_1| = |\{x \notin \{s,-s\} : g(x) = 1\}|$, $\Pr[|S_1| > N n^{-3}] \le n^{-1} < 2^{-13}$.
- Under the good event ($g(s) = 1$ and $|S_1| \le N n^{-3}$), $|G| \in [\frac{N}{4n^2}, \frac{2N}{n^2}]$, so $\theta = \arcsin\sqrt{|G|/N} \in [\frac{1}{2n}, \frac{\sqrt{2}}{n}]$. Inner state-preparation $A_{\text{in}}$ applies a **fixed** $R_{\text{in}} = \lfloor \frac{\pi n}{4\sqrt{2}} \rfloor = O(n)$ Grover iterations on $G$, ensuring $(2R_{\text{in}}+1)\theta \in [\frac{\pi}{4\sqrt{2}}, \frac{\pi}{2}]$ and $\Pr[A_{\text{in}} \in G] \ge \sin^2(\frac{\pi}{4\sqrt{2}}) > 0.27$. Conditioned on $G$, every element of $G$ is uniform, so $p_{\text{good}} = \Pr[A_{\text{in}} \in \{s, -s\}] \ge \frac{0.27 \cdot t}{|G|} \ge \frac{n^2}{8N}$ for $t = |\{s, -s\}| \in \{1, 2\}$.
- **Bounded Outer BBHT Amplitude Amplification:** Using $A_{\text{in}}$ as state preparation and $f(x)$ as the marking oracle, run $k = 20$ independent trials of Boyer–Brassard–Høyer–Tapp (BBHT) amplitude amplification. In each trial, for $j = 1, 2, \dots$, choose $m_j \in \{0, \dots, \lfloor (6/5)^j \rfloor - 1\}$ uniformly, run $m_j$ amplification iterations plus $1$ state-preparation/verification check, and charge $m_j + 1 \ge 1$ units against the cumulative cost budget, halting the trial as soon as cumulative stage cost $\sum (m_j + 1)$ reaches $M_{\text{cap}} = \lceil 12 \sqrt{8N / n^2} \rceil = O(2^{n/2}/n)$ (so at most $M_{\text{cap}}$ stages can execute even if $m_j = 0$ repeatedly). Because the expected cumulative stage cost $\sum (m_j + 1)$ to find a marked item is at most $4 \sqrt{8N / n^2}$, Markov's inequality gives failure probability $\le 1/3 < 1/2$ per trial regardless of whether $t = 1$ or $t = 2$, so all $20$ trials fail with probability at most $2^{-20}$, returning $x_0 \in \{s, -s\}$ with worst-case outer stage cost $20 M_{\text{cap}} = O(2^{n/2}/n)$ on EVERY branch.
- If $x_0 \equiv -x_0 \pmod N$, output $x_0$. Otherwise $2s \not\equiv 0 \pmod N$, and we evaluate $\sum_{i=1}^{m_{\text{sign}}} (-1)^{b'_i} \widetilde{\sin}(2\pi x_0 K'_i / N)$ on the $m_{\text{sign}} = 2000(n+20)$ $Y$-basis pairs (whose expectation is $\le -0.42$ for $s$ and $\ge +0.42$ for $-s$), outputting $x_0$ if negative and $-x_0 \bmod N$ if positive (failure probability $\le 2^{-20}$ by Azuma-Hoeffding).
- **Total unconditional failure probability (including BBHT search failure):**
  $$2^{-15} + 2^{-23} + 2^{-19} + 2^{-13} + 2^{-20} + 2^{-20} < 2^{-7}.$$
- **Total charged sequential work on EVERY branch:**
  $$20 M_{\text{cap}} \cdot (2 R_{\text{in}} T_g + T_f) + O(n^7 \log_2 n) = O\left(\frac{2^{n/2}}{n}\right) \cdot \left(O(n^{13/5} (\log_2 n)^2) + O(n^{13/5} \log_2 n)\right) = O(2^{n/2} n^{8/5} (\log_2 n)^2).$$

## 7. Joint Worst-Case Resource Accounting

- **Total sequential work:** $T(N, s) = O(2^{n/2} n^{8/5} (\log_2 n)^2)$ on EVERY branch.
- **Raw samples:** $Q(N, s) = O(n)$ on EVERY branch.
- **Classical workspace:** The $m + m_{\text{sign}} = O(n)$ pairs sit in an $O(n^2)$-qubit quantum register table; classical RAM holds only $O(1)$ operands of $O(n)$ bits, giving $S_C(N, s) = O(n)$ bits on EVERY branch.
- **Quantum workspace:** $S_Q(N, s) = O(n^2)$ qubits on EVERY branch.
- **Error tolerance:** $\epsilon(n) = 1$ under Section 1, with unconditional success probability $\ge 1 - 2^{-7} > 2/3$.
