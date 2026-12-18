# Adaptive Spectral Channel Model and Zero-Abort Single-Qubit Signed-Erasure Mixer (`MIX`)

This file specifies the **Adaptive Spectral Channel Model** ($\epsilon(n) = 1$) and proves that generating every leaf of **REGEV-LINSC-SUBEXP1048576-MIX** via the zero-abort single-qubit signed-erasure mixer **`MIX`** (together with boosted raw shift tests in §1 and Phase C) achieves unconditional full-secret recovery probability $> 3/4$ under every allowed provider, jointly with $T(N, s) = O(2^{2 n^{1048575/1048576}})$, $S_C(N, s) = O(n)$, $S_Q(N, s) = O(n^2)$, and $Q(N, s) = O(2^{2 n^{1/1048576}\log_2 n})$.

---

## M.1 Adaptive Spectral Channel Model

Fix any integer $N \ge 2$ and any secret $s \in \mathbb{Z}/N\mathbb{Z}$, with $n = \lceil \log_2 N \rceil$ and $\omega = e^{2\pi i / N}$. Define the orthonormal Fourier basis $|\chi_k\rangle = N^{-1/2}\sum_{y=0}^{N-1} \omega^{ky}|y\rangle$, the phase qubits $|\phi^{\mathrm{raw}}_k(s)\rangle = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, the orthonormal vectors $|v_k(s)\rangle = |\phi^{\mathrm{raw}}_k(s)\rangle \otimes |\chi_k\rangle$ ($k \in \mathbb{Z}/N\mathbb{Z}$), and the $N$-dimensional subspace $V_s = \mathrm{span}\{|v_k(s)\rangle : k \in \mathbb{Z}/N\mathbb{Z}\}$. (In terms of the negated label $\tilde{k} = (-k) \bmod N$, $|\phi^{\mathrm{raw}}_k(s)\rangle = (|0\rangle + \omega^{\tilde{k} s}|1\rangle)/\sqrt{2} = |\phi_{\tilde{k}}(s)\rangle$.)

