# LINSPACE-SUBGRID-EH: Linear-Space Subgrid-Interleaved Algorithm for the Dihedral Coset Problem

This document specifies and proves the joint correctness, worst-case branchwise resource bounds, and clean-input error-tolerance guarantee of a single uniform algorithm **LINSPACE-SUBGRID-EH** for the Dihedral Coset Problem (DCP) in the challenge model `dcp-uniform-clifford-t-bit-operations-v1`.

For every integer $N \ge 2$ and every secret $s \in \mathbb{Z}/N\mathbb{Z}$, writing $n = \lceil \log_2 N \rceil$, the algorithm recovers the entire $s$ with unconditional probability strictly greater than $3/4$ (hence at least $2/3$) on the clean independent ideal coset source, with deterministic worst-case branchwise bounds:

$$
T(N,s) = O\!\left(2^{n - 3n^{1/2}}\right),\qquad
S_C(N,s) = O(n),\qquad
S_Q(N,s) = O(n),\qquad
Q(N,s) = O\!\left(2^{n - 3n^{1/2}}\right),
$$

with exact growth indices $g(B_T) = 1$, $g(B_C) = 0$, $g(B_Q) = 0$, $g(B_{\mathrm{samples}}) = 1$, and fractional error tolerance $\epsilon(n) = 0$ (clean independent ideal coset states). All hidden constants are absolute and independent of $N$, $s$, and measurement outcomes.

---

## 1. Notation and Conventions

- $N \ge 2$ is given in binary, and $n = \lceil \log_2 N \rceil \ge 1$, so $2^{n-1} < N \le 2^n$.
- $\omega = e^{2\pi i / N}$.
- For $x \in \mathbb{Z}$, write $x \bmod^* N$ for the unique signed residue in $(-N/2, N/2]$ congruent to $x$ modulo $N$.
- For $x \in \mathbb{R}$, define the circular distance $\|x\|_{\mathbb{R}/\mathbb{Z}} = \min_{z \in \mathbb{Z}} |x - z| \in [0, 1/2]$.
- For $y \in \mathbb{Z}/N\mathbb{Z}$, the Fourier basis states on the $n$-qubit second register are
  $$
  |\chi_k\rangle = \frac{1}{\sqrt{N}} \sum_{y=0}^{N-1} \omega^{-ky} |y\rangle, \qquad k \in \{0, 1, \dots, N-1\}.
  $$
  The modular-addition unitary $U_{+c}$ (acting as $|y\rangle \mapsto |(y+c)\bmod N\rangle$ for $y < N$, and as the identity for $y \ge N$) satisfies
  $$
  U_{+c}|\chi_k\rangle = \omega^{kc}|\chi_k\rangle.
  $$
- Each fresh DCP source copy is
  $$
  \rho_s = \frac{1}{N} \sum_{x=0}^{N-1} |\psi_{x,s}\rangle\langle\psi_{x,s}|, \qquad
  |\psi_{x,s}\rangle = \frac{|0,x\rangle + |1,(x+s)\bmod N\rangle}{\sqrt{2}}.
  $$
- Exact integer rounding $\operatorname{round}(a/b)$ denotes $\lfloor (2a + b)/(2b) \rfloor$ for integers $a \in \mathbb{Z}$, $b \ge 1$, which satisfies $|\operatorname{round}(a/b) - a/b| \le 1/2$ and is computed by exact integer division.

---

## 2. Algorithm Specification

Set the absolute threshold $n_0 = 4096$.

### 2.1 Finite branch ($n < n_0$)

When $n < 4096$, run exhaustive shift testing with $k_{\mathrm{base}} = n + 4$ tests per candidate $t \in \{0, 1, \dots, N-1\}$: for each test acquire one fresh source copy, apply controlled subtraction of $t$ modulo $N$ to the second register conditioned on the first qubit being $|1\rangle$, apply $H$ to the first qubit, measure in the computational basis, and discard the copy. If all $k_{\mathrm{base}}$ outcomes are $0$ (corresponding to $|+\rangle$), output $t$ and halt; if no $t$ passes, output $0$.

For $t = s$, every test outputs $0$ with probability $1$. For $t \ne s$, each test outputs $0$ with probability $1/2$, so all $k_{\mathrm{base}}$ tests output $0$ with probability $2^{-(n+4)}$. By the union bound, the failure probability is at most $(N-1)2^{-(n+4)} < 2^n \cdot 2^{-n-4} = 1/16 < 1/4$. All resources on this branch are bounded by absolute constants independent of $N$ and $s$ (since $N \le 2^{4095}$).

### 2.2 Parameters for the main branch ($n \ge n_0 = 4096$)

Compute the following exact integers using binary integer arithmetic:

- $b = 4 \lfloor \sqrt{n} \rfloor$. (Verify: for $n \ge 4096$, $\sqrt{n} \ge 64$, so $256 \le b \le 4\sqrt{n} \le n/16$ and $b^2 \le 16n$.)
- $M = 2^b$.
- $m = 48 b$.
- $g = b + \lceil \log_2(256 m) \rceil$, $G = 2^g$, $K = 2^{g - b}$ (so $G = K M$ and $256 m \le K < 512 m$).
- $L_{\mathrm{kit}} = n + 2$, $R_{\mathrm{kit}} = 1600(n + 30)$.
- $J_{\max} = \lceil n / (b - 3) \rceil + 1$.
- $Q_{\mathrm{sub}} = \lceil 2 m N / M \rceil$.
- $k_{\mathrm{fin}} = b + 10$.
- $\ell_{\max} = \lceil \log_2(n^2) \rceil + 26$, $\varepsilon_{\mathrm{rot}} = 2^{-24} n^{-2}$.

Note that for all $n \ge 4096$, we have $256 \le b \le n/16 < n - 1$, so $M = 2^b < N$, and also
$$
(g - b) + 2\ell_{\max} + 4 \le g.
$$
*Proof of $(g-b)+2\ell_{\max}+4 \le g$:* Equivalent to $2\ell_{\max} + 4 \le b$. Since $\ell_{\max} \le 2\log_2 n + 27$, we need $4\log_2 n + 58 \le 4\lfloor\sqrt{n}\rfloor$. At $n = 4096$, $4\log_2(4096) + 58 = 106 \le 256 = 4 \cdot 64$. For $n \ge 4096$, the derivative of $4\sqrt{n} - 4 - 4\log_2 n - 58$ is $2/\sqrt{n} - 4/(n \ln 2) = (2/n)(\sqrt{n} - 2/\ln 2) > 0$. Thus $2\ell_{\max} + 4 \le b$ holds for all $n \ge 4096$. $\square$

### 2.3 Subroutines

#### Subroutine A: Controlled modular permutation $V_c$ (linear space)
For any $c \in \{0, \dots, N-1\}$, define the permutation $f_c$ on $\{0, \dots, 2^n - 1\}$ by $f_c(y) = (y + c) \bmod N$ for $y < N$, and $f_c(y) = y$ for $y \ge N$. Using a standard ripple-carry adder/comparator on $n+1$ bits, evaluating $f_c$ (or its inverse $f_{-c \bmod N}$) reversibly uses $O(n)$ Toffoli/CNOT/NOT gates and $O(n)$ clean ancilla qubits (uncomputed back to $|0\rangle$). Swapping registers via $f_c$ into a fresh $n$-qubit register, swapping, and uncomputing via $f_c^{-1}$ gives an exact controlled unitary $U_{+c}$ (or $U_{-c} = U_{+c}^\dagger$) using $O(n)$ Clifford+T gates (using the exact constant-size Clifford+T decomposition of Toffoli), $O(n)$ qubits, and $O(n)$ classical workspace bits to stream its gates in uniform order without storing the circuit.

More generally, modular addition/subtraction modulo a power of two ($M = 2^b$ or $G = 2^g$) simply drops the final carry bit and uses $O(b)$ or $O(g)$ gates and ancillas with zero range check.

#### Subroutine B: Non-destructive Kitaev bit-by-bit phase estimation
Given a single $n$-qubit register in an eigenstate $|\chi_k\rangle$ ($k \in \{0, \dots, N-1\}$), this subroutine outputs an estimate $\hat{k} \in \{0, \dots, N-1\}$ while leaving $|\chi_k\rangle$ untouched:

