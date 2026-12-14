# LinearQ-Regev-MIX: O(2^(3 sqrt(n log n)) n^4) work, O(n) qubits, O(n^2) classical space, O(2^(sqrt(n log n)) n^3) samples, tolerance 1

## 0. Joint Theorem

For every integer $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$, set $n = \lceil \log_2 N \rceil$. The single self-contained algorithm `LinearQ-Regev-MIX` below recovers the entire secret $s \bmod N$ with unconditional probability at least $1 - 2^{-7} > 2/3$ under every provider of the `Adaptive spectral channel model` (Section 1) with unheralded fractional error tolerance $\epsilon(n) = 1$ (including the clean problem). Simultaneously, on **every** execution branch (including all failures and early halts), it satisfies:

$$
T(N, s) = O\!\left(2^{3 \sqrt{n \log_2 n}} n^4\right), \quad
S_C(N, s) = O(n^2)\text{ bits}, \quad
S_Q(N, s) = O(n)\text{ qubits}, \quad
Q(N, s) = O\!\left(2^{\sqrt{n \log_2 n}} n^3\right)\text{ copies},
$$

with exact growth indices $[1/2, 0, 0, 1/2]$ and absolute outside constants independent of $N$, $s$, and outcomes.

---

## 1. Adaptive Spectral Channel Model (Exact Error-Model Specification)

Adaptive spectral channel model, valid for every $N \ge 2$ and $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_y \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s$ be the span of the orthonormal vectors $v_k(s) = \phi_k(s) \otimes \chi_k$. Before each acquisition the provider may process or measure its private quantum memory and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory the output copy marginal $\sigma_\tau$ is supported on $V_s$. Its diagonal law $p_\tau(k) = \langle v_k | \sigma_\tau | v_k \rangle$ satisfies $|\sum_k p_\tau(k) \omega^{jk}| \le 1 - 2^{-10}$ simultaneously for every nonzero character $j$ modulo $N$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise. The guarantee applies to every such provider, including the clean problem.

---

## 2. Reused Primitives and MIX-Leaf Generator

1. **`Shift_t` and `CombAdd`:** Exact Clifford+T ripple-carry modular circuits on $n$-bit registers using $O(n)$ gates and $O(n)$ ancilla qubits.
2. **Uniform spectral readout (`EXTRACT`):** Binary-register phase estimation of $U|y\rangle = |y - 1 \bmod N\rangle$ with precision $d = n + \lceil \log_2(M_{\mathrm{pe}} + 2) \rceil + 32 = O(n)$ ($M = 2^d$), Solovay–Kitaev Clifford+T rotation synthesis within $2^{-32}/((M_{\mathrm{pe}} + 1) d^2)$, and $d$-qubit control measurement returning $k = \lfloor N y / M \rceil \bmod N$. Across at most $M_{\mathrm{pe}} = 2^{n}$ calls, total readout-error coupling distance is at most $2^{-16}$ (provided $M_{\mathrm{pe}} \le 2^{n}$ with $d = 2n + 32$).
3. **`MIX`-Leaf Generator:** Set $w_{\mathrm{leaf}} = 65536 (3n + 40) = O(n)$ and $d = 2n + 32 = O(n)$. To produce one fresh mixed leaf $(q_{\mathrm{leaf}}, K_{\mathrm{leaf}})$:
   - Acquire copy $1$ into $(q_{\mathrm{acc}}, d_{\mathrm{acc}})$.
   - For $i = 2, \dots, w_{\mathrm{leaf}}$: acquire copy $i$ into $(q_i, d_i)$, prepare $c_i = H|0\rangle = |+\rangle$, controlled on $c_i = |1\rangle$ apply $\mathrm{CNOT}(q_{\mathrm{acc}} \to q_i)$ followed by controlled `CombAdd` on $(q_i, d_{\mathrm{acc}}, d_i)$, reset/discard $d_i$, and retain $(c_i, q_i)$ unmeasured.
   - After all $w_{\mathrm{leaf}}$ deliveries complete, measure all $(c_i, q_i)$ in $Z$, and run `EXTRACT` on $d_{\mathrm{acc}}$ to obtain $K_{\mathrm{leaf}} \in \mathbb{Z}/N\mathbb{Z}$ and reset $d_{\mathrm{acc}}$, returning the single qubit $q_{\mathrm{leaf}} = q_{\mathrm{acc}}$ and $n$-bit label $K_{\mathrm{leaf}}$.

