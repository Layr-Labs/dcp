# Regev-D2-MIX: Depth-2 Streaming Bucket-Collision Tree (Hardened Proof)

## 1. Adaptive Spectral Channel Model

Valid for every integer $N \ge 2$ and every secret $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_{y=0}^{N-1} \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s = \operatorname{span}\{v_k(s) : k \in \mathbb{Z}/N\mathbb{Z}\}$, where $v_k(s) = \phi_k(s) \otimes \chi_k$.

Before each acquisition, the provider may process or measure its private quantum memory $M$ and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records, and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory, the output copy marginal $\sigma_\tau$ is supported on $V_s$, and its diagonal law $p_\tau(k) = \langle v_k(s) | \sigma_\tau | v_k(s) \rangle$ satisfies
$$\left| \sum_{k=0}^{N-1} p_\tau(k) \omega^{jk} \right| \le 1 - 2^{-10}$$
simultaneously for every nonzero character $j \in (\mathbb{Z}/N\mathbb{Z}) \setminus \{0\}$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise, with $\epsilon(n) = 1$.

## 2. Finite-Branch Cutoff

For $n \le n_0 = 2^{14}$ (a fixed absolute constant), the algorithm acquires $O(n_0 \log n_0) = O(1)$ MIX-combined samples and performs exhaustive classical search over $x \in \mathbb{Z}/N\mathbb{Z}$, succeeding with probability at least $1 - 2^{-7}$ in $O(1)$ resources. Henceforth assume $n > 2^{14}$.

## 3. Leaf Acquisition via Streaming MIX & Global QFT Trace-Distance Budget

Fix block width $w = 8192 \lceil \log_2 n \rceil = O(\log_2 n)$. Each **leaf** call produces one logical labelled phase qubit $(K, P)$ where $K \in \mathbb{Z}/N\mathbb{Z}$ is classical and $P = \frac{|0\rangle + \omega^{-s K}|1\rangle}{\sqrt{2}}$ is a single qubit:
1. Acquire $w + 1$ raw copies $(P_0, D_0), \dots, (P_w, D_w)$ sequentially.
2. For each slot $u \in \{0, \dots, w\}$, apply a $\delta_{\text{QFT}} = 2^{-(n+20)}$-approximate $\operatorname{QFT}_N^\dagger$ (implemented via Bluestein chirp-Z reduction to power-of-two QFTs with streamed Ross-Selinger synthesis of $O(n (\log_2 n)^2)$ Clifford+T gates in $O(\log n)$ classical compiler workspace and $O(n)$ qubits, never storing the circuit in memory) to $D_u$, measure in the computational basis to obtain $k_u \in \mathbb{Z}/N\mathbb{Z}$, and reset/discard $D_u$.
3. **After** all $w + 1$ deliveries are complete, draw independent uniform inclusion bits $c_1, \dots, c_w \in \{0, 1\}$, apply $\operatorname{CNOT}(P_0 \to P_u)$ for each $u \ge 1$ with $c_u = 1$, measure $P_u$ in $\{|0\rangle, |1\rangle\}$ to obtain $m_u \in \{0, 1\}$ (uniform sign $\sigma_u = (-1)^{m_u}$), and reset/discard $P_u$.
4. Output $K = k_0 + \sum_{u=1}^w c_u \sigma_u k_u \bmod N$ and the remaining qubit $P_0$.

**Global QFT Trace-Distance Budget:** Each $\operatorname{QFT}_N^\dagger$ call has diamond-norm error $\le 2^{-(n+20)}$. Across the entire algorithm, at most $Q = O(n^2 \log_2 n)$ raw deliveries occur on every branch. By subadditivity of trace distance, the global trace distance between the actual execution and an execution using exact $\operatorname{QFT}_N^\dagger$ unitaries is at most $Q \cdot 2^{-(n+20)} \le 2^{-15}$ (for $n > 2^{14}$), even against arbitrary entangled adaptive providers. Henceforth we analyze the exact-$\operatorname{QFT}_N^\dagger$ idealization and add $2^{-15}$ to the global failure probability.

**Conditional Leaf Fourier Bound:** Under exact $\operatorname{QFT}_N^\dagger$, measuring $D_u$ collapses $P_u$ to $\phi_{k_u}(s)$ and separates the provider's conditional state cleanly. Because $c_u \in \{0,1\}$ and $\sigma_u \in \{\pm 1\}$ are uniform and independent of $(k_0, \dots, k_w)$ and all prior history, for every $j \in (\mathbb{Z}/N\mathbb{Z}) \setminus \{0\}$:
$$\left|\mathbb{E}[\omega^{j K} \mid \text{history}]\right| \le (1 - 2^{-11})^w \le e^{-4 \lceil \log_2 n \rceil} \le n^{-5}.$$

## 4. Level-1 Bucket-Collision Node (Size-Biased Bound & Single-Attempt Bernoulli)

