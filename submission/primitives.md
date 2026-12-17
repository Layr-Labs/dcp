# CHUNKLOW-SQRT-LOG16-MIX Primitive Subroutines in Clifford+T
## 2. Primitive Subroutines in Clifford+T

Throughout §§2–5, assume $n = \lceil \log_2 N \rceil \ge n_0 = 2^{304}$, with exact integer square root $s_n = \lfloor \sqrt{n} \rfloor \ge 2^{152}$, bit-length $\ell_n = \lfloor \log_2 n \rfloor \ge 304$ ($2^{\ell_n} \le n < 2^{\ell_n+1}$), depth $D = \lfloor s_n / (2(\ell_n+1)^{16}) \rfloor \ge 2^{18}$, half-depth $h_D = \lceil (D+1)/2 \rceil$, threshold $r_{\mathrm{thr}} = \max(6, \lceil \log_2(D+4) \rceil)$, and block parameter $m = \lfloor n / (D+1) \rfloor$. As established in §0 and §5.2, $D < \frac{\sqrt{n}}{2(\log_2 n)^{16}}$, $m < 3\sqrt{n}(\log_2 n)^{16}$, $S_C = O(2^{4\sqrt{n}(\log_2 n)^{16}})$, and $S_Q = O(n)$, so peak total allocated memory $M = S_C + S_Q$ satisfies $\lceil \log_2(M+2) \rceil = O(\sqrt{n}(\log_2 n)^{16}) \le O(n)$ bit operations per indexed memory access or classically addressed gate. Each Toffoli gate is implemented by its standard exact $15$-gate Clifford+T decomposition ($7$ $T/T^\dagger$ gates, $6$ CNOTs, $2$ Hadamards; $S$ and $S^\dagger = S^3$ are Clifford). All ancillas are uncomputed and reset to $|0\rangle$ after each subroutine.

### 2.1 Controlled Modular Arithmetic and Secret Shifting

For any $v \in \{0, 1, \dots, N-1\}$, define the permutation $f_v$ on $n$-bit strings by $f_v(y) = (y - v) \bmod N$ for $0 \le y < N$ and $f_v(y) = y$ for $N \le y < 2^n$; its inverse is $f_v^{-1}(y) = (y + v) \bmod N$ on $[0, N)$ and identity on $[N, 2^n)$. Ripple-carry $n$-bit comparison and addition/subtraction use $O(n)$ Boolean gates and wires. Evaluating $f_v$ reversibly into a fresh $n$-qubit target register, swapping registers, and XORing $f_v^{-1}$ of the new register into the old register (all conditioned on a single control qubit) implements controlled-$f_v$ using $O(n)$ Clifford+T gates, $O(n)$ ancilla qubits, $O(n)$ classical working bits, and $O(n^2)$ total charged work (including address fees).

Applying controlled-$f_v$ (controlled on the first qubit of a raw DCP copy $\rho_s$) maps $|\psi_{x,s}\rangle = (|0,x\rangle + |1,(x+s)\bmod N\rangle)/\sqrt{2}$ to $(|0,x\rangle + |1,(x+(s-v))\bmod N\rangle)/\sqrt{2} = |\psi_{x,(s-v)\bmod N}\rangle$, and hence maps $\rho_s$ exactly to $\rho_{(s-v)\bmod N}$.

### 2.2 Exact Fourier Decomposition and Kitaev Label Extraction

Let $\omega = e^{2\pi i / N}$ and define the orthonormal Fourier basis $|\chi_k\rangle = N^{-1/2} \sum_{y=0}^{N-1} \omega^{ky} |y\rangle$ for $k \in \{0, \dots, N-1\}$. Since $\langle \chi_k | y \rangle = N^{-1/2} \omega^{-ky}$,

$$
|\psi_{x,s}\rangle = \frac{1}{\sqrt{N}} \sum_{k=0}^{N-1} \omega^{-kx} \left( \frac{|0\rangle + \omega^{-ks}|1\rangle}{\sqrt{2}} \right) |\chi_k\rangle.
$$

