# PaddedLeafMIX-Grover-LinearQ: Constant-Width Padded LEAFMIX (m = ceil(1.50 n), w = 2853) with O(n^3 (log2 n) 2^(n/2)) Work, O(n^2) Classical Space, O(n) Qubits, O(n) Copies, and eps = 1

## 1. Exact Problem Statement and Parameters

Fix any integer $N \ge 2$, let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, and fix an unknown secret $s \in \mathbb{Z}/N\mathbb{Z}$. Under the adaptive spectral channel model with fractional error tolerance $\epsilon(n) = 1$, every delivered copy is supported on $V_s = \operatorname{span}\{|\phi_k(s)\rangle \otimes |\chi_k\rangle\}$ with diagonal law satisfying
$$\left|\sum_{k=0}^{N-1} p_\tau(k) \omega^{jk}\right| \le 1 - 2^{-10} \qquad (\forall j \not\equiv 0 \pmod N),$$
uniformly over the provider's private quantum memory state $\tau$.

Fix the absolute constants:
$$\mu = 1.50, \qquad w = 2853, \qquad \rho = 1 - 2^{-11}, \qquad n_0 = 2^{16} = 65536.$$
For $n > n_0$, set the subset-sum padding threshold $m_{\text{pad}} = \lceil 1.50 n \rceil > n$ and output block count $M_{\text{out}} = 50 n > m_{\text{pad}}$. The algorithm acquires exactly $M_{\text{out}} = 50 n$ sequential `MIX` blocks of constant width $w = 2853$ (total raw copies $Q = (w + 1) M_{\text{out}} = (2854) \cdot 50 n = O(n)$—strictly linear in $n$, exact growth index $0$).

## 2. Finite-Branch Cutoff ($n \le n_0 = 2^{16}$)

