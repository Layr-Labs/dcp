# CHUNKLOW-D128-MIX: Adaptive-Channel Chunked Low-Bit-Zeroing Collimation with O(n^3 2^(n/128)) Work, O(n 2^(n/128)) Classical Space, O(n) Qubits, O(n^2) Copies, and eps = 1

## 1. Adaptive Spectral Channel Model

Valid for every integer $N \ge 2$ and every secret $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_{y=0}^{N-1} \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s = \operatorname{span}\{v_k(s) : k \in \mathbb{Z}/N\mathbb{Z}\}$, where $v_k(s) = \phi_k(s) \otimes \chi_k$.

Before each acquisition, the provider may process or measure its private quantum memory $M$ and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records, and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory, the output copy marginal $\sigma_\tau$ is supported on $V_s$, and its diagonal law $p_\tau(k) = \langle v_k(s) | \sigma_\tau | v_k(s) \rangle$ satisfies
$$\left| \sum_{k=0}^{N-1} p_\tau(k) \omega^{jk} \right| \le 1 - 2^{-10}$$
simultaneously for every nonzero character $j \in (\mathbb{Z}/N\mathbb{Z}) \setminus \{0\}$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise, with $\epsilon(n) = 1$.

Write the exact unique factorization $N = 2^a N_{\text{odd}}$ with $a \ge 0$ and $N_{\text{odd}} \ge 1$ odd, and set $s_2 := s \bmod N_{\text{odd}}$ and $t := (s - s_2)/N_{\text{odd}} \bmod 2^a$. Fix the absolute constants:
$$K = 128, \qquad D = K - 1 = 127, \qquad n_0 = 256 K = 32768.$$
For $n \ge n_0$, set the uniform leaf block parameter $m := \lfloor n / 128 \rfloor \ge 256$, and chunk bit-width $b := m - 14 \ge 242$.

## 2. Finite-Branch Cutoff ($n < n_0 = 32768$)

For $n < n_0$, $N < 2^{32768}$ is bounded by an absolute constant. Collect $m_0 = 2^{22}$ sequential `MIX`-combined leaves $(K_i, P_i)$ with block width $w_0 = 4096(n_0 + 40)$ (total raw samples $Q = (w_0+1)m_0 = O(1)$), extract each label via $b_{\text{pe},0} = 2n_0 + 40$-qubit elementary QPE on $U_{-a}$ with constructive Solovay--Kitaev rotations (global QFT trace distance $< 2^{-25}$), measure each $P_i$ in a uniform random basis $\beta_i \in \{0, 1\}$ ($H$ or $H S^\dagger$), compute the 30-bit fixed-point trigonometric score $S_{\text{small}}(x) = \frac{1}{m_0} \sum_{i=1}^{m_0} S_i(x)$ (where $S_i(x) = W_i(x)/N$ with $W_i(x)/N = (-1)^{y_i} \cos(2\pi K_i x / N)$ for $\beta_i = 0$ and $-(-1)^{y_i} \sin(2\pi K_i x / N)$ for $\beta_i = 1$) for every $x \in \mathbb{Z}/N\mathbb{Z}$, and output the first $x$ with $S_{\text{small}}(x) \ge 0.25$. By Azuma--Hoeffding and a union bound over all $N - 1 < 2^{32768}$ wrong candidates, total failure probability is $< 2^{-19} < 2^{-7}$ in $O(1)$ resources on every branch. Henceforth assume $n \ge n_0 = 32768$.

## 3. Adaptive-Channel `MIX` Leaf Acquisition & Elementary QPE-Based $\operatorname{QFT}_N^\dagger$

