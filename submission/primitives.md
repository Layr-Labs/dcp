# REGEV-LINSC-SUBEXP1048576-MIX Primitive Subroutines in Clifford+T and Exact Integer Arithmetic

## 2. Primitive Subroutines

Throughout §§2–5, assume $n = \lceil \log_2 N \rceil \ge n_0 = 2^{20971520}$, with exact integer bit-length $\ell_n = \lfloor \log_2 n \rfloor \ge 20971520$, $20$-fold exact integer square root $r = \lfloor n^{1/1048576} \rfloor \ge 2^{20}$, block parameter $b = \lfloor n / (r + 1) \rfloor$, $d_{\max} = \lceil n / b \rceil$, $\mathrm{bl}_{2b} = \lfloor \log_2(2b) \rfloor + 1$, and $B_{\mathrm{leaf}} = d_{\max} \cdot \mathrm{bl}_{2b} < 1.01 n^{1/1048576} \log_2 n$ (`proof.md` §0). As proved in §5.2, $S_C = O(n)$ and $S_Q = O(n^2)$, so peak total allocated memory $M = S_C + S_Q = O(n^2)$ incurs an address fee of $\lceil \log_2(M + 2) \rceil = O(\log n)$ bit operations per indexed memory access or classically addressed gate. Each Toffoli gate is implemented by its standard exact $15$-gate Clifford+T decomposition ($7$ $T/T^\dagger$ gates, $6$ CNOTs, $2$ Hadamards; $S$ and $S^\dagger = S^3$ are Clifford). All ancillas are uncomputed and reset to $|0\rangle$ after each subroutine. Note that **REGEV-LINSC-SUBEXP1048576-MIX** uses **no QROM, no QFT, and no Solovay–Kitaev synthesis**: every quantum circuit consists solely of exact Clifford+T gates $\{H, S, S^\dagger, X, \mathrm{CNOT}, T, T^\dagger\}$.

### 2.1 Controlled Modular Arithmetic and Secret Shifting

For any $v \in \{0, 1, \dots, N-1\}$, define the permutation $f_v$ on $n$-bit strings by $f_v(y) = (y - v) \bmod N$ for $0 \le y < N$ and $f_v(y) = y$ for $N \le y < 2^n$; its inverse is $f_v^{-1}(y) = (y + v) \bmod N$ on $[0, N)$ and identity on $[N, 2^n)$. Ripple-carry $n$-bit comparison and addition/subtraction use $O(n)$ Boolean gates and ancilla qubits. Evaluating $f_v$ reversibly into a fresh $n$-qubit target register, swapping registers, and XORing $f_v^{-1}$ of the new register into the old register (all conditioned on a single control qubit) implements controlled-$f_v$ using $O(n)$ Clifford+T gates, $O(n)$ ancilla qubits, $O(n)$ classical working bits, and $O(n \log n)$ total charged work (including address fees $O(\log n)$).

Likewise, for any $b_t \in \{1, \dots, b\}$ and classical integer $c \in \{0, \dots, 2^{b_t} - 1\}$, controlled $b_t$-bit addition modulo $2^{b_t}$ ($|x\rangle|y\rangle \mapsto |x\rangle|(y + x c) \bmod 2^{b_t}\rangle$) uses standard ripple-carry addition with $O(b_t)$ Clifford+T gates, $O(b_t)$ ancilla qubits, $O(b_t)$ classical bits, and $O(b_t \log n)$ charged work.

### 2.2 Exact Fourier Decomposition and Kitaev Label Extraction

Let $\omega = e^{2\pi i / N}$ and define the orthonormal Fourier basis $|\chi_k\rangle = N^{-1/2}\sum_{y=0}^{N-1} \omega^{ky}|y\rangle$ for $k \in \{0, \dots, N-1\}$. For any $a \in \{0, \dots, N-1\}$, the modular shift permutation $S_a = f_a^{-1}$ satisfies $S_a |\chi_k\rangle = \omega^{-ka}|\chi_k\rangle$, so $|\chi_k\rangle$ is an exact eigenstate of $S_a$ with eigenvalue $e^{-2\pi i k a / N}$.