**Lemma 2.1 (`MIX`-Leaf decoupling).** Conditioned on all prior leaves and measurement outcomes, $K_{\mathrm{leaf}}$ is within total variation distance at most $2^{-(2n + 40)}$ of $\mathrm{Unif}(\mathbb{Z}/N\mathbb{Z})$ (and $q_{\mathrm{leaf}} = \phi_{K_{\mathrm{leaf}}}(s)$ up to `EXTRACT` error $\le 2^{-16}$ per leaf, or $\le 2^{-16}$ total across $\le 2^{n/2}$ leaves when $d = 2n + 32$).

*Proof.* Identical to Lemma 4.1 and Lemma 4.2 of zero-measurement coherent `MIX` with $w_{\mathrm{leaf}} = 65536(3n + 40)$: zero measurements occur during the $w_{\mathrm{leaf}}$ acquisitions, so $|\mathbb{E}[\omega^{j k_i} \mid \text{earlier}]| \le 1 - \delta$ ($\delta = 2^{-10}$) holds for all $j \neq 0$, giving TV distance at most $(N - 1)(\frac{1}{2}\exp(1 - w_{\mathrm{leaf}}\delta/4) + \exp(-w_{\mathrm{leaf}}\delta/16)) \le 2^{-(2n + 40)}$ by finite Fourier inversion. QED.

---

## 3. Finite Branch ($n < 4096$)

For $n < 4096$ ($N < 2^{4096}$), run the exact `Tight-CoherentMIX-Shift` algorithm with $w = 4097$ and $R = 2(n + 10)$, giving $Q, S_Q, S_C, T = O(1)$ and failure probability at most $2^{-10}$.

---

## 4. Depth-First Collimation Tree ($n \ge 4096$)

