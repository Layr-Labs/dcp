# PreFilter-SubQuadSpace-SC32: Sub-Quadratic Classical Space (O(n^(3/2))), Linear Qubits (O(n)), and O(n 2^(n - (1/8)sqrt(n))) Samples via Stored-Prefix Filtering

## 1. Exact Problem Statement and Parameters

Fix any integer $N \ge 2$, let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, and fix an unknown secret $s \in \mathbb{Z}/N\mathbb{Z}$. Each acquired raw copy is an independent ideal coset state
$$\rho_s = \frac{1}{N} \sum_{k=0}^{N-1} |\phi_k(s)\rangle\langle\phi_k(s)| \otimes |\chi_k\rangle\langle\chi_k|, \qquad \phi_k(s) = \frac{|0\rangle + \omega^{-ks}|1\rangle}{\sqrt{2}}, \quad \chi_k = \frac{1}{\sqrt{N}} \sum_{y=0}^{N-1} \omega^{ky}|y\rangle,$$
so the fractional malformed-sample tolerance is $\epsilon(n) = 0$.

Fix the absolute constant $n_0 = 4096$. For $n \ge n_0$, set:
$$m_{\text{pre}} := \lceil 4 \sqrt{n} \rceil, \qquad m_{\text{vf}} := 32 n + 1024, \qquad V_{\max} := \bigl\lceil 16 \cdot 2^{n - \sqrt{n}/8} \bigr\rceil.$$

## 2. Finite-Branch Cutoff ($n < n_0$)