**Exact $X$- and $Y$-basis phase tests.** Prepare a fresh ancilla $|+\rangle = H|0\rangle$ and apply controlled-$S_a$ targeting the second register of a copy. On component $|\chi_k\rangle$, the ancilla becomes $(|0\rangle + e^{-2\pi i k a / N}|1\rangle)/\sqrt{2}$ while $|\chi_k\rangle$ is undisturbed:
- *$X$-test:* Apply $H$ to the ancilla and measure; set $X = (-1)^{\text{outcome}} \in \{-1, +1\}$, giving $\mathbb{E}[X] = \cos(2\pi k a / N)$.
- *$Y$-test:* Apply $S = \operatorname{diag}(1, i)$ then $H$ to the ancilla and measure; set $Y = (-1)^{\text{outcome}} \in \{-1, +1\}$, giving $\mathbb{E}[Y] = \sin(2\pi k a / N)$.

**Kitaev iterative label extractor.** Set the repetition parameter
$$
r_{\mathrm{est}} = 128\big(B_{\mathrm{leaf}} + 4(\ell_n + 1) + 100\big) = O(n^{1/1048576}\log_2 n).
$$
For each $j = n+1, n, \dots, 0$, let $a_j = 2^j \bmod N$, run $r_{\mathrm{est}}$ independent $X$-tests and $r_{\mathrm{est}}$ independent $Y$-tests with $S_{a_j}$ on the same second register (consuming only the single already-acquired copy), and accumulate the exact integer sums $C_j = \sum_{t=1}^{r_{\mathrm{est}}} X_{j,t}$ and $S_j = \sum_{t=1}^{r_{\mathrm{est}}} Y_{j,t}$ (each fitting in $O(\log n)$ bits), with empirical averages $\hat{c}_j = C_j / r_{\mathrm{est}}$, $\hat{s}_j = S_j / r_{\mathrm{est}}$. Define the eight integer octant vectors $D_0=(1000,0)$, $D_1=(707,707)$, $D_2=(0,1000)$, $D_3=(-707,707)$, $D_4=(-1000,0)$, $D_5=(-707,-707)$, $D_6=(0,-1000)$, $D_7=(707,-707)$, and choose $m_j \in \{0, \dots, 7\}$ maximizing $C_j D_{m,x} + S_j D_{m,y}$ (pure integer arithmetic; ties broken by smallest $m$).

**Lemma 2.1 (Octant Decoder Accuracy).** *Let $\theta \in [0, 2\pi)$ and $v = (\cos\theta, \sin\theta)$. If $|\hat{c} - \cos\theta| \le 1/8$ and $|\hat{s} - \sin\theta| \le 1/8$, then the selected octant $m^*$ satisfies $\|m^*/8 - \theta/(2\pi)\|_{\mathbb{R}/\mathbb{Z}} < 1/8$.*

*Proof.* Let $e_m = (\cos(2\pi m/8), \sin(2\pi m/8))$ and $d_m = D_m / 1000$, so $\|d_m - e_m\|_2 < 0.0002$. Let $m_0$ minimize $\beta_0 = |\theta - 2\pi m_0/8| \bmod 2\pi \le \pi/8$, and let $m$ be any octant with $\beta_1 = |\theta - 2\pi m/8| \bmod 2\pi \in [\pi/4, \pi]$, with $\gamma = \angle(e_{m_0}, e_m) \in \{\pi/4, \pi/2, 3\pi/4, \pi\}$ and $\|e_{m_0} - e_m\|_2 = 2\sin(\gamma/2) \ge 2\sin(\pi/8) > 0.765$. Checking all four angles $\gamma$ directly yields $v\cdot(e_{m_0} - e_m) \ge \sin(\pi/8)\|e_{m_0} - e_m\|_2 > 0.382\|e_{m_0} - e_m\|_2$. Meanwhile, $\|\hat{v} - v\|_2 \le \sqrt{2}/8 < 0.177$ gives $|(\hat{v} - v)\cdot(e_{m_0} - e_m)| < 0.177\|e_{m_0} - e_m\|_2$, and the rounding error $|\hat{v}\cdot((d_{m_0}-e_{m_0}) - (d_m - e_m))| \le 1.177 \cdot 0.0004 < 0.001\|e_{m_0} - e_m\|_2$. Hence $\hat{v}\cdot(d_{m_0} - d_m) > (0.382 - 0.177 - 0.001)\|e_{m_0} - e_m\|_2 > 0$, so no $m$ with $\beta_1 \ge \pi/4$ maximizes the dot product. $\square$

