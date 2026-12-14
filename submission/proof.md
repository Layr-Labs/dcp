# Nested-RandomCode-LinearQ-MIX: 2-Level Nested Grover with O(n) Copies and O(2^(n/2) n (log2 n)^3) Work

## 1. Adaptive Spectral Channel Model

Valid for every integer $N \ge 2$ and every secret $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_{y=0}^{N-1} \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s = \operatorname{span}\{v_k(s) : k \in \mathbb{Z}/N\mathbb{Z}\}$ where $v_k(s) = \phi_k(s) \otimes \chi_k$.

Before each acquisition, the provider may process or measure its private quantum memory $M$ and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records, and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory, the output copy marginal $\sigma_\tau$ is supported on $V_s$, and its diagonal law $p_\tau(k) = \langle v_k(s) | \sigma_\tau | v_k(s) \rangle$ satisfies
$$\left| \sum_{k=0}^{N-1} p_\tau(k) \omega^{jk} \right| \le 1 - 2^{-10}$$
simultaneously for every nonzero character $j \in (\mathbb{Z}/N\mathbb{Z}) \setminus \{0\}$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise, with $\epsilon(n) = 1$.

## 2. Finite-Branch Cutoff

For $n \le n_0 = 2^{14}$ (a fixed absolute constant), the algorithm acquires $O(n_0) = O(1)$ MIX-combined samples and performs exhaustive classical search over $x \in \mathbb{Z}/N\mathbb{Z}$, succeeding with probability at least $1 - 2^{-7}$ in $O(1)$ resources. Henceforth assume $n > 2^{14}$.

## 3. Streaming Uniform Spectral Readout (O(n) Raw Copies)

Fix constant block width $w = 4096$. We generate $m = 64(n + 20) = O(n)$ classical labelled phase-measurement pairs $(K_i, b_i) \in (\mathbb{Z}/N\mathbb{Z}) \times \{0, 1\}$ for $i = 1, \dots, m$ sequentially:

1. For block $i$, acquire $w + 1$ raw copies $(P_{i,0}, D_{i,0}), \dots, (P_{i,w}, D_{i,w})$ sequentially.
2. For each slot $u \in \{0, \dots, w\}$, apply a $2^{-20}$-approximate inverse quantum Fourier transform $\operatorname{QFT}_N^\dagger$ (implemented via Bluestein chirp-Z reduction to power-of-two QFTs with streamed Ross-Selinger synthesis using $O(\log n)$ classical compiler workspace and $O(n)$ qubits, never storing the circuit in memory) to $D_{i,u}$ and measure in the computational basis to obtain an integer label $k_{i,u} \in \mathbb{Z}/N\mathbb{Z}$ (with trace-distance error at most $2^{-20}$, absorbed into the spectral gap $1 - 2^{-11}$), then reset/discard $D_{i,u}$.
3. **After** all $w + 1$ deliveries of block $i$ are complete, draw independent uniform inclusion bits $c_{i,1}, \dots, c_{i,w} \in \{0, 1\}$. Apply $\operatorname{CNOT}(P_{i,0} \to P_{i,u})$ for each $u \ge 1$ with $c_{i,u} = 1$, and measure $P_{i,u}$ in $\{|0\rangle, |1\rangle\}$ to obtain outcome $m_{i,u} \in \{0, 1\}$ (exact independent uniform sign $\sigma_{i,u} = (-1)^{m_{i,u}}$), then reset/discard $P_{i,u}$.
4. Set $K_i = k_{i,0} + \sum_{u=1}^w c_{i,u} \sigma_{i,u} k_{i,u} \bmod N$, and measure $P_{i,0}$ in the $X$-basis $\{|+\rangle, |-\rangle\}$ to obtain bit $b_i \in \{0, 1\}$ (where $0$ corresponds to $|+\rangle$), then reset/discard $P_{i,0}$.

**Total raw copies:** $Q = (w+1) m = 4097 \cdot 64(n + 20) = O(n)$ on EVERY branch.

**Latent-Label and Conditional Fourier Bound:** Because every data register $D_{i,u}$ is measured in the $\chi_k$ basis and every phase register $P_{i,u}$ is measured and reset by the end of block $i$, tracing out $D_{i,u}$ annihilates off-diagonal coherences in $V_s$ and the provider's conditional state separates cleanly. Drawing $c_{i,1}, \dots, c_{i,w}$ after all $w+1$ deliveries of block $i$ and conditioning sequentially from $u = w$ down to $u = 1$ using the uniform spectral-gap promise $|\mathbb{E}[\omega^{j k_{i,u}} \mid \text{history}_{<(i,u)}]| \le 1 - 2^{-11}$ yields, for every $j \in (\mathbb{Z}/N\mathbb{Z}) \setminus \{0\}$ and every block $i$,
$$\left| \mathbb{E}[\omega^{j K_i} \mid \text{history}_{<i}] \right| \le (1 - 2^{-11})^w \le e^{-2} < \frac{1}{7}.$$
Furthermore, conditional on $(K_i, \text{history}_{<i})$, the $X$-basis outcome $b_i \in \{0, 1\}$ satisfies
$$\Pr[b_i = 0 \mid K_i, \text{history}_{<i}] = \frac{1 + \cos(2\pi s K_i / N)}{2} + \delta_i, \quad |\delta_i| \le 2^{-20}.$$

