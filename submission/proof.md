# GentleOR-LogQSpace-PolySave: Linear Classical Space (O(n)), Near-Linear Qubits (O(n log2 n)), and O(n^-4 (log2 n) 2^n) Samples via Sequential Quantum Union Bound (eps = 0)

## 1. Exact Problem Statement and Parameters

Fix any integer $N \ge 2$, let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, and fix an unknown secret $s \in \mathbb{Z}/N\mathbb{Z}$. Under the clean independent-copy model ($\epsilon(n) = 0$), each delivered copy is an independent ideal dihedral coset state $|\phi_k(s)\rangle = \frac{1}{\sqrt{2}}(|0\rangle + \omega^{ks}|1\rangle)$ paired with $|\chi_k\rangle = \frac{1}{\sqrt{N}}\sum_{y=0}^{N-1} \omega^{-ky}|y\rangle$ (uniform $k \in \mathbb{Z}/N\mathbb{Z}$).

Fix the absolute constant $n_0 = 4096$. For $n \ge n_0$, define using **exact integer arithmetic only** (zero irrational ceilings):
$$m_{\text{pre}} := 517 \cdot (\lfloor \log_2 n \rfloor + 1), \qquad B := n^4, \qquad V_{\max} := \bigl\lfloor (2^{n+8} + n^{12} - 1) / n^{12} \bigr\rfloor,$$
$$r_{\text{est,pre}} := 512 \cdot (\lfloor \log_2 n \rfloor + 1) + 16384, \qquad m_{\text{vf}} := 40 n + 1024, \qquad r_{\text{est,vf}} := 512 n + 16384.$$
Every parameter above is computed exactly using `bit_length(n)`, schoolbook integer multiplications ($n^4, n^{12}$), and schoolbook integer long division in $O(n \log_2 n)$ bit operations and $O(n)$ bits.

## 2. Finite-Branch Cutoff ($n < n_0$)