1. Maintain a single classical bit-accumulator representing $\beta_{\mathrm{curr}} \in [0, 1)$ as an exact dyadic fraction of denominator $2^{L_{\mathrm{kit}} + 2 - j}$ (at most $2^{n+4}$, stored as an $(n+4)$-bit integer).
2. Loop $j = L_{\mathrm{kit}} - 1, L_{\mathrm{kit}} - 2, \dots, 0$:
   - Compute $c_j = 2^j \bmod N$ (via repeated modular doubling from $c_0 = 1$, or scanning from $j = 0$ upward; to stay in $O(n)$ classical space, compute $c_j$ on the fly in $O(n^2)$ bit operations per level using binary exponentiation of $2 \bmod N$).
   - Run $R_{\mathrm{kit}}$ independent cosine tests: prepare a fresh ancilla $|0\rangle$, apply $H$, apply controlled-$U_{+c_j}$ from the ancilla to the $|\chi_k\rangle$ register, apply $H$, measure, and discard the ancilla. Record the count $C_{\mathrm{cos}}$ of outcome $0$, and set $\hat{c} = 2 C_{\mathrm{cos}} / R_{\mathrm{kit}} - 1$.
   - Run $R_{\mathrm{kit}}$ independent sine tests: prepare a fresh ancilla $|0\rangle$, apply $H$, apply controlled-$U_{+c_j}$, apply $S^\dagger$ then $H$, measure, and discard the ancilla. Record the count $C_{\mathrm{sin}}$ of outcome $0$, and set $\hat{s} = 2 C_{\mathrm{sin}} / R_{\mathrm{kit}} - 1$.
   - Compute the exact rational octant estimate $q_j \in \{0, 1, \dots, 7\}$ using only integer arithmetic on $a = |2 C_{\mathrm{cos}} - R_{\mathrm{kit}}|$ and $b_{\mathrm{sin}} = |2 C_{\mathrm{sin}} - R_{\mathrm{kit}}|$:
     - If $12 b_{\mathrm{sin}} \le 5 a$: set $q_j = 0$ if $\hat{c} \ge 0$, else $q_j = 4$.
     - Else if $12 a \le 5 b_{\mathrm{sin}}$: set $q_j = 2$ if $\hat{s} \ge 0$, else $q_j = 6$.
     - Else: set $q_j = 1$ if $(\hat{c} \ge 0, \hat{s} \ge 0)$; $3$ if $(\hat{c} < 0, \hat{s} \ge 0)$; $5$ if $(\hat{c} < 0, \hat{s} < 0)$; $7$ if $(\hat{c} \ge 0, \hat{s} < 0)$.
   - Update $\beta_{\mathrm{curr}}$:
     - If $j = L_{\mathrm{kit}} - 1$, initialize $\beta_{\mathrm{curr}} = q_j / 8$.
     - Else choose the unique bit $z_j \in \{0, 1\}$ such that $(z_j + \beta_{\mathrm{curr}}) / 2$ minimizes circular distance $\| (z_j + \beta_{\mathrm{curr}})/2 - q_j / 8 \|_{\mathbb{R}/\mathbb{Z}}$, and set $\beta_{\mathrm{curr}} \leftarrow (z_j + \beta_{\mathrm{curr}}) / 2$. (After $L_{\mathrm{kit}} - 1 - j$ halvings, the exact dyadic denominator is $2^{L_{\mathrm{kit}} + 2 - j}$, which never exceeds $2^{L_{\mathrm{kit}} + 2} = 2^{n+4}$, so $\beta_{\mathrm{curr}}$ is stored without rounding as an $(n+4)$-bit numerator.)
3. Output $\hat{k} = \operatorname{round}(\beta_{\mathrm{curr}} \cdot N) \bmod N$, computed by exact integer arithmetic on the $(n+4)$-bit numerator of $\beta_{\mathrm{curr}}$ and $N$.

#### Subroutine C: Preparation of the two-register QFT phase states $|\psi_G(a)\rangle \otimes |\psi_M\rangle$
For any integer $a \in \{0, 1, \dots, K - 1\}$, define the ideal product states
$$
|\psi_G(a)\rangle = \frac{1}{\sqrt{G}} \sum_{y=0}^{G-1} e^{2\pi i a y / G} |y\rangle
= \bigotimes_{j=0}^{g-1} \frac{|0\rangle + e^{2\pi i a 2^j / G} |1\rangle}{\sqrt{2}},
\qquad
|\psi_M\rangle = \frac{1}{\sqrt{M}} \sum_{z=0}^{M-1} e^{2\pi i z / M} |z\rangle
= \bigotimes_{j=0}^{b-1} \frac{|0\rangle + e^{2\pi i 2^j / M} |1\rangle}{\sqrt{2}}.
$$
To prepare an approximation to $|\psi_G(a)\rangle \otimes |\psi_M\rangle$ on $g + b$ fresh qubits:
1. Apply $H$ to all $g + b$ qubits.
2. On $|\psi_M\rangle$: for $j \in \{0, \dots, b - \ell_{\max} - 2\}$, apply the identity $I$. For the remaining $\ell_{\max} + 1$ qubits $j \in \{b - \ell_{\max} - 1, \dots, b - 1\}$, apply a Clifford+T approximation to the phase gate $P(2\pi \cdot 2^j / M) = \operatorname{diag}(1, e^{2\pi i / 2^{b-j}})$ to operator-norm error at most $\varepsilon_{\mathrm{rot}}$.
3. On $|\psi_G(a)\rangle$: for $j \in \{0, \dots, b - \ell_{\max} - 2\}$, apply the identity $I$. For the remaining $(g - b) + \ell_{\max} + 1$ qubits $j \in \{b - \ell_{\max} - 1, \dots, g - 1\}$, compute the exact reduced integer $a_j = (a \cdot 2^j) \bmod G$ and apply a Clifford+T approximation to $P(2\pi a_j / G)$ to operator-norm error at most $\varepsilon_{\mathrm{rot}}$.

Each single-qubit phase gate is synthesized using the recursive Solovay–Kitaev algorithm (Kitaev–Shen–Vyalyi 2002; Dawson–Nielsen 2006, Theorem 1) over the universal single-qubit Clifford+T group (with a fixed constant-size $\varepsilon_0$-net hard-coded in $O(1)$ bits). Target angles $2\pi q / 2^d$ are evaluated to $O(\log(1/\varepsilon_{\mathrm{rot}})) = O(\log n)$ bits of precision using standard polynomial-bit-operation trigonometric series (e.g., argument reduction and Taylor series for $\sin,\cos$ truncated at $O(\log n)$ terms). The recursive Solovay–Kitaev algorithm runs at recursion depth $d_{\mathrm{SK}} = O(\log \log(1/\varepsilon_{\mathrm{rot}})) = O(\log \log n)$, stores only $O(1)$ $2 \times 2$ complex matrices of precision $O(\log n)$ bits per level, and streams the emitted $O(\log^{3.97}(1/\varepsilon_{\mathrm{rot}})) = O(\log^4 n)$ single-qubit Clifford+T gates directly to the quantum device without buffering the full gate sequence. Thus preparing $|\psi_G(a)\rangle \otimes |\psi_M\rangle$ uses $O(\log^2 n) = o(n)$ classical workspace bits, $g + b = O(\sqrt{n}) = o(n)$ qubits, and $O(\operatorname{polylog} n)$ total bit operations per subgrid.

#### Subroutine D: Subgrid-interleaved search $\mathrm{SubgridSearch}(s_{\mathrm{est}}, D)$
Given a shift estimate $s_{\mathrm{est}} \in \{0, \dots, N-1\}$ and an integer multiplier $D \ge 1$ satisfying $M D \le N$:

For $a = 0, 1, \dots, K - 1$:
1. **Sample collection:** Set $\mathrm{cnt} = 0$. Allocate an $m$-qubit phase register $P = (P_1, \dots, P_m)$ and an array $r[1..m]$ of $b$-bit classical integers. Loop $q = 1, \dots, Q_{\mathrm{sub}}$:
   - If $\mathrm{cnt} = m$, exit the loop.
   - Acquire one fresh source copy (cost $n+1$).
   - Apply controlled modular subtraction $U_{-s_{\mathrm{est}}}$ conditioned on the first qubit being $|1\rangle$.
   - Run Subroutine B (Kitaev QPE) on the $n$-qubit second register to obtain $\hat{k} \in \{0, \dots, N-1\}$.
   - Compute exact integer division $(\mathrm{quot}, \mathrm{rem}) = \operatorname{divmod}(\hat{k}, D)$.
   - If $\mathrm{rem} = 0$ and $\mathrm{quot} < M$: increment $\mathrm{cnt}$, store $r[\mathrm{cnt}] = \mathrm{quot}$, move the first qubit of this copy into slot $P_{\mathrm{cnt}}$, and discard the $n$-qubit second register.
   - Else: discard the entire $(n+1)$-qubit copy.
   After the $q$-loop finishes, if $\mathrm{cnt} < m$, discard the $\mathrm{cnt}$ kept qubits, abort the entire algorithm, and output $0$.
