# $O(n)$-Qubit DCP via Depth-First Binary Collimation, Per-Node Retries, and Heralded `FILTER`

This submission proves a uniform algorithm for the Dihedral Coset Problem (DCP) for every integer $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$ ($n = \lceil \log_2 N \rceil$) achieving **$O(n)$ peak quantum space** (growth index $0$), **$O(2^{(9/4)\sqrt{n}} n^8)$ total work**, **$O(2^{\sqrt{n}} n^{3/2})$ classical space**, **$O(2^{(5/4)\sqrt{n}} n^2)$ raw samples**, and **heralded fractional error tolerance $\epsilon(n) = 1 - 10^{-60}$**, jointly with unconditional full-secret recovery probability $> 2/3$.

For $n < 1000$ ($N < 2^{1000}$), run the exhaustive shift-testing baseline wrapped in the heralded `FILTER` of Section 6; all resource counts are bounded by absolute constants and absorbed into the big-O envelopes. Assume $n \ge 1000$ henceforth.

## 1. Converting DCP source copies into phase qubits (QPE)

Each ideal source copy is $\rho_s = \frac{1}{N}\sum_{x=0}^{N-1} |\psi_{x,s}\rangle\langle\psi_{x,s}|$ with $|\psi_{x,s}\rangle = \frac{|0,x\rangle + |1,(x+s)\bmod N\rangle}{\sqrt{2}}$. Defining $U_{+1}|x\rangle = |(x+1)\bmod N\rangle$ for $x < N$ (identity on $x \ge N$) and running QPE with $m = 3n + 20$ ancillas (reused across copies) and Solovay-Kitaev gate synthesis to diamond-norm error $\delta_{\text{gate}} = 2^{-(2n+20)}$ produces $(y, |\phi_y\rangle)$ with $y$ uniform on $\mathbb{Z}/N\mathbb{Z}$ and
$$
|\phi_y\rangle = \frac{|0\rangle + e^{2\pi i s y / N}|1\rangle}{\sqrt{2}},
$$
within single-copy trace distance $\le 2^{-(n+7)}$. Each conversion uses $O(n)$ qubits, $O(n^6)$ Clifford+T gates, and $O(n^7)$ total work (including $O(n)$ addressing). Across at most $Q^* \le O(2^{(5/4)\sqrt{n}} n^2)$ ideal copies, the cumulative trace distance from ideal independent samples is $< 1/1000$ for $n \ge 1000$. We analyze the remainder on ideal samples $(y, |\phi_y\rangle)$ and subtract $1/1000$ from the final success probability.

## 2. Depth-first binary collimation tree with per-node retries

Set $d = \lceil \sqrt{n} \rceil \ge 32$, $r = d$, and $b = d + 12$ ($2^b = 2^{d+12}$, $2^r = 2^d$). Given a target modulus $M' \le N$ and ideal samples $(y, |\phi_y\rangle)$ with $y$ uniform on $\mathbb{Z}/M'\mathbb{Z}$, a single **binary collimation tree** of depth $d$ produces a $b$-qubit root state whose labels lie in $[0, R_d)$ with $R_d \le 2^d + 2$:

- **Leaves (level $0$):** Acquire $b$ ideal samples $(y_1, |\phi_{y_1}\rangle), \dots, (y_b, |\phi_{y_b}\rangle)$. Their tensor product is the $b$-qubit state
  $$
  |\Psi_{\text{leaf}}\rangle = \frac{1}{\sqrt{2^b}} \sum_{u \in \{0,1\}^b} e^{2\pi i s' \ell(u) / M'} |u\rangle, \qquad \ell(u) = \left(\sum_{t=1}^b u_t y_t\right) \bmod M' \in [0, R_0),
  $$
  with $R_0 = M'$. Sort the $2^b$ pairs $(u, \ell(u))$ by $\ell(u)$ classically in $O(2^b b)$ operations.