Averaging $|\psi_{x,s}\rangle\langle\psi_{x,s}|$ uniformly over $x \in \{0, \dots, N-1\}$ eliminates all cross terms $k \neq k'$ because $N^{-1}\sum_{x=0}^{N-1} \omega^{-(k-k')x} = \delta_{k,k'}$. Setting $\tilde{k} = (-k) \bmod N \in \{0, \dots, N-1\}$ and $|\phi_{\tilde{k}}(s)\rangle = (|0\rangle + \omega^{\tilde{k} s}|1\rangle)/\sqrt{2}$, we obtain the exact identity

$$
\rho_s = \frac{1}{N} \sum_{k=0}^{N-1} |\phi_{\tilde{k}}(s)\rangle\langle\phi_{\tilde{k}}(s)| \otimes |\chi_k\rangle\langle\chi_k|.
$$

For any $a \in \{0, \dots, N-1\}$, the modular shift permutation $S_a = f_a^{-1}$ satisfies $S_a |\chi_k\rangle = N^{-1/2}\sum_y \omega^{ky}|(y+a)\bmod N\rangle = \omega^{-ka} |\chi_k\rangle$. Thus $|\chi_k\rangle$ is an exact eigenstate of $S_a$ with eigenvalue $e^{-2\pi i k a / N}$.

**Exact $X$- and $Y$-basis phase tests.** Prepare a fresh ancilla $|+\rangle = H|0\rangle$ and apply controlled-$S_a$ targeting the second register of $\rho_s$. On component $k$, the ancilla becomes $(|0\rangle + e^{-2\pi i k a / N}|1\rangle)/\sqrt{2}$ while $|\chi_k\rangle$ is unchanged:
- *$X$-test:* Apply $H$ to the ancilla and measure in the computational basis; set $X = (-1)^{\text{outcome}}$. The probabilities of $0, 1$ are $\frac{1 \pm \cos(2\pi k a/N)}{2}$, so $\mathbb{E}[X] = \cos(2\pi k a / N)$.
- *$Y$-test:* Apply $S = \operatorname{diag}(1,i)$ followed by $H$ to the ancilla and measure; set $Y = (-1)^{\text{outcome}}$. Before $H$ the ancilla is $(|0\rangle + i e^{-2\pi i k a/N}|1\rangle)/\sqrt{2}$; after $H$ the $|0\rangle$ amplitude is $\frac{1 + \sin(2\pi k a/N) + i\cos(2\pi k a/N)}{2}$, whose squared modulus is $\frac{1 + \sin(2\pi k a/N)}{2}$. Thus $\mathbb{E}[Y] = \sin(2\pi k a / N)$.

**Kitaev iterative label extractor.** Set $r_{\mathrm{est}} = 128\big(D + h_D + 5(\ell_n + 1) + 90\big) = O(\sqrt{n})$. For each $j = n+1, n, \dots, 0$, let $a_j = 2^j \bmod N$, run $r_{\mathrm{est}}$ independent $X$-tests and $r_{\mathrm{est}}$ independent $Y$-tests with $S_{a_j}$ on the **same** second register (consuming only the single already-acquired copy of $\rho_s$, because $|\chi_k\rangle$ is undisturbed by every measurement), and compute the integer sums $C_j = \sum_{t=1}^{r_{\mathrm{est}}} X_{j,t}$ and $S_j = \sum_{t=1}^{r_{\mathrm{est}}} Y_{j,t}$, with empirical averages $\hat{c}_j = C_j / r_{\mathrm{est}}$, $\hat{s}_j = S_j / r_{\mathrm{est}}$. Define the eight integer octant vectors $D_0=(1000,0)$, $D_1=(707,707)$, $D_2=(0,1000)$, $D_3=(-707,707)$, $D_4=(-1000,0)$, $D_5=(-707,-707)$, $D_6=(0,-1000)$, $D_7=(707,-707)$, and choose $m_j \in \{0,\dots,7\}$ maximizing $C_j D_{m,x} + S_j D_{m,y}$ (pure integer arithmetic; ties broken by smallest $m$).

**Lemma 2.1 (Octant Decoder Accuracy).** *Let $\theta \in [0, 2\pi)$ and $v = (\cos\theta, \sin\theta)$. If $|\hat{c} - \cos\theta| \le 1/8$ and $|\hat{s} - \sin\theta| \le 1/8$, then the selected octant $m^*$ satisfies $\|m^*/8 - \theta/(2\pi)\|_{\mathbb{R}/\mathbb{Z}} < 1/8$.*

*Proof.* Let $e_m = (\cos(2\pi m/8), \sin(2\pi m/8))$ and $d_m = D_m / 1000$. Since $|0.707 - 1/\sqrt{2}| < 0.00011$, $\|d_m - e_m\|_2 < 0.0002$ for all $m$. Let $m_0$ minimize $\beta_0 = |\theta - 2\pi m_0/8| \bmod 2\pi \le \pi/8$, and let $m$ be any octant with $\beta_1 = |\theta - 2\pi m/8| \bmod 2\pi \in [\pi/4, \pi]$. Write $\gamma = \angle(e_{m_0}, e_m) \in \{\pi/4, \pi/2, 3\pi/4, \pi\}$. Then $\|e_{m_0} - e_m\|_2 = 2\sin(\gamma/2) \ge 2\sin(\pi/8) > 0.765$, and we check each $\gamma$:
- $\gamma = \pi/4$: since $\beta_0 \le \pi/8$ and $\beta_1 \ge \pi/4$, $\beta_1 = \beta_0 + \pi/4$, so $v\cdot(e_{m_0}-e_m) = \cos\beta_0 - \cos(\beta_0+\pi/4) = 2\sin(\pi/8)\sin(\beta_0+\pi/8) \ge \sin(\pi/8)\|e_{m_0}-e_m\|_2$.
- $\gamma = \pi/2$: $\beta_1 \ge \pi/2 - \beta_0$, so $v\cdot(e_{m_0}-e_m) \ge \cos\beta_0 - \cos(\pi/2-\beta_0) = \sqrt{2}\sin(\pi/4-\beta_0) \ge \sqrt{2}\sin(\pi/8) = \sin(\pi/8)\|e_{m_0}-e_m\|_2$.
- $\gamma = 3\pi/4$: $\beta_1 \ge 5\pi/8$, so $v\cdot(e_{m_0}-e_m) \ge \cos(\pi/8)-\cos(5\pi/8) > 1.305 > \sin(\pi/8)\cdot 2 \ge \sin(\pi/8)\|e_{m_0}-e_m\|_2$.
- $\gamma = \pi$: $v\cdot(e_{m_0}-e_m) = 2\cos\beta_0 > 1.84 > \sin(\pi/8)\cdot 2 = \sin(\pi/8)\|e_{m_0}-e_m\|_2$.

Thus in all cases $v\cdot(e_{m_0}-e_m) \ge \sin(\pi/8)\|e_{m_0}-e_m\|_2 > 0.382\|e_{m_0}-e_m\|_2$. Meanwhile, $\|\hat{v}-v\|_2 \le \sqrt{2}/8 < 0.177$ gives $|(\hat{v}-v)\cdot(e_{m_0}-e_m)| < 0.177\|e_{m_0}-e_m\|_2$, and $|\hat{v}\cdot((d_{m_0}-e_{m_0})-(d_m-e_m))| \le 1.177\cdot 0.0004 < 0.0005 < 0.001\|e_{m_0}-e_m\|_2$. Therefore $\hat{v}\cdot(d_{m_0}-d_m) > (0.382-0.177-0.001)\|e_{m_0}-e_m\|_2 > 0$, so no $m$ with $\beta_1 \ge \pi/4$ can maximize the dot product. $\square$

**Bottom-up dyadic reconstruction.** Set $\hat{\varphi}_{n+1} = m_{n+1}/8$. For $j = n, n-1, \dots, 0$, form the two dyadic candidates $\psi^{(0)}_j = \hat{\varphi}_{j+1}/2$ and $\psi^{(1)}_j = \hat{\varphi}_{j+1}/2 + 1/2$, and set $\hat{\varphi}_j$ to whichever candidate minimizes $\|\psi^{(b)}_j - m_j/8\|_{\mathbb{R}/\mathbb{Z}}$ (exact dyadic arithmetic with denominator $2^{n+4-j}$). Let $\alpha = k/N$. If all $j \in \{0,\dots,n+1\}$ satisfy $|\hat{c}_j - \cos(2\pi 2^j\alpha)| \le 1/8$ and $|\hat{s}_j - \sin(2\pi 2^j\alpha)| \le 1/8$, then by induction $\|\hat{\varphi}_j - \{2^j\alpha\}\|_{\mathbb{R}/\mathbb{Z}} < 2^{-(n+1-j)}/8$:
- Base $j = n+1$: Lemma 2.1 gives $\|\hat{\varphi}_{n+1} - \{2^{n+1}\alpha\}\|_{\mathbb{R}/\mathbb{Z}} < 1/8$.
- Step $j+1 \to j$: one of $\psi^{(0)}_j, \psi^{(1)}_j$ is within $\frac{1}{2}\cdot\frac{2^{-(n-j)}}{8} \le 1/16$ of $\{2^j\alpha\}$, hence within $1/16 + 1/8 = 3/16 < 1/4$ of $m_j/8$; the other is at distance $1/2$ away, hence at distance $> 1/2 - 3/16 = 5/16 > 1/4$ from $m_j/8$. Thus the closer candidate is always the correct half, halving the error.

At $j = 0$, $\|\hat{\varphi}_0 - k/N\|_{\mathbb{R}/\mathbb{Z}} < 2^{-(n+1)}/8 = 2^{-(n+4)} < 1/(16N)$, so rounding $\hat{k} = \lfloor N\hat{\varphi}_0 + 1/2 \rfloor \bmod N$ (exact integer division by $2^{n+4}$) yields $\hat{k} = k$ identically. We then set $\tilde{k} = (N - \hat{k}) \bmod N$, discard/reset the second register, and retain the single-qubit state $|\phi_{\tilde{k}}(s)\rangle$.

**Error bound and cost.** Since $X_{j,t}, Y_{j,t} \in \{-1,+1\}$ have range $2$, Hoeffding's inequality gives $\Pr[|\hat{c}_j - \mathbb{E}[\hat{c}_j]| > 1/8] \le 2\exp(-2 r_{\mathrm{est}} (1/8)^2 / 4) = 2\exp(-r_{\mathrm{est}}/128)$, and identically for $\hat{s}_j$. Summing over $n+2$ indices and $2$ bases (using $e > 2$, $2^{\ell_n+1} > n$, and $e^{-90} < 2^{-129}$):

$$
\Pr[\hat{k} \neq k] \le 4(n+2)\exp(-r_{\mathrm{est}}/128) = 4(n+2) e^{-(D + h_D)} e^{-5(\ell_n+1)} e^{-90} < 4(n+2) \cdot 2^{-(D + h_D)} n^{-5} \cdot 2^{-129} =: \varepsilon_{\mathrm{Kit}}.
$$

Each copy uses $2(n+2)r_{\mathrm{est}} = O(n^{3/2})$ controlled-$S_{a_j}$ calls, hence $O(n^{5/2})$ Clifford+T gates, $O(n)$ qubits, $O(n)$ classical working bits, and $O(n^{7/2})$ total charged work (including address fees $\le O(n)$).

### 2.3 Binary-Tree (Trie) Unary-Iteration QROM

Given a classical list of $L \ge 1$ distinct $Q$-bit keys $K_0, \dots, K_{L-1} \in \{0,1\}^Q$ (with $Q = O(n)$) and associated $W$-bit payloads $T[0..L-1]$ (with $W = O(n)$; in the contiguous special case $K_j = j$ for $0 \le j < L \le 2^q$, $Q = q$), we implement the unitary mapping $|K_j\rangle|y\rangle \mapsto |K_j\rangle|y \oplus T[j]\rangle$ for $0 \le j < L$ and identity on keys not in $\{K_0, \dots, K_{L-1}\}$, using $Q$ address qubits $|x_{Q-1}\dots x_0\rangle$, $W$ target qubits, and $Q$ ancilla qubits $|a_0 \dots a_{Q-1}\rangle$ initialized to $|0^Q\rangle$.

First sort the $L$ pairs $(K_j, T[j])$ lexicographically by $K_j$ (using merge sort in $O(L \log L \cdot (Q+W))$ bit operations, or no sort when keys are already contiguous $0..L-1$). Walk the binary trie formed by the $L$ distinct $Q$-bit keys in depth-first order. Maintain the invariant that at a trie node of depth $d \in \{1, \dots, Q\}$ representing prefix $b_{Q-1}\dots b_{Q-d}$, ancilla $a_{d-1}$ holds $\mathbf{1}[x_{Q-1}=b_{Q-1} \wedge \dots \wedge x_{Q-d}=b_{Q-d}]$ (using $X$ gates on $x_{Q-d}$ to match $0$-branches):
- Entering child $b_{Q-d}$ at depth $1$: CNOT from $x_{Q-1}$ (flipped by $X$ if $b_{Q-1}=0$) into $a_0$.
- Entering child $b_{Q-d}$ at depth $d \ge 2$: Toffoli from $(a_{d-2}, x_{Q-d})$ into $a_{d-1}$.
- At a leaf $K_j$ (depth $Q$): for each bit position $r \in \{0, \dots, W-1\}$ where $T[j]_r = 1$, apply CNOT from $a_{Q-1}$ to target qubit $r$.
- Leaving a node: apply the exact reverse Toffoli/CNOT (and $X$ if $b=0$) to restore $a_{d-1}$ to $|0\rangle$.

A binary trie of $L$ distinct $Q$-bit strings has at most $L Q$ edges (and at most $2L$ edges when the keys are contiguous $\{0, \dots, L-1\}$), each traversed once down and once up. Thus the circuit uses at most $2 L Q$ Toffolis ($30 L Q$ Clifford+T gates), at most $2 L Q + L W$ CNOTs, at most $2 L Q$ $X$ gates, $2Q + W$ qubits, and $O(Q)$ classical stack bits. With address fee $O(n)$ per gate and per classical bit read (and sort cost $O(L \log L \cdot (Q+W) \cdot n) = O(n^3 L)$ since $\log L = O(\sqrt{n}(\log_2 n)^{16}) \le O(n)$), total charged work is $O(L(Q+W)n) = O(L n^2)$ for contiguous keys and $O(L n^3)$ for sparse keys.

### 2.4 Banded Semiclassical Inverse QFT (Griffiths–Niu) and Phase Verification

Let $M_{\mathrm{qft}} = 2^p$ with $1 \le p \le n + 200$. The exact inverse QFT maps $|x\rangle \mapsto 2^{-p/2}\sum_{y=0}^{2^p-1} e^{-2\pi i x y / 2^p} |y\rangle$. Write $x = \sum_{t=0}^{p-1} x_t 2^t$ and $y = \sum_{j=0}^{p-1} y_j 2^j$. Expanding $x y / 2^p \pmod 1$ gives

$$
\frac{x y}{2^p} \equiv \sum_{k=0}^{p-1} x_{p-1-k} \left( \frac{y_k}{2} + \sum_{j=0}^{k-1} \frac{y_j}{2^{k-j+1}} \right) \pmod 1.
$$

Therefore, measuring the output of $\mathrm{QFT}_{2^p}^\dagger$ in the computational basis produces the exact same probability distribution as the Griffiths–Niu (1996) semiclassical circuit: process the qubits of $|x\rangle$ sequentially from MSB ($x_{p-1}$, $k=0$) down to LSB ($x_0$, $k=p-1$); at step $k$, apply the diagonal phase gate $P(\varphi_k) = \operatorname{diag}(1, e^{i\varphi_k})$ where

$$
\varphi_k = -2\pi \sum_{j=0}^{k-1} \frac{y_j}{2^{k-j+1}},
$$

apply $H$ to qubit $x_{p-1-k}$, and measure it in the computational basis to obtain bit $y_k$.

**Banded truncation and Solovay–Kitaev compilation.** Set $k_{\max} = \lceil \log_2(n + 200) \rceil + h_D + r_{\mathrm{thr}} + 45 = O(\sqrt{n})$. In step $k$, truncate the sum in $\varphi_k$ to terms with $r = k - j + 1 \le k_{\max}$, obtaining $\tilde{\varphi}_k = -2\pi \sum_{r=2}^{\min(k+1, k_{\max})} y_{k+1-r} 2^{-r}$. The angle error per qubit satisfies $|\varphi_k - \tilde{\varphi}_k| \le 2\pi \sum_{r > k_{\max}} 2^{-r} = 2\pi \cdot 2^{-k_{\max}}$, so $\|P(\tilde{\varphi}_k) - P(\varphi_k)\|_{\mathrm{op}} \le 2\pi \cdot 2^{-k_{\max}}$.

For each $r \in \{2, \dots, k_{\max}\}$, we factor $P(\tilde{\varphi}_k) = \prod_{r: y_{k+1-r}=1} P(-2\pi/2^r)$. For $r = 1, 2, 3$, $P(-2\pi/2^r)$ is exact $Z, S^\dagger, T^\dagger$ in Clifford+T. For $r \in \{4, \dots, k_{\max}\}$, let $U_r = e^{i\pi/2^r} P(-2\pi/2^r) = \operatorname{diag}(e^{i\pi/2^r}, e^{-i\pi/2^r}) \in SU(2)$. Set per-gate tolerance $\delta_{\mathrm{SK}} = 2^{-(h_D + r_{\mathrm{thr}} + 45)} / ((n+200) k_{\max})$, so $\log_2(1/\delta_{\mathrm{SK}}) = O(\sqrt{n})$. By **Dawson & Nielsen (2006), *Quantum Information and Computation* 6(1):81–95 (arXiv:quant-ph/0505030), Theorem 1** (applied to the inverse-closed universal single-qubit Clifford+T generating set $\{H, T, T^\dagger\}$, whose image in $SU(2)$ up to global phase is dense), a uniform classical algorithm computes once per run—for each $r = 4, \dots, k_{\max}$—a Clifford+T word $W_r$ of length $O(\log^{3.97}(1/\delta_{\mathrm{SK}})) = O(n^2)$ satisfying $\|W_r - e^{i\alpha_r} P(-2\pi/2^r)\|_{\mathrm{op}} \le \delta_{\mathrm{SK}}$ for some global phase $\alpha_r \in \mathbb{R}$, using $\mathrm{poly}(\log(1/\delta_{\mathrm{SK}})) = \mathrm{poly}(n)$ classical bit operations and classical bits. Because every $W_r$ is applied unconditionally as a single-qubit gate (never quantumly controlled), the scalar $e^{i\alpha_r}$ is a global phase and cancels identically in all measurement distributions.

**Lemma 2.2 (Compiled Semiclassical QFT Perturbation).** *For every $p \le n + 200$ and every $p$-qubit input state, the compiled banded Griffiths–Niu circuit $\widetilde{\mathrm{QFT}}_{2^p}^\dagger$ outputs any outcome $y \in \{0, \dots, 2^p - 1\}$ with probability differing from exact $\mathrm{QFT}_{2^p}^\dagger$ by at most $2^{-(h_D + r_{\mathrm{thr}} + 40)}$.*

*Proof.* By the principle of deferred measurement, the adaptive semiclassical circuit is equivalent to a unitary circuit applying $p$ classically conditioned single-qubit phase products, each differing in operator norm from the exact product by at most $2\pi \cdot 2^{-k_{\max}} + k_{\max}\delta_{\mathrm{SK}}$. Summing over $p \le n+200$ steps gives total operator-norm error

$$
\varepsilon_{\mathrm{QFT}} \le p \cdot 2\pi \cdot 2^{-k_{\max}} + p k_{\max} \delta_{\mathrm{SK}} \le (2\pi + 1) 2^{-(h_D + r_{\mathrm{thr}} + 45)} < 2^{-(h_D + r_{\mathrm{thr}} + 41)}.
$$

If $\|\tilde{U} - U\|_{\mathrm{op}} \le \varepsilon$, then for any state $|\psi\rangle$ and any measurement event $E$ (projector $\Pi_E$), $|\|\Pi_E \tilde{U}|\psi\rangle\|^2 - \|\Pi_E U|\psi\rangle\|^2| \le 2\|\tilde{U}|\psi\rangle - U|\psi\rangle\| \le 2\varepsilon < 2^{-(h_D + r_{\mathrm{thr}} + 40)}$. $\square$

**Unified $H^{\otimes q}$ phase-verification circuit.** Given a state $|\psi\rangle = L^{-1/2}\sum_{w=0}^{L-1} e^{2\pi i \gamma_w \theta} |w\rangle$ on $q = \lceil\log_2 L\rceil$ qubits ($2^{q-1} < L \le 2^q$) with known classical integer labels $\gamma_0, \dots, \gamma_{L-1}$, and a candidate rational $\hat{\theta} = A/B \in [0, 1)$ (with $A, B$ nonnegative integers of $O(n)$ bits):
1. Classically compute for each $w \in \{0,\dots,L-1\}$ the $k_{\max}$-bit integer $c_w = \lfloor 2^{k_{\max}} ((\gamma_w A) \bmod B) / B \rfloor \in \{0, \dots, 2^{k_{\max}} - 1\}$ (exact integer arithmetic; since $k_{\max} = O(\sqrt{n})$ and $\gamma_w, A, B$ have $O(n)$ bits, schoolbook multiplication and division take $O(n^2)$ bit ops per $w$). Note $|\frac{c_w}{2^{k_{\max}}} - \{\gamma_w \hat{\theta}\}| \le 2^{-k_{\max}}$.
2. Load $|w\rangle|0^{k_{\max}}\rangle \mapsto |w\rangle|c_w\rangle$ using a contiguous binary-tree QROM (§2.3), using $2q + k_{\max} = O(\sqrt{n})$ qubits.
3. For each bit $r = 1, \dots, k_{\max}$ of $|c_w\rangle$ (where bit $r$ has weight $2^{k_{\max}-r}$), apply the already-compiled single-qubit gate $W_r$ (or exact $Z, S^\dagger, T^\dagger$ for $r \le 3$) to qubit $r$ of $|c_w\rangle$.
4. Uncompute $|c_w\rangle$ via the same QROM in reverse.
5. Apply $H^{\otimes q}$ to the $q$-qubit register and measure in the computational basis; **accept** iff the outcome is $0^q$.

The exact (unapproximated) unitary applies $|w\rangle \mapsto e^{-2\pi i \gamma_w \hat{\theta}}|w\rangle$ followed by $H^{\otimes q}$, giving exact acceptance probability

$$
P_{\mathrm{exact}}(\mathrm{accept}) = \left| \frac{1}{\sqrt{2^q L}} \sum_{w=0}^{L-1} e^{2\pi i \gamma_w (\theta - \hat{\theta})} \right|^2 = \frac{L}{2^q} \left| \frac{1}{L} \sum_{w=0}^{L-1} e^{2\pi i \gamma_w (\theta - \hat{\theta})} \right|^2.
$$

By unitary invariance of the operator norm across the QROM load and exact uncomputation, the compiled circuit differs from the ideal phase unitary (up to an unconditional global phase) in operator norm by at most $2\pi \cdot 2^{-k_{\max}} + k_{\max}\delta_{\mathrm{SK}} < 2^{-(h_D + r_{\mathrm{thr}} + 41)}$, so the actual acceptance probability differs from $P_{\mathrm{exact}}(\mathrm{accept})$ by at most $2^{-(h_D + r_{\mathrm{thr}} + 40)}$. Each $\widetilde{\mathrm{QFT}}_{2^p}^\dagger$ uses $p \cdot k_{\max} \cdot O(n^2) = O(n^{7/2})$ Clifford+T gates (since $p \le n$ and $k_{\max} = O(\sqrt{n})$), and each $H^{\otimes q}$ verification uses $O(L n^2 + n^{7/2})$ charged work.

---
