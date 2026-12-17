# Adaptive Spectral Channel Model and Streaming Signed-Erasure Mixer (`MIX`)

This file specifies the **Adaptive Spectral Channel Model** ($\epsilon(n) = 1$) and proves that wrapping **CHUNKLOW-SUBEXP256-V2** with the streaming-block signed-erasure mixer `MIX` (and boosted raw shift tests in §1 and Phase C) yields **CHUNKLOW-SUBEXP256-V2-MIX** with unconditional full-secret recovery probability $> 3/4$ under every allowed provider, jointly with $T(N,s) = O(n^4 2^{n^{255/256} + (5/2) n^{1/256}})$, $S_C(N,s) = O(n^2 2^{n^{255/256} + n^{1/256}})$, $S_Q(N,s) = O(n)$, and $Q(N,s) = O(n^4 2^{(3/2) n^{1/256}})$.

---

## M.1 Adaptive Spectral Channel Model

Fix any integer $N \ge 2$ and any secret $s \in \mathbb{Z}/N\mathbb{Z}$, with $n = \lceil \log_2 N \rceil$ and $\omega = e^{2\pi i / N}$. Define the orthonormal Fourier basis $|\chi_k\rangle = N^{-1/2}\sum_{y=0}^{N-1} \omega^{ky} |y\rangle$, the phase qubits $|\phi^{\mathrm{raw}}_k(s)\rangle = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, the orthonormal vectors $|v_k(s)\rangle = |\phi^{\mathrm{raw}}_k(s)\rangle \otimes |\chi_k\rangle$ ($k \in \mathbb{Z}/N\mathbb{Z}$), and the $N$-dimensional subspace $V_s = \mathrm{span}\{|v_k(s)\rangle : k \in \mathbb{Z}/N\mathbb{Z}\}$. (In terms of the negated label $\tilde{k} = (-k) \bmod N$ used in `proof.md` and `primitives.md`, $|\phi^{\mathrm{raw}}_k(s)\rangle = (|0\rangle + \omega^{\tilde{k} s}|1\rangle)/\sqrt{2} = |\phi_{\tilde{k}}(s)\rangle$.)