For $n \le n_0 = 2^{16}$, $N < 2^{2^{16}}$ is bounded by an absolute constant. Fix absolute constants $b_{\text{pe},0} = 131122$, $w_0 = 268599296$, and $m_0 = 4194304$. Collect $m_0$ sequential `MIX`-combined leaves $(K_i, P_i)_{i=1}^{m_0}$ of width $w_0$ (using Section 3's QPE-based $\operatorname{QFT}_N^\dagger$ with $b_{\text{pe},0}$ qubits, total QFT trace distance $< 2^{-25}$), flip independent uniform coins $\beta_i \in \{0, 1\}$ **after** all $w_0 + 1$ deliveries in each block, measure $P_i$ in the $X$ ($H$) or $Y$ ($HS^\dagger$) basis to obtain $y_i \in \{0, 1\}$, compute the 30-bit fixed-point score $S_{\text{small}}(x) = \frac{1}{m_0}\sum_{i=1}^{m_0} S_i(x)$ (where $S_i(x) = (-1)^{y_i} \cos(2\pi K_i x / N)$ for $\beta_i = 0$ and $-(-1)^{y_i}\sin(2\pi K_i x / N)$ for $\beta_i = 1$) for every $x \in \mathbb{Z}/N\mathbb{Z}$, and output the first $x$ with $S_{\text{small}}(x) \ge 0.25$. By Azuma--Hoeffding and a union bound over all $N - 1 < 2^{2^{16}}$ wrong candidates, failure is $< 2^{-19} < 2^{-7}$ in $O(1)$ time, space, and samples on every branch. Henceforth assume $n > n_0 = 2^{16}$.

## 3. Constant-Width Padded `LEAFMIX` Lemma (Adaptive Spectral Channel)

1. **`MIX` Block Protocol (Exact `CNOT+Z` Non-Negative $\cos^2$ Lemma, Constant Width $w = 2853$):** Each block $t \in \{1, \dots, M_{\text{out}} \}$ acquires $w + 1$ raw copies sequentially. Extract each copy's label $\hat{k}_{t,u} \in \mathbb{Z}/N\mathbb{Z}$ via $b_{\text{pe}} = 2n + 50$-qubit QPE on $U_{-a}: |y\rangle \mapsto |y - a \bmod N\rangle$ ($O(n^2)$ Cuccaro ripple-carry gates, $O(n)$ qubits, omitted rotations $m_{\text{cut}} > 2n$, constructive Solovay--Kitaev precision $2^{-(2n+30)}$, per-copy trace distance $\delta_{\text{QFT}} \le 2^{-(n+20)}$). **After** all $w + 1$ deliveries of block $t$ have been acquired and extracted, initialize accumulator $(K_{\text{acc}}, P_{\text{acc}}) \leftarrow (\hat{k}_{t,0}, P_{t,0})$, then for each $u = 1, \dots, w$ flip an independent uniform keep/discard coin $c_{t,u} \in \{0, 1\}$:
   - If $c_{t,u} = 0$: discard the auxiliary register $P_{t,u}$ (leaving $K_{\text{acc}}, P_{\text{acc}}$ unchanged).
   - If $c_{t,u} = 1$: apply $\operatorname{CNOT}(P_{\text{acc}} \to P_{t,u})$, **measure $P_{t,u}$ in the $Z$ basis** to obtain outcome $m_{t,u} \in \{0, 1\}$ (exact probability $\frac{1}{2}$ each, independent of $\hat{k}_{t,0}, \hat{k}_{t,u}, s$, and all prior provider memory), and update $K_{\text{acc}} \leftarrow (K_{\text{acc}} + (-1)^{m_{t,u}} \hat{k}_{t,u}) \bmod N$.
   Output the final pair $(K_t, P_t) = (K_{\text{acc}}, P_{\text{acc}})$, explicitly discarding all measured auxiliary qubits $P_{t,1}, \dots, P_{t,w}$ and register labels $D_{t,0}, \dots, D_{t,w}$. Conditioned on all extracted labels $(\hat{k}_{t,0}, \dots, \hat{k}_{t,w})$, averaging over $(c_{t,u}, m_{t,u})$ yields the **real, non-negative** characteristic factor
   $$\mathbb{E}_{c_{t,u}, m_{t,u}}\!\bigl[\omega^{j c_{t,u} (-1)^{m_{t,u}} \hat{k}_{t,u}}\bigr] = \frac{1}{2} + \frac{1}{4}\omega^{j \hat{k}_{t,u}} + \frac{1}{4}\omega^{-j \hat{k}_{t,u}} = \frac{1 + \cos(2\pi j \hat{k}_{t,u}/N)}{2} = \cos^2\!\left(\frac{\pi j \hat{k}_{t,u}}{N}\right) \in [0, 1].$$
   Because every factor is non-negative, the exact tower property applies **without any loss** under arbitrary adaptive quantum memory: for every nonzero character $j \not\equiv 0 \pmod N$,
   $$\left|\mathbb{E}\bigl[\omega^{j K_t} \mid \text{history}_{<t}\bigr]\right| \le \mathbb{E}\!\left[\prod_{u=1}^w \cos^2\!\left(\frac{\pi j \hat{k}_{t,u}}{N}\right) \;\middle|\; \text{history}_{<t}\right] \le \left(\frac{1 + \rho_0}{2}\right)^w = (1 - 2^{-11})^w = \rho^w,$$
   where $\rho_0 = 1 - 2^{-10}$ is the per-delivery spectral gap and $\rho = 1 - 2^{-11}$.

2. **Exact Tower-Property Decay for Subset Sums ($m = \lceil 1.50 n \rceil > n$):** For any two distinct binary vectors $x \ne x' \in \{0, 1\}^m$ with Hamming distance $d(x, x') = |x \oplus x'| \ge 1$, define $K(x) = (\sum_{t=1}^m x_t K_t) \bmod N$. Applying iterated expectation (tower property) from block $t = m$ down to $t = 1$ yields, for every $j \not\equiv 0 \pmod N$,
   $$\left|\mathbb{E}\bigl[\omega^{j (K(x) - K(x'))}\bigr]\right| \le \rho^{w \cdot d(x, x')}.$$
   Averaging over uniform distinct pairs $(x, x') \in \{0, 1\}^m$ (where each coordinate contributes $\frac{1}{2} \cdot 1 + \frac{1}{2} \cdot \rho^w = \frac{1 + \rho^w}{2}$) and applying Parseval's identity on $\mathbb{Z}/N\mathbb{Z}$ gives the normalized expected collision ratio:
   $$U_0 - 1 \le (N - 1)\left(\frac{1 + \rho^w}{2}\right)^m \le 2^{\,n - m(1 - \log_2(1 + \rho^w))} \le 2^{-0.0202\,n} \ll 2^{-100}$$
   for all $n > n_0 = 2^{16}$, using $m = \lceil 1.50 n \rceil > n$ and constant $w = 2853$.

3. **Global QFT Trace-Distance Budget:** Across all $Q = (w + 1)m = O(n)$ raw deliveries, subadditivity of trace distance gives global QFT error $\le Q \cdot 2^{-(n+20)} \le 2^{-15}$ (for $n > 2^{16}$).

## 4. Linear-Space Measurement & Coherent BBHT Recovery

After acquiring all $M_{\text{out}} = 50 n$ `MIX`-combined pairs $(K_t, P_t)_{t=1}^m$ (stored in $O(m n) = O(n^2)$ classical bits), flip independent uniform coins $\beta_t \in \{0, 1\}$ and measure each phase qubit $P_t$ in the $X$ basis ($H$) if $\beta_t = 0$ or the $Y$ basis ($HS^\dagger$) if $\beta_t = 1$, obtaining classical bit $y_t \in \{0, 1\}$. For each candidate $x \in \{0, \dots, N-1\}$, define the 24-bit fixed-point empirical score (via explicit reversible range reduction to $[0, 1/4]$ followed by Horner--Taylor evaluation with Bennett pebbling, rounding error $< 2^{-18}$):
$$S(x) = \frac{1}{M_{\text{out}}}\sum_{t=1}^{M_{\text{out}}} S_t(x), \qquad S_t(x) = \begin{cases} (-1)^{y_t} \cos(2\pi K_t x / N) & \beta_t = 0, \\ -(-1)^{y_t} \sin(2\pi K_t x / N) & \beta_t = 1. \end{cases}$$

- **True secret ($x = s$):** $\mathbb{E}[S_t(s) \mid K_t, \text{history}_{<t}] = \frac{1}{2}(\cos^2 + \sin^2) \pm 2^{-18} > 0.499$ pointwise.
- **Wrong candidate ($x \ne s$):** $\mathbb{E}[S_t(x) \mid \text{history}_{<t}] = \frac{1}{2}\mathbb{E}[\cos(2\pi K_t (x-s)/N) \mid \text{history}_{<t}] \pm 2^{-18} \le \frac{1}{2}\rho^w + 2^{-18} < 0.125$ (since $\rho^{2853} = (1 - 2^{-11})^{2853} \approx 0.2482$).
- **Exact Azuma--Hoeffding union bound ($M_{\text{out}} = 50 n > n$, threshold $\tau = 0.31$):** With $M_{\text{out}} = 50 n$ sequential `MIX` blocks of constant width $w = 2853$ (total raw copies $Q = (w + 1) \cdot 50 n = O(n)$), threshold $\tau = 0.31$ gives margin $\delta \ge 0.185$ on both sides (wrong-candidate mean $< 0.125$ vs true-candidate mean $> 0.499$). By Azuma--Hoeffding on $[-1, 1]$-valued martingale differences,
  $$\Pr[S(s) < 0.31] \le \exp\!\left(-50 n \cdot \frac{(0.185)^2}{2}\right) < e^{-0.855 n} \ll 2^{-100},$$
  and by a union bound over all $N - 1 < 2^n$ wrong candidates,
  $$\Pr[\exists x \ne s : S(x) \ge 0.31] \le 2^n e^{-0.855 n} < 2^{-0.23 n} \ll 2^{-100} \qquad (n > 2^{16}).$$
- **Explicit power-of-2 BBHT search over $u \in \{0,1\}^n$ (guarding $u < N$):** Prepare $H^{\otimes n}|0\rangle$ and run standard truncated dyadic BBHT ($M_{\text{cap}} = 50\lceil 2^{n/2}\rceil$, $B_{\text{rem}} = M_{\text{cap}} - C_{\text{cum}} - 1$, terminating when $B_{\text{rem}} < 1$, stage cap $m_j = \min(\lfloor (6/5)^j \rfloor, B_{\text{rem}})$, charging $m_j + 1$ per stage) marking $f(u) = 1 \iff u < N \land S(u) \ge 0.31$. Each oracle call evaluates $S(u)$ coherently in $O(m \cdot n^2) = O(n^3 \log_2 n)$ Clifford+T gates and $O(n)$ qubits (via Bennett pebbling on the $24$-bit score accumulator, uncomputing all intermediates).
- Total unconditional failure probability across global QFT error ($\le 2^{-15}$), Azuma--Hoeffding false-positive/negative ($\ll 2^{-100}$), and BBHT truncation ($\le 2^{-10}$) is $< 2^{-7}$ (success $\ge 1 - 2^{-7} > 2/3$) on every branch and against every admissible provider.

## 5. Joint Worst-Case Resource Accounting

- **Total charged sequential work $T(N, s)$:** $O(n^3 \cdot 2^{n/2})$ bit operations on EVERY branch (exact growth index $1$).
- **Peak classical workspace $S_C(N, s)$:** $m = 50n$ extracted $n$-bit labels + $m$ outcome bits + coins = $O(n^2)$ bits on EVERY branch (exact growth index $0$).
- **Peak quantum workspace $S_Q(N, s)$:** $n$-qubit search register + $O(n)$-qubit QPE / score accumulator = $O(n)$ qubits on EVERY branch (exact growth index $0$).
- **Total acquired raw copies $Q(N, s)$:** $(w + 1) \cdot 50 n = O(n)$ raw copies on EVERY branch (exact growth index $0$).
- **Error tolerance:** $\epsilon(n) = 1$ (full adaptive spectral channel model).
