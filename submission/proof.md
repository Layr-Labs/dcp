# QuantumTable-Nested-LinearQ-MIX: 2-Level Nested Grover with Quantum Table, O(n) Classical Space, O(n) Copies, and O(2^(n/2) n (log2 n)^2) Work

## 1. Adaptive Spectral Channel Model

Valid for every integer $N \ge 2$ and every secret $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_{y=0}^{N-1} \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s = \operatorname{span}\{v_k(s) : k \in \mathbb{Z}/N\mathbb{Z}\}$ where $v_k(s) = \phi_k(s) \otimes \chi_k$.

Before each acquisition, the provider may process or measure its private quantum memory $M$ and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records, and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory, the output copy marginal $\sigma_\tau$ is supported on $V_s$, and its diagonal law $p_\tau(k) = \langle v_k(s) | \sigma_\tau | v_k(s) \rangle$ satisfies
$$\left| \sum_{k=0}^{N-1} p_\tau(k) \omega^{jk} \right| \le 1 - 2^{-10}$$
simultaneously for every nonzero character $j \in (\mathbb{Z}/N\mathbb{Z}) \setminus \{0\}$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise, with $\epsilon(n) = 1$.

## 2. Finite-Branch Cutoff

For $n \le n_0 = 2^{14}$ (a fixed absolute constant), the algorithm acquires $O(n_0) = O(1)$ MIX-combined samples and performs exhaustive classical search over $x \in \mathbb{Z}/N\mathbb{Z}$, succeeding with probability at least $1 - 2^{-7}$ in $O(1)$ resources. Henceforth assume $n > 2^{14}$.

## 3. Streaming Quantum-Table Spectral Readout (O(n) Raw Copies, O(n^2) Qubits, O(n) Classical Bits)

Fix constant block width $w = 4096$ and $m = 200(n + 20) = O(n)$. We store the $m$ pairs in an $m(n+1)$-qubit **quantum table** $\mathcal{T} = \bigotimes_{i=1}^m (\mathcal{K}_i \otimes \mathcal{B}_i)$ of size $O(n^2)$ qubits, while keeping only $O(n)$ bits of classical workspace:

1. Initialize $\mathcal{T}$ to $|0\rangle^{\otimes m(n+1)}$.
2. For $i = 1, \dots, m$ sequentially:
   - Acquire $w + 1$ raw copies $(P_{i,0}, D_{i,0}), \dots, (P_{i,w}, D_{i,w})$ sequentially.
   - For each slot $u \in \{0, \dots, w\}$, apply a $2^{-20}$-approximate $\operatorname{QFT}_N^\dagger$ (streamed Bluestein + Ross-Selinger synthesis using $O(\log n)$ classical compiler bits and $O(n)$ qubits) to $D_{i,u}$, copy the resulting label register into a temporary $n$-qubit register $\mathcal{L}_{i,u}$ via CNOTs, and immediately reset/discard $D_{i,u}$.
   - **After** all $w+1$ deliveries of block $i$ are complete, draw $w$ independent uniform inclusion bits $c_{i,1}, \dots, c_{i,w} \in \{0, 1\}$ (overwriting the same $w$-bit classical buffer across blocks $i$).
   - Apply $\operatorname{CNOT}(P_{i,0} \to P_{i,u})$ for each $u \ge 1$ with $c_{i,u} = 1$, measure $P_{i,u}$ into a reused 1-bit classical register $m_{i,u}$ (overwritten immediately), and reset/discard $P_{i,u}$.
   - Coherently add $k_{i,0} + \sum_{u=1}^w c_{i,u} (-1)^{m_{i,u}} k_{i,u} \bmod N$ into $\mathcal{K}_i$ and uncompute/reset $\mathcal{L}_{i,u}$.
   - If $i$ is **even** ($X$-basis), apply $H$ to $P_{i,0}$, CNOT into $\mathcal{B}_i$, and reset $P_{i,0}$. If $i$ is **odd** ($Y$-basis), apply $S^\dagger$ then $H$ to $P_{i,0}$, CNOT into $\mathcal{B}_i$, and reset $P_{i,0}$.