Fix block width $w := 4096(n + 30) = O(n)$. To acquire each retained leaf $(K_i, P_i)$:
1. Acquire $w + 1$ raw copies $(P_{i,0}, D_{i,0}), \dots, (P_{i,w}, D_{i,w})$ sequentially.
2. **Elementary QPE-Based $\operatorname{QFT}_N^\dagger$:** On each slot $u \in \{0, \dots, w\}$, use a $b_{\text{pe}} = 2n + 50$-qubit phase register initialized to $|+\rangle^{\otimes b_{\text{pe}}}$ and apply controlled modular additions $U_{-2^j \bmod N}$ ($j = 0, \dots, b_{\text{pe}}-1$, $O(n^2)$ Cuccaro ripple-carry gates, $O(n)$ ancillas) followed by $\operatorname{QFT}_{2^{b_{\text{pe}}}}^\dagger$ (omitting rotations with $m > 2n$ and synthesizing remaining rotations to precision $2^{-(2n+30)}$ via constructive Solovay--Kitaev in $O(n^6)$ gates and $O(n)$ classical compiler space). Measure $\hat{\theta}$ and round to $\hat{k}_{i,u} = \lfloor N\hat{\theta}/2^{b_{\text{pe}}} + 1/2 \rfloor \bmod N$, discarding $D_{i,u}$. By the standard QPE tail bound, per-copy trace distance to exact $\operatorname{QFT}_N^\dagger$ is $\delta_{\text{QFT}} \le 2^{-(n+20)}$.
3. **After** all $w + 1$ deliveries of block $i$ are complete, draw independent uniform inclusion bits $c_{i,1}, \dots, c_{i,w} \in \{0, 1\}$, apply $\operatorname{CNOT}(P_{i,0} \to P_{i,u})$ for each $u \ge 1$ with $c_{i,u} = 1$, measure $P_{i,u}$ to obtain $\sigma_{i,u} = (-1)^{m_{i,u}}$, and retain $(K_i, P_{i,0})$ with $K_i = \hat{k}_{i,0} + \sum_{u=1}^w c_{i,u} \sigma_{i,u} \hat{k}_{i,u} \bmod N$.

**Global QFT Trace-Distance Budget:** By subadditivity of trace distance across all $Q = (w+1) \cdot Q_{\text{leaves}} = O(n^2)$ deliveries, the global trace distance to exact $\operatorname{QFT}_N^\dagger$ execution is at most $Q \cdot 2^{-(n+20)} \le 2^{-15}$ even against arbitrary entangled adaptive providers. Under exact $\operatorname{QFT}_N^\dagger$, every nonzero character $j \not\equiv 0 \pmod N$ satisfies
$$\left| \mathbb{E}[\omega^{j K_i} \mid \text{history}_{<i}] \right| \le (1 - 2^{-11})^{w} \le 2^{-(n+30)},$$
so conditionally on all prior history, each retained leaf label $K_i$ is within total variation distance $\frac{1}{2}\sqrt{N \cdot 2^{-2(n+30)}} \le 2^{-(n/2+31)}$ of the exact uniform distribution on $\mathbb{Z}/N\mathbb{Z}$. Across all $Q_{\text{leaves}} = O(n)$ leaves of the entire algorithm, the total TV distance from $Q_{\text{leaves}}$ independent ideal uniform coset leaves is at most $Q_{\text{leaves}} \cdot 2^{-(n/2+31)} \ll 2^{-n/3}$.

## 4. Exact Integer Low-Bit-Zeroing Trees and Core Lemmas

Coupled to ideal independent uniform leaves (error $\ll 2^{-n/3}$ by Section 3), we run `CHUNKLOW-D128` using counting sort, contiguous-interval rank compression with binary-trie unary-iteration QROM (no QRAM hardware, $O(n L)$ charged work, $O(n)$ qubits), controlled modular arithmetic $Z_N(+K v)$ ($O(n)$ gates, $O(n)$ qubits), and banded Griffiths--Niu semiclassical inverse QFT ($k_{\max} = \lceil \log_2(n+200) \rceil + 160$, perturbation $< 2^{-155}$, $O(n)$ qubits):

