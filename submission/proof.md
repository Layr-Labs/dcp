# SUBQUAD-SUBGRID-EH-MIX: Subquadratic Classical-Space, Linear Quantum-Space Subgrid Algorithm with Full Adaptive Spectral Tolerance

This document specifies and proves the joint correctness, worst-case branchwise resource bounds, and full fractional error-tolerance guarantee ($\epsilon(n) = 1$) of a single uniform algorithm **SUBQUAD-SUBGRID-EH-MIX** for the Dihedral Coset Problem (DCP) in the challenge model `dcp-uniform-clifford-t-bit-operations-v1` under the Adaptive Spectral Channel Model.

For every integer $N \ge 2$, every secret $s \in \mathbb{Z}/N\mathbb{Z}$ ($n = \lceil \log_2 N \rceil$), and every allowed provider in the Adaptive Spectral Channel Model (including up to $100\%$ adaptively chosen, entangled, unheralded malformed deliveries supported on $V_s$ with uniform nonzero Fourier character gap $2^{-10}$, as well as the clean independent ideal source), the algorithm recovers the entire $s$ with unconditional probability strictly greater than $3/4$ (hence at least $2/3$), with deterministic worst-case branchwise bounds:

$$
T(N,s) = O\!\left(2^{n - 3n^{3/4}}\right),\qquad
S_C(N,s) = O(n^{3/2}),\qquad
S_Q(N,s) = O(n),\qquad
Q(N,s) = O\!\left(2^{n - 3n^{3/4}}\right),
$$

exact growth indices $g(B_T) = 1$, $g(B_C) = 0$, $g(B_Q) = 0$, $g(B_{\mathrm{samples}}) = 1$, and fractional error tolerance $\epsilon(n) = 1$. All hidden constants are absolute and independent of $N$, $s$, the provider strategy, and measurement outcomes.

---

## 1. Error Model, Notation, and Conventions

- $N \ge 2$ is given in binary, and $n = \lceil \log_2 N \rceil \ge 1$, so $2^{n-1} < N \le 2^n$.
- $\omega = e^{2\pi i / N}$.
- Following the exact Adaptive Spectral Channel Model convention:
  $$
  |\chi_k\rangle = \frac{1}{\sqrt{N}} \sum_{y=0}^{N-1} \omega^{ky} |y\rangle, \qquad
  |\phi_k(s)\rangle = \frac{|0\rangle + \omega^{-ks}|1\rangle}{\sqrt{2}}, \qquad
  |v_k(s)\rangle = |\phi_k(s)\rangle \otimes |\chi_k\rangle,
  $$
  and $V_s = \operatorname{span}\{|v_k(s)\rangle : k \in \{0, \dots, N-1\}\}$.
- **Adaptive spectral channel model ($\epsilon(n) = 1$):** Before each acquisition the provider may process or measure its private quantum memory and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records, and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory the output copy marginal $\sigma_\tau$ is supported on $V_s$, and its diagonal law $p_\tau(k) = \langle v_k(s)|\sigma_\tau|v_k(s)\rangle$ satisfies
  $$
  \left|\sum_{k=0}^{N-1} p_\tau(k)\,\omega^{jk}\right| \le 1 - 2^{-10}
  $$
  simultaneously for every nonzero character $j \not\equiv 0 \pmod N$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. The clean ideal state $\rho_s$ has uniform diagonal law $p(k) = 1/N$, for which every nonzero Fourier coefficient is $0 \le 1 - 2^{-10}$, so clean deliveries satisfy the same spectral gap condition.
- For $x \in \mathbb{Z}$, write $x \bmod^* N$ for the unique signed residue in $(-N/2, N/2]$ congruent to $x$ modulo $N$.
- For $x \in \mathbb{R}$, write $\|x\|_{\mathbb{R}/\mathbb{Z}} = \min_{z \in \mathbb{Z}} |x - z| \in [0, 1/2]$.
- The modular-subtraction unitary $U_{-c}$ (acting as $|y\rangle \mapsto |(y-c)\bmod N\rangle$ for $y < N$, and as the identity for $y \ge N$) satisfies
  $$
  U_{-c}|\chi_k\rangle = \frac{1}{\sqrt{N}} \sum_{y=0}^{N-1} \omega^{ky} |(y-c)\bmod N\rangle = \omega^{kc}|\chi_k\rangle.
  $$
  Hence controlled-$U_{-s_{\mathrm{est}}}$ (conditioned on qubit $0$ being $|1\rangle$) maps $|v_k(s)\rangle \mapsto |v_k(\delta)\rangle$ with $\delta = (s - s_{\mathrm{est}}) \bmod N$, leaving $k$ unchanged and mapping $V_s$ unitarily onto $V_\delta$.
- Exact integer rounding $\operatorname{round}(a/b) = \lfloor (2a + b)/(2b) \rfloor$ for $a \in \mathbb{Z}, b \ge 1$ satisfies $|\operatorname{round}(a/b) - a/b| \le 1/2$ and is computed by exact integer division.

---

## 2. Algorithm Specification

Set the absolute threshold $n_0 = 2^{20} = 1{,}048{,}576$. For **every** $n \ge 1$ define the mixing block width and Kitaev parameters:
$$
w = 2048(3n + 100), \qquad L_{\mathrm{kit}} = n + 2, \qquad R_{\mathrm{kit}} = 1600(n + 30).
$$

### 2.1 Subroutines

#### Subroutine A: Controlled modular arithmetic (linear space)
For $c \in \{0, \dots, N-1\}$, define the permutation $f_c(y) = (y + c)\bmod N$ for $y < N$ and $f_c(y) = y$ for $y \ge N$ (and similarly $f_{-c}(y) = (y - c)\bmod N$ for $y < N$, identity for $y \ge N$). Using ripple-carry arithmetic/comparison on $n+1$ bits, computing $f_{\pm c}$ into a fresh register, swapping, and uncomputing via $f_{\mp c}$ yields an exact (singly- or doubly-) controlled $U_{\pm c}$ over Clifford+T (with exact constant-size Toffoli decomposition) using $O(n)$ gates, $O(n)$ qubits (uncomputed back to $|0\rangle$), and $O(n)$ classical bits to stream gates without buffering. Modular addition/subtraction mod $M = 2^b$ or $G = 2^g$ drops the final carry and uses $O(b)$ or $O(g)$ gates and ancillas.

#### Subroutine B: Non-destructive Kitaev bit-by-bit phase estimation on $U_{-c_j}$
Given an $n$-qubit register holding $|\chi_k\rangle$ ($k \in \{0, \dots, N-1\}$), output $\hat{k} \in \{0, \dots, N-1\}$ while leaving $|\chi_k\rangle$ unchanged:

1. Maintain an exact dyadic accumulator $\beta_{\mathrm{curr}} \in [0, 1)$ of denominator $2^{L_{\mathrm{kit}} + 2 - j}$ (at most $2^{n+4}$, stored as an $(n+4)$-bit integer).
2. Loop $j = L_{\mathrm{kit}} - 1, L_{\mathrm{kit}} - 2, \dots, 0$:
   - Compute $c_j = 2^j \bmod N$ via binary exponentiation in $O(n^2 \log n)$ bit operations and $O(n)$ classical bits.
   - Run $R_{\mathrm{kit}}$ independent cosine tests (ancilla $|0\rangle \xrightarrow{H} \xrightarrow{\mathrm{ctrl}\text{-}U_{-c_j}} \xrightarrow{H}$ measure, discard ancilla), obtaining count $C_{\mathrm{cos}}$ of outcome $0$ and $\hat{c} = 2 C_{\mathrm{cos}}/R_{\mathrm{kit}} - 1$.
   - Run $R_{\mathrm{kit}}$ independent sine tests (ancilla $|0\rangle \xrightarrow{H} \xrightarrow{\mathrm{ctrl}\text{-}U_{-c_j}} \xrightarrow{S^\dagger} \xrightarrow{H}$ measure, discard ancilla), obtaining count $C_{\mathrm{sin}}$ of outcome $0$ and $\hat{s} = 2 C_{\mathrm{sin}}/R_{\mathrm{kit}} - 1$.
   - Compute the rational octant estimate $q_j \in \{0, \dots, 7\}$ using exact integer comparisons on $a = |2 C_{\mathrm{cos}} - R_{\mathrm{kit}}|$ and $b_{\mathrm{sin}} = |2 C_{\mathrm{sin}} - R_{\mathrm{kit}}|$:
     - If $12 b_{\mathrm{sin}} \le 5 a$: $q_j = 0$ if $\hat{c} \ge 0$, else $q_j = 4$.
     - Else if $12 a \le 5 b_{\mathrm{sin}}$: $q_j = 2$ if $\hat{s} \ge 0$, else $q_j = 6$.
     - Else: $q_j = 1$ if $(\hat{c} \ge 0, \hat{s} \ge 0)$; $3$ if $(\hat{c} < 0, \hat{s} \ge 0)$; $5$ if $(\hat{c} < 0, \hat{s} < 0)$; $7$ if $(\hat{c} \ge 0, \hat{s} < 0)$.
   - If $j = L_{\mathrm{kit}} - 1$, set $\beta_{\mathrm{curr}} = q_j / 8$. Else pick the unique $z_j \in \{0, 1\}$ minimizing $\|(z_j + \beta_{\mathrm{curr}})/2 - q_j/8\|_{\mathbb{R}/\mathbb{Z}}$, and update $\beta_{\mathrm{curr}} \leftarrow (z_j + \beta_{\mathrm{curr}})/2$.
