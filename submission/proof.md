# A2-ZFejer-Recycle-Alpha8-DFS-MIX: DFS Open-Bucket Subexponential DCP Recovery ($T = O(n^{9/2} 2^{(13/5)\sqrt{n}})$, $S_C = O(n^2 2^{(13/5)\sqrt{n}})$, $S_Q = O(n^{3/2} 2^{(7/5)\sqrt{n}})$, $Q = O(n^{5/2} 2^{(13/5)\sqrt{n}})$, $\epsilon = 1$)

## 1. Exact Problem Statement and Parameters

Fix any integer $N \ge 2$ (prime, composite, even, or odd — **zero coprimality assumptions**), let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, and fix an unknown secret $s \in \mathbb{Z}/N\mathbb{Z}$. Under the adaptive spectral channel model with fractional error tolerance $\epsilon(n) = 1$, every delivered copy is supported on $V_s = \operatorname{span}\{|\phi_k(s)\rangle \otimes |\chi_k\rangle\}$ with diagonal law satisfying
$$\left|\sum_{k=0}^{N-1} p_\tau(k)\omega^{jk}\right| \le 1 - 2^{-10} \qquad (\forall j \not\equiv 0 \pmod N),$$
uniformly over the provider's private quantum memory state $\tau$.

Fix absolute constants $n_0 = 262144$, $\rho_0 = 1 - 2^{-10}$, and $\rho = (1 + \rho_0)/2 = 1 - 2^{-11}$. For $n \ge n_0$, define using exact integer arithmetic only:
$$d := \lfloor 72\sqrt{n}/100 \rfloor, \qquad w := 2400 n, \qquad m_{\text{read}} := 60 n + 1024, \qquad G := 64, \qquad \alpha := \tfrac{1}{8}.$$

## 2. Finite-Branch Cutoff ($n < n_0$)

For $n < n_0 = 262144$, $N < 2^{262144}$ is bounded by an absolute constant. Fix absolute constants $b_{\text{pe},0} = 524338$, $w_0 = 16941056$, and $m_0 = 16777216 > 2 n_0$. Collect $m_0$ sequential `MIX`-combined pairs $(K_i, P_i)_{i=1}^{m_0}$ of width $w_0$ with zero rotation truncation and fixed per-gate Solovay--Kitaev precision $\epsilon_{\text{SK},0} = 2^{-524438}$. Flip independent uniform coins $\beta_i \in \{0, 1\}$ **after** all $w_0 + 1$ deliveries in each block finish, measure $P_i$ in $X$/$Y$ to obtain $y_i \in \{0, 1\}$, compute the exact integer-scaled empirical score $S_{\text{small}}(x) = \frac{1}{m_0}\sum_{i=1}^{m_0} S_i(x)$ (where $S_i(x) = (-1)^{y_i}\cos(2\pi K_i x/N)$ for $\beta_i = 0$ and $-(-1)^{y_i}\sin(2\pi K_i x/N)$ for $\beta_i = 1$; signed accumulator scaled by $2^{24}$, explicit octant range reduction to $[0, \pi/4]$, degree-$11$ Horner--Taylor remainder $< 2^{-32}$), and output the first $x$ with $S_{\text{small}}(x) \ge 0.25$. By Azuma--Hoeffding ($m_0/32 = 524288 > n_0 \ln 2 + 14 \approx 181718$) and a union bound over all $N - 1 < 2^{262144}$ wrong candidates, failure is $< 2^{-19} < 2^{-7}$ in $O(1)$ resources on every branch. Henceforth assume $n \ge n_0 = 262144$.

## 3. Exact Pointwise `MIX` Uniformization ($w = 2400 n$)

Each `MIX` leaf acquires $w + 1$ raw copies sequentially, extracting label $\hat{k}_u \in \{0, \dots, N-1\}$ via $b_{\text{pe}} = 2n + 50$-qubit QPE on $U_{-1}$ (DFS streaming Solovay--Kitaev precision $\epsilon_{\text{SK}} = 2^{-(2n+100)}$, per-copy error $\le 2^{-(n+20)}$). **After** all $w + 1$ deliveries finish, initialize $(K_{\text{acc}}, P_{\text{acc}}) \leftarrow (\hat{k}_0, P_0)$; for $u = 1, \dots, w$, flip independent uniform coin $c_u \in \{0, 1\}$: if $c_u = 0$, discard $P_u$; if $c_u = 1$, apply $\operatorname{CNOT}(P_{\text{acc}} \to P_u)$, measure $P_u$ in the $Z$ basis ($m_u \in \{0, 1\}$), and update $K_{\text{acc}} \leftarrow (K_{\text{acc}} + (-1)^{m_u}\hat{k}_u) \bmod N$. Since every factor $\cos^2(\pi j \hat{k}_u/N) \in [0, 1]$ is non-negative, the tower property gives $|\mathbb{E}[\omega^{j K} \mid \text{history}_{<t}]| \le \rho^w$ for every $j \not\equiv 0 \pmod N$.

