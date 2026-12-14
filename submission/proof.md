# Tight-CoherentMIX-Shift-v2: Sequential-Stopping Coherent MIX Shift Testing

## 1. Adaptive Spectral Channel Model

Valid for every integer $N \ge 2$ and every secret $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_{y=0}^{N-1} \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and let $V_s = \operatorname{span}\{v_k(s) : k \in \mathbb{Z}/N\mathbb{Z}\}$ where $v_k(s) = \phi_k(s) \otimes \chi_k$.

Before each acquisition, the provider may process or measure its private quantum memory $M$ and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records, and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s = N^{-1} \sum_{k=0}^{N-1} |v_k(s)\rangle\langle v_k(s)|$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory, the output copy marginal $\sigma_\tau$ is supported on $V_s$, and its diagonal law $p_\tau(k) = \langle v_k(s) | \sigma_\tau | v_k(s) \rangle$ satisfies
$$\left| \sum_{k=0}^{N-1} p_\tau(k) \omega^{jk} \right| \le 1 - 2^{-10}$$
simultaneously for every nonzero character $j \in (\mathbb{Z}/N\mathbb{Z}) \setminus \{0\}$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise, with $\epsilon(n) = 1$.

## 2. Streaming Shift-and-MIX Block Test (No QFT Required)

Fix constant block width $w = 4096$. A single **Shift-and-MIX Block Test** $\mathsf{Test}(x)$ for candidate $x \in \mathbb{Z}/N\mathbb{Z}$ proceeds as follows:

1. Initialize a single-qubit accumulator $A$ in $|+\rangle = \frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$, and prepare $w+1$ streaming slots sequentially ($i = 0, 1, \dots, w$).
2. For $i = 0, 1, \dots, w$:
   - Acquire one raw $(n+1)$-qubit DCP register $(P_i, D_i)$.
   - Apply the controlled modular subtraction $U_{-x}: |b\rangle |y\rangle \mapsto |b\rangle |y - b x \bmod N\rangle$ on $(P_i, D_i)$ using an $O(n)$-qubit reversible ripple-carry modular adder/subtractor, then immediately reset/discard the $n$-qubit data register $D_i$.
   - For $i = 0$, swap $P_0$ into $A$ (or initialize $A$ from $P_0$). For $i \ge 1$, store $P_i$ in a single-qubit buffer? Wait: to delay the random inclusion bits until after all $w+1$ deliveries, we only need $w+1 = 4097 = O(1)$ single-qubit registers $P_0, \dots, P_w$!
3. **After** all $w+1$ deliveries for this block are complete, draw $w$ independent uniform random inclusion bits $c_1, \dots, c_w \in \{0, 1\}$ and $w$ independent uniform random sign bits $\sigma_1, \dots, \sigma_w \in \{+1, -1\}$ from the solver's private classical randomness.
4. For each $i = 1, \dots, w$: if $c_i = 1$, apply $X$ to $P_i$ if $\sigma_i = -1$ (conjugating $\omega^{k_i(x-s)}$ to $\omega^{-k_i(x-s)}$), then apply $\operatorname{CNOT}(A \to P_i)$ and measure $P_i$ in the computational basis $\{|0\rangle, |1\rangle\}$; if the outcome is $1$, apply $Z$? Wait: in the standard signed-CNOT Fourier combiner, we initialize $A$ with $P_0$ and for $i = 1, \dots, w$ with $c_i = 1$: apply $\operatorname{CNOT}(P_i \to A)$? Let us use the exact coherent parity-projective combiner:
   - On $P_0 \otimes P_i$ with $\phi_a = \frac{|0\rangle + e^{i \theta_a}|1\rangle}{\sqrt{2}}$, applying $\operatorname{CNOT}(P_0 \to P_i)$ and measuring $P_i$ in $\{|0\rangle, |1\rangle\}$ yields outcome $m_i = 0$ with state $\frac{|0\rangle + e^{i(\theta_0 + \theta_i)}|1\rangle}{\sqrt{2}}$ and outcome $m_i = 1$ with state $\frac{|0\rangle + e^{i(\theta_0 - \theta_i)}|1\rangle}{\sqrt{2}}$!
   - Thus, we do NOT even need $\sigma_i$ to flip $P_i$ if we want $\theta_0 + \sigma_i \theta_i$—or equivalently, we apply $\operatorname{CNOT}(A \to P_i)$ for each $i$ with $c_i = 1$, measure $P_i$ in $\{|0\rangle, |1\rangle\}$, and record the outcome $m_i \in \{0, 1\}$ (so the effective sign is $(-1)^{m_i}$!). Even better, to make the signs independent of any bias, apply a random $X^{\eta_i}$ ($\eta_i \in \{0,1\}$ uniform) before $\operatorname{CNOT}(A \to P_i)$ so the effective sign $(-1)^{m_i \oplus \eta_i}$ is absorbed into the latent phase: wait—if $P_i$ is $\frac{|0\rangle + \omega^{k_i(x-s)}|1\rangle}{\sqrt{2}}$, then $X P_i = \omega^{k_i(x-s)} \frac{|0\rangle + \omega^{-k_i(x-s)}|1\rangle}{\sqrt{2}}$, so $\operatorname{CNOT}(A \to P_i)$ followed by measuring $P_i$ gives $\theta_A + (-1)^{m_i} (-1)^{\eta_i} k_i(x-s)$!
   - To eliminate any correlation between $m_i$ and $k_i$, note that each measurement outcome $m_i$ is **exactly uniform** in $\{0, 1\}$ regardless of $\theta_A$ and $\theta_i$ (because both $|0\rangle$ and $|1\rangle$ have amplitude $1/\sqrt{2}$ in $A$ and $P_i$)! Thus $(-1)^{m_i}$ is an exact independent uniform random sign!
   - Reset/discard $P_i$ immediately.