For $n < n_0 = 4096$, $N < 2^{4096}$ is bounded by an absolute constant. Collect $m_0 = 132096 > 2 n_0$ independent ideal copies (satisfying Holevo's bound for every $N < 2^{4096}$), extract each label $k_i \in \mathbb{Z}/N\mathbb{Z}$ via single-eigenstate Kitaev iterative $X/Y$ phase tests with fixed constant $r_{\text{est},0} = 512 n_0 + 16384 = 2113536$ fresh $|+\rangle$ ancilla-qubit measurements per bit reusing $|\chi_{k_i}\rangle$ (exact Clifford+T gates $U_{-a_j}, H, S^\dagger$, zero synthesis error; by Hoeffding on $[-1, 1]$-valued outcomes with $\delta = 1/8$, each $\hat{c}_j, \hat{s}_j$ errs with probability $\le 2 e^{-r_{\text{est},0}/128} = 2 e^{-4 n_0 - 128}$, total union-bounded extraction error $\le 4 m_0 n_0 e^{-4 n_0 - 128} \ll 2^{-100}$). Measure the $m_0$ phase qubits with independent uniform coins $\beta_i \in \{0, 1\}$ in $X$/$Y$ to obtain $y_i \in \{0, 1\}$, compute the exact integer-scaled empirical score $S_{\text{small}}(x) = \frac{1}{m_0}\sum_{i=1}^{m_0} S_i(x)$ (where $S_i(x) = (-1)^{y_i}\cos(2\pi k_i x/N)$ for $\beta_i = 0$ and $-(-1)^{y_i}\sin(2\pi k_i x/N)$ for $\beta_i = 1$; signed accumulator of width $24 + \lceil\log_2 m_0\rceil + 2$ scaled by $2^{24}$, explicit octant range reduction to $[0, \pi/4]$, degree-$11$ Horner--Taylor remainder $< 2^{-32}$, zero overflow and zero accumulation rounding error), and output the first $x$ with $S_{\text{small}}(x) \ge 0.25$. By Hoeffding's inequality conditioned on exact labels ($2^{4096} e^{-m_0(0.249)^2/2} \ll 2^{-100}$) plus label-extraction error, total failure is $< 2^{-19} < 2^{-7}$ in $O(1)$ resources. Henceforth assume $n \ge n_0 = 4096$.

## 3. Batched Sequential Quantum-OR Pre-Filter ($S_C = O(n)$, $S_Q = O(n \log_2 n)$)

Partition $\{0, \dots, N - 1\}$ into $K = \lfloor (N + B - 1) / B \rfloor$ contiguous batches of at most $B = n^4$ candidates. Initialize triggered-batch counter $v \leftarrow 0$. For each batch $r = 1, \dots, K$:
1. **Batch State Acquisition ($m_{\text{pre}}$ copies in $S_Q = O(n \log_2 n)$ qubits):** Acquire $m_{\text{pre}}$ fresh independent ideal DCP copies directly into a fixed-position quantum memory register of $m_{\text{pre}}(n + 1) = O(n \log_2 n)$ qubits (zero classical label storage — peak classical space stays $S_C = O(n)$ bits!).
2. **Gentle Sequential Projective Scan:** Draw independent uniform basis coins $\beta_1, \dots, \beta_{m_{\text{pre}}} \in \{0, 1\}$ ($m_{\text{pre}} = O(\log_2 n) \ll O(n)$ classical bits) and apply $H$ ($\beta_i = 0$) or $H S^\dagger$ ($\beta_i = 1$) to each phase qubit $P_i$. For each candidate $x$ in batch $r$ sequentially:
   - Apply the coherent two-outcome projective test $\{I - \Pi_x, \Pi_x\}$ marking $\tilde{S}(x) \ge 0.25$ on the $m_{\text{pre}}$ unmeasured registers (exact integer accumulation scaled by $2^{24}$, octant reduction to $[0, \pi/4]$, degree-$11$ Horner--Taylor remainder $< 2^{-32}$, zero overflow/accumulation rounding, reverse-uncomputing all scratch before measuring the single accept/reject indicator qubit).
   - If the indicator reads `0` (reject), continue to the next $x$ in the batch.
   - If the indicator reads `1` (accept): increment $v \leftarrow v + 1$; if $v > V_{\max}$, immediately abort and output $0$. Run the **Fresh-Copy Exact Verifier** on $x$: acquire $m_{\text{vf}} = 40n + 1024$ fresh independent ideal DCP copies sequentially, extract each label via single-eigenstate Kitaev ($r_{\text{est,vf}} = 512n + 16384$, $S^\dagger + X$ gives $+\sin(2\pi k a_j/N)$ on $U_{-a}|\chi_k\rangle$, exact Clifford+T, zero synthesis error), measure $X$/$Y$, accumulate exact integer score $S_{\text{vf}}(x)$, and output $x$ immediately if $S_{\text{vf}}(x) \ge 0.25$. Regardless of outcome, discard the current batch's $m_{\text{pre}}$ copies and advance to the next batch (re-acquiring fresh $m_{\text{pre}}$ copies if continuing inside the same batch).

## 4. Exact Quantum Union Bound Correctness Proof ($\epsilon = 0$)

For any fixed candidate $x$, the ideal single-test empirical score terms satisfy $\mathbb{E}[S_i(s)] > 0.499$ and $\mathbb{E}[S_i(x)] < 0.001$ ($x \ne s$). With threshold $\tau = 0.25$ (margin $\delta \ge 0.249$, $\delta^2/2 = 0.0310005$) and $m_{\text{pre}} = 517(\lfloor\log_2 n\rfloor + 1)$:
$$p_{\text{fp}} = \Pr_{\text{ideal}}[\tilde{S}(x) \ge 0.25] \le \exp(-16.027 \ln n) < n^{-16} \qquad (x \ne s),$$
and identically $p_{\text{fn}} = \Pr_{\text{ideal}}[\tilde{S}(s) < 0.25] < n^{-16}$.

By the **exact Quantum Union Bound for sequential projective measurements** (Gao 2015, *Phys. Rev. A* 92, 052331):
1. **True-secret batch:** Testing all at most $B - 1 < n^4$ wrong candidates before $s$ plus testing $s$ itself yields probability of any false alarm or miss in $s$'s batch $\le 4(B p_{\text{fp}} + p_{\text{fn}}) \le 4(n^{-12} + n^{-16}) < 8 n^{-12} \ll 2^{-100}$.
2. **Wrong-candidate batches & Markov cap:** For any batch without $s$, the probability of **at least one** false alarm is $\le 4 B p_{\text{fp}} \le 4 n^{-12}$. Summing over all $K = \lceil N/B\rceil \le 2^n / n^4$ batches gives expected triggered batches $\le 4 \cdot 2^n n^{-16}$. Since $V_{\max} \ge 256 \cdot 2^n n^{-12}$, Markov's inequality bounds the abort probability ($v > V_{\max}$) by $\le 4 n^{-4} / 256 \ll 2^{-8}$.
3. **Fresh-copy verification accuracy:** Each verification errs with probability $\le \exp(-(40n + 1024)(0.249)^2/2) \ll 2^{-n - 25}$ (plus label-extraction error $\le 4 m_{\text{vf}} n e^{-4n - 128} \ll 2^{-n - 100}$). Union-bounding over at most $V_{\max} \le 256 \cdot 2^n$ verifications gives failure $\le 256 \cdot 2^{-25} = 2^{-17}$.
4. **Total unconditional failure probability:** $< 2^{-100} + 2^{-8} + 2^{-17} < 2^{-7}$ (success $\ge 1 - 2^{-7} > 2/3$ on every branch).

## 5. Joint Worst-Case Resource Accounting

- **Total charged sequential work $T(N, s)$:** $O(n^2 (\log_2 n)^2 \cdot 2^n)$ on every branch (batch scan: $N \cdot m_{\text{pre}} \cdot O(n^2 \log_2 n)$ with explicit $O(n \log_2 n)$ addressing/uniformity charges; at most $V_{\max} = O(n^{-12} 2^n)$ verifications at $O(n^4 \log_2 n)$ each cost $o(n^2 (\log_2 n)^2 2^n)$; exact growth index $1$).
- **Peak classical workspace $S_C(N, s)$:** $O(n)$ bits on every branch (current $n$-bit index $x$, counter $v$, $m_{\text{pre}} = O(\log_2 n)$ basis coins, exact accumulator; exact growth index $0$).
- **Peak quantum workspace $S_Q(N, s)$:** $m_{\text{pre}}(n + 1) + O(n) = O(n \log_2 n)$ qubits on every branch (exact growth index $0$).
- **Total acquired raw copies $Q(N, s)$:** $(K + V_{\max}) m_{\text{pre}} + V_{\max} m_{\text{vf}} = O(n^{-4} (\log_2 n) \cdot 2^n)$ raw copies on every branch (exact growth index $1$).
- **Error tolerance:** $\epsilon(n) = 0$ (clean independent ideal coset copies).
