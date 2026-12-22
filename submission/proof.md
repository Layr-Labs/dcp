# Streaming-LinearSpace-MIX: Adaptive eps=1 Exact Linear-Classical Linear-Quantum DCP ($T = O(n^3 2^n)$, $S_C = O(n)$, $S_Q = O(n)$, $Q = O(n 2^n)$, $\epsilon = 1$)

## 1. Exact Problem Statement and Parameters

Fix any integer $N \ge 2$, let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, and fix an unknown secret $s \in \mathbb{Z}/N\mathbb{Z}$. Under the adaptive spectral channel model with fractional error tolerance $\epsilon(n) = 1$, every delivered copy is supported on $V_s = \operatorname{span}\{|\phi_k(s)\rangle \otimes |\chi_k\rangle\}$ with diagonal law satisfying
$$\left|\sum_{k=0}^{N-1} p_\tau(k)\omega^{jk}\right| \le 1 - 2^{-10} \qquad (\forall j \not\equiv 0 \pmod N),$$
uniformly over the provider's private quantum memory state $\tau$.

Fix absolute constants $n_0 = 256$, $w = 2853$, $\rho_0 = 1 - 2^{-10}$, and $\rho = (1 + \rho_0)/2 = 1 - 2^{-11}$. For $n \ge n_0$, set
$$m_{\text{vf}} := 32 n + 512, \qquad b_{\text{pe}} := 2n + 2\lceil \log_2 n \rceil + 80.$$

## 2. Finite-Branch Cutoff ($n < n_0$)

For $n < n_0 = 256$, $N < 2^{256}$ is bounded by an absolute constant. Run the exact same streaming hypothesis test with fixed constant parameters ($m_0 = 32 n_0 + 512$, $b_{\text{pe},0} = 608$, Solovay--Kitaev precision $\epsilon_{\text{SK},0} = 2^{-708}$), achieving failure probability $< 2^{-10}$ in $O(1)$ time, $O(1)$ classical space, $O(1)$ quantum space, and $O(1)$ raw copies on every branch. Henceforth assume $n \ge n_0 = 256$.

## 3. Exact `CNOT+Z` Non-Negative $\cos^2$ `MIX` Block Protocol ($w = 2853$)

Each `MIX` block acquires $w + 1 = 2854$ raw copies sequentially, reusing $O(n)$ qubits. On each copy $u \in \{0, \dots, w\}$, extract label $\hat{k}_u \in \{0, \dots, N-1\}$ via $b_{\text{pe}}$-qubit DFS streaming QPE on $U_{-1}$ (Solovay--Kitaev precision $\epsilon_{\text{SK}} = 2^{-(b_{\text{pe}}+50)}$, per-copy error $\le 2^{-(n + 2\lceil\log_2 n\rceil + 35)}$). After all $w + 1$ deliveries finish, initialize $(K_{\text{acc}}, P_{\text{acc}}) \leftarrow (\hat{k}_0, P_0)$; for $u = 1, \dots, w$, flip independent uniform coin $c_u \in \{0, 1\}$: if $c_u = 0$, discard $P_u$; if $c_u = 1$, apply $\operatorname{CNOT}(P_{\text{acc}} \to P_u)$, measure $P_u$ in the $Z$ basis ($m_u \in \{0, 1\}$), and update $K_{\text{acc}} \leftarrow (K_{\text{acc}} + (-1)^{m_u}\hat{k}_u) \bmod N$.

Since every factor $\cos^2(\pi j \hat{k}_u/N) \in [0, 1]$ is non-negative, $|\mathbb{E}[\omega^{jK} \mid \text{history}_{<t}]| \le \rho^{2853} < 0.2483$ for all $j \not\equiv 0 \pmod N$. Because total raw copies satisfy $Q \le N \cdot m_{\text{vf}} \cdot (w + 1) = O(n 2^n)$, subadditivity of trace distance bounds the global QPE + Solovay--Kitaev error by
$$Q \cdot 2^{-(n + 2\lceil\log_2 n\rceil + 35)} = O(n^{-1} 2^{-35}) \ll 2^{-25}.$$

## 4. Exact Streaming Linear-Space Algorithm ($S_C = O(n)$, $S_Q = O(n)$)

Maintain only the current candidate integer $x \in \{0, \dots, N-1\}$ ($n$ bits), the loop counter $i \in \{0, \dots, m_{\text{vf}} - 1\}$ ($O(\log n)$ bits), and a single signed fixed-point accumulator $\text{acc} \in \mathbb{Z}$ ($O(\log n)$ bits, width $24 + \lceil \log_2 m_{\text{vf}} \rceil$ bits):