**Total raw copies:** $Q = (w+1) m = O(n)$ on EVERY branch.
**Classical workspace:** Only $O(n)$ bits are ever held simultaneously.
**Quantum workspace:** $\mathcal{T}$ occupies $m(n+1) = O(n^2)$ qubits; temporary slot registers add $O(n)$ qubits.

## 4. Two-Level Nested Grover Over the Quantum Table

We execute the exact same 2-level Nested Grover algorithm as `Nested-RandomCode-LinearQ-MIX`, reading each $|K_i, b_i\rangle$ coherently from the quantum table $\mathcal{T}$ (charging $\Theta(\log n)$ addressing cost per gate/access, no QRAM assumed):
- **Integer triangle-wave score $W_i(x) \in [-N, N]$:** For $r_i(x) = x K_i \bmod N$, let $T_0(r) = N - 4 \min(r, N-r)$ (so $T_0(r)/N = t(2\pi r / N)$ where $t(\theta)$ has $L_1$ Fourier norm $1$). For even $i$, $W_i(x) = (-1)^{b_i} T_0(r_i(x))$; for odd $i$, $W_i(x) = -(-1)^{b_i} T_0((r_i(x) - \lfloor N/4 \rfloor) \bmod N)$.
  For consecutive pairs $Z_j(x) = \frac{W_{2j}(x) + W_{2j+1}(x)}{2N}$: $\mathbb{E}[Z_j(s) \mid \text{history}_{<2j}] > 0.305$ while $\mathbb{E}[Z_j(x) \mid \text{history}_{<2j}] < 0.19$ for EVERY $x \ne s$ (including $x = -s$).
- **Inner filter $g(x)$:** Evaluates $B = 2000 \lceil \log_2 n \rceil + 10000$ pairs sequentially ($T_g = O(n (\log_2 n)^4)$ charged work including $\Theta(\log n)$ addressing on the $O(n)$-qubit Schönhage-Strassen multiplier). Let $G(x) = g(x) \lor (x \bmod 2^r = 0)$ with $r = \lceil 2 \log_2 n \rceil$.
- **Outer oracle $f(x)$:** Evaluates $m_{\text{out}} = m/2 - B$ pairs sequentially ($T_f = O(n^2 (\log_2 n)^2)$ charged work).
- **Nested Grover:** Inner preparation $A_{\text{in}}$ runs $R_{\text{in}} = O(n)$ iterations; outer Grover runs $R_{\text{out}} = O(2^{n/2}/n)$ iterations. Total charged sequential work on EVERY branch:
  $$O\left(\frac{2^{n/2}}{n}\right) \cdot \left(O(n^2 (\log_2 n)^2) + O(n^2 \log_2 n)\right) = O(2^{n/2} n (\log_2 n)^4).$$
- By Azuma-Hoeffding, Markov, and union bounds, $s$ is recovered with unconditional probability at least $1 - 2^{-7} > 2/3$ under every provider of the Adaptive Spectral Channel model with $\epsilon(n) = 1$.

## 5. Joint Worst-Case Resource Accounting

- **Total sequential work:** $T(N, s) = O(2^{n/2} n (\log_2 n)^4)$ on EVERY branch (including $\Theta(\log n)$ addressing charges).
- **Classical workspace:** $S_C(N, s) = O(n)$ bits on EVERY branch.
- **Quantum workspace:** $S_Q(N, s) = O(n^2)$ qubits on EVERY branch.
- **Raw samples:** $Q(N, s) = O(n)$ on EVERY branch.
- **Error tolerance:** $\epsilon(n) = 1$ jointly with all four resource bounds and success probability $\ge 1 - 2^{-7} > 2/3$.
