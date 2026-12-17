# Adaptive Spectral Channel Model and Linear-Sample Affine-Subspace Leaf Mixer (`LEAFMIX`)

This file specifies the **Adaptive Spectral Channel Model** ($\epsilon(n) = 1$) and proves that generating every collimation leaf via the affine-subspace signed-erasure leaf mixer **`LEAFMIX`** (together with boosted raw shift tests in §1 and Phase C) yields **CHUNKLOW-LOG64-LEAFMIX** with unconditional full-secret recovery probability $> 3/4$ under every allowed provider, jointly with $T(N,s) = O(n^{387/128} (\log_2 n)^3 2^{64 n / \log_2 n})$, $S_C(N,s) = O(n^{65/64} (\log_2 n)^2 2^{64 n / \log_2 n})$, $S_Q(N,s) = O(n)$, and **near-linear raw sample complexity $Q(N,s) = O(n^{131/128} (\log_2 n)^4) = o(n^{103/100})$**.

---

## M.1 Adaptive Spectral Channel Model

Fix any integer $N \ge 2$ and any secret $s \in \mathbb{Z}/N\mathbb{Z}$, with $n = \lceil \log_2 N \rceil$ and $\omega = e^{2\pi i / N}$. Define the orthonormal Fourier basis $|\chi_k\rangle = N^{-1/2}\sum_{y=0}^{N-1} \omega^{ky} |y\rangle$, the phase qubits $|\phi^{\mathrm{raw}}_k(s)\rangle = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, the orthonormal vectors $|v_k(s)\rangle = |\phi^{\mathrm{raw}}_k(s)\rangle \otimes |\chi_k\rangle$ ($k \in \mathbb{Z}/N\mathbb{Z}$), and the $N$-dimensional subspace $V_s = \mathrm{span}\{|v_k(s)\rangle : k \in \mathbb{Z}/N\mathbb{Z}\}$. (In terms of the negated label $\tilde{k} = (-k) \bmod N$ used in `proof.md` and `primitives.md`, $|\phi^{\mathrm{raw}}_k(s)\rangle = (|0\rangle + \omega^{\tilde{k} s}|1\rangle)/\sqrt{2} = |\phi_{\tilde{k}}(s)\rangle$.)

