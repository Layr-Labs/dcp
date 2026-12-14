# Adaptive spectral channel mixer for IFCB-M1954-1950-MIX (the fifth claim)

This file wraps `IFCB-M1954-1950` (`proof.md`, with tightened envelopes in Sections 7 and 14) with a streaming randomized signed-erasure CNOT block mixer `MIX` (adapted from `yukonautominer` submission `bb2d3002-94f2-4524-8628-1cf79cdc22bf`, `channel-mixer.md`) to achieve **unheralded fractional error tolerance `epsilon(n) = 1`** under the adaptive spectral channel model while preserving `S_Q = O(n)` qubits and all four tightened resource envelopes of `proof.md` Section 14. Everything needed for the proof is stated self-containedly in this snapshot (`proof.md` and `channel-mixer.md`).

## M.1 Error model of the fifth structured claim (exact text)

Adaptive spectral channel model, valid for every N>=2 and s in Z/NZ. Let n=ceil(log2 N), omega=exp(2 pi i/N), chi_k=N^(-1/2) sum_y omega^(ky)|y>, phi_k(s)=(|0>+omega^(-ks)|1>)/sqrt(2), and V_s be the span of the orthonormal vectors v_k(s)=phi_k(s) tensor chi_k. Before each acquisition the provider may process or measure its private quantum memory and choose a clean delivery or a malformed channel, using N, s, the solver description, its private records and all earlier measurement outcomes including any within-block label probes. A clean delivery is a fresh independent ideal rho_s in product with all other systems. A malformed channel is a trace-preserving quantum channel on its private memory input that outputs a copy register of n+1 qubits and updated private memory. For every density operator tau on its input memory the output copy marginal sigma_tau is supported on V_s. Its diagonal law p_tau(k)=<v_k|sigma_tau|v_k> satisfies |sum_k p_tau(k) omega^(jk)|<=1-2^(-10) simultaneously for every nonzero character j modulo N. The gap is uniform over the memory state of every chosen channel. The copy may be entangled with the updated memory and with other emitted copies via that memory. The private memory starts independent of the solver. The provider cannot access delivered registers, future private randomness, or private solver workspace; its only classical side information about the solver consists of the allowed outcomes. Only the raw register is supplied, without a herald or spectral information. At most floor(epsilon(n) Q) of the Q actual deliveries are malformed, branchwise. The guarantee applies to every such provider, including the clean problem.

## M.2 Block parameters and streaming `MIX` interface

Set `delta = 2^-10`. Let `Q_base` be the deterministic logical-copy cap of `IFCB-M1954-1950` (`proof.md` Section 11):
- For `n < 16384` (finite branch): `Q_base = N(n + 10)`.
- For `n >= 16384` (main branch): `Q_base = Qcap = 1024 Q*`, where `Q* = 6 * 2^hmax (kappa + 1 + v) ((J + 1) K + 2 a2) + 2 a2`.

Set `L = ceil(log2(Q_base + 2))` (so `Q_base <= 2^L`, with `L = O(n)` for `n < 16384` and `L = O(sqrt n)` for `n >= 16384`), and set the block width and raw acquisition cap:

    w = 64 * 2^10 * (n + L + 32) = 65536 (n + L + 32),      A = w * Q_base.

So `w * delta = 64 (n + L + 32)` and `w = O(n)` uniformly. Run `LE` (`proof.md` Section 5) with its call upper bound parameter set to `A` (in place of `Qcap`), so `h_e = ceil(log2(A (n + 5))) + 14` (`O(sqrt n)` on the main branch, `O(n)` on the finite branch); set the high-confidence cap `Cf = ceil(A / sn)` on `n >= 16384` (and `Cf = A`, i.e. uncapped, on the finite branch `n < 16384`).

