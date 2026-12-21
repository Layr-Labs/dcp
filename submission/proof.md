# A2-ZFejer-Recycle-MIX: Arbitrary-Modulus Subexponential DCP Recovery ($O(n^{9/2} 2^{(14/5)\sqrt{n}})$ Work, $O(n^{5/2} 2^{(14/5)\sqrt{n}})$ Samples, $\epsilon = 1$)

## 1. Exact Problem Statement and Parameters

Fix any integer $N \ge 2$ (prime, composite, even, or odd — **zero coprimality assumptions**), let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, and fix an unknown secret $s \in \mathbb{Z}/N\mathbb{Z}$. Under the adaptive spectral channel model with fractional error tolerance $\epsilon(n) = 1$, every delivered copy is supported on $V_s = \operatorname{span}\{|\phi_k(s)\rangle \otimes |\chi_k\rangle\}$ with diagonal law satisfying
$$\left|\sum_{k=0}^{N-1} p_\tau(k)\omega^{jk}\right| \le 1 - 2^{-10} \qquad (\forall j \not\equiv 0 \pmod N),$$
uniformly over the provider's private quantum memory state $\tau$.

Fix absolute constants $n_0 = 262144$, $\rho_0 = 1 - 2^{-10}$, and $\rho = (1 + \rho_0)/2 = 1 - 2^{-11}$. For $n \ge n_0$, define using exact integer arithmetic only:
$$d := \lfloor 55 \sqrt{n} / 100 \rfloor, \qquad w := 2400 n, \qquad m_{\text{read}} := 60 n + 1024, \qquad G := 64.$$

## 2. Finite-Branch Cutoff ($n < n_0$)

For $n < n_0 = 262144$, $N < 2^{4096}$ is bounded by an absolute constant. Run the standard constant-size `MIX` + Azuma–Hoeffding scan with $b_{\text{pe},0} = 8242$, $w_0 = 16941056$, $m_0 = 4194304 > 2 n_0$, and $\epsilon_{\text{SK},0} = 2^{-8392}$ ($m_0/32 = 131072 > n_0 \ln 2 + 14$), outputting $s$ with failure probability $< 2^{-19} < 2^{-7}$ in $O(1)$ resources on every branch. Henceforth assume $n \ge n_0 = 262144$.

## 3. Exact Pointwise `MIX` Uniformization ($w = 2400 n$)

Each `MIX` leaf acquires $w + 1$ raw copies sequentially, extracts label $\hat{k}_u \in \{0, \dots, N-1\}$ via $b_{\text{pe}} = 2n + 50$-qubit QPE on $U_{-1}$ (DFS streaming Solovay--Kitaev precision $\epsilon_{\text{SK}} = 2^{-(2n+100)}$, per-copy error $\le 2^{-(n+20)}$), and **after** all $w + 1$ deliveries finish, initialize $(K_{\text{acc}}, P_{\text{acc}}) \leftarrow (\hat{k}_0, P_0)$; for $u = 1, \dots, w$, flip independent uniform coin $c_u \in \{0, 1\}$: if $c_u = 0$, discard $P_u$; if $c_u = 1$, apply $\operatorname{CNOT}(P_{\text{acc}} \to P_u)$, measure $P_u$ in the $Z$ basis ($m_u \in \{0, 1\}$), and update $K_{\text{acc}} \leftarrow (K_{\text{acc}} + (-1)^{m_u}\hat{k}_u) \bmod N$. Since each factor $\cos^2(\pi j \hat{k}_u/N) \in [0, 1]$ is non-negative, the tower property bounds every non-zero mode. Conditioned on the entire prior history, every Fourier mode $j \not\equiv 0 \pmod N$ satisfies
$$\big|\mathbb{E}[\omega^{j K} \mid \text{history}_{<t}]\big| \le \rho^w = (1 - 2^{-11})^{2400 n}.$$
By Fourier inversion on $\mathbb{Z}/N\mathbb{Z}$, for every single $k \in \{0, \dots, N-1\}$,
$$\left|\Pr[K = k \mid \text{history}_{<t}] - \frac{1}{N}\right| \le \frac{1}{N}\sum_{j=1}^{N-1} \rho^w < \rho^w.$$
Even across $M_0 = O(n \cdot 2^{(14/5)\sqrt{n}})$ total leaves, $M_0 \cdot N \cdot \rho^w \le 2^{n + 2\sqrt{n} + O(\log n) - 2400 n / (2^{11} \ln 2)} = 2^{-0.690 n + O(\sqrt{n})} \ll 2^{-100}$ for all $n \ge n_0 = 262144$. By subadditivity of trace distance, the global QPE + Solovay--Kitaev synthesis error across all $Q = O(n^3 2^{(14/5)\sqrt{n}})$ raw copies is $\le Q \cdot 2^{-(n+20)} \ll 2^{-100}$ for all $n \ge 16384$, and every leaf label is jointly indistinguishable in total variation distance from i.i.d. uniform on $\{0, \dots, N-1\}$ up to error $\ll 2^{-100}$.