An **allowed provider** in the Adaptive Spectral Channel Model maintains a private quantum memory register $E$ (initially independent of the solver) and answers each sequential source request $t = 1, 2, \dots, Q$ by applying an arbitrary CPTP map $\mathcal{E}_t : E \to A_t B_t E'$ (which may depend adaptively on **all earlier measurement outcomes, including any within-block label probes and all earlier solver measurements such as internal Regev subset-sum outcomes**) satisfying the following two invariants for every input memory state $\tau$ on $E$:
1. **Secret-preserving subspace support:** $\mathcal{E}_t(\tau)$ is supported entirely on $V_s \otimes E'$.
2. **Uniform nonzero Fourier character gap $2^{-10}$:** Letting $p_\tau(k) = \mathrm{Tr}\big((|v_k(s)\rangle\langle v_k(s)|_{A_t B_t} \otimes I_{E'}) \mathcal{E}_t(\tau)\big)$ denote the induced probability distribution over $k \in \mathbb{Z}/N\mathbb{Z}$, for every nonzero character $j \in \{1, \dots, N-1\}$,
   $$
   \left|\sum_{k=0}^{N-1} p_\tau(k) \, \omega^{j k}\right| \le 1 - 2^{-10}.
   $$

Every delivery ($\epsilon(n) = 1$) may be malformed and entangled with $E'$. The clean independent ideal coset state $\rho_s = N^{-1}\sum_{k=0}^{N-1}|v_k(s)\rangle\langle v_k(s)|$ has character sum $0 \le 1 - 2^{-10}$, so the clean independent model is strictly contained as a special case.

---

## M.2 Shift Invariance and Raw Shift-Test Soundness

For any classically chosen shift $v \in \{0, \dots, N-1\}$, let $\mathrm{c}\text{-}f_v$ denote the exact controlled modular subtraction gate from `primitives.md` §2.1.

**Lemma M.0 (Shift Invariance and Raw $X$-Test Discrimination).** *For every density operator $\rho_{AB E'}$ supported on $V_s \otimes E'$ with Fourier weight distribution $p(k)$ satisfying $|\sum_k p(k)\omega^{jk}| \le 1 - 2^{-10}$ for all $j \in \{1, \dots, N-1\}$, and every $v \in \{0, \dots, N-1\}$:*
1. *Let $s' = (s - v) \bmod N$. Then $(\mathrm{c}\text{-}f_v \otimes I_{E'})\rho(\mathrm{c}\text{-}f_v^\dagger \otimes I_{E'})$ is supported on $V_{s'} \otimes E'$ with the exact same Fourier weight distribution $p(k)$.*
2. *Applying $\mathrm{c}\text{-}f_v$, then $H$ to register $A$, and measuring $A$ in the computational basis yields outcome $0$ with probability $1$ when $v = s$, and with probability at most $1 - 2^{-11}$ when $v \neq s$ (uniformly over every state $\rho$ on $V_s \otimes E'$ satisfying the character gap, regardless of entanglement with $E'$).*

*Proof.* Since $S_{-v}|\chi_k\rangle = \omega^{kv}|\chi_k\rangle$, $\mathrm{c}\text{-}f_v|v_k(s)\rangle = |v_k(s')\rangle$, proving (1). Tracing out $B E'$ uses $\langle \chi_{k'}|\chi_k\rangle = \delta_{k,k'}$ to annihilate all $k \neq k'$ cross terms, giving reduced state $\rho'_A = \sum_k p(k)|\phi^{\mathrm{raw}}_k(s')\rangle\langle\phi^{\mathrm{raw}}_k(s')|$ and $X$-basis probability $\Pr[0] = \frac{1}{2} + \frac{1}{2}\mathrm{Re}(\sum_k p(k)\omega^{-ks'})$, which equals $1$ when $s' = 0$ and is at most $\frac{1}{2} + \frac{1}{2}(1 - 2^{-10}) = 1 - 2^{-11}$ when $s' \neq 0$. $\square$

**Consequences for the Finite Branch ($n < 2^{20971520}$) and Phase C ($n \ge 2^{20971520}$):**
- **Finite Branch ($n < 2^{20971520}$):** Running $r_{\mathrm{fin}} = 2^{11}(n + 2)$ sequential raw shift tests per $v \in \{0, \dots, N-1\}$ accepts $v = s$ with probability $1$ and each $v \neq s$ with probability $\le (1 - 2^{-11})^{r_{\mathrm{fin}}} \le e^{-(n+2)} < 1/(4N)$, giving unconditional success probability $> 3/4$ in $O(1)$ resources.
- **Phase C ($n \ge 2^{20971520}$):** Running $r_C = 2^{11} \cdot 10 = 20{,}480$ raw shift tests per candidate in $\mathcal{C}_{\mathrm{full}}$ ($\le 4$ candidates, $\le 81{,}920$ raw copies) accepts $s$ with probability $1$ and rejects all wrong candidates with union-bound error $\le 3 e^{-10} < 0.001$.

---

## M.3 Kitaev Decoherence and Ideal-Projection Coupling

For $n \ge 2^{20971520}$, with $r_{\mathrm{est}} = 128(B_{\mathrm{leaf}} + 4(\ell_n+1) + 100)$ (`primitives.md` §2.2), for every fixed eigenstate $|\chi_k\rangle$, the Kitaev extractor outputs a transcript $\omega_t \sim P_{\mathrm{Kit}}(\cdot \mid k)$ whose decoded label $\hat{k}(\omega_t)$ satisfies $\Pr[\hat{k}(\omega_t) \neq k] \le \varepsilon_{\mathrm{Kit}} = 4(n+2)\cdot 2^{-B_{\mathrm{leaf}}} n^{-4} \cdot 2^{-144}$.

**Lemma M.1 (Exact Decoherence and Ideal-Projection Coupling).** *Let $\rho_{A_t B_t E'}$ be any density operator supported on $V_{s'} \otimes E'$ (where $s' = (s - v) \bmod N$ after $\mathrm{c}\text{-}f_v$). Compare two CPTP operations producing $(A_t, \hat{K}_t, \Omega_t, E')$ (with $B_t$ discarded/reset):*
- *Real operation $\mathcal{R}_t$:* Run Kitaev extraction (§2.2) on $B_t$, record transcript $\Omega_t = \omega_t$ and decoded label $\hat{K}_t = \hat{k}(\omega_t)$, and reset $B_t$.
- *Idealized operation $\mathcal{I}_t$:* Projectively measure $B_t$ in $\{|\chi_k\rangle\}$ to obtain true $k$, record $\hat{K}_t = k$, classically sample $\Omega_t = \omega_t \sim P_{\mathrm{Kit}}(\cdot \mid k)$, and reset $B_t$.

*Then:*
1. *$\mathcal{I}_t(\rho) = \sum_{k=0}^{N-1}\sum_{\omega_t} P_{\mathrm{Kit}}(\omega_t \mid k) \, |\phi^{\mathrm{raw}}_k(s')\rangle\langle\phi^{\mathrm{raw}}_k(s')|_{A_t} \otimes |k\rangle\langle k|_{\hat{K}_t} \otimes |\omega_t\rangle\langle\omega_t|_{\Omega_t} \otimes \tilde{\tau}_k$ with $\mathrm{Tr}(\tilde{\tau}_k) = p(k)$. Conditioned on $(\hat{K}_t = k, \Omega_t = \omega_t)$, $A_t$ is in the pure product state $|\phi^{\mathrm{raw}}_k(s')\rangle$ completely unentangled with $E'$.*
2. *$\frac{1}{2}\|\mathcal{R}_t(\rho) - \mathcal{I}_t(\rho)\|_1 \le \varepsilon_{\mathrm{Kit}}$.*

*Proof.* By convexity of trace norm, expand any pure state $|\Psi\rangle = \sum_k |\phi^{\mathrm{raw}}_k(s')\rangle_{A_t}|\chi_k\rangle_{B_t}|\xi_k\rangle_{E'}$. Every controlled-$S_{a_j}$ acts diagonally on $\{|\chi_k\rangle\}$, so tracing out $B_t$ annihilates all $k \neq k'$ cross terms in $\mathcal{R}_t(|\Psi\rangle\langle\Psi|)$, leaving only the mismatch weight $\sum_k \|\xi_k\|^2 \Pr[\hat{k}(\omega_t) \neq k \mid k] \le \varepsilon_{\mathrm{Kit}}$. $\square$

---

## M.4 Zero-Abort Single-Qubit Signed-Erasure Mixer (`MIX`)

Every leaf of a Regev tree calls **`MIX(v)`** on a single buffered linear-sized block of
$$
B = 2^{11}(3n + 100) < 2^{13} n \qquad (\text{for } n \ge 2^{20971520})
$$
raw deliveries to produce **one** phase qubit $|w\rangle = \frac{1}{\sqrt{2}}(|0\rangle + \omega^{\alpha_{\mathrm{raw}} s'}|1\rangle)$ whose label $\alpha_{\mathrm{raw}} \in \mathbb{Z}/N\mathbb{Z}$ is pointwise $L^\infty$-uniform within $\pm \delta_{\mathrm{mix}}/N$ conditioned on the entire prior history.

### Exact Subroutine `MIX(v)`

Given a classically chosen shift $v \in \{0, \dots, N-1\}$:
1. **Buffered raw acquisition phase ($t = 1, \dots, B$):** Allocate a reusable $B$-qubit buffer $|q_1 \dots q_B\rangle$ ($B < 2^{13} n = O(n)$ qubits) and a reusable computational-basis qubit array $\tilde{k}[1..B] = \mathrm{QArray}(B, n)$ (`primitives.md` §2.5, $B n < 2^{13} n^2 = O(n^2)$ qubits, accessed one $n$-bit integer at a time via `QWrite`/`QRead` in $O(n)$ classical bits). For $t = 1, \dots, B$:
   - Acquire one raw copy on $(A_t B_t)$, apply controlled-$f_v$ (§2.1), run Kitaev extraction (§2.2) on $B_t$ to obtain $\hat{k}_t$, set $\tilde{k}_t = (N - \hat{k}_t) \bmod N$, reset $B_t$, and move $A_t$ into buffer qubit $q_t$.
   - *(No private mixer coins, sign flips, or CNOTs occur until all $B$ deliveries in the block have completed.)*
2. **Post-block signed-erasure folding:** Allocate one output qubit $|w\rangle$ initialized to $|+\rangle = H|0\rangle$ and one classical $n$-bit accumulator $\alpha_{\mathrm{raw}} = 0$. For $t = 1, \dots, B$:
   - Draw fresh private uniformly random bits $e_t \in \{0, 1\}$ and $c_t \in \{0, 1\}$ (setting $\sigma_t = (-1)^{c_t} \in \{+1, -1\}$) by measuring fresh $|+\rangle$ ancillas.
   - If $e_t = 0$: measure $q_t$ in the computational basis, discard the outcome, and reset $q_t$ to $|0\rangle$.
   - If $e_t = 1$:
     1. If $c_t = 1$, apply $X$ to $q_t$.
     2. Apply $\mathrm{CNOT}(w \to q_t)$ (control $w$, target $q_t$).
     3. Measure $q_t$ in the computational basis to obtain $z_t \in \{0, 1\}$, and reset $q_t$ to $|0\rangle$.
     4. Update $\alpha_{\mathrm{raw}} \leftarrow \big(\alpha_{\mathrm{raw}} + (1 - 2 z_t) \sigma_t \tilde{k}_t\big) \bmod N$.
3. Free the $B$-qubit buffer and $\tilde{k}[1..B]$, and return $(|w\rangle, \alpha_{\mathrm{raw}})$.

### Exact Algebraic Verification and Pointwise $L^\infty$ Uniformity

In the idealized execution ($\mathcal{I}_t$ replacing $\mathcal{R}_t$), conditioned on $(\tilde{k}_1, \dots, \tilde{k}_B)$ and $(\omega_1, \dots, \omega_B)$, the buffer is in pure product state $\bigotimes_{t=1}^B |\phi_{\tilde{k}_t}(s')\rangle$ ($s' = (s - v) \bmod N$). Let $I_1 = \{t \in [B] : e_t = 1\}$. Applying $X^{c_t}$ yields phase $\omega^{\sigma_t \tilde{k}_t s'}$ on $|1\rangle_{q_t}$ up to global phase. Applying $\mathrm{CNOT}(w \to q_t)$ for all $t \in I_1$ produces (up to global phase)
$$
\frac{1}{2^{(|I_1| + 1)/2}} \sum_{z \in \{0,1\}^{I_1}} |z\rangle \otimes \left( \omega^{\big(\sum_{t \in I_1} z_t \sigma_t \tilde{k}_t\big) s'} |0\rangle_w + \omega^{\big(\sum_{t \in I_1} (1 - z_t) \sigma_t \tilde{k}_t\big) s'} |1\rangle_w \right).
$$
Therefore:
1. Every measurement tuple $z \in \{0, 1\}^{I_1}$ occurs with **exact uniform probability $2^{-|I_1|}$**, completely independent of $(s, \tilde{\mathbf{k}}, e, \sigma)$ and all prior history $\mathcal{H}_{b-1}$ (zero aborts).
2. Factoring out the $|0\rangle_w$ global phase leaves $|w\rangle = \frac{1}{\sqrt{2}}(|0\rangle + \omega^{\alpha_{\mathrm{raw}} s'}|1\rangle)$ identically, since $(1 - z_t) - z_t = 1 - 2 z_t \in \{+1, -1\}$.

**Lemma M.2 (Pointwise $L^\infty$ Uniformity of `MIX`).** *In the idealized execution ($\mathcal{I}_t$ replacing $\mathcal{R}_t$), consider the $b$-th call to `MIX(v)` and let $\mathcal{H}_{b-1}$ denote the entire classical and quantum provider history prior to the start of block $b$. Then for every residue $u \in \mathbb{Z}/N\mathbb{Z}$,*
$$
\left| \Pr\!\left[\alpha_{\mathrm{raw}} = u \,\middle|\, \mathcal{H}_{b-1}\right] - \frac{1}{N} \right| \le \frac{\delta_{\mathrm{mix}}}{N},
$$
*where $\delta_{\mathrm{mix}} = N(1 - 2^{-11})^B < 2^{-3n - 140}$ (for all $n \ge 2^{20971520}$).*

*Proof.* Fix any nonzero character $j \in \{1, \dots, N-1\}$. Conditioned on $\mathcal{H}_{b-1}$ and $\tilde{\mathbf{k}} = (\tilde{k}_1, \dots, \tilde{k}_B)$, all private random variables $(e_t, \sigma_t, z_t)_{t=1}^B$ are mutually independent across $t$ and independent of $(\mathcal{H}_{b-1}, \tilde{\mathbf{k}})$, and $(1 - 2 z_t)\sigma_t$ is uniform on $\{+1, -1\}$, so
$$
\mathbb{E}_{e, \sigma, z}\!\left[\omega^{j \alpha_{\mathrm{raw}}} \,\middle|\, \mathcal{H}_{b-1}, \tilde{\mathbf{k}}\right] = \prod_{t=1}^B \Phi_t(j; \tilde{k}_t), \qquad
\Phi_t(j; \tilde{k}_t) = \frac{1}{2} + \frac{1}{2}\cos\!\left(\frac{2\pi j \tilde{k}_t}{N}\right) = \cos^2\!\left(\frac{\pi j \tilde{k}_t}{N}\right) \in [0, 1].
$$
Let $\mathcal{F}_{t-1}$ be $\mathcal{H}_{b-1}$ together with $(\tilde{k}_1, \omega_1, \dots, \tilde{k}_{t-1}, \omega_{t-1})$. Conditioned on $\mathcal{F}_{t-1}$, the provider's memory is in a definite normalized density state $\tau_t$, so by §M.1 and Lemma M.0(1), $\mathbb{E}[\cos(2\pi j \tilde{k}_t / N) \mid \mathcal{F}_{t-1}] \le 1 - 2^{-10}$, hence
$$
\mathbb{E}\!\left[\Phi_t(j; \tilde{k}_t) \,\middle|\, \mathcal{F}_{t-1}\right] \le \frac{1 + (1 - 2^{-10})}{2} = 1 - 2^{-11}.
$$
Since every factor $\Phi_t \ge 0$, backward induction over $t = B, B-1, \dots, 1$ yields $0 \le \mathbb{E}[\omega^{j \alpha_{\mathrm{raw}}} \mid \mathcal{H}_{b-1}] \le (1 - 2^{-11})^B$. By discrete Fourier inversion on $\mathbb{Z}/N\mathbb{Z}$, for every $u \in \mathbb{Z}/N\mathbb{Z}$,
$$
\left|\Pr[\alpha_{\mathrm{raw}} = u \mid \mathcal{H}_{b-1}] - \frac{1}{N}\right| = \frac{1}{N}\left|\sum_{j=1}^{N-1} \omega^{-j u}\,\mathbb{E}[\omega^{j \alpha_{\mathrm{raw}}} \mid \mathcal{H}_{b-1}]\right| \le \frac{N - 1}{N}(1 - 2^{-11})^B < \frac{\delta_{\mathrm{mix}}}{N}.
$$
With $N \le 2^n$ and $B = 2^{11}(3n + 100)$, $\delta_{\mathrm{mix}} \le 2^n e^{-(3n+100)} < 2^{n - 4.32 n - 144} < 2^{-3n - 140}$. $\square$

**Corollary M.3 (Preservation under Modular Projections).** *Under the hypotheses of Lemma M.2:*
1. *(Invertible scaling mod $N$, Phase A Case 2):* For $M_{\mathrm{mult}} \in (\mathbb{Z}/N\mathbb{Z})^\times$, $\alpha = (M_{\mathrm{mult}}^{-1}\alpha_{\mathrm{raw}}) \bmod N$ satisfies $|\Pr[\alpha = u \mid \mathcal{H}_{b-1}] - N^{-1}| \le \delta_{\mathrm{mix}} N^{-1}$.
2. *(Power-of-two projection, Phase B):* For $2^{a_{\mathrm{rem}}} \mid N$, $\alpha = \alpha_{\mathrm{raw}} \bmod 2^{a_{\mathrm{rem}}}$ satisfies $|\Pr[\alpha = u \mid \mathcal{H}_{b-1}] - 2^{-a_{\mathrm{rem}}}| \le \delta_{\mathrm{mix}} 2^{-a_{\mathrm{rem}}}$.
3. *(Dual-CRT bijection, Phase A Case 1):* For $N = 2^a N_{\mathrm{odd}}$ and $u_B N_{\mathrm{odd}} + v_B 2^a = 1$, $\alpha_1 = (u_B \alpha_{\mathrm{raw}}) \bmod 2^a$ and $\alpha_2 = (v_B \alpha_{\mathrm{raw}}) \bmod N_{\mathrm{odd}}$ satisfy $|\Pr[(\alpha_1, \alpha_2) = (u_1, u_2) \mid \mathcal{H}_{b-1}] - N^{-1}| \le \delta_{\mathrm{mix}} N^{-1}$. $\square$

**Theorem M.4 (End-to-End Ideal-Projection Coupling and Resource Overhead).** *For every $N \ge 2$ with $n \ge 2^{20971520}$, every $s \in \mathbb{Z}/N\mathbb{Z}$, and every provider in the Adaptive Spectral Channel Model:*
1. *Let $N_{\mathrm{leaves,total}} \le (5 d_{\max} + 2) K \cdot 2^{B_{\mathrm{leaf}}}$ be the deterministic upper bound on total `MIX` calls across Phases A and B (`proof.md` §5.1). Then total raw deliveries across Phases A, B, and C satisfy $Q_{\mathrm{raw}} \le N_{\mathrm{leaves,total}} B + 81{,}920 < 2^{B_{\mathrm{leaf}} + 30} n^2 = O(2^{2 n^{1/1048576}\log_2 n})$ on every branch.*
2. *Replacing every real Kitaev extraction $\mathcal{R}_t$ by $\mathcal{I}_t$ across Phases A and B changes the final output distribution of Phases A and B by total variation distance at most $Q_{\mathrm{raw}}\varepsilon_{\mathrm{Kit}} < 2^{B_{\mathrm{leaf}} + 30} n^2 \cdot 4(n+2) \cdot 2^{-B_{\mathrm{leaf}}} n^{-4} \cdot 2^{-144} < 2^{-100} < 0.001$.*
3. *Each call to `MIX(v)` uses $B + O(B n) = O(n^2)$ reusable qubits (storing $\tilde{k}[1..B]$ in $\mathrm{QArray}(B, n)$ via `primitives.md` §2.5), $O(n)$ reusable classical bits, and $O(B \cdot n^{2 + 1/1048576}(\log_2 n)^2) = O(n^4)$ charged work.*

*Proof.* Immediate from Lemma M.1(2), the triangle and data-processing inequalities for trace distance, and `primitives.md` §2.2 (with $(5 d_{\max} + 2)K < 2^{15} n$ proved in `proof.md` §5.1 and $B < 2^{13} n$). $\square$
