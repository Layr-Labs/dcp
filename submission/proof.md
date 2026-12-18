# CHUNKLOW-LOG3-Wagner-MIX: Adaptive eps=1 Dynamic-Depth (d = ceil(3 log2 n)) Binary Wagner Tree with Logarithmic-Buffer Parseval Contraction, Adaptive O(log2 n) CNOT+Z cos^2 MIX, O(n^5 2^((1/3) n / log2 n)) Work, O(n (log2 n) 2^((1/3) n / log2 n)) Space, O(n) Qubits, and O(n^4) Copies

## 1. Exact Problem Statement and Parameters

Fix any integer $N \ge 2$, let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, and fix an unknown secret $s \in \mathbb{Z}/N\mathbb{Z}$. Under the adaptive spectral channel model with fractional error tolerance $\epsilon(n) = 1$, every delivered copy is supported on $V_s = \operatorname{span}\{|\phi_k(s)\rangle \otimes |\chi_k\rangle\}$ where $\phi_k(s) = \frac{1}{\sqrt{2}}(|0\rangle + \omega^{-ks}|1\rangle)$ and $\chi_k = N^{-1/2}\sum_{y=0}^{N-1}\omega^{ky}|y\rangle$, with diagonal law satisfying
$$\left|\sum_{k=0}^{N-1} p_\tau(k)\omega^{jk}\right| \le 1 - 2^{-10} \qquad (\forall j \not\equiv 0 \pmod N),$$
uniformly over the provider's private quantum memory state $\tau$.

Fix $n_0 = 65536$, $\rho_0 = 1 - 2^{-10}$, and $\rho = (1 + \rho_0)/2 = 1 - 2^{-11}$. For $n \ge n_0$, define using **exact integer arithmetic only**:
$$d(n) := \lceil 3 \log_2 n \rceil, \qquad K := 2^{d(n)} = \Theta(n^3), \qquad m(n) := \lfloor n / (d(n) + 1) \rfloor,$$
$$c_{\text{buf}}(n) := d(n) + 50, \qquad b(n) := m(n) - c_{\text{buf}}(n), \qquad M := 2^{m(n)}, \qquad B := 2^{b(n)},$$
$$w(n) := 4096 \lceil \ln n \rceil + 2853 = O(\log_2 n), \qquad m_{\text{vf}}(n) := 60 n + 1024.$$
Since $d(n) + 1 > 3\log_2 n$, we have $m(n) \le \frac{n}{3\log_2 n}$ strictly for every $n \ge n_0$, so $M = 2^{m(n)} \le 2^{\frac{1}{3} n / \log_2 n}$. At $n_0 = 65536$: $d_0 = 48$, $K_0 = 2^{48}$, $m(n_0) = 1337$, $c_{\text{buf},0} = 98$, $b_0 = 1239$, $w_0 = 52005$.

Total raw copies across all $K \cdot m(n)$ disjoint leaf `MIX` blocks plus $m_{\text{vf}}(n)$ verification blocks satisfy
$$Q = (w(n) + 1)\bigl(K \cdot m(n) + m_{\text{vf}}(n)\bigr) = O(\log_2 n)\cdot O(n^3)\cdot O(n/\log_2 n) = O(n^4)$$
(the $\log_2 n$ in $w(n)$ cancels the $1/\log_2 n$ in $m(n)$ identically; exact growth index $0$).

## 2. Finite-Branch Cutoff ($n < n_0$)