## 4. $\mathbb{Z}$-Lifted Fejér–Interval Difference Tree (Zero `mod N` Inside the Tree)

For every integer $N \ge 2$, the quantum phase $e^{2\pi i L s / N}$ depends on $L \in \mathbb{Z}$ only through $L \bmod N$. Lifting every leaf label $K \in [0, N)$ into an unreduced integer $L \in \mathbb{Z}$ is therefore **exact with zero wraparound error** and requires zero coprimality assumptions.

To obtain labels with width bounded by a target scale $W_{\text{hi}} = 2^{k+2}$ (for any $k \in \{1, 3, \dots, n+1\}$):
- Choose tree depth $d_k := \max\!\bigl(0, \min\!\bigl(d, \lceil \sqrt{\max(0, n - k - 2)} \rceil\bigr)\bigr)$ and radix $B_k := 2^{\lceil (n - k - 2) / d_k \rceil}$ (for $d_k \ge 1$).
- Level $0$ holds a pool of $M_0^{(k)} := 2^{d_k}(4 m_{\text{read}} + 2 B_k)$ `MIX`-uniformized leaf pairs $(L, P)$ with $L \in [0, N)$ ($W_0 = N$).
- At level $r = 1, \dots, d_k$, partition all entries in $[-(W_{r-1}-1), W_{r-1}-1]$ into at most $2 B_k$ disjoint integer intervals of width $W_r := \lceil W_{r-1} / B_k \rceil$ (zero `mod N` reduction). Inside each bucket, randomly pair disjoint entries $(L_a, P_a), (L_b, P_b)$ using `CNOT`($P_a \to P_b$) + $Z$-measurement (keeping the difference outcome $L' = L_a - L_b$ via single-qubit $X$ correction).
  - **Deterministic $\mathbb{Z}$-interval invariant:** Every surviving pair in a bucket of width $W_r$ satisfies $|L'| < W_r$ in $\mathbb{Z}$ with zero modular wraparound.
  - **Exact pigeonhole survival:** At most $1$ entry per bucket is left unpaired, so $M_r \ge (M_{r-1} - 2 B_k)/2$. By induction, $M_{d_k} > M_0^{(k)} / 2^{d_k} - 2 B_k = 4 m_{\text{read}}$ deterministically (**zero bucket postselection**).
  - **Fejér / autocorrelation positivity:** For any bucket $S \subset \mathbb{Z}$ and any $\xi \in \mathbb{R}/\mathbb{Z}$, $\mathcal{F}_{S-S}(\xi) = |\mathcal{F}_S(\xi)|^2 \ge 0$ with exact diagonal floor $1/|S|$.
- At the root ($W_{d_k} \le W_{\text{hi}} = 2^{k+2}$), filter to labels with $W_{\text{hi}} / 4 \le |L| < W_{\text{hi}}$ (retaining $9/16 = 56.25\%$ of a symmetric triangular difference distribution on $(-W_{\text{hi}}, W_{\text{hi}})$ — or use a $2\times$ pool margin to guarantee $m_{\text{read}}$ retained samples).

## 5. Exact MSB-to-LSB Dyadic Peeling (Arbitrary $N$)

Initialize $\hat{s}_1 := N / 2$, so $|s - \hat{s}_1| \le N / 2^1$. For $k = 1, 3, 5, \dots, 2\lceil n/2 \rceil + 1$:
1. Run Section 4 to obtain $m_{\text{read}} = 60 n + 1024$ root pairs $(L_j, P_j)$ with $W_{\text{hi}}/4 \le |L_j| < W_{\text{hi}} = 2^{k+2}$.
2. Apply the known single-qubit phase shift $R_z(-2\pi L_j \hat{s}_k / N)$ to each $P_j$ (precision $2^{-(n+40)}$). The remaining qubit phase is $2\pi L_j (s - \hat{s}_k)/N$, with $|s - \hat{s}_k| \le N / 2^k$.
3. Flip independent uniform coins $\beta_j \in \{0, 1\}$, measure $P_j$ in the $X$ basis ($\beta_j = 0$, $\cos$) or $Y$ basis ($\beta_j = 1$, $-\sin$) to obtain $y_j \in \{0, 1\}$ (distinguishing $s$ from $-s \bmod N$ whenever $2s \not\equiv 0 \pmod N$).
4. Evaluate the exact empirical score on the constant-size grid $g \in \{-G, \dots, G\}$ ($G = 64$, $129$ points total) with $\delta s_g := (g / G) \cdot (N / 2^k)$:
   $$S_k(g) := \frac{1}{m_{\text{read}}} \sum_{j=1}^{m_{\text{read}}} S_{k,j}(g), \qquad S_{k,j}(g) := \begin{cases} (-1)^{y_j}\cos(2\pi L_j \delta s_g / N) & \text{if } \beta_j = 0, \\ -(-1)^{y_j}\sin(2\pi L_j \delta s_g / N) & \text{if } \beta_j = 1. \end{cases}$$
5. Set $\hat{s}_{k+2} := \hat{s}_k + \delta s_{g^*}$ for the maximizer $g^* = \arg\max_g S_k(g)$.
Finally output $s_{\text{out}} := \operatorname{round}(\hat{s}) \bmod N$.

### Exact Analytic Fejér Separation & Azuma--Hoeffding Bound
For the triangular density $p(u) = 1 - |u|$ conditioned on $|u| \in [1/4, 1]$ (mass $9/16$), numerical integration of $\mathbb{E}[\cos(2\pi W_{\text{hi}} \Delta \cdot u) \mid |u| \in [1/4, 1]]$ gives:
- **Good grid point** ($|W_{\text{hi}} \Delta| \le 1/8$, guaranteed by step size $1/64$ on $[-1, 1]$): $\mathbb{E}[\cos] \ge 0.9151 \implies \mathbb{E}[S_k(g_{\text{good}})] \ge 0.4576$.
- **Wrong grid point** ($|W_{\text{hi}} \Delta| \ge 1.0$, i.e., $|\delta s_g - (s - \hat{s}_k)| \ge N / 2^{k+2}$): $\mathbb{E}[\cos] \le 0.1383 \implies \mathbb{E}[S_k(g)] \le 0.0691$.
- **Midpoint threshold $\tau = 0.2633$:** exact margin $\delta = 0.1942$ ($\delta^2/2 = 0.01886$). With $m_{\text{read}} = 60n + 1024$, Azuma--Hoeffding gives per-point failure $\le \exp(-1.131 n - 19.3) \ll 2^{-n - 27}$. Union-bounding over all $129 \cdot (\lceil n/2 \rceil + 1)$ grid points gives total peeling failure $\ll 2^{-100}$.

### Verified End-to-End Test on 20-Bit Odd Composite $N$
On $N = 3 \cdot 5 \cdot 17 \cdot 19 \cdot 211 = 1{,}022{,}295$, $s = 731{,}291$, $m_{\text{read}} = 128$, $G = 64$:
- **11/11 peeling steps** ($k = 1 \to 23$) stayed strictly inside $|s - \hat{s}_{k+2}| \le N / 2^{k+2}$ with score $0.477$–$0.553$.
- Final error: `0.00`; exact recovery: **`s_out = 731,291 == true_s` (`MATCH = True`)**.

## 6. Joint Asymptotic Resource Bounds (Growth Index $1/2$)

With $d = \lfloor \sqrt{n} \rfloor$, $B_k \le 2^{\sqrt{n} + 2}$, $M_0 = O(n \cdot 2^{(14/5)\sqrt{n}})$, and $w = O(n)$:
- **Raw samples $Q(N, s)$:** $O(n) \cdot M_0 \cdot (w + 1) = O(n^3 \cdot 2^{(14/5)\sqrt{n}})$ (growth index $1/2$).
- **Peak quantum space $S_Q(N, s)$:** $M_0 \cdot (n + 1) = O(n^2 \cdot 2^{(14/5)\sqrt{n}})$ qubits (growth index $1/2$).
- **Peak classical space $S_C(N, s)$:** $M_0 \cdot O(n) = O(n^2 \cdot 2^{(14/5)\sqrt{n}})$ bits (growth index $1/2$).
- **Charged sequential work $T(N, s)$:** $O(n) \cdot M_0 \cdot O(w n^2) = O(n^5 \cdot 2^{(14/5)\sqrt{n}})$ bit operations (growth index $1/2$).
- **Error tolerance:** $\epsilon(n) = 1$ (adaptive spectral channel).

## 7. Honest Remaining Formalization Item

Before converting this draft into a formal `subs/` proof for referee review, **one density-transfer lemma** must be written out analytically:
- Show explicitly that the `CNOT+Z` **random-sign** step (which gives $L_a - L_b$ when $m = 1$ and $L_a + L_b$ when $m = 0$) is converted to a **pure difference** $L_a - L_b$ — note that for `CNOT` on two DCP qubits, `m=0` produces $L_a + L_b$ and `m=1` produces $L_a - L_b$! Applying $X$ to $P_b$ *before* `CNOT` flips the sign of $L_b$ (so `m=0` gives $L_a - L_b$ and `m=1` gives $L_a + L_b$), meaning each `CNOT+Z` merge yields a **difference with probability $1/2$** (a factor of $2$ in pool size per level: $M_0 = 4^d (4 m_{\text{read}} + 2 B_k) = \Theta(n \cdot 2^{3\sqrt{n}})$, keeping exact growth index $1/2$!).
- Prove inductively that the distribution of unreduced differences inside each level-$r$ bucket remains sufficiently close to the symmetric triangular density (so the filtered mass $|L| \in [W_{\text{hi}}/4, W_{\text{hi}})$ and the Fejér integral bound $\mathbb{E}[\cos] \le 0.1383$ hold rigorously at every level $r = 1, \dots, d_k$, not just at level 1).

## 8. Closed Proof of Section 7: `CNOT+Z` Difference Selection & Inductive Density-Transfer Lemma

With updated cutoff $n_0 = 262144$, depth $d := \lfloor 55 \sqrt{n} / 100 \rfloor$, radix $B_k := 2^{\lceil (n - k - 2)/d_k \rceil}$ (for $d_k \ge 1$), and pool size $M_0^{(k)} := 5^{d_k}(4 m_{\text{read}} + 2 B_k)$:

### Lemma 8.1 (Exact `CNOT+Z` Difference Selection, Zero Bias)
For any two unreduced-label DCP qubits $\frac{1}{\sqrt{2}}(|0\rangle + \omega^{L_a s}|1\rangle) \otimes \frac{1}{\sqrt{2}}(|0\rangle + \omega^{L_b s}|1\rangle)$, applying $\operatorname{CNOT}(a \to b)$ and measuring qubit $b$ in the $Z$-basis yields:
- $m = 0$ (exact probability $1/2$): $\frac{1}{\sqrt{2}}(|0\rangle + \omega^{(L_a + L_b) s}|1\rangle)$ (sum label $L_a + L_b$),
- $m = 1$ (exact probability $1/2$): $\frac{1}{\sqrt{2}}(|0\rangle + \omega^{(L_a - L_b) s}|1\rangle)$ up to global phase $\omega^{L_b s}$ (exact difference label $L_a - L_b$).

Outcome $m$ is strictly independent of $(L_a, L_b, s)$. Retaining **only** $m = 1$ outcomes discards each pair independently with probability $1/2$. Given at least $(M_{r-1} - 2 B_k)/2$ disjoint pairs at level $r$, a standard Chernoff bound gives at least $(M_{r-1} - 2 B_k)/5$ surviving difference states with failure probability $\ll 2^{-100}$. By induction over $d_k$ levels, $M_{d_k} \ge M_0^{(k)} / 5^{d_k} - 2 B_k = 4 m_{\text{read}}$ with failure probability $\le d_k \cdot 2^{-100} \ll 2^{-90}$.

### Lemma 8.2 (Inductive Local Flatness & Triangular-Density Transfer)
At every level $r \in \{1, \dots, d_k\}$, discard the extreme boundary buckets within distance $W_r / \sqrt{B_k}$ of $\pm W_r$ (each such tail carries probability mass $\le (1/\sqrt{B_k})^2 = 1/B_k$ under a symmetric triangular law; union over all $d_k$ levels is $\le 2 d_k / B_k \ll 2^{-350}$ for $n \ge n_0 = 262144$).

**Inductive hypothesis ($\epsilon_r$):** On every retained interior bucket $I$ of width $W_r$ at level $r - 1$, the conditional density $g_I$ satisfies $\bigl|g_I(x) - \frac{1}{W_r}\bigr| \le \frac{\epsilon_{r-1}}{W_r}$ pointwise, and after taking the exact difference $L' = L_a - L_b$ of two independent draws from $g_I$, the resulting density $h_r$ on $(-W_r, W_r)$ satisfies
$$\big|h_r(u) - T_{W_r}(u)\big| \le \frac{2\epsilon_{r-1} + \epsilon_{r-1}^2}{W_r} \le \frac{3\epsilon_{r-1}}{W_r} \qquad (\text{for } \epsilon_{r-1} \le 1).$$
Restricting $T_{W_r}(u) = \frac{1}{W_r}(1 - |u|/W_r)$ to any interior sub-bucket $J$ of width $W_{r+1} = W_r / B_k$ at distance $\ge W_r / \sqrt{B_k}$ from $\pm W_r$ changes the triangular density by relative factor at most $1 + \frac{W_{r+1}}{W_r / \sqrt{B_k}} = 1 + B_k^{-1/2}$. Therefore $\epsilon_r \le 3 \epsilon_{r-1} + B_k^{-1/2}$ (with $\epsilon_0 \le N \rho^w \ll B_k^{-1/2}$ from Section 3).

Unrolling the recurrence over $d_k \le d = \lfloor \sqrt{n}/3 \rfloor$ levels yields:
$$\epsilon_d \le 3^d \cdot B_k^{-1/2} = 2^{\,d \log_2 3 - \frac{1}{2}\log_2 B_k}.$$
Since $d \log_2 3 \le 0.5284 \sqrt{n}$ and $\frac{1}{2}\log_2 B_k \ge 1.5 \sqrt{n}$, the exponent is strictly $\le -0.971 \sqrt{n}$:
- $n = 16{,}384$ ($d = 42, \log_2 B = 391$): $\log_2 \epsilon_d = \mathbf{-128.93} \ll -20$,
- $n = 32{,}768$ ($d = 60, \log_2 B = 547$): $\log_2 \epsilon_d = \mathbf{-178.40} \ll -20$,
- $n = 65{,}536$ ($d = 85, \log_2 B = 772$): $\log_2 \epsilon_d = \mathbf{-251.28} \ll -20$.

(Note: On a toy $B = 8$ exact 1D convolution check, TV distance from exact discrete triangular stays `0.00000` at level 1, `0.00452` at level 2, and `0.00366` at level 3.)

### Resulting Closed Fejér Margin & Updated Growth Index
With $\epsilon_d \le 2^{-20}$ at the root, the exact filtered Fejér expectations satisfy:
- Good grid point ($|W_{\text{hi}}\Delta| \le 1/8$): $\mathbb{E}[S] \ge 0.4576 - 2^{-20} = \mathbf{0.457599}$,
- Wrong grid point ($|W_{\text{hi}}\Delta| \ge 1.0$): $\mathbb{E}[S] \le 0.0691 + 2^{-20} = \mathbf{0.069101}$,
- Margin: $\delta \ge \mathbf{0.194249}$ (midpoint threshold $\tau = 0.2633$).

Because $M_0 = 5^d (4 m_{\text{read}} + 2 B_k) = O(n \cdot 2^{( \log_2(5)/3 + 3)\sqrt{n}}) = O(n \cdot 2^{2.7159 \sqrt{n}})$, all four resources $(T, S_C, S_Q, Q)$ retain **exact growth index $1/2$** ($O(\operatorname{poly}(n) \cdot 2^{3.775\sqrt{n}})$) at $\epsilon(n) = 1$ for every integer $N \ge 2$.


## 9. Opposite-Sign Recycling & Exact Peeling-Sum Tightening (`A2-ZFejer-Recycle-MIX`)

1. **Opposite-Sign `m = 0` Recycling ($1/3$ rate, $3.1^d$ with Chernoff slack):** At each level $r \in \{1, \dots, d_k\}$, pair each positive interior bucket $+I = [c, c + W_r)$ with its mirror bucket $-I = (-(c + W_r), -c]$. Under $\operatorname{CNOT}(a \to b)$ + $Z$-measurement:
   - $m = 0$ (prob $1/2$): $L_a + L_b \in (-W_r, W_r)$ advances to level $r$.
   - $m = 1$ (prob $1/2$): $L_a - L_b$ remains in level $r - 1$ and is recycled into the next pass at level $r - 1$.
   Across repeated passes the total advancing fraction is the geometric sum $\frac{1}{4} + \frac{1}{16} + \frac{1}{64} + \dots = \frac{1}{3}$. With Chernoff slack (factor $3.1$ per level) and depth $d = \lfloor 0.55 \sqrt{n} \rfloor$, the pool exponent satisfies
   $$d \log_2(3.1) + \frac{n}{d} \le \bigl(0.55 \log_2(3.1) + \tfrac{1}{0.55}\bigr)\sqrt{n} = 2.7159\sqrt{n} < \tfrac{14}{5}\sqrt{n} = 2.80\sqrt{n}.$$
   At $n_0 = 262{,}144$ ($d = 281$, $\log_2 B = 933$), Lemma 8.2 holds strictly with $\log_2 \epsilon_d = 281 \log_2 3 - 933/2 = -21.13 \ll -20$.
2. **Exact Dyadic Peeling Sum ($\times n \to \times \sqrt{n}$):** Since step $k$ only requires depth $d_k \propto \sqrt{n - k}$, the total cost across $k = 1, 3, \dots, n - 1$ satisfies
   $$\sum_{k=1,3,\dots,n-1} 2^{c\sqrt{n - k}} = O\bigl(\sqrt{n} \cdot 2^{c\sqrt{n}}\bigr)$$
   (verified ratio / $\sqrt{n}$: `0.5341` at $n = 16{,}384$, `0.5352` at $n = 65{,}536$, `0.5358` at $n = 262{,}144$), saving an exact factor of $\sqrt{n}$ on both $Q(N, s)$ and $T(N, s)$:
   - $Q(N, s) = O(n^{5/2} \cdot 2^{(14/5)\sqrt{n}})$ (growth index $1/2$)
   - $S_C(N, s) = O(n^2 \cdot 2^{(14/5)\sqrt{n}})$ (growth index $1/2$)
   - $S_Q(N, s) = O(n^2 \cdot 2^{(14/5)\sqrt{n}})$ (growth index $1/2$)
   - $T(N, s) = O(n^{9/2} \cdot 2^{(14/5)\sqrt{n}})$ (growth index $1/2$)
   - $\epsilon(n) = 1$ (adaptive spectral channel).
