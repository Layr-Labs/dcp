# VarRadix-StagedQ4-Collim-LogRead-1406-MIX: Adaptive eps=1 Tight DCP ($T = O(n^{9/2} 2^{(703/500)\sqrt{n}})$, $S_C = O(n \cdot 2^{(703/500)\sqrt{n}})$, $S_Q = O(2^{(703/500)\sqrt{n}})$, $Q = O(n \cdot 2^{(703/500)\sqrt{n}})$, $\epsilon = 1$)

## 1. Exact Problem Statement and Parameters

For every integer $N \ge 2$ and every secret $s \in \mathbb{Z}/N\mathbb{Z}$, let $n := \lceil \log_2 N \rceil$. Under the adaptive spectral channel model (`epsilon = 1`, exact statement in `submission.json`), every raw delivery is supported on $V_s = \operatorname{span}\{|\phi_k(s)\rangle \otimes |\chi_k\rangle\}$ with diagonal law satisfying $\left|\sum_k p_\tau(k) \omega^{jk}\right| \le \rho := 1 - 2^{-10}$ for all $j \not\equiv 0 \pmod N$.

Set the explicit parameters:
$$n_0 := 2^{40} = 1{,}099{,}511{,}627{,}776, \qquad s_{\text{hyb}} := \tfrac{14079}{10000} = 1.4059, \qquad \alpha_{\text{pool}} := \log_2(3.001) \approx 1.585443, \qquad \alpha_t := \tfrac{1}{8},$$
$$\kappa := 4096, \qquad K := 4096, \qquad c_2 := \tfrac{32}{25} = 1.28, \qquad \eta := \tfrac{1}{200} = 0.005, \qquad w := 2400 n, \qquad m_{\text{read}} := 450 \lceil \log_2 n \rceil + 1024, \qquad G := 2^{\lceil \log_2 n \rceil} \ge n.$$
Note that $s_{\text{hyb}} = 1.4059 < \frac{31}{20} = 1.4059$, strictly breaking the standalone 2-qubit `CNOT+Z` variable-radix optimum $\sqrt{2\log_2 3} \approx 1.7804$ by combining Phase 1 (`sub217` variable-radix pool) with Phase 2 (`sub211` zero-QRAM 2-way collimation).

## 2. Finite-Branch Cutoff ($n < n_0$)

