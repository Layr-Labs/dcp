# Kuperberg-ZFejer-Collimation-K64-MIX: Adaptive eps=1 Zero-QRAM Linear-Qubit Subexponential DCP Recovery ($T = O(n^{13/2} 2^{(11/5)\sqrt{n}})$, $S_C = O(n^{3/2} 2^{(11/10)\sqrt{n}})$, $S_Q = O(n)$, $Q = O(n^{11/2} 2^{(11/10)\sqrt{n}})$, $\epsilon = 1$)

## 1. Exact Problem Statement and Parameters

For every integer $N \ge 2$ and every secret $s \in \mathbb{Z}/N\mathbb{Z}$, let $n := \lceil \log_2 N \rceil$. Under the adaptive spectral channel model (`epsilon = 1`, exact statement in `submission.json`), every raw delivery is supported on $V_s = \operatorname{span}\{|\phi_k(s)\rangle \otimes |\chi_k\rangle\}$ with diagonal law satisfying $\left|\sum_k p_\tau(k) \omega^{jk}\right| \le \rho := 1 - 2^{-10}$ for all $j \not\equiv 0 \pmod N$.

Set the explicit parameters:
$$n_0 := 2^{20} = 1{,}048{,}576, \qquad \kappa := 64, \qquad K := 64, \qquad c := \tfrac{26}{25} = 1.04, \qquad \eta := \tfrac{3}{100} = 0.03,$$
$$w := 2400 n, \qquad m_{\text{read}} := 60 n + 1024, \qquad G := 64, \qquad p := \left(1 - \frac{1}{\kappa}\right)\left(1 - \frac{1}{K}\right) = \frac{3969}{4096} \approx 0.968994.$$
For $n \ge n_0$, define:
$$m_0 := \lceil c\sqrt{n} \rceil, \qquad M_0 := 2^{m_0}, \qquad B := \left\lfloor \frac{M_0}{\kappa K} \right\rfloor = 2^{m_0 - 12}, \qquad d := \left\lceil \frac{n}{m_0 - 13} \right\rceil.$$
At $n = n_0$ ($\sqrt{n_0} = 1024$): $m_0 = 1065$, $m_0 - 13 = 1052$, and $d = 997$.

## 2. Finite-Branch Cutoff ($n < n_0$)