For $n < n_0 = 65536$, $N < 2^{65536}$ is bounded by an absolute constant. Fix absolute constants $b_{\text{pe},0} = 2n_0 + 50 = 131122$, $m_{\text{cut},0} = b_{\text{pe},0} = 131122$, $\epsilon_{\text{SK},0} = 2^{-131272}$, $w_0 = 16941056$, and $m_0 = 4194304 > 2n_0$. Collect $m_0$ sequential `MIX`-combined pairs $(K_i, P_i)_{i=1}^{m_0}$ of width $w_0$ using the finite-branch QFT parameters above (aggregate synthesis + truncation + ideal-QPE error $\ll 2^{-25}$ uniformly for all $2 \le N < 2^{65536}$). Flip independent uniform coins $\beta_i \in \{0, 1\}$ **after** all $w_0 + 1$ deliveries in each block, measure $P_i$ in $X$/$Y$ ($H S^\dagger$) to obtain $y_i \in \{0, 1\}$, compute the exact integer-scaled empirical score $S_{\text{small}}(x) = \frac{1}{m_0}\sum_{i=1}^{m_0} S_i(x)$ (where $S_i(x) = (-1)^{y_i}\cos(2\pi K_i x/N)$ for $\beta_i = 0$ and $-(-1)^{y_i}\sin(2\pi K_i x/N)$ for $\beta_i = 1$; signed accumulator of width $24 + \lceil\log_2 m_0\rceil + 2$ scaled by $2^{24}$, octant range reduction to $[0, \pi/4]$, degree-$11$ Horner--Taylor remainder $< 2^{-32}$, zero overflow and zero accumulation rounding error), and output the first $x$ with $S_{\text{small}}(x) \ge 0.25$. By Azuma--Hoeffding and a union bound over all $N - 1 < 2^{65536}$ wrong candidates, failure is $< 2^{-19} < 2^{-7}$ in $O(1)$ resources on every branch. Henceforth assume $n \ge n_0 = 65536$.

## 3. Adaptive-Width `CNOT+Z` Non-Negative $\cos^2$ `MIX` Block Protocol ($w(n) = O(\log_2 n)$)

Each `MIX` block $t$ acquires $w(n) + 1$ raw copies sequentially. Extract each copy's label $\hat{k}_{t,u} \in \mathbb{Z}/N\mathbb{Z}$ via $b_{\text{pe}} = 2n + 50$-qubit QPE on $U_{-a}: |y\rangle \mapsto |y - a \bmod N\rangle$ ($O(n^3)$ Cuccaro ripple-carry gates, $O(n)$ qubits, cutoff $m_{\text{cut}} = 2n + 30$, streaming DFS Solovay--Kitaev precision $\epsilon_{\text{SK}} = 2^{-(2n+30)}$, per-copy trace distance $\le 2^{-(n+20)}$). **After** all $w(n) + 1$ deliveries finish, initialize $(K_{\text{acc}}, P_{\text{acc}}) \leftarrow (\hat{k}_{t,0}, P_{t,0})$; for $u = 1, \dots, w(n)$, flip an independent uniform coin $c_{t,u} \in \{0, 1\}$: if $c_{t,u} = 0$, discard $P_{t,u}$; if $c_{t,u} = 1$, apply $\operatorname{CNOT}(P_{\text{acc}} \to P_{t,u})$, measure $P_{t,u}$ in the $Z$ basis ($m_{t,u} \in \{0, 1\}$, exact prob $1/2$ each), and update $K_{\text{acc}} \leftarrow (K_{\text{acc}} + (-1)^{m_{t,u}}\hat{k}_{t,u}) \bmod N$. Output $(K_t, P_t) = (K_{\text{acc}}, P_{\text{acc}})$.

Because each factor $\cos^2(\pi j \hat{k}_{t,u}/N) \in [0, 1]$ is real and non-negative, the exact tower property gives $|\mathbb{E}[\omega^{j K_t} \mid \text{history}_{<t}]| \le \rho^{w(n)} \le 0.2483 / n^2$ for every $j \not\equiv 0 \pmod N$ under arbitrary adaptive quantum memory. Across all $Q = O(n^4)$ raw deliveries, subadditivity of trace distance yields global QFT + SK error $\le Q \cdot 2^{-(n+20)} \ll 2^{-15}$ (at $n_0 = 65536$, $< 2^{-65490}$).

## 4. Lemma A2.1: Parseval Collision-Excess Invariant, Two-Sided Born-Rule Cap, Carry-Bit Convexity, and Dirichlet-Kernel Wrap Bound

For any non-empty list $L$ of integers, let $c_L(z) := \#\{a \in L : a \equiv z \pmod B\}$, $p_L(z) := c_L(z)/|L|$, and $\hat{p}_L(j) := \sum_{z=0}^{B-1} p_L(z) e^{-2\pi i j z / B}$. Define the collision-excess invariant
$$\Phi_b(L) := \frac{B}{|L|^2}\sum_{z=0}^{B-1} c_L(z)^2 - 1 = \sum_{j=1}^{B-1} |\hat{p}_L(j)|^2 \ge 0.$$