**Bottom-up dyadic reconstruction.** Set $\hat{\varphi}_{n+1} = m_{n+1}/8$. For $j = n, n-1, \dots, 0$, form $\psi^{(0)}_j = \hat{\varphi}_{j+1}/2$ and $\psi^{(1)}_j = \hat{\varphi}_{j+1}/2 + 1/2$, and set $\hat{\varphi}_j$ to whichever candidate minimizes $\|\psi^{(b)}_j - m_j/8\|_{\mathbb{R}/\mathbb{Z}}$ (exact dyadic arithmetic with denominator $2^{n+4-j}$). Whenever $|\hat{c}_j - \cos(2\pi 2^j k/N)| \le 1/8$ and $|\hat{s}_j - \sin(2\pi 2^j k/N)| \le 1/8$ for all $j$, induction gives $\|\hat{\varphi}_j - \{2^j k/N\}\|_{\mathbb{R}/\mathbb{Z}} < 2^{-(n+1-j)}/8$, so at $j = 0$, $\|\hat{\varphi}_0 - k/N\|_{\mathbb{R}/\mathbb{Z}} < 2^{-(n+4)} < 1/(16N)$, and exact integer rounding $\hat{k} = \lfloor N \hat{\varphi}_0 + 1/2 \rfloor \bmod N$ recovers $\hat{k} = k$ identically. Set $\tilde{k} = (N - \hat{k}) \bmod N$, reset the second register, and retain the single phase qubit.

**Error bound and cost.** By Hoeffding's inequality over $n+2$ indices and $2$ bases (using $e > 2$, $2^{\ell_n+1} > n$, and $e^{-100} < 2^{-144}$):
$$
\Pr[\hat{k} \neq k] \le 4(n+2)\exp(-r_{\mathrm{est}}/128) = 4(n+2) e^{-B_{\mathrm{leaf}} - 4(\ell_n+1) - 100} < 4(n+2) \cdot 2^{-B_{\mathrm{leaf}}} n^{-4} \cdot 2^{-144} =: \varepsilon_{\mathrm{Kit}}.
$$
Each copy uses $2(n+2)r_{\mathrm{est}} = O(n^{1 + 1/1048576}\log_2 n)$ controlled-$S_{a_j}$ calls, hence $O(n^{2 + 1/1048576}\log_2 n)$ Clifford+T gates, $O(n)$ qubits, $O(n)$ classical bits, and $O(n^{2 + 1/1048576}(\log_2 n)^2)$ charged work (including address fee $O(\log n)$).

### 2.3 Exact Multi-Controlled Classical-Pattern XOR

