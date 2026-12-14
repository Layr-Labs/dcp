# Justesen-LinearQ-MIX: O(n) samples, O(n) qubits, O(n^2) classical space, O(2^((51/100) n)) work, and tolerance 1

## 0. Joint Theorem and Provenance

For every integer $N \ge 2$ and every $s \in \mathbb{Z}/N\mathbb{Z}$, set $n = \lceil \log_2 N \rceil$. The single algorithm `Justesen-LinearQ-MIX` below recovers the entire secret $s \bmod N$ with unconditional probability at least $1 - 2^{-7} > 2/3$ under every provider of the `Adaptive spectral channel model` (Section 1) with unheralded fractional error tolerance $\epsilon(n) = 1$ (including the clean problem). Simultaneously, on **every** execution branch (including all failures, restarts, and aborts), it satisfies:

$$
T(N, s) = O\!\left(2^{(51/100) n}\right), \quad
S_C(N, s) = O(n^2)\text{ bits}, \quad
S_Q(N, s) = O(n)\text{ qubits}, \quad
Q(N, s) = O(n)\text{ copies},
$$

with exact growth indices $[1, 0, 0, 0]$ and absolute outside constants independent of $N$, $s$, and outcomes.

**Provenance.** This construction builds on `Asymmetric-Rep-MIX` (our prior submission `2da42242-afa4-43b4-97a9-4c6ea4294c0f`, inheriting the direct Grover rank-erasure decoder, uniform spectral readout, and adaptive spectral channel model), replacing per-copy block mixing (which costs $Q = O(n^2)$) with a single global linear-code coset projection using an explicit Justesen-repetition code of rate $\Omega(1)$ and relative distance $\Omega(1)$.

---

## 1. Adaptive Spectral Channel Model (Exact Error-Model Specification)

Adaptive spectral channel model, valid for every $N \ge 2$ and $s \in \mathbb{Z}/N\mathbb{Z}$. Let $n = \lceil \log_2 N \rceil$, $\omega = \exp(2\pi i / N)$, $\chi_k = N^{-1/2} \sum_y \omega^{ky} |y\rangle$, $\phi_k(s) = (|0\rangle + \omega^{-ks}|1\rangle)/\sqrt{2}$, and $V_s$ be the span of the orthonormal vectors $v_k(s) = \phi_k(s) \otimes \chi_k$. Before each acquisition the provider may process or measure its private quantum memory and choose a clean delivery or a malformed channel, using $N$, $s$, the solver description, its private records and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal $\rho_s$ in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of $n+1$ qubits and updated private memory. For every density operator $\tau$ on its input memory the output copy marginal $\sigma_\tau$ is supported on $V_s$. Its diagonal law $p_\tau(k) = \langle v_k | \sigma_\tau | v_k \rangle$ satisfies $|\sum_k p_\tau(k) \omega^{jk}| \le 1 - 2^{-10}$ simultaneously for every nonzero character $j$ modulo $N$. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most $\lfloor \epsilon(n) Q \rfloor$ of the $Q$ actual deliveries are malformed, branchwise. The guarantee applies to every such provider, including the clean problem.

---

## 2. Uniform Spectral Readout and Latent-Label Dephasing

Use binary-register phase estimation of the padded modular increment $U|y\rangle = |y+1 \bmod N\rangle$ (extended by the identity on $[N, 2^n)$). Given a cap $M_{\mathrm{pe}}$ on the total number of spectral readouts, set $d = n + \lceil \log_2(M_{\mathrm{pe}} + 2) \rceil + 16$ and $M = 2^d$. Prepare a uniform control of $d$ qubits, apply controlled modular additions by $2^t \bmod N$ on the $n$-qubit data register, apply the inverse binary Fourier transform on the control, and measure its integer $y$. Output $k = \lfloor N y / M \rceil \bmod N$ (fixed deterministic tie-breaking).

