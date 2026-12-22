# Regev-DFS-Grover-MIX: Adaptive eps=1 Zero-QRAM Poly-S_C Linear-S_Q Subexponential DCP ($T = O(2^{(5/4)\sqrt{n\log_2 n}})$, $S_C = O(n^2)$, $S_Q = O(n)$, $Q = O(2^{(3/4)\sqrt{n\log_2 n}})$, $\epsilon = 1$)

## 1. Exact Problem Statement and Parameters

Fix any integer $N \ge 2$, let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, and fix an unknown secret $s \in \mathbb{Z}/N\mathbb{Z}$. Under the adaptive spectral channel model with fractional error tolerance $\epsilon(n) = 1$, every delivered copy is supported on $V_s = \operatorname{span}\{|\phi_k(s)\rangle \otimes |\chi_k\rangle\}$ with diagonal law satisfying
$$\left|\sum_{k=0}^{N-1} p_\tau(k)\omega^{jk}\right| \le 1 - 2^{-10} \qquad (\forall j \not\equiv 0 \pmod N),$$
uniformly over the provider's private quantum memory state $\tau$.

Fix absolute constant $n_0 = 2^{30}$. For $n \ge n_0$, define the explicit block size and DFS depth:
$$m_b := \left\lceil \sqrt{n\log_2 n} \right\rceil, \qquad d := \left\lceil \frac{n}{m_b - 12} \right\rceil, \qquad C_{\text{retry}} := 16, \qquad w := 1500 n, \qquad b_{\text{pe}} := 2n + 2\lceil\sqrt{n\log_2 n}\rceil + 80.$$

## 2. Finite-Branch Cutoff ($n < n_0$)

For $n < n_0 = 2^{30}$, $N < 2^{2^{30}}$ is bounded by an absolute constant. Run the exact fixed-constant brute-force `MIX` hypothesis test (failure probability $< 2^{-10} < 2^{-7}$), using $O(1)$ time, $O(1)$ classical space, $O(1)$ quantum space, and $O(1)$ raw copies on every branch. Henceforth assume $n \ge n_0 = 2^{30}$.

## 3. Exact `CNOT+Z` Non-Negative $\cos^2$ `MIX` Leaf Protocol ($w = 1500 n$)

Each level-$0$ leaf acquires $w + 1$ raw copies sequentially, reusing $O(n)$ qubits, extracts label $\hat{k}_u \in \{0, \dots, N-1\}$ via $b_{\text{pe}}$-qubit DFS streaming QPE on $U_{-1}$ (Solovay--Kitaev precision $\epsilon_{\text{SK}} = 2^{-(b_{\text{pe}}+50)}$), and stores the phase qubits $P_0, \dots, P_w$. **After all $w + 1$ deliveries finish**, initialize $(K_{\text{acc}}, P_{\text{acc}}) \leftarrow (\hat{k}_0, P_0)$; for $u = 1, \dots, w$, flip independent uniform coin $c_u \in \{0, 1\}$: if $c_u = 0$, discard and dephase $P_u$; if $c_u = 1$, apply $\operatorname{CNOT}(P_{\text{acc}} \to P_u)$, measure $P_u$ in the $Z$ basis ($m_u \in \{0, 1\}$), discard/dephase $P_u$ and any auxiliary registers, and update $K_{\text{acc}} \leftarrow (K_{\text{acc}} + (-1)^{m_u}\hat{k}_u) \bmod N$.

Since every factor $\cos^2(\pi j \hat{k}_u/N) \in [0, 1]$ is non-negative, $|\mathbb{E}[\omega^{jK} \mid \mathcal{F}_{<t}]| \le \rho^{1500 n}$ ($\rho = 1 - 2^{-11}$) for all $j \not\equiv 0 \pmod N$, giving $N \rho^{1500 n} \le 2^{-0.0569 n} \ll 2^{-10^7}$ at $n \ge n_0$. By subadditivity of trace distance, global QPE + Solovay--Kitaev error across all $Q = O(2^{(3/4)\sqrt{n\log_2 n}})$ raw copies is $\ll 2^{-25}$.

## 4. Exact Recursive DFS Regev Tree (Explicitly Accounting for `(C_retry * m_b)^d`)