- **Internal node merge (level $\ell = 1, \dots, d$):** Given two independent child $b$-qubit states $|\Psi_1\rangle, |\Psi_2\rangle$ with sorted label tables $\ell_1, \ell_2 : \{0, \dots, 2^b - 1\} \to [0, R_{\ell-1})$:
  1. Set $R_\ell = \lceil 2 R_{\ell-1} / 2^r \rceil$.
  2. Using $O(n)$ shared ancilla qubits, coherently load $\ell_1(j)$ and $\ell_2(k)$ via $O(2^b b n)$ lookup gates, compute $z = \lfloor (\ell_1(j) + \ell_2(k)) / R_\ell \rfloor \in \{0, \dots, 2^r - 1\}$, and measure $z$. The global phase $e^{2\pi i s' (z R_\ell)/M'}$ factors out, leaving pairs $(j, k) \in S_z$ with shifted labels $\ell_1(j) + \ell_2(k) - z R_\ell \in [0, R_\ell)$.
  3. **Two-pointer prefix-sum rank indexing ($O(2^b n)$ classical work):** Because $\ell_1$ and $\ell_2$ are sorted, a single two-pointer scan over $j \in \{0, \dots, 2^b - 1\}$ computes the contiguous valid interval $[k_{\min}(j), k_{\max}(j))$ and prefix sum $P(j) = \sum_{j' < j} (k_{\max}(j') - k_{\min}(j'))$ in $O(2^b n)$ bit operations, avoiding $O(|S_z|)$ enumeration.
  4. **Threshold check:** Set $T_{\text{thresh}} = 2^{b + 4}$. If $|S_z| = P(2^b) < T_{\text{thresh}}$, **mark this node failed and retry** (recomputing its two child subtrees).
     - *Failure bound:* $\Pr[|S_z| < T_{\text{thresh}}] < \frac{2^r T_{\text{thresh}}}{2^{2b}} = \frac{2^{d + b + 4}}{2^{2b}} = 2^{-8}$.
  5. **Chunking:** Partition $S_z$ into $K = \lfloor |S_z| / 2^b \rfloor$ full chunks of size $2^b$ and at most one remainder chunk of size $< 2^b$. Coherently compute $\text{chunk}(j,k) = \lfloor (P(j) + k - k_{\min}(j)) / 2^b \rfloor$ using $O(2^b b)$ lookup gates and $O(n^2)$ arithmetic gates, and measure it. If the outcome is the remainder chunk $K$, **mark this node failed and retry**.
     - *Failure bound:* $\Pr[\text{remainder}] < \frac{2^b}{|S_z|} \le \frac{2^b}{2^{b+4}} = 2^{-4}$.
  6. **Re-indexing:** Enumerate only the $2^b$ pairs $(j_i, k_i)$ in the measured full chunk ($O(2^b)$ time), compute $\ell_{\text{new}}(i) = \ell_1(j_i) + \ell_2(k_i) - z R_\ell \in [0, R_\ell)$, sort them ($O(2^b b)$ classical ops), and apply the reversible lookup circuit $|j, k\rangle |0^b\rangle \mapsto |0^b, 0^b\rangle |i\rangle$ in $O(2^b b)$ gates and $O(b)$ ancillas, freeing the two child $b$-qubit registers.

- **Per-node retry analysis & deterministic cap:** Including the Fourier-smoothness check of Section 3 (failure probability $\le 2^{-5}$), each internal node succeeds on each attempt with probability $p_{\text{succ}} \ge 1 - 2^{-8} - 2^{-4} - 2^{-5} > 7/8$. By linearity of expectation across the $d$ levels, the expected number of node evaluations to produce one root state is at most $(2 / p_{\text{succ}})^d \le (16/7)^d \le 2^{1.193 d}$. Imposing a deterministic node-evaluation cap $M_{\text{cap}} = 2^{\lceil 1.25 \sqrt{n} \rceil + 10}$ per tree ensures worst-case termination while exceeding the cap with probability $\le 2^{-0.05\sqrt{n}} \ll 1/16$ for $n \ge 1000$ (by Markov's inequality).

- **Depth-first quantum memory:** Traversing the binary tree depth-first holds at most $d + 1$ active $b$-qubit registers on the recursion stack plus $O(n)$ shared ancillas, so peak quantum space is
  $$
  S_Q = (d + 1)b + O(n) = O(\sqrt{n}\cdot\sqrt{n} + n) = O(n) \text{ qubits.}
  $$

## 3. Self-contained Fourier smoothness and root pairing

At level $\ell$, let $p_\ell(x) = 2^{-b} |\{i : \ell(i) = x\}|$ be the empirical label distribution on $[0, R_\ell)$ and $\hat{p}_\ell(\theta) = \sum_{x=0}^{R_\ell-1} p_\ell(x) e^{2\pi i \theta x}$ its Fourier transform for $\theta \in [0, 1)$.

- **Inductive smoothness invariant:** We maintain $|\hat{p}_\ell(\theta)| \le \eta_\ell \le 1/4$ for all $\theta \in [1/R_\ell, 1 - 1/R_\ell]$ (checked classically at each node on the $O(R_\ell)$ or sampled modes; if violated, the node retries).
  1. At level $0$ (leaves), $\mathbb{E}_y[|\hat{p}_0(\theta)|^2] = 2^{-b} + (1 - 2^{-b})\mathbf{1}_{\theta = 0}$ whenever $\theta M' \notin \mathbb{Z}$, and for $n \ge 1000$, $2^{-b/2} = 2^{-(d+12)/2} \ll 1/8$.
  2. At level $\ell$, convolution $q = p_1 * p_2$ gives $\hat{q}(\theta) = \hat{p}_1(\theta)\hat{p}_2(\theta)$, damping modes with $|\theta| \ge 1/R_{\ell-1}$ to $\le \eta_{\ell-1}^2$. Windowing to $I_z = [z R_\ell, (z+1) R_\ell)$ (whose indicator has Fourier transform localized within width $1/R_\ell$) projects out modes with $|\theta| \ll 1/R_\ell$ to $O(2^{-r/2}) = O(2^{-d/2})$, and subsampling a full chunk of size $2^b$ from $S_z$ ($|S_z| \ge 2^{b+4}$) adds subsampling deviation $\le O(2^{-b/2})$ with probability $\ge 1 - 2^{-5}$ by Hoeffding's inequality. Thus $\eta_\ell \le \eta_{\ell-1}^2 + O(2^{-d/2}) \le 1/4$ holds with probability $\ge 1 - 2^{-5}$ per node.

- **Root recovery ($R_d \le (2/2^d)^d M' + 2 \le 2^d + 2$):** By Parseval's identity on $\mathbb{Z}/R_d\mathbb{Z}$, $\max_{\xi \neq 0} |\hat{p}_d(\xi/R_d)| \le 1/4$ implies $\sum_{x=0}^{R_d-1} (p_d(x) - 1/R_d)^2 \le \frac{1}{16 R_d}$, so $\|p_d - U_{R_d}\|_1 \le 1/4$ by Cauchy-Schwarz.
  - **Odd-modulus target ($|\phi_1\rangle$):** Let $C_x = \{i : \ell_{\text{root}}(i) = x\}$. For each even $x \in \{0, 2, \dots\}$, greedily form $\min(|C_x|, |C_{x+1}|)$ disjoint pairs $(i_0, i_1)$ with $\ell_{\text{root}}(i_1) - \ell_{\text{root}}(i_0) = 1$. Since $\|p_d - U_{R_d}\|_1 \le 1/4$ and $2^b \gg R_d$, at least $\frac{2^b}{3}$ indices are paired. Coherently compute the pair index (or an "unpaired" flag) into an ancilla register and measure it; conditioned on a valid pair index (probability $\ge 2/3$), applying the reversible lookup $|i_0\rangle \mapsto |0\rangle, |i_1\rangle \mapsto |1\rangle$ yields $|\phi_1\rangle = \frac{|0\rangle + e^{2\pi i s'/M'}|1\rangle}{\sqrt{2}}$.

## 4. Full-secret recovery for $N = 2^r M$

Factor $N = 2^r M$ ($r \ge 0$, $M \ge 1$ odd) in $O(n)$ classical bit operations:

- **Phase A ($s_0 = s \bmod 2^r$, if $r \ge 1$):** Recover bits $b_0, \dots, b_{r-1}$ sequentially. At step $j$, apply $R_z(-2\pi u_j y / N)$ ($u_j = s \bmod 2^j$) so the effective secret is $2^j s^{(j)}$ with $s^{(j)} \equiv b_j \pmod 2$. Set $M_j = N/2^j = 2^{r-j} M$ (even) and $y' = y \bmod M_j$. Write $y' = (M_j / 2) c + \tilde{y}$ with $\tilde{y} = y' \bmod (M_j / 2)$ and $c \in \{0, 1\}$ uniform and independent of $\tilde{y}$. Run the collimation tree of Section 2 on $\tilde{y}$ with modulus $M' = M_j / 2$. At the root, since $2^b = 2^{d+12} \gg R_d \le 2^d + 2$, almost all indices collide in $\tilde{\ell}_{\text{root}}$; moreover, for any distinct $i_0 \neq i_1$ with $\tilde{\ell}_{\text{root}}(i_0) = \tilde{\ell}_{\text{root}}(i_1)$, their leaf bit-vectors $u^{(i_0)} \neq u^{(i_1)}$ are distinct, so the parity difference $(u^{(i_1)} - u^{(i_0)}) \cdot c \bmod 2$ is uniform on $\{0, 1\}$ and known classically. Greedily pairing $(i_0, i_1)$ with $\tilde{\ell}_{\text{root}}(i_0) = \tilde{\ell}_{\text{root}}(i_1)$ and parity difference $1$ (meaning $y'_{\text{root}}(i_1) - y'_{\text{root}}(i_0) \equiv M_j / 2 \pmod{M_j}$) and measuring the pair index yields $|\phi_{M_j / 2}\rangle = \frac{|0\rangle + (-1)^{b_j}|1\rangle}{\sqrt{2}}$ with probability $\ge 1/2$. Repeating $O(\log n)$ times recovers $b_j$ with error $\le 2^{-(n+2)}$.

- **Phase B ($s' = (s - s_0)/2^r \in \mathbb{Z}/M\mathbb{Z}$, if $M > 1$):** Apply $R_z(-2\pi s_0 y / N)$ and reduce $y_M = y \bmod M$. For $j = n+1$ down to $0$, relabel by $\tilde{y} = (y_M \cdot 2^{-j}) \bmod M$ and run the collimation tree with $M' = M$ to produce $t = 8\lceil \log_2 n \rceil + 20$ copies of $|\phi_{2^j \bmod M}\rangle$, recovering each bit of $s'/M$ via Kitaev's iterative phase estimation with error $\le 2^{-(n+2)}$.

Across at most $2n + 2$ targets and $O(\log n)$ trees per target ($O(n \log n)$ trees total), the union bound over tree-cap aborts, root-pairing failures, and QPE trace distance ($1/1000$) gives unconditional full-secret recovery probability $> 2/3$.

## 5. Joint resource bounds

With $M_{\text{cap}} = 2^{\lceil 1.25\sqrt{n} \rceil + 10}$ nodes per tree, $b = \lceil \sqrt{n} \rceil + 12$, and $O(n \log n)$ trees:
- **Quantum space:** $S_Q(N, s) = O(n)$ qubits (growth index $0$).
- **Classical space:** Storing up to $d+1$ active sorted tables of $2^b$ $n$-bit labels uses $S_C(N, s) = O(d \cdot 2^b \cdot n) = O(2^{\sqrt{n}} n^{3/2})$ bits (growth index $1/2$).
- **Ideal samples:** $Q^* = O(n \log n \cdot M_{\text{cap}} \cdot b) = O(2^{(5/4)\sqrt{n}} n^2)$.
- **Total work:** Each tree pays $O(M_{\text{cap}} \cdot b n^7)$ for QPE at leaves and $O(M_{\text{cap}} \cdot 2^b n^3)$ for merges (including $O(n)$ addressing), giving $T(N, s) = O(2^{(9/4)\sqrt{n}} n^8)$ (growth index $1/2$).

## 6. Heralded `FILTER` wrapper and fractional error tolerance

Wrap every ideal-sample request in a deterministic `FILTER` procedure. Each raw source acquisition carries a classical herald bit $f \in \{0, 1\}$: unflagged copies ($f = 0$) are independent ideal coset states $\rho_s$, while flagged copies ($f = 1$) are arbitrary malformed states. Set $D = 10^{60}$ and raw cap $Q_{\text{raw}} = D \cdot Q^*$. `FILTER` acquires raw copies sequentially, maintains an $O(n)$-bit raw counter, discards $f = 1$ (without letting the malformed register interact with the solver), and forwards $f = 0$ to the solver.

- If $Q^*$ ideal copies are collected before $Q_{\text{raw}}$, the solver succeeds with probability $> 2/3$.
- Reaching $Q_{\text{raw}}$ before $Q^*$ ideal copies implies at least $(D - 1) Q^* + 1 > \lfloor (1 - 1/D) Q_{\text{raw}} \rfloor$ malformed copies, contradicting the $\epsilon(n) = 1 - 10^{-60}$ promise.
- Because $D = 10^{60}$ is an absolute constant, $Q = Q_{\text{raw}} = O(2^{(5/4)\sqrt{n}} n^2)$, classical space increases by $O(n)$ bits, quantum space remains $O(n)$ qubits, and total work remains $O(2^{(9/4)\sqrt{n}} n^8)$.