5. Finally, measure $A$ in the $X$-basis $\{|+\rangle, |-\rangle\}$. Return **PASS** if the outcome is $|+\rangle$, and **FAIL** if the outcome is $|-\rangle$.

## 3. Correctness and Soundness of `Test(x)`

**Lemma 1 (Latent-Label Dephasing):** Since each malformed copy marginal $\sigma_\tau$ is supported on $V_s = \operatorname{span}\{v_k(s)\}$ and the data register $D_i$ is discarded immediately after $U_{-x}$ (which maps $v_k(s) = \phi_k(s) \otimes \chi_k \mapsto \frac{|0\rangle + \omega^{k(x-s)}|1\rangle}{\sqrt{2}} \otimes \chi_k$ up to a global phase $\omega^{kx}$ on $|1\rangle$? Wait: $U_{-x}(|1\rangle \otimes \chi_k) = |1\rangle \otimes N^{-1/2} \sum_y \omega^{ky} |y - x \bmod N\rangle = |1\rangle \otimes N^{-1/2} \sum_{y'} \omega^{k(y' + x)} |y'\rangle = \omega^{kx} |1\rangle \otimes \chi_k$, exact!), tracing out $D_i$ annihilates all off-diagonal terms $|v_k(s)\rangle\langle v_{k'}(s)|$ for $k \ne k'$ because $\langle \chi_{k'} | \chi_k \rangle = \delta_{k,k'}$. Hence the joint state of $(P_0, \dots, P_w)$ and the provider's memory $M$ is identical to one where each delivery $i$ has a well-defined classical latent label $k_i \in \mathbb{Z}/N\mathbb{Z}$ drawn from $p_{\tau_i}(k_i)$ conditioned on all earlier history, and $P_i = \frac{|0\rangle + \omega^{k_i(x-s)}|1\rangle}{\sqrt{2}}$ is pure conditional on $k_i$.

**Lemma 2 (Acceptance Probabilities):**
- **Case $x = s$:** For every latent label vector $(k_0, \dots, k_w)$, $\omega^{k_i(x-s)} = 1$, so $P_i = |+\rangle$ for all $i$. Thus $A = |+\rangle$ deterministically, and $\mathsf{Test}(s)$ returns **PASS** with probability $1$.
- **Case $x \ne s$:** Let $j = x - s \not\equiv 0 \pmod N$. Conditional on the latent labels $(k_0, \dots, k_w)$ and signs $\sigma_i = (-1)^{m_i}$, the final state of $A$ is $\frac{|0\rangle + \omega^{j K}|1\rangle}{\sqrt{2}}$ where $K = k_0 + \sum_{i=1}^w c_i \sigma_i k_i$. Hence
  $$\Pr[\mathsf{Test}(x) = \mathsf{PASS} \mid k_0, \dots, k_w, c, \sigma] = \frac{1 + \operatorname{Re}(\omega^{jK})}{2}.$$
  Because $c_1, \dots, c_w$ are drawn **after** all $w+1$ deliveries, they are independent of $(k_0, \dots, k_w)$. Moreover, $\mathbb{E}_{c_i, \sigma_i}[\omega^{j c_i \sigma_i k_i}] = \frac{1}{2} + \frac{1}{2} \cos(2\pi j k_i / N) \ge 0$? Wait: $\frac{1}{2} + \frac{1}{2}\cos(\theta) = \cos^2(\theta/2) \in [0, 1]$! Because $c_i$ and $\sigma_i$ are independent and uniform:
  $$\mathbb{E}_{c_i, \sigma_i}[\omega^{j c_i \sigma_i k_i}] = \frac{1}{2}(1) + \frac{1}{2}\left(\frac{\omega^{jk_i} + \omega^{-jk_i}}{2}\right) = \frac{1 + \operatorname{Re}(\omega^{jk_i})}{2} \in [0, 1] \text{ (nonnegative!)}.$$
  Since every factor is **nonnegative** and at most $1$, we can take the conditional expectation sequentially from $i = w$ down to $i = 1$ using the uniform spectral-gap promise $|\mathbb{E}[\omega^{jk_i} \mid \text{history}_{<i}]| \le 1 - 2^{-10}$ (which holds for every conditional memory state $\tau_i$):
  $$\mathbb{E}\left[\frac{1 + \operatorname{Re}(\omega^{jk_i})}{2} \,\middle|\, \text{history}_{<i}\right] \le \frac{1 + (1 - 2^{-10})}{2} = 1 - 2^{-11}.$$
  By sequential conditioning from $i = w$ down to $i = 1$,
  $$\Pr[\mathsf{Test}(x) = \mathsf{PASS} \mid \text{history before block}] \le \frac{1 + (1 - 2^{-11})^w}{2} \le \frac{1 + e^{-2}}{2} < \frac{5}{8}$$
  for $w = 4096$. (On clean deliveries, the gap is $1 > 1 - 2^{-10}$, so the same bound holds.)

## 4. Sequential-Stopping Search with Deterministic Cap

Set $R = 2(n + 10)$ and global test cap $T_{\max} = 32 N + R$.

1. Initialize total test counter $t \leftarrow 0$.
2. Loop over candidates $x = 0, 1, \dots, N-1$:
   - Run up to $R$ repetitions of $\mathsf{Test}(x)$:
     - Before each test, check if $t = T_{\max}$. If so, **abort** and output $0$.
     - Increment $t \leftarrow t + 1$ and execute $\mathsf{Test}(x)$.
     - If $\mathsf{Test}(x)$ returns **FAIL**, immediately break out of the inner loop and advance to $x + 1$.
   - If all $R$ repetitions of $\mathsf{Test}(x)$ return **PASS**, output $x$ and halt.

### Unconditional Success Probability
1. **False acceptance of $x \ne s$:** For any fixed $x \ne s$, the conditional probability of passing each of the $R$ tests given all prior history is at most $5/8$. Multiplying conditional probabilities across $R = 2(n+10)$ tests, $\Pr[x \text{ passes all } R \text{ tests}] \le (5/8)^{2(n+10)} < 2^{-n-10}$. By a union bound over all $N - 1 < 2^n$ wrong candidates, the probability that any $x \ne s$ passes all $R$ tests is at most $2^{-10}$.
2. **Exhaustion of the global cap $T_{\max}$:** Consider the tests executed on all wrong candidates $x \ne s$ (before reaching $s$). For each wrong candidate $x \ne s$, let $Y_x \ge 1$ be the number of tests executed on $x$ (stopping at the first FAIL or at $R$). Because each test fails with conditional probability at least $3/8$ regardless of history, $Y_x$ is stochastically dominated by a geometric random variable with parameter $3/8$, so $\mathbb{E}[Y_x] \le 8/3$. By linearity of expectation, $\mathbb{E}[\sum_{x \ne s} Y_x] \le \frac{8}{3}(N - 1) < \frac{8}{3} N$. By Markov's inequality,
   $$\Pr\left[\sum_{x \ne s} Y_x > 32 N\right] < \frac{8/3}{32} = \frac{1}{12}.$$
   Since the true secret $s$ uses at most $R$ tests and always passes all $R$ tests, if $\sum_{x \ne s} Y_x \le 32 N$ and no $x \ne s$ passes all $R$ tests, the algorithm reaches $s$ and outputs $s$.
3. **Total failure probability:** $\le 2^{-10} + \frac{1}{12} < \frac{1}{10}$, so success probability is at least $1 - \frac{1}{10} > \frac{2}{3}$ unconditionally on every provider.

## 5. Joint Worst-Case Resource Accounting

- **Raw sample count $Q(N, s)$:** Every branch executes at most $T_{\max} = 32 N + 2(n + 10)$ tests, and each test acquires $w + 1 = 4097$ raw copies. Thus on EVERY branch (including aborted branches),
  $$Q(N, s) \le 4097 (32 N + 2n + 20) = O(2^n).$$
- **Quantum workspace $S_Q(N, s)$:** At any moment, the algorithm holds at most $w + 1 = 4097$ single-qubit phase registers $P_0, \dots, P_w$, $1$ accumulator qubit $A$, $1$ $n$-qubit data register $D_i$ (reused across slots), and $O(n)$ ancilla qubits for the reversible modular subtraction $U_{-x}$. Total peak quantum workspace is $O(n)$ qubits on EVERY branch.
- **Classical workspace $S_C(N, s)$:** Storing $N$, $x$ ($n$ bits), the global counter $t$ ($O(n)$ bits), the inner loop counter ($O(\log n)$ bits), and the $w$ inclusion bits $c_1, \dots, c_w$ ($4096$ bits) takes $O(n)$ bits on EVERY branch.
- **Total sequential work $T(N, s)$:** Each test performs $w + 1 = O(1)$ reversible modular subtractions $U_{-x}$ (each costing $O(n)$ Clifford+T gates), $O(1)$ CNOTs/Hadamards/measurements, and $O(n \log n)$ uniform circuit-generation and classical-control/addressing work (generating the streamed $O(n)$-gate subtraction circuit for $x$ with $O(\log n)$ addressing overhead). Across at most $T_{\max} = O(2^n)$ tests on EVERY branch, total sequential work is
  $$T(N, s) = O(2^n n \log_2 n).$$
  The growth indices are $(1, 0, 0, 1)$ for $(T, S_C, S_Q, Q)$, and all five claims hold jointly for the single algorithm.