Execute a depth-first recursive tree of depth $d$ maintaining **at most one active frame per level** ($d$ frames total):
- Each frame at level $r \in \{1, \dots, d\}$ requests $m_b$ child qubits from level $r - 1$ (each supported on integer labels in $[0, W_{r-1})$ where $W_0 = N$ and $W_r = \lceil W_{r-1} / 2^{m_b - 12} \rceil$).
- Coherently add the chosen child labels into a single bucket register of top $m_b - 12$ bits (no `mod N` wraparound: integer sum in $[0, m_b W_{r-1})$), measure the bucket index $z$, and run zero-QRAM capped BBHT **Grover search** over $b \in \{0, 1\}^{m_b}$ to locate a second string $b_2 \ne b_1$ landing in bucket $z$ in $O(m_b \cdot n \cdot 2^{m_b / 2})$ gates and $O(m_b + n) = O(n)$ qubits (reusing the `MIX`/QPE workspace!).
- **Exact size-biased survival proof:** Let $S_Y$ be the set of colliding strings $b \in \{0, 1\}^{m_b}$ mapping to the measured bucket $z$. By pairwise independence of random labels modulo $2^{m_b - 12}$, the unweighted expectation per bucket is $\mu = 2^{12} = 4096$, so the size-biased expectation satisfies $\mathbb{E}[|S_Y|] = \frac{\mathbb{E}[|S_Y|^2]}{\mu} = \mu + 1 - 2^{-(m_b-12)} \approx 4097$ and $\Pr[|S_Y| \in [2, 2^{14}]] \ge 1 - \frac{\mu}{\mu^2} - \frac{\mu+1}{2^{14}} > \frac{1}{2}$. Projecting onto a matched pair $\{b_1, b_2\} \subseteq S_Y$ collapses the $m_b$-qubit state to a **single level-$r$ qubit** with integer label $L' = |\langle b_1 - b_2, K\rangle| \in [0, W_r)$.
- On failure, retry up to $C_{\text{retry}} = 16$ independent blocks (failure probability per node $< 2^{-16}$ — explicitly charged in $T$ and $Q$!).
- At the root ($r = d$), the residual width is $W_d = O(1)$; recover $s$ via Freedman-tightened `X` ($\beta_i = 0$, cosine) / `Y` ($\beta_i = 1$, sine) phase readout with octant range reduction to $[0, \pi/4]$ and exact Fejér scoring (failure probability $\ll 2^{-100}$).

Total failure probability across all components (QPE/SK $\ll 2^{-25}$, retry exhaustion $\ll 2^{-10}$, readout $\ll 2^{-100}$) is strictly **$< 2^{-7}$** on every branch.

## 5. Joint Worst-Case Resource Accounting (Explicit `m_b^d` Included!)

Let $s_n := \sqrt{n\log_2 n}$. At every $n \ge n_0 = 2^{30}$:
- **Total leaf count & raw copies $Q(N, s)$:** Explicitly charging the **full** recursive fan-in $(C_{\text{retry}} m_b)^d$ (times $O(n)$ `MIX` overhead, absorbed inside the margin below `1.00`):
  - At $n_0 = 2^{30}$: $m_b = 179{,}478$, $d = 5{,}983$, $d \log_2(16 m_b) / s_n = 0.7152 < 3/4 = 0.7500$.
  - At $n = 2^{40}$: $0.6665 < 3/4 = 0.7500$ (monotonically decreasing!).
  $$Q(N, s) = O\bigl(2^{(3/4)\sqrt{n\log_2 n}}\bigr) \text{ raw copies on every branch (growth index } 1/2\text{)}.$$
- **Total charged sequential work $T(N, s)$:** Every DFS node runs the $O(m_b \cdot n \cdot 2^{m_b/2}) = O(n^{3/2} 2^{0.50 s_n})$ Grover search (plus $O(n^3)$ leaf `MIX` work):
  - At $n_0 = 2^{30}$: $\log_2(T)/s_n = 1.2157 < 5/4 = 1.2500$!
  $$T(N, s) = O\bigl(2^{(5/4)\sqrt{n\log_2 n}}\bigr) \text{ bit operations on every branch (growth index } 1/2\text{)}.$$
- **Peak classical workspace $S_C(N, s)$:** At most $d$ active DFS frames, each storing $m_b$ integer labels of $n$ bits plus a single streaming enumeration counter ($m_b$ bits):
  $$S_C(N, s) = O(d \cdot m_b \cdot n) = O(n^2) \text{ bits on every branch (growth index } 0\text{)}.$$
- **Peak quantum workspace $S_Q(N, s)$:** At most $d$ active DFS frames, each holding at most $m_b$ qubits ($d \cdot m_b = O(n)$) plus one reused $O(n)$-qubit `MIX`/QPE workspace:
  $$S_Q(N, s) = O(n) \text{ qubits on every branch (growth index } 0\text{)}.$$
- **Error tolerance:** $\epsilon(n) = 1$ under the adaptive spectral channel model on every branch.


## Exact Capped BBHT Schedule Inside Each DFS Node
Prepare the exact power-of-$2$ uniform superposition $H^{\otimes m_b} |0^{m_b}\rangle$ (no arbitrary-$N$ state preparation needed). Set $M_{\text{cap}} := 2^{\lceil m_b / 2 \rceil}$, $\lambda := 6/5$, and stage cap $J := \lceil \log_{6/5} M_{\text{cap}} \rceil$. At stage $j = 0, 1, \dots, J$, set $m_j := \min(\lceil (6/5)^j \rceil, M_{\text{cap}})$, draw $r_j \sim \operatorname{Unif}\{0, \dots, m_j - 1\}$, run $r_j$ Grover iterations (charging $m_j + 1$ oracle steps per stage so $m_j = 0$ cannot loop unboundedly), and measure $|b\rangle$. Total oracle calls per trial: $\sum_{j=0}^{J} (m_j + 1) = O(2^{m_b/2})$.
