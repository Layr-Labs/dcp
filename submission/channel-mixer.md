# Adaptive spectral channel mixer for Asymmetric-Rep-MIX

This file wraps the asymmetric two-level signed-representation subset-fiber decoder (`proof.md`) with a streaming randomized signed-erasure CNOT block mixer `MIX` to achieve **unheralded fractional error tolerance `epsilon(n) = 1`** under the adaptive spectral channel model while preserving `T = O(2^((21/50)n))`, `S_C = O(2^((173/500)n))`, `S_Q = O(n)` qubits, and `Q = O(n^2)` raw copies. Everything needed for the proof is self-contained in `proof.md` and `channel-mixer.md`.

## M.1 Error model of the fifth structured claim (exact text)

Adaptive spectral channel model, valid for every N>=2 and s in Z/NZ. Let n=ceil(log2 N), omega=exp(2 pi i/N), chi_k=N^(-1/2) sum_y omega^(ky)|y>, phi_k(s)=(|0>+omega^(-ks)|1>)/sqrt(2), and V_s be the span of the orthonormal vectors v_k(s)=phi_k(s) tensor chi_k. Before each acquisition the provider may process or measure its private quantum memory and choose a clean delivery or a malformed channel, using N, s, the solver description, its private records and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal rho_s in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of n+1 qubits and updated private memory. For every density operator tau on its input memory the output copy marginal sigma_tau is supported on V_s. Its diagonal law p_tau(k)=<v_k|sigma_tau|v_k> satisfies |sum_k p_tau(k) omega^(jk)|<=1-2^(-10) simultaneously for every nonzero character j modulo N. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most floor(epsilon(n) Q) of the Q actual deliveries are malformed, branchwise. The guarantee applies to every such provider, including the clean problem.

## M.2 Block parameters and streaming `MIX` interface

Set `delta = 2^-10`. Let `k in {n, n + 1}` be the exact copy count of `proof.md` (`Q_base = k <= n + 1`). Set `L_mix = ceil(log2(k + 2))` (so `k <= 2^L_mix`), and set the block width and raw acquisition cap:

    w = 65536 * (n + L_mix + 32),      A_mix = w * k <= w * (n + 1).

So `w * delta = 64 (n + L_mix + 32)` and `w = O(n)` uniformly, while `A_mix = O(n^2)`. Configure the `Uniform spectral readout` (`proof.md`) with control width

    d_raw = n + ceil(log2(A_mix + 2)) + 17 = n + O(log n)

and `M_raw = 2^d_raw`, synthesizing each controlled Fourier rotation in the inverse binary Fourier transform (and in the final spectral readout) via Solovay-Kitaev to operator error at most `2^-16 / ((A_mix + 1) d_raw^2)`.

**Streaming `MIX` block.** Each of the `k` logical copy acquisitions of `proof.md` is served by `MIX` as follows:
1. Acquire `w` raw copies sequentially, one at a time. On the `i`-th raw copy (`i = 1, ..., w`), run the `d_raw`-bit `Uniform spectral readout` on its `n`-qubit position register to obtain a classical report `b_{j,i} in {0, ..., N - 1}`, and reset/release the `n` position qubits (plus the `d_raw` readout control qubits, reusing them for the next raw copy). Retain only the single row qubit `q_i` and its `n`-bit report `b_{j,i}`. Do not couple or measure any retained row qubit before all `w` raw deliveries in the block complete.
2. Take `(q_1, b_{j,1})` as the accumulator `(q_acc, B_j)`. After the `w`-th raw delivery completes, draw `w - 1` fresh independent fair classical inclusion bits `c_2, ..., c_w in {0, 1}`. For `i = 2, ..., w`:
   - If `c_i = 0`, reset/release `q_i` without touching `q_acc`.
   - If `c_i = 1`, apply CNOT from `q_acc` (control) to `q_i` (target), measure `q_i` in the `Z`-basis obtaining `m_i in {0, 1}`, and reset/release `q_i`. Update `B_j <- (B_j + b_{j,i}) mod N` if `m_i = 0`, or `B_j <- (B_j - b_{j,i}) mod N` if `m_i = 1`.
3. Hand `(q_acc, B_j)` to the decoder of `proof.md` as the `j`-th row qubit and reported spectral label. After all `k` blocks complete, run the classical table construction, coherent right search, bounded listing, rank erasure, and final `d_raw`-bit `Uniform spectral readout` identically to `proof.md`.

A global raw counter enforces `Q <= A_mix <= w (n + 1) = O(n^2)` on every branch.

## M.3 Adaptive mixing proof

**Latent-label dephasing.** In the `d_raw`-bit `Uniform spectral readout`, the only gates acting on the `n`-qubit position register are the exact controlled modular increments `U^(2^t)` (`U|x> = |x + 1 mod N>`), which are strictly diagonal in the orthonormal Fourier-position basis `chi_k`. The inverse binary Fourier transform and its Solovay-Kitaev approximation act solely on the `d_raw`-qubit control register. Therefore, for every fixed readout measurement outcome, the Kraus operator on the `n`-qubit position register is exact diagonal in the `chi_k` basis. When the position register is reset/discarded after readout, all off-diagonal terms `|v_k><v_l|` (`k != l`) vanish. By induction across raw deliveries, conditioning on the complete latent-label and public-readout history keeps the solver's live quantum state and the provider's private memory in product form, with each emitted row qubit in the pure state `phi_{k_i}(s)` and the next latent label `k_i` satisfying `|E[omega^(j k_i) | earlier]| <= 1 - delta` for all `j in {1, ..., N - 1}`.