2. **Prepare phase ancillas:** Run Subroutine C to prepare $|\psi_G(a)\rangle \otimes |\psi_M\rangle$ on $g + b$ fresh qubits.
3. **Interleaved projective tests:** For $t = 0, 1, \dots, M - 1$:
   - Let $u_t = a + t K \in \{0, \dots, G - 1\}$.
   - **Apply $U_{u_t}$:** For $i = 1, \dots, m$, compute $w_i = (t \cdot r[i]) \bmod M$ (a $b$-bit integer); apply controlled addition of $r[i] \bmod G$ into $|\psi_G(a)\rangle$ conditioned on $P_i = |1\rangle$; and apply controlled addition of $w_i \bmod M$ into $|\psi_M\rangle$ conditioned on $P_i = |1\rangle$.
   - Apply $H^{\otimes m}$ to register $P$.
   - **Projective $\{|0^m\rangle\langle 0^m|, I - |0^m\rangle\langle 0^m|\}$ measurement:** Compute the Boolean OR $f = \bigvee_{i=1}^m P_i$ reversibly into one fresh flag qubit using $m - 1$ clean temporary ancillas (by a sequential chain of $m - 1$ NOT/Toffoli gates, i.e., $f = 0$ iff $P = 0^m$), measure the flag qubit, and uncompute the $m - 1$ temporary ancillas back to $|0\rangle$.
   - If the measured flag is $0$: discard $P$, $|\psi_G(a)\rangle$, and $|\psi_M\rangle$, and **return $u_t$**.
   - If the measured flag is $1$: apply $H^{\otimes m}$ to $P$, then apply $U_{u_t}^\dagger$ (for $i = m, \dots, 1$, apply controlled subtraction of $w_i \bmod M$ from $|\psi_M\rangle$ and controlled subtraction of $r[i] \bmod G$ from $|\psi_G(a)\rangle$, conditioned on $P_i = |1\rangle$), and proceed to $t + 1$.
4. If all $M$ tests returned flag $1$, discard $P$, $|\psi_G(a)\rangle$, and $|\psi_M\rangle$, and continue to the next $a$.

If no subgrid $a \in \{0, \dots, K-1\}$ returns a value, return $0$ (and abort the algorithm with output $0$).

### 2.4 Main algorithm ($n \ge n_0 = 4096$)

1. **Stage 0 (initial localization):** Call $u_0 \leftarrow \mathrm{SubgridSearch}(0, 1)$. (Abort and output $0$ if it fails.) Set
   $$
   s_{\mathrm{est}} \leftarrow \operatorname{round}(u_0 N / G) \bmod N, \qquad R \leftarrow \lfloor N / M \rfloor, \qquad j \leftarrow 1.
   $$
2. **Iterative contraction (at most $J_{\max} - 1$ stages):** While $R \ge M / 4$ and $j < J_{\max}$:
   - Set $D \leftarrow \lfloor N / (4 R) \rfloor$.
   - Call $u_j \leftarrow \mathrm{SubgridSearch}(s_{\mathrm{est}}, D)$. (Abort and output $0$ if it fails.)
   - Let $\tilde{u}_j = u_j$ if $2 u_j \le G$, else $\tilde{u}_j = u_j - G$ (so $|\tilde{u}_j| \le G/2$ and $\tilde{u}_j / G \in (-1/2, 1/2]$).
   - Set $\mathrm{step} \leftarrow \operatorname{round}(\tilde{u}_j N / (G D))$ and $s_{\mathrm{est}} \leftarrow (s_{\mathrm{est}} + \mathrm{step}) \bmod N$.
   - Set $R \leftarrow \lfloor 3 R / M \rfloor + 1$ and $j \leftarrow j + 1$.
3. **Final exhaustive stage:** (At this point $R < M / 4$ on every non-abort branch — proved in Lemma 5.1.) For each integer $d \in \{-R, \dots, R\}$, set $t = (s_{\mathrm{est}} + d) \bmod N$ and perform $k_{\mathrm{fin}} = b + 10$ independent X-basis shift tests (using fresh source copies, controlled subtraction of $t \bmod N$, $H$ on the first qubit, measure, discard). If all $k_{\mathrm{fin}}$ outcomes are $0$, output $t$ and halt. If no candidate passes, output $0$.

---

## 3. Spectral Decomposition and Kitaev QPE Coupling