By Fourier inversion on $\mathbb{Z}/N\mathbb{Z}$, for every single $k \in \{0, \dots, N-1\}$,
$$\left|\Pr[K = k \mid \text{history}_{<t}] - \frac{1}{N}\right| \le \frac{1}{N}\sum_{j=1}^{N-1} \rho^w < \rho^w.$$
By subadditivity of trace distance, the global QPE + Solovay--Kitaev synthesis error across all $Q = O(n^{5/2} 2^{(13/5)\sqrt{n}})$ raw copies is $\le Q \cdot 2^{-(n+20)} \ll 2^{-100}$. Even across all $M_0 = O(n \cdot 2^{(13/5)\sqrt{n}})$ leaves, $M_0 \cdot N \cdot \rho^w \le 2^{-179829.0} \ll 2^{-100}$ at $n = n_0$ (and decays strictly faster for all $n > n_0$). Hence every leaf label is jointly indistinguishable in total variation distance from i.i.d. uniform on $\{0, \dots, N-1\}$ up to error $\ll 2^{-100}$.

## 4. $\mathbb{Z}$-Lifted Opposite-Sign Recycled Interval Tree (Zero `mod N` Inside the Tree)

For every integer $N \ge 2$, the quantum phase $e^{2\pi i L s / N}$ depends on $L \in \mathbb{Z}$ only through $L \bmod N$. Lifting every leaf label $K \in [0, N)$ into an unreduced integer $L \in \mathbb{Z}$ is exact with zero wraparound error.

To produce $m_{\text{read}}$ surviving states with label width bounded by $W_{\text{hi}} := 2^{k+2}$ (for any $k \in \{1, 3, \dots, 2\lceil n/2 \rceil + 1\}$):
- Set depth $d_k := \max\!\bigl(0, \min\!\bigl(d, \lceil 0.72\sqrt{\max(0, n - k - 2)} \rceil\bigr)\bigr)$ and radix $B_k := 2^{\lceil (n - k - 2)/d_k \rceil}$ (for $d_k \ge 1$).
- Start at level $0$ with a simultaneous pool of $M_0^{(k)} := \lceil (3.1)^{d_k} \rceil (4 m_{\text{read}} + 2 B_k)$ `MIX`-uniformized leaf pairs $(L, P)$ ($L \in [0, N)$, $W_0 = N$).
- At each level $r = 1, \dots, d_k$, partition all entries in $[-(W_{r-1}-1), W_{r-1}-1]$ into disjoint integer intervals of width $W_r := \lceil W_{r-1}/B_k \rceil$ (zero `mod N`), discarding extreme boundary buckets within distance $W_r / B_k^{1/8}$ of $\pm W_r$.
- **Opposite-sign `m = 0` recycling (exact $1/3$ advancing rate):** Pair each positive interior bucket $+I = [c, c+W_r)$ with its mirror bucket $-I = (-(c+W_r), -c]$ (at level $1$, center $[0, N)$ by subtracting $N/2$, or pair $I_a$ with $I_b$ using exact subtraction `m = 1` on the first pass). Under $\operatorname{CNOT}(P_a \to P_b)$ followed by $Z$-measurement of $P_b$:
  - $m = 0$ (exact prob $1/2$): $L_a + L_b \in (-W_r, W_r)$ advances to level $r$.
  - $m = 1$ (exact prob $1/2$): $L_a - L_b$ remains in level $r - 1$ and is recycled into the next pass at level $r - 1$.
  Across repeated passes, the advancing fraction converges to the exact geometric sum $\frac{1}{4} + \frac{1}{16} + \frac{1}{64} + \dots = \frac{1}{3}$. With explicit Chernoff slack factor $3.1$ per level (failure $\ll 2^{-100}$ per level), at least $M_{d_k} \ge M_0^{(k)} / (3.1)^{d_k} - 2 B_k = 4 m_{\text{read}}$ states reach the root with $|L| < W_{\text{hi}} = 2^{k+2}$ deterministically in $\mathbb{Z}$ (zero bucket postselection).