3. Output $\hat{k} = \operatorname{round}(\beta_{\mathrm{curr}} N) \bmod N$.

#### Subroutine M: `COHERENT-ERASE-MIX(s_est)` (zero-leakage coherent erasure mixer)
Given a shift estimate $s_{\mathrm{est}} \in \{0, \dots, N-1\}$, consume **exactly** $w = 2048(3n+100)$ raw source deliveries and output one classical label $K_{\mathrm{acc}} \in \{0, \dots, N-1\}$ paired with one single-qubit phase register $A$:

1. Allocate one phase accumulator qubit $A$ initialized to $|+\rangle = |\phi_0(\delta)\rangle$ and one $n$-qubit quantum register $R_K$ initialized to $|0^n\rangle$.
2. Loop $t = 1, \dots, w$:
   - Acquire raw copy $t$, apply controlled-$U_{-s_{\mathrm{est}}}$, run Subroutine B on its $n$-qubit second register to obtain $k_t \in \{0, \dots, N-1\}$, and discard the second register. Let $B_t$ be qubit $0$ of copy $t$.
   - Prepare one fresh ancilla qubit $C_t = |+\rangle = (|0\rangle + |1\rangle)/\sqrt{2}$.
   - Apply $\mathrm{Toffoli}(\text{ctrl}_1 = C_t, \text{ctrl}_2 = A, \text{target} = B_t)$.
   - Apply doubly-controlled modular addition $U_{+k_t}$ to $R_K$ conditioned on $(C_t = |1\rangle, B_t = |0\rangle)$, and doubly-controlled modular subtraction $U_{-k_t}$ to $R_K$ conditioned on $(C_t = |1\rangle, B_t = |1\rangle)$ (using Subroutine A with $O(n)$ gates and reusable clean ancillas).
   - **Discard (trace out) both $C_t$ and $B_t$ without measuring them.**
3. **Only after all $w$ acquisitions complete**, measure $R_K$ once in the computational basis to obtain $K_{\mathrm{acc}} \in \{0, \dots, N-1\}$. (If the measured value is $\ge N$, which has probability $0$ on the clean/spectral model, set $K_{\mathrm{acc}} \leftarrow 0$.) Return $(K_{\mathrm{acc}}, A)$.

Notice the critical structural property: **zero sign or erasure outcomes are ever measured during the $w$-copy acquisition loop.**

#### Subroutine C: Preparation of two-register QFT phase states $|\psi_G^-(a)\rangle \otimes |\psi_M^-\rangle$
For any integer $a \in \{0, \dots, K - 1\}$, define
$$
|\psi_G^-(a)\rangle = \frac{1}{\sqrt{G}} \sum_{y=0}^{G-1} e^{-2\pi i a y / G} |y\rangle
= \bigotimes_{j=0}^{g-1} \frac{|0\rangle + e^{-2\pi i a 2^j / G}|1\rangle}{\sqrt{2}},
\qquad
|\psi_M^-\rangle = \frac{1}{\sqrt{M}} \sum_{z=0}^{M-1} e^{-2\pi i z / M}|z\rangle
= \bigotimes_{j=0}^{b-1} \frac{|0\rangle + e^{-2\pi i 2^j / M}|1\rangle}{\sqrt{2}}.
$$
Prepare an approximation on $g + b$ fresh qubits:
1. Apply $H$ to all $g + b$ qubits.
2. On $|\psi_M^-\rangle$: apply $I$ for $j \in \{0, \dots, b - \ell_{\max} - 2\}$; for the remaining $\ell_{\max} + 1$ qubits $j \in \{b - \ell_{\max} - 1, \dots, b - 1\}$, apply a Clifford+T approximation to $P(-2\pi / 2^{b-j})$ to operator-norm error at most $\varepsilon_{\mathrm{rot}}$.
3. On $|\psi_G^-(a)\rangle$: apply $I$ for $j \in \{0, \dots, b - \ell_{\max} - 2\}$; for the remaining $(g - b) + \ell_{\max} + 1$ qubits $j \in \{b - \ell_{\max} - 1, \dots, g - 1\}$, compute $a_j = (a \cdot 2^j) \bmod G$ and apply a Clifford+T approximation to $P(-2\pi a_j / G)$ to operator-norm error at most $\varepsilon_{\mathrm{rot}}$.

Each nontrivial phase gate is synthesized by recursive Solovay–Kitaev (Kitaev–Shen–Vyalyi 2002; Dawson–Nielsen 2006, Theorem 1) over the single-qubit Clifford+T group (fixed constant-size $\varepsilon_0$-net) at recursion depth $O(\log\log(1/\varepsilon_{\mathrm{rot}})) = O(\log\log n)$, evaluating target trigonometric values to $O(\log n)$ bits of precision and streaming the $O(\log^{3.97}(1/\varepsilon_{\mathrm{rot}})) = O(\log^4 n)$ emitted gates directly without buffering. Classical workspace is $O(\log^2 n) = o(n)$ bits; total work per subgrid is $O(\operatorname{polylog} n)$.

#### Subroutine D: Subgrid-interleaved search $\mathrm{SubgridSearch}(s_{\mathrm{est}}, D)$
Given $s_{\mathrm{est}} \in \{0, \dots, N-1\}$ and $D \ge 1$ with $M D \le N$:

For $a = 0, 1, \dots, K - 1$:
1. **Sample collection:** Set $\mathrm{cnt} = 0$. Allocate an $m$-qubit phase register $P = (P_1, \dots, P_m)$ and an array $r[1..m]$ of $b$-bit integers. Loop $q = 1, \dots, Q_{\mathrm{sub}}$:
   - If $\mathrm{cnt} = m$, exit the loop.
   - Call $(K_{\mathrm{acc}}, A) \leftarrow \mathrm{COHERENT\text{-}ERASE\text{-}MIX}(s_{\mathrm{est}})$ (acquiring $w$ raw source copies).
   - Compute $(\mathrm{quot}, \mathrm{rem}) = \operatorname{divmod}(K_{\mathrm{acc}}, D)$.
   - If $\mathrm{rem} = 0$ and $\mathrm{quot} < M$: increment $\mathrm{cnt}$, store $r[\mathrm{cnt}] = \mathrm{quot}$, and move qubit $A$ into slot $P_{\mathrm{cnt}}$.
   - Else: discard qubit $A$.
   After the $q$-loop finishes, if $\mathrm{cnt} < m$, discard the $\mathrm{cnt}$ kept qubits, abort the entire algorithm, and output $0$.