Given an $L$-qubit control register $|x_1 \dots x_L\rangle$ ($L \ge 2$), a classical $L$-bit pattern $p = (p_1, \dots, p_L) \in \{0, 1\}^L$, a classical $W$-bit payload $v = (v_1, \dots, v_W) \in \{0, 1\}^W$, a $W$-qubit target register $|t_1 \dots t_W\rangle$, and an $L$-qubit scratch ancilla $|a_1 \dots a_L\rangle$ initialized to $|0^L\rangle$, we implement the exact unitary $|x\rangle|t\rangle \mapsto |x\rangle|t \oplus (\mathbf{1}[x = p] \cdot v)\rangle$:
1. For each $j = 1, \dots, L$ with $p_j = 0$, apply $X$ to $x_j$.
2. Compute the prefix AND ladder: apply $\mathrm{CNOT}(x_1 \to a_1)$, and for $j = 2, \dots, L$, apply $\mathrm{Toffoli}(a_{j-1}, x_j \to a_j)$, so $a_L = \mathbf{1}[x = p]$.
3. For each $r = 1, \dots, W$ with $v_r = 1$, apply $\mathrm{CNOT}(a_L \to t_r)$.
4. Uncompute the ladder in reverse ($\mathrm{Toffoli}(a_{j-1}, x_j \to a_j)$ for $j = L, \dots, 2$, then $\mathrm{CNOT}(x_1 \to a_1)$), and restore $X$ on each $x_j$ with $p_j = 0$.

This uses at most $2L$ Toffolis ($30L$ Clifford+T gates), $2L + W$ CNOTs/X gates, $L$ reusable ancilla qubits, $O(L + W)$ classical bits, and $O((L + W)\log n)$ charged work.

### 2.4 Exact Fixed-Point Integer Trigonometric Lookup Table

To evaluate cosine and sine correlation scores without floating-point arithmetic, precompute once at startup a fixed constant table of size $R = 2^{14} = 16{,}384$ with fixed-point scale $S_{\mathrm{fp}} = 2^{16} = 65{,}536$:
- Let $\Pi = 3{,}373{,}259{,}426$ (the exact integer $\lfloor 2^{30} \pi \rfloor$, so $|\Pi / 2^{30} - \pi| < 2^{-30}$).
- For each $k \in \{0, 1, \dots, R/8 = 2048\}$, let $x_k = 2\pi k / R \in [0, \pi/4]$, represented in exact fixed point by the integer $u_k = \lfloor (2 \Pi k) / R \rfloor$ (so $|u_k / 2^{30} - x_k| < 2^{-29}$). Evaluate the exact integer degree-$8$ Maclaurin polynomials for $\cos(u)$ and $\sin(u)$ on $u \in [0, \pi/4]$ using exact $128$-bit integer arithmetic:
  $$
  P_{\cos}(u) = 1 - \frac{u^2}{2!} + \frac{u^4}{4!} - \frac{u^6}{6!} + \frac{u^8}{8!}, \qquad
  P_{\sin}(u) = u - \frac{u^3}{3!} + \frac{u^5}{5!} - \frac{u^7}{7!}.
  $$
  Since $(\pi/4)^9 / 9! < 3.2 \times 10^{-7}$ and $(\pi/4)^{10}/10! < 2.5 \times 10^{-8}$, rounding $P_{\cos}(u_k / 2^{30}) \cdot S_{\mathrm{fp}}$ and $P_{\sin}(u_k / 2^{30}) \cdot S_{\mathrm{fp}}$ to the nearest integer in $[-S_{\mathrm{fp}}, S_{\mathrm{fp}}]$ yields $C_{\mathrm{tab}}[k], S_{\mathrm{tab}}[k]$ satisfying $|C_{\mathrm{tab}}[k]/S_{\mathrm{fp}} - \cos(2\pi k/R)| < 2^{-15}$ and $|S_{\mathrm{tab}}[k]/S_{\mathrm{fp}} - \sin(2\pi k/R)| < 2^{-15}$.
- Fill the remaining seven octants $k \in \{2049, \dots, 16383\}$ by exact octant reflection ($\cos(\pi/2 - x) = \sin x$, $\cos(\pi - x) = -\cos x$, $\sin(\pi - x) = \sin x$, $\cos(x + \pi) = -\cos x$, $\sin(x + \pi) = -\sin x$).