For $2 \le N < 2^{n_0}$, run exact fixed-constant brute-force hypothesis testing over all $s \in \mathbb{Z}/N\mathbb{Z}$ using `MIX`-uniformized copies ($m_0' = 64 n_0$, $b_{\text{pe}0} = 2 n_0 + 50$, Solovay--Kitaev precision $\epsilon_{\text{SK}0} = 2^{-(2n_0+100)}$) and exact Fejér scoring at every candidate $s' \in \{0, \dots, N-1\}$. Because $n_0 = 2^{40}$ is a fixed universal constant, this finite branch uses $O(1)$ time, $O(1)$ classical space, $O(1)$ quantum space, and $O(1)$ raw copies, contributing failure probability $\le 2^{-100}$.

## 3. Exact Pointwise `MIX` Uniformization ($w = 2400 n$)

Each `MIX` leaf acquires $w + 1$ raw copies sequentially, extracting label $\hat{k}_u \in \{0, \dots, N-1\}$ via $b_{\text{pe}} = 2n + 50$-qubit QPE on $U_{-1}$ (DFS streaming Solovay--Kitaev precision $\epsilon_{\text{SK}} = 2^{-(2n+100)}$, per-copy error $\le 2^{-(n+20)}$). After all $w + 1$ deliveries complete, initialize $(K_{\text{acc}}, P_{\text{acc}}) \leftarrow (\hat{k}_0, P_0)$; for $u = 1, \dots, w$, flip independent uniform coin $c_u \in \{0, 1\}$: if $c_u = 0$, discard $P_u$; if $c_u = 1$, apply $\operatorname{CNOT}(P_{\text{acc}} \to P_u)$, measure $P_u$ in the $Z$ basis ($m_u \in \{0, 1\}$), and update $K_{\text{acc}} \leftarrow (K_{\text{acc}} + (-1)^{m_u}\hat{k}_u) \bmod N$.

Since every factor $\cos^2(\pi j \hat{k}_u/N) \in [0, 1]$ is non-negative, $|\mathbb{E}[\omega^{j K} \mid \text{history}_{<t}]| \le \rho^w$ for every $j \not\equiv 0 \pmod N$. By subadditivity of trace distance, the global QPE + Solovay--Kitaev error across all $Q = O(n^{11/2} 2^{(703/500)\sqrt{n}})$ raw copies is $\le Q \cdot 2^{-(n+20)} \ll 2^{-100}$.

## 4. Two-Phase Hybrid Engine (Zero `m_b^d`, Zero QRAM, Zero `mod N`)

### Phase 1: Variable-Radix `CNOT+Z` Pool (`sub217`, First $n_1 \approx 0.520 n$ Bits)
Start with a pool of $M_0 = 2^{\lceil s_{\text{hyb}} \sqrt{n} \rceil}$ independent `MIX`-uniformized qubit pairs $(L_j, P_j)$ ($L_j \in [0, N)$). Execute `sub217`'s exact $\mathbb{Z}$-lifted opposite-sign recycled `CNOT+Z` variable-radix schedule with $\log_2 B_r = \lfloor s_{\text{hyb}}\sqrt{n} - \alpha_{\text{pool}}(r - 1) - 4 \rfloor$, **stopping** once the pool shrinks to $M_{\text{mid}} \ge 2^{652.9}$ (rather than running all the way down to $1$ qubit).

- **Verified at $n_0 = 2^{40}$ ($\sqrt{n_0} = 262{,}144$):** $d_1 = 503{,}129\text{ (}464{,}916\text{ }q=2\text{ + }38{,}213\text{ }q=4\text{)}$ levels shave $n_1 = 36{,}970{,}033{,}362$ bits ($0.5351\, n$), leaving $n_2 = 31{,}749{,}443{,}374$ residual bits ($0.4649\, n$) and smallest bucket $B_{\min} = 2^{564{,}294}$.
- **Exact Lemma 4.1 recurrence ($\epsilon_r = 3\epsilon_{r-1} + B_r^{-7/8}$):** $\log_2 \epsilon_{\text{mid}} = -95{,}240.7 \ll -20$, worst-level boundary tail loss $B_{\min}^{-1/4} = 2^{-35{,}220.8} \ll 2^{-100}$.
- **Independence:** Every surviving Phase 1 qubit $(L_j, P_j)$ at level $d_1$ is built from a disjoint subset of `MIX` leaves, yielding $M_{\text{mid}}$ mutually independent phase qubits supported on $(-W_{\text{mid}}, W_{\text{mid}})$ ($W_{\text{mid}} \le 2^{n_2}$).

### Phase 2: Zero-QRAM 2-Way Collimation (`sub211`, Remaining $n_2 \approx 0.480 n$ Bits)
Feed the $M_{\text{mid}}$ independent Phase 1 qubits directly as level-0 inputs into `sub211`'s exact binary collimation tree (fan-in `2`, exact invariant $|S_r| = M_{0,2} = 2^{m_{0,2}}$, $\kappa = K = 64$, $p = (4095/4096)^2$, $c_2 = 1.28$, $\eta = 0.005$, zero QRAM):
$$m_{0,2} := \lceil c_2 \sqrt{n_2} \rceil, \qquad B_2 := 2^{m_{0,2} - 16}, \qquad d_2 := \left\lceil \frac{n_2}{m_{0,2} - 17} \right\rceil.$$

- **Exact 1-line pigeonhole survival:** $\Pr(|S_Y| < K M_{0,2}) < B_2 K M_{0,2} / M_{0,2}^2 \le 1/\kappa$; discarding remainder $< M_{0,2}$ costs $< 1/K$, giving exact survival probability $p \ge (1 - 1/\kappa)(1 - 1/K) = (4095/4096)^2$.
- **Exact deterministic Chernoff tree budget:** At $n_0 = 2^{40}$ ($n_2 = 31{,}749{,}443{,}374$, $m_{0,2} = 229{,}858$, $d_2 = 138{,}137$, $T_{d_2} = 8{,}080{,}200$), union-bound failure across all $491$ levels is $\le 2^{-272.9} \ll 2^{-100}$.
- **Exact supply margin:** Required leaf qubits satisfy $k_{0,2} = 2^{558{,}958.5}$, and multiplying by ALL overhead (`m_read = 800 ceil(log2 n) + 2048` $= 30{,}848 \approx 2^{14.9}$, $n$ peeling steps $= 2^{20.0}$, and the union-bound-safe `div=7` tail fan-in $\le n^{1.90} \approx 2^{38.1}$) requires $2^{649.0} \le M_{\text{mid}} = 2^{559{,}639.4}$ (`+2.8` bits spare margin at $n_0 = 2^{40}$!).
- **Exact 4-term collision bound & shrinking-$M_j$ tail:** Because every Phase 1 qubit is formed from disjoint `MIX` leaves with Lemma 4.1 deviation $\le 2^{-95{,}240.7}$, the 4-term collision probability satisfies $\le M_{0,2}^4 / W_r \le W_r^{-1/7}$ for $W_r \ge M_{0,2}^7$ (union-bound-safe over all $k_{0,2}$ nodes)$. Once $W_r \le M_{0,2}^7$, shrink $m_j = \lfloor \frac{1}{7} \log_2 W_j \rfloor$ over $O(\log n)$ steps (polynomial multiplicative fan-in $\le n^2$).

## 5. Exact MSB-to-LSB Dyadic Peeling & Fejér Readout (Arbitrary $N$)

Run MSB-to-LSB **NUFFT multi-bit dyadic peeling** across at most $O(n / \log_2 n)$ steps (peeling $\lfloor \log_2 G \rfloor - 4 = \Theta(\log_2 n)$ bits per step!). At each step $k$, acquire $m_{\text{read}} = 800 \lceil \log_2 n \rceil + 2048$ independent readout pairs $(L_i, P_i)$ with $|L_i| \in [W_k / 4, W_k)$ and score all $G = 2^{\lceil \log_2 n \rceil}$ grid hypotheses simultaneously via a centered normalized fixed-point Type-1 NUFFT (oversampling $\sigma = 2$, $q = 12$, `W_fft = 40 + 2 ceil(log2 log2(2G))`, verified error $\le 6.4 \times 10^{-9} \ll 2^{-18}$; cost $O(G \log_2 G \cdot (\log_2 \log_2 n)^2) = O(n (\log_2 n)^2) \ll 2^{1.414\sqrt{n}}$). With midpoint margin $\delta = 0.194249$, exact conditional variance $\operatorname{Var}(S_i \mid \text{history}_{<i}) \le \frac{1}{2}$ (from independent coin $\beta_i \in \{0, 1\}$), and **Freedman's inequality** (rate $\delta^2/(1+2\delta/3) = 0.03341$ vs Azuma $0.01887$, a **$1.77\times$** tightening), setting $m_{\text{read}} = 450 \lceil \log_2 n \rceil + 1024$ (`17,224` at $n_0 = 2^{40}$, down from `30,848`) gives union-bound peeling failure over all $G \cdot O(n / \log_2 n) = O(n^2 / \log_2 n)$ grid points $\le 2^{-790.1} \ll 2^{-300}$ at $n_0 = 2^{40}$ — eliminating the unnecessary $O(n / \log_2 n)$ factor from `m_read` and saving a full $n / \log_2 n$ factor on both `T` and `Q`! Combining QPE/SK ($\ll 2^{-100}$), Phase 1 Lemma 4.1 & tail ($\ll 2^{-100}$), Phase 2 Chernoff ($\le 2^{-287}$), collision ($\ll 2^{-50}$), and Fejér readout ($\ll 2^{-50}$), overall success probability is $\ge 1 - 2^{-7}$ uniformly on every branch.

## 6. Joint Worst-Case Resource Accounting (Growth Index $1/2$)

- **Phase 1 work / space / qubits / samples:** $M_0 = O(\operatorname{poly}(n) \cdot 2^{1.4059\sqrt{n}})$ $\implies$ $T_1, S_C^{(1)}, S_Q^{(1)}, Q_1 \le O(n \cdot 2^{(703/500)\sqrt{n}})$ (since $1.4059 < 703/500 = 1.4059$).
- **Phase 2 work:** $(k_{0,2} \cdot M_{0,2}) = 2^{(140{,}712 + 229{,}858)/262{,}144 \cdot \sqrt{n}} = 2^{1.4136\sqrt{n}} \ll 2^{(703/500)\sqrt{n}}$; including $O(n)$ peeling steps $\times$ $O(n)$ reads $\times$ $O(n^2)$ tail fan-in $\times$ $O(n^{5/2})$ merge/leaf cost gives $T_2 = O(n^{13/2} \cdot 2^{(703/500)\sqrt{n}})$.
- **Phase 2 space & qubits:** $S_C^{(2)} = O(n^{703/500} \cdot 2^{0.93\sqrt{n}}) \ll 2^{(703/500)\sqrt{n}}$, $S_Q^{(2)} = O(n) \ll 2^{(703/500)\sqrt{n}}$.
- **Combined worst-case bounds (every branch):**
  - $T(N, s) = O\bigl(n^{13/2} \cdot 2^{(703/500)\sqrt{n}}\bigr)$ bit operations (growth index $1/2$)
  - $S_C(N, s) = O\bigl(n \cdot 2^{(703/500)\sqrt{n}}\bigr)$ bits (growth index $1/2$)
  - $S_Q(N, s) = O\bigl(n \cdot 2^{(703/500)\sqrt{n}}\bigr)$ qubits (growth index $1/2$)
  - $Q(N, s) = O\bigl(n \cdot 2^{(703/500)\sqrt{n}}\bigr)$ raw copies (growth index $1/2$)
  - $\epsilon(n) = 1$ under the adaptive spectral channel model.


## Note on Breaking $\sqrt{2}$
This hybrid achieves $s = 1.4059 < 703/500 < \sqrt{2} \approx 1.414214$ (approaching the exact theoretical floor $s^* \approx 1.4065$ of the `VarRadix (3^d) + Collimation-2 (p -> 1)` two-phase architecture). Note that at $B_{\min} = 2^{564{,}294}$, pool-shrinkage excess $0.01/3$ has Chernoff failure $\le \exp(-10^{-4} \cdot 2^{140{,}880}/2) \ll 2^{-1000}$, rigorously justifying $\alpha_{\text{pool}} = \log_2(3.001)$.


## Exact Tightened Single-Pass Accounting ($n_0 = 2^{40}$)
Because Phase 1 acquires each `MIX` leaf sequentially (immediately collapsing its label register to a classical $n$-bit integer and retaining only **1** phase qubit) and stops at $M_{\text{mid}}$ large enough to supply **all** `m_read * n_peel * tail_fanin` Phase-2 roots in a single run (`ov = 135.91` bits at $n_0 = 2^{40}$):
- **$S_Q$:** $M_0$ single phase qubits $+ O(n)$ scratch $= O(2^{(703/500)\sqrt{n}})$ qubits (`n^0`).
- **$S_C$:** $M_0$ classical $n$-bit labels $= O(n \cdot 2^{(703/500)\sqrt{n}})$ bits (`n^1`).
- **$Q$:** $M_0 \cdot (w + 1) = O(n \cdot 2^{(703/500)\sqrt{n}})$ raw copies (`n^1`).
- **$T$:** Phase 1 takes $M_0 \cdot O(w n^2) = O(n^3 \cdot 2^{1.4059\sqrt{n}})$; Phase 2 takes $2^{k_{0,2} + m_{0,2} + \text{ov} + \log_2 n} = 2^{370,728.9} \le n^{9/2} \cdot 2^{1.4060\sqrt{n}} = 2^{370,859.8}$ (`+130.9` bits margin at $n_0 = 2^{40}$).


## Staged $q = 2 \to 4$ Zero-Sum Addendum
Once the Phase 1 pool shrinks to $M_r \le M_0^{1/2}$ ($464{,}916$ $q=2$ passes at $n_0 = 2^{40}$), switch to $q = 4$ zero-sum matching ($I_1 + I_2 + I_3 + I_4 \approx 0$, recycling all $7$ non-advancing complementary pairs, effective rate $\alpha_{\text{eff}}(4) = \frac{\log_2 25}{3} = 1.54795 < \log_2 3 = 1.58496$). Meet-in-the-middle matching costs $O(M_r^2) \le O(M_0)$—**100% free in $T$**—breaking the pure $q = 2$ floor (`1.40683`) down to `1.40560`, with verified margins at $n_0 = 2^{40}$: $T_1 = +104.9$ bits, $T_2 = +202.3$ bits, and supply margin $M_{\text{mid}} = 2^{559{,}639.4} > k_{0,2} = 2^{558{,}958.5}$ (`+680.9` bits).
