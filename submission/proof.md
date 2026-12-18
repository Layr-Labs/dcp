# PreFilter-SubQuadSpace-SC32-MIX: Adaptive eps=1 Sub-Quadratic Classical Space (O(n^3/2)), Linear Qubits (O(n)), and O(n 2^(n - (1/8)sqrt(n))) Samples via CNOT+Z cos^2 MIX

## 1. Exact Problem Statement and Parameters

Fix any integer $N \ge 2$, let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, and fix an unknown secret $s \in \mathbb{Z}/N\mathbb{Z}$. Under the adaptive spectral channel model with fractional error tolerance $\epsilon(n) = 1$, every delivered copy is supported on $V_s = \operatorname{span}\{|\phi_k(s)\rangle \otimes |\chi_k\rangle\}$ with diagonal law satisfying
$$\left|\sum_{k=0}^{N-1} p_\tau(k)\omega^{jk}\right| \le 1 - 2^{-10} \qquad (\forall j \not\equiv 0 \pmod N),$$
uniformly over the provider's private quantum memory state $\tau$.

Fix the absolute constants:
$$n_0 = 4096, \qquad w = 2853, \qquad \rho_0 = 1 - 2^{-10}, \qquad \rho = \frac{1 + \rho_0}{2} = 1 - 2^{-11}.$$
For $n \ge n_0$, set:
$$m_{\text{pre}} := \lceil 8 \sqrt{n} \rceil, \qquad m_{\text{vf}} := 60 n + 1024, \qquad V_{\max} := \bigl\lceil 16 \cdot 2^{n - \sqrt{n}/8} \bigr\rceil.$$

## 2. Finite-Branch Cutoff ($n < n_0$)

For $n < n_0 = 4096$, $N < 2^{4096}$ is bounded by an absolute constant. Fix absolute constants $b_{\text{pe},0} = 8242$, $w_0 = 16941056$, and $m_0 = 4194304$. Collect $m_0$ sequential `MIX`-combined pairs $(K_i, P_i)_{i=1}^{m_0}$ of width $w_0$ (using separate finite-branch QFT parameters $b_{\text{pe},0} = 8242$, zero rotation truncation $m_{\text{cut},0} = b_{\text{pe},0}$ keeping all $R_k$ gates up to $k = b_{\text{pe},0}$, and fixed per-gate Solovay--Kitaev precision $\epsilon_{\text{SK},0} = 2^{-8392}$; across all $Q_0 = m_0(w_0+1)$ copies and at most $b_{\text{pe},0}^2$ controlled rotations per copy, total synthesis + truncation + ideal-QPE error is $\le Q_0 b_{\text{pe},0}^2 \epsilon_{\text{SK},0} + Q_0 \cdot 2^{-(n_0+20)} \ll 2^{-25}$ uniformly for every $2 \le N < 2^{4096}$), flip independent uniform coins $\beta_i \in \{0, 1\}$ **after** all $w_0 + 1$ deliveries in each block, measure $P_i$ in the $X$/$Y$ basis to obtain $y_i \in \{0, 1\}$, compute the exact integer-scaled empirical score $S_{\text{small}}(x)$ (signed register of width $24 + \lceil\log_2 m_0\rceil + 2$ scaled by $2^{24}$, explicit octant range reduction to $[0, \pi/4]$, degree-$11$ Horner--Taylor remainder $\le (\pi/4)^{12}/12! < 2^{-32}$, zero overflow and zero accumulation rounding error) = \frac{1}{m_0}\sum_{i=1}^{m_0} S_i(x)$ (where $S_i(x) = (-1)^{y_i}\cos(2\pi K_i x / N)$ for $\beta_i = 0$ and $-(-1)^{y_i}\sin(2\pi K_i x / N)$ for $\beta_i = 1$), and output the first $x$ with $S_{\text{small}}(x) \ge 0.25$. By Azuma--Hoeffding and a union bound over all $N - 1 < 2^{4096}$ wrong candidates, failure is $< 2^{-19} < 2^{-7}$ in $O(1)$ resources on every branch. Henceforth assume $n \ge n_0 = 4096$.

## 3. Exact `CNOT+Z` Non-Negative $\cos^2$ `MIX` Block Protocol (Constant Width $w = 2853$)