**Readout coupling.** With `d_raw = n + ceil(log2(A_mix + 2)) + 17`, by `proof.md` ("Uniform spectral readout"), the ideal rounding failure probability per readout is at most `1 / (2 (floor(M_raw / (2N)) - 1)) <= 1 / (2^15 (A_mix + 2))`. Across at most `A_mix` raw readouts plus `1` final readout, the total rounding failure probability is at most `(A_mix + 1) / (2^15 (A_mix + 2)) <= 2^-15`. By Solovay-Kitaev rotation precision `2^-16 / ((A_mix + 1) d_raw^2)` on at most `d_raw^2` rotations per readout, the total operator-error contribution from all `A_mix + 1` spectral readouts is at most `2^-16` (and adding rank-erasure synthesis `<= 2^-16` gives total synthesis loss `<= 2^-15`).

**Lemma M.1 (block mixing).** In the exact-readout coupling, conditioned on the complete pre-block history, the output pair `(q_acc, B_j)` of a `MIX` block is within total variation distance at most `(N - 1)(exp(1 - w delta / 4)/2 + exp(-w delta / 16)) <= 2^-(L_mix + 32)` of a fresh ideal pair `(phi_U(s), U)` with `U` uniform on `Z/NZ`.

*Proof.* Identical to the Fourier-inversion and Chernoff-Markov proof of Lemma M.1: for any nonzero `j mod N`, `D_i = (1 - Re(omega^(j k_i))) / 2 in [0, 1]` satisfies `E[D_i | earlier] >= delta / 2`, so `Pr[sum_{i=1}^w D_i < w delta / 4 | preblock] <= exp(-w delta / 16)`. On the good event, `|E[omega^(j B_j) | k_1..k_w]| = prod_{i=2}^w (1 - D_i) <= exp(1 - w delta / 4)`, so finite Fourier inversion bounds the TV distance from uniform by `(N - 1)(exp(1 - w delta / 4)/2 + exp(-w delta / 16)) <= 2^n * 2 * 2^(-4(n + L_mix + 32)) <= 2^-(L_mix + 32)`. QED.

**Lemma M.2 (coupling to the clean `k`-copy solver).** Across `k <= 2^L_mix` calls to `MIX`, the total variation distance between the actual run of `Asymmetric-Rep-MIX` under any provider of M.1 and the ideal clean `k`-copy decoder of `proof.md` is at most `2^-15 + 2^-15 + 2^-32`.

*Proof.* By first-mismatch coupling at each of the `k <= 2^L_mix` blocks (Lemma M.1), the `MIX` blocks contribute at most `2^-32`; adding the readout rounding bound `2^-15` and synthesis bound `2^-15` completes the proof. QED.

## M.4 Theorem M.3 (success, tolerance `1`, and joint resources)

**Theorem M.3.** For every `N >= 2` and `s in Z/NZ`, `Asymmetric-Rep-MIX` recovers the entire `s` with unconditional probability greater than `2/3` under every provider of the adaptive spectral channel model (M.1) with `epsilon(n) = 1` (including the clean problem). Simultaneously on every execution branch:

    T(N, s) = O(2^((21/50)n)),
    S_C(N, s) = O(2^((173/500)n)),
    S_Q(N, s) = O(n),
    Q(N, s) = O(n^2).

*Proof.*
- **Success:** By `proof.md`, ideal rank erasure gives success `> 2/3 + 1/400`, and bounded listing with heavy and uncovered fibers costs `< 1/800 + 2^-13`. Adding Lemma M.2's `2^-15 + 2^-15 + 2^-32` gives total loss `< 1/800 + 2^-13 + 2^-14 + 2^-32 < 1/400`, so unconditional success exceeds `2/3`.
- **Samples (`Q`):** On every branch, `Q <= A_mix <= w (n + 1) = O(n^2)`, with growth index `0`.
- **Quantum space (`S_Q`):** `MIX` retains `w = O(n)` row qubits `q_1, ..., q_w` and reuses `n + d_raw = O(n)` readout qubits before running `proof.md`'s `O(n)`-qubit decoder, so `S_Q = O(n)` qubits (growth index `0`).
- **Classical space (`S_C`):** `MIX` stores `w = O(n)` `n`-bit reports (`O(n^2)` bits), absorbed into `proof.md`'s `O(2^((173/500)n))` bits (growth index `1`).
- **Total work (`T`):** All `A_mix = O(n^2)` raw acquisitions, `d_raw`-bit readouts (`O(poly(n))` each), and `MIX` CNOT/measurement/mod-`N`-add steps (`O(n^2)` per block) take `O(poly(n))` bit operations, absorbed into `proof.md`'s `O(2^((21/50)n))` work (growth index `1`). QED.