## 4. Exact Integer Test Functions $g(x)$ and $f(x)$ (Zero Trigonometry)

For any candidate $x \in \mathbb{Z}/N\mathbb{Z}$ and any pair $(K_i, b_i)$, let $r_i(x) = (x K_i \bmod N) \in \{0, \dots, N-1\}$. Define the exact integer sign indicator $S_i(x) \in \{0, 1\}$ by
$$S_i(x) = 0 \iff (4 r_i(x) \le N \;\text{ or }\; 4 r_i(x) \ge 3N),$$
which is exact for $\cos(2\pi x K_i / N) \ge 0$ without any trigonometric evaluation. Define the agreement indicator $A_i(x) = \mathbf{1}[S_i(x) = b_i]$.
- **True secret $x = s$:** Since $\Pr[b_i = 0 \mid K_i] = \frac{1 + \cos(2\pi s K_i / N)}{2} \pm 2^{-20}$, we have $\Pr[A_i(s) = 1 \mid K_i] = \frac{1 + |\cos(2\pi s K_i / N)|}{2} \pm 2^{-20}$. Because $|\mathbb{E}[\omega^{j K_i} \mid \text{history}_{<i}]| \le 1/7$ for all $j \ne 0$, $\mathbb{E}[|\cos(2\pi s K_i / N)| \mid \text{history}_{<i}] \ge \mathbb{E}[\cos^2(2\pi s K_i / N) \mid \text{history}_{<i}] \ge \frac{1 - 1/7}{2} = \frac{3}{7}$, so $\Pr[A_i(s) = 1 \mid \text{history}_{<i}] \ge \frac{1 + 3/7}{2} - 2^{-20} > 0.71$.
- **Wrong candidate $x \ne s$:** Using the Fourier series of $\operatorname{sgn}(\cos(2\pi \theta))$ (whose $L_1$ Fourier norm on the non-constant terms is bounded, and whose constant term is $0$) together with $|\mathbb{E}[\omega^{j K_i} \mid \text{history}_{<i}]| \le 1/7$ for $j \ne 0$, we obtain $\Pr[A_i(x) = 1 \mid \text{history}_{<i}] \le 0.56$.

### Cheap Inner Filter $g(x)$ and Full Outer Oracle $f(x)$
Partition the $m$ pairs into:
- **Inner filter set $I_{\text{in}}$** of size $B = 400 \lceil \log_2 n \rceil + 2000$: define $g(x) = 1$ iff $\sum_{i \in I_{\text{in}}} A_i(x) \ge \lceil 0.635 B \rceil$ (an exact integer comparison).
  - By Azuma-Hoeffding on the martingale of conditional expectations over $i \in I_{\text{in}}$:
    - $\Pr[g(s) = 0] \le \exp(-2 (0.075)^2 \cdot 2000) = e^{-22.5} < 2^{-32}$.
    - For every $x \ne s$, $\Pr[g(x) = 1] \le \exp(-2 (0.075)^2 \cdot 400 \log_2 n) \le n^{-6}$.
- **Outer verification set $I_{\text{out}}$** of size $m_{\text{out}} = m - B \ge 32(n + 20)$: define $f(x) = 1$ iff $g(x) = 1$ and $\sum_{i \in I_{\text{out}}} A_i(x) \ge \lceil 0.635 m_{\text{out}} \rceil$.
  - By Azuma-Hoeffding, $\Pr[f(s) = 0] \le 2^{-10}$ and for every $x \ne s$, $\Pr[f(x) = 1] \le 2^{-(n+10)}$, so by a union bound over all $N-1 < 2^n$ wrong candidates, $f(x) = 0$ for all $x \ne s$ simultaneously with probability at least $1 - 2^{-10}$.

## 5. Reversible $O(n (\log_2 n)^2)$-Time Modular Multiplication in $O(n)$ Qubits