1. **Exact Parseval convolution & Born-rule expectation:** For bucket counts $L_y := \#\{(u,v) \in L_L \times L_R : u + v \equiv y \pmod B\}$ and $\mu := |L_L||L_R|/B$, under Born-rule selection $\Pr[Y = y \mid L_L, L_R] = L_y/(B\mu)$,
   $$\mathbb{E}[L_Y \mid L_L, L_R] = \mu\!\left(1 + \sum_{j=1}^{B-1} |\hat{p}_{L_L}(j)|^2 |\hat{p}_{L_R}(j)|^2\right) \le \mu\bigl(1 + \Phi_b(L_L)\Phi_b(L_R)\bigr).$$
2. **Tight combined two-sided Born-rule tail bound:** Since $\sum_{y=0}^{B-1}(L_y - \mu)^2 = B\mu^2 \sum_{j=1}^{B-1} |\hat{p}_{L_L}(j)|^2 |\hat{p}_{L_R}(j)|^2$, observe that for $L_y < \mu/2$, $L_y/\mu < 1/2 < 2(L_y - \mu)^2/\mu^2$, and for $L_y > 2\mu$, $L_y/\mu = 1 + t_y < 2t_y < 2t_y^2 = 2(L_y - \mu)^2/\mu^2$ (where $t_y = (L_y - \mu)/\mu > 1$). Since the two tail sets are disjoint, summing under Born-rule probabilities gives
   $$\Pr\bigl[L_Y < \mu/2 \text{ or } L_Y > 2\mu \mid L_L, L_R\bigr] \le \frac{2}{B\mu^2}\sum_{y=0}^{B-1}(L_y - \mu)^2 \le 2\,\Phi_b(L_L)\,\Phi_b(L_R).$$
3. **Leaf initialization & carry-bit convexity:** For $M = 2^{c_{\text{buf}}} B$ independent uniform draws mod $B$, $\mathbb{E}[\Phi_b(L)] = (B-1)/M < 2^{-c_{\text{buf}}} = 2^{-(d+50)}$. Splitting any matched bucket $L_Y = L_Y^{(0)} \sqcup L_Y^{(1)}$ by the binary carry $c = \mathbf{1}[u_0 + v_0 \ge B] \in \{0, 1\}$ gives $\hat{p}_{L_Y}(j) = \alpha_0 \hat{q}_0(j) + \alpha_1 e^{-2\pi i j/B}\hat{q}_1(j)$ ($\alpha_c = |L_Y^{(c)}|/|L_Y|$). By Jensen's inequality on $|\cdot|^2$, $\Phi_b(L_Y) \le \alpha_0\Phi_b(L_Y^{(0)}) + \alpha_1\Phi_b(L_Y^{(1)})$ with exact constant $1$.
4. **Dirichlet-kernel modular-wrap bound ($B \nmid N$):** Expanding $e^{-2\pi i j x/B} = \sum_{r=0}^{N-1} c_r e^{2\pi i r x/N}$ gives $|c_0| \le B/(2N)$ and $\sum_{r=1}^{N-1}|c_r| \le 1 + \frac{2}{\pi}\ln N$. With $w(n) = 4096\lceil\ln n\rceil + 2853$, $\rho^{w(n)}(1 + \frac{2}{\pi}\ln N) < 0.20/n$, bounding every disjoint `MIX` leaf's chunk-Fourier bias under arbitrary adaptive quantum memory.
5. **Odd-modulus partial-residue reduction ($N = 2^a N_{\text{odd}}$):** On multiples $k = 2^a t \bmod N$ ($t \in \mathbb{Z}_{N_{\text{odd}}}$), shifting by $-\hat{s}_2$ maps $\phi_k(s)$ to phase $e^{2\pi i t(s_2 - \hat{s}_2)/N_{\text{odd}}}$ ($s_2 = s \bmod N_{\text{odd}}$), giving exact $X$-basis expectation $1$ if $\hat{s}_2 \equiv s_2 \pmod{N_{\text{odd}}}$ and $0$ otherwise.

## 5. Streaming `S_Q = O(n)` Balanced Binary Tree Traversal & Fixed-Size Cap (`M = 2^m`)