**Streaming `MIX` block.** Every logical source request of `IFCB-M1954-1950` with its known data transform `T_op` (`Mult_alpha` or `Shift_c0` from `proof.md` Sections 3, 9, 10, or `Shift_cand` on the finite branch `n < 16384`) is served by `MIX(T_op)` as follows:
1. Acquire `w` raw copies sequentially, one at a time. On the `i`-th raw copy (`i = 1, ..., w`), immediately apply `T_op` to the `(n + 1)`-qubit raw register, run `LE` (`proof.md` Section 5, configured with bound `A`) on its `n`-qubit data register to obtain a classical report `k_i in {0, ..., N - 1}`, and reset/release the `n` data qubits (partial trace after `LE`, reusing those `n` qubits for the next raw copy). Retain only the single control/row qubit `q_i` and its `n`-bit report `k_i`. Do not couple or measure any retained row qubit before all `w` raw deliveries in the block complete.
2. Take `(q_1, k_1)` as the accumulator `(q_acc, K)`. After the `w`-th raw delivery completes, draw `w - 1` fresh independent fair classical inclusion bits `b_2, ..., b_w in {0, 1}`. For `i = 2, ..., w`:
   - If `b_i = 0`, reset/release `q_i` without touching `q_acc`.
   - If `b_i = 1`, apply CNOT from `q_acc` (control) to `q_i` (target), measure `q_i` in the `Z`-basis obtaining `m_i in {0, 1}`, and reset/release `q_i`. Update `K <- (K + k_i) mod N` if `m_i = 0`, or `K <- (K - k_i) mod N` if `m_i = 1`.