For $2 \le N < 2^{n_0}$, run exact fixed-constant brute-force hypothesis testing over all $s \in \mathbb{Z}/N\mathbb{Z}$ using `MIX`-uniformized copies ($m_0' = 64 n_0$, $b_{\text{pe}0} = 2 n_0 + 50$, Solovay--Kitaev precision $\epsilon_{\text{SK}0} = 2^{-(2n_0+100)}$) and exact Fejér scoring at every candidate $s' \in \{0, \dots, N-1\}$. Because $n_0 = 2^{20}$ is a fixed universal constant, this finite branch uses $O(1)$ time, $O(1)$ classical space, $O(1)$ quantum space, and $O(1)$ raw copies, contributing failure probability $\le 2^{-100}$.

## 3. Exact Pointwise `MIX` Uniformization ($w = 2400 n$)

Each `MIX` leaf acquires $w + 1$ raw copies sequentially, extracting label $\hat{k}_u \in \{0, \dots, N-1\}$ via $b_{\text{pe}} = 2n + 50$-qubit QPE on $U_{-1}$ (DFS streaming Solovay--Kitaev precision $\epsilon_{\text{SK}} = 2^{-(2n+100)}$, per-copy error $\le 2^{-(n+20)}$). After all $w + 1$ deliveries complete, initialize $(K_{\text{acc}}, P_{\text{acc}}) \leftarrow (\hat{k}_0, P_0)$; for $u = 1, \dots, w$, flip independent uniform coin $c_u \in \{0, 1\}$: if $c_u = 0$, discard $P_u$; if $c_u = 1$, apply $\operatorname{CNOT}(P_{\text{acc}} \to P_u)$, measure $P_u$ in the $Z$ basis ($m_u \in \{0, 1\}$), and update $K_{\text{acc}} \leftarrow (K_{\text{acc}} + (-1)^{m_u}\hat{k}_u) \bmod N$.

Since every factor $\cos^2(\pi j \hat{k}_u/N) \in [0, 1]$ is non-negative, the tower property gives $|\mathbb{E}[\omega^{j K} \mid \text{history}_{<t}]| \le \rho^w$ for every $j \not\equiv 0 \pmod N$. By discrete Fourier inversion, the total variation distance between $K$ and $\operatorname{Unif}(\mathbb{Z}/N\mathbb{Z})$ is bounded pointwise by $\le N \rho^w \le 2^{n - 2400n / (1024 \ln 2)} \ll 2^{-2n}$ (in fact, at $w = 2400 n$, $\log_2(\rho^w) = -2400 n \cdot \log_2(1/(1-2^{-10})) \le -3.38 n$, so $N \rho^w \le 2^{-2.38 n}$). Moreover, the global QPE + Solovay--Kitaev error across all $Q = O(n^{11/2} 2^{(11/10)\sqrt{n}})$ copies is $\le Q \cdot 2^{-(n+20)} \ll 2^{-100}$ by subadditivity of trace distance.

## 4. $\mathbb{Z}$-Lifted Binary Collimation Sieve (Zero `mod N`, Zero `m_b^d`, Zero QRAM)

Every level $r \in \{0, \dots, d\}$ maintains a **single** collimated quantum state of **exact** support size $M_0 = 2^{m_0}$ (occupying exactly $m_0$ qubits), paired with a classically known sorted integer list $S_r = (L_0, \dots, L_{M_0 - 1})$ with $L_u \in [0, W_r)$ (all sums kept unreduced in $\mathbb{Z}$, zero `mod N`):
$$|\Psi_r\rangle = \frac{1}{\sqrt{M_0}} \sum_{u=0}^{M_0 - 1} e^{2\pi i s L_u / N} |u\rangle.$$

- **Level 0 (leaves):** Acquire $m_0$ independent `MIX`-uniformized qubits with labels $K_1, \dots, K_{m_0} \in [0, N)$. Their joint state is supported on all $2^{m_0} = M_0$ subset sums $L(b) = \sum_{j=1}^{m_0} b_j K_j \in [0, m_0 N)$ (sorted classically in $S_0$).
- **Binary merge $r - 1 \to r$ (strict fan-in `2`, eliminating any $m_b^d$ blow-up):** Given two independent level-$(r-1)$ states $(S^{(1)}, |\Psi^{(1)}\rangle)$ and $(S^{(2)}, |\Psi^{(2)}\rangle)$ with spans in $[0, W_{r-1})$:
  1. Set $\text{lo} := S^{(1)}_0 + S^{(2)}_0$, $\text{hi} := S^{(1)}_{M_0-1} + S^{(2)}_{M_0-1}$, and $W_r := \lceil (\text{hi} - \text{lo} + 1) / B \rceil \le \lceil 2 W_{r-1} / B \rceil$.
  2. Compute $Y = \lfloor (L_1(u) + L_2(v) - \text{lo}) / W_r \rfloor \in \{0, \dots, B - 1\}$ into an $O(n)$-qubit scratch register using two sequential classical-table scans ($O(M_0 n)$ gates, **zero QRAM**), measure $Y$, and uncompute the scratch register.
  3. Classically extract all pairs $S_Y = \{(u, v) : b_{\text{lo}} \le L_1(u) + L_2(v) < b_{\text{lo}} + W_r\}$ via a sorted two-pointer scan ($O(M_0 \log M_0 + |S_Y|)$ time).
  4. **Exact chunk-cap measurement:** If $|S_Y| < K M_0$, discard and mark the merge failed. If $|S_Y| \ge K M_0$, sort $S_Y$ by sum $L_1(u) + L_2(v)$, partition into $\lfloor |S_Y| / M_0 \rfloor$ contiguous blocks of size $M_0$ (plus remainder $< M_0$), measure which block (Born rule), and discard the remainder. If a full block of size $M_0$ is obtained, apply the sequential classical-table scan unitary $U_{\text{relabel}}: |u, v\rangle \mapsto |w\rangle \in \{0, \dots, M_0 - 1\}$ ($O(M_0 m_0)$ gates, $O(n)$ scratch qubits, zero QRAM) and shift $L'_w := L_1(u_w) + L_2(v_w) - b_{\text{lo}} \in [0, W_r)$.

### Lemma 4.1 (One-Line Zero-Assumption Pigeonhole Survival Bound)
Because the $M_0^2$ pairs $(u, v) \in S^{(1)} \times S^{(2)}$ are partitioned into at most $B = \lfloor M_0 / (\kappa K) \rfloor$ buckets:
$$\Pr\bigl(|S_Y| < K M_0\bigr) = \sum_{|S_Y| < K M_0} \frac{|S_Y|}{M_0^2} < \frac{B \cdot K M_0}{M_0^2} \le \frac{1}{\kappa}.$$
Conditioned on $|S_Y| \ge K M_0$, the remainder block has size $< M_0$, so landing in a full block of size $M_0$ occurs with probability $> 1 - 1/K$. Therefore every merge succeeds with exact, assumption-free probability:
$$p(\kappa, K) \ge \left(1 - \frac{1}{\kappa}\right)\left(1 - \frac{1}{K}\right) = \frac{3969}{4096} \approx 0.968994.$$
Every surviving state satisfies $|S_r| = M_0$ deterministically and shrinks width by at least $B / 2 = 2^{m_0 - 13}$ per level.

### Lemma 4.2 (Deterministic Chernoff Tree Budget — Zero Unbounded Retries)
Define $\delta_{\min} := \eta / (1 + \eta) = 3 / 103$. Set deterministic level quotas backwards from the root $r = d$ ($k_d := 1$):
$$T_d := \left\lceil \max\!\left(\frac{1000}{\ln(1/(1-p))},\; \frac{200}{\delta_{\min}^2}\right)\right\rceil, \qquad k_r := 2 T_{r+1}, \qquad T_r := \left\lceil \frac{(1 + \eta) k_r}{p} \right\rceil \quad (r = d-1, \dots, 1).$$
Execute the binary tree **depth-first**, keeping at most $1$ waiting state of $m_0$ qubits per level $r$. Each level runs at most $T_r$ independent merge attempts, returning early once $k_r$ states succeed and aborting cleanly if $T_r$ attempts are exhausted.

- At $r = d$: $\Pr(\operatorname{Bin}(T_d, p) < 1) = (1 - p)^{T_d} \le e^{-1000} \le 2^{-1442}$.
- At every $r \le d - 1$: $\mu_r = p T_r \ge (1 + \eta) k_r$ and $1 - k_r / \mu_r \ge \delta_{\min}$, so multiplicative Chernoff yields $\Pr(\operatorname{Bin}(T_r, p) < k_r) \le \exp(-\delta_{\min}^2 \mu_r / 2)$. Since $k_r$ grows exponentially as $r$ decreases, the tightest level is $r = d - 1$.
- At $n = n_0 = 2^{20}$ ($d = 997$, $T_d = 235{,}756$): worst-level failure is $\le 2^{-297.2}$ and the union bound over all $997$ levels is $\le 2^{-287.2}$.
- Total leaf count per target state satisfies:
  $$\log_2 k_0 = \log_2(2 T_1) \le \log_2(2 T_d) + (d - 1)\log_2\!\left(\frac{2(1+\eta)}{p}\right) + 1.$$
  At $n = n_0$: $\log_2 k_0 / \sqrt{n_0} \le 1.0777 < \frac{11}{10} = 1.10$, and $(\log_2 k_0 + m_0)/\sqrt{n_0} \le 2.1178 < \frac{11}{5} = 2.20$.

### Lemma 4.3 (4-Term Collision Bound & $O(\log n)$-Step Shrinking-$M_j$ Tail)
For two independent surviving states $S^{(1)}, S^{(2)}$ of size $M_0$ in $[0, W_r)$, all bucket-offset shifts cancel identically in $L_2(v') - L_2(v)$. Conditioning on $S^{(1)}$ and on all leaf labels in $S^{(2)}$ except one index $j^*$ with nonzero coefficient $\varepsilon_{j^*} \in \{-1, +1\}$, at most one value of $K_{j^*} \in [0, N)$ satisfies $L_2(v') - L_2(v) = L_1(u) - L_1(u')$. Under `MIX` uniformization (pointwise error $\le 2^{-2.38 n}$), conditioning on the bucket event (mass $\approx W_r / N$) scales the hit probability to $\le 1/W_r$ (up to $2^{-n}$). Union over $\le M_0^4$ quadruples gives:
$$\Pr\bigl(S^{(1)} + S^{(2)} \text{ has any 4-term collision}\bigr) \le \frac{M_0^4}{W_r}.$$
Thus every state remains collision-free whenever $W_r \ge M_0^5 \approx 2^{5c\sqrt{n}}$.

Once $W_r \le W_0^{\text{tail}} \le 2^{5c\sqrt{n}}$, switch to geometrically shrinking register sizes:
$$m_j := \left\lfloor \tfrac{1}{5} \log_2 W_j \right\rfloor, \qquad M_j := 2^{m_j}, \qquad B_j := \max\!\left(2, \lfloor M_j / (\kappa K) \rfloor\right).$$
Each step maintains collision probability $\le W_j^{-1/5}$ while shrinking $\log_2 W_{j+1} \approx \frac{4}{5} \log_2 W_j + 13$. At $n_0 = 2^{20}$ (`log2 W_0 = 5427.2`), $t \le 30 = O(\log n)$ steps reach constant-width readout scale ($\log_2 W_t \le 64$), contributing only polynomial multiplicative fan-in $\le (2(1+\eta)/p)^t \le n^{1.72} \le n^2$ and tail quantum space $O(\sum_j m_j) = O(\sqrt{n}) \ll O(n)$.

## 5. Exact MSB-to-LSB Dyadic Peeling & Fejér Readout (Arbitrary $N$)

Using the collimated states produced at scale $W_{\text{target}}$ (with $W_t \le 64$ for the MSB down to $N/2$ for the LSB), recover $s$ sequentially via MSB-to-LSB dyadic peeling across at most $n$ bits. At each peeling step $k$:
- Acquire $m_{\text{read}} = 60 n + 1024$ independent collimated readout pairs $(L_i, P_i)$ with $|L_i| \in [W_k / 4, W_k)$.
- Score candidate bit hypotheses via exact Fejér summation over the $G = 64$ grid points; the midpoint margin $\delta = 0.194249$ ($\delta^2 / 2 = 0.01886$) gives Azuma--Hoeffding per-step failure $\le 2^{-100}$ across all $n$ bits (union over all $n$ steps $\ll 2^{-50}$).
- Combining QPE/SK error ($\ll 2^{-100}$), Chernoff tree failure ($\le 2^{-287}$), 4-term collision failure ($\ll 2^{-50}$), and Fejér readout failure ($\ll 2^{-50}$), overall success probability is $\ge 1 - 2^{-7}$ uniformly for every $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$.

## 6. Joint Worst-Case Resource Accounting

- **Peak quantum workspace $S_Q(N, s)$:** Under DFS immediate-pair execution, each of the $d$ main levels holds at most $1$ waiting state of $m_0$ qubits, the tail holds $O(\sqrt{n})$ qubits, and the sequential-scan relabel/arithmetic scratch uses $O(n)$ qubits:
  $$S_Q(N, s) \le d \cdot m_0 + O(\sqrt{n}) + O(n) \le 1.013\, n + O(n) = \mathbf{O(n)} \text{ qubits (growth index } \mathbf{0}\text{)}.$$
- **Peak classical workspace $S_C(N, s)$:** At most $d$ open DFS waiting tables, each storing $M_0$ integers of $O(n)$ bits:
  $$S_C(N, s) \le d \cdot M_0 \cdot O(n) = O\bigl(n^{3/2} \cdot 2^{(11/10)\sqrt{n}}\bigr) \text{ bits (growth index } 1/2\text{)}.$$
- **Total acquired raw copies $Q(N, s)$:** At most $O(n)$ peeling steps $\times$ $m_{\text{read}} = O(n)$ reads $\times$ $O(n^2)$ tail fan-in $\times$ $k_0 = O(2^{1.0777\sqrt{n}})$ leaves $\times$ $m_0 = O(\sqrt{n})$ qubits per leaf $\times$ $(w + 1) = O(n)$ raw copies per `MIX` leaf:
  $$Q(N, s) = O\bigl(n^{11/2} \cdot 2^{(11/10)\sqrt{n}}\bigr) \text{ raw copies (growth index } 1/2\text{)}.$$
- **Total charged sequential work $T(N, s)$:** Each merge executes sequential classical-table scans and two-pointer extraction in $O(M_0 n)$ gates, multiplied by the exact same $O(n)$ peeling steps $\times$ $O(n)$ reads $\times$ $O(n^2)$ tail fan-in $\times$ $k_0$ tree nodes (plus $O(w n^2)$ per `MIX` leaf):
  $$T(N, s) = O\bigl(n^{13/2} \cdot 2^{(11/5)\sqrt{n}}\bigr) \text{ bit operations (growth index } 1/2\text{)}.$$
- **Error tolerance:** $\epsilon(n) = 1$ under the adaptive spectral channel model on every branch.