Each `MIX` block $t$ acquires $w + 1$ raw copies sequentially. Extract each copy's label $\hat{k}_{t,u} \in \mathbb{Z}/N\mathbb{Z}$ via $b_{\text{pe}} = 2n + 50$-qubit QPE on $U_{-a}: |y\rangle \mapsto |y - a \bmod N\rangle$ ($O(n^2)$ Cuccaro ripple-carry gates, $O(n)$ qubits, omitted rotations $m_{\text{cut}} > 2n$, constructive Solovay--Kitaev precision $2^{-(2n+30)}$, per-copy trace distance $\delta_{\text{QFT}} \le 2^{-(n+20)}$). **After** all $w + 1$ deliveries of block $t$ finish, initialize $(K_{\text{acc}}, P_{\text{acc}}) \leftarrow (\hat{k}_{t,0}, P_{t,0})$; for each $u = 1, \dots, w$, flip an independent uniform keep/discard coin $c_{t,u} \in \{0, 1\}$:
- If $c_{t,u} = 0$: discard $P_{t,u}$ (leaving $K_{\text{acc}}, P_{\text{acc}}$ unchanged).
- If $c_{t,u} = 1$: apply $\operatorname{CNOT}(P_{\text{acc}} \to P_{t,u})$, **measure $P_{t,u}$ in the $Z$ basis** to get $m_{t,u} \in \{0, 1\}$ (exact prob $1/2$ each), and update $K_{\text{acc}} \leftarrow (K_{\text{acc}} + (-1)^{m_{t,u}}\hat{k}_{t,u}) \bmod N$.

Output $(K_t, P_t) = (K_{\text{acc}}, P_{\text{acc}})$, explicitly discarding all measured auxiliary qubits $P_{t,1}, \dots, P_{t,w}$ and register labels $D_{t,0}, \dots, D_{t,w}$. Averaging over $(c_{t,u}, m_{t,u})$ yields the **real, non-negative** factor $\cos^2(\pi j \hat{k}_{t,u}/N) \in [0, 1]$, so by exact tower property under arbitrary adaptive quantum memory, every $j \not\equiv 0 \pmod N$ satisfies:
$$\bigl|\mathbb{E}[\omega^{j K_t} \mid \text{history}_{<t}]\bigr| \le \mathbb{E}\!\left[\prod_{u=1}^w \cos^2\!\left(\frac{\pi j \hat{k}_{t,u}}{N}\right) \;\middle|\; \text{history}_{<t}\right] \le \rho^w = (1 - 2^{-11})^{2853} < 0.2483.$$
Across all $Q \le (w + 1)(m_{\text{pre}} + V_{\max} m_{\text{vf}}) = O(n \cdot 2^{n - \sqrt{n}/8})$ raw deliveries, subadditivity of trace distance (with $b_{\text{pe,vf}} = 3n + 50$ on verification QPEs, per-copy error $\le 2^{-(2n+20)}$) keeps global QFT error $\le Q \cdot 2^{-(2n+20)} < 2^{-15}$.

## 4. Stored-Prefix Pre-Filter & Hard-Capped Verification

1. **Prefix Acquisition ($m_{\text{pre}} = \lceil 8\sqrt{n} \rceil$ `MIX` blocks, $O(n^{3/2})$ bits):** Acquire $m_{\text{pre}}$ `MIX` blocks, flip independent uniform coins $\beta_i \in \{0, 1\}$, measure $P_i$ in $X$/$Y$ to get $y_i \in \{0, 1\}$, and store $(K_i, \beta_i, y_i)$ in $m_{\text{pre}}(n+2) = O(n^{3/2})$ classical bits.
2. **Pre-Filter Loop & Verification ($V_{\max} = \lceil 16 \cdot 2^{n - \sqrt{n}/8} \rceil$):** Initialize $v \leftarrow 0$. For $x = 0, \dots, N - 1$, compute $S_{\text{pre}}(x) = \frac{1}{m_{\text{pre}}}\sum_{i=1}^{m_{\text{pre}}} S_i(x)$ using exact integer accumulation (signed register of width $24 + \lceil\log_2 m_{\text{pre}}\rceil + 2$ scaled by $2^{24}$, zero overflow and zero accumulation rounding): extract the top $40$ fractional bits of $(K_i x \bmod N)/N$ via schoolbook long division, apply octant range reduction to $[0, \pi/4]$, evaluate degree-$11$ Horner--Taylor $\cos/\sin$ (remainder $\le (\pi/4)^{12}/12! < 2^{-32}$), and round each term to $24$ fractional bits (per-term error $< 2^{-23} < 2^{-18}$). If $S_{\text{pre}}(x) < 0.31$, continue. Otherwise increment $v \leftarrow v + 1$; if $v > V_{\max}$, immediately abort and output $0$. Else acquire $m_{\text{vf}} = 60 n + 1024$ fresh `MIX` blocks sequentially (reusing $O(n)$ qubits), accumulate the fixed-point score $S_{\text{vf}}(x)$ in $O(1)$ registers, and output $x$ immediately if $S_{\text{vf}}(x) \ge 0.31$.