- **Phase-estimation error.** On an eigenvector $\chi_k$ of eigenvalue $\omega^k$, the probability of outcome $y$ at circular distance $v > 0$ from $Mk/N$ is at most $1/(4v^2)$. Wrong rounding requires $v \ge M/(2N)$, giving failure probability at most $1/(2(\lfloor M/(2N) \rfloor - 1)) < 1/(2^{14}(M_{\mathrm{pe}} + 2))$.
- **Clifford+T synthesis.** Approximate each controlled Fourier rotation up to global phase within operator error $2^{-16}/((M_{\mathrm{pe}} + 1)d^2)$ via constructive Solovay–Kitaev synthesis (Dawson–Nielsen, arXiv:quant-ph/0505030) in $\mathrm{poly}(\log(M_{\mathrm{pe}} + 2))$ classical work per rotation. Across at most $M_{\mathrm{pe}}$ readouts, total probability shift from synthesis is at most $2^{-14}$, and total wrong-report probability is at most $2^{-14}$.
- **Latent-label dephasing.** For every fixed transcript of the $d$-qubit control measurement, the Kraus operators on the $n$-qubit data register are diagonal in the orthonormal basis $\{\chi_k\}$. When the $n$-qubit data register is reset/discarded after the readout, all off-diagonal terms $|v_k\rangle\langle v_\ell|$ ($k \neq \ell$) vanish. By induction across sequential raw acquisitions $i = 1, \dots, m$, conditioned on the complete latent-label and readout history, the retained row qubits $q_1, \dots, q_i$ are in exact product state $\bigotimes_{t=1}^i \phi_{k_t}(s)$, and the next latent label $k_i$ satisfies
  $$
  \left|\mathbb{E}\!\left[\omega^{j k_i} \mid \text{earlier}\right]\right| \le 1 - \delta, \qquad \delta = 2^{-10},
  $$
  simultaneously for every nonzero $j \in \{1, \dots, N-1\}$.

---

## 3. Finite Branch ($n < 64$)

For $n < 64$ ($N < 2^{64}$), set $w = 65536 (n + \lceil \log_2(N(n+10)+2) \rceil + 32) = O(1)$ and $M_{\mathrm{pe}} = w N (n + 10) = O(1)$. For each candidate $t \in \{0, \dots, N-1\}$ and each of $n + 10$ tests:
1. Acquire $w$ raw copies sequentially, running uniform spectral readout on each copy's data register and retaining only the $w$ row qubits $q_1, \dots, q_w$.
2. Draw $w - 1$ fair bits $b_2, \dots, b_w \in \{0, 1\}$. For $i = 2, \dots, w$ with $b_i = 1$, apply $\mathrm{CNOT}(q_1 \to q_i)$ and measure $q_i$ in the $Z$-basis (discarding $q_i$, and discarding $q_i$ untouched if $b_i = 0$).
3. Measure $q_1$ in the $X$-basis; reject $t$ if any test yields $|-\rangle$.

By the block-mixing bound (since $\phi_k(0) = |+\rangle$ is preserved by all CNOT+$Z$ steps, while for $t \neq s$ shifted by $-t$, $q_1$ is within TV distance $2^{-(\lceil \log_2(N(n+10)+2) \rceil + 32)}$ of $\phi_U(s-t)$), $t = s$ always passes and any $t \neq s$ passes with probability at most $2^{-(n+10)}$. Thus failure is at most $2^{-7}$, with $Q = O(1)$, $S_Q = O(1)$, $S_C = O(1)$, and $T = O(1)$.

---

## 4. Explicit Justesen–Repetition Linear Code ($n \ge 64$)

Assume $n \ge 64$, and set $k = n + 10 \ge 74$. Let $q \ge 6$ be the least integer such that
$$
q \cdot 2^{q - 3} \ge k.
$$
By minimality of $q$, $(q - 1) 2^{q - 4} < k$, so $q \cdot 2^{q - 3} \le 4 k$ and $2^q \le 32 k / q = O(n / \log n)$.
Find the lexicographically first irreducible polynomial of degree $q$ over $\mathbb{F}_2$ by deterministic enumeration of all $2^q$ degree-$q$ polynomials and irreducibility testing in $O(2^q \mathrm{poly}(q)) = O(n \cdot \mathrm{poly}(\log n))$ bit operations, constructing $\mathbb{F}_{2^q}$ explicitly.