1. **DFS Traversal & Fixed-Size Thinning:** Traverse the balanced binary tree of depth $d(n) = \lceil 3\log_2 n\rceil$ ($K = 2^{d(n)} = \Theta(n^3)$ disjoint leaf `MIX` blocks) in depth-first order. Every node outputs a list of exact size $M = 2^m = 2^{c_{\text{buf}}} B$. At each internal merge node $\ell \in \{1, \dots, d\}$ on two child lists of size $M$:
   - Compute bucket counts $L_y$ on the next $b$-bit chunk (raw mean $\mu = M^2/B = 2^{c_{\text{buf}}} M \ge 2M$), apply label-register `iQFT` ($H^{\otimes q_j}$ on $|j\rangle$, $q_j \le m(n) + 1 = O(n/\log_2 n)$ qubits), and project $|j\rangle$ onto $|0^{q_j}\rangle$.
   - Abort if $|L_Y| < \mu/2$ or $|L_Y| > 2\mu$. Otherwise retain exactly the first $M$ collision tuples (always feasible since $\mu/2 = 2^{c_{\text{buf}}-1} M \ge M$).
   - By Lemma A2.1(2) with $c_{\text{buf}} = d(n) + 50$, level-1 failure is $\le 2 K^{-2} 2^{-100}$, so the union bound across all $K - 1$ internal nodes is $< 2 K^{-1} 2^{-100} \le 2^{-147} \ll 2^{-100}$.
2. **Exact Integer Final Verifier ($\epsilon = 1$):** At the root, acquire $m_{\text{vf}}(n) = 60n + 1024$ fresh disjoint `MIX` blocks sequentially and verify candidate $s$ using the degree-$11$ Horner--Taylor exact signed-integer accumulator (width $24 + \lceil\log_2 m_{\text{vf}}\rceil + 2$, threshold $0.31$, failure $< 2^{-15}$ by Azuma--Hoeffding).
3. **Total failure probability:** $< 2^{-15}$ (QFT + SK) $+ 2^{-100}$ (tree caps) $+ 2^{-15}$ (final verifier) $< 2^{-7}$, yielding unconditional success probability $\ge 1 - 2^{-7} > 2/3$ against every admissible adaptive spectral channel provider ($\epsilon(n) = 1$).

## 6. Joint Resource Accounting (Every Execution Branch)

- **Total charged sequential work $T(N, s)$:** Across all $K - 1 = \Theta(n^3)$ internal nodes, sort-and-merge on $b$-bit chunk keys takes $O(M \log M \cdot n) = O(n^2 \cdot 2^{m(n)})$ bit ops per node, giving $O(K \cdot n^2 \cdot 2^{m(n)}) = O(n^5 \cdot 2^{\frac{1}{3} n / \log_2 n})$ (strictly dominating acquisition $Q \cdot \operatorname{poly}(n) = \operatorname{poly}(n)$ and final verification $m_{\text{vf}} \cdot \operatorname{poly}(n) = \operatorname{poly}(n)$; exact growth index $1$).
- **Peak classical workspace $S_C(N, s)$:** The DFS stack stores at most $O(d(n)) = O(\log_2 n)$ active lists of exact size $M = 2^{m(n)}$ with $O(n)$-bit keys, taking $O(d(n) \cdot n \cdot M) = O(n(\log_2 n) \cdot 2^{\frac{1}{3} n / \log_2 n})$ bits (exact growth index $1$).
- **Peak quantum workspace $S_Q(N, s)$:** $O(n)$ reused acquisition/QPE on $U_{-a}$ + $O(n)$ streaming DFS Solovay--Kitaev ancilla + $2d(n) + 1 = O(\log_2 n)$ active DFS phase qubits + $q_j \le m(n) + 1 = O(n/\log_2 n)$ streaming label-register `iQFT` + $\le m(n) + c_{\text{buf}}(n) + 2 = O(n/\log_2 n)$ active bucket index register $= O(n)$ qubits total (exact growth index $0$).
- **Total acquired raw copies $Q(N, s)$:** $(w(n) + 1)(K \cdot m(n) + m_{\text{vf}}(n)) = O(n^4)$ raw copies on every branch (exact growth index $0$).