## 5. Exact Azuma--Hoeffding Correctness Proof ($\epsilon = 1$)

Every term $S_i(x) \in [-1, 1]$ satisfies $\mathbb{E}[S_i(s) \mid \text{history}_{<i}] > 0.499$ and $\mathbb{E}[S_i(x) \mid \text{history}_{<i}] \le \frac{1}{2}\rho^w + 2^{-25} < 0.125$ for every $x \ne s$. With threshold $\tau = 0.31$ (margin $\delta \ge 0.185$ on both sides):
1. **True-secret prefix miss:** $\Pr[S_{\text{pre}}(s) < 0.31] \le \exp(-m_{\text{pre}}(0.185)^2/2) \le e^{-0.1369\sqrt{n}} \le e^{-8.76} < 0.0002$ ($n \ge 4096$).
2. **Markov cap:** Every $x \ne s$ passes $S_{\text{pre}}$ with probability $\le e^{-0.1369\sqrt{n}} \le 2^{-\sqrt{n}/8}$ (since $0.1369/\ln 2 \approx 0.1975 > 1/8$). Even if $x = s$ also passes, aborting ($v > V_{\max}$) implies $\#\{x \ne s : S_{\text{pre}}(x) \ge 0.31\} \ge V_{\max}$, which has probability $\le 2^{n - \sqrt{n}/8} / (16 \cdot 2^{n - \sqrt{n}/8}) = 1/16 = 0.0625$ by Markov's inequality.
3. **Verification accuracy:** Each verification errs with probability $\le \exp(-(60n + 1024)(0.185)^2/2) \le e^{-1.026 n - 17.5} \ll 2^{-n - 25}$. Union-bounding over at most $V_{\max} \le 16 \cdot 2^n$ checks gives failure $\le 16 \cdot 2^{-25} = 2^{-21}$.
4. **Total failure:** $< 2^{-15} + 0.0002 + 0.0625 + 2^{-21} < 0.07 < 2^{-3}$ (and strictly $< 1/4$, unconditional success $> 0.93 > 3/4 > 2/3$ against every admissible provider).

## 6. Joint Worst-Case Resource Accounting

- **Total charged sequential work $T(N, s)$:** $O(n^{5/2}(\log_2 n) \cdot 2^n)$ on every branch (prefix loop: $N \cdot m_{\text{pre}} \cdot O(n^2 \log_2 n)$, explicitly charging $O(n \log_2 n)$ classical-label RAM addressing and uniform circuit-generation overhead per term read; verification: $V_{\max} \cdot m_{\text{vf}} \cdot O(n^3 \log_2 n) = o(n^{5/2}(\log_2 n)2^n)$; exact growth index $1$).
- **Peak classical workspace $S_C(N, s)$:** $O(n^{3/2})$ bits on every branch (exact growth index $0$).
- **Peak quantum workspace $S_Q(N, s)$:** $O(n)$ qubits on every branch (exact growth index $0$).
- **Total acquired raw copies $Q(N, s)$:** $(w+1)(m_{\text{pre}} + V_{\max} m_{\text{vf}}) = O(n \cdot 2^{n - \sqrt{n}/8})$ raw copies on every branch (exact growth index $1$).
- **Error tolerance:** $\epsilon(n) = 1$ (full adaptive spectral channel model).