Define the $\mathbb{F}_2$-linear generator matrix $G_0 \in \mathbb{F}_2^{m_0 \times k}$ ($m_0 = 2 q \cdot 2^q$) as follows:
1. Pad $u \in \mathbb{F}_2^k$ with zeros to $q K_{\mathrm{RS}}$ bits where $K_{\mathrm{RS}} = \lceil k / q \rceil \le 2^{q - 3}$, and interpret it as $K_{\mathrm{RS}}$ elements of $\mathbb{F}_{2^q}$.
2. Evaluate the degree-$< K_{\mathrm{RS}}$ polynomial at all $N_{\mathrm{RS}} = 2^q$ elements $\alpha_0, \dots, \alpha_{N_{\mathrm{RS}}-1} \in \mathbb{F}_{2^q}$ to obtain the Reed–Solomon codeword $(y_0, \dots, y_{N_{\mathrm{RS}}-1}) \in \mathbb{F}_{2^q}^{N_{\mathrm{RS}}}$.
3. Map each symbol $y_i$ to $(y_i, \alpha_i y_i) \in \mathbb{F}_2^{2q}$.

**Lemma 4.1 (Explicit rate and minimum distance).** For all $n \ge 64$, $m_0 \le 64 k$, $\mathrm{rank}_{\mathbb{F}_2}(G_0) = k$, and every nonzero $u \in \mathbb{F}_2^k$ satisfies
$$
\mathrm{wt}(G_0 u) \ge \frac{8}{100} m_0 \ge \frac{5}{4} k.
$$
*Proof.* Every nonzero Reed–Solomon codeword has at least $D_{\mathrm{RS}} = N_{\mathrm{RS}} - K_{\mathrm{RS}} + 1 > \frac{7}{8} 2^q$ nonzero symbols $y_i$. For each $(a, b) \in \mathbb{F}_2^{2q}$ with $a \neq 0$, at most one $\alpha_i \in \mathbb{F}_{2^q}$ satisfies $\alpha_i a = b$. Setting $w_0 = \lfloor q / 5 \rfloor$, the number of nonzero pairs $(a, b)$ of Hamming weight $\le w_0$ is $B(q) = \sum_{w=1}^{w_0} \binom{2q}{w}$. For $q = 6, 7, 8, 9$, direct evaluation gives $(D_{\mathrm{RS}} - B(q))(w_0 + 1) / (2 q 2^q) \ge 0.093 > 0.08$. For $q \ge 10$, $\binom{2q}{\lfloor q/5 \rfloor} \le 2^{2q H_2(1/10)} < 2^{0.938 q}$, and $(q/5) \cdot 2^{0.938 q} \le \frac{1}{8} 2^q$ holds for all $q \ge 10$, leaving at least $(\frac{7}{8} - \frac{1}{8}) 2^q = \frac{3}{4} 2^q$ symbols of weight $\ge w_0 + 1 > q/5$. Indeed, for $q \ge 10$, $B(q) / 2^q \le 0.05$ and $D_{\mathrm{RS}} / 2^q > 7/8$, so $(D_{\mathrm{RS}} - B(q))(w_0 + 1)/(2q 2^q) \ge (7/8 - 1/20) \cdot (1/5) / 2 = 0.0825 > 0.08$ (and numerically $\ge 0.089$ for all $q \ge 10$). Moreover, since $m_0 = 2q 2^q = 16 (q 2^{q-3}) \ge 16 k$, we have $\mathrm{wt}(G_0 u) \ge 0.08 \cdot 16 k = 1.28 k > \frac{5}{4} k$. Full column rank $k$ follows immediately from $d_{\min} > 0$. QED.

Now repeat each coordinate of $G_0 u$ exactly $R = 2048$ times to form $G \in \mathbb{F}_2^{m \times k}$ with:
$$
m = 2048 m_0 \le 131072 (n + 10) = O(n), \qquad d_{\min}(G) = 2048 \, d_{\min}(G_0) \ge 2560 k.
$$
By Gaussian elimination over $\mathbb{F}_2$ in $O(m^3) = O(n^3)$ bit operations and $O(m^2) = O(n^2)$ classical bits, extend $G$ to an invertible matrix $M = [G \mid B] \in \mathrm{GL}_m(\mathbb{F}_2)$ and record the elementary row-operation circuit (at most $m^2$ CNOTs and SWAPs) implementing $M^{-1}$.

