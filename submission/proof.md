# Regev-D2-MIX: Depth-2 Streaming Pipelined Bucket-Collision Tree

## 1. Adaptive Spectral Channel Model

Valid for every integer $N \ge 2$ and every secret $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_{y=0}^{N-1} \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s = \operatorname{span}\{v_k(s) : k \in \mathbb{Z}/N\mathbb{Z}\}$, where $v_k(s) = \phi_k(s) \otimes \chi_k$.

Before each acquisition, the provider may process or measure its private quantum memory $M$ and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records, and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory, the output copy marginal $\sigma_\tau$ is supported on $V_s$, and its diagonal law $p_\tau(k) = \langle v_k(s) | \sigma_\tau | v_k(s) \rangle$ satisfies
$$\left| \sum_{k=0}^{N-1} p_\tau(k) \omega^{jk} \right| \le 1 - 2^{-10}$$
simultaneously for every nonzero character $j \in (\mathbb{Z}/N\mathbb{Z}) \setminus \{0\}$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise, with $\epsilon(n) = 1$.

## 2. Finite-Branch Cutoff

For $n \le n_0 = 2^{14}$ (a fixed absolute constant), the algorithm acquires $O(1)$ MIX-combined samples and performs exhaustive classical search over $x \in \mathbb{Z}/N\mathbb{Z}$, succeeding with probability at least $1 - 2^{-7}$ in $O(1)$ resources. Henceforth assume $n > 2^{14}$.

## 3. Leaf Acquisition via Streaming MIX

Fix constant block width $w = 4096$. Each **leaf** call produces one logical labelled phase qubit $(K, P)$ where $K \in \mathbb{Z}/N\mathbb{Z}$ is classical and $P = \frac{|0\rangle + \omega^{-s K}|1\rangle}{\sqrt{2}}$ is a single qubit:
1. Acquire $w + 1$ raw copies $(P_0, D_0), \dots, (P_w, D_w)$ sequentially.
2. For each slot $u \in \{0, \dots, w\}$, apply a $2^{-20}$-approximate $\operatorname{QFT}_N^\dagger$ (streamed Bluestein + Ross-Selinger synthesis using $O(\log n)$ classical compiler bits and $O(n)$ qubits) to $D_u$, measure to obtain $k_u \in \mathbb{Z}/N\mathbb{Z}$, and reset/discard $D_u$.
3. **After** all $w + 1$ deliveries are complete, draw independent uniform inclusion bits $c_1, \dots, c_w \in \{0, 1\}$, apply $\operatorname{CNOT}(P_0 \to P_u)$ for each $u \ge 1$ with $c_u = 1$, measure $P_u$ in $\{|0\rangle, |1\rangle\}$ to obtain $m_u \in \{0, 1\}$ (uniform sign $\sigma_u = (-1)^{m_u}$), and reset/discard $P_u$.
4. Output $K = k_0 + \sum_{u=1}^w c_u \sigma_u k_u \bmod N$ and the remaining qubit $P_0$.

Because every $D_u$ is measured in the $\chi_k$ basis and discarded, the provider's conditional state separates cleanly, and $|\mathbb{E}[\omega^{j K} \mid \text{history}]| \le (1 - 2^{-11})^w \le e^{-2} < 1/7$ for every $j \in (\mathbb{Z}/N\mathbb{Z}) \setminus \{0\}$.

## 4. Pipelined Interval-Shrinking Node at Level $\ell \in \{1, \dots, 1\}$

Let $b = \lfloor n / 2 \rfloor$ and $m = b + 2$. At level $\ell$, a node takes $m$ valid input pairs $(k_1, P_1), \dots, (k_m, P_m)$ from level $\ell - 1$ (where level $0$ is a leaf), with $|k_j| \le M_{\ell - 1}$ ($M_0 = N$, and $M_\ell = 2 m M_{\ell-1} / 2^b$). To obtain $m$ valid inputs without per-child retries, a level-$\ell$ node executes up to $M_{\text{try}} = 64 m$ child attempts sequentially (stopping once $m$ valid children are collected, or aborting if $64 m$ attempts yield fewer than $m$ valid children).