- **Root filtering:** Retain states with $W_{\text{hi}}/4 \le |L| < W_{\text{hi}}$ (under the symmetric triangular law, mass $9/16 = 56.25\%$, yielding $\ge m_{\text{read}}$ samples with Chernoff failure $\ll 2^{-100}$).

### Lemma 4.1 (Pairwise $\alpha = 1/8$ Inductive Density-Transfer Bound)
Because every merge is strictly a **pairwise** sum/difference of two independent draws from interior buckets of width $W_r$:
1. **Boundary tail loss:** Under a symmetric triangular law on $(-W_r, W_r)$, dropping $|u| > W_r(1 - B_k^{-1/8})$ removes probability mass $\le B_k^{-2\alpha} = B_k^{-1/4}$. At $n_0 = 262144$ ($d_0 = 368$, $\log_2 B_0 = 713$), tail loss per level is $\le 2^{-178.25}$, and union over all $d_0$ levels is $\ll 2^{-169}$.
2. **Pointwise deviation recurrence:** If each retained interior bucket density $g_I$ satisfies $|g_I(x) - 1/W_r| \le \epsilon_{r-1}/W_r$, then the pairwise convolution $h_r$ satisfies $|h_r(u) - T_{W_r}(u)| \le (2\epsilon_{r-1} + \epsilon_{r-1}^2)/W_r \le 3\epsilon_{r-1}/W_r$. Restricting the exact triangular density $T_{W_r}(u) = \frac{1}{W_r}(1 - |u|/W_r)$ to any interior sub-bucket of width $W_{r+1} = W_r / B_k$ at distance $\ge W_r / B_k^{1/8}$ from $\pm W_r$ varies by at most $1 + B_k^{-7/8}$. Unrolling over $d_k \le d = \lfloor 0.72\sqrt{n} \rfloor$ levels yields:
   $$\log_2 \epsilon_d \le d \log_2 3 - \tfrac{7}{8} \log_2 B_k.$$
   At $n_0 = 262144$ ($d_0 = 368$, $\log_2 B_0 = 713$): $\log_2 \epsilon_{d_0} \le -40.61 \ll -20$.

## 5. Exact MSB-to-LSB Dyadic Peeling (Arbitrary $N$)

Initialize $\hat{s}_1 := N / 2$, so $|s - \hat{s}_1| \le N / 2$. For $k = 1, 3, 5, \dots, 2\lceil n/2 \rceil + 1$:
1. Run Section 4 to obtain $m_{\text{read}} = 60 n + 1024$ root pairs $(L_j, P_j)$ with $W_{\text{hi}}/4 \le |L_j| < W_{\text{hi}} = 2^{k+2}$.
2. Apply the known single-qubit phase shift $R_z(-2\pi L_j \hat{s}_k / N)$ to each $P_j$ (precision $2^{-(n+40)}$).
3. Flip independent uniform coins $\beta_j \in \{0, 1\}$ and measure $P_j$ in the $X$ basis ($\beta_j = 0$, $\cos$) or $Y$ basis ($\beta_j = 1$, $-\sin$) to obtain $y_j \in \{0, 1\}$ (distinguishing $s$ from $-s \bmod N$ whenever $2s \not\equiv 0 \pmod N$).
4. Evaluate the exact empirical score on the constant-size grid $g \in \{-G, \dots, G\}$ ($G = 64$, $129$ points) with $\delta s_g := (g / G)(N / 2^k)$:
   $$S_k(g) := \frac{1}{m_{\text{read}}} \sum_{j=1}^{m_{\text{read}}} S_{k,j}(g), \qquad S_{k,j}(g) := \begin{cases} (-1)^{y_j}\cos(2\pi L_j \delta s_g / N) & \text{if } \beta_j = 0, \\ -(-1)^{y_j}\sin(2\pi L_j \delta s_g / N) & \text{if } \beta_j = 1. \end{cases}$$
5. Set $\hat{s}_{k+2} := \hat{s}_k + \delta s_{g^*}$ for $g^* = \arg\max_g S_k(g)$.
Output $s_{\text{out}} := \operatorname{round}(\hat{s}) \bmod N$.