The provider holds a private quantum memory $E$, initialized independent of the solver. Before each raw copy acquisition $t$:
1. Using $N$, $s$, the solver description, its private records, and all earlier solver measurement outcomes (including any within-block Kitaev label-probe outcomes), the provider may process or measure $E$ and choose either a **clean delivery** (an independent ideal $\rho_s = N^{-1}\sum_k |v_k(s)\rangle\langle v_k(s)|$ in product with all other systems) or a **malformed channel** $\mathcal{N}_t : \mathcal{D}(E) \to \mathcal{D}(A_t B_t \otimes E')$ outputting an $(n+1)$-qubit copy register $A_t B_t$ and updated private memory $E'$.
2. For every density operator $\tau$ on $E$, the output copy marginal $\sigma_\tau = \mathrm{Tr}_{E'}[\mathcal{N}_t(\tau)]$ is supported on $V_s$, and its diagonal distribution $p_\tau(k) = \langle v_k(s) | \sigma_\tau | v_k(s) \rangle$ satisfies the uniform Fourier spectral gap
   $$\left| \sum_{k=0}^{N-1} p_\tau(k) \omega^{jk} \right| \le 1 - 2^{-10} \qquad \text{for every } j \in \{1, \dots, N-1\}.$$
3. The provider cannot access delivered registers after delivery, future private solver randomness, or private solver workspace; its only classical side information about the solver consists of the allowed measurement outcomes. No herald or spectral information is provided. Up to $\lfloor \epsilon(n) Q \rfloor = Q$ (i.e. 100%, $\epsilon(n) = 1$) of the $Q$ raw deliveries may be malformed. Notice a clean delivery has $p(k) = 1/N$ and $\sum_k p(k) \omega^{jk} = 0$, so every clean delivery also satisfies the spectral gap condition.

---

## M.2 Shift Invariance and Raw Shift Verification Tests

**Lemma M.0 (Shift Invariance and Malformed Shift Test).** *Let $v \in \{0, \dots, N-1\}$ be any classical shift chosen before delivery $t$, and let controlled-$f_v$ (§2.1) act on the $(n+1)$-qubit delivery register $A_t B_t$ (controlled on qubit $A_t$, applying $|y\rangle \mapsto |(y-v)\bmod N\rangle$ on $B_t$ for $0 \le y < N$ and identity on $[N, 2^n)$).*
1. *For every $k \in \mathbb{Z}/N\mathbb{Z}$, $(\mathrm{c}\text{-}f_v)|v_k(s)\rangle = |v_k((s - v)\bmod N)\rangle$. Hence $(\mathrm{c}\text{-}f_v \otimes I_{E'})\mathcal{N}_t(\tau)(\mathrm{c}\text{-}f_v^\dagger \otimes I_{E'})$ is supported on $V_{(s-v)\bmod N} \otimes E'$ with the exact same diagonal law $p_\tau(k)$.*
2. *If we apply $\mathrm{c}\text{-}f_v$ to a raw delivery $(A_t B_t)$, apply $H$ to $A_t$, measure $A_t$ in the computational basis, and reset/discard $B_t$, then conditioned on any prior history and memory state $\tau$:*
   - *When $v = s$, the outcome is $0$ with probability exactly $1$.*
   - *When $v \neq s$, the outcome is $0$ with probability at most $1 - 2^{-11}$.*

*Proof.* For (1), $f_v|\chi_k\rangle = N^{-1/2}\sum_y \omega^{ky}|(y-v)\bmod N\rangle = \omega^{kv}|\chi_k\rangle$, so $(\mathrm{c}\text{-}f_v)(|0\rangle + \omega^{-ks}|1\rangle)|\chi_k\rangle/\sqrt{2} = (|0\rangle + \omega^{-k(s-v)}|1\rangle)|\chi_k\rangle/\sqrt{2} = |v_k((s-v)\bmod N)\rangle$. For (2), let $\sigma' = (\mathrm{c}\text{-}f_v)\sigma_\tau(\mathrm{c}\text{-}f_v^\dagger) = \sum_{k,k'} \sigma_{k,k'} |\phi^{\mathrm{raw}}_k(s-v)\rangle\langle\phi^{\mathrm{raw}}_{k'}(s-v)| \otimes |\chi_k\rangle\langle\chi_{k'}|$ with $\sigma_{k,k} = p_\tau(k)$. Tracing out $B_t$ uses $\langle\chi_{k'}|\chi_k\rangle = \delta_{k,k'}$ to eliminate all off-diagonal terms $k \neq k'$, giving reduced state $\rho_{A_t} = \sum_{k=0}^{N-1} p_\tau(k) |\phi^{\mathrm{raw}}_k(s-v)\rangle\langle\phi^{\mathrm{raw}}_k(s-v)|$. Measuring $A_t$ in the $X$ basis yields outcome $0$ with probability

$$
P(0 \mid v, \tau) = \sum_{k=0}^{N-1} p_\tau(k) \left|\frac{1 + \omega^{-k(s-v)}}{2}\right|^2 = \frac{1 + \operatorname{Re}\!\left(\sum_{k=0}^{N-1} p_\tau(k)\omega^{-k(s-v)}\right)}{2}.
$$

If $v = s$, $\omega^0 = 1$ gives $P(0 \mid s, \tau) = 1$. If $v \neq s$, then $j = (v - s)\bmod N \neq 0$, so $|\sum_k p_\tau(k) \omega^{jk}| \le 1 - 2^{-10}$ gives $P(0 \mid v, \tau) \le \frac{1 + (1 - 2^{-10})}{2} = 1 - 2^{-11}$. $\square$

**Consequences for the Finite Branch ($n < 2^{1024}$) and Phase C ($n \ge 2^{1024}$):**
- **Finite Branch ($n < 2^{1024}$):** Replace $r_{\mathrm{fin}} = \lceil\log_2(4N)\rceil$ in `proof.md` §1 by $r_{\mathrm{fin}} = 2^{11}(n + 2)$ consecutive raw shift tests per candidate $v \in \{0, \dots, N-1\}$. For $v = s$, every test outputs $0$ with probability $1$. For any $v \neq s$, applying Lemma M.0(2) inductively over the $r_{\mathrm{fin}}$ sequential tests (conditioning at each step on all earlier `0` outcomes, which leaves the provider's memory in a definite normalized density state $\tau_t$) bounds the probability of passing all $r_{\mathrm{fin}}$ tests by $(1 - 2^{-11})^{r_{\mathrm{fin}}} \le e^{-(n+2)} < 2^{-(n+2)} \le 1/(4N)$. By the union bound over all $N - 1$ wrong candidates, the finite branch outputs $s$ with unconditional probability $> 3/4$, using at most $2^{11} N(n + 2) = O(1)$ raw copies, $O(n)$ qubits, $O(n)$ classical bits, and $O(N n^3) = O(1)$ charged work (since $n < 2^{1024}$ is bounded by an absolute constant).
- **Phase C ($n \ge 2^{1024}$):** For each of the at most $4$ candidates $\tilde{s} \in \mathcal{C}_{\mathrm{full}}$, run $r_C = 2^{11} \cdot 10 = 20{,}480$ raw shift tests (total $\le 81{,}920$ raw copies). The true $s$ passes with probability $1$; each wrong candidate passes with probability $\le (1 - 2^{-11})^{20480} \le e^{-10} < 10^{-4}$, giving union-bound Phase C error $\le 3 \cdot 10^{-4} < 0.001$.

---

## M.3 Kitaev Decoherence and Ideal-Projection Coupling

For $n \ge 2^{1024}$, we set the Kitaev repetition parameter in `primitives.md` §2.2 to

$$
r_{\mathrm{est}} = 128\big(D + h_D + 5(\ell_n + 1) + 90\big) = O(n^{1/256}).
$$

By §2.2 (Lemma 2.1 and Hoeffding's inequality), for every fixed eigenstate $|\chi_k\rangle$ ($k \in \{0, \dots, N-1\}$), the Kitaev iterative label extractor running on register $B_t$ outputs a classical transcript $\omega_t$ (all $2(n+2)r_{\mathrm{est}}$ $X/Y$-test outcomes) with distribution $P_{\mathrm{Kit}}(\omega_t \mid k)$ whose decoded label $\hat{k}(\omega_t)$ satisfies

$$
\Pr_{\omega_t \sim P_{\mathrm{Kit}}(\cdot \mid k)}[\hat{k}(\omega_t) \neq k] \le 4(n+2)\exp(-r_{\mathrm{est}}/128) < 4(n+2) \cdot 2^{-(D + h_D)} n^{-5} \cdot 2^{-129} =: \varepsilon_{\mathrm{Kit}}.
$$

**Lemma M.1 (Exact Decoherence and Ideal-Projection Coupling).** *Let $\rho_{A_t B_t E'}$ be any density operator supported on $V_{s'} \otimes E'$ (where $s' = (s - v)\bmod N$ after $\mathrm{c}\text{-}f_v$). Compare two trace-preserving operations producing $(A_t, \hat{K}_t, \Omega_t, E')$ (phase qubit, solver's recorded label $\hat{K}_t \in \mathbb{Z}/N\mathbb{Z}$, classical probe transcript $\Omega_t$ visible to the provider, and updated memory $E'$, with $B_t$ discarded/reset):*
- *Real operation $\mathcal{R}_t$:* Run Kitaev extraction (§2.2) on $B_t$, record transcript $\Omega_t = \omega_t$ and decoded label $\hat{K}_t = \hat{k}(\omega_t)$, and trace out/reset $B_t$.
- *Idealized operation $\mathcal{I}_t$:* Projectively measure $B_t$ in $\{|\chi_k\rangle\}_{k=0}^{N-1}$ to obtain true $k$, record $\hat{K}_t = k$, sample a simulated transcript $\Omega_t = \omega_t \sim P_{\mathrm{Kit}}(\cdot \mid k)$ classically, and trace out $B_t$.

*Then:*
1. *$\mathcal{I}_t(\rho) = \sum_{k=0}^{N-1} \sum_{\omega_t} P_{\mathrm{Kit}}(\omega_t \mid k) \, |\phi^{\mathrm{raw}}_k(s')\rangle\langle\phi^{\mathrm{raw}}_k(s')|_{A_t} \otimes |k\rangle\langle k|_{\hat{K}_t} \otimes |\omega_t\rangle\langle\omega_t|_{\Omega_t} \otimes \tilde{\tau}_k$, where $\tilde{\tau}_k = \langle v_k(s') | \rho | v_k(s') \rangle_{E'} \ge 0$ satisfies $\mathrm{Tr}(\tilde{\tau}_k) = p(k)$. In particular, conditioned on $(\hat{K}_t = k, \Omega_t = \omega_t)$, the phase qubit $A_t$ is in the pure product state $|\phi^{\mathrm{raw}}_k(s')\rangle$ completely unentangled with $E'$.*
2. *The trace distance satisfies $\frac{1}{2}\|\mathcal{R}_t(\rho) - \mathcal{I}_t(\rho)\|_1 \le \varepsilon_{\mathrm{Kit}}$.*

*Proof.* By convexity of the trace norm, it suffices to check any pure state $|\Psi\rangle = \sum_{k=0}^{N-1} |\phi^{\mathrm{raw}}_k(s')\rangle_{A_t} |\chi_k\rangle_{B_t} |\xi_k\rangle_{E'}$ in $V_{s'} \otimes E'$ (where $\tilde{\tau}_k = |\xi_k\rangle\langle\xi_k|$ and $\|\xi_k\|^2 = p(k)$). Every controlled-$S_{a_j}$ gate in Kitaev extraction acts diagonally on $\{|\chi_k\rangle\}$, so for each measurement transcript $\omega_t$, the Kraus operator $M_{\omega_t}$ on $B_t$ satisfies $M_{\omega_t}|\chi_k\rangle = \alpha(\omega_t \mid k)|\chi_k\rangle$ with $|\alpha(\omega_t \mid k)|^2 = P_{\mathrm{Kit}}(\omega_t \mid k)$. After obtaining $\omega_t$ and tracing out $B_t$, orthogonality $\langle\chi_{k'}|\chi_k\rangle = \delta_{k,k'}$ annihilates every cross term $k \neq k'$, yielding

$$
\mathcal{R}_t(|\Psi\rangle\langle\Psi|) = \sum_{k=0}^{N-1} \sum_{\omega_t} P_{\mathrm{Kit}}(\omega_t \mid k) \, |\phi^{\mathrm{raw}}_k(s')\rangle\langle\phi^{\mathrm{raw}}_k(s')|_{A_t} \otimes |\hat{k}(\omega_t)\rangle\langle\hat{k}(\omega_t)|_{\hat{K}_t} \otimes |\omega_t\rangle\langle\omega_t|_{\Omega_t} \otimes |\xi_k\rangle\langle\xi_k|_{E'}.
$$

Direct evaluation of $\mathcal{I}_t(|\Psi\rangle\langle\Psi|)$ gives the formula in (1), which differs from $\mathcal{R}_t(|\Psi\rangle\langle\Psi|)$ only on terms with $\hat{k}(\omega_t) \neq k$:

$$
\frac{1}{2}\|\mathcal{R}_t(|\Psi\rangle\langle\Psi|) - \mathcal{I}_t(|\Psi\rangle\langle\Psi|)\|_1 \le \sum_{k=0}^{N-1} \|\xi_k\|^2 \sum_{\omega_t : \hat{k}(\omega_t) \neq k} P_{\mathrm{Kit}}(\omega_t \mid k) \cdot \frac{1}{2}\big\||\hat{k}(\omega_t)\rangle\langle\hat{k}(\omega_t)| - |k\rangle\langle k|\big\|_1 \le \sum_{k=0}^{N-1} p(k) \varepsilon_{\mathrm{Kit}} = \varepsilon_{\mathrm{Kit}}. \quad \square
$$

---

## M.4 Streaming-Block Signed-Erasure Mixer (`MIX`) and Adaptive Coupling

For $n \ge 2^{1024}$, fix the block size

$$
B = 2^{11}\big(n + D + h_D + 3(\ell_n + 1) + 100\big) < 2^{12} n = O(n).
$$

Whenever CHUNKLOW-SUBEXP256-V2 (in Phase A or Phase B) requires a single shifted phase qubit $(|\phi_{\tilde{K}}((s-v)\bmod N)\rangle, \tilde{K})$ for a classically chosen shift $v \in \{0, \dots, N-1\}$, **CHUNKLOW-SUBEXP256-V2-MIX** executes the following subroutine **`MIX(v)`**:
1. **Buffered acquisition phase ($t = 1, \dots, B$):** Allocate a $B$-qubit phase buffer $|q_1 \dots q_B\rangle$ and a classical array $\tilde{k}[1..B]$ of $n$-bit integers. For $t = 1, \dots, B$:
   - Acquire one raw copy on $(A_t B_t)$, apply controlled-$f_v$ (§2.1), run Kitaev label extraction (§2.2 with $r_{\mathrm{est}} = 128(D + h_D + 5(\ell_n + 1) + 90)$) on $B_t$ to obtain $\hat{k}_t$, set $\tilde{k}_t = (N - \hat{k}_t) \bmod N$, discard/reset $B_t$, and move $A_t$ into buffer qubit $q_t$.
   - *(Crucially, no mixer selection coins or CNOT merges occur until all $B$ deliveries in the block have completed.)*
2. **Post-block signed-erasure combination:** Allocate one accumulator qubit $|q_{\mathrm{acc}}\rangle$ initialized to $|+\rangle = H|0\rangle$ and set classical integer $K_{\mathrm{acc}} = 0$. For $t = 1, \dots, B$:
   - Generate one fresh private uniformly random bit $e_t \in \{0, 1\}$ by preparing a fresh ancilla $|+\rangle = H|0\rangle$, measuring it in the computational basis, and resetting it.
   - If $e_t = 0$: reset and release buffer qubit $q_t$ (leaving $|q_{\mathrm{acc}}\rangle$ and $K_{\mathrm{acc}}$ unchanged).
   - If $e_t = 1$: apply $\mathrm{CNOT}$ from $|q_{\mathrm{acc}}\rangle$ (control) to $q_t$ (target), measure $q_t$ in the computational basis to obtain $b_t \in \{0, 1\}$, reset/release $q_t$, set $\sigma_t = (-1)^{b_t} \in \{+1, -1\}$, and update $K_{\mathrm{acc}} \leftarrow (K_{\mathrm{acc}} + \sigma_t \tilde{k}_t) \bmod N$.
3. Release the buffer and return the single qubit $|q_{\mathrm{acc}}\rangle$ together with classical label $\tilde{K} = K_{\mathrm{acc}} \in \{0, \dots, N-1\}$.

**Exact state algebra (in the idealized run where $\hat{k}_t = k_t$ for all $t$).** Let $s' = (s - v)\bmod N$. Before step $t$ with $e_t = 1$, the two-qubit state is $\frac{1}{2}(|0\rangle + \omega^{K_{\mathrm{acc}} s'}|1\rangle)(|0\rangle + \omega^{\tilde{k}_t s'}|1\rangle)$. Applying $\mathrm{CNOT}(\mathrm{acc} \to q_t)$ produces

$$
\frac{1}{2}\big(|0\rangle + \omega^{(K_{\mathrm{acc}} + \tilde{k}_t)s'}|1\rangle\big)|0\rangle + \frac{1}{2}\omega^{\tilde{k}_t s'}\big(|0\rangle + \omega^{(K_{\mathrm{acc}} - \tilde{k}_t)s'}|1\rangle\big)|1\rangle.
$$

Thus:
- Outcome $b_t \in \{0, 1\}$ occurs with **exact probability $1/2$**, independently of $s'$, $K_{\mathrm{acc}}$, $\tilde{k}_1, \dots, \tilde{k}_B$, $e_1, \dots, e_B$, and the provider's memory $E$;
- Up to global phase $\omega^{b_t \tilde{k}_t s'}$, the post-measurement state of $|q_{\mathrm{acc}}\rangle$ is exactly $|\phi_{(K_{\mathrm{acc}} + (-1)^{b_t}\tilde{k}_t)\bmod N}(s')\rangle$.

By induction over $t = 1, \dots, B$, the output is the exact pure phase qubit $|\phi_{\tilde{K}}(s')\rangle$ with label $\tilde{K} = \left(\sum_{t=1}^B e_t \sigma_t \tilde{k}_t\right) \bmod N$, completely unentangled with $E$.

**Lemma M.2 (Adaptive Martingale Mixing Bound).** *In the idealized run (every $\mathcal{R}_t$ replaced by $\mathcal{I}_t$), consider any block $b$ of `MIX(v)`, and condition on the complete classical history $\mathcal{H}_{b-1}$ prior to block $b$ (including all previous blocks' labels, transcripts, mixer coins, CNOT outcomes, and all earlier CHUNKLOW tree/QFT/verification measurement outcomes). Then for every nonzero $j \in \{1, \dots, N-1\}$,*

$$
\left|\mathbb{E}\!\left[\omega^{j \tilde{K}_b} \;\middle|\; \mathcal{H}_{b-1}\right]\right| \le (1 - 2^{-11})^B,
$$

*and consequently the conditional distribution of $\tilde{K}_b$ given $\mathcal{H}_{b-1}$ satisfies*

$$
d_{\mathrm{TV}}\!\left(P(\tilde{K}_b = \cdot \mid \mathcal{H}_{b-1}),\; U_N\right) \le \frac{\sqrt{N}}{2}(1 - 2^{-11})^B < 2^{-n/2 - D - h_D - 100} n^{-3} =: \varepsilon_{\mathrm{mix}}.
$$

*Proof.* By Lemma M.1(1) and the exact state algebra above, conditioned on $\mathcal{H}_{b-1}$, all previously produced mixed phase qubits are in a fixed pure product state completely unentangled with the provider's memory $E$, so $E$ enters block $b$ in a definite normalized density operator $\tau_0(\mathcal{H}_{b-1})$. For $t \in \{0, \dots, B\}$, let $\mathcal{F}_t = \sigma(\mathcal{H}_{b-1}, k_1, \omega_1, \dots, k_t, \omega_t)$ be the filtration generated through delivery $t$ of block $b$.

Because all $e_1, \dots, e_B$ and $b_1, \dots, b_B$ are generated *after* delivery $B$ completes, $(e_1, \sigma_1), \dots, (e_B, \sigma_B)$ are i.i.d. uniform on $\{0,1\}\times\{+1,-1\}$ and independent of $\mathcal{F}_B$. First conditioning on $\mathcal{F}_B$ and averaging over $(e, \sigma)$ gives

$$
\mathbb{E}\!\left[\omega^{j \tilde{K}_b} \;\middle|\; \mathcal{F}_B\right] = \prod_{t=1}^B \mathbb{E}_{e_t, \sigma_t}\!\left[\omega^{j e_t \sigma_t \tilde{k}_t}\right] = \prod_{t=1}^B \left(\frac{1}{2} + \frac{\omega^{j \tilde{k}_t} + \omega^{-j \tilde{k}_t}}{4}\right) = \prod_{t=1}^B \cos^2\!\left(\frac{\pi j \tilde{k}_t}{N}\right).
$$

Notice every factor $c_t := \cos^2(\pi j \tilde{k}_t / N)$ is **real and nonnegative** ($c_t \in [0, 1]$). For each $t \in \{1, \dots, B\}$, conditioned on $\mathcal{F}_{t-1}$, the provider's memory just before delivery $t$ is in a definite normalized density state $\tau_t$ and its chosen channel $\mathcal{N}_t$ yields $k_t \sim p_{\tau_t}$ (whether clean or malformed, and unchanged by $\mathrm{c}\text{-}f_v$ per Lemma M.0(1)). By the uniform spectral gap $|\sum_k p_{\tau_t}(k)\omega^{-jk}| \le 1 - 2^{-10}$ (since $-j \not\equiv 0 \pmod N$),

$$
\mathbb{E}[c_t \mid \mathcal{F}_{t-1}] = \frac{1 + \operatorname{Re}\!\left(\sum_{k=0}^{N-1} p_{\tau_t}(k)\omega^{-jk}\right)}{2} \le \frac{1 + (1 - 2^{-10})}{2} = 1 - 2^{-11}.
$$

Since $\prod_{r=1}^{t-1} c_r \ge 0$ is $\mathcal{F}_{t-1}$-measurable, peeling off $t = B, B-1, \dots, 1$ via the tower property yields

$$
0 \le \mathbb{E}\!\left[\omega^{j \tilde{K}_b} \;\middle|\; \mathcal{H}_{b-1}\right] = \mathbb{E}\!\left[\prod_{t=1}^B c_t \;\middle|\; \mathcal{F}_0\right] \le (1 - 2^{-11})^B.
$$

Finally, by Cauchy–Schwarz and Parseval's identity on $\mathbb{Z}/N\mathbb{Z}$,

$$
d_{\mathrm{TV}}\!\left(P(\tilde{K}_b \mid \mathcal{H}_{b-1}), U_N\right) = \frac{1}{2}\sum_{k=0}^{N-1} \left|P(\tilde{K}_b = k \mid \mathcal{H}_{b-1}) - \frac{1}{N}\right| \le \frac{1}{2}\sqrt{\sum_{j=1}^{N-1} \left|\mathbb{E}[\omega^{j\tilde{K}_b} \mid \mathcal{H}_{b-1}]\right|^2} \le \frac{\sqrt{N}}{2}(1 - 2^{-11})^B.
$$

Since $\sqrt{N}/2 < 2^{n/2}$ and $(1 - 2^{-11})^B \le e^{-B/2^{11}} = e^{-(n + 260 + \lceil\log_2(n+2)\rceil)} < 2^{-(n + 260)}(n+2)^{-1}$ (as $e > 2$), we obtain $d_{\mathrm{TV}} < 2^{-n/2 - 260}(n+2)^{-1} = \varepsilon_{\mathrm{mix}}$. $\square$

**Theorem M.3 (End-to-End Adaptive Coupling and Resource Overhead).** *For every $N \ge 2$ with $n = \lceil\log_2 N\rceil \ge 2^{1024}$, every $s \in \mathbb{Z}/N\mathbb{Z}$, and every provider in the Adaptive Spectral Channel Model (including $\epsilon(n) = 1$):*
1. *Let $M \le Q_{\mathrm{logical}} \le 2^{D + h_D + 45} n^3$ be the deterministic upper bound on logical `MIX` calls in Phases A and B, so total raw deliveries across Phases A, B, and C satisfy $Q_{\mathrm{raw}} \le Q_{\mathrm{logical}} B + 81{,}920 < 2^{D + h_D + 58} n^4 \le 2^{59} n^4 2^{(3/2) n^{1/256}} = O(n^4 2^{(3/2) n^{1/256}})$ on every branch.*
2. *The total variation distance between the joint output distribution of Phases A and B under the real adaptive provider and under ideal i.i.d. uniform phase states is at most $Q_{\mathrm{raw}} \varepsilon_{\mathrm{Kit}} + Q_{\mathrm{logical}} \varepsilon_{\mathrm{mix}} < 2^{-67} + 2^{-1000} < 0.001$. Consequently, combining with CHUNKLOW-SUBEXP256-V2's ideal failure bound ($< 2^{-20}$ across Phases A and B) and Phase C's malformed-channel bound ($< 0.001$), CHUNKLOW-SUBEXP256-V2-MIX recovers the entire $s$ with unconditional probability $> 0.99 > 3/4$.*
3. *The mixer adds $B + O(n) = O(n)$ qubits (reused across logical copies, keeping $S_Q = O(n)$), $O(B n) = O(n^2)$ classical bits (absorbed into $S_C = O(n^2 2^{n^{255/256} + n^{1/256}})$), and $O(B \cdot n^{769/256}) = O(n^{1025/256})$ charged work per logical copy ($O(m \cdot n^{1025/256}) = O(n^5) = o(2^m)$ per leaf, absorbed into $T = O(n^4 2^{n^{255/256} + (5/2) n^{1/256}})$).*

*Proof.* By Lemma M.1(2) and the triangle/data-processing inequality across all $\le Q_{\mathrm{logical}} B < Q_{\mathrm{raw}}$ Kitaev calls, replacing every real extraction $\mathcal{R}_t$ by $\mathcal{I}_t$ changes the final output distribution of Phases A and B by total variation distance at most $Q_{\mathrm{raw}} \varepsilon_{\mathrm{Kit}} < 2^{D + h_D + 58} n^4 \cdot 4(n+2) \cdot 2^{-(D + h_D)} n^{-5} \cdot 2^{-129} < 2^{-67}$. In the idealized run, each of the $\le Q_{\mathrm{logical}}$ calls to `MIX(v)` outputs $|\phi_{\tilde{K}_b}((s-v)\bmod N)\rangle$ with label $\tilde{K}_b$ having conditional TV distance at most $\varepsilon_{\mathrm{mix}}$ from $U_N$ given the entire prior history $\mathcal{H}_{b-1}$ (Lemma M.2). By the standard telescoping / chain-rule coupling for sequential adaptive draws (coupling each $\tilde{K}_b$ maximally with an independent uniform draw $U_b \sim U_N$ given $\mathcal{H}_{b-1}$), the joint distribution of all logical labels and solver outcomes in Phases A and B differs from the ideal clean-input CHUNKLOW-SUBEXP256-V2 run by TV distance at most $Q_{\mathrm{logical}} \varepsilon_{\mathrm{mix}} \le 2^{D + h_D + 45} n^3 \cdot 2^{-n/2 - D - h_D - 100} n^{-3} = 2^{-n/2 - 55} < 2^{-1000}$ (for $n \ge 2^{1024}$). Since Phase C operates on fresh raw deliveries via Lemma M.0(2) with error $< 0.001$ conditionally on $s \in \mathcal{C}_{\mathrm{full}}$, the union bound establishes (2). The resource counts in (1) and (3) follow immediately from $B = O(n)$ and §2.1–2.2. $\square$