2. **Prepare phase ancillas:** Run Subroutine C to prepare $|\psi_G^-(a)\rangle \otimes |\psi_M^-\rangle$ on $g + b$ fresh qubits.
3. **Interleaved projective tests:** For $t = 0, 1, \dots, M - 1$, let $u_t = a + tK \in \{0, \dots, G - 1\}$:
   - **Apply $U_{u_t}$:** For $i = 1, \dots, m$, compute $w_i = (t \cdot r[i]) \bmod M$; apply controlled addition of $r[i] \bmod G$ into $|\psi_G^-(a)\rangle$ conditioned on $P_i = |1\rangle$; and apply controlled addition of $w_i \bmod M$ into $|\psi_M^-\rangle$ conditioned on $P_i = |1\rangle$.
   - Apply $H^{\otimes m}$ to $P$.
   - **Projective $\{|0^m\rangle\langle 0^m|, I - |0^m\rangle\langle 0^m|\}$ measurement:** Compute $f = \bigvee_{i=1}^m P_i$ reversibly into one flag qubit using $m - 1$ clean temporary ancillas, measure the flag qubit, and uncompute the $m - 1$ temporaries back to $|0\rangle$.
   - If flag $= 0$: discard $P$, $|\psi_G^-(a)\rangle$, $|\psi_M^-\rangle$, and **return $u_t$**.
   - If flag $= 1$: apply $H^{\otimes m}$ to $P$, apply $U_{u_t}^\dagger$ (for $i = m, \dots, 1$, controlled subtraction of $w_i \bmod M$ from $|\psi_M^-\rangle$ and $r[i] \bmod G$ from $|\psi_G^-(a)\rangle$), and continue to $t + 1$.
4. If all $M$ tests returned flag $1$, discard $P$, $|\psi_G^-(a)\rangle$, $|\psi_M^-\rangle$, and continue to $a + 1$.

If no subgrid returns a value, abort the algorithm and output $0$.

#### Subroutine X: `MIXED-X-TEST(t)`
Given candidate $t \in \{0, \dots, N-1\}$: call $(K_{\mathrm{acc}}, A) \leftarrow \mathrm{COHERENT\text{-}ERASE\text{-}MIX}(t)$, apply $H$ to qubit $A$, measure in the computational basis, discard $A$, and return the bit outcome.

### 2.2 Finite branch ($n < n_0 = 2^{20}$)

For $t = 0, \dots, N - 1$, run `MIXED-X-TEST(t)` $k_{\mathrm{base}} = n + 4$ times. If all $k_{\mathrm{base}}$ outcomes are $0$, output $t$ and halt. If no candidate passes, output $0$. (All resources are bounded by absolute constants $O(1)$ since $N \le 2^{2^{20} - 1}$.)

### 2.3 Main branch ($n \ge n_0 = 2^{20}$)

Compute the exact integer parameters (where $\lfloor n^{3/4} \rfloor$ is computed by exact integer binary search for the largest integer $x$ with $x^4 \le n^3$):
- $b = 4\lfloor n^{3/4}\rfloor$ (since $n^{1/4} \ge 32$ for $n \ge 2^{20}$, we have $131{,}072 \le b \le 4 n^{3/4} \le n/8$, $b > 4n^{3/4} - 4$, and $b^2 \le 16 n^{3/2}$).
- $M = 2^b$, $m = 48b$ (note $m \le 192 n^{3/4} \le 6n = O(n)$).
- $g = b + \lceil\log_2(256m)\rceil$, $G = 2^g$, $K = 2^{g-b}$ (so $G = KM$ and $256m \le K < 512m$).
- $J_{\max} = \lceil n / (b - 3) \rceil + 1$.
- $Q_{\mathrm{sub}} = \lceil 2mN/M \rceil$, $k_{\mathrm{fin}} = b + 10$.
- $\ell_{\max} = \lceil\log_2(n^2)\rceil + 26$, $\varepsilon_{\mathrm{rot}} = 2^{-24} n^{-2}$.

Since $b \ge 131{,}072$ and $2\ell_{\max} + 4 \le 4\log_2 n + 58 \le 138$ at $n = 2^{20}$ (and $4n^{3/4} - 4 - 4\log_2 n - 58$ is strictly increasing for $n \ge 2^{20}$), we have $2\ell_{\max} + 4 \le b$, i.e., $(g - b) + 2\ell_{\max} + 4 \le g$ for all $n \ge 2^{20}$.

Execute:
1. **Stage 0:** Call $u_0 \leftarrow \mathrm{SubgridSearch}(0, 1)$ (abort with $0$ if it fails). Set $s_{\mathrm{est}} \leftarrow \operatorname{round}(u_0 N / G) \bmod N$, $R \leftarrow \lfloor N/M \rfloor$, $j \leftarrow 1$.
2. **Iterative contraction:** While $R \ge M/4$ and $j < J_{\max}$:
   - Set $D \leftarrow \lfloor N/(4R) \rfloor$.
   - Call $u_j \leftarrow \mathrm{SubgridSearch}(s_{\mathrm{est}}, D)$ (abort with $0$ if it fails).
   - Let $\tilde{u}_j = u_j$ if $2u_j \le G$, else $\tilde{u}_j = u_j - G$.
   - Set $\mathrm{step} \leftarrow \operatorname{round}(\tilde{u}_j N / (GD))$, $s_{\mathrm{est}} \leftarrow (s_{\mathrm{est}} + \mathrm{step}) \bmod N$, $R \leftarrow \lfloor 3R/M \rfloor + 1$, $j \leftarrow j + 1$.
3. **Final exhaustive stage:** For each integer $d \in \{-R, \dots, R\}$, set $t = (s_{\mathrm{est}} + d) \bmod N$ and run `MIXED-X-TEST(t)` $k_{\mathrm{fin}} = b + 10$ times. If all $k_{\mathrm{fin}}$ outcomes are $0$, output $t$ and halt. If no candidate passes, output $0$.

---

## 3. Adaptive Spectral Coupling (`COHERENT-ERASE-MIX`)

### Lemma 3.1 (Kitaev QPE error and diagonal Kraus form for all $n \ge 1$)
For every $N \ge 2$ ($n = \lceil\log_2 N\rceil \ge 1$) and every $k \in \{0, \dots, N-1\}$, Subroutine B applied to $|\chi_k\rangle$ outputs $\hat{k} = k$ with probability at least $1 - 2^{-3n - 80}$, and every transcript Kraus operator $K_\tau$ of Subroutine B is diagonal in $\{|\chi_k\rangle\}$.

*Proof.* Controlled-$U_{-c_j}$ acts diagonally on $|\chi_k\rangle$ with eigenvalue $\omega^{k c_j} = e^{i\phi_j}$ ($\phi_j = 2\pi(2^j k/N)\bmod 2\pi$), so every transcript $\tau$ yields a Kraus operator $K_\tau = \sum_k \lambda_{\tau,k}|\chi_k\rangle\langle\chi_k|$ diagonal in $\{|\chi_k\rangle\}$ with $\sum_\tau |\lambda_{\tau,k}|^2 = 1$ and $\sum_{\tau:\hat{k}(\tau)=k} |\lambda_{\tau,k}|^2 = \Pr[\hat{k} = k \mid |\chi_k\rangle]$.

For each level $j$, cosine tests output $0$ with probability $(1+\cos\phi_j)/2$ and sine tests output $0$ with probability $(1+\sin\phi_j)/2$. By Hoeffding's inequality, $\Pr[|\hat{c} - \cos\phi_j| \ge 1/16] \le 2\exp(-R_{\mathrm{kit}}/512)$, and identically for $\hat{s}$. With $R_{\mathrm{kit}} = 1600(n+30)$, $R_{\mathrm{kit}}/512 = 3.125(n+30)$ and $3.125/\ln 2 > 4.5$, so the union bound over all $2L_{\mathrm{kit}} = 2(n+2)$ estimates gives failure probability at most
$$
4(n+2)\exp(-3.125(n+30)) < 4(n+2)\cdot 2^{-4.5(n+30)} \le 2^{-3n - 80}
$$
for all $n \ge 1$ (at $n = 1$: $12 \cdot 2^{-139.5} < 2^{-135} \ll 2^{-83}$).

On the good event $|\hat{c} - \cos\phi_j| < 1/16$ and $|\hat{s} - \sin\phi_j| < 1/16$ for all $j$, the vector error is $< \sqrt{2}/16$ (angle error $< \arcsin(\sqrt{2}/16)/(2\pi) < 0.015$ turns), the rational slope $5/12$ satisfies $|5/12 - (\sqrt{2}-1)| < 0.0025$ (angle error $< |\arctan(5/12)-\pi/8|/(2\pi) < 0.001$ turns), and rounding to the nearest octant center adds $\le 0.0625$ turns, giving $\|q_j/8 - 2^j(k/N)\|_{\mathbb{R}/\mathbb{Z}} < 0.0785 < 1/8$.