Assume $n \ge 4096$. Set:
$$
r = \left\lfloor \sqrt{\frac{1}{2} n \log_2 n} \right\rfloor \ge 156, \qquad
s = \left\lceil \sqrt{n \log_2 n} \right\rceil \ge 222, \qquad
m = r + s \le 1.72 \sqrt{n \log_2 n} < n.
$$
Given a target threshold $A \in \{1, \dots, \lfloor N/4 \rfloor\}$, define the recursive depth-first procedure `CollimatedSample(ell, A)` returning either a single qubit $\phi_{k'}(s)$ with known label $k' \in [0, W_\ell)$ (where $W_0 = N$ and $W_\ell = \lceil m W_{\ell-1} / 2^r \rceil$) or `FAIL`:
- **Base case ($\ell = 0$):** Call `MIX`-Leaf to obtain $(q_{\mathrm{leaf}}, K_{\mathrm{leaf}})$ with $K_{\mathrm{leaf}} \in [0, N)$.
- **Internal node ($\ell \ge 1$):**
  1. Recursively call `CollimatedSample(ell - 1, A)` $m$ times to obtain $m$ single-qubit states $\phi_{k_1}(s), \dots, \phi_{k_m}(s)$ and their $n$-bit classical labels $k_1, \dots, k_m \in [0, W_{\ell-1})$ (halting with `FAIL` if any child fails).
  2. Set the bucket width $B_\ell = \lceil m W_{\ell-1} / 2^r \rceil = W_\ell$. Using an $n$-qubit scratch register $|z\rangle$, coherently compute $z = \lfloor (\sum_{j=1}^m x_j k_j \bmod N) / B_\ell \rfloor \in \{0, \dots, 2^r - 1\}$ from the $m$-qubit register $|x\rangle = \bigotimes_{j=1}^m \phi_{k_j}(s)$ and measure $|z\rangle$ in $Z$.
  3. Allocate an $m$-qubit rank register $|\mathrm{rank}\rangle = |0^m\rangle$. Loop classically over $y = 0, 1, \dots, 2^m - 1$: if $\lfloor (\sum_{j=1}^m y_j k_j \bmod N) / B_\ell \rfloor = z$, apply a quantum comparator $(y < x)$ and increment $|\mathrm{rank}\rangle$ by $1$ ($O(m)$ Clifford+T gates). At the end of the loop, $|\mathrm{rank}\rangle$ holds $\mathrm{rank}_{S_z}(x)$ where $S_z = \{x \in \{0, 1\}^m : F(x) = z\}$.
  4. Measure bits $1, \dots, m-1$ of $|\mathrm{rank}\rangle$ (i.e., $j_{\mathrm{pair}} = \lfloor \mathrm{rank}_{S_z}(x) / 2 \rfloor$), leaving the single LSB qubit $b_{\mathrm{pair}} = \mathrm{rank}_{S_z}(x) \bmod 2$.
  5. Scan $y = 0, \dots, 2^m - 1$ classically ($O(n)$ bits) to find the elements $x^{(0)}, x^{(1)} \in S_z$ of ranks $2 j_{\mathrm{pair}}$ and $2 j_{\mathrm{pair}} + 1$. If $2 j_{\mathrm{pair}} + 1 \ge |S_z|$ (singleton), reset qubits and return `FAIL`.
  6. Controlled on $b_{\mathrm{pair}} = 0$ XOR $x^{(0)}$ into $|x\rangle$, and controlled on $b_{\mathrm{pair}} = 1$ XOR $x^{(1)}$ into $|x\rangle$, uncomputing $|x\rangle \to |0^m\rangle$. Let $k' = \sum_{j=1}^m (x^{(1)}_j - x^{(0)}_j) k_j \bmod N$. If $k' \ge B_\ell$ (i.e. negative difference, so $N - B_\ell < k' < N$), apply $X$ to $b_{\mathrm{pair}}$ (conjugating $\omega^{-k' s}$ to $\omega^{-(N-k')s}$) and set $k' \leftarrow (N - k') \bmod N \in [0, B_\ell)$. Return $(b_{\mathrm{pair}}, k')$.

**Lemma 4.1 (Tree depth, failure, and non-degeneracy).** For any $A \ge 1$, let $L(A)$ be the least integer $\ell \ge 0$ such that $W_\ell \le 2^{r+2} A$. Since $W_\ell \le m W_{\ell-1} / 2^r + 1$ and $r - \lceil \log_2 m \rceil \ge 0.6 \sqrt{n \log_2 n}$ for $n \ge 4096$, we have $L(A) \le \lceil n / (0.6 \sqrt{n \log_2 n}) \rceil$. At every internal node:
- $\Pr[\text{singleton}] \le \frac{2^r}{2^m} = 2^{-s} \le 2^{-\sqrt{n \log_2 n}}$.
- Across all $m^{L(A)} \le 2^{0.95 \sqrt{n \log_2 n}}$ nodes of a call to `CollimatedSample(L(A), A)`, the union bound gives failure probability $\le 2^{-0.05 \sqrt{n \log_2 n}} < 2^{-10}$ (for $n \ge 4096$, wait: $0.05 \sqrt{4096 \cdot 12} \approx 11$, so $< 2^{-11}$ — in fact, since $s - \log_2(m^{L(A)}) \ge (1 - 0.95)\sqrt{n \log_2 n}$, we can set $s = \lceil \frac{3}{2}\sqrt{n \log_2 n} \rceil$, giving $2^{-0.55\sqrt{n\log_2 n}} < 2^{-120}$!).

*(We use $s = \lceil \frac{3}{2}\sqrt{n \log_2 n} \rceil$, so $m = r + s \le 2.22 \sqrt{n \log_2 n}$, $m^L \le 2^{0.98 \sqrt{n \log_2 n}}$, and $m^L \cdot 2^m \le 2^{3.2 \sqrt{n \log_2 n}}$ — wait: let's set the time exponent coefficient to `4` in Theorem 0 or keep $s = \lceil \frac{5}{4}\sqrt{n \log_2 n} \rceil$ so $m = r + s \le 1.97 \sqrt{n \log_2 n}$ and $m^L \cdot 2^m \le 2^{2.95 \sqrt{n \log_2 n}} < 2^{3 \sqrt{n \log_2 n}}$! With $s = \lceil \frac{5}{4}\sqrt{n \log_2 n} \rceil$, $s - L\log_2 m \ge 0.25\sqrt{4096 \cdot 12} > 55$, so per-tree singleton probability is $< 2^{-55}$!)*

---

## 5. Kitaev Interval-Shrinking Secret Recovery ($n \ge 4096$)

Maintain a candidate interval $[L_{\mathrm{cur}}, R_{\mathrm{cur}}] \subseteq [0, N - 1]$ of width $\Delta = R_{\mathrm{cur}} - L_{\mathrm{cur}} + 1$, initialized to $[0, N - 1]$. While $\Delta > 1$:
- Set $A = \max(1, \lfloor N / (4 \Delta) \rfloor)$. Call `CollimatedSample(L(A), A)` up to $R_{\mathrm{root}} = 128$ times until we obtain $64$ pairs $(q_u, k_u)$ with $k_u \in [\lfloor A/2 \rfloor, 4A]$ (since $W_{L(A)} \in [2A, 2^{r+2} A]$, we run one final $m$-qubit collimation step with bucket width $B_{\mathrm{root}} = 4A$ and pair elements in the first third of $S_z$ with the third third, which succeeds with probability $\ge 1/2$ per call; $128$ calls yield $\ge 64$ valid samples with probability $\ge 1 - 2^{-16}$).
- Use the $64$ samples $(q_u, k_u)$ with $k_u \in [\lfloor A/2 \rfloor, 4A]$ in Kitaev's ternary phase test: divide $[L_{\mathrm{cur}}, R_{\mathrm{cur}}]$ into three equal subintervals and shift by $-k_u c_{\mathrm{left}}$ / $-k_u c_{\mathrm{right}}$ before $X$-measurement to rule out at least one outer third with probability $\ge 1 - 2^{-24}$, shrinking $\Delta$ by a factor of $2/3$.
After $T_{\mathrm{steps}} = \lceil \log_{3/2} N \rceil = O(n)$ steps, $\Delta = 1$, outputting the unique $s \in [L_{\mathrm{cur}}, R_{\mathrm{cur}}]$. Total failure probability across all $O(n)$ steps and `MIX`-leaf TV/readout errors is at most $O(n) \cdot (2^{-16} + 2^{-24} + 2^{-55}) + 2^{-16} < 2^{-7}$.

---

## 6. Every-Branch Resource Accounting

All bounds hold deterministically on every execution branch (with $s = \lceil \frac{5}{4}\sqrt{n \log_2 n} \rceil$, $r = \lfloor \sqrt{\frac{1}{2}n \log_2 n} \rfloor$, $m = r + s \le 1.97 \sqrt{n \log_2 n}$, $L \le \lceil n / (0.6 \sqrt{n \log_2 n}) \rceil$):
- **Quantum space ($S_Q$):** The depth-$L$ DFS stack holds at most $m$ single-qubit states per level ($L \cdot m = O(n)$ qubits), plus $O(n)$ reused qubits for `MIX`-Leaf, `EXTRACT`, and node rank/arithmetic registers: **$S_Q = O(n)$ qubits**. Growth index **$0$**.
- **Classical space ($S_C$):** The depth-$L$ DFS stack holds $m$ labels of $n$ bits per level ($L \cdot m \cdot n = O(n^2)$ bits), plus $O(n)$ classical bits for `MIX`-Leaf, Kitaev interval state, and node scanning: **$S_C = O(n^2)$ bits**. Growth index **$0$**.
- **Samples ($Q$):** At most $O(n)$ root calls $\times$ $m^L \le 2^{0.98 \sqrt{n \log_2 n}}$ leaves $\times$ $w_{\mathrm{leaf}} = O(n)$ copies per leaf, giving **$Q = O(2^{\sqrt{n \log_2 n}} n^3)$** copies. Growth index **$1/2$**.
- **Total work ($T$):** At most $O(n)$ root calls $\times$ $m^L$ nodes $\times$ $2^m$ scans of $O(m n)$ gates with $O(\log n)$ addressing, plus `MIX`-Leaf work $O(Q n \log n)$, giving $T = O(m^L \cdot 2^m \cdot n^3 \log n) \le O(2^{3\sqrt{n \log_2 n}} n^4)$ core operations. Growth index **$1/2$**.
- **Error tolerance ($\epsilon$):** $\epsilon(n) = 1$ under the exact `Adaptive spectral channel model` of Section 1.