To evaluate $A_i(x)$ reversibly for a single classical $K_i$ on $O(n)$ qubits, we compute $r_i(x) = (x K_i \bmod N)$ using **reversible Schönhage-Strassen / Fermat-ring FFT multiplication with sequential uncomputation**:
Splitting an $n$-bit multiplication into $\sqrt{n}$ limbs of size $2\sqrt{n}$ uses $O(n)$ qubits for the $O(\sqrt{n})$-point DFT over $\mathbb{Z}/(2^L + 1)\mathbb{Z}$ ($L = O(\sqrt{n})$), and recurses on the $\sqrt{n}$ pointwise multiplications **sequentially** (compute and uncompute each sub-multiplication reusing the same $O(n)$ workspace). The work recurrence $T_{\text{mul}}(n) \le 2 \sqrt{n} \, T_{\text{mul}}(2\sqrt{n}) + O(n \log_2 n)$ solves to $T_{\text{mul}}(n) = O(n (\log_2 n)^2)$ Clifford+T operations in $O(n)$ qubits. Barrett reduction modulo $N$ uses $O(1)$ such multiplications, hence $O(n (\log_2 n)^2)$ work and $O(n)$ qubits. The exact integer comparison $4 r_i(x) \le N$ or $4 r_i(x) \ge 3N$ takes $O(n)$ gates.

- **Cost of $g(x)$:** Evaluates $B = O(\log_2 n)$ agreements $A_i(x)$ sequentially, reusing the $O(n)$-qubit multiplier workspace: $T_g = O(B \cdot n (\log_2 n)^2) = O(n (\log_2 n)^3)$.
- **Cost of $f(x)$:** Evaluates $m = O(n)$ agreements sequentially: $T_f = O(m \cdot n (\log_2 n)^2) = O(n^2 (\log_2 n)^2)$.

## 6. Two-Level Nested Grover Search

Let $r = \lceil 2 \log_2 n \rceil$ and $D = \{x \in \mathbb{Z}/N\mathbb{Z} : x \bmod 2^r = 0\}$, so $|D| = \lceil N / 2^r \rceil \in [\frac{N}{4n^2}, \frac{N}{n^2}]$. Define $G(x) = 1$ iff $g(x) = 1$ OR $x \in D$.
- Let $S_1 = \{x \in \mathbb{Z}/N\mathbb{Z} : g(x) = 1\}$. Since $\mathbb{E}[|S_1|] \le 1 + N n^{-6} \le 2 N n^{-6}$, by Markov's inequality $\Pr[|S_1| > N n^{-4}] \le 2 n^{-2} < 2^{-26}$ (for $n > 2^{14}$).
- On this event, $|\{x : G(x) = 1\}| \in [|D|, |D| + N n^{-4}]$, so the fraction $p_G = |\{x : G(x) = 1\}| / N$ lies within $1 \pm O(n^{-2})$ of the known quantity $|D|/N$.
- Hence the inner Grover state-preparation unitary $A_{\text{in}}$ uses a deterministic number of iterations $R_{\text{in}} = \lfloor \frac{\pi}{4} \sqrt{N / |D|} \rfloor = O(n)$ and prepares a state $\sum_{G(x)=1} \alpha_x |x\rangle + \text{err}$ with overlap at least $1 - O(n^{-2})$ on $\{x : G(x) = 1\}$.
- The outer Grover search runs a deterministic $R_{\text{out}} = \lceil \frac{\pi}{4} \sqrt{|D|} \rceil = O(2^{n/2} / n)$ iterations using $f(x)$ as the marking oracle and $A_{\text{in}}$ as the state preparation. Since $G(s) = 1$ and $f(s) = 1$ and $f(x) = 0$ for all $x \ne s$ with probability at least $1 - 2^{-9}$, the final measurement outputs $s$ with probability at least $1 - 2^{-7} > 2/3$.
- Total work on EVERY branch:
  $$R_{\text{out}} \cdot (2 R_{\text{in}} T_g + T_f) + O(n^3) = O\left(\frac{2^{n/2}}{n}\right) \cdot \left(O(n^2 (\log_2 n)^3) + O(n^2 (\log_2 n)^2)\right) = O(2^{n/2} n (\log_2 n)^3).$$

## 7. Joint Worst-Case Resource Accounting

- **Total sequential work:** $T(N, s) = O(2^{n/2} n (\log_2 n)^3)$ on EVERY branch (including finite branch and failed branches).
- **Classical workspace:** Storing $m = O(n)$ pairs $(K_i, b_i)$ takes $O(n^2)$ bits on EVERY branch; streamed circuit generation uses $O(\log n)$ bits.
- **Quantum workspace:** Reusing the $O(n)$-qubit reversible multiplier across sequential evaluations takes $O(n)$ qubits on EVERY branch.
- **Raw samples:** $Q = (w+1) m = O(n)$ on EVERY branch.
- **Error tolerance:** $\epsilon(n) = 1$ under the Adaptive Spectral Channel model of Section 1, with unconditional success probability $\ge 1 - 2^{-7} > 2/3$.