---

## 5. Acquisition, Coset Projection, and Second-Moment Bound

On $n \ge 64$, set $M_{\mathrm{pe}} = m + 1$.
1. Acquire $m$ raw copies sequentially. On each copy $i = 1, \dots, m$, immediately run uniform spectral readout on its $n$-qubit data register (obtaining classical label $k_i \in \{0, \dots, N-1\}$), reset/release the $n$ data qubits (reusing them for the next copy), and store the single row qubit $q_i$ in an $m$-qubit register.
2. Apply the $O(m^2)$-gate CNOT/SWAP circuit for $M^{-1}$ in place on $|q_1 \dots q_m\rangle$, and measure the last $m - k$ qubits to obtain $c' \in \{0, 1\}^{m-k}$. Compute $c = M(0^k, c')^T \in \{0, 1\}^m$.

In the coupled latent-label transcript, the first $k$ qubits now hold the exact state
$$
|\Psi_c\rangle = 2^{-k/2} \sum_{u \in \{0, 1\}^k} \omega^{-s F_c(u)} |u\rangle, \qquad F_c(u) = \sum_{i=1}^m k_i (c \oplus G u)_i \bmod N.
$$
For $z \in \mathbb{Z}/N\mathbb{Z}$, let $m_z = |\{u \in \{0, 1\}^k : F_c(u) = z\}|$ and $\mu = 2^k / N \in [2^{10}, 2^{11})$.