**Lemma 2.2 (Pointwise Trigonometric Approximation).** *For any signed integer $\gamma \in \mathbb{Z}$ and any rational $\hat{\theta} = A / B \in [0, 1)$ (integers $0 \le A < B$), compute the canonical residue $r = (\gamma A) \bmod B \in \{0, \dots, B - 1\}$ and bin index $k = \lfloor R \cdot r / B \rfloor \in \{0, \dots, R - 1\}$, and define $\widetilde{\cos}(2\pi \gamma \hat{\theta}) = C_{\mathrm{tab}}[k] / S_{\mathrm{fp}}$ and $\widetilde{\sin}(2\pi \gamma \hat{\theta}) = S_{\mathrm{tab}}[k] / S_{\mathrm{fp}}$. Then $|\widetilde{\cos}|, |\widetilde{\sin}| \le 1$, and*
$$
\left|\widetilde{\cos}(2\pi \gamma \hat{\theta}) - \cos(2\pi \gamma \hat{\theta})\right| < 2^{-10}, \qquad
\left|\widetilde{\sin}(2\pi \gamma \hat{\theta}) - \sin(2\pi \gamma \hat{\theta})\right| < 2^{-10}.
$$
*Proof.* Since $0 \le \{\gamma \hat{\theta}\} - k/R < 1/R = 2^{-14}$ and $|\frac{d}{du}\cos(2\pi u)|, |\frac{d}{du}\sin(2\pi u)| \le 2\pi$, the triangle inequality gives error $\le 2\pi \cdot 2^{-14} + 2^{-15} < 0.00042 < 2^{-10}$. Precomputing and storing the table uses $O(1)$ classical bits ($< 2^{20}$ bits) and $O(1)$ bit operations. $\square$

### 2.5 Exact Quantum Computational-Basis Storage (`QArray`, $S_C = O(n)$ Classical Workspace)

To keep peak classical workspace strictly linear ($S_C = O(n)$ bits) while storing up to $O(n)$ integers of width $W = O(n)$ bits (specifically, the `MIX` raw label buffer $\tilde{k}[1..B]$, the depth-first tree label stack $\alpha$ and $\gamma_2$, and the $K$-entry correlation table), we allocate computational-basis qubit arrays $\mathrm{QArray}(M, W)$ of $M \cdot W = O(n^2)$ qubits initialized to $|0^{MW}\rangle$, accessed sequentially via two exact Clifford+measurement primitives using only $O(W) = O(n)$ classical bits and a single reusable $W$-qubit scratch ancilla $|\mathrm{anc}\rangle = |0^W\rangle$:
- **`QWrite(slot i, val)`:** Given a classical index $i \in \{1, \dots, M\}$ ($O(\log n)$ classical bits) and a classical $W$-bit integer $\mathrm{val}$, measure each qubit of slot $i$ (applying $X$ on outcome $1$) to reset slot $i$ to $|0^W\rangle$, then for $r = 0, \dots, W - 1$ apply $X$ to qubit $(i, r)$ whenever bit $r$ of $\mathrm{val}$ equals $1$. Cost: $O(W)$ Clifford gates/measurements, $O(W \log n)$ charged work (address fee $\lceil \log_2(S_C + S_Q + 2) \rceil = O(\log n)$), and $O(W)$ classical bits.
- **`QRead(slot i) -> out`:** Because slot $i$ is always prepared and maintained in a pure computational basis state $|v_i\rangle \in \{|0\rangle, |1\rangle\}^W$ (never in superposition), for $r = 0, \dots, W - 1$ apply $\mathrm{CNOT}(\mathrm{slot}[i][r] \to \mathrm{anc}[r])$, measure $\mathrm{anc}[r]$ to record bit $r$ of the classical $W$-bit output `out`, and apply $X$ to $\mathrm{anc}[r]$ on outcome $1$ to reset it. Since $\mathrm{CNOT}|v_i\rangle|0^W\rangle = |v_i\rangle|v_i\rangle$ on every computational basis state, `QRead` returns $v_i$ identically with zero disturbance and zero entanglement. Cost: $O(W)$ Clifford gates/measurements, $O(W \log n)$ charged work, and $O(W)$ classical bits.