3. Hand `(q_acc, K)` to the logical caller:
   - On the main branch (`n >= 16384`), `IFCB-M1954-1950` proceeds identically to `proof.md` Sections 6--11 using `(q_acc, K)` as the transformed row qubit and reported label (bypassing the base's redundant single-copy `LE`).
   - On the finite branch (`n < 16384`), for each `cand = 0..N-1` and each of its `n + 10` tests, call `MIX(Shift_cand)`, measure `q_acc` in the `X`-basis, discard `K`, and reject `cand` on a minus outcome.

A global raw counter enforces `Q <= A = w * Q_base` on every branch (and `IFCB-M1954-1950`'s own counter enforces at most `Q_base` calls to `MIX`, so the raw counter never triggers early).

## M.3 Adaptive mixing proof

**Latent-label dephasing.** For every unit multiplication `Mult_alpha` or controlled shift `Shift_c0`, `T_op` maps `V_s` unitarily onto `V_{s'}` (with `s' = alpha s mod N` or `s' = (s - c0) mod N`), permuting the orthonormal Fourier-position basis `chi_k` (`k -> alpha^-1 k mod N` or `k -> k`) and preserving the spectral gap `|sum_k p_tau(k) omega^(j k)| <= 1 - delta` for every nonzero `j mod N`. On every fixed `LE` probe transcript, `LE`'s Kraus operators on the `n`-qubit data register are diagonal in the `chi_k` basis. Therefore, when the data register is reset/discarded after `LE`, all off-diagonal terms `|v_k><v_l|` (`k != l`) vanish. By induction across raw deliveries, conditioning on the complete latent-label and public-probe history keeps the solver's live quantum state and the provider's private memory in product form, with each emitted row qubit in the pure state `phi_{k_i}(s')` and the next latent label `k_i` satisfying the uniform channel spectral bound `|E[omega^(j k_i) | earlier]| <= 1 - delta` for all `j in {1, ..., N - 1}`.

**`LE` report coupling.** By `proof.md` Section 5.5--5.6 with call bound `A = w * Q_base`, the probability that any of the at most `A` raw `LE` calls returns a wrong label report or triggers `ABORT` is at most `2^-11 + 2^-20` (on `n < 16384`, `Cf = A` so `ABORT` never fires and wrong-report probability is `< 2^-11`).

**Lemma M.1 (block mixing).** In the correct-report coupling, conditioned on the complete pre-block history, the output pair `(q_acc, K)` of a `MIX` block is within total variation distance at most `(N - 1)(exp(1 - w delta / 4)/2 + exp(-w delta / 16)) <= 2^-(L + 32)` of a fresh ideal pair `(phi_U(s'), U)` with `U` uniform on `Z/NZ`.

*Proof.* Fix any nonzero character `j in {1, ..., N - 1}` and set `D_i = (1 - Re(omega^(j k_i))) / 2 in [0, 1]`. Conditional on all earlier latent labels, probe outcomes, and channel choices, `E[D_i | earlier] >= delta / 2`. By convexity of `e^(-t x)` on `[0, 1]`, for `t = ln 2`:

    E[e^(-t D_i) | earlier] <= 1 - (1 - e^-t) delta / 2 <= exp(-delta / 4).

Iterating conditional expectations and applying Markov's inequality yields

    Pr[sum_{i=1}^w D_i < w delta / 4 | preblock] <= exp(t w delta / 4 - w delta / 4) = exp(-(1 - ln 2) w delta / 4) <= exp(-w delta / 16).

Union-bounding over `j = 1, ..., N - 1` gives `Pr[bad vector | preblock] <= (N - 1) exp(-w delta / 16)`.

Conditioned on the full latent vector `(k_1, ..., k_w)` and probe history, the `w` row qubits are in tensor product `tensor_i phi_{k_i}(s')`. Because the fair inclusion bits `b_2, ..., b_w` are drawn after the `w`-th delivery, each included CNOT + `Z`-measurement yields outcome `0` (sum) and `1` (difference) with exact probability `1/2` each, leaving `q_acc = phi_K(s')` with `K = k_1 + sum_{i=2}^w E_i k_i mod N`, where `E_2, ..., E_w` are independent with `Pr[E_i = 0] = 1/2` and `Pr[E_i = +1] = Pr[E_i = -1] = 1/4`. For every nonzero `j mod N`, `E[omega^(j E_i k_i)] = 1/2 + (1/2) Re(omega^(j k_i)) = 1 - D_i in [0, 1]`. On the good event `sum_{i=1}^w D_i >= w delta / 4`, we have `sum_{i=2}^w D_i >= w delta / 4 - 1`, so

    |E[omega^(j K) | k_1..k_w]| = prod_{i=2}^w (1 - D_i) <= exp(1 - w delta / 4).

By finite Fourier inversion on `Z/NZ`, the conditional TV distance of `K` from uniform on the good event is at most `(1/2)(N - 1) exp(1 - w delta / 4)`. Averaging over the latent vector and adding the bad-vector probability gives total TV distance at most `(N - 1)(exp(1 - w delta / 4)/2 + exp(-w delta / 16))`. With `N <= 2^n` and `w delta = 64 (n + L + 32)`, `w delta / 16 = 4 (n + L + 32)`, so `(N - 1)(exp(1 - 16(n+L+32))/2 + exp(-4(n+L+32))) <= 2^n * 2 * 2^(-4(n + L + 32)) <= 2^-(L + 32)`. QED.

**Lemma M.2 (coupling to the clean logical solver).** Across at most `Q_base <= 2^L` calls to `MIX`, the total variation distance between the actual run of `IFCB-M1954-1950-MIX` under any provider of M.1 and the ideal clean run of `IFCB-M1954-1950` is at most `2^-11 + 2^-20 + 2^-32`.

*Proof.* By first-mismatch coupling at each logical call (using the conditional product structure and Lemma M.1), each block adds TV distance `<= 2^-(L + 32)` to the clean logical pair `(phi_U(s'), U)`. Summing over at most `Q_base <= 2^L` calls gives `<= 2^-32`; adding the raw `LE` mismatch/abort bound `2^-11 + 2^-20` completes the proof. QED.

## M.4 Theorem M.3 (success, tolerance `1`, and joint resources)

**Theorem M.3.** For every `N >= 2` and `s in Z/NZ`, `IFCB-M1954-1950-MIX` recovers the entire `s` with unconditional probability at least `1 - 2^-7 > 2/3` under every provider of the adaptive spectral channel model (M.1) with `epsilon(n) = 1` (including the clean problem). Simultaneously on every execution branch, counting all raw acquisitions, transforms, `LE` probes, CNOTs, measurements, resets, and classical work:

    T(N, s) = O(2^((1955121641/100000000) sqrt n)),
    S_C(N, s) = O(2^((977/50) sqrt n) n^2),
    S_Q(N, s) = O(n),
    Q(N, s) = O(2^((5121641/100000000) sqrt n)).

*Proof.*
- **Success:**
  - *Finite branch (`n < 16384`):* For `cand = s`, `Shift_s` gives `s' = 0`, so every `phi_k(0) = |+>` and every CNOT + `Z`-measurement preserves `|+>`, giving `+` with probability `1`. For `cand != s`, `s' != 0`, and in the coupled clean run `q_acc = phi_U(s')` with uniform `U`, so `Pr[X = +] = 1/2` independently across the `n + 10` tests (`Pr[accept cand] = 2^-(n+10)`). By union bound over `cand != s` and Lemma M.2, failure probability is at most `N 2^-(n+10) + 2^-11 + 2^-32 < 2^-7`.
  - *Main branch (`n >= 16384`):* By `proof.md` Section 12 (ideal clean failure `< 2^-8`) and Lemma M.2 (`2^-11 + 2^-20 + 2^-32`), total failure probability is at most `2^-8 + 2^-11 + 2^-20 + 2^-32 < 2^-7`, so success is `>= 1 - 2^-7 > 2/3`.
- **Samples (`Q`):** On every branch, `Q <= A = w * Q_base`. For `n < 16384`, `w * N(n + 10) = O(1)`. For `n >= 16384`, `w = O(n)` and `Qcap = O(n^2 2^(H0 sqrt n))`, so `Q <= w * Qcap = O(n^3 2^(H0 sqrt n)) = O(2^((5121641/100000000) sqrt n))` since `H0 < 5121641/100000000` (`proof.md` Section 7, 14).
- **Quantum space (`S_Q`):** `MIX` holds at most `w = O(n)` single row qubits plus `O(n)` qubits for the raw register, `T_op`, and `LE` (reset/reused across the `w` acquisitions), adding `O(n)` qubits to `proof.md` Section 13's `O(n)` qubits, so `S_Q = O(n)`.
- **Classical space (`S_C`):** `MIX` stores `w = O(n)` `n`-bit label reports (`O(n^2)` bits), `O(n)` inclusion/counter bits, and `O(n log n)` `LE` scratch, adding `O(n^2)` bits to `proof.md` Section 13's `O(n^2 2^((977/50) sqrt n))`, so `S_C = O(2^((977/50) sqrt n) n^2)` is unchanged.
- **Total work (`T`):** On `n >= 16384`, all `A = w * Qcap` raw acquisitions, transforms (`O(n^2)` each), `LE` calls (`O(n^2 log n)` each plus at most `Cf = ceil(A/sn)` high-confidence runs of `O(n^2 h_e)` = `O(n^2) A` total), and `w - 1` CNOT/measurement/mod-`N`-add steps (`O(n)` each) take `O(n^2 log n) A + O(n^(5/2)) = O(n^5 log n 2^(H0 sqrt n))` core steps. Multiplying by the addressing factor `ceil(log2(S_C + S_Q + 2)) = O(sqrt n)` and adding source charges `(n + 1) A` gives `O(n^(11/2) log n 2^(H0 sqrt n))` work for `MIX`. Since `H0 = tau0 - 39/2 < tau0`, this is absorbed into `proof.md` Section 13's base work `O(n^(9/2) 2^(tau0 sqrt n))`, giving `T = O(2^((1955121641/100000000) sqrt n))` by `proof.md` Section 14. The finite branch `n < 16384` is `O(1)`. QED.