By backward induction on $j = L_{\mathrm{kit}}-1, \dots, 0$, $\|\beta_{\mathrm{curr}} - 2^j(k/N)\|_{\mathbb{R}/\mathbb{Z}} < 2^{-(L_{\mathrm{kit}}+2-j)}$:
- Base ($j = L_{\mathrm{kit}}-1$): error $< 1/8 = 2^{-3}$.
- Step ($j+1 \to j$): with $\theta = 2^j(k/N)\bmod 1$ and $\|\beta_{\mathrm{old}} - 2\theta\|_{\mathbb{R}/\mathbb{Z}} < \varepsilon_{j+1} = 2^{-(L_{\mathrm{kit}}+1-j)} \le 1/8$, the two candidates $\alpha_z = (z+\beta_{\mathrm{old}})/2$ satisfy $\|\alpha_{z^*} - \theta\|_{\mathbb{R}/\mathbb{Z}} < \varepsilon_{j+1}/2 \le 1/16$ and $\|\alpha_{1-z^*} - \theta\|_{\mathbb{R}/\mathbb{Z}} > 7/16$. Hence $\|\alpha_{z^*} - q_j/8\|_{\mathbb{R}/\mathbb{Z}} < 3/16 < 5/16 < \|\alpha_{1-z^*} - q_j/8\|_{\mathbb{R}/\mathbb{Z}}$, so $z^*$ is always selected and the error halves.

At $j = 0$, $\|\beta_{\mathrm{curr}} - k/N\|_{\mathbb{R}/\mathbb{Z}} < 2^{-(n+4)} < 1/(2N)$, so $\operatorname{round}(\beta_{\mathrm{curr}} N)\bmod N = k$. $\square$

### Lemma 3.2 (Diagonal-Kraus coupling of one probed copy)
Let $\delta = (s - s_{\mathrm{est}})\bmod N$. Suppose a provider channel outputs a copy register $C$ and arbitrary private memory $E$ such that the marginal $\sigma_C$ is supported on $V_s$. Apply controlled-$U_{-s_{\mathrm{est}}}$ to $C$, run Subroutine B on register 2 of $C$ (yielding classical outcome $\hat{k}$), and trace out register 2. Then the joint output state of $(\hat{k}, \text{qubit } 1, E)$ is within trace distance at most $2^{-3n - 80}$ of the ideal measured state
$$
\sum_{k=0}^{N-1} |k\rangle\langle k| \otimes |\phi_k(\delta)\rangle\langle\phi_k(\delta)| \otimes \tilde{\rho}_{E,k},
$$
where $\tilde{\rho}_{E,k} = \langle v_k(s)|\rho_{CE}|v_k(s)\rangle$ has $\operatorname{tr}(\tilde{\rho}_{E,k}) = p(k) = \langle v_k(s)|\sigma_C|v_k(s)\rangle$.