### Lemma 3.1 (Spectral form after shift subtraction)
Let $\delta = (s - s_{\mathrm{est}}) \bmod^* N$. Applying controlled subtraction $U_{-s_{\mathrm{est}}}$ (conditioned on qubit $0$ being $|1\rangle$) to a fresh source copy $\rho_s$ yields
$$
\rho_\delta = \frac{1}{N} \sum_{k=0}^{N-1} |\phi_k(\delta)\rangle\langle\phi_k(\delta)| \otimes |\chi_k\rangle\langle\chi_k|,
\qquad
|\phi_k(\delta)\rangle = \frac{|0\rangle + \omega^{k\delta}|1\rangle}{\sqrt{2}}.
$$
*Proof.* On component $x$, controlled subtraction produces $|\psi_{x,\delta}\rangle = (|0,x\rangle + |1,(x+\delta)\bmod N\rangle)/\sqrt{2}$. Expanding in the orthonormal basis $\{|b\rangle \otimes |\chi_k\rangle\}$, we have
$$
\langle 0, \chi_k | \psi_{x,\delta} \rangle = \frac{\omega^{kx}}{\sqrt{2N}}, \qquad
\langle 1, \chi_k | \psi_{x,\delta} \rangle = \frac{\omega^{k(x+\delta)}}{\sqrt{2N}}.
$$
Therefore, writing $|\psi_{x,\delta}\rangle = N^{-1/2} \sum_{k=0}^{N-1} \omega^{kx} |\phi_k(\delta)\rangle \otimes |\chi_k\rangle$ and averaging over $x \in \{0, \dots, N-1\}$, the cross-terms vanish since $\frac{1}{N}\sum_{x=0}^{N-1} \omega^{(k-k')x} = \delta_{k,k'}$, leaving the stated mixture. $\square$

### Lemma 3.2 (Kitaev bit-by-bit phase estimation correctness and trace coupling)
For every $N \ge 2$ with $n = \lceil\log_2 N\rceil \ge 4096$ and every $k \in \{0, \dots, N-1\}$, Subroutine B applied to $|\chi_k\rangle$ leaves $|\chi_k\rangle$ unchanged and outputs $\hat{k} = k$ with probability at least $1 - 2^{-3n - 80}$.

*Proof.* At level $j \in \{0, \dots, L_{\mathrm{kit}} - 1\}$, we have $U_{+c_j}|\chi_k\rangle = e^{i\phi_j}|\chi_k\rangle$ where $\phi_j = 2\pi (2^j k / N) \bmod 2\pi$.
- In a cosine test, $H \cdot (\mathrm{ctrl}\text{-}U_{+c_j}) \cdot H |0\rangle|\chi_k\rangle = \frac{1}{2}((1+e^{i\phi_j})|0\rangle + (1-e^{i\phi_j})|1\rangle)|\chi_k\rangle$, so $\Pr[0] = (1 + \cos\phi_j)/2 = p_{\mathrm{cos}}$.
- In a sine test, $H S^\dagger \cdot (\mathrm{ctrl}\text{-}U_{+c_j}) \cdot H |0\rangle|\chi_k\rangle = \frac{1}{2}((1 - i e^{i\phi_j})|0\rangle + (1 + i e^{i\phi_j})|1\rangle)|\chi_k\rangle$, so $\Pr[0] = (1 + \sin\phi_j)/2 = p_{\mathrm{sin}}$.

By Hoeffding's inequality on $R_{\mathrm{kit}}$ independent Bernoulli trials,
$$
\Pr\!\left[|\hat{c} - \cos\phi_j| \ge \tfrac{1}{16}\right]
= \Pr\!\left[\left|\tfrac{C_{\mathrm{cos}}}{R_{\mathrm{kit}}} - p_{\mathrm{cos}}\right| \ge \tfrac{1}{32}\right]
\le 2 \exp\!\left(-2 R_{\mathrm{kit}} / 1024\right)
= 2 \exp(-R_{\mathrm{kit}} / 512),
$$
and identically for $\hat{s}$. Note that $R_{\mathrm{kit}}/512 = 1600(n+30)/512 = 3.125(n+30)$. Since $3.125 / \ln 2 > 4.5$, the union bound over all $2 L_{\mathrm{kit}} = 2(n+2)$ empirical estimates gives total bad-estimate probability at most
$$
4(n+2) \exp(-3.125(n+30)) < 4(n+2) \cdot 2^{-4.5(n+30)} < 2^{-3n - 80}
$$
for all $n \ge 4096$ (indeed, $1.5(n+30) - 80 - \log_2(4(n+2)) \ge 1.5(4126) - 80 - 15 > 6000 > 0$).

Condition on the good event that $|\hat{c} - \cos\phi_j| < 1/16$ and $|\hat{s} - \sin\phi_j| < 1/16$ for every $j$. Then the Euclidean error between $(\hat{c}, \hat{s})$ and $(\cos\phi_j, \sin\phi_j)$ is less than $\sqrt{2}/16$. Since the unit vector has norm $1$, the angle discrepancy between $\operatorname{atan2}(\hat{s}, \hat{c})$ and $\phi_j$ is at most $\arcsin(\sqrt{2}/16) / (2\pi) < 0.015$ turns. The rational slope $5/12$ approximates $\tan(\pi/8) = \sqrt{2} - 1$ to within $|5/12 - (\sqrt{2}-1)| < 0.0025$, contributing angle discrepancy $|\arctan(5/12) - \pi/8| / (2\pi) < 0.001$ turns relative to the exact octant boundary. Rounding to the nearest octant center $q_j / 8$ adds at most $1/16 = 0.0625$ turns. Thus, by the triangle inequality, for every $j$:
$$
\| q_j / 8 - 2^j (k / N) \|_{\mathbb{R}/\mathbb{Z}} < 0.0625 + 0.015 + 0.001 = 0.0785 < \frac{1}{8}.
$$

We prove by backward induction on $j = L_{\mathrm{kit}} - 1, \dots, 0$ that $\beta_{\mathrm{curr}}$ after step $j$ satisfies
$$
\|\beta_{\mathrm{curr}} - 2^j(k/N)\|_{\mathbb{R}/\mathbb{Z}} < 2^{-(L_{\mathrm{kit}} + 2 - j)}.
$$
- *Base case ($j = L_{\mathrm{kit}} - 1$):* $\beta_{\mathrm{curr}} = q_j / 8$ satisfies $\|\beta_{\mathrm{curr}} - 2^{L_{\mathrm{kit}}-1}(k/N)\|_{\mathbb{R}/\mathbb{Z}} < 1/8 = 2^{-3}$.
- *Inductive step ($j+1 \to j$):* Assume $\|\beta_{\mathrm{old}} - 2\theta\|_{\mathbb{R}/\mathbb{Z}} < \varepsilon_{j+1} = 2^{-(L_{\mathrm{kit}} + 1 - j)} \le 1/8$, where $\theta = 2^j(k/N)\bmod 1$. The two candidates $\alpha_z = (z + \beta_{\mathrm{old}})/2$ ($z \in \{0, 1\}$) differ by $1/2$ modulo $1$. One candidate, say $\alpha_{z^*}$, satisfies $\|\alpha_{z^*} - \theta\|_{\mathbb{R}/\mathbb{Z}} = \frac{1}{2}\|\beta_{\mathrm{old}} - 2\theta\|_{\mathbb{R}/\mathbb{Z}} < \varepsilon_{j+1}/2 \le 1/16$, while the other satisfies $\|\alpha_{1-z^*} - \theta\|_{\mathbb{R}/\mathbb{Z}} = \frac{1}{2} - \|\alpha_{z^*} - \theta\|_{\mathbb{R}/\mathbb{Z}} > 7/16$. Since $\|q_j / 8 - \theta\|_{\mathbb{R}/\mathbb{Z}} < 1/8$, the triangle inequality gives
  $$
  \|\alpha_{z^*} - q_j / 8\|_{\mathbb{R}/\mathbb{Z}} < \frac{1}{16} + \frac{1}{8} = \frac{3}{16} < \frac{5}{16} = \frac{7}{16} - \frac{1}{8} < \|\alpha_{1-z^*} - q_j / 8\|_{\mathbb{R}/\mathbb{Z}}.
  $$
  Hence the algorithm always selects $z^*$, yielding error $< \varepsilon_{j+1}/2 = 2^{-(L_{\mathrm{kit}} + 2 - j)}$.

By induction, after $j = 0$, the circular error satisfies
$$
\|\beta_{\mathrm{curr}} - k/N\|_{\mathbb{R}/\mathbb{Z}} < 2^{-(L_{\mathrm{kit}} + 2)} = 2^{-(n+4)} < \frac{1}{2N}
$$
(since $N \le 2^n$). Since $k / N$ is an integer multiple of $1/N$, the unique integer minimizing $|\hat{k} - k|$ when $\|\beta_{\mathrm{curr}} - k/N\|_{\mathbb{R}/\mathbb{Z}} < 1/(2N)$ is $\hat{k} = k$. Thus $\operatorname{round}(\beta_{\mathrm{curr}} N) \bmod N = k$ with probability at least $1 - 2^{-3n - 80}$. $\square$

---

## 4. Analysis of `SubgridSearch`

Fix a single call $\mathrm{SubgridSearch}(s_{\mathrm{est}}, D)$ with $\delta = (s - s_{\mathrm{est}}) \bmod^* N$ and $\theta = (D \delta / N) \bmod 1$.

### 4.1 Coupling to ideal Fourier sampling and ideal QFT ancillas

For each acquired copy in a call, Lemma 3.2 couples its Fourier-label measurement to an ideal projective measurement of $k \in \{0, \dots, N-1\}$ (leaving qubit $0$ in $|\phi_k(\delta)\rangle$) with failure probability at most $2^{-3n - 80}$. Since $k$ is uniform on $\{0, \dots, N-1\}$ and $M D \le N$, the set $S_D = \{0, D, 2D, \dots, (M-1)D\}$ is a subset of $\{0, \dots, N-1\}$ of size exactly $M$. Hence:
- Each copy is accepted (i.e., $k \in S_D$) independently with probability exactly $M / N$.
- Conditional on acceptance, $r = k / D$ is uniformly random on $\{0, 1, \dots, M - 1\}$.
- Conditional on acceptance with label $r$, the kept qubit is in the exact state
  $$
  |\phi_{rD}(\delta)\rangle = \frac{|0\rangle + e^{2\pi i r (D\delta/N)}|1\rangle}{\sqrt{2}} = \frac{|0\rangle + e^{2\pi i r \theta}|1\rangle}{\sqrt{2}}.
  $$

For a single subgrid $a$, the probability of accepting fewer than $m$ copies out of $Q_{\mathrm{sub}} = \lceil 2 m N / M \rceil$ independent Bernoulli($M/N$) trials (mean $\mu \ge 2m$) is, by the multiplicative Chernoff bound $\Pr[X \le (1-\gamma)\mu] \le e^{-\gamma^2 \mu / 2}$ with $\gamma = 1/2$, at most
$$
\exp\!\left(-\frac{2m}{8}\right) = e^{-m/4} = e^{-12b}.
$$

Next, consider the phase ancilla preparation in Subroutine C.
- For $|\psi_M\rangle$, the omitted qubits $j \in \{0, \dots, b - \ell_{\max} - 2\}$ have angles $\theta_j = 2\pi \cdot 2^j / M = 2\pi / 2^{b-j}$. Since $\|P(\theta_j) - I\|_{\mathrm{op}} = 2|\sin(\theta_j/2)| \le |\theta_j|$, the sum of operator-norm truncation errors is
  $$
  \sum_{j=0}^{b-\ell_{\max}-2} \frac{2\pi}{2^{b-j}} = \sum_{d=\ell_{\max}+2}^{b} \frac{2\pi}{2^d} < \frac{2\pi}{2^{\ell_{\max}+1}} \le \frac{2\pi}{2^{27} n^2} < \frac{2^{-24}}{n^2} = \varepsilon_{\mathrm{rot}}.
  $$
- For $|\psi_G(a)\rangle$, since $0 \le a < K = 2^{g-b}$, the omitted qubits $j \in \{0, \dots, b - \ell_{\max} - 2\}$ have angles $2\pi a 2^j / G < 2\pi K 2^j / G = 2\pi / 2^{b-j}$, so their total operator-norm truncation error is also strictly less than $\varepsilon_{\mathrm{rot}}$.
- Each active qubit ($\ell_{\max} + 1$ in $|\psi_M\rangle$ and $(g-b) + \ell_{\max} + 1$ in $|\psi_G(a)\rangle$) has Solovay–Kitaev operator-norm error at most $\varepsilon_{\mathrm{rot}}$.

By subadditivity of operator norm for tensor products of unitaries and $(g-b) + 2\ell_{\max} + 4 \le g$ (Section 2.2), the prepared ancilla state $|\tilde{\psi}\rangle$ satisfies
$$
\||\tilde{\psi}\rangle - |\psi_G(a)\rangle|\psi_M\rangle\|_2 \le \bigl((g - b) + 2\ell_{\max} + 4\bigr) \varepsilon_{\mathrm{rot}} \le g \varepsilon_{\mathrm{rot}}.
$$
Since the entire loop over $t = 0, \dots, M-1$ on subgrid $a$ is a single CPTP map (using exact Clifford+T gates, exact modular additions/subtractions mod $G$ and mod $M$, exact $H^{\otimes m}$, exact OR-flag computation/uncomputation, and computational-basis measurements on the flag qubit), monotonicity of trace distance under CPTP maps guarantees that replacing $|\tilde{\psi}\rangle$ with the ideal $|\psi_G(a)\rangle|\psi_M\rangle$ changes the probability of any outcome event on subgrid $a$ by at most $g \varepsilon_{\mathrm{rot}}$. **Crucially, this error does not accumulate across the $M$ tests.**

On the ideal ancilla states, controlled addition of $r_i \bmod G$ into $|\psi_G(a)\rangle$ maps
$$
|1\rangle|\psi_G(a)\rangle = |1\rangle \frac{1}{\sqrt{G}}\sum_{y=0}^{G-1} e^{2\pi i a y / G}|y\rangle
\longmapsto |1\rangle \frac{1}{\sqrt{G}}\sum_{y=0}^{G-1} e^{2\pi i a y / G}|(y+r_i)\bmod G\rangle
= e^{-2\pi i a r_i / G} |1\rangle|\psi_G(a)\rangle,
$$
and controlled addition of $w_i = (t r_i)\bmod M$ into $|\psi_M\rangle$ gives phase $e^{-2\pi i t r_i / M} = e^{-2\pi i (tK) r_i / G}$. Together, since $u_t = a + tK$, $U_{u_t}$ applies the exact diagonal phase $e^{-2\pi i r_i u_t / G}$ to $|1\rangle$ on qubit $P_i$ while leaving $|\psi_G(a)\rangle|\psi_M\rangle$ unchanged. Writing
$$
|\Phi(\alpha)\rangle = \bigotimes_{i=1}^{m} \frac{|0\rangle + e^{2\pi i r_i \alpha}|1\rangle}{\sqrt{2}},
$$
we have
$$
\langle 0^m | H^{\otimes m} U_{u_t} | \Phi(\alpha) \rangle = \langle \Phi(u_t / G) | \Phi(\alpha) \rangle,
$$
so the projective measurement $\{|0^m\rangle\langle 0^m|, I - |0^m\rangle\langle 0^m|\}$ after $H^{\otimes m} U_{u_t}$, followed by $U_{u_t}^\dagger H^{\otimes m}$ upon flag $1$, implements the exact rank-1 projective measurement $\{P_t, I - P_t\}$ on register $P$, where
$$
P_t = |v_t\rangle\langle v_t|, \qquad |v_t\rangle = |\Phi(u_t / G)\rangle.
$$

### 4.2 Dirichlet kernel and Markov union bound

For any $\Delta \in \mathbb{R}$,
$$
|\langle \Phi(\alpha + \Delta) | \Phi(\alpha) \rangle|^2
= \prod_{i=1}^{m} \left|\frac{1 + e^{2\pi i r_i \Delta}}{2}\right|^2
= \prod_{i=1}^{m} \cos^2(\pi r_i \Delta).
$$

**Lemma 4.1 (Dirichlet kernel bound).** For every $M \ge 64$ and every $\Delta \in \mathbb{R}$ with $1/(2M) \le \|\Delta\|_{\mathbb{R}/\mathbb{Z}} \le 1/2$, we have
$$
\mathbb{E}_{r \sim \mathrm{Unif}\{0,\dots,M-1\}}[\cos^2(\pi r \Delta)] \le \frac{5}{6}.
$$
*Proof.* Using $\cos^2 x = (1 + \cos 2x)/2$ and the geometric series $\frac{1}{M}\sum_{r=0}^{M-1} e^{2\pi i r \Delta} = e^{i\pi(M-1)\Delta} \frac{\sin(\pi M \Delta)}{M \sin(\pi \Delta)}$, we obtain
$$
\mathbb{E}_r[\cos^2(\pi r \Delta)]
= \frac{1}{2} + \frac{1}{2} \cos(\pi(M-1)\Delta) \frac{\sin(\pi M \Delta)}{M \sin(\pi \Delta)}
\le \frac{1}{2} + \frac{1}{2} \left|\frac{\sin(\pi M \Delta)}{M \sin(\pi \Delta)}\right|.
$$
By periodicity and evenness, assume $1/(2M) \le \Delta \le 1/2$.
- If $\Delta \ge 3/(4M)$: by Jordan's inequality $\sin(\pi \Delta) \ge 2\Delta$ for $\Delta \in [0, 1/2]$, so $|\sin(\pi M \Delta)/(M\sin(\pi\Delta))| \le 1/(2M\Delta) \le 2/3$.
- If $1/(2M) \le \Delta \le 3/(4M)$: set $u = \pi M \Delta \in [\pi/2, 3\pi/4]$. Since $M \ge 64$, we have $\pi \Delta \le 3\pi/256 < 3\pi/64$. Because $\sin(y)/y$ is strictly decreasing on $(0, \pi]$, we have $\sin(\pi\Delta)/(\pi\Delta) \ge \sin(3\pi/64)/(3\pi/64) > 0.996$, and $\sin(u)/u \le \sin(\pi/2)/(\pi/2) = 2/\pi$. Therefore
  $$
  \left|\frac{\sin(\pi M \Delta)}{M \sin(\pi\Delta)}\right| = \frac{\sin u}{u} \cdot \frac{\pi\Delta}{\sin(\pi\Delta)} \le \frac{2/\pi}{0.996} < 0.640 < \frac{2}{3}.
  $$
In both cases, $\mathbb{E}_r[\cos^2(\pi r \Delta)] \le (1 + 2/3)/2 = 5/6$. $\square$

**Lemma 4.2 (Good-sample event on subgrid $a$).** Fix subgrid $G_a = \{u_t = a + tK : t = 0, \dots, M-1\}$ and let $\varepsilon = 2^{-3b}$. Call a point $u_t \in G_a$ *near* if $\|u_t / G - \theta\|_{\mathbb{R}/\mathbb{Z}} < 1/(2M)$, and *far* otherwise. Because distinct points of $G_a$ are separated by at least $K/G = 1/M$ on $\mathbb{R}/\mathbb{Z}$, $G_a$ contains at most one near point. Over the i.i.d. uniform choice $r_1, \dots, r_m \in \{0, \dots, M-1\}$, the event $\mathcal{G}_a$ that
1. $|\langle v_t | \Phi(\theta) \rangle| \le \varepsilon$ for every far point $u_t \in G_a$, and
2. $|\langle v_t | v_s \rangle| \le \varepsilon$ for all distinct $t, s \in \{0, \dots, M-1\}$,

fails with probability at most $2 M \cdot 2^{-6b} = 2^{1 - 5b}$.

*Proof.* Since $m = 48b$, we have the exact integer inequality $5^{48} \cdot 2^{12} < 6^{48}$, so $(5/6)^m = (5/6)^{48b} < 2^{-12b}$. For any fixed $\Delta$ with $1/(2M) \le \|\Delta\|_{\mathbb{R}/\mathbb{Z}} \le 1/2$, independence of $r_1, \dots, r_m$ and Lemma 4.1 give $\mathbb{E}[|\langle \Phi(\alpha+\Delta)|\Phi(\alpha)\rangle|^2] \le (5/6)^m < 2^{-12b}$. By Markov's inequality,
$$
\Pr\!\left[|\langle \Phi(\alpha+\Delta)|\Phi(\alpha)\rangle|^2 \ge 2^{-6b}\right] \le \frac{2^{-12b}}{2^{-6b}} = 2^{-6b}.
$$
Condition (1) covers at most $M$ far points. For condition (2), $(u_t - u_s)/G = (t - s)/M \bmod 1$ depends only on the nonzero difference $d = (t - s) \bmod M \in \{1, \dots, M-1\}$, each of which satisfies $\|d/M\|_{\mathbb{R}/\mathbb{Z}} \ge 1/M > 1/(2M)$; thus condition (2) covers only $M - 1$ distinct events. A union bound over at most $M + (M-1) < 2M$ events yields failure probability at most $2M \cdot 2^{-6b} = 2^{1-5b}$. $\square$

### 4.3 Telescoping rank-1 projector bound

**Lemma 4.3 (Subgrid acceptance and rejection probabilities).** Condition on the good-sample event $\mathcal{G}_a$ and ideal Fourier/ancilla states on subgrid $G_a$.
1. The probability that subgrid $G_a$ accepts *any* far point $u_t$ is at most $2^{-3b}$.
2. Let $a^* \in \{0, \dots, K-1\}$ be the unique subgrid containing a point $u^* = u_{t^*} \in G_{a^*}$ with $\|u^*/G - \theta\|_{\mathbb{R}/\mathbb{Z}} \le 1/(2G)$. Then $G_{a^*}$ accepts $u^*$ with probability at least $1 - 1/(10000 m)$.

*Proof.* Set $|w_0\rangle = |\Phi(\theta)\rangle$, and for $t = 0, \dots, M-1$ define recursively
$$
|w_{t+1}\rangle = (I - P_t)|w_t\rangle = |w_t\rangle - \langle v_t | w_t \rangle |v_t\rangle.
$$
By Born's rule, the exact probability of rejecting steps $0, \dots, t-1$ and accepting step $t$ is $\|P_t |w_t\rangle\|^2 = |\langle v_t | w_t \rangle|^2$, and $\||w_t\rangle\| \le \||w_0\rangle\| = 1$. Telescoping gives
$$
|w_t\rangle = |w_0\rangle - \sum_{s=0}^{t-1} \langle v_s | w_s \rangle |v_s\rangle.
$$
Let $t_0$ be the index of the unique near point on $G_a$ if one exists (and $t_0 = -1$ otherwise). For **every** far index $t \ne t_0$ (including indices $t > t_0$ after a near point rejects!), using $|\langle v_t | w_0 \rangle| \le \varepsilon$, $|\langle v_t | v_s \rangle| \le \varepsilon$ for all $s < t$, and $|\langle v_s | w_s \rangle| \le \||v_s\rangle\| \cdot \||w_s\rangle\| \le 1$, we obtain
$$
|\langle v_t | w_t \rangle| \le |\langle v_t | w_0 \rangle| + \sum_{s=0}^{t-1} |\langle v_s | w_s \rangle| \cdot |\langle v_t | v_s \rangle|
\le (t + 1)\varepsilon \le M\varepsilon = 2^{-2b}.
$$
Hence the total probability that $G_a$ accepts any far point is
$$
\sum_{t \ne t_0} |\langle v_t | w_t \rangle|^2 \le M \cdot 2^{-4b} = 2^{-3b},
$$
proving (1).

For (2), on $G_{a^*}$ we have $t_0 = t^*$. Since every $s < t^*$ is a far index, $|\langle v_s | w_s \rangle| \le M\varepsilon = 2^{-2b}$ and $|\langle v_{t^*} | v_s \rangle| \le \varepsilon = 2^{-3b}$. Therefore
$$
|\langle v_{t^*} | w_{t^*} \rangle| \ge |\langle v_{t^*} | w_0 \rangle| - \sum_{s=0}^{t^*-1} |\langle v_s | w_s \rangle|\,|\langle v_{t^*} | v_s \rangle|
\ge |\langle v_{t^*} | w_0 \rangle| - M^2 \varepsilon^2 = |\langle v_{t^*} | w_0 \rangle| - 2^{-4b}.
$$
Now $|\pi r_i (u^*/G - \theta)| \le \pi M / (2G) = \pi / (2K)$ for every $i = 1, \dots, m$. Using $\cos^2 x = 1 - \sin^2 x \ge 1 - x^2$ and Bernoulli's inequality $(1 - z)^m \ge 1 - m z$, together with $K \ge 256 m$:
$$
|\langle v_{t^*} | w_0 \rangle|^2 \ge \left(1 - \frac{\pi^2}{4K^2}\right)^m \ge 1 - \frac{m\pi^2}{4K^2} \ge 1 - \frac{\pi^2}{4 \cdot 256^2 \cdot m} > 1 - \frac{1}{20000 m}.
$$
Since $\sqrt{1 - z} \ge 1 - z$ for $z \in [0, 1]$, we get $|\langle v_{t^*} | w_{t^*} \rangle| \ge 1 - 1/(20000m) - 2^{-4b}$. Squaring gives
$$
|\langle v_{t^*} | w_{t^*} \rangle|^2 \ge 1 - \frac{1}{10000 m}
$$
for all $b \ge 256$ (since $2^{-4b} = 2^{-1024} \ll 1/(100000 m)$, and in fact $\frac{1}{20000m} > \frac{\pi^2}{262144 m} + 2^{-1024}$ by a wide margin: $\frac{1}{20000} = 5.0 \times 10^{-5}$ vs $\frac{\pi^2}{262144} \approx 3.77 \times 10^{-5}$). $\square$

### 4.4 Combined guarantee for one call to `SubgridSearch`

Combining Sections 4.1–4.3 via a union bound over all $K$ subgrids: a single call to `SubgridSearch` returns a value $u_{\mathrm{acc}} \in \{0, \dots, G-1\}$ satisfying
$$
\|u_{\mathrm{acc}} / G - \theta\|_{\mathbb{R}/\mathbb{Z}} < \frac{1}{2M}
$$
(stopping at the first subgrid that accepts — either a near point on an earlier subgrid or $u^*$ on $G_{a^*}$), except with failure probability at most
$$
p_{\mathrm{call}} = K \cdot e^{-12b} + K Q_{\mathrm{sub}} \cdot 2^{-3n - 80} + K g \varepsilon_{\mathrm{rot}} + K \cdot 2^{1 - 5b} + K \cdot 2^{-3b} + \frac{1}{10000 m}.
$$

---

## 5. Radius Contraction and Overall Success Probability

### Lemma 5.1 (Stage invariants and deterministic termination)
Suppose every call to `SubgridSearch` in Stages $0, 1, \dots, j-1$ succeeds (returns $u_{\mathrm{acc}}$ with $\|u_{\mathrm{acc}}/G - \theta\|_{\mathbb{R}/\mathbb{Z}} < 1/(2M)$). Then:
1. After Stage 0, $|(s - s_{\mathrm{est}}) \bmod^* N| \le R_1 = \lfloor N / M \rfloor$.
2. For each Stage $j \ge 1$ entering with $R_j \ge M / 4$ and $|(s - s_{\mathrm{est},j}) \bmod^* N| \le R_j$: the multiplier $D_j = \lfloor N / (4 R_j) \rfloor$ satisfies $1 \le D_j$, $M D_j \le N$, $D_j R_j / N \le 1/4$, and $D_j \ge N / (5 R_j)$; after the update, $|(s - s_{\mathrm{est},j+1}) \bmod^* N| \le R_{j+1} = \lfloor 3 R_j / M \rfloor + 1 \le R_j / 2^{b-3}$.
3. On **every** execution branch (whether succeeding or aborting), the loop runs for at most $J_{\max} - 1 = \lceil n / (b - 3) \rceil$ iterations, and upon entering Stage 3 (when not aborted) we always have $R < M / 4$.

*Proof.*
1. In Stage 0, $D_0 = 1$, $\theta_0 = (s/N)\bmod 1$, and $\|u_0/G - s/N\|_{\mathbb{R}/\mathbb{Z}} < 1/(2M)$. Since $s_{\mathrm{est},1} = \operatorname{round}(u_0 N / G) \bmod N$, we have $\|s_{\mathrm{est},1}/N - u_0/G\|_{\mathbb{R}/\mathbb{Z}} \le 1/(2N)$. By the triangle inequality and $N \ge M$,
   $$
   \|(s - s_{\mathrm{est},1})/N\|_{\mathbb{R}/\mathbb{Z}} < \frac{1}{2M} + \frac{1}{2N} \le \frac{1}{M},
   $$
   so $|(s - s_{\mathrm{est},1}) \bmod^* N| \le \lfloor N / M \rfloor = R_1$.
2. Since $R_j \le R_1 \le N / M$ and $M \ge 2^{256}$, we have $4 R_j \le 4N/M < N$, so $D_j = \lfloor N/(4R_j) \rfloor \ge 1$. Clearly $D_j \le N/(4R_j)$, so $D_j R_j / N \le 1/4$ and (using $R_j \ge M/4$) $M D_j \le M N / (4 R_j) \le N$. Also
   $$
   D_j > \frac{N}{4R_j} - 1 = \frac{N}{4R_j}\left(1 - \frac{4R_j}{N}\right) \ge \frac{N}{4R_j}\left(1 - \frac{4}{M}\right) \ge \frac{N}{5R_j}.
   $$
   Let $\delta_j = (s - s_{\mathrm{est},j}) \bmod^* N \in [-R_j, R_j]$ and $\theta_j = D_j \delta_j / N \in [-1/4, 1/4]$. Since $\hat{\theta}_j = \tilde{u}_j / G \in (-1/2, 1/2]$ satisfies $\|\hat{\theta}_j - \theta_j\|_{\mathbb{R}/\mathbb{Z}} < 1/(2M) < 1/4$, there is no wrap-around across $\pm 1/2$: $|\hat{\theta}_j - \theta_j| < 1/(2M)$. Thus for $\mathrm{step}_j = \operatorname{round}(\tilde{u}_j N / (G D_j)) = \operatorname{round}(\hat{\theta}_j N / D_j)$,
   $$
   |\mathrm{step}_j - \delta_j| \le \frac{1}{2} + |\hat{\theta}_j - \theta_j| \frac{N}{D_j} < \frac{1}{2} + \frac{1}{2M} \cdot 5 R_j = \frac{5 R_j}{2M} + \frac{1}{2} < \frac{3 R_j}{M} + 1.
   $$
   Since $|\mathrm{step}_j - \delta_j|$ is an integer, $|\mathrm{step}_j - \delta_j| \le \lfloor 3 R_j / M \rfloor + 1 = R_{j+1}$. Since $R_j \ge M/4$, we have $1 \le 4 R_j / M$, so
   $$
   R_{j+1} \le \frac{3R_j}{M} + 1 \le \frac{7 R_j}{M} < \frac{8 R_j}{M} = \frac{R_j}{2^{b-3}}.
   $$
3. Since $R_1 = \lfloor N/M \rfloor < 2^n$, after $J_{\max} - 1 = \lceil n / (b - 3) \rceil$ contractions we have $R_{J_{\max}} \le R_1 / 2^{(J_{\max}-1)(b-3)} < 2^n / 2^n = 1 < M/4$. (If $R_j < M/4$ occurs earlier, the loop exits earlier.) $\square$

### Theorem 5.2 (Unconditional full-secret success probability $> 3/4$)
For every integer $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$, LINSPACE-SUBGRID-EH outputs $s$ with unconditional probability strictly greater than $3/4$ (hence at least $2/3$).

*Proof.* For $n < 4096$, Section 2.1 gives failure probability $< 1/16 < 1/4$. For $n \ge 4096$, there are at most $J_{\max}$ calls to `SubgridSearch`. In Stage 3, $R < M/4$ is an integer, so $2R + 1 \le M/2 - 1 < M/2$ candidates are tested, each with $k_{\mathrm{fin}} = b + 10$ fresh X-basis tests; the correct $s$ always passes, and by the union bound the probability that any wrong candidate passes before $s$ is at most $(M/2) \cdot 2^{-(b+10)} = 2^{-11}$.

Summing all failure probabilities via the union bound (with $b \ge 256$, $m = 48b$, $K < 512 m$, $J_{\max} \le n$, $g \le 4\sqrt{n} + \log_2 n + 20$, and total samples $Q_{\max} \le J_{\max} K Q_{\mathrm{sub}} + (M/2)(b+10) < 2^{n+10}$):
- Sample-collection Chernoff: $J_{\max} K e^{-12b} < 2^{-4000}$.
- Kitaev QPE error: $Q_{\max} \cdot 2^{-3n - 80} < 2^{-2n - 70} < 2^{-8000}$.
- Phase-state preparation error:
  $$
  J_{\max} K g \varepsilon_{\mathrm{rot}} = J_{\max} K g \cdot \frac{2^{-24}}{n^2}.
  $$
  Since $J_{\max} = \lceil n/(b-3) \rceil + 1 \le n / (4\sqrt{n}-7) + 2$, $K < 512 \cdot 48 \cdot 4 \sqrt{n} = 98304 \sqrt{n}$, and $g - b = \lceil\log_2(256m)\rceil < \log_2(2^{16}\sqrt{n}) + 1 = 17 + \frac{1}{2}\log_2 n$, we have for all $n \ge 4096$:
  - $J_{\max} \le 0.3 \sqrt{n}$ (since $4\sqrt{n}-7 \ge 249 = \frac{249}{64}\sqrt{n} > 3.89\sqrt{n}$, so $n/(4\sqrt{n}-7) + 2 < 0.258\sqrt{n} + 0.032\sqrt{n} = 0.29\sqrt{n}$),
  - $K < 98304 \sqrt{n}$,
  - $g \le 4.5 \sqrt{n}$ (since $17 + \frac{1}{2}\log_2 n \le 0.5\sqrt{n}$ for all $n \ge 4096$: at $n=4096$, $23 \le 32$, and the derivative of $0.5\sqrt{n} - 0.5\log_2 n - 17$ is positive for all $n \ge 9$).
  Hence $J_{\max} K g \le 0.3 \times 98304 \times 4.5 \cdot n^{3/2} < 2^{18} n^{3/2}$, so
  $$
  J_{\max} K g \varepsilon_{\mathrm{rot}} < \frac{2^{18} n^{3/2} \cdot 2^{-24}}{n^2} = \frac{2^{-6}}{\sqrt{n}} \le \frac{1}{4096} < 0.00025.
  $$
- Markov bad-sample union bound: $J_{\max} K \cdot 2^{1-5b} < 2^{-1000}$.
- Far-point false accept: $J_{\max} K \cdot 2^{-3b} < 2^{-500}$.
- $u^*$ miss probability: $J_{\max} / (10000 m) = J_{\max} / (480000 b) < 10^{-6}$ (since $J_{\max}/b = O(n / b^2) = O(1)$).
- Final exhaustive stage: $\le 2^{-11} < 0.0005$.

The sum of all failure probabilities is strictly less than $0.001 < 1/4$ for every $n \ge 4096$. Thus unconditional full-secret recovery succeeds with probability strictly greater than $3/4$ (in particular $\ge 2/3$) for every $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$. $\square$

---

## 6. Joint Worst-Case Resource Bounds

We now verify all four resource bounds simultaneously for the single algorithm above on **every** execution branch (including aborts and all failed/discarded copies) in `dcp-uniform-clifford-t-bit-operations-v1`. For $n < 4096$, every resource is $O(1)$, which is absorbed by the absolute big-O constants. Assume $n \ge 4096$.

### 6.1 Peak classical workspace $S_C(N, s) = O(n)$
At any instant during execution, the classical controller stores:
- Fixed loop variables and parameters ($N, n, b, M, m, g, G, K, L_{\mathrm{kit}}, R_{\mathrm{kit}}, J_{\max}, Q_{\mathrm{sub}}, k_{\mathrm{fin}}, s_{\mathrm{est}}, R, D, j, a, t, q, \mathrm{cnt}$): $O(n)$ bits (each integer is at most $O(n)$ bits; the largest, $Q_{\mathrm{sub}} \cdot 2$, is $O(n)$ bits).
- The array $r[1..m]$ of $m$ integers of $b$ bits each: $m \cdot b = 48 b^2 \le 48 \cdot 16 n = 768 n$ bits.
- Exact integer arithmetic temporaries for $c_j$, $\operatorname{divmod}$, $\operatorname{round}$, and $(t \cdot r[i]) \bmod M$: $O(n)$ bits (reused between operations).
- Kitaev QPE accumulator $\beta_{\mathrm{curr}}$ ($n+4$ bits) and counters $C_{\mathrm{cos}}, C_{\mathrm{sin}}$ ($O(\log n)$ bits): $O(n)$ bits.
- Recursive Solovay–Kitaev synthesis (Subroutine C): recursion depth $O(\log\log(1/\varepsilon_{\mathrm{rot}})) = O(\log\log n)$, storing $O(1)$ matrices of precision $O(\log n)$ bits per level plus trigonometric series workspace, streaming emitted gates directly without buffering: $O(\log^2 n) = o(n)$ bits.
- Uniform circuit generator state for ripple-carry modular arithmetic and OR-flag gates: $O(\log n)$ bits.

No table of size exponential in $n$ or $\sqrt{n}$ is ever stored. Summing all components gives deterministic peak classical space
$$
S_C(N, s) = O(n) \text{ bits}, \qquad B_C(n) = n, \qquad g(B_C) = 0.
$$

### 6.2 Peak quantum workspace $S_Q(N, s) = O(n)$
At any instant during execution, the allocated qubits consist of:
- Phase register $P$: $m = 48 b \le 192 \sqrt{n} = O(\sqrt{n})$ qubits.
- Phase ancillas $|\psi_G(a)\rangle \otimes |\psi_M\rangle$: $g + b = 2b + \lceil\log_2(256 m)\rceil = O(\sqrt{n})$ qubits.
- Temporary ancillas for the OR-flag computation in `SubgridSearch`: $m = O(\sqrt{n})$ qubits (1 flag qubit plus $m - 1$ temporary ancillas, uncomputed and reused between steps).
- One active source copy ($n + 1$ qubits), one Kitaev ancilla qubit, and reversible modular-arithmetic ancillas for mod-$N$, mod-$G$, and mod-$M$ operations: $O(n)$ qubits (reused between samples and gates).
- Single-qubit Solovay–Kitaev target qubit (part of $|\psi_G(a)\rangle$ or $|\psi_M\rangle$): $0$ additional qubits.

All discarded copies are released before the next copy is acquired. Therefore deterministic peak quantum space is
$$
S_Q(N, s) = O(n) \text{ qubits}, \qquad B_Q(n) = n, \qquad g(B_Q) = 0.
$$
Consequently, every classical indexed access and classically addressed gate incurs an address charge of $\lceil \log_2(S_C + S_Q + 2) \rceil = O(\log n)$ bit operations.

### 6.3 Total acquired source copies $Q(N, s) = O(2^{n - 3n^{1/2}})$
On every execution branch, there are at most $J_{\max}$ calls to `SubgridSearch`, each calling at most $K$ subgrids, each acquiring at most $Q_{\mathrm{sub}} = \lceil 2 m N / M \rceil$ copies; Stage 3 tests at most $M/2$ candidates with $k_{\mathrm{fin}} = b + 10$ copies each. Thus
$$
Q(N, s) \le J_{\max} K \left\lceil \frac{2 m N}{M} \right\rceil + \frac{M}{2}(b + 10).
$$
Since $N \le 2^n$ and $b = 4\lfloor\sqrt{n}\rfloor > 4\sqrt{n} - 4$, we have $N / M < 16 \cdot 2^{n - 4\sqrt{n}}$. Also $J_{\max} = O(\sqrt{n})$, $K = O(\sqrt{n})$, and $m = O(\sqrt{n})$, so $J_{\max} K (2m) = O(n^{3/2})$. Meanwhile $M = 2^b \le 2^{n/16} \ll 2^{n - 4\sqrt{n}}$ (since $n - 4\sqrt{n} \ge \frac{15}{16}n \gg \frac{1}{16}n$ for $n \ge 4096$). Therefore
$$
Q(N, s) = O\!\left(n^{3/2} \cdot 2^{n - 4\sqrt{n}}\right).
$$
Since $n^{3/2} \cdot 2^{-\sqrt{n}} = O(1)$ (in fact $n^{3/2} \cdot 2^{-\sqrt{n}} < n^5 (\log_2 n) 2^{-\sqrt{n}} < 1$ for all $n \ge 4096$, proved below), we obtain
$$
Q(N, s) = O\!\left(2^{n - 3n^{1/2}}\right), \qquad B_{\mathrm{samples}}(n) = 2^{n - 3n^{1/2}}, \qquad g(B_{\mathrm{samples}}) = 1.
$$
Check of $g(B_{\mathrm{samples}})$: $\log_2 B_{\mathrm{samples}}(n) = n - 3n^{1/2} > 2$ for $n \ge 4096$, so
$$
g(B_{\mathrm{samples}}) = \limsup_{n \to \infty} \frac{\log_2(n - 3n^{1/2})}{\log_2 n} = 1.
$$

### 6.4 Total sequential work $T(N, s) = O(2^{n - 3n^{1/2}})$
Sum all work over every execution branch (including source acquisition at $n+1$ work/copy, address cost $O(\log n)$ per memory access or classically addressed gate, circuit generation, initialization, measurements, arithmetic, and Solovay–Kitaev synthesis):

1. **Sample collection across all $\le J_{\max} K$ subgrids:** At most $J_{\max} K Q_{\mathrm{sub}} = O(n^{3/2} 2^{n - 4\sqrt{n}})$ copies. Each copy incurs:
   - Source acquisition: $n + 1$.
   - Controlled subtraction $U_{-s_{\mathrm{est}}}$: $O(n)$ gates $\times$ $O(\log n)$ address/generation cost $= O(n \log n)$.
   - Kitaev QPE (Subroutine B): $L_{\mathrm{kit}} = n + 2$ levels. At each level, computing $c_j = 2^j \bmod N$ via binary exponentiation takes $O(n^2 \log n)$ bit ops (negligible); $2 R_{\mathrm{kit}} = 3200(n+30)$ runs of controlled-$U_{+c_j}$ take $O(n \cdot n \log n) = O(n^2 \log n)$ work; the integer octant test and dyadic update take $O(n)$ bit ops. Total per sample: $O(n \cdot n^2 \log n) = O(n^3 \log n)$ bit operations.
   - Integer division $\operatorname{divmod}(\hat{k}, D)$: $O(n^2)$ bit ops.
   - Total sample-collection work:
     $$
     O\!\left(n^{3/2} 2^{n - 4\sqrt{n}} \cdot n^3 \log n\right) = O\!\left(n^{9/2} (\log_2 n) \cdot 2^{n - 4\sqrt{n}}\right).
     $$
2. **Phase-ancilla preparation across all $\le J_{\max} K$ subgrids:** At most $(g-b) + 2\ell_{\max} + 2 = O(\log n)$ single-qubit phase gates per subgrid, each synthesized by recursive Solovay–Kitaev (Dawson–Nielsen 2006) to accuracy $\varepsilon_{\mathrm{rot}} = 2^{-24} n^{-2}$ in $O(\log^{3.97}(n))$ Clifford+T gates, each paid at $O(\log n)$ address/generation cost, plus $O(\operatorname{polylog} n)$ classical trigonometric evaluation. Total across all $J_{\max} K = O(n)$ subgrids: $O(n \cdot \operatorname{polylog} n) = o(2^{n - 4\sqrt{n}})$.
3. **Interleaved projective tests across all $\le J_{\max} K$ subgrids:** At most $M = 2^b$ steps per subgrid. Each step performs $m = O(\sqrt{n})$ iterations of computing $w_i = (t r_i) \bmod M$ ($O(b^2) = O(n)$ bit ops), controlled mod-$G$ and mod-$M$ addition/subtraction ($O(g \log n) = O(\sqrt{n}\log n)$ work), plus $H^{\otimes m}$ and OR-flag compute/uncompute ($O(m \log n) = O(\sqrt{n}\log n)$ work). Total per subgrid: $O(M \cdot n^{3/2})$. Total across all $J_{\max} K = O(n)$ subgrids: $O(2^b \cdot n^{5/2}) \le O(2^{n/16} n^{5/2}) = o(2^{n - 4\sqrt{n}})$.
4. **Stage 3 final exhaustive testing:** At most $M/2$ candidates $\times$ $(b+10)$ tests $\times$ $O(n \log n)$ work per test $= O(2^b n^{3/2} \log n) = o(2^{n - 4\sqrt{n}})$.
5. **Loop bookkeeping and integer updates:** At most $J_{\max} = O(\sqrt{n})$ iterations of $O(n^2)$ bit ops for rounding and parameter computation $= O(n^{5/2}) = o(2^{n - 4\sqrt{n}})$.

Summing all five terms, the total sequential work satisfies
$$
T(N, s) = O\!\left(n^{9/2} (\log_2 n) \cdot 2^{n - 4\sqrt{n}}\right).
$$
To absorb $n^{9/2}(\log_2 n)$ into $2^{\sqrt{n}}$, consider $f(n) = 5\log_2 n + \log_2(\log_2 n) - \sqrt{n}$ for $n \ge 4096$:
- Its derivative is $f'(n) = \frac{1}{\sqrt{n}}\!\left(\frac{5}{\sqrt{n}\ln 2} + \frac{1}{\sqrt{n}(\ln 2)(\ln n)} - \frac{1}{2}\right)$.
- For $n \ge 4096$, $\sqrt{n} \ge 64$, so $\frac{5}{\sqrt{n}\ln 2} + \frac{1}{\sqrt{n}(\ln 2)(\ln n)} < \frac{5}{44} + \frac{1}{360} < \frac{1}{2}$, hence $f'(n) < 0$ strictly.
- At $n = 4096$, $f(4096) = 5(12) + \log_2(12) - 64 = 60 + 3.585 - 64 = -0.415 < 0$.

Therefore $n^{9/2}(\log_2 n) 2^{-\sqrt{n}} < n^5 (\log_2 n) 2^{-\sqrt{n}} < 1$ for **every** $n \ge 4096$, proving
$$
T(N, s) = O\!\left(2^{n - 3n^{1/2}}\right), \qquad B_T(n) = 2^{n - 3n^{1/2}}, \qquad g(B_T) = 1.
$$

---

## 7. Fractional Error Tolerance

The correctness and resource proof above requires every acquired source copy to be an independent ideal coset state $\rho_s$ for the single fixed unknown secret $s \in \mathbb{Z}/N\mathbb{Z}$. It therefore proves fractional malformed-sample tolerance $\epsilon(n) = 0$ jointly with all four resource bounds and unconditional full-secret success probability $> 3/4$ for the same LINSPACE-SUBGRID-EH algorithm and configuration. No positive corruption tolerance is claimed, and this does not assert that greater tolerance is impossible.

---

## References

- A. Yu. Kitaev, A. H. Shen, and M. N. Vyalyi, *Classical and Quantum Computation*, Graduate Studies in Mathematics, Vol. 47, AMS (2002) — bit-by-bit phase estimation and Solovay–Kitaev theorem (Theorem 8.5 / Section 13).
- C. M. Dawson and M. A. Nielsen, "The Solovay–Kitaev algorithm," *Quantum Information & Computation* 6(1), 81–95 (2006) — Theorem 1: approximating any $U \in \mathrm{SU}(2)$ to operator-norm error $\varepsilon$ over a universal finite gate set (such as single-qubit Clifford+T) with $O(\log^{3.97}(1/\varepsilon))$ gates and recursive depth $O(\log\log(1/\varepsilon))$.