### Exact Analytic Fejér Separation & Azuma--Hoeffding Bound
For the triangular density $p(u) = 1 - |u|$ conditioned on $|u| \in [1/4, 1]$ (mass $9/16$) with Lemma 4.1 deviation $\epsilon_d \le 2^{-20}$:
- **Good grid point** ($|W_{\text{hi}}\Delta| \le 1/8$): $\mathbb{E}[S_k(g_{\text{good}})] \ge 0.4576 - 2^{-20} = 0.457599$.
- **Wrong grid point** ($|W_{\text{hi}}\Delta| \ge 1.0$, i.e., $|\delta s_g - (s - \hat{s}_k)| \ge N/2^{k+2}$): $\mathbb{E}[S_k(g)] \le 0.0691 + 2^{-20} = 0.069101$.
- **Midpoint threshold $\tau = 0.2633$:** exact margin $\delta = 0.194249$ ($\delta^2/2 = 0.01886$). With $m_{\text{read}} = 60n + 1024$, Azuma--Hoeffding gives per-point failure $\le \exp(-1.131 n - 19.3) \ll 2^{-n-27}$. Union-bounding over all $129(\lceil n/2 \rceil + 1)$ grid points gives total peeling failure $\ll 2^{-100}$.

Total failure probability across Sections 3, 4, and 5 is $\ll 2^{-90} < 2^{-7}$ (success $\ge 1 - 2^{-7}$ against every admissible provider at $\epsilon = 1$).

## 6. Joint Worst-Case Resource Accounting (Growth Index $1/2$)

With $d = \lfloor 0.72\sqrt{n} \rfloor$, the pool exponent satisfies:
$$d \log_2(3.1) + \frac{n}{d} \le \bigl(0.72\log_2(3.1) + \tfrac{1}{0.72}\bigr)\sqrt{n} = 2.5641\sqrt{n} < \tfrac{13}{5}\sqrt{n} = 2.60\sqrt{n}.$$
Hence $M_0 = O(n \cdot 2^{(13/5)\sqrt{n}})$. Across the dyadic peeling loop $k = 1, 3, \dots, n - 1$, step $k$ only requires depth $d_k \propto \sqrt{n - k}$, so the exact sum satisfies
$$\sum_{k=1,3,\dots,n-1} 2^{(13/5)\sqrt{n - k}} = O\bigl(\sqrt{n} \cdot 2^{(13/5)\sqrt{n}}\bigr)$$
(verified ratio / $\sqrt{n}$ at $n_0 = 262144$: `0.5543`). Multiplying by $w = 2400 n = O(n)$ and $O(n^2)$ QPE gates per copy gives:
- **Total charged sequential work $T(N, s)$:** $O(\sqrt{n}) \cdot M_0 \cdot O(w n^2) = O(n^{9/2} \cdot 2^{(13/5)\sqrt{n}})$ bit operations (growth index $1/2$).
- **Peak classical workspace $S_C(N, s)$:** $M_0 \cdot O(n) = O(n^2 \cdot 2^{(13/5)\sqrt{n}})$ bits (growth index $1/2$).
- **Peak quantum workspace $S_Q(N, s)$ (DFS Immediate-Pair Scheduling):** Execute the exact same binary tree **depth-first** using an event-driven open-bucket table: at each level $r \in \{1, \dots, d_k\}$, immediately pair any two states occupying mirror buckets $+I$ and $-I$ (so every bucket holds at most $1$ unpaired waiting qubit at any instant). Because there are at most $2 B_k$ buckets per level and $d_k \le d = \lfloor 0.72\sqrt{n} \rfloor$ levels, the peak number of simultaneously live qubits is:
  $$S_Q(N, s) \le d \cdot (2 B_k) \cdot (n + 1) + O(n) = O\bigl(n^{3/2} \cdot 2^{(7/5)\sqrt{n}}\bigr) \text{ qubits (growth index } 1/2\text{)},$$
  since $\log_2 B_k = \lceil n / d \rceil \le 1.3926\sqrt{n} < \tfrac{7}{5}\sqrt{n}$ (verified at $n_0 = 262{,}144$: `713 / sqrt(262144) = 1.3926 < 1.4000`). Note that DFS scheduling leaves the exact set of merges, `T`, `S_C`, `Q`, and correctness probability completely unchanged.
- **Total acquired raw copies $Q(N, s)$:** $O(\sqrt{n}) \cdot M_0 \cdot (w + 1) = O(n^{5/2} \cdot 2^{(13/5)\sqrt{n}})$ raw copies (growth index $1/2$).
- **Error tolerance:** $\epsilon(n) = 1$ (full adaptive spectral channel model).