For $n < n_0$, $N < 2^{4096}$ is bounded by an absolute constant. Collect $m_0 = 132096 > n_0$ independent ideal copies (satisfying Holevo's bound for every $N < 2^{4096}$), extract each label $k_i \in \mathbb{Z}/N\mathbb{Z}$ via explicit finite-round Kitaev iterative $X/Y$ phase tests using the fixed constant $r_{\text{est},0} = 512 n_0 + 16384 = 2113536$ fresh $|+\rangle$ ancilla-qubit measurements per bit reusing the single eigenstate $|\chi_{k_i}\rangle$ (exact Clifford+T gates $U_{-a_j}, H, S^\dagger$, zero synthesis error; by Hoeffding on $[-1, 1]$-valued outcomes with $\delta = 1/8$, each $\hat{c}_j, \hat{s}_j$ errs with probability $\le 2\exp(-2 r_{\text{est},0}(1/8)^2/4) = 2 e^{-r_{\text{est},0}/128} = 2 e^{-4 n_0 - 128} \ll 2^{-200}$, angular error $< 0.0283 < 1/16$ turns); by a union bound over all $m_0 \cdot n_0$ extracted label bits, total label-extraction error is $\le m_0 n_0 \cdot 2 e^{-4 n_0 - 128} \ll 2^{-100}$). Measure the $m_0$ phase qubits with independent uniform coins $\beta_i \in \{0,1\}$ in $X$/$Y$ to obtain $y_i \in \{0,1\}$, compute the exact empirical score $S_{\text{small}}(x) = \frac{1}{m_0}\sum_{i=1}^{m_0} S_i(x)$ (where $S_i(x) = (-1)^{y_i}\cos(2\pi k_i x / N)$ for $\beta_i = 0$ and $-(-1)^{y_i}\sin(2\pi k_i x / N)$ for $\beta_i = 1$; exact integer accumulation scaled by $2^{24}$, degree-$11$ Horner--Taylor after octant reduction to $[0, \pi/4]$, per-term error $< 2^{-23}$) for all $x \in \mathbb{Z}/N\mathbb{Z}$, and output the first $x$ with $S_{\text{small}}(x) \ge 0.25$. By Hoeffding's inequality conditioned on all $m_0$ labels being exact, plus the union bound over label-extraction errors ($\ll 2^{-100}$), total failure probability is $< 2^{-19} < 2^{-7}$ in $O(1)$ resources on every branch. Henceforth assume $n \ge n_0 = 4096$.

## 3. Stored-Prefix Pre-Filter Algorithm

1. **Prefix Acquisition ($m_{\text{pre}} = \lceil 4 \sqrt{n} \rceil$ copies, $O(n^{3/2})$ classical bits):** Sequentially acquire $m_{\text{pre}}$ independent ideal copies. For each $i \in \{1, \dots, m_{\text{pre}}\}$, extract the exact label $k_i \in \mathbb{Z}/N\mathbb{Z}$ via Kitaev iterative $X/Y$ phase tests on $U_{-2^j \bmod N}|\chi_k\rangle = \omega^{+k 2^j}|\chi_k\rangle$ ($O(n)$ Cuccaro ripple-carry adder gates per step, exact single-eigenstate reuse ($S^\dagger + X$ gives $\mathbb{E}[(-1)^{m_Y}] = +\sin(2\pi k a_j/N)$; exact Clifford+T gates, zero synthesis error) and $r_{\text{est}} = 512\lceil \log_2 n \rceil + 16384$ rounds, failure $\le 4 e^{-4\log_2 n - 128}$ per bit, $\ll 2^{-100}$ total across all $m_{\text{pre}} n$ bits), draw an independent uniform coin $\beta_i \in \{0, 1\}$, measure $P_i$ in the $X$ ($H$) or $Y$ ($HS^\dagger$) basis to obtain $y_i \in \{0, 1\}$, and store the tuple $(k_i, \beta_i, y_i)$. Total storage: $m_{\text{pre}} \cdot (n + 2) = O(n^{3/2})$ classical bits and $O(n)$ qubits.

2. **Streaming Pre-Filter & Hard-Capped Verification ($V_{\max} = \lceil 16 \cdot 2^{n - \sqrt{n}/8} \rceil$):** Initialize counter $v \leftarrow 0$. Iterate classically over $x = 0, 1, \dots, N - 1$ (holding only the current $n$-bit index $x$):
   - Compute the exact integer-scaled empirical prefix score $S_{\text{pre}}(x) = \frac{1}{m_{\text{pre}}} \sum_{i=1}^{m_{\text{pre}}} S_i(x)$ (signed accumulator of width $24 + \lceil\log_2 m_{\text{pre}}\rceil + 2$ scaled by $2^{24}$, zero overflow and zero accumulation rounding) by computing $r_i = (k_i x) \bmod N$ via schoolbook modular multiplication, extracting the top $40$ fractional bits of $r_i / N$ via schoolbook long division, applying octant range reduction to $[0, \pi/4]$, evaluating degree-$11$ Horner--Taylor $\cos/\sin$ (remainder $\le (\pi/4)^{12}/12! < 2^{-32}$), and rounding each term to $24$ fractional bits (per-term error $< 2^{-23}$), where $S_i(x) = (-1)^{y_i} \cos(2\pi k_i x / N)$ for $\beta_i = 0$ and $-(-1)^{y_i} \sin(2\pi k_i x / N)$ for $\beta_i = 1$.
   - If $S_{\text{pre}}(x) < 0.25$, continue to $x + 1$ without acquiring any new copies.
   - If $S_{\text{pre}}(x) \ge 0.25$: increment $v \leftarrow v + 1$. **Hard branchwise cap:** if $v > V_{\max}$, immediately abort and output $0$. Otherwise acquire $m_{\text{vf}} = 32 n + 1024$ fresh independent ideal copies one at a time, extract each label $k'_j$ via Kitaev iterative $X/Y$ tests (reusing the same $O(n)$-qubit register, using $r_{\text{est,vf}} = 512 n + 16384 = \Theta(n)$ rounds per bit across the $n$ bits of $k'_j$ while reusing the single $|\chi_{k'_j}\rangle$ eigenstate register (no extra raw copies consumed), giving error $\le 4 e^{-4n - 128}$ per bit ($\ll 2^{-100}$ total across all $V_{\max} m_{\text{vf}} n$ bits) and $O(n^3)$ gates / $O(n^3 \log_2 n)$ charged work per copy), measure in basis $\beta'_j \in \{0, 1\}$, and accumulate the exact integer-scaled score $S_{\text{vf}}(x)$ (width $24 + \lceil\log_2 m_{\text{vf}}\rceil + 2$ scaled by $2^{24}$, octant reduction + degree-$11$ Horner--Taylor, per-term error $< 2^{-23}$) = \frac{1}{m_{\text{vf}}} \sum_{j=1}^{m_{\text{vf}}} S'_j(x)$ in $O(1)$ classical registers. If $S_{\text{vf}}(x) \ge 0.25$, immediately output $x$ and halt.
   - If no candidate passes, output $0$.

## 4. Exact Correctness Proof (Every Branch)

Since each $S_i(x) \in [-1, 1]$ is independent across $i$ with $\mathbb{E}[S_i(s)] = \frac{1}{2} \pm 2^{-23}$ and $\mathbb{E}[S_i(x)] = 0 \pm 2^{-23}$ for every $x \ne s$:

1. **Prefix pass probability for true secret $s$:** By Hoeffding's inequality on $m_{\text{pre}} = \lceil 4\sqrt{n} \rceil$ terms (margin $\delta \ge 0.249$):
   $$\Pr[S_{\text{pre}}(s) < 0.25] \le \exp\!\left(-\frac{2 m_{\text{pre}} (0.249)^2}{4}\right) \le e^{-0.124 \sqrt{n}} \le e^{-7.93} < 0.0004 \qquad (n \ge 4096).$$

2. **Prefix false-positive count & Markov cap:** For every wrong candidate $x \ne s$, Hoeffding's inequality gives:
   $$\Pr[S_{\text{pre}}(x) \ge 0.25] \le \exp\!\left(-\frac{2 m_{\text{pre}} (0.249)^2}{4}\right) \le e^{-0.124 \sqrt{n}} \le 2^{-\sqrt{n}/8}$$
   (since $0.124 / \ln 2 \approx 0.1789 > 1/8 = 0.125$). Hence $\mathbb{E}[\#{x \ne s : S_{\text{pre}}(x) \ge 0.25}] \le N \cdot 2^{-\sqrt{n}/8} \le 2^{n - \sqrt{n}/8}$. Even if $x = s$ also passes $S_{\text{pre}}$, the abort event $v > V_{\max}$ implies $\#{x \ne s : S_{\text{pre}}(x) \ge 0.25} \ge V_{\max}$. By Markov's inequality,
   $$\Pr\bigl[\#{x \ne s : S_{\text{pre}}(x) \ge 0.25} \ge V_{\max}\bigr] \le \frac{2^{n - \sqrt{n}/8}}{16 \cdot 2^{n - \sqrt{n}/8}} = \frac{1}{16} = 0.0625.$$

3. **Fresh-copy verification accuracy:** For every candidate $x$ entering verification ($v \le V_{\max}$), Hoeffding's inequality on $m_{\text{vf}} = 32 n + 1024$ independent copies (margin $\delta \ge 0.249$) gives:
   $$\Pr[S_{\text{vf}}(x) \text{ errs}] \le \exp\!\left(-\frac{2(32 n + 1024)(0.249)^2}{4}\right) \le e^{-0.99 n - 31} \ll 2^{-n - 44}.$$
   By a union bound over all at most $V_{\max} \le 16 \cdot 2^n$ verified candidates, **every** verification check is correct with failure probability $\le 16 \cdot 2^{-44} = 2^{-40}$.

4. **Total unconditional failure probability:** Summing Kitaev extraction ($< 2^{-19}$), true-secret prefix miss ($< 0.0004$), Markov cap abort ($< 0.0625$), and verification error ($< 2^{-40}$) yields total failure $< 0.07 < 1/4$ (success probability **$> 0.93 > 3/4 > 2/3$**) for every $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$.

## 5. Joint Worst-Case Resource Accounting (Every Branch)

- **Total charged sequential work $T(N, s)$:** The prefix loop evaluates $S_{\text{pre}}(x)$ on $m_{\text{pre}} = O(\sqrt{n})$ stored tuples of $n$-bit labels for $N \le 2^n$ candidates, where each of the $m_{\text{pre}} = O(\sqrt{n})$ terms performs one $n$-bit schoolbook modular multiplication and range-reduced fixed-point trigonometric evaluation in $O(n^2)$ gates ($O(n^2 \log_2 n)$ charged work including the $\lceil \log_2(S_C + S_Q + 2)\rceil = \Theta(\log_2 n)$ address charge), giving $O(n^{5/2} (\log_2 n) \cdot 2^n)$ charged bit operations on every branch, while at most $V_{\max} \le 16 \cdot 2^{n - \sqrt{n}/8}$ verifications ($m_{\text{vf}} = O(n)$ copies each at $O(n^3 \log_2 n)$ charged work per copy) cost $O(V_{\max} \cdot n^4 \log_2 n) = O(n^4 (\log_2 n) 2^{n - \sqrt{n}/8}) = o(n^{5/2} (\log_2 n) 2^n)$ (exact growth index $1$).
- **Peak classical workspace $S_C(N, s)$:** $m_{\text{pre}} = \lceil 4\sqrt{n} \rceil$ tuples of $n + 2$ bits plus $O(n)$ loop/accumulator registers = $O(n^{3/2})$ bits on every branch (exact growth index $0$).
- **Peak quantum workspace $S_Q(N, s)$:** Single copy register + Kitaev ancillas reused sequentially = $O(n)$ qubits on every branch (exact growth index $0$).
- **Total acquired raw copies $Q(N, s)$:** At most $m_{\text{pre}} + V_{\max} \cdot m_{\text{vf}} = O(n \cdot 2^{n - \sqrt{n}/8})$ raw copies on every branch (exact growth index $1$).
- **Error tolerance:** $\epsilon(n) = 0$ (clean independent ideal coset copies).