**Lemma 5.1 (Adaptive spectral second-moment bound).** Conditioned on any fixed coset representative $c \in \{0, 1\}^m$, under any provider of Section 1,
$$
\mathbb{E}_{k_1, \dots, k_m}\!\left[\frac{1}{N} \sum_{z=0}^{N-1} m_z^2\right] \le \mu^2 \left(1 + 2^{-2k}\right) + \mu.
$$
*Proof.* Expanding the second moment,
$$
E_z[m_z^2] = \frac{1}{N} \sum_{u, u' \in \{0, 1\}^k} \mathbf{1}\!\left[F((c \oplus G u) - (c \oplus G u')) \equiv 0 \pmod N\right],
$$
where $F(d) = \sum_{i=1}^m k_i d_i \bmod N$. The diagonal $u = u'$ contributes $2^k / N = \mu$. For any distinct $u \neq u'$, let $d = (c \oplus G u) - (c \oplus G u') \in \{-1, 0, +1\}^m$. Since $d_i \neq 0 \iff (G(u \oplus u'))_i = 1$, Lemma 4.1 gives $\mathrm{wt}(d) \ge d_{\min}(G) \ge 2560 k$. By finite Fourier inversion on $\mathbb{Z}/N\mathbb{Z}$ and iterating the conditional spectral bound $|\mathbb{E}[\omega^{j d_i k_i} \mid \text{earlier}]| \le 1 - \delta$ from $i = m$ down to $1$ on each nonzero coordinate of $d$,
$$
\Pr[F(d) \equiv 0 \pmod N] = \frac{1}{N} + \frac{1}{N} \sum_{j=1}^{N-1} \mathbb{E}\!\left[\prod_{i=1}^m \omega^{j d_i k_i}\right] \le \frac{1}{N} + (1 - \delta)^{2560 k}.
$$
Since $\delta = 2^{-10}$, $(1 - \delta)^{2560 k} \le e^{-2.5 k} < 2^{-3.6 k}$. Summing over all $2^k(2^k - 1)$ off-diagonal pairs $(u, u')$ and noting $N \cdot 2^{-3.6 k} \le 2^{n - 3.6(n+10)} < 2^{-2k}$ yields at most $\mu^2 (1 + 2^{-2k})$. QED.

---

## 6. Direct Grover Rank-Erasure Decoder and Error Budget

Set the listing cap $H = 2^{20}$ (an absolute constant) and $J = 2^{\lceil k/2 \rceil + 2}$. Run the direct reversible Grover rank-erasure circuit from `Asymmetric-Rep-MIX` on $|\Psi_c\rangle$:
1. For each of $H$ slots, run $512$ randomized Grover trials over $u \in \{0, 1\}^k$ (marking $u$ if $F_c(u) = z$ and $u$ differs from all previously selected words in the slot array), using $512 H$ reversible selection registers in $O(H k) = O(n)$ qubits and uncomputing the listing scratch after XORing the sorted fiber into an output register. This approximates the ideal rank erasure $|u\rangle \mapsto |F_c(u), r(u)\rangle$ on all light fibers $B^c = \{z : m_z \le H\}$ within vector-norm error $4\sqrt{\delta_{\mathrm{list}}}$ where $\delta_{\mathrm{list}} = H(7/8)^{512} < 2^{-78}$.
2. Erase the rank within each nonempty fiber $z$ (applying the $m_z$-dependent unitary mapping $m_z^{-1/2}\sum_{r=0}^{m_z-1} |r\rangle \mapsto |0\rangle$) and apply final uniform spectral readout for $U$ on the residue register to recover $s \bmod N$.

**Success probability ($n \ge 64$).**
- *Ideal rank erasure:* By Hölder's inequality $\mu \le (E_z \sqrt{m_z})^{2/3} (E_z m_z^2)^{1/3}$, $P_b = (E_z \sqrt{m_z})^2 / \mu \ge \mu^2 / E_z[m_z^2]$. By Jensen's inequality on $x \mapsto \mu^2/x$ and Lemma 5.1,
  $$
  \mathbb{E}[P_b] \ge \frac{\mu^2}{\mu^2(1 + 2^{-2k}) + \mu} = \frac{\mu}{\mu + 1 + \mu 2^{-2k}} > 1 - 2^{-9}
  $$
  since $\mu \ge 2^{10}$.
- *Heavy-fiber loss:* For $B = \{z : m_z > H\}$ and $p_B = 2^{-k} \sum_{z \in B} m_z$, $\mathbb{E}[p_B] \le \mathbb{E}[E_z m_z^2]/(\mu H) \le (\mu + 2)/H < 2^{-8}$. As in `Asymmetric-Rep-MIX`, the heavy-fiber loss in target probability is at most $4\sqrt{\mu / H} \, p_B$, with expectation at most $4 \sqrt{2^{-9}} \cdot 2^{-8} < 2^{-10}$.
- *Listing and readout:* Grover listing costs at most $8\sqrt{\delta_{\mathrm{list}}} < 2^{-35}$, and all $m + 1$ spectral readouts plus Clifford+T synthesis cost at most $2^{-13}$ by Section 2.

Total failure probability is at most $2^{-9} + 2^{-10} + 2^{-35} + 2^{-13} < 2^{-8}$, so unconditional recovery probability exceeds $1 - 2^{-7} > 2/3$.

---

## 7. Every-Branch Resource Accounting

All bounds hold deterministically on every execution branch:
- **Samples ($Q$):** $Q = m \le 131072(n + 10) = O(n)$ on $n \ge 64$, and $O(1)$ on $n < 64$. Growth index **$0$**.
- **Quantum space ($S_Q$):** $m = O(n)$ row qubits, $O(n)$ reused `EXTRACT` qubits, and $O(H k) = O(n)$ reversible listing/arithmetic scratch qubits: $S_Q = O(n)$ qubits. Growth index **$0$**.
- **Classical space ($S_C$):** $m$ labels of $n$ bits ($O(n^2)$ bits), the $m \times m$ binary matrix $M^{-1}$ ($O(n^2)$ bits), and $O(n)$ scratch: $S_C = O(n^2)$ bits. Growth index **$0$**.
- **Total work ($T$):** Classical preprocessing takes $O(n^3)$ bit operations; $m$ spectral readouts and $M^{-1}$ take $O(n^4)$ core operations; and the $512 H$ Grover trials of $J = O(2^{n/2})$ steps each (with $\mathrm{poly}(n)$ reversible arithmetic for $F_c(u)$ and addressing $O(\log n)$) take $O(2^{n/2} \mathrm{poly}(n)) \le O(2^{(51/100) n})$ core operations. Growth index **$1$**.
- **Error tolerance ($\epsilon$):** $\epsilon(n) = 1$ under the exact `Adaptive spectral channel model` of Section 1.