Given $m$ valid inputs $(k_1, P_1), \dots, (k_m, P_m)$:
1. **Bucket Measurement:** Compute $S(x) = \sum_{j=1}^m x_j k_j \in [-m M_{\ell-1}, m M_{\ell-1}]$ coherently on $\bigotimes_{j=1}^m P_j$ into an ancilla register storing the bucket index $y = \lfloor (S(x) + m M_{\ell-1}) / M_\ell \rfloor \in \{0, \dots, 2^b - 1\}$ (using $O(n)$ qubits for the accumulator, then uncomputing the low bits), and measure $y$.
2. **Classical Pair Extraction via Grover:** Since $m = b + 2$, the expected size of $S_y$ is $4$. Using Grover search over $x \in \{0, 1\}^m$ on the classical labels $k_1, \dots, k_m$ (computing $S(x)$ in $O(m n) = O(n^2)$ Clifford+T gates $\times$ $\Theta(\log n)$ addressing charge $= O(n^2 \log_2 n)$ charged work per Grover step, hence $O(2^{m/2} n^2 \log_2 n) = O(2^{(1/4) n} n^2 \log_2 n)$ total charged work in $O(n)$ qubits), enumerate up to $16$ elements of $S_y$ and use private random coins to pick a uniformly random distinct pair $(x^{(0)}, x^{(1)}) \in S_y \times S_y$ with $|S(x^{(1)}) - S(x^{(0)})| \ge M_\ell / 8$. By sequential conditional anti-concentration (guaranteed at level $1$ by the leaf Fourier bound $|\mathbb{E}[\omega^{jK}]| \le 1/7$, and preserved at levels $\ell \ge 2$ by random pair selection within $S_y$), this succeeds with conditional probability at least $1/4$ given any prior history.
3. **Disjoint-Pair Projection:** Apply the 2-outcome projective measurement $\{\Pi_{01}, I - \Pi_{01}\}$ where $\Pi_{01} = |x^{(0)}\rangle\langle x^{(0)}| + |x^{(1)}\rangle\langle x^{(1)}|$ (implemented via $O(m) = O(n)$ gates). On success (conditional probability $2 / |S_y| \ge 1/8$), uncompute $|x^{(0)}\rangle \mapsto |0\rangle$ and $|x^{(1)}\rangle \mapsto |1\rangle$ into a single output qubit $P_{\text{out}}$ and output $k_{\text{out}} = S(x^{(1)}) - S(x^{(0)})$, which satisfies $M_\ell / 8 \le |k_{\text{out}}| \le M_\ell$.

By Azuma-Hoeffding over the $M_{\text{try}} = 64 m$ sequential attempts and a union bound over all $R_{\text{stage}} = 200 n$ level-1 nodes, every internal node succeeds with probability at least $1 - 2^{-10}$ (for all $n > 2^{14}$).

## 5. Full-Secret Recovery in 2 Stages (Breaks $s \leftrightarrow -s$, Finite $L_1$ Fourier Norm)

At level $1$, each root output $(k_{\text{out}}, P_{\text{out}})$ satisfies $|k_{\text{out}}| \le M_{1} = (2m)^{1} N / 2^{1 b} \le 2^{n/2 + O(\log n)}$. We recover $s$ in $2$ stages of $\lceil n/2 \rceil$ bits (most-significant to least-significant), acquiring $R_{\text{stage}} = 200 n$ root qubits per stage (total $R_{\text{root}} = 400 n$ root qubits). In stage $t \in \{1, \dots, 2\}$ having recovered prefix $\hat{s}$, we shift each acquired raw copy by $\hat{s}$ via $U_{-\hat{s}}$ before MIX, run $2 - t$ shrinking levels, and measure the $200 n$ root qubits in alternating $X$-basis (even index) and $Y$-basis (odd index). We decode the next $b$ bits via Grover over $2^{b+2}$ candidates using the exact integer triangle-wave score $W_i(x)$ (with finite $L_1$ Fourier norm $= 1$, which breaks $s \leftrightarrow -s$ symmetry cleanly) in $O(2^{(1/4) n} n^2 \log_2 n)$ charged work. By Azuma-Hoeffding and a union bound over all $2$ stages, the entire $s$ is recovered with unconditional probability at least $1 - 2^{-7} > 2/3$.

## 6. Joint Worst-Case Resource Accounting

- **Raw samples $Q(N, s)$:** Each root qubit uses at most $(64 m)^{1} = O(n^{1})$ leaves, and each leaf uses $w + 1 = 4097$ raw copies. Across $R_{\text{root}} = 400 n$ root qubits, $Q(N, s) = O(n^2)$ on EVERY branch.
- **Quantum workspace $S_Q(N, s)$:** In DFS order, at most $1$ active levels each hold $m = O(n)$ phase qubits, plus $O(n)$ workspace qubits for arithmetic and Grover. Total: $S_Q = O(n)$ qubits on EVERY branch.
- **Classical workspace $S_C(N, s)$:** The DFS stack holds at most $1 m = O(n)$ classical labels of $O(n)$ bits each, plus $O(n^2)$ bits for the $200 n$ root labels in each stage. Total: $S_C = O(n^2)$ bits on EVERY branch.
- **Total sequential work $T(N, s)$:** In Stage 1, each of the $R_{\text{stage}} = 200 n$ root qubits is produced by a single level-1 internal node (total $O(n)$ internal nodes, since leaves perform no Grover search), each performing $O(1)$ Grover searches of cost $O(2^{(1/4) n} n^2 \log_2 n)$ (including $\Theta(\log n)$ addressing charges); Stage 2 uses $0$ internal shrinking levels and $1$ root Grover decoding of cost $O(2^{(1/4) n} n^2 \log_2 n)$. Total charged sequential work on EVERY branch:
  $$T(N, s) = O(2^{(1/4) n} n^3 \log_2 n).$$
- **Error tolerance:** $\epsilon(n) = 1$ under the Adaptive Spectral Channel model of Section 1, with unconditional success probability $\ge 1 - 2^{-7} > 2/3$.