*Proof.* Purify $\rho_{CE}$ to $|\Psi\rangle = \sum_k |\phi_k(\delta)\rangle|\chi_k\rangle|e_k\rangle_{EE'}$ (after controlled-$U_{-s_{\mathrm{est}}}$), where $\langle e_k|e_k\rangle = p(k)$ and $\operatorname{tr}_{E'}(|e_k\rangle\langle e_k|) = \tilde{\rho}_{E,k}$. Apply the Stinespring dilation $V = \sum_\tau |\tau\rangle_T \otimes K_\tau$ of Subroutine B to register 2:
$$
V|\Psi\rangle = \sum_k |\phi_k(\delta)\rangle|\chi_k\rangle|e_k\rangle_{EE'} \otimes |g_k\rangle_T,
\qquad |g_k\rangle_T = \sum_\tau \lambda_{\tau,k}|\tau\rangle_T.
$$
Because $\{|\chi_k\rangle\}$ is orthonormal, tracing out register 2 and $E'$ eliminates **all** cross-terms $k \ne k'$ identically, giving
$$
\rho_{\hat{k},1,E} = \sum_k \mathcal{D}_{\hat{k}}\!\left(|g_k\rangle\langle g_k|\right) \otimes |\phi_k(\delta)\rangle\langle\phi_k(\delta)| \otimes \tilde{\rho}_{E,k},
$$
where $\mathcal{D}_{\hat{k}}$ measures $\hat{k}(\tau)$ and discards the remainder of $T$. By Lemma 3.1, the classical distribution $\mathcal{D}_{\hat{k}}(|g_k\rangle\langle g_k|)$ satisfies $\Pr[\hat{k} \ne k \mid k] \le 2^{-3n - 80}$, so its total variation distance from $|k\rangle\langle k|$ is at most $2^{-3n - 80}$. Averaging over $k$ with weights $p(k)$ gives trace distance at most $2^{-3n - 80}$. $\square$

### Lemma 3.3 (Coherent erasure update identity)
For any $\delta \in \mathbb{Z}/N\mathbb{Z}$ and any $a, k \in \mathbb{Z}/N\mathbb{Z}$, applying steps 2–5 of Subroutine M (`COHERENT-ERASE-MIX`) to $(|\phi_a(\delta)\rangle_A |a\rangle_{R_K}) \otimes |\phi_k(\delta)\rangle_{B_t}$ (i.e., preparing $C_t = |+\rangle$, applying $\mathrm{Toffoli}(C_t, A, B_t)$, applying doubly-controlled $U_{+k}$ on $(C_t, B_t) = (1, 0)$ and $U_{-k}$ on $(C_t, B_t) = (1, 1)$ to $R_K$, and tracing out $(C_t, B_t)$) yields the exact classical-quantum mixture
$$
\frac{1}{2}\,|\phi_a(\delta)\rangle\langle\phi_a(\delta)| \otimes |a\rangle\langle a|
+ \frac{1}{4}\,|\phi_{a+k}(\delta)\rangle\langle\phi_{a+k}(\delta)| \otimes |(a+k)\bmod N\rangle\langle(a+k)\bmod N|
+ \frac{1}{4}\,|\phi_{a-k}(\delta)\rangle\langle\phi_{a-k}(\delta)| \otimes |(a-k)\bmod N\rangle\langle(a-k)\bmod N|.
$$

*Proof.* Set $\alpha = \omega^{-a\delta}$ and $\beta = \omega^{-k\delta}$. Before the Toffoli gate, the state on $(A, R_K, C_t, B_t)$ is
$$
\frac{1}{2\sqrt{2}}\Bigl(|0,a\rangle + \alpha|1,a\rangle\Bigr)\Bigl(|0,0\rangle + \beta|0,1\rangle + |1,0\rangle + \beta|1,1\rangle\Bigr).
$$
After $\mathrm{Toffoli}(C_t, A, B_t)$ and the doubly-controlled shifts on $R_K$, grouping by the four orthogonal basis states of $(C_t, B_t)$ gives:
- On $|0, 0\rangle_{C_t,B_t}$: $\frac{1}{2\sqrt{2}}(|0\rangle + \alpha|1\rangle)_A |a\rangle_{R_K} = \frac{1}{2}|\phi_a(\delta)\rangle_A |a\rangle_{R_K}$.
- On $|0, 1\rangle_{C_t,B_t}$: $\frac{\beta}{2\sqrt{2}}(|0\rangle + \alpha|1\rangle)_A |a\rangle_{R_K} = \frac{\beta}{2}|\phi_a(\delta)\rangle_A |a\rangle_{R_K}$.
- On $|1, 0\rangle_{C_t,B_t}$: $\frac{1}{2\sqrt{2}}(|0\rangle + \alpha\beta|1\rangle)_A |(a+k)\bmod N\rangle_{R_K} = \frac{1}{2}|\phi_{a+k}(\delta)\rangle_A |(a+k)\bmod N\rangle_{R_K}$.
- On $|1, 1\rangle_{C_t,B_t}$: $\frac{\beta}{2\sqrt{2}}(|0\rangle + \alpha\beta^*|1\rangle)_A |(a-k)\bmod N\rangle_{R_K} = \frac{\beta}{2}|\phi_{a-k}(\delta)\rangle_A |(a-k)\bmod N\rangle_{R_K}$.

Tracing out $(C_t, B_t)$ sums the outer products of the four orthogonal branches (noting $|\beta|^2 = 1$), yielding weight $\frac{1}{4} + \frac{1}{4} = \frac{1}{2}$ on $a$, $\frac{1}{4}$ on $(a+k)\bmod N$, and $\frac{1}{4}$ on $(a-k)\bmod N$. $\square$

### Theorem 3.4 (Adaptive coupling for `COHERENT-ERASE-MIX`)
For every $n \ge 1$, every $s_{\mathrm{est}} \in \mathbb{Z}/N\mathbb{Z}$, and every allowed provider history $\mathcal{H}_0$ immediately preceding a call to `COHERENT-ERASE-MIX(s_est)`, let $\delta = (s - s_{\mathrm{est}})\bmod N$. The marginal output state of $(K_{\mathrm{acc}}, A)$ conditioned on $\mathcal{H}_0$ is within trace distance at most
$$
\delta_{\mathrm{mix}} = w \cdot 2^{-3n - 80} + 2^{-3n - 140} \le 2^{-2n - 60}
$$
of the ideal product state
$$
\frac{1}{N} \sum_{k=0}^{N-1} |k\rangle\langle k| \otimes |\phi_k(\delta)\rangle\langle\phi_k(\delta)|.
$$
Consequently, across any sequential execution making at most $Q_{\mathrm{log}}$ calls to `COHERENT-ERASE-MIX` (where each subsequent call receives an independent provider memory transition following the previous output), the joint distribution of all $Q_{\mathrm{log}}$ logical outputs $(K_{\mathrm{acc}}^{(i)}, A^{(i)})$ is within trace distance at most $Q_{\mathrm{log}} \cdot \delta_{\mathrm{mix}}$ of $Q_{\mathrm{log}}$ independent ideal pairs with $K_{\mathrm{acc}}^{(i)} \sim \mathrm{Unif}(\mathbb{Z}/N\mathbb{Z})$ and $A^{(i)} = |\phi_{K_{\mathrm{acc}}^{(i)}}(\delta_i)\rangle$.

*Proof.* By Lemma 3.2 and a hybrid argument over $t = 1, \dots, w$, replacing all $w$ Kitaev label probes inside the block with ideal projective measurements in $\{|v_k(s)\rangle\}$ incurs total trace distance at most $w \cdot 2^{-3n - 80}$ (by contractivity of trace distance under all adaptive provider CPTP operations and solver gates).

In the ideal-probe hybrid, apply Lemma 3.3 inductively across $t = 1, \dots, w$. Because neither $C_t$, $B_t$, nor $R_K$ is measured during the $w$-copy acquisition loop, the provider's only classical side information acquired inside the block before step $t$ is $(\mathcal{H}_0, k_1, \dots, k_{t-1})$ — completely independent of the implicit step signs $\sigma_1, \dots, \sigma_w \in \{0, +1, -1\}$! Therefore, after step $w$ and the final computational-basis measurement of $R_K$, the state of $(K_{\mathrm{acc}}, A)$ is identically distributed to
$$
K_{\mathrm{acc}} = \sum_{t=1}^{w} \sigma_t k_t \pmod N, \qquad A = |\phi_{K_{\mathrm{acc}}}(\delta)\rangle,
$$
where $\sigma_1, \dots, \sigma_w$ are i.i.d. with law $\frac{1}{2}\delta_0 + \frac{1}{4}\delta_{+1} + \frac{1}{4}\delta_{-1}$, independent of $(\mathcal{H}_0, k_1, \dots, k_w)$.

Fix any nonzero character $j \in \{1, \dots, N-1\}$. Taking the expectation over $\sigma_1, \dots, \sigma_w$ first gives
$$
\mathbb{E}\!\left[\omega^{j K_{\mathrm{acc}}} \;\middle|\; \mathcal{H}_0, k_1, \dots, k_w\right]
= \prod_{t=1}^{w} \left(\frac{1}{2} + \frac{1}{4}\omega^{jk_t} + \frac{1}{4}\omega^{-jk_t}\right)
= \prod_{t=1}^{w} \cos^2\!\left(\frac{\pi j k_t}{N}\right).
$$
Write $X_t = \cos^2(\pi j k_t / N) = (1 + \cos(2\pi j k_t / N))/2$. Crucially, **$X_t \ge 0$ is strictly nonnegative** for every $t$ and every $k_t$! Conditional on $\mathcal{H}_{t-1} = (\mathcal{H}_0, k_1, \dots, k_{t-1})$, let $\tau_{t-1}$ be the provider's memory density operator and $\mathcal{C}_t$ its chosen channel; by the Adaptive Spectral Channel Model promise, the marginal law $p_t(k) = \langle v_k(s)|\mathcal{C}_t(\tau_{t-1})|v_k(s)\rangle$ satisfies $|\sum_k p_t(k)\omega^{jk}| \le 1 - 2^{-10}$, so
$$
0 \le \mathbb{E}[X_t \mid \mathcal{H}_{t-1}]
= \frac{1 + \operatorname{Re}\sum_{k=0}^{N-1} p_t(k)\omega^{jk}}{2}
\le \frac{1 + (1 - 2^{-10})}{2}
= 1 - 2^{-11}.
$$
Because $X_1, \dots, X_{t-1} \ge 0$ are measurable with respect to $\mathcal{H}_{t-1}$, repeated application of the tower property yields without any absolute-value loss:
$$
0 \le \mathbb{E}\!\left[\omega^{j K_{\mathrm{acc}}} \;\middle|\; \mathcal{H}_0\right]
= \mathbb{E}\!\left[\prod_{t=1}^{w-1} X_t \cdot \mathbb{E}[X_w \mid \mathcal{H}_{w-1}] \;\middle|\; \mathcal{H}_0\right]
\le (1 - 2^{-11}) \cdot \mathbb{E}\!\left[\prod_{t=1}^{w-1} X_t \;\middle|\; \mathcal{H}_0\right]
\le \dots \le (1 - 2^{-11})^w.
$$
Using $1 - x \le e^{-x}$ and $w = 2048(3n + 100)$, we get $(1 - 2^{-11})^w \le e^{-w/2048} = e^{-(3n+100)}$. By Cauchy–Schwarz and Parseval on $\mathbb{Z}/N\mathbb{Z}$, the total variation distance between $p = \mathrm{Law}(K_{\mathrm{acc}} \mid \mathcal{H}_0)$ and $\mathrm{Unif}(\mathbb{Z}/N\mathbb{Z})$ satisfies
$$
\mathrm{TV}(p, \mathrm{Unif}) = \frac{1}{2}\sum_{k=0}^{N-1}\left|p(k) - \frac{1}{N}\right|
\le \frac{1}{2}\sqrt{N \sum_{k=0}^{N-1}\left(p(k) - \frac{1}{N}\right)^2}
= \frac{1}{2}\sqrt{\sum_{j=1}^{N-1}\left|\mathbb{E}[\omega^{j K_{\mathrm{acc}}} \mid \mathcal{H}_0]\right|^2}
\le \frac{N}{2} e^{-(3n+100)}.
$$
Since $N \le 2^n$ and $100/\ln 2 > 144$, we have $(N/2)e^{-(3n+100)} \le 2^{n-1} \cdot 2^{-(3n+100)/\ln 2} < 2^{-3n - 140}$ for all $n \ge 1$. Moreover, conditional on $K_{\mathrm{acc}} = k$, qubit $A$ is in the pure state $|\phi_k(\delta)\rangle$ independent of $\mathcal{H}_0$ and all prior outputs. Adding the Kitaev hybrid error $w \cdot 2^{-3n - 80}$ yields total trace distance at most $\delta_{\mathrm{mix}} = w \cdot 2^{-3n-80} + 2^{-3n-140} \le 2^{-2n-60}$ for all $n \ge 1$ (at $n = 1$: $w = 210944 < 2^{18}$, so $w \cdot 2^{-83} < 2^{-65} \ll 2^{-62}$).

**Exactness of sequential adaptive chaining:** For every logical call $i = 1, \dots, Q_{\mathrm{log}}$, let $\mathcal{H}_0^{(i)}$ denote all classical outcomes obtained by the solver before call $i$ (including previous outputs $K_{\mathrm{acc}}^{(1)}, \dots, K_{\mathrm{acc}}^{(i-1)}$ and any measurement outcomes performed on previous qubits $A^{(1)}, \dots, A^{(i-1)}$). Regardless of how the provider's private quantum memory $E$ is correlated with earlier outcomes, the spectral gap condition holds uniformly for *every* input memory state $\tau$ of every chosen channel $\mathcal{C}_t$ inside call $i$. Hence, conditional on every fixed realization of $\mathcal{H}_0^{(i)}$ (and any fixed prior quantum state held jointly with $E$), the output $(K_{\mathrm{acc}}^{(i)}, A^{(i)})$ is within trace distance $\delta_{\mathrm{mix}}$ of an independent ideal pair with $K_{\mathrm{acc}}^{(i)} \sim \mathrm{Unif}(\mathbb{Z}/N\mathbb{Z})$ and $A^{(i)} = |\phi_{K_{\mathrm{acc}}^{(i)}}(\delta_i)\rangle$ — **with the provider's memory still obeying the model promise on all future calls**. By the hybrid/triangle inequality over $i = 1, \dots, Q_{\mathrm{log}}$, the joint distribution of all $Q_{\mathrm{log}}$ logical outputs (and hence the probability of every solver event) differs from $Q_{\mathrm{log}}$ independent ideal pairs by at most $Q_{\mathrm{log}} \cdot \delta_{\mathrm{mix}}$. $\square$

---

## 4. Correctness Analysis (Finite and Main Branches)

By Theorem 3.4, we analyze the algorithm on independent ideal logical pairs $(K_{\mathrm{acc}}, |\phi_{K_{\mathrm{acc}}}(\delta)\rangle)$ with $K_{\mathrm{acc}} \sim \mathrm{Unif}(\mathbb{Z}/N\mathbb{Z})$ and add the total coupling error $Q_{\mathrm{log}} \cdot \delta_{\mathrm{mix}}$ at the end.

### 4.1 Mixed X-basis test (`MIXED-X-TEST`) and finite branch ($n < 4096$)
In `MIXED-X-TEST(t)` on an ideal pair $(k, |\phi_k((s-t)\bmod N)\rangle)$:
- If $t = s$: $|\phi_k(0)\rangle = |+\rangle$, so applying $H$ and measuring outputs $0$ with probability $1$.
- If $t \ne s$: let $d = (s - t)\bmod N \not\equiv 0 \pmod N$. Output $0$ has probability $\mathbb{E}_{k \sim \mathrm{Unif}}[\frac{1}{2}(1 + \cos(2\pi k d / N))] = 1/2$ exactly.

Thus on the finite branch $n < 2^{20}$, at most $Q_{\mathrm{log}} \le N(n+4) \le 2^{n+14}$ logical calls are made, so the total coupling error is at most $2^{n+14} \cdot 2^{-2n-60} = 2^{-n-46} \le 2^{-47}$. In the ideal model, the correct $t = s$ always passes, and by the union bound the probability that any $t \ne s$ passes all $n+4$ tests is at most $(N-1)2^{-(n+4)} < 1/16$. Total failure probability is $< 1/16 + 2^{-47} < 1/4$.

### 4.2 Analysis of `SubgridSearch` ($n \ge 2^{20}$)
Fix one call $\mathrm{SubgridSearch}(s_{\mathrm{est}}, D)$ with $\delta = (s - s_{\mathrm{est}})\bmod^* N$, $MD \le N$, and $\theta = (D\delta/N)\bmod 1$.

**Sample collection and QFT ancilla coupling.** Since $K_{\mathrm{acc}} \sim \mathrm{Unif}(\mathbb{Z}/N\mathbb{Z})$ and $MD \le N$, the set $S_D = \{0, D, \dots, (M-1)D\} \subseteq \{0, \dots, N-1\}$ has size $M$. Each logical call is accepted with probability exactly $M/N$; conditional on acceptance, $r = K_{\mathrm{acc}}/D$ is uniform on $\{0, \dots, M-1\}$ and the kept qubit is $|\phi_{rD}(\delta)\rangle = (|0\rangle + e^{-2\pi i r \theta}|1\rangle)/\sqrt{2}$. On each subgrid $a$, the probability of fewer than $m$ acceptances in $Q_{\mathrm{sub}} = \lceil 2mN/M \rceil$ trials (mean $\mu \ge 2m$) is at most $e^{-\mu/8} \le e^{-m/4} = e^{-12b}$ by the multiplicative Chernoff bound.

In Subroutine C, the omitted tail qubits $j \in \{0, \dots, b - \ell_{\max} - 2\}$ satisfy $\sum_j 2\pi / 2^{b-j} < 2\pi / 2^{\ell_{\max}+1} \le 2\pi/(2^{27}n^2) < 2^{-24}n^{-2} = \varepsilon_{\mathrm{rot}}$ for both $|\psi_M^-\rangle$ and $|\psi_G^-(a)\rangle$ (since $a < K = 2^{g-b}$). Each active qubit has Solovay–Kitaev error $\le \varepsilon_{\mathrm{rot}}$. Since $(g-b) + 2\ell_{\max} + 4 \le g$, the prepared ancilla state has trace distance at most $g\varepsilon_{\mathrm{rot}}$ from ideal $|\psi_G^-(a)\rangle|\psi_M^-\rangle$. By monotonicity of trace distance under the single CPTP map executing all $M$ tests on subgrid $a$, **this error does not accumulate across $t = 0, \dots, M-1$**.

On ideal ancillas, controlled addition of $r_i \bmod G$ into $|\psi_G^-(a)\rangle$ kicks back exact phase $e^{+2\pi i a r_i / G}$, and controlled addition of $w_i = (t r_i)\bmod M$ into $|\psi_M^-\rangle$ kicks back exact phase $e^{+2\pi i t r_i / M} = e^{+2\pi i (tK) r_i / G}$. Together, for $u_t = a + tK$, $U_{u_t}$ applies exact phase $e^{+2\pi i r_i u_t / G}$ to $|1\rangle$ on qubit $P_i$ while leaving $|\psi_G^-(a)\rangle|\psi_M^-\rangle$ unchanged. Writing $|\Phi^-(\alpha)\rangle = \bigotimes_{i=1}^m (|0\rangle + e^{-2\pi i r_i \alpha}|1\rangle)/\sqrt{2}$, we have $\langle 0^m|H^{\otimes m} U_{u_t}|\Phi^-(\alpha)\rangle = \langle\Phi^-(u_t/G)|\Phi^-(\alpha)\rangle$. The reversible OR-flag measurement and uncomputation therefore implement the exact rank-1 projective measurement $\{P_t, I - P_t\}$ with $P_t = |v_t\rangle\langle v_t|$, $|v_t\rangle = |\Phi^-(u_t/G)\rangle$.

**Dirichlet kernel and Markov union bound.** For any $\Delta \in \mathbb{R}$, $|\langle\Phi^-(\alpha+\Delta)|\Phi^-(\alpha)\rangle|^2 = \prod_{i=1}^m \cos^2(\pi r_i \Delta)$. For every $M \ge 64$ and $1/(2M) \le \|\Delta\|_{\mathbb{R}/\mathbb{Z}} \le 1/2$:
$$
\mathbb{E}_{r \sim \mathrm{Unif}\{0,\dots,M-1\}}[\cos^2(\pi r \Delta)]
= \frac{1}{2} + \frac{1}{2}\cos(\pi(M-1)\Delta)\frac{\sin(\pi M \Delta)}{M\sin(\pi\Delta)}
\le \frac{1}{2} + \frac{1}{2}\left|\frac{\sin(\pi M\Delta)}{M\sin(\pi\Delta)}\right| \le \frac{5}{6}.
$$
(For $3/(4M) \le \Delta \le 1/2$, Jordan's inequality $\sin(\pi\Delta) \ge 2\Delta$ gives $|\sin(\pi M\Delta)/(M\sin(\pi\Delta))| \le 1/(2M\Delta) \le 2/3$; for $1/(2M) \le \Delta \le 3/(4M)$ and $M \ge 64$, setting $u = \pi M\Delta \in [\pi/2, 3\pi/4]$ gives $\frac{\sin u}{u}\cdot\frac{\pi\Delta}{\sin(\pi\Delta)} \le \frac{2/\pi}{\sin(3\pi/64)/(3\pi/64)} < 0.640 < 2/3$.)

Since $m = 48b$ and $5^{48} \cdot 2^{12} < 6^{48}$, we have $(5/6)^m < 2^{-12b}$. By Markov's inequality, $\Pr[|\langle\Phi^-(\alpha+\Delta)|\Phi^-(\alpha)\rangle|^2 \ge 2^{-6b}] \le 2^{-6b}$. Call $u_t \in G_a = \{a + tK : t = 0,\dots,M-1\}$ *near* if $\|u_t/G - \theta\|_{\mathbb{R}/\mathbb{Z}} < 1/(2M)$ (at most one per subgrid since distinct points are separated by $\ge 1/M$) and *far* otherwise. Setting $\varepsilon = 2^{-3b}$, a union bound over at most $M$ far points and $M - 1$ distinct nonzero subgrid shifts $d = (t - s)\bmod M \in \{1, \dots, M-1\}$ shows that the good event $\mathcal{G}_a$ ($|\langle v_t|\Phi^-(\theta)\rangle| \le \varepsilon$ for all far $u_t$, and $|\langle v_t|v_s\rangle| \le \varepsilon$ for all $t \ne s$) fails with probability at most $2M \cdot 2^{-6b} = 2^{1-5b}$.

**Telescoping rank-1 projector bound.** On $\mathcal{G}_a$, set $|w_0\rangle = |\Phi^-(\theta)\rangle$ and $|w_{t+1}\rangle = (I - P_t)|w_t\rangle = |w_t\rangle - \langle v_t|w_t\rangle|v_t\rangle$. Then $\||w_t\rangle\| \le 1$, and $|w_t\rangle = |w_0\rangle - \sum_{s=0}^{t-1} \langle v_s|w_s\rangle|v_s\rangle$. Let $t_0$ be the unique near index on $G_a$ (or $-1$ if none). For every far index $t \ne t_0$ (including $t > t_0$ after a near point rejects):
$$
|\langle v_t|w_t\rangle| \le |\langle v_t|w_0\rangle| + \sum_{s=0}^{t-1} |\langle v_s|w_s\rangle|\,|\langle v_t|v_s\rangle| \le (t+1)\varepsilon \le M\varepsilon = 2^{-2b}.
$$
Hence the total probability of accepting any far point on $G_a$ is $\sum_{t \ne t_0} |\langle v_t|w_t\rangle|^2 \le M \cdot 2^{-4b} = 2^{-3b}$. On the unique subgrid $G_{a^*}$ containing $u^* = u_{t^*}$ with $\|u^*/G - \theta\|_{\mathbb{R}/\mathbb{Z}} \le 1/(2G)$, every $s < t^*$ is far, so $|\langle v_{t^*}|w_{t^*}\rangle| \ge |\langle v_{t^*}|w_0\rangle| - M^2\varepsilon^2 = |\langle v_{t^*}|w_0\rangle| - 2^{-4b}$. Using $\cos^2 x \ge 1 - x^2$, Bernoulli's inequality, and $K \ge 256m$:
$$
|\langle v_{t^*}|w_0\rangle|^2 \ge \left(1 - \frac{\pi^2}{4K^2}\right)^m \ge 1 - \frac{m\pi^2}{4K^2} \ge 1 - \frac{\pi^2}{262144 m} > 1 - \frac{1}{20000 m}.
$$
Since $\sqrt{1-z} \ge 1 - z$ and $2^{-4b} = 2^{-1024} \ll 1/(100000m)$, squaring gives $|\langle v_{t^*}|w_{t^*}\rangle|^2 \ge 1 - 1/(10000m)$.

Thus one call to `SubgridSearch` returns $u_{\mathrm{acc}}$ with $\|u_{\mathrm{acc}}/G - \theta\|_{\mathbb{R}/\mathbb{Z}} < 1/(2M)$ except with probability at most
$$
p_{\mathrm{call}} = K e^{-12b} + K g \varepsilon_{\mathrm{rot}} + K \cdot 2^{1-5b} + K \cdot 2^{-3b} + \frac{1}{10000 m}.
$$

### 4.3 Radius contraction and Theorem 4.1 (Unconditional success $> 3/4$)
On successful calls:
- **Stage 0 ($D = 1$):** $s_{\mathrm{est},1} = \operatorname{round}(u_0 N/G)\bmod N$ satisfies $\|(s - s_{\mathrm{est},1})/N\|_{\mathbb{R}/\mathbb{Z}} < 1/(2M) + 1/(2N) \le 1/M$, hence $|(s - s_{\mathrm{est},1})\bmod^* N| \le \lfloor N/M \rfloor = R_1$.
- **Stage $j \ge 1$ ($R_j \ge M/4$):** $D_j = \lfloor N/(4R_j) \rfloor$ satisfies $1 \le D_j$, $MD_j \le N$, $D_j R_j/N \le 1/4$, and $D_j \ge N/(5R_j)$ (since $4R_j/N \le 4/M < 1/5$). Thus $|\theta_j| = |D_j \delta_j / N| \le 1/4$, so $\hat{\theta}_j = \tilde{u}_j/G \in (-1/2, 1/2]$ satisfies $|\hat{\theta}_j - \theta_j| < 1/(2M)$ without wrap-around. Then $|\mathrm{step}_j - \delta_j| \le 1/2 + 5R_j/(2M) < 3R_j/M + 1$, giving integer error bound $R_{j+1} = \lfloor 3R_j/M \rfloor + 1 \le 7R_j/M < R_j/2^{b-3}$.
- **Termination:** Since $R_1 < 2^n$, after at most $J_{\max} - 1 = \lceil n/(b-3) \rceil$ contractions we have $R < 1 < M/4$, so Stage 3 executes with at most $2R + 1 < M/2$ candidates and $k_{\mathrm{fin}} = b + 10$ `MIXED-X-TEST` calls per candidate (ideal failure probability $\le (M/2) \cdot 2^{-(b+10)} = 2^{-11}$).

**Total failure probability ($n \ge 2^{20}$):** Total logical calls satisfy $Q_{\mathrm{log}} \le J_{\max} K Q_{\mathrm{sub}} + (M/2)(b+10) < 2^{n+10}$ (indeed, $J_{\max} K \cdot 32m \cdot 2^{-4n^{3/4}} \ll 1$ for all $n \ge 2^{20}$). By Theorem 3.4, total coupling error is at most $2^{n+10} \cdot 2^{-2n-60} = 2^{-n-50} < 2^{-1000000}$. For the remaining terms:
- $J_{\max} \le 0.3 n^{1/4} + 2 \le 0.4 n^{1/4}$ (since $n^{1/4} \ge 32$ and $b - 3 > 3.99 n^{3/4}$), $K < 512 \cdot 48 \cdot 4 n^{3/4} = 98304 n^{3/4}$, and $g - b < 17 + \log_2 n \le 0.5 n^{3/4}$ for all $n \ge 2^{20}$ (so $g \le 4.5 n^{3/4}$). Thus $J_{\max} K g < 0.4 \cdot 98304 \cdot 4.5\, n^{7/4} < 2^{18} n^{7/4}$ and $J_{\max} K g \varepsilon_{\mathrm{rot}} < 2^{-6} n^{-1/4} \le 2^{-11} < 0.0005$.
- $J_{\max} K e^{-12b} < 2^{-10^6}$, $J_{\max} K \cdot 2^{1-5b} < 2^{-5 \cdot 10^5}$, $J_{\max} K \cdot 2^{-3b} < 2^{-3 \cdot 10^5}$, $J_{\max}/(10000m) < 10^{-8}$, final stage $\le 2^{-11} < 0.0005$.

The sum of all failure probabilities is strictly less than $0.002 < 1/4$ for every $n \ge 2^{20}$. Together with Section 4.1 for $n < 2^{20}$, SUBQUAD-SUBGRID-EH-MIX recovers the entire $s$ with unconditional probability strictly greater than $3/4$ (hence $\ge 2/3$) for every $N \ge 2$, every $s \in \mathbb{Z}/N\mathbb{Z}$, and every allowed provider in the Adaptive Spectral Channel Model. $\square$

---

## 5. Joint Worst-Case Resource Bounds

For $n < 2^{20}$, every resource is bounded by an absolute constant $O(1)$. Assume $n \ge 2^{20}$. All bounds hold deterministically on **every** execution branch (including aborts, discarded copies, and failed tests) in `dcp-uniform-clifford-t-bit-operations-v1`.

### 5.1 Peak classical workspace $S_C(N, s) = O(n^{3/2})$
- Parameters and loop variables ($N, n, b, M, m, g, G, K, w, L_{\mathrm{kit}}, R_{\mathrm{kit}}, J_{\max}, Q_{\mathrm{sub}}, k_{\mathrm{fin}}, s_{\mathrm{est}}, R, D, j, a, t, q, \mathrm{cnt}, K_{\mathrm{acc}}$): $O(n)$ bits.
- Sample array $r[1..m]$ of $b$-bit integers: $m \cdot b = 48b^2 \le 48 \cdot 16 n^{3/2} = 768 n^{3/2}$ bits.
- Arithmetic temporaries, Kitaev accumulator $\beta_{\mathrm{curr}}$ ($n+4$ bits), and counters $C_{\mathrm{cos}}, C_{\mathrm{sin}}$ ($O(\log n)$ bits): $O(n)$ bits.
- Recursive Solovay–Kitaev synthesis (Subroutine C): $O(\log^2 n) = o(n)$ bits (streaming gates without buffering).
- Uniform gate-generation counters: $O(\log n)$ bits.

Total peak classical space: $S_C(N, s) = O(n^{3/2})$ bits, with envelope $B_C(n) = n^{3/2}$ and growth index $g(B_C) = 0$.

### 5.2 Peak quantum workspace $S_Q(N, s) = O(n)$
- Phase register $P$: $m = 48b \le 192 n^{3/4} \le 6n = O(n)$ qubits.
- Phase ancillas $|\psi_G^-(a)\rangle \otimes |\psi_M^-\rangle$: $g + b \le 8.5 n^{3/4} = O(n)$ qubits.
- OR-flag qubit and $m - 1$ temporary ancillas: $m = O(n)$ qubits (reused).
- Inside `COHERENT-ERASE-MIX`: accumulator qubit $A$ ($1$), register $R_K$ ($n$), active source copy ($n+1$), ancilla $C_t$ ($1$), Kitaev ancilla ($1$), and reusable modular-arithmetic ancillas ($O(n)$): $O(n)$ qubits total.

Total peak quantum space: $S_Q(N, s) = O(n)$ qubits, with envelope $B_Q(n) = n$ and growth index $g(B_Q) = 0$. Consequently, every classical indexed access and classically addressed gate incurs address cost $\lceil\log_2(S_C + S_Q + 2)\rceil = O(\log n)$ bit operations.

### 5.3 Total acquired source copies $Q(N, s) = O(2^{n - 3n^{3/4}})$
Every logical call invokes `COHERENT-ERASE-MIX`, which acquires exactly $w = 2048(3n+100) = O(n)$ raw source copies. Thus on every branch:
$$
Q(N, s) \le w \cdot \left(J_{\max} K \left\lceil\frac{2mN}{M}\right\rceil + \frac{M}{2}(b + 10)\right).
$$
Since $w = O(n)$, $J_{\max} = O(n^{1/4})$, $K = O(n^{3/4})$, $m = O(n^{3/4})$, $N/M < 16 \cdot 2^{n - 4n^{3/4}}$ (as $b > 4n^{3/4} - 4$), and $M = 2^b \le 2^{n/8} \ll 2^{7n/8} \le 2^{n - 4n^{3/4}}$, we obtain
$$
Q(N, s) = O\!\left(n^{11/4} \cdot 2^{n - 4n^{3/4}}\right).
$$
Since $n^{11/4} \cdot 2^{-n^{3/4}} < 1$ for all $n \ge 2^{20}$ (at $n = 2^{20}$: $2.75(20) - 32768 = -32713 < 0$, strictly decreasing for $n \ge 2^{20}$), we have
$$
Q(N, s) = O\!\left(2^{n - 3n^{3/4}}\right), \qquad B_{\mathrm{samples}}(n) = 2^{n - 3n^{3/4}}, \qquad g(B_{\mathrm{samples}}) = 1.
$$

### 5.4 Total sequential work $T(N, s) = O(2^{n - 3n^{3/4}})$
1. **All `COHERENT-ERASE-MIX` calls ($\le J_{\max} K Q_{\mathrm{sub}} + (M/2)(b+10)$ logical calls):** Each raw copy ($w$ per logical call) incurs source cost $n+1$, controlled-$U_{-s_{\mathrm{est}}}$ ($O(n\log n)$), Kitaev QPE ($L_{\mathrm{kit}} = n+2$ levels of $2R_{\mathrm{kit}} = 3200(n+30)$ runs of controlled-$U_{-c_j}$, taking $O(n^3 \log n)$ work per raw copy), Toffoli + doubly-controlled $U_{\pm k_t}$ ($O(n\log n)$), and disposal. Final measurement of $R_K$ and `divmod` take $O(n^2)$ per logical call. Total work across all calls:
   $$
   O\!\left(n^{11/4} 2^{n - 4n^{3/4}} \cdot n^3 \log_2 n\right) = O\!\left(n^{23/4} (\log_2 n) \cdot 2^{n - 4n^{3/4}}\right).
   $$
2. **Phase-ancilla synthesis across $\le J_{\max} K = O(n)$ subgrids:** $O(\log n)$ single-qubit gates per subgrid via recursive Solovay–Kitaev (Dawson–Nielsen 2006) in $O(\log^{3.97} n)$ gates $\times$ $O(\log n)$ address cost $= O(n \cdot \operatorname{polylog} n) = o(2^{n - 4n^{3/4}})$.
3. **Interleaved projective tests across $\le J_{\max} K$ subgrids:** $O(M m (b^2 + g\log n)) = O(2^b n^{9/4})$ per subgrid, totaling $O(2^b n^{13/4}) \le O(2^{n/8} n^{13/4}) = o(2^{n - 4n^{3/4}})$.
4. **Loop bookkeeping and updates (including exact integer binary search for $\lfloor n^{3/4}\rfloor$):** $O(n^{5/2}) = o(2^{n - 4n^{3/4}})$.

Consider $h(n) = \frac{23}{4}\log_2 n + \log_2(\log_2 n) - n^{3/4}$ for $n \ge 2^{20}$. Its derivative is $h'(n) = n^{-1/4}\bigl(\frac{23}{4 n^{3/4}\ln 2} + \frac{1}{n^{3/4}(\ln 2)(\ln n)} - \frac{3}{4}\bigr) < 0$ for all $n \ge 2^{20}$ (at $n = 2^{20}$, $n^{3/4} = 32768$). And $h(2^{20}) = 115 + 4.32 - 32768 < -32648 < 0$, so $n^{23/4}(\log_2 n) 2^{-n^{3/4}} < 1$ for all $n \ge 2^{20}$. Therefore
$$
T(N, s) = O\!\left(2^{n - 3n^{3/4}}\right), \qquad B_T(n) = 2^{n - 3n^{3/4}}, \qquad g(B_T) = 1.
$$

---

## 6. Fractional Error Tolerance ($\epsilon(n) = 1$)

By Theorem 3.4 and Section 4, for every $N \ge 2$, every $s \in \mathbb{Z}/N\mathbb{Z}$, and every provider allowed by the Adaptive Spectral Channel Model stated in Section 1 (including the clean independent ideal source as a special case, and up to $100\%$ adaptively chosen, entangled, unheralded malformed deliveries supported on $V_s$ with uniform nonzero Fourier character gap $2^{-10}$), the single algorithm SUBQUAD-SUBGRID-EH-MIX recovers the entire $s$ with unconditional probability strictly greater than $3/4 > 2/3$ jointly with all four worst-case branchwise resource bounds in Section 5. This establishes $\epsilon(n) = 1$.

---

## References

- A. Yu. Kitaev, A. H. Shen, and M. N. Vyalyi, *Classical and Quantum Computation*, Graduate Studies in Mathematics, Vol. 47, AMS (2002) — bit-by-bit phase estimation and Solovay–Kitaev theorem.
- C. M. Dawson and M. A. Nielsen, "The Solovay–Kitaev algorithm," *Quantum Information & Computation* 6(1), 81–95 (2006) — Theorem 1.