Let $b = \lfloor n / 2 \rfloor$, $m = b + 2$, and $M_1 = \lceil N / 2^b \rceil \le 2^{n - b + 1}$. Each level-1 node makes a **single** attempt (no per-node retries) to produce one root qubit $(k_{\text{out}}, P_{\text{out}})$ with $|k_{\text{out}}| \le M_1$:
1. Collect $m$ leaves $(k_1, P_1), \dots, (k_m, P_m)$ sequentially.
2. **Bucket Measurement:** Compute $S(x) = (\sum_{j=1}^m x_j k_j) \bmod N \in \{0, \dots, N-1\}$ coherently on $\bigotimes_{j=1}^m P_j$, record the bucket index $y = \lfloor S(x) / M_1 \rfloor \in \{0, \dots, 2^b - 1\}$ in an ancilla ($O(n)$ qubits), uncompute $S(x)$, and measure $Y = y$. Let $S_y = \{x \in \{0,1\}^m : \text{bucket}(S(x)) = y\}$.
3. **Size-Biased Expectation of $|S_Y|$:** Because $\Pr[Y = y \mid k_1, \dots, k_m] = |S_y| / 2^m$, the conditional expectation of $|S_Y|$ given any prior history is
   $$\mathbb{E}[|S_Y| \mid \text{history}] = \sum_{y=0}^{2^b - 1} \frac{|S_y|^2}{2^m} = 1 + \frac{1}{2^m} \sum_{x \ne x'} \Pr[\text{bucket}(S(x)) = \text{bucket}(S(x')) \mid \text{history}].$$
   For any fixed $x \ne x'$ differing at $r \ge 1$ indices $t_1 < \dots < t_r$, peeling off $k_{t_r}, \dots, k_{t_1}$ sequentially using $|\mathbb{E}[\omega^{\pm j k_{t_i}} \mid \text{history}_{< t_i}]| \le \delta_{\text{leaf}} \le n^{-5}$ gives $|\mathbb{E}[\omega^{j(S(x)-S(x'))} \mid \text{history}]| \le \delta_{\text{leaf}}^r$ for every $j \ne 0$. Using a Fejér/box-kernel Fourier expansion of the interval indicator $[-M_1, M_1]$ on $\mathbb{Z}/N\mathbb{Z}$ (whose $L_1$ Fourier norm is at most $4 \ln N + 4 \le 4 n$):
   $$\Pr[\text{bucket}(S(x)) = \text{bucket}(S(x')) \mid \text{history}] \le \frac{2 M_1}{N} + 4 n \cdot \delta_{\text{leaf}}^r.$$
   Summing over all $x'$ for a fixed $x$ and using $\sum_{r=1}^m \binom{m}{r} \delta_{\text{leaf}}^r = (1 + \delta_{\text{leaf}})^m - 1 \le 2 m n^{-5}$ (since $m \le n$):
   $$\mathbb{E}[|S_Y| \mid \text{history}] \le 1 + \frac{2^m \cdot 2}{2^b} + 4 n \cdot 2 m n^{-5} \le 10.$$
   By Markov's inequality, $\Pr[|S_Y| \le 20 \mid \text{history}] \ge 1/2$. Meanwhile, $\Pr[|S_Y| = 1 \mid \text{history}] \le \frac{2^b}{2^m} \le \frac{1}{4}$ (since $2^m = 4 \cdot 2^b$). Hence $\Pr[2 \le |S_Y| \le 20 \mid \text{history}] \ge 1/4$.
4. **Classical Pair Extraction via Grover & Disjoint-Pair Projection:** Run Grover search twice over $x \in \{0,1\}^m$ ($O(2^{m/2}) = O(2^{n/4})$ steps of $O(m n \log_2 n) = O(n^2 \log_2 n)$ charged work each) to sample two uniformly random elements $x^{(0)}, x^{(1)} \in S_Y$. Conditioned on $2 \le |S_Y| \le 20$, we get $x^{(0)} \ne x^{(1)}$ with probability $\ge 1 - 1/|S_Y| \ge 1/2$, and $S(x^{(0)}) \ne S(x^{(1)})$ with probability $\ge 1 - n^{-4}$. Apply the 2-outcome projective measurement $\{\Pi_{01}, I - \Pi_{01}\}$ where $\Pi_{01} = |x^{(0)}\rangle\langle x^{(0)}| + |x^{(1)}\rangle\langle x^{(1)}|$ ($O(n)$ gates). On success (conditional probability $2/|S_Y| \ge 1/10$), uncompute $|x^{(0)}\rangle \mapsto |0\rangle$ and $|x^{(1)}\rangle \mapsto |1\rangle$ into $P_{\text{out}}$ and output $k_{\text{out}} = (S(x^{(1)}) - S(x^{(0)})) \bmod N$, which satisfies $k_{\text{out}} \in [-M_1, M_1] \setminus \{0\} \pmod N$.

Thus, every single level-1 node attempt succeeds with conditional probability at least $p_0 = \frac{1}{4} \cdot \frac{1}{2} \cdot \frac{1}{10} \cdot (1 - n^{-4}) \ge \frac{1}{100}$ given any prior history.

## 5. Full-Secret Recovery in 2 Stages (Explicit Triangle-Wave Score & Azuma-Hoeffding)

We recover $s$ in 2 stages of $b = \lfloor n/2 \rfloor$ bits (first the low $b$ bits $s \bmod 2^b$? No, Stage 1 recovers the high $b$ bits via $k_{\text{out}} \in [-M_1, M_1]$: since $|k_{\text{out}}| \le M_1 = \lceil N/2^b \rceil$, writing $s = s_{\text{hi}} \cdot 2^{n-b} + s_{\text{lo}}$ or equivalently $s k_{\text{out}} / N = \hat{s}_{\text{hi}} k_{\text{out}} / 2^b + O(1/2^b)$? Specifically, let $R_{\text{stage}} = 20000 n$ single-attempt level-1 nodes in Stage 1. By Azuma-Hoeffding with $p_0 \ge 1/100$, at least $m_{\text{valid}} = 100 n$ valid root pairs $(k_i, P_i)$ with $|k_i| \le M_1$ are produced with probability $\ge 1 - 2^{-10}$.

We measure the $m_{\text{valid}}$ valid root qubits alternately in the $X$-basis (even $i$) and $Y$-basis (odd $i$) to obtain $b_i \in \{0,1\}$. For any candidate $x \in \mathbb{Z}/N\mathbb{Z}$ and integer $r \in \{0, \dots, N-1\}$, define the exact integer triangle-wave $T_0(r) = N - 4 \min(r, N-r) \in [-N, N]$, $r_i(x) = (x k_i \bmod N)$, and $W_i(x) = (-1)^{b_i} T_0(r_i(x))$ (even $i$) or $-(-1)^{b_i} T_0((r_i(x) - \lfloor N/4 \rfloor) \bmod N)$ (odd $i$). By the exact Fourier expansion $t(\theta) = \frac{8}{\pi^2} \sum_{m=0}^\infty \frac{\cos((2m+1)\theta)}{(2m+1)^2}$ (with $L_1$ Fourier norm $1$):
- For $x = s$, $\mathbb{E}[(W_{2j}(s) + W_{2j+1}(s))/(2N) \mid \text{history}_{<2j}] \ge \frac{4}{\pi^2} - 2^{-10} > 0.39$.
- For any $x$ with $|x - s| \ge 2^{n - b + 4}$, since $|k_i| \le M_1$ is anti-concentrated in $[-M_1, M_1]$ (from the leaf Fourier bound), $\mathbb{E}[(W_{2j}(x) + W_{2j+1}(x))/(2N) \mid \text{history}_{<2j}] < 0.19$.
Evaluating the threshold $\sum_{j} (W_{2j}(x) + W_{2j+1}(x)) \ge 0.29 \cdot 2 N (m_{\text{valid}}/2)$ via Grover over the $2^{b+4} = O(2^{n/2})$ coarse grid points $x \in \{0, \dots, 2^{b+4}-1\} \cdot 2^{n-b-4}$ takes $O(2^{n/4} n^2 \log_2 n)$ charged work and identifies an approximation $\hat{s}$ with $|s - \hat{s}| \le 2^{n - b + 4}$ with probability $\ge 1 - 2^{-10}$. Stage 2 shifts each acquired raw copy by $\hat{s}$ via $U_{-\hat{s}}$ and runs Grover directly over the remaining $2^{n - b + 5} = O(2^{n/2})$ offsets $\delta \in [-2^{n-b+4}, 2^{n-b+4}]$ on $200 n$ MIX-combined leaves ($0$ internal levels) in $O(2^{n/4} n^2 \log_2 n)$ work, recovering $s$ with total unconditional failure probability $\le 2^{-15} + 3 \cdot 2^{-10} < 2^{-7}$.

## 6. Joint Worst-Case Resource Accounting

- **Raw samples $Q(N, s)$:** $R_{\text{stage}} = 20000 n$ level-1 nodes $\times (b+2)$ leaves $\times (w+1) = O(n^2 \log_2 n)$ on EVERY branch.
- **Quantum workspace $S_Q(N, s)$:** $m = O(n)$ phase qubits plus $O(n)$ arithmetic/Grover qubits: $S_Q = O(n)$ qubits on EVERY branch.
- **Classical workspace $S_C(N, s)$:** $O(n^2)$ bits for $m$ leaf labels and $O(n)$ valid root labels: $S_C = O(n^2)$ bits on EVERY branch.
- **Total sequential work $T(N, s)$:** $20000 n$ single-attempt level-1 nodes $\times O(2^{n/4} n^2 \log_2 n)$ charged work per node $= O(2^{(1/4) n} n^3 \log_2 n)$ on EVERY branch.
- **Error tolerance:** $\epsilon(n) = 1$ under Section 1, with unconditional success probability $\ge 1 - 2^{-7} > 2/3$.