An **allowed provider** in the Adaptive Spectral Channel Model maintains a private quantum memory register $E$ (initially in an arbitrary state) and answers each sequential source request $t = 1, 2, \dots, Q$ by applying an arbitrary CPTP map $\mathcal{E}_t : E \to A_t B_t E'$ (which may depend adaptively on **all earlier measurement outcomes, including any within-block label probes and all earlier solver measurements such as internal merge outcomes**) satisfying the following two invariants for every input memory state $\tau$ on $E$:
1. **Secret-preserving subspace support:** $\mathcal{E}_t(\tau)$ is supported entirely on $V_s \otimes E'$.
2. **Uniform nonzero Fourier character gap $2^{-10}$:** Letting $p_\tau(k) = \mathrm{Tr}\big((|v_k(s)\rangle\langle v_k(s)|_{A_t B_t} \otimes I_{E'}) \mathcal{E}_t(\tau)\big)$ denote the induced probability distribution over $k \in \mathbb{Z}/N\mathbb{Z}$, for every nonzero character $j \in \{1, \dots, N-1\}$,
   $$
   \left| \sum_{k=0}^{N-1} p_\tau(k) \, \omega^{j k} \right| \le 1 - 2^{-10}.
   $$

No assumption is made on the fraction of clean vs. malformed deliveries: every delivery ($\epsilon(n) = 1$) may be malformed and entangled with $E'$. Note that the clean independent ideal coset state $\rho_s = N^{-1}\sum_{k=0}^{N-1} |v_k(s)\rangle\langle v_k(s)|$ has $p_\tau(k) = 1/N$ and character sum $0 \le 1 - 2^{-10}$, so the clean independent model is strictly contained as a special case.

---

## M.2 Shift Invariance and Raw Shift-Test Soundness

For any classically chosen shift $v \in \{0, \dots, N-1\}$, let $\mathrm{c}\text{-}f_v$ denote the exact controlled modular subtraction gate from `primitives.md` §2.1: $|0\rangle|y\rangle \mapsto |0\rangle|y\rangle$ and $|1\rangle|y\rangle \mapsto |1\rangle|(y - v)\bmod N\rangle$.

**Lemma M.0 (Shift Invariance and Raw $X$-Test Discrimination).** *For every density operator $\rho_{AB E'}$ supported on $V_s \otimes E'$ with Fourier weight distribution $p(k) = \mathrm{Tr}((|v_k(s)\rangle\langle v_k(s)| \otimes I_{E'})\rho)$ satisfying $|\sum_k p(k)\omega^{jk}| \le 1 - 2^{-10}$ for all $j \in \{1, \dots, N-1\}$, and every $v \in \{0, \dots, N-1\}$:*
1. *Let $s' = (s - v)\bmod N$. Then $(\mathrm{c}\text{-}f_v \otimes I_{E'}) \rho (\mathrm{c}\text{-}f_v^\dagger \otimes I_{E'})$ is supported on $V_{s'} \otimes E'$ with the **exact same** Fourier weight distribution $p(k)$ (and therefore the exact same uniform character gap $2^{-10}$).*
2. *If one applies $\mathrm{c}\text{-}f_v$, then $H$ to register $A$, and measures $A$ in the computational basis (discarding $B$):*
   - *When $v = s$, the outcome is $0$ with probability $1$.*
   - *When $v \neq s$, the outcome is $0$ with probability at most $1 - 2^{-11}$ (uniformly over every state $\rho$ on $V_s \otimes E'$ satisfying the character gap, regardless of entanglement with $E'$).*

*Proof.* On any basis vector $|v_k(s)\rangle = \frac{1}{\sqrt{2}}(|0\rangle|\chi_k\rangle + \omega^{-ks}|1\rangle|\chi_k\rangle)$, since $S_{-v}|\chi_k\rangle = N^{-1/2}\sum_y \omega^{ky}|(y-v)\bmod N\rangle = \omega^{kv}|\chi_k\rangle$, we have
$$
\mathrm{c}\text{-}f_v |v_k(s)\rangle = \frac{|0\rangle + \omega^{-k(s-v)}|1\rangle}{\sqrt{2}} \otimes |\chi_k\rangle = |v_k(s')\rangle.
$$
Hence $\mathrm{c}\text{-}f_v$ maps $V_s$ isometrically onto $V_{s'}$ preserving every Fourier index $k$ identically, proving (1).

For (2), write $\rho' = (\mathrm{c}\text{-}f_v \otimes I_{E'})\rho(\mathrm{c}\text{-}f_v^\dagger \otimes I_{E'})$ in the orthonormal basis $\{|v_k(s')\rangle\}$ of $V_{s'}$: $\rho' = \sum_{k, k'} |v_k(s')\rangle\langle v_{k'}(s')| \otimes \tilde{\tau}_{k, k'}$ where $\mathrm{Tr}(\tilde{\tau}_{k,k}) = p(k)$. Tracing out $B$ and $E'$ uses $\langle \chi_{k'} | \chi_k \rangle = \delta_{k, k'}$, which annihilates all cross terms $k \neq k'$ and yields the exact reduced qubit state on $A$:
$$
\rho'_A = \mathrm{Tr}_{B E'}(\rho') = \sum_{k=0}^{N-1} p(k) \, |\phi^{\mathrm{raw}}_k(s')\rangle\langle\phi^{\mathrm{raw}}_k(s')|.
$$
Measuring $A$ in the $X$-basis ($\{|+\rangle, |-\rangle\}$) gives outcome $0$ ($|+\rangle$) with probability
$$
\Pr[0] = \sum_{k=0}^{N-1} p(k) \left|\frac{1 + \omega^{-k s'}}{2}\right|^2 = \sum_{k=0}^{N-1} p(k) \frac{1 + \cos(2\pi k s'/N)}{2} = \frac{1}{2} + \frac{1}{2}\mathrm{Re}\!\left(\sum_{k=0}^{N-1} p(k)\,\omega^{-k s'}\right).
$$
When $v = s$, $s' = 0$, so $\Pr[0] = 1$. When $v \neq s$, $j = (-s') \bmod N \in \{1, \dots, N-1\}$, so $\mathrm{Re}(\sum_k p(k)\omega^{jk}) \le |\sum_k p(k)\omega^{jk}| \le 1 - 2^{-10}$, yielding $\Pr[0] \le \frac{1}{2} + \frac{1}{2}(1 - 2^{-10}) = 1 - 2^{-11}$. $\square$

**Consequences for the Finite Branch ($n < 2^{512}$) and Phase C ($n \ge 2^{512}$):**
- **Finite Branch ($n < 2^{512}$):** Run $r_{\mathrm{fin}} = 2^{11}(n + 2)$ consecutive raw shift tests per candidate $v \in \{0, \dots, N-1\}$. For $v = s$, every test outputs $0$ with probability $1$. For any $v \neq s$, applying Lemma M.0(2) inductively over the $r_{\mathrm{fin}}$ sequential tests (conditioning at each step on all earlier `0` outcomes, which leaves the provider's memory in a definite normalized density state $\tau_t$) bounds the probability of passing all $r_{\mathrm{fin}}$ tests by $(1 - 2^{-11})^{r_{\mathrm{fin}}} \le e^{-(n+2)} < 2^{-(n+2)} \le 1/(4N)$. By the union bound over all $N - 1$ wrong candidates, the finite branch outputs $s$ with unconditional probability $> 3/4$, using $O(1)$ raw copies, qubits, classical bits, and charged work (since $n < 2^{512}$ is finite).
- **Phase C ($n \ge 2^{512}$):** For each of the at most $4$ candidates $\tilde{s} \in \mathcal{C}_{\mathrm{full}}$, run $r_C = 2^{11} \cdot 10 = 20{,}480$ raw shift tests (total $\le 81{,}920$ raw copies). The true $s$ passes with probability $1$; each wrong candidate passes with probability $\le (1 - 2^{-11})^{20480} \le e^{-10} < 10^{-4}$, giving union-bound Phase C error $\le 3 \cdot 10^{-4} < 0.001$.

---

## M.3 Kitaev Decoherence and Ideal-Projection Coupling

For $n \ge 2^{512}$, we set the Kitaev repetition parameter in `primitives.md` §2.2 to
$$
r_{\mathrm{est}} = 128\big(D + h_D + 4(\ell_n + 1) + 100\big) = O(\log n).
$$
By `primitives.md` §2.2 (Lemma 2.1 and Hoeffding's inequality), for every fixed eigenstate $|\chi_k\rangle$ ($k \in \{0, \dots, N-1\}$), the Kitaev iterative label extractor running on register $B_t$ outputs a classical transcript $\omega_t$ with distribution $P_{\mathrm{Kit}}(\omega_t \mid k)$ whose decoded label $\hat{k}(\omega_t)$ satisfies
$$
\Pr_{\omega_t \sim P_{\mathrm{Kit}}(\cdot \mid k)}[\hat{k}(\omega_t) \neq k] \le 4(n+2)\exp(-r_{\mathrm{est}}/128) \le 4(n+2) e^{-D - h_D - 4(\ell_n+1) - 100} < 4(n+2) \cdot 2^{-(D+h_D)} n^{-4} \cdot 2^{-144} =: \varepsilon_{\mathrm{Kit}}.
$$

**Lemma M.1 (Exact Decoherence and Ideal-Projection Coupling).** *Let $\rho_{A_t B_t E'}$ be any density operator supported on $V_{s'} \otimes E'$ (where $s' = (s - v)\bmod N$ after $\mathrm{c}\text{-}f_v$). Compare two trace-preserving operations producing $(A_t, \hat{K}_t, \Omega_t, E')$ (phase qubit, solver's recorded label $\hat{K}_t \in \mathbb{Z}/N\mathbb{Z}$, classical probe transcript $\Omega_t$ visible to the provider, and updated memory $E'$, with $B_t$ discarded/reset):*
- *Real operation $\mathcal{R}_t$:* Run Kitaev extraction (§2.2) on $B_t$, record transcript $\Omega_t = \omega_t$ and decoded label $\hat{K}_t = \hat{k}(\omega_t)$, and trace out/reset $B_t$.
- *Idealized operation $\mathcal{I}_t$:* Projectively measure $B_t$ in $\{|\chi_k\rangle\}_{k=0}^{N-1}$ to obtain true $k$, record $\hat{K}_t = k$, sample a simulated transcript $\Omega_t = \omega_t \sim P_{\mathrm{Kit}}(\cdot \mid k)$ classically, and trace out $B_t$.

*Then:*
1. *$\mathcal{I}_t(\rho) = \sum_{k=0}^{N-1} \sum_{\omega_t} P_{\mathrm{Kit}}(\omega_t \mid k) \, |\phi^{\mathrm{raw}}_k(s')\rangle\langle\phi^{\mathrm{raw}}_k(s')|_{A_t} \otimes |k\rangle\langle k|_{\hat{K}_t} \otimes |\omega_t\rangle\langle\omega_t|_{\Omega_t} \otimes \tilde{\tau}_k$, where $\tilde{\tau}_k = \langle v_k(s') | \rho | v_k(s') \rangle_{E'} \ge 0$ satisfies $\mathrm{Tr}(\tilde{\tau}_k) = p(k)$. In particular, conditioned on $(\hat{K}_t = k, \Omega_t = \omega_t)$, the phase qubit $A_t$ is in the pure product state $|\phi^{\mathrm{raw}}_k(s')\rangle$ completely unentangled with $E'$.*
2. *The trace distance satisfies $\frac{1}{2}\|\mathcal{R}_t(\rho) - \mathcal{I}_t(\rho)\|_1 \le \varepsilon_{\mathrm{Kit}}$.*

*Proof.* By convexity of the trace norm, it suffices to check any pure state $|\Psi\rangle = \sum_{k=0}^{N-1} |\phi^{\mathrm{raw}}_k(s')\rangle_{A_t} |\chi_k\rangle_{B_t} |\xi_k\rangle_{E'}$ in $V_{s'} \otimes E'$ (where $\tilde{\tau}_k = |\xi_k\rangle\langle\xi_k|$ and $\|\xi_k\|^2 = p(k)$). Every controlled-$S_{a_j}$ gate in Kitaev extraction acts diagonally on $\{|\chi_k\rangle\}$, so for each transcript $\omega_t$, the Kraus operator $M_{\omega_t}$ on $B_t$ satisfies $M_{\omega_t}|\chi_k\rangle = \alpha(\omega_t \mid k)|\chi_k\rangle$ with $|\alpha(\omega_t \mid k)|^2 = P_{\mathrm{Kit}}(\omega_t \mid k)$. Tracing out $B_t$ uses $\langle\chi_{k'}|\chi_k\rangle = \delta_{k,k'}$ to annihilate every cross term $k \neq k'$, yielding
$$
\mathcal{R}_t(|\Psi\rangle\langle\Psi|) = \sum_{k=0}^{N-1} \sum_{\omega_t} P_{\mathrm{Kit}}(\omega_t \mid k) \, |\phi^{\mathrm{raw}}_k(s')\rangle\langle\phi^{\mathrm{raw}}_k(s')|_{A_t} \otimes |\hat{k}(\omega_t)\rangle\langle\hat{k}(\omega_t)|_{\hat{K}_t} \otimes |\omega_t\rangle\langle\omega_t|_{\Omega_t} \otimes |\xi_k\rangle\langle\xi_k|_{E'}.
$$
Comparing term-by-term with $\mathcal{I}_t(|\Psi\rangle\langle\Psi|)$ gives
$$
\frac{1}{2}\|\mathcal{R}_t(|\Psi\rangle\langle\Psi|) - \mathcal{I}_t(|\Psi\rangle\langle\Psi|)\|_1 \le \sum_{k=0}^{N-1} \|\xi_k\|^2 \sum_{\omega_t : \hat{k}(\omega_t) \neq k} P_{\mathrm{Kit}}(\omega_t \mid k) \le \sum_{k=0}^{N-1} p(k)\varepsilon_{\mathrm{Kit}} = \varepsilon_{\mathrm{Kit}}. \quad \square
$$

---

## M.4 Affine-Subspace Signed-Erasure Leaf Mixer (`LEAFMIX`)

Instead of calling a per-qubit $O(n)$-copy mixer $m$ times per leaf (which would consume $O(n^2)$ raw copies per leaf), **CHUNKLOW-LOG64-LEAFMIX** prepares an **entire $m_{\mathrm{leaf}}$-qubit collimation leaf** ($1 \le m_{\mathrm{leaf}} \le m = \lfloor n / (D + 1) \rfloor$) from a **single** linear-sized block of raw deliveries:
$$
B = 2^{13}(3n + 100) < 2^{15} n \qquad (\text{for } n \ge 2^{512}).
$$

### Exact Subroutine `LEAFMIX(v, m_leaf)`

Given a classically chosen shift $v \in \{0, \dots, N-1\}$ and leaf qubit count $m_{\mathrm{leaf}} \in \{1, \dots, m\}$:

1. **Buffered raw acquisition phase ($t = 1, \dots, B$):** Allocate a $B$-qubit phase buffer $|q_1 \dots q_B\rangle$ and a classical array $\tilde{k}[1..B]$ of $n$-bit integers. For $t = 1, \dots, B$:
   - Acquire one raw copy on $(A_t B_t)$, apply controlled-$f_v$ (§2.1), run Kitaev label extraction (§2.2 with $r_{\mathrm{est}} = 128(D + h_D + 4(\ell_n + 1) + 100)$) on $B_t$ to obtain $\hat{k}_t$, set $\tilde{k}_t = (N - \hat{k}_t) \bmod N$, discard/reset $B_t$, and move $A_t$ into buffer qubit $q_t$.
   - *(Crucially, no private mixer coins, sign flips, or CNOTs occur until all $B$ raw deliveries in the leaf block have completed.)*
2. **Post-block affine-subspace signed-erasure projection:** Allocate an $m_{\mathrm{leaf}}$-qubit leaf register $|w\rangle = |w_0 \dots w_{m_{\mathrm{leaf}}-1}\rangle$ initialized to $|+\rangle^{\otimes m_{\mathrm{leaf}}} = H^{\otimes m_{\mathrm{leaf}}}|0^{m_{\mathrm{leaf}}}\rangle$, a classical signed two's-complement $2n$-bit integer accumulator $C_{\mathrm{sum}} = 0$, and an array $f[0..2^{m_{\mathrm{leaf}}}-1]$ of signed two's-complement $2n$-bit integers initialized to $0$. Because $|C_{\mathrm{sum}}| \le B(N-1) < 2^{15} n \cdot 2^n < 2^{n + \lceil\log_2 n\rceil + 15}$ and every intermediate and final entry of the in-place FWHT satisfies $|h[w]| \le \sum_{u} |f[u]| \le B(N-1) < 2^{n + \lceil\log_2 n\rceil + 15} < 2^{2n-2}$ (for all $n \ge 2^{512}$), every addition and subtraction in Step 2 and Step 3 is **exact with zero overflow** on every execution branch. For $t = 1, \dots, B$:
   - Generate fresh private uniformly random bits $e_t \in \{0, 1\}$, $c_t \in \{0, 1\}$ (setting $\sigma_t = (-1)^{c_t} \in \{+1, -1\}$), and a fresh private uniform bit-vector $g_t = (g_{t,0}, \dots, g_{t, m_{\mathrm{leaf}}-1}) \in \{0, 1\}^{m_{\mathrm{leaf}}}$ (each bit produced by preparing a fresh ancilla $|+\rangle = H|0\rangle$, measuring in the computational basis, and resetting).
   - If $e_t = 0$: measure $q_t$ in the computational basis, discard the outcome, and reset $q_t$ to $|0\rangle$.
   - If $e_t = 1$:
     1. If $c_t = 1$ ($\sigma_t = -1$), apply $X$ to $q_t$.
     2. For each $j \in \{0, \dots, m_{\mathrm{leaf}}-1\}$ with $g_{t,j} = 1$, apply $\mathrm{CNOT}(w_j \to q_t)$ (control $w_j$, target $q_t$).
     3. Measure $q_t$ in the computational basis to obtain $z_t \in \{0, 1\}$, and reset $q_t$ to $|0\rangle$.
     4. Update $C_{\mathrm{sum}} \leftarrow C_{\mathrm{sum}} + \sigma_t \tilde{k}_t$ and $f[g_t] \leftarrow f[g_t] + (-1)^{z_t} \sigma_t \tilde{k}_t$ (identifying $g_t \in \{0,1\}^{m_{\mathrm{leaf}}}$ with its $m_{\mathrm{leaf}}$-bit integer index).
3. **Exact Fast Walsh–Hadamard Transform (FWHT) leaf table construction:** Run the exact in-place integer Walsh–Hadamard transform on $f[0..2^{m_{\mathrm{leaf}}}-1]$: for $s = 0, 1, \dots, m_{\mathrm{leaf}}-1$, loop over blocks of stride $2^{s+1}$ and replace $(f[i], f[i + 2^s]) \leftarrow (f[i] + f[i + 2^s], \; f[i] - f[i + 2^s])$, yielding $h[w] = \sum_{u \in \{0,1\}^{m_{\mathrm{leaf}}}} f[u] (-1)^{u \cdot w}$ for every $w \in \{0, 1\}^{m_{\mathrm{leaf}}}$. For every $w \in \{0, \dots, 2^{m_{\mathrm{leaf}}}-1\}$, set
   $$
   \alpha_{\mathrm{raw}}[w] = \left(\frac{C_{\mathrm{sum}} - h[w]}{2}\right) \bmod N \in \{0, \dots, N-1\}.
   $$
   Free $f$, $\tilde{k}[1..B]$, and the $B$-qubit buffer, and return $(|w\rangle, \alpha_{\mathrm{raw}}[0..2^{m_{\mathrm{leaf}}}-1])$.

### Exact Algebraic Verification of `LEAFMIX`

Work in the idealized execution where every raw Kitaev call is replaced by $\mathcal{I}_t$ (Lemma M.1). Conditioned on all $B$ extracted true labels $(\tilde{k}_1, \dots, \tilde{k}_B)$ and provider transcripts $(\omega_1, \dots, \omega_B)$ in the leaf block, the buffer register is in the pure unentangled product state $\bigotimes_{t=1}^B |\phi_{\tilde{k}_t}(s')\rangle$, where $s' = (s - v) \bmod N$.

For each $t$ with $e_t = 1$: if $c_t = 1$, applying $X$ to $q_t$ yields $X \frac{|0\rangle + \omega^{\tilde{k}_t s'}|1\rangle}{\sqrt{2}} = \omega^{\tilde{k}_t s'} \frac{|0\rangle + \omega^{-\tilde{k}_t s'}|1\rangle}{\sqrt{2}}$, so up to an unconditional global phase, qubit $q_t$ is in state $\frac{1}{\sqrt{2}}(|0\rangle + \omega^{\sigma_t \tilde{k}_t s'}|1\rangle)$. For $e_t = 0$, measuring $q_t$ factors out completely as a global phase. Let $I_1 = \{t \in [B] : e_t = 1\}$. Before measuring $\{q_t\}_{t \in I_1}$, the joint state of $|w\rangle$ and $\{q_t\}_{t \in I_1}$ is (up to global phase)
$$
\frac{1}{2^{(m_{\mathrm{leaf}} + |I_1|)/2}} \sum_{w \in \{0,1\}^{m_{\mathrm{leaf}}}} \sum_{x \in \{0,1\}^{I_1}} \omega^{\big(\sum_{t \in I_1} x_t \sigma_t \tilde{k}_t\big) s'} |w\rangle \bigotimes_{t \in I_1} |x_t \oplus (g_t \cdot w)\rangle.
$$
Substituting $z_t = x_t \oplus (g_t \cdot w) \iff x_t = z_t \oplus (g_t \cdot w)$ rewrites this state identically as
$$
\frac{1}{2^{|I_1|/2}} \sum_{z \in \{0,1\}^{I_1}} |z\rangle \otimes \left( \frac{1}{2^{m_{\mathrm{leaf}}/2}} \sum_{w \in \{0,1\}^{m_{\mathrm{leaf}}}} \omega^{\big(\sum_{t \in I_1} (z_t \oplus (g_t \cdot w)) \sigma_t \tilde{k}_t\big) s'} |w\rangle \right).
$$
Consequently:
1. Every measurement tuple $z = (z_t)_{t \in I_1} \in \{0,1\}^{I_1}$ occurs with **exact uniform probability $2^{-|I_1|}$**, completely independent of $(s, \tilde{k}, e, \sigma, g)$ and all prior history $\mathcal{H}_{b-1}$.
2. Because $z_t \oplus (g_t \cdot w) = \frac{1 - (-1)^{z_t}(-1)^{g_t \cdot w}}{2} \in \{0, 1\}$, we have the exact integer identity
   $$
   \sum_{t \in I_1} \big(z_t \oplus (g_t \cdot w)\big)\sigma_t \tilde{k}_t = \frac{1}{2}\left(\sum_{t \in I_1} \sigma_t \tilde{k}_t - \sum_{t \in I_1} (-1)^{z_t}\sigma_t \tilde{k}_t (-1)^{g_t \cdot w}\right) = \frac{C_{\mathrm{sum}} - h[w]}{2} \in \mathbb{Z},
   $$
   so $C_{\mathrm{sum}} - h[w]$ is always even, and up to a global phase the returned $m_{\mathrm{leaf}}$-qubit state is identically
   $$
   |\psi_{\mathrm{leaf}}\rangle = \frac{1}{2^{m_{\mathrm{leaf}}/2}} \sum_{w=0}^{2^{m_{\mathrm{leaf}}}-1} \omega^{\alpha_{\mathrm{raw}}[w] \cdot s'} |w\rangle.
   $$

### Pairwise Pointwise $L^\infty$ Uniformity under Adaptive Spectral Providers

**Lemma M.2 (Pairwise Pointwise $L^\infty$ Uniformity of `LEAFMIX`).** *In the idealized execution ($\mathcal{I}_t$ replacing $\mathcal{R}_t$), consider the $b$-th call to `LEAFMIX(v, m_leaf)` ($1 \le m_{\mathrm{leaf}} \le m$), and let $\mathcal{H}_{b-1}$ denote the entire classical and quantum provider history prior to the start of block $b$. Then for every pair of distinct basis indices $w \neq w' \in \{0, 1\}^{m_{\mathrm{leaf}}}$ and every pair of residues $(u, u') \in (\mathbb{Z}/N\mathbb{Z})^2$,*
$$
\left| \Pr\!\left[(\alpha_{\mathrm{raw}}[w], \alpha_{\mathrm{raw}}[w']) = (u, u') \,\middle|\, \mathcal{H}_{b-1}\right] - \frac{1}{N^2} \right| \le \frac{\delta_{\mathrm{pair}}}{N^2},
$$
*where $\delta_{\mathrm{pair}} = N^2 (1 - 2^{-13})^B < 2^{-2n - 140}$ (for all $n \ge 2^{512}$, so $(1 + 2^{D+2})\delta_{\mathrm{pair}} < 2^{-m - 100}$).*

*Proof.* Fix any distinct $w \neq w' \in \{0, 1\}^{m_{\mathrm{leaf}}}$ and any nonzero character $(j_1, j_2) \in (\mathbb{Z}/N\mathbb{Z})^2 \setminus \{(0, 0)\}$. Condition on $\mathcal{H}_{b-1}$ and on the complete delivery transcript $\tilde{\mathbf{k}} = (\tilde{k}_1, \dots, \tilde{k}_B)$ of block $b$. Because all private random variables $(e_t, c_t, g_t, z_t)_{t=1}^B$ are mutually independent across $t = 1, \dots, B$ and independent of $(\mathcal{H}_{b-1}, \tilde{\mathbf{k}})$ (the private coins are drawn strictly after delivery $B$, and each $z_t$ is exactly uniform on $\{0, 1\}$ independently of $(e, c, g, \tilde{\mathbf{k}}, \mathcal{H}_{b-1})$), the conditional characteristic function factors over $t = 1, \dots, B$:
$$
\mathbb{E}_{e, c, g, z}\!\left[ \omega^{j_1 \alpha_{\mathrm{raw}}[w] + j_2 \alpha_{\mathrm{raw}}[w']} \,\middle|\, \mathcal{H}_{b-1}, \tilde{\mathbf{k}} \right] = \prod_{t=1}^B \Phi_t(j_1, j_2; \tilde{k}_t),
$$
where $\Phi_t(j_1, j_2; \tilde{k}_t) = \mathbb{E}_{e_t, c_t, g_t, z_t}\!\left[\omega^{e_t \sigma_t (j_1 a_t + j_2 b_t)\tilde{k}_t}\right]$ with $a_t = z_t \oplus (g_t \cdot w)$ and $b_t = z_t \oplus (g_t \cdot w')$.

Since $w \neq w'$, we have $w \oplus w' \neq 0^{m_{\mathrm{leaf}}}$, so for uniform $g_t \in \{0, 1\}^{m_{\mathrm{leaf}}}$, the difference bit $a_t \oplus b_t = g_t \cdot (w \oplus w')$ is uniformly distributed on $\{0, 1\}$. Independently of $g_t$, $z_t \sim \mathrm{Unif}\{0, 1\}$, so $a_t = z_t \oplus (g_t \cdot w)$ is uniformly distributed on $\{0, 1\}$ and independent of $g_t$ (hence independent of $a_t \oplus b_t$). Therefore $(a_t, b_t)$ is **exactly uniform on $\{0, 1\}^2$**! Evaluating the expectation over $(a_t, b_t) \in \{0, 1\}^2$, $\sigma_t \in \{+1, -1\}$, and $e_t \in \{0, 1\}$ directly gives:
- For fixed $e_t = 1$ and $\sigma_t \in \{+1, -1\}$:
  $$
  \mathbb{E}_{a_t, b_t}\!\left[\omega^{\sigma_t (j_1 a_t + j_2 b_t)\tilde{k}_t}\right] = \frac{1 + \omega^{\sigma_t j_1 \tilde{k}_t}}{2}\cdot\frac{1 + \omega^{\sigma_t j_2 \tilde{k}_t}}{2} = \omega^{\sigma_t(j_1 + j_2)\tilde{k}_t / 2} \cos\!\left(\frac{\pi j_1 \tilde{k}_t}{N}\right) \cos\!\left(\frac{\pi j_2 \tilde{k}_t}{N}\right).
  $$
- Averaging over $\sigma_t \in \{+1, -1\}$ yields $\cos\!\big(\frac{\pi(j_1+j_2)\tilde{k}_t}{N}\big)\cos\!\big(\frac{\pi j_1 \tilde{k}_t}{N}\big)\cos\!\big(\frac{\pi j_2 \tilde{k}_t}{N}\big)$.
- Averaging over $e_t \in \{0, 1\}$ yields
  $$
  \Phi_t(j_1, j_2; \tilde{k}_t) = \frac{1}{2} + \frac{1}{2}\cos\!\left(\frac{\pi(j_1+j_2)\tilde{k}_t}{N}\right)\cos\!\left(\frac{\pi j_1 \tilde{k}_t}{N}\right)\cos\!\left(\frac{\pi j_2 \tilde{k}_t}{N}\right).
  $$

Crucially, $\Phi_t(j_1, j_2; \tilde{k}_t)$ is **always real and lies in $[0, 1]$**. Moreover, since $(j_1, j_2) \neq (0, 0) \pmod N$, choose $j^* \in \{j_1, j_2\}$ with $j^* \not\equiv 0 \pmod N$. Using $|\cos A \cos B \cos C| \le |\cos(\pi j^* \tilde{k}_t / N)|$ and the elementary inequality $|x| \le (1 + x^2)/2$ for all $x \in \mathbb{R}$, together with $\cos^2 \theta = (1 + \cos(2\theta))/2$, we obtain pointwise for every $\tilde{k}_t$:
$$
0 \le \Phi_t(j_1, j_2; \tilde{k}_t) \le \frac{1}{2} + \frac{1}{2}\cdot\frac{1 + \cos^2(\pi j^* \tilde{k}_t / N)}{2} = \frac{7 + \cos(2\pi j^* \tilde{k}_t / N)}{8}.
$$

Now take expectations over the adaptive deliveries $\tilde{k}_B, \tilde{k}_{B-1}, \dots, \tilde{k}_1$ by backward induction, letting $\mathcal{F}_{t-1}$ denote $\mathcal{H}_{b-1}$ together with all delivery outcomes and probe transcripts $(\tilde{k}_1, \omega_1, \dots, \tilde{k}_{t-1}, \omega_{t-1})$ prior to delivery $t$. Conditioned on $\mathcal{F}_{t-1}$, the provider's memory is in a definite normalized density state $\tau_t$, so by §M.1 and Lemma M.0(1) (with $\tilde{k}_t = (-k_t) \bmod N$ and $j^* \not\equiv 0 \pmod N$),
$$
\mathbb{E}\!\left[\cos\!\left(\frac{2\pi j^* \tilde{k}_t}{N}\right) \,\middle|\, \mathcal{F}_{t-1}\right] = \mathrm{Re}\!\left(\sum_{k=0}^{N-1} p_{\tau_t}(k)\,\omega^{-j^* k}\right) \le 1 - 2^{-10},
$$
hence
$$
\mathbb{E}\!\left[\Phi_t(j_1, j_2; \tilde{k}_t) \,\middle|\, \mathcal{F}_{t-1}\right] \le \frac{7 + (1 - 2^{-10})}{8} = 1 - 2^{-13}.
$$
Because every factor $\Phi_t$ is nonnegative, backward induction over $t = B, B-1, \dots, 1$ yields
$$
0 \le \mathbb{E}\!\left[\omega^{j_1 \alpha_{\mathrm{raw}}[w] + j_2 \alpha_{\mathrm{raw}}[w']} \,\middle|\, \mathcal{H}_{b-1}\right] = \mathbb{E}\!\left[\prod_{t=1}^B \Phi_t(j_1, j_2; \tilde{k}_t) \,\middle|\, \mathcal{H}_{b-1}\right] \le (1 - 2^{-13})^B.
$$

Finally, by discrete Fourier inversion on $(\mathbb{Z}/N\mathbb{Z})^2$, for every $(u, u') \in (\mathbb{Z}/N\mathbb{Z})^2$,
$$
\left| \Pr\!\left[(\alpha_{\mathrm{raw}}[w], \alpha_{\mathrm{raw}}[w']) = (u, u') \,\middle|\, \mathcal{H}_{b-1}\right] - \frac{1}{N^2} \right|
= \frac{1}{N^2} \left| \sum_{(j_1, j_2) \neq (0, 0)} \omega^{-j_1 u - j_2 u'} \, \mathbb{E}\!\left[\omega^{j_1 \alpha_{\mathrm{raw}}[w] + j_2 \alpha_{\mathrm{raw}}[w']} \,\middle|\, \mathcal{H}_{b-1}\right] \right|
\le \frac{N^2 - 1}{N^2} (1 - 2^{-13})^B \le \frac{N^2 (1 - 2^{-13})^B}{N^2}.
$$
Since $N \le 2^n$ and $B = 2^{13}(3n + 100)$, we have $\delta_{\mathrm{pair}} = N^2 (1 - 2^{-13})^B \le 2^{2n} e^{-(3n + 100)} < 2^{2n - 4.32 n - 144} < 2^{-2n - 140} < 2^{-m - 100}$. $\square$

**Corollary M.3 (Preservation of Pointwise $L^\infty$ Uniformity under Modular Projections).** *Under the hypotheses of Lemma M.2, for every distinct pair $w \neq w' \in \{0, 1\}^{m_{\mathrm{leaf}}}$:*
1. *(Invertible scaling mod $N$, Phase A Case 2):* For any $M_{\mathrm{mult}} \in (\mathbb{Z}/N\mathbb{Z})^\times$, $\alpha[w] = (M_{\mathrm{mult}}^{-1} \alpha_{\mathrm{raw}}[w]) \bmod N$ satisfies $|\Pr[(\alpha[w], \alpha[w']) = (u, u') \mid \mathcal{H}_{b-1}] - N^{-2}| \le \delta_{\mathrm{pair}} N^{-2}$ for all $(u, u') \in (\mathbb{Z}/N\mathbb{Z})^2$.
2. *(Power-of-two projection, Phase B):* For any $2^{a_{\mathrm{rem}}} \mid N$, $\alpha[w] = \alpha_{\mathrm{raw}}[w] \bmod 2^{a_{\mathrm{rem}}}$ satisfies $|\Pr[(\alpha[w], \alpha[w']) = (u, u') \mid \mathcal{H}_{b-1}] - 2^{-2a_{\mathrm{rem}}}| \le \delta_{\mathrm{pair}} 2^{-2a_{\mathrm{rem}}}$ for all $(u, u') \in (\mathbb{Z}/2^{a_{\mathrm{rem}}}\mathbb{Z})^2$.
3. *(Dual-CRT bijection, Phase A Case 1):* For $N = 2^a N_{\mathrm{odd}}$ and Bézout integers $u_B N_{\mathrm{odd}} + v_B 2^a = 1$, setting $\alpha_1[w] = (u_B \alpha_{\mathrm{raw}}[w]) \bmod 2^a$ and $\alpha_2[w] = (v_B \alpha_{\mathrm{raw}}[w]) \bmod N_{\mathrm{odd}}$ makes $(\alpha_1[w], \alpha_2[w])$ a bijection of $\alpha_{\mathrm{raw}}[w]$ onto $\mathbb{Z}/2^a\mathbb{Z} \times \mathbb{Z}/N_{\mathrm{odd}}\mathbb{Z}$, so for all $(u_1, u_2), (u'_1, u'_2) \in \mathbb{Z}/2^a\mathbb{Z} \times \mathbb{Z}/N_{\mathrm{odd}}\mathbb{Z}$,
   $$
   \left|\Pr\!\left[(\alpha_1[w], \alpha_2[w], \alpha_1[w'], \alpha_2[w']) = (u_1, u_2, u'_1, u'_2) \,\middle|\, \mathcal{H}_{b-1}\right] - \frac{1}{N^2}\right| \le \frac{\delta_{\mathrm{pair}}}{N^2}.
   $$

*Proof.* Parts (1) and (3) follow immediately from bijectivity. For (2), each residue in $\mathbb{Z}/2^{a_{\mathrm{rem}}}\mathbb{Z}$ has exactly $N / 2^{a_{\mathrm{rem}}}$ preimages in $\mathbb{Z}/N\mathbb{Z}$, so summing the pointwise bound of Lemma M.2 over $(N/2^{a_{\mathrm{rem}}})^2$ preimage pairs gives $(N/2^{a_{\mathrm{rem}}})^2 \cdot (\delta_{\mathrm{pair}}/N^2) = \delta_{\mathrm{pair}} / 2^{2a_{\mathrm{rem}}}$. $\square$

**Theorem M.4 (End-to-End Ideal-Projection Coupling and Linear-Sample Resource Overhead).** *For every $N \ge 2$ with $n = \lceil\log_2 N\rceil \ge 2^{512}$, every $s \in \mathbb{Z}/N\mathbb{Z}$, and every provider in the Adaptive Spectral Channel Model (including $\epsilon(n) = 1$):*
1. *Let $N_{\mathrm{leaves,total}} = O(n^{3/128}(\log_2 n)^4) < 2^{D + h_D + 45} n$ be the deterministic upper bound on total `LEAFMIX` calls across Phases A and B (`proof.md` §5.1). Then total raw deliveries across Phases A, B, and C satisfy $Q_{\mathrm{raw}} \le N_{\mathrm{leaves,total}} B + 81{,}920 = O(n^{131/128}(\log_2 n)^4) = o(n^{103/100})$ and $Q_{\mathrm{raw}} < 2^{D + h_D + 61} n^2$ on every execution branch.*
2. *Replacing every real Kitaev extraction $\mathcal{R}_t$ by $\mathcal{I}_t$ across Phases A and B changes the final output distribution of Phases A and B by total variation distance at most $Q_{\mathrm{raw}} \varepsilon_{\mathrm{Kit}} < 2^{D + h_D + 61} n^2 \cdot 4(n+2) \cdot 2^{-(D+h_D)} n^{-4} \cdot 2^{-144} < 2^{-80} < 0.001$.*
3. *Each call to `LEAFMIX(v, m_leaf)` uses $B + O(n) = O(n)$ reusable qubits (keeping $S_Q = O(n)$), $O(n 2^{m_{\mathrm{leaf}}}) = O(n 2^{64 n / \log_2 n})$ classical bits (reused across leaves, absorbed into $S_C$), and $O(B \cdot n^3 \log n + B m_{\mathrm{leaf}} n + (m_{\mathrm{leaf}} n + n^2) \cdot (n/\log_2 n) \cdot 2^{m_{\mathrm{leaf}}}) = O((n^3/\log_2 n) 2^m)$ charged work (including address fee $\lceil\log_2(M+2)\rceil = O(n/\log_2 n)$, source fees, Kitaev extractions, CNOTs, FWHT, and final mod-$N$ reductions).*

*Proof.* Part (1) follows from $B < 2^{15} n$ and $N_{\mathrm{leaves,total}} B + 81{,}920 < 2^{D + h_D + 61} n^2$. Part (2) follows from Lemma M.1(2) and the triangle and data-processing inequalities for trace distance over all $\le Q_{\mathrm{raw}}$ Kitaev calls in Phases A and B. For (3), the $B$-qubit buffer plus Kitaev/arithmetic ancillas occupy $O(n)$ qubits and are reset before returning $|w\rangle$; the FWHT array $f[0..2^{m_{\mathrm{leaf}}}-1]$ stores $2^{m_{\mathrm{leaf}}}$ signed $2n$-bit integers ($O(n 2^m)$ bits); the $B$ Kitaev calls cost $O(B \cdot n^3 \log n) = O(n^4 \log n) = o(2^m)$ work; generating $(e_t, c_t, g_t)$ and applying $\le B m_{\mathrm{leaf}}$ CNOTs costs $O(B m_{\mathrm{leaf}} \cdot n) = O(n^3)$ charged work; the $m_{\mathrm{leaf}}$-stage FWHT performs $m_{\mathrm{leaf}} 2^{m_{\mathrm{leaf}}}$ additions/subtractions of $2n$-bit integers ($O(m_{\mathrm{leaf}} n 2^m \cdot (n/\log_2 n)) = O((n^3/(\log_2 n)^2) 2^m)$ charged work); and reducing $2^{m_{\mathrm{leaf}}}$ entries of $2n$ bits modulo $N$ (plus multiplying by $M_{\mathrm{mult}}^{-1}$ or $u_B, v_B$) takes $O(n^2 \cdot 2^m \cdot (n/\log_2 n)) = O((n^3/\log_2 n) 2^m)$ charged work. $\square$