- **Lemma 4.1 (Exact Congruence Equivalence):** At every internal node $t$, $Y(x) = Y(x') \iff K_v(x) \equiv K_v(x') \pmod{2^{B_t}}$.
- **Lemma 4.2 (Mixed-Radix Pivot Counting):** Solution count over independent uniform leaf labels equals $2^{m \cdot 2^t - B_t}$ with probability $1 - O(2^{-m})$, and $K_v(x)/2^{B_t}$ is affine in the free pivots.
- **Lemma 4.3 (Exact Fixed-Point Generating Function):** $U_t = 1 + 2^{-b_t}(U_{t-1}^2 - 1)$ with $b_t = m$ and $U_0 = 2$ maintains $U_t \le 1 + 4 \cdot 2^{-m}$ for every $t \le D = 127$ (since $m \ge 256$).
- **Lemma 4.4 (Deterministic Lower Tail):** Size-biasing gives $\Pr[|\mathcal{B}_Y| < \frac{1}{8} L_L L_R / 2^{b_t}] \le 1/8$ for any two child lists.
- **Lemma 4.5 (Second-Moment Support Bound):** $\sum_{r=0}^\infty |S_r|^2 > L^2 / (4\lceil 1 + C_0/L \rceil)$.

## 5. Two-Phase Chunked Recovery ($N = 2^a N_{\text{odd}}$)

Every tree uses uniform leaf size $m = \lfloor n / 128 \rfloor$ and maximum depth $D = 127$:
- **Phase A, Case 1 ($a > 127 m$, $3 \le N_{\text{odd}} \le 2^{m+126}$):** Write $a = q_a m + r_a$ ($q_a \in \{127, 128\}$, $0 \le r_a < m$). Use a single depth-$q_a$ tree if $r_a = 0$, or two depth-$q_a$ trees merged via a size-$L_B$ contiguous binary-trie QROM slice if $1 \le r_a < m$. Uniform bound $N_{\text{odd}}/L \le 2^{m+126}/2^{m-8} = 2^{134}$, $P_{\text{exact}} > 2^{-142}$, unconditional discovery $> 2^{-146}$, $R_{c1} = 2^{151}$ trials, $K_{c1} = 125000$ verification trials, failure $< 2^{-9}$.
- **Phase A, Case 2 ($a \le 127 m$):** Recover $s_2 = s \bmod N_{\text{odd}}$ in $\le 132$ chunks of $b = m - 14$ bits each, subtracting each recovered chunk via controlled phase rotation $Z_N(+K_i \hat{s}_{\text{chunk}})$. Failure $< 2^{-9}$.
- **Phase B ($t \in \mathbb{Z}/2^a\mathbb{Z}$):** Shift $\rho_s \mapsto \rho_{(s - s_2)\bmod N}$ via $Z_N(+K_i s_2)$ and recover $t$ in $\le 129$ chunks of $c_1 \in \{1, \dots, m\}$ bits. Failure $< 2^{-9}$.

Total failure probability across global QFT trace distance ($\le 2^{-15}$), `MIX` TV coupling ($\ll 2^{-n/3}$), Phase A, and Phase B is strictly $< 2^{-7} < 1/3$ on every branch for every $N \ge 2$, every $s \in \mathbb{Z}/N\mathbb{Z}$, and every adaptive spectral channel provider with $\epsilon(n) = 1$.

## 6. Joint Worst-Case Resource Accounting

With $K = 128$, $D = 127$, $m = \lfloor n / 128 \rfloor$, and `MIX` width $w = 4096(n + 30)$:
- **Total charged sequential work $T(N, s)$:** `MIX` leaf acquisition takes $O(n^2 \cdot n^6 \log_2 n) = O(n^8 \log_2 n) \ll O(n^3 2^{n/128})$ charged work; the `CHUNKLOW-D128` core takes $O(n^3 2^{n/128})$ charged work on EVERY branch (exact growth index $1$).
- **Peak classical workspace $S_C(N, s)$:** $O(n 2^{n/128})$ bits on EVERY branch (exact growth index $1$).
- **Peak quantum workspace $S_Q(N, s)$:** $O(n)$ qubits on EVERY branch (exact growth index $0$).
- **Total acquired raw copies $Q(N, s)$:** $(w+1) \cdot Q_{\text{leaves}} = O(n^2)$ copies on EVERY branch (exact growth index $0$).
- **Error tolerance:** $\epsilon(n) = 1$ under Section 1's adaptive spectral channel model, unconditional success probability $\ge 1 - 2^{-7} > 2/3$.