1. For $x = 0, 1, \dots, N - 1$:
   - Reset $\text{acc} \leftarrow 0$.
   - For $i = 0, 1, \dots, m_{\text{vf}} - 1$:
     - Run one fresh sequential `MIX` block to obtain $(K_i, P_i)$ ($O(n)$ qubits, reused).
     - Flip an independent uniform coin $\beta_i \in \{0, 1\}$, measure $P_i$ in the $X$ ($\beta_i = 0$, cosine) or $Y$ ($\beta_i = 1$, sine) basis to obtain $y_i \in \{0, 1\}$.
     - Compute the fixed-point score term $S_i(x) = (-1)^{y_i} \cos(2\pi K_i x / N)$ (if $\beta_i = 0$) or $S_i(x) = (-1)^{y_i} \sin(2\pi K_i x / N)$ (if $\beta_i = 1$) via $40$-bit phase slicing, explicit octant range reduction to $[0, \pi/4]$ (using $\sin$/$\cos$ symmetry across all $8$ octants so the $X$/$Y$ coin $\beta_i \in \{0, 1\}$ distinguishes $s$ from $-s \bmod N$ whenever $2s \not\equiv 0 \pmod N$), and degree-$11$ Horner--Taylor rounding to $24$-bit signed fixed point (per-term error $< 2^{-22} \ll 2^{-18}$, using $O(n^2)$ elementary schoolbook bit operations and $O(n)$ classical scratch bits).
     - Update $\text{acc} \leftarrow \text{acc} + \text{round}(2^{24} S_i(x))$ and **immediately discard** $(K_i, y_i, \beta_i)$.
   - If $\text{acc} \ge \lfloor 0.31 \cdot m_{\text{vf}} \cdot 2^{24} \rfloor$, output $x$ and halt.
2. If the loop terminates without halting, output $0$.

## 5. Exact Error Budget & Freedman Martingale Correctness ($\epsilon = 1$)

Because the solver coin $\beta_i \in \{0, 1\}$ is uniform and independent, every term $S_i(x) \in [-1, 1]$ satisfies the exact conditional variance bound $\operatorname{Var}(S_i(x) \mid \mathcal{F}_{i-1}) \le \mathbb{E}[S_i(x)^2 \mid \mathcal{F}_{i-1}] = \frac{1}{2}$ unconditionally under the adaptive spectral channel. Under the true secret $s$, $\mathbb{E}[S_i(s) \mid \mathcal{F}_{i-1}] > 0.499$; under every wrong candidate $x \ne s$, $\mathbb{E}[S_i(x) \mid \mathcal{F}_{i-1}] \le \frac{1}{2}\rho^{2853} + 2^{-18} < 0.125$.

At threshold $\tau = 0.31$ (margin $\delta \ge 0.185$), **Freedman's inequality** gives rate $\delta^2 / (1 + 2\delta/3) = 0.03047$. With $m_{\text{vf}} = 32 n + 512$, the per-candidate error probability (false negative at $x = s$ or false positive at any $x \ne s$) is at most
$$\exp(-0.03047 \cdot (32 n + 512)) \le 2^{-1.407 n - 22.5}.$$
By a union bound over all $N \le 2^n$ candidates, the total statistical failure probability is at most $2^{-0.407 n - 22.5} \ll 2^{-100}$ for all $n \ge n_0 = 256$. Combining with global QPE/SK error $\ll 2^{-25}$, overall failure probability is $\ll 2^{-7}$ uniformly on every branch.

## 6. Joint Worst-Case Resource Accounting

- **Total charged sequential work $T(N, s)$:** At most $N \le 2^n$ candidates $\times$ $m_{\text{vf}} = O(n)$ `MIX` blocks $\times$ $(w + 1) = O(1)$ copies $\times$ $O(n^2)$ bit operations per copy:
  $$T(N, s) = O(n^3 2^n) \text{ bit operations on every branch (growth index } 1\text{)}.$$
- **Peak classical workspace $S_C(N, s)$:** Candidate $x$ ($n$ bits), single streaming `MIX` label ($n$ bits), elementary modular multiplication scratch ($O(n)$ bits), and loop/accumulator registers ($O(\log n)$ bits):
  $$S_C(N, s) = O(n) \text{ bits on every branch (growth index } 0\text{)}.$$
- **Peak quantum workspace $S_Q(N, s)$:** One raw copy register ($n + 1$ qubits), DFS streaming QPE workspace ($O(n)$ qubits), and single `MIX` accumulator ($O(n)$ qubits, reused across every sample and every candidate):
  $$S_Q(N, s) = O(n) \text{ qubits on every branch (growth index } 0\text{)}.$$
- **Total acquired raw copies $Q(N, s)$:** At most $N \cdot m_{\text{vf}} \cdot (w + 1) = O(n 2^n)$ raw copies on every branch (growth index $1$).
- **Error tolerance:** $\epsilon(n) = 1$ under the adaptive spectral channel model on every branch.
